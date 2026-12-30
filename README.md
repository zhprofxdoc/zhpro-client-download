# ZHPro Client — Downloads

Installer untuk **ZHPro Client**, klien peperiksaan rasmi UniMAP Smart Examination.

Versi terkini: **1.1.1 (Windows)** · **1.1.0 (macOS)**

## Muat turun

| Platform | Versi | Fail | Saiz |
| --- | --- | --- | --- |
| Windows 10/11 (64-bit) | **1.1.1** | [`ZHPro-Client-1.1.1-win-x64-Setup.exe`](ZHPro-Client-1.1.1-win-x64-Setup.exe) | 50 MB |
| macOS (Intel + Apple Silicon) | 1.1.0 | [`ZHPro-Client-1.1.0-macOS-universal.dmg`](ZHPro-Client-1.1.0-macOS-universal.dmg) | 1.1 MB |

> Windows 1.1.1 menambah sokongan pengesahan profil untuk platform mudah alih. Jika institusi
> anda mengedarkan fail `.zhpro` yang menyertakan lantai versi Android/iOS, pasang versi ini
> terlebih dahulu; fail tersebut akan ditolak oleh klien 1.1.0 dengan `PROFILE_FIELDS_INVALID`.

Semak SHA-256 dalam [`SHA256SUMS.txt`](SHA256SUMS.txt) sebelum memasang.

## Pemasangan macOS

1. Buka fail `.dmg` dan seret **ZHPro Client.app** ke folder **Applications**.
2. Buka **Applications**, kemudian klik dua kali **ZHPro Client**.
3. Kali pertama, macOS akan memaparkan amaran kerana aplikasi belum disahkan
   oleh Apple Developer ID. Untuk membuka:
   - **Klik kanan** (atau Control-click) pada **ZHPro Client** → **Open** → **Open**, atau
   - **System Settings → Privacy & Security → Open Anyway**.
4. Jika masih disekat, jalankan dalam Terminal:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/ZHPro Client.app"
   ```

Keperluan: macOS 12.0 atau lebih baru.

## Pemasangan Windows

1. Jalankan `ZHPro-Client-1.1.0-win-x64-Setup.exe` dan ikut arahan pada skrin.
2. Jika versi lama dipasang, nyahpasang dahulu.
3. Keperluan: Windows 10/11 x64 dan Microsoft Edge WebView2 Runtime.

## Cara guna

1. Pilih fail `.zhpro` yang dikeluarkan oleh pentadbir peperiksaan.
2. Masukkan **Encryption Password** apabila diminta.
3. Log masuk institusi dan masukkan **Enter Password** pada halaman peperiksaan.
4. **Quit Password** hanya untuk pengawas menamatkan peperiksaan.

## Sumber

Kod sumber: <https://github.com/zhprofxdoc/zhpro-client> (private).
Portal: <https://exam.zhproglobal.org>
