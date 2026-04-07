# 我的简历网站

一个纯静态的个人简历页面，保留网页展示效果，并支持通过浏览器原生打印导出为可选中、可搜索、可点击链接的 PDF。

## 仓库结构

```text
.
├─ assets/
│  └─ images/
│     └─ CST.jpg
├─ index.html
├─ README.md
└─ .gitignore
```

本地保留但不再上传的内容：

- `.vscode/`
- `简历模板/`

## 本地启动

推荐使用本地 HTTP 服务访问，不要直接双击打开 HTML 文件。

### 方式一：Python

```powershell
cd "D:\桌面\文件\简历"
python -m http.server 8000
```

然后在浏览器打开：

- `http://localhost:8000/`

### 方式二：VS Code Live Server

如果你本地装了 Live Server，也可以直接对 `index.html` 启动本地预览。

## 导出 PDF

1. 在浏览器中打开页面。
2. 点击左侧的 `打印 / 导出 PDF` 按钮。
3. 在浏览器打印预览中选择 `另存为 PDF`。
4. 建议保持：
   - 纸张：`A4`
   - 方向：`纵向`
   - 边距：`默认`
   - 背景图形：开启

## 特性说明

- 网页端保留视觉展示效果。
- PDF 导出使用浏览器原生打印链路，不是网页截图。
- 导出的 PDF 文本可复制、可搜索。
- 邮箱和 GitHub 链接在 PDF 中可点击。
