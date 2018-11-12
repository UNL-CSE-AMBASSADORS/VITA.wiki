You can manually transfer files:
* Run the production build.sh file on your local machine (`./scripts/build.sh production`)
* Ensure the functionality works locally
* Change the `server/config.php` file to define prod as true
* Change the `server/config.php` to have the correct database access credentials
* Remote into server using an FTP client
* On the server file system, **copy** everything into an OLD directory (in case we need to revert)
* Delete all the files (except the OLD directory)
* Copy the new files from your file system to the new file system
* Verify functionality is still working on server. If anything is wrong, revert to the files inside the OLD directory
* Run the `finalizeDeploy.sh` script