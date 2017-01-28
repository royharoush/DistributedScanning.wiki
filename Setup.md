# Welcome to the DistributedScanning wiki!

## How to setup:
### Vultr
1. setup an account on Vultr and add some funds to it(for testing, even 5 dollars should be enough) 
2. grab your API key from the account page and make sure you allow your IP address access to the API 
https://my.vultr.com/settings/#settingsapi
3. create a new startup script in this page

https://my.vultr.com/startup/
the startup script should contain this script 

https://github.com/royharoush/DistributedScanning/blob/master/vultrScannerStartupScript.sh

Mind the values of the dnmap_server IP and port, as you might want to change these later.

4. add your SSH public key in this page

https://my.vultr.com/sshkeys/

take a note of your SSH key ID.


All done ! 

### Modifying the script 