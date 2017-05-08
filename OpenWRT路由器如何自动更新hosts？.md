    01 06 * * * wget -q https://raw.githubusercontent.com/racaljk/hosts/master/hosts -O /etc/hosts --no-check-certificate ; /etc/init.d/dnsmasq restart

对于 OpenWRT 用户来说直接复制到计划任务页就可以，每天早上 6:01 可以自动更新一次 hosts ，不用下载脚本。

> From #46; thanks [**@forver8023**](https://github.com/forver8023).