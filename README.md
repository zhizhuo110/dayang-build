# dayang-build

构建壳。**这里除了 `.github/workflows/ios-build.yml` 什么都没有。**

源码在私有库，用一条只读 deploy key 检到 macOS runner 上，
`xcodegen generate` → 无签名 archive → 未签名 ipa → artifact，编完 `rm -rf src`。

- 壳里不放凭据：所有值走仓库 Secrets，加密存放，不写进文件、不进日志
- `guard` job 会拒绝任何非 workflow 文件，也会拒绝明文 key
- 不要在这个仓库放源码、放 token、放截图

产物：Actions → ios-build → Artifacts → `xiaban-unsigned-ipa`。
