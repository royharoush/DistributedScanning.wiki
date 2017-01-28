##Using the script 
you can either add this script to your bashrc file or just source it whenever you want to use it. after sourcing the file you'll see that when you type DistributedScanning and double tab, you will have all of the script functions available. 

![](https://i.imgur.com/81rCm8i.png)


the first command to run to setup your machine is `DistributedScan-Setup `.

it will install some dependencies(jq, pssh, etc) on your systems. 

next you will have to setup your nmnap command files. the time it will take to create your command files varies based on the entropy you want to create in your scan pattern. you have 4 options, which can be shown by typing `DistributedScan-commandFileCreateInfo`

for options 2 and 4 you will not need to have a file called "ports" containing the ports you want to scan. in options 1 and 3 you will specify the ports by either using -p or --top-ports XXX

![](https://i.imgur.com/W3yexzS.png)


### Distributed Scan Functions explained 
* function DistributedScan-commandFileCreate_1 - Creates a non evasive command file for dnmap
* function DistributedScan-commandFileCreate_2 - Creates a mildly evasive command file for dnmap
* function DistributedScan-commandFileCreate_3 - Creates a fairly evasive command file for dnmap
* function DistributedScan-commandFileCreate_4 - Creates a a very evasive command file for dnmap
* function DistributedScan-commandFileCreateInfo - Lists information about the different command filese and their creation
* function DistributedScan-parseResults - Parse nmap output files, specifically Gnmap and XML Files output. after all is done the proccessed files will be compressed.
* function DistributedScan-Setup - Installs several small utils to enable working with this project
* function DistributedScan-vpsExecuteCommand - Executes a command on all of the scanners using PSSH 
* function DistributedScan-vpsGetResults - Autoamtically connects to all the scanners and grabs the content of the /nmap_output/ folder 
* function DistributedScan-vultrCreateScanners - Creates a specific amount of scanners in a specified location 
* function DistributedScan-vultrDeleteScanners - Provided you with the command line to delete all your scanner, DOES NOT autoamtically deletes scanners.
* function DistributedScan-vultrDnmapServerInfo - Show information on how best to setup a Dnmap server 
* function DistributedScan-vultrGetAllserversCSV - Gets the entire infromation for all your Vultr instances ( not just scanners), in a very detaild CSV file. This will will also contain SSH passwords. This command also attempts to open the file using libreoffice. 
* function DistributedScan-vultrGetAllserversLight - Prints the IP, SUBID and name of all your Vultr instances ( not just scanner), in CSV format on the terminal screen. 
* function DistributedScan-vultrGetAllserversPrint - Printers all of the associted infromation with all your Vultr instances ( not just scanner), in a CSV format on the scree
* function DistributedScan-vultrGetLocations  - Lists Vulter DC locations 
* function DistributedScan-vultrGetScannersInfo - Gets the IP and the SUBID of all of your scanners. These are saved in 2 seperate files. 



###Dnmap Server 

Dnmap was developed by Seb Garcia, and all credit for this tool goes to him. 

in order to use a dnmap server build one and make sure the server works, as there seems to be an issue with the twisted library in later debian releaes.
if you want to import this scripts functions into your dnmap server, run the below command
wget https://raw.githubusercontent.com/royharoush/DistributedScanning/master/bashFunction.sh && source bashFunction.sh
