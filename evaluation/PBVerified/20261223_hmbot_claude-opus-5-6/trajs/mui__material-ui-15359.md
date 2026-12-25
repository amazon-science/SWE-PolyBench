# mui__material-ui-15359

Local evaluation result: resolved.

Submitted patch SHA-256: `e0128c37c391f2f19718607131680a37f2803fa7a626b8bbcb74004f493d0e2f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls packages/material-ui/src/Popper; cat packages/material-ui/src/Popper/Popper.js packages/material-ui/src/Popper/Popper.d.ts; grep -rn "popperOptions\|onUpdate\|onCreate" packages docs/src pages --include=*.js --include=*.ts --include=*.tsx --include=*.md -l --exclude-dir=node_modules --exclude-dir=build; grep -n '"test\|"typescript\|mocha' package.json
~~~

**Result 1**

~~~
exit code 0, 0.6s
13ac4ce92 [List] Update to match the specification (#15339)
4ba2e6ca5 [docs] Provide a definition to root element and component (#15337)
71d4ebeea [Textarea] Refactor the implementation (#15331)
 M package.json
 M yarn.lock
?? custom-reporter.js
Popper.d.ts
Popper.js
Popper.test.js
index.d.ts
index.js
import React from 'react';
import PropTypes from 'prop-types';
import PopperJS from 'popper.js';
import { chainPropTypes } from '@material-ui/utils';
import Portal from '../Portal';
import { setRef, withForwardedRef } from '../utils';

function flipPlacement(placement) {
  const direction = (typeof window !== 'undefined' && document.body.getAttribute('dir')) || 'ltr';

  if (direction !== 'rtl') {
    return placement;
  }

  switch (placement) {
    case 'bottom-end':
      return 'bottom-start';
    case 'bottom-start':
      return 'bottom-end';
    case 'top-end':
      return 'top-start';
    case 'top-start':
      return 'top-end';
    default:
      return placement;
  }
}

function getAnchorEl(anchorEl) {
  return typeof anchorEl === 'function' ? anchorEl() : anchorEl;
}

/**
 * Poppers rely on the 3rd party library [Popper.js](https://github.com/FezVrasta/popper.js) for positioning.
 */
class Popper extends React.Component {
  tooltipRef = React.createRef();

  constructor(props) {
    super();
    this.state = {
      exited: !props.open,
    };
  }

  componentDidUpdate(prevProps) {
    if (prevProps.open !== this.props.open && !this.props.open && !this.props.transition) {
      // Otherwise handleExited will call this.
      this.handleClose();
    }

    // Let's update the popper position.
    if (
      prevProps.open !== this.props.open ||
      prevProps.anchorEl !== this.props.anchorEl ||
      prevProps.popperOptions !== this.props.popperOptions ||
      prevProps.modifiers !== this.props.modifiers ||
      prevProps.disablePortal !== this.props.disablePortal ||
      prevProps.placement !== this.props.placement
    ) {
      this.handleOpen();
    }
  }

  componentWillUnmount() {
    this.handleClose();
  }

  handleOpen = () => {
    const { anchorEl, modifiers, open, placement, popperOptions = {}, disablePortal } = this.props;
    const popperNode = this.tooltipRef.current;

    if (!popperNode || !anchorEl || !open) {
      return;
    }

    if (this.popper) {
      this.popper.destroy();
      this.popper = null;
    }

    this.popper = new PopperJS(getAnchorEl(anchorEl), popperNode, {
      placement: flipPlacement(placement),
      ...popperOptions,
      modifiers: {
        ...(disablePortal
          ? {}
          : {
              // It's using scrollParent by default, we can use the viewport when using a portal.
              preventOverflow: {
                boundariesElement: 'window',
              },
            }),
        ...modifiers,
        ...popperOptions.modifiers,
      },
      // We could have been using a custom modifier like react-popper is doing.
      // But it seems this is the best public API for this use case.
      onCreate: this.handlePopperUpdate,
      onUpdate: this.handlePopperUpdate,
    });
  };

  handlePopperUpdate = data => {
    if (data.placement !== this.state.placement) {
      this.setState({
        placement: data.placement,
      });
    }
  };

  handleEnter = () => {
    this.setState({ exited: false });
  };

  handleExited = () => {
    this.setState({ exited: true });
    this.handleClose();
  };

  handleClose = () => {
    if (!this.popper) {
      return;
    }

    this.popper.destroy();
    this.popper = null;
  };

  handleRef = ref => {
    setRef(this.props.innerRef, ref);
    setRef(this.tooltipRef, ref);
  };

  render() {
    const {
      anchorEl,
      children,
      container,
      disablePortal,
      innerRef,
      keepMounted,
      modifiers,
      open,
      placement: placementProps,
      popperOptions,
      transition,
      ...other
    } = this.props;
    const { exited, placement } = this.state;

    if (!keepMounted && !open && (!transition || exited)) {
      return null;
    }

    const childProps = {
      placement: placement || flipPlacement(placementProps),
    };

    if (transition) {
      childProps.TransitionProps = {
        in: open,
        onEnter: this.handleEnter,
        onExited: this.handleExited,
      };
    }

    return (
      <Portal onRendered={this.handleOpen} disablePortal={disablePortal} container={container}>
        <div
          ref={this.handleRef}
          role="tooltip"
          style={{
            // Prevents scroll issue, waiting for Popper.js to add this style once initiated.
            position: 'absolute',
          }}
          {...other}
        >
          {typeof children === 'function' ? children(childProps) : children}
        </div>
      </Portal>
    );
  }
}

Popper.propTypes = {
  /**
   * This is the DOM element, or a function that returns the DOM element,
   * that may be used to set the position of the popover.
   * The return value will passed as the reference object of the Popper
   * instance.
   */
  anchorEl: chainPropTypes(PropTypes.oneOfType([PropTypes.object, PropTypes.func]), props => {
    if (props.open) {
      const resolvedAnchorEl = getAnchorEl(props.anchorEl);

      if (resolvedAnchorEl instanceof HTMLElement) {
        const box = resolvedAnchorEl.getBoundingClientRect();

        if (
          process.env.NODE_ENV !== 'test' &&
          box.top === 0 &&
          box.left === 0 &&
          box.right === 0 &&
          box.bottom === 0
        ) {
          return new Error(
            [
              'Material-UI: the `anchorEl` prop provided to the component is invalid.',
              'The node element should be visible.',
            ].join('\n'),
          );
        }
      } else {
        return new Error(
          [
            'Material-UI: the `anchorEl` prop provided to the component is invalid.',
            `It should be a HTMLElement instance but it's \`${resolvedAnchorEl}\` instead.`,
          ].join('\n'),
        );
      }
    }

    return null;
  }),
  /**
   * Popper render function or node.
   */
  children: PropTypes.oneOfType([PropTypes.node, PropTypes.func]).isRequired,
  /**
   * A node, component instance, or function that returns either.
   * The `container` will passed to the Modal component.
   * By default, it uses the body of the anchorEl's top-level document object,
   * so it's simply `document.body` most of the time.
   */
  container: PropTypes.oneOfType([PropTypes.object, PropTypes.func]),
  /**
   * Disable the portal behavior.
   * The children stay within it's parent DOM hierarchy.
   */
  disablePortal: PropTypes.bool,
  /**
   * @ignore
   * from `withForwardedRef`
   */
  innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * Always keep the children in the DOM.
   * This property can be useful in SEO situation or
   * when you want to maximize the responsiveness of the Popper.
   */
  keepMounted: PropTypes.bool,
  /**
   * Popper.js is based on a "plugin-like" architecture,
   * most of its features are fully encapsulated "modifiers".
   *
   * A modifier is a function that is called each time Popper.js needs to
   * compute the position of the popper.
   * For this reason, modifiers should be very performant to avoid bottlenecks.
   * To learn how to create a modifier, [read the modifiers documentation](https://github.com/FezVrasta/popper.js/blob/master/docs/_includes/popper-documentation.md#modifiers--object).
   */
  modifiers: PropTypes.object,
  /**
   * If `true`, the popper is visible.
   */
  open: PropTypes.bool.isRequired,
  /**
   * Popper placement.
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
   * Options provided to the [`popper.js`](https://github.com/FezVrasta/popper.js) instance.
   */
  popperOptions: PropTypes.object,
  /**
   * Help supporting a react-transition-group/Transition component.
   */
  transition: PropTypes.bool,
};

Popper.defaultProps = {
  disablePortal: false,
  keepMounted: false,
  placement: 'bottom',
  transition: false,
};

export default withForwardedRef(Popper);
import * as React from 'react';
import { ReferenceObject } from 'popper.js';
import { PortalProps } from '../Portal';
import { TransitionProps } from '../transitions/transition';

export type PopperPlacementType =
  | 'bottom-end'
  | 'bottom-start'
  | 'bottom'
  | 'left-end'
  | 'left-start'
  | 'left'
  | 'right-end'
  | 'right-start'
  | 'right'
  | 'top-end'
  | 'top-start'
  | 'top';

export interface PopperProps extends React.HTMLAttributes<HTMLDivElement> {
  transition?: boolean;
  anchorEl?: null | HTMLElement | ReferenceObject | ((element: HTMLElement) => HTMLElement);
  children:
    | React.ReactNode
    | ((props: {
        placement: PopperPlacementType;
        TransitionProps?: TransitionProps;
      }) => React.ReactNode);
  container?: PortalProps['container'];
  disablePortal?: PortalProps['disablePortal'];
  keepMounted?: boolean;
  modifiers?: object;
  open: boolean;
  placement?: PopperPlacementType;
  popperOptions?: object;
}

declare const Popper: React.ComponentType<PopperProps>;

export default Popper;
packages/material-ui/src/Popper/Popper.d.ts
packages/material-ui/src/Popper/Popper.js
docs/src/pages/demos/tooltips/CustomizedTooltips.js
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx
pages/api/popper.md
49:    "test": "yarn lint && yarn typescript && yarn test:coverage",
50:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
52:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
53:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
54:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
55:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
56:    "test:watch": "yarn test:unit --watch",
57:    "typescript": "lerna run typescript && yarn docs:typescript:check"
133:    "eslint-plugin-mocha": "^5.0.0",
151:    "karma-mocha": "^1.3.0",
152:    "karma-mocha-reporter": "^2.2.5",
161:    "mocha": "^5.0.0",
205:    "typescript": "3.2.2",

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Popper/Popper.test.js; git log --oneline -8 -- packages/material-ui/src/Popper; cat packages/material-ui/src/utils/helpers.js 2>/dev/null; grep -rn "createChainedFunction" packages/*/src | head -20
~~~

**Result 2**

~~~
exit code 0, 0.3s
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import PropTypes from 'prop-types';
import { createShallow, createMount, describeConformance } from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import Grow from '../Grow';
import Popper from './Popper';

describe('<Popper />', () => {
  let shallow;
  let mount;
  const defaultProps = {
    anchorEl: () => window.document.createElement('div'),
    children: <span>Hello World</span>,
    open: true,
  };

  before(() => {
    shallow = createShallow();
    // StrictModeViolation: uses Portal
    mount = createMount({ strict: false });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Popper {...defaultProps} />, () => ({
    classes: {},
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
  }));

  describe('prop: placement', () => {
    before(() => {
      document.body.setAttribute('dir', 'rtl');
    });

    after(() => {
      document.body.removeAttribute('dir');
    });

    it('should have top placement', () => {
      const renderSpy = spy();
      shallow(
        <Popper {...defaultProps} placement="top">
          {({ placement }) => {
            renderSpy(placement);
            return null;
          }}
        </Popper>,
      ).dive();
      assert.strictEqual(renderSpy.callCount, 1);
      assert.strictEqual(renderSpy.args[0][0], 'top');
    });

    [
      {
        in: 'bottom-end',
        out: 'bottom-start',
      },
      {
        in: 'bottom-start',
        out: 'bottom-end',
      },
      {
        in: 'top-end',
        out: 'top-start',
      },
      {
        in: 'top-start',
        out: 'top-end',
      },
      {
        in: 'top',
        out: 'top',
      },
    ].forEach(test => {
      it(`should flip ${test.in} when direction=rtl is used`, () => {
        const renderSpy = spy();
        shallow(
          <Popper {...defaultProps} placement={test.in}>
            {({ placement }) => {
              renderSpy(placement);
              return null;
            }}
          </Popper>,
        ).dive();
        assert.strictEqual(renderSpy.callCount, 1);
        assert.strictEqual(renderSpy.args[0][0], test.out);
      });
    });
  });

  describe('mount', () => {
    it('should mount without any issue', () => {
      const wrapper = mount(<Popper {...defaultProps} open={false} />);
      assert.strictEqual(wrapper.find('span').length, 0);
      wrapper.setProps({ open: true });
      wrapper.update();
      assert.strictEqual(wrapper.find('span').length, 1);
      assert.strictEqual(wrapper.find('span').text(), 'Hello World');
      wrapper.setProps({ open: false });
      assert.strictEqual(wrapper.find('span').length, 0);
    });

    it('should position the popper when opening', () => {
      const wrapper = mount(<Popper {...defaultProps} open={false} />);
      const instance = wrapper.find('Popper').instance();
      assert.strictEqual(instance.popper == null, true);
      wrapper.setProps({ open: true });
      assert.strictEqual(instance.popper !== null, true);
    });

    it('should not position the popper when closing', () => {
      const wrapper = mount(<Popper {...defaultProps} open />);
      const instance = wrapper.find('Popper').instance();
      assert.strictEqual(instance.popper !== null, true);
      wrapper.setProps({ open: false });
      assert.strictEqual(instance.popper, null);
    });
  });

  describe('prop: keepMounted', () => {
    describe('by default', () => {
      // Test case for https://github.com/mui-org/material-ui/issues/15180
      it('should remove the transition children in the DOM when closed whilst transition status is entering', () => {
        const children = <p>Hello World</p>;

        class OpenClose extends React.Component {
          state = {
            open: false,
          };

          handleClick = () => {
            this.setState({ open: true }, () => {
              this.setState({ open: false });
            });
          };

          render() {
            return (
              <div>
                <button type="button" onClick={this.handleClick}>
                  Toggle Tooltip
                </button>
                <Popper {...defaultProps} open={this.state.open} transition>
                  {({ TransitionProps }) => (
                    <Grow {...TransitionProps}>
                      <span>{children}</span>
                    </Grow>
                  )}
                </Popper>
              </div>
            );
          }
        }

        const wrapper = mount(<OpenClose />);
        assert.strictEqual(wrapper.contains(children), false);
        wrapper.find('button').simulate('click');
        assert.strictEqual(wrapper.contains(children), false);
      });
    });
  });

  describe('prop: transition', () => {
    it('should work', () => {
      const wrapper = mount(
        <Popper {...defaultProps} open transition>
          {({ TransitionProps }) => (
            <Grow {...TransitionProps}>
              <span>Hello World</span>
            </Grow>
          )}
        </Popper>,
      );
      const instance = wrapper.find('Popper').instance();
      assert.strictEqual(wrapper.find('span').length, 1);
      assert.strictEqual(wrapper.find('span').text(), 'Hello World');
      assert.strictEqual(instance.popper !== null, true);
      wrapper.setProps({ anchorEl: null, open: false });
      wrapper
        .find(Grow)
        .props()
        .onExited();
      assert.strictEqual(instance.popper, null);
    });
  });

  describe('prop: onExited', () => {
    it('should update the exited state', () => {
      const wrapper = mount(
        <Popper {...defaultProps} open transition>
          {({ TransitionProps }) => (
            <Grow {...TransitionProps}>
              <span>Hello World</span>
            </Grow>
          )}
        </Popper>,
      );
      wrapper.setProps({
        open: false,
      });
      wrapper
        .find(Grow)
        .props()
        .onExited();
      assert.strictEqual(wrapper.find('Popper').instance().state.exited, true);
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
      PropTypes.resetWarningCache();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('should warn if anchorEl is not valid', () => {
      mount(<Popper {...defaultProps} open anchorEl={null} />);
      assert.strictEqual(consoleErrorMock.callCount(), 1);
      assert.include(consoleErrorMock.args()[0][0], 'It should be a HTMLElement instance');
    });

    // it('should warn if anchorEl is not visible', () => {
    //   mount(<Popper {...defaultProps} open anchorEl={document.createElement('div')} />);
    //   assert.strictEqual(consoleErrorMock.callCount(), 1);
    //   assert.include(consoleErrorMock.args()[0][0], 'The node element should be visible');
    // });
  });
});
701a61dab [core] Add `strict` option to createMount (#15317)
2cc52c579 [Popper] Fix to defer setting of exited state to Transition component (#15250)
920ceebed [test] Use skip instead of testComponentPropWith: false (#15309)
ae24eea48 [core] Forward ref in Collapse, Popper and SwipeableDrawer (#15170)
7c7645e5d [test] Decouple root class from root component (#15168)
2dedcc12f [Popover] Add warning to Popover if anchorRef is not visible (#15090)
306cd79a7 [Popover][Popper] Warn when `anchorEl` is invalid (#13468)
604df9e98 [Popper] Use refs instead of findDOMNode (#14829)
import warning from 'warning';

// It should to be noted that this function isn't equivalent to `text-transform: capitalize`.
//
// A strict capitalization should uppercase the first letter of each word a the sentence.
// We only handle the first word.
export function capitalize(string) {
  if (process.env.NODE_ENV !== 'production' && typeof string !== 'string') {
    throw new Error('Material-UI: capitalize(string) expects a string argument.');
  }

  return string.charAt(0).toUpperCase() + string.slice(1);
}

export function contains(obj, pred) {
  return Object.keys(pred).every(key => obj.hasOwnProperty(key) && obj[key] === pred[key]);
}

/**
 * Safe chained function
 *
 * Will only create a new function if needed,
 * otherwise will pass back existing functions or null.
 *
 * @param {function} functions to chain
 * @returns {function|null}
 */
export function createChainedFunction(...funcs) {
  return funcs.reduce(
    (acc, func) => {
      if (func == null) {
        return acc;
      }

      warning(
        typeof func === 'function',
        'Material-UI: invalid Argument Type, must only provide functions, undefined, or null.',
      );

      return function chainedFunction(...args) {
        acc.apply(this, args);
        func.apply(this, args);
      };
    },
    () => {},
  );
}
packages/material-ui/src/utils/helpers.js:28:export function createChainedFunction(...funcs) {
packages/material-ui/src/utils/helpers.d.ts:3:export function createChainedFunction(...funcs: ChainedFunction[]): (...args: any[]) => never;
packages/material-ui/src/Radio/Radio.js:9:import { createChainedFunction } from '../utils/helpers';
packages/material-ui/src/Radio/Radio.js:34:  const onChange = createChainedFunction(onChangeProp, radioGroup && radioGroup.onChange);
packages/material-ui/src/Popover/Popover.js:13:import { createChainedFunction } from '../utils/helpers';
packages/material-ui/src/Popover/Popover.js:345:          onEntering={createChainedFunction(this.handleEntering, TransitionProps.onEntering)}
packages/material-ui/src/Snackbar/Snackbar.js:8:import { capitalize, createChainedFunction } from '../utils/helpers';
packages/material-ui/src/Snackbar/Snackbar.js:260:            onExited={createChainedFunction(this.handleExited, onExited)}
packages/material-ui/src/Modal/Modal.js:7:import { createChainedFunction } from '../utils/helpers';
packages/material-ui/src/Modal/Modal.js:222:      childProps.onEnter = createChainedFunction(this.handleEnter, children.props.onEnter);
packages/material-ui/src/Modal/Modal.js:223:      childProps.onExited = createChainedFunction(this.handleExited, children.props.onExited);

~~~

**Assistant**

~~~
The overwrite is in `handleOpen`. Next I'm checking when popper.js fires these callbacks and which other components forward these options.
~~~

#### 3. bash

~~~
cd /testbed; P=$(ls -d node_modules/popper.js packages/material-ui/node_modules/popper.js 2>/dev/null | head -1); echo $P; grep -n "onCreate\|onUpdate\|isCreated" $P/dist/umd/popper.js; grep -n "onCreate\|onUpdate\|interface\|export" $P/index.d.ts; grep -rn "PopperProps\|from.*Popper'\|popper.js'" packages/*/src --include=*.js --include=*.ts --include=*.tsx | grep -v "src/Popper/"; grep -n -A12 popperOptions docs/src/pages/demos/tooltips/CustomizedTooltips.tsx pages/api/popper.md; ls packages/material-ui/test/typescript | head -40; git diff package.json
~~~

**Result 3**

~~~
exit code 0, 0.5s
node_modules/popper.js
944:  // the first `update` will call `onCreate` callback
945:  // the other ones will call `onUpdate` callback
946:  if (!this.state.isCreated) {
947:    this.state.isCreated = true;
948:    this.options.onCreate(data);
950:    this.options.onUpdate(data);
1097: * when they are triggered. It also won't trigger `onUpdate` callback anymore,
2336: * This object is passed to modifiers and to the `onCreate` and `onUpdate` callbacks.
2399:   * @prop {onCreate}
2401:  onCreate: function onCreate() {},
2409:   * @prop {onUpdate}
2411:  onUpdate: function onUpdate() {},
2422: * @callback onCreate
2427: * @callback onUpdate
2461:      isCreated: false,
10: * popper.js 1.x. It can be removed in 2.x so that the default export is simply the Popper class
11: * and all the types / interfaces are top-level named exports.
14:  export type Position = 'top' | 'right' | 'bottom' | 'left';
16:  export type Placement = 'auto-start'
32:  export type Boundary = 'scrollParent' | 'viewport' | 'window';
34:  export type Behavior = 'flip' | 'clockwise' | 'counterclockwise';
36:  export type ModifierFn = (data: Data, options: Object) => Data;
38:  export interface Attributes {
43:  export interface Padding {
50:  export interface BaseModifier {
56:  export interface Modifiers {
91:  export interface Offset {
98:  export interface Data {
119:  export interface PopperOptions {
126:    onCreate?(data: Data): void;
128:    onUpdate?(data: Data): void;
131:  export interface ReferenceObject {
139:// Re-export types in the Popper namespace so that they can be accessed as top-level named exports.
140:// These re-exports should be removed in 2.x when the "declare namespace Popper" syntax is removed.
141:export type Position = Popper.Position;
142:export type Placement = Popper.Placement;
143:export type Boundary = Popper.Boundary;
144:export type Behavior = Popper.Behavior;
145:export type ModifierFn = Popper.ModifierFn;
146:export type BaseModifier = Popper.BaseModifier;
147:export type Modifiers = Popper.Modifiers;
148:export type Offset = Popper.Offset;
149:export type Data = Popper.Data;
150:export type PopperOptions = Popper.PopperOptions;
151:export type ReferenceObject = Popper.ReferenceObject;
173:export default Popper;
packages/material-ui/src/index.d.ts:182:export { default as Popper } from './Popper';
packages/material-ui/src/index.js:85:export { default as Popper } from './Popper';
packages/material-ui/src/Tooltip/Tooltip.test.js:7:import Popper from '../Popper';
packages/material-ui/src/Tooltip/Tooltip.js:10:import Popper from '../Popper';
packages/material-ui/src/Tooltip/Tooltip.js:93:    PopperProps,
packages/material-ui/src/Tooltip/Tooltip.js:352:        {...PopperProps}
packages/material-ui/src/Tooltip/Tooltip.js:465:  PopperProps: PropTypes.object,
packages/material-ui/src/Tooltip/Tooltip.d.ts:33:  PopperProps?: object;
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx:128:          popperOptions: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-129-            modifiers: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-130-              arrow: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-131-                enabled: Boolean(arrowRef),
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-132-                element: arrowRef,
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-133-              },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-134-            },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-135-          },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-136-        }}
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-137-      >
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-138-        <Button className={classes.button}>Arrow</Button>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-139-      </Tooltip>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-140-      <Tooltip
--
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx:156:          popperOptions: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-157-            modifiers: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-158-              arrow: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-159-                enabled: Boolean(arrowRef),
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-160-                element: arrowRef,
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-161-              },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-162-            },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-163-          },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-164-        }}
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-165-      >
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-166-        <Button className={classes.button}>Bootstrap</Button>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-167-      </Tooltip>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-168-      <Tooltip
--
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx:174:          popperOptions: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-175-            modifiers: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-176-              arrow: {
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-177-                enabled: Boolean(arrowRef),
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-178-                element: arrowRef,
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-179-              },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-180-            },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-181-          },
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-182-        }}
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-183-        title={
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-184-          <React.Fragment>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-185-            <Typography color="inherit">Tooltip with HTML</Typography>
docs/src/pages/demos/tooltips/CustomizedTooltips.tsx-186-            <em>{"And here's"}</em> <b>{'some'}</b> <u>{'amazing content'}</u>.{' '}
--
pages/api/popper.md:29:| <span class="prop-name">popperOptions</span> | <span class="prop-type">object</span> |  | Options provided to the [`popper.js`](https://github.com/FezVrasta/popper.js) instance. |
pages/api/popper.md-30-| <span class="prop-name">transition</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | Help supporting a react-transition-group/Transition component. |
pages/api/popper.md-31-
pages/api/popper.md-32-The `ref` is forwarded to the root element.
pages/api/popper.md-33-
pages/api/popper.md-34-Any other properties supplied will be provided to the root element (native element).
pages/api/popper.md-35-
pages/api/popper.md-36-## Demos
pages/api/popper.md-37-
pages/api/popper.md-38-- [Autocomplete](/demos/autocomplete/)
pages/api/popper.md-39-- [Menus](/demos/menus/)
pages/api/popper.md-40-- [Popper](/utils/popper/)
pages/api/popper.md-41-
OverridableComponent.spec.tsx
colors.spec.ts
components.spec.tsx
hoc-interop.spec.tsx
styles.spec.tsx
stylingComparison.spec.tsx
diff --git a/package.json b/package.json
index 0fc9b8282..678e089a5 100644
--- a/package.json
+++ b/package.json
@@ -76,14 +76,19 @@
     "@emotion/core": "^10.0.0",
     "@emotion/styled": "^10.0.0",
     "@trendmicro/react-interpolate": "0.5.5",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.8.10",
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

~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui/src/Popper/Popper.test.js",
 "old": "  describe('prop: keepMounted', () => {",
 "new": "  describe('prop: popperOptions', () => {\n    it('should call onCreate and onUpdate with the popper.js data', done => {\n      const handleCreate = spy(data => {\n        data.instance.update();\n      });\n      const popperOptions = {\n        onCreate: handleCreate,\n        onUpdate: data => {\n          assert.strictEqual(handleCreate.callCount, 1);\n          assert.strictEqual(handleCreate.args[0][0].placement, 'top');\n          assert.strictEqual(data.placement, 'top');\n          done();\n        },\n      };\n      mount(<Popper {...defaultProps} popperOptions={popperOptions} placement=\"top\" />);\n    });\n\n    ['onCreate', 'onUpdate'].forEach(name => {\n      it(`should keep updating the placement when ${name} is provided`, () => {\n        const callback = spy();\n        const wrapper = mount(<Popper {...defaultProps} popperOptions={{ [name]: callback }} />);\n        const instance = wrapper.find('Popper').instance();\n        const data = { placement: 'left' };\n        callback.resetHistory();\n        instance.popper.options[name](data);\n        assert.strictEqual(instance.state.placement, 'left');\n        assert.strictEqual(callback.callCount, 1);\n        assert.strictEqual(callback.args[0][0], data);\n      });\n\n      it(`should update the placement when ${name} is not provided`, () => {\n        [undefined, {}, { [name]: undefined }, { [name]: null }].forEach(popperOptions => {\n          const wrapper = mount(<Popper {...defaultProps} popperOptions={popperOptions} />);\n          const instance = wrapper.find('Popper').instance();\n          instance.popper.options[name]({ placement: 'left' });\n          assert.strictEqual(instance.state.placement, 'left');\n        });\n      });\n    });\n  });\n\n  describe('prop: keepMounted', () => {"
}
~~~

**Result 4**

~~~
Edited packages/material-ui/src/Popper/Popper.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Popper/Popper.test.js 2>&1 | tail -70
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 95.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․!!․!․․․․․

  19 passing (3s)
  3 failing

  1) <Popper />
       prop: popperOptions
         should call onCreate and onUpdate with the popper.js data:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popper/Popper.test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) <Popper />
       prop: popperOptions
         should keep updating the placement when onCreate is provided:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Popper/Popper.test.js:153:16)
      at processImmediate (node:internal/timers:466:21)

  3) <Popper />
       prop: popperOptions
         should keep updating the placement when onUpdate is provided:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Popper/Popper.test.js:153:16)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new tests fail for the issue's reason: the user's callbacks never fire. For the fix I'll use the project's `createChainedFunction`, as Popover, Snackbar and Modal do.
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Popper/Popper.js",
 "old": "      onCreate: this.handlePopperUpdate,\n      onUpdate: this.handlePopperUpdate,",
 "new": "      onCreate: createChainedFunction(this.handlePopperUpdate, popperOptions.onCreate),\n      onUpdate: createChainedFunction(this.handlePopperUpdate, popperOptions.onUpdate),"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Popper/Popper.js (1 replacement(s)).
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Popper/Popper.js",
 "old": "import { setRef, withForwardedRef } from '../utils';\n",
 "new": "import { setRef, withForwardedRef } from '../utils';\nimport { createChainedFunction } from '../utils/helpers';\n"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Popper/Popper.js (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Popper/Popper.test.js packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | tail -40; npx eslint packages/material-ui/src/Popper\ncat > /tmp/popper-issue.tsx <<'E'\nimport * as React from 'react';\nimport Popper from '/testbed/packages/material-ui/src/Popper';\nconst a = <Popper open popperOptions={{ onUpdate: data => console.log(data) }}>x</Popper>;\nE\ncp /tmp/popper-issue.tsx packages/material-ui/test/typescript/zz.spec.tsx; cd packages/material-ui; cat tsconfig.json; grep '\"typescript' package.json; npx tsc -p tsconfig.json --noEmit 2>&1 | grep -n \"zz.spec\\|Popper\" ; rm test/typescript/zz.spec.tsx; git status --short",
 "timeout_s": 400
}
~~~

**Result 8**

~~~
exit code 0, 16.7s
         should raise a warning when we are uncontrolled and can not listen to events:

      should call console.error
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:251:14)
      at processImmediate (node:internal/timers:466:21)

  21) <Tooltip />
       prop: interactive
         should keep the overlay open if the popper element is hovered:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.simulate (node_modules/enzyme/build/ReactWrapper.js:952:21)
      at Context.simulate (packages/material-ui/src/Tooltip/Tooltip.test.js:281:16)
      at processImmediate (node:internal/timers:466:21)

  22) <Tooltip />
       forward
         should forward properties to the child element:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.props (node_modules/enzyme/build/ReactWrapper.js:1013:21)
      at Context.props (packages/material-ui/src/Tooltip/Tooltip.test.js:300:45)
      at processImmediate (node:internal/timers:466:21)

  23) <Tooltip />
       forward
         should respect the properties priority:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.props (node_modules/enzyme/build/ReactWrapper.js:1013:21)
      at Context.props (packages/material-ui/src/Tooltip/Tooltip.test.js:309:45)
      at processImmediate (node:internal/timers:466:21)



{
  "extends": "../../tsconfig",
  "compilerOptions": {
    "baseUrl": "../../",
    "paths": {
      "@material-ui/core": ["packages/material-ui/src"],
      "@material-ui/core/*": ["packages/material-ui/src/*"],
      "@material-ui/lab": ["packages/material-ui-lab/src"],
      "@material-ui/lab/*": ["packages/material-ui-lab/src/*"],
      "jss": ["node_modules/@types/jss"]
    }
  },
  "include": ["src", "test"]
}
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""
 M ../../package.json
 M src/Popper/Popper.js
 M src/Popper/Popper.test.js
 M ../../yarn.lock
?? ../../custom-reporter.js

~~~

**Assistant**

~~~
The Popper cases aren't visible in that output, and Tooltip has 23 failures. I'll run each separately, and compare Tooltip with a clean copy of HEAD outside the repo.
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; export NODE_ENV=test; npx mocha --exit packages/material-ui/src/Popper/Popper.test.js 2>&1 | tail -15\necho ==== TOOLTIP now; npx mocha --exit packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | grep -A3 \"passing\"\nmkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules\n[ -d packages/material-ui/node_modules ] && ln -s /testbed/packages/material-ui/node_modules /tmp/base/packages/material-ui/node_modules\ncd /tmp/base; echo ==== TOOLTIP base; npx mocha --exit packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | grep -A3 \"passing\"",
 "timeout_s": 300
}
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; npx tsc -p packages/material-ui/tsconfig.json --noEmit > /tmp/tsc.txt 2>&1; echo exit $?; wc -l /tmp/tsc.txt; grep -v \"^ \" /tmp/tsc.txt | cut -c1-160 | head -8; grep -c \"Popper\" /tmp/tsc.txt; grep -n \"strict\\|noImplicit\" tsconfig.json\ncat > /tmp/i.ts <<'E'\ninterface P { popperOptions?: object }\nexport const p: P = { popperOptions: { onUpdate: data => console.log(data) } };\nE\nnpx tsc --noEmit --strict --types node --lib es2015,dom /tmp/i.ts | grep /i.ts",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 17.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․

  22 passing (794ms)

==== TOOLTIP now
  0 passing (276ms)
  27 failing

  1) <Tooltip />
==== TOOLTIP base
  0 passing (325ms)
  27 failing

  1) <Tooltip />

~~~

**Result 10**

~~~
exit code 0, 14.2s
exit 1
1105 /tmp/tsc.txt
node_modules/@types/chai/index.d.ts(363,29): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(363,36): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(372,29): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(372,32): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(372,35): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(389,28): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(389,31): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(405,58): error TS1005: ';' expected.
0
9:    "strict": true,
../tmp/i.ts(2,50): error TS7006: Parameter 'data' implicitly has an 'any' type.

~~~

**Solver note**

~~~
The runtime fix works, but `popperOptions?: object` rejects the issue's snippet under strict TypeScript, so I'm typing just the two callbacks and leaving the other options loose.


~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Popper/Popper.d.ts",
 "old": "  popperOptions?: object;",
 "new": "  popperOptions?: object & Pick<PopperOptions, 'onCreate' | 'onUpdate'>;"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Popper/Popper.d.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Popper/Popper.d.ts",
 "old": "import { ReferenceObject } from 'popper.js';",
 "new": "import { PopperOptions, ReferenceObject } from 'popper.js';"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Popper/Popper.d.ts (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; mkdir /tmp/tt; cat > /tmp/tt/a.tsx <<'E'\nimport * as React from 'react';\nimport Popper, { PopperProps } from '@material-ui/core/Popper';\nconst loose: object = {};\nconst el: HTMLElement | null = null;\nexport const a = [\n  <Popper open popperOptions={{ onUpdate: data => console.log(data.placement) }}>x</Popper>,\n  <Popper open popperOptions={{ onCreate: data => console.log(data.placement), modifiers: { arrow: { element: el } } }}>x</Popper>,\n  <Popper open popperOptions={loose}>x</Popper>,\n  <Popper open popperOptions={{ positionFixed: true, custom: 1 }}>x</Popper>,\n  <Popper open popperOptions={{}}>x</Popper>,\n];\nexport const bad: PopperProps['popperOptions'] = { onCreate: 1 };\nE\ncat > /tmp/tt/tsconfig.json <<'E'\n{\"extends\":\"/testbed/tsconfig.json\",\"compilerOptions\":{\"noEmit\":true,\"types\":[],\"skipLibCheck\":true,\"baseUrl\":\"/testbed\",\"paths\":{\"@material-ui/core\":[\"packages/material-ui/src\"],\"@material-ui/core/*\":[\"packages/material-ui/src/*\"],\"jss\":[\"node_modules/@types/jss\"],\"*\":[\"node_modules/@types/*\",\"node_modules/*\"]}},\"files\":[\"a.tsx\"]}\nE\nnpx tsc -p /tmp/tt/tsconfig.json > /tmp/tt/out 2>&1; grep -v '^ ' /tmp/tt/out | cut -c1-200 | head -20; echo ---; grep -c . /tmp/tt/out\nnpx tsc -p packages/material-ui/tsconfig.json --noEmit 2>&1 | diff - /tmp/tsc.txt && echo same-as-before\nnpx tslint -p packages/material-ui/tsconfig.json packages/material-ui/src/Popper/Popper.d.ts; npx prettier --check packages/material-ui/src/Popper/* ; git diff packages; rm -rf /tmp/base /tmp/tt; git status --short",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 17.6s
node_modules/@types/prop-types/index.d.ts(102,39): error TS1005: ',' expected.
node_modules/@types/prop-types/index.d.ts(102,40): error TS1005: ',' expected.
---
2
same-as-before
Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Popper/Popper.d.ts b/packages/material-ui/src/Popper/Popper.d.ts
index 23ca7c4b5..8370c6654 100644
--- a/packages/material-ui/src/Popper/Popper.d.ts
+++ b/packages/material-ui/src/Popper/Popper.d.ts
@@ -1,5 +1,5 @@
 import * as React from 'react';
-import { ReferenceObject } from 'popper.js';
+import { PopperOptions, ReferenceObject } from 'popper.js';
 import { PortalProps } from '../Portal';
 import { TransitionProps } from '../transitions/transition';

@@ -32,7 +32,7 @@ export interface PopperProps extends React.HTMLAttributes<HTMLDivElement> {
   modifiers?: object;
   open: boolean;
   placement?: PopperPlacementType;
-  popperOptions?: object;
+  popperOptions?: object & Pick<PopperOptions, 'onCreate' | 'onUpdate'>;
 }

 declare const Popper: React.ComponentType<PopperProps>;
diff --git a/packages/material-ui/src/Popper/Popper.js b/packages/material-ui/src/Popper/Popper.js
index ce37362db..003013cef 100644
--- a/packages/material-ui/src/Popper/Popper.js
+++ b/packages/material-ui/src/Popper/Popper.js
@@ -4,6 +4,7 @@ import PopperJS from 'popper.js';
 import { chainPropTypes } from '@material-ui/utils';
 import Portal from '../Portal';
 import { setRef, withForwardedRef } from '../utils';
+import { createChainedFunction } from '../utils/helpers';

 function flipPlacement(placement) {
   const direction = (typeof window !== 'undefined' && document.body.getAttribute('dir')) || 'ltr';
@@ -96,8 +97,8 @@ class Popper extends React.Component {
       },
       // We could have been using a custom modifier like react-popper is doing.
       // But it seems this is the best public API for this use case.
-      onCreate: this.handlePopperUpdate,
-      onUpdate: this.handlePopperUpdate,
+      onCreate: createChainedFunction(this.handlePopperUpdate, popperOptions.onCreate),
+      onUpdate: createChainedFunction(this.handlePopperUpdate, popperOptions.onUpdate),
     });
   };

diff --git a/packages/material-ui/src/Popper/Popper.test.js b/packages/material-ui/src/Popper/Popper.test.js
index 6723a8f4c..4dd5b44ae 100644
--- a/packages/material-ui/src/Popper/Popper.test.js
+++ b/packages/material-ui/src/Popper/Popper.test.js
@@ -124,6 +124,47 @@ describe('<Popper />', () => {
     });
   });

+  describe('prop: popperOptions', () => {
+    it('should call onCreate and onUpdate with the popper.js data', done => {
+      const handleCreate = spy(data => {
+        data.instance.update();
+      });
+      const popperOptions = {
+        onCreate: handleCreate,
+        onUpdate: data => {
+          assert.strictEqual(handleCreate.callCount, 1);
+          assert.strictEqual(handleCreate.args[0][0].placement, 'top');
+          assert.strictEqual(data.placement, 'top');
+          done();
+        },
+      };
+      mount(<Popper {...defaultProps} popperOptions={popperOptions} placement="top" />);
+    });
+
+    ['onCreate', 'onUpdate'].forEach(name => {
+      it(`should keep updating the placement when ${name} is provided`, () => {
+        const callback = spy();
+        const wrapper = mount(<Popper {...defaultProps} popperOptions={{ [name]: callback }} />);
+        const instance = wrapper.find('Popper').instance();
+        const data = { placement: 'left' };
+        callback.resetHistory();
+        instance.popper.options[name](data);
+        assert.strictEqual(instance.state.placement, 'left');
+        assert.strictEqual(callback.callCount, 1);
+        assert.strictEqual(callback.args[0][0], data);
+      });
+
+      it(`should update the placement when ${name} is not provided`, () => {
+        [undefined, {}, { [name]: undefined }, { [name]: null }].forEach(popperOptions => {
+          const wrapper = mount(<Popper {...defaultProps} popperOptions={popperOptions} />);
+          const instance = wrapper.find('Popper').instance();
+          instance.popper.options[name]({ placement: 'left' });
+          assert.strictEqual(instance.state.placement, 'left');
+        });
+      });
+    });
+  });
+
   describe('prop: keepMounted', () => {
     describe('by default', () => {
       // Test case for https://github.com/mui-org/material-ui/issues/15180
 M package.json
 M packages/material-ui/src/Popper/Popper.d.ts
 M packages/material-ui/src/Popper/Popper.js
 M packages/material-ui/src/Popper/Popper.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Solver note**

~~~
The type probe's deliberately wrong line went unreported because `tsc` stops at syntax errors in too-new `@types/*` packages, so that check proved nothing. I'm asking the compiler API for semantic errors directly next.


~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; mkdir /tmp/tt; cat > /tmp/tt/a.tsx <<'E'\nimport * as React from 'react';\nimport Popper, { PopperProps } from '@material-ui/core/Popper';\nconst loose: object = {};\nconst el = null as HTMLElement | null;\nexport const a = [\n  <Popper open popperOptions={{ onUpdate: data => console.log(data) }}>x</Popper>,\n  <Popper open popperOptions={{ onCreate: data => console.log(data.placement), modifiers: { arrow: { element: el } } }}>x</Popper>,\n  <Popper open popperOptions={loose}>x</Popper>,\n  <Popper open popperOptions={{ positionFixed: true, custom: 1 }}>x</Popper>,\n  <Popper open popperOptions={{}}>x</Popper>,\n];\nexport const bad1: PopperProps['popperOptions'] = { onCreate: 1 };\nexport const bad2: PopperProps['popperOptions'] = { onUpdate: d => d.nope };\nE\ncat > /tmp/tt/run.js <<'E'\nconst ts=require('/testbed/node_modules/typescript');\nconst c=ts.parseJsonConfigFileContent(ts.readConfigFile('/testbed/packages/material-ui/tsconfig.json',ts.sys.readFile).config,ts.sys,'/testbed/packages/material-ui');\nconst show=d=>console.log(d.file&&d.file.fileName,d.file&&d.file.getLineAndCharacterOfPosition(d.start).line+1,ts.flattenDiagnosticMessageText(d.messageText,'\\n').slice(0,250));\nlet o={...c.options,noEmit:true,paths:{...c.options.paths,react:['node_modules/@types/react'],'popper.js':['node_modules/popper.js']},baseUrl:'/testbed',typeRoots:['/testbed/node_modules/@types']};\nlet p=ts.createProgram(['/tmp/tt/a.tsx'],o);\np.getSemanticDiagnostics(p.getSourceFile('/tmp/tt/a.tsx')).forEach(show);\nconsole.log('--- package');\np=ts.createProgram(c.fileNames,c.options);\nlet n=0;for(const f of p.getSourceFiles()){if(!/packages\\/material-ui\\/(src|test)/.test(f.fileName))continue;n++;const d=p.getSemanticDiagnostics(f);if(/Popper|Tooltip/.test(f.fileName))console.log(f.fileName,d.length);d.slice(0,2).forEach(show)}\nconsole.log(n,'files');\nE\nnode /tmp/tt/run.js | cut -c1-260 | head -60; rm -rf /tmp/tt",
 "timeout_s": 300
}
~~~

**Result 14**

~~~
exit code 0, 14.3s
/tmp/tt/a.tsx 12 Type '{ onCreate: number; }' is not assignable to type 'object & Pick<PopperOptions, "onCreate" | "onUpdate">'.
  Type '{ onCreate: number; }' is not assignable to type 'Pick<PopperOptions, "onCreate" | "onUpdate">'.
    Types of property 'onCreate'
/tmp/tt/a.tsx 13 Property 'nope' does not exist on type 'Data'.
--- package
/testbed/packages/material-ui/src/Tooltip/Tooltip.d.ts 0
/testbed/packages/material-ui/src/Tooltip/index.d.ts 0
/testbed/packages/material-ui/src/Popper/Popper.d.ts 0
/testbed/packages/material-ui/src/Popper/index.d.ts 0
/testbed/packages/material-ui/src/Button/Button.spec.tsx 77 Type '{ children: string; component: ForwardRefExoticComponent<{ x?: number | undefined; } & RefAttributes<HTMLDivElement>>; onClick: { (message?: any, ...optionalParams: any[]): void; (message?: any,
/testbed/packages/material-ui/src/ListItem/ListItem.spec.tsx 11 Type 'boolean' is not assignable to type 'true'.
/testbed/packages/material-ui/src/styles/createPalette.spec.ts 20 Type 'SimplePaletteColorOptions' has no properties in common with type 'Partial<Color>'.
/testbed/packages/material-ui/src/styles/createPalette.spec.ts 22 Argument of type 'PaletteColorOptions' is not assignable to parameter of type 'Partial<Color>'.
  Type 'SimplePaletteColorOptions' has no properties in common with type 'Partial<Color>'.
/testbed/packages/material-ui/src/withMobileDialog/withMobileDialog.spec.tsx 25 Type '{ title: string; }' is missing the following properties from type 'Pick<SimpleProps, "width" | "title" | "fullScreen">': width, fullScreen
/testbed/packages/material-ui/test/typescript/OverridableComponent.spec.tsx 103 Type '{ component: ComponentType<MyOverrideProps>; ref: () => void; }' is not assignable to type '(IntrinsicAttributes & { component: ComponentType<MyOverrideProps>; } & { numberPr
/testbed/packages/material-ui/test/typescript/OverridableComponent.spec.tsx 106 Type '{ numberProp: number; bad: string; }' is not assignable to type '(IntrinsicAttributes & { numberProp: number; inconsistentProp?: string | undefined; } & CommonProps<{ props:
/testbed/packages/material-ui/test/typescript/components.spec.tsx 149 Type '{ component: ForwardRefExoticComponent<{ x?: number | undefined; } & RefAttributes<HTMLDivElement>>; onClick: { (message?: any, ...optionalParams: any[]): void; (message?: any, ...opti
/testbed/packages/material-ui/test/typescript/components.spec.tsx 599 Type 'false' is not assignable to type 'true | undefined'.
/testbed/packages/material-ui/test/typescript/hoc-interop.spec.tsx 25 Type '{ InputProps: { classes: { inputAdornedStart: string; }; }; }' is not assignable to type '(IntrinsicAttributes & StandardTextFieldProps & { children?: ReactNode; }) | (IntrinsicAttribu
/testbed/packages/material-ui/test/typescript/hoc-interop.spec.tsx 32 Type '{ InputProps: { classes: { inputAdornedStart: string; }; }; }' is not assignable to type '(IntrinsicAttributes & { color?: string | undefined; margin?: "normal" | "none" | "dense" | un
/testbed/packages/material-ui/test/typescript/styles.spec.tsx 162 Expected 1-4 arguments, but got 5.
/testbed/packages/material-ui/test/typescript/styles.spec.tsx 185 Property 'theme' is missing in type '{}' but required in type 'Pick<AllTheProps, "theme">'.
309 files

~~~

**Assistant**

~~~
`popperOptions.onCreate` and `popperOptions.onUpdate` now fire with the Popper.js data. The wrapper was replacing them with its own handler.

**Changes in `packages/material-ui/src/Popper`**
- **`Popper.js`**: the internal handler and your callback are now chained, using the same `createChainedFunction` helper as Popover, Snackbar and Modal. The internal handler runs first, so the `placement` passed to the children stays in sync. Tooltip's `PopperProps={{ popperOptions }}` goes through the same code.
- **`Popper.d.ts`**: the two callbacks are now typed. With the old `object` type, the issue's own snippet failed in strict TypeScript because `data` was an implicit `any`. All other options are as loosely typed as before.

**Checks**
- **Popper tests:** all 22 pass. The new ones cover both callbacks firing, placement still updating, and missing, `undefined` or `null` callbacks. The ones that expect the callbacks to fire failed before the fix.
- **Types:** plain `tsc` stops early here because some installed `@types` packages are too new for TypeScript 3.2, so I checked through the compiler API. The issue's snippet compiles, wrong callback types are rejected, and the Popper and Tooltip type files have no errors. Some spec files for other components do report type errors, but none involve Popper.
- **Tooltip tests:** all 27 fail when run in this environment, and they fail the same way on a clean copy of the original code. So the tests say nothing about Tooltip with this change.

**Inline `popperOptions`:** Popper rebuilds its Popper.js instance whenever the `popperOptions` object changes, as it did before. With an inline object, each parent re-render therefore fires `onCreate` again. If `onCreate` sets state in the parent, for example to store the popup's dimensions, keep the options object stable to avoid a render loop.
~~~

Session completed.
