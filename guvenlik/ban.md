# Ban Politikası

## Ban Türleri

### Otomatik (Anti-Cheat)
- **Item Injection** — `qb-core` AntiCheat
- **Çift Client** — aynı oyuncudan paralel oturum
- **Para Limit Aşımı** — manipülasyon ile cash/bank şişirme
- **Karakter Silme Exploit'i** — hızlı sıralı silme tespiti
- **Script-bazlı whitelist ihlali** — örn. taco scriptinde olmayan item gönderme

### Manuel
- Admin komutları üzerinden (`/ban`, `pulsar-admin`, `wgdev_admin`)

## Ban Veritabanı Şeması
```sql
CREATE TABLE bans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    steam VARCHAR(255),
    license VARCHAR(255),
    discord VARCHAR(255),
    ip VARCHAR(255),
    reason TEXT,
    expire INT,
    bannedby VARCHAR(255)
);
```

## Süre
- **Kalıcı ban:** `expire = 2145913200` (Unix timestamp 2038-01-19)
- **Geçici ban:** ileri tarih timestamp

## Ban Uygulayan Etiketi
- Tüm otomatik banlar: `wGdev`
- Manuel banlar: admin'in adı
