Compat API provides a time-based activation system called Specials. A special is identified by a string ID and evaluated against built-in calendar rules. If a special is active, Compat API may enable:
* data pack subtrees
* compat code
* module-specific logic
* loot modifiers
All checks are automatic and centralized.

# 1. Supported Special Categories
Compat API supports four special categories:
* Holidays
* Seasons
* Zodiac (tropical)
* Year-based rules
Special IDs are normalized (lowercase, / separators) and may be referenced using path or dot notation.

# 2. Holidays
## Prefix

`holidays/<id>`

## Supported Holidays

* `new_year` - New Year period

Active from December 31 to January 28

* `christmas` - Christmas

Active from December 24 to December 31

* `halloween` - Halloween

Active from October 25 to November 3

* `valentines_day` - Valentine’s Day

Active on February 13–14

* `labor_day` - Labor Day

Active from May 1 to May 3

* `womens_day` - International Women’s Day

Active from March 7 to March 9

* `april_fools` - April Fools’ Day

Active on April 1

* `earth_day` - Earth Day

Active on April 22

* `thanksgiving_day` - US Thanksgiving

Active on the 4th Thursday of November

* `easter` - Easter (Gregorian calendar)

Active from 1 day before to 6 days after Easter

* `birthday` - User-defined birthday

Active on the exact configured date

* `lunar_new_year` - Lunar New Year

Active from 1 day before to 6 days after

* `ramadan` - Ramadan

Active for approximately 29 days

* `eid_al_adha` - Eid al-Adha

Active one day before and one day after

* `diwali` - Diwali (approximate date)

Active one day before and one day after

* `vesak` - Vesak (UN definition)

Active on May 12

* `oktoberfest` - Oktoberfest

Active from mid-September to early October

# 3. Independence Day
## Format

`holidays/independence_day.<country_code>`

## Example:

`holidays/independence_day/de`

**Window: ±1 day around the national date.**

## Supported country codes include (90+):

```
us, ca, mx, br, ar, cl, co, pe, ve, ec, bo, py, uy, gt, hn, sv, ni, cr, pa, do, cu, jm, gb, ie, fr, de, it, es, pt, nl, be, ch, at, se, no, fi, dk, is, pl, ua, cz, sk, hu, ro, bg, rs, hr, si, ba, me, mk, al, gr, cy, lt, lv, ee, tr, il, sa, ae, qa, kw, om, jo, lb, eg, ma, dz, tn, ng, gh, ke, et, tz, ug, cm, ci, sn, za, jp, kr, cn, tw, in, pk, bd, lk, np, id, ph, vn, th, my, sg, au, nz
```

# 4. Seasons
## Prefix

`seasons/<id>`

Supported Seasons
* `winter` - December to February
* `spring` - March to May
* `summer` - June to August
* `autumn` - September to November

Season checks are month-based and timezone-aware.

# 5. Zodiac (Tropical)
## Prefix

`zodiac/<id>`

## Supported Zodiac Signs
* `aries` - March 21 to April 19
* `taurus` - April 20 to May 20
* `gemini` - May 21 to June 20
* `cancer` - June 21 to July 22
* `leo` - July 23 to August 22
* `virgo` - August 23 to September 22
* `libra` - September 23 to October 22
* `scorpio` - October 23 to November 21
* `sagittarius` - November 22 to December 21
* `capricorn` - December 22 to January 19
* `aquarius` - January 20 to February 18
* `pisces` - February 19 to March 20

Zodiac evaluation uses the tropical zodiac system.

# 6. Year-Based Rules
## Prefix

`year/<mode>/year_<year>`

## Supported Modes
* `including` - Active if the current year is greater than or equal to the specified year
* `only` - Active only during the specified year

## Examples
* `year/including/year_2026` - Active from 2026 onward.
* `year/only/year_2026` - Active only during 2027.

# 7. Special ID Resolution Order
When evaluating a special ID, Compat API attempts the following in order:
1. Holiday
2. Season
3. Zodiac
4. Year-based rule
If none match, the special is treated as inactive.

# 8. Timezone and Birthday (Global Configuration)
Compat API uses a global configuration file shared by all mods using the system.
## Сonfig:

`config/compatapi.toml`

## Fields:
* timezone - defines the timezone used for all date-based special evaluations
* birthday - defines a user birthday used only by `holidays/birthday`
Supported formats: MM-DD or YYYY-MM-DD

The configured timezone is applied to all calendar checks. If not specified, the system falls back to the default server timezone.

# 9. Per-Mod Special Configuration
Each mod that defines or uses specials receives a dedicated special configuration file.
## Сonfig:

`config/compatapi-<modid>-specials.toml`

## Structure:
`[special]`

* `disable_specials` - disables all specials for this mod
* `available_specials` - list of discovered special IDs (informational)
* `force_specials` - special IDs that are always active, ignoring the calendar
* `disabled_specials` - special IDs that are never active

Special evaluation order:
1. Forced specials are always active
2. If specials are globally disabled, no special is active
3. Disabled special IDs are skipped
4. Otherwise, the calendar rule determines activity
This allows predictable behavior and safe overrides without modifying data.

# 10. Special Data Packs and Code: Directory Layout
All special-related data is stored under the following root:

`data/<modid>/special/`

Compat API supports three types of special data roots.

## Target Compatibility Data
Used to enable target-mod integrations during a special period.
### Path:

`data/<modid>/special/<specialId>/compats/<targetModid>/...`

### Example:

`data/compatdelight/special/holidays/christmas/compats/farmersdelight/loot_modifiers/...`

This data is applied only when the special is active and the target mod integration is enabled.

## Module Data
Used to enable or modify a specific module while a special is active.
### Path:

`data/<modid>/special/<specialId>/compat_module/<moduleId>/...`

### Example:

`data/compatdelight/special/seasons/winter/compat_module/winter_foods/recipes/...`

## Mod-Only Data
Used for special content that affects only the owning mod.
### Path:

`data/<modid>/special/<specialId>/<modid>/...`

### Example:

`data/compatdelight/special/holidays/christmas/compatdelight/recipes/...`

All special data roots are discovered automatically. Inactive specials are completely ignored and never loaded.