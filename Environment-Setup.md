## Downloading the Repository
* Get added as a contributor to our repository by any of the current team members
* Clone the repository to your local machine
* Open up your git CLI (_Git Bash_)
  * `cd` to the folder that you want to hold the repo
  * `git clone CLONE_URL`
    * `CLONE_URL` should be the URL you get from GitHub
    * for this repo, as of June 2017, the URL was `https://github.com/UNL-CSE-AMBASSADORS/VITA.git`
  * We utilize npm, composer, and a git submodule (for PHPExcel), you can install these resources by running the script `./scripts/initRepo.sh`
    * You have to run this command from the project's root directory


## Setting up your server
### Using _MAMP_
* Open _MAMP_
  * If you get an error saying "Port 3306 is already in use", you have to task manager and terminate the process that is using that port--typically that process is `mysqld`
* Go to **Preferences...**
* Under **Ports**, set Apache Port to 80 and the MySQL Port 3306
* Under **PHP**, the version should be at minimum 7. Consult a current team member for the current working version.
* Under **Web Server**, make sure the Web Server is set to **Apache** and set the Document Root to the _path to the repository's root directory_. This should be the same location that you cloned the repository into in the previous step.
* Press **OK**
* **Start** the _MAMP_ Server
* **Test** that it was set up correctly by going to http://localhost/ in your browser. If it worked correctly, you should see the index page of the VITA Website.

### Using _XAMPP_
* Open _XAMPP_
* Next to **Apache**, hit **Config** and then select **Apache (httpd.conf)**
* Find the **DocumentRoot** and set it to the _path to the repository's root directory_. This should be the same location that you cloned the repository into in the previous step.
* Also set the **Directory** to the same value (it should be on the next line)
* For example:
    ```
    DocumentRoot "C:/Users/<username>/Documents/GitHub/VITA"    
    <Directory "C:/Users/<username>/Documents/GitHub/VITA">
    ```
* After saving and closing that file, click **Start** next to **both Apache and MySQL**.
* **Test** that it was set up correctly by going to http://localhost/ in your browser. If it worked correctly, you should see the index page of the VITA Website.
  * Note that you did not need to include a port number. This is because XAMPP defaults to using port 80, which is the default port for http.

## Setting up the Database
### Create a connection
* Ensure that your server is running.
* Open up _MySQL Workbench_
* Hit the **plus sign (+)** to add a connection
* Configure the proper settings
  * Connection name can be anything, for example VitaDev
  * Set port to 3306
  * Set username to `root`
  * Set the default schema to `vita`
* Hit **Test Connection**
  * When prompted for a password, type `root`
  * If the connection fails, ensure that you server is running and that the configurations are correct.
### Run the SQL Scripts to Setup the Database
* Option 1 (only for Windows):
  * Open PowerShell.
  * Navigate to /mysql_scripts/
  * Run the PowerShell script using `./RefreshTestDatabase.ps1`
* Option 2:
  * In _MySQL Workbench_, open all of the files found in the 'mysql scripts' directory of the project
  * For all the SQL files
    * Ensure that the first line is “use vita”
    * Hit Query, and hit “Execute (All or Selection)”
      * If the console shows any errors, consult a team member
