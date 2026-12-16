# 115PRO 影视墙扩展插件与自建 Workers 加速指南

为保持 115PRO 主客户端精简，成人影视与 FC2 刮削能力以**独立扩展插件**形式提供，按需导入即可在影视墙中启用。

<p align="center">
  <img width="749" height="262" alt="image" src="https://github.com/user-attachments/assets/ff2e1eba-5b75-4ed4-acaf-cc1d9e497721" />

  <img width="540" height="363" alt="扩展插件弹窗" src="https://github.com/user-attachments/assets/220df540-0754-4911-9e6d-966e7c95da31" />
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

## 3. 自建 Cloudflare Workers 部署指南

### 部署步骤

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/92f3d4e13b37491dff16e9fafc6ca1c3/workers-and-pages) → 进入 **Workers & Pages** → **Create** → **Create Worker**。
2. 将下方完整代码粘贴到 Worker 编辑器中，点击 **Deploy** 部署。
3. 复制分配到的 Worker 域名（例如 `https://your-worker.workers.dev`），填入客户端 **「影视墙 → 扩展插件」** 的 Workers 加速地址即可。

#### 图文操作参考

<img width="1337" height="278" alt="步骤1：进入 Workers & Pages" src="https://github.com/user-attachments/assets/e10882e2-746f-49fb-a161-b04a6d3f9986" />

<img width="1592" height="154" alt="步骤2：创建 Worker" src="https://github.com/user-attachments/assets/f88122aa-841c-492f-974a-1871333c0fff" />

<img width="1888" height="751" alt="步骤3：粘贴代码" src="https://github.com/user-attachments/assets/32d767af-7776-43d0-9931-e13fbf13f632" />

<img width="1918" height="854" alt="步骤4：部署完成" src="https://github.com/user-attachments/assets/1002e6e2-3ea4-4b87-9a67-27932fe83fac" />

<img width="550" height="384" alt="步骤5：填入客户端 Workers 加速地址" src="https://github.com/user-attachments/assets/662fa55e-a06c-4743-9735-c848b6e2f6c8" />
<img width="540" height="368" alt="image" src="https://github.com/user-attachments/assets/bfaad53c-12dd-46d9-802e-f0a6435e66ac" />

---

### 完整 Workers 代码

```javascript
// 完整路由映射表：前缀 -> 目标上游域名
const ROUTES = {
  // 常用站源 & TMDB
  '/airav': 'https://www.airav.wiki',
  '/avsox': 'https://avsox.click',
  '/javbus': 'https://www.javbus.com',
  '/javdb': 'https://javdb.com',
  '/jav321': 'https://www.jav321.com',
  '/prestige': 'https://www.prestige-av.com',
  '/fc2': 'https://xn--grrk8es6eelga.f04.mp23.top',
  '/myavimg': 'https://myavimg.top',
  '/fc2img': 'https://contents-thumbnail2.fc2.com',
  '/tmdb': 'https://api.themoviedb.org',
  '/tmdbimg': 'https://image.tmdb.org',

  // 扩展站源（有码 / 素人 / FC2 / 无码 / 国产 / 欧美 / 里番）
  '/dmm': 'https://www.dmm.co.jp',
  '/mgstage': 'https://www.mgstage.com',
  '/fc2ppvdb': 'https://fc2ppvdb.com',
  '/freejavbt': 'https://freejavbt.com',
  '/1pondo': 'https://www.1pondo.tv',
  '/caribbeancom': 'https://www.caribbeancom.com',
  '/10musume': 'https://www.10musume.com',
  '/pacopacomama': 'https://www.pacopacomama.com',
  '/muramura': 'https://www.muramura.tv',
  '/h4610': 'https://www.h4610.com',
  '/c0930': 'https://www.c0930.com',
  '/h0930': 'https://www.h0930.com',
  '/heyzo': 'https://www.heyzo.com',
  '/iqqtv': 'https://iqq5.xyz',
  '/theporndb': 'https://api.theporndb.net',
  '/getchu': 'https://www.getchu.com'
};

export default {
  async fetch(request) {
    const url = new URL(request.url);
    const pathname = url.pathname;

    if (request.method === 'OPTIONS') {
      return new Response(null, {
        status: 204,
        headers: {
          'Access-Control-Allow-Origin': '*',
          'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, HEAD, OPTIONS',
          'Access-Control-Allow-Headers': '*',
          'Access-Control-Max-Age': '86400'
        }
      });
    }

    let matchedPrefix = null;
    let targetOrigin = null;

    for (const [prefix, origin] of Object.entries(ROUTES)) {
      if (pathname === prefix || pathname.startsWith(prefix + '/')) {
        matchedPrefix = prefix;
        targetOrigin = origin;
        break;
      }
    }

    if (!matchedPrefix) {
      return new Response('Proxy Ready. Invalid route prefix.', { status: 404 });
    }

    const subPath = pathname.slice(matchedPrefix.length) || '/';
    const targetUrl = new URL(subPath + url.search, targetOrigin);

    const headers = new Headers(request.headers);
    headers.set('Host', targetUrl.host);
    headers.set('Referer', targetOrigin + '/');
    headers.set('Origin', targetOrigin);

    headers.delete('cf-connecting-ip');
    headers.delete('cf-ipcountry');
    headers.delete('cf-ray');
    headers.delete('cf-visitor');
    headers.delete('x-forwarded-for');
    headers.delete('x-real-ip');

    if (!headers.has('User-Agent')) {
      headers.set(
        'User-Agent',
        'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36'
      );
    }

    const proxyRequest = new Request(targetUrl.toString(), {
      method: request.method,
      headers: headers,
      body: ['GET', 'HEAD'].includes(request.method) ? null : request.body,
      redirect: 'follow'
    });

    try {
      const response = await fetch(proxyRequest);
      const resHeaders = new Headers(response.headers);
      resHeaders.set('Access-Control-Allow-Origin', '*');
      resHeaders.delete('Content-Security-Policy');
      resHeaders.delete('X-Frame-Options');

      return new Response(response.body, {
        status: response.status,
        statusText: response.statusText,
        headers: resHeaders
      });
    } catch (err) {
      return new Response(`Upstream Error: ${err.message}`, { status: 502 });
    }
  }
};
```
