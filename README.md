# Hi，我是 weirong-ui 👋

云原生 / Kubernetes 方向，主要用 Go。相信「把手弄脏」是学会一件事的最短路径——所以这个账号里的仓库，都是**真的在跑、真的踩过坑**的东西。

## 🔭 正在做：[KubeStasis](https://github.com/weirong-ui/kubestasis)（原名 KubeSentry）

基于 controller-runtime 的 Kubernetes Operator：**Prometheus 多信号弹性伸缩 + 分级故障自愈 + 准入控制**。不满足于 HPA「只伸缩、不自愈」，想做一个能让应用自己变强、自己疗伤的控制系统。定位是实现研究、**不打算被生产采用**：每条能力都附可复算的实测证据与失败记录，没实测的就标"未实测"。

- ✅ **P0–P4 全部闭环**：`App` CRD → Deployment/Service 自动管理；弹性伸缩（真 Prometheus 打流验证 1→5→1）；分级自愈（CrashLoop → 摘除 → 自动回滚，真集群 + CI 双验证）；金丝雀错误率自动回滚
- ✅ **Admission Webhook**：禁 latest / 跨字段校验 / 默认值注入，自签证书方案不依赖 cert-manager；CI 用 cosign keyless 签镜像 digest 并签完自验，Kyverno 策略在全集群禁 latest 与无 tag 镜像、对 `kubestasis-system` 强制验签
- ✅ **手写 mini-Informer**：ListWatch → DeltaFIFO → Store → WorkQueue，约 550 行泛型实现
- ✅ **AI 推理弹性**：队列深度 / TTFT / KV cache 占用率三信号，默认 vLLM 指标名（`WithQuery` 可换 SGLang/TGI）。在真 vLLM + 单卡 T4 上跑过两轮：一次 QueueDepth 244 / TTFT p95 76s 越线，副本 1→3；补跑用单信号隔离把 KVCacheUsage 推到峰值 1.000，独立驱动 1→2→3。三条信号各自都触发过决策，**但不是同一轮同时越线**；n=1，扩出来的副本不承接流量，不算端到端弹性
- ✅ **envtest + Helm Chart**：真实 apiserver 的控制循环回归（创建、状态回写、删除放闸、漂移拉回四类链路）；chart 在真集群 `helm upgrade --install` 验证，自签 / cert-manager 双证书方案
- ✅ **高可用**：`replicaCount > 1` 时 chart 自动补 PDB（`minAvailable: 1`）与软反亲和；双副本真集群实测三任 leader 依次持租约，两次击杀 leader 分别 18s / 17s 被接管（判定线 45s），切换期间没有重复执行，副本峰值 2。判定线在采集之前写死，判定式自相矛盾的那轮也留着没删
- ✅ **压测对比 vs 原生 HPA**：v1 五轮里前四轮全废（时间轴错挂、`scrape_timeout` 写反、一个窗口连跳两级、对称迟滞带），逐轮记了废因，废轮记录本身也是报告的一部分。重复实验已经跑完：10 轮串行 ABBA 加 1 备用轮，判定线在数据之前锁死。**结果不站在自己这边**：5 个配对差全部为正，含缩容稳定窗口的当前代码上副本-分钟比 HPA 高；v1 的 −12.5% 已降级为单次观察（采于 `565b0fb`、稳定窗口落地前），机理是稳定窗口加渐进缩容把缩容往后拖、五个轮里没回到 1 副本。被确证的只有误缩容修复（v1 那次误缩容在 5 个轮里 0 次）。**具体数字一律以仓库报告为准，这里不复述**
- 🧪 **单元测试 + CI 门**：docs / build（含 `-race` 数据竞争检测）/ envtest / chart / e2e（kind 真集群）/ 多架构镜像。用例数不在正文里写死，而是由 CI 拿 `--- PASS` 实测数去对徽章，对不上就红；最新状态只在[仓库 README](https://github.com/weirong-ui/kubestasis) 维护

## 📖 学习笔记：[cloud-native-notes](https://github.com/weirong-ui/cloud-native-notes)

只记项目里真的用到 / 真的踩到的东西。每篇格式固定：

```
机制是什么 → 源码/命令在哪 → 我怎么验证的 → 我踩过的坑
```

已沉淀：kube-scheduler 调度流程、Service 与 kube-proxy、Reconcile 幂等与 Finalizer 时序、伸缩决策引擎、controller-gen 的 10 个坑，以及 Pod/Service/etcd 三篇线上排查手册。

## 🛠 技术栈

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

`controller-runtime` · `client-go` · `kubebuilder` · `PromQL` · `kustomize` · `cosign` · `Kyverno`

## 📜 认证

- **CKA** Certified Kubernetes Administrator · The Linux Foundation · 2026.11 · [verify credential](https://www.credly.com/badges/7075ca76-78a9-47b1-84dc-ea59c0f99d96/public_url)


## 📫 联系我

- 跑不通、发现文档写错：[开 Issue](https://github.com/weirong-ui/kubestasis/issues/new/choose)，有模板，附 `kubectl get events` 就够
- 设计、选型、或者想拿它练手：[Discussions](https://github.com/weirong-ui/kubestasis/discussions)
- 系列技术文章：[掘金 @weirong](https://juejin.cn/user/1835559210983642/posts)

## 开发方式说明

这个项目大量用 AI 辅助。原来这里有一张按模块的分工表，写哪些代码由 AI 起草、哪部分我逐行改。那种句子证明不了什么，2026-11-24 已经从项目 README 里删了，这里也不再贴。

换成能查的东西：[docs/ai-collaboration.md](https://github.com/weirong-ui/kubestasis/blob/main/docs/ai-collaboration.md) 收了 7 条记录，每条写清问题靠什么手段暴露、修在哪个提交、哪道门防止它回来。里面有我自己写错的：徽章曾写着 144 个用例，真实 `--- PASS` 是 149；e2e 那道 PDB 回归门把断言写反了，跑满六分钟后失败。这两条都留在文档里，没删。

一条底线没变：AI 写下的每个"已验证"都要有对应的命令输出，没有就删。STATUS 里那些"未实测"就是这条底线的产物。

可核验的痕迹：提交历史是多轮修复与重构（而非一次性导入）、5 轮压测含废轮及废因、
`hack/variance_precheck.py` 可对现有 CSV 独立重跑、重复实验的判定线在数据落盘前已预注册锁定。
`docs/STATUS.md` 明列「已知不解决的问题」。

上游 PR [#58555](https://github.com/kubernetes/website/pull/58555) 的讨论区里，我就 AI 辅助使用做过公开说明并附开 PR 前的人工核对记录。对某段实现或某条数据有疑问，直接开 issue 就行。

