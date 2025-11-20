# NLP Health Project — Databricks + Azure Data Factory

Pipeline completo de processamento de transcrições médicas utilizando:

- *Azure Data Factory (ADF)* → ingestão (Raw → Bronze)
- *Azure Databricks + Unity Catalog* → Bronze, Silver e Gold
- *Bio_ClinicalBERT* → embeddings
- *MLflow* → treino, experimento e registro de modelo

## 📐 Arquitetura

Raw → Bronze → Silver → Gold → Embeddings → Treino do Modelo BERT → Registro no MLflow

## 📁 Estrutura do Repositório


## 📄 Conteúdo

### Data Factory
- *pl_ingest_transcriptions.json* — pipeline com Copy Activity (Blob → ADLS Raw)
- *manifest.json* — metadata de exportação

### Notebooks
1. *01_bronze_ingest* — Ingestão para Bronze
2. *02_silver_cleaning* — processamento, limpeza
3. *03_gold_features* — feature engineering + embeddings BERT
4. *04_train_bert* — classificação usando Logistic Regression + embeddings
5. *05_register_model* — envio do modelo para MLflow

## 🔧 Tecnologias
- Azure Databricks 16.4 LTS (Photon)
- Unity Catalog (UC, External Locations, Managed Identities)
- Azure Data Factory
- MLflow Tracking
- Transformers (Bio_ClinicalBERT)

## 📌 Autor
Antonio Junior