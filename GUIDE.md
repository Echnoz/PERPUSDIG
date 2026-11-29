# Guide Setup Proyek PERPUSDIG
guide setup proyek

- **Repo:** https://github.com/Echnoz/PERPUSDIG.git
- **Stack:** Next.js 16, TypeScript, Tailwind CSS, shadcn/ui, Prisma 7, PostgreSQL

---

## 1. Yang perlu diinstal dulu

1. **Node.js** versi 24.11 ke atas, atau 22.12 ke atas. Cek dengan `node -v`.
2. **Git** dan **akun GitHub**. 
3. **VS Code** dengan ekstensi ESLint, Tailwind CSS IntelliSense, dan Prisma.
4. **PostgreSQL 16 ke atas** atau **Docker Desktop**, salah satu saja.

---

## 2. Clone dan install

1. Clone repo:
   ```
   git clone https://github.com/Echnoz/PERPUSDIG.git
   ```
2. Masuk ke folder proyek, lalu buka di VS Code.
3. Install dependency:
   ```
   npm install
   ```

---

## 3. Isi file `.env`

1. Salin `.env.example` menjadi `.env`:
   - Windows: `copy .env.example .env`
   - Mac/Linux: `cp .env.example .env`
2. Isi nilainya:
   - `DATABASE_URL`: sesuaikan user, password, dan port database lokalmu.
   - `JWT_SECRET`: buat dengan perintah berikut, lalu tempel hasilnya.
     ```
     node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
     ```
   - `STORAGE_DRIVER=local`
3. File `.env` **jangan pernah di-commit**. Tiap orang punya `.env` sendiri.

## DATABASE
database jangan diapa-apain dulu, masih belum fix