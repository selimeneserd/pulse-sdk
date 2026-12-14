# Pulse SDK — TypeScript için MCP analitiği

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


MCP araç handler'ları için açık kaynak analiz altyapısı. Çağrıları yerelde gözlemleyin; aynı metadata'yı kendi collector'ınıza veya isteğe bağlı yönetilen bir servise gönderin.

[**English**](README.md) · [Yerel başlangıç](#yerelde-çalıştırın) · [Belgeler](#belgeler) · [Katkı](CONTRIBUTING.md)

> **Sürüm 0.4.1:** Gözlemlenen MCP handler çağrılarına ek olarak isteğe bağlı, açıkça bildirilen model token kullanımı. Cloud hesabı veya anahtarı gerekmez. Mevcut kurucu API'leri korunur; özel exporter'lar yeni olay birleşimini işlemelidir. [Geçiş rehberini](docs/migration-release.md) okuyun.

> **Güvenlik tabanı:** Sunucunuzdaki Node.js’i **24.24.0** (veya daha yeni yamalı 24.x) sürümüne yükseltip uygulamayı yeniden başlatın. npm paketini güncellemek Node.js’i değiştirmez. [Aralık 2026 güvenlik yayını](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases).

`recordUsage()`, sağlayıcı yanıtından sonra uygulamanızın verdiği sayısal kullanımı kabul eder. Pulse prompt/sonuç incelemez, model çağırmaz, token tahmin etmez ve istemcinin model tüketimini keşfetmez. [Token kullanım rehberi](docs/token-usage.md).

```sh
npm install --save-exact @reviseflow/pulse@0.4.1 @reviseflow/pulse-core@0.4.1 @modelcontextprotocol/server@2.4.0
```

## Yerelde çalıştırın

**Node.js 24.24.0** ve **pnpm 11.22.0** kullanın. Önceki Node 24 sürümleri güvenlik tabanının altındadır; adaptör, resmi MCP TypeScript SDK **2.4.0** sürümünü hedefler. Doğrulanan kapsam ve sınırlar [uyumluluk tablosunda](docs/compatibility.md) bulunur.

```sh
git clone https://github.com/selimeneserd/pulse-sdk.git
cd pulse-sdk
pnpm install --frozen-lockfile
PULSE_LOCALE=tr pnpm example:local
node packages/mcp/dist/cli.js dev --file pulse-events.jsonl --locale tr
```

Bu akış, resmi bellek içi transport üzerinden gerçek bir MCP client/server çağrısı yapar. Gözlenen handler tamamlanmasını sınırlı bir JSONL dosyasına kaydeder; araç adı, süre yüzdelikleri ve sonuç özetini gösterir. Örnek, ağ API'leri engellenerek çalışır. İlk bağımlılık kurulumu internet gerektirebilir; çalışma zamanında Cloud hesabı, write key veya Cloud deposu gerekmez.

CLI bütün çıktıyı **stderr** üzerinden verir; stdout MCP stdio için boş kalır. Yerel rapor, incelenen dosya bölümünde aynı event ID'yi bir kez sayar; geçersiz, sınır nedeniyle dışarıda kalan ve kesilen kayıtları açıkça bildirir.

## Sunucunuza ekleyin

Exporter seçin ve sunucuyu **araç kaydından önce** sarmalayın. Bu API'ler [`examples/quickstarts.ts`](examples/quickstarts.ts) içinde de doğrulanır.

```ts
import { McpServer } from '@modelcontextprotocol/server';
import { createPulse } from '@reviseflow/pulse';
import { createJsonlExporter } from '@reviseflow/pulse-core/jsonl';

const pulse = createPulse({
  environment: 'development',
  exporter: createJsonlExporter({ path: './pulse-events.jsonl' }),
});

const server = pulse.wrapServer(
  new McpServer({ name: 'my-mcp', version: '1.0.0' }),
);

server.registerTool('health', {}, () => ({
  content: [{ type: 'text', text: 'ok' }],
}));
```

`server` nesnesini uygulamanızın mevcut transport'u üzerinden bağlayın. Uygulamanın kapanış hook'unda `await pulse.shutdown({ timeoutMs: 2_000 })` çağırın. Uygulama çalışmaya devam ederken kuyruğu boşaltmak için `await pulse.flush({ timeoutMs: 2_000 })` kullanın. Process dondurulduktan veya sonlandırıldıktan sonra teslim garantisi yoktur.

Paketleri projenize kurduktan sonra `npx --no-install pulse init --dry-run`, ince bir entegrasyon dosyasını önizler. `npx --no-install pulse doctor`, hoisted kurulumlar dahil projenin Node ESM bağlamında çözümlenen MCP paketini kontrol eder; statik yapılandırma ile gerçekten gözlenmiş çalışma zamanı durumlarını ayırır. Bu komutlar bağımlılık kurmaz, MCP sürümünü yükseltmez ve iş araçlarını çağırmaz. Ayrıntılar [CLI rehberinde](docs/tooling.md).

## Olayların gideceği yeri seçin

| Exporter | Import | Kabulün anlamı |
| --- | --- | --- |
| Memory | `@reviseflow/pulse-core/memory` | Sınırlı process belleğinde tutulur. |
| Açık no-op | `/memory` içinden `createNoopExporter()` | Bilinçli olarak atılır. |
| JSONL | `@reviseflow/pulse-core/jsonl` | Dosya sınırları ve rotasyonla yerelde yazılır; fsync garantisi yoktur. |
| HTTP | `@reviseflow/pulse-core/http` | Açıkça seçilen collector'dan doğrulanmış kabul yanıtı alınır. |
| OpenTelemetry | `@reviseflow/pulse-otel` | Yerel tracer'a teslim edilir; uzak teslim provider'a aittir. |

Core'un **üçüncü taraf runtime bağımlılığı yoktur**. Sınırlı dispatcher'ı yönetir ve exporter'ı dışarıdan alır; ana giriş noktası HTTP, dosya sistemi veya OTel exporter'ını yüklemez. Node.js'in yerel kripto ve async context desteği gerekir.

Exporter verilmezse gözlem kapalıdır ve diagnostics `missing_exporter` bildirir. `enabled: false`, özgün sunucuyu yamalamadan bırakır. Varsayılan collector adresi, gizli yedek istek, lisans kontrolü, uzaktan yapılandırma, güncelleme kontrolü veya kullanım telemetrisi yoktur.

## İsteğe bağlı Pulse Cloud

[Pulse Cloud](https://pulse.reviseflow.io/tr), yönetilen depolama, analiz ve ekip çalışması sunan ayrı, özel kaynak kodlu bir servistir. Bağımsız collector'ların da uygulayabileceği aynı açık sözleşmeyi tüketir.

Mevcut **sunucu tarafı** yapılandırmanızı genel HTTP exporter'a verin:

```ts
import { createPulse } from '@reviseflow/pulse';
import { createHttpExporter } from '@reviseflow/pulse-core/http';

export function createManagedPulse(endpoint: string, writeKey: string) {
  return createPulse({
    environment: 'production',
    exporter: createHttpExporter({
      endpoint, // /v1/batch dahil, açıkça seçilmiş tam collector adresi.
      authorization: `Bearer ${writeKey}`,
    }),
  });
}
```

Zorunlu yapılandırmayı uygulamanızda doğrulayın; write key'i tarayıcıya taşımayın. Collector ile 0.2 API'sini kullanmadan önce isteğe bağlı `adapter_version` alanını kabul ettiğini doğrulayın. [Geçiş rehberi](docs/migration-release.md), mevcut 0.1.0 kurulumlarını, yayın sırasını ve geri almayı açıklar.

## Pulse neyi ölçer?

- **Gözlemlenen handler tamamlanmalarını** ölçer. Bütün MCP isteklerinin veya iş işlemlerinin başarılı olduğunu söylemez. Handler öncesi doğrulamalar ve handler döndükten sonraki hatalar bu sınırın dışındadır.
- `recordUsage` ile isteğe bağlı sağlayıcı token kullanımını ayrı kaydeder; bilinmeyen sayılara sıfır atanmaz.
- Handler süresini monotonic milisaniye olarak, tamamlanma zamanını ayrı bir wall-clock alanında tutar.
- İsteğe bağlı, proje kapsamlı hesap pseudonym'leri üretir. Hesap bir insan demek değildir; client'ın kendi bildirdiği etiket, doğrulanmış host kimliği değildir.

Ham argüman, sonuç, prompt, hata mesajı, stack, header veya keyfi properties toplanmaz. Araç ve sürüm adları yine de iş bilgisi taşıyabilir; hassas etiketleri eşleyin veya hariç bırakın. İsteğe bağlı HMAC kimliği ilişkilendirilebilir; anonimlik garantisi vermez.

Kuyruk, bayt bütçesi ve yeniden denemeler sınırlıdır. Exporter hatası handler sonucunu değiştirmez. Kimlik doğrulama düzeltildikten sonra aynı instance üzerinde `reconfigure({ exporter })` veya `resume()` kullanılabilir; atılmış olaylar geri gelmez. Pulse best-effort analiz sağlar; kalıcı audit ledger veya exactly-once teslim sistemi değildir.

## Gerçek MCP akışıyla öğrenin

- [İlk TypeScript MCP sunucunuzu kurun ve doğrulayın](https://pulse.reviseflow.io/tr/blog/what-is-mcp): sabit bağımlılıklar, gerçek istemci çağrısı ve yerel JSONL.
- [MCP Inspector ile hata ayıklayın](https://pulse.reviseflow.io/tr/blog/mcp-inspector-guide): protokol keşfini gözlemlenen handler kullanımından ayırın.
- [Handler gecikmesini inceleyin](https://pulse.reviseflow.io/tr/blog/mcp-latency): süreleri sonuç ve örnek sayısıyla birlikte karşılaştırın.
- [OpenTelemetry’ye aktarın](https://pulse.reviseflow.io/tr/blog/mcp-opentelemetry): handler span’ini ve provider yaşam döngüsünü ayrı doğrulayın.

[Pulse blogunda](https://pulse.reviseflow.io/tr/blog) uygulama rehberleri bulunur. [Cloud demosu](https://pulse.reviseflow.io/tr/demo) etiketlenmiş sentetik veri kullanır ve hesap gerektirmez. Yönetilen saklama ve ekip erişimi için [Cloud kurulumunu](https://pulse.reviseflow.io/tr/docs) ve [güncel fiyatları](https://pulse.reviseflow.io/tr/pricing) inceleyin. Yerel SDK kullanımı ücretsiz ve bağımsız kalır; paket kurulumu Cloud aboneliği başlatmaz.

## Belgeler

| Konu | Rehber |
| --- | --- |
| Bildirilen model token kullanımı | [Token kullanımı](docs/token-usage.md) |
| Yerel geliştirme ve CLI | [Araçlar](docs/tooling.md) |
| Runtime, MCP ve modül desteği | [Uyumluluk](docs/compatibility.md) |
| Olay/collector sözleşmesi ve yeni entegrasyonlar | [Sözleşmeler](docs/contracts.md) |
| Gizlilik, kimlik, yaşam döngüsü ve diagnostics | [Gizlilik ve yaşam döngüsü](docs/privacy-lifecycle.md) |
| OpenTelemetry ve Python kapsamı | [Entegrasyon eşlemesi](docs/otel-mapping.md) |
| Tekrarlanabilir performans sonuçları | [Benchmark](docs/benchmark.md) |
| API geçişi ve yayın hazırlığı | [Geçiş](docs/migration-release.md) · [Değişiklik günlüğü](CHANGELOG.md) |
| AI ile kurulum | [Agent tarifi](docs/agent-setup.md) |
| Kanıtlar ve kalan işler | [Uygulama durumu](docs/implementation-status.md) |

Katkınızı doğrulamak için `pnpm check` ve `pnpm verify:pack` çalıştırın. İkinci komut gerçek arşivler oluşturur; bağımsız bir tüketiciye kurar ve tipleri, ağsız MCP çağrılarını, HTTP teslimini, bundle ve çift paket kopyası davranışını kontrol eder. Paketleme, npm'e **yayın yapmaz**.

Katkı ve RFC süreci [CONTRIBUTING.md](CONTRIBUTING.md) içinde bulunur. Normal hataları [GitHub issues](https://github.com/selimeneserd/pulse-sdk/issues) üzerinden bildirin; zafiyet ayrıntılarını paylaşmadan önce [SECURITY.md](SECURITY.md) belgesini okuyun. SDK [MIT lisanslıdır](LICENSE); ayrı Cloud kodu build veya test için gerekmez.
