<a name="top"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:000000,100:003B00&height=140&section=header&text=FCX%20STUDY%20TR&fontColor=00FF41&fontSize=56&fontAlignY=50&desc=Fortinet%20NSE%208%20%2F%20FCX%20%E2%80%94%20T%C3%BCrk%C3%A7e%20%C3%A7al%C4%B1%C5%9Fma%20rehberi&descSize=16&descAlignY=80" alt="FCX STUDY TR" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00FF41&center=true&vCenter=true&width=650&lines=%3E+diagnose+debug+flow+trace+start+50;%3E+SD-WAN+%7C+ADVPN+%7C+BGP+%7C+OSPF;%3E+HA+%7C+FortiManager+%7C+ZTNA;%3E+NSE+7+%E2%86%92+NSE+8" alt="Typing SVG" />

<a href="https://zazzop.github.io/fcx-study-tr/guide.html"><img src="https://img.shields.io/badge/%3E_NSE_8_rehberi-a%C3%A7-000000?style=for-the-badge&logo=gnubash&logoColor=00FF41&labelColor=000000&color=003B00" alt="NSE 8 Rehberi"/></a>
<a href="https://zazzop.github.io/fcx-study-tr/"><img src="https://img.shields.io/badge/%3E_portal-a%C3%A7-000000?style=for-the-badge&logo=fortinet&logoColor=00FF41&labelColor=000000&color=003B00" alt="Portal"/></a>
<a href="#icerik"><img src="https://img.shields.io/badge/%3E_i%C3%A7erik-000000?style=for-the-badge&logo=readthedocs&logoColor=00FF41" alt="İçerik"/></a>

<img src="https://img.shields.io/github/stars/Zazzop/fcx-study-tr?style=flat-square&label=stars&logo=github&logoColor=00FF41&labelColor=000000&color=003B00" alt="Stars"/>
<img src="https://img.shields.io/github/last-commit/Zazzop/fcx-study-tr?style=flat-square&label=son%20g%C3%BCncelleme&logo=git&logoColor=00FF41&labelColor=000000&color=003B00" alt="Last commit"/>
<img src="https://img.shields.io/badge/FortiOS-7.4%20%2F%207.6-000000?style=flat-square&logo=fortinet&logoColor=00FF41&labelColor=000000&color=003B00" alt="FortiOS"/>

</div>

```console
root@fcx:~$ cat README
NSE 7 seviyesinden NSE 8 (eski adıyla FCX) pratik sınavına hazırlık için
Türkçe, lab odaklı çalışma materyali. Konfigürasyon örnekleri, debug komutları,
sınav tuzakları ve işaretlenebilir lab kontrol listeleri.
```

---

<a name="icerik"></a>

## `> ls ./site`

| Sayfa | İçerik | |
|---|---|---|
| 🟩 **[guide.html](https://zazzop.github.io/fcx-study-tr/guide.html)** | Detaylı NSE 8 / FCX çalışma rehberi — 2026 sınav formatı, 12 haftalık plan, 12 teknik modül, CLI hile kağıdı, troubleshooting senaryoları | ![new](https://img.shields.io/badge/-yeni-000000?style=flat-square&labelColor=000000&color=003B00) |
| 🟥 **[index.html](https://zazzop.github.io/fcx-study-tr/)** | Çalışma portalı — referanslı lab müfredatı, NSE 7 → FCX boşluk analizi, debug hile kağıdı, giriş yapıp ilerleme kaydı | |

---

## `> cat ./guide --modules`

<details open>
<summary><b><code>[+] başlangıç</code></b></summary>

- **Sınav formatı (2026)** — eski NSE8_812 / NSE8_870'in sona ermesi, yeni Core + uzmanlık modülleri, ön koşullar
- **12 haftalık plan** — haftalık hedefler
- **Lab ortamı** — EVE-NG topolojisi, `netem` ile WAN bozma

</details>

<details open>
<summary><b><code>[+] teknik modüller</code></b></summary>

| # | Modül | Odak |
|---|---|---|
| 03 | Life of a packet & debug flow | `diagnose debug flow`, sniffer, session tablosu |
| 04 | Routing temelleri | distance/priority, PBR, ECMP, BFD, RPF |
| 05 | OSPF | LSA, NSSA, MTU/ExStart, redistribution |
| 06 | BGP | route reflector, neighbor-range, route-map, ADD-PATH |
| 07 | IPsec VPN | IKEv2, dialup, NAT-T, faz 1/2 debug, MSS |
| 08 | ADVPN | hub & spoke, shortcut, ADVPN 2.0 |
| 09 | SD-WAN | zone, SLA, kural modları, BGP entegrasyonu |
| 10 | HA, VDOM, transparent | FGCP, FGSP, checksum, inter-VDOM |
| 11 | FortiManager & FortiAnalyzer | ADOM, şablonlar, metadata, install |
| 12 | Kimlik & ZTNA | LDAP/RADIUS/SAML/FSSO, EMS, access proxy |
| 13 | Güvenlik & performans | SSL inspection, NP/CP offload, conserve mode |
| 14 | Security Fabric & otomasyon | automation stitch, REST API |

</details>

<details>
<summary><b><code>[+] referans & pratik</code></b></summary>

- **CLI hile kağıdı** — tek tabloda en çok kullanılan komutlar
- **Troubleshooting senaryoları** — tıkla-gör cevaplı soru/cevaplar
- **Sınav günü stratejisi** — zaman yönetimi, doğrulama alışkanlığı
- **Kaynaklar** — resmi Fortinet dokümanları ve topluluk

</details>

---

## `> ./features`

- ⌨️ `/` tuşuyla **arama**, eşleşmeleri vurgular
- ✅ **İşaretlenebilir lab görevleri** — ilerleme çubuğu, tarayıcıda (`localStorage`) saklanır
- 📋 Her kod bloğunda **kopyala** butonu
- 📂 Açılır/kapanır modüller, mobil uyumlu menü, yazdırma desteği
- 🖤 Tamamen **siyah terminal teması**, harici framework yok (tek HTML dosyası)

---

## `> ./run --local`

```bash
git clone https://github.com/Zazzop/fcx-study-tr.git
cd fcx-study-tr
python -m http.server 8080
# tarayıcıda: http://localhost:8080/guide.html
```

---

> [!WARNING]
> Fortinet sertifika programı 2026'da değişti (NSE 1–8 yapısına dönüş, yazılı sınavın kalkması, yeni pratik modüller). Kayıt olmadan önce güncel bilgiyi **[fortinet.com/nse-training-update](https://www.fortinet.com/nse-training-update)** sayfasından doğrula. Bu repo topluluk çalışma notudur, Fortinet ile resmi bir bağlantısı yoktur.

<div align="center">

<a href="#top"><img src="https://img.shields.io/badge/%E2%86%91_cd_~-000000?style=for-the-badge&logo=gnubash&logoColor=00FF41" alt="Back to top"/></a>
<a href="https://github.com/Zazzop"><img src="https://img.shields.io/badge/%3E_zazzop-000000?style=for-the-badge&logo=github&logoColor=00FF41" alt="Profil"/></a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:003B00,100:000000&height=40&section=footer&text=%5B%20session%20terminated%20%5D&fontColor=00FF41&fontSize=16" alt="footer" width="100%"/>

</div>
