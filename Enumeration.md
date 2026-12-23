# Findings: 
- Machine IP address: 192.168.19.131
- dhclient command was used to renew an IPaddress from a DHCP server (Dynamic Host Configuration Protocol)
- ip a is used to display the ip address

## Open Ports (21, 22, 80):
### Port 80 
- Apache/2.4.38 (Debian)
- Leads to a default page

### Port 21 
- Port 21 is the default TCP port for the File Transfer Protocol (FTP) control channel, which handles login credentials, commands, and server responses rather than the actual file data
- The following commands will be used for exploitation:
  - ftp 192.168.138.129 (Login using anonymous as the username and password) (Now that we have logged in we have the opportunity to put and get files) 
  - ls (To list the files and directories)
    - This example is displaying the file note.txt
  - get note.txt (This command will allow us to retrieve the file)
  - exit
  - cat note.txt to open the note.txt file 
    - We don't know where this note.txt has been placed
