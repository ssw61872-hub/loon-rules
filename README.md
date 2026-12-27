# loon-rules

自用 Loon 分流规则集。Loon 订阅统一用 jsDelivr 镜像（raw.githubusercontent.com 在手机网络下返回 503），jsDelivr 有几小时缓存，改完规则后订阅更新可能延迟。

## Gemini.lsr

Gemini 分流合并版：kelee Gemini.lsr 原 13 条 + AI Studio 与 Gemini App 后台 3 条，共 16 条。订阅策略选 Gemini 策略组。

```
https://cdn.jsdelivr.net/gh/ssw61872-hub/loon-rules@main/Gemini.lsr
```

## EmbyDirect.lsr

Emby 直连规则（2026-12-27 自 Gist「emby直连」迁移）。订阅策略选 DIRECT。

```
https://cdn.jsdelivr.net/gh/ssw61872-hub/loon-rules@main/EmbyDirect.lsr
```

## EmbyProxy.lsr

Emby 挂梯规则（2026-12-27 自 Gist「emby挂梯」迁移）。订阅策略选香港策略组。

```
https://cdn.jsdelivr.net/gh/ssw61872-hub/loon-rules@main/EmbyProxy.lsr
```

## LinuxDo.lsr

LinuxDo 分流（主站 + ldstatic 静态资源）。订阅策略建议选 JP。

```
https://cdn.jsdelivr.net/gh/ssw61872-hub/loon-rules@main/LinuxDo.lsr
```
