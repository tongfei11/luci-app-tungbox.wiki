# TungBox for OpenWrt (25.12+)

TungBox OpenWrt 的主要组件包括

- `tungboxd/`：Rust 独立管理守护进程（musl 静态编译 + 体积裁剪），负责订阅转换、配置生成与校验、事务修订锁、幂等键、限时确认与断电自动回滚、独立 `table inet tungbox` nftables 规则管理、设备 4 种策略控制与本机回环 Clash API 桥接。
- `tungbox-service/`：OpenWrt 后端服务包定义（`procd` 启动脚本、默认 UCI 配置、`sysupgrade` 保留清单）。
- `luci-app-tungbox/`：OpenWrt 25.12 LuCI 前端与极薄 `ucode/rpcd` 桥接，挂载在 **「服务 → TungBox」** 下（概览、节点、订阅、规则、设备管理、局域网代理、连接与日志、配置）。

## 本地开发与测试

Rust 最低版本为 1.89（跨进程运行锁使用标准库 `File::lock`）。

```bash
# 运行 Rust 单元测试
cd openwrt/tungboxd
cargo test

# 编译本机或 OpenWrt 目标架构
./openwrt/scripts/build-rust.sh host
./openwrt/scripts/build-rust.sh aarch64
./openwrt/scripts/build-rust.sh x86_64
```

## macOS 本地 OpenWrt 25.12 ARM64 虚拟机一键联调

```bash
# 1. 启动本地 OpenWrt 25.12 ARM64 主路由 VM（Apple Silicon 自动启用 HVF 加速）
#    LuCI: http://127.0.0.1:8080  |  SSH: ssh -p 2222 root@127.0.0.1
./openwrt/scripts/run-vm.sh

# 2. 在另一个终端一键交叉编译并部署 tungboxd + LuCI 到 VM
./openwrt/scripts/deploy-vm.sh
```

## OpenWrt 25.12 主路由 VM 验收前置检查

1. 在目标 OpenWrt 25.12 VM 上检查官方源 `sing-box` 版本与编译能力：
   ```sh
   apk update && apk info sing-box
   sing-box version
   ```
   核对是否包含 `with_clash_api`、`with_gvisor`、`with_utls`、`with_quic`（及按需 `with_naive`）。
2. 检查防火墙是否开启 Flow Offloading（透明代理启用前需关闭）：
   ```sh
   uci get firewall.@defaults[0].flow_offloading 2>/dev/null || true
   nft list ruleset | grep -i flowtable || true
   ```
3. 部署 `tungbox-service` 与 `luci-app-tungbox` 后，访问 LuCI **服务 → TungBox → 概览**，按下表逐项验证。

### 部署验收

请在隔离的测试环境中执行，提前准备控制台访问和配置备份。下表列出预期行为，实际结果请按设备和固件版本分别记录。

| 验收场景 | 操作与预期 |
|---|---|
| 透明代理与局域网代理联动 | 未开启透明代理时，启用局域网代理不生效且页面提示需先开启透明代理；开启透明代理后局域网代理正常提供 LAN HTTP/SOCKS 服务且 WAN 拒绝访问；关闭透明代理后两者一并停止并恢复原网络路径。 |
| 概览高频切换 | 在概览依次切换出站模式（规则/全局/直连）、主策略组节点和 Fake-IP / Redir-Host；模式与节点无感生效，DNS 模式切换提前提示并正确重启生效，IP 检测面板按受管状态准确反馈出口。 |
| 应用后浏览器断开 | 提交接管变更后断开管理连接且不确认。等待到期，验证旧配置、DNS、默认路由及 LuCI 可达性恢复。 |
| 订阅异常 | 运行中刷新得到空节点、格式错误或超时。旧节点和规则继续服务，页面给出失败原因。 |
| 设备管理策略 | 在「设备管理」分别对测试设备设置按规则、强制代理、不走代理与屏蔽外网，并发起 IPv4/IPv6 的 TCP、UDP 和 DNS 查询。验证各设备严格按对应路径生效，未受管设备不会收到 Fake-IP 地址 且均能解析本地域名，屏蔽外网设备无法出网。 |
| 运行异常及恢复 | 模拟 Core 异常退出、WAN 重连、fw4 重载和应用中断电。核对 procd 状态、实际 DNS、路由和插件规则，确认无重复规则或流量黑洞。 |
| 浏览器与权限 | 两个管理员同时应用不同修订，第二个收到冲突提示。只读账户尝试修改被拒绝。刷新页面能恢复原任务状态。 |

## 配置与规则集

「配置」页分为 DNS、TUN 与接管、规则集、Core 与系统，分别保存；其他标签的未保存输入保留在当前页面。保存采用修订号检查，涉及网络的变更仍需确认。

四个默认 SRS 随包提供，下载地址在「配置 → 规则集」设置。「规则」页读取本地文件实际解码的匹配项，支持搜索、每页 100 项及逐个刷新。内置基线与已下载缓存分别标识；下载失败或 SRS 校验失败保留旧文件。

```sh
node --test openwrt/tests/*.test.cjs
```
