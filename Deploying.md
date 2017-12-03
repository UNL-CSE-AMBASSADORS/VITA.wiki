Steps:
* Remote into server using an FTP client
* Change the server/config.php file to define prod as true
* Change the server/config.php to have the correct database access credentials
* On the server file system, copy everything into an OLD directory (in case we need to revert)
* Delete all the files (except the OLD directory)
* Copy the new files from your file system to the new file system
* Verify functionality is still working
* Delete the OLD directory

We should probably instead set it up as a git repo, and then pull from master when we update. It would make it a lot easier (and reverting is still easy).