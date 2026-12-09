# Projekat 3: Predikcija podloge puta (asfalt ili makadam) za Sandžak

Sistemi za obradu i analizu velikih podataka, 2025/26. Predlog dizajna, 9. decembar 2026.

Student: Džemil Dupljak

## 1. Cilj

Pomoću Apache Spark MLlib trenirati, validirati i testirati Random Forest (RF) i Gradient-Boosted Trees (GBT) modele koji predviđaju da li je put asfaltiran ili nije, na osnovu OpenStreetMap podataka Srbije i Crne Gore. Modeli se zatim primenjuju na region Sandžaka, koji se ne koristi u treniranju.

| Zadatak | Vrsta | Ciljna promenljiva |
|---|---|---|
| Podloga puta | binarna klasifikacija | `paved` (asfalt, beton, kocka) ili `unpaved` (makadam, šljunak, zemlja) |

Praktična korist: mnogi seoski i planinski putevi nemaju upisanu podlogu. Procena pomaže da se vidi koliki deo mreže u brdovitim krajevima nije asfaltiran, što je važno za pristup selima zimi i za hitne službe.

## 2. Podaci

Koriste se isti Geofabrik ekstrakti za Srbiju i Crnu Goru kao u Projektu 1. Za mašinsko učenje potrebni su atributi puteva, pa ovaj projekat iz istih ekstrakata izdvaja sopstvenu tabelu.

| Podatak | Vrednost |
|---|---|
| Linije sa oznakom `surface`, Srbija | 299.522 |
| Linije sa oznakom `surface`, Crna Gora | 29.242 |
| Asfaltirane podloge, Srbija (`asphalt`, `paving_stones`, `concrete`, `paved`, ...) | oko 204.000 |
| Neasfaltirane podloge, Srbija (`unpaved`, `gravel`, `ground`, `dirt`, ...) | oko 94.000 |

Stanje na dan 30. novembar 2026. (taginfo.geofabrik.de), računato iz 20 najčešćih vrednosti. Odnos klasa je oko 2:1, što je dovoljno uravnoteženo. Retke i nejasne vrednosti (npr. `wood`, `metal`) se izbacuju.

### 2.1 Atributi (features)

| Grupa | Atributi |
|---|---|
| Tip puta | `highway` vrednost (npr. `primary`, `residential`, `track`) |
| Geometrija | dužina, broj tačaka, krivudavost (dužina / vazdušna udaljenost krajeva) |
| Položaj | geografska širina i dužina centra |
| Oznake | broj traka, jednosmernost, osvetljenje, most, tunel, ograničenje brzine ako postoji |
| Okruženje | broj raskrsnica, gustina zgrada i objekata u ćeliji od oko 500 m, udaljenost do najbližeg naselja |

Vrednosti koje nedostaju dobijaju posebnu kategoriju, odnosno medijanu uz indikator da vrednost nedostaje.

### 2.2 Curenje podataka

Oznake koje direktno opisuju podlogu ne smeju biti atributi: `tracktype`, `smoothness` i sve oznake koje počinju sa `surface`. Medijana i svi koraci pripreme računaju se samo na trening skupu.

## 3. Podela podataka

| Skup | Sadržaj | Namena |
|---|---|---|
| Trening | oko 70% puteva Srbije i Crne Gore bez Sandžaka | treniranje |
| Validacija | oko 15% | izbor hiperparametara |
| Test | oko 15% | konačna ocena |
| Sandžak | svi putevi opština Sandžaka | primena modela na neviđene podatke |

Podela se radi po prostornim ćelijama, a ne po pojedinačnim putevima. Susedne deonice istog puta su skoro jednake, pa bi nasumična podela dala nerealno dobre rezultate.

Putevi u Sandžaku koji imaju upisanu podlogu služe za proveru kako model radi u novom regionu. Putevi bez upisane podloge dobijaju predikciju.

## 4. Arhitektura

```
 serbia.osm.pbf + montenegro.osm.pbf --> [priprema atributa] --> HDFS (Parquet)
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

Dva modela, RF i GBT. Hiperparametri koji se menjaju: broj stabala, odnosno iteracija, dubina stabla i najmanji broj primera u listu. Neuravnoteženost klasa rešava se težinama.

| Metrike | Referentne vrednosti za poređenje |
|---|---|
| tačnost, F1, AUC, matrica konfuzije | uvek češća klasa; najčešća podloga za dati tip puta |

Druga referentna vrednost je jaka: `track` je obično makadam, a `primary` asfalt. Model ima smisla samo ako je bolji od nje, pa se greška prikazuje i posebno po tipu puta. Najzanimljiviji su putevi tipa `unclassified`, `residential` i `service`, gde tip puta ne govori mnogo o podlozi. Prikazuje se i značaj atributa.

## 6. Predikcija i vizuelizacija

Parametri aplikacije za predikciju:

- model: `rf` ili `gbt`
- prostorni: opština, region, pravougaona oblast ili tačka i poluprečnik
- vremenski: period poslednje izmene puta u OSM-u
- prag verovatnoće za klasu `unpaved`

```bash
spark-submit predict.py --model gbt --region sandzak \
  --output hdfs:///results/sandzak_gbt
```

Vremenski parametar govori kada je put poslednji put izmenjen na mapi, a ne kada je izgrađen ili asfaltiran.

Rezultati se vizuelizuju kao: matrica konfuzije i ROC kriva za RF i GBT, tačnost po tipu puta, procenat neasfaltiranih puteva (u kilometrima) po opštini Sandžaka, i mapa Sandžaka sa predviđenom podlogom za puteve koji je nemaju upisanu.

## 7. Testiranje i performanse

- Jedinični testovi za računanje atributa, mapiranje podloge u klase i podelu podataka.
- Provera da se sačuvan i ponovo učitan model ponaša isto.
- Merenje vremena treniranja i predikcije za 1, 2 i 4 Spark worker-a, za RF i GBT.
- Poređenje sopstvenog računara i servera u IoTMC laboratoriji, ako bude dostupan.

## 8. Plan rada

1. Izdvajanje puteva i provera raspodele oznaka podloge
2. Atributi i podela po ćelijama
3. Referentne vrednosti
4. RF i GBT, izbor hiperparametara, čuvanje na HDFS
5. Aplikacija za predikciju
6. Vizuelizacija
7. Merenja, prezentacija i objavljivanje

## 9. Rizici

| Rizik | Mera |
|---|---|
| Podloga je češće upisana za asfaltirane puteve | prikazati rezultate po tipu puta i oprezno tumačiti procente |
| Model se oslanja samo na tip puta | uporediti sa referentnom vrednošću i probati model bez tipa puta |
| Mali broj puteva u Sandžaku ima upisanu podlogu | konačna ocena na test skupu; Sandžak služi za primenu |
| Model ne nadmašuje referentnu vrednost | prikazati to otvoreno i analizirati razlog |

## 10. Veza sa projektima 1 i 2

Projekat 1 koristi iste ekstrakte i daje udaljenost do najbližeg naselja, koja se koristi kao atribut. Zajedno, projekti 1 i 3 opisuju koliko su sela u Sandžaku udaljena od usluga i kakvim putevima se do njih stiže.
