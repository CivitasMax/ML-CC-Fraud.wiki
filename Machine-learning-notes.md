## RandomForestClassifier ``**from sklearn.ensemble import RandomForestClassifier**``
A random forest classifier. A random forest is a meta estimator that fits a number of decision tree classifiers on various sub-samples of the dataset and uses averaging to improve the predictive accuracy and control over-fitting.
https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html

## Word Counts with CountVectorizer ``from sklearn.feature_extraction.text import CountVectorizer``
The CountVectorizer provides a simple way to both tokenize a collection of text documents and build a vocabulary of known words, but also to encode new documents using that vocabulary. ... Call the transform() function on one or more documents as needed to encode each as a vector.CountVectorizer
The CountVectorizer provides a simple way to both tokenize a collection of text documents and build a vocabulary of known words, but also to encode new documents using that vocabulary. ... Call the transform() function on one or more documents as needed to encode each as a vector. https://machinelearningmastery.com/prepare-text-data-machine-learning-scikit-learn/

## Logistic Regression (aka logit, MaxEnt) classifier. `from sklearn.linear_model import LogisticRegression`

In the multiclass case, the training algorithm uses the one-vs-rest (OvR) scheme if the ‘multi_class’ option is set to ‘ovr’, and uses the cross-entropy loss if the ‘multi_class’ option is set to ‘multinomial’. (Currently the ‘multinomial’ option is supported only by the ‘lbfgs’, ‘sag’, ‘saga’ and ‘newton-cg’ solvers.)

This class implements regularized logistic regression using the ‘liblinear’ library, ‘newton-cg’, ‘sag’, ‘saga’ and ‘lbfgs’ solvers. Note that regularization is applied by default. It can handle both dense and sparse input. Use C-ordered arrays or CSR matrices containing 64-bit floats for optimal performance; any other input format will be converted (and copied)
https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html

## LabelEncoder   `from sklearn.preprocessing import LabelEncoder`
LabelEncoder can be used to normalize labels.
It can also be used to transform non-numerical labels (as long as they are hashable and comparable) to numerical labels.
https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html
Preprocessing - Label Encoding
https://www.youtube.com/watch?v=IffHV_AS_Do

