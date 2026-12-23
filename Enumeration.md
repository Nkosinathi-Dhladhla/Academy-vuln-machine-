# Findings: 
- Machine IP address: 192.168.19.131
- dhclient command was used to renew an IPaddress from a DHCP server (Dynamic Host Configuration Protocol)
- ip a is used to display the ip address

## Open Ports (21, 22, 80):
### Port 80 
- Apache/2.4.38 (Debian)
- Leads to a default page
- dirb will be used to find hidden directories within the webpage (dirb http://192.168.x.x)
- ffuf can also be used to find hidden directories. Start by installing ffuf (apt install ffuf)
   - ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:FUZZ -u http://192.168.x.x/FUZZ
   - This will display all available directories. You can use the exposed credentials to login the /academy directory

### Port 21 
- Port 21 is the default TCP port for the File Transfer Protocol (FTP) control channel, which handles login credentials, commands, and server responses rather than the actual file data
- The following commands will be used for exploitation:
  - ftp 192.168.138.129 (Login using anonymous as the username and password) (Now that we have logged in we have the opportunity to put and get files) 
  - ls (To list the files and directories)
    - This example is displaying the file note.txt
  - get note.txt (This command will allow us to retrieve the file)
  - exit
  - cat note.txt to open the note.txt file
    - note.txt contains the password that is in hash format. To verify that this is truly a hash you can use the command 'hash-identifier' to verify whether this is truly a hash or not.
    - Through this command we find out that this is an md5 hash
    - This hash will be cracked on google using the website hashcat crack md5 hash
    - It is advised to use this hashcat on your local machine not your vm because it works better on a gpu not cpu
    - If you want to run it on linux you can use the command: hashcat -m 0 hashes.txt /usr/share/wordlists/rockyou.txt
    - After cracking this hash we find out that the password is 'student'
