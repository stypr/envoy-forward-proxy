## envoy-forward-proxy

Sample docker compose file with `envoy.yaml` for a simple forward proxy with envoy.

Use this repo as a reference. I'm currently using this configuration for my personal projects.

I have created a repo since nobody had a similar example. I checked these before moving to envoy:

- planned to try [ubuntu/squid](https://hub.docker.com/r/ubuntu/squid), but the docker image is way too old
- nginx forward proxy requires an additional plugin to be built. [reiz/nginx_proxy](https://github.com/reiz/nginx_proxy) exists, but it seems like the update is not frequent.
- caddy also requires additional plugins to be downloaded and loaded.

Envoy is indeed compliated to set up, but once you make some formats it becomes pretty easy to maintain.

The `envoy.yaml` will forward to external network when both IP and requested domain match. 

You can check the envoy's stdout/stderr logs in case something isn't working.

```
[2026-02-19T01:32:37.106Z] 172.32.32.4:42320 -> google.com:443 403 rbac_access_denied_matched_policy[none]
[2026-02-19T01:32:38.722Z] 172.32.32.4:42336 -> google.com:443 403 rbac_access_denied_matched_policy[none]
[2026-02-19T01:32:52.441Z] 172.32.32.4:47718 -> google.com:443 403 rbac_access_denied_matched_policy[none]
[2026-02-19T01:33:31.201Z] 172.32.32.4:38840 -> raw.githubusercontent.com:443 200 downstream_remote_disconnect
```

You might also want to add proxy environments on your internal containers to use envoy.

```
    environment:
      - NODE_USE_ENV_PROXY=1
      - http_proxy=http://proxy.internal:3128
      - https_proxy=http://proxy.internal:3128
      - no_proxy=.internal,localhost,127.0.0.1
```
