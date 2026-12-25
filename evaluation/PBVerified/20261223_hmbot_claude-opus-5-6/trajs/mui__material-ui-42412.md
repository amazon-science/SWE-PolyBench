# mui__material-ui-42412

Local evaluation result: resolved.

Submitted patch SHA-256: `d70f0ff04124f3d487465ce5dc1aedbdc59ffa71b368329242be6b8a3abeb604`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd packages/mui-material/src/styles; cat responsiveFontSizes.js responsiveFontSizes.d.ts responsiveFontSizes.test.js cssUtils.js createTypography.js; ls; git log --oneline -5 -- responsiveFontSizes.js; git status --short | head
~~~

#### 2. bash

~~~
grep -rln "responsiveFontSizes" --include=* packages docs/data docs/src docs/pages 2>/dev/null | grep -v node_modules | grep -v -- '-[a-z][a-z].md' | head -30; grep -n '"test\|"typescript\|"t"' package.json packages/mui-material/package.json; grep -rn "typography\[\|theme.typography)" packages/*/src --include=*.js --include=*.ts --include=*.tsx | grep -v test | head -30
~~~

**Result 1**

~~~
exit code 0, 3.7s
import MuiError from '@mui/internal-babel-macros/MuiError.macro';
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

  // Convert between CSS lengths e.g. em->px or px->rem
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
        'MUI: Unsupported non-unitless line height with grid alignment.\n' +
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
import { Breakpoint } from '@mui/system';
import { Typography } from './createTypography';
import { Theme } from './createTheme';

export interface ResponsiveFontSizesOptions {
  breakpoints?: Breakpoint[];
  disableAlign?: boolean;
  factor?: number;
  variants?: Array<keyof Typography>;
}

export default function responsiveFontSizes(
  theme: Theme,
  options?: ResponsiveFontSizesOptions,
): Theme;
import { expect } from 'chai';
import { createTheme } from '@mui/material/styles';
import defaultTheme from './defaultTheme';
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
      [`@media (min-width:${defaultTheme.breakpoints.values.sm}px)`]: { fontSize: '4.75rem' },
      [`@media (min-width:${defaultTheme.breakpoints.values.md}px)`]: { fontSize: '5.5rem' },
      [`@media (min-width:${defaultTheme.breakpoints.values.lg}px)`]: {
        fontSize: defaultVariant.fontSize,
      },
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
      [`@media (min-width:${defaultTheme.breakpoints.values.sm}px)`]: { fontSize: '4.75rem' },
      [`@media (min-width:${defaultTheme.breakpoints.values.md}px)`]: { fontSize: '5.375rem' },
      [`@media (min-width:${defaultTheme.breakpoints.values.lg}px)`]: {
        fontSize: defaultVariant.fontSize,
      },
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
        'MUI: Unsupported non-unitless line height with grid alignment.\n' +
          'Use unitless line heights instead.',
      );
    });
  });
});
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
  breakpoints = [600, 900, 1200],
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
import deepmerge from '@mui/utils/deepmerge';

function round(value) {
  return Math.round(value * 1e5) / 1e5;
}

const caseAllCaps = {
  textTransform: 'uppercase',
};
const defaultFontFamily = '"Roboto", "Helvetica", "Arial", sans-serif';

/**
 * @see @link{https://m2.material.io/design/typography/the-type-system.html}
 * @see @link{https://m2.material.io/design/typography/understanding-typography.html}
 */
export default function createTypography(palette, typography) {
  const {
    fontFamily = defaultFontFamily,
    // The default font size of the Material Specification.
    fontSize = 14, // px
    fontWeightLight = 300,
    fontWeightRegular = 400,
    fontWeightMedium = 500,
    fontWeightBold = 700,
    // Tell MUI what's the font-size on the html element.
    // 16px is the default font-size used by browsers.
    htmlFontSize = 16,
    // Apply the CSS properties to all the variants.
    allVariants,
    pxToRem: pxToRem2,
    ...other
  } = typeof typography === 'function' ? typography(palette) : typography;

  if (process.env.NODE_ENV !== 'production') {
    if (typeof fontSize !== 'number') {
      console.error('MUI: `fontSize` is required to be a number.');
    }

    if (typeof htmlFontSize !== 'number') {
      console.error('MUI: `htmlFontSize` is required to be a number.');
    }
  }

  const coef = fontSize / 14;
  const pxToRem = pxToRem2 || ((size) => `${(size / htmlFontSize) * coef}rem`);
  const buildVariant = (fontWeight, size, lineHeight, letterSpacing, casing) => ({
    fontFamily,
    fontWeight,
    fontSize: pxToRem(size),
    // Unitless following https://meyerweb.com/eric/thoughts/2006/02/08/unitless-line-heights/
    lineHeight,
    // The letter spacing was designed for the Roboto font-family. Using the same letter-spacing
    // across font-families can cause issues with the kerning.
    ...(fontFamily === defaultFontFamily
      ? { letterSpacing: `${round(letterSpacing / size)}em` }
      : {}),
    ...casing,
    ...allVariants,
  });

  const variants = {
    h1: buildVariant(fontWeightLight, 96, 1.167, -1.5),
    h2: buildVariant(fontWeightLight, 60, 1.2, -0.5),
    h3: buildVariant(fontWeightRegular, 48, 1.167, 0),
    h4: buildVariant(fontWeightRegular, 34, 1.235, 0.25),
    h5: buildVariant(fontWeightRegular, 24, 1.334, 0),
    h6: buildVariant(fontWeightMedium, 20, 1.6, 0.15),
    subtitle1: buildVariant(fontWeightRegular, 16, 1.75, 0.15),
    subtitle2: buildVariant(fontWeightMedium, 14, 1.57, 0.1),
    body1: buildVariant(fontWeightRegular, 16, 1.5, 0.15),
    body2: buildVariant(fontWeightRegular, 14, 1.43, 0.15),
    button: buildVariant(fontWeightMedium, 14, 1.75, 0.4, caseAllCaps),
    caption: buildVariant(fontWeightRegular, 12, 1.66, 0.4),
    overline: buildVariant(fontWeightRegular, 12, 2.66, 1, caseAllCaps),
    // TODO v6: Remove handling of 'inherit' variant from the theme as it is already handled in Material UI's Typography component. Also, remember to remove the associated types.
    inherit: {
      fontFamily: 'inherit',
      fontWeight: 'inherit',
      fontSize: 'inherit',
      lineHeight: 'inherit',
      letterSpacing: 'inherit',
    },
  };

  return deepmerge(
    {
      htmlFontSize,
      pxToRem,
      fontFamily,
      fontSize,
      fontWeightLight,
      fontWeightRegular,
      fontWeightMedium,
      fontWeightBold,
      ...variants,
    },
    other,
    {
      clone: false, // No need to clone deep
    },
  );
}
CssVarsProvider.spec.tsx
CssVarsProvider.test.js
CssVarsProvider.tsx
ThemeProvider.d.ts
ThemeProvider.js
ThemeProvider.test.tsx
adaptV4Theme.d.ts
adaptV4Theme.js
adaptV4Theme.test.js
components.d.ts
createGetSelector.ts
createMixins.d.ts
createMixins.js
createMixins.spec.ts
createMixins.test.js
createMuiStrictModeTheme.js
createPalette.d.ts
createPalette.js
createPalette.spec.ts
createPalette.test.js
createStyles.d.ts
createStyles.js
createTheme.d.ts
createTheme.js
createTheme.spec.ts
createTheme.test.js
createTransitions.d.ts
createTransitions.js
createTransitions.test.js
createTypography.d.ts
createTypography.js
createTypography.spec.ts
createTypography.test.js
cssUtils.d.ts
cssUtils.js
cssUtils.test.js
defaultTheme.js
excludeVariablesFromRoot.test.ts
excludeVariablesFromRoot.ts
experimental_extendTheme.d.ts
experimental_extendTheme.js
experimental_extendTheme.spec.ts
experimental_extendTheme.test.js
getOverlayAlpha.ts
identifier.ts
index.d.ts
index.js
index.spec.ts
makeStyles.d.ts
makeStyles.js
overrides.d.ts
props.d.ts
responsiveFontSizes.d.ts
responsiveFontSizes.js
responsiveFontSizes.test.js
rootShouldForwardProp.ts
shadows.d.ts
shadows.js
shouldSkipGeneratingVar.ts
slotShouldForwardProp.ts
styled.d.ts
styled.js
styled.spec.tsx
styled.test.js
useTheme.d.ts
useTheme.js
useThemeProps.d.ts
useThemeProps.js
useThemeProps.spec.ts
variants.d.ts
withStyles.d.ts
withStyles.js
withTheme.d.ts
withTheme.js
zIndex.d.ts
zIndex.js
d16c76e41d [code-infra] Prepare babel macros package for publishing to npm (#41178)
08511a9bde [code-infra] Extract Babel macro from mui-utils (#40262)
fdda0411f5 [docs] CSS acronym capitalization (#29931)
b9576c5268 [core] Replace Material-UI with MUI (#28243)
49b3469442 [core] Rename directories to match the new package names (#28185)
 M ../../../../package.json
 M ../../../../pnpm-lock.yaml
?? ../../../../custom-reporter.js

~~~

**Result 2**

~~~
exit code 0, 0.6s
packages/mui-material/src/styles/index.d.ts
packages/mui-material/src/styles/index.js
packages/mui-material/src/styles/responsiveFontSizes.js
packages/mui-material/src/styles/responsiveFontSizes.test.js
packages/mui-material/src/styles/responsiveFontSizes.d.ts
packages/mui-material/test/typescript/moduleAugmentation/reponsiveFontSizes.tsconfig.json
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts
packages/markdown/prepareMarkdown.test.js
docs/data/material/customization/typography/typography.md
docs/data/material/customization/typography/ResponsiveFontSizes.js
docs/data/material/customization/typography/ResponsiveFontSizes.tsx
docs/data/material/customization/typography/ResponsiveFontSizesChart.js
docs/data/material/customization/theming/theming.md
docs/pages/blog/april-2019-update.md
package.json:54:    "test": "node scripts/test.mjs",
package.json:56:    "test:extended": "pnpm eslint && pnpm typescript && pnpm test:coverage",
package.json:57:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}'",
package.json:58:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}'",
package.json:59:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}'",
package.json:60:    "test:e2e": "cross-env NODE_ENV=production pnpm test:e2e:build && concurrently --success first --kill-others \"pnpm test:e2e:run\" \"pnpm test:e2e:server\"",
package.json:61:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
package.json:62:    "test:e2e:dev": "concurrently \"pnpm test:e2e:build --watch\" \"pnpm test:e2e:server\"",
package.json:63:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
package.json:64:    "test:e2e:server": "serve test/e2e -p 5001",
package.json:65:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:66:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:67:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:68:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
package.json:69:    "test:regressions": "cross-env NODE_ENV=production pnpm test:regressions:build && concurrently --success first --kill-others \"pnpm test:regressions:run\" \"pnpm test:regressions:server\"",
package.json:70:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
package.json:71:    "test:regressions:dev": "concurrently \"pnpm test:regressions:build --watch\" \"pnpm test:regressions:server\"",
package.json:72:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
package.json:73:    "test:regressions:server": "serve test/regressions -p 5001",
package.json:74:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}'",
package.json:75:    "test:argos": "node ./scripts/pushArgos.mjs",
package.json:76:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:77:    "typescript:ci": "lerna run --concurrency 3 --no-bail --no-sort typescript",
package.json:187:    "typescript": "^5.3.3",
packages/mui-material/package.json:38:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-material/**/*.test.{js,ts,tsx}'",
packages/mui-material/package.json:39:    "typescript": "tsc -p tsconfig.json",
packages/mui-material/package.json:40:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"
packages/mui-joy/src/Avatar/Avatar.tsx:41:  ...theme.typography[`title-${ownerState.size!}`],
packages/mui-joy/src/Sheet/Sheet.tsx:74:      ...theme.typography['body-md'],
packages/mui-joy/src/AspectRatio/AspectRatio.tsx:86:  ...theme.typography['body-md'],
packages/mui-joy/src/Alert/Alert.tsx:77:      ...theme.typography[`body-${({ sm: 'xs', md: 'sm', lg: 'md' } as const)[ownerState.size!]}`],
packages/mui-joy/src/Chip/Chip.tsx:99:      ...theme.typography[`body-${({ sm: 'xs', md: 'sm', lg: 'md' } as const)[ownerState.size!]}`],
packages/mui-joy/src/Box/Box.spec.tsx:8:      ...theme.typography['body-md'],
packages/mui-joy/src/List/List.tsx:118:      ...theme.typography[`body-${ownerState.size!}`],
packages/mui-joy/src/ListSubheader/ListSubheader.tsx:42:  ...theme.typography['body-xs'],
packages/mui-joy/src/Stepper/Stepper.tsx:45:          ...theme.typography['title-sm'],
packages/mui-joy/src/Stepper/Stepper.tsx:55:          ...theme.typography['title-md'],
packages/mui-joy/src/Stepper/Stepper.tsx:65:          ...theme.typography['title-lg'],
packages/mui-joy/src/Skeleton/Skeleton.tsx:164:            ...theme.typography[ownerState.level!],
packages/mui-joy/src/Skeleton/Skeleton.tsx:179:            ...theme.typography[ownerState.level!],
packages/mui-joy/src/Skeleton/Skeleton.tsx:188:            ...theme.typography[ownerState.level || defaultLevel],
packages/mui-joy/src/Skeleton/Skeleton.tsx:190:              theme.typography[ownerState.level || defaultLevel]?.lineHeight || 1
packages/mui-joy/src/Skeleton/Skeleton.tsx:193:              theme.typography[ownerState.level || defaultLevel]?.lineHeight || 1
packages/mui-joy/src/Skeleton/Skeleton.tsx:197:              ...theme.typography[ownerState.level || defaultLevel],
packages/mui-joy/src/Skeleton/Skeleton.tsx:208:                theme.typography[ownerState.level || defaultLevel]?.lineHeight || 1
packages/mui-joy/src/Skeleton/Skeleton.tsx:210:              ...theme.typography[ownerState.level || defaultLevel],
packages/mui-joy/src/Skeleton/Skeleton.tsx:223:            ...theme.typography[ownerState.level!],
packages/mui-joy/src/Skeleton/Skeleton.tsx:255:            ...theme.typography[ownerState.level!],
packages/mui-joy/src/Link/Link.tsx:79:      ...(ownerState.level && ownerState.level !== 'inherit' && theme.typography[ownerState.level]),
packages/mui-joy/src/Table/Table.tsx:139:      ...theme.typography[`body-${({ sm: 'xs', md: 'sm', lg: 'md' } as const)[ownerState.size!]}`],
packages/mui-joy/src/DialogTitle/DialogTitle.tsx:36:    ownerState.level !== 'inherit' ? theme.typography[ownerState.level!]?.lineHeight : '1';
packages/mui-joy/src/DialogTitle/DialogTitle.tsx:45:    ...(ownerState.level && ownerState.level !== 'inherit' && theme.typography[ownerState.level]),
packages/mui-joy/src/Badge/Badge.tsx:105:    theme.typography[`body-${({ sm: 'xs', md: 'sm', lg: 'md' } as const)[ownerState.size!]}`];
packages/mui-joy/src/TabPanel/TabPanel.tsx:43:  ...theme.typography[`body-${ownerState.size!}`],
packages/mui-joy/src/styles/styled.spec.tsx:13:  ...theme.typography['body-md'],
packages/mui-joy/src/styles/styled.spec.tsx:21:  theme.typography['body-md'],
packages/mui-joy/src/Typography/Typography.tsx:84:    ownerState.level !== 'inherit' ? theme.typography[ownerState.level!]?.lineHeight : '1';

~~~

#### 3. bash

~~~
cat packages/mui-material/test/typescript/moduleAugmentation/{responsiveFontSizes.spec.ts,reponsiveFontSizes.tsconfig.json}; cat packages/mui-material/src/styles/createTypography.d.ts; grep -n -i -B3 -A45 "disable\|responsive" docs/data/material/customization/typography/typography.md | sed -n 1,260p; grep -n "undefined" packages/mui-material/src/styles/create{Typography,Theme}.{test.js,spec.ts}; grep -rn "h[1-6]: undefined\|poster" packages/mui-material/{src,test} docs/data/material/customization| head -20
~~~

**Result 3**

~~~
exit code 0, 0.3s
import { createTheme, responsiveFontSizes } from '@mui/material/styles';

declare module '@mui/material/styles' {
  interface TypographyVariants {
    poster: React.CSSProperties;
  }

  // allow configuration using `createTheme`
  interface TypographyVariantsOptions {
    poster?: React.CSSProperties;
  }
}

// Update the Typography's variant prop options. Also needed for custom variants options in responsiveFontSizes.
declare module '@mui/material/Typography' {
  interface TypographyPropsVariantOverrides {
    poster: true;
  }
}

let theme = createTheme({
  typography: {
    poster: {
      fontSize: '2rem',
      lineHeight: 1,
    },
    h3: {
      fontSize: '2em',
    },
  },
});
theme = responsiveFontSizes(theme, {
  // custom variants
  variants: ['poster'],
});
{
  "extends": "../../../../../tsconfig.json",
  "files": ["responsiveFontSizes.spec.ts"]
}
import * as React from 'react';
import * as CSS from 'csstype';
import { Palette } from './createPalette';

export type Variant =
  | 'h1'
  | 'h2'
  | 'h3'
  | 'h4'
  | 'h5'
  | 'h6'
  | 'subtitle1'
  | 'subtitle2'
  | 'body1'
  | 'body2'
  | 'caption'
  | 'button'
  | 'overline';

export interface FontStyle {
  fontFamily: React.CSSProperties['fontFamily'];
  fontSize: number;
  fontWeightLight: React.CSSProperties['fontWeight'];
  fontWeightRegular: React.CSSProperties['fontWeight'];
  fontWeightMedium: React.CSSProperties['fontWeight'];
  fontWeightBold: React.CSSProperties['fontWeight'];
  htmlFontSize: number;
}

export type NormalCssProperties = CSS.Properties<number | string>;
export type Fontface = CSS.AtRule.FontFace & { fallbacks?: CSS.AtRule.FontFace[] };

/**
 * Allows the user to augment the properties available
 */
export interface BaseCSSProperties extends NormalCssProperties {
  '@font-face'?: Fontface | Fontface[];
}

export interface CSSProperties extends BaseCSSProperties {
  // Allow pseudo selectors and media queries
  // `unknown` is used since TS does not allow assigning an interface without
  // an index signature to one with an index signature. This is to allow type safe
  // module augmentation.
  // Technically we want any key not typed in `BaseCSSProperties` to be of type
  // `CSSProperties` but this doesn't work. The index signature needs to cover
  // BaseCSSProperties as well. Usually you would use `BaseCSSProperties[keyof BaseCSSProperties]`
  // but this would not allow assigning React.CSSProperties to CSSProperties
  [k: string]: unknown | CSSProperties;
}

export interface FontStyleOptions extends Partial<FontStyle> {
  allVariants?: React.CSSProperties;
}

// TODO: which one should actually be allowed to be subject to module augmentation?
// current type vs interface decision is kept for historical reasons until we
// made a decision
export type TypographyStyle = CSSProperties;
export interface TypographyStyleOptions extends TypographyStyle {}

export interface TypographyUtils {
  pxToRem: (px: number) => string;
}

export interface Typography extends Record<Variant, TypographyStyle>, FontStyle, TypographyUtils {}

export interface TypographyOptions
  extends Partial<Record<Variant, TypographyStyleOptions> & FontStyleOptions> {}

export default function createTypography(
  palette: Palette,
  typography: TypographyOptions | ((palette: Palette) => TypographyOptions),
): Typography;
115-
116-<!-- https://latex.codecogs.com/svg.latex?\dpi{200}&space;\text{computed}&space;=&space;\text{specification}\cdot\frac{\text{typography.fontSize}}{14}\cdot\frac{\text{html&space;fontsize}}{\text{typography.htmlFontSize}} -->
117-
118:### Responsive font sizes
119-
120-The `theme.typography.*` [variant](#variants) properties map directly to the generated CSS.
121-You can use [media queries](/material-ui/customization/breakpoints/#api) inside them:
122-
123-```js
124-const theme = createTheme();
125-
126-theme.typography.h3 = {
127-  fontSize: '1.2rem',
128-  '@media (min-width:600px)': {
129-    fontSize: '1.5rem',
130-  },
131-  [theme.breakpoints.up('md')]: {
132-    fontSize: '2.4rem',
133-  },
134-};
135-```
136-
137:{{"demo": "CustomResponsiveFontSizes.js"}}
138-
139:To automate this setup, you can use the [`responsiveFontSizes()`](/material-ui/customization/theming/#responsivefontsizes-theme-options-theme) helper to make Typography font sizes in the theme responsive.
140-
141:{{"demo": "ResponsiveFontSizesChart.js", "hideToolbar": true}}
142-
143-You can see this in action in the example below. Adjust your browser's window size, and notice how the font size changes as the width crosses the different [breakpoints](/material-ui/customization/breakpoints/):
144-
145-```js
146:import { createTheme, responsiveFontSizes } from '@mui/material/styles';
147-
148-let theme = createTheme();
149:theme = responsiveFontSizes(theme);
150-```
151-
152:{{"demo": "ResponsiveFontSizes.js"}}
153-
154-### Fluid font sizes
155-
156-To be done: [#15251](https://github.com/mui/material-ui/issues/15251).
157-
158-### HTML font size
159-
160-You might want to change the `<html>` element default font size. For instance, when using the [10px simplification](https://www.sitepoint.com/understanding-and-using-rem-units-in-css/).
161-
162-:::warning
163-Changing the font size can harm accessibility ♿️. Most browsers agree on the default size of 16px, but the user can change it. For instance, someone with an impaired vision could set their browser's default font size to something larger.
164-:::
165-
166-The `theme.typography.htmlFontSize` property is provided for this use case,
167-which tells Material UI what the font-size on the `<html>` element is.
168-This is used to adjust the `rem` value so the calculated font-size always match the specification.
169-
170-```js
171-const theme = createTheme({
172-  typography: {
173-    // Tell Material UI what the font-size on the html element is.
174-    htmlFontSize: 10,
175-  },
176-});
177-```
178-
179-```css
180-html {
181-  font-size: 62.5%; /* 62.5% of 16px = 10px */
182-}
183-```
184-
185-You need to apply the above CSS on the HTML element of this page to see the below demo rendered correctly.
186-
187-{{"demo": "FontSizeTheme.js"}}
188-
189-## Variants
190-
191-The typography object comes with [13 variants](/material-ui/react-typography/#component) by default:
192-
193-- h1
194-- h2
195-- h3
196-- h4
197-- h5
--
226-
227-## Adding & disabling variants
228-
229:In addition to using the default typography variants, you can add custom ones, or disable any you don't need. Here is what you need to do:
230-
231-**Step 1. Update the theme's typography object**
232-
233-The code snippet below adds a custom variant to the theme called `poster`, and removes the default `h3` variant:
234-
235-```js
236-const theme = createTheme({
237-  typography: {
238-    poster: {
239-      fontSize: '4rem',
240-      color: 'red',
241-    },
242:    // Disable h3 variant
243-    h3: undefined,
244-  },
245-});
246-```
247-
248-**Step 2. (Optional) Set the default semantic element for your new variant**
249-
250-At this point, you can already use the new `poster` variant, which will render a `<span>` by default with your custom styles.
251-Sometimes you may want to default to a different HTML element for semantic purposes, or to replace the inline `<span>` with a block-level element for styling purposes.
252-
253-To do this, update the `variantMapping` prop of the `Typography` component globally, at the theme level:
254-
255-```js
256-const theme = createTheme({
257-  typography: {
258-    poster: {
259-      fontSize: 64,
260-      color: 'red',
261-    },
262:    // Disable h3 variant
263-    h3: undefined,
264-  },
265-  components: {
266-    MuiTypography: {
267-      defaultProps: {
268-        variantMapping: {
269-          // Map the new variant to render a <h1> by default
270-          poster: 'h1',
271-        },
272-      },
273-    },
274-  },
275-});
276-```
277-
278-**Step 3. Update the necessary typings (if you are using TypeScript)**
279-
280-:::info
281-If you aren't using TypeScript you should skip this step.
282-:::
283-
284-You need to make sure that the typings for the theme's `typography` variants and the `Typography`'s `variant` prop reflects the new set of variants.
285-
286-<!-- Tested with packages/mui-material/test/typescript/augmentation/typographyVariants.spec.ts -->
287-
288-```ts
289-declare module '@mui/material/styles' {
290-  interface TypographyVariants {
291-    poster: React.CSSProperties;
292-  }
293-
294-  // allow configuration using `createTheme`
295-  interface TypographyVariantsOptions {
296-    poster?: React.CSSProperties;
297-  }
298-}
299-
300-// Update the Typography's variant prop options
301-declare module '@mui/material/Typography' {
302-  interface TypographyPropsVariantOverrides {
303-    poster: true;
304-    h3: false;
305-  }
306-}
307-```
packages/mui-material/src/styles/createTypography.test.js:71:    expect(createTypography(palette, {}).h1.letterSpacing).not.to.equal(undefined);
packages/mui-material/src/styles/createTypography.test.js:73:      undefined,
packages/mui-material/src/styles/createTypography.spec.ts:9:        fontStyle: undefined,
packages/mui-material/src/styles/createTypography.spec.ts:26:    | undefined,
packages/mui-material/src/styles/createTheme.test.js:88:      expect(theme.transitions.duration.shorter).not.to.equal(undefined);
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts:5:    poster: React.CSSProperties;
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts:10:    poster?: React.CSSProperties;
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts:17:    poster: true;
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts:23:    poster: {
packages/mui-material/test/typescript/moduleAugmentation/responsiveFontSizes.spec.ts:34:  variants: ['poster'],
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:8:    poster: React.CSSProperties;
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:13:    poster?: React.CSSProperties;
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:20:    poster: true;
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:27:    poster: {
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:31:    h3: undefined,
packages/mui-material/test/typescript/moduleAugmentation/typographyVariants.spec.tsx:35:<Typography variant="poster">poster</Typography>;
docs/data/material/customization/typography/TypographyCustomVariant.tsx.preview:4:    <Typography variant="poster">poster</Typography>
docs/data/material/customization/typography/typography.md:233:The code snippet below adds a custom variant to the theme called `poster`, and removes the default `h3` variant:
docs/data/material/customization/typography/typography.md:238:    poster: {
docs/data/material/customization/typography/typography.md:243:    h3: undefined,
docs/data/material/customization/typography/typography.md:250:At this point, you can already use the new `poster` variant, which will render a `<span>` by default with your custom styles.
docs/data/material/customization/typography/typography.md:258:    poster: {
docs/data/material/customization/typography/typography.md:263:    h3: undefined,
docs/data/material/customization/typography/typography.md:270:          poster: 'h1',
docs/data/material/customization/typography/typography.md:291:    poster: React.CSSProperties;

~~~

**Assistant**

~~~
The docs give `h3: undefined` as the supported way to disable a variant, so I'm writing the tests from that before touching the source.
~~~

#### 4. edit

~~~
{
 "path": "packages/mui-material/src/styles/responsiveFontSizes.test.js",
 "old": "  describe('when requesting a responsive typography with non unitless line height and alignment', () => {",
 "new": "  describe('disabled variants', () => {\n    const allVariants = [\n      'h1',\n      'h2',\n      'h3',\n      'h4',\n      'h5',\n      'h6',\n      'subtitle1',\n      'subtitle2',\n      'body1',\n      'body2',\n      'caption',\n      'button',\n      'overline',\n    ];\n\n    allVariants.forEach((variant) => {\n      it(`should ignore ${variant} when it is disabled`, () => {\n        const theme = createTheme({ typography: { [variant]: undefined } });\n        const { typography } = responsiveFontSizes(theme);\n        const { typography: expected } = responsiveFontSizes(createTheme());\n\n        expect(typography[variant]).to.equal(undefined);\n        allVariants\n          .filter((other) => other !== variant)\n          .forEach((other) => {\n            expect(typography[other]).to.deep.equal(expected[other]);\n          });\n      });\n    });\n\n    it('should make custom variants responsive when all the default ones are disabled', () => {\n      const disabled = Object.fromEntries(allVariants.map((variant) => [variant, undefined]));\n      const theme = createTheme({\n        typography: { ...disabled, poster: { fontSize: '6rem', lineHeight: 1 } },\n      });\n      const { typography } = responsiveFontSizes(theme, { variants: [...allVariants, 'poster'] });\n\n      allVariants.forEach((variant) => {\n        expect(typography[variant]).to.equal(undefined);\n      });\n      expect(typography.poster).to.deep.equal({\n        fontSize: '3.5rem',\n        lineHeight: 1,\n        [`@media (min-width:${defaultTheme.breakpoints.values.sm}px)`]: { fontSize: '4.75rem' },\n        [`@media (min-width:${defaultTheme.breakpoints.values.md}px)`]: { fontSize: '5.5rem' },\n        [`@media (min-width:${defaultTheme.breakpoints.values.lg}px)`]: { fontSize: '6rem' },\n      });\n    });\n\n    it('should ignore disabled variants when alignment is disabled', () => {\n      const theme = createTheme({ typography: { h1: undefined } });\n      const { typography } = responsiveFontSizes(theme, { disableAlign: true });\n\n      expect(typography.h1).to.equal(undefined);\n    });\n  });\n\n  describe('when requesting a responsive typography with non unitless line height and alignment', () => {"
}
~~~

**Result 4**

~~~
Edited packages/mui-material/src/styles/responsiveFontSizes.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/mui-material/src/styles/responsiveFontSizes.test.js 2>&1 | tail -60",
 "timeout_s": 300
}
~~~

**Result 5**

~~~
exit code 0, 10.8s
         should ignore body2 when it is disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:82:51)
      at processImmediate (node:internal/timers:476:21)

  11) responsiveFontSizes
       disabled variants
         should ignore caption when it is disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:82:51)
      at processImmediate (node:internal/timers:476:21)

  12) responsiveFontSizes
       disabled variants
         should ignore button when it is disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:82:51)
      at processImmediate (node:internal/timers:476:21)

  13) responsiveFontSizes
       disabled variants
         should ignore overline when it is disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:82:51)
      at processImmediate (node:internal/timers:476:21)

  14) responsiveFontSizes
       disabled variants
         should make custom variants responsive when all the default ones are disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:99:49)
      at processImmediate (node:internal/timers:476:21)

  15) responsiveFontSizes
       disabled variants
         should ignore disabled variants when alignment is disabled:
     TypeError: Cannot read properties of undefined (reading 'fontSize')
      at forEach (packages/mui-material/src/styles/responsiveFontSizes.js:37:50)
      at Array.forEach (<anonymous>)
      at responsiveFontSizes (packages/mui-material/src/styles/responsiveFontSizes.js:35:12)
      at Context.<anonymous> (packages/mui-material/src/styles/responsiveFontSizes.test.js:115:49)
      at processImmediate (node:internal/timers:476:21)




~~~

**Assistant**

~~~
All of them fail with the crash from the issue. Now the fix.
~~~

#### 6. edit

~~~
{
 "path": "packages/mui-material/src/styles/responsiveFontSizes.js",
 "old": "    const style = typography[variant];\n",
 "new": "    const style = typography[variant];\n\n    // The variant is disabled, e.g. `createTheme({ typography: { h3: undefined } })`\n    if (!style) {\n      return;\n    }\n\n"
}
~~~

**Result 6**

~~~
Edited packages/mui-material/src/styles/responsiveFontSizes.js (1 replacement(s)).
~~~

#### 7. bash

~~~
{
 "command": "NODE_ENV=test npx mocha 'packages/mui-material/src/styles/*.test.{js,ts,tsx}' 2>&1 | tail -30; npx eslint packages/mui-material/src/styles/responsiveFontSizes*.js; npx prettier --check packages/mui-material/src/styles/responsiveFontSizes*; npx tsc -p packages/mui-material/test/typescript/moduleAugmentation/reponsiveFontSizes.tsconfig.json --noEmit | tail; git diff --stat",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 45.4s
Browserslist: browsers data (caniuse-lite) is 16 months old. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ................................,.......................
  ......................................,.................
  ........................................................
  ............................

  194 passing (1s)
  2 pending

Checking formatting...
All matched files use Prettier code style!
 package.json                                       |   16 +-
 .../mui-material/src/styles/responsiveFontSizes.js |    6 +
 .../src/styles/responsiveFontSizes.test.js         |   59 +
 pnpm-lock.yaml                                     | 3079 +++++++++++++-------
 4 files changed, 2035 insertions(+), 1125 deletions(-)

~~~

**Assistant**

~~~
`responsiveFontSizes` no longer crashes when a typography variant is disabled. It now skips that variant and leaves it `undefined`, while the other variants still get their responsive sizes.

**Cause:** the function read `style.fontSize` for every variant in its list. A variant set to `undefined` in `createTheme`, which is how the docs say to disable one, has no style object to read from.

**Fix:** in `packages/mui-material/src/styles/responsiveFontSizes.js`, a variant with no style is skipped before anything reads from it. This applies to the default variant list and to names passed through `options.variants`. The public types didn't need to change, because setting a variant to `undefined` was already allowed.

**Tests:** I added cases to `responsiveFontSizes.test.js`, which failed with the issue's crash before the fix:
- each of the 13 default variants disabled one at a time, checking that the others are unaffected
- all defaults disabled with a custom `poster` variant, as in the issue
- a disabled variant combined with `disableAlign: true`

All the tests in the `styles` folder now pass, and so do lint, formatting and the type check for the existing `responsiveFontSizes` spec. I didn't run the type check for the whole package.

`package.json` and `pnpm-lock.yaml` also show as modified, but those changes were there before I started.
~~~

Session completed.
