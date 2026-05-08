# Anti-Cheat Sistemi

## Yapılandırma
`qb-core/config.lua` içinde **AntiCheat** bloğu:

| Ayar | Değer | Açıklama |
|---|---|---|
| `ItemInjectionBan` | `true` | İzinsiz item enjekte etme tespiti → otomatik ban |
| `WeaponLogEnabled` | `true` | Silah eylemlerini log'a yaz |
| `MetadataClamping` | `true` | Açlık/susuzluk gibi metadatayı 0-100 aralığına zorla |
| `AllowedEventItems` | `{'bs','snowball'}` | Network event'ten gönderilebilecek item whitelist'i |

## Tespit Edilen Davranışlar
- **Çift client (multi-account / aynı PC iki karakter):** otomatik ban
- **Item enjeksiyonu:** `AllowedEventItems` dışı item TriggerEvent → ban + log
- **Karakter silme exploit'i:** anormal hızlı karakter siliniyorsa flag
- **Para limitleri:** cash 25M, bank 30M, blackmoney 45M aşımı → flag
- **Metadata clamp:** hunger/thirst gibi alanlar 0-100 dışına çıkarsa kapanır

## Her Script Bazlı Whitelist
Bireysel scriptlerde de whitelist mantığı var:

- `wgdev_taco`: `Config.AllowedItems` (tacomeet, tacos, limeandice, tequila, burrito, temales)
- Whitelist dışı item add denemesi → `qb-log` "anticheat" + DropPlayer

## Logging
Webhook channels:
- `police` — polis duty / envanter
- `inventory` — envanter erişim
- `anticheat` — exploit denemeleri

## Ban Politikası
- **Standart ban süresi:** kalıcı (`expire = 2145913200` → 2038)
- **Banlanan veriler:** name, steam, license, discord, ip, reason, bannedby
- **Banneby alanı:** her zaman `wGdev`
