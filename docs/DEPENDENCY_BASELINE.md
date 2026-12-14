# Dependency baseline / Bağımlılık temeli

## 0.4.1 December Node.js security baseline · 2026-12-14

The SDK requires **Node.js >=24.24.0 <25** following the [December Node.js security release](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases). The MCP peers remain 2.3.0 and 2.4.0; no API or event contract changes. Node.js must be updated separately from npm packages.

The current test lock pins @hono/node-server 2.1.6, Hono 4.13.16 and cross-spawn 7.1.1; the MCP API peer versions are unchanged.

**TR:** Aralık güvenlik güncellemesiyle Node.js alt sınırı **24.24.0**. MCP 2.3.0 ve 2.4.0 desteği korunur. npm kurulumu Node.js’i güncellemez.

## 0.4.1 HTTP dependency security correction · 2026-11-12

The supported MCP peer is now **2.3.0 or 2.4.0**, preserving existing 0.4.0
memory/stdio consumers. New HTTP integrations should use MCP server/client/core
**2.4.0** and `@modelcontextprotocol/node` **2.1.2**. This maintainer-supported
adapter permits patched `@hono/node-server` 2.1.3+; Hono must be 4.13.11+.
Use a fresh lockfile/install and verify the resolved HTTP graph with `npm audit`.
No unsupported transitive major override is required. Public Pulse APIs and wire
contracts are unchanged; Node >=24.22.3 <25 remains required.

Correction to 0.4.0: Pulse's libraries did not depend on the optional Node HTTP
adapter, and production-only audit was clean. The recommended 2.1.1 HTTP fixture
could nevertheless resolve two moderate Hono advisories. That graph was not a
clean full audit. Do not use adapter 2.1.1 as the new HTTP baseline.

**TR:** 0.4.1 mevcut MCP 2.3.0 tüketicilerini korur, 2.4.0 desteği ekler. HTTP için
MCP 2.4.0 ve Node adaptörü 2.1.2 kullanın; çözülmüş Hono bağımlılıklarını audit ile
doğrulayın. 0.4.0'ın isteğe bağlı eski HTTP önerisi iki orta seviye açık içerebiliyordu.
Pulse API/olay sözleşmesi ve Node koşulu değişmez.


## 0.4.0 security compatibility update · 2026-11-12

Node.js **>=24.22.3 <25** and MCP server **2.3.0** are now required. This is a
minor release because the exact supported MCP peer changes from 2.0.0 to 2.3.0;
upgrade the host MCP dependency explicitly rather than silently overriding it.
The verified fixture uses MCP client/core 2.3.0 and Node HTTP adapter 2.1.1.
Zod is pinned to 4.6.6 in development/verification. Public Pulse construction APIs,
wire contracts, content-free telemetry and optional exporter behavior are unchanged.
Updating npm packages does not install or restart the host Node runtime.

**TR:** Üç Pulse paketi 0.4.0 olarak hizalanır. Node.js >=24.22.3 <25 ve MCP server
2.3.0 gerekir; mevcut 2.0.0 tüketicileri MCP bağımlılığını açıkça yükseltmelidir.
Pulse API ve olay sözleşmesi değişmez; npm kurulumu Node.js'i güncellemez.


## 0.3.1 security baseline — 2026-10-22 / Güvenlik tabanı

Node.js **24.22.1**, pnpm **11.22.0**. All three Pulse packages align at **0.3.1**
with engines **>=24.22.1 <25**; earlier runtime fixtures are historical. The
[official Node security release](https://nodejs.org/en/blog/release/v24.22.1)
provides the fix in the runtime. No third-party package versions change. The
installed manifest/README baseline and lock hashes are recorded in
`evidence/security-baseline-20261022.json`; executed gates are in BUILD_STATUS.md.

**TR:** Node.js **24.22.1**, pnpm **11.22.0**, üç Pulse paket **0.3.1** ve engine
**>=24.22.1 <25**. Eski runtime kanıtları tarihsel olarak korunur. Düzeltme Node
runtime’ındadır; diğer bağımlılık sürümleri değişmez. Kurulu manifest/README ve
lock özeti kanıt dosyasında, gerçek test sonuçları BUILD_STATUS.md içindedir.

## Historical 0.2.1 baseline / Geçmiş 0.2.1 temeli

0.2.1 published release, 2026-09-12: third-party dependency versions and the support matrix remain unchanged. Pulse core/MCP/optional OTel versions align at 0.2.1; package manifests and generated version metadata are the release metadata changes. The workspace-link lockfile remains byte-identical and passed frozen offline installation. The pre-release installed versions, engines, starting SHA and then-current lock SHA-256 are recorded in `evidence/correctness-baseline-20260912.json`; the same lock SHA-256 applies to the final 0.2.1 release: `08a981acaa104f278d62279fc1510e491a305cf3b3ae181cbf59c9ac699b4b82`. Final release validation and exact evidence are tracked in [BUILD_STATUS.md](../BUILD_STATUS.md).

The declared CI matrix remains Node 24.11.1/24.20.0, MCP 2.0.0 and pnpm 11.22.0. CLI uses built-in Node `findPackageJSON`, default ESM `import.meta.resolve` and `import.meta.main`, exercised by the correctness regressions on both declared runtimes; no new dependency is added. Historical 0.2.0 CI results below do not establish 0.2.1 release validation.

TR: Yayımlanmış 0.2.1 sürümünde üçüncü taraf bağımlılıklar ve destek matrisi değişmez; üç Pulse paketinin manifest ve üretilen sürüm bilgileri hizalanır. Workspace bağlantılarını kullanan lockfile baytları ve SHA-256 değişmedi; frozen çevrimdışı kurulum geçti. Son yayın doğrulaması ve exact kanıtlar BUILD_STATUS.md içindedir. Yeni CLI API'leri iki Node sürümünde regresyon testleriyle doğrulandı; yeni bağımlılık eklenmedi.

Verified locally2026-09-11 from installed package manifests and committed lockfile. Node24.11.1 and24.20.0 actual test fixtures; pnpm11.22.0. Core zero third-party runtime dependencies; native Node crypto/AsyncLocalStorage. MCP peer stays exact2.0.0 because no other actual MCP release was tested. OTel peer is isolated1.9.1; trace SDK only dev/example. No private registry or Cloud package. Browser/Edge/Python/CJS not claimed.

| Dependency | Installed |
|---|---|
|`@modelcontextprotocol/server`|2.0.0|
|`@modelcontextprotocol/client`|2.0.0|
|`@modelcontextprotocol/node`|2.0.0|
|`@modelcontextprotocol/core`|2.0.0|
|`typescript`|7.0.2|
|`vitest`|5.0.0|
|`zod`|4.6.1|
|`ajv`|8.20.0|
|`ajv-formats`|3.0.1|
|`@types/node`|24.13.4|
|`@opentelemetry/api`|1.9.1|
|`@opentelemetry/sdk-trace-base`|2.11.0|
|`tsx`|4.23.13|
|`esbuild`|0.28.2|

Installed official MCP README and dist declarations are the API baseline: public McpServer.registerTool/update, ServerContext.mcpReq.signal, InMemoryTransport; StreamableHTTP fixture negotiated2026-07-28. The actual package metadata is2.0.0, not an inferred version from prior notes. OTel official docs/source research lives in otel-mapping.md. Exact versions, engines, license and lock hash: evidence/dependency-baseline-0.2.0.json.

CI proposes Ubuntu24.04 matrix Node24.11.1/24.20.0 with same locked dependency graph. Local macOS results do not claim the remote CI already ran. Both independent packed consumer runs are retained; initial downloads can use network, runtime offline guard is separate. esbuild0.28.2 is an explicitly allowed build-time dev tool; no runtime update/telemetry feature was added.

TR: Sürümler kurulu manifestlerden doğrulandı. Core runtime bağımlılığı sıfırdır. İki Node sürümünde gerçek test/paket tüketimi çalışır; başka MCP sürümü test edilmediği için peer genişletilmedi. CI tanımı uzaktaki çalışmanın tamamlandığı anlamına gelmez. Önceki0.1 kayıtları evidence altında tarihsel kanıttır.
