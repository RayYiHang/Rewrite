# Rewrite — 看理想 (klx) 去混淆脚本

看理想 App 的 Surge / Loon / Stash / Shadowrocket 模块脚本，已从混淆版还原为可读源码。

## 文件

| 文件 | 说明 |
| --- | --- |
| `kanlixiang.js` | 去混淆后的可读脚本（16889 字节，原混淆版 182676 字节） |
| `klx.sgmodule` | 对应模块配置，`script-path` 已指向本仓库 |

## 安装

在 Surge 中通过 URL 安装模块：

```
https://raw.githubusercontent.com/RayYiHang/Rewrite/main/klx.sgmodule
```

需要开启 MITM 并信任证书，`hostname` 已在模块内 `%APPEND%` 追加 `api.vistopia.com.cn`。

## 脚本做了什么

拦截 `api.vistopia.com.cn` 的 6 类接口并改写响应体：

| 接口 | 处理 |
| --- | --- |
| `/api/v2/reader/section-detail` | 章节解锁：`is_lock/is_trial` 置 0，补 `media_key_full_url`、`is_purchased/is_subscribed/is_vip_free` |
| `/api/v2/reader/detail` | `is_listen=1`、`is_timed=0` |
| `/api/v2/services/play-token` | `is_listen=1`、`play_way=1`；回查 `section-detail` 取音频地址，AES-128-CBC/Pkcs7 加密后写入 `play_url` |
| `/api/v2/user/profile` | `vip_type=lixiangjia`、永久会员字段 |
| `/api/v2/user/home` | `vip_data` 改为永久会员 |
| `/api/v2/vip/buy-list` | `vip_data` 改为永久会员 |

## 结构说明

- `$` 为 `Env` 类实例（脚本尾部内联的 Surge 通用 Env 实现），提供 `$http` / `$done` / `$getdata` / `$setdata` / `$msg`。
- `loadUtils()` 从 `xzxxn777/Surge` 拉取 `Utils.js` 并缓存到持久化存储，用于拿到 `CryptoJS`。首次运行需联网。
- `AES_KEY` / `AES_IV` 硬编码在脚本第 7–8 行，`play-token` 的 `play_url` 用它们做 CBC 加密。

## 注意

- 脚本仅改写客户端收到的响应，服务端权限未变；换设备或关掉模块即恢复原状。
- 仓库内的 `AES_KEY` 是明文，来源脚本本就内置该值。

## 来源

原始混淆版与模块来自 [Yu9191/Rewrite](https://github.com/Yu9191/Rewrite)。
