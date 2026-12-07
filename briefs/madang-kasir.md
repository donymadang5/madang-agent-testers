# Brief: madangpos (kasir POS, akun uji)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply. This brief
only narrows the goal.

## Account (test store, not a real shop)

- Login screen fields: `Username` and `Password`.
- Username: `tikitaka`
- Password: `tikitaka`

If the app rejects these credentials, stop and report the exact error text. Do not
try other accounts, do not create one, and do not use "Lupa password".

## Language

The app is Indonesian only. Judge labels in Indonesian; do not report "not
translated" as a bug. Reply in Indonesian in your report.

## Safety rules (a real store's data)

- **Never** tap anything that finishes a payment: `Bayar`, `Selesai`, `Konfirmasi`,
  `Cetak`, or any button on the payment sheet that confirms money. Opening the
  payment sheet to read it is fine; stop before confirming.
- Do not delete services, members, or transactions. Do not open `Pengaturan` items
  that save changes (`Simpan`), except where the goal below says so.
- Printing is impossible on an emulator: if a print dialog or printer picker
  appears, close it and say so in the report.

## Goal

As your persona (your phone size, font scale, theme and language settings):

1. Log in with the account above. Land on the main menu (drawer with tiles).
2. Open **Kasir**.
3. Add at least two **JASA** (service) items to the cart, for example a haircut or
   a wash. Note the price shown for each item and the cart total.
4. Attach a **member** to the transaction (look for a member icon/name near the top
   of the Kasir screen, or a member picker). Pick any member that already exists.
   If the store has no member, report that and skip to step 6.
5. After the member is attached, look at:
   - each cart line: is there a line reading `Diskon member −Rp…` (minus sign,
     rupiah amount) under the item?
   - the cart summary: is there a line reading `Hemat diskon member Rp…`?
   Read the numbers out loud in the report (item price, discount, total). Check
   that the total really went down by the discount amount.
   Then open the payment sheet (`Bayar`) **only to read it**, check the same
   discount lines are visible and not cut off, and close it without confirming.
6. Open **Riwayat** (history). Find the newest transaction that has a member
   discount, open its detail, and check that the discount is named there too
   (`Diskon member` / `hemat`). If no such transaction exists, say so.
7. With the member still attached, rotate the phone once (if the emulator allows)
   or change nothing; mainly check that nothing overlaps, no text is cut, no button
   is unreachable, and every rupiah amount is readable at your persona's font size.

## What to report

For each step: what you saw, screenshot number, and whether it looked right.
Report as bugs, with plain language:

- cut, overlapping or unreadable text (especially rupiah amounts and the discount
  lines), buttons hidden behind the keyboard or the bottom edge;
- a discount line that appears twice, disappears, or whose math does not add up;
- a member attached but no discount shown for a JASA item (or a discount shown for
  a non-JASA item);
- any screen where the app seems stuck, needs two taps, or lost the cart.

Not bugs: English words in log/technical dialogs, missing animations, an empty
service list on a store that has no services (report it as "store data empty", not
as a UI bug).
