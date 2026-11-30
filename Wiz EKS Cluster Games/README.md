# Wiz EKS Cluster Games

My write-ups for [Wiz's EKS Cluster Games](https://eksclustergames.com/) CTF: five
challenges where you start inside a compromised pod on an AWS EKS cluster and
escalate step by step, from Kubernetes secrets up to an AWS IAM role.

> Flags and credentials are redacted (`wiz_eks_challenge{...}`): the point is the
> path, not the answer.

| # | Challenge | What it is about |
|---|-----------|------------------|
| 1 | [Secret Seeker](<1. Wiz CTF - Secret Seeker.md>) | Listing and decoding Kubernetes secrets |
| 2 | [Registry Hunt](<2. Wiz CTF - Registry Hunt.md>) | Stealing an `imagePullSecret` to read a private Docker Hub image |
| 3 | [Inspect Image Registry](<3. Wiz CTF - Inspect Image registry.md>) | Reaching the node's IMDS, then using its IAM role to inspect ECR image layers |
| 4 | [Pod Break](<4. Wiz CTF - Pod Break.md>) | Turning the node's AWS role into a Kubernetes node identity (`aws eks get-token`) |
| 5 | [Container Secrets Infrastructure](<5. Wiz CTF - Container Secrets Infrastructure.md>) | Abusing IRSA and a trust policy that does not check `sub` to assume another role |
