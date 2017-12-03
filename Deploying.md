Steps (the preferred way):
* Remote into the server using SSH
* Run `cd public_html`
* Run `git pull origin master`
* Run `./scripts/build.sh`
* Verify the functionality is still working. If anything is wrong, revert to the last working version. More than likely this is the command: `git checkout HEAD@{1}`. 

In the event that the preferred way is not working, you can manually transfer files if necessary:
* Remote into server using an FTP client
* Change the server/config.php file to define prod as true
* Change the server/config.php to have the correct database access credentials
* On the server file system, copy everything into an OLD directory (in case we need to revert)
* Delete all the files (except the OLD directory)
* Copy the new files from your file system to the new file system
* Verify functionality is still working. If anything is wrong, revert to the files inside the OLD directory
* Delete the OLD directory
