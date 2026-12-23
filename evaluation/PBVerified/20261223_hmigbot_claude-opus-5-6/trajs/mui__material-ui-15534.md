# mui__material-ui-15534

Local evaluation result: resolved.

Submitted patch SHA-256: `af440b4a199b45a95ae0232e9c87c1cc656d6efc30f9c89764e0a67176f3735f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short | head && grep -rnE "'&?\\$?(disabled|\\$)|^\s+(disabled|focusVisible|focused|selected|error|checked|expanded|active|completed|required): \{|&\\$" packages/material-ui/src packages/material-ui-lab/src --include=*.js | grep -v test.js; ls packages/material-ui-styles/src/createGenerateClassName; cat packages/material-ui-styles/src/createGenerateClassName/*.js
~~~

**Result 1**

~~~
exit code 0, 0.5s
02f135da5 [Portal] Migrate to React hooks (#15399)
723997744 [Transition] Fix false-positive ref warning (#15526)
3c48ab95e [docs] Improve v3 migration guide (#15527)
7869aac11 [docs] Fix outdated links & demos (#15521)
8dc12394a [TablePagination] Use OverridableComponent in TypeScript declarations (#15517)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:24:      '&$expanded': {
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:27:      '&$focused': {
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:30:      '&$disabled': {
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:35:    expanded: {},
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:37:    focused: {},
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:39:    disabled: {},
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:46:      '&$expanded': {
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:60:      '&$expanded': {
packages/material-ui/src/Button/Button.js:31:      '&$disabled': {
packages/material-ui/src/Button/Button.js:35:    '&$disabled': {
packages/material-ui/src/Button/Button.js:78:    '&$disabled': {
packages/material-ui/src/Button/Button.js:107:    '&$disabled': {
packages/material-ui/src/Button/Button.js:116:    '&$focusVisible': {
packages/material-ui/src/Button/Button.js:122:    '&$disabled': {
packages/material-ui/src/Button/Button.js:133:      '&$disabled': {
packages/material-ui/src/Button/Button.js:163:  focusVisible: {},
packages/material-ui/src/Button/Button.js:165:  disabled: {},
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:21:    '&$iconOnly': {
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:24:    '&$selected': {
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:30:  selected: {},
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:48:    '&$iconOnly': {
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:52:    '&$selected': {
packages/material-ui/src/Step/Step.js:29:  completed: {},
packages/material-ui/src/InputBase/InputBase.js:44:      '&$disabled': {
packages/material-ui/src/InputBase/InputBase.js:52:    focused: {},
packages/material-ui/src/InputBase/InputBase.js:54:    disabled: {},
packages/material-ui/src/InputBase/InputBase.js:60:    error: {},
packages/material-ui/src/InputBase/InputBase.js:113:      '&$disabled': {
packages/material-ui/src/Switch/Switch.js:43:    '&$checked': {
packages/material-ui/src/Switch/Switch.js:46:    '&$disabled': {
packages/material-ui/src/Switch/Switch.js:49:    '&$checked + $track': {
packages/material-ui/src/Switch/Switch.js:52:    '&$disabled + $track': {
packages/material-ui/src/Switch/Switch.js:58:    '&$checked': {
packages/material-ui/src/Switch/Switch.js:64:    '&$disabled': {
packages/material-ui/src/Switch/Switch.js:67:    '&$checked + $track': {
packages/material-ui/src/Switch/Switch.js:70:    '&$disabled + $track': {
packages/material-ui/src/Switch/Switch.js:77:    '&$checked': {
packages/material-ui/src/Switch/Switch.js:83:    '&$disabled': {
packages/material-ui/src/Switch/Switch.js:86:    '&$checked + $track': {
packages/material-ui/src/Switch/Switch.js:89:    '&$disabled + $track': {
packages/material-ui/src/Switch/Switch.js:95:  checked: {},
packages/material-ui/src/Switch/Switch.js:97:  disabled: {},
packages/material-ui/src/InputLabel/InputLabel.js:18:  focused: {},
packages/material-ui/src/InputLabel/InputLabel.js:20:  disabled: {},
packages/material-ui/src/InputLabel/InputLabel.js:22:  error: {},
packages/material-ui/src/InputLabel/InputLabel.js:24:  required: {},
packages/material-ui/src/InputLabel/InputLabel.js:61:    '&$marginDense': {
packages/material-ui/src/InputLabel/InputLabel.js:64:    '&$shrink': {
packages/material-ui/src/InputLabel/InputLabel.js:66:      '&$marginDense': {
packages/material-ui/src/InputLabel/InputLabel.js:77:    '&$marginDense': {
packages/material-ui/src/InputLabel/InputLabel.js:80:    '&$shrink': {
packages/material-ui/src/Radio/Radio.js:20:  checked: {},
packages/material-ui/src/Radio/Radio.js:22:  disabled: {},
packages/material-ui/src/Radio/Radio.js:25:    '&$checked': {
packages/material-ui/src/Radio/Radio.js:35:    '&$disabled': {
packages/material-ui/src/Radio/Radio.js:41:    '&$checked': {
packages/material-ui/src/Radio/Radio.js:51:    '&$disabled': {
packages/material-ui/src/internal/SwitchBase.js:14:  checked: {},
packages/material-ui/src/internal/SwitchBase.js:15:  disabled: {},
packages/material-ui/src/TableRow/TableRow.js:15:    '&$selected': {
packages/material-ui/src/TableRow/TableRow.js:21:    '&$hover:hover': {
packages/material-ui/src/TableRow/TableRow.js:29:  selected: {},
packages/material-ui/src/InputAdornment/InputAdornment.js:20:    '&$positionStart': {
packages/material-ui/src/FormHelperText/FormHelperText.js:18:    '&$disabled': {
packages/material-ui/src/FormHelperText/FormHelperText.js:21:    '&$error': {
packages/material-ui/src/FormHelperText/FormHelperText.js:26:  error: {},
packages/material-ui/src/FormHelperText/FormHelperText.js:28:  disabled: {},
packages/material-ui/src/FormHelperText/FormHelperText.js:38:  focused: {},
packages/material-ui/src/FormHelperText/FormHelperText.js:42:  required: {},
packages/material-ui/src/StepIcon/StepIcon.js:14:    '&$active': {
packages/material-ui/src/StepIcon/StepIcon.js:17:    '&$completed': {
packages/material-ui/src/StepIcon/StepIcon.js:20:    '&$error': {
packages/material-ui/src/StepIcon/StepIcon.js:31:  active: {},
packages/material-ui/src/StepIcon/StepIcon.js:33:  completed: {},
packages/material-ui/src/StepIcon/StepIcon.js:35:  error: {},
packages/material-ui/src/TableSortLabel/TableSortLabel.js:29:    '&$active': {
packages/material-ui/src/TableSortLabel/TableSortLabel.js:39:  active: {}
...[11783 characters omitted]...
    key: 'key',
        },
        {
          options: {
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          options: {
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-2',
    );
  });

  it('should work without a classNamePrefix', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {},
        },
      ),
      'root-1',
    );
  });

  it('should generate global class names', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {
            name: 'MuiButton',
            theme: {},
          },
        },
      ),
      'MuiButton-root',
    );
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {
            name: 'MuiButton',
            theme: {
              [nested]: true,
            },
          },
        },
      ),
      'MuiButton-root-2',
    );
  });

  describe('production', () => {
    // Only run the test on node.
    if (!/jsdom/.test(window.navigator.userAgent)) {
      return;
    }

    let nodeEnv;
    const env = process.env;

    before(() => {
      nodeEnv = env.NODE_ENV;
      env.NODE_ENV = 'production';
      consoleErrorMock.spy();
    });

    after(() => {
      env.NODE_ENV = nodeEnv;
      consoleErrorMock.reset();
    });

    it('should output a short representation', () => {
      const generateClassName = createGenerateClassName();
      assert.strictEqual(
        generateClassName(
          { key: 'root' },
          {
            options: {},
          },
        ),
        'jss1',
      );
    });

    it('should use the seed', () => {
      const generateClassName = createGenerateClassName({
        seed: 'dark',
      });
      assert.strictEqual(
        generateClassName(
          { key: 'root' },
          {
            options: {},
          },
        ),
        'dark-jss1',
      );
    });
  });
});
import warning from 'warning';
import hash from '@emotion/hash';

function safePrefix(classNamePrefix) {
  const prefix = String(classNamePrefix);
  warning(prefix.length < 256, `Material-UI: the class name prefix is too long: ${prefix}.`);
  return prefix;
}

const themeHashCache = {};

/**
 * Beta feature.
 *
 * This is an alternative to createGenerateClassName.js.
 * Instead of using a index counter, it hash the style sheets to generate the class name.
 * The class name call order invariant. With this property, we can cache the style sheets on the server.
 */
export default function createGenerateClassNameHash(options = {}) {
  const { dangerouslyUseGlobalCSS = false, productionPrefix = 'jss', seed = '' } = options;
  let ruleCounter = 0;

  return (rule, styleSheet) => {
    const isStatic = !styleSheet.options.link;

    if (dangerouslyUseGlobalCSS && styleSheet && styleSheet.options.name && isStatic) {
      return `${safePrefix(styleSheet.options.name)}-${rule.key}`;
    }

    let suffix;

    // It's a static rule.
    if (isStatic) {
      let themeHash = themeHashCache[styleSheet.options.theme];
      if (!themeHash) {
        themeHash = hash(JSON.stringify(styleSheet.options.theme));
        themeHashCache[styleSheet.theme] = themeHash;
      }
      const raw = styleSheet.rules.raw[rule.key];
      suffix = hash(`${themeHash}${rule.key}${JSON.stringify(raw)}`);
    }

    if (!suffix) {
      ruleCounter += 1;
      warning(
        ruleCounter < 1e10,
        [
          'Material-UI: you might have a memory leak.',
          'The ruleCounter is not supposed to grow that much.',
        ].join(''),
      );

      suffix = ruleCounter;
    }

    if (process.env.NODE_ENV === 'production') {
      return `${productionPrefix}${seed}${suffix}`;
    }

    // Help with debuggability.
    if (styleSheet.options.classNamePrefix) {
      return `${safePrefix(styleSheet.options.classNamePrefix)}-${rule.key}-${seed}${suffix}`;
    }

    return `${rule.key}-${seed}${suffix}`;
  };
}
import { assert } from 'chai';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import createGenerateClassNameHash from './createGenerateClassNameHash';

describe('createGenerateClassNameHash', () => {
  const generateClassName = createGenerateClassNameHash();
  const generateClassNameGlobal = createGenerateClassNameHash({ dangerouslyUseGlobalCSS: true });

  describe('dangerouslyUseGlobalCSS', () => {
    it('should have a stable classname', () => {
      assert.strictEqual(
        generateClassNameGlobal(
          {
            key: 'key',
          },
          {
            options: {
              name: 'MuiGrid',
            },
          },
        ),
        'MuiGrid-key',
      );
      assert.strictEqual(
        generateClassNameGlobal(
          {
            key: 'key',
          },
          {
            rules: {
              raw: {
                key: () => ({}),
              },
            },
            options: {
              link: true,
              classNamePrefix: 'classNamePrefix',
            },
          },
        ),
        'classNamePrefix-key-1',
      );
    });
  });

  it('should generate a class name', () => {
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          rules: {
            raw: {
              key: {
                flex: 1,
              },
            },
          },
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1mx1qso',
    );
  });

  it('should increase the counter only when needed', () => {
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          rules: {
            raw: {
              key: {
                flex: 1,
              },
            },
          },
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1mx1qso',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          rules: {
            raw: {
              key: () => ({}),
            },
          },
          options: {
            link: true,
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          rules: {
            raw: {
              key: () => ({}),
            },
          },
          options: {
            link: true,
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-2',
    );
  });

  it('should use the theme object, rule key and the style raw', () => {
    assert.strictEqual(
      generateClassName(
        {
          key: 'key1',
        },
        {
          rules: {
            raw: {
              key1: {
                flex: 1,
              },
            },
          },
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key1-1s3krrz',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key2',
        },
        {
          rules: {
            raw: {
              key2: {
                flex: 1,
              },
            },
          },
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key2-l5j9wx',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key2',
        },
        {
          rules: {
            raw: {
              key2: {
                flex: 2,
              },
            },
          },
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key2-1q3ldtd',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key2',
        },
        {
          rules: {
            raw: {
              key2: {
                flex: 2,
              },
            },
          },
          options: {
            theme: {
              spacing: 4,
            },
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key2-b6l15m',
    );
  });

  describe('classNamePrefix', () => {
    it('should work without a classNamePrefix', () => {
      const rule = { key: 'root' };
      const styleSheet = {
        rules: { raw: {} },
        options: {},
      };
      const generateClassName2 = createGenerateClassNameHash();
      assert.strictEqual(generateClassName2(rule, styleSheet), 'root-11u5x61');
    });
  });

  describe('production', () => {
    // Only run the test on node.
    if (!/jsdom/.test(window.navigator.userAgent)) {
      return;
    }

    let nodeEnv;
    const env = process.env;

    before(() => {
      nodeEnv = env.NODE_ENV;
      env.NODE_ENV = 'production';
      consoleErrorMock.spy();
    });

    after(() => {
      env.NODE_ENV = nodeEnv;
      consoleErrorMock.reset();
    });

    it('should output a short representation', () => {
      const rule = { key: 'root' };
      const styleSheet = {
        rules: { raw: {} },
        options: {},
      };
      const generateClassName2 = createGenerateClassNameHash();
      assert.strictEqual(generateClassName2(rule, styleSheet), 'jss11u5x61');
    });
  });
});
export { default } from './createGenerateClassName';

~~~

#### 2. bash

~~~
cd /testbed && cat package.json | grep -n '"test\|"lint\|"docs\|"type\|size' ; grep -rn "pseudo\|\.disabled\|global class" docs/src/pages/customization docs/src/pages/css-in-js docs/src/pages/guides/migration-v3 docs/src/pages/styles --include=*.md | head -40; git log --oneline -S"pseudoClasses" | head; git log --oneline -- packages/material-ui-styles/src/createGenerateClassName | head
~~~

**Result 2**

~~~
exit code 0, 3.0s
14:    "type": "git",
24:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
25:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
26:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
27:    "docs:build": "rimraf .next && cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
28:    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
29:    "docs:deploy": "git push material-ui-docs next:next",
30:    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development babel-node docs/src/server.js",
31:    "docs:export": "rimraf docs/export && next export -o docs/export && yarn docs:build-sw && cp -r docs/static/. docs/export",
32:    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
33:    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
34:    "docs:start": "next start",
35:    "docs:i18n": "cross-env BABEL_ENV=test babel-node ./docs/scripts/i18n.js",
36:    "docs:typescript": "node docs/scripts/formattedTSDemos --watch",
37:    "docs:typescript:check": "tslint -p docs/tsconfig.json",
38:    "docs:typescript:formatted": "node docs/scripts/formattedTSDemos",
41:    "lint": "eslint . --cache --report-unused-disable-directives",
42:    "lint:ci": "eslint . --report-unused-disable-directives",
43:    "lint:fix": "eslint . --cache --fix",
46:    "size:snapshot": "node scripts/sizeSnapshot/create",
47:    "size:why": "size-limit --why packages/material-ui/build/index.js",
49:    "test": "yarn lint && yarn typescript && yarn test:coverage",
50:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
52:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
53:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
54:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
55:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
56:    "test:watch": "yarn test:unit --watch",
57:    "typescript": "lerna run typescript && yarn docs:typescript:check"
203:    "rollup-plugin-size-snapshot": "^0.8.0",
206:    "size-limit": "^0.21.0",
209:    "typescript": "3.2.2",
docs/src/pages/customization/overrides/overrides-zh.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-ja.md:74:In order to override the components internal states, **you need to increase specificity**. Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-ja.md:90:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform. Let's take the menu item component and the *selected* state as an example. Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:
docs/src/pages/customization/overrides/overrides-ja.md:108:By design, the CSS specification makes the pseudo-classes increase the specificity. For consistency, Material-UI increases the specificity of its custom states. This has one important advantage, it's allowing you to cherry-pick the state you want to customize.
docs/src/pages/customization/overrides/overrides-ja.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides.md:92:Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides.md:108:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform.
docs/src/pages/customization/overrides/overrides.md:128:By design, the CSS specification makes the pseudo-classes increase the specificity.
docs/src/pages/customization/overrides/overrides.md:162:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides.md:230:We expose [global class names](/css-in-js/advanced/#with-material-ui-core) to do so.
docs/src/pages/customization/overrides/overrides-de.md:74:Um die internen Zustände der Komponenten außer Kraft zu setzen, **müssen Sie die Spezifität erhöhen **. Hier ist ein Beispiel mit dem *disable* Zustand und einer Button Komponente mittels einer **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-de.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-ru.md:74:In order to override the components internal states, **you need to increase specificity**. Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-ru.md:90:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform. Let's take the menu item component and the *selected* state as an example. Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:
docs/src/pages/customization/overrides/overrides-ru.md:108:By design, the CSS specification makes the pseudo-classes increase the specificity. For consistency, Material-UI increases the specificity of its custom states. This has one important advantage, it's allowing you to cherry-pick the state you want to customize.
docs/src/pages/customization/overrides/overrides-ru.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-pt.md:74:In order to override the components internal states, **you need to increase specificity**. Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-pt.md:90:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform. Let's take the menu item component and the *selected* state as an example. Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:
docs/src/pages/customization/overrides/overrides-pt.md:108:By design, the CSS specification makes the pseudo-classes increase/usr/bin/grep: docs/src/pages/styles: No such file or directory
 the specificity. For consistency, Material-UI increases the specificity of its custom states. This has one important advantage, it's allowing you to cherry-pick the state you want to customize.
docs/src/pages/customization/overrides/overrides-pt.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-fr.md:74:In order to override the components internal states, **you need to increase specificity**. Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-fr.md:90:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform. Let's take the menu item component and the *selected* state as an example. Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:
docs/src/pages/customization/overrides/overrides-fr.md:108:By design, the CSS specification makes the pseudo-classes increase the specificity. For consistency, Material-UI increases the specificity of its custom states. This has one important advantage, it's allowing you to cherry-pick the state you want to customize.
docs/src/pages/customization/overrides/overrides-fr.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-es.md:74:In order to override the components internal states, **you need to increase specificity**. Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):
docs/src/pages/customization/overrides/overrides-es.md:90:Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform. Let's take the menu item component and the *selected* state as an example. Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:
docs/src/pages/customization/overrides/overrides-es.md:108:By design, the CSS specification makes the pseudo-classes increase the specificity. For consistency, Material-UI increases the specificity of its custom states. This has one important advantage, it's allowing you to cherry-pick the state you want to customize.
docs/src/pages/customization/overrides/overrides-es.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/css-in-js/advanced/advanced-ja.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced-ru.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced.md:487:.MuiButton-outlined.disabled { /* … */ }
docs/src/pages/css-in-js/advanced/advanced.md:526:You can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced-es.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced-fr.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced-pt.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
docs/src/pages/css-in-js/advanced/advanced-zh.md:332:The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset, you can use it to define global class names.
f1197defd [styles] Generate global class names (#15140)
8c8c4e79d [TextFieldInput] Remove the padding when type equal search
cf0934dda Start cleaning out for next
f1197defd [styles] Generate global class names (#15140)
a231a4c17 [test] Add missing styles tests (#15376)
49e97e313 [styles] Go back to index counter (#15044)
bdb4baa66 [styles] Change material-ui/styles folder structure (#14868)

~~~

#### 3. bash

~~~
cd /testbed && cat packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.test.js; cat packages/material-ui/src/ListItem/ListItem.js | head -90; git show f1197defd --stat | cat; ls packages/material-ui-styles/src/createGenerateClassName*
~~~

**Result 3**

~~~
exit code 0, 0.4s
import warning from 'warning';
import nested from '../ThemeProvider/nested';

/**
 * This is the list of the style rule name we use as drop in replacement for the built-in
 * pseudo classes (:checked, :disabled, :focused, etc.).
 *
 * Why do they exist in the first place?
 * These classes are used at a specificity of 2.
 * It allows them to override previously definied styles as well as
 * being untouched by simple user overrides.
 */
const pseudoClasses = [
  'checked',
  'disabled',
  'error',
  'focused',
  'focusVisible',
  'required',
  'expanded',
  'selected',
];

// Returns a function which generates unique class names based on counters.
// When new generator function is created, rule counter is reset.
// We need to reset the rule counter for SSR for each request.
//
// It's inspired by
// https://github.com/cssinjs/jss/blob/4e6a05dd3f7b6572fdd3ab216861d9e446c20331/src/utils/createGenerateClassName.js
export default function createGenerateClassName(options = {}) {
  const { disableGlobal = false, productionPrefix = 'jss', seed = '' } = options;
  const seedPrefix = seed === '' ? '' : `${seed}-`;
  let ruleCounter = 0;

  return (rule, styleSheet) => {
    ruleCounter += 1;
    warning(
      ruleCounter < 1e10,
      [
        'Material-UI: you might have a memory leak.',
        'The ruleCounter is not supposed to grow that much.',
      ].join(''),
    );

    const name = styleSheet.options.name;

    // Is a global static MUI style?
    if (name && name.indexOf('Mui') === 0 && !styleSheet.options.link && !disableGlobal) {
      // We can use a shorthand class name, we never use the keys to style the components.
      if (pseudoClasses.indexOf(rule.key) !== -1) {
        return rule.key;
      }

      const prefix = `${seedPrefix}${name}-${rule.key}`;

      if (!styleSheet.options.theme[nested] || seed !== '') {
        return prefix;
      }

      return `${prefix}-${ruleCounter}`;
    }

    if (process.env.NODE_ENV === 'production') {
      return `${seedPrefix}${productionPrefix}${ruleCounter}`;
    }

    const suffix = `${rule.key}-${ruleCounter}`;

    // Help with debuggability.
    if (styleSheet.options.classNamePrefix) {
      return `${seedPrefix}${styleSheet.options.classNamePrefix}-${suffix}`;
    }

    return `${seedPrefix}${suffix}`;
  };
}
import { assert } from 'chai';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import createGenerateClassName from './createGenerateClassName';
import nested from '../ThemeProvider/nested';

describe('createGenerateClassName', () => {
  it('should generate a class name', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          options: {
            theme: {},
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1',
    );
  });

  it('should increase the counter', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          options: {
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-1',
    );
    assert.strictEqual(
      generateClassName(
        {
          key: 'key',
        },
        {
          options: {
            classNamePrefix: 'classNamePrefix',
          },
        },
      ),
      'classNamePrefix-key-2',
    );
  });

  it('should work without a classNamePrefix', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {},
        },
      ),
      'root-1',
    );
  });

  it('should generate global class names', () => {
    const generateClassName = createGenerateClassName();
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {
            name: 'MuiButton',
            theme: {},
          },
        },
      ),
      'MuiButton-root',
    );
    assert.strictEqual(
      generateClassName(
        { key: 'root' },
        {
          options: {
            name: 'MuiButton',
            theme: {
              [nested]: true,
            },
          },
        },
      ),
      'MuiButton-root-2',
    );
  });

  describe('production', () => {
    // Only run the test on node.
    if (!/jsdom/.test(window.navigator.userAgent)) {
      return;
    }

    let nodeEnv;
    const env = process.env;

    before(() => {
      nodeEnv = env.NODE_ENV;
      env.NODE_ENV = 'production';
      consoleErrorMock.spy();
    });

    after(() => {
      env.NODE_ENV = nodeEnv;
      consoleErrorMock.reset();
    });

    it('should output a short representation', () => {
      const generateClassName = createGenerateClassName();
      assert.strictEqual(
        generateClassName(
          { key: 'root' },
          {
            options: {},
          },
        ),
        'jss1',
      );
    });

    it('should use the seed', () => {
      const generateClassName = createGenerateClassName({
        seed: 'dark',
      });
      assert.strictEqual(
        generateClassName(
          { key: 'root' },
          {
            options: {},
          },
        ),
        'dark-jss1',
      );
    });
  });
});
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { chainPropTypes } from '@material-ui/utils';
import withStyles from '../styles/withStyles';
import ButtonBase from '../ButtonBase';
import { isMuiElement, useForkRef } from '../utils/reactHelpers';
import ListContext from '../List/ListContext';
import ReactDOM from 'react-dom';
import warning from 'warning';

export const styles = theme => ({
  /* Styles applied to the (normally root) `component` element. May be wrapped by a `container`. */
  root: {
    display: 'flex',
    justifyContent: 'flex-start',
    alignItems: 'center',
    position: 'relative',
    textDecoration: 'none',
    width: '100%',
    boxSizing: 'border-box',
    textAlign: 'left',
    paddingTop: 8,
    paddingBottom: 8,
    '&$selected, &$selected:hover': {
      backgroundColor: theme.palette.action.selected,
    },
  },
  /* Styles applied to the `container` element if `children` includes `ListItemSecondaryAction`. */
  container: {
    position: 'relative',
  },
  /* Styles applied to the `component`'s `focusVisibleClassName` property if `button={true}`. */
  focusVisible: {
    backgroundColor: theme.palette.action.selected,
  },
  /* Styles applied to the `component` element if dense. */
  dense: {
    paddingTop: 4,
    paddingBottom: 4,
  },
  /* Styles applied to the `component` element if `alignItems="flex-start"`. */
  alignItemsFlexStart: {
    alignItems: 'flex-start',
  },
  /* Styles applied to the inner `component` element if `disabled={true}`. */
  disabled: {
    opacity: 0.5,
  },
  /* Styles applied to the inner `component` element if `divider={true}`. */
  divider: {
    borderBottom: `1px solid ${theme.palette.divider}`,
    backgroundClip: 'padding-box',
  },
  /* Styles applied to the inner `component` element if `disableGutters={false}`. */
  gutters: {
    paddingLeft: 16,
    paddingRight: 16,
  },
  /* Styles applied to the inner `component` element if `button={true}`. */
  button: {
    transition: theme.transitions.create('background-color', {
      duration: theme.transitions.duration.shortest,
    }),
    '&:hover': {
      textDecoration: 'none',
      backgroundColor: theme.palette.action.hover,
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
  },
  /* Styles applied to the `component` element if `children` includes `ListItemSecondaryAction`. */
  secondaryAction: {
    // Add some space to avoid collision as `ListItemSecondaryAction`
    // is absolutely positioned.
    paddingRight: 48,
  },
  /* Styles applied to the root element if `selected={true}`. */
  selected: {},
});

const useEnhancedEffect = typeof window === 'undefined' ? React.useEffect : React.useLayoutEffect;

/**
 * Uses an additional container component if `ListItemSecondaryAction` is the last child.
 */
const ListItem = React.forwardRef(function ListItem(props, ref) {
  const {
commit f1197defd89fe0b0917dc0ec8fa2a4b0978ed510
Author: [author removed]
Date:   Thu Apr 25 21:29:37 2019 +0200

    [styles] Generate global class names (#15140)

    * [RFC] Use global class names

    * Update docs/src/pages/css-in-js/advanced/advanced.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Update docs/src/pages/css-in-js/advanced/advanced.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Update docs/src/pages/css-in-js/advanced/advanced.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Update docs/src/pages/css-in-js/api/api.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Update docs/src/pages/css-in-js/advanced/advanced.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Update docs/src/pages/css-in-js/advanced/advanced.md

    Co-Authored-By: oliviertassinari <[email removed]>

    * Matt review

    * Ryan review

    * Simplification

 .../pages/css-in-js/advanced/GlobalClassName.js    |  28 ++
 docs/src/pages/css-in-js/advanced/ThemeNesting.js  |   4 +-
 docs/src/pages/css-in-js/advanced/advanced.md      | 206 ++++++++++----
 docs/src/pages/css-in-js/api/api.md                |  19 +-
 .../src/pages/customization/overrides/overrides.md |  33 +--
 .../{OverridesProperties.js => OverridesProps.js}  |   8 +-
 docs/src/pages/customization/themes/themes.md      |  20 +-
 .../pages/demos/text-fields/CustomizedInputs.js    | 137 ++++-----
 .../pages/demos/text-fields/CustomizedInputs.tsx   | 155 +++++------
 docs/src/pages/getting-started/faq/faq.md          |   2 -
 .../pages/guides/interoperability/EmotionDeep.js   |  32 ---
 .../pages/guides/interoperability/EmotionStyled.js |  27 --
 .../guides/interoperability/EmotionStyled.tsx      |  27 --
 .../pages/guides/interoperability/EmotionTheme.js  |  59 ----
 .../interoperability/StyledComponentsDeep.js       |   6 +-
 .../interoperability/StyledComponentsPriority.js   |  29 --
 .../guides/interoperability/interoperability.md    | 307 ++++++++-------------
 docs/src/pages/layout/breakpoints/breakpoints.md   |   2 +-
 .../layout/use-media-query/use-media-query.md      |   2 +-
 docs/src/pages/style/typography/typography.md      |   2 +-
 .../src/StylesProvider/StylesProvider.js           |   9 +-
 .../src/ThemeProvider/ThemeProvider.js             |  15 +-
 .../material-ui-styles/src/ThemeProvider/nested.js |   3 +
 .../createGenerateClassName.d.ts                   |   2 +-
 .../createGenerateClassName.js                     |  60 +++-
 .../createGenerateClassName.test.js                | 211 ++++----------
 .../src/makeStyles/makeStyles.test.js              |   4 +-
 .../src/withStyles/withStyles.test.js              |   4 +-
 28 files changed, 577 insertions(+), 836 deletions(-)
createGenerateClassName.d.ts
createGenerateClassName.js
createGenerateClassName.test.js
createGenerateClassNameHash.js
createGenerateClassNameHash.test.js
index.d.ts
index.js

~~~

#### 4. bash

~~~
cd /testbed && P=$(sed -n '/pseudoClasses = \[/,/\]/p' packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js | grep -o "'[a-zA-Z]*'" | tr -d "'" | paste -sd'|'); echo "$P"; echo ---nonempty; grep -rnE "^  +($P|active|completed|focused): \{" packages/material-ui/src packages/material-ui-lab/src --include=*.js -A4 | grep -v "test.js" | grep -v "{}," ; echo ---css usages; grep -rnE "\.($P)\b" docs/src docs/scripts packages/*/src examples pages test --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.css --include=*.html -l| grep -v node_modules | head -80; sed -n 440,520p docs/src/pages/css-in-js/advanced/advanced.md
~~~

**Result 4**

~~~
exit code 0, 0.5s
checked|disabled|error|focused|focusVisible|required|expanded|selected
---nonempty
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-36-    /* Styles applied to the root and children wrapper elements when focused. */
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-38-    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-40-    /* Styles applied to the children wrapper element. */
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-41-    content: {
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-42-      display: 'flex',
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js-43-      flexGrow: 1,
--
packages/material-ui/src/Button/Button.js-164-  /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/Button/Button.js-166-  /* Styles applied to the root element if `color="inherit"`. */
packages/material-ui/src/Button/Button.js-167-  colorInherit: {
packages/material-ui/src/Button/Button.js-168-    color: 'inherit',
packages/material-ui/src/Button/Button.js-169-    borderColor: 'currentColor',
--
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-31-  /* Styles applied to the root element if `showLabel={false}` and not selected. */
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-33-  /* Styles applied to the span element that wraps the icon and label. */
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-34-  wrapper: {
--
packages/material-ui/src/Step/Step.js-30-};
packages/material-ui/src/Step/Step.js-31-
packages/material-ui/src/Step/Step.js-32-const Step = React.forwardRef(function Step(props, ref) {
packages/material-ui/src/Step/Step.js-33-  const {
--
packages/material-ui/src/InputBase/InputBase.js-53-    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/InputBase/InputBase.js-55-    /* Styles applied to the root element if `startAdornment` is provided. */
packages/material-ui/src/InputBase/InputBase.js-57-    /* Styles applied to the root element if `endAdornment` is provided. */
--
packages/material-ui/src/InputBase/InputBase.js-61-    /* Styles applied to the `input` element if `margin="dense"`. */
packages/material-ui/src/InputBase/InputBase.js-63-    /* Styles applied to the root element if `multiline={true}`. */
packages/material-ui/src/InputBase/InputBase.js-64-    multiline: {
--
packages/material-ui/src/Switch/Switch.js-96-  /* Styles applied to the internal SwitchBase component's disabled class. */
packages/material-ui/src/Switch/Switch.js-98-  /* Styles applied to the internal SwitchBase component's input element. */
packages/material-ui/src/Switch/Switch.js-99-  input: {
packages/material-ui/src/Switch/Switch.js-100-    left: '-100%',
packages/material-ui/src/Switch/Switch.js-101-    width: '300%',
--
packages/material-ui/src/InputLabel/InputLabel.js-19-  /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/InputLabel/InputLabel.js-21-  /* Styles applied to the root element if `error={true}`. */
packages/material-ui/src/InputLabel/InputLabel.js-23-  /* Styles applied to the root element if `required={true}`. */
packages/material-ui/src/InputLabel/InputLabel.js-25-  /* Styles applied to the asterisk element. */
packages/material-ui/src/InputLabel/InputLabel.js-27-  /* Styles applied to the root element if the component is a descendant of `FormControl`. */
packages/material-ui/src/InputLabel/InputLabel.js-28-  formControl: {
--
packages/material-ui/src/Radio/Radio.js-21-  /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/Radio/Radio.js-23-  /* Styles applied to the root element if `color="primary"`. */
packages/material-ui/src/Radio/Radio.js-24-  colorPrimary: {
packages/material-ui/src/Radio/Radio.js-25-    '&$checked': {
packages/material-ui/src/Radio/Radio.js-26-      color: theme.palette.primary.main,
--
packages/material-ui/src/internal/SwitchBase.js-16-  input: {
packages/material-ui/src/internal/SwitchBase.js-17-    cursor: 'inherit',
packages/material-ui/src/internal/SwitchBase.js-18-    position: 'absolute',
packages/material-ui/src/internal/SwitchBase.js-19-    opacity: 0,
--
packages/material-ui/src/TableRow/TableRow.js-30-  /* Styles applied to the root element if `hover={true}`. */
packages/material-ui/src/TableRow/TableRow.js-32-  /* Styles applied to the root element if table variant="head". */
--
packages/material-ui/src/FormHelperText/FormHelperText.js-27-  /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/FormHelperText/FormHelperText.js-29-  /* Styles applied to the root element if `margin="dense"`. */
packages/material-ui/src/FormHelperText/FormHelperText.js-30-  marginDense: {
packages/material-ui/src/FormHelperText/FormHelperText.js-31-    marginTop: 4,
packages/material-ui/src/FormHelperText/FormHelperText.js-32-  },
--
packages/material-ui/src/FormHelperText/FormHelperText.js-39-  /* Styles applied to the root element if `filled={true}`. */
packages/material-ui/src/FormHelperText/FormHelperText.js-41-  /* Styles applied to the root element if `required={true}`. */
packages/material-ui/src/FormHelperText/FormHelperText.js-43-});
packages/material-ui/src/FormHelperText/FormHelperText.js-44-
packages/material-ui/src/FormHelperText/FormHelperText.js-45-const FormHelperText = React.forwardRef(function FormHelperText(props, ref) {
packages/material-ui/src/FormHelperText/FormHelperText.js-46-  const {
--
packages/material-ui/src/StepIcon/StepIcon.js-32-  /* Styles applied to the root element if `completed={true}`. */
packages/material-ui/src/StepIcon/StepIcon.js-34-  /* Styles applied to the root element if `error={true}`. */
packages/material-ui/src/StepIcon/StepIcon.js-36-});
packages/material-ui/src/StepIcon/StepIcon
...[7675 characters omitted]...
if `completed={true}`. */
packages/material-ui/src/StepLabel/StepLabel.js-47-  /* Styles applied to the root element and `Typography` component if `error={true}`. */
packages/material-ui/src/StepLabel/StepLabel.js-49-  /* Styles applied to the root element and `Typography` component if `disabled={true}`. */
packages/material-ui/src/StepLabel/StepLabel.js-51-  /* Styles applied to the `icon` container element. */
packages/material-ui/src/StepLabel/StepLabel.js-52-  iconContainer: {
packages/material-ui/src/StepLabel/StepLabel.js-53-    flexShrink: 0, // Fix IE 11 issue
packages/material-ui/src/StepLabel/StepLabel.js-54-    display: 'flex',
--
packages/material-ui/src/FormLabel/FormLabel.js-27-  /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/FormLabel/FormLabel.js-29-  /* Styles applied to the root element if `error={true}`. */
packages/material-ui/src/FormLabel/FormLabel.js-31-  /* Styles applied to the root element if `filled={true}`. */
packages/material-ui/src/FormLabel/FormLabel.js-33-  /* Styles applied to the root element if `required={true}`. */
packages/material-ui/src/FormLabel/FormLabel.js-35-  /* Styles applied to the asterisk element. */
packages/material-ui/src/FormLabel/FormLabel.js-36-  asterisk: {
packages/material-ui/src/FormLabel/FormLabel.js-37-    '&$error': {
packages/material-ui/src/FormLabel/FormLabel.js-38-      color: theme.palette.error.main,
--
packages/material-ui/src/Input/Input.js-26-    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/Input/Input.js-28-    /* Styles applied to the root element if `disableUnderline={false}`. */
packages/material-ui/src/Input/Input.js-29-    underline: {
packages/material-ui/src/Input/Input.js-30-      '&:after': {
packages/material-ui/src/Input/Input.js-31-        borderBottom: `2px solid ${theme.palette.primary[light ? 'dark' : 'light']}`,
--
packages/material-ui/src/Input/Input.js-78-    /* Styles applied to the root element if `multiline={true}`. */
packages/material-ui/src/Input/Input.js-80-    /* Styles applied to the root element if `fullWidth={true}`. */
--
packages/material-ui/src/Tab/Tab.js-74-  /* Styles applied to the root element if `disabled={true}` (controlled by the Tabs component). */
packages/material-ui/src/Tab/Tab.js-76-  /* Styles applied to the root element if `fullWidth={true}` (controlled by the Tabs component). */
packages/material-ui/src/Tab/Tab.js-77-  fullWidth: {
packages/material-ui/src/Tab/Tab.js-78-    flexShrink: 1,
packages/material-ui/src/Tab/Tab.js-79-    flexGrow: 1,
--
packages/material-ui-lab/src/ToggleButton/ToggleButton.js-60-  /* Styles applied to the root element if `selected={true}`. */
packages/material-ui-lab/src/ToggleButton/ToggleButton.js-62-  /* Styles applied to the `label` wrapper element. */
packages/material-ui-lab/src/ToggleButton/ToggleButton.js-63-  label: {
packages/material-ui-lab/src/ToggleButton/ToggleButton.js-64-    width: '100%', // Ensure the correct width for iOS Safari
packages/material-ui-lab/src/ToggleButton/ToggleButton.js-65-    display: 'inherit',
--
packages/material-ui-lab/src/Slider/Slider.js-159-    /* Class applied to the track and thumb elements to trigger JSS nested styles if `jumped`. */
packages/material-ui-lab/src/Slider/Slider.js-161-    /* Class applied to the track and thumb elements to trigger JSS nested styles if `focused`. */
packages/material-ui-lab/src/Slider/Slider.js-163-    /* Class applied to the track and thumb elements to trigger JSS nested styles if `activated`. */
packages/material-ui-lab/src/Slider/Slider.js-165-    /* Class applied to the root, track and container to trigger JSS nested styles if `vertical`. */
---css usages
docs/src/modules/utils/generateMarkdown.js
docs/src/modules/redux/optionsReducer.js
docs/src/modules/components/MarkdownElement.js
docs/src/modules/components/MarkdownDocs.js
docs/src/pages/utils/popover/AnchorPlayground.js
docs/src/pages/utils/transitions/SimpleGrow.js
docs/src/pages/utils/transitions/SimpleSlide.js
docs/src/pages/utils/transitions/SimpleFade.js
docs/src/pages/utils/transitions/SimpleCollapse.js
docs/src/pages/utils/transitions/SimpleZoom.js
docs/src/pages/demos/steppers/HorizontalNonLinearStepperWithError.tsx
docs/src/pages/demos/steppers/HorizontalNonLinearStepperWithError.js
docs/src/pages/demos/tables/EnhancedTable.js
docs/src/pages/demos/dialogs/MaxWidthDialog.js
docs/src/pages/demos/dialogs/MaxWidthDialog.tsx
docs/src/pages/demos/buttons/ButtonBases.js
docs/src/pages/demos/buttons/ButtonBases.tsx
docs/src/pages/demos/checkboxes/Checkboxes.js
docs/src/pages/demos/checkboxes/CheckboxLabels.js
docs/src/pages/demos/checkboxes/Checkboxes.tsx
docs/src/pages/demos/checkboxes/CheckboxesGroup.js
docs/src/pages/demos/checkboxes/CheckboxLabels.tsx
docs/src/pages/demos/checkboxes/CheckboxesGroup.tsx
docs/src/pages/demos/snackbars/CustomizedSnackbars.tsx
docs/src/pages/demos/snackbars/CustomizedSnackbars.js
docs/src/pages/demos/lists/CheckboxListSecondary.js
docs/src/pages/demos/lists/CheckboxList.js
docs/src/pages/demos/lists/InteractiveList.tsx
docs/src/pages/demos/lists/SwitchListSecondary.js
docs/src/pages/demos/lists/CheckboxList.tsx
docs/src/pages/demos/lists/CheckboxListSecondary.tsx
docs/src/pages/demos/lists/InteractiveList.js
docs/src/pages/demos/lists/SwitchListSecondary.tsx
docs/src/pages/demos/selects/MultipleSelect.tsx
docs/src/pages/demos/selects/MultipleSelect.js
docs/src/pages/demos/app-bar/MenuAppBar.tsx
docs/src/pages/demos/app-bar/MenuAppBar.js
docs/src/pages/demos/text-fields/CustomizedInputs.tsx
docs/src/pages/demos/text-fields/CustomizedInputs.js
docs/src/pages/demos/switches/SwitchLabels.tsx
docs/src/pages/demos/switches/SwitchLabels.js
docs/src/pages/demos/switches/SwitchesGroup.js
docs/src/pages/demos/switches/SwitchesGroup.tsx
docs/src/pages/demos/switches/CustomizedSwitches.js
docs/src/pages/demos/switches/Switches.js
docs/src/pages/demos/switches/Switches.tsx
docs/src/pages/demos/switches/CustomizedSwitches.tsx
docs/src/pages/demos/transfer-list/TransferList.js
docs/src/pages/demos/transfer-list/SelectAllTransferList.tsx
docs/src/pages/demos/transfer-list/TransferList.tsx
docs/src/pages/demos/transfer-list/SelectAllTransferList.js
docs/src/pages/premium-themes/onepirate/modules/form/FormFeedback.js
docs/src/pages/premium-themes/onepirate/modules/components/TextField.js
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/input.js
docs/src/pages/customization/themes/themes-es.md
docs/src/pages/customization/themes/themes-de.md
docs/src/pages/customization/themes/themes-ja.md
docs/src/pages/customization/themes/themes-pt.md
docs/src/pages/customization/themes/CustomStyles.js
docs/src/pages/customization/themes/themes-fr.md
docs/src/pages/customization/themes/themes-ru.md
docs/src/pages/customization/themes/themes.md
docs/src/pages/customization/themes/themes-zh.md
docs/src/pages/customization/overrides/ClassesState.js
docs/src/pages/customization/overrides/DynamicThemeNesting.js
docs/src/pages/customization/overrides/overrides-zh.md
docs/src/pages/customization/overrides/DynamicClassName.js
docs/src/pages/customization/overrides/overrides-ja.md
docs/src/pages/customization/overrides/overrides.md
docs/src/pages/customization/overrides/overrides-de.md
docs/src/pages/customization/overrides/DynamicInlineStyle.js
docs/src/pages/customization/overrides/overrides-ru.md
docs/src/pages/customization/overrides/overrides-pt.md
docs/src/pages/customization/overrides/overrides-fr.md
docs/src/pages/customization/overrides/DynamicCSSVariables.js
docs/src/pages/customization/overrides/DynamicCSS.js
docs/src/pages/customization/overrides/overrides-es.md
docs/src/pages/system/palette/palette-ja.md
docs/src/pages/system/palette/palette-zh.md
docs/src/pages/system/palette/BackgroundColor.js

const className = `${sheetName}-${ruleName}-${identifier}`;
```

- In **production**, the class name is: `.jss123`, following this logic:

```js
const productionPrefix = 'jss';
const identifier = 123;

const className = `${productionPrefix}-${identifier}`;
```

### With `@material-ui/core`

The generated class names of the `@material-ui/core` components behave differently.
When the following conditions are met, the class names are **deterministic**:

- Only one theme provider is used (**No theme nesting**)
- The style sheet has a name that starts with `Mui`. (All Material-UI components)
- The `disableGlobal` option of the [class name generator](/css-in-js/api/#creategenerateclassname-options-class-name-generator) is `false`. (The default)

These conditions are met with the most common use cases of `@material-ui/core`.
For instance, this style sheet:

```jsx
const useStyles = makeStyles({
  root: { /* … */ },
  label: { /* … */ },
  outlined: {
    /* … */
    '&$disabled': { /* … */ },
  },
  outlinedPrimary: {
    /* … */
    '&:hover': { /* … */ },
  },
  disabled: {},
}, { name: 'MuiButton' });
```

generates the following class names you that can override:

```css
.MuiButton-root { /* … */ }
.MuiButton-label { /* … */ }
.MuiButton-outlined { /* … */ }
.MuiButton-outlined.disabled { /* … */ }
.MuiButton-outlinedPrimary: { /* … */ }
.MuiButton-outlinedPrimary:hover { /* … */ }
```

*This is a simplification of the `@material-ui/core/Button` component's style sheet.*

Customization of the TextField can be cumbersome with the [`classes` API](#overriding-styles-classes-prop), where you have to define the the classes prop.
It's easier to use the default values, as described above. For example:

```jsx
import styled from 'styled-components';
import { TextField } from '@material-ui/core';

const StyledTextField = styled(TextField)`
  label.focused {
    color: green; 💚
  }
  .MuiOutlinedInput-root {
    fieldset {
      border-color: red; ❤️
    }
    &:hover fieldset {
      border-color: yellow; 💛
    }
    &.focused fieldset {
      border-color: green; 💚
    }
  }
`;
```

{{"demo": "pages/css-in-js/advanced/GlobalClassName.js"}}


~~~

#### 5. bash

~~~
cd /testbed && grep -rnE "['\"\`](& ?)?\.(checked|disabled|error|focused|focusVisible|required|expanded|selected|active|completed)|-(root|outlined|label|input)\.[a-z]+" docs/src docs/scripts packages/*/src packages/*/test examples pages test --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.html | grep -v node_modules | head -40; git log -8 --stat --oneline -- packages/material-ui/src/ListItem | cat; git show f1197defd -- packages/material-ui docs | grep '^[-+]' | head -300
~~~

**Result 5**

~~~
exit code 0, 0.4s
docs/src/modules/components/MarkdownElement.js:203:      '& .required': {
docs/src/pages/demos/text-fields/CustomizedInputs.tsx:33:      '&.focused fieldset': {
docs/src/pages/demos/text-fields/CustomizedInputs.js:26:      '&.focused fieldset': {
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/list.js:9:      '& .MuiTypography-root.list__item-text--primary': {
docs/src/pages/css-in-js/advanced/advanced.md:487:.MuiButton-outlined.disabled { /* … */ }
packages/material-ui/src/ButtonBase/ButtonBase.test.js:646:      assert.strictEqual(wrapper.find('.focusVisible').exists(), true);
pages/api/table-sort-label.js:5:import markdown from './table-sort-label.md';
pages/api/step-label.js:5:import markdown from './step-label.md';
pages/api/filled-input.js:5:import markdown from './filled-input.md';
pages/api/form-control-label.js:5:import markdown from './form-control-label.md';
pages/api/form-label.js:5:import markdown from './form-label.md';
pages/api/outlined-input.js:5:import markdown from './outlined-input.md';
pages/api/input-label.js:5:import markdown from './input-label.md';
02f135da5 [Portal] Migrate to React hooks (#15399)
 packages/material-ui/src/ListItem/ListItem.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
c143ac453 [MenuList] Add text keyboard focus navigation (#15495)
 packages/material-ui/src/ListItem/ListItem.js | 1 -
 1 file changed, 1 deletion(-)
f0dd1d5bc [core] Fix useLayoutEffect warnings on the server (#15463)
 packages/material-ui/src/ListItem/ListItem.js | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)
8ee6af648 [Menu] Improve performance and add support for variants (#15360)
 packages/material-ui/src/ListItem/ListItem.js      | 33 ++++++++++++++++++++--
 packages/material-ui/src/ListItem/ListItem.test.js | 13 +++++++++
 2 files changed, 43 insertions(+), 3 deletions(-)
13ac4ce92 [List] Update to match the specification (#15339)
 packages/material-ui/src/ListItem/ListItem.js      | 142 ++++++++++-----------
 packages/material-ui/src/ListItem/ListItem.test.js |  16 ---
 .../material-ui/src/ListItem/MergeListContext.d.ts |   9 --
 .../material-ui/src/ListItem/MergeListContext.js   |  34 -----
 4 files changed, 71 insertions(+), 130 deletions(-)
701a61dab [core] Add `strict` option to createMount (#15317)
 packages/material-ui/src/ListItem/ListItem.test.js | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)
71234113e [test] Add conformance suite (#14958)
 packages/material-ui/src/ListItem/ListItem.test.js | 47 ++++++++--------------
 1 file changed, 16 insertions(+), 31 deletions(-)
48d52e1ac [ListItem] Add type test for button prop (#15049)
 packages/material-ui/src/ListItem/ListItem.spec.tsx | 21 +++++++++++++++++++++
 1 file changed, 21 insertions(+)
--- /dev/null
+++ b/docs/src/pages/css-in-js/advanced/GlobalClassName.js
+import React from 'react';
+import styled from 'styled-components';
+import { TextField, NoSsr } from '@material-ui/core';
+
+const StyledTextField = styled(TextField)`
+  label.focused {
+    color: green;
+  }
+  .MuiOutlinedInput-root {
+    fieldset {
+      border-color: red;
+    }
+    &:hover fieldset {
+      border-color: yellow;
+    }
+    &.focused fieldset {
+      border-color: green;
+    }
+  }
+`;
+
+export default function GlobalClassName() {
+  return (
+    <NoSsr>
+      <StyledTextField label="Deterministic" variant="outlined" id="deterministic-outlined-input" />
+    </NoSsr>
+  );
+}
--- a/docs/src/pages/css-in-js/advanced/ThemeNesting.js
+++ b/docs/src/pages/css-in-js/advanced/ThemeNesting.js
-function Theme() {
+function ThemeNesting() {
-export default Theme;
+export default ThemeNesting;
--- a/docs/src/pages/css-in-js/advanced/advanced.md
+++ b/docs/src/pages/css-in-js/advanced/advanced.md
-This can be really useful when dealing with different area of your application that have distinct appearance from each other.
+This can be really useful when dealing with different areas of your application that have distinct appearance from each other.
+## Overriding styles - `classes` prop
+
+The `makeStyles` (hook generator) and `withStyles` (HOC) APIs allow the creation of multiple style rules per style sheet. Each style rule has its own class name.
+The class names are provided to the component with the `classes` variable.
+The is particularly useful when styling nested elements in a component.
+
+```jsx
+// A style sheet
+const useStyles = makeStyles({
+  root: {}, // a style rule
+  label: {}, // a nested style rule
+});
+
+function Nested(props) {
+  const classes = useStyles();
+  return (
+    <button className={classes.root}> // 'jss1'
+      <span className={classes.label}> // 'jss2'
+        nested
+      </span>
+    </button>
+  );
+}
+
+function Parent() {
+  return <Nested />
+}
+```
+
+However, the class names are often non-deterministic. How can a parent component override the style of a nested element?
+
+### withStyles
+
+This is the simplest case. the wrapped component accepts a `classes` prop,
+it simply merges the class names provided with the style sheet.
+
+```jsx
+const Nested = withStyles({
+  root: {}, // a style rule
+  label: {}, // a nested style rule
+})({ classes }) => (
+  <button className={classes.root}>
+    <span className={classes.label}> // 'jss2 my-label'
+      Nested
+    </span>
+  </button>
+));
+
+function Parent() {
+  return <Nested classes={{ label: 'my-label' }} />
+}
+```
+
+### makeStyles
+
+The hook API requires a bit more work. You have to forward the parent props to the hook as a first argument.
+
+```jsx
+const useStyles = makeStyles({
+  root: {}, // a style rule
+  label: {}, // a nested style rule
+});
+
+function Nested(props) {
+  const classes = useStyles(props);
+  return (
+    <button className={classes.root}>
+      <span className={classes.label}> // 'jss2 my-label'
+        nested
+      </span>
+    </button>
+  );
+}
+
+function Parent() {
+  return <Nested classes={{ label: 'my-label' }} />
+}
+```
+
-Refer to [this exa
...[771 characters omitted]...
y default, the class names generated by `@material-ui/styles` are **non-deterministic**; you can't rely on them to stay the same. Let's take the following style as an example:
+
+```js
-}, {
-  name: 'AppBar',
-This will generate a class name such as `AppBar-root-123`. However, the following CSS won't work:
-
-```css
-.AppBar-root-123 {
-  opacity: 0.6;
-}
-```
+This will generate a class name such as `makeStyles-root-123`.
-You have to use the `classes` property of a component to override them.
-The non-deterministic nature of the class names enables optimization for development and production –
-they are easy to debug in development, and as short as possible in production:
+You have to use the `classes` prop of a component to override the styles.
+The non-deterministic nature of the class names enables style isolation.
-- In **development**, the class name will be: `.AppBar-root-123`, following this logic:
+- In **development**, the class name is: `.makeStyles-root-123`, following this logic:
-const sheetName = 'AppBar';
+const sheetName = 'makeStyles';
-- In **production**, the class name will be: `.jss123`, following this logic:
+- In **production**, the class name is: `.jss123`, following this logic:
-If you don't like this default behavior, you can change it.
-JSS allows you to supply a [custom class name generator](https://cssinjs.org/jss-api/#generate-your-class-names).
+### With `@material-ui/core`
-## Global CSS
+The generated class names of the `@material-ui/core` components behave differently.
+When the following conditions are met, the class names are **deterministic**:
-### `jss-plugin-global`
+- Only one theme provider is used (**No theme nesting**)
+- The style sheet has a name that starts with `Mui`. (All Material-UI components)
+- The `disableGlobal` option of the [class name generator](/css-in-js/api/#creategenerateclassname-options-class-name-generator) is `false`. (The default)
-The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset. You can use it to define global class names.
+These conditions are met with the most common use cases of `@material-ui/core`.
+For instance, this style sheet:
-{{"demo": "pages/css-in-js/advanced/GlobalCss.js"}}
+```jsx
+const useStyles = makeStyles({
+  root: { /* … */ },
+  label: { /* … */ },
+  outlined: {
+    /* … */
+    '&$disabled': { /* … */ },
+  },
+  outlinedPrimary: {
+    /* … */
+    '&:hover': { /* … */ },
+  },
+  disabled: {},
+}, { name: 'MuiButton' });
+```
-### Hybrid
+generates the following class names you that can override:
-You can also combine JSS generated class names with global ones.
+```css
+.MuiButton-root { /* … */ }
+.MuiButton-label { /* … */ }
+.MuiButton-outlined { /* … */ }
+.MuiButton-outlined.disabled { /* … */ }
+.MuiButton-outlinedPrimary: { /* … */ }
+.MuiButton-outlinedPrimary:hover { /* … */ }
+```
-{{"demo": "pages/css-in-js/advanced/HybridGlobalCss.js"}}
+*This is a simplification of the `@material-ui/core/Button` component's style sheet.*
+
+Customization of the TextField can be cumbersome with the [`classes` API](#overriding-styles-classes-prop), where you have to define the the classes prop.
+It's easier to use the default values, as described above. For example:
-### Deterministic class names
+```jsx
+import styled from 'styled-components';
+import { TextField } from '@material-ui/core';
+
+const StyledTextField = styled(TextField)`
+  label.focused {
+    color: green; 💚
+  }
+  .MuiOutlinedInput-root {
+    fieldset {
+      border-color: red; ❤️
+    }
+    &:hover fieldset {
+      border-color: yellow; 💛
+    }
+    &.focused fieldset {
+      border-color: green; 💚
+    }
+  }
+`;
+```
-We provide an option to make the class names **deterministic** with the [`dangerouslyUseGlobalCSS`](/css-in-js/api/#creategenerateclassname-options-class-name-generator) option. When turned on, the class names will look like this:
+{{"demo": "pages/css-in-js/advanced/GlobalClassName.js"}}
-- development: `.AppBar-root`
-- production: `.AppBar-root`
+## Global CSS
-⚠️ **Be cautious when using `dangerouslyUseGlobalCSS`.**
-Relying on it for code running in production has the following implications:
+### `jss-plugin-global`
-- It's harder to keep track of `classes` API changes between major releases.
-- Global CSS is inherently fragile.
+The [`jss-plugin-global`](#jss-plugins) plugin is installed in the default preset.
+You can use it to define global class names.
-⚠️ When using `dangerouslyUseGlobalCSS` standalone (without Material-UI), you should name your style sheets using the `options` parameter:
+{{"demo": "pages/css-in-js/advanced/GlobalCss.js"}}
-```jsx
-// Hook
-const useStyles = makeStyles(styles, { name: 'button' });
+### Hybrid
-// Styled-components
-const Button = styled(styles, { name: 'button' })(ButtonBase);
+You can also combine JSS generated class names with global ones.
-// Higher-order component
-const Button = withStyles(styles, { name: 'button' })(ButtonBase);
-```
+{{"demo": "pages/css-in-js/advanced/HybridGlobalCss.js"}}
--- a/docs/src/pages/css-in-js/api/api.md
+++ b/docs/src/pages/css-in-js/api/api.md
-  - `options.dangerouslyUseGlobalCSS` (*Boolean* [optional]): Defaults to `false`. Makes the Material-UI class names deterministic.
+  - `options.disableGlobal` (*Boolan* [optional]): Defaults to `false`. Disable the generation of deterministic class names.
-  - `options.seed` (*String* [optional]): Defaults to `''`. The string used to uniquely identify the generator. It can be used to avoid class name collisions when using multiple generators.
+  - `options.seed` (*String* [optional]): Defaults to `''`. The string used to uniquely identify the generator. It can be used to avoid class name collisions when using multiple generators in the same document.
-  dangerouslyUseGlobalCSS: true,
-| <span class="prop-name required">children&nbsp;*</span> | <span class="prop-type">node</span> | | Your component tree. |
-| <span class="prop-name">disableGeneration</span> | <span class="prop-type">bool</span> | false | You can disable the generation of the styles with this option. It can be useful when traversing the React tree outside of the HTML rendering step on the server. Let's say you are using react-apollo to extract all the queries made by the interface server-side. You can significantly speed up the traversal with this property. |
-| <span class="prop-name">generateClassName</span> | <span class="prop-type">func</span> | | JSS's class name generator. |
-| <span class="prop-name">injectFirst</span> | <span class="prop-type">bool</span> | false | By default, the styles are injected last in the <head> element of your page. They gain more specificity than any other style sheet on your page e.g. CSS modules, styled components. If you want to override the Material-UI's styles, set this prop. |
-| <span class="prop-name">jss</span> | <span class="prop-type">object</span> | | JSS's instance. |
+| children&nbsp;* | node | | Your component tree. |
+| disableGeneration | bool | false | You can disable the generation of the styles with this option. It can be useful when traversing the React tree outside of the HTML rendering step on the server. Let's say you are using react-apollo to extract all the queries made by the interface server-side. You can significantly speed up the traversal with this property. |
+| generateClassName | func | | JSS's class name generator. |
+| injectFirst | bool | false | By default, the styles are injected last in the <head> element of the page. As a result, they gain more specificity than any other style sheet. If you want to override Material-UI's styles, set this prop. |
+| jss | object | | JSS's instance. |
-| <span class="prop-name required">children&nbsp;*</span> | <span class="prop-type">node</span> | | Your component tree. |
-| <span class="prop-name required">theme&nbsp;*</span> | <span class="prop-type">union:&nbsp;object&nbsp;&#124;&nbsp;func</span> | | A theme object. You can provide a function to extend the outer theme. |
+| children&nbsp;* | node | | Your component tree. |
+| theme&nbsp;* | union:&nbsp;object&nbsp;&#124;&nbsp;func | | A theme object. You can provide a function to extend the outer theme. |
--- a/docs/src/pages/customization/overrides/overrides.md
+++ b/docs/src/pages/customization/overrides/overrides.md
-.button {
+.MuiButton {
-.button:disabled {
+.MuiButton:disabled {
-<Button disabled className="button">
+<Button disabled className="MuiButton">
-.menu-item {
+.MuiMenuItem {
-.menu-item.selected {
+.MuiMenuItem.selected {
-<MenuItem selected classes={{ root: 'menu-item', selected: 'selected' }}>
+<MenuItem selected classes={{ root: 'MuiMenuItem', selected: 'selected' }}>
-##### Why do I need to increase specificity to override one component state?
+#### Why do I need to increase specificity to override one component state?
-⚠️ This demo relies on the [`@material-ui/styles`](/css-in-js/basics/) package.
-It doesn't work with the stable version.
-
-### Global theme override
-
-Do you want to customize **all the instances** of a component type?
-
-When the configuration variables aren't powerful enough,
-you can take advantage of the `overrides` key of the `theme` to potentially change every single style injected by Material-UI into the DOM.
-Learn more about it in the [themes section](/customization/themes/#customizing-all-instances-of-a-component-type) of the documentation.
-
-We expose a `dangerouslyUseGlobalCSS` option to do so.
-Learn more about it in the [styles section](/css-in-js/advanced/#deterministic-class-names) of the documentation.
+We expose [global class names](/css-in-js/advanced/#with-material-ui-core) to do so.
+
+### Global theme override
+
+You can take advantage of the `overrides` key of the `theme` to potentially change every single style injected by Material-UI into the DOM.
+Learn more about it in the [themes section](/customization/themes/#customizing-all-instances-of-a-component-type) of the documentation.

~~~

#### 6. bash

~~~
cd /testbed && mkdir -p /tmp/s && cat > /tmp/s/scan.js <<'E'
process.chdir('/testbed');
require('/testbed/node_modules/@babel/register')({cwd:'/testbed'});
const glob=require('/testbed/node_modules/glob');
const {createMuiTheme}=require('/testbed/packages/material-ui/src/styles');
const theme=createMuiTheme();
const p=['checked','disabled','error','focused','focusVisible','required','expanded','selected'];
let n=0;
glob.sync('/testbed/{packages/material-ui*/src,docs/src}/**/*.js').filter(f=>!/test\.js|node_modules|docs\//.test(f)).forEach(f=>{
 if(!/export const styles|withStyles\(/.test(require('fs').readFileSync(f,'utf8')))return;
 let m;try{m=require(f)}catch(e){console.log('ERR',f,e.message.slice(0,80));return}
 if(!m.styles){console.log('nostyles',f);return}
 n++;const s=typeof m.styles==='function'?m.styles(theme):m.styles;
 p.forEach(k=>{if(s[k]&&Object.keys(s[k]).length)console.log(f.slice(9),k,JSON.stringify(s[k]))});
 // definitions nested refs not via &$
 const w=(o,path)=>Object.keys(o).forEach(k=>{if(o[k]&&typeof o[k]==='object'){if(new RegExp('\\$('+p.join('|')+')\\b').test(k)&&!/^&\$/.test(k))console.log(' ref',f.slice(9),path,k);w(o[k],path+'>'+k)}});w(s,'');
});console.log(n);
E
NODE_ENV=test node /tmp/s/scan.js 2>&1 | tail -40; grep -rnE "name: '?Mui" docs/src packages/material-ui*/src --include=*.js | grep -v "test.js\|material-ui/src" | head -40
~~~

#### 7. bash

~~~
cd /testbed && sed -n 85,260p packages/material-ui/src/ListItem/ListItem.js; cat packages/material-ui/src/ListItem/ListItem.test.js | head -80; cat packages/material-ui/src/ExpansionPanel/ExpansionPanel.js packages/material-ui/src/MenuItem/MenuItem.js | head -260; grep -n "focusVisible" -r packages/material-ui/src packages/material-ui-lab/src --include=*.js | grep -v test.js
~~~

#### 8. bash

~~~
cd /testbed && grep -rnE "\.(focused|selected|disabled|checked|expanded|focusVisible|error|required)\b" docs/src/pages/css-in-js docs/src/pages/customization/overrides/overrides*.md docs/src/pages/customization/overrides/*.js docs/src/pages/guides docs/src/pages/demos/text-fields docs/src/pages/demos/switches/Cust* docs/src/pages/premium-themes docs/src/pages/customization/themes; sed -n 85,135p docs/src/pages/customization/overrides/overrides.md; grep -rnE "hasClass\('(focused|selected|disabled|checked|expanded|focusVisible|error|required)|'(focused|selected|disabled|checked|expanded|focusVisible)'" packages/*/src packages/*/test docs/src test --include=*.js | grep -v node_modules | head -40; grep -rn "css\|size" .size-snapshot.json 2>/dev/null | head -3
~~~

**Result 6**

~~~
exit code 0, 150.4s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
StyledMuiButton x 11,119 ops/sec ±8.90% (162 runs sampled)
Box x 3,169 ops/sec ±4.79% (160 runs sampled)
JSS naked x 10,126 ops/sec ±6.67% (165 runs sampled)
JSSButton x 7,133 ops/sec ±5.30% (168 runs sampled)
WithStylesButton x 7,507 ops/sec ±3.26% (172 runs sampled)
HookButton x 12,091 ops/sec ±4.53% (177 runs sampled)
StyledComponentsButton x 6,253 ops/sec ±3.55% (155 runs sampled)
Using kebab-case for css properties in objects is not supported. Did you mean MozAppearance?
Using kebab-case for css properties in objects is not supported. Did you mean WebkitAppearance?
EmotionButton x 5,207 ops/sec ±3.29% (175 runs sampled)
EmotionCssButton x 23,198 ops/sec ±4.45% (184 runs sampled)
EmotionServerCssButton x 21,360 ops/sec ±4.92% (159 runs sampled)
Naked x 19,942 ops/sec ±5.39% (176 runs sampled)
nostyles /testbed/packages/material-ui-benchmark/src/styles.js
nostyles /testbed/packages/material-ui-styles/src/withStyles/withStyles.js
nostyles /testbed/packages/material-ui/src/Breadcrumbs/BreadcrumbCollapsed.js
nostyles /testbed/packages/material-ui/src/Breadcrumbs/Breadcrumbs.js
nostyles /testbed/packages/material-ui/src/Breadcrumbs/BreadcrumbSeparator.js
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js disabled {"backgroundColor":"rgba(0, 0, 0, 0.12)"}
 ref packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js >root &:hover:not($disabled)
nostyles /testbed/packages/material-ui/src/Hidden/HiddenCss.js
 ref packages/material-ui/src/Input/Input.js >underline &:hover:not($disabled):before
packages/material-ui/src/ListItem/ListItem.js disabled {"opacity":0.5}
packages/material-ui/src/ListItem/ListItem.js focusVisible {"backgroundColor":"rgba(0, 0, 0, 0.14)"}
nostyles /testbed/packages/material-ui/src/styles/withStyles.js
nostyles /testbed/packages/material-ui/src/TextField/TextField.js
103
packages/material-ui-docs/src/NProgressBar/NProgressBar.js:81:const GlobalStyles = withStyles(styles, { flip: false, name: 'MuiNProgressBar' })(() => null);
packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.js:90:export default withStyles(styles, { name: 'MuiSpeedDialIcon' })(SpeedDialIcon);
packages/material-ui-lab/src/ToggleButton/ToggleButton.js:173:export default withStyles(styles, { name: 'MuiToggleButton' })(ToggleButton);
packages/material-ui-lab/src/Slider/Slider.js:718:export default withStyles(styles, { name: 'MuiSlider', withTheme: true })(withForwardedRef(Slider));
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:210:export default withStyles(styles, { name: 'MuiSpeedDialAction' })(
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:375:export default withStyles(styles, { name: 'MuiSpeedDial' })(withForwardedRef(SpeedDial));
packages/material-ui-lab/src/ToggleButtonGroup/ToggleButtonGroup.js:112:export default withStyles(styles, { name: 'MuiToggleButtonGroup' })(ToggleButtonGroup);

~~~

**Result 7**

~~~
exit code 0, 0.4s

/**
 * Uses an additional container component if `ListItemSecondaryAction` is the last child.
 */
const ListItem = React.forwardRef(function ListItem(props, ref) {
  const {
    alignItems,
    autoFocus,
    button,
    children: childrenProp,
    classes,
    className,
    component: componentProp,
    ContainerComponent,
    ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
    dense,
    disabled,
    disableGutters,
    divider,
    focusVisibleClassName,
    selected,
    ...other
  } = props;

  const context = React.useContext(ListContext);
  const childContext = {
    dense: dense || context.dense || false,
    alignItems,
  };
  const listItemRef = React.useRef(null);
  useEnhancedEffect(() => {
    if (autoFocus) {
      if (listItemRef.current) {
        listItemRef.current.focus();
      } else {
        warning(
          false,
          'Material-UI: unable to set focus to a ListItem whose component has not been rendered.',
        );
      }
    }
  }, [autoFocus]);

  const children = React.Children.toArray(childrenProp);
  const hasSecondaryAction =
    children.length && isMuiElement(children[children.length - 1], ['ListItemSecondaryAction']);

  const handleOwnRef = React.useCallback(instance => {
    // #StrictMode ready
    listItemRef.current = ReactDOM.findDOMNode(instance);
  }, []);
  const handleRef = useForkRef(handleOwnRef, ref);

  const componentProps = {
    className: clsx(
      classes.root,
      {
        [classes.dense]: childContext.dense,
        [classes.gutters]: !disableGutters,
        [classes.divider]: divider,
        [classes.disabled]: disabled,
        [classes.button]: button,
        [classes.alignItemsFlexStart]: alignItems === 'flex-start',
        [classes.secondaryAction]: hasSecondaryAction,
        [classes.selected]: selected,
      },
      className,
    ),
    disabled,
    ...other,
  };
  let Component = componentProp || 'li';

  if (button) {
    componentProps.component = componentProp || 'div';
    componentProps.focusVisibleClassName = clsx(classes.focusVisible, focusVisibleClassName);
    Component = ButtonBase;
  }

  if (hasSecondaryAction) {
    // Use div by default.
    Component = !componentProps.component && !componentProp ? 'div' : Component;

    // Avoid nesting of li > li.
    if (ContainerComponent === 'li') {
      if (Component === 'li') {
        Component = 'div';
      } else if (componentProps.component === 'li') {
        componentProps.component = 'div';
      }
    }

    return (
      <ListContext.Provider value={childContext}>
        <ContainerComponent
          className={clsx(classes.container, ContainerClassName)}
          ref={handleRef}
          {...ContainerProps}
        >
          <Component {...componentProps}>{children}</Component>
          {children.pop()}
        </ContainerComponent>
      </ListContext.Provider>
    );
  }

  return (
    <ListContext.Provider value={childContext}>
      <Component ref={handleRef} {...componentProps}>
        {children}
      </Component>
    </ListContext.Provider>
  );
});

ListItem.propTypes = {
  /**
   * Defines the `align-items` style property.
   */
  alignItems: PropTypes.oneOf(['flex-start', 'center']),
  /**
   * If `true`, the list item will be focused during the first mount.
   * Focus will also be triggered if the value changes from false to true.
   */
  autoFocus: PropTypes.bool,
  /**
   * If `true`, the list item will be a button (using `ButtonBase`).
   */
  button: PropTypes.bool,
  /**
   * The content of the component. If a `ListItemSecondaryAction` is used it must
   * be the last child.
   */
  children: chainPropTypes(PropTypes.node, props => {
    const children = React.Children.toArray(props.children);

    // React.Children.toArray(props.children).findLastIndex(isListItemSecondaryAction)
    let secondaryActionIndex = -1;
    for (let i = children.length - 1; i >= 0; i -= 1) {
      const child = children[i];
      if (isMuiElement(child, ['ListItemSecondaryAction'])) {
        secondaryActionIndex = i;
        break;
      }
    }

    //  is ListItemSecondaryAction the last child of ListItem
    if (secondaryActionIndex !== -1 && secondaryActionIndex !== children.length - 1) {
      return new Error(
        'Material-UI: you used an element after ListItemSecondaryAction. ' +
          'For ListItem to detect that it has a secondary action ' +
          'you must pass it as the last child to ListItem.',
      );
    }

    return null;
  }),
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   * By default, it's a `li` when `button` is `false` and a `div` when `button` is `true`.
   */
  component: PropTypes.elementType,
  /**
   * The container component used when a `ListItemSecondaryAction` is the last child.
   */
  ContainerComponent: PropTypes.elementType,
import React from 'react';
import { assert } from 'chai';
import PropTypes from 'prop-types';
import {
  getClasses,
  createMount,
  describeConformance,
  findOutermostIntrinsic,
} from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import ListItemText from '../ListItemText';
import ListItemSecondaryAction from '../ListItemSecondaryAction';
import ListItem from './ListItem';
import ButtonBase from '../ButtonBase';
import ListContext from '../List/ListContext';

const NoContent = React.forwardRef(() => {
  return null;
});

describe('<ListItem />', () => {
  let mount;
  let classes;

  before(() => {
    classes = getClasses(<ListItem />);
    // StrictModeViolation: uses ButtonBase
    mount = createMount({ strict: false });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<ListItem />, ()
...[1969 characters omitted]...
e': {
        position: 'absolute',
        left: 0,
        top: -1,
        right: 0,
        height: 1,
        content: '""',
        opacity: 1,
        backgroundColor: theme.palette.divider,
        transition: theme.transitions.create(['opacity', 'background-color'], transition),
      },
      '&:first-child': {
        '&:before': {
          display: 'none',
        },
      },
      '&$expanded': {
        margin: '16px 0',
        '&:first-child': {
          marginTop: 0,
        },
        '&:last-child': {
          marginBottom: 0,
        },
        '&:before': {
          opacity: 0,
        },
      },
      '&$expanded + &': {
        '&:before': {
          display: 'none',
        },
      },
    },
    /* Styles applied to the root element if `square={false}`. */
    rounded: {
      borderRadius: 0,
      '&:first-child': {
        borderTopLeftRadius: theme.shape.borderRadius,
        borderTopRightRadius: theme.shape.borderRadius,
      },
      '&:last-child': {
        borderBottomLeftRadius: theme.shape.borderRadius,
        borderBottomRightRadius: theme.shape.borderRadius,
        // Fix a rendering issue on Edge
        '@supports (-ms-ime-align: auto)': {
          borderBottomLeftRadius: 0,
          borderBottomRightRadius: 0,
        },
      },
    },
    /* Styles applied to the root element if `expanded={true}`. */
    expanded: {},
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {
      backgroundColor: theme.palette.action.disabledBackground,
    },
  };
};

const ExpansionPanel = React.forwardRef(function ExpansionPanel(props, ref) {
  const {
    children: childrenProp,
    classes,
    className,
    defaultExpanded,
    disabled,
    expanded: expandedProp,
    onChange,
    square,
    TransitionComponent,
    TransitionProps,
    ...other
  } = props;

  const { current: isControlled } = React.useRef(expandedProp != null);
  const [expandedState, setExpandedState] = React.useState(defaultExpanded);
  const expanded = isControlled ? expandedProp : expandedState;

  const handleChange = event => {
    if (!isControlled) {
      setExpandedState(!expanded);
    }

    if (onChange) {
      onChange(event, !expanded);
    }
  };

  const [summary, ...children] = React.Children.toArray(childrenProp);

  return (
    <Paper
      className={clsx(
        classes.root,
        {
          [classes.expanded]: expanded,
          [classes.disabled]: disabled,
          [classes.rounded]: !square,
        },
        className,
      )}
      ref={ref}
      square={square}
      {...other}
    >
      {React.cloneElement(summary, {
        disabled,
        expanded,
        onChange: handleChange,
      })}
      <TransitionComponent in={expanded} timeout="auto" {...TransitionProps}>
        <div aria-labelledby={summary.props.id} id={summary.props['aria-controls']} role="region">
          {children}
        </div>
      </TransitionComponent>
    </Paper>
  );
});

ExpansionPanel.propTypes = {
  /**
   * The content of the expansion panel.
   */
  children: chainPropTypes(PropTypes.node.isRequired, props => {
    const summary = React.Children.toArray(props.children)[0];
    if (summary.type === React.Fragment) {
      return new Error(
        "Material-UI: the ExpansionPanel doesn't accept a Fragment as a child. " +
          'Consider providing an array instead.',
      );
    }

    if (!React.isValidElement(summary)) {
      return new Error(
        'Material-UI: expected the first child of ExpansionPanel to be a valid element.',
      );
    }

    return null;
  }),
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * If `true`, expands the panel by default.
   */
  defaultExpanded: PropTypes.bool,
  /**
   * If `true`, the panel will be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, expands the panel, otherwise collapse it.
   * Setting this prop enables control over the panel.
   */
  expanded: PropTypes.bool,
  /**
   * Callback fired when the expand/collapse state is changed.
   *
   * @param {object} event The event source of the callback
   * @param {boolean} expanded The `expanded` state of the panel
   */
  onChange: PropTypes.func,
  /**
   * @ignore
   */
  square: PropTypes.bool,
  /**
   * The component used for the collapse effect.
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Properties applied to the `Transition` element.
   */
  TransitionProps: PropTypes.object,
};

ExpansionPanel.defaultProps = {
  defaultExpanded: false,
  disabled: false,
  square: false,
  TransitionComponent: Collapse,
};

export default withStyles(styles, { name: 'MuiExpansionPanel' })(ExpansionPanel);
// @inheritedComponent ListItem

import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import ListItem from '../ListItem';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    ...theme.typography.subtitle1,
    minHeight: 48,
    paddingTop: 4,
    paddingBottom: 4,
    boxSizing: 'border-box',
    width: 'auto',
    overflow: 'hidden',
    whiteSpace: 'nowrap',
  },
  /* Styles applied to the root element if `disableGutters={false}`. */
  gutters: {
    paddingLeft: 16,
    paddingRight: 16,
  },
  /* Styles applied to the root element if `selected={true}`. */
  selected: {},
});

const MenuItem = React.forwardRef(function MenuItem(props, ref) {
  const {
    classes,
    className,
    component,
    disableGutters,
    role,
    selected,
    tabIndex: tabIndexProp,
    ...other
  } = props;

  let tabIndex;
  if (!props.disabled) {
    tabIndex = tabIndexProp !== undefined ? tabIndexProp : -1;
  }
  return (
    <ListItem
      button
packages/material-ui/src/Button/Button.js:116:    '&$focusVisible': {
packages/material-ui/src/Button/Button.js:163:  focusVisible: {},
packages/material-ui/src/Button/Button.js:196:    focusVisibleClassName,
packages/material-ui/src/Button/Button.js:230:      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
packages/material-ui/src/Button/Button.js:278:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/ListItem/ListItem.js:33:  /* Styles applied to the `component`'s `focusVisibleClassName` property if `button={true}`. */
packages/material-ui/src/ListItem/ListItem.js:34:  focusVisible: {
packages/material-ui/src/ListItem/ListItem.js:104:    focusVisibleClassName,
packages/material-ui/src/ListItem/ListItem.js:160:    componentProps.focusVisibleClassName = clsx(classes.focusVisible, focusVisibleClassName);
packages/material-ui/src/ListItem/ListItem.js:284:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/CardActionArea/CardActionArea.js:18:    '&$focusVisible $focusHighlight': {
packages/material-ui/src/CardActionArea/CardActionArea.js:23:  focusVisible: {},
packages/material-ui/src/CardActionArea/CardActionArea.js:41:  const { children, classes, className, focusVisibleClassName, ...other } = props;
packages/material-ui/src/CardActionArea/CardActionArea.js:46:      focusVisibleClassName={clsx(focusVisibleClassName, classes.focusVisible)}
packages/material-ui/src/CardActionArea/CardActionArea.js:73:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/ButtonBase/ButtonBase.js:10:import { handleBlurVisible, isFocusVisible, prepare as prepareFocusVisible } from './focusVisible';
packages/material-ui/src/ButtonBase/ButtonBase.js:49:  focusVisible: {},
packages/material-ui/src/ButtonBase/ButtonBase.js:67:    if (this.state.focusVisible) {
packages/material-ui/src/ButtonBase/ButtonBase.js:81:    if (this.state.focusVisible) {
packages/material-ui/src/ButtonBase/ButtonBase.js:83:      this.setState({ focusVisible: false });
packages/material-ui/src/ButtonBase/ButtonBase.js:91:        focusVisible: () => {
packages/material-ui/src/ButtonBase/ButtonBase.js:92:          this.setState({ focusVisible: true });
packages/material-ui/src/ButtonBase/ButtonBase.js:103:      !prevState.focusVisible &&
packages/material-ui/src/ButtonBase/ButtonBase.js:104:      this.state.focusVisible
packages/material-ui/src/ButtonBase/ButtonBase.js:119:    if (typeof prevState.focusVisible === 'undefined') {
packages/material-ui/src/ButtonBase/ButtonBase.js:121:        focusVisible: false,
packages/material-ui/src/ButtonBase/ButtonBase.js:128:    if (!prevState.prevState && nextProps.disabled && prevState.focusVisible) {
packages/material-ui/src/ButtonBase/ButtonBase.js:130:        focusVisible: false,
packages/material-ui/src/ButtonBase/ButtonBase.js:147:      this.state.focusVisible &&
packages/material-ui/src/ButtonBase/ButtonBase.js:179:    if (this.props.focusRipple && event.key === ' ' && this.ripple && this.state.focusVisible) {
packages/material-ui/src/ButtonBase/ButtonBase.js:202:      this.setState({ focusVisible: true });
packages/material-ui/src/ButtonBase/ButtonBase.js:227:      focusVisibleClassName,
packages/material-ui/src/ButtonBase/ButtonBase.js:250:        [classes.focusVisible]: this.state.focusVisible,
packages/material-ui/src/ButtonBase/ButtonBase.js:251:        [focusVisibleClassName]: this.state.focusVisible,
packages/material-ui/src/ButtonBase/ButtonBase.js:309:   * It currently only supports `focusVisible()` action.
packages/material-ui/src/ButtonBase/ButtonBase.js:368:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/Fab/Fab.js:30:    '&$focusVisible': {
packages/material-ui/src/Fab/Fab.js:105:  focusVisible: {},
packages/material-ui/src/Fab/Fab.js:132:    focusVisibleClassName,
packages/material-ui/src/Fab/Fab.js:154:      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
packages/material-ui/src/Fab/Fab.js:202:  focusVisibleClassName: PropTypes.string,

~~~

**Result 8**

~~~
exit code 0, 0.9s
docs/src/pages/css-in-js/advanced/advanced.md:487:.MuiButton-outlined.disabled { /* … */ }
docs/src/pages/css-in-js/advanced/advanced.md:502:  label.focused {
docs/src/pages/css-in-js/advanced/advanced.md:512:    &.focused fieldset {
docs/src/pages/css-in-js/advanced/GlobalClassName.js:6:  label.focused {
docs/src/pages/css-in-js/advanced/GlobalClassName.js:16:    &.focused fieldset {
docs/src/pages/customization/overrides/overrides-de.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-de.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-es.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-es.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-fr.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-fr.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-ja.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-ja.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-pt.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-pt.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-ru.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-ru.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides-zh.md:97:.menu-item.selected {
docs/src/pages/customization/overrides/overrides-zh.md:140:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/overrides.md:117:.MuiMenuItem.selected {
docs/src/pages/customization/overrides/overrides.md:162:    disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/ClassesState.js:34:        disabled: classes.disabled, // class name, e.g. `disabled-x`
docs/src/pages/customization/overrides/DynamicCSS.js:34:    this.setState({ color: event.target.checked ? 'blue' : 'default' });
docs/src/pages/customization/overrides/DynamicCSSVariables.js:26:    this.setState({ color: event.target.checked ? 'blue' : 'default' });
docs/src/pages/customization/overrides/DynamicClassName.js:31:    this.setState({ color: event.target.checked ? 'blue' : 'default' });
docs/src/pages/customization/overrides/DynamicInlineStyle.js:28:    this.setState({ color: event.target.checked ? 'blue' : 'default' });
docs/src/pages/customization/overrides/DynamicThemeNesting.js:17:    this.setState({ color: event.target.checked ? 'blue' : 'default' });
docs/src/pages/demos/text-fields/CustomizedInputs.tsx:20:    '& label.focused': {
docs/src/pages/demos/text-fields/CustomizedInputs.tsx:33:      '&.focused fieldset': {
docs/src/pages/demos/text-fields/CustomizedInputs.js:13:    '& label.focused': {
docs/src/pages/demos/text-fields/CustomizedInputs.js:26:      '&.focused fieldset': {
docs/src/pages/demos/switches/CustomizedSwitches.js:63:      focusVisibleClassName={classes.focusVisible}
docs/src/pages/demos/switches/CustomizedSwitches.js:70:        checked: classes.checked,
docs/src/pages/demos/switches/CustomizedSwitches.js:118:    setState({ ...state, [name]: event.target.checked });
docs/src/pages/demos/switches/CustomizedSwitches.tsx:71:      focusVisibleClassName={classes.focusVisible}
docs/src/pages/demos/switches/CustomizedSwitches.tsx:78:        checked: classes.checked,
docs/src/pages/demos/switches/CustomizedSwitches.tsx:126:    setState({ ...state, [name]: event.target.checked });
docs/src/pages/premium-themes/onepirate/modules/form/FormFeedback.js:12:    backgroundColor: theme.palette.error.xLight,
docs/src/pages/premium-themes/onepirate/modules/form/FormFeedback.js:13:    color: theme.palette.error.dark,
docs/src/pages/premium-themes/onepirate/modules/form/FormFeedback.js:26:        { [props.classes.error]: props.error, [props.classes.success]: props.success },
docs/src/pages/premium-themes/onepirate/modules/components/TextField.js:90:          disabled: classes.disabled,
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/input.js:8:      [nest(NOTCHED_OUTLINE.focused)]: {
docs/src/pages/customization/themes/themes-es.md:48:If any of the [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) or [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'intention' objects are provided, they will replace the defaults.
docs/src/pages/customization/themes/themes-es.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-es.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-es.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-es.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes-de.md:48:Wenn eine der [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) oder [` palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'Intent'-Objekte bereitgestellt ist, wird die Standardeinstellungen ersetzen.
docs/src/pages/customization/themes/themes-de.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-de.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-de.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-de.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes-ja.md:48:If any of the [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) or [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'intention' objects are provided, they will replace the defaults.
docs/src/pages/customization/themes/themes-ja.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-ja.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-ja.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-ja.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes-pt.md:48:If any of the [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) or [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'intention' objects are provided, they will replace the defaults.
docs/src/pages/customization/themes/themes-pt.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-pt.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-pt.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-pt.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/CustomStyles.js:23:      checked: props.classes.checked,
docs/src/pages/customization/themes/themes-fr.md:48:If any of the [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) or [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'intention' objects are provided, they will replace the defaults.
docs/src/pages/customization/themes/themes-fr.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-fr.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-fr.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-fr.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes-ru.md:48:If any of the [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary), [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) or [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 'intention' objects are provided, they will replace the defaults.
docs/src/pages/customization/themes/themes-ru.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-ru.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-ru.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-ru.md:96:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes.md:55:[`palette.error`](/customization/default-theme/?expend-path=$.palette.error)
docs/src/pages/customization/themes/themes.md:103:    light: palette.error[300],
docs/src/pages/customization/themes/themes.md:104:    main: palette.error[500],
docs/src/pages/customization/themes/themes.md:105:    dark: palette.error[700],
docs/src/pages/customization/themes/themes.md:106:    contrastText: getContrastText(palette.error[500]),
docs/src/pages/customization/themes/themes-zh.md:48:如果任何的 [`palette.primary`](/customization/default-theme/?expend-path=$.palette.primary)， [`palette.secondary`](/customization/default-theme/?expend-path=$.palette.secondary) 或 [`palette.error`](/customization/default-theme/?expend-path=$.palette.error) 提供的意图'对象，它们将取代的默认值。
docs/src/pages/customization/themes/themes-zh.md:93:    light: palette.error[300],
docs/src/pages/customization/themes/themes-zh.md:94:    main: palette.error[500],
docs/src/pages/customization/themes/themes-zh.md:95:    dark: palette.error[700],
docs/src/pages/customization/themes/themes-zh.md:96:    contrastText: getContrastText(palette.error[500]),

### Internal states

The components internal states, like *hover*, *focus*, *disabled* and *selected*, are styled with a higher CSS specificity.
[Specificity is a weight](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) that is applied to a given CSS declaration.

In order to override the components internal states, **you need to increase specificity**.
Here is an example with the *disable* state and the button component using a **pseudo-class** (`:disabled`):

```css
.MuiButton {
  color: black;
}
/* We increase the specificity */
.MuiButton:disabled {
  color: white;
}
```

```jsx
<Button disabled className="MuiButton">
```

Sometimes, you can't use a **pseudo-class** as the state doesn't exist in the platform.
Let's take the menu item component and the *selected* state as an example.
Aside from accessing nested elements, the `classes` property can be used to customize the internal states of Material-UI components:

```css
.MuiMenuItem {
  color: black;
}
/* We increase the specificity */
.MuiMenuItem.selected {
  color: blue;
}
```

```jsx
<MenuItem selected classes={{ root: 'MuiMenuItem', selected: 'selected' }}>
```

#### Why do I need to increase specificity to override one component state?

By design, the CSS specification makes the pseudo-classes increase the specificity.
For consistency, Material-UI increases the specificity of its custom states.
This has one important advantage, it's allowing you to cherry-pick the state you want to customize.

### Use `$ruleName` to reference a local rule within the same style sheet

The [jss-nested](https://github.com/cssinjs/jss-nested) plugin (available by default) can make the process of increasing specificity easier.

packages/material-ui-lab/src/Slider/Slider.js:266:      return { currentState: 'disabled' };
packages/material-ui-lab/src/Slider/Slider.js:269:    if (!nextProps.disabled && prevState.currentState === 'disabled') {
packages/material-ui-lab/src/Slider/Slider.js:316:    this.setState({ currentState: 'focused' });
packages/material-ui-lab/src/Slider/Slider.js:481:      case 'disabled':
packages/material-ui-lab/src/Slider/Slider.js:548:      [classes.focused]: !disabled && currentState === 'focused',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:14:  'checked',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:15:  'disabled',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:17:  'focused',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:18:  'focusVisible',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:20:  'expanded',
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js:21:  'selected',
packages/material-ui/src/Icon/Icon.js:90:  color: PropTypes.oneOf(['inherit', 'primary', 'secondary', 'action', 'error', 'disabled']),
packages/material-ui/src/InputBase/InputBase.js:185:    if (formControlState({ props: this.props, muiFormControl, states: ['disabled'] }).disabled) {
packages/material-ui/src/InputBase/InputBase.js:322:      states: ['disabled', 'error', 'margin', 'required', 'filled'],
packages/material-ui/src/InputBase/InputBase.test.js:386:    describe('focused', () => {
packages/material-ui/src/InputLabel/InputLabel.test.js:83:    ['filled', 'focused'].forEach(state => {
packages/material-ui/src/internal/SwitchBase.test.js:398:    describe('disabled', () => {
packages/material-ui/src/FormHelperText/FormHelperText.js:64:    states: ['variant', 'margin', 'disabled', 'error', 'filled', 'focused', 'required'],
packages/material-ui/src/FormHelperText/FormHelperText.test.js:64:    ['error', 'disabled'].forEach(visualState => {
packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:132:    describe('disabled', () => {
packages/material-ui/src/FormControlLabel/FormControlLabel.js:83:  ['checked', 'name', 'onChange', 'value', 'inputRef'].forEach(key => {
packages/material-ui/src/styles/createMuiTheme.js:53:    const statesWarning = ['disabled', 'focused', 'selected', 'checked'];
packages/material-ui/src/SvgIcon/SvgIcon.js:111:  color: PropTypes.oneOf(['inherit', 'primary', 'secondary', 'action', 'error', 'disabled']),
packages/material-ui/src/FormLabel/FormLabel.js:61:    states: ['required', 'focused', 'disabled', 'error', 'filled'],
packages/material-ui/src/FormLabel/FormLabel.test.js:86:    ['error', 'focused'].forEach(visualState => {
docs/src/pages/utils/popper/ScrollPlayground.js:166:      enabled: ${preventOverflow !== 'disabled'},
docs/src/pages/utils/popper/ScrollPlayground.js:167:      boundariesElement: '${preventOverflow === 'disabled' ? 'scrollParent' : preventOverflow}',
docs/src/pages/utils/popper/ScrollPlayground.js:217:                    enabled: preventOverflow !== 'disabled',
docs/src/pages/utils/popper/ScrollPlayground.js:219:                      preventOverflow === 'disabled' ? 'scrollParent' : preventOverflow,

~~~

#### 9. bash

~~~
cd /testbed && sed -n 40,100p packages/material-ui/src/styles/createMuiTheme.js; grep -n "overrides\|disabled\|focused" -B3 -A25 packages/material-ui/src/styles/createMuiTheme.test.js | tail -80; grep -rnE "(focusVisible|focused|disabled|selected|checked|expanded|error|required)'?: ?'" docs/src/pages/premium-themes docs/src/pages --include=*.js --include=*.tsx --include=*.ts| sort -u | head -20; grep -rn "pseudo\|state class\|internal state" docs/src/pages/guides/migration-v3/*.md docs/src/pages/css-in-js/api/api.md; sed -n 1,25p docs/src/pages/premium-themes/instapaper/theme/instapaper/components/input.js; git log --oneline -3 -- packages/material-ui/src/styles/createMuiTheme.js
~~~

**Result 9**

~~~
exit code 0, 0.5s
      {
        shape,
        transitions,
        zIndex,
      },
      other,
      {
        isMergeableObject: isPlainObject,
      },
    ),
  };

  if (process.env.NODE_ENV !== 'production') {
    const statesWarning = ['disabled', 'focused', 'selected', 'checked'];
    const traverse = (node, parentKey, depth = 1) => {
      let key;

      // eslint-disable-next-line guard-for-in, no-restricted-syntax
      for (key in node) {
        const child = node[key];
        if (depth === 1) {
          if (key.indexOf('Mui') === 0 && child) {
            traverse(child, key, depth + 1);
          }
        } else if (statesWarning.indexOf(key) !== -1 && Object.keys(child).length > 0) {
          warning(
            false,
            [
              `Material-UI: the \`${parentKey}\` component increases ` +
                `the CSS specificity of the \`${key}\` internal state.`,
              'You can not override it like this: ',
              JSON.stringify(node, null, 2),
              '',
              'Instead, you need to use the $ruleName syntax:',
              JSON.stringify(
                {
                  root: {
                    [`&$${key}`]: child,
                  },
                },
                null,
                2,
              ),
              '',
              'https://material-ui.com/customization/overrides#internal-states',
            ].join('\n'),
          );
        }
      }
    };

    traverse(other.overrides);
  }

  warning(
    muiTheme.shadows.length === 25,
    'Material-UI: the shadows array provided to createMuiTheme should support 25 elevations.',
  );

  return muiTheme;
}
91-    });
92-  });
93-
94:  describe('overrides', () => {
95-    beforeEach(() => {
96-      consoleErrorMock.spy();
97-    });
98-
99-    afterEach(() => {
100-      consoleErrorMock.reset();
101-    });
102-
103-    it('should warn when trying to override an internal state the wrong way', () => {
104:      createMuiTheme({ overrides: { Button: { disabled: { color: 'blue' } } } });
105-      assert.strictEqual(consoleErrorMock.args().length, 0);
106:      createMuiTheme({ overrides: { MuiButton: { root: { color: 'blue' } } } });
107-      assert.strictEqual(consoleErrorMock.args().length, 0);
108:      createMuiTheme({ overrides: { MuiButton: { disabled: { color: 'blue' } } } });
109-      assert.strictEqual(consoleErrorMock.args().length, 1);
110-      assert.match(
111-        consoleErrorMock.args()[0][0],
112:        /the `MuiButton` component increases the CSS specificity of the `disabled` internal state./,
113-      );
114-    });
115-  });
116-});
docs/src/pages/premium-themes/instapaper/theme/core/classes.js:131:  focused: 'notched-outline--focused',
docs/src/pages/premium-themes/instapaper/theme/core/classes.js:136:  focused: 'outlined-input--notched-outline',
docs/src/pages/premium-themes/instapaper/theme/instapaper/variables.js:41:  disabled: 'rgba(255, 255, 255, 0.38)',
docs/src/pages/premium-themes/tweeper/theme/core/classes.js:140:  focused: 'notched-outline--focused',
docs/src/pages/premium-themes/tweeper/theme/core/classes.js:145:  focused: 'outlined-input--notched-outline',
docs/src/pages/premium-themes/tweeper/theme/tweeper/variables.js:45:  disabled: 'rgba(255, 255, 255, 0.38)',
export default ({ nest, primary, NOTCHED_OUTLINE }) => ({
  MuiOutlinedInput: {
    root: {
      '& svg': {
        fontSize: 16,
        color: '#999999',
      },
      [nest(NOTCHED_OUTLINE.focused)]: {
        border: `2px solid ${primary.main}`,
      },
      backgroundColor: '#fafafa',
      borderRadius: 3,
    },
    notchedOutline: {
      border: '1px solid #dbdbdb',
    },
    input: {
      padding: '5px 10px 5px 0',
      fontSize: 14,
      lineHeight: '18px',
    },
  },
});
8f76893fa [Grid] Use a unitless spacing API (#14099)
bd5b8a7b7 [theme] Improve the state warning (#14412)
db04cf49f [docs] Improve the state override story (#13919)

~~~

#### 10. bash

~~~
cd /testbed && sed -n 45,140p packages/material-ui/src/ListItem/ListItem.test.js; sed -n 1,60p packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js; ls packages/material-ui/test/integration packages/material-ui/test; grep -rn "generateClassName\|focusVisible" packages/material-ui-styles/src/*/*.test.js | grep -v createGenerate | head; sed -n 85,97p docs/src/pages/customization/overrides/overrides-de.md; sed -n 1,30p docs/src/pages/customization/overrides/ClassesState.js; for f in docs/src/pages/css-in-js/advanced/advanced.md; do grep -n "deterministic" -A8 $f | head -40; done; cat docs/src/pages/demos/text-fields/CustomizedInputs.js | sed -n 8,34p
~~~

**Result 10**

~~~
exit code 0, 0.4s
    assert.strictEqual(listItem.hasClass(classes.gutters), true);
  });

  it('should render with the selected class', () => {
    const wrapper = mount(<ListItem selected />);
    const listItem = wrapper.find('li');
    assert.strictEqual(listItem.hasClass(classes.selected), true);
  });

  it('should disable the gutters', () => {
    const wrapper = mount(<ListItem disableGutters />);
    const listItem = wrapper.find('li');
    assert.strictEqual(listItem.hasClass(classes.gutters), false);
  });

  describe('prop: button', () => {
    it('renders a div', () => {
      const wrapper = mount(<ListItem button />);
      assert.strictEqual(findOutermostIntrinsic(wrapper).type(), 'div');
    });
  });

  describe('context: dense', () => {
    it('should forward the context', () => {
      let context = null;
      const wrapper = mount(
        <ListItem>
          <ListContext.Consumer>
            {options => {
              context = options;
            }}
          </ListContext.Consumer>
        </ListItem>,
      );
      assert.strictEqual(context.dense, false);
      wrapper.setProps({ dense: true });
      assert.strictEqual(context.dense, true);
    });
  });

  describe('secondary action', () => {
    it('should wrap with a container', () => {
      const wrapper = mount(
        <ListItem>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      const listItem = findOutermostIntrinsic(wrapper);
      assert.strictEqual(listItem.hasClass(classes.container), true);
      assert.strictEqual(wrapper.find('li > div').exists(), true);
    });

    it('should accept a component property', () => {
      const wrapper = mount(
        <ListItem component="span">
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      const listItem = findOutermostIntrinsic(wrapper);
      assert.strictEqual(listItem.hasClass(classes.container), true);
      assert.strictEqual(wrapper.find('li > span').exists(), true);
    });

    it('should accept a button property', () => {
      const wrapper = mount(
        <ListItem button>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      const listItem = findOutermostIntrinsic(wrapper);
      assert.strictEqual(listItem.hasClass(classes.container), true);
      assert.strictEqual(listItem.childAt(0).type(), ButtonBase);
    });

    it('should accept a ContainerComponent property', () => {
      const wrapper = mount(
        <ListItem ContainerComponent="div">
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      const listItem = wrapper.find('div').first();
      assert.strictEqual(listItem.hasClass(classes.container), true);
      assert.strictEqual(wrapper.find('div > div').exists(), true);
    });

    it('should allow customization of the wrapper', () => {
      const wrapper = mount(
        <ListItem ContainerProps={{ className: 'bubu' }}>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
import React from 'react';
import PropTypes from 'prop-types';
import { assert } from 'chai';
import { spy } from 'sinon';
import {
  createMount,
  describeConformance,
  getClasses,
  findOutermostIntrinsic,
} from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import Paper from '../Paper';
import ExpansionPanel from './ExpansionPanel';
import ExpansionPanelSummary from '../ExpansionPanelSummary';
import Collapse from '../Collapse';

describe('<ExpansionPanel />', () => {
  let mount;
  let classes;
  const minimalChildren = [<ExpansionPanelSummary key="header" />];

  before(() => {
    // StrictModeViolation: uses Collapse
    mount = createMount({ strict: false });
    classes = getClasses(<ExpansionPanel>{minimalChildren}</ExpansionPanel>);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<ExpansionPanel>{minimalChildren}</ExpansionPanel>, () => ({
    classes,
    inheritComponent: Paper,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
  }));

  it('should render and not be controlled', () => {
    const wrapper = mount(<ExpansionPanel>{minimalChildren}</ExpansionPanel>);
    const root = wrapper.find(`.${classes.root}`).first();
    assert.strictEqual(root.type(), Paper);
    assert.strictEqual(root.props().square, false);
    wrapper.setProps({ expanded: true });
    assert.strictEqual(root.hasClass(classes.expanded), false, 'uncontrolled');
  });

  it('should handle defaultExpanded prop', () => {
    const wrapper = mount(<ExpansionPanel defaultExpanded>{minimalChildren}</ExpansionPanel>);
    assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.expanded), true);
  });

  it('should render the summary and collapse elements', () => {
    const wrapper = mount(
      <ExpansionPanel>
        <ExpansionPanelSummary>Summary</ExpansionPanelSummary>
        <div id="panel-content">Hello</div>
      </ExpansionPanel>,
    );
packages/material-ui/test:
integration
typescript
umd

packages/material-ui/test/integration:
Menu.test.js
MenuList.test.js
NestedMenu.test.js
Select.test.js
TableCell.test.js
TableRow.test.js
fixtures
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js:21:  let generateClassName;
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js:92:          generateClassName={generateClassName}
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js:110:          generateClassName={generateClassName}
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js:123:          generateClassName={generateClassName}
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:39:  let generateClassName;
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:201:            generateClassName={generateClassName}
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:234:            generateClassName={generateClassName}
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:302:          generateClassName={generateClassName}
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:497:          generateClassName={generateClassName}
packages/material-ui-styles/src/styled/styled.test.js:38:      <StylesProvider sheetsRegistry={sheetsRegistry} generateClassName={generateClassName}>

```jsx
<Button disabled className="button">
```

Manchmal können Sie keine **Pseudoklasse** verwenden, da der Zustand nicht in der Plattform existiert. Nehmen wir die Menüpunkt Komponente und den *selected* Zustand als Beispiel. Abgesehen vom Zugriff auf verschachtelte Elemente kann die `classes` Eigenschaft verwendet werden, um die internen Zustände von Material-UI-Komponenten anzupassen:

```css
.menu-item {
  color: black;
}
/* Wir erhöhen die Spezifität */
.menu-item.selected {
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Button from '@material-ui/core/Button';

const styles = {
  root: {
    background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)',
    borderRadius: 3,
    border: 0,
    color: 'white',
    height: 48,
    padding: '0 30px',
    boxShadow: '0 3px 5px 2px rgba(255, 105, 135, .3)',
    // $disabled is a reference to the local disabled
    // rule within the same style sheet.
    // By using &, we increase the specificity.
    '&$disabled': {
      background: 'rgba(0, 0, 0, 0.12)',
      color: 'white',
      boxShadow: 'none',
    },
  },
  disabled: {},
};

function ClassesState(props) {
  const { classes } = props;
  return (
    <Button
115:However, the class names are often non-deterministic. How can a parent component override the style of a nested element?
116-
117-### withStyles
118-
119-This is the simplest case. the wrapped component accepts a `classes` prop,
120-it simply merges the class names provided with the style sheet.
121-
122-```jsx
123-const Nested = withStyles({
--
419:By default, the class names generated by `@material-ui/styles` are **non-deterministic**; you can't rely on them to stay the same. Let's take the following style as an example:
420-
421-```js
422-const useStyles = makeStyles({
423-  root: {
424-    opacity: 1,
425-  },
426-});
427-```
--
432:The non-deterministic nature of the class names enables style isolation.
433-
434-- In **development**, the class name is: `.makeStyles-root-123`, following this logic:
435-
436-```js
437-const sheetName = 'makeStyles';
438-const ruleName = 'root';
439-const identifier = 123;
440-
--
456:When the following conditions are met, the class names are **deterministic**:
457-
458-- Only one theme provider is used (**No theme nesting**)
459-- The style sheet has a name that starts with `Mui`. (All Material-UI components)
460-- The `disableGlobal` option of the [class name generator](/css-in-js/api/#creategenerateclassname-options-class-name-generator) is `false`. (The default)
461-
462-These conditions are met with the most common use cases of `@material-ui/core`.
463-For instance, this style sheet:
464-
import FormControl from '@material-ui/core/FormControl';
import green from '@material-ui/core/colors/green';

const CssTextField = withStyles({
  root: {
    '& label.focused': {
      color: 'green',
    },
    '& .MuiInput-underline:after': {
      borderBottomColor: 'green',
    },
    '& .MuiOutlinedInput-root': {
      '& fieldset': {
        borderColor: 'red',
      },
      '&:hover fieldset': {
        borderColor: 'yellow',
      },
      '&.focused fieldset': {
        borderColor: 'green',
      },
    },
  },
})(TextField);

const BootstrapInput = withStyles(theme => ({
  root: {

~~~

#### 11. bash

~~~
cd /testbed && sed -n 625,650p packages/material-ui/src/ButtonBase/ButtonBase.test.js; sed -n 1,40p packages/material-ui/src/FormControlLabel/FormControlLabel.test.js; sed -n 125,175p packages/material-ui/src/FormControlLabel/FormControlLabel.test.js; sed -n 60,110p packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js; cat test/mocha.opts .mocharc* 2>/dev/null; cat packages/material-ui/src/test-utils/getClasses.js; git diff package.json; grep -rnE "^\s+(focusVisible|expanded|error|required): \{[^}]*$" docs/src --include=*.js --include=*.tsx
~~~

**Result 11**

~~~
exit code 0, 0.8s

  describe('prop: action', () => {
    it('should be able to focus visible the button', () => {
      let buttonActions = {};
      const wrapper = mount(
        <ButtonBase
          theme={{}}
          classes={{}}
          action={actions => {
            buttonActions = actions;
          }}
          focusVisibleClassName="focusVisible"
        >
          Hello
        </ButtonBase>,
      );

      assert.strictEqual(typeof buttonActions.focusVisible, 'function');
      buttonActions.focusVisible();
      wrapper.update();
      assert.strictEqual(wrapper.find('button').getDOMNode(), document.activeElement);
      assert.strictEqual(wrapper.find('.focusVisible').exists(), true);
    });
  });

  describe('rerender', () => {
import React from 'react';
import PropTypes from 'prop-types';
import { assert } from 'chai';
import {
  createMount,
  describeConformance,
  findOutermostIntrinsic,
  getClasses,
} from '@material-ui/core/test-utils';
import Checkbox from '../Checkbox';
import FormControlLabel from './FormControlLabel';
import FormControlContext from '../FormControl/FormControlContext';

describe('<FormControlLabel />', () => {
  let mount;
  let classes;

  before(() => {
    // StrictModeViolation: uses Checkbox in test
    mount = createMount({ strict: false });
    classes = getClasses(<FormControlLabel label="Pizza" control={<div />} />);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<FormControlLabel label="Pizza" control={<Checkbox />} />, () => ({
    classes,
    inheritComponent: 'label',
    mount,
    refInstanceof: window.HTMLLabelElement,
    skip: ['componentProp'],
  }));

  it('should render the label text inside an additional element', () => {
    const wrapper = findOutermostIntrinsic(
      mount(<FormControlLabel label="Pizza" control={<div />} />),
    );
    assert.strictEqual(wrapper.name(), 'label');
      it('should be overridden by props', () => {
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.disabled), false);
        wrapper.setProps({ disabled: true });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.disabled), true);
      });
    });

    describe('disabled', () => {
      beforeEach(() => {
        setFormControlContext({ disabled: true });
      });

      it('should have the disabled class', () => {
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.disabled), true);
      });

      it('should honor props', () => {
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.disabled), true);
        wrapper.setProps({ disabled: false });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.disabled), false);
      });
    });
  });

  it('should not inject extra properties', () => {
    const Control = props => <div name="name" {...props} />;
    const wrapper = mount(<FormControlLabel label="Pizza" control={<Control />} />);
    assert.strictEqual(wrapper.find('div').props().name, 'name');
  });

  it('should forward some properties', () => {
    const wrapper = mount(<FormControlLabel value="value" label="Pizza" control={<div />} />);
    assert.strictEqual(wrapper.find('div').props().value, 'value');
  });
});
    );

    assert.strictEqual(
      wrapper
        .find('[aria-expanded=false]')
        .hostNodes()
        .text(),
      'Summary',
    );
    assert.strictEqual(
      wrapper
        .find(Collapse)
        .find('div#panel-content')
        .text(),
      'Hello',
    );
  });

  it('should be controlled', () => {
    const wrapper = mount(<ExpansionPanel expanded>{minimalChildren}</ExpansionPanel>);
    const panel = wrapper.find(`.${classes.root}`).first();
    assert.strictEqual(panel.hasClass(classes.expanded), true);
    wrapper.setProps({ expanded: false });
    assert.strictEqual(wrapper.hasClass(classes.expanded), false);
  });

  it('should call onChange when clicking the summary element', () => {
    const handleChange = spy();
    const wrapper = mount(
      <ExpansionPanel onChange={handleChange}>{minimalChildren}</ExpansionPanel>,
    );
    wrapper.find(ExpansionPanelSummary).simulate('click');
    assert.strictEqual(handleChange.callCount, 1);
  });

  it('when controlled should call the onChange', () => {
    const handleChange = spy();
    const wrapper = mount(
      <ExpansionPanel onChange={handleChange} expanded>
        {minimalChildren}
      </ExpansionPanel>,
    );
    wrapper.find(ExpansionPanelSummary).simulate('click');
    assert.strictEqual(handleChange.callCount, 1);
    assert.strictEqual(handleChange.args[0][1], false);
  });

  it('when undefined onChange and controlled should not call the onChange', () => {
    const handleChange = spy();
    const wrapper = mount(
      <ExpansionPanel onChange={handleChange} expanded>
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
import React from 'react';
import createShallow from './createShallow';

const shallow = createShallow();

// Helper function to extract the classes from a styleSheet.
export default function getClasses(element) {
  const { useStyles } = element.type;

  let classes;
  function Listener() {
    classes = useStyles(element.props);
    return null;
  }
  shallow(<Listener />);

  return classes;
}
diff --git a/package.json b/package.json
index a28679a61..acfd2c930 100644
--- a/package.json
+++ b/package.json
@@ -77,16 +77,21 @@
     "@emotion/styled": "^10.0.0",
     "@trendmicro/react-interpolate": "0.5.5",
     "@types/autosuggest-highlight": "^3.1.0",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
     "@types/lodash": "^4.14.123",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.8.10",
     "@types/react-autosuggest": "^9.3.7",
-    "@types/react-dom": "^16.0.9",
+    "@types/react-dom": "^19.1.8",
     "@types/react-router-dom": "^4.3.1",
     "@types/react-select": "^2.0.14",
     "@types/react-swipeable-views": "^0.13.0",
     "@types/react-text-mask": "^5.4.2",
     "@types/react-window": "^1.7.0",
+    "@types/sinon": "^17.0.4",
     "@types/styled-components": "^4.1.11",
     "@zeit/next-typescript": "^1.1.1",
     "address": "^1.0.3",
docs/src/pages/demos/snackbars/CustomizedSnackbars.tsx:28:  error: {
docs/src/pages/demos/snackbars/CustomizedSnackbars.js:28:  error: {
docs/src/pages/premium-themes/onepirate/modules/theme.js:22:    error: {
docs/src/pages/premium-themes/onepirate/modules/form/FormFeedback.js:11:  error: {
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js:59:    focusVisible: {

~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.test.js",
 "old": "      'MuiButton-root-2',\n    );\n  });\n",
 "new": "      'MuiButton-root-2',\n    );\n  });\n\n  describe('pseudo classes', () => {\n    [\n      'checked',\n      'disabled',\n      'error',\n      'focused',\n      'focusVisible',\n      'required',\n      'expanded',\n      'selected',\n    ].forEach(key => {\n      it(`should prefix the global ${key} class name`, () => {\n        const styleSheet = { options: { name: 'MuiButton', theme: {} } };\n        assert.strictEqual(createGenerateClassName()({ key }, styleSheet), `Mui-${key}`);\n      });\n    });\n\n    it('should share the class name between the components', () => {\n      const generateClassName = createGenerateClassName();\n      const rule = { key: 'disabled' };\n      assert.strictEqual(\n        generateClassName(rule, { options: { name: 'MuiListItem', theme: {} } }),\n        'Mui-disabled',\n      );\n      assert.strictEqual(\n        generateClassName(rule, {\n          options: { name: 'MuiFormControlLabel', theme: { [nested]: true } },\n        }),\n        'Mui-disabled',\n      );\n    });\n\n    it('should not be global when the style sheet is not', () => {\n      const rule = { key: 'disabled' };\n      assert.strictEqual(\n        createGenerateClassName()(rule, { options: { name: 'Button', theme: {} } }),\n        'disabled-1',\n      );\n      assert.strictEqual(\n        createGenerateClassName()(rule, { options: { name: 'MuiButton', link: true, theme: {} } }),\n        'disabled-1',\n      );\n      assert.strictEqual(\n        createGenerateClassName({ disableGlobal: true })(rule, {\n          options: { name: 'MuiButton', theme: {} },\n        }),\n        'disabled-1',\n      );\n    });\n  });\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
cd /testbed && cat docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js; grep -rn "ListItem\b.*{\|classes={{" docs/src --include=*.js --include=*.tsx | grep -n "focusVisible\|disabled:" ; grep -rnE "focusVisible|MuiExpansionPanel|MuiListItem" docs/src --include=*.js --include=*.tsx --include=*.md | head -20
~~~

**Result 13**

~~~
exit code 0, 0.4s
export default ({ theme, white, nest, ICON, TEXT }) => ({
  MuiListSubheader: {
    root: {
      fontSize: 19,
      fontWeight: 700,
      color: theme.palette.text.primary,
      padding: '0 15px',
      textAlign: 'left',
      lineHeight: '25px',
      borderBottom: '1px solid #e6ecf0',
    },
    gutters: {
      [theme.breakpoints.up('sm')]: {
        padding: '10px 15px',
        paddingLeft: 10,
        paddingRight: 10,
      },
    },
  },
  MuiListItemText: {
    root: {
      [nest(TEXT.tertiary)]: {
        fontSize: 13,
        paddingTop: 5,
        [nest(ICON.root)]: {
          fontSize: 16,
          verticalAlign: 'text-bottom',
        },
      },
    },
    primary: {
      fontWeight: 700,
      lineHeight: 1.3125,
    },
    secondary: {
      lineHeight: 1.3125,
      color: '#657786',
    },
  },
  MuiListItem: {
    root: {
      userSelect: 'initial',
    },
    gutters: {
      padding: '15px 10px',
      paddingLeft: 10,
      paddingRight: 10,
      [theme.breakpoints.up('sm')]: {
        padding: '15px 10px',
        paddingLeft: 10,
        paddingRight: 10,
      },
    },
    button: {
      '&:hover': {
        backgroundColor: '#f5f8fa',
      },
    },
    focusVisible: {
      backgroundColor: 'rgba(230, 236, 240, 0.7)',
    },
  },
  MuiList: {
    root: {
      background: white.text,
    },
    padding: {
      paddingTop: 0,
      paddingBottom: 0,
    },
  },
});
docs/src/pages/demos/buttons/ButtonBases.js:38:    '&:hover, &$focusVisible': {
docs/src/pages/demos/buttons/ButtonBases.js:51:  focusVisible: {},
docs/src/pages/demos/buttons/ButtonBases.js:107:          focusVisibleClassName={classes.focusVisible}
docs/src/pages/demos/buttons/ButtonBases.tsx:39:      '&:hover, &$focusVisible': {
docs/src/pages/demos/buttons/ButtonBases.tsx:52:    focusVisible: {},
docs/src/pages/demos/buttons/ButtonBases.tsx:109:          focusVisibleClassName={classes.focusVisible}
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:3:import MuiExpansionPanel from '@material-ui/core/ExpansionPanel';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:4:import MuiExpansionPanelSummary from '@material-ui/core/ExpansionPanelSummary';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:5:import MuiExpansionPanelDetails from '@material-ui/core/ExpansionPanelDetails';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:23:})(MuiExpansionPanel);
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:41:})(MuiExpansionPanelSummary);
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.tsx:47:}))(MuiExpansionPanelDetails);
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:3:import MuiExpansionPanel from '@material-ui/core/ExpansionPanel';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:4:import MuiExpansionPanelSummary from '@material-ui/core/ExpansionPanelSummary';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:5:import MuiExpansionPanelDetails from '@material-ui/core/ExpansionPanelDetails';
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:23:})(MuiExpansionPanel);
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:41:})(MuiExpansionPanelSummary);
docs/src/pages/demos/expansion-panels/CustomizedExpansionPanels.js:47:}))(MuiExpansionPanelDetails);
docs/src/pages/demos/switches/CustomizedSwitches.js:42:    '&$focusVisible $thumb': {
docs/src/pages/demos/switches/CustomizedSwitches.js:59:  focusVisible: {},

~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "  it('should not inject extra properties', () => {",
 "new": "  describe('global pseudo classes', () => {\n    // Only run the test on node.\n    if (!/jsdom/.test(window.navigator.userAgent)) {\n      return;\n    }\n\n    it('should not be impacted by the disabled style of the other components', () => {\n      const wrapper = mount(\n        <div>\n          <ListItem disabled />\n          <ExpansionPanel disabled>\n            <ExpansionPanelSummary />\n          </ExpansionPanel>\n          <FormControlLabel disabled control={<Switch value=\"checkedD\" />} label=\"Disabled\" />\n        </div>,\n      );\n      const getStyle = selector =>\n        window.getComputedStyle(wrapper.getDOMNode().querySelector(selector));\n\n      assert.strictEqual(getStyle('li').opacity, '0.5');\n      assert.notStrictEqual(getStyle('label').opacity, '0.5');\n      assert.notStrictEqual(getStyle('label').backgroundColor, 'rgba(0, 0, 0, 0.12)');\n    });\n  });\n\n  it('should not inject extra properties', () => {"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "import Checkbox from '../Checkbox';\n",
 "new": "import Checkbox from '../Checkbox';\nimport ExpansionPanel from '../ExpansionPanel';\nimport ExpansionPanelSummary from '../ExpansionPanelSummary';\nimport ListItem from '../ListItem';\nimport Switch from '../Switch';\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "  it('should disable the gutters', () => {",
 "new": "  it('should not style the global pseudo classes directly', () => {\n    const rules = styles(createMuiTheme());\n    assert.deepEqual(rules.focusVisible, {});\n    assert.deepEqual(rules.disabled, {});\n    assert.deepEqual(rules.selected, {});\n    assert.deepEqual(rules.root['&$disabled'], { opacity: 0.5 });\n  });\n\n  it('should disable the gutters', () => {"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "import ListItem from './ListItem';\n",
 "new": "import createMuiTheme from '../styles/createMuiTheme';\nimport ListItem, { styles } from './ListItem';\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js",
 "old": "  it('should handle defaultExpanded prop', () => {",
 "new": "  it('should not style the global pseudo classes directly', () => {\n    const rules = styles(createMuiTheme());\n    assert.deepEqual(rules.expanded, {});\n    assert.deepEqual(rules.disabled, {});\n  });\n\n  it('should handle defaultExpanded prop', () => {"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js",
 "old": "import ExpansionPanel from './ExpansionPanel';\n",
 "new": "import createMuiTheme from '../styles/createMuiTheme';\nimport ExpansionPanel, { styles } from './ExpansionPanel';\n"
}
~~~

**Result 19**

~~~
Edited packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/styles/createMuiTheme.test.js",
 "old": "        /the `MuiButton` component increases the CSS specificity of the `disabled` internal state./,\n      );\n    });\n",
 "new": "        /the `MuiButton` component increases the CSS specificity of the `disabled` internal state./,\n      );\n    });\n\n    ['checked', 'error', 'focused', 'focusVisible', 'required', 'expanded', 'selected'].forEach(\n      state => {\n        it(`should warn when trying to override the ${state} internal state the wrong way`, () => {\n          createMuiTheme({ overrides: { MuiButton: { [state]: {} } } });\n          assert.strictEqual(consoleErrorMock.args().length, 0);\n          createMuiTheme({ overrides: { MuiButton: { [state]: { color: 'blue' } } } });\n          assert.strictEqual(consoleErrorMock.args().length, 1);\n          assert.include(consoleErrorMock.args()[0][0], `of the \\`${state}\\` internal state.`);\n        });\n      },\n    );\n"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/styles/createMuiTheme.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui-styles/src/createGenerateClassName/*.test.js packages/material-ui/src/{ListItem/ListItem,ExpansionPanel/ExpansionPanel,FormControlLabel/FormControlLabel,styles/createMuiTheme}.test.js 2>&1 | grep -v \"^\\s*at \" | head -150",
 "timeout_s": 300
}
~~~

**Result 21**

~~~
exit code 124 (went idle without ending and was stopped), 151.8s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․!!!!!!!!!․․․․․․․․․․․!․․․․․․․․․․․․․․․․․!․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․!․․․․․․․․․!․!!!․

  73 passing (1s)
  16 failing

  1) createGenerateClassName
       pseudo classes
         should prefix the global checked class name:

      AssertionError: expected 'checked' to equal 'Mui-checked'
      + expected - actual

      -checked
      +Mui-checked


  2) createGenerateClassName
       pseudo classes
         should prefix the global disabled class name:

      AssertionError: expected 'disabled' to equal 'Mui-disabled'
      + expected - actual

      -disabled
      +Mui-disabled


  3) createGenerateClassName
       pseudo classes
         should prefix the global error class name:

      AssertionError: expected 'error' to equal 'Mui-error'
      + expected - actual

      -error
      +Mui-error


  4) createGenerateClassName
       pseudo classes
         should prefix the global focused class name:

      AssertionError: expected 'focused' to equal 'Mui-focused'
      + expected - actual

      -focused
      +Mui-focused


  5) createGenerateClassName
       pseudo classes
         should prefix the global focusVisible class name:

      AssertionError: expected 'focusVisible' to equal 'Mui-focusVisible'
      + expected - actual

      -focusVisible
      +Mui-focusVisible


  6) createGenerateClassName
       pseudo classes
         should prefix the global required class name:

      AssertionError: expected 'required' to equal 'Mui-required'
      + expected - actual

      -required
      +Mui-required


  7) createGenerateClassName
       pseudo classes
         should prefix the global expanded class name:

      AssertionError: expected 'expanded' to equal 'Mui-expanded'
      + expected - actual

      -expanded
      +Mui-expanded


  8) createGenerateClassName
       pseudo classes
         should prefix the global selected class name:

      AssertionError: expected 'selected' to equal 'Mui-selected'
      + expected - actual

      -selected
      +Mui-selected


  9) createGenerateClassName
       pseudo classes
         should share the class name between the components:

      AssertionError: expected 'disabled' to equal 'Mui-disabled'
      + expected - actual

      -disabled
      +Mui-disabled


  10) <ListItem />
       should not style the global pseudo classes directly:

      AssertionError: expected { Object (backgroundColor) } to deeply equal {}
      + expected - actual

      -{
      -  "backgroundColor": "rgba(0, 0, 0, 0.14)"
      -}
      +{}


  11) <ExpansionPanel />
       should not style the global pseudo classes directly:

      AssertionError: expected { Object (backgroundColor) } to deeply equal {}
      + expected - actual

      -{
      -  "backgroundColor": "rgba(0, 0, 0, 0.12)"
      -}
      +{}


  12) <FormControlLabel />
       global pseudo classes
         should not be impacted by the disabled style of the other components:

      AssertionError: expected '' to equal '0.5'
      + expected - actual

      +0.5


  13) createMuiTheme
       overrides
         should warn when trying to override the error internal state the wrong way:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js",
 "old": "        return rule.key;\n      }",
 "new": "        return `Mui-${rule.key}`;\n      }"
}
~~~

**Result 22**

~~~
Edited packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js",
 "old": " * being untouched by simple user overrides.\n */",
 "new": " * being untouched by simple user overrides.\n *\n * The generated class names (e.g. `Mui-disabled`) are shared between all the components.\n * These style rules have to be empty, use `&$disabled` in another rule to style the state.\n */"
}
~~~

**Result 23**

~~~
Edited packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "    '&$selected, &$selected:hover': {\n      backgroundColor: theme.palette.action.selected,\n    },\n  },",
 "new": "    '&$focusVisible': {\n      backgroundColor: theme.palette.action.selected,\n    },\n    '&$selected, &$selected:hover': {\n      backgroundColor: theme.palette.action.selected,\n    },\n    '&$disabled': {\n      opacity: 0.5,\n    },\n  },"
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "  focusVisible: {\n    backgroundColor: theme.palette.action.selected,\n  },",
 "new": "  focusVisible: {},"
}
~~~

**Result 25**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "  disabled: {\n    opacity: 0.5,\n  },",
 "new": "  disabled: {},"
}
~~~

**Result 26**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "packages/material-ui/src/ExpansionPanel/ExpansionPanel.js",
 "old": "    disabled: {\n      backgroundColor: theme.palette.action.disabledBackground,\n    },",
 "new": "    disabled: {},"
}
~~~

**Result 27**

~~~
Edited packages/material-ui/src/ExpansionPanel/ExpansionPanel.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "packages/material-ui/src/ExpansionPanel/ExpansionPanel.js",
 "old": "      '&$expanded + &': {\n        '&:before': {\n          display: 'none',\n        },\n      },\n",
 "new": "      '&$expanded + &': {\n        '&:before': {\n          display: 'none',\n        },\n      },\n      '&$disabled': {\n        backgroundColor: theme.palette.action.disabledBackground,\n      },\n"
}
~~~

**Result 28**

~~~
Edited packages/material-ui/src/ExpansionPanel/ExpansionPanel.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "packages/material-ui/src/styles/createMuiTheme.js",
 "old": "    const statesWarning = ['disabled', 'focused', 'selected', 'checked'];",
 "new": "    // Keep in sync with the pseudo classes of createGenerateClassName.js.\n    const statesWarning = [\n      'checked',\n      'disabled',\n      'error',\n      'focused',\n      'focusVisible',\n      'required',\n      'expanded',\n      'selected',\n    ];"
}
~~~

**Result 29**

~~~
Edited packages/material-ui/src/styles/createMuiTheme.js (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js",
 "old": "      userSelect: 'initial',\n    },",
 "new": "      userSelect: 'initial',\n      '&$focusVisible': {\n        backgroundColor: 'rgba(230, 236, 240, 0.7)',\n      },\n    },"
}
~~~

#### 31. edit

~~~
{
 "path": "docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js",
 "old": "    focusVisible: {\n      backgroundColor: 'rgba(230, 236, 240, 0.7)',\n    },\n",
 "new": ""
}
~~~

**Result 30**

~~~
Edited docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js (1 replacement(s)).
~~~

**Result 31**

~~~
Edited docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "docs/src/pages/css-in-js/advanced/advanced.md",
 "old": ".MuiButton-outlined.disabled {",
 "new": ".MuiButton-outlined.Mui-disabled {"
}
~~~

#### 33. edit

~~~
{
 "path": "docs/src/pages/css-in-js/advanced/advanced.md",
 "old": "  label.focused {",
 "new": "  label.Mui-focused {"
}
~~~

**Result 32**

~~~
Edited docs/src/pages/css-in-js/advanced/advanced.md (1 replacement(s)).
~~~

**Result 33**

~~~
Edited docs/src/pages/css-in-js/advanced/advanced.md (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "docs/src/pages/css-in-js/advanced/advanced.md",
 "old": "    &.focused fieldset {",
 "new": "    &.Mui-focused fieldset {"
}
~~~

#### 35. edit

~~~
{
 "path": "docs/src/pages/css-in-js/advanced/GlobalClassName.js",
 "old": "  label.focused {",
 "new": "  label.Mui-focused {"
}
~~~

**Result 34**

~~~
Edited docs/src/pages/css-in-js/advanced/advanced.md (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "docs/src/pages/css-in-js/advanced/GlobalClassName.js",
 "old": "    &.focused fieldset {",
 "new": "    &.Mui-focused fieldset {"
}
~~~

**Result 35**

~~~
Edited docs/src/pages/css-in-js/advanced/GlobalClassName.js (1 replacement(s)).
~~~

**Result 36**

~~~
Edited docs/src/pages/css-in-js/advanced/GlobalClassName.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/CustomizedInputs.js",
 "old": "'& label.focused'",
 "new": "'& label.Mui-focused'"
}
~~~

**Result 37**

~~~
Edited docs/src/pages/demos/text-fields/CustomizedInputs.js (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/CustomizedInputs.js",
 "old": "'&.focused fieldset'",
 "new": "'&.Mui-focused fieldset'"
}
~~~

**Result 38**

~~~
Edited docs/src/pages/demos/text-fields/CustomizedInputs.js (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/CustomizedInputs.tsx",
 "old": "'& label.focused'",
 "new": "'& label.Mui-focused'"
}
~~~

**Result 39**

~~~
Edited docs/src/pages/demos/text-fields/CustomizedInputs.tsx (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/CustomizedInputs.tsx",
 "old": "'&.focused fieldset'",
 "new": "'&.Mui-focused fieldset'"
}
~~~

**Result 40**

~~~
Edited docs/src/pages/demos/text-fields/CustomizedInputs.tsx (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "docs/src/pages/customization/overrides/overrides.md",
 "old": ".MuiMenuItem.selected {",
 "new": ".MuiMenuItem.Mui-selected {"
}
~~~

#### 42. edit

~~~
{
 "path": "docs/src/pages/customization/overrides/overrides.md",
 "old": "selected: 'selected' }}",
 "new": "selected: 'Mui-selected' }}"
}
~~~

**Result 41**

~~~
Edited docs/src/pages/customization/overrides/overrides.md (1 replacement(s)).
~~~

**Result 42**

~~~
Edited docs/src/pages/customization/overrides/overrides.md (1 replacement(s)).
~~~

#### 43. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-styles/src/createGenerateClassName/*.test.js packages/material-ui/src/{ListItem/ListItem,ExpansionPanel/ExpansionPanel,FormControlLabel/FormControlLabel,styles/createMuiTheme}.test.js 2>&1 | grep -v \"^\\s*at \" | head -60; cat packages/material-ui/src/test-utils/createMount.js; grep '\"version\"' node_modules/jsdom/package.json; sed -n 1,60p packages/material-ui-styles/src/StylesProvider/StylesProvider.js; grep -rn \"injectFirst\\|getComputedStyle\" packages/*/src --include=*.test.js -l | grep -v node_modules",
 "timeout_s": 300
}
~~~

**Result 43**

~~~
exit code 0, 18.5s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․!․․․․․․․․․․․․․․․

  88 passing (4s)
  1 failing

  1) <FormControlLabel />
       global pseudo classes
         should not be impacted by the disabled style of the other components:

      AssertionError: expected '' to equal '0.5'
      + expected - actual

      +0.5




import React from 'react';
import ReactDOM from 'react-dom';
import * as PropTypes from 'prop-types';
import { mount as enzymeMount } from 'enzyme';

/**
 * Can't just mount <React.Fragment>{node}</React.Fragment>
 * because that swallows wrapper.setProps
 *
 * why class component:
 * https://github.com/airbnb/enzyme/issues/2043
 */
// eslint-disable-next-line react/prefer-stateless-function
class Mode extends React.Component {
  static propTypes = {
    /**
     * this is essentially children. However we can't use children because then
     * using `wrapper.setProps({ children })` would work differently if this component
     * would be the root.
     */
    __element: PropTypes.element.isRequired,
    __strict: PropTypes.bool.isRequired,
  };

  render() {
    // Excess props will come from e.g. enzyme setProps
    const { __element, __strict, ...other } = this.props;
    const Component = __strict ? React.StrictMode : React.Fragment;

    return <Component>{React.cloneElement(__element, other)}</Component>;
  }
}

// Generate an enhanced mount function.
export default function createMount(options = {}) {
  const { mount = enzymeMount, strict: globalStrict, ...globalEnzymeOptions } = options;

  const attachTo = window.document.createElement('div');
  attachTo.className = 'app';
  attachTo.setAttribute('id', 'app');
  window.document.body.insertBefore(attachTo, window.document.body.firstChild);

  const mountWithContext = function mountWithContext(node, localOptions = {}) {
    const { disableUnnmount = false, strict = globalStrict, ...localEnzymeOptions } = localOptions;

    if (!disableUnnmount) {
      ReactDOM.unmountComponentAtNode(attachTo);
    }

    // some tests require that no other components are in the tree
    // e.g. when doing .instance(), .state() etc.
    return mount(strict == null ? node : <Mode __element={node} __strict={Boolean(strict)} />, {
      attachTo,
      ...globalEnzymeOptions,
      ...localEnzymeOptions,
    });
  };

  mountWithContext.attachTo = attachTo;
  mountWithContext.cleanUp = () => {
    ReactDOM.unmountComponentAtNode(attachTo);
    attachTo.parentNode.removeChild(attachTo);
  };

  return mountWithContext;
}
  "version": "13.1.0",
import React from 'react';
import PropTypes from 'prop-types';
import warning from 'warning';
import { exactProp } from '@material-ui/utils';
import createGenerateClassName from '../createGenerateClassName';
import { create } from 'jss';
import jssPreset from '../jssPreset';

// Default JSS instance.
const jss = create(jssPreset());

// Use a singleton or the provided one by the context.
//
// The counter-based approach doesn't tolerate any mistake.
// It's much safer to use the same counter everywhere.
const generateClassName = createGenerateClassName();

// Exported for test purposes
export const sheetsManager = new Map();

const defaultOptions = {
  disableGeneration: false,
  generateClassName,
  jss,
  sheetsCache: null,
  sheetsManager,
  sheetsRegistry: null,
};

export const StylesContext = React.createContext(defaultOptions);

let injectFirstNode;

function StylesProvider(props) {
  const { children, injectFirst, ...localOptions } = props;

  const outerOptions = React.useContext(StylesContext);
  const context = { ...outerOptions, ...localOptions };

  warning(
    typeof window !== 'undefined' || context.sheetsManager,
    'Material-UI: you need to use the ServerStyleSheets API when rendering on the server.',
  );

  warning(
    !context.jss.options.insertionPoint || !injectFirst,
    'Material-UI: you cannot use a custom insertionPoint and <StylesContext injectFirst> at the same time.',
  );

  if (!context.jss.options.insertionPoint && injectFirst && typeof window !== 'undefined') {
    if (!injectFirstNode) {
      const head = document.head;
      injectFirstNode = document.createComment('mui-inject-first');
      head.insertBefore(injectFirstNode, head.firstChild);
    }
    context.jss.options.insertionPoint = injectFirstNode;
  }

  return <StylesContext.Provider value={context}>{children}</StylesContext.Provider>;
}
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js
packages/material-ui/src/InputBase/Textarea.test.js
packages/material-ui/src/FormControlLabel/FormControlLabel.test.js

~~~

#### 44. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "    // Only run the test on node.\n    if (!/jsdom/.test(window.navigator.userAgent)) {\n      return;\n    }\n\n    it('should not be impacted by the disabled style of the other components', () => {\n      const wrapper = mount(\n        <div>\n          <ListItem disabled />\n          <ExpansionPanel disabled>\n            <ExpansionPanelSummary />\n          </ExpansionPanel>\n          <FormControlLabel disabled control={<Switch value=\"checkedD\" />} label=\"Disabled\" />\n        </div>,\n      );\n      const getStyle = selector =>\n        window.getComputedStyle(wrapper.getDOMNode().querySelector(selector));\n\n      assert.strictEqual(getStyle('li').opacity, '0.5');\n      assert.notStrictEqual(getStyle('label').opacity, '0.5');\n      assert.notStrictEqual(getStyle('label').backgroundColor, 'rgba(0, 0, 0, 0.12)');\n    });",
 "new": "    it('should not be impacted by the disabled style of the other components', () => {\n      const sheetsRegistry = new SheetsRegistry();\n      const wrapper = mount(\n        <StylesProvider\n          sheetsManager={new Map()}\n          sheetsRegistry={sheetsRegistry}\n          generateClassName={createGenerateClassName()}\n        >\n          <div>\n            <ListItem disabled />\n            <ExpansionPanel disabled>\n              <ExpansionPanelSummary />\n            </ExpansionPanel>\n            <FormControlLabel disabled control={<Switch value=\"checkedD\" />} label=\"Disabled\" />\n          </div>\n        </StylesProvider>,\n      );\n\n      assert.strictEqual(\n        wrapper\n          .find('label')\n          .getDOMNode()\n          .classList.contains('Mui-disabled'),\n        true,\n      );\n      const css = sheetsRegistry.toString();\n      assert.include(css, '.MuiListItem-root.Mui-disabled {\\n  opacity: 0.5;\\n}');\n      assert.include(css, '.MuiExpansionPanel-root.Mui-disabled {');\n      // No style rule applies to the shared class name alone.\n      assert.notMatch(css, /^\\s*\\.(Mui-)?[a-z]+ \\{/im);\n    });"
}
~~~

**Result 44**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 45. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "import Checkbox from '../Checkbox';\n",
 "new": "import { SheetsRegistry } from 'jss';\nimport { StylesProvider, createGenerateClassName } from '@material-ui/styles';\nimport Checkbox from '../Checkbox';\n"
}
~~~

**Result 45**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 46. bash

~~~
{
 "command": "cd /testbed && (NODE_ENV=test npx mocha --exit 'packages/material-ui/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' 'packages/material-ui-lab/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' 2>&1 | grep -v \"^\\s*at \" | tail -60); npx eslint $(git diff --name-only | grep '\\.js$'); git status --short; git diff -- . ':!package.json' ':!yarn.lock' ':!*.test.js' --stat",
 "timeout_s": 900
}
~~~

#### 47. bash

~~~
cd /testbed && grep -rnE "\bnest\b *[=(:]" docs/src/pages/premium-themes/tweeper/theme | head -5; grep -rnE "(MuiListItem|MuiExpansionPanel|MuiFormLabel|MuiFormHelperText|MuiInput[a-zA-Z]*): \{" -A25 docs/src/pages/premium-themes docs/src/modules --include=*.js | grep -E "(focusVisible|expanded|error|required|disabled|focused|selected|checked): "; grep -n "Styles\|disabled\|focusVisible" pages/api/list-item.md pages/api/expansion-panel.md | head; grep -n "Global\|class name" docs/src/pages/guides/migration-v3/migration-v3.md | head
~~~

**Result 46**

~~~
exit code 0, 115.2s

  1214) <ToggleButtonGroup />
       exclusive
         should render a selected ToggleButton if value is selected:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  1215) <ToggleButtonGroup />
       exclusive
         should not render a selected ToggleButton when its value is not selected:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  1216) <ToggleButtonGroup />
       non exclusive
         should render a selected ToggleButton if value is selected:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  1217) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be null when current value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1218) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be a single value when value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1219) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be a single value when a new value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1220) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an empty array when current value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1221) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array with a single value when value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1222) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array with a single value when a secondary value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1223) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array of all selected values when a second value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.



 M docs/src/pages/css-in-js/advanced/GlobalClassName.js
 M docs/src/pages/css-in-js/advanced/advanced.md
 M docs/src/pages/customization/overrides/overrides.md
 M docs/src/pages/demos/text-fields/CustomizedInputs.js
 M docs/src/pages/demos/text-fields/CustomizedInputs.tsx
 M docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js
 M package.json
 M packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js
 M packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.test.js
 M packages/material-ui/src/ExpansionPanel/ExpansionPanel.js
 M packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js
 M packages/material-ui/src/FormControlLabel/FormControlLabel.test.js
 M packages/material-ui/src/ListItem/ListItem.js
 M packages/material-ui/src/ListItem/ListItem.test.js
 M packages/material-ui/src/styles/createMuiTheme.js
 M packages/material-ui/src/styles/createMuiTheme.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/docs/src/pages/css-in-js/advanced/GlobalClassName.js b/docs/src/pages/css-in-js/advanced/GlobalClassName.js
index 20f8c323b..4fdd1899e 100644
--- a/docs/src/pages/css-in-js/advanced/GlobalClassName.js
+++ b/docs/src/pages/css-in-js/advanced/GlobalClassName.js
@@ -3,7 +3,7 @@ import styled from 'styled-components';
 import { TextField, NoSsr } from '@material-ui/core';

 const StyledTextField = styled(TextField)`
-  label.focused {
+  label.Mui-focused {
     color: green;
   }
   .MuiOutlinedInput-root {
@@ -13,7 +13,7 @@ const StyledTextField = styled(TextField)`
     &:hover fieldset {
       border-color: yellow;
     }
-    &.focused fieldset {
+    &.Mui-focused fieldset {
       border-color: green;
     }
   }
diff --git a/docs/src/pages/css-in-js/advanced/advanced.md b/docs/src/pages/css-in-js/advanced/advanced.md
index 2ead455f7..3b4879053 100644
--- a/docs/src/pages/css-in-js/advanced/advanced.md
+++ b/docs/src/pages/css-in-js/advanced/advanced.md
@@ -484,7 +484,7 @@ generates the following class names you that can override:
 .MuiButton-root { /* … */ }
 .MuiButton-label { /* … */ }
 .MuiButton-outlined { /* … */ }
-.MuiButton-outlined.disabled { /* … */ }
+.MuiButton-outlined.Mui-disabled { /* … */ }
 .MuiButton-outlinedPrimary: { /* … */ }
 .MuiButton-outlinedPrimary:hover { /* … */ }
 ```
@@ -499,7 +499,7 @@ import styled from 'styled-components';
 import { TextField } from '@material-ui/core';

 const StyledTextField = styled(TextField)`
-  label.focused {
+  label.Mui-focused {
     color: green; 💚
   }
   .MuiOutlinedInput-root {
@@ -509,7 +509,7 @@ const StyledTextField = styled(TextField)`
     &:hover fieldset {
       border-color: yellow; 💛
     }
-    &.focused fieldset {
+    &.Mui-focused fieldset {
       border-color: green; 💚
     }
   }
diff --git a/docs/src/pages/customization/overrides/overrides.md b/docs/src/pages/customization/overrides/overrides.md
index 4a39e817f..fad45a79b 100644
--- a/docs/src/pages/customization/overrides/overrides.md
+++ b/docs/src/pages/customization/overrides/overrides.md
@@ -114,13 +114,13 @@ Aside from accessing nested elements, the `classes` property can be used to cust
   color: black;
 }
 /* We increase the specificity */
-.MuiMenuItem.selected {
+.MuiMenuItem.Mui-selected {
   color: blue;
 }
 ```

 ```jsx
-<MenuItem selected classes={{ root: 'MuiMenuItem', selected: 'selected' }}>
+<MenuItem selected classes={{ root: 'MuiMenuItem', selected: 'Mui-selected' }}>
 ```

 #### Why do I need to increase specificity to override one component state?
diff --git a/docs/src/pages/demos/text-fields/CustomizedInputs.js b/docs/src/pages/demos/text-fields/CustomizedInputs.js
index 28ccd2dd0..2ffeb8dc2 100644
--- a/docs/src/pages/demos/text-fields/CustomizedInputs.js
+++ b/docs/src/pages/demos/text-fields/CustomizedInputs.js
@@ -10,7 +10,7 @@ import green from '@material-ui/core/colors/green';

 const CssTextField = withStyles({
   root: {
-    '& label.focused': {
+    '& label.Mui-focused': {
       color: 'green',
     },
     '& .MuiInput-underline:after': {
@@ -23,7 +23,7 @@ const CssTextField = withStyles({
       '&:hover fieldset': {
         borderColor: 'yellow',
       },
-      '&.focused fieldset': {
+      '&.Mui-focused fieldset': {
         borderColor: 'green',
       },
     },
diff --git a/docs/src/pages/demos/text-fields/CustomizedInputs.tsx b/docs/src/pages/demos/text-fields/CustomizedInputs.tsx
index 4599e537c..d91e44759 100644
--- a/docs/src/pages/demos/text-fields/CustomizedInputs.tsx
+++ b/docs/src/pages/demos/text-fields/CustomizedInputs.tsx
@@ -17,7 +17,7 @@ import { OutlinedInputProps } from '@material-ui/core/OutlinedInput';

 const CssTextField = withStyles({
   root: {
-    '& label.focused': {
+    '& label.Mui-focused': {
       color: 'green',
     },
     '& .MuiInput-underline:after': {
@@ -30,7 +30,7 @@ const CssTextField = withStyles({
       '&:hover fieldset': {
         borderColor: 'yellow',
       },
-      '&.focused fieldset': {
+      '&.Mui-focused fieldset': {
         borderColor: 'green',
       },
     },
diff --git a/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js b/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js
index 7a47c5c85..a42df6b45 100644
--- a/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js
+++ b/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js
@@ -40,6 +40,9 @@ export default ({ theme, white, nest, ICON, TEXT }) => ({
   MuiListItem: {
     root: {
       userSelect: 'initial',
+      '&$focusVisible': {
+        backgroundColor: 'rgba(230, 236, 240, 0.7)',
+      },
     },
     gutters: {
       padding: '15px 10px',
@@ -56,9 +59,6 @@ export default ({ theme, white, nest, ICON, TEXT }) => ({
         backgroundColor: '#f5f8fa',
       },
     },
-    focusVisible: {
-      backgroundColor: 'rgba(230, 236, 240, 0.7)',
-    },
   },
   MuiList: {
     root: {
diff --git a/packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js b/packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js
index e48509ebe..5cbdf383b 100644
--- a/packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js
+++ b/packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.js
@@ -9,6 +9,9 @@ import nested from '../ThemeProvider/nested';
  * These classes are used at a specificity of 2.
  * It allows them to override previously definied styles as well as
  * being untouched by simple user overrides.
+ *
+ * The generated class names (e.g. `Mui-disabled`) are shared between all the components.
+ * These style rules have to be empty, use `&$disabled` in another rule to style the state.
  */
 const pseudoClasses = [
   'checked',
@@ -48,7 +51,7 @@ export default function createGenerateClassName(options = {}) {
     if (name && name.indexOf('Mui') === 0 && !styleSheet.options.link && !disableGlobal) {
       // We can use a shorthand class name, we never use the keys to style the components.
       if (pseudoClasses.indexOf(rule.key) !== -1) {
-        return rule.key;
+        return `Mui-${rule.key}`;
       }

       const prefix = `${seedPrefix}${name}-${rule.key}`;
diff --git a/packages/material-ui/src/ExpansionPanel/ExpansionPanel.js b/packages/material-ui/src/ExpansionPanel/ExpansionPanel.js
index 2589ac46a..90feda5b8 100644
--- a/packages/material-ui/src/ExpansionPanel/ExpansionPanel.js
+++ b/packages/material-ui/src/ExpansionPanel/ExpansionPanel.js
@@ -51,6 +51,9 @@ export const styles = theme => {
           display: 'none',
         },
       },
+      '&$disabled': {
+        backgroundColor: theme.palette.action.disabledBackground,
+      },
     },
     /* Styles applied to the root element if `square={false}`. */
     rounded: {
@@ -72,9 +75,7 @@ export const styles = theme => {
     /* Styles applied to the root element if `expanded={true}`. */
     expanded: {},
     /* Styles applied to the root element if `disabled={true}`. */
-    disabled: {
-      backgroundColor: theme.palette.action.disabledBackground,
-    },
+    disabled: {},
   };
 };

diff --git a/packages/material-ui/src/ListItem/ListItem.js b/packages/material-ui/src/ListItem/ListItem.js
index bd056e7e7..3e5f31513 100644
--- a/packages/material-ui/src/ListItem/ListItem.js
+++ b/packages/material-ui/src/ListItem/ListItem.js
@@ -22,18 +22,22 @@ export const styles = theme => ({
     textAlign: 'left',
     paddingTop: 8,
     paddingBottom: 8,
+    '&$focusVisible': {
+      backgroundColor: theme.palette.action.selected,
+    },
     '&$selected, &$selected:hover': {
       backgroundColor: theme.palette.action.selected,
     },
+    '&$disabled': {
+      opacity: 0.5,
+    },
   },
   /* Styles applied to the `container` element if `children` includes `ListItemSecondaryAction`. */
   container: {
     position: 'relative',
   },
   /* Styles applied to the `component`'s `focusVisibleClassName` property if `button={true}`. */
-  focusVisible: {
-    backgroundColor: theme.palette.action.selected,
-  },
+  focusVisible: {},
   /* Styles applied to the `component` element if dense. */
   dense: {
     paddingTop: 4,
@@ -44,9 +48,7 @@ export const styles = theme => ({
     alignItems: 'flex-start',
   },
   /* Styles applied to the inner `component` element if `disabled={true}`. */
-  disabled: {
-    opacity: 0.5,
-  },
+  disabled: {},
   /* Styles applied to the inner `component` element if `divider={true}`. */
   divider: {
     borderBottom: `1px solid ${theme.palette.divider}`,
diff --git a/packages/material-ui/src/styles/createMuiTheme.js b/packages/material-ui/src/styles/createMuiTheme.js
index f0c730ab6..ac93dd759 100644
--- a/packages/material-ui/src/styles/createMuiTheme.js
+++ b/packages/material-ui/src/styles/createMuiTheme.js
@@ -50,7 +50,17 @@ function createMuiTheme(options = {}) {
   };

   if (process.env.NODE_ENV !== 'production') {
-    const statesWarning = ['disabled', 'focused', 'selected', 'checked'];
+    // Keep in sync with the pseudo classes of createGenerateClassName.js.
+    const statesWarning = [
+      'checked',
+      'disabled',
+      'error',
+      'focused',
+      'focusVisible',
+      'required',
+      'expanded',
+      'selected',
+    ];
     const traverse = (node, parentKey, depth = 1) => {
       let key;


~~~

**Result 47**

~~~
exit code 0, 0.7s
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/appBar.js:6:        [nest(LIST_ITEM.root)]: {
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/appBar.js:11:      [nest(TOOLBAR.root)]: {
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/button.js:7:      [nest(ICON.root)]: {
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/button.js:10:      [nest(ICON.left)]: {
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/button.js:13:      [nest(ICON.right)]: {
pages/api/list-item.md:30:| <span class="prop-name">disabled</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the list item will be disabled. |
pages/api/list-item.md:47:| <span class="prop-name">root</span> | Styles applied to the (normally root) `component` element. May be wrapped by a `container`.
pages/api/list-item.md:48:| <span class="prop-name">container</span> | Styles applied to the `container` element if `children` includes `ListItemSecondaryAction`.
pages/api/list-item.md:49:| <span class="prop-name">focusVisible</span> | Styles applied to the `component`'s `focusVisibleClassName` property if `button={true}`.
pages/api/list-item.md:50:| <span class="prop-name">dense</span> | Styles applied to the `component` element if dense.
pages/api/list-item.md:51:| <span class="prop-name">alignItemsFlexStart</span> | Styles applied to the `component` element if `alignItems="flex-start"`.
pages/api/list-item.md:52:| <span class="prop-name">disabled</span> | Styles applied to the inner `component` element if `disabled={true}`.
pages/api/list-item.md:53:| <span class="prop-name">divider</span> | Styles applied to the inner `component` element if `divider={true}`.
pages/api/list-item.md:54:| <span class="prop-name">gutters</span> | Styles applied to the inner `component` element if `disableGutters={false}`.
pages/api/list-item.md:55:| <span class="prop-name">button</span> | Styles applied to the inner `component` element if `button={true}`.
315:  Rename the class names to match the specification wording:

~~~

#### 48. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/material-ui/src/**/*.test.js' 'packages/material-ui/test/**/*.test.js' > /tmp/s/core.txt 2>&1; grep -nE \"passing|failing\" /tmp/s/core.txt; grep -v \"^\\s*at \" /tmp/s/core.txt | grep -A60 failing | head -60\nfor d in material-ui-styles material-ui-lab; do NODE_ENV=test npx mocha --exit \"packages/$d/src/**/*.test.js\" > /tmp/s/$d.txt 2>&1; grep -nE \"passing|failing\" /tmp/s/$d.txt;grep -v \"^\\s*at \" /tmp/s/$d.txt | grep -A30 failing | head -30; done",
 "timeout_s": 900
}
~~~

**Result 48**

~~~
exit code 0, 95.9s
40:  793 passing (43s)
41:  1121 failing
7498:         should allow to control closing by passing onClose props:
  1121 failing

  1) <ButtonBase />
       mounted tab press listener
         "before each" hook for "should detect the keyboard":
     TypeError: performance.mark is not a function

  2) <ButtonBase />
       prop: disabled
         should not receive the focus:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  3) <ButtonBase />
       prop: disabled
         should also apply it when using component:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  4) <ButtonBase />
       prop: disabled
         should reset the focused state:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.

  5) <ButtonBase />
       prop: disabled
         should not apply disabled on a span:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  6) <ButtonBase />
       prop: component
         should allow to use a link component:
     Error: Method “type” is meant to be run on 1 node. 0 found instead.

  7) <ButtonBase />
       handleFocus()
         when disabled should not persist event:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.

  8) <ButtonBase />
       handleFocus()
         onFocusVisibleHandler() should propagate call to onFocusVisible prop:
     TypeError: Cannot read properties of null (reading 'ownerDocument')

  9) <ButtonBase />
       handleFocus()
         should work with a functional component:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.

  10) <ButtonBase />
       handleKeyDown()
         avoids multiple keydown presses
           should work:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.

  11) <ButtonBase />
       handleKeyDown()
         prop: onKeyDown
           should work:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.

  12) <ButtonBase />
7:  82 passing (3s)
7:  83 passing (14s)
8:  1 failing
  1 failing

  1) <SpeedDial />
       dial focus
         first item selection
           considers arrow keys with the same orientation:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js)




~~~

**Assistant**

~~~
The `performance.mark` failure in the environment's fake timers breaks every test that runs after it in the same process, so I'll run each file on its own.
~~~

#### 49. bash

~~~
{
 "command": "cd /testbed && rm -rf /tmp/s/r && mkdir /tmp/s/r && export NODE_ENV=test; find packages/material-ui/src packages/material-ui/test/integration packages/material-ui-lab/src -name '*.test.js' | xargs -P 8 -I{} sh -c 'timeout 120 npx mocha --exit --timeout 15000 {} > /tmp/s/r/$(basename {}).txt 2>&1 || echo FAIL {}'; grep -h passing /tmp/s/r/* | awk '{s+=$1}END{print s}'",
 "timeout_s": 1500
}
~~~

#### 50. bash

~~~
{
 "command": "cd /testbed && npx eslint $(git diff --name-only | grep '\\.js$') && echo lintok; npx prettier --check $(git diff --name-only | grep -E '\\.(js|tsx)$') 2>&1 | tail -5; ls .eslintcache 2>/dev/null; git status --short | grep '??'",
 "timeout_s": 300
}
~~~

**Result 49**

~~~
exit code 0, 673.1s
FAIL packages/material-ui/src/Collapse/Collapse.test.js
FAIL packages/material-ui/src/Popper/Popper.test.js
FAIL packages/material-ui/src/GridListTile/GridListTile.test.js
FAIL packages/material-ui/src/Zoom/Zoom.test.js
FAIL packages/material-ui/src/InputBase/Textarea.test.js
FAIL packages/material-ui/src/Snackbar/Snackbar.test.js
FAIL packages/material-ui/src/Tooltip/Tooltip.test.js
FAIL packages/material-ui/src/Popover/Popover.test.js
FAIL packages/material-ui/src/ButtonBase/ButtonBase.test.js
FAIL packages/material-ui/src/ButtonBase/Ripple.test.js
FAIL packages/material-ui/src/Fade/Fade.test.js
FAIL packages/material-ui/src/Select/SelectInput.test.js
FAIL packages/material-ui/src/Grow/Grow.test.js
FAIL packages/material-ui/src/Tabs/ScrollbarSize.test.js
FAIL packages/material-ui/src/Tabs/Tabs.test.js
FAIL packages/material-ui/src/Slide/Slide.test.js
1819

~~~

**Result 50**

~~~
exit code 0, 9.2s
lintok
Checking formatting...
All matched files use Prettier code style!
?? custom-reporter.js

~~~

#### 51. bash

~~~
{
 "command": "cd /testbed && export NODE_ENV=test; for t in Collapse Popper GridListTile Zoom Textarea Snackbar Tooltip Popover ButtonBase Ripple Fade SelectInput Grow ScrollbarSize Tabs Slide; do echo \"$t: $(grep -hE 'failing' /tmp/s/r/$t.test.js.txt) $(grep -c 'performance.mark is not' /tmp/s/r/$t.test.js.txt)\"; done; grep -A12 failing /tmp/s/r/SelectInput.test.js.txt\nrm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && for p in packages/*/node_modules; do ln -s /testbed/$p /tmp/base/$p; done; cd /tmp/base && for f in Collapse/Collapse Popper/Popper GridListTile/GridListTile Zoom/Zoom InputBase/Textarea Snackbar/Snackbar Tooltip/Tooltip Popover/Popover ButtonBase/ButtonBase ButtonBase/Ripple Fade/Fade Select/SelectInput Grow/Grow Tabs/ScrollbarSize Tabs/Tabs Slide/Slide; do echo \"base $f $(timeout 120 npx mocha --exit --timeout 15000 packages/material-ui/src/$f.test.js 2>&1 | grep failing)\"; done; rm -rf /tmp/base",
 "timeout_s": 1500
}
~~~

**Result 51**

~~~
exit code 124 (went idle without ending and was stopped), 176.0s
Collapse:   12 failing 1
Popper:   2 failing 1
GridListTile:   1 failing 1
Zoom:   3 failing 1
Textarea:   1 failing 1
Snackbar:   11 failing 1
Tooltip:   27 failing 1
Popover:  0
ButtonBase:   18 failing 1
Ripple:   1 failing 1
Fade:   3 failing 1
SelectInput:   11 failing 1
Grow:   7 failing 1
ScrollbarSize:   3 failing 1
Tabs:   12 failing 1
Slide:   11 failing 1
  11 failing

  1) <SelectInput />
       prop: onChange
         "before each" hook for "should call onChange when clicking an item":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:9130:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9388:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:19396:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:20307:7)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:20219:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:20193:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:20062:5)
base Collapse/Collapse   12 failing
base Popper/Popper   1 failing
base GridListTile/GridListTile   1 failing
base Zoom/Zoom   3 failing
base InputBase/Textarea   1 failing
base Snackbar/Snackbar   11 failing
base Tooltip/Tooltip   27 failing
base Popover/Popover
base ButtonBase/ButtonBase   18 failing
base ButtonBase/Ripple   1 failing
base Fade/Fade   3 failing
base Select/SelectInput   11 failing
base Grow/Grow   7 failing
base Tabs/ScrollbarSize   3 failing
base Tabs/Tabs   12 failing
base Slide/Slide   11 failing

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
Two results differ: Popper has 2 failures against 1 on the baseline, and Popover gave no result.
~~~

#### 52. bash

~~~
{
 "command": "cd /testbed && export NODE_ENV=test; grep -v \"^\\s*at \" /tmp/s/r/Popper.test.js.txt | grep -A30 failing; tail -5 /tmp/s/r/Popover.test.js.txt; for i in 1 2; do timeout 100 npx mocha --exit packages/material-ui/src/Popper/Popper.test.js 2>&1 | grep -E \"passing|failing\"; done; timeout 55 npx mocha --exit packages/material-ui/src/Popover/Popover.test.js 2>&1 | grep -v \"^ *at \" | tail -30; grep -n \"Mui-\\|focused\\|disabled\\|\\$\" packages/material-ui/src/Popper/Popper.js | grep -c withStyles; rm -rf /tmp/base; git status --short | grep '??'",
 "timeout_s": 600
}
~~~

**Result 52**

~~~
exit code 0, 36.3s
  2 failing

  1) <Popper />
       prop: popperOptions
         should pass all popperOptions to popperjs:
     Error: done() called multiple times

  2) <Popper />
       prop: transition
         should work:
     TypeError: performance.mark is not a function



Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․!!!!!!․!!!!!  15 passing (695ms)
  2 failing
  15 passing (770ms)
  1 failing

  55) <Popover />
       prop: transitionDuration
         should not apply the auto property if not supported:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  56) <Popover />
       prop: TransitionProp
         chains onEntering with the apparent onEntering prop:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1


  57) <Popover />
       prop: TransitionProp
         does not chain other transition callbacks with the apparent ones:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1




0
?? custom-reporter.js

~~~

#### 53. bash

~~~
{
 "command": "export NODE_ENV=test; cd /testbed; timeout 55 npx mocha --exit packages/material-ui/src/Popover/Popover.test.js 2>&1 | grep -E \"passing|failing$|performance.mark\"; mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && for p in packages/*/node_modules; do ln -s /testbed/$p /tmp/base/$p; done; cd /tmp/base && timeout 55 npx mocha --exit packages/material-ui/src/Popover/Popover.test.js 2>&1 | grep -E \"passing|failing$|performance.mark\"; rm -rf /tmp/base /tmp/s",
 "timeout_s": 300
}
~~~

**Result 53**

~~~
exit code 0, 50.3s
  31 passing (21s)
  57 failing
     TypeError: performance.mark is not a function
  31 passing (21s)
  57 failing
     TypeError: performance.mark is not a function

~~~

**Assistant**

~~~
The disabled switch label no longer picks up the `ListItem` disabled style. All Material-UI components shared one unprefixed `.disabled` class, and `ListItem` put `opacity: 0.5` directly on it, so every disabled component on the page got that style.

**Fix**
- **Class names** (`createGenerateClassName.js`): the shared state classes now carry the prefix, e.g. `Mui-disabled`, `Mui-focused`, `Mui-selected`. This covers all eight states.
- **Leaking styles**: the prefixed class is still shared between components, so no component may style it on its own. I scanned the core and lab stylesheets and found two that did:
  - `ListItem`, for `disabled` and `focusVisible`
  - `ExpansionPanel`, for `disabled`

  These styles now apply only together with the component's own class, e.g. `.MuiListItem-root.Mui-disabled`.
- **Theme warning** (`createMuiTheme.js`): a theme override written directly on a state would cause the same leak. The existing development warning covered four of the states and now covers all eight.
- **Docs**: I updated the demos, the English guides and the Tweeper theme to the new names.

**Breaking change:** anyone who targets the old global names in their own CSS, such as `label.focused`, needs to switch to `label.Mui-focused`. Theme overrides directly on `ListItem`'s `disabled` or `focusVisible`, or on `ExpansionPanel`'s `disabled`, should move to `'&$disabled'` or `'&$focusVisible'` under `root`.

**Tests**
- I added tests for the prefix on each state, the cases that must stay unprefixed, the two components, the theme warning and the issue's scenario. They all pass, and lint is clean.
- In the core package, 16 existing test files fail here, mostly with `performance.mark is not a function`, a problem with this environment. The same files fail with the same counts without my change; Popper occasionally shows one extra failure, which went away on a rerun.
- One lab `SpeedDial` test timed out in the combined run but passed when its file ran alone with a longer timeout.
- I did not run the type checker; the only TypeScript change is two selector strings in a demo.
~~~

Session completed.
