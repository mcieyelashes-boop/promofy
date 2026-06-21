# Promofy 🛍️

🌐 **Live:** https://mcieyelashes-boop.github.io/promofy/

Tool untuk penjual online (UMKM/olshop) bikin materi promo cepat dari foto produk polos:
**foto → konten feed/story rapi + caption otomatis + katalog yang bisa di-share ke WA/IG.**

Satu file (`index.html`), 100% jalan di browser/HP. Tidak ada server, tidak ada biaya hosting, data tersimpan di perangkat pengguna (localStorage).

## Fitur

- **Upload foto** (tap atau drag-drop) — foto polos otomatis ditaruh di kartu bersih, langsung kelihatan profesional.
- **4 template**: Bersih, Malam, Promo (ada label diskon %), Pastel.
- **2 format**: Feed 1:1 (1080×1080) & Story 9:16 (1080×1920), resolusi penuh siap upload.
- **Harga coret otomatis** → muncul label hemat % + ribbon promo.
- **Caption otomatis** 4 gaya (Hard-sell / Santai / Lucu / Pro) dengan hashtag, tombol "Variasi lain".
- **Identitas toko** (nama + WA) nempel otomatis di semua konten.
- **Katalog**: simpan banyak produk → satu gambar katalog rapi + salin daftar harga.
- **Export**: Download PNG, Bagikan (Web Share API → langsung ke WA/IG di HP), Kirim caption ke WA.

## Cara jalanin (lokal)

Cukup buka `index.html` di browser. Untuk akses dari HP di jaringan yang sama:

```bash
python -m http.server 8790 --directory .
# buka http://<ip-komputer>:8790 di HP
```

## Cara deploy (gratis)

Karena cuma static file, deploy ke mana saja:

- **Netlify Drop** — drag folder ini ke https://app.netlify.com/drop. Selesai, dapat URL.
- **Vercel** — `vercel deploy` di folder ini.
- **GitHub Pages** — push, aktifkan Pages.
- **Cloudflare Pages** — connect repo / upload.

## Ide monetisasi

Produk ini sengaja ringan supaya gampang dijadikan SaaS/freemium:

1. **Freemium watermark** — versi gratis kasih watermark kecil di pojok; "Pro" hilangin watermark + buka semua template. (Tambahkan kondisi di fungsi `render()` footer.)
2. **Langganan bulanan** (mis. Rp29rb/bln) — buka template premium, format tambahan (carousel, banner marketplace), hapus watermark.
3. **Bayar per pack** — jual paket template tematik (Ramadhan, Imlek, Flash Sale) atau pack "AI generate caption".
4. **White-label** — jual ke komunitas/reseller dengan logo & template mereka.

### Cara nambah template

Tambahkan entri di objek `THEMES` (di `<script>`): cukup atur `accent`, `bg`, `bg2`, `ink`, `sub`, `onAccent`, `grad`, dan opsional `ribbon`. Otomatis muncul sebagai chip pilihan.

## Roadmap singkat (kalau mau dilanjut)

- [ ] Hapus background foto otomatis (integrasi remove.bg / model on-device).
- [ ] Template carousel multi-slide.
- [ ] Banner marketplace (Shopee/Tokopedia) ukuran khusus.
- [ ] Gate "Pro" + watermark untuk model freemium.
- [ ] Generate caption pakai AI (Claude API) untuk variasi tak terbatas.

---
Semua proses di perangkat pengguna — tidak ada foto/ data yang dikirim ke server.
