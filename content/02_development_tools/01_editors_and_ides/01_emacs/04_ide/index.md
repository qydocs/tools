+++
title = "IDE"
draft = false
weight = 4
bookCollapseSection = false
bookHidden = false
+++

## IDE 功能 {#ide-功能}

| 功能  | Emacs               | 实际工作软件        |
|-----|---------------------|---------------|
| 语法高亮 | Font Lock           | Tree-sitter-Grammar |
| 代码补全 | Completion at Point | LSP, Tags           |
| 代码导航 | Xref                | LSP, Tags           |
| 错误诊断 | Flymake             | LSP                 |
| 符号重命名 | Eglot               | LSP                 |

---


## 工作场景 {#工作场景}

**场景:** <br/>
代码文件在本地, 编译环境在容器 <br/>

**工作流程:** <br/>

1.  Emacs在本地中打开文件; <br/>
2.  eglot连接容器中的lsp server; <br/>
3.  compile调用容器中的编译命令; <br/>
4.  git、rg等运行在本地 <br/>

> 除了与编译环境有关的命令外, 都使用本地的 <br/>

