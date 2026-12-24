# Football custom files: free sample (20 matches)

These 20 matches show the tables I deliver as **custom files**: every price move before and during the match, opening and
closing prices with their times, corners, snapshots of other bookmakers, team statistics, line-ups, events and minute-by-minute
statistics. All tables join on `Match_ID`.

**The file on sale for Americas Football is a different one**: one row per match, with the opening and closing odds of Pinnacle, Bet365,
Unibet, Betfair and Betsson. Its free sample is in `../opening_closing_sample/`: **[→ Get the opening & closing file on Whop](https://whop.com/oliviersportsdata/americas-football-opening-closing-odds/?utm_source=github&utm_medium=sample_readme&utm_campaign=americas_open_close&utm_content=whop_custom_files)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/diswpw?utm_source=github&utm_medium=sample_readme&utm_campaign=americas_open_close&utm_content=custom_files).

**To order the tables of this folder**, send your list (competitions, seasons, bookmakers, markets) to
contact@oliviersportsdata.com: I confirm the coverage first, then build the file from the same data, with the same checks.

| Match_ID | Code | Season | Stage | Kickoff_UTC (date) | Match | Result |
|---|---|---|---|---|---|---|
| 8112197 | ARG | 2024 | Quarter-finals | 2024-04-21 | River Plate - Boca Juniors | 2-3 |
| 9305011 | ARG | 2025 | Group Stage | 2025-03-03 | Platense - Defensa y Justicia | 0-1 |
| 11103267 | ARG | 2025 | Final | 2025-12-14 | Racing Club - Estudiantes LP | 1-1 · 1-1 aet · 4-5 pens |
| 12322444 | ARG | 2026 | Group Stage | 2026-09-15 | Instituto AC Cordoba - Estudiantes Rio Cuarto | 2-1 |
| 12371604 | BOL | 2026 | Regular Season | 2026-09-12 | Real Potosi - Oriente Petrolero | 2-1 |
| 13053529 | BRA | 2026 | Regular Season | 2026-09-14 | EC Bahia - Remo | 2-1 |
| 11255767 | CHI | 2026 | Regular Season | 2026-09-13 | Colo Colo - Deportes Concepcion | 1-1 |
| 8296447 | COL | 2024 | Final | 2024-06-09 | Atletico Bucaramanga - Independiente Santa Fe | 1-0 |
| 8299369 | COL | 2024 | Final | 2024-06-16 | Independiente Santa Fe - Atletico Bucaramanga | 3-2 · 5-6 pens · agg 3-3 |
| 12099983 | COL | 2026 | Regular Season | 2026-09-26 | Deportivo Pereira - Internacional de Bogota | 0-0 |
| 13090163 | ECU | 2026 | Regular Season | 2026-09-13 | Club Atletico Libertad - Independiente del Valle | 2-3 |
| 11095671 | MEX | 2025/26 | Final | 2025-12-12 | Tigres UANL - Toluca | 1-0 |
| 11096108 | MEX | 2025/26 | Final | 2025-12-15 | Toluca - Tigres UANL | 2-1 · 2-1 aet · 9-8 pens · agg 2-2 |
| 12027338 | MEX | 2026/27 | Regular Season | 2026-09-21 | Pachuca - Tijuana | 2-2 |
| 3426544 | USA | 2021 | Regular Season | 2021-04-17 | CF Montreal - Toronto FC | 4-2 |
| 10862076 | USA | 2025 | Round of 16 | 2025-10-28 | Minnesota United - Seattle Sounders | 0-0 · 3-2 pens |
| 10862385 | USA | 2025 | Round of 16 | 2025-11-04 | Seattle Sounders - Minnesota United | 4-2 |
| 10862382 | USA | 2025 | Round of 16 | 2025-11-08 | Minnesota United - Seattle Sounders | 3-3 · 7-6 pens |
| 11068601 | USA | 2026 | Regular Season | 2026-09-27 | Vancouver Whitecaps - DC United | 3-3 |
| 13101886 | VEN | 2026 | Regular Season | 2026-09-12 | Deportivo La Guaira - UCV | 0-2 |

## Files

| File | Rows here | One row per | Format |
|---|---|---|---|
| Americas_Matches.csv / .xlsx | 20 | match | CSV + XLSX |
| Americas_Opening_Closing_Odds.csv / .xlsx | 20 | match: opening and closing price with its time, per bookmaker and market, corners included | CSV + XLSX |
| Americas_Team_Stats.csv / .xlsx | 40 | match x team | CSV + XLSX |
| Americas_Coverage.csv / .xlsx | 96 | competition x season: what my records hold, in %, up to September 30, 2026 | CSV + XLSX |
| odds_timestamped/Americas_Odds_Timestamped_<CODE>.csv.gz | 78,455 | price update (bookmaker x market x time) | 9 gzip CSV |
| bookmaker_snapshots/Americas_Bookmaker_Snapshots_<CODE>.csv.gz | 1,474 | snapshot of another bookmaker (match x book x market x snapshot) | 9 gzip CSV |
| events/Americas_Events_<CODE>.csv.gz | 998 | match event | 9 gzip CSV |
| lineups/Americas_Lineups_<CODE>.csv.gz | 754 | player in a match squad | 9 gzip CSV |
| minute_stats/Americas_Minute_Stats_<CODE>.csv.gz | 9,172 | statistic x team x minute | 9 gzip CSV |

Load in pandas: `pd.read_csv("Americas_Matches.csv", dtype={"Season": str, "Match_ID": str})`. The `.csv.gz` files are read directly.
Comma-separated, UTF-8 with BOM, "." decimals.

## Corrected on December 24, 2026

- 625 timestamped quotes out of 89,742 are taken out or corrected: old prices sent again during the match, and Bet365 totals listed under a line 0.25 goal off.
- Betfair: until December 17, 2025 the source recorded two price lists one after the other. Only the main one, with the better prices, is kept: 10,853 quotes are taken out, and the closing price is corrected on 5 matches.
- Corrected prices or times: Bet365 closing on 1 match.
- Left empty because the price was too old or contradicted by the other bookmakers: Betfair closing on 1 match.
- 143 snapshots of the other bookmakers out of 1,550 are taken out or corrected: a sign reversed on the handicap, a book whose feed had become unreliable, or a time counted from a wrong kickoff.
- Kickoff of Platense - Defensa y Justicia: the match was played on March 3, 2025 (UTC); the time was wrong at the source.
- Team statistics: 54 values on 5 matches are left empty or corrected: 0-0 and 50-50 written by default when nothing was recorded, or a record that stopped before the end.

## Rules applied to every cell

- **Times** are ISO 8601 UTC with the T and the Z (`2026-09-20T15:30:00Z`), plus a Unix epoch column.
  Excel and LibreOffice keep this form as text: it is never converted into a local date.
- **No cell that a spreadsheet can rewrite.** Scores, minutes and shoot-outs are separate integer columns
  (never "1-0", "90+2" or "73:02"). Formations are digits: `4231` means 4-2-3-1, `442` means 4-4-2
  ("4-4-2" in a cell becomes 04/04/2002 in French Excel). Handicap lines are decimals (`-0.25`, never "0.0,-0.5").
  Seasons are `2016/17` or `2019`. Leading "-", "+", "=" or "@" are removed from names.
- Every cell of every file was audited against these Excel conversion patterns at write time: **0 risky cells**.
- **Empty cell = absent from the source, or not proven.** Nothing is imputed, interpolated or averaged across bookmakers.
- A suspended price ("-") is an empty cell with `Suspended = 1`: kept, not deleted.

## Pre-match, in-play and closing

- A quote is **Pre-match** when it carries no score AND was recorded before the kickoff anchor K. Everything
  else is **In-play**.
- **K** is the scheduled kickoff. When Bet365's live clock (tick time minus its minute, minutes 1 to 15) shows
  that the match started before the scheduled time, K is that start minus 2 minutes. Without a Bet365 live clock,
  K is also bounded by the first quote that carries a score, minus 2 minutes. K is never later than the scheduled
  kickoff, so a delayed kickoff closes the market at the scheduled time.
- **Opening** = first valid pre-match quote, **Closing** = last valid pre-match quote, per bookmaker and market,
  each with its own time. A closing price is never an in-play price.
- The source records a quote when the price changes. A `_Close_Time` hours before kickoff therefore means the
  price did not move after that time, or that the bookmaker stopped quoting the market: the data cannot tell the
  two apart. Compare the `_Close_Time` columns before comparing closing prices across books.
- **Closing prices are compared with the other bookmakers.** One that is too old, or contradicted by them, is left empty
  rather than wrong.
- **Prices that cannot exist are taken out** (wrong margin, impossible line), and so are the old prices that the feed sends
  again during a match.
- **Bet365's full-time total since October 26, 2025**: the feed often gives the same two prices a second time, under a line
  0.25 goal off. The wrong one is taken out when Pinnacle or Betsson prove it at the same moment.

## Other bookmakers: snapshots, not closing prices

`Americas_Bookmaker_Snapshots_<CODE>` adds the bookmakers that are not in the main tables. The records keep only three
snapshots per bookmaker and market (the first price, one around kickoff, the last one): this table delivers the first price
when it is pre-match (`Open`) and the latest snapshot that is still pre-match (`Last_Pre_Match`: no score, no match clock,
taken before the scheduled kickoff). **It is a dated snapshot, not a closing price**: check `Minutes_Before_Kickoff` before
comparing. Handicaps published with the sign reversed and 1X2 prices in the wrong order are put right, or left out when
nothing proves the right order.

## Column dictionary

### Americas_Matches

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Competition_Code` | Country code of the league: ARG, BOL, BRA, CHI, COL, ECU, MEX, USA, VEN. |
| `Confederation / Country / Competition` | CONMEBOL (South America) or CONCACAF (Mexico, USA); the league's country (USA for Major League Soccer, whose clubs come from the USA and Canada); the league's name (top division). |
| `Team_Type / Division` | Club; division level (1 = top flight). |
| `Season` | 2016/17 form for seasons played across two years (Mexico; Argentina up to 2019/20; Bolivia's 2016/17 transition season), stays text in Excel; a single year for seasons played within a calendar year (2019). A season that ran over into the next year keeps its year (Brazil and Chile 2020). |
| `Tournament` | Name of the tournament inside a season when a league plays more than one: Apertura and Clausura (Mexico, Venezuela, Bolivia, Argentina from 2025), Apertura and Finalizacion (Colombia), Copa de la Liga and Liga Profesional (Argentina 2021 to 2024), Copa Diego Maradona (Argentina 2020), Adecuacion (Bolivia, January to June 2017), MLS is Back (USA, July-August 2020). Empty for a season-long championship, and for matches played between the tournaments of a season (season finals between tournament winners, relegation play-offs). |
| `Stage` | Regular Season: the league phase. First Stage / Second Stage: a season played as two league stages (Ecuador up to 2024; Venezuela's annulled first phase of 2020). Group Stage: a first phase in groups or zones. Championship Round / Qualification Round / Relegation Round: a second phase in groups, for the title / for continental places or lower places / against relegation. Semi-final Groups: two groups of four whose winners play the final (Colombia, Venezuela). Play-In: knockout matches that reduce the field to the main bracket (Liga MX play-in; MLS Knockout Round of 2016 to 2018, single-match Round One of 2019 to 2022, play-in and wild-card matches of 2020 and from 2023). Round of 16, Quarter-finals, Semi-finals, Third Place, Final: the title bracket, with generic names (MLS Round One from 2023 = Round of 16, Conference Semifinals = Quarter-finals, Conference Finals = Semi-finals, MLS Cup = Final; a final between the winners of two tournaments is a Final). Play-Offs: every other knockout match (relegation and promotion play-offs, deciders, ties for continental places). |
| `Round` | Matchday number given by the source, when the source's numbering is reliable for that season and stage; empty otherwise and always empty in knockout stages. |
| `Leg` | Knockout stages only. 1 and 2 in a two-legged tie (home and away reversed; the second leg decides); 3 for a deciding third match after the two legs; in an MLS best-of-three series (Round of 16 from 2023) the game number 1, 2 or 3, each game being decided on the day. Empty for a single match and outside knockout stages. A tie with one leg missing from the source shows the other leg alone (`Leg` 1 or 2; see Data integrity). |
| `Kickoff_UTC / Kickoff_Epoch` | Scheduled kickoff, ISO 8601 UTC and Unix seconds. |
| `Home_Team_ID / Home_Team / Home_Team_Country (Away_...)` | Source team id (text), team name, team country as the source's 2-letter code (ca for the Canadian MLS clubs). |
| `Home_Goals_HT / Away_Goals_HT` | Half-time score. |
| `Home_Goals_90 / Away_Goals_90` | Score after 90 minutes plus added time: the score 1X2, handicap and total markets settle on. |
| `Result_90` | H, D or A after 90 minutes. |
| `Extra_Time / Home_Goals_AET / Away_Goals_AET` | 1 when extra time was played; then the score after extra time (cumulative). |
| `Penalty_Shootout / Home_Penalties / Away_Penalties` | 1 when the match ended with a penalty shoot-out; then the shoot-out score. |
| `Home_Aggregate / Away_Aggregate` | Aggregate score of a two-legged tie, when the source gives it. |
| `Home_Table_Position / Away_Table_Position` | League positions given by the source for the match. |
| `Home_Formation / Away_Formation` | Formation as digits: 4231 = 4-2-3-1, 442 = 4-4-2. |
| `Home_Manager / Away_Manager / Referee / Referee_Country` | Names as given; country as a 2-letter code. |
| `Stadium / Stadium_City / Stadium_Country / Stadium_Capacity` | Venue as given by the source (a few restored, see Data integrity). |
| `Stadium_Latitude / Stadium_Longitude` | Venue coordinates (decimal degrees). |
| `Neutral_Venue` | 1 when the stadium's country is not the home team's country, 0 when it is, empty when one of the two is unknown (rule below). |
| `Has_Lineups / Has_Minute_Stats / Has_Match_Stats` | 1 when the tables hold both starting elevens / minute-by-minute statistics / team statistics. |

### Americas_Opening_Closing_Odds

| Column | Meaning |
|---|---|
| `Match_ID ... Neutral_Venue` | Identity and result of the match, copied from Americas_Matches so the file stands alone. |
| `{Book}_{Market}_Open_*` | Opening: first valid pre-match quote of that bookmaker and market (no suspended, empty, out-of-range or unreadable price; valid line for handicaps and totals). |
| `{Book}_{Market}_Close_*` | Closing: last valid pre-match quote. Never an in-play quote. |
| `*_Home / *_Draw / *_Away` | 1X2: home win, draw, away win. Asian handicap: home side and away side. |
| `*_Line` | Handicap line of the HOME team, or total line, as a decimal; split lines averaged (0.0,-0.5 -> -0.25). |
| `*_Over / *_Under` | Over and Under the line. |
| `*_Open_Time / *_Close_Time` | Time of the opening / closing quote, ISO 8601 UTC. |
| `Empty cells` | No valid pre-match quote for that bookmaker and market on that match. |

### Americas_Coverage

| Column | Meaning |
|---|---|
| `Competition_Code / Country / Competition / Season` | One row per league and season. |
| `Matches` | Matches delivered for that season. |
| `Lineups_Pct / Minute_Stats_Pct / Match_Stats_Pct / Events_Pct` | Share of those matches (%) with both starting elevens / minute-by-minute statistics / team statistics / at least one event. |
| `Bet365_Pct ... Betsson_Pct` | Share of matches (%) with a FT 1X2 closing price from that bookmaker; empty when the bookmaker was not collected for that season (see the limitations). |
| `Snapshots_Pct` | Share of matches (%) with at least one snapshot of another bookmaker. |

### Americas_Team_Stats

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Two rows per match: Home and Away. |
| `Goals ... Action_Areas` | Full-match totals as given by the source (29 statistics, including Possession_Pct, Shots_On_Target, Dangerous_Attacks, Corners, Corners_HT, Yellow_Cards, Red_Cards, xG). Empty when the source does not give that statistic for the match. After extra time the totals include it (Goals = score after extra time; shoot-outs excluded). |

### Americas_Odds_Timestamped_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). |
| `Book` | Bet365, Pinnacle, Unibet, Betfair, Betsson (Betfair = the Betfair Sportsbook, not the exchange). |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals, FT_Total_Corners, HT_1X2, HT_Asian_Handicap, HT_Total_Goals, HT_Total_Corners (HT = first half). |
| `Phase` | Pre-match or In-play (rule below). |
| `Timestamp_UTC / Epoch` | Time the price was recorded, ISO 8601 UTC and Unix seconds. |
| `Minute / Second` | Match clock given by the bookmaker at that quote (integers). Unibet and Betsson give mm:ss. Empty when the bookmaker gives no numeric clock (Pinnacle almost never does) and on pre-match quotes, where Bet365 sometimes sends minute 0 just before kickoff. |
| `Score_Home / Score_Away` | Score at that quote (integers); empty pre-match and when the bookmaker sends a partial score (Betfair often does). |
| `Corners_Home / Corners_Away` | Corner count at that quote, corner markets only. |
| `Line` | Handicap line of the HOME team, or total line (decimal). Empty for 1X2. |
| `Price_Home / Price_Draw / Price_Away / Price_Over / Price_Under` | Decimal prices. Empty when suspended, absent, out of range or unreadable. |
| `Suspended` | 1 when the bookmaker showed the market suspended at that quote, else 0. |

### Americas_Bookmaker_Snapshots_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Book` | Bookmaker name exactly as the source spells it. The product's 5 books (Bet365, Pinnacle, Unibet, Betfair, Betsson) are not repeated here: their full price histories are in Odds_Timestamped. |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals (full time). |
| `Snapshot` | Open = the first price the source kept for that book, when it is pre-match. Last_Pre_Match = the latest of the source's three snapshots (first price, around kickoff, last price) that is still pre-match; it can be the same tick as Open. NOT a guaranteed closing price: see Minutes_Before_Kickoff. |
| `Timestamp_UTC` | Time of the snapshot, ISO 8601 UTC. |
| `Epoch` | Same instant, Unix seconds. |
| `Minutes_Before_Kickoff` | Whole minutes between the snapshot and the scheduled kickoff (always >= 0). |
| `Line` | Handicap (home team's line) or total line, decimal; split lines averaged. Empty for 1X2. |
| `Price_Home` | Decimal price, home win (1X2) or home handicap side (AH). |
| `Price_Draw` | Decimal price of the draw (1X2 only). |
| `Price_Away` | Decimal price, away win (1X2) or away handicap side (AH). |
| `Price_Over` | Decimal price of Over the line (FT_Total_Goals). |
| `Price_Under` | Decimal price of Under the line (FT_Total_Goals). |

### Americas_Events_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Event_Order` | Source event id; position of the event in the source timeline (gaps = summary lines not delivered). |
| `Minute / Added_Time` | Match minute and added time (90+3 -> 90 and 3), integers. |
| `Event_Type` | Goal, Assist, Yellow Card, Red Card, Substitution, Corner, Shot On Target, Shot Off Target, Offside, Race To Corners, Missed Penalty, Penalty Shootout Scored, Penalty Shootout Missed. |
| `Type_Ordinal` | The source's match-wide count for that event type (1st, 2nd...); a team's kick number in a shoot-out. |
| `Team_Side / Team` | Home or Away, and the team name as written in the event. |
| `Player / Player_2` | Substitution: player on / player off. Goal: scorer / assist provider. |
| `Race_Target` | N in 'Race to N corners'. |
| `Detail` | Goal type: Shot, Header, Penalty, Own Goal, Free Kick. |
| `Extra_Time` | 1 when the source tags the event 'ET'. The tag marks extra time, but the source also puts it on some events of second-half added time: use Minute / Added_Time to tell them apart. |

### Americas_Lineups_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Match and team. |
| `Starter` | 1 = starting eleven, 0 = substitute. |
| `Lineup_Order` | Order in the source's team sheet. |
| `Player_ID / Player / Player_Country` | Source player id (text), name, 2-letter country code. |
| `Shirt_Number` | Shirt number. |
| `Position / Position_Group` | Position as given (Goalkeeper, Defender, Midfielder, Forward and detailed roles) and its group. |

### Americas_Minute_Stats_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Stat` | Match, team side and statistic (Attacks, Dangerous_Attacks, Possession_Pct, Shots_On_Target, Corners, Goals...). |
| `Minute / Value` | Match minute and the running value at that minute: cumulative count, or running percentage for Possession_Pct, Passing_Accuracy and Crossing_Accuracy. Negative on 2,139 rows of 25 matches played the night the clocks went back in Europe: see *Said plainly - known limitations*. |
| `Timestamp_UTC / Epoch` | Time the value was recorded. Empty on the matches played before 2021-05-11: the source gives no time for them. |

## Licence and contact

- This sample is free to explore and evaluate. Do not resell or redistribute the files.
- Custom files: single-user commercial licence. Use the data as you wish, including the models, predictions and products you sell.
- A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier - Olivier Sports Data, From Chicken Area 🐔
