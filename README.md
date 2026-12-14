# 采购工作周报静态网页包

主页名称已改为 **采购工作周报**，与月报完全分离，不修改已有月报文件。

## 目录结构

```text
weekly-report/
├── README.md
├── index.html                 # 周报主页
├── latest/
│   └── index.html             # 最新一期周报
└── 2026-12-07_12-13/
    └── index.html             # 2026.12.07–12.13 归档
```

## 主页名称

- 页面标题：`采购工作周报 2026.12.07-12.13`
- 导航品牌：`采购工作周报`
- 报告标题：`采购工作周报 2026.12.07–12.13`

## 上传 GitHub

### 如果是新仓库

1. 新建仓库，例如：
   ```text
   weekly-report
   ```
2. 将本目录内容上传到仓库根目录。
3. 启用 GitHub Pages。
4. 主页地址示例：
   ```text
   https://你的用户名.github.io/weekly-report/
   ```

### 如果加入已有仓库

只新增 `weekly-report/` 目录，不要覆盖 `monthly-report/`：

```text
已有仓库/
├── monthly-report/     # 保持不变
└── weekly-report/      # 新增周报
```

主页地址示例：

```text
https://你的用户名.github.io/仓库名/weekly-report/
https://你的用户名.github.io/仓库名/weekly-report/latest/
```

## 飞书入口

建议在飞书中固定使用：

```text
https://你的域名/weekly-report/latest/
```

每周只需更新 `latest/index.html`，飞书链接不用修改。

## 每周更新流程

1. 复制上一期目录为新目录，例如：
   ```text
   2026-12-07_12-13/
   ```
2. 修改标题、统计区间、统计日和全部数据。
3. 用新文件覆盖：
   ```text
   index.html
   latest/index.html
   ```
4. 上传 GitHub。
5. 强制刷新主页和 `/latest/`。
6. 检查飞书卡片标题。

## 报告功能

- 顶部章节导航
- 近四周金额趋势图
- TOP 5 / 全部项目切换
- 批次、物流、风险、计划标签切换
- 异常明细与工作日志折叠
- 响应式布局
- 导出 PDF 按钮
