# Vector Space Proximity / Mini Information Retrieval System

## Student / Team Information
**Student Name:** Kevinkumar Patel  
**Team Member Names:** Prajesh Bhatt  
**Project Type:** Jupyter Notebook Workshop / Lab  
**Notebook File:** `VectorSpaceProximity_Completed.ipynb`

> If your instructor wants all teammate names, replace this line with your full team list.

## Project Objective
This project builds a mini Information Retrieval (IR) system over a large text corpus and evaluates the retrieval quality using common IR metrics.

The system does the following:
- loads a large corpus of news documents
- preprocesses and normalizes text
- builds vector space representations
- retrieves documents for user queries
- evaluates the ranking results using workshop metrics

## Dataset Description
This notebook uses the **AG News** dataset. It is a large collection of English news articles grouped into four categories:
- World
- Sports
- Business
- Sci/Tech

The AG News topic classification dataset contains:
- **120,000 training samples**
- **7,600 test samples**

Each record contains:
- a class label
- a news title
- a news description / text

This makes the dataset useful for Information Retrieval experiments because it is large enough, has clear topic labels, and allows comparison of retrieval quality across multiple queries.

## Link to Dataset
Dataset reference:
- Hugging Face dataset page: `https://huggingface.co/datasets/sh0416/ag_news`

Original dataset / background reference:
- AG News original description: `http://www.di.unipi.it/~gulli/AG_corpus_of_news_articles.html`

## License / Usage Note
A clear standard software-style license was **not clearly specified** on the dataset page used for this notebook.

However, the original AG News description explains that the dataset is provided by the academic community for:
- research purposes
- data mining
- information retrieval
- and other non-commercial activity

So, for this workshop notebook, I used it as an educational / academic dataset.

## Summary of Retrieval Approach
The retrieval system was built using a standard vector space model approach.

### 1. Load the corpus
The notebook loads the AG News dataset from the local CSV file:
`ag_news_train.csv`

### 2. Preprocess and normalize text
The text is normalized by:
- converting to lowercase
- tokenizing words
- removing stopwords
- applying stemming

This helps reduce noise and makes document-query matching more consistent.

### 3. Build vector representations
The notebook builds and compares these representations:
- Binary incidence
- Raw Term Frequency (TF)
- Log TF
- Document Frequency (DF)
- Inverse Document Frequency (IDF)
- TF-IDF

### 4. Retrieve documents
For a user query:
- the query is preprocessed the same way as the documents
- the query is converted into vector form
- cosine similarity is used to compare the query against document vectors
- the top ranked documents are returned

### 5. Evaluate retrieval quality
The system is evaluated using:
- Precision
- Recall
- F1 Score
- Precision@5
- Precision@10
- Average Precision (AP)
- Reciprocal Rank (RR)
- Mean Reciprocal Rank (MRR)

## Files Included
- `VectorSpaceProximity_Completed.ipynb` → completed notebook
- `ag_news_train.csv` → corpus used by the notebook
- `requirements.txt` → required Python packages
- `README.md` → project instructions

## How to Run This Project in Anaconda

### Step 1: Open Anaconda Prompt

### Step 2: Create a new environment
```bash
conda create -n ir_lab python=3.11 -y
```

### Step 3: Activate the environment
```bash
conda activate ir_lab
```

### Step 4: Move to the project folder
Example:
```bash
cd C:\Users\Deep\Documents\IR_Workshop
```

### Step 5: Install required packages
```bash
pip install -r requirements.txt
```

### Step 6: Launch Jupyter Notebook
```bash
jupyter notebook
```

Then open:
```text
VectorSpaceProximity_Completed.ipynb
```

### Step 7: Run the notebook
In Jupyter Notebook, click:

**Kernel → Restart & Run All**

This will run all cells from top to bottom.

## Important Notes
- Keep `ag_news_train.csv` in the same folder as the notebook.
- Keep `requirements.txt` in the same folder when installing packages.
- Run the notebook from top to bottom.
- If a package error happens, install the missing package with `pip install package_name`.

## Short Conclusion
This project shows how a basic search engine can be built using vector space methods. Among the tested representations, **TF-IDF** gave the best overall retrieval quality because it balances term importance better than raw counts.
