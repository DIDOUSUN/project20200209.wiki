# Qv2ray客户端快速使用教程 | 支持 Trojan-Go / Trojan / Vless / NaiveProxy / V2ray / SSR / SS 协议 | 可拓展插件式的 V2ray客户端
> [Qv2ray 官网](https://qv2ray.net/getting-started/) 
>
> [Qv2ray Github 项目](https://github.com/Qv2ray/Qv2ray/releases)
>
> [如何添加机场订阅](https://qv2ray.net/getting-started/step3.html#%E9%80%9A%E8%BF%87%E8%AE%A2%E9%98%85%E5%9C%B0%E5%9D%80%E5%AF%BC%E5%85%A5)


## #Qv2ray 客户端下载
 #Qv2ray客户端 & v2ray核心:
> [Windows客户端 Qv2ray（64位）](https://github-releases.githubusercontent.com/192025001/b4e7a880-d7fd-11ea-9f01-aad423ed2cab?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20210328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210328T061236Z&X-Amz-Expires=300&X-Amz-Signature=79ec395e5670d533122f2972c3add7273a9630ed7db7064e09fe2f27ca98fa1d&X-Amz-SignedHeaders=host&actor_id=48114308&key_id=0&repo_id=192025001&response-content-disposition=attachment%3B%20filename%3DQv2ray.v2.6.3.Windows-x64.7z&response-content-type=application%2Foctet-stream)
>
> [Windows v2ray 核心（64位)](https://github-releases.githubusercontent.com/181461073/4f280700-ed3e-11ea-870b-40a27830fa44?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20210328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210328T062615Z&X-Amz-Expires=300&X-Amz-Signature=17952a39d713a2cfd119e58edc2a790bd24711473581fe439301ce8e4fdf6315&X-Amz-SignedHeaders=host&actor_id=48114308&key_id=0&repo_id=181461073&response-content-disposition=attachment%3B%20filename%3Dv2ray-windows-64.zip&response-content-type=application%2Foctet-stream)
>
> [MacOS Qv2ray 客户端](https://github-releases.githubusercontent.com/192025001/3a1e8d80-d7fd-11ea-8fb2-d72ee619d718?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20210328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210328T061129Z&X-Amz-Expires=300&X-Amz-Signature=d4955093f07508f6585372b1bb577b762bca632cf1cdf688b9162da16b186e58&X-Amz-SignedHeaders=host&actor_id=48114308&key_id=0&repo_id=192025001&response-content-disposition=attachment%3B%20filename%3DQv2ray-v2.6.3.macOS-x64.dmg&response-content-type=application%2Foctet-stream)
>
> [MacOS_64 Qv2ray 核心](https://github-releases.githubusercontent.com/181461073/4afbe980-ed3e-11ea-8a25-f0b4dcf43bee?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20210328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20210328T062358Z&X-Amz-Expires=300&X-Amz-Signature=1547ba85e9f6646c19e4afc0b63ef783ac3859e47be103a3cfedae64c37b925d&X-Amz-SignedHeaders=host&actor_id=48114308&key_id=0&repo_id=181461073&response-content-disposition=attachment%3B%20filename%3Dv2ray-macos-64.zip&response-content-type=application%2Foctet-stream)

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









