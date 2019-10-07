# macOS:

### Install Homebrew 

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install Python 3.6+

1. Install python version manager `pyenv`: 
`brew install pyenv`
1. Use `pyenv` to check latest Python version:
`pyenv install --list | grep -E ' 3.[67].'`
1. Select one from the list and install the latest Python:
`pyenv install 3.7.4`
    
    ** technically, you could use any 3.6 + version **


### Install gdal:
`brew install gdal`

The tested version is `gdal@2.4.2`

### Install PostgreSQL:
`brew install postgresql`

The tested version is `postgresql@11.5_1`



# Linux (CentOS):
We are using CentOS 7 as the deployment server. If you are using other linux or unix based system to develop, you are responsible to make sure it works or its dependencies work on CentOS 7

### to be filled...
to be filled...