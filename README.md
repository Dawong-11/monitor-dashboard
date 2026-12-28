# 京准通三时段盯盘 · 巡检看板

- 线上地址：https://monitor-dashboard-5b2.pages.dev/ （Cloudflare Pages 项目 `monitor-dashboard`，连接本仓库 `main` 自动部署；根路径跳转 `monitor.html`）
- 用途：京东投放盯盘诊断 Agent（LC-7006）的巡检看板。
- 发布：由「京准通投放盯盘」Skill / `C:\Users\Wy_11\Documents\京准通看板\tools\monitor_dashboard_publish.mjs` 发布到本独立仓库（仅增量提交 `monitor.html`）。
- 独立性：本仓库与 Cloudflare Pages 项目仅服务盯盘诊断看板，不再写入 `Dawong-11/jzt-dashboard`，不与 jzt-dashboard / agent-monitor 混用。
- 页面 `noindex,nofollow`，不含预算/费用/GMV/ROI 等敏感原始数字。
