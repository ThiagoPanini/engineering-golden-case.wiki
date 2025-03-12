# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "infra_aws_get_b3_active_tickers" {
  source = "git::https://github.com/ThiagoPanini/engineering-golden-case.git?ref=infra/aws/get-b3-active-tickers/v0.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.4 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | ~> 5.50 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | ~> 5.50 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_aws_dynamodb_table"></a> [aws\_dynamodb\_table](#module\_aws\_dynamodb\_table) | git::https://github.com/ThiagoPanini/tf-modules-showcase.git | aws/dynamodb-table/v0.1.1 |
| <a name="module_aws_iam_role"></a> [aws\_iam\_role](#module\_aws\_iam\_role) | git::https://github.com/ThiagoPanini/tf-modules-showcase.git | aws/iam-role/v0.1.0 |

## Resources

| Name | Type |
|------|------|
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_dynamodb_tickers_info_table_attributes"></a> [dynamodb\_tickers\_info\_table\_attributes](#input\_dynamodb\_tickers\_info\_table\_attributes) | Lista de atributos indexados (hash ou range key) associados à tabela | `list(map(string))` | <pre>[<br/>  {<br/>    "name": "code",<br/>    "type": "S"<br/>  },<br/>  {<br/>    "name": "dt_extracted",<br/>    "type": "S"<br/>  }<br/>]</pre> | no |
| <a name="input_dynamodb_tickers_info_table_billing_mode"></a> [dynamodb\_tickers\_info\_table\_billing\_mode](#input\_dynamodb\_tickers\_info\_table\_billing\_mode) | Tipo de cobrança associada ao consumo dos itens da tabela criada | `string` | `"PAY_PER_REQUEST"` | no |
| <a name="input_dynamodb_tickers_info_table_hash_key"></a> [dynamodb\_tickers\_info\_table\_hash\_key](#input\_dynamodb\_tickers\_info\_table\_hash\_key) | Nome da variável associada como Hash Key da tabela | `string` | `"code"` | no |
| <a name="input_dynamodb_tickers_info_table_name"></a> [dynamodb\_tickers\_info\_table\_name](#input\_dynamodb\_tickers\_info\_table\_name) | Nome da tabela a ser criada no DynamoDB para armazenar informações básicas de tickers listados na B3 | `string` | `"tbl_egc_b3_active_tickers"` | no |
| <a name="input_dynamodb_tickers_info_table_range_key"></a> [dynamodb\_tickers\_info\_table\_range\_key](#input\_dynamodb\_tickers\_info\_table\_range\_key) | Nome da variável associada como Range Key da tabela | `string` | `"dt_extracted"` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2025-03-12)

- [PR #3](https://github.com/ThiagoPanini/engineering-golden-case/pull/3) - `get-b3-active-tickers:` Infra Terraform para criação de role e policies IAM
- feat: definindo recursos para criação de tabela no DynamoDB
- feat: definindo implementação de DynamoDB
- feat: definindo implementação de policies e role IAM
- chore: configurando restrições de versões do projeto
- feat: definindo variáveis do módulo Terraform
- chore: iniciando declaração de Lambda
- feat: definindo policy para acesso ao DynamoDB
- chore: atualizando diretório para armazenamento de assets do IAM
- chore: adicionando zip de layers e de lambda package

## `v0.0.1` (2025-03-05)

- [PR #1](https://github.com/ThiagoPanini/engineering-golden-case/pull/1) - MVP de módulo de infraestrutura para coleta de ativos da B3
- chore: alterando nome do módulo para coleta de infos da B3