# Globális Olajfogyasztás 2026 – Trendek és EV-hatás

Ez a projekt a világ és a fő olajtermelő országok olajfogyasztását modellezi 2026-ra, figyelembe véve a különböző szektorokat és az elektromos járművek (EV) terjedését. A cél, hogy prediktív elemzésekhez, vizualizációhoz vagy „meddig elég az olaj” jellegű számításokhoz használható adatbázist biztosítson.

---

## 🔹 Projekt struktúra

olaj_fogyasztas/
│
├── data/
│ └── olajfogyasztas_trend_2026.csv # Numerikus adat, millió liter/nap
│
├── scripts/
│ └── olaj_fogyasztas_csv.py # Python script a CSV létrehozásához
│
├── notebooks/ # Jupyter notebookok (ha lesznek)
│
└── README.md # Projekt leírása
---

## 🔹 Adatforrás és számítási logika

- **Készletek**: milliárd literre átszámolva, top olajtermelő országok alapján  
- **Szektorok**: 
  - Autók / személygépjárművek  
  - Teherautók / fuvarozás  
  - Légiközlekedés  
  - Hajózás / tengerjáró hajók  
  - Ipar (vegyipar, műanyaggyártás)  
  - Energia (főként erőművek)  
  - Egyéb (katonai, mezőgazdasági járművek, generátorok)  
- **Trendek**: 
  - Autók: EV penetráció + hatékonyabb motorok csökkentik a fogyasztást  
  - Teherautók: enyhe növekedés  
  - Légiközlekedés: gyors növekedés (~3–5%/év)  
  - Hajózás: stabil / enyhe növekedés (~1%/év)  
  - Ipar: stabil vagy enyhe csökkenés  
  - Energia: fejlett országokban csökken, fejlődőkben nő  
- **R/P (Reserve / Production)**: a készlet és a napi fogyasztás alapján számított, években kifejezett érték, ami megmutatja, mennyi ideig lenne elég az olaj, ha az adott napi fogyasztás fennmaradna.

---

## 🔹 CSV fájl

- **Fájl neve**: `olajfogyasztas_trend_2026.csv`  
- **Tartalmazza**: minden ország + szektor napi fogyasztását millió literben, összesített napi fogyasztást, és R/P értéket.  
- **Példa sor**:

| Ország       | Készlet_mrd_l | Autó_ml_per_day | Teherautó_ml_per_day | Légiközl_ml_per_day | Hajózás_ml_per_day | Ipar_ml_per_day | Energia_ml_per_day | Egyéb_ml_per_day | Összes_fogyasztás_ml_per_day | Évekre_elegendő |
|--------------|---------------|----------------|---------------------|-------------------|------------------|----------------|-----------------|----------------|-----------------------------|----------------|
| Venezuela    | 48177         | 220            | 162                 | 34                | 17               | 78             | 46               | 16             | 573                         | 230            |

---

## 🔹 Használat

1. Klónozd a repót:  
```bash
git clone <repo_url>

2. Python futtatás (CSV generálásához):

python scripts/olaj_fogyasztas_csv.py


3. Nyisd meg a data/olajfogyasztas_trend_2026.csv fájlt Excelben vagy Pandas-ban elemzéshez, vizualizációhoz.

🔹 Jövőbeli bővítések

- Regionális bontás (országok/országcsoportok)
- Szenárió-analízis: EV penetráció gyorsulása, légiközlekedés bővülése
- Grafikonos vizualizáció (trendek és készlet alakulása)
- Prediktív modellek: R/P változása a trendekkel 2030-ig

🔹 Licenc
MIT License

