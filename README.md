# Approximating a matrix with its own rows and columns

How much of an image can you reconstruct from a handful of rows and columns? I used that question to explore CUR factorization.

In the [notebook](The%20CUR%20factorization.ipynb), **C** holds selected columns, **R** holds selected rows and **U** connects them. Multiplying the three gives an approximation of the original matrix. One useful feature is that you can trace the selected rows and columns back to the original data.

## Try it

Open the notebook in Jupyter with NumPy, pandas, Pillow and Matplotlib. The image example reads `baboon.png` in grayscale. The second example reads `supreme_court.csv`. Put the relevant file in the notebook’s working directory before running that section.

For the image, compare the outline and the fine texture as you change how many rows and columns you keep.
