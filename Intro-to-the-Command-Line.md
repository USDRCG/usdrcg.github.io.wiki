###Home Directory

Your home directory is stored on a central storage server and shared over the network to all cluster nodes. By default each home directory has a quota of 250GB storage. If you need more space, contact us and we will try to accommodate you.

###Storage

Users have access to both a shared home directory as well as local scratch storage on each cluster node. Note: Home directories and scratch space are not backed up.

###Scratch directory

Each cluster node has a directory called /scratch which all users may write to. The scratch directory resides on a node’s local disk and ranges from 60GB to 130GB in size, depending on the node.

###Basic Command Line Skills 

To show your current working directory: pwd

To list files in your current directory: ls

To move down in your current working directory tree: cd

To move up in your current working directory tree: cd ..

To move files: mv

To remove files: rm (note, be sure you want to move files as there are no backups on the HPC)

To remove a directory and all of the files in it: rm -r


Once this is complete you will make a .txt file with nano in one of the directories.

Show:

nano name

We will then move the .txt file you created from one directory to another (show this and let

everyone complete task).

-mv

Now we will remove the .txt and directory you put it in

-rm, rm -r

-(express caution here)

Next, we will explore the /share/apps directory.

-example, go into a program and read a man or README

-give them a bit of time to do this