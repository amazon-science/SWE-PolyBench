# mui__material-ui-15526

Local evaluation result: resolved.

Submitted patch SHA-256: `c209e162d9fc648210dd14c53358b48b6e663d35a7502c039c10814a2f245e2f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | grep -n '"' | head -60; grep -rln "TransitionGroup\|react-transition-group\|useForkRef\|setRef\|RootRef" packages/*/src docs/src --include=*.js --include=*.ts --include=*.tsx --include=*.md; cat packages/material-ui/src/Zoom/Zoom.js packages/material-ui/src/Zoom/Zoom.test.js
~~~

**Result 1**

~~~
exit code 0, 0.6s
6ef44f1cf [ButtonBase] Use fork of focus-visible polyfill (#15484)
c867c5f12 [docs] Updated v3 Migration guide (#15518)
4feca34ed [core] Add ref prop to transition components (#15520)
8c5a1cabf [docs] Migrate more demos to hooks (#15494)
ff156c864 [TableCell] Fix TypeScript declaration of the 'padding' prop (#15516)
 M package.json
 M yarn.lock
?? custom-reporter.js
2:  "name": "@material-ui/workspace",
3:  "version": "4.0.0-beta.0",
4:  "private": true,
5:  "author": "Material-UI Team",
6:  "description": "Material-UI's workspace package",
7:  "keywords": [
8:    "react",
9:    "react-component",
10:    "material design",
11:    "material-ui"
13:  "repository": {
14:    "type": "git",
15:    "url": "https://github.com/mui-org/material-ui.git"
17:  "license": "MIT",
18:  "bugs": {
19:    "url": "https://github.com/mui-org/material-ui/issues"
21:  "homepage": "https://material-ui.com/",
22:  "scripts": {
23:    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN",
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
39:    "jsonlint": "yarn --silent jsonlint:files | xargs -n1 jsonlint -q -c && echo \"jsonlint: no lint errors\"",
40:    "jsonlint:files": "find . -name \"*.json\" | grep -v -f .eslintignore",
41:    "lint": "eslint . --cache --report-unused-disable-directives",
42:    "lint:ci": "eslint . --report-unused-disable-directives",
43:    "lint:fix": "eslint . --cache --fix",
44:    "prettier": "yarn babel-node ./scripts/prettier.js",
45:    "prettier:all": "yarn babel-node ./scripts/prettier.js write",
46:    "size:snapshot": "node scripts/sizeSnapshot/create",
47:    "size:why": "size-limit --why packages/material-ui/build/index.js",
48:    "start": "yarn docs:dev",
49:    "test": "yarn lint && yarn typescript && yarn test:coverage",
50:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
52:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
53:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
54:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
55:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
56:    "test:watch": "yarn test:unit --watch",
57:    "typescript": "lerna run typescript && yarn docs:typescript:check"
59:  "peerDependencies": {
60:    "react": "*",
61:    "react-dom": "*"
63:  "devDependencies": {
64:    "@babel/cli": "^7.2.0",
65:    "@babel/core": "^7.2.2",
66:    "@babel/node": "^7.2.2",
packages/material-ui-lab/src/Slider/Slider.js
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts
packages/material-ui-lab/src/SpeedDial/SpeedDial.js
packages/material-ui/src/utils/reactHelpers.d.ts
packages/material-ui/src/utils/reactHelpers.test.js
packages/material-ui/src/utils/reactHelpers.js
packages/material-ui/src/Collapse/Collapse.js
packages/material-ui/src/Popper/Popper.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/InputBase/InputBase.js
packages/material-ui/src/InputBase/Textarea.js
packages/material-ui/src/GridListTile/GridListTile.test.js
packages/material-ui/src/Zoom/Zoom.test.js
packages/material-ui/src/Zoom/Zoom.js
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js
packages/material-ui/src/Chip/Chip.js
packages/material-ui/src/RootRef/index.d.ts
packages/material-ui/src/RootRef/index.js
packages/material-ui/src/RootRef/RootRef.d.ts
packages/material-ui/src/RootRef/RootRef.test.js
packages/material-ui/src/RootRef/RootRef.js
packages/material-ui/src/index.js
packages/material-ui/src/ListItem/ListItem.js
packages/material-ui/src/Menu/Menu.js
packages/material-ui/src/Tooltip/Tooltip.test.js
packages/material-ui/src/Tooltip/Tooltip.js
packages/material-ui/src/ButtonBase/ButtonBase.js
packages/material-ui/src/ButtonBase/Ripple.js
packages/material-ui/src/ButtonBase/TouchRipple.js
packages/material-ui/src/Fade/Fade.js
packages/material-ui/src/Fade/Fade.test.js
packages/material-ui/src/Select/SelectInput.js
packages/material-ui/src/Modal/TrapFocus.js
packages/material-ui/src/Modal/Modal.js
packages/material-ui/src/MenuList/MenuList.js
packages/material-ui/src/Grow/Grow.js
packages/material-ui/src/Slide/Slide.test.js
packages/material-ui/src/Slide/Slide.js
packages/material-ui/src/RadioGroup/RadioGroup.js
packages/material-ui/src/transitions/transition.d.ts
docs/src/modules/utils/generateMarkdown.js
docs/src/pages/getting-started/faq/faq-ja.md
docs/src/pages/getting-started/faq/faq-zh.md
docs/src/pages/getting-started/faq/faq-pt.md
docs/src/pages/getting-started/faq/faq-ru.md
docs/src/pages/getting-started/faq/faq-de.md
docs/src/pages/getting-started/faq/faq-es.md
docs/src/pages/getting-started/faq/faq-fr.md
// @inheritedComponent Transition

import React from 'react';
import PropTypes from 'prop-types';
import { Transition } from 'react-transition-group';
import { duration } from '../styles/transitions';
import withTheme from '../styles/withTheme';
import { reflow, getTransitionProps } from '../transitions/utils';
import { useForkRef } from '../utils/reactHelpers';

const styles = {
  entering: {
    transform: 'scale(1)',
  },
  entered: {
    transform: 'scale(1)',
  },
};

/**
 * The Zoom transition can be used for the floating variant of the
 * [Button](https://material-ui.com/demos/buttons/#floating-action-buttons) component.
 * It uses [react-transition-group](https://github.com/reactjs/react-transition-group) internally.
 */
const Zoom = React.forwardRef(function Zoom(props, ref) {
  const { children, in: inProp, onEnter, onExit, style, theme, ...other } = props;
  const handleRef = useForkRef(children.ref, ref);

  const handleEnter = node => {
    reflow(node); // So the animation always start from the start.

    const transitionProps = getTransitionProps(props, {
      mode: 'enter',
    });
    node.style.webkitTransition = theme.transitions.create('transform', transitionProps);
    node.style.transition = theme.transitions.create('transform', transitionProps);

    if (onEnter) {
      onEnter(node);
    }
  };

  const handleExit = node => {
    const transitionProps = getTransitionProps(props, {
      mode: 'exit',
    });
    node.style.webkitTransition = theme.transitions.create('transform', transitionProps);
    node.style.transition = theme.transitions.create('transform', transitionProps);

    if (onExit) {
      onExit(node);
    }
  };

  return (
    <Transition appear in={inProp} onEnter={handleEnter} onExit={handleExit} {...other}>
      {(state, childProps) => {
        return React.cloneElement(children, {
          style: {
            transform: 'scale(0)',
            visibility: state === 'exited' && !inProp ? 'hidden' : undefined,
            ...styles[state],
            ...style,
            ...children.props.style,
          },
          ref: handleRef,
          ...childProps,
        });
      }}
    </Transition>
  );
});

Zoom.propTypes = {
  /**
   * A single child content element.
   */
  children: PropTypes.element,
  /**
   * If `true`, the component will transition in.
   */
  in: PropTypes.bool,
  /**
   * @ignore
   */
  onEnter: PropTypes.func,
  /**
   * @ignore
   */
  onExit: PropTypes.func,
  /**
   * @ignore
   */
  style: PropTypes.object,
  /**
   * @ignore
   */
  theme: PropTypes.object.isRequired,
  /**
   * The duration for the transition, in milliseconds.
   * You may specify a single timeout for all transitions, or individually with an object.
   */
  timeout: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({ enter: PropTypes.number, exit: PropTypes.number }),
  ]),
};

Zoom.defaultProps = {
  timeout: {
    enter: duration.enteringScreen,
    exit: duration.leavingScreen,
  },
};

export default withTheme(Zoom);
import React from 'react';
import { assert } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import { createMount, describeConformance } from '@material-ui/core/test-utils';
import Zoom from './Zoom';

describe('<Zoom />', () => {
  let mount;

  before(() => {
    // StrictModeViolation: uses react-transition-group
    mount = createMount({ strict: false });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(
    <Zoom in>
      <div />
    </Zoom>,
    () => ({
      classes: {},
      inheritComponent: 'Transition',
      mount,
      skip: ['componentProp', 'refForwarding'],
    }),
  );

  describe('transition lifecycle', () => {
    let clock;
    let wrapper;
    let child;

    const handleEnter = spy();
    const handleEntering = spy();
    const handleEntered = spy();
    const handleExit = spy();
    const handleExiting = spy();
    const handleExited = spy();

    before(() => {
      clock = useFakeTimers();
      wrapper = mount(
        <Zoom
          onEnter={handleEnter}
          onEntering={handleEntering}
          onEntered={handleEntered}
          onExit={handleExit}
          onExiting={handleExiting}
          onExited={handleExited}
        >
          <div id="test" />
        </Zoom>,
      );
      child = wrapper.find('#test');
    });

    after(() => {
      clock.restore();
    });

    describe('in', () => {
      before(() => {
        wrapper.setProps({ in: true });
      });

      describe('handleEnter()', () => {
        it('should call handleEnter()', () => {
          assert.strictEqual(handleEnter.callCount, 1);
          assert.strictEqual(handleEnter.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.match(
            handleEnter.args[0][0].style.transition,
            /transform 225ms cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?/,
          );
        });
      });

      describe('handleEntering()', () => {
        it('should call handleEntering()', () => {
          assert.strictEqual(handleEntering.callCount, 1);
          assert.strictEqual(handleEntering.args[0][0], child.instance());
        });
      });

      describe('handleEntered()', () => {
        it('should call handleEntered()', () => {
          clock.tick(1000);
          assert.strictEqual(handleEntered.callCount, 1);
          assert.strictEqual(handleEntered.args[0][0], child.instance());
        });
      });
    });

    describe('out', () => {
      before(() => {
        wrapper.setProps({ in: true });
        wrapper.setProps({ in: false });
      });

      describe('handleExit()', () => {
        it('should call handleExit()', () => {
          assert.strictEqual(handleExit.callCount, 1);
          assert.strictEqual(handleExit.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.match(
            handleExit.args[0][0].style.transition,
            /transform 195ms cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?/,
          );
        });
      });

      describe('handleExiting()', () => {
        it('should call handleExiting()', () => {
          assert.strictEqual(handleExiting.callCount, 1);
          assert.strictEqual(handleExiting.args[0][0], child.instance());
        });
      });

      describe('handleExited()', () => {
        it('should call handleExited()', () => {
          clock.tick(1000);
          assert.strictEqual(handleExited.callCount, 1);
          assert.strictEqual(handleExited.args[0][0], child.instance());
        });
      });
    });
  });

  describe('prop: appear', () => {
    it('should work when initially hidden: appear=true', () => {
      const wrapper = mount(
        <Zoom in={false} appear>
          <div>Foo</div>
        </Zoom>,
      );
      assert.deepEqual(wrapper.find('div').props().style, {
        transform: 'scale(0)',
        visibility: 'hidden',
      });
    });

    it('should work when initially hidden: appear=false', () => {
      const wrapper = mount(
        <Zoom in={false} appear={false}>
          <div>Foo</div>
        </Zoom>,
      );
      assert.deepEqual(wrapper.find('div').props().style, {
        transform: 'scale(0)',
        visibility: 'hidden',
      });
    });
  });
});

~~~

#### 2. bash

~~~
cd /testbed; ls packages packages/material-ui-utils/src packages/material-ui/src/utils; cat packages/material-ui-utils/src/elementAcceptingRef.js packages/material-ui-utils/src/elementAcceptingRef.test.js packages/material-ui-utils/src/elementTypeAcceptingRef.js; grep -rn "AcceptingRef" packages/*/src docs/src docs/scripts --include=*.js --include=*.ts --include=*.md| grep -v "^packages/material-ui-utils"; git log --oneline -S"elementAcceptingRef" | cat
~~~

**Result 2**

~~~
exit code 0, 2.8s
packages:
babel-plugin-unwrap-createStyles
eslint-plugin-material-ui
material-ui
material-ui-benchmark
material-ui-codemod
material-ui-docs
material-ui-icons
material-ui-lab
material-ui-styles
material-ui-system
material-ui-utils

packages/material-ui-utils/src:
chainPropTypes.js
chainPropTypes.test.js
elementTypeAcceptingRef.js
elementTypeAcceptingRef.test.js
exactProp.js
exactProp.test.js
getDisplayName.js
getDisplayName.test.js
index.js
ponyfillGlobal.js
ponyfillGlobal.test.js

packages/material-ui/src/utils:
deprecatedPropType.js
deprecatedPropType.test.js
getScrollbarSize.js
helpers.d.ts
helpers.js
helpers.test.js
index.d.ts
index.js
ownerDocument.js
ownerWindow.d.ts
ownerWindow.js
reactHelpers.d.ts
reactHelpers.js
reactHelpers.test.js
requirePropFactory.d.ts
requirePropFactory.js
requirePropFactory.test.js
unsupportedProp.js
unsupportedProp.test.js
withForwardedRef.js
/usr/bin/cat: packages/material-ui-utils/src/elementAcceptingRef.js: No such file or directory
/usr/bin/cat: packages/material-ui-utils/src/elementAcceptingRef.test.js: No such file or directory
import * as PropTypes from 'prop-types';
import chainPropTypes from './chainPropTypes';

function isClassComponent(elementType) {
  // elementType.prototype?.isReactComponent
  const { prototype = {} } = elementType;

  return Boolean(prototype.isReactComponent);
}

function elementTypeAcceptingRef(props, propName, componentName, location, propFullName) {
  const propValue = props[propName];
  const safePropName = propFullName || propName;

  if (propValue == null) {
    return null;
  }

  let warningHint;

  /**
   * Blacklisting instead of whitelisting
   *
   * Blacklisting will miss some components, such as React.Fragment. Those will at least
   * trigger a warning in React.
   * We can't whitelist because there is no safe way to detect React.forwardRef
   * or class components. "Safe" means there's no public API.
   *
   */
  if (typeof propValue === 'function' && !isClassComponent(propValue)) {
    warningHint = 'Did you accidentally provide a plain function component instead?';
  }

  if (warningHint !== undefined) {
    return new Error(
      `Invalid ${location} \`${safePropName}\` supplied to \`${componentName}\`. ` +
        `Expected an element type that can hold a ref. ${warningHint} ` +
        'For more information see https://next.material-ui.com/guides/composition/#caveat-with-refs',
    );
  }

  return null;
}

export default chainPropTypes(PropTypes.elementType, elementTypeAcceptingRef);
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:7:import { elementTypeAcceptingRef } from '@material-ui/utils';
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:458:      component: elementTypeAcceptingRef,
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:481:    component: elementTypeAcceptingRef,
packages/material-ui/src/Popover/Popover.js:10:import { chainPropTypes, elementTypeAcceptingRef } from '@material-ui/utils';
packages/material-ui/src/Popover/Popover.js:526:    component: elementTypeAcceptingRef,
packages/material-ui/src/ButtonBase/ButtonBase.js:5:import { elementTypeAcceptingRef } from '@material-ui/utils';
packages/material-ui/src/ButtonBase/ButtonBase.js:342:  component: elementTypeAcceptingRef,
docs/src/modules/utils/generateMarkdown.js:77:function isElementTypeAcceptingRefProp(type) {
docs/src/modules/utils/generateMarkdown.js:78:  return type.raw === 'elementTypeAcceptingRef';
docs/src/modules/utils/generateMarkdown.js:154:  if (isElementTypeAcceptingRefProp(type)) {
docs/src/modules/utils/generateMarkdown.js:164:      if (isElementTypeAcceptingRefProp(type)) {

~~~

#### 3. bash

~~~
cd /testbed/packages; cat material-ui/src/utils/reactHelpers.js material-ui/src/utils/reactHelpers.d.ts material-ui/src/utils/reactHelpers.test.js material-ui/src/utils/withForwardedRef.js; grep -rn "useForkRef\|setRef(" */src --include=*.js; git log --oneline -- material-ui/src/utils/reactHelpers.js | head; git log -3 --stat | cat; cat material-ui/src/{Fade/Fade,Grow/Grow,Slide/Slide}.js | grep -v '^ *\*'
~~~

**Result 3**

~~~
exit code 0, 0.6s
import React from 'react';

export function isMuiElement(element, muiNames) {
  return React.isValidElement(element) && muiNames.indexOf(element.type.muiName) !== -1;
}

export function setRef(ref, value) {
  if (typeof ref === 'function') {
    ref(value);
  } else if (ref) {
    ref.current = value;
  }
}

export function useForkRef(refA, refB) {
  /**
   * This will create a new function if the ref props change.
   * This means react will call the old forkRef with `null` and the new forkRef
   * with the ref. Cleanup naturally emerges from this behavior
   */
  return React.useCallback(
    refValue => {
      setRef(refA, refValue);
      setRef(refB, refValue);
    },
    [refA, refB],
  );
}
import * as React from 'react';
import { StandardProps } from '../';

export type NamedMuiComponent = React.ComponentType & { muiName: string };

export interface NamedMuiElement {
  type: NamedMuiComponent;
  props: StandardProps<{}, never>;
  key: string | number | null;
}

export function isMuiElement(element: any, muiNames: string[]): element is NamedMuiElement;

/**
 * passes {value} to {ref}
 *
 * useful if you want to expose the ref of an inner component to the public api
 * while still using it inside the component
 *
 * @param ref a ref callback or ref object if anything falsy this is a no-op
 */
export function setRef<T>(
  ref: React.RefObject<T> | ((instance: T | null) => void) | null | undefined,
  value: T | null,
): void;
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import PropTypes from 'prop-types';
import { isMuiElement, setRef, useForkRef } from './reactHelpers';
import { Input, ListItemSecondaryAction, SvgIcon } from '..';
import { mount } from 'enzyme';

describe('utils/reactHelpers.js', () => {
  describe('isMuiElement', () => {
    it('should match static muiName property', () => {
      const Component = () => null;
      Component.muiName = 'Component';

      assert.strictEqual(isMuiElement(<Component />, ['Component']), true);
      assert.strictEqual(isMuiElement(<div />, ['Input']), false);
      assert.strictEqual(isMuiElement(null, ['SvgIcon']), false);
      assert.strictEqual(isMuiElement('TextNode', ['SvgIcon']), false);
    });

    it('should be truthy for matching components', () => {
      [
        [Input, 'Input'],
        [ListItemSecondaryAction, 'ListItemSecondaryAction'],
        [SvgIcon, 'SvgIcon'],
      ].forEach(([Component, muiName]) => {
        assert.strictEqual(isMuiElement(<Component />, [muiName]), true);
      });
    });
  });

  describe('setRef', () => {
    it('can handle callback refs', () => {
      const ref = spy();
      const instance = 'proxy';

      setRef(ref, instance);

      assert.strictEqual(ref.called, true);
      assert.strictEqual(ref.firstCall.args[0], instance);
    });

    it('can handle ref objects', () => {
      const ref = React.createRef();
      const instance = 'proxy';

      setRef(ref, instance);

      assert.strictEqual(ref.current, instance);
    });

    it('ignores falsy refs without errors', () => {
      const instance = 'proxy';

      // all no-ops
      setRef(undefined, instance);
      setRef(null, instance);
    });

    it('throws on legacy string refs', () => {
      assert.throws(() => setRef('stringRef1', 'proxy'));
    });
  });

  describe('useForkRef', () => {
    it('returns a single ref-setter function that forks the ref to its inputs', () => {
      function Component(props) {
        const { innerRef } = props;
        const ownRef = React.useRef();
        const [, forceUpdate] = React.useState(0);
        React.useEffect(() => forceUpdate(n => !n), []);

        const handleRef = useForkRef(innerRef, ownRef);

        return <div ref={handleRef}>{ownRef.current ? 'has a ref' : 'has no ref'}</div>;
      }

      Component.propTypes = {
        innerRef: PropTypes.any,
      };

      const outerRef = React.createRef();
      mount(<Component innerRef={outerRef} />);

      assert.strictEqual(outerRef.current.textContent, 'has a ref');
    });
  });
});
import React from 'react';
import hoistNonReactStatics from 'hoist-non-react-statics';
import { getDisplayName } from '@material-ui/utils';

/**
 * Enables ref forwarding on a given component that uses `innerRef` to forward refs
 * This is useful for component implementations that predate `forwardRef` and
 * used other props to forward refs.
 *
 * Instead of `<Component innerRef={ref} />` you can write
 * `<withForwardRef(Component) ref={ref} />`.
 *
 * This HOC does not handle prop collision. In
 * `<withForwardRef(Component) ref={ref} innerRef={innerRef} />` `innerRef` will be dropped
 *
 * Only copies statics from material-ui over.
 *
 * @param {React.ComponentType} Component
 * @returns {React.ForwardRefComponent}
 */
export default function withForwardedRef(Component) {
  const ForwardRefComponent = React.forwardRef((props, ref) => (
    // We expect this component to be wrapped in `withStyles` in which `innerRef`
    // is already intercepted and therefore won't appear in `props` here.
    <Component {...props} innerRef={ref} />
  ));

  if (process.env.NODE_ENV !== 'production') {
    ForwardRefComponent.displayName = `ForwardRef(${getDisplayName(Component)})`;
  }

  return hoistNonReactStatics(ForwardRefComponent, Component);
}
material-ui-lab/src/Slider/Slider.js:424:    setRef(this.props.innerRef, ref);
material-ui-lab/src/SpeedDial/SpeedDial.js:260:              setRef(origDialButtonRef, ref);
material-ui/src/utils/reactHelpers.test.js:5:import { isMuiElement, setRef, useForkRef } from './reactHelpers';
material-ui/src/utils/reactHelpers.test.js:37:      setRef(ref, instance);
material-ui/src/utils/reactHelpers.test.js:47:      setRef(ref, instance);
material-ui/src/utils/reactHelpers.test.js:56:      setRef(undefined, instance);
material-ui/src/utils/reactHelpers.test.js:57:      setRef(null, instance);
material-ui/src/utils/reactHelpers.test.js:61:      assert.throws(() =>
...[9108 characters omitted]...
ls';
import { useForkRef } from '../utils/reactHelpers';

function getScale(value) {
  return `scale(${value}, ${value ** 2})`;
}

const styles = {
  entering: {
    opacity: 1,
    transform: getScale(1),
  },
  entered: {
    opacity: 1,
    // Use translateZ to scrolling issue on Chrome.
    transform: `${getScale(1)} translateZ(0)`,
  },
};

/**
const Grow = React.forwardRef(function Grow(props, ref) {
  const { children, in: inProp, onEnter, onExit, style, theme, timeout, ...other } = props;
  const timer = React.useRef();
  const autoTimeout = React.useRef();
  const handleRef = useForkRef(children.ref, ref);

  const handleEnter = node => {
    reflow(node); // So the animation always start from the start.

    const { duration: transitionDuration, delay } = getTransitionProps(props, {
      mode: 'enter',
    });
    let duration = 0;
    if (timeout === 'auto') {
      duration = theme.transitions.getAutoHeightDuration(node.clientHeight);
      autoTimeout.current = duration;
    } else {
      duration = transitionDuration;
    }

    node.style.transition = [
      theme.transitions.create('opacity', {
        duration,
        delay,
      }),
      theme.transitions.create('transform', {
        duration: duration * 0.666,
        delay,
      }),
    ].join(',');

    if (onEnter) {
      onEnter(node);
    }
  };

  const handleExit = node => {
    let duration = 0;

    const { duration: transitionDuration, delay } = getTransitionProps(props, {
      mode: 'exit',
    });
    if (timeout === 'auto') {
      duration = theme.transitions.getAutoHeightDuration(node.clientHeight);
      autoTimeout.current = duration;
    } else {
      duration = transitionDuration;
    }

    node.style.transition = [
      theme.transitions.create('opacity', {
        duration,
        delay,
      }),
      theme.transitions.create('transform', {
        duration: duration * 0.666,
        delay: delay || duration * 0.333,
      }),
    ].join(',');

    node.style.opacity = '0';
    node.style.transform = getScale(0.75);

    if (onExit) {
      onExit(node);
    }
  };

  const addEndListener = (_, next) => {
    if (timeout === 'auto') {
      timer.current = setTimeout(next, autoTimeout.current || 0);
    }
  };

  React.useEffect(() => {
    return () => {
      clearTimeout(timer.current);
    };
  }, []);

  return (
    <Transition
      appear
      in={inProp}
      onEnter={handleEnter}
      onExit={handleExit}
      addEndListener={addEndListener}
      timeout={timeout === 'auto' ? null : timeout}
      {...other}
    >
      {(state, childProps) => {
        return React.cloneElement(children, {
          style: {
            opacity: 0,
            transform: getScale(0.75),
            visibility: state === 'exited' && !inProp ? 'hidden' : undefined,
            ...styles[state],
            ...style,
            ...children.props.style,
          },
          ref: handleRef,
          ...childProps,
        });
      }}
    </Transition>
  );
});

Grow.propTypes = {
  /**
  children: PropTypes.element,
  /**
  in: PropTypes.bool,
  /**
  onEnter: PropTypes.func,
  /**
  onExit: PropTypes.func,
  /**
  style: PropTypes.object,
  /**
  theme: PropTypes.object.isRequired,
  /**
  timeout: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({ enter: PropTypes.number, exit: PropTypes.number }),
    PropTypes.oneOf(['auto']),
  ]),
};

Grow.defaultProps = {
  timeout: 'auto',
};

Grow.muiSupportAuto = true;

export default withTheme(Grow);
// @inheritedComponent Transition

import React from 'react';
import PropTypes from 'prop-types';
import ReactDOM from 'react-dom';
import debounce from 'debounce'; // < 1kb payload overhead when lodash/debounce is > 3kb.
import { Transition } from 'react-transition-group';
import { useForkRef } from '../utils/reactHelpers';
import withTheme from '../styles/withTheme';
import { duration } from '../styles/transitions';
import { reflow, getTransitionProps } from '../transitions/utils';

const GUTTER = 24;

// Translate the node so he can't be seen on the screen.
// Later, we gonna translate back the node to his original location
// with `translate3d(0, 0, 0)`.`
function getTranslateValue(direction, node) {
  const rect = node.getBoundingClientRect();

  let transform;

  if (node.fakeTransform) {
    transform = node.fakeTransform;
  } else {
    const computedStyle = window.getComputedStyle(node);
    transform =
      computedStyle.getPropertyValue('-webkit-transform') ||
      computedStyle.getPropertyValue('transform');
  }

  let offsetX = 0;
  let offsetY = 0;

  if (transform && transform !== 'none' && typeof transform === 'string') {
    const transformValues = transform
      .split('(')[1]
      .split(')')[0]
      .split(',');
    offsetX = parseInt(transformValues[4], 10);
    offsetY = parseInt(transformValues[5], 10);
  }

  if (direction === 'left') {
    return `translateX(100vw) translateX(-${rect.left - offsetX}px)`;
  }

  if (direction === 'right') {
    return `translateX(-${rect.left + rect.width + GUTTER - offsetX}px)`;
  }

  if (direction === 'up') {
    return `translateY(100vh) translateY(-${rect.top - offsetY}px)`;
  }

  // direction === 'down'
  return `translateY(-${rect.top + rect.height + GUTTER - offsetY}px)`;
}

export function setTranslateValue(direction, node) {
  const transform = getTranslateValue(direction, node);

  if (transform) {
    node.style.webkitTransform = transform;
    node.style.transform = transform;
  }
}

/**
const Slide = React.forwardRef(function Slide(props, ref) {
  const {
    children,
    direction,
    in: inProp,
    onEnter,
    onEntering,
    onExit,
    onExited,
    style,
    theme,
    timeout,
    ...other
  } = props;

  const childrenRef = React.useRef();
  /**
  const handleOwnRef = React.useCallback(instance => {
    // #StrictMode ready
    childrenRef.current = ReactDOM.findDOMNode(instance);
  }, []);
  const handleRefIntermediary = useForkRef(children.ref, handleOwnRef);
  const handleRef = useForkRef(handleRefIntermediary, ref);

  const handleEnter = () => {
    const node = childrenRef.current;
    setTranslateValue(direction, node);
    reflow(node);

    if (onEnter) {
      onEnter(node);
    }
  };

  const handleEntering = () => {
    const node = childrenRef.current;
    const transitionProps = getTransitionProps(
      { timeout, style },
      {
        mode: 'enter',
      },
    );
    node.style.webkitTransition = theme.transitions.create('-webkit-transform', {
      ...transitionProps,
      easing: theme.transitions.easing.easeOut,
    });
    node.style.transition = theme.transitions.create('transform', {
      ...transitionProps,
      easing: theme.transitions.easing.easeOut,
    });
    node.style.webkitTransform = 'translate(0, 0)';
    node.style.transform = 'translate(0, 0)';
    if (onEntering) {
      onEntering(node);
    }
  };

  const handleExit = () => {
    const node = childrenRef.current;
    const transitionProps = getTransitionProps(
      { timeout, style },
      {
        mode: 'exit',
      },
    );
    node.style.webkitTransition = theme.transitions.create('-webkit-transform', {
      ...transitionProps,
      easing: theme.transitions.easing.sharp,
    });
    node.style.transition = theme.transitions.create('transform', {
      ...transitionProps,
      easing: theme.transitions.easing.sharp,
    });
    setTranslateValue(direction, node);

    if (onExit) {
      onExit(node);
    }
  };

  const handleExited = () => {
    const node = childrenRef.current;
    // No need for transitions when the component is hidden
    node.style.webkitTransition = '';
    node.style.transition = '';

    if (onExited) {
      onExited(node);
    }
  };

  const updatePosition = React.useCallback(() => {
    if (childrenRef.current) {
      setTranslateValue(direction, childrenRef.current);
    }
  }, [direction]);

  React.useEffect(() => {
    // Skip configuration where the position is screen size invariant.
    if (!inProp && direction !== 'down' && direction !== 'right') {
      const handleResize = debounce(() => {
        if (childrenRef.current) {
          setTranslateValue(direction, childrenRef.current);
        }
      }, 166); // Corresponds to 10 frames at 60 Hz.

      window.addEventListener('resize', handleResize);

      return () => {
        handleResize.clear();
        window.removeEventListener('resize', handleResize);
      };
    }

    return () => {};
  }, [direction, inProp]);

  React.useEffect(() => {
    if (!inProp) {
      // We need to update the position of the drawer when the direction change and
      // when it's hidden.
      updatePosition();
    }
  }, [inProp, updatePosition]);

  return (
    <Transition
      onEnter={handleEnter}
      onEntering={handleEntering}
      onExit={handleExit}
      onExited={handleExited}
      appear
      in={inProp}
      timeout={timeout}
      {...other}
    >
      {(state, childProps) => {
        return React.cloneElement(children, {
          ref: handleRef,
          style: {
            visibility: state === 'exited' && !inProp ? 'hidden' : undefined,
            ...style,
            ...children.props.style,
          },
          ...childProps,
        });
      }}
    </Transition>
  );
});

Slide.propTypes = {
  /**
  children: PropTypes.element,
  /**
  direction: PropTypes.oneOf(['left', 'right', 'up', 'down']),
  /**
  in: PropTypes.bool,
  /**
  onEnter: PropTypes.func,
  /**
  onEntering: PropTypes.func,
  /**
  onExit: PropTypes.func,
  /**
  onExited: PropTypes.func,
  /**
  style: PropTypes.object,
  /**
  theme: PropTypes.object.isRequired,
  /**
  timeout: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({ enter: PropTypes.number, exit: PropTypes.number }),
  ]),
};

Slide.defaultProps = {
  direction: 'down',
  timeout: {
    enter: duration.enteringScreen,
    exit: duration.leavingScreen,
  },
};

export default withTheme(Slide);

~~~

#### 4. bash

~~~
cd /testbed; cat docs/src/pages/guides/composition/composition.md | sed -n '/ref/,$p'; cat packages/material-ui/src/Tooltip/Tooltip.js packages/material-ui/src/ClickAwayListener/ClickAwayListener.js packages/material-ui/src/RootRef/RootRef.js packages/material-ui/src/Modal/TrapFocus.js; cat packages/material-ui/src/{Fade/Fade,Grow/Grow,Slide/Slide,Tooltip/Tooltip}.test.js | head -330; ls test/utils; cat test/utils/consoleError.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
  renderLink = React.forwardRef((itemProps, ref) => (
    // with react-router-dom@^5.0.0 use `ref` instead of `innerRef`
    <RouterLink to={this.props.to} {...itemProps} innerRef={ref} />
  ));

  render() {
    const { icon, primary, secondary, to } = this.props;
    return (
      <li>
        <ListItem button component={this.renderLink}>
          {icon && <ListItemIcon>{icon}</ListItemIcon>}
          <ListItemText inset primary={primary} secondary={secondary} />
        </ListItem>
      </li>
    );
  }
}
```

`renderLink` will now always reference the same component.

### Caveat with shorthand

You can take advantage of the properties forwarding to simplify the code.
In this example, we don't create any intermediary component:

```jsx
import { Link } from 'react-router-dom';

<ListItem button component={Link} to="/">
```

⚠️ However, this strategy suffers from a little limitation: properties collision.
The component providing the `component` property (e.g. ListItem) might not forward all its properties to the root element (e.g. dense).

### React Router Demo

Here is a demo with [React Router DOM](https://github.com/ReactTraining/react-router):

{{"demo": "pages/guides/composition/ComponentProperty.js"}}

### With TypeScript

You can find the details in the [TypeScript guide](/guides/typescript#usage-of-component-property).

## Caveat with refs

This section covers caveats when using a custom component as `children` or for the
`component` prop.

Some of the components need access to the DOM node. This was previously possible
by using `ReactDOM.findDOMNode`. This function is deprecated in favor of `ref` and
ref forwarding. However, only the following component types can be given a `ref`:

- Any Material-UI component
* class components i.e. `React.Component` or `React.PureComponent`
* DOM (or host) components e.g. `div` or `button`
* [React.forwardRef components](https://reactjs.org/docs/react-api.html#reactforwardref)
* [React.lazy components](https://reactjs.org/docs/react-api.html#reactlazy)
* [React.memo components](https://reactjs.org/docs/react-api.html#reactmemo)

If you don't use one of the above types when using your components in conjunction with Material-UI, you might see a warning from
React in your console similar to:
> Function components cannot be given refs. Attempts to access this ref will fail. Did you mean to use React.forwardRef()?

Be aware that you will still get this warning for `lazy` and `memo` components if their
wrapped component can't hold a ref.

In some instances we issue an additional warning to help debugging, similar to:
> Invalid prop `component` supplied to `ComponentName`. Expected an element type that can hold a ref.


We will only cover the two most common use cases. For more information see [this section in the official React docs](https://reactjs.org/docs/forwarding-refs.html).

```diff
- const MyButton = props => <div role="button" {...props} />
+ const MyButton = React.forwardRef((props, ref) => <div role="button" {...props} ref={ref} />)
<Button component={MyButton} />
```

```diff
- const SomeContent = props => <div {...props}>Hello, World!</div>
+ const SomeContent = React.forwardRef((props, ref) => <div {...props} ref={ref}>Hello, World!</div>)
<Tooltip title="Hello, again.">
```

To find out if the Material-UI component you're using has this requirement, check
out the the props API documentation for that component. If you need to forward refs
the description will link to this section.

### Caveat with StrictMode or unstable_ConcurrentMode

If you use class components for the cases described above you will still see
warnings in `React.StrictMode` and `React.unstable_ConcurrentMode`. We use
`ReactDOM.findDOMNode` internally for backwards compatibility. You can use `React.forwardRef`
and a designated prop in your class component to forward the `ref` to a DOM
component. Doing so should not trigger any more warnings related to the deprecation
of `ReactDOM.findDOMNode`.

```diff
class Component extends React.Component {
  render() {
-   const { props } = this;
+   const { forwardedRef, ...props } = this.props;
    return <div {...props} ref={forwardedRef} />;
  }
}

-export default Component;
+export default React.forwardRef((props, ref) => <Component {...props} forwardedRef={ref} />);
```

import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import warning from 'warning';
import clsx from 'clsx';
import { fade } from '../styles/colorManipulator';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import Grow from '../Grow';
import Popper from '../Popper';
import { useForkRef } from '../utils/reactHelpers';

export const styles = theme => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    pointerEvents: 'none',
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
    lineHeight: `${theme.typography.round(14 / 10)}em`,
    maxWidth: 300,
    fontWeight: theme.typography.fontWeightMedium,
  },
  /* Styles applied to the tooltip (label wrapper) element if the tooltip is opened by touch. */
  touch: {
    padding: '8px 16px',
    fontSize: theme.typography.pxToRem(14),
    lineHeight: `${theme.typography.round(16 / 14)}em`,
    fontWeight: theme.typography.fontWeightRegular,
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "left". */
  tooltipPlacementLeft: {
    transformOrigin: 'right center',
    margin: '0 24px ',
    [theme.breakpoints.up('sm')]: {
      margin: '0
...[22935 characters omitted]...
ive technologies, like screen readers.
   */
  disableEnforceFocus: PropTypes.bool,
  /**
   * If `true`, the modal will not restore focus to previously focused element once
   * modal is hidden.
   */
  disableRestoreFocus: PropTypes.bool,
  /**
   * Return the document to consider.
   * We use it to implement the restore focus between different browser documents.
   */
  getDoc: PropTypes.func.isRequired,
  /**
   * Do we still want to enforce the focus?
   * This property helps nesting TrapFocus elements.
   */
  isEnabled: PropTypes.func.isRequired,
  /**
   * If `true`, the modal is open.
   */
  open: PropTypes.bool.isRequired,
};

TrapFocus.defaultProps = {
  disableAutoFocus: false,
  disableEnforceFocus: false,
  disableRestoreFocus: false,
};

export default TrapFocus;
import React from 'react';
import { assert } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import { createMount, describeConformance } from '@material-ui/core/test-utils';
import Fade from './Fade';

describe('<Fade />', () => {
  let mount;

  const defaultProps = {
    in: true,
    children: <div />,
  };

  before(() => {
    // StrictModeViolation: uses react-transition-group
    mount = createMount({ strict: false });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Fade {...defaultProps} />, () => ({
    classes: {},
    inheritComponent: 'Transition',
    mount,
    skip: ['componentProp', 'refForwarding'],
  }));

  describe('transition lifecycle', () => {
    let clock;
    let wrapper;
    let child;

    const handleEnter = spy();
    const handleEntering = spy();
    const handleEntered = spy();
    const handleExit = spy();
    const handleExiting = spy();
    const handleExited = spy();

    before(() => {
      clock = useFakeTimers();
      wrapper = mount(
        <Fade
          onEnter={handleEnter}
          onEntering={handleEntering}
          onEntered={handleEntered}
          onExit={handleExit}
          onExiting={handleExiting}
          onExited={handleExited}
        >
          <div id="test" />
        </Fade>,
      );
      child = wrapper.find('#test');
    });

    after(() => {
      clock.restore();
    });

    describe('in', () => {
      before(() => {
        wrapper.setProps({ in: true });
      });

      describe('handleEnter()', () => {
        it('should call handleEnter()', () => {
          assert.strictEqual(handleEnter.callCount, 1);
          assert.strictEqual(handleEnter.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.match(
            handleEnter.args[0][0].style.transition,
            /opacity 225ms cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?/,
          );
        });
      });

      describe('handleEntering()', () => {
        it('should call handleEntering()', () => {
          assert.strictEqual(handleEntering.callCount, 1);
          assert.strictEqual(handleEntering.args[0][0], child.instance());
        });
      });

      describe('handleEntered()', () => {
        it('should call handleEntered()', () => {
          clock.tick(1000);
          assert.strictEqual(handleEntered.callCount, 1);
          assert.strictEqual(handleEntered.args[0][0], child.instance());
        });
      });
    });

    describe('out', () => {
      before(() => {
        wrapper.setProps({ in: true });
        wrapper.setProps({ in: false });
      });

      describe('handleExit()', () => {
        it('should call handleExit()', () => {
          assert.strictEqual(handleExit.callCount, 1);
          assert.strictEqual(handleExit.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.match(
            handleExit.args[0][0].style.transition,
            /opacity 195ms cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?/,
          );
        });
      });

      describe('handleExiting()', () => {
        it('should call handleExiting()', () => {
          assert.strictEqual(handleExiting.callCount, 1);
          assert.strictEqual(handleExiting.args[0][0], child.instance());
        });
      });

      describe('handleExited()', () => {
        it('should call handleExited()', () => {
          clock.tick(1000);
          assert.strictEqual(handleExited.callCount, 1);
          assert.strictEqual(handleExited.args[0][0], child.instance());
        });
      });
    });
  });

  describe('prop: appear', () => {
    it('should work when initially hidden, appear=true', () => {
      const wrapper = mount(
        <Fade in={false} appear>
          <div>Foo</div>
        </Fade>,
      );
      assert.deepEqual(wrapper.find('div').props().style, {
        opacity: 0,
        visibility: 'hidden',
      });
    });

    it('should work when initially hidden, appear=false', () => {
      const wrapper = mount(
        <Fade in={false} appear={false}>
          <div>Foo</div>
        </Fade>,
      );
      assert.deepEqual(wrapper.find('div').props().style, {
        opacity: 0,
        visibility: 'hidden',
      });
    });
  });
});
import React from 'react';
import { assert } from 'chai';
import { spy, stub, useFakeTimers } from 'sinon';
import { createMount, describeConformance } from '@material-ui/core/test-utils';
import Grow from './Grow';
import { createMuiTheme } from '@material-ui/core/styles';

describe('<Grow />', () => {
  let mount;
  const defaultProps = {
    in: true,
    children: <div />,
  };

  before(() => {
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(
    <Grow in>
      <div />
    </Grow>,
    () => ({
      classes: {},
      inheritComponent: 'Transition',
      mount,
      skip: ['componentProp', 'refForwarding'],
    }),
  );

  describe('transition lifecycle', () => {
    let clock;
    let wrapper;
    let child;

    const handleEnter = spy();
    const handleEntering = spy();
    const handleEntered = spy();
    const handleExit = spy();
    const handleExiting = spy();
    const handleExited = spy();

    before(() => {
      clock = useFakeTimers();
      wrapper = mount(
        <Grow
          onEnter={handleEnter}
          onEntering={handleEntering}
          onEntered={handleEntered}
          onExit={handleExit}
          onExiting={handleExiting}
          onExited={handleExited}
        >
          <div id="test" />
        </Grow>,
      );
      child = wrapper.find('#test');
    });

    after(() => {
      clock.restore();
    });

    describe('in', () => {
      before(() => {
        wrapper.setProps({ in: true });
      });

      describe('handleEnter()', () => {
        it('should call handleEnter()', () => {
          assert.strictEqual(handleEnter.callCount, 1);
          assert.strictEqual(handleEnter.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.match(
            handleEnter.args[0][0].style.transition,
            /opacity (0ms )?cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?,( )?transform (0ms )?cubic-bezier\(0.4, 0, 0.2, 1\)( 0ms)?/,
          );
        });
      });

      describe('handleEntering()', () => {
        it('should call handleEntering()', () => {
          assert.strictEqual(handleEntering.callCount, 1);
          assert.strictEqual(handleEntering.args[0][0], child.instance());
        });
      });

      describe('handleEntered()', () => {
        it('should call handleEntered()', () => {
          clock.tick(1000);
          assert.strictEqual(handleEntered.callCount, 1);
          assert.strictEqual(handleEntered.args[0][0], child.instance());
        });
      });
    });

    describe('out', () => {
      before(() => {
        wrapper.setProps({ in: true });
        wrapper.setProps({ in: false });
      });

      describe('handleExit()', () => {
        it('should call handleExit()', () => {
          assert.strictEqual(handleExit.callCount, 1);
          assert.strictEqual(handleExit.args[0][0], child.instance());
        });

        it('should set style properties', () => {
          assert.strictEqual(handleExit.args[0][0].style.opacity, '0', 'should be transparent');
          assert.strictEqual(
            handleExit.args[0][0].style.transform,
            'scale(0.75, 0.5625)',
            'should have the exit scale',
          );
        });
      });

      describe('handleExiting()', () => {
        it('should call handleExiting()', () => {
          assert.strictEqual(handleExiting.callCount, 1);
          assert.strictEqual(handleExiting.args[0][0], child.instance());
        });
      });

      describe('handleExited()', () => {
        it('should call handleExited()', () => {
          clock.tick(1000);
          assert.strictEqual(handleExited.callCount, 1);
          assert.strictEqual(handleExited.args[0][0], child.instance());
        });
      });
    });
  });

  describe('prop: timeout', () => {
    const enterDuration = 556;
    const leaveDuration = 446;
    let clock;

    before(() => {
      clock = useFakeTimers();
    });

    after(() => {
      clock.restore();
    });

    describe('onEnter', () => {
      it('should create proper easeOut animation', () => {
        const handleEnter = spy();
        mount(
          <Grow
            {...defaultProps}
            timeout={{
              enter: enterDuration,
              exit: leaveDuration,
            }}
            onEnter={handleEnter}
          />,
        );

        assert.match(handleEnter.args[0][0].style.transition, new RegExp(`${enterDuration}ms`));
consoleError.js
consoleErrorMock.js
consoleErrorMock.test.js
createDOM.js
init.js
performance.js
rerender.js
setup.js
/* eslint-disable no-console */

// Makes sure the tests fails when a PropType validation fails.
function consoleError() {
  console.error = (...args) => {
    // Can't use log as karma is not displaying them.
    console.info(...args);
    throw new Error(...args);
  };
}

module.exports = consoleError;

~~~

#### 5. bash

~~~
cd /testbed/packages; grep -rn "useForkRef(" */src --include=*.js | grep -v test; git log --oneline -6 -- material-ui/src/utils/reactHelpers.js; git log --oneline -5 -- material-ui/src/Slide/Slide.js; grep -rn "hold a ref\|needs to be able\|hold.*ref" ../docs/src/modules ../docs/scripts material-ui/src/Tooltip | head; cat ../test/utils/consoleErrorMock.js; grep -rln consoleErrorMock material-ui/src | head -30; git diff HEAD --stat
~~~

#### 6. bash

~~~
cd /testbed/packages/material-ui/src; sed -n 95,420p Tooltip/Tooltip.js; cat ClickAwayListener/ClickAwayListener.js
~~~

**Result 5**

~~~
exit code 0, 0.8s
material-ui/src/utils/reactHelpers.js:15:export function useForkRef(refA, refB) {
material-ui/src/Popper/Popper.js:55:  const handleRef = useForkRef(tooltipRef, ref);
material-ui/src/InputBase/Textarea.js:37:  const handleRef = useForkRef(ref, inputRef);
material-ui/src/Zoom/Zoom.js:27:  const handleRef = useForkRef(children.ref, ref);
material-ui/src/ClickAwayListener/ClickAwayListener.js:36:  const handleRef = useForkRef(children.ref, handleOwnRef);
material-ui/src/Chip/Chip.js:359:  const handleRef = useForkRef(chipRef, ref);
material-ui/src/ListItem/ListItem.js:136:  const handleRef = useForkRef(handleOwnRef, ref);
material-ui/src/Tooltip/Tooltip.js:116:  const handleRef = useForkRef(children.ref, handleOwnRef);
material-ui/src/Fade/Fade.js:26:  const handleRef = useForkRef(children.ref, ref);
material-ui/src/Select/SelectInput.js:56:  const handleRef = useForkRef(ref, inputRef);
material-ui/src/Modal/TrapFocus.js:30:  const handleRef = useForkRef(children.ref, handleOwnRef);
material-ui/src/MenuList/MenuList.js:175:  const handleRef = useForkRef(handleOwnRef, ref);
material-ui/src/Grow/Grow.js:35:  const handleRef = useForkRef(children.ref, ref);
material-ui/src/Slide/Slide.js:96:  const handleRefIntermediary = useForkRef(children.ref, handleOwnRef);
material-ui/src/Slide/Slide.js:97:  const handleRef = useForkRef(handleRefIntermediary, ref);
material-ui/src/RadioGroup/RadioGroup.js:67:  const handleRef = useForkRef(ref, rootRef);
82302c331 [actions] Rename disableActionSpacing to disableSpacing (#15355)
1db59b0e3 [ClickAwayListener] Remove findDOMNode usage (#15179)
8374f4805 [styles] Replace classnames with clsx (#14152)
35fd3b8cf [core] Remove unnecessary plugins in .eslintrc (#14161)
43e43e783 [core] Remove unused lint directives (#13766)
1567864db [core] Add setRef helper (#12901)
c01d5eff5 [core] Minor nitpicks (#15432)
25827770f [core] Fix the CI fail (#15428)
19d418d02 [Slide] Convert to function component (#15344)
b4b851fd1 [core] Upgrade react-transition-group (#15375)
71d4ebeea [Textarea] Refactor the implementation (#15331)
../docs/src/modules/utils/generateMarkdown.js:155:    notes += '<br>⚠️ [Needs to be able to hold a ref](/guides/composition/#caveat-with-refs).';
../docs/src/modules/utils/generateMarkdown.js:278:    refHint = 'The component cannot hold a ref.';
/* eslint-disable no-console */

import { spy } from 'sinon';

/**
 * One alternative to this module is to use something like:
 *
 * let warning;
 *
 * beforeEach(() => {
 *   warning = mock(console).expects('error');
 * });
 *
 * afterEach(() => {
 *   warning.restore();
 * });
 */
class ConsoleErrorMock {
  consoleErrorContainer;

  spy = () => {
    this.consoleErrorContainer = console.error;
    console.error = spy();
  };

  reset = () => {
    console.error = this.consoleErrorContainer;
    delete this.consoleErrorContainer;
  };

  callCount = () => {
    if (this.consoleErrorContainer) {
      return console.error.callCount;
    }

    throw new Error('Requested call count before spy() was called');
  };

  args = () => {
    if (this.consoleErrorContainer) {
      return console.error.args;
    }

    throw new Error('Requested call count before spy() was called');
  };
}

export default new ConsoleErrorMock();
material-ui/src/utils/deprecatedPropType.test.js
material-ui/src/Popper/Popper.test.js
material-ui/src/LinearProgress/LinearProgress.test.js
material-ui/src/internal/SwitchBase.test.js
material-ui/src/InputAdornment/InputAdornment.test.js
material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js
material-ui/src/ListItem/ListItem.test.js
material-ui/src/Popover/Popover.test.js
material-ui/src/styles/createSpacing.test.js
material-ui/src/styles/createPalette.test.js
material-ui/src/styles/colorManipulator.test.js
material-ui/src/styles/createMuiTheme.test.js
material-ui/src/Tooltip/Tooltip.test.js
material-ui/src/TablePagination/TablePagination.test.js
material-ui/src/IconButton/IconButton.test.js
material-ui/src/Breadcrumbs/Breadcrumbs.test.js
material-ui/src/Modal/Modal.test.js
material-ui/src/ExpansionPanel/ExpansionPanel.test.js
material-ui/src/Tabs/Tabs.test.js
material-ui/src/RadioGroup/RadioGroup.test.js
 package.json |  7 ++++++-
 yarn.lock    | 56 +++++++++++++++++++++++++++++++++++++++++++++++++++-----
 2 files changed, 57 insertions(+), 6 deletions(-)

~~~

**Result 6**

~~~
exit code 0, 0.2s
    title,
    TransitionComponent,
    TransitionProps,
    ...other
  } = props;

  const [openState, setOpenState] = React.useState(false);
  const [, forceUpdate] = React.useState(0);
  const [childNode, setChildNode] = React.useState();
  const ignoreNonTouchEvents = React.useRef(false);
  const { current: isControlled } = React.useRef(props.open != null);
  const defaultId = React.useRef();
  const closeTimer = React.useRef();
  const enterTimer = React.useRef();
  const leaveTimer = React.useRef();
  const touchTimer = React.useRef();
  // can be removed once we drop support for non ref forwarding class components
  const handleOwnRef = React.useCallback(instance => {
    // #StrictMode ready
    setChildNode(ReactDOM.findDOMNode(instance));
  }, []);
  const handleRef = useForkRef(children.ref, handleOwnRef);

  React.useEffect(() => {
    warning(
      !(
        childNode &&
        childNode.disabled &&
        !isControlled &&
        title !== '' &&
        childNode.tagName.toLowerCase() === 'button'
      ),
      [
        'Material-UI: you are providing a disabled `button` child to the Tooltip component.',
        'A disabled element does not fire events.',
        "Tooltip needs to listen to the child element's events to display the title.",
        '',
        'Place a `div` container on top of the element.',
      ].join('\n'),
    );
  }, [isControlled, title, childNode]);

  React.useEffect(() => {
    // Fallback to this default id when possible.
    // Use the random value for client side rendering only.
    // We can't use it server-side.
    if (!defaultId.current) {
      defaultId.current = `mui-tooltip-${Math.round(Math.random() * 1e5)}`;
    }

    // Rerender with defaultId and childNode.
    if (openProp) {
      forceUpdate(n => !n);
    }
  }, [openProp]);

  React.useEffect(() => {
    return () => {
      clearTimeout(closeTimer.current);
      clearTimeout(enterTimer.current);
      clearTimeout(leaveTimer.current);
      clearTimeout(touchTimer.current);
    };
  }, []);

  const handleOpen = event => {
    // The mouseover event will trigger for every nested element in the tooltip.
    // We can skip rerendering when the tooltip is already open.
    // We are using the mouseover event instead of the mouseenter event to fix a hide/show issue.
    if (!isControlled && !openState) {
      setOpenState(true);
    }

    if (onOpen) {
      onOpen(event);
    }
  };

  const handleEnter = event => {
    const childrenProps = children.props;

    if (event.type === 'mouseover' && childrenProps.onMouseOver) {
      childrenProps.onMouseOver(event);
    }

    if (ignoreNonTouchEvents.current && event.type !== 'touchstart') {
      return;
    }

    // Remove the title ahead of time.
    // We don't want to wait for the next render commit.
    // We would risk displaying two tooltips at the same time (native + this one).
    if (childNode) {
      childNode.setAttribute('title', '');
    }

    clearTimeout(enterTimer.current);
    clearTimeout(leaveTimer.current);
    if (enterDelay) {
      event.persist();
      enterTimer.current = setTimeout(() => {
        handleOpen(event);
      }, enterDelay);
    } else {
      handleOpen(event);
    }
  };

  const handleFocus = event => {
    // Workaround for https://github.com/facebook/react/issues/7769
    // The autoFocus of React might trigger the event before the componentDidMount.
    // We need to account for this eventuality.
    if (!childNode) {
      setChildNode(event.currentTarget);
    }

    handleEnter(event);

    const childrenProps = children.props;
    if (childrenProps.onFocus) {
      childrenProps.onFocus(event);
    }
  };

  const handleClose = event => {
    if (!isControlled) {
      setOpenState(false);
    }

    if (onClose) {
      onClose(event);
    }

    clearTimeout(closeTimer.current);
    closeTimer.current = setTimeout(() => {
      ignoreNonTouchEvents.current = false;
    }, theme.transitions.duration.shortest);
  };

  const handleLeave = event => {
    const childrenProps = children.props;

    if (event.type === 'blur' && childrenProps.onBlur) {
      childrenProps.onBlur(event);
    }

    if (event.type === 'mouseleave' && childrenProps.onMouseLeave) {
      childrenProps.onMouseLeave(event);
    }

    clearTimeout(enterTimer.current);
    clearTimeout(leaveTimer.current);
    if (leaveDelay) {
      event.persist();
      leaveTimer.current = setTimeout(() => {
        handleClose(event);
      }, leaveDelay);
    } else {
      handleClose(event);
    }
  };

  const handleTouchStart = event => {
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

  const handleTouchEnd = event => {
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

  let open = isControlled ? openProp : openState;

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
    'aria-describedby': open ? id || defaultId.current : null,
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

  warning(
    !children.props.title,
    [
      'Material-UI: you have provided a `title` property to the child of <Tooltip />.',
      `Remove this title property \`${children.props.title}\` or the Tooltip component.`,
    ].join('\n'),
  );

  return (
    <React.Fragment>
      {React.cloneElement(children, { ref: handleRef, ...childrenProps })}
      <Popper
        className={clsx(classes.popper, {
          [classes.popperInteractive]: interactive,
        })}
        placement={placement}
        anchorEl={childNode}
        open={childNode ? open : false}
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
              className={clsx(
                classes.tooltip,
                {
                  [classes.touch]: ignoreNonTouchEvents.current,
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

Tooltip.propTypes = {
  /**
   * Tooltip reference element.
   */
  children: PropTypes.element.isRequired,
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
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import EventListener from 'react-event-listener';
import ownerDocument from '../utils/ownerDocument';
import { useForkRef } from '../utils/reactHelpers';
import { exactProp } from '@material-ui/utils';

function useMountedRef() {
  const mountedRef = React.useRef(false);
  React.useEffect(() => {
    mountedRef.current = true;
    return () => {
      mountedRef.current = false;
    };
  }, []);

  return mountedRef;
}

/**
 * Listen for click events that occur somewhere in the document, outside of the element itself.
 * For instance, if you need to hide a menu when people click anywhere else on your page.
 */
function ClickAwayListener(props) {
  const { children, mouseEvent, touchEvent, onClickAway } = props;
  const mountedRef = useMountedRef();
  const movedRef = React.useRef(false);

  const nodeRef = React.useRef();
  // can be removed once we drop support for non ref forwarding class components
  const handleOwnRef = React.useCallback(instance => {
    // #StrictMode ready
    nodeRef.current = ReactDOM.findDOMNode(instance);
  }, []);
  const handleRef = useForkRef(children.ref, handleOwnRef);

  const handleClickAway = React.useCallback(
    event => {
      // Ignore events that have been `event.preventDefault()` marked.
      if (event.defaultPrevented) {
        return;
      }

      // IE 11 support, which trigger the handleClickAway even after the unbind
      if (!mountedRef.current) {
        return;
      }

      // Do not act if user performed touchmove
      if (movedRef.current) {
        movedRef.current = false;
        return;
      }

      const { current: node } = nodeRef;
      // The child might render null.
      if (!node) {
        return;
      }

      const doc = ownerDocument(node);

      if (
        doc.documentElement &&
        doc.documentElement.contains(event.target) &&
        !node.contains(event.target)
      ) {
        onClickAway(event);
      }
    },
    [mountedRef, onClickAway],
  );

  const handleTouchMove = React.useCallback(() => {
    movedRef.current = true;
  }, []);

  const listenerProps = {};
  if (mouseEvent !== false) {
    listenerProps[mouseEvent] = handleClickAway;
  }
  if (touchEvent !== false) {
    listenerProps[touchEvent] = handleClickAway;
    listenerProps.onTouchMove = handleTouchMove;
  }

  return (
    <React.Fragment>
      {React.cloneElement(children, { ref: handleRef })}
      <EventListener target="document" {...listenerProps} />
    </React.Fragment>
  );
}

ClickAwayListener.propTypes = {
  /**
   * The wrapped element.
   *
   * ⚠️The component used as a child [must be able to hold a ref](/guides/composition/#children).
   */
  children: PropTypes.element.isRequired,
  /**
   * The mouse event to listen to. You can disable the listener by providing `false`.
   */
  mouseEvent: PropTypes.oneOf(['onClick', 'onMouseDown', 'onMouseUp', false]),
  /**
   * Callback fired when a "click away" event is detected.
   */
  onClickAway: PropTypes.func.isRequired,
  /**
   * The touch event to listen to. You can disable the listener by providing `false`.
   */
  touchEvent: PropTypes.oneOf(['onTouchStart', 'onTouchEnd', false]),
};

if (process.env.NODE_ENV !== 'production') {
  // eslint-disable-next-line
  ClickAwayListener['propTypes' + ''] = exactProp(ClickAwayListener.propTypes);
}

ClickAwayListener.defaultProps = {
  mouseEvent: 'onMouseUp',
  touchEvent: 'onTouchEnd',
};

export default ClickAwayListener;

~~~

#### 7. bash

~~~
cd /testbed/packages/material-ui/src; cat Modal/TrapFocus.js | head -130; for f in Modal/Modal MenuList/MenuList Popper/Popper RadioGroup/RadioGroup InputBase/InputBase ButtonBase/ButtonBase Select/SelectInput ; do echo "== $f"; grep -n "andleRef\|useForkRef\|OwnRef" $f.js; done
~~~

**Result 7**

~~~
exit code 0, 0.4s
/* eslint-disable consistent-return, jsx-a11y/no-noninteractive-tabindex */

import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import warning from 'warning';
import ownerDocument from '../utils/ownerDocument';
import { useForkRef } from '../utils/reactHelpers';

function TrapFocus(props) {
  const {
    children,
    disableAutoFocus,
    disableEnforceFocus,
    disableRestoreFocus,
    getDoc,
    isEnabled,
    open,
  } = props;
  const ignoreNextEnforceFocus = React.useRef();
  const sentinelStart = React.useRef();
  const sentinelEnd = React.useRef();
  const lastFocus = React.useRef();
  const rootRef = React.useRef();
  // can be removed once we drop support for non ref forwarding class components
  const handleOwnRef = React.useCallback(instance => {
    // #StrictMode ready
    rootRef.current = ReactDOM.findDOMNode(instance);
  }, []);
  const handleRef = useForkRef(children.ref, handleOwnRef);

  // ⚠️ You may rely on React.useMemo as a performance optimization, not as a semantic guarantee.
  // https://reactjs.org/docs/hooks-reference.html#usememo
  React.useMemo(() => {
    if (!open) {
      return;
    }

    lastFocus.current = getDoc().activeElement;
  }, [open]); // eslint-disable-line react-hooks/exhaustive-deps

  React.useEffect(() => {
    if (!open) {
      return;
    }

    const doc = ownerDocument(rootRef.current);

    // We might render an empty child.
    if (!disableAutoFocus && rootRef.current && !rootRef.current.contains(doc.activeElement)) {
      if (!rootRef.current.hasAttribute('tabIndex')) {
        warning(
          false,
          [
            'Material-UI: the modal content node does not accept focus.',
            'For the benefit of assistive technologies, ' +
              'the tabIndex of the node is being set to "-1".',
          ].join('\n'),
        );
        rootRef.current.setAttribute('tabIndex', -1);
      }

      rootRef.current.focus();
    }

    const enforceFocus = () => {
      if (disableEnforceFocus || !isEnabled() || ignoreNextEnforceFocus.current) {
        ignoreNextEnforceFocus.current = false;
        return;
      }

      if (rootRef.current && !rootRef.current.contains(doc.activeElement)) {
        rootRef.current.focus();
      }
    };

    const loopFocus = event => {
      // 9 = Tab
      if (disableEnforceFocus || !isEnabled() || event.keyCode !== 9) {
        return;
      }

      // Make sure the next tab starts from the right place.
      if (doc.activeElement === rootRef.current) {
        // We need to ignore the next enforceFocus as
        // it will try to move the focus back to the rootRef element.
        ignoreNextEnforceFocus.current = true;
        if (event.shiftKey) {
          sentinelEnd.current.focus();
        } else {
          sentinelStart.current.focus();
        }
      }
    };

    doc.addEventListener('focus', enforceFocus, true);
    doc.addEventListener('keydown', loopFocus, true);

    return () => {
      doc.removeEventListener('focus', enforceFocus, true);
      doc.removeEventListener('keydown', loopFocus, true);

      // restoreLastFocus()
      if (!disableRestoreFocus) {
        // Not all elements in IE 11 have a focus method.
        // Because IE 11 market share is low, we accept the restore focus being broken
        // and we silent the issue.
        if (lastFocus.current.focus) {
          lastFocus.current.focus();
        }

        lastFocus.current = null;
      }
    };
  }, [disableAutoFocus, disableEnforceFocus, disableRestoreFocus, isEnabled, open]);

  return (
    <React.Fragment>
      <div tabIndex={0} ref={sentinelStart} data-test="sentinelStart" />
      {React.cloneElement(children, { ref: handleRef })}
      <div tabIndex={0} ref={sentinelEnd} data-test="sentinelEnd" />
    </React.Fragment>
  );
}

/**
 * @ignore - internal component.
 */
TrapFocus.propTypes = {
  /**
== Modal/Modal
== MenuList/MenuList
9:import { useForkRef } from '../utils/reactHelpers';
171:  const handleOwnRef = React.useCallback(instance => {
175:  const handleRef = useForkRef(handleOwnRef, ref);
180:      ref={handleRef}
== Popper/Popper
7:import { useForkRef } from '../utils/reactHelpers';
55:  const handleRef = useForkRef(tooltipRef, ref);
152:        ref={handleRef}
== RadioGroup/RadioGroup
7:import { useForkRef } from '../utils/reactHelpers';
67:  const handleRef = useForkRef(ref, rootRef);
70:    <FormGroup role="radiogroup" ref={handleRef} {...other}>
== InputBase/InputBase
223:  handleRefInput = ref => {
359:      ref: this.handleRefInput,
366:        inputRef: this.handleRefInput,
== ButtonBase/ButtonBase
== Select/SelectInput
7:import { useForkRef } from '../utils/reactHelpers';
56:  const handleRef = useForkRef(ref, inputRef);
59:    handleRef,
284:        ref={handleRef}

~~~

**Solver note**

~~~
Transitions always pass a forked ref to their child, which triggers React's warning. I'm writing tests for useForkRef, Zoom, Fade and Grow first.


~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.test.js",
 "old": "      assert.strictEqual(outerRef.current.textContent, 'has a ref');\n    });\n  });",
 "new": "      assert.strictEqual(outerRef.current.textContent, 'has a ref');\n    });\n\n    describe('forked branches', () => {\n      // forks the ref of its child and its own ref, like the transition components\n      const Outer = React.forwardRef(function Outer(props, ref) {\n        const { children } = props;\n        const handleRef = useForkRef(children.ref, ref);\n\n        return React.cloneElement(children, { ref: handleRef });\n      });\n\n      Outer.propTypes = { children: PropTypes.element.isRequired };\n\n      beforeEach(() => {\n        consoleErrorMock.spy();\n      });\n\n      afterEach(() => {\n        consoleErrorMock.reset();\n      });\n\n      it('does nothing if none of the forked branches requires a ref', () => {\n        function Inner() {\n          return <div />;\n        }\n\n        mount(\n          <Outer>\n            <Inner />\n          </Outer>,\n        );\n\n        assert.strictEqual(consoleErrorMock.callCount(), 0);\n      });\n\n      it('returns null for null and undefined refs', () => {\n        const results = [];\n        function Component(props) {\n          // eslint-disable-next-line react/prop-types\n          results.push(useForkRef(props.refA, props.refB));\n          return null;\n        }\n\n        mount(<Component />);\n        mount(<Component refA={null} />);\n        mount(<Component refA={null} refB={null} />);\n\n        assert.deepEqual(results, [null, null, null]);\n      });\n\n      it('forks if only one of the branches requires a ref', () => {\n        const outerRef = React.createRef();\n        mount(\n          <Outer ref={outerRef}>\n            <div id=\"outer\" />\n          </Outer>,\n        );\n        assert.strictEqual(outerRef.current.id, 'outer');\n\n        const childRef = React.createRef();\n        mount(\n          <Outer>\n            <div id=\"inner\" ref={childRef} />\n          </Outer>,\n        );\n        assert.strictEqual(childRef.current.id, 'inner');\n        assert.strictEqual(consoleErrorMock.callCount(), 0);\n      });\n\n      it('attaches and cleans up refs that are added and removed later', () => {\n        const ref = React.createRef();\n        function Component(props) {\n          // eslint-disable-next-line react/prop-types\n          return <div id=\"test\" ref={useForkRef(props.innerRef, null)} />;\n        }\n\n        const wrapper = mount(<Component />);\n        wrapper.setProps({ innerRef: ref });\n        assert.strictEqual(ref.current.id, 'test');\n        wrapper.setProps({ innerRef: null });\n        assert.strictEqual(ref.current, null);\n      });\n\n      it('still warns if a ref is required but cannot be held', () => {\n        function InnerWithoutRef() {\n          return <div />;\n        }\n\n        mount(\n          <Outer ref={React.createRef()}>\n            <InnerWithoutRef />\n          </Outer>,\n        );\n\n        assert.strictEqual(consoleErrorMock.callCount(), 1);\n        assert.include(\n          consoleErrorMock.args()[0][0],\n          'Function components cannot be given refs',\n        );\n      });\n    });\n  });"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/utils/reactHelpers.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.test.js",
 "old": "import { mount } from 'enzyme';\n",
 "new": "import { mount } from 'enzyme';\nimport consoleErrorMock from 'test/utils/consoleErrorMock';\n"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/utils/reactHelpers.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/Zoom/Zoom.test.js",
 "old": "  describe('prop: appear', () => {",
 "new": "  describe('prop: children', () => {\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    it('accepts a function component that cannot hold a ref', () => {\n      // same structure as the <Field /> of formik\n      const InputField = ({ field, ...props }) => (\n        <TextField variant=\"outlined\" margin=\"dense\" fullWidth {...field} {...props} />\n      );\n      const Field = ({ component: Component, name, ...props }) => (\n        <Component field={{ name }} {...props} />\n      );\n      const handleEnter = spy();\n\n      const wrapper = mount(\n        <Zoom in onEnter={handleEnter}>\n          <Field name=\"title\" type=\"text\" component={InputField} />\n        </Zoom>,\n      );\n\n      assert.strictEqual(consoleErrorMock.callCount(), 0);\n      assert.strictEqual(handleEnter.callCount, 1);\n      assert.strictEqual(handleEnter.args[0][0], wrapper.getDOMNode());\n    });\n  });\n\n  describe('prop: appear', () => {"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/Zoom/Zoom.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Zoom/Zoom.test.js",
 "old": "import Zoom from './Zoom';\n",
 "new": "import consoleErrorMock from 'test/utils/consoleErrorMock';\nimport TextField from '../TextField';\nimport Zoom from './Zoom';\n"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Zoom/Zoom.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Fade/Fade.test.js",
 "old": "  describe('prop: appear', () => {",
 "new": "  describe('prop: children', () => {\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    it('accepts a function component that cannot hold a ref', () => {\n      const FadeChild = props => <div {...props} />;\n      const handleEnter = spy();\n\n      const wrapper = mount(\n        <Fade in onEnter={handleEnter}>\n          <FadeChild />\n        </Fade>,\n      );\n\n      assert.strictEqual(consoleErrorMock.callCount(), 0);\n      assert.strictEqual(handleEnter.args[0][0], wrapper.getDOMNode());\n    });\n  });\n\n  describe('prop: appear', () => {"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Fade/Fade.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/Fade/Fade.test.js",
 "old": "import Fade from './Fade';\n",
 "new": "import consoleErrorMock from 'test/utils/consoleErrorMock';\nimport Fade from './Fade';\n"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/Fade/Fade.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/Grow/Grow.test.js",
 "old": "  describe('prop: timeout', () => {",
 "new": "  describe('prop: children', () => {\n    let looseMount;\n\n    before(() => {\n      // StrictModeViolation: react-transition-group uses findDOMNode\n      looseMount = createMount({ strict: false });\n    });\n\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    after(() => {\n      looseMount.cleanUp();\n    });\n\n    it('accepts a function component that cannot hold a ref', () => {\n      const GrowChild = props => <div {...props} />;\n      const handleEnter = spy();\n\n      const wrapper = looseMount(\n        <Grow in onEnter={handleEnter}>\n          <GrowChild />\n        </Grow>,\n      );\n\n      assert.strictEqual(consoleErrorMock.callCount(), 0);\n      assert.strictEqual(handleEnter.args[0][0], wrapper.getDOMNode());\n    });\n  });\n\n  describe('prop: timeout', () => {"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/Grow/Grow.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/Grow/Grow.test.js",
 "old": "import Grow from './Grow';\n",
 "new": "import consoleErrorMock from 'test/utils/consoleErrorMock';\nimport Grow from './Grow';\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/Grow/Grow.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
cd /testbed/packages/material-ui/src; NODE_ENV=test; cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{utils/reactHelpers,Zoom/Zoom,Fade/Fade,Grow/Grow}.test.js 2>&1 | sed -n '/passing/,$p'
~~~

**Result 16**

~~~
exit code 124 (went idle without ending and was stopped), 121.0s
  13 passing (690ms)
  38 failing

  1) utils/reactHelpers.js
       useForkRef
         forked branches
           does nothing if none of the forked branches requires a ref:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/utils/reactHelpers.test.js:119:16)
      at processImmediate (node:internal/timers:466:21)

  2) utils/reactHelpers.js
       useForkRef
         forked branches
           returns null for null and undefined refs:

      AssertionError: expected [ [Function], [Function], [Function] ] to deeply equal [ null, null, null ]
      + expected - actual

       [
      -  [Function]
      -  [Function]
      -  [Function]
      +  [null]
      +  [null]
      +  [null]
       ]

      at Context.deepEqual (packages/material-ui/src/utils/reactHelpers.test.js:134:16)
      at processImmediate (node:internal/timers:466:21)

  3) utils/reactHelpers.js
       useForkRef
         forked branches
           forks if only one of the branches requires a ref:
     AssertionError: expected undefined to equal 'outer'
      at Context.strictEqual (packages/material-ui/src/utils/reactHelpers.test.js:144:16)
      at processImmediate (node:internal/timers:466:21)

  4) utils/reactHelpers.js
       useForkRef
         forked branches
           still warns if a ref is required but cannot be held:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/utils/reactHelpers.test.js:181:16)
      at processImmediate (node:internal/timers:466:21)

  5) <Zoom />
       transition lifecycle
         "before all" hook:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:9130:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9388:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:19396:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:20307:7)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:20219:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:20193:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:20062:5)
      at scheduleWork (node_modules/react-dom/cjs/react-dom.development.js:19876:5)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:20537:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:20565:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:20622:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:20918:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:21070:12)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:21143:9
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:20424:10)
      at Object.unmountComponentAtNode (node_modules/react-dom/cjs/react-dom.development.js:21142:7)
      at unmountComponentAtNode (packages/material-ui/src/test-utils/createMount.js:47:16)
      at Context.mount (packages/material-ui/src/Zoom/Zoom.test.js:47:17)
      at processImmediate (node:internal/timers:466:21)

  6) <Zoom />
       prop: children
         accepts a function component that cannot hold a ref:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Zoom/Zoom.test.js:164:14)
      at processImmediate (node:internal/timers:466:21)

  7) <Zoom />
       prop: appear
         should work when initially hidden: appear=true:

      AssertionError: expected { Object (transform, visibility) } to deeply equal { Object (transform, visibility) }
      + expected - actual

       {
      -  "transform": "scale(1)"
      -  "visibility": [undefined]
      +  "transform": "scale(0)"
      +  "visibility": "hidden"
       }

      at Context.deepEqual (packages/material-ui/src/Zoom/Zoom.test.js:176:14)
      at processImmediate (node:internal/timers:466:21)

  8) <Zoom />
       prop: appear
         should work when initially hidden: appear=false:

      AssertionError: expected { Object (transform, visibility) } to deeply equal { Object (transform, visibility) }
      + expected - actual

       {
      -  "transform": "scale(1)"
      -  "visibility": [undefined]
      +  "transform": "scale(0)"
      +  "visibility": "hidden"
       }

      at Context.deepEqual (packages/material-ui/src/Zoom/Zoom.test.js:188:14)
      at processImmediate (node:internal/timers:466:21)

  9) <Fade />
       Material-UI component API
         applies the className to the root component:
     Error: Method “hasClass” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.hasClass (node_modules/enzyme/build/ReactWrapper.js:1333:21)
      at Context.hasClass (packages/material-ui/src/test-utils/describeConformance.js:52:39)
      at processImmediate (node:internal/timers:466:21)

  10) <Fade />
       Material-UI component API
         does spread props to the root component:
     Error: Method “getElement” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.getElement (node_modules/enzyme/build/ReactWrapper.js:211:21)
      at getElement (packages/material-ui/src/test-utils/describeConformance.js:24:64)
      at Context.findRootComponent (packages/material-ui/src/test-utils/describeConformance.js:93:18)
      at processImmediate (node:internal/timers:466:21)

  11) <Fade />
       transition lifecycle
         in
           handleEnter()

...[535 characters omitted]...
at processImmediate (node:internal/timers:466:21)

  13) <Fade />
       transition lifecycle
         in
           handleEntering()
             should call handleEntering():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:86:18)
      at processImmediate (node:internal/timers:466:21)

  14) <Fade />
       transition lifecycle
         in
           handleEntered()
             should call handleEntered():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:94:18)
      at processImmediate (node:internal/timers:466:21)

  15) <Fade />
       transition lifecycle
         out
           handleExit()
             should call handleExit():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:108:18)
      at processImmediate (node:internal/timers:466:21)

  16) <Fade />
       transition lifecycle
         out
           handleExit()
             should set style properties:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Fade/Fade.test.js:114:13)
      at processImmediate (node:internal/timers:466:21)

  17) <Fade />
       transition lifecycle
         out
           handleExiting()
             should call handleExiting():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:122:18)
      at processImmediate (node:internal/timers:466:21)

  18) <Fade />
       transition lifecycle
         out
           handleExited()
             should call handleExited():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:130:18)
      at processImmediate (node:internal/timers:466:21)

  19) <Fade />
       prop: children
         accepts a function component that cannot hold a ref:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Fade/Fade.test.js:157:26)
      at processImmediate (node:internal/timers:466:21)

  20) <Fade />
       prop: appear
         should work when initially hidden, appear=true:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.props (node_modules/enzyme/build/ReactWrapper.js:1013:21)
      at Context.props (packages/material-ui/src/Fade/Fade.test.js:168:44)
      at processImmediate (node:internal/timers:466:21)

  21) <Fade />
       prop: appear
         should work when initially hidden, appear=false:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.props (node_modules/enzyme/build/ReactWrapper.js:1013:21)
      at Context.props (packages/material-ui/src/Fade/Fade.test.js:180:44)
      at processImmediate (node:internal/timers:466:21)

  22) <Grow />
       Material-UI component API
         applies the className to the root component:
     Error: Method “hasClass” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.hasClass (node_modules/enzyme/build/ReactWrapper.js:1333:21)
      at Context.hasClass (packages/material-ui/src/test-utils/describeConformance.js:52:39)
      at processImmediate (node:internal/timers:466:21)

  23) <Grow />
       Material-UI component API
         does spread props to the root component:
     Error: Method “getElement” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.getElement (node_modules/enzyme/build/ReactWrapper.js:211:21)
      at getElement (packages/material-ui/src/test-utils/describeConformance.js:24:64)
      at Context.findRootComponent (packages/material-ui/src/test-utils/describeConformance.js:93:18)
      at processImmediate (node:internal/timers:466:21)

  24) <Grow />
       transition lifecycle
         in
           handleEnter()
             should call handleEnter():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:76:18)
      at processImmediate (node:internal/timers:466:21)

  25) <Grow />
       transition lifecycle
         in
           handleEnter()
             should set style properties:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Grow/Grow.test.js:82:13)
      at processImmediate (node:internal/timers:466:21)

  26) <Grow />
       transition lifecycle
         in
           handleEntering()
             should call handleEntering():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:90:18)
      at processImmediate (node:internal/timers:466:21)

  27) <Grow />
       transition lifecycle
         in
           handleEntered()
             should call handleEntered():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:98:18)
      at processImmediate (node:internal/timers:466:21)

  28) <Grow />
       transition lifecycle
         out
           handleExit()
             should call handleExit():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:112:18)
      at processImmediate (node:internal/timers:466:21)

  29) <Grow />
       transition lifecycle
         out
           handleExit()
             should set style properties:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Grow/Grow.test.js:117:30)
      at processImmediate (node:internal/timers:466:21)

  30) <Grow />
       transition lifecycle
         out
           handleExiting()
             should call handleExiting():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:128:18)
      at processImmediate (node:internal/timers:466:21)

  31) <Grow />
       transition lifecycle
         out
           handleExited()
             should call handleExited():

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:136:18)
      at processImmediate (node:internal/timers:466:21)

  32) <Grow />
       prop: children
         accepts a function component that cannot hold a ref:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Grow/Grow.test.js:174:26)
      at processImmediate (node:internal/timers:466:21)

  33) <Grow />
       prop: timeout
         onEnter
           should create proper easeOut animation:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Grow/Grow.test.js:205:22)
      at processImmediate (node:internal/timers:466:21)

  34) <Grow />
       prop: timeout
         onEnter
           should delay based on height when timeout is auto:
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1718:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:321:21)
      at Context.instance (packages/material-ui/src/Grow/Grow.test.js:223:34)
      at processImmediate (node:internal/timers:466:21)

  35) <Grow />
       prop: timeout
         onEnter
           should use timeout as delay when timeout is number:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:256:16)
      at processImmediate (node:internal/timers:466:21)

  36) <Grow />
       prop: timeout
         onExit
           should delay based on height when timeout is auto:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:277:16)
      at processImmediate (node:internal/timers:466:21)

  37) <Grow />
       prop: timeout
         onExit
           should use timeout as delay when timeout is number:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:294:16)
      at processImmediate (node:internal/timers:466:21)

  38) <Grow />
       prop: timeout
         onExit
           should create proper sharp animation:
     TypeError: Cannot read properties of undefined (reading '0')
      at Context.<anonymous> (packages/material-ui/src/Grow/Grow.test.js:314:22)
      at processImmediate (node:internal/timers:466:21)



Terminated

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
Tests 1 and 2 fail for the reported reason, and tests 3 and 4 are my error since enzyme drops a `ref` on the root. I'm checking whether the `performance.mark` failures predate my change.


~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.test.js",
 "old": "          <Outer ref={outerRef}>\n            <div id=\"outer\" />\n          </Outer>,",
 "new": "          // enzyme does not forward the ref of the root element\n          <div>\n            <Outer ref={outerRef}>\n              <div id=\"outer\" />\n            </Outer>\n          </div>,"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/utils/reactHelpers.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.test.js",
 "old": "          <Outer ref={React.createRef()}>\n            <InnerWithoutRef />\n          </Outer>,",
 "new": "          <div>\n            <Outer ref={React.createRef()}>\n              <InnerWithoutRef />\n            </Outer>\n          </div>,"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/utils/reactHelpers.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
cd /testbed; cat test/mocha.opts test/utils/performance.js test/utils/setup.js; git diff HEAD package.json; node -v; for f in Zoom Fade Grow; do mkdir -p /tmp/o; done
for f in Collapse/Collapse Slide/Slide; do NODE_ENV=test npx mocha --exit packages/material-ui/src/$f.test.js 2>&1 | grep -E "passing|failing|performance.mark is"; done
for f in utils/reactHelpers Zoom/Zoom Fade/Fade Grow/Grow; do echo "== $f"; NODE_ENV=test npx mocha --exit -g "children|useForkRef|appear" packages/material-ui/src/$f.test.js 2>&1 | sed -n '/passing/,$p' | head -60; done
~~~

**Result 19**

~~~
exit code 0, 34.1s
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
// Waiting
// - https://github.com/sinonjs/lolex/issues/136
// - https://github.com/sinonjs/lolex/issues/170
// to be fixed.
window.performance = {
  now: () => new Date().getTime(),
};
const createDOM = require('./createDOM');

process.browser = true;

createDOM();
require('./init');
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
v16.20.2
  7 passing (436ms)
  12 failing
     TypeError: performance.mark is not a function
  6 passing (494ms)
  11 failing
     TypeError: performance.mark is not a function
== utils/reactHelpers
  3 passing (423ms)
  3 failing

  1) utils/reactHelpers.js
       useForkRef
         forked branches
           does nothing if none of the forked branches requires a ref:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/utils/reactHelpers.test.js:119:16)
      at processImmediate (node:internal/timers:466:21)

  2) utils/reactHelpers.js
       useForkRef
         forked branches
           returns null for null and undefined refs:

      AssertionError: expected [ [Function], [Function], [Function] ] to deeply equal [ null, null, null ]
      + expected - actual

       [
      -  [Function]
      -  [Function]
      -  [Function]
      +  [null]
      +  [null]
      +  [null]
       ]

      at Context.deepEqual (packages/material-ui/src/utils/reactHelpers.test.js:134:16)
      at processImmediate (node:internal/timers:466:21)

  3) utils/reactHelpers.js
       useForkRef
         forked branches
           still warns if a ref is required but cannot be held:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/utils/reactHelpers.test.js:186:16)
      at processImmediate (node:internal/timers:466:21)



== Zoom/Zoom
  2 passing (768ms)
  1 failing

  1) <Zoom />
       prop: children
         accepts a function component that cannot hold a ref:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/Zoom/Zoom.test.js:163:14)
      at processImmediate (node:internal/timers:466:21)



== Fade/Fade
  2 passing (817ms)
  1 failing

  1) <Fade />
       prop: children
         accepts a function component that cannot hold a ref:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/Fade/Fade.test.js:156:14)
      at processImmediate (node:internal/timers:466:21)



== Grow/Grow
  0 passing (735ms)
  1 failing

  1) <Grow />
       prop: children
         accepts a function component that cannot hold a ref:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/Grow/Grow.test.js:173:14)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The performance.mark errors also appear in the Collapse and Slide tests, caused by fake timers on Node 16 rather than my changes. The new cases now fail only for the intended reason, and I'm moving on to the fix in the shared hook.


~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.js",
 "old": "   * This will create a new function if the ref props change.\n   * This means react will call the old forkRef with `null` and the new forkRef\n   * with the ref. Cleanup naturally emerges from this behavior\n   */\n  return React.useCallback(\n    refValue => {\n      setRef(refA, refValue);\n      setRef(refB, refValue);\n    },\n    [refA, refB],\n  );\n}",
 "new": "   * This will create a new function if the ref props change and are defined.\n   * This means react will call the old forkRef with `null` and the new forkRef\n   * with the ref. Cleanup naturally emerges from this behavior\n   *\n   * If neither ref is defined there is nothing to fork. Returning `null` lets\n   * components that can't hold a ref be used without a warning from react.\n   */\n  return React.useMemo(() => {\n    if (refA == null && refB == null) {\n      return null;\n    }\n    return refValue => {\n      setRef(refA, refValue);\n      setRef(refB, refValue);\n    };\n  }, [refA, refB]);\n}"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/utils/reactHelpers.js (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; for f in utils/reactHelpers Zoom/Zoom Fade/Fade Grow/Grow; do echo \"== $f\"; NODE_ENV=test npx mocha --exit -g \"children|useForkRef|appear\" packages/material-ui/src/$f.test.js 2>&1 | sed -n '/passing/,$p' | head -40; done\n# whole-suite check with performance.mark available, outside the repo\ncat > /tmp/perf.js <<'E'\nconst p = window.performance;\nconst add = o => { ['mark','measure','clearMarks','clearMeasures'].forEach(k => { if (o && !o[k]) o[k] = () => {}; }); };\nlet cur = p; add(cur);\nObject.defineProperty(global, 'performance', { configurable: true, get: () => { add(cur); return cur; }, set: v => { cur = v; add(cur); } });\nE\nNODE_ENV=test npx mocha --exit --file /tmp/perf.js 'packages/material-ui/src/**/*.test.js' 'packages/material-ui-lab/src/**/*.test.js' 2>&1 | sed -n '/passing/,$p' | grep -vE \"^\\s+at \" | head -80\nnpx eslint packages/material-ui/src/utils packages/material-ui/src/{Zoom,Fade,Grow}; npx prettier --check packages/material-ui/src/utils/reactHelpers*.js; git status --short",
 "timeout_s": 600
}
~~~

**Result 21**

~~~
exit code 0, 21.4s
== utils/reactHelpers
  6 passing (269ms)

== Zoom/Zoom
  3 passing (606ms)

== Fade/Fade
  3 passing (335ms)

== Grow/Grow
  1 passing (449ms)


/testbed/packages/material-ui/src/Zoom/Zoom.test.js
  149:29  error  'field' is missing in props validation      react/prop-types
  152:24  error  'component' is missing in props validation  react/prop-types
  152:46  error  'name' is missing in props validation       react/prop-types

✖ 3 problems (3 errors, 0 warnings)

Checking formatting...
packages/material-ui/src/utils/reactHelpers.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
 M package.json
 M packages/material-ui/src/Fade/Fade.test.js
 M packages/material-ui/src/Grow/Grow.test.js
 M packages/material-ui/src/Zoom/Zoom.test.js
 M packages/material-ui/src/utils/reactHelpers.js
 M packages/material-ui/src/utils/reactHelpers.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The target tests pass. The full-suite run printed nothing, so I'll fix my shim and compare the results with the original hook. I'll also clean up the lint errors in the tests.
~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui/src/Zoom/Zoom.test.js",
 "old": "      // same structure as the <Field /> of formik\n",
 "new": "      // same structure as the <Field /> of formik\n      /* eslint-disable react/prop-types */\n"
}
~~~

**Result 22**

~~~
Edited packages/material-ui/src/Zoom/Zoom.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui/src/Zoom/Zoom.test.js",
 "old": "        <Component field={{ name }} {...props} />\n      );\n",
 "new": "        <Component field={{ name }} {...props} />\n      );\n      /* eslint-enable react/prop-types */\n"
}
~~~

**Result 23**

~~~
Edited packages/material-ui/src/Zoom/Zoom.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/utils/reactHelpers.test.js",
 "old": "        assert.include(\n          consoleErrorMock.args()[0][0],\n          'Function components cannot be given refs',\n        );",
 "new": "        assert.include(consoleErrorMock.args()[0][0], 'Function components cannot be given refs');"
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/utils/reactHelpers.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/perf.js <<'E'\n// React reads the global `performance`; sinon's fake one lacks mark/measure on this node version\nconst names = ['mark', 'measure', 'clearMarks', 'clearMeasures'];\nnames.forEach(k => { if (!Object.prototype[k]) Object.defineProperty(Object.prototype, k, { configurable: true, writable: true, enumerable: false, value() {} }); });\nE\nrun(){ NODE_ENV=test npx mocha --exit --require /tmp/perf.js 'packages/material-ui/src/**/*.test.js' 'packages/material-ui-lab/src/**/*.test.js' > $1 2>&1; grep -nE \"passing|failing|pending\" $1 || tail -20 $1; grep -E \"^  +[0-9]+\\) \" -A5 $1 | head -60; }\nrun /tmp/after.txt\nnpx eslint packages/material-ui/src/utils packages/material-ui/src/{Zoom,Fade,Grow}; npx prettier --check packages/material-ui/src/{utils/reactHelpers*,Zoom/*,Fade/*,Grow/*}.js; cat packages/material-ui/package.json | grep typescript; cd packages/material-ui && (npx tsc -p tsconfig.json --noEmit 2>&1 | tail -5)",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 20.3s
    at Object.<anonymous> (/testbed/packages/material-ui/src/AppBar/AppBar.test.js:9:1)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at /testbed/node_modules/mocha/lib/mocha.js:250:27
    at Array.forEach (<anonymous>)
    at Mocha.loadFiles (/testbed/node_modules/mocha/lib/mocha.js:247:14)
    at Mocha.run (/testbed/node_modules/mocha/lib/mocha.js:576:10)
    at Object.<anonymous> (/testbed/node_modules/mocha/bin/_mocha:637:18)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:81:12)
    at node:internal/main/run_main_module:22:47
Checking formatting...
All matched files use Prettier code style!
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""
../../node_modules/@types/sinon/index.d.ts(1539,9): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,10): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,41): error TS1005: '(' expected.
../../node_modules/@types/sinon/index.d.ts(1540,5): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1750,1): error TS1128: Declaration or statement expected.

~~~

#### 26. bash

~~~
{
 "command": "cd /testbed; head -4 /tmp/after.txt | cut -c1-300\n# mark/measure on whatever object is `performance`\none(){ out=$(NODE_ENV=test timeout 100 npx mocha --exit $R $1 2>&1); echo \"$1 $(echo \"$out\" | grep -oE '[0-9]+ (passing|failing)' | tr '\\n' ' ') $(echo \"$out\" | grep -m1 -E 'Error: ' | cut -c1-140)\"; }\nexport -f one\nexport R=\"\"\nfind packages/material-ui/src packages/material-ui-lab/src -name '*.test.js' | sort | xargs -P 8 -I{} bash -c 'one {}' > /tmp/plain.txt\ngrep -c . /tmp/plain.txt; grep -v failing /tmp/plain.txt | grep -c passing; grep -E \"failing|Error\" /tmp/plain.txt; grep -v passing /tmp/plain.txt",
 "timeout_s": 1500
}
~~~

**Result 26**

~~~
exit code 1, 508.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
/testbed/node_modules/nwsapi/src/nwsapi.js:1324
      for (var i = 0, l = f.length, r = false; l > i; ++i)
                            ^
154
136
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js 17 passing 2 failing       Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/
packages/material-ui/src/ButtonBase/Ripple.test.js 8 passing 1 failing       TypeError: performance.mark is not a function
packages/material-ui/src/ButtonBase/ButtonBase.test.js 29 passing 18 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Collapse/Collapse.test.js 7 passing 12 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Fade/Fade.test.js 3 passing 4 failing       TypeError: performance.mark is not a function
packages/material-ui/src/GridListTile/GridListTile.test.js 10 passing 1 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Grow/Grow.test.js 3 passing 8 failing       TypeError: performance.mark is not a function
packages/material-ui/src/InputBase/Textarea.test.js 8 passing 1 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Popper/Popper.test.js 15 passing 1 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Portal/Portal.test.js 11 passing 1 failing       Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/
packages/material-ui/src/Select/SelectInput.test.js 20 passing 11 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Slide/Slide.test.js 6 passing 11 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Popover/Popover.test.js 31 passing 57 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Snackbar/Snackbar.test.js 11 passing 11 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Tabs/ScrollbarSize.test.js 0 passing 3 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Tabs/Tabs.test.js 23 passing 12 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Zoom/Zoom.test.js 3 passing 4 failing       TypeError: performance.mark is not a function
packages/material-ui/src/Tooltip/Tooltip.test.js 0 passing 27 failing       TypeError: performance.mark is not a function

~~~

**Solver note**

~~~
Every failing test file hits the environment's `performance.mark` error or a timeout, so I'm adding the missing methods to sinon's fake clock from outside the repo and rerunning against a scratch copy with the original hook.


~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/perf.js <<'E'\nconst sinon = require('/testbed/node_modules/sinon');\nconst orig = sinon.useFakeTimers;\nconst noop = () => {};\nsinon.useFakeTimers = function (...a) {\n  const c = orig.apply(this, a);\n  [global.performance, global.window && window.performance].forEach(p => { if (p) ['mark','measure','clearMarks','clearMeasures'].forEach(k => { if (!p[k]) p[k] = noop; }); });\n  return c;\n};\nE\nmkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules\nfor p in material-ui material-ui-lab material-ui-styles material-ui-system material-ui-utils; do [ -d packages/$p/node_modules ] && ln -s /testbed/packages/$p/node_modules /tmp/base/packages/$p/node_modules; done\none(){ out=$(NODE_ENV=test timeout 100 npx mocha --exit --require /tmp/perf.js $1 2>&1); echo \"$1 $(echo \"$out\" | grep -oE '[0-9]+ (passing|failing)' | tr '\\n' ' ') $(echo \"$out\" | grep -m1 -E 'Error: ' | cut -c1-140)\"; }\nexport -f one\nL=$(grep failing /tmp/plain.txt | cut -d' ' -f1)\necho AFTER; echo \"$L\" | xargs -P 3 -I{} bash -c 'one {}' | sort\ncd /tmp/base; echo BASE; echo \"$L\" | xargs -P 3 -I{} bash -c 'one {}' | sort",
 "timeout_s": 900
}
~~~

**Result 27**

~~~
exit code 0, 384.4s
AFTER
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js 16 passing 3 failing       Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/
packages/material-ui/src/ButtonBase/ButtonBase.test.js 47 passing
packages/material-ui/src/ButtonBase/Ripple.test.js 9 passing
packages/material-ui/src/Collapse/Collapse.test.js 23 passing
packages/material-ui/src/Fade/Fade.test.js 14 passing
packages/material-ui/src/GridListTile/GridListTile.test.js 11 passing
packages/material-ui/src/Grow/Grow.test.js 18 passing
packages/material-ui/src/InputBase/Textarea.test.js 9 passing
packages/material-ui/src/Popover/Popover.test.js 85 passing 3 failing  Error: Uncaught [Error: Warning: Function components cannot be given refs. Attempts to access this ref will fail. Did you mean to use React.
packages/material-ui/src/Popper/Popper.test.js 16 passing 1 failing       Error: done() called multiple times
packages/material-ui/src/Portal/Portal.test.js 12 passing
packages/material-ui/src/Select/SelectInput.test.js 38 passing
packages/material-ui/src/Slide/Slide.test.js 28 passing
packages/material-ui/src/Snackbar/Snackbar.test.js 22 passing
packages/material-ui/src/Tabs/ScrollbarSize.test.js 4 passing
packages/material-ui/src/Tabs/Tabs.test.js 36 passing
packages/material-ui/src/Tooltip/Tooltip.test.js 27 passing
packages/material-ui/src/Zoom/Zoom.test.js 14 passing
BASE
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js 17 passing 2 failing       Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/
packages/material-ui/src/ButtonBase/ButtonBase.test.js 47 passing
packages/material-ui/src/ButtonBase/Ripple.test.js 9 passing
packages/material-ui/src/Collapse/Collapse.test.js 23 passing
packages/material-ui/src/Fade/Fade.test.js 13 passing
packages/material-ui/src/GridListTile/GridListTile.test.js 11 passing
packages/material-ui/src/Grow/Grow.test.js 17 passing
packages/material-ui/src/InputBase/Textarea.test.js 9 passing
packages/material-ui/src/Popover/Popover.test.js 85 passing 3 failing  Error: Uncaught [Error: Warning: Function components cannot be given refs. Attempts to access this ref will fail. Did you mean to use React.
packages/material-ui/src/Popper/Popper.test.js 16 passing
packages/material-ui/src/Portal/Portal.test.js 11 passing 1 failing       Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/
packages/material-ui/src/Select/SelectInput.test.js 38 passing
packages/material-ui/src/Slide/Slide.test.js 28 passing
packages/material-ui/src/Snackbar/Snackbar.test.js 22 passing
packages/material-ui/src/Tabs/ScrollbarSize.test.js 4 passing
packages/material-ui/src/Tabs/Tabs.test.js 36 passing
packages/material-ui/src/Tooltip/Tooltip.test.js 27 passing
packages/material-ui/src/Zoom/Zoom.test.js 13 passing

~~~

**Assistant**

~~~
Two files differ slightly, Popper and SpeedDial. I'll repeat both on each side to see whether they're flaky.
~~~

#### 28. bash

~~~
{
 "command": "one(){ NODE_ENV=test timeout 100 npx mocha --exit --require /tmp/perf.js $1 2>&1 | grep -oE '[0-9]+ (passing|failing)|^ +(should|can|.*):$|done\\(\\) called multiple times' | tr '\\n' ' '; echo; }\nfor d in /testbed /tmp/base; do cd $d; echo \"== $d\"; for i in 1 2 3 4; do one packages/material-ui/src/Popper/Popper.test.js; one packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js; done; done",
 "timeout_s": 900
}
~~~

**Result 28**

~~~
exit code 0, 196.6s
== /testbed
16 passing 1 failing          should pass all popperOptions to popperjs: done() called multiple times
18 passing 1 failing            considers arrow keys with the same orientation:
16 passing 1 failing          should pass all popperOptions to popperjs: done() called multiple times
19 passing
16 passing 1 failing          should pass all popperOptions to popperjs: done() called multiple times
19 passing
16 passing
19 passing
== /tmp/base
16 passing 1 failing          should pass all popperOptions to popperjs: done() called multiple times
19 passing
16 passing
19 passing
16 passing
19 passing
16 passing
19 passing

~~~

**Assistant**

~~~
`Zoom` now accepts a function component such as Formik's `<Field/>` as its direct child, with no wrapping `<div>` and no React warning. The same fix covers `Fade` and `Grow`.

**Cause:** the transitions combine the child's ref and their own ref through the internal `useForkRef` hook. That hook always returned a callback, even when neither ref was set. React then warned because a plain function component can't take a ref.

**Fix:** in `packages/material-ui/src/utils/reactHelpers.js`, `useForkRef` now returns `null` when both refs are missing. If either ref is set, it works as before. No public types changed.

**Tests:** I added cases for `useForkRef`, `Zoom` (a Formik-like `Field` rendering a `TextField`), `Fade` and `Grow`. All of them pass, and ESLint is clean on the files I changed.
- **Fake timers on Node 16:** 18 of the 154 core and lab test files failed when run one by one. Most hit `performance.mark is not a function`, because the fake timers lack that method here.
- **Rerun with a workaround:** I reran those files with the missing methods added from outside the repo, on both the original code and the fix. Three `Popover` tests fail both ways, and `Popper`, `SpeedDial` and `Portal` fail intermittently. `Popper` failed more often with the fix (3 of 4 repeat runs against 1 of 4), but it always has a ref set, so this change doesn't affect it.
- **Type check:** `tsc` stops on syntax errors in the installed `@types/sinon`, so I couldn't type-check the package. The change doesn't touch any types.

**Still needs a ref:**
- **`Slide`, `Tooltip` and `ClickAwayListener`:** these use the child's DOM node themselves, so a plain function child still warns. It needs `React.forwardRef`, as the composition guide describes.
- **`Zoom`, `Fade` and `Grow`:** you'll still get the warning if you pass a `ref` to one of these and its child can't hold it.

The child also has to pass `style` on to its DOM element, as the issue's `InputField` does, or the animation won't show.
~~~

Session completed.
