[Player guide](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Home) › [Routes and pricing](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Routes-and-pricing)

At an Economy load of 85%, should you raise the fare as soon as the cabin crosses a threshold, or raise it a little more with each additional seat you fill? AES supports both policies. **Step rules** give each load band a fixed adjustment. **Control-point pricing** lets the adjustment change gradually between loads you choose.

Take the Economy cabin from [Analyze your first route with AES](https://github.com/NEWLY2014/AirlineSim-Enhancement-Suite/wiki/Analyze-your-first-route-with-AES). For this example, the current fare is still **200**, and flights at that fare filled **85%** of the available seats. Assume the game’s default Economy fare for this route is **160**. One percentage point (pp) of the default fare is therefore **1.60**. We’ll use the same fare, load and price limits for both policies.

## Set up the comparison

1. Open **AES Settings → Inventory Pricing**. If automatic price updates are enabled, turn them off to review suggestions manually.
2. Under **Compartment Recommendation Settings**, select **Economy**. The **Pricing mode** selector applies to Economy, Business, First and Freight together. Each compartment has its own rules and price limits within that mode.
3. Under **Min Max Price**, enter a minimum of **80** and a maximum of **150** for this example. These percentages put the lowest permitted fare at 128 and the highest at 240. Both examples below fall within those limits.

## Step rules: raise the fare when load crosses a threshold

Choose **Step rules**. Edit the table to match these three rows, using **Add Row** or the delete buttons as needed. The name you enter appears in the recommendation, so choose one that tells you what the rule does.

| Name | From (Load %) | To (Load %) | Change (pp) |
| --- | ---: | ---: | ---: |
| Lower fare | 0 | 70 | −5 |
| Hold fare | 70 | 80 | 0 |
| Raise fare | 80 | 100 | +5 |

AES rounds the load to a whole percent and reads the rows from top to bottom. At a rounded load of 80%, both of the last two rows include 80, so **Hold fare** wins. At 85%, **Raise fare** applies. The current fare of 200 is 125% of the default fare. Adding five points takes it to 130% of 160, so **AES suggests 208**. At 81% or 90% load, the same rule gives the same suggestion.

## Control-point pricing: increase the adjustment as seats fill

Choose **Control-point pricing**. Set the **Load (%)** and **Change (pp)** columns as shown below. The 0% and 100% rows stay in place. Edit their adjustments, then edit, add or remove interior rows until the preview shows a flat line from 70% to 80% and a rising line from 80% to 90%.

| Load (%) | Change (pp) |
| ---: | ---: |
| 0 | −5 |
| 70 | 0 |
| 80 | 0 |
| 90 | +5 |
| 100 | +5 |

AES uses the unrounded load and draws a straight line between neighboring points. At 85%, the load is halfway between 80% and 90%, so the adjustment is halfway between zero and five points. That adds 2.5% of 160, or 4, to the current fare. **AES suggests 204**. At 90%, the full five-point increase brings the suggestion to 208. AES rounds the final fare to a whole number.

## Choose a policy and save it

Use **Step rules** if you want a clear trigger. On this route, once the rounded load exceeds 80%, you’ve decided that an increase of 8 is justified. Use **Control-point pricing** if an 81%-full cabin should prompt a smaller increase than a 90%-full one. You can still hold a fare steady across a range of loads by giving adjacent points the same adjustment.

Select the mode you want to use, check the **Pricing curve preview**, and click **Save pricing settings**. This saves the shared mode and the selected cabin’s settings. To give Business a wider range in which its fare stays steady, for example, select **Business**, widen its zero-change band or flat section, and save again. To start with Economy’s values, click **Copy configuration** while Economy is selected, switch to Business, then click **Paste configuration**. Review the copied price limits as well as the rules before saving.

Reopen the route’s **Inventory** page and read the Economy row under **Analysis (today's snapshot)**. Check that **Analysis Price** and **Current Price** both show 200 before comparing your result with the example. Saving a rule changes how AES calculates suggestions. To put a suggestion into effect, review the proposed fares for all cabins on that route, then click **apply new prices (and save data)**.
