---
title: "Hello World：我的第一篇博客"
description: "Stack v4 示例文章：Page Bundle、目录、代码高亮、Mermaid 与 KaTeX。"
date: 2026-12-19
lastmod: 2026-12-19
tags:
  - Hugo
  - Stack
categories:
  - 技术
math: true
draft: false
comments: false
# image: cover.jpg   # 占位：把封面图放在本目录后取消注释
---

欢迎来到 **Ceres's Notes**。这篇文章用来验证 Stack v4 的题目、卡片、目录与代码高亮是否都正常工作。

<!--more-->

## 为什么写博客

把零散的想法整理成文字，是理解一个问题最好的方式。本站采用卡片流 / 杂志风格布局，文章默认使用 Page Bundle 目录结构：

```text
content/posts/hello-world/
├── index.md
└── cover.jpg   # 可选：封面图与插图都放在同一目录
```

## 代码高亮

使用 Hugo 内置 Chroma，配合主题的亮 / 暗配色：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Stack v4!")
}
```

## Mermaid 流程图

Stack v4 原生支持 Mermaid，检测到 `mermaid` 代码块时才会加载资源，并自动跟随亮 / 暗模式：

```mermaid
graph LR
    A[写作] --> B[Hugo 构建]
    B --> C[Cloudflare Pages]
    C --> D[读者]
```

## 数学公式

本文 frontmatter 开启了 `math: true`，因此可以使用 KaTeX：

行内公式 $E = mc^2$，以及块级公式：

$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

## 键盘与折叠

按下 <kbd>Ctrl</kbd> + <kbd>K</kbd> 可以试试搜索（示意）。

<details>
<summary>关于版权声明</summary>

文章页底部会显示 CC BY-NC-SA 4.0 许可声明，可在 `config/_default/params.yaml` 中修改。

</details>
