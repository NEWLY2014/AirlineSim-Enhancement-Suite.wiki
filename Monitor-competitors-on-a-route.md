[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Competition and passenger choices](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Competition-and-passenger-choices)

After Regional B raised its Manchester → Amsterdam Economy fare from 200 to 220, bookings fell from 170 to 160 across the same 200 available seats. Did passengers have more departures to choose from? Use **Competitor Monitoring** to reconstruct the timetable they faced, then compare it with the flights behind your Inventory snapshots.

## Follow a rival and save its schedule

1. Open the enterprise overview for an airline serving Manchester (MAN) to Amsterdam (AMS). In the **Competitor Monitoring** panel, select **Follow this airline in Competitor Monitoring**. Repeat for each carrier you want to follow on this route.
2. Return to your airline’s dashboard and choose **Competitor Monitoring** under **Show Dashboard**. Tick the rival’s row, then choose **Actions → Refresh selected data**. Wait for the update to finish successfully. This saves a dated copy of its schedule. Use this action again when you want a later observation.
3. With one airline selected, click **Show airline schedule**. Find **MAN** under **Origin** and **AMS** under **Destination**. Read **PAX frequency** for weekly scheduled passenger departures. One flight number can operate on several days, and the return direction has its own row. Click **Back to overview** when you’re ready to compare dates.

## Find out what changed for Manchester passengers

Select exactly one rival and click **View changes**. In **From** and **To**, choose saved schedules that span the period you’re investigating. Leave **Show** on **All changes**, enter **MAN** or a known flight number in **Search**, and read the rows for **MAN → AMS**. If you have only one saved schedule, it gives you a baseline for the next collection. It cannot establish what the rival offered before you began tracking it.

Read **Before** and **After** together. Suppose an existing passenger service expands from four days a week to daily. That adds **three weekly departures** even though the flight number stays the same. Check the operating days, times, aircraft and validity dates wherever the snapshots include them. An added morning departure on a day Regional B flies gives its passengers a new choice; a service that begins next month cannot explain last week’s load. If one flight number disappears and another appears, compare their days and times before counting the replacement as extra service.

Frequency tells you how often the rival flies. To estimate seats, you also need its cabin configuration: three extra departures with 100 Economy seats each would add 300 scheduled Economy seats a week. Without that configuration, report the three departures and leave the seat count open. The overview’s **Seats offered** figure covers the rival airline as a whole. The route schedule is where you can see whether service changed on Manchester → Amsterdam.

## Compare the timing with your own bookings

Return to **Show Dashboard → Route Management**, open **Inventory** on the Manchester → Amsterdam row, and select **All Flight Numbers**. In **Historical Data**, clear **Show only dates when pricing changed**. Read **Price** and **Load** together on the **Y** row. In the [fare-change example](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Evaluate-a-fare-change), the earlier sample shows **170/200 seats at 200 (85%)** and the later sample **160/200 at 220 (80%)**. If **Current Price** has reached 220 but **Analysis Price** still shows 200, wait for results at 220.

Now match Regional B’s outbound departures by flight number, day and time. Suppose the rival added a Tuesday morning service while its Thursday timetable stayed the same. Compare your Tuesday departures before and after the change, then do the same for Thursday. If most of the drop is on Tuesday and that pattern recurs, the new service is a plausible contributor. If loads fell similarly on both days, look for changes affecting both, including your fare, your own schedule and the mix of flights in the sample.

The five-point drop alone cannot tell you how much came from the fare increase or from competition. With only two departures at each fare, collect more distinct flights at 220 and refresh the rival’s schedule over the same period. Keep the financial result in view as well: in Regional B’s example, the two outbound flights together improved from a loss of 750 to a contribution of 50 even as load fell.

Once you’ve identified the overlapping Tuesday service, [compare your options for Regional B’s schedule](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Should-you-change-your-schedule-when-a-rival-adds-flights) using the fare, load and contribution of each departure.
