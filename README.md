# Arquitectura-de-datos
Dwh con las siguientes herramientas: Ingesta (Airbyte), transformación (DBT), Orquestación (Airflow), dwh (GCP) 

Aquí tienes el código exacto en formato **Markdown** listo para copiar y pegar en tu archivo `README.md` de GitHub. He optimizado los bloques de código y la estructura para que se vea profesional.

```markdown
# 🚀 Arquitectura de Datos: Ingesta, Transformación y Orquestación

Este proyecto implementa un flujo de datos moderno (**Modern Data Stack**) utilizando **Airbyte** para la ingesta, **dbt** para la transformación y **Airflow** como orquestador, integrando **MSSQL** local con **Google Cloud Platform (BigQuery)**.

## 🏗️ Arquitectura del Proyecto
- **Ingesta:** [Airbyte](https://airbyte.com) (MSSQL -> BigQuery)
- **Transformación:** [dbt](https://www.getdbt.com) (BigQuery Models)
- **Orquestación:** [Apache Airflow](https://airflow.apache.org)
- **Data Warehouse:** [Google BigQuery](https://cloud.google.com)
- **Entorno:** WSL2 (Ubuntu) + Docker + abctl (Kubernetes local)

---

## 🛠️ Configuración del Entorno (WSL2 + Docker)

### 1. Optimización de Recursos (Solución a ResourceConstraintException)
Para evitar que los pods de replicación fallen, es necesario asignar suficiente RAM a WSL2 en Windows.

1. En Windows, ve a `%USERPROFILE%` y crea/edita el archivo `.wslconfig`.
2. Agrega la siguiente configuración (mínimo 8GB-12GB recomendados):
   ```ini
   [wsl2]
   memory=12GB
   cpus=4

```

3. Reinicia WSL en PowerShell: `wsl --shutdown`

### 2. Gestión de Airbyte (Local Toolkit)

```bash
cd airbyte-local-toolkit/
# Iniciar servicios
./scripts/airbyte-management.sh start
# Obtener credenciales de acceso
./scripts/airbyte-management.sh credentials

```

> **Acceso:** [http://localhost:8000](https://www.google.com/search?q=http://localhost:8000)

### 3. Configuración de dbt (Transformación)

Debido a las restricciones de entorno de Python en Ubuntu moderno, instalamos dbt en un entorno virtual:

```bash
# Crear y activar entorno virtual
python3 -m venv venv
source venv/bin/activate

# Instalar conector de BigQuery
pip install dbt-bigquery

# Verificar instalación
dbt --version

```

### 4. Configuración de Airflow (Orquestación)

Airflow gestionará la dependencia entre la carga de Airbyte y los modelos de dbt.

```bash
# Instalar proveedor de Airbyte para Airflow
pip install apache-airflow-providers-airbyte

```

---

## 📁 Estructura del Repositorio

```text
Arquitectura-de-datos/
├── airflow/                # Orquestación (DAGs y Config)
│   ├── dags/               # Flujos de trabajo (.py)
│   └── docker-compose.yaml 
├── airbyte/                # Ingesta (Configuración de conectores)
├── dbt_project/            # Transformación (Modelos SQL)
│   ├── models/             # staging, intermediate, marts
│   ├── profiles.yml        # Conexión a BigQuery (IGNORADO EN GIT)
│   └── dbt_project.yml
├── scripts/                # Automatización y utilidades
├── .gitignore              # Exclusión de venv, llaves JSON y logs
└── README.md

```

---

## 🔄 Flujo del Pipeline (Data Life Cycle)

1. **EXTRACT & LOAD (Airbyte):** Los datos se extraen de MSSQL y se cargan como tablas crudas en BigQuery.
2. **ORCHESTRATE (Airflow):** Un DAG dispara la sincronización de Airbyte mediante su API y espera el éxito.
3. **TRANSFORM (dbt):** Una vez cargados los datos, Airflow dispara `dbt run` para procesar los datos crudos y generar tablas de analítica final.
4. **STORE (BigQuery):** Los datos finales quedan disponibles para herramientas de BI.

---

## 📝 Notas de Seguridad e Implementación

* **Credenciales:** Las Service Accounts de GCP (`.json`) deben estar en el `.gitignore`.
* **WSL:** Si el sistema se torna lento, verifica el uso de memoria con el comando `htop` en la terminal de Ubuntu.
* **Conectores:** Asegúrate de que el firewall de MSSQL permita conexiones desde el rango de IP de Docker/WSL.

**Desarrollado por:** dacorrea


```
