# QEMU 对外接口精炼总结

## 1. 三层模型

```
guest 设备(前端)              QEMU 宿主侧(后端)
ttyAMA0 (PL011) ─┐
hvc0 (virtconsole)├─► char0 (chardev, mux) ─► stdio / file / socket ...
HMP monitor ─────┘
```

- **前端** = guest 能看到的硬件模型（串口控制器、virtio 设备、监视器）；
- **后端** = `-chardev` 创建的宿主侧字节流端点，id 自己起（如 `char0`）；
- **绑定** = 把前端接到后端，两种语法：`-serial chardev:ID` 和 `-device ...,chardev=ID`。

## 2. 选项速查

| 选项 | 层次 | 作用 |
|---|---|---|
| `-serial <backend>` | 前端 | 创建机器串口 #0（ARM virt 上是 PL011 → guest `ttyAMA0`）并绑后端 |
| `-serial chardev:ID` | 前端 | 同上，后端引用已定义的 chardev |
| `-serial none` | — | 不创建该串口（设备不存在） |
| `-chardev <type>,id=ID[,mux=on][,logfile=f]` | 后端 | 创建宿主侧后端：`stdio`/`file`/`socket`/`unix`/`tcp`/`pty`/`null`… |
| `-device virtio-serial-device` | 前端 | virtio-serial **控制器**（virtio-mmio 传输；PCI 版是 `virtio-serial-pci`） |
| `-device virtconsole,chardev=ID` | 前端 | 控制器上的 **console 端口** → guest `hvcN` |
| `-device virtserialport,chardev=ID,name=NAME` | 前端 | 控制器上的**普通端口** → guest `/dev/vportXpY`（QGA 等用） |
| `-object monitor-hmp,id=mon0,chardev=ID` | 前端 | HMP 监视器（替代已废弃的 `-mon chardev=ID`） |

## 3. `-serial` vs virtio 串口

| | `-serial`（PL011） | virtio-console |
|---|---|---|
| 描述方式 | 一条选项同时建设备+绑后端 | 两条：控制器 + 端口，端口绑后端 |
| 控制器 | 无（PL011 本身是设备） | `virtio-serial-device` 可带最多 31 个端口 |
| chardev 写在谁身上 | `-serial` 的参数里 | 端口设备上（`virtconsole`/`virtserialport`） |
| guest 设备 | `ttyAMA0`，主次设备号 204:64 | console 端口 `hvcN`（229:N）；普通端口 `vportXpY` |

## 4. 参考配置（arm_run_simple_virtio_console.sh）

```sh
-chardev stdio,id=char0,mux=on            # 后端：宿主终端，mux 允许多前端共享
-serial chardev:char0                     # PL011 前端 → char0（earlycon 的输出出口）
-device virtio-serial-device              # virtio-serial 控制器
-device virtconsole,chardev=char0         # console 端口 → hvc0，交互控制台
-object monitor-hmp,id=mon0,chardev=char0 # HMP 监视器 → 同一终端
-append "... earlycon=pl011,0x9000000 console=hvc0 ..."
```

guest 侧：`/dev/console`(5:1) → `console=hvc0` → `hvc0`(229:0)；`ttyAMA0` 仍存在但不再是控制台，手动写它输出仍会经 PL011 → `char0` 显示在终端。

## 5. 数据流（mux 的行为）

- **输出合流**：任何前端写的数据都转发到 `char0` → stdout，不分焦点；
- **输入选通**：stdin → `char0` → 当前焦点前端。默认焦点在 virtconsole（最后注册），所以键盘直接进 guest；`Ctrl-A c` 在 PL011 / virtconsole / HMP 之间轮转焦点。

## 6. 易错点清单

1. `-serial char0` ✗ → 必须写 `-serial chardev:char0`（`char0` 不是后端类型，是 id）。
2. chardev 默认**独占**：一个 chardev 接多个前端必须加 `mux=on`（上限 4 个前端）。
3. `chardev` 的 `id` 全局唯一；命令行顺序无关，QEMU 解析完选项再按 id 绑定。
4. `-nographic` 默认会抢 stdio 做 `mon:stdio`；显式给了 `-serial` 和 monitor 对象后，它只剩“禁图形”的作用。
5. `earlycon` 直写 PL011 MMIO，**PL011 设备必须存在**（`-serial none` 会导致 guest abort），且它的后端要可见才能看到日志。
6. `virtconsole`/`virtserialport` 默认挂到唯一的 virtio-serial 总线；有多个控制器时需用 `bus=` 指定。
7. guest 里 `console=` 决定 `/dev/console` 路由，getty 跟着走，rootfs 无需改动。
