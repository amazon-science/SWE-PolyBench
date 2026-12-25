# mui__material-ui-28813

Local evaluation result: resolved.

Submitted patch SHA-256: `5e207c12bae250d41ed739afce255571a49ac273989a9b4654170921b242fade`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; cat packages/mui-system/src/spacing.js packages/mui-system/src/spacing.d.ts; ls packages/mui-system/src; grep -rln "paddingInline\|marginInline\|paddingBlock\|marginBlock" packages docs --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build | head -40
~~~

#### 2. bash

~~~
cd /testbed && cat packages/mui-system/src/spacing.test.js; grep -rn "marginX\|paddingX\|'marginY'\|paddingY" packages docs/src docs/scripts scripts --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.json --exclude-dir=node_modules --exclude-dir=build | grep -v "spacing.test.js\|/spacing.js" | head -60; grep -n '"test\|"typescript\|"t"' package.json packages/mui-system/package.json
~~~

**Result 1**

~~~
exit code 0, 1.3s
182d4dc772 Don't allow styled-components APIs on mui styled function (#28807)
20649c98dd [core] Neglect framer from release flow (#28680)
da91d608e4 [docs] Fix typo in system/box documentation (#28822)
 M package.json
 M yarn.lock
?? custom-reporter.js
import responsivePropType from './responsivePropType';
import { handleBreakpoints } from './breakpoints';
import { getPath } from './style';
import merge from './merge';
import memoize from './memoize';

const properties = {
  m: 'margin',
  p: 'padding',
};

const directions = {
  t: 'Top',
  r: 'Right',
  b: 'Bottom',
  l: 'Left',
  x: ['Left', 'Right'],
  y: ['Top', 'Bottom'],
};

const aliases = {
  marginX: 'mx',
  marginY: 'my',
  paddingX: 'px',
  paddingY: 'py',
};

// memoize() impact:
// From 300,000 ops/sec
// To 350,000 ops/sec
const getCssProperties = memoize((prop) => {
  // It's not a shorthand notation.
  if (prop.length > 2) {
    if (aliases[prop]) {
      prop = aliases[prop];
    } else {
      return [prop];
    }
  }

  const [a, b] = prop.split('');
  const property = properties[a];
  const direction = directions[b] || '';
  return Array.isArray(direction) ? direction.map((dir) => property + dir) : [property + direction];
});

const marginKeys = [
  'm',
  'mt',
  'mr',
  'mb',
  'ml',
  'mx',
  'my',
  'margin',
  'marginTop',
  'marginRight',
  'marginBottom',
  'marginLeft',
  'marginX',
  'marginY',
];

const paddingKeys = [
  'p',
  'pt',
  'pr',
  'pb',
  'pl',
  'px',
  'py',
  'padding',
  'paddingTop',
  'paddingRight',
  'paddingBottom',
  'paddingLeft',
  'paddingX',
  'paddingY',
];

const spacingKeys = [...marginKeys, ...paddingKeys];

export function createUnaryUnit(theme, themeKey, defaultValue, propName) {
  const themeSpacing = getPath(theme, themeKey) || defaultValue;

  if (typeof themeSpacing === 'number') {
    return (abs) => {
      if (typeof abs === 'string') {
        return abs;
      }

      if (process.env.NODE_ENV !== 'production') {
        if (typeof abs !== 'number') {
          console.error(
            `MUI: Expected ${propName} argument to be a number or a string, got ${abs}.`,
          );
        }
      }
      return themeSpacing * abs;
    };
  }

  if (Array.isArray(themeSpacing)) {
    return (abs) => {
      if (typeof abs === 'string') {
        return abs;
      }

      if (process.env.NODE_ENV !== 'production') {
        if (!Number.isInteger(abs)) {
          console.error(
            [
              `MUI: The \`theme.${themeKey}\` array type cannot be combined with non integer values.` +
                `You should either use an integer value that can be used as index, or define the \`theme.${themeKey}\` as a number.`,
            ].join('\n'),
          );
        } else if (abs > themeSpacing.length - 1) {
          console.error(
            [
              `MUI: The value provided (${abs}) overflows.`,
              `The supported values are: ${JSON.stringify(themeSpacing)}.`,
              `${abs} > ${themeSpacing.length - 1}, you need to add the missing values.`,
            ].join('\n'),
          );
        }
      }

      return themeSpacing[abs];
    };
  }

  if (typeof themeSpacing === 'function') {
    return themeSpacing;
  }

  if (process.env.NODE_ENV !== 'production') {
    console.error(
      [
        `MUI: The \`theme.${themeKey}\` value (${themeSpacing}) is invalid.`,
        'It should be a number, an array or a function.',
      ].join('\n'),
    );
  }

  return () => undefined;
}

export function createUnarySpacing(theme) {
  return createUnaryUnit(theme, 'spacing', 8, 'spacing');
}

export function getValue(transformer, propValue) {
  if (typeof propValue === 'string' || propValue == null) {
    return propValue;
  }

  const abs = Math.abs(propValue);
  const transformed = transformer(abs);

  if (propValue >= 0) {
    return transformed;
  }

  if (typeof transformed === 'number') {
    return -transformed;
  }

  return `-${transformed}`;
}

export function getStyleFromPropValue(cssProperties, transformer) {
  return (propValue) =>
    cssProperties.reduce((acc, cssProperty) => {
      acc[cssProperty] = getValue(transformer, propValue);
      return acc;
    }, {});
}

function resolveCssProperty(props, keys, prop, transformer) {
  // Using a hash computation over an array iteration could be faster, but with only 28 items,
  // it's doesn't worth the bundle size.
  if (keys.indexOf(prop) === -1) {
    return null;
  }

  const cssProperties = getCssProperties(prop);
  const styleFromPropValue = getStyleFromPropValue(cssProperties, transformer);

  const propValue = props[prop];
  return handleBreakpoints(props, propValue, styleFromPropValue);
}

function style(props, keys) {
  const transformer = createUnarySpacing(props.theme);

  return Object.keys(props)
    .map((prop) => resolveCssProperty(props, keys, prop, transformer))
    .reduce(merge, {});
}

export function margin(props) {
  return style(props, marginKeys);
}

margin.propTypes =
  process.env.NODE_ENV !== 'production'
    ? marginKeys.reduce((obj, key) => {
        obj[key] = responsivePropType;
        return obj;
      }, {})
    : {};

margin.filterProps = marginKeys;

export function padding(props) {
  return style(props, paddingKeys);
}

padding.propTypes =
  process.env.NODE_ENV !== 'production'
    ? paddingKeys.reduce((obj, key) => {
        obj[key] = responsivePropType;
        return obj;
      }, {})
    : {};

padding.filterProps = paddingKeys;

function spacing(props) {
  return style(props, spacingKeys);
}

spacing.propTypes =
  process.env.NODE_ENV !== 'production'
    ? spacingKeys.reduce((obj, key) => {
        obj[key] = responsivePropType;
        return obj;
      }, {})
    : {};

spacing.filterProps = spacingKeys;

export default spacing;
import { SimpleStyleFunction, spacing, PropsFor } from './Box';

export type SpacingProps = PropsFor<typeof spacing>;
export function createUnarySpacing<Spacing>(theme: { spacing: Spacing }): Spacing extends number
  ? (abs: number | string) => number | number
  : Spacing extends any[]
  ? <Index extends number>(abs: Index | string) => Spacing[Index] | string
  : Spacing extends (...args: unknown[]) => unknown
  ? Spacing
  : // warns in Dev
    () => undefined;

export const margin: SimpleStyleFunction<
  | 'm'
  | 'mt'
  | 'mr'
  | 'mb'
  | 'ml'
  | 'mx'
  | 'my'
  | 'margin'
  | 'marginTop'
  | 'marginRight'
  | 'marginBottom'
  | 'marginLeft'
  | 'marginX'
  | 'marginY'
>;

export type MarginProps = PropsFor<typeof margin>;

export const padding: SimpleStyleFunction<
  | 'p'
  | 'pt'
  | 'pr'
  | 'pb'
  | 'pl'
  | 'px'
  | 'py'
  | 'padding'
  | 'paddingTop'
  | 'paddingRight'
  | 'paddingBottom'
  | 'paddingLeft'
  | 'paddingX'
  | 'paddingY'
>;

export type PaddingProps = PropsFor<typeof padding>;
Box
CSSProperties.d.ts
ThemeProvider
borders.js
borders.test.js
breakpoints.js
breakpoints.test.js
colorManipulator.d.ts
colorManipulator.js
colorManipulator.test.js
compose.js
compose.test.js
createBox.d.ts
createBox.js
createBox.test.js
createStyled.d.ts
createStyled.js
createStyled.test.js
createTheme
display.js
flexbox.js
getThemeValue.js
grid.js
grid.test.js
index.d.ts
index.js
index.spec.tsx
memoize.js
merge.d.ts
merge.js
merge.test.js
palette.js
positions.js
propsToClassKey.d.ts
propsToClassKey.js
propsToClassKey.test.js
responsivePropType.js
shadows.js
sizing.js
sizing.test.js
spacing.d.ts
spacing.js
spacing.test.js
style.d.ts
style.js
style.test.js
styleFunctionSx
styled.d.ts
styled.js
styled.test.js
typography.js
useTheme.d.ts
useTheme.js
useThemeProps
useThemeWithoutDefault.d.ts
useThemeWithoutDefault.js

~~~

**Result 2**

~~~
exit code 0, 0.3s
import { expect } from 'chai';
import spacing, { margin, padding } from './spacing';

describe('system spacing', () => {
  describe('spacing', () => {
    describe('themeTransformer', () => {
      it('should have a default unit value', () => {
        const output = spacing({
          p: 1,
        });
        expect(output).to.deep.equal({ padding: 8 });
      });

      it('should be able to customize the unit value', () => {
        const output1 = spacing({
          theme: {
            spacing: 2,
          },
          p: 2,
        });
        expect(output1).to.deep.equal({ padding: 4 });

        const output2 = spacing({
          theme: {
            spacing: [0, 3, 5, 8, 13, 21], // Fibonacci
          },
          p: 1,
        });
        expect(output2).to.deep.equal({ padding: 3 });

        const output3 = spacing({
          theme: {
            spacing: (x) => x ** 2,
          },
          p: 2,
        });
        expect(output3).to.deep.equal({ padding: 4 });
      });
    });

    describe('warnings', () => {
      it('should warn if the value overflow', () => {
        let output;
        expect(() => {
          output = spacing({
            theme: {
              spacing: [0, 3, 5],
            },
            p: 3,
          });
        }).toErrorDev(
          'MUI: The value provided (3) overflows.\n' +
            'The supported values are: [0,3,5].\n' +
            '3 > 2, you need to add the missing values.',
        );
        expect(output).to.deep.equal({ padding: undefined });
      });

      it('should warn if the theme transformer is invalid', () => {
        let output;
        expect(() => {
          output = spacing({
            theme: {
              spacing: {},
            },
            p: 3,
          });
        }).toErrorDev(
          'MUI: The `theme.spacing` value ([object Object]) is invalid.\n' +
            'It should be a number, an array or a function.',
        );
        expect(output).to.deep.equal({ padding: undefined });
      });

      it('should warn if non integer value is used with theme.spacing defined as array', () => {
        let output;
        expect(() => {
          output = spacing({
            theme: {
              spacing: [1, 2, 3, 4, 5, 6],
            },
            p: 0.5,
          });
        }).toErrorDev(
          'MUI: The `theme.spacing` array type cannot be combined with non integer values.',
        );
        expect(output).to.deep.equal({ padding: undefined });
      });
    });

    it('should accept non integer value', () => {
      const output = spacing({
        theme: {
          spacing: 8,
        },
        p: 0.5,
      });
      expect(output).to.deep.equal({ padding: 4 });
    });

    it('should support negative values', () => {
      const output = spacing({
        p: -1,
      });
      expect(output).to.deep.equal({ padding: -8 });
    });

    it('should support composes values', () => {
      const output = spacing({
        px: 1,
      });
      expect(output).to.deep.equal({
        paddingLeft: 8,
        paddingRight: 8,
      });
    });

    it('should support string', () => {
      const output = spacing({
        theme: {
          spacing: ['1em', '2em'],
        },
        p: -1,
      });
      expect(output).to.deep.equal({ padding: '-2em' });
    });

    it('should support breakpoints', () => {
      const output1 = spacing({
        p: [1, 2],
      });
      expect(output1).to.deep.equal({
        '@media (min-width:0px)': {
          padding: 8,
        },
        '@media (min-width:600px)': {
          padding: 16,
        },
      });

      const output2 = spacing({
        p: {
          xs: 1,
          sm: 2,
        },
      });
      expect(output2).to.deep.equal({
        '@media (min-width:0px)': {
          padding: 8,
        },
        '@media (min-width:600px)': {
          padding: 16,
        },
      });
    });

    it('should support full version', () => {
      const output1 = spacing({
        paddingTop: 1,
      });
      expect(output1).to.deep.equal({
        paddingTop: 8,
      });
      const output2 = spacing({
        paddingY: 1,
      });
      expect(output2).to.deep.equal({
        paddingBottom: 8,
        paddingTop: 8,
      });
    });

    it('should support string values', () => {
      const output = spacing({
        pt: '10px',
      });
      expect(output).to.deep.equal({
        paddingTop: '10px',
      });
    });
  });

  describe('margin', () => {
    describe('themeTransformer', () => {
      it('should have a default unit value', () => {
        const output = margin({
          m: 1,
        });
        expect(output).to.deep.equal({ margin: 8 });
      });

      it('should be able to customize the unit value', () => {
        const output1 = margin({
          theme: {
            spacing: 2,
          },
          m: 2,
        });
        expect(output1).to.deep.equal({ margin: 4 });

        const output2 = margin({
          theme: {
            spacing: [0, 3, 5, 8, 13, 21], // Fibonacci
          },
          margin: 1,
        });
        expect(output2).to.deep.equal({ margin: 3 });

        const output3 = margin({
          theme: {
            spacing: (x) => x ** 2,
          },
          m: 2,
        });
        expect(output3).to.deep.equal({ margin: 4 });
      });
    });

    describe('warnings', () => {
      it('should warn if the value overflow', () => {
        let output;
        expect(() => {
          output = margin({
            theme: {
              spacing: [0, 3, 5],
            },
            m: 3,
          });
        }).toErrorDev(
          'MUI: The value provided (3) overflows.\n' +
            'The supported values are: [0,3,5].\n' +
            '3 > 2, you need to add the missing values.',
        );
        expect(output).to.deep.equal({ margin: undefined });
      });

      it('should warn if the theme transformer is invalid', () => {
        let output;

...[5510 characters omitted]...
ding({
        p: -1,
      });
      expect(output).to.deep.equal({ padding: -8 });
    });

    it('should support composes values', () => {
      const output = padding({
        px: 1,
      });
      expect(output).to.deep.equal({
        paddingLeft: 8,
        paddingRight: 8,
      });
    });

    it('should support string', () => {
      const output = padding({
        theme: {
          spacing: ['1em', '2em'],
        },
        p: -1,
      });
      expect(output).to.deep.equal({ padding: '-2em' });
    });

    it('should support breakpoints', () => {
      const output1 = padding({
        p: [1, 2],
      });
      expect(output1).to.deep.equal({
        '@media (min-width:0px)': {
          padding: 8,
        },
        '@media (min-width:600px)': {
          padding: 16,
        },
      });

      const output2 = padding({
        p: {
          xs: 1,
          sm: 2,
        },
      });
      expect(output2).to.deep.equal({
        '@media (min-width:0px)': {
          padding: 8,
        },
        '@media (min-width:600px)': {
          padding: 16,
        },
      });
    });

    it('should support full version', () => {
      const output1 = padding({
        paddingTop: 1,
      });
      expect(output1).to.deep.equal({
        paddingTop: 8,
      });
      const output2 = padding({
        paddingY: 1,
      });
      expect(output2).to.deep.equal({
        paddingBottom: 8,
        paddingTop: 8,
      });
    });

    it('should support string values', () => {
      const output = padding({
        pt: '10px',
      });
      expect(output).to.deep.equal({
        paddingTop: '10px',
      });
    });
  });

  it('should allow to conditionally set a value', () => {
    const foo = true;
    const output = spacing({
      pt: foo ? undefined : 2,
    });
    expect(output).to.deep.equal({
      paddingTop: undefined,
    });
  });
});
packages/mui-codemod/src/v5.0.0/box-sx-prop.js:62:  'marginX',
packages/mui-codemod/src/v5.0.0/box-sx-prop.js:63:  'marginY',
packages/mui-codemod/src/v5.0.0/box-sx-prop.js:69:  'paddingX',
packages/mui-codemod/src/v5.0.0/box-sx-prop.js:70:  'paddingY',
packages/mui-system/src/Box/Box.d.ts:106:  | 'marginX'
packages/mui-system/src/Box/Box.d.ts:107:  | 'marginY'
packages/mui-system/src/Box/Box.d.ts:113:  | 'paddingX'
packages/mui-system/src/Box/Box.d.ts:114:  | 'paddingY'
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:89:   * The **`marginX`** property is shorthand for using both **`margin-left`** and **`margin-right`** CSS properties. They set the margin on the left and right side of an element. A positive value
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:101:  marginX?: StandardCSSProperties['marginLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:202:   * The **`paddingX`** property is shorthand for the CSS properties **`padding-left`** and **`padding-right`**. They set the width of the padding at the left and right sides of an element.
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:213:  paddingX?: StandardCSSProperties['paddingLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:228:   * The **`paddingY`** property is shorthand for the CSS properties **`padding-top`** and **`padding-bottom`**. They set the width of the padding at the top and bottom of an element.
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:239:  paddingY?: StandardCSSProperties['paddingTop'];
packages/mui-system/src/spacing.d.ts:26:  | 'marginX'
packages/mui-system/src/spacing.d.ts:27:  | 'marginY'
packages/mui-system/src/spacing.d.ts:45:  | 'paddingX'
packages/mui-system/src/spacing.d.ts:46:  | 'paddingY'
docs/src/pages/system/spacing/spacing.md:124:+<Box sx={{ paddingX: 2 }} />
docs/src/pages/system/spacing/spacing-zh.md:131:+<Box sx={{ paddingX: 2 }} />
docs/src/pages/system/spacing/spacing-pt.md:175:+<Box sx={{ paddingX: 2 }} />
docs/src/pages/system/properties/properties.md:63:| `mx`, `marginX`       | `margin-left`, `margin-right`                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties.md:70:| `px`, `paddingX`      | `padding-left`, `padding-right`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties.md:71:| `py`, `paddingY`      | `padding-top`, `padding-bottom`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-zh.md:63:| `mx`, `marginX`       | `margin-left`, `margin-right`                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-zh.md:70:| `px`, `paddingX`      | `padding-left`, `padding-right`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-zh.md:71:| `py`, `paddingY`      | `padding-top`, `padding-bottom`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-pt.md:63:| `mx`, `marginX`       | `margin-left`, `margin-right`                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-pt.md:70:| `px`, `paddingX`      | `padding-left`, `padding-right`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
docs/src/pages/system/properties/properties-pt.md:71:| `py`, `paddingY`      | `padding-top`, `padding-bottom`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
package.json:43:    "t": "node test/cli.js",
package.json:44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
package.json:49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
package.json:50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
package.json:51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
package.json:52:    "test:e2e:server": "serve test/e2e",
package.json:53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
package.json:55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
package.json:56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
package.json:57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
package.json:58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
package.json:59:    "test:regressions:server": "serve test/regressions",
package.json:60:    "test:umd": "node packages/mui-material/test/umd/run.js",
package.json:61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:62:    "test:argos": "node ./scripts/pushArgos.js",
package.json:63:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:64:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
package.json:177:    "typescript": "^4.4.3",
package.json:222:    "test"
packages/mui-system/package.json:38:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-system/**/*.test.{js,ts,tsx}'",
packages/mui-system/package.json:39:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json"

~~~

#### 3. bash

~~~
cd /testbed && git log --oneline -8 -- packages/mui-system/src/spacing.js packages/mui-system/src/spacing.test.js; cat docs/src/pages/system/spacing/spacing.md; ls packages/mui-system/src/styleFunctionSx; cat packages/mui-system/src/getThemeValue.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
b9576c5268 [core] Replace Material-UI with MUI (#28243)
49b3469442 [core] Rename directories to match the new package names (#28185)
# Spacing

<p class="description">A wide range of shorthand responsive margin and padding utility classes to modify an element's appearance.</p>

## Notation

The space utility converts shorthand margin and padding props to margin and padding CSS declarations. The props are named using the format `{property}{sides}`.

Where _property_ is one of:

- `m` - for classes that set _margin_
- `p` - for classes that set _padding_

Where _sides_ is one of:

- `t` - for classes that set _margin-top_ or _padding-top_
- `b` - for classes that set _margin-bottom_ or _padding-bottom_
- `l` - for classes that set _margin-left_ or _padding-left_
- `r` - for classes that set _margin-right_ or _padding-right_
- `x` - for classes that set both _\*-left_ and _\*-right_
- `y` - for classes that set both _\*-top_ and _\*-bottom_
- blank - for classes that set a margin or padding on all 4 sides of the element

## Transformation

Depending on the input and the theme configuration, the following transformation is applied:

- input: `number` & theme: `number`: the prop value is multiplied by the theme value.

```jsx
const theme = {
  spacing: 8,
}

<Box sx={{ m: -2 }} /> // margin: -16px;
<Box sx={{ m: 0 }} /> // margin: 0px;
<Box sx={{ m: 0.5 }} /> // margin: 4px;
<Box sx={{ m: 2 }} /> // margin: 16px;
```

- input: `number` & theme: `array`: the prop value is used as the array index.

```jsx
const theme = {
  spacing: [0, 2, 3, 5, 8],
}

<Box sx={{ m: -2 }} /> // margin: -3px;
<Box sx={{ m: 0 }} /> // margin: 0px;
<Box sx={{ m: 2 }} /> // margin: 3px;
```

- input: `number` & theme: `function`: the function is called with the prop value.

```jsx
const theme = {
  spacing: value => value * 2,
}

<Box sx={{ m: 0 }} /> // margin: 0px;
<Box sx={{ m: 2 }} /> // margin: 4px;
```

- input: `string`: the prop value is passed as raw CSS value.

```jsx
<Box sx={{ m: "2rem" }} /> // margin: 2rem;
<Box sx={{ mx: "auto" }} /> // margin-left: auto; margin-right: auto;
```

## Example

{{"demo": "pages/system/spacing/Demo.js", "defaultCodeOpen": false, "bg": true}}

```jsx
<Box sx={{ p: 1 }}>…
<Box sx={{ m: 1 }}>…
<Box sx={{ p: 2 }}>…
```

## Horizontal centering

The CSS flex and grid display properties are often used to align elements at the center.
However, you can also use `margin-left: auto;`, `margin-right: auto;`, and a width for horizontally centering:

{{"demo": "pages/system/spacing/HorizontalCentering.js", "defaultCodeOpen": false, "bg": true}}

```jsx
<Box sx={{ mx: "auto", width: 200 }}>…
```

## API

```js
import { spacing } from '@mui/system';
```

| Import name | Prop | CSS property                    | Theme key                                                        |
| :---------- | :--- | :------------------------------ | :--------------------------------------------------------------- |
| `spacing`   | `m`  | `margin`                        | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `mt` | `margin-top`                    | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `mr` | `margin-right`                  | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `mb` | `margin-bottom`                 | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `ml` | `margin-left`                   | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `mx` | `margin-left`, `margin-right`   | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `my` | `margin-top`, `margin-bottom`   | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `p`  | `padding`                       | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `pt` | `padding-top`                   | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `pr` | `padding-right`                 | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `pb` | `padding-bottom`                | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `pl` | `padding-left`                  | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `px` | `padding-left`, `padding-right` | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |
| `spacing`   | `py` | `padding-top`, `padding-bottom` | [`spacing`](/customization/default-theme/?expand-path=$.spacing) |

_Some people find the prop shorthand confusing, you can use the full version if you prefer:_

```diff
-<Box sx={{ pt: 2 }} />
+<Box sx={{ paddingTop: 2 }} />
```

```diff
-<Box sx={{ px: 2 }} />
+<Box sx={{ paddingX: 2 }} />
```
AliasesCSSProperties.d.ts
OverwriteCSSProperties.d.ts
StandardCssProperties.d.ts
extendSxProp.d.ts
extendSxProp.js
extendSxProp.test.js
index.d.ts
index.js
styleFunctionSx.d.ts
styleFunctionSx.js
styleFunctionSx.test.js
import borders from './borders';
import display from './display';
import flexbox from './flexbox';
import grid from './grid';
import positions from './positions';
import palette from './palette';
import shadows from './shadows';
import sizing from './sizing';
import spacing from './spacing';
import typography from './typography';

const filterPropsMapping = {
  borders: borders.filterProps,
  display: display.filterProps,
  flexbox: flexbox.filterProps,
  grid: grid.filterProps,
  positions: positions.filterProps,
  palette: palette.filterProps,
  shadows: shadows.filterProps,
  sizing: sizing.filterProps,
  spacing: spacing.filterProps,
  typography: typography.filterProps,
};

const styleFunctionMapping = {
  borders,
  display,
  flexbox,
  grid,
  positions,
  palette,
  shadows,
  sizing,
  spacing,
  typography,
};

export const propToStyleFunction = Object.keys(filterPropsMapping).reduce((acc, styleFnName) => {
  filterPropsMapping[styleFnName].forEach((propName) => {
    acc[propName] = styleFunctionMapping[styleFnName];
  });

  return acc;
}, {});

function getThemeValue(prop, value, theme) {
  const inputProps = {
    [prop]: value,
    theme,
  };

  const styleFunction = propToStyleFunction[prop];
  return styleFunction ? styleFunction(inputProps) : { [prop]: value };
}

export default getThemeValue;

~~~

#### 4. bash

~~~
cd /testbed && sed -n 60,260p packages/mui-system/src/Box/Box.d.ts; cat packages/mui-system/src/styleFunctionSx/{OverwriteCSSProperties.d.ts,StandardCssProperties.d.ts,extendSxProp.js,extendSxProp.d.ts,extendSxProp.test.js}; cat packages/mui-system/src/index.spec.tsx; sed -n 50,80p docs/src/pages/system/properties/properties.md; grep -rnE "marginLeft'|'paddingLeft'" packages docs --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build | head -30
~~~

**Result 4**

~~~
exit code 0, 0.5s
  | 'gridTemplateColumns'
  | 'gridTemplateRows'
  | 'gridTemplateAreas'
  | 'gridArea'
>;

export const palette: SimpleStyleFunction<'bgcolor' | 'color'>;

export const positions: SimpleStyleFunction<
  'zIndex' | 'position' | 'top' | 'right' | 'bottom' | 'left'
>;

export const shadows: SimpleStyleFunction<'boxShadow'>;

export const sizing: SimpleStyleFunction<
  | 'width'
  | 'maxWidth'
  | 'minWidth'
  | 'height'
  | 'maxHeight'
  | 'minHeight'
  | 'sizeWidth'
  | 'sizeHeight'
  | 'boxSizing'
>;

export const spacing: SimpleStyleFunction<
  | 'm'
  | 'mt'
  | 'mr'
  | 'mb'
  | 'ml'
  | 'mx'
  | 'my'
  | 'p'
  | 'pt'
  | 'pr'
  | 'pb'
  | 'pl'
  | 'px'
  | 'py'
  | 'margin'
  | 'marginTop'
  | 'marginRight'
  | 'marginBottom'
  | 'marginLeft'
  | 'marginX'
  | 'marginY'
  | 'padding'
  | 'paddingTop'
  | 'paddingRight'
  | 'paddingBottom'
  | 'paddingLeft'
  | 'paddingX'
  | 'paddingY'
>;

export const typography: SimpleStyleFunction<
  | 'typography'
  | 'fontFamily'
  | 'fontSize'
  | 'fontStyle'
  | 'fontWeight'
  | 'letterSpacing'
  | 'lineHeight'
  | 'textAlign'
>;

// compose.js
/**
 * given a list of StyleFunction return the intersection of the props each individual
 * StyleFunction requires.
 *
 * If `firstFn` requires { color: string } and `secondFn` requires { spacing: number }
 * their composed function requires { color: string, spacing: number }
 */
type ComposedArg<T> = T extends Array<(arg: infer P) => any> ? P : never;
type ComposedOwnerState<T> = ComposedArg<T>;

export type ComposedStyleFunction<T extends Array<StyleFunction<any>>> = StyleFunction<
  ComposedOwnerState<T>
> & { filterProps: string[] };

export interface CustomSystemProps extends AliasesCSSProperties, OverwriteCSSProperties {}

export type SimpleSystemKeys = keyof PropsFor<
  ComposedStyleFunction<
    [
      typeof borders,
      typeof display,
      typeof flexbox,
      typeof grid,
      typeof palette,
      typeof positions,
      typeof shadows,
      typeof sizing,
      typeof spacing,
      typeof typography,
    ]
  >
>;

// The SimpleSystemKeys are subset of the AllSystemCSSProperties, so this should be ok
// This is needed as these are used as keys inside AllSystemCSSProperties
type StandardSystemKeys = Extract<SimpleSystemKeys, keyof AllSystemCSSProperties>;

export type SystemProps<Theme extends object = {}> = {
  [K in StandardSystemKeys]?:
    | ResponsiveStyleValue<AllSystemCSSProperties[K]>
    | ((theme: Theme) => ResponsiveStyleValue<AllSystemCSSProperties[K]>);
};

export interface BoxTypeMap<P = {}, D extends React.ElementType = 'div'> {
  props: P &
    SystemProps<Theme> & {
      children?: React.ReactNode;
      component?: React.ElementType;
      ref?: React.Ref<unknown>;
      sx?: SxProps<Theme>;
    };
  defaultComponent: D;
}

declare const Box: OverridableComponent<BoxTypeMap>;

export type BoxProps<
  D extends React.ElementType = BoxTypeMap['defaultComponent'],
  P = {},
> = OverrideProps<BoxTypeMap<P, D>, D>;

export default Box;
import * as CSS from 'csstype';

export interface OverwriteCSSProperties {
  /**
   * The **`border`** CSS property is shorthand for the CSS properties **`border-width`**, **`border-style`**, and **`border-color`**. It sets an element's border.
   *
   * **Initial value**: `none`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **4** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/border
   */
  border?: CSS.Property.Border | number;
  /**
   * The **`box-shadow`** CSS property adds shadow effects around an element's frame. You can set multiple effects separated by commas. A box shadow is described by X and Y offsets relative to the
   * element for blur and spread radii, and by its color.
   *
   * **Initial value**: `none`
   *
   * | Chrome  | Firefox | Safari  |  Edge  |  IE   |
   * | :-----: | :-----: | :-----: | :----: | :---: |
   * | **10**  |  **4**  | **5.1** | **12** | **9** |
   * | 1 _-x-_ |         | 3 _-x-_ |        |       |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/box-shadow
   */
  boxShadow?: CSS.Property.BoxShadow | number;
  /**
   * The **`font-weight`** CSS property specifies the weight (or boldness) of the font. The font weights available to you will depend on the `font-family` you are using. Some fonts are only
   * available in `normal` and `bold`.
   *
   * **Initial value**: `normal`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **2**  |  **1**  | **1**  | **12** | **3** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/font-weight
   */
  fontWeight?: CSS.Property.FontWeight | string;
  /**
   * The **`z-index`** CSS property sets the z-order of a positioned element and its descendants or flex items. Overlapping elements with a higher z-index cover those with a lower one.
   *
   * **Initial value**: `auto`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **4** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/z-index
   */
  zIndex?: CSS.Property.ZIndex | string;
}
import * as CSS from 'csstype';

export type StandardCSSProperties = CSS.PropertiesFallback<number | string>;
import { propToStyleFunction } from '../getThemeValue';

const splitProps = (props) => {
  const result = {
    systemProps: {},
    otherProps: {},
  };

  Object.keys(props).forEach((prop) => {
    if (propToStyleFunction[prop]) {
      result.systemProps[prop] = props[prop];
    } else {
      result.otherProps[prop] = props[prop];
    }
  });

  return result;
};

export default function extendSxProp(props) {
  const { sx: inSx, ...other } = props;
  const { systemProps, otherProps } = splitProps(other);

  return {
    ...otherProps,
    sx: { ...systemProps, ...inSx },
  };
}
import { SxProps } from './styleFunc
...[2713 characters omitted]...
                                                         |
| `maxHeight`           | `max-height`                                                                                 | [`maxHeight`](/system/sizing/)                               | none                                                                                    |
| `maxWidth`            | `max-width`                                                                                  | [`maxWidth`](/system/sizing/)                                | none                                                                                    |
| `minHeight`           | `min-height`                                                                                 | [`minHeight`](/system/sizing/)                               | none                                                                                    |
| `minWidth`            | `min-width`                                                                                  | [`minWidth`](/system/sizing/)                                | none                                                                                    |
| `width`               | `width`                                                                                      | [`width`](/system/sizing/#width)                             | none                                                                                    |
| `boxSizing`           | `box-sizing`                                                                                 | [`boxSizing`](/system/sizing/)                               | none                                                                                    |
| `m`, `margin`         | `margin`                                                                                     | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `mb`, `marginBottom`  | `margin-bottom`                                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `ml`, `marginLeft`    | `margin-left`                                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `mr`, `marginRight`   | `margin-right`                                                                               | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `mt`, `marginTop`     | `margin-top`                                                                                 | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `mx`, `marginX`       | `margin-left`, `margin-right`                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `my`, `marginY`       | `margin-top`, `margin-bottom`                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `p`, `padding`        | `padding`                                                                                    | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `pb`, `paddingBottom` | `padding-bottom`                                                                             | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `pl`, `paddingLeft`   | `padding-left`                                                                               | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `pr`, `paddingRight`  | `padding-right`                                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `pt`, `paddingTop`    | `padding-top`                                                                                | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `px`, `paddingX`      | `padding-left`, `padding-right`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `py`, `paddingY`      | `padding-top`, `padding-bottom`                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |
| `typography`          | `font-family`, `font-weight`, `font-size`, `line-height`, `letter-spacing`, `text-transform` | [`typography`](/system/typography/#variant)                  | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `fontFamily`          | `font-family`                                                                                | [`fontFamily`](/system/typography/#font-family)              | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `fontSize`            | `font-size`                                                                                  | [`fontSize`](/system/typography/#font-size)                  | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `fontStyle`           | `font-style`                                                                                 | [`fontStyle`](/system/typography/#font-style)                | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `fontWeight`          | `font-weight`                                                                                | [`fontWeight`](/system/typography/#font-weight)              | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `letterSpacing`       | `letter-spacing`                                                                             | [`letterSpacing`](/system/typography/#letter-spacing)        | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `lineHeight`          | `line-height`                                                                                | [`lineHeight`](/system/typography/#line-height)              | [`theme.typography[value]`](/customization/default-theme/?expand-path=$.typography)     |
| `textAlign`           | `text-align`                                                                                 | [`textAlign`](/system/typography/#text-alignment)            | none                                                                                    |

packages/mui-codemod/src/v5.0.0/box-sx-prop.js:61:  'marginLeft',
packages/mui-codemod/src/v5.0.0/box-sx-prop.js:68:  'paddingLeft',
packages/mui-material/src/MenuList/MenuList.test.js:59:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:68:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:81:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:90:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:103:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:112:      expect(list.style).to.have.property('paddingLeft', expectedPadding);
packages/mui-material/src/MenuList/MenuList.test.js:125:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.test.js:134:      expect(list.style).to.have.property('paddingLeft', '');
packages/mui-material/src/MenuList/MenuList.js:133:          listRef.current.style[theme.direction === 'rtl' ? 'paddingLeft' : 'paddingRight'] =
packages/mui-system/src/Box/Box.d.ts:105:  | 'marginLeft'
packages/mui-system/src/Box/Box.d.ts:112:  | 'paddingLeft'
packages/mui-system/src/spacing.js:59:  'marginLeft',
packages/mui-system/src/spacing.js:76:  'paddingLeft',
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:73:  ml?: StandardCSSProperties['marginLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:87:  mx?: StandardCSSProperties['marginLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:101:  marginX?: StandardCSSProperties['marginLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:187:  pl?: StandardCSSProperties['paddingLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:200:  px?: StandardCSSProperties['paddingLeft'];
packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts:213:  paddingX?: StandardCSSProperties['paddingLeft'];
packages/mui-system/src/spacing.d.ts:25:  | 'marginLeft'
packages/mui-system/src/spacing.d.ts:44:  | 'paddingLeft'

~~~

#### 5. bash

~~~
cd /testbed && cat packages/mui-system/src/styleFunctionSx/styleFunctionSx.test.js; sed -n 1,60p packages/mui-system/src/styleFunctionSx/AliasesCSSProperties.d.ts; grep -nE "^  (margin|padding)" node_modules/csstype/index.d.ts | head -60; grep -rnE "(margin|padding)(Inline|Block)" packages/*/src docs/src docs/pages test/regressions -l | head -20; ls packages/mui-system/src/Box packages/mui-system/test
~~~

**Result 5**

~~~
exit code 2, 0.2s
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
      },
    },
    typography: {
      fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
      fontWeightLight: 300,
      fontSize: 14,
      body1: {
        fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
        fontSize: '1rem',
        letterSpacing: `${round(0.15 / 16)}em`,
        fontWeight: 400,
        lineHeight: 1.5,
      },
      body2: {
        fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
        fontSize: `${14 / 16}rem`,
        letterSpacing: `${round(0.15 / 14)}em`,
        fontWeight: 400,
        lineHeight: 1.43,
      },
    },
  };

  describe('system', () => {
    it('resolves system ', () => {
      const result = styleFunctionSx({
        theme,
        sx: {
          color: 'primary.main',
          bgcolor: 'secondary.main',
          m: 2,
          p: 1,
          fontFamily: 'default',
          fontWeight: 'light',
          fontSize: 'fontSize',
          maxWidth: 'sm',
          displayPrint: 'block',
          border: [1, 2, 3, 4, 5],
        },
      });

      expect(result).to.deep.equal({
        color: 'rgb(0, 0, 255)',
        backgroundColor: 'rgb(0, 255, 0)',
        margin: '20px',
        padding: '10px',
        fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
        fontWeight: 300,
        fontSize: 14,
        maxWidth: 600,
        '@media print': {
          display: 'block',
        },
        '@media (min-width:0px)': { border: '1px solid' },
        '@media (min-width:600px)': { border: '2px solid' },
        '@media (min-width:960px)': { border: '3px solid' },
        '@media (min-width:1280px)': { border: '4px solid' },
        '@media (min-width:1920px)': { border: '5px solid' },
      });
    });

    it('resolves system typography', () => {
      const result = styleFunctionSx({
        theme,
        sx: { typography: ['body2', 'body1'] },
      });

      expect(result).to.deep.equal({
        '@media (min-width:0px)': {
          fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
          fontSize: `${14 / 16}rem`,
          letterSpacing: `${round(0.15 / 14)}em`,
          fontWeight: 400,
          lineHeight: 1.43,
        },
        '@media (min-width:600px)': {
          fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
          fontSize: '1rem',
          letterSpacing: `${round(0.15 / 16)}em`,
          fontWeight: 400,
          lineHeight: 1.5,
        },
      });
    });
  });

  it('resolves non system CSS properties if specified', () => {
    const result = styleFunctionSx({
      theme,
      sx: {
        background: 'rgb(0, 0, 255)',
        '&:hover': {
          backgroundColor: 'primary.main',
          opacity: {
            xs: 0.1,
            sm: 0.2,
            md: 0.3,
            lg: 0.4,
            xl: 0.5,
          },
          translate: ['transform(10px)', 'transform(20px)'],
          border: [1, 2, 3],
          borderColor: (t) => [t.palette.secondary.main, t.palette.primary.main],
        },
      },
    });

    expect(result).to.deep.equal({
      background: 'rgb(0, 0, 255)',
      '&:hover': {
        backgroundColor: 'rgb(0, 0, 255)',
        '@media (min-width:0px)': {
          opacity: 0.1,
          border: '1px solid',
          borderColor: 'rgb(0, 255, 0)',
          translate: 'transform(10px)',
        },
        '@media (min-width:600px)': {
          opacity: 0.2,
          border: '2px solid',
          borderColor: 'rgb(0, 0, 255)',
          translate: 'transform(20px)',
        },
        '@media (min-width:960px)': { opacity: 0.3, border: '3px solid' },
        '@media (min-width:1280px)': { opacity: 0.4 },
        '@media (min-width:1920px)': { opacity: 0.5 },
      },
    });
  });

  describe('breakpoints', () => {
    const breakpointsExpectedResult = {
      '@media (min-width:0px)': { border: '1px solid' },
      '@media (min-width:600px)': { border: '2px solid' },
      '@media (min-width:960px)': { border: '3px solid' },
      '@media (min-width:1280px)': { border: '4px solid' },
      '@media (min-width:1920px)': { border: '5px solid' },
    };

    it('resolves breakpoints array', () => {
      const result = styleFunctionSx({
        theme,
        sx: { border: [1, 2, 3, 4, 5] },
      });

      expect(result).to.deep.equal(breakpointsExpectedResult);
    });

    it('resolves breakpoints object', () => {
      const result = styleFunctionSx({
        theme,
        sx: {
          border: {
            xs: 1,
            sm: 2,
            md: 3,
            lg: 4,
            xl: 5,
          },
        },
      });

      expect(result).to.deep.equal(breakpointsExpectedResult);
    });

    it('merges multiple breakpoints object', () => {
      const result = styleFunctionSx({
        theme,
        sx: { m: [1, 2, 3], p: [5, 6, 7] },
      });

      expect(result).to.deep.equal({
        '@media (min-width:0px)': { padding: '50px', margin: '10px' },
        '@media (min-width:600px)': { padding: '60px', margin: '20px' },
        '@media (min-width:960px)': { padding: '70px', margin: '30px' },
      });
    });

    it('writes breakpoints in correct order', () => {
      const result = styleFunctionSx({
        theme,
        sx: { m: { md: 1, lg: 2 }, p: { xs: 0, sm: 1, md: 2 } },
      });

      // Test the order
      expect(Object.keys(result)).to.deep.equal([
        '@media (min-width:0px)',
        '@media (min-width:600px)',
        '@media (min-width:960px)',
        '@media (min-width:1280px)',
      ]);

      expect(result).to.deep.equal({
        '@media (min-width:0px)': { padding: '0px' },
        '@media (min-width:600px)': { padding: '10px' },
        '@media (min-width:960px)': { padding: '20px', margin: '10px' },
        '@media (min-width:1280px)': { margin: '20px' },
      });
    });
  });

  describe('theme callback', () => {
    it('works on CSS properties', () => {
      const result = styleFunctionSx({
        theme,
        sx: {
          background: (t) => t.palette.primary.main,
        },
      });

      // Test the order
      expect(result).to.deep.equal({ background: 'rgb(0, 0, 255)' });
    });

    it('works on pseudo selectors', () => {
      const result = styleFunctionSx({
        theme,
        sx: {
          ':hover': (t) => ({ background: t.palette.primary.main }),
        },
      });

      // Test the order
      expect(result).to.deep.equal({ ':hover': { background: 'rgb(0, 0, 255)' } });
    });

    it('works on nested selectors', () => {
      const result = styleFunctionSx({
        theme,
        sx: {
          '& .test-classname': (t) => ({ background: t.palette.primary.main }),
        },
      });

      // Test the order
      expect(result).to.deep.equal({ '& .test-classname': { background: 'rgb(0, 0, 255)' } });
    });
  });
});
import { StandardCSSProperties } from './StandardCssProperties';

export interface AliasesCSSProperties {
  /**
   * The **`background-color`** CSS property sets the background color of an element.
   *
   * **Initial value**: `transparent`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **4** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/background-color
   */
  bgcolor?: StandardCSSProperties['backgroundColor'];
  /**
   * The **`margin`** CSS property sets the margin on all four sides of an element. It is a shorthand for `margin-top`, `margin-right`, `margin-bottom`, and `margin-left`.
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **3** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/margin
   */
  m?: StandardCSSProperties['margin'];
  /**
   * The **`margin-top`** CSS property sets the margin on the top of an element. A positive value places it farther from its neighbors, while a negative value places it closer.
   *
   * **Initial value**: `0`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **3** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/margin-top
   */
  mt?: StandardCSSProperties['marginTop'];
  /**
   * The **`margin-right`** CSS property sets the margin on the right side of an element. A positive value places it farther from its neighbors, while a negative value places it closer.
   *
   * **Initial value**: `0`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **3** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/margin-right
   */
  mr?: StandardCSSProperties['marginRight'];
  /**
   * The **`margin-bottom`** CSS property sets the margin on the bottom of an element. A positive value places it farther from its neighbors, while a negative value places it closer.
   *
   * **Initial value**: `0`
   *
   * | Chrome | Firefox | Safari |  Edge  |  IE   |
   * | :----: | :-----: | :----: | :----: | :---: |
   * | **1**  |  **1**  | **1**  | **12** | **3** |
   *
   * @see https://developer.mozilla.org/docs/Web/CSS/margin-bottom
   */
2600:  marginBlock?: Property.MarginBlock<TLength>;
2614:  marginBlockEnd?: Property.MarginBlockEnd<TLength>;
2628:  marginBlockStart?: Property.MarginBlockStart<TLength>;
2642:  marginBottom?: Property.MarginBottom<TLength>;
2656:  marginInline?: Property.MarginInline<TLength>;
2671:  marginInlineEnd?: Property.MarginInlineEnd<TLength>;
2686:  marginInlineStart?: Property.MarginInlineStart<TLength>;
2700:  marginLeft?: Property.MarginLeft<TLength>;
2714:  marginRight?: Property.MarginRight<TLength>;
2728:  marginTop?: Property.MarginTop<TLength>;
3498:  paddingBlock?: Property.PaddingBlock<TLength>;
3512:  paddingBlockEnd?: Property.PaddingBlockEnd<TLength>;
3526:  paddingBlockStart?: Property.PaddingBlockStart<TLength>;
3540:  paddingBottom?: Property.PaddingBottom<TLength>;
3554:  paddingInline?: Property.PaddingInline<TLength>;
3569:  paddingInlineEnd?: Property.PaddingInlineEnd<TLength>;
3584:  paddingInlineStart?: Property.PaddingInlineStart<TLength>;
3598:  paddingLeft?: Property.PaddingLeft<TLength>;
3612:  paddingRight?: Property.PaddingRight<TLength>;
3626:  paddingTop?: Property.PaddingTop<TLength>;
5568:  margin?: Property.Margin<TLength>;
5670:  padding?: Property.Padding<TLength>;
14373:  margin?: Property.Margin<TLength>;
14475:  padding?: Property.Padding<TLength>;
/usr/bin/ls: cannot access 'packages/mui-system/test': No such file or directory
packages/mui-system/src/Box:
Box.d.ts
Box.js
Box.spec.tsx
Box.test.js
index.d.ts
index.js

~~~

#### 6. bash

~~~
cd /testbed && cat packages/mui-system/src/Box/Box.spec.tsx packages/mui-system/src/index.spec.tsx packages/mui-system/src/styleFunctionSx/extendSxProp.test.js; grep -n "should support full version\|should support string values\|describe('\(margin\|padding\)'\|conditionally" packages/mui-system/src/spacing.test.js; ls docs/src/pages/system/properties docs/src/pages/system/spacing; tail -5 docs/src/pages/system/spacing/spacing.md; grep -n "spacing" packages/mui-system/src/index.d.ts
~~~

**Result 6**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { Box, Theme } from '@mui/system';

interface TestProps {
  test?: string;
}

function Test(props: TestProps) {
  const { test, ...other } = props;
  return <span {...other}>{test}</span>;
}

function ResponsiveTest() {
  <Box sx={{ p: [2, 3, 4] }} />;
  <Box sx={{ p: { xs: 2, sm: 3, md: 4 } }} />;
  // @ts-expect-error value for the breakpoint should be valid
  <Box sx={{ p: { xs: 2, sm: { you: "are dealing with 'any' here" }, md: 4 } }} />;
  <Box sx={{ fontSize: [12, 18, 24] }}>Array API</Box>;
  <Box
    sx={{
      fontSize: {
        xs: 12,
        sm: 18,
        md: 24,
      },
    }}
  >
    Object API
  </Box>;
}

function GapTest() {
  <Box
    sx={{
      width: '100%',
      display: 'flex',
      alignItems: 'center',
      flex: '1 0',
      gap: '16px',
    }}
  >
    Gap
  </Box>;
}

function ComponentPropTest() {
  <Box component="img" src="https://mui.com/" alt="Material UI" />;
  <Box component={Test} test="Test string" />;
  <Box maxWidth={(theme: Theme) => theme.breakpoints.values.sm} />;
}

function ThemeCallbackTest() {
  <Box sx={{ background: (theme) => theme.palette.primary.main }} />;
  <Box sx={{ ':hover': (theme) => ({ background: theme.palette.primary.main }) }} />;
  <Box sx={{ '& .some-class': (theme) => ({ background: theme.palette.primary.main }) }} />;
}
import { compose, spacing, style, breakpoints } from '@mui/system';
import * as React from 'react';
import styled from 'styled-components';

function composeTest() {
  function first(props: { color: string }) {
    return {};
  }

  function second(props: { spacing: number }) {
    return {};
  }

  const styler = compose(first, second);
  // @ts-expect-error missing `spacing`
  styler({ color: 'test' });
  // @ts-expect-error missing `color`
  styler({ spacing: 1 });
  styler({ color: 'test', spacing: 1 });

  // filterProps should exist
  styler.filterProps;
}

/**
 * Testing inference of TypeScript + styled-components + @mui/system
 */
function interopTest() {
  const mixin = style({ prop: 'color' });
  // built-in style function
  const SystemSpacingBox = styled.div`
    ${spacing}
    ${mixin}
  `;
  <SystemSpacingBox m={2} />;
}

function breakpointsTest() {
  function styleFunction(props: { color?: string }) {
    return {};
  }

  const styler = breakpoints(styleFunction);
  // Allows styleFunction props
  styler({ color: 'red' });
}

function styleTransformTest() {
  // styles's implementation does support this kind of transform
  style({
    prop: 'vSpacing',
    cssProperty: false,
    transform: (value) => ({
      '& > :not(:last-child)': {
        marginBottom: value as string,
      },
    }),
  });
}
import { expect } from 'chai';
import extendSxProp from './extendSxProp';

describe('extendSxProp', () => {
  it('should add system props in the sx prop', () => {
    expect(extendSxProp({ mb: 2, mt: [1, 2, 3] })).to.deep.equal({
      sx: {
        mb: 2,
        mt: [1, 2, 3],
      },
    });
  });

  it('should merge system props with the sx prop', () => {
    expect(extendSxProp({ mb: 2, mt: [1, 2, 3], sx: { mr: 2, mb: 1 } })).to.deep.equal({
      sx: {
        mb: 1,
        mt: [1, 2, 3],
        mr: 2,
      },
    });
  });

  it('should not process non system props', () => {
    expect(extendSxProp({ ariaLabel: 'label', sx: { mr: 2, mb: 1 } })).to.deep.equal({
      sx: {
        mr: 2,
        mb: 1,
      },
      ariaLabel: 'label',
    });
  });
});
157:    it('should support full version', () => {
173:    it('should support string values', () => {
183:  describe('margin', () => {
335:    it('should support full version', () => {
351:    it('should support string values', () => {
361:  describe('padding', () => {
513:    it('should support full version', () => {
529:    it('should support string values', () => {
539:  it('should allow to conditionally set a value', () => {
docs/src/pages/system/properties:
properties-pt.md
properties-zh.md
properties.md

docs/src/pages/system/spacing:
Demo.js
Demo.tsx
Demo.tsx.preview
HorizontalCentering.js
HorizontalCentering.tsx
HorizontalCentering.tsx.preview
spacing-pt.md
spacing-zh.md
spacing.md

```diff
-<Box sx={{ px: 2 }} />
+<Box sx={{ paddingX: 2 }} />
```
113:export * from './spacing';

~~~

#### 7. edit

~~~
{
 "path": "packages/mui-system/src/spacing.test.js",
 "old": "  it('should allow to conditionally set a value', () => {",
 "new": "  describe('logical properties', () => {\n    const suffixes = [\n      'Inline',\n      'InlineStart',\n      'InlineEnd',\n      'Block',\n      'BlockStart',\n      'BlockEnd',\n    ];\n\n    [\n      { name: 'margin', styleFunction: margin, other: padding },\n      { name: 'padding', styleFunction: padding, other: margin },\n    ].forEach(({ name, styleFunction, other }) => {\n      suffixes.forEach((suffix) => {\n        const prop = `${name}${suffix}`;\n\n        it(`should apply the spacing to ${prop}`, () => {\n          [spacing, styleFunction].forEach((fn) => {\n            expect(fn({ [prop]: 2 })).to.deep.equal({ [prop]: 16 });\n            expect(fn({ [prop]: 0 })).to.deep.equal({ [prop]: 0 });\n            expect(fn({ [prop]: -1 })).to.deep.equal({ [prop]: -8 });\n            expect(fn({ [prop]: '10px' })).to.deep.equal({ [prop]: '10px' });\n            expect(fn({ [prop]: undefined })).to.deep.equal({ [prop]: undefined });\n            expect(fn({ theme: { spacing: ['1em', '2em'] }, [prop]: 1 })).to.deep.equal({\n              [prop]: '2em',\n            });\n            expect(fn({ [prop]: [1, 2] })).to.deep.equal({\n              '@media (min-width:0px)': { [prop]: 8 },\n              '@media (min-width:600px)': { [prop]: 16 },\n            });\n            expect(fn.filterProps).to.include(prop);\n            expect(fn.propTypes).to.have.property(prop);\n          });\n          expect(other({ [prop]: 2 })).to.deep.equal({});\n        });\n      });\n    });\n  });\n\n  it('should allow to conditionally set a value', () => {"
}
~~~

**Result 7**

~~~
Edited packages/mui-system/src/spacing.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/mui-system/src/styleFunctionSx/styleFunctionSx.test.js",
 "old": "    it('resolves system typography', () => {",
 "new": "    it('resolves logical padding and margin with the theme spacing', () => {\n      expect(\n        styleFunctionSx({ theme: { spacing: 8 }, sx: { paddingInlineStart: 2 } }),\n      ).to.deep.equal({ paddingInlineStart: 16 });\n\n      expect(\n        styleFunctionSx({\n          theme,\n          sx: { marginBlock: 1, '&:hover': { marginInlineEnd: () => 2, paddingBlock: '3px' } },\n        }),\n      ).to.deep.equal({\n        marginBlock: '10px',\n        '&:hover': { marginInlineEnd: '20px', paddingBlock: '3px' },\n      });\n    });\n\n    it('resolves system typography', () => {"
}
~~~

**Result 8**

~~~
Edited packages/mui-system/src/styleFunctionSx/styleFunctionSx.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/mui-system/src/Box/Box.spec.tsx",
 "old": "function ComponentPropTest() {",
 "new": "function LogicalSpacingTest() {\n  <Box sx={{ paddingInlineStart: 2, marginBlock: [1, 2] }} />;\n  <Box marginInline={2} marginInlineStart={2} marginInlineEnd={2} />;\n  <Box marginBlock={2} marginBlockStart={2} marginBlockEnd=\"auto\" />;\n  <Box paddingInline={2} paddingInlineStart={2} paddingInlineEnd={2} />;\n  <Box paddingBlock={2} paddingBlockStart={[1, 2]} paddingBlockEnd={{ xs: 1, sm: 2 }} />;\n}\n\nfunction ComponentPropTest() {"
}
~~~

**Result 9**

~~~
Edited packages/mui-system/src/Box/Box.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/mui-system/src/index.spec.tsx",
 "old": "  <SystemSpacingBox m={2} />;\n",
 "new": "  <SystemSpacingBox m={2} />;\n  <SystemSpacingBox paddingInlineStart={2} marginBlock={2} />;\n"
}
~~~

**Result 10**

~~~
Edited packages/mui-system/src/index.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/mui-system/src/spacing.test.js packages/mui-system/src/styleFunctionSx/styleFunctionSx.test.js 2>&1 | grep -vE \"^\\s+at \" | head -90; cd packages/mui-system && time npx tsc -p tsconfig.json --noEmit | head -30",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 124 (went idle without ending and was stopped), 94.8s
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  .....................................!!!!!!!!!!!!..!....
  ....

  47 passing (150ms)
  13 failing

  1) system spacing
       logical properties
         should apply the spacing to marginInline:

      AssertionError: expected {} to deeply equal { marginInline: 16 }
      + expected - actual

      -{}
      +{
      +  "marginInline": 16
      +}


  2) system spacing
       logical properties
         should apply the spacing to marginInlineStart:

      AssertionError: expected {} to deeply equal { marginInlineStart: 16 }
      + expected - actual

      -{}
      +{
      +  "marginInlineStart": 16
      +}


  3) system spacing
       logical properties
         should apply the spacing to marginInlineEnd:

      AssertionError: expected {} to deeply equal { marginInlineEnd: 16 }
      + expected - actual

      -{}
      +{
      +  "marginInlineEnd": 16
      +}


  4) system spacing
       logical properties
         should apply the spacing to marginBlock:

      AssertionError: expected {} to deeply equal { marginBlock: 16 }
      + expected - actual

      -{}
      +{
      +  "marginBlock": 16
      +}


  5) system spacing
       logical properties
         should apply the spacing to marginBlockStart:

      AssertionError: expected {} to deeply equal { marginBlockStart: 16 }
      + expected - actual

      -{}
      +{
      +  "marginBlockStart": 16
      +}


  6) system spacing
       logical properties
         should apply the spacing to marginBlockEnd:

      AssertionError: expected {} to deeply equal { marginBlockEnd: 16 }
      + expected - actual

      -{}
      +{
      +  "marginBlockEnd": 16
      +}


../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
src/Box/Box.spec.tsx(48,3): error TS2769: No overload matches this call.
  Overload 1 of 2, '(props: { component: ElementType<any>; } & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>): Element', gave the following error.
    Property 'component' is missing in type '{ marginInline: number; marginInlineStart: number; marginInlineEnd: number; }' but required in type '{ component: ElementType<any>; }'.
  Overload 2 of 2, '(props: DefaultComponentProps<BoxTypeMap<{}, "div">>): Element', gave the following error.
    Type '{ marginInline: number; marginInlineStart: number; marginInlineEnd: number; }' is not assignable to type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
      Property 'marginInline' does not exist on type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
src/Box/Box.spec.tsx(49,3): error TS2769: No overload matches this call.
  Overload 1 of 2, '(props: { component: ElementType<any>; } & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>): Element', gave the following error.
    Property 'component' is missing in type '{ marginBlock: number; marginBlockStart: number; marginBlockEnd: string; }' but required in type '{ component: ElementType<any>; }'.
  Overload 2 of 2, '(props: DefaultComponentProps<BoxTypeMap<{}, "div">>): Element', gave the following error.
    Type '{ marginBlock: number; marginBlockStart: number; marginBlockEnd: string; }' is not assignable to type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
      Property 'marginBlock' does not exist on type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
src/Box/Box.spec.tsx(50,3): error TS2769: No overload matches this call.
  Overload 1 of 2, '(props: { component: ElementType<any>; } & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>): Element', gave the following error.
    Property 'component' is missing in type '{ paddingInline: number; paddingInlineStart: number; paddingInlineEnd: number; }' but required in type '{ component: ElementType<any>; }'.
  Overload 2 of 2, '(props: DefaultComponentProps<BoxTypeMap<{}, "div">>): Element', gave the following error.
    Type '{ paddingInline: number; paddingInlineStart: number; paddingInlineEnd: number; }' is not assignable to type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
      Property 'paddingInline' does not exist on type 'IntrinsicAttributes & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>'.
src/Box/Box.spec.tsx(51,3): error TS2769: No overload matches this call.
  Overload 1 of 2, '(props: { component: ElementType<any>; } & SystemProps<Theme> & { children?: ReactNode; component?: ElementType<any> | undefined; ref?: Ref<...> | undefined; sx?: SxProps<...> | undefined; } & Omit<...>): Element', gave the following error.

real	0m14.127s
user	0m18.666s
sys	0m1.142s

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new tests fail for the issue's reason, both at runtime and in the types. Next is the fix.
~~~

#### 12. edit

~~~
{
 "path": "packages/mui-system/src/spacing.js",
 "old": "  'marginY',\n];",
 "new": "  'marginY',\n  'marginInline',\n  'marginInlineStart',\n  'marginInlineEnd',\n  'marginBlock',\n  'marginBlockStart',\n  'marginBlockEnd',\n];"
}
~~~

**Result 12**

~~~
Edited packages/mui-system/src/spacing.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/mui-system/src/spacing.js",
 "old": "  'paddingY',\n];",
 "new": "  'paddingY',\n  'paddingInline',\n  'paddingInlineStart',\n  'paddingInlineEnd',\n  'paddingBlock',\n  'paddingBlockStart',\n  'paddingBlockEnd',\n];"
}
~~~

**Result 13**

~~~
Edited packages/mui-system/src/spacing.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/mui-system/src/spacing.js",
 "old": "with only 28 items,",
 "new": "with only 40 items,"
}
~~~

**Result 14**

~~~
Edited packages/mui-system/src/spacing.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/mui-system/src/spacing.d.ts",
 "old": "  | 'marginY'\n",
 "new": "  | 'marginY'\n  | 'marginInline'\n  | 'marginInlineStart'\n  | 'marginInlineEnd'\n  | 'marginBlock'\n  | 'marginBlockStart'\n  | 'marginBlockEnd'\n"
}
~~~

**Result 15**

~~~
Edited packages/mui-system/src/spacing.d.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/mui-system/src/spacing.d.ts",
 "old": "  | 'paddingY'\n",
 "new": "  | 'paddingY'\n  | 'paddingInline'\n  | 'paddingInlineStart'\n  | 'paddingInlineEnd'\n  | 'paddingBlock'\n  | 'paddingBlockStart'\n  | 'paddingBlockEnd'\n"
}
~~~

**Result 16**

~~~
Edited packages/mui-system/src/spacing.d.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/mui-system/src/Box/Box.d.ts",
 "old": "  | 'marginY'\n",
 "new": "  | 'marginY'\n  | 'marginInline'\n  | 'marginInlineStart'\n  | 'marginInlineEnd'\n  | 'marginBlock'\n  | 'marginBlockStart'\n  | 'marginBlockEnd'\n"
}
~~~

**Result 17**

~~~
Edited packages/mui-system/src/Box/Box.d.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/mui-system/src/Box/Box.d.ts",
 "old": "  | 'paddingY'\n",
 "new": "  | 'paddingY'\n  | 'paddingInline'\n  | 'paddingInlineStart'\n  | 'paddingInlineEnd'\n  | 'paddingBlock'\n  | 'paddingBlockStart'\n  | 'paddingBlockEnd'\n"
}
~~~

**Result 18**

~~~
Edited packages/mui-system/src/Box/Box.d.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "docs/src/pages/system/properties/properties.md",
 "old": "| `p`, `padding`        | `padding`                                                                                    | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n",
 "new": "| `marginInline`        | `margin-inline`                                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `marginInlineStart`   | `margin-inline-start`                                                                        | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `marginInlineEnd`     | `margin-inline-end`                                                                          | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `marginBlock`         | `margin-block`                                                                               | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `marginBlockStart`    | `margin-block-start`                                                                         | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `marginBlockEnd`      | `margin-block-end`                                                                           | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `p`, `padding`        | `padding`                                                                                    | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n"
}
~~~

**Result 19**

~~~
Edited docs/src/pages/system/properties/properties.md (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "docs/src/pages/system/properties/properties.md",
 "old": "| `typography`          | `font-family`, ",
 "new": "| `paddingInline`       | `padding-inline`                                                                             | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `paddingInlineStart`  | `padding-inline-start`                                                                       | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `paddingInlineEnd`    | `padding-inline-end`                                                                         | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `paddingBlock`        | `padding-block`                                                                              | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `paddingBlockStart`   | `padding-block-start`                                                                        | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `paddingBlockEnd`     | `padding-block-end`                                                                          | [`spacing`](/system/spacing/)                                | [`theme.spacing(value)`](/customization/default-theme/?expand-path=$.spacing)           |\n| `typography`          | `font-family`, "
}
~~~

**Result 20**

~~~
Edited docs/src/pages/system/properties/properties.md (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/mui-system/src/**/*.test.{js,ts,tsx}' 2>&1 | tail -30; npx prettier --check $(git diff --name-only | grep -v \"package.json\\|yarn.lock\"); npx eslint --ext .js,.ts,.tsx packages/mui-system/src/spacing.js packages/mui-system/src/spacing.d.ts packages/mui-system/src/Box; git diff --stat",
 "timeout_s": 600
}
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed/packages/mui-system && npx tsc -p tsconfig.json --noEmit | grep -v \"^ \" | cut -c1-200; cd ../mui-material && npx tsc -p tsconfig.json --noEmit | grep \"^src\" | cut -c1-250 | head",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 15.4s
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ....,,,.................................................
  ........................................................
  ........................................................
  ........................................................
  ................

  237 passing (557ms)
  3 pending

Checking formatting...
[warn] packages/mui-system/src/spacing.test.js
[warn] Code style issues found in the above file(s). Forgot to run Prettier?
 docs/src/pages/system/properties/properties.md     |    12 +
 package.json                                       |     9 +-
 packages/mui-system/src/Box/Box.d.ts               |    12 +
 packages/mui-system/src/Box/Box.spec.tsx           |     8 +
 packages/mui-system/src/index.spec.tsx             |     1 +
 packages/mui-system/src/spacing.d.ts               |    12 +
 packages/mui-system/src/spacing.js                 |    14 +-
 packages/mui-system/src/spacing.test.js            |    40 +
 .../src/styleFunctionSx/styleFunctionSx.test.js    |    16 +
 yarn.lock                                          | 30880 ++++++++++---------
 10 files changed, 16363 insertions(+), 14641 deletions(-)

~~~

**Result 22**

~~~
exit code 0, 37.0s
../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.

~~~

**Assistant**

~~~
Everything passes, so I'll just fix the formatting of the new test file.
~~~

#### 23. edit

~~~
{
 "path": "packages/mui-system/src/spacing.test.js",
 "old": "    const suffixes = [\n      'Inline',\n      'InlineStart',\n      'InlineEnd',\n      'Block',\n      'BlockStart',\n      'BlockEnd',\n    ];",
 "new": "    const suffixes = ['Inline', 'InlineStart', 'InlineEnd', 'Block', 'BlockStart', 'BlockEnd'];"
}
~~~

**Result 23**

~~~
Edited packages/mui-system/src/spacing.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
cd /testbed && npx prettier --check packages/mui-system/src/spacing.test.js && NODE_ENV=test npx mocha --exit packages/mui-system/src/spacing.test.js 2>&1 | tail -4
~~~

**Result 24**

~~~
exit code 0, 4.4s
Checking formatting...
All matched files use Prettier code style!
  .................................................

  49 passing (46ms)


~~~

**Assistant**

~~~
Logical margin and padding properties now go through `theme.spacing`, so `sx={{ paddingInlineStart: 2 }}` gives `16px` with the default theme. All `mui-system` tests pass. Type-checking `mui-system` and `mui-material` shows no errors in their source. The errors that remain for `mui-system` are in third-party typings under `node_modules` and were there before the fix.

**What changed**
- **Runtime (`packages/mui-system/src/spacing.js`)**: I added the inline and block forms of `margin` and `padding`, each with its `Start` and `End` variants (12 properties). They behave like the existing spacing properties, including negative numbers, breakpoints, array or function themes, and strings passed through unchanged.
- **Types (`spacing.d.ts`, `Box/Box.d.ts`)**: the same 12 names are now accepted, so they also work as direct props, e.g. `<Box paddingInlineStart={2} />`.
- **Docs (`properties.md`)**: the new properties are in the system properties table. I only updated the English page, not the `-zh` and `-pt` versions.

I also added runtime and type tests for all 12 properties and the issue's own example. They failed before the fix and pass now.

**Upgrade impact:** anyone already passing plain numbers to these properties as pixels will see larger values, since `2` goes from `2px` to `16px`. That is what the issue asks for, but it's worth a changelog line. Writing the value as a string, such as `'2px'`, keeps the old result.
~~~

Session completed.
