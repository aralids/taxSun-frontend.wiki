A major selling point of taxSun is that you do not need to know anything about it to use it in your React/npm project. This is a tutorial on how to embed it such that it can interact with other tools on the same page. (To embed it otherwise, whereby it is independent of other features, simply fulfill steps 0-00.)

1. Download the component library with `npm install @aralids/react-taxsun`.

2. Decide what component will contain the taxSun plot - taxSun should have the same direct parent component as the tools it will affect and be affected by. For the rest of this tutorial, it will be assumed that the containing component is App.

3. Import taxSun in App.jsx/App.tsx: `import { TaxSun } from "@aralids/react-taxsun"`. Note that, for the minimalistic toolbar of taxSun to render properly, bootstrap should also be installed and imported: `import "bootstrap/dist/css/bootstrap.min.css"`.

4. In the return function of 