apt-get -y install apt-transport-https

wget -O - https://packages.icinga.com/icinga.key | apt-key add -

__echo 'deb https://packages.icinga.com/ubuntu icinga-xenial main' >/etc/apt/sources.list.d/icinga.list

apt-get update

apt-get install icinga2

`admin@devmachine:~$ sudo apt-get install icinga2
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
  icinga2-bin icinga2-common icinga2-doc libboost-program-options1.58.0 libboost-regex1.58.0 libicinga2 libyajl2
  monitoring-plugins-basic monitoring-plugins-common
Suggested packages:
  icinga2-studio vim-icinga2 icinga | icinga | nagios3
The following NEW packages will be installed:
  icinga2 icinga2-bin icinga2-common icinga2-doc libboost-program-options1.58.0 libboost-regex1.58.0 libicinga2 libyajl2
  monitoring-plugins-basic monitoring-plugins-common
0 upgraded, 10 newly installed, 0 to remove and 137 not upgraded.
Need to get 3,453 kB of archives.
After this operation, 20.5 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/main amd64 libyajl2 amd64 2.1.0-2 [19.6 kB]
Get:2 http://nova.clouds.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libboost-program-options1.58.0 amd64 1.58.0+dfsg-5ubuntu3.1 [138 kB]
Get:3 http://nova.clouds.archive.ubuntu.com/ubuntu xenial-updates/main amd64 libboost-regex1.58.0 amd64 1.58.0+dfsg-5ubuntu3.1 [261 kB]
Get:4 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/universe amd64 icinga2-common all 2.4.1-2ubuntu1 [42.2 kB]
Get:5 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/universe amd64 libicinga2 amd64 2.4.1-2ubuntu1 [2,433 kB]
Get:6 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/universe amd64 icinga2-bin amd64 2.4.1-2ubuntu1 [48.3 kB]
Get:7 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/universe amd64 icinga2 amd64 2.4.1-2ubuntu1 [6,392 B]
Get:8 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/universe amd64 icinga2-doc all 2.4.1-2ubuntu1 [217 kB]
Get:9 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/main amd64 monitoring-plugins-common amd64 2.1.2-2ubuntu2 [49.1 kB]
Get:10 http://nova.clouds.archive.ubuntu.com/ubuntu xenial/main amd64 monitoring-plugins-basic amd64 2.1.2-2ubuntu2 [238 kB]
Fetched 3,453 kB in 19s (181 kB/s)
Selecting previously unselected package libyajl2:amd64.
(Reading database ... 115405 files and directories currently installed.)
Preparing to unpack .../libyajl2_2.1.0-2_amd64.deb ...
Unpacking libyajl2:amd64 (2.1.0-2) ...
Selecting previously unselected package libboost-program-options1.58.0:amd64.
Preparing to unpack .../libboost-program-options1.58.0_1.58.0+dfsg-5ubuntu3.1_amd64.deb ...
Unpacking libboost-program-options1.58.0:amd64 (1.58.0+dfsg-5ubuntu3.1) ...
Selecting previously unselected package libboost-regex1.58.0:amd64.
Preparing to unpack .../libboost-regex1.58.0_1.58.0+dfsg-5ubuntu3.1_amd64.deb ...
Unpacking libboost-regex1.58.0:amd64 (1.58.0+dfsg-5ubuntu3.1) ...
Selecting previously unselected package icinga2-common.
Preparing to unpack .../icinga2-common_2.4.1-2ubuntu1_all.deb ...
Unpacking icinga2-common (2.4.1-2ubuntu1) ...
Selecting previously unselected package libicinga2.
Preparing to unpack .../libicinga2_2.4.1-2ubuntu1_amd64.deb ...
Unpacking libicinga2 (2.4.1-2ubuntu1) ...
Selecting previously unselected package icinga2-bin.
Preparing to unpack .../icinga2-bin_2.4.1-2ubuntu1_amd64.deb ...
Unpacking icinga2-bin (2.4.1-2ubuntu1) ...
Selecting previously unselected package icinga2.
Preparing to unpack .../icinga2_2.4.1-2ubuntu1_amd64.deb ...
Unpacking icinga2 (2.4.1-2ubuntu1) ...
Selecting previously unselected package icinga2-doc.
Preparing to unpack .../icinga2-doc_2.4.1-2ubuntu1_all.deb ...
Unpacking icinga2-doc (2.4.1-2ubuntu1) ...
Selecting previously unselected package monitoring-plugins-common.
Preparing to unpack .../monitoring-plugins-common_2.1.2-2ubuntu2_amd64.deb ...
Unpacking monitoring-plugins-common (2.1.2-2ubuntu2) ...
Selecting previously unselected package monitoring-plugins-basic.
Preparing to unpack .../monitoring-plugins-basic_2.1.2-2ubuntu2_amd64.deb ...
Unpacking monitoring-plugins-basic (2.1.2-2ubuntu2) ...
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for systemd (229-4ubuntu21.4) ...
Processing triggers for ureadahead (0.100.0-19) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up libyajl2:amd64 (2.1.0-2) ...
Setting up libboost-program-options1.58.0:amd64 (1.58.0+dfsg-5ubuntu3.1) ...
Setting up libboost-regex1.58.0:amd64 (1.58.0+dfsg-5ubuntu3.1) ...
Setting up icinga2-common (2.4.1-2ubuntu1) ...
Adding system-user for nagios
Setting up libicinga2 (2.4.1-2ubuntu1) ...
Setting up icinga2-bin (2.4.1-2ubuntu1) ...
enabling default icinga2 features
Enabling feature checker. Make sure to restart Icinga 2 for these changes to take effect.
Enabling feature notification. Make sure to restart Icinga 2 for these changes to take effect.
Enabling feature mainlog. Make sure to restart Icinga 2 for these changes to take effect.
Setting up icinga2 (2.4.1-2ubuntu1) ...
Setting up icinga2-doc (2.4.1-2ubuntu1) ...
Setting up monitoring-plugins-common (2.1.2-2ubuntu2) ...
Setting up monitoring-plugins-basic (2.1.2-2ubuntu2) ...

Creating config file /etc/nagios-plugins/config/apt.cfg with new version

Creating config file /etc/nagios-plugins/config/dhcp.cfg with new version

Creating config file /etc/nagios-plugins/config/disk.cfg with new version

Creating config file /etc/nagios-plugins/config/dummy.cfg with new version

Creating config file /etc/nagios-plugins/config/ftp.cfg with new version

Creating config file /etc/nagios-plugins/config/http.cfg with new version

Creating config file /etc/nagios-plugins/config/load.cfg with new version

Creating config file /etc/nagios-plugins/config/mail.cfg with new version

Creating config file /etc/nagios-plugins/config/news.cfg with new version

Creating config file /etc/nagios-plugins/config/ntp.cfg with new version

Creating config file /etc/nagios-plugins/config/ping.cfg with new version

Creating config file /etc/nagios-plugins/config/procs.cfg with new version

Creating config file /etc/nagios-plugins/config/real.cfg with new version

Creating config file /etc/nagios-plugins/config/ssh.cfg with new version

Creating config file /etc/nagios-plugins/config/tcp_udp.cfg with new version

Creating config file /etc/nagios-plugins/config/telnet.cfg with new version

Creating config file /etc/nagios-plugins/config/users.cfg with new version
Setcap for check_icmp and check_dhcp worked!
Processing triggers for libc-bin (2.23-0ubuntu10) ...
Processing triggers for systemd (229-4ubuntu21.4) ...
Processing triggers for ureadahead (0.100.0-19) ...
`

admin@devmachine:~$ sudo icinga2 feature list
[sudo] password for admin:
Disabled features: api command compatlog debuglog gelf graphite icingastatus livestatus opentsdb perfdata statusdata syslog
Enabled features: checker mainlog notification
