# Stripe 支付配置说明

本项目预留了 Stripe 支付相关配置，用于会员购买或额度升级等场景。没有接入支付时，可以先保持为空，不影响基础文章创作流程。

## 配置位置

本地开发请在 `src/main/resources/application-local.yml` 中配置：

```yaml
stripe:
  api-key: sk_test_xxx
  webhook-secret: whsec_xxx
  success-url: http://localhost:5173/vip?success=true
  cancel-url: http://localhost:5173/vip?cancelled=true
```

`application-local.yml` 已加入 `.gitignore`，不要把真实密钥提交到 GitHub。

## 测试建议

- 本地开发优先使用 Stripe 测试模式密钥。
- Webhook 密钥只在需要接收支付回调时填写。
- 生产环境建议通过环境变量注入密钥，不要写死在公开配置文件中。