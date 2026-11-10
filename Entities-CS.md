## Přehled entit

Každý nakonfigurovaný EAN a HDO signál vytváří vlastní sadu entit. V ID níže
nahraďte `{suffix}` příponou zadanou při konfiguraci.

## lowtariffactive

**Entita:** `binary_sensor.cez_hdo_lowtariffactive_{suffix}`  
**Význam:** `on` znamená, že právě běží nízký tarif; `off` znamená, že neběží.
Použijte ji například jako podmínku automatizace.

## hightariffactive

**Entita:** `binary_sensor.cez_hdo_hightariffactive_{suffix}`  
**Význam:** `on` znamená, že právě běží vysoký tarif; `off` znamená, že neběží.

## datavalid

**Entita:** `binary_sensor.cez_hdo_data_valid_{suffix}`  
**Význam:** `on` označuje dosud platná HDO data, `off` data po uplynutí jejich
šestidenní platnosti.

## lowtariffstart

**Entita:** `sensor.cez_hdo_lowtariffstart_{suffix}`  
**Hodnota:** Čas začátku nízkého tarifu ve formátu `HH:MM`.

## lowtariffend

**Entita:** `sensor.cez_hdo_lowtariffend_{suffix}`  
**Hodnota:** Čas konce nízkého tarifu ve formátu `HH:MM`.

## lowtariffduration

**Entita:** `sensor.cez_hdo_lowtariffduration_{suffix}`  
**Hodnota:** Zbývající čas nízkého tarifu. Když nízký tarif neběží, senzor
vrací `00:00`.

## hightariffstart

**Entita:** `sensor.cez_hdo_hightariffstart_{suffix}`  
**Hodnota:** Čas začátku vysokého tarifu ve formátu `HH:MM`.

## hightariffend

**Entita:** `sensor.cez_hdo_hightariffend_{suffix}`  
**Hodnota:** Čas konce vysokého tarifu ve formátu `HH:MM`.

## hightariffduration

**Entita:** `sensor.cez_hdo_hightariffduration_{suffix}`  
**Hodnota:** Zbývající čas vysokého tarifu. Když vysoký tarif neběží, senzor
vrací `00:00`.

## currentprice

**Entita:** `sensor.cez_hdo_currentprice_{suffix}`  
**Hodnota:** Aktuální cena v Kč/kWh podle právě aktivního tarifu. Cena může být
pevně nastavená nebo načítaná z vybrané entity. Atributy obsahují ceny NT a VT
a aktivní tarif.

## schedule

**Entita:** `sensor.cez_hdo_schedule_{suffix}`  
**Hodnota:** Dnešní datum. Atribut `schedule` obsahuje intervaly NT a VT pro
sedmidenní rozvrh; další atributy zahrnují signál, čas aktualizace a ceny.
Entitu používá Lovelace karta pro vykreslení rozvrhu.

## rawdata

**Entita:** `sensor.cez_hdo_raw_data_{suffix}`  
**Hodnota:** Čas poslední aktualizace. Atribut `raw_json` obsahuje čas a surová
data získaná z ČEZ; entita je určená hlavně pro diagnostiku.

## datavaliduntil

**Entita:** `sensor.cez_hdo_data_valid_until_{suffix}`  
**Hodnota:** Datum a čas konce platnosti dat. Home Assistant jej zobrazuje jako
časovou značku v místním čase.

## dataagedays

**Entita:** `sensor.cez_hdo_data_age_days_{suffix}`  
**Hodnota:** Stáří načtených dat v celých dnech.

## daysuntilexpiry

**Entita:** `sensor.cez_hdo_days_until_expiry_{suffix}`  
**Hodnota:** Počet dnů do vypršení platnosti. Záporná hodnota znamená, že data
již vypršela.

Podívejte se také na [uživatelský návod](User-Guide-CS) s příklady
automatizací podle tarifu.
