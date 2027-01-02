<p align="center">
  <img src="./sky.svg" width="100%" alt="Tian Yu · Welcome, everyone.">
</p>

<p align="center">
  <a href="#projects"><strong>项目</strong></a> &nbsp; · &nbsp;
  <a href="#tech-stack"><strong>技术栈</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Tian-yu-java?tab=repositories">仓库 ↗</a> &nbsp; · &nbsp;
  <a href="https://space.bilibili.com/1178074070">Bilibili ↗</a> &nbsp; · &nbsp;
  <a href="https://www-user.feishu.cn/invitation/page/add_contact/?token=29fu9a05-c0cc-42b7-8c4b-6c18c2a0dea6&amp;unique_id=aKfxGyOFSAScZUqrYqy10A==">飞书 ↗</a>
</p>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><img src="./assets/ledger.svg" width="26" align="middle" alt=""> <strong>模型用量计费</strong></p>
      <p>按实际用量结算每次模型调用的费用。遇到超时重试，用请求 ID 防止重复扣款。</p>
      <p><code>Java</code> <code>Spring Boot</code> <code>MySQL</code></p>
    </td>
    <td width="50%" valign="top">
      <p><img src="./assets/pencil.svg" width="26" align="middle" alt=""> <strong>接口回归测试</strong></p>
      <p>固定用例负责核对余额和账单数。接口变更后，由 Agent 推荐需要补测的场景。</p>
      <p><code>Python</code> <code>FastAPI</code> <code>LangGraph</code></p>
    </td>
  </tr>
</table>

<details>
<summary><strong>回归用例</strong> &nbsp;·&nbsp; 重试两次，会扣三次钱吗？</summary>

**预期只扣一次，余额仍为 88 点。** 假设账户有 100 点，一次调用扣 12 点。第一次扣款成功，但响应丢失，客户端用相同的请求 ID 和参数重试两次。

| 操作 | ID | 余额 | 账单数 |
| :--- | :--- | ---: | ---: |
| 首次扣款 | `A` | 88 | 1 |
| 首次重试 | `A` | 88 | 1 |
| 再次重试 | `A` | 88 | 1 |
| 同价新单 | `B` | 76 | 2 |

最后换用请求 ID `B`，确认同样的参数也能发起一笔新调用。

</details>

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,py,js,html,css,spring,fastapi,mysql,redis,sqlite" width="470" alt="Java、Python、JavaScript、HTML、CSS、Spring、FastAPI、MySQL、Redis、SQLite">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=idea,pycharm,vscode,git,github,postman,maven,linux" width="375" alt="IntelliJ IDEA、PyCharm、VS Code、Git、GitHub、Postman、Maven、Linux">
</p>
