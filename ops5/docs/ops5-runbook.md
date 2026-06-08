# Ops 5 Minecraft Observability Runbook

## On-call quickstart

1. Confirm player-visible reachability:
   nmap -sV -Pn -p T:25565 50.112.15.189

2. Check Kubernetes health:
   sudo kubectl get nodes
   sudo kubectl -n minecraft get pods,svc,pvc
   sudo kubectl -n monitoring get pods

3. Open Grafana:
   ssh -i "$KEY_NAME" -L 3000:127.0.0.1:3000 ubuntu@"$EC2_PUBLIC_IP" \
     'sudo kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80 --address 127.0.0.1'

   Then open http://localhost:3000.

4. Check logs and events:
   sudo kubectl -n minecraft logs statefulset/minecraft --tail=100
   sudo kubectl -n minecraft logs statefulset/minecraft --previous --tail=100
   sudo kubectl -n minecraft describe pod minecraft-0
   sudo kubectl -n minecraft get events --sort-by=.lastTimestamp | tail -40

5. Decide if user-visible:
   User-visible if nmap fails, the Minecraft pod is not ready, the service has no endpoints, or the dashboard shows service availability at 0.

## MinecraftServiceUnavailable

Symptom:
Players may not be able to join because no Minecraft pod is ready.

Threshold:
No ready Minecraft pod for 2 minutes. This avoids alerting on a very brief restart but catches meaningful downtime.

First response:
sudo kubectl -n minecraft get pods -o wide
sudo kubectl -n minecraft get svc,endpoints minecraft
sudo kubectl -n minecraft describe pod minecraft-0
sudo kubectl -n minecraft logs statefulset/minecraft --tail=100
sudo kubectl -n minecraft get events --sort-by=.lastTimestamp | tail -40
nmap -sV -Pn -p T:25565 50.112.15.189

Recovery:
If caused by a bad rollout:
sudo kubectl -n minecraft rollout undo statefulset/minecraft
sudo kubectl -n minecraft rollout status statefulset/minecraft --timeout=10m

Confirm:
nmap -sV -Pn -p T:25565 50.112.15.189

## MinecraftPodRestarting

Symptom:
Minecraft restarted recently. Players may have been disconnected and world state should be checked.

Threshold:
Restart count increases during a 10-minute window.

First response:
sudo kubectl -n minecraft get pods
sudo kubectl -n minecraft describe pod minecraft-0
sudo kubectl -n minecraft logs statefulset/minecraft --previous --tail=100
sudo kubectl -n minecraft logs statefulset/minecraft --tail=100
sudo kubectl -n minecraft get events --sort-by=.lastTimestamp | tail -40

Recovery:
If OOMKilled, reduce Java heap or increase the memory limit.
If caused by a bad deploy, rollback:
sudo kubectl -n minecraft rollout undo statefulset/minecraft
sudo kubectl -n minecraft rollout status statefulset/minecraft --timeout=10m

## NodeDiskUsageHigh

Symptom:
Disk is filling up. World saves, logs, image pulls, or backups may fail.

Threshold:
Root disk usage above 80% for 5 minutes.

First response:
df -h
sudo du -xh /var/lib/rancher /var/log /home/ubuntu 2>/dev/null | sort -h | tail -30
sudo kubectl get pvc -A
sudo kubectl -n minecraft exec statefulset/minecraft -- du -sh /data

Recovery:
Verify S3 backups exist.
Remove unnecessary local files.
Prune unused images only if safe.
If this were production, expand the disk or move storage off-node.

## MinecraftStatusExporterDown

Symptom:
Minecraft may still be running, but Minecraft-specific observability is broken.

Threshold:
Prometheus cannot scrape mc-monitor for 2 minutes.

First response:
sudo kubectl -n monitoring get pods -l app=mc-monitor
sudo kubectl -n monitoring logs deployment/mc-monitor --tail=100
sudo kubectl -n monitoring describe pod -l app=mc-monitor
sudo kubectl -n monitoring get servicemonitor mc-monitor -o yaml

Recovery:
sudo kubectl -n monitoring rollout restart deployment/mc-monitor
sudo kubectl -n monitoring rollout status deployment/mc-monitor --timeout=5m

Verify:
sudo kubectl -n monitoring port-forward svc/mc-monitor 8080:8080 --address 127.0.0.1
curl http://127.0.0.1:8080/metrics

## Where logs live

Minecraft application logs:
sudo kubectl -n minecraft logs statefulset/minecraft

Previous crashed container logs:
sudo kubectl -n minecraft logs statefulset/minecraft --previous

Kubernetes scheduling, image pull, and probe events:
sudo kubectl -n minecraft get events --sort-by=.lastTimestamp

Monitoring logs:
sudo kubectl -n monitoring logs deployment/mc-monitor
sudo kubectl -n monitoring logs deployment/monitoring-grafana

Centralized logs:
Not deployed unless extra credit Loki/Promtail is added.
