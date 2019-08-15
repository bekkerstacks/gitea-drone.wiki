Set your domain:

```
$ export DOMAIN=demo.rbkr.xyz
```

Deploy the stack:

```
$ docker stack deploy -c docker-compose.yml ci
Creating service ci_drone-server
Creating service ci_drone-agent
Creating service ci_gitea
Creating service ci_gitea-db
```

Your endpoints:
- Your gitea will be available at: https://gitea.${DOMAIN}
- Your drone will be available at: https://drone.${DOMAIN}