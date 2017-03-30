The following are some quick guide to installing python.

# Install Python on OSX using Pyenv

1. Install [Homebrew](https://brew.sh/)

    ```
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

2. Install Pyenv(https://github.com/yyuu/pyenv) to manage python versions
    
    ```
    brew install pyenv
    echo 'if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi' >> ~/.bash_profile
    ```

3. Install pyenv-virtualenv(https://github.com/yyuu/pyenv-virtualenv) to easily manage your python virtual environments

    ```
    brew install pyenv-virtualenv
    echo 'if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)"; fi' >> ~/.bash_profile
    ```

4. Navigate to the image-orientation-detection directory.  Install python 2.7.12 and a create a python virtual environment named image-orientation-detection that uses Python 2.7.12

    ```
    pyenv install 2.7.12
    pyenv virtualenv 2.7.12 image-orientation-detection
    ```

5. Navigate to the image-orientation-detection directory and add a pyenv version file. 

    ```
    echo "image-orientation-detection" >> .python-version  
    ```

5. Source your bash profile.

    ```
    ~/.bash_profile
    ```