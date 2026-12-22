A collection to protect a self-hosted [Docker Distribution registry](https://distribution.github.io/distribution/) (`registry:2` and `registry:3`) that uses htpasswd basic authentication:
 - Docker registry log parser (failed htpasswd logins)
 - Docker registry bruteforce detection

The parser matches the `basic authentication challenge ... authentication failure` warning, which registry 2.x and 3.x log once for every failed login.
It ignores the `invalid authorization credential` challenge that every docker client
triggers on its first, credential-less request, so normal `docker login`/`docker pull`
traffic does not count towards the bruteforce scenario.

The source IP is taken from `http.request.remoteaddr`. Behind a reverse proxy the registry
fills it from the first address in `X-Forwarded-For` (or from `X-Real-Ip`) without checking
where the request came from. Make sure your proxy replaces these headers instead of appending
to a value the client sent, and that clients cannot reach the registry port directly.

## Acquisition template

Example acquisition for this collection:

For Docker directly:
```yaml
---
source: docker
container_name:
  - registry
labels:
  type: docker-registry
```

If you write the registry logs to a file:
```yaml
---
filenames:
  - /var/log/docker-registry/registry.log
labels:
  type: docker-registry
```
