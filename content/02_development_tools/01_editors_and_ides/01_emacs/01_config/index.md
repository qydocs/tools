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

---

文本编辑命令有: <br/>

| 操作对象 | 命令               | 说明 |
|------|------------------|----|
| 光标 | 移动, 多光标       |    |
| 文本 | selection          |    |
|      | search, replace    |    |
|      | kill, yank, delete |    |
|      | fold               |    |
|      | 模板               |    |

---


## Completion {#completion}

Text Editor的配置使我们可以高效的编辑文本. <br/>
而Completion则可以使Emacs更聪明的理解我们的动作. <br/>

Emacs有非常多的Completion前端和后端, 也有前后端大杂烩. <br/>
没必要都了解, 选一个常用的即可. <br/>

Completion流程: <br/>
Complete根据我们动作提供候选者 -&gt; 前端显示候选者 -&gt; 我们选择合适的候选 <br/>
现在的方案 (<span class="timestamp-wrapper"><span class="timestamp">[2026-12-18 Fri]</span></span>): <br/>
`Consult` 提供候选, `vertico && corfu` 作为前端显示, `marginalia` 补充候选者信息, `orderless` 过滤候选者. <br/>
`embark` 提供对候选者的操作. <br/>

---


## prog editor {#prog-editor}

emacs可以配置为优秀的IDE. 而且因为定制性强, 配置的IDE更能符合个人的工作流程. <br/>
合格的IDE需要有以下功能: 编辑, 编译, 调试, ~~发布~~ <br/>

emacs内置了lsp client: eglot. 而且eglot与错误处理flymake搭配良好. <br/>
eglot可以把lsp server中的错误信息给到flymake, completion信息给到corfu(实际是给到emacs completion通用接口), symbol信息给到xerf <br/>

---


## 键位设置 {#键位设置}

---


### 原则 {#原则}

1.  尽量保留默认常用快捷键 <br/>
2.  不同mode, 尽量使用相似的快捷键 <br/>

---


### 前缀快捷键 {#前缀快捷键}

| key | desc                           |
|-----|--------------------------------|
| C-s | 通用快捷键(与mode无关的 or 所有mode都会使用的) |
| C-j | mode自身快捷键                 |
| C-d | 项目相关快捷键                 |
| C-r | tool 快捷键                    |

---


### tty keys {#tty-keys}

| step                          | remap                             |
|-------------------------------|-----------------------------------|
| tty(console)                  | 物理code =&gt; Sequences Event code |
| emacs: input-decode-map       | Sequences Event code =&gt; 第一层转换 |
| emacs: local-function-key-map | 第一层转换 =&gt; emacs可识别的    |
| emacs : global-set-key等      | eamcs可识别的 =&gt; function      |

由于tty(console)对于有些key(比如C-backspace)等未作Sequences Event code. <br/>
所以其(C-backspace)的表现和backspace可能是一样的. <br/>
第一步, 先在console中对需要的key 设定Sequences Event code. <br/>

第二部, 在emacs的input-decode-map中将这些Sequences Event code映射为我们的按键 <br/>
详见[init-tty-keys.el](https://github.com/clay9/emacs.d/blob/master/lisp/init-tty-keys.el) <br/>

---


### Ctrl {#ctrl}

sdf <br/>

| key | command             | desc        |
|-----|---------------------|-------------|
| a   | beging-of-line      |             |
| b   | back-of-char        |             |
| c   |                     | Prefix      |
| d   | c-d                 | self-Prefix |
| e   | end-of-line         |             |
| f   | forward-of-char     |             |
| g   | quit                |             |
| h   |                     | Prefix      |
| i   |                     | Tab         |
| j   |                     | self-Prefix |
| k   | kill                |             |
| l   | recenter-top-bottom |             |
| m   |                     | Enter       |
| n   | forward line        |             |
| o   | open-line           |             |
| p   | backward line       |             |
| q   |                     |             |
| r   |                     | self-Prefix |
| s   |                     | self-Prefix |
| t   |                     |             |
| u   | universal-argument  |             |
| v   | scroll buffer       |             |
| w   | kill/kill-save      |             |
| x   |                     | Prefix      |
| y   | yank                |             |
| z   |                     |             |

