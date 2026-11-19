[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Competition and passenger choices](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Competition-and-passenger-choices)

Regional B charges 220 for Economy from Manchester to Amsterdam. A rival has added a Tuesday morning departure close to Regional B’s, while Thursday’s timetable is unchanged. **Keep the fare and schedule steady for the next few comparable departures.** The first Tuesday flight at 220 lost money, but it still earned more than its Tuesday predecessor at 200. Here’s how to decide whether that first result holds up and what to change if it does.

## Compare departures in the two time slots

1. On your airline’s dashboard, choose **Competitor Monitoring** under **Show Dashboard**. Select the rival, click **Refresh selected data**, then **View changes**. Choose **From** and **To** snapshots spanning the extra service. Search for **MAN** and check the **MAN → AMS** rows. Use the operating days, departure times and validity dates to identify which of your flights actually faced the new service. If a saved schedule lacks times, check the rival’s published timetable before assigning flights to either group.
2. Switch to **Route Management**, open **Inventory** for **Manchester → Amsterdam**, and select **All Flight Numbers**. For each Regional B departure, record the flight number, date, Economy fare, seats booked and seats available. Use the individual flight rows for the Tuesday and Thursday comparison. The **Y** row in **Historical Data** is useful for checking the overall movement, but its load can combine several departures and aircraft.
3. Switch to **Aircraft Profitability**, tick Regional B’s row, and choose **Actions → Open aircraft (max 10)**. On **Flights**, match the registration, direction, flight number and departure date. Click **Extract finished flight data** and check **Extract date** beside each **Profit/Loss** figure. Use completed flights for the comparison. Each figure is the whole flight’s CM5 contribution, including revenue from other cabins and cargo.

## Read Tuesday against its own baseline

Here is one illustrative breakdown of the same bookings and earnings from the [fare-change example](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Evaluate-a-fare-change). Each row represents one outbound departure with 100 Economy seats.

| Regional B departure | Economy fare | Booked / seats | Economy load | Flight profit/loss |
| --- | ---: | ---: | ---: | ---: |
| Tuesday morning, before the extra service | 200 | 85 / 100 | 85% | −420 |
| Tuesday morning, alongside the new service | 220 | 70 / 100 | 70% | −100 |
| Thursday, before the fare change | 200 | 85 / 100 | 85% | −330 |
| Thursday, after the fare change | 220 | 90 / 100 | 90% | +150 |

The route average fell from 85% to 80%. Tuesday lost 15 bookings while Thursday gained five. At the same fare of 220, Thursday carried 20 more Economy passengers and earned 250 more than Tuesday. Yet Tuesday’s loss also narrowed from 420 to 100. That makes Tuesday the departure to watch. A route-wide fare cut would also reach the Thursday passengers who are already filling seats at 220.

## Choose the next move

| What you see on subsequent flights | What to do |
| --- | --- |
| Only one Tuesday has flown since the rival arrived, or the two slots had different fares, aircraft capacities or unusually high costs. | **Keep watching.** Hold 220 and the timetable steady. Compare successive Tuesdays with earlier Tuesdays and do the same for Thursdays. For several flights, divide total bookings by total available seats for load, and total CM5 by the number of completed flights for contribution per departure. |
| Comparable departures in **both** slots repeatedly carry fewer passengers at 220, and contribution per departure also falls. | **Test the fare.** Try a modest Economy adjustment with the timetable held steady. Check which departures the Inventory pricing change will cover. After flights at the test fare have finished, compare both loads and CM5 with the results at 220. Extra bookings are worthwhile only if the revenue they bring justifies the lower fare. |
| At 220, Tuesday repeatedly loses money near the rival’s departure while comparable services outside that window remain profitable. | **Test a timetable change.** Look for an alternative Tuesday departure that separates the services and still fits the aircraft’s rotation, turnaround and onward connections. Move one departure and keep 220 for the trial. If no workable time exists and that frequency continues to lose money, weigh reducing it against the contribution it brings to connecting and return flights. |

After moving a departure, compare it with earlier Tuesdays at 220 and keep following the unchanged slot. Check the return leg and connecting flights as well. A fuller retimed departure is a good outcome when the rotation as a whole earns more, rather than simply shifting bookings away from another of your own flights.
