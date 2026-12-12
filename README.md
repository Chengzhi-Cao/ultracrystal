# UltraCrystal

水晶 / 宝石电商独立站。基于 `ultracheng` 参考站改造，保留完整电商功能（首页、商品、筛选搜索、购物车、多币种/多语言、产品详情、OceanPayment 信用卡支付、支付成功/失败页、隐私/退货/配送/条款/知识产权页面与支付回调云函数），并将品牌、文案、产品与图片替换为水晶主题，配色采用冰蓝青色系（teal / ice blue）。

## 本地预览
```bash
python -m http.server 8080
```
访问 http://localhost:8080

## 部署
静态站点 + Netlify Functions，可直接部署到 Netlify（`netlify.toml` 与 `_redirects` 已配置）。

## 上线前必改
1. `index.html` 中 OceanPayment 的 `account`、`terminal`、`key`、`secureCode` 沿用参考站，必须替换为本项目自己的商户账号。
2. 联系方式（邮箱 / 电话）、域名 `ultracrystal.com`、版权年份按实际情况确认。
