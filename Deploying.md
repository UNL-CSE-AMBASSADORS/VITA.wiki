You can manually transfer files:
* Run the production build.sh file on your local machine (`./scripts/build.sh production`)
* Ensure the functionality works locally
* Change the `server/config.php` file to define prod as true
* Change the `server/config.php` to have the correct database access credentials and Azure BLOB Storage connection string
* Remote into server using an FTP client
* On the server file system, **copy** everything into an OLD directory (in case we need to revert)
* Delete all the files (except the OLD directory **and the vendor directory** [See footnote])
* Copy the new files from your file system to the new file system
* Verify functionality is still working on server. If anything is wrong, revert to the files inside the OLD directory
* Run the `finalizeDeploy.sh` script


### Footnote
* The `vendor` directory contains the external code for connecting to the Azure BLOB Storage. However, the code only supported PHP5.6+, and so we manually changed some of the library code to work with PHP5.5 that the server ran. For this reason, it is important for the upload-documents functionality that the vendor code does not change. The only changes we actually made to the vendor code was to not use array constants, and instead changed them to array variables--so it is an easy few changes if updating this code is ever necessary.