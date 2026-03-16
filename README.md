Word2Vec Character Embedding – Game of Thrones Dataset
Overview

This project explores how word embeddings capture semantic relationships between words using the Word2Vec model. The model was trained on the Game of Thrones books dataset to learn contextual representations of words and characters.

By converting words into vectors, the model is able to place words with similar meanings or contexts close together in vector space.

Objective

The goal of this project is to demonstrate how word embeddings work by visualizing relationships between major Game of Thrones characters.

After training the model, word vectors were reduced to three dimensions using Principal Component Analysis and visualized in a 3D plot.

Dataset

The dataset contains the text of the Game of Thrones books, used as a corpus to train the embedding model.

The text data was processed by:

Sentence tokenization

Word tokenization

Stopword removal

Text normalization

Methodology
1. Text Preprocessing

Text was cleaned and tokenized using Python NLP libraries to prepare it for training.

2. Training Word Embeddings

A Word2Vec model was trained to learn vector representations of words based on their context in sentences.

3. Dimensionality Reduction

Since Word2Vec vectors are high-dimensional, they were reduced to 3 dimensions using PCA for visualization.

4. Visualization

Character embeddings were visualized using an interactive 3D plot created with Plotly.

This helps illustrate how the model groups characters that frequently appear in similar contexts.

Technologies Used

Python

Gensim

NLTK

Scikit-learn

Plotly

Results

The visualization shows that characters who appear together frequently in the books tend to cluster together in the embedding space.

For example:

Stark family characters appear close to each other

Lannister characters form another cluster

Other characters appear based on contextual relationships

This demonstrates how Word2Vec captures semantic meaning from text data.
