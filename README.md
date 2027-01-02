*Some decks are too big to riffle. Even when the deck does fit in your hands, your riffle likely doesn't fit the mathematical models. So leave nothing to chance… 😏*

Tools to help you shuffle decks IRL.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300}}}%%
flowchart TD
    personal{{"Personal deck you'll<br>reshuffle frequently<br>during the game?"}}
    bigger{{"Discard pile much bigger<br>than the Draw pile?"}}
    helpers{{"Any people willing<br>to help shuffle<br>some cards?"}}
    stacks{{"More than<br>one stack?"}}
    grid["<b>Grid</b>"]
    merge["Merge them arbitrarily"]
    split["<b>Split</b>* into fragments,<br>one per person"]
    shuffle["Shuffle each fragment,<br>by hand or with <b>Scatter</b>"]
    suit["Merge or cut piles<br>however you like, but<br>don't merge the Draw pile,<br>or any that Scatter<br>says not to"]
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

\* If you're not tossing your Draw pile into your Discard pile, you can arbitrarily cut instead of using Split. The final Interleave makes that fair, but you can't merge _any_ piles before it.

- [How to use them](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/readme.html)
- [Scatter](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/scatter.html)
- [Split](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/split.html)
- [Grid](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/grid.html)
- [Interleave](https://htmlpreview.github.io/?https://github.com/nfrisby/shuffling-tools/blob/main/interleave.html)

Developed from scratch in collaboration with Claude Opus 5.6 xhigh.
