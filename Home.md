### Code concepts and organizaton

business grouping
- like games, vendors.
- These are things that belong to the 'convention logic' space. 
- They won't be reused elsewhere; they are self-contained and fully replaceable
- They probably have many parts within them.
- Examples:
  - games
    - index.js
      - this is the component that you call to do all the games stuffs
        ```
          import GamesList from ../components/games/index.js
          <GamesList />
        ```
      - it imports the styles for games and passes them to subcomponents
      - it exports itself as default
    - GameListing.js
      - example component that gameslist might call
      - takes styles as a prop
      - this one would list one game
    - GameDetails.js
      - another example. This one would list all the details about one game
    - Questions:
      - what if you needed to show a game elsewhere? But not the whole gameslist view? you'd have to import styles for games and pass them down into the small game component?
      - how does building links work?
        - does the top level routing thing need to know about GameDetails to link to it properly?
        - would GameDetails need to know about locations to link to its location?
      - where does data fetching happen?

component
- reusable useful thing.
- Examples:
  - promo
  - title/description (perhaps as two separate)
    - used in games and also events

Screens:
- react native thing.
- this is what is routed to
- how do subscreens?

styles:
- common
  - lives in ... utils/common.styles.js ?
  - Name these according to their function, not their values.
  - export each one as a separate sheet
  - import the ones that are needed.
  - Examples:
    - theme.js - colors, sizes, fonts. 
    - layout.js - padding, margins
- business
  - live in [component]/styles.js
  - probably import from utils/common.styles.js
  - imported into index.js and passed down to subcomponents as `style` prop
- component styling
  - see business, works the same except subcomponents less likely


Questions:
- Where do layouts go?

#### Current proposed layout of code
```
src
  components
    games
      index.js
      styles.js
      ... other components as needed
    ...
  utils
    components
      title
        index.js
        styles.js
      ...
    styles
      common.styles.js
```
