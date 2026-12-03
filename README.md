# OUC Multi-WAN Toggle

`ouc-multiwan-toggle` 为已配置 OpenWrt、mwan3 和多 WAN 的中国海洋大学校园网环境提供双 WAN / 三 WAN 切换命令。

日常使用 `wan + wan2`，可为手机等设备保留一个校园账号登录名额。需要更高多连接吞吐时，通过 `ouc3` 启用第三路，使用后再通过 `ouc2` 切回双 WAN。两个脚本会同步处理接口启停、mwan3 策略和校园网认证配置。

```text
校园网一根网线
       |
     OpenWrt
       |
   +---+---+
   |   |   |
  wan wan2 wan3
```

## 使用方法

完成下方环境配置和安装后，在 OpenWrt 上以 root 执行。

双 WAN：

```sh
ouc2
```

```text
wan  ---- 50%
wan2 ---- 50%
wan3 ---- off
```

使用 `wan + wan2`，关闭 `wan3` 及其自动启动，同步两路认证配置，重启 mwan3 并检查双路公网连通性。

三 WAN：

```sh
ouc3
```

```text
wan  ---- 33%
wan2 ---- 33%
wan3 ---- 33%
```

启用 `wan3` 并等待 DHCP IPv4，切换 mwan3 策略并同步三路认证配置，重启 mwan3 后执行校园网认证，最后检查约 33% / 33% / 33% 的分流比例和三路公网连通性。
三 WAN 切换失败时，脚本会尝试调用 `ouc2` 恢复双 WAN。

## 使用前提

脚本用于已有的多 WAN 配置，不包含从零创建接口、macvlan 或 mwan3 策略的步骤。

- 已配置 `wan`、`wan2`、`wan3` 和对应设备；接口到设备的映射为 `wan → wan`、`wan2 → vwan2`、`wan3 → vwan3`，后两者为 macvlan。
- 第三路 WAN 可正常通过 DHCP 获取 IPv4 地址。
- mwan3 已配置同名接口段、`balanced` 策略和适用规则。成员 `wan_m1_w1`、`wan2_m1_w1`、`wan3_m1_w1` 分别绑定对应接口，metric 和 weight 相同。
- 已安装下方说明的 OUC 多 WAN 认证脚本，以及它需要的 `/bin/bash`。

接口名、mwan3 成员名和认证文件路径均为脚本中的固定值，使用前请与现有配置核对。

## 安装

安装前建议备份现有网络配置、同名命令和认证脚本。在本地仓库目录中上传两个脚本：

```sh
scp ouc2 ouc3 root@192.168.1.1:/usr/bin/
```

将 `192.168.1.1` 替换为自己的 OpenWrt 地址。SSH 登录 OpenWrt 后，设置执行权限：

```sh
chmod +x /usr/bin/ouc2 /usr/bin/ouc3
```

## 校园网认证

校园网认证使用 [jiange6666/OUC_Campus_Network](https://github.com/jiange6666/OUC_Campus_Network)，感谢原作者。此仓库仅增加多 WAN 模式切换，不包含 Portal 登录实现或原项目源码。

`ouc2` / `ouc3` 调用 `/root/autologin_multi_user.sh`，并同步修改其中的 `INTERFACES`、`USERS`、`PASSWORDS` 数组，使三者均为两项或三项。这三个数组的定义应各占一行，且不能重复。

还需准备以下文件：

- `/root/autologin_multi_user.sh.upstream`：原认证脚本的非空备份。
- `/root/ouc_user`：校园网账号。
- `/root/ouc_pass`：校园网密码。

账号和密码文件须为非空普通文件，权限为 `600`，认证运行时从文件中读取。请勿将真实凭据或路由器备份上传到仓库。

## 运行环境

- Xiaomi AX3000T RD03v2
- OpenWrt / `qualcommax/ipq50xx`
- mwan3
- macvlan
- OUC 西海岸校园网

以上为长期使用的环境。其他设备需按实际配置核对接口和 mwan3 成员名称。

## 注意事项

- mwan3 按连接分流，不保证单个 TCP 下载速度变为两倍或三倍。
- 三 WAN 会占用三个校园认证设备名额。
- `ouc3` 依赖第三路本身能正常获取 DHCP 地址。
- 切换会重启 mwan3 服务，网络连接可能短暂中断，无需重启路由器。
- 建议日常使用 `ouc2`，需要更高多连接吞吐时再使用 `ouc3`。

## 许可证

本仓库代码采用 [MIT License](LICENSE)。OUC_Campus_Network 适用其自身许可证。
