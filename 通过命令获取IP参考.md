Windows使用 powershell 脚本、其它使用 bash 脚本

## 在Linux系统中获取网卡eth1的IPv6地址

`ip -6 addr show eth1`

## 在Linux系统中获取网卡eth1的IPv4地址

`ip -4 addr show eth1`

## 获取其它设备IPv6地址（Linux）

需要支持EUI-64（IPv6后半部分包含ff:fe）

`ip -6 route | awk '{print $1}' | awk '/2409:?/' | awk -F::/ '{print $1 "any suffix of other mac"}'`

## 在Windows中获取IPv6地址

`ipconfig | findstr IPv6`