# nlp-word2vec-cbow
Word2Vec (CBOW) is a word embedding technique that learns vector representations of words by predicting a target word from its surrounding context. It captures semantic relationships between words and is widely used in Natural Language Processing tasks.
# NLP Word2Vec (CBOW) using Gensim

## Overview

Word2Vec is a popular word embedding technique in Natural Language Processing (NLP) that converts words into dense numerical vectors while preserving their semantic relationships. The Continuous Bag of Words (CBOW) model predicts a target word based on its surrounding context, enabling machines to understand word meanings and similarities.

## Objective

To implement the Word2Vec Continuous Bag of Words (CBOW) model using Python and the Gensim library to generate meaningful word embeddings from a text corpus.

## Tools and Libraries

* Python
* Gensim
* NLTK
* Google Colab

## Dataset

A sample corpus containing multiple sentences related to Natural Language Processing, Machine Learning, and Artificial Intelligence is used to train the Word2Vec CBOW model.

## Implementation Steps

1. Install and import the required libraries.
2. Create a sample text corpus.
3. Tokenize the sentences into words.
4. Train the Word2Vec model using the CBOW architecture (`sg=0`).
5. Generate vector representations for words.
6. Find similar words based on semantic relationships.
7. Display the vocabulary learned by the model.

## Sample Output

### Word Vector

```text
Word: language

[ 0.0214 -0.0142 0.0086 0.0431 ... ]
```

### Similar Words

| Word         | Similarity Score |
| ------------ | ---------------- |
| processing   | 0.89             |
| artificial   | 0.84             |
| intelligence | 0.81             |
| machine      | 0.79             |
| learning     | 0.76             |

## Applications

* Semantic Search
* Recommendation Systems
* Text Classification
* Machine Translation
* Sentiment Analysis
* Chatbots
* Question Answering Systems

## Advantages

* Learns semantic relationships between words.
* Produces dense vector representations.
* Captures contextual similarity.
* Improves the performance of downstream NLP models.

## Conclusion

The Word2Vec CBOW model was successfully implemented using the Gensim library. The model learned vector representations of words based on their surrounding context, demonstrating how semantic relationships can be captured and utilized in various Natural Language Processing applications.
