# 🏠 Pisukide

Pisu partekatuetan bizi diren unibertsitateko ikasleentzako web aplikazioa: zereginak, gastuak eta pisuaren antolaketa leku bakarrean.

---

## 1. Aurkibidea

1. [Aurkibidea](#1-aurkibidea)
2. [Sarrera](#2-sarrera)
3. [Erabiltzaile profila](#3-erabiltzaile-profila)
4. [Krokisa eta bozetoak (wireframes)](#4-krokisa-eta-bozetoak-wireframes)
5. [Nabigazio mapa](#5-nabigazio-mapa)
6. [Estilo gida](#6-estilo-gida)
   - 6.1 [Koloreak](#61-koloreak)
   - 6.2 [Tipografia](#62-tipografia)
   - 6.3 [Ikonoak](#63-ikonoak)
   - 6.4 [Irudiak](#64-irudiak)
7. [Prototipoa](#7-prototipoa)
8. [Edukien lizentzia](#8-edukien-lizentzia)
9. [Erabilgarritasunaren azterketa](#9-erabilgarritasunaren-azterketa)
10. [Bibliografia](#10-bibliografia)

---

## 2. Sarrera

### Proiektuaren jatorria

Pisu partekatuetan bizi diren ikasleek arazo asko izaten dituzte egunero: nork garbitzen du komuna aste honetan? Nork ordaindu du argiaren faktura? Nork zor dio nori? Gaur egun, informazio hori WhatsApp taldeetan, paperezko oharretan edo Excel orrietan sakabanatuta egoten da.

Gaur egungo aplikazioek ez dituzte behar horiek guztiak leku bakarrean biltzen. Hutsune horretatik jaio da **Pisukide**. Proiektua Miguel Altuna LHIko *Web Aplikazioen Garapena* zikloko 2. erronka da (2026-2027 ikasturtea).

### Helburu nagusia

Pisu partekatu bat kudeatzeko **plataforma bakar eta bateratu bat** sortzea. Plataforma horrekin ikasleek etxeko zereginak, gastuak eta pisuaren koordinazioa modu erraz, garbi eta intuitiboan kontrolatu ahal izango dituzte.

### Funtzionalitatea

- **Kontuak eta pisua:** erregistroa, saio-hasiera, pisu berri bat sortzea edo dagoen pisu batera batzea.
- **Zereginak:** etxeko zereginak sortu, editatu eta ezabatu, txandak automatikoki banatu, zeregina eginda markatu eta historia ikusi.
- **Gastuak:** gastu bat erregistratu eta pisukideen artean banatu, saldoak ikusi (nork nori zenbat) eta zorrak kitatu.
- **Koordinazioa:** erosketa-zerrenda, iragarki-taula, panel nagusia eta jakinarazpenak.
- **Pisukide bila:** Odoo webgunean pisukide berriak bilatzeko atala.
- **Zeharkakoa:** lege-informazioa, cookieen baimena, irisgarritasuna eta SEOa.

**Teknologiak:**

| Geruza | Teknologia | Zertarako |
|---|---|---|
| Frontend | React + Inertia.js | Interfaze arin, dinamiko eta interaktiboa |
| Backend | Laravel | Logika, APIak eta autentifikazioa |
| Datuen bihotza | Odoo | Zereginak eta finantza-kudeaketa |
| Ingurunea | Docker | Garapen-ingurune bateratu eta errepikagarria |
| Hedapena | AWS | Segurtasuna eta eskalagarritasuna |

---

## 3. Erabiltzaile profila

### Motak

Gure erabiltzaileak **gazteak eta unibertsitateko ikasleak** dira (18-30 urte, gutxi gorabehera), pisu partekatu batean bizi direnak. Teknologiarekin ohituta daude eta batez ere mugikorra erabiltzen dute. Denbora gutxi dute eta gauzak azkar egin nahi dituzte.

### Irizpideak

- **Interfaze erabilgarria:** ekintza nagusiak (gastu bat gehitu, zeregina eginda markatu) klik gutxirekin egin behar dira.
- **Argitasuna:** begirada batean jakin behar da zer dagoen ordaintzeko eta zer egiteko.
- **Gardentasuna:** pisukide guztiek informazio bera ikusten dute, eta horrek eztabaidak saihesten ditu.
- **Irisgarritasuna:** WCAG gidalerroak jarraitzen ditugu, edozein erabiltzailek erabili ahal izateko.
- **Hurbiltasuna:** itxura modernoa eta atsegina, gazteentzat erakargarria.

### Rolak

| Rola | Deskribapena |
|---|---|
| **Erabiltzaile nagusia** | Pisua sortzen duen pertsona. Pisuaren datuak kudeatzen ditu, pisukideak gonbidatzen ditu eta zereginen eta gastuen konfigurazio orokorra kontrolatzen du. |
| **Parte hartzaileak** | Pisura batzen diren pisukideak. Zereginak ikusi eta egin ditzakete, gastuak gehitu eta beren saldoa kontsultatu. |

Rol hauek Odoon ere islatzen dira, segurtasun-talde eta sarbide-arau bidez (PK-08).

---

## 4. Krokisa eta bozetoak (wireframes)

Diseinua **mobile-first** ikuspegiarekin egin dugu. Gure erabiltzaileek batez ere mugikorra erabiltzen dute, beraz lehenengo pantaila txikietarako diseinatu dugu eta gero pantaila handietara egokitu.

### Mobile-first


### Mahai-gainek


## 5. Nabigazio mapa



## 6. Estilo gida

### 6.1 Koloreak

#### 6.1.1 Kolore nagusia

| Erabilera | Kolorea | Hex |
|---|---|---|
| Nagusia (berde iluna / turkesa) | ![#0D9488](https://placehold.co/15x15/0D9488/0D9488.png) | `#0D9488` |

Turkesak freskotasuna, konfiantza eta lasaitasuna transmititzen ditu. Unibertsitateetako kolore tradizionaletatik (urdin iluna, granatea) urruntzen da, eta itxura modernoagoa eta hurbilagoa ematen du.

#### 6.1.2 Kolore funtzionalak

| Egoera | Testua | Fondoa |
|---|---|---|
| Ordainduta / Eginda | `#16A34A` | `#DCFCE7` |
| Zain / Abisuak | `#F59E0B` | `#FEF3C7` |
| Zorrak / Atzerapenak | `#E11D48` | `#FFE4E6` |

#### 6.1.3 Oinarri neutroak

| Erabilera | Deskribapena | Hex |
|---|---|---|
| Atzeko planoa | Gris-ur leuna | `#F4F7F7` |
| Txartelak | Zuria | `#FFFFFF` |
| Txartelen ertzak | Gris argia | `#DCE4E4` |
| Testu nagusia (orokorra) | Gris ikatza | `#132222` |
| Testua turkesaren gainean | Beltza | `#000000` |
| Bigarren mailako testuak | Gris harria | `#5B6E6E` |

#### 6.1.4 Botoiak

| Egoera | Hex |
|---|---|
| Nagusia | `#0D9488` |
| Hover | `#0F766E` |
| Menu-aukerak (hautatuta) | `#CCFBF1` |

### 6.2 Tipografia

**Plus Jakarta Sans** (Google Fonts)

Letra-tipo modernoa da, eta arrakasta handia du gazteen artean. Letrak borobilduak eta irekiak dira, eta oso ondo konbinatzen da turkesarekin.

| Elementua | Lodiera |
|---|---|
| Izenburuak | Bold (700) / Semibold (600) |
| Testu arrunta | Regular (400) / Medium (500) |

### 6.3 Ikonoak

**Lucide Icons**

- **Harmonia bisuala:** ikono guztiek estilo bera dute, ertz borobilduekin.
- Etxeko kudeaketarako eta diru-kontuetarako ikono intuitibo asko ditu.
- `stroke-width: 2px`: lerro-lodiera bera ikono guztietan.
- Arina eta integratzeko erraza (React-erako `lucide-react` paketea).

### 6.4 Irudiak

Irudien helburua giro **hurbila, garbia eta antolatua** transmititzea da.

- **Hasiera-orria:** ilustrazio minimalista bat edo argazki zabal bat, pisu batean giro ona erakusteko.
- **Avatarrak:** borobilak eta txikiak. Argazkirik ez badago, pisukidearen inizialak kolore leun baten gainean.
- **Egoera hutsak:** ilustrazio sinpleak fakturarik, erosketarik edo zereginik ez dagoenean, pantaila hutsik ez uzteko.

---

## 7. Prototipoa

Figman egindako prototipo interaktiboa hemen ikus daiteke:

🔗 **[Pisukide prototipoa (Figma)](JARRI_HEMEN_FIGMAREN_ESTEKA)**

---

## 8. Edukien lizentzia

| Edukia | Lizentzia |
|---|---|
| Dokumentazioa eta diseinu-materiala | [Creative Commons CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.eu) |
| Tipografia (Plus Jakarta Sans, Google Fonts) | [SIL Open Font License (OFL)](https://openfontlicense.org/) |
| Lucide Icons liburutegia | [ISC lizentzia](https://lucide.dev/license) |
| Profil-irudiak | Lizentziarik gabeko hizki-zirkulua (inizialak), edo erabiltzaileak berak igotako argazkiak |
| Kodea eta teknologia (React, Laravel, Odoo, Docker) | Iturri irekiko lizentziak (MIT, LGPL, Apache 2.0) |

---

## 9. Erabilgarritasunaren azterketa

Erabilgarritasuna eta irisgarritasuna proiektuaren hasieratik kontuan hartu ditugu. Hauek dira jarraitzen ditugun irizpideak:

### Irisgarritasuna (WCAG 2.1 AA eta RD 1112/2018)

- **Teklatua:** elementu interaktibo guztiak teklatuarekin erabil daitezke.
- **Fokua:** fokua beti ikusten da.
- **Label eta alt:** formulario guztiek `label` dute, eta irudi guztiek `alt` testua.
- **Kontrastea:** testuaren eta fondoaren arteko kontrastea gutxienez 4,5:1 da (testu handietan 3:1).
- **Izenburuen hierarkia:** `h1` → `h2` → `h3` ordena zuzena orri guztietan.
- **Kolorea ez da informazio-iturri bakarra:** egoera funtzionalek (ordainduta, zain, zorra) ikono eta testu bat ere badute.

### Kontrastearen egiaztapena

| Konbinazioa | Kontrastea | Emaitza |
|---|---|---|
| `#132222` testua `#F4F7F7` fondoan | 15,2:1 | Zuzena |
| `#5B6E6E` testua `#FFFFFF` fondoan | 5,4:1 | Zuzena |
| `#000000` testua `#0D9488` botoian | 5,6:1 | Zuzena |
| `#FFFFFF` testua `#0D9488` botoian | 3,7:1 | Testu handietan bakarrik |
| `#16A34A` testua `#DCFCE7` fondoan | 3,0:1 | Testu handietan bakarrik |
| `#E11D48` testua `#FFE4E6` fondoan | 3,9:1 | Testu handietan bakarrik |
| `#F59E0B` testua `#FEF3C7` fondoan | 1,9:1 | Zuzendu behar da |

### Neurketak

- **Lighthouse:** irisgarritasuna ≥ 90 orri guztietan, eta SEO ≥ 90 orri publikoetan.
- **Core Web Vitals:** errendimendua neurtu eta hobetu (PK-14).
- **Auditoria gurutzatua:** beste talde batek gure webgunea aztertuko du, eta guk haiena (PK-15).

### Emaitzak

| Orria | Irisgarritasuna | SEO | Errendimendua |
|---|---|---|---|
| Hasiera | – | – | – |
| Panel nagusia | – | – | – |
| Zereginak | – | – | – |
| Gastuak | – | – | – |

---

## 10. Bibliografia

- Miguel Altuna LHII. *02_Erronkaren deskribapena_2WAG3D_26-27: Pisukide* (CC-BY).
- React. *Dokumentazio ofiziala*. https://react.dev
- Laravel. *Dokumentazio ofiziala*. https://laravel.com/docs
- Inertia.js. *Dokumentazio ofiziala*. https://inertiajs.com
- Odoo. *Dokumentazio ofiziala*. https://www.odoo.com/documentation
- Docker. *Dokumentazio ofiziala*. https://docs.docker.com
- W3C. *Web Content Accessibility Guidelines (WCAG)*. https://www.w3.org/WAI/standards-guidelines/wcag/
- BOE. *1112/2018 Errege Dekretua, sektore publikoko webguneen irisgarritasunari buruzkoa*. https://www.boe.es/buscar/act.php?id=BOE-A-2018-12699
- WebAIM. *Contrast Checker*. https://webaim.org/resources/contrastchecker/
- Lucide. *Lucide Icons*. https://lucide.dev
- Google Fonts. *Plus Jakarta Sans*. https://fonts.google.com/specimen/Plus+Jakarta+Sans
- Creative Commons. *CC BY 4.0*. https://creativecommons.org/licenses/by/4.0/
- Figma. https://www.figma.com
