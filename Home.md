### Code concepts and organization

* Concepts
  * [Features](#Features)
  * [Components](#Components)
  * [Screens](#Screens)
  * [Styles](#Styles)
* Other
  * [Questions](#Questions)
  * [Current proposed layout of code](#current-proposed-layout-of-code)

#### Features
- like games, vendors.
- These are business objects that belong to the 'convention logic' space. 
- They won't be reused elsewhere; they are self-contained and fully replaceable
- They probably have many parts within them.
- Their names are capitalized. ????
- Examples:
  - `src/features/Games`
    - `Games.index.js`
      - this is the component that you call to do all the games stuffs
        ```
          import GamesList from ../features/Games/Games.index.js
          <GamesList />
        ```
      - it imports the styles for games and passes them to subcomponents
      - it exports itself as default
    - `GameListing.js`
      - example component that gameslist might call
      - takes styles as a prop
      - this one would list one game
    - `GameDetails.js`
      - another example. This one would list all the details about one game
    - Questions:
      - what if you needed to show a game elsewhere? But not the whole gameslist view? you'd have to import styles for games and pass them down into the small game component?
      - how does building links work?
        - does the top level routing thing need to know about GameDetails to link to it properly?
        - would GameDetails need to know about locations to link to its location?
      - where does data fetching happen?

#### Components
- reusable useful things.
- Examples:
  - promo
  - AppText (with basic default styling)
  - TitleText (with title default styling)

#### Screens
- react native thing.
- this is what is routed to
- how do subscreens?
- are we using these any more or trying to get rid of them?

#### Styles
- common
  - lives in `utils/common.styles.js`
  - Name these according to their function, not their values.
  - export each one as a separate sheet
  - import the ones that are needed.
  - Examples:
    - theme.js - colors, sizes, fonts. 
    - layout.js - padding, margins
- features
  - live in `src/features/[feature]/[feature].styles.js`
  - probably import from `utils/common.styles.js`
  - imported into `[feature].index.js` and passed down to subcomponents as `style` prop
- component styling
  - see business, works the same except subcomponents less likely

#### Questions
- Where do layouts go?
- WTF are the capitalization rules? For files? For variables? Can we please lay out a standard I can follow?

#### Current proposed layout of code
```
src
  features
    Games
      Games.index.js
      Games.styles.js
      ... other components as needed
    ...
  utils
    components
      title
        title.index.js
        title.styles.js
      ...
    styles
      common.styles.js
```
