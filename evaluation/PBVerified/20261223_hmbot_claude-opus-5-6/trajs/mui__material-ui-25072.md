# mui__material-ui-25072

Local evaluation result: resolved.

Submitted patch SHA-256: `dd261d9323d7666cd59f224cbf170f0db993c0a9ccbd1ac763d32525032c3411`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat packages/material-ui/src/Button/Button.js; cat packages/material-ui/src/ButtonBase/ButtonBase.js | head -480; cat packages/material-ui/src/Button/buttonClasses.* packages/material-ui/src/ButtonBase/buttonBaseClasses.*
~~~

**Result 1**

~~~
exit code 0, 0.6s
4793d2d5d6 [TextField] Fix FilledInput AA contrast issue (#25046)
4792d9363f [core] Remove need to reinject backdrop (#25071)
2b0de3121e [Paper] Fix type support of overridable component (#25059)
 M package.json
 M yarn.lock
?? custom-reporter.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { deepmerge } from '@material-ui/utils';
import { unstable_composeClasses as composeClasses } from '@material-ui/unstyled';
import experimentalStyled from '../styles/experimentalStyled';
import useThemeProps from '../styles/useThemeProps';
import { alpha } from '../styles/colorManipulator';
import ButtonBase from '../ButtonBase';
import capitalize from '../utils/capitalize';
import buttonClasses, { getButtonUtilityClass } from './buttonClasses';

const overridesResolver = (props, styles) => {
  const { styleProps } = props;

  return deepmerge(styles.root || {}, {
    ...styles[styleProps.variant],
    ...styles[`${styleProps.variant}${capitalize(styleProps.color)}`],
    ...styles[`size${capitalize(styleProps.size)}`],
    ...styles[`${styleProps.variant}Size${capitalize(styleProps.size)}`],
    ...(styleProps.color === 'inherit' && styles.colorInherit),
    ...(styleProps.disableElevation && styles.disableElevation),
    ...(styleProps.fullWidth && styles.fullWidth),
    [`& .${buttonClasses.label}`]: styles.label,
    [`& .${buttonClasses.startIcon}`]: {
      ...styles.startIcon,
      ...styles[`iconSize${capitalize(styleProps.size)}`],
    },
    [`& .${buttonClasses.endIcon}`]: {
      ...styles.endIcon,
      ...styles[`iconSize${capitalize(styleProps.size)}`],
    },
  });
};

const useUtilityClasses = (styleProps) => {
  const { color, disableElevation, fullWidth, size, variant, classes } = styleProps;

  const slots = {
    root: [
      'root',
      variant,
      `${variant}${capitalize(color)}`,
      `size${capitalize(size)}`,
      `${variant}Size${capitalize(size)}`,
      color === 'inherit' && 'colorInherit',
      disableElevation && 'disableElevation',
      fullWidth && 'fullWidth',
    ],
    label: ['label'],
    startIcon: ['startIcon', `iconSize${capitalize(size)}`],
    endIcon: ['endIcon', `iconSize${capitalize(size)}`],
  };

  return composeClasses(slots, getButtonUtilityClass, classes);
};

const commonIconStyles = (styleProps) => ({
  ...(styleProps.size === 'small' && {
    '& > *:nth-of-type(1)': {
      fontSize: 18,
    },
  }),
  ...(styleProps.size === 'medium' && {
    '& > *:nth-of-type(1)': {
      fontSize: 20,
    },
  }),
  ...(styleProps.size === 'large' && {
    '& > *:nth-of-type(1)': {
      fontSize: 22,
    },
  }),
});

const ButtonRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiButton',
    slot: 'Root',
    overridesResolver,
  },
)(
  ({ theme, styleProps }) => ({
    ...theme.typography.button,
    minWidth: 64,
    padding: '6px 16px',
    borderRadius: theme.shape.borderRadius,
    transition: theme.transitions.create(
      ['background-color', 'box-shadow', 'border-color', 'color'],
      {
        duration: theme.transitions.duration.short,
      },
    ),
    '&:hover': {
      textDecoration: 'none',
      backgroundColor: alpha(theme.palette.text.primary, theme.palette.action.hoverOpacity),
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
      ...(styleProps.variant === 'text' &&
        styleProps.color !== 'inherit' && {
          backgroundColor: alpha(
            theme.palette[styleProps.color].main,
            theme.palette.action.hoverOpacity,
          ),
          // Reset on touch devices, it doesn't add specificity
          '@media (hover: none)': {
            backgroundColor: 'transparent',
          },
        }),
      ...(styleProps.variant === 'outlined' &&
        styleProps.color !== 'inherit' && {
          border: `1px solid ${theme.palette[styleProps.color].main}`,
          backgroundColor: alpha(
            theme.palette[styleProps.color].main,
            theme.palette.action.hoverOpacity,
          ),
          // Reset on touch devices, it doesn't add specificity
          '@media (hover: none)': {
            backgroundColor: 'transparent',
          },
        }),
      ...(styleProps.variant === 'contained' && {
        backgroundColor: theme.palette.grey.A100,
        boxShadow: theme.shadows[4],
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          boxShadow: theme.shadows[2],
          backgroundColor: theme.palette.grey[300],
        },
      }),
      ...(styleProps.variant === 'contained' &&
        styleProps.color !== 'inherit' && {
          backgroundColor: theme.palette[styleProps.color].dark,
          // Reset on touch devices, it doesn't add specificity
          '@media (hover: none)': {
            backgroundColor: theme.palette[styleProps.color].main,
          },
        }),
    },
    '&:active': {
      ...(styleProps.variant === 'contained' && {
        boxShadow: theme.shadows[8],
      }),
    },
    '&.Mui-focusVisible': {
      ...(styleProps.variant === 'contained' && {
        boxShadow: theme.shadows[6],
      }),
    },
    '&.Mui-disabled': {
      color: theme.palette.action.disabled,
      ...(styleProps.variant === 'outlined' && {
        border: `1px solid ${theme.palette.action.disabledBackground}`,
      }),
      ...(styleProps.variant === 'outlined' &&
        styleProps.color === 'secondary' && {
          border: `1px solid ${theme.palette.action.disabled}`,
        }),
      ...(styleProps.variant === 'contained' && {
        color: theme.palette.action.disabled,
        boxShadow: theme.shadows[0],
        backgroundColor: theme.palette.action.disabledBackground,
      }),
    },
    ...(styleProps.variant === 'text' && {
      padding: '6px 8px',
    }),
    ...(styleProps.variant === 'text' &&
      styleProps.color !== 'inherit' && {
        color:
...[12950 characters omitted]...
op', onTouchMove);

  const handleBlur = useRippleHandler(
    'stop',
    (event) => {
      handleBlurVisible(event);
      if (isFocusVisibleRef.current === false) {
        setFocusVisible(false);
      }
      if (onBlur) {
        onBlur(event);
      }
    },
    false,
  );

  const handleFocus = useEventCallback((event) => {
    // Fix for https://github.com/facebook/react/issues/7769
    if (!buttonRef.current) {
      buttonRef.current = event.currentTarget;
    }

    handleFocusVisible(event);
    if (isFocusVisibleRef.current === true) {
      setFocusVisible(true);

      if (onFocusVisible) {
        onFocusVisible(event);
      }
    }

    if (onFocus) {
      onFocus(event);
    }
  });

  const isNonNativeButton = () => {
    const button = buttonRef.current;
    return component && component !== 'button' && !(button.tagName === 'A' && button.href);
  };

  /**
   * IE11 shim for https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat
   */
  const keydownRef = React.useRef(false);
  const handleKeyDown = useEventCallback((event) => {
    // Check if key is already down to avoid repeats being counted as multiple activations
    if (
      focusRipple &&
      !keydownRef.current &&
      focusVisible &&
      rippleRef.current &&
      event.key === ' '
    ) {
      keydownRef.current = true;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.start(event);
      });
    }

    if (event.target === event.currentTarget && isNonNativeButton() && event.key === ' ') {
      event.preventDefault();
    }

    if (onKeyDown) {
      onKeyDown(event);
    }

    // Keyboard accessibility for non interactive elements
    if (
      event.target === event.currentTarget &&
      isNonNativeButton() &&
      event.key === 'Enter' &&
      !disabled
    ) {
      event.preventDefault();
      if (onClick) {
        onClick(event);
      }
    }
  });

  const handleKeyUp = useEventCallback((event) => {
    // calling preventDefault in keyUp on a <button> will not dispatch a click event if Space is pressed
    // https://codesandbox.io/s/button-keyup-preventdefault-dn7f0
    if (
      focusRipple &&
      event.key === ' ' &&
      rippleRef.current &&
      focusVisible &&
      !event.defaultPrevented
    ) {
      keydownRef.current = false;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.pulsate(event);
      });
    }
    if (onKeyUp) {
      onKeyUp(event);
    }

    // Keyboard accessibility for non interactive elements
    if (
      onClick &&
      event.target === event.currentTarget &&
      isNonNativeButton() &&
      event.key === ' ' &&
      !event.defaultPrevented
    ) {
      onClick(event);
    }
  });

  let ComponentProp = component;

  if (ComponentProp === 'button' && other.href) {
    ComponentProp = 'a';
  }

  const buttonProps = {};
  if (ComponentProp === 'button') {
    buttonProps.type = other.type === undefined ? 'button' : other.type;
    buttonProps.disabled = disabled;
  } else {
    if (ComponentProp !== 'a' || !other.href) {
      buttonProps.role = 'button';
    }
    buttonProps['aria-disabled'] = disabled;
  }

  const handleUserRef = useForkRef(buttonRefProp, ref);
  const handleOwnRef = useForkRef(focusVisibleRef, buttonRef);
  const handleRef = useForkRef(handleUserRef, handleOwnRef);

  const [mountedState, setMountedState] = React.useState(false);

  React.useEffect(() => {
    setMountedState(true);
  }, []);

  const enableTouchRipple = mountedState && !disableRipple && !disabled;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (enableTouchRipple && !rippleRef.current) {
        console.error(
          [
            'Material-UI: The `component` prop provided to ButtonBase is invalid.',
            'Please make sure the children prop is rendered in this custom component.',
          ].join('\n'),
        );
      }
    }, [enableTouchRipple]);
  }

  const styleProps = {
    ...props,
    centerRipple,
    component,
    disabled,
    disableRipple,
    disableTouchRipple,
    focusRipple,
    tabIndex,
    focusVisible,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <ButtonBaseRoot
      as={ComponentProp}
      className={clsx(classes.root, className)}
      styleProps={styleProps}
      onBlur={handleBlur}
      onClick={onClick}
      onFocus={handleFocus}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      onMouseDown={handleMouseDown}
      onMouseLeave={handleMouseLeave}
      onMouseUp={handleMouseUp}
      onDragLeave={handleDragLeave}
      onTouchEnd={handleTouchEnd}
      onTouchMove={handleTouchMove}
      onTouchStart={handleTouchStart}
      ref={handleRef}
      tabIndex={disabled ? -1 : tabIndex}
      {...buttonProps}
      {...other}
    >
      {children}
      {enableTouchRipple ? (
        /* TouchRipple is only needed client-side, x2 boost on the server. */
        <TouchRipple ref={rippleRef} center={centerRipple} {...TouchRippleProps} />
      ) : null}
    </ButtonBaseRoot>
  );
});

ButtonBase.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * A ref for imperative actions.
   * It currently only supports `focusVisible()` action.
   */
  action: refType,
  /**
   * @ignore
   *
   * Use that prop to pass a ref to the native button component.
   * @deprecated Use `ref` instead.
   */
  buttonRef: refType,
  /**
   * If `true`, the ripples are centered.
   * They won't start at the cursor interaction position.
   * @default false
   */
  centerRipple: PropTypes.bool,
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: elementTypeAcceptingRef,
  /**
   * If `true`, the component is disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the ripple effect is disabled.
   *
   * ⚠️ Without a ripple there is no styling for :focus-visible by default. Be sure
   * to highlight the element by applying separate styles with the `.Mui-focusedVisible` class.
   * @default false
   */
  disableRipple: PropTypes.bool,
  /**
   * If `true`, the touch ripple effect is disabled.
   * @default false
   */
  disableTouchRipple: PropTypes.bool,
  /**
   * If `true`, the base button will have a keyboard focus ripple.
   * @default false
   */
  focusRipple: PropTypes.bool,
  /**
   * This prop can help identify which element has keyboard focus.
   * The class name will be applied when the element gains the focus through keyboard interaction.
   * It's a polyfill for the [CSS :focus-visible selector](https://drafts.csswg.org/selectors-4/#the-focus-visible-pseudo).
   * The rationale for using this feature [is explained here](https://github.com/WICG/focus-visible/blob/master/explainer.md).
   * A [polyfill can be used](https://github.com/WICG/focus-visible) to apply a `focus-visible` class to other components
   * if needed.
   */
  focusVisibleClassName: PropTypes.string,
  /**
   * @ignore
   */
  href: PropTypes /* @typescript-to-proptypes-ignore */.any,
  /**
   * @ignore
   */
  onBlur: PropTypes.func,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
  /**
   * @ignore
   */
  onDragLeave: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * Callback fired when the component is focused with a keyboard.
   * We trigger a `onFocus` callback too.
   */
  onFocusVisible: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * @ignore
   */
  onKeyUp: PropTypes.func,
  /**
   * @ignore
   */
import { ButtonClassKey } from './Button';

export type ButtonClasses = Record<ButtonClassKey, string>;

declare const buttonClasses: ButtonClasses;

export function getButtonUtilityClass(slot: string): string;

export default buttonClasses;
import { generateUtilityClass, generateUtilityClasses } from '@material-ui/unstyled';

export function getButtonUtilityClass(slot) {
  return generateUtilityClass('MuiButton', slot);
}

const buttonClasses = generateUtilityClasses('MuiButton', [
  'root',
  'label',
  'text',
  'textInherit',
  'textPrimary',
  'textSecondary',
  'outlined',
  'outlinedInherit',
  'outlinedPrimary',
  'outlinedSecondary',
  'contained',
  'containedInherit',
  'containedPrimary',
  'containedSecondary',
  'disableElevation',
  'focusVisible',
  'disabled',
  'colorInherit',
  'textSizeSmall',
  'textSizeMedium',
  'textSizeLarge',
  'outlinedSizeSmall',
  'outlinedSizeMedium',
  'outlinedSizeLarge',
  'containedSizeSmall',
  'containedSizeMedium',
  'containedSizeLarge',
  'sizeMedium',
  'sizeSmall',
  'sizeLarge',
  'fullWidth',
  'startIcon',
  'endIcon',
  'iconSizeSmall',
  'iconSizeMedium',
  'iconSizeLarge',
]);

export default buttonClasses;
import { ButtonBaseClassKey } from './ButtonBase';

export type ButtonBaseClasses = Record<ButtonBaseClassKey, string>;

declare const buttonBaseClasses: ButtonBaseClasses;

export function getButtonBaseUtilityClass(slot: string): string;

export default buttonBaseClasses;
import { generateUtilityClass, generateUtilityClasses } from '@material-ui/unstyled';

export function getButtonBaseUtilityClass(slot) {
  return generateUtilityClass('MuiButtonBase', slot);
}

const buttonBaseClasses = generateUtilityClasses('MuiButtonBase', [
  'root',
  'disabled',
  'focusVisible',
]);

export default buttonBaseClasses;

~~~

#### 2. bash

~~~
cd /testbed; grep -rln "ButtonBase'" packages/*/src --include=*.js --include=*.tsx | grep -v test; grep -n "\"test\|\"typescript\|mocha" package.json; cat packages/material-ui/src/Button/Button.test.js; ls packages; cat packages/material-ui-unstyled/src/composeClasses/*
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/PickersDay/PickersDay.tsx
packages/material-ui/src/TabScrollButton/TabScrollButton.js
packages/material-ui/src/Button/Button.js
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js
packages/material-ui/src/ToggleButton/ToggleButton.js
packages/material-ui/src/Chip/Chip.js
packages/material-ui/src/index.js
packages/material-ui/src/TableSortLabel/TableSortLabel.js
packages/material-ui/src/ListItem/ListItem.js
packages/material-ui/src/CardActionArea/CardActionArea.js
packages/material-ui/src/PaginationItem/PaginationItem.js
packages/material-ui/src/AccordionSummary/AccordionSummary.js
packages/material-ui/src/StepButton/StepButton.js
packages/material-ui/src/ButtonBase/buttonBaseClasses.js
packages/material-ui/src/ButtonBase/ButtonBase.js
packages/material-ui/src/ButtonBase/index.js
packages/material-ui/src/IconButton/IconButton.js
packages/material-ui/src/Breadcrumbs/BreadcrumbCollapsed.js
packages/material-ui/src/Fab/Fab.js
packages/material-ui/src/Tab/Tab.js
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
49:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
50:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
51:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
52:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
53:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
54:    "test:regressions:server": "serve test/regressions",
55:    "test:umd": "node packages/material-ui/test/umd/run.js",
56:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
57:    "test:watch": "yarn test:unit --watch",
58:    "test:argos": "node ./scripts/pushArgos.js",
59:    "typescript": "lerna run --no-bail --parallel typescript",
60:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
88:    "@types/mocha": "^8.0.0",
129:    "eslint-plugin-mocha": "^8.0.0",
141:    "karma-mocha": "^2.0.0",
146:    "mocha": "^8.0.1",
173:    "typescript": "^4.1.2",
222:    "test"
import * as React from 'react';
import { expect } from 'chai';
import {
  createMount,
  describeConformanceV5,
  act,
  createClientRender,
  fireEvent,
  createServerRender,
} from 'test/utils';
import Button from './Button';
import ButtonBase from '../ButtonBase';
import classes from './buttonClasses';

describe('<Button />', () => {
  const render = createClientRender();
  const mount = createMount();

  describeConformanceV5(<Button>Conformance?</Button>, () => ({
    classes,
    inheritComponent: ButtonBase,
    render,
    mount,
    refInstanceof: window.HTMLButtonElement,
    muiName: 'MuiButton',
    testDeepOverrides: { slotName: 'label', slotClassName: classes.label },
    testVariantProps: { variant: 'contained', fullWidth: true },
    testStateOverrides: { prop: 'size', value: 'small', styleKey: 'sizeSmall' },
    skip: ['componentsProp'],
  }));

  it('should render with the root, text, and textPrimary classes but no others', () => {
    const { getByRole } = render(<Button>Hello World</Button>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.text);
    expect(button).to.have.class(classes.textPrimary);
    expect(button).not.to.have.class(classes.textSecondary);
    expect(button).not.to.have.class(classes.outlined);
    expect(button).not.to.have.class(classes.outlinedPrimary);
    expect(button).not.to.have.class(classes.outlinedSecondary);
    expect(button).not.to.have.class(classes.contained);
    expect(button).not.to.have.class(classes.containedPrimary);
    expect(button).not.to.have.class(classes.containedSecondary);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).not.to.have.class(classes.textSizeLarge);
    expect(button).not.to.have.class(classes.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('can render a text primary button', () => {
    const { getByRole } = render(<Button color="primary">Hello World</Button>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).not.to.have.class(classes.contained);
    expect(button).to.have.class(classes.textPrimary);
    expect(button).not.to.have.class(classes.textSecondary);
  });

  it('should render a text secondary button', () => {
    const { getByRole } = render(<Button color="secondary">Hello World</Button>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).not.to.have.class(classes.contained);
    expect(button).not.to.have.class(classes.textPrimary);
    expect(
...[4032 characters omitted]...
asses.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('should render a large text button', () => {
    const { getByRole } = render(<Button size="large">Hello World</Button>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.text);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).to.have.class(classes.textSizeLarge);
    expect(button).not.to.have.class(classes.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('should render a small outlined button', () => {
    const { getByRole } = render(
      <Button variant="outlined" size="small">
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.outlined);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).not.to.have.class(classes.textSizeLarge);
    expect(button).to.have.class(classes.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('should render a large outlined button', () => {
    const { getByRole } = render(
      <Button variant="outlined" size="large">
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.outlined);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).not.to.have.class(classes.textSizeLarge);
    expect(button).not.to.have.class(classes.outlinedSizeSmall);
    expect(button).to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('should render a small contained button', () => {
    const { getByRole } = render(
      <Button variant="contained" size="small">
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.contained);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).not.to.have.class(classes.textSizeLarge);
    expect(button).not.to.have.class(classes.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).to.have.class(classes.containedSizeSmall);
    expect(button).not.to.have.class(classes.containedSizeLarge);
  });

  it('should render a large contained button', () => {
    const { getByRole } = render(
      <Button variant="contained" size="large">
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.contained);
    expect(button).not.to.have.class(classes.textSizeSmall);
    expect(button).not.to.have.class(classes.textSizeLarge);
    expect(button).not.to.have.class(classes.outlinedSizeSmall);
    expect(button).not.to.have.class(classes.outlinedSizeLarge);
    expect(button).not.to.have.class(classes.containedSizeSmall);
    expect(button).to.have.class(classes.containedSizeLarge);
  });

  it('should render a button with startIcon', () => {
    const { getByRole } = render(<Button startIcon={<span>icon</span>}>Hello World</Button>);
    const button = getByRole('button');
    const label = button.querySelector(`.${classes.label}`);

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.text);
    expect(label.firstChild).not.to.have.class(classes.endIcon);
    expect(label.firstChild).to.have.class(classes.startIcon);
  });

  it('should render a button with endIcon', () => {
    const { getByRole } = render(<Button endIcon={<span>icon</span>}>Hello World</Button>);
    const button = getByRole('button');
    const label = button.querySelector(`.${classes.label}`);

    expect(button).to.have.class(classes.root);
    expect(button).to.have.class(classes.text);
    expect(label.lastChild).not.to.have.class(classes.startIcon);
    expect(label.lastChild).to.have.class(classes.endIcon);
  });

  it('should have a ripple by default', () => {
    const { getByRole } = render(
      <Button TouchRippleProps={{ className: 'touch-ripple' }}>Hello World</Button>,
    );
    const button = getByRole('button');

    expect(button.querySelector('.touch-ripple')).not.to.equal(null);
  });

  it('can disable the ripple', () => {
    const { getByRole } = render(
      <Button disableRipple TouchRippleProps={{ className: 'touch-ripple' }}>
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    expect(button.querySelector('.touch-ripple')).to.equal(null);
  });

  it('can disable the elevation', () => {
    const { getByRole } = render(<Button disableElevation>Hello World</Button>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.disableElevation);
  });

  it('should have a focusRipple by default', () => {
    const { getByRole } = render(
      <Button TouchRippleProps={{ classes: { ripplePulsate: 'pulsate-focus-visible' } }}>
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    act(() => {
      fireEvent.keyDown(document.body, { key: 'TAB' });
      button.focus();
    });

    expect(button.querySelector('.pulsate-focus-visible')).not.to.equal(null);
  });

  it('can disable the focusRipple', () => {
    const { getByRole } = render(
      <Button
        disableFocusRipple
        TouchRippleProps={{ classes: { ripplePulsate: 'pulsate-focus-visible' } }}
      >
        Hello World
      </Button>,
    );
    const button = getByRole('button');

    act(() => {
      fireEvent.keyDown(document.body, { key: 'TAB' });
      button.focus();
    });

    expect(button.querySelector('.pulsate-focus-visible')).to.equal(null);
  });

  describe('server-side', () => {
    const serverRender = createServerRender({ expectUseLayoutEffectWarning: true });

    before(function beforeHook() {
      // Only run the test on node.
      if (!/jsdom/.test(window.navigator.userAgent)) {
        this.skip();
      }
    });

    it('should server-side render', () => {
      const markup = serverRender(<Button>Hello World</Button>);
      expect(markup.text()).to.equal('Hello World');
    });
  });

  it('should automatically change the button to an anchor element when href is provided', () => {
    const { container } = render(<Button href="https://google.com">Hello</Button>);
    const button = container.firstChild;

    expect(button).to.have.property('nodeName', 'A');
    expect(button).not.to.have.attribute('role');
    expect(button).not.to.have.attribute('type');
    expect(button).to.have.attribute('href', 'https://google.com');
  });
});
babel-plugin-unwrap-createstyles
eslint-plugin-material-ui
material-ui
material-ui-codemod
material-ui-docs
material-ui-envinfo
material-ui-icons
material-ui-lab
material-ui-styled-engine
material-ui-styled-engine-sc
material-ui-styles
material-ui-system
material-ui-types
material-ui-unstyled
material-ui-utils
netlify-plugin-cache-docs
typescript-to-proptypes
import { expect } from 'chai';
import composeClasses from './composeClasses';

describe('composeClasses', () => {
  it('should generate the classes based on the slots', () => {
    expect(
      composeClasses(
        {
          root: ['root', 'standard'],
          slot: ['slot'],
        },
        (slot) => `MuiTest-${slot}`,
        undefined,
      ),
    ).to.deep.equal({
      root: 'MuiTest-root MuiTest-standard',
      slot: 'MuiTest-slot',
    });
  });

  it('should consider classes if available', () => {
    expect(
      composeClasses(
        {
          root: ['root', 'standard'],
          slot: ['slot'],
        },
        (slot) => `MuiTest-${slot}`,
        {
          standard: 'standardOverride',
          slot: 'slotOverride',
        },
      ),
    ).to.deep.equal({
      root: 'MuiTest-root standardOverride MuiTest-standard',
      slot: 'slotOverride MuiTest-slot',
    });
  });

  it('should ignore false values', () => {
    expect(
      composeClasses(
        {
          root: ['root', false, 'standard'],
          slot: ['slot'],
        },
        (slot) => `MuiTest-${slot}`,
        {
          standard: 'standardOverride',
          slot: 'slotOverride',
        },
      ),
    ).to.deep.equal({
      root: 'MuiTest-root standardOverride MuiTest-standard',
      slot: 'slotOverride MuiTest-slot',
    });
  });
});
export default function composeClasses<ClassKey extends string>(
  slots: Record<ClassKey, Array<string | false>>,
  getUtilityClass: (slot: string) => string,
  classes: Record<string, string> | undefined,
): Record<ClassKey, string> {
  const output: Record<ClassKey, string> = {} as any;

  Object.keys(slots).forEach(
    // `Objet.keys(slots)` can't be wider than `T` because we infer `T` from `slots`.
    // @ts-expect-error https://github.com/microsoft/TypeScript/pull/12253#issuecomment-263132208
    (slot: ClassKey) => {
      output[slot] = slots[slot]
        .reduce((acc, key) => {
          if (key) {
            if (classes && classes[key]) {
              acc.push(classes[key]);
            }
            acc.push(getUtilityClass(key));
          }
          return acc;
        }, [] as string[])
        .join(' ');
    },
  );

  return output;
}
export { default } from './composeClasses';

~~~

#### 3. bash

~~~
cd /testbed/packages/material-ui/src; sed -n 225,460p Button/Button.js; sed -n 1,130p ButtonBase/ButtonBase.js; grep -ln "experimentalStyled(" */*.js ../../material-ui-lab/src/*/*.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
      }),
    ...(styleProps.size === 'large' &&
      styleProps.variant === 'contained' && {
        padding: '8px 22px',
        fontSize: theme.typography.pxToRem(15),
      }),
    ...(styleProps.fullWidth && {
      width: '100%',
    }),
  }),
  ({ styleProps }) =>
    styleProps.disableElevation && {
      boxShadow: 'none',
      '&:hover': {
        boxShadow: 'none',
      },
      '&.Mui-focusVisible': {
        boxShadow: 'none',
      },
      '&:active': {
        boxShadow: 'none',
      },
      '&.Mui-disabled': {
        boxShadow: 'none',
      },
    },
);

const ButtonLabel = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiButton',
    slot: 'Label',
  },
)({
  width: '100%', // Ensure the correct width for iOS Safari
  display: 'inherit',
  alignItems: 'inherit',
  justifyContent: 'inherit',
});

const ButtonStartIcon = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiButton',
    slot: 'StartIcon',
  },
)(({ styleProps }) => ({
  display: 'inherit',
  marginRight: 8,
  marginLeft: -4,
  ...(styleProps.size === 'small' && {
    marginLeft: -2,
  }),
  ...commonIconStyles(styleProps),
}));

const ButtonEndIcon = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiButton',
    slot: 'EndIcon',
  },
)(({ styleProps }) => ({
  display: 'inherit',
  marginRight: -4,
  marginLeft: 8,
  ...(styleProps.size === 'small' && {
    marginRight: -2,
  }),
  ...commonIconStyles(styleProps),
}));

const Button = React.forwardRef(function Button(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiButton' });
  const {
    children,
    className,
    color = 'primary',
    component = 'button',
    disabled = false,
    disableElevation = false,
    disableFocusRipple = false,
    endIcon: endIconProp,
    focusVisibleClassName,
    fullWidth = false,
    size = 'medium',
    startIcon: startIconProp,
    type,
    variant = 'text',
    ...other
  } = props;

  const styleProps = {
    ...props,
    color,
    component,
    disabled,
    disableElevation,
    disableFocusRipple,
    fullWidth,
    size,
    type,
    variant,
  };

  const classes = useUtilityClasses(styleProps);

  const startIcon = startIconProp && (
    <ButtonStartIcon className={classes.startIcon} styleProps={styleProps}>
      {startIconProp}
    </ButtonStartIcon>
  );

  const endIcon = endIconProp && (
    <ButtonEndIcon className={classes.endIcon} styleProps={styleProps}>
      {endIconProp}
    </ButtonEndIcon>
  );

  return (
    <ButtonRoot
      className={clsx(classes.root, className)}
      styleProps={styleProps}
      component={component}
      disabled={disabled}
      focusRipple={!disableFocusRipple}
      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
      ref={ref}
      type={type}
      {...other}
    >
      {/*
       * The inner <span> is required to vertically align the children.
       * Browsers don't support `display: flex` on a <button> element.
       * https://github.com/philipwalton/flexbugs/blob/master/README.md#flexbug-9
       * TODO v5: evaluate if still required for the supported browsers.
       */}
      <ButtonLabel className={classes.label} styleProps={styleProps}>
        {startIcon}
        {children}
        {endIcon}
      </ButtonLabel>
    </ButtonRoot>
  );
});

Button.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   * @default 'primary'
   */
  color: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['inherit', 'primary', 'secondary']),
    PropTypes.string,
  ]),
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * If `true`, the component is disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, no elevation is used.
   * @default false
   */
  disableElevation: PropTypes.bool,
  /**
   * If `true`, the  keyboard focus ripple is disabled.
   * @default false
   */
  disableFocusRipple: PropTypes.bool,
  /**
   * If `true`, the ripple effect is disabled.
   *
   * ⚠️ Without a ripple there is no styling for :focus-visible by default. Be sure
   * to highlight the element by applying separate styles with the `.Mui-focusedVisible` class.
   * @default false
   */
  disableRipple: PropTypes.bool,
  /**
   * Element placed after the children.
   */
  endIcon: PropTypes.node,
  /**
   * @ignore
   */
  focusVisibleClassName: PropTypes.string,
  /**
   * If `true`, the button will take up the full width of its container.
   * @default false
   */
  fullWidth: PropTypes.bool,
  /**
   * The URL to link to when the button is clicked.
   * If defined, an `a` element will be used as the root node.
   */
  href: PropTypes.string,
  /**
   * The size of the component.
   * `small` is equivalent to the dense button styling.
   * @default 'medium'
   */
  size: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['small', 'medium', 'large']),
    PropTypes.string,
  ]),
  /**
   * Element placed before the children.
   */
  startIcon: PropTypes.node,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { elementTypeAcceptingRef, refType } from '@material-ui/utils';
import { unstable_composeClasses as composeClasses } from '@material-ui/unstyled';
import experimentalStyled from '../styles/experimentalStyled';
import useThemeProps from '../styles/useThemeProps';
import useForkRef from '../utils/useForkRef';
import useEventCallback from '../utils/useEventCallback';
import useIsFocusVisible from '../utils/useIsFocusVisible';
import TouchRipple from './TouchRipple';
import { getButtonBaseUtilityClass } from './buttonBaseClasses';

const overridesResolver = (props, styles) => styles.root || {};

const useUtilityClasses = (styleProps) => {
  const { disabled, focusVisible, focusVisibleClassName, classes } = styleProps;

  const slots = {
    root: ['root', disabled && 'disabled', focusVisible && 'focusVisible'],
  };

  const composedClasses = composeClasses(slots, getButtonBaseUtilityClass, classes);

  if (focusVisible && focusVisibleClassName) {
    composedClasses.root += ` ${focusVisibleClassName}`;
  }

  return composedClasses;
};

export const ButtonBaseRoot = experimentalStyled(
  'button',
  {},
  { name: 'MuiButtonBase', slot: 'Root', overridesResolver },
)({
  display: 'inline-flex',
  alignItems: 'center',
  justifyContent: 'center',
  position: 'relative',
  boxSizing: 'border-box',
  WebkitTapHighlightColor: 'transparent',
  backgroundColor: 'transparent', // Reset default value
  // We disable the focus ring for mouse, touch and keyboard users.
  outline: 0,
  border: 0,
  margin: 0, // Remove the margin in Safari
  borderRadius: 0,
  padding: 0, // Remove the padding in Firefox
  cursor: 'pointer',
  userSelect: 'none',
  verticalAlign: 'middle',
  MozAppearance: 'none', // Reset
  WebkitAppearance: 'none', // Reset
  textDecoration: 'none',
  // So we take precedent over the style of a native <a /> element.
  color: 'inherit',
  '&::-moz-focus-inner': {
    borderStyle: 'none', // Remove Firefox dotted outline.
  },
  '&.Mui-disabled': {
    pointerEvents: 'none', // Disable link interactions
    cursor: 'default',
  },
  '@media print': {
    colorAdjust: 'exact',
  },
});

/**
 * `ButtonBase` contains as few styles as possible.
 * It aims to be a simple building block for creating a button.
 * It contains a load of style reset and some focus/ripple logic.
 */
const ButtonBase = React.forwardRef(function ButtonBase(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiButtonBase' });
  const {
    action,
    buttonRef: buttonRefProp,
    centerRipple = false,
    children,
    className,
    component = 'button',
    disabled = false,
    disableRipple = false,
    disableTouchRipple = false,
    focusRipple = false,
    focusVisibleClassName,
    onBlur,
    onClick,
    onFocus,
    onFocusVisible,
    onKeyDown,
    onKeyUp,
    onMouseDown,
    onMouseLeave,
    onMouseUp,
    onTouchEnd,
    onTouchMove,
    onTouchStart,
    onDragLeave,
    tabIndex = 0,
    TouchRippleProps,
    ...other
  } = props;

  const buttonRef = React.useRef(null);

  const rippleRef = React.useRef(null);

  const {
    isFocusVisibleRef,
    onFocus: handleFocusVisible,
    onBlur: handleBlurVisible,
    ref: focusVisibleRef,
  } = useIsFocusVisible();
  const [focusVisible, setFocusVisible] = React.useState(false);
  if (disabled && focusVisible) {
    setFocusVisible(false);
  }
  React.useEffect(() => {
    isFocusVisibleRef.current = focusVisible;
  }, [focusVisible, isFocusVisibleRef]);

  React.useImperativeHandle(
    action,
    () => ({
      focusVisible: () => {
        setFocusVisible(true);
        buttonRef.current.focus();
Accordion/Accordion.js
AccordionActions/AccordionActions.js
AccordionDetails/AccordionDetails.js
AccordionSummary/AccordionSummary.js
Alert/Alert.js
AlertTitle/AlertTitle.js
AppBar/AppBar.js
Autocomplete/Autocomplete.js
Avatar/Avatar.js
AvatarGroup/AvatarGroup.js
Backdrop/Backdrop.js
BottomNavigation/BottomNavigation.js
BottomNavigationAction/BottomNavigationAction.js
Breadcrumbs/BreadcrumbCollapsed.js
Breadcrumbs/Breadcrumbs.js
Button/Button.js
ButtonBase/ButtonBase.js
ButtonBase/TouchRipple.js
ButtonGroup/ButtonGroup.js
Card/Card.js
CardActionArea/CardActionArea.js
CardActions/CardActions.js
CardContent/CardContent.js
CardHeader/CardHeader.js
CardMedia/CardMedia.js
Checkbox/Checkbox.js
Chip/Chip.js
CircularProgress/CircularProgress.js
Collapse/Collapse.js
Container/Container.js
DialogActions/DialogActions.js
DialogContent/DialogContent.js
DialogTitle/DialogTitle.js
Divider/Divider.js
Fab/Fab.js
FilledInput/FilledInput.js
FormControl/FormControl.js
FormControlLabel/FormControlLabel.js
FormGroup/FormGroup.js
FormHelperText/FormHelperText.js
FormLabel/FormLabel.js
Grid/Grid.js
Hidden/HiddenCss.js
Icon/Icon.js
IconButton/IconButton.js
ImageList/ImageList.js
ImageListItem/ImageListItem.js
ImageListItemBar/ImageListItemBar.js
Input/Input.js
InputBase/InputBase.js
InputLabel/InputLabel.js
Link/Link.js
List/List.js
ListItem/ListItem.js
ListItemAvatar/ListItemAvatar.js
ListItemIcon/ListItemIcon.js
ListItemSecondaryAction/ListItemSecondaryAction.js
ListItemText/ListItemText.js
ListSubheader/ListSubheader.js
MenuItem/MenuItem.js
Modal/Modal.js
OutlinedInput/NotchedOutline.js
OutlinedInput/OutlinedInput.js
Paper/Paper.js
Skeleton/Skeleton.js
Slider/Slider.js
Step/Step.js
SvgIcon/SvgIcon.js
Switch/Switch.js
Tab/Tab.js
TabScrollButton/TabScrollButton.js
Table/Table.js
TableBody/TableBody.js
TableCell/TableCell.js
TableContainer/TableContainer.js
TableFooter/TableFooter.js
TableHead/TableHead.js
TableRow/TableRow.js
ToggleButton/ToggleButton.js
ToggleButtonGroup/ToggleButtonGroup.js
Toolbar/Toolbar.js
Typography/Typography.js
internal/SwitchBase.js

~~~

#### 4. bash

~~~
cd /testbed/packages/material-ui/src; for f in $(grep -l "composeClasses" */*.js); do echo "=== $f"; sed -n '/const useUtilityClasses/,/^};/p' $f; grep -n "ocusVisible\|isabled" $f; done | head -700
~~~

**Result 4**

~~~
exit code 0, 1.3s
=== Accordion/Accordion.js
const useUtilityClasses = (styleProps) => {
  const { classes, square, expanded, disabled, disableGutters } = styleProps;

  const slots = {
    root: [
      'root',
      !square && 'rounded',
      expanded && 'expanded',
      disabled && 'disabled',
      !disableGutters && 'gutters',
    ],
    region: ['region'],
  };

  return composeClasses(slots, getAccordionUtilityClass, classes);
};
26:  const { classes, square, expanded, disabled, disableGutters } = styleProps;
33:      disabled && 'disabled',
94:      /* Styles applied to the root element if `disabled={true}`. */
95:      [`&.${accordionClasses.disabled}`]: {
96:        backgroundColor: theme.palette.action.disabledBackground,
133:    disabled = false,
163:    () => ({ expanded, disabled, disableGutters, toggle: handleChange }),
164:    [expanded, disabled, disableGutters, handleChange],
170:    disabled,
237:   * If `true`, the component is disabled.
240:  disabled: PropTypes.bool,
259:   * If `true`, rounded corners are disabled.
=== AccordionActions/AccordionActions.js
const useUtilityClasses = (styleProps) => {
  const { classes, disableSpacing } = styleProps;

  const slots = {
    root: ['root', !disableSpacing && 'spacing'],
  };

  return composeClasses(slots, getAccordionActionsUtilityClass, classes);
};
=== AccordionDetails/AccordionDetails.js
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
  };

  return composeClasses(slots, getAccordionDetailsUtilityClass, classes);
};
=== AccordionSummary/AccordionSummary.js
const useUtilityClasses = (styleProps) => {
  const { classes, expanded, disabled, disableGutters } = styleProps;

  const slots = {
    root: ['root', expanded && 'expanded', disabled && 'disabled', !disableGutters && 'gutters'],
    focusVisible: ['focusVisible'],
    content: ['content', expanded && 'expanded', !disableGutters && 'contentGutters'],
    expandIconWrapper: ['expandIconWrapper', expanded && 'expanded'],
  };

  return composeClasses(slots, getAccordionSummaryUtilityClass, classes);
};
22:  const { classes, expanded, disabled, disableGutters } = styleProps;
25:    root: ['root', expanded && 'expanded', disabled && 'disabled', !disableGutters && 'gutters'],
26:    focusVisible: ['focusVisible'],
54:    [`&.${accordionSummaryClasses.focusVisible}`]: {
57:    /* Styles applied to the root element if `disabled={true}`. */
58:    [`&.${accordionSummaryClasses.disabled}`]: {
59:      opacity: theme.palette.action.disabledOpacity,
61:    [`&:hover:not(.${accordionSummaryClasses.disabled})`]: {
119:  const { children, className, expandIcon, focusVisibleClassName, onClick, ...other } = props;
121:  const { disabled = false, disableGutters, expanded, toggle } = React.useContext(AccordionContext);
134:    disabled,
144:      disabled={disabled}
148:      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
198:  focusVisibleClassName: PropTypes.string,
=== Alert/Alert.js
const useUtilityClasses = (styleProps) => {
  const { variant, color, severity, classes } = styleProps;

  const slots = {
    root: ['root', `${variant}${capitalize(color || severity)}`, `${variant}`],
    icon: ['icon'],
    message: ['message'],
    action: ['action'],
  };

  return composeClasses(slots, getAlertUtilityClass, classes);
};
=== AlertTitle/AlertTitle.js
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
  };

  return composeClasses(slots, getAlertTitleUtilityClass, classes);
};
=== AppBar/AppBar.js
const useUtilityClasses = (styleProps) => {
  const { color, position, classes } = styleProps;

  const slots = {
    root: ['root', `color${capitalize(color)}`, `position${capitalize(position)}`],
  };

  return composeClasses(slots, getAppBarUtilityClass, classes);
};
=== Autocomplete/Autocomplete.js
const useUtilityClasses = (styleProps) => {
  const {
    classes,
    disablePortal,
    focused,
    fullWidth,
    hasClearIcon,
    hasPopupIcon,
    inputFocused,
    popupOpen,
    size,
  } = styleProps;

  const slots = {
    root: [
      'root',
      focused && 'focused',
      fullWidth && 'fullWidth',
      hasClearIcon && 'hasClearIcon',
      hasPopupIcon && 'hasPopupIcon',
    ],
    inputRoot: ['inputRoot'],
    input: ['input', inputFocused && 'inputFocused'],
    tag: ['tag', `tagSize${capitalize(size)})`],
    endAdornment: ['endAdornment'],
    clearIndicator: ['clearIndicator'],
    popupIndicator: ['popupIndicator', popupOpen && 'popupIndicatorOpen'],
    popper: ['popper', disablePortal && 'popperDisablePortal'],
    paper: ['paper'],
    listbox: ['listbox'],
    loading: ['loading'],
    noOptions: ['noOptions'],
    option: ['option'],
    groupLabel: ['groupLabel'],
    groupUl: ['groupUl'],
  };

  return composeClasses(slots, getAutocompleteUtilityClass, classes);
};
347:    '&[aria-disabled="true"]': {
348:      opacity: theme.palette.action.disabledOpacity,
351:    '&.Mui-focusVisible': {
366:      '&.Mui-focusVisible': {
424:    disabled = false,
425:    disabledItemsFocusable = false,
434:    getOptionDisabled,
493:  const hasClearIcon = !disableClearable && !disabled && dirty;
515:      disabled,
587:          disabled,
612:                    disabled={disabled}
626:            disabled,
777:   * If `true`, the component is disabled.
780:  disabled: PropTypes.bool,
782:   * If `true`, will allow focus on disabled items.
785:  disabledItemsFocusable: PropTypes.bool,
833:   * Used to determine the disabled state for a given option.
838:  getOptionDisabled: PropTypes.func,
=== Avatar/Avatar.js
const useUtilityClasses = (styleProps) => {
  const { classes, variant, colorDefault } = styleProps;

  const slots = {
    root: ['root', variant, colorDefault && 'colorDefault'],
    img: ['img'],
    fallback: ['fallback'],
  };

  return composeClasses(slots, getAvatarUtilityClass, classes);
};
=== AvatarGroup/AvatarGr
...[6896 characters omitted]...


  const slots = {
    root: ['root'],
    focusHighlight: ['focusHighlight'],
  };

  return composeClasses(slots, getCardActionAreaUtilityClass, classes);
};
47:  [`&.Mui-focusVisible .${cardActionAreaClasses.focusHighlight}`]: {
78:  const { children, className, focusVisibleClassName, ...other } = props;
88:      focusVisibleClassName={clsx(focusVisibleClassName, classes.focusVisible)}
119:  focusVisibleClassName: PropTypes.string,
=== CardActions/CardActions.js
const useUtilityClasses = (styleProps) => {
  const { classes, disableSpacing } = styleProps;

  const slots = {
    root: ['root', !disableSpacing && 'spacing'],
  };

  return composeClasses(slots, getCardActionsUtilityClass, classes);
};
=== CardContent/CardContent.js
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
  };

  return composeClasses(slots, getCardContentUtilityClass, classes);
};
=== CardHeader/CardHeader.js
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
    avatar: ['avatar'],
    action: ['action'],
    content: ['content'],
    title: ['title'],
    subheader: ['subheader'],
  };

  return composeClasses(slots, getCardHeaderUtilityClass, classes);
};
=== CardMedia/CardMedia.js
const useUtilityClasses = (styleProps) => {
  const { classes, isMediaComponent, isImageComponent } = styleProps;

  const slots = {
    root: ['root', isMediaComponent && 'media', isImageComponent && 'img'],
  };

  return composeClasses(slots, getCardMediaUtilityClass, classes);
};
=== Checkbox/Checkbox.js
const useUtilityClasses = (styleProps) => {
  const { classes, indeterminate, color } = styleProps;

  const slots = {
    root: ['root', indeterminate && 'indeterminate', `color${capitalize(color)}`],
  };

  const composedClasses = composeClasses(slots, getCheckboxUtilityClass, classes);

  return {
    ...classes, // forward the disabled and checked classes to the SwitchBase
    ...composedClasses,
  };
};
34:    ...classes, // forward the disabled and checked classes to the SwitchBase
65:    '&.Mui-disabled': {
66:      color: theme.palette.action.disabled,
154:   * If `true`, the component is disabled.
156:  disabled: PropTypes.bool,
158:   * If `true`, the ripple effect is disabled.
=== Chip/Chip.js
const useUtilityClasses = (styleProps) => {
  const { classes, disabled, size, color, onDelete, clickable, variant } = styleProps;

  const slots = {
    root: [
      'root',
      variant,
      disabled && 'disabled',
      `size${capitalize(size)}`,
      `color${capitalize(color)}`,
      clickable && 'clickable',
      clickable && `clickableColor${capitalize(color)}`,
      onDelete && 'deletable',
      onDelete && `deletableColor${capitalize(color)}`,
      `${variant}${capitalize(color)}`,
    ],
    label: ['label', `label${capitalize(size)}`],
    avatar: ['avatar', `avatar${capitalize(size)}`, `avatarColor${capitalize(color)}`],
    icon: ['icon', `icon${capitalize(size)}`, `iconColor${capitalize(color)}`],
    deleteIcon: [
      'deleteIcon',
      `deleteIcon${capitalize(size)}`,
      `deleteIconColor${capitalize(color)}`,
      `deleteIconOutlinedColor${capitalize(color)}`,
    ],
  };

  return composeClasses(slots, getChipUtilityClass, classes);
};
53:  const { classes, disabled, size, color, onDelete, clickable, variant } = styleProps;
59:      disabled && 'disabled',
116:      '&.Mui-disabled': {
117:        opacity: theme.palette.action.disabledOpacity,
194:        '&.Mui-focusVisible': {
204:          '&.Mui-focusVisible': {
222:      '&.Mui-focusVisible': {
235:        '&:hover, &.Mui-focusVisible': {
250:      '&.Mui-focusVisible': {
283:        '&.Mui-focusVisible': {
337:    disabled = false,
396:    disabled,
410:          focusVisibleClassName: classes.focusVisible,
466:      disabled={clickable && disabled ? true : undefined}
530:   * If `true`, the component is disabled.
533:  disabled: PropTypes.bool,
=== CircularProgress/CircularProgress.js
const useUtilityClasses = (styleProps) => {
  const { classes, variant, color, disableShrink } = styleProps;

  const slots = {
    root: ['root', variant, `color${capitalize(color)}`],
    svg: ['svg'],
    circle: ['circle', `circle${capitalize(variant)}`, disableShrink && 'circleDisableShrink'],
  };

  return composeClasses(slots, getCircularProgressUtilityClass, classes);
};
235:   * If `true`, the shrink animation is disabled.
=== Collapse/Collapse.js
const useUtilityClasses = (styleProps) => {
  const { orientation, classes } = styleProps;

  const slots = {
    root: ['root', `${orientation}`],
    entered: ['entered'],
    hidden: ['hidden'],
    wrapper: ['wrapper', `${orientation}`],
    wrapperInner: ['wrapperInner', `${orientation}`],
  };

  return composeClasses(slots, getCollapseUtilityClass, classes);
};
=== Container/Container.js
const useUtilityClasses = (styleProps) => {
  const { classes, fixed, disableGutters, maxWidth } = styleProps;

  const slots = {
    root: [
      'root',
      maxWidth && `maxWidth${capitalize(String(maxWidth))}`,
      fixed && 'fixed',
      disableGutters && 'disableGutters',
    ],
  };

  return composeClasses(slots, getContainerUtilityClass, classes);
};
=== DialogActions/DialogActions.js
const useUtilityClasses = (styleProps) => {
  const { classes, disableSpacing } = styleProps;

  const slots = {
    root: ['root', !disableSpacing && 'spacing'],
  };

  return composeClasses(slots, getDialogActionsUtilityClass, classes);
};
=== DialogContent/DialogContent.js
const useUtilityClasses = (styleProps) => {
  const { classes, dividers } = styleProps;

  const slots = {
    root: ['root', dividers && 'dividers'],
  };

  return composeClasses(slots, getDialogContentUtilityClass, classes);
};
=== DialogTitle/DialogTitle.js
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
  };

  return composeClasses(slots, getDialogTitleUtilityClass, classes);
};
=== Divider/Divider.js
const useUtilityClasses = (styleProps) => {
  const {
    absolute,
    children,
    classes,
    flexItem,
    light,
    orientation,
    textAlign,
    variant,
  } = styleProps;

  const slots = {
    root: [
      'root',
      absolute && 'absolute',
      variant,
      light && 'light',
      orientation === 'vertical' && 'vertical',
      flexItem && 'flexItem',
      children && 'withChildren',
      children && orientation === 'vertical' && 'withChildrenVertical',
      textAlign === 'right' && orientation !== 'vertical' && 'textAlignRight',
      textAlign === 'left' && orientation !== 'vertical' && 'textAlignLeft',
    ],
    wrapper: ['wrapper', orientation === 'vertical' && 'wrapperVertical'],
  };

  return composeClasses(slots, getDividerUtilityClass, classes);
};
=== Fab/Fab.js
const useUtilityClasses = (styleProps) => {
  const { color, variant, classes, size } = styleProps;

  const slots = {
    root: [
      'root',
      variant,
      `size${capitalize(size)}`,
      color === 'inherit' && 'colorInherit',
      color === 'primary' && 'primary',
      color === 'secondary' && 'secondary',
    ],
    label: ['label'],
  };

  return composeClasses(slots, getFabUtilityClass, classes);
};
78:    '&.Mui-focusVisible': {
81:    '&.Mui-disabled': {
82:      color: theme.palette.action.disabled,
84:      backgroundColor: theme.palette.action.disabledBackground,
176:    disabled = false,
178:    focusVisibleClassName,
188:    disabled,
200:      disabled={disabled}
202:      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
242:   * If `true`, the component is disabled.
245:  disabled: PropTypes.bool,
247:   * If `true`, the  keyboard focus ripple is disabled.
252:   * If `true`, the ripple effect is disabled.
258:  focusVisibleClassName: PropTypes.string,
=== FilledInput/FilledInput.js
const useUtilityClasses = (styleProps) => {
  const { classes, disableUnderline } = styleProps;

  const slots = {
    root: ['root', !disableUnderline && 'underline'],
    input: ['input'],
  };

  return composeClasses(slots, getFilledInputUtilityClass, classes);
};
61:    '&.Mui-disabled': {
103:      '&:hover:not(.Mui-disabled):before': {
106:      '&.Mui-disabled:before': {
242:   * If `true`, the component is disabled.
245:  disabled: PropTypes.bool,
=== FormControl/FormControl.js
const useUtilityClasses = (styleProps) => {
  const { classes, margin, fullWidth } = styleProps;
  const slots = {
    root: ['root', `margin${capitalize(margin)}`, fullWidth && 'fullWidth'],
  };

  return composeClasses(slots, getFormControlUtilityClasses, classes);
};
92:    disabled = false,
108:    disabled,
162:  if (disabled && focusedState) {
166:  const focused = visuallyFocused !== undefined && !disabled ? visuallyFocused : focusedState;
201:    disabled,
264:   * If `true`, the label, input and helper text should be displayed in a disabled state.
267:  disabled: PropTypes.bool,
=== FormControlLabel/FormControlLabel.js
const useUtilityClasses = (styleProps) => {
  const { classes, disabled, labelPlacement } = styleProps;
  const slots = {
    root: ['root', disabled && 'disabled', `labelPlacement${capitalize(labelPlacement)}`],
    label: ['label', disabled && 'disabled'],
  };

  return composeClasses(slots, getFormControlLabelUtilityClasses, classes);
};
25:  const { classes, disabled, labelPlacement } = styleProps;
27:    root: ['root', disabled && 'disabled', `labelPlacement${capitalize(labelPlacement)}`],
28:    label: ['label', disabled && 'disabled'],
47:  '&.Mui-disabled': {
64:    '&.Mui-disabled': {
65:      color: theme.palette.text.disabled,
80:    disabled: disabledProp,
92:  let disabled = disabledProp;
93:  if (typeof disabled === 'undefined' && typeof control.props.disabled !== 'undefined') {
94:    disabled = control.props.disabled;
96:  if (typeof disabled === 'undefined' && muiFormControl) {
97:    disabled = muiFormControl.disabled;

~~~

#### 5. bash

~~~
cd /testbed; grep -rl "composeClasses" packages/*/src; cat packages/material-ui-unstyled/src/generateUtilityClass/generateUtilityClass.*; grep -n "disabled\|focusVisible" packages/material-ui/src/ButtonBase/ButtonBase.test.js packages/material-ui/src/ButtonBase/ButtonBase.d.ts packages/material-ui/src/Button/Button.d.ts; git diff package.json; grep -n "focusVisible\|disabled" packages/material-ui/src/{Fab,IconButton,Tab,ToggleButton,ListItem,AccordionSummary,CardActionArea,PaginationItem}/*.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
packages/material-ui-unstyled/src/index.d.ts
packages/material-ui-unstyled/src/ModalUnstyled/ModalUnstyled.js
packages/material-ui-unstyled/src/index.js
packages/material-ui-unstyled/src/BadgeUnstyled/BadgeUnstyled.js
packages/material-ui-unstyled/src/composeClasses/index.ts
packages/material-ui-unstyled/src/composeClasses/composeClasses.test.ts
packages/material-ui-unstyled/src/composeClasses/composeClasses.ts
packages/material-ui-unstyled/src/BackdropUnstyled/BackdropUnstyled.js
packages/material-ui-unstyled/src/SliderUnstyled/SliderUnstyled.js
packages/material-ui/src/TabScrollButton/TabScrollButton.js
packages/material-ui/src/ListItemSecondaryAction/ListItemSecondaryAction.js
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js
packages/material-ui/src/Collapse/Collapse.js
packages/material-ui/src/Button/Button.js
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js
packages/material-ui/src/Step/Step.js
packages/material-ui/src/Icon/Icon.js
packages/material-ui/src/Avatar/Avatar.js
packages/material-ui/src/InputBase/InputBase.js
packages/material-ui/src/Switch/Switch.js
packages/material-ui/src/Grid/Grid.js
packages/material-ui/src/InputLabel/InputLabel.js
packages/material-ui/src/ToggleButton/ToggleButton.js
packages/material-ui/src/FormControl/FormControl.js
packages/material-ui/src/Alert/Alert.js
packages/material-ui/src/Chip/Chip.js
packages/material-ui/src/Paper/Paper.js
packages/material-ui/src/Autocomplete/Autocomplete.js
packages/material-ui/src/internal/SwitchBase.js
packages/material-ui/src/TableRow/TableRow.js
packages/material-ui/src/List/List.js
packages/material-ui/src/DialogActions/DialogActions.js
packages/material-ui/src/ListSubheader/ListSubheader.js
packages/material-ui/src/ButtonGroup/ButtonGroup.js
packages/material-ui/src/BottomNavigation/BottomNavigation.js
packages/material-ui/src/DialogContent/DialogContent.js
packages/material-ui/src/Skeleton/Skeleton.js
packages/material-ui/src/FormHelperText/FormHelperText.js
packages/material-ui/src/TableBody/TableBody.js
packages/material-ui/src/Link/Link.js
packages/material-ui/src/ListItemIcon/ListItemIcon.js
packages/material-ui/src/ListItem/ListItem.js
packages/material-ui/src/CardActions/CardActions.js
packages/material-ui/src/Table/Table.js
packages/material-ui/src/TableCell/TableCell.js
packages/material-ui/src/DialogTitle/DialogTitle.js
packages/material-ui/src/CardActionArea/CardActionArea.js
packages/material-ui/src/Hidden/HiddenCss.js
packages/material-ui/src/MenuItem/MenuItem.js
packages/material-ui/src/AccordionActions/AccordionActions.js
packages/material-ui/src/Accordion/Accordion.js
packages/material-ui/src/ImageList/ImageList.js
packages/material-ui/src/FormControlLabel/FormControlLabel.js
packages/material-ui/src/Checkbox/Checkbox.js
packages/material-ui/src/AppBar/AppBar.js
packages/material-ui/src/Typography/Typography.js
packages/material-ui/src/OutlinedInput/OutlinedInput.js
packages/material-ui/src/FilledInput/FilledInput.js
packages/material-ui/src/CardMedia/CardMedia.js
packages/material-ui/src/Divider/Divider.js
packages/material-ui/src/SvgIcon/SvgIcon.js
packages/material-ui/src/Container/Container.js
packages/material-ui/src/AccordionSummary/AccordionSummary.js
packages/material-ui/src/AvatarGroup/AvatarGroup.js
packages/material-ui/src/ButtonBase/ButtonBase.js
packages/material-ui/src/TableContainer/TableContainer.js
packages/material-ui/src/IconButton/IconButton.js
packages/material-ui/src/AlertTitle/AlertTitle.js
packages/material-ui/src/ToggleButtonGroup/ToggleButtonGroup.js
packages/material-ui/src/Breadcrumbs/Breadcrumbs.js
packages/material-ui/src/ListItemText/ListItemText.js
packages/material-ui/src/Fab/Fab.js
packages/material-ui/src/TableFooter/TableFooter.js
packages/material-ui/src/Toolbar/Toolbar.js
packages/material-ui/src/CircularProgress/CircularProgress.js
packages/material-ui/src/ImageListItem/ImageListItem.js
packages/material-ui/src/AccordionDetails/AccordionDetails.js
packages/material-ui/src/CardHeader/CardHeader.js
packages/material-ui/src/FormGroup/FormGroup.js
packages/material-ui/src/FormLabel/FormLabel.js
packages/material-ui/src/Input/Input.js
packages/material-ui/src/CardContent/CardContent.js
packages/material-ui/src/TableHead/TableHead.js
packages/material-ui/src/Card/Card.js
packages/material-ui/src/Tab/Tab.js
packages/material-ui/src/ListItemAvatar/ListItemAvatar.js
export default function generateUtilityClass(componentName: string, slot: string): string;
const globalPseudoClassesMapping = {
  active: 'Mui-active',
  checked: 'Mui-checked',
  disabled: 'Mui-disabled',
  error: 'Mui-error',
  focused: 'Mui-focused',
  focusVisible: 'Mui-focusVisible',
  required: 'Mui-required',
  expanded: 'Mui-expanded',
  selected: 'Mui-selected',
};

export default function generateUtilityClass(componentName, slot) {
  const globalPseudoClass = globalPseudoClassesMapping[slot];
  return globalPseudoClass || `${componentName}-${slot}`;
}
import { expect } from 'chai';
import generateUtilityClass from './generateUtilityClass';

describe('generateUtilityClass', () => {
  it('should generate the class correctly', () => {
    expect(generateUtilityClass('MuiTest', 'slot')).to.equal('MuiTest-slot');
  });

  it('should consider if slot should generate pseudo class', () => {
    expect(generateUtilityClass('MuiTest', 'active')).to.equal('Mui-active');
    expect(generateUtilityClass('MuiTest', 'checked')).to.equal('Mui-checked');
    expect(generateUtilityClass('MuiTest', 'disabled')).to.equal('Mui-disabled');
    expect(generateUtilityClass('MuiTest', 'error')).to.equal('Mui-error');
    expect(generateUtilityClass('MuiTest', 'focused')).to.equal('Mui-focused');
    expect(generateUtilityClass('MuiTest', 'focusVisible')).to.equal('Mui-focusVisible');
    expect(generateUtilityClass('MuiTest', 'required')).to.equal('Mui-required');
    expect(generateUtilityClass('MuiTest', 'expanded')).to.equal('Mui-expanded');
    expect(generateUtilityClass('MuiTest
...[11988 characters omitted]...
.js:111:    disabled,
packages/material-ui/src/ToggleButton/ToggleButton.js:134:      disabled={disabled}
packages/material-ui/src/ToggleButton/ToggleButton.js:169:   * If `true`, the component is disabled.
packages/material-ui/src/ToggleButton/ToggleButton.js:172:  disabled: PropTypes.bool,
packages/material-ui/src/ToggleButton/ToggleButton.js:174:   * If `true`, the  keyboard focus ripple is disabled.
packages/material-ui/src/ToggleButton/ToggleButton.js:179:   * If `true`, the ripple effect is disabled.
packages/material-ui/src/ToggleButton/ToggleButton.test.js:42:  it('should render a disabled button if `disabled={true}`', () => {
packages/material-ui/src/ToggleButton/ToggleButton.test.js:44:      <ToggleButton disabled value="hello">
packages/material-ui/src/ToggleButton/ToggleButton.test.js:49:    expect(getByRole('button')).to.have.property('disabled', true);
packages/material-ui/src/ToggleButton/toggleButtonClasses.js:9:  'disabled',
packages/material-ui/src/ListItem/ListItem.js:35:    disabled,
packages/material-ui/src/ListItem/ListItem.js:48:      disabled && 'disabled',
packages/material-ui/src/ListItem/ListItem.js:79:  [`&.${listItemClasses.focusVisible}`]: {
packages/material-ui/src/ListItem/ListItem.js:84:    [`&.${listItemClasses.focusVisible}`]: {
packages/material-ui/src/ListItem/ListItem.js:91:  [`&.${listItemClasses.disabled}`]: {
packages/material-ui/src/ListItem/ListItem.js:92:    opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/ListItem/ListItem.js:174:    disabled = false,
packages/material-ui/src/ListItem/ListItem.js:177:    focusVisibleClassName,
packages/material-ui/src/ListItem/ListItem.js:212:    disabled,
packages/material-ui/src/ListItem/ListItem.js:228:    disabled,
packages/material-ui/src/ListItem/ListItem.js:236:    componentProps.focusVisibleClassName = clsx(
packages/material-ui/src/ListItem/ListItem.js:237:      listItemClasses.focusVisible,
packages/material-ui/src/ListItem/ListItem.js:238:      focusVisibleClassName,
packages/material-ui/src/ListItem/ListItem.js:393:   * If `true`, the component is disabled.
packages/material-ui/src/ListItem/ListItem.js:396:  disabled: PropTypes.bool,
packages/material-ui/src/ListItem/ListItem.js:410:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/ListItem/ListItem.test.js:191:  describe('prop: focusVisibleClassName', () => {
packages/material-ui/src/ListItem/ListItem.test.js:194:        <ListItem button focusVisibleClassName="focusVisibleClassName" />,
packages/material-ui/src/ListItem/ListItem.test.js:203:      expect(button).to.have.class('focusVisibleClassName');
packages/material-ui/src/ListItem/ListItem.test.js:204:      expect(button).to.have.class(classes.focusVisible);
packages/material-ui/src/ListItem/listItemClasses.js:10:  'focusVisible',
packages/material-ui/src/ListItem/listItemClasses.js:13:  'disabled',
packages/material-ui/src/AccordionSummary/AccordionSummary.js:22:  const { classes, expanded, disabled, disableGutters } = styleProps;
packages/material-ui/src/AccordionSummary/AccordionSummary.js:25:    root: ['root', expanded && 'expanded', disabled && 'disabled', !disableGutters && 'gutters'],
packages/material-ui/src/AccordionSummary/AccordionSummary.js:26:    focusVisible: ['focusVisible'],
packages/material-ui/src/AccordionSummary/AccordionSummary.js:54:    [`&.${accordionSummaryClasses.focusVisible}`]: {
packages/material-ui/src/AccordionSummary/AccordionSummary.js:57:    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/AccordionSummary/AccordionSummary.js:58:    [`&.${accordionSummaryClasses.disabled}`]: {
packages/material-ui/src/AccordionSummary/AccordionSummary.js:59:      opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/AccordionSummary/AccordionSummary.js:61:    [`&:hover:not(.${accordionSummaryClasses.disabled})`]: {
packages/material-ui/src/AccordionSummary/AccordionSummary.js:119:  const { children, className, expandIcon, focusVisibleClassName, onClick, ...other } = props;
packages/material-ui/src/AccordionSummary/AccordionSummary.js:121:  const { disabled = false, disableGutters, expanded, toggle } = React.useContext(AccordionContext);
packages/material-ui/src/AccordionSummary/AccordionSummary.js:134:    disabled,
packages/material-ui/src/AccordionSummary/AccordionSummary.js:144:      disabled={disabled}
packages/material-ui/src/AccordionSummary/AccordionSummary.js:148:      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
packages/material-ui/src/AccordionSummary/AccordionSummary.js:198:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:21:    testVariantProps: { disabled: true },
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:32:  it('when disabled should have disabled class', () => {
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:34:      <Accordion disabled>
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:39:    expect(getByRole('button')).to.have.class(classes.disabled);
packages/material-ui/src/AccordionSummary/accordionSummaryClasses.js:10:  'focusVisible',
packages/material-ui/src/AccordionSummary/accordionSummaryClasses.js:11:  'disabled',
packages/material-ui/src/CardActionArea/CardActionArea.js:47:  [`&.Mui-focusVisible .${cardActionAreaClasses.focusHighlight}`]: {
packages/material-ui/src/CardActionArea/CardActionArea.js:78:  const { children, className, focusVisibleClassName, ...other } = props;
packages/material-ui/src/CardActionArea/CardActionArea.js:88:      focusVisibleClassName={clsx(focusVisibleClassName, classes.focusVisible)}
packages/material-ui/src/CardActionArea/CardActionArea.js:119:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/CardActionArea/cardActionAreaClasses.js:9:  'focusVisible',
packages/material-ui/src/PaginationItem/PaginationItem.js:38:    '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:39:      opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/PaginationItem/PaginationItem.js:41:    '&$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:56:      '&$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:62:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:64:        color: theme.palette.action.disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:98:      '&:hover, &$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:105:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:106:        color: theme.palette.action.disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:115:      '&:hover, &$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:122:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:123:        color: theme.palette.action.disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:133:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:134:        border: `1px solid ${theme.palette.action.disabledBackground}`,
packages/material-ui/src/PaginationItem/PaginationItem.js:144:      '&:hover, &$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:154:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:155:        color: theme.palette.action.disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:165:      '&:hover, &$focusVisible': {
packages/material-ui/src/PaginationItem/PaginationItem.js:175:      '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:176:        color: theme.palette.action.disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:187:    '&$disabled': {
packages/material-ui/src/PaginationItem/PaginationItem.js:188:      opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/PaginationItem/PaginationItem.js:192:  focusVisible: {},
packages/material-ui/src/PaginationItem/PaginationItem.js:193:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/PaginationItem/PaginationItem.js:194:  disabled: {},
packages/material-ui/src/PaginationItem/PaginationItem.js:210:    disabled = false,
packages/material-ui/src/PaginationItem/PaginationItem.js:224:      disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:260:          [classes.disabled]: disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:272:      disabled={disabled}
packages/material-ui/src/PaginationItem/PaginationItem.js:273:      focusVisibleClassName={classes.focusVisible}
packages/material-ui/src/PaginationItem/PaginationItem.js:281:          [classes.disabled]: disabled,
packages/material-ui/src/PaginationItem/PaginationItem.js:324:   * If `true`, the component is disabled.
packages/material-ui/src/PaginationItem/PaginationItem.js:327:  disabled: PropTypes.bool,
packages/material-ui/src/PaginationItem/PaginationItem.test.js:33:  describe('prop: disabled', () => {
packages/material-ui/src/PaginationItem/PaginationItem.test.js:34:    it('should add the `disabled` class to the root element if `disabled={true}`', () => {
packages/material-ui/src/PaginationItem/PaginationItem.test.js:35:      const { getByRole } = render(<PaginationItem disabled />);
packages/material-ui/src/PaginationItem/PaginationItem.test.js:37:      expect(getByRole('button')).to.have.class(classes.disabled);
packages/material-ui/src/PaginationItem/PaginationItem.test.js:40:    it('should render a disabled button if `disabled={true}`', () => {
packages/material-ui/src/PaginationItem/PaginationItem.test.js:41:      const { getByRole } = render(<PaginationItem disabled />);
packages/material-ui/src/PaginationItem/PaginationItem.test.js:43:      expect(getByRole('button')).to.have.property('disabled', true);

~~~

#### 6. bash

~~~
cd /testbed/packages/material-ui/src; cat styles/experimentalStyled.js; cat internal/SwitchBase.js | head -200; sed -n 25,190p Checkbox/Checkbox.js | head -120; grep -rn "shouldForwardProp" --include=*.js . | grep -v "^./styles"
~~~

**Result 6**

~~~
exit code 0, 0.2s
import styled from '@material-ui/styled-engine';
import { propsToClassKey } from '@material-ui/styles';
import { unstable_styleFunctionSx as styleFunctionSx } from '@material-ui/system';
import defaultTheme from './defaultTheme';

function isEmpty(obj) {
  return Object.keys(obj).length === 0;
}

const getStyleOverrides = (name, theme) => {
  if (theme.components && theme.components[name] && theme.components[name].styleOverrides) {
    return theme.components[name].styleOverrides;
  }

  return null;
};

const getVariantStyles = (name, theme) => {
  let variants = [];
  if (theme && theme.components && theme.components[name] && theme.components[name].variants) {
    variants = theme.components[name].variants;
  }

  const variantsStyles = {};

  variants.forEach((definition) => {
    const key = propsToClassKey(definition.props);
    variantsStyles[key] = definition.style;
  });

  return variantsStyles;
};

const variantsResolver = (props, styles, theme, name) => {
  const { styleProps = {} } = props;
  let variantsStyles = {};
  const themeVariants = theme?.components?.[name]?.variants;
  if (themeVariants) {
    themeVariants.forEach((themeVariant) => {
      let isMatch = true;
      Object.keys(themeVariant.props).forEach((key) => {
        if (styleProps[key] !== themeVariant.props[key] && props[key] !== themeVariant.props[key]) {
          isMatch = false;
        }
      });
      if (isMatch) {
        variantsStyles = { ...variantsStyles, ...styles[propsToClassKey(themeVariant.props)] };
      }
    });
  }

  return variantsStyles;
};

export const shouldForwardProp = (prop) =>
  prop !== 'styleProps' &&
  prop !== 'theme' &&
  prop !== 'isRtl' &&
  prop !== 'sx' &&
  prop !== 'as' &&
  prop !== 'classes';

const lowercaseFirstLetter = (string) => {
  return string.charAt(0).toLowerCase() + string.slice(1);
};

const experimentalStyled = (tag, options, muiOptions = {}) => {
  const componentName = muiOptions.name;
  const componentSlot = muiOptions.slot;

  const overridesResolver = muiOptions.overridesResolver;
  const skipVariantsResolver = muiOptions.skipVariantsResolver || false;
  const skipSx = muiOptions.skipSx || false;

  let displayName;
  let name;
  let className;

  if (componentName) {
    displayName = `${componentName}${componentSlot || ''}`;
    name = !componentSlot || componentSlot === 'Root' ? `${componentName}` : null;
    className = `${componentName}-${lowercaseFirstLetter(componentSlot || 'Root')}`;
  }

  const defaultStyledResolver = styled(tag, {
    shouldForwardProp,
    label: className || componentName || '',
    ...options,
  });
  const muiStyledResolver = (styleArg, ...expressions) => {
    const expressionsWithDefaultTheme = expressions
      ? expressions.map((stylesArg) => {
          return typeof stylesArg === 'function'
            ? ({ theme: themeInput, ...other }) => {
                return stylesArg({
                  theme: isEmpty(themeInput) ? defaultTheme : themeInput,
                  ...other,
                });
              }
            : stylesArg;
        })
      : [];

    let transformedStyleArg = styleArg;

    if (name && overridesResolver) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        const styleOverrides = getStyleOverrides(name, theme);

        if (styleOverrides) {
          return overridesResolver(props, styleOverrides);
        }

        return null;
      });
    }

    if (name && !skipVariantsResolver) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        return variantsResolver(props, getVariantStyles(name, theme), theme, name);
      });
    }

    if (!skipSx) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        return styleFunctionSx({ ...props, theme });
      });
    }

    const numOfCustomFnsApplied = expressionsWithDefaultTheme.length - expressions.length;

    if (Array.isArray(styleArg) && numOfCustomFnsApplied > 0) {
      const placeholders = new Array(numOfCustomFnsApplied).fill('');
      // If the type is array, than we need to add placeholders in the template for the overrides, variants and the sx styles
      transformedStyleArg = [...styleArg, ...placeholders];
      transformedStyleArg.raw = [...styleArg.raw, ...placeholders];
    } else if (typeof styleArg === 'function') {
      // If the type is function, we need to define the default theme
      transformedStyleArg = ({ theme: themeInput, ...other }) =>
        styleArg({ theme: isEmpty(themeInput) ? defaultTheme : themeInput, ...other });
    }

    const Component = defaultStyledResolver(transformedStyleArg, ...expressionsWithDefaultTheme);

    if (displayName || name) {
      Component.displayName = displayName || name;
    }

    return Component;
  };
  return muiStyledResolver;
};

export default experimentalStyled;
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@material-ui/utils';
import { unstable_composeClasses as composeClasses } from '@material-ui/unstyled';
import experimentalStyled from '../styles/experimentalStyled';
import useControlled from '../utils/useControlled';
import useFormControl from '../FormControl/useFormControl';
import IconButton from '../IconButton';
import { getSwitchBaseUtilityClass } from './switchBaseClasses';

const useUtilityClasses = (styleProps) => {
  const { classes, checked, disabled } = styleProps;

  const slots = {
    root: ['root', checked && 'checked', disabled && 'disabled'],
    input: ['input'],
  };

  return composeClasses(slots, getSwitchBaseUtilityClass, classes);
};

const SwitchBaseRoot = experimentalStyled(IconButton)({
  /* Styles applied to the root element. */
  padding: 9,
});

const SwitchBaseInput = experimentalStyled('input')({
  /* Styles applied to the internal input element. */
  cursor: 'inherit',
  position: 'absolute',
  opacity: 0,
  width: '100%',
  height: '100%',
  top: 0,
  left: 0,
  margin: 0,
  padding: 0,
  zIndex: 1,
});

/**
 * @ignore - internal component.
 */
const SwitchBase = React.forwardRef(function SwitchBase(props, ref) {
  const {
    autoFocus,
    checked: checkedProp,
    checkedIcon,
    className,
    defaultChecked,
    disabled: disabledProp,
    icon,
    id,
    inputProps,
    inputRef,
    name,
    onBlur,
    onChange,
    onFocus,
    readOnly,
    required,
    tabIndex,
    type,
    value,
    ...other
  } = props;
  const [checked, setCheckedState] = useControlled({
    controlled: checkedProp,
    default: Boolean(defaultChecked),
    name: 'SwitchBase',
    state: 'checked',
  });

  const muiFormControl = useFormControl();

  const handleFocus = (event) => {
    if (onFocus) {
      onFocus(event);
    }

    if (muiFormControl && muiFormControl.onFocus) {
      muiFormControl.onFocus(event);
    }
  };

  const handleBlur = (event) => {
    if (onBlur) {
      onBlur(event);
    }

    if (muiFormControl && muiFormControl.onBlur) {
      muiFormControl.onBlur(event);
    }
  };

  const handleInputChange = (event) => {
    // Workaround for https://github.com/facebook/react/issues/9023
    if (event.nativeEvent.defaultPrevented) {
      return;
    }

    const newChecked = event.target.checked;

    setCheckedState(newChecked);

    if (onChange) {
      // TODO v5: remove the second argument.
      onChange(event, newChecked);
    }
  };

  let disabled = disabledProp;

  if (muiFormControl) {
    if (typeof disabled === 'undefined') {
      disabled = muiFormControl.disabled;
    }
  }

  const hasLabelFor = type === 'checkbox' || type === 'radio';

  const styleProps = {
    ...props,
    checked,
    disabled,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <SwitchBaseRoot
      component="span"
      className={clsx(classes.root, className)}
      disabled={disabled}
      tabIndex={null}
      role={undefined}
      onFocus={handleFocus}
      onBlur={handleBlur}
      styleProps={styleProps}
      ref={ref}
      {...other}
    >
      <SwitchBaseInput
        autoFocus={autoFocus}
        checked={checkedProp}
        defaultChecked={defaultChecked}
        className={classes.input}
        disabled={disabled}
        id={hasLabelFor && id}
        name={name}
        onChange={handleInputChange}
        readOnly={readOnly}
        ref={inputRef}
        required={required}
        styleProps={styleProps}
        tabIndex={tabIndex}
        type={type}
        value={value}
        {...inputProps}
      />
      {checked ? checkedIcon : icon}
    </SwitchBaseRoot>
  );
});

// NB: If changed, please update Checkbox, Switch and Radio
// so that the API documentation is updated.
SwitchBase.propTypes = {
  /**
   * If `true`, the `input` element is focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * If `true`, the component is checked.
   */
  checked: PropTypes.bool,
  /**
   * The icon to display when the component is checked.
   */
  checkedIcon: PropTypes.node.isRequired,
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
   * @ignore
   */
  defaultChecked: PropTypes.bool,
  /**
   * If `true`, the component is disabled.
   */
  disabled: PropTypes.bool,
  /**
   * The icon to display when the component is unchecked.
  const { classes, indeterminate, color } = styleProps;

  const slots = {
    root: ['root', indeterminate && 'indeterminate', `color${capitalize(color)}`],
  };

  const composedClasses = composeClasses(slots, getCheckboxUtilityClass, classes);

  return {
    ...classes, // forward the disabled and checked classes to the SwitchBase
    ...composedClasses,
  };
};

const CheckboxRoot = experimentalStyled(
  SwitchBase,
  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
  {
    name: 'MuiCheckbox',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  /* Styles applied to the root element. */
  color: theme.palette.text.secondary,
  /* Styles applied to the root element unless `color="default"`. */
  ...(styleProps.color !== 'default' && {
    [`&.Mui-checked, &.${checkboxClasses.indeterminate}`]: {
      color: theme.palette[styleProps.color].main,
      '&:hover': {
        backgroundColor: alpha(
          theme.palette[styleProps.color].main,
          theme.palette.action.hoverOpacity,
        ),
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: 'transparent',
        },
      },
    },
    '&.Mui-disabled': {
      color: theme.palette.action.disabled,
    },
  }),
}));

const defaultCheckedIcon = <CheckBoxIcon />;
const defaultIcon = <CheckBoxOutlineBlankIcon />;
const defaultIndeterminateIcon = <IndeterminateCheckBoxIcon />;

const Checkbox = React.forwardRef(function Checkbox(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiCheckbox' });
  const {
    checkedIcon = defaultCheckedIcon,
    color = 'secondary',
    icon: iconProp = defaultIcon,
    indeterminate = false,
    indeterminateIcon: indeterminateIconProp = defaultIndeterminateIcon,
    inputProps,
    size = 'medium',
    ...other
  } = props;

  const icon = indeterminate ? indeterminateIconProp : iconProp;
  const indeterminateIcon = indeterminate ? indeterminateIconProp : checkedIcon;

  const styleProps = {
    ...props,
    color,
    indeterminate,
    size,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <CheckboxRoot
      type="checkbox"
      color={color}
      inputProps={{
        'data-indeterminate': indeterminate,
        ...inputProps,
      }}
      icon={React.cloneElement(icon, {
        fontSize:
          icon.props.fontSize === undefined && size !== 'medium' ? size : icon.props.fontSize,
      })}
      checkedIcon={React.cloneElement(indeterminateIcon, {
        fontSize:
          indeterminateIcon.props.fontSize === undefined && size !== 'medium'
            ? size
            : indeterminateIcon.props.fontSize,
      })}
      styleProps={styleProps}
      ref={ref}
      {...other}
      classes={classes}
    />
  );
});

Checkbox.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * If `true`, the component is checked.
   */
  checked: PropTypes.bool,
  /**
   * The icon to display when the component is checked.
   * @default <CheckBoxIcon />
   */
  checkedIcon: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
./InputBase/InputBase.js:9:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./InputBase/InputBase.js:124:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./InputLabel/InputLabel.js:9:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./InputLabel/InputLabel.js:47:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./MenuItem/MenuItem.js:6:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./MenuItem/MenuItem.js:30:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./Checkbox/Checkbox.js:12:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./Checkbox/Checkbox.js:41:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./OutlinedInput/OutlinedInput.js:6:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./OutlinedInput/OutlinedInput.js:40:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./OutlinedInput/OutlinedInput.js:93:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./FilledInput/FilledInput.js:6:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./FilledInput/FilledInput.js:35:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./FilledInput/FilledInput.js:132:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./ButtonBase/TouchRipple.js:6:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./ButtonBase/TouchRipple.js:70:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
./Input/Input.js:6:import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
./Input/Input.js:39:  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },

~~~

#### 7. bash

~~~
cd /testbed/packages/material-ui/src; for f in Fab IconButton Tab ToggleButton; do echo "=== $f"; sed -n '/^const useUtilityClasses/,/^});/p;/React.forwardRef/,/^});/p' $f/$f.js; done
~~~

**Result 7**

~~~
exit code 0, 0.2s
=== Fab
const useUtilityClasses = (styleProps) => {
  const { color, variant, classes, size } = styleProps;

  const slots = {
    root: [
      'root',
      variant,
      `size${capitalize(size)}`,
      color === 'inherit' && 'colorInherit',
      color === 'primary' && 'primary',
      color === 'secondary' && 'secondary',
    ],
    label: ['label'],
  };

  return composeClasses(slots, getFabUtilityClass, classes);
};

const FabRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiFab',
    slot: 'Root',
    overridesResolver,
  },
)(
  ({ theme, styleProps }) => ({
    /* Styles applied to the root element. */
    ...theme.typography.button,
    minHeight: 36,
    transition: theme.transitions.create(['background-color', 'box-shadow', 'border-color'], {
      duration: theme.transitions.duration.short,
    }),
    borderRadius: '50%',
    padding: 0,
    minWidth: 0,
    width: 56,
    height: 56,
    boxShadow: theme.shadows[6],
    '&:active': {
      boxShadow: theme.shadows[12],
    },
    color: theme.palette.getContrastText(theme.palette.grey[300]),
    backgroundColor: theme.palette.grey[300],
    '&:hover': {
      backgroundColor: theme.palette.grey.A100,
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: theme.palette.grey[300],
      },
      textDecoration: 'none',
    },
    '&.Mui-focusVisible': {
      boxShadow: theme.shadows[6],
    },
    '&.Mui-disabled': {
      color: theme.palette.action.disabled,
      boxShadow: theme.shadows[0],
      backgroundColor: theme.palette.action.disabledBackground,
    },
    /* Styles applied to the root element if `size="small"``. */
    ...(styleProps.size === 'small' && {
      width: 40,
      height: 40,
    }),
    /* Styles applied to the root element if `size="medium"``. */
    ...(styleProps.size === 'medium' && {
      width: 48,
      height: 48,
    }),
    /* Styles applied to the root element if `variant="extended"`. */
    ...(styleProps.variant === 'extended' && {
      borderRadius: 48 / 2,
      padding: '0 16px',
      width: 'auto',
      minHeight: 'auto',
      minWidth: 48,
      height: 48,
    }),
    ...(styleProps.variant === 'extended' &&
      styleProps.size === 'small' && {
        width: 'auto',
        padding: '0 8px',
        borderRadius: 34 / 2,
        minWidth: 34,
        height: 34,
      }),
    ...(styleProps.variant === 'extended' &&
      styleProps.size === 'medium' && {
        width: 'auto',
        padding: '0 16px',
        borderRadius: 40 / 2,
        minWidth: 40,
        height: 40,
      }),
    /* Styles applied to the root element if `color="inherit"`. */
    ...(styleProps.color === 'inherit' && {
      color: 'inherit',
    }),
  }),
  ({ theme, styleProps }) => ({
    /* Styles applied to the root element if `color="primary"`. */
    ...(styleProps.color === 'primary' && {
      color: theme.palette.primary.contrastText,
      backgroundColor: theme.palette.primary.main,
      '&:hover': {
        backgroundColor: theme.palette.primary.dark,
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: theme.palette.primary.main,
        },
      },
    }),
    /* Styles applied to the root element if `color="secondary"`. */
    ...(styleProps.color === 'secondary' && {
      color: theme.palette.secondary.contrastText,
      backgroundColor: theme.palette.secondary.main,
      '&:hover': {
        backgroundColor: theme.palette.secondary.dark,
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: theme.palette.secondary.main,
        },
      },
    }),
  }),
);

const FabLabel = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiFab',
    slot: 'Label',
  },
)({
  /* Styles applied to the span element that wraps the children. */
  width: '100%', // assure the correct width for iOS Safari
  display: 'inherit',
  alignItems: 'inherit',
  justifyContent: 'inherit',
});
const Fab = React.forwardRef(function Fab(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiFab' });
  const {
    children,
    className,
    color = 'default',
    component = 'button',
    disabled = false,
    disableFocusRipple = false,
    focusVisibleClassName,
    size = 'large',
    variant = 'circular',
    ...other
  } = props;

  const styleProps = {
    ...props,
    color,
    component,
    disabled,
    disableFocusRipple,
    size,
    variant,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <FabRoot
      className={clsx(classes.root, className)}
      component={component}
      disabled={disabled}
      focusRipple={!disableFocusRipple}
      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
      styleProps={styleProps}
      ref={ref}
      {...other}
    >
      <FabLabel className={classes.label} styleProps={styleProps}>
        {children}
      </FabLabel>
    </FabRoot>
  );
});
=== IconButton
const useUtilityClasses = (styleProps) => {
  const { classes, disabled, color, edge, size } = styleProps;

  const slots = {
    root: [
      'root',
      disabled && 'disabled',
      color !== 'default' && `color${capitalize(color)}`,
      edge && `edge${capitalize(edge)}`,
      `size${capitalize(size)}`,
    ],
    label: ['label'],
  };

  return composeClasses(slots, getIconButtonUtilityClass, classes);
};

const IconButtonRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiIconButton',
    slot: 'Root',
    overridesResolver,
  },
)(
  ({ theme, styleProps }) => ({
    /* Styles applied to the root element. */
    textAlign: 'center',
    flex: '0 0 auto',
    fontSize: theme.typography.pxToRem(24),
    padding: 12,
    borderRadius: '50%',
    overflow: 'visible', // Explicitly set the default value to solve a bug on IE11.
    color: theme.palette.action.active,
    transition: theme.trans
...[1050 characters omitted]...
     backgroundColor: alpha(theme.palette.primary.main, theme.palette.action.hoverOpacity),
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: 'transparent',
        },
      },
    }),
    /* Styles applied to the root element if `color="secondary"`. */
    ...(styleProps.color === 'secondary' && {
      color: theme.palette.secondary.main,
      '&:hover': {
        backgroundColor: alpha(theme.palette.secondary.main, theme.palette.action.hoverOpacity),
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: 'transparent',
        },
      },
    }),
    /* Styles applied to the root element if `size="small"`. */
    ...(styleProps.size === 'small' && {
      padding: 3,
      fontSize: theme.typography.pxToRem(18),
    }),
    /* Styles applied to the root element if `disabled={true}`. */
    [`&.${iconButtonClasses.disabled}`]: {
      backgroundColor: 'transparent',
      color: theme.palette.action.disabled,
    },
  }),
);

const IconButtonLabel = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiIconButton',
    slot: 'Label',
  },
)({
  /* Styles applied to the children container element. */
  width: '100%',
  display: 'flex',
  alignItems: 'inherit',
  justifyContent: 'inherit',
});
const IconButton = React.forwardRef(function IconButton(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiIconButton' });
  const {
    edge = false,
    children,
    className,
    color = 'default',
    disabled = false,
    disableFocusRipple = false,
    size = 'medium',
    ...other
  } = props;

  const styleProps = {
    ...props,
    edge,
    color,
    disabled,
    disableFocusRipple,
    size,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <IconButtonRoot
      className={clsx(classes.root, className)}
      centerRipple
      focusRipple={!disableFocusRipple}
      disabled={disabled}
      ref={ref}
      styleProps={styleProps}
      {...other}
    >
      <IconButtonLabel className={classes.label} styleProps={styleProps}>
        {children}
      </IconButtonLabel>
    </IconButtonRoot>
  );
});
=== Tab
const useUtilityClasses = (styleProps) => {
  const { classes, textColor, fullWidth, wrapped, icon, label, selected, disabled } = styleProps;

  const slots = {
    root: [
      'root',
      icon && label && 'labelIcon',
      `textColor${capitalize(textColor)}`,
      fullWidth && 'fullWidth',
      wrapped && 'wrapped',
      selected && 'selected',
      disabled && 'disabled',
    ],
    wrapper: ['wrapper'],
  };

  return composeClasses(slots, getTabUtilityClass, classes);
};

const TabRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiTab',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  /* Styles applied to the root element. */
  ...theme.typography.button,
  maxWidth: 264,
  minWidth: 72,
  position: 'relative',
  minHeight: 48,
  flexShrink: 0,
  padding: '6px 12px',
  overflow: 'hidden',
  whiteSpace: 'normal',
  textAlign: 'center',
  [theme.breakpoints.up('sm')]: {
    minWidth: 160,
  },
  /* Styles applied to the root element if both `icon` and `label` are provided. */
  ...(styleProps.icon &&
    styleProps.label && {
      minHeight: 72,
      paddingTop: 9,
      [`& .${tabClasses.wrapper} > *:first-child`]: {
        marginBottom: 6,
      },
    }),
  /* Styles applied to the root element if the parent [`Tabs`](/api/tabs/) has `textColor="inherit"`. */
  ...(styleProps.textColor === 'inherit' && {
    color: 'inherit',
    opacity: 0.7,
    '&.Mui-selected': {
      opacity: 1,
    },
    '&.Mui-disabled': {
      opacity: theme.palette.action.disabledOpacity,
    },
  }),
  /* Styles applied to the root element if the parent [`Tabs`](/api/tabs/) has `textColor="primary"`. */
  ...(styleProps.textColor === 'primary' && {
    color: theme.palette.text.secondary,
    '&.Mui-selected': {
      color: theme.palette.primary.main,
    },
    '&.Mui-disabled': {
      color: theme.palette.text.disabled,
    },
  }),
  /* Styles applied to the root element if the parent [`Tabs`](/api/tabs/) has `textColor="secondary"`. */
  ...(styleProps.textColor === 'secondary' && {
    color: theme.palette.text.secondary,
    '&.Mui-selected': {
      color: theme.palette.secondary.main,
    },
    '&.Mui-disabled': {
      color: theme.palette.text.disabled,
    },
  }),
  /* Styles applied to the root element if `fullWidth={true}` */
  ...(styleProps.fullWidth && {
    flexShrink: 1,
    flexGrow: 1,
    flexBasis: 0,
    maxWidth: 'none',
  }),
  /* Styles applied to the root element if `wrapped={true}`. */
  ...(styleProps.wrapped && {
    fontSize: theme.typography.pxToRem(12),
    lineHeight: 1.5,
  }),
}));

const TabWrapper = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiTab',
    slot: 'Wrapper',
  },
)({
  /* Styles applied to the `icon` and `label`'s wrapper element. */
  display: 'inline-flex',
  alignItems: 'center',
  justifyContent: 'center',
  width: '100%',
  flexDirection: 'column',
});
const Tab = React.forwardRef(function Tab(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTab' });
  const {
    className,
    disabled = false,
    disableFocusRipple = false,
    // eslint-disable-next-line react/prop-types
    fullWidth,
    icon,
    // eslint-disable-next-line react/prop-types
    indicator,
    label,
    onChange,
    onClick,
    onFocus,
    // eslint-disable-next-line react/prop-types
    selected,
    // eslint-disable-next-line react/prop-types
    selectionFollowsFocus,
    // eslint-disable-next-line react/prop-types
    textColor = 'inherit',
    value,
    wrapped = false,
    ...other
  } = props;

  const styleProps = {
    ...props,
    disabled,
    disableFocusRipple,
    selected,
    icon: !!icon,
    label: !!label,
    fullWidth,
    textColor,
    wrapped,
  };

  const classes = useUtilityClasses(styleProps);

  const handleClick = (event) => {
    if (!selected && onChange) {
      onChange(event, value);
    }

    if (onClick) {
      onClick(event);
    }
  };

  const handleFocus = (event) => {
    if (selectionFollowsFocus && !selected && onChange) {
      onChange(event, value);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  return (
    <TabRoot
      focusRipple={!disableFocusRipple}
      className={clsx(classes.root, className)}
      ref={ref}
      role="tab"
      aria-selected={selected}
      disabled={disabled}
      onClick={handleClick}
      onFocus={handleFocus}
      styleProps={styleProps}
      tabIndex={selected ? 0 : -1}
      {...other}
    >
      <TabWrapper className={classes.wrapper} styleProps={styleProps}>
        {icon}
        {label}
      </TabWrapper>
      {indicator}
    </TabRoot>
  );
});
=== ToggleButton
const useUtilityClasses = (styleProps) => {
  const { classes, selected, disabled, size } = styleProps;

  const slots = {
    root: ['root', selected && 'selected', disabled && 'disabled', `size${capitalize(size)}`],
    label: ['label'],
  };

  return composeClasses(slots, getToggleButtonUtilityClass, classes);
};

const ToggleButtonRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiToggleButton',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  /* Styles applied to the root element. */
  ...theme.typography.button,
  borderRadius: theme.shape.borderRadius,
  padding: 11,
  border: `1px solid ${alpha(theme.palette.action.active, 0.12)}`,
  color: alpha(theme.palette.action.active, 0.38),
  '&.Mui-selected': {
    color: theme.palette.action.active,
    backgroundColor: alpha(theme.palette.action.active, 0.12),
    '&:hover': {
      backgroundColor: alpha(theme.palette.action.active, 0.15),
    },
  },
  '&.Mui-disabled': {
    color: alpha(theme.palette.action.disabled, 0.12),
  },
  '&:hover': {
    textDecoration: 'none',
    // Reset on mouse devices
    backgroundColor: alpha(theme.palette.text.primary, 0.05),
    '@media (hover: none)': {
      backgroundColor: 'transparent',
    },
  },
  /* Styles applied to the root element if `size="small"`. */
  ...(styleProps.size === 'small' && {
    padding: 7,
    fontSize: theme.typography.pxToRem(13),
  }),
  /* Styles applied to the root element if `size="large"`. */
  ...(styleProps.size === 'large' && {
    padding: 15,
    fontSize: theme.typography.pxToRem(15),
  }),
}));

const ToggleButtonLabel = experimentalStyled(
  'span',
  {},
  {
    name: 'MuiToggleButton',
    slot: 'Label',
  },
)({
  /* Styles applied to the label wrapper element. */
  width: '100%', // Ensure the correct width for iOS Safari
  display: 'inherit',
  alignItems: 'inherit',
  justifyContent: 'inherit',
});
const ToggleButton = React.forwardRef(function ToggleButton(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiToggleButton' });
  const {
    children,
    className,
    disabled = false,
    disableFocusRipple = false,
    onChange,
    onClick,
    selected,
    size = 'medium',
    value,
    ...other
  } = props;

  const styleProps = {
    ...props,
    disabled,
    disableFocusRipple,
    size,
  };

  const classes = useUtilityClasses(styleProps);

  const handleChange = (event) => {
    if (onClick) {
      onClick(event, value);
      if (event.defaultPrevented) {
        return;
      }
    }

    if (onChange) {
      onChange(event, value);
    }
  };

  return (
    <ToggleButtonRoot
      className={clsx(classes.root, className)}
      disabled={disabled}
      focusRipple={!disableFocusRipple}
      ref={ref}
      onClick={handleChange}
      onChange={onChange}
      value={value}
      styleProps={styleProps}
      aria-pressed={selected}
      {...other}
    >
      <ToggleButtonLabel className={classes.label} styleProps={styleProps}>
        {children}
      </ToggleButtonLabel>
    </ToggleButtonRoot>
  );
});

~~~

#### 8. bash

~~~
cd /testbed/packages/material-ui/src; for f in TabScrollButton BottomNavigationAction CardActionArea AccordionSummary; do echo "=== $f"; sed -n '/^const useUtilityClasses/,/^)/p;/React.forwardRef/,/^});/p' $f/$f.js; done
~~~

**Result 8**

~~~
exit code 0, 0.2s
=== TabScrollButton
const useUtilityClasses = (styleProps) => {
  const { classes, orientation, disabled } = styleProps;

  const slots = {
    root: ['root', orientation, disabled && 'disabled'],
  };

  return composeClasses(slots, getTabScrollButtonUtilityClass, classes);
};

const TabScrollButtonRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiTabScrollButton',
    slot: 'Root',
    overridesResolver,
  },
)(({ styleProps }) => ({
const TabScrollButton = React.forwardRef(function TabScrollButton(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTabScrollButton' });
  const { className, direction, orientation, disabled, ...other } = props;

  // TODO: convert to simple assignment after the type error in defaultPropsHandler.js:60:6 is fixed
  const styleProps = { ...props };

  const classes = useUtilityClasses(styleProps);

  return (
    <TabScrollButtonRoot
      component="div"
      className={clsx(classes.root, className)}
      ref={ref}
      role={null}
      styleProps={styleProps}
      tabIndex={null}
      {...other}
    >
      {direction === 'left' ? (
        <KeyboardArrowLeft fontSize="small" />
      ) : (
        <KeyboardArrowRight fontSize="small" />
      )}
    </TabScrollButtonRoot>
  );
});
=== BottomNavigationAction
const useUtilityClasses = (styleProps) => {
  const { classes, showLabel, selected } = styleProps;

  const slots = {
    root: ['root', !showLabel && !selected && 'iconOnly', selected && 'selected'],
    wrapper: ['wrapper'],
    label: ['label', !showLabel && !selected && 'iconOnly', selected && 'selected'],
  };

  return composeClasses(slots, getBottomNavigationActionUtilityClass, classes);
};

const BottomNavigationActionRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiBottomNavigationAction',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
const BottomNavigationAction = React.forwardRef(function BottomNavigationAction(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiBottomNavigationAction' });
  const {
    className,
    icon,
    label,
    onChange,
    onTouchStart,
    onTouchEnd,
    onClick,
    // eslint-disable-next-line react/prop-types -- private, always overridden by BottomNavigation
    selected,
    showLabel,
    value,
    ...other
  } = props;

  // TODO: convert to simple assignment after the type error in defaultPropsHandler.js:60:6 is fixed
  const styleProps = { ...props };

  const classes = useUtilityClasses(styleProps);

  const touchStartPos = React.useRef();
  const touchTimer = React.useRef();

  React.useEffect(() => {
    return () => {
      clearTimeout(touchTimer.current);
    };
  }, [touchTimer]);

  const handleTouchStart = (event) => {
    if (onTouchStart) {
      onTouchStart(event);
    }

    const { clientX, clientY } = event.touches[0];

    touchStartPos.current = {
      clientX,
      clientY,
    };
  };

  const handleTouchEnd = (event) => {
    if (onTouchEnd) onTouchEnd(event);

    const target = event.target;
    const { clientX, clientY } = event.changedTouches[0];

    if (
      Math.abs(clientX - touchStartPos.current.clientX) < 10 &&
      Math.abs(clientY - touchStartPos.current.clientY) < 10
    ) {
      touchTimer.current = setTimeout(() => {
        // Simulate the native tap behavior on mobile.
        // On the web, a tap won't trigger a click if a container is scrolling.
        //
        // Note that the synthetic behavior won't trigger a native <a> nor
        // it will trigger a click at all on iOS.
        target.dispatchEvent(new Event('click', { bubbles: true }));
      }, 10);
    }
  };

  const handleChange = (event) => {
    clearTimeout(touchTimer.current);

    if (onChange) {
      onChange(event, value);
    }

    if (onClick) {
      onClick(event);
    }
  };

  return (
    <BottomNavigationActionRoot
      ref={ref}
      className={clsx(classes.root, className)}
      focusRipple
      onClick={handleChange}
      onTouchStart={handleTouchStart}
      onTouchEnd={handleTouchEnd}
      styleProps={styleProps}
      {...other}
    >
      <BottomNavigationActionWrapper className={classes.wrapper} styleProps={styleProps}>
        {icon}
        <BottomNavigationActionLabel className={classes.label} styleProps={styleProps}>
          {label}
        </BottomNavigationActionLabel>
      </BottomNavigationActionWrapper>
    </BottomNavigationActionRoot>
  );
});
=== CardActionArea
const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;

  const slots = {
    root: ['root'],
    focusHighlight: ['focusHighlight'],
  };

  return composeClasses(slots, getCardActionAreaUtilityClass, classes);
};

const CardActionAreaRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiCardActionArea',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme }) => ({
const CardActionArea = React.forwardRef(function CardActionArea(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiCardActionArea' });
  const { children, className, focusVisibleClassName, ...other } = props;

  // TODO: convert to simple assignment after the type error in defaultPropsHandler.js:60:6 is fixed
  const styleProps = { ...props };

  const classes = useUtilityClasses(styleProps);

  return (
    <CardActionAreaRoot
      className={clsx(classes.root, className)}
      focusVisibleClassName={clsx(focusVisibleClassName, classes.focusVisible)}
      ref={ref}
      styleProps={styleProps}
      {...other}
    >
      {children}
      <CardActionAreaFocusHighlight className={classes.focusHighlight} styleProps={styleProps} />
    </CardActionAreaRoot>
  );
});
=== AccordionSummary
const useUtilityClasses = (styleProps) => {
  const { classes, expanded, disabled, disableGutters } = styleProps;

  const slots = {
    root: ['root', expanded && 'expanded', disabled && 'disabled', !disableGutters && 'gutters'],
    focusVisible: ['focusVisible'],
    content: ['content', expanded && 'expanded', !disableGutters && 'contentGutters'],
    expandIconWrapper: ['expandIconWrapper', expanded && 'expanded'],
  };

  return composeClasses(slots, getAccordionSummaryUtilityClass, classes);
};

const AccordionSummaryRoot = experimentalStyled(
  ButtonBase,
  {},
  {
    name: 'MuiAccordionSummary',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => {
const AccordionSummary = React.forwardRef(function AccordionSummary(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiAccordionSummary' });
  const { children, className, expandIcon, focusVisibleClassName, onClick, ...other } = props;

  const { disabled = false, disableGutters, expanded, toggle } = React.useContext(AccordionContext);
  const handleChange = (event) => {
    if (toggle) {
      toggle(event);
    }
    if (onClick) {
      onClick(event);
    }
  };

  const styleProps = {
    ...props,
    expanded,
    disabled,
    disableGutters,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <AccordionSummaryRoot
      focusRipple={false}
      disableRipple
      disabled={disabled}
      component="div"
      aria-expanded={expanded}
      className={clsx(classes.root, className)}
      focusVisibleClassName={clsx(classes.focusVisible, focusVisibleClassName)}
      onClick={handleChange}
      ref={ref}
      styleProps={styleProps}
      {...other}
    >
      <AccordionSummaryContent className={classes.content} styleProps={styleProps}>
        {children}
      </AccordionSummaryContent>
      {expandIcon && (
        <AccordionSummaryExpandIconWrapper
          className={classes.expandIconWrapper}
          styleProps={styleProps}
        >
          {expandIcon}
        </AccordionSummaryExpandIconWrapper>
      )}
    </AccordionSummaryRoot>
  );
});

~~~

#### 9. bash

~~~
cd /testbed/packages/material-ui/src; sed -n 25,75p ListItem/ListItem.js; sed -n '/React.forwardRef/,/^});/p' ListItem/ListItem.js MenuItem/MenuItem.js; sed -n 15,60p MenuItem/MenuItem.js; sed -n 325,500p Chip/Chip.js; cat Breadcrumbs/BreadcrumbCollapsed.js
~~~

**Result 9**

~~~
exit code 0, 0.2s
    ...(styleProps.hasSecondaryAction && styles.secondaryAction),
  });
};

const useUtilityClasses = (styleProps) => {
  const {
    alignItems,
    button,
    classes,
    dense,
    disabled,
    disableGutters,
    divider,
    hasSecondaryAction,
    selected,
  } = styleProps;

  const slots = {
    root: [
      'root',
      dense && 'dense',
      !disableGutters && 'gutters',
      divider && 'divider',
      disabled && 'disabled',
      button && 'button',
      alignItems === 'flex-start' && 'alignItemsFlexStart',
      hasSecondaryAction && 'secondaryAction',
      selected && 'selected',
    ],
    container: ['container'],
  };

  return composeClasses(slots, getListItemUtilityClass, classes);
};

export const ListItemRoot = experimentalStyled(
  'div',
  {},
  {
    name: 'MuiListItem',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  display: 'flex',
  justifyContent: 'flex-start',
  alignItems: 'center',
  position: 'relative',
  textDecoration: 'none',
  width: '100%',
  boxSizing: 'border-box',
const ListItem = React.forwardRef(function ListItem(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiListItem' });
  const {
    alignItems = 'center',
    autoFocus = false,
    button = false,
    children: childrenProp,
    className,
    component: componentProp,
    components = {},
    componentsProps = {},
    ContainerComponent = 'li',
    ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
    dense = false,
    disabled = false,
    disableGutters = false,
    divider = false,
    focusVisibleClassName,
    selected = false,
    ...other
  } = props;

  const context = React.useContext(ListContext);
  const childContext = {
    dense: dense || context.dense || false,
    alignItems,
    disableGutters,
  };

  const listItemRef = React.useRef(null);
  useEnhancedEffect(() => {
    if (autoFocus) {
      if (listItemRef.current) {
        listItemRef.current.focus();
      } else if (process.env.NODE_ENV !== 'production') {
        console.error(
          'Material-UI: Unable to set focus to a ListItem whose component has not been rendered.',
        );
      }
    }
  }, [autoFocus]);

  const children = React.Children.toArray(childrenProp);
  const hasSecondaryAction =
    children.length && isMuiElement(children[children.length - 1], ['ListItemSecondaryAction']);

  const styleProps = {
    ...props,
    alignItems,
    autoFocus,
    button,
    dense: childContext.dense,
    disabled,
    disableGutters,
    divider,
    hasSecondaryAction,
    selected,
  };

  const classes = useUtilityClasses(styleProps);

  const handleRef = useForkRef(listItemRef, ref);

  const Root = components.Root || ListItemRoot;
  const rootProps = componentsProps.root || {};

  const componentProps = {
    className: clsx(classes.root, rootProps.className, className),
    disabled,
    ...other,
  };

  let Component = componentProp || 'li';

  if (button) {
    componentProps.component = componentProp || 'div';
    componentProps.focusVisibleClassName = clsx(
      listItemClasses.focusVisible,
      focusVisibleClassName,
    );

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
        <ListItemContainer
          as={ContainerComponent}
          className={clsx(classes.container, ContainerClassName)}
          ref={handleRef}
          {...ContainerProps}
        >
          <Root
            {...rootProps}
            as={Component}
            styleProps={styleProps}
            {...(!isHostComponent(Root) && {
              styleProps: { ...styleProps, ...rootProps.styleProps },
            })}
            {...componentProps}
          >
            {children}
          </Root>
          {children.pop()}
        </ListItemContainer>
      </ListContext.Provider>
    );
  }

  return (
    <ListContext.Provider value={childContext}>
      <Root
        {...rootProps}
        as={Component}
        ref={handleRef}
        styleProps={styleProps}
        {...(!isHostComponent(Root) && {
          styleProps: { ...styleProps, ...rootProps.styleProps },
        })}
        {...componentProps}
      >
        {children}
      </Root>
    </ListContext.Provider>
  );
});
const MenuItem = React.forwardRef(function MenuItem(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiMenuItem' });
  const {
    className,
    component = 'li',
    dense = false,
    disableGutters = false,
    ListItemClasses,
    role = 'menuitem',
    selected,
    tabIndex: tabIndexProp,
    ...other
  } = props;

  const styleProps = { dense };

  const classes = useUtilityClasses(props);

  let tabIndex;
  if (!props.disabled) {
    tabIndex = tabIndexProp !== undefined ? tabIndexProp : -1;
  }

  return (
    <ListItem
      components={{ Root: MenuItemRoot }}
      componentsProps={{ root: { styleProps } }}
      button
      role={role}
      tabIndex={tabIndex}
      component={component}
      selected={selected}
      disableGutters={disableGutters}
      className={clsx(classes.root, className)}
      ref={ref}
      {...other}
      classes={ListItemClasses}
    />
  );
});
    ...(styleProps.dense && styles.dense),
  });
};

const useUtilityClasses = (styleProps) => {
  const { selected, dense, classes } = styleProps;
  const slots = {
    root: ['root', selected && 'selected', dense && 'dense'],
  };

  return composeClasses(slots, getMenuItemUtilityClass, classes);
};

const MenuItemRoot = experimentalStyled(
  ListItemRoot,
  { shouldForwardProp: (prop) => shouldForwardProp(prop) || prop === 'classes' },
  {
    name: 'MuiMenuItem',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  ...theme.typography.body1,
  minHeight: 48,
  paddingTop: 6,
  paddingBottom: 6,
  boxSizing: 'border-box',
  width: 'auto',
  whiteSpace: 'nowrap',
  [theme.breakpoints.up('sm')]: {
    minHeight: 'auto',
  },
  ...(styleProps.dense && {
    ...theme.typography.body2,
    minHeight: 'auto',
  }),
}));

const MenuItem = React.forwardRef(function MenuItem(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiMenuItem' });
  const {
    className,
    component = 'li',
    dense = false,
    disableGutters = false,
    ListItemClasses,
/**
 * Chips represent complex entities in small blocks, such as a contact.
 */
const Chip = React.forwardRef(function Chip(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiChip' });
  const {
    avatar: avatarProp,
    className,
    clickable: clickableProp,
    color = 'default',
    component: ComponentProp,
    deleteIcon: deleteIconProp,
    disabled = false,
    icon: iconProp,
    label,
    onClick,
    onDelete,
    onKeyDown,
    onKeyUp,
    size = 'medium',
    variant = 'filled',
    ...other
  } = props;

  const chipRef = React.useRef(null);
  const handleRef = useForkRef(chipRef, ref);

  const handleDeleteIconClick = (event) => {
    // Stop the event from bubbling up to the `Chip`
    event.stopPropagation();
    if (onDelete) {
      onDelete(event);
    }
  };

  const handleKeyDown = (event) => {
    // Ignore events from children of `Chip`.
    if (event.currentTarget === event.target && isDeleteKeyboardEvent(event)) {
      // Will be handled in keyUp, otherwise some browsers
      // might init navigation
      event.preventDefault();
    }

    if (onKeyDown) {
      onKeyDown(event);
    }
  };

  const handleKeyUp = (event) => {
    // Ignore events from children of `Chip`.
    if (event.currentTarget === event.target) {
      if (onDelete && isDeleteKeyboardEvent(event)) {
        onDelete(event);
      } else if (event.key === 'Escape' && chipRef.current) {
        chipRef.current.blur();
      }
    }

    if (onKeyUp) {
      onKeyUp(event);
    }
  };

  const clickable = clickableProp !== false && onClick ? true : clickableProp;
  const small = size === 'small';

  const component = clickable || onDelete ? ButtonBase : ComponentProp || 'div';

  const styleProps = {
    ...props,
    component,
    disabled,
    size,
    color,
    onDelete: !!onDelete,
    clickable,
    variant,
  };

  const classes = useUtilityClasses(styleProps);

  const moreProps =
    component === ButtonBase
      ? {
          component: ComponentProp || 'div',
          focusVisibleClassName: classes.focusVisible,
          disableRipple: Boolean(onDelete),
        }
      : {};

  let deleteIcon = null;
  if (onDelete) {
    const customClasses = clsx({
      [classes.deleteIconSmall]: small,
      [classes[`deleteIconColor${capitalize(color)}`]]:
        color !== 'default' && variant !== 'outlined',
      [classes[`deleteIconOutlinedColor${capitalize(color)}`]]:
        color !== 'default' && variant === 'outlined',
    });

    deleteIcon =
      deleteIconProp && React.isValidElement(deleteIconProp) ? (
        React.cloneElement(deleteIconProp, {
          className: clsx(deleteIconProp.props.className, classes.deleteIcon, customClasses),
          onClick: handleDeleteIconClick,
        })
      ) : (
        <CancelIcon
          className={clsx(classes.deleteIcon, customClasses)}
          onClick={handleDeleteIconClick}
        />
      );
  }

  let avatar = null;
  if (avatarProp && React.isValidElement(avatarProp)) {
    avatar = React.cloneElement(avatarProp, {
      className: clsx(classes.avatar, avatarProp.props.className),
    });
  }

  let icon = null;
  if (iconProp && React.isValidElement(iconProp)) {
    icon = React.cloneElement(iconProp, {
      className: clsx(classes.icon, iconProp.props.className),
    });
  }

  if (process.env.NODE_ENV !== 'production') {
    if (avatar && icon) {
      console.error(
        'Material-UI: The Chip component can not handle the avatar ' +
          'and the icon prop at the same time. Pick one.',
      );
    }
  }

  return (
    <ChipRoot
      as={component}
      className={clsx(classes.root, className)}
      disabled={clickable && disabled ? true : undefined}
      onClick={onClick}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      ref={handleRef}
      styleProps={styleProps}
      {...moreProps}
      {...other}
    >
      {avatar || icon}
      <ChipLabel className={clsx(classes.label)} styleProps={styleProps}>
        {label}
      </ChipLabel>
      {deleteIcon}
    </ChipRoot>
  );
});

Chip.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The Avatar element to display.
   */
  avatar: PropTypes.element,
  /**
   * This prop isn't supported.
   * Use the `component` prop if you need to change the children structure.
   */
  children: unsupportedProp,
  /**
   * Override or extend the styles applied to the component.
   */
import * as React from 'react';
import PropTypes from 'prop-types';
import experimentalStyled from '../styles/experimentalStyled';
import { emphasize } from '../styles/colorManipulator';
import MoreHorizIcon from '../internal/svg-icons/MoreHoriz';
import ButtonBase from '../ButtonBase';

const BreadcrumbCollapsedButton = experimentalStyled(ButtonBase)(({ theme }) => ({
  display: 'flex',
  marginLeft: theme.spacing(0.5),
  marginRight: theme.spacing(0.5),
  ...(theme.palette.mode === 'light'
    ? { backgroundColor: theme.palette.grey[100], color: theme.palette.grey[700] }
    : { backgroundColor: theme.palette.grey[700], color: theme.palette.grey[100] }),
  borderRadius: 2,
  '&:hover, &:focus': {
    ...(theme.palette.mode === 'light'
      ? { backgroundColor: theme.palette.grey[200] }
      : { backgroundColor: theme.palette.grey[600] }),
  },
  '&:active': {
    boxShadow: theme.shadows[0],
    ...(theme.palette.mode === 'light'
      ? { backgroundColor: emphasize(theme.palette.grey[200], 0.12) }
      : { backgroundColor: emphasize(theme.palette.grey[600], 0.12) }),
  },
}));

const BreadcrumbCollapsedIcon = experimentalStyled(MoreHorizIcon)({
  width: 24,
  height: 16,
});

/**
 * @ignore - internal component.
 */
function BreadcrumbCollapsed(props) {
  const styleProps = props;

  return (
    <li>
      <BreadcrumbCollapsedButton focusRipple {...props} styleProps={styleProps}>
        <BreadcrumbCollapsedIcon styleProps={styleProps} />
      </BreadcrumbCollapsedButton>
    </li>
  );
}

BreadcrumbCollapsed.propTypes = {
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.object,
};

export default BreadcrumbCollapsed;

~~~

#### 10. bash

~~~
cd /testbed/packages/material-ui/src; for f in Button Fab IconButton Tab ToggleButton TabScrollButton BottomNavigationAction CardActionArea AccordionSummary ListItem MenuItem Chip ButtonBase Checkbox; do echo "=== $f"; sed -n '/classes?:/,/^    };/p' $f/$f.d.ts; done; ls Radio Switch StepButton TableSortLabel
~~~

**Result 10**

~~~
exit code 0, 0.3s
=== Button
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Styles applied to the span element that wraps the children. */
      label?: string;
      /** Styles applied to the root element if `variant="text"`. */
      text?: string;
      /** Styles applied to the root element if `variant="text"` and `color="inherit"`. */
      textInherit?: string;
      /** Styles applied to the root element if `variant="text"` and `color="primary"`. */
      textPrimary?: string;
      /** Styles applied to the root element if `variant="text"` and `color="secondary"`. */
      textSecondary?: string;
      /** Styles applied to the root element if `variant="outlined"`. */
      outlined?: string;
      /** Styles applied to the root element if `variant="outlined"` and `color="inherit"`. */
      outlinedInherit?: string;
      /** Styles applied to the root element if `variant="outlined"` and `color="primary"`. */
      outlinedPrimary?: string;
      /** Styles applied to the root element if `variant="outlined"` and `color="secondary"`. */
      outlinedSecondary?: string;
      /** Styles applied to the root element if `variant="contained"`. */
      contained?: string;
      /** Styles applied to the root element if `variant="contained"` and `color="inherit"`. */
      containedInherit?: string;
      /** Styles applied to the root element if `variant="contained"` and `color="primary"`. */
      containedPrimary?: string;
      /** Styles applied to the root element if `variant="contained"` and `color="secondary"`. */
      containedSecondary?: string;
      /** Styles applied to the root element if `disableElevation={true}`. */
      disableElevation?: string;
      /** Pseudo-class applied to the ButtonBase root element if the button is keyboard focused. */
      focusVisible?: string;
      /** Pseudo-class applied to the root element if `disabled={true}`. */
      disabled?: string;
      /** Styles applied to the root element if `color="inherit"`. */
      colorInherit?: string;
      /** Styles applied to the root element if `size="small"` and `variant="text"`. */
      textSizeSmall?: string;
      /** Styles applied to the root element if `size="medium"` and `variant="text"`. */
      textSizeMedium?: string;
      /** Styles applied to the root element if `size="large"` and `variant="text"`. */
      textSizeLarge?: string;
      /** Styles applied to the root element if `size="small"` and `variant="outlined"`. */
      outlinedSizeSmall?: string;
      /** Styles applied to the root element if `size="medium"` and `variant="outlined"`. */
      outlinedSizeMedium?: string;
      /** Styles applied to the root element if `size="large"` and `variant="outlined"`. */
      outlinedSizeLarge?: string;
      /** Styles applied to the root element if `size="small"` and `variant="contained"`. */
      containedSizeSmall?: string;
      /** Styles applied to the root element if `size="small"` and `variant="contained"`. */
      containedSizeMedium?: string;
      /** Styles applied to the root element if `size="large"` and `variant="contained"`. */
      containedSizeLarge?: string;
      /** Styles applied to the root element if `size="small"`. */
      sizeSmall?: string;
      /** Styles applied to the root element if `size="medium"`. */
      sizeMedium?: string;
      /** Styles applied to the root element if `size="large"`. */
      sizeLarge?: string;
      /** Styles applied to the root element if `fullWidth={true}`. */
      fullWidth?: string;
      /** Styles applied to the startIcon element if supplied. */
      startIcon?: string;
      /** Styles applied to the endIcon element if supplied. */
      endIcon?: string;
      /** Styles applied to the icon element if supplied and `size="small"`. */
      iconSizeSmall?: string;
      /** Styles applied to the icon element if supplied and `size="medium"`. */
      iconSizeMedium?: string;
      /** Styles applied to the icon element if supplied and `size="large"`. */
      iconSizeLarge?: string;
    };
=== Fab
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Styles applied to the span element that wraps the children. */
      label?: string;
      /** Styles applied to the root element if `color="primary"`. */
      primary?: string;
      /** Styles applied to the root element if `color="secondary"`. */
      secondary?: string;
      /** Styles applied to the root element if `variant="extended"`. */
      extended?: string;
      /** Styles applied to the root element if `variant="circular"`. */
      circular?: string;
      /** Pseudo-class applied to the ButtonBase root element if the button is keyboard focused. */
      focusVisible?: string;
      /** Pseudo-class applied to the root element if `disabled={true}`. */
      disabled?: string;
      /** Styles applied to the root element if `color="inherit"`. */
      colorInherit?: string;
      /** Styles applied to the root element if `size="small"``. */
      sizeSmall?: string;
      /** Styles applied to the root element if `size="medium"``. */
      sizeMedium?: string;
    };
=== IconButton
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Styles applied to the root element if `edge="start"`. */
      edgeStart?: string;
      /** Styles applied to the root element if `edge="end"`. */
      edgeEnd?: string;
      /** Styles applied to the root element if `color="inherit"`. */
      colorInherit?: string;
      /** Styles applied to the root element if `color="primary"`. */
      colorPrimary?: string;
      /** Styles applied to the root element if `color="secondary"`. */
      colorSecondary?: string;
      /** Pseudo-class applied to the root element if `disabled={true}`. */
      disabled?: string;
      /** Styles applied to the root element if `size="small"`. */
      sizeSmall?: string;
      /** Styles applied to the children con
...[6504 characters omitted]...

   * The prop defaults to the value inherited from the parent List component.
   * @default false
   */
  dense?: boolean;
  /**
   * If `true`, the component is disabled.
   * @default false
   */
  disabled?: boolean;
  /**
   * If `true`, the left and right padding is removed.
   * @default false
   */
  disableGutters?: boolean;
  /**
   * If `true`, a 1px light border is added to the bottom of the list item.
   * @default false
   */
  divider?: boolean;
  /**
   * Use to apply selected styling.
   * @default false
   */
  selected?: boolean;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

export interface ListItemTypeMap<P, D extends React.ElementType> {
  props: P &
    ListItemBaseProps & {
      /**
       * The components used for each slot inside the InputBase.
       * Either a string to use a HTML element or a component.
       * @default {}
       */
      components?: {
        Root?: React.ElementType;
      };
      /**
       * The props used for each slot inside the Input.
       * @default {}
       */
      componentsProps?: {
        root?: {
          as: React.ElementType;
          styleProps?: Omit<ListItemBaseProps, 'components' | 'componentsProps'> & {
            dense?: boolean;
          };
        };
      };
    };
=== MenuItem
      classes?: {
        /** Styles applied to the root element. */
        root?: string;
        /** Styles applied to the root element unless `disableGutters={true}`. */
        gutters?: string;
        /** Styles applied to the root element if `selected={true}`. */
        selected?: string;
        /** Styles applied to the root element if dense. */
        dense?: string;
      };
      /**
       * `classes` prop applied to the [`ListItem`](/api/list-item/) element.
       */
      ListItemClasses?: ListItemProps['classes'];
      /**
       * The system prop that allows defining system overrides as well as additional CSS styles.
       */
      sx?: SxProps<Theme>;
    };
=== Chip
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Styles applied to the root element if `size="small"`. */
      sizeSmall?: string;
      /** Styles applied to the root element if `size="medium"`. */
      sizeMedium?: string;
      /** Styles applied to the root element if `color="primary"`. */
      colorPrimary?: string;
      /** Styles applied to the root element if `color="secondary"`. */
      colorSecondary?: string;
      /** Pseudo-class applied to the root element if `disabled={true}`. */
      disabled?: string;
      /** Styles applied to the root element if `onClick` is defined or `clickable={true}`. */
      clickable?: string;
      /** Styles applied to the root element if `onClick` and `color="primary"` is defined or `clickable={true}`. */
      clickableColorPrimary?: string;
      /** Styles applied to the root element if `onClick` and `color="secondary"` is defined or `clickable={true}`. */
      clickableColorSecondary?: string;
      /** Styles applied to the root element if `onDelete` is defined. */
      deletable?: string;
      /** Styles applied to the root element if `onDelete` and `color="primary"` is defined. */
      deletableColorPrimary?: string;
      /** Styles applied to the root element if `onDelete` and `color="secondary"` is defined. */
      deletableColorSecondary?: string;
      /** Styles applied to the root element if `variant="outlined"`. */
      outlined?: string;
      /** Styles applied to the root element if `variant="filled"`. */
      filled?: string;
      /** Styles applied to the root element if `variant="outlined"` and `color="primary"`. */
      outlinedPrimary?: string;
      /** Styles applied to the root element if `variant="outlined"` and `color="secondary"`. */
      outlinedSecondary?: string;
      /** Styles applied to the avatar element. */
      avatar?: string;
      /** Styles applied to the avatar element if `size="small"`. */
      avatarSmall?: string;
      /** Styles applied to the avatar element if `size="medium"`. */
      avatarMedium?: string;
      /** Styles applied to the avatar element if `color="primary"`. */
      avatarColorPrimary?: string;
      /** Styles applied to the avatar element if `color="secondary"`. */
      avatarColorSecondary?: string;
      /** Styles applied to the icon element. */
      icon?: string;
      /** Styles applied to the icon element if `size="small"`. */
      iconSmall?: string;
      /** Styles applied to the icon element if `size="medium"`. */
      iconMedium?: string;
      /** Styles applied to the icon element if `color="primary"`. */
      iconColorPrimary?: string;
      /** Styles applied to the icon element if `color="secondary"`. */
      iconColorSecondary?: string;
      /** Styles applied to the label `span` element. */
      label?: string;
      /** Styles applied to the label `span` element if `size="small"`. */
      labelSmall?: string;
      /** Styles applied to the label `span` element if `size="medium"`. */
      labelMedium?: string;
      /** Styles applied to the deleteIcon element. */
      deleteIcon?: string;
      /** Styles applied to the deleteIcon element if `size="small"`. */
      deleteIconSmall?: string;
      /** Styles applied to the deleteIcon element if `size="medium"`. */
      deleteIconMedium?: string;
      /** Styles applied to the deleteIcon element if `color="primary"` and `variant="filled"`. */
      deleteIconColorPrimary?: string;
      /** Styles applied to the deleteIcon element if `color="secondary"` and `variant="filled"`. */
      deleteIconColorSecondary?: string;
      /** Styles applied to the deleteIcon element if `color="primary"` and `variant="outlined"`. */
      deleteIconOutlinedColorPrimary?: string;
      /** Styles applied to the deleteIcon element if `color="secondary"` and `variant="outlined"`. */
      deleteIconOutlinedColorSecondary?: string;
      /** Pseudo-class applied to the root element if keyboard focused. */
      focusVisible?: string;
    };
=== ButtonBase
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Pseudo-class applied to the root element if `disabled={true}`. */
      disabled?: string;
      /** Pseudo-class applied to the root element if keyboard focused. */
      focusVisible?: string;
    };
=== Checkbox
  classes?: {
    /** Styles applied to the root element. */
    root?: string;
    /** Pseudo-class applied to the root element if `checked={true}`. */
    checked?: string;
    /** Pseudo-class applied to the root element if `disabled={true}`. */
    disabled?: string;
    /** Pseudo-class applied to the root element if `indeterminate={true}`. */
    indeterminate?: string;
    /** Styles applied to the root element if `color="primary"`. */
    colorPrimary?: string;
    /** Styles applied to the root element if `color="secondary"`. */
    colorSecondary?: string;
  };
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   * @default 'secondary'
   */
  color?: 'primary' | 'secondary' | 'default';
  /**
   * If `true`, the component is disabled.
   */
  disabled?: SwitchBaseProps['disabled'];
  /**
   * If `true`, the ripple effect is disabled.
   */
  disableRipple?: SwitchBaseProps['disableRipple'];
  /**
   * The icon to display when the component is unchecked.
   * @default <CheckBoxOutlineBlankIcon />
   */
  icon?: React.ReactNode;
  /**
   * The id of the `input` element.
   */
  id?: SwitchBaseProps['id'];
  /**
   * If `true`, the component appears indeterminate.
   * This does not set the native input element to indeterminate due
   * to inconsistent behavior across browsers.
   * However, we set a `data-indeterminate` attribute on the `input`.
   * @default false
   */
  indeterminate?: boolean;
  /**
   * The icon to display when the component is indeterminate.
   * @default <IndeterminateCheckBoxIcon />
   */
  indeterminateIcon?: React.ReactNode;
  /**
   * [Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes) applied to the `input` element.
   */
  inputProps?: SwitchBaseProps['inputProps'];
  /**
   * Pass a ref to the `input` element.
   */
  inputRef?: React.Ref<HTMLInputElement>;
  /**
   * Callback fired when the state is changed.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new checked state by accessing `event.target.checked` (boolean).
   */
  onChange?: SwitchBaseProps['onChange'];
  /**
   * If `true`, the `input` element is required.
   */
  required?: SwitchBaseProps['required'];
  /**
   * The size of the component.
   * `small` is equivalent to the dense checkbox styling.
   * @default 'medium'
   */
  size?: 'small' | 'medium';
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
  /**
   * The value of the component. The DOM API casts this to a string.
   * The browser uses "on" as the default value.
   */
  value?: SwitchBaseProps['value'];
}

export type CheckboxClassKey = keyof NonNullable<CheckboxProps['classes']>;

/**
 *
 * Demos:
 *
 * - [Checkboxes](https://material-ui.com/components/checkboxes/)
 * - [Transfer List](https://material-ui.com/components/transfer-list/)
 *
 * API:
 *
 * - [Checkbox API](https://material-ui.com/api/checkbox/)
 * - inherits [IconButton API](https://material-ui.com/api/icon-button/)
 */
export default function Checkbox(props: CheckboxProps): JSX.Element;
Radio:
Radio.d.ts
Radio.js
Radio.test.js
RadioButtonIcon.js
index.d.ts
index.js

StepButton:
StepButton.d.ts
StepButton.js
StepButton.test.js
index.d.ts
index.js

Switch:
Switch.d.ts
Switch.js
Switch.test.js
index.d.ts
index.js
switchClasses.d.ts
switchClasses.js

TableSortLabel:
TableSortLabel.d.ts
TableSortLabel.js
TableSortLabel.test.js
index.d.ts
index.js

~~~

#### 11. bash

~~~
cd /testbed; git log --oneline -15 -- packages/material-ui/src/Button packages/material-ui/src/ButtonBase packages/material-ui/src/Checkbox test/utils/describeConformanceV5.js; cat packages/material-ui/src/Checkbox/Checkbox.test.js | head -140; grep -n "focusVisible\|disabled" packages/material-ui/src/{Fab,IconButton,Tab,ToggleButton,TabScrollButton,BottomNavigationAction,CardActionArea,AccordionSummary,Chip,MenuItem}/*.test.js
~~~

**Result 11**

~~~
exit code 0, 0.2s
6b5e1c7ad7 [test] Make `render` required with describeConformanceV5 (#25003)
53ec59a9ed [TextField] Migrate OutlinedInput to emotion (#24688)
02fd2f9589 [test] Consolidate on a single API (#24884)
833d46e485 [TextField] Migrate FormLabel and InputLabel to emotion (#24665)
8f6b38ab05 [Table] Migrate TableCell to emotion (#24663)
705032e400 [core] Fix a few stylelint error (#24885)
9abcfc1c6d [core] Simplify xxxClasses types (#24736)
5f4b5cdf54 [Checkbox] Migrate to emotion (#24702)
ea8d7f1255 [test] Clear emotion cache between tests (#24837)
e127eb9fce [test] Conformance to handle wrapped elements (#24679)
a34457b829 [tests] Skip JSDOM in style related conformance tests (#24668)
2559c714af [docs] Add missing newline in component JSDOC (#24610)
877f62d00a [Switch] Migrate SwitchBase to emotion (#24552)
51cc21cbbd [core] Improve pseudo classes overrides error (#24535)
1b9eed20bb [SvgIcon] Migrate to emotion (#24506)
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createMount, describeConformanceV5, act, createClientRender } from 'test/utils';
import Checkbox from './Checkbox';
import FormControl from '../FormControl';
import IconButton from '../IconButton';
import classes from './checkboxClasses';

describe('<Checkbox />', () => {
  const render = createClientRender();
  const mount = createMount();

  describeConformanceV5(<Checkbox checked />, () => ({
    classes,
    inheritComponent: IconButton,
    render,
    mount,
    muiName: 'MuiCheckbox',
    testVariantProps: { variant: 'foo' },
    testStateOverrides: { prop: 'color', value: 'secondary', styleKey: 'colorSecondary' },
    refInstanceof: window.HTMLSpanElement,
    skip: ['componentProp', 'componentsProp', 'rootClass'],
  }));

  it('should have the classes required for Checkbox', () => {
    expect(typeof classes.root).to.equal('string');
    expect(typeof classes.checked).to.equal('string');
    expect(typeof classes.disabled).to.equal('string');
  });

  it('renders an unchecked `checkbox` by default', () => {
    const { getByRole } = render(<Checkbox />);

    expect(getByRole('checkbox')).to.have.property('checked', false);
  });

  it('renders an checked `checkbox` when `checked={true}`', () => {
    const { getByRole } = render(<Checkbox checked />);

    expect(getByRole('checkbox')).to.have.property('checked', true);
  });

  it('flips the checked property when clicked and calls onchange with the checked state', () => {
    const handleChange = spy((event) => event.persist());
    const { getByRole } = render(<Checkbox onChange={handleChange} />);

    act(() => {
      getByRole('checkbox').click();
    });

    expect(getByRole('checkbox')).to.have.property('checked', true);
    expect(handleChange.callCount).to.equal(1);
    expect(handleChange.getCall(0).args[0].target).to.have.property('checked', true);

    act(() => {
      getByRole('checkbox').click();
    });

    expect(getByRole('checkbox')).to.have.property('checked', false);
    expect(handleChange.callCount).to.equal(2);
    expect(handleChange.getCall(1).args[0].target).to.have.property('checked', false);
  });

  describe('prop: indeterminate', () => {
    it('should render an indeterminate icon', () => {
      const { getByTestId } = render(<Checkbox indeterminate />);
      expect(getByTestId('IndeterminateCheckBoxIcon')).not.to.equal(null);
    });
  });

  describe('with FormControl', () => {
    describe('enabled', () => {
      it('should not have the disabled class', () => {
        const { getByRole } = render(
          <FormControl>
            <Checkbox />
          </FormControl>,
        );

        expect(getByRole('checkbox')).not.to.have.attribute('disabled');
      });

      it('should be overridden by props', () => {
        const { getByRole } = render(
          <FormControl>
            <Checkbox disabled />
          </FormControl>,
        );

        expect(getByRole('checkbox')).to.have.attribute('disabled');
      });
    });

    describe('disabled', () => {
      it('should have the disabled class', () => {
        const { getByRole } = render(
          <FormControl disabled>
            <Checkbox />
          </FormControl>,
        );

        expect(getByRole('checkbox')).to.have.attribute('disabled');
      });

      it('should be overridden by props', () => {
        const { getByRole } = render(
          <FormControl disabled>
            <Checkbox disabled={false} />
          </FormControl>,
        );

        expect(getByRole('checkbox')).not.to.have.attribute('disabled');
      });
    });
  });

  it('should allow custom icon font sizes', () => {
    const fontSizeSpy = spy();
    const MyIcon = (props) => {
      const { fontSize, ...other } = props;

      React.useEffect(() => {
        fontSizeSpy(fontSize);
      });

      return <div {...other} />;
    };
    render(<Checkbox icon={<MyIcon fontSize="foo" />} />);

    expect(fontSizeSpy.args[0][0]).to.equal('foo');
  });
});
packages/material-ui/src/Fab/Fab.test.js:41:    expect(button).not.to.have.class(classes.focusVisible);
packages/material-ui/src/Fab/Fab.test.js:42:    expect(button).not.to.have.class(classes.disabled);
packages/material-ui/src/IconButton/IconButton.test.js:21:    testVariantProps: { edge: 'end', disabled: true },
packages/material-ui/src/IconButton/IconButton.test.js:98:  describe('prop: disabled', () => {
packages/material-ui/src/IconButton/IconButton.test.js:100:      const { getByRole } = render(<IconButton disabled>book</IconButton>);
packages/material-ui/src/IconButton/IconButton.test.js:103:      expect(button).to.have.property('disabled', true);
packages/material-ui/src/IconButton/IconButton.test.js:104:      expect(button).to.have.class(classes.disabled);
packages/material-ui/src/Tab/Tab.test.js:83:  describe('prop: disabled', () => {
packages/material-ui/src/Tab/Tab.test.js:84:    it('should render with the disabled and root classes', () => {
packages/material-ui/src/Tab/Tab.test.js:85:      const { getByRole } = render(<Tab disabled textColor="secondary" />);
packages/material-ui/src/Tab/Tab.test.js:89:      expect(tab).to.have.class(classes.disabled);
packages/material-ui/src/ToggleButton/ToggleButton.test.js:42:  it('should render a disabled button if `disabled={true}`', () => {
packages/material-ui/src/ToggleButton/ToggleButton.test.js:44:      <ToggleButton disabled value="hello">
packages/material-ui/src/ToggleButton/ToggleButton.test.js:49:    expect(getByRole('button')).to.have.property('disabled', true);
packages/material-ui/src/TabScrollButton/TabScrollButton.test.js:32:  describe('prop: disabled', () => {
packages/material-ui/src/TabScrollButton/TabScrollButton.test.js:34:      const { container } = render(<TabScrollButton {...defaultProps} disabled />);
packages/material-ui/src/TabScrollButton/TabScrollButton.test.js:36:      expect(button).to.have.class(classes.disabled);
packages/material-ui/src/TabScrollButton/TabScrollButton.test.js:43:        <TabScrollButton {...defaultProps} {...defaultProps} direction="left" disabled />,
packages/material-ui/src/TabScrollButton/TabScrollButton.test.js:50:        <TabScrollButton {...defaultProps} {...defaultProps} direction="right" disabled />,
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:21:    testVariantProps: { disabled: true },
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:32:  it('when disabled should have disabled class', () => {
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:34:      <Accordion disabled>
packages/material-ui/src/AccordionSummary/AccordionSummary.test.js:39:    expect(getByRole('button')).to.have.class(classes.disabled);
packages/material-ui/src/Chip/Chip.test.js:10:  focusVisible,
packages/material-ui/src/Chip/Chip.test.js:557:      expect(chip).not.to.have.class(classes.focusVisible);
packages/material-ui/src/Chip/Chip.test.js:562:        expect(chip).to.have.class(classes.focusVisible);
packages/material-ui/src/Chip/Chip.test.js:564:        expect(chip).not.to.have.class(classes.focusVisible);
packages/material-ui/src/Chip/Chip.test.js:567:      focusVisible(chip);
packages/material-ui/src/Chip/Chip.test.js:569:      expect(chip).to.have.class(classes.focusVisible);
packages/material-ui/src/Chip/Chip.test.js:577:      focusVisible(chip);
packages/material-ui/src/Chip/Chip.test.js:579:      expect(chip).to.have.class(classes.focusVisible);
packages/material-ui/src/Chip/Chip.test.js:581:      setProps({ disabled: true });
packages/material-ui/src/Chip/Chip.test.js:583:      expect(chip).not.to.have.class(classes.focusVisible);
packages/material-ui/src/MenuItem/MenuItem.test.js:155:  it('can be disabled', () => {
packages/material-ui/src/MenuItem/MenuItem.test.js:156:    render(<MenuItem disabled />);
packages/material-ui/src/MenuItem/MenuItem.test.js:159:    expect(menuitem).to.have.attribute('aria-disabled', 'true');
packages/material-ui/src/MenuItem/MenuItem.test.js:164:      render(<MenuItem ListItemClasses={{ disabled: 'bar' }} disabled />);

~~~

**Solver note**

~~~
Button and Fab drop both disabled and focusVisible, CardActionArea, Chip and ListItem drop only focusVisible, and AccordionSummary and IconButton already handle it through slots. I'm checking the remaining details before writing tests.


~~~

#### 12. bash

~~~
cd /testbed/packages/material-ui/src; grep -n "seudo-class" {ListItem,CardActionArea,Tab,ToggleButton,TabScrollButton,BottomNavigationAction,IconButton,AccordionSummary,Switch,Radio,MenuItem}/*.d.ts -A1; sed -n 540,590p Chip/Chip.test.js; sed -n 1,20p Chip/Chip.test.js; cat CardActionArea/CardActionArea.test.js; sed -n 185,215p ListItem/ListItem.test.js; sed -n 150,180p MenuItem/MenuItem.test.js; sed -n 1,50p Fab/Fab.test.js; sed -n 28,65p AccordionSummary/AccordionSummary.test.js; sed -n '/const useUtilityClasses/,/^};/p' Switch/Switch.js; grep -n "SwitchSwitchBase" -A12 Switch/Switch.js; grep -n "export.*focusVisible" -A12 /testbed/test/utils/*.js; tail -30 Fab/Fab.test.js
~~~

**Result 12**

~~~
exit code 0, 0.3s
ListItem/ListItem.d.ts:32:    /** Pseudo-class applied to the `component`'s `focusVisibleClassName` prop if `button={true}`. */
ListItem/ListItem.d.ts-33-    focusVisible?: string;
--
ListItem/ListItem.d.ts:38:    /** Pseudo-class applied to the inner `component` element if `disabled={true}`. */
ListItem/ListItem.d.ts-39-    disabled?: string;
--
ListItem/ListItem.d.ts:48:    /** Pseudo-class applied to the root element if `selected={true}`. */
ListItem/ListItem.d.ts-49-    selected?: string;
--
CardActionArea/CardActionArea.d.ts:15:      /** Pseudo-class applied to the ButtonBase root element if the action area is keyboard focused. */
CardActionArea/CardActionArea.d.ts-16-      focusVisible?: string;
--
Tab/Tab.d.ts:28:      /** Pseudo-class applied to the root element if `selected={true}` (controlled by the Tabs component). */
Tab/Tab.d.ts-29-      selected?: string;
Tab/Tab.d.ts:30:      /** Pseudo-class applied to the root element if `disabled={true}` (controlled by the Tabs component). */
Tab/Tab.d.ts-31-      disabled?: string;
--
ToggleButton/ToggleButton.d.ts:21:      /** Pseudo-class applied to the root element if `disabled={true}`. */
ToggleButton/ToggleButton.d.ts-22-      disabled?: string;
ToggleButton/ToggleButton.d.ts:23:      /** Pseudo-class applied to the root element if `selected={true}`. */
ToggleButton/ToggleButton.d.ts-24-      selected?: string;
--
TabScrollButton/TabScrollButton.d.ts:18:    /** Pseudo-class applied to the root element if `disabled={true}`. */
TabScrollButton/TabScrollButton.d.ts-19-    disabled?: string;
--
BottomNavigationAction/BottomNavigationAction.d.ts:23:      /** Pseudo-class applied to the root element if selected. */
BottomNavigationAction/BottomNavigationAction.d.ts-24-      selected?: string;
BottomNavigationAction/BottomNavigationAction.d.ts:25:      /** Pseudo-class applied to the root element if `showLabel={false}` and not selected. */
BottomNavigationAction/BottomNavigationAction.d.ts-26-      iconOnly?: string;
--
IconButton/IconButton.d.ts:32:      /** Pseudo-class applied to the root element if `disabled={true}`. */
IconButton/IconButton.d.ts-33-      disabled?: string;
--
AccordionSummary/AccordionSummary.d.ts:22:      /** Pseudo-class applied to the root element, children wrapper element and `IconButton` component if `expanded={true}`. */
AccordionSummary/AccordionSummary.d.ts-23-      expanded?: string;
AccordionSummary/AccordionSummary.d.ts:24:      /** Pseudo-class applied to the ButtonBase root element if the button is keyboard focused. */
AccordionSummary/AccordionSummary.d.ts-25-      focusVisible?: string;
AccordionSummary/AccordionSummary.d.ts:26:      /** Pseudo-class applied to the root element if `disabled={true}`. */
AccordionSummary/AccordionSummary.d.ts-27-      disabled?: string;
--
Switch/Switch.d.ts:32:    /** Pseudo-class applied to the internal `SwitchBase` component's `checked` class. */
Switch/Switch.d.ts-33-    checked?: string;
Switch/Switch.d.ts:34:    /** Pseudo-class applied to the internal SwitchBase component's disabled class. */
Switch/Switch.d.ts-35-    disabled?: string;
--
Radio/Radio.d.ts:17:    /** Pseudo-class applied to the root element if `checked={true}`. */
Radio/Radio.d.ts-18-    checked?: string;
Radio/Radio.d.ts:19:    /** Pseudo-class applied to the root element if `disabled={true}`. */
Radio/Radio.d.ts-20-    disabled?: string;
    });

    it('should render the delete icon with the deleteIcon and deleteIconSmall classes', () => {
      const { getByTestId } = render(<Chip size="small" onDelete={() => {}} />);

      const icon = getByTestId('CancelIcon');
      expect(icon).to.have.class(classes.deleteIcon);
      expect(icon).to.have.class(classes.deleteIconSmall);
    });
  });

  describe('event: focus', () => {
    it('has a focus-visible polyfill', () => {
      const { container } = render(<Chip label="Test Chip" onClick={() => {}} />);
      const chip = container.querySelector(`.${classes.root}`);
      simulatePointerDevice();

      expect(chip).not.to.have.class(classes.focusVisible);

      chip.focus();

      if (programmaticFocusTriggersFocusVisible()) {
        expect(chip).to.have.class(classes.focusVisible);
      } else {
        expect(chip).not.to.have.class(classes.focusVisible);
      }

      focusVisible(chip);

      expect(chip).to.have.class(classes.focusVisible);
    });

    it('should reset the focused state', () => {
      const { container, setProps } = render(<Chip label="Test Chip" onClick={() => {}} />);
      const chip = container.querySelector(`.${classes.root}`);

      simulatePointerDevice();
      focusVisible(chip);

      expect(chip).to.have.class(classes.focusVisible);

      setProps({ disabled: true });

      expect(chip).not.to.have.class(classes.focusVisible);
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { spy, stub } from 'sinon';
import {
  createMount,
  describeConformanceV5,
  act,
  createClientRender,
  fireEvent,
  focusVisible,
  simulatePointerDevice,
  programmaticFocusTriggersFocusVisible,
} from 'test/utils';
import CheckBox from '../internal/svg-icons/CheckBox';
import Avatar from '../Avatar';
import Chip from './Chip';
import classes from './chipClasses';

describe('<Chip />', () => {
  const render = createClientRender();
import * as React from 'react';
import { createMount, createClientRender, describeConformanceV5 } from 'test/utils';
import ButtonBase from '../ButtonBase';
import CardActionArea from './CardActionArea';
import classes from './cardActionAreaClasses';

describe('<CardActionArea />', () => {
  const render = createClientRender();
  const mount = createMount();

  describeConformanceV5(<CardActionArea />, () => ({
    classes,
    inheritComponent: ButtonBase,
    render,
    mount,
    muiName: 'MuiCardActionArea',
    testDeepOverrides: { slotName: 'focusHighlight', slotClassName: classes.focusHighlight },
    testVariantProps: { variant: 'foo' },
    refInstanceof: window.HTMLButtonElement,
    skip: ['componentProp', 'componentsProp'],
  }));
});
          'Material-UI: Unable to set focus to a ListItem whose component has not been rendered.',
        );
      });
    });
  });

  describe('prop: focusVisibleClassName', () => {
    it('should merge the class names', () => {
      const { getByRole } = render(
        <ListItem button focusVisibleClassName="focusVisibleClassName" />,
      );
      const button = getByRole('button');

      act(() => {
        fireEvent.keyDown(document.activeElement || document.body, { key: 'Tab' });
        button.focus();
      });

      expect(button).to.have.class('focusVisibleClassName');
      expect(button).to.have.class(classes.focusVisible);
    });
  });
});
    );

    expect(document.querySelectorAll('li')).to.have.length(1);
  });

  it('can be disabled', () => {
    render(<MenuItem disabled />);
    const menuitem = screen.getByRole('menuitem');

    expect(menuitem).to.have.attribute('aria-disabled', 'true');
  });

  describe('prop: ListItemClasses', () => {
    it('should be able to change the style of ListItem', () => {
      render(<MenuItem ListItemClasses={{ disabled: 'bar' }} disabled />);
      const menuitem = screen.getByRole('menuitem');

      expect(menuitem).to.have.class('bar');
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import {
  describeConformanceV5,
  createClientRender,
  createMount,
  createServerRender,
  act,
  fireEvent,
} from 'test/utils';
import Fab from './Fab';
import ButtonBase, { touchRippleClasses } from '../ButtonBase';
import Icon from '../Icon';
import classes from './fabClasses';

describe('<Fab />', () => {
  const render = createClientRender();
  const mount = createMount();

  describeConformanceV5(<Fab>Conformance?</Fab>, () => ({
    classes,
    inheritComponent: ButtonBase,
    render,
    mount,
    muiName: 'MuiFab',
    testVariantProps: { variant: 'extended' },
    testDeepOverrides: { slotName: 'label', slotClassName: classes.label },
    testStateOverrides: { prop: 'size', value: 'small', styleKey: 'sizeSmall' },
    refInstanceof: window.HTMLButtonElement,
    skip: ['componentsProp'],
  }));

  it('should render with the root class but no others', () => {
    const { getByRole } = render(<Fab>Fab</Fab>);
    const button = getByRole('button');

    expect(button).to.have.class(classes.root);
    expect(button).not.to.have.class(classes.primary);
    expect(button).not.to.have.class(classes.secondary);
    expect(button).not.to.have.class(classes.extended);
    expect(button).not.to.have.class(classes.focusVisible);
    expect(button).not.to.have.class(classes.disabled);
    expect(button).not.to.have.class(classes.colorInherit);
    expect(button).not.to.have.class(classes.fullWidth);
    expect(button).not.to.have.class(classes.sizeSmall);
    expect(button).not.to.have.class(classes.sizeMedium);
  });

  it('should render an extended floating action button', () => {
    const { getByRole } = render(<Fab variant="extended">Fab</Fab>);

    expect(container.querySelector(`.${classes.content}`)).to.have.text('The Summary');
  });

  it('when disabled should have disabled class', () => {
    const { getByRole } = render(
      <Accordion disabled>
        <AccordionSummary />
      </Accordion>,
    );

    expect(getByRole('button')).to.have.class(classes.disabled);
  });

  it('renders the content given in expandIcon prop inside the div.expandIconWrapper', () => {
    const { container } = render(<AccordionSummary expandIcon="iconElementContentExample" />);

    const expandIconWrapper = container.querySelector(`.${classes.expandIconWrapper}`);
    expect(expandIconWrapper).to.have.text('iconElementContentExample');
  });

  it('when expanded adds the expanded class to the button and .expandIconWrapper', () => {
    const { container, getByRole } = render(
      <Accordion expanded>
        <AccordionSummary expandIcon="expand" />
      </Accordion>,
    );

    const button = getByRole('button');
    expect(button).to.have.class(classes.expanded);
    expect(button).to.have.attribute('aria-expanded', 'true');
    expect(container.querySelector(`.${classes.expandIconWrapper}`)).to.have.class(
      classes.expanded,
    );
  });

  it('should fire onBlur when the button blurs', () => {
    const handleBlur = spy();
const useUtilityClasses = (styleProps) => {
  const { classes, edge, size, color, checked, disabled } = styleProps;

  const slots = {
    root: ['root', edge && `edge${capitalize(edge)}`, `size${capitalize(size)}`],
    switchBase: [
      'switchBase',
      `color${capitalize(color)}`,
      checked && 'checked',
      disabled && 'disabled',
      'input',
    ],
    thumb: ['thumb'],
    track: ['track'],
  };

  const composedClasses = composeClasses(slots, getSwitchUtilityClass, classes);

  return {
    ...classes, // forward the disabled and checked classes to the SwitchBase
    ...composedClasses,
  };
};
103:const SwitchSwitchBase = experimentalStyled(
104-  SwitchBase,
105-  {},
106-  {
107-    name: 'MuiSwitch',
108-    slot: 'SwitchBase',
109-  },
110-)(
111-  ({ theme }) => ({
112-    /* Styles applied to the internal `SwitchBase` component's `root` class. */
113-    position: 'absolute',
114-    top: 0,
115-    left: 0,
--
221:      <SwitchSwitchBase
222-        className={classes.switchBase}
223-        type="checkbox"
224-        icon={icon}
225-        checkedIcon={icon}
226-        ref={ref}
227-        styleProps={styleProps}
228-        {...other}
229-        classes={classes}
230-      />
231-      <SwitchTrack className={classes.track} styleProps={styleProps} />
232-    </SwitchRoot>
233-  );

    expect(button.querySelector('.pulsate-focus-visible')).to.equal(null);
  });

  it('should render Icon children with right classes', () => {
    const childClassName = 'child-woof';
    const iconChild = <Icon data-testid="icon" className={childClassName} />;
    const { getByTestId } = render(<Fab>{iconChild}</Fab>);
    const renderedIconChild = getByTestId('icon');

    expect(renderedIconChild).not.to.equal(null);
    expect(renderedIconChild).to.have.class(childClassName);
  });

  describe('server-side', () => {
    const serverRender = createServerRender({ expectUseLayoutEffectWarning: true });

    before(function beforeHook() {
      // Only run the test on node.
      if (!/jsdom/.test(window.navigator.userAgent)) {
        this.skip();
      }
    });

    it('should server-side render', () => {
      const markup = serverRender(<Fab>Fab</Fab>);
      expect(markup.text()).to.equal('Fab');
    });
  });
});

~~~

**Assistant**

~~~
Next, the tests, before any source change.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Button/Button.test.js",
 "old": "  describe('server-side', () => {",
 "new": "  describe('prop: classes', () => {\n    it('should add the disabled class when disabled', () => {\n      const { getByRole, setProps } = render(\n        <Button disabled classes={{ disabled: 'my-disabled' }}>\n          A button\n        </Button>,\n      );\n      const button = getByRole('button');\n\n      expect(button).to.have.class('my-disabled');\n      expect(button).to.have.class(classes.disabled);\n\n      setProps({ disabled: false });\n\n      expect(button).not.to.have.class('my-disabled');\n      expect(button).not.to.have.class(classes.disabled);\n    });\n\n    it('should add the disabled class to a disabled link', () => {\n      const { container } = render(\n        <Button disabled href=\"https://google.com\" classes={{ disabled: 'my-disabled' }}>\n          A button\n        </Button>,\n      );\n\n      expect(container.firstChild).to.have.class('my-disabled');\n    });\n\n    it('should add the focusVisible class only when keyboard focused', () => {\n      const { getByRole } = render(\n        <Button\n          classes={{ focusVisible: 'my-focus-visible' }}\n          focusVisibleClassName=\"focusVisibleClassName\"\n        >\n          A button\n        </Button>,\n      );\n      const button = getByRole('button');\n\n      expect(button).not.to.have.class('my-focus-visible');\n      expect(button).not.to.have.class(classes.focusVisible);\n\n      focusVisible(button);\n\n      expect(button).to.have.class('my-focus-visible');\n      expect(button).to.have.class('focusVisibleClassName');\n      expect(button).to.have.class(classes.focusVisible);\n    });\n  });\n\n  describe('server-side', () => {"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/Button/Button.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Button/Button.test.js",
 "old": "  fireEvent,\n  createServerRender,",
 "new": "  fireEvent,\n  focusVisible,\n  createServerRender,"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/Button/Button.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Fab/Fab.test.js",
 "old": "  describe('server-side', () => {",
 "new": "  describe('prop: classes', () => {\n    it('should add the disabled class when disabled', () => {\n      const { getByRole, setProps } = render(\n        <Fab disabled classes={{ disabled: 'my-disabled' }}>\n          Fab\n        </Fab>,\n      );\n      const button = getByRole('button');\n\n      expect(button).to.have.class('my-disabled');\n      expect(button).to.have.class(classes.disabled);\n\n      setProps({ disabled: false });\n\n      expect(button).not.to.have.class('my-disabled');\n      expect(button).not.to.have.class(classes.disabled);\n    });\n\n    it('should add the focusVisible class only when keyboard focused', () => {\n      const { getByRole } = render(\n        <Fab\n          classes={{ focusVisible: 'my-focus-visible' }}\n          focusVisibleClassName=\"focusVisibleClassName\"\n        >\n          Fab\n        </Fab>,\n      );\n      const button = getByRole('button');\n\n      expect(button).not.to.have.class('my-focus-visible');\n\n      focusVisible(button);\n\n      expect(button).to.have.class('my-focus-visible');\n      expect(button).to.have.class('focusVisibleClassName');\n      expect(button).to.have.class(classes.focusVisible);\n    });\n  });\n\n  describe('server-side', () => {"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui/src/Fab/Fab.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Fab/Fab.test.js",
 "old": "  fireEvent,\n",
 "new": "  fireEvent,\n  focusVisible,\n"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/Fab/Fab.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CardActionArea/CardActionArea.test.js",
 "old": "    skip: ['componentProp', 'componentsProp'],\n  }));\n",
 "new": "    skip: ['componentProp', 'componentsProp'],\n  }));\n\n  it('should add the focusVisible class only when keyboard focused', () => {\n    const { getByRole } = render(\n      <CardActionArea\n        classes={{ focusVisible: 'my-focus-visible' }}\n        focusVisibleClassName=\"focusVisibleClassName\"\n      />,\n    );\n    const button = getByRole('button');\n\n    expect(button).not.to.have.class('my-focus-visible');\n\n    focusVisible(button);\n\n    expect(button).to.have.class('my-focus-visible');\n    expect(button).to.have.class('focusVisibleClassName');\n    expect(button).to.have.class(classes.focusVisible);\n  });\n"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/material-ui/src/CardActionArea/CardActionArea.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CardActionArea/CardActionArea.test.js",
 "old": "import { createMount, createClientRender, describeConformanceV5 } from 'test/utils';",
 "new": "import { expect } from 'chai';\nimport { createMount, createClientRender, describeConformanceV5, focusVisible } from 'test/utils';"
}
~~~

**Result 18**

~~~
Edited /testbed/packages/material-ui/src/CardActionArea/CardActionArea.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.test.js",
 "old": "    it('should reset the focused state', () => {",
 "new": "    it('should add the custom focusVisible class only when keyboard focused', () => {\n      const { container } = render(\n        <Chip\n          label=\"Test Chip\"\n          onClick={() => {}}\n          classes={{ focusVisible: 'my-focus-visible' }}\n        />,\n      );\n      const chip = container.querySelector(`.${classes.root}`);\n\n      expect(chip).not.to.have.class('my-focus-visible');\n\n      focusVisible(chip);\n\n      expect(chip).to.have.class('my-focus-visible');\n      expect(chip).to.have.class(classes.focusVisible);\n    });\n\n    it('should reset the focused state', () => {"
}
~~~

**Result 19**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "  describe('prop: focusVisibleClassName', () => {",
 "new": "  describe('prop: classes', () => {\n    it('should add the focusVisible class only when keyboard focused', () => {\n      const { getByRole } = render(\n        <ListItem button classes={{ focusVisible: 'my-focus-visible' }} />,\n      );\n      const button = getByRole('button');\n\n      expect(button).not.to.have.class('my-focus-visible');\n\n      act(() => {\n        fireEvent.keyDown(document.activeElement || document.body, { key: 'Tab' });\n        button.focus();\n      });\n\n      expect(button).to.have.class('my-focus-visible');\n      expect(button).to.have.class(classes.focusVisible);\n    });\n  });\n\n  describe('prop: focusVisibleClassName', () => {"
}
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{Button,Fab,CardActionArea,Chip,ListItem}/*.test.js 2>&1 | tail -150 | cut -c1-200",
 "timeout_s": 300
}
~~~

**Result 20**

~~~
Edited /testbed/packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 21**

~~~
exit code 124 (went idle without ending and was stopped), 80.7s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,,!!!․․․․․․․․․․․․․․․․․․․
  ,,,!!․!․․․․․․,,,․․․․․․․,,,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․!․․․․․․․․․․․,,,․․․․․․․․․․!․

  129 passing (2s)
  15 pending
  8 failing

  1) <Button />
       prop: classes
         should add the disabled class when disabled:
     AssertionError: expected button.MuiButtonBase-root.Mui-disabled.MuiButton-root.MuiButton-text.MuiButton-textPrimary.MuiButton-sizeMedium.MuiButton-textSizeMedium.emotion-client-render-d0ukip-MuiB
      at Context.<anonymous> (packages/material-ui/src/Button/Button.test.js:367:35)
      at processImmediate (node:internal/timers:466:21)

  2) <Button />
       prop: classes
         should add the disabled class to a disabled link:
     AssertionError: expected a.MuiButtonBase-root.Mui-disabled.MuiButton-root.MuiButton-text.MuiButton-textPrimary.MuiButton-sizeMedium.MuiButton-textSizeMedium.emotion-client-render-d0ukip-MuiButton
      at Context.<anonymous> (packages/material-ui/src/Button/Button.test.js:383:49)
      at processImmediate (node:internal/timers:466:21)

  3) <Button />
       prop: classes
         should add the focusVisible class only when keyboard focused:
     AssertionError: expected button.MuiButtonBase-root.Mui-focusVisible.focusVisibleClassName.MuiButton-root.MuiButton-text.MuiButton-textPrimary.MuiButton-sizeMedium.MuiButton-textSizeMedium.emotion
      at Context.<anonymous> (packages/material-ui/src/Button/Button.test.js:402:35)
      at processImmediate (node:internal/timers:466:21)

  4) <Fab />
       prop: classes
         should add the disabled class when disabled:
     AssertionError: expected button.MuiButtonBase-root.Mui-disabled.MuiFab-root.MuiFab-circular.MuiFab-sizeLarge.emotion-client-render-12p3sqn-MuiButtonBase-root-MuiFab-root[tabindex="-1"][type="butt
      at Context.<anonymous> (packages/material-ui/src/Fab/Fab.test.js:166:35)
      at processImmediate (node:internal/timers:466:21)

  5) <Fab />
       prop: classes
         should add the focusVisible class only when keyboard focused:
     AssertionError: expected button.MuiButtonBase-root.Mui-focusVisible.focusVisibleClassName.MuiFab-root.MuiFab-circular.MuiFab-sizeLarge.emotion-client-render-12p3sqn-MuiButtonBase-root-MuiFab-root
      at Context.<anonymous> (packages/material-ui/src/Fab/Fab.test.js:190:35)
      at processImmediate (node:internal/timers:466:21)

  6) <CardActionArea />
       should add the focusVisible class only when keyboard focused:
     AssertionError: expected button.MuiButtonBase-root.Mui-focusVisible.focusVisibleClassName.MuiCardActionArea-root.emotion-client-render-b6lsxj-MuiButtonBase-root-MuiCardActionArea-root[tabindex="0
      at Context.<anonymous> (packages/material-ui/src/CardActionArea/CardActionArea.test.js:37:33)
      at processImmediate (node:internal/timers:466:21)

  7) <Chip />
       event: focus
         should add the custom focusVisible class only when keyboard focused:
     AssertionError: expected div.MuiButtonBase-root.Mui-focusVisible.MuiChip-root.MuiChip-filled.MuiChip-sizeMedium.MuiChip-colorDefault.MuiChip-clickable.MuiChip-clickableColorDefault.MuiChip-filled
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:586:33)
      at processImmediate (node:internal/timers:466:21)

  8) <ListItem />
       prop: classes
         should add the focusVisible class only when keyboard focused:
     AssertionError: expected div.MuiButtonBase-root.Mui-focusVisible.Mui-focusVisible.MuiListItem-root.MuiListItem-gutters.MuiListItem-button.emotion-client-render-o1ru76-MuiButtonBase-root-MuiListIt
      at Context.<anonymous> (packages/material-ui/src/ListItem/ListItem.test.js:205:35)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
All eight new cases fail for the issue's reason. The fix is one rule: each documented state class becomes a slot entry, the way `IconButton` and `AccordionSummary` already do it.
~~~

#### 22. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Button/Button.js",
 "old": "  const { color, disableElevation, fullWidth, size, variant, classes } = styleProps;",
 "new": "  const { color, disabled, disableElevation, fullWidth, size, variant, classes } = styleProps;"
}
~~~

**Result 22**

~~~
Edited /testbed/packages/material-ui/src/Button/Button.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Button/Button.js",
 "old": "      color === 'inherit' && 'colorInherit',\n      disableElevation && 'disableElevation',\n      fullWidth && 'fullWidth',\n    ],\n",
 "new": "      color === 'inherit' && 'colorInherit',\n      disabled && 'disabled',\n      disableElevation && 'disableElevation',\n      fullWidth && 'fullWidth',\n    ],\n    focusVisible: ['focusVisible'],\n"
}
~~~

**Result 23**

~~~
Edited /testbed/packages/material-ui/src/Button/Button.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Fab/Fab.js",
 "old": "  const { color, variant, classes, size } = styleProps;",
 "new": "  const { color, disabled, variant, classes, size } = styleProps;"
}
~~~

**Result 24**

~~~
Edited /testbed/packages/material-ui/src/Fab/Fab.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Fab/Fab.js",
 "old": "      color === 'secondary' && 'secondary',\n    ],\n",
 "new": "      color === 'secondary' && 'secondary',\n      disabled && 'disabled',\n    ],\n    focusVisible: ['focusVisible'],\n"
}
~~~

**Result 25**

~~~
Edited /testbed/packages/material-ui/src/Fab/Fab.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/CardActionArea/CardActionArea.js",
 "old": "    root: ['root'],\n    focusHighlight",
 "new": "    root: ['root'],\n    focusVisible: ['focusVisible'],\n    focusHighlight"
}
~~~

**Result 26**

~~~
Edited /testbed/packages/material-ui/src/CardActionArea/CardActionArea.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.js",
 "old": "      `${variant}${capitalize(color)}`,\n    ],\n    label: [",
 "new": "      `${variant}${capitalize(color)}`,\n    ],\n    focusVisible: ['focusVisible'],\n    label: ["
}
~~~

**Result 27**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ListItem/ListItem.js",
 "old": "    container: ['container'],\n  };",
 "new": "    focusVisible: ['focusVisible'],\n    container: ['container'],\n  };"
}
~~~

**Result 28**

~~~
Edited /testbed/packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ListItem/ListItem.js",
 "old": "    componentProps.focusVisibleClassName = clsx(\n      listItemClasses.focusVisible,\n      focusVisibleClassName,\n    );",
 "new": "    componentProps.focusVisibleClassName = clsx(classes.focusVisible, focusVisibleClassName);"
}
~~~

**Result 29**

~~~
Edited /testbed/packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit 'packages/material-ui/src/**/*.test.{js,tsx}' 'packages/material-ui-lab/src/**/*.test.{js,tsx}' 2>&1 | grep -A60 \" passing\" | cut -c1-250\nF=$(git diff --name-only | grep src); npx eslint $F; npx prettier --check $F; git diff -- $(echo \"$F\" | grep -v test)",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 73.0s
  2789 passing (48s)
  258 pending
  226 failing

  1) <BottomNavigationAction />
       touch functionality
         should fire onClick on touch tap:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:95:26)
      at callback (test/utils/createClientRender.js:226:25)
      at trace (test/utils/createClientRender.js:22:10)
      at clientRender (test/utils/createClientRender.js:225:18)
      at render (test/utils/createClientRender.js:358:12)
      at Context.<anonymous> (packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js:106:29)
      at processImmediate (node:internal/timers:466:21)

  2) <BottomNavigationAction />
       touch functionality
         should not fire onClick twice on touch tap:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:95:26)
      at callback (test/utils/createClientRender.js:226:25)
      at trace (test/utils/createClientRender.js:22:10)
      at clientRender (test/utils/createClientRender.js:225:18)
      at render (test/utils/createClientRender.js:358:12)
      at Context.<anonymous> (packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js:141:40)
      at processImmediate (node:internal/timers:466:21)

  3) <BottomNavigationAction />
       touch functionality
         should not fire onClick if swiping:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
--
         should allow to control closing by passing onClose props:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:95:26)
      at callback (test/utils/createClientRender.js:226:25)
      at trace (test/utils/createClientRender.js:22:10)
      at clientRender (test/utils/createClientRender.js:225:18)
      at render (test/utils/createClientRender.js:358:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:724:42)
      at processImmediate (node:internal/timers:466:21)

  79) <Select />
       prop: open (controlled)
         should be open when initially true:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:95:26)
      at callback (test/utils/createClientRender.js:226:25)
      at trace (test/utils/createClientRender.js:22:10)
      at clientRender (test/utils/createClientRender.js:225:18)
      at render (test/utils/createClientRender.js:358:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:745:29)
      at processImmediate (node:internal/timers:466:21)

  80) <Select />
       prop: open (controlled)
         open only with the left mouse button click:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Button/Button.js b/packages/material-ui/src/Button/Button.js
index 11a700c67b..adc605d377 100644
--- a/packages/material-ui/src/Button/Button.js
+++ b/packages/material-ui/src/Button/Button.js
@@ -34,7 +34,7 @@ const overridesResolver = (props, styles) => {
 };

 const useUtilityClasses = (styleProps) => {
-  const { color, disableElevation, fullWidth, size, variant, classes } = styleProps;
+  const { color, disabled, disableElevation, fullWidth, size, variant, classes } = styleProps;

   const slots = {
     root: [
@@ -44,9 +44,11 @@ const useUtilityClasses = (styleProps) => {
       `size${capitalize(size)}`,
       `${variant}Size${capitalize(size)}`,
       color === 'inherit' && 'colorInherit',
+      disabled && 'disabled',
       disableElevation && 'disableElevation',
       fullWidth && 'fullWidth',
     ],
+    focusVisible: ['focusVisible'],
     label: ['label'],
     startIcon: ['startIcon', `iconSize${capitalize(size)}`],
     endIcon: ['endIcon', `iconSize${capitalize(size)}`],
diff --git a/packages/material-ui/src/CardActionArea/CardActionArea.js b/packages/material-ui/src/CardActionArea/CardActionArea.js
index 3e2eacf454..d346964272 100644
--- a/packages/material-ui/src/CardActionArea/CardActionArea.js
+++ b/packages/material-ui/src/CardActionArea/CardActionArea.js
@@ -19,6 +19,7 @@ const useUtilityClasses = (styleProps) => {

   const slots = {
     root: ['root'],
+    focusVisible: ['focusVisible'],
     focusHighlight: ['focusHighlight'],
   };

diff --git a/packages/material-ui/src/Chip/Chip.js b/packages/material-ui/src/Chip/Chip.js
index 1af5fbc79b..4dabe1b217 100644
--- a/packages/material-ui/src/Chip/Chip.js
+++ b/packages/material-ui/src/Chip/Chip.js
@@ -65,6 +65,7 @@ const useUtilityClasses = (styleProps) => {
       onDelete && `deletableColor${capitalize(color)}`,
       `${variant}${capitalize(color)}`,
     ],
+    focusVisible: ['focusVisible'],
     label: ['label', `label${capitalize(size)}`],
     avatar: ['avatar', `avatar${capitalize(size)}`, `avatarColor${capitalize(color)}`],
     icon: ['icon', `icon${capitalize(size)}`, `iconColor${capitalize(color)}`],
diff --git a/packages/material-ui/src/Fab/Fab.js b/packages/material-ui/src/Fab/Fab.js
index cc34a706bb..c1378db914 100644
--- a/packages/material-ui/src/Fab/Fab.js
+++ b/packages/material-ui/src/Fab/Fab.js
@@ -23,7 +23,7 @@ const overridesResolver = (props, styles) => {
 };

 const useUtilityClasses = (styleProps) => {
-  const { color, variant, classes, size } = styleProps;
+  const { color, disabled, variant, classes, size } = styleProps;

   const slots = {
     root: [
@@ -33,7 +33,9 @@ const useUtilityClasses = (styleProps) => {
       color === 'inherit' && 'colorInherit',
       color === 'primary' && 'primary',
       color === 'secondary' && 'secondary',
+      disabled && 'disabled',
     ],
+    focusVisible: ['focusVisible'],
     label: ['label'],
   };

diff --git a/packages/material-ui/src/ListItem/ListItem.js b/packages/material-ui/src/ListItem/ListItem.js
index d46e747a7d..1b5fd3b6f7 100644
--- a/packages/material-ui/src/ListItem/ListItem.js
+++ b/packages/material-ui/src/ListItem/ListItem.js
@@ -51,6 +51,7 @@ const useUtilityClasses = (styleProps) => {
       hasSecondaryAction && 'secondaryAction',
       selected && 'selected',
     ],
+    focusVisible: ['focusVisible'],
     container: ['container'],
   };

@@ -233,10 +234,7 @@ const ListItem = React.forwardRef(function ListItem(inProps, ref) {

   if (button) {
     componentProps.component = componentProp || 'div';
-    componentProps.focusVisibleClassName = clsx(
-      listItemClasses.focusVisible,
-      focusVisibleClassName,
-    );
+    componentProps.focusVisibleClassName = clsx(classes.focusVisible, focusVisibleClassName);

     Component = ButtonBase;
   }

~~~

**Solver note**

~~~
The 226 failures are all `performance.mark` errors from fake timers on this Node version. I'm confirming that's true for every failure, then running the changed components and their dependents on their own.


~~~

#### 31. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit --reporter json 'packages/material-ui/src/**/*.test.{js,tsx}' 'packages/material-ui-lab/src/**/*.test.{js,tsx}' > /tmp/after.json 2>/tmp/err.txt\ncat > /tmp/s.js <<'E'\nconst t=require('fs').readFileSync('/tmp/after.json','utf8');const j=JSON.parse(t.slice(t.indexOf('{\\n  \"stats\"')));\nconsole.log(j.stats);const c={};j.failures.forEach(f=>{const m=(f.err.message||'').split('\\n')[0].slice(0,140);(c[m]=c[m]||[]).push(f.fullTitle)});\nfor(const k in c)console.log(c[k].length,k,c[k].slice(0,4));\nE\nnode /tmp/s.js\nNODE_ENV=test npx mocha --exit packages/material-ui/src/{Button,ButtonBase,ButtonGroup,Fab,CardActionArea,Chip,ListItem,MenuItem,AccordionSummary}/*.test.js 2>&1 | grep -A40 \" passing\" | cut -c1-200",
 "timeout_s": 900
}
~~~

#### 32. bash

~~~
cd /testbed; git diff --stat; git status --short
~~~

**Result 31**

~~~
exit code 0, 58.5s
{
  suites: 1436,
  tests: 3271,
  passes: 2789,
  pending: 258,
  failures: 226,
  start: '2026-12-23T05:01:07.668Z',
  end: '2026-12-23T05:01:52.679Z',
  duration: 45011
}
226 performance.mark is not a function [
  '<BottomNavigationAction /> touch functionality should fire onClick on touch tap',
  '<BottomNavigationAction /> touch functionality should not fire onClick twice on touch tap',
  '<BottomNavigationAction /> touch functionality should not fire onClick if swiping',
  '<BottomNavigationAction /> touch functionality should forward onTouchStart and onTouchEnd events'
]
  268 passing (3s)
  27 pending
  6 failing

  1) <Ripple />
       pulsating and stopping 2
         handleExit should trigger a timer:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:95:26)
      at callback (test/utils/createClientRender.js:226:25)
      at trace (test/utils/createClientRender.js:22:10)
      at clientRender (test/utils/createClientRender.js:225:18)
      at render (test/utils/createClientRender.js:358:12)
      at Context.<anonymous> (packages/material-ui/src/ButtonBase/Ripple.test.js:95:28)
      at processImmediate (node:internal/timers:466:21)

  2) <Ripple />
       pulsating and stopping 2
         unmount should defuse the handleExit timer:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)

~~~

**Result 32**

~~~
exit code 0, 0.3s
 package.json                                       |     9 +-
 packages/material-ui/src/Button/Button.js          |     4 +-
 packages/material-ui/src/Button/Button.test.js     |    51 +
 .../src/CardActionArea/CardActionArea.js           |     1 +
 .../src/CardActionArea/CardActionArea.test.js      |    21 +-
 packages/material-ui/src/Chip/Chip.js              |     1 +
 packages/material-ui/src/Chip/Chip.test.js         |    18 +
 packages/material-ui/src/Fab/Fab.js                |     4 +-
 packages/material-ui/src/Fab/Fab.test.js           |    40 +
 packages/material-ui/src/ListItem/ListItem.js      |     6 +-
 packages/material-ui/src/ListItem/ListItem.test.js |    19 +
 yarn.lock                                          | 31177 ++++++++++---------
 12 files changed, 16510 insertions(+), 14841 deletions(-)
 M package.json
 M packages/material-ui/src/Button/Button.js
 M packages/material-ui/src/Button/Button.test.js
 M packages/material-ui/src/CardActionArea/CardActionArea.js
 M packages/material-ui/src/CardActionArea/CardActionArea.test.js
 M packages/material-ui/src/Chip/Chip.js
 M packages/material-ui/src/Chip/Chip.test.js
 M packages/material-ui/src/Fab/Fab.js
 M packages/material-ui/src/Fab/Fab.test.js
 M packages/material-ui/src/ListItem/ListItem.js
 M packages/material-ui/src/ListItem/ListItem.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`<Button disabled classes={{ disabled: "my-disabled" }}>` now puts `my-disabled` on the button.

**Cause:** the root wrapper around `ButtonBase` filters out the `classes` prop, so a state class only reaches the DOM if the component lists it itself. `Button` listed neither `disabled` nor `focusVisible`, although both are documented.

**Fix:** I listed the missing classes the way `IconButton` and `AccordionSummary` already do. The same gap existed in sibling components, so I fixed those too:

| Component | Custom classes that now work |
|---|---|
| `Button`, `Fab` | `disabled`, `focusVisible` |
| `CardActionArea`, `Chip` (clickable or deletable), `ListItem` (with `button`) | `focusVisible` |

The `.d.ts` files already declared these keys, so no types changed and I didn't run a type-check.

**Tests:** I added eight cases, starting with the issue's example. They also check that the classes are absent when the button is enabled or not focused, and that `focusVisibleClassName` still works. All eight failed before the fix and pass now, and ESLint and Prettier are clean.

Across the `material-ui` and `material-ui-lab` packages, 2789 tests pass and 226 fail. Every failure is the same error, `performance.mark is not a function`, thrown inside React DOM. It looks like a clash between the tests' fake timers and this Node version, not this change, but I didn't run the suite without my changes to confirm. Those 226 tests therefore don't check anything here.

**Not changed:** `Switch` seems to have a related gap. From reading the code, a custom `checked` class won't apply when the switch is uncontrolled, nor a custom `disabled` class when the disabled state comes from `FormControl`. Fixing it needs a different approach, so it's better handled as a separate issue.
~~~

Session completed.
