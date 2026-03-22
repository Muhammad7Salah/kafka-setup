# Kafka on k3d with Kafka Connect, Kafdrop, AKHQ, and Kafka UI

This repository provides a ready-to-use setup for running a Kafka cluster with Kafka Connect, Kafdrop UI, AKHQ UI, and Provectus Kafka UI on k3d (Kubernetes in Docker) for WSL/Docker environments.

## Components
- **Kafka Cluster** (Strimzi)
- **Kafka Connect** (Strimzi)
- **Kafdrop UI** (for Kafka management)
- **AKHQ UI** (for Kafka and Kafka Connect visibility)
- **Kafka UI** (Provectus UI with Kafka and Kafka Connect visibility)

## Prerequisites
- Docker (with WSL2 backend)
- k3d (https://k3d.io/)
- kubectl

## Quick Start

1. **Create k3d cluster:**
   ```sh
   k3d cluster create kafka-cluster --api-port 6550 -p "9092:30092@loadbalancer" -p "8080:30080@loadbalancer" --agents 2
   ```
2. **Install Strimzi Kafka Operator:**
   ```sh
   kubectl create namespace kafka
   kubectl apply -f https://strimzi.io/install/latest?namespace=kafka -n kafka
   ```
3. **Deploy Kafka Cluster and Kafka Connect:**
   ```sh
   kubectl apply -f k8s/kafka-cluster.yaml -n kafka
   kubectl apply -f k8s/kafka-connect.yaml -n kafka
   ```
4. **Deploy Kafka UIs and Network Policies:**
   ```sh
   kubectl apply -f k8s/kafdrop.yaml -n kafka
   kubectl apply -f k8s/akhq.yaml -n kafka
   kubectl apply -f k8s/akhq-connect-networkpolicy.yaml -n kafka
   kubectl apply -f k8s/kafka-ui.yaml -n kafka
   kubectl apply -f k8s/kafka-ui-connect-networkpolicy.yaml -n kafka
   ```
5. **Deploy Sample Connector (optional):**
   ```sh
   kubectl apply -f k8s/test-heartbeat-connector.yaml -n kafka
   ```
6. **Access Kafka UIs:**
   - **Kafdrop**: run `kubectl port-forward -n kafka svc/kafdrop 9000:9000`, then open [http://localhost:9000](http://localhost:9000).
   - **AKHQ**: run `kubectl port-forward -n kafka svc/akhq 18080:8080`, then open [http://localhost:18080/ui](http://localhost:18080/ui).
   - **Kafka UI**: run `kubectl port-forward -n kafka svc/kafka-ui 18081:8080`, then open [http://localhost:18081](http://localhost:18081) with credentials:
     - Username: `admin`
     - Password: `admin123`

## Files
- `k8s/kafka-cluster.yaml`: Single-node KRaft Kafka cluster with Strimzi (critical single-broker replication config)
- `k8s/kafka-connect.yaml`: Kafka Connect distributed worker with internal topics
- `k8s/kafdrop.yaml`: Kafdrop UI (simple Kafka topic browser)
- `k8s/akhq.yaml`: AKHQ UI (comprehensive Kafka + Kafka Connect management)
- `k8s/akhq-connect-networkpolicy.yaml`: NetworkPolicy allowing AKHQ → Connect API
- `k8s/kafka-ui.yaml`: Provectus Kafka UI (modern UI with Connect support, requires authentication)
- `k8s/kafka-ui-connect-networkpolicy.yaml`: NetworkPolicy allowing Kafka UI → Connect API
- `k8s/test-heartbeat-connector.yaml`: Sample MirrorHeartbeatConnector for testing

## WSL/Docker Notes

- Ensure Docker Desktop is running with WSL2 integration enabled.
- All commands should be run from your WSL terminal.
- If you encounter networking issues, restart Docker Desktop and your WSL instance.
- To delete the cluster:
   ```sh
   k3d cluster delete kafka-cluster
   ```

## Troubleshooting

### General Status Checks
Check pod and service status:
```sh
kubectl get pods -n kafka
kubectl get svc -n kafka
kubectl get networkpolicy -n kafka
```

### Kafka UI Authentication
- Kafka UI requires login with:
  - Username: `admin`
  - Password: `admin123`
- Configured via ConfigMap in `k8s/kafka-ui.yaml`
- To change credentials, edit the ConfigMap and restart the deployment:
  ```sh
  kubectl edit configmap kafka-ui-config -n kafka
  kubectl rollout restart deployment/kafka-ui -n kafka
  ```

### AKHQ/Kafka UI cannot reach Kafka Connect
If you see "Connection refused" when trying to access Kafka Connect endpoints:
```sh
kubectl apply -f k8s/akhq-connect-networkpolicy.yaml -n kafka
kubectl apply -f k8s/kafka-ui-connect-networkpolicy.yaml -n kafka
```

### Kafka Connect Pod Not Ready
Check logs and health status:
```sh
kubectl logs deployment/my-connect -n kafka
kubectl port-forward -n kafka svc/my-connect-connect-api 18083:8083
# Then: curl http://localhost:18083/health
```

### UI Pod Issues
View logs for any UI:
```sh
kubectl logs deployment/kafdrop -n kafka
kubectl logs deployment/akhq -n kafka
kubectl logs deployment/kafka-ui -n kafka
```

### Delete and Recreate
To completely remove the setup:
```sh
k3d cluster delete kafka-cluster
```

Then recreate from the Quick Start section above.

---

**Note:**
- This setup is for local development/testing. For production, review security and resource settings.
- **Single-node Kafka**: All replication factors are set to 1. For multi-node production setups, adjust `kafka-cluster.yaml`.
- **Ephemeral Storage**: Data is not persisted. For persistence, update storage class in manifests.
- **Network Policies**: Strimzi auto-creates restrictive NetworkPolicies. External components need explicit allow rules (AKHQ and Kafka UI policies included).

## Architecture Summary

| Component | Role | Port(s) | Credentials |
|-----------|------|---------|-------------|
| Kafka Broker | Message broker (KRaft mode) | 9092 (bootstrap), 9093 (internal) | None |
| Kafka Connect | Distributed connector runtime | 8083 (REST API) | None |
| Kafdrop | Topic browser | 9000 | None |
| AKHQ | Kafka & Connect management | 8080 | Configured in manifest |
| Kafka UI | Modern UI | 8080 → 18081 (port-forward) | `admin` / `admin123` |
