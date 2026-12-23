# mui__material-ui-14882

Local evaluation result: resolved.

Submitted patch SHA-256: `20978cb74705419ddb01fff6012edb0c56eadf016cf1cbe73e471547276d87d6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; F=$(git ls-files | grep -i LinearProgress); echo "$F"; cat packages/material-ui/src/LinearProgress/LinearProgress.js packages/material-ui/src/LinearProgress/LinearProgress.test.js; grep -rnE "scaleX" --include=*.js --include=*.ts --include=*.tsx --include=*.md packages docs/src | grep -v node_modules | grep -v /build/ | head -30
~~~

**Result 1**

~~~
exit code 0, 0.6s
89ebedc24 [SvgIcon] Rename nativeColor -> htmlColor (#14863)
74860bd9b [NoSsr] Add missing defer prop to TypeScript definition (#14869)
bdb4baa66 [styles] Change material-ui/styles folder structure (#14868)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/LinearProgress/LinearProgress.d.ts
packages/material-ui/src/LinearProgress/LinearProgress.js
packages/material-ui/src/LinearProgress/LinearProgress.test.js
packages/material-ui/src/LinearProgress/index.d.ts
packages/material-ui/src/LinearProgress/index.js
test/regressions/tests/LinearProgress/BufferLinearProgress.js
test/regressions/tests/LinearProgress/DeterminateLinearProgress.js
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import warning from 'warning';
import withStyles from '../styles/withStyles';
import { lighten } from '../styles/colorManipulator';

const TRANSITION_DURATION = 4; // seconds

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    position: 'relative',
    overflow: 'hidden',
    height: 4,
  },
  /* Styles applied to the root & bar2 element if `color="primary"`; bar2 if `variant-"buffer"`. */
  colorPrimary: {
    backgroundColor: lighten(theme.palette.primary.light, 0.6),
  },
  // eslint-disable-next-line max-len
  /* Styles applied to the root & bar2 elements if `color="secondary"`; bar2 if `variant="buffer"`. */
  colorSecondary: {
    backgroundColor: lighten(theme.palette.secondary.light, 0.4),
  },
  /* Styles applied to the root element if `variant="determinate"`. */
  determinate: {},
  /* Styles applied to the root element if `variant="indeterminate"`. */
  indeterminate: {},
  /* Styles applied to the root element if `variant="buffer"`. */
  buffer: {
    backgroundColor: 'transparent',
  },
  /* Styles applied to the root element if `variant="query"`. */
  query: {
    transform: 'rotate(180deg)',
  },
  /* Styles applied to the additional bar element if `variant="buffer"`. */
  dashed: {
    position: 'absolute',
    marginTop: 0,
    height: '100%',
    width: '100%',
    animation: 'buffer 3s infinite linear',
    // Backward compatible logic between JSS v9 and v10.
    // To remove with the release of Material-UI v4
    animationName: '$buffer',
  },
  /* Styles applied to the additional bar element if `variant="buffer"` & `color="primary"`. */
  dashedColorPrimary: {
    backgroundImage: `radial-gradient(${lighten(theme.palette.primary.light, 0.6)} 0%, ${lighten(
      theme.palette.primary.light,
      0.6,
    )} 16%, transparent 42%)`,
    backgroundSize: '10px 10px',
    backgroundPosition: '0px -23px',
  },
  /* Styles applied to the additional bar element if `variant="buffer"` & `color="secondary"`. */
  dashedColorSecondary: {
    backgroundImage: `radial-gradient(${lighten(theme.palette.secondary.light, 0.4)} 0%, ${lighten(
      theme.palette.secondary.light,
      0.6,
    )} 16%, transparent 42%)`,
    backgroundSize: '10px 10px',
    backgroundPosition: '0px -23px',
  },
  /* Styles applied to the layered bar1 & bar2 elements. */
  bar: {
    width: '100%',
    position: 'absolute',
    left: 0,
    bottom: 0,
    top: 0,
    transition: 'transform 0.2s linear',
    transformOrigin: 'left',
  },
  /* Styles applied to the bar elements if `color="primary"`; bar2 if `variant` not "buffer". */
  barColorPrimary: {
    backgroundColor: theme.palette.primary.main,
  },
  /* Styles applied to the bar elements if `color="secondary"`; bar2 if `variant` not "buffer". */
  barColorSecondary: {
    backgroundColor: theme.palette.secondary.main,
  },
  /* Styles applied to the bar1 element if `variant="indeterminate or query"`. */
  bar1Indeterminate: {
    width: 'auto',
    animation: 'mui-indeterminate1 2.1s cubic-bezier(0.65, 0.815, 0.735, 0.395) infinite',
    // Backward compatible logic between JSS v9 and v10.
    // To remove with the release of Material-UI v4
    animationName: '$mui-indeterminate1',
  },
  /* Styles applied to the bar1 element if `variant="determinate"`. */
  bar1Determinate: {
    transition: `transform .${TRANSITION_DURATION}s linear`,
  },
  /* Styles applied to the bar1 element if `variant="buffer"`. */
  bar1Buffer: {
    zIndex: 1,
    transition: `transform .${TRANSITION_DURATION}s linear`,
  },
  /* Styles applied to the bar2 element if `variant="indeterminate or query"`. */
  bar2Indeterminate: {
    width: 'auto',
    animation: 'mui-indeterminate2 2.1s cubic-bezier(0.165, 0.84, 0.44, 1) infinite',
    // Backward compatible logic between JSS v9 and v10.
    // To remove with the release of Material-UI v4
    animationName: '$mui-indeterminate2',
    animationDelay: '1.15s',
  },
  /* Styles applied to the bar2 element if `variant="buffer"`. */
  bar2Buffer: {
    transition: `transform .${TRANSITION_DURATION}s linear`,
  },
  // Legends:
  // || represents the viewport
  // -  represents a light background
  // x  represents a dark background
  '@keyframes mui-indeterminate1': {
    //  |-----|---x-||-----||-----|
    '0%': {
      left: '-35%',
      right: '100%',
    },
    //  |-----|-----||-----||xxxx-|
    '60%': {
      left: '100%',
      right: '-90%',
    },
    '100%': {
      left: '100%',
      right: '-90%',
    },
  },
  '@keyframes mui-indeterminate2': {
    //  |xxxxx|xxxxx||-----||-----|
    '0%': {
      left: '-200%',
      right: '100%',
    },
    //  |-----|-----||-----||-x----|
    '60%': {
      left: '107%',
      right: '-8%',
    },
    '100%': {
      left: '107%',
      right: '-8%',
    },
  },
  '@keyframes buffer': {
    '0%': {
      opacity: 1,
      backgroundPosition: '0px -23px',
    },
    '50%': {
      opacity: 0,
      backgroundPosition: '0px -23px',
    },
    '100%': {
      opacity: 1,
      backgroundPosition: '-200px -23px',
    },
  },
});

/**
 * ## ARIA
 *
 * If the progress bar is describing the loading progress of a particular region of a page,
 * you should use `aria-describedby` to point to the progre
...[3674 characters omitted]...
neOf(['determinate', 'indeterminate', 'buffer', 'query']),
};

LinearProgress.defaultProps = {
  color: 'primary',
  variant: 'indeterminate',
};

export default withStyles(styles, { name: 'MuiLinearProgress' })(LinearProgress);
import React from 'react';
import { assert } from 'chai';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { createShallow, getClasses } from '@material-ui/core/test-utils';
import LinearProgress from './LinearProgress';

describe('<LinearProgress />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<LinearProgress />);
  });

  it('should render a div with the root class', () => {
    const wrapper = shallow(<LinearProgress />);
    assert.strictEqual(wrapper.name(), 'div');
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render with the user and root classes', () => {
    const wrapper = shallow(<LinearProgress className="woofLinearProgress" />);
    assert.strictEqual(wrapper.hasClass('woofLinearProgress'), true);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render indeterminate variant by default', () => {
    const wrapper = shallow(<LinearProgress />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.indeterminate), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.bar1Indeterminate), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.bar2Indeterminate), true);
  });

  it('should render for the primary color', () => {
    const wrapper = shallow(<LinearProgress color="primary" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorPrimary), true);
  });

  it('should render for the secondary color', () => {
    const wrapper = shallow(<LinearProgress color="secondary" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorSecondary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorSecondary), true);
  });

  it('should render with determinate classes for the primary color by default', () => {
    const wrapper = shallow(<LinearProgress value={1} variant="determinate" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.determinate), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.bar1Determinate), true);
  });

  it('should render with determinate classes for the primary color', () => {
    const wrapper = shallow(<LinearProgress color="primary" value={1} variant="determinate" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.determinate), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.bar1Determinate), true);
  });

  it('should render with determinate classes for the secondary color', () => {
    const wrapper = shallow(<LinearProgress color="secondary" value={1} variant="determinate" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.determinate), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorSecondary), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.bar1Determinate), true);
  });

  it('should set width of bar1 on determinate variant', () => {
    const wrapper = shallow(<LinearProgress variant="determinate" value={77} />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.determinate), true);
    assert.strictEqual(
      wrapper.childAt(0).props().style.transform,
      'scaleX(0.77)',
      'should have width set',
    );
    assert.strictEqual(wrapper.props()['aria-valuenow'], 77);
  });

  it('should render with buffer classes for the primary color by default', () => {
    const wrapper = shallow(<LinearProgress value={1} valueBuffer={1} variant="buffer" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(
      wrapper.childAt(0).hasClass(classes.dashedColorPrimary),
      true,
      'should have the dashedColorPrimary class',
    );
    assert.strictEqual(
      wrapper.childAt(1).hasClass(classes.barColorPrimary),
      true,
      'should have the barColorPrimary class',
    );
    assert.strictEqual(
      wrapper.childAt(1).hasClass(classes.bar1Buffer),
      true,
      'should have the bar1Buffer class',
    );
    assert.strictEqual(
      wrapper.childAt(2).hasClass(classes.colorPrimary),
      true,
      'should have the colorPrimary class',
    );
    assert.strictEqual(
      wrapper.childAt(2).hasClass(classes.bar2Buffer),
      true,
      'should have the bar2Buffer class',
    );
  });

  it('should render with buffer classes for the primary color', () => {
    const wrapper = shallow(
      <LinearProgress value={1} valueBuffer={1} color="primary" variant="buffer" />,
    );
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.dashedColorPrimary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.bar1Buffer), true);
    assert.strictEqual(wrapper.childAt(2).hasClass(classes.colorPrimary), true);
    assert.strictEqual(wrapper.childAt(2).hasClass(classes.bar2Buffer), true);
  });

  it('should render with buffer classes for the secondary color', () => {
    const wrapper = shallow(
      <LinearProgress value={1} valueBuffer={1} color="secondary" variant="buffer" />,
    );
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.dashedColorSecondary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorSecondary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.bar1Buffer), true);
    assert.strictEqual(wrapper.childAt(2).hasClass(classes.colorSecondary), true);
    assert.strictEqual(wrapper.childAt(2).hasClass(classes.bar2Buffer), true);
  });

  it('should set width of bar1 and bar2 on buffer variant', () => {
    const wrapper = shallow(<LinearProgress variant="buffer" value={77} valueBuffer={85} />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(
      wrapper.childAt(1).props().style.transform,
      'scaleX(0.77)',
      'should have width set',
    );
    assert.strictEqual(
      wrapper.childAt(2).props().style.transform,
      'scaleX(0.85)',
      'should have width set',
    );
  });

  it('should render with query classes', () => {
    const wrapper = shallow(<LinearProgress variant="query" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.query), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.bar1Indeterminate), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.barColorPrimary), true);
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.bar2Indeterminate), true);
  });

  describe('prop: value', () => {
    before(() => {
      consoleErrorMock.spy();
    });

    after(() => {
      consoleErrorMock.reset();
    });

    it('should warn when not used as expected', () => {
      shallow(<LinearProgress variant="determinate" value={undefined} />);
      assert.strictEqual(consoleErrorMock.callCount(), 1);
      assert.match(
        consoleErrorMock.args()[0][0],
        /Warning: Material-UI: you need to provide a value property/,
      );
      shallow(<LinearProgress variant="buffer" value={undefined} />);
      assert.strictEqual(consoleErrorMock.callCount(), 3);
      assert.match(
        consoleErrorMock.args()[1][0],
        /Warning: Material-UI: you need to provide a value property/,
      );
      assert.match(
        consoleErrorMock.args()[2][0],
        /Warning: Material-UI: you need to provide a valueBuffer property/,
      );
    });
  });
});
packages/material-ui-lab/src/Slider/Slider.js:491:              : 'translateY(-50%) scaleX'
packages/material-ui/src/LinearProgress/LinearProgress.js:214:      inlineStyles.bar1.transform = `scaleX(${value / 100})`;
packages/material-ui/src/LinearProgress/LinearProgress.js:225:      inlineStyles.bar2.transform = `scaleX(${(valueBuffer || 0) / 100})`;
packages/material-ui/src/LinearProgress/LinearProgress.test.js:82:      'scaleX(0.77)',
packages/material-ui/src/LinearProgress/LinearProgress.test.js:147:      'scaleX(0.77)',
packages/material-ui/src/LinearProgress/LinearProgress.test.js:152:      'scaleX(0.85)',
packages/material-ui/src/FilledInput/FilledInput.js:49:        transform: 'scaleX(0)',
packages/material-ui/src/FilledInput/FilledInput.js:57:        transform: 'scaleX(1)',
packages/material-ui/src/FilledInput/FilledInput.js:61:        transform: 'scaleX(1)', // error is always underlined in red
packages/material-ui/src/Input/Input.js:38:        transform: 'scaleX(0)',
packages/material-ui/src/Input/Input.js:46:        transform: 'scaleX(1)',
packages/material-ui/src/Input/Input.js:50:        transform: 'scaleX(1)', // error is always underlined in red
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/divider.js:9:        transform: 'scaleX(0.5)',

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- packages/material-ui/src/LinearProgress; cat package.json | grep -n '"test\|"docs:api\|typescript\|"lint\|prettier' ; grep -n "LinearProgress" -r docs/src/pages packages/*/src -l | grep -v node_modules
~~~

**Result 2**

~~~
exit code 0, 0.3s
8a13bc294 [core] forward innerRef for certain components (#14536)
617c09526 [docs] Fix css anchor link (#14554)
8374f4805 [styles] Replace classnames with clsx (#14152)
8404b1c81 Removes dead code forgotten in #13712 (#14298)
26a34ddb9 [core] Remove opinionated will-change usage (#14036)
f4cf96de0 [styles] Add a note about the backward compatibility (#14047)
f946f19a5 [styles] Fix component animations (#14035)
e046d22c2 [LinearProgress] Change height from 5 to 4 pixels (#14009)
24:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
25:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
26:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
36:    "docs:typescript": "cross-env NODE_ENV=development babel docs/src --config-file ./docs/babel.config.ts.js --extensions .tsx --out-dir docs/src",
37:    "docs:typescript:formatted": "node docs/scripts/formattedTSDemos",
40:    "lint": "eslint . --cache --report-unused-disable-directives && echo \"eslint: no lint errors\"",
41:    "lint:ci": "eslint . --report-unused-disable-directives",
42:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
43:    "prettier": "yarn babel-node ./scripts/prettier.js",
44:    "prettier:all": "yarn babel-node ./scripts/prettier.js write",
48:    "test": "yarn lint && yarn typescript && yarn test:coverage",
49:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
50:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
51:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
52:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
53:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
54:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
55:    "test:watch": "yarn test:unit --watch",
56:    "typescript": "lerna run typescript && tslint -p docs/tsconfig.json"
72:    "@babel/preset-typescript": "^7.1.0",
122:    "eslint-config-prettier": "^4.0.0",
162:    "prettier": "^1.8.2",
199:    "typescript": "3.2.2",
docs/src/pages/demos/progress/progress-ja.md
docs/src/pages/demos/progress/CustomizedProgress.js
docs/src/pages/demos/progress/progress-zh.md
docs/src/pages/demos/progress/LinearDeterminate.js
docs/src/pages/demos/progress/LinearIndeterminate.js
docs/src/pages/demos/progress/progress-pt.md
docs/src/pages/demos/progress/progress-es.md
docs/src/pages/demos/progress/LinearBuffer.js
docs/src/pages/demos/progress/LinearQuery.js
docs/src/pages/demos/progress/progress-ru.md
docs/src/pages/demos/progress/progress.md
docs/src/pages/demos/progress/progress-de.md
docs/src/pages/demos/progress/progress-fr.md
packages/material-ui-codemod/src/v1.0.0/import-path.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/expected.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/actual.js
packages/material-ui-codemod/src/v0.15.0/import-path.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/LinearProgress/index.d.ts
packages/material-ui/src/LinearProgress/LinearProgress.js
packages/material-ui/src/LinearProgress/index.js
packages/material-ui/src/LinearProgress/LinearProgress.test.js
packages/material-ui/src/LinearProgress/LinearProgress.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/MobileStepper/MobileStepper.d.ts
packages/material-ui/src/MobileStepper/MobileStepper.js
packages/material-ui/src/MobileStepper/MobileStepper.test.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts

~~~

#### 3. bash

~~~
cd /testbed; sed -n 160,310p packages/material-ui/src/LinearProgress/LinearProgress.js; cat packages/material-ui/src/LinearProgress/LinearProgress.d.ts; git log --oneline -S'scaleX(' -- packages/material-ui/src/LinearProgress src/LinearProgress src/Progress | cat; grep -rn "withTheme: true" packages/*/src | grep -v test; grep -rn "direction === 'rtl'" packages/*/src; grep -n "theme" packages/material-ui/src/Tabs/Tabs.js packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js packages/material-ui/src/LinearProgress/*.d.ts pages/api/linear-progress.md
~~~

**Result 3**

~~~
exit code 0, 0.7s
    '100%': {
      opacity: 1,
      backgroundPosition: '-200px -23px',
    },
  },
});

/**
 * ## ARIA
 *
 * If the progress bar is describing the loading progress of a particular region of a page,
 * you should use `aria-describedby` to point to the progress bar, and set the `aria-busy`
 * attribute to `true` on that region until it has finished loading.
 */
const LinearProgress = React.forwardRef(function LinearProgress(props, ref) {
  const { classes, className: classNameProp, color, value, valueBuffer, variant, ...other } = props;

  const className = clsx(
    classes.root,
    {
      [classes.colorPrimary]: color === 'primary',
      [classes.colorSecondary]: color === 'secondary',
      [classes.determinate]: variant === 'determinate',
      [classes.indeterminate]: variant === 'indeterminate',
      [classes.buffer]: variant === 'buffer',
      [classes.query]: variant === 'query',
    },
    classNameProp,
  );
  const dashedClass = clsx(classes.dashed, {
    [classes.dashedColorPrimary]: color === 'primary',
    [classes.dashedColorSecondary]: color === 'secondary',
  });
  const bar1ClassName = clsx(classes.bar, {
    [classes.barColorPrimary]: color === 'primary',
    [classes.barColorSecondary]: color === 'secondary',
    [classes.bar1Indeterminate]: variant === 'indeterminate' || variant === 'query',
    [classes.bar1Determinate]: variant === 'determinate',
    [classes.bar1Buffer]: variant === 'buffer',
  });
  const bar2ClassName = clsx(classes.bar, {
    [classes.barColorPrimary]: color === 'primary' && variant !== 'buffer',
    [classes.colorPrimary]: color === 'primary' && variant === 'buffer',
    [classes.barColorSecondary]: color === 'secondary' && variant !== 'buffer',
    [classes.colorSecondary]: color === 'secondary' && variant === 'buffer',
    [classes.bar2Indeterminate]: variant === 'indeterminate' || variant === 'query',
    [classes.bar2Buffer]: variant === 'buffer',
  });
  const rootProps = {};
  const inlineStyles = { bar1: {}, bar2: {} };

  if (variant === 'determinate' || variant === 'buffer') {
    if (value !== undefined) {
      rootProps['aria-valuenow'] = Math.round(value);
      inlineStyles.bar1.transform = `scaleX(${value / 100})`;
    } else {
      warning(
        false,
        'Material-UI: you need to provide a value property ' +
          'when using the determinate or buffer variant of LinearProgress .',
      );
    }
  }
  if (variant === 'buffer') {
    if (valueBuffer !== undefined) {
      inlineStyles.bar2.transform = `scaleX(${(valueBuffer || 0) / 100})`;
    } else {
      warning(
        false,
        'Material-UI: you need to provide a valueBuffer property ' +
          'when using the buffer variant of LinearProgress.',
      );
    }
  }

  return (
    <div className={className} role="progressbar" {...rootProps} ref={ref} {...other}>
      {variant === 'buffer' ? <div className={dashedClass} /> : null}
      <div className={bar1ClassName} style={inlineStyles.bar1} />
      {variant === 'determinate' ? null : (
        <div className={bar2ClassName} style={inlineStyles.bar2} />
      )}
    </div>
  );
});

LinearProgress.propTypes = {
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
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['primary', 'secondary']),
  /**
   * The value of the progress indicator for the determinate and buffer variants.
   * Value between 0 and 100.
   */
  value: PropTypes.number,
  /**
   * The value for the buffer variant.
   * Value between 0 and 100.
   */
  valueBuffer: PropTypes.number,
  /**
   * The variant to use.
   * Use indeterminate or query when there is no progress value.
   */
  variant: PropTypes.oneOf(['determinate', 'indeterminate', 'buffer', 'query']),
};

LinearProgress.defaultProps = {
  color: 'primary',
  variant: 'indeterminate',
};

export default withStyles(styles, { name: 'MuiLinearProgress' })(LinearProgress);
import * as React from 'react';
import { StandardProps } from '..';

export interface LinearProgressProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, LinearProgressClassKey> {
  color?: 'primary' | 'secondary';
  value?: number;
  valueBuffer?: number;
  variant?: 'determinate' | 'indeterminate' | 'buffer' | 'query';
}

export type LinearProgressClassKey =
  | 'root'
  | 'colorPrimary'
  | 'colorSecondary'
  | 'determinate'
  | 'indeterminate'
  | 'buffer'
  | 'query'
  | 'dashed'
  | 'dashedColorPrimary'
  | 'dashedColorSecondary'
  | 'bar'
  | 'barColorPrimary'
  | 'barColorSecondary'
  | 'bar1Indeterminate'
  | 'bar2Indeterminate'
  | 'bar1Determinate'
  | 'bar1Buffer'
  | 'bar2Buffer';

declare const LinearProgress: React.ComponentType<LinearProgressProps>;

export default LinearProgress;
f4be18260 [core] Flatten the import path (#11330)
3e4854b39 [core] Move to the packages structure (#11033)
7a82761bf [LinearProgress] Add ARIA role & fix bugs (#10069)
03e70a1bb [LinearProgress] Use transform instead width (#7732)
packages/material-ui-lab/src/Slider/Slider.js:719:export default withStyles(styles, { name: 'MuiSlider', withTheme: true })(withForwardedRef(Slider));
packages/material-ui/src/Collapse/Collapse.js:267:  withTheme: true,
packages/material-ui/src/Menu/Menu.js:230:export default withStyles(styles, { name: 'MuiMenu', withTheme: true })(withForwardedRef(Menu));
packages/material-ui/src/Typography/Typography.js:261:export default withStyles(styles, { name: 'MuiTypography', withTheme: true })(Typography);
packages/material-ui/src/OutlinedInput/NotchedOutline.js:121:export default withStyles(styles, { name: 'MuiPrivateNotchedOutline', withTheme: true })(
packages/material-ui/src/Drawer/Drawer.js:277:export default withStyles(styles, { name: 'MuiDrawer', flip: false, withTheme: true })(
packages/material-ui/src/Tooltip/Tooltip.js:494:export default withStyles(styles, { name: 'MuiTooltip', withTheme: true })(Tooltip);
packages/material-ui/src/ListItemText/ListItemText.js:168:export default withStyles(styles, { name: 'MuiListItemText', withTheme: true })(ListItemText);
packages/material-ui/src/Tabs/Tabs.js:522:export default withStyles(styles, { name: 'MuiTabs', withTheme: true })(withForwardedRef(Tabs));
packages/material-ui-lab/src/Slider/Slider.js:490:              ? `translateX(${theme.direction === 'rtl' ? '' : '-'}50%) scaleY`
packages/material-ui-lab/src/Slider/Slider.js:519:    return this.props.theme.direction === 'rtl';
packages/material-ui-lab/src/Slider/Slider.js:552:      [classes.rtl]: theme.direction === 'rtl',
packages/material-ui-lab/src/Slider/Slider.js:572:    const thumbDirectionInverted = vertical || theme.direction === 'rtl';
packages/material-ui-styles/src/makeStyles/makeStyles.js:72:    flip: typeof stylesOptions.flip === 'boolean' ? stylesOptions.flip : theme.direction === 'rtl',
packages/material-ui/src/Menu/Menu.js:78:      menuList.style[theme.direction === 'rtl' ? 'paddingLeft' : 'paddingRight'] = size;
packages/material-ui/src/Menu/Menu.js:116:        anchorOrigin={theme.direction === 'rtl' ? RTL_ORIGIN : LTR_ORIGIN}
packages/material-ui/src/Menu/Menu.js:117:        transformOrigin={theme.direction === 'rtl' ? RTL_ORIGIN : LTR_ORIGIN}
packages/material-ui/src/OutlinedInput/NotchedOutline.js:8:  const align = theme.direction === 'rtl' ? 'right' : 'left';
packages/material-ui/src/OutlinedInput/NotchedOutline.js:58:  const align = theme.direction === 'rtl' ? 'right' : 'left';
packages/material-ui/src/Drawer/Drawer.js:24:  return props.theme.direction === 'rtl' && isHorizontal(props)
packages/material-ui/src/TablePagination/TablePaginationActions.js:40:          {theme.direction === 'rtl' ? <KeyboardArrowRight /> : <KeyboardArrowLeft />}
packages/material-ui/src/TablePagination/TablePaginationActions.js:48:          {theme.direction === 'rtl' ? <KeyboardArrowLeft /> : <KeyboardArrowRight />}
packages/material-ui/src/Tabs/Tabs.js:135:        direction={theme && theme.direction === 'rtl' ? 'right' : 'left'}
packages/material-ui/src/Tabs/Tabs.js:146:        direction={theme && theme.direction === 'rtl' ? 'left' : 'right'}
packages/material-ui/src/Tabs/Tabs.js:221:    const multiplier = theme.direction === 'rtl' ? -1 : 1;
packages/material-ui/src/Tabs/Tabs.js:224:    const invert = theme.direction === 'rtl' && detectScrollType() === 'reverse' ? -1 : 1;
packages/material-ui/src/Tabs/Tabs.js:261:        theme.direction === 'rtl' ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
packages/material-ui/src/Tabs/Tabs.js:282:        theme.direction === 'rtl'
packages/material-ui/src/Tabs/Tabs.js:18:export const styles = theme => ({
packages/material-ui/src/Tabs/Tabs.js:53:    [theme.breakpoints.down('xs')]: {
packages/material-ui/src/Tabs/Tabs.js:122:      theme,
packages/material-ui/src/Tabs/Tabs.js:135:        direction={theme && theme.direction === 'rtl' ? 'right' : 'left'}
packages/material-ui/src/Tabs/Tabs.js:146:        direction={theme && theme.direction === 'rtl' ? 'left' : 'right'}
packages/material-ui/src/Tabs/Tabs.js:219:    const { theme } = this.props;
packages/material-ui/src/Tabs/Tabs.js:221:    const multiplier = theme.direction === 'rtl' ? -1 : 1;
packages/material-ui/src/Tabs/Tabs.js:224:    const invert = theme.direction === 'rtl' && detectScrollType() === 'reverse' ? -1 : 1;
packages/material-ui/src/Tabs/Tabs.js:229:    const { theme, value } = this.props;
packages/material-ui/src/Tabs/Tabs.js:230:    const { tabsMeta, tabMeta } = this.getTabsMeta(value, theme.direction);
packages/material-ui/src/Tabs/Tabs.js:252:    const { scrollable: deprecatedScrollable, scrollButtons, theme, variant } = this.props;
packages/material-ui/src/Tabs/Tabs.js:257:      const scrollLeft = getNormalizedScrollLeft(this.tabsRef, theme.direction);
packages/material-ui/src/Tabs/Tabs.js:261:        theme.direction === 'rtl' ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
packages/material-ui/src/Tabs/Tabs.js:263:        theme.direction !== 'rtl' ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
packages/material-ui/src/Tabs/Tabs.js:275:    const { theme, value } = props;
packages/material-ui/src/Tabs/Tabs.js:277:    const { tabsMeta, tabMeta } = this.getTabsMeta(value, theme.direction);
packages/material-ui/src/Tabs/Tabs.js:282:        theme.direction === 'rtl'
packages/material-ui/src/Tabs/Tabs.js:321:      theme,
packages/material-ui/src/Tabs/Tabs.js:495:  theme: PropTypes.object.isRequired,
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:109:      transition = this.props.theme.transitions.create(
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:469:  theme: PropTypes.object.isRequired,
pages/api/linear-progress.md:26:| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'primary'&nbsp;&#124;<br>&nbsp;'secondary'<br></span> | <span class="prop-default">'primary'</span> | The color of the component. It supports those theme colors that make sense for this component. |
pages/api/linear-progress.md:64:If using the `overrides` [key of the theme](/customization/themes/#css),

~~~

#### 4. bash

~~~
cd /testbed; grep -rn "rtl" packages/*/src --include=*.test.js | head -20; grep -n "LinearProgress" -B3 -A12 packages/material-ui/src/MobileStepper/MobileStepper.test.js | head -80; cat docs/src/pages/demos/progress/CustomizedProgress.js test/regressions/tests/LinearProgress/*.js; cat pages/api/linear-progress.md; grep -n "transform" node_modules/rtl-css-js/dist/cjs/*.js | head; cat packages/material-ui/src/test-utils/getClasses.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
packages/material-ui/src/Popper/Popper.test.js:37:      document.body.setAttribute('dir', 'rtl');
packages/material-ui/src/Popper/Popper.test.js:80:      it(`should flip ${test.in} when direction=rtl is used`, () => {
packages/material-ui/src/OutlinedInput/NotchedOutline.test.js:48:  it('should set alignment rtl', () => {
packages/material-ui/src/OutlinedInput/NotchedOutline.test.js:58:          direction: 'rtl',
packages/material-ui/src/Drawer/Drawer.test.js:227:        direction: 'rtl',
packages/material-ui/src/Drawer/Drawer.test.js:269:      direction: 'rtl',
5-import KeyboardArrowRight from '../internal/svg-icons/KeyboardArrowRight';
6-import Paper from '../Paper';
7-import Button from '../Button/Button';
8:import LinearProgress from '../LinearProgress';
9-import MobileStepper from './MobileStepper';
10-
11-describe('<MobileStepper />', () => {
12-  let shallow;
13-  let classes;
14-  const defaultProps = {
15-    steps: 2,
16-    nextButton: (
17-      <Button>
18-        Next
19-        <KeyboardArrowRight />
20-      </Button>
--
180-    );
181-  });
182-
183:  it('should render a <LinearProgress /> when supplied with variant progress', () => {
184-    const wrapper = shallow(<MobileStepper variant="progress" {...defaultProps} />);
185:    assert.lengthOf(wrapper.find(LinearProgress), 1);
186-  });
187-
188:  it('should calculate the <LinearProgress /> value correctly', () => {
189-    const props = { backButton: defaultProps.backButton, nextButton: defaultProps.nextButton };
190-    let wrapper = shallow(<MobileStepper variant="progress" steps={3} {...props} />);
191:    let linearProgressProps = wrapper.find(LinearProgress).props();
192-    assert.strictEqual(linearProgressProps.value, 0);
193-
194-    wrapper = shallow(<MobileStepper variant="progress" steps={3} activeStep={1} {...props} />);
195:    linearProgressProps = wrapper.find(LinearProgress).props();
196-    assert.strictEqual(linearProgressProps.value, 50);
197-
198-    wrapper = shallow(<MobileStepper variant="progress" steps={3} activeStep={2} {...props} />);
199:    linearProgressProps = wrapper.find(LinearProgress).props();
200-    assert.strictEqual(linearProgressProps.value, 100);
201-  });
202-});
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import CircularProgress from '@material-ui/core/CircularProgress';
import Paper from '@material-ui/core/Paper';
import LinearProgress from '@material-ui/core/LinearProgress';

const styles = theme => ({
  root: {
    flexGrow: 1,
  },
  progress: {
    margin: theme.spacing(2),
    color: '#00695c',
  },
  linearColorPrimary: {
    backgroundColor: '#b2dfdb',
  },
  linearBarColorPrimary: {
    backgroundColor: '#00695c',
  },
  // Reproduce the Facebook spinners.
  facebook: {
    margin: theme.spacing(2),
    position: 'relative',
  },
  facebook1: {
    color: '#eef3fd',
  },
  facebook2: {
    color: '#6798e5',
    animationDuration: '550ms',
    position: 'absolute',
    left: 0,
  },
});

function CustomizedProgress(props) {
  const { classes } = props;
  return (
    <Paper className={classes.root}>
      <CircularProgress className={classes.progress} size={30} thickness={5} />
      <LinearProgress
        classes={{
          colorPrimary: classes.linearColorPrimary,
          barColorPrimary: classes.linearBarColorPrimary,
        }}
      />
      <div className={classes.facebook}>
        <CircularProgress
          variant="determinate"
          value={100}
          className={classes.facebook1}
          size={24}
          thickness={4}
        />
        <CircularProgress
          variant="indeterminate"
          disableShrink
          className={classes.facebook2}
          size={24}
          thickness={4}
        />
      </div>
    </Paper>
  );
}

CustomizedProgress.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(CustomizedProgress);
import React from 'react';
import LinearProgress from '@material-ui/core/LinearProgress';

export default function DeterminateLinearProgress() {
  return (
    <LinearProgress
      variant="buffer"
      value={60}
      valueBuffer={80}
      style={{
        width: 150,
      }}
    />
  );
}
import React from 'react';
import LinearProgress from '@material-ui/core/LinearProgress';

export default function DeterminateLinearProgress() {
  return (
    <LinearProgress
      variant="determinate"
      value={60}
      style={{
        width: 150,
      }}
    />
  );
}
---
filename: /packages/material-ui/src/LinearProgress/LinearProgress.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# LinearProgress API

<p class="description">The API documentation of the LinearProgress React component. Learn more about the properties and the CSS customization points.</p>

```js
import LinearProgress from '@material-ui/core/LinearProgress';
```

## ARIA

If the progress bar is describing the loading progress of a particular region of a page,
you should use `aria-describedby` to point to the progress bar, and set the `aria-busy`
attribute to `true` on that region until it has finished loading.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |   | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'primary'&nbsp;&#124;<br>&nbsp;'secondary'<br></span> | <span class="prop-default">'primary'</span> | The color of the component. It supports those theme colors that make sense for this component. |
| <span class="prop-name">value</span> | <span class="prop-type">number</span> |   | The value of the progress indicator for the determinate and buffer variants. Value between 0 and 100. |
| <span class="prop-name">valueBuffer</span> | <span class="prop-type">number</span> |   | The value for the buffer variant. Value between 0 and 100. |
| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'determinate'&nbsp;&#124;<br>&nbsp;'indeterminate'&nbsp;&#124;<br>&nbsp;'buffer'&nbsp;&#124;<br>&nbsp;'query'<br></span> | <span class="prop-default">'indeterminate'</span> | The variant to use. Use indeterminate or query when there is no progress value. |

Any other properties supplied will be spread to the root element (native element).

## CSS

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the root element.
| <span class="prop-name">colorPrimary</span> | Styles applied to the root & bar2 element if `color="primary"`; bar2 if `variant-"buffer"`.
| <span class="prop-name">colorSecondary</span> | Styles applied to the root & bar2 elements if `color="secondary"`; bar2 if `variant="buffer"`.
| <span class="prop-name">determinate</span> | Styles applied to the root element if `variant="determinate"`.
| <span class="prop-name">indeterminate</span> | Styles applied to the root element if `variant="indeterminate"`.
| <span class="prop-name">buffer</span> | Styles applied to the root element if `variant="buffer"`.
| <span class="prop-name">query</span> | Styles applied to the root element if `variant="query"`.
| <span class="prop-name">dashed</span> | Styles applied to the additional bar element if `variant="buffer"`.
| <span class="prop-name">dashedColorPrimary</span> | Styles applied to the additional bar element if `variant="buffer"` & `color="primary"`.
| <span class="prop-name">dashedColorSecondary</span> | Styles applied to the additional bar element if `variant="buffer"` & `color="secondary"`.
| <span class="prop-name">bar</span> | Styles applied to the layered bar1 & bar2 elements.
| <span class="prop-name">barColorPrimary</span> | Styles applied to the bar elements if `color="primary"`; bar2 if `variant` not "buffer".
| <span class="prop-name">barColorSecondary</span> | Styles applied to the bar elements if `color="secondary"`; bar2 if `variant` not "buffer".
| <span class="prop-name">bar1Indeterminate</span> | Styles applied to the bar1 element if `variant="indeterminate or query"`.
| <span class="prop-name">bar1Determinate</span> | Styles applied to the bar1 element if `variant="determinate"`.
| <span class="prop-name">bar1Buffer</span> | Styles applied to the bar1 element if `variant="buffer"`.
| <span class="prop-name">bar2Indeterminate</span> | Styles applied to the bar2 element if `variant="indeterminate or query"`.
| <span class="prop-name">bar2Buffer</span> | Styles applied to the bar2 element if `variant="buffer"`.

Have a look at [overriding with classes](/customization/overrides/#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/blob/next/packages/material-ui/src/LinearProgress/LinearProgress.js)
for more detail.

If using the `overrides` [key of the theme](/customization/themes/#css),
you need to use the following style sheet name: `MuiLinearProgress`.

## Demos

- [Progress](/demos/progress/)

node_modules/rtl-css-js/dist/cjs/core.js:290:  transform: function transform(_ref9) {
node_modules/rtl-css-js/dist/cjs/core.js:312:propertyValueConverters.webkitTransform = propertyValueConverters.transform;
node_modules/rtl-css-js/dist/cjs/core.js:313:propertyValueConverters.mozTransform = propertyValueConverters.transform;
node_modules/rtl-css-js/dist/cjs/core.js:314:propertyValueConverters.WebkitTransform = propertyValueConverters.transform;
node_modules/rtl-css-js/dist/cjs/core.js:315:propertyValueConverters.MozTransform = propertyValueConverters.transform;
node_modules/rtl-css-js/dist/cjs/core.js:316:propertyValueConverters.transformOrigin = propertyValueConverters.backgroundPosition;
node_modules/rtl-css-js/dist/cjs/core.js:317:propertyValueConverters.webkitTransformOrigin = propertyValueConverters.transformOrigin;
node_modules/rtl-css-js/dist/cjs/core.js:318:propertyValueConverters.mozTransformOrigin = propertyValueConverters.transformOrigin;
node_modules/rtl-css-js/dist/cjs/core.js:319:propertyValueConverters.WebkitTransformOrigin = propertyValueConverters.transformOrigin;
node_modules/rtl-css-js/dist/cjs/core.js:320:propertyValueConverters.MozTransformOrigin = propertyValueConverters.transformOrigin; // kebab-case versions
// Helper function to extract the classes from a styleSheet.
export default function getClasses(element) {
  return element.type.classes;
}

~~~

**Solver note**

~~~
The component moved from `width` to `transform` on purpose (#7732), so I'm using `translateX` to keep the radius intact, and I'll write the tests first to cover RTL and full bars above 100.


~~~

#### 5. bash

~~~
cd /testbed; git show 03e70a1bb | head -60; sed -n 215,300p packages/material-ui/src/Drawer/Drawer.test.js; cat packages/material-ui-styles/src/withStyles/withStyles.js | sed -n 20,110p; grep -n "theme" packages/material-ui/src/Typography/Typography.js; cat .size-limit.js | head -30; cat packages/material-ui/src/styles/withStyles.js; git log -S'Reproduce the Facebook' --oneline | cat
~~~

**Result 5**

~~~
exit code 0, 3.5s
commit 03e70a1bbf4f80c3e4087fbc1f87d37e02e2dba8
Author: [author removed]
Date:   Fri Aug 11 18:37:04 2017 -0300

    [LinearProgress] Use transform instead width (#7732)

    Use transform:scaleX for better performance on Buffer and Determinate modes

diff --git a/src/Progress/LinearProgress.js b/src/Progress/LinearProgress.js
index eba11be2f..d66167066 100644
--- a/src/Progress/LinearProgress.js
+++ b/src/Progress/LinearProgress.js
@@ -39,11 +39,13 @@ export const styleSheet = createStyleSheet('MuiLinearProgress', theme => ({
     backgroundPosition: '0px -23px',
   },
   bar: {
+    width: '100%',
     position: 'absolute',
     left: 0,
     bottom: 0,
     top: 0,
     transition: 'transform 0.2s linear',
+    transformOrigin: 'left',
   },
   dashed: {
     position: 'absolute',
@@ -53,7 +55,7 @@ export const styleSheet = createStyleSheet('MuiLinearProgress', theme => ({
     animation: 'buffer 3s infinite linear',
   },
   bufferBar2: {
-    transition: `width .${transitionDuration}s linear`,
+    transition: `transform .${transitionDuration}s linear`,
   },
   rootBuffer: {
     backgroundColor: 'transparent',
@@ -71,19 +73,19 @@ export const styleSheet = createStyleSheet('MuiLinearProgress', theme => ({
     animationDelay: '1.15s',
   },
   determinateBar1: {
-    willChange: 'width',
-    transition: `width .${transitionDuration}s linear`,
+    willChange: 'transform',
+    transition: `transform .${transitionDuration}s linear`,
   },
   bufferBar1: {
     zIndex: 1,
-    transition: `width .${transitionDuration}s linear`,
+    transition: `transform .${transitionDuration}s linear`,
   },
   bufferBar2Primary: {
-    transition: `width .${transitionDuration}s linear`,
+    transition: `transform .${transitionDuration}s linear`,
     backgroundColor: theme.palette.primary[100],
   },
   bufferBar2Accent: {
-    transition: `width .${transitionDuration}s linear`,
+    transition: `transform .${transitionDuration}s linear`,
     backgroundColor: theme.palette.accent.A100,
   },
   '@keyframes mui-indeterminate1': {

      wrapper.setProps({ anchor: 'top' });
      assert.strictEqual(wrapper.find('Slide').props().direction, 'down');

      wrapper.setProps({ anchor: 'bottom' });
      assert.strictEqual(wrapper.find('Slide').props().direction, 'up');
    });
  });

  describe('Right To Left', () => {
    it('should switch left and right anchor when theme is right-to-left', () => {
      const theme = createMuiTheme({
        direction: 'rtl',
      });
      const wrapper = mount(
        <Drawer open theme={theme}>
          <div />
        </Drawer>,
      );

      wrapper.setProps({ anchor: 'left' });
      // slide direction for left is right, if left is switched to right, we should get left
      assert.strictEqual(wrapper.find('Slide').props().direction, 'left');

      wrapper.setProps({ anchor: 'right' });
      // slide direction for right is left, if right is switched to left, we should get right
      assert.strictEqual(wrapper.find('Slide').props().direction, 'right');
    });
  });
});

describe('isHorizontal', () => {
  it('should recognize left and right as horizontal swiping directions', () => {
    assert.strictEqual(isHorizontal({ anchor: 'left' }), true);
    assert.strictEqual(isHorizontal({ anchor: 'right' }), true);
    assert.strictEqual(isHorizontal({ anchor: 'top' }), false);
    assert.strictEqual(isHorizontal({ anchor: 'bottom' }), false);
  });
});

describe('getAnchor', () => {
  it('should return the anchor', () => {
    const theme = createMuiTheme({
      direction: 'ltr',
    });

    assert.strictEqual(getAnchor({ anchor: 'left', theme }), 'left');
    assert.strictEqual(getAnchor({ anchor: 'right', theme }), 'right');
    assert.strictEqual(getAnchor({ anchor: 'top', theme }), 'top');
    assert.strictEqual(getAnchor({ anchor: 'bottom', theme }), 'bottom');
  });

  it('should switch left/right if RTL is enabled', () => {
    const theme = createMuiTheme({
      direction: 'rtl',
    });

    assert.strictEqual(getAnchor({ anchor: 'left', theme }), 'right');
    assert.strictEqual(getAnchor({ anchor: 'right', theme }), 'left');
  });
});
      [
        'You are calling withStyles(styles)(Component) with an undefined component.',
        'You may have forgotten to import it.',
      ].join('\n'),
    );
  }

  let classNamePrefix = name;

  if (process.env.NODE_ENV !== 'production' && !name) {
    // Provide a better DX outside production.
    classNamePrefix = getDisplayName(Component);
    warning(
      typeof classNamePrefix === 'string',
      [
        'Material-UI: the component displayName is invalid. It needs to be a string.',
        `Please fix the following component: ${Component}.`,
      ].join('\n'),
    );
  }

  const useStyles = makeStyles(stylesOrCreator, {
    defaultTheme,
    Component,
    name: name || Component.displayName,
    classNamePrefix,
    ...stylesOptions,
  });

  let WithStyles = React.forwardRef(function WithStyles(props, ref) {
    const { classes: classesProp, innerRef, ...other } = props;
    const classes = useStyles(props);

    let theme;
    let more = other;

    if (typeof name === 'string' || withTheme) {
      // name and withTheme are invariant in the outer scope
      // eslint-disable-next-line react-hooks/rules-of-hooks
      theme = useTheme() || defaultTheme;

      if (name) {
        more = getThemeProps({ theme, name, props: other });
      }

      // Provide the theme to the wrapped component.
      // So we don't have to use the `withTheme()` Higher-order Component.
      if (withTheme && !more.theme) {
        more.theme = theme;
      }
    }

    return <Component ref={innerRef || ref} classes={classes} {...more} />;
  });

  if (process.env.NODE_ENV === 'test' && !ponyfillGlobal.disableShallowSupport) {
    // Generate a fake classes object.
    const stylesCreator = getStylesCreator(stylesOrCreator);
    const styles = stylesCreator.create(defaultTheme, name);
    const classes = Object.keys(styles).reduce((acc, key) => {
      acc[key] = `${name}-${key}`;
      return acc;
    }, {});

    // eslint-disable-next-line react/no-multi-comp
    class WithStylesTest extends React.Component {
      render() {
        // eslint-disable-next-line react/prop-types
        const { classes: newClasses, innerRef, ...other } = this.props;
        const more = other;

        if (withTheme && !more.theme) {
          more.theme = defaultTheme;
        }

        return (
          <Component
            ref={innerRef}
            classes={mergeClasses({ baseClasses: classes, newClasses })}
            {...more}
          />
        );
      }
    }
    WithStylesTest.Original = WithStyles;
    WithStyles = WithStylesTest;
    WithStyles.classes = classes;
  }

  WithStyles.propTypes = {
    /**
7:export const styles = theme => ({
13:  body2: theme.typography.body2,
15:  body1: theme.typography.body1,
17:  caption: theme.typography.caption,
19:  button: theme.typography.button,
21:  h1: theme.typography.h1,
23:  h2: theme.typography.h2,
25:  h3: theme.typography.h3,
27:  h4: theme.typography.h4,
29:  h5: theme.typography.h5,
31:  h6: theme.typography.h6,
33:  subtitle1: theme.typography.subtitle1,
35:  subtitle2: theme.typography.subtitle2,
37:  overline: theme.typography.overline,
81:    color: theme.palette.primary.main,
85:    color: theme.palette.secondary.main,
89:    color: theme.palette.text.primary,
93:    color: theme.palette.text.secondary,
97:    color: theme.palette.error.main,
133:    theme,
184:   * The color of the component. It supports those theme colors that make sense for this component.
220:  theme: PropTypes.object.isRequired,
222:   * Applies the theme typography styles.
/usr/bin/cat: .size-limit.js: No such file or directory
import { withStyles as withStylesWithoutDefault } from '@material-ui/styles';
import defaultTheme from './defaultTheme';

function withStyles(stylesOrCreator, options) {
  return withStylesWithoutDefault(stylesOrCreator, {
    defaultTheme,
    ...options,
  });
}

export default withStyles;
6cca823a4 [CircularProgress] Introduce disableShrink property (#13430)

~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "      'scaleX(0.77)',\n      'should have width set',\n    );\n    assert.strictEqual(wrapper.props()['aria-valuenow'], 77);\n  });\n",
 "new": "      'translateX(-23%)',\n      'should have width set',\n    );\n    assert.strictEqual(wrapper.props()['aria-valuenow'], 77);\n  });\n\n  it('should not scale the bars, so that a custom border radius is not distorted', () => {\n    [[0, -100], [5, -95], [50, -50], [100, 0]].forEach(([value, offset]) => {\n      const determinate = shallow(<LinearProgress variant=\"determinate\" value={value} />);\n      assert.deepEqual(determinate.childAt(0).props().style, {\n        transform: `translateX(${offset}%)`,\n      });\n\n      const buffer = shallow(\n        <LinearProgress variant=\"buffer\" value={value} valueBuffer={value} />,\n      );\n      assert.deepEqual(buffer.childAt(1).props().style, { transform: `translateX(${offset}%)` });\n      assert.deepEqual(buffer.childAt(2).props().style, { transform: `translateX(${offset}%)` });\n    });\n  });\n\n  it('should keep the bars full when the value is above 100', () => {\n    const wrapper = shallow(<LinearProgress variant=\"buffer\" value={120} valueBuffer={150} />);\n    assert.strictEqual(wrapper.childAt(1).props().style.transform, 'translateX(0%)');\n    assert.strictEqual(wrapper.childAt(2).props().style.transform, 'translateX(0%)');\n  });\n\n  it('should not set a transform on the indeterminate and query variants', () => {\n    ['indeterminate', 'query'].forEach(variant => {\n      const wrapper = shallow(<LinearProgress variant={variant} value={77} valueBuffer={85} />);\n      assert.deepEqual(wrapper.childAt(0).props().style, {});\n      assert.deepEqual(wrapper.childAt(1).props().style, {});\n    });\n  });\n\n  describe('right to left', () => {\n    const theme = createMuiTheme({ direction: 'rtl', typography: { useNextVariants: true } });\n    let mount;\n\n    before(() => {\n      mount = createMount();\n    });\n\n    after(() => {\n      mount.cleanUp();\n    });\n\n    it('should fill the bars from the right', () => {\n      const wrapper = mount(\n        <MuiThemeProvider theme={theme}>\n          <LinearProgress variant=\"buffer\" value={77} valueBuffer={85} />\n        </MuiThemeProvider>,\n      );\n      const root = wrapper.find('div[role=\"progressbar\"]');\n      assert.strictEqual(root.childAt(1).props().style.transform, 'translateX(23%)');\n      assert.strictEqual(root.childAt(2).props().style.transform, 'translateX(15%)');\n      assert.strictEqual(root.props().theme, undefined);\n    });\n  });\n"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "      'scaleX(0.77)',\n      'should have width set',\n    );\n    assert.strictEqual(\n      wrapper.childAt(2).props().style.transform,\n      'scaleX(0.85)',",
 "new": "      'translateX(-23%)',\n      'should have width set',\n    );\n    assert.strictEqual(\n      wrapper.childAt(2).props().style.transform,\n      'translateX(-15%)',"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "import { createShallow, getClasses } from '@material-ui/core/test-utils';\n",
 "new": "import { createMount, createShallow, getClasses } from '@material-ui/core/test-utils';\nimport { createMuiTheme, MuiThemeProvider } from '@material-ui/core/styles';\n"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
In test mode `withStyles` ignores the provider's theme. The Drawer tests pass `theme` as a prop, so I'll do the same.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "    const theme = createMuiTheme({ direction: 'rtl', typography: { useNextVariants: true } });\n    let mount;\n\n    before(() => {\n      mount = createMount();\n    });\n\n    after(() => {\n      mount.cleanUp();\n    });\n\n    it('should fill the bars from the right', () => {\n      const wrapper = mount(\n        <MuiThemeProvider theme={theme}>\n          <LinearProgress variant=\"buffer\" value={77} valueBuffer={85} />\n        </MuiThemeProvider>,\n      );\n      const root = wrapper.find('div[role=\"progressbar\"]');\n      assert.strictEqual(root.childAt(1).props().style.transform, 'translateX(23%)');\n      assert.strictEqual(root.childAt(2).props().style.transform, 'translateX(15%)');\n      assert.strictEqual(root.props().theme, undefined);\n    });",
 "new": "    it('should fill the bars from the right', () => {\n      const theme = createMuiTheme({ direction: 'rtl' });\n      const wrapper = shallow(\n        <LinearProgress variant=\"buffer\" value={77} valueBuffer={85} theme={theme} />,\n      );\n      assert.strictEqual(wrapper.childAt(1).props().style.transform, 'translateX(23%)');\n      assert.strictEqual(wrapper.childAt(2).props().style.transform, 'translateX(15%)');\n      assert.strictEqual(wrapper.props().theme, undefined);\n    });"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "import { createMount, createShallow, getClasses } from '@material-ui/core/test-utils';\nimport { createMuiTheme, MuiThemeProvider } from '@material-ui/core/styles';",
 "new": "import { createShallow, getClasses } from '@material-ui/core/test-utils';\nimport { createMuiTheme } from '@material-ui/core/styles';"
}
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/LinearProgress/LinearProgress.test.js 2>&1 | tail -90",
 "timeout_s": 200
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
exit code 124 (went idle without ending and was stopped), 70.6s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․!!!․․․․!․!․

  14 passing (118ms)
  5 failing

  1) <LinearProgress />
       should set width of bar1 on determinate variant:

      should have width set
      + expected - actual

      -scaleX(0.77)
      +translateX(-23%)

      at Context.strictEqual (packages/material-ui/src/LinearProgress/LinearProgress.test.js:81:12)
      at processImmediate (node:internal/timers:466:21)

  2) <LinearProgress />
       should not scale the bars, so that a custom border radius is not distorted:

      AssertionError: expected { transform: 'scaleX(0)' } to deeply equal { transform: 'translateX(-100%)' }
      + expected - actual

       {
      -  "transform": "scaleX(0)"
      +  "transform": "translateX(-100%)"
       }

      at deepEqual (packages/material-ui/src/LinearProgress/LinearProgress.test.js:92:14)
      at Array.forEach (<anonymous>)
      at Context.forEach (packages/material-ui/src/LinearProgress/LinearProgress.test.js:90:48)
      at processImmediate (node:internal/timers:466:21)

  3) <LinearProgress />
       should keep the bars full when the value is above 100:

      AssertionError: expected 'scaleX(1.2)' to equal 'translateX(0%)'
      + expected - actual

      -scaleX(1.2)
      +translateX(0%)

      at Context.strictEqual (packages/material-ui/src/LinearProgress/LinearProgress.test.js:106:12)
      at processImmediate (node:internal/timers:466:21)

  4) <LinearProgress />
       should set width of bar1 and bar2 on buffer variant:

      should have width set
      + expected - actual

      -scaleX(0.77)
      +translateX(-23%)

      at Context.strictEqual (packages/material-ui/src/LinearProgress/LinearProgress.test.js:187:12)
      at processImmediate (node:internal/timers:466:21)

  5) <LinearProgress />
       right to left
         should fill the bars from the right:

      AssertionError: expected 'scaleX(0.77)' to equal 'translateX(23%)'
      + expected - actual

      -scaleX(0.77)
      +translateX(23%)

      at Context.strictEqual (packages/material-ui/src/LinearProgress/LinearProgress.test.js:124:14)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
They fail for the reason in the issue. Now the fix.
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "/**\n * ## ARIA",
 "new": "// Move the full width bar instead of scaling it, scaling distorts its border radius.\n// The part of the bar outside of the root element is hidden.\nfunction getBarTransform(value, theme) {\n  const offset = Math.min(value - 100, 0);\n  return `translateX(${theme.direction === 'rtl' ? -offset : offset}%)`;\n}\n\n/**\n * ## ARIA"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "  const { classes, className: classNameProp, color, value, valueBuffer, variant, ...other } = props;\n",
 "new": "  const {\n    classes,\n    className: classNameProp,\n    color,\n    theme,\n    value,\n    valueBuffer,\n    variant,\n    ...other\n  } = props;\n"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "`scaleX(${value / 100})`;",
 "new": "getBarTransform(value, theme);"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "`scaleX(${(valueBuffer || 0) / 100})`;",
 "new": "getBarTransform(valueBuffer || 0, theme);"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "    transition: 'transform 0.2s linear',\n    transformOrigin: 'left',\n",
 "new": "    transition: 'transform 0.2s linear',\n"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "  color: PropTypes.oneOf(['primary', 'secondary']),\n  /**\n   * The value of",
 "new": "  color: PropTypes.oneOf(['primary', 'secondary']),\n  /**\n   * @ignore\n   */\n  theme: PropTypes.object.isRequired,\n  /**\n   * The value of"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.js",
 "old": "{ name: 'MuiLinearProgress' }",
 "new": "{ name: 'MuiLinearProgress', withTheme: true }"
}
~~~

**Result 18**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.js (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/LinearProgress/LinearProgress.test.js packages/material-ui/src/MobileStepper/MobileStepper.test.js 2>&1 | tail -30\nnpx eslint packages/material-ui/src/LinearProgress; npx prettier --config prettier.config.js -l packages/material-ui/src/LinearProgress/*.js\nmkdir -p /tmp/api; BABEL_ENV=test timeout 150 npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src/LinearProgress /tmp/api 2>&1 | tail -3; diff /tmp/api/linear-progress.md pages/api/linear-progress.md; git status --short",
 "timeout_s": 300
}
~~~

**Result 19**

~~~
exit code 0, 21.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  38 passing (382ms)

packages/material-ui/src/LinearProgress/LinearProgress.test.js
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`
Built markdown docs for LinearProgress
 M package.json
 M packages/material-ui/src/LinearProgress/LinearProgress.js
 M packages/material-ui/src/LinearProgress/LinearProgress.test.js
 M yarn.lock
?? custom-reporter.js

~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js",
 "old": "      const buffer = shallow(\n        <LinearProgress variant=\"buffer\" value={value} valueBuffer={value} />,\n      );",
 "new": "      const buffer = shallow(<LinearProgress variant=\"buffer\" value={value} valueBuffer={value} />);"
}
~~~

**Result 20**

~~~
Edited /testbed/packages/material-ui/src/LinearProgress/LinearProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; npx prettier --config prettier.config.js -l packages/material-ui/src/LinearProgress/*.js; NODE_ENV=test npx mocha --exit packages/material-ui/src/LinearProgress/LinearProgress.test.js 2>&1 | tail -5; grep -n \"theme?\" packages/material-ui/src/{Drawer,Menu,Tabs,Tooltip,Typography,ListItemText,Collapse}/*.d.ts; git diff packages/material-ui/src/LinearProgress/LinearProgress.js",
 "timeout_s": 200
}
~~~

**Result 21**

~~~
exit code 0, 8.8s

  ․․․․․․․․․․․․․․․․․․․

  19 passing (136ms)

packages/material-ui/src/Drawer/Drawer.d.ts:22:  theme?: Theme;
packages/material-ui/src/Collapse/Collapse.d.ts:10:  theme?: Theme;
diff --git a/packages/material-ui/src/LinearProgress/LinearProgress.js b/packages/material-ui/src/LinearProgress/LinearProgress.js
index e29a58959..4b881e5fe 100644
--- a/packages/material-ui/src/LinearProgress/LinearProgress.js
+++ b/packages/material-ui/src/LinearProgress/LinearProgress.js
@@ -72,7 +72,6 @@ export const styles = theme => ({
     bottom: 0,
     top: 0,
     transition: 'transform 0.2s linear',
-    transformOrigin: 'left',
   },
   /* Styles applied to the bar elements if `color="primary"`; bar2 if `variant` not "buffer". */
   barColorPrimary: {
@@ -164,6 +163,13 @@ export const styles = theme => ({
   },
 });

+// Move the full width bar instead of scaling it, scaling distorts its border radius.
+// The part of the bar outside of the root element is hidden.
+function getBarTransform(value, theme) {
+  const offset = Math.min(value - 100, 0);
+  return `translateX(${theme.direction === 'rtl' ? -offset : offset}%)`;
+}
+
 /**
  * ## ARIA
  *
@@ -172,7 +178,16 @@ export const styles = theme => ({
  * attribute to `true` on that region until it has finished loading.
  */
 const LinearProgress = React.forwardRef(function LinearProgress(props, ref) {
-  const { classes, className: classNameProp, color, value, valueBuffer, variant, ...other } = props;
+  const {
+    classes,
+    className: classNameProp,
+    color,
+    theme,
+    value,
+    valueBuffer,
+    variant,
+    ...other
+  } = props;

   const className = clsx(
     classes.root,
@@ -211,7 +226,7 @@ const LinearProgress = React.forwardRef(function LinearProgress(props, ref) {
   if (variant === 'determinate' || variant === 'buffer') {
     if (value !== undefined) {
       rootProps['aria-valuenow'] = Math.round(value);
-      inlineStyles.bar1.transform = `scaleX(${value / 100})`;
+      inlineStyles.bar1.transform = getBarTransform(value, theme);
     } else {
       warning(
         false,
@@ -222,7 +237,7 @@ const LinearProgress = React.forwardRef(function LinearProgress(props, ref) {
   }
   if (variant === 'buffer') {
     if (valueBuffer !== undefined) {
-      inlineStyles.bar2.transform = `scaleX(${(valueBuffer || 0) / 100})`;
+      inlineStyles.bar2.transform = getBarTransform(valueBuffer || 0, theme);
     } else {
       warning(
         false,
@@ -257,6 +272,10 @@ LinearProgress.propTypes = {
    * The color of the component. It supports those theme colors that make sense for this component.
    */
   color: PropTypes.oneOf(['primary', 'secondary']),
+  /**
+   * @ignore
+   */
+  theme: PropTypes.object.isRequired,
   /**
    * The value of the progress indicator for the determinate and buffer variants.
    * Value between 0 and 100.
@@ -279,4 +298,4 @@ LinearProgress.defaultProps = {
   variant: 'indeterminate',
 };

-export default withStyles(styles, { name: 'MuiLinearProgress' })(LinearProgress);
+export default withStyles(styles, { name: 'MuiLinearProgress', withTheme: true })(LinearProgress);

~~~

**Assistant**

~~~
A custom `borderRadius` on `LinearProgress` now keeps its shape at any value, for both the `determinate` and `buffer` variants. The `LinearProgress` tests, ESLint and Prettier pass, as do the `MobileStepper` tests, since that component uses it. I haven't checked it visually in a browser.

**The fix** (`packages/material-ui/src/LinearProgress/LinearProgress.js`): the bars used to be squashed with `scaleX(value / 100)`, which squashed the rounded corners too. They now stay full width and slide with `translateX(value - 100%)`, and the root's `overflow: hidden` cuts off the rest.

**Why not `width`, as the issue suggested:** #7732 moved this component from `width` to `transform` on purpose, for performance. `translateX` keeps that benefit and still fixes the corners.

**To round both ends:** set `borderRadius` on the root as well as on the bar. The left end of the fill is the edge of the root, so rounding only the bar rounds just the leading end.

**What stays the same:**
- **Right-to-left themes:** the bar still fills from the right. The component now reads the theme direction for this, because the old `transformOrigin` no longer applies and I removed it.
- **Values above 100:** these still show a full bar.
- **`indeterminate` and `query`:** these variants are unchanged.
- **Public props, `.d.ts` files and API docs:** none of these needed changes.

**Tests:** two existing tests checked for the exact `scaleX(...)` strings, so I updated them to the new `translateX(...)` values. Unchanged copies of those two will fail. I also added tests for a range of values, values above 100, right-to-left, and the variants that get no transform.
~~~

Session completed.
