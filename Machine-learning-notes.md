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

## OneHotEncoder  `from sklearn.preprocessing import OneHotEncoder`
class sklearn.preprocessing.OneHotEncoder(n_values=None, categorical_features=None, categories=None, drop=None, sparse=True, dtype=<class ‘numpy.float64’>, handle_unknown=’error’)[source]
Encode categorical integer features as a one-hot numeric array.

The input to this transformer should be an array-like of integers or strings, denoting the values taken on by categorical (discrete) features. The features are encoded using a one-hot (aka ‘one-of-K’ or ‘dummy’) encoding scheme. This creates a binary column for each category and returns a sparse matrix or dense array.

By default, the encoder derives the categories based on the unique values in each feature. Alternatively, you can also specify the categories manually. The OneHotEncoder previously assumed that the input features take on values in the range [0, max(values)). This behaviour is deprecated.
https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html
https://www.youtube.com/watch?v=EQ7z6LsDe0E

## MinMaxScaler `from sklearn.preprocessing import MinMaxScaler`
