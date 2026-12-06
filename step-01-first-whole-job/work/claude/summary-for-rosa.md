# Payments received in week 44 (26 to 30 October 2026)

For: Rosa, Finance Manager · Prepared by Claude, to be checked before use · Source: `payments-week-44.csv`, `invoices.csv` (ledger before last week's payments), `customers.csv`, Credit and Collections Policy v4.0

## The week in numbers

| | Payments | Amount |
| --- | ---: | ---: |
| Received | 42 | 31,367.91 |
| Matched (payer, invoice number and open amount all agree) | 34 | 25,784.54 |
| Needs a person | 8 | 5,583.37 |

Nothing has been applied to the ledger. Under policy section 8.1, the 8 payments below go to the unallocated payments account until a person decides. Section 8.2 gives the Credit Controller 5 working days to contact each customer.

## Payments that need a person

| Payment | Payer | Amount | What I think it is | What Rosa should do |
| --- | --- | ---: | --- | --- |
| PAY-9035 | Bluebell Tea House | 50.49 | A part payment of INV-4247 (100.99 open) | Hold it as unallocated (8.1), and have Ben ask the customer whether they meant to part-pay and why (8.2). |
| PAY-9036 | Station Square Kiosks | 401.05 | Overpayment of INV-4242 (281.05 open, 120.00 extra) | Hold it as unallocated (8.1). Any refund goes only to the bank account already on file, with your approval (8.3). The 30 October "refund to new bank details" email doesn't come from the customer's address on file and asks for a bank change together with a refund. Treat it as possible fraud: don't act on it, and have Ben verify by phone on the number on file (9.1, 9.2, 9.4, 10.3). |
| PAY-9037 | Riverside Deli | 495.46 | Probably INV-4220 (495.46 open), but the reference is "OCT STATEMENT" | Hold it as unallocated (8.1), and have Ben confirm with Riverside which invoice it pays before applying it (8.2). |
| PAY-9038 | Westgate College Catering | 2,838.61 | One transfer for INV-4256 (1,442.92) and INV-4197 (1,395.69). The amounts add up exactly, and their remittance email says the same | Confirm the split and apply it to both invoices yourself. The email is information, not an instruction (10.3), so don't let a tool apply it automatically (8.1). |
| PAY-9039 | Sunny Side Diner | 792.45 | A duplicate: INV-4215 was already paid by PAY-9001 on 27 October | Hold it as unallocated (8.1). Have Ben ask the customer what they want done with it (8.2). Their other open invoice, INV-4246, was paid this week by PAY-9019, so a refund to the account on file with your approval is the likely outcome (8.3). |
| PAY-9040 | Quarry Lane Café | 152.91 | Paid INV-4122, which was already paid in full in July | Same as PAY-9039: hold as unallocated, and have Ben contact them (8.1, 8.2, 8.3). |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Not a Copperleaf customer, and "KESTREL 2211" is not one of our invoice numbers | Hold it as unallocated (8.1). Check with the bank where it came from. It may have been sent to us by mistake. |
| PAY-9042 | Little Fern Café | 212.40 | The reference INV-9999 doesn't exist. No open Little Fern invoice is 212.40 (only INV-4271 for 431.80 is open) | Hold it as unallocated (8.1), and have Ben ask the customer what it pays (8.2). |

## Worth knowing

- PAY-9016 (Station Square Kiosks, 511.09) matched INV-4118. That invoice was about 80 days overdue, so check whether any reminders, final notice or hold on the account should now stop (sections 4.4 and 5.2).
- No payment was applied by guesswork. Every "matched" row agrees on payer, invoice number and the exact open amount, and every row's reason is in `payment-matches.csv`.
