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
