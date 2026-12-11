# 写作计时器实现分析（「已用 xx:xx:xx」/ `writingTime`）

> 分析对象：`https://iwrite.unipus.cn/student/daily/write?taskId=…`
> 分析时间：2026-12-11
> 方法：`/newfe/umi.js` 静态定位 + Chrome DevTools Protocol 真机实测

## 1. 结论速览

| 问题 | 答案 |
| --- | --- |
| 计时数据存在哪 | React 组件内一个 `useState(0)` 的秒数，**纯前端**，无服务端心跳 |
| 怎么走字 | `setInterval(() => setSec(s => s + 1), 1000)`，依赖数组 `[]` |
| 什么时候开始 | 组件挂载即开始，**不等第一次输入** |
| 显示格式 | `HH:MM:SS`（`String(x).padStart(2,"0")` 拼接） |
| 刷新页面 | **归零**；仅当服务端该任务已有 `writingTime` 才从 `writingTime × 60` 秒续计 |
| 切后台 / 页面冻结 | **漏计**（`setInterval` 被浏览器节流或冻结时不再自增） |
| 提交时提交什么 | `writingTime: Math.max(1, Math.floor(sec / 60))`，单位**分钟**，向下取整 |
| 有没有服务端校验 | 没有。服务端只接收前端报上来的这个数字 |
| 自动保存会不会刷新用时 | 不会。30 秒一次的 `autoSave` 请求体里**不含** `writingTime` |

一句话：**教师端看到的「写作用时」完全等于前端这个 `setInterval` 累计出来的分钟数，既不校准墙钟，也不防篡改。**

## 2. 代码位置

`umi.js` 中写作页组件（`/student/daily/write`）：

### 2.1 状态（偏移 ~157146）

```js
ne = useState(0), re = [ae, ie] = ne;   // ae = 已用秒数，ie = setAe
```

### 2.2 计时器（偏移 160427）

```js
useEffect(() => {
  var e = setInterval(() => ie(e => e + 1), 1e3);
  return () => clearInterval(e);
}, []);
```

- 间隔固定 1 秒，`[]` 依赖 → 组件挂载只跑一次，卸载时清理
- 没有 `visibilitychange` 监听（全文 6 处 `visibilitychange` 均不在写作页组件内）
- 没有 `document.hidden` 判断（全文 0 处）
- 没有用 `Date.now()` / `performance.now()` 做差值校准（写作页组件内 0 处）

### 2.3 格式化（偏移 156330）

```js
function te(e) {
  var t = String(Math.floor(e / 3600)).padStart(2, "0"),
      n = String(Math.floor(e % 3600 / 60)).padStart(2, "0"),
      r = String(e % 60).padStart(2, "0");
  return `${t}:${n}:${r}`;
}
```

页脚渲染：`["已用 ", te(ae), " 分钟"]`（虽然文案写「分钟」，显示的是 `HH:MM:SS`）。

### 2.4 断点续计（任务加载成功回调）

```js
onSuccess: e => {
  var t = e?.taskStudent;
  t && (
    B || (E(t.title || ""), P(t.simpleArticle || t.article || "")),
    !t.id || F || B || J(String(t.id)),
    t.classId && S(String(t.classId)),
    B || F || !t.writingTime || ie(60 * Number(t.writingTime))   // ← 续计
  );
}
```

- `B = addNew === "1"`、`F = addNew === "2"`：新建写作任务从头计时
- 否则若 `taskStudent.writingTime`（分钟）存在 → 起始秒数 = `writingTime × 60`
- **注意精度损失**：`writingTime` 是向下取整后的分钟整数，续计时会丢掉 0–59 秒

### 2.5 自动保存（偏移 160531，不含用时）

```js
useEffect(() => {
  var e = setInterval(() => {
    if (Je.current) {              // Je = 脏标记
      Je.current = false;
      var n = { taskStudentId, classId, taskId, studentId,
                title, article, simpleArticle, words, source: 0,
                savePattern: 1 };   // ← 没有 writingTime
      autoSave(n).catch(() => {});
    }
  }, 3e4);                          // 每 30 秒
  return () => clearInterval(e);
}, [k, t, s, B, F]);
```

- 脏标记 `Je.current` 在**标题 onChange**（`vt`）、**正文 onChange**（`gt`）、**OCR 写入正文后**置 `true`
- 所以：只打开页面不输入 → 不会自动保存，也就没有 `writingTime` 记录

### 2.6 保存 / 提交（三处同值）

```js
// 手动保存 saveTask
writingTime: Math.max(1, Math.floor(ae / 60))

// 提交时若还没有 taskStudentId，先 saveTask（同上）
// 再 submitTask
writingTime: Math.max(1, Math.floor(ae / 60))
```

- 单位分钟，**最小 1 分钟**（写 10 秒也会报 1 分钟）
- 教师端表格「写作用时」直接展示这个字段（`render: e => e + "分钟"`）

## 3. 实测记录

环境：Chrome 158.0.8127.108，CDP `--remote-debugging-port=9222`。

### 实验 A：是否每秒自增

| 时刻 | 页面显示 | React state 里的秒数 | 墙钟间隔 |
| --- | --- | --- | --- |
| t0 | `00:00:44` | 44 | — |
| t1 | `00:00:50` | 50 | 6.17 s |

→ 每秒 +1，与墙钟一致。

### 实验 B：页面冻结 20 秒

用 CDP `Page.setWebLifecycleState({state:"frozen"})` 冻结 20 秒后恢复：

```json
{ "before": "00:01:36", "after": "00:01:37",
  "timerDeltaSec": 1, "wallClockSec": 22, "lostSec": 21 }
```

→ 墙钟走了 22 秒，计时器只走 1 秒。**证明它不依赖真实时间，只依赖页面内定时器是否被执行。**

### 实验 C：刷新页面

```
before reload: 00:02:17
after  reload: 00:00:08   （含页面加载耗时约 8s）
after   +4s  : 00:00:12
```

→ 刷新归零，重新从 0 开始累加（该任务没有 `writingTime` 记录）。

### 实验 D：格式化边界

`te()` 用 `Math.floor` 分位，超过 99 小时不会截断（`String(Math.floor(e/3600))` 未 `%24`），即不会按天回绕。

## 4. 边界与影响

1. **页面被节流就漏计**：浏览器对后台标签页的定时器有节流（Chrome 后台约 1 次/分钟，长时间隐藏更严格），页面被冻结（如系统休眠、内存回收、`frozen` 生命周期）时 `setInterval` 完全停止。→ 教师端看到的用时可能**明显少于**真实写作时长。
2. **切走标签页不会暂停显示**，但累计会变慢；回到前台后不会补上缺失的秒数（无墙钟校准）。
3. **数值完全由客户端决定**：`ae` 是普通 React state，`writingTime` 在保存/提交时由它换算，服务端只落库不校验。任何能影响页面内存或请求体的手段都能改变这个数字。
4. **最小 1 分钟**：`Math.max(1, …)` 让「秒开秒交」在教师端显示为 1 分钟，不会露馅为 0。
5. **自动保存不刷新用时**：长时间只靠自动保存的草稿，`writingTime` 停留在上一次手动保存/提交的值；但刷新后又会按这个旧值续计。

## 5. 复现方法

```js
// 读当前计时（页面上下文）
(document.body.innerText.match(/已用\s*([0-9:]+)/) || [])[1]

// 读 React 里的秒数（写作页 textarea 的 fiber 上溯）
const ta = document.querySelector('textarea[placeholder*="撰写"]');
let f = ta[Object.keys(ta).find(k => k.startsWith('__reactFiber$'))], out = [];
while (f) { let h = f.memoizedState, i = 0;
  while (h) { if (typeof h.memoizedState === 'number') out.push(h.memoizedState); h = h.next; i++; }
  f = f.return; }
// out 中与页面显示秒数一致的那个就是 ae
```

冻结实验：

```js
await send('Page.setWebLifecycleState', { state: 'frozen' });
// 等待 N 秒
await send('Page.setWebLifecycleState', { state: 'active' });
```

## 6. 与本仓库脚本的关系

`iwrite-paste-unlock-pro.user.js` **v2.1.0 起提供可选的用时改写**，实现分两层：

1. **显示层 / state 层**（点「应用」时生效）
   从编辑器元素的 React fiber 上溯，找到「数字型 `memoizedState` 且带 `queue.dispatch`」的 hook——即 `ae`——直接调用 `dispatch(总秒数)`。站点页脚与面板的「已用」立刻跳到目标值，随后 `setInterval` 继续正常 +1。

2. **请求层**（勾选「提交时锁定为此用时」时生效）
   包装 `window.fetch` 与 `XMLHttpRequest.prototype.send`，只处理 body 为字符串且包含 `writingTime` 的请求，把 `"writingTime":N` 的 N 替换为 `max(1, floor(设定秒数 / 60))`。这一层用于兜底：组件重新挂载时会用服务端 `writingTime` 重新初始化 `ae`，仅改 state 会被覆盖。

实测（2026-12-11，`TASK_ID` 对应的一次写作任务）：

```
设定 1:23:45  → 页面「已用」01:23:45，fiber state = 5025
+3 秒后       → 01:23:48（继续正常计时）
```

注意：**「应用」只改起点，计时会继续走**；需要提交值精确等于设定值时，请同时勾选「提交时锁定为此用时」。

## 7. 提交闭环实测：服务端到底存了什么

> 说明：以下为一次真实完整写作并提交的抓包结果。所有账号、学生任务、任务编号均已替换为占位符（`STUDENT_UID` / `STUDENT_TASK_ID` / `TASK_ID`），时间点用相对值表示。

准备：正文 154 词（题目要求 120–180 词），通过控制面板把用时设为 `00:41:00`，然后正常点「提交」。

抓到的请求 / 响应：

```
POST /api/studenttask/saveTask
  ...&words=154&writingTime=41&savePattern=0
← {"code":200,"msg":"ok","data":{"taskStudentId":STUDENT_TASK_ID,
   "classId":null,"taskId":TASK_ID,"startTime":<T+8m25s>,"writingTime":41},"success":true}

POST /api/studenttask/submitTask
  ...&words=154&writingTime=41&savePattern=0
← {"code":200,"msg":"ok","data":null,"success":true}
```

提交后回读该学生任务记录：

```
writingTime : 41
createTime  : T+0         （首次保存时创建该记录）
startTime   : T+8m25s     （最后一次保存/提交时刻）
submitTime  : T+8m26s
words       : 154
```

| 项目 | 值 |
| --- | --- |
| 服务端存储的 `writingTime` | **41 分钟** |
| 服务端自己记录的时间线 `createTime → submitTime` | **8 分 26 秒** |
| 两者差值 | 32 分钟，系统不校验、不纠正 |

**这是决定性证据**：如果后端有独立计时器，它会算出 8 分钟，至少会和 41 冲突或被覆盖；实际上它原样存了 41，说明「写作用时」只有前端一个来源。

补充确认：

- `startTime` 每次保存都被刷新，本次与 `submitTime` 仅差 1 秒 → 它是「最后活动时间」，不是写作开始时间，无法用于计算时长
- `submitTask` 响应 `data: null`，不回传任何时长字段
- 展示层：教师批改表格 `{ title: "写作用时", dataIndex: "writingTime" }`；学生报告页直接渲染 `writingTime`

## 8. 后台标签页 / 页面冻结对计时的影响

站点没有 `visibilitychange` 监听，也没有 `document.hidden` 判断，计时器只是 `setInterval(…, 1000)`。所以「切到后台就暂停」完全是浏览器行为，不是站点主动暂停。

实测三种状态：

| 场景 | 墙钟经过 | 计时器增量 | 丢失 |
| --- | --- | --- | --- |
| 切到其他标签页（隐藏约 100 秒） | 103 s | +48 s | **−55 s** |
| CDP 强制冻结页面 20 秒 | 22 s | +1 s | **−21 s** |
| 前台正常操作 | 6.17 s | +6 s | 0 |

Chrome 对隐藏页面的分层节流：

1. 隐藏 < 5 分钟：定时器被限制到约 1 次/秒甚至更低，实测已明显变慢
2. 隐藏 > 5 分钟：降至约 1 次/分钟（intensive throttling）
3. 更久，或被「内存节省程序 / Tab Freeze」回收，或系统休眠：JS 完全停止
4. 回到前台**不补算**——计时器是累加计数，不是墙上时钟差值

因此这个计时器天然不准：真实写作 40 分钟，中间切几次后台，它可能只记 20 分钟。

## 9. 最终结论

```
前端 setInterval 累加秒数  →  提交时 ÷60 取整  →  writingTime 字段
        ↑ 会被浏览器节流降频                    ↓
                                    服务端原样落库 → 教师端 / 报告页直接显示
```

- 没有任何服务端计时器、没有心跳、没有二次校验
- 后台看到的「写作用时」100% 等于提交请求里的 `writingTime`
- 唯一由服务端掌握的时间是 `startTime`（最后活动）与 `submitTime`（提交时刻），二者只用于记录，不参与时长计算