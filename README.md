# OUC Multi-WAN Toggle

这是我在中国海洋大学校园网折腾 OpenWrt 单线多拨时写的两个小脚本：`ouc2` 和 `ouc3`。
平时用双 WAN，给手机等设备留一个校园账号登录名额；需要多连接下载时开第三路，用完再切回来。
手动改接口、mwan3 和认证脚本有点麻烦，就把这几步合成了两个命令。

```text
校园网一根网线
       |
     OpenWrt
       |
   +---+---+
   |   |   |
  wan wan2 wan3
```

## 怎么用

装好后，在 OpenWrt 上以 root 运行。

切到双 WAN：

```sh
ouc2
```

```text
wan  ---- 50%
wan2 ---- 50%
wan3 ---- off
```

保留 `wan + wan2`，关闭 `wan3`。

切到三 WAN：

```sh
ouc3
```

```text
wan  ---- 33%
wan2 ---- 33%
wan3 ---- 33%
```

`ouc3` 会启用 wan3、等待第三路 DHCP，切换 mwan3 策略并完成三路校园认证，最后检查约 33 / 33 / 33 和各路公网连通性。
切到三路失败时，会尝试调用 `ouc2` 回到双 WAN。

## 适合什么情况

这两个命令用在已经跑通单线多拨的 OpenWrt 上，需要先有：

- `wan`、`wan2`、`wan3` 三个接口，后两路对应 macvlan 设备 `vwan2`、`vwan3`，第三路能正常 DHCP。
- mwan3 已配好 `balanced` 策略，以及 `wan_m1_w1`、`wan2_m1_w1`、`wan3_m1_w1` 三个成员，metric 和 weight 相同。
- OUC_Campus_Network 的多 WAN 登录脚本，以及它需要的 `/bin/bash`。

它不是一键搭建多 WAN 的工具，只是把“2 路 ↔ 3 路切换”自动化。

## 安装

在下载或克隆后的仓库目录里，把两个脚本传到 OpenWrt：

```sh
scp ouc2 ouc3 root@192.168.1.1:/usr/bin/
```

把 `192.168.1.1` 换成自己的 OpenWrt 地址。SSH 登录 OpenWrt 后，设置执行权限：

```sh
chmod +x /usr/bin/ouc2 /usr/bin/ouc3
```

## 校园网认证

校园网认证部分直接用了 [jiange6666 的 OUC_Campus_Network](https://github.com/jiange6666/OUC_Campus_Network)，感谢原作者。
这个仓库只是在它外面补了一层多 WAN 模式切换，没有实现 Portal 登录，也没有复制原项目源码。

`ouc2` / `ouc3` 调用 `/root/autologin_multi_user.sh`，切换时会同步调整其中的接口、账号和密码数组。
还需要保留以下文件：

- `/root/autologin_multi_user.sh.upstream`：原认证脚本的非空备份。
- `/root/ouc_user`：校园网账号。
- `/root/ouc_pass`：校园网密码。

账号和密码文件不能为空，权限都要是 `600`，运行认证时会从中读取。真实账号、密码和路由器备份不要上传到仓库。

## 我目前的环境

- Xiaomi AX3000T RD03v2
- OpenWrt / `qualcommax/ipq50xx`
- mwan3
- macvlan
- OUC 西海岸校园网

目前只在这套环境上长期使用过，其他设备理论上能改，但没有逐一测试。

## 使用时留意

- mwan3 按连接分流，单个 TCP 下载不会直接变成 2 倍或 3 倍速度。
- 三 WAN 会占用三个校园认证设备名额。
- `ouc3` 依赖第三路本身能正常 DHCP。
- 切换时 mwan3 会重启，网络可能短暂抖一下。
- 建议日常用 `ouc2`，需要更高多连接吞吐时再开 `ouc3`。

## 许可证

[MIT](LICENSE)。OUC_Campus_Network 的代码和许可证请看原项目。
