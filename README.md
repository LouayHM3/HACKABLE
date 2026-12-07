# Cascade Mirror

Cascade Mirror is a fictional package-mirror dashboard and an intentionally vulnerable AWS security lab. It models a small service with a Flask web app, an internal CI worker, and AWS infrastructure defined in Terraform. The dashboard uses fictional package and service data.

![Cascade Mirror dashboard](docs/img/home.png)

## Project structure

| Directory | Contents |
| --- | --- |
| `web/` | Flask application, SQLite-backed data, HTML templates, and static assets |
| `ci-worker/` | Container definition and configuration for the internal CI worker |
| `deploy/terraform/` | AWS infrastructure definitions for compute, networking, storage, and identity |
| `docs/img/` | Screenshots of the dashboard and admin interface |

## Defensive review

Use the architecture to discuss how trust boundaries should work in a package mirror:

- **Web application:** Validate inputs, use parameterized queries, and enforce authorization on the server.
- **Artifact storage:** Separate public package assets from internal artifacts and verify that bucket policies match their intended audience.
- **Cloud identity:** Grant workload roles the minimum permissions they need and require IMDSv2 on EC2.
- **Worker isolation:** Restrict network access and privileges between the public web service and internal worker.

The lab contains intentional security weaknesses. Keep any running instance in an isolated environment with synthetic data and restricted network access.

## License

[MIT](LICENSE) © 2026 Taha Marouani and Louay Hammoudi.
