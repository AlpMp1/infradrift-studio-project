# InfraDrift Studio

InfraDrift Studio 是一个 AI 基础设施漂移诊断与 IaC 修复工作台，面向云原生项目。

## 项目能力
- 读取 Terraform plan、Kubernetes manifest、Helm values、CI 部署日志、云资源快照和历史故障记录
- 对比声明式 IaC 与线上 live state，发现配置漂移和策略风险
- 生成 Terraform、Helm、YAML 修复 patch
- 输出验证矩阵、回滚命令、策略 guardrail 和 PR 级审查报告

## 部署方式
这是一个静态 HTML demo，可以直接部署到 GitHub Pages、Netlify、Vercel 或任意静态托管平台。
