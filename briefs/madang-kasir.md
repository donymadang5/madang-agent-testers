# Brief: madangpos — member discount in Kasir (condition matrix)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply. This brief
only narrows the goal.

## Account

- Login screen: `Username` and `Password`.
- Username: `tikitaka`  Password: `tikitaka`
- If rejected, stop and report the exact error. Do not try other accounts.

## Store and data (so you know what to expect)

- UI is Indonesian only. Do not report "not translated" as a bug.
- Store: CUKUR KERAMAS. You are the owner.
- One service has a member price: **CUKUR KERAMAS** Rp30.000 → **Rp25.000** for a
  member (discount Rp5.000). Two other services (JASA) have no member price.
- 27 regular products (barang/REGULAR): member discount must **never** apply to them.
- 7 members exist; any of them will do.
- History already contains transactions that used a member discount.

## Safety (a real store's data)

- **Never** confirm a payment: no `Bayar`/`Selesai`/`Konfirmasi` that completes the
  sale. Opening the payment sheet to read it is allowed; close it with back/close.
- Do not delete or edit services, members, products or transactions. Do not change
  settings.
- Printing cannot work on an emulator: close any printer dialog and say so.
- The cart may keep items between screens: that is fine.

## Matrix — do every step, in this order

At each step write down the exact rupiah amounts you see, the screenshot number,
and pass/fail against "Expected".

1. **No member.** Open Kasir, add 1× CUKUR KERAMAS.
   Expected: line Rp30.000, no `Diskon member` line, no `Hemat diskon member` line.
2. **Attach a member** (member picker near the top of Kasir).
   Expected: the CUKUR KERAMAS line becomes Rp25.000 with a line
   `Diskon member −Rp5.000` under it, and the summary shows
   `Hemat diskon member Rp5.000`. Total drops by exactly Rp5.000.
3. **Quantity 2** of the same service.
   Expected: line 2 × Rp25.000 = Rp50.000, discount Rp10.000 (per unit × qty),
   not Rp5.000.
4. **Add a REGULAR product** (any barang, read its price).
   Expected: the product keeps its normal price, no discount line on it; the
   `Hemat diskon member` value stays Rp10.000.
5. **Add a service without a member price** (the other JASA).
   Expected: it shows its normal price with no `Diskon member` line; the
   `Hemat` value still only counts CUKUR KERAMAS.
6. **Remove the member** (clear the customer/member field).
   Expected: every price returns to normal (CUKUR KERAMAS Rp30.000 ×2 = Rp60.000),
   and the `Hemat diskon member` line disappears completely.
7. **Attach a member again.**
   Expected: the same discount as step 3, applied once (Rp10.000), not doubled.
8. **Open the payment sheet** (`Bayar`) and only read it.
   Expected: the same total and the same `Hemat diskon member Rp10.000` line,
   readable, not cut off by the keyboard or the screen edge. Close it without
   confirming.
9. **Leave Kasir for the main menu and come back.**
   Expected: the cart and the discount are still correct (not reset, not doubled).
10. **Riwayat.** Open the newest transaction that has a member discount, open its
    detail.
    Expected: the member discount is named there (`Diskon member` / `hemat`) and the
    numbers are consistent with the total.
11. **Try once with the phone rotated** (if the emulator allows) or at your
    persona's largest usable layout on the cart sheet and the payment sheet.
    Expected: no overlapping text, no cut rupiah amounts, every button reachable.

## Report

For each step: PASS or FAIL, the amounts, one screenshot number. Then list the
bugs in plain language, worst first. A discount that appears on a REGULAR product,
a doubled discount, a discount that survives removing the member, or a total that
does not match the discount shown are all serious bugs. An empty store list is
"store data empty", not a UI bug.
