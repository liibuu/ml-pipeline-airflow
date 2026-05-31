# ML Pipeline with Airflow

![alt-text](./ml-architecture.png)

```
ml-pipeline-airflow/
├── dags/            # Airflow DAGs
│   ├── dags_with_model_pipeline.py
│   ├── dags_with_postgres_operator.py
│   ├── dags_with_python_operator.py
│   ├── dags_with_s3_sensor.py
│   ├── function.py
│   └── our_first_dag.py
├── src/                # source code
│   ├── Dockerfile
│   ├── encode.py
│   ├── model_training_script.py
│   └── requirements.txt
├── docker-compose.yaml
└── README.md
```
