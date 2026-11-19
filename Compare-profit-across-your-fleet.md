[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Fleet and flight finances](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Fleet-and-flight-finances)

Of your six Regional aircraft and two Cargo aircraft, which deserves a closer look first? The **Aircraft Profitability** dashboard gives you one row per aircraft. Start with the lowest profits, then check how many flights contributed and when their results were collected. A loss across a complete set of recent flights calls for a different next step than a low total based on a single flight.

## Find the aircraft worth opening

1. On your airline’s dashboard, choose **Aircraft Profitability** from **Show Dashboard**. Find **Registration**, **Fleet**, **Profit**, **Profit/loss flights**, **Finished flights**, and **Profit extract date**. If a fleet is missing, visit its Fleet Management page to save its roster, then return and click **Reload table**.
2. To compare the six Regional aircraft, expand **Filters**, choose **Fleet** as the column, select **=**, and enter **Regional**. Click **Add**, then **Apply filter**. Click the **Profit** column heading until the lowest values appear first. Use **Model** or **Seat config** to identify aircraft doing similar work.
3. To review the two freighters, click **Remove** beside the Regional filter, add **Fleet = Cargo**, and click **Apply filter** again. To see both fleets together, remove the fleet filter and apply the change.

## Read the low totals in context

Suppose four of your eight aircraft show the following figures. Regional A is the aircraft that earned 1,000 in the [single-aircraft walkthrough](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Analyze-an-aircrafts-profitability).

| Aircraft | Profit | Profit/loss flights | Finished flights | Profit extract date |
| --- | ---: | ---: | ---: | --- |
| Regional A | 1,000 | 3 | 3 | Today, 12:00 |
| Regional B | −600 | 3 | 3 | Today, 12:00 |
| Cargo A | −900 | 1 | 4 | Yesterday, 08:00 |
| Cargo B | 1,200 | 4 | 4 | Today, 12:00 |

**Inspect Regional B for the loss.** Both Regional aircraft have results for all three eligible flights. If they flew similar sectors over the same period, open Regional B first and check whether one costly flight accounts for the loss or several flights lost money.

**Refresh Cargo A before ranking the freighters.** Its −900 comes from one flight. The other three could change the total in either direction. **Profit/loss flights** counts flights with a saved financial result. **Finished flights** counts eligible flights, including those still airborne. A row with zero saved results has no flight earnings to assess yet.

**Use profit per covered flight when complete samples differ in size.** Cargo B earned more in total than Regional A, but it also flew one more covered flight. Dividing each total by **Profit/loss flights** gives 300 per flight for Cargo B and about 333 for Regional A. That calculation helps when comparing aircraft on similar routes over the same period. A long cargo sector and a short passenger sector use different amounts of aircraft time, so compare each with its own peers before drawing an operating conclusion.

## Verify the figures behind a row

Tick the aircraft’s row, then choose **Actions → Open aircraft (max 10)**. On its **Flights** page, compare the flight dates and the **Extract date** beside each **Profit/Loss** figure. The dashboard’s **Profit extract date** is the time recorded for the aircraft summary. Even two summaries saved at noon can draw on flights collected at different times.

If the dates differ materially, a flight has since landed, or a result is missing, click **Extract finished flight data** for each aircraft you want to compare. Wait for collection to finish, return to the dashboard, and click **Reload table** to read the saved summaries again. Compare the updated coverage counts and flight periods before deciding which aircraft needs an operational review.

For a worked example, [investigate Regional B’s loss of 600](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Investigate-a-loss-making-aircraft). Follow its three flights to see when to open an individual flight report and when to check the route in Inventory.
