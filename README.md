# Neural networks for concrete strength prediction

[Final project notebook](src/final_project.ipynb) · DATA 2060 · Team Support Vectors

We built a fully connected neural network in NumPy to predict the compressive strength of concrete in megapascals (MPa). The network supports any number of hidden layers, uses a linear output, and learns its weights through backpropagation and mini-batch gradient descent.

## Model check

The UCI Concrete Compressive Strength dataset contains seven ingredient amounts and the age of each sample. After removing duplicate rows, we kept all observations from the same recipe together when splitting the data. We trained on 800 rows and tested on 205. We fitted the input and target scalers on the training set. [Dataset and attribution](data/README-concrete.md)

We compared our network with scikit-learn’s `MLPRegressor` using the same starting weights, biases, and batch order. With two sigmoid hidden layers (16 and 8 units), both models had a test RMSE of **7.1710 MPa**. In a separate ReLU run, all **205 test predictions matched exactly** before rounding. [Prediction comparison figure](figure/concrete_strength_comparison.png)

## Repository guide

| Location | Contents |
| --- | --- |
| [src/final_project.ipynb](src/final_project.ipynb) | Main report, model implementation, tests, and sklearn comparison |
| [data/](data/) | Concrete strength CSV|
| [figure/](figure/) | Saved test-set prediction plot |

## Authors and contact

Noah Kim, Yichen Li, and Morgan Lui — Team Support Vectors, Brown University.

For questions about the code or results, contact the team through [GitHub Issues](https://github.com/YichenLi95/DATA2060_FinalProj_SupportVectors/issues).
