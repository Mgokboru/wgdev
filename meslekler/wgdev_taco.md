# wgdev_taco — Taco Mesleği

Burgershot lokasyonunda taco/burrito/temales/tequila üretim mesleği.

## Lokasyon
Burgershot — `~11, -1599, 29`

## İş Akışı
1. **[E] Ellerini Yıka** — Hijyen ön şartı
2. **[E] Et Pişir** — `tacomeet` üretir
3. **[E] Taco Hazırla** — `tacomeet` → `tacos`
4. **[E] Burrito Hazırla** — `tacomeet` → `burrito`
5. **[E] Temales Hazırla** — `tacomeet` → `temales`
6. **[E] Tekila Malzemeleri Hazırla** — `limeandice` üretir
7. **[E] Tekila Hazırla** — `limeandice` → `tequila`

## Item'lar
| Item | Label |
|---|---|
| `tacomeet` | Taco Eti |
| `tacos` | Taco |
| `burrito` | Burrito |
| `temales` | Temales |
| `limeandice` | Limon ve Buz |
| `tequila` | Tekila |

## Güvenlik
- Server-side **`Config.AllowedItems`** whitelist
- Whitelist dışı item add denemesi → `qb-log` "anticheat" + DropPlayer
- Quantity hard-clamp: 1-5 arası
- İlk işlemden önce **el yıkama** zorunluluğu

## Bağımlılıklar
- qb-core
