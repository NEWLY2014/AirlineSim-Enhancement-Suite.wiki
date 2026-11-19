## Read one route

Open **General → Extract schedule data**, then choose **Route Management** under **Show Dashboard**. You can also click **Extract Schedule** on an enterprise’s flight schedule page. Pick one origin and destination, open **Inventory**, and save a baseline for that direction. The [first route walkthrough](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Analyze-your-first-route-with-AES) covers the Inventory filters, eligible flights, cabin rows and snapshot confirmation.

## Compare routes across the network

Use **Columns** to bring weekly passenger and cargo frequency, analysis dates, pricing dates, loads and indices into view. Click a heading to sort. In **Filters**, choose a column and condition, enter the value, click **Add**, then **Apply filter**. Narrow the table before using **Select first 10** and **Open inventory (max 10)**. **Hide checked** sets rows aside in the current view. **Reload table** reads the saved figures again after you work on the routes.

Read the dates alongside any changes. The cabin **Index** combines load with the analysis fare relative to the game’s default fare: at the default fare an 85% load gives an index of 85. At the same load a higher fare produces a higher index. When both directions have an index, the **Route index** combines them by averaging the outbound and inbound values. Compare the directional rows if that average masks a weak return leg. To find what the flights actually earned, open their financial reports.

## Set and review fares

Follow [Set pricing rules for each cabin](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Set-pricing-rules-for-each-cabin) to choose a global mode, edit the rules for Economy, Business, First or Freight, and set each compartment’s price limits. The preview shows how the adjustment changes with load. **Copy configuration** and **Paste configuration** let you reuse rules and limits across compartments.

In Inventory, **save snapshot data** records the analysis. **apply new prices (and save data)** submits eligible fares. When the current fare has no flight results, **Show reference recommendation when current price has no flight results yet** exposes a separate reference based on earlier fares. Inspect the **Reference** column before choosing **apply reference prices (and save data)**. For the outcome, use [Evaluate a fare change](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Evaluate-a-fare-change) to compare dated snapshots and the contributions of the flights behind them.

## Review several routes in one session

In **AES Settings → Inventory Pricing**, choose independently whether opening Inventory should save the analysis automatically, submit eligible recommendations automatically or close completed Inventory tabs. Set and check your rules on one route first: automatic price updates submit fares to the game. When a batch encounters a server cooldown, the page shows the wait. A pending price update still needs confirmation from the game. Reopen the route and check its current prices before retrying.
