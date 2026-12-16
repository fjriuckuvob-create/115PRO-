# 115PRO 影视墙扩展插件与自建 Workers 加速指南

为保持 115PRO 主客户端精简，成人影视与 FC2 刮削能力以**独立扩展插件**形式提供，按需导入即可在影视墙中启用。

<p align="center">
  <img width="749" height="262" alt="image" src="https://github.com/user-attachments/assets/ff2e1eba-5b75-4ed4-acaf-cc1d9e497721" />

  <img width="540" height="363" alt="扩展插件弹窗" src="https://github.com/user-attachments/assets/220df540-0754-4911-9e6d-966e7c95da31" />
  <img width="1580" height="1030" alt="image" src="https://github.com/user-attachments/assets/5094460a-3ca9-4169-bd06-163ac4e85341" />
  <img width="1562" height="1020" alt="image" src="https://github.com/user-attachments/assets/18fe380d-9bc5-4b2a-8dd2-e72f7a0c466a" />

</p>

---

## 1. 扩展插件说明

| 插件名称 | 文件名 | 适用范围 |
|---|---|---|
| **成人影视刮削插件** | `adult-scraper-plugin.zip` | 支持有码、无码、素人、欧美、国产、里番等番号识别与多站源刮削 |
| **FC2 刮削插件** | `fc2-scraper-plugin.zip` | 支持 `FC2-PPV-xxxxxx` 识别与多站源刮削，自动筛选有效剧照作为封面 |

### 导入与卸载

1. 打开客户端 **「影视墙」** → 点击右上角 **「扩展插件」**。
2. 选择本地的 `.zip`（或 `.json`）插件包导入即可启用。
3. **卸载说明**：卸载时会弹出二次确认；卸载后**已刮削的影库与剧照会完整保留**，仅隐藏对应入口并停用后台刮削任务。

---

## 2. 网络请求策略（本地直连优先 + Workers 备用）

所有 TMDB、成人与 FC2 刮削请求均采用 **「本地直连优先，失败自动回退 Workers」** 策略：

- **TMDB**：优先直连官方/内置接口，超时或连接失败时自动回退至 `<Workers域名>/tmdb/3`。
- **成人 / FC2**：优先直连目标站点，失败或被拦截时自动回退至插件配置中的 Workers 加速地址。

---
