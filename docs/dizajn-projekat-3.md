# Projekat 3: Predikcija ograničenja brzine i tipa puta za Novi Pazar

Sistemi za obradu i analizu velikih podataka, 2025/26. Predlog dizajna, 9. decembar 2026.

Student: Džemil Dupljak

## 1. Cilj

Pomoću Apache Spark MLlib trenirati, validirati i testirati Random Forest (RF) i Gradient-Boosted Trees (GBT) modele nad podacima o putevima Srbije, a zatim ih primeniti na Novi Pazar, koji se ne koristi u treniranju.

| Zadatak | Vrsta | Ciljna promenljiva |
|---|---|---|
| Ograničenje brzine | regresija | `maxspeed` (km/h) |
| Tip puta | binarna klasifikacija | glavni ili lokalni put |

Praktična korist: većina puteva u OpenStreetMap-u nema upisano ograničenje brzine, pa model može da ga proceni.

Klasifikacija je binarna zato što GBT klasifikator u MLlib-u podržava samo dve klase.

## 2. Podaci

Koristi se isti Geofabrik ekstrakt za Srbiju kao u Projektu 1. Za mašinsko učenje potrebni su dodatni atributi puteva, pa ovaj projekat iz istog ekstrakta izdvaja sopstvenu tabelu.

| Podatak | Vrednost |
|---|---|
| Linije sa oznakom `highway` | 625.304 |
| Linije sa oznakom `maxspeed` | 93.097 |

Stanje na dan 30. novembar 2026. (taginfo.geofabrik.de). Koriste se samo putevi za motorna vozila, pa će broj redova biti manji; staze i pešački putevi se izbacuju.

### 2.1 Atributi (features)

| Grupa | Atributi |
|---|---|
| Geometrija | dužina, broj tačaka, krivudavost (dužina / vazdušna udaljenost krajeva) |
| Položaj | geografska širina i dužina centra |
| Oznake | broj traka, jednosmernost, podloga, osvetljenje, most, tunel |
| Okruženje | broj raskrsnica na putu, gustina zgrada i objekata u ćeliji od oko 500 m |
| Tip puta | `highway` vrednost, **samo za model brzine** |

Vrednosti koje nedostaju dobijaju posebnu kategoriju, odnosno medijanu uz indikator da vrednost nedostaje.

### 2.2 Ciljne promenljive

- **Brzina:** numerička vrednost oznake `maxspeed`. Zakonske oznake zona (npr. `RS:urban`) pretvaraju se po istom pravilu kao u Projektu 1.
- **Glavni put:** `motorway`, `trunk`, `primary`, `secondary`, `tertiary` i njihovi priključci.
- **Lokalni put:** `residential`, `unclassified`, `living_street`, `service`.

### 2.3 Curenje podataka

Model za tip puta ne sme da vidi `highway`, `ref`, naziv puta ni `maxspeed`. Medijana i svi koraci pripreme računaju se samo na trening skupu.

## 3. Podela podataka

| Skup | Sadržaj | Namena |
|---|---|---|
| Trening | oko 70% Srbije bez Novog Pazara | treniranje |
| Validacija | oko 15% | izbor hiperparametara |
| Test | oko 15% | konačna ocena |
| Novi Pazar | svi putevi opštine | primena modela na neviđene podatke |

Podela se radi po prostornim ćelijama, a ne po pojedinačnim putevima. Susedne deonice iste ulice su skoro jednake, pa bi nasumična podela dala nerealno dobre rezultate.

## 4. Arhitektura

```
 serbia.osm.pbf --> [priprema atributa] --> HDFS (Parquet)
                                               |
                                  [train aplikacija: Spark MLlib]
                                               |
                                     HDFS: /models/...
                                               |
                                  [predict aplikacija] --> CSV / JSON
                                                              |
                                                 grafikoni i Folium mapa
```

| Komponenta | Zadatak |
|---|---|
| `prepare/` | izdvaja puteve i računa atribute |
| `train_app/` | treniranje, validacija, test i čuvanje modela |
| `predict_app/` | učitava modele i radi predikciju po zadatim parametrima |
| `visualize/` | grafikoni (Matplotlib) i mapa (Folium) |
| `docker/` | Spark i HDFS klaster |
| `benchmark/` | merenja performansi |

Modeli se čuvaju na HDFS kao MLlib `PipelineModel` (metapodaci u JSON, podaci u Parquet formatu), zajedno sa svim koracima pripreme.

## 5. Treniranje i ocena

Četiri modela: RF i GBT za brzinu, RF i GBT za tip puta. Hiperparametri koji se menjaju: broj stabala, odnosno iteracija, i dubina stabla. Neuravnoteženost klasa rešava se težinama.

| Zadatak | Metrike | Referentna vrednost za poređenje |
|---|---|---|
| Brzina | RMSE, MAE, R² | medijana brzine za dati tip puta |
| Tip puta | tačnost, F1, AUC, matrica konfuzije | uvek češća klasa |

Model ima smisla samo ako je bolji od referentne vrednosti. Prikazuje se i značaj atributa.

## 6. Predikcija i vizuelizacija

Parametri aplikacije za predikciju:

- model: `rf` ili `gbt`, zadatak: `speed` ili `class`
- prostorni: opština, pravougaona oblast ili tačka i poluprečnik
- vremenski: period poslednje izmene puta u OSM-u

```bash
spark-submit predict.py --task speed --model gbt \
  --municipality "Novi Pazar" --output hdfs:///results/np_speed_gbt
```

Vremenski parametar govori kada je put poslednji put izmenjen na mapi, a ne kada je izgrađen.

Rezultati se vizuelizuju kao: stvarna naspram predviđene brzine, raspodela grešaka, poređenje RF i GBT, i mapa Novog Pazara sa predviđenim ograničenjima za ulice koje ih nemaju.

## 7. Testiranje i performanse

- Jedinični testovi za računanje atributa i podelu podataka.
- Provera da se sačuvan i ponovo učitan model ponaša isto.
- Merenje vremena treniranja i predikcije za 1, 2 i 4 Spark worker-a, za RF i GBT.
- Poređenje sopstvenog računara i servera u IoTMC laboratoriji, ako bude dostupan.

## 8. Plan rada

1. Izdvajanje puteva i provera koliko ih ima oznake
2. Atributi i podela po ćelijama
3. Referentne vrednosti
4. RF i GBT, izbor hiperparametara, čuvanje na HDFS
5. Aplikacija za predikciju
6. Vizuelizacija
7. Merenja, prezentacija i objavljivanje

## 9. Rizici

| Rizik | Mera |
|---|---|
| Oznake brzine su neravnomerno raspoređene (više na glavnim putevima) | prikazati grešku posebno po tipu puta |
| Mali broj puteva u Novom Pazaru ima `maxspeed` | konačna ocena na test skupu; Novi Pazar služi za primenu |
| Atributi iz oznaka su često prazni | indikatori nedostajućih vrednosti i provera značaja atributa |
| Model ne nadmašuje referentnu vrednost | prikazati to otvoreno i analizirati razlog |

## 10. Veza sa projektima 1 i 2

Projekat 1 analizira isti skup podataka. Predviđena ograničenja brzine mogu se ubaciti u SUMO mrežu iz Projekta 2 za puteve koji ih nemaju.
