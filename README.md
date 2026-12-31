# CUR factorization

I took two rows and two columns from a small matrix and used them to estimate the whole thing. The numbers below show which entries changed the most.

![Original four by three matrix beside its CUR approximation](figure.svg)

For this example, I used the first and last rows and the last two columns. The selected columns form C, the selected rows form R, and the notebook calculates a smaller matrix U that connects them. Multiplying C, U and R gives the estimate on the right.

[Open the notebook](The%20CUR%20factorization.ipynb)

The first example only needs NumPy. Later sections use Pillow, pandas and Matplotlib to work with `baboon.png` and `supreme_court.csv`.

## Why this approach?

SVD represents patterns with new axes. CUR keeps actual rows and columns, so I can trace the approximation back to the original values. I used NumPy’s pseudoinverse to estimate the matrix connecting them.

## Run the notebook

Use Python 3.12 in a fresh virtual environment.

```sh
git clone https://github.com/aknurrk/CUR-Factorization.git
cd CUR-Factorization
python -m pip install jupyterlab numpy matplotlib pandas pillow
python -m jupyterlab "The CUR factorization.ipynb"
```

Run the first code cell to print C, R, the original matrix and its approximation. The later image and voting examples need `baboon.png` and `supreme_court.csv`, respectively. Those inputs are absent from this repository.
