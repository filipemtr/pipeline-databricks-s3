# Job de ETL no Databricks (AWS S3)

Pipeline ETL automatizado desenvolvido na estrutura do Databricks e armazenamento dos dados em bucket S3. (AWS)

---

## Visão Geral 🗄️

Essse mini-projeto implementa um fluxo completo de **Extração, Transformação e Carga (ETL)** usando Python e armazena cada etapa em pastas de um bucket S3 na AWS.
Orquestrado de hora em hora pelo Job do Databricks, com tratamento de erros, retries e envio de e-mail em caso de falha.
Feito em arquitetura Medallion (Bronze, Silver e Gold)
![Job](imgs/job_databricks.png)

### Extract

Consome dados climáticos de um CSV de vendas na camada Raw do bucket.

### Transform

Padroniza os dados necessários para a camada Silver e deixa em formato amigável para análises posteriores em formatos de Delta na tabela Gold.
![ETL](imgs/bronze_to_silver.png)

### Load

Armazena os dados processados e prontos nas camadas silver e gold, prontos para projetos de BI e insights. 

---

## Tech Stack

* Python
* PySpark
* Databricks
* Delta Lake
* Data Lakehouse
* AWS (S3)
* Jobs

---

## Estrutura do Bucket

```
datalake-filipe-teste
├── raw/
|     └── sales.csv
├── bronze/
|     └── bronzelayer.delta
├── silver/
|     └── silverlayer.delta
├── gold
|     └── sales.delta
|     └── dates.delta
|     └── location.delta
|     └── product_info.delta
|     └── payment_method.delta
```
![Bucket](imgs/bucket_architecture.png)

---

## Funcionalidades ⚒️ 

* Pipeline ETL modular em **Python** usando **PySpark** para processamento.
* Execução automática cada **1 hora**
* Armazenamento em **Buckets S3**
* Orquestração com **Jobs**.
* Infraestrutura em nuvem **Databricks e AWS**.
* Tratamento de erros com envio de **email em caso de falha** e **Retries**.

---

## Dados Armazenados

O pipeline salva informações como: 

* Produto mais vendido, produto menos vendido
* Total de vendas
* Dinheiro arrecadado durante um ano
* Mês de maior número de vendas
* Mês de menor número de vendas
* Método de pagamento mais usado
* Qual tipo de compra mais frequente
* Quanto cada produto gerou de vendas e quantas vezes foi vendido

---




Projeto desenvolvido para fins de **estudo e prática em Engenharia de Dados**.
Tenho plena consciência que a implementação de logs automatizados é necessária, porém foi um mini-projeto pessoal apenas para estudo. :)

Se este projeto te ajudou ou inspirou, considere dar uma estrela no repositório. ⭐
