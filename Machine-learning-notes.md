Notes on an alternative way of starting this project 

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
class sklearn.preprocessing.MinMaxScaler(feature_range=(0, 1), copy=True)[source]
Transforms features by scaling each feature to a given range.

This estimator scales and translates each feature individually such that it is in the given range on the training set, e.g. between zero and one.

The transformation is given by:

X_std = (X - X.min(axis=0)) / (X.max(axis=0) - X.min(axis=0))
X_scaled = X_std * (max - min) + min
where min, max = feature_range.

The transformation is calculated as:

X_scaled = scale * X + min - X.min(axis=0) * scale
where scale = (max - min) / (X.max(axis=0) - X.min(axis=0))
This transformation is often used as an alternative to zero mean, unit variance scaling
https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html
https://www.youtube.com/watch?v=8I1tAjGsAb8

## cross_val_score  ` from sklearn.model_selection import cross_val_score`
Evaluate a score by cross-validation

Read more in the User Guide.

Parameters:	
estimator : estimator object implementing ‘fit’
The object to use to fit the data.

X : array-like
The data to fit. Can be for example a list, or an array.

y : array-like, optional, default: None
The target variable to try to predict in the case of supervised learning.

groups : array-like, with shape (n_samples,), optional
Group labels for the samples used while splitting the dataset into train/test set. Only used in conjunction with a “Group” cv instance (e.g., GroupKFold).

scoring : string, callable or None, optional, default: None
A string (see model evaluation documentation) or a scorer callable object / function with signature scorer(estimator, X, y) which should return only a single value.

Similar to cross_validate but only a single metric is permitted.

If None, the estimator’s default scorer (if available) is used
https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_val_score.html
