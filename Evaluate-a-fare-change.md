[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Routes and pricing](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Routes-and-pricing)

Regional B’s two Manchester → Amsterdam departures lost 420 and 330 at an Economy fare of 200. Suppose you raise the fare to 220. Did the higher fare help? Inventory can tell you how many seats sold at each price. The flight reports tell you whether the departures earned more after costs.

## Find a snapshot for each fare

1. On your airline’s dashboard, choose **Route Management** under **Show Dashboard**. Open **Inventory** for **Manchester → Amsterdam** and select **All Flight Numbers** under **Current Inventory**. Keep the outbound direction and the Economy cabin throughout the comparison.
2. Under **Historical Data**, open **History Options**. Clear **Show only dates when pricing changed** so you can see ordinary snapshots taken before and after the change. If the earlier date is out of view, set **Number of past dates** to **All past dates**. Select **Show "Now" column** to include the analysis from the current visit.
3. Read across the **Y** (Economy) row. For your baseline, find a dated column whose **Price** is 200. For the follow-up, find a later column whose **Price** is 220. That price is the fare AES used for the analysis. The date you changed the fare may still show 200 because the flights analyzed that day flew at the earlier price.

If you’re looking at the change just after making it, check **Analysis Price** and **Current Price** in **Analysis (today's snapshot)**. A current price of 220 alongside an analysis price of 200 means the displayed load still describes the earlier fare. Come back once flights at 220 are airborne or finished. When the **Now** column shows a useful follow-up, use **save snapshot data** if available to keep it. AES stores one snapshot per route direction and game date; saving again that day updates the same entry.

## Read the change in load

Suppose the two outbound flights at each fare offered 200 Economy seats between them and were the only flights in their respective samples:

| Economy result | Earlier snapshot | Later snapshot |
| --- | ---: | ---: |
| Price | 200 | 220 |
| Booked / available seats | 170 / 200 | 160 / 200 |
| Load | 85% | 80% |

The fare rose 10% and load fell **five percentage points**. With ten fewer seats sold, the higher fare could still have improved the result. Read the booked and available seat counts beside each load percentage, especially if the aircraft size or number of departures changed. Inventory can include other aircraft serving Manchester → Amsterdam. Match flight numbers and departure dates before attributing the route figures to Regional B.

## Check what Regional B earned

Return to **Aircraft Profitability**, tick Regional B’s row and choose **Actions → Open aircraft (max 10)**. On **Flights**, locate the Manchester → Amsterdam departures you identified in Inventory. Click **Extract finished flight data**, wait for collection to finish, and check **Extract date** beside each **Profit/Loss**. Use completed departures for the comparison and leave the Amsterdam → Manchester return leg out of both totals.

In the [original investigation](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Investigate-a-loss-making-aircraft), the two outbound flights at 200 contributed **−750** together. Suppose the next two comparable departures at 220 show **−100** and **+150**. Their combined contribution is **+50**, an improvement of **800** over the earlier pair even though Economy load fell. Open the four flight reports and compare passenger revenue, other revenue and costs. The **Profit/Loss** figure is the whole flight’s CM5 contribution, so changes in cargo revenue or operating costs can also explain part of the improvement.

## Decide whether to keep watching

In this example, keeping 220 for another set of comparable departures gives you a chance to see whether the improvement holds. Two completed flights at each fare are an early indication. Similar departure times, seat capacity and operating conditions make the next comparison more informative.

Hold off on a verdict if the only saved analysis price is still 200, the flight results are missing or still airborne, or the later snapshot covers a different mix of aircraft or departure times. Several dated snapshots can also include the same flights. Count distinct departures at each fare before treating repeated observations as fresh evidence. If you have no saved baseline at 200, use identifiable flight records from that fare where available and save the next usable snapshot for a future comparison.

Did another airline add a departure around the same time? [Monitor competitors on the route](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Monitor-competitors-on-a-route) to see whether its schedule changes line up with the days Regional B lost bookings.
