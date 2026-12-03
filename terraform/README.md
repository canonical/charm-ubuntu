# Terraform module for ubuntu

This is a Terraform module facilitating the deployment of the ubuntu charm using
the [Juju Terraform provider](https://github.com/juju/terraform-provider-juju).
For more information, refer to the
[documentation](https://registry.terraform.io/providers/juju/juju/latest/docs)
for the Juju Terraform provider.

## Requirements

- Terraform >= 1.0
- Juju Terraform provider >= 1.0.0, < 3.0.0
- A Juju 3.x or later controller
- An existing Juju model

## API

### Inputs

| Name                 | Type        | Description                                                        | Default          | Required |
|----------------------|-------------|--------------------------------------------------------------------|------------------|:--------:|
| `app_name`           | string      | Name for the deployed application                                  | `"ubuntu"`       |          |
| `base`               | string      | Operating system base for the charm (e.g. ubuntu@26.04)            | `null`           |          |
| `channel`            | string      | Charm channel to deploy from                                       | `"latest/stable"` |          |
| `config`             | map(string) | Map of charm configuration options                                 | `{}`             |          |
| `constraints`        | string      | Constraints string for the charm deployment                        | `null`           |          |
| `model_uuid`         | string      | UUID of the Juju model to deploy the charm into                    |                  |    Y     |
| `revision`           | number      | Charm revision to deploy. Null deploys the latest on given channel | `null`           |          |
| `storage_directives` | map(string) | Map of storage directives for the charm deployment                 | `{}`             |          |
| `units`              | number      | Number of application units to deploy                              | `1`              |          |

### Outputs

| Name          | Description                              |
|---------------|------------------------------------------|
| `application` | The deployed `juju_application` resource |
| `provides`    | Map of the provided integration endpoints |

The `provides` output exposes the following integration endpoints.
Each entry in `provides` is an object with three attributes:

- `kind` — the type of the entry.
- `name` — the name of the deployed application that owns the endpoint.
- `endpoint` — the integration endpoint name to reference when integrating applications.

| Key         | Kind         | Name                           | Endpoint     |
|-------------|--------------|--------------------------------|--------------|
| `juju_info` | `"endpoint"` | `juju_application.ubuntu.name` | `juju-info`  |

## Usage

Ensure that Terraform is aware of the Juju model dependency of the charm module.

```hcl
module "ubuntu" {
  source     = "git::https://github.com/canonical/charm-ubuntu//terraform"
  model_uuid = juju_model.my_model.uuid
}
```

To deploy this module with its required dependency, you can run the following
command:

```shell
terraform apply -var="model_uuid=<MODEL_UUID>" -auto-approve
```
