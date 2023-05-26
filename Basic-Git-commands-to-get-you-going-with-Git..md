## Create a working copy of a local repository:
Wamp Server - C:\wamp64\www> git clone https://github.com/ictslgti/Hire-Worker.git                                                                          
or                                                                                                                                                                        
xampp Server - C:\xampp\htdocs git clone https://github.com/ictslgti/Hire-Worker.git

C:\wamp64\www> cd Hire-Worker or C:\xampp\htdocs> cd Hire-Worker

## Configure the author name and email address to be used with your commits.
git config --global user.name YOUR USERNAME                                                                                                                     
git config --global user.email YOUR EMAIL

## Fetch and merge changes on the remote server to your working directory:
git pull 

## Add one or more files to staging (index):
git add FILENAME.EXTENSION

## Commit changes to head (but not yet to the remote repository):
git commit -m "WRITE SOMETHING"

## Send changes to the master branch of your remote repository:
git push 
