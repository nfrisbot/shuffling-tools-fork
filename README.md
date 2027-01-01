*Some decks are too big to riffle. Even when the deck does fit in your hands, your riffle likely doesn't fit the mathematical models. So leave nothing to chance… 😏*

Tools to help you shuffle decks IRL.

```mermaid
flowchart TD
    personal{{"Personal deck that<br>churns during the game?"}}
    bigger{{"Discard pile much bigger<br>than the Draw pile?"}}
    helpers{{"Any helpers?"}}
    draw{{"Still have a separate<br>Draw pile?"}}
    grid["<b>Grid</b>"]
    merge["Merge them arbitrarily"]
    solo["<b>Solo Scatter</b>"]
    coop["<b>Co-op Scatter</b><br>Each helper shuffles their share, by hand or via Solo Scatter"]
    interleave["<b>Interleave</b><br>First cut each pile, without mixing the two, so that everyone has one stack in hand and maybe a smaller one on the table"]
    done(["Done"])

    personal -- Yes --> grid
    personal -- No --> bigger
    bigger -- Yes --> merge --> helpers
    bigger -- No --> helpers
    helpers -- No --> solo --> draw
    helpers -- Yes --> coop --> draw
    draw -- Yes --> interleave --> done
    draw -- No --> done
```

- [How to use them](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/readme.html)
- [Scatter](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/scatter.html)
- [Grid](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/grid.html)
- [Interleave](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/interleave.html)

Developed from scratch in collaboration with Claude Opus 5.6 xhigh.
