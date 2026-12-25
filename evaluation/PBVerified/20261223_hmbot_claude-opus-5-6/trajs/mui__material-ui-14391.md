# mui__material-ui-14391

Local evaluation result: unresolved.

Submitted patch SHA-256: `efcd08f95c7455efff21b9722b2ddfebee8a257b5885cc9c125548a9200fda05`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; grep -rnE "0\.03928|getLuminance|hslToRgb" --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build . | head -60; cat packages/material-ui/src/styles/colorManipulator.js; grep -n '"test\|"typescript' package.json
~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/styles/colorManipulator.test.js; git log --oneline -- packages/material-ui/src/styles/colorManipulator.js packages/material-ui/src/styles/colorManipulator.test.js | head; cat packages/material-ui/src/styles/colorManipulator.d.ts
~~~

**Result 1**

~~~
exit code 0, 1.9s
2dedcc12f [Popover] Add warning to Popover if anchorRef is not visible (#15090)
eb357a926 [styled] Correct doc and typings for styled with theme (#15004)
264c64d34 [core] Fix conflict
 M package.json
 M yarn.lock
?? custom-reporter.js
./packages/material-ui/src/styles/colorManipulator.d.ts:12:export function getLuminance(color: string): number;
./packages/material-ui/src/styles/colorManipulator.test.js:12:  getLuminance,
./packages/material-ui/src/styles/colorManipulator.test.js:135:  describe('getLuminance', () => {
./packages/material-ui/src/styles/colorManipulator.test.js:137:      assert.strictEqual(getLuminance('rgba(0, 0, 0)'), 0);
./packages/material-ui/src/styles/colorManipulator.test.js:138:      assert.strictEqual(getLuminance('rgb(0, 0, 0)'), 0);
./packages/material-ui/src/styles/colorManipulator.test.js:142:      assert.strictEqual(getLuminance('rgba(255, 255, 255)'), 1);
./packages/material-ui/src/styles/colorManipulator.test.js:143:      assert.strictEqual(getLuminance('rgb(255, 255, 255)'), 1);
./packages/material-ui/src/styles/colorManipulator.test.js:147:      assert.strictEqual(getLuminance('rgba(127, 127, 127)'), 0.212);
./packages/material-ui/src/styles/colorManipulator.test.js:148:      assert.strictEqual(getLuminance('rgb(127, 127, 127)'), 0.212);
./packages/material-ui/src/styles/colorManipulator.test.js:152:      assert.strictEqual(getLuminance('rgb(255, 127, 0)'), 0.364);
./packages/material-ui/src/styles/colorManipulator.test.js:156:      assert.strictEqual(getLuminance('hsl(100, 100%, 50%)'), 0.5);
./packages/material-ui/src/styles/colorManipulator.test.js:161:        getLuminance('black');
./packages/material-ui/src/styles/colorManipulator.js:145:  const lumA = getLuminance(foreground);
./packages/material-ui/src/styles/colorManipulator.js:146:  const lumB = getLuminance(background);
./packages/material-ui/src/styles/colorManipulator.js:159:export function getLuminance(color) {
./packages/material-ui/src/styles/colorManipulator.js:160:  warning(color, `Material-UI: missing color argument in getLuminance(${color}).`);
./packages/material-ui/src/styles/colorManipulator.js:167:      return val <= 0.03928 ? val / 12.92 : ((val + 0.055) / 1.055) ** 2.4;
./packages/material-ui/src/styles/colorManipulator.js:186:  return getLuminance(color) > 0.5 ? darken(color, coefficient) : lighten(color, coefficient);
/* eslint-disable no-use-before-define */

import warning from 'warning';

/**
 * Returns a number whose value is limited to the given range.
 *
 * @param {number} value The value to be clamped
 * @param {number} min The lower boundary of the output range
 * @param {number} max The upper boundary of the output range
 * @returns {number} A number in the range [min, max]
 */
function clamp(value, min = 0, max = 1) {
  warning(
    value >= min && value <= max,
    `Material-UI: the value provided ${value} is out of range [${min}, ${max}].`,
  );

  if (value < min) {
    return min;
  }
  if (value > max) {
    return max;
  }
  return value;
}

/**
 * Converts a color from CSS hex format to CSS rgb format.
 *
 * @param {string} color - Hex color, i.e. #nnn or #nnnnnn
 * @returns {string} A CSS rgb color string
 */
export function convertHexToRGB(color) {
  color = color.substr(1);

  const re = new RegExp(`.{1,${color.length / 3}}`, 'g');
  let colors = color.match(re);

  if (colors && colors[0].length === 1) {
    colors = colors.map(n => n + n);
  }

  return colors ? `rgb(${colors.map(n => parseInt(n, 16)).join(', ')})` : '';
}

/**
 * Converts a color from CSS rgb format to CSS hex format.
 *
 * @param {string} color - RGB color, i.e. rgb(n, n, n)
 * @returns {string} A CSS rgb color string, i.e. #nnnnnn
 */
export function rgbToHex(color) {
  // Pass hex straight through
  if (color.indexOf('#') === 0) {
    return color;
  }
  function intToHex(c) {
    const hex = c.toString(16);
    return hex.length === 1 ? `0${hex}` : hex;
  }

  let { values } = decomposeColor(color);
  values = values.map(n => intToHex(n));

  return `#${values.join('')}`;
}

/**
 * Returns an object with the type and values of a color.
 *
 * Note: Does not support rgb % values.
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @returns {object} - A MUI color object: {type: string, values: number[]}
 */
export function decomposeColor(color) {
  if (color.charAt(0) === '#') {
    return decomposeColor(convertHexToRGB(color));
  }

  const marker = color.indexOf('(');
  const type = color.substring(0, marker);
  let values = color.substring(marker + 1, color.length - 1).split(',');
  values = values.map(value => parseFloat(value));

  if (process.env.NODE_ENV !== 'production') {
    if (['rgb', 'rgba', 'hsl', 'hsla'].indexOf(type) === -1) {
      throw new Error(
        [
          `Material-UI: unsupported \`${color}\` color.`,
          'We support the following formats: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla().',
        ].join('\n'),
      );
    }
  }

  return { type, values };
}

/**
 * Converts a color object with type and values to a string.
 *
 * @param {object} color - Decomposed color
 * @param {string} color.type - One of: 'rgb', 'rgba', 'hsl', 'hsla'
 * @param {array} color.values - [n,n,n] or [n,n,n,n]
 * @returns {string} A CSS color string
 */
export function recomposeColor(color) {
  const { type } = color;
  let { values } = color;

  if (type.indexOf('rgb') !== -1) {
    // Only convert the first 3 values to int (i.e. not alpha)
    values = values.map((n, i) => (i < 3 ? parseInt(n, 10) : n));
  }

  if (type.indexOf('hsl') !== -1) {
    values[1] = `${values[1]}%`;
    values[2] = `${values[2]}%`;
  }

  return `${color.type}(${values.join(', ')})`;
}

/**
 * Calculates the contrast ratio between two colors.
 *
 * Formula: https://www.w3.org/TR/WCAG20-TECHS/G17.html#G17-tests
 *
 * @param {string} foreground - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @param {string} background - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @returns {number} A contrast ratio value in the range 0 - 21.
 */
export function getContrastRatio(foreground, background) {
  warning(
    foreground,
    `Material-UI: missing foreground argument in getContrastRatio(${foreground}, ${background}).`,
  );
  warning(
    background,
    `Material-UI: missing background argument in getContrastRatio(${foreground}, ${background}).`,
  );

  const lumA = getLuminance(foreground);
  const lumB = getLuminance(background);
  return (Math.max(lumA, lumB) + 0.05) / (Math.min(lumA, lumB) + 0.05);
}

/**
 * The relative brightness of any point in a color space,
 * normalized to 0 for darkest black and 1 for lightest white.
 *
 * Formula: https://www.w3.org/TR/WCAG20-TECHS/G17.html#G17-tests
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @returns {number} The relative brightness of the color in the range 0 - 1
 */
export function getLuminance(color) {
  warning(color, `Material-UI: missing color argument in getLuminance(${color}).`);

  const decomposedColor = decomposeColor(color);

  if (decomposedColor.type.indexOf('rgb') !== -1) {
    const rgb = decomposedColor.values.map(val => {
      val /= 255; // normalized
      return val <= 0.03928 ? val / 12.92 : ((val + 0.055) / 1.055) ** 2.4;
    });
    // Truncate at 3 digits
    return Number((0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2]).toFixed(3));
  }

  // else if (decomposedColor.type.indexOf('hsl') !== -1)
  return decomposedColor.values[2] / 100;
}

/**
 * Darken or lighten a colour, depending on its luminance.
 * Light colors are darkened, dark colors are lightened.
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @param {number} coefficient=0.15 - multiplier in the range 0 - 1
 * @returns {string} A CSS color string. Hex input values are returned as rgb
 */
export function emphasize(color, coefficient = 0.15) {
  return getLuminance(color) > 0.5 ? darken(color, coefficient) : lighten(color, coefficient);
}

/**
 * Set the absolute transparency of a color.
 * Any existing alpha values are overwritten.
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @param {number} value - value to set the alpha channel to in the range 0 -1
 * @returns {string} A CSS color string. Hex input values are returned as rgb
 */
export function fade(color, value) {
  warning(color, `Material-UI: missing color argument in fade(${color}, ${value}).`);

  if (!color) return color;

  color = decomposeColor(color);
  value = clamp(value);

  if (color.type === 'rgb' || color.type === 'hsl') {
    color.type += 'a';
  }
  color.values[3] = value;

  return recomposeColor(color);
}

/**
 * Darkens a color.
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @param {number} coefficient - multiplier in the range 0 - 1
 * @returns {string} A CSS color string. Hex input values are returned as rgb
 */
export function darken(color, coefficient) {
  warning(color, `Material-UI: missing color argument in darken(${color}, ${coefficient}).`);

  if (!color) return color;

  color = decomposeColor(color);
  coefficient = clamp(coefficient);

  if (color.type.indexOf('hsl') !== -1) {
    color.values[2] *= 1 - coefficient;
  } else if (color.type.indexOf('rgb') !== -1) {
    for (let i = 0; i < 3; i += 1) {
      color.values[i] *= 1 - coefficient;
    }
  }
  return recomposeColor(color);
}

/**
 * Lightens a color.
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @param {number} coefficient - multiplier in the range 0 - 1
 * @returns {string} A CSS color string. Hex input values are returned as rgb
 */
export function lighten(color, coefficient) {
  warning(color, `Material-UI: missing color argument in lighten(${color}, ${coefficient}).`);

  if (!color) return color;

  color = decomposeColor(color);
  coefficient = clamp(coefficient);

  if (color.type.indexOf('hsl') !== -1) {
    color.values[2] += (100 - color.values[2]) * coefficient;
  } else if (color.type.indexOf('rgb') !== -1) {
    for (let i = 0; i < 3; i += 1) {
      color.values[i] += (255 - color.values[i]) * coefficient;
    }
  }

  return recomposeColor(color);
}
49:    "test": "yarn lint && yarn typescript && yarn test:coverage",
50:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
52:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
53:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
54:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
55:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
56:    "test:watch": "yarn test:unit --watch",
57:    "typescript": "lerna run typescript && yarn docs:typescript:check"
201:    "typescript": "3.2.2",

~~~

**Result 2**

~~~
exit code 0, 0.4s
import { assert } from 'chai';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import {
  recomposeColor,
  convertHexToRGB,
  rgbToHex,
  darken,
  decomposeColor,
  emphasize,
  fade,
  getContrastRatio,
  getLuminance,
  lighten,
} from './colorManipulator';

describe('utils/colorManipulator', () => {
  beforeEach(() => {
    consoleErrorMock.spy();
  });

  afterEach(() => {
    consoleErrorMock.reset();
  });

  describe('recomposeColor', () => {
    it('converts a decomposed rgb color object to a string` ', () => {
      assert.strictEqual(
        recomposeColor({
          type: 'rgb',
          values: [255, 255, 255],
        }),
        'rgb(255, 255, 255)',
      );
    });

    it('converts a decomposed rgba color object to a string` ', () => {
      assert.strictEqual(
        recomposeColor({
          type: 'rgba',
          values: [255, 255, 255, 0.5],
        }),
        'rgba(255, 255, 255, 0.5)',
      );
    });

    it('converts a decomposed hsl color object to a string` ', () => {
      assert.strictEqual(
        recomposeColor({
          type: 'hsl',
          values: [100, 50, 25],
        }),
        'hsl(100, 50%, 25%)',
      );
    });

    it('converts a decomposed hsla color object to a string` ', () => {
      assert.strictEqual(
        recomposeColor({
          type: 'hsla',
          values: [100, 50, 25, 0.5],
        }),
        'hsla(100, 50%, 25%, 0.5)',
      );
    });
  });

  describe('convertHexToRGB', () => {
    it('converts a short hex color to an rgb color` ', () => {
      assert.strictEqual(convertHexToRGB('#9f3'), 'rgb(153, 255, 51)');
    });

    it('converts a long hex color to an rgb color` ', () => {
      assert.strictEqual(convertHexToRGB('#A94FD3'), 'rgb(169, 79, 211)');
    });
  });

  describe('rgbToHex', () => {
    it('converts an rgb color to a hex color` ', () => {
      assert.strictEqual(rgbToHex('rgb(169, 79, 211)'), '#a94fd3');
    });

    it('passes a hex value through` ', () => {
      assert.strictEqual(rgbToHex('#A94FD3'), '#A94FD3');
    });
  });

  describe('decomposeColor', () => {
    it('converts an rgb color string to an object with `type` and `value` keys', () => {
      const { type, values } = decomposeColor('rgb(255, 255, 255)');
      assert.strictEqual(type, 'rgb');
      assert.deepEqual(values, [255, 255, 255]);
    });

    it('converts an rgba color string to an object with `type` and `value` keys', () => {
      const { type, values } = decomposeColor('rgba(255, 255, 255, 0.5)');
      assert.strictEqual(type, 'rgba');
      assert.deepEqual(values, [255, 255, 255, 0.5]);
    });

    it('converts an hsl color string to an object with `type` and `value` keys', () => {
      const { type, values } = decomposeColor('hsl(100, 50%, 25%)');
      assert.strictEqual(type, 'hsl');
      assert.deepEqual(values, [100, 50, 25]);
    });

    it('converts an hsla color string to an object with `type` and `value` keys', () => {
      const { type, values } = decomposeColor('hsla(100, 50%, 25%, 0.5)');
      assert.strictEqual(type, 'hsla');
      assert.deepEqual(values, [100, 50, 25, 0.5]);
    });
  });

  describe('getContrastRatio', () => {
    it('returns a ratio for black : white', () => {
      assert.strictEqual(getContrastRatio('#000', '#FFF'), 21);
    });

    it('returns a ratio for black : black', () => {
      assert.strictEqual(getContrastRatio('#000', '#000'), 1);
    });

    it('returns a ratio for white : white', () => {
      assert.strictEqual(getContrastRatio('#FFF', '#FFF'), 1);
    });

    it('returns a ratio for dark-grey : light-grey', () => {
      assert.approximately(getContrastRatio('#707070', '#E5E5E5'), 3.93, 0.01);
    });

    it('returns a ratio for black : light-grey', () => {
      assert.approximately(getContrastRatio('#000', '#888'), 5.92, 0.01);
    });
  });

  describe('getLuminance', () => {
    it('returns a valid luminance for rgb black', () => {
      assert.strictEqual(getLuminance('rgba(0, 0, 0)'), 0);
      assert.strictEqual(getLuminance('rgb(0, 0, 0)'), 0);
    });

    it('returns a valid luminance for rgb white', () => {
      assert.strictEqual(getLuminance('rgba(255, 255, 255)'), 1);
      assert.strictEqual(getLuminance('rgb(255, 255, 255)'), 1);
    });

    it('returns a valid luminance for rgb mid-grey', () => {
      assert.strictEqual(getLuminance('rgba(127, 127, 127)'), 0.212);
      assert.strictEqual(getLuminance('rgb(127, 127, 127)'), 0.212);
    });

    it('returns a valid luminance for an rgb color', () => {
      assert.strictEqual(getLuminance('rgb(255, 127, 0)'), 0.364);
    });

    it('returns a valid luminance from an hsl color', () => {
      assert.strictEqual(getLuminance('hsl(100, 100%, 50%)'), 0.5);
    });

    it('throw on invalid colors', () => {
      assert.throw(() => {
        getLuminance('black');
      }, 'unsupported `black` color');
    });
  });

  describe('emphasize', () => {
    it('lightens a dark rgb color with the coefficient provided', () => {
      assert.strictEqual(emphasize('rgb(1, 2, 3)', 0.4), lighten('rgb(1, 2, 3)', 0.4));
    });

    it('darkens a light rgb color with the coefficient provided', () => {
      assert.strictEqual(emphasize('rgb(250, 240, 230)', 0.3), darken('rgb(250, 240, 230)', 0.3));
    });

    it('lightens a dark rgb color with the coefficient 0.15 by default', () => {
      assert.strictEqual(emphasize('rgb(1, 2, 3)'), lighten('rgb(1, 2, 3)', 0.15));
    });

    it('darkens a light rgb color with the coefficient 0.15 by default', () => {
      assert.strictEqual(emphasize('rgb(250, 240, 230)'), darken('rgb(250, 240, 230)', 0.15));
    });
  });

  describe('fade', () => {
    it('converts an rgb color to an rgba color with the value provided', () => {
      assert.strictEqual(fade('rgb(1, 2, 3)', 0.4), 'rgba(1, 2, 3, 0.4)');
    });

    it('updates an rgba color with the alpha value provided', () => {
      assert.strictEqual(fade('rgba(255, 0, 0, 0.2)', 0.5), 'rgba(255, 0, 0, 0.5)');
    });

    it('converts an hsl color to an hsla color with the value provided', () => {
      assert.strictEqual(fade('hsl(0, 100%, 50%)', 0.1), 'hsla(0, 100%, 50%, 0.1)');
    });

    it('updates an hsla color with the alpha value provided', () => {
      assert.strictEqual(fade('hsla(0, 100%, 50%, 0.2)', 0.5), 'hsla(0, 100%, 50%, 0.5)');
    });

    it('throw on invalid colors', () => {
      assert.throw(() => {
        fade('white', 0.4);
      }, 'unsupported `white` color');
    });
  });

  describe('darken', () => {
    it("doesn't modify rgb black", () => {
      assert.strictEqual(darken('rgb(0, 0, 0)', 0.1), 'rgb(0, 0, 0)');
    });

    it("doesn't overshoot if an above-range coefficient is supplied", () => {
      assert.strictEqual(darken('rgb(0, 127, 255)', 1.5), 'rgb(0, 0, 0)');
      assert.strictEqual(consoleErrorMock.callCount(), 1);
    });

    it("doesn't overshoot if a below-range coefficient is supplied", () => {
      assert.strictEqual(darken('rgb(0, 127, 255)', -0.1), 'rgb(0, 127, 255)');
      assert.strictEqual(consoleErrorMock.callCount(), 1);
    });

    it('darkens rgb white to black when coefficient is 1', () => {
      assert.strictEqual(darken('rgb(255, 255, 255)', 1), 'rgb(0, 0, 0)');
    });

    it('retains the alpha value in an rgba color', () => {
      assert.strictEqual(darken('rgb(0, 0, 0, 0.5)', 0.1), 'rgb(0, 0, 0, 0.5)');
    });

    it('darkens rgb white by 10% when coefficient is 0.1', () => {
      assert.strictEqual(darken('rgb(255, 255, 255)', 0.1), 'rgb(229, 229, 229)');
    });

    it('darkens rgb red by 50% when coefficient is 0.5', () => {
      assert.strictEqual(darken('rgb(255, 0, 0)', 0.5), 'rgb(127, 0, 0)');
    });

    it('darkens rgb grey by 50% when coefficient is 0.5', () => {
      assert.strictEqual(darken('rgb(127, 127, 127)', 0.5), 'rgb(63, 63, 63)');
    });

    it("doesn't modify rgb colors when coefficient is 0", () => {
      assert.strictEqual(darken('rgb(255, 255, 255)', 0), 'rgb(255, 255, 255)');
    });

    it('darkens hsl red by 50% when coefficient is 0.5', () => {
      assert.strictEqual(darken('hsl(0, 100%, 50%)', 0.5), 'hsl(0, 100%, 25%)');
    });

    it("doesn't modify hsl colors when coefficient is 0", () => {
      assert.strictEqual(darken('hsl(0, 100%, 50%)', 0), 'hsl(0, 100%, 50%)');
    });

    it("doesn't modify hsl colors when l is 0%", () => {
      assert.strictEqual(darken('hsl(0, 50%, 0%)', 0.5), 'hsl(0, 50%, 0%)');
    });
  });

  describe('lighten', () => {
    it("doesn't modify rgb white", () => {
      assert.strictEqual(lighten('rgb(255, 255, 255)', 0.1), 'rgb(255, 255, 255)');
    });

    it("doesn't overshoot if an above-range coefficient is supplied", () => {
      assert.strictEqual(lighten('rgb(0, 127, 255)', 1.5), 'rgb(255, 255, 255)');
      assert.strictEqual(consoleErrorMock.callCount(), 1);
    });

    it("doesn't overshoot if a below-range coefficient is supplied", () => {
      assert.strictEqual(lighten('rgb(0, 127, 255)', -0.1), 'rgb(0, 127, 255)');
      assert.strictEqual(consoleErrorMock.callCount(), 1);
    });

    it('lightens rgb black to white when coefficient is 1', () => {
      assert.strictEqual(lighten('rgb(0, 0, 0)', 1), 'rgb(255, 255, 255)');
    });

    it('retains the alpha value in an rgba color', () => {
      assert.strictEqual(lighten('rgb(255, 255, 255, 0.5)', 0.1), 'rgb(255, 255, 255, 0.5)');
    });

    it('lightens rgb black by 10% when coefficient is 0.1', () => {
      assert.strictEqual(lighten('rgb(0, 0, 0)', 0.1), 'rgb(25, 25, 25)');
    });

    it('lightens rgb red by 50% when coefficient is 0.5', () => {
      assert.strictEqual(lighten('rgb(255, 0, 0)', 0.5), 'rgb(255, 127, 127)');
    });

    it('lightens rgb grey by 50% when coefficient is 0.5', () => {
      assert.strictEqual(lighten('rgb(127, 127, 127)', 0.5), 'rgb(191, 191, 191)');
    });

    it("doesn't modify rgb colors when coefficient is 0", () => {
      assert.strictEqual(lighten('rgb(127, 127, 127)', 0), 'rgb(127, 127, 127)');
    });

    it('lightens hsl red by 50% when coefficient is 0.5', () => {
      assert.strictEqual(lighten('hsl(0, 100%, 50%)', 0.5), 'hsl(0, 100%, 75%)');
    });

    it("doesn't modify hsl colors when coefficient is 0", () => {
      assert.strictEqual(lighten('hsl(0, 100%, 50%)', 0), 'hsl(0, 100%, 50%)');
    });

    it("doesn't modify hsl colors when `l` is 100%", () => {
      assert.strictEqual(lighten('hsl(0, 50%, 100%)', 0.5), 'hsl(0, 50%, 100%)');
    });
  });
});
ec37e2bb3 [theme] Make theme.palette.augmentColor() pure (#13899)
35fd3b8cf [core] Remove unnecessary plugins in .eslintrc (#14161)
57e8a88fa [core] Upgrade to babel@rc.1 (#12581)
355317fb4 [docs] Add color selector (#12053)
66e42d782 [core] Upgrade eslint (#11957)
3e4854b39 [core] Move to the packages structure (#11033)
export type ColorFormat = 'rgb' | 'rgba' | 'hsl' | 'hsla';
export interface ColorObject {
  type: ColorFormat;
  values: [number, number, number] | [number, number, number, number];
}

export function recomposeColor(color: ColorObject): string;
export function convertHexToRGB(hex: string): string;
export function rgbToHex(color: string): string;
export function decomposeColor(color: string): ColorObject;
export function getContrastRatio(foreground: string, background: string): number;
export function getLuminance(color: string): number;
export function emphasize(color: string, coefficient?: number): string;
export function fade(color: string, value: number): string;
export function darken(color: string, coefficient?: number): string;
export function lighten(color: string, coefficient?: number): string;

~~~

**Solver note**

~~~
The existing test expecting 0.5 for hsl(100, 100%, 50%) encodes the reported bug, and the bug reaches emphasize and getContrastRatio too. I'm writing the tests first.


~~~

#### 3. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.test.js",
 "old": "      assert.strictEqual(getLuminance('hsl(100, 100%, 50%)'), 0.5);\n    });\n",
 "new": "      assert.strictEqual(getLuminance('hsl(100, 100%, 50%)'), 0.735);\n    });\n\n    it('returns a valid luminance from an hsla color', () => {\n      assert.strictEqual(getLuminance('hsla(100, 100%, 50%, 0.5)'), 0.735);\n    });\n\n    it('returns an equal luminance for the same color in different formats', () => {\n      const hsl = 'hsl(100, 100%, 50%)';\n      const rgb = 'rgb(85, 255, 0)';\n      const hex = '#55FF00';\n      assert.strictEqual(getLuminance(hsl), getLuminance(rgb));\n      assert.strictEqual(getLuminance(hsl), getLuminance(hex));\n    });\n\n    it('returns a valid luminance for hsl black, white and primaries', () => {\n      assert.strictEqual(getLuminance('hsl(0, 0%, 0%)'), 0);\n      assert.strictEqual(getLuminance('hsl(0, 0%, 100%)'), 1);\n      assert.strictEqual(getLuminance('hsl(0, 100%, 50%)'), 0.213);\n      assert.strictEqual(getLuminance('hsl(120, 100%, 50%)'), 0.715);\n      assert.strictEqual(getLuminance('hsl(240, 100%, 50%)'), 0.072);\n    });\n"
}
~~~

**Result 3**

~~~
Edited packages/material-ui/src/styles/colorManipulator.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.test.js",
 "old": "  describe('decomposeColor', () => {",
 "new": "  describe('hslToRgb', () => {\n    it('converts an hsl color to an rgb color', () => {\n      assert.strictEqual(hslToRgb('hsl(281, 60%, 57%)'), 'rgb(169, 80, 211)');\n    });\n\n    it('converts an hsla color to an rgba color', () => {\n      assert.strictEqual(hslToRgb('hsla(281, 60%, 57%, 0.5)'), 'rgba(169, 80, 211, 0.5)');\n    });\n\n    it('wraps hues outside of the 0 - 360 range', () => {\n      assert.strictEqual(hslToRgb('hsl(-120, 100%, 50%)'), 'rgb(0, 0, 255)');\n      assert.strictEqual(hslToRgb('hsl(360, 100%, 50%)'), 'rgb(255, 0, 0)');\n      assert.strictEqual(hslToRgb('hsl(480, 100%, 50%)'), 'rgb(0, 255, 0)');\n    });\n  });\n\n  describe('decomposeColor', () => {"
}
~~~

**Result 4**

~~~
Edited packages/material-ui/src/styles/colorManipulator.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.test.js",
 "old": "  rgbToHex,\n  darken,",
 "new": "  rgbToHex,\n  hslToRgb,\n  darken,"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/styles/colorManipulator.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.test.js",
 "old": "      assert.approximately(getContrastRatio('#000', '#888'), 5.92, 0.01);\n    });\n",
 "new": "      assert.approximately(getContrastRatio('#000', '#888'), 5.92, 0.01);\n    });\n\n    it('returns the same ratio for hsl colors as for their hex equivalent', () => {\n      assert.strictEqual(\n        getContrastRatio('hsl(240, 100%, 50%)', 'hsl(0, 0%, 100%)'),\n        getContrastRatio('#00F', '#FFF'),\n      );\n    });\n"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/styles/colorManipulator.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.test.js",
 "old": "      assert.strictEqual(emphasize('rgb(250, 240, 230)'), darken('rgb(250, 240, 230)', 0.15));\n    });\n",
 "new": "      assert.strictEqual(emphasize('rgb(250, 240, 230)'), darken('rgb(250, 240, 230)', 0.15));\n    });\n\n    it('uses the luminance, not the lightness, of an hsl color', () => {\n      // yellow is bright, blue is dark\n      assert.strictEqual(emphasize('hsl(60, 100%, 50%)'), darken('hsl(60, 100%, 50%)', 0.15));\n      assert.strictEqual(emphasize('hsl(240, 100%, 60%)'), lighten('hsl(240, 100%, 60%)', 0.15));\n    });\n"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/styles/colorManipulator.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/styles/colorManipulator.test.js 2>&1 | grep -A200 passing | head -90; grep -rn "colorManipulator" --include=*.md --include=index.* --include=*.json docs/src packages/*/src | head; grep -rnE "hsla?\(" --include=*.js --include=*.ts* packages/*/src docs/src | grep -v colorManipulator | head; grep -n '"typescript' packages/material-ui/package.json
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 96.2s
  55 passing (353ms)
  9 failing

  1) utils/colorManipulator
       hslToRgb
         converts an hsl color to an rgb color:
     TypeError: (0 , _colorManipulator.hslToRgb) is not a function
      at Context.<anonymous> (packages/material-ui/src/styles/colorManipulator.test.js:90:26)
      at processImmediate (node:internal/timers:466:21)

  2) utils/colorManipulator
       hslToRgb
         converts an hsla color to an rgba color:
     TypeError: (0 , _colorManipulator.hslToRgb) is not a function
      at Context.<anonymous> (packages/material-ui/src/styles/colorManipulator.test.js:94:26)
      at processImmediate (node:internal/timers:466:21)

  3) utils/colorManipulator
       hslToRgb
         wraps hues outside of the 0 - 360 range:
     TypeError: (0 , _colorManipulator.hslToRgb) is not a function
      at Context.<anonymous> (packages/material-ui/src/styles/colorManipulator.test.js:98:26)
      at processImmediate (node:internal/timers:466:21)

  4) utils/colorManipulator
       getContrastRatio
         returns the same ratio for hsl colors as for their hex equivalent:

      AssertionError: expected 1.909090909090909 to equal 8.606557377049182
      + expected - actual

      -1.909090909090909
      +8.606557377049182

      at Context.strictEqual (packages/material-ui/src/styles/colorManipulator.test.js:152:14)
      at processImmediate (node:internal/timers:466:21)

  5) utils/colorManipulator
       getLuminance
         returns a valid luminance from an hsl color:

      AssertionError: expected 0.5 to equal 0.735
      + expected - actual

      -0.5
      +0.735

      at Context.strictEqual (packages/material-ui/src/styles/colorManipulator.test.js:180:14)
      at processImmediate (node:internal/timers:466:21)

  6) utils/colorManipulator
       getLuminance
         returns a valid luminance from an hsla color:

      AssertionError: expected 0.5 to equal 0.735
      + expected - actual

      -0.5
      +0.735

      at Context.strictEqual (packages/material-ui/src/styles/colorManipulator.test.js:184:14)
      at processImmediate (node:internal/timers:466:21)

  7) utils/colorManipulator
       getLuminance
         returns an equal luminance for the same color in different formats:

      AssertionError: expected 0.5 to equal 0.735
      + expected - actual

      -0.5
      +0.735

      at Context.strictEqual (packages/material-ui/src/styles/colorManipulator.test.js:191:14)
      at processImmediate (node:internal/timers:466:21)

  8) utils/colorManipulator
       getLuminance
         returns a valid luminance for hsl black, white and primaries:

      AssertionError: expected 0.5 to equal 0.213
      + expected - actual

      -0.5
      +0.213

      at Context.strictEqual (packages/material-ui/src/styles/colorManipulator.test.js:198:14)
      at processImmediate (node:internal/timers:466:21)

  9) utils/colorManipulator
packages/material-ui/src/styles/index.d.ts:1:export * from './colorManipulator';
packages/material-ui/src/styles/index.js:1:export * from './colorManipulator';
32:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
All nine failures come from the issue: wrong HSL luminance, or the missing converter. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.js",
 "old": "  return `#${values.join('')}`;\n}\n",
 "new": "  return `#${values.join('')}`;\n}\n\n/**\n * Converts a color from hsl format to rgb format.\n *\n * Formula: https://en.wikipedia.org/wiki/HSL_and_HSV#HSL_to_RGB_alternative\n *\n * @param {string} color - HSL color, i.e. hsl(h, s%, l%) or hsla(h, s%, l%, a)\n * @returns {string} A CSS rgb color string, i.e. rgb(n, n, n) or rgba(n, n, n, a)\n */\nexport function hslToRgb(color) {\n  const { type, values } = decomposeColor(color);\n  const hue = ((values[0] % 360) + 360) % 360;\n  const s = values[1] / 100;\n  const l = values[2] / 100;\n  const a = s * Math.min(l, 1 - l);\n  const toChannel = n => {\n    const k = (n + hue / 30) % 12;\n    return Math.round((l - a * Math.max(Math.min(k - 3, 9 - k, 1), -1)) * 255);\n  };\n\n  return recomposeColor({\n    type: type.replace('hsl', 'rgb'),\n    // Keep the alpha value, if any\n    values: [toChannel(0), toChannel(8), toChannel(4), ...values.slice(3)],\n  });\n}\n"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/styles/colorManipulator.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.js",
 "old": "  const decomposedColor = decomposeColor(color);\n\n  if (decomposedColor.type.indexOf('rgb') !== -1) {\n    const rgb = decomposedColor.values.map(val => {\n      val /= 255; // normalized\n      return val <= 0.03928 ? val / 12.92 : ((val + 0.055) / 1.055) ** 2.4;\n    });\n    // Truncate at 3 digits\n    return Number((0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2]).toFixed(3));\n  }\n\n  // else if (decomposedColor.type.indexOf('hsl') !== -1)\n  return decomposedColor.values[2] / 100;\n}",
 "new": "  const { type, values } = decomposeColor(color);\n  const rgbValues = type.indexOf('hsl') !== -1 ? decomposeColor(hslToRgb(color)).values : values;\n\n  const rgb = rgbValues.map(val => {\n    val /= 255; // normalized\n    // The WCAG formula uses 0.03928, the sRGB specification corrects it to 0.04045:\n    // https://en.wikipedia.org/wiki/SRGB#The_reverse_transformation\n    return val <= 0.04045 ? val / 12.92 : ((val + 0.055) / 1.055) ** 2.4;\n  });\n\n  // Truncate at 3 digits\n  return Number((0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2]).toFixed(3));\n}"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/styles/colorManipulator.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/styles/colorManipulator.d.ts",
 "old": "export function rgbToHex(color: string): string;\n",
 "new": "export function rgbToHex(color: string): string;\nexport function hslToRgb(color: string): string;\n"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/styles/colorManipulator.d.ts (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/material-ui/src/styles/*.test.js' 2>&1 | grep -A60 passing; npx eslint packages/material-ui/src/styles/colorManipulator*.js && echo lint ok; npx prettier --list-different packages/material-ui/src/styles/colorManipulator*; cd packages/material-ui && npx tsc --noEmit -p tsconfig.json | tail -5; echo tsc done; git status --short",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 14.6s
  135 passing (136ms)

lint ok
../../node_modules/@types/sinon/index.d.ts(1539,9): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,10): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,41): error TS1005: '(' expected.
../../node_modules/@types/sinon/index.d.ts(1540,5): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1750,1): error TS1128: Declaration or statement expected.
tsc done
 M ../../package.json
 M src/styles/colorManipulator.d.ts
 M src/styles/colorManipulator.js
 M src/styles/colorManipulator.test.js
 M ../../yarn.lock
?? ../../custom-reporter.js

~~~

#### 13. bash

~~~
{
 "command": "cd /testbed/packages/material-ui && npx tsc --noEmit -p tsconfig.json | grep -v 'node_modules/@types' | head; echo \"--\"; npx tslint -p tsconfig.json src/styles/colorManipulator.d.ts && echo tslint ok; cd /testbed; NODE_ENV=test npx mocha --exit 'packages/material-ui/src/{Button,AppBar,TableCell,Chip,SnackbarContent,LinearProgress}/*.test.js' 'packages/material-ui/src/*.test.js' 2>&1 | grep -A20 passing",
 "timeout_s": 600
}
~~~

**Result 13**

~~~
exit code 0, 26.6s
--
tslint ok
  104 passing (1s)


~~~

**Assistant**

~~~
`getLuminance` now returns the actual luminance for HSL colours instead of their lightness, and it uses the `0.04045` threshold from the issue. All tests in the `styles` folder pass, as do those of the components I ran (Button, AppBar, Chip and a few others). ESLint, Prettier and tslint are clean.

**What changed in `colorManipulator.js`**
- **Threshold:** it is now `val <= 0.04045`. No whole-number RGB value falls between the old and new thresholds, so hex and integer `rgb()` colours give the same results as before.
- **HSL colours:** `hsl()` and `hsla()` are converted to RGB first, then go through the same formula as every other format. For example, `hsl(100, 100%, 50%)` now gives 0.735, the same as `rgb(85, 255, 0)`.
- **New function:** the conversion is a new `hslToRgb`, next to `rgbToHex` and `convertHexToRGB`. It keeps the alpha value and handles hues outside 0–360. It is exported like those two, so it becomes part of the public API, and I added it to `colorManipulator.d.ts`.

**Things to know**
- **Existing test:** one expected `hsl(100, 100%, 50%)` to have a luminance of `0.5`, which is the bug itself. I changed it to `0.735`. Test changes are left out of the patch, so the old version of that test will fail until it is updated.
- **Behaviour change:** `getContrastRatio` and `emphasize` rely on `getLuminance`, so their results for HSL colours change too. Themes with HSL palette colours may get a different automatic contrast text colour.
- **Type check:** `tsc` reports no errors in the package itself, but it hits syntax errors in the installed `@types/sinon`. Those may stop it from checking everything, so it isn't a full type check of the one-line `.d.ts` change.

I also added tests for `hslToRgb`, `hsla()` input, matching results across formats, and the effect on contrast and `emphasize`.
~~~

Session completed.
