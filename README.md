# openclaw-weixin-fix

用于保存 `openclaw-weixin` 文件发送 `context_token` 大小写归一化修复方案。

## 背景
当微信用户 ID 存在大小写混合场景时，插件在查找 `context_token` 时如果直接按原字符串匹配，可能导致找不到对应 token，最终出现文件发送失败。

## 本仓库包含
- `patches/openclaw-weixin-fix.patch`：可应用的补丁文件
- `PR-openclaw-weixin-fix.md`：修复说明与 PR 草稿
- `TODO.md`：后续整理计划

## 修复思路
1. 在 `src/messaging/inbound.ts` 中，存储和查找用户 ID 时统一转小写
2. 在 `src/messaging/send.ts` 中，发送文件时按小写用户 ID 查找 `context_token`
3. 在 `src/messaging/inbound.test.ts` 中补充混合大小写用户 ID 的回归测试

## 适用价值
- 适合后续继续整理成正式 PR
- 也适合留作本地修复档案，避免重复排查

## 建议使用流程
1. 在目标源码仓库新建分支
2. 应用补丁并检查冲突
3. 跑相关测试
4. 再整理正式 PR 文案

## 使用
在目标源码仓库中应用补丁，例如：

```bash
git apply patches/openclaw-weixin-fix.patch
```

如果应用失败，通常说明上游源码版本与补丁生成时不一致，需要先手动对齐相关文件。
