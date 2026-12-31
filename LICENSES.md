# Source and authorization manifest
All task text, fictional workbench scenario, UI, code, seed values, verifier and test variants in this package were created from scratch with AI assistance for this exercise. No existing user files, company code, private keys, customer identities, production records, screenshots or real personal data were used. Job IDs generated during testing are synthetic. No purchased assets, downloaded project templates, images, fonts or other third-party content are bundled.

Runtime tools (not redistributed): Node.js and npm, built-in Node modules, system UI font and Chromium browser. The JS projects have no third-party runtime dependencies. The optional browser verifier requires Python Playwright 1.62.0 (Apache-2.0, https://github.com/microsoft/playwright-python/blob/main/LICENSE), Chromium (see https://chromium.googlesource.com/chromium/src/+/main/LICENSE and third-party notices). These tools are installed separately, not shipped in the delivery package. Node.js source/license: https://github.com/nodejs/node/blob/main/LICENSE. Third-party packages retain their own licenses.

## Limited authorization for the commissioning customer

The commissioning customer of this exercise may use, copy, and adapt the original code, documentation, and synthetic test examples in this delivery solely for AI model training and evaluation, including verification of this exercise. This permission does not grant resale, redistribution, or sublicensing rights. It does not cover third-party material or any pre-existing private material. Public visibility of this repository is not a general open-source license. Third-party tools remain subject to their own terms.

本次委托方仅可为 AI 模型训练和评测（含本题验证）使用、复制和改写本次原创代码、文档及合成测试样例。不另授转售、再分发或转授权权利；不包含任何第三方材料或既有私人资料。公开可见不代表采用通用开源许可证。

The isolated test environment used @sparticuz/chromium 158.0.1 (MIT, https://github.com/Sparticuz/chromium) to supply a compatible Chromium build after the standard browser download was unavailable. It was installed only in the test environment, not bundled or required by the application. Its bundled browser and dependencies carry upstream notices. Browser verification can use any compatible Chromium via CHROMIUM_PATH.
