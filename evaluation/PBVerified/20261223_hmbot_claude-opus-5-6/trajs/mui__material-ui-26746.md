# mui__material-ui-26746

Local evaluation result: resolved.

Submitted patch SHA-256: `07105623f5f62be1cc5124dd7175aa2d9afe21b6d39cbe7b77d251bd4bf692dd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; grep -n '"test\|"typescript\|"version' package.json; cat packages/material-ui/src/styles/createBreakpoints.js packages/material-ui/src/styles/createBreakpoints.test.js; ls packages; grep -rnE '\b(960|1280|959(\.95)?|1279(\.95)?)\b' packages docs/src docs/pages test examples --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.json --exclude-dir=node_modules --exclude-dir=build -l | head -100
~~~

#### 2. bash

~~~
cd /testbed; grep -n -i -A25 'breakpoint' docs/src/pages/guides/migration-v4/migration-v4.md | head -150; git log --oneline -8 -- packages/material-ui/src/styles/createBreakpoints.js; ls packages/material-ui-codemod/src packages/material-ui-codemod/src/*
~~~

**Result 1**

~~~
exit code 0, 1.1s
9acf8be6d2 Bump flexsearch from 0.6.32 to 0.7.0 (#26731)
5e8109baef Bump @octokit/rest from 18.5.6 to 18.6.0 (#26717)
dd1ab766a1 Bump playwright from 1.10.0 to 1.12.2 (#26728)
7aceb02a1d Bump @material-ui/data-grid from 4.0.0-alpha.29 to 4.0.0-alpha.31 (#26718)
576ac63294 Bump rollup from 2.50.6 to 2.51.2 (#26734)
 M package.json
 M yarn.lock
?? custom-reporter.js
2:  "version": "5.0.0-alpha.36",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
52:    "test:e2e:server": "serve test/e2e",
53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
59:    "test:regressions:server": "serve test/regressions",
60:    "test:umd": "node packages/material-ui/test/umd/run.js",
61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
62:    "test:watch": "yarn test:unit --watch",
63:    "test:argos": "node ./scripts/pushArgos.js",
64:    "typescript": "lerna run --no-bail --parallel typescript",
65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
177:    "typescript": "^4.1.2",
225:    "test"
/usr/bin/cat: packages/material-ui/src/styles/createBreakpoints.js: No such file or directory
/usr/bin/cat: packages/material-ui/src/styles/createBreakpoints.test.js: No such file or directory
eslint-plugin-material-ui
material-ui
material-ui-codemod
material-ui-docs
material-ui-envinfo
material-ui-icons
material-ui-lab
material-ui-private-theming
material-ui-styled-engine
material-ui-styled-engine-sc
material-ui-styles
material-ui-system
material-ui-types
material-ui-unstyled
material-ui-utils
netlify-plugin-cache-docs
typescript-to-proptypes
packages/material-ui-system/src/breakpoints.js
packages/material-ui-system/src/createTheme/createBreakpoints.test.js
packages/material-ui-system/src/createTheme/createBreakpoints.js
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js
packages/material-ui/src/styles/cssUtils.js
packages/material-ui/test/typescript/moduleAugmentation/breakpointsOverrides.spec.tsx
docs/src/pages/guides/migration-v4/migration-v4.md
docs/src/pages/guides/migration-v4/migration-v4-fr.md
docs/src/pages/guides/migration-v4/migration-v4-ru.md
docs/src/pages/guides/migration-v4/migration-v4-es.md
docs/src/pages/guides/migration-v4/migration-v4-pt.md
docs/src/pages/guides/migration-v4/migration-v4-de.md
docs/src/pages/guides/migration-v4/migration-v4-ja.md
docs/src/pages/guides/migration-v4/migration-v4-zh.md
docs/src/pages/components/autocomplete/CountrySelect.js
docs/src/pages/components/autocomplete/CountrySelect.tsx
docs/src/pages/customization/breakpoints/breakpoints-ru.md
docs/src/pages/customization/breakpoints/breakpoints-de.md
docs/src/pages/customization/breakpoints/breakpoints.md
docs/src/pages/customization/breakpoints/breakpoints-fr.md
docs/src/pages/customization/breakpoints/breakpoints-es.md
docs/src/pages/customization/breakpoints/breakpoints-ja.md
docs/src/pages/customization/breakpoints/breakpoints-zh.md
docs/src/pages/customization/breakpoints/breakpoints-pt.md
docs/src/pages/landing/Themes.js
docs/src/pages/system/basics/basics-ru.md
docs/src/pages/system/basics/basics-de.md
docs/src/pages/system/basics/basics-fr.md
docs/src/pages/system/basics/basics.md
docs/src/pages/system/basics/basics-zh.md
docs/src/pages/system/basics/basics-ja.md
docs/src/pages/system/basics/basics-es.md
docs/src/pages/system/basics/basics-pt.md

~~~

**Result 2**

~~~
exit code 0, 0.2s
140:- Breakpoints are now treated as values instead of [ranges](https://v4.material-ui.com/customization/breakpoints/#default-breakpoints). The behavior of `down(key)` was changed to define a media query below the value defined by the corresponding breakpoint (exclusive), rather than the breakpoint above.
141-  `between(start, end)` was also updated to define a media query for the values between the actual values of start (inclusive) and end (exclusive).
142:  When using the `down()` breakpoints utility you need to update the breakpoint key by one step up. When using the `between(start, end)` the end breakpoint should also be updated by one step up.
143-
144-  Here are some examples of the changes required:
145-
146-  ```diff
147:  -theme.breakpoints.down('sm') // '@media (max-width:959.95px)' - [0, sm + 1) => [0, md)
148:  +theme.breakpoints.down('md') // '@media (max-width:959.95px)' - [0, md)
149-  ```
150-
151-  ```diff
152:  -theme.breakpoints.between('sm', 'md') // '@media (min-width:600px) and (max-width:1279.95px)' - [sm, md + 1) => [0, lg)
153:  +theme.breakpoints.between('sm', 'lg') // '@media (min-width:600px) and (max-width:1279.95px)' - [0, lg)
154-  ```
155-
156-  ```diff
157:  -theme.breakpoints.between('sm', 'xl') // '@media (min-width:600px)'
158:  +theme.breakpoints.up('sm') // '@media (min-width:600px)'
159-  ```
160-
161:  You can use the [`theme-breakpoints` codemod](https://github.com/mui-org/material-ui/tree/HEAD/packages/material-ui-codemod#theme-breakpoints) for automatic migration of `theme.breakpoints`.
162-
163-  The same should be done when using the `Hidden` component:
164-
165-  ```diff
166-  -<Hidden smDown>{...}</Hidden> // '@media (min-width:600px)'
167-  +<Hidden mdDown>{...}</Hidden> // '@media (min-width:600px)'
168-  ```
169-
170:- The `theme.breakpoints.width` utility was removed because it's redundant. Use `theme.breakpoints.values` to get the same values.
171-
172-  ```diff
173:  -theme.breakpoints.width('md')
174:  +theme.breakpoints.values.md
175-  ```
176-
177-- The signature of `theme.palette.augmentColor` helper has changed:
178-
179-  ```diff
180-  -theme.palette.augmentColor(red);
181-  +theme.palette.augmentColor({ color: red, name: 'brand' });
182-  ```
183-
184-- The `theme.typography.round` helper was removed because it was no longer used. If you need it, use the function below:
185-
186-  ```js
187-  function round(value) {
188-    return Math.round(value * 1e5) / 1e5;
189-  }
190-  ```
191-
192-#### Upgrade helper
193-
194-For a smoother transition, the `adaptV4Theme` helper allows you to iteratively upgrade some of the theme changes to the new theme structure.
195-
196-```diff
197--import { createMuiTheme } from '@material-ui/core/styles';
198-+import { createTheme, adaptV4Theme } from '@material-ui/core/styles';
199-
--
217:  +[theme.breakpoints.up('sm')]: {
218-  +  paddingLeft: theme.spacing(3),
219-  +  paddingRight: theme.spacing(3),
220-  +},
221-  ```
222-
223-- `theme.spacing` now returns single values with px units by default.
224-  This change improves the integration with styled-components & emotion.
225-
226-  Before:
227-
228-  ```js
229-  theme.spacing(2) => 16
230-  ```
231-
232-  After:
233-
234-  ```js
235-  theme.spacing(2) => '16px'
236-  ```
237-
238-  You can use the [`theme-spacing` codemod](https://github.com/mui-org/material-ui/tree/HEAD/packages/material-ui-codemod#theme-spacing) to remove any 'px' suffix from `theme.spacing` calls in a template string.
239-
240-- The `theme.palette.type` key was renamed to `theme.palette.mode`, to better follow the "dark mode" term that is usually used for describing this feature.
241-
242-  ```diff
--
756:  + const fullScreen = useMediaQuery(theme.breakpoints.down('sm'));
757-    const [open, setOpen] = React.useState(false);
758-
759-  // ...
760-
761-  -export default withMobileDialog()(ResponsiveDialog);
762-  +export default ResponsiveDialog;
763-  ```
764-
765-- Flatten DialogTitle DOM structure, remove `disableTypography` prop
766-
767-  ```diff
768-  -<DialogTitle disableTypography>
769-  -  <Typography variant="h4" component="h2">
770-  +<DialogTitle>
771-  +  <Typography variant="h4" component="span">
772-       My header
773-     </Typography>
774-  ```
775-
776-### Divider
777-
778-- Use border instead of background color. It prevents inconsistent height on scaled screens.
779-  If you have customized the color of the border, you will need to update the CSS property override:
780-
781-  ```diff
--
966:  +const hidden = useMediaQuery(theme => theme.breakpoints.up('xl'));
967-  +return hidden ? null : <Paper />;
968-  ```
969-
970-### Icon
971-
972-- The default value of `fontSize` was changed from `default` to `medium` for consistency.
973-  In the unlikey event that you were using the value `default`, the prop can be removed:
974-
975-  ```diff
976-  -<Icon fontSize="default">icon-name</Icon>
977-  +<Icon>icon-name</Icon>
978-  ```
979-
980-### Menu
981-
982-- The onE\* transition props were removed. Use TransitionProps instead.
983-
984-  ```diff
985-  <Menu
986-  -  onEnter={onEnter}
987-  -  onEntered={onEntered}
988-  -  onEntering={onEntering}
989-  -  onExit={onExit}
990-  -  onExited={onExited}
991-  -  onExiting={onExiting}
8a71384cab [system] Add createTheme util (#26490)
a7e98e36d4 [theme] Remove theme.breakpoints.width helper (#25918)
c60fbba583 [Container] Fix support of custom breakpoint units (#23191)
5d57f38869 [core] Batch small changes (#22746)
6e64561a8e [theme] Improve breakpoints definitions (#22695)
d38f7e8e55 [theme] Fix custom breakpoint in CSS Media Queries (#21759)
27471b4564 Bump prettier to 2.0.0 (#20211)
d3323396f8 [theme] Support breakpoints.between(a, b) with number (#19003)
packages/material-ui-codemod/src:
util
v0.15.0
v1.0.0
v4.0.0
v5.0.0

packages/material-ui-codemod/src/util:
getJSExports.js
memoize.js
propsToObject.js
renameClassKey.js
renameProps.js

packages/material-ui-codemod/src/v0.15.0:
import-path.js
import-path.test
import-path.test.js

packages/material-ui-codemod/src/v1.0.0:
color-imports.js
color-imports.test
color-imports.test.js
import-path.js
import-path.test
import-path.test.js
svg-icon-imports.js
svg-icon-imports.test
svg-icon-imports.test.js

packages/material-ui-codemod/src/v4.0.0:
optimal-imports.js
optimal-imports.test
optimal-imports.test.js
theme-spacing-api.js
theme-spacing-api.test
theme-spacing-api.test.js
top-level-imports.js
top-level-imports.test
top-level-imports.test.js

packages/material-ui-codemod/src/v5.0.0:
autocomplete-rename-closeicon.js
autocomplete-rename-closeicon.test
autocomplete-rename-closeicon.test.js
avatar-circle-circular.js
avatar-circle-circular.test
avatar-circle-circular.test.js
badge-overlap-value.js
badge-overlap-value.test
badge-overlap-value.test.js
box-borderradius-values.js
box-borderradius-values.test
box-borderradius-values.test.js
box-rename-gap.js
box-rename-gap.test
box-rename-gap.test.js
box-sx-prop.js
box-sx-prop.test
box-sx-prop.test.js
button-color-prop.js
button-color-prop.test
button-color-prop.test.js
chip-variant-prop.js
chip-variant-prop.test
chip-variant-prop.test.js
circularprogress-variant.js
circularprogress-variant.test
circularprogress-variant.test.js
collapse-rename-collapsedheight.js
collapse-rename-collapsedheight.test
collapse-rename-collapsedheight.test.js
component-rename-prop.js
component-rename-prop.test
component-rename-prop.test.js
fade-rename-alpha.js
fade-rename-alpha.test
fade-rename-alpha.test.js
grid-justify-justifycontent.js
grid-justify-justifycontent.test
grid-justify-justifycontent.test.js
hidden-down-props.js
moved-lab-modules.js
moved-lab-modules.test
moved-lab-modules.test.js
textfield-variant-prop.js
theme-breakpoints.js
theme-breakpoints.test
theme-breakpoints.test.js
theme-spacing.js
theme-spacing.test
theme-spacing.test.js
use-transitionprops.js
use-transitionprops.test
use-transitionprops.test.js
variant-prop.js
variant-prop.test
variant-prop.test.js

~~~

**Assistant**

~~~
The defaults live in `material-ui-system`. Next I'll check every place that uses these values, plus any hints in the repo about which targets to use.
~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui-system/src/createTheme/createBreakpoints.js packages/material-ui-system/src/createTheme/createBreakpoints.test.js; sed -n 1,30p packages/material-ui-system/src/breakpoints.js; cat packages/material-ui/src/styles/cssUtils.js; cat packages/material-ui/test/typescript/moduleAugmentation/breakpointsOverrides.spec.tsx; ls packages/material-ui-system/src/createTheme packages/material-ui-system/src/*reakpoint*
~~~

**Result 3**

~~~
exit code 0, 0.2s
// Sorted ASC by size. That's important.
// It can't be configured as it's used statically for propTypes.
export const breakpointKeys = ['xs', 'sm', 'md', 'lg', 'xl'];

// Keep in mind that @media is inclusive by the CSS specification.
export default function createBreakpoints(breakpoints) {
  const {
    // The breakpoint **start** at this value.
    // For instance with the first breakpoint xs: [xs, sm).
    values = {
      xs: 0,
      sm: 600,
      md: 960,
      lg: 1280,
      xl: 1920,
    },
    unit = 'px',
    step = 5,
    ...other
  } = breakpoints;

  const keys = Object.keys(values);

  function up(key) {
    const value = typeof values[key] === 'number' ? values[key] : key;
    return `@media (min-width:${value}${unit})`;
  }

  function down(key) {
    const value = typeof values[key] === 'number' ? values[key] : key;
    return `@media (max-width:${value - step / 100}${unit})`;
  }

  function between(start, end) {
    const endIndex = keys.indexOf(end);

    return (
      `@media (min-width:${
        typeof values[start] === 'number' ? values[start] : start
      }${unit}) and ` +
      `(max-width:${
        (endIndex !== -1 && typeof values[keys[endIndex]] === 'number'
          ? values[keys[endIndex]]
          : end) -
        step / 100
      }${unit})`
    );
  }

  function only(key) {
    if (keys.indexOf(key) + 1 < keys.length) {
      return between(key, keys[keys.indexOf(key) + 1]);
    }

    return up(key);
  }

  return {
    keys,
    values,
    up,
    down,
    between,
    only,
    unit,
    ...other,
  };
}
import { expect } from 'chai';
import createBreakpoints from './createBreakpoints';

describe('createBreakpoints', () => {
  const breakpoints = createBreakpoints({});
  const customBreakpoints = createBreakpoints({
    values: {
      mobile: 0,
      tablet: 640,
      laptop: 1024,
      desktop: 1280,
    },
  });

  describe('up', () => {
    it('should work for xs', () => {
      expect(breakpoints.up('xs')).to.equal('@media (min-width:0px)');
    });

    it('should work for md', () => {
      expect(breakpoints.up('md')).to.equal('@media (min-width:960px)');
    });

    it('should work for custom breakpoints', () => {
      expect(customBreakpoints.up('laptop')).to.equal('@media (min-width:1024px)');
    });
  });

  describe('down', () => {
    it('should work', () => {
      expect(breakpoints.down('sm')).to.equal('@media (max-width:599.95px)');
    });

    it('should work for md', () => {
      expect(breakpoints.down('md')).to.equal('@media (max-width:959.95px)');
    });

    it('should work for xs', () => {
      expect(breakpoints.down('xs')).to.equal('@media (max-width:-0.05px)');
    });

    it('should accept a number', () => {
      expect(breakpoints.down(600)).to.equal('@media (max-width:599.95px)');
    });

    it('should work for xl', () => {
      expect(breakpoints.down('xl')).to.equal('@media (max-width:1919.95px)');
    });

    it('should work for custom breakpoints', () => {
      expect(customBreakpoints.down('laptop')).to.equal('@media (max-width:1023.95px)');
    });

    it('should work for the largest of custom breakpoints', () => {
      expect(customBreakpoints.down('desktop')).to.equal('@media (max-width:1279.95px)');
    });
  });

  describe('between', () => {
    it('should work', () => {
      expect(breakpoints.between('sm', 'md')).to.equal(
        '@media (min-width:600px) and (max-width:959.95px)',
      );
    });

    it('should accept numbers', () => {
      expect(breakpoints.between(600, 800)).to.equal(
        '@media (min-width:600px) and (max-width:799.95px)',
      );
    });

    it('should work on largest breakpoints', () => {
      expect(breakpoints.between('lg', 'xl')).to.equal(
        '@media (min-width:1280px) and (max-width:1919.95px)',
      );
    });

    it('should work for custom breakpoints', () => {
      expect(customBreakpoints.between('tablet', 'laptop')).to.equal(
        '@media (min-width:640px) and (max-width:1023.95px)',
      );
    });
  });

  describe('only', () => {
    it('should work', () => {
      expect(breakpoints.only('md')).to.equal('@media (min-width:960px) and (max-width:1279.95px)');
    });

    it('on xl should call up', () => {
      expect(breakpoints.only('xl')).to.equal('@media (min-width:1920px)');
    });

    it('should work for custom breakpoints', () => {
      expect(customBreakpoints.only('tablet')).to.equal(
        '@media (min-width:640px) and (max-width:1023.95px)',
      );
    });
  });
});
import PropTypes from 'prop-types';
import { deepmerge } from '@material-ui/utils';
import merge from './merge';

// The breakpoint **start** at this value.
// For instance with the first breakpoint xs: [xs, sm[.
const values = {
  xs: 0,
  sm: 600,
  md: 960,
  lg: 1280,
  xl: 1920,
};

const defaultBreakpoints = {
  // Sorted ASC by size. That's important.
  // It can't be configured as it's used statically for propTypes.
  keys: ['xs', 'sm', 'md', 'lg', 'xl'],
  up: (key) => `@media (min-width:${values[key]}px)`,
};

export function handleBreakpoints(props, propValue, styleFromPropValue) {
  const theme = props.theme || {};

  if (Array.isArray(propValue)) {
    const themeBreakpoints = theme.breakpoints || defaultBreakpoints;
    return propValue.reduce((acc, item, index) => {
      acc[themeBreakpoints.up(themeBreakpoints.keys[index])] = styleFromPropValue(propValue[index]);
      return acc;
    }, {});
export function isUnitless(value) {
  return String(parseFloat(value)).length === String(value).length;
}

// Ported from Compass
// https://github.com/Compass/compass/blob/master/core/stylesheets/compass/typography/_units.scss
// Emulate the sass function "unit"
export function getUnit(input) {
  return String(input).match(/[\d.\-+]*\s*(.*)/)[1] || '';
}

// Emulate the sass function "unitless"
export function toUnitless(length) {
  return parseFloat(length);
}

// Convert any CSS <length> or <percentage> value to any another.
// From https://github.com/KyleAMathews/convert-css-length
export function convertLength(baseFontSize) {
  return (length, toUnit) => {
    const fromUnit = getUnit(length);

    // Optimize for cases where `from` and `to` units are accidentally the same.
    if (fromUnit === toUnit) {
      return length;
    }

    // Convert input length to pixels.
    let pxLength = toUnitless(length);

    if (fromUnit !== 'px') {
      if (fromUnit === 'em') {
        pxLength = toUnitless(length) * toUnitless(baseFontSize);
      } else if (fromUnit === 'rem') {
        pxLength = toUnitless(length) * toUnitless(baseFontSize);
      }
    }

    // Convert length in pixels to the output unit
    let outputLength = pxLength;
    if (toUnit !== 'px') {
      if (toUnit === 'em') {
        outputLength = pxLength / toUnitless(baseFontSize);
      } else if (toUnit === 'rem') {
        outputLength = pxLength / toUnitless(baseFontSize);
      } else {
        return length;
      }
    }

    return parseFloat(outputLength.toFixed(5)) + toUnit;
  };
}

export function alignProperty({ size, grid }) {
  const sizeBelow = size - (size % grid);
  const sizeAbove = sizeBelow + grid;

  return size - sizeBelow < sizeAbove - size ? sizeBelow : sizeAbove;
}

// fontGrid finds a minimal grid (in rem) for the fontSize values so that the
// lineHeight falls under a x pixels grid, 4px in the case of Material Design,
// without changing the relative line height
export function fontGrid({ lineHeight, pixels, htmlFontSize }) {
  return pixels / (lineHeight * htmlFontSize);
}

/**
 * generate a responsive version of a given CSS property
 * @example
 * responsiveProperty({
 *   cssProperty: 'fontSize',
 *   min: 15,
 *   max: 20,
 *   unit: 'px',
 *   breakpoints: [300, 600],
 * })
 *
 * // this returns
 *
 * {
 *   fontSize: '15px',
 *   '@media (min-width:300px)': {
 *     fontSize: '17.5px',
 *   },
 *   '@media (min-width:600px)': {
 *     fontSize: '20px',
 *   },
 * }
 * @param {Object} params
 * @param {string} params.cssProperty - The CSS property to be made responsive
 * @param {number} params.min - The smallest value of the CSS property
 * @param {number} params.max - The largest value of the CSS property
 * @param {string} [params.unit] - The unit to be used for the CSS property
 * @param {Array.number} [params.breakpoints]  - An array of breakpoints
 * @param {number} [params.alignStep] - Round scaled value to fall under this grid
 * @returns {Object} responsive styles for {params.cssProperty}
 */
export function responsiveProperty({
  cssProperty,
  min,
  max,
  unit = 'rem',
  breakpoints = [600, 960, 1280],
  transform = null,
}) {
  const output = {
    [cssProperty]: `${min}${unit}`,
  };

  const factor = (max - min) / breakpoints[breakpoints.length - 1];
  breakpoints.forEach((breakpoint) => {
    let value = min + factor * breakpoint;

    if (transform !== null) {
      value = transform(value);
    }

    output[`@media (min-width:${breakpoint}px)`] = {
      [cssProperty]: `${Math.round(value * 10000) / 10000}${unit}`,
    };
  });

  return output;
}
import * as React from 'react';
import Container from '@material-ui/core/Container';
import Dialog from '@material-ui/core/Dialog';
import { createTheme, ThemeProvider } from '@material-ui/core/styles';

// testing docs/src/pages/customization/breakpoints/breakpoints.md

declare module '@material-ui/core/styles' {
  interface BreakpointOverrides {
    xs: false; // removes the `xs` breakpoint
    sm: false;
    md: false;
    lg: false;
    xl: false;
    mobile: true; // adds the `mobile` breakpoint
    tablet: true;
    laptop: true;
    desktop: true;
  }
}

const theme = createTheme({
  breakpoints: {
    values: {
      mobile: 0,
      tablet: 640,
      laptop: 1024,
      desktop: 1280,
    },
  },
  components: {
    MuiContainer: {
      defaultProps: {
        maxWidth: 'laptop',
      },
    },
  },
});

function MyContainer() {
  return (
    <ThemeProvider theme={theme}>
      hello
      <Container maxWidth="tablet">yooo</Container>
      <Dialog open maxWidth="tablet">
        <div />
      </Dialog>
    </ThemeProvider>
  );
}
packages/material-ui-system/src/breakpoints.js
packages/material-ui-system/src/breakpoints.test.js

packages/material-ui-system/src/createTheme:
createBreakpoints.d.ts
createBreakpoints.js
createBreakpoints.test.js
createSpacing.test.ts
createSpacing.ts
createTheme.d.ts
createTheme.js
index.d.ts
index.js
shape.d.ts
shape.js

~~~

#### 4. bash

~~~
cd /testbed; G="--exclude-dir=node_modules --exclude-dir=build --exclude-dir=.next"; echo ==VALUES; grep -rnE '\b(960|1280|1920|959(\.95)?|1279(\.95)?|1919(\.95)?)(px)?\b' packages docs test examples scripts $G --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.html | grep -vE 'material-ui-icons|-(fr|de|es|ru|ja|zh|pt)\.md' | cut -c1-230 | head -120; echo ==NEW; grep -rnE '\b(905|1240|1440|900|1200|1536)(px)?\b' packages docs/src docs/pages ROADMAP.md CHANGELOG.md $G --include=*.js --include=*.ts --include=*.tsx --include=*.md | grep -vE 'material-ui-icons|#[0-9]*(900|1200)' | cut -c1-180| head -40; echo ==ISSUE; grep -rn "21902" $G --include=*.md --include=*.js --include=*.ts* . | cut -c1-200|head
~~~

**Result 4**

~~~
exit code 0, 0.7s
==VALUES
packages/material-ui-system/src/breakpoints.js:10:  md: 960,
packages/material-ui-system/src/breakpoints.js:11:  lg: 1280,
packages/material-ui-system/src/breakpoints.js:12:  xl: 1920,
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:11:      desktop: 1280,
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:21:      expect(breakpoints.up('md')).to.equal('@media (min-width:960px)');
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:35:      expect(breakpoints.down('md')).to.equal('@media (max-width:959.95px)');
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:47:      expect(breakpoints.down('xl')).to.equal('@media (max-width:1919.95px)');
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:55:      expect(customBreakpoints.down('desktop')).to.equal('@media (max-width:1279.95px)');
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:62:        '@media (min-width:600px) and (max-width:959.95px)',
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:74:        '@media (min-width:1280px) and (max-width:1919.95px)',
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:87:      expect(breakpoints.only('md')).to.equal('@media (min-width:960px) and (max-width:1279.95px)');
packages/material-ui-system/src/createTheme/createBreakpoints.test.js:91:      expect(breakpoints.only('xl')).to.equal('@media (min-width:1920px)');
packages/material-ui-system/src/createTheme/createBreakpoints.js:13:      md: 960,
packages/material-ui-system/src/createTheme/createBreakpoints.js:14:      lg: 1280,
packages/material-ui-system/src/createTheme/createBreakpoints.js:15:      xl: 1920,
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:8:    md: 960,
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:9:    lg: 1280,
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:10:    xl: 1920,
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:84:        '@media (min-width:960px)': { border: '3px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:85:        '@media (min-width:1280px)': { border: '4px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:86:        '@media (min-width:1920px)': { border: '5px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:152:        '@media (min-width:960px)': { opacity: 0.3, border: '3px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:153:        '@media (min-width:1280px)': { opacity: 0.4 },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:154:        '@media (min-width:1920px)': { opacity: 0.5 },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:163:      '@media (min-width:960px)': { border: '3px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:164:      '@media (min-width:1280px)': { border: '4px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:165:      '@media (min-width:1920px)': { border: '5px solid' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:203:        '@media (min-width:960px)': { padding: '70px', margin: '30px' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:217:        '@media (min-width:960px)',
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:218:        '@media (min-width:1280px)',
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:224:        '@media (min-width:960px)': { padding: '20px', margin: '10px' },
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:225:        '@media (min-width:1280px)': { margin: '20px' },
packages/material-ui-styles/test/styles.spec.tsx:170:    '@media (min-width: 960px)': {
packages/material-ui-styles/test/styles.spec.tsx:182:    '@media (min-width: 960px)': {
packages/material-ui/src/styles/cssUtils.js:105:  breakpoints = [600, 960, 1280],
packages/material-ui/src/styles/responsiveFontSizes.test.js:25:      '@media (min-width:960px)': { fontSize: '5.5rem' },
packages/material-ui/src/styles/responsiveFontSizes.test.js:26:      '@media (min-width:1280px)': { fontSize: defaultVariant.fontSize },
packages/material-ui/src/styles/responsiveFontSizes.test.js:52:      '@media (min-width:960px)': { fontSize: '5.375rem' },
packages/material-ui/src/styles/responsiveFontSizes.test.js:53:      '@media (min-width:1280px)': { fontSize: defaultVariant.fontSize },
packages/material-ui/src/Stack/Stack.test.js:47:      '@media (min-width:960px)': {
packages/material-ui/src/Stack/Stack.test.js:74:      '@media (min-width:960px)': {
packages/material-ui/src/Stack/Stack.test.js:101:      '@media (min-width:960px)': {
packages/material-ui/src/Stack/Stack.test.js:128:      '@media (min-width:960px)': {
packages/material-ui/src/Stack/Stack.test.js:134:      '@media (min-width:1280px)': {
packages/material-ui/src/Stack/Stack.test.js:181:      '@media (min-width:1280px)': {
packages/material-ui/test/typescript/moduleAugmentation/breakpointsOverrides.spec.tsx:28:      desktop: 1280,
docs/src/modules/components/AppContainer.js:12:      // 120ch ≈ 960px (theme.breakpoints.values.md) using 16px Roboto
docs/src/pages/guides/typescript/typescript.md:111:  '@media (min-width: 960px)': {
docs/src/pages/guides/typescript/typescript.md:122:// error because TypeScript thinks `@media (min-width: 960px)` is a class name
docs/src/pages/guides/typescript/typescript.md:128:  '@media (min-width: 960px)': {
docs/src/pages/guides/typescript/typescript.md:140:  '@media (min-width: 960px)': {
docs/src/pages/guides/migration-v4/migration-v4.md:147:  -theme.breakpoints.down('sm') // '@media (max-width:959.95px)' - [0, sm + 1) => [0, md)
docs/src/pages/guides/migration-v4/migration-v4.md:148:  +theme.breakpoints.down('md') // '@media (max-width:959.95px)' - [0, md)
docs/src/pages/guides/migration-v4/migration-v4.md:152:  -theme.breakpoints.between('sm', 'md') // '@media (min-width:600px) and (max-width:1279.95px)' - [sm, md + 1) => [0, lg)
docs/src/pages/guides/migration-v4/migration-v4.md:153:  +theme.breakpoints.between('sm', 'lg') // '@media (min-width:600px) and (max-width:1279.95px)' - [0, lg)
docs/src/pages/components/autocomplete/CountrySelect.js:313:  { code: 'MV', label: 'Maldives', phone: '960' },
docs/src/pages/components/autocomplete/CountrySelect.tsx:320:  { code: 'MV', label: 'Maldives', phone: '960' },
docs/src/pages/customization/breakpoints/breakpoints.md:18:- **md,** medium: 960px
docs/src/pages/customization/breakpoints/breakpoints.md:19:- **lg,** large: 1280px
docs/src/pages/customization/breakpoints/breakpoints.md:20:- **xl,** extra-large: 1920px
docs/src/pages/customization/breakpoints/breakpoints.md:80:      md: 960,
docs/src/pages/customization/breakpoints/breakpoints.md:81:      lg: 1280,
docs/src/pages/customization/breakpoints/breakpoints.md:82:      xl: 1920,
docs/src/pages/customization/breakpoints/breakpoints.md:97:      desktop: 1280,
docs/src/pages/customization/breakpoints/breakpoints.md:142:    //       [960px, ∞)
docs/src/pages/customization/breakpoints/breakpoints.md:167:    //       [0, 960px)
docs/src/pages/customization/breakpoints/breakpoints.md:193:    //       [960px, 1280px)
docs/src/pages/customization/breakpoints/breakpoints.md:219:    //       [600px, 960px)
docs/src/pages/landing/Themes.js:36:                sx={{ maxWidth: 960, width: '100%', height: 'auto', mt: 4 }}
docs/src/pages/system/basics/basics.md:327:      desktop: 1280,
==NEW
packages/material-ui/src/index.d.ts:54:  900: string;
packages/material-ui/src/colors/purple.js:11:  900: '#4a148c',
packages/material-ui/src/colors/blue.d.ts:3: * ![blue 50](https://material-ui.com/static/colors-preview/blue-50-24x24.svg) ![blue 100](https://material-ui.com/static/colors-preview
packages/material-ui/src/colors/blue.d.ts:43:   * Preview: ![blue 900](https://material-ui.com/static/colors-preview/blue-900-24x24.svg)
packages/material-ui/src/colors/blue.d.ts:45:  900: '#0d47a1';
packages/material-ui/src/colors/yellow.d.ts:3: * ![yellow 50](https://material-ui.com/static/colors-preview/yellow-50-24x24.svg) ![yellow 100](https://material-ui.com/static/colors
packages/material-ui/src/colors/yellow.d.ts:43:   * Preview: ![yellow 900](https://material-ui.com/static/colors-preview/yellow-900-24x24.svg)
packages/material-ui/src/colors/yellow.d.ts:45:  900: '#f57f17';
packages/material-ui/src/colors/grey.d.ts:3: * ![grey 50](https://material-ui.com/static/colors-preview/grey-50-24x24.svg) ![grey 100](https://material-ui.com/static/colors-preview
packages/material-ui/src/colors/grey.d.ts:43:   * Preview: ![grey 900](https://material-ui.com/static/colors-preview/grey-900-24x24.svg)
packages/material-ui/src/colors/grey.d.ts:45:  900: '#212121';
packages/material-ui/src/colors/cyan.js:11:  900: '#006064',
packages/material-ui/src/colors/teal.d.ts:3: * ![teal 50](https://material-ui.com/static/colors-preview/teal-50-24x24.svg) ![teal 100](https://material-ui.com/static/colors-preview
packages/material-ui/src/colors/teal.d.ts:43:   * Preview: ![teal 900](https://material-ui.com/static/colors-preview/teal-900-24x24.svg)
packages/material-ui/src/colors/teal.d.ts:45:  900: '#004d40';
packages/material-ui/src/colors/teal.js:11:  900: '#004d40',
packages/material-ui/src/colors/orange.js:11:  900: '#e65100',
packages/material-ui/src/colors/brown.js:11:  900: '#3e2723',
packages/material-ui/src/colors/lime.d.ts:3: * ![lime 50](https://material-ui.com/static/colors-preview/lime-50-24x24.svg) ![lime 100](https://material-ui.com/static/colors-preview
packages/material-ui/src/colors/lime.d.ts:43:   * Preview: ![lime 900](https://material-ui.com/static/colors-preview/lime-900-24x24.svg)
packages/material-ui/src/colors/lime.d.ts:45:  900: '#827717';
packages/material-ui/src/colors/indigo.js:11:  900: '#1a237e',
packages/material-ui/src/colors/blueGrey.js:11:  900: '#263238',
packages/material-ui/src/colors/lightGreen.d.ts:3: * ![lightGreen 50](https://material-ui.com/static/colors-preview/lightGreen-50-24x24.svg) ![lightGreen 100](https://material-ui.c
packages/material-ui/src/colors/lightGreen.d.ts:43:   * Preview: ![lightGreen 900](https://material-ui.com/static/colors-preview/lightGreen-900-24x24.svg)
packages/material-ui/src/colors/lightGreen.d.ts:45:  900: '#33691e';
packages/material-ui/src/colors/amber.d.ts:3: * ![amber 50](https://material-ui.com/static/colors-preview/amber-50-24x24.svg) ![amber 100](https://material-ui.com/static/colors-pre
packages/material-ui/src/colors/amber.d.ts:43:   * Preview: ![amber 900](https://material-ui.com/static/colors-preview/amber-900-24x24.svg)
packages/material-ui/src/colors/amber.d.ts:45:  900: '#ff6f00';
packages/material-ui/src/colors/green.d.ts:3: * ![green 50](https://material-ui.com/static/colors-preview/green-50-24x24.svg) ![green 100](https://material-ui.com/static/colors-pre
packages/material-ui/src/colors/green.d.ts:43:   * Preview: ![green 900](https://material-ui.com/static/colors-preview/green-900-24x24.svg)
packages/material-ui/src/colors/green.d.ts:45:  900: '#1b5e20';
packages/material-ui/src/colors/deepOrange.js:11:  900: '#bf360c',
packages/material-ui/src/colors/blueGrey.d.ts:3: * ![blueGrey 50](https://material-ui.com/static/colors-preview/blueGrey-50-24x24.svg) ![blueGrey 100](https://material-ui.com/stati
packages/material-ui/src/colors/blueGrey.d.ts:43:   * Preview: ![blueGrey 900](https://material-ui.com/static/colors-preview/blueGrey-900-24x24.svg)
packages/material-ui/src/colors/blueGrey.d.ts:45:  900: '#263238';
packages/material-ui/src/colors/red.d.ts:3: * ![red 50](https://material-ui.com/static/colors-preview/red-50-24x24.svg) ![red 100](https://material-ui.com/static/colors-preview/red
packages/material-ui/src/colors/red.d.ts:43:   * Preview: ![red 900](https://material-ui.com/static/colors-preview/red-900-24x24.svg)
packages/material-ui/src/colors/red.d.ts:45:  900: '#b71c1c';
packages/material-ui/src/colors/cyan.d.ts:3: * ![cyan 50](https://material-ui.com/static/colors-preview/cyan-50-24x24.svg) ![cyan 100](https://material-ui.com/static/colors-preview
/usr/bin/grep: ROADMAP.md: No such file or directory
==ISSUE

~~~

#### 5. bash

~~~
cd /testbed; git log --stat -2 -- packages/material-ui-system/src/createTheme/createBreakpoints.js | head -60; git show --stat 6e64561a8e | head -60; sed -n 100,162p docs/src/pages/guides/migration-v4/migration-v4.md; cat docs/src/pages/customization/breakpoints/breakpoints.md; grep -n -i -B3 -A12 'breakpoint' docs/src/pages/system/basics/basics.md | head -170
~~~

**Result 5**

~~~
exit code 0, 0.3s
commit 8a71384cabd973c78a11b53cd47e6b7cea155327
Author: [author removed]
Date:   Fri Jun 4 10:16:02 2021 +0200

    [system] Add createTheme util (#26490)

 .../src/createTheme/createBreakpoints.js           | 68 ++++++++++++++++++++++
 1 file changed, 68 insertions(+)
commit 6e64561a8e581b9137f3e9bc38fcb7a805be965e
Author: [author removed]
Date:   Wed Sep 23 11:32:16 2020 +0200

    [theme] Improve breakpoints definitions (#22695)

 docs/src/modules/components/Demo.js                |  2 +-
 docs/src/pages/components/buttons/ButtonBase.js    |  2 +-
 docs/src/pages/components/buttons/ButtonBase.tsx   |  2 +-
 .../pages/components/dialogs/ResponsiveDialog.js   |  2 +-
 .../pages/components/dialogs/ResponsiveDialog.tsx  |  2 +-
 docs/src/pages/components/dialogs/dialogs.md       |  2 +-
 .../components/snackbars/FabIntegrationSnackbar.js |  2 +-
 .../snackbars/FabIntegrationSnackbar.tsx           |  2 +-
 .../pages/customization/breakpoints/MediaQuery.js  |  2 +-
 .../pages/customization/breakpoints/MediaQuery.tsx |  2 +-
 .../pages/customization/breakpoints/breakpoints.md | 21 +++++----------------
 docs/src/pages/guides/migration-v4/migration-v4.md | 19 +++++++++++++++++++
 .../onepirate/modules/views/ProductCategories.js   |  2 +-
 .../onepirate/modules/views/ProductCategories.tsx  |  2 +-
 packages/material-ui/src/Tabs/Tabs.js              |  2 +-
 .../material-ui/src/styles/createBreakpoints.js    | 16 ++++++++--------
 .../src/styles/createBreakpoints.test.js           | 22 ++++++++++++----------
 17 files changed, 57 insertions(+), 47 deletions(-)
}
```

> **Note:** If you are using emotion to style your app, and have a custom cache, it will override the one provided by Material-UI. In order for the injection order to still be correct, you need to add the `prepend` option to `createCache`. Here is an example:

```jsx
import * as React from 'react';
import { CacheProvider } from '@emotion/react';
import createCache from '@emotion/cache';

const cache = createCache({
  key: 'css',
  prepend: true,
});

export default function PlainCssPriority() {
  return (
    <CacheProvider value={cache}>
      {/* Your component tree. Now you can override Material-UI's styles. */}
    </CacheProvider>
  );
}
```

> **Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. To see how it can be done, take a look at the [`StyledEngineProvider` implementation](https://github.com/mui-org/material-ui/blob/next/packages/material-ui-styled-engine-sc/src/StyledEngineProvider/StyledEngineProvider.js) in the `@material-ui/styled-engine-sc` package.

### Theme

- The function `createMuiTheme` was renamed to `createTheme` to make more intuitive to use with `ThemeProvider`.

  ```diff
  -import { createMuiTheme } from '@material-ui/core/styles';
  +import { createTheme } from '@material-ui/core/styles';

  -const theme = createMuiTheme({
  +const theme = createTheme({
  ```

- The default background color is now `#fff` in light mode and `#121212` in dark mode.
  This matches the Material Design guidelines.
- Breakpoints are now treated as values instead of [ranges](https://v4.material-ui.com/customization/breakpoints/#default-breakpoints). The behavior of `down(key)` was changed to define a media query below the value defined by the corresponding breakpoint (exclusive), rather than the breakpoint above.
  `between(start, end)` was also updated to define a media query for the values between the actual values of start (inclusive) and end (exclusive).
  When using the `down()` breakpoints utility you need to update the breakpoint key by one step up. When using the `between(start, end)` the end breakpoint should also be updated by one step up.

  Here are some examples of the changes required:

  ```diff
  -theme.breakpoints.down('sm') // '@media (max-width:959.95px)' - [0, sm + 1) => [0, md)
  +theme.breakpoints.down('md') // '@media (max-width:959.95px)' - [0, md)
  ```

  ```diff
  -theme.breakpoints.between('sm', 'md') // '@media (min-width:600px) and (max-width:1279.95px)' - [sm, md + 1) => [0, lg)
  +theme.breakpoints.between('sm', 'lg') // '@media (min-width:600px) and (max-width:1279.95px)' - [0, lg)
  ```

  ```diff
  -theme.breakpoints.between('sm', 'xl') // '@media (min-width:600px)'
  +theme.breakpoints.up('sm') // '@media (min-width:600px)'
  ```

  You can use the [`theme-breakpoints` codemod](https://github.com/mui-org/material-ui/tree/HEAD/packages/material-ui-codemod#theme-breakpoints) for automatic migration of `theme.breakpoints`.

# Breakpoints

<p class="description">API that enables the use of breakpoints in a wide variety of contexts.</p>

For optimal user experience, material design interfaces need to be able to adapt their layout at various breakpoints.
Material-UI uses a **simplified** implementation of the original [specification](https://material.io/design/layout/responsive-layout-grid.html#breakpoints).

The breakpoints are used internally in various components to make them responsive,
but you can also take advantage of them
for controlling the layout of your application through the [Grid](/components/grid/) component.

## Default breakpoints

Each breakpoint (a key) matches with a _fixed_ screen width (a value):

- **xs,** extra-small: 0px
- **sm,** small: 600px
- **md,** medium: 960px
- **lg,** large: 1280px
- **xl,** extra-large: 1920px

These values can be [customized](#custom-breakpoints).

## CSS Media Queries

CSS media queries are the idiomatic approach to make your UI responsive.
The theme provides four styles helpers to do so:

- [theme.breakpoints.up(key)](#theme-breakpoints-up-key-media-query)
- [theme.breakpoints.down(key)](#theme-breakpoints-down-key-media-query)
- [theme.breakpoints.only(key)](#theme-breakpoints-only-key-media-query)
- [theme.breakpoints.between(start, end)](#theme-breakpoints-between-start-end-media-query)

In
...[288 characters omitted]...
eakpoints.up('md')]: {
      backgroundColor: theme.palette.primary.main,
    },
    [theme.breakpoints.up('lg')]: {
      backgroundColor: green[500],
    },
  },
});
```

{{"demo": "pages/customization/breakpoints/MediaQuery.js"}}

## JavaScript Media Queries

Sometimes, using CSS isn't enough.
You might want to change the React rendering tree based on the breakpoint value, in JavaScript.

### useMediaQuery hook

You can learn more on the [useMediaQuery](/components/use-media-query/) page.

## Custom breakpoints

You define your project's breakpoints in the `theme.breakpoints` section of your theme.

- [`theme.breakpoints.values`](/customization/default-theme/?expand-path=$.breakpoints.values): Default to the [above values](#default-breakpoints). The keys are your screen names, and the values are the min-width where that breakpoint should start.
- `theme.breakpoints.unit`: Default to `px`. The unit used for the breakpoint's values.
- `theme.breakpoints.step`: Default to 5 (`0.05px`). The increment used to implement exclusive breakpoints.

If you change the default breakpoints's values, you need to provide them all:

```jsx
const theme = createTheme({
  breakpoints: {
    values: {
      xs: 0,
      sm: 600,
      md: 960,
      lg: 1280,
      xl: 1920,
    },
  },
});
```

Feel free to have as few or as many breakpoints as you want, naming them in whatever way you'd prefer for your project.

```js
const theme = createTheme({
  breakpoints: {
    values: {
      mobile: 0,
      tablet: 640,
      laptop: 1024,
      desktop: 1280,
    },
  },
});
```

If you are using TypeScript, you would also need to use [module augmentation](/guides/typescript/#customization-of-theme) for the theme to accept the above values.

<!-- Tested with packages/material-ui/test/typescript/breakpointsOverrides.augmentation.tsconfig.json -->

```ts
declare module '@material-ui/core/styles' {
  interface BreakpointOverrides {
    xs: false; // removes the `xs` breakpoint
    sm: false;
    md: false;
    lg: false;
    xl: false;
    mobile: true; // adds the `mobile` breakpoint
    tablet: true;
    laptop: true;
    desktop: true;
  }
}
```

## API

### `theme.breakpoints.up(key) => media query`

#### Arguments

1. `key` (_string_ | _number_): A breakpoint key (`xs`, `sm`, etc.) or a screen width number in px.

#### Returns

`media query`: A media query string ready to be used with most styling solutions, which matches screen widths greater than the screen size given by the breakpoint key (inclusive).

#### Examples

```js
const styles = (theme) => ({
  root: {
    backgroundColor: 'blue',
    // Match [md, ∞)
    //       [960px, ∞)
    [theme.breakpoints.up('md')]: {
      backgroundColor: 'red',
    },
  },
});
```

### `theme.breakpoints.down(key) => media query`

#### Arguments

1. `key` (_string_ | _number_): A breakpoint key (`xs`, `sm`, etc.) or a screen width number in px.

#### Returns

`media query`: A media query string ready to be used with most styling solutions, which matches screen widths less than the screen size given by the breakpoint key (exclusive).

#### Examples

```js
const styles = (theme) => ({
  root: {
    backgroundColor: 'blue',
    // Match [0, md)
    //       [0, 960px)
    [theme.breakpoints.down('md')]: {
      backgroundColor: 'red',
    },
  },
});
```

### `theme.breakpoints.only(key) => media query`

#### Arguments

1. `key` (_string_): A breakpoint key (`xs`, `sm`, etc.).

#### Returns

`media query`: A media query string ready to be used with most styling solutions, which matches screen widths starting from the screen size given by the breakpoint key (inclusive) and stopping at the screen size given by the next breakpoint key (exclusive).

#### Examples

```js
const styles = (theme) => ({
  root: {
    backgroundColor: 'blue',
    // Match [md, md + 1)
    //       [md, lg)
    //       [960px, 1280px)
    [theme.breakpoints.only('md')]: {
      backgroundColor: 'red',
    },
  },
});
```

### `theme.breakpoints.between(start, end) => media query`

#### Arguments

1. `start` (_string_): A breakpoint key (`xs`, `sm`, etc.) or a screen width number in px.
2. `end` (_string_): A breakpoint key (`xs`, `sm`, etc.) or a screen width number in px.

#### Returns

`media query`: A media query string ready to be used with most styling solutions, which matches screen widths greater than the screen size given by the breakpoint key in the first argument (inclusive) and less than the screen size given by the breakpoint key in the second argument (exclusive).

#### Examples

```js
const styles = (theme) => ({
  root: {
    backgroundColor: 'blue',
    // Match [sm, md)
    //       [600px, 960px)
    [theme.breakpoints.between('sm', 'md')]: {
      backgroundColor: 'red',
    },
  },
});
```

## Default values

You can explore the default values of the breakpoints using [the theme explorer](/customization/default-theme/?expand-path=$.breakpoints) or by opening the dev tools console on this page (`window.theme.breakpoints`).
9-
10-## Demo
11-
12:_(Resize the window to see the responsive breakpoints)_
13-
14-{{"demo": "pages/system/basics/Demo.js", "bg": true, "defaultCodeOpen": true}}
15-
16-## Installation
17-
18-<!-- #default-branch-switch -->
19-
20-```jsx
21-// with npm
22-npm install @material-ui/system@next @emotion/react @emotion/styled
23-
24-// with yarn
--
167-
168-The `sx` prop, as the main part of the system, solves these problems by providing a fast & simple way of applying the correct design tokens for specific CSS properties directly to a React element. The [demo above](#demo) shows how it can be used to create a one-off design.
169-
170:This prop provides a superset of CSS (contains all CSS properties/selectors in addition to custom ones) that maps values directly from the theme, depending on the CSS property used. Also, it allows a simple way of defining responsive values that correspond to the breakpoints defined in the theme.
171-
172-### When to use it?
173-
174-- **styled-components**: the API is great to build components that need to support a wide variety of contexts. These components are used in many different parts of the application and support different combinations of props.
175-- **`sx` prop**: the API is great to apply one-off styles. It's called "utility" for this reason.
176-
177-### Performance tradeoff
178-
179-The system relies on CSS-in-JS. It works with both emotion and styled-components.
180-
181-Pros:
182-
--
228-    color: 'primary.main', // theme.palette.primary.main
229-    m: 1, // margin: theme.spacing(1)
230-    p: {
231:      xs: 1, // [theme.breakpoints.up('xs')]: { padding: theme.spacing(1) }
232-    },
233-    zIndex: 'tooltip', // theme.zIndex.tooltip
234-  }}
235->
236-```
237-
238-These shorthands are **optional**, they are great to save time when writing styles but it can be overwhelming to learn new custom APIs.
239-You might want to skip this part and bet on CSS, it has been standardized for decades, head to the [next section](#superset-of-css).
240-
241-### Superset of CSS
242-
243-As part of the prop, you can use any regular CSS too: child or pseudo-selectors, media queries, raw CSS values, etc. Here are a few examples:
--
283-
284-### Responsive values
285-
286:If you would like to have responsive values for a CSS property, you can use the breakpoints shorthand syntax. There are two ways of defining the breakpoints:
287-
288:#### 1. Breakpoints as an object
289-
290:The first option for defining breakpoints is to define them as an object, using the breakpoints as keys.
291:Note that each breakpoint property matches the breakpoint and every larger breakpoint.
292:For example, `width: { lg: 100 }` is equivalent to `theme.breakpoints.up('lg')`.
293-Here is the previous example again, using the object syntax.
294-
295:{{"demo": "pages/system/basics/BreakpointsAsObject.js"}}
296-
297:#### 2. Breakpoints as an array
298-
299:The second option is to define your breakpoints as an array, from the smallest to the largest breakpoint.
300-
301:{{"demo": "pages/system/basics/BreakpointsAsArray.js"}}
302-
303:> ⚠️ This option is only recommended when the theme has a limited number of breakpoints, e.g. 3.<br />
304:> Prefer the object API if you have more breakpoints. For instance, the default theme of Material-UI has 5.
305-
306:You can skip breakpoints with the `null` value:
307-
308-```jsx
309-<Box sx={{ width: [null, null, 300] }}>This box has a responsive width.</Box>
310-```
311-
312:### Custom breakpoints
313-
314:You can also specify your own custom breakpoints, and use them as keys when defining the breakpoints object. Here is an example of how to do that.
315-
316-```jsx
317-import * as React from 'react';
318-import Box from '@material-ui/core/Box';
319-import { createTheme, ThemeProvider } from '@material-ui/core/styles';
320-
321-const theme = createTheme({
322:  breakpoints: {
323-    values: {
324-      mobile: 0,
325-      tablet: 640,
326-      laptop: 1024,
327-      desktop: 1280,
328-    },
329-  },
330-});
331-
332:export default function CustomBreakpoints() {
333-  return (
334-    <ThemeProvider theme={theme}>
335-      <Box
336-        sx={{
337-          width: {
338-            mobile: 100,
339-            laptop: 300,
340-          },
341-        }}
342-      >
343-        This box has a responsive width
344-      </Box>
--
351-
352-```ts
353-declare module '@material-ui/core/styles' {
354:  interface BreakpointOverrides {
355:    xs: false; // removes the `xs` breakpoint
356-    sm: false;
357-    md: false;
358-    lg: false;
359-    xl: false;
360:    tablet: true; // adds the `tablet` breakpoint
361-    laptop: true;
362-    desktop: true;
363-  }
364-}
365-```
366-
367-### Theme getter
368-
369-If you wish to use the theme for a CSS property that is not supported natively by the system, you can use a function as the value, in which you can access the theme object.
370-
371-{{"demo": "pages/system/basics/ValueAsFunction.js"}}
372-

~~~

**Solver note**

~~~
The default values are copied in three spots (createBreakpoints, the fallback in breakpoints.js, and responsiveProperty). Before editing, I'm checking the tests and other users of those values.


~~~

#### 6. bash

~~~
cd /testbed; cat packages/material-ui/src/styles/responsiveFontSizes.test.js packages/material-ui/src/styles/responsiveFontSizes.js; grep -n -A45 responsiveProperty packages/material-ui/src/styles/cssUtils.test.js; cat packages/material-ui-system/src/breakpoints.test.js; sed -n 1,190p packages/material-ui/src/Stack/Stack.test.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
import { expect } from 'chai';
import { createTheme } from '@material-ui/core/styles';
import responsiveFontSizes from './responsiveFontSizes';

describe('responsiveFontSizes', () => {
  it('should support unitless line height', () => {
    const defaultVariant = {
      fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
      fontSize: '6rem',
      fontWeight: 300,
      letterSpacing: '-0.01562em',
      lineHeight: 1,
    };

    const theme = createTheme({
      typography: {
        h1: defaultVariant,
      },
    });
    const { typography } = responsiveFontSizes(theme);
    expect(typography.h1).to.deep.equal({
      ...defaultVariant,
      fontSize: '3.5rem',
      '@media (min-width:600px)': { fontSize: '4.75rem' },
      '@media (min-width:960px)': { fontSize: '5.5rem' },
      '@media (min-width:1280px)': { fontSize: defaultVariant.fontSize },
    });
  });

  it('should disable vertical alignment', () => {
    const defaultVariant = {
      fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
      fontSize: '6rem',
      fontWeight: 300,
      letterSpacing: '-0.01562em',
      lineHeight: '6rem',
    };

    const theme = createTheme({
      typography: {
        h1: defaultVariant,
      },
    });
    const { typography } = responsiveFontSizes(theme, {
      disableAlign: true,
    });

    expect(typography.h1).to.deep.equal({
      ...defaultVariant,
      fontSize: '3.5rem',
      '@media (min-width:600px)': { fontSize: '4.6719rem' },
      '@media (min-width:960px)': { fontSize: '5.375rem' },
      '@media (min-width:1280px)': { fontSize: defaultVariant.fontSize },
    });
  });

  describe('when requesting a responsive typography with non unitless line height and alignment', () => {
    it('should throw an error, as this is not supported', () => {
      const theme = createTheme({
        typography: {
          h1: {
            lineHeight: '6rem',
          },
        },
      });
      expect(() => {
        responsiveFontSizes(theme);
      }).toThrowMinified(
        'Material-UI: Unsupported non-unitless line height with grid alignment.\n' +
          'Use unitless line heights instead.',
      );
    });
  });
});
import MuiError from '@material-ui/utils/macros/MuiError.macro';
import { isUnitless, convertLength, responsiveProperty, alignProperty, fontGrid } from './cssUtils';

export default function responsiveFontSizes(themeInput, options = {}) {
  const {
    breakpoints = ['sm', 'md', 'lg'],
    disableAlign = false,
    factor = 2,
    variants = [
      'h1',
      'h2',
      'h3',
      'h4',
      'h5',
      'h6',
      'subtitle1',
      'subtitle2',
      'body1',
      'body2',
      'caption',
      'button',
      'overline',
    ],
  } = options;

  const theme = { ...themeInput };
  theme.typography = { ...theme.typography };
  const typography = theme.typography;

  // Convert between css lengths e.g. em->px or px->rem
  // Set the baseFontSize for your project. Defaults to 16px (also the browser default).
  const convert = convertLength(typography.htmlFontSize);
  const breakpointValues = breakpoints.map((x) => theme.breakpoints.values[x]);

  variants.forEach((variant) => {
    const style = typography[variant];
    const remFontSize = parseFloat(convert(style.fontSize, 'rem'));

    if (remFontSize <= 1) {
      return;
    }

    const maxFontSize = remFontSize;
    const minFontSize = 1 + (maxFontSize - 1) / factor;

    let { lineHeight } = style;

    if (!isUnitless(lineHeight) && !disableAlign) {
      throw new MuiError(
        'Material-UI: Unsupported non-unitless line height with grid alignment.\n' +
          'Use unitless line heights instead.',
      );
    }

    if (!isUnitless(lineHeight)) {
      // make it unitless
      lineHeight = parseFloat(convert(lineHeight, 'rem')) / parseFloat(remFontSize);
    }

    let transform = null;

    if (!disableAlign) {
      transform = (value) =>
        alignProperty({
          size: value,
          grid: fontGrid({ pixels: 4, lineHeight, htmlFontSize: typography.htmlFontSize }),
        });
    }

    typography[variant] = {
      ...style,
      ...responsiveProperty({
        cssProperty: 'fontSize',
        min: minFontSize,
        max: maxFontSize,
        unit: 'rem',
        breakpoints: breakpointValues,
        transform,
      }),
    };
  });

  return theme;
}
9:  responsiveProperty,
10-} from './cssUtils';
11-
12-describe('cssUtils', () => {
13-  describe('isUnitless', () => {
14-    it('should work as expected', () => {
15-      expect(isUnitless('20px')).to.equal(false);
16-      expect(isUnitless('2.5 px')).to.equal(false);
17-      expect(isUnitless('2.5 %')).to.equal(false);
18-      expect(isUnitless('-2.5')).to.equal(true);
19-    });
20-  });
21-
22-  describe('getUnit', () => {
23-    it('should work as expected', () => {
24-      expect(getUnit('20px')).to.equal('px');
25-      expect(getUnit('2.5 px')).to.equal('px');
26-      expect(getUnit('2.5 %')).to.equal('%');
27-      expect(getUnit('-2.5')).to.equal('');
28-    });
29-  });
30-
31-  describe('toUnitless', () => {
32-    it('should work as expected', () => {
33-      expect(toUnitless('20px')).to.equal(20);
34-      expect(toUnitless('2.5 px')).to.equal(2.5);
35-      expect(toUnitless('2.5 %')).to.equal(2.5);
36-      expect(toUnitless('-2.5')).to.equal(-2.5);
37-    });
38-  });
39-
40-  describe('convertLength', () => {
41-    it('should work as expected', () => {
42-      const convert = convertLength('16px');
43-      expect(convert('32px', 'rem')).to.equal('2rem');
44-      expect(convert('2rem', 'px')).to.equal('32px');
45-    });
46-  });
47-
48-  describe('alignProperty', () => {
49-    const tests = [
50-      { args: { size: 8, grid: 4 }, expected: 8 },
51-      { args: { size: 8, grid: 1 }, expected: 8 },
52-      { args: { size: 8, grid: 9 }, expected: 9 },
53-      { args: { size: 8, grid: 7 }, expected: 7 },
54-      { args: { size: 8, grid: 17 }, expected: 0 },
--
100:  describe('responsiveProperty', () => {
101-    describe('when providing two breakpoints and pixel units', () => {
102-      it('should respond with three styles in pixels', () => {
103:        const result = responsiveProperty({
104-          cssProperty: 'fontSize',
105-          min: 15,
106-          max: 20,
107-          unit: 'px',
108-          breakpoints: [300, 600],
109-        });
110-
111-        expect(result).to.deep.equal({
112-          fontSize: '15px',
113-          '@media (min-width:300px)': {
114-            fontSize: '17.5px',
115-          },
116-          '@media (min-width:600px)': {
117-            fontSize: '20px',
118-          },
119-        });
120-      });
121-    });
122-
123-    describe('when providing one breakpoint and requesting rem units', () => {
124-      it('should respond with two styles in rem', () => {
125:        const result = responsiveProperty({
126-          cssProperty: 'fontSize',
127-          min: 0.875,
128-          max: 1,
129-          unit: 'rem',
130-          breakpoints: [500],
131-        });
132-
133-        expect(result).to.deep.equal({
134-          fontSize: '0.875rem',
135-          '@media (min-width:500px)': {
136-            fontSize: '1rem',
137-          },
138-        });
139-      });
140-    });
141-  });
142-});
import { expect } from 'chai';
import breakpoints from './breakpoints';
import style from './style';

const textColor = style({
  prop: 'color',
  themeKey: 'palette',
});

describe('breakpoints', () => {
  it('should work', () => {
    const palette = breakpoints(textColor);

    expect(palette.filterProps.length).to.equal(6);
    expect(
      palette({
        color: 'red',
        sm: {
          color: 'blue',
        },
      }),
    ).to.deep.equal({
      color: 'red',
      '@media (min-width:600px)': {
        color: 'blue',
      },
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { createMount, createClientRender, describeConformanceV5 } from 'test/utils';
import Stack from '@material-ui/core/Stack';
import { createTheme } from '@material-ui/core/styles';
import { style } from './Stack';

describe('<Stack />', () => {
  const render = createClientRender();
  const mount = createMount();

  describeConformanceV5(<Stack />, () => ({
    render,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    muiName: 'MuiStack',
    skip: ['componentProp', 'componentsProp', 'rootClass', 'themeVariants', 'themeStyleOverrides'],
  }));

  const theme = createTheme();

  it('should handle breakpoints with a missing key', () => {
    expect(
      style({
        styleProps: {
          direction: { xs: 'column', sm: 'row' },
          spacing: { xs: 1, sm: 2, md: 4 },
        },
        theme,
      }),
    ).to.deep.equal({
      '@media (min-width:0px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '8px',
        },
        flexDirection: 'column',
      },
      '@media (min-width:600px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginLeft: '16px',
        },
        flexDirection: 'row',
      },
      '@media (min-width:960px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginLeft: '32px',
        },
      },
      display: 'flex',
    });
  });

  it('should handle direction with multiple keys and spacing with one', () => {
    expect(
      style({
        styleProps: {
          direction: { sm: 'column', md: 'row' },
          spacing: 2,
        },
        theme,
      }),
    ).to.deep.equal({
      '@media (min-width:600px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '16px',
        },
        flexDirection: 'column',
      },
      '@media (min-width:960px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginLeft: '16px',
        },
        flexDirection: 'row',
      },
      display: 'flex',
    });
  });

  it('should handle spacing with multiple keys and direction with one', () => {
    expect(
      style({
        styleProps: {
          direction: 'column',
          spacing: { sm: 2, md: 4 },
        },
        theme,
      }),
    ).to.deep.equal({
      '@media (min-width:600px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '16px',
        },
      },
      '@media (min-width:960px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '32px',
        },
      },
      display: 'flex',
      flexDirection: 'column',
    });
  });

  it('should handle spacing with multiple keys and null values', () => {
    expect(
      style({
        styleProps: {
          direction: 'column',
          spacing: { sm: 2, md: 0, lg: 4 },
        },
        theme,
      }),
    ).to.deep.equal({
      '@media (min-width:600px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '16px',
        },
      },
      '@media (min-width:960px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '0px',
        },
      },
      '@media (min-width:1280px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '32px',
        },
      },
      display: 'flex',
      flexDirection: 'column',
    });
  });

  it('should handle flat params', () => {
    expect(
      style({
        styleProps: {
          direction: 'row',
          spacing: 3,
        },
        theme,
      }),
    ).to.deep.equal({
      '& > :not(style) + :not(style)': {
        margin: 0,
        marginLeft: '24px',
      },
      display: 'flex',
      flexDirection: 'row',
    });
  });

  it('should respect the theme breakpoints order', () => {
    expect(
      style({
        styleProps: {
          direction: { xs: 'column' },
          spacing: { lg: 2, xs: 1 },
        },
        theme,
      }),
    ).to.deep.equal({
      '@media (min-width:0px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '8px',
        },
        flexDirection: 'column',
      },
      '@media (min-width:1280px)': {
        '& > :not(style) + :not(style)': {
          margin: 0,
          marginTop: '16px',
        },
      },
      display: 'flex',
    });
  });
});

~~~

#### 7. bash

~~~
cd /testbed; grep -rn "breakpoints\.values\|breakpoints: *{" packages docs/src docs/pages test --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build | cut -c1-200; sed -n 1,30p docs/src/modules/components/AppContainer.js; sed -n 1,30p packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js; cat packages/material-ui-system/src/createTheme/createBreakpoints.d.ts; grep -rn "responsiveProperty" packages docs/src --include=*.js --include=*.ts* --exclude-dir=node_modules --exclude-dir=build -l; grep -n -B3 -A25 "Default\|default" docs/src/pages/components/container/container.md | head -40; git log --oneline -5 -- docs/src/pages/customization/breakpoints/breakpoints-fr.md
~~~

**Result 7**

~~~
exit code 0, 0.6s
packages/material-ui-system/src/styleFunctionSx/styleFunctionSx.test.js:17:    breakpoints: {
packages/material-ui/src/Grid/Grid.js:72:      base: theme.breakpoints.values,
packages/material-ui/src/Grid/Grid.js:101:  if (theme.breakpoints.values[breakpoint] === 0) {
packages/material-ui/src/styles/responsiveFontSizes.js:33:  const breakpointValues = breakpoints.map((x) => theme.breakpoints.values[x]);
packages/material-ui/src/Container/Container.js:56:    Object.keys(theme.breakpoints.values).reduce((acc, breakpoint) => {
packages/material-ui/src/Container/Container.js:57:      const value = theme.breakpoints.values[breakpoint];
packages/material-ui/src/Container/Container.js:69:        maxWidth: Math.max(theme.breakpoints.values.xs, 444),
packages/material-ui/src/Container/Container.js:75:          maxWidth: `${theme.breakpoints.values[styleProps.maxWidth]}${theme.breakpoints.unit}`,
packages/material-ui/src/Dialog/Dialog.js:132:        ? Math.max(theme.breakpoints.values.xs, 444)
packages/material-ui/src/Dialog/Dialog.js:133:        : `${theme.breakpoints.values.xs}${theme.breakpoints.unit}`,
packages/material-ui/src/Dialog/Dialog.js:135:      [theme.breakpoints.down(Math.max(theme.breakpoints.values.xs, 444) + 32 * 2)]: {
packages/material-ui/src/Dialog/Dialog.js:141:    maxWidth: `${theme.breakpoints.values[styleProps.maxWidth]}${theme.breakpoints.unit}`,
packages/material-ui/src/Dialog/Dialog.js:143:      [theme.breakpoints.down(theme.breakpoints.values[styleProps.maxWidth] + 32 * 2)]: {
packages/material-ui/src/Stack/Stack.js:75:    const base = Object.keys(theme.breakpoints.values).reduce((acc, breakpoint) => {
packages/material-ui/test/typescript/moduleAugmentation/breakpointsOverrides.spec.tsx:23:  breakpoints: {
packages/material-ui/test/typescript/styles.spec.tsx:29:    breakpoints: {
docs/src/modules/branding/BrandingRoot.tsx:104:  breakpoints: {
docs/src/modules/components/AppContainer.js:12:      // 120ch ≈ 960px (theme.breakpoints.values.md) using 16px Roboto
docs/src/pages/customization/typography/ResponsiveFontSizesChart.js:47:      const viewport = theme.breakpoints.values[key];
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { makeStyles } from '@material-ui/styles';
import Container from '@material-ui/core/Container';

const useStyles = makeStyles((theme) => ({
  root: {
    paddingTop: 80 + 16,
    [theme.breakpoints.up('md')]: {
      // We're mostly hosting text content so max-width by px does not make sense considering font-size is system-adjustable.
      // 120ch ≈ 960px (theme.breakpoints.values.md) using 16px Roboto
      // TODO Does it make sense to create breakpoints based on `ch`?
      maxWidth: '120ch',
    },
    [theme.breakpoints.up('lg')]: {
      paddingLeft: theme.spacing(6),
      paddingRight: theme.spacing(6),
    },
  },
}));

export default function AppContainer(props) {
  const { className, ...other } = props;
  const classes = useStyles();

  return (
    <Container
      component="main"
      id="main-content"
import { expect } from 'chai';
import styleFunctionSx from './styleFunctionSx';

describe('styleFunctionSx', () => {
  const breakpointsValues = {
    xs: 0,
    sm: 600,
    md: 960,
    lg: 1280,
    xl: 1920,
  };

  const round = (value) => Math.round(value * 1e5) / 1e5;

  const theme = {
    spacing: (val) => `${val * 10}px`,
    breakpoints: {
      keys: ['xs', 'sm', 'md', 'lg', 'xl'],
      values: breakpointsValues,
      up: (key) => {
        return `@media (min-width:${breakpointsValues[key]}px)`;
      },
    },
    unit: 'px',
    palette: {
      primary: {
        main: 'rgb(0, 0, 255)',
      },
      secondary: {
        main: 'rgb(0, 255, 0)',
import { OverridableStringUnion } from '@material-ui/types';

export interface BreakpointOverrides {}

export type Breakpoint = OverridableStringUnion<
  'xs' | 'sm' | 'md' | 'lg' | 'xl',
  BreakpointOverrides
>;
export const keys: Breakpoint[];

export interface Breakpoints {
  keys: Breakpoint[];
  values: { [key in Breakpoint]: number };
  up: (key: Breakpoint | number) => string;
  down: (key: Breakpoint | number) => string;
  between: (start: Breakpoint | number, end: Breakpoint | number) => string;
  only: (key: Breakpoint) => string;
}

export type BreakpointsOptions = Partial<
  {
    unit: string;
    step: number;
  } & Breakpoints
>;

export default function createBreakpoints(options: BreakpointsOptions): Breakpoints;
packages/material-ui/src/styles/cssUtils.test.js
packages/material-ui/src/styles/responsiveFontSizes.js
packages/material-ui/src/styles/cssUtils.js
16-
17-A fluid container width is bounded by the `maxWidth` prop value.
18-
19:{{"demo": "pages/components/container/SimpleContainer.js", "iframe": true, "defaultCodeOpen": false}}
20-
21-```jsx
22-<Container maxWidth="sm">
23-```
24-
25-## Fixed
26-
27-If you prefer to design for a fixed set of sizes instead of trying to accommodate a fully fluid viewport, you can set the `fixed` prop.
28-The max-width matches the min-width of the current breakpoint.
29-
30:{{"demo": "pages/components/container/FixedContainer.js", "iframe": true, "defaultCodeOpen": false}}
31-
32-```jsx
33-<Container fixed>
34-```
16e5d036e2 [theme] Rename `createMuiTheme` to `createTheme` (#25992)
3360c9da2f [docs] Sync translations (#24404)
b4d4a325c4 [docs] Sync translations (#24152)
c04bdacdf9 [docs] Sync translations (#22752)
b7c33408d3 [docs] New Crowdin updates (#22620)

~~~

**Solver note**

~~~
The repo doesn't settle the target breakpoints and I can't go online, so I'm using MUI v5's shipped values (900/1200/1536) instead of the Material page's numbers, and I'll note that in the summary. Tests come first.


~~~

#### 8. bash

~~~
cd /testbed; sed -n 95,125p docs/src/modules/branding/BrandingRoot.tsx; sed -n 1,12p packages/material-ui/src/styles/cssUtils.test.js; grep -n "breakpoint\|theme-less" -r packages/material-ui/src/Container/*.test.js packages/material-ui/src/Dialog/*.test.js packages/material-ui/src/Grid/*.test.js | head -20; sed -n 30,110p packages/material-ui-system/src/breakpoints.js; sed -n 1,12p CHANGELOG.md
~~~

**Result 8**

~~~
exit code 0, 0.3s
      'Roboto',
      '"Helvetica Neue"',
      'Arial',
      'sans-serif',
      '"Apple Color Emoji"',
      '"Segoe UI Emoji"',
      '"Segoe UI Symbol"',
    ].join(','),
  },
  breakpoints: {
    values: {
      xs: 0, // phones
      sm: 600, // tablets
      md: 900, // small laptops
      lg: 1200, // desktops
      xl: 1500, // large screens
    },
  },
});

function getButtonColor(color: string) {
  return {
    '&.Mui-focusVisible': {
      boxShadow: `0 0 0 0.25rem ${alpha(color, 0.5)}`,
    },
    '&:hover': {
      backgroundColor: darken(color, 0.12),
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: color,
      },
import { expect } from 'chai';
import {
  isUnitless,
  getUnit,
  toUnitless,
  convertLength,
  alignProperty,
  fontGrid,
  responsiveProperty,
} from './cssUtils';

describe('cssUtils', () => {
    }, {});
  }

  if (typeof propValue === 'object') {
    const themeBreakpoints = theme.breakpoints || defaultBreakpoints;
    return Object.keys(propValue).reduce((acc, breakpoint) => {
      // key is breakpoint
      if (Object.keys(themeBreakpoints.values || values).indexOf(breakpoint) !== -1) {
        const mediaKey = themeBreakpoints.up(breakpoint);
        acc[mediaKey] = styleFromPropValue(propValue[breakpoint], breakpoint);
      } else {
        const cssKey = breakpoint;
        acc[cssKey] = propValue[cssKey];
      }
      return acc;
    }, {});
  }

  const output = styleFromPropValue(propValue);

  return output;
}

function breakpoints(styleFunction) {
  const newStyleFunction = (props) => {
    const theme = props.theme || {};
    const base = styleFunction(props);
    const themeBreakpoints = theme.breakpoints || defaultBreakpoints;

    const extended = themeBreakpoints.keys.reduce((acc, key) => {
      if (props[key]) {
        acc = acc || {};
        acc[themeBreakpoints.up(key)] = styleFunction({ theme, ...props[key] });
      }
      return acc;
    }, null);

    return merge(base, extended);
  };

  newStyleFunction.propTypes =
    process.env.NODE_ENV !== 'production'
      ? {
          ...styleFunction.propTypes,
          xs: PropTypes.object,
          sm: PropTypes.object,
          md: PropTypes.object,
          lg: PropTypes.object,
          xl: PropTypes.object,
        }
      : {};

  newStyleFunction.filterProps = ['xs', 'sm', 'md', 'lg', 'xl', ...styleFunction.filterProps];

  return newStyleFunction;
}

export function createEmptyBreakpointObject(breakpointsInput = {}) {
  const breakpointsInOrder = breakpointsInput?.keys?.reduce((acc, key) => {
    const breakpointStyleKey = breakpointsInput.up(key);
    acc[breakpointStyleKey] = {};
    return acc;
  }, {});
  return breakpointsInOrder || {};
}

export function removeUnusedBreakpoints(breakpointKeys, style) {
  return breakpointKeys.reduce((acc, key) => {
    const breakpointOutput = acc[key];
    const isBreakpointUnused = Object.keys(breakpointOutput).length === 0;
    if (isBreakpointUnused) {
      delete acc[key];
    }
    return acc;
  }, style);
}

export function mergeBreakpointsInOrder(breakpointsInput, ...styles) {
  const emptyBreakpoints = createEmptyBreakpointObject(breakpointsInput);
  const mergedOutput = [emptyBreakpoints, ...styles].reduce(
    (prev, next) => deepmerge(prev, next),
### [Versions](https://material-ui.com/versions/)

## 5.0.0-alpha.36

<!-- generated comparing v5.0.0-alpha.35..next -->

_Jun 8, 2021_

Big thanks to the 14 contributors who made this release possible. Here are some highlights ✨:

- ⚒️ We've introduced a new `ListItemButton` component that should prevent common mistakes when using `<ListItem button />` and help with customization and TypeScript support (#26446) @siriwatknp.
- 👩‍🎤 `experimentalStyled` is now available without the `experimental` prefix.

~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "  describe('up', () => {\n    it('should work for xs', () => {",
 "new": "  it('should have the expected default values', () => {\n    expect(breakpoints.values).to.deep.equal({ xs: 0, sm: 600, md: 900, lg: 1200, xl: 1536 });\n  });\n\n  describe('up', () => {\n    it('should work for xs', () => {"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "expect(breakpoints.up('md')).to.equal('@media (min-width:960px)');",
 "new": "expect(breakpoints.up('md')).to.equal('@media (min-width:900px)');"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "(max-width:959.95px)",
 "new": "(max-width:899.95px)",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "(max-width:1919.95px)",
 "new": "(max-width:1535.95px)",
 "replace_all": true
}
~~~

**Result 12**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "(min-width:1280px)",
 "new": "(min-width:1200px)"
}
~~~

**Result 13**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "(min-width:960px) and (max-width:1279.95px)",
 "new": "(min-width:900px) and (max-width:1199.95px)"
}
~~~

**Result 14**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.test.js",
 "old": "(min-width:1920px)",
 "new": "(min-width:1536px)"
}
~~~

**Result 15**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui-system/src/breakpoints.test.js",
 "old": "        color: 'blue',\n      },\n    });\n  });\n});",
 "new": "        color: 'blue',\n      },\n    });\n  });\n\n  it('should use the same default values as createBreakpoints without a theme', () => {\n    const { up } = createBreakpoints({});\n    const result = style({ prop: 'color' })({ color: ['a', 'b', 'c', 'd', 'e'] });\n\n    expect(result).to.deep.equal({\n      '@media (min-width:0px)': { color: 'a' },\n      '@media (min-width:600px)': { color: 'b' },\n      '@media (min-width:900px)': { color: 'c' },\n      '@media (min-width:1200px)': { color: 'd' },\n      '@media (min-width:1536px)': { color: 'e' },\n    });\n    expect(Object.keys(result)).to.deep.equal(['xs', 'sm', 'md', 'lg', 'xl'].map(up));\n  });\n});"
}
~~~

**Result 16**

~~~
Edited packages/material-ui-system/src/breakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui-system/src/breakpoints.test.js",
 "old": "import style from './style';\n",
 "new": "import createBreakpoints from './createTheme/createBreakpoints';\nimport style from './style';\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui-system/src/breakpoints.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/styles/cssUtils.test.js",
 "old": "          '@media (min-width:500px)': {\n            fontSize: '1rem',\n          },\n        });\n      });\n    });",
 "new": "          '@media (min-width:500px)': {\n            fontSize: '1rem',\n          },\n        });\n      });\n    });\n\n    describe('when no breakpoints are provided', () => {\n      it('should use the default sm, md and lg breakpoints', () => {\n        const result = responsiveProperty({ cssProperty: 'fontSize', min: 1, max: 3 });\n\n        expect(result).to.deep.equal({\n          fontSize: '1rem',\n          '@media (min-width:600px)': { fontSize: '2rem' },\n          '@media (min-width:900px)': { fontSize: '2.5rem' },\n          '@media (min-width:1200px)': { fontSize: '3rem' },\n        });\n      });\n    });"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/styles/cssUtils.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/src/styles/responsiveFontSizes.test.js",
 "old": "      '@media (min-width:600px)': { fontSize: '4.6719rem' },",
 "new": "      '@media (min-width:600px)': { fontSize: '4.75rem' },"
}
~~~

**Result 19**

~~~
Edited packages/material-ui/src/styles/responsiveFontSizes.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/styles/responsiveFontSizes.test.js",
 "old": "min-width:960px",
 "new": "min-width:900px",
 "replace_all": true
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/styles/responsiveFontSizes.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui/src/styles/responsiveFontSizes.test.js",
 "old": "min-width:1280px",
 "new": "min-width:1200px",
 "replace_all": true
}
~~~

**Result 21**

~~~
Edited packages/material-ui/src/styles/responsiveFontSizes.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui/src/Stack/Stack.test.js",
 "old": "min-width:960px",
 "new": "min-width:900px",
 "replace_all": true
}
~~~

**Result 22**

~~~
Edited packages/material-ui/src/Stack/Stack.test.js (4 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui/src/Stack/Stack.test.js",
 "old": "min-width:1280px",
 "new": "min-width:1200px",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited packages/material-ui/src/Stack/Stack.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
This helps: the project's own `BrandingRoot` theme already uses 600/900/1200 (with xl at 1500), which supports the rounded set. Next I'll confirm the tests fail for the right reason.
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui-system/src/createTheme/createBreakpoints.test.js packages/material-ui-system/src/breakpoints.test.js packages/material-ui/src/styles/cssUtils.test.js packages/material-ui/src/styles/responsiveFontSizes.test.js packages/material-ui/src/Stack/Stack.test.js 2>&1 | grep -vE '^\\s+at ' | tail -150 | cut -c1-160",
 "timeout_s": 300
}
~~~

**Result 24**

~~~
exit code 124 (went idle without ending and was stopped), 80.6s
         }
         "fontSize": "1rem"
       }


  11) responsiveFontSizes
       should support unitless line height:

      AssertionError: expected { Object (fontFamily, fontSize, ...) } to deeply equal { Object (fontFamily, fontSize, ...) }
      + expected - actual

       {
      -  "@media (min-width:1280px)": {
      +  "@media (min-width:1200px)": {
           "fontSize": "6rem"
         }
         "@media (min-width:600px)": {
           "fontSize": "4.75rem"
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "fontSize": "5.5rem"
         }
         "fontFamily": "\"Roboto\", \"Helvetica\", \"Arial\", sans-serif"
         "fontSize": "3.5rem"


  12) responsiveFontSizes
       should disable vertical alignment:

      AssertionError: expected { Object (fontFamily, fontSize, ...) } to deeply equal { Object (fontFamily, fontSize, ...) }
      + expected - actual

       {
      -  "@media (min-width:1280px)": {
      +  "@media (min-width:1200px)": {
           "fontSize": "6rem"
         }
         "@media (min-width:600px)": {
      -    "fontSize": "4.6719rem"
      +    "fontSize": "4.75rem"
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "fontSize": "5.375rem"
         }
         "fontFamily": "\"Roboto\", \"Helvetica\", \"Arial\", sans-serif"
         "fontSize": "3.5rem"


  13) <Stack />
       should handle breakpoints with a missing key:

      AssertionError: expected { Object (display, @media (min-width:0px), ...) } to deeply equal { Object (@media (min-width:0px), @media (min-width:600px), ...
      + expected - actual

             "marginLeft": "16px"
           }
           "flexDirection": "row"
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginLeft": "32px"
           }


  14) <Stack />
       should handle direction with multiple keys and spacing with one:

      AssertionError: expected { Object (display, @media (min-width:600px), ...) } to deeply equal { Object (@media (min-width:600px), @media (min-width:900px),
      + expected - actual

             "marginTop": "16px"
           }
           "flexDirection": "column"
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginLeft": "16px"
           }


  15) <Stack />
       should handle spacing with multiple keys and direction with one:

      AssertionError: expected { Object (display, flexDirection, ...) } to deeply equal { Object (@media (min-width:600px), @media (min-width:900px), ...) }
      + expected - actual

             "margin": 0
             "marginTop": "16px"
           }
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginTop": "32px"
           }


  16) <Stack />
       should handle spacing with multiple keys and null values:

      AssertionError: expected { Object (display, flexDirection, ...) } to deeply equal { Object (@media (min-width:600px), @media (min-width:900px), ...) }
      + expected - actual

       {
      -  "@media (min-width:1280px)": {
      +  "@media (min-width:1200px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginTop": "32px"
           }
--
             "margin": 0
             "marginTop": "16px"
           }
         }
      -  "@media (min-width:960px)": {
      +  "@media (min-width:900px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginTop": "0px"
           }


  17) <Stack />
       should respect the theme breakpoints order:

      AssertionError: expected { Object (display, @media (min-width:0px), ...) } to deeply equal { Object (@media (min-width:0px), @media (min-width:1200px), ..
      + expected - actual

             "marginTop": "8px"
           }
           "flexDirection": "column"
         }
      -  "@media (min-width:1280px)": {
      +  "@media (min-width:1200px)": {
           "& > :not(style) + :not(style)": {
             "margin": 0
             "marginTop": "16px"
           }





[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The tests fail for the expected reason. Now the source and the English docs (translations are synced from Crowdin).
~~~

#### 25. edit

~~~
{
 "path": "packages/material-ui-system/src/createTheme/createBreakpoints.js",
 "old": "      xs: 0,\n      sm: 600,\n      md: 960,\n      lg: 1280,\n      xl: 1920,",
 "new": "      xs: 0, // phone\n      sm: 600, // tablet\n      md: 900, // small laptop\n      lg: 1200, // desktop\n      xl: 1536, // large screen"
}
~~~

**Result 25**

~~~
Edited packages/material-ui-system/src/createTheme/createBreakpoints.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "packages/material-ui-system/src/breakpoints.js",
 "old": "  xs: 0,\n  sm: 600,\n  md: 960,\n  lg: 1280,\n  xl: 1920,",
 "new": "  xs: 0, // phone\n  sm: 600, // tablet\n  md: 900, // small laptop\n  lg: 1200, // desktop\n  xl: 1536, // large screen"
}
~~~

**Result 26**

~~~
Edited packages/material-ui-system/src/breakpoints.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "packages/material-ui/src/styles/cssUtils.js",
 "old": "[600, 960, 1280]",
 "new": "[600, 900, 1200]"
}
~~~

**Result 27**

~~~
Edited packages/material-ui/src/styles/cssUtils.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "docs/src/modules/components/AppContainer.js",
 "old": "      // 120ch ≈ 960px (theme.breakpoints.values.md) using 16px Roboto",
 "new": "      // 120ch ≈ 960px using 16px Roboto"
}
~~~

**Result 28**

~~~
Edited docs/src/modules/components/AppContainer.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "docs/src/pages/customization/breakpoints/breakpoints.md",
 "old": "- **md,** medium: 960px\n- **lg,** large: 1280px\n- **xl,** extra-large: 1920px",
 "new": "- **md,** medium: 900px\n- **lg,** large: 1200px\n- **xl,** extra-large: 1536px"
}
~~~

**Result 29**

~~~
Edited docs/src/pages/customization/breakpoints/breakpoints.md (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "docs/src/pages/customization/breakpoints/breakpoints.md",
 "old": "      md: 960,\n      lg: 1280,\n      xl: 1920,",
 "new": "      md: 900,\n      lg: 1200,\n      xl: 1536,"
}
~~~

**Result 30**

~~~
Edited docs/src/pages/customization/breakpoints/breakpoints.md (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "docs/src/pages/customization/breakpoints/breakpoints.md",
 "old": "[960px, 1280px)",
 "new": "[900px, 1200px)"
}
~~~

**Result 31**

~~~
Edited docs/src/pages/customization/breakpoints/breakpoints.md (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "docs/src/pages/customization/breakpoints/breakpoints.md",
 "old": "960px",
 "new": "900px",
 "replace_all": true
}
~~~

**Result 32**

~~~
Edited docs/src/pages/customization/breakpoints/breakpoints.md (3 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "docs/src/pages/guides/migration-v4/migration-v4.md",
 "old": "- Breakpoints are now treated as values instead of [ranges]",
 "new": "- The default breakpoint values were changed to better match common screen sizes and the updated Material Design guidelines.\n  They affect every responsive style that relies on the default theme, including the `maxWidth` of the `Container` and `Dialog` components.\n\n  ```diff\n   {\n     xs: 0,\n     sm: 600,\n  -  md: 960,\n  +  md: 900,\n  -  lg: 1280,\n  +  lg: 1200,\n  -  xl: 1920,\n  +  xl: 1536,\n   }\n  ```\n\n  If you prefer the old breakpoint values, use the snippet below:\n\n  ```js\n  import { createTheme } from '@material-ui/core/styles';\n\n  const theme = createTheme({\n    breakpoints: {\n      values: {\n        xs: 0,\n        sm: 600,\n        md: 960,\n        lg: 1280,\n        xl: 1920,\n      },\n    },\n  });\n  ```\n\n- Breakpoints are now treated as values instead of [ranges]"
}
~~~

**Result 33**

~~~
Edited docs/src/pages/guides/migration-v4/migration-v4.md (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "docs/src/pages/guides/migration-v4/migration-v4.md",
 "old": "  +theme.breakpoints.down('md') // '@media (max-width:959.95px)' - [0, md)",
 "new": "  +theme.breakpoints.down('md') // '@media (max-width:899.95px)' - [0, md)"
}
~~~

**Result 34**

~~~
Edited docs/src/pages/guides/migration-v4/migration-v4.md (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "docs/src/pages/guides/migration-v4/migration-v4.md",
 "old": "  +theme.breakpoints.between('sm', 'lg') // '@media (min-width:600px) and (max-width:1279.95px)' - [0, lg)",
 "new": "  +theme.breakpoints.between('sm', 'lg') // '@media (min-width:600px) and (max-width:1199.95px)' - [sm, lg)"
}
~~~

**Result 35**

~~~
Edited docs/src/pages/guides/migration-v4/migration-v4.md (1 replacement(s)).
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit --reporter dot 'packages/material-ui-system/**/*.test.{js,ts,tsx}' 'packages/material-ui/src/**/*.test.{js,ts,tsx}' 'packages/material-ui-styles/**/*.test.{js,ts,tsx}' 'packages/material-ui-lab/src/**/*.test.{js,ts,tsx}' 2>&1 | grep -A150 'passing' | cut -c1-180 | head -120",
 "timeout_s": 900
}
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; F=$(git diff --name-only | grep -E '\\.(js|md)$'); npx prettier --check $F; npx eslint $(echo \"$F\" | grep js$); (cd packages/material-ui-system && timeout 250 yarn -s typescript | tail -5); git diff --stat; grep -nE '960|1280|1920' docs/src/pages/customization/breakpoints/breakpoints.md",
 "timeout_s": 600
}
~~~

**Result 36**

~~~
exit code 0, 126.8s
  3311 passing (2m)
  380 pending
  2 failing

  1) <BottomNavigationAction />
       touch functionality
         should fire onClick on touch tap:
     TypeError: Failed to execute 'dispatchEvent' on 'EventTarget': parameter 1 is not of type 'Event'.
      at Object.exports.convert (node_modules/jsdom/lib/jsdom/living/generated/Event.js:22:9)
      at HTMLButtonElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:228:24)
      at /testbed/packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:150:16
      at callTimer (node_modules/@sinonjs/fake-timers/src/fake-timers-src.js:497:24)
      at doTickInner (node_modules/@sinonjs/fake-timers/src/fake-timers-src.js:987:29)
      at doTick (node_modules/@sinonjs/fake-timers/src/fake-timers-src.js:1068:20)
      at Object.tick (node_modules/@sinonjs/fake-timers/src/fake-timers-src.js:1075:20)
      at Context.<anonymous> (packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js:133:13)
      at processImmediate (node:internal/timers:466:21)

  2) useAutocomplete
       should warn if the input is not binded:
     Recorded unexpected console.error calls:

  - Expected "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3994:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4056:31)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23151:9)
    at unstable_runWithPriority (/testbed/node_modules/scheduler/cjs/scheduler.development.js:468:12)
    at runWithPriority$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:11276:10)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22990:3)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22329:3)
    at scheduleUpdateOnFiber (/testbed/node_modules/react-dom/cjs/react-dom.development.js:21881:7)
    at updateContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25482:3)
    at /testbed/node_modules/react-dom/cjs/react-dom.development.js:26021:7
    at unbatchedUpdates (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22431:12)
    at legacyRenderSubtreeIntoContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26020:5)
    at Object.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26103:10)
    at /testbed/node_modules/@testing-library/react/dist/pure.js:101:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:97:26)
    at callback (/testbed/test/utils/createClientRender.tsx:272:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:271:38)
    at render (/testbed/test/utils/createClientRender.tsx:397:12)
    at callback (/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:258:7)
    at Proxy.matcher (/testbed/test/utils/initMatchers.ts:509:11)
    at Proxy.toErrorDev (/testbed/node_modules/chai/lib/chai/utils/addMethod.js:57:25)
    at Context.test (/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:263:8)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:366:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:680:10)
    at /testbed/node_modules/mocha/lib/runner.js:803:12
    at next (/testbed/node_modules/mocha/lib/runner.js:595:14)
    at /testbed/node_modules/mocha/lib/runner.js:605:7
    at next (/testbed/node_modules/mocha/lib/runner.js:488:14)
    at cbHookRun (/testbed/node_modules/mocha/lib/runner.js:553:7)
    at done (/testbed/node_modules/mocha/lib/runnable.js:310:5)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:389:7)
    at Hook.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at next (/testbed/node_modules/mocha/lib/runner.js:512:10)
    at Immediate._onImmediate (/testbed/node_modules/mocha/lib/runner.js:573:5)
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'removeAttribute')
    at /testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:286:24
    at setHighlightedIndex (/testbed/packages/material-ui-utils/src/useEventCallback.ts:18:23)
    at /testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:400:7
    at changeHighlightedIndex (/testbed/packages/material-ui-utils/src/useEventCallback.ts:18:23)
    at syncHighlightedIndex (/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:430:7)
    at /testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:493:5
    at /testbed/packages/material-ui-utils/src/useEventCallback.ts:18:23
    at commitAttachRef (/testbed/node_modules/react-dom/cjs/react-dom.development.js:20875:7)
    at commitLayoutEffects (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23431:9)
    at HTMLUnknownElement.callCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3945:14)
    at HTMLUnknownElement.callTheUserObjectsOperation (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventListener.js:26:30)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:338:25)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3994:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4056:31)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23151:9)
    at unstable_runWithPriority (/testbed/node_modules/scheduler/cjs/scheduler.development.js:468:12)
    at runWithPriority$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:11276:10)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22990:3)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22329:3)
    at scheduleUpdateOnFiber (/testbed/node_modules/react-dom/cjs/react-dom.development.js:21881:7)
    at updateContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25482:3)
    at /testbed/node_modules/react-dom/cjs/react-dom.development.js:26021:7
    at unbatchedUpdates (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22431:12)
    at legacyRenderSubtreeIntoContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26020:5)
    at Object.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26103:10)
    at /testbed/node_modules/@testing-library/react/dist/pure.js:101:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:97:26)
    at callback (/testbed/test/utils/createClientRender.tsx:272:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:271:38)
    at render (/testbed/test/utils/createClientRender.tsx:397:12)
    at callback (/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:258:7)
    at Proxy.matcher (/testbed/test/utils/initMatchers.ts:509:11)
    at Proxy.toErrorDev (/testbed/node_modules/chai/lib/chai/utils/addMethod.js:57:25)
    at Context.test (/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:263:8)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:366:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:680:10)
    at /testbed/node_modules/mocha/lib/runner.js:803:12
    at next (/testbed/node_modules/mocha/lib/runner.js:595:14)
    at /testbed/node_modules/mocha/lib/runner.js:605:7
    at next (/testbed/node_modules/mocha/lib/runner.js:488:14)
    at cbHookRun (/testbed/node_modules/mocha/lib/runner.js:553:7)
    at done (/testbed/node_modules/mocha/lib/runnable.js:310:5)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:389:7)
    at Hook.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)

~~~

**Result 37**

~~~
exit code 0, 39.8s
Checking formatting...
All matched files use Prettier code style!
warning You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
 docs/src/modules/components/AppContainer.js        |     2 +-
 .../pages/customization/breakpoints/breakpoints.md |    20 +-
 docs/src/pages/guides/migration-v4/migration-v4.md |    38 +-
 package.json                                       |     9 +-
 packages/material-ui-system/src/breakpoints.js     |    10 +-
 .../material-ui-system/src/breakpoints.test.js     |    15 +
 .../src/createTheme/createBreakpoints.js           |    10 +-
 .../src/createTheme/createBreakpoints.test.js      |    18 +-
 packages/material-ui/src/Stack/Stack.test.js       |    12 +-
 packages/material-ui/src/styles/cssUtils.js        |     2 +-
 packages/material-ui/src/styles/cssUtils.test.js   |    13 +
 .../src/styles/responsiveFontSizes.test.js         |    10 +-
 yarn.lock                                          | 31187 ++++++++++---------
 13 files changed, 16463 insertions(+), 14883 deletions(-)
97:      desktop: 1280,

~~~

**Assistant**

~~~
All the breakpoint tests pass. Two failures look unrelated to this change, so I'll check them against an untouched copy of HEAD.
~~~

#### 38. bash

~~~
{
 "command": "mkdir /tmp/base && cd /testbed && git archive HEAD -- . ':!docs/public' ':!packages/material-ui-icons' | tar -x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && grep -n 'md:' packages/material-ui-system/src/createTheme/createBreakpoints.js && NODE_ENV=test npx mocha --exit --reporter dot packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js 2>&1 | grep -A60 passing | grep -v '^ *at ' | cut -c1-160 | head -20; rm -rf /tmp/base",
 "timeout_s": 200
}
~~~

**Result 38**

~~~
exit code 0, 7.5s
13:      md: 960,

~~~

#### 39. bash

~~~
{
 "command": "mkdir /tmp/base && cd /testbed && git archive HEAD -- . ':!docs/public' | tar -x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && NODE_ENV=test npx mocha --exit --reporter dot packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js 2>&1 | grep -v '^ *at ' | cut -c1-160 | head -30; rm -rf /tmp/base",
 "timeout_s": 200
}
~~~

**Result 39**

~~~
exit code 0, 9.1s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default

Error: /tmp/base/packages/material-ui-utils/src/capitalize.js: ../macros/MuiError.macro: ENOENT: no such file or directory, open '/tmp/base/docs/public/static/e

~~~

#### 40. bash

~~~
{
 "command": "mkdir /tmp/base && cd /testbed && git archive HEAD | tar -x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && NODE_ENV=test npx mocha --exit --reporter dot packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js 2>&1 | grep -v '^ *at ' | cut -c1-160 | grep -A14 -E 'passing|Error:' | head -40; rm -rf /tmp/base; cd /testbed; git status --short",
 "timeout_s": 200
}
~~~

**Result 40**

~~~
exit code 0, 12.4s
  25 passing (560ms)
  3 pending
  2 failing

  1) <BottomNavigationAction />
       touch functionality
         should fire onClick on touch tap:
     TypeError: Failed to execute 'dispatchEvent' on 'EventTarget': parameter 1 is not of type 'Event'.

  2) useAutocomplete
       should warn if the input is not binded:
     Recorded unexpected console.error calls:

  - Expected "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
to include
"Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]"

-  Expected "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
to include
"Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]"
  AssertionError: Recorded unexpected console.error calls:

    - Expected "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
  to include
  "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]"

  -  Expected "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
  to include
  "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]"



 M docs/src/modules/components/AppContainer.js
 M docs/src/pages/customization/breakpoints/breakpoints.md
 M docs/src/pages/guides/migration-v4/migration-v4.md
 M package.json
 M packages/material-ui-system/src/breakpoints.js
 M packages/material-ui-system/src/breakpoints.test.js
 M packages/material-ui-system/src/createTheme/createBreakpoints.js
 M packages/material-ui-system/src/createTheme/createBreakpoints.test.js
 M packages/material-ui/src/Stack/Stack.test.js
 M packages/material-ui/src/styles/cssUtils.js
 M packages/material-ui/src/styles/cssUtils.test.js
 M packages/material-ui/src/styles/responsiveFontSizes.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The default breakpoints are now xs 0, sm 600, **md 900, lg 1200, xl 1536** (previously 960 / 1280 / 1920). The one thing to check is the choice of numbers.

**Why these numbers:** the issue's own list (1024 / 1440 / 1920) is superseded by its edit, which only links to the updated Material page. I had no network to open it. From memory, its literal values are 600 / 905 / 1240 / 1440. I used the rounded set that, also from memory, MUI v5 released. The repo partly supports this: the docs call the scale a "simplified" version of the spec, and the `BrandingRoot` theme already uses 600 / 900 / 1200. If you want the literal spec values, change the three source files below, plus the tests and docs that quote them.

**Source:** the defaults were hard-coded in three places, and all now agree:
- `createBreakpoints.js` in `material-ui-system`, which sets the theme defaults.
- `breakpoints.js` in `material-ui-system`, the fallback used when there is no theme.
- `cssUtils.js` in `material-ui`, the default for `responsiveProperty`.

No public types changed, because the `.d.ts` files don't contain the values.

**Docs:** I updated the breakpoints page and a code comment. The v4 migration guide now lists this as a breaking change, with a snippet to restore the old values. It affects anything using the default theme, including `Container` and `Dialog` max widths. I left the translated pages alone, since they are synced separately.

**Tests:**
- I updated the expected values in the breakpoint, `Stack` and responsive font size tests. I also added cases for the full default set, the no-theme fallback and the `responsiveProperty` default.
- **Existing tests with the old values:** those that hard-code 960 / 1280 / 1920 as defaults will fail against this patch unless they are updated too.
- **Results:** the system, core, styles and lab tests gave 3311 passes and 2 failures (`BottomNavigationAction` and `useAutocomplete`). Both also fail on the original code.
- **Lint and types:** Prettier and ESLint are clean. The `material-ui-system` type check still reports errors; the ones I saw (the last five lines of output) are all in third-party type packages under `node_modules`. I didn't type-check `material-ui`.
~~~

Session completed.
