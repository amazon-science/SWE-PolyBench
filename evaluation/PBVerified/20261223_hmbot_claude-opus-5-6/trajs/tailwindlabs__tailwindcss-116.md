# tailwindlabs__tailwindcss-116

Local evaluation result: unresolved.

Submitted patch SHA-256: `d6b40f509a7b160a8d86a017d07da9ea1641ffc1ec9a30a1a34989599bd5c1e5`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; ls; cat package.json | head -80; grep -rn -i "borderStylesReset\|border-dotted\|border-dashed" --include=* -r . -l --exclude-dir=node_modules --exclude-dir=.git | head -40
~~~

**Result 1**

~~~
exit code 0, 0.3s
ca366ee Include dist folder, but exclude contents
05b5bbd Merge pull request #95 from tailwindcss/Add-ESLint-and-Prettier
bab36e0 Fix ESLint issues
06ed308 change print width to 100 characters
79a2bb3 Reformat files
 M package.json
?? package-lock.json
LICENSE
README.md
__tests__
css
defaultConfig.js
dist
docs
lib
node_modules
package-lock.json
package.json
src
yarn.lock
{
  "name": "tailwindcss",
  "version": "0.1.4",
  "description": "A utility-first CSS framework for rapidly building custom user interfaces.",
  "license": "MIT",
  "main": "lib/index.js",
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
    "babelify": "babel src --out-dir lib",
    "prepare": "npm run babelify && babel-node src/build.js",
    "watch": "nodemon -e js,css --watch src --exec 'babel-node src/build.js'",
    "style": "eslint .",
    "test": "jest && eslint ."
  },
  "devDependencies": {
    "autoprefixer": "^7.1.6",
    "babel-cli": "^6.6.5",
    "babel-core": "^6.7.2",
    "babel-jest": "^20.0.3",
    "babel-preset-env": "^1.0.0",
    "babel-preset-react": "^6.24.1",
    "babel-preset-stage-2": "^6.24.1",
    "babel-preset-stage-3": "^6.24.1",
    "clean-css": "^4.1.9",
    "eslint": "^4.10.0",
    "eslint-config-postcss": "^2.0.2",
    "eslint-config-prettier": "^2.7.0",
    "eslint-plugin-prettier": "^2.3.1",
    "jest": "^20.0.4",
    "prettier": "^1.7.4",
    "rimraf": "^2.6.1"
  },
  "dependencies": {
    "commander": "^2.11.0",
    "fs-extra": "^4.0.2",
    "lodash": "^4.17.4",
    "nodemon": "^1.11.0",
    "postcss": "^6.0.9",
    "postcss-functions": "^3.0.0",
    "stylefmt": "^6.0.0"
  },
  "browserslist": [
    "> 1%"
  ],
  "babel": {
    "presets": [
      [
        "env",
        {
          "targets": {
            "node": "6.9.0"
          }
        }
      ],
      "stage-2",
      "stage-3",
      "react"
    ]
  },
  "engines": {
    "node": ">=6.9.0"
  }
}
./lib/lib/generateUtilities.js
./lib/generators/borderStyles.js
./lib/generators/borderStylesReset.js
./dist/utilities.css
./dist/tailwind.min.css
./dist/tailwind.css
./dist/utilities.min.css
./src/lib/generateUtilities.js
./src/generators/borderStyles.js
./src/generators/borderStylesReset.js
./docs/source/docs/border-style.blade.md
./__tests__/fixtures/tailwind-output.css

~~~

#### 2. bash

~~~
cd /testbed; cat src/lib/generateUtilities.js; ls src src/* __tests__ tests 2>/dev/null | head -150
~~~

**Result 2**

~~~
exit code 0, 0.2s
import _ from 'lodash'
import backgroundColors from '../generators/backgroundColors'
import backgroundPositions from '../generators/backgroundPositions'
import backgroundSize from '../generators/backgroundSize'
import borderColors from '../generators/borderColors'
import borderStylesReset from '../generators/borderStylesReset'
import borderStyles from '../generators/borderStyles'
import borderWidths from '../generators/borderWidths'
import container from '../generators/container'
import cursor from '../generators/cursor'
import display from '../generators/display'
import flex from '../generators/flex'
import floats from '../generators/floats'
import forms from '../generators/forms'
import lists from '../generators/lists'
import opacity from '../generators/opacity'
import overflow from '../generators/overflow'
import pointerEvents from '../generators/pointerEvents'
import position from '../generators/position'
import resize from '../generators/resize'
import responsive from '../util/responsive'
import rounded from '../generators/rounded'
import shadows from '../generators/shadows'
import sizing from '../generators/sizing'
import spacing from '../generators/spacing'
import textAlign from '../generators/textAlign'
import textColors from '../generators/textColors'
import textFonts from '../generators/textFonts'
import textLeading from '../generators/textLeading'
import textSizes from '../generators/textSizes'
import textStyle from '../generators/textStyle'
import textTracking from '../generators/textTracking'
import textWeights from '../generators/textWeights'
import textWrap from '../generators/textWrap'
import userSelect from '../generators/userSelect'
import verticalAlign from '../generators/verticalAlign'
import visibility from '../generators/visibility'
import zIndex from '../generators/zIndex'

export default function(config) {
  return function(css) {
    const options = config()

    css.walkAtRules('tailwind', atRule => {
      if (atRule.params === 'utilities') {
        const utilities = _.flatten([
          lists(options),
          forms(options),
          textSizes(options),
          textWeights(options),
          textFonts(options),
          textColors(options),
          textLeading(options),
          textTracking(options),
          textAlign(options),
          textWrap(options),
          textStyle(options),
          verticalAlign(options),
          backgroundColors(options),
          backgroundPositions(options),
          backgroundSize(options),
          borderStylesReset(options),
          borderWidths(options),
          borderColors(options),
          borderStyles(options),
          rounded(options),
          display(options),
          position(options),
          overflow(options),
          sizing(options),
          spacing(options),
          shadows(options),
          flex(options),
          floats(options),
          visibility(options),
          zIndex(options),
          opacity(options),
          userSelect(options),
          pointerEvents(options),
          resize(options),
          cursor(options),
        ])

        atRule.before(container(options))
        atRule.before(responsive(utilities))
        atRule.remove()
      }
    })
  }
}
src/build.js
src/cli.js
src/index.js

__tests__:
applyAtRule.test.js
configFunction.test.js
defineClass.test.js
defineClasses.test.js
fixtures
focusableAtRule.test.js
hoverableAtRule.test.js
importsConfig.test.js
sanity.test.js

src:
build.js
cli.js
generators
index.js
lib
util

src/generators:
backgroundColors.js
backgroundPositions.js
backgroundSize.js
borderColors.js
borderStyles.js
borderStylesReset.js
borderWidths.js
container.js
cursor.js
display.js
flex.js
floats.js
forms.js
lists.js
opacity.js
overflow.js
pointerEvents.js
position.js
resize.js
rounded.js
shadows.js
sizing.js
spacing.js
textAlign.js
textColors.js
textFonts.js
textLeading.js
textSizes.js
textStyle.js
textTracking.js
textWeights.js
textWrap.js
userSelect.js
verticalAlign.js
visibility.js
zIndex.js

src/lib:
evaluateTailwindFunctions.js
generateUtilities.js
registerConfigAsDependency.js
substituteClassApplyAtRules.js
substituteFocusableAtRules.js
substituteHoverableAtRules.js
substitutePreflightAtRule.js
substituteResponsiveAtRules.js
substituteScreenAtRules.js

src/util:
buildMediaQuery.js
cloneNodes.js
collapseWhitespace.js
defineClass.js
defineClasses.js
escapeClassName.js
findMixin.js
focusable.js
hoverable.js
responsive.js

~~~

#### 3. bash

~~~
cd /testbed; for f in src/generators/border*.js src/lib/substituteClass* src/util/findMixin.js src/util/defineClass*.js src/util/responsive.js src/util/escape* src/index.js src/build.js src/lib/substitutePref* __tests__/applyAt* __tests__/sanity* ; do echo "=== $f"; cat $f; done; ls -R css __tests__/fixtures; cat docs/source/docs/border-style.blade.md; git check-ignore lib dist/tailwind.css; git diff package.json
~~~

**Result 3**

~~~
exit code 0, 0.5s
=== src/generators/borderColors.js
import _ from 'lodash'
import defineClass from '../util/defineClass'
import hoverable from '../util/hoverable'

export default function({ borderColors }) {
  return hoverable(
    _.map(_.omit(borderColors, 'default'), (color, className) => {
      return defineClass(`border-${className}`, {
        'border-color': color,
      })
    })
  )
}
=== src/generators/borderStyles.js
import defineClasses from '../util/defineClasses'

export default function() {
  return defineClasses({
    'border-dashed': {
      'border-style': 'dashed',
    },
    'border-dotted': {
      'border-style': 'dotted',
    },
    'border-none': {
      'border-style': 'none',
    },
  })
}
=== src/generators/borderStylesReset.js
import defineClasses from '../util/defineClasses'

export default function() {
  return defineClasses({
    'border-dashed': {
      'border-width': '0',
    },
    'border-dotted': {
      'border-width': '0',
    },
  })
}
=== src/generators/borderWidths.js
import _ from 'lodash'
import defineClasses from '../util/defineClasses'

function defaultBorder(width, color) {
  return defineClasses({
    border: {
      border: `${width} solid ${color}`,
    },
    'border-t': {
      'border-top': `${width} solid ${color}`,
    },
    'border-r': {
      'border-right': `${width} solid ${color}`,
    },
    'border-b': {
      'border-bottom': `${width} solid ${color}`,
    },
    'border-l': {
      'border-left': `${width} solid ${color}`,
    },
  })
}

function sizedBorder(size, width, color) {
  const style = width == 0 ? '0' : `${width} solid ${color}` // eslint-disable-line eqeqeq

  return defineClasses({
    [`border-${size}`]: {
      border: `${style}`,
    },
    [`border-t-${size}`]: {
      'border-top': `${style}`,
    },
    [`border-r-${size}`]: {
      'border-right': `${style}`,
    },
    [`border-b-${size}`]: {
      'border-bottom': `${style}`,
    },
    [`border-l-${size}`]: {
      'border-left': `${style}`,
    },
  })
}

module.exports = function({ borderWidths, borderColors }) {
  const color = borderColors.default

  return _.flatten([
    defaultBorder(borderWidths.default, color),
    ..._.map(_.omit(borderWidths, 'default'), (width, size) => sizedBorder(size, width, color)),
  ])
}
=== src/lib/substituteClassApplyAtRules.js
import _ from 'lodash'
import postcss from 'postcss'
import findMixin from '../util/findMixin'
import escapeClassName from '../util/escapeClassName'

function normalizeClassNames(classNames) {
  return classNames.map(className => {
    return `.${escapeClassName(_.trimStart(className, '.'))}`
  })
}

export default function() {
  return function(css) {
    css.walkRules(rule => {
      rule.walkAtRules('apply', atRule => {
        const mixins = normalizeClassNames(postcss.list.space(atRule.params))

        /*
         * Don't wreck CSSNext-style @apply rules:
         * http://cssnext.io/features/#custom-properties-set-apply
         *
         * These are deprecated in CSSNext but still playing it safe for now.
         * We might consider renaming this at-rule.
         */
        const [customProperties, classes] = _.partition(mixins, mixin => {
          return _.startsWith(mixin, '--')
        })

        const decls = _.flatMap(classes, mixin => {
          return findMixin(css, mixin, () => {
            throw atRule.error(`No ${mixin} class found.`)
          })
        })

        atRule.before(decls)

        atRule.params = customProperties.join(' ')

        if (_.isEmpty(customProperties)) {
          atRule.remove()
        }
      })
    })
  }
}
=== src/util/findMixin.js
import _ from 'lodash'

export default function findMixin(css, mixin, onError) {
  const matches = []

  css.walkRules(rule => {
    if (rule.selectors.includes(mixin) && rule.parent.type === 'root') {
      matches.push(rule)
    }
  })

  if (_.isEmpty(matches) && _.isFunction(onError)) {
    onError()
  }

  return _.flatten(matches.map(match => match.clone().nodes))
}
=== src/util/defineClass.js
import _ from 'lodash'
import postcss from 'postcss'
import escapeClassName from './escapeClassName'

export default function(className, properties) {
  const decls = _.map(properties, (value, property) => {
    return postcss.decl({
      prop: `${property}`,
      value: `${value}`,
    })
  })

  return postcss
    .rule({
      selector: `.${escapeClassName(className)}`,
    })
    .append(decls)
}
=== src/util/defineClasses.js
import _ from 'lodash'
import defineClass from './defineClass'

export default function defineClasses(classes) {
  return _.map(classes, (properties, className) => {
    return defineClass(className, properties)
  })
}
=== src/util/responsive.js
import postcss from 'postcss'
import cloneNodes from './cloneNodes'

export default function responsive(rules) {
  return postcss
    .atRule({
      name: 'responsive',
    })
    .append(cloneNodes(rules))
}
=== src/util/escapeClassName.js
export default function escapeClassName(className) {
  return className.replace(/([^A-Za-z0-9\-])/g, '\\$1')
}
=== src/index.js
import path from 'path'

import _ from 'lodash'
import postcss from 'postcss'
import stylefmt from 'stylefmt'

import registerConfigAsDependency from './lib/registerConfigAsDependency'
import substitutePreflightAtRule from './lib/substitutePreflightAtRule'
import evaluateTailwindFunctions from './lib/evaluateTailwindFunctions'
import generateUtilities from './lib/generateUtilities'
import substituteHoverableAtRules from './lib/substituteHoverableAtRules'
import substituteFocusableAtRules from './lib/substituteFocusableAtRules'
import substituteResponsiveAtRules from './lib/substituteResponsiveAtRules'
import substituteScreenAtRules from './lib/substituteScreenAtRules'
import substituteClassApplyAtRules from './lib/substituteClassApplyAtRules'

const plugin = postcss.plugin('tailwind', config => {
  const plugins = []

  if (!_.isUndefined(config)) {
    plugins.push(registerConfigAsDependency(path.resolve(config)))
  }

  const lazyConfig = () => {
    if (_.isUndefined(config)) {
      return require('../defaultConfig')
    }

    delete require.cache[require.resolve(path.resolve(config))]
    return require(path.resolve(config))
  }

  return postcss(
    ...plugins,
    ...[
      substitutePreflightAtRule(lazyConfig),
      evaluateTailwindFunctions(lazyConfig),
      generateUtilities(lazyConfig),
      substituteHoverableAtRules(lazyConfig),
      substituteFocusableAtRules(lazyConfig),
      substituteResponsiveAtRules(lazyConfig),
      substituteScreenAtRules(lazyConfig),
      substituteClassApplyAtRules(lazyConfig),
      stylefmt,
    ]
  )
})

plugin.defaultConfig = function() {
  return _.cloneDeep(require('../defaultConfig'))
}

module.exports = plugin
=== src/build.js
import fs from 'fs'
import postcss from 'postcss'
import tailwind from '..'
import CleanCSS from 'clean-css'

function buildDistFile(filename) {
  return new Promise((resolve, reject) => {
    console.log(`Processing ./css/${filename}.css...`)

    fs.readFile(`./css/${filename}.css`, (err, css) => {
      if (err) throw err

      return postcss([tailwind(), require('autoprefixer')])
        .process(css, {
          from: `./css/${filename}.css`,
          to: `./dist/${filename}.css`,
          map: { inline: false },
        })
        .then(result => {
          fs.writeFileSync(`./dist/${filename}.css`, result.css)
          if (result.map) {
            fs.writeFileSync(`./dist/${filename}.css.map`, result.map)
          }
          return result
        })
        .then(result => {
          const minified = new CleanCSS().minify(result.css)
          fs.writeFileSync(`./dist/${filename}.min.css`, minified.styles)
        })
        .then(resolve)
        .catch(error => {
          console.log(error)
          reject()
        })
    })
  })
}

console.info('Building Tailwind!')

Promise.all([
  buildDistFile('preflight'),
  buildDistFile('utilities'),
  buildDistFile('tailwind'),
]).then(() => {
  console.log('Finished Building Tailwind!')
})
=== src/lib/substitutePreflightAtRule.js
import fs from 'fs'
import postcss from 'postcss'

export default function() {
  return function(css) {
    css.walkAtRules('tailwind', atRule => {
      if (atRule.params === 'preflight') {
        atRule.before(
          postcss.parse(fs.readFileSync(`${__dirname}/../../css/preflight.css`, 'utf8'))
        )
        atRule.remove()
      }
    })
  }
}
=== __tests__/applyAtRule.test.js
import postcss from 'postcss'
import plugin from '../src/lib/substituteClassApplyAtRules'

function run(input, opts = () => {}) {
  return postcss([plugin(opts)]).process(input)
}

test("it copies a class's declarations into itself", () => {
  const output = '.a { color: red; } .b { color: red; }'

  return run('.a { color: red; } .b { @apply .a; }').then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})

test("it doesn't copy a media query definition into itself", () => {
  const output = `.a {
            color: red;
        }

        @media (min-width: 300px) {
            .a { color: blue; }
        }

        .b {
            color: red;
        }`

  return run(
    `.a {
            color: red;
        }

        @media (min-width: 300px) {
            .a { color: blue; }
        }

        .b {
            @apply .a;
        }`
  ).then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})

test('it fails if the class does not exist', () => {
  run('.b { @apply .a; }').catch(error => {
    expect(error.reason).toEqual('No .a class found.')
  })
})
=== __tests__/sanity.test.js
import fs from 'fs'
import path from 'path'
import postcss from 'postcss'
import tailwind from '../src/index'

/**
 * Tests
 */
it('generates the right CSS', () => {
  const input = fs.readFileSync(path.resolve(`${__dirname}/fixtures/tailwind-input.css`), 'utf8')

  return postcss([tailwind()])
    .process(input)
    .then(result => {
      const expected = fs.readFileSync(
        path.resolve(`${__dirname}/fixtures/tailwind-output.css`),
        'utf8'
      )

      expect(result.css).toBe(expected)
    })
})

it('does not add any CSS if no Tailwind features are used', () => {
  return postcss([tailwind()])
    .process('')
    .then(result => {
      expect(result.css).toBe('')
    })
})
__tests__/fixtures:
tailwind-input.css
tailwind-output.css

css:
preflight.css
tailwind.css
utilities.css
---
extends: _layouts.documentation
title: "Border Style"
---

# Border Style

<div class="text-xl text-slate-light mb-4">
    Utilities for controlling the style of an element's borders.
</div>

@include('_partials.feature-badges', [
    'responsive' => true,
    'customizable' => false,
    'hover' => false,
    'focus' => false
])

@include('_partials.work-in-progress')

<div class="border-t border-grey-lighter">
    <table class="w-full text-left" style="border-collapse: collapse;">
        <thead>
          <tr>
              <th class="text-sm font-semibold text-grey-darker p-2 bg-grey-lightest">Class</th>
              <th class="text-sm font-semibold text-grey-darker p-2 bg-grey-lightest">Properties</th>
              <th class="text-sm font-semibold text-grey-darker p-2 bg-grey-lightest">Description</th>
          </tr>
        </thead>
        <tbody class="align-baseline">
            <tr>
                <td class="p-2 border-t border-smoke font-mono text-xs text-purple-dark">.border-dashed</td>
                <td class="p-2 border-t border-smoke font-mono text-xs text-blue-dark">border-style: dashed;</td>
                <td class="p-2 border-t border-smoke text-sm text-grey-darker">Sets the border style on an element to dashed.</td>
            </tr>
            <tr>
                <td class="p-2 border-t border-smoke-light font-mono text-xs text-purple-dark">.border-dotted</td>
                <td class="p-2 border-t border-smoke-light font-mono text-xs text-blue-dark">border-style: dotted;</td>
                <td class="p-2 border-t border-smoke-light text-sm text-grey-darker">Sets the border style on an element to dotted.</td>
            </tr>
            <tr>
                <td class="p-2 border-t border-smoke-light font-mono text-xs text-purple-dark">.border-none</td>
                <td class="p-2 border-t border-smoke-light font-mono text-xs text-blue-dark">border-style: none;</td>
                <td class="p-2 border-t border-smoke-light text-sm text-grey-darker">Disables the border on an element.</td>
            </tr>
        </tbody>
    </table>
</div>
lib
dist/tailwind.css
diff --git a/package.json b/package.json
index 8ad3516..762544a 100644
--- a/package.json
+++ b/package.json
@@ -50,7 +50,9 @@
     "postcss-functions": "^3.0.0",
     "stylefmt": "^6.0.0"
   },
-  "browserslist": ["> 1%"],
+  "browserslist": [
+    "> 1%"
+  ],
   "babel": {
     "presets": [
       [

~~~

#### 4. bash

~~~
cd /testbed; cat css/preflight.css | tail -120; cat __tests__/fixtures/tailwind-input.css; grep -n "border-dotted\|border-dashed" -B3 -A5 __tests__/fixtures/tailwind-output.css | head -80; grep -n -i "border-width: 0" -B12 -A6 __tests__/fixtures/tailwind-output.css | head -200; git log --oneline -- src/generators/borderStylesReset.js src/lib/substituteClassApplyAtRules.js css/preflight.css __tests__/fixtures | cat; npx jest 2>&1 | tail -30
~~~

**Result 4**

~~~
exit code 0, 11.9s
  display: inline-block;
}

/**
 * Add the correct display in IE.
 */

template {
  display: none;
}

/* Hidden
   ========================================================================== */

/**
 * Add the correct display in IE 10-.
 */

[hidden] {
  display: none;
}

/**
 * Manually forked from SUIT CSS Base: https://github.com/suitcss/base
 * A thin layer on top of normalize.css that provides a starting point more
 * suitable for web applications.
 */

/**
 * 1. Prevent padding and border from affecting element width
 * https://goo.gl/pYtbK7
 * 2. Change the default font family in all browsers (opinionated)
 */

html {
  box-sizing: border-box; /* 1 */
  font-family: sans-serif; /* 2 */
}

*,
*::before,
*::after {
  box-sizing: inherit;
}

/**
 * Removes the default spacing and border for appropriate elements.
 */

blockquote,
dl,
dd,
h1,
h2,
h3,
h4,
h5,
h6,
figure,
p,
pre {
  margin: 0;
}

button {
  background: transparent;
  border: 0;
  padding: 0;
}

/**
 * Work around a Firefox/IE bug where the transparent `button` background
 * results in a loss of the default `button` focus styles.
 */

button:focus {
  outline: 1px dotted;
  outline: 5px auto -webkit-focus-ring-color;
}

fieldset {
  border: 0;
  margin: 0;
  padding: 0;
}

iframe {
  border: 0;
}

/**
 * Suppress the focus outline on elements that cannot be accessed via keyboard.
 * This prevents an unwanted focus outline from appearing around elements that
 * might still respond to pointer events.
 */

[tabindex="-1"]:focus {
  outline: none !important;
}

/**
 * Tailwind custom reset styles
 */

textarea { resize: vertical; }

img { max-width: 100%; }

svg { fill: currentColor; }

button, input, optgroup, select, textarea { font-family: inherit; }

input::placeholder, textarea::placeholder {
    color: inherit;
    opacity: .5;
}

button, [role=button] {
    cursor: pointer;
}
@tailwind preflight;

@tailwind utilities;

@responsive {
    .example {
        @apply .font-bold;
        color: config('colors.red');
    }
}
1623-  background-size: contain;
1624-}
1625-
1626:.border-dashed {
1627-  border-width: 0;
1628-}
1629-
1630:.border-dotted {
1631-  border-width: 0;
1632-}
1633-
1634-.border {
1635-  border: 1px solid #dae4e9;
--
2096-  border-color: #ffebef;
2097-}
2098-
2099:.border-dashed {
2100-  border-style: dashed;
2101-}
2102-
2103:.border-dotted {
2104-  border-style: dotted;
2105-}
2106-
2107-.border-none {
2108-  border-style: none;
--
4583-    background-size: contain;
4584-  }
4585-
4586:  .sm\:border-dashed {
4587-    border-width: 0;
4588-  }
4589-
4590:  .sm\:border-dotted {
4591-    border-width: 0;
4592-  }
4593-
4594-  .sm\:border {
4595-    border: 1px solid #dae4e9;
--
5056-    border-color: #ffebef;
5057-  }
5058-
5059:  .sm\:border-dashed {
5060-    border-style: dashed;
5061-  }
5062-
5063:  .sm\:border-dotted {
5064-    border-style: dotted;
5065-  }
5066-
5067-  .sm\:border-none {
5068-    border-style: none;
--
7544-    background-size: contain;
7545-  }
7546-
7547:  .md\:border-dashed {
7548-    border-width: 0;
7549-  }
7550-
7551:  .md\:border-dotted {
7552-    border-width: 0;
7553-  }
7554-
7555-  .md\:border {
7556-    border: 1px solid #dae4e9;
--
8017-    border-color: #ffebef;
8018-  }
8019-
8020:  .md\:border-dashed {
8021-    border-style: dashed;
8022-  }
8023-
8024:  .md\:border-dotted {
8025-    border-style: dotted;
8026-  }
1615-  background-position: top;
1616-}
1617-
1618-.bg-cover {
1619-  background-size: cover;
1620-}
1621-
1622-.bg-contain {
1623-  background-size: contain;
1624-}
1625-
1626-.border-dashed {
1627:  border-width: 0;
1628-}
1629-
1630-.border-dotted {
1631:  border-width: 0;
1632-}
1633-
1634-.border {
1635-  border: 1px solid #dae4e9;
1636-}
1637-
--
4575-    background-position: top;
4576-  }
4577-
4578-  .sm\:bg-cover {
4579-    background-size: cover;
4580-  }
4581-
4582-  .sm\:bg-contain {
4583-    background-size: contain;
4584-  }
4585-
4586-  .sm\:border-dashed {
4587:    border-width: 0;
4588-  }
4589-
4590-  .sm\:border-dotted {
4591:    border-width: 0;
4592-  }
4593-
4594-  .sm\:border {
4595-    border: 1px solid #dae4e9;
4596-  }
4597-
--
7536-    background-position: top;
7537-  }
7538-
7539-  .md\:bg-cover {
7540-    background-size: cover;
7541-  }
7542-
7543-  .md\:bg-contain {
7544-    background-size: contain;
7545-  }
7546-
7547-  .md\:border-dashed {
7548:    border-width: 0;
7549-  }
7550-
7551-  .md\:border-dotted {
7552:    border-width: 0;
7553-  }
7554-
7555-  .md\:border {
7556-    border: 1px solid #dae4e9;
7557-  }
7558-
--
10497-    background-position: top;
10498-  }
10499-
10500-  .lg\:bg-cover {
10501-    background-size: cover;
10502-  }
10503-
10504-  .lg\:bg-contain {
10505-    background-size: contain;
10506-  }
10507-
10508-  .lg\:border-dashed {
10509:    border-width: 0;
10510-  }
10511-
10512-  .lg\:border-dotted {
10513:    border-width: 0;
10514-  }
10515-
10516-  .lg\:border {
10517-    border: 1px solid #dae4e9;
10518-  }
10519-
--
13458-    background-position: top;
13459-  }
13460-
13461-  .xl\:bg-cover {
13462-    background-size: cover;
13463-  }
13464-
13465-  .xl\:bg-contain {
13466-    background-size: contain;
13467-  }
13468-
13469-  .xl\:border-dashed {
13470:    border-width: 0;
13471-  }
13472-
13473-  .xl\:border-dotted {
13474:    border-width: 0;
13475-  }
13476-
13477-  .xl\:border {
13478-    border: 1px solid #dae4e9;
13479-  }
13480-
79a2bb3 Reformat files
9dbf588 fix eslint issues
ec60796 Add ESLinting and Prettier formatting and run an initial format on the codebase
00acae6 Apply default placeholder styling to textarea too
6aa1af3 Merge branch 'jake-dohm-fix-list-reset-overwrite'
78d6642 Move list utilities to very top, fix tests
37f0171 Add sans-serif to default font stack
c550cd1 Add all margin-auto utilities
b2b95d5 Register config file with Webpack for watching
e46cc65 Remove example class from dist build
7dbe400 Add new "scrolling-touch" and "scrolling-auto" utilities
65b9026 Drop mask alias
3ffe2a5 Document appearance-none
8cd13a8 Add hover to text style utilities
cacb048 Remove slate color entirely, and set new default border color
c70ce45 Remove slate and smoke colors
1ec990c Update test fixture for new colors
a01f57c Update default shadows
b705b53 Don't define rounded side variants for each size
05a172f Inline normalize.css
96e9e67 Rename tailwind() method to config()
9880e16 Don't double declare `font-family: inherit` on buttons
bf31452 Add position static utilitiy
eccf6ed Update colors in test fixture
a1e584d Merge branch 'master' into add-documentation-to-config
ea4b648 Allow font families to be defined as arrays
d566e11 Update fixture for new font sizes
0d5d31b Fix tests
564ac50 Reduce tracking-wide default to .05em
c92cbea Remove content-stretch utility
8d5840b Remove self-baseline utility
ec56027 Add self-auto utility
7c66d7b Rename flex-nowrap to flex-no-wrap
d0b3494 Merge pull request #193 from nothingworksinc/hoverable-weights
1a22d9a Inherit font on all form controls, not just inputs
eba5970 Add hover variants for font weight utilities
d4d39f6 Merge pull request #188 from nothingworksinc/rename-not-italic-to-roman
a6cc777 Update tests for new "roman" utility
64c3af5 Fix tests
ee804cb Use English for whitespace utilities
0a0ad88 Update tests
e92f3b3 Change weight and family prefix to `font`
c6f74d0 Remove prefixes from text style utilities
c20af34 Move default values for borders/rounded/shadows next to modifiers
7345fb0 Add really basic/naive sanity test
fc0e039 Use .5 opacity default for placeholder text
f1ad1d8 Add list-reset utility
cd41069 Extract reset to separate file, inline SUIT CSS Base, rename `@tailwind` at-rules
9a880d4 Escape class names provided in `@apply`
e5f603b Fix border style issues.
6bbbe47 Refactor `insertBefore` references to simpler `before`
2ef0183 Convert new stuff to use ES6 modules
525146f Format everything uses 2 spaces instead of 4
1e1d45e Break Tailwind out into 3 private plugins, bake in cssnext and stylefmt
aa46fb9 Restructure and add build process
  ● Console

    console.warn node_modules/postcss/lib/warn-once.js:11
      Without `from` option PostCSS could generate wrong source map and will not find Browserslist config. Set it to CSS file path or to `undefined` to prevent this warning.

 PASS  __tests__/configFunction.test.js
  ● Console

    console.warn node_modules/postcss/lib/warn-once.js:11
      Without `from` option PostCSS could generate wrong source map and will not find Browserslist config. Set it to CSS file path or to `undefined` to prevent this warning.

 PASS  __tests__/applyAtRule.test.js
  ● Console

    console.warn node_modules/postcss/lib/warn-once.js:11
      Without `from` option PostCSS could generate wrong source map and will not find Browserslist config. Set it to CSS file path or to `undefined` to prevent this warning.

 PASS  __tests__/importsConfig.test.js
 PASS  __tests__/sanity.test.js (5.097s)
  ● Console

    console.warn node_modules/postcss/lib/warn-once.js:11
      Without `from` option PostCSS could generate wrong source map and will not find Browserslist config. Set it to CSS file path or to `undefined` to prevent this warning.


Test Suites: 8 passed, 8 total
Tests:       17 passed, 17 total
Snapshots:   0 total
Time:        8.416s
Ran all test suites.

~~~

#### 5. bash

~~~
cd /testbed; git show e5f603b --stat --format='%h %s%n%b' | cat; git show e5f603b -- src | head -150; cat src/lib/evaluateTailwindFunctions.js __tests__/configFunction.test.js __tests__/importsConfig.test.js; cat css/tailwind.css css/utilities.css; grep -n -i "border" defaultConfig.js; sed -n '/borderWidths/,/},/p' defaultConfig.js; git show 8d5840b --stat | cat; git log --format='%h %s' -15 --stat -- src/generators | head -80
~~~

**Result 5**

~~~
exit code 0, 0.4s
e5f603b Fix border style issues.


 src/generators/borderStylesReset.js | 12 ++++++++++++
 src/lib/generateUtilities.js        |  2 ++
 2 files changed, 14 insertions(+)
commit e5f603bba2b9941b19e53672838f0829cde7df3d
Author: [author removed]
Date:   Mon Oct 2 16:59:18 2017 -0400

    Fix border style issues.

diff --git a/src/generators/borderStylesReset.js b/src/generators/borderStylesReset.js
new file mode 100644
index 0000000..230dfc8
--- /dev/null
+++ b/src/generators/borderStylesReset.js
@@ -0,0 +1,12 @@
+import defineClasses from '../util/defineClasses'
+
+export default function() {
+  return defineClasses({
+    'border-dashed': {
+      'border-width': '0',
+    },
+    'border-dotted': {
+      'border-width': '0',
+    },
+  })
+}
diff --git a/src/lib/generateUtilities.js b/src/lib/generateUtilities.js
index 5dd24f6..50310fe 100644
--- a/src/lib/generateUtilities.js
+++ b/src/lib/generateUtilities.js
@@ -2,6 +2,7 @@ import _ from 'lodash'
 import backgroundColors from '../generators/backgroundColors'
 import backgroundSize from '../generators/backgroundSize'
 import borderColors from '../generators/borderColors'
+import borderStylesReset from '../generators/borderStylesReset'
 import borderStyles from '../generators/borderStyles'
 import borderWidths from '../generators/borderWidths'
 import constrain from '../generators/constrain'
@@ -47,6 +48,7 @@ export default function(options) {
           verticalAlign(options),
           backgroundColors(options),
           backgroundSize(options),
+          borderStylesReset(options),
           borderWidths(options),
           borderColors(options),
           borderStyles(options),
import _ from 'lodash'
import functions from 'postcss-functions'

export default function(config) {
  const options = config()

  return functions({
    functions: {
      config: (path, defaultValue) => {
        return _.get(options, _.trim(path, `'"`), defaultValue)
      },
    },
  })
}
import postcss from 'postcss'
import plugin from '../src/lib/evaluateTailwindFunctions'

function run(input, opts = {}) {
  return postcss([plugin(() => opts)]).process(input)
}

test('it looks up values in the config using dot notation', () => {
  const input = `
    .banana { color: config('colors.yellow'); }
  `

  const output = `
    .banana { color: #f7cc50; }
  `

  return run(input, {
    colors: {
      yellow: '#f7cc50',
    },
  }).then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})

test('quotes are optional around the lookup path', () => {
  const input = `
    .banana { color: config(colors.yellow); }
  `

  const output = `
    .banana { color: #f7cc50; }
  `

  return run(input, {
    colors: {
      yellow: '#f7cc50',
    },
  }).then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})

test('a default value can be provided', () => {
  const input = `
    .cookieMonster { color: config('colors.blue', #0000ff); }
  `

  const output = `
    .cookieMonster { color: #0000ff; }
  `

  return run(input, {
    colors: {
      yellow: '#f7cc50',
    },
  }).then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})

test('quotes are preserved around default values', () => {
  const input = `
    .heading { font-family: config('fonts.sans', "Helvetica Neue"); }
  `

  const output = `
    .heading { font-family: "Helvetica Neue"; }
  `

  return run(input, {
    fonts: {
      serif: 'Constantia',
    },
  }).then(result => {
    expect(result.css).toEqual(output)
    expect(result.warnings().length).toBe(0)
  })
})
import tailwind from '../src/index'
import config from '../defaultConfig.js'

test('it can accept a config file', () => {
  tailwind('./defaultConfig.js')
  expect(tailwind.defaultConfig()).toEqual(config)
})
@tailwind preflight;

@tailwind utilities;
@tailwind utilities;
364:  | Border widths                     https://tailwindcss.com/docs/border-width
367:  | Here is where you define your border widths. Take note that border
369:  | width that will be used when you do not specify a border width.
371:  | Class name: .border{-side?}{-width?}
375:  borderWidths: {
386:  | Border colors                     https://tailwindcss.com/docs/border-color
389:  | Here is where you define your border colors. By default these use the
393:  | Take note that border colors require a special "default" value set
395:  | specify a border color.
397:  | Class name: .border-{color}
401:  borderColors: Object.assign({ default: colors['grey-light'] }, colors),
406:  | Border radius                    https://tailwindcss.com/docs/border-radius
409:  | Here is where you define your border radius values. If a `default` radius
417:  borderRadius: {
  borderWidths: {
    default: '1px',
    '0': '0',
    '2': '2px',
    '4': '4px',
    '8': '8px',
  },
commit 8d5840b38b158bd5c16a79b22fcfd9a7231b9491
Author: [author removed]
Date:   Tue Oct 24 07:50:38 2017 -0400

    Remove self-baseline utility

    Has no browser support and I can't even really understand how it would work.

    Closes #198.

 __tests__/fixtures/tailwind.css | 20 --------------------
 src/generators/flex.js          |  3 ---
 2 files changed, 23 deletions(-)
bab36e0 Fix ESLint issues

 src/generators/spacing.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
06ed308 change print width to 100 characters

 src/generators/borderWidths.js | 4 +---
 src/generators/rounded.js      | 9 +++------
 src/generators/shadows.js      | 9 +++------
 3 files changed, 7 insertions(+), 15 deletions(-)
79a2bb3 Reformat files

 src/generators/backgroundColors.js    |  2 +-
 src/generators/backgroundPositions.js |  2 +-
 src/generators/backgroundSize.js      |  6 +--
 src/generators/borderColors.js        |  2 +-
 src/generators/borderStyles.js        |  8 ++--
 src/generators/borderStylesReset.js   |  6 +--
 src/generators/borderWidths.js        | 26 ++++++------
 src/generators/container.js           |  8 ++--
 src/generators/cursor.js              |  2 +-
 src/generators/display.js             | 16 ++++----
 src/generators/flex.js                | 76 +++++++++++++++++------------------
 src/generators/floats.js              |  2 +-
 src/generators/forms.js               |  2 +-
 src/generators/lists.js               |  4 +-
 src/generators/opacity.js             |  2 +-
 src/generators/overflow.js            |  6 +--
 src/generators/pointerEvents.js       |  2 +-
 src/generators/position.js            |  9 ++++-
 src/generators/resize.js              |  2 +-
 src/generators/rounded.js             | 12 +++---
 src/generators/shadows.js             |  2 +-
 src/generators/sizing.js              | 14 +++----
 src/generators/spacing.js             | 54 ++++++++++++-------------
 src/generators/textAlign.js           |  2 +-
 src/generators/textColors.js          |  2 +-
 src/generators/textFonts.js           |  2 +-
 src/generators/textLeading.js         |  2 +-
 src/generators/textSizes.js           |  2 +-
 src/generators/textStyle.js           |  6 +--
 src/generators/textTracking.js        |  2 +-
 src/generators/textWeights.js         |  2 +-
 src/generators/textWrap.js            |  4 +-
 src/generators/userSelect.js          |  2 +-
 src/generators/verticalAlign.js       |  2 +-
 src/generators/visibility.js          |  2 +-
 src/generators/zIndex.js              |  2 +-
 36 files changed, 152 insertions(+), 145 deletions(-)
9dbf588 fix eslint issues

 src/generators/borderWidths.js | 3 +--
 src/generators/container.js    | 1 +
 src/generators/textColors.js   | 2 +-
 src/generators/textStyle.js    | 1 -
 4 files changed, 3 insertions(+), 4 deletions(-)
ec60796 Add ESLinting and Prettier formatting and run an initial format on the codebase

 src/generators/backgroundColors.js    | 12 +++---
 src/generators/backgroundPositions.js |  2 +-
 src/generators/backgroundSize.js      |  6 +--
 src/generators/borderColors.js        | 12 +++---
 src/generators/borderStyles.js        |  8 ++--
 src/generators/borderStylesReset.js   |  6 +--
 src/generators/borderWidths.js        | 30 +++++++-------
 src/generators/container.js           | 29 +++++++------
 src/generators/cursor.js              |  6 +--
 src/generators/display.js             | 24 +++++------
 src/generators/flex.js                | 78 +++++++++++++++++------------------
 src/generators/floats.js              | 14 ++++---
 src/generators/forms.js               |  2 +-
 src/generators/lists.js               |  6 +--
 src/generators/opacity.js             |  4 +-
 src/generators/overflow.js            | 12 ++++--
 src/generators/pointerEvents.js       |  2 +-
 src/generators/position.js            | 10 ++---
 src/generators/resize.js              |  6 +--
 src/generators/rounded.js             | 24 +++++++----
 src/generators/shadows.js             | 11 +++--
 src/generators/sizing.js              | 16 +++----

~~~

#### 6. bash

~~~
cd /testbed; ls docs docs/source/docs; cat docs/source/docs/border-width.blade.md; grep -rn -i "preflight" docs/source --include=*.md --include=*.less --include=*.css --include=*.php| head -30; grep -rn "border-width\|border-solid\|<hr\|@apply" docs/source docs/*.js README.md --include=* -r | grep -v "node_modules\|/build" | cut -c1-200| head -40; sed -n 540,640p __tests__/fixtures/tailwind-output.css; sed -n 1626,1860p __tests__/fixtures/tailwind-output.css
~~~

**Result 6**

~~~
exit code 0, 0.2s
docs:
bootstrap.php
composer.json
composer.lock
config.php
config.production.php
package.json
source
svgo.yml
tailwind.js
tasks
webpack.mix.js
yarn.lock

docs/source/docs:
adding-new-utilities.blade.md
background-color.blade.md
background-position.blade.md
background-size.blade.md
border-color.blade.md
border-radius.blade.md
border-style.blade.md
border-width.blade.md
colors.blade.md
configuration.blade.md
container.blade.md
cursor.blade.md
display.blade.md
examples
extracting-components.blade.md
flexbox-align-content.blade.md
flexbox-align-items.blade.md
flexbox-align-self.blade.md
flexbox-direction.blade.md
flexbox-display.blade.md
flexbox-flex-grow-shrink.blade.md
flexbox-justify-content.blade.md
flexbox-wrapping.blade.md
flexbox.blade.md
floats.blade.md
font-weight.blade.md
fonts.blade.md
forms.blade.md
functions-and-directives.blade.md
grid.blade.md
height.blade.md
installation.blade.md
letter-spacing.blade.md
line-height.blade.md
lists.blade.md
max-height.blade.md
max-width.blade.md
min-height.blade.md
min-width.blade.md
opacity.blade.md
overflow.blade.md
pointer-events.blade.md
positioning.blade.md
resize.blade.md
responsive-design.blade.md
safari-pinned-tab.svg
shadows.blade.md
spacing.blade.md
svg.blade.md
text-alignment.blade.md
text-color.blade.md
text-sizing.blade.md
text-style.blade.md
user-select.blade.md
vertical-alignment.blade.md
visibility.blade.md
what-is-tailwind.blade.md
whitespace-and-wrapping.blade.md
width.blade.md
working-utility-first.blade.md
z-index.blade.md
---
extends: _layouts.documentation
title: "Border Width"
---

# Border Width

<div class="text-xl text-slate-light mb-4">
    Utilities for controlling the width an element's borders.
</div>

@include('_partials.feature-badges', [
    'responsive' => true,
    'customizable' => true,
    'hover' => false,
    'focus' => false
])

@include('_partials.work-in-progress')

Add borders to any element using the `.border{-side?}{-width?}` syntax.

For example, `.border` would add a `1px` border to all sides of the element, where `.border-b-4` would add a `4px` border to the bottom of the element.

<div class="flex items-start mt-8 text-sm leading-none">
    <div class="pr-12">
        <div class="mb-3 text-slate uppercase">Class</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">border</code></div>
    </div>
    <div class="pl-12 pr-12 border-l">
        <div class="mb-3 text-slate"><span class="uppercase">Side</span> <span class="text-slate-light text-xs">(optional)</span></div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded bg-smoke-light">&nbsp;</code> All <em class="text-xs text-slate-light">(default)</em></div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">t</code> Top</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">r</code> Right</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">b</code> Bottom</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">l</code> Left</div>
    </div>
    <div class="pl-12 border-l">
        <div class="mb-3 text-slate"><span class="uppercase">Width</span> <span class="text-slate-light text-xs">(optional)</span></div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">0</code> 0px</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded bg-smoke-light">&nbsp;</code> 1px <em class="text-xs text-slate-light">(default)</em></div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">2</code> 2px</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">4</code> 4px</div>
        <div><code class="inline-block my-1 mr-1 px-2 py-1 font-mono border rounded">8</code> 8px</div>
    </div>
</div>
docs/source/docs/functions-and-directives.blade.md:12:Use the `@@tailwind` directive to insert Tailwind's `preflight` and `utilities` styles into your CSS. Here's a full example of how you might do this:
docs/source/docs/functions-and-directives.blade.md:20: * https://github.com/tailwindcss/tailwindcss/blob/master/css/preflight.css
docs/source/docs/functions-and-directives.blade.md:22:@@tailwind preflight;
docs/source/docs/adding-new-utilities.blade.md:17:@@tailwind preflight;
docs/source/docs/adding-new-utilities.blade.md:50:@@tailwind preflight;
docs/source/docs/adding-new-utilities.blade.md:64:@@tailwind preflight;
docs/source/docs/adding-new-utilities.blade.md:76:@@tailwind preflight;
docs/source/docs/adding-new-utilities.blade.md:92:/* Preflight styles rendered here... */
docs/source/docs/installation.blade.md:35:Use the `@@tailwind` directive to inject Tailwind's `preflight` and `utilities` styles into your CSS.
docs/source/docs/installation.blade.md:45: * https://github.com/tailwindcss/tailwindcss/blob/master/css/preflight.css
docs/source/docs/installation.blade.md:47:@@tailwind preflight;
docs/source/docs/extracting-components.blade.md:177:@@tailwind preflight;
docs/source/docs/extracting-components.blade.md:195:@@tailwind preflight;
docs/source/_assets/less/main.less:1:@tailwind preflight;
docs/source/_layouts/documentation.blade.php:83:                            <a href="{{ $page->baseUrl }}/docs/border-width" class="hover:underline block mb-2 {{ $page->active(['/docs/border-width', '
docs/source/_layouts/documentation.blade.php:84:                            <ul class="pl-4 {{ $page->active(['/docs/border-width', '/docs/border-color', '/docs/border-style']) ? 'block' : 'hidden' }}
docs/source/_layouts/documentation.blade.php:85:                                <li class="mb-3"><a href="{{ $page->baseUrl }}/docs/border-width" class="hover:underline {{ $page->active('/docs/border-
docs/source/docs/functions-and-directives.blade.md:31:### `@@apply`
docs/source/docs/functions-and-directives.blade.md:33:Use `@@apply` to mixin the contents of existing classes into your custom CSS.
docs/source/docs/functions-and-directives.blade.md:39:  @@apply .font-bold .py-2 .px-4 .rounded;
docs/source/docs/functions-and-directives.blade.md:42:  @@apply .bg-blue .text-white;
docs/source/docs/functions-and-directives.blade.md:45:  @@apply .bg-blue-dark;
docs/source/docs/functions-and-directives.blade.md:49:Note that `@@apply` **will not work** for mixing in hover or responsive variants of another utility. Instead, mix in the plain version of that uti
docs/source/docs/functions-and-directives.blade.md:54:  @@apply .block .bg-red;
docs/source/docs/functions-and-directives.blade.md:55:  @@apply .md:inline-block;
docs/source/docs/functions-and-directives.blade.md:56:  @@apply .hover:bg-blue;
docs/source/docs/functions-and-directives.blade.md:61:  @@apply .block .bg-red;
docs/source/docs/functions-and-directives.blade.md:64:  @@apply .bg-blue;
docs/source/docs/functions-and-directives.blade.md:68:    @@apply .inline-block;
docs/source/docs/functions-and-directives.blade.md:149:While it's recommended to use the `@@apply` directive to compose custom CSS out of existing utility classes whenever possible, sometimes you need
docs/source/docs/examples/buttons.blade.md:42:    @apply&nbsp;.font-bold .py-2 .px-4 .rounded;
docs/source/docs/examples/buttons.blade.md:45:    @apply&nbsp;.bg-blue .text-white;
docs/source/docs/examples/buttons.blade.md:48:    @apply&nbsp;.bg-blue-dark;
docs/source/docs/what-is-tailwind.blade.md:89:    @apply&nbsp;.font-bold .py-2 .px-4 .rounded;
docs/source/docs/what-is-tailwind.blade.md:92:    @apply&nbsp;.bg-blue .text-white;
docs/source/docs/what-is-tailwind.blade.md:95:    @apply&nbsp;.bg-blue-dark;
docs/source/docs/extracting-components.blade.md:31:## Extracting utility patterns with `@apply`
docs/source/docs/extracting-components.blade.md:35:To make this as easy as possible, Tailwind provides the `@apply` directive for applying the styles of existing utilities to new component classes.
docs/source/docs/extracting-components.blade.md:37:Here's what a `.btn-blue` class might look like using `@apply` to compose it from existing utilities:
docs/source/docs/extracting-components.blade.md:51:  @@apply .bg-blue .text-white .font-bold .py-2 .px-4 .rounded;
docs/source/docs/extracting-components.blade.md:54:  @@apply .bg-blue-dark;
docs/source/docs/extracting-components.blade.md:91:  @@apply .bg-blue .text-white .font-bold .py-2 .px-4 .rounded;
docs/source/docs/extracting-components.blade.md:94:  @@apply .bg-blue-dark;
docs/source/docs/extracting-components.blade.md:98:  @@apply .bg-grey-light .text-grey-darkest .font-bold .py-2 .px-4 .rounded;
docs/source/docs/extracting-components.blade.md:101:  @@apply .bg-grey;
docs/source/docs/extracting-components.blade.md:113:  @@apply .font-bold .py-2 .px-4 .rounded;
docs/source/docs/extracting-components.blade.md:117:  @@apply .bg-blue .text-white;
docs/source/docs/extracting-components.blade.md:120:  @@apply .bg-blue-dark;
docs/source/docs/extracting-components.blade.md:124:  @@apply .bg-grey-light .text-grey-darkest;
docs/source/docs/extracting-components.blade.md:127:  @@apply .bg-grey;
docs/source/docs/extracting-components.blade.md:180:  @@apply .font-bold .py-2 .px-4 .rounded;
docs/source/docs/extracting-components.blade.md:183:  @@apply .bg-blue .text-white;
docs/source/docs/extracting-components.blade.md:186:  @@apply .bg-blue-dark;
docs/source/_assets/less/prism.less:10:    @apply .font-mono;
  fill: currentColor;
}

button,
input,
optgroup,
select,
textarea {
  font-family: inherit;
}

input::placeholder,
textarea::placeholder {
  color: inherit;
  opacity: .5;
}

button,
[role=button] {
  cursor: pointer;
}

.container {
  width: 100%;
}

@media (min-width: 576px) {
  .container {
    max-width: 576px;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 768px;
  }
}

@media (min-width: 992px) {
  .container {
    max-width: 992px;
  }
}

@media (min-width: 1200px) {
  .container {
    max-width: 1200px;
  }
}

.list-reset {
  list-style: none;
  margin: 0;
  padding: 0;
}

.appearance-none {
  appearance: none;
}

.text-xs {
  font-size: .75rem;
}

.text-sm {
  font-size: .875rem;
}

.text-base {
  font-size: 1rem;
}

.text-lg {
  font-size: 1.125rem;
}

.text-xl {
  font-size: 1.25rem;
}

.text-2xl {
  font-size: 1.5rem;
}

.text-3xl {
  font-size: 1.875rem;
}

.text-4xl {
  font-size: 2.25rem;
}

.text-5xl {
  font-size: 3rem;
}

.font-hairline,
.hover\:font-hairline:hover {
  font-weight: 100;
}

.border-dashed {
  border-width: 0;
}

.border-dotted {
  border-width: 0;
}

.border {
  border: 1px solid #dae4e9;
}

.border-t {
  border-top: 1px solid #dae4e9;
}

.border-r {
  border-right: 1px solid #dae4e9;
}

.border-b {
  border-bottom: 1px solid #dae4e9;
}

.border-l {
  border-left: 1px solid #dae4e9;
}

.border-0 {
  border: 0;
}

.border-t-0 {
  border-top: 0;
}

.border-r-0 {
  border-right: 0;
}

.border-b-0 {
  border-bottom: 0;
}

.border-l-0 {
  border-left: 0;
}

.border-2 {
  border: 2px solid #dae4e9;
}

.border-t-2 {
  border-top: 2px solid #dae4e9;
}

.border-r-2 {
  border-right: 2px solid #dae4e9;
}

.border-b-2 {
  border-bottom: 2px solid #dae4e9;
}

.border-l-2 {
  border-left: 2px solid #dae4e9;
}

.border-4 {
  border: 4px solid #dae4e9;
}

.border-t-4 {
  border-top: 4px solid #dae4e9;
}

.border-r-4 {
  border-right: 4px solid #dae4e9;
}

.border-b-4 {
  border-bottom: 4px solid #dae4e9;
}

.border-l-4 {
  border-left: 4px solid #dae4e9;
}

.border-8 {
  border: 8px solid #dae4e9;
}

.border-t-8 {
  border-top: 8px solid #dae4e9;
}

.border-r-8 {
  border-right: 8px solid #dae4e9;
}

.border-b-8 {
  border-bottom: 8px solid #dae4e9;
}

.border-l-8 {
  border-left: 8px solid #dae4e9;
}

.border-transparent,
.hover\:border-transparent:hover {
  border-color: transparent;
}

.border-black,
.hover\:border-black:hover {
  border-color: #222b2f;
}

.border-grey-darkest,
.hover\:border-grey-darkest:hover {
  border-color: #364349;
}

.border-grey-darker,
.hover\:border-grey-darker:hover {
  border-color: #596a73;
}

.border-grey-dark,
.hover\:border-grey-dark:hover {
  border-color: #70818a;
}

.border-grey,
.hover\:border-grey:hover {
  border-color: #9babb4;
}

.border-grey-light,
.hover\:border-grey-light:hover {
  border-color: #dae4e9;
}

.border-grey-lighter,
.hover\:border-grey-lighter:hover {
  border-color: #f3f7f9;
}

.border-grey-lightest,
.hover\:border-grey-lightest:hover {
  border-color: #fafcfc;
}

.border-white,
.hover\:border-white:hover {
  border-color: #ffffff;
}

.border-red-darkest,
.hover\:border-red-darkest:hover {
  border-color: #420806;
}

.border-red-darker,
.hover\:border-red-darker:hover {
  border-color: #6a1b19;
}

.border-red-dark,
.hover\:border-red-dark:hover {
  border-color: #cc1f1a;
}

.border-red,
.hover\:border-red:hover {
  border-color: #e3342f;
}

.border-red-light,
.hover\:border-red-light:hover {
  border-color: #ef5753;
}

.border-red-lighter,
.hover\:border-red-lighter:hover {
  border-color: #f9acaa;
}

.border-red-lightest,
.hover\:border-red-lightest:hover {
  border-color: #fcebea;
}

.border-orange-darkest,
.hover\:border-orange-darkest:hover {
  border-color: #542605;
}

.border-orange-darker,
.hover\:border-orange-darker:hover {
  border-color: #7f4012;
}

.border-orange-dark,
.hover\:border-orange-dark:hover {
  border-color: #de751f;
}

.border-orange,
.hover\:border-orange:hover {
  border-color: #f6993f;
}

.border-orange-light,
.hover\:border-orange-light:hover {
  border-color: #faad63;
}

.border-orange-lighter,
.hover\:border-orange-lighter:hover {
  border-color: #fcd9b6;
}

.border-orange-lightest,
.hover\:border-orange-lightest:hover {
  border-color: #fff5eb;
}

.border-yellow-darkest,
.hover\:border-yellow-darkest:hover {
  border-color: #453411;
}

.border-yellow-darker,
.hover\:border-yellow-darker:hover {

~~~

**Solver note**

~~~
The base styles need a zero-width default, since the `border-style` reset alone still leaves a medium border on every side, so I'll move that into the base and make the width utilities set only widths; tests come first.


~~~

#### 7. create

~~~
{
 "path": "__tests__/borderUtilities.test.js",
 "content": "import postcss from 'postcss'\nimport tailwind from '../src/index'\nimport borderStyles from '../src/generators/borderStyles'\nimport borderWidths from '../src/generators/borderWidths'\nimport evaluateTailwindFunctions from '../src/lib/evaluateTailwindFunctions'\nimport substitutePreflightAtRule from '../src/lib/substitutePreflightAtRule'\n\nfunction declarationsOf(css, selector) {\n  const found = []\n\n  postcss.parse(css).walkRules(rule => {\n    if (rule.parent.type === 'root' && rule.selector === selector) {\n      rule.walkDecls(decl => {\n        found.push(`${decl.prop}: ${decl.value}`)\n      })\n    }\n  })\n\n  return found\n}\n\nfunction applied(classes) {\n  return postcss([tailwind()])\n    .process(`@tailwind utilities; .test { @apply ${classes}; }`, { from: undefined })\n    .then(result => declarationsOf(result.css, '.test'))\n}\n\nfunction toProperties(rules) {\n  return rules.map(rule => [rule.selector, rule.nodes.map(String).join('; ')])\n}\n\n;['solid', 'dashed', 'dotted', 'none'].forEach(style => {\n  test(`applying border-${style} only sets the border style`, () => {\n    return applied(`border-${style}`).then(declarations => {\n      expect(declarations).toEqual([`border-style: ${style}`])\n    })\n  })\n})\n\ntest('border width, color and style can be applied together in any order', () => {\n  const expected = ['border-color: #e3342f', 'border-style: dotted', 'border-width: 2px']\n\n  return Promise.all([\n    applied('.border-2 .border-red .border-dotted'),\n    applied('.border-dotted .border-red .border-2'),\n    applied('.border-red .border-dotted .border-2'),\n  ]).then(results => {\n    results.forEach(declarations => {\n      expect(declarations.sort()).toEqual(expected)\n    })\n  })\n})\n\ntest('a border style can be applied to a single side', () => {\n  return applied('.border-dashed .border-t').then(declarations => {\n    expect(declarations).toEqual(['border-style: dashed', 'border-top-width: 1px'])\n  })\n})\n\ntest('border style utilities only define a border style', () => {\n  expect(toProperties(borderStyles())).toEqual([\n    ['.border-solid', 'border-style: solid'],\n    ['.border-dashed', 'border-style: dashed'],\n    ['.border-dotted', 'border-style: dotted'],\n    ['.border-none', 'border-style: none'],\n  ])\n})\n\ntest('border width utilities only define border widths', () => {\n  const rules = borderWidths({\n    borderWidths: { default: '1px', '0': '0', '2': '2px' },\n    borderColors: { default: 'red' },\n  })\n\n  expect(toProperties(rules)).toEqual([\n    ['.border', 'border-width: 1px'],\n    ['.border-t', 'border-top-width: 1px'],\n    ['.border-r', 'border-right-width: 1px'],\n    ['.border-b', 'border-bottom-width: 1px'],\n    ['.border-l', 'border-left-width: 1px'],\n    ['.border-0', 'border-width: 0'],\n    ['.border-t-0', 'border-top-width: 0'],\n    ['.border-r-0', 'border-right-width: 0'],\n    ['.border-b-0', 'border-bottom-width: 0'],\n    ['.border-l-0', 'border-left-width: 0'],\n    ['.border-2', 'border-width: 2px'],\n    ['.border-t-2', 'border-top-width: 2px'],\n    ['.border-r-2', 'border-right-width: 2px'],\n    ['.border-b-2', 'border-bottom-width: 2px'],\n    ['.border-l-2', 'border-left-width: 2px'],\n  ])\n})\n\nfunction preflightBorders(config) {\n  return postcss([substitutePreflightAtRule(() => config), evaluateTailwindFunctions(() => config)])\n    .process('@tailwind preflight;', { from: undefined })\n    .then(result => {\n      return declarationsOf(result.css, '*,\\n*::before,\\n*::after').filter(declaration =>\n        declaration.startsWith('border')\n      )\n    })\n}\n\ntest('preflight gives every element an invisible solid border in the default color', () => {\n  return preflightBorders({ borderColors: { default: 'red' } }).then(declarations => {\n    expect(declarations).toEqual(['border-width: 0', 'border-style: solid', 'border-color: red'])\n  })\n})\n\ntest('the preflight border color falls back to currentColor', () => {\n  return preflightBorders({}).then(declarations => {\n    expect(declarations).toEqual([\n      'border-width: 0',\n      'border-style: solid',\n      'border-color: currentColor',\n    ])\n  })\n})\n"
}
~~~

**Result 7**

~~~
Created __tests__/borderUtilities.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; npx jest __tests__/borderUtilities 2>&1 | grep -v "^\s*at " | grep "✓\|✕\|Tests:\|●" | sort -u; F=__tests__/fixtures/tailwind-output.css; grep -n "border-\(top\|right\|bottom\|left\): " $F | awk -F: '{print $2 $3}' | sort | uniq -c; grep -n "border: \|border-\(top\|right\|bottom\|left\): " $F | head -12; grep -n "solid #dae4e9" $F | awk -F: '{print $2 $3}'|sort | uniq -c; sed -n 520,541p $F
~~~

**Result 8**

~~~
exit code 0, 6.8s
  ● a border style can be applied to a single side
  ● applying border-dashed only sets the border style
  ● applying border-dotted only sets the border style
  ● applying border-solid only sets the border style
  ● border style utilities only define a border style
  ● border width utilities only define border widths
  ● border width, color and style can be applied together in any order
  ● preflight gives every element an invisible solid border in the default color
  ● the preflight border color falls back to currentColor
  ✓ applying border-none only sets the border style (231ms)
  ✕ a border style can be applied to a single side (241ms)
  ✕ applying border-dashed only sets the border style (486ms)
  ✕ applying border-dotted only sets the border style (267ms)
  ✕ applying border-solid only sets the border style (168ms)
  ✕ border style utilities only define a border style (6ms)
  ✕ border width utilities only define border widths (8ms)
  ✕ border width, color and style can be applied together in any order (678ms)
  ✕ preflight gives every element an invisible solid border in the default color (29ms)
  ✕ the preflight border color falls back to currentColor (11ms)
Tests:       9 failed, 1 passed, 10 total
      4     border-bottom 0;
      4     border-bottom 1px solid #dae4e9;
      4     border-bottom 2px solid #dae4e9;
      4     border-bottom 4px solid #dae4e9;
      4     border-bottom 8px solid #dae4e9;
      4     border-left 0;
      4     border-left 1px solid #dae4e9;
      4     border-left 2px solid #dae4e9;
      4     border-left 4px solid #dae4e9;
      4     border-left 8px solid #dae4e9;
      4     border-right 0;
      4     border-right 1px solid #dae4e9;
      4     border-right 2px solid #dae4e9;
      4     border-right 4px solid #dae4e9;
      4     border-right 8px solid #dae4e9;
      4     border-top 0;
      4     border-top 1px solid #dae4e9;
      4     border-top 2px solid #dae4e9;
      4     border-top 4px solid #dae4e9;
      4     border-top 8px solid #dae4e9;
      1   border-bottom 0;
      1   border-bottom 1px solid #dae4e9;
      1   border-bottom 2px solid #dae4e9;
      1   border-bottom 4px solid #dae4e9;
      1   border-bottom 8px solid #dae4e9;
      1   border-bottom none; /* 1 */
      1   border-left 0;
      1   border-left 1px solid #dae4e9;
      1   border-left 2px solid #dae4e9;
      1   border-left 4px solid #dae4e9;
      1   border-left 8px solid #dae4e9;
      1   border-right 0;
      1   border-right 1px solid #dae4e9;
      1   border-right 2px solid #dae4e9;
      1   border-right 4px solid #dae4e9;
      1   border-right 8px solid #dae4e9;
      1   border-top 0;
      1   border-top 1px solid #dae4e9;
      1   border-top 2px solid #dae4e9;
      1   border-top 4px solid #dae4e9;
      1   border-top 8px solid #dae4e9;
114:  border-bottom: none; /* 1 */
493:  border: 0;
508:  border: 0;
514:  border: 0;
1635:  border: 1px solid #dae4e9;
1639:  border-top: 1px solid #dae4e9;
1643:  border-right: 1px solid #dae4e9;
1647:  border-bottom: 1px solid #dae4e9;
1651:  border-left: 1px solid #dae4e9;
1655:  border: 0;
1659:  border-top: 0;
1663:  border-right: 0;
      4     border 1px solid #dae4e9;
      4     border 2px solid #dae4e9;
      4     border 4px solid #dae4e9;
      4     border 8px solid #dae4e9;
      4     border-bottom 1px solid #dae4e9;
      4     border-bottom 2px solid #dae4e9;
      4     border-bottom 4px solid #dae4e9;
      4     border-bottom 8px solid #dae4e9;
      4     border-left 1px solid #dae4e9;
      4     border-left 2px solid #dae4e9;
      4     border-left 4px solid #dae4e9;
      4     border-left 8px solid #dae4e9;
      4     border-right 1px solid #dae4e9;
      4     border-right 2px solid #dae4e9;
      4     border-right 4px solid #dae4e9;
      4     border-right 8px solid #dae4e9;
      4     border-top 1px solid #dae4e9;
      4     border-top 2px solid #dae4e9;
      4     border-top 4px solid #dae4e9;
      4     border-top 8px solid #dae4e9;
      1   border 1px solid #dae4e9;
      1   border 2px solid #dae4e9;
      1   border 4px solid #dae4e9;
      1   border 8px solid #dae4e9;
      1   border-bottom 1px solid #dae4e9;
      1   border-bottom 2px solid #dae4e9;
      1   border-bottom 4px solid #dae4e9;
      1   border-bottom 8px solid #dae4e9;
      1   border-left 1px solid #dae4e9;
      1   border-left 2px solid #dae4e9;
      1   border-left 4px solid #dae4e9;
      1   border-left 8px solid #dae4e9;
      1   border-right 1px solid #dae4e9;
      1   border-right 2px solid #dae4e9;
      1   border-right 4px solid #dae4e9;
      1   border-right 8px solid #dae4e9;
      1   border-top 1px solid #dae4e9;
      1   border-top 2px solid #dae4e9;
      1   border-top 4px solid #dae4e9;
      1   border-top 8px solid #dae4e9;
 * might still respond to pointer events.
 */

[tabindex="-1"]:focus {
  outline: none !important;
}

/**
 * Tailwind custom reset styles
 */

textarea {
  resize: vertical;
}

img {
  max-width: 100%;
}

svg {
  fill: currentColor;
}

~~~

**Assistant**

~~~
The nine failures are all for the issue's reason. Next come the source fix, the docs and the sanity fixture, which has the zero widths baked in.
~~~

#### 9. create

~~~
{
 "path": "src/generators/borderWidths.js",
 "content": "import _ from 'lodash'\nimport defineClasses from '../util/defineClasses'\n\nfunction defaultBorder(width) {\n  return defineClasses({\n    border: {\n      'border-width': `${width}`,\n    },\n    'border-t': {\n      'border-top-width': `${width}`,\n    },\n    'border-r': {\n      'border-right-width': `${width}`,\n    },\n    'border-b': {\n      'border-bottom-width': `${width}`,\n    },\n    'border-l': {\n      'border-left-width': `${width}`,\n    },\n  })\n}\n\nfunction sizedBorder(size, width) {\n  return defineClasses({\n    [`border-${size}`]: {\n      'border-width': `${width}`,\n    },\n    [`border-t-${size}`]: {\n      'border-top-width': `${width}`,\n    },\n    [`border-r-${size}`]: {\n      'border-right-width': `${width}`,\n    },\n    [`border-b-${size}`]: {\n      'border-bottom-width': `${width}`,\n    },\n    [`border-l-${size}`]: {\n      'border-left-width': `${width}`,\n    },\n  })\n}\n\nmodule.exports = function({ borderWidths }) {\n  return _.flatten([\n    defaultBorder(borderWidths.default),\n    ..._.map(_.omit(borderWidths, 'default'), (width, size) => sizedBorder(size, width)),\n  ])\n}\n"
}
~~~

**Result 9**

~~~
src/generators/borderWidths.js already exists. Use edit.
~~~

#### 10. edit

~~~
{
 "path": "src/generators/borderStyles.js",
 "old": "    'border-dashed': {",
 "new": "    'border-solid': {\n      'border-style': 'solid',\n    },\n    'border-dashed': {"
}
~~~

**Result 10**

~~~
Edited src/generators/borderStyles.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "src/lib/generateUtilities.js",
 "old": "import borderStylesReset from '../generators/borderStylesReset'\n",
 "new": ""
}
~~~

**Result 11**

~~~
Edited src/lib/generateUtilities.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "src/lib/generateUtilities.js",
 "old": "          borderStylesReset(options),\n",
 "new": ""
}
~~~

**Result 12**

~~~
Edited src/lib/generateUtilities.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "css/preflight.css",
 "old": " * Tailwind custom reset styles\n */\n\n",
 "new": " * Tailwind custom reset styles\n */\n\n/**\n * Give every element an invisible solid border in the default border color, so\n * the border width, style and color utilities can each set a single property.\n */\n\n*,\n*::before,\n*::after {\n  border-width: 0;\n  border-style: solid;\n  border-color: config('borderColors.default', currentColor);\n}\n\n"
}
~~~

**Result 13**

~~~
Edited css/preflight.css (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "docs/source/docs/border-style.blade.md",
 "old": "            <tr>\n                <td class=\"p-2 border-t border-smoke font-mono text-xs text-purple-dark\">.border-dashed</td>\n                <td class=\"p-2 border-t border-smoke font-mono text-xs text-blue-dark\">border-style: dashed;</td>\n                <td class=\"p-2 border-t border-smoke text-sm text-grey-darker\">Sets the border style on an element to dashed.</td>\n            </tr>",
 "new": "            <tr>\n                <td class=\"p-2 border-t border-smoke font-mono text-xs text-purple-dark\">.border-solid</td>\n                <td class=\"p-2 border-t border-smoke font-mono text-xs text-blue-dark\">border-style: solid;</td>\n                <td class=\"p-2 border-t border-smoke text-sm text-grey-darker\">Sets the border style on an element to solid.</td>\n            </tr>\n            <tr>\n                <td class=\"p-2 border-t border-smoke-light font-mono text-xs text-purple-dark\">.border-dashed</td>\n                <td class=\"p-2 border-t border-smoke-light font-mono text-xs text-blue-dark\">border-style: dashed;</td>\n                <td class=\"p-2 border-t border-smoke-light text-sm text-grey-darker\">Sets the border style on an element to dashed.</td>\n            </tr>"
}
~~~

**Result 14**

~~~
Edited docs/source/docs/border-style.blade.md (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "docs/source/docs/border-width.blade.md",
 "old": "to the bottom of the element.\n",
 "new": "to the bottom of the element.\n\nThese utilities only set the width of a border. The default border style and color come from Tailwind's `preflight` styles, so if you use the utilities without `preflight`, add this reset to your own CSS:\n\n```less\n*,\n*::before,\n*::after {\n  border-width: 0;\n  border-style: solid;\n  border-color: config('borderColors.default', currentColor);\n}\n```\n"
}
~~~

**Result 15**

~~~
Edited docs/source/docs/border-width.blade.md (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": " * Tailwind custom reset styles\n */\n\n",
 "new": " * Tailwind custom reset styles\n */\n\n/**\n * Give every element an invisible solid border in the default border color, so\n * the border width, style and color utilities can each set a single property.\n */\n\n*,\n*::before,\n*::after {\n  border-width: 0;\n  border-style: solid;\n  border-color: #dae4e9;\n}\n\n"
}
~~~

**Result 16**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": ".border-dashed {\n  border-width: 0;\n}\n\n.border-dotted {\n  border-width: 0;\n}\n\n",
 "new": ""
}
~~~

**Result 17**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .sm\\:border-dashed {\n    border-width: 0;\n  }\n\n  .sm\\:border-dotted {\n    border-width: 0;\n  }\n\n",
 "new": ""
}
~~~

**Result 18**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .md\\:border-dashed {\n    border-width: 0;\n  }\n\n  .md\\:border-dotted {\n    border-width: 0;\n  }\n\n",
 "new": ""
}
~~~

**Result 19**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .lg\\:border-dashed {\n    border-width: 0;\n  }\n\n  .lg\\:border-dotted {\n    border-width: 0;\n  }\n\n",
 "new": ""
}
~~~

**Result 20**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .xl\\:border-dashed {\n    border-width: 0;\n  }\n\n  .xl\\:border-dotted {\n    border-width: 0;\n  }\n\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": ".border-dashed {\n  border-style: dashed;",
 "new": ".border-solid {\n  border-style: solid;\n}\n\n.border-dashed {\n  border-style: dashed;"
}
~~~

**Result 22**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .sm\\:border-dashed {\n    border-style: dashed;",
 "new": "  .sm\\:border-solid {\n    border-style: solid;\n  }\n\n  .sm\\:border-dashed {\n    border-style: dashed;"
}
~~~

**Result 23**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .md\\:border-dashed {\n    border-style: dashed;",
 "new": "  .md\\:border-solid {\n    border-style: solid;\n  }\n\n  .md\\:border-dashed {\n    border-style: dashed;"
}
~~~

**Result 24**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .lg\\:border-dashed {\n    border-style: dashed;",
 "new": "  .lg\\:border-solid {\n    border-style: solid;\n  }\n\n  .lg\\:border-dashed {\n    border-style: dashed;"
}
~~~

**Result 25**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "  .xl\\:border-dashed {\n    border-style: dashed;",
 "new": "  .xl\\:border-solid {\n    border-style: solid;\n  }\n\n  .xl\\:border-dashed {\n    border-style: dashed;"
}
~~~

**Result 26**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-0 {\n  border: 0;",
 "new": "border-0 {\n  border-width: 0;"
}
~~~

**Result 27**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-0 {\n    border: 0;",
 "new": "border-0 {\n    border-width: 0;",
 "replace_all": true
}
~~~

**Result 28**

~~~
Edited __tests__/fixtures/tailwind-output.css (4 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": " solid #dae4e9;",
 "new": ";",
 "replace_all": true
}
~~~

**Result 29**

~~~
Edited __tests__/fixtures/tailwind-output.css (100 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border: 1px;",
 "new": "border-width: 1px;",
 "replace_all": true
}
~~~

**Result 30**

~~~
Edited __tests__/fixtures/tailwind-output.css (5 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border: 2px;",
 "new": "border-width: 2px;",
 "replace_all": true
}
~~~

**Result 31**

~~~
Edited __tests__/fixtures/tailwind-output.css (5 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border: 4px;",
 "new": "border-width: 4px;",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited __tests__/fixtures/tailwind-output.css (5 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border: 8px;",
 "new": "border-width: 8px;",
 "replace_all": true
}
~~~

**Result 33**

~~~
Edited __tests__/fixtures/tailwind-output.css (5 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-top: ",
 "new": "border-top-width: ",
 "replace_all": true
}
~~~

**Result 34**

~~~
Edited __tests__/fixtures/tailwind-output.css (25 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-right: ",
 "new": "border-right-width: ",
 "replace_all": true
}
~~~

**Result 35**

~~~
Edited __tests__/fixtures/tailwind-output.css (25 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-left: ",
 "new": "border-left-width: ",
 "replace_all": true
}
~~~

**Result 36**

~~~
Edited __tests__/fixtures/tailwind-output.css (25 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-bottom: ",
 "new": "border-bottom-width: ",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited __tests__/fixtures/tailwind-output.css (26 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 38. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "border-bottom-width: none; /* 1 */",
 "new": "border-bottom: none; /* 1 */"
}
~~~

**Result 38**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
`create` refuses to overwrite, so `borderWidths.js` goes through `edit`. I'm also dropping my extra comment from preflight: the neighbouring rules have none, and it would ship in everyone's CSS.
~~~

#### 39. edit

~~~
{
 "path": "src/generators/borderWidths.js",
 "old": "function defaultBorder(width, color) {\n  return defineClasses({\n    border: {\n      border: `${width} solid ${color}`,\n    },\n    'border-t': {\n      'border-top': `${width} solid ${color}`,\n    },\n    'border-r': {\n      'border-right': `${width} solid ${color}`,\n    },\n    'border-b': {\n      'border-bottom': `${width} solid ${color}`,\n    },\n    'border-l': {\n      'border-left': `${width} solid ${color}`,\n    },\n  })\n}\n\nfunction sizedBorder(size, width, color) {\n  const style = width == 0 ? '0' : `${width} solid ${color}` // eslint-disable-line eqeqeq\n\n  return defineClasses({\n    [`border-${size}`]: {\n      border: `${style}`,\n    },\n    [`border-t-${size}`]: {\n      'border-top': `${style}`,\n    },\n    [`border-r-${size}`]: {\n      'border-right': `${style}`,\n    },\n    [`border-b-${size}`]: {\n      'border-bottom': `${style}`,\n    },\n    [`border-l-${size}`]: {\n      'border-left': `${style}`,\n    },\n  })\n}\n\nmodule.exports = function({ borderWidths, borderColors }) {\n  const color = borderColors.default\n\n  return _.flatten([\n    defaultBorder(borderWidths.default, color),\n    ..._.map(_.omit(borderWidths, 'default'), (width, size) => sizedBorder(size, width, color)),\n  ])\n}",
 "new": "function defaultBorder(width) {\n  return defineClasses({\n    border: {\n      'border-width': `${width}`,\n    },\n    'border-t': {\n      'border-top-width': `${width}`,\n    },\n    'border-r': {\n      'border-right-width': `${width}`,\n    },\n    'border-b': {\n      'border-bottom-width': `${width}`,\n    },\n    'border-l': {\n      'border-left-width': `${width}`,\n    },\n  })\n}\n\nfunction sizedBorder(size, width) {\n  return defineClasses({\n    [`border-${size}`]: {\n      'border-width': `${width}`,\n    },\n    [`border-t-${size}`]: {\n      'border-top-width': `${width}`,\n    },\n    [`border-r-${size}`]: {\n      'border-right-width': `${width}`,\n    },\n    [`border-b-${size}`]: {\n      'border-bottom-width': `${width}`,\n    },\n    [`border-l-${size}`]: {\n      'border-left-width': `${width}`,\n    },\n  })\n}\n\nmodule.exports = function({ borderWidths }) {\n  return _.flatten([\n    defaultBorder(borderWidths.default),\n    ..._.map(_.omit(borderWidths, 'default'), (width, size) => sizedBorder(size, width)),\n  ])\n}"
}
~~~

**Result 39**

~~~
Edited src/generators/borderWidths.js (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "css/preflight.css",
 "old": "/**\n * Give every element an invisible solid border in the default border color, so\n * the border width, style and color utilities can each set a single property.\n */\n\n",
 "new": ""
}
~~~

**Result 40**

~~~
Edited css/preflight.css (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "__tests__/fixtures/tailwind-output.css",
 "old": "/**\n * Give every element an invisible solid border in the default border color, so\n * the border width, style and color utilities can each set a single property.\n */\n\n",
 "new": ""
}
~~~

**Result 41**

~~~
Edited __tests__/fixtures/tailwind-output.css (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 42. bash

~~~
cd /testbed; npx jest 2>&1 | grep "✓\|✕\|Tests:\|●\|PASS\|FAIL\|^ *[-+]" | grep -v Console | head -60; npx eslint src __tests__ && echo lint ok; git status --short; git diff --stat; grep -rn borderStylesReset src
~~~

**Result 42**

~~~
exit code 1, 18.1s
 PASS  __tests__/defineClass.test.js
 PASS  __tests__/applyAtRule.test.js
 PASS  __tests__/hoverableAtRule.test.js
 PASS  __tests__/configFunction.test.js
 PASS  __tests__/focusableAtRule.test.js
 PASS  __tests__/defineClasses.test.js
 PASS  __tests__/importsConfig.test.js
 PASS  __tests__/sanity.test.js (5.395s)
 PASS  __tests__/borderUtilities.test.js (7.029s)
Tests:       27 passed, 27 total
lint ok
 M __tests__/fixtures/tailwind-output.css
 M css/preflight.css
 M docs/source/docs/border-style.blade.md
 M docs/source/docs/border-width.blade.md
 M package.json
 M src/generators/borderStyles.js
 M src/generators/borderWidths.js
 M src/lib/generateUtilities.js
?? __tests__/borderUtilities.test.js
?? package-lock.json
 __tests__/fixtures/tailwind-output.css | 318 ++++++++++++++++-----------------
 css/preflight.css                      |   8 +
 docs/source/docs/border-style.blade.md |  11 +-
 docs/source/docs/border-width.blade.md |  12 ++
 package.json                           |   4 +-
 src/generators/borderStyles.js         |   3 +
 src/generators/borderWidths.js         |  34 ++--
 src/lib/generateUtilities.js           |   2 -
 8 files changed, 202 insertions(+), 190 deletions(-)

~~~

**Assistant**

~~~
`@apply border-dotted` and `@apply border-dashed` now output only `border-style`, so they no longer remove the border. All 27 tests and the lint check pass, but only after I updated the expected CSS in `__tests__/fixtures/tailwind-output.css`. The old file had the buggy `border-width: 0` in it, so the original `sanity.test.js` fixture will fail against this patch.

**Cause:** `.border-dashed` and `.border-dotted` were each defined twice: once with `border-width: 0`, then again with the style. With `class="..."`, `.border` came in between and restored the width. `@apply` copies both definitions together, so the zero width won.

**Fix**
- **Zero width moved to preflight:** the base styles now give every element `border-width: 0`, `border-style: solid` and the default border colour. If no default colour is configured, it uses `currentColor`.
- **Width utilities set only widths:** for example, `.border-t-2` is now `border-top-width: 2px`. Width, style and colour can be applied together in any order.
- **New `.border-solid`:** `.border` no longer resets the style to solid, so you need this to undo a dashed or dotted border, for example at a breakpoint.
- **Docs:** I updated the border style and border width pages.

I also added `__tests__/borderUtilities.test.js`, which covers each style, the order of `@apply`, single sides and the preflight defaults.

**Before you release**
- **Without preflight, borders disappear:** `.border` alone no longer sets a style, so projects using only the utilities need to add the short reset now shown in the border width docs.
- **Browser default borders are gone:** with preflight, inputs, selects, textareas and `<hr>` have no border until you add a border utility.
- **Unused file to delete:** nothing uses `src/generators/borderStylesReset.js` any more. I could only edit and create files, so it's still there.
~~~

Session completed.
