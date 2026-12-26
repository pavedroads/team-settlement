# ledger

Knows whose money is whose. Every movement of money is written down here, once and for good.

## It fails. What now?

1. **A new version in the last days?** `pave app status ledger` says so. Then go back first. You need no approval:

    ```sh
    pave release rollback ledger --reason "calls fail"
    ```

    Pave says that there is no earlier version? That is so as long as only v1.0.0 was live. Then stop what does harm: `pave app pause ledger`.

2. **`api` is down?** Cafés go on selling. Payments and refunds keep their messages and send them later, so nothing is lost. You have until 02:30. Then `payout-file` asks what we owe, and without the ledger nobody is paid.

3. **`daily-check` says that the books don't match?** Read its sentence: which figure, and by how much. Then use the table below.

    ```sh
    pave app logs ledger --component daily-check --since 1d
    ```

4. **None of these?** Open [the runbook](https://github.com/pavedroads/product-api-ledger/blob/main/docs/when-it-fails.md), beside the code.

| The bank has | Often it is | Look at |
|---|---|---|
| more than our books, as much as one payment | a payment that is not written down yet | `recorder` in [payments](https://github.com/pavedroads/team-checkout/blob/main/payments.md) |
| more than our books, as much as one refund | a refund that is still on its way | `sent` in [refunds](https://github.com/pavedroads/team-checkout/blob/main/refunds.md) |
| less than our books, as much as one payment around 02:30 | a payment that the card processor confirmed late | nothing. It is right after the next payout |
| less than our books, as much as one refund | a refund that went out, and is not written down yet | `asked` in [refunds](https://github.com/pavedroads/team-checkout/blob/main/refunds.md) |
| less than our books, and none of these fits | money left, and nobody wrote it down | [Stop the next payout file](payouts.md#stop-the-next-file), and tell us at once |

**The sentence says that an entry does not add up to nought?** Our program can't write such an entry, so somebody was in the database. Change nothing. [Stop the next payout file](payouts.md#stop-the-next-file), and tell Security [in private](https://github.com/pavedroads/.github/blob/main/SECURITY.md).

**Is the cause mended?** Then start the check again: `pave app start ledger/daily-check`. It compares with the bank's figure from the last payout. So what was on its way at that moment is right only after the next payout.

**Never write an entry only to make the check green.** First we have to know what happened.

## What people notice

- **The customer:** nothing.
- **The business:** nothing by day. If we are not back by 02:30, its money comes later.

## Who calls it, and whom it calls

| Who | Way | What for |
|---|---|---|
| payments | in, may `write` | each payment, with our fee |
| refunds | in, may `write` | each refund, and each one that failed |
| payouts | in, may `read` and `write` | what we owe, what was paid, and the bank's figure |

It calls nobody.

## How an entry looks

A customer pays £10.00 in a café. Our fee is 19 pence.

| Account | Pence |
|---|---|
| `bank` | 1000 |
| the café | -981 |
| `fees` | -19 |
| together | 0 |

`bank` is what lies at the bank. A minus says whose it is: 981 pence belong to the café, 19 to us. An entry that is not zero together is refused.

## Good to know

- The program can add an entry, and nothing else. It can't change or delete one.
- An entry has the name of what it is about, such as `payment:pay_...`. The same entry sent twice is there once.
- Doors, goals and settings stand in its [app.yaml](https://github.com/pavedroads/product-api-ledger/blob/main/app.yaml).

## Who to ask

[Ask us](ask-us.md). At night, whoever is on call for all apps: [the rota](https://github.com/pavedroads/company-org/blob/main/rota.yaml).

## Not there yet

- A phone that rings at night. An alarm is an issue on GitHub, and it names whoever is on call.
- The alarm for slow calls. It is written, and nobody has seen it ring.

The app went live on 25 December 2026 with v1.0.0. Nobody can go back before the second version is out. At 06:00 `daily-check` began by its own clock for the first time, and the bank had exactly what our book says. [What runs today](https://pavedroads.github.io/company-handbook/look-up/what-runs-today/) says what else was seen.
