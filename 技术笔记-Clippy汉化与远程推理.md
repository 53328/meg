---
title: Clippy 汉化与远程推理改造经验
tags: [技术, Electron, 逆向, i18n, LLM]
created: 2026-11-09
---

# Clippy 汉化与远程推理改造经验

## 一、项目背景
- 应用：`E:\Clippy-win32-x64-0.4.3`（Electron 桌面助手，v0.4.3）
- 用户目标：①汉化界面 ②接入远程 API（原仅支持本地 GGUF 模型）
- 改造方式：直接改 `app.asar`（无需源码编译）

## 二、核心架构（逆向结论）

| 层 | 组件 | 说明 |
|---|---|---|
| 推理引擎 | `@electron/llm` v1.1.1 | Electron 官方 LLM 库，依赖 node-llama-cpp |
| 底层 | `node-llama-cpp` 3.7.0 | 纯本地 GGUF 推理，无远程 provider |
| 渲染端入口 | `window.electronAi` | 提供 `create/destroy/abortRequest/promptStreaming` |
| 推理调用 | `promptStreaming(prompt,{requestUUID})` | 返回 AsyncIterable，`for await` 流式收 token |
| 窗口架构 | **双窗口** | 主窗口(index.html) + **Chat 子窗口(about:blank)**，React portal 移植 `.clippy` 节点 |

## 三、问题 1：应用打不开（asar 完整性校验）

### 根因
`Clippy.exe` 启用 `EnableEmbeddedAsarIntegrityValidation` fuse=1，内嵌原始 app.asar 的 SHA-256。重打包 app.asar 后哈希不匹配 → 启动即崩：
```
FATAL:asar_util.cc(144)] Integrity check failed for asar archive
```

### 解决
用 `@electron/fuses` 翻转 fuse：
```bash
flipFuses('./Clippy.exe', {EnableEmbeddedAsarIntegrityValidation: false})
```
- fuse 翻转为 0 后应用可启动
- 副作用：exe 签名变 `HashMismatch`（本机无 signtool，未重新签名，首次启动可能弹 SmartScreen"更多信息→仍要运行"）

## 四、问题 2：界面仍英文（i18n 注入位置错）

### 根因
i18n 脚本加在主窗口 `index.html`，但**实际聊天 UI 在 Chat 子窗口**（`window.open("")` 创建 about:blank，React `createPortal` 把 `.clippy` 节点 `ma` 移植过去）。子窗口没有 i18n 脚本 → 永远英文。

### 解决
在渲染 bundle（`assets/index-o2_h6TF2.js`）里，向 **Chat 子窗口** 注入 i18n：
- 注入点：`s.body.appendChild(ma)}`（`s` = 子窗口 document，`ma` = 移植的节点）
- 注入内容：`DICT` 英→中字典 + `tr()` 翻译函数 + `MutationObserver`（监听 React 动态渲染的文本节点）
- **注意**：`s.head` 在 about:blank 可能为 null，用 `s.body.appendChild`
- **语法陷阱**：注入必须放在**块内语句位置**（`appendChild(ma)` 后、`}` 前），否则破坏 `if/else`/三元表达式 → `Unexpected token 'else'`/`';'`

## 五、问题 3：接入远程 API（P2）

### 现状
`@electron/llm` v1.1.1 **只支持本地 GGUF**（`language-model.js` 里只有 `llama/Llama/session`，无 openai/baseURL/provider）。

### 解决：劫持 `window.electronAi`
1. 改渲染 bundle：`const Io=window.electronAi` → `Io=window.__clippyRemoteAi`
2. 改推理调用：`window.electronAi.promptStreaming` → `window.__clippyRemoteAi.promptStreaming`
3. 注入 `window.__clippyRemoteAi` 自定义对象：
   - `create/destroy`：空操作（成功即返回）
   - `promptStreaming(prompt,{requestUUID})`：`fetch(baseURL + '/chat/completions', {stream:true})` 解析 SSE，`yield` 每个 `delta.content`
   - `abortRequest`：AbortController
4. 端点配置（localStorage 可选覆盖，默认硬编码）：
   - `clippy_api_base` = `http://20.46.127.11:4141/v1`（copilot-api）
   - `clippy_api_model` = `gpt-4.1`
   - `clippy_api_key` = `''`

### 关键：解锁发送按钮（模型就绪门控）
渲染端 `useEffect` 要求 `S[selectedModel].downloaded === true` 才 `Io.create`。而主进程 `getIsModelDownloaded(t){return os(t) && !downloading}`，其中 `os(t)=fs.existsSync(modelPath)`——**检查 GGUF 文件是否存在**。

解锁三件套：
1. `config.json`：模型 `downloaded:true`
2. `models/gemma-3-1b-it-Q4_K_M.gguf`：创建**空占位文件**（0字节，骗过 existsSync）
3. `debug.json`：`simulateDownload:false`（避免触发 MockDownloadItem 覆盖状态）

## 六、下次启动需要重配吗？—— **不需要**

所有改动都是**文件级持久**的：

| 改动 | 存储位置 | 持久性 |
|---|---|---|
| 劫持远程推理代码 | `app.asar` 内 bundle | ✅ 持久 |
| 默认端点/模型 | bundle 硬编码 | ✅ 持久 |
| 端点覆盖（可选） | `localStorage` | ✅ 持久 |
| 模型 `downloaded:true` | `config.json` | ✅ 持久 |
| 占位 GGUF 文件 | `models/` 目录 | ✅ 持久 |

**结论**：直接双击 `Clippy.exe` 即可，**无需重配**。仅当想换端点/模型时，才需在 DevTools 设 `localStorage` 或在 bundle 里改默认值。

## 七、回滚点（保留文件）

| 文件 | 说明 |
|---|---|
| `Clippy.exe.bak` | 翻转 fuse 前原始 exe |
| `resources/app.asar.bak` | 原始英文版 |
| `resources/app.asar.prev5` | 含 i18n 无远程劫持版本 |
| `_extracted/.../index-o2_h6TF2.js.bak` | 原始渲染 bundle |

## 八、待清理文件（已清理或可删）
- `D:\Hermeswork\clippy_i18n_inject.js`、`clippy_remote_ai.js`、`do_inject*.js`、`do_repack.js`、`cdp_*.js`、`ds_share_dialog.txt`
- `E:\Clippy-win32-x64-0.4.3\_do_repack.js`、`_syntax_check*`、`_debug_asar.js`、`_repack.js`、`_patch_css.js`、`_verify_*.js`、`_inspect_header*.js`、`_check_unpacked.js`

## 九、经验教训
1. **Electron 改包前先检查 fuse**：`EnableEmbeddedAsarIntegrityValidation` 默认=1，改 asar 必崩，须先 flipFuses
2. **双窗口应用**：React portal 移植节点到 `window.open("")` 子窗口时，注入脚本必须作用于**子窗口**，主窗口脚本无效
3. **注入 JS 的语法陷阱**：注入点必须选**块内语句位置**，避免破坏 `if/else`、三元、逗号表达式；用 `node --experimental-vm-modules` + `vm.SourceTextModule` 做 ESM 语法校验
4. **@electron/llm 无远程 provider**：只支持本地 GGUF，接远程 API 需劫持 `window.electronAi`
5. **模型就绪门控**：`downloaded` 由 `fs.existsSync(modelPath)` 派生，空占位文件可骗过
