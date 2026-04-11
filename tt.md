# Mermaid 图表缩放测试

本页面用于测试 GitHub Wiki 中 Mermaid 图表的缩放方案。

---

## 1. 无缩放（原始大小，对照组）

```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

---

## 2. HTML max-width 限制（70%）

<div style="max-width: 70%; margin: 0 auto;">

```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

</div>

---

## 3. HTML max-width 限制（50%）

<div style="max-width: 50%; margin: 0 auto;">

```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

</div>

---

## 4. HTML transform scale（0.8）

<div style="transform: scale(0.8); transform-origin: top center;">

```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

</div>

---

## 5. HTML img 标签 + max-width（如果 Mermaid 支持导出）

<img src="https://mermaid.ink/img/pako:eNpVkstqwzAQRX8la7gIyXHsRq0sYYyGBIFo0KUfG93E6G2VklL8e6P2oWQLCkLCnJnZ3Z2bJGbOJhmEwTDEJYxMD2IwVjJWk9m5G0G7wKb7pWq1arVajbYbTbbDaLfbjXbjTbbDbbLDbDb7fb7Xa7Xa7fb7fb7fb7fb7fb7fb7fb7fb7fb7fb7fb7f" style="max-width: 60%;" alt="Test Diagram">

---

## 6. 折叠方案（details/summary）

<details>
<summary>📊 点击展开流程图</summary>

```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

</details>

---

## 7. 表格嵌套限制宽度

| |
|---|
|
```mermaid
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```
|

---

## 测试结论

请在此页面查看以上 7 种方案的渲染效果，确认哪些方案在 GitHub Wiki 中有效。
