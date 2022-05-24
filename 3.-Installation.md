## Requirements

In order to use OmniCourse, you'll need to install **Recharts** *and its dependencies* as your own dependencies:

```bash
yarn add react react-dom recharts
```

Additionally, OmniCourse is packaged as a set of **CommonJS modules** - so you'll need a JavaScript environment compatible with them; in particular, it works with [Webpack](https://webpack.js.org/) and equivalent bundling architectures.


## Installation

OmniCourse can be installed like any NPM package:

```
yarn add @giancosta86/omnicourse
```

Furthermore, it is written in **TypeScript**, so you can take advantage of type definitions & annotations.


## CSS styling

**The <OmniCourse /> tag, by itself, has no styling** - but it provides a convenient CSS stylesheet that you can import in your bundler or stylesheet processor:

> @giancosta86/omnicourse/dist/OmniCourse.css

In this case, you can still override the defaults by adding your own CSS rules after importing the predefined stylesheet.