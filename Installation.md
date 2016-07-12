# Install git

sudo apt-get install git  
mkdir git  
git config --global user.name “alice”  
git config --global user.email alice@mail.com  
git config --global core.editor gedit  
git config --global merge.tool kdiff3  
git config --global credential.helper cache  
git config --global push.default simple  
git config --list  

