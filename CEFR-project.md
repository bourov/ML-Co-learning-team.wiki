Giuseppe's app needs an algorithm to analyze sentences for complexity and grammar items.  He provided a corpus of sentences pre-labeled by CEFR levels (A1, A2, B1, B2).

## Goals
- Phase 1 - classification model
- Phase 2 - grammar items detection

## Finished (as of 7/7)

- [Pre-processing of input data](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/CEFR/CEFR%20-%20Preprocessing.ipynb) (data files also added)
- First draft of [exploratory data analysis](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/CEFR/CEFR%20-%20Preprocessing%20Anatoly.ipynb), and same [in Mathematica](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/CEFR/CEFR%20First%20Pass.pdf)
- Baseline [classification model](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/CEFR/CEFR%20Baseline.pdf), 82% accuracy
- Integrated [embeddings and a simple NN](https://github.com/evansimpson79/ML-Co-learning-team/blob/master/CEFR/CEFR%20embedding%20%2B%20NN2.pdf), 75% accuracy

## To do
 - Figure out project goals, accuracy levels, etc

## Resources
- [Word2vec](https://www.tensorflow.org/tutorials/word2vec)
- [Download GloVe](https://nlp.stanford.edu/projects/glove/)
- [Download word2vec already trained via a Wikipedia dump](https://github.com/idio/wiki2vec)
- [Gensim](https://radimrehurek.com/gensim/)
- [Tutorial: how to create a word2vec via Wikipedia dump](http://textminingonline.com/training-word2vec-model-on-english-wikipedia-by-gensim)
- [Use GloVe + Keras for a classification problem (need GPU)](https://github.com/fchollet/keras/blob/master/examples/pretrained_word_embeddings.py)
- [Sentiment analysis with GloVe (need GPU)](http://github.com/fastai/courses/blob/master/deeplearning1/nbs/lesson5.ipynb)