# Zabbix on Amazon EKS

This is a fresh deployment based on [zabbix-swarm-stack](https://github.com/whanada/zabbix-swarm-stack).
The frontend hostname is `zabbix.wildeshanada.com`.

- EKS 1.36 in `us-east-1` with private managed nodes in three availability zones.
- Zabbix 8 server and frontend managed by the community Zabbix operator.
- CloudNativePG manages three PostgreSQL instances with TimescaleDB Community Edition and encrypted gp3 volumes.
- Each PostgreSQL commit waits for any one synchronous standby. Writes pause when no synchronous standby is available.
- The Barman Cloud plugin archives WAL to encrypted S3 and schedules daily base backups with a 14-day recovery window.
- The public NLB uses ACM and re-encrypts HTTPS to Traefik. Traefik routes only the Zabbix hostname. PostgreSQL and Zabbix port 10051 use internal services.

## Deploy

Use AWS credentials for the target account and install `aws`, `eksctl`, `kubectl`,
`helm`, `curl`, `openssl` and Python 3. AWS CloudFormation manages the EKS infrastructure and the separate Barman resource stack.

1. Run `eksctl create cluster -f eks.yaml`.
2. Deploy `infra/images.yaml` using CloudFormation and set the GitHub Actions repository secret `AWS_IMAGE_PUBLISHER_ROLE` to its `PublisherArn` output (remove the old repository variable). Pushes and pull requests run validation without AWS credentials. Manually dispatch **Build the TimescaleDB image** on `main` to publish to ECR. The summary contains only the tag and digest; reconstruct the pinned URI locally using the `RepositoryUri` CloudFormation output, followed by `:<tag>@<digest>`. Set `TIMESCALE_IMAGE` to a digest-pinned, CNPG-compatible TimescaleDB Community image supported by the Zabbix version. Include the PostgreSQL version tag before the digest so CloudNativePG can identify the major version. Set `CERT_ARN` to the issued ACM certificate for the frontend in `us-east-1`.
3. Run `scripts/deploy`. It creates the backup resources and reconciles Kubernetes workloads without publishing the frontend route.
4. Set your context with `aws eks update-kubeconfig --region us-east-1 --name zabbix-kubernetes-stack` and run `scripts/verify`. It checks synchronous commits, TimescaleDB hypertables, a completed base backup, and archived WAL in S3.
5. Run `scripts/secure-admin`, which opens its own loopback port-forward to the EKS frontend. It rotates the initial password and saves the new credentials in the namespace's `zabbix-admin-credentials` Secret.
6. Apply `manifests/ingress.yaml`, then test HTTPS with the production hostname and the NLB origin before pointing the Cloudflare DNS-only CNAME to the Traefik Service hostname.

Run `scripts/verify-recovery BACKUP_NAME` with the completed backup printed by `scripts/verify` to prove that an isolated database can recover a marker from archived WAL. Test database failover and Zabbix server failover separately. The PostgreSQL service used by Zabbix is `zabbix-pg-rw`.

### Recover from a stalled EKS bootstrap

If eksctl has created the control plane and VPC CNI but has not submitted a node
group or the other add-ons, stop the stalled eksctl operation and associate the
cluster IAM OIDC provider with `eksctl utils associate-iam-oidc-provider --cluster
zabbix-kubernetes-stack --region us-east-1 --approve`. Run
`scripts/provision-workers` to submit the worker group, CoreDNS, kube-proxy and
the EBS CSI driver through CloudFormation. The worker template expects those
resources to be absent or already owned by its stack.
