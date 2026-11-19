[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Fleet and flight finances](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Fleet-and-flight-finances)

Open **Fleet Management** and select the fleet you want to update. Once its aircraft list loads, AES saves that fleet’s roster in your browser. If your airline has several fleets, visit each one in turn.

## What AES saves

AES reads the aircraft listed in the selected fleet and records the date and time of the update. Each aircraft’s entry includes:

| Aircraft details | What AES records |
| --- | --- |
| Identity | Fleet name, registration, aircraft ID when available, nickname, aircraft type and notes |
| Condition and status | Age, maintenance condition, delivery status and whether the aircraft is owned or leased |
| Capacity | Economy, Business and First seat counts, seating configuration, total seats and whether the aircraft is a freighter |
| Operations | Whether pilots are assigned and the aircraft’s schedule status |

An aircraft awaiting delivery can appear in the roster as soon as it has a registration. When AirlineSim assigns it an aircraft ID, AES uses the registration to update the existing entry.

## Update each fleet and confirm the result

1. Open your first fleet and find the **AES Fleet Management** panel beneath the page heading. Wait for **Updating...** to give way to a message with the fleet name and aircraft count. For example, **Updated aircraft data for 6 from Regional** confirms that AES saved six aircraft from Regional.
2. Select your next fleet and wait for its name to appear in the update message. If Cargo has two aircraft, look for **Updated aircraft data for 2 from Cargo**. The separate stored-aircraft count covers all saved fleets for this airline on this game world. If Regional and Cargo are your only saved fleets, that total should now be eight.
3. Repeat for each remaining fleet. After moving an aircraft between fleets, revisit both rosters. AES refreshes the aircraft listed under each fleet and drops entries that have left it. Revisiting a fleet updates existing entries without counting them twice.

The count beside **Filters** tells you how many aircraft match the current view. Filtering the table can reduce that count while the saved roster still includes every aircraft on the fleet page.

## Refresh a fleet again

AES refreshes the roster automatically when AirlineSim replaces the aircraft table. To run the update yourself, click **Extract fleet data** and check the fleet name and count in the new status message. If you see **Fleet extraction failed**, wait for the aircraft list to finish loading and try the button again.

To see what one of your six Regional aircraft earned, continue with [Analyze an aircraft’s profitability](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Analyze-an-aircrafts-profitability).
