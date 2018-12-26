Gerogia Tech Internship Assignment 
***
# Setup

## Setting up anaconda

* Download anaconda based on your operating system at [Anaconda](https://www.anaconda.com/download/)
* Open the anaconda prompt
* Clone the current repository
 * `git clone https://github.com/siddu1998/Travel-Assistance`

* To set up anaconda environment use the environment.yml  
  * `conda env create -f environment.yml` [here](https://github.com/siddu1998/Travel-Assistance/blob/master/environment.yml) **(recommended)** (This basically sets up the env without any difficulties)
  *  The most important packages include [Pillow](https://anaconda.org/anaconda/pillow), [Tensorflow](https://anaconda.org/conda-forge/tensorflow), Matplotlib, Jupyter (in case you don't use the env clone)

* Navigate to the submission/reserach/object_detection within the repository

* run the Jupyter notebook and open the `red_round_object_detection.ipynb`

* feel free to change images and test
* If you want to test on video stream please do check it out by running using_opencv.py
