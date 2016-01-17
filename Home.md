## Installation
### Step 1
* Navigate to "Webmin - Webmin Configuration - Webmin Modules" in your Webmin control panel
* Check "From ftp or http URL" radio button and paste this `https://github.com/Real-Gecko/webmin-libraries/raw/master/distrib/libraries-0.1.0.linux.wbm.gz`
* Click install module

### Step 2
* Open "/etc/webmin/config" file on your server with editor of your liking
* Add `no_content_security_policy=1` to the end of file
* Save

Now Libraries module is ready for use by modules.