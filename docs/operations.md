# Operations guide

## Check startup and database availability

Call both endpoints after starting the service:

```sh
base=http://127.0.0.1:8080
curl -fsS "$base/healthz"
curl -fsS "$base/readyz"
```

Liveness confirms that the HTTP process responds. Readiness also checks the
database connection. A ready instance can still be busy or reject an audio
file. Submit the generated fixture in the [quick start](../README.md#try-a-job)
to exercise the worker path.

## Diagnose an unauthorized job request

An HTTP 401 on a job endpoint comes with `WWW-Authenticate: Bearer`. Check
whether the client sent the authorization header to the same instance and
port as the health check. Health and readiness probes can succeed without
the token. If traffic passes through a reverse proxy, confirm that it forwards
the header to the service.

## Recover the job ID after an interrupted upload

Use one idempotency key and keep the original file bytes until the job ID is
known. If the connection closes before you receive a response, retry with
the same file and key. A new job returns 202. An already accepted job returns
200. Either response includes the job ID and a `Location` path. A 409
`idempotency_conflict` means the file bytes no longer match the earlier upload.
Do not delete the original job while clients still depend on that key.

## Read a job from a script

The HTTP response describes the status lookup. The JSON `status` describes
the job itself. A successful lookup can return a job that is still running
or has already failed.

```sh
job_id=JOB_ID
curl -fsS "http://127.0.0.1:8080/v1/jobs/$job_id"
```

Poll queued and running jobs at a bounded interval. On success, read the
digest from `result.pcm_s32le_sha256`. For failed jobs, read the JSON
`error` field. A 404 ends the lookup and calls for checking the saved job ID
or whether the record was deleted.

### Poll with a deadline

This local example checks an accepted job up to 20 times. It uses Python 3 to
read the JSON status. Adjust the deadline for the expected processing time.

```sh
job_id=JOB_ID
remaining=20
while [ "$remaining" -gt 0 ]; do
  response=$(curl -fsS --max-time 5 "http://127.0.0.1:8080/v1/jobs/$job_id") || exit 1
  status=$(printf '%s\n' "$response" | python3 -c 'import json, sys; print(json.load(sys.stdin)["status"])') || exit 1
  case "$status" in
    succeeded) printf '%s\n' "$response"; exit 0 ;;
    canceled|failed) printf '%s\n' "$response" >&2; exit 1 ;;
    queued|running) remaining=$((remaining - 1)); sleep 2 ;;
    *) printf 'Unexpected job status: %s\n' "$status" >&2; exit 1 ;;
  esac
done
printf 'Job is still pending. Keep job ID %s.\n' "$job_id" >&2
exit 2
```

If polling expires, resume with the same job ID.

## Respond to capacity errors

Both busy cases use HTTP 503. With `upload_capacity_reached`, reduce the
number of concurrent POSTs or retry with backoff. With `queue_full`, pause
adding new jobs until queued or running work finishes. Read already accepted
jobs with GET while waiting. A matching idempotency replay can reuse the
original job even when the queue is full, once there is an available upload slot.

## Cancel or remove old work

Use POST on `/v1/jobs/JOB_ID/cancel` to cancel queued or running work.
Read the current job state afterward. Delete a terminal job only when you
no longer need its results or idempotency record:

```sh
base=http://127.0.0.1:8080
job_id=JOB_ID
curl -fsS -X POST "$base/v1/jobs/$job_id/cancel"
curl -fsS -X DELETE "$base/v1/jobs/$job_id"
```

Deleting an active job returns 409. Stop the job or wait for a terminal state
before retrying deletion. On success, DELETE returns 204 without a body.

### Check whether work completed before cancellation

A canceled job stays canceled even if the worker reports a late result.
When verification reaches a terminal state first, a cancellation request
returns that existing state. Inspect the returned `status` field before
deciding whether to retrieve a result or delete the record.

## Diagnose upload format errors

The server consumes raw bytes. Use `--data-binary @sample.flac` and
`Content-Type: application/octet-stream` with curl. A 415
`use_application_octet_stream` can indicate a multipart form. A 415
`content_encoding_unsupported` means the content encoding needs to be removed
or changed to identity. A 413 means the body exceeded the service upload limit.
A proxy may impose a separate lower limit, so check which component returned
the response.

## Distinguish an empty upload from an interrupted one

A 400 `empty_upload` means the request completed with zero bytes. Check the
file size and how the client reads it. A 400 `upload_incomplete` means the
server could not finish reading the request body. Retry the original file
with the same idempotency key after reconnecting.

## Set a smaller resource envelope

For a small local queue, start with one worker, at most eight active jobs,
and up to eight MiB per upload:

```sh
./media-job-api -data ./data -workers 1 -queue-limit 8 -max-upload-mib 8 -job-timeout 90s
```

This bounds individual jobs and the active queue. It does not impose a
total storage or memory limit. Use the host or container for those limits
and monitor disk use independently.

## Restart and check interrupted jobs

Allow the process to handle an interrupt or termination signal before
restarting. After the new process is ready, poll the existing job ID.
Running work interrupted during shutdown or a crash can return to
`queued` and run again. A job that had already failed verification stays
failed. Reuse the same data directory when you expect its queue to survive.

## Check the listen address after a startup error

The token-free local defaults bind to the numeric address `127.0.0.1:8080`.
Use an unused port if that address is already in use, and update the
address in your health checks and upload client together:

```sh
./media-job-api -listen 127.0.0.1:8081 -data ./data
curl -fsS http://127.0.0.1:8081/readyz
```

Use the established data directory when changing the port to keep the job
history. Use a separate data directory for a second simultaneous instance.

## Reach a loopback listener over SSH

For private administration, keep the service on loopback and forward a local
port using an existing SSH account. Start the tunnel on the client machine:

```sh
ssh -N -L 127.0.0.1:8081:127.0.0.1:8080 user@server
```

While the tunnel is running, use `http://127.0.0.1:8081` from that client.
Include a bearer token in API requests if the service has one configured.

## Keep the database and its WAL together

Use SQLite's online backup facilities or stop the service before copying
its data directory. Copying the database file alone while the service is
active can miss committed work still in WAL. Test a backup by opening a
restored copy in a separate writable directory on a separate local port
and reading the status of a known job. Keep restored data private because
the queue may still contain uploaded audio.

## Identify which process owns the data directory

Only one process can own a local data directory. If startup reports an
exclusive-lock conflict, check whether another instance is still running.
The lock file may remain after a normal exit, so its presence alone does not
prove that a process holds the lock. Keep separately running deployments on
distinct data directories.

## Interpret a verification failure

Check the reason on a failed job. `verification_timeout` means that an
attempt exceeded its configured deadline. Confirm whether the file size and
usual decode time justify more time for another attempt.
`verification_failed` covers unsupported or malformed input. Use a known
working lossless fixture to check the decoder path. Failed jobs do not
retry automatically, and the API does not include raw decoder logs.

## Compare a result with an earlier digest

Save the digest together with the sample rate, channel count, and bit depth.
Compare digests only when the sample rates, channel order, and PCM
normalization agree. Use an audio comparison tool that can report both
channel layouts if the source and export come from different containers.
