# A

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300}}}%%
flowchart TD
    personal{{"Personal deck you'll<br>reshuffle frequently<br>during the game?"}}
    bigger{{"Discard pile much bigger<br>than the Draw pile?"}}
    helpers{{"Any people willing<br>to help shuffle<br>some cards?"}}
    stacks{{"More than<br>one stack?"}}
    grid["<b>Grid</b>"]
    merge["Merge them arbitrarily"]
    split["<b>Split</b> into fragments,<br>one per person"]
    shuffle["Shuffle each fragment,<br>by hand or with <b>Scatter</b>"]
    suit["Merge or cut piles to suit,<br>but don't merge the<br>Draw pile, or piles from<br>the same fragment"]
    interleave["<b>Interleave</b>"]
    done(["Done"])

    personal -- Yes --> grid
    personal -- No --> bigger
    bigger -- Yes --> merge --> helpers
    bigger -- No --> helpers
    helpers -- Yes --> split --> shuffle
    helpers -- "No, so it's all<br>one fragment" --> shuffle
    shuffle --> suit --> stacks
    stacks -- Yes --> interleave --> done
    stacks -- No --> done
```
