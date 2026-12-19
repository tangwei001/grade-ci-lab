# 成绩判定接口实验项目

配合《持续集成与持续交付实验教程》使用。本实验在 Windows 11 本机执行；Jenkinsfile 保留 `isUnix()` 判断以兼容 Linux 与 Windows，Windows 上走 `bat` 调用 `npm.cmd` 分支，其余脚本保持不变。

- 开发服务：`npm start`，监听 127.0.0.1:3000
- 测试环境：`npm run staging`，监听 127.0.0.1:3100
- 本地 Newman：`npm run test:api`
- 构建与制品测试：`npm run build`、`npm test`
- 发布：`npm run deploy`
