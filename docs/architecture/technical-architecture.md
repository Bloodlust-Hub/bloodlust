# Hemorva

## Technical Architecture & Engineering Specification

**Repository:** `Hemorva-HQ/hemorva`\
**Lokasi kerja lokal:** folder `bloodlust/`\
**Project type:** Native backend framework for the Blood programming
language\
**Document status:** Architecture proposal / pre-implementation RFC\
**Version:** 0.4.0-draft (revisi 2026-12-31)\
**Baseline terverifikasi:** Blood 0.0.28 (`blood --version`:
`blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)`)

------------------------------------------------------------------------

## Document purpose

Dokumen ini mengonsolidasikan visi, keputusan arsitektur, rancangan
package, public API, runtime model, internal contracts, roadmap, serta
risiko teknis Bloodlust menjadi satu spesifikasi kerja.

Hemorva dirancang sebagai **minimalist HTTP framework dengan Fluent
API dan fondasi modular untuk backend application development**.
Framework ini memanfaatkan kemampuan native Blood, bukan menggantikan
standard library atau membangun ulang primitive yang sudah disediakan
oleh ekosistem Blood.

Dokumen ini merupakan rancangan arsitektur. Contoh kode, nama method,
package manifest, dan API yang ditampilkan adalah **proposal
konseptual** sampai diverifikasi dan diuji terhadap compiler serta
package Blood yang benar-benar tersedia. Jangan menganggap contoh
tersebut sebagai API Blood yang sudah valid.

**Revisi 0.4.0-draft (2026-12-31)** mengunci peta repo multi-repo
(Bab 39): `hemorva` publik sejak `0.0.1`, `website` di
Cloudflare Pages, `skills` + `awesome-bloodlust` di `0.1.0`,
`bloodlust-cli` sesudah `0.1.0`. Revisi 0.3.0-draft menambahkan Bab 38 (scaffold/`init`
`bloodlust create`, ala `bun create elysia`, di atas `blood new` yang
terbatas). Revisi 0.2.0-draft mengunci struktur repo (satu repo
workspace, mulai satu package), milestone `0.1.0`, dan kebijakan
versi (1.0.0 hanya setelah Blood v1 stabil). Revisi sebelumnya
(0.1.1-draft, 2026-12-30) menyelaraskan dokumen dengan hasil
eksperimen Phase 0 di Blood 0.0.28. Proposal yang bertentangan dengan
compiler/package nyata ditandai `Proposal`/`PoC pending`, diganti pola
terverifikasi, atau dinyatakan ditolak. Bagian yang sudah terbukti
ditandai `Verified` pada tabel baseline di bawah.

------------------------------------------------------------------------

## Baseline eksperimen terverifikasi (Phase 0)

Eksperimen berikut sudah lolos `blood check`, `blood test`,
`blood lint`, `blood build`, dan smoke-test HTTP nyata (curl) pada
Blood 0.0.28:

| Eksperimen | Lokasi | Membuktikan | Status |
|---|---|---|---|
| CRUD Produk | `examples/rest-api/main.blood` | `@derive(http.Api)` service + `layer Live needs { sql.Db }`, SQLite via `sql.sqlite.Open`, `DocsApp` wrapper (`/openapi.json`, `/docs`), test `http.Call.Loopback`, fingerprint `cargo`-free build binary | Verified |
| Auth JWT | `examples/authentication/main.blood` | Register/login/me, Argon2id (`crypto.Unaudited`), JWT HS256 (`pkg jwt`), header `Authorization` bearer, `http.TestServer` + `http.Exchange.FromApp` | Verified (experiment) |

Catatan baseline:

- Toolchain terpasang di `~/.blood/bin/blood`; sesi shell harus
  mengekspor `PATH="$HOME/.blood/bin:$PATH"` bila `blood` belum ada
  di `PATH`.
- Package dipakai persis seperti di manifest hasil `blood pkg lock`:
  `http`, `sql`, `sql.sqlite` (CRUD) dan `crypto`, `jwt` (auth).
  Bila kode merujuk `sql.*` secara langsung, `sql` harus menjadi
  direct `Dep`, bukan hanya transitif via `sql.sqlite`.
- Crypto/TLS Blood masih **unaudited pre-alpha**. JWT/Argon2 di
  eksperimen membuktikan API bekerja, bukan keamanan produksi.

------------------------------------------------------------------------

**Catatan rename (2026-12-31):** Produk yang sebelumnya disebut Bloodlust/Bloodlust-Hub di dokumen ini telah diganti namanya menjadi Hemorva (org `Hemorva-HQ`, repo `hemorva`, package `hemorva`). Domain utama yang direncanakan adalah `hemorva.com` (pembelian ditunda sampai dana tersedia). Rujukan `Bloodlust` yang tersisa di badan dokumen adalah catatan sejarah revisi v0.0.1.

## Status konvensi

Istilah berikut digunakan sepanjang dokumen:

-   **MUST**: persyaratan wajib untuk implementasi yang mengklaim sesuai
    spesifikasi ini.
-   **SHOULD**: rekomendasi kuat; penyimpangan perlu alasan teknis.
-   **MAY**: pilihan opsional.
-   **Proposal**: desain yang belum dibuktikan pada compiler atau
    runtime Blood.
-   **Verified**: sudah diuji terhadap versi Blood yang dipatok dan
    memiliki test yang dapat diuji ulang. Pada dokumen ini
    `Verified` selalu merujuk Blood 0.0.28 dan eksperimen pada tabel
    baseline di atas, kecuali dinyatakan lain.

------------------------------------------------------------------------

# 1. Executive Summary

## 1.1 Visi

Hemorva adalah framework backend native untuk Blood yang menawarkan
pengalaman pengembangan HTTP API sederhana, tetapi tetap menyediakan
jalur evolusi menuju aplikasi backend yang lebih kompleks.

Developer seharusnya dapat membuat endpoint sederhana dengan beberapa
baris kode, lalu menambahkan database, authentication, background
worker, scheduler, realtime, observability, dan integrasi lain tanpa
harus mengganti mental model framework.

## 1.2 Positioning

**Minimalist native backend framework for Blood.**

Karakter utama:

1.  **Minimalist public API** --- API inti kecil, konsisten, dan mudah
    dipahami.
2.  **Explicit-first developer experience** --- API utama adalah
    service/layer + `provide` yang terverifikasi; fluent builder
    hanya Proposal sampai PoC compiler membuktikannya (ADR-002).
3.  **Balanced abstraction** --- abstraksi untuk kebutuhan backend umum,
    tanpa menghilangkan akses ke kemampuan native Blood.
4.  **Modular packages** --- fitur tambahan dipisahkan agar tidak
    menjadi dependency wajib.
5.  **Native execution model** --- memanfaatkan ownership, structured
    concurrency, typed effects/capabilities, dan compile-time facilities
    Blood jika didukung.
6.  **Multiple execution modes** --- HTTP, worker, scheduler, combined,
    serta multi-process deployment.
7.  **Predictable behavior** --- error, lifecycle, cancellation,
    resource ownership, dan shutdown harus eksplisit.

## 1.3 Prinsip arsitektur

-   Core framework harus tetap kecil.
-   Modul tidak boleh membuat core bergantung pada seluruh fitur
    backend.
-   Public API yang ergonomis tidak boleh menghasilkan internal runtime
    yang opaque.
-   Bloodlust tidak boleh mengimplementasikan ulang primitive Blood
    tanpa alasan yang terukur.
-   Resource lifecycle harus jelas: siapa membuat, memakai, dan menutup
    resource.
-   Concurrency harus memiliki batas, cancellation, dan backpressure.
-   Kompatibilitas versi Blood harus dinyatakan dan diuji.
-   Security-sensitive functionality tidak boleh mengandalkan
    implementasi yang belum diaudit.
-   Benchmark harus mengukur workload nyata, bukan hanya angka
    request-per-second.
-   Fitur advanced masuk setelah fondasi HTTP dan contract stabil.

------------------------------------------------------------------------

# 2. Goals, Non-goals, dan Success Criteria

## 2.1 Goals

Bloodlust bertujuan untuk:

-   Menyediakan HTTP framework dengan API yang ringkas.
-   Menyediakan routing, middleware, request context, response helpers,
    dan lifecycle.
-   Mendukung backend modular dari REST API sederhana sampai aplikasi
    dengan worker.
-   Mengintegrasikan package Blood yang relevan melalui adapter yang
    terdefinisi.
-   Menyediakan validation, serialization, database integration,
    authentication, cache, storage, dan observability sebagai modul.
-   Mendukung background jobs, scheduling, event handling, serta
    realtime pada tahap lanjutan.
-   Memanfaatkan kemampuan Blood untuk correctness dan resource
    management.
-   Menyediakan testing utilities yang konsisten.
-   Menyediakan dokumentasi, contoh, benchmark, dan compatibility
    policy.

## 2.2 Non-goals

Bloodlust tidak bertujuan untuk:

-   Menjadi full-stack web framework dengan frontend rendering sebagai
    fokus utama.
-   Menggantikan Blood standard library.
-   Menjadi ORM besar yang memaksa satu database model.
-   Menyediakan distributed infrastructure lengkap pada versi awal.
-   Menjamin performa terbaik tanpa benchmark.
-   Menyediakan sandbox keamanan hanya dengan dependency injection atau
    capability graph.
-   Mengabstraksi semua primitive Blood sehingga developer tidak dapat
    mengakses low-level API.
-   Mengimplementasikan semua fitur secara bersamaan pada rilis pertama.

## 2.3 Success criteria

Rilis awal dianggap berhasil apabila:

-   Aplikasi Hello World dapat dibuat dengan entry point sederhana.
    **Status:** Verified sebagai pola service + `provide` + `http.serve`
    (bukan `App.new()`/`app.listen()`).
-   Router mendukung method, path parameter, wildcard, dan route group.
    **Status:** method + `{param}` Verified; wildcard/group adalah
    fitur upstream `http` (`/*path`, `@http.mount`, `@http.Api(prefix:)`)
    yang belum dipakai eksperimen — PoC pending.
-   Middleware memiliki contract yang terdokumentasi dan test.
    **Status:** wrapper `http.App` Verified via `DocsApp`; CORS/logger
    masih PoC pending.
-   Error handler konsisten.
    **Status:** Verified via `impl http.Status` + `fails { ApiErr }`.
-   Lifecycle startup dan shutdown dapat diuji.
    **Status:** startup + cleanup scope-exit Verified; graceful
    shutdown via signals masih PoC pending.
-   HTTP adapter tidak membocorkan detail implementasi ke seluruh
    package.
    **Status:** partially — v1 sengaja tipis (lihat Bab 8).
-   Tidak ada dependency database, auth, queue, atau observability yang
    wajib pada core.
    **Status:** Verified pada kedua eksperimen (core HTTP saja cukup
    untuk CRUD; SQL/JWT adalah layer terpisah).
-   Contoh REST API dapat dijalankan pada versi Blood yang dipatok.
    **Status:** Verified (`examples/rest-api`, `examples/authentication`).
-   Dokumentasi membedakan API stabil, experimental, dan proposal.
    **Status:** dokumen ini; implementasi menyusul.
-   Benchmark dasar dapat direproduksi.
    **Status:** belum dikerjakan.

------------------------------------------------------------------------

# 3. Architectural Decision Records

## ADR-001 --- Minimalist HTTP Framework

**Status:** Accepted as direction

Bloodlust memposisikan dirinya sebagai minimalist HTTP framework, bukan
framework backend monolitik.

### Keputusan

Core berfokus pada:

-   Application
-   HTTP integration
-   Router
-   Context
-   Middleware
-   Error handling
-   Configuration
-   Lifecycle

Fitur di luar daftar tersebut disediakan melalui modul.

### Alasan

-   Entry point aplikasi tetap sederhana.
-   Pengguna dapat mengadopsi framework tanpa harus mengadopsi seluruh
    ekosistem.
-   Core lebih mudah diuji dan distabilkan.
-   Package boundaries dapat berkembang tanpa mengubah mental model
    dasar.

### Konsekuensi

-   Modul harus memiliki dependency contract yang jelas.
-   Dokumentasi perlu menjelaskan modul mana yang diperlukan untuk
    setiap fitur.
-   Integrasi antar-modul perlu compatibility testing.

## ADR-002 --- Fluent Public API

**Status:** Revised 2026-12-30 — primary API diganti pola terverifikasi;
fluent builder tetap menjadi Proposal

### Keputusan

Primary public API adalah komposisi native Blood yang sudah terbukti
compile dan jalan di Blood 0.0.28:

-   Endpoint dideklarasikan sebagai `service` dengan
    `@derive(http.Api)` (atribut method/path/body/header).
-   Perilaku diimplementasikan sebagai `layer ... needs { ... }`.
-   Komposisi dilakukan dengan blok `provide { ... }` di `main`.
-   Server dijalankan dengan `http.serve(port)` dari package `http`.

Bentuk fluent berbasis closure seperti `app.get(path, fn(ctx) { ... })`
**ditolak sebagai primary API**. Alasannya teknis, bukan preferensi:

-   Stored closure di Blood tidak dapat meng-capture environment;
    handler yang menyimpan closure di dalam `App` tidak sejalan
    dengan model tersebut.
-   Tidak ada tipe `App`/`Context` di package `http`; meniru API
    framework lain akan memaksa abstraksi baru yang bertentangan
    dengan ADR-003 dan ADR-006.

Fluent builder (misalnya chaining registrasi dengan receiver `mut`)
tetap **Proposal**. Ia hanya boleh diadopsi bila PoC compiler
membuktikan receiver, ownership, dan return type-nya aman. Bila
lolos, fluent paling jauh menjadi gula komposisi (layer/route table),
bukan registry handler berbasis closure.

### Batasan

-   Tidak semua API harus chainable.
-   Operasi yang gagal harus mengembalikan atau mempropagasikan error
    secara eksplisit (`fails` + `?`/`fail`).
-   Resource lifecycle tidak boleh disembunyikan di balik chain.
-   API tidak boleh memerlukan mutable global state.
-   Return type harus dirancang berdasarkan kemampuan compiler Blood.

### Konsekuensi

Contoh pada Bab 6 memakai pola `@derive(http.Api)` + `layer` +
`provide`. Setiap sketch fluent lama dihapus dari dokumen ini; yang
tersisa hanyalah proposal berlabel eksplisit sampai PoC selesai.

## ADR-003 --- Balanced Abstraction

**Status:** Accepted

Bloodlust menyediakan abstraksi untuk kebutuhan backend umum, tetapi
mempertahankan escape hatch ke Blood.

### Keputusan

-   Gunakan wrapper yang tipis di atas primitive Blood jika primitive
    tersebut sudah memenuhi kebutuhan.
-   Tambahkan abstraction baru hanya jika memberi manfaat nyata.
-   Sediakan akses low-level pada boundary yang terdokumentasi.
-   Hindari duplikasi HTTP, SQL, crypto, concurrency, dan serialization
    primitives.

### Konsekuensi

Developer dapat menggunakan API tingkat tinggi untuk kasus umum dan
native API untuk kasus khusus. Framework harus menjelaskan kapan
penggunaan low-level API memengaruhi portability atau lifecycle.

## ADR-004 --- Modular Packages

**Status:** Accepted

Fitur Bloodlust dipisahkan ke package yang memiliki tanggung jawab
tunggal.

### Keputusan

-   Core tidak bergantung pada optional modules.
-   Modul boleh bergantung pada core dan modul foundational.
-   Dependency antar-modul harus satu arah dan tidak circular.
-   Public entry point boleh menyediakan facade untuk modul populer
    tanpa menjadikannya dependency wajib.

## ADR-005 --- Multiple Runtime Modes

**Status:** Accepted as architectural goal

Bloodlust mendukung beberapa execution mode:

-   HTTP-only
-   Worker-only
-   Scheduler-only
-   Combined
-   Multi-process deployment

### Keputusan

Gunakan satu application lifecycle model dengan runtime components yang
dapat dipilih.

### Batasan

Combined mode bukan berarti semua workload harus berjalan dalam satu
proses. Multi-process deployment tetap menjadi opsi utama ketika
isolation, scaling, atau reliability menuntutnya.

## ADR-006 --- Blood-first Integration

**Status:** Accepted, subject to version audit

Bloodlust mengintegrasikan package Blood yang tersedia daripada
mengimplementasikan ulang primitive.

Setiap integrasi harus diverifikasi pada versi Blood yang dipatok.
Dokumentasi yang berubah cepat tidak boleh dianggap sebagai
compatibility guarantee.

------------------------------------------------------------------------

# 4. System Context dan Layered Architecture

## 4.1 High-level architecture

``` text
┌───────────────────────────────────────────────────────┐
│                    Application Code                   │
│ Routes · Controllers · Services · Modules             │
└───────────────────────────┬───────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────┐
│                  Bloodlust Public API                 │
│ App · Fluent Router · Middleware · Context · Helpers  │
└───────────────────────────┬───────────────────────────┘
                            │
┌───────────────────────────▼───────────────────────────┐
│                    Bloodlust Core                     │
│ Lifecycle · Error Model · Config · Runtime Registry   │
│ Dependency Composition · Request Pipeline             │
└───────────────┬───────────────────────────┬───────────┘
                │                           │
┌───────────────▼────────────┐  ┌───────────▼───────────┐
│    Optional Bloodlust      │  │   Blood Integration   │
│    Modules                 │  │   Adapters             │
│                            │  │                       │
│ DB · Auth · Cache · Queue  │  │ HTTP · SQL · Redis    │
│ Storage · Realtime · etc.  │  │ MCP · gRPC · std      │
└────────────────────────────┘  └───────────────────────┘
```

## 4.2 Layer responsibilities

### Application layer

Berisi kode aplikasi:

-   Route declarations
-   Controllers/handlers
-   Domain services
-   Application services
-   Repository implementations
-   Application-specific middleware
-   Worker handlers

Layer ini tidak boleh bergantung pada internal implementation detail
router.

### Public API layer

Menyediakan interface yang digunakan developer:

-   `App`
-   `Context`
-   Route registration
-   Middleware registration
-   Response helpers
-   Runtime configuration

Public API harus menjadi boundary stabil yang memisahkan aplikasi dari
internal implementation.

### Core layer

Mengatur:

-   Application configuration
-   Lifecycle
-   Runtime component registry
-   Error contracts
-   Middleware pipeline
-   Shared abstractions
-   Dependency composition

Core tidak boleh mengimpor database driver, Redis client, atau package
optional lainnya.

### Optional modules

Menyediakan fitur backend tambahan. Setiap modul memiliki:

-   Public API
-   Internal implementation
-   Dependency declaration
-   Lifecycle integration bila diperlukan
-   Tests
-   Documentation
-   Compatibility declaration

### Blood integration layer

Menjembatani API Blood dengan interface internal Bloodlust. Adapter ini
menjaga agar detail package Blood tidak menyebar ke seluruh codebase.

------------------------------------------------------------------------

# 5. Repository dan Package Architecture

## 5.1 Repository identity

``` text
Organization: Bloodlust-Hub
Repository:   Bloodlust (https://github.com/Hemorva-HQ/hemorva)
Lokasi kerja lokal: folder hemorva/
Model: satu repo workspace Blood, mulai dari satu package,
       pecah belakangan bila pertumbuhan menuntut (keputusan 2026-12-31)
```

Nama produk adalah **Bloodlust**. Nama organisasi/repository tetap
mengikuti pilihan `Bloodlust-Hub` sampai diputuskan berbeda.

Repo remote `Hemorva-HQ/hemorva` adalah rumah permanen
framework. Pengembangan lokal dilakukan di folder `bloodlust/`
yang nantinya di-push ke repo tersebut. Eksperimen Phase 0
(`examples/rest-api/`, `examples/authentication/` di workspace root) adalah kandidat
isi `examples/` dan tidak ditulis ulang dari nol; keduanya
dipindahkan/dirapikan saat Phase 1 dimulai.

Bila kelak diperlukan repo tambahan di organisasi yang sama
(misalnya `bloodlust-cli`, `website`, `skills`, atau
`awesome-bloodlust` -- peta lengkap dan urutan kelahirannya di Bab 39),
repo `bloodlust` tetap menjadi sumber framework. Repo lain hanya
berisi aplikasi/contoh dan mengimpor `bloodlust` lewat
`blood pkg add` (`.Blood` atau `.Git { rev: ... }`), bukan
copy-paste kode framework.

------------------------------------------------------------------------

## 5.2 Repository layout (bertahap)

Struktur berikut adalah **target state**, bukan struktur yang harus
dibuat sekaligus. Urutan pembangunannya mengikuti milestone versi
(Bab 29 dan Bab 37):

**Tahap A -- `0.0.x` (fondasi): satu package.**

``` text
bloodlust/
|-- README.md  LICENSE  CHANGELOG.md  SECURITY.md  CONTRIBUTING.md
|-- workspace.blood            <- members: ["packages/*", "examples/*"]
|-- package.blood              <- toolchain pinned (mis. "0.0.28")
|-- packages/
|   `-- bloodlust/             <- SATU package awal: core + adapter HTTP
|       |-- package.blood
|       |-- src/               <- pola derive + provide + DocsApp
|       |-- *_tests.blood      <- test berdampingan (gaya Blood)
|       `-- README.md
|-- examples/
|   |-- hello-world/           <- pola Notes terverifikasi
|   |-- rest-api/              <- dari rest-api
|   `-- authentication/        <- dari authentication
|-- docs/
|   |-- architecture/          <- dokumen ini + decisions/ (ADR per file)
|   |-- internals/             <- blood-compatibility.md (tabel Verified)
|   `-- guides/                <- getting-started, testing, deployment
|-- benchmarks/
`-- .github/workflows/         <- blood check/test/lint/build (matrix toolchain)
```

**Tahap B -- `0.1.x` ke atas: package opsional lahir bila kontrak stabil.**

``` text
packages/
|-- bloodlust/     <- fasad publik (selalu ada)
|-- http/          <- dipecah dari bloodlust/ bila adapter tumbuh
|-- sqlite/        <- integrasi sql.sqlite (setelah core stabil)
|-- auth/          <- integrasi jwt/crypto (setelah core stabil)
`-- ...            <- queue/scheduler/cache/dll hanya setelah PoC lolos
```

Aturan main:

-   Tidak membuat folder `packages/{queue,scheduler,realtime,...}`
    sebelum PoC masing-masing lolos (Bab 30).
-   Contoh adalah member workspace, bukan folder lepas, supaya ikut
    ter-check oleh CI.
-   Test file Blood berdampingan dengan sumber (`foo_tests.blood`),
    mengikuti konvensi Blood -- bukan folder `tests/` terpisah ala
    bahasa lain.
-   `workspace.blood` mengelompokkan member; `package.lock`
    mengunci versi upstream (`http`, `sql`, `jwt`, dst).

Alasan satu-package-dulu: Blood masih pre-alpha. Memaksa 20 package
sejak awal akan mengunci batas package sebelum API stabil.

Inspirasi pembanding (bukan untuk ditiru mentah):

-   **Hono** -- monorepo dengan inti kecil (`src/`) dan `adapters/`
    per runtime. Pelajaran: inti kecil, adapter terpisah.
-   **Elysia** -- monorepo ramping (`src/`, `example/`, `test/`)
    plus `AGENTS.md`/`AI_POLICY.md`. Pelajaran: sedikit folder,
    disiplin test dan panduan agent.
-   **Fiber (Go)** -- folder fitur sejajar (`middleware/`, `binder/`,
    `client/`) dengan test berdampingan dan `Makefile`. Pelajaran:
    fitur sebagai folder sejajar, test dekat kode -- sejalan dengan
    konvensi Blood di atas.

## 5.3 Package responsibility matrix

  ------------------------------------------------------------------------
  Package               Responsibility                    Core dependency?
  --------------------- --------------------- ----------------------------
  `bloodlust`           Public facade and                      Entry point
                        convenient imports    

  `core`                App, lifecycle,                                Yes
                        config, errors,       
                        registry              

  `http`                Blood HTTP adapter                    Yes for HTTP
                        and request/response  
                        integration           

  `router`              Route declaration and                 Yes for HTTP
                        matching              

  `middleware`          Middleware contracts                  Yes for HTTP
                        and pipeline          

  `validation`          Input validation                                No

  `serialization`       JSON and other                                  No
                        encodings             

  `database`            Database abstraction                            No
                        and transaction       
                        integration           

  `auth`                Authentication and                              No
                        authorization         

  `security`            Security-oriented                               No
                        helpers and policies  

  `cache`               Cache contract and                              No
                        adapters              

  `queue`               Job and consumer                                No
                        abstractions          

  `scheduler`           Scheduled execution                             No

  `events`              In-process and                                  No
                        adapter-backed events 

  `realtime`            WebSocket and SSE                               No
                        helpers               

  `storage`             Object and file                                 No
                        storage abstraction   

  `observability`       Logging, metrics,                               No
                        tracing integration   

  `openapi`             API schema generation                           No
                        and export            

  `testing`             Test client,                           Development
                        fixtures, assertions  

  `integrations/*`      Concrete                                        No
                        external/Blood        
                        package adapters      
  ------------------------------------------------------------------------

## 5.4 Dependency direction

Allowed dependency direction:

``` text
bloodlust facade
    ├── core
    ├── http
    ├── router
    └── middleware

optional module
    ├── core contracts
    └── relevant Blood package adapter

integration package
    ├── module contract
    └── concrete Blood package
```

Disallowed patterns:

-   `core` importing `database`.
-   `router` importing `auth`.
-   `http` importing `queue`.
-   `auth` importing application-specific controller code.
-   A low-level package importing the public facade.
-   Circular dependency between modules.
-   Optional module registration mutating global state.

## 5.5 Package stability levels

Every package should declare one of these states:

-   **Experimental** --- API may change without compatibility promise.
-   **Preview** --- API is usable but may change between minor releases.
-   **Stable** --- follows the project's compatibility policy.
-   **Deprecated** --- replacement and removal schedule documented.

A package's stability must be stated in its README and release notes.

------------------------------------------------------------------------

# 6. Public API Design

## 6.1 API design goals

The public API should be:

-   Readable from top to bottom.
-   Consistent across HTTP methods.
-   Easy to compose.
-   Explicit about errors.
-   Compatible with Blood ownership and concurrency semantics.
-   Minimal in its required imports.
-   Extendable without breaking basic use cases.

## 6.2 Hello World --- pola terverifikasi

Pola berikut adalah bentuk yang terbukti compile dan jalan pada
Blood 0.0.28 (diringkas dari `examples/rest-api`):

``` blood
namespace app

@derive(std.Json, Eq, Show)
pub struct Note {
    pub id: i64,
    pub text: str,
}

@derive(std.Json)
pub struct NoteDraft {
    pub text: str,
}

@derive(Copy)
pub enum ApiErr { NotFound, Validation, Internal }

impl http.Status for ApiErr {
    fn status(e: Self) -> u16 {
        match e {
            ApiErr.NotFound => 404u16,
            ApiErr.Validation => 422u16,
            ApiErr.Internal => 500u16,
        }
    }
}

@derive(http.Api)
pub service Notes {
    @http.get(path: "/health", public: true)
    fn health() -> str

    @http.get(path: "/notes")
    fn list() -> Vec<Note> fails { ApiErr }

    @http.post(path: "/notes", status: 201)
    @http.body(draft)
    fn create(draft: NoteDraft) -> Note fails { ApiErr }
}

layer Notes.Live: Notes needs { sql.Db } {
    fn health() -> str { "ok" }
    fn list() -> Vec<Note> fails { ApiErr } { [] }
    fn create(draft: NoteDraft) -> Note fails { ApiErr } {
        if draft.text.is_empty() { fail ApiErr.Validation }
        Note { id: 1, text: draft.text.clone() }
    }
}

pub fn main() fails { std.sys.IoError, http.RouteConflict, sql.Error } {
    provide { std.sys.Host } {
        provide {
            sql.sqlite.Open("app.db", .{}),
            Notes.Live, Notes.Http.App,
        } {
            sql.exec_script("CREATE TABLE IF NOT EXISTS notes(id INTEGER PRIMARY KEY AUTOINCREMENT, text TEXT NOT NULL)")?
            http.serve(8080u16)?
        }
    }
}
```

Tidak ada `App.new()`, `app.listen()`, atau handler closure dalam
pola ini. Endpoint adalah deklarasi service; komposisi adalah blok
`provide`; eksekusi adalah `http.serve`.

## 6.3 Route registration

Registrasi route terjadi lewat atribut `@http.get/post/put/patch/delete`
(serta `head`/`options`/`query`/`connect`/`trace` di upstream) pada
fungsi-fungsi di dalam service `@derive(http.Api)`. Path memakai
sintaks `{param}` ala OpenAPI, bukan `:param`.

Requirements:

-   Method matching harus deterministik (dijamin router upstream).
-   Duplicate route harus gagal saat finalisasi: `compile_app`/`serve`
    me-build `Router` dan gagal dengan `http.RouteConflict`
    sebelum traffic dilayani.
-   Unsupported method dijawab `405` upstream dengan header `Allow`.
-   Path normalization, trailing slash, dan percent-encoding mengikuti
    package `http`; Bloodlust mendokumentasikan perilaku upstream,
    bukan mendefinisikan ulang.
-   Route conflict detection terjadi saat `RouterBuilder.compile()`
    dipanggil oleh `http.serve` — sedini mungkin tanpa mengubah
    model komposisi `provide`.

## 6.4 Route parameters

Parameter path bertipe (`{id}` menjadi `id: i64`/`u64` pada signature
service). Ekstraksi dan konversi nilai dilakukan derive; nilai yang
tidak dapat dikonversi gagal sebagai error parameter upstream
sebelum handler dipanggil.

Parameter requirements:

-   Missing parameter harus menjadi error eksplisit, bukan default
    arbitrer. Pada pola terverifikasi, sumber kebenaran adalah
    signature fungsi service.
-   Decoding rules mengikuti package `http` dan harus didokumentasikan
    sebagai perilaku upstream.
-   Invalid encoding harus menghasilkan error terdefinisi (route
    tidak cocok / `404`, atau error parameter).
-   Typed extraction sudah tersedia lewat tipe signature; validasi
    semantik tambahan adalah tanggung jawab layer handler.
-   Wildcard capture memakai pola upstream `/*path`; perilaku
    capture mutlak-tidak-relatif harus dicatat di PoC Bloodlust
    sebelum diklaim.

## 6.5 Query parameters

Eksperimen Phase 0 belum memakai query parameter. Mekanisme upstream
yang tersedia dan harus di-PoC sebelum diklaim sebagai API
Bloodlust:

-   `@http.query_params(key: "wire_name")` untuk parameter lepas
    bertipe `T`, `Option<T>`, atau `Vec<T>`.
-   `@http.query_struct(page)` dengan struct `@derive(http.Query)`.

Requirements (tetap berlaku sebagai target):

-   Repeated query key semantics harus didefinisikan (upstream
    menyediakan `@http.last_wins` untuk nilai terakhir).
-   Missing values harus dapat dibedakan dari empty values
    (`Option<T>` untuk missing).
-   Type conversion errors harus eksplisit.

## 6.6 Request body

Body JSON dideklarasikan dengan `@http.body(param)` pada parameter
service; derive men-decode body menjadi tipe struct
`@derive(std.Json)`. Body yang bukan JSON valid untuk tipe tersebut
dijawab `422` upstream. Raw body tersedia lewat `@http.raw_body`
untuk kasus seperti verifikasi signature webhook.

Requirements:

-   Body parsing harus menghormati size limit upstream
    (`BodyPlan`/`max_body` per-route; default server `Config`).
-   Content-Type handling deterministik mengikuti package `http`.
-   Malformed JSON adalah client error (`422`), bukan internal error.
-   Media type yang tidak didukung harus dapat dibedakan.
-   Streaming body (tanpa buffering penuh) adalah fitur upstream
    terpisah; klaim Bloodlust menunggu PoC streaming.
-   Body tidak boleh dikonsumsi dua kali kecuali implementasi
    upstream mendukung replay/buffering.

## 6.7 Response helpers

Pada pola terverifikasi tidak ada objek `ctx`. Handler mengembalikan
nilai bertipe; derive mengubahnya menjadi response:

-   Return value polos (`str`, struct `std.Json`, `Vec<T>`) menjadi
    `200` (atau `status:` pada atribut route).
-   `@http.post(path: ..., status: 201)` menetapkan status sukses.
-   `With<T>` membungkus body dengan status/header tambahan.
-   Escape hatch manual tersedia lewat layer `http.App`
    (`http.Response.text/json/status/empty`, lihat Bab 8 dan 11).

Response requirements:

-   Status dan headers harus ditetapkan sebelum response commitment.
-   Content-Type defaults mengikuti package `http`
    (teks/JSON sesuai tipe return).
-   Response serialization errors harus terpropagasi sebagai
    failure eksplisit.
-   Streaming responses hanya diklaim setelah PoC (lihat 8.5).
-   Perilaku HEAD mengikuti upstream: route GET menjawab HEAD tanpa
    body.
-   No-content (`()`/`Response.empty`) tidak boleh memancarkan body.

## 6.8 Route groups

Group pada pola terverifikasi bukan closure `app.group(...)`,
melainkan:

-   `@http.Api(prefix: "/api/v1")` pada service untuk prefiks statis.
-   `@http.mount(path: "/orgs/{org}/items")` untuk men-mount service
    anak di bawah parameter induk.

Middleware inheritance mengikuti urutan komposisi `provide` dan
wrapper `http.App` (Bab 11), bukan lexical nesting closure.
Group-local configuration tidak bocor karena prefiks dan mount
adalah deklarasi compile-time pada service.

## 6.9 Fluent API versus explicit API

Explicit API (Bab 6.2) adalah primary surface dan sudah Verified.
Fluent chaining adalah Proposal opsional yang hanya boleh
diperkenalkan setelah PoC compiler membuktikan:

-   receiver `mut` dapat di-chain tanpa melanggar ownership,
-   tidak ada stored closure yang meng-capture environment,
-   resource lifecycle tetap eksplisit (tidak disembunyikan chain).

Sampai PoC tersebut ada, dokumen ini tidak menjanjikan
`app.use(...).get(...)` atau bentuk chain lain.

## 6.10 API consistency rules

-   HTTP method helpers should share consistent signatures.
-   Middleware registration should use one consistent contract.
-   Error-returning operations should use consistent error semantics.
-   Naming should use one convention throughout the public API.
-   Avoid multiple methods that perform the same task with subtly
    different behavior.
-   Prefer explicit option structs/configuration objects for growing
    configuration surfaces.
-   Avoid positional arguments when multiple adjacent values have
    similar types.

------------------------------------------------------------------------

# 7. Application Core

## 7.1 Komposisi aplikasi (pengganti `App`)

Tidak ada tipe `App` global. Peran composition root dimainkan oleh
blok `provide` di `main`:

-   Layer service aplikasi (`X.Live`) menyediakan service domain.
-   `X.Http.App` (hasil derive) menyediakan `http.App` untuk service X.
-   Layer infrastruktur (`sql.sqlite.Open(...)`, `crypto.Unaudited`)
  menyediakan service platform.
-   `std.sys.Host` menyediakan seluruh host services.

`provide` adalah composition root. Bloodlust tidak menambahkan
global service locator di atasnya; bila kelak ada fasad tipis, ia
hanya boleh menyusun urutan `provide` yang sama, bukan registry
baru.

## 7.2 Registration and execution phases

Lifecycle aktual pada Blood 0.0.28:

``` text
main start
  |
  v
provide { std.sys.Host }        -- host services tersedia
  |
  v
provide { Db, X.Live, X.Http.App, ... }
  |  -- layer diinisialisasi; defer cleanup terdaftar
  v
sql.exec_script(DDL)            -- skema (idempotent IF NOT EXISTS)
  |  -- kegagalan di sini = StartFailed: scope provide keluar
  v
http.serve(port)                -- compile_app() -> Router, lalu bind
  |  -- RouteConflict mengakhiri main sebelum traffic dilayani
  v
Running (request loop upstream)
  |
  v
serve mengembalikan / proses berhenti
  |  -- defer di dalam layer berjalan; provide scope keluar
  v
Stopped
```

Implikasi penting:

-   "Finalisasi" adalah `RouterBuilder.compile()` di dalam
  `http.serve`. Route conflict gagal sebelum socket menerima
  traffic, bukan setelah startup sukses sebagian.
-   Tidak ada daftar komponen yang di-start manual dan dibersihkan
  manual terpisah; cleanup mengikuti keluarnya scope `provide` dan
  `defer` di dalam layer.
-   Kegagalan start (DDL, bind, compile) muncul sebagai failure
  terasosiasi (`sql.Error`, `std.sys.IoError`, `http.RouteConflict`)
  dari `main`, bukan sebagai state enum.

## 7.3 Lifecycle contract

Kontrak yang benar-benar tersedia pada v0.0.28:

1.  Layer dibuat saat `provide` masuk; nilai awal layer (state)
    hidup selama scope tersebut.
2.  `defer` di dalam layer body berjalan saat scope keluar --
    termasuk jalur gagal -- karena `provide` bersifat terstruktur.
3.  Urutan cleanup mengikuti disposisi layer/`defer`, bukan daftar
    `initialize/start/stop/close` terpisah.
4.  Kegagalan inisialisasi terpropagasi sebagai `fails` dari layer
    atau dari `main`; tidak disembunyikan.
5.  Graceful shutdown untuk server aktual menunggu PoC
    `http.serve_on_signals` (sinyal Int/Term, drain dalam batas
    `ServeOptions`); sampai itu terbukti, kontrak shutdown
    Bloodlust adalah "proses dihentikan supervisor, in-flight
    request hilang", bukan janji drain.
6.  Resource tidak boleh dipakai setelah scope `provide`-nya keluar;
    compiler menolak pemakaian tersebut secara struktural.

Antarmuka `initialize/start/health/stop/close` per komponen dengan
demikian **ditolak untuk v1** -- ia mengasumsikan lifecycle manager
yang tidak ada pada model `provide`. Yang dipertahankan hanyalah
prinsip determinisme urutan dan idempotensi cleanup, yang sudah
dijamin `provide`/`defer`.

## 7.4 Configuration

Configuration harus mendukung:

-   Programmatic configuration lewat argumen layer
    (misalnya `sql.sqlite.Open(path, .{})`).
-   Environment-driven configuration lewat `std.sys.Env.var`
    (precedens terverifikasi pada eksperimen: `DB_PATH`,
    `JWT_SECRET`).
-   Explicit configuration files hanya bila ekosistem Blood
    menyediakannya dan kebutuhan konkret muncul.
-   Validation sebelum runtime start: nilai env yang invalid harus
    gagal saat startup (misalnya `JWT_SECRET` kurang dari 32 byte
    menggagalkan sign/verify, bukan diam-diam dipotong).
-   Secret values tidak boleh tercetak di log.
-   Precedence rules eksplisit dan terdokumentasi per aplikasi.

Tidak menambahkan bahasa konfigurasi rumit sebelum kebutuhan
konkret muncul.

------------------------------------------------------------------------

# 8. HTTP Integration

## 8.1 Adapter strategy

Bloodlust should initially integrate with the Blood HTTP package through
a narrow internal adapter.

The adapter prevents Blood HTTP-specific types from leaking into every
package.

Conceptual boundary:

``` text
Blood HTTP
    │
    ▼
Bloodlust HTTP Adapter
    │
    ├── Request mapping
    ├── Response mapping
    ├── Streaming bridge
    ├── Cancellation bridge
    └── Error mapping
    │
    ▼
Bloodlust HTTP Contracts
```

## 8.2 Why an adapter

Benefits:

-   Isolates upstream API changes.
-   Centralizes request/response mapping.
-   Makes integration tests easier.
-   Provides a controlled boundary for low-level escape hatches.
-   Avoids premature generic HTTP abstraction.

Trade-off:

-   Adds one internal layer.
-   Can become redundant if it only forwards every method.
-   Must not introduce unnecessary copies or allocations.

The adapter should be justified by isolation and semantics, not by
abstraction for its own sake.

## 8.3 Request contract

The request abstraction should expose:

-   Method
-   URL/path
-   Query
-   Headers
-   Body access
-   Remote address where available
-   Request cancellation/deadline
-   Protocol metadata where useful

Do not eagerly parse or copy every field if the underlying Blood API can
provide safe lazy access.

## 8.4 Response contract

The response abstraction should support:

-   Status
-   Headers
-   Text
-   JSON
-   Empty response
-   Redirect
-   Streaming
-   File response where supported
-   Cancellation/error propagation

## 8.5 Streaming

Streaming is important for:

-   Large downloads.
-   File uploads.
-   Media processing pipelines.
-   Server-sent events.
-   Proxying.
-   Generated exports.

Requirements:

-   Bounded buffering.
-   Backpressure.
-   Cancellation propagation.
-   Defined behavior when the client disconnects.
-   Resource cleanup on early termination.
-   No accidental full-body buffering.

## 8.6 HTTP server concerns

The HTTP integration must document:

-   Listener configuration.
-   Address binding.
-   TLS termination strategy.
-   Proxy headers and trusted proxy policy.
-   Maximum header/body sizes.
-   Read/write/idle timeouts.
-   Keep-alive behavior.
-   Graceful shutdown.
-   HTTP protocol support inherited from Blood.

------------------------------------------------------------------------

# 9. Router Architecture

## 9.1 Router responsibilities

Router handles:

-   Route declaration.
-   Method and path matching.
-   Parameter extraction.
-   Wildcard matching.
-   Route groups.
-   Route metadata.
-   Route-level middleware association.
-   Duplicate/conflict detection.

Router should not own authentication, database access, or business
logic.

## 9.2 Matching strategy

A trie or radix-tree style matcher may be evaluated, but the choice must
be benchmark-driven.

Potential strategies:

-   Linear route scan: simplest, useful for prototype.
-   Trie/radix tree: efficient for structured paths.
-   Static route table plus dynamic matcher: useful hybrid.
-   Compile-time route generation: possible future optimization.

Do not select a complex matcher solely because it appears faster in
theory.

Revisi 0.1.1: untuk v1 strategi matcher adalah milik upstream `http`
(`Router`/`RouterBuilder`). Bloodlust tidak menulis matcher sendiri;
benchmark hanya boleh dibandingkan setelah fondasi stabil, dan
setiap matcher custom harus membuktikan keunggulan terukur atas
upstream sebelum dipertimbangkan.

## 9.3 Route registration and finalization

Prefer building a route registry during configuration and freezing it
before serving requests.

Benefits:

-   Detect duplicate routes before serving traffic.
-   Validate route metadata.
-   Precompute matching structures.
-   Avoid concurrent mutation of route table.
-   Improve deterministic startup behavior.

## 9.4 Route conflict policy

Define behavior for:

-   Exact duplicate method/path.
-   Same path with different method.
-   Static versus parameter route.
-   Parameter versus wildcard route.
-   Overlapping wildcard routes.
-   Trailing slash variants.
-   Case sensitivity.

A route conflict should preferably fail application finalization with a
useful diagnostic.

## 9.5 Route metadata

Potential metadata:

-   Route name.
-   HTTP method.
-   Path template.
-   Handler identifier.
-   Middleware list.
-   Input schema.
-   Output schema.
-   Authentication requirement.
-   Tags and summary.
-   OpenAPI metadata.

Metadata should be extensible without bloating the hot request path.

------------------------------------------------------------------------

# 10. Context and Request Scope

## 10.1 Context purpose

Tidak ada tipe `Context` di package `http` v0.0.28. Perannya
dimainkan oleh request terstruktur dan parameter fungsi service:
nilai return handler, parameter path/query/header/body yang
dideklarasikan pada signature operasi. Bab ini mendefinisikan
kontrak request-scoped yang harus dipenuhi pola tersebut, bukan
tipe baru.

## 10.2 Request-scoped data yang tersedia (terverifikasi)

``` text
Request (upstream, per-request)
|-- Method / path / query        -- lewat routing + derive
|-- Headers                      -- @http.headers(...), termasuk Authorization
|-- Params                       -- parameter path bertipe pada signature
|-- Query                        -- @http.query_params / @http.query_struct
|-- Body                         -- @http.body (JSON) / @http.raw_body (bytes)
`-- Escape hatch                 -- http.Request (param @http.request)

Response (upstream)
|-- nilai return handler         -- str / struct Json / Vec<T> / With<T>
|-- http.Response manual         -- layer http.App (DocsApp, middleware)
`-- error terpetakan             -- impl http.Status per error type
```

Auth principal pada pola saat ini **tidak** berupa field context;
ia adalah hasil verifikasi token yang dilakukan handler (misalnya
`verify_token` mengembalikan `uid`, lalu handler mengambil user
dari DB). Field principal di dalam request object adalah Proposal
yang menunggu PoC middleware auth.

## 10.3 Context design rules

-   Data request-scoped tidak boleh hidup lebih lama dari request
    kecuali disalin secara eksplisit (view tidak menjaga buffer
    tetap hidup; hasilkan owned copy lewat `.clone()`/`.to_vec()`).
-   Request-scoped state tidak boleh dipakai ulang antar-request
    (upstream membuat request baru per request).
-   State tidak boleh disimpan secara global oleh handler.
-   Dependencies handler harus dinyatakan lewat `needs` pada layer,
    bukan diambil dari locator.
-   Cancellation mengikuti scope task upstream; janji deadline
    per-handler menunggu PoC.
-   Response adalah nilai yang dikembalikan sekali -- tidak ada
    konsep "write setelah commitment" pada pola derive.
-   Salinan yang tidak perlu harus dihindari (lint `needless_clone`
    menjadi gate), tetapi keamanan ownership didahulukan.

## 10.4 Service access

Avoid this design:

``` blood
ctx.service("database")
ctx.service("anything")
```

It hides dependencies and moves errors to runtime.

Prefer explicit service/layer composition using Blood's native
mechanisms where possible. If a convenience accessor is introduced, its
type and dependency must remain explicit.

------------------------------------------------------------------------

# 11. Middleware Architecture

## 11.1 Middleware model

Onion pipeline pada Bloodlust v1 diimplementasikan sebagai wrapper
`http.App`, bukan registry closure. Bentuk yang terverifikasi
(dari `DocsApp` pada kedua eksperimen):

``` blood
layer DocsApp: http.App needs { http.App } {
    fn routes(mut b: http.RouterBuilder) fails { http.RouteConflict } {
        http.App.routes(mut b)?
        b.add(http.Method.Get, "/openapi.json", 100u32)?
        b.add(http.Method.Get, "/docs", 101u32)?
    }

    fn handle(mut req: http.Request) -> http.Response {
        match req.route_id() {
            100u32 => http.Response.text(200u16, DocsContract.openapi()).with_content_type("application/json"),
            101u32 => http.Response.text(200u16, scalar_html()).with_content_type("text/html; charset=utf-8"),
            _ => http.App.handle(mut req),
        }
    }
}
```

Semantik onion dicapai dengan komposisi `provide`: layer luar
memiliki kesempatan memeriksa request sebelum meneruskan ke
`http.App.handle` berikutnya, dan memodifikasi response setelahnya.
Urutan eksekusi adalah urutan layer di `provide`, dan harus
didokumentasikan per aplikasi.

## 11.2 Middleware responsibilities

Middleware (wrapper `http.App`) boleh:

-   Memeriksa request dan menolak lebih awal (misalnya CORS
    preflight lewat helper upstream `cors_preflight`/`apply_cors`).
-   Menambah rute tambahan (seperti `/openapi.json`, `/docs`).
-   Memanggil handler berikutnya dan memodifikasi response.
-   Memetakan error.

Middleware tidak boleh:

-   Memiliki lifecycle aplikasi lain.
-   Memutasi konfigurasi global per request.
-   Melakukan background work tak terbatas.
-   Menyembunyikan business logic.
-   Mengonsumsi body tanpa mendokumentasikan perilaku tersebut.

## 11.3 Core middleware candidates

Initial (target v1, status per item):

-   Error boundary -- terverifikasi lewat `impl http.Status`.
-   Docs/OpenAPI wrapper -- terverifikasi (`DocsApp`).
-   CORS -- tersedia upstream (`http.CorsConfig`, `apply_cors`,
    `cors_preflight`); integrasi Bloodlust PoC pending.
-   Request ID, logger, security headers, timeout, body limit --
    semua kandidat; jangan diklaim selesai sebelum PoC.

Later modules: authentication guard (Bab 16), authorization,
rate limiting, compression, metrics, tracing, idempotency.

## 11.4 Middleware ordering

-   Registration order = urutan layer pada `provide`.
-   Execution order = luar-ke-dalam untuk pemeriksaan request,
    dalam-ke-luar untuk modifikasi response.
-   Nested groups: prefiks `@http.Api(prefix:)` diterapkan derive;
    middleware group adalah wrapper yang hanya meneruskan rute
    dengan prefiks tersebut -- pola mount upstream, PoC pending.
-   Route-level versus global: global adalah wrapper `http.App`;
    route-level adalah atribut operasi pada service.
-   Error handling position: di dalam handler layer (`fails` +
    `impl http.Status`), dengan wrapper hanya memetakan bila perlu.
-   Short-circuit: wrapper mengembalikan response sendiri tanpa
    memanggil handler berikutnya.

## 11.5 Error propagation

Middleware harus mempropagasikan typed errors, bukan diam-diam
mengubah semuanya menjadi response generik. Error boundary pusat
memetakan error menjadi HTTP response lewat `http.Status`.
Internal errors tidak boleh mengekspos stack trace, credentials,
detail SQL, atau data request sensitif dalam response produksi.

Trap runtime di dalam handler membunuh proses server (exit 101)
dan tidak dapat dipulihkan oleh middleware; input yang tidak valid
harus ditangani dengan operasi yang mengembalikan error
recoverable, bukan operasi yang trap.

# 12. Error Model

## 12.1 Goals

The error model must be:

-   Typed where Blood supports it.
-   Explicit.
-   Composable.
-   Observable.
-   Safe for production responses.
-   Consistent across modules.

## 12.2 Error categories

Suggested categories:

-   Request parsing error.
-   Validation error.
-   Routing error.
-   Authentication error.
-   Authorization error.
-   Application/domain error.
-   Dependency error.
-   Database error.
-   Timeout/cancellation.
-   Internal framework error.

## 12.3 HTTP mapping

Suggested default mapping:

  Error category                          Default status
  ------------------------- ----------------------------
  Malformed request                                  400
  Validation failure          400 or 422, policy-defined
  Missing route                                      404
  Method not allowed                                 405
  Authentication required                            401
  Permission denied                                  403
  Conflict                                           409
  Rate limited                                       429
  Dependency unavailable                             503
  Timeout                          504 where appropriate
  Internal error                                     500

The mapping must be configurable without allowing arbitrary modules to
leak internal error details.

## 12.4 Error response format

A standard response format may be offered:

``` json
{
  "error": {
    "code": "validation_failed",
    "message": "Request validation failed",
    "details": []
  }
}
```

Do not force this format on all applications. It should be a default
convention or optional error-response module.

## 12.5 Observability

Every error should preserve:

-   Original cause where safe.
-   Error category.
-   Request/trace identifier.
-   Relevant module context.
-   Timestamp.
-   Whether retry is appropriate.

Secrets and sensitive payloads must be redacted.

------------------------------------------------------------------------

# 13. Dependency Composition and Blood Capabilities

## 13.1 Direction

Bloodlust should use Blood's native service/layer/effect/capability
mechanisms where they are stable and appropriate.

The framework should not invent a parallel dependency system without a
clear gap.

## 13.2 Goals

-   Explicit dependencies.
-   Deterministic composition.
-   Testable services.
-   Clear resource ownership.
-   Compile-time validation where supported.
-   Minimal global state.

## 13.3 Dependency graph

Conceptual graph:

``` text
Application
  ├── HTTP Server
  │    ├── Router
  │    ├── Middleware
  │    └── Handler Services
  ├── Database Pool
  ├── Cache Client
  ├── Queue Consumer
  └── Observability
```

The graph should be inspectable and validated before runtime start when
possible.

## 13.4 Capability security caveat

A capability graph is useful for making dependencies explicit and
reducing accidental access. It is not automatically a sandbox.

Actual isolation requires operating-system controls, process boundaries,
permissions, and other enforcement mechanisms.

------------------------------------------------------------------------

# 14. Validation and Serialization

## 14.1 Validation goals

Validation should support:

-   Path parameters.
-   Query parameters.
-   Headers.
-   JSON body.
-   Form data where supported.
-   Custom domain validation.
-   Reusable schemas.
-   Structured error output.

## 14.2 Compile-time and runtime validation

A hybrid strategy is recommended:

-   Compile-time schema derivation where Blood supports it.
-   Runtime validation for untrusted input.
-   Explicit distinction between parsing and semantic validation.
-   Generated metadata for OpenAPI where feasible.

Compile-time type correctness does not remove the need to validate
external data.

## 14.3 Schema generation

Tidak ada derive `Validation` di Blood 0.0.28. Yang tersedia dan
terverifikasi adalah kombinasi berikut:

-   `@derive(std.Json)` untuk decode/encode body (`422` pada JSON
    tidak valid untuk tipe yang ditargetkan).
-   Validasi semantik manual di dalam handler layer (misalnya nama
    kosong atau password terlalu pendek menjadi
    `ApiErr.Validation` -> `422`).
-   Refinement types Blood (`type Month = u8 where ...`) tersedia
    pada level bahasa untuk konstrain nilai, tetapi belum dipakai
    eksperimen; klaim penggunaan untuk validasi request adalah
    Proposal sampai di-PoC.
-   Metadata OpenAPI dari kontrak derive upstream saat ini hanya
    summary-level (lihat Bab 23).

Schema generation otomatis dari satu definisi sumber karena itu
**belum** tersedia sebagai janji v1. Bloodlust tidak boleh
menjanjikan `@derive(Validation)` sebelum derive tersebut benar-benar
ada dan teruji.

## 14.4 Serialization

Serialization module should define:

-   JSON defaults.
-   Optional binary formats only when justified.
-   Error behavior.
-   Streaming serialization.
-   Content negotiation if supported.
-   Compatibility rules for public API schemas.

Avoid building a new serialization engine if Blood already provides the
required functionality.

------------------------------------------------------------------------

# 15. Database Architecture

## 15.1 Positioning

Bloodlust database module should be an integration layer, not a
mandatory ORM.

Support direct SQL and optional higher-level helpers.

## 15.2 Responsibilities

-   Connection pool lifecycle.
-   Transaction boundaries.
-   Query execution integration.
-   Typed row mapping where possible.
-   Error mapping.
-   Health checks.
-   Metrics hooks.
-   Graceful shutdown.

## 15.3 Proposed layers

``` text
Application Service
       │
Repository
       │
Bloodlust Database Contract
       │
Database Adapter
       │
Blood SQL / Driver Package
       │
Database Server
```

## 15.4 SQL-first approach

Pendekatan terverifikasi pada Blood 0.0.28:

-   SQL ditulis eksplisit dan di-parameterisasi
    (`sql.query_as<T>("SELECT ... WHERE id = ?", [sql.int(id)])`
    atau query builder `sql"..."` dengan `$param`/`${expr}`).
  Nilai ter-bind, tidak pernah ditempelkan ke teks SQL.
-   Row mapping lewat `@derive(sql.Row)`, match kolom berdasarkan
    nama field.
-   DDL awal lewat `sql.exec_script("CREATE TABLE IF NOT EXISTS ...")`
    atau `sql.migrate([...])` untuk versi skema.
-   Transaksi biasa tersedia lewat `sql.tx`/`sql.tx_write` upstream;
    pemakaian di dalam handler HTTP adalah PoC pending pada
    Bloodlust (semantik commit/rollback-nya sendiri terverifikasi
    upstream).
-   Tidak ada implicit query generation pada rilis pertama.

## 15.5 Transaction rules

-   Transaction ownership must be explicit.
-   Nested transaction semantics must be documented.
-   A transaction must not escape its valid lifetime.
-   Rollback must occur on failure.
-   Cancellation behavior must be defined.
-   Long-running transactions should be observable.
-   Retry must not be applied blindly to non-idempotent operations.

## 15.6 Pool management

Pool dikelola oleh layer adapter package (misalnya
`sql.sqlite.Open(path, .{})` dengan opsi `readers`, `busy_ms`,
`stmt_cache`). Bloodlust tidak membuka pool sendiri per-handler;
satu layer per aplikasi, di-provide sekali di `main`, dipakai
bersama oleh handler melalui `needs { sql.Db }`.

Konfigurasi yang terekspos adalah konfigurasi upstream
(`{ readers: 4, busy_ms: 2_000, ... }`). Nilai default harus
konservatif dan didokumentasikan; perilaku `Busy` (timeout akuisisi
writer) harus menjadi error yang teramati, bukan hang tak terbatas.

------------------------------------------------------------------------

# 16. Authentication and Security

## 16.1 Authentication architecture

Separate authentication mechanisms from authorization policy.

Conceptual components:

``` text
Authentication
├── Provider
├── Credential
├── Principal
├── Session
├── Token
├── Guard
└── Middleware

Authorization
├── Policy
├── Role
├── Permission
├── Resource
└── Decision
```

## 16.2 Authentication methods

Potential modules:

-   Session authentication.
-   Opaque token.
-   JWT integration.
-   API key.
-   OAuth 2.0.
-   OpenID Connect.
-   Service-to-service credentials.

These should not all be implemented in the initial release.

## 16.3 Password handling

If password authentication is implemented:

-   Use a reputable, audited password hashing implementation.
-   Prefer Argon2id where suitable and available.
-   Use per-password salts through the chosen library.
-   Support parameter upgrades.
-   Never log passwords or raw credentials.
-   Avoid implementing cryptographic primitives in Bloodlust.

**Status pada Blood 0.0.28 (Verified, experiment):** `examples/authentication`
memakai `crypto.argon2.hash` dari package `crypto` dengan backend
`crypto.Unaudited`, salt acak 16 byte dari `std.sys.Random`, format
tersimpan `salt_hex:hash_hex`, dan verifikasi constant-time
(`std.crypto.ct_eq`). Parameter yang dipakai eksperimen adalah
`Params { mem_kib: 4096, iterations: 1, parallelism: 1 }` agar test
cepat; parameter produksi harus mengikuti rekomendasi RFC 9106
(65_536 KiB / 3 iterasi / 4 lane) dan diuji terpisah. Backend
`Unaudited` secara eksplisit **tidak** teraudit — klaim keamanan
produksi dilarang (lihat 16.5).

## 16.4 JWT

JWT support should use a vetted implementation. Validate:

-   Signature.
-   Algorithm allowlist.
-   Issuer.
-   Audience.
-   Expiration.
-   Not-before.
-   Key rotation.
-   Clock skew policy.

Never trust an algorithm selected only from an untrusted token header.

**Status pada Blood 0.0.28 (Verified, experiment):** `examples/authentication`
memakai `jwt.sign`/`jwt.verify_claims` dari package `jwt` (HS256,
`crypto.Unaudited`): `Validation` dibatasi `AlgorithmSet.only(.HS256)`,
`issuer`/`audience` tetap, `require_exp: true`, umur token 1 jam.
Key rotation (`kid`) dan leeway belum dipakai eksperimen dan
tetap PoC pending. Package `jwt` sendiri menyatakan dirinya
unaudited pre-alpha.

## 16.5 TLS

For early Blood versions, prefer terminating TLS at a mature reverse
proxy or load balancer until the Blood TLS implementation and dependency
chain are sufficiently mature and audited.

Do not claim production-grade cryptographic security based only on the
existence of a package.

## 16.6 Authorization

Support policy-based authorization. RBAC and ABAC may be provided as
optional helpers.

Authorization decisions should be explicit and testable.

## 16.7 Security headers and request controls

Potential features:

-   CORS.
-   Trusted proxy configuration.
-   Request size limits.
-   Header limits.
-   Timeouts.
-   Rate limiting.
-   Security headers.
-   CSRF protection for cookie-authenticated browser flows.
-   Audit events.

Security defaults must be documented and must not create a false sense
of security.

------------------------------------------------------------------------

# 17. Cache Architecture

## 17.1 Goals

Provide a common cache interface while preserving backend-specific
capabilities.

## 17.2 Features

-   Get/set/delete.
-   TTL.
-   Bulk operations where supported.
-   Atomic operations where supported.
-   Namespacing.
-   Serialization hooks.
-   Health checks.
-   Metrics.

## 17.3 Backends

Potential integrations:

-   In-memory cache.
-   Redis.
-   Other compatible stores in the future.

## 17.4 Cache policy

Do not make caching automatic for all endpoints. Cache invalidation and
consistency are application decisions.

------------------------------------------------------------------------

# 18. Queue and Background Worker Architecture

## 18.1 Goals

Background processing should be a first-class optional module.

Use cases:

-   Media conversion.
-   Document generation.
-   Email delivery.
-   Image processing.
-   Webhook delivery.
-   Data import/export.
-   Long-running tasks.

## 18.2 Job contract

A job should define:

-   Stable job type/name.
-   Input payload.
-   Handler.
-   Retry policy.
-   Timeout.
-   Idempotency strategy.
-   Concurrency limit.
-   Failure handling.

## 18.3 Queue semantics

The queue module must document delivery guarantees:

-   At-most-once.
-   At-least-once.
-   Exactly-once claims must be avoided unless technically proven
    end-to-end.

In most practical systems, design for at-least-once delivery and
idempotent handlers.

## 18.4 Retry policy

Support:

-   Maximum attempts.
-   Exponential backoff.
-   Jitter.
-   Retryable versus permanent errors.
-   Dead-letter handling.
-   Manual replay where supported.

Do not retry validation errors or permanent failures blindly.

## 18.5 Worker concurrency

Worker concurrency must be bounded.

Controls should include:

-   Global concurrency.
-   Per-queue concurrency.
-   Per-job concurrency.
-   CPU-heavy versus I/O-heavy workload policy.
-   Memory/resource limits where available.
-   Backpressure.

## 18.6 Durable job processing

For durable processing, the system needs persistent queue storage or an
external broker. In-memory channels alone do not provide durability.

Potential integrations can include Redis or dedicated message brokers,
depending on the package ecosystem and required semantics.

## 18.7 Transactional outbox

For applications that need reliable database-to-queue publication,
consider a transactional outbox pattern:

1.  Commit business state and outbox record in one database transaction.
2.  A publisher reads pending outbox records.
3.  Publish the event/job.
4.  Mark the outbox record delivered.
5.  Use idempotent consumers to handle duplicates.

This is an advanced module or documented pattern, not a core
requirement.

------------------------------------------------------------------------

# 19. Scheduler Architecture

## 19.1 Responsibilities

-   Periodic tasks.
-   Cron-like schedules.
-   Delayed execution where supported.
-   Job registration.
-   Execution limits.
-   Misfire policy.
-   Observability.

## 19.2 Scheduler modes

-   In-process scheduler for simple deployments.
-   Dedicated scheduler process for production isolation.
-   Distributed coordination only when required.

## 19.3 Duplicate execution

Multiple scheduler instances can execute the same task unless
coordination is provided.

Document whether the scheduler offers:

-   Single-instance assumption.
-   Distributed lock integration.
-   Leader election.
-   External scheduler compatibility.

Do not imply distributed exactly-once scheduling.

------------------------------------------------------------------------

# 20. Event System and Realtime

## 20.1 Event system

Separate in-process events from durable distributed messages.

In-process event bus:

-   Low overhead.
-   Process-local.
-   Not durable.
-   Useful for decoupled application modules.

Durable event transport:

-   Requires persistent broker or outbox integration.
-   Has delivery and ordering semantics that must be documented.

## 20.2 WebSocket

Realtime module may provide:

-   Connection lifecycle.
-   Message handling.
-   Ping/pong.
-   Authentication hooks.
-   Backpressure.
-   Connection limits.
-   Graceful close.
-   Observability.

## 20.3 Server-Sent Events

SSE support should provide:

-   Event formatting.
-   Event IDs.
-   Retry hints.
-   Heartbeats.
-   Cancellation.
-   Client disconnect handling.
-   Bounded buffering.

## 20.4 Realtime scaling

A single process can maintain local connections. Multi-process
deployments need a shared pub/sub or routing mechanism when events must
reach clients connected to different instances.

------------------------------------------------------------------------

# 21. Storage and Media Processing

## 21.1 Storage module

Provide a storage abstraction for:

-   Put/upload.
-   Get/download.
-   Delete.
-   Metadata.
-   Presigned URL where backend supports it.
-   Streaming.
-   Multipart upload where supported.

Potential backends:

-   Local filesystem.
-   S3-compatible object storage.
-   Other object storage providers through adapters.

## 21.2 Media processing architecture

Example workflow:

``` text
HTTP Upload
    │
    ▼
Validate Request
    │
    ▼
Store Original Object
    │
    ▼
Persist Metadata + Job
    │
    ▼
Queue
    │
    ▼
Worker
    │
    ├── FFmpeg
    ├── Image Processor
    └── Document Converter
    │
    ▼
Store Output
    │
    ▼
Update Job State
    │
    ▼
Publish Event
    │
    ▼
SSE / WebSocket / Polling
```

## 21.3 External process management

Native process integration should define:

-   Executable allowlist/configuration.
-   Argument passing without shell interpolation.
-   Working directory.
-   Environment variables.
-   Standard input/output handling.
-   Timeout.
-   Cancellation.
-   Exit code handling.
-   Output size limits.
-   Process cleanup.

Never build command strings from untrusted input and execute them
through a shell.

## 21.4 Resource isolation

Media workloads can consume CPU, memory, disk, and file descriptors.
They should not share unlimited capacity with HTTP request handling.

Use separate worker processes or operating-system resource controls for
heavy workloads.

------------------------------------------------------------------------

# 22. Observability

## 22.1 Goals

Observability should be modular and backend-neutral where practical.

## 22.2 Logging

Provide:

-   Structured logging.
-   Log levels.
-   Request ID.
-   Trace correlation.
-   Redaction.
-   Pluggable output.

Avoid logging full request bodies by default.

## 22.3 Metrics

Potential metrics:

-   Request count.
-   Request latency.
-   Status code count.
-   Active connections.
-   In-flight requests.
-   Worker queue depth.
-   Job duration.
-   Job failures.
-   Database pool utilization.
-   Cache hit/miss.

Metric labels must avoid high-cardinality values such as raw user IDs or
full URLs with arbitrary parameters.

## 22.4 Tracing

Tracing should connect:

-   Incoming HTTP request.
-   Middleware.
-   Application service.
-   Database query.
-   Queue publish.
-   Worker execution.
-   External process.

Trace propagation across queue boundaries should be supported where
practical.

## 22.5 Runtime inspector

Potential advanced feature:

-   Active requests.
-   Running tasks.
-   Queue depth.
-   Worker state.
-   Pool status.
-   Recent failures.
-   Latency distributions.

This feature must be protected. An inspector endpoint must not expose
sensitive operational data publicly.

------------------------------------------------------------------------

# 23. Compile-time API Contract Generation

## 23.1 Vision

A single endpoint definition could generate:

-   Route metadata.
-   Request validation.
-   Response metadata.
-   OpenAPI specification.
-   Typed client definitions.
-   Documentation.

## 23.2 Example direction

Bentuk terverifikasi pada Blood 0.0.28 adalah service ter-derive
dengan signature bertipe eksplisit (bukan `Result`-returning
handler pada level service):

``` blood
@derive(http.Api)
pub service Users {
    @http.get(path: "/users/{id}")
    fn get_user(id: i64) -> User fails { ApiErr }
}
```

Dari deklarasi ini derive menghasilkan router table, handler
dispatcher, typed client, URL builder, dan kontrak
(`Users.Http.contract()`). `ApiContract.openapi()` kemudian
mem-render dokumen OpenAPI 3.1 **summary-level**: satu path per
pola, satu operation per method, summary bila ada, status sukses
sebagai satu-satunya response. Schema request/response body
**tidak** disertakan pada level ini.

## 23.3 Benefits

-   Less duplicated schema.
-   Better client/server consistency.
-   Earlier error detection.
-   Documentation generation.
-   Potentially reduced runtime reflection.

## 23.4 Risks

-   Compile-time diagnostics may become difficult.
-   Generated code may be hard to debug.
-   Schema evolution needs compatibility rules.
-   Complex generic types may exceed current compiler capabilities.
-   Macro/derive support may be experimental.

Catatan revisi 0.1.1: risiko-risiko di atas terbukti sebagian pada
eksperimen — derive berfungsi dan menghasilkan kontrak yang dapat
dipakai Scalar untuk navigasi, tetapi kedalaman schema-nya
terbatas. Perluasan schema adalah pekerjaan upstream/Bloodlust
lanjutan, bukan janji v1.

## 23.5 Implementation policy

Do not make compile-time generation a dependency for the first HTTP
release. Build a normal route API first, then prototype code generation
independently.

------------------------------------------------------------------------

# 24. Testing Architecture

## 24.1 Testing levels

-   Unit tests for router and core contracts.
-   Middleware tests.
-   Handler tests.
-   Integration tests against real Blood HTTP behavior.
-   Database integration tests.
-   Runtime lifecycle tests.
-   Compatibility tests against supported Blood versions.
-   Load and benchmark tests.

## 24.2 Test client

Blood HTTP v0.0.28 sudah menyediakan test client in-process; modul
testing Bloodlust cukup membungkusnya, bukan menemukannya kembali:

-   `http.Call.Loopback` + typed client hasil derive (`X.Http.Client`)
    untuk round-trip handler tanpa socket.
-   `http.TestServer` + `http.TestReq` + `http.Exchange.FromApp` untuk
    dispatch HTTP/1.1 nyata dalam memori, termasuk header dan body
    JSON (`TestReq.json(...)`, `TestRes.json::<T>()`).
-   `http.call(method, target, headers, body)` untuk request mentah.

Kedua eksperimen memakai dua pola pertama secara terverifikasi.

Test client requirements:

-   Build request.
-   Set headers.
-   Set body.
-   Execute route pipeline.
-   Inspect status.
-   Inspect headers.
-   Inspect response body.
-   Assert errors.

## 24.3 Test isolation

-   Avoid global mutable test state.
-   Provide deterministic fixtures.
-   Clean up resources.
-   Make concurrency tests repeatable.
-   Avoid tests that depend on external services unless explicitly
    marked.

## 24.4 Compatibility testing

Every supported Blood version should run:

-   Compile tests.
-   Unit tests.
-   Integration tests.
-   Basic benchmarks where feasible.

------------------------------------------------------------------------

# 25. Performance and Memory Architecture

## 25.1 Performance philosophy

Performance is important, but the first requirement is correctness.

Optimize measured bottlenecks, not hypothetical ones.

## 25.2 Areas to inspect

-   Request allocation.
-   Header parsing.
-   Route matching.
-   JSON parsing/serialization.
-   Middleware dispatch.
-   Context construction.
-   Buffer reuse.
-   Connection handling.
-   Database pool contention.
-   Task scheduling.
-   Logging overhead.

## 25.3 Ownership and memory

Investigate Blood's ownership semantics for:

-   Request body lifetime.
-   Response buffer lifetime.
-   Shared immutable route metadata.
-   Request-scoped buffers.
-   Pool-owned buffers.
-   Cross-task data sharing.
-   Cancellation cleanup.

Potential patterns such as shared references, channels, sinks, arenas,
or zero-copy access must be verified against actual Blood semantics
before adoption.

## 25.4 Zero-copy policy

Zero-copy is not automatically better.

Use it when:

-   Lifetime can be proven.
-   It reduces meaningful copying.
-   It does not create unsafe retention.
-   It does not make the API difficult to use.

Copy data when ownership clarity and safety outweigh the measured cost.

## 25.5 Concurrency policy

-   Bound concurrent work.
-   Propagate cancellation.
-   Avoid unbounded task spawning.
-   Use backpressure.
-   Separate CPU-heavy and I/O-heavy workloads.
-   Define request and job deadlines.
-   Make resource limits observable.

------------------------------------------------------------------------

# 26. Runtime Modes and Deployment

## 26.1 HTTP-only

``` text
Application
  └── HTTP Server
       ├── Router
       └── Middleware
```

Use for simple APIs and web backends.

## 26.2 Worker-only

``` text
Application
  └── Worker Runtime
       ├── Queue Consumer
       └── Job Handlers
```

Use for asynchronous workloads.

## 26.3 Scheduler-only

``` text
Application
  └── Scheduler Runtime
       └── Scheduled Tasks
```

Use for periodic jobs.

## 26.4 Combined

``` text
Application
  ├── HTTP Server
  ├── Worker Runtime
  └── Scheduler Runtime
```

Useful for small deployments, but resource contention must be
controlled.

## 26.5 Multi-process

``` text
                 ┌──────────────────┐
Client ─────────►│ Reverse Proxy    │
                 └────────┬─────────┘
                          │
             ┌────────────┴────────────┐
             ▼                         ▼
       HTTP Process A             HTTP Process B

             ┌─────────────────────────┐
             │ Shared Queue / Database │
             └────────────┬────────────┘
                          │
                ┌─────────┴─────────┐
                ▼                   ▼
          Worker Process A    Worker Process B

                Scheduler Process
```

Multi-process is a deployment strategy, not necessarily a
framework-level distributed runtime.

## 26.6 Graceful shutdown

Recommended sequence:

1.  Mark application as stopping.
2.  Stop accepting new HTTP connections.
3.  Stop accepting new jobs where appropriate.
4.  Drain in-flight requests within a deadline.
5.  Drain or cancel active jobs according to policy.
6.  Stop scheduler triggers.
7.  Flush observability exporters.
8.  Close database/cache/queue resources.
9.  Exit.

The exact ordering depends on dependencies. For example, database
resources must remain available while jobs are draining.

------------------------------------------------------------------------

# 27. Security and Reliability Requirements

## 27.1 Request safety

-   Maximum request size.
-   Maximum header size.
-   Read/write timeout.
-   Idle timeout.
-   Request cancellation.
-   Safe path handling.
-   Trusted proxy configuration.
-   Strict parsing behavior.

## 27.2 Resource safety

-   Bounded queues.
-   Bounded worker concurrency.
-   Database pool limits.
-   File descriptor awareness.
-   Streaming backpressure.
-   Shutdown deadlines.

## 27.3 Dependency safety

-   Pin or constrain compatible Blood versions.
-   Track security advisories.
-   Avoid unmaintained crypto dependencies.
-   Document transitive dependencies.
-   Review external process invocation.
-   Avoid secret leakage in logs.

## 27.4 Reliability

-   Health and readiness checks.
-   Graceful shutdown.
-   Retry policy.
-   Idempotency.
-   Dead-letter handling.
-   Failure isolation.
-   Timeouts.
-   Backpressure.
-   Clear failure diagnostics.

------------------------------------------------------------------------

# 28. Benchmark Strategy

## 28.1 Frameworks to compare

Potential comparisons:

-   Bloodlust.
-   Hono on Bun.
-   Elysia on Bun.
-   Fiber.
-   Axum.

Comparison must be fair: equivalent payload, routing, middleware,
logging, and deployment settings.

## 28.2 Workloads

1.  Plain text response.
2.  JSON response.
3.  Static route.
4.  Parameter route.
5.  Middleware chain.
6.  JSON request parsing.
7.  Concurrent connections.
8.  Streaming response.
9.  Database-backed endpoint.
10. Background worker throughput.

## 28.3 Metrics

-   Requests per second.
-   p50 latency.
-   p95 latency.
-   p99 latency.
-   CPU usage.
-   RSS memory.
-   Allocation rate.
-   Startup time.
-   Binary size where meaningful.
-   Concurrent connection capacity.
-   Error rate.

## 28.4 Benchmark rules

-   Publish exact hardware and OS.
-   Publish runtime/compiler versions.
-   Publish commands and configuration.
-   Warm up where appropriate.
-   Run multiple iterations.
-   Report variance.
-   Avoid cherry-picking.
-   Separate microbenchmarks from end-to-end benchmarks.

------------------------------------------------------------------------

# 29. Development Roadmap & Milestones

Roadmap ini diikat ke versi (kebijakan lengkap di Bab 37).
Aturan ringkas:

-   `0.0.x` -- fondasi dan eksperimen. Versi test awal untuk
    pengembangan lokal/CI. Belum dianjurkan untuk pengguna luar.
-   `0.1.0` -- milestone pertama yang boleh dipakai orang: HTTP
    foundation stabil untuk API sederhana.
-   `0.x.0` berikutnya -- satu milestone fitur per kenaikan (minor
    line baru di dalam `0.x`).
-   `0.x.y` patch -- perbaikan tanpa fitur baru.
-   `1.0.0` -- **hanya** setelah Blood sendiri mencapai v1 stabil.
    Selama Blood masih `0.x`, Bloodlust tidak pernah merilis
    `1.0.0`, berapa pun banyaknya fitur.

## 0.0.x --- Fondasi (test awal)

### 0.0.1 --- Hello World

Tasks:

-   Scaffold workspace satu-package di `bloodlust/`.
-   Contoh hello-world: service `@derive(http.Api)` + `provide` +
    `http.serve`, `DocsApp` (`/openapi.json`, `/docs`).
-   `blood check/test/lint/build` hijau di CI.

Exit criteria: `blood new`-style app jalan dari entry point
sederhana; tidak ada dependency opsional yang wajib.

### 0.0.2 --- REST CRUD + SQLite

Tasks:

-   Pindahkan `examples/rest-api` menjadi `examples/rest-api`.
-   Tabel `products`, CRUD ter-parameterisasi, error `404/422/500`.

Exit criteria: contoh CRUD jalan dan ter-test (Loopback/TestServer).

### 0.0.3 --- Auth dasar

Tasks:

-   Pindahkan `examples/authentication` menjadi `examples/authentication`.
-   Register/login/me, Argon2id + JWT HS256, secret via env.

Exit criteria: round-trip auth ter-test; token kosong/palsu `401`.

### 0.0.4 --- Konsolidasi fondasi

Tasks:

-   Bekukan pola komposisi inti yang sudah Verified (service derive +
    layer + `provide` + `DocsApp`) di catatan internal; buktikan dua
    kemampuan kecil yang menopangnya: `With<T>` (status/header dari
    return value) dan query params (`@http.query_params`, nilai hilang
    dibedakan dari kosong).
-   Pindahkan hello-world dari package inti ke `examples/hello-world`;
    package inti kembali menjadi fasad tipis. Setiap contoh mendapat
    `.env.example` tanpa secret asli dan `README.md` cara jalan.
-   Selaraskan katalog template Bab 38.4 dan peta repo Bab 39 dengan
    isi nyata repo (org `Hemorva-HQ`, repo `hemorva`/`website`,
    domain rencana `hemorva.com`).
-   Formalkan logo B (Split Vessel) sebagai aset repo.

Exit criteria: contoh hello-world jalan dari foldernya sendiri;
`blood check/test/lint` hijau di workspace; tidak ada nama lama yang
tersisa di kode contoh.

Catatan: nomor patch di dalam `0.0.x` boleh bertambah untuk
perbaikan eksperimen sebelum `0.1.0` dibekukan.

## 0.1.0 --- Rilis pertama yang bisa dipakai (HTTP foundation)

Objective: developer dapat membangun REST API konvensional tanpa
infrastruktur glue tambahan.

Isi minimum wajib:

-   App composition via `provide` (Bab 7) terdokumentasi sebagai
    satu-satunya jalur resmi.
-   Route tabel final saat serve; conflict gagal sebelum traffic.
-   Path parameter `{param}` bertipe; body JSON `@http.body`;
    query parameters (`@http.query_params`/`query_struct`).
-   Response helpers lewat return value handler + `With<T>`.
-   Middleware bawaan v1: error boundary (`impl http.Status`),
    Docs/OpenAPI wrapper, CORS, request ID, logger dasar.
-   Basic configuration (layer args + env) tervalidasi saat startup.
-   Lifecycle startup/shutdown ter-test (graceful shutdown bila PoC
    `serve_on_signals` lolos; bila belum, dokumentasikan batasnya
    secara eksplisit -- tidak diam-diam diklaim).
-   Contoh: hello-world, rest-api, authentication.
-   Test client terdokumentasi (Loopback/TestServer).
-   CHANGELOG + compatibility matrix (`Bloodlust <-> Blood`).

Exit criteria:

-   Aplikasi HTTP dasar jalan tanpa modul opsional.
-   Perilaku API (termasuk yang belum didukung) terdokumentasi.
-   Tidak ada klaim keamanan produksi untuk crypto yang unaudited.

## 0.2.x --- Developer experience

-   Route groups sebagai fasad (`prefix`/`mount` upstream dibungkus
    rapi).
-   Request parsing lanjutan + validation foundation (semantik
    manual terstruktur; bukan derive `Validation` yang tidak ada).
-   Serialization integration (JSON defaults upstream).
-   OpenAPI lebih dalam dari summary-level (bila upstream memungkinkan).
-   Graceful shutdown test bila belum masuk `0.1.0`.

Exit criteria: developer dapat membangun REST API konvensional
tanpa custom glue.

## 0.3.x --- Backend essentials

-   Package `sqlite` (pool lifecycle, transaksi, health check).
-   Package `auth` lanjutan (authorization policy contracts;
    bukan suite lengkap).
-   Integrasi PostgreSQL bila adapter lolos PoC.
-   Cache/observability hooks sebagai modul opsional.

Exit criteria: contoh aplikasi memakai database + auth tanpa
menggandeng fitur tersebut ke core.

## 0.4.x ke atas --- Runtime expansion (bertahap, opsional)

-   Worker runtime + queue contract (bounded, retry, timeout).
-   Scheduler (in-process dulu).
-   Events module.
-   Realtime: SSE dulu, WebSocket menyusul.
-   Storage abstraction.
-   Combined runtime + graceful shutdown tests lanjutan.

Exit criteria per fitur (bukan sekaligus): workload HTTP dan
background dapat dikomposisi dengan batas isolasi terdokumentasi,
dan fitur tersebut adalah package opsional dengan test sendiri.
Fitur-fitur ini **tidak** memblokir `0.1.0`.

## 1.0.0 --- (terkunci syaratnya)

Syarat kumulatif, bukan target tanggal:

1.  Blood sudah merilis v1 stabil (bukan `0.x` experimental).
2.  Public API inti dibekukan dan mengikuti deprecation policy
    (Bab 37): perubahan breaking hanya lewat major baru.
3.  Compatibility matrix dan benchmark dasar terbit.
4.  Security posture terdokumentasi (apa yang audited, apa yang
    tidak) tanpa klaim berlebih.

------------------------------------------------------------------------

# 30. First Proof-of-Concept Programs

Before implementing the full framework, create small independent
experiments.

Status dievaluasi terhadap baseline Blood 0.0.28: HTTP Echo, JSON
API, Router, Middleware (wrapper `http.App`), dan Lifecycle
(startup/cleanup) sudah **Verified** lewat `examples/rest-api`/
`examples/authentication`. Lifecycle dalam arti graceful shutdown, Concurrent
HTTP, PostgreSQL Pool, File Upload, Background Worker, WebSocket,
FFmpeg Worker, dan MCP Server tetap **Pending** (P1--P3) dan wajib
lolos PoC before klaim fitur terkait masuk roadmap versi mana pun.

  ------------------------------------------------------------------------
  PoC                   Purpose                                   Priority
  --------------------- --------------------- ----------------------------
  HTTP Echo             Verify Blood HTTP                               P0
                        integration           

  JSON API              Verify JSON parsing                             P0
                        and response          

  Router                Verify route matching                           P0
                        and parameters        

  Middleware            Verify handler                                  P0
                        composition           

  Lifecycle             Verify start/stop and                           P0
                        cleanup               

  Concurrent HTTP       Verify structured                               P1
                        concurrency and       
                        cancellation          

  PostgreSQL Pool       Verify database                                 P1
                        lifecycle             

  File Upload           Verify streaming and                            P1
                        body lifetime         

  Background Worker     Verify task and queue                           P2
                        semantics             

  WebSocket Chat        Verify realtime API                             P2

  FFmpeg Worker         Verify process                                  P3
                        integration and       
                        resource limits       

  MCP Server            Verify MCP package                              P3
                        integration           
  ------------------------------------------------------------------------

Each PoC should have:

-   Minimal source code.
-   Exact compiler version.
-   Exact command to run.
-   Expected output.
-   Known limitations.
-   Tests where applicable.

Do not build the full abstraction until the corresponding PoC proves the
underlying capability.

------------------------------------------------------------------------

# 31. Documentation Strategy

Required documentation:

## Getting started

-   Installation.
-   Scaffold proyek (`bloodlust create`, Bab 38).
-   Hello World.
-   First REST API.
-   Route parameters.
-   Request body.
-   Response helpers.
-   Middleware.
-   Error handling.

## Concepts

-   Application lifecycle.
-   Router.
-   Context.
-   Middleware.
-   Dependency composition.
-   Runtime modes.
-   Cancellation.
-   Resource ownership.
-   Module system.

## Guides

-   Database.
-   Authentication.
-   Authorization.
-   Cache.
-   Storage.
-   Queue.
-   Worker.
-   Scheduler.
-   WebSocket.
-   SSE.
-   Observability.
-   Testing.
-   Deployment.

## Internals

-   Architecture overview.
-   Package boundaries.
-   HTTP adapter.
-   Router matching.
-   Middleware pipeline.
-   Error mapping.
-   Lifecycle implementation.
-   Blood compatibility.
-   Performance notes.

## API reference

Every public type and method should document:

-   Purpose.
-   Parameters.
-   Return value.
-   Errors.
-   Ownership/lifetime implications.
-   Cancellation behavior.
-   Thread/task safety where relevant.
-   Stability level.
-   Example.

------------------------------------------------------------------------

# 32. Contribution and Engineering Policy

## 32.1 Pull request requirements

Every meaningful PR should include:

-   Problem statement.
-   Proposed solution.
-   Scope.
-   Tests.
-   Documentation updates.
-   Compatibility impact.
-   Performance impact where relevant.
-   Security impact where relevant.

## 32.2 API changes

Public API changes require:

-   Rationale.
-   Migration notes.
-   Compatibility assessment.
-   Tests.
-   Changelog entry.

## 32.3 Dependency policy

-   Prefer Blood standard packages where suitable.
-   Avoid unnecessary third-party dependencies.
-   Review license compatibility.
-   Review maintenance status.
-   Pin or constrain versions.
-   Document security-sensitive dependencies.

## 32.4 Code quality

-   Keep modules cohesive.
-   Avoid premature generic abstractions.
-   Avoid hidden global state.
-   Prefer explicit resource ownership.
-   Test failure paths.
-   Test cancellation and shutdown.
-   Keep examples compiling.

------------------------------------------------------------------------

# 33. Major Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Blood API changes       High                    Pin versions,
  rapidly                                         compatibility tests,
                                                  adapter boundary

  Fluent API conflicts    High                    Compiler PoCs before
  with ownership                                  API freeze

  Core becomes too large  High                    Strict module
                                                  boundaries

  Runtime model becomes   High                    One lifecycle model,
  overcomplicated                                 selectable runtime
                                                  components

  Crypto/TLS maturity     Critical                Use audited components
                                                  and mature TLS
                                                  termination

  Unbounded worker        High                    Limits, backpressure,
  concurrency                                     isolation

  Queue semantics         High                    Document delivery
  misunderstood                                   guarantees and
                                                  idempotency

  Premature compile-time  Medium                  Prototype after basic
  generation                                      API stabilizes

  Performance assumptions Medium                  Reproducible benchmarks
  are wrong                                       

  Abstraction duplicates  High                    Blood-first integration
  Blood                                           policy

  API instability         High                    Stability labels and
                                                  release policy
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 34. Recommended Initial Scope

Milestone publik pertama sengaja dibuat kecil. Status terhadap
baseline Blood 0.0.28 dicatat agar dokumen tidak menjanjikan yang
belum terbukti:

## Must have

-   Application -- **Verified** sebagai komposisi `provide`
    (Bab 7), bukan tipe `App`.
-   HTTP integration -- **Verified** (`http.serve` + derive app).
-   Router -- **Verified** upstream (`{param}`, conflict saat
    compile). Wildcard/group upstream: PoC pending.
-   Route parameters -- **Verified** (`{id}` bertipe).
-   Context -- **Verified** sebagai kontrak request-scoped Bab 10,
    bukan tipe baru.
-   Text/JSON response -- **Verified** (return value handler).
-   Middleware -- **Verified** sebagian (wrapper `http.App`,
    `DocsApp`); CORS/logger PoC pending.
-   Error handling -- **Verified** (`impl http.Status`).
-   Basic configuration -- **Verified** (layer args + env).
-   Lifecycle -- **Verified** sebagian (startup/cleanup scope);
    graceful shutdown PoC pending.
-   Tests -- **Verified** (Loopback, TestServer).
-   Documentation -- dokumen ini; API reference menyusul.

## Should have

-   Route groups -- upstream via `prefix`/`mount`; facade Bloodlust
    PoC pending.
-   Request body parsing -- **Verified** (`@http.body`).
-   Query parsing -- upstream tersedia; PoC Bloodlust pending.
-   CORS -- tersedia upstream; PoC pending.
-   Logger -- kandidat (package `log` tersedia); PoC pending.
-   Request ID -- kandidat; PoC pending.
-   Recovery -- sebagian terverifikasi (error mapping); trap
    runtime tidak dapat dipulihkan.
-   Test client -- **Verified** upstream (Loopback/TestServer).

## Should not block the first milestone

-   ORM.
-   Authentication suite lengkap -- auth dasar (register/login/me)
    termasuk milestone `0.1.0` karena sudah terverifikasi pada
    eksperimen (`examples/authentication`); authorization policy suite tetap
    di luar milestone pertama.
-   Distributed queue.
-   Workflow engine.
-   Scheduler.
-   gRPC.
-   MCP.
-   Runtime inspector.
-   Compile-time client generation -- typed client derive sudah ada
    upstream; fasad Bloodlust di atasnya adalah pekerjaan lanjutan.
-   Complex dependency injection framework.

Scope ini melindungi identitas minimalist sekaligus membuka jalur
ekstensi yang bersih.

------------------------------------------------------------------------

# 35. Final Architecture Decisions

The following decisions summarize the current direction.

  -----------------------------------------------------------------------
  Area                                Decision
  ----------------------------------- -----------------------------------
  Framework identity                  Minimalist HTTP framework

  Language                            Blood

  Public API                          Explicit service/layer + provide
                                      (fluent builder hanya Proposal,
                                      menunggu PoC)

  Abstraction                         Balanced

  Feature model                       Modular packages

  Runtime model                       HTTP, worker, scheduler, combined,
                                      multi-process

  Core                                Small and independent from optional
                                      modules

  HTTP implementation                 Integrate Blood HTTP through an
                                      adapter

  Routing                             Deklaratif via @derive(http.Api);
                                      Router difinalisasi saat serve

  Middleware                          Wrapper http.App terkomposisi
                                      via provide (onion pipeline)

  Context                             Request-scoped, not a universal
                                      service locator

  Dependency composition              Prefer native Blood
                                      services/layers/capabilities

  Database                            SQL-first integration; ORM not
                                      mandatory

  Authentication                      Separate authentication from
                                      authorization

  Crypto/TLS                          Use audited implementations; do not
                                      invent primitives

  Background work                     Bounded, cancellable, retry-aware

  Observability                       Modular logging, metrics, tracing

  Advanced generation                 Compile-time API contract as later
                                      milestone

  Repository                          `Hemorva-HQ/hemorva`
                                      (lokal: `bloodlust/`)

  Versioning                          `0.0.x` fondasi -> `0.1.0` rilis
                                      pertama terpakai -> `0.x.y`
                                      iterasi -> `1.0.0` hanya bila
                                      Blood v1 stabil (Bab 37)
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 36. Immediate Next Steps

Urutan berikutnya (keputusan terkunci 2026-12-31):

1.  Selaraskan dokumen ini dengan struktur dan milestone baru
    (Bab 5, 29, 37 revisi ini) -- **selesai pada rilis dokumen ini**.
2.  ~~Scaffold `bloodlust/` sebagai workspace satu package~~
    **Selesai** -- workspace kini hidup di folder `hemorva/` dengan
    toolchain terpin `0.0.28`.
    (Tahap A pada 5.2) dan pin toolchain di manifest.
3.  Pindahkan `examples/rest-api` -> `examples/rest-api` dan
    `examples/authentication` -> `examples/authentication` tanpa menulis ulang
    logika; sesuaikan `namespace`/manifest ke member workspace.
4.  Kerjakan PoC pending yang memblokir `0.1.0`: query parameters
    di fasad, CORS wrapper, request ID/logger dasar, dan putuskan
    graceful shutdown (`serve_on_signals`) masuk atau ditunda
    eksplisit dari `0.1.0`.
5.  Bekukan public API terkecil yang sudah Verified (pola derive +
    `provide` + `DocsApp`) untuk `0.1.0`.
6.  Tambahkan CI (`blood check/test/lint/build`) dan contoh
    hello-world sebelum memperluas package opsional apa pun.
7.  Terapkan peta repo Bab 39: `bloodlust` publik sejak
    `0.0.1`; `website` (Cloudflare Pages) menyusul pada
    kerangka yang sama; `skills` + `awesome-hemorva` lahir
    di `0.1.0`.
8.  Bangun `hemorva create` (Bab 38) setelah template
    `examples/hello-world` stabil -- scaffold tidak memblokir
    `0.1.0` bila template-nya sudah jalan sebagai contoh biasa.

9.  Konsolidasi `0.0.4`: bekukan pola inti (secara internal), pindahkan
    hello-world ke `examples/hello-world`, dan formalkan logo B sebagai
    aset repo sebelum pekerjaan middleware `0.1.0` dimulai.

# 37. Versioning & Compatibility Policy

Bab ini adalah kontrak versi Bloodlust. Ia mengikat Bab 29
(milestone), Bab 5.5 (stability level), dan Bab 32 (kebijakan
contribution). Bila ada konflik, bab ini yang menang untuk urusan
penomoran versi.

## 37.1 Skema versi

Bloodlust memakai SemVer dengan makna khusus selama masa `0.x`:

| Bentuk | Makna | Contoh |
|---|---|---|
| `0.0.y` | Fondasi/eksperimen; untuk pengembangan dan CI. Belum dianjurkan untuk pengguna luar. | `0.0.1`, `0.0.2`, `0.0.3` |
| `0.1.0` | Rilis pertama yang bisa dipakai: HTTP foundation stabil untuk API sederhana. | `0.1.0` |
| `0.x.0` (`x>=2`) | Satu milestone fitur baru per kenaikan (developer experience, backend essentials, runtime expansion -- lihat Bab 29). | `0.2.0`, `0.3.0` |
| `0.x.y` patch | Perbaikan bug/dokumentasi tanpa fitur baru dan tanpa breaking change yang disengaja. | `0.1.1`, `0.2.1` |
| `1.0.0` | Kontrak stabil penuh. **Hanya** bila Blood sendiri sudah v1 stabil. | `1.0.0` |

Aturan keras:

-   **Dilarang merilis `1.0.0` (atau `1.x`) selama Blood masih
    `0.x` experimental.** Kelimpahan fitur bukan alasan; syaratnya
    adalah stabilitas Blood upstream.
-   Menaikkan toolchain Blood yang dipin (misalnya `0.0.28` ->
    berikutnya) minimal menaikkan patch Bloodlust, dan dicatat di
    CHANGELOG beserta matrix kompatibilitas.
-   Urutan rilis awal adalah `0.0.1 -> 0.0.2 -> 0.0.3 -> 0.1.0`.
    Patch di dalam `0.0.x` boleh lebih dari tiga bila eksperimen
    membutuhkan; yang dikunci adalah `0.1.0` sebagai gerbang
    "bisa dipakai".

## 37.2 Janji kompatibilitas per fase

-   **`0.0.x`:** tanpa janji kompatibilitas. API boleh berubah
    kapan saja; CHANGELOG mencatat perubahan material.
-   **`0.1.x` sampai `0.x.y` (`x>=1`):** tanpa janji back-compat
    semantik penuh (mengikuti posisi Blood yang masih `0.x`),
    tetapi: (a) setiap breaking change dicatat di CHANGELOG,
    (b) migration note wajib untuk perubahan public API,
    (c) label stabilitas per package (Bab 5.5) ditegakkan --
    `Stable` di dalam `0.x` berarti "tidak berubah tanpa catatan
    migrasi", bukan janji abadi.
-   **`1.0.0` ke atas:** SemVer penuh. Breaking change hanya lewat
    major baru; minor boleh menambah API; patch hanya memperbaiki.

## 37.3 Compatibility matrix

Setiap rilis mencatat pasangan versi yang teruji:

``` text
Bloodlust 0.1.0  <->  Blood 0.0.28  (http, sql, sql.sqlite, jwt, crypto)
```

Matrix ini hidup di `CHANGELOG.md` dan `docs/internals/
blood-compatibility.md`. Rilis yang belum lolos matrix Blood
tertentu tidak boleh mengklaim kompatibel dengannya.

## 37.4 Deprecation

-   API yang akan dihapus ditandai `Deprecated` minimal satu
    rilis minor sebelum penghapusan (di `0.x`), dan mengikuti
    major policy setelah `1.0.0`.
-   Penghapusan selalu disertai pengganti dan catatan migrasi,
    atau alasan eksplisit bila tidak ada pengganti.

------------------------------------------------------------------------

# 38. Scaffolding & Project Initialization (`bloodlust create`)

Bab ini menjawab: bagaimana pengguna membuat proyek backend baru
tanpa menyalin repo framework secara manual -- padanan
`bun create elysia` / `create-hono` di ekosistem JS.

## 38.1 Realita Blood 0.0.28 yang membatasi desain

-   `blood new [PATH] [--name PKG] [--lib | --workspace]` adalah
    satu-satunya perintah pembuatan proyek upstream. Tidak ada
    flag `--template`, tidak ada katalog template, tidak ada
    placeholder substitution.
-   Hasil `blood new` adalah package kosong (`main.blood` berisi
    greeting + `package.blood` minimal). Semua isi backend
    (deps `http`/`sql`/`jwt`, grants, `DocsApp`, DDL, env) harus
    ditulis oleh alat di atasnya.
-   Distribusi package di Blood bersifat git-based: tidak ada
    registry pusat. Konsumen mengambil package lewat
    `blood pkg add github:owner/repo@<tag>`
    (`Dep { name: ..., source: .Git { url: ..., tag: ... } }`),
    lalu `blood pkg lock` mem-pin commit + hash di
    `package.lock`.

Konsekuensi: scaffold Bloodlust **tidak bisa** berupa flag baru
pada `blood new`. Ia harus berupa program terpisah yang menjalankan
`blood new` sebagai langkah pertama, lalu menimpa/menambah file
template dan menjalankan `blood pkg lock`.

## 38.2 Bentuk perintah

``` text
bloodlust create <path> [--name PKG] [--template <nama>]
bloodlust create <path> --auth          # alias template auth
bloodlust create <path> --db sqlite     # alias template rest-api
bloodlust create --help
```

-   `<path>` -- folder tujuan (dibuat bila belum ada; gagal bila
    sudah terisi proyek lain, kecuali `--force` eksplisit).
-   `--name PKG` -- nama package Blood (default: nama folder
    yang disanitasi ke aturan nama package Blood:
    huruf/digit/`_`/`-`/`.`; segmen diawali huruf atau `_`).
-   `--template <nama>` -- salah satu template terdaftar
    (38.4). Tanpa flag, default adalah `hello-world`.

Perintah ini membutuhkan binary `blood` di `PATH`; bila tidak ada,
ia berhenti dengan pesan instalasi (bukan diam-diam mengunduh
toolchain).

## 38.3 Cara kerja (urutan pasti)

1.  **Validasi** -- periksa `blood --version`; catat versi untuk
    dicetak dan untuk pin `toolchain` pada manifest hasil.
2.  **`blood new <path> --name <pkg>`** -- delegasikan pembuatan
    package kosong ke upstream; jangan menulis ulang logika
    `blood new`.
3.  **Timpa manifest** -- tulis `package.blood` versi template:
    `entry`, `deps` (`http` dengan caps sesuai, `sql` +
    `sql.sqlite` bila template DB, `jwt`/`crypto` bila template
    auth), `grants` transitif yang diminta upstream, dan
    `toolchain` terpin.
4.  **Tulis sumber** -- salin file template ke folder tujuan
    (`main.blood` atau struktur multi-file template),
    mengganti placeholder nama package/entry secara tekstual
    yang terdefinisi (tanpa mesin template umum).
5.  **Kunci dependensi** -- jalankan `blood pkg lock` di folder
    hasil; gagal di langkah ini = scaffold gagal (folder tidak
    ditinggalkan setengah jadi tanpa pesan jelas; sediakan
    `--keep-on-failure` hanya untuk debug).
6.  **Verifikasi opsional** -- bila `--verify` (atau default pada
    rilis stabil): jalankan `blood check` dan `blood test` di
    proyek hasil; laporkan hasilnya, jangan klaim sukses bila
    gagal.
7.  **Cetak langkah berikut** -- perintah `blood run`, URL docs
    (`/docs`), dan variabel env yang relevan, persis seperti
    yang terbukti pada eksperimen.

Scaffold tidak mengimpor kode framework dari path lokal pembuat
alat; semua hasil harus dapat di-build sebagai proyek mandiri
setelah `blood pkg lock`.

## 38.4 Katalog template

Template adalah folder contoh yang hidup di repo framework
(hasil Bab 5.2 Tahap A). Scaffold menyalinnya, bukan menemukannya
kembali. Saat ini `examples/` berisi tiga folder:
`hello-world`, `rest-api`, dan `authentication`.

| Template | Sumber | Isi minimum | Status |
|---|---|---|---|
| `hello-world` (default) | `examples/hello-world` | Service derive + `provide` + `DocsApp`, tanpa DB/auth | Wajib `0.1.0` |
| `rest-api` (`--db sqlite`) | `examples/rest-api` | CRUD produk di SQLite, migrasi versioned `sql.migrate` | Wajib `0.1.0` |
| `auth` | `examples/authentication` | Register/login/me, Argon2id + JWT, secret via env | Wajib `0.1.0` |
| `worker` / `realtime` / gabungan | contoh lanjutan (Bab 29 `0.4.x`) | Sesuai milestone fiturnya | Proposal |

## 38.5 Struktur proyek hasil scaffold

Contoh hasil `bloodlust create my-api` (template `rest-api`):

``` text
my-api/
|-- package.blood        <- deps http/sql/sql.sqlite + grants + toolchain
|-- package.lock         <- terpin oleh blood pkg lock (di-generate, jangan edit manual)
|-- main.blood           <- service + layer Live + DocsApp + main (provide)
|-- main_tests.blood     <- test berdampingan (gaya Blood)
|-- .gitignore
|-- .env.example         <- DB_PATH, JWT_SECRET bila relevan (tanpa secret asli)
`-- README.md            <- cara run/check/test + URL /docs
```

Untuk proyek multi-file (setelah `0.1.0`), template boleh memakai
folder sumber per package bila manifest menyatakan `src:`;
konvensinya mengikuti `blood guide packages`, bukan struktur
`src/` ala bahasa lain yang dipaksakan.

File yang **tidak** dibuat scaffold: binary hasil build, file
database (`*.db*`), dan `package.lock` buatan tangan. Ketiganya
adalah artefak hasil perintah, bukan template.

## 38.6 Distribusi alat scaffold

Dua tahap, mengikuti prinsip pecah-belakangan Bab 5:

-   **Tahap 1 (`0.1.x` awal):** script/shell wrapper tipis di repo
    `bloodlust` (`tools/create` atau binary kecil) yang melakukan
    urutan 38.3 di atas template folder. Cukup untuk membuktikan
    alur.
-   **Tahap 2 (setelah `0.1.0`):** repo terpisah
    `Hemorva-HQ/hemorva-cli` (nama terkunci, Bab 39) berisi
    program Blood (atau
    binary terkompilasi dari program tersebut) dengan perintah
    `bloodlust create`. Repo CLI mengimpor template dari
    `bloodlust` pada tag tertentu -- bukan menyalin kode secara
    bebas. Pengguna lalu dapat menjalankan misalnya:

    ``` sh
    blood pkg add github:Hemorva-HQ/hemorva-cli@v0.1.0
    blood run bloodlust.create -- my-api --template rest-api
    ```

    (Bentuk pemanggilan persis mengikuti mekanisme program
    `pub fn main()` multi-program pada `package.blood` upstream.)

Alat scaffold **tidak** menjadi dependency framework. Proyek hasil
scaffold hanya bergantung pada package `bloodlust` dan package
upstream (`http`, `sql*`, `jwt`, `crypto`) sesuai template-nya.

## 38.7 Non-goals scaffold v1

-   Tidak ada registry template pusat, marketplace, atau unduhan
    template pihak ketiga.
-   Tidak ada mode interaktif wajib (semua flag dapat diberikan
    lewat CLI; prompt hanya sebagai kenyamanan opsional).
-   Tidak ada migrasi versi proyek lama -- pengguna menjalankan
    `blood pkg update` untuk menaikkan dependensi, sesuai
    mekanisme upstream.

------------------------------------------------------------------------

# 39. Peta Repo Organisasi (Multi-Repo)

Bab ini mengunci repo apa saja yang diperlukan, kapan lahirnya,
dan visibilitasnya. Ia melengkapi Bab 5 (layout di dalam repo
`bloodlust`) dan Bab 38 (scaffold) -- bab ini mengatur hubungan
antar-repo di organisasi `Hemorva-HQ`.

## 39.1 Keputusan terkunci (2026-12-31)

-   Nama repo scaffold: **`hemorva-cli`** (bukan `scaffold`).
-   Hosting website: **Cloudflare Pages** (static export Astro +
    Fumadocs).
-   Visibilitas: **`hemorva` publik sejak `0.0.1`** agar orang
    bisa mencoba; repo turunan mengikuti milestone di bawah.
-   Semua repo pada akhirnya publik. Tidak ada repo privat
    permanen; yang privat hanyalah yang belum lahir.

## 39.2 Peta repo

| Repo | Isi | Lahir pada | Visibilitas |
|---|---|---|---|
| `hemorva` | Framework: workspace Blood, package `hemorva`, `examples/` | `0.0.1` | Publik sejak `0.0.1` |
| `website` | Situs landing + docs (Astro + Fumadocs, tema ala blood-lang.org) | Kerangka `0.0.1`, penuh `0.1.0` | Publik |
| `skills` | Skill coding-agent `hemorva` (`SKILL.md`, references, examples) | `0.1.0` | Publik |
| `awesome-hemorva` | Daftar kurasi: framework, docs, package upstream, template, showcase | `0.1.0` (germ: daftar awal) | Publik |
| `hemorva-cli` | Alat `hemorva create` (Bab 38) | Sesudah `0.1.0` | Publik |

Aturan anti-repo-kosong: repo hanya dibuat bila ia lahir membawa
isi yang terverifikasi. `skills` tanpa API beku, `awesome` tanpa
tautan yang jalan, dan CLI tanpa template stabil adalah repo
kosong yang dilarang dibuat lebih awal.

## 39.3 Kerangka `website` (v0.0.1)

Folder `website/` lokal sudah berisi proyek Astro bawaan
(Astro 7.x, Bun). Langkah yang dikunci:

1.  Pindahkan ke repo `Hemorva-HQ/website` (publik).
2.  Di folder website, jalankan `npx @fumadocs/cli@latest agent`
    dan ikuti panduan yang dicetaknya. Template resmi yang dipilih:
    Framework Astro + konten Fumadocs MDX. Jangan menulis kode
    Fumadocs dari ingatan.
3.  Deploy statis ke Cloudflare Pages.
4.  Tema: tiru **bahasa visual** blood-lang.org (latar gelap
    `#090909`, tipografi besar, hero satu kalimat + perintah
    instalasi) lewat token tema Fumadocs (`--fd-*`) dan layout
    landing kustom. **Tidak** menyalin aset, WASM, atau teks milik
    blood-lang.org.

Halaman minimum kerangka: landing `/`, docs `/docs`, stub
changelog. Konten penuh mengikuti Bab 31 dan tiba di `0.1.0`.

## 39.4 Urutan kelahiran (ringkas)

``` text
0.0.1  hemorva (publik) + website kerangka (Cloudflare Pages)
0.1.0  website penuh + skills + awesome-hemorva (seed)
       -> semua publik, tag versi selaras v0.1.0
0.1.x+ hemorva-cli (setelah template examples/ stabil)
```

Hubungan antar-repo selalu lewat tautan dan `blood pkg add`
(`.Git { rev }`) pada tag rilis -- tidak ada kode framework yang
disalin antar-repo.

------------------------------------------------------------------------

## Final principle

Bloodlust should make ordinary backend development feel simple without
making advanced backend behavior opaque.

The developer-facing API may be fluent and concise. The underlying
architecture must remain explicit about ownership, resource lifetime,
errors, cancellation, concurrency, and runtime boundaries.

**Small core. Modular capabilities. Native execution. Predictable
behavior.**

That is the architectural foundation of Bloodlust.
