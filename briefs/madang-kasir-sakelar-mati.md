# Brief: madangpos — member discount switched OFF

Read AGENT_BRIEF.md first: its tools, rules and final report all apply. This brief
narrows the goal to one condition: the store's global member-discount switch is
**OFF** while a member is still attached; the same device was recently used with the
switch **ON**, so a stale cached value would show a discount that must not appear.

## Account

- Username: `tikitaka`  Password: `tikitaka`

## Safety

Same as always: never confirm a payment, do not delete or edit anything, do not
change settings, close any printer dialog.

## Steps

1. Log in, open **Kasir**.
2. Add 1× **CUKUR KERAMAS** (a service whose member price is Rp25.000 when the
   switch is on).
   Expected with the switch OFF: **Rp30.000**, no `Diskon member` line.
3. Attach a member (any of the 7).
   Expected: the price **stays Rp30.000**, no `Diskon member` line on the item, no
   `Hemat diskon member` line in the summary. If a discount appears, that is a bug:
   the global switch is off.
4. Add a second line (any product) and set the service quantity to 2.
   Expected: plain prices, no member line anywhere, total = the sum of the plain
   prices.
5. Open the payment sheet (`Bayar`) and read it only.
   Expected: plain total, no member discount line. Close without confirming.
6. Open **Riwayat**, the newest transaction with a member discount.
   Expected: the **history** keeps showing the discount it was sold with — that is
   correct and not a bug (history is what really happened). Only new sales must
   have no discount.

## Report

PASS/FAIL per step with amounts and screenshot numbers. The bug to look for is a
discount line or a reduced price anywhere in Kasir/payment sheet while the switch
is off. Note in your report whether the app was opened clean or resumed from an
earlier session.
