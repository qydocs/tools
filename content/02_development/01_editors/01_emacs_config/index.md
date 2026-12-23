+++
title = "Emacs 配置"
draft = false
weight = 1
bookCollapseSection = false
bookHidden = false
+++

## 配置思路 {#配置思路}

按照使用功能进行配置划分, 主要有: <br/>

-   基本配置 <br/>
-   Text Editor <br/>
-   Completion <br/>
-   IDE <br/>
-   键位设置 <br/>

---


## 基本配置 {#基本配置}

Emacs作为程序的基本配置, 主要有: <br/>

-   主题, 字体 <br/>
-   界面配置 (frame, window) <br/>
-   Session, Buffer, MiniBuffer <br/>

---


## Text Editor {#text-editor}

文本编辑是Emacs最原始、最纯粹、最重要的功能. <br/>

主要配置方向: <br/>

-   文本显示样式 <br/>
-   光标操作 <br/>
-   文本操作 <br/>
-   文本模板 <br/>

文本编辑命令有: <br/>

| 操作对象 | 命令               |
|------|------------------|
| 光标 | 移动, 多光标       |
| 文本 | selection          |
|      | search, replace    |
|      | kill, yank, delete |
|      | fold               |
|      | 模板插入           |

---


## Completion {#completion}

Emacs 内置了一套Completion Framework, 提供候选项生成、匹配、过滤、展示和选择等基础能力. <br/>

**Completion 流程:** <br/>

1.  读取输入并提供候选项 <br/>
    `Completing-read`: 负责 Minibuffer <br/>
    `Completion-at-point`: 负责 In-Buffer <br/>
2.  匹配、过滤候选项 <br/>
3.  Completion UI: 展示候选项 <br/>
4.  Annotation: 扩充候选项的描述信息 <br/>

**现在的方案** (<span class="timestamp-wrapper"><span class="timestamp">[2026-12-18 Fri]</span></span>): <br/>

-   增强Compling-read: consult <br/>
-   匹配、过滤增强: orderless <br/>
-   Completion UI: vertico(Minibuffer UI), corfu(Buffer UI) <br/>
-   Annotation: marginalia <br/>
-   候选项Action: embark <br/>

---


## IDE {#ide}

IDE 主要功能: <br/>

| 功能  | Emacs               | 实际工作软件        |
|-----|---------------------|---------------|
| 语法高亮 | Font Lock           | Tree-sitter-Grammar |
| 代码补全 | Completion at Point | LSP, Tags           |
| 代码导航 | Xref                | LSP, Tags           |
| 错误诊断 | Flymake             | LSP                 |
| 符号重命名 | Eglot               | LSP                 |

---


## 键位设置 {#键位设置}

1.  尽量使用Emacs 默认快捷键 <br/>
    Emacs 对快捷键的设置非常的合理. 比如: <br/>
    -   C-x 表示核心操作, 涵盖了Buffer, Window, File, Project 等 <br/>
    -   C-c 单字母, 为用户预留的快捷键 <br/>
    -   C-c 非单字母, 允许Major Mode 使用的快捷键 <br/>
2.  不同Major Mode, 尽量使用相似快捷键 <br/>

