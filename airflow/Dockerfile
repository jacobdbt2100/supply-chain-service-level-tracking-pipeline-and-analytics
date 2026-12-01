# Airflow version
FROM apache/airflow:3.1.3

# Install the Snowflake provider for Snowflake SQL execution
# Install the FAB provider for Airflow authentication and user management
RUN pip install --no-cache-dir \
    apache-airflow-providers-snowflake \
    apache-airflow-providers-fab

# Create an isolated environment for dbt
# Install dbt Core with the Snowflake adapter
RUN python -m venv /opt/airflow/dbt_venv && \
    /opt/airflow/dbt_venv/bin/pip install --no-cache-dir --timeout 120 --retries 10 "dbt-snowflake==1.12.5"
