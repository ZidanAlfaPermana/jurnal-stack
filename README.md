# Jurnal Magang: Sistem Utuh (Docker Compose)

Aplikasi jurnal harian peserta magang (peserta menulis jurnal, mentor mereview).
Terdiri dari API Express + TypeScript, database PostgreSQL, dan frontend React.

## Prasyarat
Docker Desktop (berjalan). Tiga folder berdampingan:

    api-magang-new/   (repo backend)
    magang-web/       (repo frontend)
    jurnal-stack/     (repo ini)

## Menjalankan dengan Docker
    cd jurnal-stack
    Copy-Item .env.example .env
    docker compose up --build

Buka http://localhost:8080.

## Akun contoh
    docker compose run --rm migrate node dist/seeds/seed-akun-contoh.js

| Peran | Email | Kata sandi |
|---|---|---|
| Peserta | peserta@contoh.id | Rahasia123 |
| Mentor | mentor@contoh.id | Rahasia123 |

Akun ini hanya untuk demo lokal.

## Menjalankan tanpa Docker
(tautkan ke README backend dan frontend: PostgreSQL lokal, `npm run dev`)

## Menjalankan tes
Backend: `npm test` dan `npm run test:int`. Frontend: `npm run test:run`.

## Keputusan teknis
(daftar singkat: migrasi sebagai layanan sendiri, nginx sebagai satu pintu masuk tanpa CORS, volume untuk data, kunci rahasia tidak masuk image)

## Tangkapan layar
(satu atau dua gambar atau GIF)