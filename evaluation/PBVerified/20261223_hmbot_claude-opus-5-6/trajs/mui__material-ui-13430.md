# mui__material-ui-13430

Local evaluation result: resolved.

Submitted patch SHA-256: `d082c5386429267ba455b44847515aac3e20a843bebcae60b8edcbd6fc27fc5a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rl "CircularProgress" --include=* packages docs pages test 2>/dev/null --exclude-dir=node_modules --exclude-dir=build | head -50; cat packages/material-ui/src/CircularProgress/CircularProgress.js packages/material-ui/src/CircularProgress/CircularProgress.d.ts packages/material-ui/src/CircularProgress/CircularProgress.test.js
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- packages/material-ui/src/CircularProgress packages/material-ui/src/LinearProgress; cat packages/material-ui/src/LinearProgress/LinearProgress.js packages/material-ui/src/LinearProgress/LinearProgress.d.ts; cat pages/api/circular-progress.md; cat docs/src/pages/demos/progress/progress.md; grep -n '"scripts"' -A45 package.json
~~~

**Result 1**

~~~
exit code 0, 2.4s
fa2b154ff [Slider] Fix hover state not being registered (#13437)
e167ea5af [OutlinedInput] Improve customization (#13428)
bebc1aa62 [docs] Update misspelled "Interactive" in Tooltip Demo (#13427)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-codemod/src/v1.0.0/import-path.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/expected.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/actual.js
packages/material-ui-codemod/src/v0.15.0/import-path.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/CircularProgress/index.d.ts
packages/material-ui/src/CircularProgress/CircularProgress.d.ts
packages/material-ui/src/CircularProgress/index.js
packages/material-ui/src/CircularProgress/CircularProgress.test.js
packages/material-ui/src/CircularProgress/CircularProgress.js
packages/material-ui/test/typescript/components.spec.tsx
docs/src/pages/demos/progress/CircularStatic.js
docs/src/pages/demos/progress/CircularIndeterminate.js
docs/src/pages/demos/progress/progress-zh.md
docs/src/pages/demos/progress/CircularIntegration.js
docs/src/pages/demos/progress/DelayingAppearance.js
docs/src/pages/demos/progress/progress.md
docs/src/pages/demos/progress/CircularDeterminate.js
docs/src/pages/guides/migration-v0x/migration-v0x.md
docs/src/pages/guides/migration-v0x/migration-v0x-zh.md
pages/api/circular-progress.md
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';

const SIZE = 44;

function getRelativeValue(value, min, max) {
  const clampedValue = Math.min(Math.max(min, value), max);
  return (clampedValue - min) / (max - min);
}

function easeOut(t) {
  t = getRelativeValue(t, 0, 1);
  // https://gist.github.com/gre/1650294
  t = (t -= 1) * t * t + 1;
  return t;
}

function easeIn(t) {
  return t * t;
}

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    display: 'inline-block',
    lineHeight: 1, // Keep the progress centered
  },
  /* Styles applied to the root element if `variant="static"`. */
  static: {
    transition: theme.transitions.create('transform'),
  },
  /* Styles applied to the root element if `variant="indeterminate"`. */
  indeterminate: {
    animation: 'mui-progress-circular-rotate 1.4s linear infinite',
  },
  /* Styles applied to the root element if `color="primary"`. */
  colorPrimary: {
    color: theme.palette.primary.main,
  },
  /* Styles applied to the root element if `color="secondary"`. */
  colorSecondary: {
    color: theme.palette.secondary.main,
  },
  /* Styles applied to the `svg` element. */
  svg: {},
  /* Styles applied to the `circle` svg path. */
  circle: {
    stroke: 'currentColor',
    // Use butt to follow the specification, by chance, it's already the default CSS value.
    // strokeLinecap: 'butt',
  },
  /* Styles applied to the `circle` svg path if `variant="static"`. */
  circleStatic: {
    transition: theme.transitions.create('stroke-dashoffset'),
  },
  /* Styles applied to the `circle` svg path if `variant="indeterminate"`. */
  circleIndeterminate: {
    animation: 'mui-progress-circular-dash 1.4s ease-in-out infinite',
    // Some default value that looks fine waiting for the animation to kicks in.
    strokeDasharray: '80px, 200px',
    strokeDashoffset: '0px', // Add the unit to fix a Edge 16 and below bug.
  },
  '@keyframes mui-progress-circular-rotate': {
    '100%': {
      transform: 'rotate(360deg)',
    },
  },
  '@keyframes mui-progress-circular-dash': {
    '0%': {
      strokeDasharray: '1px, 200px',
      strokeDashoffset: '0px',
    },
    '50%': {
      strokeDasharray: '100px, 200px',
      strokeDashoffset: '-15px',
    },
    '100%': {
      strokeDasharray: '100px, 200px',
      strokeDashoffset: '-120px',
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
function CircularProgress(props) {
  const { classes, className, color, size, style, thickness, value, variant, ...other } = props;

  const circleStyle = {};
  const rootStyle = {};
  const rootProps = {};

  if (variant === 'determinate' || variant === 'static') {
    const circumference = 2 * Math.PI * ((SIZE - thickness) / 2);
    circleStyle.strokeDasharray = circumference.toFixed(3);
    rootProps['aria-valuenow'] = Math.round(value);

    if (variant === 'static') {
      circleStyle.strokeDashoffset = `${(((100 - value) / 100) * circumference).toFixed(3)}px`;
      rootStyle.transform = 'rotate(-90deg)';
    } else {
      circleStyle.strokeDashoffset = `${(easeIn((100 - value) / 100) * circumference).toFixed(
        3,
      )}px`;
      rootStyle.transform = `rotate(${(easeOut(value / 70) * 270).toFixed(3)}deg)`;
    }
  }

  return (
    <div
      className={classNames(
        classes.root,
        {
          [classes[`color${capitalize(color)}`]]: color !== 'inherit',
          [classes.indeterminate]: variant === 'indeterminate',
          [classes.static]: variant === 'static',
        },
        className,
      )}
      style={{ width: size, height: size, ...rootStyle, ...style }}
      role="progressbar"
      {...rootProps}
      {...other}
    >
      <svg className={classes.svg} viewBox={`${SIZE / 2} ${SIZE / 2} ${SIZE} ${SIZE}`}>
        <circle
          className={classNames(classes.circle, {
            [classes.circleIndeterminate]: variant === 'indeterminate',
            [classes.circleStatic]: variant === 'static',
          })}
          style={circleStyle}
          cx={SIZE}
          cy={SIZE}
          r={(SIZE - thickness) / 2}
          fill="none"
          strokeWidth={thickness}
        />
      </svg>
    </div>
  );
}

CircularProgress.propTypes = {
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['primary', 'secondary', 'inherit']),
  /**
   * The size of the circle.
   */
  size: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
  /**
   * @ignore
   */
  style: PropTypes.object,
  /**
   * The thickness of the circle.
   */
  thickness: PropTypes.number,
  /**
   * The value of the progress indicator for the determinate and static variants.
   * Value between 0 and 100.
   */
  value: PropTypes.number,
  /**
   * The variant to use.
   * Use indeterminate when there is no progress value.
   */
  variant: PropTypes.oneOf(['determinate', 'indeterminate', 'static']),
};

CircularProgress.defaultProps = {
  color: 'primary',
  size: 40,
  thickness: 3.6,
  value: 0,
  variant: 'indeterminate',
};

export default withStyles(styles, { name: 'MuiCircularProgress', flip: false })(CircularProgress);
import * as React from 'react';
import { StandardProps } from '..';

export interface CircularProgressProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, CircularProgressClassKey> {
  color?: 'primary' | 'secondary' | 'inherit';
  size?: number | string;
  thickness?: number;
  value?: number;
  variant?: 'determinate' | 'indeterminate' | 'static';
}

export type CircularProgressClassKey =
  | 'root'
  | 'static'
  | 'indeterminate'
  | 'colorPrimary'
  | 'colorSecondary'
  | 'svg'
  | 'circle'
  | 'circleStatic'
  | 'circleIndeterminate';

declare const CircularProgress: React.ComponentType<CircularProgressProps>;

export default CircularProgress;
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import CircularProgress from './CircularProgress';

describe('<CircularProgress />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<CircularProgress />);
  });

  it('should render a div with the root class', () => {
    const wrapper = shallow(<CircularProgress />);
    assert.strictEqual(wrapper.name(), 'div');
  });

  it('should render with the primary color by default', () => {
    const wrapper = shallow(<CircularProgress />);
    assert.strictEqual(wrapper.hasClass(classes.colorPrimary), true);
  });

  it('should render with the primary color', () => {
    const wrapper = shallow(<CircularProgress color="primary" />);
    assert.strictEqual(wrapper.hasClass(classes.colorPrimary), true);
  });

  it('should render with the secondary color', () => {
    const wrapper = shallow(<CircularProgress color="secondary" />);
    assert.strictEqual(wrapper.hasClass(classes.colorSecondary), true);
  });

  it('should render with the user and root classes', () => {
    const wrapper = shallow(<CircularProgress className="woofCircularProgress" />);
    assert.strictEqual(wrapper.hasClass('woofCircularProgress'), true);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.props().role, 'progressbar');
  });

  it('should contain an SVG with the svg class, and a circle with the circle class', () => {
    const wrapper = shallow(<CircularProgress />);
    const svg = wrapper.childAt(0);
    assert.strictEqual(svg.name(), 'svg');
    assert.strictEqual(wrapper.hasClass(classes.indeterminate), true);
    assert.strictEqual(svg.childAt(0).name(), 'circle', 'should be a circle');
    assert.strictEqual(
      svg.childAt(0).hasClass(classes.circle),
      true,
      'should have the circle class',
    );
  });

  it('should render intermediate variant by default', () => {
    const wrapper = shallow(<CircularProgress />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    const svg = wrapper.childAt(0);
    assert.strictEqual(
      svg.childAt(0).hasClass(classes.circleIndeterminate),
      true,
      'should have the circleIndeterminate class',
    );
  });

  it('should render with a different size', () => {
    const wrapper = shallow(<CircularProgress size={60} />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.props().style.width, 60, 'should have width correctly set');
    assert.strictEqual(wrapper.props().style.height, 60, 'should have width correctly set');
    const svg = wrapper.childAt(0);
    assert.strictEqual(svg.name(), 'svg');
    assert.strictEqual(svg.childAt(0).name(), 'circle');
    assert.strictEqual(svg.childAt(0).props().cx, 44, 'should have cx correctly set');
    assert.strictEqual(svg.childAt(0).props().cy, 44, 'should have cx correctly set');
  });

  describe('prop: variant="static', () => {
    it('should set strokeDasharray of circle', () => {
      const wrapper = shallow(<CircularProgress variant="static" value={70} />);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
      const svg = wrapper.childAt(0);
      const style = svg.childAt(0).props().style;
      assert.strictEqual(style.strokeDasharray, '126.920', 'should have strokeDasharray set');
      assert.strictEqual(style.strokeDashoffset, '38.076px', 'should have strokeDashoffset set');
      assert.strictEqual(wrapper.props()['aria-valuenow'], 70);
    });
  });

  describe('prop: variant="determinate"', () => {
    it('should render with determinate classes', () => {
      const wrapper = shallow(<CircularProgress variant="determinate" />);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
      const svg = wrapper.childAt(0);
      assert.strictEqual(svg.name(), 'svg');
      assert.strictEqual(
        svg.hasClass(classes.svgIndeterminate),
        false,
        'should not have the svgIndeterminate class',
      );
    });

    it('should set strokeDasharray of circle', () => {
      const wrapper = shallow(<CircularProgress variant="determinate" value={70} />);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
      const svg = wrapper.childAt(0);
      const style = svg.childAt(0).props().style;
      assert.strictEqual(style.strokeDasharray, '126.920', 'should have strokeDasharray set');
      assert.strictEqual(style.strokeDashoffset, '11.423px', 'should have strokeDashoffset set');
      assert.strictEqual(wrapper.props()['aria-valuenow'], 70);
    });
  });
});

~~~

**Result 2**

~~~
exit code 0, 0.7s
a4435f818 [core] Better assertion (#13035)
613edd7f9 [CircularProgress] Update missing type definitions (#12835)
57e8a88fa [core] Upgrade to babel@rc.1 (#12581)
ddd5189b3 [docs] "codestyle" comment typo fix (#12511)
4bc3f0e9f [LinearProgress] Fix wrong style rule usage (#12319)
a20780840 [docs] Document the CSS API (#12174)
57644a1b7 [Toolbar] Add dense variant (#12075)
506f87f1d [CircularProgress] End of line shape: use butt (#11888)
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import warning from 'warning';
import withStyles from '../styles/withStyles';
import { lighten } from '../styles/colorManipulator';

const TRANSITION_DURATION = 4; // seconds

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    position: 'relative',
    overflow: 'hidden',
    height: 5,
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
    willChange: 'left, right',
    animation: 'mui-indeterminate1 2.1s cubic-bezier(0.65, 0.815, 0.735, 0.395) infinite',
  },
  /* Styles applied to the bar1 element if `variant="determinate"`. */
  bar1Determinate: {
    willChange: 'transform',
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
    willChange: 'left, right',
    animation: 'mui-indeterminate2 2.1s cubic-bezier(0.165, 0.84, 0.44, 1) infinite',
    animationDelay: '1.15s',
  },
  /* Styles applied to the bar2 element if `variant="determinate"`. */
  bar2Determinate: {},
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
 * you should use `aria-describedby` to point to the progress bar, and set the `aria-busy`
 * attribute to `true` on that region until it has finished loading.
 */
function LinearProgress(props) {
  const { classes, className: classNameProp, color, value, valueBuffer, variant, ...other } = props;

  const className = classNames(
    classes.root,
    {
      [classes.colorPrimary]: color === 'primary',
      [classes.colorSecondary]: color === 'secondary',
      [classes.buffer]: variant === 'buffer',
      [classes.query]: variant === 'query',
    },
    classNameProp,
  );
  const dashedClass = classNames(classes.dashed, {
    [classes.dashedColorPrimary]: color === 'primary',
    [classes.dashedColorSeco
...[5092 characters omitted]...
n class="prop-default">'primary'</span> | The color of the component. It supports those theme colors that make sense for this component. |
| <span class="prop-name">size</span> | <span class="prop-type">union:&nbsp;number&nbsp;&#124;<br>&nbsp;string<br></span> | <span class="prop-default">40</span> | The size of the circle. |
| <span class="prop-name">thickness</span> | <span class="prop-type">number</span> | <span class="prop-default">3.6</span> | The thickness of the circle. |
| <span class="prop-name">value</span> | <span class="prop-type">number</span> | <span class="prop-default">0</span> | The value of the progress indicator for the determinate and static variants. Value between 0 and 100. |
| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'determinate'&nbsp;&#124;<br>&nbsp;'indeterminate'&nbsp;&#124;<br>&nbsp;'static'<br></span> | <span class="prop-default">'indeterminate'</span> | The variant to use. Use indeterminate when there is no progress value. |

Any other properties supplied will be spread to the root element (native element).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the root element.
| <span class="prop-name">static</span> | Styles applied to the root element if `variant="static"`.
| <span class="prop-name">indeterminate</span> | Styles applied to the root element if `variant="indeterminate"`.
| <span class="prop-name">colorPrimary</span> | Styles applied to the root element if `color="primary"`.
| <span class="prop-name">colorSecondary</span> | Styles applied to the root element if `color="secondary"`.
| <span class="prop-name">svg</span> | Styles applied to the `svg` element.
| <span class="prop-name">circle</span> | Styles applied to the `circle` svg path.
| <span class="prop-name">circleStatic</span> | Styles applied to the `circle` svg path if `variant="static"`.
| <span class="prop-name">circleIndeterminate</span> | Styles applied to the `circle` svg path if `variant="indeterminate"`.

Have a look at [overriding with classes](/customization/overrides/#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/CircularProgress/CircularProgress.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes/#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiCircularProgress`.

## Demos

- [Progress](/demos/progress/)

---
title: Circular Progress, Linear Progress React component
components: CircularProgress, LinearProgress
---

# Progress

<p class="description">Progress indicators express an unspecified wait time or display the length of a process.</p>

[Progress indicators](https://material.io/design/components/progress-indicators.html) inform users about the status of ongoing processes, such as loading an app, submitting a form, or saving updates. They communicate an app’s state and indicate available actions, such as whether users can navigate away from the current screen.

**Determinate** indicators display how long an operation will take.

**Indeterminate** indicators visualize an unspecified wait time.

#### Progress as a group

When displaying progress for a sequence of processes, indicate overall progress rather than the progress of each activity.

## Circular

[Circular progress](https://material.io/design/components/progress-indicators.html#circular-progress-indicators) support both determinate and indeterminate processes.

- **Determinate** circular indicators fill the invisible, circular track with color, as the indicator moves from 0 to 360 degrees.
- **Indeterminate** circular indicators grow and shrink in size while moving along the invisible track.

### Circular Indeterminate

{{"demo": "pages/demos/progress/CircularIndeterminate.js"}}

### Interactive Integration

{{"demo": "pages/demos/progress/CircularIntegration.js"}}

### Circular Determinate

{{"demo": "pages/demos/progress/CircularDeterminate.js"}}

### Circular Static

{{"demo": "pages/demos/progress/CircularStatic.js"}}

## Linear

[Linear progress](https://material.io/design/components/progress-indicators.html#linear-progress-indicators) indicators.

### Linear Indeterminate

{{"demo": "pages/demos/progress/LinearIndeterminate.js"}}

### Linear Determinate

{{"demo": "pages/demos/progress/LinearDeterminate.js"}}

### Linear Buffer

{{"demo": "pages/demos/progress/LinearBuffer.js"}}

### Linear Query

{{"demo": "pages/demos/progress/LinearQuery.js"}}

## Non-standard ranges

The progress components accept a value in the range 0 - 100. This simplifies things for screen-reader users, where these are the default min / max values. Sometimes, however, you might be working with a data source where the values fall outside this range. Here's how you can easily transform a value in any range to a scale of 0 - 100:

```jsx
// MIN = Minimum expected value
// MAX = Maximium expected value

// Function to normalise the values (MIN / MAX could be integrated)
const normalise = value => (value - MIN) * 100 / (MAX - MIN);

// Example component that utilizes the `normalise` function at the point of render.
function Progress(props) {
  return (
    <React.Fragment>
      <CircularProgress variant="determinate" value={normalise(props.value)} />
      <LinearProgress variant="determinate" value={normalise(props.value)} />
    </React.Fragment>
  )
}
```

## Delaying appearance

There are [3 important limits](https://www.nngroup.com/articles/response-times-3-important-limits/) to know around response time.
The ripple effect of the `ButtonBase` component ensures that the user feels that the system is reacting instantaneously.
Normally, no special feedback is necessary during delays of more than 0.1 but less than 1.0 second.
After 1.0 second, you can display a loader to keep user's flow of thought uninterrupted.

{{"demo": "pages/demos/progress/DelayingAppearance.js"}}

## Limitations

Under heavy load, you might lose the stroke dash animation or see random CircularProgress ring widths.
You should run processor intensive operations in a web worker or by batch in order not to block the main rendering thread.

![heavy load](/static/images/progress/heavy-load.gif)

See https://github.com/mui-org/material-ui/issues/10327
22:  "scripts": {
23-    "start": "yarn docs:dev",
24-    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
25-    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26-    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27-    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
28-    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
29-    "docs:build": "cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
30-    "docs:start": "next start",
31-    "docs:export": "next export -o docs/export && yarn docs:build-sw && cp -r docs/static/. docs/export",
32-    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
33-    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
34-    "docs:deploy": "git push material-ui-docs master:latest",
35-    "jsonlint": "yarn --silent jsonlint:files | xargs -n1 jsonlint -q -c && echo \"jsonlint: no lint errors\"",
36-    "jsonlint:files": "find . -name \"*.json\" | grep -v -f .eslintignore",
37-    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
38-    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
39-    "prettier": "yarn --silent prettier:files | xargs prettier --write",
40-    "prettier:files": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore",
41-    "prettier:check": "yarn --silent prettier:files | xargs prettier --list-different",
42-    "prettier:ci": "prettier --list-different",
43-    "size": "size-limit",
44-    "size:why": "size-limit --why packages/material-ui/build/index.js",
45-    "size:overhead:why": "size-limit --why ./test/size/overhead.js",
46-    "test": "yarn lint && yarn typescript && yarn test:coverage",
47-    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
48-    "test:watch": "yarn test:unit --watch",
49-    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
50-    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
51-    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
52-    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
53-    "typescript": "tslint -p tsconfig.json \"packages/*/{src,test}/**/*.{ts,tsx}\"",
54-    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN || true"
55-  },
56-  "peerDependencies": {
57-    "react": "*",
58-    "react-dom": "*"
59-  },
60-  "dependencies": {},
61-  "devDependencies": {
62-    "@babel/cli": "7.1.2",
63-    "@babel/core": "7.1.2",
64-    "@babel/node": "7.0.0",
65-    "@babel/plugin-proposal-class-properties": "7.1.0",
66-    "@babel/plugin-proposal-object-rest-spread": "7.0.0",
67-    "@babel/plugin-transform-object-assign": "7.0.0",

~~~

**Solver note**

~~~
The dash-array animation runs on the main thread, while the rotation is a transform that keeps going under load, so I'm adding an opt-in that disables the shrink effect and keeps the rotation. Next I'll check the project's conventions for that prop.


~~~

#### 3. bash

~~~
cd /testbed; grep -rn "chainPropTypes" packages/*/src | head; grep -rnE "^  disable[A-Za-z]+: PropTypes|^  disable[A-Za-z]+\??:" packages/material-ui/src | head -40; cat pages/demos/progress.js docs/src/pages/demos/progress/CircularIndeterminate.js docs/src/pages/demos/progress/DelayingAppearance.js; head -30 pages/api/circular-progress.md; tail -20 docs/src/pages/demos/progress/progress-zh.md; grep -n -A25 "CircularProgress\|Progress" packages/material-ui/test/typescript/components.spec.tsx | head -60; cat .size-limit.js | head -40; grep -rn "rogress" test/regressions/*.js; git log -4 --stat --format='%h %s' -S"disable" -- 'packages/material-ui/src/*/*.d.ts'
~~~

#### 4. bash

~~~
cd /testbed; git show 613edd7f9 --stat | cat; ls packages/material-ui/src/utils; grep -n "disable" -B4 packages/material-ui/src/ListItem/ListItem.js | head -40; ls packages/material-ui docs/src/pages/demos/progress; cat packages/material-ui/package.json | grep -n scripts -A15
~~~

**Result 3**

~~~
exit code 0, 1.2s
packages/material-ui/src/utils/chainPropTypes.test.js:4:import chainPropTypes from './chainPropTypes';
packages/material-ui/src/utils/chainPropTypes.test.js:6:describe('chainPropTypes', () => {
packages/material-ui/src/utils/chainPropTypes.test.js:21:    assert.strictEqual(typeof chainPropTypes, 'function');
packages/material-ui/src/utils/chainPropTypes.test.js:27:        [propName]: chainPropTypes(PropTypes.string, () => null),
packages/material-ui/src/utils/chainPropTypes.test.js:39:        [propName]: chainPropTypes(
packages/material-ui/src/utils/chainPropTypes.js:1:function chainPropTypes(propType1, propType2) {
packages/material-ui/src/utils/chainPropTypes.js:12:export default chainPropTypes;
packages/material-ui/src/Button/Button.js:9:import chainPropTypes from '../utils/chainPropTypes';
packages/material-ui/src/Button/Button.js:353:  variant: chainPropTypes(
packages/material-ui/src/Typography/Typography.js:6:import chainPropTypes from '../utils/chainPropTypes';
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:175:  disabled: PropTypes.bool,
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:200:  disabled: false,
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.d.ts:8:  disabled?: boolean;
packages/material-ui/src/Button/Button.d.ts:8:  disabled?: boolean;
packages/material-ui/src/Button/Button.d.ts:9:  disableFocusRipple?: boolean;
packages/material-ui/src/Button/Button.d.ts:10:  disableRipple?: boolean;
packages/material-ui/src/Button/Button.js:195:  disabled: {},
packages/material-ui/src/Button/Button.js:312:  disabled: PropTypes.bool,
packages/material-ui/src/Button/Button.js:317:  disableFocusRipple: PropTypes.bool,
packages/material-ui/src/Button/Button.js:321:  disableRipple: PropTypes.bool,
packages/material-ui/src/Button/Button.js:377:  disabled: false,
packages/material-ui/src/Button/Button.js:378:  disableFocusRipple: false,
packages/material-ui/src/Step/Step.d.ts:12:  disabled?: boolean;
packages/material-ui/src/Step/Step.js:135:  disabled: PropTypes.bool,
packages/material-ui/src/Step/Step.js:154:  disabled: false,
packages/material-ui/src/Popper/Popper.d.ts:32:  disablePortal?: PortalProps['disablePortal'];
packages/material-ui/src/Popper/Popper.js:219:  disablePortal: PropTypes.bool,
packages/material-ui/src/Popper/Popper.js:272:  disablePortal: false,
packages/material-ui/src/InputBase/InputBase.d.ts:13:  disabled?: boolean;
packages/material-ui/src/InputBase/InputBase.d.ts:14:  disableUnderline?: boolean;
packages/material-ui/src/InputBase/Textarea.d.ts:11:  disabled?: boolean;
packages/material-ui/src/InputBase/InputBase.js:486:  disabled: PropTypes.bool,
packages/material-ui/src/InputBase/Textarea.js:210:  disabled: PropTypes.bool,
packages/material-ui/src/Switch/Switch.js:67:  disabled: {
packages/material-ui/src/Switch/Switch.js:153:  disabled: PropTypes.bool,
packages/material-ui/src/Switch/Switch.js:157:  disableRipple: PropTypes.bool,
packages/material-ui/src/InputLabel/InputLabel.d.ts:6:  disableAnimation?: boolean;
packages/material-ui/src/InputLabel/InputLabel.d.ts:7:  disabled?: boolean;
packages/material-ui/src/InputLabel/InputLabel.js:18:  disabled: {},
packages/material-ui/src/InputLabel/InputLabel.js:156:  disableAnimation: PropTypes.bool,
packages/material-ui/src/InputLabel/InputLabel.js:160:  disabled: PropTypes.bool,
packages/material-ui/src/InputLabel/InputLabel.js:193:  disableAnimation: false,
packages/material-ui/src/Portal/Portal.d.ts:7:  disablePortal?: boolean;
packages/material-ui/src/Portal/Portal.js:91:  disablePortal: PropTypes.bool,
packages/material-ui/src/Portal/Portal.js:99:  disablePortal: false,
packages/material-ui/src/FormControl/FormControl.d.ts:7:  disabled?: boolean;
packages/material-ui/src/FormControl/FormControl.js:176:  disabled: PropTypes.bool,
packages/material-ui/src/FormControl/FormControl.js:201:  disabled: false,
packages/material-ui/src/Radio/Radio.js:18:  disabled: {},
packages/material-ui/src/Radio/Radio.js:78:  disabled: PropTypes.bool,
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';

const req = require.context('markdown', true, /.md$/);

function Page(props) {
  return (
    <MarkdownDocs
      markdown={req(`./progress${props.lang}.md`)}
      demos={{
        'pages/demos/progress/CircularIndeterminate.js': {
          js: require('docs/src/pages/demos/progress/CircularIndeterminate').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/CircularIndeterminate'), 'utf8')
`,
        },
        'pages/demos/progress/CircularIntegration.js': {
          js: require('docs/src/pages/demos/progress/CircularIntegration').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/CircularIntegration'), 'utf8')
`,
        },
        'pages/demos/progress/CircularDeterminate.js': {
          js: require('docs/src/pages/demos/progress/CircularDeterminate').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/CircularDeterminate'), 'utf8')
`,
        },
        'pages/demos/progress/CircularStatic.js': {
          js: require('docs/src/pages/demos/progress/CircularStatic').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/CircularStatic'), 'utf8')
`,
        },
        'pages/demos/progress/LinearIndeterminate.js': {
          js: require('docs/src/pages/demos/progress/LinearIndeterminate').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/LinearIndeterminate'), 'utf8')
`,
        },
        'pages/demos/progress/LinearDeterminate.js': {
          js: require('docs/src/pages/demos/progress/L
...[71 characters omitted]...
uire('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/LinearDeterminate'), 'utf8')
`,
        },
        'pages/demos/progress/LinearBuffer.js': {
          js: require('docs/src/pages/demos/progress/LinearBuffer').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/LinearBuffer'), 'utf8')
`,
        },
        'pages/demos/progress/LinearQuery.js': {
          js: require('docs/src/pages/demos/progress/LinearQuery').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/LinearQuery'), 'utf8')
`,
        },
        'pages/demos/progress/DelayingAppearance.js': {
          js: require('docs/src/pages/demos/progress/DelayingAppearance').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/progress/DelayingAppearance'), 'utf8')
`,
        },
      }}
    />
  );
}

export default withRoot(Page);
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import CircularProgress from '@material-ui/core/CircularProgress';
import purple from '@material-ui/core/colors/purple';

const styles = theme => ({
  progress: {
    margin: theme.spacing.unit * 2,
  },
});

function CircularIndeterminate(props) {
  const { classes } = props;
  return (
    <div>
      <CircularProgress className={classes.progress} />
      <CircularProgress className={classes.progress} size={50} />
      <CircularProgress className={classes.progress} color="secondary" />
      <CircularProgress className={classes.progress} style={{ color: purple[500] }} thickness={7} />
    </div>
  );
}

CircularIndeterminate.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(CircularIndeterminate);
import React from 'react';
import PropTypes from 'prop-types';
import Fade from '@material-ui/core/Fade';
import Button from '@material-ui/core/Button';
import { withStyles } from '@material-ui/core/styles';
import CircularProgress from '@material-ui/core/CircularProgress';
import Typography from '@material-ui/core/Typography';

const styles = theme => ({
  root: {
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
  },
  button: {
    margin: theme.spacing.unit * 2,
  },
  placeholder: {
    height: 40,
  },
});

class DelayingAppearance extends React.Component {
  state = {
    loading: false,
    query: 'idle',
  };

  componentWillUnmount() {
    clearTimeout(this.timer);
  }

  handleClickLoading = () => {
    this.setState(state => ({
      loading: !state.loading,
    }));
  };

  handleClickQuery = () => {
    clearTimeout(this.timer);

    if (this.state.query !== 'idle') {
      this.setState({
        query: 'idle',
      });
      return;
    }

    this.setState({
      query: 'progress',
    });
    this.timer = setTimeout(() => {
      this.setState({
        query: 'success',
      });
    }, 2e3);
  };

  render() {
    const { classes } = this.props;
    const { loading, query } = this.state;

    return (
      <div className={classes.root}>
        <div className={classes.placeholder}>
          <Fade
            in={loading}
            style={{
              transitionDelay: loading ? '800ms' : '0ms',
            }}
            unmountOnExit
          >
            <CircularProgress />
          </Fade>
        </div>
        <Button onClick={this.handleClickLoading} className={classes.button}>
          {loading ? 'Stop loading' : 'Loading'}
        </Button>
        <div className={classes.placeholder}>
          {query === 'success' ? (
            <Typography>Success!</Typography>
          ) : (
            <Fade
              in={query === 'progress'}
              style={{
                transitionDelay: query === 'progress' ? '800ms' : '0ms',
              }}
              unmountOnExit
            >
              <CircularProgress />
            </Fade>
          )}
        </div>
        <Button onClick={this.handleClickQuery} className={classes.button}>
          {query !== 'idle' ? 'Reset' : 'Simulate a load'}
        </Button>
      </div>
    );
  }
}

DelayingAppearance.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(DelayingAppearance);
---
filename: /packages/material-ui/src/CircularProgress/CircularProgress.js
title: CircularProgress API
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# CircularProgress

<p class="description">The API documentation of the CircularProgress React component. Learn more about the properties and the CSS customization points.</p>

```js
import CircularProgress from '@material-ui/core/CircularProgress';
```

## ARIA

If the progress bar is describing the loading progress of a particular region of a page,
you should use `aria-describedby` to point to the progress bar, and set the `aria-busy`
attribute to `true` on that region until it has finished loading.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'primary'&nbsp;&#124;<br>&nbsp;'secondary'&nbsp;&#124;<br>&nbsp;'inherit'<br></span> | <span class="prop-default">'primary'</span> | The color of the component. It supports those theme colors that make sense for this component. |
| <span class="prop-name">size</span> | <span class="prop-type">union:&nbsp;number&nbsp;&#124;<br>&nbsp;string<br></span> | <span class="prop-default">40</span> | The size of the circle. |
| <span class="prop-name">thickness</span> | <span class="prop-type">number</span> | <span class="prop-default">3.6</span> | The thickness of the circle. |
| <span class="prop-name">value</span> | <span class="prop-type">number</span> | <span class="prop-default">0</span> | The value of the progress indicator for the determinate and static variants. Value between 0 and 100. |
      <CircularProgress variant="determinate" value={normalise(props.value)} />
      <LinearProgress variant="determinate" value={normalise(props.value)} />
    </React.Fragment>
  )
}
```

## 延迟展现

关于响应时间，有 [3个重要限制](https://www.nngroup.com/articles/response-times-3-important-limits/)。 `ButtonBase`组件的波纹效果确保用户感受到系统是实时反馈的。 通常情况下，在多余0.1秒且小于1.0秒期间不需要特殊的反馈。 在1.0秒后，你可以显示一个加载器来保持用户的思考流程不被打断。

{{"demo": "pages/demos/progress/DelayingAppearance.js"}}

## 局限性

在特别慢的加载时，可能丢失stroke dash动画或看到环形进度的半径随机的情况。 为了不阻塞主渲染进程，应该在web worker中或批处理中执行密集操作的处理器。

![慢加载](/static/images/progress/heavy-load.gif)

见 https://github.com/mui-org/material-ui/issues/1032717:  CircularProgress,
18-  ClickAwayListener,
19-  Collapse,
20-  Dialog,
21-  DialogTitle,
22-  DialogContent,
23-  DialogContentText,
24-  Divider,
25-  Drawer,
26-  ExpansionPanel,
27-  ExpansionPanelActions,
28-  ExpansionPanelDetails,
29-  ExpansionPanelSummary,
30-  Fade,
31-  FormControlLabel,
32-  FormGroup,
33-  Grid,
34-  GridList,
35-  GridListTile,
36-  Grow,
37-  IconButton,
38-  Input,
39-  InputAdornment,
40-  InputLabel,
41:  LinearProgress,
42-  List,
43-  ListItem,
44-  ListItemAvatar,
45-  ListItemIcon,
46-  ListItemSecondaryAction,
47-  ListItemText,
48-  Menu,
49-  MenuItem,
50-  MobileStepper,
51-  Paper,
52-  Popover,
53-  Select,
54-  Snackbar,
55-  SnackbarContent,
56-  SwipeableDrawer,
57-  Switch,
58-  Tab,
59-  Table,
60-  TableBody,
61-  TableCell,
62-  TableFooter,
63-  TableHead,
64-  TablePagination,
65-  TableRow,
66-  Tabs,
--
484:    <CircularProgress />
485:    <CircularProgress size={50} />
486:    <CircularProgress color="secondary" />
487:    <CircularProgress color="secondary" size={50} />
488-  </div>
489-);
490-
491:const LinearProgressTest = () => (
492-  <div>
const fs = require('fs');

const buildId = fs.readFileSync('.next/BUILD_ID', 'utf8');

const dirname = '.next/static/chunks';
const [main] = fs.readdirSync(dirname).reduce((result, filename) => {
  if (filename.length === 31) {
    return [...result, { path: `${dirname}/${filename}` }];
  }

  return result;
}, []);

module.exports = [
  {
    name: 'The initial cost paid for using one component',
    webpack: true,
    path: 'packages/material-ui/build/Paper/index.js',
    limit: '17.8 KB',
  },
  {
    name: 'The size of all the material-ui modules.',
    webpack: true,
    path: 'packages/material-ui/build/index.js',
    limit: '93.2 KB',
  },
  {
    name: 'The main docs bundle',
    webpack: false,
    path: main.path,
    limit: '182 KB',
  },
  {
    name: 'The docs home page',
    webpack: false,
    path: `.next/static/${buildId}/pages/index.js`,
    limit: '6 KB',
  },
];
test/regressions/index.js:32:  'docs-demos-progress',
40775ec51 [InputBase] Add 'renderPrefix' and 'onFilled' signatures (#13282)

 packages/material-ui/src/InputBase/InputBase.d.ts | 16 ++++++++++++++--
 1 file changed, 14 insertions(+), 2 deletions(-)
89f6c30fb [StepConnector] Customize connector based on internal states (#13023)

 packages/material-ui/src/StepConnector/StepConnector.d.ts | 6 ++++++
 1 file changed, 6 insertions(+)
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)

 .../material-ui/src/FilledInput/FilledInput.d.ts   | 24 ++++++++
 packages/material-ui/src/Input/Input.d.ts          | 51 +---------------
 packages/material-ui/src/InputBase/InputBase.d.ts  | 68 ++++++++++++++++++++++
 .../src/OutlinedInput/NotchedOutline.d.ts          | 17 ++++++
 .../src/OutlinedInput/OutlinedInput.d.ts           | 27 +++++++++
 5 files changed, 139 insertions(+), 48 deletions(-)
7219ebe9e [ListSubheader] Add a disableGutters property (#12570)

 packages/material-ui/src/ListSubheader/ListSubheader.d.ts | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)

~~~

**Result 4**

~~~
exit code 0, 0.9s
commit 613edd7f93c7652abb4137c7380a4c8af11edd7c
Author: [author removed]
Date:   Mon Sep 10 23:14:36 2018 -0700

    [CircularProgress] Update missing type definitions (#12835)

 packages/material-ui/src/CircularProgress/CircularProgress.d.ts | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)
chainPropTypes.js
chainPropTypes.test.js
exactProp.js
exactProp.test.js
getDisplayName.js
getDisplayName.test.js
helpers.d.ts
helpers.js
helpers.test.js
ownerDocument.js
ownerWindow.d.ts
ownerWindow.js
ponyfillGlobal.js
reactHelpers.d.ts
reactHelpers.js
reactHelpers.test.js
requirePropFactory.d.ts
requirePropFactory.js
requirePropFactory.test.js
unsupportedProp.js
unsupportedProp.test.js
37-  dense: {
38-    paddingTop: 8,
39-    paddingBottom: 8,
40-  },
41:  /* Styles applied to the inner `component` element if `disabled={true}`. */
42:  disabled: {
--
46-  divider: {
47-    borderBottom: `1px solid ${theme.palette.divider}`,
48-    backgroundClip: 'padding-box',
49-  },
50:  /* Styles applied to the inner `component` element if `disableGutters={false}`. */
--
89-      component: componentProp,
90-      ContainerComponent,
91-      ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
92-      dense,
93:      disabled,
94:      disableGutters,
--
108-      classes.root,
109-      classes.default,
110-      {
111-        [classes.dense]: isDense || hasAvatar,
112:        [classes.gutters]: !disableGutters,
113-        [classes.divider]: divider,
114:        [classes.disabled]: disabled,
--
118-      },
119-      classNameProp,
120-    );
121-
122:    const componentProps = { className, disabled, ...other };
--
196-   * If `true`, compact vertical padding designed for keyboard and mouse input will be used.
197-   */
198-  dense: PropTypes.bool,
199-  /**
200:   * If `true`, the list item will be disabled.
201-   */
docs/src/pages/demos/progress:
CircularDeterminate.js
CircularIndeterminate.js
CircularIntegration.js
CircularStatic.js
DelayingAppearance.js
LinearBuffer.js
LinearDeterminate.js
LinearIndeterminate.js
LinearQuery.js
progress-zh.md
progress.md

packages/material-ui:
node_modules
package.json
scripts
src
test
22:  "scripts": {
23-    "prebuild": "rimraf build",
24-    "build:es2015": "cross-env NODE_ENV=production babel --config-file ../../babel.config.js ./src --out-dir ./build --ignore *.test.js",
25-    "build:es2015modules": "cross-env NODE_ENV=production BABEL_ENV=modules babel --config-file ../../babel.config.js ./src/index.js --out-file ./build/index.es.js",
26-    "build:es": "cross-env NODE_ENV=production BABEL_ENV=es babel --config-file ../../babel.config.js ./src --out-dir ./build/es --ignore *.test.js",
27:    "build:umd": "cross-env BABEL_ENV=production-umd rollup -c scripts/rollup.config.js",
28:    "build:copy-files": "babel-node --config-file ../../babel.config.js ./scripts/copy-files.js",
29-    "build": "yarn build:es2015 && yarn build:es2015modules && yarn build:es && yarn build:umd && yarn build:copy-files",
30-    "release": "yarn build && npm publish build"
31-  },
32-  "peerDependencies": {
33-    "react": "^16.3.0",
34-    "react-dom": "^16.3.0"
35-  },
36-  "dependencies": {
37-    "@babel/runtime": "7.1.2",
38-    "@types/jss": "^9.5.6",
39-    "@types/react-transition-group": "^2.0.8",
40-    "brcast": "^3.0.1",
41-    "classnames": "^2.2.5",
42-    "csstype": "^2.5.2",
43-    "debounce": "^1.1.0",

~~~

**Assistant**

~~~
The convention is a `disableX` boolean defaulting to `false`, plus a class key and matching `.d.ts`. I'm writing the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.test.js",
 "old": "      assert.strictEqual(style.strokeDashoffset, '11.423px', 'should have strokeDashoffset set');\n      assert.strictEqual(wrapper.props()['aria-valuenow'], 70);\n    });\n  });\n",
 "new": "      assert.strictEqual(style.strokeDashoffset, '11.423px', 'should have strokeDashoffset set');\n      assert.strictEqual(wrapper.props()['aria-valuenow'], 70);\n    });\n  });\n\n  describe('prop: disableShrink', () => {\n    const getCircle = wrapper => wrapper.childAt(0).childAt(0);\n\n    it('should have a circleDisableShrink class that stops the animation', () => {\n      assert.strictEqual(typeof classes.circleDisableShrink, 'string');\n      const rules = styles(createMuiTheme({ typography: { useNextVariants: true } }));\n      assert.strictEqual(rules.circleDisableShrink.animation, 'none');\n      // Same specificity, the last rule wins.\n      const names = Object.keys(rules);\n      assert.isAbove(names.indexOf('circleDisableShrink'), names.indexOf('circleIndeterminate'));\n    });\n\n    it('should default to false', () => {\n      const circle = getCircle(shallow(<CircularProgress />));\n      assert.strictEqual(circle.name(), 'circle');\n      assert.strictEqual(circle.hasClass(classes.circleIndeterminate), true);\n      assert.strictEqual(circle.hasClass(classes.circleDisableShrink), false);\n    });\n\n    it('should not add the class when set to false', () => {\n      const circle = getCircle(shallow(<CircularProgress disableShrink={false} />));\n      assert.strictEqual(circle.hasClass(classes.circleDisableShrink), false);\n    });\n\n    it('should add the class and keep the rotation when set to true', () => {\n      const wrapper = shallow(<CircularProgress variant=\"indeterminate\" disableShrink />);\n      assert.strictEqual(wrapper.hasClass(classes.indeterminate), true);\n      assert.strictEqual(wrapper.props().disableShrink, undefined, 'should not reach the DOM');\n      const circle = getCircle(wrapper);\n      assert.strictEqual(circle.hasClass(classes.circleIndeterminate), true);\n      assert.strictEqual(circle.hasClass(classes.circleDisableShrink), true);\n    });\n\n    ['determinate', 'static'].forEach(variant => {\n      it(`should not change the progress of the ${variant} variant`, () => {\n        const expected = shallow(<CircularProgress variant={variant} value={70} />);\n        const actual = shallow(<CircularProgress variant={variant} value={70} disableShrink />);\n        assert.deepEqual(actual.props().style, expected.props().style);\n        assert.deepEqual(getCircle(actual).props().style, getCircle(expected).props().style);\n      });\n    });\n  });\n"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.test.js",
 "old": "import CircularProgress from './CircularProgress';",
 "new": "import createMuiTheme from '../styles/createMuiTheme';\nimport CircularProgress, { styles } from './CircularProgress';"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/test/typescript/components.spec.tsx",
 "old": "    <CircularProgress color=\"secondary\" size={50} />\n",
 "new": "    <CircularProgress color=\"secondary\" size={50} />\n    <CircularProgress disableShrink classes={{ circleDisableShrink: 'foo' }} />\n"
}
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/CircularProgress/CircularProgress.test.js 2>&1 | tail -60",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 0, 17.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․!․․!․․

  15 passing (575ms)
  2 failing

  1) <CircularProgress />
       prop: disableShrink
         should have a circleDisableShrink class that stops the animation:

      AssertionError: expected 'undefined' to equal 'string'
      + expected - actual

      -undefined
      +string

      at Context.strictEqual (packages/material-ui/src/CircularProgress/CircularProgress.test.js:119:14)
      at processImmediate (node:internal/timers:466:21)

  2) <CircularProgress />
       prop: disableShrink
         should add the class and keep the rotation when set to true:
     AssertionError: should not reach the DOM: expected true to equal undefined
      at Context.strictEqual (packages/material-ui/src/CircularProgress/CircularProgress.test.js:142:14)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Both failures come from the missing prop. Now the source, types and docs.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.js",
 "old": "    strokeDashoffset: '0px', // Add the unit to fix a Edge 16 and below bug.\n  },\n",
 "new": "    strokeDashoffset: '0px', // Add the unit to fix a Edge 16 and below bug.\n  },\n  /* Styles applied to the `circle` svg path if `disableShrink={true}`. */\n  circleDisableShrink: {\n    animation: 'none',\n  },\n"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.js",
 "old": "  const { classes, className, color, size, style, thickness, value, variant, ...other } = props;\n",
 "new": "  const {\n    classes,\n    className,\n    color,\n    disableShrink,\n    size,\n    style,\n    thickness,\n    value,\n    variant,\n    ...other\n  } = props;\n"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.js",
 "old": "            [classes.circleStatic]: variant === 'static',\n",
 "new": "            [classes.circleStatic]: variant === 'static',\n            [classes.circleDisableShrink]: disableShrink,\n"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.js",
 "old": "  color: PropTypes.oneOf(['primary', 'secondary', 'inherit']),\n",
 "new": "  color: PropTypes.oneOf(['primary', 'secondary', 'inherit']),\n  /**\n   * If `true`, the shrink animation is disabled.\n   * This only has an effect if the variant is `indeterminate`.\n   */\n  disableShrink: PropTypes.bool,\n"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.js",
 "old": "  color: 'primary',\n  size: 40,",
 "new": "  color: 'primary',\n  disableShrink: false,\n  size: 40,"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.d.ts",
 "old": "  size?: number | string;",
 "new": "  disableShrink?: boolean;\n  size?: number | string;"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.d.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CircularProgress/CircularProgress.d.ts",
 "old": "  | 'circleIndeterminate';",
 "new": "  | 'circleIndeterminate'\n  | 'circleDisableShrink';"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui/src/CircularProgress/CircularProgress.d.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/pages/api/circular-progress.md",
 "old": "| <span class=\"prop-name\">size</span> |",
 "new": "| <span class=\"prop-name\">disableShrink</span> | <span class=\"prop-type\">bool</span> | <span class=\"prop-default\">false</span> | If `true`, the shrink animation is disabled. This only has an effect if the variant is `indeterminate`. |\n| <span class=\"prop-name\">size</span> |"
}
~~~

**Result 16**

~~~
Edited /testbed/pages/api/circular-progress.md (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/pages/api/circular-progress.md",
 "old": "| <span class=\"prop-name\">circleIndeterminate</span> | Styles applied to the `circle` svg path if `variant=\"indeterminate\"`.\n",
 "new": "| <span class=\"prop-name\">circleIndeterminate</span> | Styles applied to the `circle` svg path if `variant=\"indeterminate\"`.\n| <span class=\"prop-name\">circleDisableShrink</span> | Styles applied to the `circle` svg path if `disableShrink={true}`.\n"
}
~~~

**Result 17**

~~~
Edited /testbed/pages/api/circular-progress.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/docs/src/pages/demos/progress/progress.md",
 "old": "in order not to block the main rendering thread.\n\n![heavy load](/static/images/progress/heavy-load.gif)\n",
 "new": "in order not to block the main rendering thread.\n\n![heavy load](/static/images/progress/heavy-load.gif)\n\nWhen it's not possible, you can leverage the `disableShrink` property to mitigate the issue.\nThe length of the line stays constant, only the rotation is animated:\n\n```jsx\n<CircularProgress disableShrink />\n```\n"
}
~~~

**Result 18**

~~~
Edited /testbed/docs/src/pages/demos/progress/progress.md (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/CircularProgress/CircularProgress.test.js 2>&1 | tail -30\nF=\"packages/material-ui/src/CircularProgress/*\"; npx eslint packages/material-ui/src/CircularProgress; npx prettier --list-different $F packages/material-ui/test/typescript/components.spec.tsx\nls packages/material-ui/tsconfig.json tsconfig.json; npx tsc --noEmit -p tsconfig.json 2>&1 | tail -15\nmkdir -p /tmp/api && BABEL_ENV=docs-development npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src /tmp/api 2>&1 | tail -3; diff /tmp/api/circular-progress.md pages/api/circular-progress.md && echo same; git status --short",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 60.1s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․

  17 passing (315ms)

/usr/bin/ls: cannot access 'packages/material-ui/tsconfig.json': No such file or directory
tsconfig.json
node_modules/@types/sinon/index.d.ts(1533,87): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1533,88): error TS1005: ';' expected.
node_modules/@types/sinon/index.d.ts(1533,89): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1533,120): error TS1005: '(' expected.
node_modules/@types/sinon/index.d.ts(1537,27): error TS1005: ';' expected.
node_modules/@types/sinon/index.d.ts(1537,35): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1537,48): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1537,56): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1538,13): error TS1109: Expression expected.
node_modules/@types/sinon/index.d.ts(1538,26): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1539,9): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1539,10): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1539,41): error TS1005: '(' expected.
node_modules/@types/sinon/index.d.ts(1540,5): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1750,1): error TS1128: Declaration or statement expected.
Built markdown docs for Typography
Built markdown docs for Zoom
Built markdown docs for MuiThemeProvider
same
 M docs/src/pages/demos/progress/progress.md
 M package.json
 M packages/material-ui/src/CircularProgress/CircularProgress.d.ts
 M packages/material-ui/src/CircularProgress/CircularProgress.js
 M packages/material-ui/src/CircularProgress/CircularProgress.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/circular-progress.md
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The regenerated API docs match my edits. The `tsc` output I can see is all syntax errors in `@types/sinon`, which can hide real type errors, so I'll type-check the spec without those types.
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; cat tsconfig.json; printf '{\"extends\":\"/testbed/tsconfig.json\",\"compilerOptions\":{\"noEmit\":true,\"types\":[\"react\"],\"typeRoots\":[\"/testbed/node_modules/@types\"],\"baseUrl\":\"/testbed\"},\"files\":[\"/testbed/packages/material-ui/test/typescript/components.spec.tsx\"],\"include\":[]}' > /tmp/tsconfig.json; npx tsc -p /tmp/tsconfig.json > /tmp/o; cut -d'(' -f1 /tmp/o | sort | uniq -c | head; grep -i \"circular\\|shrink\" /tmp/o\nsed 's/disableShrink classes/disableShrinkX classes/' packages/material-ui/test/typescript/components.spec.tsx > /tmp/x.tsx; grep -c disableShrinkX /tmp/x.tsx\nprintf 'import * as React from \"react\";\\nimport CircularProgress from \"/testbed/packages/material-ui/src/CircularProgress\";\\nconst a = <CircularProgress disableShrink classes={{ circleDisableShrink: \"foo\" }} />;\\nconst b = <CircularProgress disableShrinkX />;\\n' > /tmp/x.tsx\nsed 's#\"files\":\\[[^]]*\\]#\"files\":[\"/tmp/x.tsx\"]#; s#\"baseUrl\":\"/testbed\"#\"baseUrl\":\"/testbed\",\"paths\":{\"react\":[\"node_modules/@types/react\"]}#' /tmp/tsconfig.json > /tmp/ts2.json; npx tsc -p /tmp/ts2.json | grep \"x.tsx\"\nNODE_ENV=test npx mocha 'packages/material-ui/src/{,**/}*.test.js' 'packages/material-ui/test/**/*.test.js' 2>&1 | tail -30; rm -rf /tmp/api /tmp/x.tsx /tmp/ts2.json /tmp/tsconfig.json /tmp/o; git status --short",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 109.0s
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5",
    "lib": ["es6", "dom"],
    "jsx": "react",
    "moduleResolution": "node",
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "noEmit": true,
    "experimentalDecorators": true,
    "baseUrl": "./packages",
    "paths": {
      "@material-ui/core": ["./material-ui/src"],
      "@material-ui/core/*": ["./material-ui/src/*"],
      "@material-ui/lab": ["./material-ui-lab/src"],
      "@material-ui/lab/*": ["./material-ui-lab/src/*"]
    }
  }
}
     11 packages/material-ui/test/typescript/components.spec.tsx
1
../tmp/x.tsx(4,12): error TS2559: Type '{ disableShrinkX: true; }' has no properties in common with type 'IntrinsicAttributes & CircularProgressProps & { children?: ReactNode; }'.
  253) <NestedMenu> integration
       mounted open
         should be able to open second menu again:
     Error: Method “instance” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1651:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:317:21)
      at ReactWrapper.setState (node_modules/enzyme/build/ReactWrapper.js:466:18)
      at Context.setState (packages/material-ui/test/integration/NestedMenu.test.js:56:15)
      at processImmediate (node:internal/timers:466:21)

  254) <Select> integration
       with Dialog
         should focus the selected item:
     Error: Method “instance” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1651:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:317:21)
      at Context.instance (packages/material-ui/test/integration/Select.test.js:23:10)
      at processImmediate (node:internal/timers:466:21)

  255) <Select> integration
       with Dialog
         should be able to change the selected item:
     Error: Method “instance” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1651:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:317:21)
      at Context.instance (packages/material-ui/test/integration/Select.test.js:61:10)
      at processImmediate (node:internal/timers:466:21)



 M docs/src/pages/demos/progress/progress.md
 M package.json
 M packages/material-ui/src/CircularProgress/CircularProgress.d.ts
 M packages/material-ui/src/CircularProgress/CircularProgress.js
 M packages/material-ui/src/CircularProgress/CircularProgress.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/circular-progress.md
 M yarn.lock
?? custom-reporter.js

~~~

**Solver note**

~~~
The types now accept `disableShrink` and reject a misspelled prop, but the full unit run shows 255 failures I need to check against the untouched code. I'm also looking into the 11 spec errors next.


~~~

#### 21. bash

~~~
{
 "command": "cd /testbed\nrun(){ NODE_ENV=test npx mocha --reporter json 'packages/material-ui/src/{,**/}*.test.js' 'packages/material-ui/test/**/*.test.js' 2>/dev/null > $1; }\nrun /tmp/after.json\nmkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules\nfor d in packages/*/node_modules; do ln -s /testbed/$d /tmp/base/$d; done\ncd /tmp/base && run /tmp/before.json\ncat > /tmp/cmp.js <<'E'\nconst fs=require('fs');const p=f=>{const s=fs.readFileSync(f,'utf8');return JSON.parse(s.slice(s.indexOf('{\\n  \"stats\"')))};\nconst b=p('/tmp/before.json'),a=p('/tmp/after.json');console.log('before',b.stats.passes,b.stats.failures,'after',a.stats.passes,a.stats.failures);\nconst s=new Set(b.failures.map(t=>t.fullTitle));console.log('new failures',a.failures.filter(t=>!s.has(t.fullTitle)).map(t=>t.fullTitle));\nE\nnode /tmp/cmp.js\ncd /testbed\nprintf '{\"extends\":\"/testbed/tsconfig.json\",\"compilerOptions\":{\"types\":[\"react\"],\"typeRoots\":[\"/testbed/node_modules/@types\"]},\"files\":[\"/testbed/packages/material-ui/test/typescript/components.spec.tsx\"],\"include\":[]}' > /tmp/tsconfig.json; npx tsc -p /tmp/tsconfig.json; echo tsc $?\nrm -rf /tmp/base /tmp/before.json /tmp/after.json /tmp/cmp.js /tmp/tsconfig.json; git status --short",
 "timeout_s": 1200
}
~~~

**Result 21**

~~~
exit code 0, 113.9s
before 1358 255 after 1364 255
new failures []
node_modules/@types/react-transition-group/node_modules/@types/react/index.d.ts(2312,14): error TS2300: Duplicate identifier 'LibraryManagedAttributes'.
node_modules/@types/react-transition-group/node_modules/@types/react/index.d.ts(2427,13): error TS2717: Subsequent property declarations must have the same type.  Property 'td' must be of type 'DetailedHTMLProps<TdHTMLAttributes<HTMLTableDataCellElement>, HTMLTableDataCellElement>', but here has type 'DetailedHTMLProps<TdHTMLAttributes<HTMLTableDataCellElement>, HTMLTableDataCellElement>'.
node_modules/@types/react-transition-group/node_modules/@types/react/index.d.ts(2430,13): error TS2717: Subsequent property declarations must have the same type.  Property 'th' must be of type 'DetailedHTMLProps<ThHTMLAttributes<HTMLTableHeaderCellElement>, HTMLTableHeaderCellElement>', but here has type 'DetailedHTMLProps<ThHTMLAttributes<HTMLTableHeaderCellElement>, HTMLTableHeaderCellElement>'.
node_modules/@types/react/index.d.ts(2314,14): error TS2300: Duplicate identifier 'LibraryManagedAttributes'.
tsc 1
 M docs/src/pages/demos/progress/progress.md
 M package.json
 M packages/material-ui/src/CircularProgress/CircularProgress.d.ts
 M packages/material-ui/src/CircularProgress/CircularProgress.js
 M packages/material-ui/src/CircularProgress/CircularProgress.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/circular-progress.md
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
I added a `disableShrink` prop to `CircularProgress`. With it set, the spinner keeps a constant line length and only rotates, so it should stay smooth under load. I haven't watched it in a real browser under load; there's no visual check behind this.

**Cause:** the line length is animated with `stroke-dasharray` and `stroke-dashoffset`, which the browser updates on the main thread. Heavy work blocks that thread, even inside a Promise, because Promises don't move work off it. The rotation is a `transform`, which browsers can usually keep running separately, so it carried on in the reporter's GIF.

**This is opt-in:** CSS can't make the length animation itself immune to a blocked thread, so the default spinner looks and behaves as before. People who hit this problem use `<CircularProgress disableShrink />`.

**Changes**
- **Component and types:** `disableShrink` defaults to `false` and only has an effect on the `indeterminate` variant. There is also a new `circleDisableShrink` class key for style overrides.
- **Docs:** the API page is updated and matches the generator's output. The "Limitations" section of the progress page now explains the prop; I didn't update the Chinese version.

**Checks**
- **CircularProgress tests:** all 17 pass, including 6 new ones, and lint is clean.
- **Full unit suite:** 255 tests fail, but the same ones fail on the original code, so none are new.
- **Types:** the type spec, which now uses the new prop and class key, has no errors of its own. A full `tsc` run still reports errors in installed packages such as `@types/sinon` and `@types/react`.

`package.json`, `yarn.lock` and `custom-reporter.js` already showed as modified or untracked when I started, and I left them alone.
~~~

Session completed.
