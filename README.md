# AI-Powered Digital Memory and Information Retrieval System

## Project Overview
The **AI-Powered Digital Memory and Information Retrieval System** is a data science project designed to organize research documents and retrieve relevant information based on user queries.

The project uses the CISI Information Retrieval Dataset to analyze documents, search queries, and their relevance relationships. Python is used for data preprocessing and analysis, while Power BI is used to create an interactive dashboard for visualizing the dataset.

## Objectives
- To clean and organize research document data.
- To analyze search queries and document relationships.
- To identify relevant documents associated with queries.
- To visualize document statistics and retrieval information.
- To provide a foundation for an intelligent information retrieval system.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Kaggle Dataset

## Dataset
**Dataset Name:** CISI – A Dataset for Information Retrieval

The dataset contains three main files:

- `CISI.ALL` – Research document details.
- `CISI.QRY` – Search queries.
- `CISI.REL` – Relevant query-document pairs.

Dataset Link: https://www.kaggle.com/datasets/dmaso01dsta/cisi-a-dataset-for-information-retrieval

## Project Workflow

1. **Data Collection:** Downloaded the CISI dataset from Kaggle.
2. **Data Preprocessing:** Loaded, cleaned, and organized document and query information using Python.
3. **Data Analysis:** Analyzed document counts, query counts, authors, and relevant query-document pairs.
4. **Data Integration:** Combined document information with relevance records.
5. **Data Visualization:** Created an interactive Power BI dashboard to display key statistics and comparisons.

## Dataset Statistics

| Description | Count |
|---|---:|
| Total Documents | 1,460 |
| Total Queries | 112 |
| Relevant Query-Document Pairs | 3,114 |

## Power BI Dashboard

The dashboard includes:
- Total Documents
- Total Queries
- Total Relevance Records
- Top 10 Authors by Document Count
- Query-wise Relevant Document Count

## Project Files

- `cleaned_documents.csv` – Cleaned research document data.
- `cleaned_queries.csv` – Cleaned search query data.
- `cleaned_relevance.csv` – Relevant query-document pairs.
- `combined_dataset.csv` – Combined dataset.
- `AI_Powered_Digital_Memory_Dashboard.pbix` – Power BI dashboard file.
- `README.md` – Project documentation.

## Future Enhancements
- Implement text-based document search using NLP.
- Integrate TF-IDF or sentence embeddings for semantic retrieval.
- Develop a user-friendly search interface.
- Improve the system to support personalized information storage and retrieval.

## Conclusion
This project demonstrates how data preprocessing, information retrieval concepts, and data visualization can be combined to analyze and retrieve relevant research documents. It provides a foundation for developing more advanced AI-powered information retrieval applications.

## Author
B.Tech – Computer Science and Engineering (Data Science)
