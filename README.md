# 单词小岛

静态 HTML / CSS / JavaScript 学习程序，无需注册。使用相对资源路径，可用于 GitHub Pages 子目录。

## 文件
- index.html：现有界面和练习逻辑。
- words.json：207 个内置词条，每个词条包含教材印刷页码和 PDF 页码。
- words.csv：按单元词汇表。

## 使用与保存
选择 Welcome 或 Unit 1–6，再选择翻卡、词义或拼写练习。错词与已练记录使用 localStorage 的 word-island-v1 保存，仅属于当前浏览器。内置词表更新需要重新发布，不会自动同步个人记录。

## GitHub Pages 发布
将本目录文件放入仓库根目录，在仓库 Settings → Pages 中选择 Deploy from a branch，分支 main，目录 / (root)，等待部署完成。需要有效 GitHub 授权。部署后应打开实际 HTTPS 地址检查 words.json、words.csv 以及手机交互。

## 已验证
桌面 Chromium：翻卡、错词保存与移除、选择题反馈、拼写反馈、搜索、单元切换、390px 竖屏布局。未进行安卓真机测试；朗读使用设备 speechSynthesis，声音与离线支持取决于设备。

## 尚未实现
个人词条增删改、CSV 导入、备份恢复、继续未完成进度、阅读背景、夜间模式和字号设置。目前不可将这些功能视为已交付。

## 网址状态
此前 Sites 版本已部署，但用户反馈无法访问。目前 GitHub 本机登录凭据无效，GitHub Pages 尚未实际发布。即使发布到 GitHub Pages，也必须实测用户网络访问，不能保证所有地区网络可达。
