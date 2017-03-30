The following are some quick guides to installing Python.

# Install Python on OSX using [Pyenv](https://github.com/yyuu/pyenv)

1. Install or update [Homebrew](https://brew.sh/)

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

    **or**

    ```
    brew update
    ```

2. Install [Pyenv](https://github.com/yyuu/pyenv) to manage python versions
    
    ```
    brew install pyenv
    echo 'if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi' >> ~/.bash_profile
    ```

3. Install [pyenv-virtualenv](https://github.com/yyuu/pyenv-virtualenv) to easily manage your python virtual environments

    ```
    brew install pyenv-virtualenv
    echo 'if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)"; fi' >> ~/.bash_profile
    ```

4. Install python 2.7.12 and a create a python virtual environment named `iod`, which stands for image-orientation-detection, that uses Python 2.7.12

    ```
    pyenv install 2.7.12
    pyenv virtualenv 2.7.12 iod
    ```

5. Navigate to the image-orientation-detection directory and add a pyenv version file. 

    ```
    echo "iod" > .python-version  
    ```

5. Source your bash profile.

    ```
    source ~/.bash_profile
    ```