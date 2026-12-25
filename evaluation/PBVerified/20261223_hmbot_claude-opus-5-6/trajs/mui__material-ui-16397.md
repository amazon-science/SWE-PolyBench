# mui__material-ui-16397

Local evaluation result: resolved.

Submitted patch SHA-256: `3fe218984206db7f49ba58b28fd3fc725b7d2de3891b458aa9114bade8ff7211`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; F=$(find . -path ./node_modules -prune -o -path '*ButtonBase/ButtonBase*' -print | grep -v node_modules); echo "$F"; cat $(echo "$F" | grep -E 'ButtonBase\.(js|d\.ts)$'); grep -n '"test\|"lint\|"typescript\|"docs:api\|mocha' package.json packages/*/package.json
~~~

#### 2. bash

~~~
cd /testbed; cat $(find . -name 'ButtonBase.test.js' -not -path '*/node_modules/*'); grep -rn "role=\"button\"\|role: 'button'\|'button'" --include=*.js --include=*.ts --include=*.tsx packages/*/src src 2>/dev/null | grep -v node_modules | head -60
~~~

**Result 1**

~~~
exit code 0, 0.8s
c78b343ad [ButtonBase] Improve test coverage (#16361)
bba516827 [TextareaAutosize] Fix one possible case of infinite render loop (#16387)
00c6ae250 [docs] Replace hardcoded content with translation (#16380)
 M package.json
 M yarn.lock
?? custom-reporter.js
./packages/material-ui/src/ButtonBase/ButtonBase.test.js
./packages/material-ui/src/ButtonBase/ButtonBase.js
./packages/material-ui/src/ButtonBase/ButtonBase.d.ts
import React from 'react';
import PropTypes from 'prop-types';
import ReactDOM from 'react-dom';
import clsx from 'clsx';
import { elementTypeAcceptingRef } from '@material-ui/utils';
import { useForkRef } from '../utils/reactHelpers';
import withStyles from '../styles/withStyles';
import NoSsr from '../NoSsr';
import { useIsFocusVisible } from '../utils/focusVisible';
import TouchRipple from './TouchRipple';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'inline-flex',
    alignItems: 'center',
    justifyContent: 'center',
    position: 'relative',
    // Remove grey highlight
    WebkitTapHighlightColor: 'transparent',
    backgroundColor: 'transparent', // Reset default value
    // We disable the focus ring for mouse, touch and keyboard users.
    outline: 'none',
    border: 0,
    margin: 0, // Remove the margin in Safari
    borderRadius: 0,
    padding: 0, // Remove the padding in Firefox
    cursor: 'pointer',
    userSelect: 'none',
    verticalAlign: 'middle',
    '-moz-appearance': 'none', // Reset
    '-webkit-appearance': 'none', // Reset
    textDecoration: 'none',
    // So we take precedent over the style of a native <a /> element.
    color: 'inherit',
    '&::-moz-focus-inner': {
      borderStyle: 'none', // Remove Firefox dotted outline.
    },
    '&$disabled': {
      pointerEvents: 'none', // Disable link interactions
      cursor: 'default',
    },
  },
  /* Pseudo-class applied to the root element if `disabled={true}`. */
  disabled: {},
  /* Pseudo-class applied to the root element if keyboard focused. */
  focusVisible: {},
};

const useEnhancedEffect = typeof window !== 'undefined' ? React.useLayoutEffect : React.useEffect;
/**
 * https://github.com/facebook/react/issues/14099#issuecomment-440013892
 *
 * @param {function} fn
 */
function useEventCallback(fn) {
  const ref = React.useRef(fn);
  useEnhancedEffect(() => {
    ref.current = fn;
  });
  return React.useCallback(event => (0, ref.current)(event), []);
}

/**
 * `ButtonBase` contains as few styles as possible.
 * It aims to be a simple building block for creating a button.
 * It contains a load of style reset and some focus/ripple logic.
 */
const ButtonBase = React.forwardRef(function ButtonBase(props, ref) {
  const {
    action,
    buttonRef: buttonRefProp,
    centerRipple = false,
    children,
    classes,
    className: classNameProp,
    component = 'button',
    disabled,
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
    type = 'button',
    ...other
  } = props;

  const buttonRef = React.useRef(null);
  function getButtonNode() {
    // #StrictMode ready
    return ReactDOM.findDOMNode(buttonRef.current);
  }

  const rippleRef = React.useRef(null);

  const [focusVisible, setFocusVisible] = React.useState(false);
  if (disabled && focusVisible) {
    setFocusVisible(false);
  }
  const { isFocusVisible, onBlurVisible, ref: focusVisibleRef } = useIsFocusVisible();

  React.useImperativeHandle(
    action,
    () => ({
      focusVisible: () => {
        setFocusVisible(true);
        buttonRef.current.focus();
      },
    }),
    [],
  );

  React.useEffect(() => {
    if (focusVisible && focusRipple && !disableRipple) {
      rippleRef.current.pulsate();
    }
  }, [disableRipple, focusRipple, focusVisible]);

  function useRippleHandler(rippleAction, eventCallback, skipRippleAction = disableTouchRipple) {
    return useEventCallback(event => {
      if (eventCallback) {
        eventCallback(event);
      }

      const ignore = event.defaultPrevented || skipRippleAction;
      if (!ignore && rippleRef.current) {
        rippleRef.current[rippleAction](event);
      }

      return true;
    });
  }

  const handleMouseDown = useRippleHandler('start', onMouseDown);
  const handleDragLeave = useRippleHandler('stop', onDragLeave);
  const handleMouseUp = useRippleHandler('stop', onMouseUp);
  const handleMouseLeave = useRippleHandler('stop', event => {
    if (focusVisible) {
      event.preventDefault();
    }
    if (onMouseLeave) {
      onMouseLeave(event);
    }
  });
  const handleTouchStart = useRippleHandler('start', onTouchStart);
  const handleTouchEnd = useRippleHandler('stop', onTouchEnd);
  const handleTouchMove = useRippleHandler('stop', onTouchMove);
  const handleBlur = useRippleHandler(
    'stop',
    event => {
      if (focusVisible) {
        onBlurVisible(event);
        setFocusVisible(false);
      }
      if (onBlur) {
        onBlur(event);
      }
    },
    false,
  );
  const handleFocus = useEventCallback(event => {
    if (disabled) {
      return;
    }

    // Fix for https://github.com/facebook/react/issues/7769
    if (!buttonRef.current) {
      buttonRef.current = event.currentTarget;
    }

    if (isFocusVisible(event)) {
      setFocusVisible(true);

      if (onFocusVisible) {
        onFocusVisible(event);
      }
    }

    if (onFocus) {
      onFocus(event);
    }
  });

  /**
   * IE 11 shim for https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat
   */
  const keydownRef = React.useRef(false);
  const handleKeyDown = useEventCallback(event => {
    // Check if key is already down to avoid repeats being counted as multiple activations
    if (
      focusRipple &&
...[2377 characters omitted]...
ableRipple && !disabled ? (
        <NoSsr>
          {/* TouchRipple is only needed client side, x2 boost on the server. */}
          <TouchRipple ref={rippleRef} center={centerRipple} {...TouchRippleProps} />
        </NoSsr>
      ) : null}
    </ComponentProp>
  );
});

ButtonBase.propTypes = {
  /**
   * A ref for imperative actions.
   * It currently only supports `focusVisible()` action.
   */
  action: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * Use that property to pass a ref callback to the native button component.
   * @deprecated Use `ref` instead
   */
  buttonRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * If `true`, the ripples will be centered.
   * They won't start at the cursor interaction position.
   */
  centerRipple: PropTypes.bool,
  /**
   * The content of the component.
   */
  children: PropTypes.node,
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
   */
  component: elementTypeAcceptingRef,
  /**
   * If `true`, the base button will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the ripple effect will be disabled.
   *
   * ⚠️ Without a ripple there is no styling for :focus-visible by default. Be sure
   * to highlight the element by applying separate styles with the `focusVisibleClassName`.
   */
  disableRipple: PropTypes.bool,
  /**
   * If `true`, the touch ripple effect will be disabled.
   */
  disableTouchRipple: PropTypes.bool,
  /**
   * If `true`, the base button will have a keyboard focus ripple.
   * `disableRipple` must also be `false`.
   */
  focusRipple: PropTypes.bool,
  /**
   * This property can help a person know which element has the keyboard focus.
   * The class name will be applied when the element gain the focus through a keyboard interaction.
   * It's a polyfill for the [CSS :focus-visible selector](https://drafts.csswg.org/selectors-4/#the-focus-visible-pseudo).
   * The rationale for using this feature [is explained here](https://github.com/WICG/focus-visible/blob/master/explainer.md).
   * A [polyfill can be used](https://github.com/WICG/focus-visible) to apply a `focus-visible` class to other components
   * if needed.
   */
  focusVisibleClassName: PropTypes.string,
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
  onMouseDown: PropTypes.func,
  /**
   * @ignore
   */
  onMouseLeave: PropTypes.func,
  /**
   * @ignore
   */
  onMouseUp: PropTypes.func,
  /**
   * @ignore
   */
  onTouchEnd: PropTypes.func,
  /**
   * @ignore
   */
  onTouchMove: PropTypes.func,
  /**
   * @ignore
   */
  onTouchStart: PropTypes.func,
  /**
   * @ignore
   */
  role: PropTypes.string,
  /**
   * @ignore
   */
  tabIndex: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
  /**
   * Properties applied to the `TouchRipple` element.
   */
  TouchRippleProps: PropTypes.object,
  /**
   * Used to control the button's purpose.
   * This property passes the value to the `type` attribute of the native button component.
   */
  type: PropTypes.oneOf(['submit', 'reset', 'button']),
};

export default withStyles(styles, { name: 'MuiButtonBase' })(ButtonBase);
import * as React from 'react';
import { TouchRippleProps } from './TouchRipple';
import {
  OverrideProps,
  OverridableComponent,
  SimplifiedPropsOf,
  OverridableTypeMap,
} from '../OverridableComponent';

export interface ButtonBaseTypeMap {
  props: {
    action?: React.Ref<ButtonBaseActions>;
    /**
     * Prefer `ref` instead.
     */
    buttonRef?: React.Ref<unknown>;
    centerRipple?: boolean;
    disabled?: boolean;
    disableRipple?: boolean;
    disableTouchRipple?: boolean;
    focusRipple?: boolean;
    focusVisibleClassName?: string;
    onFocusVisible?: React.FocusEventHandler<any>;
    TouchRippleProps?: Partial<TouchRippleProps>;
  };
  defaultComponent: 'button';
  classKey: ButtonBaseClassKey;
}

/**
 * utility to create component types that inherit props from ButtonBase.
 * This component has an additional overload if the `href` prop is set which
 * can make extension quite tricky
 */
export interface ExtendButtonBaseTypeMap<M extends OverridableTypeMap> {
  props: ButtonBaseTypeMap['props'] & M['props'];
  defaultComponent: M['defaultComponent'];
  classKey: M['classKey'];
}

export type ExtendButtonBase<M extends OverridableTypeMap> = ((
  props: { href: string } & OverrideProps<ExtendButtonBaseTypeMap<M>, 'a'>,
) => JSX.Element) &
  OverridableComponent<ExtendButtonBaseTypeMap<M>>;

declare const ButtonBase: ExtendButtonBase<ButtonBaseTypeMap>;

export type ButtonBaseProps = SimplifiedPropsOf<typeof ButtonBase>;

export type ButtonBaseClassKey = 'root' | 'disabled' | 'focusVisible';

export interface ButtonBaseActions {
  focusVisible(): void;
}

export default ButtonBase;
package.json:6:    "docs:api": "rimraf ./pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/api",
package.json:21:    "lint": "eslint . --cache --report-unused-disable-directives",
package.json:22:    "lint:ci": "eslint . --report-unused-disable-directives",
package.json:23:    "lint:fix": "eslint . --cache --fix",
package.json:29:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:30:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:31:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:32:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:33:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:34:    "test:umd": "yarn node packages/material-ui/test/umd/run.js",
package.json:35:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
package.json:36:    "test:watch": "yarn test:unit --watch",
package.json:37:    "typescript": "lerna run typescript && yarn docs:typescript:check"
package.json:68:    "@types/mocha": "^5.2.7",
package.json:126:    "eslint-plugin-mocha": "^5.0.0",
package.json:145:    "karma-mocha": "^1.3.0",
package.json:146:    "karma-mocha-reporter": "^2.2.5",
package.json:155:    "mocha": "^5.0.0",
package.json:199:    "typescript": "3.2.2",
packages/babel-plugin-unwrap-createStyles/package.json:17:    "test": "cd ../../ && cross-env NODE_ENV=test mocha packages/babel-plugin-unwrap-createStyles/test"
packages/eslint-plugin-material-ui/package.json:11:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/eslint-plugin-material-ui/**/*.test.js' --exclude '**/node_modules/**'"
packages/material-ui-benchmark/package.json:20:    "test": "exit 0"
packages/material-ui-codemod/package.json:16:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-codemod/**/*.test.js'",
packages/material-ui-docs/package.json:32:    "test": "exit 0"
packages/material-ui-icons/package.json:36:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-icons/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-icons/package.json:37:    "test:built-typings": "tslint -p test/generated-types/tsconfig.json \"test/generated-types/*.{ts,tsx}\"",
packages/material-ui-icons/package.json:38:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
packages/material-ui-lab/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-lab/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-lab/package.json:34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
packages/material-ui-styles/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-styles/package.json:34:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""
packages/material-ui-system/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-system/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-system/package.json:34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
packages/material-ui-types/package.json:30:    "test": "echo 'No runtime test. Type tests are run with the `typescript` script.'",
packages/material-ui-types/package.json:31:    "typescript": "tslint -p tsconfig.json \"*.{ts,tsx}\""
packages/material-ui-utils/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-utils/**/*.test.js' --exclude '**/node_modules/**'"
packages/material-ui/package.json:32:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui/package.json:33:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"

~~~

**Result 2**

~~~
exit code 0, 0.5s
// @ts-check
import React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import rerender from 'test/utils/rerender';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import TouchRipple from './TouchRipple';
import ButtonBase from './ButtonBase';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { act, cleanup, createClientRender, fireEvent } from 'test/utils/createClientRender';
import * as PropTypes from 'prop-types';

/**
 * @param {HTMLElement} element
 */
function focusVisible(element) {
  act(() => {
    element.blur();
    fireEvent.keyDown(document.activeElement || document.body, { key: 'Tab' });
    element.focus();
  });
}

function simulatePointerDevice() {
  // first focus on a page triggers focus visible until a pointer event
  // has been dispatched
  fireEvent.pointerDown(document.body);
}

describe('<ButtonBase />', () => {
  /**
   * @type {ReturnType<typeof createClientRender>}
   */
  let render;
  /**
   * @type {ReturnType<typeof createMount>}
   */
  let mount;
  /**
   * @type {Record<string, string>}
   */
  let classes;
  // https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/14156632/
  let canFireDragEvents = true;

  before(() => {
    render = createClientRender({ strict: false });
    /**
     * StrictModeViolation: Uses TouchRipple
     */
    mount = createMount({ strict: false });
    classes = getClasses(<ButtonBase />);
    // browser testing config
    try {
      const EventConstructor = window.DragEvent || window.Event;
      // eslint-disable-next-line no-new
      new EventConstructor('');
    } catch (err) {
      canFireDragEvents = false;
    }
  });

  after(() => {
    cleanup();
    mount.cleanUp();
  });

  describeConformance(<ButtonBase />, () => ({
    classes,
    inheritComponent: 'button',
    mount,
    refInstanceof: window.HTMLButtonElement,
    testComponentPropWith: 'a',
  }));

  describe('root node', () => {
    it('should change the button type', () => {
      const { getByText } = render(<ButtonBase type="submit">Hello</ButtonBase>);
      expect(getByText('Hello')).to.have.attribute('type', 'submit');
    });

    it('should change the button component and add accessibility requirements', () => {
      const { getByRole } = render(
        <ButtonBase component="span" role="checkbox" aria-checked={false} />,
      );
      const checkbox = getByRole('checkbox');
      expect(checkbox).to.have.property('nodeName', 'SPAN');
      expect(checkbox)
        .attribute('tabIndex')
        .to.equal('0');
    });

    it('should not apply role="button" if type="button"', () => {
      const { getByText } = render(<ButtonBase type="button">Hello</ButtonBase>);
      expect(getByText('Hello')).to.not.have.attribute('role');
    });

    it('should change the button type to span and set role="button"', () => {
      const { getByRole } = render(<ButtonBase component="span">Hello</ButtonBase>);
      const button = getByRole('button');

      expect(button).to.have.property('nodeName', 'SPAN');
      expect(button).to.not.have.attribute('type');
    });

    it('should automatically change the button to an a element when href is provided', () => {
      const { getByRole } = render(<ButtonBase href="https://google.com">Hello</ButtonBase>);
      const button = getByRole('button');

      expect(button).to.have.property('nodeName', 'A');
      expect(button).to.have.attribute('href', 'https://google.com');
    });

    it('should change the button type to a and set role="button"', () => {
      const { getByRole } = render(<ButtonBase component="a">Hello</ButtonBase>);
      const button = getByRole('button');

      expect(button).to.have.property('nodeName', 'A');
      expect(button).not.to.have.attribute('type');
    });

    it('should not change the button to an a element', () => {
      const { getByRole } = render(
        // @ts-ignore
        <ButtonBase component="span" href="https://google.com">
          Hello
        </ButtonBase>,
      );
      const button = getByRole('button');
      expect(button).to.have.property('nodeName', 'SPAN');
      expect(button).to.have.attribute('href', 'https://google.com');
    });
  });

  describe('event callbacks', () => {
    it('should fire event callbacks', () => {
      const eventHandlerNames = [
        'onClick',
        'onFocus',
        'onBlur',
        'onKeyUp',
        'onKeyDown',
        'onMouseDown',
        'onMouseLeave',
        'onMouseUp',
      ];

      /**
       * @type {Record<string, ReturnType<typeof spy>>}
       */
      const handlers = eventHandlerNames.reduce((result, n) => {
        // @ts-ignore
        result[n] = spy();
        return result;
      }, {});
      const onDragEnd = spy();
      const onTouchStart = spy();
      const onTouchEnd = spy();

      const { getByText } = render(
        <ButtonBase
          {...handlers}
          onDragEnd={onDragEnd}
          onTouchEnd={onTouchEnd}
          onTouchStart={onTouchStart}
        >
          Hello
        </ButtonBase>,
      );
      const button = getByText('Hello');

      // only run in supported browsers
      if (typeof Touch !== 'undefined') {
        const touch = new Touch({ identifier: 0, target: button });

        fireEvent.touchStart(button, { touches: [touch] });
        expect(onTouchStart.callCount).to.equal(1);

        fireEvent.touchEnd(button, { touches: [touch] });
        expect(onTouchEnd.callCount).to.equal(1);
      }

      if (canFireDragEvents) {
        fireEvent.dragEnd(button);
        expect(onDragEnd.callCount).to.equal(1);
      }

      eventHandlerNames.forEach(n => {
        // onKeyDown -> keyDown
        const eventType = n.charAt(2).toLowerCase() + n.slice(3);
        // @ts-ignore eventType isn't a literal here, need const expression
        fireEvent[eventType](button);
        expect(handlers[n].
...[12045 characters omitted]...
=> {
        const onClickSpy = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase onClick={onClickSpy} component="div">
            Hello
          </ButtonBase>,
        );

        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, {
          key: ' ',
        });

        expect(onClickSpy.calledOnce).to.be.true;
        // defaultPrevented?
        expect(onClickSpy.returnValues[0]).to.be.true;
      });

      it('prevents default with an anchor and empty href', () => {
        const onClickSpy = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase component="a" onClick={onClickSpy}>
            Hello
          </ButtonBase>,
        );

        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, { key: 'Enter' });

        expect(onClickSpy.calledOnce).to.be.true;
        // defaultPrevented?
        expect(onClickSpy.returnValues[0]).to.be.true;
      });

      it('should ignore anchors with href', () => {
        const onClick = spy();
        const onKeyDown = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase component="a" href="href" onClick={onClick} onKeyDown={onKeyDown}>
            Hello
          </ButtonBase>,
        );
        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, {
          key: 'Enter',
        });

        expect(onClick.calledOnce).to.be.false;
        // defaultPrevented
        expect(onKeyDown.returnValues[0]).to.be.false;
      });
    });
  });

  describe('prop: action', () => {
    it('should be able to focus visible the button', () => {
      /**
       * @type {React.RefObject<import('./ButtonBase').ButtonBaseActions>}
       */
      const buttonActionsRef = React.createRef();
      const { getByText } = render(
        <ButtonBase action={buttonActionsRef} focusVisibleClassName="focusVisible">
          Hello
        </ButtonBase>,
      );

      // @ts-ignore
      expect(typeof buttonActionsRef.current.focusVisible).to.equal('function');
      // @ts-ignore
      buttonActionsRef.current.focusVisible();
      expect(getByText('Hello')).to.be.focused;
      expect(getByText('Hello')).to.match('.focusVisible');
    });
  });

  describe('rerender', () => {
    beforeEach(() => {
      rerender.spy();
    });

    afterEach(() => {
      rerender.reset();
    });

    it('should not rerender the TouchRipple', () => {
      const wrapper = render(<ButtonBase>foo</ButtonBase>);
      wrapper.setProps({
        children: 'bar',
      });

      expect(rerender.updates.filter(update => update.displayName !== 'NoSsr')).to.have.lengthOf(1);
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
      PropTypes.resetWarningCache();
    });

    it('warns on invalid `component` prop', () => {
      // Only run the test on node. On the browser the thrown error is not caught
      if (!/jsdom/.test(window.navigator.userAgent)) {
        return;
      }

      /**
       *
       * @param {import('react').HTMLAttributes<HTMLButtonElement>} props
       */
      function Component(props) {
        return <button type="button" {...props} />;
      }

      // cant match the error message here because flakiness with mocha watchmode
      render(<ButtonBase component={Component} />);

      expect(consoleErrorMock.args()[0][0]).to.include(
        'Invalid prop `component` supplied to `ForwardRef(ButtonBase)`. Expected an element type that can hold a ref',
      );
    });
  });
});
packages/material-ui-benchmark/src/styles.js:77:const EmotionButton = styledEmotion('button')(cssObject.root);
packages/material-ui-benchmark/src/styles.js:78:const StyledMuiButton = styledMui('button')(cssObject.root);
packages/material-ui-lab/src/ToggleButton/ToggleButton.d.ts:10:  defaultComponent: 'button';
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.d.ts:17:export type SpeedDialActionClassKey = 'root' | 'button' | 'buttonClosed';
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:61:    const buttonWrapper = wrapper.find('button');
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:67:    const buttonWrapper = wrapper.find('button');
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js:75:    const buttonWrapper = wrapper.find('button');
packages/material-ui-styles/src/styled/styled.test.js:18:    StyledButton = styled('button')({
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.test.js:14:    return wrapper.find('[role="button"]:not([aria-hidden=true])');
packages/material-ui/src/Button/Button.d.ts:18:declare const Button: ExtendButtonBase<ButtonTypeMap<{}, 'button'>>;
packages/material-ui/src/Button/Button.d.ts:20:export type ButtonProps<D extends React.ElementType = 'button', P = {}> = OverrideProps<
packages/material-ui/src/Button/Button.js:191:    component = 'button',
packages/material-ui/src/Button/Button.js:197:    type = 'button',
packages/material-ui/src/Popper/Popper.test.js:167:        wrapper.find('button').simulate('click');
packages/material-ui/src/Chip/Chip.js:390:      role={clickable || onDelete ? 'button' : undefined}
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:56:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:70:    const button = wrapper.find('div').find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:84:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:98:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:112:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:126:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:140:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:150:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:178:    const button = wrapper.find('button');
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:190:    const button = wrapper.find('button');
packages/material-ui/src/Link/Link.d.ts:20:  | 'button'
packages/material-ui/src/Link/Link.js:97:          [classes.button]: component === 'button',
packages/material-ui/src/ListItem/ListItem.d.ts:35:  | 'button'
packages/material-ui/src/styles/createTypography.test.js:60:      'button',
packages/material-ui/src/styles/createTypography.d.ts:16:  | 'button'
packages/material-ui/src/styles/responsiveFontSizes.js:25:      'button',
packages/material-ui/src/Typography/Typography.test.js:60:  ['h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'subtitle1', 'body2', 'body1', 'caption', 'button'].forEach(
packages/material-ui/src/Typography/Typography.d.ts:40:  | 'button'
packages/material-ui/src/Typography/Typography.js:236:    'button',
packages/material-ui/src/Tooltip/Tooltip.test.js:62:      const children = wrapper.find('button');
packages/material-ui/src/Tooltip/Tooltip.test.js:85:      const children = wrapper.find('button');
packages/material-ui/src/Tooltip/Tooltip.js:125:        childNode.tagName.toLowerCase() === 'button'
packages/material-ui/src/ButtonBase/ButtonBase.test.js:71:    inheritComponent: 'button',
packages/material-ui/src/ButtonBase/ButtonBase.test.js:94:    it('should not apply role="button" if type="button"', () => {
packages/material-ui/src/ButtonBase/ButtonBase.test.js:99:    it('should change the button type to span and set role="button"', () => {
packages/material-ui/src/ButtonBase/ButtonBase.test.js:101:      const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:109:      const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:115:    it('should change the button type to a and set role="button"', () => {
packages/material-ui/src/ButtonBase/ButtonBase.test.js:117:      const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:130:      const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:431:      expect(getByRole('button')).not.to.have.attribute('disabled');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:432:      expect(getByRole('button')).to.have.attribute('aria-disabled', 'true');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:443:      expect(getByTestId('link')).to.have.attribute('role', 'button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:456:      getByRole('button').focus();
packages/material-ui/src/ButtonBase/ButtonBase.test.js:482:      focusVisible(getByRole('button'));
packages/material-ui/src/ButtonBase/ButtonBase.test.js:573:        const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:592:        const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.test.js:609:        const button = getByRole('button');
packages/material-ui/src/ButtonBase/ButtonBase.js:77:    component = 'button',
packages/material-ui/src/ButtonBase/ButtonBase.js:98:    type = 'button',
packages/material-ui/src/ButtonBase/ButtonBase.js:227:      component !== 'button' &&
packages/material-ui/src/ButtonBase/ButtonBase.js:262:  if (ComponentProp === 'button' && other.href) {
packages/material-ui/src/ButtonBase/ButtonBase.js:267:  if (ComponentProp === 'button') {
packages/material-ui/src/ButtonBase/ButtonBase.js:271:    buttonProps.role = 'button';
packages/material-ui/src/ButtonBase/ButtonBase.js:442:  type: PropTypes.oneOf(['submit', 'reset', 'button']),

~~~

#### 3. bash

~~~
cd /testbed; F=$(git ls-files | grep 'ButtonBase/ButtonBase.js$'); git log --oneline -8 -- $F; git log --oneline --grep=10339 | head; git log --oneline -S"role = 'button'" -- $F; git log -p -3 --format='%h %s' -S"'a'" -- $F | head -150
~~~

**Result 3**

~~~
exit code 0, 0.7s
c78b343ad [ButtonBase] Improve test coverage (#16361)
f69797ffa [ButtonBase] Fix dragging issue (#16250)
94951eac5 [ButtonBase] Fix riple not stoping on mouse up (#16142)
85058cc47 [docs] Pseudo-class: the style rules that require an increase of specificity (#16120)
d7d87a6f6 [core] Prepare focus visible polyfill in ref phase (#15851)
5531c3870 [ButtonBase] Convert to function component (#15716)
bb3f891f2 [docs] Warn about ButtonBase#disableRipple and a11y (#15740)
7805e7c92 [ButtonBase] Extend error message for invalid `component` prop (#15627)
3e4854b39 [core] Move to the packages structure (#11033)
3e4854b39 [core] Move to the packages structure (#11033)

diff --git a/packages/material-ui/src/ButtonBase/ButtonBase.js b/packages/material-ui/src/ButtonBase/ButtonBase.js
new file mode 100644
index 000000000..7f498e3a4
--- /dev/null
+++ b/packages/material-ui/src/ButtonBase/ButtonBase.js
@@ -0,0 +1,418 @@
+import React from 'react';
+import PropTypes from 'prop-types';
+import ReactDOM from 'react-dom';
+import classNames from 'classnames';
+import keycode from 'keycode';
+import { polyfill } from 'react-lifecycles-compat';
+import ownerWindow from '../utils/ownerWindow';
+import withStyles from '../styles/withStyles';
+import { listenForFocusKeys, detectKeyboardFocus } from '../utils/keyboardFocus';
+import TouchRipple from './TouchRipple';
+import createRippleHandler from './createRippleHandler';
+
+export const styles = {
+  root: {
+    display: 'inline-flex',
+    alignItems: 'center',
+    justifyContent: 'center',
+    position: 'relative',
+    // Remove grey highlight
+    WebkitTapHighlightColor: 'transparent',
+    backgroundColor: 'transparent', // Reset default value
+    outline: 'none',
+    border: 0,
+    margin: 0, // Remove the margin in Safari
+    borderRadius: 0,
+    padding: 0, // Remove the padding in Firefox
+    cursor: 'pointer',
+    userSelect: 'none',
+    verticalAlign: 'middle',
+    '-moz-appearance': 'none', // Reset
+    '-webkit-appearance': 'none', // Reset
+    textDecoration: 'none',
+    // So we take precedent over the style of a native <a /> element.
+    color: 'inherit',
+    '&::-moz-focus-inner': {
+      borderStyle: 'none', // Remove Firefox dotted outline.
+    },
+    '&$disabled': {
+      pointerEvents: 'none', // Disable link interactions
+      cursor: 'default',
+    },
+  },
+  disabled: {},
+  keyboardFocused: {},
+};
+
+/**
+ * `ButtonBase` contains as few styles as possible.
+ * It aims to be a simple building block for creating a button.
+ * It contains a load of style reset and some focus/ripple logic.
+ */
+class ButtonBase extends React.Component {
+  static getDerivedStateFromProps(nextProps, prevState) {
+    if (typeof prevState.keyboardFocused === 'undefined') {
+      return {
+        keyboardFocused: false,
+        lastDisabled: nextProps.disabled,
+      };
+    }
+
+    // The blur won't fire when the disabled state is set on a focused input.
+    // We need to book keep the focused state manually.
+    if (!prevState.prevState && nextProps.disabled && prevState.keyboardFocused) {
+      return {
+        keyboardFocused: false,
+        lastDisabled: nextProps.disabled,
+      };
+    }
+
+    return {
+      lastDisabled: nextProps.disabled,
+    };
+  }
+
+  state = {};
+
+  componentDidMount() {
+    this.button = ReactDOM.findDOMNode(this);
+    listenForFocusKeys(ownerWindow(this.button));
+  }
+
+  componentDidUpdate(prevProps, prevState) {
+    if (
+      this.props.focusRipple &&
+      !this.props.disableRipple &&
+      !prevState.keyboardFocused &&
+      this.state.keyboardFocused
+    ) {
+      this.ripple.pulsate();
+    }
+  }
+
+  componentWillUnmount() {
+    this.button = null;
+    clearTimeout(this.keyboardFocusTimeout);
+  }
+
+  onKeyboardFocusHandler = event => {
+    this.keyDown = false;
+    this.setState({ keyboardFocused: true });
+
+    if (this.props.onKeyboardFocus) {
+      this.props.onKeyboardFocus(event);
+    }
+  };
+
+  onRippleRef = node => {
+    this.ripple = node;
+  };
+
+  ripple = null;
+  keyDown = false; // Used to help track keyboard activation keyDown
+  button = null;
+  keyboardFocusTimeout = null;
+  keyboardFocusCheckTime = 50;
+  keyboardFocusMaxCheckTimes = 5;
+
+  handleKeyDown = event => {
+    const { component, focusRipple, onKeyDown, onClick } = this.props;
+    const key = keycode(event);
+
+    // Check if key is already down to avoid repeats being counted as multiple activations
+    if (
+      focusRipple &&
+      !this.keyDown &&
+      this.state.keyboardFocused &&
+      this.ripple &&
+      key === 'space'
+    ) {
+      this.keyDown = true;
+      event.persist();
+      this.ripple.stop(event, () => {
+        this.ripple.start(event);
+      });
+    }
+
+    if (onKeyDown) {
+      onKeyDown(event);
+    }
+
+    // Keyboard accessibility for non interactive elements
+    if (

~~~

#### 4. bash

~~~
cd /testbed; sed -n 200,325p packages/material-ui/src/ButtonBase/ButtonBase.js; sed -n 415,630p packages/material-ui/src/ButtonBase/ButtonBase.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
   */
  const keydownRef = React.useRef(false);
  const handleKeyDown = useEventCallback(event => {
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

    if (onKeyDown) {
      onKeyDown(event);
    }

    const button = getButtonNode();
    // Keyboard accessibility for non interactive elements
    if (
      event.target === event.currentTarget &&
      component &&
      component !== 'button' &&
      (event.key === ' ' || event.key === 'Enter') &&
      !(button.tagName === 'A' && button.href)
    ) {
      event.preventDefault();
      if (onClick) {
        onClick(event);
      }
    }
  });
  const handleKeyUp = useEventCallback(event => {
    if (focusRipple && event.key === ' ' && rippleRef.current && focusVisible) {
      keydownRef.current = false;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.pulsate(event);
      });
    }
    if (onKeyUp) {
      onKeyUp(event);
    }
  });

  const className = clsx(
    classes.root,
    {
      [classes.disabled]: disabled,
      [classes.focusVisible]: focusVisible,
      [focusVisibleClassName]: focusVisible,
    },
    classNameProp,
  );

  let ComponentProp = component;

  if (ComponentProp === 'button' && other.href) {
    ComponentProp = 'a';
  }

  const buttonProps = {};
  if (ComponentProp === 'button') {
    buttonProps.type = type;
    buttonProps.disabled = disabled;
  } else {
    buttonProps.role = 'button';
    buttonProps['aria-disabled'] = disabled;
  }

  const handleUserRef = useForkRef(buttonRefProp, ref);
  const handleOwnRef = useForkRef(focusVisibleRef, buttonRef);
  const handleRef = useForkRef(handleUserRef, handleOwnRef);

  return (
    <ComponentProp
      className={className}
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
      {!disableRipple && !disabled ? (
        <NoSsr>
          {/* TouchRipple is only needed client side, x2 boost on the server. */}
          <TouchRipple ref={rippleRef} center={centerRipple} {...TouchRippleProps} />
        </NoSsr>
      ) : null}
    </ComponentProp>
  );
});

ButtonBase.propTypes = {
  /**
   * A ref for imperative actions.
   * It currently only supports `focusVisible()` action.
   */
  action: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * Use that property to pass a ref callback to the native button component.
   * @deprecated Use `ref` instead
   */
  buttonRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * If `true`, the ripples will be centered.
   * They won't start at the cursor interaction position.
   */
  centerRipple: PropTypes.bool,

      focusVisible(button);

      expect(button).to.have.class(classes.focusVisible);

      setProps({ disabled: true });

      expect(button).not.to.have.class(classes.focusVisible);
    });

    it('should use aria attributes for other components', () => {
      const { getByRole } = render(
        <ButtonBase component="span" disabled>
          Hello
        </ButtonBase>,
      );
      expect(getByRole('button')).not.to.have.attribute('disabled');
      expect(getByRole('button')).to.have.attribute('aria-disabled', 'true');
    });
  });

  describe('prop: component', () => {
    it('should allow to use a link component', () => {
      const Link = React.forwardRef((props, ref) => (
        <div data-testid="link" ref={ref} {...props} />
      ));
      const { getByTestId } = render(<ButtonBase component={Link}>Hello</ButtonBase>);

      expect(getByTestId('link')).to.have.attribute('role', 'button');
    });
  });

  describe('event: focus', () => {
    it('when disabled should not call onFocus', () => {
      const onFocusSpy = spy();
      const { getByRole } = render(
        <ButtonBase component="div" disabled onFocus={onFocusSpy}>
          Hello
        </ButtonBase>,
      );

      getByRole('button').focus();

      expect(onFocusSpy.callCount).to.equal(0);
    });

    it('has a focus-visible polyfill', () => {
      const { getByText } = render(<ButtonBase>Hello</ButtonBase>);
      const button = getByText('Hello');
      simulatePointerDevice();

      expect(button).not.to.have.class(classes.focusVisible);
      button.focus();
      expect(button).not.to.have.class(classes.focusVisible);
      focusVisible(button);
      expect(button).to.have.class(classes.focusVisible);
    });

    it('onFocusVisibleHandler() should propagate call to onFocusVisible prop', () => {
      const onFocusVisibleSpy = spy();
      const { getByRole } = render(
        <ButtonBase component="span" onFocusVisible={onFocusVisibleSpy}>
          Hello
        </ButtonBase>,
      );
      simulatePointerDevice();

      focusVisible(getByRole('button'));

      expect(onFocusVisibleSpy.calledOnce).to.be.true;
      expect(onFocusVisibleSpy.firstCall.args).to.have.lengthOf(1);
    });

    it('can be autoFocused', () => {
      // as of react@16.8.6 autoFocus causes focus to be emitted before refs
      // so we need to check if we're resilient against it
      const { getByText } = render(<ButtonBase autoFocus>Hello</ButtonBase>);

      expect(getByText('Hello')).to.be.focused;
    });
  });

  describe('event: keydown', () => {
    it('ripples on repeated keydowns', () => {
      const { container, getByText } = render(
        <ButtonBase focusRipple TouchRippleProps={{ classes: { rippleVisible: 'ripple-visible' } }}>
          Hello
        </ButtonBase>,
      );

      const button = getByText('Hello');

      button.focus();
      fireEvent.keyDown(document.activeElement || document.body, { key: 'Enter' });

      expect(container.querySelectorAll('.ripple-visible')).to.have.lengthOf(1);

      // technically the second keydown should be fire with repeat: true
      // but that isn't implemented in IE 11 so we shouldn't mock it here either
      fireEvent.keyDown(document.activeElement || document.body, { key: 'Enter' });

      expect(container.querySelectorAll('.ripple-visible')).to.have.lengthOf(1);
    });

    describe('prop: onKeyDown', () => {
      it('call it when keydown events are dispatched', () => {
        const onKeyDownSpy = spy();
        const { getByText } = render(<ButtonBase onKeyDown={onKeyDownSpy}>Hello</ButtonBase>);

        fireEvent.keyDown(getByText('Hello'));

        expect(onKeyDownSpy.callCount).to.equal(1);
      });
    });

    describe('prop: disableTouchRipple', () => {
      it('creates no ripples on click', () => {
        const { getByText } = render(
          <ButtonBase
            disableTouchRipple
            TouchRippleProps={{
              classes: {
                rippleVisible: 'ripple-visible',
              },
            }}
          >
            Hello
          </ButtonBase>,
        );
        const button = getByText('Hello');

        fireEvent.click(button);

        expect(button).not.to.have.class('ripple-visible');
      });
    });

    describe('prop: disableRipple', () => {
      it('removes the TouchRipple', () => {
        const { getByText } = render(
          <ButtonBase disableRipple focusRipple TouchRippleProps={{ className: 'touch-ripple' }}>
            Hello
          </ButtonBase>,
        );

        expect(getByText('Hello').querySelector('.touch-ripple')).to.be.null;
      });
    });

    describe('keyboard accessibility for non interactive elements', () => {
      it('calls onClick when a spacebar is pressed on the element', () => {
        const onClickSpy = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase onClick={onClickSpy} component="div">
            Hello
          </ButtonBase>,
        );

        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, {
          key: ' ',
        });

        expect(onClickSpy.calledOnce).to.be.true;
        // defaultPrevented?
        expect(onClickSpy.returnValues[0]).to.be.true;
      });

      it('prevents default with an anchor and empty href', () => {
        const onClickSpy = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase component="a" onClick={onClickSpy}>
            Hello
          </ButtonBase>,
        );

        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, { key: 'Enter' });

        expect(onClickSpy.calledOnce).to.be.true;
        // defaultPrevented?
        expect(onClickSpy.returnValues[0]).to.be.true;
      });

      it('should ignore anchors with href', () => {
        const onClick = spy();
        const onKeyDown = spy(event => event.defaultPrevented);
        const { getByRole } = render(
          <ButtonBase component="a" href="href" onClick={onClick} onKeyDown={onKeyDown}>
            Hello
          </ButtonBase>,
        );
        const button = getByRole('button');
        button.focus();
        fireEvent.keyDown(document.activeElement || document.body, {
          key: 'Enter',
        });

        expect(onClick.calledOnce).to.be.false;
        // defaultPrevented
        expect(onKeyDown.returnValues[0]).to.be.false;
      });
    });
  });

  describe('prop: action', () => {
    it('should be able to focus visible the button', () => {
      /**
       * @type {React.RefObject<import('./ButtonBase').ButtonBaseActions>}
       */
      const buttonActionsRef = React.createRef();
      const { getByText } = render(
        <ButtonBase action={buttonActionsRef} focusVisibleClassName="focusVisible">
          Hello

~~~

#### 5. bash

~~~
cd /testbed; sed -n 255,420p packages/material-ui/src/Chip/Chip.js; grep -rln "ButtonBase" packages/*/src --include=*.js; grep -rn "href=\|\"a\"\|component=\"" packages/material-ui/src packages/material-ui-lab/src --include=*.test.js | head -60; grep -rn "role=\|getByRole" packages/material-ui/test packages/*/src --include=*.test.js -l; cat docs/src/pages/components/buttons/buttons.md | grep -n -i "role\|href\|access"; git status --short; git diff package.json
~~~

**Result 5**

~~~
exit code 0, 0.7s
    onClick,
    onDelete,
    onKeyDown,
    onKeyUp,
    size = 'medium',
    variant = 'default',
    ...other
  } = props;

  const chipRef = React.useRef(null);

  const handleDeleteIconClick = event => {
    // Stop the event from bubbling up to the `Chip`
    event.stopPropagation();
    if (onDelete) {
      onDelete(event);
    }
  };

  const handleKeyDown = event => {
    if (onKeyDown) {
      onKeyDown(event);
    }

    // Ignore events from children of `Chip`.
    if (event.currentTarget !== event.target) {
      return;
    }

    const key = event.key;
    if (
      key === ' ' ||
      key === 'Enter' ||
      key === 'Backspace' ||
      key === 'Delete' ||
      key === 'Escape'
    ) {
      event.preventDefault();
    }
  };

  const handleKeyUp = event => {
    if (onKeyUp) {
      onKeyUp(event);
    }

    // Ignore events from children of `Chip`.
    if (event.currentTarget !== event.target) {
      return;
    }

    const key = event.key;
    if (onClick && (key === ' ' || key === 'Enter')) {
      onClick(event);
    } else if (onDelete && (key === 'Backspace' || key === 'Delete')) {
      onDelete(event);
    } else if (key === 'Escape' && chipRef.current) {
      chipRef.current.blur();
    }
  };

  const clickable = clickableProp !== false && onClick ? true : clickableProp;
  const small = size === 'small';

  const className = clsx(
    classes.root,
    {
      [classes.sizeSmall]: small,
      [classes[`color${capitalize(color)}`]]: color !== 'default',
      [classes.clickable]: clickable,
      [classes[`clickableColor${capitalize(color)}`]]: clickable && color !== 'default',
      [classes.deletable]: onDelete,
      [classes[`deletableColor${capitalize(color)}`]]: onDelete && color !== 'default',
      [classes.outlined]: variant === 'outlined',
      [classes.outlinedPrimary]: variant === 'outlined' && color === 'primary',
      [classes.outlinedSecondary]: variant === 'outlined' && color === 'secondary',
    },
    classNameProp,
  );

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
      className: clsx(classes.avatar, avatarProp.props.className, {
        [classes.avatarSmall]: small,
        [classes[`avatarColor${capitalize(color)}`]]: color !== 'default',
      }),
      childrenClassName: clsx(classes.avatarChildren, avatarProp.props.childrenClassName),
    });
  }

  let icon = null;
  if (iconProp && React.isValidElement(iconProp)) {
    icon = React.cloneElement(iconProp, {
      className: clsx(classes.icon, iconProp.props.className, {
        [classes.iconSmall]: small,
        [classes[`iconColor${capitalize(color)}`]]: color !== 'default',
      }),
    });
  }

  warning(
    !avatar || !icon,
    'Material-UI: the Chip component can not handle the avatar ' +
      'and the icon property at the same time. Pick one.',
  );

  const handleRef = useForkRef(chipRef, ref);

  return (
    <Component
      role={clickable || onDelete ? 'button' : undefined}
      className={className}
      tabIndex={clickable || onDelete ? 0 : undefined}
      onClick={onClick}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      ref={handleRef}
      {...other}
    >
      {avatar || icon}
      <span
        className={clsx(classes.label, {
          [classes.labelSmall]: small,
        })}
      >
        {label}
      </span>
      {deleteIcon}
    </Component>
  );
});

Chip.propTypes = {
  /**
   * Avatar element.
   */
  avatar: PropTypes.element,
  /**
   * This property isn't supported.
   * Use the `component` property if you need to change the children structure.
   */
packages/material-ui-benchmark/src/core.js
packages/material-ui-lab/src/ToggleButton/ToggleButton.js
packages/material-ui-lab/src/ToggleButton/ToggleButton.test.js
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js
packages/material-ui-lab/src/ToggleButtonGroup/ToggleButtonGroup.test.js
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.test.js
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js
packages/material-ui/src/Button/Button.test.js
packages/material-ui/src/Button/Button.js
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js
packages/material-ui/src/internal/SwitchBase.test.js
packages/material-ui/src/index.js
packages/material-ui/src/Link/Link.js
packages/material-ui/src/TableSortLabel/TableSortLabel.js
packages/material-ui/src/TableSortLabel/TableSortLabel.test.js
packages/material-ui/src/ListItem/ListItem.test.js
packages/material-ui/src/ListItem/ListItem.js
packages/material-ui/src/CardActionArea/CardActionArea.js
packages/material-ui/src/CardActionArea/CardActionArea.test.js
packages/material-ui/src/MenuItem/MenuItem.test.js
packages/material-ui/src/styles/createMuiTheme.test.js
packages/material-ui/src/TablePagination/TablePagination.test.js
packages/material-ui/src/StepButton/StepButton.test.js
packages/material-ui/src/StepButton/StepButton.js
packages/material-ui/src/ButtonBase/ButtonBase.test.js
packages/material-ui/src/ButtonBase/ButtonBase.js
packages/material-ui/src/ButtonBase/index.js
packages/material-ui/src/IconButton/IconButton.test.js
packages/material-ui/src/IconButton/IconButton.js
packages/material-ui/src/Fab/Fab.js
packages/material-ui/src/Fab/Fab.test.js
packages/material-ui/src/Tabs/TabScrollButton.js
packages/material-ui/src/Tabs/TabScrollButton.test.js
packages/material-ui/src/Tabs/Tabs.test.js
packages/material-ui/src/Tab/Tab.test.js
packages/material-ui/src/Tab/Tab.js
packages/material-ui/src/InputBase/InputBase.test.js:462:                <Select value="a" name="suffix" />
packages/material-ui/src/Grid/Grid.test.js:92:      const wrapper = shallow(<Grid component="span" onClick={handleClick} />);
packages/material-ui/src/Box/Box.test.js:28:      <Box component="span" m={1}>
packages/material-ui/src/Link/Link.test.js:23:    classes = getClasses(<Link href="/">Home</Link>);
packages/material-ui/src/Link/Link.test.js:30:  describeConformance(<Link href="/">Home</Link>, () => ({
packages/material-ui/src/Link/Link.test.js:39:    const wrapper = mount(<Link href="/">Home</Link>);
packages/material-ui/src/Link/Link.test.js:45:      <Link href="/" color="primary">
packages/material-ui/src/Link/Link.test.js:63:        <Link href="/" {...handlers}>
packages/material-ui/src/Link/Link.test.js:78:      const wrapper = mount(<Link href="/">Home</Link>);
packages/material-ui/src/ListItem/ListItem.test.js:96:        <ListItem component="span">
packages/material-ui/src/Table/Table.test.js:38:      const wrapper = mount(<Table component="div">foo</Table>);
packages/material-ui/src/Typography/Typography.test.js:110:      const wrapper = shallow(<Typography component="h1">Hello</Typography>);
packages/material-ui/src/CardMedia/CardMedia.test.js:50:      const wrapper = shallow(<CardMedia image="/foo.jpg" component="img" />);
packages/material-ui/src/CardMedia/CardMedia.test.js:55:      const wrapper = shallow(<CardMedia image="/foo.jpg" component="iframe" />);
packages/material-ui/src/CardMedia/CardMedia.test.js:60:      const wrapper = shallow(<CardMedia src="/foo.jpg" component="picture" />);
packages/material-ui/src/CardMedia/CardMedia.test.js:65:      const wrapper = shallow(<CardMedia image="/foo.jpg" component="table" />);
packages/material-ui/src/Divider/Divider.test.js:76:      const wrapper = mount(<Divider component="div" />);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:85:        <ButtonBase component="span" role="checkbox" aria-checked={false} />,
packages/material-ui/src/ButtonBase/ButtonBase.test.js:100:      const { getByRole } = render(<ButtonBase component="span">Hello</ButtonBase>);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:108:      const { getByRole } = render(<ButtonBase href="https://google.com">Hello</ButtonBase>);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:116:      const { getByRole } = render(<ButtonBase component="a">Hello</ButtonBase>);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:126:        <ButtonBase component="span" href="https://google.com">
packages/material-ui/src/ButtonBase/ButtonBase.test.js:404:        <ButtonBase disabled component="button">
packages/material-ui/src/ButtonBase/ButtonBase.test.js:427:        <ButtonBase component="span" disabled>
packages/material-ui/src/ButtonBase/ButtonBase.test.js:451:        <ButtonBase component="div" disabled onFocus={onFocusSpy}>
packages/material-ui/src/ButtonBase/ButtonBase.test.js:476:        <ButtonBase component="span" onFocusVisible={onFocusVisibleSpy}>
packages/material-ui/src/ButtonBase/ButtonBase.test.js:568:          <ButtonBase onClick={onClickSpy} component="div">
packages/material-ui/src/ButtonBase/ButtonBase.test.js:587:          <ButtonBase component="a" onClick={onClickSpy}>
packages/material-ui/src/ButtonBase/ButtonBase.test.js:605:          <ButtonBase component="a" href="href" onClick={onClick} onKeyDown={onKeyDown}>
packages/material-ui/test/integration/MenuList.test.js
packages/material-ui-lab/src/Slider/Slider.test.js
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.test.js
packages/material-ui/src/Step/Step.test.js
packages/material-ui/src/Popper/Popper.test.js
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js
packages/material-ui/src/MenuItem/MenuItem.test.js
packages/material-ui/src/Tooltip/Tooltip.test.js
packages/material-ui/src/Divider/Divider.test.js
packages/material-ui/src/ButtonBase/ButtonBase.test.js
packages/material-ui/src/Select/Select.test.js
packages/material-ui/src/Select/SelectInput.test.js
packages/material-ui/src/Tabs/Tabs.test.js
 M package.json
 M yarn.lock
?? custom-reporter.js
diff --git a/package.json b/package.json
index 2af49428f..0837ace5a 100644
--- a/package.json
+++ b/package.json
@@ -59,22 +59,24 @@
     "@testing-library/react": "^8.0.2",
     "@trendmicro/react-interpolate": "^0.5.5",
     "@types/autosuggest-highlight": "^3.1.0",
-    "@types/chai": "^4.1.7",
-    "@types/chai-dom": "^0.0.7",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
     "@types/jsdom": "^12.2.3",
     "@types/lodash": "^4.14.123",
     "@types/mocha": "^5.2.7",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.8.10",
     "@types/react-autosuggest": "^9.3.7",
-    "@types/react-dom": "^16.0.9",
+    "@types/react-dom": "^19.1.8",
     "@types/react-router-dom": "^4.3.1",
     "@types/react-select": "^2.0.14",
     "@types/react-swipeable-views": "^0.13.0",
     "@types/react-text-mask": "^5.4.2",
     "@types/react-virtualized": "^9.21.1",
     "@types/react-window": "^1.7.0",
-    "@types/sinon": "^7.0.13",
+    "@types/sinon": "^17.0.4",
     "@types/styled-components": "4.1.12",
     "@zeit/next-typescript": "^1.1.1",
     "address": "^1.0.3",

~~~

**Assistant**

~~~
The rule belongs in ButtonBase. ListItem only passes its props through, so I'll check that and the anchor idioms used in the docs, then write the tests first.
~~~

#### 6. bash

~~~
cd /testbed; sed -n 75,190p packages/material-ui/src/ListItem/ListItem.js; sed -n 1,75p packages/material-ui/src/ListItem/ListItem.test.js; grep -rnE "\bto=|component=\{" docs/src/pages --include=*.js --include=*.md | grep -E "to=|Link|Router" | head -30; grep -rln "react-router" packages/*/src packages/*/test; grep -n "component=\|href" packages/material-ui/src/Chip/Chip.test.js; cat test/mocha.opts; grep -n '"version"' node_modules/@testing-library/dom/package.json node_modules/react-router-dom/package.json; grep -rn 'role="button"\|role=button' docs/src packages/*/test test --include=*.js --include=*.md --include=*.tsx | head
~~~

**Result 6**

~~~
exit code 0, 0.5s
  },
  /* Styles applied to the `component` element if `children` includes `ListItemSecondaryAction`. */
  secondaryAction: {
    // Add some space to avoid collision as `ListItemSecondaryAction`
    // is absolutely positioned.
    paddingRight: 48,
  },
  /* Pseudo-class applied to the root element if `selected={true}`. */
  selected: {},
});

const useEnhancedEffect = typeof window === 'undefined' ? React.useEffect : React.useLayoutEffect;

/**
 * Uses an additional container component if `ListItemSecondaryAction` is the last child.
 */
const ListItem = React.forwardRef(function ListItem(props, ref) {
  const {
    alignItems = 'center',
    autoFocus = false,
    button = false,
    children: childrenProp,
    classes,
    className,
    component: componentProp,
    ContainerComponent = 'li',
    ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
    dense,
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
import React from 'react';
import { assert } from 'chai';
import PropTypes from 'prop-types';
import { getClasses, createMount, findOutermostIntrinsic } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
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

  describeConformance(<ListItem />, () => ({
    classes,
    inheritComponent: 'li',
    mount,
    refInstanceof: window.HTMLLIElement,
  }));

  it('should render with gutters classes', () => {
    const wrapper = mount(<ListItem className="woofListItem" />);
    const listItem = wrapper.find('li');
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
docs/src/pages/guides/composition/composition.md:68:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition.md:87:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition.md:94:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition.md:114:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-fr.md:58:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-fr.md:76:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-fr.md:83:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-fr.md:102:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-pt.md:58:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-pt.md:76:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-pt.md:83:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-pt.md:102:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-de.md:58:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-de.md:76:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-de.md:83:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-de.md:102:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-ru.md:57:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-ru.md:75:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-ru.md:82:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-ru.md:101:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-es.md:58:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-es.md:76:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-es.md:83:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-es.md:102:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/composition-ja.md:58:    <ListItem button component={props => <Link to={to} {...props} />}>
docs/src/pages/guides/composition/composition-ja.md:76:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/composition-ja.md:83:        <ListItem button component={this.renderLink}>
docs/src/pages/guides/composition/composition-ja.md:102:<ListItem button component={Link} to="/">
docs/src/pages/guides/composition/ComponentProperty.js:30:    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
docs/src/pages/guides/composition/ComponentProperty.js:37:        <ListItem button component={this.renderLink}>
packages/material-ui/src/Button/Button.spec.tsx
packages/material-ui/test/typescript/hoc-interop.spec.tsx
packages/material-ui/test/typescript/components.spec.tsx
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
node_modules/@testing-library/dom/package.json:3:  "version": "5.4.0",
node_modules/react-router-dom/package.json:3:  "version": "5.0.0",
docs/src/pages/guides/composition/composition.md:160:- const MyButton = props => <div role="button" {...props} />;
docs/src/pages/guides/composition/composition.md:161:+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />);
docs/src/pages/guides/composition/composition-fr.md:143:- const MyButton = props => <div role="button" {...props} />;
docs/src/pages/guides/composition/composition-fr.md:144:+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />);
docs/src/pages/guides/composition/composition-pt.md:143:- const MyButton = props => <div role="button" {...props} />;
docs/src/pages/guides/composition/composition-pt.md:144:+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />);
docs/src/pages/guides/composition/composition-de.md:143:- const MyButton = props => <div role="button" {...props} />;
docs/src/pages/guides/composition/composition-de.md:144:+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />);
docs/src/pages/guides/composition/composition-ru.md:142:- const MyButton = props => <div role="button" {...props} />;
docs/src/pages/guides/composition/composition-ru.md:143:+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />);

~~~

**Assistant**

~~~
Now the tests. The existing anchor+href cases assert `role=button`, which is exactly the behaviour the issue reports as wrong, so I'm updating those.
~~~

#### 7. bash

~~~
cd /testbed; cat test/utils/createClientRender.js | head -80; grep -n "^import\|describe('prop: component\|describe('" packages/material-ui/src/Button/Button.test.js packages/material-ui/src/ListItem/ListItem.test.js
~~~

**Result 7**

~~~
exit code 0, 0.2s
import React from 'react';
import {
  act,
  cleanup,
  createEvent,
  fireEvent as rtlFireEvent,
  render,
} from '@testing-library/react';

/**
 *
 * @param {React.ReactElement} element
 * @param {object} [options]
 * @param {boolean} [options.baseElement] - https://testing-library.com/docs/react-testing-library/api#baseelement-1
 * @param {boolean} [options.disableUnnmount] - if true does not cleanup before mount
 * @param {boolean} [options.strict] - wrap in React.StrictMode?
 * @returns {import('@testing-library/react').RenderResult & { setProps(props: object): void}}
 * TODO: type return RenderResult in setProps
 */
function clientRender(element, options = {}) {
  const { baseElement, disableUnnmount = false, strict = false } = options;

  if (!disableUnnmount) {
    cleanup();
  }

  const Mode = strict ? React.StrictMode : React.Fragment;
  const result = render(element, { baseElement, wrapper: Mode });

  /**
   * convenience helper. Better than repeating all props.
   */
  result.setProps = function setProps(props) {
    result.rerender(React.cloneElement(element, props));
    return result;
  };

  return result;
}

export function createClientRender(globalOptions = {}) {
  const { strict: globalStrict } = globalOptions;

  const baseElement = document.createElement('div');
  baseElement.className = 'rtl--baseElement';
  document.body.appendChild(baseElement);

  return function configuredClientRender(element, options = {}) {
    const { strict = globalStrict, ...localOptions } = options;

    return clientRender(element, { ...localOptions, baseElement, strict });
  };
}

const fireEvent = Object.assign(rtlFireEvent, {
  // polyfill event.key for chrome 49 (supported in Material-UI v4)
  // for user-interactions react does the polyfilling but manually created
  // events don't have this luxury
  keyDown(element, options = {}) {
    const event = createEvent.keyDown(element, options);
    Object.defineProperty(event, 'key', {
      get() {
        return options.key || '';
      },
    });

    rtlFireEvent(element, event);
  },
  keyUp(element, options = {}) {
    const event = createEvent.keyUp(element, options);
    Object.defineProperty(event, 'key', {
      get() {
        return options.key || '';
      },
    });

    rtlFireEvent(element, event);
  },
});

packages/material-ui/src/Button/Button.test.js:1:import React from 'react';
packages/material-ui/src/Button/Button.test.js:2:import { assert } from 'chai';
packages/material-ui/src/Button/Button.test.js:3:import { createMount, createShallow, createRender, getClasses } from '@material-ui/core/test-utils';
packages/material-ui/src/Button/Button.test.js:4:import describeConformance from '../test-utils/describeConformance';
packages/material-ui/src/Button/Button.test.js:5:import Button from './Button';
packages/material-ui/src/Button/Button.test.js:6:import ButtonBase from '../ButtonBase';
packages/material-ui/src/Button/Button.test.js:7:import Icon from '../Icon';
packages/material-ui/src/Button/Button.test.js:9:describe('<Button />', () => {
packages/material-ui/src/Button/Button.test.js:201:  describe('server-side', () => {
packages/material-ui/src/ListItem/ListItem.test.js:1:import React from 'react';
packages/material-ui/src/ListItem/ListItem.test.js:2:import { assert } from 'chai';
packages/material-ui/src/ListItem/ListItem.test.js:3:import PropTypes from 'prop-types';
packages/material-ui/src/ListItem/ListItem.test.js:4:import { getClasses, createMount, findOutermostIntrinsic } from '@material-ui/core/test-utils';
packages/material-ui/src/ListItem/ListItem.test.js:5:import describeConformance from '../test-utils/describeConformance';
packages/material-ui/src/ListItem/ListItem.test.js:6:import consoleErrorMock from 'test/utils/consoleErrorMock';
packages/material-ui/src/ListItem/ListItem.test.js:7:import ListItemText from '../ListItemText';
packages/material-ui/src/ListItem/ListItem.test.js:8:import ListItemSecondaryAction from '../ListItemSecondaryAction';
packages/material-ui/src/ListItem/ListItem.test.js:9:import ListItem from './ListItem';
packages/material-ui/src/ListItem/ListItem.test.js:10:import ButtonBase from '../ButtonBase';
packages/material-ui/src/ListItem/ListItem.test.js:11:import ListContext from '../List/ListContext';
packages/material-ui/src/ListItem/ListItem.test.js:17:describe('<ListItem />', () => {
packages/material-ui/src/ListItem/ListItem.test.js:56:  describe('prop: button', () => {
packages/material-ui/src/ListItem/ListItem.test.js:63:  describe('context: dense', () => {
packages/material-ui/src/ListItem/ListItem.test.js:81:  describe('secondary action', () => {
packages/material-ui/src/ListItem/ListItem.test.js:142:    describe('warnings', () => {
packages/material-ui/src/ListItem/ListItem.test.js:178:  describe('prop: focusVisibleClassName', () => {

~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js",
 "old": "      const { getByRole } = render(<ButtonBase href=\"https://google.com\">Hello</ButtonBase>);\n      const button = getByRole('button');\n\n      expect(button).to.have.property('nodeName', 'A');\n      expect(button).to.have.attribute('href', 'https://google.com');\n    });\n",
 "new": "      const { getByText } = render(<ButtonBase href=\"https://google.com\">Hello</ButtonBase>);\n      const button = getByText('Hello');\n\n      expect(button).to.have.property('nodeName', 'A');\n      expect(button).not.to.have.attribute('role');\n      expect(button).not.to.have.attribute('type');\n      expect(button).to.have.attribute('href', 'https://google.com');\n    });\n\n    it('should not apply role=\"button\" to an a element with a href', () => {\n      const { getByText } = render(\n        <ButtonBase component=\"a\" href=\"https://google.com\">\n          Hello\n        </ButtonBase>,\n      );\n      const link = getByText('Hello');\n\n      expect(link).to.have.property('nodeName', 'A');\n      expect(link).not.to.have.attribute('role');\n    });\n\n    it('should keep an explicit role on an a element with a href', () => {\n      const { getByText } = render(\n        <ButtonBase href=\"https://google.com\" role=\"tab\">\n          Hello\n        </ButtonBase>,\n      );\n\n      expect(getByText('Hello')).to.have.attribute('role', 'tab');\n    });\n\n    it('should use aria-disabled without a role on a disabled link', () => {\n      const { getByText } = render(\n        <ButtonBase href=\"https://google.com\" disabled>\n          Hello\n        </ButtonBase>,\n      );\n\n      expect(getByText('Hello')).not.to.have.attribute('role');\n      expect(getByText('Hello')).to.have.attribute('aria-disabled', 'true');\n    });\n"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js",
 "old": "      expect(getByTestId('link')).to.have.attribute('role', 'button');\n    });\n",
 "new": "      expect(getByTestId('link')).to.have.attribute('role', 'button');\n    });\n\n    it('should not apply role=\"button\" to a link component with a href', () => {\n      const Link = React.forwardRef((props, ref) => (\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        <a data-testid=\"link\" ref={ref} {...props} />\n      ));\n      const { getByTestId } = render(\n        // @ts-ignore\n        <ButtonBase component={Link} href=\"/path\">\n          Hello\n        </ButtonBase>,\n      );\n\n      expect(getByTestId('link')).to.have.attribute('href', '/path');\n      expect(getByTestId('link')).not.to.have.attribute('role');\n    });\n\n    it('should not apply role=\"button\" to a router link component', () => {\n      // @ts-ignore\n      const Link = React.forwardRef(({ to, ...props }, ref) => (\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        <a data-testid=\"link\" ref={ref} href={to} {...props} />\n      ));\n      const { getByTestId } = render(\n        // @ts-ignore\n        <ButtonBase component={Link} to=\"/path\">\n          Hello\n        </ButtonBase>,\n      );\n\n      expect(getByTestId('link')).to.have.attribute('href', '/path');\n      expect(getByTestId('link')).not.to.have.attribute('role');\n    });\n"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js",
 "old": "        const { getByRole } = render(\n          <ButtonBase component=\"a\" href=\"href\" onClick={onClick} onKeyDown={onKeyDown}>\n            Hello\n          </ButtonBase>,\n        );\n        const button = getByRole('button');",
 "new": "        const { getByText } = render(\n          <ButtonBase component=\"a\" href=\"href\" onClick={onClick} onKeyDown={onKeyDown}>\n            Hello\n          </ButtonBase>,\n        );\n        const button = getByText('Hello');"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "      assert.strictEqual(findOutermostIntrinsic(wrapper).type(), 'div');\n    });\n  });\n\n  describe('context: dense', () => {",
 "new": "      assert.strictEqual(findOutermostIntrinsic(wrapper).type(), 'div');\n      assert.strictEqual(findOutermostIntrinsic(wrapper).props().role, 'button');\n    });\n\n    it('should not have role=\"button\" when rendering a link', () => {\n      const Link = React.forwardRef(({ to, ...props }, ref) => (\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        <a ref={ref} href={to} {...props} />\n      ));\n      const wrapper = mount(\n        <ListItem component={Link} to=\"/path\" button>\n          Hi there\n        </ListItem>,\n      );\n      const link = findOutermostIntrinsic(wrapper);\n      assert.strictEqual(link.type(), 'a');\n      assert.strictEqual(link.props().href, '/path');\n      assert.strictEqual(link.props().role, undefined);\n    });\n  });\n\n  describe('context: dense', () => {"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/ButtonBase/ButtonBase.test.js packages/material-ui/src/ListItem/ListItem.test.js 2>&1 | grep -v \"^\\s*at \" | tail -80",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 124 (went idle without ending and was stopped), 131.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․!!․!․․․․․․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․․․․․․․․․
  ․․․․․․!․․․․․․․․․

  66 passing (2s)
  6 failing

  1) <ButtonBase />
       root node
         should automatically change the button to an a element when href is provided:
     AssertionError: expected a.MuiButtonBase-root[tabindex="0"][role="button"][href="https://google.com"] not to have an attribute 'role'

  2) <ButtonBase />
       root node
         should not apply role="button" to an a element with a href:
     AssertionError: expected a.MuiButtonBase-root[tabindex="0"][role="button"][href="https://google.com"] not to have an attribute 'role'

  3) <ButtonBase />
       root node
         should use aria-disabled without a role on a disabled link:
     AssertionError: expected a.MuiButtonBase-root.Mui-disabled[tabindex="-1"][role="button"][aria-disabled="true"][href="https://google.com"] not to have an attribute 'role'

  4) <ButtonBase />
       prop: component
         should not apply role="button" to a link component with a href:
     AssertionError: expected a.MuiButtonBase-root[data-testid="link"][tabindex="0"][role="button"][href="/path"] not to have an attribute 'role'

  5) <ButtonBase />
       prop: component
         should not apply role="button" to a router link component:
     AssertionError: expected a.MuiButtonBase-root[data-testid="link"][href="/path"][tabindex="0"][role="button"] not to have an attribute 'role'

  6) <ListItem />
       prop: button
         should not have role="button" when rendering a link:
     AssertionError: expected 'button' to equal undefined



Terminated

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
All six failures are for the issue's reason. Next, the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ButtonBase/ButtonBase.js",
 "old": "    buttonProps.role = 'button';\n    buttonProps['aria-disabled'] = disabled;",
 "new": "    // Links navigate, they shouldn't be announced as buttons. An anchor without a href isn't a link.\n    // Custom components are considered links if they get a destination, e.g. `to` with react-router.\n    const isLink =\n      typeof ComponentProp === 'string'\n        ? ComponentProp === 'a' && other.href\n        : other.href || other.to;\n    if (!isLink) {\n      buttonProps.role = 'button';\n    }\n    buttonProps['aria-disabled'] = disabled;"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/ButtonBase/ButtonBase.js (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 500 npx mocha --exit 'packages/material-ui/src/**/*.test.js' 'packages/material-ui/test/**/*.test.js' 'packages/material-ui-lab/src/**/*.test.js' 2>&1 | grep -v \"^\\s*at \" | tail -50; npx eslint packages/material-ui/src/ButtonBase packages/material-ui/src/ListItem; npx prettier --check packages/material-ui/src/ButtonBase/*.js packages/material-ui/src/ListItem/*.js",
 "timeout_s": 600
}
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed/packages/material-ui; ls tsconfig*.json; cat tsconfig.test.json; timeout 400 npx tsc -p tsconfig.test.json 2>&1 | grep -E \"ButtonBase|ListItem|error\" | head -20",
 "timeout_s": 420
}
~~~

**Result 14**

~~~
exit code 0, 76.1s

  1201) <ToggleButtonGroup />
       non exclusive
         should render a selected ToggleButton if value is selected:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.

  1202) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be null when current value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1203) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be a single value when value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1204) <ToggleButtonGroup />
       prop: onChange
         exclusive
           should be a single value when a new value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1205) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an empty array when current value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1206) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array with a single value when value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1207) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array with a single value when a secondary value is toggled off:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.

  1208) <ToggleButtonGroup />
       prop: onChange
         non exclusive
           should be an array of all selected values when a second value is toggled on:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.




/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js
  499:40  error  'to' is missing in props validation  react/prop-types

/testbed/packages/material-ui/src/ListItem/ListItem.test.js
  64:40  error  'to' is missing in props validation  react/prop-types

✖ 2 problems (2 errors, 0 warnings)

Checking formatting...
All matched files use Prettier code style!

~~~

**Result 15**

~~~
exit code 0, 6.2s
tsconfig.json
tsconfig.test.json
{
  "extends": "./tsconfig",
  "compilerOptions": {
    "types": ["mocha", "node", "react"]
  },
  "include": ["../../test/utils/createDOM.d.ts", "../../test/utils/init.d.ts", "src/**/*.test.js"]
}
../../node_modules/@types/chai/index.d.ts(363,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(363,36): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,32): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,35): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,28): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,31): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(405,58): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(433,61): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(441,59): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,63): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,69): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,72): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,26): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(608,45): error TS1109: Expression expected.
../../node_modules/@types/chai/index.d.ts(608,54): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,64): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,70): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,73): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(617,31): error TS1005: ',' expected.

~~~

**Solver note**

~~~
The 1,208 failures across unrelated components point to running these files together rather than to the fix itself. I'm running the affected files one at a time to check, and fixing the lint errors in the tests meanwhile.


~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js",
 "old": "      // @ts-ignore\n      const Link = React.forwardRef(({ to, ...props }, ref) => (\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        <a data-testid=\"link\" ref={ref} href={to} {...props} />\n      ));",
 "new": "      const Link = React.forwardRef((props, ref) => {\n        // @ts-ignore\n        const { to, ...other } = props; // eslint-disable-line react/prop-types\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        return <a data-testid=\"link\" ref={ref} href={to} {...other} />;\n      });"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "      const Link = React.forwardRef(({ to, ...props }, ref) => (\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        <a ref={ref} href={to} {...props} />\n      ));",
 "new": "      const Link = React.forwardRef((props, ref) => {\n        const { to, ...other } = props; // eslint-disable-line react/prop-types\n        // eslint-disable-next-line jsx-a11y/anchor-has-content\n        return <a ref={ref} href={to} {...other} />;\n      });"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx eslint packages/material-ui/src/ButtonBase packages/material-ui/src/ListItem; npx prettier --check packages/material-ui/src/ButtonBase/*.js packages/material-ui/src/ListItem/*.js\nexport NODE_ENV=test\nfor f in $(grep -rlE \"ButtonBase|role|<(Button|IconButton|ListItem|MenuItem|Tab|Fab)\\b\" packages/material-ui/src packages/material-ui/test packages/material-ui-lab/src --include=*.test.js); do echo \"$f: $(timeout 60 npx mocha --exit $f 2>&1 | grep -E 'passing|failing' | xargs)\"; done",
 "timeout_s": 900
}
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 300 npx mocha --exit 'packages/material-ui/src/**/*.test.js' 2>&1 | grep -A25 \"failing\"; NODE_ENV=test timeout 300 npx mocha --exit 'packages/material-ui/src/**/*.test.js' 2>&1 | grep -E \"passing|failing\"",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 474.7s
Checking formatting...
All matched files use Prettier code style!
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.test.js: 13 passing (2s)
packages/material-ui/src/Button/Button.test.js: 22 passing (2s)
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.test.js: 14 passing (2s)
packages/material-ui/src/Step/Step.test.js: 9 passing (1s)
packages/material-ui/src/Popper/Popper.test.js: 15 passing (2s) 2 failing
packages/material-ui/src/internal/SwitchBase.test.js: 32 passing (2s)
packages/material-ui/src/List/List.test.js: 12 passing (1s)
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js: 18 passing (2s)
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js: 46 passing (4s)
packages/material-ui/src/TableSortLabel/TableSortLabel.test.js: 14 passing (1s)
packages/material-ui/src/ListItem/ListItem.test.js: 19 passing (2s)
packages/material-ui/src/CardActionArea/CardActionArea.test.js: 4 passing (1s)
packages/material-ui/src/MenuItem/MenuItem.test.js: 12 passing (2s)
packages/material-ui/src/MobileStepper/MobileStepper.test.js: 17 passing (3s)
packages/material-ui/src/styles/createMuiTheme.test.js: 8 passing (713ms)
packages/material-ui/src/Tooltip/Tooltip.test.js: 0 passing (1s) 29 failing
packages/material-ui/src/TablePagination/TablePagination.test.js: 14 passing (3s)
packages/material-ui/src/Divider/Divider.test.js: 14 passing (1s)
packages/material-ui/src/StepButton/StepButton.test.js: 9 passing (3s)
packages/material-ui/src/ButtonBase/ButtonBase.test.js: 53 passing (3s)
packages/material-ui/src/IconButton/IconButton.test.js: 18 passing (2s)
packages/material-ui/src/Fab/Fab.test.js: 16 passing (2s)
packages/material-ui/src/Select/Select.test.js: 8 passing (2s)
packages/material-ui/src/Select/SelectInput.test.js: 21 passing (1s) 11 failing should allow to control closing by passing onClose props:
packages/material-ui/src/Modal/Modal.test.js: 38 passing (4s)
packages/material-ui/src/Tabs/TabScrollButton.test.js: 5 passing (1s)
packages/material-ui/src/Tabs/Tabs.test.js: 23 passing (2s) 12 failing
packages/material-ui/src/Tab/Tab.test.js: 17 passing (1s)
packages/material-ui/src/RadioGroup/RadioGroup.test.js: 20 passing (4s)
packages/material-ui/test/integration/MenuList.test.js: 27 passing (4s)
packages/material-ui/test/integration/Menu.test.js: 28 passing (3s)
packages/material-ui-lab/src/ToggleButton/ToggleButton.test.js: 11 passing (2s)
packages/material-ui-lab/src/Slider/Slider.test.js: 18 passing (2s)
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.test.js: 8 passing (2s)
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js: 18 passing (19s) 1 failing
packages/material-ui-lab/src/ToggleButtonGroup/ToggleButtonGroup.test.js: 13 passing (2s)

~~~

**Result 19**

~~~
exit code 0, 141.4s
  1087 failing

  1) <Ripple />
       pulsating and stopping 2
         handleExit should trigger a timer:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:9144:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9402:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:19431:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:20342:7)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:20254:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:20228:3)
      at Object.batchedUpdates$1 [as unstable_batchedUpdates] (node_modules/react-dom/cjs/react-dom.development.js:20443:7)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1161:27)
      at render (node_modules/@testing-library/react/dist/index.js:82:26)
      at Object.rerender (node_modules/@testing-library/react/dist/index.js:96:7)
      at Object.rerender (test/utils/createClientRender.js:34:12)
      at Context.setProps (packages/material-ui/src/ButtonBase/Ripple.test.js:128:15)
      at processImmediate (node:internal/timers:466:21)

  2) <TouchRipple />
       should create individual ripples:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:321:21)
      at Context.instance (packages/material-ui/src/ButtonBase/TouchRipple.test.js:59:30)
  865 passing (58s)
  1087 failing
         should allow to control closing by passing onClose props:

~~~

**Solver note**

~~~
The combined run fails with `performance.mark is not a function`, which looks like fake timers clashing with this Node version. I'm running the five failing files alone against an untouched HEAD copy to check whether those failures predate my changes.


~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules\nexport NODE_ENV=test\nS=packages/material-ui/src\nfor f in $S/Popper/Popper $S/Tooltip/Tooltip $S/Select/SelectInput $S/Tabs/Tabs packages/material-ui-lab/src/SpeedDial/SpeedDial; do for d in /tmp/base /testbed; do cd $d; timeout 90 npx mocha --exit $f.test.js > /tmp/o 2>&1; echo \"$d $f $(grep -E '^ *[0-9]+ (passing|failing)' /tmp/o | xargs) mark=$(grep -c 'performance.mark is not' /tmp/o)\"; done; done\ngrep -A8 failing /tmp/o\ncd /testbed; rm -rf /tmp/base /tmp/o; git status --short; git diff packages/material-ui/src/ButtonBase/ButtonBase.js",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 0, 271.8s
/tmp/base packages/material-ui/src/Popper/Popper 15 passing (3s) 2 failing mark=1
/testbed packages/material-ui/src/Popper/Popper 15 passing (3s) 2 failing mark=1
/tmp/base packages/material-ui/src/Tooltip/Tooltip 0 passing (1s) 29 failing mark=1
/testbed packages/material-ui/src/Tooltip/Tooltip 0 passing (2s) 29 failing mark=1
/tmp/base packages/material-ui/src/Select/SelectInput 21 passing (3s) 11 failing mark=1
/testbed packages/material-ui/src/Select/SelectInput 21 passing (2s) 11 failing mark=1
/tmp/base packages/material-ui/src/Tabs/Tabs 23 passing (5s) 12 failing mark=1
/testbed packages/material-ui/src/Tabs/Tabs 23 passing (5s) 12 failing mark=1
/tmp/base packages/material-ui-lab/src/SpeedDial/SpeedDial 17 passing (23s) 2 failing mark=0
/testbed packages/material-ui-lab/src/SpeedDial/SpeedDial 17 passing (22s) 2 failing mark=0
  2 failing

  1) <SpeedDial />
       should render with a minimal setup:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js)
      at processImmediate (node:internal/timers:466:21)

  2) <SpeedDial />
       dial focus
 M package.json
 M packages/material-ui/src/ButtonBase/ButtonBase.js
 M packages/material-ui/src/ButtonBase/ButtonBase.test.js
 M packages/material-ui/src/ListItem/ListItem.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui/src/ButtonBase/ButtonBase.js b/packages/material-ui/src/ButtonBase/ButtonBase.js
index d157b568e..c0cbdf1f5 100644
--- a/packages/material-ui/src/ButtonBase/ButtonBase.js
+++ b/packages/material-ui/src/ButtonBase/ButtonBase.js
@@ -268,7 +268,15 @@ const ButtonBase = React.forwardRef(function ButtonBase(props, ref) {
     buttonProps.type = type;
     buttonProps.disabled = disabled;
   } else {
-    buttonProps.role = 'button';
+    // Links navigate, they shouldn't be announced as buttons. An anchor without a href isn't a link.
+    // Custom components are considered links if they get a destination, e.g. `to` with react-router.
+    const isLink =
+      typeof ComponentProp === 'string'
+        ? ComponentProp === 'a' && other.href
+        : other.href || other.to;
+    if (!isLink) {
+      buttonProps.role = 'button';
+    }
     buttonProps['aria-disabled'] = disabled;
   }


~~~

**Assistant**

~~~
`ButtonBase` no longer puts `role="button"` on links, so the issue's `<ListItem component={Link} to={path} button>` now renders as a plain link. The change is in `packages/material-ui/src/ButtonBase/ButtonBase.js`, so `ListItem`, `Button`, `Tab` and the other components built on it get it too.

**When the role is applied**
- **Anchors:** `<a>` with an `href` gets no role. An `<a>` without one is still treated as a button, as the issue asks.
- **Custom components:** these count as links when they receive `href` or `to` (as react-router links do). Otherwise they keep `role="button"`.
- **Unchanged:** other elements such as `span` keep the role, an explicit `role` still wins, and disabled links keep `aria-disabled`. No public types or props changed.

**Tests**
- I added tests for these cases to the `ButtonBase` and `ListItem` files, and both files pass.
- Two existing `ButtonBase` tests looked up an anchor with an `href` by `role="button"`, which is the behaviour the issue reports as wrong. I updated them; the original versions can't pass with this fix.
- `Popper`, `Tooltip`, `SelectInput`, `Tabs` and `SpeedDial` have failing tests, with the same counts on the untouched code. In the first four, the error is `performance.mark is not a function`; in `SpeedDial`, at least one is a timeout.
- Type-checking isn't confirmed: `tsc` stops on syntax errors in the installed `@types/chai`, which is too new for TypeScript 3.2.

**Not covered**
- **Destination hidden inside a wrapper:** with `component={props => <Link to="/x" {...props} />}`, `ButtonBase` can't see the destination and still adds the role. Passing `to` on the outer component, or `role={undefined}`, avoids it.
- **`Chip`:** it sets its own `role="button"` and doesn't use `ButtonBase`, so a clickable `Chip` rendered as a link still has the problem. I left it out because the issue is about `ButtonBase`, and `Chip` also blocks Enter on links, which needs its own fix.
~~~

Session completed.
