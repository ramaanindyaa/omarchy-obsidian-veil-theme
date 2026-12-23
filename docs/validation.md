# Validasi — 5 November 2026 (Omarchy 4.5.0-2)

> Catatan (22 Nov 2026): `scripts/` dan `extras/` yang disebut di dokumen ini sudah dipindah ke repo terpisah [obsidian-veil-extras](https://github.com/ramaanindyaa/obsidian-veil-extras), karena tema Omarchy tidak boleh membawa kode.

Bagian awal mencatat pengujian saat tema masih bernama `stealth-black` dan dipasang dari subfolder `theme/`. Hasil setelah restrukturisasi ke `obsidian-veil` (`omarchy theme install`) ada di bagian terakhir.

Status: **LULUS** = diperiksa dan sesuai · **GAGAL** · **BELUM DIUJI** (dengan alasan).

## Statis (`scripts/validate.sh --installed`)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| `colors.toml` diparse `tomllib` | LULUS | 24 nilai hex valid, semua key dikenal `omarchy-theme-color` |
| Resolusi ANSI/cursor/mode | LULUS | color0 = `#101216` (aturan Omarchy), color1–15 = tabel spesifikasi, cursor `#EEF1F5`, mode dark |
| `shell.*.toml` (6 file) diparse | LULUS | key datar, hex valid |
| `vscode-theme.json` JSON valid, tanpa placeholder | LULUS | 786 nilai warna; key penting dicek (editor/sidebar/status/selection/gutter/error/warning/terminal/komentar) |
| `hyprland.lua` | LULUS | `luac -p` + `hyprctl configerrors` kosong setelah apply |
| `bash -n` semua skrip | LULUS | ShellCheck tidak terpasang → BELUM DIUJI (tidak dipasang otomatis) |
| Wallpaper dapat didekode | LULUS | 4× 3840×2160 JPEG, 1× 3240×2160 JPEG |
| Salinan terpasang = proyek | LULUS | `diff -rq` |
| Diff fungsional | LULUS | Satu-satunya perubahan di luar tema/state Omarchy: `settings.json` VS Code baris `workbench.colorTheme` (`Tokyo Night` → `Omarchy`), oleh mekanisme Omarchy |

### Kontras WCAG (dihitung, bukan disalin)

| Pasangan | Rasio |
| --- | --- |
| foreground / background | 13.59:1 |
| muted / background | 6.60:1 |
| foreground / surface | 12.38:1 |
| muted / surface | 6.01:1 |
| foreground / hover `#20242B` | 11.29:1 |
| muted (placeholder) / hover | 5.48:1 |
| bright_fg / selection (teks terpilih) | 11.74:1 |
| foreground / selection | 9.65:1 |
| accent / background (fokus) | 8.92:1 |
| accent / wallpaper_base (border aktif) | 9.48:1 |
| red (urgent) / bar | 6.53:1 |
| debug fg / debug bg (status bar VS Code) | 6.90:1 |
| nomor baris `#6E7580` / background | ≥3:1 (informasi sekunder) |
| semua warna semantik / background dan / surface | 5.95–8.35:1 |

ANSI (informasi saja — tidak diklaim semua kombinasi lolos): ANSI 0 di atas background 1.00:1 (tak terlihat), putih di atas blue 1.73:1, bright white di atas red 2.53:1. Kombinasi teks-di-atas-latar-berwarna seperti ini rendah pada palet pastel; bergantung pada aplikasi.

## Sesi desktop

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| `omarchy theme set stealth-black` | LULUS | `OMARCHY_THEME_WAIT=1`; `theme-set.log` kosong (tidak ada retint gagal) |
| Error baru vs baseline | LULUS | `hyprctl configerrors` kosong sebelum & sesudah |
| Nilai Hyprland live | LULUS | border 1, active `ffa9b4c2`, inactive `ff30353d`, rounding 5, gaps 5/10 tidak berubah, blur off, animasi windows 1.8 ds |
| Opacity foot | LULUS | `hyprctl getprop … opacity` = 1 (aktif & tidak aktif) |
| Screenshot desktop (eDP-1, scale 1.25) | LULUS | border silver 1 px terlihat, sudut membulat, bar 28 px utuh tanpa teks terpotong, workspace aktif ditandai, wallpaper cover tanpa stretch. Screenshot hanya di scratchpad sesi, tidak disimpan di proyek |
| Notifikasi | LULUS | Notifikasi uji: surface `#191C21`, border silver tipis, teks terbaca |
| foot (terminal aktif) | LULUS | Warna dari `foot.ini` tema; Claude Code berjalan dan terbaca |
| VS Code ekstensi tema | LULUS (statis) | `~/.vscode/extensions/omarchy-theme/themes/omarchy-color-theme.json` identik dengan `theme/vscode-theme.json`; `colorTheme` = `Omarchy` |
| VS Code visual (editor, sidebar, diff, squiggle, terminal terintegrasi) | BELUM DIUJI | VS Code tidak sedang terbuka; tidak dibuka agar tidak mengganggu pekerjaan. Buka VS Code dan periksa |
| Brave chrome | LULUS (statis) | Kebijakan `BrowserThemeColor #101216` tertulis oleh Omarchy. Konten situs tidak ikut tema |
| GTK/Nautilus | LULUS (statis) | `prefer-dark`, ikon `Yaru-blue` (default Omarchy tanpa `icons.theme`). Visual Nautilus BELUM DIUJI |
| Launcher/menu, OSD, tooltip | BELUM DIUJI visual | Override section terpasang di `shell.toml` aktif; buka `Super+Space`/menu untuk memeriksa |
| Lock screen | BELUM DIUJI | Tidak mengunci sesi saat pengguna bekerja; periksa manual saat lock berikutnya |
| btop, Neovim, tmux, lazygit, Obsidian | BELUM DIUJI visual | Dihasilkan template Omarchy dari palet |
| Wallpaper per monitor | LULUS | Hanya 1 monitor |
| Tema lain tetap bisa dipilih | LULUS | `omarchy theme list` memuat semua tema bawaan + "Stealth Black"; override Hyprland bersifat per-tema |
| Install ulang tanpa perubahan | LULUS | "sudah identik; tidak ada perubahan", tidak ada backup baru |
| Rollback | LULUS (dry-run) | `rollback.sh --dry-run` merencanakan `omarchy theme set tokyo-night`, verifikasi background `2-quattro.webp`, hapus direktori tema bila hash cocok. **End-to-end belum dijalankan** agar tema tetap aktif |

## Tipografi

Lihat `docs/typography.md`. Ringkasan: font terdaftar dan ter-resolve ke varian yang tepat (LULUS); shell memuat IBM Plex Sans Regular/Medium untuk menu (LULUS); glyph Nerd Font tersedia (LULUS); rollback tipografi diuji end-to-end hingga identik byte-per-byte (LULUS); visual VS Code dan jendela foot baru BELUM DIUJI.

## Unlock (Plymouth) dan pemeriksaan menyeluruh sebelum publikasi

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| `unlock.png` | LULUS | PNG RGBA 800×188, transparan, wordmark silver tanpa glow |
| `preview-unlock.png` | LULUS | Dirender oleh `omarchy plymouth preview '#101216' '#D7DCE2'`, bukan mockup |
| Plymouth diterapkan ke boot | BELUM DITERAPKAN | Butuh sudo dan mengubah layar boot/dekripsi; perintahnya ada di README |
| `validate.sh --installed` | LULUS | Termasuk salinan terpasang identik dan `hyprctl configerrors` kosong |
| `--dry-run` semua skrip | LULUS | install, apply, rollback, build, build_unlock, typography, fetch-wallpaper: exit 0 |
| `foot --check-config` | LULUS | — |
| Journal user (60 menit, prioritas err) | LULUS | Satu-satunya entri adalah probe `sudo -n true` dari proses audit |
| Log Omarchy shell | LULUS | Hanya peringatan generik Omarchy (portal app ID, nama modul plugin), tidak terkait tema |
| Pemindaian kredensial di file repo | LULUS | Tidak ada token, kata sandi, atau email |
| Clone baru → `fetch-wallpaper.sh --all` → `build.sh` → `validate.sh` | LULUS | SHA256 unduhan Resend identik dengan file asli pengguna; working tree tetap bersih setelah build |

Tidak ada klaim performa atau baterai.

## Setelah restrukturisasi ke `obsidian-veil` (`omarchy theme install`)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| Kesiapan repo untuk `omarchy theme install` | LULUS | `colors.toml` di root, tidak ada `*.lua`/config terminal/`vscode.json` di root, nama repo → slug `obsidian-veil` |
| `install.sh --local` (clone `file://`) | LULUS | Hook dipasang sebelum theme-set; extras aktif; border 1, rounding 5; opacity foot 1; font menu Plex Sans |
| Migrasi dari `stealth-black` | LULUS | State/backup dipindah ke `~/.local/state/obsidian-veil` (symlink relatif); direktori lama dihapus setelah hash cocok |
| Rollback end-to-end (sungguhan) | LULUS | Kembali ke `tokyo-night` + `2-quattro.webp`; hook, clone, wallpaper Resend, font foot, dan key font VS Code terlepas; `settings.json` identik byte-per-byte dengan backup pre-install; `hyprctl configerrors` kosong |
| Install dari GitHub (`install.sh`, URL origin) | LULUS | Clone dari GitHub, commit = proyek, hook menambahkan extras saat theme-set dari tema lain, Black Ribbons sebagai wallpaper awal |
| `enable-extras.sh` dari folder tema terpasang (Cara 1) | LULUS | Idempoten; clone tetap bersih (tidak ada file yang ditulis ke dalam repo) |
| Restart shell oleh hook | BELUM DIUJI langsung | Variabel `OMARCHY_MENU_FONT` sudah ada di lingkungan Hyprland dari sesi sebelumnya, jadi cabang restart tidak terpicu; akan terpicu pada login baru |

## Ganti tema dan update Omarchy (uji detail)

Snapshot diambil dari nilai live: `hyprctl getoption`, `hyprctl getprop`, `shell.toml` aktif, environment proses `quickshell`, `settings.json`, `foot.ini`.

| Skenario | Status | Hasil |
| --- | --- | --- |
| Obsidian Veil → Tokyo Night (mode menu, detached) | LULUS | border 2, rounding 0, animasi 3.79, opacity foot 0.985/0.96, bar 26, VS Code "Tokyo Night", tanpa marker extras, configerrors 0 |
| Tokyo Night → Obsidian Veil | LULUS | border 1, `#A9B4C2`/`#30353D`, rounding 5, animasi 1.80, opacity 1/1, bar 28, menu `#191C21`, VS Code "Omarchy", Black Ribbons diingat |
| Cepat: Tokyo → Obsidian → Kanagawa (jeda 0,3 dtk) | LULUS (setelah perbaikan) | Kanagawa bersih tanpa extras. Celah awal: Omarchy menjalankan hook milik switch yang sudah tergantikan; hook sekarang mengambil lock `omarchy-theme-set` dan memeriksa `theme.name` |
| Cepat: Tokyo → Kanagawa → Obsidian | LULUS | Semua fitur Obsidian aktif |
| `omarchy theme bg next` ×2, `hyprctl reload`, `omarchy theme refresh` | LULUS | Fitur tetap aktif, marker tetap 1 |
| Hook dipanggil 3× berturut-turut | LULUS (setelah perbaikan) | Bug awal: penanda diawali `--` sehingga dibaca `grep` sebagai opsi dan extras tertempel 4×. Diperbaiki dengan `grep -qF --` |
| Sandbox hook: tema aktif bukan obsidian / hook untuk tema lain / shell tanpa font env / pemanggilan ulang | LULUS | Tidak ada aksi / tidak ada aksi / reload Hyprland + restart shell / tidak dobel; hasil gabungan `hyprland.lua` lolos `luac -p` |
| Update Omarchy nyata 4.5.0-2 → 4.5.0-3 (12:20, setelah tema diterapkan 12:14) | LULUS | Tema tetap utuh; `check-compat.sh` 19/19 lulus pada 4.5.0-3 |
| Migrasi Omarchy (218 file) | LULUS (analisis) | Tidak ada yang menghapus tema, hook, atau wallpaper pengguna; beberapa menjalankan `omarchy-theme-refresh` (memicu hook) |
| Hook `post-update` otomatis | TIDAK DIPASANG | Pemasangan diblokir pengaman sesi karena membuat otomatisasi persisten tanpa izin eksplisit; tersedia sebagai opt-in `enable-extras.sh --update-check` |

## Ikon folder graphite

| Pemeriksaan | Status | Hasil |
| --- | --- | --- |
| `build-icons.sh` | LULUS | 251 PNG + 10 SVG diwarnai ulang, 256 symlink disalin, 0 symlink rusak; idempoten (stamp) |
| GTK4 `IconTheme.lookup_icon` | LULUS | `folder`, `folder-documents`, `folder-download`, `user-home`, `folder-music`, `folder-pictures`, `folder-videos`, `inode-directory` → ObsidianVeil-Graphite; ikon lain diwarisi Yaru |
| Ganti tema | LULUS | Tokyo Night → `Yaru-magenta`; kembali → `ObsidianVeil-Graphite`, border 1, Black Ribbons |
| Visual di Nautilus | BELUM DIUJI langsung | Tidak membuka jendela agar tidak mencuri fokus; pratinjau offline memakai file ikon yang dipilih GTK |

## Pratinjau theme switcher (`preview.png`)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| Screenshot asli | LULUS | `grim -o eDP-1` setelah memastikan workspace 9 aktif dengan tepat 4 jendela: Neovim + Neo-tree, btop, `ls -la`, Nautilus (Home), dengan layout 2×2 seperti tema bawaan. Jendela ditutup dan fokus dikembalikan sesudahnya |
| Resolusi | Catatan | 1920×1080 asli; tidak di-upscale ke 2560×1440 |
| Font terminal | Catatan | 8 pt via `foot -o` khusus pratinjau; pada 11 pt dan 9 pt btop menolak tampil (butuh minimal 80×24 sel). `foot.ini` tidak diubah |
| Percobaan pertama | GAGAL lalu diulang | Screenshot pertama menangkap workspace lain karena fokus berpindah; skrip pengambilan sekarang memeriksa workspace dan jumlah jendela sebelum `grim` |

## Hook post-update (dipasang atas permintaan pengguna)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| Pemasangan | LULUS | `enable-extras.sh --update-check` → `~/.config/omarchy/hooks/post-update.d/50-obsidian-veil-compat`, identik dengan `scripts/check-compat.sh`; hook post-update lain milik pengguna tidak diubah |
| Kondisi normal | LULUS | Dijalankan seperti `omarchy-hook` (`bash <file>`): tanpa output, tanpa notifikasi, exit 0 |
| Simulasi Omarchy berubah (`OMARCHY_PATH` palsu) | LULUS | 10 GAGAL, exit 1, notifikasi "Obsidian Veil: cek setelah update" terkirim |
| Dampak ke `omarchy update` | LULUS (analisis) | `omarchy-hook` menjalankan hook dengan `\|\| echo "Hook failed"`, jadi kegagalan cek tidak menghentikan update |
| Pelepasan | Tersedia | `rollback.sh` menghapus hook ini (hanya bila berisi penanda Obsidian Veil) |

## Wallpaper otomatis lewat hook (5 Nov 2026)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| Uji hook di HOME tiruan: hapus setelah tema hilang, simpan wallpaper aktif & file yang diubah, tidak menghapus bila tema masih ada | Lulus | 3 skenario |
| Uji hook di HOME tiruan: unduh di latar belakang (hook selesai 33 ms), tanpa unduhan ganda, backoff 1 jam setelah gagal, opt-out | Lulus | 5 skenario, `enable-extras.sh` diganti stub |
| Siklus nyata: `theme set matte-black` → `theme remove obsidian-veil` → hook post-boot dijalankan manual | Lulus | Resend 2–4 dan manifest terhapus; `~/Pictures/obsidian-veil` utuh |
| Siklus nyata: `omarchy theme install <repo>` | Lulus | 8 wallpaper tersedia (Resend dibangun dari file asli lokal, tanpa unduhan), dekorasi & ikon aktif, `hyprctl configerrors` kosong, `validate.sh --installed` 0 gagal |
| Hook post-boot dipicu oleh login sungguhan | Belum diuji | Tidak dilakukan logout/reboot; hook dijalankan manual dengan file yang sama |
| Unduhan nyata dari CDN Resend lewat hook | Belum diuji | Pada perangkat ini file asli lokal tersedia, jadi tidak ada unduhan |

## Publikasi (11 Nov 2026)

| Pemeriksaan | Status | Catatan |
| --- | --- | --- |
| Wallpaper 6–8 (sumber tidak diketahui) dikeluarkan dari repo dan seluruh riwayat | Lulus | `git filter-branch`; tidak ada blob/path tersisa di `git rev-list --objects --all` |
| Email commit diganti ke noreply GitHub | Lulus | Semua author/committer `…@users.noreply.github.com`; `user.email` repo diset ke noreply |
| Repo lama dihapus dan dibuat ulang sebagai public | Lulus | Commit lama `6523438` → 404 di GitHub; backup riwayat lama di `~/.local/state/obsidian-veil/backups/git-pre-public-*.bundle` |
| Tema terpasang disinkronkan ke riwayat baru | Lulus | Clone di-reset ke `origin/main`; 6–8 dibangun lokal ke folder wallpaper per-tema; `validate.sh --installed` 0 gagal; `hyprctl configerrors` kosong |
| PR galeri tema omarchy.org | Terbuka | https://github.com/omacom/omarchy-site/pull/749 — `obsidian-veil.webp` 1200×675, 92 KB dari `preview.png` |

## Validasi ulang di Omarchy 4.6.0-1 — 6 Desember 2026

Update Omarchy 4.5.0-3 → 4.6.0-1 (kernel 7.3.6, Hyprland 0.57.2) mengganti Plymouth/SDDM dengan boot splash Omarchy dan greetd, menghapus tema ikon Yaru (semua tema memakai Adwaita), dan mengganti Nautilus dengan Files (`folio`).

| Pemeriksaan | Hasil | Catatan |
| --- | --- | --- |
| `omarchy agent look theme` | LULUS | `problems: none`; semua key `colors.toml` ada, termasuk `brown = "#725E4D"` (3,06:1 terhadap background) |
| Black Dune tajam | LULUS | 3240×2160 JPEG dari asli Unsplash 6000×4000 (sebelumnya 1400×933) |
| `vscode-theme.json` dirender ulang dari template 4.6 | LULUS | Hasil identik byte demi byte; hash template diperbarui di extras |
| Boot splash & layar login | LULUS | `/var/lib/omarchy/login/colors`: background `#101216`, foreground `#d7dce2`, accent `#a9b4c2`, error `#d08484` |
| Ikon | LULUS | `icons.theme` dihapus; ikon ObsidianVeil-Graphite lama dihapus; GTK memakai `Adwaita` |
| Files (folio) solid | LULUS | Opacity 1.0 lewat `extras/hyprland-extras.lua` |
| `check-compat.sh` (extras) | LULUS | 24 lulus, 0 gagal |
| `validate.sh --installed` (extras) | LULUS | 86 lulus, 0 gagal (cek "clone bersih" diperbaiki: tidak lagi mencari `extras/theme-set-hook.sh` yang sudah pindah repo) |
| `hyprctl configerrors` | LULUS | Kosong |

## Validasi ulang di Omarchy 4.6.2-1 — 24 Desember 2026

Update Omarchy 4.6.0-1 → 4.6.1-1 (10 Des) → 4.6.2-1 (24 Des). Migrasi di antaranya hanya untuk hardware tertentu dan sistem; tidak ada yang menyentuh tema, `colors.toml`, atau template shell. Tema tidak perlu diubah.

| Pemeriksaan | Hasil | Catatan |
| --- | --- | --- |
| `omarchy agent look theme` | LULUS | `problems: none`; 2 wallpaper |
| Key `colors.toml` vs tema bawaan | LULUS | Key yang dipakai tema bawaan tapi tidak di sini (`splash_accent`, `splash_foreground`, `active_border_color`, `active_tab_background`) opsional; `splash_*` jatuh ke `accent`/`foreground` |
| Key ikon `icon_main`, `icon_main_end`, `icon_mark` | LULUS | Masih dibaca template ikon di `/usr/share/omarchy/icons/` |
| Override `shell.<section>.toml` | LULUS | Masih digabung ke `shell.toml`; tidak ada key template baru yang hilang di bar, popups, tooltip, notifications, launcher, menu |
| `vscode-theme.json` | LULUS | Identik dengan hasil render template 4.6.2 |
| `check-compat.sh` (extras) | LULUS | Semua titik integrasi dan sesi aktif lulus |
| `validate.sh --installed` (extras) | LULUS | 86 lulus, 0 gagal, setelah allowlist key diperbarui untuk `icon_*` dan `splash_*` (extras `a50f56c`) |
| `hyprctl configerrors` | LULUS | Kosong |
