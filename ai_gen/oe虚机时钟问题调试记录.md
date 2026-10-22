oe虚机时钟问题调试记录
===

-v0.1 2026.10.22 Sherlock init

简介：记录 oe 虚机（Mac M 系列 QEMU/HVF 宿主）时钟周期性跳错的完整调试过程。
包括现象与时间线、两轮误判及修正、最终根因、已生效的修复、验证结果和遗留问题。
结论：宿主机休眠挂起虚机 + 宿主机侧状态回滚，导致虚机时钟冻结或回退；
chronyd 配合 makestep 和快速轮询可在数分钟内自动纠偏，已两次实测闭环。
本文档为工作副本，2026.10.22 调试。


## 环境

- 虚机: aarch64 openEuler 24.03-LTS-SP2, 内核 6.6.0-98.0.0.103
- 宿主: MacBook (M 系列), QEMU + HVF, -net user, -rtc clock=host
- 虚机内跑 CubeSandbox 控制节点 (docker 容器组)
- 时间同步: chronyd 4.3 (自编译 NTS 支持), makestep 1.0 -1


## 现象

虚机时间周期性出错, 表现随时间变化:

1. 长期累积错: 曾慢 12 天 (chronyd 挂了三个月)
2. 冻结错: 某次 Mac 合盖 1h51m, 唤醒后时钟慢 1h51m
3. 回滚错: 时钟整体回到数小时前的值 (如 19:00:54, 01:17:59)
4. 每次出错后几分钟内又自动变对 (chronyd 纠偏)

用户在 2026.10.21 全天多次报告 "时间又不对了/又对了"。


## 诊断过程与两轮误判

### 第一轮误判: 以为 NTP 应答被劫持伪造

观察: 手动构造 NTP 报文询问 4 个公网服务器 (腾讯x2/Cloudflare/阿里),
4 个应答给出完全相同的 "错误" 时间, 且随时间漂移 (慢22.5分钟 -> 快117分钟)。

误判原因: 把 "多个真服务器一致" 当成伪造证据。真服务器本来就应该一致,
不一致的反而是虚机本地时钟。当时虚机时钟冻慢 2 小时, 服务器报的才是真时间。
chronyc sources 的偏移符号 (负值 = 本地比源慢) 也读反了。

排除过程:

- 本机 nft ruleset 为空, iptables 只有 DOCKER/LIBVIRT 常规规则,
  tc 无 filter -> 虚机内无拦截
- slirp 网关 (10.0.2.2/10.0.2.3) 不应答 NTP -> 排除 slirp
- NTP 发往 TEST-NET 地址 (192.0.2.1 等) 无应答 -> 无无差别伪造者
- VPN 关闭期间同样 "出错" -> 排除 VPN
- HTTPS Date 头经真 TLS (GlobalSign 链) 验证端到端, 与 NTP 互相印证

### 第二轮误判: 归因 CubeSandbox

基于 CubeSandbox 的 fake-time 能力和 resolv.conf 里的 cube-dns0 猜测,
但沙箱 proxy 只劫持沙箱 VM 流量 (-i cube-dev + TPROXY + eBPF mark),
不碰宿主机自身, 且无任何 fake-time 配置项。排除。

### 最终根因: 宿主机侧两个动作

#### 动作1: Mac 休眠挂起 QEMU, 虚机时钟冻结

```
Mac 合盖/休眠
    |
    v
macOS 挂起 QEMU 进程
    |
    v
虚机 vCPU 停摆, CNTVCT 虚拟计数器停走, 时钟冻结
    |
    v
唤醒后虚机时钟落后睡眠时长 (guest 全程无感知, 无中断无事件)
    |
    v
chronyd 轮询 (<=64s) 测出偏移 -> makestep 一步补回
```

证据:

- RTC (clock=host 跟 Mac 走) 接近真值而系统钟冻住:
  13:24 时 RTC 05:47 vs sys 05:24 (RTC 对, sys 慢)
- 时钟只向前跳补, 跳幅 = 睡眠时长 (13:29:45 跳 +22.5 分钟)
- 单调时钟 (sleep 5) 不受影响, 只有 REALTIME 冻结
- chronyd 日志: "System clock wrong by 10521.58 seconds" 后一步到位

#### 动作2: 宿主机侧状态重置 (疑快照回滚), btime 被改写

/proc/stat btime 在不重启的情况下三次前移:

| 时刻 | btime | 说明 |
|------|-------|------|
| 13:05:22 | 13:05:22 | 真实开机 (dmesg 证明内核从未重启/从未 PM suspend) |
| 19:00:54 | 19:00:54 | 内核 boottime 被改写, 注入 5h55m32s "睡眠时间" |
| 01:17:59 | 01:17:59 | 又一次改写, 注入 6h17m05s |

特征: dmesg 无 reboot 无 suspend/resume, journald boot_id 不变
(仍是 13:05 那条 boot), wtmp 无新开机记录, 但 btime 前移、uptime 归零。
从虚机内部无法定位机制, 唯一合理解释是宿主机侧快照回滚
(QEMU savevm/loadvm 或同类), 回滚点即 btime 时刻, 且回滚点时钟正确。
回滚后时钟回到快照时刻 -> 慢数小时 -> chronyd 数分钟内补回。

内核启动参数含 no-steal-time use-sched-idle-time 等定制 KVM 参数,
该内核 (6.6.0-98.0.0.103) 与用户嵌套虚拟化/CNTPOFF 调试工作相关,
宿主机侧是否存在相关实验动作待确认。


## 修复 (已生效)

1. chronyd 健康前提 (2026.10.21 前一夜已修):

   - /etc/tmpfiles.d/chronyd.conf 创建 /run/chrony, 属主必须是 chrony
     (d /run/chrony 0750 chrony chrony -), 否则 "Wrong owner ... UID != 996"
     禁用命令套接字
   - chrony.conf 注释必须独立成行 (chrony 4.3 不支持行尾注释,
     "Too many arguments" 启动即退)

2. 快速纠偏 (2026.10.21 晚):

```bash
# /etc/chrony.conf 关键行
pool pool.ntp.org iburst maxpoll 6
makestep 1.0 -1
```

   - maxpoll 6: 轮询上限从 1024s 压到 64s, 唤醒后纠偏窗口 <=~2 分钟
   - makestep 1.0 -1: 任意偏移一步到位, 不设步进次数限制

3. 未采纳的方案: chrony NTS (time.cloudflare.com nts)。当时误以为
   存在劫持; 实际无劫持无需 NTS。且 IP 直连配 NTS 时无 SNI,
   证书校验 "name mismatch" 失败, 属配置问题非环境问题。


## 验证 (两次完整自愈闭环)

2026.10.21 20:49-20:53: Mac 休眠 1h51m, 唤醒后 chronyd 于 20:52-53
makestep 一步补回, 时钟与 HTTPS 参考 (baidu Date 头, 真 TLS) 同秒。

2026.10.22 00:23-00:29: 冻结 2h55m21s, chronyd 日志记录
"System clock wrong by 10521.58 seconds", 00:29:29 步进完成,
之后 System time 0.000000000s。

验证方法: guest date 与 baidu/github 的 HTTPS Date 头对比
(TLS 端到端无 MITM, 证书链已验证), 秒级精度即判定时钟正确。


## 遗留问题

1. btime 被宿主机侧改写的机制未定位 (疑 QEMU savevm/loadvm 或同类),
   需在 Mac 侧查: QEMU 进程启动时间, 是否有快照/回滚操作,
   Mac 是否在对应时刻休眠/重启
2. 纠偏窗口 2~4 分钟: 60 秒定时 chronyc makestep 的 systemd timer
   可压到 ~1 分钟, 尚未安装 (待确认)
3. RTC 偏移污染: 冻结期间 rtcsync 会把冻住的系统时间写进 RTC 偏移,
   若此后重启, hctosys 会以错时间开机 (boot 后 chrony 可纠回,
   但开机瞬间时间不对)。唤醒后 11 分钟内 rtcsync 会自愈
4. 新内核参数 no-steal-time use-sched-idle-time 与宿主机侧动作
   的关系未查


## 参考文件

- 本机 chrony 配置: /etc/chrony.conf, /etc/tmpfiles.d/chronyd.conf
- 记忆笔记: ~/.claude/projects/-home-wz-notes/memory/oe_vm_clock_freeze_sleep.md
- 前序相关笔记: ai_gen/Mac（M系列）QEMU启动openEuler虚机时间变慢及同步失败问题解决文档.md
- 内核证据: dmesg (单次 boot 13:05:22, hctosys 05:05:22 UTC),
  journalctl (boot_id 未变), /proc/stat btime, /proc/uptime


todo:

1. Mac 侧排查 btime 改写来源 (QEMU 快照/回滚/休眠时序)
2. 装 60s chronyc makestep systemd timer (待用户确认)
3. 观察一周确认不再出现长时间错时
