# APK AI Studio — Full-Stack Siap Deploy ke Vercel

Pengguna web Anda **tidak perlu** mengisi API key atau token GitHub. Semua kunci disimpan aman di server Vercel.

## Setup Pemilik Web (1x Saja)

1. Buat repositori GitHub baru (pilih **Public** agar kuota menit build APK gratis tanpa batas).
2. Ekstrak folder ini dan push ke branch `main`.
3. Buat GitHub Personal Access Token (izin: `repo` dan `workflow`).
4. Login ke [Vercel](https://vercel.com), klik **Add New Project**, pilih repo GitHub tadi.
5. Di bagian **Environment Variables**, tambahkan:
   - `GEMINI_API_KEY` = API key Gemini baru dari Google AI Studio
   - `GEMINI_MODEL` = `gemini-2.0-flash`
   - `GITHUB_REPO` = `username/nama-repo`
   - `GITHUB_TOKEN` = token `ghp_...` milik Anda
   - `GITHUB_BRANCH` = `main`
6. Klik **Deploy**.

## Pengalaman Pengguna Akhir

Buka link Vercel Anda → tulis prompt → pilih mode (`Auto` / `WebView` / `Native`) → klik **Buat & Build .APK** → langsung download file `.apk` murni!
