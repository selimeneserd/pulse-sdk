# Changelog / Değişiklik günlüğü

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


## 0.3.1 Node.js security baseline — 2026-10-22 / Node.js güvenlik tabanı

- Require **Node.js >=24.22.1 <25** in all package engines and use **24.22.1** for development, CI and independent packed/registry fixtures, following the [October 2026 Node.js security release](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).
- Align core, MCP and optional OTel at **0.3.1**. Existing APIs, event schema and third-party dependency versions are unchanged.
- Update and restart the host Node.js runtime as well as installing the packages. npm does not bundle or replace Node.js.

**TR:** Üç paket **0.3.1**, Node.js koşulu **>=24.22.1 <25** ve doğrulanan taban **24.22.1** oldu. API, olay şeması ve üçüncü taraf sürümleri değişmedi. npm paket kurulumu Node.js’i yükseltmez; sunucu runtime’ını ayrıca güncelleyip uygulamayı yeniden başlatın.

## 0.3.0 — 2026-10-07

- Add optional `recordUsage()` to standalone core and MCP instances, with strict content-free `model_usage.recorded` events and async tool-invocation correlation.
- Missing counts remain null; cached/reasoning counts are subsets of their reported parent. Tokens are never inferred from prompts, results, host identity or `maxTokens`.
- Existing handler observations remain independent. Memory, JSONL, generic HTTP, CLI and optional OTel handle reported usage with bounded best-effort delivery.
- `PulseEvent` is now a discriminated union. Existing handler events remain valid; custom consumers/exporters must branch on `kind`, and independent collectors need the updated contract before usage is enabled.
- All three MIT packages align at 0.3.0. No new runtime dependencies, implicit Cloud destination, model provider dependency, credential, or subscription.

TR: Bağımsız core ve MCP'ye isteğe bağlı `recordUsage()` eklendi. Ham içerik toplanmaz; eksik sayılar null kalır, cache/reasoning toplamın alt kümesidir. Handler ve model ölçümleri ayrıdır. Özel tüketiciler `kind` ile olayları ayırmalı; usage göndermeden önce collector sözleşmesi güncellenmelidir. Üç MIT paket 0.3.0, Cloud zorunlu değildir.

## 0.2.2 — 2026-09-17

- Improve English/Turkish package guides, practical MCP learning links and the optional Cloud handoff.
- Expand npm descriptions and keywords for MCP analytics, monitoring and observability discovery.
- Align all three packages and generated version metadata at 0.2.2. Runtime behavior, APIs, wire schema, dependencies and the exact compatibility matrix are unchanged from 0.2.1; no migration is required.

TR: EN/TR paket rehberleri, uygulamalı MCP bağlantıları, isteğe bağlı Cloud geçişi ve npm keşif bilgileri geliştirildi. Üç paket 0.2.2 sürümünde hizalandı. Bildirilen sürüm dışında çalışma zamanı davranışı, API, wire şeması, bağımlılıklar ve uyumluluk matrisi değişmedi; migration gerekmez.

## 0.2.1 — 2026-09-12

- Share one safe exporter-result snapshot between dispatcher, conformance smoke and normalized HTTP acknowledgements. Smoke no longer passes results already invalid at runtime; partial/duplicate semantics are unchanged.
- Resolve installed MCP from the target project's default Node ESM context, including hoisted/import-only packages. Add safe localized resolution status, preserve declared versus installed versions, and start the actual npm executable symlink correctly.
- Preserve HTTP Retry-After minimums above 60 seconds, through malformed 202 responses and fractional timer delays. Keep bounded retry/drop policy and wire constraints.
- Add source regressions and clean tarball consumers for CLI, offline real MCP memory/JSONL and loopback HTTP. No new runtime dependencies, wire version, supported runtime or migration requirement. All three package versions align at 0.2.1; no migration is needed from 0.2.0.

TR: Ortak güvenli sonuç doğrulaması, hedef proje/hoisted ESM çözümlemesi ve gerçek npm komutu, Retry-After alt sınırının korunması. Kısmi teslim/kuyruk sınırları ve public sözleşme korunur; CLI durum açıklamaları eklenir. Yeni bağımlılık veya migration yoktur; üç paket 0.2.1 sürümünde hizalanır.

## 0.2.0 — 2026-09-11

Breaking: inject a `PulseExporter`; remove endpoint/writeKey from core/adapter options. Explicit exporter enables development/test. Preserve eventv1 handler meaning; add optional adapter_version, deterministic package metadata and canonical generated types. Core root has no HTTP/fs/OTel exporter imports. Optional memory/noop, bounded rotating JSONL, explicit generic HTTP and separate OTel handoff.

Dispatcher: immediate count/byte threshold, one bounded active attempt, validated partial/duplicate/permanent/retryable results, pause/resume/reconfigure, bounded concurrent flush/shutdown, safe aggregate diagnostics. Quota product logic removed; recover existing instance after key/quota fixes. Never exactly-once/durable SDK claims.

Adapter: public hooks, structural compatibility, default fail-open/strict option, inert disabled mode, duplicate-copy protection, handler semantics and external patch ownership. CLI: safe init preview/idempotency, honest doctor, bounded JSONL dev with dedup and per-observation percentiles. Installed/offline/real HTTP/bundle/duplicate tests, public conformance/HMAC vectors, real OTel pipeline and repeatable benchmark.

TR: Kırıcı API geçişi, açık exporter, v1 anlamının korunması, sınırlı kuyruk/toparlanma, fail-open adaptör, güvenli CLI ve gerçek paket testleri. Ayrıntılar migration-release.md. Cloud zorunlu değildir; üç paket npm üzerinde yayımlandı.

## 0.1.0 —2026-09-11

Initial published MIT core and MCP2 adapter; explicit HTTP endpoint and server write-key constructor. Existing real-handler privacy/semantic tests retained as regression evidence.

TR: İlk MIT yayın; HTTP adresi ve sunucu write key kurucusu. Mevcut gizlilik/handler testleri regresyon temeli olarak korunur.
