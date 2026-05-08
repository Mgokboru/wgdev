# Sürüm Notları

## V2.0 — 2026

### Eklenenler
- `wgdev_armorsave` — armor logout/load metadata
- `wgdev_showid` — ALT tuşuyla ID gösterme
- `wgdev_medo` — /me /do komutları
- `wgdev_medsystem` — /med /nabzim
- `wgdev_cinematic` — sinematik mod
- `wgdev_sanskutusu` — şans kutusu
- `wgdev_taco` — taco mesleği (anti-cheat whitelist)
- `wgdev_npcspawn` — NPC ped spawn sistemi
- `wgdev_emlak` — emlakçılık
- `wgdev_dispatch` — ihbar sistemi
- `wgdev_safezone` — güvenli bölge
- `wgdev_polisaracac` — polis aracı kontrol

### Güvenlik
- Admin adı tüm banlarda `wGdev`
- AntiCheat config: ItemInjectionBan, WeaponLogEnabled, MetadataClamping
- AllowedEventItems whitelist: `bs`, `snowball`
- Metadata clamping (hunger/thirst 0-100)
- Çift client + item injection otomatik ban
- Para limitleri: cash 25M, bank 30M, blackmoney 45M
- Karakter silme exploit tespiti
- Polis duty + envanter erişim log'u
- Kalıcı ban expire: 2145913200 (2038)

### Değişenler
- `bb_realestate` → `wgdev_emlak` (DELETE+REWRITE)
- `bb_npcspawn` → `wgdev_npcspawn` (RENAME)
- `bb_radialmenu` → `qb-radialmenu` (MERGE)
- `bb_target` → `qb-target` (REPLACE)
- `bb_inventory` → `qb-inventory` (REPLACE)

### Korunanlar
- `bb_buyitem` (open-source replacement, user-tuned)
