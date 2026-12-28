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

### Turn down
```
docker compose down.
```

### Studying network traffic
```
tcpdump -l
```

### TCP server
```
nc -l -p 8080
```

### TLS cert: P-384 certs
```
## Key creation (self-signed certificate)
openssl ecparam -genkey -name secp384r1 -out p384.key

openssl req -x509 -new -key p384.key -sha384 -days 365 -out p384.crt -subj "/CN=node2.internal"

## Display cert
openssl x509 -in p384.crt -text -noout

## Verify certificate signature
openssl verify -CAfile p384.crt p384.crt

## Creating a Certificate Signing Request
openssl req -new -key node1.key -out server.csr -subj "/CN=node1.internal" -addext "subjectAltName=DNS:node1.internal"

## Display CSR
openssl req -in server.csr -noout -text -verify

## [CA] Verify CSR and generate signed certificate
openssl x509 -req -in server.csr -CA p384 -CAkey p384.key -CAcreateserial -out server.crt -days 365 -sha256
```

### Quick TLS server
```
## Run HTTPS server
openssl s_server -key node1.key  -cert p384.crt -accept 8443 -www

## Make a request (insecure because `curl` can't verify self-signed or certs not in its trust store)
curl https://node2:8443 --insecure
```

 * **Names**: the containers reach each other by service name, so you don't need fixed IP addresses.
 * **Ports**: none are published to your machine, since traffic between the two containers doesn't need it.
 * **Version**: the inline Dockerfile needs Docker Compose 2.17 or later.
