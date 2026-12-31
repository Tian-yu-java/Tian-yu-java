<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&pause=1500&color=388BFD&center=true&vCenter=true&width=600&lines=Tian+Yu;Welcome+everyone" />
</p>
<p><img src="./assets/starlake.webp" width="100%" alt="Tian Yu · 银河映在湖面上，橘猫坐在提灯旁仰望星空。"></p>
## 一些我的账号
<p align="center">

  <a href="https://space.bilibili.com/1178074070">
    <img src="https://img.shields.io/badge/Bilibili-Space-FB7299?logo=bilibili&logoColor=white" />
  </a>
## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Languages-388BFD" />
  <br>
  <img src="https://skillicons.dev/icons?i=java,python,js,html,css" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frameworks-388BFD" />
  <br>
  <img src="https://skillicons.dev/icons?i=spring,fastapi" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Database-388BFD" />
  <br>
  <img src="https://skillicons.dev/icons?i=mysql,redis,sqlite" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tools-388BFD" />
  <br>
  <img src="https://skillicons.dev/icons?i=idea,pycharm,vscode,git,github,postman,maven,linux" />
</p>

<h3><img src="./assets/ledger.svg" width="32" align="middle" alt=""> &nbsp;模型用量计费</h3>

按模型的实际用量结算。扣款成功后，即使响应丢失、客户端多次重试，同一笔调用也只能扣一次费。

`Java` &nbsp; `Spring Boot` &nbsp; `MySQL`

<h3><img src="./assets/pencil.svg" width="32" align="middle" alt=""> &nbsp;接口回归测试 Agent</h3>

把重复扣费列为必测场景。由 Agent 根据接口变更推荐补测用例，测试代码负责核对余额和账单数。

`Python` &nbsp; `FastAPI` &nbsp; `LangGraph`

<details>
<summary>查看用例 · 重试两次后，余额是多少？</summary>

账户初始余额为 **100 点**，一次调用花费 **12 点**。首次扣款成功后响应丢失，客户端用相同的请求 ID 和参数重试两次。下表列出每一步的预期结果。

| 操作 | 请求 ID | 余额 | 账单数 |
| :--- | :--- | ---: | ---: |
| 首次调用 | `A` | 88 | 1 |
| 重试一次 | `A` | 88 | 1 |
| 再次重试 | `A` | 88 | 1 |
| 同价新单 | `B` | 76 | 2 |

最后换用请求 ID `B`，检查系统会不会把新调用误判成重试。

</details>
