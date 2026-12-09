## Travel Impact Model 4.0.0

http://www.travelimpactmodel.org

## Background

In this document we describe the modeling assumptions and input specifications
behind the Travel Impact Model (TIM), a state-of-the-art emission estimation
model that Google's Travel Sustainability team has compiled from several
external data sources. The TIM predicts greenhouse gas (GHG) emissions for
future flights to help travelers plan their travel. It also estimates emissions
of short-lived climate pollutants (SLCPs) — nitrogen oxides (NOₓ), sulfur oxides
(SOₓ), water vapor (H₂O), and non-volatile particulate matter (nvPM) — and their
climate impact. These are included in the total emissions estimated (see
[Short-lived climate pollutants (SLCPs)](#short-lived-climate-pollutants-slcps)).
Warming from contrails is communicated separately as a relative impact level
(see [Contrails impact prediction](#contrails-impact-prediction)).

ISO 14083 defines a user's travel journey from when they leave their origin
(point A) to when they arrive at their destination (point B). Figure 1[^1] below
illustrates an example of a user's travel journey. To calculate the total
emissions of this user's journey, ISO 14083 requires summing up the emissions
produced by each individual piece of the journey. In this example, it includes
the emissions created driving to the airport, the emissions to run the origin
airport, the flight's emissions, the emissions to run the destination airport,
and the train's emissions to the user's destination. The Travel Impact Model
only estimates the flight's emissions, highlighted in green.

![ISO 14083 defined user journey (car to airport, in airport, flight (green), in airport, train from airport)](images/image4.png)

(Figure 1[^2])

As shown in Figure 2[^3], the TIM supports two types of flights:

* multi-class flights with passengers
* multi-class flights with passengers and cargo

![Image of flight splitting into 2 types: flight with passengers only and flight with passengers and cargo](images/image5.png)

(Figure 2[^4])

## Model overview

The TIM is a model[^5] designed to estimate GHG emissions and SLCP emissions
generated from an aircraft transporting passengers with or without cargo from an
origin to destination. For each flight, the TIM considers several factors, such
as the distance between the origin and destination airports and the aircraft
type being used for the route. It also accounts for typical real-world effects,
including flown routes and winds, through a fuel burn correction based on
historical flight tracking and weather data (see
[Fuel burn correction](#fuel-burn-correction)). However, actual emissions at
flight time may still vary depending on factors not known at modeling time, such
as speed and altitude of the aircraft, the actual flight route, and weather
conditions at the time of flight.

### Flight level emission estimates

#### Flight level CO₂e estimates

The Travel Impact Model estimates fuel burn based on the Tier 3 methodology for
emission estimates from the
[Annex 1.A.3.a Aviation 2023](https://www.eea.europa.eu/en/analysis/publications/emep-eea-guidebook-2023/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-a-aviation.3)
published by the European Environment Agency (EEA).

There are several resources about the EEA model available:

*   the main
    [documentation](https://www.eea.europa.eu/en/analysis/publications/emep-eea-guidebook-2023/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-a-aviation-2023)
*   the
    [data set](https://www.eea.europa.eu/en/analysis/publications/emep-eea-guidebook-2023/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-a-aviation.3)
*   further
    [documentation](https://www.eurocontrol.int/sites/default/files/content/documents/201807-european-aviation-fuel-burn-emissions-system-eea-v2.pdf)
    on pre-work for the EEA model

Additionally, the Travel Impact Model uses the fuel burn to emissions
conversion factor to align with the
[ISO 14083](https://www.iso.org/standard/78864.html) Fuel Heat Combustion factor
and
[CORSIA Life Cycle Assessment](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf)[^6],
and breaks down emissions estimates into Well-to-Tank (WTT) and Tank-to-Wake
(TTW) emissions.

Tank-to-Wake emissions account for emissions produced by burning jet fuel during
flying, take-off and landing. Well-to-Tank emissions account for emissions
generated during the production, processing, handling and delivery of jet fuel.
Well-to-Wake (WTW) emissions is the sum of Well-to-Tank (WTT) and Tank-to-Wake
(TTW) emissions.

The EEA model takes the efficiency of the aircraft into account. As shown in
Figure 3, a typical flight is modeled in two stages: *take off and landing*
(LTO, yellow) and *cruise, climb, and descent* (CCD, blue).

![Fixed fuel burn allocated during LTO, variable during CCD](images/image3.png)

(Figure 3)

For each stage, there are aircraft-specific and distance-specific fuel burn
estimates. Table 1 shows an example fuel burn forecast for a Boeing 787-9 (B789)
aircraft:

Aircraft | Distance (NM) | LTO fuel forecast (kg) | CCD fuel forecast (kg)
-------- | ------------: | ---------------------: | ---------------------:
B789     | 500           | 1638                   | 5852
B789     | 1000          | 1638                   | 10874
B789     | ...           | ...                    | ...
B789     | 4500          | 1638                   | 47283
B789     | 5000          | 1638                   | 52962
B789     | 5500          | 1638                   | 58072

(Table 1)

By using these numbers together with linear interpolation or extrapolation, it
is possible to deduce the emission estimate for flights of any length on
supported aircraft:

*   Interpolation is used for flights that are in between two distance data
    points. As a theoretical example, a 5250 nautical miles (NM) flight on a
    Boeing 787-9 will burn approximately 55517 kg of fuel during the CCD phase
    (where 55517 equals 52962 + (58072 - 52962)/2, with figures for 5000 NM
    and 5500 NM taken from Table 1).
*   Extrapolation is used for flights that are either shorter than the smallest
    supported distance, or longer than the longest supported distance for that
    aircraft type.
*   The Lower Heating Value from ISO 14083 (43.1 MJ/kg for jet kerosene averaged
    over EU and US numbers from
    [source](https://www.iso.org/standard/78864.html) Table K.1 and Table K.3
    respectively) and CORSIA Carbon Intensity value (74 gCO₂e/MJ from
    [source](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf)
    Table 5) are used to calculate the jet fuel combustion to CO₂e
    conversion factor of 3.1894. The CORSIA Life Cycle Assessment methodology is
    used to calculate a WTT CO₂e emissions factor of 0.6465 (WTT 15g
    CO₂e/MJ added to the TTW 74 gCO₂e/MJ Carbon Intensity
    to total up to the WTW lifecycle Carbon Intensity of 89 gCO₂e/MJ
    from
    [source](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf)
    page 24 and Table 7). The factors used are as follows:

Life Cycle Stage | Carbon Intensity Value from CORSIA  <br> (g CO₂e/MJ) | Lower Heating Value from ISO 14083 <br> (MJ/kg) | Factor <br> (kg CO₂e/kg)
--------------------|-----------------|------|-------------------------------
Tank-To-Wake (TTW)  | 74              | 43.1 | 3.1894 (= 74 * 43.1 / 1000)
Well-To-Tank (WTT)  | 15 (= 89 - 74)  | 43.1 | 0.6465 (= 15 * 43.1 / 1000)
Well-To-Wake (WTW)  | 89              | 43.1 | 3.8359 (= 89 * 43.1 / 1000)

CO₂e is short for CO₂ equivalent. In the TIM, CO₂e estimates combine two types
of emissions:

*   **Greenhouse gas (GHG) emissions:** Kyoto Gases as described
    [here](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Kyoto_basket#:~:text=The%20Kyoto%20basket%20encompasses%20the,sulphur%20hexafluoride%20\(SF6\)).
    For flights departing airports covered by an applied SAF mandate, these
    include the SAF adjustment (see
    [Sustainable aviation fuel (SAF)](#sustainable-aviation-fuel-saf)).
*   **Short-lived climate pollutant (SLCP) emissions:** Warming and cooling
    effects produced by NOₓ, SOₓ, H₂O, and nvPM are included in Tank-to-Wake
    (TTW) and Well-to-Wake (WTW) CO₂e estimates using 100-year Global Warming
    Potentials (GWP₁₀₀) (see
    [Short-lived climate pollutants (SLCPs)](#short-lived-climate-pollutants-slcps)).

Warming effects from contrail-induced cirrus clouds are not included in the CO₂e
value and are instead communicated separately through relative contrail warming
impact buckets (see
[Contrails impact prediction](#contrails-impact-prediction)).

There is information for most commonly-used aircraft types in the EEA data, but
some are missing. For missing aircraft types, one of the following alternatives
is applied in ranked order:

*   *Supported by winglet/sharklet correction factor:* For all aircraft (with a
    corresponding IATA code) with a winglet or sharklet variant for which no
    native data exists (see [Appendix A](#appendix-a-aircraft-type-support)), a
    3% discount factor will be applied on top of EEA estimates. The correction
    factor will be applied to the LTO and CCD numbers of the comparable type in
    the EEA database. We are basing the 3% factor on a literature review as a
    conservative estimate
    ([Airbus](https://www.aircraft.airbus.com/en/services/enhance/system-upgrades/fuel-efficiency-solutions#02),
    [AviationBenefits](https://aviationbenefits.org/case-studies/wingtip-devices/),
    [Boeing](https://web.archive.org/web/20111021023457/http://www.boeing.com/commercial/aeromagazine/articles/qtr_03_09/pdfs/AERO_Q309_article03.pdf),
    [Cirium]( https://web.archive.org/web/20231022053202/https://www.cirium.com/thoughtcloud/impact-winglets-on-fuel-consumption-and-aircraft-emissions/),
    [NASA](https://spinoff.nasa.gov/Spinoff2010/t_5.html),
    [SimpleFlying](https://simpleflying.com/wing-tip-fuel-efficiency/)).
*   *Supported by fallback to previous generation aircraft type:* If there are
    estimates in the EEA data set for a previous generation aircraft type in the
    same family, from the same manufacturer, the previous generation aircraft is
    used for the estimate.
*   *Supported by fallback to least efficient aircraft in the family:* For
    umbrella codes that refer to a group of aircraft, the least efficient
    aircraft in the family will be assumed.
*   *Supported by fallback to similar aircraft type:* If there are estimates in
    the EEA data set for a similar aircraft, it is used for the estimate.
*   *Not supported:* For aircraft types for which none of the cases above apply,
    there are no emissions estimates available.

See [Appendix A](#appendix-a-aircraft-type-support) for a table with detailed
information about aircraft type support status.

#### Fuel burn correction

Actual flight paths are usually longer than the great-circle distance (GCD)
between origin and destination airport due to several factors, like the flown
route, airport congestion, airspace restrictions, and bad weather avoidance.
Furthermore, winds can influence fuel burn, depending on direction and
intensity.

The TIM includes fuel burn correction factors based on historical flight
tracking data from ADS-B and ECMWF ERA5 weather data. These correction factors
were developed at Imperial College London by
[Teoh et al. (2024)](https://doi.org/10.5194/acp-24-725-2024). The data
cleaning approach is described
[here](https://zenodo.org/records/8369564/files/README.txt).

Fuel burn correction factors were computed as the ratio between the fuel burn as
determined by the Global Aviation emissions Inventory based on ADS-B (GAIA),
and the fuel burn derived from a trajectory following a great-circle
path. The data is aggregated by airport pair and year, country pair and year,
and per year to support a three-tiered lookup. The fuel burn correction factor
(FBC) is applied directly to the sum of LTO and CCD emissions evaluated at the
great-circle distance (GCD): `Emissions_adjusted = (LTO + CCD(GCD)) * FBC`. This
multiplier is applied identically to both fuel burn and short-lived climate
pollutants (NOₓ, SOₓ, H₂O, and nvPM). Note that FBC can be less than 1.0 on
routes where prevailing tailwinds reduce actual fuel burn below the still-air
great-circle trajectory.

The fuel burn correction is performed as follows:

1.  If available, apply the latest available
    [route-based correction factor data](https://zenodo.org/records/8369564/files/origin_destination_airport_gaia_vs_eea.csv)
    for the given origin airport and destination airport. This factor represents
    the ratio between the actual fuel burn modeled by GAIA on the route and the
    fuel burn along its great-circle path.
2.  Otherwise, if the great circle distance between the origin and destination
    is less than 50 nautical miles, use a simplified model: set the distance
    flown in climb, cruise, and descent (CCD) phase to the great circle distance
    minus 17 nautical miles. No fuel burn correction is applied in these cases.
3.  Otherwise, if available, apply the latest available
    [country-based correction factor data](https://zenodo.org/records/8369564/files/origin_destination_country_gaia_vs_eea.csv)
    for the given origin airport country and destination airport country. This
    factor represents the ratio between the actual fuel burn modeled by GAIA for
    all flights between the origin airport country and destination airport
    country and the fuel burn along their corresponding great-circle paths.
4.  Otherwise, in the rare case where no airport-pair or country-pair correction
    factor is available, apply the latest available global fuel burn correction
    factor.

#### Data sources

Used for flight level emissions:

*   EMEP/EEA air pollutant emission inventory guidebook 2023 Annex 1 version
    v1.5_18_09_2024
    ([link](https://www.eea.europa.eu/en/analysis/publications/emep-eea-guidebook-2023/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-a-aviation.3))
*   Teoh et al., The high-resolution Global Aviation emissions Inventory based on ADS-B (GAIA) for 2019 - 2021: Origin-destination statistics ([link](https://zenodo.org/records/8369564))
*   CORSIA Eligible Fuels Life Cycle Assessment Methodology
    ([link](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf))
*   ISO 14083 ([link](https://www.iso.org/standard/78864.html))
*   Emissions indices compiled by the International Council on Clean
    Transportation (ICCT), using the ICAO Engine Emissions Databank (EEDB) and
    Swiss FOCA aircraft nvPM emissions dataset
    ([link](https://www.easa.europa.eu/en/domains/environment/icao-aircraft-engine-emissions-databank),
    [link](https://www.bazl.admin.ch/en/engine-emissions))
*   Lee et al. (2021), The contribution of global aviation to anthropogenic
    climate forcing for 2000 to 2018, Atmospheric Environment, 244, 117834
    ([link](https://www.sciencedirect.com/science/article/pii/S1352231020305689))

### Breakdown from flight level to individual level

In addition to predicting a flight's emissions, it is possible to estimate the
emissions for an individual passenger on that flight. To perform this estimate,
it's necessary to perform an individual breakdown based on three relevant
factors:

1.  Number of total seats on the plane in each seating class (first, business,
    premium economy, economy)
2.  Number of occupied seats on the plane
3.  Amount of cargo being carried

The emission estimates are higher for premium economy, business and first
seating classes because the seats in these sections take up more space. As a
result, those seats account for a larger share of the flight's total emissions.
Different space allocations on narrow and wide-body aircraft are considered
using separate weighing factors.

#### Data sources

Used to determine which aircraft type was used for a given flight:

*   Aircraft type from published flight schedules

Used to determine seating configuration and calculate emissions per available
seat:

*   Aircraft Configuration/Version (ACV) from published flight schedules
*   Fleet-level aircraft configuration information from the "Seats (Equipment
    Configuration) File" provided by [OAG](https://oag.com)

#### Primary fallback for missing seat configuration

If there are no individual seat configuration numbers for a flight available
from the published flight schedules, we query the fleet-level seating data for a
unique match by carrier and aircraft. This is only possible in cases where a
carrier uses the same seating configuration for all their aircraft of a certain
aircraft model.

#### Outlier detection and basic correctness checking

If there are no individual seat configuration numbers for a flight available
from the published flight schedules, nor from the fleet-level data, or if they
are incorrectly formatted or implausible, the TIM uses aircraft-specific medians
derived from the overall dataset instead. Basic correctness checks based on
reference seat configurations for the aircraft are performed, specifically:

*   The *calculated total seat area* for a flight is the total available seating
    area. This is calculated based on seating data and seating class factors.
    For example, the total seat area for a wide-body aircraft would be:

    ```
    1.0 * num_economy_class_seats +
    1.5 * num_premium_economy_class_seats +
    4.0 * num_business_class_seats +
    5.0 * num_first_class_seats
    ```

*   The *reference total seat area* for an aircraft is roughly the median total
    seat area.

*   During a *comparison* step: If the *calculated total seat area* for a given
    flight is within certain boundaries of the reference for that aircraft, the
    filed seating data from published flight schedules is used. Otherwise the
    *reference total seat area* is used.

#### Factors details

**Seating class factors**

Seating parameters follow
[IATA RP 1726](https://www.iata.org/en/programs/environment/passenger-emissions-methodology/).
An analysis of seat pitch and width in each seating class in typical plane
configurations confirmed the accuracy of these factors.

Cabin Class     | Narrow-body aircraft | Wide-body aircraft
--------------- | -------------------- | ------------------
Economy         | 1                    | 1
Premium Economy | 1                    | 1.5
Business        | 1.5                  | 4
First           | 1.5                  | 5

**Cargo mass fraction**

Belly cargo carried on passenger flights is a contributor to total emissions. We
apportion emissions by mass. The cargo mass fraction (CMF) is defined as the
cargo mass divided by total payload, which is defined as the sum of cargo mass
and passenger mass. Passenger mass (including passenger's baggage) is
approximated by multiplying the number of passengers by 100kg, as defined in
ISO 14083, Section A.4.2.

As the cargo mass fraction determines the amount of emissions apportioned to
belly cargo, the remainder is apportioned to passengers. The TIM uses a tiered
approach to determine cargo mass fraction. High resolution, specific data (i.e.
by carrier, route, and aircraft class) is preferred where available, and in the
absence of more granular data the model falls back to coarser aggregations when
no suitable high resolution options are available.

For consistency with passenger load factors, we also exclude March 2020 to
February 2022, due to the effects of the COVID-19 pandemic.

Tier 1: Highly specific cargo mass fraction

*  Where data is available for a given carrier, route, and aircraft class
    (distinguishing narrowbody and widebody aircraft), use the average cargo
    mass fraction over the last 6 years.
*  Where data is available for the given route and aircraft class, but not the
    specific carrier, use the average cargo mass fraction across all carriers
    over the last 6 years.
*  If fewer than 2000 flights are available for averaging, we do not calculate
    an average and instead fallback to the "Coarse cargo mass fraction tier"
    described below.

Tier 2: Coarse cargo mass fraction

*  Where specific data is not available, use average cargo mass fraction data,
    matching distance band and aircraft class over the last 6 years.

*  Distance bands are defined in 1000 km intervals, i.e. distances 1 km to
    1000 km, 1001 km to 2000km, etc., are grouped together. The distance is
    determined between origin and destination using the great-circle distance.

Data structure:

The TIM aggregates data points of the following structure to determine both tier
1 and tier 2 values:

*   year
*   month
*   carrier
*   origin, destination, with implicit distance measured using great circle
    distance
*   aircraft type
*   number of departures
*   number of passengers
*   number of seats
*   cargo and mail measured in kilograms

Data sources:

The TIM uses historical data provided by the U.S. Department of Transportation
Bureau of Transportation Statistics to determine cargo mass fraction values. The
coarse aggregations by distance band and aircraft class are also used to
forecast cargo carried for flights outside the United States.

Note: Equivalent data sources providing data in the above-mentioned structure(s)
may be used in the future without constituting a version update. Any changes
relating to the data sources will be noted here.

**Load factors**

Passenger load factors are predicted based on historical passenger statistics.
The TIM uses a tiered approach to determine passenger load factors. High
resolution, specific data (i.e. by route) is preferred where available, and in
the absence of more granular data, the model falls back to a generic value (i.e.
global default).

Tier 1: Highly specific passenger load factors

*   Tier 1a: When the data is available for a given carrier, route, and month of
    travel, we calculate the aggregate passenger load factors, looking back up
    to six years.
*   Tier 1b: When the data is available for a given carrier and month of travel,
    but not the specific route, we use the average passenger load factor across
    all the routes, up to six years back.
*   Tier 1c: When data is available for a given carrier and quarter, we use the
    average passenger load factor data, looking back up to six years.

Tier 2: Global default passenger load factor

*   For all other flights for which an equivalent public-domain dataset with
    similar granularity is not currently available, the TIM falls back to use a
    load factor value of **83.0%**, an average derived from newly available
    load factor data.

**Restrictions when deriving load factor aggregates**

*   Only data from the last six years is used.
*   If fewer than three years of data are part of a load factor aggregate for a
    flight in any tier, or if the most recent data point in the aggregate is
    older than three years, the next tier is considered.
*   Data is updated on a monthly basis (TIM version number will not increase).
*   Any month of data for which the overall load factor (aggregated over all
    airlines and routes) differs more than 10% from the average load factor
    since 2017 is removed as an outlier month. March 2020–February 2022
    (inclusive) are removed from the data as a result. For quarterly data, the
    excluded quarters are 2020 Q2 to 2022 Q1.
*   To account for patterns of seasonality that do not correspond with the exact
    month of travel (e.g. public holidays), the previous and next month are
    taken into account for the average load factor of any given month of travel.
    E.g. For future flights in March, we aggregate over all flights in February,
    March, and April (applies to monthly Tier 1a and Tier 1b data only, not
    quarterly Tier 1c data).

Data structure:

For **Tier 1a**, TIM aggregates data into groups of:

*   year
*   month
*   carrier
*   origin
*   destination

For **Tier 1b**, TIM aggregates data into groups of:

*   year
*   month
*   carrier

For **Tier 1c**, TIM aggregates data into groups of:

*   year
*   quarter
*   carrier

Across all tier 1 aggregates, passenger load factor information is derived from
values of the following structure:

Variant 1:

*   number of passengers (`num_pax`)
*   number of seats (`num_seats`)

The aggregate passenger load factor is calculated as
`sum(num_pax) / sum(num_seats)`.

Variant 2:

*   revenue passenger kilometers (`rpk`)
*   available seat kilometers (`ask`)

The aggregate passenger load factor is calculated as `sum(rpk) / sum(ask)`.

Variant 3:

*   number of passengers (`num_pax`)
*   passenger load factor (`plf`)

The aggregate passenger load factor is derived using the formula
`sum(num_pax) / sum(num_pax / plf)`, as `num_pax / plf`
approximates `num_seats`.

Aggregates across several routes are only considered when the geographic region
matches. E.g. when TIM aggregates passenger load factors of flights within, to,
and from the United States and its territories, but no other flights, these
aggregates are then only applied to flights within, to, and from the United
States and its territories.

For **Tier 2** (default passenger load factor), the value 83.0% was derived
using the following methodology:

*   Consider the corpus of future flights, for which TIM is able to compute tier
    1 load factor data.
*   For these flights, consider both the tier 1 passenger load factor (`plf`)
    and the number of seats (`num_seats`; derived either from schedules or
    modeled as described in the section about seat counts).
*   Aggregate using the formula `sum(plf * num_seats) / sum(num_seats)`.
*   This implicitly considers data from the years 2019 to 2025, excluding the
    COVID-19 pandemic time period from March 2020 to February 2022.

Data sources:

The data sources TIM uses to derive passenger load factor aggregates are T-100
from
[U.S. Department of Transportation Bureau of Transportation Statistics](https://www.bts.gov/airline-data-downloads)
and [ch-aviation](https://www.ch-aviation.com/).

Note: Equivalent data sources providing data in the above-mentioned structure(s)
may be used in the future without constituting a version update. Any changes
relating to the data sources will be noted here.

### Short-lived climate pollutants (SLCPs)

The Travel Impact Model estimates the emissions of short-lived climate
pollutants (SLCPs) generated during flight operation, specifically nitrogen
oxides (NOₓ), non-volatile particulate matter (nvPM), water vapor (H₂O), and
sulfur oxides (SOₓ). These non-CO₂ species contribute to atmospheric warming or
cooling and air quality impacts depending on altitude and ambient conditions.
For full methodological details, see the
[Incorporating Short-Lived Climate Pollutants](https://travelimpactmodel.org/static/media/tim_short_lived_climate_pollutants.pdf)
technical brief.

Emissions of SOₓ, H₂O and NOₓ are calculated using aircraft-specific emission
factors derived from the
[EMEP/EEA air pollutant emission inventory guidebook](https://www.eea.europa.eu/en/analysis/publications/emep-eea-guidebook-2023/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-a-aviation.3).

Like fuel burn, the EEA data provides these quantities per aircraft type as a
fixed LTO amount and a distance-dependent CCD amount. The TIM interpolates or
extrapolates them by great-circle distance and applies the fuel burn correction
factor exactly as described for fuel burn (see
[Fuel burn correction](#fuel-burn-correction)). H₂O and SOₓ scale with fuel burn
through fixed emission indices (1.237 kg H₂O and 0.84 g SOₓ per kg of fuel, with
SOₓ following from the assumed fuel sulfur content), whereas NOₓ depends on
aircraft type and flight distance. Table 1b shows the EEA values for the
Boeing 787-9 (B789) used in Table 1:

Phase | Distance (NM) | Fuel (kg) | NOₓ (kg) | SOₓ (kg) | H₂O (kg)
----- | ------------: | --------: | -------: | -------: | -------:
LTO   | –             | 1638      | 18.1     | 1.4      | 2027
CCD   | 500           | 5852      | 90.5     | 4.9      | 7238
CCD   | 1000          | 10874     | 142.7    | 9.1      | 13451
CCD   | ...           | ...       | ...      | ...      | ...
CCD   | 4500          | 47283     | 528.0    | 39.7     | 58489
CCD   | 5000          | 52962     | 592.5    | 44.5     | 65513
CCD   | 5500          | 58072     | 645.1    | 48.8     | 71835

(Table 1b)

For nvPM, each aircraft type is assigned a single cruise nvPM mass emission
index, which is multiplied by the flight's corrected fuel burn. The indices are
derived from the ICAO Engine Emissions Databank (EEDB) using the
[MEEM2](https://doi.org/10.4271/2025-01-6000) model (Ahrens et al., 2025),
evaluated at a 65% cruise thrust setting and corrected to cruise conditions
(35,000 ft for jet aircraft, 20,000 ft for turboprops). Engines certified only
with smoke numbers are converted using the
[SCOPE11](https://doi.org/10.1021/acs.est.8b04060) method (Agarwal et al.,
2019); engines below the EEDB's 26.7 kN thrust threshold (mainly turboprops)
use emission factors from the Swiss Federal Office of Civil Aviation (FOCA);
aircraft types covered by neither use a default of 0.088 g of nvPM per kg of
fuel. Engine-level values are averaged to aircraft type, weighted by distance
flown in 2023.

To quantify climate impacts in CO₂e over a 100-year horizon (GWP₁₀₀), each
pollutant's emission quantity is scaled by its global Effective Radiative
Forcing (ERF) relative to the Absolute Global Warming Potential of CO₂
(AGWP₁₀₀,CO₂). This proportional attribution makes SLCP metrics directly additive
to prior TIM Kyoto-gas estimates.

The integrated effective radiative forcing (IERF) per unit emission for each
pollutant is taken from Lee et al. (2021), see the median values in table
"Discrete pdfs (ERF)" of the
[supplementary data](https://www.sciencedirect.com/science/article/pii/S1352231020305689#appsec2),
and divided by the absolute global warming potential of CO₂ over 100 years,
AGWP₁₀₀,CO₂ = 89.5 × 10⁻¹⁵ W m⁻² yr per kg CO₂:

`CO₂e (kg) = pollutant mass (kg) × IERF / AGWP₁₀₀,CO₂`

Pollutant    | IERF (10⁻¹² W m⁻² per kg yr⁻¹)  | Factor (kg CO₂e per kg pollutant)
------------ | ------------------------------- | --------------------------------:
NOₓ (as NO₂) | 3.728 (= 12.25 per kg N × 14/46) | 41.66
SOₓ          | −19.91                          | −222.5
H₂O          | 0.0052                          | 0.058
nvPM         | 100.67                          | 1124.8

A negative factor indicates a net cooling effect. Applying these factors to the
pollutant masses of the flight in
[Example emission estimation](#example-emission-estimation) reproduces the CO₂e
values shown there.

Per-passenger allocation of SLCP emissions follows the same seating class
factor, passenger load factor, and cargo mass fraction methodology used for CO₂e
fuel burn emissions.

Note: The emission indices used for SLCPs (EEA guidebook data and the nvPM
emission index dataset) may be refreshed as updated or equivalent datasets
become available; such refreshes are noted in the changelog.

### Sustainable aviation fuel (SAF)

Sustainable aviation fuel (SAF) is aviation fuel produced from non-fossil
feedstocks, such as waste oils or other biomass, or synthesized from hydrogen
and carbon dioxide. Its life cycle emissions are typically much lower than those
of conventional jet fuel.

The TIM accounts for emissions reductions from SAF supplied under government SAF
mandates that it has applied (see [Applied mandates](#applied-mandates)).
Voluntary SAF purchases, such as corporate SAF procurement or airline programs
where passengers can contribute to SAF, are excluded. Government reporting
doesn't break down SAF use by airline or flight, so the reduction is applied
uniformly to all flights departing airports covered by an applied mandate.

The TIM recognizes government SAF mandates in two stages, as decided by the TIM
Advisory Committee (see the
[Guidelines for SAF Inclusion](https://travelimpactmodel.org/static/media/tim_saf_inclusion_guidelines.pdf)
technical brief for the full criteria and methodology):

1.  **Recognized:** A mandate is listed in this documentation once it meets the
    TIM's recognition criteria. Recognized mandates don't change emission
    estimates.
2.  **Applied:** The SAF adjustment is applied only after the first official
    usage report is published and reviewed, which may be a year or more after
    the mandate starts. The mandate then moves from the recognized mandates
    table to the applied mandates table.

#### Recognized mandates

The following mandates are recognized by the TIM but not yet applied to emission
estimates:

Mandate                                                                                                                                             | Coverage                                | Minimum SAF share required by law            | Usage data source
--------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | -------------------------------------------- | ---------------------------------------------
[U.K. SAF Mandate](https://www.gov.uk/government/collections/sustainable-aviation-fuel-saf-mandate)                                                 | All U.K. airport departures             | Starts at 2% in 2025 and increases over time | U.K. Department for Transport
[ReFuelEU Aviation SAF Mandate](https://www.easa.europa.eu/en/domains/environment/refueleu-aviation/sustainable-aviation-fuels-saf-explained-future-aviation-fuel) | Departures from ReFuelEU Union airports | Starts at 2% in 2025 and increases over time | European Union Aviation Safety Agency (EASA)

#### Applied mandates

No SAF mandates are currently applied. Once a mandate is applied, it will be
listed here with the reporting year and reported SAF share used, and noted in
the [Changelog](#changelog).

Mandate | Coverage | Reporting year | Reported SAF share | Applied since
------- | -------- | -------------- | ------------------ | -------------
*None*  | –        | –              | –                  | –

#### How the SAF adjustment is calculated

For applied mandates, the TIM uses the reported SAF share under each
mandate, not the minimum share required by law. Values are refreshed once a
year when a new report is released, so estimates for affected flights can drop
on the day new data is added. Flights that use an EASA Flight Emissions Label
don't get the TIM SAF adjustment. For each applied mandate, we combine the
reported share and life cycle carbon intensity of mandated SAF with
conventional jet fuel to produce a blended WTT and TTW carbon intensity.
Because combustion CO₂ from biogenic feedstocks counts as zero, all SAF emissions
are assigned to WTT, so usage of SAF lowers TTW and may slightly raise WTT,
while WTW goes down.

The TIM converts the blended carbon intensities into fuel burn conversion
factors the same way as for conventional jet fuel (see
[Flight level CO₂e estimates](#flight-level-coe-estimates)): multiply by the
Lower Heating Value (43.1 MJ/kg) and divide by 1000. We keep the conventional
jet fuel Lower Heating Value for the blend because fuel burn estimates assume
conventional jet fuel. The **SAF adjustment** is the blended fuel emissions
minus the conventional jet fuel emissions, calculated separately for WTT and
TTW:

*   `WTT SAF adjustment = fuel burn × (WTT blended (SAF-adjusted) carbon intensity × 43.1 / 1000) − fuel burn × 0.6465`
*   `TTW SAF adjustment = fuel burn × (TTW blended (SAF-adjusted) carbon intensity × 43.1 / 1000) − fuel burn × 3.1894`

## Example emission estimation

For this example, we'll use a flight from Frankfurt (`FRA`) to San Francisco
(`SFO`) on a `Boeing 787-9` aircraft with the following seating configuration.
Please note that these values are only for illustrative purposes and do not
represent the actual data for this flight.

Cabin Class     | Seats
--------------- | ----
Economy         | 188
Premium Economy | 21
Business        | 48
First           | 0

To get the total emissions for the flight, let's follow the process below:

1.  Calculate great-circle distance (GCD) between FRA and SFO: `9142 km` (=
    `4936.3 nautical miles (NM)`)
2.  Look up the static LTO numbers and the distance-based CCD number from
    aircraft performance data (see Table 1), and interpolate fuel burn for a
    9142 km (4936 NM) long flight:
    *   LTO `1638 kg` of fuel burn
    *   CCD `52235 kg` of fuel burn calculated like this and rounded:
        *   Calculate the CCD fuel burn for 4936 NM by interpolating between the
            known fuel burn values at 4500 NM (47283 kg) and 5000 NM (52962 kg):
            `47283 kg + (4936 NM - 4500 NM) * (52962 kg - 47283 kg) / (5000 NM - 4500 NM) = 52235.1 kg = 52235 kg (rounded)`
3.  Sum LTO and CCD fuel burn: `1638 kg + 52235 kg = 53873 kg of fuel burn`
4.  Apply the route-specific fuel burn correction factor for FRA–SFO (`1.1065`
    from the 2024 GAIA dataset; see
    [Fuel burn correction](#fuel-burn-correction)) to total fuel burn:
    `53873 kg * 1.1065 = 59610 kg (rounded)`
5.  Convert from fuel burn to Kyoto-gas CO₂e emissions for total flight-level
    result:
    *   Well-to-Tank (WTT) emissions in kg of CO₂e (rounded):
        `59610 * 0.6465 = 38538`
    *   Tank-to-Wake (TTW) emissions in kg of CO₂e (rounded):
        `59610 * 3.1894 = 190120`
6.  Apply the same interpolation method and fuel burn correction factor to each
    short-lived climate pollutant (SLCP) for Tank-to-Wake emissions:
    *   NOₓ: approx. `666.5 kg` of NOₓ, converted to kg of CO₂e: `27763`
    *   SOₓ: approx. `50.1 kg` of SOₓ, converted to kg of CO₂e: `-11139`
    *   H₂O: approx. `73738 kg` of H₂O, converted to kg of CO₂e: `4284`
    *   nvPM: approx. `2.23 kg` of nvPM, converted to kg of CO₂e: `2509`
    *   Overall SLCP impact in kg of CO₂e as the sum of components: `23417`
7.  Calculate the SAF adjustment emissions. For illustration, assume the
    ReFuelEU Aviation mandate is applied (see
    [Applied mandates](#applied-mandates)). Since FRA is a ReFuelEU Union
    airport, departures from FRA would then get the ReFuelEU SAF adjustment:
    *   Use the ReFuelEU blended carbon intensities (illustrative values): WTT
        15.1, TTW 72.4 gCO₂e/MJ, and convert them to fuel burn conversion
        factors:
        *   WTT with SAF fuel burn conversion factor in kg CO₂e/kg:
            `15.1 * 43.1 / 1000 = 0.65081`
        *   TTW with SAF fuel burn conversion factor in kg CO₂e/kg:
            `72.4 * 43.1 / 1000 = 3.12044`
    *   Calculate the emissions of blended fuel (rounded):
        *   Well-to-Tank (WTT) with SAF emissions in kg of CO₂e (rounded):
            `59610 * 0.65081 = 38795`
        *   Tank-to-Wake (TTW) with SAF emissions in kg of CO₂e (rounded):
            `59610 * 3.12044 = 186009`
    *   Calculate the SAF adjustment:
        *   Well-to-Tank (WTT) SAF adjustment in kg of CO₂e:
            `38795 - 38538 = 257`
        *   Tank-to-Wake (TTW) SAF adjustment in kg of CO₂e:
            `186009 - 190120 = -4111`
8.  Sum all components for the flight-level total emissions:
    *   Well-to-Tank (WTT) emissions in kg of CO₂e:
        `38538 + 257 (SAF) = 38795`
    *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
        `190120 + 23417 (SLCP) - 4111 (SAF) = 209426`
    *   Well-to-Wake (WTW) emissions in kg of CO₂e:
        `38795 + 209426 = 248221`

Once the total flight emissions are computed, we apportion emissions between
belly cargo and passengers. As an example, this is the breakdown of Tank-to-Wake
(TTW) emissions, which include the SLCP and SAF adjustments. WTT and WTW follow
the same approach:

1.  Use the cargo mass fraction of 8% to apportion 8% of the emissions to belly
    cargo, and correspondingly 92% of emissions to passengers. All values
    rounded to kg.
    *   Tank-to-Wake (TTW) cargo emissions in kg of CO₂e:
        `209426 * 0.08 = 16754`
    *   Tank-to-Wake (TTW) passenger emissions in kg of CO₂e:
        `209426 * 0.92 = 192672`

Once the total flight emissions are computed, let's compute the per passenger
breakdown:

1.  Determine which seating class factors to use for the given flight. In the
    `FRA-SFO` example, we will use the wide-body factors (`Boeing 787-9`).
2.  Calculate the equivalent capacity of the aircraft according to the following

        C = first_class_seats * first_class_multiplier +
            business_class_seats * business_class_multiplier + …

    In this specific example, the estimated area is:
    ```
    0 * 5 + 48 * 4 + 1.5 * 21 + 188 * 1 = 411.5
    ```

3.  Divide the total CO₂e emissions by the equivalent capacity
    calculated above to get the CO₂e emissions per economy seat.

    *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
        `192672 / 411.5 = 468.219`

4.  Emissions per seat for other cabins can be derived by multiplying by
    the corresponding cabin factor.

    *   First:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `468.219 * 5 = 2341.095`
    *   Business:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `468.219 * 4 = 1872.876`
    *   Premium Economy:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `468.219 * 1.5 = 702.328`
    *   Economy:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e: `468.219`

5.  Scale to estimated load factor 0.83 by apportioning emissions to occupied
    seats. This results in per-passenger emissions:

    *   First:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `2341.095 / 0.83 = 2820.596`
    *   Business:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `1872.876 / 0.83 = 2256.477`
    *   Premium Economy:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `702.328 / 0.83 = 846.178`
    *   Economy:
        *   Tank-to-Wake (TTW) emissions in kg of CO₂e:
            `468.219 / 0.83 = 564.119`

Note that the model generates emission estimates for all cabin classes,
including cabin classes where the seat count is zero, as cabin classifications
are not always consistent across data providers. Therefore, providing estimates
for all cabin classes simplifies integration of the TIM's data with other
datasets.

In cases where flight emissions data is sourced from the EASA [flight emissions
label](#flight-emissions-label), estimates will not be generated for any
cabin class not explicitly included in the label.

## Contrails impact prediction

The Travel Impact Model estimates the contrail warming impact potential per
flight. This impact is communicated through classifications, or "buckets," which
represent the warming impact relative to the fuel burn emissions for that
specific flight.

### Caveats and limitations

Contrail formation and their resulting warming effects are highly dependent on
specific weather conditions on the day of a flight. Specifically, contrail
formation is heavily influenced by atmospheric humidity, temperature, and wind
conditions at high altitudes. This makes precise predictions impossible at the
time of booking. Therefore, the contrail impact information we provide can only
represent the potential risk of contrail warming for a given flight.

To overcome this predictive challenge, we analyze extensive historical
meteorological data alongside past aircraft flight paths, identifying recurring
geospatial and temporal patterns related to contrail formation. These patterns
are then applied to future flight schedules, generating an estimated range of
potential warming. Our model achieves this by first calculating the warming
impact if contrails were to persist, and then multiplying this by the
probability that persistent contrails will actually form for a given flight.
While this estimate lacks the precision to predict the exact outcome of a
specific flight, it provides a reliable directional trend when the impact of
that flight is considered over a broader timeframe, such as a year or season.

That’s how the Travel Impact Model (TIM) provides customers with emissions
information at the time of booking a flight that is happening in the future.

Contrail warming impact is categorized into relative impact levels (“buckets”)
compared to the fuel burn emissions for the flight. This means that the
contrail impact is assessed in comparison to the warming effect of the carbon
dioxide released from burning fuel.

### Recommended best practices

1. **Acknowledge Uncertainty:** When presenting contrail impact levels to users,
emphasize that these levels represent the risk of contrail warming. For example,
use phrases like:
    * "Risk of high contrail impact"
    * "High likelihood of contrail warming impact."
    * "Moderate potential for contrail warming"

2. **Keep Contrail Impact Separate from Fuel Burn Emissions:** Avoid combining
   these metrics into a single value. Due to the inherent uncertainty in
   contrail warming impact, it's not yet possible to create a combined metric
   that is both accurate and easily understandable for users.

3. **Consider Both Contrail Impact and Fuel Burn:** Do not rely solely on
   contrail impact levels when making decisions. Both fuel burn and contrail
   impact contribute significantly to climate impact and should be taken into
   account. Because fuel burn impact is currently more predictable, it should
   remain the main impact factor communicated.

4. **Avoid CO2e Conversion:** Do not convert contrail impact levels into a CO2e
   value. This can create a misleading impression of precision. It's best to
   represent contrail warming impact using the established impact level
   categories.

5. **Aggregate for Multi-Leg Journeys:** For trips with multiple flights, you
   can combine contrail impact levels relative to each flight's fuel burn. Since
   the contrail impact is relative to fuel burn emissions, the values can be
   aggregated for multi-leg flights. It is recommended to use the mean relative
   impact of each bucket range for computing this aggregate. Since the highest
   impact category has no upper limit, a value of 1.2 is used as a
   representative mean for calculations to ensure a consistent and conservative
   approach.

    ```
    Example 1

         Bucket ranges: LOW [0.0, 0.2), MODERATE [0.2, 1.0), HIGH [1.0, ∞)

         Flight A:  fuel burn = 100 kg CO2e, contrail impact = LOW
         Flight B:  fuel burn = 50 kg CO2e, contrail impact = HIGH

         Aggregate = (100kg * (0.1 for LOW) + 50kg * (1.2 for HIGH)) / (total fuel burn)
                             = 70kg / 150kg
                             = 0.4667

         Aggregate classification: MODERATE contrail impact bucket
    ```

    ```
    Example 2

        Bucket ranges: LOW [0.0, 0.2), MODERATE [0.2, 1.0), HIGH [1.0, ∞)

        Flight A:  fuel burn = 50 kg CO2e, contrail impact = MODERATE
        Flight B:  fuel burn = 500 kg CO2e, contrail impact = HIGH

        Aggregate = (50kg * (0.6 for MODERATE) + 500kg * (1.2 for HIGH)) / (total fuel burn)
                            = 630kg / 550kg
                            = 1.15

        Aggregate classification: HIGH contrail impact bucket
    ```

## Airport emissions

The TIM estimates flight emissions only, but ISO 14083 requires including the
airport emissions, highlighted in blue below, when calculating the emissions for
a user's journey. The airport emissions are emissions generated by a passenger
while at the airport (i.e. electric walkways to move passengers, vehicles to move
luggage, air conditioning, etc).

![ISO 14083 defined user journey (car to airport, in airport (blue), flight (green), in airport (blue), train from airport)](images/image6.png)

Following Airport Carbon Accreditation (ACA)'s
[2026 annual report](https://www.airportcarbonaccreditation.org/wp-content/uploads/2026/11/Airport-Carbon-Accreditation-Annual-Report-Year-17_.pdf)
(page 22), we suggest adding the global average value of 1.47 kg of CO₂e per
passenger for every airport visited to the total flight emissions
calculated.[^7]

## Flight emissions label

The [Flight Emissions Label (FEL)](https://www.flightemissions.eu/) empowers
passengers to make informed decisions by providing clear and trusted information
about their carbon emissions, in accordance with Article 14 of the
[ReFuelEU Aviation Regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32023R2405).
It relies on real data from past flight performance to label flights in the
future. The Flight Emissions Label (FEL) is calculated using aircraft operators
data such as fuel purchases and consumption, aircraft seating configurations and
cargo. This data is verified, and [EASA](https://www.easa.europa.eu/en/light)
processes it to estimate the emissions in accordance with the EN ISO 14083:2023
standard.

TIM users can easily access FEL via the TIM distribution network due to the
interoperability of the two methodologies. For flights with FEL issued, these
labels replace TIM estimates and are clearly marked as "EASA" to indicate the
source.

Please refer to [www.flightemissions.eu](https://www.flightemissions.eu) for
more information about The Flight Emissions Label (FEL) and display guidelines.

## Legal base for model data sharing

The emission estimate data are available via API under the
[Creative Commons Attribution-ShareAlike CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
open source license
([legal code](https://creativecommons.org/licenses/by-sa/4.0/legalcode)).

## API access

Developer documentation is available on the Google Developers site for the
[Travel Impact Model API](https://developers.google.com/travel/impact-model).

For non-developers, access to the Travel Impact Model API is also available
via the [Google Sheets Add-on](https://workspace.google.com/marketplace/app/flight_emissions_for_sheets/655425728274).

## Versioning

The model will be developed further over time, e.g. with improved load factors
methodology or more fine grained seat area ratios calculation. New versions will
be published.

A full model version will have four components: **MAJOR.MINOR.PATCH.DATE**, e.g.
1.3.1.20230101. The four tiers of change tracking are handled differently:

*   **Major versions**: Changes to the model that would break existing client
    implementations if not addressed (e.g. changes in data types or schema) or
    major methodology changes (e.g. adding new data sources to the model that
    lead to major output changes). We expect these to be infrequent but they
    need to be managed with special care.
*   **Minor versions**: Changes to the model that, while being consistent across
    schema versions, change the model parameters or implementation.
*   **Patch versions**: Implementation changes meant to address bugs or
    inaccuracies in the model implementation.
*   **Dated versions**: Model datasets are recreated with refreshed input data
    but no change to the algorithms regularly.

## Changelog

### 4.0.0

Updates to passenger load factors, switching to fuel burn correction factors,
adding support for short-lived climate pollutants (NOₓ, SOₓ, H₂O, and nvPM) and
sustainable aviation fuel (SAF), and updating the airport emissions value.

### 3.0.2

Updates mapped ICAO codes for 8 aircraft variants (31N, 338, 342, 7M1, 7M7, 74H,
77L, and CRK) to use EEA 2023 models.

### 3.0.1

Corrects the mapped ICAO code from B732 to B737 for the 73R variant.

### 3.0.0

Added support for EASA label attribution, contrails impact, and ISO 14083
related documentation updates.

### 2.0.2

Updates mapped ICAO codes for 8 aircraft variants (31N, 338, 342, 7M1, 7M7, 74H,
77L, and CRK) to use EEA 2023 models.

### 2.0.1

Corrects the mapped ICAO code from B732 to B737 for the 73R variant.

### 2.0.0

Updating base model data to EEA 2023, adding support for cargo mass fraction,
and introducing distance adjustment.

### 1.10.1

Corrects the mapped ICAO code from B732 to B737 for the 73R variant.

### 1.10.0

Migrating data sources for aircraft performance for some aircraft models.

### 1.9.1

Expanding T-100 coverage to include US territories. See
[section on load factors](#factors-details) for information on the T-100
dataset.

### 1.9.0

Adding carrier-level passenger load factors from
[ch-aviation](https://www.ch-aviation.com/) for flights that are not already
covered by the T-100 dataset from the
[US Department of Transportation Bureau of Transportation Statistics](https://www.bts.gov/airline-data-downloads).
Also adjusting the load factors outlier exclusion criteria from 20% to 10%
deviation from average load factor since 2017, resulting in removing March
2020–February 2022 (inclusive) (previously March 2020–February 2021). See the
[section on load factors](#factors-details) for more details.

### 1.8.0

Adding Well-to-Tank (WTT) and Tank-to-Wake (TTW) emissions break-downs to all
flight emissions. Updating the jet fuel combustion to CO₂ conversion
factor from the minimum value of 3.1672 to the value of 3.1894 (using Lower
Heating Value from ISO 14083 and CORSIA Carbon Intensity value), and using the
CORSIA Life Cycle Assessment methodology to implement a WTT CO₂e
emissions factor 0.6465. Reference:
[ISO](https://www.iso.org/standard/78864.html),
[CORSIA](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf).

### 1.7.0

Updating the jet fuel combustion to CO₂ conversion factor from 3.15
based on the EEA methodology to 3.1672 to align with the
[CORSIA methodology's](https://www.icao.int/sites/default/files/environmental-protection/CORSIA/Documents/SCS-Evaluation/CORSIA_Supporting_Document_CORSIA-Eligible-Fuels_LCA_Methodology_V6.pdf)
recommended factor.

### 1.6.0

Adding carrier and route specific passenger load factors for flights from, to,
and within the U.S., taking seasonality patterns into account. We are using data
from the
[U.S. Department of Transportation Bureau of Transportation Statistics](https://www.bts.gov/).
For more details, see the [section on load factors](#factors-details).

### 1.5.1

Adding a fleet-level source for seating configuration data. For airlines that
don't file seating configuration information in flight schedules but use the
same seating configuration for all their aircraft of a certain model, a fall
back to the "Seats (Equipment Configuration) File" provided by OAG is performed.

### 1.5.0

Following recent discussions with academic and industry partners, we are
adjusting the TIM to focus on CO₂ emissions. While we strongly
believe in including non-CO₂ effects in the model long-term, the
details of how and when to include these factors requires more input from our
stakeholders as part of a governance model that's in development. With this
change, we are provisionally removing contrails effects from our CO₂e
estimates but will keep the labeling as “CO₂e” in the model to ensure
future compatibility.

We believe CO₂e factors are critical to include in the model, given
the emphasis on them in the IPCC's AR6 report. We want to make sure that when we
do incorporate them into the model, we have a strong plan to account for time of
day and regional variations in contrails' warming impact. We are committed to
providing consumers the most accurate information as they make informed choices
about their travel options.

We continue to invest into research and collaborate with leading scientists,
NGOs, and partners to better incorporate contrails and other non-GHG impact into
our model, and we look forward to sharing updates at a later date.

### 1.4.0

Initial public version of the Travel Impact Model.

## Limitations

The model described in this document produces estimates of GHG and SLCP
emissions.
Emission estimates aim to be representative of what the typical emissions for a
flight matching the model inputs would be. Estimates might differ from actual
emissions based on a number of factors. All calculation results use the TIM
model and no default GHG emissions intensities are used as fallbacks. The TIM
does not use country-specific GHG emissions factors and therefore, it is not
recommended for official reporting purposes in those locations where country
specific factors are mandated.

**Aircraft types:** The emissions model accounts for the equipment type as
published in the flight schedules. The majority of aircraft types in use are
covered. See [Appendix A](#appendix-a-aircraft-type-support) for a list of
supported aircraft types.

Some aircraft types are supported by falling back to a related model thought to
have comparable emissions. See
[Flight level emission estimates](#flight-level-emission-estimates) for more
details.

If no reasonable approximation is available for a given aircraft, the model will
not produce estimates for it.

**Engine information:** Beyond the aircraft type, there are other aircraft
characteristics that can have an effect on the flight emissions (e.g. engine
type, engine age, etc.) that are not currently included when computing emission
estimates.

**Fuel type:** The emissions model assumes that flights operate on conventional
jet fuel unless they depart from an airport covered by an applied SAF mandate.
SAF is accounted for only on flights departing airports covered by an applied
mandate (see [Sustainable aviation fuel](#sustainable-aviation-fuel-saf)).
Voluntary SAF and airline-specific SAF use are not included.

**Seat configurations:** If there are no seat configurations individual numbers
for a flight available from published flight schedules, or if they are
incorrectly formatted or implausible, aircraft specific medians derived from the
overall dataset are employed.

**Contrail-induced cirrus clouds:** In regions of high humidity, water vapor in
the air condenses around particles of soot from an aircraft’s exhaust and
freezes. This forms cloud-like trails of condensation, or contrails for short.
Most contrails dissipate quickly, but for a small fraction of flights,
atmospheric conditions align to produce contrails that persist and spread out,
trapping heat in the atmosphere.

**Empty flights:** ISO 14083 defines empty flights as any additional flights
with no passengers and no cargo that are required to happen in order to operate
a passenger flight (i.e. repositioning flights, maintenance flights, etc). It
requires that the GHG emissions for a flight include any empty flights
required for that flight to operate. At present, we are unable to support empty
flights due to lack of data available.

**Sustainable Aviation Fuel:** It is known that SAF uptake affects SLCP
emissions, and these inter-effects are not modeled.

## Data quality

See
[technical brief](https://travelimpactmodel.org/static/media/tim_model_selection.pdf)
on TIM base model selection.

## Assurance

In August 2026, the Travel Impact Model obtained independent ISAE 3000 assurance
on its IT and data controls. The assurance report is available upon request via
our
[contact form](https://support.google.com/travel/contact/tim?pcff=category:travel_impact_model_\(TIM\)_specifications).

## How to cite TIM in publications

You are welcome to use the Travel Impact Model (TIM) in your publications. When
referencing the TIM, please cite it as in the following example:

> Google. (2022, April). *Travel Impact Model (TIM)* (Version A.B.C.YYYYMMDD)
> [Computer software]. Retrieved September 28, 2024 via API,
> https://github.com/google/travel-impact-model

The TIM is a dynamic model that is regularly updated with new data and
methodologies. To ensure that others can access the same data and calculations
you used, it is essential to include the version number and retrieval date in
your citation.

**BibTeX example:**

```bibtex
@misc{google_tim_2022,
  institution = {Google},
  title = {Travel Impact Model (TIM)},
  year = {2022},
  month = {April},
  note = {Version A.B.C.YYYYMMDD. Retrieved September 28, 2024},
  url = {https://github.com/google/travel-impact-model}
}
```

If you access the TIM programmatically through the [API](#api-access), please
mention this in your citation as well.

## Contact

We welcome feedback and enquiries. Please get in touch using this
[form](https://support.google.com/travel/contact/tim?pcff=category:travel_impact_model_\(TIM\)_specifications).

## Glossary

**CCD:** The flight phases *Climb*, *Cruise*, *and* *Descent* occur above a
flight altitude of 3,000 feet.

**CO₂**: Carbon dioxide is the most significant long-lived greenhouse
gas in Earth's atmosphere. Since the Industrial Revolution anthropogenic
emissions – primarily from use of fossil fuels and deforestation – have rapidly
increased its concentration in the atmosphere, leading to global warming.

**CO₂e**: CO₂e is short for CO₂ equivalent, and
is a metric measure used to compare the emissions from various greenhouse gases
on the basis of their global-warming potential (GWP), by converting amounts of
other gases to the equivalent amount of carbon dioxide with the same global
warming potential
([source](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Carbon_dioxide_equivalent)).
In the TIM, the same conversion is also applied to short-lived climate
pollutants (SLCPs), so that their warming or cooling effect can be expressed in
CO₂e (see
[Short-lived climate pollutants (SLCPs)](#short-lived-climate-pollutants-slcps)).

**Contrail-induced cirrus clouds**: Cirrus clouds are atmospheric clouds that
look like thin strands. There are natural cirrus clouds, and also contrail
induced cirrus clouds that under certain conditions occur as the result of a
contrail formation from aircraft engine exhaust.

**CORSIA**: Carbon Offsetting and Reduction Scheme for International Aviation, a
carbon offset and reduction scheme to curb the aviation impact on climate change
developed by the International Civil Aviation Organization.

**Effective Radiative Forcing (ERF):** Radiative forcing effects can create
rapid responses in the troposphere, which can either enhance or reduce the flux
over time, and makes RF a difficult proxy for calculating long-term climate
effects. ERF attempts to capture long-term climate forcing, and represents the
change in net radiative flux after allowing for short-term responses in
atmospheric temperatures, water vapor and clouds.

**European Environment Agency (EEA):** An agency of the European Union whose
task is to provide sound, independent information on the environment.

**Google's Travel Sustainability team**: A team at Google focusing on travel
sustainability, based in Zurich (Switzerland) and Cambridge (U.S.), with the
goal to enable users to make more sustainable travel choices.

**Great-circle Distance:** Defined as the shortest distance between two points
on the surface of a sphere when measured along the surface of the sphere.

**ICAO:** The International Civil Aviation Organization, a specialized agency of
the United Nations.

**ISAE 3000**: An international standard (International Standard on Assurance
Engagements 3000) for assurance engagements other than audits or reviews of
historical financial information, published by the International Auditing and
Assurance Standards Board (IAASB).

**ISO 14083**: The international standard that establishes a common methodology
for the quantification and reporting of greenhouse gas (GHG) emissions arising
from the operation of transport chains of passengers and freight
([source](https://www.iso.org/standard/78864.html)), published by the
International Organization for Standardization (ISO).

**LTO:** The flight phases *Take Off and Landing* occur below a flight altitude
of 3000 feet at the beginning and the end of a flight. They include the
following phases: taxi-out, taxi-in (idle), take-off, climb-out, approach and
landing.

**Radiative Forcing (RF):** Radiative Forcing is the instantaneous difference in
radiative energy flux stemming from a climate perturbation, measured at the top
of the atmosphere.

**Short-lived Climate Pollutants (SLCPs):** Pollutants that stay in the
atmosphere for a short time (e.g. weeks) in comparison to Long Lived Climate
Pollutants such as CO₂ that stay in the atmosphere for hundreds of
years. In the TIM, SLCPs are nitrogen oxides (NOₓ), sulfur oxides (SOₓ), water
vapor (H₂O), and non-volatile particulate matter (nvPM).

**Sustainable Aviation Fuel (SAF):** Aviation fuel produced from non-fossil
feedstocks (e.g. waste oils, biomass, or hydrogen combined with captured CO₂)
that can be blended with conventional jet fuel and has lower life cycle GHG
emissions. Exact eligibility criteria — such as minimum life cycle GHG reduction
thresholds and allowed feedstocks — vary by mandate and regulatory framework.

**Tank-to-Wake
(TTW):** Emissions produced by burning jet fuel during takeoff, flight, and
landing of an aircraft.

**TIM:** The Travel Impact Model described in this document.

**Well-to-Tank
(WTT):** Emissions generated during the production, processing, handling, and
delivery of jet fuel.

**Well-to-Wake
(WTW):** The sum of Well-to-Tank (WTT) and Tank-to-Wake (TTW) emissions.

## Appendix

### Appendix A: Aircraft type support

Aircraft full name                           | IATA aircraft code | Mapping (ICAO aircraft code) | Support status
-------------------------------------------- | ------------------ | ---------------------------- | --------------
Airbus A220                                  | 220                | BCS3                         | Mapped to least efficient in family
Airbus A220-100                              | 221                | BCS1                         | Direct match in EEA
Airbus A220-300                              | 223                | BCS3                         | Direct match in EEA
Airbus A300-600                              | AB6                | A306                         | Direct match in EEA
Airbus A300B2/B4                             | AB4                | A30B                         | Direct match in EEA
Airbus A310                                  | 310                | A310                         | Direct match in EEA
Airbus A310-300                              | 313                | A310                         | Direct match in EEA
Airbus A318                                  | 318                | A318                         | Direct match in EEA
Airbus A318 (Sharklets)                      | 31A                | A318                         | Supported via winglet/sharklet correction factor
Airbus A318/319/320/321                      | 32S                | A321                         | Mapped to least efficient in family
Airbus A319                                  | 319                | A319                         | Direct match in EEA
Airbus A319neo                               | 31N                | A19N                         | Direct match in EEA
Airbus A319 (Sharklets)                      | 31B                | A319                         | Supported via winglet/sharklet correction factor
Airbus A320                                  | 320                | A320                         | Direct match in EEA
Airbus A320neo                               | 32N                | A20N                         | Direct match in EEA
Airbus A320 (Sharklets)                      | 32A                | A320                         | Supported via winglet/sharklet correction factor
Airbus A321                                  | 321                | A321                         | Direct match in EEA
Airbus A321neo                               | 32Q                | A21N                         | Direct match in EEA
Airbus A321 (Sharklets)                      | 32B                | A321                         | Supported via winglet/sharklet correction factor
Airbus A330                                  | 330                | A332                         | Mapped to least efficient in family
Airbus A330-200                              | 332                | A332                         | Direct match in EEA
Airbus A330-300                              | 333                | A333                         | Direct match in EEA
Airbus A330-800neo                           | 338                | A338                         | Direct match in EEA
Airbus A330-900neo                           | 339                | A339                         | Direct match in EEA
Airbus A340                                  | 340                | A345                         | Mapped to least efficient in family
Airbus A340-200                              | 342                | A342                         | Direct match in EEA
Airbus A340-300                              | 343                | A343                         | Direct match in EEA
Airbus A340-500                              | 345                | A345                         | Direct match in EEA
Airbus A340-600                              | 346                | A346                         | Direct match in EEA
Airbus A350-1000                             | 351                | A35K                         | Direct match in EEA
Airbus A350                                  | 350                | A35K                         | Mapped to least efficient in family
Airbus A350-900                              | 359                | A359                         | Direct match in EEA
Airbus A380                                  | 380                | A388                         | Mapped to least efficient in family
Airbus A380-800                              | 388                | A388                         | Direct match in EEA
Antonov An-140                               | A40                | A140                         | Direct match in EEA
Antonov AN148-100                            | A81                | A148                         | Direct match in EEA
Antonov An-24                                | AN4                | AN24                         | Direct match in EEA
Antonov An-26/30/32                          | AN6                | AN26                         | Mapped to least efficient in family
Antonov An-26                                | A26                | AN26                         | Direct match in EEA
Antonov An-32                                | A32                | AN32                         | Direct match in EEA
ATR42/ATR72                                  | ATR                | AT72                         | Mapped to least efficient in family
ATR 42-300                                   | AT4                | AT43                         | Direct match in EEA
ATR 42-500                                   | AT5                | AT45                         | Direct match in EEA
ATR 72                                       | AT7                | AT72                         | Direct match in EEA
Avro RJ100                                   | AR1                | RJ1H                         | Direct match in EEA
Avro RJ85                                    | AR8                | RJ85                         | Direct match in EEA
Beechcraft 1900 Airliner                     | BE1                | B190                         | Mapped to least efficient in family
Beechcraft 1900D Airliner                    | BEH                | B190                         | Direct match in EEA
Boeing 717-200                               | 717                | B712                         | Direct match in EEA
Boeing 727-100                               | 721                | B721                         | Direct match in EEA
Boeing 737                                   | 737                | B734                         | Mapped to least efficient in family
Boeing 737                                   | 73M                | B732                         | Direct match in EEA
Boeing 737-200                               | 732                | B732                         | Direct match in EEA
Boeing 737-200                               | 73L                | B732                         | Direct match in EEA
Boeing 737-300                               | 733                | B733                         | Direct match in EEA
Boeing 737-300                               | 73N                | B733                         | Direct match in EEA
Boeing 737-300 (Winglets)                    | 73C                | B733                         | Supported via winglet/sharklet correction factor
Boeing 737-400                               | 734                | B734                         | Direct match in EEA
Boeing 737-400                               | 73Q                | B734                         | Direct match in EEA
Boeing 737-500                               | 735                | B735                         | Direct match in EEA
Boeing 737-500 (Winglets)                    | 73E                | B735                         | Supported via winglet/sharklet correction factor
Boeing 737-600                               | 736                | B736                         | Direct match in EEA
Boeing 737-700                               | 73G                | B737                         | Direct match in EEA
Boeing 737-700                               | 73R                | B737                         | Direct match in EEA
Boeing 737-700 (Scimitar Winglets)           | 7S7                | B737                         | Supported via winglet/sharklet correction factor
Boeing 737-700 (Winglets)                    | 73W                | B737                         | Supported via winglet/sharklet correction factor
Boeing 737-800                               | 738                | B738                         | Direct match in EEA
Boeing 737-800 (Scimitar Winglets)           | 7S8                | B738                         | Supported via winglet/sharklet correction factor
Boeing 737-800 (Winglets)                    | 73H                | B738                         | Supported via winglet/sharklet correction factor
Boeing 737-900                               | 739                | B739                         | Direct match in EEA
Boeing 737-900 (Winglets)                    | 73J                | B739                         | Supported via winglet/sharklet correction factor
Boeing 737MAX 7                              | 7M7                | B38M                         | Mapped to least efficient in family
Boeing 737MAX 8                              | 7M8                | B38M                         | Direct match in EEA
Boeing 737MAX 9                              | 7M9                | B39M                         | Direct match in EEA
Boeing 737MAX 10                             | 7M1                | B39M                         | Mapped onto older model
Boeing 747-300/747-100/200 SUD               | 743                | B744                         | Mapped to least efficient in family
Boeing 747                                   | 747                | B744                         | Mapped to least efficient in family
Boeing 747-400                               | 744                | B744                         | Direct match in EEA
Boeing 747-400                               | 74E                | B744                         | Direct match in EEA
Boeing 747-8                                 | 74H                | B748                         | Direct match in EEA
Boeing 757                                   | 757                | B753                         | Mapped to least efficient in family
Boeing 757-200                               | 752                | B752                         | Direct match in EEA
Boeing 757-200 (Winglets)                    | 75W                | B752                         | Supported via winglet/sharklet correction factor
Boeing 757-300                               | 753                | B753                         | Direct match in EEA
Boeing 757-300 (Winglets)                    | 75T                | B753                         | Supported via winglet/sharklet correction factor
Boeing 767                                   | 767                | B764                         | Mapped to least efficient in family
Boeing 767-200                               | 762                | B762                         | Direct match in EEA
Boeing 767-300                               | 763                | B763                         | Direct match in EEA
Boeing 767-300 (Winglets)                    | 76W                | B763                         | Supported via winglet/sharklet correction factor
Boeing 767-400                               | 764                | B764                         | Direct match in EEA
Boeing 777                                   | 777                | B773                         | Mapped to least efficient in family
Boeing 777-200/200ER                         | 772                | B772                         | Direct match in EEA
Boeing 777-200LR                             | 77L                | B77L                         | Direct match in EEA
Boeing 777-300                               | 773                | B773                         | Direct match in EEA
Boeing 777-300ER                             | 77W                | B77W                         | Direct match in EEA
Boeing 787                                   | 787                | B789                         | Mapped to least efficient in family
Boeing 787-8                                 | 788                | B788                         | Direct match in EEA
Boeing 787-9                                 | 789                | B789                         | Direct match in EEA
Boeing 787-10                                | 781                | B78X                         | Direct match in EEA
Boeing (Douglas) MD-82                       | M82                | MD82                         | Direct match in EEA
Boeing (Douglas) MD-83                       | M83                | MD83                         | Direct match in EEA
Boeing (Douglas) MD-90                       | M90                | MD90                         | Direct match in EEA
Bombardier Challenger 300                    | CL3                | CL30                         | Direct match in EEA
Bombardier Regional Jet 550                  | CR5                | CRJ7                         | Mapped to least efficient in family
British Aerospace 146                        | 146                | B463                         | Mapped to least efficient in family
British Aerospace 146-100                    | 141                | B461                         | Direct match in EEA
British Aerospace 146-200                    | 142                | B462                         | Direct match in EEA
British Aerospace 146-300                    | 143                | B463                         | Direct match in EEA
British Aerospace Jetstream                  | JST                | JS41                         | Mapped to least efficient in family
British Aerospace Jetstream 31               | J31                | JS31                         | Direct match in EEA
British Aerospace Jetstream 32               | J32                | JS32                         | Direct match in EEA
British Aerospace Jetstream 41               | J41                | JS41                         | Direct match in EEA
Britten-Norman BN-2A/BN-2B Islander          | BNI                | BN2P                         | Direct match in EEA
Canadair Regional Jet                        | CRJ                | CRJ9                         | Mapped to least efficient in family
Canadair Regional Jet 100                    | CR1                | CRJ1                         | Direct match in EEA
Canadair Regional Jet 200                    | CR2                | CRJ2                         | Direct match in EEA
Canadair Regional Jet 700                    | CR7                | CRJ7                         | Direct match in EEA
Canadair Regional Jet 900                    | CR9                | CRJ9                         | Direct match in EEA
Canadair Regional Jet 1000                   | CRK                | CRJX                         | Direct match in EEA
Cessna 208B Caravan                          | CNF                | C208                         | Direct match in EEA
Cessna Citation                              | CNJ                | C500                         | Direct match in EEA
Cessna Light Aircraft.                       | CNA                | C208                         | Direct match in EEA
Cessna Light Aircraft (Single piston engine) | CN1                | C208                         | Direct match in EEA
Cessna Light Aircraft (Twin piston engines)  | CN2                | C208                         | Direct match in EEA
Cessna Light Aircraft (Single Turboprop)     | CNC                | C208                         | Direct match in EEA
Cessna Light Aircraft (Twin Turboprop)       | CNT                | C208                         | Direct match in EEA
De Havilland-Bombardier DHC2 Beaver          | DHP                | DHC2                         | Direct match in EEA
De Havilland-Bombardier DHC6 Twin Otter      | DHT                | DHC6                         | Direct match in EEA
De Havilland-Bombardier DHC7 Dash 7          | DH7                | DHC7                         | Direct match in EEA
De Havilland-Bombardier DHC8 Dash 8          | DH8                | DH8D                         | Mapped to least efficient in family
De Havilland-Bombardier DHC8-100 Dash 8/8Q   | DH1                | DH8A                         | Direct match in EEA
De Havilland-Bombardier DHC8-200 Dash 8/8Q   | DH2                | DH8B                         | Direct match in EEA
De Havilland-Bombardier DHC8-300 Dash 8/8Q   | DH3                | DH8C                         | Direct match in EEA
De Havilland-Bombardier DHC8-400 Dash 8/8Q   | DH4                | DH8D                         | Direct match in EEA
Embraer 110 Bandeirante                      | EMB                | E110                         | Direct match in EEA
Embraer 120 Brasilia                         | EM2                | E120                         | Direct match in EEA
Embraer 170                                  | E70                | E170                         | Direct match in EEA
Embraer 170/195                              | EMJ                | E190                         | Mapped to least efficient in family
Embraer 175                                  | E75                | E75S                         | Direct match in EEA
Embraer 175 (Enhanced Winglets)              | E7W                | E75L                         | Direct match in EEA
Embraer 190                                  | E90                | E190                         | Direct match in EEA
Embraer 190 E2                               | 290                | E290                         | Direct match in EEA
Embraer 195                                  | E95                | E195                         | Direct match in EEA
Embraer 195 E2                               | 295                | E295                         | Direct match in EEA
Embraer RJ 135/140/145                       | ERJ                | E145                         | Mapped to least efficient in family
Embraer RJ135                                | ER3                | E135                         | Direct match in EEA
Embraer RJ140                                | ERD                | E145                         | Direct match in EEA
Embraer RJ145                                | ER4                | E145                         | Direct match in EEA
Fairchild Dornier 228                        | D28                | D228                         | Direct match in EEA
Fairchild Dornier 328JET                     | FRJ                | J328                         | Direct match in EEA
Fairchild SA26/SA226/SA227 Merlin/Metro      | SWM                | SW4                          | Mapped to least efficient in family
Fokker 50                                    | F50                | F50                          | Direct match in EEA
Fokker 70                                    | F70                | F70                          | Direct match in EEA
Fokker 100                                   | 100                | F100                         | Direct match in EEA
Ilyushin Il-76                               | IL7                | IL76                         | Direct match in EEA
Ilyushin Il-96                               | IL9                | IL96                         | Direct match in EEA
Let 410                                      | L4T                | L410                         | Direct match in EEA
Pilatus PC-12                                | PL2                | PC12                         | Direct match in EEA
Saab 2000                                    | S20                | SB20                         | Direct match in EEA
Saab 340B                                    | SFB                | SF34                         | Direct match in EEA
Saab 340                                     | SF3                | SF34                         | Mapped to least efficient in family
Sukhoi Superjet 100-95                       | SU9                | SU95                         | Direct match in EEA
Tecnam P2012 Traveller                       | T12                | P212                         | Direct match in EEA

### Appendix B: Term mapping table

TIM terminology        | ISO terminology
---------------------- | -------------------------------------------------------------------------------------------------------------------------------
Actual emissions       | Primary data as defined in 7.2.3 in ISO 14083 documentation
Airport                | Hub operation categories (HOC), specifically a location where passengers are transferred from one mode of transport to another
Airport emissions      | HOC's GHG emissions
Belly cargo            | Freight transportation
Cargo                  | Freight
Empty flight           | Empty trip
Flight                 | Transportation chain element (TCE), specifically a single aircraft transporting a group of passengers and potentially freight
Flight emissions       | TCE's GHG emissions
Tank-to-Wake (TTW) excluding SLCPs | G<sub>vo,TCE</sub>
Travel journey         | Transportation chain
Type of flight         | Transport operation category (TOC)
Well-to-Tank (WTT)     | G<sub>vep,TCE</sub>
Well-to-Wake (WTW) excluding SLCPs | G<sub>TCE</sub>

### Appendix C: Reporting details for passenger transport

This table shows the reporting details in the TIM as defined in ISO 14083 Table
2.

Reporting elements                     | Description
-------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Identification of the services covered | All transport chain elements related to passenger transport by airplane for the next 11 months and the average airport emissions per passenger
Overall results on GHG emissions       | Total emissions of an air transport chain per passenger is sum of all airport hub GHG emissions plus all flight GHG emissions for each passenger in that transport chain <br><br>(e.g. If the transport chain is a non-direct flight from ZRH-BOS with a stop in LHR, the transport chain's GHG emissions will include the sum of airports' GHG emissions in ZRH, LHR, BOS and the flights GHG emissions for ZRH-LHR and LHR-BOS.)
Transport activity                     | Sum of flight GHG emissions<br><br>The GHG emissions are Well-to-Wake (WTW) emissions that are the sum of the Well-to-Tank (WTT), the emissions of the production, processing and delivery of the fuel used, and Tank-to-Wake (TTW), the emissions created by the flight itself.<br><br>The CORSIA methodology includes emissions for CO₂, CH₄ and N₂O in its carbon intensity factor. Other Kyoto gases are not included. Applied government SAF mandates are reflected in the WTT and TTW carbon intensities for covered departures.<br><br>The TIM total CO₂e value additionally includes short-lived climate pollutants (NOₓ, SOₓ, H₂O, and nvPM), converted to CO₂e using 100-year Global Warming Potentials (GWP₁₀₀). These are not counted as GHGs under ISO 14083 (Section 3.2.5) and are provided as a separate SLCP breakdown. For results in accordance with ISO 14083, use WTW emissions excluding the SLCP component:<br><br>GHG-only WTW CO₂e = total WTW CO₂e − SLCP CO₂e<br><br>Contrail-induced cirrus warming is not included in the TIM CO₂e value (ISO 14083 Section 13.4.2) and is communicated separately as a relative impact level.
Transport activity distance            | For flight GHG emissions, uses the great-circle distance and applies the fuel burn correction factor to LTO and CCD emissions
Hub activity                           | Sum of all airport emissions<br><br>The airport emissions can be calculated as 1.47 kg CO₂e * number of airport hubs visited.
Additional information                 | Additional information can be found in https://github.com/google/travel-impact-model and https://travelimpactmodel.org/governance

### Appendix D: Model parameters

This table shows the TIM's model type as defined in ISO 14083 Table
3.

Model Type     | Yes/No
-------------- | ------
Energy based   | No
Activity based | Yes

This table shows the input parameters into the TIM as defined in ISO 14083 Table
3.

Parameter                            | Included? | Additional information
------------------------------------ | --------- | -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**Aircraft Characteristics**         |           |
Aircraft type                        | Yes       | **Primary:** Uses the specific aircraft model operating this flight from flight schedules data<br><br>**Modeled:** Uses fallback as described in Appendix A
Engine age                           | No        |
Engine type                          | Yes       | **Default value:** Uses the base EEA model for most common engine types for a given aircraft operated in Europe
Fuel type                            | Yes       | **Modeled:** Conventional jet fuel mixed with sustainable aviation fuel. The percentage of sustainable aviation fuel used is derived from official government reports for flights departing from airports covered by a TIM-applied mandate.<br><br>**Default value:** conventional jet fuel (CORSIA 89 gCO₂e/MJ).
Seating configuration                | Yes       | **Primary:** Uses the actual configuration for the aircraft model<br><br>**Modeled:** Uses OAG fleet data, matching a unique config for the carrier and aircraft<br><br>**Default Value:** Uses the typical configuration across all carriers
**Journey Characteristics**          |           |
Airport locations                    | Yes       | **Primary:** Uses exact longitude/latitude of the airport location
Aircraft energy consumption profile  | Yes       | **Modeled:** Uses aircraft's EEA estimated fuel burn and SLCP (NOₓ, SOₓ, H₂O) emission factors, ICAO EEDB/MEEM2/FOCA nvPM emission factors, and CORSIA or mandate-adjusted SAF lifecycle carbon intensity factors
Cross or tail wind                   | Yes       | **Modeled:** Accounted for via route-based, country-based, and global fuel burn correction factors derived from GAIA (ADS-B telemetry and ECMWF ERA5 weather data)
Route taken                          | Yes       | **Modeled:** Uses the calculated GCD with either route-based or country-based fuel burn correction factor<br><br>**Default value:** Uses the global fuel burn correction factor
**Operational**                      |           |
Cargo carried                        | Yes       | **Modeled:** Uses modeled historical trends of a route's cargo mass fraction and aircraft type, or aircraft type and distance, which is divided by total payload, to apportion emissions between cargo and passenger
Empty trips                          | No        |
Load factor                          | Yes       | **Modeled:** Uses actual load factor data aggregated over 6 years for apportioning passenger data<br><br>**Default value:** Uses a long-term load factor data average for passenger data

[^1]: This figure is based on Figure 2 on page ix in ISO 14083 (2023).
[^2]: This figure uses icons from the following libraries, [Google Material Design Icons](https://github.com/google/material-design-icons) and [Material Design Icons](https://github.com/Templarian/MaterialDesign). All icons are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
[^3]: This figure is based on Figure 6 on page 23 in ISO 14083 (2023).
[^4]: This figure uses icons from the following libraries, [Google Material Design Icons](https://github.com/google/material-design-icons) and [Vaadin Icons](https://github.com/vaadin/vaadin-icons). All icons are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
[^5]: The Travel Impact Model is specifically an activity-based model as defined in ISO 14083 Annex M.
[^6]: The Travel Impact Model uses the global standard CORSIA emissions conversion factor of 3.8359 which is more recent (2022) compared to ISO 14083's factor of 3.645.
[^7]: The ACA's 2026 annual report includes regional airport emissions data as well. There is some variation between airports, across years and some regional data values are higher than 1.47 kg per passenger. We chose to recommend the 1.47 kg average value to remain conservative with our estimate.