# webserver-workshop
Ubuntu Desktop webserver workshop with Nginx, DNS, and HTTPS.


# PARTICIPANT HANDS-ON GUIDE

Ubuntu Desktop 24.04 LTS | Linux | Nginx | DNS | HTTPS | Reverse Proxy
Adaptive Network Laboratory, Telkom University
English edition · Chongqing workshop · 2026

## HOW TO USE THIS GUIDE

Work inside the Ubuntu Desktop VM imported from the instructor-provided OVA.
Open Terminal with Ctrl+Alt+T, or open Show Apps and search for Terminal.
Use Ctrl+Shift+C and Ctrl+Shift+V to copy and paste in Terminal.
If a VirtualBox shortcut is intercepted, open Terminal from Show Apps.
Run Linux commands in Ubuntu Terminal, not Windows PowerShell.
Use Firefox inside Ubuntu for the main browser exercises.
Run one command block at a time and wait for it to finish.
When sudo asks for your password, typing produces no visible characters.
Copy commands without a prompt symbol. Do not copy explanatory paragraphs.
In the TXT edition, copy file contents only between BEGIN FILE CONTENT and
END FILE CONTENT. Exclude both marker lines.
The personal blog is one self-contained index.html file with embedded CSS.
Its complete source is included in Chapter 7. No separate images, fonts,
or scripts are required, and the saved page can be served offline.
GitHub access and package installation require a working internet connection.
The instructor supplies the GitHub repository URL and the workshop password.
A local copy of this guide is also in /home/ubuntu/workshop/docs/.

## LAB SETTINGS

Ubuntu account: ubuntu
VM Host-only address: 192.168.56.10/24
Windows Host-only address: 192.168.56.1/24
VirtualBox Adapter 1: NAT, normally enp0s3, DHCP
VirtualBox Adapter 2: Host-only, normally enp0s8, static IPv4
Nginx website root: /var/www/participant.netschool2026.com/html
Website names: netschool2026.com and participant.netschool2026.com
Forward DNS zone: netschool2026.com
Reverse DNS zone: 56.168.192.in-addr.arpa
These names are used only in the classroom lab. This exercise does not
register a public domain or make the VM publicly reachable.
Each PC has its own isolated Host-only network and one workshop VM.
If multiple workshop VMs share one Host-only network, the instructor must
assign unique addresses and update the DNS examples before the class.
If your interface names or addresses differ, ask the instructor before
copying interface-specific commands.

## CHAPTER 1 - START UBUNTU DESKTOP

1. Start the imported VM in VirtualBox.
2. Log in as ubuntu using the password supplied by the instructor.
3. Open Terminal with Ctrl+Alt+T.
4. Open Firefox from the Ubuntu dock or Show Apps.
5. Open the GitHub repository URL provided by the instructor.
6. Open docs/participant-guide.md for the formatted copy-and-paste guide.
   Use the copy button on each code block.
7. For offline access, use Files > Home > workshop > docs and open
   Participant_Webserver_Hands_On_Ubuntu_Desktop_EN.txt.

## CHAPTER 2 - CHECK THE DESKTOP NETWORK

```bash
ip -br -4 addr
ip route
nmcli device status
```

Expected: the NAT interface has an address such as 10.0.2.15; the
Host-only interface has 192.168.56.10/24. The default route uses NAT.
A Host-only connection must not become the default internet route.
The OVA should already contain these settings.
To inspect them graphically, open Settings > Network. Identify the
Host-only wired connection by its device or MAC address, open its gear
button, and open IPv4. It should use Manual, address 192.168.56.10,
netmask 255.255.255.0, and an empty gateway. Leave the NAT connection on
Automatic (DHCP). Do not change a connection unless the instructor asks.
A working external HTTPS request checks both internet access and DNS:

```bash
curl -I --connect-timeout 10 https://ubuntu.com
```

If this fails, ask the instructor to check NAT, DNS, and the lab network
before attempting package installation.

## CHAPTER 3 - ESSENTIAL LINUX COMMANDS

### 3.1 Prepare the practice files

```bash
mkdir -p ~/linux-practice
cd ~/linux-practice
nano notes.txt
```

Type: Hello from our Linux workshop.
Save with Ctrl+O, press Enter, then exit with Ctrl+X.
The following examples are a command reference, not one large script.
Return to the practice folder whenever necessary:

```bash
cd ~/linux-practice
```

### whoami - Show the current user

Print the username of the current shell. The prepared account is ubuntu.

```bash
whoami
```

### su - Switch user

Open a login shell as the ubuntu account. Enter the account password if
requested. The final exit returns to the previous shell.

```bash
su - ubuntu
whoami
exit
```

### sudo -i - Open an administrator shell

Open a root login shell through sudo. whoami shows root. Exit this
root shell before continuing the other examples.

```bash
sudo -i
whoami
exit
```

### pwd - Show the current directory

Display the full path. For the prepared account, the practice folder
is /home/ubuntu/linux-practice.

```bash
cd ~/linux-practice
pwd
```

### mkdir - Create a directory

Create a folder inside the current directory.

```bash
mkdir demo-folder
```

### ls - List files and directories

ls shows names. ls -la also shows details and hidden entries.

```bash
ls
ls -la
```

### cd - Change directory

Move to /etc, display its path, and return to the practice folder.

```bash
cd /etc
pwd
cd ~/linux-practice
```

### clear - Clear the display

Clear the terminal display. Files remain on disk.

```bash
clear
```

### cp - Copy a file

Copy notes.txt while preserving the original.

```bash
cp notes.txt notes-copy.txt
```

### mv - Move or rename a file

Create a sample copy, then rename that copy.

```bash
cp notes.txt before-rename.txt
mv before-rename.txt after-rename.txt
```

### find - Search for a file

Search inside the practice directory and its subdirectories.

```bash
find ~/linux-practice -name "notes.txt"
```

### rmdir - Remove an empty directory

Create an empty sample folder, then remove it.

```bash
mkdir empty-folder
rmdir empty-folder
```

### touch - Create an empty file

Create a file if missing, or update its timestamps if it exists.

```bash
touch example.txt
```

### nano - Edit a text file

Open the file. Save with Ctrl+O and Enter; exit with Ctrl+X.
Use Ctrl+Shift+V when pasting from the clipboard into this terminal.

```bash
nano notes.txt
```

### sudo - Run one administrator command

List the root account home directory using sudo permission.

```bash
sudo ls /root
```

### man - Read a manual

Read the ls manual. Scroll with arrow keys; press q to leave it.

```bash
man ls
```

### rm - Remove a file

Create and delete only this sample file.

```bash
touch remove-me.txt
rm remove-me.txt
```

### cat - Display a file

Display the text saved in notes.txt.

```bash
cat notes.txt
```

### chown - Change ownership

Set the practice file owner to ubuntu, then inspect the owner.

```bash
sudo chown ubuntu:ubuntu notes.txt
ls -l notes.txt
```

### apt update - Refresh package information

Refresh the local package list. This does not upgrade every installed
package. Wait for completion before running another apt command.

```bash
sudo apt update
```

### apt install - Install a package

Install a named package and its dependencies. Run this Nginx example
when you reach Chapter 4.

```bash
sudo apt install nginx
```

### curl - Request a URL

Run after Chapter 4 installs Nginx. Show the response from the local
web server; 127.0.0.1 is this Ubuntu VM.

```bash
curl http://127.0.0.1/
```

### wget - Download a file

Run after Chapter 4. Save the local web page in the practice folder.
The -O option uses an uppercase letter O.

```bash
cd ~/linux-practice
wget -O downloaded-page.html http://127.0.0.1/
```

### exit - Leave a shell

End the current terminal shell. In a nested su or sudo -i shell, this
returns to its parent. In an SSH shell, this disconnects SSH. Use a new
Terminal window if your current terminal closes.

```bash
exit
```

### reboot - Restart Ubuntu

Save your work and run only when the instructor requests a restart.
This restarts the VM and interrupts any active SSH session.

```bash
sudo reboot
```

## CHAPTER 4 - INSTALL AND CHECK NGINX

### 4.1 Install Nginx

```bash
sudo apt update
sudo apt install nginx
```

If asked to continue, type Y and press Enter. Wait for installation
to finish. Do not run two package installations at the same time.

### 4.2 Check the service and listening port

```bash
sudo systemctl status nginx --no-pager
sudo ss -tulpn | grep nginx
curl -I http://127.0.0.1/
```

Expected: active (running), a listener on port 80, and an HTTP response.
To learn the service controls, run the next commands one at a time:

```bash
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
```

### 4.3 Open the page from Ubuntu Desktop

In Firefox inside Ubuntu, press Ctrl+L, enter the following URL, and
press Enter. You should see the default Nginx welcome page.

```text
http://127.0.0.1/
```

This is the browser exercise. curl in Terminal is a separate way to
inspect the same web server.

## CHAPTER 5A - PRACTICE LOCAL HOSTS MAPPINGS

This short exercise uses separate .test names so it will not hide
the DNS server exercise later. Edit the Ubuntu VM hosts file:

```bash
sudo nano /etc/hosts
```

Keep the existing lines, and append the following two lines:

```text
192.168.56.10 an.webserver.test
192.168.56.1 host.lab.test
```

Save and exit Nano. Test the exact names you added:

```bash
getent hosts an.webserver.test
getent hosts host.lab.test
curl -I http://an.webserver.test/
```

Optional: ping the Windows Host-only address. Windows may block ICMP
echo requests; a ping timeout alone does not prove that Nginx is broken.

```bash
ping -c 3 host.lab.test
```

Open http://an.webserver.test/ in Firefox inside Ubuntu.
These mappings affect only the Ubuntu VM. Windows browser access has a
separate optional appendix at the end.

## CHAPTER 5B - BUILD A LOCAL DNS SERVER WITH BIND9

### 5B.1 Install the DNS tools

```bash
sudo apt install bind9 bind9utils dnsutils
sudo mkdir -p /etc/bind/zones
```

### 5B.2 Declare the forward and reverse zones

```bash
sudo nano /etc/bind/named.conf.local
```

For this fresh workshop VM, enter the following two zone declarations.
If there are existing instructor-managed zones, preserve them.

```conf
zone "netschool2026.com" IN {
    type master;
    file "/etc/bind/zones/db.netschool2026.com";
};

zone "56.168.192.in-addr.arpa" IN {
    type master;
    file "/etc/bind/zones/db.192.168.56";
};
```

### 5B.3 Configure the forward zone

```bash
sudo nano /etc/bind/zones/db.netschool2026.com
```

```dns
$TTL 300
@   IN  SOA ns1.netschool2026.com. hostmaster.netschool2026.com. (
        2026120101 ; Serial: increase after editing this zone
        3600       ; Refresh
        900        ; Retry
        604800     ; Expire
        300        ; Negative cache TTL
)
@           IN  NS      ns1.netschool2026.com.
@           IN  A       192.168.56.10
ns1         IN  A       192.168.56.10
participant IN  CNAME   netschool2026.com.
```

The SOA mailbox hostmaster.netschool2026.com. represents
hostmaster@netschool2026.com. A dot separates the mailbox from the
opening parenthesis. ns1 has its own A record; participant is an alias.
Increase the serial number whenever you edit this zone.

### 5B.4 Configure the reverse zone

```bash
sudo nano /etc/bind/zones/db.192.168.56
```

```dns
$TTL 300
@   IN  SOA ns1.netschool2026.com. hostmaster.netschool2026.com. (
        2026120101 ; Serial: increase after editing this zone
        3600       ; Refresh
        900        ; Retry
        604800     ; Expire
        300        ; Negative cache TTL
)
@   IN  NS  ns1.netschool2026.com.
10  IN  PTR netschool2026.com.
```

Owner 10 in this reverse zone represents 192.168.56.10. It points to
the canonical name netschool2026.com., which has the matching A record.

### 5B.5 Limit the DNS listener to the lab

Open the existing options file and replace its options block with
this lab configuration. Keep only one options block in the file.

```bash
sudo nano /etc/bind/named.conf.options
```

```conf
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.56.10; };
    listen-on-v6 { none; };
    allow-query { localhost; 192.168.56.0/24; };
    allow-transfer { none; };
    recursion no;
    dnssec-validation auto;
};
```

This BIND9 instance answers the local lab zones. It does not provide
recursive internet DNS. NAT continues to provide internet access and
external DNS; the next client step routes only the lab domain to BIND9.

### 5B.6 Validate and start DNS

```bash
sudo named-checkconf
sudo named-checkzone netschool2026.com /etc/bind/zones/db.netschool2026.com
sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/zones/db.192.168.56
```

Both zone checks must end in OK, and named-checkconf should produce
no error. If a check fails, fix the named file before restarting BIND9.

```bash
sudo systemctl restart bind9
sudo systemctl enable named
sudo systemctl status named --no-pager
```

On Ubuntu, bind9 is the familiar service alias; named is the canonical
service unit. Expected service state: active (running).

### 5B.7 Ask the DNS server directly

```bash
dig @192.168.56.10 netschool2026.com A +short
dig @192.168.56.10 participant.netschool2026.com A +short
dig @192.168.56.10 -x 192.168.56.10 +short
```

Expected answers: 192.168.56.10 for the base domain; the canonical
name and 192.168.56.10 for the participant alias; and netschool2026.com.
for the reverse query. These direct queries test BIND9 independently
of browser settings or the Ubuntu client resolver.

### 5B.8 Route the lab domain through BIND9 on Ubuntu Desktop

Run in the same Ubuntu Terminal. This assumes the prepared Host-only
interface is enp0s8. First inspect the connection name:

```bash
nmcli -g GENERAL.CONNECTION device show enp0s8
```

It should show an active connection name, not --. If the device is
unmanaged, ask the instructor to finish the Desktop/NetworkManager
preparation. Do not replace the NAT connection DNS settings.
The next block saves the active Host-only profile name in a shell
variable, sets a DNS routing domain, and reapplies that profile:

```bash
LAB_CONNECTION="$(nmcli -g GENERAL.CONNECTION device show enp0s8)"
sudo nmcli connection modify "$LAB_CONNECTION" \
  ipv4.dns "192.168.56.10" \
  ipv4.dns-search "~netschool2026.com" \
  ipv4.ignore-auto-dns yes \
  ipv4.never-default yes
sudo nmcli connection up "$LAB_CONNECTION"
sudo resolvectl flush-caches
```

The leading ~ makes this a DNS routing domain. Requests for
netschool2026.com and its subdomains use the lab DNS server. Other
names continue to use the NAT connection resolver.
Verify the normal Ubuntu resolver, which the browser can use:

```bash
resolvectl query netschool2026.com
resolvectl query participant.netschool2026.com
getent hosts participant.netschool2026.com
curl -I http://participant.netschool2026.com/
```

At this stage HTTP can still show the default Nginx page. The personal
blog is created in Chapter 7.

## CHAPTER 6 - CREATE A SELF-SIGNED TLS CERTIFICATE

```bash
sudo apt install openssl
```

Generate one certificate with both website names in its Subject
Alternative Name (SAN). Copy this entire multi-line command:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-selfsigned.key \
  -out /etc/ssl/certs/nginx-selfsigned.crt \
  -subj "/CN=participant.netschool2026.com" \
  -addext "subjectAltName=DNS:participant.netschool2026.com,DNS:netschool2026.com"
sudo chmod 600 /etc/ssl/private/nginx-selfsigned.key
```

The .key file is the server private key; do not copy it to GitHub.
The .crt file is the certificate presented to clients. The -nodes option
stores the private key without a password; it does not disable HTTPS
encryption. In OpenSSL 3, -noenc is the newer spelling of this option.
Inspect only the public certificate details:

```bash
openssl x509 -in /etc/ssl/certs/nginx-selfsigned.crt \
  -noout -subject -issuer -dates -ext subjectAltName
```

## CHAPTER 7 - SERVE YOUR PERSONAL BLOG

### 7.1 Understand the blog template

You will create a short personal blog in English. It contains a blog
heading, one article titled My Experience in Indonesia, an About Me
section, and a footer. Participants replace the bracketed placeholders
with their own name, university, and two sentences about their experience.
HTML and CSS are in the same file. No image preparation is needed.

### 7.2 Open index.html

```bash
sudo mkdir -p /var/www/participant.netschool2026.com/html
sudo nano /var/www/participant.netschool2026.com/html/index.html
```

Paste the complete personal blog code below into an empty index.html.
The full HTML and CSS are included here; there is no separate page to
open or link to. In the TXT edition, copy only between BEGIN FILE CONTENT
and END FILE CONTENT, excluding those marker lines.
Save with Ctrl+O, press Enter, then exit with Ctrl+X.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Personal Blog</title>
  <style>
    * { box-sizing: border-box; }
    body {
      max-width: 680px;
      margin: 0 auto;
      padding: 24px 16px;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #334155;
      background: #f1f5f9;
    }
    header, footer { text-align: center; padding: 16px 0; }
    article, section {
      background: white;
      padding: 20px;
      margin: 16px 0;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
    }
    h1, h2 { color: #0f172a; }
    h2 { font-size: 20px; margin-top: 0; }
    footer { color: #64748b; font-size: 14px; }
  </style>
</head>
<body>
  <header>
    <h1>[Your Name]'s Blog</h1>
    <p>My learning journey in Indonesia.</p>
  </header>
  <main>
    <article>
      <h2>My Experience in Indonesia</h2>
      <p>[Write one sentence about something you tried in Indonesia.]</p>
      <p>[Write one sentence about what you learned from it.]</p>
    </article>
    <section>
      <h2>About Me</h2>
      <p>I am [Your Name], a student at [Your University].</p>
    </section>
  </main>
  <footer>&copy; 2026 [Your Name]</footer>
</body>
</html>
```

### 7.3 Create the Nginx HTTPS configuration

```bash
sudo nano /etc/nginx/conf.d/participant.netschool2026.com.conf
```

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name netschool2026.com participant.netschool2026.com;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/participant.netschool2026.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    listen [::]:80;
    server_name netschool2026.com participant.netschool2026.com;
    return 302 https://$host$request_uri;
}
```

Port 443 serves HTTPS. Port 80 returns a temporary 302 redirect.
The $host variable preserves the domain entered by the visitor;
$request_uri preserves the requested path and query parameters.

### 7.4 Test and reload Nginx

```bash
sudo nginx -t
```

Continue only when the configuration test succeeds:

```bash
sudo systemctl reload nginx
```

Changing static HTML does not require a service reload. The reload
here applies the newly created Nginx server configuration.

### 7.5 Open your personal blog in Firefox inside Ubuntu

```text
https://participant.netschool2026.com/
```

A self-signed certificate is not automatically trusted. In Firefox,
for this instructor-prepared local VM, use Advanced and then Accept
the Risk and Continue if that option is available. This permits the
lab connection but does not establish certificate trust.
Expected page: [Your Name]'s Blog, a My Experience in Indonesia article,
an About Me section, and a 2026 footer, all in English.
The page heading or appearance alone does not prove HTTPS validation.
Check the browser URL and use the technical checks in Chapter 8.
If your browser has a certificate error without a continue option,
show the exact error code to the instructor.

### 7.6 Personalize your blog

Open index.html again with Nano.
Replace every [Your Name] with your name and [Your University] with
your university name.
Replace the first bracketed article paragraph with one sentence about
something you tried in Indonesia.
Replace the second bracketed article paragraph with one sentence about
what you learned from that experience.
Keep the surrounding HTML tags and CSS. Remove the square brackets
from your final text.
Save with Ctrl+O and Enter, exit with Ctrl+X, then refresh Firefox.
You do not need to reload Nginx just to update this static HTML file.

## CHAPTER 8 - VERIFY HTTP AND HTTPS

### 8.1 Check the HTTP redirect

```bash
curl -I http://participant.netschool2026.com/
```

Expected: HTTP/1.1 302 and a Location header containing
https://participant.netschool2026.com/.

### 8.2 Inspect the HTTPS response for this self-signed lab

```bash
curl -k -I https://participant.netschool2026.com/
```

Expected: an HTTP 200 response. The -k flag skips certificate
verification for this diagnostic request; it is not evidence that
the certificate is trusted. A normal curl request may reject the
self-signed certificate until trust has been configured.

### 8.3 Check the personal blog content

```bash
curl -k https://participant.netschool2026.com/
```

The response should contain the My Personal Blog title, your name,
and your two experience sentences after personalization.
Refresh Firefox to see the same updated blog. The page uses only
index.html and its embedded CSS.

## CHAPTER 9 - OPTIONAL: A REAL NGINX REVERSE PROXY

Complete the static HTTPS exercise first. This optional section
adds an actual backend and proxy_pass; HTTPS alone is not a proxy.
Keep the existing Terminal open and open a second Ubuntu Terminal.

### 9.1 Start the backend in the second Terminal

```bash
python3 -m http.server 8080 --bind 127.0.0.1 \
  --directory /var/www/participant.netschool2026.com/html
```

Leave this terminal running. This lightweight server is a classroom
backend, not a production application server. Only the VM loopback
address can reach its port directly.

### 9.2 Add a location inside the existing HTTPS server block

```bash
sudo nano /etc/nginx/conf.d/participant.netschool2026.com.conf
```

In the first Terminal, insert the following location block inside
the existing server block that listens on 443. Put it before that
server block closing brace. Preserve the existing location / block
and the separate HTTP redirect server block. Do not create a second
HTTPS server with the same names.

```nginx
# Optional exercise: insert inside the existing HTTPS server block.
location /backend/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

```bash
sudo nginx -t
```

When the test succeeds:

```bash
sudo systemctl reload nginx
curl -I http://127.0.0.1:8080/
curl -k -I https://participant.netschool2026.com/backend/
```

Open https://participant.netschool2026.com/backend/ in Firefox.
Nginx accepts the HTTPS request and forwards it to the Python backend.
The trailing slash on proxy_pass strips the /backend/ prefix. The
backend serves the same personal blog HTML with its embedded CSS.
Stop the backend by pressing Ctrl+C in its Terminal when finished.
/backend/ then returns 502 until the backend is started again; the
main static personal blog at / continues to work.

## APPENDIX A - OPTIONAL WINDOWS HOST BROWSER ACCESS

The main exercises use Firefox inside Ubuntu. To open the same page
in a Windows browser, configure name resolution on Windows separately.
Open PowerShell or Command Prompt as Administrator, then run:

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

Append these lines to the existing hosts file. Save it as hosts
without a .txt extension. Do not remove unrelated existing entries.

```text
192.168.56.10 netschool2026.com
192.168.56.10 participant.netschool2026.com
```

```powershell
ipconfig /flushdns
```

Open https://participant.netschool2026.com/ in the Windows browser.
A self-signed certificate warning is expected here as well.
These hosts entries apply only to Windows; they are not a test of BIND9.
Windows nslookup queries DNS and does not use the hosts file.
For a Windows HTTP check, use curl.exe to avoid PowerShell alias confusion:

```powershell
curl.exe -I http://participant.netschool2026.com/
```

### Optional Windows ping allowance

Only if the instructor needs Ubuntu-to-Windows ping: in Administrator
PowerShell, run the narrow rule below. It uses the Host-only IP rather
than a hard-coded adapter display name. It is not required for HTTP.

```powershell
New-NetFirewallRule -DisplayName "AN Lab - Ping from Ubuntu" -Direction Inbound -Action Allow -Protocol ICMPv4 -IcmpType 8 -LocalAddress 192.168.56.1 -RemoteAddress 192.168.56.10 -Profile Any
```

After the lab, remove only that rule if it was created for this session:

```powershell
Remove-NetFirewallRule -DisplayName "AN Lab - Ping from Ubuntu"
```

## APPENDIX B - TROUBLESHOOTING

Terminal shortcut does nothing:
Open Show Apps > Terminal. You can also use VirtualBox Input > Keyboard
> Soft Keyboard to send a shortcut to the VM.

Server not found:
First compare dig @192.168.56.10 with resolvectl query. If direct dig
works but resolvectl fails, check the Host-only DNS routing domain in
Chapter 5B.8. If system resolution works but Firefox fails, inspect
Firefox DNS over HTTPS settings and ask the instructor to use the
system resolver for this lab. Changing Nginx does not fix DNS lookup.

Nginx test fails:
Read the exact filename and line number. Check braces, semicolons,
certificate paths, and spelling. Reload only after nginx -t succeeds.

403 Forbidden:
Check that index.html exists and that Nginx can read it and traverse
the web directory. For the prepared public lab files:

```bash
sudo chmod 755 /var/www/participant.netschool2026.com
sudo chmod 755 /var/www/participant.netschool2026.com/html
sudo chmod 644 /var/www/participant.netschool2026.com/html/index.html
```

Old content still visible:
Save index.html at the configured website root, then refresh Firefox.
Check the response in Chapter 8.3 if an older page is still shown.

BIND9 fails to start:
Run named-checkconf and both named-checkzone commands. Check whether
192.168.56.10 is assigned to the VM and inspect recent service logs:

```bash
sudo journalctl -u named -n 30 --no-pager
```

Apt cannot reach a repository:
Check internet access through NAT, the NAT default route, and external
DNS. A Host-only link must not replace NAT as the default route.
Do not launch a second apt process while another installation is active.

HTTPS warning:
A matching SAN fixes hostname coverage but not trust. A self-signed
certificate still needs explicit local trust to remove the warning.

502 on /backend/:
Check that the Python backend Terminal is still running and that
http://127.0.0.1:8080/ answers from the Ubuntu VM.

SSH is optional for this Desktop workflow:
If SSH is installed, connect from Windows to the Host-only address:

```powershell
ssh ubuntu@192.168.56.10
```

If SSH reports a changed host key after replacing a VM, verify its
new fingerprint through the VM console before updating known_hosts.

## COMPLETION CHECKLIST

[ ] Ubuntu Desktop opens, and Terminal is accessible.
[ ] NAT provides internet access; Host-only has 192.168.56.10/24.
[ ] Linux file-management examples work in ~/linux-practice.
[ ] Nginx is active and serves the initial HTTP welcome page.
[ ] The .test hosts exercise uses the exact names that were added.
[ ] Forward and reverse DNS validation ends in OK.
[ ] Direct DNS queries and Ubuntu system DNS queries work.
[ ] HTTP redirects to the same domain over HTTPS.
[ ] The English personal blog appears with your name and university.
[ ] Both article prompts have been replaced with your own two sentences.
[ ] The certificate includes both DNS names in SAN.
[ ] The self-signed certificate trust limitation is understood.
[ ] Optional: /backend/ works while the backend is running.
