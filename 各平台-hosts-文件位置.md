== 文件位置及默认内容 ==
hosts文件在不同操作系统中的位置如下表所示：
{| class="wikitable"
|-
! 操作系统
! 版本
! 路径
|-
| Unix、类Unix系统（例如Linux等）
|
| <code>/etc/hosts</code>
|-
|rowspan="3" |Microsoft Windows
| 3.1
| <code>%WinDir%\HOSTS</code>
|-
| 95、98、ME
| <code>%WinDir%\hosts</code>
|-
| NT、2000、XP、2003、Vista、2008、<br/>7、2012、8、8.1、10
| <code>%SystemRoot%\System32\drivers\etc\hosts</code>
|-
| Windows Mobile、Windows Phone
|
| 注册表项<code>HKEY_LOCAL_MACHINE\Comm\Tcpip\Hosts</code>
|-
|rowspan="3" | Apple Macintosh
| 9或更早版本
| <code>Preferences</code>或<code>System</code>目录中
|-
| Mac OS X 10.0–10.1.5
| 通过<code>NetInfo</code>或<code>niload</code>设置
|-
| Mac OS X 10.2和更新版本
| <code>/etc/hosts</code>（指向<code>/private/etc/hosts</code>的符号链接）
|-
| Novell NetWare
|
| <code>SYS:etc\hosts</code>
|-
| OS/2和eComStation
|
| <code>"bootdrive":\mptn\etc\</code>
|-
| rowspan="2"| Symbian
| Symbian OS 6.1–9.0
| <code>C:\system\data\hosts</code>
|-
| Symbian OS 9.1+
| <code>C:\private\10000882\hosts</code>
|-
| MorphOS
| NetStack
| <code>ENVARC:sys/net/hosts</code>
|-
| AmigaOS
| 4
| <code>DEVS:Internet/hosts</code>
|-
| AROS
|
| <code>ENVARC:AROSTCP/db/hosts</code>
|-
| Android
|
| <code>/etc/hosts</code>（指向<code>/system/etc/hosts</code>的符号链接)
|-
| iOS
| iOS 2.0和更新版本
| <code>/etc/hosts</code>（指向<code>/private/etc/hosts</code>的符号链接)
|-
| TOPS-20
|
| <code>&lt;SYSTEM>HOSTS.TXT</code>
|-
| Plan 9
|
| <code>/lib/ndb/hosts</code>
|-
| BeOS
|
| <code>/boot/beos/etc/hosts</code>
|-
| Haiku
|
| <code>/boot/common/settings/network/hosts</code>
|-
| rowspan="2"| OpenVMS
| UCX
| <code>UCX$HOST</code>
|-
| TCPware
| <code>TCPIP$HOST</code>
|-
| rowspan="2"| RISC OS
| 3.7, 5
| <code>!Boot.Resources.!Internet.files.Hosts</code>
|-
| later boot sequence
| <code>!Boot.Choices.Hardware.Disabled.Internet.Files.Hosts</code>（RISC OS 6.14）
|}


* {{zh-cn}} 转自: [https://zh.wikipedia.org/zh-cn/Hosts%E6%96%87%E4%BB%B6 hosts文件 - 维基百科，自由的百科全书]
