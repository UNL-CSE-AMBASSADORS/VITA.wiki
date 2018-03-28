
You can manually transfer files:
* Remote into server using an FTP client
* Change the `server/config.php` file to define prod as true
* Change the `server/config.php` to have the correct database access credentials
* Run the production build.sh file on your local machine (`./scripts/build.sh production`)
* On the server file system, **copy** everything into an OLD directory (in case we need to revert)
* Delete all the files (except the OLD directory)
* Copy the new files from your file system to the new file system
* Verify functionality is still working. If anything is wrong, revert to the files inside the OLD directory
* Delete the OLD directory
* Run the `finalizeDeploy.sh` script