## 前言

  订阅链接对于使用机场访问外网的用户并不陌生，订阅链接往往包含了很多的服务器节点信息，少则数十个，多则上百个，节点速度和延迟质量往往参差不齐，为了系统全面地了解节点质量，测速是最直观的手段，`stair speedtest` 就是这样一个工具。

## 操作步骤

1.前往Github下载最新版本[Github]([Releases · tindy2013/stairspeedtest-reborn (github.com)](https://github.com/tindy2013/stairspeedtest-reborn/releases))下载；
[![img](https://fondofeng.com/usr/uploads/2020/09/2908931305.png)](https://fondofeng.com/usr/uploads/2020/09/2908931305.png)




2.解压压缩包并双击 `webgui` ，打开浏览器图形化界面；
[![img](https://fondofeng.com/usr/uploads/2020/09/1077254824.png)](https://fondofeng.com/usr/uploads/2020/09/1077254824.png)
3.在浏览器界面下自定义测速设置，点击提交；
[![img](https://fondofeng.com/usr/uploads/2020/09/2766952272.png)](https://fondofeng.com/usr/uploads/2020/09/2766952272.png)
关于各项设置的一些说明



|    设置项     |                             说明                             |
| :-----------: | :----------------------------------------------------------: |
| 基础/进阶模式 |  基础模式不可自定义测试项、Ping方式、排序方式和导出速度峰值  |
|   订阅链接    | 支持SS SSR SSD V2Ray Clash ShaowRocket 等主流订阅链接，协议支持SS SSR v2Ray Trojan |
|  自定义组名   |                      自定义测速图前组名                      |
|    测试项     | 全部测试TCP和Google Ping，speed only:仅测试Google Ping，Ping only：仅TCP Ping |
|   Ping方式    |                         选择Ping站点                         |
| 导出峰值速度  |             选择是否在测速图尾部输出节点峰值速度             |

4.等待全部节点测速完成，即可在浏览器界面或者 `results` 内查看测速信息。
[![img](https://fondofeng.com/usr/uploads/2020/09/4213922093.png)](https://fondofeng.com/usr/uploads/2020/09/4213922093.png)





## 偏好设置

你可以打开文件夹内的 `Pref.ini` 更改更多测速设置

```bash
;Multi-thread speedtest thread count
thread_count=4
```

4为多线程下载线程数目(上限可能是32？)，可更改为更大获取极限速度。

```bash
[webserver]
listen_address=127.0.0.1
listen_port=10870
```

可以将默认端口`10870`更改为其他未占用的端口。一般代理软件默认端口为`7890`，所以测速时并不需要关闭代理软件。

```bash
;Speed color set used in rendering picture
;recognized value: original, rainbow, custom
export_color_style=original
```

更改测速图默认使用的颜色风格

```bash
[rules]
;Test files format: URL|TagName
test_file_urls=https://download.microsoft.com/download/2/0/E/20E90413-712F-438C-988E-FDAA79A8AC3D/dotnetfx35.exe|Default
test_file_urls=https://dl.google.com/android/studio/maven-google-com/stable/offline-gmaven-stable.zip|Google
test_file_urls=http://cachefly.cachefly.net/200mb.test|Cachefly
test_file_urls=http://updates-http.cdn-apple.com/2019FallFCS/fullrestores/061-22552/374D62DE-E18B-11E9-A68D-B46496A9EC6E/iPhone12,1_13.1.2_17A860_Restore.ipsw|Apple
;Rule format: matchType|matchItem1|matchItem2|...|matchTag
rules=match_isp|Microsoft Corporation|Google
rules=match_isp|Google LLC|Default
```

更改默认测速文件下载地址，默认为微软的下载地址，可更改`Default`至其他`url`下更改默认地址。机场禁止测速的原理也就是屏蔽了这个下载域名，理论可以通过修改下载地址突破限制。

## 补充说明

  测速只是反应测速时段，当地，当时，某个节点的速度和延迟质量，而且还受限于网络宽带和运营商Qos，并不具有普适性，不能代表其他地区/运营商的网络质量。同时，机场的宽带资源并非个人独享，通常都是机场用户共享，所以不同时段的使用人数不同，宽带占用不同，体验也不尽相同。所以也就有高峰时期，高峰期一般出现在晚上，用户对于影音等大流量应用需求增大，如果线路宽带小就会导致用户体验不佳，此时测速也更能体现机场节点质量。
  测速时通常会持续跑满本地宽带数十分钟，如果本地宽带较大如500甚至1000Mbps，同样会占用线路不小的宽带资源，影响其他用户体验，所以测速之前请仔细阅读Tos或询问机场主，避免因测速带来账号异常。即便得到允许，也尽量避免频繁测速，无谓的占用宽带。

