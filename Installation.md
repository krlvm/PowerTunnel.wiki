PowerTunnel is a portable Java-application with simple installation process.

# Preparing workspace
## Check Java installation on the your PC
Required Java 8 ang higher to run.

You can get Java from the [official website](https://java.com):
- If your OS is Windows/macOS, launch the installation file downloaded from the site and follow instructions.
- If you OS is Ubuntu (or Ubuntu-based), open terminal and execute `sudo apt install default-jre`

## Getting the binary
Compile it yourself or download it [here](https://github.com/krlvm/PowerTunnel/releases).

# Configuring PowerTunnel
Launch PowerTunnel and start the server. In the PowerTunnel folder will be appear configuration files: `government-blacklist.txt`, `user-blacklist.txt`, `user-whitelist.txt` and `isp-stub.txt`.

## Configuring DPI circumvention-related lists
### Filling government blacklist
Government blacklist is disabled by default, but it can speed up PowerTunnel performance, so consider finding a blacklist of your country.
If you want to use blocklist, you should fill the `government-blacklist.txt`. You need to get blacklist list of the your country government without such markers as `http://`, `https://`, `www.` and etc. Only host name.

Since v1.8 you can use `-government-blacklist-from [URL]` for auto-fill to automatize its updates.

_Optional:_ For a better DPI bypass fill the `isp-stub.txt`. You should put the your ISP stub address. ISP stub is the page where you are redirected to when connecting to a blocked HTTP website.

_If you're in Russia, you can use [this](https://antizapret.prostovpn.org/domains-export.txt) auto-updated list as government blocklist._

### Configuring user lists
This is optional. You can block domains putting them into `user-blacklist.txt`, trackers and ads for example. If you need to block 2-level domain but need to using 3-level domain of the same website add it to `user-whitelist.txt`

You can also block Google Ads servers to get rid of advertising.

# Getting it working
## Configuring system-wide proxy
If you're using Windows, proxy server should've been setup automatically. If it wasn't, follow [this instruction](https://www.howtogeek.com/tips/how-to-set-your-proxy-settings-in-windows-8.1/). Proxy IP and port is visible in the PowerTunnel window, i.e.:

![PowerTunnel Network Settings](https://user-images.githubusercontent.com/51774833/80680203-fd891a80-8ac6-11ea-9e49-451bc9ea1770.png)

If you're using a Linux distribution/macOS, google instruction for it.

_Optional:_ If you're using Windows 10 it's highly recommended to add all Microsoft servers to the exception list.

## Starting PowerTunnel
Start PowerTunnel Proxy Server. You will be able to access the Internet until it's running. If you will decide to stop using PowerTunnel just stop the server and disable system-wide proxy.