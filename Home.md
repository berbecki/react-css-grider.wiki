Welcome to the react-css-grider wiki!

In my opinion the best model to learn CSS Grid is learning by scenarios. Scenarios can show us how CSS Grid works by real examples. Additionally we have special context - React's context.

Instal first:
```text
$ npm i react-css-grider
```

```text
$ yarn add react-css-grider
```
and import then

```javascript
import { Grid, GridItem, PH } from 'react-css-grider'
```

### Scenarios

I. I want to have 16 columns layout


```jsx
<Grid columns={16}></Grid>
```

II. I want to have 6 column layout in my first container and 5 columns layout inside second

```jsx
<div>
   <Grid columns={6}></Grid>
</div>
<div>
   <Grid columns={5}></Grid>
</div>
```