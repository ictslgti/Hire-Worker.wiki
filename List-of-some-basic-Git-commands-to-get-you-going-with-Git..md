## Create a working copy of a local repository:
C:\wamp64\www> git clone https://github.com/ictslgti/erms.git
C:\wamp64\www> cd erms

## Configure the author name and email address to be used with your commits.
C:\wamp64\www\erms> git config --global user.name achchuthany
C:\wamp64\www\erms> git config --global user.email [achchuthan@slgti.ac.lk](mailto:achchuthan@slgti.ac.lk)

## Fetch and merge changes on the remote server to your working directory:
C:\wamp64\www\erms> git pull origin master

## Add one or more files to staging (index):
C:\wamp64\www\erms> git add index.php

## Commit changes to head (but not yet to the remote repository):
C:\wamp64\www\erms> git commit -m "your comment about this changes"

## Send changes to the master branch of your remote repository:
C:\wamp64\www\erms> git push -u origin master
