## Method to follow

When changing anything, run at least one test before and after the change. Keep each change as small as possible and make a note the impact on performance.

## Latest findings

The performance degrades over time, as the game runs. It starts with a decent framerate of 20fps but falls to about 15fps once most of the mobs are dead.

![performance degrades](https://raw.githubusercontent.com/wiki/ebabel-eu/population-life-cycles/assets/framerate-degrades-over-time.png)

## Memory profiling

One possible lead to a cause of lag: in Profiles tab, see heap snapshots. Too much memory is being used by the game.

### 99 Orcs

Test:

1. start a default population and take a memory heap snapshot. Size is 19.2 MB in Chrome, on a MacBook Pro.
2. add 99 orcs and take another memory heap snapshot: Size is now 60.2 MB, three times larger.

Result:

- The non performant code (develop branch) jumps from 19.2MB to 60.2MB (3 times larger) when adding 99 orcs.
- The performant code on production (gh-pages branch) remains around 12MB when adding 99 orcs, i.e. there is no noticeable impact when scaling the number of mobs added to the game.

### 500 Orcs

The performant code can handle a population of 500 orcs smoothly. The memory snapshot size goes from 12MB to 13MB and stays at 13MB, so it's stable. This is a very small increase in size compare to the non-performant code.

## Memory heap profiling

To better understand heap snapshots, read https://developer.chrome.com/devtools/docs/memory-analysis-101

Go further with the analysis with https://developer.chrome.com/devtools/docs/heap-profiling

## Chrome DevTools documentation

The latest Chrome DevTools documentation is at https://developers.google.com/web/tools/chrome-devtools/

## CodeSchool course on front-end performance analysis

CodeSchool has a course on performance analysis using chrome profiling: https://www.codeschool.com/courses/discover-devtools

## Code that may cause performance issues (to be confirmed)

Possible issues that damage the performance:

- world has a window object that is very large (whole native window object)
- each mob has a world object (large too)
- mob.destination doesn't need a whole tile object, only a copy of some properties

## React.js optimization

React.js optimization:
https://facebook.github.io/react/docs/optimizing-performance.html

### Decide if the component should really update

In certain situations, like when the state has no mobs alive, it would be safe to override the app.jsx with 

```
shouldComponentUpdate(nextProps, nextState) {
  if (this.state.mobs.length !== nextState.mobs.length) {
    return true;
  }

  if (this.state.mobs.length > 0) {
    return true;
  }

  if (nextState.mobs.length > 0) {
    return true;
  }

  return false;
}
```

### Webpack production build for React.js

Make it possible to use a Production build for testing instead of always using the Development build:

```
new webpack.DefinePlugin({
  'process.env': {
    NODE_ENV: JSON.stringify('production')
  }
}),
new webpack.optimize.UglifyJsPlugin()
```

## UI memory usage

The scrollable log is using 1.7 MB of memory, which is a lot more than any of the other UI elements in the interface. See [screenshot](https://raw.githubusercontent.com/wiki/ebabel-eu/population-life-cycles/assets/log-ui-uses-memory.png) below.

![log ui uses too much memory](https://raw.githubusercontent.com/wiki/ebabel-eu/population-life-cycles/assets/log-ui-uses-memory.png)

## Detached DOM tree

Despite the production code being performant, it can be further optimized because it lists detached DOM tree elements.

These elements gives clues that a [DOM leak is happening](https://developer.chrome.com/devtools/docs/heap-profiling#views_dom). See screenshot of production (performant) below.

![leak pointed at by detached DOM tree](https://raw.githubusercontent.com/wiki/ebabel-eu/population-life-cycles/assets/detached-dom-tree.png)

## Canvas optimization

https://www.html5rocks.com/en/tutorials/canvas/performance/

## Final note: beyond client side rendering performance

Although this investigation is focused on client-side rendering, other optimization with the network and file format should be kept on the backburner and not entirely forgotten. See https://www.voorhoede.nl/en/blog/why-our-website-is-faster-than-yours/