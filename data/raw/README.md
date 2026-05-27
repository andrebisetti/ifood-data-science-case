# Dados Brutos

Os arquivos de dados são fornecidos pelo iFood como parte do case técnico.

## Origem

O case técnico referencia as seguintes URLs para download:

```
s3://ds-technical-evaluation-source/profile.json
s3://ds-technical-evaluation-source/offers.json
s3://ds-technical-evaluation-source/transactions.json
```

> **Nota:** As URLs acima estavam inativas no momento da execução deste case.
> Os arquivos foram obtidos diretamente com o recrutador responsável.
> Para reproduzir o projeto, solicite os arquivos ao iFood e coloque-os nesta pasta.

## Schema esperado

| Arquivo | Registros | Descrição |
|---|---|---|
| `profile.json` | 17.000 | Cadastro dos clientes (age, gender, credit_card_limit, registered_on) |
| `offers.json` | 10 | Catálogo de ofertas (offer_type, min_value, duration, channels, discount_value) |
| `transactions.json` | 306.534 | Eventos de ofertas e transações (offer received, viewed, completed, transaction) |

## Caminho no Databricks

Após obter os arquivos, coloque-os em:

```
/Volumes/workspace/default/ifood_case/
├── profile.json
├── offers.json
└── transactions.json
```

> Os notebooks não modificam os arquivos desta pasta. O dataset transformado é salvo separadamente em [`data/processed/`](../processed/).
