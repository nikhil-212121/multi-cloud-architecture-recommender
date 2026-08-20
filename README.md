# Multi-Cloud Architecture Recommender (RAG-based AI System)

An AI-powered cloud architecture recommendation system that analyzes application workload requirements and recommends the best-fit cloud provider across **AWS, Azure, and GCP**.

The platform uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant cloud architecture knowledge and generates provider recommendations, cost estimates, architecture summaries, Terraform starter code, and architecture diagrams through an interactive Streamlit interface.

## Features

* Compare **AWS, Azure, and GCP** for a given workload
* Generate **cloud provider recommendations** with scores and service mappings
* Retrieve relevant cloud architecture knowledge using **RAG**
* Generate embeddings using the **OpenAI API**
* Store and search embeddings using **ChromaDB**
* Show **estimated monthly cost ranges** and service-level breakdowns
* Create **architecture summaries** based on workload requirements
* Generate **Terraform starter code** for the recommended provider
* Visualize **provider score comparisons** and **cost graphs**
* Render **architecture diagrams** for the recommended design
* Use **FastAPI** for backend APIs and **Streamlit** for frontend visualization

## Tech Stack

### Backend

* Python
* FastAPI
* Uvicorn
* Pydantic
* OpenAI API
* python-dotenv

### AI / RAG

* Retrieval-Augmented Generation (RAG)
* OpenAI Embeddings
* ChromaDB
* Semantic similarity search
* LLM-powered recommendation engine

### Frontend

* Streamlit
* Plotly
* Pandas
* streamlit-mermaid

### Cloud / Infrastructure

* AWS
* Microsoft Azure
* Google Cloud Platform (GCP)
* Terraform generation
* Cost estimation
* Multi-provider service mapping

## Project Structure

```text
multi-cloud-architecture-recommender/
│
├── .env.example
├── .gitignore
├── README.md
│
└── rag-project/
    │
    ├── backend/
    │   ├── __init__.py
    │   ├── embeddings.py
    │   ├── main.py
    │   ├── models.py
    │   ├── prompts.py
    │   ├── rag.py
    │   ├── recommender.py
    │   └── terraform_generator.py
    │
    ├── data/
    │   └── architecture_docs/
    │       ├── aws_batch.md
    │       ├── aws_data_pipeline.md
    │       ├── aws_microservices.md
    │       ├── aws_ml_platform.md
    │       ├── aws_web_api.md
    │       ├── azure_batch.md
    │       ├── azure_data_pipeline.md
    │       ├── azure_microservices.md
    │       ├── azure_ml_platform.md
    │       ├── azure_web_api.md
    │       ├── gcp_batch.md
    │       ├── gcp_data_pipeline.md
    │       ├── gcp_microservices.md
    │       ├── gcp_ml_platform.md
    │       └── gcp_web_api.md
    │
    ├── frontend/
    │   └── app.py
    │
    ├── scripts/
    │   ├── __init__.py
    │   └── ingest.py
    │
    └── requirements.txt
```

## How It Works

1. The user submits workload details such as:

   * workload type
   * compute preference
   * database type
   * traffic pattern
   * high availability and disaster recovery requirements
   * compliance requirements
   * budget priority

2. The RAG pipeline:

   * reads cloud architecture documents
   * generates embeddings using OpenAI
   * stores embeddings in ChromaDB
   * performs semantic similarity search
   * retrieves architecture information relevant to the workload

3. The backend:

   * processes the workload request
   * combines user requirements with retrieved architecture context
   * compares AWS, Azure, and GCP
   * generates provider recommendations and scores
   * estimates infrastructure costs
   * generates Terraform starter code

4. The frontend:

   * displays the recommended provider
   * visualizes provider scores
   * shows service-level cost breakdowns
   * renders architecture diagrams
   * presents Terraform starter code

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/nikhil-212121/multi-cloud-architecture-recommender.git
cd multi-cloud-architecture-recommender/rag-project
```

### 2. Create and Activate a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file inside the `rag-project` directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Do not commit your `.env` file or API key to GitHub.

An `.env.example` file is included in the repository as a reference.

## Initialize the RAG Knowledge Base

Before running the application, ingest the cloud architecture documents into ChromaDB:

```bash
python scripts/ingest.py
```

The ingestion process generates embeddings for the architecture documents and stores them in the vector database for semantic retrieval.

## Running the Application

### Start the Backend

From inside the `rag-project` directory:

```bash
uvicorn backend.main:app --reload
```

### Start the Frontend

Open another terminal, navigate to the `rag-project` directory, activate the virtual environment, and run:

```bash
streamlit run frontend/app.py
```

## API Endpoint

### POST `/analyze`

Analyzes workload requirements and returns cloud architecture recommendations.

The response can include:

* Recommended cloud provider
* Provider comparison
* Provider scores
* Architecture summary
* Recommended cloud services
* Estimated costs
* Terraform starter code
* Architecture diagram

## Example Output

* Best-fit cloud provider recommendation
* AWS vs. Azure vs. GCP comparison
* Provider scoring
* Architecture summary
* Recommended cloud services
* Cost comparison
* Terraform starter code
* Architecture diagram

## Key Achievements

* Built an end-to-end **AI-powered multi-cloud architecture recommendation system**
* Implemented **Retrieval-Augmented Generation (RAG)**
* Integrated **OpenAI embeddings** with **ChromaDB**
* Implemented semantic retrieval across cloud architecture documentation
* Added **provider scoring and cost comparison** across AWS, Azure, and GCP
* Integrated **Terraform generation** for infrastructure bootstrapping
* Developed backend APIs using **FastAPI**
* Created an interactive **Streamlit** interface with charts and architecture diagrams
* Added structured parsing and error handling for LLM-generated responses

## Future Improvements

* Integrate live AWS, Azure, and GCP pricing APIs
* Add user authentication
* Save previous architecture analyses
* Expand the cloud architecture knowledge base
* Export architecture recommendations as PDF reports
* Support additional architecture patterns and workload templates
* Add cloud deployment support

## Author

**Nikhil Upadhyay**
