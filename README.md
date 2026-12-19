# Ev Lab Sunucusu — Güvenlik Değerlendirmesi ve Sertleştirme

Kendi ev laboratuvar sunucuma uçtan uca bir **penetrasyon testi + sertleştirme** çalışması. Amaç: açıkları bulmak, nasıl sömürüldüğünü anlamak ve kapatmak — hepsi kendi altyapımda, eğitim amaçlı.

> ⚠️ Tüm testler kendime ait sistemlerde, izinli ve eğitim amaçlı yapılmıştır.

![Kali Linux saldırgan kutusu](screenshots/01-kali-masaustu.png)

---

## 🎯 Özet

| Metrik | Sonuç |
|---|---|
| Taranan servis | 11 |
| Bulgu | 1 Yüksek, 1 Orta, 3 Düşük |
| **Çözülen** | **Hepsi (5/5)** ✅ |
| Güvenli bulunan (doğrulandı) | SQLi, XSS, kaynak sızıntısı, DB erişimi |

Tüm bulgular aynı çalışmada **düzeltildi ve bağımsız araçlarla doğrulandı.**

---

## 🖧 Ortam / Mimari

- **Hedef:** Ubuntu Server 24.04 (Proxmox VE üzerinde sanal makine)
- **Erişim:** Tailscale (mesh VPN) + yerel ağ (LAN)
- **Saldırgan:** Kali Linux 2026.3 VM (aynı Proxmox lab'inde kuruldu)
- **Servisler:** SSH, BIND DNS, Nginx (HTTPS), Samba, Zabbix, iki özel web uygulaması (Python todo API + Node.js hız testi)

## 🔬 Metodoloji

1. **Keşif** — port tarama, servis/sürüm tespiti
2. **Enumerasyon** — servis-arayüz bağlama analizi (`0.0.0.0` vs `127.0.0.1`), güvenlik duvarı
3. **Web uygulama testi** — başlıklar, CORS, kimlik doğrulama, SQL injection, XSS, kaynak sızıntısı
4. **Sertleştirme ve doğrulama** — her bulguyu kapat, aynı saldırıyı tekrarlayarak teyit et

## 🔎 Keşif — Firewall Dersi

Aynı sunucu, iki farklı bakış açısı. **Soldaki LAN'dan** (ufw devrede → `996 filtered`), **sağdaki Tailscale'den** (ufw atlanıyor → tüm portlar açık).

![nmap LAN vs Tailnet](screenshots/03-nmap-lan-vs-tailnet.png)

**Çıkarım:** `ufw` yalnızca fiziksel ağ/internet kenarını koruyor; Tailscale trafiği onu atlıyor. nmap'in `filtered` (firewall yutuyor) ile `closed` (firewall yok, port dinlenmiyor) ayrımı, savunmanın nerede devrede olduğunu bile ele veriyor.

## 🛡️ Bulgular ve Çözümler

| # | Bulgu | Seviye | Çözüm | Durum |
|---|---|---|---|---|
| 1 | Samba — gevşek misafir/imzalama ayarları | Düşük | `map to guest=Never`, imzalama zorunlu, yazıcı paylaşımları kapatıldı | ✅ |
| 2 | **TaskFlow API — kimlik doğrulaması yok** (Broken Access Control) | **Yüksek** | HTTP Basic Auth eklendi (parola systemd env'de) | ✅ |
| 3 | CORS wildcard (`Access-Control-Allow-Origin: *`) | Orta | Kaldırıldı (uygulama same-origin) | ✅ |
| 4 | Bilgi sızıntısı (`Server` başlığı sürüm veriyor) | Düşük | Sürüm gizlendi | ✅ |
| 5 | HTTP güvenlik başlıkları eksik | Düşük | CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy eklendi | ✅ |

### En kritik bulgu (#2) — Kimlik doğrulaması yok → düzeltildi

**Önce:** `curl .../api/lists` → tüm veri, girişsiz dönüyordu (OWASP Top 10 #1).
**Sonra:** aynı istek artık **401 Unauthorized** veriyor; uygulama tarayıcıda giriş istiyor.

![401 Unauthorized](screenshots/02-api-401-auth.png)

![Tarayıcı giriş kutusu](screenshots/04-login.png)

Sertleştirmenin altın kuralı: güvenlik maksimuma çıkarıldı **ama** meşru erişim korundu (tarayıcıdan `isa` kullanıcısıyla giriş çalışıyor).

## 🧪 Araçlarla Doğrulama

Düzeltmeler tek kaynağa güvenilmeden, farklı araçlarla çapraz doğrulandı:

- **nikto** — ~8000 kontrol, **0 zafiyet**; eklenen tüm güvenlik başlıkları tanındı.
- **whatweb** — `X-Frame-Options`, `CSP`, `Referrer-Policy`, gizlenmiş `Server` başlığını bağımsızca teyit etti.
- **sqlmap** — tüm enjeksiyon teknikleri (boolean/error/time-based/UNION) denendi → `not injectable`. Backend parametreli sorgu kullanıyor.

SQL Injection **üç yöntemle** kapatıldı: manuel tek tırnak, manuel `' OR '1'='1`, ve sqlmap.

## ✅ Test Edilip Güvenli Bulunanlar

| Kontrol | Sonuç |
|---|---|
| SQL Injection | Parametreli sorgu — güvenli (3 araç) |
| Kaynak kod sızıntısı | Dizin geçiş (path traversal) koruması mevcut |
| XSS | İstemci tarafı `escapeHtml()` |
| Veritabanı erişimi | MariaDB `127.0.0.1`'e bağlı, dışarı kapalı |
| Güvenlik duvarı | ufw aktif, `default deny incoming` |

## 📚 Kazanılan Beceriler

Ağ keşfi · servis enumerasyonu · güvenlik duvarı analizi · web uygulama güvenliği (CORS, kimlik doğrulama, güvenlik başlıkları, SQLi/XSS) · Samba sertleştirme · bul→düzelt→doğrula döngüsü · Kali Linux araç zinciri · raporlama.

## 🧰 Kullanılan Araçlar

`nmap` · `nikto` · `whatweb` · `sqlmap` · `curl` · `smbutil` · `ss` · `testparm` · Kali Linux · Proxmox VE · Tailscale

---

*Bu çalışma, kendi ev lab ortamında eğitim amaçlı yürütülen bir güvenlik öz-değerlendirmesinin çıktısıdır.*
