## Entity reference

Each configured EAN and HDO signal creates its own set of entities. Replace
`{suffix}` in the IDs below with the suffix selected during setup.

## lowtariffactive

**Entity:** `binary_sensor.cez_hdo_lowtariffactive_{suffix}`  
**Meaning:** `on` means the low tariff is currently active; `off` means it is not.
Use it, for example, as an automation condition.

## hightariffactive

**Entity:** `binary_sensor.cez_hdo_hightariffactive_{suffix}`  
**Meaning:** `on` means the high tariff is currently active; `off` means it is not.

## datavalid

**Entity:** `binary_sensor.cez_hdo_data_valid_{suffix}`  
**Meaning:** `on` indicates that the cached HDO data is still valid; `off` means
its six-day validity period has expired.

## lowtariffstart

**Entity:** `sensor.cez_hdo_lowtariffstart_{suffix}`  
**Value:** Low-tariff start time in `HH:MM` format.

## lowtariffend

**Entity:** `sensor.cez_hdo_lowtariffend_{suffix}`  
**Value:** Low-tariff end time in `HH:MM` format.

## lowtariffduration

**Entity:** `sensor.cez_hdo_lowtariffduration_{suffix}`  
**Value:** Time remaining in the low-tariff period. Returns `00:00` when the low
tariff is inactive.

## hightariffstart

**Entity:** `sensor.cez_hdo_hightariffstart_{suffix}`  
**Value:** High-tariff start time in `HH:MM` format.

## hightariffend

**Entity:** `sensor.cez_hdo_hightariffend_{suffix}`  
**Value:** High-tariff end time in `HH:MM` format.

## hightariffduration

**Entity:** `sensor.cez_hdo_hightariffduration_{suffix}`  
**Value:** Time remaining in the high-tariff period. Returns `00:00` when the
high tariff is inactive.

## currentprice

**Entity:** `sensor.cez_hdo_currentprice_{suffix}`  
**Value:** Current price in CZK/kWh for the active tariff. The price can be a
fixed value or read from a selected entity. Attributes include NT and VT prices
and the active tariff.

## schedule

**Entity:** `sensor.cez_hdo_schedule_{suffix}`  
**Value:** Today's date. The `schedule` attribute contains low- and high-tariff
intervals for the seven-day schedule; other attributes include the signal, last
update time, and prices. The Lovelace card uses this entity to render the chart.

## rawdata

**Entity:** `sensor.cez_hdo_raw_data_{suffix}`  
**Value:** Last update time. The `raw_json` attribute contains the timestamp and
raw data returned by ČEZ; this entity is mainly for diagnostics.

## datavaliduntil

**Entity:** `sensor.cez_hdo_data_valid_until_{suffix}`  
**Value:** Date and time when the data expires. Home Assistant displays it as a
timestamp in local time.

## dataagedays

**Entity:** `sensor.cez_hdo_data_age_days_{suffix}`  
**Value:** Age of the fetched data in whole days.

## daysuntilexpiry

**Entity:** `sensor.cez_hdo_days_until_expiry_{suffix}`  
**Value:** Days until the data expires. A negative value means the data has
expired.

See the [user guide](User-Guide-EN) for tariff-based automation examples.
