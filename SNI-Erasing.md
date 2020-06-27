> _**WARNING:\
This option is experimental and unstable.\
Please, don't enable SNI Erasing if you're not an advanced PC user and don't have administrator rights.**_


**Applies to:** PowerTunnel v1.12-rc2 and higher

**Summary:** Internet Service Provider (ISP) filters your HTTPS traffic by looking on SNI - Server Name Indication. This method of filtering can be bypassed by removing SNI from your HTTPS requests.

**Table of contents:**
1. [What is SNI](#what-is-sni)
2. [Configuring "Erase SNI" in PowerTunnel](#configuring-erase-sni-in-powertunnel)
3. [Removing PowerTunnel Root CA](#troubleshooting)
4. [Troubleshooting](#removing-powertunnel-root-ca)

***

### What is SNI
[Server Name Indication](https://en.wikipedia.org/wiki/Server_Name_Indication) is an extension to the TLS protocol.

When you're attempting to connect to a HTTP website, the hostname is passed in the request headers, which are unencrypted.\
If you're connecting with HTTPS, the request headers are encrypted, but the hostname can be read from SNI in ClientHello packet. That's how your ISP blocking HTTPS websites.

We have to remove or encrypt SNI to bypass filtering.\
In recent years, ESNI - Encrypted SNI - has been developed to encrypt the hostname, but it's still experimental and most websites doesn't support it.

PowerTunnel supports _Erase SNI_ mode that allow you to remove SNI from your HTTPS requests to blocked websites.\
To do that, we need to replace the original SSL certificate, so you need to install it at the first.

This method may not work anywhere, because some DPI rejects HTTPS requests without SNI or when the SNI is encrypted, also this approach doesn't supported by the most of sites, especially the ones, who checking the SSL certificate.

***

### Configuring "Erase SNI" in PowerTunnel
> You do the following actions on your risk.\
Make sure that you run a [genuine build](https://github.com/krlvm/PowerTunnel/releases) of PowerTunnel to keep your traffic safe.

#### Step 1: enable "Erase SNI"
If you're running PowerTunnel in console mode, just add `-erase-sni` key:\
`$ java -jar PowerTunnel.jar -erase-sni`

You can enable this option from the user interface:\
<img src="https://raw.githubusercontent.com/krlvm/PowerTunnel/wiki-attachments/attachments/erase-sni/step1-ui.png" alt='Step 1: enable "Erase SNI" from the UI' width="50%"/>

_Tip: disable "chunking" option to more stable work_

#### Step 2: fill the government blocklist
Global mode is enabled by default, but this method can break the most of unblocked websites, so PowerTunnel uses selective SNI erasing.\
Clean `government-blocklist.txt` and fill it with a list of the blocked domains in your country.

#### Step 3: install PowerTunnel Root CA
> The certificate generates on the first run of the PowerTunnel with this option enabled.\
All certificates are unique, neither PowerTunnel developers nor someone else has its password. The password is stored in `options.ini`.\
PowerTunnel never decrypts your traffic.

PowerTunnel re-crytps your HTTPS session to remove SNI, so you have to install PowerTunnel Root CA.\

### Removing PowerTunnel Root CA
### Troubleshooting