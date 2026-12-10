---
title: "示例：一次 Docker 容器无法访问宿主服务的排查记录"
date: 2026-12-10T09:05:00+08:00
draft: false
categories: ["排错记录"]
tags: ["Docker", "网络"]
summary: "演示排错类文章的记录结构：现象 -> 排查 -> 解决 -> 根因。"
---

> 这是一篇模板示例文章，你可以随时删除或改写。

## 问题现象 / 报错信息

```text
dial tcp 127.0.0.1:6379: connect: connection refused
```

容器内应用启动时连接宿主机上的 Redis 失败。

## 排查过程

1. 在宿主机执行 `ss -tlnp | grep 6379`，确认 Redis 正常运行，但仅监听在 `127.0.0.1:6379`。
2. 在容器内 `127.0.0.1` 指向的是容器自身的回环网卡，而不是宿主机。

## 解决方案

1. 让宿主机服务监听在容器网桥 IP 或 `0.0.0.0`（配合防火墙限制访问来源）。
2. 容器内通过 `host.docker.internal` 或宿主机网桥 IP 访问。

## 根本原因（Root Cause）

Docker 容器拥有独立的 Network Namespace，`127.0.0.1` 隔离在容器内部。
