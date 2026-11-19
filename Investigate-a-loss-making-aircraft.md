[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Fleet and flight finances](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Fleet-and-flight-finances)

Regional B showed a loss of **600 across three flights** in the [fleet comparison](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Compare-profit-across-your-fleet). Before changing a fare, find out where that loss occurred. One unusually poor departure calls for a look at its flight report. Repeated losses in the same direction give you a reason to examine that route’s loads and fares.

## Trace the loss to individual flights

On your airline’s dashboard, choose **Aircraft Profitability** from **Show Dashboard**. Find Regional B by registration and confirm that **Profit/loss flights** and **Finished flights** both show three. Tick its row and choose **Actions → Open aircraft (max 10)**. On the aircraft’s **Flights** page, check the registration and find **Total aircraft profit/loss** in the summary.

Read each flight’s **Profit/Loss** alongside its flight number, departure date and time, origin, and destination. The figure is that flight’s CM5 contribution to the aircraft total. Check **Extract date** on each row. If a flight has landed since its result was collected, or a figure is missing, click **Extract finished flight data** and wait for the refreshed results. Use the new total if it has changed.

## Decide which result to investigate

Suppose Regional B flew Manchester to Amsterdam, returned to Manchester, then flew to Amsterdam again. Here are two ways those three flights could produce the same aircraft total:

| Flight, in departure order | One costly departure | Repeated outbound losses |
| --- | ---: | ---: |
| 1. Manchester → Amsterdam | −1,000 | −420 |
| 2. Amsterdam → Manchester | +250 | +150 |
| 3. Manchester → Amsterdam | +150 | −330 |
| **Aircraft total** | **−600** | **−600** |

In the first case, the other two flights earned **400 together**. Start with flight 1: open its flight details from the row, then open flight 3 as a comparison. They flew the same direction. Compare the revenue and cost lines to see which accounts for the difference between a loss of 1,000 and a gain of 150.

In the second case, both Manchester → Amsterdam departures lost money, **750 together**. The return flight recovered 150. Check Manchester → Amsterdam in Inventory first. Two departures identify a pattern worth following up; additional departures will tell you whether it persists.

## Check the load at the fare passengers paid

1. If automatic price updates are enabled, turn them off in **AES Settings → Inventory Pricing** before opening Inventory for this review.
2. Return to the airline dashboard, switch **Show Dashboard** to **Route Management**, and click **Inventory** on the **Manchester → Amsterdam** row. Under **Current Inventory**, select **All Flight Numbers**. If AES prompts you to adjust the filters, follow the [Inventory setup steps](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Analyze-your-first-route-with-AES).
3. Locate the two outbound departures by flight number and date in the flight data. Compare their cabin loads and fares. Then read **Analysis (today's snapshot)** one cabin at a time. **Load** and **Analysis Price** belong together. The summary can include other aircraft serving the same direction, so use the individual departures to see how closely Regional B matches the route average.

For example, if both losing departures had many empty Economy seats at 200 and **Current Price** is still 200, check whether other departures at that fare also had weak loads. If both were nearly full, look at the revenue and costs in their flight reports to see how much those occupied seats earned relative to the cost of operating the flight.

If **Analysis Price** is 200 and **Current Price** is already 220, those loads describe the earlier fare. Check **Note** for the basis of the calculation and revisit Inventory after a flight at 220 is airborne or has finished. That gives you evidence about the fare currently on sale before you decide whether to change it again.

Once Regional B has flown at 220, [evaluate the fare change](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Evaluate-a-fare-change) by comparing the two Economy loads with the contributions from the outbound flights at each fare.
