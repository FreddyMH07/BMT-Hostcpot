
# Template Hotspot WiFi - PT. Berkah Mana Tahan

Template halaman login hotspot untuk karyawan PT. Berkah Mana Tahan.

## Informasi Perusahaan
- **Nama**: PT. Berkah Mana Tahan
- **Website**: berkahmaju.id
- **Alamat**: Tiyuh Suka Jaya, Kec. Gunung Agung, Kab. Tulang Bawang Barat, Provinsi Lampung - Indonesia
- **Telepon**: 082259053215

## Konfigurasi Login

Template ini dikonfigurasi khusus untuk **login karyawan** dengan username dan password.

Konfigurasi di `login.html`:
```javascript
var config = {
    loginMessage : "Masukkan Username dan Password karyawan Anda",
    setCase : "false", // lowercase, uppercase or false (atur huruf besar/kecil otomatis)
}
```

### Pengaturan setCase:
- `"lowercase"` - username otomatis huruf kecil
- `"uppercase"` - username otomatis huruf BESAR
- `"false"` - username sesuai yang diketik (default)

## Upload ke MikroTik

1. Login ke MikroTik via WinBox atau WebFig
2. Buka menu **Files**
3. Upload semua file template ke folder `/hotspot/`
4. Pastikan struktur folder tetap terjaga (css/, img/, dll)

## Konfigurasi MikroTik

Di menu **IP > Hotspot > Server Profiles**, pastikan:
- **HTML Directory**: hotspot
- **HTTP PAP**: ✓ (Centang)
- **Login By**: HTTP CHAP (untuk keamanan)

## File-file Penting

- `login.html` - Halaman login karyawan
- `status.html` - Status koneksi user
- `logout.html` - Halaman setelah logout
- `success.html` - Halaman selamat datang
- `error.html` - Halaman error
- `css/style.css` - Styling halaman
- `img/BMT Logo transparan.png` - Logo perusahaan (transparan)

## Fitur-fitur Template

✅ **Password Toggle** - Show/hide password dengan icon  
✅ **Loading Indicator** - Animasi saat proses login  
✅ **Error Message Enhanced** - Pesan error yang informatif  
✅ **Session Timer** - Waktu login ditampilkan di status  
✅ **Auto Refresh** - Status page refresh otomatis setiap 30 detik  
✅ **Responsive Design** - Optimal di mobile, tablet, dan desktop  
✅ **Smooth Animations** - Entrance animation yang menarik  
✅ **IT Support Link** - Link langsung ke helpdesk  

## Support

Untuk bantuan teknis, hubungi IT Support:
- **Helpdesk**: [https://helpdesk.sahabatagro.co.id/](https://helpdesk.sahabatagro.co.id/)
- **Telepon**: 082259053215

---
**Developer**: Freddy Mazmur (2025)

