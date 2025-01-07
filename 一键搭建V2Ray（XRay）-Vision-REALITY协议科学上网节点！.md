请配合视频教程食用：https://youtu.be/EFcRSSNlT34

# XRay Vision/Reality协议优势
Xray-core 团队推出了 Vision 和 Reality 两种新颖的技术方案,可以应对TLS in TLS和指纹识别等阻断或封禁的风险，它们能够有效地隐藏和保护流量的特征，提高安全性和稳定性。

REALITY取代传统的TLS服务，可以消除服务端TLS指纹特征，同时保留前向保密性等功能，证书链攻击也无效。这样的安全性超越了常规的 TLS。

使用REALITY可以指向别人的网站，无需自己购买域名和配置TLS服务端，更为方便。同时，实现了向中间人呈现指定 SNI 的全程真实 TLS。


# SSH连接工具

任选其中一个即可

FinalShell(推荐):[FinalShell下载](http://www.hostbuf.com/t/988.html)

MobaXterm:[MobaXterm官网](https://mobaxterm.mobatek.net/)

检测VPS的IP是否通畅： PING工具：[ping工具](https://ping.chinaz.com/)

使用XRay一键脚本安装V2Ray+Reality协议

1、必要更新操作(Debian/Ubuntu)

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="apt update -y && apt install -y curl wget"><pre class="notranslate"><code>apt update -y && apt install -y curl wget</code></pre></div>

**注意：**如果是centos系统，则分别运行yum update -y和yum install -y curl socat wget

部署V2Ray（VLESS-XTLS-uTLS-REALITY）节点(233Boy一键脚本)

系统支持：Ubuntu，Debian，CentOS，推荐使用 Ubuntu，谨慎使用 CentOS，脚本可能无法正常运行！

执行如下命令：

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="bash <(wget -qO- -o- https://github.com/233boy/Xray/raw/main/install.sh) -v v1.8.3"><pre class="notranslate"><code>bash <(wget -qO- -o- https://github.com/233boy/Xray/raw/main/install.sh) -v v1.8.3</code></pre></div>

可选操作：部分VPS服务器需要开放端口（搬瓦工已默认开放所有端口）

一些服务器的端口需要手动开放，像Vultr，需要安装防火墙（CentOS运行yum install firewalld安装）

`apt-get install firewalld`

然后复制以下命令，按需开放端口，将其中的22数字改成你需要开放的端口，运行命令即可生效

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload"><pre class="notranslate"><code>firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload</code></pre></div>

管理面板

安装完成后，输入 xray 就能看到管理面板，如下图片所示 image

![](https://files.catbox.moe/s3ffmj.png)

提示，如果你不想执行任何功能，直接按 Enter 回车退出即可。

BBR加速

四合一 BBR Plus / 原版BBR / 魔改BBR一键脚本（Centos 7, Debian 8/9, Ubuntu 16/18 测试通过）

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh"><pre class="notranslate"><code>wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh</code></pre></div>

客户端下载（请安装或更新为最新版）

V2Ray-windows客户端：[v2rayN下载](https://github.com/2dust/v2rayN/releases)

安卓：[V2RayNG](https://github.com/2dust/v2rayNG)

苹果MAC OS：[V2RayXS下载](https://github.com/tzmax/V2RayXS/releases)

IOS：App Store中，登录非国区账号，安装Shadowrocket小火箭（推荐，协议支持全面、便宜）

不管是iPad平板还是iPhone手机，比较推荐的科学上网软件必定是：Shadowrocket，

但是需要注册一个非国区或美区账号才能进行购买，目前是2.99美刀约20块人民币，注册美区账号和充值购买也非常简单，请参考以下两篇文章。

如何注册美区Apple ID:https://zhuanlan.zhihu.com/p/635054054

美区账号如何充值：https://zhuanlan.zhihu.com/p/636121931

结尾

一郑重声明：请合理使用科学上网于学习知识、外贸或科研工作方面，遵守相关规定

搬瓦工30天内新账户支持退款，请按以下操作，refunds，按提示交工单，不懂英文的请打开浏览器翻译