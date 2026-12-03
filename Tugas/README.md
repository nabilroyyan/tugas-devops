# Tugas Praktikum DevOps

**Mata Kuliah:** DevOps
**Nama:** Muhammad Nabil Royyan
**NRP:** 3126640032

Kumpulan laporan praktikum Bab 1–9, praktikum PMB DevSecOps, dan jawaban soal review. Setiap bab punya folder `gambar/` yang memuat tangkapan layar keluaran asli tiap perintah, dan laporannya disusun mengikuti cheatsheet di [`../cheatsheets/`](../cheatsheets).

## Daftar Laporan

| Bab | Judul | Laporan | Gambar |
|---|---|---|---|
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps | [bab 1/bab-1.md](<bab 1/bab-1.md>) | 7 |
| 2 | Konsep Container dan Instalasi Docker | [bab 2/bab-2.md](<bab 2/bab-2.md>) | 15 |
| 3 | Docker Compose: Nginx, Flask, dan PostgreSQL | [bab 3/bab-3.md](<bab 3/bab-3.md>) | 21 |
| 4 | Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS | [bab 4/bab-4.md](<bab 4/bab-4.md>) | 31 |
| 5 | PostgreSQL, pgAdmin, Volume, Backup, dan Restore | [bab 5/bab-5.md](<bab 5/bab-5.md>) | 31 |
| 6 | Centralized Logging dengan Fluent Bit dan PostgreSQL | [bab 6/bab-6.md](<bab 6/bab-6.md>) | 27 |
| 7 | Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | [bab 7/bab-7.md](<bab 7/bab-7.md>) | 37 |
| 8 | Hardening Container, Secrets, Trivy, dan Private Registry | [bab 8/bab-8.md](<bab 8/bab-8.md>) | 36 |
| 9 | IAM, OIDC, PKCE, dan RBAC dengan Keycloak | [bab 9/bab-9.md](<bab 9/bab-9.md>) | 34 |
| PMB | Centralized Logging Aplikasi PMB — Fluent Bit + PostgreSQL | [pmb/laporan-pmb.md](pmb/laporan-pmb.md) | 26 |

## Inti Tiap Tugas

- **Bab 1** — DevSecOps sebagai sistem sosio-teknis: threat statement, baseline laboratorium, dan opsi keamanan Docker (`apparmor`, `seccomp`, `cgroupns`).
- **Bab 2** — Container vs VM, instalasi dan verifikasi Docker, pull/run container, build image kustom, serta pembersihan container.
- **Bab 3** — Compose tiga layanan (Nginx, Flask, PostgreSQL): network terpisah, named volume, healthcheck, dan `depends_on`.
- **Bab 4** — Reverse proxy Apache/Nginx, sertifikat TLS self-signed, TLS termination, access log, dan isolasi akses backend.
- **Bab 5** — PostgreSQL di container: `init` schema, pgAdmin, persistensi volume, backup `pg_dump -Fc`, dan uji restore.
- **Bab 6** — Centralized logging: driver Docker ke Fluent Bit lalu PostgreSQL (JSONB), korelasi `request_id`, dan uji buffering.
- **Bab 7** — Monitoring: Prometheus, cAdvisor, Node Exporter, Grafana, recording/alert rules, dan simulasi alert CPU.
- **Bab 8** — Hardening image, secret build-time, scan Trivy sebagai security gate, dan private registry ber-TLS dengan autentikasi.
- **Bab 9** — IAM dengan Keycloak: OIDC + PKCE, RBAC viewer/admin, uji negatif, hardening, dan pengumpulan evidence.
- **PMB** — Aplikasi PMB end-to-end: pemisahan database transaksi vs log terpusat, structured log tanpa PII, kronologi insiden via SQL, retry/timeout/recovery, dan evidence tanpa secret. Tangkapan layar UI aplikasi yang berjalan ada di [subbab 8 laporan](pmb/laporan-pmb.md) (`24-ui-login.png`, `25-ui-form.png`, `26-ui-status.png`).

## Review

- [review.md](review.md) — jawaban 50 soal review Bab 1–5 (DevSecOps, container, network/storage, reverse proxy & TLS, PostgreSQL).

## Materi Ajar

Berkas sumber materi (Bab 1–17) berada di root repositori: [bab-01.md](../bab-01.md) hingga [bab-17.md](../bab-17.md). Cheatsheet per praktikum ada di [`../cheatsheets/`](../cheatsheets). Paket lab PMB ada di [`../pmb-devsecops-lab/`](../pmb-devsecops-lab).
