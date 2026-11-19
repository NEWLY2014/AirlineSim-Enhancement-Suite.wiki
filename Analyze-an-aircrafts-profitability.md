[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Fleet and flight finances](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Fleet-and-flight-finances)

In [Update your fleet data](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Update-your-fleet-data), you saved six aircraft from Regional and two from Cargo. To find out how much one of the Regional aircraft earned, start with its registration and collect the financial results for its flights. The roster records which aircraft belongs to Regional. The flight results supply the amount shown under **Profit/Loss**.

## Collect the flights that count

1. Open **Fleet Management → Regional**, choose an aircraft that has flown, and open **Flights** for that aircraft. Check **Registration** in the AES summary to confirm you have the right aircraft.
2. Click **Extract finished flight data**. Despite the short button label, this includes both finished flights and flights still in the air. AES reads the financial details for each of those flights on the list and saves its **CM5 total**, the contribution margin AirlineSim reports for that flight. **Extract all flight data** also requests details for the other flights listed. Scheduled flights do not contribute to the aircraft’s profit figure.
3. Keep the Flights page open while the counter advances. If three flights qualify, a successful run displays **Collected 3 flights. Profit data refreshed.** If AES reports that it collected only two of three, check the individual flight rows and run **Extract finished flight data** again to refresh the missing or older result.

## Read the aircraft total

On the same page, find **Total aircraft profit/loss** in the AES summary. The flight table below lets you trace that amount to the **Profit/Loss** column. Suppose two finished Regional flights earned 1,200 and lost 300, and a third flight still in the air shows 100. The aircraft total is **1,000** across those three flights. A fourth flight scheduled for tomorrow contributes nothing to that total. You can revisit the airborne flight after it lands to see its final result.

To see the figure alongside your other aircraft, reopen **Fleet Management → Regional** and find the same registration. Its row shows **Profit/Loss** and **Extract date**. If you already have the fleet page open, click **Extract fleet data** to pick up the saved aircraft summary. A dash in both columns means AES has no flight result to display for that aircraft.

## Check coverage and freshness

On your airline’s dashboard, choose **Aircraft Profitability** from **Show Dashboard** and find the registration. Compare **Profit/loss flights** with **Finished flights**. In the example, **3** and **3** mean that every eligible flight on the list has a saved result. **2** and **3** mean the displayed profit covers only two of the three. **Total flights** also counts scheduled flights, so it can be higher even when coverage is complete.

For freshness, open the aircraft’s **Flights** page and check **Extract date** beside each flight’s **Profit/Loss**. That timestamp tells you when AES collected that particular result. The summary’s **Data save time** and the dashboard’s **Profit extract date** refer to the aircraft summary, which AES can rebuild from earlier flight results. If a flight has landed since its last extraction, refresh the flight list and click **Extract finished flight data** again. Check that flight’s timestamp and contribution before comparing the new aircraft total with the old one.

Once you’ve checked this aircraft’s 1,000 profit, [compare profit across your fleet](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Compare-profit-across-your-fleet) to see which Regional or Cargo aircraft deserves your attention next.
