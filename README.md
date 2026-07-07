# DevOps Final Project — Automated Website Deployment

**Jenkins Pipeline that provisions a cloud server with Terraform and deploys a website with Ansible.**

Submitted by: Asaf Moradi | DevOps Course Final Assignment

---

## Architecture

```
GitHub  ──►  Jenkins Pipeline  ──►  Terraform (AWS EC2 + SG + Key Pair)
                                        │
                                        ▼
                                  Ansible Playbook (Nginx + site files)
                                        │
                                        ▼
                              Validation (curl → HTTP 200)
```

The pipeline is fully automated: one click in Jenkins creates the infrastructure, deploys the website, and validates that it is live. Running the pipeline with `ACTION=destroy` tears everything down.

## Repository Structure

```
.
├── Jenkinsfile            # Pipeline definition (declarative)
├── terraform/
│   ├── main.tf            # EC2 instance, security group, key pair, auto-generated Ansible inventory
│   ├── variables.tf       # Region, instance type, SSH key paths
│   └── outputs.tf         # Public IP + website URL
├── ansible/
│   ├── site.yml           # Installs Nginx, copies site files, verifies HTTP 200
│   └── ansible.cfg        # Inventory path, disable host key checking
└── website/
    └── index.html         # The static website content
```

## How It Works — Stage by Stage

1. **Checkout from GitHub** — Jenkins pulls this repository.
2. **Terraform Init/Plan/Apply** — provisions on AWS:
   - EC2 instance (Ubuntu 22.04, t2.micro — Free Tier)
   - Security Group allowing SSH (22) and HTTP (80)
   - Key Pair from the local SSH public key
   - Terraform also writes `ansible/inventory.ini` automatically with the new server's public IP (`local_file` resource) — this is what connects Terraform to Ansible.
3. **Ansible — Deploy Website** — the playbook waits for SSH, installs Nginx, copies `website/` to `/var/www/html`, enables the service, and checks `http://localhost` returns 200 from inside the server.
4. **Validation** — Jenkins reads the `website_url` Terraform output and curls it from outside until it receives HTTP 200 (up to 10 attempts). The build fails if the site is not reachable.

## Prerequisites (on the Jenkins machine)

- Jenkins with the **Pipeline** and **Git** plugins
- `terraform`, `ansible` and `curl` installed and on PATH
- An SSH key pair (`ssh-keygen -t rsa -b 4096`) at `~/.ssh/id_rsa`
- AWS credentials stored in Jenkins as **Secret text** credentials:
  - `aws-access-key-id`
  - `aws-secret-access-key`

## Running the Pipeline

1. Create a **Pipeline** job in Jenkins → *Pipeline script from SCM* → point at this repository (`Jenkinsfile` at repo root).
2. Click **Build with Parameters** → `ACTION = apply`.
3. When the build is green, open the URL printed in the *Validation* stage — the website is live.
4. To remove all AWS resources: run again with `ACTION = destroy`.

## Validation Evidence

The final stage prints:

```
Attempt 1 -> HTTP 200
SUCCESS: Website is accessible at http://<public-ip>
```

## Security Notes

- No secrets are committed to the repository — AWS keys come from the Jenkins Credentials store, SSH keys stay on the Jenkins machine (`.gitignore` blocks state files, tfvars and keys).
- The security group only opens ports 22 and 80.

## Bonus Features (beyond the assignment requirements)

- **Destroy mode** — the same pipeline can tear down the entire environment (`ACTION=destroy`), preventing unnecessary AWS costs.
- **Automatic inventory** — Terraform generates the Ansible inventory, so no manual IP copying is ever needed.
- **Double validation** — the site is checked both from inside the server (Ansible `uri` module) and from the internet (Jenkins curl loop with retries).
- **Idempotency** — both Terraform and Ansible can be re-run safely with no side effects.
