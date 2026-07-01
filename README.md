# EasyAgent 插件注册表

> 🧩 EasyAgent 社区插件发现、审核与索引中心

## 如何提交你的插件？

### 方式一：GitHub Topic 自动发现（推荐）

1. 在插件的 GitHub 仓库中 **添加 Topic**: `easyagent-plugin`
2. 确保仓库根目录包含符合规范的 `manifest.json`
3. EasyAgent 插件市场会自动抓取标注了此 Topic 的仓库

```bash
# 在插件仓库目录执行
gh repo edit --add-topic easyagent-plugin
```

### 方式二：提交到 Curated Registry

Fork 本仓库，在 `registry.json` 中添加你的插件条目，提交 PR。

## 插件清单 (registry.json)

插件的官方审核列表存储在 [`registry.json`](./registry.json) 中。

### 插件条目格式

```json
{
  "id": "easyagent-plugin-example",
  "name": "示例插件",
  "author": "your-username",
  "description": "插件描述",
  "repo": "https://github.com/your-username/your-plugin-repo",
  "version": "0.1.0",
  "category": "documentation",
  "tags": ["markdown"],
  "minEasyAgentVersion": "0.7.0"
}
```

## 插件开发

- 模板仓库: [easyagent-plugin-template](https://github.com/ht182400-creator/easyagent-plugin-template)
- manifest 规范: 见 [EasyAgent 插件系统文档](https://github.com/ht182400-creator/Claude-Code-CN/blob/main/docs/58_EasyAgent%E6%8F%92%E4%BB%B6%E7%B3%BB%E7%BB%9F%E8%A7%84%E5%88%92%E4%B8%8EGitHub%E6%8F%92%E4%BB%B6%E5%B8%82%E5%9C%BA%E8%AE%BE%E8%AE%A1.md)

## 安装插件

在 EasyAgent 设置 → 插件市场中搜索并安装，或直接克隆插件仓库到 `plugins/` 目录。
