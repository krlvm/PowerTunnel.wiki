> _**WARNING:\
This option is experimental and unstable.\
Please, don't enable SNI Tricks if you're not an advanced PC user and don't have administrator rights.**_


**Applies to:**
- PowerTunnel v1.12 and higher
- PowerTunnel for Android v1.7 and higher

**Summary:** Internet Service Provider (ISP) filters your HTTPS traffic by looking on SNI - Server Name Indication. This method of filtering can be bypassed by removing or modifying SNI in your HTTPS requests.

**Table of contents:**
1. [What is SNI](#what-is-sni)
2. [Configuring SNI Tricks in PowerTunnel](#configuring-sni-tricks-in-powertunnel)
3. [Removing PowerTunnel Root CA](#removing-powertunnel-root-ca)
4. [Troubleshooting](#troubleshooting)

***

### What is SNI
[Server Name Indication](https://en.wikipedia.org/wiki/Server_Name_Indication) is an extension to the TLS protocol.

When you're attempting to connect to a HTTP website, the hostname is passed in the request headers, which are unencrypted.\
If you're connecting with HTTPS, the request headers are encrypted, but the hostname can be read from SNI in ClientHello packet. That's how your ISP blocking HTTPS websites.

We have to remove or encrypt SNI to bypass filtering.\
In recent years, ESNI - Encrypted SNI - has been developed to encrypt the hostname, but it's still experimental and most websites doesn't support it.

PowerTunnel supports some tricks with SNI, that allow you to remove or modify SNI in your HTTPS requests to blocked websites.\
To do that, we need to replace the original SSL certificate, so you need to install it at the first.

This method may not work anywhere, because some DPI rejects HTTPS requests without SNI or when the SNI is encrypted, also this approach doesn't supported by the most of sites, especially the ones, who checking the SSL certificate.

_Spoil SNI_ method is more efficient than _Erase SNI_.

***

### Configuring SNI Tricks in PowerTunnel

> You do the following actions on your risk.\
**Make sure that you run a genuine build of PowerTunnel ([PC](https://github.com/krlvm/PowerTunnel/releases)/[Android](https://github.com/krlvm/PowerTunnel-Android/releases)) to keep your traffic safe.**

_The manual below is for the PC version of PowerTunnel. PowerTunnel for Android automatically suggests you to install the certificate when you have this option enabled._

#### Step 1: enable "SNI Tricks"
If you're running PowerTunnel in console mode, just add `-sni-trick [trick]` key, where `[trick]` is a number:
```
1 - SPOIL
2 - ERASE
3 - FAKE (PowerTunnel v1.13 and higher)
```

`$ java -jar PowerTunnel.jar -sni-trick [trick]`

You need to provide a fake host if you choosed `FAKE` trick:\
`$ java -jar PowerTunnel.jar -sni-trick [trick] -sni-trick-fake-host [host]`.\
The fake host is a host of a government resource or a website that is not blocked in your country.\
You can enter the fake host in user interface since version 1.13.

You can enable this option from the user interface:\
<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step1/step1-1.png" alt='Step 1: enable "SNI Tricks" from the UI' width="60%"/>

> **The following options in combination with SNI Tricks can break even more sites, disable them:**\
 All HTTP tricks: Dot after Host, Space after GET, Line break before GET, Mix Host case, 21KB Payload\
 HTTPS Chunking (Fragmentation)

#### Step 2: fill the government blocklist
Global mode is enabled by default, but this method can break the most of unblocked websites, so PowerTunnel uses selective SNI erasing.\
Clean `government-blocklist.txt` and fill it with a list of the blocked domains in your country.

#### Step 3: install PowerTunnel Root CA
> The certificate generates on the first run of the PowerTunnel with this option enabled.\
All certificates are unique, neither PowerTunnel developers nor someone else has its password. The password is stored in `settings.ini`.\
PowerTunnel never decrypts your traffic.

PowerTunnel re-crytps your HTTPS session to remove SNI, so you have to install PowerTunnel Root CA.

1) Go to the PowerTunnel folder, find `powertunnel-root-ca.cer`. If you don't see it, find `powertunnel-root-ca.pem`, copy it to another place and rename it to `powertunnel-root-ca.cer` (you need to [enable "Show file extensions"](https://www.thewindowsclub.com/show-file-extensions-in-windows/) if you're on Windows). If you're on Linux or macOS, you can install `powertunnel-root-ca.pem`.

<details>
  <summary>A more complicated way for Windows</summary>

1) Extract the root certificate

* Open a blocked website

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-1.png" alt="Open a blocked website" width="75%"/>

* Open connection details

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-1.png" alt="Open connection details" width="75%"/>

* Select "Certificate"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-2.png" alt='Select "Certificate"' width="35%"/>

* Go to "Certification Path -> View certificate"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-3.png" alt='Go to "Certification Path"' width="25%"/>

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-4.png" alt='Click "View certificate"' width="25%"/>

* Go to "Details -> Copy to file"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-5.png" alt='Go to "Details"' width="25%"/>

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-6.png" alt='Click "Copy to file"' width="25%"/>

Follow instructions on your screen and extract the certificate to your desktop

</details>

2) Install the root certificate

Short way using CLI: `certutil -addstore "Root" powertunnel-root-ca.cer`

* Open context menu for file `powertunnel-root-ca.cer` and select "Install Certificate"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-7.png" alt='Open context menu and select "Install Certificate"' width="50%"/>

* Install the certificate to "Trusted Root Certification Authorities"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-8.png" alt='Choose "Local Machine"' width="50%"/>

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step3/step3-9.png" alt='Install the certificate to "Trusted Root Certification Authorities"' width="50%"/>

3) Clear your browser cache and restart it

***

### Removing PowerTunnel Root CA
**Manual for Windows:**

Short way using CLI: `certutil -delstore "Root" "PowerTunnel Root CA"`

1) Open the "Run" dialog (Win+R) and execute "certlm.msc"

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/remove/1.png" alt='Open the "Run" dialog' width="40%"/>

2) Remove the certificate

<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/remove/2.png" alt='Remove the certificate' width="75%"/>

**Manual for Android:**\
Go to Settings -> Security -> Trusted Credentials -> User, select "PowerTunnel Root CA" and click "Remove"

***

### Troubleshooting
Seems that this method doesn't work with your ISP's DPI. Keep in mind that some websites want to enforce you using their original certificates, so that method can't be applied to them.\
Use "chunking" method or any encrypted connection, such as VPN or Tor.

**Manual for PC:**\
If you can't access a blocked website check `government-blacklist.txt`.\
If you still have problems with the Root CA, do following actions:
1) Remove the Root CA from your system as described above
2) Remove files `powertunnel-root-ca.p12` and `powertunnel-root-ca.pem` in PowerTunnel folder
3) Open `settings.ini` in PowerTunnel folder
4) Remove the line starting with `powertunnel.cert.password=`
5) Run PowerTunnel again

**Manual for Android:**\
Just clear data of the PowerTunnel Android application.\
Open your system settings, find PowerTunnel in applications section, choose "Data" and tap on "Clear data".\
This also will reset PowerTunnel configuration.

Open an issue in the GitHub repository if you have any questsions.