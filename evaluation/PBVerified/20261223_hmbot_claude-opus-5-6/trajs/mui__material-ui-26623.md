# mui__material-ui-26623

Local evaluation result: unresolved.

Submitted patch SHA-256: `668e380cce7445bb06f8539f55613442d34c6fe0f09050e159c4d51d2d24a5f9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls packages packages/*/src/Slide; cat packages/material-ui/src/Slide/Slide.js packages/material-ui/src/Slide/Slide.d.ts; cat docs/pages/api-docs/slide.md docs/translations/api-docs/slide/slide.json docs/pages/api-docs/slide.json; grep -n '"' package.json | head -70
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Slide/Slide.test.js; grep -rn "setTranslateValue\|Slide/Slide" packages docs/src docs/pages --include=*.js --include=*.ts --include=*.tsx --include=*.md -l --exclude-dir=node_modules --exclude-dir=build
~~~

**Result 1**

~~~
exit code 0, 1.2s
f336e03acf [Radio] Fix size prop forwarding with custom icons (#27656)
b664debd65 [core] Remove mocks of require.context in markdown loader (#27406)
49d4ac1db3 [codemod] Fix filename case sensitive duplicate
 M package.json
 M yarn.lock
?? custom-reporter.js
packages:
eslint-plugin-material-ui
material-ui
material-ui-codemod
material-ui-docs
material-ui-envinfo
material-ui-icons
material-ui-lab
material-ui-private-theming
material-ui-styled-engine
material-ui-styled-engine-sc
material-ui-styles
material-ui-system
material-ui-types
material-ui-unstyled
material-ui-utils
netlify-plugin-cache-docs
typescript-to-proptypes

packages/material-ui/src/Slide:
Slide.d.ts
Slide.js
Slide.test.js
index.d.ts
index.js
import * as React from 'react';
import PropTypes from 'prop-types';
import { Transition } from 'react-transition-group';
import { elementAcceptingRef } from '@material-ui/utils';
import debounce from '../utils/debounce';
import useForkRef from '../utils/useForkRef';
import useTheme from '../styles/useTheme';
import { duration, easing } from '../styles/createTransitions';
import { reflow, getTransitionProps } from '../transitions/utils';
import { ownerWindow } from '../utils';

// Translate the node so it can't be seen on the screen.
// Later, we're going to translate the node back to its original location with `none`.
function getTranslateValue(direction, node) {
  const rect = node.getBoundingClientRect();
  const containerWindow = ownerWindow(node);
  let transform;

  if (node.fakeTransform) {
    transform = node.fakeTransform;
  } else {
    const computedStyle = containerWindow.getComputedStyle(node);
    transform =
      computedStyle.getPropertyValue('-webkit-transform') ||
      computedStyle.getPropertyValue('transform');
  }

  let offsetX = 0;
  let offsetY = 0;

  if (transform && transform !== 'none' && typeof transform === 'string') {
    const transformValues = transform.split('(')[1].split(')')[0].split(',');
    offsetX = parseInt(transformValues[4], 10);
    offsetY = parseInt(transformValues[5], 10);
  }

  if (direction === 'left') {
    return `translateX(${containerWindow.innerWidth}px) translateX(${offsetX - rect.left}px)`;
  }

  if (direction === 'right') {
    return `translateX(-${rect.left + rect.width - offsetX}px)`;
  }

  if (direction === 'up') {
    return `translateY(${containerWindow.innerHeight}px) translateY(${offsetY - rect.top}px)`;
  }

  // direction === 'down'
  return `translateY(-${rect.top + rect.height - offsetY}px)`;
}

export function setTranslateValue(direction, node) {
  const transform = getTranslateValue(direction, node);

  if (transform) {
    node.style.webkitTransform = transform;
    node.style.transform = transform;
  }
}

const defaultEasing = {
  enter: easing.easeOut,
  exit: easing.sharp,
};

const defaultTimeout = {
  enter: duration.enteringScreen,
  exit: duration.leavingScreen,
};

/**
 * The Slide transition is used by the [Drawer](/components/drawers/) component.
 * It uses [react-transition-group](https://github.com/reactjs/react-transition-group) internally.
 */
const Slide = React.forwardRef(function Slide(props, ref) {
  const {
    appear = true,
    children,
    direction = 'down',
    easing: easingProp = defaultEasing,
    in: inProp,
    onEnter,
    onEntered,
    onEntering,
    onExit,
    onExited,
    onExiting,
    style,
    timeout = defaultTimeout,
    // eslint-disable-next-line react/prop-types
    TransitionComponent = Transition,
    ...other
  } = props;

  const theme = useTheme();
  const childrenRef = React.useRef(null);
  const handleRefIntermediary = useForkRef(children.ref, childrenRef);
  const handleRef = useForkRef(handleRefIntermediary, ref);

  const normalizedTransitionCallback = (callback) => (isAppearing) => {
    if (callback) {
      // onEnterXxx and onExitXxx callbacks have a different arguments.length value.
      if (isAppearing === undefined) {
        callback(childrenRef.current);
      } else {
        callback(childrenRef.current, isAppearing);
      }
    }
  };

  const handleEnter = normalizedTransitionCallback((node, isAppearing) => {
    setTranslateValue(direction, node);
    reflow(node);

    if (onEnter) {
      onEnter(node, isAppearing);
    }
  });

  const handleEntering = normalizedTransitionCallback((node, isAppearing) => {
    const transitionProps = getTransitionProps(
      { timeout, style, easing: easingProp },
      {
        mode: 'enter',
      },
    );

    node.style.webkitTransition = theme.transitions.create('-webkit-transform', {
      ...transitionProps,
    });

    node.style.transition = theme.transitions.create('transform', {
      ...transitionProps,
    });

    node.style.webkitTransform = 'none';
    node.style.transform = 'none';
    if (onEntering) {
      onEntering(node, isAppearing);
    }
  });

  const handleEntered = normalizedTransitionCallback(onEntered);
  const handleExiting = normalizedTransitionCallback(onExiting);

  const handleExit = normalizedTransitionCallback((node) => {
    const transitionProps = getTransitionProps(
      { timeout, style, easing: easingProp },
      {
        mode: 'exit',
      },
    );

    node.style.webkitTransition = theme.transitions.create('-webkit-transform', transitionProps);
    node.style.transition = theme.transitions.create('transform', transitionProps);

    setTranslateValue(direction, node);

    if (onExit) {
      onExit(node);
    }
  });

  const handleExited = normalizedTransitionCallback((node) => {
    // No need for transitions when the component is hidden
    node.style.webkitTransition = '';
    node.style.transition = '';

    if (onExited) {
      onExited(node);
    }
  });

  const updatePosition = React.useCallback(() => {
    if (childrenRef.current) {
      setTranslateValue(direction, childrenRef.current);
    }
  }, [direction]);

  React.useEffect(() => {
    // Skip configuration where the position is screen size invariant.
    if (inProp || direction === 'd
...[3731 characters omitted]...
efault true
   */
  appear?: boolean;
  /**
   * A single child content element.
   */
  children?: React.ReactElement<any, any>;
  /**
   * Direction the child node will enter from.
   * @default 'down'
   */
  direction?: 'left' | 'right' | 'up' | 'down';
  /**
   * The transition timing function.
   * You may specify a single easing or a object containing enter and exit values.
   * @default {
   *   enter: easing.easeOut,
   *   exit: easing.sharp,
   * }
   */
  easing?: TransitionProps['easing'];
  /**
   * If `true`, the component will transition in.
   */
  in?: TransitionProps['in'];
  ref?: React.Ref<unknown>;
  /**
   * The duration for the transition, in milliseconds.
   * You may specify a single timeout for all transitions, or individually with an object.
   * @default {
   *   enter: duration.enteringScreen,
   *   exit: duration.leavingScreen,
   * }
   */
  timeout?: TransitionProps['timeout'];
}

/**
 * The Slide transition is used by the [Drawer](https://material-ui.com/components/drawers/) component.
 * It uses [react-transition-group](https://github.com/reactjs/react-transition-group) internally.
 *
 * Demos:
 *
 * - [Dialogs](https://material-ui.com/components/dialogs/)
 * - [Transitions](https://material-ui.com/components/transitions/)
 *
 * API:
 *
 * - [Slide API](https://material-ui.com/api/slide/)
 * - inherits [Transition API](https://reactcommunity.org/react-transition-group/transition#Transition-props)
 */
export default function Slide(props: SlideProps): JSX.Element;
/usr/bin/cat: docs/pages/api-docs/slide.md: No such file or directory
{
  "componentDescription": "The Slide transition is used by the [Drawer](/components/drawers/) component.\nIt uses [react-transition-group](https://github.com/reactjs/react-transition-group) internally.",
  "propDescriptions": {
    "appear": "Perform the enter transition when it first mounts if <code>in</code> is also <code>true</code>. Set this to <code>false</code> to disable this behavior.",
    "children": "A single child content element.<br>⚠️ <a href=\"/guides/composition/#caveat-with-refs\">Needs to be able to hold a ref</a>.",
    "direction": "Direction the child node will enter from.",
    "easing": "The transition timing function. You may specify a single easing or a object containing enter and exit values.",
    "in": "If <code>true</code>, the component will transition in.",
    "timeout": "The duration for the transition, in milliseconds. You may specify a single timeout for all transitions, or individually with an object."
  },
  "classDescriptions": {}
}
{
  "props": {
    "appear": { "type": { "name": "bool" }, "default": "true" },
    "children": { "type": { "name": "custom", "description": "element" } },
    "direction": {
      "type": {
        "name": "enum",
        "description": "'down'<br>&#124;&nbsp;'left'<br>&#124;&nbsp;'right'<br>&#124;&nbsp;'up'"
      },
      "default": "'down'"
    },
    "easing": {
      "type": {
        "name": "union",
        "description": "{ enter?: string, exit?: string }<br>&#124;&nbsp;string"
      },
      "default": "{\n  enter: easing.easeOut,\n  exit: easing.sharp,\n}"
    },
    "in": { "type": { "name": "bool" } },
    "timeout": {
      "type": {
        "name": "union",
        "description": "number<br>&#124;&nbsp;{ appear?: number, enter?: number, exit?: number }"
      },
      "default": "{\n  enter: duration.enteringScreen,\n  exit: duration.leavingScreen,\n}"
    }
  },
  "name": "Slide",
  "styles": { "classes": [], "globalClasses": {}, "name": null },
  "spread": true,
  "forwardsRefTo": "HTMLDivElement",
  "filename": "/packages/material-ui/src/Slide/Slide.js",
  "inheritance": {
    "component": "Transition",
    "pathname": "https://reactcommunity.org/react-transition-group/transition#Transition-props"
  },
  "demos": "<ul><li><a href=\"/components/dialogs/\">Dialogs</a></li>\n<li><a href=\"/components/transitions/\">Transitions</a></li></ul>",
  "styledComponent": true,
  "cssComponent": false
}
2:  "version": "5.0.0-beta.3",
3:  "private": true,
4:  "scripts": {
5:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
6:    "deduplicate": "node scripts/deduplicate.js",
7:    "benchmark:browser": "yarn workspace benchmark browser",
8:    "build:codesandbox": "lerna run --parallel --scope \"@material-ui/*\" build",
9:    "release:version": "lerna version --exact --no-changelog --no-push --no-git-tag-version",
10:    "release:build": "lerna run --parallel --scope \"@material-ui/*\" build",
11:    "release:changelog": "node scripts/releaseChangelog",
12:    "release:publish": "lerna publish from-package --dist-tag next --contents build",
13:    "release:publish:dry-run": "lerna publish from-package --dist-tag next --contents build --registry=\"http://localhost:4873/\"",
14:    "release:tag": "node scripts/releaseTag",
15:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
16:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js",
17:    "docs:build": "yarn workspace docs build",
18:    "docs:build-sw": "yarn workspace docs build-sw",
19:    "docs:build-color-preview": "babel-node scripts/buildColorTypes",
20:    "docs:deploy": "yarn workspace docs deploy",
21:    "docs:dev": "yarn workspace docs dev",
22:    "docs:export": "yarn workspace docs export",
23:    "docs:icons": "yarn workspace docs icons",
24:    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
25:    "docs:start": "yarn workspace docs start",
26:    "docs:i18n": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/i18n.js",
27:    "docs:typescript": "yarn docs:typescript:formatted --watch",
28:    "docs:typescript:check": "yarn workspace docs typescript",
29:    "docs:typescript:formatted": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/formattedTSDemos",
30:    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
31:    "extract-error-codes": "cross-env MUI_EXTRACT_ERROR_CODES=true lerna run --parallel build:modern",
32:    "framer:build": "yarn workspace framer build",
33:    "install:codesandbox": "PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 yarn install --ignore-engines",
34:    "jsonlint": "node ./scripts/jsonlint.js",
35:    "lint": "eslint . --cache --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
36:    "lint:ci": "eslint . --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
37:    "stylelint": "stylelint --reportInvalidScopeDisables --reportNeedlessDisables 'docs/**/*.{js,ts,tsx}'",
38:    "prettier": "node ./scripts/prettier.js",
39:    "prettier:all": "node ./scripts/prettier.js write",
40:    "size:snapshot": "node --max-old-space-size=2048 ./scripts/sizeSnapshot/create",
41:    "size:why": "yarn size:snapshot --analyze",
42:    "start": "yarn && yarn docs:dev",
43:    "t": "node test/cli.js",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
52:    "test:e2e:server": "serve test/e2e",
53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
59:    "test:regressions:server": "serve test/regressions",
60:    "test:umd": "node packages/material-ui/test/umd/run.js",
61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
62:    "test:watch": "yarn test:unit --watch",
63:    "test:argos": "node ./scripts/pushArgos.js",
64:    "typescript": "lerna run --no-bail --parallel typescript",
65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
67:  "devDependencies": {
68:    "@babel/cli": "^7.14.8",
69:    "@babel/core": "^7.15.0",
70:    "@babel/node": "^7.14.9",
71:    "@babel/plugin-proposal-class-properties": "^7.14.5",
72:    "@babel/plugin-proposal-object-rest-spread": "^7.14.7",

~~~

**Result 2**

~~~
exit code 0, 0.3s
import * as React from 'react';
import { expect } from 'chai';
import { spy, stub, useFakeTimers } from 'sinon';
import { act, createClientRender, describeConformance } from 'test/utils';
import { createTheme } from '@material-ui/core/styles';
import { Transition } from 'react-transition-group';
import Slide from '@material-ui/core/Slide';
import { setTranslateValue } from './Slide';
import { useForkRef } from '../utils';

describe('<Slide />', () => {
  const render = createClientRender();

  const defaultProps = {
    in: true,
    children: <div id="testChild" />,
    direction: 'down',
  };

  describeConformance(
    <Slide in>
      <div />
    </Slide>,
    () => ({
      classes: {},
      inheritComponent: Transition,
      refInstanceof: window.HTMLDivElement,
      skip: [
        'componentProp',
        // react-transition-group issue
        'reactTestRenderer',
      ],
    }),
  );

  it('should not override children styles', () => {
    const { container } = render(
      <Slide
        {...defaultProps}
        style={{ color: 'red', backgroundColor: 'yellow' }}
        theme={createTheme()}
      >
        <div id="with-slide" style={{ color: 'blue' }} />
      </Slide>,
    );

    const slide = container.querySelector('#with-slide');

    expect(slide.style).to.have.property('backgroundColor', 'yellow');
    expect(slide.style).to.have.property('color', 'blue');
    expect(slide.style).to.have.property('visibility', '');
  });

  describe('transition lifecycle', () => {
    let clock;

    beforeEach(() => {
      clock = useFakeTimers();
    });

    afterEach(() => {
      clock.restore();
    });

    it('tests', () => {
      const handleEnter = spy();
      const handleEntering = spy();
      const handleEntered = spy();
      const handleExit = spy();
      const handleExiting = spy();
      const handleExited = spy();

      let child;
      const { setProps } = render(
        <Slide
          onEnter={handleEnter}
          onEntering={handleEntering}
          onEntered={handleEntered}
          onExit={handleExit}
          onExiting={handleExiting}
          onExited={handleExited}
        >
          <div
            ref={(ref) => {
              child = ref;
            }}
          />
        </Slide>,
      );

      setProps({ in: true });

      expect(handleEntering.callCount).to.equal(1);
      expect(handleEntering.args[0][0]).to.equal(child);

      expect(handleEntering.args[0][0].style.transform).to.match(/none/);

      expect(handleEntering.callCount).to.equal(1);
      expect(handleEntering.args[0][0]).to.equal(child);

      act(() => {
        clock.tick(1000);
      });
      expect(handleEntered.callCount).to.equal(1);

      setProps({ in: false });

      expect(handleExiting.callCount).to.equal(1);
      expect(handleExiting.args[0][0]).to.equal(child);

      expect(handleExiting.callCount).to.equal(1);
      expect(handleExiting.args[0][0]).to.equal(child);

      act(() => {
        clock.tick(1000);
      });
      expect(handleExited.callCount).to.equal(1);
      expect(handleExited.args[0][0]).to.equal(child);
    });
  });

  describe('prop: timeout', () => {
    it('should create proper enter animation onEntering', () => {
      const handleEntering = spy();

      render(
        <Slide
          {...defaultProps}
          timeout={{
            enter: 556,
          }}
          onEntering={handleEntering}
        />,
      );

      expect(handleEntering.args[0][0].style.transition).to.match(
        /transform 556ms cubic-bezier\(0(.0)?, 0, 0.2, 1\)( 0ms)?/,
      );
    });

    it('should create proper exit animation', () => {
      const handleExit = spy();
      const { setProps } = render(
        <Slide
          {...defaultProps}
          timeout={{
            exit: 446,
          }}
          onExit={handleExit}
        />,
      );

      setProps({ in: false });

      expect(handleExit.args[0][0].style.transition).to.match(
        /transform 446ms cubic-bezier\(0.4, 0, 0.6, 1\)( 0ms)?/,
      );
    });
  });

  describe('prop: easing', () => {
    it('should create proper enter animation', () => {
      const handleEntering = spy();

      render(
        <Slide
          {...defaultProps}
          easing={{
            enter: 'cubic-bezier(1, 1, 0, 0)',
          }}
          onEntering={handleEntering}
        />,
      );

      expect(handleEntering.args[0][0].style.transition).to.match(
        /transform 225ms cubic-bezier\(1, 1, 0, 0\)( 0ms)?/,
      );
    });

    it('should create proper exit animation', () => {
      const handleExit = spy();
      const { setProps } = render(
        <Slide
          {...defaultProps}
          easing={{
            exit: 'cubic-bezier(0, 0, 1, 1)',
          }}
          onExit={handleExit}
        />,
      );

      setProps({ in: false });

      expect(handleExit.args[0][0].style.transition).to.match(
        /transform 195ms cubic-bezier\(0, 0, 1, 1\)( 0ms)?/,
      );
    });
  });

  describe('prop: direction', () => {
    it('should update the position', () => {
      const { container, setProps } = render(
        <Slide {...defaultProps} in={false} direction="left" />,
      );
      const child = container.querySelector('#testChild');

      const transition1 = child.style.transform;
      setProps({
        direction: 'right',
      });

      const transition2 = child.style.transform;
      expect(transition1).not.to.equal(transition2);
    });
  });

  describe('transform styling', () => {
    const FakeDiv = React.forwardRef((props, ref) => {
      const stubBoundingClientRect = (element) => {
        if (element !== null) {
          element.fakeTransform = 'none';
          try {
            stub(element, 'getBoundingClientRect').callsFake(() => ({
              width: 500,
              height: 300,
              left: 300,
              right: 800,
              top: 200,
              bottom: 500,
              ...props.rect,
            }));
          } catch (error) {
            // already stubbed
          }
        }
      };
      const handleRef = useForkRef(ref, stubBoundingClientRect);
      return <div {...props} ref={handleRef} />;
    });

    describe('handleEnter()', () => {
      it('should set element transform and transition in the `left` direction', () => {
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="left"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal(
          `translateX(${global.innerWidth}px) translateX(-300px)`,
        );
      });

      it('should set element transform and transition in the `right` direction', () => {
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="right"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal('translateX(-800px)');
      });

      it('should set element transform and transition in the `up` direction', () => {
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="up"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal(
          `translateY(${global.innerHeight}px) translateY(-200px)`,
        );
      });

      it('should set element transform and transition in the `down` direction', () => {
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="down"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal('translateY(-500px)');
      });

      it('should reset the previous transition if needed', () => {
        const childRef = React.createRef();
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="right"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv ref={childRef} />
          </Slide>,
        );

        childRef.current.style.transform = 'translateX(-800px)';
        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal('translateX(-800px)');
      });

      it('should set element transform in the `up` direction when element is offscreen', () => {
        const childRef = React.createRef();
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="up"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv rect={{ top: -100 }} ref={childRef} />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal(
          `translateY(${global.innerHeight}px) translateY(100px)`,
        );
      });

      it('should set element transform in the `left` direction when element is offscreen', () => {
        const childRef = React.createRef();
        let nodeEnterTransformStyle;
        const { setProps } = render(
          <Slide
            direction="left"
            onEnter={(node) => {
              nodeEnterTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv rect={{ left: -100 }} ref={childRef} />
          </Slide>,
        );

        setProps({ in: true });

        expect(nodeEnterTransformStyle).to.equal(
          `translateX(${global.innerWidth}px) translateX(100px)`,
        );
      });
    });

    describe('handleExiting()', () => {
      it('should set element transform and transition in the `left` direction', () => {
        let nodeExitingTransformStyle;
        const { setProps } = render(
          <Slide
            direction="left"
            in
            onExit={(node) => {
              nodeExitingTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: false });

        expect(nodeExitingTransformStyle).to.equal(
          `translateX(${global.innerWidth}px) translateX(-300px)`,
        );
      });

      it('should set element transform and transition in the `right` direction', () => {
        let nodeExitingTransformStyle;
        const { setProps } = render(
          <Slide
            direction="right"
            in
            onExit={(node) => {
              nodeExitingTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: false });

        expect(nodeExitingTransformStyle).to.equal('translateX(-800px)');
      });

      it('should set element transform and transition in the `up` direction', () => {
        let nodeExitingTransformStyle;
        const { setProps } = render(
          <Slide
            direction="up"
            in
            onExit={(node) => {
              nodeExitingTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: false });

        expect(nodeExitingTransformStyle).to.equal(
          `translateY(${global.innerHeight}px) translateY(-200px)`,
        );
      });

      it('should set element transform and transition in the `down` direction', () => {
        let nodeExitingTransformStyle;
        const { setProps } = render(
          <Slide
            direction="down"
            in
            onExit={(node) => {
              nodeExitingTransformStyle = node.style.transform;
            }}
          >
            <FakeDiv />
          </Slide>,
        );

        setProps({ in: false });

        expect(nodeExitingTransformStyle).to.equal('translateY(-500px)');
      });
    });
  });

  describe('mount', () => {
    it('should work when initially hidden', () => {
      const childRef = React.createRef();
      render(
        <Slide in={false}>
          <div ref={childRef}>Foo</div>
        </Slide>,
      );
      const transition = childRef.current;

      expect(transition.style.visibility).to.equal('hidden');
      expect(transition.style.transform).not.to.equal(undefined);
    });
  });

  describe('resize', () => {
    let clock;

    beforeEach(() => {
      clock = useFakeTimers();
    });

    afterEach(() => {
      clock.restore();
    });

    it('should recompute the correct position', () => {
      const { container } = render(
        <Slide direction="up" in={false}>
          <div id="testChild">Foo</div>
        </Slide>,
      );

      act(() => {
        window.dispatchEvent(new window.Event('resize', {}));
        clock.tick(166);
      });

      const child = container.querySelector('#testChild');
      expect(child.style.transform).not.to.equal(undefined);
    });

    it('should take existing transform into account', () => {
      const element = {
        fakeTransform: 'transform matrix(1, 0, 0, 1, 0, 420)',
        getBoundingClientRect: () => ({
          width: 500,
          height: 300,
          left: 300,
          right: 800,
          top: 1200,
          bottom: 1500,
        }),
        style: {},
      };
      setTranslateValue('up', element);
      expect(element.style.transform).to.equal(
        `translateY(${global.innerHeight}px) translateY(-780px)`,
      );
    });

    it('should do nothing when visible', () => {
      render(<Slide {...defaultProps} />);
      act(() => {
        window.dispatchEvent(new window.Event('resize', {}));
        clock.tick(166);
      });
    });
  });

  describe('server-side', () => {
    it('should be initially hidden', () => {
      const { container } = render(
        <Slide {...defaultProps} in={false}>
          <div id="with-slide" />
        </Slide>,
      );

      const slide = container.querySelector('#with-slide');

      expect(slide.style).to.have.property('visibility', 'hidden');
    });
  });
});
packages/material-ui/src/Slide/Slide.test.js
packages/material-ui/src/Slide/Slide.js

~~~

#### 3. bash

~~~
cd /testbed; cat docs/src/pages/components/transitions/transitions.md; ls docs/src/pages/components/transitions; cat docs/src/pages/components/transitions/SimpleSlide.*; grep -n "container\|HTMLElementType\|resolvedAnchor\|getAnchorEl" -r packages/material-ui/src/Popover/Popover.js packages/material-ui/src/Popper/Popper.js packages/material-ui/src/Portal/Portal.js packages/material-ui/src/Popover/Popover.d.ts packages/material-ui-unstyled/src/Portal/*; cat packages/material-ui-utils/src/HTMLElementType.*
~~~

**Result 3**

~~~
exit code 0, 0.2s
---
title: React Transition component
components: Collapse, Fade, Grow, Slide, Zoom
githubLabel: 'component: Transition'
---

# Transitions

<p class="description">Transitions help to make a UI expressive and easy to use.</p>

Material-UI provides transitions that can be used to introduce some basic [motion](https://material.io/design/motion/) to your applications.

{{"component": "modules/components/ComponentLinkHeader.js", "design": false}}

## Collapse

Expand from the start edge of the child element.
Use the `orientation` prop if you need a horizontal collapse.
The `collapsedSize` prop can be used to set the minimum width/height when not expanded.

{{"demo": "pages/components/transitions/SimpleCollapse.js", "bg": true}}

## Fade

Fade in from transparent to opaque.

{{"demo": "pages/components/transitions/SimpleFade.js", "bg": true}}

## Grow

Expands outwards from the center of the child element, while also fading in from transparent to opaque.

The second example demonstrates how to change the `transform-origin`, and conditionally applies
the `timeout` prop to change the entry speed.

{{"demo": "pages/components/transitions/SimpleGrow.js", "bg": true}}

## Slide

Slide in from the edge of the screen.
The `direction` prop controls which edge of the screen the transition starts from.

The Transition component's `mountOnEnter` prop prevents the child component from being mounted
until `in` is `true`.
This prevents the relatively positioned component from scrolling into view
from its off-screen position.
Similarly, the `unmountOnExit` prop removes the component from the DOM after it has been transition off-screen.

{{"demo": "pages/components/transitions/SimpleSlide.js", "bg": true}}

## Zoom

Expand outwards from the center of the child element.

This example also demonstrates how to delay the enter transition.

{{"demo": "pages/components/transitions/SimpleZoom.js", "bg": true}}

## Child requirement

- **Forward the style**: To better support server rendering, Material-UI provides a `style` prop to the children of some transition components (Fade, Grow, Zoom, Slide).
  The `style` prop must be applied to the DOM for the animation to work as expected.
- **Forward the ref**: The transition components require the first child element to forward its ref to the DOM node. For more details about ref, check out [Caveat with refs](/guides/composition/#caveat-with-refs)
- **Single element**: The transition components require only one child element (`React.Fragment` is not allowed).

```jsx
// The `props` object contains a `style` prop.
// You need to provide it to the `div` element as shown here.
const MyComponent = React.forwardRef((props, ref) {
  return (
    <div ref={ref} {...props}>
      Fade
    </div>
  );
})

export default Main() {
  return (
    <Fade>
      {/* MyComponent must the only child */}
      <MyComponent />
    </Fade>
  );
}
```

## TransitionGroup

To animate a component when it is mounted or unmounted, you can use the [`TransitionGroup`](https://reactcommunity.org/react-transition-group/transition-group) component from _react-transition-group_.
As components are added or removed, the `in` prop is toggled automatically by `TransitionGroup`.

{{"demo": "pages/components/transitions/TransitionGroupExample.js"}}

## TransitionComponent prop

Some Material-UI components use these transitions internally. These accept a `TransitionComponent` prop to customize the default transition.
You can use any of the above components or your own.
It should respect the following conditions:

- Accepts an `in` prop. This corresponds to the open/close state.
- Call the `onEnter` callback prop when the enter transition starts.
- Call the `onExited` callback prop when the exit transition is completed.
  These two callbacks allow to unmount the children when in a closed state and fully transitioned.

For more information on creating a custom transition, visit the _react-transition-group_ [`Transition` documentation](http://reactcommunity.org/react-transition-group/transition).
You can also visit the dedicated sections of some of the components:

- [Modal](/components/modal/#transitions)
- [Dialog](/components/dialogs/#transitions)
- [Popper](/components/popper/#transitions)
- [Snackbar](/components/snackbars/#transitions)
- [Tooltip](/components/tooltips/#transitions)
SimpleCollapse.js
SimpleCollapse.tsx
SimpleFade.js
SimpleFade.tsx
SimpleGrow.js
SimpleGrow.tsx
SimpleSlide.js
SimpleSlide.tsx
SimpleZoom.js
SimpleZoom.tsx
TransitionGroupExample.js
TransitionGroupExample.tsx
transitions-de.md
transitions-es.md
transitions-fr.md
transitions-ja.md
transitions-pt.md
transitions-ru.md
transitions-zh.md
transitions.md
import * as React from 'react';
import Box from '@material-ui/core/Box';
import Switch from '@material-ui/core/Switch';
import Paper from '@material-ui/core/Paper';
import Slide from '@material-ui/core/Slide';
import FormControlLabel from '@material-ui/core/FormControlLabel';

const icon = (
  <Paper sx={{ m: 1 }} elevation={4}>
    <Box component="svg" sx={{ width: 100, height: 100 }}>
      <Box
        component="polygon"
        sx={{
          fill: (theme) => theme.palette.common.white,
          stroke: (theme) => theme.palette.divider,
          strokeWidth: 1,
        }}
        points="0,100 50,00, 100,100"
      />
    </Box>
  </Paper>
);

export default function SimpleSlide() {
  const [checked, setChecked] = React.useState(false);

  const handleChange = () => {
    setChecked((prev) => !prev);
  };

  return (
    <Box sx={{ height: 180 }}>
      <Box sx={{ width: `calc(100px + 16px)` }}>
        <FormControlLabel
          control={<Switch checked={checked} onChange={handleChange} />}
          label="Show"
        />
        <Slide direction="up" in={checked} mountOnEnter unmountOnExit>
          {icon}
        </Slide>
      </Box>
    </Box>
  );
}
import * as React from 'react';
import Box from '@material-ui/core/Box';
import Switch from '@material-ui/core/Switch';

...[1940 characters omitted]...
s/material-ui/src/Popover/Popover.js:335:    const containerWindow = ownerWindow(anchorEl);
packages/material-ui/src/Popover/Popover.js:336:    containerWindow.addEventListener('resize', handleResize);
packages/material-ui/src/Popover/Popover.js:339:      containerWindow.removeEventListener('resize', handleResize);
packages/material-ui/src/Popover/Popover.js:349:  // If the container prop is provided, use that
packages/material-ui/src/Popover/Popover.js:350:  // If the anchorEl prop is provided, use its parent body element as the container
packages/material-ui/src/Popover/Popover.js:351:  // If neither are provided let the Modal take care of choosing the container
packages/material-ui/src/Popover/Popover.js:352:  const container =
packages/material-ui/src/Popover/Popover.js:353:    containerProp || (anchorEl ? ownerDocument(getAnchorEl(anchorEl)).body : undefined);
packages/material-ui/src/Popover/Popover.js:359:      container={container}
packages/material-ui/src/Popover/Popover.js:399:  anchorEl: chainPropTypes(PropTypes.oneOfType([HTMLElementType, PropTypes.func]), (props) => {
packages/material-ui/src/Popover/Popover.js:401:      const resolvedAnchorEl = getAnchorEl(props.anchorEl);
packages/material-ui/src/Popover/Popover.js:403:      if (resolvedAnchorEl && resolvedAnchorEl.nodeType === 1) {
packages/material-ui/src/Popover/Popover.js:404:        const box = resolvedAnchorEl.getBoundingClientRect();
packages/material-ui/src/Popover/Popover.js:425:            `It should be an Element instance but it's \`${resolvedAnchorEl}\` instead.`,
packages/material-ui/src/Popover/Popover.js:482:   * The `container` will passed to the Modal component.
packages/material-ui/src/Popover/Popover.js:487:  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
packages/material-ui/src/Popover/Popover.js:488:    HTMLElementType,
packages/material-ui/src/Popper/Popper.js:4:import { chainPropTypes, refType, HTMLElementType } from '@material-ui/utils';
packages/material-ui/src/Popper/Popper.js:32:function getAnchorEl(anchorEl) {
packages/material-ui/src/Popper/Popper.js:87:    const resolvedAnchorEl = getAnchorEl(anchorEl);
packages/material-ui/src/Popper/Popper.js:90:      if (resolvedAnchorEl && resolvedAnchorEl.nodeType === 1) {
packages/material-ui/src/Popper/Popper.js:91:        const box = resolvedAnchorEl.getBoundingClientRect();
packages/material-ui/src/Popper/Popper.js:141:    const popper = createPopper(getAnchorEl(anchorEl), tooltipRef.current, {
packages/material-ui/src/Popper/Popper.js:176:    container: containerProp,
packages/material-ui/src/Popper/Popper.js:203:  // If the container prop is provided, use that
packages/material-ui/src/Popper/Popper.js:204:  // If the anchorEl prop is provided, use its parent body element as the container
packages/material-ui/src/Popper/Popper.js:205:  // If neither are provided let the Modal take care of choosing the container
packages/material-ui/src/Popper/Popper.js:206:  const container =
packages/material-ui/src/Popper/Popper.js:207:    containerProp || (anchorEl ? ownerDocument(getAnchorEl(anchorEl)).body : undefined);
packages/material-ui/src/Popper/Popper.js:210:    <Portal disablePortal={disablePortal} container={container}>
packages/material-ui/src/Popper/Popper.js:258:    PropTypes.oneOfType([HTMLElementType, PropTypes.object, PropTypes.func]),
packages/material-ui/src/Popper/Popper.js:261:        const resolvedAnchorEl = getAnchorEl(props.anchorEl);
packages/material-ui/src/Popper/Popper.js:263:        if (resolvedAnchorEl && resolvedAnchorEl.nodeType === 1) {
packages/material-ui/src/Popper/Popper.js:264:          const box = resolvedAnchorEl.getBoundingClientRect();
packages/material-ui/src/Popper/Popper.js:282:          !resolvedAnchorEl ||
packages/material-ui/src/Popper/Popper.js:283:          typeof resolvedAnchorEl.getBoundingClientRect !== 'function' ||
packages/material-ui/src/Popper/Popper.js:284:          (resolvedAnchorEl.contextElement != null &&
packages/material-ui/src/Popper/Popper.js:285:            resolvedAnchorEl.contextElement.nodeType !== 1)
packages/material-ui/src/Popper/Popper.js:309:   * The `container` will have the portal children appended to it.
packages/material-ui/src/Popper/Popper.js:314:  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
packages/material-ui/src/Popper/Popper.js:315:    HTMLElementType,
/usr/bin/grep: packages/material-ui/src/Portal/Portal.js: No such file or directory
packages/material-ui/src/Popover/Popover.d.ts:68:   * The `container` will passed to the Modal component.
packages/material-ui/src/Popover/Popover.d.ts:73:  container?: ModalProps['container'];
packages/material-ui-unstyled/src/Portal/Portal.d.ts:5:   * The children to render into the `container`.
packages/material-ui-unstyled/src/Portal/Portal.d.ts:10:   * The `container` will have the portal children appended to it.
packages/material-ui-unstyled/src/Portal/Portal.d.ts:15:  container?: Element | (() => Element | null) | null;
packages/material-ui-unstyled/src/Portal/Portal.js:6:  HTMLElementType,
packages/material-ui-unstyled/src/Portal/Portal.js:12:function getContainer(container) {
packages/material-ui-unstyled/src/Portal/Portal.js:13:  return typeof container === 'function' ? container() : container;
packages/material-ui-unstyled/src/Portal/Portal.js:21:  const { children, container, disablePortal = false } = props;
packages/material-ui-unstyled/src/Portal/Portal.js:27:      setMountNode(getContainer(container) || document.body);
packages/material-ui-unstyled/src/Portal/Portal.js:29:  }, [container, disablePortal]);
packages/material-ui-unstyled/src/Portal/Portal.js:60:   * The children to render into the `container`.
packages/material-ui-unstyled/src/Portal/Portal.js:65:   * The `container` will have the portal children appended to it.
packages/material-ui-unstyled/src/Portal/Portal.js:70:  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
packages/material-ui-unstyled/src/Portal/Portal.js:71:    HTMLElementType,
packages/material-ui-unstyled/src/Portal/Portal.test.js:20:      const container = serverRender(
packages/material-ui-unstyled/src/Portal/Portal.test.js:25:      expect(container.firstChild).to.equal(null);
packages/material-ui-unstyled/src/Portal/Portal.test.js:90:      const containerRef = React.useRef();
packages/material-ui-unstyled/src/Portal/Portal.test.js:93:          <div ref={containerRef} />
packages/material-ui-unstyled/src/Portal/Portal.test.js:94:          <Portal container={() => containerRef.current}>
packages/material-ui-unstyled/src/Portal/Portal.test.js:112:  it('should render overlay into container (document)', () => {
packages/material-ui-unstyled/src/Portal/Portal.test.js:122:  it('should render overlay into container (DOMNode)', () => {
packages/material-ui-unstyled/src/Portal/Portal.test.js:123:    const container = document.createElement('div');
packages/material-ui-unstyled/src/Portal/Portal.test.js:125:      <Portal container={container}>
packages/material-ui-unstyled/src/Portal/Portal.test.js:129:    expect(container.querySelectorAll('#test2').length).to.equal(1);
packages/material-ui-unstyled/src/Portal/Portal.test.js:132:  it('should change container on prop change', () => {
packages/material-ui-unstyled/src/Portal/Portal.test.js:134:      const { containerElement = false, disablePortal = true } = props;
packages/material-ui-unstyled/src/Portal/Portal.test.js:135:      const containerRef = React.useRef();
packages/material-ui-unstyled/src/Portal/Portal.test.js:136:      const container = React.useCallback(
packages/material-ui-unstyled/src/Portal/Portal.test.js:137:        () => (containerElement ? containerRef.current : null),
packages/material-ui-unstyled/src/Portal/Portal.test.js:138:        [containerElement],
packages/material-ui-unstyled/src/Portal/Portal.test.js:143:          <strong ref={containerRef} />
packages/material-ui-unstyled/src/Portal/Portal.test.js:144:          <Portal disablePortal={disablePortal} container={container}>
packages/material-ui-unstyled/src/Portal/Portal.test.js:154:      containerElement: true,
packages/material-ui-unstyled/src/Portal/Portal.test.js:159:      containerElement: true,
packages/material-ui-unstyled/src/Portal/Portal.test.js:164:      containerElement: false,
packages/material-ui-unstyled/src/Portal/Portal.test.js:182:      const { container } = props;
packages/material-ui-unstyled/src/Portal/Portal.test.js:183:      const containerRef = React.useRef();
packages/material-ui-unstyled/src/Portal/Portal.test.js:186:        if (containerRef.current !== container) {
packages/material-ui-unstyled/src/Portal/Portal.test.js:189:        containerRef.current = container;
packages/material-ui-unstyled/src/Portal/Portal.test.js:190:      }, [container]);
packages/material-ui-unstyled/src/Portal/Portal.test.js:193:        <Portal ref={handleRef} container={container}>
packages/material-ui-unstyled/src/Portal/Portal.test.js:199:    const { setProps } = render(<Test container={document.createElement('div')} />);
packages/material-ui-unstyled/src/Portal/Portal.test.js:201:    setProps({ container: null });
packages/material-ui-unstyled/src/Portal/Portal.test.js:202:    setProps({ container: document.createElement('div') });
packages/material-ui-unstyled/src/Portal/Portal.test.js:203:    setProps({ container: null });
export default function HTMLElementType(
  props: { [key: string]: unknown },
  propName: string,
  componentName: string,
  location: string,
  propFullName: string,
): Error | null {
  if (process.env.NODE_ENV === 'production') {
    return null;
  }

  const propValue = props[propName];
  const safePropName = propFullName || propName;

  if (propValue == null) {
    return null;
  }

  if (propValue && (propValue as any).nodeType !== 1) {
    return new Error(
      `Invalid ${location} \`${safePropName}\` supplied to \`${componentName}\`. ` +
        `Expected an HTMLElement.`,
    );
  }

  return null;
}

~~~

**Solver note**

~~~
The closest sibling, `container` (Portal, Popper and Popover), takes an element or a function returning one, so I'm checking the truncated parts and docs conventions before writing tests.


~~~

#### 4. bash

~~~
cd /testbed; sed -n 185,340p packages/material-ui/src/Slide/Slide.js; echo ------; head -30 packages/material-ui/src/Slide/Slide.d.ts; cat packages/material-ui-unstyled/src/Portal/Portal.d.ts | head -30; sed -n 55,85p packages/material-ui-unstyled/src/Portal/Portal.js; grep -n -A8 '"container"' docs/pages/api-docs/{portal,popper,popover}.json; ls docs/translations/api-docs/slide; git log --oneline -6 -- packages/material-ui/src/Slide/Slide.js docs/src/pages/components/transitions/transitions.md; tail -25 docs/src/pages/components/transitions/SimpleSlide.tsx; ls packages/material-ui/test/typescript 2>/dev/null; grep -rn "ransitions" test/regressions/index.js; cat .mocharc.js; grep -n ignoredProps -A25 scripts/generateProptypes.ts | head -60
~~~

**Result 4**

~~~
exit code 0, 0.4s
    }

    const handleResize = debounce(() => {
      if (childrenRef.current) {
        setTranslateValue(direction, childrenRef.current);
      }
    });

    const containerWindow = ownerWindow(childrenRef.current);
    containerWindow.addEventListener('resize', handleResize);
    return () => {
      handleResize.clear();
      containerWindow.removeEventListener('resize', handleResize);
    };
  }, [direction, inProp]);

  React.useEffect(() => {
    if (!inProp) {
      // We need to update the position of the drawer when the direction change and
      // when it's hidden.
      updatePosition();
    }
  }, [inProp, updatePosition]);

  return (
    <TransitionComponent
      nodeRef={childrenRef}
      onEnter={handleEnter}
      onEntered={handleEntered}
      onEntering={handleEntering}
      onExit={handleExit}
      onExited={handleExited}
      onExiting={handleExiting}
      appear={appear}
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
    </TransitionComponent>
  );
});

Slide.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Perform the enter transition when it first mounts if `in` is also `true`.
   * Set this to `false` to disable this behavior.
   * @default true
   */
  appear: PropTypes.bool,
  /**
   * A single child content element.
   */
  children: elementAcceptingRef,
  /**
   * Direction the child node will enter from.
   * @default 'down'
   */
  direction: PropTypes.oneOf(['down', 'left', 'right', 'up']),
  /**
   * The transition timing function.
   * You may specify a single easing or a object containing enter and exit values.
   * @default {
   *   enter: easing.easeOut,
   *   exit: easing.sharp,
   * }
   */
  easing: PropTypes.oneOfType([
    PropTypes.shape({
      enter: PropTypes.string,
      exit: PropTypes.string,
    }),
    PropTypes.string,
  ]),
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
  onEntered: PropTypes.func,
  /**
   * @ignore
   */
  onEntering: PropTypes.func,
  /**
   * @ignore
   */
  onExit: PropTypes.func,
  /**
   * @ignore
   */
  onExited: PropTypes.func,
  /**
   * @ignore
   */
  onExiting: PropTypes.func,
  /**
   * @ignore
   */
  style: PropTypes.object,
  /**
   * The duration for the transition, in milliseconds.
   * You may specify a single timeout for all transitions, or individually with an object.
   * @default {
   *   enter: duration.enteringScreen,
   *   exit: duration.leavingScreen,
   * }
   */
  timeout: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({
      appear: PropTypes.number,
      enter: PropTypes.number,
      exit: PropTypes.number,
    }),
  ]),
};

export default Slide;
------
import * as React from 'react';
import { TransitionProps } from '../transitions/transition';

export interface SlideProps extends TransitionProps {
  /**
   * Perform the enter transition when it first mounts if `in` is also `true`.
   * Set this to `false` to disable this behavior.
   * @default true
   */
  appear?: boolean;
  /**
   * A single child content element.
   */
  children?: React.ReactElement<any, any>;
  /**
   * Direction the child node will enter from.
   * @default 'down'
   */
  direction?: 'left' | 'right' | 'up' | 'down';
  /**
   * The transition timing function.
   * You may specify a single easing or a object containing enter and exit values.
   * @default {
   *   enter: easing.easeOut,
   *   exit: easing.sharp,
   * }
   */
  easing?: TransitionProps['easing'];
  /**
   * If `true`, the component will transition in.
import * as React from 'react';

export interface PortalProps {
  /**
   * The children to render into the `container`.
   */
  children?: React.ReactNode;
  /**
   * An HTML element or function that returns one.
   * The `container` will have the portal children appended to it.
   *
   * By default, it uses the body of the top-level document object,
   * so it's simply `document.body` most of the time.
   */
  container?: Element | (() => Element | null) | null;
  /**
   * The `children` will be under the DOM hierarchy of the parent component.
   * @default false
   */
  disablePortal?: boolean;
}

/**
 * Portals provide a first-class way to render children into a DOM node
 * that exists outside the DOM hierarchy of the parent component.
 *
 * Demos:
 *
 * - [Portal](https://material-ui.com/components/portal/)
 *
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The children to render into the `container`.
   */
  children: PropTypes.node,
  /**
   * An HTML element or function that returns one.
   * The `container` will have the portal children appended to it.
   *
   * By default, it uses the body of the top-level document object,
   * so it's simply `document.body` most of the time.
   */
  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    HTMLElementType,
    PropTypes.func,
  ]),
  /**
   * The `children` will be under the DOM hierarchy of the parent component.
   * @default false
   */
  disablePortal: PropTypes.bool,
};

if (process.env.NODE_ENV !== 'production') {
  // eslint-disable-next-line
  Portal['propTypes' + ''] = exactProp(Portal.propTypes);
}

docs/pages/api-docs/portal.json:4:    "container": { "type": { "name": "union", "description": "HTML element<br>&#124;&nbsp;func" } },
docs/pages/api-docs/portal.json-5-    "disablePortal": { "type": { "name": "bool" } }
docs/pages/api-docs/portal.json-6-  },
docs/pages/api-docs/portal.json-7-  "name": "Portal",
docs/pages/api-docs/portal.json-8-  "styles": { "classes": [], "globalClasses": {}, "name": null },
docs/pages/api-docs/portal.json-9-  "spread": false,
docs/pages/api-docs/portal.json-10-  "filename": "/packages/material-ui-unstyled/src/Portal/Portal.js",
docs/pages/api-docs/portal.json-11-  "inheritance": null,
docs/pages/api-docs/portal.json-12-  "demos": "<ul><li><a href=\"/components/portal/\">Portal</a></li></ul>",
--
docs/pages/api-docs/popper.json:11:    "container": { "type": { "name": "union", "description": "HTML element<br>&#124;&nbsp;func" } },
docs/pages/api-docs/popper.json-12-    "disablePortal": { "type": { "name": "bool" } },
docs/pages/api-docs/popper.json-13-    "keepMounted": { "type": { "name": "bool" } },
docs/pages/api-docs/popper.json-14-    "modifiers": {
docs/pages/api-docs/popper.json-15-      "type": {
docs/pages/api-docs/popper.json-16-        "name": "arrayOf",
docs/pages/api-docs/popper.json-17-        "description": "Array&lt;{ data?: object, effect?: func, enabled?: bool, fn?: func, name: any, options?: object, phase?: 'afterMain'<br>&#124;&nbsp;'afterRead'<br>&#124;&nbsp;'afterWrite'<br>&#124;&nbsp;'beforeMain'<br>&#124;&nbsp;'beforeRead'<br>&#124;&nbsp;'beforeWrite'<br>&#124;&nbsp;'main'<br>&#124;&nbsp;'read'<br>&#124;&nbsp;'write', requires?: Array&lt;string&gt;, requiresIfExists?: Array&lt;string&gt; }&gt;"
docs/pages/api-docs/popper.json-18-      }
docs/pages/api-docs/popper.json-19-    },
--
docs/pages/api-docs/popover.json:25:    "container": { "type": { "name": "union", "description": "HTML element<br>&#124;&nbsp;func" } },
docs/pages/api-docs/popover.json-26-    "elevation": { "type": { "name": "custom", "description": "integer" }, "default": "8" },
docs/pages/api-docs/popover.json-27-    "marginThreshold": { "type": { "name": "number" }, "default": "16" },
docs/pages/api-docs/popover.json-28-    "onClose": { "type": { "name": "func" } },
docs/pages/api-docs/popover.json-29-    "PaperProps": {
docs/pages/api-docs/popover.json-30-      "type": { "name": "shape", "description": "{ component?: element type }" },
docs/pages/api-docs/popover.json-31-      "default": "{}"
docs/pages/api-docs/popover.json-32-    },
docs/pages/api-docs/popover.json-33-    "sx": { "type": { "name": "object" } },
slide-de.json
slide-es.json
slide-fr.json
slide-ja.json
slide-pt.json
slide-ru.json
slide-zh.json
slide.json
4004fe9ba5 [core] Batch small changes (#27435)
ef585f69b4 [docs] Update `Transitions` page (#27319)
4372bf1fc4 [transitions] Make sure inline styles used for transition values if declared (#27140)
5a983eadb8 [theme] Fix transition duration default value customization (#26054)
cce45deec3 [Transition] Add easing prop to override default timing function (#25245)
89137655b7 [lab] Remove propTypes in production for exotic components (#25261)
    </Box>
  </Paper>
);

export default function SimpleSlide() {
  const [checked, setChecked] = React.useState(false);

  const handleChange = () => {
    setChecked((prev) => !prev);
  };

  return (
    <Box sx={{ height: 180 }}>
      <Box sx={{ width: `calc(100px + 16px)` }}>
        <FormControlLabel
          control={<Switch checked={checked} onChange={handleChange} />}
          label="Show"
        />
        <Slide direction="up" in={checked} mountOnEnter unmountOnExit>
          {icon}
        </Slide>
      </Box>
    </Box>
  );
}
OverridableComponent.spec.tsx
color-palette-prop.spec.tsx
colors.spec.ts
components.spec.tsx
hoc-interop.spec.tsx
moduleAugmentation
styles.spec.tsx
76:  'docs-components-modal/TransitionsModal.png', // Needs interaction
87:  'docs-components-popper/TransitionsPopper.png', // Needs interaction
106:  'docs-components-snackbars/TransitionsSnackbar.png', // Needs interaction
117:  'docs-components-transitions', // Needs interaction
128:  'docs-customization-transitions/TransitionHover.png', // Need interaction
module.exports = {
  extension: ['js', 'ts', 'tsx'],
  ignore: [
    '**/build/**',
    '**/node_modules/**',
    // Mocha seems to ignore .next anyway (maybe because dotfiles?).
    // We're leaving this to make sure.
    'docs/.next/**',
  ],
  recursive: true,
  timeout: (process.env.CIRCLECI === 'true' ? 5 : 2) * 1000, // Circle CI has low-performance CPUs.
  reporter: 'dot',
  require: [require.resolve('./test/utils/setupBabel'), require.resolve('./test/utils/setupJSDOM')],
  'watch-ignore': [
    // default
    '.git',
    // node_modules can be nested with workspaces
    '**/node_modules/**',
    // Unrelated directories with a large number of files
    '**/build/**',
    'docs/.next/**',
  ],
};

~~~

**Assistant**

~~~
Now the tests, before any source change.
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.test.js",
 "old": "        expect(nodeExitingTransformStyle).to.equal('translateY(-500px)');\n      });\n    });\n  });\n",
 "new": "        expect(nodeExitingTransformStyle).to.equal('translateY(-500px)');\n      });\n    });\n\n    describe('prop: container', () => {\n      function createContainer(rect) {\n        const element = document.createElement('div');\n        stub(element, 'getBoundingClientRect').callsFake(() => ({\n          width: 900,\n          height: 600,\n          left: 100,\n          right: 1000,\n          top: 50,\n          bottom: 650,\n          ...rect,\n        }));\n        return element;\n      }\n\n      const expectedFromContainer = {\n        left: 'translateX(1000px) translateX(-300px)',\n        right: 'translateX(-700px)',\n        up: 'translateY(650px) translateY(-200px)',\n        down: 'translateY(-450px)',\n      };\n\n      const expectedFromWindow = {\n        left: `translateX(${global.innerWidth}px) translateX(-300px)`,\n        right: 'translateX(-800px)',\n        up: `translateY(${global.innerHeight}px) translateY(-200px)`,\n        down: 'translateY(-500px)',\n      };\n\n      Object.keys(expectedFromContainer).forEach((direction) => {\n        it(`should enter from the edge of the container in the \\`${direction}\\` direction`, () => {\n          let transform;\n          const { setProps } = render(\n            <Slide\n              direction={direction}\n              container={createContainer()}\n              onEnter={(node) => {\n                transform = node.style.transform;\n              }}\n            >\n              <FakeDiv />\n            </Slide>,\n          );\n\n          setProps({ in: true });\n\n          expect(transform).to.equal(expectedFromContainer[direction]);\n        });\n\n        it(`should exit to the edge of the container in the \\`${direction}\\` direction`, () => {\n          let transform;\n          const { setProps } = render(\n            <Slide\n              direction={direction}\n              container={createContainer()}\n              in\n              onExit={(node) => {\n                transform = node.style.transform;\n              }}\n            >\n              <FakeDiv />\n            </Slide>,\n          );\n\n          setProps({ in: false });\n\n          expect(transform).to.equal(expectedFromContainer[direction]);\n        });\n\n        it(`should accept a function in the \\`${direction}\\` direction`, () => {\n          const container = createContainer();\n          const childRef = React.createRef();\n          render(\n            <Slide direction={direction} container={() => container} in={false}>\n              <FakeDiv ref={childRef} />\n            </Slide>,\n          );\n\n          expect(childRef.current.style.transform).to.equal(expectedFromContainer[direction]);\n        });\n\n        [\n          ['undefined', undefined],\n          ['null', null],\n          ['a function returning null', () => null],\n        ].forEach(([description, container]) => {\n          it(`should use the window with ${description} in the \\`${direction}\\` direction`, () => {\n            const childRef = React.createRef();\n            render(\n              <Slide direction={direction} container={container} in={false}>\n                <FakeDiv ref={childRef} />\n              </Slide>,\n            );\n\n            expect(childRef.current.style.transform).to.equal(expectedFromWindow[direction]);\n          });\n        });\n      });\n\n      it('should produce a valid transform when the element is before the container', () => {\n        const childRef = React.createRef();\n        const container = createContainer({ left: 900, top: 600 });\n        const { setProps } = render(\n          <Slide direction=\"right\" container={container} in={false}>\n            <FakeDiv ref={childRef} />\n          </Slide>,\n        );\n        expect(childRef.current.style.transform).to.equal('translateX(100px)');\n\n        setProps({ direction: 'down' });\n        expect(childRef.current.style.transform).to.equal('translateY(100px)');\n      });\n\n      it('should update the position when the container changes while hidden', () => {\n        const childRef = React.createRef();\n        const { setProps } = render(\n          <Slide direction=\"left\" container={createContainer()} in={false}>\n            <FakeDiv ref={childRef} />\n          </Slide>,\n        );\n\n        setProps({ container: createContainer({ right: 600 }) });\n        expect(childRef.current.style.transform).to.equal('translateX(600px) translateX(-300px)');\n\n        setProps({ container: undefined });\n        expect(childRef.current.style.transform).to.equal(expectedFromWindow.left);\n      });\n\n      it('should use the current container position on resize', () => {\n        const clock = useFakeTimers();\n        try {\n          const rect = { bottom: 650 };\n          const container = document.createElement('div');\n          container.getBoundingClientRect = () => ({ left: 0, right: 0, top: 0, ...rect });\n          const childRef = React.createRef();\n          render(\n            <Slide direction=\"up\" container={container} in={false}>\n              <FakeDiv ref={childRef} />\n            </Slide>,\n          );\n\n          rect.bottom = 400;\n          act(() => {\n            window.dispatchEvent(new window.Event('resize', {}));\n            clock.tick(166);\n          });\n\n          expect(childRef.current.style.transform).to.equal(\n            'translateY(400px) translateY(-200px)',\n          );\n        } finally {\n          clock.restore();\n        }\n      });\n\n      it('should take existing transform into account', () => {\n        const element = {\n          fakeTransform: 'transform matrix(1, 0, 0, 1, 20, 420)',\n          getBoundingClientRect: () => ({\n            width: 500,\n            height: 300,\n            left: 300,\n            right: 800,\n            top: 1200,\n            bottom: 1500,\n          }),\n          style: {},\n        };\n        const container = createContainer();\n\n        setTranslateValue('up', element, container);\n        expect(element.style.transform).to.equal('translateY(650px) translateY(-780px)');\n        setTranslateValue('down', element, container);\n        expect(element.style.transform).to.equal('translateY(-1030px)');\n        setTranslateValue('left', element, container);\n        expect(element.style.transform).to.equal('translateX(1000px) translateX(-280px)');\n        setTranslateValue('right', element, container);\n        expect(element.style.transform).to.equal('translateX(-680px)');\n      });\n\n      it('should warn when the container is not an element', () => {\n        PropTypes.resetWarningCache();\n        expect(() => {\n          PropTypes.checkPropTypes(\n            Slide.propTypes,\n            { children: <div />, container: 'body' },\n            'prop',\n            'MockedSlide',\n          );\n        }).toErrorDev('Warning: Failed prop type: Invalid prop `container` supplied');\n      });\n    });\n  });\n"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/Slide/Slide.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.test.js",
 "old": "import { expect } from 'chai';\n",
 "new": "import PropTypes from 'prop-types';\nimport { expect } from 'chai';\n"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Slide/Slide.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Slide/Slide.test.js 2>&1 | grep -v \"^ *at \" | head -90",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 124 (went idle without ending and was stopped), 90.6s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ......................!!!!...!!!...!!!...!!!...!!!!!....
  .

  39 passing (567ms)
  18 failing

  1) <Slide />
       transform styling
         prop: container
           should enter from the edge of the container in the `left` direction:

      AssertionError: expected 'translateX(1024px) translateX(-300px)' to equal 'translateX(1000px) translateX(-300px)'
      + expected - actual

      -translateX(1024px) translateX(-300px)
      +translateX(1000px) translateX(-300px)


  2) <Slide />
       transform styling
         prop: container
           should exit to the edge of the container in the `left` direction:

      AssertionError: expected 'translateX(1024px) translateX(-300px)' to equal 'translateX(1000px) translateX(-300px)'
      + expected - actual

      -translateX(1024px) translateX(-300px)
      +translateX(1000px) translateX(-300px)


  3) <Slide />
       transform styling
         prop: container
           should accept a function in the `left` direction:

      AssertionError: expected 'translateX(1024px) translateX(-300px)' to equal 'translateX(1000px) translateX(-300px)'
      + expected - actual

      -translateX(1024px) translateX(-300px)
      +translateX(1000px) translateX(-300px)


  4) <Slide />
       transform styling
         prop: container
           should accept a function in the `left` direction:
     Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/material-ui/src/Slide/Slide.test.js

console.error message #1:
  Warning: Invalid value for prop `container` on <div> tag. Either remove it from the element, or pass a string or number value to keep it in the DOM. For details, see https://reactjs.org/link/attribute-behavior

Stack:


  5) <Slide />
       transform styling
         prop: container
           should enter from the edge of the container in the `right` direction:

      AssertionError: expected 'translateX(-800px)' to equal 'translateX(-700px)'
      + expected - actual

      -translateX(-800px)
      +translateX(-700px)


  6) <Slide />
       transform styling
         prop: container
           should exit to the edge of the container in the `right` direction:

      AssertionError: expected 'translateX(-800px)' to equal 'translateX(-700px)'
      + expected - actual

      -translateX(-800px)
      +translateX(-700px)



[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
They fail for the issue's reason: `container` is ignored and leaks to the DOM. Now the fix: one "bounds" rectangle, taken from the container or the window, used by all four directions.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "// Translate the node so it can't be seen on the screen.\n// Later, we're going to translate the node back to its original location with `none`.\nfunction getTranslateValue(direction, node) {\n  const rect = node.getBoundingClientRect();\n  const containerWindow = ownerWindow(node);\n  let transform;",
 "new": "function resolveContainer(container) {\n  return typeof container === 'function' ? container() : container;\n}\n\n// Translate the node outside of the container, or so it can't be seen on the screen without one.\n// Later, we're going to translate the node back to its original location with `none`.\nfunction getTranslateValue(direction, node, container) {\n  const rect = node.getBoundingClientRect();\n  const containerWindow = ownerWindow(node);\n  const resolvedContainer = resolveContainer(container);\n  const bounds = resolvedContainer\n    ? resolvedContainer.getBoundingClientRect()\n    : { top: 0, left: 0, right: containerWindow.innerWidth, bottom: containerWindow.innerHeight };\n  let transform;"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "    return `translateX(${containerWindow.innerWidth}px) translateX(${offsetX - rect.left}px)`;\n  }\n\n  if (direction === 'right') {\n    return `translateX(-${rect.left + rect.width - offsetX}px)`;\n  }\n\n  if (direction === 'up') {\n    return `translateY(${containerWindow.innerHeight}px) translateY(${offsetY - rect.top}px)`;\n  }\n\n  // direction === 'down'\n  return `translateY(-${rect.top + rect.height - offsetY}px)`;\n}\n\nexport function setTranslateValue(direction, node) {\n  const transform = getTranslateValue(direction, node);",
 "new": "    return `translateX(${bounds.right}px) translateX(${offsetX - rect.left}px)`;\n  }\n\n  if (direction === 'right') {\n    return `translateX(${bounds.left + offsetX - rect.left - rect.width}px)`;\n  }\n\n  if (direction === 'up') {\n    return `translateY(${bounds.bottom}px) translateY(${offsetY - rect.top}px)`;\n  }\n\n  // direction === 'down'\n  return `translateY(${bounds.top + offsetY - rect.top - rect.height}px)`;\n}\n\nexport function setTranslateValue(direction, node, container) {\n  const transform = getTranslateValue(direction, node, container);"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "    children,\n    direction = 'down',",
 "new": "    children,\n    container,\n    direction = 'down',"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "    setTranslateValue(direction, node);",
 "new": "    setTranslateValue(direction, node, container);",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Slide/Slide.js (2 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "setTranslateValue(direction, childrenRef.current);",
 "new": "setTranslateValue(direction, childrenRef.current, container);",
 "replace_all": true
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Slide/Slide.js (2 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "  }, [direction]);",
 "new": "  }, [direction, container]);"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "  }, [direction, inProp]);",
 "new": "  }, [direction, inProp, container]);"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "  children: elementAcceptingRef,\n",
 "new": "  children: elementAcceptingRef,\n  /**\n   * An HTML element or function that returns one.\n   * The child node slides from and to the edges of the `container`.\n   *\n   * By default, it uses the edges of the window.\n   */\n  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([\n    HTMLElementType,\n    PropTypes.func,\n  ]),\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.js",
 "old": "import { elementAcceptingRef } from",
 "new": "import { elementAcceptingRef, HTMLElementType } from"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/Slide/Slide.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.d.ts",
 "old": "  children?: React.ReactElement<any, any>;\n",
 "new": "  children?: React.ReactElement<any, any>;\n  /**\n   * An HTML element or function that returns one.\n   * The child node slides from and to the edges of the `container`.\n   *\n   * By default, it uses the edges of the window.\n   */\n  container?: Element | (() => Element | null) | null;\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/Slide/Slide.d.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "docs/pages/api-docs/slide.json",
 "old": "    \"direction\": {",
 "new": "    \"container\": { \"type\": { \"name\": \"union\", \"description\": \"HTML element<br>&#124;&nbsp;func\" } },\n    \"direction\": {"
}
~~~

**Result 18**

~~~
Edited docs/pages/api-docs/slide.json (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "docs/translations/api-docs/slide/slide.json",
 "old": "    \"direction\": ",
 "new": "    \"container\": \"An HTML element or function that returns one. The child node slides from and to the edges of the <code>container</code>.<br>By default, it uses the edges of the window.\",\n    \"direction\": "
}
~~~

**Result 19**

~~~
Edited docs/translations/api-docs/slide/slide.json (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "docs/src/pages/components/transitions/transitions.md",
 "old": "{{\"demo\": \"pages/components/transitions/SimpleSlide.js\", \"bg\": true}}\n",
 "new": "{{\"demo\": \"pages/components/transitions/SimpleSlide.js\", \"bg\": true}}\n\n### Slide relative to a container\n\nThe Slide component also accepts a `container` prop, which is a reference to a DOM node (or a function that returns one).\nIf this prop is set, the Slide component will slide from the edge of that DOM node instead of the edge of the screen.\nSet `overflow: hidden` on the container to hide the child while it's outside of it.\n\n{{\"demo\": \"pages/components/transitions/SlideFromContainer.js\", \"bg\": true}}\n"
}
~~~

**Result 20**

~~~
Edited docs/src/pages/components/transitions/transitions.md (1 replacement(s)).
~~~

#### 21. create

~~~
{
 "path": "docs/src/pages/components/transitions/SlideFromContainer.tsx",
 "content": "import * as React from 'react';\nimport Box from '@material-ui/core/Box';\nimport Switch from '@material-ui/core/Switch';\nimport Paper from '@material-ui/core/Paper';\nimport Slide from '@material-ui/core/Slide';\nimport FormControlLabel from '@material-ui/core/FormControlLabel';\nimport { Theme } from '@material-ui/core/styles';\n\nconst icon = (\n  <Paper sx={{ m: 1, width: 100, height: 100 }} elevation={4}>\n    <Box component=\"svg\" sx={{ width: 100, height: 100 }}>\n      <Box\n        component=\"polygon\"\n        sx={{\n          fill: (theme: Theme) => theme.palette.common.white,\n          stroke: (theme) => theme.palette.divider,\n          strokeWidth: 1,\n        }}\n        points=\"0,100 50,00, 100,100\"\n      />\n    </Box>\n  </Paper>\n);\n\nexport default function SlideFromContainer() {\n  const [checked, setChecked] = React.useState(false);\n  const containerRef = React.useRef<HTMLElement>(null);\n\n  const handleChange = () => {\n    setChecked((prev) => !prev);\n  };\n\n  return (\n    <Box\n      sx={{\n        height: 180,\n        width: 240,\n        display: 'flex',\n        padding: 2,\n        borderRadius: 1,\n        bgcolor: (theme) =>\n          theme.palette.mode === 'light' ? 'grey.100' : 'grey.900',\n        overflow: 'hidden',\n      }}\n      ref={containerRef}\n    >\n      <Box sx={{ width: 200 }}>\n        <FormControlLabel\n          control={<Switch checked={checked} onChange={handleChange} />}\n          label=\"Show from target\"\n        />\n        <Slide direction=\"up\" in={checked} container={containerRef.current}>\n          {icon}\n        </Slide>\n      </Box>\n    </Box>\n  );\n}\n"
}
~~~

**Result 21**

~~~
Created docs/src/pages/components/transitions/SlideFromContainer.tsx.
~~~

#### 22. create

~~~
{
 "path": "docs/src/pages/components/transitions/SlideFromContainer.js",
 "content": "import * as React from 'react';\nimport Box from '@material-ui/core/Box';\nimport Switch from '@material-ui/core/Switch';\nimport Paper from '@material-ui/core/Paper';\nimport Slide from '@material-ui/core/Slide';\nimport FormControlLabel from '@material-ui/core/FormControlLabel';\n\nconst icon = (\n  <Paper sx={{ m: 1, width: 100, height: 100 }} elevation={4}>\n    <Box component=\"svg\" sx={{ width: 100, height: 100 }}>\n      <Box\n        component=\"polygon\"\n        sx={{\n          fill: (theme) => theme.palette.common.white,\n          stroke: (theme) => theme.palette.divider,\n          strokeWidth: 1,\n        }}\n        points=\"0,100 50,00, 100,100\"\n      />\n    </Box>\n  </Paper>\n);\n\nexport default function SlideFromContainer() {\n  const [checked, setChecked] = React.useState(false);\n  const containerRef = React.useRef(null);\n\n  const handleChange = () => {\n    setChecked((prev) => !prev);\n  };\n\n  return (\n    <Box\n      sx={{\n        height: 180,\n        width: 240,\n        display: 'flex',\n        padding: 2,\n        borderRadius: 1,\n        bgcolor: (theme) =>\n          theme.palette.mode === 'light' ? 'grey.100' : 'grey.900',\n        overflow: 'hidden',\n      }}\n      ref={containerRef}\n    >\n      <Box sx={{ width: 200 }}>\n        <FormControlLabel\n          control={<Switch checked={checked} onChange={handleChange} />}\n          label=\"Show from target\"\n        />\n        <Slide direction=\"up\" in={checked} container={containerRef.current}>\n          {icon}\n        </Slide>\n      </Box>\n    </Box>\n  );\n}\n"
}
~~~

**Result 22**

~~~
Created docs/src/pages/components/transitions/SlideFromContainer.js.
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; git diff packages/material-ui/src/Slide/Slide.js; NODE_ENV=test npx mocha --exit packages/material-ui/src/{Slide/Slide,Drawer/Drawer,SwipeableDrawer/SwipeableDrawer,Dialog/Dialog,Snackbar/Snackbar}.test.js 2>&1 | grep -v \"^ *at \" | tail -40\nF=\"packages/material-ui/src/Slide/* docs/src/pages/components/transitions/SlideFromContainer.* \"\nnpx eslint --ext .js,.ts,.tsx $F; npx prettier --check $F docs/src/pages/components/transitions/transitions.md docs/pages/api-docs/slide.json docs/translations/api-docs/slide/slide.json",
 "timeout_s": 400
}
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; grep '\"typescript\"' packages/material-ui/package.json docs/package.json; cd packages/material-ui && time npx tsc -p tsconfig.json --noEmit 2>&1 | tail -20; cd ../../docs && time npx tsc -p tsconfig.json --noEmit 2>&1 | grep -i \"slide\\|error\" | head",
 "timeout_s": 900
}
~~~

**Result 23**

~~~
exit code 1, 12.8s
diff --git a/packages/material-ui/src/Slide/Slide.js b/packages/material-ui/src/Slide/Slide.js
index f5c3f266f1..7da8a694dd 100644
--- a/packages/material-ui/src/Slide/Slide.js
+++ b/packages/material-ui/src/Slide/Slide.js
@@ -1,7 +1,7 @@
 import * as React from 'react';
 import PropTypes from 'prop-types';
 import { Transition } from 'react-transition-group';
-import { elementAcceptingRef } from '@material-ui/utils';
+import { elementAcceptingRef, HTMLElementType } from '@material-ui/utils';
 import debounce from '../utils/debounce';
 import useForkRef from '../utils/useForkRef';
 import useTheme from '../styles/useTheme';
@@ -9,11 +9,19 @@ import { duration, easing } from '../styles/createTransitions';
 import { reflow, getTransitionProps } from '../transitions/utils';
 import { ownerWindow } from '../utils';

-// Translate the node so it can't be seen on the screen.
+function resolveContainer(container) {
+  return typeof container === 'function' ? container() : container;
+}
+
+// Translate the node outside of the container, or so it can't be seen on the screen without one.
 // Later, we're going to translate the node back to its original location with `none`.
-function getTranslateValue(direction, node) {
+function getTranslateValue(direction, node, container) {
   const rect = node.getBoundingClientRect();
   const containerWindow = ownerWindow(node);
+  const resolvedContainer = resolveContainer(container);
+  const bounds = resolvedContainer
+    ? resolvedContainer.getBoundingClientRect()
+    : { top: 0, left: 0, right: containerWindow.innerWidth, bottom: containerWindow.innerHeight };
   let transform;

   if (node.fakeTransform) {
@@ -35,23 +43,23 @@ function getTranslateValue(direction, node) {
   }

   if (direction === 'left') {
-    return `translateX(${containerWindow.innerWidth}px) translateX(${offsetX - rect.left}px)`;
+    return `translateX(${bounds.right}px) translateX(${offsetX - rect.left}px)`;
   }

   if (direction === 'right') {
-    return `translateX(-${rect.left + rect.width - offsetX}px)`;
+    return `translateX(${bounds.left + offsetX - rect.left - rect.width}px)`;
   }

   if (direction === 'up') {
-    return `translateY(${containerWindow.innerHeight}px) translateY(${offsetY - rect.top}px)`;
+    return `translateY(${bounds.bottom}px) translateY(${offsetY - rect.top}px)`;
   }

   // direction === 'down'
-  return `translateY(-${rect.top + rect.height - offsetY}px)`;
+  return `translateY(${bounds.top + offsetY - rect.top - rect.height}px)`;
 }

-export function setTranslateValue(direction, node) {
-  const transform = getTranslateValue(direction, node);
+export function setTranslateValue(direction, node, container) {
+  const transform = getTranslateValue(direction, node, container);

   if (transform) {
     node.style.webkitTransform = transform;
@@ -77,6 +85,7 @@ const Slide = React.forwardRef(function Slide(props, ref) {
   const {
     appear = true,
     children,
+    container,
     direction = 'down',
     easing: easingProp = defaultEasing,
     in: inProp,
@@ -110,7 +119,7 @@ const Slide = React.forwardRef(function Slide(props, ref) {
   };

   const handleEnter = normalizedTransitionCallback((node, isAppearing) => {
-    setTranslateValue(direction, node);
+    setTranslateValue(direction, node, container);
     reflow(node);

     if (onEnter) {
@@ -155,7 +164,7 @@ const Slide = React.forwardRef(function Slide(props, ref) {
     node.style.webkitTransition = theme.transitions.create('-webkit-transform', transitionProps);
     node.style.transition = theme.transitions.create('transform', transitionProps);

-    setTranslateValue(direction, node);
+    setTranslateValue(direction, node, container);

     if (onExit) {
       onExit(node);
@@ -174,9 +183,9 @@ const Slide = React.forwardRef(function Slide(props, ref) {

   const updatePosition = React.useCallback(() => {
     if (childrenRef.current) {
-      setTranslateValue(direction, childrenRef.current);
+      setTranslateValue(direction, childrenRef.current, container);
     }
-  }, [direction]);
+  }, [direction, container]);

   React.useEffect(() => {
     // Skip configuration where the position is screen size invariant.
@@ -186,7 +195,7 @@ const Slide = React.forwardRef(function Slide(props, ref) {

     const handleResize = debounce(() => {
       if (childrenRef.current) {
-        setTranslateValue(direction, childrenRef.current);
+        setTranslateValue(direction, childrenRef.current, container);
       }
     });

@@ -196,7 +205,7 @@ const Slide = React.forwardRef(function Slide(props, ref) {
       handleResize.clear();
       containerWindow.removeEventListener('resize', handleResize);
     };
-  }, [direction, inProp]);
+  }, [direction, inProp, container]);

   React.useEffect(() => {
     if (!inProp) {
@@ -250,6 +259,16 @@ Slide.propTypes /* remove-proptypes */ = {
    * A single child content element.
    */
   children: elementAcceptingRef,
+  /**
+   * An HTML element or function that returns one.
+   * The child node slides from and to the edges of the `container`.
+   *
+   * By default, it uses the edges of the window.
+   */
+  container: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
+    HTMLElementType,
+    PropTypes.func,
+  ]),
   /**
    * Direction the child node will enter from.
    * @default 'down'
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ........................................................
  .....,,,...................,,...........................
  .......,........,,,.................,,,.................
  ..

  158 passing (2s)
  12 pending

Checking formatting...
[warn] packages/material-ui/src/Slide/Slide.test.js
[warn] Code style issues found in the above file(s). Forgot to run Prettier?

~~~

**Result 24**

~~~
exit code 0, 55.0s
packages/material-ui/package.json:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
docs/package.json:    "typescript": "tsc -p tsconfig.json && tsc -p scripts/tsconfig.json",
../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.

real	0m19.312s
user	0m25.740s
sys	0m1.051s
pages/index.tsx(94,6): error TS2746: This JSX tag's 'children' prop expects a single child of type 'string | number | bigint | boolean | ReactElementLike | ReactNodeArray | Promise<AwaitedReactNodeLike>', but multiple children were provided.

real	0m35.575s
user	0m43.818s
sys	0m1.614s

~~~

**Solver note**

~~~
Tests pass and the type errors all come from existing dependency typings, not Slide. I'm fixing test formatting next, then running the repo's generators in a scratch copy to check my hand-written propTypes and API docs.


~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; npx prettier packages/material-ui/src/Slide/Slide.test.js | diff packages/material-ui/src/Slide/Slide.test.js -\n(cd packages/material-ui && npx tslint -p tsconfig.json \"src/Slide/*.d.ts\" && echo tslint ok)\nD=$(mktemp -d)/t; mkdir $D; tar --exclude=node_modules --exclude=.git --exclude=build --exclude=.next -cf - . | tar xf - -C $D\nfor n in $(find . -name node_modules -maxdepth 3 -prune); do ln -s /testbed/$n $D/$n; done\ncd $D; export BABEL_ENV=development\ntimeout 200 npx babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts 2>&1 | tail -5\ntimeout 200 env __NEXT_EXPORT_TRAILING_SLASH=true npx babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts ./docs/pages/api-docs ./packages/material-ui/src --apiPagesManifestPath ./docs/src/pagesApi.js 2>&1 | tail -5\nfor f in packages/material-ui/src/Slide/Slide.js packages/material-ui/src/Slide/Slide.d.ts docs/pages/api-docs/slide.json docs/translations/api-docs/slide/slide.json; do ls -l --time-sort=yes $f 2>/dev/null || ls -l $f; diff $f /testbed/$f && echo same; done\ncd /testbed; git status --short",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 38.9s
611,613c611
<           expect(childRef.current.style.transform).to.equal(
<             'translateY(400px) translateY(-200px)',
<           );
---
>           expect(childRef.current.style.transform).to.equal('translateY(400px) translateY(-200px)');
tslint ok
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
    at Object.newLoader [as .ts] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
-rw-rw-r-- 1 root root 9552 Dec 23 05:13 packages/material-ui/src/Slide/Slide.js
same
-rw-rw-r-- 1 root root 2056 Dec 23 05:10 packages/material-ui/src/Slide/Slide.d.ts
same
-rw-rw-r-- 1 root root 1534 Dec 23 05:10 docs/pages/api-docs/slide.json
same
-rw-rw-r-- 1 root root 1180 Dec 23 05:10 docs/translations/api-docs/slide/slide.json
same
 M docs/pages/api-docs/slide.json
 M docs/src/pages/components/transitions/transitions.md
 M docs/translations/api-docs/slide/slide.json
 M package.json
 M packages/material-ui/src/Slide/Slide.d.ts
 M packages/material-ui/src/Slide/Slide.js
 M packages/material-ui/src/Slide/Slide.test.js
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/components/transitions/SlideFromContainer.js
?? docs/src/pages/components/transitions/SlideFromContainer.tsx

~~~

**Assistant**

~~~
The API docs script crashed, so its "same" result proves nothing yet. I'll look at the error and fix the formatting.
~~~

#### 26. edit

~~~
{
 "path": "packages/material-ui/src/Slide/Slide.test.js",
 "old": "          expect(childRef.current.style.transform).to.equal(\n            'translateY(400px) translateY(-200px)',\n          );",
 "new": "          expect(childRef.current.style.transform).to.equal('translateY(400px) translateY(-200px)');"
}
~~~

**Result 26**

~~~
Edited packages/material-ui/src/Slide/Slide.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
{
 "command": "cd $(ls -d /tmp/tmp.*/t | tail -1); pwd; date; ls -l packages/material-ui/src/{Slide/Slide,Fade/Fade}.js; export BABEL_ENV=development\ntimeout 200 env __NEXT_EXPORT_TRAILING_SLASH=true npx babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js 2>&1 | head -30\nfor f in packages/material-ui/src/Slide/Slide.d.ts docs/pages/api-docs/slide.json docs/translations/api-docs/slide/slide.json; do ls -l $f; diff $f /testbed/$f && echo same; done\ncd /testbed; npx prettier --check packages/material-ui/src/Slide/*; NODE_ENV=test BABEL_ENV= npx mocha --exit packages/material-ui/src/Slide/Slide.test.js 2>&1 | tail -5",
 "timeout_s": 400
}
~~~

**Result 27**

~~~
exit code 0, 11.5s
/tmp/tmp.iH7CyPc6Wh/t
Wed Dec 23 05:13:17 UTC 2026
-rw-rw-r-- 1 root root 5488 Dec 23 05:13 packages/material-ui/src/Fade/Fade.js
-rw-rw-r-- 1 root root 9552 Dec 23 05:13 packages/material-ui/src/Slide/Slide.js
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
/testbed/docs/src/modules/utils/parseTest.ts:1
import * as babel from '@babel/core';
^^^^^^

SyntaxError: Cannot use import statement outside a module
    at Object.compileFunction (node:vm:360:18)
    at wrapSafe (node:internal/modules/cjs/loader:1126:15)
    at Module._compile (node:internal/modules/cjs/loader:1162:27)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .ts] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
-rw-rw-r-- 1 root root 2056 Dec 23 05:10 packages/material-ui/src/Slide/Slide.d.ts
same
-rw-rw-r-- 1 root root 1534 Dec 23 05:10 docs/pages/api-docs/slide.json
same
-rw-rw-r-- 1 root root 1180 Dec 23 05:10 docs/translations/api-docs/slide/slide.json
same
Checking formatting...
All matched files use Prettier code style!

  ........................................................

  56 passing (1s)


~~~

**Solver note**

~~~
The propTypes generator ran and matches my output. The API script failed because `docs` resolves through a symlink back to `/testbed`, so I'm repointing the workspace links at the copy next.


~~~

#### 28. bash

~~~
{
 "command": "D=$(ls -d /tmp/tmp.*/t | tail -1); cd $D; rm node_modules; mkdir node_modules\nfor p in $(ls -A /testbed/node_modules); do cp -P --remove-destination -r -s /dev/null /dev/null 2>/dev/null; if [ -L /testbed/node_modules/$p ]; then cp -P /testbed/node_modules/$p node_modules/; elif [ $p = @material-ui ]; then cp -a /testbed/node_modules/$p node_modules/; else ln -s /testbed/node_modules/$p node_modules/$p; fi; done\nls -l node_modules | grep docs; export BABEL_ENV=development\ngit init -q . 2>/dev/null\ntimeout 300 env __NEXT_EXPORT_TRAILING_SLASH=true npx babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js 2>&1 | tail -12\nfor f in packages/material-ui/src/Slide/Slide.d.ts docs/pages/api-docs/slide.json docs/translations/api-docs/slide/slide.json; do ls -l $f; diff $f /testbed/$f && echo same; done; cd /testbed; git status --short",
 "timeout_s": 500
}
~~~

**Result 28**

~~~
exit code 0, 94.2s
lrwxrwxrwx 1 root root    7 Dec 23 05:13 docs -> ../docs
lrwxrwxrwx 1 root root   34 Dec 23 05:13 docsearch.js -> /testbed/node_modules/docsearch.js
lrwxrwxrwx 1 root root   25 Dec 23 05:13 feedback -> ../docs/packages/feedback
lrwxrwxrwx 1 root root   37 Dec 23 05:14 netlify-plugin-cache-docs -> ../packages/netlify-plugin-cache-docs
    at TypeScriptParserMixin.parseVarStatement (/testbed/node_modules/@babel/parser/src/plugins/typescript/index.ts:3126:33)
    at TypeScriptParserMixin.parseStatementContent (/testbed/node_modules/@babel/parser/src/parser/statement.ts:607:21)
    at TypeScriptParserMixin.parseStatementContent (/testbed/node_modules/@babel/parser/src/plugins/typescript/index.ts:3185:20)
    at TypeScriptParserMixin.parseStatementLike (/testbed/node_modules/@babel/parser/src/parser/statement.ts:477:17)
    at TypeScriptParserMixin.parseStatementListItem (/testbed/node_modules/@babel/parser/src/parser/statement.ts:426:17)
    at TypeScriptParserMixin.parseExportDeclaration (/testbed/node_modules/@babel/parser/src/parser/statement.ts:2630:17) {
  code: 'BABEL_PARSE_ERROR',
  reasonCode: 'DeclarationMissingInitializer',
  loc: Position { line: 64, column: 50, index: 2606 },
  pos: 2606,
  syntaxPlugin: undefined
}
-rw-rw-r-- 1 root root 2056 Dec 23 05:15 packages/material-ui/src/Slide/Slide.d.ts
same
-rw-rw-r-- 1 root root 1534 Dec 23 05:15 docs/pages/api-docs/slide.json
same
-rw-rw-r-- 1 root root 1180 Dec 23 05:15 docs/translations/api-docs/slide/slide.json
same
 M docs/pages/api-docs/slide.json
 M docs/src/pages/components/transitions/transitions.md
 M docs/translations/api-docs/slide/slide.json
 M package.json
 M packages/material-ui/src/Slide/Slide.d.ts
 M packages/material-ui/src/Slide/Slide.js
 M packages/material-ui/src/Slide/Slide.test.js
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/components/transitions/SlideFromContainer.js
?? docs/src/pages/components/transitions/SlideFromContainer.tsx

~~~

#### 29. bash

~~~
ls -l /dev/null; rm -rf $(dirname $(ls -d /tmp/tmp.*/t | tail -1)); cd /testbed; ls packages/material-ui/src/Slide
~~~

**Result 29**

~~~
exit code 0, 1.3s
crw-rw-rw- 1 root root 1, 3 Dec 23 05:07 /dev/null
Slide.d.ts
Slide.js
Slide.test.js
index.d.ts
index.js

~~~

**Assistant**

~~~
`Slide` now has a `container` prop: pass a DOM node and the child slides from and to that node's edges instead of the window's. All 56 Slide tests pass, and the Drawer, SwipeableDrawer, Dialog and Snackbar tests passed too.

**How it behaves**
- **Name:** I used `container` rather than the issue's `parent`/`anchor`, because `Portal`, `Popper` and `Popover` already use that name. As there, it takes an element or a function that returns one.
- **Default:** if it is missing, `null`, or a function returning `null`, the window is used as before.
- **Where it applies:** all four directions, on enter and exit. While the child is hidden, its position also updates when the container changes or, for `left` and `up`, when the window resizes.
- **Bug fixed along the way:** `right` and `down` put a fixed minus sign in front of the distance. That gave invalid CSS like `--5px` when the element was already past the edge, which is much more likely with a container. The sign is now calculated.

**What changed**
- **Component:** `Slide.js` and `Slide.d.ts`.
- **Docs:** the API pages, plus a "Slide relative to a container" section on the transitions page with a new `SlideFromContainer` demo (JS and TS). I haven't viewed the demo in a browser.
- **Tests:** new cases in `Slide.test.js` for every direction, the function form, the window fallback, container changes and resize.

**Checks**
- Lint and formatting are clean on the files I changed.
- Type-checking reports errors in installed type packages and in `docs/pages/index.tsx`, but none in the Slide code or the new demo.
- I ran the propTypes and API docs generators in a scratch copy, and their Slide output matches what I wrote. The API docs one stopped with a parse error, but only after it had written the Slide files.

To hide the child while it is outside the container, the container needs `overflow: hidden`; the docs say so.
~~~

Session completed.
