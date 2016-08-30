
# Install for Ubuntu 16.04 LTS

## Install git

    sudo apt-get install git  
    mkdir git  
    git config --global user.name “alice”  
    git config --global user.email alice@mail.com  
    git config --global core.editor gedit  
    git config --global merge.tool kdiff3  
    git config --global credential.helper cache  
    git config --global push.default simple  
    git config --list  

## Clone SXP

    git clone https://github.com/pja35/SXP.git  

## Install compiler tools

    sudo apt-get install default-jdk  
    sudo apt-get install nodejs-legacy  
    sudo apt-get install nodejs-npm  
    sudo apt-get install gradle  
    sudo npm install electron-packager -g

## Install GUI

    cd src/main/javascript/client
    electron-packager . SXP --platform=linux --arch=x64 --version=1.2.3

## Install Backend

    cd ~/git/SXP  
    gradle build

## Launch GUI

    cd src/main/javascript/client/SXP-linux-x64  
    ./SXP

## Launch Backend

    gradle run


# Install for MacOS

Use macport instead of apt-get. Slight modifications:

    sudo port install nodejs6
    ...
    sudo port install npm3
    ...
    electron-packager . SXP --platform=darwin --arch=x64 --version=1.2.3
    ...
    cd src/main/javascript/client/SXP-darwin-x64 
    ...
    ./SXP.app

# Install Windows

TODO

# Setting up Eclipse

Install latest version for Java developers. This ought to include support for git (egit) and gradle (buildship), check for instance in 'File > Import...' if the corresponding wizard is proposed. 

To import the project, you must use the Gradle wizard! Accept recommended options such as gradle wrapper. 

Launch by going to gradle tasks pane, 'Application > run'.

