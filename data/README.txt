Russia's war against Ukraine: open data
https://ukraine.vefgreining.is/data/

Daily figures behind the dashboard at https://ukraine.vefgreining.is/ , rebuilt every time the dashboard updates
(the morning General Staff report is published about 09:00-10:00 Kyiv time and reviewed by hand;
smaller updates follow during the day). Last build: 2026-12-12T06:40:02.012Z. Latest report: 2026-12-12.

FILES
  daily.csv     One row per day from 2022-03-05 to 2026-12-11. Daily values, not running totals.
  daily.json    The same rows as JSON (each row a list in column order), plus these column notes.
  latest.json   The latest report: totals since the invasion, the day's figures, overnight air attack,
                key targets hit, territory, and figures confirmed by name.
  latest.txt    The latest report as plain text.
  ../data.json  The full data file the dashboard itself reads (internal format, may change).

COLUMNS (daily.csv / daily.json)
  date                           Day the figures cover (Kyiv time)
  report_date                    Date of the General Staff morning report that published them (next morning)
  casualties                     Russian personnel casualties (killed and wounded) reported for the day [people; GSUA]
  equipment_total                Total Russian equipment losses for the day (all types below) [items; GSUA]
  drones_uav                     Russian drones (operational-tactical UAVs) destroyed [items; GSUA]
  land_equipment                 Total land-based equipment (tanks, APVs, artillery, MLRS, air defence, vehicles, special equipment, robots) [items; GSUA]
  vehicles                       Unarmored vehicles, including fuel trucks [items; GSUA]
  artillery                      Artillery systems [items; GSUA]
  ground_robots                  Ground robotic systems [items; GSUA]
  special_equipment              Special equipment [items; GSUA]
  armored_vehicles               Armored personnel vehicles [items; GSUA]
  tanks                          Tanks [items; GSUA]
  mlrs                           Multiple launch rocket systems [items; GSUA]
  air_defence                    Air defence systems [items; GSUA]
  cruise_missiles                Cruise missiles destroyed [items; GSUA]
  aircraft                       Aircraft [items; GSUA]
  helicopters                    Helicopters [items; GSUA]
  warships_boats                 Warships and boats [items; GSUA]
  submarines                     Submarines [items; GSUA]
  combat_engagements             Combat engagements on the front line [count; GSUA]
  kamikaze_drones_front          Russian kamikaze drones used at the front [count; GSUA]
  shelling_attacks               Russian shelling attacks [count; GSUA]
  air_strikes                    Russian air strikes [count; GSUA]
  guided_bombs                   Russian guided aerial bombs (KABs/CABs) dropped [count; GSUA]
  mlrs_strikes                   Russian MLRS strikes [count; GSUA]
  ua_air_artillery_strikes       Ukrainian air and artillery strikes on Russian targets [count; GSUA]
  ua_strike_drones               Ukrainian strike drones launched at Russia (DroneBomber estimate, not every night) [count; DroneBomber]
  drones_launched_at_ukraine     Strike and jet drones Russia launched at Ukraine overnight [count; Air Force of Ukraine]
  drone_interception_pct         Share of those drones shot down or suppressed [percent; Air Force of Ukraine]
  missiles_shot_down             Missiles shot down overnight [count; Air Force of Ukraine]
  locations_hit                  Locations hit, or affected by falling debris, overnight [count; Air Force of Ukraine]
  strike_ratio                   Combined strike ratio, Russia to Ukraine (Russian strikes per Ukrainian strike), the day [ratio; derived from GSUA]
  strike_ratio_7day              Same ratio, 7-day average [ratio; derived from GSUA]
  strike_ratio_30day             Same ratio, 30-day average [ratio; derived from GSUA]
  ru_mod_drones_claimed          Ukrainian drones the Russian Ministry of Defence claims it shot down (night + day) [count; Russian MoD (claim)]
  ru_mod_drones_claimed_night    Same claim, overnight part (20:00-08:00 Moscow) [count; Russian MoD (claim)]
  ru_mod_drones_claimed_day      Same claim, daytime part [count; Russian MoD (claim)]
  An empty cell / null means not reported for that day. 0 is used only for a zero the source reported.
  Air Force columns: on days with no Air Force overnight summary (drones_launched_at_ukraine empty, e.g. before
  31 May 2025) the other Air Force columns are empty too.

PENDING OVERNIGHT FIGURES (latest.json)
  overnight_air_attack.status is "reported" once the Air Force of Ukraine overnight summary is in, or "pending"
  while it is not posted yet (it can come hours after the morning report when an attack runs into the day; the
  dashboard re-checks every 30 minutes until 20:00 UTC). While pending, every overnight figure is null, not 0.
  missiles_launched can be null with status "reported": the Air Force often gives only the number shot down
  (see missiles_launched_note).
  Early March 2022 figures were reported irregularly: some days are 0 and others carry several days' losses.

SOURCES
  GSUA: General Staff of the Armed Forces of Ukraine, daily morning report (https://www.facebook.com/GeneralStaff.ua,
        https://t.me/GeneralStaffZSU). Russian casualties are killed and wounded combined, as claimed by Ukraine.
  Air Force of Ukraine: overnight drone and missile attack summary (https://t.me/kpszsu).
  Russian MoD: claims of drones shot down (https://t.me/mod_russia). Claims, not verified.
  DroneBomber: estimates of Ukrainian strike drones launched at Russia.
  DeepState / ISW: territory. Positive = Russian net gain, negative = Ukrainian net gain.
  Mediazona, UALosses, Oryx: deaths and equipment confirmed by name or by photo/video.
  Figures are the sources' own claims; the dashboard reproduces them and does not verify them independently.

LICENCE
  Licence: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Reuse freely, including commercially, with credit to Ragnar Bjartur Guðmundsson / ukraine.vefgreining.is. This covers the compilation; the underlying figures come from the named sources, whose own terms also apply.

HOW TO CITE
  Ragnar Bjartur Guðmundsson, "Russia's War Against Ukraine: Daily Data Dashboard", https://ukraine.vefgreining.is/ ,
  data retrieved <date>. Please name the original source (for example the General Staff of Ukraine) as well.
