# payouts

Pays each business what we owe it, on the next working day.

## It is 03:15, and the file did not leave

1. **See what became of it.** The first line shows the versions, the second what the job said tonight:

    ```sh
    pave app status payouts
    pave app logs payouts --component payout-file --since 1d
    ```

    You see `started`, but no `ended` and no `failed`? Then it still runs, and a line such as `The bank did not answer` says whom it waits for. Wait for its end, because a second run does not start beside it.

    What the other lines mean stands in [the runbook](https://github.com/pavedroads/product-api-payouts/blob/main/docs/when-it-fails.md), beside the code.

2. **A new version since the last good night?** Go back first:

    ```sh
    pave release rollback payouts --reason "The run of 02:30 failed"
    ```

    Pave says that there is no earlier version? That is so as long as only v1.0.0 was live. Then go on with the next step.

3. **The ledger does not answer?** Mend that first: [ledger](ledger.md). Without it nobody knows what we owe.

4. **The bank does not answer?** Wait until it does.

5. **Start the file again.** This run failed or was missed, so one person is enough. Nobody is paid twice:

    ```sh
    pave app start payouts/payout-file --reason "The run of 02:30 failed"
    ```

6. **Pave asks for a second person all the same, or the file fails again?** Then you need an approver of our team. [Our team file](https://github.com/pavedroads/company-org/blob/main/teams/settlement.yaml) says who they are. Write into the issue of the alarm what you saw, and whom you need.

    Everybody can read that issue. So write no business and no amount. Put no at sign before a name, because on GitHub it can belong to a stranger.

**Nobody answers?** Go back to bed. If a whole night is lost, no money is. The next file takes everything that we owe by then.

## Stop the next file

The books don't match, or the bank asks us to wait? One person may stop it, at any hour:

```sh
pave app pause payouts/payout-file --reason "The books do not match"
```

Not sure? Stop it. Late is better than wrong. A run that is under way stops too.

It stays stopped until a person types `pave app resume payouts/payout-file`. Then the file leaves at the next 02:30, with everything that we owe by then.

## What people notice

| What is wrong | The customer | The business |
|---|---|---|
| `payout-file` | nothing | its money comes later |
| `api` | nothing | merchant-app shows no payouts. The money comes all the same |
| `desk` | nothing | nothing. Only we miss it |

## Who calls it, and whom it calls

| Who | Way | What for |
|---|---|---|
| merchant-app | in, may `read` | shows a business its payouts |
| our own team | in, at `desk` only | the file of the day, and what did not work |
| ledger | out, from `payout-file` only | what do we owe, and what was paid |
| bank | out, from `payout-file` only | pays the businesses, and says what lies there |

## How a night goes

The numbers are those of [the drawing on our front page](README.md).

1. `payout-file` asks the ledger what we owe each business, and makes one payout for each that is owed £1 or more.
2. It keeps the file for five years, and sends it to the bank.
3. It writes each payout into the ledger.
4. It asks the bank how much is there now.
5. It gives this figure to the ledger.
6. At 06:00 `daily-check` compares the two.

Doors, goals and settings stand in its [app.yaml](https://github.com/pavedroads/product-api-payouts/blob/main/app.yaml).

## Who to ask

[Ask us](ask-us.md). At night, whoever is on call for all apps: [the rota](https://github.com/pavedroads/company-org/blob/main/rota.yaml).

## Not there yet

- The alarm at 03:15. It is written, and it has not rung for a real file yet.
- A phone that rings at night, and a way to wake our approvers. An alarm is an issue on GitHub that names whoever is on call. We read it in the morning.
- Bank holidays. The clock knows Monday to Friday and nothing else, so a file left on 28 December 2026 too.

The app went live on 25 December 2026 with v1.0.0. Nobody can go back before the second version is out. Its first file left on that day, and one of us started it by hand. The clock started one for the first time on 28 December 2026, at 02:30, and all 11 payouts were out within a second. [What runs today](https://pavedroads.github.io/company-handbook/look-up/what-runs-today/) says what else was seen.
