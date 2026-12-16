# EKS Boundary Matrix CI

A Cloud Security / DevSecOps demonstration based on the Fully Private Cluster pattern in [Amazon EKS Blueprints for Terraform](https://github.com/aws-ia/terraform-aws-eks-blueprints), pinned to upstream commit `fc40e64615785b3dc4db88e57c45a6687ca026b5`.

The project connects Terraform, Docker/OCI, Amazon ECR, EKS/Kubernetes and GitHub Actions. Its 13 boundary matrices contain 42 scenarios for cluster access, private networking, identity, registry permissions, deployment scope and image integrity.

Each boundary matrix defines an invariant: a security rule that must stay true at one trust boundary, such as "the Kubernetes API is not reachable from the public internet." Its scenarios check whether that rule still holds when infrastructure or delivery code changes.

## Boundary graph

![EKS boundary matrix graph](docs/assets/boundary-matrix-graph.png)

Large nodes represent boundary rules. Small green and pink nodes represent scenarios that check expected and rejected behavior. Gray lines connect related boundaries. The [matrix catalog](security/matrices/catalog.json) lists the rules and scenarios.

## CI/CD overview

`Pull request → source coverage review → selected security checks → verdict and evidence → human review → merge`

A successful main-branch run can feed the separate local Docker deployment. Source sensitivity tests run manually. The AWS EKS release is a separate manual workflow that needs a configured AWS environment and runner.

The Terraform checks use mocked providers; the container checks inspect a locally built OCI image. Results from these checks are configuration and build evidence, not proof of a deployed AWS cluster.

## Local checks

`npm ci --ignore-scripts` installs dependencies. `npm run matrix:ci` runs the normal matrix gate in the supported Linux environment with Node, Terraform and Docker available.

Apache-2.0 licensing from the upstream pattern is retained.
