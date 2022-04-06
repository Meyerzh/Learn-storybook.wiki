Welcome to the Learn-storybook wiki!

## Use scss
https://storybook.js.org/docs/react/addons/introduction#preset-addons
https://github.com/storybookjs/presets/tree/master/packages/preset-scss

### Basic usage
```
npm install @storybook/preset-scss css-loader sass sass-loader style-loader --save-dev
```

Then add the following to .storybook/main.js:
```
module.exports = {
  addons: ['@storybook/preset-scss'],
};
```

https://storybook.js.org/docs/react/configure/webpack#extending-storybooks-webpack-config

https://stackoverflow.com/questions/45660679/import-scss-file-with-storybook
