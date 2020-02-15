PowerTunnel Monitor is web-based realization of the PowerTunnel UI that need to control your traffic when you don't have physically access to the machine running PowerTunnel or PowerTunnel is running in console mode (on server, for example) so you do not have ability to use UI anyway.

## Getting started
PowerTunnel Monitor introduced in PowerTunnel v1.7. If you're using version under 1.7.2 just start the proxy and open http://powertunnelmonitor.info in your browser.

If you're using version 1.7.2 and greater you have to enable it manually launching the binary with argument `-with-web-ui [appendix]`. Anyone unwanted and connected to the your local network could access it, so, due to security reasons, the WebUI has been moved to http://powertunnelmonitor[appendix].info, where `appendix` - any sequence of letters and numbers.
For example, with the argument `-with-web-ui abc123` you can open WebUI at http://powertunnelmonitorabc123.info.

When somebody connects to the PowerTunnel Monitor, you get a notification in log.