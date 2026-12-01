# Ansible Community Status deployment plan

## Goal

Deploy a small Gatus-based status page on AWS at a configurable domain, initially
`status.ansible.community`. Ansible will manage the EC2 host and application.
The VPC and network resources are managed outside this project. DNS records will
also be created outside this project.

## Proposed architecture

- One Ubuntu 24.04 ARM64 EC2 instance (`t4g.small`) with an encrypted 16 GB gp3
  root volume.
- The EC2 instance uses a subnet and security group managed outside this
  project. Their IDs are supplied to the protected provisioning workflow.
- A tagged Elastic IP attached to the instance. The provisioning playbook will
  print this IP; an operator will create the DNS record externally.
- Docker Compose runs Gatus and Caddy. Gatus stores history in a persistent
  SQLite volume. Caddy proxies HTTPS traffic to Gatus and obtains and renews
  certificates automatically through Let's Encrypt.
- The externally managed security group must expose TCP 80 and 443 publicly
  and must not allow inbound SSH. UDP 443 is needed for HTTP/3. Ansible and
  GitHub Actions connect to the instance through AWS Systems Manager (SSM).
  Gatus port 8080 is only exposed inside the Docker network.
- The EC2 instance has an IAM role with `AmazonSSMManagedInstanceCore` attached.
  Ansible's SSM connection uses a private S3 bucket for file transfer.
- A GitHub Actions OIDC provider and two least-privilege roles are created once
  with AWS CLI commands using an operator's AWS identity: a protected
  provisioning role and a routine application deployment role.
- The provisioning role manages the EC2 instance and related resources, but not
  VPC or network resources. It is available only through a manually dispatched
  workflow in a protected GitHub Environment with required reviewers.
- The routine deployment role can deploy the application over SSM but has no
  permissions to manage AWS infrastructure.

The DNS record for the configured domain must resolve to the Elastic IP, and
ports 80 and 443 must be reachable from the internet through the externally
managed network for Let's Encrypt certificate issuance.

## Ansible and application configuration

- `status_domain` is an Ansible variable, defaulting to
  `status.ansible.community`.
- The static Caddyfile uses Docker Compose's `STATUS_DOMAIN` interpolation.
- The deploy playbook passes `STATUS_DOMAIN` through the Ansible task's
  `environment` when invoking `community.docker.docker_compose_v2`. No generated
  `.env` file or template is needed.
- `project_src` is an Ansible variable, defaulting to `/opt/status`. The
  playbook creates this directory, copies the static Compose and service config
  files there, and passes it to `community.docker.docker_compose_v2`.
- The Gatus configuration initially monitors the Ansible Forum and Zuul tenants
  page once per minute, requiring HTTP 200 from both.
- The Gatus UI uses the Ansible Community mark, the `Ansible Community` header,
  a `System Monitoring Dashboard` subtitle, and the same status-dashboard
  heading as the reference image. Native UI buttons provide the right-side
  desktop navigation and mobile menu.
- Gatus and Caddy image references in `files/docker-compose.yaml` will use
  verified SHA256 digests rather than floating tags. Image updates will be an
  explicit digest change.

## Initial runtime files

`files/gatus-config.yaml`:

```yaml
web:
  address: 0.0.0.0
  port: 8080

storage:
  type: sqlite
  path: /data/gatus.db

ui:
  title: Ansible Community Status
  header: Ansible Community
  logo: https://raw.githubusercontent.com/ansible/logos/main/community-marks/Ansible-Community-Mark-Pool.png
  link: https://ansible.com
  dashboard-heading: Status Dashboard
  dashboard-subheading: Monitor the health of your endpoints in real-time
  buttons:
    - name: PyPI Status
      link: https://status.python.org/
    - name: Quay Status
      link: https://status.quay.io/
    - name: GitHub Status
      link: https://www.githubstatus.com/
    - name: Ansible Docs
      link: https://docs.ansible.com/

endpoints:
  - name: Ansible Forum
    group: Ansible Community
    url: https://forum.ansible.com
    interval: 1m
    conditions:
      - "[STATUS] == 200"
  - name: Zuul
    group: Ansible Community
    url: https://gateway-cloud-softwarefactory.apps.ocp.cloud.ci.centos.org/zuul/tenants
    interval: 1m
    conditions:
      - "[STATUS] == 200"
```

`files/docker-compose.yaml`:

```yaml
services:
  gatus:
    image: ghcr.io/twin/gatus@sha256:085ed63da963728965d00a3c78aa6167e3bf135218485b893201758e079e8415
    restart: unless-stopped
    environment:
      GATUS_CONFIG_PATH: /config/config.yaml
    volumes:
      - ./gatus-config.yaml:/config/config.yaml:ro
      - gatus-data:/data
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    expose:
      - "8080"

  caddy:
    image: docker.io/library/caddy@sha256:4851e54a46b206517c574821bb5cc67f170d2156041e9fbc4c9193b45e84a75b
    restart: unless-stopped
    depends_on:
      - gatus
    environment:
      STATUS_DOMAIN: ${STATUS_DOMAIN:?STATUS_DOMAIN is required}
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data
      - caddy-config:/config
    security_opt:
      - no-new-privileges:true

volumes:
  gatus-data:
  caddy-data:
  caddy-config:
```

The digests above are the OCI multi-platform image index digests resolved from
the Gatus `stable` and Caddy `2` tags on 2026-11-26. Both indexes include
Linux ARM64 images for the proposed EC2 instance. Image updates should resolve
and review new index digests, then change these pinned values in a pull request.

`files/Caddyfile`:

```caddyfile
{$STATUS_DOMAIN} {
  encode zstd gzip
  reverse_proxy gatus:8080
}
```

## Proposed repository files

```text
.
├── .gitignore
├── .python-version
├── ansible.cfg
├── pyproject.toml
├── uv.lock
├── requirements.yml
├── README.md
├── mkdocs.yml
├── .readthedocs.yaml
├── .github/
│   ├── CODEOWNERS
│   └── workflows/
│       ├── validate.yml
│       ├── provision.yml
│       └── deploy.yml
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── all.yml
├── files/
│   ├── Caddyfile
│   ├── docker-compose.yaml
│   └── gatus-config.yaml
├── docs/
│   ├── index.md
│   ├── deployment-architecture.md
│   └── adding-an-endpoint.md
└── playbooks/
    ├── provision.yml
    └── deploy.yml
```

### File responsibilities

- `.python-version` selects Python 3.14 for uv-managed environments.
- `pyproject.toml` is named `status`, declares version `0.0.0`, requires Python
  3.14, and declares
  `ansible-core` 2.22 and `boto3` as project-wide dependencies, `ansible-lint`
  in the `dev` dependency group, the documentation theme in the `docs`
  dependency group, and `package = false` for uv.
- `uv.lock` locks the Python dependencies managed by uv.
- `requirements.yml` installs the `amazon.aws` and `community.docker` Ansible
  collections.
- `group_vars/all.yml` holds reviewed, non-secret project and infrastructure
  defaults so Git remains the source of truth. Its proposed contents are shown
  below.
- `inventory/hosts.yml` provides the local Ansible inventory used for AWS
  provisioning.
- `playbooks/provision.yml` manages the SSM transfer bucket, instance
  role/profile, EC2 instance, and Elastic IP. It takes the externally managed
  subnet and security group IDs as inputs and runs only through the protected
  provisioning workflow.
- `playbooks/deploy.yml` configures the provisioned host over SSM and starts or
  updates the Compose project. It runs with the restricted deployment role.
- `files/docker-compose.yaml`, `files/Caddyfile`, and
  `files/gatus-config.yaml` are static service definitions copied unchanged to
  the host.
- `.github/CODEOWNERS` requires designated infrastructure owners to review
  provisioning playbooks, infrastructure defaults, and workflow changes;
  branch protection will require those reviews.
- `ansible.cfg`, `.gitignore`, and `README.md` provide project defaults,
  exclude local settings and environments, and document setup, the one-time
  AWS CLI OIDC bootstrap, and lifecycle commands.
- `.github/workflows/validate.yml`, `provision.yml`, and `deploy.yml` validate
  changes, provision the EC2 host and related resources through a protected
  role, and deploy app updates through a restricted role.
- `mkdocs.yml` configures MkDocs navigation and the Ansible theme.
- `.readthedocs.yaml` configures Read the Docs to build the MkDocs site using
  uv and the `docs` dependency group.
- `docs/index.md` is the documentation landing page;
  `docs/deployment-architecture.md` explains AWS, OIDC, SSM, Gatus, Caddy, and
  DNS responsibilities; `docs/adding-an-endpoint.md` explains how to add and
  submit a Gatus endpoint.

## Playbook design

All playbooks start from a local inventory with `localhost` using the local
connection and use `amazon.aws` modules for AWS API calls. EC2 provisioning uses
the protected infrastructure workflow and role; network resources are managed
elsewhere. Application deployment uses the restricted deployment role.

### `playbooks/provision.yml`

Runs against `localhost` and creates or reconciles the AWS resources in this
order:

1. Assert the required `SSM_TRANSFER_S3_BUCKET`, `EC2_SUBNET_ID`, and
   `EC2_SECURITY_GROUP_ID` values are present.
2. Create the private SSM transfer bucket with public access blocked, encryption
   enabled, and versioning disabled.
3. Create the EC2 SSM role and instance profile.
4. Resolve the current Ubuntu 24.04 ARM64 AMI through [Canonical's public SSM
   parameter](https://documentation.ubuntu.com/aws/aws-how-to/instances/build-cloudformation-templates/),
   then create or update the tagged EC2 instance in the supplied subnet and
   security group, with an encrypted gp3 root volume and the SSM instance
   profile.
5. Allocate and associate the Elastic IP. Wait until EC2 reports the instance
   as managed and online in SSM, then print its instance ID and Elastic IP.

This playbook owns EC2 and supporting AWS resource changes only. It does not
manage VPC, subnet, route, internet gateway, or security group resources, and it
does not install Docker or deploy the status page; those steps use the
restricted deployment role.

### `playbooks/deploy.yml`

Uses two plays. First, run on `localhost` to find exactly one running EC2
instance with this project's status role tags. Fail clearly if none or more than
one is found, then add that instance to an in-memory Ansible host group with
`amazon.aws.aws_ssm`, its instance ID, AWS region, and the SSM transfer bucket.
Second, connect to that host over SSM, wait for the connection, install Docker
Engine, the Compose plugin, and the Python Docker SDK, create `project_src`, and
copy the three static files from `files/`. Run
`community.docker.docker_compose_v2` with `project_src` and
`STATUS_DOMAIN: "{{ status_domain }}"` in the task environment. The playbook
does not call AWS APIs that can change networking or security groups.

## Dependency configuration sketch

```toml
[project]
name = "status"
version = "0.0.0"
requires-python = ">=3.14,<3.15"
dependencies = [
  "ansible-core>=2.22,<2.23",
  "boto3",
]

[dependency-groups]
dev = ["ansible-lint>=26.11.1"]
docs = ["mkdocs-ansible>=26.4.0"]

[tool.uv]
package = false
```

## Variable inventory and secret handling

`group_vars/all.yml` contains the non-secret defaults shared by the local
provisioning inventory and the playbooks. Account- and workflow-specific values
remain GitHub Environment variables or are created dynamically at runtime.

Proposed `group_vars/all.yml`:

```yaml
---
project_name: status
aws_region: eu-central-1
status_domain: status.ansible.community
project_src: /opt/status

ec2_instance_type: t4g.small
ec2_ami_ssm_parameter: /aws/service/canonical/ubuntu/server/noble/stable/current/arm64/hvm/ebs-gp3/ami-id
ec2_root_volume_size_gib: 16

ssm_instance_role_name: status-ec2-ssm
ssm_transfer_bucket_name: "{{ lookup('ansible.builtin.env', 'SSM_TRANSFER_S3_BUCKET') }}"
ec2_subnet_id: "{{ lookup('ansible.builtin.env', 'EC2_SUBNET_ID') }}"
ec2_security_group_id: "{{ lookup('ansible.builtin.env', 'EC2_SECURITY_GROUP_ID') }}"

aws_resource_tags:
  Project: "{{ project_name }}"
  Role: status
  ManagedBy: Ansible
  Environment: production

```

The instance profile uses the same name as `ssm_instance_role_name`, avoiding
two values for one resource pair. The playbook selects the profile and attaches
the AWS managed `AmazonSSMManagedInstanceCore` policy. The `SSM_TRANSFER_S3_BUCKET`
environment variable and the externally managed subnet and security group IDs
must be set in the `infrastructure` Environment before Ansible runs. The
provisioning playbook asserts these values are non-empty before creating
resources.

GitHub Environment variables are configuration, not credentials:

| Variable                 | Environment(s)   | Purpose                                                                       |
| ------------------------ | ---------------- | ----------------------------------------------------------------------------- |
| `AWS_REGION`             | Both             | Region for OIDC setup; keep in sync with `aws_region`.                        |
| `SSM_TRANSFER_S3_BUCKET` | Both             | Same unique private bucket name in both environments; used for SSM transfers. |
| `EC2_SUBNET_ID`          | `infrastructure` | Existing subnet in which to launch the status instance.                       |
| `EC2_SECURITY_GROUP_ID`  | `infrastructure` | Existing security group to attach to the status instance.                     |
| `AWS_PROVISION_ROLE_ARN` | `infrastructure` | OIDC role ARN for EC2 and supporting resource provisioning.                   |
| `AWS_DEPLOY_ROLE_ARN`    | `production`     | OIDC role ARN for routine application deployment.                             |

The bucket name identifies a resource; it does not grant access. The bucket
will block public access, and the OIDC roles will have narrowly scoped bucket
permissions. No static AWS keys or GitHub secrets are needed. OIDC supplies
temporary AWS credentials at job runtime.

Ansible connection values are assembled for the discovered EC2 instance by
`deploy.yml`; they do not belong in `group_vars/all.yml` because the local
controller play also uses that file:

| Runtime variable              | Value source                                              |
| ----------------------------- | --------------------------------------------------------- |
| `ansible_connection`          | Set to `amazon.aws.aws_ssm` on the in-memory host.        |
| `ansible_aws_ssm_instance_id` | EC2 instance ID discovered by the local play.             |
| `ansible_aws_ssm_bucket_name` | `ssm_transfer_bucket_name` from `SSM_TRANSFER_S3_BUCKET`. |
| `STATUS_DOMAIN`               | `status_domain`, passed as task environment to Compose.   |

## GitOps and GitHub Actions

- All third-party Actions will be pinned to full commit SHAs, with a version
  comment beside each pin. The `setup-uv` action will use the current verified
  release pin and read Python 3.14 from this project's configuration.
- GitHub Actions will authenticate to AWS using GitHub OIDC and assume separate
  narrowly scoped IAM roles for short-lived credentials. Each trust policy will
  restrict access to this repository and its corresponding GitHub Environment.
- The OIDC provider and both roles are created once using documented AWS CLI
  commands. After bootstrap, workflows use OIDC and do not need static AWS keys.
- `provision.yml` runs only by manual dispatch from the protected default branch
  and uses the `infrastructure` Environment with required reviewers. It manages
  the EC2 instance and related resources, using externally managed subnet and
  security group IDs; it cannot change network resources.
- `deploy.yml` uses the `production` Environment and the restricted role. Its
  AWS policy allows SSM access to the tagged status instance and required S3
  transfers, but grants no infrastructure mutation permissions.
- Branch protection requires code-owner review for changes to provisioning
  playbooks, infrastructure defaults, and workflows. Required reviews apply
  before either workflow can run changed code.
- The deployment workflow installs the AWS Session Manager plugin and uses the
  `amazon.aws.aws_ssm` connection. The EC2 instance runs the SSM Agent and has
  the SSM instance role. Ansible's SSM connection requires a private S3 bucket
  for file transfer; manage the bucket in Ansible, block public access, and
  disable versioning so transferred files do not persist in object history.

### `validate.yml`

- Runs on pull requests and pushes to the default branch.
- The default branch requires this validation workflow to pass before merge.
- Requests only `contents: read`; it has no AWS OIDC permission or deployment
  secrets.
- Checks out the repository, installs uv with `astral-sh/setup-uv`, and enables
  its dependency cache keyed by `uv.lock`.
- Runs `uv sync --locked --all-groups`; uv selects Python 3.14 from
  `.python-version`. It then installs the pinned Ansible collections
  from `requirements.yml`, then runs `uv run ansible-lint`, Ansible syntax
  checks, and `uv run mkdocs build --strict`.

### `provision.yml`

- Runs only by manual dispatch from the protected default branch; it does not
  run on pull requests or ordinary pushes.
- Uses the protected GitHub `infrastructure` Environment with required
  reviewers and branch restrictions.
- Receives `id-token: write` only in its provisioning job, assumes
  `AWS_PROVISION_ROLE_ARN`, exports `AWS_REGION`, `SSM_TRANSFER_S3_BUCKET`,
  `EC2_SUBNET_ID`, and `EC2_SECURITY_GROUP_ID` to Ansible, and runs
  `playbooks/provision.yml`.
- The provisioning role can create or modify the EC2 instance, Elastic IP,
  instance profile, and SSM transfer bucket. It does not manage VPCs, subnets,
  routes, internet gateways, or security groups.

### `deploy.yml`

- Runs after a push to the protected deployment branch and supports a manual
  `workflow_dispatch` trigger. It does not run for pull requests and does not
  provision or modify AWS networking.
- Uses a protected GitHub `production` environment with required reviewers and
  branch restrictions. Deployment jobs are serialized so two runs cannot
  update the host at once.
- Checks out the repository, sets up uv with `setup-uv`, runs
  `uv sync --locked --no-default-groups` (using Python 3.14 from
  `.python-version`), and installs the same Ansible collections.
- Installs the AWS Session Manager plugin on the runner, then uses
  `aws-actions/configure-aws-credentials` with `id-token: write` to assume the
  deployment role. The workflow has no static AWS access keys.
- Runs `playbooks/deploy.yml` with AWS region and SSM transfer bucket supplied
  from reviewed GitHub Environment variables. `status_domain`, `project_src`,
  and infrastructure sizing come from tracked `group_vars/all.yml`. The playbook
  discovers the EC2 instance and deploys to it over SSM.
- Only the deployment job receives `id-token: write`. The AWS trust policy
  matches the repository's `production` environment; GitHub environment
  protection restricts which branches can enter that environment.

The workflow outline will follow this shape (all Action references will be
full-SHA pinned in the actual workflow):

```yaml
permissions:
  contents: read

jobs:
  deploy:
    environment: production
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@<reviewed-full-commit-SHA>
      - uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          enable-cache: true
          cache-dependency-glob: uv.lock
      - run: uv sync --locked
      - run: uv run ansible-galaxy collection install -r requirements.yml
      - name: Install the AWS Session Manager plugin
        run: <install the pinned AWS plugin package and verify its checksum>
      - uses: aws-actions/configure-aws-credentials@<reviewed-full-commit-SHA>
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}
      - name: Deploy with Ansible over SSM
        env:
          AWS_REGION: ${{ vars.AWS_REGION }}
          SSM_TRANSFER_S3_BUCKET: ${{ vars.SSM_TRANSFER_S3_BUCKET }}
        run: >-
          uv run ansible-playbook playbooks/deploy.yml
          -e "aws_region=$AWS_REGION"
```

## MkDocs and Read the Docs

- Store the public documentation source under `docs/` and configure its
  navigation in the root `mkdocs.yml`.
- Install `mkdocs-ansible` in the uv `docs` dependency group and set
  `theme.name: ansible`. This is the Ansible-maintained MkDocs theme based on
  Material.
- Configure `.readthedocs.yaml` with the MkDocs builder and uv's native
  `python.install` method, syncing the `docs` group from `pyproject.toml` and
  `uv.lock`. Read the Docs will build and publish the documentation on pushes
  after the project is connected there.
- Build the same site in `validate.yml` with `uv run mkdocs build --strict`, so
  broken navigation and MkDocs warnings fail pull-request validation.
- The `adding-an-endpoint.md` guide will show the endpoint YAML fields, how to
  set a useful interval and conditions, how to keep names/groups consistent,
  and the pull-request deployment flow. The architecture page will distinguish
  the DNS and network resources managed externally from the EC2 infrastructure
  managed here.

The planned MkDocs navigation is:

```yaml
site_name: Ansible Community Status
theme:
  name: ansible
nav:
  - Overview: index.md
  - Deployment architecture: deployment-architecture.md
  - Add a monitoring endpoint: adding-an-endpoint.md
```

Read the Docs will use its native uv integration to sync the `docs` dependency
group and then build the root `mkdocs.yml` configuration:

```yaml
version: 2
build:
  os: ubuntu-26.04
  tools:
    python: "3.14"
python:
  install:
    - method: uv
      command: sync
      groups:
        - docs
mkdocs:
  configuration: mkdocs.yml
```

Read the Docs currently lists Python 3.14 as its newest supported build
interpreter, so the project uses Python 3.14 for both development and RTD builds.

## Deployment prerequisites

- An AWS provisioning role with permissions for the EC2 instance, Elastic IP,
  SSM bucket, and instance profile. GitHub Actions assumes it only through the
  protected infrastructure Environment.
- An existing subnet and security group in the target VPC, supplied as
  `EC2_SUBNET_ID` and `EC2_SECURITY_GROUP_ID` in the protected `infrastructure`
  Environment. The external network must route internet traffic and allow
  inbound TCP 80/443 and UDP 443, with no inbound SSH rule.
- A separate AWS deployment role with permissions for SSM access to the status
  instance and SSM transfer bucket operations. It cannot mutate infrastructure.
- Initial operator AWS credentials to bootstrap the GitHub OIDC roles. These are
  not stored in the repository or used by regular GitHub Actions runs.
- The one-time AWS CLI bootstrap creates both GitHub OIDC roles and their
  environment-scoped trust policies.
- An external DNS A record for `status_domain` pointing to the Elastic IP.
- Internet reachability to ports 80 and 443 on the instance.

## Lifecycle

- Install Python dependencies with uv and install the Ansible collections from
  `requirements.yml`.
- Review tracked infrastructure defaults in `group_vars/all.yml`; configure
  `AWS_REGION` and `SSM_TRANSFER_S3_BUCKET` in both protected GitHub Environments,
  `EC2_SUBNET_ID` and `EC2_SECURITY_GROUP_ID` in `infrastructure`,
  `AWS_PROVISION_ROLE_ARN` in `infrastructure`, and `AWS_DEPLOY_ROLE_ARN` in
  `production`.
- Run the documented AWS CLI bootstrap commands once with operator credentials
  to create the GitHub OIDC provider and both roles.
- Run the manually dispatched provisioning workflow and approve it in the
  `infrastructure` Environment. It provisions the EC2 instance and supporting
  resources in the supplied subnet and security group, then prints the Elastic
  IP. Create the external DNS A record for `status_domain`.
- Merge changes to the protected deployment branch and approve the GitHub
  `production` Environment deployment. The routine workflow assumes only the
  restricted role, connects to EC2 over SSM, and deploys the application.
- Re-run deploy to apply configuration changes and pull the digest-pinned
  containers.
