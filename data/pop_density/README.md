# Hustota obyvatel (vstup predikce kol)

`JRC-ESTAT_Census_Population_2021_100m.tif` — backend ho čte z `/dataset/pop_density`; když chybí, stáhne
originál z JRC při startu. Není v gitu, na server ho nahrává `./dexter.sh remote-sync-data Routio`.

**Od 1. 1. 2027 je to náhrada, ne originál:** JRC mělo odstávku (hlášena do 4. 1. 2027), rastr je složený
z původních čtverců 100 × 100 m v datech PubEval (`minimum_volume_population_data_jmk.csv`). Obsahuje jen
Jihomoravský kraj, čtverce za jeho hranicí mají 0.

Výměna za originál: ověřit, že `POPULATION_URL` (`backend/src/config/datasets.py`) vrací ZIP, na serveru soubor
přejmenovat (nemazat), `docker restart routio-backend`, porovnat hodnoty stanic a smazat tento odstavec.

Zdroj: JRC-ESTAT Census Population Grid 2021, CC BY 4.0, doi:10.2905/JRC.VP18KXG
