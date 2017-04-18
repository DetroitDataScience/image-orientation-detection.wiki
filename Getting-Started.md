# Getting Started on OSX

1. Clone the repository:

    ```
    git clone git@github.com:DetroitDataScience/image-orientation-detection.git
    ```

2. The training and test data is pretty large and you probably don't need it right now.  However, it is stored in the [image-orientation-detection-data](https://github.com/DetroitDataScience/image-orientation-detection-data) git repository.

    ```
    git clone git@github.com:DetroitDataScience/image-orientation-detection-data.git ./image-orientation-detection/data
    ```

3. Install [python v2.7.x](https://github.com/DetroitDataScience/image-orientation-detection/wiki/Install-Python), if you do not already have it.  You can run `python --version` to see if python is already installed.

4. Install or update [Homebrew](https://brew.sh/)

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

    **or**

    ```
    brew update
    ```

5. Install the project's dependancies.

    ```
    brew install pkg-config
    brew install gcc
    cd image-orientation-detection && pip install -r requirements.txt
    ```

6. Run the `student.py` application

    ```
    python student.py
    ```