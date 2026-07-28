# ML-freecodecamp

Machine learning exercises following freeCodeCamp's "Machine Learning for Everybody" course, taught by Kylie Ying.

## Notebooks

### `fcc-MAGIC-example.ipynb`
Binary classification on the MAGIC Gamma Telescope dataset (`magic04.data`) — predicting gamma (`g`) vs. hadron (`h`) events from Cherenkov telescope readings. Covers data scaling and oversampling, then compares KNN, Naive Bayes, Logistic Regression, SVM, and a tuned neural network (grid search over layer size, dropout, and learning rate).

### `fcc-bikes-regression.ipynb`
Regression on the Seoul Bike Sharing Demand dataset (`SeoulBikeData.csv`) — predicting hourly rented bike count from weather features (temperature, humidity, wind speed, etc.), filtered to the noon (12:00) hour. Covers simple linear regression (temperature only), multiple linear regression (all features), and neural network regression, with MSE comparison between models.

### `fcc-seeds-unsupervised.ipynb`
Unsupervised clustering on the UCI Seeds dataset (`seeds_dataset.txt`) — grouping wheat kernel measurements (area, perimeter, compactness, etc.) into clusters with K-Means, in both 2D (single feature pair) and full feature space, compared against the true seed variety labels.

## Data sources

- `magic04.data` — [MAGIC Gamma Telescope Data Set](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope), UCI Machine Learning Repository
- `SeoulBikeData.csv` — [Seoul Bike Sharing Demand Data Set](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand), UCI Machine Learning Repository
- `seeds_dataset.txt` — [Seeds Data Set](https://archive.ics.uci.edu/dataset/236/seeds), UCI Machine Learning Repository

## Credits

- [freeCodeCamp](https://www.freecodecamp.org/) — course structure and material
- [Kylie Ying](https://www.youtube.com/@KylieYYing) — course instructor
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) — datasets
