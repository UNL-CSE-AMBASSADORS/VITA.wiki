You can manually transfer files:
* Run the production build.sh file on your local machine (`./scripts/build.sh production`)
* Ensure the functionality works locally
* Change the `server/config.php` file to define prod as true
* Change the `server/config.php` to have the correct database access credentials and Azure BLOB Storage connection string
* Remote into server using an FTP client.
* * Use Port 22.
* On the server file system, **copy** everything into an OLD directory (in case we need to revert)
* * In OLD, rm -rf public_html to remove recursively the directory in there.
* * Then go to vita, cp -R public_html OLD/public_html
* Delete all the files (except the OLD directory **and the vendor directory** [See footnote])
* Copy the new files from your file system to the new file system
* * Select the files (19 directories, 5 files as of February 2022, all in the middle left window, not the "Local Site" or "Remote Site" window), right click and add to queue, then toggle transfer of queue. Overwrite if different size or source newer (I think this ensures dist/ files are overwritten even if they may be the same size)
* * config.php should be the only failed transfer
* Verify functionality is still working on server. If anything is wrong, revert to the files inside the OLD directory
* Run the `finalizeDeploy.sh` script (from `fac/vita`, run `./finalizeDeploy.sh`)


### Footnote
* The `vendor` directory contains the external code for connecting to the Azure BLOB Storage. However, the code only supported PHP5.6+, and so we manually changed some of the library code to work with PHP5.5 that the server ran. For this reason, it is important for the upload-documents functionality that the vendor code does not change. The only changes we actually made to the vendor code was to not use array constants, and instead changed them to array variables--so it is an easy few changes if updating this code is ever necessary. That being said, if you select "Overwrite if different size," it may be possible some documents in /dist/ aren't overwritten, so it is advised to delete the /dist/ directory on the server every time.