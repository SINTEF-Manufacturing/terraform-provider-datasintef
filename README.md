# terraform-provider-datasintef

Terraform provider for the DataSintef API. Use it to manage datahubs, the service instances inside them (Grafana, MinIO, PostgreSQL, RabbitMQ, JupyterHub, webapps, gateways), and permissions on both.

## Usage

```terraform
terraform {
  required_providers {
    datasintef = {
      source = "SINTEF-Manufacturing/datasintef"
    }
  }
}

provider "datasintef" {
  environment = "dev" # dev, stg or prod
}

resource "datasintef_datahub" "example" {
  alias       = "my-research-hub"
  name        = "My Research Hub"
  description = "Datahub for the ACME research project."
  project_id  = "12345"
}
```

## Authentication

Use one of the following:

- **OAuth2 client credentials:** set `DATASINTEF_CLIENT_ID` and `DATASINTEF_CLIENT_SECRET`. Use this for CI and automation.
- **Bearer token:** set `DATASINTEF_BEARER_TOKEN` to a JWT copied from the browser after you log in. Use this for local development only.

`DATASINTEF_ENVIRONMENT` and `DATASINTEF_HOST` can be used in place of the `environment` and `host` provider arguments.

## Documentation

- [Provider configuration](docs/index.md)
- Resources: [datahub](docs/resources/datahub.md), [datahub_permission](docs/resources/datahub_permission.md), [service_permission](docs/resources/service_permission.md), [grafana](docs/resources/grafana.md), [minio](docs/resources/minio.md), [postgresql](docs/resources/postgresql.md), [rabbitmq](docs/resources/rabbitmq.md), [jupyterhub](docs/resources/jupyterhub.md), [webapp](docs/resources/webapp.md), [hubgateway](docs/resources/hubgateway.md), [edgegateway](docs/resources/edgegateway.md)
