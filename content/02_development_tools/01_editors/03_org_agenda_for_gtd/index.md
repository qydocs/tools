+++
title = "Org for GTD"
draft = false
weight = 3
bookCollapseSection = false
bookHidden = false
+++

## 需求分析 {#需求分析}

`所有的设计都是基于需求的`. <br/>

当前需求: <br/>

1.  有哪些任务 <br/>
    -   [X] 任务四象限: 紧急&amp;&amp;重要 <br/>
    -   [X] 工作量预估 <br/>
    -   [-] 如果是项目下的任务 <br/>
        -   [X] 归属于哪个项目 <br/>
        -   [ ] 关联性. 任务A 可能与任务B 相关联 <br/>
2.  专注当前任务 <br/>
3.  快速capture, 自动refile <br/>
4.  时间统计 <br/>
    -   [X] 一天,一周都做了什么 <br/>
    -   [X] 某个任务或项目花费的总时间 <br/>

---


## 文件的设计 {#文件的设计}

每个项目应该单独一个文件, 比如qygame.org <br/>

```text
|-- gtd_common       // 通用GTD 文件
|   |-- archive.org  // 归档文件
|   |-- inbox.org    // 收集箱
|   `-- task.org     // 任务清单
|-- gtd              // 项目GTD 文件
    `-- qygame.org   //
```

---


## TODO的设计 {#todo的设计}

TODO 不是执行单元, 只是代表了任务状态. <br/>
允许TODO任务 下还有 TODO子任务 <br/>

| key      | desc   |
|----------|--------|
| TODO     | 等待自己处理 |
| WAITTING | 等待他人完成 |
| PROJECT  | 项目   |
| DONE     | 完成   |
| CANCEL   | 取消   |

---


## TAGS的设计 {#tags的设计}

四象限使用proirity来区分; <br/>
TAGS为之后快速查找使用 <br/>

---


## Effort的设计 {#effort的设计}

Effort是自己对任务工作量的预估. <br/>
与任务实际耗时比对, 可以更好的进行分析. <br/>

为了方便的设置effort, 在以下入口增加了设置: <br/>

1.  capture的时候, 可以输入effort. 当然为了快速capture, 这里允许输入0跳过 <br/>
2.  clock-in的时候, 如果effort还是0, 则会要求进行评估 <br/>
3.  更改task的todo state为TODO, WAITTING, PROJECT的时候, 如果effort还是0, 则会要求进行评估 <br/>

---


## clock的设计 {#clock的设计}

org的clock已经非常好用了. <br/>

---


## GTD 可视化 {#gtd-可视化}

使用org agent来负责GTD可视化. 当前主要需求: <br/>

1.  查看各种代办事项 <br/>
    -   今天的和未来的 (org-agenda-view) <br/>
    -   TODO的 (org-next-view) <br/>
    -   inbox中的 (org-inbox-view) <br/>
2.  统计信息 <br/>
    -   以time为视角的统计, 比如今天或这周做了哪些TODO或PROJECT <br/>
        org clock report (day/week/month/year) <br/>
    -   以PROJECT为视角的统计. 比如统计emacs PROJECT花费的时间 <br/>
        org-project-view, org-archive-view 以及在特定PROJECT file中的org-colmun-view查看具体任务 <br/>

