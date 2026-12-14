# @reviseflow/pulse

## 0.4.1 HTTP dependency security correction · 2026-11-12

The supported MCP peer is now **2.3.0 or 2.4.0**, preserving existing 0.4.0
memory/stdio consumers. New HTTP integrations should use MCP server/client/core
**2.4.0** and `@modelcontextprotocol/node` **2.1.2**. This maintainer-supported
adapter permits patched `@hono/node-server` 2.1.6+; Hono must be 4.13.16+. The MCP client’s resolved cross-spawn must be 7.1.1+ on the 7.x line.
Use a fresh lockfile/install and verify the resolved HTTP graph with `npm audit`.
No unsupported transitive major override is required. Public Pulse APIs and wire
contracts are unchanged; Node >=24.24.0 <25 remains required.

Correction to 0.4.0: Pulse's libraries did not depend on the optional Node HTTP
adapter, and production-only audit was clean. The recommended 2.1.1 HTTP fixture
could nevertheless resolve two moderate Hono advisories. That graph was not a
clean full audit. Do not use adapter 2.1.1 as the new HTTP baseline.

**TR:** 0.4.1 mevcut MCP 2.3.0 tüketicilerini korur, 2.4.0 desteği ekler. HTTP için
MCP 2.4.0 ve Node adaptörü 2.1.2 kullanın; çözülmüş Hono bağımlılıklarını audit ile
doğrulayın. 0.4.0'ın isteğe bağlı eski HTTP önerisi iki orta seviye açık içerebiliyordu.
Pulse API/olay sözleşmesi ve Node koşulu değişmez.


The MIT-licensed MCP adapter for Pulse. Observe tool handlers through the official MCP **2.4.0** public registration API, with a local or explicitly selected exporter.

**Version 0.4.1 · MIT · Node.js 24 ESM.** The API requires an explicit exporter. [Migrate from 0.1.0](https://github.com/selimeneserd/pulse-sdk/blob/main/docs/migration-release.md) before upgrading an existing integration.

**TR:** **0.4.1 · MIT · Node.js 24 ESM.** API açık bir exporter gerektirir; mevcut 0.1.0 kurulumu için önce geçiş rehberini okuyun.

**Security / Güvenlik:** Node.js **24.24.0** or a newer patched 24.x is required. Installing this package does not update Node.js; update the host runtime and restart the application. Node.js **24.24.0** veya daha yeni yamalı 24.x gerekir. Paket kurulumu Node.js’i güncellemez; sunucu runtime’ını güncelleyip uygulamayı yeniden başlatın.

The MCP peer remains the tested **2.4.0**. Its separate upstream advisories
[GHSA-jm63-cq47-j5jp](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-jm63-cq47-j5jp),
[GHSA-46jr-4wx8-v453](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-46jr-4wx8-v453)
and [GHSA-rvq5-wwqv-78pq](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-rvq5-wwqv-78pq)
are not resolved by this Node.js baseline patch. Review their applicability and
required server configuration; a patched MCP compatibility release is separate.

**TR:** Test edilen MCP peer’i **2.4.0** olarak kalır. Yukarıdaki ayrı upstream
açıkları bu Node.js taban yamasıyla çözülmez. Etkilenen sunucu yapılandırmalarını
inceleyin; yamalı MCP uyumluluk yayını ayrı bir çalışmadır.

## Install / Kurulum

```sh
npm install --save-exact @reviseflow/pulse@0.4.1 @reviseflow/pulse-core@0.4.1 @modelcontextprotocol/server@2.4.0
```

Check the [compatibility guide](https://github.com/selimeneserd/pulse-sdk/blob/main/docs/compatibility.md) before changing an existing project's MCP version. Pulse does not upgrade it for you.

## Instrument a server

```ts
import { McpServer } from '@modelcontextprotocol/server';
import { createPulse } from '@reviseflow/pulse';
import { createMemoryExporter } from '@reviseflow/pulse-core/memory';

const exporter = createMemoryExporter();
const pulse = createPulse({ environment: 'development', exporter });
const server = pulse.wrapServer(
  new McpServer({ name: 'my-mcp', version: '1.0.0' }),
);

server.registerTool('health', {}, () => ({
  content: [{ type: 'text', text: 'ok' }],
}));
```

Wrap **before registration**, then connect through your existing transport. At application shutdown, call `await pulse.shutdown({ timeoutMs: 2_000 })`. For a complete, runnable client/server example with JSONL output, use the [local quickstart](https://github.com/selimeneserd/pulse-sdk#run-locally).

Node.js 24 ESM and MCP 2.4.0 are the tested scope. The adapter preserves handler values, rejection identity, `this`, cancellation and registration updates. Setup failures default to fail-open diagnostics; `strict: true` opts into setup exceptions. `enabled: false` returns the original server without instrumentation. Default double wrapping observes one event. See the compatibility guide for PromiseLike edge cases and unsupported environments.

Events describe observed **handler completions**, not full MCP request outcomes or business success. Memory/JSONL need no Cloud account or key. HTTP requires an explicit collector URL. Core does not depend on Cloud.

## Local CLI

Version 0.4.1 provides the `pulse` executable through npm's installed bin symlink. MCP checks use the target project's default Node ESM resolution, including hoisted installations and import-only exports. A broken or unsupported nearest package stays visible as a diagnostic; Pulse does not silently select another version.

TR: 0.4.1, npm'nin kurduğu komut symlink'i üzerinden `pulse` komutunu çalıştırır. MCP kontrolü, hoisted kurulumlar ve yalnız import export'ları dahil hedef projenin varsayılan Node ESM çözümlemesini kullanır. En yakın paket bozuksa veya desteklenmiyorsa bu durum diagnostics'te gösterilir; başka sürüm sessizce seçilmez.

```sh
npx --no-install pulse init --dry-run
npx --no-install pulse doctor
npx --no-install pulse dev --file pulse-events.jsonl
```

`init` previews one thin integration file and never overwrites different content. `doctor` separates static checks from runtime evidence. `dev` summarizes bounded local JSONL data. All output goes to **stderr**, protecting MCP stdio. Add `--locale tr` for Turkish output. See the [CLI guide](https://github.com/selimeneserd/pulse-sdk/blob/main/docs/tooling.md) for write flags, limits and lifecycle setup.

## Türkçe

MCP 2.4.0 için ince bir adaptördür. Yukarıdaki npm komutuyla tam sürümleri kurun. Mevcut MCP sürümünü değiştirmeden önce uyumluluk rehberini okuyun.

Sunucuyu araç kaydından **önce** sarmalayın; mevcut transport ile bağlayın ve uygulama kapanışında sınırlı `shutdown` çağrısını kullanın. Yerel bellek/JSONL için hesap veya anahtar gerekmez. Cloud isteğe bağlıdır.

Kurulum hataları varsayılan olarak uygulamayı bozmaz; `strict: true` ile geliştirme sırasında hata alınabilir. `enabled: false` sunucuyu yamalamaz. Ölçüm, handler tamamlanmasını temsil eder; tam MCP veya iş başarısı iddia etmez. CLI stderr kullanır, dosyaları habersiz ezmez ve `--locale tr` seçeneğini destekler.

[Türkçe başlangıç](https://github.com/selimeneserd/pulse-sdk/blob/main/README.tr.md) · [Gizlilik ve yaşam döngüsü](https://github.com/selimeneserd/pulse-sdk/blob/main/docs/privacy-lifecycle.md)

## Practical guides / Uygulamalı rehberler

[English guides](https://pulse.reviseflow.io/en/blog) · [Türkçe rehberler](https://pulse.reviseflow.io/tr/blog) · [Local SDK source / Yerel SDK kaynağı](https://github.com/selimeneserd/pulse-sdk#run-locally)

The MIT SDK works independently of the proprietary Cloud service. Explore the [labelled Cloud demo](https://pulse.reviseflow.io/en/demo) when shared views and managed retention become useful; package installation does not create a subscription.

MIT SDK, kapalı kaynak Cloud servisinden bağımsızdır. Ortak görünümler ve yönetilen saklama gerektiğinde [etiketlenmiş Cloud demosunu](https://pulse.reviseflow.io/tr/demo) inceleyin; paket kurulumu abonelik oluşturmaz.

## Optional reported token usage / İsteğe bağlı bildirilen token kullanımı

Use `recordUsage({provider, model, inputTokens?, outputTokens?})` on core or MCP to record one provider-reported model invocation. Local memory/JSONL works without a Cloud account or key. Missing values remain null, and handler call counts stay separate. See the [EN/TR usage guide](https://github.com/selimeneserd/pulse-sdk/blob/main/docs/token-usage.md) for scopes, subset counts and collector migration.

TR: Bir sağlayıcı çağrısının sayısal kullanımını core veya MCP üzerinde `recordUsage` ile kaydedin. Yerel memory/JSONL için Cloud hesabı veya anahtarı gerekmez. Eksik değer null kalır; handler çağrı sayısı ayrıdır. Kapsam, alt kümeler ve collector geçişi için rehberi okuyun.
