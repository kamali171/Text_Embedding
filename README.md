# Text Embedding and Sentence Similarity

## Project Overview

This project demonstrates how to convert text sentences into numerical embeddings using a pre-trained Hugging Face Sentence Transformers model. It also compares the semantic similarity between sentences using cosine similarity.

The project uses the `all-MiniLM-L6-v2` model, which converts each sentence into a 384-dimensional vector.

## Features

- Generate text embeddings from multiple sentences.
- Use a pre-trained Hugging Face model.
- Display embedding dimensions.
- Display the first 10 embedding values.
- Calculate cosine similarity between sentences.
- Display similarity scores in a table.
- Export embeddings to a CSV file.

## Technologies Used

- Python
- Hugging Face Sentence Transformers
- Scikit-learn
- Pandas
- Google Colab

## Hugging Face Model

[all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)

## Installation

```bash
pip install sentence-transformers scikit-learn pandas
```

## How It Works

1. Load the pre-trained Hugging Face model.
2. Provide multiple input sentences.
3. Convert sentences into 384-dimensional numerical vectors.
4. Display the first 10 embedding values.
5. Calculate cosine similarity between sentence embeddings.
6. Display the similarity matrix.
7. Export embeddings into a CSV file.

## Example Input

```python
sentences = [
    "I am Kamali.",
    "Hello, my name is Kamali.",
    "Artificial intelligence is changing the world."
]
```

## Understanding the Output

### Embedding Details

Each sentence is represented by 384 numerical values.

- `len(embedding)` displays the embedding dimensions.
- `embedding[:10]` displays the first 10 values.

### Sentence Similarity

Cosine similarity compares the semantic representations of sentences.

- Score closer to 1: Higher similarity.
- Score closer to 0: Lower similarity.
- Score closer to -1: Opposite directions.

Similarity scores are not percentages or accuracy values.

## CSV Output

The generated embeddings are saved as:

`text_embeddings.csv`

The file contains the input sentences and their corresponding embedding values.

## Applications

- Semantic text search
- Sentence similarity detection
- Document matching
- Duplicate text detection
- Text clustering
- Recommendation systems

## Author

**Kamali K**

GitHub: https://github.com/kamali171
