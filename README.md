# qp2p 的 OpenWrt 包

两个包：

| 目录 | 包名 | 作用 |
|---|---|---|
| `qp2p/` | `qp2p` | 上游静态二进制 + procd 服务 + `/usr/libexec/qp2p-ctl` |
| `luci-app-qp2p/` | `luci-app-qp2p` | LuCI 界面（VPN → qp2p 组网），四个标签页 |

设计前提：**不重新编译 Rust**。包只从 GitHub Releases 取现成的静态二进制，
所以对上游只有一个要求 —— Release 里要有 `qp2p-<版本>-linux-<arch>-static`。

---

## 1. 接进 ponwrt

`feeds.conf` 里加一行：

```
src-git qp2p_feed https://github.com/mylucien/qp2p-openwrt.git
```

本地改代码时用 `src-link` 更省事（指向本仓库的工作副本）：

```
src-link qp2p_feed /path/to/qp2p-openwrt
```

然后：

```sh
./scripts/feeds update qp2p_feed
./scripts/feeds install -a -p qp2p_feed
```

也可以直接把两个目录拷进 `package/`，效果一样。

## 2. 选包

```sh
make menuconfig
#   Network → VPN → qp2p
#   LuCI → 3. Applications → luci-app-qp2p   （选中它会自动带上 qp2p）
```

## 3. 编译

```sh
make package/qp2p/compile V=s
make package/luci-app-qp2p/compile V=s
```

版本是**编译时**从 GitHub API 取的**最新正式版** release，缓存 30 分钟：

- 查 `/releases/latest`，由 GitHub 直接给出最新非预发布、非草稿版本；
  上游 CI 每次 push 发的 `v0.1.x+N` 预发布不会进包；
- 不走 `/releases` 列表：那个接口返回顺序不按时间，按 `published_at` 排序
  取到的往往是预发布，不是正式版；
- 缓存文件：`tmp/.qp2p-stable-tag`，想立刻重新取就删掉它
- 想锁定某个版本：`make package/qp2p/compile QP2P_TAG_FULL=0.1.15`
  （手动指定时也可以填带 `+N` 的预发布 tag）
- 离线编译会直接报错（版本号拿不到），这是有意的

默认取到的是正式版，`PKG_RELEASE` 就是 `1`：

| tag | `PKG_VERSION` | `PKG_RELEASE` | ipk 文件名 |
|---|---|---|---|
| `v0.1.15`（正式版，默认） | `0.1.15` | `1` | `qp2p_0.1.15-1_aarch64_cortex-a53.ipk` |
| `v0.1.15+181`（手动指定预发布） | `0.1.15` | `181` | `qp2p_0.1.15-181_aarch64_cortex-a53.ipk` |

tag 里的 `+181` 是 CI 构建号，不进资产名（资产都是
`qp2p-0.1.15-linux-aarch64-static`），但要进 `PKG_RELEASE`，否则两次构建的
ipk 版本完全一样，opkg 不会升级。

架构映射：

| OpenWrt `ARCH` | 下载的资产 |
|---|---|
| `x86_64` | `qp2p-<版本>-linux-x86_64-static` |
| `aarch64_*`（含 `aarch64_cortex-a53`） | `qp2p-<版本>-linux-aarch64-static` |
| 其它 | 编译时明确报错，不会给你一个装不上的包 |

下载后会对着同版本的 `SHA256SUMS.txt` 校验，对不上就停。

> **注意**：上游每个正式版都同时带 `x86_64` 和 `aarch64` 静态二进制。因为只取
> 正式版，CI 的 `+N` 预发布再新也不会进包；要尝鲜得用
> `QP2P_TAG_FULL=<预发布 tag>` 手动指定。
>
> 另外 `PKG_HASH:=skip`，同一版本号的预发布和正式版资产又是同名文件，从预发布
> 切到正式版后第一次编译前，建议清一下 `dl/qp2p-*.static` 缓存，免得复用旧
> 二进制（`SHA256SUMS.txt` 校验会拦住并报错）。

## 4. 装完怎么用

1. LuCI → **VPN → qp2p 组网 → 概览**（首次使用直接在这里三步入网）
2. 填信令服务器地址 + 加入令牌，点「加入网络」，结果会弹窗显示
3. 要改本机名称、固定虚拟地址、MTU 等，去「设置」；基础区填完点一次「加入网络」即可，
   高级参数收在折叠里，底部「保存并应用」提交并重启服务
4. 「概览」看状态、成员和最近动态；「日志」看完整服务日志，可在工具栏切换日志打印等级
   （默认 info，另有 warn / debug，改完自动重启 qp2p 生效）或「清空日志」（重启 logd，
   清空整个系统日志缓冲区，其它服务的日志也会一起清掉）
5. 要开关 IPv6 去「设置 → 高级设置 → IPv6」（默认关闭，只走 IPv4；0.2.4+ 二进制生效，
   保存并应用后重启服务）

命令行等价操作：

```sh
uci set qp2p.main.worker='https://p2p.example.com'
uci set qp2p.main.enabled='1'
uci commit qp2p
/usr/libexec/qp2p-ctl join qp2p1_home_xxxxxxxx
/etc/init.d/qp2p restart
/usr/libexec/qp2p-ctl state      # JSON 状态，LuCI 用的就是它
```

## 5. 配置存在哪

只有一处用户配置，但物理上有两份文件，职责分开：

| 文件 | 内容 | 谁写 |
|---|---|---|
| `/etc/config/qp2p` | 信令地址、名字、MTU、路由、信令传输方式、防火墙开关… | LuCI / uci |
| `/etc/qp2p/config.toml` | 上面这些 + 加入令牌、网络 id、虚拟地址 | `qp2p-ctl apply`（调 `qp2p config set`），以及 `qp2p join` |

规则是 **UCI 是唯一来源**：每次服务启动都会先跑一遍 `qp2p-ctl apply`，
把 UCI 里的值同步进 `config.toml`。所以手改 `config.toml` 会在下次重启时被覆盖。

令牌、私钥、证书只存在 `/etc/qp2p/`（目录 0700、文件 0600），**不写进 UCI**，
避免同一个密钥在 `/etc/config` 和 `/etc/qp2p` 里各躺一份。

## 6. 路由器当网关时的两个开关

`qp2p0` 是 qp2p 自己建的网卡，netifd 不管它，所以防火墙要单独下发：

- **允许局域网访问 qp2p**（默认开）
  建 `qp2p` zone（`device qp2p0`）、放通 LAN → qp2p、并 masquerade。
  masq 是必需的：内网设备 `192.168.1.10` 去访问 `10.78.x.y` 时，
  源地址要换成路由器自己的虚拟地址，否则对端回包没路由。

- **允许对端访问局域网**（默认关）
  放通 qp2p → LAN，并给「隧道网段 → 非隧道网段」的流量补一条 SNAT。
  这条不能靠 zone 上的 `masq` 实现（那个只管出这个 zone 的方向），
  所以生成 `/usr/share/nftables.d/ruleset-post/10-qp2p.nft` 交给 fw4 一起加载。

- **额外路由** 就是 `--route`，本机要访问对端身后网段时填对端那边的网段。

## 7. 已知限制

1. **没有结构化状态**。`qp2p status` 输出的是给人看的表格，`up` 的输出是日志。
   `qp2p-ctl` 只能解析文本：
   - 成员表：按「候选数 → IP → 名字」的顺序切，能处理「离线12 分钟」这种带空格的状态
   - 延迟（rtt）：只能从 `logread` 里的「✓ 直连已建立：name (ip) rtt=x ms」反推，
     日志被刷掉就没有数字，界面会显示 `—`

   要根治得给 CLI 加 `--json`（`status --json` / 运行期状态文件），
   那是上游的事，这里没动。
2. **单实例**。一台路由器同时只跑一个网络（`config.toml` 就是一个网络）。
3. **`peer_to_lan` 的 nft 规则**只在服务启动时下发；改完设置要「保存并应用」，
   或者手动 `/usr/libexec/qp2p-ctl firewall`。
4. **界面只有中文**，没做 po 翻译文件。
5. 上游 `qp2p up` 不处理 `SIGTERM`，被 procd 停掉时来不及给服务端发下线通知，
   对端要等约 2 分钟才把它标成离线。

## 8. 验收清单

在路由器上（aarch64 包编好并刷进去之后）：

```sh
# 1. 二进制能跑
qp2p -V

# 2. 服务起来了，网卡在
/etc/init.d/qp2p start
ip link show qp2p0
logread | grep qp2p | tail

# 3. 状态接口吐的是合法 JSON
/usr/libexec/qp2p-ctl state | jsonfilter -e '@.running'

# 4. 成员能被解析出来（有第二台设备 join 之后）
/usr/libexec/qp2p-ctl refresh | jsonfilter -e '@.state.peers[*].name'

# 5. 防火墙 zone 建好了
uci show firewall | grep qp2p

# 6. 内网设备能 ping 通对端虚拟地址
ping 10.78.x.y
```

LuCI 侧：概览 / 设置 / 日志三个页面都能打开，概览的状态、成员和动态会每 30 秒刷新，
加入 / 建网 / 换令牌 / 注销的结果都以模态框显示，点「好」后才重启或刷新。
