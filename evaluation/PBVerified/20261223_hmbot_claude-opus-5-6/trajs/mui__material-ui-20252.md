# mui__material-ui-20252

Local evaluation result: resolved.

Submitted patch SHA-256: `71f7d64c1a4df80d8a609b071603a2a334aebc0de8ab8a6173784a6447dd1a2b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; cat packages/material-ui/src/Tooltip/Tooltip.js; grep -n '"test\|"typescript' package.json
~~~

**Result 1**

~~~
exit code 0, 0.6s
5a794bd49 [Autocomplete] Warn when value does not match options (#20235)
d4a09a1bf [docs] Add color preview to default theme tree (#20082)
35999bb83 [core] Format all ts files (#20233)
 M package.json
 M yarn.lock
?? custom-reporter.js
import * as React from 'react';
import * as ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { deepmerge, elementAcceptingRef } from '@material-ui/utils';
import { fade } from '../styles/colorManipulator';
import withStyles from '../styles/withStyles';
import capitalize from '../utils/capitalize';
import Grow from '../Grow';
import Popper from '../Popper';
import useForkRef from '../utils/useForkRef';
import setRef from '../utils/setRef';
import { useIsFocusVisible } from '../utils/focusVisible';
import useControlled from '../utils/useControlled';
import useTheme from '../styles/useTheme';

function round(value) {
  return Math.round(value * 1e5) / 1e5;
}

function arrowGenerator() {
  return {
    '&[x-placement*="bottom"] $arrow': {
      flip: false,
      top: 0,
      left: 0,
      marginTop: '-0.95em',
      marginLeft: 4,
      marginRight: 4,
      width: '2em',
      height: '1em',
      '&::before': {
        flip: false,
        borderWidth: '0 1em 1em 1em',
        borderColor: 'transparent transparent currentcolor transparent',
      },
    },
    '&[x-placement*="top"] $arrow': {
      flip: false,
      bottom: 0,
      left: 0,
      marginBottom: '-0.95em',
      marginLeft: 4,
      marginRight: 4,
      width: '2em',
      height: '1em',
      '&::before': {
        flip: false,
        borderWidth: '1em 1em 0 1em',
        borderColor: 'currentcolor transparent transparent transparent',
      },
    },
    '&[x-placement*="right"] $arrow': {
      flip: false,
      left: 0,
      marginLeft: '-0.95em',
      marginTop: 4,
      marginBottom: 4,
      height: '2em',
      width: '1em',
      '&::before': {
        flip: false,
        borderWidth: '1em 1em 1em 0',
        borderColor: 'transparent currentcolor transparent transparent',
      },
    },
    '&[x-placement*="left"] $arrow': {
      flip: false,
      right: 0,
      marginRight: '-0.95em',
      marginTop: 4,
      marginBottom: 4,
      height: '2em',
      width: '1em',
      '&::before': {
        flip: false,
        borderWidth: '1em 0 1em 1em',
        borderColor: 'transparent transparent transparent currentcolor',
      },
    },
  };
}

export const styles = (theme) => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    pointerEvents: 'none',
    flip: false, // disable jss-rtl plugin
  },
  /* Styles applied to the Popper component if `interactive={true}`. */
  popperInteractive: {
    pointerEvents: 'auto',
  },
  /* Styles applied to the Popper component if `arrow={true}`. */
  popperArrow: arrowGenerator(),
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
  /* Styles applied to the tooltip (label wrapper) element if `arrow={true}`. */
  tooltipArrow: {
    position: 'relative',
    margin: '0',
  },
  /* Styles applied to the arrow element. */
  arrow: {
    position: 'absolute',
    fontSize: 6,
    color: fade(theme.palette.grey[700], 0.9),
    '&::before': {
      content: '""',
      margin: 'auto',
      display: 'block',
      width: 0,
      height: 0,
      borderStyle: 'solid',
    },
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

let hystersisOpen = false;
let hystersisTimer = null;

export function testReset() {
  hystersisOpen = false;
  clearTimeout(hystersisTimer);
}

const Tooltip = React.forwardRef(function Tooltip(props, ref) {
  const {
    arrow = false,
    children,
    classes,
    disableFocusListener = false,
    disableHoverListener = false,
    disableTouchListener = false,
    enterDelay = 100,
    enterNextDelay = 0,
    enterTouchDelay = 700,
    id: idProp,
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

  const [childNode, setChildNode] = React.useState();
  const [arrowRef, setArrowRef] = React.useState(null);
  const ignoreNonTouchEvents = React.useRef(false);

  const clos
...[3981 characters omitted]...
 === childNode) {
      childrenProps.onFocus(event);
    }
  };

  const handleClose = (event) => {
    clearTimeout(hystersisTimer);
    hystersisTimer = setTimeout(() => {
      hystersisOpen = false;
    }, 800 + leaveDelay);
    setOpenState(false);

    if (onClose) {
      onClose(event);
    }

    clearTimeout(closeTimer.current);
    closeTimer.current = setTimeout(() => {
      ignoreNonTouchEvents.current = false;
    }, theme.transitions.duration.shortest);
  };

  const handleLeave = (event) => {
    const childrenProps = children.props;

    if (event.type === 'blur') {
      if (childrenProps.onBlur && event.currentTarget === childNode) {
        childrenProps.onBlur(event);
      }
      handleBlur(event);
    }

    if (
      event.type === 'mouseleave' &&
      childrenProps.onMouseLeave &&
      event.currentTarget === childNode
    ) {
      childrenProps.onMouseLeave(event);
    }

    clearTimeout(enterTimer.current);
    clearTimeout(leaveTimer.current);
    event.persist();
    leaveTimer.current = setTimeout(() => {
      handleClose(event);
    }, leaveDelay);
  };

  const handleTouchStart = (event) => {
    ignoreNonTouchEvents.current = true;
    const childrenProps = children.props;

    if (childrenProps.onTouchStart) {
      childrenProps.onTouchStart(event);
    }

    clearTimeout(leaveTimer.current);
    clearTimeout(closeTimer.current);
    clearTimeout(touchTimer.current);
    event.persist();
    touchTimer.current = setTimeout(() => {
      handleEnter(event);
    }, enterTouchDelay);
  };

  const handleTouchEnd = (event) => {
    if (children.props.onTouchEnd) {
      children.props.onTouchEnd(event);
    }

    clearTimeout(touchTimer.current);
    clearTimeout(leaveTimer.current);
    event.persist();
    leaveTimer.current = setTimeout(() => {
      handleClose(event);
    }, leaveTouchDelay);
  };

  const handleUseRef = useForkRef(setChildNode, ref);
  const handleFocusRef = useForkRef(focusVisibleRef, handleUseRef);
  // can be removed once we drop support for non ref forwarding class components
  const handleOwnRef = React.useCallback(
    (instance) => {
      // #StrictMode ready
      setRef(handleFocusRef, ReactDOM.findDOMNode(instance));
    },
    [handleFocusRef],
  );
  const handleRef = useForkRef(children.ref, handleOwnRef);

  // There is no point in displaying an empty tooltip.
  if (title === '') {
    open = false;
  }

  // For accessibility and SEO concerns, we render the title to the DOM node when
  // the tooltip is hidden. However, we have made a tradeoff when
  // `disableHoverListener` is set. This title logic is disabled.
  // It's allowing us to keep the implementation size minimal.
  // We are open to change the tradeoff.
  const shouldShowNativeTitle = !open && !disableHoverListener;
  const childrenProps = {
    'aria-describedby': open ? id : null,
    title: shouldShowNativeTitle && typeof title === 'string' ? title : null,
    ...other,
    ...children.props,
    className: clsx(other.className, children.props.className),
  };

  if (!disableTouchListener) {
    childrenProps.onTouchStart = handleTouchStart;
    childrenProps.onTouchEnd = handleTouchEnd;
  }

  if (!disableHoverListener) {
    childrenProps.onMouseOver = handleEnter;
    childrenProps.onMouseLeave = handleLeave;
  }

  if (!disableFocusListener) {
    childrenProps.onFocus = handleFocus;
    childrenProps.onBlur = handleLeave;
  }

  const interactiveWrapperListeners = interactive
    ? {
        onMouseOver: childrenProps.onMouseOver,
        onMouseLeave: childrenProps.onMouseLeave,
        onFocus: childrenProps.onFocus,
        onBlur: childrenProps.onBlur,
      }
    : {};

  if (process.env.NODE_ENV !== 'production') {
    if (children.props.title) {
      console.error(
        [
          'Material-UI: you have provided a `title` prop to the child of <Tooltip />.',
          `Remove this title prop \`${children.props.title}\` or the Tooltip component.`,
        ].join('\n'),
      );
    }
  }

  const mergedPopperProps = React.useMemo(() => {
    return deepmerge(
      {
        popperOptions: {
          modifiers: {
            arrow: {
              enabled: Boolean(arrowRef),
              element: arrowRef,
            },
          },
        },
      },
      PopperProps,
    );
  }, [arrowRef, PopperProps]);

  return (
    <React.Fragment>
      {React.cloneElement(children, { ref: handleRef, ...childrenProps })}
      <Popper
        className={clsx(classes.popper, {
          [classes.popperInteractive]: interactive,
          [classes.popperArrow]: arrow,
        })}
        placement={placement}
        anchorEl={childNode}
        open={childNode ? open : false}
        id={childrenProps['aria-describedby']}
        transition
        {...interactiveWrapperListeners}
        {...mergedPopperProps}
      >
        {({ placement: placementInner, TransitionProps: TransitionPropsInner }) => (
          <TransitionComponent
            timeout={theme.transitions.duration.shorter}
            {...TransitionPropsInner}
            {...TransitionProps}
          >
            <div
              className={clsx(
                classes.tooltip,
                {
                  [classes.touch]: ignoreNonTouchEvents.current,
                  [classes.tooltipArrow]: arrow,
                },
                classes[`tooltipPlacement${capitalize(placementInner.split('-')[0])}`],
              )}
            >
              {title}
              {arrow ? <span className={classes.arrow} ref={setArrowRef} /> : null}
            </div>
          </TransitionComponent>
        )}
      </Popper>
    </React.Fragment>
  );
});

Tooltip.propTypes = {
  /**
   * If `true`, adds an arrow to the tooltip.
   */
  arrow: PropTypes.bool,
  /**
   * Tooltip reference element.
   */
  children: elementAcceptingRef.isRequired,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * Do not respond to focus events.
   */
  disableFocusListener: PropTypes.bool,
  /**
   * Do not respond to hover events.
   */
  disableHoverListener: PropTypes.bool,
  /**
   * Do not respond to long press touch events.
   */
  disableTouchListener: PropTypes.bool,
  /**
   * The number of milliseconds to wait before showing the tooltip.
   * This prop won't impact the enter touch delay (`enterTouchDelay`).
   */
  enterDelay: PropTypes.number,
  /**
   * The number of milliseconds to wait before showing the tooltip when one was already recently opened.
   */
  enterNextDelay: PropTypes.number,
  /**
   * The number of milliseconds a user must touch the element before showing the tooltip.
   */
  enterTouchDelay: PropTypes.number,
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * Makes a tooltip interactive, i.e. will not close when the user
   * hovers over the tooltip before the `leaveDelay` is expired.
   */
  interactive: PropTypes.bool,
  /**
   * The number of milliseconds to wait before hiding the tooltip.
   * This prop won't impact the leave touch delay (`leaveTouchDelay`).
   */
  leaveDelay: PropTypes.number,
  /**
   * The number of milliseconds after the user stops touching an element before hiding the tooltip.
   */
  leaveTouchDelay: PropTypes.number,
  /**
   * Callback fired when the component requests to be closed.
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the component requests to be open.
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * If `true`, the tooltip is shown.
   */
  open: PropTypes.bool,
  /**
   * Tooltip placement.
   */
  placement: PropTypes.oneOf([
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
   * Props applied to the [`Popper`](/api/popper/) element.
   */
  PopperProps: PropTypes.object,
  /**
   * Tooltip title. Zero-length titles string are never displayed.
   */
  title: PropTypes.node.isRequired,
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Props applied to the [`Transition`](http://reactcommunity.org/react-transition-group/transition#Transition-props) element.
   */
  TransitionProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiTooltip' })(Tooltip);
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
40:    "test:umd": "node packages/material-ui/test/umd/run.js",
41:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
42:    "test:watch": "yarn test:unit --watch",
43:    "typescript": "lerna run typescript --parallel"
147:    "typescript": "^3.8.2",
148:    "typescript-to-proptypes": "^1.4.0",

~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/Tooltip/Tooltip.test.js; git log --oneline -8 -- packages/material-ui/src/Tooltip/Tooltip.js; cat packages/material-ui/src/utils/focusVisible.js packages/material-ui/src/utils/useIsFocusVisible.js 2>/dev/null
~~~

**Result 2**

~~~
exit code 1, 0.2s
/* eslint-disable jsx-a11y/mouse-events-have-key-events */
import * as React from 'react';
import { assert, expect } from 'chai';
import PropTypes from 'prop-types';
import { spy, useFakeTimers } from 'sinon';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import { act, createClientRender, fireEvent } from 'test/utils/createClientRender';
import describeConformance from '../test-utils/describeConformance';
import Popper from '../Popper';
import Tooltip, { testReset } from './Tooltip';
import Input from '../Input';

function focusVisibleLegacy(wrapper) {
  document.dispatchEvent(new window.Event('keydown'));
  wrapper.simulate('focus');
}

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
  document.dispatchEvent(new window.Event('pointerdown'));
}

describe('<Tooltip />', () => {
  let mount;
  let classes;
  const render = createClientRender({ strict: false });
  let clock;
  const defaultProps = {
    enterDelay: 0,
    children: (
      <button id="testChild" type="submit">
        Hello World
      </button>
    ),
    title: 'Hello World',
  };

  before(() => {
    classes = getClasses(<Tooltip {...defaultProps} />);
  });

  beforeEach(() => {
    testReset();
    clock = useFakeTimers();
    // StrictModeViolation: uses Grow and tests a lot of impl details
    mount = createMount({ strict: undefined });
  });

  afterEach(() => {
    clock.restore();
    mount.cleanUp();
  });

  describeConformance(<Tooltip {...defaultProps} />, () => ({
    classes,
    inheritComponent: 'button',
    mount,
    refInstanceof: window.HTMLButtonElement,
    skip: [
      'componentProp',
      // react-transition-group issue
      'reactTestRenderer',
    ],
  }));

  it('should render the correct structure', () => {
    const wrapper = mount(<Tooltip {...defaultProps} />);
    const children = wrapper.childAt(0);
    assert.strictEqual(children.childAt(1).type(), Popper);
    assert.strictEqual(children.childAt(1).hasClass(classes.popper), true);
  });

  describe('prop: disableHoverListener', () => {
    it('should hide the native title', () => {
      const wrapper = mount(
        <Tooltip {...defaultProps} title="Hello World" disableHoverListener>
          <button type="submit">Hello World</button>
        </Tooltip>,
      );

      const children = wrapper.find('button');
      assert.strictEqual(children.props().title, null);
    });
  });

  describe('prop: title', () => {
    it('should display if the title is present', () => {
      const wrapper = mount(<Tooltip {...defaultProps} open />);
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
    });

    it('should not display if the title is an empty string', () => {
      const wrapper = mount(<Tooltip {...defaultProps} title="" open />);
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
    });

    it('should be passed down to the child as a native title', () => {
      const wrapper = mount(
        <Tooltip {...defaultProps} title="Hello World">
          <button type="submit">Hello World</button>
        </Tooltip>,
      );

      const children = wrapper.find('button');
      assert.strictEqual(children.props().title, 'Hello World');
    });
  });

  describe('prop: placement', () => {
    it('should have top placement', () => {
      const wrapper = mount(<Tooltip {...defaultProps} placement="top" />);
      assert.strictEqual(wrapper.find(Popper).props().placement, 'top');
    });
  });

  it('should respond to external events', () => {
    const wrapper = mount(<Tooltip {...defaultProps} />);
    const children = wrapper.find('#testChild');
    assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
    children.simulate('mouseOver');
    assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
    children.simulate('mouseLeave');
    clock.tick(0);
    wrapper.update();
    assert.strictEqual(wrapper.find(Popper).props().open, false);
  });

  it('should be controllable', () => {
    const handleRequestOpen = spy();
    const handleClose = spy();

    const wrapper = mount(
      <Tooltip {...defaultProps} open onOpen={handleRequestOpen} onClose={handleClose} />,
    );
    const children = wrapper.find('#testChild');
    assert.strictEqual(handleRequestOpen.callCount, 0);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseOver');
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseLeave');
    clock.tick(0);
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 1);
  });

  describe('touch screen', () => {
    it('should not respond to quick events', () => {
      const wrapper = mount(<Tooltip {...defaultProps} />);
      const children = wrapper.find('#testChild');
      children.simulate('touchStart');
      children.simulate('touchEnd');
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
    });

    it('should open on long press', () => {
      const wrapper = mount(<Tooltip {...defaultProps} />);
      const children = wrapper.find('#testChild');
      children.simulate('touchStart');
      clock.tick(1000);
      wrapper.update();
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
      children.simulate('touchEnd');
      children.simulate('blur');
      clock.tick(1500);
      wrapper.update();
      assert.strictEqual(wrapper.find(Popper).props().open, false);
    });
  });

  describe('mount', () => {
    it('should mount without any issue', () => {
      mount(<Tooltip {...defaultProps} open />)
...[5459 characters omitted]...
: interactive', () => {
    it('should keep the overlay open if the popper element is hovered', () => {
      const wrapper = mount(
        <Tooltip {...defaultProps} title="Hello World" interactive leaveDelay={111}>
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );

      const children = wrapper.find('#testChild');
      children.simulate('mouseOver', { type: 'mouseOver' });
      clock.tick(0);
      assert.strictEqual(wrapper.find(Popper).props().open, true);
      const popper = wrapper.find(Popper);
      children.simulate('mouseLeave', { type: 'mouseleave' });
      assert.strictEqual(wrapper.find(Popper).props().open, true);
      popper.simulate('mouseOver', { type: 'mouseover' });
      clock.tick(111);
      assert.strictEqual(wrapper.find(Popper).props().open, true);
    });

    it('should not animate twice', () => {
      const wrapper = mount(
        <Tooltip title="Hello World" interactive enterDelay={500}>
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );

      const children = wrapper.find('#testChild');
      children.simulate('mouseOver', { type: 'mouseOver' });
      clock.tick(500);
      wrapper.update();
      assert.strictEqual(wrapper.find(Popper).props().open, true);
      const popper = wrapper.find(Popper);
      children.simulate('mouseLeave', { type: 'mouseleave' });
      assert.strictEqual(wrapper.find(Popper).props().open, true);
      popper.simulate('mouseOver', { type: 'mouseover' });
      clock.tick(0);
      assert.strictEqual(wrapper.find(Popper).props().open, true);
    });
  });

  describe('prop: PopperProps', () => {
    it('should pass PopperProps to Popper Component', () => {
      const { getByTestId } = render(
        <Tooltip {...defaultProps} open PopperProps={{ 'data-testid': 'popper' }} />,
      );

      expect(getByTestId('popper')).to.be.ok;
    });

    it('should merge popperOptions with arrow modifier', () => {
      const popperRef = React.createRef();
      render(
        <Tooltip
          {...defaultProps}
          open
          arrow
          PopperProps={{
            popperRef,
            popperOptions: {
              modifiers: {
                arrow: {
                  foo: 'bar',
                },
              },
            },
          }}
        />,
      );
      expect(popperRef.current.modifiers.find((x) => x.name === 'arrow').foo).to.equal('bar');
    });
  });

  describe('forward', () => {
    it('should forward props to the child element', () => {
      const wrapper = mount(
        <Tooltip {...defaultProps} className="foo">
          <h1 className="bar">H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().className, 'foo bar');
    });

    it('should respect the props priority', () => {
      const wrapper = mount(
        <Tooltip {...defaultProps} hidden>
          <h1 hidden={false}>H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().hidden, false);
    });
  });

  describe('focus', () => {
    function Test() {
      return (
        <Tooltip enterDelay={0} leaveDelay={0} title="Some information">
          <button id="target" type="button">
            Do something
          </button>
        </Tooltip>
      );
    }

    it('ignores base focus', () => {
      const wrapper = mount(<Test />);
      simulatePointerDevice();

      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);

      wrapper.find('#target').simulate('focus');

      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
    });

    it('opens on focus-visible', () => {
      const wrapper = mount(<Test />);
      simulatePointerDevice();

      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);

      focusVisibleLegacy(wrapper.find('#target'));

      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('should warn when switching between uncontrolled to controlled', () => {
      const wrapper = mount(<Tooltip {...defaultProps} />);

      wrapper.setProps({ open: true });
      assert.include(
        consoleErrorMock.messages()[0],
        'A component is changing an uncontrolled Tooltip to be controlled.',
      );
    });
  });

  it('should use the same popper.js instance between two renders', () => {
    const popperRef = React.createRef();
    const { forceUpdate } = render(
      <Tooltip
        {...defaultProps}
        open
        PopperProps={{
          popperRef,
        }}
      />,
    );
    const firstPopperInstance = popperRef.current;
    forceUpdate();
    expect(firstPopperInstance).to.equal(popperRef.current);
  });
});
27471b456 Bump prettier to 2.0.0 (#20211)
e6dae39ce [Tooltip] Fix useMemo dependency (#19899)
afab3446c [Tooltip] Reduce enterDelay to 100ms (#19898)
a013f2e02 [Popper] Fix deep merge of PopperProps (#19851)
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
670b858d3 [Tooltip] Add enterNextDelay prop (#19766)
80d9d7cc3 [Tooltip] Fix popper.js re-instantiation (#19304)
40da817cf [docs] Improve transition documentation (#19201)
// based on https://github.com/WICG/focus-visible/blob/v4.1.5/src/focus-visible.js
import * as React from 'react';
import * as ReactDOM from 'react-dom';

let hadKeyboardEvent = true;
let hadFocusVisibleRecently = false;
let hadFocusVisibleRecentlyTimeout = null;

const inputTypesWhitelist = {
  text: true,
  search: true,
  url: true,
  tel: true,
  email: true,
  password: true,
  number: true,
  date: true,
  month: true,
  week: true,
  time: true,
  datetime: true,
  'datetime-local': true,
};

/**
 * Computes whether the given element should automatically trigger the
 * `focus-visible` class being added, i.e. whether it should always match
 * `:focus-visible` when focused.
 * @param {Element} node
 * @return {boolean}
 */
function focusTriggersKeyboardModality(node) {
  const { type, tagName } = node;

  if (tagName === 'INPUT' && inputTypesWhitelist[type] && !node.readOnly) {
    return true;
  }

  if (tagName === 'TEXTAREA' && !node.readOnly) {
    return true;
  }

  if (node.isContentEditable) {
    return true;
  }

  return false;
}

/**
 * Keep track of our keyboard modality state with `hadKeyboardEvent`.
 * If the most recent user interaction was via the keyboard;
 * and the key press did not include a meta, alt/option, or control key;
 * then the modality is keyboard. Otherwise, the modality is not keyboard.
 * @param {KeyboardEvent} event
 */
function handleKeyDown(event) {
  if (event.metaKey || event.altKey || event.ctrlKey) {
    return;
  }
  hadKeyboardEvent = true;
}

/**
 * If at any point a user clicks with a pointing device, ensure that we change
 * the modality away from keyboard.
 * This avoids the situation where a user presses a key on an already focused
 * element, and then clicks on a different element, focusing it with a
 * pointing device, while we still think we're in keyboard modality.
 */
function handlePointerDown() {
  hadKeyboardEvent = false;
}

function handleVisibilityChange() {
  if (this.visibilityState === 'hidden') {
    // If the tab becomes active again, the browser will handle calling focus
    // on the element (Safari actually calls it twice).
    // If this tab change caused a blur on an element with focus-visible,
    // re-apply the class when the user switches back to the tab.
    if (hadFocusVisibleRecently) {
      hadKeyboardEvent = true;
    }
  }
}

function prepare(doc) {
  doc.addEventListener('keydown', handleKeyDown, true);
  doc.addEventListener('mousedown', handlePointerDown, true);
  doc.addEventListener('pointerdown', handlePointerDown, true);
  doc.addEventListener('touchstart', handlePointerDown, true);
  doc.addEventListener('visibilitychange', handleVisibilityChange, true);
}

export function teardown(doc) {
  doc.removeEventListener('keydown', handleKeyDown, true);
  doc.removeEventListener('mousedown', handlePointerDown, true);
  doc.removeEventListener('pointerdown', handlePointerDown, true);
  doc.removeEventListener('touchstart', handlePointerDown, true);
  doc.removeEventListener('visibilitychange', handleVisibilityChange, true);
}

function isFocusVisible(event) {
  const { target } = event;
  try {
    return target.matches(':focus-visible');
  } catch (error) {
    // browsers not implementing :focus-visible will throw a SyntaxError
    // we use our own heuristic for those browsers
    // rethrow might be better if it's not the expected error but do we really
    // want to crash if focus-visible malfunctioned?
  }

  // no need for validFocusTarget check. the user does that by attaching it to
  // focusable events only
  return hadKeyboardEvent || focusTriggersKeyboardModality(target);
}

/**
 * Should be called if a blur event is fired on a focus-visible element
 */
function handleBlurVisible() {
  // To detect a tab/window switch, we look for a blur event followed
  // rapidly by a visibility change.
  // If we don't see a visibility change within 100ms, it's probably a
  // regular focus change.
  hadFocusVisibleRecently = true;
  window.clearTimeout(hadFocusVisibleRecentlyTimeout);
  hadFocusVisibleRecentlyTimeout = window.setTimeout(() => {
    hadFocusVisibleRecently = false;
  }, 100);
}

export function useIsFocusVisible() {
  const ref = React.useCallback((instance) => {
    const node = ReactDOM.findDOMNode(instance);
    if (node != null) {
      prepare(node.ownerDocument);
    }
  }, []);

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useDebugValue(isFocusVisible);
  }

  return { isFocusVisible, onBlurVisible: handleBlurVisible, ref };
}

~~~

#### 3. bash

~~~
cd /testbed && cat packages/material-ui/src/TextField/TextField.js | sed -n 60,240p; sed -n 170,480p packages/material-ui/src/InputBase/InputBase.js; grep -rn "childNode\|children.props.on\|childrenProps" packages/*/src --include=*.js | grep -v test | head -40
~~~

**Result 3**

~~~
exit code 0, 0.2s
    autoFocus = false,
    children,
    classes,
    className,
    color = 'primary',
    defaultValue,
    disabled = false,
    error = false,
    FormHelperTextProps,
    fullWidth = false,
    helperText,
    hiddenLabel,
    id,
    InputLabelProps,
    inputProps,
    InputProps,
    inputRef,
    label,
    multiline = false,
    name,
    onBlur,
    onChange,
    onFocus,
    placeholder,
    required = false,
    rows,
    rowsMax,
    select = false,
    SelectProps,
    type,
    value,
    variant = 'standard',
    ...other
  } = props;

  if (process.env.NODE_ENV !== 'production') {
    if (select && !children) {
      console.error(
        'Material-UI: `children` must be passed when using the `TextField` component with `select`.',
      );
    }
  }

  const InputMore = {};

  if (variant === 'outlined') {
    if (InputLabelProps && typeof InputLabelProps.shrink !== 'undefined') {
      InputMore.notched = InputLabelProps.shrink;
    }
    if (label) {
      InputMore.label = (
        <React.Fragment>
          {label}
          {required && '\u00a0*'}
        </React.Fragment>
      );
    }
  }
  if (select) {
    // unset defaults from textbox inputs
    if (!SelectProps || !SelectProps.native) {
      InputMore.id = undefined;
    }
    InputMore['aria-describedby'] = undefined;
  }

  const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
  const inputLabelId = label && id ? `${id}-label` : undefined;
  const InputComponent = variantComponent[variant];
  const InputElement = (
    <InputComponent
      aria-describedby={helperTextId}
      autoComplete={autoComplete}
      autoFocus={autoFocus}
      defaultValue={defaultValue}
      fullWidth={fullWidth}
      multiline={multiline}
      name={name}
      rows={rows}
      rowsMax={rowsMax}
      type={type}
      value={value}
      id={id}
      inputRef={inputRef}
      onBlur={onBlur}
      onChange={onChange}
      onFocus={onFocus}
      placeholder={placeholder}
      inputProps={inputProps}
      {...InputMore}
      {...InputProps}
    />
  );

  return (
    <FormControl
      className={clsx(classes.root, className)}
      disabled={disabled}
      error={error}
      fullWidth={fullWidth}
      hiddenLabel={hiddenLabel}
      ref={ref}
      required={required}
      color={color}
      variant={variant}
      {...other}
    >
      {label && (
        <InputLabel htmlFor={id} id={inputLabelId} {...InputLabelProps}>
          {label}
        </InputLabel>
      )}
      {select ? (
        <Select
          aria-describedby={helperTextId}
          id={id}
          labelId={inputLabelId}
          value={value}
          input={InputElement}
          {...SelectProps}
        >
          {children}
        </Select>
      ) : (
        InputElement
      )}
      {helperText && (
        <FormHelperText id={helperTextId} {...FormHelperTextProps}>
          {helperText}
        </FormHelperText>
      )}
    </FormControl>
  );
});

TextField.propTypes = {
  /**
   * This prop helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it [following the specification](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill).
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the `input` element will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * @ignore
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
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['primary', 'secondary']),
  /**
   * The default value of the `input` element.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the `input` element will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label will be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * Props applied to the [`FormHelperText`](/api/form-helper-text/) element.
   */
  FormHelperTextProps: PropTypes.object,
  /**
   * If `true`, the input will take up the full width of its container.
    className,
    color,
    defaultValue,
    disabled,
    endAdornment,
    error,
    fullWidth = false,
    id,
    inputComponent = 'input',
    inputProps: inputPropsProp = {},
    inputRef: inputRefProp,
    margin,
    multiline = false,
    name,
    onBlur,
    onChange,
    onClick,
    onFocus,
    onKeyDown,
    onKeyUp,
    placeholder,
    readOnly,
    renderSuffix,
    rows,
    rowsMax,
    rowsMin,
    startAdornment,
    type = 'text',
    value: valueProp,
    ...other
  } = props;

  const value = inputPropsProp.value != null ? inputPropsProp.value : valueProp;
  const { current: isControlled } = React.useRef(value != null);

  const inputRef = React.useRef();
  const handleInputRefWarning = React.useCallback((instance) => {
    if (process.env.NODE_ENV !== 'production') {
      if (instance && !(instance instanceof HTMLInputElement) && !instance.focus) {
        console.error(
          [
            'Material-UI: you have provided a `inputComponent` to the input component',
            'that does not correctly handle the `inputRef` prop.',
            'Make sure the `inputRef` prop is called with a HTMLInputElement.',
          ].join('\n'),
        );
      }
    }
  }, []);
  const handleInputPropsRefProp = useForkRef(inputPropsProp.ref, handleInputRefWarning);
  const handleInputRefProp = useForkRef(inputRefProp, handleInputPropsRefProp);
  const handleInputRef = useForkRef(inputRef, handleInputRefProp);

  const [focused, setFocused] = React.useState(false);
  const muiFormControl = useFormControl();

  if (process.env.NODE_ENV !== 'production') {

...[373 characters omitted]...
lled'],
  });
  fcs.focused = muiFormControl ? muiFormControl.focused : focused;

  // The blur won't fire when the disabled state is set on a focused input.
  // We need to book keep the focused state manually.
  React.useEffect(() => {
    if (!muiFormControl && disabled && focused) {
      setFocused(false);
      if (onBlur) {
        onBlur();
      }
    }
  }, [muiFormControl, disabled, focused, onBlur]);

  const onFilled = muiFormControl && muiFormControl.onFilled;
  const onEmpty = muiFormControl && muiFormControl.onEmpty;

  const checkDirty = React.useCallback(
    (obj) => {
      if (isFilled(obj)) {
        if (onFilled) {
          onFilled();
        }
      } else if (onEmpty) {
        onEmpty();
      }
    },
    [onFilled, onEmpty],
  );

  useEnhancedEffect(() => {
    if (isControlled) {
      checkDirty({ value });
    }
  }, [value, checkDirty, isControlled]);

  const handleFocus = (event) => {
    // Fix a bug with IE 11 where the focus/blur events are triggered
    // while the input is disabled.
    if (fcs.disabled) {
      event.stopPropagation();
      return;
    }

    if (onFocus) {
      onFocus(event);
    }
    if (inputPropsProp.onFocus) {
      inputPropsProp.onFocus(event);
    }

    if (muiFormControl && muiFormControl.onFocus) {
      muiFormControl.onFocus(event);
    } else {
      setFocused(true);
    }
  };

  const handleBlur = (event) => {
    if (onBlur) {
      onBlur(event);
    }
    if (inputPropsProp.onBlur) {
      inputPropsProp.onBlur(event);
    }

    if (muiFormControl && muiFormControl.onBlur) {
      muiFormControl.onBlur(event);
    } else {
      setFocused(false);
    }
  };

  const handleChange = (event, ...args) => {
    if (!isControlled) {
      const element = event.target || inputRef.current;
      if (element == null) {
        throw new TypeError(
          'Material-UI: Expected valid input target. ' +
            'Did you use a custom `inputComponent` and forget to forward refs? ' +
            'See https://material-ui.com/r/input-component-ref-interface for more info.',
        );
      }

      checkDirty({
        value: element.value,
      });
    }

    if (inputPropsProp.onChange) {
      inputPropsProp.onChange(event, ...args);
    }

    // Perform in the willUpdate
    if (onChange) {
      onChange(event, ...args);
    }
  };

  // Check the input state on mount, in case it was filled by the user
  // or auto filled by the browser before the hydration (for SSR).
  React.useEffect(() => {
    checkDirty(inputRef.current);
  }, []); // eslint-disable-line react-hooks/exhaustive-deps

  const handleClick = (event) => {
    if (inputRef.current && event.currentTarget === event.target) {
      inputRef.current.focus();
    }

    if (onClick) {
      onClick(event);
    }
  };

  let InputComponent = inputComponent;
  let inputProps = {
    ...inputPropsProp,
    ref: handleInputRef,
  };

  if (typeof InputComponent !== 'string') {
    inputProps = {
      // Rename ref to inputRef as we don't know the
      // provided `inputComponent` structure.
      inputRef: handleInputRef,
      type,
      ...inputProps,
      ref: null,
    };
  } else if (multiline) {
    if (rows && !rowsMax && !rowsMin) {
      InputComponent = 'textarea';
    } else {
      inputProps = {
        rows,
        rowsMax,
        ...inputProps,
      };
      InputComponent = TextareaAutosize;
    }
  } else {
    inputProps = {
      type,
      ...inputProps,
    };
  }

  const handleAutoFill = (event) => {
    // Provide a fake value as Chrome might not let you access it for security reasons.
    checkDirty(event.animationName === 'mui-auto-fill-cancel' ? inputRef.current : { value: 'x' });
  };

  React.useEffect(() => {
    if (muiFormControl) {
      muiFormControl.setAdornedStart(Boolean(startAdornment));
    }
  }, [muiFormControl, startAdornment]);

  return (
    <div
      className={clsx(
        classes.root,
        classes[`color${capitalize(fcs.color || 'primary')}`],
        {
          [classes.disabled]: fcs.disabled,
          [classes.error]: fcs.error,
          [classes.fullWidth]: fullWidth,
          [classes.focused]: fcs.focused,
          [classes.formControl]: muiFormControl,
          [classes.marginDense]: fcs.margin === 'dense',
          [classes.multiline]: multiline,
          [classes.adornedStart]: startAdornment,
          [classes.adornedEnd]: endAdornment,
        },
        className,
      )}
      onClick={handleClick}
      ref={ref}
      {...other}
    >
      {startAdornment}
      <FormControlContext.Provider value={null}>
        <InputComponent
          aria-invalid={fcs.error}
          aria-describedby={ariaDescribedby}
          autoComplete={autoComplete}
          autoFocus={autoFocus}
          defaultValue={defaultValue}
          disabled={fcs.disabled}
          id={id}
          onAnimationStart={handleAutoFill}
          name={name}
          placeholder={placeholder}
          readOnly={readOnly}
          required={fcs.required}
          rows={rows}
          value={value}
          onKeyDown={onKeyDown}
          onKeyUp={onKeyUp}
          {...inputProps}
          className={clsx(
            classes.input,
            {
              [classes.disabled]: fcs.disabled,
              [classes.inputTypeSearch]: type === 'search',
              [classes.inputMultiline]: multiline,
              [classes.inputMarginDense]: fcs.margin === 'dense',
              [classes.inputHiddenLabel]: fcs.hiddenLabel,
              [classes.inputAdornedStart]: startAdornment,
              [classes.inputAdornedEnd]: endAdornment,
            },
            inputPropsProp.className,
          )}
          onBlur={handleBlur}
          onChange={handleChange}
          onFocus={handleFocus}
        />
      </FormControlContext.Provider>
      {endAdornment}
      {renderSuffix
        ? renderSuffix({
            ...fcs,
            startAdornment,
          })
        : null}
    </div>
  );
});

InputBase.propTypes = {
  /**
   * @ignore
   */
  'aria-describedby': PropTypes.string,
  /**
   * This prop helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it [following the specification](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill).
   */
packages/material-ui/src/Tooltip/Tooltip.js:205:  const [childNode, setChildNode] = React.useState();
packages/material-ui/src/Tooltip/Tooltip.js:228:        childNode &&
packages/material-ui/src/Tooltip/Tooltip.js:229:        childNode.disabled &&
packages/material-ui/src/Tooltip/Tooltip.js:232:        childNode.tagName.toLowerCase() === 'button'
packages/material-ui/src/Tooltip/Tooltip.js:244:    }, [title, childNode, isControlled]);
packages/material-ui/src/Tooltip/Tooltip.js:284:    const childrenProps = children.props;
packages/material-ui/src/Tooltip/Tooltip.js:288:      childrenProps.onMouseOver &&
packages/material-ui/src/Tooltip/Tooltip.js:289:      event.currentTarget === childNode
packages/material-ui/src/Tooltip/Tooltip.js:291:      childrenProps.onMouseOver(event);
packages/material-ui/src/Tooltip/Tooltip.js:301:    if (childNode) {
packages/material-ui/src/Tooltip/Tooltip.js:302:      childNode.removeAttribute('title');
packages/material-ui/src/Tooltip/Tooltip.js:333:    if (!childNode) {
packages/material-ui/src/Tooltip/Tooltip.js:342:    const childrenProps = children.props;
packages/material-ui/src/Tooltip/Tooltip.js:343:    if (childrenProps.onFocus && event.currentTarget === childNode) {
packages/material-ui/src/Tooltip/Tooltip.js:344:      childrenProps.onFocus(event);
packages/material-ui/src/Tooltip/Tooltip.js:366:    const childrenProps = children.props;
packages/material-ui/src/Tooltip/Tooltip.js:369:      if (childrenProps.onBlur && event.currentTarget === childNode) {
packages/material-ui/src/Tooltip/Tooltip.js:370:        childrenProps.onBlur(event);
packages/material-ui/src/Tooltip/Tooltip.js:377:      childrenProps.onMouseLeave &&
packages/material-ui/src/Tooltip/Tooltip.js:378:      event.currentTarget === childNode
packages/material-ui/src/Tooltip/Tooltip.js:380:      childrenProps.onMouseLeave(event);
packages/material-ui/src/Tooltip/Tooltip.js:393:    const childrenProps = children.props;
packages/material-ui/src/Tooltip/Tooltip.js:395:    if (childrenProps.onTouchStart) {
packages/material-ui/src/Tooltip/Tooltip.js:396:      childrenProps.onTouchStart(event);
packages/material-ui/src/Tooltip/Tooltip.js:409:    if (children.props.onTouchEnd) {
packages/material-ui/src/Tooltip/Tooltip.js:410:      children.props.onTouchEnd(event);
packages/material-ui/src/Tooltip/Tooltip.js:444:  const childrenProps = {
packages/material-ui/src/Tooltip/Tooltip.js:453:    childrenProps.onTouchStart = handleTouchStart;
packages/material-ui/src/Tooltip/Tooltip.js:454:    childrenProps.onTouchEnd = handleTouchEnd;
packages/material-ui/src/Tooltip/Tooltip.js:458:    childrenProps.onMouseOver = handleEnter;
packages/material-ui/src/Tooltip/Tooltip.js:459:    childrenProps.onMouseLeave = handleLeave;
packages/material-ui/src/Tooltip/Tooltip.js:463:    childrenProps.onFocus = handleFocus;
packages/material-ui/src/Tooltip/Tooltip.js:464:    childrenProps.onBlur = handleLeave;
packages/material-ui/src/Tooltip/Tooltip.js:469:        onMouseOver: childrenProps.onMouseOver,
packages/material-ui/src/Tooltip/Tooltip.js:470:        onMouseLeave: childrenProps.onMouseLeave,
packages/material-ui/src/Tooltip/Tooltip.js:471:        onFocus: childrenProps.onFocus,
packages/material-ui/src/Tooltip/Tooltip.js:472:        onBlur: childrenProps.onBlur,
packages/material-ui/src/Tooltip/Tooltip.js:505:      {React.cloneElement(children, { ref: handleRef, ...childrenProps })}
packages/material-ui/src/Tooltip/Tooltip.js:512:        anchorEl={childNode}
packages/material-ui/src/Tooltip/Tooltip.js:513:        open={childNode ? open : false}

~~~

#### 4. bash

~~~
cd /testbed && sed -n 198,425p packages/material-ui/src/Tooltip/Tooltip.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
    title,
    TransitionComponent = Grow,
    TransitionProps,
    ...other
  } = props;
  const theme = useTheme();

  const [childNode, setChildNode] = React.useState();
  const [arrowRef, setArrowRef] = React.useState(null);
  const ignoreNonTouchEvents = React.useRef(false);

  const closeTimer = React.useRef();
  const enterTimer = React.useRef();
  const leaveTimer = React.useRef();
  const touchTimer = React.useRef();

  const [openState, setOpenState] = useControlled({
    controlled: openProp,
    default: false,
    name: 'Tooltip',
  });
  let open = openState;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    const { current: isControlled } = React.useRef(openProp !== undefined);

    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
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
            'Add a simple wrapper element, such as a `span`.',
          ].join('\n'),
        );
      }
    }, [title, childNode, isControlled]);
  }

  const [defaultId, setDefaultId] = React.useState();
  const id = idProp || defaultId;
  React.useEffect(() => {
    if (!open || defaultId) {
      return;
    }

    // Fallback to this default id when possible.
    // Use the random value for client-side rendering only.
    // We can't use it server-side.
    setDefaultId(`mui-tooltip-${Math.round(Math.random() * 1e5)}`);
  }, [open, defaultId]);

  React.useEffect(() => {
    return () => {
      clearTimeout(closeTimer.current);
      clearTimeout(enterTimer.current);
      clearTimeout(leaveTimer.current);
      clearTimeout(touchTimer.current);
    };
  }, []);

  const handleOpen = (event) => {
    clearTimeout(hystersisTimer);
    hystersisOpen = true;

    // The mouseover event will trigger for every nested element in the tooltip.
    // We can skip rerendering when the tooltip is already open.
    // We are using the mouseover event instead of the mouseenter event to fix a hide/show issue.
    setOpenState(true);

    if (onOpen) {
      onOpen(event);
    }
  };

  const handleEnter = (event) => {
    const childrenProps = children.props;

    if (
      event.type === 'mouseover' &&
      childrenProps.onMouseOver &&
      event.currentTarget === childNode
    ) {
      childrenProps.onMouseOver(event);
    }

    if (ignoreNonTouchEvents.current && event.type !== 'touchstart') {
      return;
    }

    // Remove the title ahead of time.
    // We don't want to wait for the next render commit.
    // We would risk displaying two tooltips at the same time (native + this one).
    if (childNode) {
      childNode.removeAttribute('title');
    }

    clearTimeout(enterTimer.current);
    clearTimeout(leaveTimer.current);
    if (enterDelay || (hystersisOpen && enterNextDelay)) {
      event.persist();
      enterTimer.current = setTimeout(
        () => {
          handleOpen(event);
        },
        hystersisOpen ? enterNextDelay : enterDelay,
      );
    } else {
      handleOpen(event);
    }
  };

  const { isFocusVisible, onBlurVisible, ref: focusVisibleRef } = useIsFocusVisible();
  const [childIsFocusVisible, setChildIsFocusVisible] = React.useState(false);
  const handleBlur = () => {
    if (childIsFocusVisible) {
      setChildIsFocusVisible(false);
      onBlurVisible();
    }
  };

  const handleFocus = (event) => {
    // Workaround for https://github.com/facebook/react/issues/7769
    // The autoFocus of React might trigger the event before the componentDidMount.
    // We need to account for this eventuality.
    if (!childNode) {
      setChildNode(event.currentTarget);
    }

    if (isFocusVisible(event)) {
      setChildIsFocusVisible(true);
      handleEnter(event);
    }

    const childrenProps = children.props;
    if (childrenProps.onFocus && event.currentTarget === childNode) {
      childrenProps.onFocus(event);
    }
  };

  const handleClose = (event) => {
    clearTimeout(hystersisTimer);
    hystersisTimer = setTimeout(() => {
      hystersisOpen = false;
    }, 800 + leaveDelay);
    setOpenState(false);

    if (onClose) {
      onClose(event);
    }

    clearTimeout(closeTimer.current);
    closeTimer.current = setTimeout(() => {
      ignoreNonTouchEvents.current = false;
    }, theme.transitions.duration.shortest);
  };

  const handleLeave = (event) => {
    const childrenProps = children.props;

    if (event.type === 'blur') {
      if (childrenProps.onBlur && event.currentTarget === childNode) {
        childrenProps.onBlur(event);
      }
      handleBlur(event);
    }

    if (
      event.type === 'mouseleave' &&
      childrenProps.onMouseLeave &&
      event.currentTarget === childNode
    ) {
      childrenProps.onMouseLeave(event);
    }

    clearTimeout(enterTimer.current);
    clearTimeout(leaveTimer.current);
    event.persist();
    leaveTimer.current = setTimeout(() => {
      handleClose(event);
    }, leaveDelay);
  };

  const handleTouchStart = (event) => {
    ignoreNonTouchEvents.current = true;
    const childrenProps = children.props;

    if (childrenProps.onTouchStart) {
      childrenProps.onTouchStart(event);
    }

    clearTimeout(leaveTimer.current);
    clearTimeout(closeTimer.current);
    clearTimeout(touchTimer.current);
    event.persist();
    touchTimer.current = setTimeout(() => {
      handleEnter(event);
    }, enterTouchDelay);
  };

  const handleTouchEnd = (event) => {
    if (children.props.onTouchEnd) {
      children.props.onTouchEnd(event);
    }

    clearTimeout(touchTimer.current);
    clearTimeout(leaveTimer.current);
    event.persist();
    leaveTimer.current = setTimeout(() => {
      handleClose(event);
    }, leaveTouchDelay);
  };

  const handleUseRef = useForkRef(setChildNode, ref);
  const handleFocusRef = useForkRef(focusVisibleRef, handleUseRef);
  // can be removed once we drop support for non ref forwarding class components
  const handleOwnRef = React.useCallback(
    (instance) => {

~~~

#### 5. bash

~~~
cd /testbed && sed -n 170,345p packages/material-ui/src/Tooltip/Tooltip.test.js; git show c98b9c47c --stat | cat; git show c98b9c47c -- packages/material-ui/src/Tooltip | head -300; cat test/utils/createClientRender.js | tail -120
~~~

**Result 5**

~~~
exit code 0, 0.3s
      clock.tick(1000);
      wrapper.update();
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
      children.simulate('touchEnd');
      children.simulate('blur');
      clock.tick(1500);
      wrapper.update();
      assert.strictEqual(wrapper.find(Popper).props().open, false);
    });
  });

  describe('mount', () => {
    it('should mount without any issue', () => {
      mount(<Tooltip {...defaultProps} open />);
    });

    it('should handle autoFocus + onFocus forwarding', () => {
      const AutoFocus = (props) => (
        <div>
          {props.open ? (
            <Tooltip {...defaultProps} title="Title">
              <Input value="value" autoFocus />
            </Tooltip>
          ) : null}
        </div>
      );
      AutoFocus.propTypes = {
        open: PropTypes.bool,
      };

      const wrapper = mount(<AutoFocus />);
      wrapper.setProps({ open: true });
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
      clock.tick(0);
      wrapper.update();
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
    });
  });

  describe('prop: delay', () => {
    it('should take the enterDelay into account', () => {
      const wrapper = mount(<Tooltip {...defaultProps} enterDelay={111} />);
      simulatePointerDevice();
      const children = wrapper.find('#testChild');
      focusVisibleLegacy(children);
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), false);
      clock.tick(111);
      wrapper.update();
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
    });

    it('should use hysteresis with the enterDelay', () => {
      const { container } = render(
        <Tooltip
          {...defaultProps}
          enterDelay={111}
          enterNextDelay={30}
          leaveDelay={5}
          TransitionProps={{ timeout: 6 }}
        />,
      );
      const children = container.querySelector('#testChild');
      focusVisible(children);
      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(0);
      clock.tick(111);
      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(1);
      document.activeElement.blur();
      clock.tick(5);
      clock.tick(6);
      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(0);

      focusVisible(children);
      // Bypass `enterDelay` wait, use `enterNextDelay`.
      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(0);
      clock.tick(30);
      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(1);
    });

    it('should take the leaveDelay into account', () => {
      const childRef = React.createRef();
      const wrapper = mount(
        <Tooltip leaveDelay={111} enterDelay={0} title="tooltip">
          <span id="testChild" ref={childRef} />
        </Tooltip>,
      );
      simulatePointerDevice();
      const children = wrapper.find('#testChild');
      focusVisibleLegacy(children);
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
      children.simulate('blur');
      assert.strictEqual(wrapper.find('[role="tooltip"]').exists(), true);
      clock.tick(111);
      wrapper.update();
      assert.strictEqual(wrapper.find(Popper).props().open, false);
    });
  });

  describe('prop: overrides', () => {
    [
      'onTouchStart',
      'onTouchEnd',
      'onMouseEnter',
      'onMouseOver',
      'onMouseLeave',
      'onFocus',
      'onBlur',
    ].forEach((name) => {
      it(`should be transparent for the ${name} event`, () => {
        const handler = spy();
        const wrapper = mount(
          <Tooltip {...defaultProps} title="Hello World">
            <button id="testChild" type="submit" {...{ [name]: handler }}>
              Hello World
            </button>
          </Tooltip>,
        );
        const children = wrapper.find('#testChild');
        const type = name.slice(2).toLowerCase();
        children.simulate(type);
        clock.tick(0);
        assert.strictEqual(handler.callCount, 1);
      });
    });

    it('should ignore event from the tooltip', () => {
      const handleMouseOver = spy();
      const { getByRole } = render(
        <Tooltip {...defaultProps} open interactive>
          <button type="submit" onMouseOver={handleMouseOver}>
            Hello World
          </button>
        </Tooltip>,
      );
      fireEvent.mouseOver(getByRole('tooltip'));
      expect(handleMouseOver.callCount).to.equal(0);
    });
  });

  describe('disabled button warning', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('should not raise a warning if title is empty', () => {
      mount(
        <Tooltip title="">
          <button type="submit" disabled>
            Hello World
          </button>
        </Tooltip>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 0, 'should not call console.error');
    });

    it('should raise a warning when we are uncontrolled and can not listen to events', () => {
      mount(
        <Tooltip title="Hello World">
          <button type="submit" disabled>
            Hello World
          </button>
        </Tooltip>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 1, 'should call console.error');
      assert.match(
        consoleErrorMock.messages()[0],
        /Material-UI: you are providing a disabled `button` child to the Tooltip component/,
      );
    });

    it('should not raise a warning when we are controlled', () => {
      mount(
        <Tooltip title="Hello World" open>
commit c98b9c47c5df2c94a72d5ce2b5169c1c53a1d842
Author: [author removed]
Date:   Thu Dec 5 05:00:26 2019 -0500

    [Tooltip] Fix onMouseOver event leak (#18687)

 packages/material-ui/src/Tooltip/Tooltip.js      | 16 ++++++++++++----
 packages/material-ui/src/Tooltip/Tooltip.test.js | 24 +++++++++++++++++++-----
 2 files changed, 31 insertions(+), 9 deletions(-)
commit c98b9c47c5df2c94a72d5ce2b5169c1c53a1d842
Author: [author removed]
Date:   Thu Dec 5 05:00:26 2019 -0500

    [Tooltip] Fix onMouseOver event leak (#18687)

diff --git a/packages/material-ui/src/Tooltip/Tooltip.js b/packages/material-ui/src/Tooltip/Tooltip.js
index 5cbf56f44..1246561c5 100644
--- a/packages/material-ui/src/Tooltip/Tooltip.js
+++ b/packages/material-ui/src/Tooltip/Tooltip.js
@@ -280,7 +280,11 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
   const handleEnter = event => {
     const childrenProps = children.props;

-    if (event.type === 'mouseover' && childrenProps.onMouseOver) {
+    if (
+      event.type === 'mouseover' &&
+      childrenProps.onMouseOver &&
+      event.currentTarget === childNode
+    ) {
       childrenProps.onMouseOver(event);
     }

@@ -330,7 +334,7 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     }

     const childrenProps = children.props;
-    if (childrenProps.onFocus) {
+    if (childrenProps.onFocus && event.currentTarget === childNode) {
       childrenProps.onFocus(event);
     }
   };
@@ -360,13 +364,17 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     const childrenProps = children.props;

     if (event.type === 'blur') {
-      if (childrenProps.onBlur) {
+      if (childrenProps.onBlur && event.currentTarget === childNode) {
         childrenProps.onBlur(event);
       }
       handleBlur(event);
     }

-    if (event.type === 'mouseleave' && childrenProps.onMouseLeave) {
+    if (
+      event.type === 'mouseleave' &&
+      childrenProps.onMouseLeave &&
+      event.currentTarget === childNode
+    ) {
       childrenProps.onMouseLeave(event);
     }

diff --git a/packages/material-ui/src/Tooltip/Tooltip.test.js b/packages/material-ui/src/Tooltip/Tooltip.test.js
index 870e1ac9d..502b22568 100644
--- a/packages/material-ui/src/Tooltip/Tooltip.test.js
+++ b/packages/material-ui/src/Tooltip/Tooltip.test.js
@@ -1,5 +1,6 @@
+/* eslint-disable jsx-a11y/mouse-events-have-key-events */
 import React from 'react';
-import { assert } from 'chai';
+import { assert, expect } from 'chai';
 import PropTypes from 'prop-types';
 import { spy, useFakeTimers } from 'sinon';
 import consoleErrorMock from 'test/utils/consoleErrorMock';
@@ -227,17 +228,17 @@ describe('<Tooltip />', () => {
       );
       const children = container.querySelector('#testChild');
       focusVisible(children);
-      assert.strictEqual(document.body.querySelectorAll('[role="tooltip"]').length, 0);
+      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(0);
       clock.tick(111);
-      assert.strictEqual(document.body.querySelectorAll('[role="tooltip"]').length, 1);
+      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(1);
       document.activeElement.blur();
       clock.tick(5);
       clock.tick(6);
-      assert.strictEqual(document.body.querySelectorAll('[role="tooltip"]').length, 0);
+      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(0);

       focusVisible(children);
       // Bypass `enterDelay` wait, instant display.
-      assert.strictEqual(document.body.querySelectorAll('[role="tooltip"]').length, 1);
+      expect(document.body.querySelectorAll('[role="tooltip"]').length).to.equal(1);
     });

     it('should take the leaveDelay into account', () => {
@@ -285,6 +286,19 @@ describe('<Tooltip />', () => {
         assert.strictEqual(handler.callCount, 1);
       });
     });
+
+    it('should ignore event from the tooltip', () => {
+      const handleMouseOver = spy();
+      const { getByRole } = render(
+        <Tooltip {...defaultProps} open interactive>
+          <button type="submit" onMouseOver={handleMouseOver}>
+            Hello World
+          </button>
+        </Tooltip>,
+      );
+      fireEvent.mouseOver(getByRole('tooltip'));
+      expect(handleMouseOver.callCount).to.equal(0);
+    });
   });

   describe('disabled button warning', () => {
  fireEvent as rtlFireEvent,
  queries,
  render as testingLibraryRender,
} from '@testing-library/react/pure';

// holes are *All* selectors which aren't necessary for id selectors
const [queryDescriptionOf, , getDescriptionOf, , findDescriptionOf] = buildQueries(
  function queryAllDescriptionsOf(container, element) {
    return container.querySelectorAll(`#${element.getAttribute('aria-describedby')}`);
  },
  function getMultipleError() {
    return `Found multiple descriptions. An element should be described by a unique element.`;
  },
  function getMissingError() {
    return `Found no describing element.`;
  },
);

const customQueries = { queryDescriptionOf, getDescriptionOf, findDescriptionOf };

/**
 *
 * @param {React.ReactElement} element
 * @param {object} [options]
 * @param {boolean} [options.baseElement] - https://testing-library.com/docs/react-testing-library/api#baseelement-1
 * @param {boolean} [options.disableUnnmount] - if true does not cleanup before mount
 * @param {boolean} [options.strict] - wrap in React.StrictMode?
 * @returns {import('@testing-library/react').RenderResult<typeof queries & typeof customQueries> & { setProps(props: object): void}}
 * TODO: type return RenderResult in setProps
 */
function clientRender(element, options = {}) {
  const { baseElement, strict = true, wrapper: InnerWrapper = React.Fragment } = options;

  const Mode = strict ? React.StrictMode : React.Fragment;
  function Wrapper({ children }) {
    return (
      <Mode>
        <InnerWrapper>{children}</InnerWrapper>
      </Mode>
    );
  }
  Wrapper.propTypes = { children: PropTypes.node };

  const result = testingLibraryRender(element, {
    baseElement,
    queries: { ...queries, ...customQueries },
    wrapper: Wrapper,
  });

  /**
   * convenience helper. Better than repeating all props.
   */
  result.setProps = function setProps(props) {
    result.rerender(React.cloneElement(element, props));
    return result;
  };

  result.forceUpdate = function forceUpdate() {
    result.rerender(
      React.cloneElement(element, {
        'data-force-update': String(Math.random()),
      }),
    );
    return result;
  };

  return result;
}

export function createClientRender(globalOptions = {}) {
  const { strict: globalStrict } = globalOptions;

  afterEach(async () => {
    // If this issues an act() warning you probably didn't
    // wait for an async event in your test (or didn't wrap it in act() at all).
    // please wait for every update in your test and make appropriate assertions
    await cleanup();
  });

  return function configuredClientRender(element, options = {}) {
    const { strict = globalStrict, ...localOptions } = options;

    return clientRender(element, { ...localOptions, strict });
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

export * from '@testing-library/react/pure';
export { act, cleanup, fireEvent };

export function render() {
  throw new Error(
    "Don't use `render` directly. Instead use the return value from `createClientRender`",
  );
}

~~~

**Solver note**

~~~
Tooltip's event forwarding checks `currentTarget` against the child node, which `TextField`'s inner input doesn't match, so focus and hover events get dropped. I'm writing the failing tests first.


~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "      fireEvent.mouseOver(getByRole('tooltip'));\n      expect(handleMouseOver.callCount).to.equal(0);\n    });\n  });\n",
 "new": "      fireEvent.mouseOver(getByRole('tooltip'));\n      expect(handleMouseOver.callCount).to.equal(0);\n    });\n\n    it('should ignore every event from an interactive tooltip', () => {\n      const handlers = {\n        onMouseOver: spy(),\n        onMouseLeave: spy(),\n        onFocus: spy(),\n        onBlur: spy(),\n      };\n      const { getByTestId } = render(\n        <Tooltip\n          {...defaultProps}\n          open\n          interactive\n          title={<input data-testid=\"inside\" />}\n          PopperProps={{ 'data-testid': 'popper' }}\n        >\n          <button type=\"submit\" {...handlers}>\n            Hello World\n          </button>\n        </Tooltip>,\n      );\n      const inside = getByTestId('inside');\n      fireEvent.mouseOver(inside);\n      fireEvent.mouseLeave(getByTestId('popper'));\n      act(() => {\n        inside.focus();\n        inside.blur();\n      });\n      Object.keys(handlers).forEach((name) => {\n        expect(handlers[name].callCount, name).to.equal(0);\n      });\n    });\n\n    it('should ignore event from the tooltip when the listeners are disabled', () => {\n      const handleMouseOver = spy();\n      const handleFocus = spy();\n      const { getByTestId } = render(\n        <Tooltip\n          {...defaultProps}\n          open\n          interactive\n          disableHoverListener\n          disableFocusListener\n          title={<input data-testid=\"inside\" />}\n        >\n          <button type=\"submit\" onMouseOver={handleMouseOver} onFocus={handleFocus}>\n            Hello World\n          </button>\n        </Tooltip>,\n      );\n      fireEvent.mouseOver(getByTestId('inside'));\n      act(() => {\n        getByTestId('inside').focus();\n      });\n      expect(handleMouseOver.callCount).to.equal(0);\n      expect(handleFocus.callCount).to.equal(0);\n    });\n\n    [false, true].forEach((interactive) => {\n      it(`should forward focus and blur of a TextField when interactive={${interactive}}`, () => {\n        const handleFocus = spy();\n        const handleBlur = spy();\n        const { getByRole } = render(\n          <Tooltip title=\"Some hint\" interactive={interactive}>\n            <TextField onFocus={handleFocus} onBlur={handleBlur} />\n          </Tooltip>,\n        );\n        const input = getByRole('textbox');\n        act(() => {\n          input.focus();\n        });\n        expect(handleFocus.callCount).to.equal(1);\n        expect(handleBlur.callCount).to.equal(0);\n        act(() => {\n          input.blur();\n        });\n        expect(handleFocus.callCount).to.equal(1);\n        expect(handleBlur.callCount).to.equal(1);\n      });\n    });\n\n    it('should forward the focus event of an autoFocus child', () => {\n      const handleFocus = spy();\n      render(\n        <Tooltip title=\"Some hint\">\n          <TextField autoFocus onFocus={handleFocus} />\n        </Tooltip>,\n      );\n      expect(handleFocus.callCount).to.equal(1);\n    });\n\n    it('should forward events attached to a descendant of the child root', () => {\n      const handlers = {\n        onMouseOver: spy(),\n        onMouseLeave: spy(),\n        onFocus: spy(),\n        onBlur: spy(),\n      };\n      const Nested = React.forwardRef(function Nested(props, ref) {\n        const { onMouseOver, onMouseLeave, onFocus, onBlur } = props;\n        return (\n          <div ref={ref}>\n            <button type=\"button\" {...{ onMouseOver, onMouseLeave, onFocus, onBlur }} />\n          </div>\n        );\n      });\n      Nested.propTypes = {\n        onBlur: PropTypes.func,\n        onFocus: PropTypes.func,\n        onMouseLeave: PropTypes.func,\n        onMouseOver: PropTypes.func,\n      };\n      const { getByRole } = render(\n        <Tooltip title=\"Some hint\">\n          <Nested {...handlers} />\n        </Tooltip>,\n      );\n      const button = getByRole('button');\n      fireEvent.mouseOver(button);\n      fireEvent.mouseLeave(button);\n      act(() => {\n        button.focus();\n        button.blur();\n      });\n      Object.keys(handlers).forEach((name) => {\n        expect(handlers[name].callCount, name).to.equal(1);\n      });\n    });\n  });\n"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "import Input from '../Input';\n",
 "new": "import Input from '../Input';\nimport TextField from '../TextField';\n"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | tail -130 | cut -c1-200
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 100.6s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  !!!!!

  0 passing (151ms)
  5 failing

  1) <Tooltip />
       should render the correct structure:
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
      at getFiber (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:14:12)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:76:15)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:415:19)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:761:51)
      at new ReactWrapper (node_modules/enzyme/src/ReactWrapper.js:113:32)
      at mount (node_modules/enzyme/src/mount.js:10:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:52:12)
      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:78:21)
      at processImmediate (node:internal/timers:466:21)

  2) <Tooltip />
       should respond to external events:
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
      at getFiber (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:14:12)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:76:15)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:415:19)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:761:51)
      at new ReactWrapper (node_modules/enzyme/src/ReactWrapper.js:113:32)
      at mount (node_modules/enzyme/src/mount.js:10:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:52:12)
      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:128:21)
      at processImmediate (node:internal/timers:466:21)

  3) <Tooltip />
       should be controllable:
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
      at getFiber (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:14:12)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/src/detectFiberTags.js:76:15)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:415:19)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/src/ReactSixteenAdapter.js:761:51)
      at new ReactWrapper (node_modules/enzyme/src/ReactWrapper.js:113:32)
      at mount (node_modules/enzyme/src/mount.js:10:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:52:12)
      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:143:21)
      at processImmediate (node:internal/timers:466:21)

  4) <Tooltip />
       should use the same popper.js instance between two renders:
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
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:637:29)
      at processImmediate (node:internal/timers:466:21)

  5) <Tooltip />
       "after each" hook for "should use the same popper.js instance between two renders":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24774:5)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24884:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at Object.unmountComponentAtNode (node_modules/react-dom/cjs/react-dom.development.js:24883:5)
      at cleanupAtContainer (node_modules/@testing-library/react/dist/pure.js:125:21)
      at Set.forEach (<anonymous>)
      at cleanup (node_modules/@testing-library/react/dist/pure.js:119:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The runner fails before it reaches any test logic: `performance.mark` is missing, which looks like a Node version and fake-timer mismatch. I'll check how the environment is set up to run these tests.
~~~

#### 9. bash

~~~
cd /testbed && git diff package.json; node -v; which -a node; ls ~/.nvm/versions/node /usr/local/nvm/versions/node 2>/dev/null; cat .mocharc.js; cat test/utils/init.js test/utils/createDOM.js; head -30 custom-reporter.js; grep '"version"' node_modules/{sinon,lolex,@sinonjs/fake-timers,jsdom}/package.json
~~~

**Result 9**

~~~
exit code 2, 0.3s
diff --git a/package.json b/package.json
index e1b6c999e..bde4e149b 100644
--- a/package.json
+++ b/package.json
@@ -58,17 +58,20 @@
     "@testing-library/dom": "^7.0.3",
     "@testing-library/react": "^10.0.1",
     "@testing-library/react-hooks": "3.2.1",
-    "@types/chai": "^4.2.3",
-    "@types/chai-dom": "^0.0.8",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.3",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^8.0.0",
     "@types/glob": "^7.1.1",
     "@types/jsdom": "^16.1.0",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^7.0.1",
     "@types/prettier": "^1.18.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.9.3",
-    "@types/sinon": "^7.0.13",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "argos-cli": "^0.1.2",
     "babel-core": "^7.0.0-bridge.0",
     "babel-eslint": "^10.0.3",
@@ -144,7 +147,6 @@
     "typescript": "^3.8.2",
     "typescript-to-proptypes": "^1.4.0",
     "unist-util-visit": "^2.0.2",
-    "vrtest-mui": "^0.3.3",
     "webpack": "^4.41.0",
     "webpack-cli": "^3.3.9",
     "yargs": "^15.2.0",
v16.20.2
/usr/local/nvm/versions/node/v16.20.2/bin/node
/usr/local/nvm/versions/node:
v10.24.1
v12.22.12
v14.21.3
v16.20.2
v18.8.0
v20.16.0
v4.9.1
v6.9.1
v8.9.1
module.exports = {
  recursive: true,
  reporter: 'dot',
  require: [require.resolve('@babel/register'), require.resolve('./test/utils/setup')],
};
import enzyme from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';
import * as testingLibrary from '@testing-library/react/pure';
import consoleError from './consoleError';
import './initMatchers';

enzyme.configure({ adapter: new Adapter() });

// checking if an element is hidden is quite expensive
// this is only done in CI as a fail safe. It can still explicitly be checked
// in the test files which helps documenting what is part of the DOM but hidden
// from assistive technology
const defaultHidden = !process.env.CI;
// adds verbosity for something that might be confusing
console.warn(`${defaultHidden ? 'including' : 'excluding'} inaccessible elements by default`);
testingLibrary.configure({ defaultHidden });

consoleError();
const { JSDOM } = require('jsdom');

// We can use jsdom-global at some point if maintaining these lists is a burden.
const whitelist = [
  // required for fake getComputedStyle
  'CSSStyleDeclaration',
  'Element',
  'Image',
  'HTMLElement',
  'HTMLInputElement',
  'Node',
  'Performance',
  'document',
];
const blacklist = ['sessionStorage', 'localStorage'];

function createDOM() {
  const dom = new JSDOM('', { pretendToBeVisual: true });
  global.window = dom.window;
  // Not yet supported: https://github.com/jsdom/jsdom/issues/2152
  class Touch {
    constructor(instance) {
      this.instance = instance;
    }

    get identifier() {
      return this.instance.identifier;
    }

    get pageX() {
      return this.instance.pageX;
    }

    get pageY() {
      return this.instance.pageY;
    }

    get clientX() {
      return this.instance.clientX;
    }

    get clientY() {
      return this.instance.clientY;
    }
  }
  global.window.Touch = Touch;

  global.navigator = {
    userAgent: 'node.js',
  };

  Object.keys(dom.window)
    .filter((key) => !blacklist.includes(key))
    .concat(whitelist)
    .forEach((key) => {
      if (typeof global[key] === 'undefined') {
        global[key] = dom.window[key];
      }
    });
}

module.exports = createDOM;
var mocha = require("mocha");
var path = require("path");
function CustomReporter(runner) {
  mocha.reporters.Base.call(this, runner);
  var tests = [];
  var failures = [];
  runner.on("test end", function(test) {
    var fullTitle = test.fullTitle();
    var functionName = test.fn ? test.fn.toString().match(/^function\s*([^\s(]+)/m) : null;
    var testInfo = {
      title: test.title,
      file: path.relative(process.cwd(), test.file),
      suite: test.parent.title,
      fullTitle: fullTitle,
      functionName: functionName ? functionName[1] : "anonymous",
      status: test.state || "pending",
      duration: test.duration
    };
    if (test.err) {
      testInfo.error = {
        message: test.err.message,
        stack: test.err.stack
      };
    }
    tests.push(testInfo);
    if (test.state === "failed") {
      failures.push(testInfo);
    }
  });
  runner.on("end", function() {
node_modules/sinon/package.json:  "version": "9.0.1",
/usr/bin/grep: node_modules/lolex/package.json: No such file or directory
node_modules/@sinonjs/fake-timers/package.json:  "version": "6.0.0",
node_modules/@sinonjs/fake-timers/package.json:    "version": "./scripts/version.sh",
node_modules/jsdom/package.json:  "version": "16.2.1",

~~~

**Assistant**

~~~
Node 16's global `performance` conflicts with sinon's fake timers. Node 14 is installed and doesn't have that global, so I'll use it.
~~~

#### 10. bash

~~~
cd /testbed && export PATH=/usr/local/nvm/versions/node/v14.21.3/bin:$PATH && NODE_ENV=test npx mocha --exit packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | tail -90 | cut -c1-200
~~~

**Result 10**

~~~
exit code 0, 2.8s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!!․․․․․․․․․․․․

  41 passing (840ms)
  5 failing

  1) <Tooltip />
       prop: overrides
         should ignore event from the tooltip when the listeners are disabled:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:361:44)
      at processImmediate (internal/timers.js:464:21)

  2) <Tooltip />
       prop: overrides
         should forward focus and blur of a TextField when interactive={false}:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:378:42)
      at processImmediate (internal/timers.js:464:21)

  3) <Tooltip />
       prop: overrides
         should forward focus and blur of a TextField when interactive={true}:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:378:42)
      at processImmediate (internal/timers.js:464:21)

  4) <Tooltip />
       prop: overrides
         should forward the focus event of an autoFocus child:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:395:40)
      at processImmediate (internal/timers.js:464:21)

  5) <Tooltip />
       prop: overrides
         should forward events attached to a descendant of the child root:

      onMouseOver
      + expected - actual

      -0
      +1

      at forEach (packages/material-ui/src/Tooltip/Tooltip.test.js:432:51)
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (packages/material-ui/src/Tooltip/Tooltip.test.js:431:29)
      at processImmediate (internal/timers.js:464:21)




~~~

**Solver note**

~~~
The expected failures now show up, including a related leak in interactive poppers. Forwarding will depend on where a listener is attached, not on comparing DOM nodes.


~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "  const handleEnter = (event) => {\n    const childrenProps = children.props;\n\n    if (\n      event.type === 'mouseover' &&\n      childrenProps.onMouseOver &&\n      event.currentTarget === childNode\n    ) {\n      childrenProps.onMouseOver(event);\n    }\n",
 "new": "  // The `forward` argument controls whether the event is forwarded to the handlers of the child.\n  // It's `false` for the listeners attached to the popper: these events don't belong to the child.\n  // We can't compare `event.currentTarget` with `childNode`, the child is free to attach\n  // the listeners to a different element than its root, e.g. the TextField with onFocus.\n  const handleEnter = (forward = true) => (event) => {\n    const childrenProps = children.props;\n\n    if (event.type === 'mouseover' && childrenProps.onMouseOver && forward) {\n      childrenProps.onMouseOver(event);\n    }\n"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "  const handleFocus = (event) => {",
 "new": "  const handleFocus = (forward = true) => (event) => {"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "      setChildIsFocusVisible(true);\n      handleEnter(event);\n    }\n\n    const childrenProps = children.props;\n    if (childrenProps.onFocus && event.currentTarget === childNode) {",
 "new": "      setChildIsFocusVisible(true);\n      handleEnter()(event);\n    }\n\n    const childrenProps = children.props;\n    if (childrenProps.onFocus && forward) {"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "  const handleLeave = (event) => {\n    const childrenProps = children.props;\n\n    if (event.type === 'blur') {\n      if (childrenProps.onBlur && event.currentTarget === childNode) {\n        childrenProps.onBlur(event);\n      }\n      handleBlur(event);\n    }\n\n    if (\n      event.type === 'mouseleave' &&\n      childrenProps.onMouseLeave &&\n      event.currentTarget === childNode\n    ) {",
 "new": "  const handleLeave = (forward = true) => (event) => {\n    const childrenProps = children.props;\n\n    if (event.type === 'blur') {\n      if (childrenProps.onBlur && forward) {\n        childrenProps.onBlur(event);\n      }\n      handleBlur(event);\n    }\n\n    if (event.type === 'mouseleave' && childrenProps.onMouseLeave && forward) {"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "    touchTimer.current = setTimeout(() => {\n      handleEnter(event);",
 "new": "    touchTimer.current = setTimeout(() => {\n      handleEnter()(event);"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "  if (!disableHoverListener) {\n    childrenProps.onMouseOver = handleEnter;\n    childrenProps.onMouseLeave = handleLeave;\n  }\n\n  if (!disableFocusListener) {\n    childrenProps.onFocus = handleFocus;\n    childrenProps.onBlur = handleLeave;\n  }\n\n  const interactiveWrapperListeners = interactive\n    ? {\n        onMouseOver: childrenProps.onMouseOver,\n        onMouseLeave: childrenProps.onMouseLeave,\n        onFocus: childrenProps.onFocus,\n        onBlur: childrenProps.onBlur,\n      }\n    : {};\n",
 "new": "  const interactiveWrapperListeners = {};\n\n  if (!disableHoverListener) {\n    childrenProps.onMouseOver = handleEnter();\n    childrenProps.onMouseLeave = handleLeave();\n\n    if (interactive) {\n      interactiveWrapperListeners.onMouseOver = handleEnter(false);\n      interactiveWrapperListeners.onMouseLeave = handleLeave(false);\n    }\n  }\n\n  if (!disableFocusListener) {\n    childrenProps.onFocus = handleFocus();\n    childrenProps.onBlur = handleLeave();\n\n    if (interactive) {\n      interactiveWrapperListeners.onFocus = handleFocus(false);\n      interactiveWrapperListeners.onBlur = handleLeave(false);\n    }\n  }\n"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 17. bash

~~~
cd /testbed && export PATH=/usr/local/nvm/versions/node/v14.21.3/bin:$PATH && NODE_ENV=test npx mocha --exit packages/material-ui/src/Tooltip/Tooltip.test.js $(grep -rl "Tooltip" packages/*/src --include=*.test.js | grep -v Tooltip.test) packages/material-ui/src/TextField/TextField.test.js 2>&1 | tail -40 | cut -c1-200; npx eslint packages/material-ui/src/Tooltip; npx prettier --check packages/material-ui/src/Tooltip/*.js; git diff packages/material-ui/src/Tooltip/Tooltip.js
~~~

**Result 17**

~~~
exit code 0, 9.9s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  151 passing (3s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Tooltip/Tooltip.js b/packages/material-ui/src/Tooltip/Tooltip.js
index 1d8154194..f2e5dc009 100644
--- a/packages/material-ui/src/Tooltip/Tooltip.js
+++ b/packages/material-ui/src/Tooltip/Tooltip.js
@@ -280,14 +280,14 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     }
   };

-  const handleEnter = (event) => {
+  // The `forward` argument controls whether the event is forwarded to the handlers of the child.
+  // It's `false` for the listeners attached to the popper: these events don't belong to the child.
+  // We can't compare `event.currentTarget` with `childNode`, the child is free to attach
+  // the listeners to a different element than its root, e.g. the TextField with onFocus.
+  const handleEnter = (forward = true) => (event) => {
     const childrenProps = children.props;

-    if (
-      event.type === 'mouseover' &&
-      childrenProps.onMouseOver &&
-      event.currentTarget === childNode
-    ) {
+    if (event.type === 'mouseover' && childrenProps.onMouseOver && forward) {
       childrenProps.onMouseOver(event);
     }

@@ -326,7 +326,7 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     }
   };

-  const handleFocus = (event) => {
+  const handleFocus = (forward = true) => (event) => {
     // Workaround for https://github.com/facebook/react/issues/7769
     // The autoFocus of React might trigger the event before the componentDidMount.
     // We need to account for this eventuality.
@@ -336,11 +336,11 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {

     if (isFocusVisible(event)) {
       setChildIsFocusVisible(true);
-      handleEnter(event);
+      handleEnter()(event);
     }

     const childrenProps = children.props;
-    if (childrenProps.onFocus && event.currentTarget === childNode) {
+    if (childrenProps.onFocus && forward) {
       childrenProps.onFocus(event);
     }
   };
@@ -362,21 +362,17 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     }, theme.transitions.duration.shortest);
   };

-  const handleLeave = (event) => {
+  const handleLeave = (forward = true) => (event) => {
     const childrenProps = children.props;

     if (event.type === 'blur') {
-      if (childrenProps.onBlur && event.currentTarget === childNode) {
+      if (childrenProps.onBlur && forward) {
         childrenProps.onBlur(event);
       }
       handleBlur(event);
     }

-    if (
-      event.type === 'mouseleave' &&
-      childrenProps.onMouseLeave &&
-      event.currentTarget === childNode
-    ) {
+    if (event.type === 'mouseleave' && childrenProps.onMouseLeave && forward) {
       childrenProps.onMouseLeave(event);
     }

@@ -401,7 +397,7 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     clearTimeout(touchTimer.current);
     event.persist();
     touchTimer.current = setTimeout(() => {
-      handleEnter(event);
+      handleEnter()(event);
     }, enterTouchDelay);
   };

@@ -454,24 +450,27 @@ const Tooltip = React.forwardRef(function Tooltip(props, ref) {
     childrenProps.onTouchEnd = handleTouchEnd;
   }

+  const interactiveWrapperListeners = {};
+
   if (!disableHoverListener) {
-    childrenProps.onMouseOver = handleEnter;
-    childrenProps.onMouseLeave = handleLeave;
+    childrenProps.onMouseOver = handleEnter();
+    childrenProps.onMouseLeave = handleLeave();
+
+    if (interactive) {
+      interactiveWrapperListeners.onMouseOver = handleEnter(false);
+      interactiveWrapperListeners.onMouseLeave = handleLeave(false);
+    }
   }

   if (!disableFocusListener) {
-    childrenProps.onFocus = handleFocus;
-    childrenProps.onBlur = handleLeave;
-  }
+    childrenProps.onFocus = handleFocus();
+    childrenProps.onBlur = handleLeave();

-  const interactiveWrapperListeners = interactive
-    ? {
-        onMouseOver: childrenProps.onMouseOver,
-        onMouseLeave: childrenProps.onMouseLeave,
-        onFocus: childrenProps.onFocus,
-        onBlur: childrenProps.onBlur,
-      }
-    : {};
+    if (interactive) {
+      interactiveWrapperListeners.onFocus = handleFocus(false);
+      interactiveWrapperListeners.onBlur = handleLeave(false);
+    }
+  }

   if (process.env.NODE_ENV !== 'production') {
     if (children.props.title) {

~~~

**Assistant**

~~~
`onFocus` and `onBlur` now fire on a `TextField` wrapped in a `Tooltip`. The Tooltip tests pass, along with the `TextField` tests and the other component tests that use Tooltip. I did not run the full suite.

**Cause:** the commit linked in the issue made `Tooltip` call the child's handlers only when `event.currentTarget` was the child's root DOM node. `TextField` puts `onFocus`/`onBlur` on its inner `<input>`, while its root is the outer element, so those calls were dropped.

**Fix (`packages/material-ui/src/Tooltip/Tooltip.js`):**
- **Forwarding:** listeners attached to the child always forward the event to the child's own handlers. Listeners attached to an interactive tooltip's popup never do, so the leak that earlier commit fixed stays fixed.
- **Other events:** the same rule covers `onMouseOver` and `onMouseLeave`, which had the same bug for any child that attaches them below its root. It also covers `autoFocus` children.
- **A related leak:** an interactive tooltip with `disableHoverListener` or `disableFocusListener` used to run the child's own handlers when you hovered or focused the popup. It no longer does.

There are no changes to props or `.d.ts` files, so I didn't run a type-check.

I added tests to `Tooltip.test.js` for the issue's `TextField` example (interactive and not), `autoFocus`, handlers below the child's root, and events from inside the popup. Five of the six failed before the fix; the sixth guards the earlier leak fix.

**Running the tests:** the container's default Node 16 breaks this test file with `performance.mark is not a function`, a clash with the fake timers that has nothing to do with this change. I ran everything on the installed Node 14.21.3 instead.
~~~

Session completed.
