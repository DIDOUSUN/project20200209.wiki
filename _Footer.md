# Qv2ray客户端快速使用教程 | 支持 Trojan-Go / Trojan / Vless / NaiveProxy / V2ray / SSR / SS 协议 | 可拓展插件式的 V2ray客户端
> [Qv2ray 官网](https://qv2ray.net/getting-started/) 
>
> [Qv2ray Github 项目](https://github.com/Qv2ray/Qv2ray)
>
> [如何添加机场订阅](https://qv2ray.net/getting-started/step3.html#%E9%80%9A%E8%BF%87%E8%AE%A2%E9%98%85%E5%9C%B0%E5%9D%80%E5%AF%BC%E5%85%A5)

## #Qv2ray 客户端下载
 #Qv2ray客户端 & v2ray核心:
> [Windows客户端 Qv2ray（64位）](https://vip.d0.baidupan.com/file/?UDYAPlprATAJAAU9UGVQPFJtV29fUQRwADVQJAE8VCxQflNyC2QHfVIyAXkDZFV6Ul8GagQ1AWcEbFQlV3hSflAoAGFaMwF7CWgFKVAiUDdSYVc+X2UEWQBuUDIBYFRmUGNTMQtiB2dSMAFjA2ZVclJuBnAEZgEyBDpUZFc9UmVQZABnWjMBcwkvBSNQOVBjUjhXYF8wBCkANlBkAXJUZVBhUysLNQdjUmUBZANuVTZSbQY1BD0BMgQ1VDFXP1I2UGMAblpiAWMJOwVkUDVQY1IxV2RfMwRjAD9QZAE7VGdQYVM9C3gHZFJ+AXEDIlUnUm0GcQQyAWcEPlRjVztSa1BgAG9aNwFiCXkFJ1BtUDxSbVc0Xz0ENwAxUGYBa1RiUGlTNgthB2tSPQF5A3lVclJuBm8ELAE+BDNUdFd+UiNQJwBqWjYBYwlvBWVQM1BoUjlXZl82BD4AIVAjATRUJVBtUzcLYwd9UjYBYwNmVXpSMQYyBHUBMQQxVGA=)
>
> [Windows v2ray 核心（64位)](https://vip.d0.baidupan.com/file/?CG4HOV5vBDUJAFZuVGEHa1plATkFLFZmUSQGYQEkAS1VIldpCToDMwA5UHEAJ1B8BGhVZFAhAXlQPlchViwBZghhBzxeZgQPCTZWZFQ9BzVaMwExBW5WYFFvBjkBagEmVTNXcwlpA2YAblA+AGNQYARrVWZQNgElUCdXIVY3ATIIOAdiXjMEfwluVjJULwc2WjEBKwVjVmZRNwY5AW4BZFU0VzAJNgNlAGdQYAAwUGkEbVU1UGkBMVBjV2ZWaAExCDoHM141BDQJO1ZjVGQHYFphAWYFdFYuUT8GcAF7AXVVJldlCSYDPgAyUDsAZVBhBGZVYFA3ATNQYFd3Vn4BaQhlBzVeZQRtCW5WNlQwBzBaNwE9BWlWZVFiBjQBcwEuVXNXZgk4AyAAa1A2AHJQJAQuVSdQMgEyUGFXYVY8ATcIMQdiXjIEYwluViZUdQdvWnABOQVpVmFReAYyAWkBMVV7VzkJZQN5AGRQNABm)
>
> [MacOS Qv2ray 客户端](https://vip.d0.baidupan.com/file/?BGJQbg8+AjMEDQA4VmMHa1BvUGhVWwN3UWRTJ1dqUysALVJzDmEFf1Y2Vy9UM1J9UmUPa19jBksKXgQvXXkBNgQwUCkPNgI7BDUAcFZkB29QZlAwVVUDaFEyU2hXOFNhADVSMQ5nBWVWNVcyVCZSNVJ7DzdfMQYxCjoEO102ATYEMFAzD3QCJgQiAGtWMAc2UDhQZVUlAzBRZFN6VztTYwAvUmcOMAVkVmRXMVRmUjBSOQ9oX2UGMAo/BDFdMwFhBGJQZQ83AmIENwBjVmMHP1A8UDRVaANjUWBTbVc6UzYAZFIrDjcFPFZnVydUdVIgUm0PeF9pBmAKMAQzXTEBOAQ0UD8PYgJhBHQAIlZrB2tQb1AzVTcDMFFgU2VXPVNlADlSNg5hBWFWOFcvVC5SdVJuD2ZfdwY5Cj0EJF10AXAEc1A6D2MCYARiAGBWNQc/UDtQYFU6AzNRcFMgV2JTIgA9UjYOZgV/VjJXNVQxUn1SMQ87Xy4GNgo/BDA=)
>
> [MacOS Qv2ray 核心](https://vip.d0.baidupan.com/file/?AmQGOAs6BzYDClBoCz4GagM8UmoAKQMzAXRUM1dyUHxSPwcxWWdTaAUgBn0HZVZjBnIEe1ZgVyUCIwNjAjdUOQJnBg4LPwc3A2hQNQtsBjIDbVJjAGYDNgE+VHRXbVAiUm8HYVk2Uz8FawZiB2FWZAZuBCdWeVclAjgDNwJuVGcCMgZ+C2cHYQN6UDYLbgYoAzhSbwBoAzIBMVRhVzJQN1JhB2hZNVMxBTYGMgcwVjMGaQQ0VjFXMwIzA2cCaVRiAjQGZQtmBzADYFAzC20GZgN3Ui0ANgNxASBUJ1d4UDRSIAc5WWBTOgViBmAHa1ZnBmQEMVY+V3MCcQNsAjNUMAJkBmwLZwdlA2VQMAtoBj4DalJlAGsDMwEoVHxXLVA3Uj4HJ1k5UzcFdQYlByNWIAZhBDBWP1dlAjMDMgJnVGcCMgZoC2QHdQMgUG8LLwY6A2pSYgBxAzMBMlRjVyVQaFJjB35ZNlM1BWE=)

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

