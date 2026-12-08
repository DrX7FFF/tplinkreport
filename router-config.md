# Configuration routeur (http://192.168.1.1) — 2026-11-13 03:20
## network
### lan_ipv4
- **mask_type** : 255.255.255.0
- **ipaddr** : 192.168.1.1
- **pri_dns** : 
- **lan_type** : dynamic
- **macaddr** : 9C-53-22-90-71-78
- **snd_dns** : 
- **custom_value** : 

### lan_ipv6
- **dhcp_prefix** : 
- **assign_type** : slaac
- **ndp_prefix** : 
- **address** : FE80::9E53:22FF:FE90:7178/64
- **rdnss_prefix** : 
- **release_time** : 86400
- **slaac_prefix** : 

### lan_agg
- **lacpmode** : 2
- **hashmode** : 0
- **enable_agg** : 0
- **port_settings** : [{'name': 'lan1', 'enable': False}, {'name': 'lan2', 'enable': True}, {'name': 'lan3', 'enable': True}, {'name': 'lan4', 'enable': False}]

### lan_jumbo_frame
- désactivé

### mac_clone_advanced
- **mac_clone_support** : yes
- **mac_default** : 9C-53-22-90-71-79
- **mac_custom** : 
- **mac_clone_type** : default
- **mac_computer** : 58-47-CA-75-2E-7C

### wan_ipv4_dynamic
- **pri_dns** : 76.76.2.2
- **mtu** : 1500
- **manual_snddns** : 76.76.10.2
- **dns_mode** : static
- **hostname** : ArcherAX53
- **manual_pridns** : 76.76.2.2
- **snd_dns** : 76.76.10.2
- **link_status** : plugged
- **nonaddress_support** : 1
- **mac_clone_type** : default
- **conntype** : dhcp
- **netmask** : 255.255.240.0
- **conn_status** : connected
- **ipaddr** : 176.136.10.173
- **dyn_pridns** : 0.0.0.0
- **gateway** : 176.136.0.1
- **dyn_snddns** : 0.0.0.0
- **unicast** : off
- **pppshare** : 3

## dhcps
### setting
- **enable** : on
- **leasetime** : 1440
- **pri_dns** : 76.76.2.2
- **snd_dns** : 76.76.10.2
- **gateway** : 192.168.1.1
- **ipaddr_start** : 192.168.1.110
- **domain** : 
- **ipaddr_end** : 192.168.1.199

## wireless
### wireless_2g
- **disabled** : off
- **vlanid** : 
- **wpa_cipher** : auto
- **psk_cipher** : aes
- **enable_portal_multissid** : off
- **disabled_all** : off
- **server** : 
- **current_channel** : 11
- **disabled_by** : 0
- **wep_type2** : 64
- **hidden** : off
- **wep_mode** : auto
- **psk_version** : rsn
- **macaddr** : 9C-53-22-90-71-77
- **encryption** : psk
- **enable** : on
- **wpa_version** : auto
- **hwmode** : bgn
- **port** : 1812
- **extinfo** : {'support_band': 'both', 'wds_guest_compatible': 'no', 'support_guest_dynpasswd': 'no'}
- **htmode** : 20
- **wep_type4** : 64
- **wps_state** : configured
- **wep_select** : 1
- **wep_type3** : 64
- **ssid** : Mackenzie
- **wds_status** : disable
- **wep_type1** : 64
- **wep_format1** : hex
- **wep_format2** : hex
- **wep_format3** : hex
- **txpower** : high
- **channel** : 11
- **airtime_fairness** : off
- **wep_format4** : hex
- **mu_mimo** : off

### wireless_5g
- **disabled** : off
- **vlanid** : 
- **wpa_cipher** : auto
- **psk_cipher** : aes
- **enable_portal_multissid** : off
- **disabled_all** : off
- **server** : 
- **current_channel** : 36
- **disabled_by** : 0
- **wep_type2** : 64
- **hidden** : off
- **wep_mode** : auto
- **psk_version** : rsn
- **macaddr** : 9C-53-22-90-71-76
- **encryption** : psk
- **enable** : on
- **wpa_version** : auto
- **hwmode** : anacax_5
- **port** : 1812
- **extinfo** : {'support_band': 'both', 'wds_guest_compatible': 'no', 'support_guest_dynpasswd': 'no'}
- **htmode** : 80
- **wep_type4** : 64
- **wps_state** : configured
- **wep_select** : 1
- **wep_type3** : 64
- **ssid** : Mackenzie-5GHz
- **wds_status** : disable
- **wep_type1** : 64
- **wep_format1** : hex
- **wep_format2** : hex
- **wep_format3** : hex
- **txpower** : high
- **channel** : auto
- **airtime_fairness** : off
- **wep_format4** : hex
- **mu_mimo** : off

### guest_2g
- désactivé

### guest_5g
- désactivé

### guest_2g5g
- **authentication_timeout** : 
- **redirect_url** : 
- **encryption** : none
- **redirect** : off
- **psk_version** : rsn
- **passwd_cycle** : 
- **authentication_type** : 
- **psk_cipher** : aes

### wireless_addition_setting
- **disabled** : off
- **frag** : 2346
- **wmm** : on
- **wep_format2** : hex
- **beacon_int** : 100
- **wep_type2** : 64
- **wep_format4** : hex
- **mscs_enable** : on
- **encryption** : psk
- **enable** : off
- **bssid** : 
- **isolate** : off
- **rts** : 2346
- **zerowait_dfs** : off
- **shortgi** : on
- **wep_mode** : auto
- **wep_format3** : hex
- **wep_type1** : 64
- **wpa_group_rekey** : 0
- **wep_type3** : 64
- **ssid** : 895292acce55edb97159c9a0006ea6
- **extinfo** : {'support_band': 'both', 'wds_guest_compatible': 'no', 'support_guest_dynpasswd': 'no'}
- **wep_format1** : hex
- **wep_select** : 1
- **usb_interference_reduction** : off
- **dtim_period** : 1
- **channel** : auto
- **airtime_fairness** : off
- **wds_mode** : 0
- **wep_type4** : 64

### smart_connect
- **smart_enable** : off

### ofdma
- désactivé

### twt
- désactivé

### region
- **region_select_permission** : 
- **region_list** : {}
- **country** : DE
- **capability** : {'hwmode_5g': ['anac_5', 'anacax_5'], 'channelList_80': ['132', '136', '140', '144', '149', '153', '157', '161', '165'], 'htmode_2g': ['20', '40'], 'channel_6g': {}, 'channel_2g': ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12', '13'], 'channelList_160': ['132', '136', '140', '144', '149', '153', '157', '161', '165'], 'htmode_5g': ['20', '40', '80', '160'], 'hwmode_2g': ['bgn', 'bgnax'], 'channelList_40': ['140', '144', '149', '153', '157', '161', '165'], 'channel_5g': ['36', '40', '44', '48', '52', '56', '60', '64', '100', '104', '108', '112', '116', '120', '124', '128', '132', '136', '140'], 'channelList_20': ['144', '149', '153', '157', '161', '165']}
- **support_please_select** : yes
- **support_smart_connect** : yes
- **support_wireless_schedule** : yes

### smart_antenna
- **mode** : auto

## wireless_schedule_v2
### settings
- désactivé

## portal
### portal
- **authentication_timeout** : 
- **redirect_url** : 
- **band_5g** : 
- **redirect** : off
- **band_2g** : 
- **psk_cipher** : aes
- **psk_version** : rsn
- **authentication_type** : 
- **enable_portal** : off

## eco_mode
### settings
- **power_mode** : strong
- **time_end** : 07:00
- **time_start** : 23:00

## nat
### setting
- **boost_support** : yes
- **boost_traffic_compatible** : yes
- **enable** : on
- **boost_enable** : on
- **boost_qos_compatible** : no
- **reboot_time** : 128

### alg
- **h323** : on
- **ipsec** : on
- **pptp** : on
- **sip** : on
- **l2tp** : on
- **tftp** : on
- **rtsp** : on
- **ftp** : on

### dmz
- désactivé

### vs
| internal_port | name | enable | external_port | ipaddr | protocol |
|---|---|---|---|---|---|
| 47584 | AOE2 | off | 47584 | 192.168.1.99 | ALL |

## upnp
### enable
- **enable** : on

## ddns
### provider
- **provider** : noip

### noip
- **update_time** : never
- **wan_bind** : disable
- **status** : 1
- **logined** : 0
- **domain** : unwelc0me.ddns.net

### dyndns
- **update_time** : 1h
- **status** : 1
- **logined** : 0
- **domain** : 

## access_control
### enable
- **enable** : on
- **host_mac** : 58-47-CA-75-2E-7C

### mode
- **access_mode** : black

## imb
### setting
- **enable** : on

## security_settings
### new_enable
- **enable** : on
- **lan_ping** : on
- **wan_ping** : off

## iot_security
### enable
- désactivé

## iptv
### setting
- **cfg_changed** : False
- **iptv_vid** : 0
- **mcwifi_enable** : on
- **igmp_snooping_enable** : on
- **ipphone_tag** : on
- **ipphone_vid** : 0
- **mciptv_vprio** : 0
- **internet_item** : on
- **support_mode_list** : ['ExStream', 'Unifi', 'Maxis', 'Maxis2', 'Celcom', 'TELEKOM1', 'TELEKOM2', 'AIS', 'CENTURYLINK', 'Vietnam', 'MEO', 'VDF', 'nbn', 'ufb', 'Bridge', 'Custom', 'Celcom2', 'Celcom3', 'Celcom4', 'Celcom5', 'TM', 'TIME', 'DIGI', 'CTS', 'ALLO', 'SACOFA']
- **internet_vid** : 100
- **iptv_enable** : off
- **enable** : on
- **ipphone_item** : on
- **iptv_allow_lan_no_internet** : False
- **qos_iptv_compatible** : no
- **mciptv_enable** : off
- **mode** : Custom
- **port_settings** : [{'name': 'lan1', 'type': 'Internet'}, {'name': 'lan2', 'type': 'Internet'}, {'name': 'lan3', 'type': 'Internet'}, {'name': 'lan4', 'type': 'Internet'}]
- **ipphone_vprio** : 0
- **ipphone_enable** : off
- **internet_tag** : on
- **mciptv_item** : on
- **iptv_item** : on
- **igmp_version** : 2
- **igmp_enable** : on
- **mciptv_vid** : 0
- **iptv_allow_lan_configure** : False
- **iptv_vprio** : 0
- **configure** : on
- **seltype** : ['Internet', '', '']
- **iptv_tag** : on
- **wait_time** : 40
- **internet_vprio** : 0

### udp_proxy_setting
- **udp_proxy** : 4022
- **udp_proxy_enable** : off

## vpn
### enable
- désactivé

## openvpn
### config
- désactivé

## pptpd
### config
- désactivé

## wireguard
### config
- désactivé

## yandex_dns
### enable
- désactivé

## easymesh
### easymesh_enable
- désactivé

## administration
### remote
- désactivé

### https
- **https_enable** : off

### mode
- **mode** : all

### recovery
- **enable_rec** : off
- **hide_password_recovery** : no
- **enable_auth** : off

## time
### settings
- **hour24_support** : yes
- **type** : auto
- **hour24_enable** : on
- **ntp_svr2** : time-nw.nist.gov
- **date** : 11/13/2026
- **ntp_svr1** : time.nist.gov
- **timezone** : 54
- **time** : 03:20:47
- **time_format** : UN_FORMAT
- **quicksetup** : yes
- **day** : Fri

### dst
- **end_month** : Oct
- **start_hour** : 1am
- **end_week** : 4th
- **date** : 11/13/2026
- **start_month** : Mar
- **end_hour** : 1am
- **time** : 03:20:47
- **start_day** : Sun
- **dst_status** : down
- **dst_enable** : on
- **start_week** : 5th
- **end_day** : Sun

### hour24
- **hour24_support** : yes
- **time** : 03:20:47
- **hour24_enable** : on
- **date** : 11/13/2026

## ledgeneral
### setting
- **enable** : on
- **time_set** : yes
- **ledst_support** : yes

## ledpm
### setting
- désactivé

## system
### sysmode
- **support** : yes
- **mode** : router

## ffs
### config
- **ssid** : simple_setup
- **enable** : on
