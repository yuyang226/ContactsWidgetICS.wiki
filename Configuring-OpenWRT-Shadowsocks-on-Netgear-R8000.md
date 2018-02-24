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
Follow this page to add source : http://openwrt-dist.sourceforge.net/
## Installing Shadowsocks
1. Heading to the official Github page(https://github.com/shadowsocks/openwrt-shadowsocks) and find the latest stable version. In this case, I am using v3.1.3.
2. in the Router CLI mode, try to remote install the shadowsocks library. Remember to change the protocol from https to http and remove the extra ';'. For example, 
' _opkg install http://dl.bintray.com/aa65535/opkg/shadowsocks-libev/3.1.3/OpenWrt/bcm53xx/shadowsocks-libev_3.1.3-1_bcm53xx.ipk_ ' 
3. step 2 should automatically download any missing dependencies. In case it needs any Shadowsocks related like libmbedtls, then install it first.
## Installing Shadowsocks UI
1. Download and install luci-app-shadowsocks from https://github.com/shadowsocks/luci-app-shadowsocks. In this case, I am using v1.9.0
2. Opkg might fail to install from Github remotely. You can download to your computer and then scp to your router using command like 'scp luci-app-shadowsocks_1.9.0-1_all.ipk root@192.168.1.1:/tmp/'
3. Refresh your router admin page and you should now find Shadowsocks under Services tab.
## Configuring Shadowsocks
Follow your VPN provider's instruction to setup everything. You might have to setup UDP replay for the Transparent Proxy. Probably no need for Port Forwarding, but do check with your vendor's instruction first.

In case you found UDP replay complaining about missing iptables-mod-tproxy or ip, then please manually install from OpenWRT site. In this case, it is http://archive.openwrt.org/chaos_calmer/15.05.1/bcm53xx/generic/packages/base/iptables-mod-tproxy_1.4.21-1_bcm53xx.ipk and please install both
## Start Stop Shadowsocks
In case you want to control the Shadowsocks, you can go to System->Startup to find Shadowsocks. Please note disable it wont necessarily stop it. You do still need to click the Stop button.

## Install ChinaDNS and DNSForwarder
By now, you should already got Shadowsocks running which could be verified on the Services->Shadowsocks page. Please do check the System log and see if any errors.

However you might still experience DNS poisoning, and the typical symptom is you still can not surf google.com or youtube.com however you can access play.google.com which is not poisoned at the time of writing this blog.

In this case, please do the followings
1. Follow this instruction to install and configure https://github.com/aa65535/openwrt-chinadns/wiki/Use-DNS-Forwarder. You might find VI is preferred for this configuration.

## Fix Google Home/Chromecast issue
Even the above settings would allow most of your devices working properly, but you might find your Google Home and Chromecast devices still not working. This is because they are hardcoded to Google's own DNS service(8.8.8.8) which completely broken in China. 

### ss-tunnel to create local dns, (optional: use pdnsd to convert the dns traffic to tcp only)
https://cokebar.info/archives/962

### use dnsmasq-full + ipset to redirect the dns request
https://hong.im/2014/07/08/use-ipset-with-shadowsocks-on-openwrt/

### google home/chromecast default dns issue:
https://gist.github.com/willwhui/28e8896b6e4560f1cf0d32a5acf501f3