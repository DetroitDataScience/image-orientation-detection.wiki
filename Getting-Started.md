# Getting Started on OSX

1. Clone the repository:

    ```
    git clone git@github.com:DetroitDataScience/image-orientation-detection.git
    ```

2. The training and test data is pretty large and you probably don't need it right now.  However, it is stored in the image-orientation-detection-data git repository.

    ```
    git clone git@github.com:DetroitDataScience/image-orientation-detection-data.git ./image-orientation-detection/data
    ```

3. Install [python 2.7.x](https://www.python.org/downloads/) if you do not already have it.  You can run `python --version` to see if python is already installed.

3. 

    ```
    brew install pkg-config
    brew install gcc
    ```

4. Install the python dependancies found in requirements.txt

    ```
    #pip install numpy
    #pip install scipy
    #pip install matplotlib
    #pip install -U scikit-image
    #pip install -U scikit-learn
    pip install -r requirements.txt
    ```

5. Run the `student.py` application

    ```
    python student.py
    ```