# 亿阅 · Yiyue Reader

一个**纯本地**的移动端阅读器。整个应用就是一个 HTML 文件——没有后端、不发任何网络请求、不引第三方库，断网也能用。

支持 TXT / Markdown / DOCX / EPUB / RTF / HTML 等常见文本格式，附带简体↔繁体转换。

<table>
<tr>
<td><img src="docs/01-shelf.png" width="220" alt="书架"></td>
<td><img src="docs/02-read-light.png" width="220" alt="浅色阅读"></td>
<td><img src="docs/03-read-dark.png" width="220" alt="深色阅读"></td>
<td><img src="docs/04-settings.png" width="220" alt="阅读设置"></td>
</tr>
</table>

## 特性

**格式支持**（均在浏览器内本地解析，不经过服务器）

| 格式 | 说明 |
| --- | --- |
| `.txt` | 自动识别 UTF-8 / GBK / GB18030 / Big5 / UTF-16；识别「第X章 / Chapter N / 序章 / 楔子 / 番外」自动切章 |
| `.md` | 标题、表格、代码块、引用、有序/无序列表、粗斜体删除线、链接与图片 |
| `.docx` | 解压 OOXML，保留标题层级、表格、内联图片、粗体/斜体 |
| `.epub` | 按 spine 顺序合并章节，包内图片转 base64 内联 |
| `.rtf` `.html` `.csv` `.json` `.log` | 提取纯文本或清洗后渲染 |

**阅读功能**

- 目录自动识别，当前章节高亮
- 全文搜索，命中高亮并支持上下跳转
- 书签（带文字摘录）
- 字号 / 行距 / 边距 / 字体（宋·黑·楷）可调
- 浅色 / 深色两套主题，界面为纯中性灰阶
- 自定义背景图（可调遮罩浓度，保证正文可读）
- **简体 ↔ 繁体互译**：整本即时转换，不改动原文件
- 阅读进度自动保存，下次打开回到原处
- 点击屏幕左右两侧翻页，点击中间呼出菜单
- **长按选段**：在正文长按选中一个段落，浮动条只有「复制」和「全选」两个动作；「全选」按 段 → 章 → 全书 逐级扩大。原生浏览器选择菜单已全局禁用，只在阅读区内响应

**隐私**

- **无痕阅读**：首页或阅读菜单里开启。开启后导入的书只存在于内存，退出即清空；打开书架里已有的书会把它转为临时书，读完不留痕迹（进度、书签都不写盘）
- **私密空间**：长按首页「亿阅」标题唤出入口，首次使用设置密码。空间内的书不会出现在书架，只有在密码验证后才可见
- 应用**不接受**外部「用亿阅打开」的调用，只能从应用内导入

> 私密空间是把书标记后从书架过滤，并**不加密**库内数据。它防的是"别人拿起手机随手翻"，不是取证级攻击。真要防止物理接触设备后的读取，目前还没有做到。

## 下载

- **Android**：[`dist/yiyue-v1.2.apk`](dist/yiyue-v1.2.apk)（约 101 KB，Android 6.0+，调试签名）
- **网页版**：直接用浏览器打开 [`index.html`](index.html)，或部署到任意静态托管

## 技术要点

**docx / epub 是 ZIP 包**，解压用浏览器原生的 `DecompressionStream('deflate-raw')`，不引入 JSZip 之类的库，所以整份应用只有一个文件、可离线运行。

```js
const stream = new Blob([rawBytes]).stream()
  .pipeThrough(new DecompressionStream("deflate-raw"));
const unzipped = new Uint8Array(await new Response(stream).arrayBuffer());
```

**书籍存储**走 IndexedDB（存解析后的 HTML），阅读进度与设置走 localStorage。IndexedDB 不可用时自动降级到内存并提示，不会静默失败。

**简繁转换**在渲染层进行：逐文本节点转换，跨标签的词也能匹配，代码块跳过不转；原文始终保留在 `book.html` 里，切换字形只是重新渲染。

**Android 外壳**（`android/` 目录）是手写的 WebView 壳，不走 `file://`，而是用 `shouldInterceptRequest` 把 `https://appassets.localhost` 映射到 assets——这样页面才有正常的 origin，IndexedDB 才能持久化。

## 从源码构建 APK

需要 JDK 17、Android build-tools、platform android.jar（不依赖 Gradle）。

```bash
bash android/build.sh
```

脚本依次执行 `aapt2 compile` → `aapt2 link`（含 assets）→ `javac` → `d8` → 塞入 `classes.dex` → `zipalign` → `apksigner`。

## 已知限制

- 简繁转换基于字表 + 歧义词组表，极少数人名、专有名词仍可能转换不当
- EPUB 只取文字与图片，不保留原书排版样式
- APK 使用调试签名，仅供自行安装；若要上架应用商店需换成正式证书

## 许可

代码以 [MIT](LICENSE) 许可发布。

简繁转换的字典数据派生自 [OpenCC](https://github.com/BYVoid/OpenCC)（Apache License 2.0），已按该许可要求保留出处。
