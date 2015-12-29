###Download this project
1. Go to https://github.com/bradschm/jss-assettag-importer and click Download Zip
1. Extract the zip file to your preferred location

###Create a JSS User Account
1. Sign into your JSS and open System Settings->JSS User Accounts & Groups  
1. Click the + New button to create a new account  
1. Leave Create Standard Account selected (You could do an LDAP account if you wanted as well)  
1. Provide a username e.g. _API-Asset-Tag-Import (Save this as we will need it for the script later)  
1. Select an Access Level, you will most likely leave this as Full Access  
1. Select Custom as the privilege set  
1. Enter the Full Name e.g. "API Asset Tag Importer"  
1. Enter a password (Save this as we will need it for the script later)  
1. Click the Privileges Tab at the top  
1. Under JSS Objects, Check Create and Read on Smart Computer Groups and Smart Mobile Device Groups  
1. Check Update on Computers, Mobile Devices, and Users  
1. Click Save  

###Setup the CSV File
Inside of the extracted zip folder, replace filename.csv with your CSV file of asset tags and serial numbers. The asset tag must be in the first column and the serial number is the second column. If you change the filename, please note the name of the filename for the next step.  

###Edit the hardcoded values in the jss-assettag-importer.py
1. Open jss-assettag-importer.py in a text editor (Not TextEdit)  
1. Edit jss_host to your JSS address. E.g. "https://your.jss.com"  
1. Edit jss_port to the port your JSS runs on. E.g. "8443" or "443"  
1. If your JSS URL contains anything after the port number, edit jss_path. E.g. "jss" if your JSS URL is "https://your.jss.com:8443/jss"  
1. Edit jss_username if you did not use the example username provided above  
1. Edit the jss_password to the password you provided  
1. Edit the csv_file_name if you are not using filename.csv  
1. Save jss-assettag-importer.py

###Get the required library and run the script  
1. If you have pip installed, type:  
 `sudo pip install -r requirements.txt`   
1. If you don't have pip you can use easyInstall to get pip:   
`sudo easy_install pip` then run `sudo pip install -r requirements.txt`   
1. Open Terminal or a shell window and run the python script.  
```python /path/to/jss-assettag-importer.py```   
Wait for a bit, this will take a while, especially in larger environments.  
 