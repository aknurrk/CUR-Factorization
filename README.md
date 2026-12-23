# CUR factorization

I took two rows and two columns from a small matrix and used them to estimate the whole thing. The numbers below show which entries changed the most.

![Original four by three matrix beside its CUR approximation](figure.svg)

For this example, I used the first and last rows and the last two columns. The selected columns form C, the selected rows form R, and the notebook calculates a smaller matrix U that connects them. Multiplying C, U and R gives the estimate on the right.

[Open the notebook](The%20CUR%20factorization.ipynb)

The first example only needs NumPy. Later sections use Pillow, pandas and Matplotlib to work with `baboon.png` and `supreme_court.csv`.
