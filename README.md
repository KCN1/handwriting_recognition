## Recognition of handwritten digits

Recognize handwritten  digits in the famous [MNIST dataset](https://en.wikipedia.org/wiki/MNIST_database) using a simple  [k-Nearest Neighbors](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm) model with data augmentation.  

Resulting accuracy: 98.9%.  

One of the most important features of handwriting variability is its slope. Since KNN model simply compares values of each pixel, a handwritten symbols with different slope may not be recognized as similar.  This can be partially compensated by a shear transformation.  

Instructions:  

1. Install `jupyter-notebook`
2. Unzip the files in `data/`
3. Install packages: `pip install -r requirements.txt`
4. Open `mnist_knn_full.ipynb`.  Re-run all cells if you like.