# Tells 识微 - Vercel 部署指南

## 项目结构
- index.html：前端页面（已接入 DeepSeek-V3）
- api/analyze.js：DeepSeek API 后端代理

## 部署步骤

1. 把本项目文件上传到 GitHub 仓库（新建仓库 → 上传文件）
2. 打开 vercel.com → Add New Project → Import Git Repository
3. 选择本仓库 → Deploy
4. 部署完成后，进入 Project Settings → Environment Variables
5. 添加变量：
   - Name: DEEPSEEK_API_KEY
   - Value: 你的 DeepSeek API Key（从 platform.deepseek.com 获取）
6. 点击 Redeploy（重新部署）
7. 访问生成的 .vercel.app 网址测试

## 费用参考
- DeepSeek-V3（deepseek-chat）：输入 ¥2/百万 tokens，输出 ¥8/百万 tokens
- 一次分析约 500-2000 tokens，成本约 ¥0.001-0.02/次
