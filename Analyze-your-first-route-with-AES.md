[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Routes and pricing](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Routes-and-pricing)

Choose a route where at least one flight is airborne or has already landed. You’ll use its Inventory page to answer a simple question: how full was a cabin at the fare you charged? Then you’ll save today’s figures so you can compare them with a later flight.

## 1. Find the route on your dashboard

On your airline’s dashboard, find **AirlineSim Enhancement Suite Dashboard** and choose **General** from **Show Dashboard**. In the **Schedule** row, click **Extract schedule data**. Wait for **Schedule saved.**, then switch **Show Dashboard** to **Route Management**.

The schedule supplies the list of routes. A newly listed route can have empty analysis columns until you save its first Inventory snapshot. Pick one direction of an airport pair and keep track of which airport comes first.

## 2. Open Inventory for that direction

For a manual walkthrough, open **AES Settings → Inventory Pricing** before opening the route. If you’ve enabled automatic price updates, snapshot saving, or tab closing, turn those options off so you can review and save the result yourself.

Back in **Route Management**, click **Inventory** on your route’s row. Under **Current Inventory**, select **All Flight Numbers**. If AES lists settings to change, use this checklist:

| Where to look | What to select |
| --- | --- |
| Settings → Apply settings to | Select **Airport Pair** and **Flight Numbers**. Clear **Return Airport Pair** and **Return Flight Numbers** so the selection covers the direction you chose. |
| Data → Service Classes | Select all classes. |
| Data → Flight Status | Include both in-flight and finished flights. |
| Data → Load | Set the minimum to **0** and the maximum to **100** to include the full range of loads. |

You can use either layout for **Group by flight**. Once the Inventory results update, look for **Analysis (today's snapshot)**.

## 3. Read one cabin’s results

Start with one service class in the **SC** column. Read **Analysis Price** and **Load** together. For example, if Economy shows an analysis price of 200 and a load of 85%, passengers filled 85% of the available Economy seats across the flights used for that figure. A larger aircraft contributes more seats to the calculation.

Now compare **Analysis Price** with **Current Price**. AES looks first for in-flight or finished flights at the current fare. If you recently raised the fare from 200 to 220, the table may still show an analysis price of 200. That 85% tells you how the earlier fare performed. Check **Note** to see which results AES used. If **Recommendation** says **Wait for current price**, revisit the route once a flight at 220 is airborne or has finished.

## 4. Save a baseline for your next visit

Click **save snapshot data** and look for **Data Saved!**. This records the analysis in your browser for the current game date. The separate **apply new prices (and save data)** button submits the suggested prices to AirlineSim. Saving the snapshot is enough for this walkthrough.

Return to **Route Management** and click **Reload table** to see the saved figures alongside the route. On a later visit, open its Inventory page and look under **Historical Data** to compare dates. If your baseline is missing, clear **Show only dates when pricing changed** in **History Options** to include days when you saved a snapshot and kept the same fare.

To use that baseline to choose a fare, continue with [Set pricing rules for each cabin](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Set-pricing-rules-for-each-cabin). You’ll see how the same 85% Economy load can produce two different suggestions.
