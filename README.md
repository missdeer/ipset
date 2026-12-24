# ipset
ipset plugin for CoreDNS

[中文简要使用说明](https://github.com/missdeer/ipset/issues/4#issuecomment-974837810)，感谢[@ioiioo](https://github.com/ioiioo)。

## Example

```js
.:53 {
        forward . 192.168.1.1
        ipset {
                twiroute api.twitter.com twitter.com dev.twitter.com www.twitter.com
                route2 domain1.net domain2.net domain3.net
        }
        ipset testroute1 testroute2 testroute3
        log
}
```

## 前置要求 / Prerequisites

The plugin only adds resolved IPs to ipsets that **already exist**: on Linux the add
path looks the set up by name via netlink and returns an error when the set is missing
(`addip_linux.go` does a header lookup, then `Add` — it never creates sets), which
shows up in the log as `adding IP ... to ipset ... failed` (`reverter.go`). Create the
sets beforehand with the `ipset` tool, e.g. `ipset create testroute1 hash:ip`
(for IPv6 addresses: `ipset create testroute1 hash:ip family inet6`).

插件只会把解析到的 IP 添加到已经存在的同名 ipset 集合中：Linux 下找不到集合时直接报错，
日志里就是 `adding IP ... to ipset ... failed`。所以需要先自己用 `ipset` 命令把集合创建好，
例如 `ipset create testroute1 hash:ip`（IPv6 集合加 `family inet6`）。

`ipset` sets are not kept across reboots: save them with `ipset save` and restore with
`ipset restore` after boot — or leave it, since the plugin re-adds entries as domains
get resolved again.

`ipset` 集合在系统重启后不会保留，可用 `ipset save` / `ipset restore` 备份恢复；
其实也没必要，只要插件继续工作，解析到时又会重新加回去。

（以上两点在 issue #4 中与 @ioiioo 的讨论里确认过，用法也沿用该线程中的配置示例。）

On macOS, ipset writes directly to `/dev/pf` through `github.com/leiless/dnsredir/pf`.
Run CoreDNS with permission to open `/dev/pf`; building requires CGO and the PF headers
described in dnsredir's `pf/download-pf-headers.sh`.
Use `NAME:ANCHOR` to select an anchored table, for example:

```text
ipset {
    direct_cidr:com.apple/climbovergui example.com
}
```

Tables must already exist. Duplicate addresses are handled by PF, and shutdown does
not flush tables owned by other applications.
