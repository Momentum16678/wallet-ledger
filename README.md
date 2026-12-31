# Wallet ledger

Phase 1 (weeks 1 to 3): SQL without the ORM, and stronger TypeScript.
Rule: build without tutorials. Look things up while you build.

## Setup
1. Install PostgreSQL and create a database called `wallet_ledger`.
2. Copy `.env.example` to `.env` and put your password in it.
3. `npm run dev` to check the project runs.

## Mini build
1. Set up: PostgreSQL, Node project, `pg`. No framework.
2. Tables (`sql/schema.sql`):
   - `accounts`: id, owner name, balance in kobo as a whole number
   - `transfers`: sender, receiver, amount, time
   - a rule so a balance can never go below zero
3. `transfer()` (`src/transfer.ts`), inside one database transaction:
   - lock both accounts
   - check the sender has enough
   - debit one, credit the other
   - save a row in `transfers`
   - commit, or roll everything back if any step fails
4. Stress test (`src/stress-test.ts`): give a few accounts NGN 10,000 each and fire
   50 random transfers at once. No balance is negative and the total is unchanged.

If you hit a deadlock, work out why before looking up the fix.

## Done when
- [ ] I can write a running-balance query with a window function without looking it up
- [ ] I can explain what goes wrong when two transfers hit one account at once, and show the fix
- [ ] My 50-transfer script passes every time
- [ ] I can read EXPLAIN ANALYZE output and say whether an index was used

## Weekly routine
| Day | Time | What |
| --- | --- | --- |
| Mon | 1.5h | Learn |
| Tue | 1.5h | Build |
| Wed | 1.5h | Learn |
| Thu | 1.5h | Build |
| Sat | 3h | Long build, update README |
| Sun | 30m | Review the week |
