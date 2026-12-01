# CardsData

Every version of the Altered card referential, published by CardApi: one commit and one `vN` tag per release.
Generated: do not edit by hand, changes go through CardApi (website admin).

- `data/csv/*.csv`: referentials, families, effect fragments, lore.
- `data/csv/NonUnique/{SET}/`: common / rare / exalted prints and their effect lines.
- `data/csv/Unique/{SET}/{FACTION}/`: unique prints and their effect lines, sharded per faction to keep every
  file under GitHub's 100 MB limit.
- `data/formats/`: deck formats (DeckApi's `formats.json`: rules, ban lists, seasons) and the Frontier pools
  (`frontier.sNN.json`), the same files CardApi publishes to the public bucket.

An effect line has no main / echo slot: its trigger (`EffectFragments.Slot`) says which one it is.
