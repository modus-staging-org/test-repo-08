# Cache lookups in the resolver hot path

The worker now drains in-flight work and closes connections on SIGTERM instead of exiting immediately.

Change #6 of 6 on branch `pr/20260811-121032-6-cache-lookups-in-the-resolver-hot-path`.
