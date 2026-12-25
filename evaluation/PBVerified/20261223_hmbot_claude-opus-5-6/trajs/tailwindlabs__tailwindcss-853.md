# tailwindlabs__tailwindcss-853

Local evaluation result: resolved.

Submitted patch SHA-256: `a55168013535b93eef8a72f4d9aac6d970294752d815f138ffc2bec79a3b28e3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; ls; cat package.json; grep -rn "corePlugins\|configurePlugins" --include=* . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=dist -I | cut -c1-200 | head -60
~~~

**Result 1**

~~~
exit code 0, 0.3s
daea662 Merge pull request #852 from tailwindcss/global-variants
f0bc35a Support configuring a single list of variants to apply to all relevant plugins
43f63bf Merge pull request #849 from tailwindcss/disable-all-core-plugins
27cef23 Support disabling all corePlugins with corePlugins: false
4f58205 Merge pull request #847 from tailwindcss/remove-perfectionist-dependency
LICENSE
README.md
__tests__
base.css
components.css
defaultConfig.js
defaultTheme.js
dist
jest
lib
node_modules
package-lock.json
package.json
src
stubs
tailwind.css
utilities.css
yarn.lock
{
  "name": "tailwindcss",
  "version": "1.0.0-beta.4",
  "description": "A utility-first CSS framework for rapidly building custom user interfaces.",
  "license": "MIT",
  "main": "lib/index.js",
  "style": "dist/tailwind.css",
  "repository": "https://github.com/tailwindcss/tailwindcss.git",
  "bugs": "https://github.com/tailwindcss/tailwindcss/issues",
  "homepage": "https://tailwindcss.com",
  "bin": {
    "tailwind": "lib/cli.js"
  },
  "contributors": [
    "Adam Wathan <[email removed]>",
    "Jonathan Reinink <[email removed]>",
    "David Hemphill <[email removed]>"
  ],
  "scripts": {
    "prebabelify": "rimraf lib",
    "babelify": "babel src --out-dir lib --copy-files",
    "prepare": "npm run babelify && babel-node src/build.js",
    "style": "eslint .",
    "test": "jest && eslint ."
  },
  "devDependencies": {
    "@babel/cli": "^7.0.0",
    "@babel/core": "^7.0.0",
    "@babel/node": "^7.0.0",
    "@babel/preset-env": "^7.0.0",
    "babel-jest": "^24.3.1",
    "clean-css": "^4.1.9",
    "eslint": "^5.15.1",
    "eslint-config-postcss": "^2.0.2",
    "eslint-config-prettier": "^4.1.0",
    "eslint-plugin-prettier": "^3.0.1",
    "jest": "^24.3.1",
    "prettier": "^1.7.4",
    "rimraf": "^2.6.3"
  },
  "dependencies": {
    "autoprefixer": "^9.4.5",
    "bytes": "^3.0.0",
    "chalk": "^2.4.1",
    "fs-extra": "^7.0.1",
    "lodash": "^4.17.11",
    "node-emoji": "^1.8.1",
    "normalize.css": "^8.0.1",
    "postcss": "^7.0.11",
    "postcss-functions": "^3.0.0",
    "postcss-js": "^2.0.0",
    "postcss-nested": "^4.1.1",
    "postcss-selector-parser": "^6.0.0",
    "pretty-hrtime": "^1.0.3"
  },
  "browserslist": [
    "> 1%"
  ],
  "babel": {
    "presets": [
      [
        "@babel/preset-env",
        {
          "targets": {
            "node": "8.9.0"
          }
        }
      ]
    ]
  },
  "jest": {
    "setupFilesAfterEnv": [
      "<rootDir>/jest/customMatchers.js"
    ],
    "testPathIgnorePatterns": [
      "<rootDir>/__tests__/fixtures/"
    ]
  },
  "engines": {
    "node": ">=8.9.0"
  }
}
./lib/corePlugins.js:73:var _configurePlugins = _interopRequireDefault(require("./util/configurePlugins"));
./lib/corePlugins.js:76:  corePlugins: corePluginConfig
./lib/corePlugins.js:78:  return (0, _configurePlugins.default)(corePluginConfig, {
./lib/processTailwindFeatures.js:15:var _corePlugins = _interopRequireDefault(require("./corePlugins"));
./lib/processTailwindFeatures.js:21:    const processedPlugins = (0, _processPlugins.default)([...(0, _corePlugins.default)(config), ...config.plugins], config);
./src/corePlugins.js:68:import configurePlugins from './util/configurePlugins'
./src/corePlugins.js:70:export default function({ corePlugins: corePluginConfig }) {
./src/corePlugins.js:71:  return configurePlugins(corePluginConfig, {
./src/processTailwindFeatures.js:11:import corePlugins from './corePlugins'
./src/processTailwindFeatures.js:17:    const processedPlugins = processPlugins([...corePlugins(config), ...config.plugins], config)
./__tests__/applyAtRule.test.js:5:import corePlugins from '../src/corePlugins'
./__tests__/applyAtRule.test.js:11:  corePlugins(resolvedDefaultConfig),
./__tests__/applyAtRule.test.js:216:  return run(input, config, processPlugins(corePlugins(config), config).utilities).then(result => {
./__tests__/applyAtRule.test.js:240:  return run(input, config, processPlugins(corePlugins(config), config).utilities).then(result => {
./__tests__/configurePlugins.test.js:1:import configurePlugins from '../src/util/configurePlugins'
./__tests__/configurePlugins.test.js:10:  const configuredPlugins = configurePlugins(
./__tests__/configurePlugins.test.js:27:  const configuredPlugins = configurePlugins(false, plugins)
./stubs/defaultConfig.stub.js:444:  corePlugins: {},

~~~

#### 2. bash

~~~
cd /testbed; cat src/corePlugins.js src/util/configurePlugins.js __tests__/configurePlugins.test.js src/processTailwindFeatures.js; git log --oneline -- src/util/configurePlugins.js __tests__/configurePlugins.test.js; git log --oneline -S"corePlugins" | head -20
~~~

**Result 2**

~~~
exit code 0, 0.4s
import preflight from './plugins/preflight'
import container from './plugins/container'
import appearance from './plugins/appearance'
import backgroundAttachment from './plugins/backgroundAttachment'
import backgroundColor from './plugins/backgroundColor'
import backgroundPosition from './plugins/backgroundPosition'
import backgroundRepeat from './plugins/backgroundRepeat'
import backgroundSize from './plugins/backgroundSize'
import borderCollapse from './plugins/borderCollapse'
import borderColor from './plugins/borderColor'
import borderRadius from './plugins/borderRadius'
import borderStyle from './plugins/borderStyle'
import borderWidth from './plugins/borderWidth'
import cursor from './plugins/cursor'
import display from './plugins/display'
import flexDirection from './plugins/flexDirection'
import flexWrap from './plugins/flexWrap'
import alignItems from './plugins/alignItems'
import alignSelf from './plugins/alignSelf'
import justifyContent from './plugins/justifyContent'
import alignContent from './plugins/alignContent'
import flex from './plugins/flex'
import flexGrow from './plugins/flexGrow'
import flexShrink from './plugins/flexShrink'
import float from './plugins/float'
import fontFamily from './plugins/fontFamily'
import fontWeight from './plugins/fontWeight'
import height from './plugins/height'
import lineHeight from './plugins/lineHeight'
import listStylePosition from './plugins/listStylePosition'
import listStyleType from './plugins/listStyleType'
import margin from './plugins/margin'
import maxHeight from './plugins/maxHeight'
import maxWidth from './plugins/maxWidth'
import minHeight from './plugins/minHeight'
import minWidth from './plugins/minWidth'
import negativeMargin from './plugins/negativeMargin'
import objectFit from './plugins/objectFit'
import objectPosition from './plugins/objectPosition'
import opacity from './plugins/opacity'
import outline from './plugins/outline'
import overflow from './plugins/overflow'
import padding from './plugins/padding'
import pointerEvents from './plugins/pointerEvents'
import position from './plugins/position'
import inset from './plugins/inset'
import resize from './plugins/resize'
import boxShadow from './plugins/boxShadow'
import fill from './plugins/fill'
import stroke from './plugins/stroke'
import tableLayout from './plugins/tableLayout'
import textAlign from './plugins/textAlign'
import textColor from './plugins/textColor'
import fontSize from './plugins/fontSize'
import fontStyle from './plugins/fontStyle'
import textTransform from './plugins/textTransform'
import textDecoration from './plugins/textDecoration'
import fontSmoothing from './plugins/fontSmoothing'
import letterSpacing from './plugins/letterSpacing'
import userSelect from './plugins/userSelect'
import verticalAlign from './plugins/verticalAlign'
import visibility from './plugins/visibility'
import whitespace from './plugins/whitespace'
import wordBreak from './plugins/wordBreak'
import width from './plugins/width'
import zIndex from './plugins/zIndex'

import configurePlugins from './util/configurePlugins'

export default function({ corePlugins: corePluginConfig }) {
  return configurePlugins(corePluginConfig, {
    preflight,
    container,
    appearance,
    backgroundAttachment,
    backgroundColor,
    backgroundPosition,
    backgroundRepeat,
    backgroundSize,
    borderCollapse,
    borderColor,
    borderRadius,
    borderStyle,
    borderWidth,
    cursor,
    display,
    flexDirection,
    flexWrap,
    alignItems,
    alignSelf,
    justifyContent,
    alignContent,
    flex,
    flexGrow,
    flexShrink,
    float,
    fontFamily,
    fontWeight,
    height,
    lineHeight,
    listStylePosition,
    listStyleType,
    margin,
    maxHeight,
    maxWidth,
    minHeight,
    minWidth,
    negativeMargin,
    objectFit,
    objectPosition,
    opacity,
    outline,
    overflow,
    padding,
    pointerEvents,
    position,
    inset,
    resize,
    boxShadow,
    fill,
    stroke,
    tableLayout,
    textAlign,
    textColor,
    fontSize,
    fontStyle,
    textTransform,
    textDecoration,
    fontSmoothing,
    letterSpacing,
    userSelect,
    verticalAlign,
    visibility,
    whitespace,
    wordBreak,
    width,
    zIndex,
  })
}
export default function(pluginConfig, plugins) {
  return Object.keys(plugins)
    .filter(pluginName => {
      return pluginConfig !== false && pluginConfig[pluginName] !== false
    })
    .map(pluginName => {
      return plugins[pluginName]()
    })
}
import configurePlugins from '../src/util/configurePlugins'

test('setting a plugin to false removes it', () => {
  const plugins = {
    fontSize: () => 'fontSize',
    display: () => 'display',
    backgroundPosition: () => 'backgroundPosition',
  }

  const configuredPlugins = configurePlugins(
    {
      display: false,
    },
    plugins
  )

  expect(configuredPlugins).toEqual(['fontSize', 'backgroundPosition'])
})

test('passing only false removes all plugins', () => {
  const plugins = {
    fontSize: () => 'fontSize',
    display: () => 'display',
    backgroundPosition: () => 'backgroundPosition',
  }

  const configuredPlugins = configurePlugins(false, plugins)

  expect(configuredPlugins).toEqual([])
})
import _ from 'lodash'
import postcss from 'postcss'

import substituteTailwindAtRules from './lib/substituteTailwindAtRules'
import evaluateTailwindFunctions from './lib/evaluateTailwindFunctions'
import substituteVariantsAtRules from './lib/substituteVariantsAtRules'
import substituteResponsiveAtRules from './lib/substituteResponsiveAtRules'
import substituteScreenAtRules from './lib/substituteScreenAtRules'
import substituteClassApplyAtRules from './lib/substituteClassApplyAtRules'

import corePlugins from './corePlugins'
import processPlugins from './util/processPlugins'

export default function(getConfig) {
  return function(css) {
    const config = getConfig()
    const processedPlugins = processPlugins([...corePlugins(config), ...config.plugins], config)

    return postcss([
      substituteTailwindAtRules(config, processedPlugins),
      evaluateTailwindFunctions(config),
      substituteVariantsAtRules(config, processedPlugins),
      substituteResponsiveAtRules(config),
      substituteScreenAtRules(config),
      substituteClassApplyAtRules(config, processedPlugins.utilities),
    ]).process(css, { from: _.get(css, 'source.input.file') })
  }
}
27cef23 Support disabling all corePlugins with corePlugins: false
e99753b Update plugins to source their config themselves
44bccca Fix code style
4c2be2a Test custom core plugin config overrides default core plugin config
4afb9e4 Test core plugins fall back to a default config
c84b188 Fix code style
b5806c8 Test overriding a core plugin's config
ed20e59 Test that setting a plugin to false in corePlugins disables it
7ec4b11 Ripped out the code no longer needed
92b3b0c Updated CLI init commend
e99753b Update plugins to source their config themselves
9a3eee5 Don't handle preflight separately in corePlugins
690c7f2 Convert preflight to plugin
3fbd6b3 Disable plugins using corePlugins instead of variants
95bb283 Rename defaultPlugins to corePlugins

~~~

#### 3. bash

~~~
cd /testbed; cat src/util/resolveConfig.js; sed -n 435,460p stubs/defaultConfig.stub.js; git show f0bc35a 27cef23 --stat -p | head -250; ls __tests__; cat .gitignore; git ls-files | grep -iE "changelog|\.d\.ts|^lib|^dist" | head; grep -n "^test\|Array" __tests__/resolveConfig.test.js; cat __tests__/customConfig.test.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
import mergeWith from 'lodash/mergeWith'
import isFunction from 'lodash/isFunction'
import defaults from 'lodash/defaults'
import map from 'lodash/map'
import get from 'lodash/get'

function value(valueToResolve, ...args) {
  return isFunction(valueToResolve) ? valueToResolve(...args) : valueToResolve
}

function mergeExtensions({ extend, ...theme }) {
  return mergeWith(theme, extend, (themeValue, extensions) => {
    if (!isFunction(themeValue) && !isFunction(extensions)) {
      return {
        ...themeValue,
        ...extensions,
      }
    }

    return resolveThemePath => ({
      ...value(themeValue, resolveThemePath),
      ...value(extensions, resolveThemePath),
    })
  })
}

function resolveFunctionKeys(object) {
  const resolveObjectPath = (key, defaultValue) => {
    const val = get(object, key, defaultValue)
    return isFunction(val) ? val(resolveObjectPath) : val
  }

  return Object.keys(object).reduce((resolved, key) => {
    return {
      ...resolved,
      [key]: isFunction(object[key]) ? object[key](resolveObjectPath) : object[key],
    }
  }, {})
}

export default function resolveConfig(configs) {
  return defaults(
    {
      theme: resolveFunctionKeys(mergeExtensions(defaults({}, ...map(configs, 'theme')))),
      variants: defaults({}, ...map(configs, 'variants')),
    },
    ...configs
  )
}
    letterSpacing: ['responsive'],
    userSelect: ['responsive'],
    verticalAlign: ['responsive'],
    visibility: ['responsive'],
    whitespace: ['responsive'],
    wordBreak: ['responsive'],
    width: ['responsive'],
    zIndex: ['responsive'],
  },
  corePlugins: {},
  plugins: [],
}
commit f0bc35a896fdc1f0439287608581dbf1d491210d
Author: [author removed]
Date:   Thu Apr 18 09:42:21 2019 -0400

    Support configuring a single list of variants to apply to all relevant plugins
---
 __tests__/plugins/backgroundColor.test.js |  7 +++
 __tests__/plugins/borderColor.test.js     |  7 +++
 __tests__/plugins/fill.test.js            |  7 +++
 __tests__/plugins/stroke.test.js          |  7 +++
 __tests__/plugins/textColor.test.js       |  7 +++
 __tests__/processPlugins.test.js          | 85 +++++++++++++++++++++++++++++++
 src/plugins/alignContent.js               |  4 +-
 src/plugins/alignItems.js                 |  4 +-
 src/plugins/alignSelf.js                  |  4 +-
 src/plugins/appearance.js                 |  4 +-
 src/plugins/backgroundAttachment.js       |  4 +-
 src/plugins/backgroundColor.js            |  4 +-
 src/plugins/backgroundPosition.js         |  4 +-
 src/plugins/backgroundRepeat.js           |  4 +-
 src/plugins/backgroundSize.js             |  4 +-
 src/plugins/borderCollapse.js             |  4 +-
 src/plugins/borderColor.js                |  4 +-
 src/plugins/borderRadius.js               |  4 +-
 src/plugins/borderStyle.js                |  4 +-
 src/plugins/borderWidth.js                |  4 +-
 src/plugins/boxShadow.js                  |  4 +-
 src/plugins/cursor.js                     |  4 +-
 src/plugins/display.js                    |  4 +-
 src/plugins/fill.js                       |  4 +-
 src/plugins/flex.js                       |  4 +-
 src/plugins/flexDirection.js              |  4 +-
 src/plugins/flexGrow.js                   |  4 +-
 src/plugins/flexShrink.js                 |  4 +-
 src/plugins/flexWrap.js                   |  4 +-
 src/plugins/float.js                      |  4 +-
 src/plugins/fontFamily.js                 |  4 +-
 src/plugins/fontSize.js                   |  4 +-
 src/plugins/fontSmoothing.js              |  4 +-
 src/plugins/fontStyle.js                  |  4 +-
 src/plugins/fontWeight.js                 |  4 +-
 src/plugins/height.js                     |  4 +-
 src/plugins/inset.js                      |  4 +-
 src/plugins/justifyContent.js             |  4 +-
 src/plugins/letterSpacing.js              |  4 +-
 src/plugins/lineHeight.js                 |  4 +-
 src/plugins/listStylePosition.js          |  4 +-
 src/plugins/listStyleType.js              |  4 +-
 src/plugins/margin.js                     |  4 +-
 src/plugins/maxHeight.js                  |  4 +-
 src/plugins/maxWidth.js                   |  4 +-
 src/plugins/minHeight.js                  |  4 +-
 src/plugins/minWidth.js                   |  4 +-
 src/plugins/negativeMargin.js             |  4 +-
 src/plugins/objectFit.js                  |  4 +-
 src/plugins/objectPosition.js             |  4 +-
 src/plugins/opacity.js                    |  4 +-
 src/plugins/outline.js                    |  4 +-
 src/plugins/overflow.js                   |  4 +-
 src/plugins/padding.js                    |  4 +-
 src/plugins/pointerEvents.js              |  4 +-
 src/plugins/position.js                   |  4 +-
 src/plugins/resize.js                     |  4 +-
 src/plugins/stroke.js                     |  4 +-
 src/plugins/tableLayout.js                |  4 +-
 src/plugins/textAlign.js                  |  4 +-
 src/plugins/textColor.js                  |  4 +-
 src/plugins/textDecoration.js             |  4 +-
 src/plugins/textTransform.js              |  4 +-
 src/plugins/userSelect.js                 |  4 +-
 src/plugins/verticalAlign.js              |  4 +-
 src/plugins/visibility.js                 |  4 +-
 src/plugins/whitespace.js                 |  4 +-
 src/plugins/width.js                      |  4 +-
 src/plugins/wordBreak.js                  |  4 +-
 src/plugins/zIndex.js                     |  4 +-
 src/util/processPlugins.js                |  7 +++
 71 files changed, 255 insertions(+), 128 deletions(-)

diff --git a/__tests__/plugins/backgroundColor.test.js b/__tests__/plugins/backgroundColor.test.js
index 1ea2e71..d10c0b8 100644
--- a/__tests__/plugins/backgroundColor.test.js
+++ b/__tests__/plugins/backgroundColor.test.js
@@ -40,6 +40,13 @@ test('colors can be a nested object', () => {
   const pluginApi = {
     config: (key, defaultValue) => _.get(config, key, defaultValue),
     e: escapeClassName,
+    variants: (path, defaultValue) => {
+      if (_.isArray(config.variants)) {
+        return config.variants
+      }
+
+      return _.get(config.variants, path, defaultValue)
+    },
     addUtilities(utilities, variants) {
       addedUtilities.push({
         utilities,
diff --git a/__tests__/plugins/borderColor.test.js b/__tests__/plugins/borderColor.test.js
index 0db1d31..f5c7e7d 100644
--- a/__tests__/plugins/borderColor.test.js
+++ b/__tests__/plugins/borderColor.test.js
@@ -40,6 +40,13 @@ test('colors can be a nested object', () => {
   const pluginApi = {
     config: (key, defaultValue) => _.get(config, key, defaultValue),
     e: escapeClassName,
+    variants: (path, defaultValue) => {
+      if (_.isArray(config.variants)) {
+        return config.variants
+      }
+
+      return _.get(config.variants, path, defaultValue)
+    },
     addUtilities(utilities, variants) {
       addedUtilities.push({
         utilities,
diff --git a/__tests__/plugins/fill.test.js b/__tests__/plugins/fill.test.js
index 2276e72..274cf0a 100644
--- a/__tests__/plugins/fill.test.js
+++ b/__tests__/plugins/fill.test.js
@@ -40,6 +40,13 @@ test('colors can be a nested object', () => {
   const pluginApi = {
     config: (key, defaultValue) => _.get(config, key, defaultValue),
     e: escapeClassName,
+    variants: (path, defaultValue) => {
+      if (_.isArray(config.variants)) {
+        return config.variants
+      }
+
+      return _.get(config.variants, path, defaultValue)
+    },
     addUtilities(utilities, variants) {
       addedUtilities.push({
         utilities,
diff --git a/__tests__/plugins/stroke.test.js b/__tests__/plugins/stroke.test.js
index 81c9648..5df9eb0 100644
--- a/__tests__/plugins/stroke.test.js
+++ b/__tests__/plugins/stroke.test.js
@@ -40,6 +40,13 @@ test('colors can be a nested object', () => {
   const pluginApi = {
     config: (key, defaultValue) => _.get(config, key, defaultValue),
     e: escapeClassName,
+    variants: (path, defaultValue) => {
+      if (_.isArray(config.variants)) {
+        return config.variants
+      }
+
+      return _.get(config.variants, path, defaultValue)
+    },
     addUtilities(utilities, variants) {
       addedUtilities.push({
         utilities,
diff --git a/__tests__/plugins/textColor.test.js b/__tests__/plugins/textColor.test.js
index a3a231a..709c034 100644
--- a/__tests__/plugins/textColor.test.js
+++ b/__tests__/plugins/textColor.test.js
@@ -40,6 +40,13 @@ test('colors can be a nested object', () => {
   const pluginApi = {
     config: (key, defaultValue) => _.get(config, key, defaultValue),
     e: escapeClassName,
+    variants: (path, defaultValue) => {
+      if (_.isArray(config.variants)) {
+        return config.variants
+      }
+
+      return _.get(config.variants, path, defaultValue)
+    },
     addUtilities(utilities, variants) {
       addedUtilities.push({
         utilities,
diff --git a/__tests__/processPlugins.test.js b/__tests__/processPlugins.test.js
index 8d6d7bd..2d62ae3 100644
--- a/__tests__/processPlugins.test.js
+++ b/__tests__/processPlugins.test.js
@@ -657,6 +657,91 @@ test('plugins can access the current config', () => {
     `)
 })

+test('plugins can access the variants config directly', () => {
+  const { components, utilities } = processPlugins(
+    [
+      function({ addUtilities, variants }) {
+        addUtilities(
+          {
+            '.object-fill': {
+              'object-fit': 'fill',
+            },
+            '.object-contain': {
+              'object-fit': 'contain',
+            },
+            '.object-cover': {
+              'object-fit': 'cover',
+            },
+          },
+          variants('objectFit')
+        )
+      },
+    ],
+    makeConfig({
+      variants: {
+        objectFit: ['responsive', 'focus', 'hover'],
+      },
+    })
+  )
+
+  expect(components.length).toBe(0)
+  expect(css(utilities)).toMatchCss(`
+    @variants responsive, focus, hover {
+      .object-fill {
+        object-fit: fill
+      }
+      .object-contain {
+        object-fit: contain
+      }
+      .object-cover {
+        object-fit: cover
+      }
+    }
+    `)
+})
+
+test('plugins apply all global variants when variants are configured globally', () => {
+  const { components, utilities } = processPlugins(
+    [
+      function({ addUtilities, variants }) {
+        addUtilities(
+          {
+            '.object-fill': {
+              'object-fit': 'fill',
+            },
+          },
+          variants('objectFit')
+        )
+        addUtilities(
+          {
+            '.rotate-90deg': {
+              transform: 'rotate(90deg)',
+            },
+          },
+          variants('rotate')
+        )
+      },
+    ],
+    makeConfig({
+      variants: ['responsive', 'focus', 'hover'],
+    })
+  )
+
+  expect(components.length).toBe(0)
+  expect(css(utilities)).toMatchCss(`
+    @variants responsive, focus, hover {
applyAtRule.test.js
cli.compile.test.js
cli.test.js
cli.utils.test.js
configurePlugins.test.js
containerPlugin.test.js
customConfig.test.js
defaultConfig.test.js
defaultTheme.test.js
escapeClassName.test.js
fixtures
parseObjectStyles.test.js
plugins
prefixSelector.test.js
processPlugins.test.js
resolveConfig.test.js
responsiveAtRule.test.js
sanity.test.js
screenAtRule.test.js
themeFunction.test.js
variantsAtRule.test.js
/node_modules
/lib
/example
index.html
package-lock.json
yarn-error.log
dist/.gitignore
dist/.npmignore
3:test('prefix key overrides default prefix', () => {
43:test('important key overrides default important', () => {
83:test('separator key overrides default separator', () => {
123:test('theme key is merged instead of replaced', () => {
191:test('variants key is merged instead of replaced', () => {
264:test('missing top level keys are pulled from the default config', () => {
304:test('functions in the default theme section are lazily evaluated', () => {
364:test('functions in the user theme section are lazily evaluated', () => {
434:test('theme values in the extend section extend the existing theme', () => {
505:test('theme values in the extend section extend the user theme', () => {
595:test('theme values in the extend section can extend values that are depended on lazily', () => {
659:test('theme values in the extend section are not deeply merged', () => {
705:test('the theme function can use a default value if the key is missing', () => {
761:test('the theme function can resolve function values', () => {
833:test('theme values in the extend section are lazily evaluated', () => {
902:test('the original theme is not mutated', () => {
import fs from 'fs'
import path from 'path'
import postcss from 'postcss'
import tailwind from '../src/index'
import { defaultConfigFile } from '../src/constants'
import inTempDirectory from '../jest/runInTempDirectory'

test('it uses the values from the custom config file', () => {
  return postcss([tailwind(path.resolve(`${__dirname}/fixtures/custom-config.js`))])
    .process(
      `
        @responsive {
          .foo {
            color: blue;
          }
        }
      `,
      { from: undefined }
    )
    .then(result => {
      const expected = `
        .foo {
          color: blue;
        }
        @media (min-width: 400px) {
          .mobile\\:foo {
            color: blue;
          }
        }
      `
      expect(result.css).toMatchCss(expected)
    })
})

test('custom config can be passed as an object', () => {
  return postcss([
    tailwind({
      theme: {
        screens: {
          mobile: '400px',
        },
      },
    }),
  ])
    .process(
      `
        @responsive {
          .foo {
            color: blue;
          }
        }
      `,
      { from: undefined }
    )
    .then(result => {
      const expected = `
        .foo {
          color: blue;
        }
        @media (min-width: 400px) {
          .mobile\\:foo {
            color: blue;
          }
        }
      `

      expect(result.css).toMatchCss(expected)
    })
})

test('tailwind.config.js is picked up by default', () => {
  return inTempDirectory(() => {
    fs.writeFileSync(
      path.resolve(defaultConfigFile),
      `module.exports = {
        theme: {
          screens: {
            mobile: '400px',
          },
        },
      }`
    )

    return postcss([tailwind])
      .process(
        `
          @responsive {
            .foo {
              color: blue;
            }
          }
        `,
        { from: undefined }
      )
      .then(result => {
        expect(result.css).toMatchCss(`
          .foo {
            color: blue;
          }
          @media (min-width: 400px) {
            .mobile\\:foo {
              color: blue;
            }
          }
        `)
      })
  })
})

~~~

#### 4. bash

~~~
cd /testbed; npx jest __tests__/configurePlugins.test.js __tests__/resolveConfig.test.js __tests__/customConfig.test.js 2>&1 | tail -30
~~~

**Result 4**

~~~
exit code 0, 6.2s
Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
PASS __tests__/configurePlugins.test.js
PASS __tests__/resolveConfig.test.js
PASS __tests__/customConfig.test.js

Test Suites: 3 passed, 3 total
Tests:       21 passed, 21 total
Snapshots:   0 total
Time:        4.7s
Ran all test suites matching /__tests__\/configurePlugins.test.js|__tests__\/resolveConfig.test.js|__tests__\/customConfig.test.js/i.

~~~

**Assistant**

~~~
The repo already has a precedent for this: the latest commit lets `variants` take a plain list. I'll test the issue's `{ only: [...] }` form and the matching plain-array form.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/__tests__/configurePlugins.test.js",
 "old": "  const configuredPlugins = configurePlugins(false, plugins)\n\n  expect(configuredPlugins).toEqual([])\n})\n",
 "new": "  const configuredPlugins = configurePlugins(false, plugins)\n\n  expect(configuredPlugins).toEqual([])\n})\n\ntest('passing an empty object keeps all plugins', () => {\n  const plugins = {\n    fontSize: () => 'fontSize',\n    display: () => 'display',\n  }\n\n  expect(configurePlugins({}, plugins)).toEqual(['fontSize', 'display'])\n})\n\ntest('passing an object with an only key enables just the listed plugins', () => {\n  const plugins = {\n    fontSize: () => 'fontSize',\n    backgroundColor: () => 'backgroundColor',\n    display: () => 'display',\n    textColor: () => 'textColor',\n  }\n\n  const configuredPlugins = configurePlugins({ only: ['backgroundColor', 'textColor'] }, plugins)\n\n  expect(configuredPlugins).toEqual(['backgroundColor', 'textColor'])\n})\n\ntest('passing an array enables just the listed plugins', () => {\n  const plugins = {\n    fontSize: () => 'fontSize',\n    display: () => 'display',\n    backgroundPosition: () => 'backgroundPosition',\n  }\n\n  expect(configurePlugins(['display'], plugins)).toEqual(['display'])\n})\n\ntest('enabling an empty list of plugins removes all plugins', () => {\n  const plugins = {\n    fontSize: () => 'fontSize',\n    display: () => 'display',\n  }\n\n  expect(configurePlugins([], plugins)).toEqual([])\n  expect(configurePlugins({ only: [] }, plugins)).toEqual([])\n})\n\ntest('listed plugins keep the order of the core plugins', () => {\n  const plugins = {\n    fontSize: () => 'fontSize',\n    display: () => 'display',\n    backgroundPosition: () => 'backgroundPosition',\n  }\n  const list = ['backgroundPosition', 'fontSize']\n\n  expect(configurePlugins(list, plugins)).toEqual(['fontSize', 'backgroundPosition'])\n  expect(configurePlugins({ only: list }, plugins)).toEqual(['fontSize', 'backgroundPosition'])\n})\n"
}
~~~

**Result 5**

~~~
Edited /testbed/__tests__/configurePlugins.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/__tests__/customConfig.test.js",
 "old": "test('tailwind.config.js is picked up by default', () => {",
 "new": "test('only the listed core plugins are enabled', () => {\n  const list = ['backgroundColor', 'textColor']\n\n  return Promise.all(\n    [list, { only: list }].map(corePlugins =>\n      postcss([\n        tailwind({\n          theme: { colors: { black: '#000' } },\n          variants: [],\n          corePlugins,\n        }),\n      ])\n        .process('@tailwind base; @tailwind components; @tailwind utilities;', { from: undefined })\n        .then(result => {\n          expect(result.css).toMatchCss(`\n            .bg-black {\n              background-color: #000;\n            }\n            .text-black {\n              color: #000;\n            }\n          `)\n        })\n    )\n  )\n})\n\ntest('tailwind.config.js is picked up by default', () => {"
}
~~~

**Result 6**

~~~
Edited /testbed/__tests__/customConfig.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed; npx jest __tests__/configurePlugins.test.js __tests__/customConfig.test.js 2>&1 | grep -E "✓|✕|●|Tests:"; cat jest/customMatchers.js
~~~

**Result 7**

~~~
exit code 0, 5.7s
  ● passing an object with an only key enables just the listed plugins
  ● passing an array enables just the listed plugins
  ● enabling an empty list of plugins removes all plugins
  ● listed plugins keep the order of the core plugins
  ● only the listed core plugins are enabled
Tests:       5 failed, 6 passed, 11 total
expect.extend({
  // Compare two CSS strings with all whitespace removed
  // This is probably naive but it's fast and works well enough.
  toMatchCss(received, argument) {
    function stripped(str) {
      return str.replace(/\s/g, '')
    }

    if (stripped(received) === stripped(argument)) {
      return {
        message: () => `expected ${received} not to match CSS ${argument}`,
        pass: true,
      }
    } else {
      return {
        message: () => `expected ${received} to match CSS ${argument}`,
        pass: false,
      }
    }
  },
})

~~~

**Assistant**

~~~
The new cases fail because whitelisting isn't supported yet, as expected. Now the fix.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/src/util/configurePlugins.js",
 "old": "export default function(pluginConfig, plugins) {\n  return Object.keys(plugins)\n    .filter(pluginName => {\n      return pluginConfig !== false && pluginConfig[pluginName] !== false\n    })\n",
 "new": "function isEnabled(pluginConfig, pluginName) {\n  if (pluginConfig === false) {\n    return false\n  }\n\n  const enabledPlugins = Array.isArray(pluginConfig) ? pluginConfig : pluginConfig.only\n\n  if (enabledPlugins !== undefined && !enabledPlugins.includes(pluginName)) {\n    return false\n  }\n\n  return pluginConfig[pluginName] !== false\n}\n\nexport default function(pluginConfig, plugins) {\n  return Object.keys(plugins)\n    .filter(pluginName => isEnabled(pluginConfig, pluginName))\n"
}
~~~

**Result 8**

~~~
Edited /testbed/src/util/configurePlugins.js (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; npx jest 2>&1 | grep -E \"✕|●|^FAIL|Tests:|Suites:\"; npx eslint src __tests__; git status --short",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 19.9s
FAIL __tests__/customConfig.test.js (5.579s)
  ● only the listed core plugins are enabled
FAIL __tests__/cli.compile.test.js
  ● Console
  ● cli compile › compiles CSS file
FAIL __tests__/cli.test.js (6.835s)
  ● Console
  ● cli › build › compiles CSS file with autoprefixer
FAIL __tests__/customConfig.test.js (5.579s)
  ● only the listed core plugins are enabled
FAIL __tests__/cli.compile.test.js
  ● cli compile › compiles CSS file
FAIL __tests__/cli.test.js (6.835s)
  ● cli › build › compiles CSS file with autoprefixer
Test Suites: 3 failed, 21 passed, 24 total
Tests:       3 failed, 150 passed, 153 total
 M __tests__/configurePlugins.test.js
 M __tests__/customConfig.test.js
 M src/util/configurePlugins.js

~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; npx jest customConfig cli 2>&1 | grep -A35 \"●\" | head -150; echo =====BASE; git stash push src -q; npx jest cli 2>&1 | grep -E \"●|Tests:\"; git stash pop",
 "timeout_s": 200
}
~~~

**Result 10**

~~~
exit code 1, 18.7s
  ● only the listed core plugins are enabled

    expected .bg-black {
      background-color: #000
    }

    .hover\:bg-black:hover {
      background-color: #000
    }

    .focus\:bg-black:focus {
      background-color: #000
    }

    .text-black {
      color: #000
    }

    .hover\:text-black:hover {
      color: #000
    }

    .focus\:text-black:focus {
      color: #000
    }

    @media (min-width: 640px) {
      .sm\:bg-black {
        background-color: #000
      }

      .sm\:hover\:bg-black:hover {
        background-color: #000
      }

      .sm\:focus\:bg-black:focus {
--
  ● Console

    console.warn node_modules/browserslist/node.js:480
      Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
        npx update-browserslist-db@latest
        Why you should do it regularly: https://github.com/browserslist/update-db#readme

  ● cli compile › compiles CSS file

    expect(received).toContain(expected) // indexOf

    Expected substring: "-ms-input-placeholder"
    Received string:    "/*! normalize.css v8.0.1 | MIT License | github.com/necolas/normalize.css */·
    /* Document
       ========================================================================== */·
    /**
     * 1. Correct the line height in all browsers.
     * 2. Prevent adjustments of font size after orientation changes in iOS.
     */·
    html {
      line-height: 1.15; /* 1 */
      -webkit-text-size-adjust: 100%; /* 2 */
    }·
    /* Sections
       ========================================================================== */·
    /**
     * Remove the margin in all browsers.
     */·
    body {
      margin: 0;
    }·
    /**
     * Render the `main` element consistently in IE.
     */·
    main {
      display: block;
    }·
    /**
     * Correct the font size and margin on `h1` elements within `section` and
     * `article` contexts in Chrome, Firefox, and Safari.
     */·
    h1 {
      font-size: 2em;
--
  ● Console

    console.warn node_modules/browserslist/node.js:480
      Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
        npx update-browserslist-db@latest
        Why you should do it regularly: https://github.com/browserslist/update-db#readme

  ● cli › build › compiles CSS file with autoprefixer

    expect(received).toContain(expected) // indexOf

    Expected substring: "-ms-input-placeholder"
    Received string:    "/*! normalize.css v8.0.1 | MIT License | github.com/necolas/normalize.css */·
    /* Document
       ========================================================================== */·
    /**
     * 1. Correct the line height in all browsers.
     * 2. Prevent adjustments of font size after orientation changes in iOS.
     */·
    html {
      line-height: 1.15; /* 1 */
      -webkit-text-size-adjust: 100%; /* 2 */
    }·
    /* Sections
       ========================================================================== */·
    /**
     * Remove the margin in all browsers.
     */·
    body {
      margin: 0;
    }·
    /**
     * Render the `main` element consistently in IE.
     */·
    main {
      display: block;
    }·
    /**
     * Correct the font size and margin on `h1` elements within `section` and
     * `article` contexts in Chrome, Firefox, and Safari.
     */·
    h1 {
      font-size: 2em;
=====BASE
usage: git stash list [<options>]
   or: git stash show [<stash>]
   or: git stash drop [-q|--quiet] [<stash>]
   or: git stash ( pop | apply ) [--index] [-q|--quiet] [<stash>]
   or: git stash branch <branchname> [<stash>]
   or: git stash [save [--patch] [-k|--[no-]keep-index] [-q|--quiet]
		       [-u|--include-untracked] [-a|--all] [<message>]]
   or: git stash clear
  ● Console
  ● cli compile › compiles CSS file
  ● Console
  ● cli › build › compiles CSS file with autoprefixer
Tests:       2 failed, 17 passed, 19 total
No stash found.

~~~

**Solver note**

~~~
My integration test's expectation was off, since the existing resolveConfig merges the variants with the defaults, so I'll set variants per plugin instead. The stash failed, meaning the BASE run still held my change, so I'm checking both CLI failures against a clean HEAD.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/__tests__/customConfig.test.js",
 "old": "          variants: [],\n",
 "new": "          variants: { backgroundColor: [], textColor: [] },\n"
}
~~~

**Result 11**

~~~
Edited /testbed/__tests__/customConfig.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "/testbed/__tests__/customConfig.test.js",
 "old": "              background-color: #000;\n            }\n            .text-black {\n              color: #000;\n            }",
 "new": "              background-color: #000\n            }\n            .text-black {\n              color: #000\n            }"
}
~~~

**Result 12**

~~~
Edited /testbed/__tests__/customConfig.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; npx jest 2>&1 | grep -E \"●|Tests:\" | sort -u; npx eslint . && echo LINT OK; git status --short; git stash list\nd=$(mktemp -d); git archive HEAD | tar x -C $d; ln -s /testbed/node_modules $d/node_modules; cd $d; echo ==BASE; npx jest cli 2>&1 | grep -E \"●|Tests:|rror\" | sort -u; rm -rf $d",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 41.6s
  ● Console
  ● cli compile › compiles CSS file
  ● cli › build › compiles CSS file with autoprefixer
Tests:       2 failed, 151 passed, 153 total
LINT OK
 M __tests__/configurePlugins.test.js
 M __tests__/customConfig.test.js
 M src/util/configurePlugins.js
==BASE
  ● Console
  ● cli compile › compiles CSS file
  ● cli › build › compiles CSS file with autoprefixer
Tests:       2 failed, 17 passed, 19 total

~~~

**Assistant**

~~~
You can now enable only specific core plugins. The fix is in `src/util/configurePlugins.js`, and `corePlugins` accepts two equivalent forms:

```js
corePlugins: { only: ['backgroundColor', 'textColor'] }  // as proposed in the issue
corePlugins: ['backgroundColor', 'textColor']            // shorthand, like the list form of `variants`
```

- **New core plugins:** anything not on the list stays off, so a Tailwind update can't switch on new ones.
- **Order:** listed plugins are output in Tailwind's normal order, not the order you list them, so the order of the CSS doesn't change.
- **Empty list:** this disables every core plugin, the same as `false`.
- **Unknown names:** these are ignored without a warning, as they already were in the object form.
- **Existing settings:** `false`, `{}` and `{ display: false }` work as before.

**Tests:** I added unit tests for both forms, plus one that compiles CSS with only the two plugins from the issue enabled. All of them pass, and lint is clean. In the full suite, 151 of 153 tests pass. The two failures are CLI tests that expect `-ms-input-placeholder` in the output, and they fail the same way on a clean copy of the original code.

The package is plain JavaScript with no `.d.ts` files, so there were no types to update.

**Separate problem:** a plain list for `variants` doesn't seem to work in a full config. With `variants: []`, the default hover, focus and responsive variants were still generated, because `resolveConfig` merges the list with the defaults. I left that alone because it's outside this issue.
~~~

Session completed.
