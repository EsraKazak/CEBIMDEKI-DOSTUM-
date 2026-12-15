# 🐄 Cebimdeki Dostum — Çiftlik & Sürü Yönetim Sistemi

**Cebimdeki Dostum**, büyükbaş ve küçükbaş hayvancılık işletmelerinin sürü takibini, padok/ahır yerleşimini, sağlık-aşı geçmişini, üreme/gebelik süreçlerini ve finansal hareketlerini tek bir merkezden yönetmesini sağlayan uçtan uca bir web uygulamasıdır.

🌐 **Canlı Uygulama:** [cebimdekidostum.vercel.app](https://cebimdekidostum.vercel.app/)

> 🔒 *Not: Bu depo, aktif olarak canlıda hizmet veren ürünün mimari özeti ve vitrin dokümantasyonu amacıyla oluşturulmuştur. Fikri mülkiyet ve üretim güvenliği nedeniyle kaynak kodları özel (private) depoda tutulmaktadır.*

---

## 🎯 Projenin Amacı ve Çözdüğü Problemler

Geleneksel hayvancılık işletmelerinde sürü verileri, aşı takvimleri, tohumlama tarihleri ve yem/bakım giderleri çoğunlukla kağıt defterlerde veya dağınık tablolarda tutulmaktadır. **Cebimdeki Dostum**, çiftlik sahiplerine ve veteriner hekimlere her cihazdan (mobil, tablet, masaüstü) erişilebilen modern, hızlı ve tamamen ücretsiz bir dijital yönetim paneli sunar.

---

## ✨ Öne Çıkan Özellikler

* **🏢 Çok Kiracılı (Multi-Tenant) Yapı:** Her kullanıcı kendi çiftlik hesabını oluşturur; veriler kullanıcı/çiftlik bazında tamamen izole edilir.
* **🐂 Kapsamlı Sürü & Hayvan Yönetimi:** Küpe numarası, ırk, cinsiyet, doğum tarihi, anne/baba soy kütüğü, canlı ağırlık ve durum (aktif, satıldı, vefat vb.) takibi.
* **🗺️ Görsel Ahır & Padok Krokisi:** Hayvanların bulunduğu padokların/bölmelerin görsel haritası, kapasite takibi ve padoklar arası hızlı transfer.
* **💉 Sağlık, Aşı ve Tedavi Takvimi:** Uygulanan aşılar, tedaviler, veteriner notları ve yaklaşan sağlık işlemleri için hatırlatmalar.
* **🧬 Üreme ve Gebelik Süreci:** Tohumlama kayıtları, tahmini doğum tarihi hesaplamaları ve buzağılama/doğum geçmişi.
* **💰 Gelir-Gider ve Stok Takibi:** Yem, ilaç, süt/hayvan satışı gibi finansal hareketlerin ve çiftlik envanterinin kontrolü.
* **🛡️ Kurumsal Düzeyde Güvenlik & Bot Koruması:**
  * JWT tabanlı kimlik doğrulama ve rol bazlı yetkilendirme (`USER` / `ADMIN`).
  * Sıfır maliyetli, çift katmanlı bot engelleme (**Cloudflare Turnstile** + **Honeypot** tuzak alanı) ve IP bazlı hız sınırlandırma (**Bucket4j**).
* **🛠️ Süper Admin & Destek Modu:** Sistem yöneticileri için hata log izleme, kullanıcı yönetimi ve kullanıcı izniyle güvenli destek görünümü.

---

## 🏗️ Teknoloji Yığını & Mimari

Uygulama, ayrık (decoupled) **Frontend** ve **RESTful Backend** mimarisiyle bulut ortamında sıfır kesinti hedeflenerek konumlandırılmıştır:

| Katman | Teknolojiler |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 3, Spring Security (JWT), Spring Data JPA / Hibernate, Maven |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, Lucide Icons |
| **Veritabanı** | PostgreSQL (Supabase) |
| **Güvenlik** | Cloudflare Turnstile, Honeypot Trap, Bucket4j Rate Limiting |
| **Dağıtım (Deployment)** | Vercel (Frontend), Render (Backend Docker/Web Service) |

---

## 📸 Ekran Görüntüleri

*(Buraya canlı uygulamandan aldığın 3–4 ekran görüntüsünü ekleyebilirsin)*

| Giriş & Kayıt Ekranı | Yönetim Paneli (Dashboard) |
| :---: | :---: |
| ![Giriş Ekranı](screenshots/login.png) | ![Dashboard](screenshots/dashboard.png) |

| Padok & Ahır Krokisi | Hayvan Detay & Sağlık Kartı |
| :---: | :---: |
| ![Padok Krokisi](screenshots/paddock.png) | ![Hayvan Detay](screenshots/animal-detail.png) |

---

## 📬 İletişim & Geri Bildirim

Uygulamayı doğrudan [cebimdekidostum.vercel.app](https://cebimdekidostum.vercel.app/) üzerinden ücretsiz hesap oluşturarak deneyimleyebilirsiniz. Öneri, iş birliği veya teknik sorularınız için LinkedIn üzerinden iletişime geçebilirsiniz.
