# Hi, I'm Dmytro Korkhov

**DevOps & Cloud Infrastructure Engineer | Charlotte, NC area**

I work on Linux infrastructure, CI/CD pipelines, and production troubleshooting. I started in embedded systems, where I learned to follow a problem across hardware, firmware, and software. I take the same approach to infrastructure: trace the failure, fix the cause, and verify the result.

## Selected work

### Production e-commerce migration | DigitalOcean

Migrated a live Laravel and Nuxt application from a Docker-based setup to a new Linux server on DigitalOcean.

- Configured Nginx and PHP-FPM for Laravel, PM2 for Nuxt, and Redis queue workers for background jobs.
- Investigated why payment callbacks stopped arriving after the cutover. Traced the requests through Nginx logs and corrected Cloudflare rules to restore webhook delivery.

### Container and front-end releases | AWS

Supported an AWS development release workflow for a web application.

- Used GitHub Actions to build Docker images, push them to Amazon ECR, and deploy the application to Amazon ECS.
- Worked with the front-end release workflow that published build assets to Amazon S3 and served them through CloudFront.

The projects above are described without client names, private source code, or internal infrastructure details.

## Technical skills

| Area | Tools and experience |
| --- | --- |
| Cloud infrastructure | AWS: EC2, ECS, ECR, S3, CloudFront, RDS, IAM; DigitalOcean |
| Linux and web infrastructure | Ubuntu, Debian, Nginx, Apache, PHP-FPM, PM2, Cloudflare, DNS, TLS |
| CI/CD and automation | GitHub Actions, Jenkins, GitLab CI/CD, Git, Bash |
| Infrastructure as code and configuration | Terraform, Ansible |
| Containers and orchestration | Docker, Docker Compose, Kubernetes, Helm |
| Monitoring and troubleshooting | CloudWatch, Prometheus, Grafana, Sentry, application and proxy logs |
| Databases and queues | MySQL, MariaDB, Redis, Laravel queue workers |
| Networking | TCP/IP, HTTP/HTTPS, DNS, TLS, reverse proxies, firewalls |
| Programming and scripting | Bash, Python |
| Embedded systems | C/C++ firmware, schematic capture and PCB design in Altium Designer, prototype testing and debugging |

## Education and training

- **Master’s and Bachelor’s degrees in Telecommunications and Radio Engineering**, Kharkiv National University of Radio Electronics, Ukraine.
- **DevOps training**, PASV Programming Academy and SoftServe Academy.

## Portfolio roadmap

- **Production migration case study:** Document the architecture, cutover checks, and how I traced the payment webhook failure.
- **AWS deployment lab:** Deploy a containerized application using Terraform and GitHub Actions, with a documented rollback procedure.
- **Kubernetes observability lab:** Use Helm to deploy a sample application and build dashboards and alerts with Prometheus and Grafana.

## Career interests

I'm open to DevOps, SRE, and cloud infrastructure roles in the Charlotte area and to remote roles across the U.S. I'm especially interested in teams that automate releases and give engineers responsibility for how services run after deployment.

## Contact

[Connect with me on LinkedIn](https://www.linkedin.com/in/dmytro-korkhov/)
