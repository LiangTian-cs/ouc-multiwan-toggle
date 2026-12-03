# OUC Multi-WAN Toggle

`ouc-multiwan-toggle` 为已经配置好 OpenWrt + mwan3 + 多 WAN 的中国海洋大学校园网环境提供简单的双 WAN / 三 WAN 切换工具。

## 项目用途

本工具在现有环境中切换 2-WAN 和 3-WAN 模式。OpenWrt / netifd / macvlan 管理网络设备、接口和 DHCP，mwan3 提供负载均衡，OUC_Campus_Network 提供校园网认证，本项目负责模式切换和结果检查。

## 当前实测环境

- Xiaomi AX3000T RD03v2
- OpenWrt，target：`qualcommax/ipq50xx`
- mwan3、macvlan
- 中国海洋大学校园网

两个脚本由用户提供的实机验证成功版本整理；本次整理只做 Mac 本地静态检查，其它设备和网络环境尚未完整验证。

## 使用前提

- 已有 OpenWrt、mwan3，以及配置正确的 `wan`、`wan2`、`wan3` 和对应设备。实测映射为 wan → wan、wan2 → vwan2、wan3 → vwan3；后两者为已有 macvlan。
- mwan3 已有同名接口段、`balanced` 策略和适用规则。成员 `wan_m1_w1`、`wan2_m1_w1`、`wan3_m1_w1` 已分别绑定对应接口，并具有相同 metric、相同 weight（实测均为 1）。
- 已独立安装 [jiange6666/OUC_Campus_Network](https://github.com/jiange6666/OUC_Campus_Network)，认证脚本位于 `/root/autologin_multi_user.sh`，并保留非空的 `/root/autologin_multi_user.sh.upstream` 备份。
- 用户自行在设备上准备非空、普通文件、权限为 600 的 `/root/ouc_user` 和 `/root/ouc_pass`。不要把真实凭据或设备备份放入仓库。
- 有 `/bin/bash` 供外部认证脚本使用，以及 uci、ifstatus、jsonfilter、ifup/ifdown、mwan3、ping 和 OpenWrt 常用命令。两个切换脚本自身使用 `/bin/sh`，面向 BusyBox ash。

脚本固定使用上述接口、成员和路径，运行时会改写外部认证脚本唯一的 `INTERFACES`、`USERS`、`PASSWORDS` 定义，使三个数组同时具有两项或三项。账号和密码通过用户自己的凭据文件在认证运行时读取；外部脚本必须符合这一数组约定。

## 使用方法

先备份 OpenWrt 配置、现有同名命令和认证脚本，保留可用的局域网管理入口。将 `ouc2`、`ouc3` 放入路由器 `/usr/bin/`，设置权限 755，之后以 root 执行。不要在 Mac 上执行这两个网络管理脚本。

双 WAN：

```sh
ouc2
```

使用 wan + wan2，balanced 为 50% / 50%，关闭备用 wan3 及其自动启动；同步两项认证数组、重启 mwan3 服务并调用认证，最后验证双路状态和公网连通性。

三 WAN：

```sh
ouc3
```

启用 wan3 并等待 DHCP IPv4（约 60 秒预算），切换 balanced 成员并同步三项认证数组，重启 mwan3 后调用认证；随后等待第三路 online，检查约 33% / 33% / 33% 和三路公网连通性。修改后的切换失败时，会尝试调用 ouc2 回到双 WAN；自动回退失败需要人工处理。

## 推荐模式

日常建议使用 `ouc2`。需要更高多连接吞吐时使用 `ouc3`，完成后再运行 `ouc2` 切回双 WAN。

## 注意事项

- mwan3 按连接分流，不保证单个 TCP 下载速度变成两倍或三倍。
- 校园账号允许的设备数量由校园认证系统决定；三 WAN 会占用三个认证设备会话。
- 切换会提交 network / mwan3 配置并重启 mwan3 服务，可能短暂影响连接；不需要重启路由器。
- 公网验证采用逐 WAN ping；本工具不提供完整网络诊断或任意配置的事务恢复。

## 项目边界

第一版不负责刷写或安装 OpenWrt、创建 macvlan、从零创建 wan2/wan3 或配置 mwan3，也不自动安装 mwan3、修改固件或配置所有防火墙。

本仓库不包含 OUC Portal 登录实现，不提供 VPN/代理，不承诺自动适配所有 OpenWrt 设备。

## Credits 与许可证

感谢 [jiange6666/OUC_Campus_Network](https://github.com/jiange6666/OUC_Campus_Network)。校园网认证能力由该外部项目提供，本项目只负责 WAN 模式切换，未复制其认证脚本源码。

[MIT License](LICENSE) 仅覆盖本项目自己编写并有权授权的代码，不覆盖 OUC_Campus_Network；该项目适用其自身许可证。
