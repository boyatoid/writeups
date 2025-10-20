# –Starting point–

* $ip \=\> the ip of the target machine, replace this with whatever it is for you  
* Make sure “ike-scan” and “psk-crack” are installed  
* Root permissions are required

**This writeup assumes you have connected to hackthebox via VPN or other means already**

# Initial Recon

1. We need to see what ports are open on the box in order to gain entry, seeing what serverices are open on the box also allow us to narrow down what the machine is (webserver, domain controller, etc)

First we do a TCP nmap scan,   
**nmap \-sS \-sC \-A \-vv \-oN expressway $ip**

* \-sS \=\> TCP stealth scan  
* \-sC \=\> Scan using nmap scripts (for additional info, maybe vuln information)  
* \-A \=\> Get all information you can (OS version, etc)  
* \-vv \=\> double verbose, to make sure there are no errors and everything is okay  
* \-oN \=\> output the scan to file expressway to look back at if needed 

We find one TCP port open, a hardened SSH service. So we need to look elsewhere for a point of entry :(

Lets attempt an UDP scan to see if there are any other services,   
**nmap \-sU \-T5 \-vv \-oN expressway\_upd $ip**

* \-sU \=\> UDP scan  
* \-T5 \=\> the quickest possible scan, it will still take awhile  
* The other 2 are the same\!  
  * Side note, we also see this service is using the domain name “expressway.htb” we can add that to our /etc/hosts file for easier ip-name translation. **sudo nano /etc/hosts** then in the file at the bottom type  
    **$ip expressway.htb**

We find an ‘’ike” service running on port 500, we find it is vulnerable to this [exploit](https://www.exploit-db.com/exploits/22532)  
Using ike-scan, we can get force this service to leak a username and hash via its “aggressive mode”  
	**sudo ike-scan \-A $ip** 

* \-A \=\> aggressive mode  
* This will display the handshake to the service, inside the handshake we see a field “value=ike@expressway.htb”, this is our username the user is “ike”

Using the id we just found **“ike@expressway”**, we can leak the PSK hash for this user also using the aggressive mode tactic  
	**sudo ike-scan \-A –id “ike@expressway.htb” \-P $ip**

* –id \=\> tells the service what id we would like to use to perform the handshake  
* \-P \=\> tells the tool to try and force the PSK hash to leak  
* This will give us the handshake we saw before, but with a massive block of text under that, it will say something like “PSK HASH INFO”, the block of “random” letters and numbers is our hash, copy it and save it to a file like **“hash.psk”**  
  * **touch hash.psk**, then, **nano hash.psk** and paste the hash

Now that we have the hash, we can crack it using psk-crack. Make sure you have rockyou.txt (will be in /usr/share/wordlists/rockyou.txt.gz) on kali, use this command to unzip it: **gzip \-d /usr/share/wordlists/rockyou.txt.gz** 

To crack the hash, we need to use: **psk-crack \-d /usr/share/wordlists/rockyou.txt hash.psk**

* \-d \=\> the wordlist used to crack the hash  
* Hash.psk \=\> the file we made containing the hash

This will give us the password, it will say “**thepasswordhere**” matches SHA-1 hash, the password won’t actually be “passwordhere” but it will follow the given format.

After we obtain the password, we can use the username that was leaked and the ssh port we discovered earlier to login to the box. **ssh ike@expressway.com**, once entered it will ask you about fingerprinting, say yes, then enter the password that we cracked when prompted for ike’s password. 

