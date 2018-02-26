# Introduction
This instruction will walk you through how to setup Shadowsocks on a OpenWRT running on Netgear R8000.
# Preparation
* Netgear R8000
* A pre-configured Shadowsocks server. In this case, I am using an awesome commercial VPN provider.
* Working Internet connection
# Details
## Installing OpenWRT on Netgear R8000
1. Grab the latest firmware from https://wiki.openwrt.org/toh/netgear/r8000. In this case, I am using v15.05.1 stable version
2. Install the firmware via the router admin page. 
3. Reboot and login. Make any appropriate configuration like changing initial password, IP address etc.
## Preparation
1. Login to router via SSH as the root user. On Windows you can use Putty.
2. Run 'opkg update' to ensure downloading the latest packages manifest.
3. For now, it is probably using the regular HTTP protocol which is fine.
## Config Software Source
Follow this page to add source : http://openwrt-dist.sourceforge.net/ which will make the rest much easier. It is an alternative version to the original but should work: https://github.com/aa65535/

Please note you should change directory to the '/tmp' folder instead of the default root, otherwise it might fail to add certificate.
## Installing Shadowsocks
1. opkg install shadowsocks-libev and all the dependncies 
2. if you didn't properly configure the source, then please download and install manually.
## Installing Shadowsocks UI
1. Download and install luci-app-shadowsocks from https://github.com/shadowsocks/luci-app-shadowsocks. In this case, I am using v1.9.0
3. Refresh your router admin page and you should now find Shadowsocks under Services tab.
## Configuring Shadowsocks
Follow your VPN provider's instruction to setup everything. You might have to setup UDP replay for the Transparent Proxy. Probably no need for Port Forwarding, but do check with your vendor's instruction first.

In case you found UDP replay complaining about missing iptables-mod-tproxy or ip, then please install them and refresh the page
## Start Stop Shadowsocks
In case you want to control the Shadowsocks, you can go to System->Startup to find Shadowsocks. Please note disable it wont necessarily stop it. You do still need to click the Stop button.

## Install ChinaDNS and DNSForwarder
By now, you should already got Shadowsocks running which could be verified on the Services->Shadowsocks page. Please do check the System log and see if any errors.

However you might still experience DNS poisoning, and the typical symptom is you still can not surf google.com or youtube.com however you can access play.google.com which is not poisoned at the time of writing this blog.

In this case, please do the followings
1. Follow this instruction to install and configure https://github.com/aa65535/openwrt-chinadns/wiki/Use-DNS-Forwarder. You might find VI is preferred for this configuration.

The UI could be found at https://github.com/aa65535/openwrt-dist-luci

## Fix Google Home/Chromecast issue
Even the above settings would allow most of your devices working properly, but you might find your Google Home and Chromecast devices still not working. This is because they are hardcoded to Google's own DNS service(8.8.8.8) which completely broken in China. 

### ss-tunnel to create local dns, (optional: use pdnsd to convert the dns traffic to tcp only)
https://cokebar.info/archives/962

### use dnsmasq-full + ipset to redirect the dns request
https://hong.im/2014/07/08/use-ipset-with-shadowsocks-on-openwrt/

### google home/chromecast default dns issue:
https://gist.github.com/willwhui/28e8896b6e4560f1cf0d32a5acf501f3