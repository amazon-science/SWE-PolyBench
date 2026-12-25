# mui__material-ui-17301

Local evaluation result: unresolved.

Submitted patch SHA-256: `7f08b99dc3f8676d919d5e0ff4f757462dd2c8509bcea327450376b4917203db`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls packages/material-ui-lab/src/SpeedDial*; cat packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js packages/material-ui-lab/src/SpeedDialAction/*.d.ts; grep -n '"test\|"lint\|"docs:api\|"typescript' package.json
~~~

**Result 1**

~~~
exit code 0, 0.9s
0ddd56f5d [SelectInput] Use `@testing-library` for test (#17390)
8d5a09a21 [docs] Add a customization example with ToggleButton (#17401)
a0c97139e [examples] Add a Gatsby Theme example (#17411)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-lab/src/SpeedDial:
SpeedDial.d.ts
SpeedDial.js
SpeedDial.test.js
index.d.ts
index.js
utils.js

packages/material-ui-lab/src/SpeedDialAction:
SpeedDialAction.d.ts
SpeedDialAction.js
SpeedDialAction.test.js
index.d.ts
index.js

packages/material-ui-lab/src/SpeedDialIcon:
SpeedDialIcon.d.ts
SpeedDialIcon.js
SpeedDialIcon.test.js
index.d.ts
index.js
// @inheritedComponent Tooltip

import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { emphasize, withStyles } from '@material-ui/core/styles';
import Fab from '@material-ui/core/Fab';
import Tooltip from '@material-ui/core/Tooltip';

export const styles = theme => ({
  /* Styles applied to the `Button` component. */
  button: {
    margin: 8,
    color: theme.palette.text.secondary,
    backgroundColor: theme.palette.common.white,
    '&:hover': {
      backgroundColor: emphasize(theme.palette.common.white, 0.15),
    },
    transition: `${theme.transitions.create('transform', {
      duration: theme.transitions.duration.shorter,
    })}, opacity 0.8s`,
    opacity: 1,
  },
  /* Styles applied to the `Button` component if `open={false}`. */
  buttonClosed: {
    opacity: 0,
    transform: 'scale(0)',
  },
});

const SpeedDialAction = React.forwardRef(function SpeedDialAction(props, ref) {
  const {
    ButtonProps,
    classes,
    className,
    delay = 0,
    icon,
    id,
    onClick,
    onKeyDown,
    open = false,
    TooltipClasses,
    tooltipOpen: tooltipOpenProp = false,
    tooltipPlacement = 'left',
    tooltipTitle,
    ...other
  } = props;

  const [tooltipOpen, setTooltipOpen] = React.useState(tooltipOpenProp);
  const timeout = React.useRef();
  const [prevPropOpen, setPreviousOpen] = React.useState(null);

  // getDerivedStateFromProps alternate
  if (!open && tooltipOpen) {
    setTooltipOpen(false);
    setPreviousOpen(open);
  }

  React.useEffect(() => {
    if (!tooltipOpenProp || prevPropOpen === open) {
      return undefined;
    }

    if (!tooltipOpen) {
      timeout.current = setTimeout(() => setTooltipOpen(true), delay + 100);
      return () => {
        clearTimeout(timeout.current);
      };
    }

    return undefined;
  });

  const handleTooltipClose = () => {
    if (tooltipOpenProp) return;
    setTooltipOpen(false);
  };

  const handleTooltipOpen = () => {
    if (tooltipOpenProp) return;
    setTooltipOpen(true);
  };

  let clickProp = { onClick };
  if (typeof document !== 'undefined' && 'ontouchstart' in document.documentElement) {
    let startTime;
    clickProp = {
      onTouchStart: () => {
        startTime = new Date();
      },
      onTouchEnd: event => {
        // only perform action if the touch is a tap, i.e. not long press
        if (new Date() - startTime < 500) {
          onClick(event);
        }
      },
    };
  }

  return (
    <Tooltip
      id={id}
      ref={ref}
      title={tooltipTitle}
      placement={tooltipPlacement}
      onClose={handleTooltipClose}
      onOpen={handleTooltipOpen}
      open={open && tooltipOpen}
      classes={TooltipClasses}
      {...other}
    >
      <Fab
        size="small"
        className={clsx(className, classes.button, !open && classes.buttonClosed)}
        style={{ transitionDelay: `${delay}ms` }}
        tabIndex={-1}
        role="menuitem"
        onKeyDown={onKeyDown}
        {...ButtonProps}
        {...clickProp}
      >
        {icon}
      </Fab>
    </Tooltip>
  );
});

SpeedDialAction.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Props applied to the [`Button`](/api/button/) component.
   */
  ButtonProps: PropTypes.object,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * Adds a transition delay, to allow a series of SpeedDialActions to be animated.
   */
  delay: PropTypes.number,
  /**
   * The Icon to display in the SpeedDial Floating Action Button.
   */
  icon: PropTypes.node,
  /**
   * @ignore
   */
  id: PropTypes.string,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * @ignore
   */
  open: PropTypes.bool,
  /**
   * Classes applied to the [`Tooltip`](/api/tooltip/) element.
   */
  TooltipClasses: PropTypes.object,
  /**
   * Make the tooltip always visible when the SpeedDial is open.
   */
  tooltipOpen: PropTypes.bool,
  /**
   * Placement of the tooltip.
   */
  tooltipPlacement: PropTypes.oneOf([
    'bottom-end',
    'bottom-start',
    'bottom',
    'left-end',
    'left-start',
    'left',
    'right-end',
    'right-start',
    'right',
    'top-end',
    'top-start',
    'top',
  ]),
  /**
   * Label to display in the tooltip.
   */
  tooltipTitle: PropTypes.node,
};

export default withStyles(styles, { name: 'MuiSpeedDialAction' })(SpeedDialAction);
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import Icon from '@material-ui/core/Icon';
import Tooltip from '@material-ui/core/Tooltip';
import Fab from '@material-ui/core/Fab';
import SpeedDialAction from './SpeedDialAction';

describe('<SpeedDialAction />', () => {
  let mount;
  let classes;
  const icon = <Icon>add</Icon>;
  const defaultProps = {
    icon,
    tooltipTitle: 'placeholder',
  };

  before(() => {
    // StrictModeViolation: unknown
    mount = createMount({ strict: false });
    classes = getClasses(<SpeedDialAction {...defaultProps} />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render its component tree without warnings', () => {
    mount(<SpeedDialAction {...defaultProps} />);
  });

  it('should render a Tooltip', () => {
    const wrapper = mount(
      <SpeedDialAction {...defaultProps} open tooltipOpen tooltipTitle="An Action" />,
    );

    assert.strictEqual(
      wrapper
        .find('[role="tooltip"]')
        .first()
        .text(),
      'An Action',
    );
  });

  it('should be able to change the Tooltip classes', () => {
    const wrapper = mount(
      <SpeedDialAction {...defaultProps} TooltipClasses={{ tooltip: 'bar' }} />,
    );
    assert.include(wrapper.find(Tooltip).props().classes.tooltip, 'bar');
  });

  it('should render a Fab', () => {
    const wrapper = mount(<SpeedDialAction {...defaultProps} />);
    assert.strictEqual(wrapper.find(Fab).exists(), true);
  });

  it('should render the Button with the button class', () => {
    const wrapper = mount(<SpeedDialAction {...defaultProps} open />);
    const buttonWrapper = wrapper.find('button');
    assert.strictEqual(buttonWrapper.hasClass(classes.button), true);
  });

  it('should render the Button with the button and buttonClosed classes', () => {
    const wrapper = mount(<SpeedDialAction {...defaultProps} />);
    const buttonWrapper = wrapper.find('button');
    assert.strictEqual(buttonWrapper.hasClass(classes.button), true);
    assert.strictEqual(buttonWrapper.hasClass(classes.buttonClosed), true);
  });

  it('passes the className to the Button', () => {
    const className = 'my-speeddialaction';
    const wrapper = mount(<SpeedDialAction {...defaultProps} className={className} />);
    const buttonWrapper = wrapper.find('button');
    assert.strictEqual(buttonWrapper.hasClass(className), true);
  });

  describe('prop: onClick', () => {
    it('should be called when a click is triggered', () => {
      const handleClick = spy();
      const wrapper = mount(<SpeedDialAction {...defaultProps} open onClick={handleClick} />);
      const buttonWrapper = wrapper.find('button');
      buttonWrapper.simulate('click');
      assert.strictEqual(handleClick.callCount, 1);
    });
  });
});
import * as React from 'react';
import { StandardProps } from '@material-ui/core';
import { ButtonProps } from '@material-ui/core/Button';
import { TooltipProps } from '@material-ui/core/Tooltip';

export interface SpeedDialActionProps
  extends StandardProps<Partial<TooltipProps>, SpeedDialActionClassKey, 'children'> {
  /**
   * Props applied to the [`Button`](/api/button/) component.
   */
  ButtonProps?: Partial<ButtonProps>;
  /**
   * Adds a transition delay, to allow a series of SpeedDialActions to be animated.
   */
  delay?: number;
  /**
   * The Icon to display in the SpeedDial Floating Action Button.
   */
  icon?: React.ReactNode;
  /**
   * Classes applied to the [`Tooltip`](/api/tooltip/) element.
   */
  TooltipClasses?: TooltipProps['classes'];
  /**
   * Placement of the tooltip.
   */
  tooltipPlacement?: TooltipProps['placement'];
  /**
   * Label to display in the tooltip.
   */
  tooltipTitle?: React.ReactNode;
  /**
   * Make the tooltip always visible when the SpeedDial is open.
   */
  tooltipOpen?: boolean;
}

export type SpeedDialActionClassKey = 'root' | 'button' | 'buttonClosed';

export default function SpeedDialAction(props: SpeedDialActionProps): JSX.Element;
export { default } from './SpeedDialAction';
export * from './SpeedDialAction';
8:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
24:    "lint": "eslint . --cache --report-unused-disable-directives",
25:    "lint:ci": "eslint . --report-unused-disable-directives",
26:    "lint:fix": "eslint . --cache --fix",
32:    "test": "yarn lint && yarn typescript && yarn test:coverage",
33:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
34:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
35:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
36:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
37:    "test:umd": "yarn node packages/material-ui/test/umd/run.js",
38:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
39:    "test:watch": "yarn test:unit --watch",
40:    "typescript": "lerna run typescript --parallel"
132:    "typescript": "3.2.4",
133:    "typescript-to-proptypes": "^1.3.0",

~~~

#### 2. bash

~~~
cat packages/material-ui/src/styles/createPalette.js packages/material-ui/src/styles/colorManipulator.js; grep -rn "emphasize(" packages --include=*.js | grep -v build | grep -v node_modules; cat packages/material-ui/src/Tooltip/Tooltip.js | head -150; cat pages/lab/api/speed-dial-action.md
~~~

**Result 2**

~~~
exit code 1, 0.4s
import deepmerge from 'deepmerge'; // < 1kb payload overhead when lodash/merge is > 3kb.
import indigo from '../colors/indigo';
import pink from '../colors/pink';
import grey from '../colors/grey';
import red from '../colors/red';
import common from '../colors/common';
import { getContrastRatio, darken, lighten } from './colorManipulator';

export const light = {
  // The colors used to style the text.
  text: {
    // The most important text.
    primary: 'rgba(0, 0, 0, 0.87)',
    // Secondary text.
    secondary: 'rgba(0, 0, 0, 0.54)',
    // Disabled text have even lower visual prominence.
    disabled: 'rgba(0, 0, 0, 0.38)',
    // Text hints.
    hint: 'rgba(0, 0, 0, 0.38)',
  },
  // The color used to divide different elements.
  divider: 'rgba(0, 0, 0, 0.12)',
  // The background colors used to style the surfaces.
  // Consistency between these values is important.
  background: {
    paper: common.white,
    default: grey[50],
  },
  // The colors used to style the action elements.
  action: {
    // The color of an active action like an icon button.
    active: 'rgba(0, 0, 0, 0.54)',
    // The color of an hovered action.
    hover: 'rgba(0, 0, 0, 0.08)',
    hoverOpacity: 0.08,
    // The color of a selected action.
    selected: 'rgba(0, 0, 0, 0.14)',
    // The color of a disabled action.
    disabled: 'rgba(0, 0, 0, 0.26)',
    // The background color of a disabled action.
    disabledBackground: 'rgba(0, 0, 0, 0.12)',
  },
};

export const dark = {
  text: {
    primary: common.white,
    secondary: 'rgba(255, 255, 255, 0.7)',
    disabled: 'rgba(255, 255, 255, 0.5)',
    hint: 'rgba(255, 255, 255, 0.5)',
    icon: 'rgba(255, 255, 255, 0.5)',
  },
  divider: 'rgba(255, 255, 255, 0.12)',
  background: {
    paper: grey[800],
    default: '#303030',
  },
  action: {
    active: common.white,
    hover: 'rgba(255, 255, 255, 0.1)',
    hoverOpacity: 0.1,
    selected: 'rgba(255, 255, 255, 0.2)',
    disabled: 'rgba(255, 255, 255, 0.3)',
    disabledBackground: 'rgba(255, 255, 255, 0.12)',
  },
};

function addLightOrDark(intent, direction, shade, tonalOffset) {
  if (!intent[direction]) {
    if (intent.hasOwnProperty(shade)) {
      intent[direction] = intent[shade];
    } else if (direction === 'light') {
      intent.light = lighten(intent.main, tonalOffset);
    } else if (direction === 'dark') {
      intent.dark = darken(intent.main, tonalOffset * 1.5);
    }
  }
}

export default function createPalette(palette) {
  const {
    primary = {
      light: indigo[300],
      main: indigo[500],
      dark: indigo[700],
    },
    secondary = {
      light: pink.A200,
      main: pink.A400,
      dark: pink.A700,
    },
    error = {
      light: red[300],
      main: red[500],
      dark: red[700],
    },
    type = 'light',
    contrastThreshold = 3,
    tonalOffset = 0.2,
    ...other
  } = palette;

  // Use the same logic as
  // Bootstrap: https://github.com/twbs/bootstrap/blob/1d6e3710dd447de1a200f29e8fa521f8a0908f70/scss/_functions.scss#L59
  // and material-components-web https://github.com/material-components/material-components-web/blob/ac46b8863c4dab9fc22c4c662dc6bd1b65dd652f/packages/mdc-theme/_functions.scss#L54
  function getContrastText(background) {
    if (process.env.NODE_ENV !== 'production') {
      if (!background) {
        console.error(
          `Material-UI: missing background argument in getContrastText(${background}).`,
        );
      }
    }

    const contrastText =
      getContrastRatio(background, dark.text.primary) >= contrastThreshold
        ? dark.text.primary
        : light.text.primary;

    if (process.env.NODE_ENV !== 'production') {
      const contrast = getContrastRatio(background, contrastText);
      if (process.env.NODE_ENV !== 'production') {
        if (contrast < 3) {
          console.error(
            [
              `Material-UI: the contrast ratio of ${contrast}:1 for ${contrastText} on ${background}`,
              'falls below the WACG recommended absolute minimum contrast ratio of 3:1.',
              'https://www.w3.org/TR/2008/REC-WCAG20-20081211/#visual-audio-contrast-contrast',
            ].join('\n'),
          );
        }
      }
    }

    return contrastText;
  }

  function augmentColor(color, mainShade = 500, lightShade = 300, darkShade = 700) {
    color = { ...color };
    if (!color.main && color[mainShade]) {
      color.main = color[mainShade];
    }

    if (process.env.NODE_ENV !== 'production') {
      if (!color.main) {
        throw new Error(
          [
            'Material-UI: the color provided to augmentColor(color) is invalid.',
            `The color object needs to have a \`main\` property or a \`${mainShade}\` property.`,
          ].join('\n'),
        );
      }
    }

    addLightOrDark(color, 'light', lightShade, tonalOffset);
    addLightOrDark(color, 'dark', darkShade, tonalOffset);
    if (!color.contrastText) {
      color.contrastText = getContrastText(color.main);
    }

    return color;
  }

  const types = { dark, light };

  if (process.env.NODE_ENV !== 'production') {
    if (!types[type]) {
      console.error(`Material-UI: the palette type \`${type}\` is not supported.`);
    }
  }

  const paletteOutput = deepmerge(
    {
      // A collection of common colors.
      common,
      // The palette type, can be light or dark.
      type,
      // The colors used to represent primary interface elements for a user.
      primary: augmentColor(primary),
      // The colors used to represent secondary interface elements for a user.
      secondary: augmentColor(secondary, 'A400', 'A200', 'A700'),
      // The colors used to represent interface elements that the user should be made aware of.
      error: augmentColor(error),
      // The grey colors.
      grey,
      // Used by `getContrastText()` to maximize the contrast between the background and
      // the text.
      contrastThreshold,
      // Take a background color and return the color of the text to maximize the c
...[5175 characters omitted]...
ed to 0 for darkest black and 1 for lightest white.
 *
 * Formula: https://www.w3.org/TR/WCAG20-TECHS/G17.html#G17-tests
 *
 * @param {string} color - CSS color, i.e. one of: #nnn, #nnnnnn, rgb(), rgba(), hsl(), hsla()
 * @returns {number} The relative brightness of the color in the range 0 - 1
 */
export function getLuminance(color) {
  color = decomposeColor(color);

  let rgb = color.type === 'hsl' ? decomposeColor(hslToRgb(color)).values : color.values;
  rgb = rgb.map(val => {
    val /= 255; // normalized
    return val <= 0.03928 ? val / 12.92 : ((val + 0.055) / 1.055) ** 2.4;
  });

  // Truncate at 3 digits
  return Number((0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2]).toFixed(3));
}

/**
 * Darken or lighten a color, depending on its luminance.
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
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:17:      backgroundColor: emphasize(theme.palette.common.white, 0.15),
packages/material-ui/src/Chip/Chip.js:62:        backgroundColor: emphasize(backgroundColor, 0.08),
packages/material-ui/src/Chip/Chip.js:66:        backgroundColor: emphasize(backgroundColor, 0.12),
packages/material-ui/src/Chip/Chip.js:72:        backgroundColor: emphasize(theme.palette.primary.main, 0.08),
packages/material-ui/src/Chip/Chip.js:75:        backgroundColor: emphasize(theme.palette.primary.main, 0.12),
packages/material-ui/src/Chip/Chip.js:81:        backgroundColor: emphasize(theme.palette.secondary.main, 0.08),
packages/material-ui/src/Chip/Chip.js:84:        backgroundColor: emphasize(theme.palette.secondary.main, 0.12),
packages/material-ui/src/Chip/Chip.js:90:        backgroundColor: emphasize(backgroundColor, 0.08),
packages/material-ui/src/Chip/Chip.js:96:        backgroundColor: emphasize(theme.palette.primary.main, 0.2),
packages/material-ui/src/Chip/Chip.js:102:        backgroundColor: emphasize(theme.palette.secondary.main, 0.2),
packages/material-ui/src/SnackbarContent/SnackbarContent.js:11:  const backgroundColor = emphasize(theme.palette.background.default, emphasis);
packages/material-ui/src/styles/colorManipulator.test.js:195:      assert.strictEqual(emphasize('rgb(1, 2, 3)', 0.4), lighten('rgb(1, 2, 3)', 0.4));
packages/material-ui/src/styles/colorManipulator.test.js:199:      assert.strictEqual(emphasize('rgb(250, 240, 230)', 0.3), darken('rgb(250, 240, 230)', 0.3));
packages/material-ui/src/styles/colorManipulator.test.js:203:      assert.strictEqual(emphasize('rgb(1, 2, 3)'), lighten('rgb(1, 2, 3)', 0.15));
packages/material-ui/src/styles/colorManipulator.test.js:207:      assert.strictEqual(emphasize('rgb(250, 240, 230)'), darken('rgb(250, 240, 230)', 0.15));
packages/material-ui/src/styles/colorManipulator.js:197:export function emphasize(color, coefficient = 0.15) {
packages/material-ui/src/Breadcrumbs/BreadcrumbCollapsed.js:25:      backgroundColor: emphasize(theme.palette.grey[200], 0.12),
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { elementAcceptingRef } from '@material-ui/utils';
import { fade } from '../styles/colorManipulator';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import Grow from '../Grow';
import Popper from '../Popper';
import { useForkRef } from '../utils/reactHelpers';
import { useIsFocusVisible } from '../utils/focusVisible';
import useTheme from '../styles/useTheme';

function round(value) {
  return Math.round(value * 1e5) / 1e5;
}

export const styles = theme => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    pointerEvents: 'none',
    position: 'absolute',
    top: 0,
    left: 0,
    flip: false, // disable jss-rtl plugin
  },
  /* Styles applied to the Popper component if `interactive={true}`. */
  popperInteractive: {
    pointerEvents: 'auto',
  },
  /* Styles applied to the tooltip (label wrapper) element. */
  tooltip: {
    backgroundColor: fade(theme.palette.grey[700], 0.9),
    borderRadius: theme.shape.borderRadius,
    color: theme.palette.common.white,
    fontFamily: theme.typography.fontFamily,
    padding: '4px 8px',
    fontSize: theme.typography.pxToRem(10),
    lineHeight: `${round(14 / 10)}em`,
    maxWidth: 300,
    wordWrap: 'break-word',
    fontWeight: theme.typography.fontWeightMedium,
  },
  /* Styles applied to the tooltip (label wrapper) element if the tooltip is opened by touch. */
  touch: {
    padding: '8px 16px',
    fontSize: theme.typography.pxToRem(14),
    lineHeight: `${round(16 / 14)}em`,
    fontWeight: theme.typography.fontWeightRegular,
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "left". */
  tooltipPlacementLeft: {
    transformOrigin: 'right center',
    margin: '0 24px ',
    [theme.breakpoints.up('sm')]: {
      margin: '0 14px',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "right". */
  tooltipPlacementRight: {
    transformOrigin: 'left center',
    margin: '0 24px',
    [theme.breakpoints.up('sm')]: {
      margin: '0 14px',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "top". */
  tooltipPlacementTop: {
    transformOrigin: 'center bottom',
    margin: '24px 0',
    [theme.breakpoints.up('sm')]: {
      margin: '14px 0',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "bottom". */
  tooltipPlacementBottom: {
    transformOrigin: 'center top',
    margin: '24px 0',
    [theme.breakpoints.up('sm')]: {
      margin: '14px 0',
    },
  },
});

function Tooltip(props) {
  const {
    children,
    classes,
    disableFocusListener = false,
    disableHoverListener = false,
    disableTouchListener = false,
    enterDelay = 0,
    enterTouchDelay = 700,
    id,
    interactive = false,
    leaveDelay = 0,
    leaveTouchDelay = 1500,
    onClose,
    onOpen,
    open: openProp,
    placement = 'bottom',
    PopperProps,
    title,
    TransitionComponent = Grow,
    TransitionProps,
    ...other
  } = props;
  const theme = useTheme();

  const [openState, setOpenState] = React.useState(false);
  const [, forceUpdate] = React.useState(0);
  const [childNode, setChildNode] = React.useState();
  const ignoreNonTouchEvents = React.useRef(false);
  const { current: isControlled } = React.useRef(openProp != null);
  const defaultId = React.useRef();
  const closeTimer = React.useRef();
  const enterTimer = React.useRef();
  const leaveTimer = React.useRef();
  const touchTimer = React.useRef();

  React.useEffect(() => {
    if (process.env.NODE_ENV !== 'production') {
      if (
        childNode &&
        childNode.disabled &&
        !isControlled &&
        title !== '' &&
        childNode.tagName.toLowerCase() === 'button'
      ) {
        console.error(
          [
            'Material-UI: you are providing a disabled `button` child to the Tooltip component.',
            'A disabled element does not fire events.',
            "Tooltip needs to listen to the child element's events to display the title.",
            '',
            'Place a `div` container on top of the element.',
          ].join('\n'),
        );
      }
    }
  }, [isControlled, title, childNode]);

  React.useEffect(() => {
    // Fallback to this default id when possible.
    // Use the random value for client-side rendering only.
    // We can't use it server-side.
    if (!defaultId.current) {
      defaultId.current = `mui-tooltip-${Math.round(Math.random() * 1e5)}`;
/usr/bin/cat: pages/lab/api/speed-dial-action.md: No such file or directory

~~~

#### 3. bash

~~~
cat packages/material-ui-lab/src/SpeedDial/SpeedDial.js packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.js; cat packages/material-ui/src/Snackbar*/SnackbarContent.js | head -60; git log --oneline -8 -- packages/material-ui-lab/src/SpeedDialAction; ls docs/src/pages/lab/speed-dial; grep -rn "palette.type" packages/*/src --include=*.js | head -40
~~~

**Result 3**

~~~
exit code 0, 0.4s
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { duration, withStyles } from '@material-ui/core/styles';
import Zoom from '@material-ui/core/Zoom';
import Fab from '@material-ui/core/Fab';
import { isMuiElement, useForkRef } from '@material-ui/core/utils';
import * as utils from './utils';

function clamp(value, min, max) {
  if (value < min) {
    return min;
  }
  if (value > max) {
    return max;
  }
  return value;
}

const dialRadius = 32;
const spacingActions = 16;

export const styles = {
  /* Styles applied to the root element. */
  root: {
    zIndex: 1050,
    display: 'flex',
    pointerEvents: 'none',
  },
  /* Styles applied to the Button component. */
  fab: {
    pointerEvents: 'auto',
  },
  /* Styles applied to the root and action container elements when direction="up" */
  directionUp: {
    flexDirection: 'column-reverse',
  },
  /* Styles applied to the root and action container elements when direction="down" */
  directionDown: {
    flexDirection: 'column',
  },
  /* Styles applied to the root and action container elements when direction="left" */
  directionLeft: {
    flexDirection: 'row-reverse',
  },
  /* Styles applied to the root and action container elements when direction="right" */
  directionRight: {
    flexDirection: 'row',
  },
  /* Styles applied to the actions (`children` wrapper) element. */
  actions: {
    display: 'flex',
    pointerEvents: 'auto',
    '&$directionUp': {
      marginBottom: -dialRadius,
      paddingBottom: spacingActions + dialRadius,
    },
    '&$directionRight': {
      marginLeft: -dialRadius,
      paddingLeft: spacingActions + dialRadius,
    },
    '&$directionDown': {
      marginTop: -dialRadius,
      paddingTop: spacingActions + dialRadius,
    },
    '&$directionLeft': {
      marginRight: -dialRadius,
      paddingRight: spacingActions + dialRadius,
    },
  },
  /* Styles applied to the actions (`children` wrapper) element if `open={false}`. */
  actionsClosed: {
    transition: 'top 0s linear 0.2s',
    pointerEvents: 'none',
  },
};

const SpeedDial = React.forwardRef(function SpeedDial(props, ref) {
  const {
    ariaLabel,
    ButtonProps: { ref: origDialButtonRef, ...ButtonProps } = {},
    children: childrenProp,
    classes,
    className: classNameProp,
    hidden = false,
    icon: iconProp,
    onClick,
    onClose,
    onKeyDown,
    open,
    direction = 'up',
    openIcon,
    TransitionComponent = Zoom,
    transitionDuration = {
      enter: duration.enteringScreen,
      exit: duration.leavingScreen,
    },
    TransitionProps,
    ...other
  } = props;

  /**
   * an index in actions.current
   */
  const focusedAction = React.useRef(0);

  /**
   * pressing this key while the focus is on a child SpeedDialAction focuses
   * the next SpeedDialAction.
   * It is equal to the first arrow key pressed while focus is on the SpeedDial
   * that is not orthogonal to the direction.
   * @type {utils.ArrowKey?}
   */
  const nextItemArrowKey = React.useRef(undefined);

  /**
   * refs to the Button that have an action associated to them in this SpeedDial
   * [Fab, ...(SpeedDialActions > Button)]
   * @type {HTMLButtonElement[]}
   */
  const actions = React.useRef([]);

  const handleOwnFabRef = React.useCallback(fabFef => {
    actions.current[0] = fabFef;
  }, []);
  const handleFabRef = useForkRef(origDialButtonRef, handleOwnFabRef);

  /**
   * creates a ref callback for the Button in a SpeedDialAction
   * Is called before the original ref callback for Button that was set in buttonProps
   *
   * @param dialActionIndex {number}
   * @param origButtonRef {React.RefObject?}
   */
  const createHandleSpeedDialActionButtonRef = (dialActionIndex, origButtonRef) => {
    return buttonRef => {
      actions.current[dialActionIndex + 1] = buttonRef;
      if (origButtonRef) {
        origButtonRef(buttonRef);
      }
    };
  };

  const closeActions = (event, key) => {
    actions.current[0].focus();

    if (onClose) {
      onClose(event, key);
    }
  };

  const handleKeyboardNavigation = event => {
    const key = event.key.replace('Arrow', '').toLowerCase();
    const { current: nextItemArrowKeyCurrent = key } = nextItemArrowKey;

    if (event.key === 'Escape') {
      closeActions(event, 'esc');
    } else if (utils.sameOrientation(key, direction)) {
      event.preventDefault();

      const actionStep = key === nextItemArrowKeyCurrent ? 1 : -1;

      // stay within array indices
      const nextAction = clamp(focusedAction.current + actionStep, 0, actions.current.length - 1);
      const nextActionRef = actions.current[nextAction];
      nextActionRef.focus();
      focusedAction.current = nextAction;
      nextItemArrowKey.current = nextItemArrowKeyCurrent;
    }

    if (onKeyDown) {
      onKeyDown(event, key);
    }
  };

  // actions were closed while navigation state was not reset
  if (!open && nextItemArrowKey.current !== undefined) {
    focusedAction.current = 0;
    nextItemArrowKey.current = undefined;
  }

  // Filter the label for valid id characters.
  const id = ariaLabel.replace(/^[^a-z]+|[^\w:.-]+/gi, '');

  const orientation = utils.getOrientation(direction);

  let totalValidChildren = 0;
  React.Children.forEach(childrenProp, child => {
    if (React.isValidElement(child)) totalValidChildren += 1;
  });

  actions.current = [];
  let validChildCount = 0;
  const children = React.Children.map(childrenProp, child => {
    if (!React.isValidElement(child)) {
      return null;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (child.type === React.Fragment) {
        console.error(
          [
            "Material-UI: the SpeedDial component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    const delay = 30 * (open ? validChildCount : totalValidChildren - validChildCount);
    validChildCount += 1;

    const { ButtonProp
...[3667 characters omitted]...

   * If `true`, the SpeedDial is open.
   */
  open: PropTypes.bool.isRequired,
  /**
   * The icon to display in the SpeedDial Floating Action Button when the SpeedDial is open.
   */
  openIcon: PropTypes.node,
  /**
   * The component used for the transition.
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * The duration for the transition, in milliseconds.
   * You may specify a single timeout for all transitions, or individually with an object.
   */
  transitionDuration: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({
      appear: PropTypes.number,
      enter: PropTypes.number,
      exit: PropTypes.number,
    }),
  ]),
  /**
   * Props applied to the `Transition` element.
   */
  TransitionProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiSpeedDial' })(SpeedDial);
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { withStyles } from '@material-ui/core/styles';
import AddIcon from '../internal/svg-icons/Add';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    height: 24,
  },
  /* Styles applied to the icon component. */
  icon: {
    transition: theme.transitions.create(['transform', 'opacity'], {
      duration: theme.transitions.duration.short,
    }),
  },
  /* Styles applied to the icon component if `open={true}`. */
  iconOpen: {
    transform: 'rotate(45deg)',
  },
  /* Styles applied to the icon when and `openIcon` is provided & if `open={true}`. */
  iconWithOpenIconOpen: {
    opacity: 0,
  },
  /* Styles applied to the `openIcon` if provided. */
  openIcon: {
    position: 'absolute',
    transition: theme.transitions.create(['transform', 'opacity'], {
      duration: theme.transitions.duration.short,
    }),
    opacity: 0,
    transform: 'rotate(-45deg)',
  },
  /* Styles applied to the `openIcon` if provided & if `open={true}`. */
  openIconOpen: {
    transform: 'rotate(0deg)',
    opacity: 1,
  },
});

const SpeedDialIcon = React.forwardRef(function SpeedDialIcon(props, ref) {
  const { classes, icon: iconProp, open, openIcon: openIconProp, ...other } = props;

  const iconClassName = clsx(classes.icon, {
    [classes.iconOpen]: open,
    [classes.iconWithOpenIconOpen]: openIconProp && open,
  });

  const openIconClassName = clsx(classes.openIcon, { [classes.openIconOpen]: open });

  function formatIcon(icon, className) {
    if (React.isValidElement(icon)) {
      return React.cloneElement(icon, { className });
    }

    return icon;
  }

  return (
    <span className={classes.root} ref={ref} {...other}>
      {openIconProp ? formatIcon(openIconProp, openIconClassName) : null}
      {iconProp ? formatIcon(iconProp, iconClassName) : <AddIcon className={iconClassName} />}
    </span>
  );
});

SpeedDialIcon.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * The icon to display in the SpeedDial Floating Action Button.
   */
  icon: PropTypes.node,
  /**
   * @ignore
   * If `true`, the SpeedDial is open.
   */
  open: PropTypes.bool,
  /**
   * The icon to display in the SpeedDial Floating Action Button when the SpeedDial is open.
   */
  openIcon: PropTypes.node,
};

SpeedDialIcon.muiName = 'SpeedDialIcon';

export default withStyles(styles, { name: 'MuiSpeedDialIcon' })(SpeedDialIcon);
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import Paper from '../Paper';
import Typography from '../Typography';
import { emphasize } from '../styles/colorManipulator';

export const styles = theme => {
  const emphasis = theme.palette.type === 'light' ? 0.8 : 0.98;
  const backgroundColor = emphasize(theme.palette.background.default, emphasis);

  return {
    /* Styles applied to the root element. */
    root: {
      color: theme.palette.getContrastText(backgroundColor),
      backgroundColor,
      display: 'flex',
      alignItems: 'center',
      flexWrap: 'wrap',
      padding: '6px 16px',
      borderRadius: theme.shape.borderRadius,
      flexGrow: 1,
      [theme.breakpoints.up('sm')]: {
        flexGrow: 'initial',
        minWidth: 288,
      },
    },
    /* Styles applied to the message wrapper element. */
    message: {
      padding: '8px 0',
    },
    /* Styles applied to the action wrapper element if `action` is provided. */
    action: {
      display: 'flex',
      alignItems: 'center',
      marginLeft: 'auto',
      paddingLeft: 16,
      marginRight: -8,
    },
  };
};

const SnackbarContent = React.forwardRef(function SnackbarContent(props, ref) {
  const { action, classes, className, message, ...other } = props;

  return (
    <Paper
      component={Typography}
      variant="body2"
      variantMapping={{
        body1: 'div',
        body2: 'div',
      }}
      role="alertdialog"
      square
      elevation={6}
      className={clsx(classes.root, className)}
      ref={ref}
      {...other}
d63f84f8c [lab] Generate proptypes from type definitions (#17300)
fba513591 [core] Add ref type to every component (#17286)
00d51c008 [core] Batch small changes v3 (#16766)
57f559b56 [core] Batch changes (#16691)
86de52547 [Ripple] Use custom transition logic (#16525)
7d826a907 [SpeedDialAction] Convert to hook (#16386)
7610ed918 [core] Revert strict mode compatible transition components (#16348)
6957c9160 [core] Extend StrictMode compatiblity (#16283)
/usr/bin/ls: cannot access 'docs/src/pages/lab/speed-dial': No such file or directory
packages/material-ui/src/Button/Button.js:73:      theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.23)' : 'rgba(255, 255, 255, 0.23)'
packages/material-ui/src/Avatar/Avatar.js:26:      theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[600],
packages/material-ui/src/InputBase/InputBase.js:15:  const light = theme.palette.type === 'light';
packages/material-ui/src/Switch/Switch.js:40:    color: theme.palette.type === 'light' ? theme.palette.grey[50] : theme.palette.grey[400],
packages/material-ui/src/Switch/Switch.js:48:      color: theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[800],
packages/material-ui/src/Switch/Switch.js:54:      opacity: theme.palette.type === 'light' ? 0.12 : 0.1,
packages/material-ui/src/Switch/Switch.js:66:      color: theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[800],
packages/material-ui/src/Switch/Switch.js:73:        theme.palette.type === 'light' ? theme.palette.common.black : theme.palette.common.white,
packages/material-ui/src/Switch/Switch.js:85:      color: theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[800],
packages/material-ui/src/Switch/Switch.js:92:        theme.palette.type === 'light' ? theme.palette.common.black : theme.palette.common.white,
packages/material-ui/src/Switch/Switch.js:135:      theme.palette.type === 'light' ? theme.palette.common.black : theme.palette.common.white,
packages/material-ui/src/Switch/Switch.js:136:    opacity: theme.palette.type === 'light' ? 0.38 : 0.3,
packages/material-ui/src/Chip/Chip.js:16:    theme.palette.type === 'light' ? theme.palette.grey[300] : theme.palette.grey[700];
packages/material-ui/src/Chip/Chip.js:109:        theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.23)' : 'rgba(255, 255, 255, 0.23)'
packages/material-ui/src/Chip/Chip.js:139:      color: theme.palette.type === 'light' ? theme.palette.grey[700] : theme.palette.grey[300],
packages/material-ui/src/Chip/Chip.js:163:      color: theme.palette.type === 'light' ? theme.palette.grey[700] : theme.palette.grey[300],
packages/material-ui/src/LinearProgress/LinearProgress.js:13:    theme.palette.type === 'light' ? lighten(color, 0.62) : darken(color, 0.5);
packages/material-ui/src/TableRow/TableRow.js:17:        theme.palette.type === 'light'
packages/material-ui/src/TableRow/TableRow.js:23:        theme.palette.type === 'light'
packages/material-ui/src/SnackbarContent/SnackbarContent.js:10:  const emphasis = theme.palette.type === 'light' ? 0.8 : 0.98;
packages/material-ui/src/NativeSelect/NativeSelect.js:26:        theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.05)' : 'rgba(255, 255, 255, 0.05)',
packages/material-ui/src/TableCell/TableCell.js:20:      theme.palette.type === 'light'
packages/material-ui/src/AppBar/AppBar.js:10:    theme.palette.type === 'light' ? theme.palette.grey[100] : theme.palette.grey[900];
packages/material-ui/src/styles/createPalette.test.js:369:      /Material-UI: the palette type `foo` is not supported/,
packages/material-ui/src/styles/createPalette.js:168:      console.error(`Material-UI: the palette type \`${type}\` is not supported.`);
packages/material-ui/src/styles/createPalette.js:176:      // The palette type, can be light or dark.
packages/material-ui/src/OutlinedInput/OutlinedInput.js:11:    theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.23)' : 'rgba(255, 255, 255, 0.23)';
packages/material-ui/src/FilledInput/FilledInput.js:9:  const light = theme.palette.type === 'light';
packages/material-ui/src/StepContent/StepContent.js:15:      theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[600]
packages/material-ui/src/StepConnector/StepConnector.js:34:    borderColor: theme.palette.type === 'light' ? theme.palette.grey[400] : theme.palette.grey[600],
packages/material-ui/src/FormLabel/FormLabel.js:16:      color: theme.palette.primary[theme.palette.type === 'light' ? 'dark' : 'light'],
packages/material-ui/src/Input/Input.js:9:  const light = theme.palette.type === 'light';

~~~

**Solver note**

~~~
The action hardcodes a white background while its icon colour follows the theme, so I'm checking the demos and how the repo tests theme-dependent styles.


~~~

#### 4. bash

~~~
grep -rln "SpeedDial" --include=* docs/src docs/pages packages/*/src test 2>/dev/null; grep -rn "type: 'dark'" packages/*/src test --include=*.js --include=*.tsx | head; grep -rln "getComputedStyle\|createMuiTheme" packages/material-ui/src packages/material-ui-lab/src --include=*.test.js; cat docs/pages/api/speed-dial-action.md | sed -n 20,70p; cat .mocharc* test/mocha.opts 2>/dev/null
~~~

**Result 4**

~~~
exit code 1, 0.7s
docs/src/pages/components/speed-dial/speed-dial.md
docs/src/pages/components/speed-dial/speed-dial-ru.md
docs/src/pages/components/speed-dial/speed-dial-pt.md
docs/src/pages/components/speed-dial/speed-dial-fr.md
docs/src/pages/components/speed-dial/speed-dial-zh.md
docs/src/pages/components/speed-dial/SpeedDials.js
docs/src/pages/components/speed-dial/speed-dial-de.md
docs/src/pages/components/speed-dial/speed-dial-ja.md
docs/src/pages/components/speed-dial/speed-dial-es.md
docs/src/pages/components/speed-dial/OpenIconSpeedDial.js
docs/src/pages/components/speed-dial/SpeedDialTooltipOpen.js
docs/pages/api/speed-dial-action.md
docs/pages/api/speed-dial.md
docs/pages/api/speed-dial-icon.md
packages/material-ui-lab/src/SpeedDialIcon/index.d.ts
packages/material-ui-lab/src/SpeedDialIcon/index.js
packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.test.js
packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.d.ts
packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.js
packages/material-ui-lab/src/index.d.ts
packages/material-ui-lab/src/SpeedDialAction/index.d.ts
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js
packages/material-ui-lab/src/SpeedDialAction/index.js
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.d.ts
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js
packages/material-ui-lab/src/SpeedDial/index.d.ts
packages/material-ui-lab/src/SpeedDial/index.js
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js
packages/material-ui-lab/src/SpeedDial/SpeedDial.js
packages/material-ui-lab/src/index.js
test/regressions/tests/SpeedDial/Directions.js
packages/material-ui/src/styles/createPalette.test.js:349:    const palette = createPalette({ type: 'dark' });
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js
packages/material-ui/src/Collapse/Collapse.test.js
packages/material-ui/src/Grid/Grid.test.js
packages/material-ui/src/Slider/Slider.test.js
packages/material-ui/src/styles/createMixins.test.js
packages/material-ui/src/styles/responsiveFontSizes.test.js
packages/material-ui/src/styles/createMuiTheme.test.js
packages/material-ui/src/OutlinedInput/NotchedOutline.test.js
packages/material-ui/src/Drawer/Drawer.test.js
packages/material-ui/src/Tooltip/Tooltip.test.js
packages/material-ui/src/Modal/Modal.test.js
packages/material-ui/src/Grow/Grow.test.js
packages/material-ui/src/Slide/Slide.test.js
packages/material-ui/src/withWidth/withWidth.test.js



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">ButtonProps</span> | <span class="prop-type">object</span> |  | Props applied to the [`Button`](/api/button/) component. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">delay</span> | <span class="prop-type">number</span> | <span class="prop-default">0</span> | Adds a transition delay, to allow a series of SpeedDialActions to be animated. |
| <span class="prop-name">icon</span> | <span class="prop-type">node</span> |  | The Icon to display in the SpeedDial Floating Action Button. |
| <span class="prop-name">TooltipClasses</span> | <span class="prop-type">object</span> |  | Classes applied to the [`Tooltip`](/api/tooltip/) element. |
| <span class="prop-name">tooltipOpen</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | Make the tooltip always visible when the SpeedDial is open. |
| <span class="prop-name">tooltipPlacement</span> | <span class="prop-type">'bottom-end'<br>&#124;&nbsp;'bottom-start'<br>&#124;&nbsp;'bottom'<br>&#124;&nbsp;'left-end'<br>&#124;&nbsp;'left-start'<br>&#124;&nbsp;'left'<br>&#124;&nbsp;'right-end'<br>&#124;&nbsp;'right-start'<br>&#124;&nbsp;'right'<br>&#124;&nbsp;'top-end'<br>&#124;&nbsp;'top-start'<br>&#124;&nbsp;'top'</span> | <span class="prop-default">'left'</span> | Placement of the tooltip. |
| <span class="prop-name">tooltipTitle</span> | <span class="prop-type">node</span> |  | Label to display in the tooltip. |

The component cannot hold a ref.

Any other props supplied will be provided to the root element ([Tooltip](/api/tooltip/)).

## CSS

- Style sheet name: `MuiSpeedDialAction`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">button</span> | <span class="prop-name">MuiSpeedDialAction-button</span> | Styles applied to the `Button` component.
| <span class="prop-name">buttonClosed</span> | <span class="prop-name">MuiSpeedDialAction-buttonClosed</span> | Styles applied to the `Button` component if `open={false}`.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js) for more detail.

## Inheritance

The props of the [Tooltip](/api/tooltip/) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api/#spread).

## Demos

- [Speed Dial](/components/speed-dial/)

--require @babel/register
--reporter dot
--recursive
--require test/utils/setup.js

~~~

#### 5. bash

~~~
cat docs/src/pages/components/speed-dial/*.js; grep -rn "common.white\|common.black" packages/material-ui-lab/src --include=*.js; grep -n "SpeedDial" -r docs/translations 2>/dev/null | head; git log --oneline -8 -S"background.paper" -- packages/*/src
~~~

**Result 5**

~~~
exit code 0, 1.1s
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import Button from '@material-ui/core/Button';
import SpeedDial from '@material-ui/lab/SpeedDial';
import SpeedDialIcon from '@material-ui/lab/SpeedDialIcon';
import SpeedDialAction from '@material-ui/lab/SpeedDialAction';
import FileCopyIcon from '@material-ui/icons/FileCopyOutlined';
import SaveIcon from '@material-ui/icons/Save';
import PrintIcon from '@material-ui/icons/Print';
import ShareIcon from '@material-ui/icons/Share';
import DeleteIcon from '@material-ui/icons/Delete';
import EditIcon from '@material-ui/icons/Edit';

const useStyles = makeStyles(theme => ({
  root: {
    height: 380,
  },
  speedDial: {
    position: 'absolute',
    bottom: theme.spacing(2),
    right: theme.spacing(3),
  },
}));

const actions = [
  { icon: <FileCopyIcon />, name: 'Copy' },
  { icon: <SaveIcon />, name: 'Save' },
  { icon: <PrintIcon />, name: 'Print' },
  { icon: <ShareIcon />, name: 'Share' },
  { icon: <DeleteIcon />, name: 'Delete' },
];

export default function OpenIconSpeedDial() {
  const classes = useStyles();
  const [open, setOpen] = React.useState(false);
  const [hidden, setHidden] = React.useState(false);

  const handleVisibility = () => {
    setOpen(false);
    setHidden(prevHidden => !prevHidden);
  };

  const handleClick = () => {
    setOpen(prevOpen => !prevOpen);
  };

  const handleOpen = () => {
    if (!hidden) {
      setOpen(true);
    }
  };

  const handleClose = () => {
    setOpen(false);
  };

  return (
    <div className={classes.root}>
      <Button onClick={handleVisibility}>Toggle Speed Dial</Button>
      <SpeedDial
        ariaLabel="SpeedDial openIcon example"
        className={classes.speedDial}
        hidden={hidden}
        icon={<SpeedDialIcon openIcon={<EditIcon />} />}
        onBlur={handleClose}
        onClick={handleClick}
        onClose={handleClose}
        onFocus={handleOpen}
        onMouseEnter={handleOpen}
        onMouseLeave={handleClose}
        open={open}
      >
        {actions.map(action => (
          <SpeedDialAction
            key={action.name}
            icon={action.icon}
            tooltipTitle={action.name}
            onClick={handleClick}
          />
        ))}
      </SpeedDial>
    </div>
  );
}
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import Button from '@material-ui/core/Button';
import SpeedDial from '@material-ui/lab/SpeedDial';
import SpeedDialIcon from '@material-ui/lab/SpeedDialIcon';
import SpeedDialAction from '@material-ui/lab/SpeedDialAction';
import FileCopyIcon from '@material-ui/icons/FileCopyOutlined';
import SaveIcon from '@material-ui/icons/Save';
import PrintIcon from '@material-ui/icons/Print';
import ShareIcon from '@material-ui/icons/Share';
import DeleteIcon from '@material-ui/icons/Delete';

const useStyles = makeStyles(theme => ({
  root: {
    height: 380,
  },
  speedDial: {
    position: 'absolute',
    bottom: theme.spacing(2),
    right: theme.spacing(3),
  },
}));

const actions = [
  { icon: <FileCopyIcon />, name: 'Copy' },
  { icon: <SaveIcon />, name: 'Save' },
  { icon: <PrintIcon />, name: 'Print' },
  { icon: <ShareIcon />, name: 'Share' },
  { icon: <DeleteIcon />, name: 'Delete' },
];

export default function SpeedDialTooltipOpen() {
  const classes = useStyles();
  const [open, setOpen] = React.useState(false);
  const [hidden, setHidden] = React.useState(false);

  const handleVisibility = () => {
    setOpen(false);
    setHidden(prevHidden => !prevHidden);
  };

  const handleClick = () => {
    setOpen(prevOpen => !prevOpen);
  };

  const handleOpen = () => {
    if (!hidden) {
      setOpen(true);
    }
  };

  const handleClose = () => {
    setOpen(false);
  };

  return (
    <div className={classes.root}>
      <Button onClick={handleVisibility}>Toggle Speed Dial</Button>
      <SpeedDial
        ariaLabel="SpeedDial tooltip example"
        className={classes.speedDial}
        hidden={hidden}
        icon={<SpeedDialIcon />}
        onBlur={handleClose}
        onClick={handleClick}
        onClose={handleClose}
        onFocus={handleOpen}
        onMouseEnter={handleOpen}
        onMouseLeave={handleClose}
        open={open}
      >
        {actions.map(action => (
          <SpeedDialAction
            key={action.name}
            icon={action.icon}
            tooltipTitle={action.name}
            tooltipOpen
            onClick={handleClick}
          />
        ))}
      </SpeedDial>
    </div>
  );
}
import clsx from 'clsx';
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import FormControlLabel from '@material-ui/core/FormControlLabel';
import FormLabel from '@material-ui/core/FormLabel';
import Radio from '@material-ui/core/Radio';
import RadioGroup from '@material-ui/core/RadioGroup';
import Switch from '@material-ui/core/Switch';
import { capitalize } from '@material-ui/core/utils';
import SpeedDial from '@material-ui/lab/SpeedDial';
import SpeedDialIcon from '@material-ui/lab/SpeedDialIcon';
import SpeedDialAction from '@material-ui/lab/SpeedDialAction';
import FileCopyIcon from '@material-ui/icons/FileCopyOutlined';
import SaveIcon from '@material-ui/icons/Save';
import PrintIcon from '@material-ui/icons/Print';
import ShareIcon from '@material-ui/icons/Share';
import DeleteIcon from '@material-ui/icons/Delete';

const useStyles = makeStyles(theme => ({
  root: {
    width: '100%',
  },
  controls: {
    margin: theme.spacing(3),
  },
  exampleWrapper: {
    position: 'relative',
    height: 380,
  },
  radioGroup: {
    margin: theme.spacing(1, 0),
  },
  speedDial: {
    position: 'absolute',
    '&$directionUp, &$directionLeft': {
      bottom: theme.spacing(2),
      right: theme.spacing(3),
    },
    '&$directionDown, &$directionRight': {
      top: theme.spacing(2),
      left: theme.spacing(3),
    },
  },
  directionUp: {},
  directionRight: {},
  directionDown: {},
  directionLeft: {},
}));

const actions = [
  { icon: <FileCopyIcon />, name: 'Copy' },
  { icon: <SaveIcon />, name: 'Save' },
  { icon: <PrintIcon />, name: 'Print' },
  { icon: <ShareIcon />, name: 'Share' },
  { icon: <DeleteIcon />, name: 'Delete' },
];

export default function SpeedDials() {
  const classes = useStyles();
  const [direction, setDirection] = React.useState('up');
  const [open, setOpen] = React.useState(false);
  const [hidden, setHidden] = React.useState(false);

  const handleClick = () => {
    setOpen(prevOpen => !prevOpen);
  };

  const handleDirectionChange = event => {
    setDirection(event.target.value);
  };

  const handleHiddenChange = (event, newHidden) => {
    setHidden(newHidden);
    setOpen(newHidden ? false : open);
  };

  const handleClose = () => {
    setOpen(false);
  };

  const handleOpen = () => {
    setOpen(true);
  };

  const speedDialClassName = clsx(classes.speedDial, classes[`direction${capitalize(direction)}`]);

  return (
    <div className={classes.root}>
      <div className={classes.controls}>
        <FormControlLabel
          control={
            <Switch checked={hidden} onChange={handleHiddenChange} value="hidden" color="primary" />
          }
          label="Hidden"
        />
        <FormLabel component="legend">Direction</FormLabel>
        <RadioGroup
          aria-label="direction"
          name="direction"
          className={classes.radioGroup}
          value={direction}
          onChange={handleDirectionChange}
          row
        >
          <FormControlLabel value="up" control={<Radio />} label="Up" />
          <FormControlLabel value="right" control={<Radio />} label="Right" />
          <FormControlLabel value="down" control={<Radio />} label="Down" />
          <FormControlLabel value="left" control={<Radio />} label="Left" />
        </RadioGroup>
      </div>
      <div className={classes.exampleWrapper}>
        <SpeedDial
          ariaLabel="SpeedDial example"
          className={speedDialClassName}
          hidden={hidden}
          icon={<SpeedDialIcon />}
          onBlur={handleClose}
          onClick={handleClick}
          onClose={handleClose}
          onFocus={handleOpen}
          onMouseEnter={handleOpen}
          onMouseLeave={handleClose}
          open={open}
          direction={direction}
        >
          {actions.map(action => (
            <SpeedDialAction
              key={action.name}
              icon={action.icon}
              tooltipTitle={action.name}
              onClick={handleClick}
            />
          ))}
        </SpeedDial>
      </div>
    </div>
  );
}
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:15:    backgroundColor: theme.palette.common.white,
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:17:      backgroundColor: emphasize(theme.palette.common.white, 0.15),
2c1b0b01b [misc] Batch small changes (#17316)
6159993a1 [Slider] Fix label contrast color (#16350)
b62015a61 [docs] Prepare Google & Algolia i18n search + v3/v4 search (#14806)
08fca2e45 [NativeSelect] Fix option background for dark theme (#14340)
01dce6d06 [core] Sanitize the benchmark (#14012)
02671c05c @material-ui/system (#13632)
263b428f2 [ToggleButtons]: Add toggle buttons (#10144)
3e4854b39 [core] Move to the packages structure (#11033)

~~~

**Assistant**

~~~
The demos don't set any colours, so the component is the only cause. Next I'll add the tests before changing the source: dark, light (unchanged) and a custom paper colour.
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "  describe('prop: onClick', () => {",
 "new": "  describe('theme', () => {\n    const getButtonStyle = theme => {\n      const wrapper = mount(\n        <ThemeProvider theme={theme}>\n          <SpeedDialAction {...defaultProps} open />\n        </ThemeProvider>,\n      );\n      return window.getComputedStyle(wrapper.find('button').getDOMNode());\n    };\n\n    it('should have a dark background with a light icon when the palette type is dark', () => {\n      const theme = createMuiTheme({ palette: { type: 'dark' } });\n      const style = getButtonStyle(theme);\n      // theme.palette.background.paper, #424242\n      assert.strictEqual(style.backgroundColor, 'rgb(66, 66, 66)');\n      assert.strictEqual(style.color.replace(/\\s/g, ''), 'rgba(255,255,255,0.7)');\n    });\n\n    it('should lighten the dark background on hover', () => {\n      const theme = createMuiTheme({ palette: { type: 'dark' } });\n      assert.strictEqual(\n        styles(theme).button['&:hover'].backgroundColor,\n        lighten(theme.palette.background.paper, 0.15),\n      );\n    });\n\n    it('should keep a white background when the palette type is light', () => {\n      const theme = createMuiTheme();\n      assert.strictEqual(getButtonStyle(theme).backgroundColor, 'rgb(255, 255, 255)');\n      assert.strictEqual(\n        styles(theme).button['&:hover'].backgroundColor,\n        darken(theme.palette.common.white, 0.15),\n      );\n    });\n\n    it('should follow a custom paper color', () => {\n      const theme = createMuiTheme({\n        palette: { type: 'dark', background: { paper: '#102030' } },\n      });\n      assert.strictEqual(getButtonStyle(theme).backgroundColor, 'rgb(16, 32, 48)');\n      assert.strictEqual(\n        styles(theme).button['&:hover'].backgroundColor,\n        lighten('#102030', 0.15),\n      );\n    });\n  });\n\n  describe('prop: onClick', () => {"
}
~~~

**Result 6**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "import Icon from '@material-ui/core/Icon';\nimport Tooltip from '@material-ui/core/Tooltip';\nimport Fab from '@material-ui/core/Fab';\nimport SpeedDialAction from './SpeedDialAction';",
 "new": "import { createMuiTheme, darken, lighten } from '@material-ui/core/styles';\nimport { ThemeProvider } from '@material-ui/styles';\nimport Icon from '@material-ui/core/Icon';\nimport Tooltip from '@material-ui/core/Tooltip';\nimport Fab from '@material-ui/core/Fab';\nimport SpeedDialAction, { styles } from './SpeedDialAction';"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
NODE_ENV=test npx mocha packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js 2>&1 | tail -70
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 182.4s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․!!!!․

  8 passing (1s)
  4 failing

  1) <SpeedDialAction />
       theme
         should have a dark background with a light icon when the palette type is dark:

      AssertionError: expected 'transparent' to equal 'rgb(66, 66, 66)'
      + expected - actual

      -transparent
      +rgb(66, 66, 66)

      at Context.strictEqual (packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:95:14)
      at processImmediate (node:internal/timers:466:21)

  2) <SpeedDialAction />
       theme
         should lighten the dark background on hover:

      AssertionError: expected 'rgb(216, 216, 216)' to equal 'rgb(94, 94, 94)'
      + expected - actual

      -rgb(216, 216, 216)
      +rgb(94, 94, 94)

      at Context.strictEqual (packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:101:14)
      at processImmediate (node:internal/timers:466:21)

  3) <SpeedDialAction />
       theme
         should keep a white background when the palette type is light:

      AssertionError: expected 'transparent' to equal 'rgb(255, 255, 255)'
      + expected - actual

      -transparent
      +rgb(255, 255, 255)

      at Context.strictEqual (packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:109:14)
      at processImmediate (node:internal/timers:466:21)

  4) <SpeedDialAction />
       theme
         should follow a custom paper color:

      AssertionError: expected 'transparent' to equal 'rgb(16, 32, 48)'
      + expected - actual

      -transparent
      +rgb(16, 32, 48)

      at Context.strictEqual (packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:120:14)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
Cases 2 and 4 fail for the issue's reason, and the transparent values come from the test setup rather than the theme. I'm checking the generated styles directly, since jsdom seems to let ButtonBase's base style win.


~~~

#### 9. bash

~~~
grep -n "describe('theme'" -A48 packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js
~~~

**Result 9**

~~~
exit code 0, 0.5s
81:  describe('theme', () => {
82-    const getButtonStyle = theme => {
83-      const wrapper = mount(
84-        <ThemeProvider theme={theme}>
85-          <SpeedDialAction {...defaultProps} open />
86-        </ThemeProvider>,
87-      );
88-      return window.getComputedStyle(wrapper.find('button').getDOMNode());
89-    };
90-
91-    it('should have a dark background with a light icon when the palette type is dark', () => {
92-      const theme = createMuiTheme({ palette: { type: 'dark' } });
93-      const style = getButtonStyle(theme);
94-      // theme.palette.background.paper, #424242
95-      assert.strictEqual(style.backgroundColor, 'rgb(66, 66, 66)');
96-      assert.strictEqual(style.color.replace(/\s/g, ''), 'rgba(255,255,255,0.7)');
97-    });
98-
99-    it('should lighten the dark background on hover', () => {
100-      const theme = createMuiTheme({ palette: { type: 'dark' } });
101-      assert.strictEqual(
102-        styles(theme).button['&:hover'].backgroundColor,
103-        lighten(theme.palette.background.paper, 0.15),
104-      );
105-    });
106-
107-    it('should keep a white background when the palette type is light', () => {
108-      const theme = createMuiTheme();
109-      assert.strictEqual(getButtonStyle(theme).backgroundColor, 'rgb(255, 255, 255)');
110-      assert.strictEqual(
111-        styles(theme).button['&:hover'].backgroundColor,
112-        darken(theme.palette.common.white, 0.15),
113-      );
114-    });
115-
116-    it('should follow a custom paper color', () => {
117-      const theme = createMuiTheme({
118-        palette: { type: 'dark', background: { paper: '#102030' } },
119-      });
120-      assert.strictEqual(getButtonStyle(theme).backgroundColor, 'rgb(16, 32, 48)');
121-      assert.strictEqual(
122-        styles(theme).button['&:hover'].backgroundColor,
123-        lighten('#102030', 0.15),
124-      );
125-    });
126-  });
127-
128-  describe('prop: onClick', () => {
129-    it('should be called when a click is triggered', () => {

~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "    const getButtonStyle = theme => {\n      const wrapper = mount(\n        <ThemeProvider theme={theme}>\n          <SpeedDialAction {...defaultProps} open />\n        </ThemeProvider>,\n      );\n      return window.getComputedStyle(wrapper.find('button').getDOMNode());\n    };\n",
 "new": "    // jsdom doesn't respect the order of the style sheets, look at the styles directly.\n    const getButtonStyle = theme => styles(theme).button;\n"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "      const style = getButtonStyle(theme);\n      // theme.palette.background.paper, #424242\n      assert.strictEqual(style.backgroundColor, 'rgb(66, 66, 66)');\n      assert.strictEqual(style.color.replace(/\\s/g, ''), 'rgba(255,255,255,0.7)');",
 "new": "      const style = getButtonStyle(theme);\n      assert.strictEqual(style.backgroundColor, theme.palette.background.paper);\n      assert.strictEqual(style.color, theme.palette.text.secondary);"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "'rgb(255, 255, 255)');",
 "new": "theme.palette.common.white);"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "'rgb(16, 32, 48)');\n      assert.strictEqual(\n        styles(theme).button['&:hover'].backgroundColor,\n        lighten('#102030', 0.15),\n      );",
 "new": "'#102030');\n      assert.strictEqual(\n        getButtonStyle(theme)['&:hover'].backgroundColor,\n        lighten('#102030', 0.15),\n      );"
}
~~~

**Result 13**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "styles(theme).button['&:hover']",
 "new": "getButtonStyle(theme)['&:hover']",
 "replace_all": true
}
~~~

**Result 14**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js",
 "old": "import { ThemeProvider } from '@material-ui/styles';\n",
 "new": ""
}
~~~

**Result 15**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js 2>&1 | grep -v \"^ *at \"\ncat > /tmp/order.js <<'E'\nconst {JSDOM}=require('/testbed/node_modules/jsdom');const d=new JSDOM('<head></head><button class=\"a b\">').window;\nconst add=(css,before)=>{const s=d.document.createElement('style');s.textContent=css;d.document.head.insertBefore(s,before||null);return s};\nconst late=add('.a{background-color:red}');add('.b{background-color:blue}',late);\nconsole.log('spec says red, jsdom says',d.getComputedStyle(d.document.querySelector('button')).backgroundColor);\nE\nnode /tmp/order.js",
 "timeout_s": 120
}
~~~

**Result 16**

~~~
exit code 0, 19.1s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․!!․!․

  9 passing (2s)
  3 failing

  1) <SpeedDialAction />
       theme
         should have a dark background with a light icon when the palette type is dark:

      AssertionError: expected '#fff' to equal '#424242'
      + expected - actual

      -#fff
      +#424242


  2) <SpeedDialAction />
       theme
         should lighten the dark background on hover:

      AssertionError: expected 'rgb(216, 216, 216)' to equal 'rgb(94, 94, 94)'
      + expected - actual

      -rgb(216, 216, 216)
      +rgb(94, 94, 94)


  3) <SpeedDialAction />
       theme
         should follow a custom paper color:

      AssertionError: expected '#fff' to equal '#102030'
      + expected - actual

      -#fff
      +#102030




spec says red, jsdom says blue

~~~

**Assistant**

~~~
That confirms the jsdom ordering quirk. The three remaining failures are the issue itself, and the light theme case passes. Now the fix.
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js",
 "old": "    backgroundColor: theme.palette.common.white,\n    '&:hover': {\n      backgroundColor: emphasize(theme.palette.common.white, 0.15),",
 "new": "    backgroundColor: theme.palette.background.paper,\n    '&:hover': {\n      backgroundColor: emphasize(theme.palette.background.paper, 0.15),"
}
~~~

**Result 17**

~~~
Edited packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/SpeedDial*/*.test.js' 2>&1 | tail -30; npx eslint packages/material-ui-lab/src/SpeedDialAction; npx prettier --check packages/material-ui-lab/src/SpeedDialAction/*.js; git diff packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js",
 "timeout_s": 180
}
~~~

**Result 18**

~~~
exit code 0, 39.6s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  40 passing (12s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js b/packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js
index dbcbebb7a..e9ebb7d28 100644
--- a/packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js
+++ b/packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js
@@ -12,9 +12,9 @@ export const styles = theme => ({
   button: {
     margin: 8,
     color: theme.palette.text.secondary,
-    backgroundColor: theme.palette.common.white,
+    backgroundColor: theme.palette.background.paper,
     '&:hover': {
-      backgroundColor: emphasize(theme.palette.common.white, 0.15),
+      backgroundColor: emphasize(theme.palette.background.paper, 0.15),
     },
     transition: `${theme.transitions.create('transform', {
       duration: theme.transitions.duration.shorter,

~~~

**Assistant**

~~~
`SpeedDialAction` buttons now have a dark background on dark themes, so the light icons are easy to see. All SpeedDial test files pass, and so do ESLint and Prettier. I didn't look at the demo in a browser.

**Cause:** the button's background was fixed to white, while the icon colour followed the theme. On a dark theme that put a near-white icon on a white button.

**Fix** (`packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js`): the background and its hover shade now come from `theme.palette.background.paper`.
- **Dark theme:** the button is `#424242` and gets lighter on hover.
- **Default light theme:** nothing changes, because the paper colour there is already white.
- **Custom paper colour:** the buttons now follow it, including on light themes, where they used to stay white.

No props, class names or types changed, so the `.d.ts` file and API docs stay as they are, and I didn't run a type-check.

**Tests:** I added cases to `SpeedDialAction.test.js` for the dark theme, its hover colour, the unchanged light theme and a custom paper colour. The three dark-palette cases failed before the fix. They check the generated styles rather than the rendered colours, because this jsdom version applies stylesheets in the wrong order.
~~~

Session completed.
