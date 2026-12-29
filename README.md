# Iris Flower Classifier

A small machine learning project that looks at the measurements of an iris flower and guesses which species it is. I built it to understand how a model is trained and tested, from start to finish.

## 1. The problem

The project has three kinds of iris: **Setosa**, **Versicolor** and **Virginica**. The question is simple: *can the computer name the species from four measurements?* This is a **classification** problem.

## 2. The dataset

I used the Iris dataset, a well-known beginner dataset that comes with scikit-learn, so there is nothing to download.

It has 150 flowers (50 of each species) and no missing values. Each flower has four measurements in centimetres: **sepal length**, **sepal width**, **petal length** and **petal width**.

## 3. The approach

### Splitting the data

I divided the data into two parts:

- **80% for training** (120 flowers): the model learns from these.
- **20% for testing** (30 flowers): these are kept aside until the end.

It is like preparing for an exam. You practise with one set of questions and get tested on new ones. If the test had the same questions, the score would not show what you really understood.

### The model

I used a **Random Forest Classifier**. A decision tree asks a series of yes/no questions, such as "Is the petal length less than 2.5 cm?", until it reaches an answer.

A single tree can memorise the training data. A random forest builds many trees, each on a slightly different sample of the data, and combines their votes. This usually gives a steadier result.

## 4. How it works, step by step

1. **Load the data:** get the 150 flowers and their species names.
2. **Split it:** keep 20% aside, with the three species evenly balanced.
3. **Train:** the random forest learns patterns from the other 80%.
4. **Predict:** it names the species of each test flower.
5. **Check:** compare its answers with the real species.

**A quick example:** a flower with very short, narrow petals is almost certainly Setosa. Versicolor and Virginica both have bigger petals, so the model has to look more carefully to tell them apart.

## 5. Results

The model scored **90% accuracy**: 27 of the 30 test flowers were correct.

| Actual species | Correct | Wrong |
|---|---|---|
| Setosa | 10 | 0 |
| Versicolor | 9 | 1 (called Virginica) |
| Virginica | 8 | 2 (called Versicolor) |

The petal measurements mattered far more to the model than the sepal measurements.

The dataset is small and clean, and with only 30 test flowers, one mistake changes the score by about 3%. All the mistakes were between Versicolor and Virginica, which are similar in size. A different split can give a different score.

## 6. What I learned and what's next

I learned to always test a model on data it has not seen, and that a high score is not the full story. Next, I would like to try cross-validation (testing on several different splits), compare other models such as K-Nearest Neighbours, and build a simple web page for predictions.
