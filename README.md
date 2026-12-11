# Neural networks for concrete strength prediction

[Final project notebook](src/final_project.ipynb) · DATA 2060 · Team Support Vectors

We built a fully connected neural network in NumPy to predict the compressive strength of concrete in megapascals (MPa). The network supports any number of hidden layers, uses a linear output, and learns its weights through backpropagation and mini-batch gradient descent.

## Model check

The UCI Concrete Compressive Strength dataset contains seven ingredient amounts and the age of each sample. After removing duplicate rows, we kept all observations from the same recipe together when splitting the data. We trained on 800 rows and tested on 205. We fitted the input and target scalers on the training set. [Dataset and attribution](data/README-concrete.md)

Our NumPy network trains first. Both models use seed 42 to draw uniform weights and biases and shuffle batches independently. Each stops after 11 consecutive epochs without a training loss improvement of at least 0.0001, or at 1,000 epochs. We compare the stopping epoch, the full half-MSE loss curve, and all 205 test predictions with scikit-learn’s `MLPRegressor`.

Both implementations stopped at epoch 903 for sigmoid and epoch 249 for tanh and ReLU. Their loss curves agreed within 1e-12 at every epoch. The sigmoid test RMSE was **7.1710 MPa** for both models. All 205 predictions matched exactly for tanh and ReLU before rounding. [Prediction comparison figure](figure/concrete_strength_comparison.png)

## Run locally

The notebook was verified with Python 3.13.5 on Windows. The environment uses
NumPy 2.1.3, SciPy 1.18.1, pandas 2.2.3, scikit-learn 1.6.1, Matplotlib 3.10.0,
pytest 9.2.0, Jupyter Notebook 7.6.5, and ipykernel 6.29.5.

From the repository root, create the environment and start Jupyter:

```sh
conda env create -f environment.yml
conda activate data2060-support-vectors
jupyter notebook
```

Open `src/final_project.ipynb` and choose **Restart Kernel and Run All Cells**.
The notebook runs the unit tests and both model comparisons, and saves the
prediction plot under `figure/`. The ReLU comparison checks exact equality;
floating-point results can depend on the platform and numerical libraries.

## Repository guide

| Location | Contents |
| --- | --- |
| [src/final_project.ipynb](src/final_project.ipynb) | Main report, model implementation, tests, and sklearn comparison |
| [data/](data/) | Concrete strength CSV|
| [figure/](figure/) | Saved test-set prediction plot |

## Authors and contact

Team Support Vectors, Brown University

- Noah Kim · [noah_h_kim@brown.edu](mailto:noah_h_kim@brown.edu)
- Yichen Li · [yichen_li3@brown.edu](mailto:yichen_li3@brown.edu)
- Morgan Lui · [morgan_lui@brown.edu](mailto:morgan_lui@brown.edu)

## License

The project code is available under the [MIT License](LICENSE). The concrete
dataset is available separately under CC BY 4.0. See the
[dataset attribution](data/README-concrete.md).
