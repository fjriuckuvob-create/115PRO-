影视墙扩展插件与自建 Workers 加速指南
1. 扩展插件说明
为115PRO适配 成人影视与FC2 刮削能力以独立扩展插件形式提供。按需导入后即可在影视墙中启用：
<img width="540" height="363" alt="image" src="https://github.com/user-attachments/assets/220df540-0754-4911-9e6d-966e7c95da31" />

成人影视刮削插件：adult-scraper-plugin.zip（支持有码、无码、素人、欧美、国产、里番等番号识别与多站源刮削）
FC2 刮削插件：fc2-scraper-plugin.zip（支持 FC2-PPV-xxxxxx 识别与多站源刮削，自动筛选有效剧照作为封面）
导入与卸载
打开客户端 「影视墙」 → 点击右上角 「扩展插件」。
选择本地的 .zip（或 .json）插件包导入即可启用。
<img width="1335" height="282" alt="image" src="https://github.com/user-attachments/assets/d8dd1570-7079-4a69-b341-1f7658e44500" />

卸载插件时会弹出二次确认；卸载后已刮削的影库与剧照会保留，仅隐藏对应入口与停用后台刮削任务。
2. 网络请求策略（本地直连优先 + Workers 备用）

所有 TMDB、成人与 FC2 刮削请求均采用 「本地直连优先，失败自动回退 Workers」 策略：

TMDB：优先直连 插件提供的接口，超时或连接失败时自动回退至 <Workers域名>/tmdb/3。
成人 / FC2：优先直连目标站点，失败或被拦截时自动回退至插件配置中的 Workers 加速地址。
3. 自建 Cloudflare Workers 部署指南
部署步骤
登录 Cloudflare Dashboard → 进入 Workers & Pages → Create → Create Worker。
将下方完整代码粘贴到 Worker 编辑器中，点击 Deploy 部署。
复制分配到的 Worker 域名（例如 https://your-worker.workers.dev），填入客户端「影视墙 → 扩展插件」的 Workers 加速地址即可。

<img width="1337" height="278" alt="image" src="https://github.com/user-attachments/assets/e10882e2-746f-49fb-a161-b04a6d3f9986" />
<img width="1592" height="154" alt="image" src="https://github.com/user-attachments/assets/f88122aa-841c-492f-974a-1871333c0fff" />
<img width="1888" height="751" alt="image" src="https://github.com/user-attachments/assets/32d767af-7776-43d0-9931-e13fbf13f632" />
<img width="1918" height="854" alt="image" src="https://github.com/user-attachments/assets/1002e6e2-3ea4-4b87-9a67-27932fe83fac" />
<img width="550" height="384" alt="image" src="https://github.com/user-attachments/assets/662fa55e-a06c-4743-9735-c848b6e2f6c8" />


