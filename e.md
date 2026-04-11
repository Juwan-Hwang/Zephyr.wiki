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

## 2. %%{init}%% fontSize 12px（缩小字体）

```mermaid
%%{init: {'themeVariables': {'fontSize': '12px'}}}%%
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

---

## 3. %%{init}%% fontSize 10px（更小字体）

```mermaid
%%{init: {'themeVariables': {'fontSize': '10px'}}}%%
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

---

## 4. %%{init}%% fontSize 8px + 边框缩小

```mermaid
%%{init: {'themeVariables': {'fontSize': '8px', 'nodeBorder': '1px', 'clusterBorder': '1px', 'edgeLabelHeight': '10px'}}}%%
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

---

## 5. %%{init}%% flowchart 曲线间距缩小

```mermaid
%%{init: {'themeVariables': {'fontSize': '10px', 'fontFamily': 'arial'}, 'flowchart': {'curve': 'basis', 'nodeSpacing': 20, 'rankSpacing': 30}}}%%
flowchart TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作 A]
    B -->|否| D[执行操作 B]
    C --> E[处理结果]
    D --> E
    E --> F[结束]
```

---

## 6. %%{init}%% sequenceDiagram 缩小

```mermaid
%%{init: {'themeVariables': {'fontSize': '10px', 'actorTextColor': '#ccc', 'signalColor': '#666', 'labelTextColor': '#999', 'labelBoxBkgColor': '#333', 'labelBoxBorderColor': '#555', 'lineColor': '#666', 'actorBkg': '#333', 'actorBorder': '#555', 'actorTextColor': '#ccc', 'signalTextColor': '#ccc', 'noteBkgColor': '#333', 'noteTextColor': '#ccc', 'noteBorderColor': '#555'}}}%%
sequenceDiagram
    participant A as 前端
    participant B as Tauri
    participant C as Rust
    A->>B: invoke(start_core)
    B->>C: start_core()
    C->>C: kill_mihomo()
    C->>C: generate_config()
    C-->>B: Result::Ok
    B-->>A: success
```

---

## 7. 折叠方案（details/summary）— 已确认有效 ✅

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

## 测试结论

请在此页面查看以上方案的渲染效果，重点关注 **方案 2-6** 的 `%%{init}%%` 指令是否在 GitHub Wiki 中生效。
