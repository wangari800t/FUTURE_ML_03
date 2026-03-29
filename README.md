# FUTURE_ML_03
 NLP-based resume screening system that ranks candidates against a job description using TF-IDF cosine similarity and skill gap analysis.

Overview
Given a set of PDF resumes and a target job description, this system:
Extracts and cleans text from each resume
Matches candidate skills against a predefined skill list
Scores each candidate using TF-IDF vectorization and cosine similarity
Ranks candidates by relevance to the job description
Identifies skill gaps per candidate

Tools & Libraries
LibraryPurposePyPDF2PDF text extractionNLTKText preprocessing, stopword removalscikit-learnTF-IDF vectorization, cosine similaritypandasResults table and rankingspaCyNLP support

How It Works
Upload resumes — PDF files uploaded directly in Google Colab
Extract text — PyPDF2 reads each page and concatenates content
Preprocess — Lowercase, remove digits and special characters, strip stopwords
Extract skills — Match cleaned text against a skills keyword list
Vectorize — Convert resumes and JD to TF-IDF vectors
Score — Compute cosine similarity between each resume and the JD
Rank — Sort candidates by score, display matched skills and skill gaps

Note: Ranking is based on full-text cosine similarity, not skill count alone. A candidate with fewer matched skills may rank higher if their overall resume text aligns more closely with the job description language.
