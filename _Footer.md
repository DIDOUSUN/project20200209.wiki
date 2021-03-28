# Qv2ray客户端快速使用教程 | 支持 Trojan-Go / Trojan / Vless / NaiveProxy / V2ray / SSR / SS 协议 | 可拓展插件式的 V2ray客户端
> [Qv2ray 官网](https://qv2ray.net/getting-started/) 
>
> [Qv2ray Github 项目](https://github.com/Qv2ray/Qv2ray/releases)
>
> [如何添加机场订阅](https://qv2ray.net/getting-started/step3.html#%E9%80%9A%E8%BF%87%E8%AE%A2%E9%98%85%E5%9C%B0%E5%9D%80%E5%AF%BC%E5%85%A5)


## #Qv2ray 客户端下载
 #Qv2ray客户端 & v2ray核心:
> [Windows客户端 Qv2ray（64位）](https://doc-0o-60-docs.googleusercontent.com/docs/securesc/l6eb70f3h8knrgh023ma3a06pru3ccha/hco0iotvur32f08qhhd57n5ogfprvdoa/1616914425000/09321647466288962575/09321647466288962575/17jFHHNi4KPtd7ImLr8E-bA1hDW4VHdou?e=download&authuser=0)
>
> [Windows v2ray 核心（64位)](https://doc-00-60-docs.googleusercontent.com/docs/securesc/l6eb70f3h8knrgh023ma3a06pru3ccha/hl1d23oa2djnouttmsvvkpo41evcepp4/1616914500000/09321647466288962575/09321647466288962575/1yyoIonxWdoBAMjufsRsOFjzDholREKB-?e=download&authuser=0)
>
> [MacOS Qv2ray 客户端](https://doc-0c-60-docs.googleusercontent.com/docs/securesc/l6eb70f3h8knrgh023ma3a06pru3ccha/qqtqjab606f1nrbeeg07jtnr7lc5aip1/1616914350000/09321647466288962575/09321647466288962575/1cpve8rlvM9DO8DiPkHKu5fs6kIrWPODd?e=download&authuser=0&nonce=o84egm58e27qe&user=09321647466288962575&hash=g43aj7qkla2lf4g8mdh0g3rlq3594ufg)
>
> [MacOS_64 Qv2ray 核心](https://doc-0c-60-docs.googleusercontent.com/docs/securesc/l6eb70f3h8knrgh023ma3a06pru3ccha/6mtfbvhg944bp5u4rranic4lbd66fdq1/1616914350000/09321647466288962575/09321647466288962575/11R_xplypomazRoRHB2N4eyXlzOUHLNyR?e=download&authuser=0)

## #插件下载:
> [QvSSPlugin](https://github.com/Qv2ray/QvPlugin-SS/releases) – 让你能在 Qv2ray 中启用 Shadowsocks SIP003 完整支持
> 
> [QvSSRPlugin ](https://github.com/Qv2ray/QvPlugin-SSR/releases) – 让你能在 Qv2ray 中使用 ShadowsocksR
> 
> [QvTrojanPlugin](https://github.com/Qv2ray/QvPlugin-Trojan/releases) – 让你能在 Qv2ray 中使用 Trojan
> 
> [QvNaiveProxyPlugin](https://github.com/Qv2ray/QvPlugin-NaiveProxy/releases) – 让你能在 Qv2ray 中使用 NaiveProxy
> 
> [QvCommandPlugin](https://github.com/Qv2ray/QvPlugin-Command/releases) – 当特殊事件发生时，运行任意指定的命令
> 
> [QvTrojan-GoPlugin](https://github.com/Qv2ray/QvPlugin-Trojan-Go/releases) – 让你能在 Qv2ray 中使用 Trojan-Go

![](https://i.imgur.com/nHXPXXv.png)
### 所有插件下载同上（看清楚后缀windows/macos）

## # TROJANGO 插件核心下载:
> [Windows](https://vip.d0.baidupan.com/file/?UDZbZQo7Dz5SWwQ8VmMBbQQ7BT1WfQV1UTkGaldqVzgGK1NjCTsHflV0BzgFPwFkV2JSIFB8U3wFY1E6UWkGMVBkWyIKLQ8yUnQEdFZkAWkEMgVlVlYFblEyBj1XOFdlBjNTMQlkB2NVNwdkBXcBZld+UmpQOVNmBTFRZ1E9BjBQYFsqCicPK1I5BGBWMgEyBG4FL1Y4BTVReQYwVzpXeQYyUz0JYAdgVWYHNwViAWVXa1JkUDxTNAU2UWZRaAYxUGRbPgo0D2xSMgRqVjcBYgRmBTlWOQVmUTUGY1doV2QGKFN+CT0HI1UlByQFIgFlV39SPlBrU2wFM1FnUTUGN1BoWzwKYA99UnAEO1ZvAWUEOAU9VjgFMVFmBjZXPFdvBj9TNAlnB2pVLQd/BXcBZldhUiBQMlNhBSRRIlF9BnBQbVs9CmEPa1IyBGVWOwE4BG4FMFYxBSFRIwZpV3tXawY1UzEJegdhVTEHYQV/ATFXNFJuUCFTaAU1)
> 
> [MacOS ](https://vip.d0.baidupan.com/file/?BmBaZA08BDUFDFZuBjNVOQc4UGgEL1QkAmpUOAA9UT4CL1VlCzlVLAEzATYKLAJ0VWYHbFUnVjUBa1Y0VT9VYAYoWncNOQQgBXVWZgY7VTgHOFAKBDJUMgI4VGEAb1FlAjdVMgtmVTABbwFxCjgCcFUyBzRVM1ZlATJWY1U8VWYGIFp9DSAEbQVhVjAGYFVkB3JQZARpVHkCNVRjAHNRaAJhVTULYFU5ATYBbwppAjFVNwdnVWtWZwFkVmVVOFUxBjdaaQ1oBGMFZFY3BmpVYQc/UDcEOVRhAjxUZQBoUX4CeFVrCyZVJwEiASQKOwJxVWYHZlU3VmUBNlZoVTlVbAY2WjoNdgQkBTpWbQY3VTIHYFBkBG1UZgIzVGUAZVFpAjJVNQtjVS8BeQFxCjgCb1V4Bz9VOlZyAXNWIFV+VWkGN1o7DWAEZgVkVjkGZVVtB2VQbQR9VCMCbFQiAGFRYwI3VSwLZFUzAWcBeQpvAjpVNgcsVTNWYw==)
> 
> [Github 地址](https://github.com/p4gefau1t/trojan-go/releases)

## # 关于 Windows 端, 核心文件路径安装设置
>  打开客户端（客户端为免安装程序）

![](https://i.imgur.com/PlEVrKQ.png)

![](https://i.imgur.com/oajRdPf.png)

![](https://i.imgur.com/R1KyShi.png)

![](https://i.imgur.com/vz8T0tC.png)

>  各类型节点插件安装

![](https://i.imgur.com/7mG3x38.png)

> 添加节点及使用

![](https://i.imgur.com/iNusqPN.png)

## MacOS系统同以上安装设置方法一样（由于苹果系统安装问题请到电脑设置‘安全与隐私’选项中信任）









