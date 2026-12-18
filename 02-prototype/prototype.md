# Prototype · Juno

## Build prompt

Build one screen: Juno's Monday top-5 RocketShip risk list as a table (Rank, Risk, Evidence, Impact, Owner, Next step), plus 'Held for you' and 'Needs clarification' lists, with an Approve button on each row. Use invented data only.

## Redo prompt

Every row must cite a Jira key or Slack thread ID. Move any risk without one to 'Needs clarification'. Add one row with two conflicting sources, marked CONFLICT.

## Constraint check fix

Show at most 5 rows and no preamble. Relabel each Approve button 'Send draft to PM'. No button may change a priority, assign an owner, or message a customer.

## What it demonstrates

Juno ranks RocketShip risks with cited sources, flags conflicts, and acts only through drafts the PM approves.
