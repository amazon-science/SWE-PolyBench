# mui__material-ui-13690

Local evaluation result: resolved.

Submitted patch SHA-256: `0ae68c7338ef51408d0e9b93e13f53bbc154f9c9bfe84837ff232a3c9cc257b6`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && ls packages/*/src/Tooltip && cat packages/material-ui/src/Tooltip/Tooltip.js && grep -rn "disableHoverListener" --include=* -r packages docs/src pages 2>/dev/null | grep -v node_modules | grep -v /build/ | head -40
~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/Tooltip/Tooltip.test.js; grep -n '"test\|"docs:api\|"typescript\|"lint' package.json; git log --oneline -15 -- packages/material-ui/src/Tooltip
~~~

**Result 1**

~~~
exit code 0, 0.7s
ce6425827 [docs] Restructure the demo based on usage analytics (#13684)
bc89a3bca [Menu] Fix wrong condition (#13675)
b9d757c42 [Select] Support object value (#13661)
Tooltip.d.ts
Tooltip.js
Tooltip.test.js
index.d.ts
index.js
import React from 'react';
import PropTypes from 'prop-types';
import warning from 'warning';
import classNames from 'classnames';
import RootRef from '../RootRef';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import Grow from '../Grow';
import Popper from '../Popper';

export const styles = theme => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    opacity: 0.9,
  },
  /* Styles applied to the tooltip (label wrapper) element. */
  tooltip: {
    backgroundColor: theme.palette.grey[700],
    borderRadius: theme.shape.borderRadius,
    color: theme.palette.common.white,
    fontFamily: theme.typography.fontFamily,
    padding: '4px 8px',
    fontSize: theme.typography.pxToRem(10),
    lineHeight: `${theme.typography.round(14 / 10)}em`,
    maxWidth: 300,
  },
  /* Styles applied to the tooltip (label wrapper) element if the tooltip is opened by touch. */
  touch: {
    padding: '8px 16px',
    fontSize: theme.typography.pxToRem(14),
    lineHeight: `${theme.typography.round(16 / 14)}em`,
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

class Tooltip extends React.Component {
  ignoreNonTouchEvents = false;

  constructor(props) {
    super();
    this.isControlled = props.open != null;
    this.state = {
      open: null,
    };

    if (!this.isControlled) {
      // not controlled, use internal state
      this.state.open = false;
    }
  }

  componentDidMount() {
    warning(
      !this.childrenRef.disabled || !this.childrenRef.tagName.toLowerCase() === 'button',
      [
        'Material-UI: you are providing a disabled `button` child to the Tooltip component.',
        'A disabled element does not fire events.',
        "Tooltip needs to listen to the child element's events to display the title.",
        '',
        'Place a `div` container on top of the element.',
      ].join('\n'),
    );

    // Fallback to this default id when possible.
    // Use the random value for client side rendering only.
    // We can't use it server side.
    this.defaultId = `mui-tooltip-${Math.round(Math.random() * 1e5)}`;

    // Rerender with this.defaultId and this.childrenRef.
    if (this.props.open) {
      this.forceUpdate();
    }
  }

  componentWillUnmount() {
    clearTimeout(this.closeTimer);
    clearTimeout(this.enterTimer);
    clearTimeout(this.focusTimer);
    clearTimeout(this.leaveTimer);
    clearTimeout(this.touchTimer);
  }

  onRootRef = ref => {
    this.childrenRef = ref;
  };

  handleFocus = event => {
    event.persist();
    // The autoFocus of React might trigger the event before the componentDidMount.
    // We need to account for this eventuality.
    this.focusTimer = setTimeout(() => {
      // We need to make sure the focus hasn't moved since the event was triggered.
      if (this.childrenRef === document.activeElement) {
        this.handleEnter(event);
      }
    }, 0);

    const childrenProps = this.props.children.props;
    if (childrenProps.onFocus) {
      childrenProps.onFocus(event);
    }
  };

  handleEnter = event => {
    const { children, enterDelay } = this.props;
    const childrenProps = children.props;

    if (event.type === 'mouseover' && childrenProps.onMouseOver) {
      childrenProps.onMouseOver(event);
    }

    if (this.ignoreNonTouchEvents && event.type !== 'touchstart') {
      return;
    }

    // Remove the title ahead of time.
    // We don't want to wait for the next render commit.
    // We would risk displaying two tooltips at the same time (native + this one).
    this.childrenRef.setAttribute('title', '');

    clearTimeout(this.enterTimer);
    clearTimeout(this.leaveTimer);
    if (enterDelay) {
      event.persist();
      this.enterTimer = setTimeout(() => {
        this.handleOpen(event);
      }, enterDelay);
    } else {
      this.handleOpen(event);
    }
  };

  handleOpen = event => {
    // The mouseover event will trigger for every nested element in the tooltip.
    // We can skip rerendering when the tooltip is already open.
    // We are using the mouseover event instead of the mouseenter event to fix a hide/show issue.
    if (!this.isControlled && !this.state.open) {
      this.setState({ open: true });
    }

    if (this.props.onOpen) {
      this.props.onOpen(event);
    }
  };

  handleLeave = event => {
    const { children, leaveDelay } = this.props;
    const childrenProps = children.props;

    if (event.type === 'blur' && childrenProps.onBlur) {
      childrenProps.onBlur(event);
    }

    if (event.type === 'mouseleave' && childrenProps.onMouseLeave) {
      childrenProps.onMouseLeave(event);
    }

    clearTimeout(this.enterTimer);
    clearTimeout(this.leaveTimer);
    if (leaveDelay) {
      event.persist();
      this.leaveTimer = setTimeout(() => {
        this.handleClose(event);
      }, leaveDelay);
    } else {
      this.handleClose(event);
    }
  };

  handleClose = event => {
    if (!this.isControlled) {
      this.setState({ open: false });
    }

    if (this.props.onClose) {
      this.props.onClose(event);
    }

    clearTimeout(this.closeTimer);
    this.closeTimer = setTimeout(() => {
      this.ignoreNonTouchEvents = false;
    }, this.props.theme.transitions.duration.shortest);
  };

  handleTouchStart = event => {
    this.ignoreNonTouchEvents = true;
    const { children, enterTouchDelay } = this.props;

    if (children.props.onTouchStart) {
      children.props.onTouchStart(event);
    }

    clearTimeout(this.leaveTimer);
    clearTimeout(this.closeTimer);
    clearTimeout(this.touchTimer);
    event.persist();
    this.touchTimer = setTimeout(() => {
      this.handleEnter(event);
    }, enterTouchDelay);
  };

  handleTouchEnd = event => {
    const { children, leaveTouchDelay } = this.props;

    if (children.props.onTouchEnd) {
      children.props.onTouchEnd(event);
    }

    clearTimeout(this.touchTimer);
    clearTimeout(this.leaveTimer);
    event.persist();
    this.leaveTimer = setTimeout(() => {
      this.handleClose(event);
    }, leaveTouchDelay);
  };

  render() {
    const {
      children,
      classes,
      disableFocusListener,
      disableHoverListener,
      disableTouchListener,
      enterDelay,
      enterTouchDelay,
      id,
      interactive,
      leaveDelay,
      leaveTouchDelay,
      onClose,
      onOpen,
      open: openProp,
      placement,
      PopperProps,
      theme,
      title,
      TransitionComponent,
      TransitionProps,
      ...other
    } = this.props;

    let open = this.isControlled ? openProp : this.state.open;

    // There is no point in displaying an empty tooltip.
    if (title === '') {
      open = false;
    }

    const childrenProps = {
      'aria-describedby': open ? id || this.defaultId : null,
      title: !open && typeof title === 'string' ? title : null,
      ...other,
      ...children.props,
      className: classNames(other.className, children.props.className),
    };

    if (!disableTouchListener) {
      childrenProps.onTouchStart = this.handleTouchStart;
      childrenProps.onTouchEnd = this.handleTouchEnd;
    }

    if (!disableHoverListener) {
      childrenProps.onMouseOver = this.handleEnter;
      childrenProps.onMouseLeave = this.handleLeave;
    }

    if (!disableFocusListener) {
      childrenProps.onFocus = this.handleFocus;
      childrenProps.onBlur = this.handleLeave;
    }

    const interactiveWrapperListeners = interactive
      ? {
          onMouseOver: childrenProps.onMouseOver,
          onMouseLeave: childrenProps.onMouseLeave,
          onFocus: childrenProps.onFocus,
          onBlur: childrenProps.onBlur,
        }
      : {};

    warning(
      !children.props.title,
      [
        'Material-UI: you have provided a `title` property to the child of <Tooltip />.',
        `Remove this title property \`${children.props.title}\` or the Tooltip component.`,
      ].join('\n'),
    );

    return (
      <React.Fragment>
        <RootRef rootRef={this.onRootRef}>{React.cloneElement(children, childrenProps)}</RootRef>
        <Popper
          className={classes.popper}
          placement={placement}
          anchorEl={this.childrenRef}
          open={open}
          id={childrenProps['aria-describedby']}
          transition
          {...interactiveWrapperListeners}
          {...PopperProps}
        >
          {({ placement: placementInner, TransitionProps: TransitionPropsInner }) => (
            <TransitionComponent
              timeout={theme.transitions.duration.shorter}
              {...TransitionPropsInner}
              {...TransitionProps}
            >
              <div
                className={classNames(
                  classes.tooltip,
                  {
                    [classes.touch]: this.ignoreNonTouchEvents,
                  },
                  classes[`tooltipPlacement${capitalize(placementInner.split('-')[0])}`],
                )}
              >
                {title}
              </div>
            </TransitionComponent>
          )}
        </Popper>
      </React.Fragment>
    );
  }
}

Tooltip.propTypes = {
  /**
   * Tooltip reference element.
   */
  children: PropTypes.element.isRequired,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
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
   * This property won't impact the enter touch delay (`enterTouchDelay`).
   */
  enterDelay: PropTypes.number,
  /**
   * The number of milliseconds a user must touch the element before showing the tooltip.
   */
  enterTouchDelay: PropTypes.number,
  /**
   * The relationship between the tooltip and the wrapper component is not clear from the DOM.
   * This property is used with aria-describedby to solve the accessibility issue.
   * If you don't provide this property. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * Makes a tooltip interactive, i.e. will not close when the user
   * hovers over the tooltip before the `leaveDelay` is expired.
   */
  interactive: PropTypes.bool,
  /**
   * The number of milliseconds to wait before hiding the tooltip.
   * This property won't impact the leave touch delay (`leaveTouchDelay`).
   */
  leaveDelay: PropTypes.number,
  /**
   * The number of milliseconds after the user stops touching an element before hiding the tooltip.
   */
  leaveTouchDelay: PropTypes.number,
  /**
   * Callback fired when the tooltip requests to be closed.
   *
   * @param {object} event The event source of the callback
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the tooltip requests to be open.
   *
   * @param {object} event The event source of the callback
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
   * Properties applied to the [`Popper`](/api/popper/) element.
   */
  PopperProps: PropTypes.object,
  /**
   * @ignore
   */
  theme: PropTypes.object.isRequired,
  /**
   * Tooltip title. Zero-length titles string are never displayed.
   */
  title: PropTypes.node.isRequired,
  /**
   * Transition component.
   */
  TransitionComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * Properties applied to the `Transition` element.
   */
  TransitionProps: PropTypes.object,
};

Tooltip.defaultProps = {
  disableFocusListener: false,
  disableHoverListener: false,
  disableTouchListener: false,
  enterDelay: 0,
  enterTouchDelay: 1000,
  interactive: false,
  leaveDelay: 0,
  leaveTouchDelay: 1500,
  placement: 'bottom',
  TransitionComponent: Grow,
};

export default withStyles(styles, { name: 'MuiTooltip', withTheme: true })(Tooltip);
packages/material-ui/src/Tooltip/Tooltip.js:254:      disableHoverListener,
packages/material-ui/src/Tooltip/Tooltip.js:294:    if (!disableHoverListener) {
packages/material-ui/src/Tooltip/Tooltip.js:376:  disableHoverListener: PropTypes.bool,
packages/material-ui/src/Tooltip/Tooltip.js:467:  disableHoverListener: false,
packages/material-ui/src/Tooltip/Tooltip.d.ts:9:  disableHoverListener?: boolean;
docs/src/pages/demos/tooltips/TriggersTooltips.js:30:            <Tooltip disableHoverListener title="Add">
docs/src/pages/demos/tooltips/TriggersTooltips.js:49:                  disableHoverListener
pages/api/tooltip.md:24:| <span class="prop-name">disableHoverListener</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | Do not respond to hover events. |

~~~

**Result 2**

~~~
exit code 0, 0.4s
/* eslint-disable no-underscore-dangle */

import React from 'react';
import { assert } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
import Popper from '../Popper';
import Tooltip from './Tooltip';
import createMuiTheme from '../styles/createMuiTheme';

function persist() {}

const TooltipNaked = unwrap(Tooltip);
const theme = createMuiTheme();

describe('<Tooltip />', () => {
  let shallow;
  let mount;
  let classes;
  let clock;
  const defaultProps = {
    title: 'Hello World',
    children: <span>Hello World</span>,
  };

  before(() => {
    shallow = createShallow({ dive: true, disableLifecycleMethods: true });
    mount = createMount();
    classes = getClasses(<Tooltip {...defaultProps} />);
    clock = useFakeTimers();
  });

  after(() => {
    clock.restore();
    mount.cleanUp();
  });

  it('should render the correct structure', () => {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    assert.strictEqual(wrapper.type(), React.Fragment);
    assert.strictEqual(wrapper.childAt(0).name(), 'RootRef');
    assert.strictEqual(wrapper.childAt(1).name(), 'WithTheme(Popper)');
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.popper), true);
  });

  describe('prop: title', () => {
    it('should display if the title is presetn', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} open />);
      assert.strictEqual(wrapper.find(Popper).props().open, true);
    });

    it('should not display if the title is an empty string', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} title="" open />);
      assert.strictEqual(wrapper.find(Popper).props().open, false);
    });
  });

  describe('prop: placement', () => {
    it('should have top placement', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} placement="top" />);
      assert.strictEqual(wrapper.find(Popper).props().placement, 'top');
    });
  });

  it('should respond to external events', () => {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    wrapper.instance().childrenRef = document.createElement('div');
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('mouseOver', { type: 'mouseover' });
    assert.strictEqual(wrapper.state().open, true);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(wrapper.state().open, false);
  });

  it('should be controllable', () => {
    const handleRequestOpen = spy();
    const handleClose = spy();

    const wrapper = shallow(
      <Tooltip {...defaultProps} open onOpen={handleRequestOpen} onClose={handleClose} />,
    );
    wrapper.instance().childrenRef = document.createElement('div');
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(handleRequestOpen.callCount, 0);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseOver', { type: 'mouseover' });
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 1);
  });

  it('should close when the interaction is over', () => {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    const childrenRef = document.createElement('div');
    childrenRef.tabIndex = 0;
    wrapper.instance().childrenRef = childrenRef;
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('mouseOver', { type: 'mouseover' });
    childrenRef.focus();
    children.simulate('focus', { type: 'focus', persist });
    clock.tick(0);
    assert.strictEqual(wrapper.state().open, true);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('blur', { type: 'blur' });
    assert.strictEqual(wrapper.state().open, false);
  });

  describe('touch screen', () => {
    it('should not respond to quick events', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} />);
      const childrenRef = document.createElement('div');
      childrenRef.tabIndex = 0;
      wrapper.instance().childrenRef = childrenRef;
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('touchStart', { type: 'touchstart', persist });
      children.simulate('touchEnd', { type: 'touchend', persist });
      childrenRef.focus();
      children.simulate('focus', { type: 'focus', persist });
      assert.strictEqual(wrapper.state().open, false);
    });

    it('should open on long press', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} />);
      const childrenRef = document.createElement('div');
      childrenRef.tabIndex = 0;
      wrapper.instance().childrenRef = childrenRef;
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('touchStart', { type: 'touchstart', persist });
      childrenRef.focus();
      children.simulate('focus', { type: 'focus', persist });
      clock.tick(1e3);
      assert.strictEqual(wrapper.state().open, true);
      children.simulate('touchEnd', { type: 'touchend', persist });
      children.simulate('blur', { type: 'blur' });
      clock.tick(1500);
      assert.strictEqual(wrapper.state().open, false);
    });
  });

  describe('mount', () => {
    it('should mount without any issue', () => {
      mount(<Tooltip {...defaultProps} open />);
    });
  });

  describe('prop: delay', () => {
    it('should take the enterDelay into account', () => {
      const wrapper = mount(
        <TooltipNaked classes={{}} theme={theme} enterDelay={111} {...defaultProps} />,
      );
      const childrenRef = wrapper.instance().childrenRef;
      childrenRef.tabIndex = 0;
      childrenRef.focus();
      assert.strictEqual(document.activeElement, childrenRef);
      assert.strictEqual(wrapper.state().open, false);
      clock.tick(111);
      assert.strictEqual(wrapper.state().open, true);
    });

    it('should take the leaveDelay into account', () => {
      const wrapper = mount(
        <TooltipNaked classes={{}} theme={theme} leaveDelay={111} {...defaultProps} />,
      );
      const childrenRef = wrapper.instance().childrenRef;
      childrenRef.tabIndex = 0;
      childrenRef.focus();
      assert.strictEqual(document.activeElement, childrenRef);
      clock.tick(0);
      assert.strictEqual(wrapper.state().open, true);
      childrenRef.blur();
      assert.strictEqual(wrapper.state().open, true);
      clock.tick(111);
      assert.strictEqual(wrapper.state().open, false);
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
    ].forEach(name => {
      it(`should be transparent for the ${name} event`, () => {
        const handler = spy();
        const wrapper = shallow(
          <Tooltip title="Hello World">
            <button type="submit" {...{ [name]: handler }}>
              Hello World
            </button>
          </Tooltip>,
        );
        wrapper.instance().childrenRef = document.createElement('div');
        const children = wrapper.childAt(0).childAt(0);
        const type = name.slice(2).toLowerCase();
        children.simulate(type, { type, persist });
        clock.tick(0);
        assert.strictEqual(handler.callCount, 1);
      });
    });
  });

  describe('disabled button warning', () => {
    before(() => {
      consoleErrorMock.spy();
    });

    after(() => {
      consoleErrorMock.reset();
    });

    it('should raise a warning when we can listen to events', () => {
      mount(
        <Tooltip title="Hello World">
          <button type="submit" disabled>
            Hello World
          </button>
        </Tooltip>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 1, 'should call console.error');
      assert.match(
        consoleErrorMock.args()[0][0],
        /Material-UI: you are providing a disabled `button` child to the Tooltip component/,
      );
    });
  });

  describe('prop: interactive', () => {
    it('should keep the overlay open if the popper element is hovered', () => {
      const wrapper = mount(
        <Tooltip title="Hello World" interactive leaveDelay={111}>
          <button type="submit">Hello World</button>
        </Tooltip>,
      );
      const tooltipNaked = wrapper.find(TooltipNaked);
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('mouseOver', { type: 'mouseOver' });
      clock.tick(0);
      assert.strictEqual(tooltipNaked.state().open, true);
      const popper = wrapper.find(Popper);
      children.simulate('mouseLeave', { type: 'mouseleave' });
      assert.strictEqual(tooltipNaked.state().open, true);
      popper.simulate('mouseOver', { type: 'mouseover' });
      clock.tick(111);
      assert.strictEqual(tooltipNaked.state().open, true);
    });
  });

  describe('forward', () => {
    it('should forward properties to the child element', () => {
      const wrapper = shallow(
        <Tooltip className="foo" {...defaultProps}>
          <h1 className="bar">H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().className, 'foo bar');
    });

    it('should respect the properties priority', () => {
      const wrapper = shallow(
        <Tooltip hidden {...defaultProps}>
          <h1 hidden={false}>H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().hidden, false);
    });
  });
});
25:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
37:    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
38:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js'",
46:    "test:watch": "yarn test:unit --watch",
47:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' && nyc report -r lcovonly",
48:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' && nyc report --reporter=html",
49:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
50:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
51:    "typescript": "tslint -p tsconfig.json \"packages/*/{src,test}/**/*.{ts,tsx}\"",
167:    "typescript": "^3.0.0",
c7a1dcded [Tooltip] Fix the property forwarding priority (#13667)
83adb95e5 @material-ui/styles (#13503)
aabb967f5 [docs] Add language menu (#13544)
ad8695b57 [Tooltip] Allow to interact with the tooltip (#13305)
c70f4c4d7 [Tooltip] Prevent onOpen, onClose to pass through (#13139)
36aa30d78 [Tooltip] Forward the properties to the child element (#13138)
0cf866a89 [docs] We did it, no more 3xx :)
8995f0859 [core] Remove redundant class field initializers (#13022)
809c46501 [Tooltip] Back to 100% test coverage (#12954)
e962d833f [Tooltip] Fix unwanted tooltip opening (#12929)
9c8706880 [SpeedDialAction] Update tooltipPlacement propTypes (#12758)
570377d97 [test] Lint typescript definitions (#12637)
565417cf0 [Tooltip] Hide the tooltip as soon as an exit event triggers (#12488)
382b7ce10 [core] Same some bytes in the super() logic (#12476)
72716a537 [Tooltip] Fix hover issues (#12394)

~~~

**Assistant**

~~~
The native `title` is rendered whenever the tooltip is closed, regardless of `disableHoverListener`. I'll add the tests first.
~~~

#### 3. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "  describe('forward', () => {",
 "new": "  describe('prop: disableHoverListener', () => {\n    it('should hide the native title', () => {\n      const wrapper = shallow(\n        <Tooltip title=\"Hello World\" disableHoverListener>\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n      assert.strictEqual(wrapper.find('button').props().title, null);\n    });\n\n    it('should hide the native title when controlled and closed', () => {\n      const wrapper = shallow(\n        <Tooltip title=\"Hello World\" disableHoverListener open={false}>\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n      assert.strictEqual(wrapper.find('button').props().title, null);\n    });\n\n    it('should not render a title attribute after a focus and blur cycle', () => {\n      const wrapper = mount(\n        <Tooltip title=\"Hello World\" disableHoverListener>\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n      const button = wrapper.find('button').getDOMNode();\n      assert.strictEqual(button.hasAttribute('title'), false);\n      button.focus();\n      clock.tick(0);\n      assert.strictEqual(wrapper.find(TooltipNaked).instance().state.open, true);\n      button.blur();\n      clock.tick(0);\n      assert.strictEqual(wrapper.find(TooltipNaked).instance().state.open, false);\n      assert.strictEqual(button.title, '');\n    });\n\n    it('should keep the native title when the hover listener is enabled', () => {\n      [{}, { disableFocusListener: true }, { disableTouchListener: true }].forEach(props => {\n        const wrapper = shallow(\n          <Tooltip title=\"Hello World\" {...props}>\n            <button type=\"submit\">Hello World</button>\n          </Tooltip>,\n        );\n        assert.strictEqual(wrapper.find('button').props().title, 'Hello World');\n      });\n    });\n  });\n\n  describe('forward', () => {"
}
~~~

**Result 3**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | tail -70",
 "timeout_s": 180
}
~~~

**Result 4**

~~~
exit code 0, 17.6s
         should take the leaveDelay into account:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:128:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:167:23)
      at processImmediate (node:internal/timers:466:21)

  4) <Tooltip />
       disabled button warning
         should raise a warning when we can listen to events:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:128:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:222:7)
      at processImmediate (node:internal/timers:466:21)

  5) <Tooltip />
       prop: interactive
         should keep the overlay open if the popper element is hovered:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:128:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:239:23)
      at processImmediate (node:internal/timers:466:21)

  6) <Tooltip />
       prop: disableHoverListener
         should hide the native title:
     AssertionError: expected 'Hello World' to equal null
      at Context.strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:265:14)
      at processImmediate (node:internal/timers:466:21)

  7) <Tooltip />
       prop: disableHoverListener
         should hide the native title when controlled and closed:
     AssertionError: expected 'Hello World' to equal null
      at Context.strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:274:14)
      at processImmediate (node:internal/timers:466:21)

  8) <Tooltip />
       prop: disableHoverListener
         should not render a title attribute after a focus and blur cycle:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:128:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:278:23)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The two shallow cases fail for the issue's reason. Every `mount` test fails too, including the existing ones on untouched source, inside the enzyme adapter. I'll check why while applying the fix.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "    const childrenProps = {\n      'aria-describedby': open ? id || this.defaultId : null,\n      title: !open && typeof title === 'string' ? title : null,",
 "new": "    // For accessibility and SEO concerns, we render the title to the DOM node when the tooltip is\n    // hidden. However, the browser displays this native title on hover,\n    // so we have to leave it out when `disableHoverListener` is set.\n    const shouldShowNativeTitle = !open && !disableHoverListener;\n\n    const childrenProps = {\n      'aria-describedby': open ? id || this.defaultId : null,\n      title: shouldShowNativeTitle && typeof title === 'string' ? title : null,"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 6. bash

~~~
cd /testbed && for p in react react-dom enzyme enzyme-adapter-react-16 react-test-renderer; do find . -path "*/node_modules/$p/package.json" -not -path "*/examples/*" | xargs grep -H '"version"'; done; sed -n 35,105p node_modules/enzyme-adapter-react-16/build/detectFiberTags.js; cat test/mocha.opts; sed -n 1,40p test/utils/init.js; git status --short
~~~

**Result 6**

~~~
exit code 0, 2.3s
./node_modules/react/package.json:  "version": "16.7.0-alpha.2",
./node_modules/react-dom/package.json:  "version": "16.7.0-alpha.2",
./node_modules/enzyme/package.json:  "version": "3.7.0",
./node_modules/enzyme-adapter-react-16/package.json:  "version": "1.7.0",
./node_modules/react-test-renderer/package.json:  "version": "16.6.3",
      key: 'render',
      value: function () {
        function render() {
          inst = this;
          return element;
        }

        return render;
      }()
    }]);

    return Tester;
  }(_react2['default'].Component);

  _reactDom2['default'].render(_react2['default'].createElement(Tester), container);
  return inst._reactInternalFiber.child;
}

module.exports = function () {
  function detectFiberTags() {
    var supportsMode = typeof _react2['default'].StrictMode !== 'undefined';
    var supportsContext = typeof _react2['default'].createContext !== 'undefined';
    var supportsForwardRef = typeof _react2['default'].forwardRef !== 'undefined';

    function Fn() {
      return null;
    }
    // eslint-disable-next-line react/prefer-stateless-function

    var Cls = function (_React$Component2) {
      _inherits(Cls, _React$Component2);

      function Cls() {
        _classCallCheck(this, Cls);

        return _possibleConstructorReturn(this, (Cls.__proto__ || Object.getPrototypeOf(Cls)).apply(this, arguments));
      }

      _createClass(Cls, [{
        key: 'render',
        value: function () {
          function render() {
            return null;
          }

          return render;
        }()
      }]);

      return Cls;
    }(_react2['default'].Component);

    var Ctx = null;
    var FwdRef = null;
    if (supportsContext) {
      Ctx = _react2['default'].createContext();
    }
    if (supportsForwardRef) {
      // React will warn if we don't have both arguments.
      // eslint-disable-next-line no-unused-vars
      FwdRef = _react2['default'].forwardRef(function (props, ref) {
        return null;
      });
    }

    return {
      HostRoot: getFiber('test')['return']['return'].tag, // Go two levels above to find the root
      ClassComponent: getFiber(_react2['default'].createElement(Cls)).tag,
      Fragment: getFiber([['nested']]).tag,
      FunctionalComponent: getFiber(_react2['default'].createElement(Fn)).tag,
      HostPortal: getFiber(_reactDom2['default'].createPortal(null, global.document.createElement('div'))).tag,
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
import enzyme from 'enzyme/build/index';
import Adapter from 'enzyme-adapter-react-16';
import consoleError from './consoleError';

consoleError();

enzyme.configure({ adapter: new Adapter() });
 M package.json
 M packages/material-ui/src/Tooltip/Tooltip.js
 M packages/material-ui/src/Tooltip/Tooltip.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`package.json`, `yarn.lock` and `custom-reporter.js` were already modified in this environment; I haven't touched them. Next I'll check whether `mount` works at all here, and rerun the tests.
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && git diff package.json | head -40; NODE_ENV=test npx mocha packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | grep -vE \"^\\s+at \" | tail -45; echo ---- PORTAL; NODE_ENV=test npx mocha packages/material-ui/src/Popper/Popper.test.js 2>&1 | grep -vE \"^\\s+at \"| tail -20; echo --- BOTH; NODE_ENV=test npx mocha packages/material-ui/src/Popper/Popper.test.js packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | grep -vE \"^\\s+at \"| tail -30; npx eslint packages/material-ui/src/Tooltip",
 "timeout_s": 300
}
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test node -r @babel/register -e \"\nrequire('./test/utils/setup.js');\nconst React=require('react'),D=require('react-dom');const T=require('./packages/material-ui/src/Tooltip').default;\nconst c=document.createElement('div');document.body.appendChild(c);\nD.render(React.createElement(T,{title:'Hello',disableHoverListener:true},React.createElement('button',null,'x')),c);\nconst b=c.querySelector('button');console.log('initial',c.innerHTML);\nb.focus();\nsetTimeout(()=>{console.log('focused',c.innerHTML,!!document.querySelector('[role=tooltip]'));b.blur();setTimeout(()=>{console.log('blurred',c.innerHTML);process.exit()},500)},100);\n\" 2>&1 | tail -20",
 "timeout_s": 120
}
~~~

**Result 7**

~~~
exit code 0, 28.8s
diff --git a/package.json b/package.json
index 5cb59501b..b5cd332dd 100644
--- a/package.json
+++ b/package.json
@@ -66,8 +66,14 @@
     "@babel/preset-env": "7.1.0",
     "@babel/preset-react": "7.0.0",
     "@babel/register": "7.0.0",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.3.14",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "accept-language": "^3.0.18",
     "argos-cli": "^0.0.9",
     "autoprefixer": "^9.0.0",
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․!!!․․․․․․․!!․․!․․․

  21 passing (507ms)
  6 failing

  1) <Tooltip />
       mount
         should mount without any issue:
     TypeError: performance.mark is not a function

  2) <Tooltip />
       prop: delay
         should take the enterDelay into account:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')

  3) <Tooltip />
       prop: delay
         should take the leaveDelay into account:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')

  4) <Tooltip />
       disabled button warning
         should raise a warning when we can listen to events:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')

  5) <Tooltip />
       prop: interactive
         should keep the overlay open if the popper element is hovered:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')

  6) <Tooltip />
       prop: disableHoverListener
         should not render a title attribute after a focus and blur cycle:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')



---- PORTAL
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․

  12 passing (394ms)

--- BOTH
     Error: Method “instance” is only meant to be run on a single node. 0 found instead.

  3) <Tooltip />
       prop: delay
         should take the leaveDelay into account:
     Error: Method “instance” is only meant to be run on a single node. 0 found instead.

  4) <Tooltip />
       disabled button warning
         should raise a warning when we can listen to events:

      should call console.error
      + expected - actual

      -0
      +1


  5) <Tooltip />
       prop: interactive
         should keep the overlay open if the popper element is hovered:
     Error: Method “childAt” is only meant to be run on a single node. 0 found instead.

  6) <Tooltip />
       prop: disableHoverListener
         should not render a title attribute after a focus and blur cycle:
     Error: Method “getDOMNode” is only meant to be run on a single node. 0 found instead.




~~~

**Result 8**

~~~
exit code 0, 5.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`
initial <button class="">x</button>
focused <button class="" title="" aria-describedby="mui-tooltip-63459">x</button> true
blurred <button class="" title="">x</button>

~~~

**Solver note**

~~~
The `mount` failures come from sinon's fake timers replacing `performance` with a version that lacks `mark`, which React picks up at load. I'll hide `mark` before React loads so those tests run for real, and fix one test name.


~~~

#### 9. create

~~~
{
 "path": "/tmp/shim/nomark.js",
 "content": "Object.defineProperty(global.performance, 'mark', { value: undefined, configurable: true });\n"
}
~~~

**Result 9**

~~~
Created /tmp/shim/nomark.js.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "should not render a title attribute after a focus and blur cycle",
 "new": "should not bring the native title back after a focus and blur cycle"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test NODE_OPTIONS=\"-r /tmp/shim/nomark.js\" npx mocha packages/material-ui/src/Tooltip/Tooltip.test.js packages/material-ui-lab/src/SpeedDialAction/*.test.js 2>&1 | grep -vE \"^\\s+at \" | tail -40; npx eslint packages/material-ui/src/Tooltip && echo lint ok; git status --short",
 "timeout_s": 200
}
~~~

**Result 11**

~~~
exit code 0, 16.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  35 passing (908ms)

lint ok
 M package.json
 M packages/material-ui/src/Tooltip/Tooltip.js
 M packages/material-ui/src/Tooltip/Tooltip.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
With `disableHoverListener` set, `Tooltip` no longer puts the native `title` attribute on the wrapped element, so the browser's own tooltip doesn't appear on hover.

**Cause:** `Tooltip` copied its title onto the child whenever the tooltip was closed. Normally that title is cleared as the mouse enters, but `disableHoverListener` turns off the handler that does this.

**Fix** (`packages/material-ui/src/Tooltip/Tooltip.js`): the native title is now only rendered when the tooltip is closed and `disableHoverListener` is off. This also covers a controlled tooltip with `open={false}`. `disableFocusListener` and `disableTouchListener` still keep the title, and there are no changes to props or types.

**Tests:** I added four cases to `Tooltip.test.js`:
- uncontrolled with `disableHoverListener`
- controlled and closed
- after focusing and then blurring the child
- the title staying in place when hover is enabled

These, the existing Tooltip tests, the `SpeedDialAction` tests and lint all pass, but the `mount`-based Tooltip tests needed a workaround to run. In this environment, sinon's fake timers remove `performance.mark`, which breaks five existing tests and my focus/blur one. I got them running with a temporary file outside the repo that hides `performance.mark` before React loads; a plain mocha run here will still show those failures.

**Accessibility:** with `disableHoverListener`, a closed tooltip no longer gives its child an accessible name through `title`. Icon-only buttons that relied on it should have their own `aria-label`.
~~~

Session completed.
