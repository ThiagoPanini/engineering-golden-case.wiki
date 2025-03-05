# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "infra_aws_get_b3_active_tickers" {
  source = "git::https://github.com/ThiagoPanini/engineering-golden-case.git?ref=infra/aws/get-b3-active-tickers/v0.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_dynamodb_table.tickers_info](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_dynamodb_tickers_info_table_billing_mode"></a> [dynamodb\_tickers\_info\_table\_billing\_mode](#input\_dynamodb\_tickers\_info\_table\_billing\_mode) | Tipo de cobrança associada ao consumo dos itens da tabela criada | `string` | `"PAY_PER_REQUEST"` | no |
| <a name="input_dynamodb_tickers_info_table_hash_key"></a> [dynamodb\_tickers\_info\_table\_hash\_key](#input\_dynamodb\_tickers\_info\_table\_hash\_key) | Nome da variável associada como Hash Key da tabela | `string` | `"code"` | no |
| <a name="input_dynamodb_tickers_info_table_name"></a> [dynamodb\_tickers\_info\_table\_name](#input\_dynamodb\_tickers\_info\_table\_name) | Nome da tabela a ser criada no DynamoDB para armazenar informações básicas de tickers listados na B3 | `string` | `"tbl_b3_tickers_info"` | no |
| <a name="input_dynamodb_tickers_info_table_range_key"></a> [dynamodb\_tickers\_info\_table\_range\_key](#input\_dynamodb\_tickers\_info\_table\_range\_key) | Nome da variável associada como Range Key da tabela | `string` | `"dt_extracted"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.0.1` (2025-03-05)

- [PR #1](https://github.com/ThiagoPanini/engineering-golden-case/pull/1) - MVP de módulo de infraestrutura para coleta de ativos da B3
- chore: alterando nome do módulo para coleta de infos da B3