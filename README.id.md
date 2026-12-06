# Obsidian Veil — Graphite & Silver

[English](README.md)

Tema Omarchy pribadi (`obsidian-veil`): desktop hitam matte berlapis dengan aksen graphite–silver untuk coding di VS Code, foot, Claude Code, dan Codex. Paletnya bernama "Stealth Black". Dibuat di Omarchy 4.5.0-2 dan diuji di **Omarchy 4.6.0-1** (Hyprland Lua + Omarchy shell). Spesifikasinya ada di `CLAUDE.md`.

## Pasang

```bash
omarchy theme install https://github.com/ramaanindyaa/omarchy-obsidian-veil-theme
```

Perintah ini memasang tema dan langsung menerapkannya: warna, bar, menu, notifikasi, terminal, VS Code, dan wallpaper. Repo ini hanya berisi file tema dan tidak menjalankan apa pun.

### Extras opsional

Omarchy membuang file `*.lua` dari tema hasil clone git, dan tema tidak boleh memasang hook. Karena itu sentuhan tambahan ada di repo terpisah, [obsidian-veil-extras](https://github.com/ramaanindyaa/obsidian-veil-extras): border 1 px, sudut 5 px, dan animasi singkat lewat hook `theme-set` Omarchy, ikon folder graphite, font menu IBM Plex Sans, wallpaper Resend, font VS Code dan foot, backup dengan rollback otomatis, serta alat validasi. Tema tetap berjalan tanpa extras.

## Struktur

```text
colors.toml              palet kanonik Omarchy (+ warna border Hyprland)
shell.*.toml             override section bar/popup/notifikasi/tooltip/launcher/menu
vscode-theme.json        tema VS Code (dirender dari template Omarchy)
backgrounds/             Black Ribbons (default) & Black Dune — Unsplash License
preview.png              screenshot asli untuk theme switcher (Neovim, btop, terminal, Nautilus)
unlock.png               logo unlock Plymouth (hanya Omarchy 4.5 ke bawah)
preview-unlock.png       render nyata `omarchy plymouth preview` (Omarchy 4.5)
docs/                    device-audit, design, typography, wallpaper-sources, validation
```

Wallpaper asli disimpan di luar repo, di `~/Pictures/obsidian-veil/` (bisa diganti lewat variabel `SB_ORIGINALS_DIR`). Folder itu dan tiga turunan Resend tidak di-commit; lihat `docs/wallpaper-sources.md`.

## Ikon

Omarchy 4.6 menghapus tema ikon Yaru dan memakai ikon Adwaita untuk semua tema, sedangkan Files (file manager Omarchy) menggambar ikonnya sendiri. Karena itu Obsidian Veil tidak lagi menyertakan `icons.theme`. Ikon folder graphite yang dulu dibangun [extras](https://github.com/ramaanindyaa/obsidian-veil-extras) dari Yaru-blue sudah dipensiunkan; `enable-extras.sh --hook` menghapusnya dan kembali ke Adwaita.

Omarchy 4.6 juga menggambar ikon aplikasinya sendiri (launcher, dock) dengan warna tema. Karena accent tema ini abu-abu, Omarchy akan memakai warna biru dan ungu dari palet, jadi `colors.toml` menetapkan `icon_main = #A9B4C2`, `icon_main_end = #D7DCE2`, dan `icon_mark = #7E8794` supaya ikon tetap graphite dan silver.

## Memakai

- Pilih tema: menu Omarchy → Theme → **Obsidian Veil**, atau `omarchy theme set obsidian-veil`.
- Ganti wallpaper: `omarchy theme bg next` atau `omarchy theme bg-switcher`. Wallpaper tambahan (jpg/png/webp, **bukan** avif) bisa diletakkan di `~/.config/omarchy/backgrounds/obsidian-veil/`.
- Update dari GitHub: `omarchy theme update`.

### Tipografi

| Area | Font | Ukuran |
| --- | --- | --- |
| VS Code editor | JetBrains Mono (fallback ikon JetBrainsMono Nerd Font) | 14 px / line height 22, weight 400, ligatures off |
| VS Code terminal | JetBrainsMono Nerd Font | 14 px |
| foot (Claude Code, Codex) | JetBrainsMono Nerd Font | 11 pt |
| Launcher/menu | IBM Plex Sans (Medium untuk judul baris) | default shell |
| Bar, jam, notifikasi | tetap alias `monospace` / Liberation Sans (keterbatasan shell) | — |

Paket font: `sudo pacman -S --needed ttf-jetbrains-mono ttf-ibm-plex`. Font VS Code dan foot dipasang oleh [extras](https://github.com/ramaanindyaa/obsidian-veil-extras) opsional (`typography.sh`), yang menolak berjalan bila font belum terpasang. Detail lengkap ada di `docs/typography.md`.

### Boot splash dan layar login

Di Omarchy 4.6, boot splash (termasuk prompt buka disk terenkripsi) dan layar login adalah buatan Omarchy sendiri dan otomatis mengambil warna dari `colors.toml` setiap kali tema diterapkan: latar `#101216`, teks `#D7DCE2`, aksen `#A9B4C2`, error `#D08484`. Tidak ada yang perlu diterapkan manual.

`unlock.png` (wordmark Omarchy dari tema bawaan matte-black, lisensi MIT, dengan gradasi silver `#EEF1F5` → `#7E8794`) hanya dipakai Plymouth di **Omarchy 4.5 dan sebelumnya**, lewat `omarchy plymouth set by theme obsidian-veil` (butuh sudo) dan `omarchy plymouth reset`. Perintah itu sudah tidak ada di Omarchy 4.6.

Lock screen sesi adalah komponen lain (Omarchy shell). Warnanya sudah mengikuti tema lewat section `[lock]`.

## Opsional

- **Claude Code**: palet "Omarchy" sudah tersedia. Untuk memakainya, pilih `custom:omarchy` lewat `/theme` atau jalankan `omarchy-theme-set-claude --activate`.
- **Codex** mengikuti warna ANSI terminal.

## Keterbatasan

- Bergantung pada internal Omarchy 4.6: override `shell.<section>.toml`, `OMARCHY_MENU_FONT`, template `hyprland.lua`, dan path state. [Extras](https://github.com/ramaanindyaa/obsidian-veil-extras) menyediakan `validate.sh --installed` dan `check-compat.sh` untuk memeriksanya setelah upgrade Omarchy.
- ANSI slot 0 = background (aturan Omarchy).
- `preview.png` adalah screenshot asli 1920×1080 (layar perangkat ini, tanpa upscaling), sementara tema bawaan memakai 2560×1440. Terminal di pratinjau memakai 8 pt agar btop muat di panel seperempat layar; ukuran harian foot tetap 11 pt.
