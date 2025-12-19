# hello-quarkus

Run in dev mode with live reload and CLI input enabled:

```bash
./gradlew --console=plain quarkusDev
```

The app listens on port 9090; Dev UI is at <http://localhost:9090/q/dev>.

Build a container image with Quarkus:

```bash
./gradlew build -Dquarkus.container-image.build=true
```

Deploy to Kubernetes with:

```bash
./gradlew build -Dquarkus.kubernetes.deploy=true
```
