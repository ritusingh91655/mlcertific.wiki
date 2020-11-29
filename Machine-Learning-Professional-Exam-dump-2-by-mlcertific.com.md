# Machine Learning Professional Exam dump 2 by [mlcertific.com](www.mlcertific.com)

Q1. The most widely used metrics and tools to assess a classification model are:

Confusion matrix

Cost-sensitive accuracy

Area under the ROC curve

All of the above - answer

Q2. Which of the following is a good test dataset characteristic?

Large enough to yield meaningful results

Is representative of the dataset as a whole

Both A and B - answer

None of the above


Q3. Which of the following is a disadvantage of decision trees?

Factor analysis

Decision trees are robust to outliers

Decision trees are prone to be overfit - answer

None of the above

Q4. How do you handle missing or corrupted data in a dataset?

Drop missing rows or columns

Replace missing values with mean/median/mode

Assign a unique category to missing values

All of the above - answer

Q5. What is the purpose of performing cross-validation?

To assess the predictive performance of the models

To judge how the trained model performs outside the sample on test data

Both A and B - answer

Q6. Why is second order differencing in time series needed?

To remove stationarity

To find the maxima or minima at the local point

Both A and B - answer

None of the above



Q7. When performing regression or classification, which of the following is the correct way to preprocess the data?

Normalize the data → PCA → training - answer

PCA → normalize PCA output → training

Normalize the data → PCA → normalize PCA output → training

None of the above

Q8. Which of the folllowing is an example of feature extraction?

Constructing bag of words vector from an email

Applying PCA projects to a large high-dimensional data

Removing stopwords in a sentence

All of the above - answer

Q9.What is pca.components_ in Sklearn?

Set of all eigen vectors for the projection space - answer

Matrix of principal components

Result of the multiplication matrix

None of the above options

Q10. Which of the following is true about Naive Bayes ?

Assumes that all the features in a dataset are equally important

Assumes that all the features in a dataset are independent

Both A and B - answer

None of the above options

Q11. Which of the following statements about regularization is not correct?

Using too large a value of lambda can cause your hypothesis to underfit the data.

Using too large a value of lambda can cause your hypothesis to overfit the data.

Using a very large value of lambda cannot hurt the performance of your hypothesis.

None of the above - answer

Q12. How can you prevent a clustering algorithm from getting stuck in bad local optima?

Set the same seed value for each run

Use multiple random initializations - answer

Both A and B

None of the above

Q13. Which of the following techniques can be used for normalization in text mining?

Stemming

Lemmatization

Stop Word Removal

Both A and B - answer

Q14. In which of the following cases will K-means clustering fail to give good results? 1) Data points with outliers 2) Data points with different densities 3) Data points with nonconvex shapes

1 and 2

2 and 3

1, 2, and 3 - answer

1 and 3

Q15. Which of the following is a reasonable way to select the number of principal components "k"?

Choose k to be the smallest value so that at least 99% of the varinace is retained. - answer

Choose k to be 99% of m (k = 0.99*m, rounded to the nearest integer).

Choose k to be the largest value so that 99% of the variance is retained.

Use the elbow method

Q16. You run gradient descent for 15 iterations with a=0.3 and compute J(theta) after each iteration. You find that the value of J(Theta) decreases quickly and then levels off. Based on this, which of the following conclusions seems most plausible?

Rather than using the current value of a, use a larger value of a (say a=1.0)

Rather than using the current value of a, use a smaller value of a (say a=0.1)

a=0.3 is an effective choice of learning rate - answer

None of the above

Q17. What is a sentence parser typically used for?

It is used to parse sentences to check if they are utf-8 compliant.

It is used to parse sentences to derive their most likely syntax tree structures. - answer

It is used to parse sentences to assign POS tags to all tokens.

It is used to check if sentences can be parsed into meaningful tokens.

Q18. Suppose you have trained a logistic regression classifier and it outputs a new example x with a prediction ho(x) = 0.2. This means

Our estimate for P(y=1 | x)

Our estimate for P(y=0 | x) - answer

Our estimate for P(y=1 | x)

Our estimate for P(y=0 | x)


Q19. 1. Why do we need scaling
A. converge much faster
B. Help to not saturate fast
C Bring all features in one standing
D All of the above
Answer D

Q20 Which algorithm not require feature scaling
Random Forest
Principal Component Analysis(PCA)
K-nearest neighbors 
K-Means

ans A

Q21. which algorithm use to perform feature scaling?
Min Max Scaler
Standard Scaler
Quantile Transformer Scaler
D All of the above
Answer D

Q22. what is the range Min-Max scaler ?
0-1
-1 to 1
-2 to 2
0-2
ans b


Q23. How do you handle missing or corrupted data in a dataset?
Drop missing rows or columns
Replace missing values with mean/median/mode
Assign a unique category to missing values
All of the above

ans Drop


Q44. What is missing data?
 values  are not available
 missing sequence
 information incomplete
 all of the above
 
 ans d
 
Q25. which are the technique use to handle the missing data
Dropping Variables
Discard Data
take a Mean or Median
Replacement of missing values by the most frequent category
all of the above
 
ans : all of the above

Q26, what is the use of categorical encoding
Most of the Machine learning algorithms can not handle categorical variables 
It is fast
None of the above
All of the above

ans A

Q27. whaich are the categorical encoding
One Hot Encoding
 Helmert Encoding
 Weight of Evidence Encoding
all of the above
None of the above

ans D


Q29. whaich are the categorical encoding
Label Encoding
 James-Stein Encoding
 Probability Ratio Encoding
all of the above


ans D




Q30. Generalization error measures how well an algorithm perform on unseen data.
The test error obtained using cross-validation is an estimate of the generalization error. Is this estimate unbiased?
Answer: (No)


Q31. K-fold cross-validation is
(A) linear in K
(B) quadratic in K
(C) cubic in K
(D) exponential in K
Answer: A

Q32. You observe the following while fitting a linear regression to the data: As
you increase the amount of training data, the test error decreases and the
training error increases. The train error is quite low (almost what you expect
it to), while the test error is much higher than the train error.
What do you think is the main reason behind this behavior. Choose the
most probable option.
(A) High variance
(B) High model bias
(C) High estimation bias
(D) None of the above
Answer: A

Q33. Adding more basis functions in a linear model... (pick the most probably
option)
(A) Decreases model bias
(B) Decreases estimation bias
(C) Decreases variance

(D) Doesn’t affect bias and variance
Answer: A


Q34.High recall, low precision: This means that most of the positive examples are correctly recognized (low FN) but there are a lot of false positives.
A. True
B. False 

ans A

Q35. High recall, low precision: This means that most of the positive examples are correctly recognized (low FN) but there are a lot of false positives.
A. True
B. False 

ans A

Q36. Precision tells us how many of the correctly predicted cases actually turned out to be positive.
A. True
B. False 

ans A

Q37. Recall tells us how many of the actual positive cases we were able to predict correctly with our model.
A. True
B. False 

ans A

Q38. Which is true about Confusion matrix
 1. Precision is a useful metric in cases where False Positive is a higher concern than False Negatives.
 2. Recall is a useful metric in cases where False Negative trumps False Positive.
 
A . 1
B.  2
C 1 & 2 
D None

Ans C


Q39. Suppose the training error/cost is high and that the validation cost/error is almost equal to it. What does it mean?
A. underfit
B. Overfit
C. Nothing

ans A