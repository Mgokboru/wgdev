# Log Webhookları

## Yapılandırma
`wgdev_logs/config.lua` ve `qb-core/config.lua` içinde Discord webhook URL'leri tanımlanır.

## Kanallar

| Kanal | İçerik |
|---|---|
| `anticheat` | Item injection, çift client, exploit denemeleri |
| `police` | Polis duty on/off, envanter erişim |
| `inventory` | Eşya transferleri |
| `aracparcalama` | Araç chop log'u |
| `sanskutusu` | Şans kutusu açma log'u |
| `bank` | Banka işlemleri |
| `kapide` | Kapı kilit aç/kapa |
| `cuzdan` | Cüzdan / para hareketleri |

## Format
qb-log üzerinden:
```lua
TriggerEvent("qb-log:server:CreateLog", "kanal_adi", "Başlık", "renk",
    "Body markdown destekli", isImportant)
```

Body alanında **bold**, `code`, `\n` çalışır.

## Renk Kodları
- `red` — kritik (anticheat)
- `orange` — uyarı
- `green` — başarılı işlem
- `blue` — bilgi
- `default` — gri
