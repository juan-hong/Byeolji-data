# Byeolji data

Per-game data packs for [Byeolji](https://github.com/juan-hong/Byeolji), a free all-in-one game overlay for PC and Android.
The app downloads them from this repository's releases when you pick a game in the game select window.

Games so far: Genshin Impact, Wuthering Waves (beta), Honkai: Star Rail (beta), Silver Palace (beta).
Place and category names come in 9 languages for Genshin Impact, Honkai: Star Rail and Silver Palace (English, 한국어, 日本語, 简体中文, 繁體中文, Português, Русский, Bahasa Indonesia, Español) and 7 for Wuthering Waves (no Russian or Indonesian). Packs published before December 2026 may have fewer.

- `manifest` release: `manifest.json` (version, size, SHA-256 of each pack and of every file inside).
  Keys: `<game>` is the Windows pack, `<game>@android` is the Android pack.
- `<game>-data-<n>` releases: `<game>.zip` (Windows)
- `<game>-android-data-<n>` releases: `<game>-android.zip` (Android)

Game maps, icons and resource locations belong to their publishers (HoYoverse, Kuro Games, Elementa).
Byeolji is an unofficial fan project, not affiliated with them. If you are a rights holder and want something removed,
please contact support@byeolji.app and it will be taken down right away.
