# 共享包用 `readFileSync(new URL("./data.dat", import.meta.url))` 在 Next.js 服务端打包必炸 500

## 现象

共享包 `packages/shared/registrable-domain.ts` 使用 Node ESM 标准写法读取 vendored Public Suffix List：

```ts
readFileSync(new URL("./public_suffix_list.dat", import.meta.url), "utf8");
```

这套代码在 Vitest、`apps/worker`（tsup/esbuild）和直接运行的 Node 22 脚本里一直完全正常。但当 Next.js API Route（`POST /api/v1/key-contacts/resolve`）开始调用它后，Playwright E2E（`next build && next start`）里所有命中该接口的真实请求 100% 返回 **HTTP 500**。

检查 Next.js 服务端打包产物，发现打包器把 `new URL("./public_suffix_list.dat", import.meta.url)` 静态改写成了资源路径 + 伪 URL 构造器：

```js
233887: (a, b, c) => { a.exports = c.p + "static/media/public_suffix_list.94f94bcb.dat" }
// 运行期执行：readFileSync(new k.U("/_next/static/media/public_suffix_list.94f94bcb.dat"), "utf8")
```

直接复现抛错：

```
TypeError [ERR_INVALID_ARG_TYPE]: The "path" argument must be of type string or an instance of Buffer or URL. Received an instance of URL
```

第一次修复把 `new URL("./public_suffix_list.dat", import.meta.url)` 整个删掉、改成纯 `existsSync` 路径查找后，Next.js 服务端立刻通了，但独立冷审发现：CI 必需检查 `worker-bundle-smoke` 的 AST 资产扫描器（`assets.mjs`）专门扫描 `apps/worker/dist/*.js` 中必须至少存在 1 处 `new URL(<字面量>, import.meta.url)`，删掉它会导致空集哨兵直接以退出码 `2` 打红 CI。

## 根因

1. **Webpack 5 / Turbopack 会静态拦截 `new URL("./...", import.meta.url)`**：把相对数据文件转成面向浏览器的静态资源路径（`/_next/static/media/...`）和自定义伪 `URL` 类，其 `protocol` 为 `""`，不是 Node `fs.readFileSync` 可接收的本地 `file:` URL。
2. **多目标 monorepo 存在两套相反约束**：
   - Next.js 服务端（webpack / Turbopack）会改写 `new URL("./...", import.meta.url)`；
   - Worker 产物（tsup）与资产存在性检查门又依赖该静态引用来定位并校验随包复制的数据文件。
3. **回退查找如果盲查 `process.cwd()` 同级裸文件名，还会带来遮蔽风险**：工作目录下出现同名空文件会覆盖真正的 `packages/shared/public_suffix_list.dat`，若不校验解析结果条数，还会把 0 条规则静默缓存下来。

## 正确做法

1. **保留静态 `new URL("./<file>", import.meta.url)`，但先验 `file:` 协议再转路径**：
   ```ts
   function readBundledAsset(): string | null {
     try {
       const assetUrl = new URL("./public_suffix_list.dat", import.meta.url);
       if (assetUrl.protocol !== "file:") return null;
       const filePath = fileURLToPath(assetUrl);
       return existsSync(filePath) ? readFileSync(filePath, "utf8") : null;
     } catch {
       return null;
     }
   }
   ```
   Node 原生 ESM / Vitest / Worker tsup 一步命中且满足 AST 资产扫描门；Next.js 服务端打包后 `protocol !== "file:"` 直接返回 `null`，绝不把伪 URL 传给 `readFileSync`。
2. **回退查找限定到仓内预期相对目录，不盲查 `cwd` 裸文件名**：从 `import.meta.url`（若为合法 `file://`）所在目录和 `process.cwd()` 向上逐级查找 `packages/shared/<file>`（兼容 Next `.next/server/chunks/` 与 Docker `/app/apps/web`）。
3. **缓存前校验数据完整性**：解析后断言规则数达到最低门槛（如 `>= 8000`），不足时直接抛错且不写入模块级缓存，确保坏文件不会静默降级、修复后可重试。
4. **验收必测双产物**：改动跨 web/worker 的共享数据加载器时，必须同时跑通 `worker` 构建 + 资产门，以及真实 `next build && next start` 命中目标 API 返回 200。

## 判据

共享包在 `apps/web` 与 `apps/worker` 间复用磁盘数据文件时，确认两点：① 静态 `new URL(..., import.meta.url)` 不会直接裸传给 `readFileSync`（须校验 `protocol === "file:"` + `fileURLToPath` + 回退）；② 在 `next build && next start` 生产构建与 `worker` 产物冒烟门两边都实际读到完整数据。
