# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "null_random" {
  source = "git::ssh://git@github.com/imardinivx/tf-modules-releases-demo.git?ref=null/random/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_random"></a> [random](#provider\_random) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [random_string.random](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_length"></a> [length](#input\_length) | The length of the string | `string` | `16` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_random_string"></a> [random\_string](#output\_random\_string) | Random string value |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-10)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/imardinivx/tf-modules-releases-demo/pull/1)** - feat: improve s3-bucket-object comment