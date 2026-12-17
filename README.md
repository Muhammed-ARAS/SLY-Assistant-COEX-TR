# SLY Assistant — COEX Türkçe Sürümü (v0.7.35.3)

Star Atlas SAGE (Based) için geliştirilmiş, **tamamen Türkçe arayüze kavuşturulmuş**, **resmi Star Atlas Gateway RPC**'sine geçirilmiş ve **COEX hız optimizasyonları** eklenmiş güncel Tampermonkey kullanıcı betiği.

---

## 🚀 Hızlı Kurulum (Tek Tıkla)

1. Tarayıcınızda [Tampermonkey](https://www.tampermonkey.net/) eklentisinin kurulu olduğundan emin olun.
2. Aşağıdaki kurulum linkine tıklayın:
   👉 **[SLY Assistant TR — Tek Tıkla Yükle (v0.7.35.3)](https://raw.githubusercontent.com/Muhammed-ARAS/SLY-Assistant-COEX-TR/main/SLY_Assistant.user.js)**
3. Açılan Tampermonkey sekmesinde yeşil **"Yükle"** (veya *"Yeniden Yükle"*) butonuna basın.
4. [based.staratlas.com](https://based.staratlas.com/) sayfasına gidin veya sayfayı yenileyin. Bot Türkçe olarak hazır olacaktır!

---

## ✨ Bu Sürümde Neler Var?

* 🛰️ **Yeni Star Atlas Gateway Entegrasyonu:** Dışarıdan alınan ve kapanan Ironforge servisi yerine, resmi `mainnet-rpc.staratlas.com` gateway'ine taşındı.
* 🔧 **Aktif SAGE ALT (Address Lookup Table) + Null Koruması (v0.7.35.3 · 17 Ara 2026):** Star Atlas tarafından kapatılan eski iki tablo kaldırılarak güncel 2 aktif tabloya (Swift42 resmî çözümü) geçildi; bir tablo gelecekte kapansa veya RPC geçici hata verse bile filoların donmaması için `getALTs()` null, bozuk state ve yeniden deneme korumasıyla sertleştirildi.
* 🌐 **Tam Türkçe Arayüz:** Filolar, madencilik, ikmal, tarama, koordinatlar ve ayar sekmeleri tamamen Türkçeleştirildi.
* ⚡ **COEX Hız Optimizasyonu:** Madencilik ve ikmal sonrası gereksiz uzun bekleme süreleri güvenli sınırlar içinde kısaltıldı (15s → 12s, 20s → 5s, 10s → 6s).
* 🔄 **Otomatik Güncelleme:** Betik `@updateURL` desteği içerir. Yeni bir düzeltme geldiğinde Tampermonkey betiği arka planda otomatik olarak günceller.

---

## ⚙️ Gereksinimler

* Google Chrome, Brave veya Microsoft Edge
* [Tampermonkey](https://www.tampermonkey.net/) Eklentisi
* Star Atlas Based hesabı

---

**Topluluk:** Coexist (COEX) Guild  
**Katkıda Bulunanlar:** SLY, niofox, SkyLove512, anthonyra, [AEP] Valkynen, Risingson, Swift42, Sakaleyn
