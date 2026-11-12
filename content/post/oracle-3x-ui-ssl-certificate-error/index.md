---
title: "3X-UI 证书申请失败后的排查与修复（Oracle 实例 + Cloudflare）"
date: 2026-11-07
lastmod: 2026-11-07
draft: true
description: "3X-UI 申请 SSL 证书报 Invalid status / Error getting validation data？从 Cloudflare 解析、灰云，到 Oracle 的安全列表和 iptables 两道锁，再到旧证书残留清理，一步步排查并重新签下证书。"
keywords: ["3X-UI", "SSL证书", "acme.sh", "Error getting validation data", "Oracle", "iptables", "80端口", "Cloudflare"]
url: "oracle-3x-ui-ssl-certificate-error"
categories:
  - VPS
tags:
  - 3X-UI
  - Oracle
  - SSL证书
  - acme.sh
  - iptables
  - Cloudflare
---

> 完整访问地址：https://smallstep.one/3x-ui-ssl-certificate-error/

## 做完这篇你能得到什么

3X-UI 菜单里申请证书一直失败？做完这篇，你能看懂报错在说什么，按顺序把 Cloudflare、DNS、Oracle 端口逐项排查一遍，清掉旧证书残留，最后把证书签下来，用 HTTPS 打开面板。

本文是 [2026 最新版 3X-UI 安装教程：Oracle ARM 实例 + Reality 节点](https://smallstep.one/oracle-3x-ui-reality/) 的独立排错篇，专门展开讲"申请证书"这一步翻车的情况。

**运行环境：**

- VPS：Oracle Cloud 实例，Ubuntu 系统
- 域名托管在 Cloudflare，`your.domain.com` 解析到 VPS
- 3X-UI 用官方一键脚本安装（v3.7.0），证书通过 x-ui 菜单申请（acme.sh，HTTP 验证方式）

------

## 一、翻车现场：先看报错

运行 `x-ui` 进入菜单，选 `20. SSL Certificate Management` → `1. Get SSL (Domain)`，输入域名，几秒后一片红：

![](images/cert-008.webp)

```
[...] Single domain='your.domain.com'
[...] Getting webroot for domain='your.domain.com'
[...] Verifying: your.domain.com
[...] Standalone mode server
[...] Pending. The CA is processing your order, please wait. (1/30)
[...] your.domain.com: Invalid status. Verification error details: 你的VPS IP: Fetching http://your.domain.com/.well-known/acme-challenge/xxxxxx: Error getting validation data
[...] Please add '--debug' or '--log' to see more information.
Issuing certificate failed, please check logs.
SSL certificate setup failed for domain mode.
```

先别急着重试，日志里有三处线索：

- **`Standalone mode server`**：acme.sh 在 VPS 上临时起了一个小网页服务，监听 **80 端口**，等 Let's Encrypt 来访问
- **`Fetching http://your.domain.com/.well-known/acme-challenge/...`**：Let's Encrypt 按域名去取一个验证文件，证明这台服务器归你管
- **`你的VPS IP: ... Error getting validation data`**：冒号前面是 Let's Encrypt 实际连过去的 IP，**连上了这个 IP，但没拿到验证文件**

初步判断：如果这个 IP 就是你的 VPS IP，说明解析大概率没问题，问题出在 **80 端口从外面连不进来**。如果这个 IP 不是你的 VPS，那就是解析或 Cloudflare 设置出了问题。

------

## 二、申请证书前要过的四个关卡

HTTP 验证方式下，Let's Encrypt 要从外网访问 `http://your.domain.com`，一路要过这几关，任何一关不通都会失败：

1. **Cloudflare 解析地址正确**：A 记录指向的是这台 VPS 的公网 IP
2. **Cloudflare 是灰云**：代理状态为「仅 DNS」，小黄云开着的话，请求会被 Cloudflare 接走
3. **Oracle 放行了 80 端口**：注意 Oracle 有**两道锁**，云端的安全列表 + 实例内部的 iptables，两道都要开
4. **80 端口没被别的程序占用**：acme.sh 要自己临时监听 80，被 nginx 之类占着就起不来

接下来按顺序逐项检查。

------

## 三、检查 Cloudflare 设置

**路径：** Cloudflare 控制台 → 选择你的域名 → **DNS** → **记录**

找到 `your.domain.com` 这条记录，确认两点：

- **类型**为 `A`，**内容**是你的 VPS 公网 IP
- **代理状态**是灰色云朵「**仅 DNS**」，不是橙色云朵「已代理」

小黄云开着的话，点一下记录右侧的「编辑」，把代理状态切成灰色，保存。

![](images/cert-009.webp)

------

## 四、在 VPS 上确认域名解析生效

Cloudflare 改完不代表马上生效，在 VPS 上实测一下：

```bash
dig +short your.domain.com
curl -4 -s ifconfig.me
```

- 第一条：域名当前解析到的 IP
- 第二条：这台 VPS 的公网 IPv4

两条输出**一致**，解析就没问题了，和第一步日志里 `Fetching` 前面那个 IP 也能对上。

> 提示 `dig: command not found` 的话，先运行 `sudo apt install -y dnsutils`。

不一致，或者第一条没有输出，说明解析还没生效，等几分钟再查。**解析没生效之前不要去申请证书**，失败次数多了会被 Let's Encrypt 临时限流。

![确认域名解析生效](images/cert-010.webp)

------

## 五、检查 Oracle 的 80 端口

### 第一道锁：安全列表

**路径-1：** Oracle 控制台 → 网络 → 虚拟云网络 → 你的 VCN  → 安全→ 你的安全列表 → 安全规则 → 入站规则

**路径-2：** 更简单的定位方式：搜索框输入  → vcn → 选择【安全列表】

![cert-001](images/cert-001.webp)

打开入站规则后：确认有这样一条，没有就点「添加入站规则」补上：

| 源 CIDR | IP 协议 | 目标端口范围 |
| --- | --- | --- |
| `0.0.0.0/0` | TCP | `80` |

### 第二道锁：实例内部的 iptables

Oracle 的 Ubuntu 镜像自带一套 iptables 规则，除了 22 端口（SSH），其余入站连接默认全部拒绝。很多教程只讲安全列表，这一道经常被漏掉。**我这次翻车就是这个原因：安全列表开了，iptables 里的 80 没开。**

先看现状：

```bash
sudo iptables -L INPUT -n --line-numbers
```

Oracle Ubuntu 默认大概是这样：

![cert-011](images/cert-011.webp)

```
num  target  prot opt source     destination
1    ACCEPT  all  --  0.0.0.0/0  0.0.0.0/0   state RELATED,ESTABLISHED
2    ACCEPT  icmp --  0.0.0.0/0  0.0.0.0/0
3    ACCEPT  all  --  0.0.0.0/0  0.0.0.0/0
4    ACCEPT  udp  --  0.0.0.0/0  0.0.0.0/0   udp spt:123
5    ACCEPT  tcp  --  0.0.0.0/0  0.0.0.0/0   state NEW tcp dpt:22
6    REJECT  all  --  0.0.0.0/0  0.0.0.0/0   reject-with icmp-host-prohibited
```

没有 `dpt:80` 这一行，80 端口的请求一路往下，撞上 REJECT 被拒掉。

> 你那边的行数可能不完全一样，以自己机器的输出为准，重点找 **REJECT 那一行的编号**。

**放行 80 端口，规则要插在 REJECT 前面。** iptables 从上往下匹配，命中就停，用 `-A` 追加到末尾会排在 REJECT 后面，永远轮不到。上面例子里 REJECT 是第 6 行：

```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
```

> 把命令里的 `6` 换成你机器上 REJECT 那一行的编号，就是指定这条规则放到 REJECT的前一行，如果使用这个方法注意REJECT 那一行的编号。

更省心的办法是用 `-I`，它会把规则**插到第一行**，自然在 REJECT 前面：由于重装了3x-ui，443、2096端口及面板访问端口10342，也一同加上。

```bash
sudo iptables -I INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 2096 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 10342 -j ACCEPT
```

**保存，防止重启后失效：**

```bash
sudo netfilter-persistent save
```

**确认插对了位置：**

```bash
sudo iptables -L INPUT -n --line-numbers
```

能看到 `tcp dpt:80` 那一行，并且编号**比 REJECT 小**，就对了。

### 确认 80 端口没被占用

```bash
sudo ss -lntp | grep ':80 '
```

没有输出就对了。如果有 nginx、apache 之类在占用，先停掉，比如 `sudo systemctl stop nginx`。

### 自测：从外面真的能连进来吗

规则看着对，不等于真的通了。临时起一个网页服务测一下：

```bash
sudo python3 -m http.server 80
```

然后在**自己电脑**的浏览器里打开 `http://your.domain.com`：

- 看到一个文件列表页面：80 端口通了 ✅
  ![cert-012](images/cert-012.png)
- 一直转圈、打不开：回头检查安全列表和 iptables 规则的位置

测完回到终端按 `Ctrl + C` 关掉。**一定要关**，不然它会占着 80 端口，acme.sh 又起不来了。

------

## 六、清理旧证书残留

### 证书都放在哪里

3X-UI 申请的域名证书会出现在两个地方：

| 位置 | 是什么 | 怎么查看 |
| --- | --- | --- |
| `/root/.acme.sh/域名_ecc/` | acme.sh 自己保存的证书和续期配置，登记在这里的域名会被**自动续期** | `~/.acme.sh/acme.sh --list` |
| `/root/cert/域名/` | 3X-UI 复制出来给面板用的证书（`fullchain.pem`、`privkey.pem`） | `ls -la /root/cert` |

两条命令一起跑，先摸清现状：

```bash
~/.acme.sh/acme.sh --list
ls -la /root/cert 2>/dev/null
```

### 首次申请失败，会留下一个空目录

我翻了 3X-UI 的 `x-ui.sh` 源码：申请证书前，脚本会先建好 `/root/cert/域名` 目录；申请失败时，它只清理了 acme.sh 里这个域名的记录，**没有删 `/root/cert/域名` 这个目录**。v3.7.0 到 v3.11.0（截至 2026-11）这段逻辑完全一致。

所以第一次申请失败后，你会看到：`--list` 是空的，但 `/root/cert/` 下多了一个空的域名目录。这个空目录不影响重新申请，但顺手删掉更干净。

下面分两种情况处理。

### 情况一：无证书残留（只有空目录）

典型表现：

- `--list` 为空，只有一行表头
- `/root/cert/` 下只有 `your.domain.com` 一个目录，而且是空的

确认一下：

```bash
ls -la /root/cert/your.domain.com
```

只有 `.` 和 `..` 两行，就是失败留下的空目录。acme.sh 没登记这个域名，不用 `--remove`，直接删：

```bash
rm -rf /root/cert/your.domain.com
```

> 我这次实测就是这种情况。

### 情况二：有证书残留（还有其他域名的旧证书）

典型表现：

- `--list` 里列出了一个或多个域名
- `/root/cert/` 下有好几个域名目录，有的里面有 `fullchain.pem`、`privkey.pem`

这通常说明这台机器以前装过 3X-UI、签过别的域名，比如换过域名或重装过。

> 💡 **卸载 3X-UI 后清理残留证书，也是这个方法。** 卸载 3X-UI 不会删除证书，acme.sh 还会按时给旧域名续期，照下面三步清干净即可。

**① 确认要删哪几个**

对照 `--list` 和 `/root/cert/` 的输出，挑出**不再使用**的域名，还在用的不要动。

删之前，确认没有别的服务（比如 Nginx、Caddy）在引用这些证书：

```bash
grep -rn "/root/cert" /etc/nginx /etc/caddy /etc/systemd/system 2>/dev/null
```

没有输出就可以放心删。有输出说明还有服务指着这些文件，删了那个服务会起不来，先处理那个服务。

**② 从 acme.sh 里移除登记（只处理 `--list` 里有的域名）**

每个旧域名执行一次，换成你自己的域名：

```bash
~/.acme.sh/acme.sh --remove -d old1.domain.com --ecc
~/.acme.sh/acme.sh --remove -d old2.domain.com --ecc
```

`--remove` 只是把域名从续期列表里摘掉，**证书文件不会自动删**（acme.sh 故意这样设计，防止误删），还要手动删目录：

```bash
rm -rf /root/.acme.sh/old1.domain.com_ecc
rm -rf /root/.acme.sh/old2.domain.com_ecc
```

> 如果 `--list` 的 KeyLength 一栏不是 `ec-256` 这类 ECC 类型，而是 `2048` 这样的数字，命令里去掉 `--ecc`，目录名也没有 `_ecc` 后缀。

**③ 删除 /root/cert 下对应的目录**

```bash
rm -rf /root/cert/old1.domain.com
rm -rf /root/cert/old2.domain.com
rm -rf /root/cert/your.domain.com
```

最后一行是本次失败留下的空目录，一起删掉。

> 如果确定 `/root/cert/` 里的东西**全都**不要了，也可以 `rm -rf /root/cert` 整个删掉，3X-UI 下次申请时会重新创建。

### 确认清干净了

```bash
~/.acme.sh/acme.sh --list
ls /root/cert 2>/dev/null
```

`--list` 里只剩还在用的域名（或者只有表头），`/root/cert/` 里没有要删的域名，就对了。

> **acme.sh 本身要不要卸？** 不用卸，留着下次申请省一步。就算删了也没关系：3X-UI 申请证书时发现没有 acme.sh，会先自动从官方地址装回来，这一点同样在 v3.7.0 到 v3.11.0 的源码里核对过。

------

## 七、在 3X-UI 中重新申请证书

```bash
x-ui
```

依次选：

- `20`：SSL Certificate Management
- `1`：Get SSL (Domain)

按提示输入 `your.domain.com`，端口保持默认的 **80**。

> 如果之前删掉了 acme.sh，这里会先看到一行 `acme.sh could not be found. we will install it`，装好后自动继续申请，不用管它。

### 看到红色 [ERR] 别慌，其实是成功了

签发成功后，日志会先列出证书文件的位置，紧接着出现一行**红色**的提示：

![红色的提示](images/cert-003.webp)

```
[...] Your cert is in: /root/.acme.sh/your.domain.com_ecc/your.domain.com.cer
[...] Your cert key is in: /root/.acme.sh/your.domain.com_ecc/your.domain.com.key
[...] The intermediate CA cert is in: /root/.acme.sh/your.domain.com_ecc/ca.cer
[...] And the full-chain cert is in: /root/.acme.sh/your.domain.com_ecc/fullchain.cer
[...] Next renewal time picked from ARI window: ...
[ERR] Issuing certificate succeeded, installing certificates...  #红色提示
[INF] Default --reloadcmd for ACME is: x-ui restart
[INF] This command will run on every certificate issue and renew.
Would you like to modify --reloadcmd for ACME? (y/n):
```

第一次看到这个红色 `[ERR]`，我也以为又翻车了。仔细看文字：`Issuing certificate succeeded`，**签发成功**。

这是 3X-UI 脚本自己的小毛病：在 v3.7.0 的 `x-ui.sh` 里，这句成功提示是用输出错误日志的函数 `LOGE` 打印的，所以带上了红色的 `[ERR]` 前缀。上面几行已经列出了证书文件路径和下次续期时间，证书确实签下来了。

### reloadcmd 选 n

![reloadcmd 选 n](images/cert-005.webp)

接着脚本会问要不要修改 `--reloadcmd`。这是每次签发、续期证书后自动执行的命令，默认是 `x-ui restart`，也就是重启面板让新证书生效。

服务器上只跑 3X-UI 的话，默认就够了，输入 **n** 回车。

> 只有当这台机器上的 Nginx 也要用这张证书时，才需要选 `y`，再选预设的 `systemctl reload nginx ; x-ui restart`。

### 把证书设置到面板

接下来脚本会把证书复制到 3X-UI 的目录，并询问是否把证书设置到面板，选 **y**。

![](images/cert-006.webp)

完成后证书和私钥在这里：

```
/root/cert/your.domain.com/fullchain.pem
/root/cert/your.domain.com/privkey.pem
```

------

## 八、用 HTTPS 访问 3X-UI 面板

### 先放行面板端口

面板端口和 80 一样，**也要过两道锁**。不放行的话，证书申请成功了面板还是打不开，很容易误以为是证书的问题。

查看面板端口和访问路径：运行 `x-ui`，选 `10. View Current Settings`。

然后：

- **安全列表**：按第五步的方法，加一条 TCP 入站规则，目标端口填你自己的面板端口

| 源 CIDR     | IP 协议 | 目标端口范围 |
| ----------- | ------- | ------------ |
| `0.0.0.0/0` | TCP     | **`10342`**  |

- **iptables**：同样插在 REJECT 前面（把 `面板端口` 换成实际数字，`6` 换成 REJECT 当前的编号），再保存：

```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 面板端口 -j ACCEPT
sudo netfilter-persistent save
```

### 打开面板看看小锁

浏览器访问：

```
https://your.domain.com:面板端口/面板路径/
```

地址栏出现小锁、没有"不安全"提示，证书就装好了。🎉

![](images/cert-007.webp)

------

## 常见报错与解决

**报错：`Timeout during connect (likely firewall problem)`**

- 原因：请求被云端防火墙直接丢掉了，常见于**安全列表**没开 80
- 解决：回到第五步「第一道锁」，补上 TCP 80 入站规则

**报错：`Connection refused` 或 `Error getting validation data`**

- 原因：请求到了实例，但被 iptables 拒掉，或者 80 端口上没有程序在监听
- 解决：检查 iptables 里 80 的规则是否在 REJECT 前面，再用 `ss -lntp | grep ':80 '` 确认没被别的程序占用

**报错：日志里 Fetching 前面显示的不是你的 VPS IP**

- 原因：DNS 没指到这台机器，或者 Cloudflare 小黄云没关
- 解决：回到第三步改成灰云，用第四步的 `dig` 确认解析生效后再申请

**报错：`too many failed authorizations recently`**

- 原因：短时间内失败次数太多，被 Let's Encrypt 临时限流（同一域名一小时内失败 5 次）
- 解决：等一个小时再试。这段时间先用 `python3 -m http.server 80` 把端口测通，别反复点申请

**现象：申请时出现红色 `[ERR] Issuing certificate succeeded`**

- 原因：不是报错。3X-UI 脚本用错误日志函数打印了这句成功提示
- 解决：不用处理，reloadcmd 选 `n`，继续往下走即可

**证书申请成功，但面板打不开**

- 原因：面板端口没放行，两道锁至少有一道没开
- 解决：回到第八步，安全列表和 iptables 都放行面板端口

**重启实例后证书续期失败**

- 原因：iptables 规则没保存，重启后丢了
- 解决：重新插入规则后运行 `sudo netfilter-persistent save`

------

## 总结

这次证书申请失败，根源是 **Oracle 实例内部 iptables 没放行 80 端口**，安全列表开了只是过了第一道锁。

以后遇到证书申请失败，按这个顺序查一遍就够了：

1. 看日志里 Let's Encrypt 连的 IP 对不对
2. Cloudflare：A 记录正确、灰云
3. VPS 上 `dig` 确认解析生效
4. Oracle 两道锁都放行 80，且 80 没被占用，用 `python3 -m http.server 80` 自测
5. 清掉旧证书残留，重新申请
6. 面板端口也放行两道锁，再用 HTTPS 访问

以后在 Oracle 上装 Nginx、Caddy，凡是要对外开端口的服务，都是这两道锁，方法照搬就行。

------

## 相关阅读

- 主篇：[2026 最新版 3X-UI 安装教程：Oracle ARM 实例 + Reality 节点，避开 5 个大坑](https://smallstep.one/oracle-3x-ui-reality/)
- 返回系列：[Oracle VPS 系列·新实例开机第一件事](https://smallstep.one/oracle-instance-first-boot/)
