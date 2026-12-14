# SDK 0.4.1 security correction in progress · 2026-11-12

## 2026-12-14 · Node.js 24.24.0 / Aralık güvenlik tabanı

Node.js 24.24.0 and pnpm 11.22.0: source build, 217 tests, contract/identity checks, and independent packed consumers on MCP 2.4.0 and retained peer 2.3.0 passed. Three aligned 0.4.1 archives were verified locally; this source record is not an npm publication receipt. The runtime must be upgraded separately.

**TR:** Node 24.24.0 ile kaynak ve 217 test ile paket tüketicisi kontrolleri geçti; bu kayıt npm yayınının kanıtı değildir.

Both MCP 2.3.0 and 2.4.0 peers are supported. Default HTTP verification uses
MCP 2.4.0 and Node adapter 2.1.2. Full workspace audit now includes development
fixtures and is zero after compatible Vitest/Vite/URI/source-map/Hono updates.
217 source tests, types/build/contracts, conformance and 12 identity vectors pass.
Packed dual-peer verification passed 114 commands: exact archives, current 2.4 HTTP,
retained 2.3 memory/stdio/types/doctor. Fresh HTTP consumer resolves Hono 4.13.18 and
node-server 2.1.7 without Hono overrides; both consumer audits are zero.
CI and publication remain pending. Evidence: docs/evidence/security-packed-0.4.1-20261112.json.
Previous 0.4.0 production-only audit did not cover optional HTTP fixture risks;
see the explicit correction in CHANGELOG and migration guidance.

# SDK 0.4.0 published and verified · 2026-11-12

All three MIT npm packages (`@reviseflow/pulse-core`, `@reviseflow/pulse`,
`@reviseflow/pulse-otel`) are published as **0.4.0/latest**. Artifact source:
`c490f93`. Node **24.22.3**, MCP server/client/core **2.3.0**, Node adapter
**2.1.1**, Zod **4.6.6**. Exact server peer upgrade is an explicit consumer
migration; Pulse APIs/wire contracts are unchanged. npm does not replace Node.

- Both source CI runs passed: [push](https://github.com/selimeneserd/pulse-sdk/actions/runs/43170991415)
  and [PR](https://github.com/selimeneserd/pulse-sdk/actions/runs/43170997892).
- **216 source tests**, contract/type/build/boundary/conformance checks,
  **12 identity vectors**, **106 packed** and **106 registry-consumer commands** pass.
- Production audit has **zero findings**. Exact published archive bytes and
  SHA-512 integrity match reviewed artifacts; all three `latest` tags are 0.4.0.
- Strict artifact allowlists exclude private Cloud code and credentials. Owner
  npm web authentication/publication verification completed; no security settings
  changed. Initial registry visibility lag was resolved without republishing.
- [Publication ledger](docs/evidence/npm-release-0.4.0-20261112.json),
  [registry gate](docs/evidence/security-registry-0.4.0-20261112.json),
  [packed gate](docs/evidence/security-packed-0.4.0-20261112.json).

**TR:** Üç MIT paket npm'de 0.4.0/latest olarak yayımlandı. 216 kaynak testi,
106 paket ve 106 registry tüketim kontrolü geçti; audit sıfır. MCP server 2.3.0
ve Node 24.22.3 yükseltmesi gerekir. Bu kayıt ayrı Cloud/site yayını iddiası değildir.

---

# SDK 0.4.0 security update in progress · 2026-11-12

Three public MIT packages are being prepared for 0.4.0; not yet published.
Existing published baseline is 0.3.1. Node 24.22.3, MCP server/client/core 2.3.0,
Node adapter 2.1.1 and Zod 4.6.6 pass 216 source tests, build/type/boundary checks,
canonical contracts, conformance and 12 identity vectors. Production audit: zero
findings. Packed artifacts passed 106 clean-consumer commands with strict file allowlists,
archive integrity and offline publish dry-runs. CI and npm authentication/publication
remain pending. See docs/evidence/security-packed-0.4.0-20261112.json. No private Cloud code or new
API features are included. The exact MCP peer upgrade is a required consumer
migration and is documented as a minor release, not a transparent patch.

# SDK delivery status / SDK teslim durumu

## 0.3.1 published and verified — 2026-10-22 / Yayımlandı ve doğrulandı

**All three MIT packages are published as 0.3.1 (`latest`).** The owner authorized
the Node security upgrade, testing and publication. Exact registry integrity,
engine metadata and clean registry consumers passed on **Node.js 24.22.1**.
[Publication ledger](docs/evidence/npm-release-0.3.1-20261022.json), [v0.3.1 release](https://github.com/selimeneserd/pulse-sdk/releases/tag/v0.3.1).
Artifact source is `2dd68785f6e6f26f6973d3c210225c4caed4e4ec`.

All package engines now require **>=24.22.1 <25**; development, CI and independent
packed/registry fixtures use the patched **24.22.1** baseline from the
[official October advisory](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).
Consumers must update and restart their host Node runtime; npm installation does
not replace Node.js. APIs, wire contracts and third-party versions are unchanged.

- Node **24.22.1** / pnpm **11.22.0**, macOS arm64: frozen offline installation,
  `pnpm check` (**216/216 tests**, 15 files), package builds/types, canonical
  contracts, import boundaries, conformance and **12 identity vectors** passed.
  [Source gate](docs/evidence/security-check-node24.22.1-20261022.txt).
- `pnpm verify:pack` and post-publication `pnpm verify:registry` each passed
  **106 commands**: all three exact archives, public types/bin/metadata and
  allowlists, offline real MCP, explicit HTTP, EN/TR CLI, normal/hoisted/nested
  resolution, OTel, ESM bundles and duplicate copies.
  [Packed receipt](docs/evidence/security-packed-node24.22.1-20261022.json),
  [registry receipt](docs/evidence/security-registry-node24.22.1-20261022.json).
- **59 source/original-archive fingerprints remained unchanged** across registry
  verification. Repacked archive hashes match both reviewed publication archives
  and npm integrity. [Integrity receipt](docs/evidence/security-source-archive-integrity-20261022.json).
- Exact installed package/README hashes, runtime components and the unchanged lock
  hash are recorded in [baseline](docs/evidence/security-baseline-20261022.json).
  Runtime reports OpenSSL **3.5.9**, c-ares **1.34.9**, Undici **7.30.1**.
- **Separate unresolved audit findings:** retained MCP **2.0.0** has two high and
  one moderate upstream finding (GHSA-jm63-cq47-j5jp, GHSA-46jr-4wx8-v453,
  GHSA-rvq5-wwqv-78pq). This Node patch does not introduce or resolve them.
  A patched MCP compatibility upgrade and applicable application configuration
  remain separate work. No clean global audit is claimed.
  [CI 39766578704](https://github.com/selimeneserd/pulse-sdk/actions/runs/39766578704)
  passed all source/packed gates; only the unchanged audit step failed on those
  same findings. [CI receipt](docs/evidence/security-ci-20261022.json),
  [audit receipt](docs/evidence/security-audit-20261022.json).
- Existing owner web authentication and MFA completed publication; no npm security
  setting changed. Initial registry-read and dist-tag propagation runner issues
  were corrected without republishing the already verified core archive.

Historical records below retain their original runtimes and dated evidence.
No private Cloud source, credentials or proprietary package enters these archives;
this receipt does not claim the separate Cloud production rollout.

**TR:** Üç MIT paket npm’de **0.3.1 / latest** olarak yayımlandı. Node güvenlik
tabanı **24.22.1**, engine koşulu **>=24.22.1 <25** oldu. **216 test**, **106 paket**
ve **106 gerçek registry tüketim komutu**, build/tip/sözleşme ve 12 kimlik vektörü
geçti. 59 kaynak/arşiv özeti değişmedi; paketler npm bütünlükleriyle eşleşti.
MCP 2.0.0’ın ayrı iki yüksek ve bir orta audit bulgusu sürüyor; Node yaması bunları
çözmez. Uzak CI kaynak/paket adımlarını geçti, yalnız audit bu bulgularla başarısız
oldu ve bastırılmadı. Sahip mevcut web hesabı ve MFA ile yayını tamamladı; npm
güvenlik ayarı değiştirilmedi. npm kurulumu Node.js’i güncellemez; sunucu runtime’ını
ayrıca yükseltip uygulamayı yeniden başlatın. Cloud üretim yayını ayrı doğrulanır.

## 0.3.0 published and verified — 2026-10-07 / Yayımlandı ve doğrulandı

**All three MIT packages are published as 0.3.0 (`latest`).** Artifact source
`3684011d71e93021a29e86d500aa428afcfb5ae2` passed
[CI 37579498833](https://github.com/selimeneserd/pulse-sdk/actions/runs/37579498833)
on Node 24.11.1 and 24.20.0. [v0.3.0](https://github.com/selimeneserd/pulse-sdk/releases/tag/v0.3.0)
points to that source. [Publication ledger](docs/evidence/npm-release-0.3.0-20261007.json).
The owner authorized independent SDK implementation and npm publication before
updating the separate private Cloud consumer. No Cloud source, credential,
DB query, UI or proprietary package is included in the public SDK.

- Optional `recordUsage` accepts explicitly reported numeric usage. Missing stays
  null; cache/reasoning remain subsets. Each usage record represents one reported
  model call, separate from handler counts, outcomes and percentiles.
- Async tool scopes correlate local usage without inspecting args/results/prompts
  or inferring host usage. Custom exporters must narrow the event union; collectors
  adopt the new schema plus sibling comparisons before enabling usage.
- Core memory/JSONL/generic HTTP and optional OTel work independently of Cloud.
  No Cloud account, key, default collector, provider SDK or new runtime dependency.
  A core-only registry consumer without MCP passed on both Node versions with
  network disabled during execution.
- **216 tests, 106 packed-consumer commands and 106 registry-consumer commands per
  runtime** passed, including build/types/contracts/conformance, 12 identity
  vectors, source boundaries, standalone usage, real MCP, HTTP, OTel, CLI and bundling.
  All three archive hashes are identical across the matrix and match npm.
- Exact installed baseline and receipts are in `docs/evidence/token-usage-*`.
  The dated benchmark measures the handler path; it makes no usage/provider
  throughput claim. The independent contract/semantics audit found no blocker.
- Initial packed verification found a test-owned JSONL fixture reused across runs;
  resetting it fixed the harness, and both final full runs passed. Two registry
  attempts happened during npm asynchronous processing (exact metadata, then
  install availability); failures are preserved and final clean consumers passed.
- Existing owner authentication was renewed with its existing security key. A
  temporary five-minute challenge cooldown was inadvertently selected during core
  MFA. Follow-up publication waited for expiry and used normal MFA with the option
  unchecked. No persistent security setting or credential was changed.

There are no SDK publication blockers. EN/TR guides explain provider-reported
usage, missing/zero semantics, exporter migration and independence. Cloud remains
private and is updated separately after these publication gates. This receipt-only
follow-up changes no published archive bytes and claims no Cloud production deployment.

**TR:** Üç MIT paket npm'de **0.3.0 / latest** olarak yayımlandı. İki Node sürümünde
216 test, 106 paket ve 106 registry tüketim komutu geçti; arşivler npm ile eşleşti.
MCP olmadan core kullanım testi de geçti. Usage isteğe bağlı; eksik sayılar null,
handler ölçümleri ayrıdır. Ham içerik veya Cloud bağımlılığı eklenmedi. MFA'da
yanlışlıkla seçilen geçici beş dakikalık ertelemenin dolması beklendi; sonraki yayınlar
normal MFA ile yapıldı. Kalıcı güvenlik ayarı değişmedi. Cloud ayrı ve özeldir;
bu belge Cloud üretim deploy'u iddia etmez.

## 0.2.2 published and verified — 2026-09-17 / Yayımlandı ve doğrulandı

**All three MIT packages are published as 0.2.2 (`latest`).** Artifact source
`f4b77537dacb8aa9cea0a06bc6eca3aee8afa289` passed
[CI 35235187160](https://github.com/selimeneserd/pulse-sdk/actions/runs/35235187160)
on Node 24.11.1 and 24.20.0. The [v0.2.2 release](https://github.com/selimeneserd/pulse-sdk/releases/tag/v0.2.2)
points to that exact source. [Publication and integrity ledger](docs/evidence/npm-release-0.2.2-20260917.json).

- **205 tests per runtime**, build, types, contracts, boundaries, conformance and
  12 identity vectors passed. The lower Node runtime was initially absent on this
  Mac; its full checks passed after official Node 24.11.1 was installed.
- **106 packed-consumer commands and 106 registry-consumer commands per runtime**
  passed. All three archive hashes are identical across the runtime matrix and
  match npm. Both registry `latest` tags and exact versions were independently read.
- Publication submissions used the verified core, MCP and optional OTel archives.
  Core became registry-accessible with matching integrity before dependent
  publication authentication. npm asynchronously processed core/MCP; no duplicate
  publication was attempted while waiting for registry availability.
- The existing npm owner session was renewed with its existing passkey. Normal
  package MFA was retained; the optional challenge cooldown was not enabled.
  No Cloud source, credentials or private telemetry were published.

EN/TR guidance and npm discovery metadata are updated. Runtime behavior, public
API, wire schema, third-party dependencies and the compatibility matrix are
unchanged from 0.2.1, apart from reported package-version values. No migration is
required. Cloud deployment evidence belongs to the separate private repository.
This receipt-only follow-up changes no published archive bytes.

**TR:** Üç MIT paket npm'de **0.2.2 / latest** olarak yayımlandı. İki Node
sürümünde 205'er test, 106'şar paket ve 106'şar registry tüketim komutu geçti;
arşiv bütünlükleri eşleşti. GitHub sürümü doğrulanan kaynağa işaret eder. Mevcut
geçiş anahtarı kullanıldı; güvenlik ayarları ve API değişmedi. Cloud ayrı ve özeldir.

## Organic discovery implementation — 2026-09-17 / Organik keşif çalışması

EN/TR README paths now explain the local SDK, verified tutorials and optional
Cloud handoff. Package descriptions and keywords identify MCP analytics,
monitoring, TypeScript and optional OpenTelemetry. GitHub About/topics were
updated with the same scope. Existing live guide URLs are used; no README points
to the new Cloud SDK route before deployment. No runtime, dependency, version,
license or public API changed; no Cloud source was copied into this public repo.

- Node 24.20.0 / pnpm 11.22.0: `pnpm check` passed **205 tests**, build/typecheck,
  core boundaries, conformance and **12 identity vectors**.
- `pnpm verify:pack` passed **106 commands** against all three packages, including
  package contents, metadata, real consumer examples, CLI and offline publication
  dry-runs. [Sanitized evidence](docs/evidence/seo-pack-20260917.json).
- npm publication and production deployment were not performed. Registry 0.2.1
  retains its previously published bytes; edited package metadata requires a
  separately authorized future release. The supported Node matrix is unchanged;
  this task's local run used 24.20.0, with the CI matrix checked after push.

**TR:** EN/TR rehber bağlantıları, paket açıklamaları/anahtar kelimeleri ve GitHub
keşif bilgileri güncellendi. 205 test ve 106 paket tüketim komutu geçti. SDK MIT
ve Cloud’dan bağımsız kaldı. npm yayını veya üretim deploy’u yapılmadı.

## 0.2.1 published and verified — 2026-09-12 / Yayımlandı ve doğrulandı

**All three MIT packages are published on npm as 0.2.1 (`latest`).** The owner authorized Git delivery, publication, README updates and deployment. [Source commit `2756fcd`](https://github.com/selimeneserd/pulse-sdk/commit/2756fcd6310636632c4c7c0b8e244a6e0d601ae8) is pushed; [CI 34676226310](https://github.com/selimeneserd/pulse-sdk/actions/runs/34676226310) passed on Ubuntu with Node 24.11.1 and 24.20.0. The [v0.2.1 release](https://github.com/selimeneserd/pulse-sdk/releases/tag/v0.2.1) includes the final documentation and receipts; package bytes derive from that tested source commit.

- `pnpm check`: **205/205 tests on each supported Node runtime**, with build, types, contracts, boundaries, conformance and identity vectors. Final logs: [24.11.1](docs/evidence/release-0.2.1-check-node24.11.1.txt), [24.20.0](docs/evidence/release-0.2.1-check-node24.20.0.txt).
- Packed consumers passed on both runtimes; all three archive hashes match across the matrix. The npm release used those exact archives in core → MCP → optional OTel order.
- `pnpm verify:registry`: **106 commands passed per runtime**, comparing exact registry integrity before clean npm installation and testing real offline MCP memory/JSONL, installed CLI normal/hoisted/nested resolution, public types, ESM/duplicate packages, OTel and explicit loopback HTTP. [24.11.1 receipt](docs/evidence/release-0.2.1-registry-node24.11.1.json), [24.20.0 receipt](docs/evidence/release-0.2.1-registry-node24.20.0.json), [publication ledger](docs/evidence/npm-release-0.2.1-20260912.json).

EN/TR root and all package READMEs describe exact 0.2.1 installation. No third-party dependency, supported runtime, public signature or wire contract changed; no migration is needed from 0.2.0. The workspace-link lockfile is unchanged and frozen offline installation passed. Existing npm passkey authentication was used; no credential or security setting was replaced. The separate proprietary Cloud repository owns its deployment and live evidence. Independent human/workspace pilots remain pending; automated checks do not establish human acceptance.

TR: Üç MIT paketi npm üzerinde **0.2.1 (`latest`)** olarak yayımlandı; kaynak commit'i pushlandı ve iki Node sürümlü GitHub CI geçti. Her runtime'da205 kaynak testi, gerçek paket tüketimi ve yayın sonrası registry'den temiz kurulumun106 komutu geçti. Arşivler yayımlanan baytlarla eşleşir. EN/TR ve paket README'leri güncellendi. Yeni bağımlılık, destek aralığı veya migration yoktur. Ayrı Cloud deposu kendi deploy/canlı kanıtlarını kaydeder; bağımsız insan pilotları yapılmış sayılmaz.

## Historical local correctness checkpoint / Önceki yerel düzeltme kaydı

### Correctness fixes — 2026-09-12 / Doğruluk düzeltmeleri

**Historical snapshot before the owner-authorized 0.2.1 release: local work was complete; these fixes had not yet been published, pushed or deployed.** Starting HEAD `e304c641f0e09b91b401366e247f73f22550ccfa`, clean working tree. All three reported issues reproduced against real repository code and are fixed with regressions. Source manifests remain 0.2.0; live registry metadata still reports published 0.2.0. Changed local tarballs are development artifacts, not that registry release. See [current implementation evidence](docs/implementation-status.md#correctness-task--2026-09-12).

- `pnpm check`: **205/205 tests on each of Node 24.11.1 and 24.20.0**, plus build, typecheck, public contracts/conformance, strict core import boundaries and 12 identity vectors. No standalone lint script is configured.
- `pnpm verify:pack --evidence …`: **passed on both runtimes**, three packages each; real npm CLI normal/hoisted/nested layouts, offline real MCP memory/JSONL, public types, ESM bundle/duplicate copies, explicit loopback HTTP and pack/publish dry-runs. [24.11.1 evidence](docs/evidence/correctness-packed-node24.11.1.json), [24.20.0 evidence](docs/evidence/correctness-packed-node24.20.0.json). Package hashes match across both runtimes.
- HTTP 120s minimum with 60s per-delay cap: one request, no retry, one retry-budget drop. Real HTTP 200ms/250ms minimums are preserved; partial accepted/duplicate/permanent rejections are removed once. Fake-clock regressions also cover exact boundaries, dates, fractional/huge values and shutdown.
- Existing benchmark completed 84 measurements on Node 24.11.1; no new performance guarantee. `pnpm audit --prod`: no known vulnerabilities at this run. Current code has no new runtime dependencies or wire/API migration; CLI status fields are additive.

**Release blockers/manual gates:** owner-selected unused exact patch version, aligned package/generated/lock metadata and rerun gates for that exact version, separate publication authorization, fresh CI for this change, registry integrity/clean-consumer check after publication, and independent human/workspace acceptance. No current CI or corrected registry-release success is claimed. pnpm-style symlink fixtures are synthetic; no new pnpm end-to-end certification. Cloud ingestion/tenant/quota behavior was not exercised here. [Release steps](docs/migration-release.md), [pending human acceptance](docs/pilots.md).

TR: Üç hata güncel kodda yeniden üretildi ve kapatıldı. İki Node sürümünde 205 test ve gerçek üç tarball tüketicisi geçti. Bu düzeltmeler yalnız yereldir; commit/push/publish/deploy yapılmadı. Manifest 0.2.0 bırakıldı, registry'deki 0.2.0 farklı eski baytlardır. Exact patch seçimi, yayın/CI/registry ve insan kabulü bekliyor; Cloud veya pnpm uçtan uca başarı iddiası yoktur.

## Historical 0.2.0 delivery / Önceki 0.2.0 teslimi

Updated 2026-09-11. **At the 2026-09-11 release, all three MIT packages were published on npm as 0.2.0 (`latest` at that time).** See the [registry consumer evidence](docs/evidence/registry-consumer.json). Release commit [`99d635a`](https://github.com/selimeneserd/pulse-sdk/commit/99d635a57c7d4279ad55b92615ed0ded05a68eb3) is pushed and tagged [`v0.2.0`](https://github.com/selimeneserd/pulse-sdk/releases/tag/v0.2.0). [GitHub CI](https://github.com/selimeneserd/pulse-sdk/actions/runs/34630503040) passed on Ubuntu 24.04 with Node 24.11.1 and 24.20.0, including clean packed consumers. The optional Cloud collector accepted both SDK versions through real public HTTPS, with durable storage and preserved original MCP results.

## Verified implementation

- Independent MIT core with zero third-party runtime dependencies; explicit exporters for memory, JSONL, generic HTTP and optional OpenTelemetry.
- Public event/batch/ack contracts, bounded dispatcher, recovery/lifecycle controls, MCP adapter and EN/TR CLI.
- **133 tests passed on Node 24.11.1 and 24.20.0**, with TypeScript, package builds, public contract conformance, import graph checks and 12 Node/Python identity vectors.
- All three packed packages passed clean consumer installation on both runtimes, including the installed CLI, network-disabled real MCP, HTTP, duplicate package copies and an ESM bundle.
- An 84-run benchmark records CPU, memory, event-loop delay, latency, throughput and overflow/shutdown behavior. It is one-machine evidence, not a universal overhead or zero-loss guarantee.

Detailed scope and original/final test logs: [implementation status](docs/implementation-status.md), [compatibility](docs/compatibility.md), [benchmark](docs/benchmark.md), [packed consumer](docs/evidence/packed-consumer.json).

## Release boundaries

GitHub source and npm publication are separate. The 0.2.0 constructor requires an explicit exporter and is a breaking change from npm 0.1.0. Follow the [migration guide](docs/migration-release.md). The SDK requires no Cloud account, key or subscription for local collection. Cloud is an optional independent consumer and remains proprietary.

No Python SDK, browser/Edge/CJS support, arbitrary MCP versions, external host certification or successful human pilots are claimed. GitHub private vulnerability reporting is enabled and verified; see [SECURITY.md](SECURITY.md). Real customer pilots remain pending.

## Historical 0.2.0 Turkish summary / Önceki Türkçe özet

**11 Eylül 2026 kaydında üç MIT paketi npm üzerinde 0.2.0 olarak yayımlandı; o tarihte `latest` buydu.** SDK kaynakları GitHub’a gönderildi; Ubuntu üzerinde iki Node sürümünün CI kontrolleri geçti. Ayrı Cloud servisi dağıtıldı; iki SDK sürümüyle gerçek genel HTTPS akışı, kalıcı kayıt ve özgün MCP sonucu doğrulandı.

İki Node sürümünde 133 test, tip/build kontrolleri, üç gerçek paket tüketicisi, çevrimdışı MCP, HTTP, CLI ve kimlik vektörleri geçti. Yerel kullanım Cloud hesabı veya anahtarı istemez. Yeni kurucu açık exporter gerektirir; Daha geniş runtime desteği ve kullanıcı pilotları doğrulanmış sayılmaz.
