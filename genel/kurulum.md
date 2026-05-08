# Kurulum

## Gereksinimler
- **txAdmin** veya manuel server runner
- **MySQL 5.7+** / **MariaDB 10.4+**
- **Artifact:** son stable FXServer (cfx-server-data)
- **OS:** Windows / Linux

## Adımlar

### 1. Veritabanı
1. Yeni bir MySQL veritabanı oluştur.
2. `qb-core/dump.sql` ve script-bazlı `.sql` dosyalarını import et.
3. `oxmysql/connection_string` ayarla.

### 2. server.cfg
- `ensure [wG]` — kategori-bazlı yükleme (manuel ensure gerekmez).
- Webhook URL'lerini `qb-core/config.lua` ve `wgdev_logs` config'lerine ekle.

### 3. İlk başlatma
```
cd server-data
fxserver.exe +exec server.cfg
```

### 4. Admin yetkisi verme
İlk admin için txAdmin Players panel veya:
```sql
INSERT INTO permissions (license, permission) VALUES ('license:xxx', 'god');
```

### 5. Telefon
LBPHONE lisansını ayarla, `LBPHONE/config.lua` üzerinden.

### 6. Multichar
ZSX_Multicharacter slot sayısı `config.lua`'da.

## Sorun Giderme
- **Resource yüklenmedi** → server.cfg'de `[wG]` klasörünün altında olduğunu doğrula.
- **MySQL hatası** → `oxmysql` versiyonu güncel mi?
- **Anti-cheat ban patladı** → `qb-core/config.lua` AntiCheat bloğunu gözden geçir.
