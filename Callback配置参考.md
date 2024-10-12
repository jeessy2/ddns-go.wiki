通过自定义回调可支持更多的第三方DNS服务商

## DynV6（IPv4）
- URL中输入`https://dynv6.com/api/update?zone=#{domain}&token=YOUR_TOKEN&ipv4=#{ip}`
- 在下方`IPv4` `Domains`中输入你的域名
## DynV6（IPv6）
- 右上角点击`添加`新建一个空白配置，不能与IPv4混合
- URL中输入`https://dynv6.com/api/update?zone=#{domain}&token=YOUR_TOKEN&ipv6=#{ip}`
- 在下方`IPv6` `Domains`中输入你的域名

## Dynu（IPv4）
- URL中输入`https://api.dynu.com/nic/update?myip=#{ip}&myipv6=no&username=YOUR_NAME&password=YOUR_TOKEN`
- 在下方`IPv4` `Domains`中输入你的域名
## Dynu（IPv6）
- 右上角点击`添加`新建一个空白配置，不能与IPv4混合
- URL中输入`https://api.dynu.com/nic/update?myip=no&myipv6=#{ip}&username=YOUR_NAME&password=YOUR_TOKEN`
- 在下方`IPv6` `Domains`中输入你的域名
