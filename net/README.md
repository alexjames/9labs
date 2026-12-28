`compose.yaml` defines two Alpine containers, node1 and node2, on a shared bridge network, with openssl, ping and curl installed. The YAML parses, but I couldn't build or run it because no Docker daemon is available here.

### Start it from the folder containing the file:

```
docker compose up -d --build
```

Then check that each container can ping the other:

```
docker compose exec node1 sh
docker compose exec node2 sh
```

### Studying network traffic
```
tcpdump -l
```

### TCP server
```
nc -l -p 8080
```

To open a shell in one, run docker compose exec node1 sh. When you're finished, run docker compose down.

Names: the containers reach each other by service name, so you don't need fixed IP addresses.

Ports: none are published to your machine, since traffic between the two containers doesn't need it.

Version: the inline Dockerfile needs Docker Compose 2.17 or later.
