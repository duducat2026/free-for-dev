# vendor 本地化依赖清单

站点运行时依赖已全部本地化，不再请求 jsDelivr / Google Fonts，避免外部 CDN
不可达或慢速导致的白屏/持续 Loading。升级时重新下载对应版本并保留下方记录的本地化改动。

| 文件 | 来源 | 锁定版本 |
|---|---|---|
| docsify.min.js | cdn.jsdelivr.net/npm/docsify@4.13.1/lib/docsify.min.js | 4.13.1 |
| search.min.js | cdn.jsdelivr.net/npm/docsify@4.13.1/lib/plugins/search.min.js | 4.13.1 |
| vue.css | cdn.jsdelivr.net/npm/docsify@4.13.1/themes/vue.css | 4.13.1 |
| index.min.js | cdn.jsdelivr.net/npm/docsify-darklight-theme@3.2.0/dist/index.min.js | 3.2.0 |
| style.min.css | cdn.jsdelivr.net/npm/docsify-darklight-theme@3.2.0/dist/style.min.css | 3.2.0 |
| icons/moon.svg、icons/sun.svg | docsify-darklight-theme@3.2.0/icons/ | 3.2.0 |
| badge-trackawesomelist.svg | 本地生成（原站 trackawesomelist.com/badge.svg 不可达，shields 风格等效替代） | - |

## 本地化改动（升级后需重做）

1. `style.min.css`、`vue.css`：删除 `@import url("https://fonts.googleapis.com/...")`
   （国内不可达会阻塞渲染；字体回退 darklightTheme.siteFont 配置的系统字体栈）。
2. `index.min.js`：主题切换图标地址由
   `https://cdn.jsdelivr.net/npm/docsify-darklight-theme@latest/icons/` 改为 `icons/`
   （CSS url() 相对路径以样式文件所在目录为基准解析，勿写成 vendor/icons/）。
3. 两份 README 顶部徽章图片改为 `vendor/badge-trackawesomelist.svg`（外链目标保留）。

## 保留的外部请求

- Google Analytics（gtag.js，async 异步加载，不阻塞渲染，无法本地化）。
- docsify 核心内置的 GitHub emoji 图床地址仅在启用 emoji 插件时生效，本站未启用，
  文档中的 emoji 以原生 Unicode 渲染，无外部请求。