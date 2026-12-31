# Serverless 接口联调：异步报告生成与重试

本题从零构建了一个使用虚构数据的报告工作台。在保留历史查询的基础上，完成异步任务、幂等提交、进度轮询、故障重试与重复消费保护。采用本地 Node.js 适配器模拟 API Gateway 与队列事件，无需云账号。

**[下载完整工程 ZIP](serverless-report-training.zip)** · [任务与验收映射](task.md) · [在线浏览源码](SOURCE.md) · [验证报告](RESULTS.md) · [命令输出](TEST-LOGS.md)

## 快速复现

在仓库根目录执行下列命令。请解压仓库内的项目 ZIP；网页源码预览不是工作目录。ZIP 保留全部 63 个文件的目录结构，含 starter、reference、alternate、verifier、evidence 和 review。

```sh
sha256sum -c SHA256SUMS
unzip serverless-report-training.zip
cd serverless-report-training
sha256sum -c MANIFEST.sha256
node verifier/verify.mjs reference
node verifier/verify.mjs alternate
node verifier/mutations.mjs reference
```

macOS 可用 `shasum -a 256 -c` 替换 `sha256sum -c`。在解压后的工程内运行 `cd reference && npm start`，访问 http://127.0.0.1:4173 。Node.js 22+，无第三方 npm 运行时依赖。浏览器验证另需 Python、Playwright 和 Chromium，见包内 README.md。

## 验证状态

参考解和替代解各通过函数调用 1 项、HTTP 13 项、浏览器 7 项。4 个故障变体均被拒绝，起始工程未通过完整验证，符合预期。自动化测试不代表人工审核通过，**[独立工程师复核仍待完成](independent-review.md)**。

[参考解截图](reference-ui.png) · [替代解截图](alternate-ui.png) · [来源和限定用途授权](LICENSES.md)

## English

The [project archive](serverless-report-training.zip) contains the runnable starter, two working implementations, behavioral verifier, test evidence, review checklist and provenance. Extract it before running the commands above. Synthetic data only; no real cloud deployment. Automated tests passed for both solutions; independent engineer review remains pending. See LICENSES.md for the limited customer grant.
