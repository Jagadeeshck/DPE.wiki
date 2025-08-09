# Welcome to the Data Platform Framework (DPE)

The **Data Platform Framework (DPE)** is a modular and cloud agnostic toolkit for building complete data platforms across AWS, Google Cloud Platform, and Azure with just a few configuration choices. It abstracts common data platform components into reusable Terraform modules and configuration management roles so that you can assemble a bespoke platform tailored to your needs.

## Key Features

- **Multi cloud support:** Deploy Kafka (or cloud‑native streaming services), relational databases, search layers, object storage, Spark clusters and observability on AWS, GCP or Azure. Each component can be individually enabled or disabled via a configuration file.
- **Configuration‟driven deployments:** Provide your cloud provider, account details, required components and observability backend in a single YAML or JSON file. The `scripts/deploy.py` tool converts this into Terraform variables and orchestrates provisioning and configuration using Ansible or Puppet.
- **Observability built‑in:** Instrumented with OpenTelemetry by default. Supports Elastic Observability (recommended) as the primary backend for logs, metrics and traces. Grafana and OpenSearch remain available as secondary options.
- **Security by design:** Encryption at rest and in transit is enabled for all supported services; least‑privilege IAM roles and security groups are enforced. Sensitive configuration such as database passwords is handled via secrets managers (future work) and never stored in plaintext.
- **Modular configuration management:** Choose between Ansible and Puppet for post‑provisioning configuration of Kafka, databases, search and Spark. If neither is selected, sample shell scripts are provided.
- **Extensibility & roadmap:** Future releases will add support for Kubernetes‑based deployments (EKS, GKE, AKS) with Helm charts for observability and Spark, integration with AI/ML services (SageMaker, Vertex AI, Azure ML) for predictive scaling and anomaly detection, and a richer CLI/GUI for generating configuration files.

## Getting Started

1. **Clone the repository.**
2. Copy `config/config.example.yaml` to a new file and set your desired `cloud_provider`, account details, region, enabled services (Kafka, relational database, search, object storage, Spark) and observability backend (`elasticsearch` is recommended).
3. Run `python3 scripts/deploy.py path/to/your_config.yaml` to generate a `terraform.auto.tfvars.json` file and kick off the deployment workflow.
4. Initialise and apply Terraform in the appropriate module (e.g., `terraform/aws`):  
   ```
   cd terraform/<provider>
   terraform init
   terraform apply
   ```
5. After provisioning, the Ansible or Puppet roles selected in your configuration will configure the services; otherwise run the provided scripts manually.

See the `docs/` directory in this repository for detailed module descriptions and configuration reference.

## Architecture Overview

The framework provisions the following components (as enabled):

- **Streaming:** Apache Kafka (MSK) on AWS, Pub/Sub on GCP, or Event Hubs on Azure.
- **Relational storage:** Amazon RDS (PostgreSQL), Cloud SQL for PostgreSQL, or Azure PostgreSQL Flexible Server.
- **Search layer:** Amazon OpenSearch Service or compute instances running Elasticsearch/OpenSearch on GCP and Azure. Elasticsearch is the recommended backend for observability.
- **Object storage:** S3, Cloud Storage, or Azure Storage accounts.
- **Compute & ETL:** Managed Spark services such as EMR and Dataproc, with Azure support coming soon. Future work includes Kubernetes support.
- **Observability:** Elastic Observability (recommended), Grafana, or OpenSearch, all instrumented via OpenTelemetry.

## Vision and Benefits

The DPE aims to make building data platforms repeatable, secure and cloud agnostic. By encapsulating best practices in modular code, it reduces the time to provision environments, encourages consistency across teams, and lowers operational risk. It also gives you the freedom to mix and match services across providers or implement hybrid strategies for resilience and cost optimisation. With built‑in observability and a focus on security, DPE helps you move from proof‑of‑concept to production quickly while maintaining governance.

---

Feel free to contribute by submitting pull requests or opening issues for new features and improvements. See the **Issues** tab for the current roadmap.
