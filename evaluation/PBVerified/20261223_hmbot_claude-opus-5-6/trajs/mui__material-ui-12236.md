# mui__material-ui-12236

Local evaluation result: resolved.

Submitted patch SHA-256: `a70ba949c526e3e87a45c67615505b87e52385367b712b83b2101fa43651524b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "innerRef" packages docs/src pages 2>/dev/null --include=* --exclude-dir=node_modules --exclude-dir=build | head -60; F=$(find packages -path '*node_modules*' -prune -o -name '*ithWidth*' -print -o -name 'withTheme*' -print -o -name 'withMobileDialog*' -print -o -name 'withStyles*' -print); echo "$F"; cat packages/material-ui/src/withWidth/*
~~~

#### 2. bash

~~~
cd /testbed; cat package.json | head -60; cat packages/material-ui/src/styles/withTheme.* packages/material-ui/src/styles/withStyles.* packages/material-ui/src/withMobileDialog/*; git log --oneline -S innerRef | head -20
~~~

**Result 1**

~~~
exit code 0, 1.5s
18aa6293a [input] Forward required, readOnly and autoFocus (#12234)
e506d416d [core] Rename node to ref (#12235)
267beda00 [lab] Build and export fixes (#12233)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/styles/withStyles.js
packages/material-ui/src/styles/withStyles.d.ts
packages/material-ui/src/styles/withStyles.test.js
packages/material-ui/src/ButtonBase/ButtonBase.js
docs/src/pages/customization/css-in-js/css-in-js.md
packages/material-ui/src/styles/withStyles.js
packages/material-ui/src/styles/withTheme.test.js
packages/material-ui/src/styles/withTheme.js
packages/material-ui/src/styles/withStyles.d.ts
packages/material-ui/src/styles/withTheme.d.ts
packages/material-ui/src/styles/withStyles.test.js
packages/material-ui/src/withWidth
packages/material-ui/src/withWidth/withWidth.d.ts
packages/material-ui/src/withWidth/withWidth.test.js
packages/material-ui/src/withWidth/withWidth.spec.tsx
packages/material-ui/src/withWidth/withWidth.js
packages/material-ui/src/withMobileDialog
packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
packages/material-ui/src/withMobileDialog/withMobileDialog.js
packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts
export { default } from './withWidth';
export * from './withWidth';
export { default } from './withWidth';
export * from './withWidth';
import { Breakpoint } from '../styles/createBreakpoints';
import { ConsistentWith, Overwrite } from '..';

export interface WithWidthOptions {
  resizeInterval: number;
}

export interface WithWidthProps {
  width: Breakpoint;
}

export function isWidthDown(
  breakpoint: Breakpoint,
  screenWidth: Breakpoint,
  inclusive?: boolean,
): boolean;

export function isWidthUp(
  breakpoint: Breakpoint,
  screenWidth: Breakpoint,
  inclusive?: boolean,
): boolean;

export default function withWidth(
  options?: WithWidthOptions,
): <P extends ConsistentWith<P, WithWidthProps>>(
  component: React.ComponentType<P & WithWidthProps>,
) => React.ComponentClass<Overwrite<P, Partial<WithWidthProps>>>;
/* eslint-disable react/no-did-mount-set-state */

import React from 'react';
import PropTypes from 'prop-types';
import EventListener from 'react-event-listener';
import debounce from 'debounce'; // < 1kb payload overhead when lodash/debounce is > 3kb.
import wrapDisplayName from 'recompose/wrapDisplayName';
import hoistNonReactStatics from 'hoist-non-react-statics';
import withTheme from '../styles/withTheme';
import { keys as breakpointKeys } from '../styles/createBreakpoints';
import getThemeProps from '../styles/getThemeProps';

// By default, returns true if screen width is the same or greater than the given breakpoint.
export const isWidthUp = (breakpoint, width, inclusive = true) => {
  if (inclusive) {
    return breakpointKeys.indexOf(breakpoint) <= breakpointKeys.indexOf(width);
  }
  return breakpointKeys.indexOf(breakpoint) < breakpointKeys.indexOf(width);
};

// By default, returns true if screen width is the same or less than the given breakpoint.
export const isWidthDown = (breakpoint, width, inclusive = true) => {
  if (inclusive) {
    return breakpointKeys.indexOf(width) <= breakpointKeys.indexOf(breakpoint);
  }
  return breakpointKeys.indexOf(width) < breakpointKeys.indexOf(breakpoint);
};

const withWidth = (options = {}) => Component => {
  const {
    withTheme: withThemeOption = false,
    noSSR = false,
    initialWidth: initialWidthOption,
    resizeInterval = 166, // Corresponds to 10 frames at 60 Hz.
  } = options;

  class WithWidth extends React.Component {
    handleResize = debounce(() => {
      const width = this.getWidth();
      if (width !== this.state.width) {
        this.setState({
          width,
        });
      }
    }, resizeInterval);

    constructor(props) {
      super(props);

      if (noSSR) {
        this.state.width = this.getWidth();
      }
    }

    state = {
      width: undefined,
    };

    componentDidMount() {
      const width = this.getWidth();
      if (width !== this.state.width) {
        this.setState({
          width,
        });
      }
    }

    componentWillUnmount() {
      this.handleResize.clear();
    }

    getWidth(innerWidth = window.innerWidth) {
      const breakpoints = this.props.theme.breakpoints;
      let width = null;

      /**
       * Start with the slowest value as low end devices often have a small screen.
       *
       * innerWidth |xs      sm      md      lg      xl
       *            |-------|-------|-------|-------|------>
       * width      |  xs   |  sm   |  md   |  lg   |  xl
       */
      let index = 1;
      while (width === null && index < breakpointKeys.length) {
        const currentWidth = breakpointKeys[index];

        // @media are inclusive, so reproduce the behavior here.
        if (innerWidth < breakpoints.values[currentWidth]) {
          width = breakpointKeys[index - 1];
          break;
        }

        index += 1;
      }

      width = width || 'xl';
      return width;
    }

    render() {
      const { initialWidth, theme, width, ...other } = this.props;

      const props = {
        width:
          width ||
          this.state.width ||
          initialWidth ||
          initialWidthOption ||
          getThemeProps({ theme, name: 'MuiWithWidth' }).initialWidth,
        ...other,
      };
      const more = {};

      if (withThemeOption) {
        more.theme = theme;
      }

      // When rendering the component on the server,
      // we have no idea about the client browser screen width.
      // In order to prevent blinks and help the reconciliation of the React tree
      // we are not rendering the child component.
      //
      // An alternative is to use the `initialWidth` property.
      if (props.width === undefined) {
        return null;
      }

      return (
        <EventListener target="window" onResize={this.handleResize}>
          <Component {...more} {...props} />
        </EventListener>
      );
    }
  }

  WithWidth.propTypes = {
    /**
     * As `window.innerWidth` is unavailable on the server,
     * we default to rendering an empty component during the first mount.
     * In some situation, you might want to use an heuristic to approximate
     * the screen width of the client browser screen width.
     *
     * For instance, you could be using the user-agent or the client-hints.
     * http://caniuse.com/#search=client%20hint
     */
    initialWidth: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),
    /**
     * @ignore
     */
    theme: PropTypes.object.isRequired,
    /**
     * Bypass the width calculation logic.
     */
    width: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),
  };

  if (process.env.NODE_ENV !== 'production') {
    WithWidth.displayName = wrapDisplayName(Component, 'WithWidth');
  }

  hoistNonReactStatics(WithWidth, Component);

  return withTheme()(WithWidth);
};

export default withWidth;
import * as React from 'react';
import { Grid } from '..';
import { Theme, createStyles } from '../styles';
import withStyles, { WithStyles } from '../styles/withStyles';
import withWidth, { WithWidthProps } from '../withWidth';

const styles = (theme: Theme) =>
  createStyles({
    root: {
      display: 'flex',
      flexDirection: 'column',
      backgroundColor: theme.palette.common.black,
    },
  });

interface IHelloProps extends WithWidthProps, WithStyles<typeof styles> {
  name?: string;
}

export class Hello extends React.Component<IHelloProps> {
  public static defaultProps = {
    name: 'Alex',
  };

  public render() {
    return (
      <Grid
        className={this.props.classes.root}
        direction={this.props.width === 'sm' ? 'column' : 'row'}
      >
        <h1>Hello {this.props.name}!</h1>
      </Grid>
    );
  }
}

const Decorated = withWidth()(withStyles(styles)(Hello));

<Decorated name="Bob" />;

const WidthSFC = withWidth()<{
  // shouldn't need to specify width here; it's a given
  name: string;
}>(({ width, name }) => <div style={{ width }}>hello, {name}</div>);

<WidthSFC name="Hortense" />;
import React from 'react';
import { assert } from 'chai';
import { useFakeTimers } from 'sinon';
import { createMount, createShallow } from '../test-utils';
import withWidth, { isWidthDown, isWidthUp } from './withWidth';
import createBreakpoints from '../styles/createBreakpoints';
import createMuiTheme from '../styles/createMuiTheme';

const Empty = () => <div />;
const EmptyWithWidth = withWidth()(Empty);

const breakpoints = createBreakpoints({});
const TEST_ENV_WIDTH = window.innerWidth > breakpoints.values.md ? 'md' : 'sm';

describe('withWidth', () => {
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow({ dive: true, disableLifecycleMethods: true });
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  describe('server side rendering', () => {
    it('should not render the children as the width is unknown', () => {
      const wrapper = shallow(<EmptyWithWidth />);
      assert.strictEqual(wrapper.type(), null, 'should render nothing');
    });
  });

  describe('prop: width', () => {
    it('should be able to override it', () => {
      const wrapper = mount(<EmptyWithWidth width="xl" />);
      assert.strictEqual(wrapper.find(Empty).props().width, 'xl');
    });
  });

  describe('browser', () => {
    it('should provide the right width to the child element', () => {
      const wrapper = mount(<EmptyWithWidth />);
      assert.strictEqual(wrapper.find(Empty).props().width, TEST_ENV_WIDTH);
    });
  });

  describe('isWidthUp', () => {
    it('should work as default inclusive', () => {
      assert.strictEqual(isWidthUp('md', 'lg'), true, 'should accept larger size');
      assert.strictEqual(isWidthUp('md', 'md'), true, 'should be inclusive');
      assert.strictEqual(isWidthUp('md', 'sm'), false, 'should reject smaller size');
    });
    it('should work as exclusive', () => {
      assert.strictEqual(isWidthUp('md', 'lg', false), true, 'should accept larger size');
      assert.strictEqual(isWidthUp('md', 'md', false), false, 'should be exclusive');
      assert.strictEqual(isWidthUp('md', 'sm', false), false, 'should reject smaller size');
    });
  });

  describe('isWidthDown', () => {
    it('should work as default inclusive', () => {
      assert.strictEqual(isWidthDown('md', 'lg', true), false, 'should reject larger size');
      assert.strictEqual(isWidthDown('md', 'md', true), true, 'should be inclusive');
      assert.strictEqual(isWidthDown('md', 'sm', true), true, 'should accept smaller size');
    });
    it('should work as exclusive', () => {
      assert.strictEqual(isWidthDown('md', 'lg', false), false, 'should reject larger size');
      assert.strictEqual(isWidthDown('md', 'md', false), false, 'should be exclusive');
      assert.strictEqual(isWidthDown('md', 'sm', false), true, 'should accept smaller size');
    });
  });

  describe('width computation', () => {
    it('should work as expected', () => {
      const wrapper = shallow(<EmptyWithWidth />);
      const instance = wrapper.instance();
      const getWidth = instance.getWidth.bind(instance);

      breakpoints.keys.forEach(key => {
        assert.strictEqual(
          getWidth(breakpoints.values[key]),
          key,
          'should return the matching width',
        );
      });
    });
  });

  describe('handle resize', () => {
    let clock;

    before(() => {
      clock = useFakeTimers();
    });

    after(() => {
      clock.restore();
    });

    it('should handle resize event', () => {
      const wrapper = shallow(<EmptyWithWidth width="sm" />);
      assert.strictEqual(wrapper.state().width, undefined);
      wrapper.simulate('resize');
      clock.tick(166);
      assert.strictEqual(wrapper.state().width, TEST_ENV_WIDTH);
    });
  });

  describe('prop: initialWidth', () => {
    it('should work as expected', () => {
      const element = <EmptyWithWidth initialWidth="lg" />;

      // First mount on the server
      const wrapper1 = shallow(element);
      assert.strictEqual(wrapper1.find(Empty).props().width, 'lg');

      // Second mount on the client
      const wrapper2 = mount(element);
      assert.strictEqual(wrapper2.find(Empty).props().width, TEST_ENV_WIDTH);
    });
  });

  describe('option: initialWidth', () => {
    it('should work as expected', () => {
      const EmptyWithWidth2 = withWidth({ initialWidth: 'lg' })(Empty);
      const element = <EmptyWithWidth2 />;

      // First mount on the server
      const wrapper1 = shallow(element);
      assert.strictEqual(wrapper1.find(Empty).props().width, 'lg');

      // Second mount on the client
      const wrapper2 = mount(element);
      assert.strictEqual(wrapper2.find(Empty).props().width, TEST_ENV_WIDTH);
    });
  });

  describe('theme prop: MuiWithWidth.initialWidth', () => {
    it('should use theme prop', () => {
      const EmptyWithWidth2 = withWidth()(Empty);
      const theme = createMuiTheme({ props: { MuiWithWidth: { initialWidth: 'lg' } } });
      const element = <EmptyWithWidth2 theme={theme} />;
      // First mount on the server
      const wrapper1 = shallow(element);
      assert.strictEqual(wrapper1.find(Empty).props().width, 'lg');

      // Second mount on the client
      const wrapper2 = mount(element);
      assert.strictEqual(wrapper2.find(Empty).props().width, TEST_ENV_WIDTH);
    });
  });

  describe('option: withTheme', () => {
    it('should inject the theme', () => {
      const EmptyWithWidth2 = withWidth({ withTheme: true })(Empty);
      const wrapper = mount(<EmptyWithWidth2 />);
      assert.strictEqual(typeof wrapper.find(Empty).props().theme, 'object');
    });

    it('should forward the theme', () => {
      const EmptyWithWidth2 = withWidth({ withTheme: true })(Empty);
      const theme = createMuiTheme();
      const wrapper = mount(<EmptyWithWidth2 theme={theme} />);
      assert.strictEqual(wrapper.find(Empty).props().theme, theme);
    });
  });

  describe('option: noSSR', () => {
    it('should work as expected', () => {
      const EmptyWithWidth2 = withWidth({ noSSR: true })(Empty);
      const wrapper = shallow(<EmptyWithWidth2 />);
      assert.strictEqual(wrapper.find(Empty).props().width, TEST_ENV_WIDTH);
    });
  });
});

~~~

**Result 2**

~~~
exit code 0, 3.8s
{
  "name": "material-ui-workspace",
  "private": true,
  "author": "Material-UI Team",
  "version": "1.4.0",
  "description": "Material-UI's workspace package",
  "keywords": [
    "react",
    "react-component",
    "material design",
    "material-ui"
  ],
  "repository": {
    "type": "git",
    "url": "https://github.com/mui-org/material-ui.git"
  },
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mui-org/material-ui/issues"
  },
  "homepage": "http://material-ui.com/",
  "scripts": {
    "start": "yarn docs:dev",
    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
    "docs:build": "cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
    "docs:start": "next start",
    "docs:export": "next export -o docs/export && yarn docs:build-sw && cp docs/_headers docs/export/_headers && cp docs/_redirects docs/export/_redirects",
    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
    "docs:deploy": "git push material-ui-docs master:latest",
    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
    "prettier": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore | xargs prettier --write",
    "size": "size-limit",
    "size:why": "size-limit --why packages/material-ui/build/index.js",
    "size:overhead:why": "size-limit --why ./test/size/overhead.js",
    "spellcheck": "eslint . --config .eslintrc.spellcheck.js && echo \"eslint: no lint errors\"",
    "test": "yarn lint && yarn flow && yarn typescript && yarn test:unit",
    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
    "test:watch": "yarn test:unit --watch",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
    "typescript": "tsc -p tsconfig.json",
    "flow": "flow --show-all-errors",
    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN || true"
  },
  "peerDependencies": {
    "react": "*",
    "react-dom": "*"
  },
  "dependencies": {},
  "devDependencies": {
    "@babel/cli": "7.0.0-beta.42",
    "@babel/core": "7.0.0-beta.42",
import { Theme } from './createMuiTheme';
import { ConsistentWith } from '..';

export interface WithTheme {
  theme: Theme;
}

declare const withTheme: () => <P extends ConsistentWith<P, WithTheme>>(
  component: React.ComponentType<P & WithTheme>,
) => React.ComponentClass<P>;

export default withTheme;
import React from 'react';
import hoistNonReactStatics from 'hoist-non-react-statics';
import wrapDisplayName from 'recompose/wrapDisplayName';
import createMuiTheme from './createMuiTheme';
import themeListener from './themeListener';

let defaultTheme;

function getDefaultTheme() {
  if (defaultTheme) {
    return defaultTheme;
  }

  defaultTheme = createMuiTheme();
  return defaultTheme;
}

// Provide the theme object as a property to the input component.
const withTheme = () => Component => {
  class WithTheme extends React.Component {
    unsubscribeId = null;

    constructor(props, context) {
      super(props, context);

      this.state = {
        // We use || as the function call is lazy evaluated.
        theme: themeListener.initial(context) || getDefaultTheme(),
      };
    }

    state = {};

    componentDidMount() {
      this.unsubscribeId = themeListener.subscribe(this.context, theme => {
        this.setState({ theme });
      });
    }

    componentWillUnmount() {
      if (this.unsubscribeId !== null) {
        themeListener.unsubscribe(this.context, this.unsubscribeId);
      }
    }

    render() {
      return <Component theme={this.state.theme} {...this.props} />;
    }
  }

  WithTheme.contextTypes = themeListener.contextTypes;

  if (process.env.NODE_ENV !== 'production') {
    WithTheme.displayName = wrapDisplayName(Component, 'WithTheme');
  }

  hoistNonReactStatics(WithTheme, Component);

  if (process.env.NODE_ENV !== 'production') {
    // Exposed for test purposes.
    WithTheme.Naked = Component;
  }

  return WithTheme;
};

export default withTheme;
import React from 'react';
import { assert } from 'chai';
import createBroadcast from 'brcast';
import { createShallow, createMount } from '../test-utils';
import { CHANNEL } from './themeListener';
import withTheme from './withTheme';

const Empty = () => <div />;

describe('withTheme', () => {
  let shallow;
  let context;
  let mount;
  let broadcast;

  before(() => {
    shallow = createShallow();
    mount = createMount();
    broadcast = createBroadcast();
    context = { [CHANNEL]: broadcast };
  });

  after(() => {
    mount.cleanUp();
  });

  it('should use the theme provided by the context', () => {
    const theme = { themeProperty: 'foo
...[16177 characters omitted]...
   const classes2 = wrapper.find(Empty).props().classes;
        assert.strictEqual(classes1, classes2);
      });

      it('should recycle even when a classes property is provided', () => {
        const inputClasses = { root: 'foo' };
        const wrapper = mount(<StyledComponent1 classes={inputClasses} />);
        const classes1 = wrapper.find(Empty).props().classes;
        wrapper.setProps({
          classes: inputClasses,
        });
        const classes2 = wrapper.find(Empty).props().classes;
        assert.strictEqual(classes1, classes2);
      });

      it('should invalidate the cache', () => {
        const wrapper = mount(<StyledComponent1 classes={{ root: 'foo' }} />);
        const classes1 = wrapper.find(Empty).props().classes;
        assert.deepEqual(classes1, {
          root: `${classes.root} foo`,
        });
        wrapper.setProps({
          classes: { root: 'bar' },
        });
        const classes2 = wrapper.find(Empty).props().classes;
        assert.notStrictEqual(classes1, classes2);
        assert.deepEqual(classes2, {
          root: `${classes.root} bar`,
        });
      });
    });
  });

  describe('mount', () => {
    let sheetsRegistry;
    let jss;
    let generateClassName;

    beforeEach(() => {
      jss = create(jssPreset());
      generateClassName = createGenerateClassName();
      sheetsRegistry = new SheetsRegistry();
    });

    it('should run lifecycles with no theme', () => {
      const styles = { root: { display: 'flex' } };
      const StyledComponent = withStyles(styles)(Empty);

      const wrapper = mount(
        <MuiThemeProvider theme={createMuiTheme()}>
          <JssProvider registry={sheetsRegistry} jss={jss} generateClassName={generateClassName}>
            <StyledComponent />
          </JssProvider>
        </MuiThemeProvider>,
      );
      assert.strictEqual(sheetsRegistry.registry.length, 1);
      assert.deepEqual(sheetsRegistry.registry[0].classes, { root: 'Empty-root-1' });
      wrapper.update();
      assert.strictEqual(sheetsRegistry.registry.length, 1, 'should only attach once');
      assert.deepEqual(sheetsRegistry.registry[0].classes, { root: 'Empty-root-1' });
      wrapper.setProps({ theme: createMuiTheme() });
      assert.strictEqual(sheetsRegistry.registry.length, 1, 'should only attach once');
      assert.deepEqual(sheetsRegistry.registry[0].classes, { root: 'Empty-root-1' });

      wrapper.unmount();
      assert.strictEqual(sheetsRegistry.registry.length, 0);
    });

    it('should work when depending on a theme', () => {
      const styles = theme => ({ root: { padding: theme.spacing.unit } });
      const StyledComponent = withStyles(styles, { name: 'MuiTextField' })(Empty);

      const wrapper = mount(
        <MuiThemeProvider theme={createMuiTheme()}>
          <JssProvider registry={sheetsRegistry} jss={jss} generateClassName={generateClassName}>
            <StyledComponent />
          </JssProvider>
        </MuiThemeProvider>,
      );
      assert.strictEqual(sheetsRegistry.registry.length, 1, 'should only attach once');
      assert.deepEqual(sheetsRegistry.registry[0].classes, { root: 'MuiTextField-root-1' });
      wrapper.setProps({ theme: createMuiTheme() });
      assert.strictEqual(sheetsRegistry.registry.length, 1, 'should only attach once');
      assert.deepEqual(sheetsRegistry.registry[0].classes, { root: 'MuiTextField-root-2' });
    });

    it('should support the overrides key', () => {
      const styles = { root: { padding: 8 } };
      const StyledComponent = withStyles(styles, { name: 'MuiTextField' })(Empty);

      mount(
        <MuiThemeProvider
          theme={createMuiTheme({
            overrides: {
              MuiTextField: {
                root: {
                  padding: 9,
                },
              },
            },
          })}
        >
          <JssProvider registry={sheetsRegistry} jss={jss} generateClassName={generateClassName}>
            <StyledComponent />
          </JssProvider>
        </MuiThemeProvider>,
      );

      assert.strictEqual(sheetsRegistry.registry.length, 1, 'should only attach once');
      assert.deepEqual(sheetsRegistry.registry[0].rules.raw, { root: { padding: 9 } });
    });

    describe('options: disableStylesGeneration', () => {
      it('should not generate the styles', () => {
        const styles = { root: { display: 'flex' } };
        const StyledComponent = withStyles(styles)(Empty);

        const wrapper = mount(
          <MuiThemeProvider theme={createMuiTheme()} disableStylesGeneration>
            <JssProvider registry={sheetsRegistry} jss={jss} generateClassName={generateClassName}>
              <StyledComponent />
            </JssProvider>
          </MuiThemeProvider>,
        );
        assert.strictEqual(sheetsRegistry.registry.length, 0);
        assert.deepEqual(wrapper.find(Empty).props().classes, {});
        wrapper.unmount();
        assert.strictEqual(sheetsRegistry.registry.length, 0);
      });
    });
  });

  describe('HMR with same state', () => {
    it('should take the new stylesCreator into account', () => {
      const styles1 = { root: { padding: 1 } };
      const StyledComponent1 = withStyles(styles1, { name: 'MuiTextField' })(Empty);
      const wrapper = mount(<StyledComponent1 />);

      const styles2 = { root: { padding: 2 } };
      const StyledComponent2 = withStyles(styles2, { name: 'MuiTextField' })(Empty);

      // Simulate react-hot-loader behavior
      wrapper.instance().componentDidUpdate = StyledComponent2.prototype.componentDidUpdate;

      const classes1 = wrapper.childAt(0).props().classes.root;
      wrapper.setProps({});
      wrapper.update();
      const classes2 = wrapper.childAt(0).props().classes.root;

      assert.notStrictEqual(classes1, classes2, 'should generate new classes');
    });
  });
});
export { default } from './withMobileDialog';
export * from './withMobileDialog';
export { default } from './withMobileDialog';
import { Breakpoint } from '../styles/createBreakpoints';
import { WithWidthProps } from '../withWidth';

export interface WithMobileDialogOptions {
  breakpoint: Breakpoint;
}

export interface InjectedProps {
  fullScreen?: boolean;
}

export default function withMobileDialog<P = {}>(
  options?: WithMobileDialogOptions,
): (
  component: React.ComponentType<P & InjectedProps & Partial<WithWidthProps>>,
) => React.ComponentType<P & Partial<WithWidthProps>>;
import React from 'react';
import PropTypes from 'prop-types';
import withWidth, { isWidthDown } from '../withWidth';

/**
 * Dialog will responsively be full screen *at or below* the given breakpoint
 * (defaults to 'sm' for mobile devices).
 * Notice that this Higher-order Component is incompatible with server side rendering.
 */
const withMobileDialog = (options = {}) => Component => {
  const { breakpoint = 'sm' } = options;

  function WithMobileDialog(props) {
    return <Component fullScreen={isWidthDown(breakpoint, props.width)} {...props} />;
  }

  WithMobileDialog.propTypes = {
    width: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']).isRequired,
  };

  return withWidth()(WithMobileDialog);
};

export default withMobileDialog;
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import Paper from '../Paper';
import Dialog from '../Dialog';
import withMobileDialog from './withMobileDialog';

describe('withMobileDialog', () => {
  let shallow;
  let classes;
  const defaultProps = {
    open: false,
  };

  before(() => {
    shallow = createShallow({ untilSelector: 'Dialog' });
    classes = getClasses(<Dialog {...defaultProps}>foo</Dialog>);
  });

  function isFullScreen(breakpoints, width) {
    breakpoints.forEach(breakpoint => {
      it(`is for width: ${width} <= ${breakpoint}`, () => {
        const ResponsiveDialog = withMobileDialog({ breakpoint })(Dialog);
        const wrapper = shallow(
          <ResponsiveDialog {...defaultProps} width={width}>
            foo
          </ResponsiveDialog>,
        );
        assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullScreen), true);
      });
    });
  }

  function isNotFullScreen(breakpoints, width) {
    breakpoints.forEach(breakpoint => {
      it(`is not for width: ${width} > ${breakpoint}`, () => {
        const ResponsiveDialog = withMobileDialog({ breakpoint })(Dialog);
        const wrapper = shallow(
          <ResponsiveDialog {...defaultProps} width={width}>
            foo
          </ResponsiveDialog>,
        );
        assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullScreen), false);
      });
    });
  }

  describe('screen width: xs', () => {
    isFullScreen(['xs', 'sm', 'md', 'lg', 'xl'], 'xs');
  });

  describe('screen width: sm (default)', () => {
    isFullScreen(['sm', 'md', 'lg', 'xl'], 'sm');
    isNotFullScreen(['xs'], 'sm');
  });

  describe('screen width: md', () => {
    isFullScreen(['md', 'lg', 'xl'], 'md');
    isNotFullScreen(['xs', 'sm'], 'md');
  });

  describe('screen width: lg', () => {
    isFullScreen(['lg', 'xl'], 'lg');
    isNotFullScreen(['xs', 'sm', 'md'], 'lg');
  });

  describe('screen width: xl', () => {
    isFullScreen(['xl'], 'xl');
    isNotFullScreen(['xs', 'sm', 'md', 'lg'], 'xl');
  });
});
2af3c82e4 [Tooltip] Rework the implementation (#12085)
57441e4b5 [examples] Update Flow Example (#10799)
3540e87f7 [CHANGELOG] Prepapre 1.0.0-beta.28
f510ba33e Clarified the usage of innerRef property of withStyles (#9765)
bc39b91bc Standard Props (#8781)
7c6fae82e [ButtonBase] Fix missing keyboard ripple (#8723)
669e94345 [typescript] Correct definition of StyledComponentProps (#8221)
fb3a42f42 [Tooltip] New component (#7909)
b28a0e606 [core] Improve styling solution (#7461)
1bdb9fd53 [Switch] New FormControlLabel component (#7388)
678fa4201 [CHANGELOG] Prepare v1.0.0-alpha.16
56d2a297d [CHANGELOG] Prepare for v1.0.0-alpha.15
b8feb4ff9 [core] Continue with the refactorization

~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui/src/styles/withStyles.d.ts; sed -n 60,400p packages/material-ui/src/styles/withStyles.js; grep -n "innerRef" -B12 -A25 packages/material-ui/src/styles/withStyles.test.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { WithTheme } from '../styles/withTheme';
import { ConsistentWith, Overwrite } from '..';
import { Theme } from './createMuiTheme';
import * as CSS from 'csstype';
import * as JSS from 'jss';

export interface CSSProperties extends CSS.Properties<number | string> {
  // Allow pseudo selectors and media queries
  [k: string]: CSS.Properties<number | string>[keyof CSS.Properties] | CSSProperties;
}

/**
 * This is basically the API of JSS. It defines a Map<string, CSS>,
 * where
 *
 * - the `keys` are the class (names) that will be created
 * - the `values` are objects that represent CSS rules (`React.CSSProperties`).
 */
export type StyleRules<ClassKey extends string = string> = Record<ClassKey, CSSProperties>;

export type StyleRulesCallback<ClassKey extends string = string> = (
  theme: Theme,
) => StyleRules<ClassKey>;

export interface StylesCreator {
  create(theme: Theme, name: string): StyleRules;
  options: { index: number };
  themingEnabled: boolean;
}

export interface WithStylesOptions<ClassKey extends string = string>
  extends JSS.CreateStyleSheetOptions<ClassKey> {
  flip?: boolean;
  withTheme?: boolean;
  name?: string;
}

export type ClassNameMap<ClassKey extends string = string> = Record<ClassKey, string>;

export type WithStyles<T extends string | StyleRules | StyleRulesCallback = string> = Partial<
  WithTheme
> & {
  classes: ClassNameMap<
    T extends string
      ? T
      : T extends StyleRulesCallback<infer K> ? K : T extends StyleRules<infer K> ? K : never
  >;
};

export interface StyledComponentProps<ClassKey extends string = string> {
  classes?: Partial<ClassNameMap<ClassKey>>;
  innerRef?: React.Ref<any> | React.RefObject<any>;
}

export default function withStyles<ClassKey extends string>(
  style: StyleRulesCallback<ClassKey> | StyleRules<ClassKey>,
  options?: WithStylesOptions<ClassKey>,
): {
  <P extends ConsistentWith<P, StyledComponentProps<ClassKey>>>(
    component: React.ComponentType<P & WithStyles<ClassKey>>,
  ): React.ComponentType<Overwrite<P, StyledComponentProps<ClassKey>>>;
};
  indexCounter += 1;
  stylesCreator.options.index = indexCounter;

  warning(
    indexCounter < 0,
    [
      'Material-UI: you might have a memory leak.',
      'The indexCounter is not supposed to grow that much.',
    ].join(' '),
  );

  class WithStyles extends React.Component {
    disableStylesGeneration = false;

    jss = null;

    sheetOptions = null;

    sheetsManager = sheetsManager;

    stylesCreatorSaved = null;

    theme = null;

    unsubscribeId = null;

    constructor(props, context) {
      super(props, context);

      this.jss = this.context[ns.jss] || jss;

      const { muiThemeProviderOptions } = this.context;
      if (muiThemeProviderOptions) {
        if (muiThemeProviderOptions.sheetsManager) {
          this.sheetsManager = muiThemeProviderOptions.sheetsManager;
        }

        this.disableStylesGeneration = muiThemeProviderOptions.disableStylesGeneration;
      }

      // Attach the stylesCreator to the instance of the component as in the context
      // of react-hot-loader the hooks can be executed in a different closure context:
      // https://github.com/gaearon/react-hot-loader/blob/master/src/patch.dev.js#L107
      this.stylesCreatorSaved = stylesCreator;
      this.sheetOptions = {
        generateClassName,
        ...this.context[ns.sheetOptions],
      };
      // We use || as the function call is lazy evaluated.
      this.theme = listenToTheme ? themeListener.initial(context) || getDefaultTheme() : noopTheme;

      this.attach(this.theme);

      this.cacheClasses = {
        // Cache for the finalized classes value.
        value: null,
        // Cache for the last used classes prop pointer.
        lastProp: null,
        // Cache for the last used rendered classes pointer.
        lastJSS: {},
      };
    }

    state = {};

    componentDidMount() {
      if (!listenToTheme) {
        return;
      }

      this.unsubscribeId = themeListener.subscribe(this.context, theme => {
        const oldTheme = this.theme;
        this.theme = theme;
        this.attach(this.theme);

        // Rerender the component so the underlying component gets the theme update.
        // By theme update we mean receiving and applying the new class names.
        this.setState({}, () => {
          this.detach(oldTheme);
        });
      });
    }

    componentDidUpdate() {
      // react-hot-loader specific logic
      if (this.stylesCreatorSaved === stylesCreator || process.env.NODE_ENV === 'production') {
        return;
      }

      this.detach(this.theme);
      this.stylesCreatorSaved = stylesCreator;
      this.attach(this.theme);
      this.forceUpdate();
    }

    componentWillUnmount() {
      this.detach(this.theme);

      if (this.unsubscribeId !== null) {
        themeListener.unsubscribe(this.context, this.unsubscribeId);
      }
    }

    getClasses() {
      // Tracks if either the rendered classes or classes prop has changed,
      // requiring the generation of a new finalized classes object.
      let generate = false;

      if (!this.disableStylesGeneration) {
        const sheetManager = this.sheetsManager.get(this.stylesCreatorSaved);
        const sheetsManagerTheme = sheetManager.get(this.theme);
        if (sheetsManagerTheme.sheet.classes !== this.cacheClasses.lastJSS) {
          this.cacheClasses.lastJSS = sheetsManagerTheme.sheet.classes;
          generate = true;
        }
      }

      if (this.props.classes !== this.cacheClasses.lastProp) {
        this.cacheClasses.lastProp = this.props.classes;
        generate = true;
      }

      if (generate) {
        this.cacheClasses.value = mergeClasses({
          baseClasses: this.cacheClasses.lastJSS,
          newClasses: this.props.classes,
          Component,
          noBase: this.disableStylesGeneration,
        });
      }

      return this.cacheClasses.value;
    }

    attach(theme) {
      if (this.disableStylesGeneration) {
        return;
      }

      const stylesCreatorSaved = this.stylesCreatorSaved;
      let sheetManager = this.sheetsManager.get(stylesCreatorSaved);

      if (!sheetManager) {
        sheetManager = new Map();
        this.sheetsManager.set(stylesCreatorSaved, sheetManager);
      }

      let sheetManagerTheme = sheetManager.get(theme);

      if (!sheetManagerTheme) {
        sheetManagerTheme = {
          refs: 0,
          sheet: null,
        };
        sheetManager.set(theme, sheetManagerTheme);
      }

      if (sheetManagerTheme.refs === 0) {
        const styles = stylesCreatorSaved.create(theme, name);
        let meta = name;

        if (process.env.NODE_ENV !== 'production' && !meta) {
          meta = getDisplayName(Component);
          warning(
            typeof meta === 'string',
            [
              'Material-UI: the component displayName is invalid. It needs to be a string.',
              `Please fix the following component: ${Component}.`,
            ].join('\n'),
          );
        }

        const sheet = this.jss.createStyleSheet(styles, {
          meta,
          classNamePrefix: meta,
          flip: typeof flip === 'boolean' ? flip : theme.direction === 'rtl',
          link: false,
          ...this.sheetOptions,
          ...stylesCreatorSaved.options,
          name,
          ...styleSheetOptions,
        });

        sheetManagerTheme.sheet = sheet;
        sheet.attach();

        const sheetsRegistry = this.context[ns.sheetsRegistry];
        if (sheetsRegistry) {
          sheetsRegistry.add(sheet);
        }
      }

      sheetManagerTheme.refs += 1;
    }

    detach(theme) {
      if (this.disableStylesGeneration) {
        return;
      }

      const stylesCreatorSaved = this.stylesCreatorSaved;
      const sheetManager = this.sheetsManager.get(stylesCreatorSaved);
      const sheetManagerTheme = sheetManager.get(theme);

      sheetManagerTheme.refs -= 1;

      if (sheetManagerTheme.refs === 0) {
        sheetManager.delete(theme);
        this.jss.removeStyleSheet(sheetManagerTheme.sheet);
        const sheetsRegistry = this.context[ns.sheetsRegistry];
        if (sheetsRegistry) {
          sheetsRegistry.remove(sheetManagerTheme.sheet);
        }
      }
    }

    render() {
      const { classes, innerRef, ...other } = this.props;

      const more = getThemeProps({ theme: this.theme, name });

      // Provide the theme to the wrapped component.
      // So we don't have to use the `withTheme()` Higher-order Component.
      if (withTheme) {
        more.theme = this.theme;
      }

      return <Component {...more} classes={this.getClasses()} ref={innerRef} {...other} />;
    }
  }

  WithStyles.propTypes = {
    /**
     * Override or extend the styles applied to the component.
     */
    classes: PropTypes.object,
    /**
     * Use that property to pass a ref callback to the decorated component.
     */
    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  };

  WithStyles.contextTypes = {
    muiThemeProviderOptions: PropTypes.object,
    ...contextTypes,
    ...(listenToTheme ? themeListener.contextTypes : {}),
  };

  if (process.env.NODE_ENV !== 'production') {
    WithStyles.displayName = wrapDisplayName(Component, 'WithStyles');
  }

  hoistNonReactStatics(WithStyles, Component);

  if (process.env.NODE_ENV !== 'production') {
    // Exposed for test purposes.
    WithStyles.Naked = Component;
    WithStyles.options = options;
  }

  return WithStyles;
};

export default withStyles;
83-      it('should warn if providing a non string', () => {
84-        const wrapper = shallow(<StyledComponent1 classes={{ root: {} }} />);
85-
86-        assert.deepEqual(wrapper.props().classes, { root: `${classes.root} [object Object]` });
87-        assert.strictEqual(consoleErrorMock.callCount(), 2);
88-        assert.match(
89-          consoleErrorMock.args()[1][0],
90-          /Material-UI: the key `root` provided to the classes property is not valid/,
91-        );
92-      });
93-    });
94-
95:    describe('prop: innerRef', () => {
96-      it('should provide a ref on the inner component', () => {
97-        const handleRef = spy();
98:        mount(<StyledComponent1 innerRef={handleRef} />);
99-        assert.strictEqual(handleRef.callCount, 1);
100-      });
101-    });
102-
103-    describe('cache', () => {
104-      it('should recycle with no classes property', () => {
105-        const wrapper = mount(<StyledComponent1 />);
106-        const classes1 = wrapper.find(Empty).props().classes;
107-        wrapper.update();
108-        const classes2 = wrapper.find(Empty).props().classes;
109-        assert.strictEqual(classes1, classes2);
110-      });
111-
112-      it('should recycle even when a classes property is provided', () => {
113-        const inputClasses = { root: 'foo' };
114-        const wrapper = mount(<StyledComponent1 classes={inputClasses} />);
115-        const classes1 = wrapper.find(Empty).props().classes;
116-        wrapper.setProps({
117-          classes: inputClasses,
118-        });
119-        const classes2 = wrapper.find(Empty).props().classes;
120-        assert.strictEqual(classes1, classes2);
121-      });
122-
123-      it('should invalidate the cache', () => {

~~~

#### 4. bash

~~~
cd /testbed; sed -n 14,200p packages/material-ui/src/styles/withTheme.test.js; grep -rn "innerRef" docs/src packages/material-ui/src/ButtonBase packages/*/src/*/*.d.ts; grep -rn "innerRef" -B6 -A6 docs/src/pages/customization/css-in-js/css-in-js.md; grep -rln "withWidth\|withTheme()\|withMobileDialog" packages/*/src docs/src pages examples test packages/material-ui/test --include=*.js --include=*.md --include=*.tsx --include=*.ts --exclude-dir=node_modules
~~~

**Result 4**

~~~
exit code 0, 0.4s
  let broadcast;

  before(() => {
    shallow = createShallow();
    mount = createMount();
    broadcast = createBroadcast();
    context = { [CHANNEL]: broadcast };
  });

  after(() => {
    mount.cleanUp();
  });

  it('should use the theme provided by the context', () => {
    const theme = { themeProperty: 'foo' };
    broadcast.setState(theme);
    const ThemedComponent = withTheme()(Empty);
    const wrapper = shallow(<ThemedComponent />, { context });

    assert.strictEqual(wrapper.props().theme, theme);
  });

  it('should rerender when the theme is updated', () => {
    const theme = { themeProperty: 'foo' };
    broadcast.setState(theme);
    const ThemedComponent = withTheme()(Empty);
    const wrapper = mount(<ThemedComponent />, { context });

    assert.strictEqual(wrapper.instance().state.theme, theme);
    const newTheme = { themeProperty: 'bar' };
    broadcast.setState(newTheme);
    assert.strictEqual(wrapper.instance().state.theme, newTheme);
  });
});
docs/src/pages/customization/css-in-js/css-in-js.md:247:- It adds an `innerRef` property so you can get a reference to the wrapped component. The usage of `innerRef` is identical to `ref`.
packages/material-ui/src/ButtonBase/ButtonBase.js:314:          <TouchRipple innerRef={this.onRippleRef} center={centerRipple} {...TouchRippleProps} />
packages/material-ui/src/styles/withStyles.d.ts:53:  innerRef?: React.Ref<any> | React.RefObject<any>;
241-Link a style sheet with a component.
242-It does not modify the component passed to it; instead, it returns a new component with a `classes` property.
243-This `classes` object contains the name of the class names injected in the DOM.
244-
245-Some implementation details that might be interesting to being aware of:
246-- It adds a `classes` property so you can override the injected class names from the outside.
247:- It adds an `innerRef` property so you can get a reference to the wrapped component. The usage of `innerRef` is identical to `ref`.
248-- It forwards *non React static* properties so this HOC is more "transparent".
249-For instance, it can be used to defined a `getInitialProps()` static method (next.js).
250-
251-#### Arguments
252-
253-1. `styles` (*Function | Object*): A function generating the styles or a styles object.
packages/material-ui-codemod/src/v1.0.0/import-path.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/expected.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/actual.js
packages/material-ui/src/Popper/Popper.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/Zoom/Zoom.js
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js
packages/material-ui/src/index.js
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js
packages/material-ui/src/Hidden/HiddenJs.js
packages/material-ui/src/styles/withStyles.js
packages/material-ui/src/styles/withTheme.test.js
packages/material-ui/src/styles/MuiThemeProvider.test.js
packages/material-ui/src/Fade/Fade.js
packages/material-ui/src/Grow/Grow.js
packages/material-ui/src/Slide/Slide.js
packages/material-ui/src/withWidth/withWidth.d.ts
packages/material-ui/src/withWidth/index.d.ts
packages/material-ui/src/withWidth/withWidth.test.js
packages/material-ui/src/withWidth/index.js
packages/material-ui/src/withWidth/withWidth.spec.tsx
packages/material-ui/src/withWidth/withWidth.js
packages/material-ui/src/withMobileDialog/index.d.ts
packages/material-ui/src/withMobileDialog/index.js
packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
packages/material-ui/src/withMobileDialog/withMobileDialog.js
packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts
docs/src/modules/components/AppSearch.js
docs/src/pages/demos/dialogs/dialogs.md
docs/src/pages/demos/dialogs/ResponsiveDialog.js
docs/src/pages/getting-started/faq/faq.md
docs/src/pages/layout/hidden/BreakpointDown.js
docs/src/pages/layout/hidden/GridIntegration.js
docs/src/pages/layout/hidden/hidden.md
docs/src/pages/layout/hidden/BreakpointOnly.js
docs/src/pages/layout/hidden/BreakpointUp.js
docs/src/pages/layout/breakpoints/breakpoints.md
docs/src/pages/layout/breakpoints/WithWidth.js
docs/src/pages/customization/themes/themes.md
docs/src/pages/customization/themes/WithTheme.js
docs/src/pages/customization/default-theme/DefaultTheme.js
examples/create-react-app-with-flow/flow-typed/npm/material-ui_v1.x.x.js
packages/material-ui/test/typescript/styles.spec.tsx
packages/material-ui/test/typescript/components.spec.tsx

~~~

#### 5. bash

~~~
cd /testbed; cat tsconfig.json packages/material-ui/tsconfig.json; ls packages packages/material-ui packages/material-ui/test packages/material-ui/test/typescript; cat packages/material-ui/src/index.d.ts | head -60; grep -n "withWidth\|withTheme\|withMobileDialog\|withStyles" -r packages/material-ui/test/typescript; for f in withWidth withMobileDialog; do git log --oneline -6 -- packages/material-ui/src/$f; done
~~~

#### 6. bash

~~~
cd /testbed; grep -n "withWidth\|withTheme" -A30 docs/src/pages/layout/breakpoints/breakpoints.md; grep -n "withTheme\|withMobileDialog" -A12 -r docs/src/pages --include=*.md
~~~

**Result 5**

~~~
exit code 0, 0.6s
{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5",
    "lib": ["es6", "dom"],
    "sourceMap": true,
    "jsx": "react",
    "moduleResolution": "node",
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "forceConsistentCasingInFileNames": true,
    "suppressImplicitAnyIndexErrors": true,
    "noEmit": true,
    "experimentalDecorators": true
  },
  "include": ["packages/material-ui/src/**/*", "packages/material-ui/test/typescript/*"]
}
/usr/bin/cat: packages/material-ui/tsconfig.json: No such file or directory
packages:
eslint-plugin-material-ui
material-ui
material-ui-codemod
material-ui-docs
material-ui-icons
material-ui-lab

packages/material-ui:
node_modules
package.json
scripts
src
test

packages/material-ui/test:
integration
typescript

packages/material-ui/test/typescript:
colors.spec.ts
components.spec.tsx
styles.spec.tsx
styling-comparison.spec.tsx
import * as React from 'react';
import { StyledComponentProps } from './styles';
export { StyledComponentProps };

/**
 * All standard components exposed by `material-ui` are `StyledComponents` with
 * certain `classes`, on which one can also set a top-level `className` and inline
 * `style`.
 */
export type StandardProps<C, ClassKey extends string, Removals extends keyof C = never> = Omit<
  C,
  'classes' | Removals
> &
  StyledComponentProps<ClassKey> & {
    className?: string;
    style?: React.CSSProperties;
  };

export type PaletteType = 'light' | 'dark';
export interface Color {
  50: string;
  100: string;
  200: string;
  300: string;
  400: string;
  500: string;
  600: string;
  700: string;
  800: string;
  900: string;
  A100: string;
  A200: string;
  A400: string;
  A700: string;
}

/**
 * Remove properties `K` from `T`.
 *
 * @internal
 */
export type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;

/**
 * `T extends ConsistentWith<T, U>` means that where `T` has overlapping properties with
 * `U`, their value types do not conflict.
 *
 * @internal
 */
export type ConsistentWith<T, U> = Pick<U, keyof T & keyof U>;

/**
 * Like `T & U`, but using the value types from `U` where their properties overlap.
 *
 * @internal
 */
export type Overwrite<T, U> = (U extends ConsistentWith<U, T> ? T : Omit<T, keyof U>) & U;

export namespace PropTypes {
  type Alignment = 'inherit' | 'left' | 'center' | 'right' | 'justify';
packages/material-ui/test/typescript/styles.spec.tsx:4:  withStyles,
packages/material-ui/test/typescript/styles.spec.tsx:8:  withTheme,
packages/material-ui/test/typescript/styles.spec.tsx:16:import { WithTheme } from '../../src/styles/withTheme';
packages/material-ui/test/typescript/styles.spec.tsx:34:const StyledExampleOne = withStyles(styles)<ComponentProps>(({ classes, text }) => (
packages/material-ui/test/typescript/styles.spec.tsx:44:const StyledExampleTwo = withStyles(styles)(Component);
packages/material-ui/test/typescript/styles.spec.tsx:61:const StyledExampleThree = withStyles(styleRule)(ComponentWithChildren);
packages/material-ui/test/typescript/styles.spec.tsx:71:const AnotherStyledSFC = withStyles({
packages/material-ui/test/typescript/styles.spec.tsx:164:// withTheme
packages/material-ui/test/typescript/styles.spec.tsx:165:const ComponentWithTheme = withTheme()(({ theme }) => <div>{theme.spacing.unit}</div>);
packages/material-ui/test/typescript/styles.spec.tsx:169:// withStyles + withTheme
packages/material-ui/test/typescript/styles.spec.tsx:172:const AllTheComposition = withTheme()(
packages/material-ui/test/typescript/styles.spec.tsx:173:  withStyles(styles)(({ theme, classes }: AllTheProps) => (
packages/material-ui/test/typescript/styles.spec.tsx:180:// Can't use withStyles effectively as a decorator in TypeScript
packages/material-ui/test/typescript/styles.spec.tsx:182://@withStyles(styles)
packages/material-ui/test/typescript/styles.spec.tsx:183:const DecoratedComponent = withStyles(styles)(
packages/material-ui/test/typescript/styles.spec.tsx:196:withStyles(theme =>
packages/material-ui/test/typescript/styles.spec.tsx:240:  const ListItemContent = withStyles(styles, { name: 'ui-ListItemContent' })<ListItemContentProps>(
packages/material-ui/test/typescript/styles.spec.tsx:255:  const ListItemContent = withStyles({ x: {}, y: {} })<FooProps>(props => <div />);
packages/material-ui/test/typescript/styles.spec.tsx:279:  const StyledComponent = withStyles(styles)(Component);
packages/material-ui/test/typescript/styles.spec.tsx:311:  const DecoratedSomeComponent = withStyles(styles)(SomeComponent);
packages/material-ui/test/typescript/styles.spec.tsx:318:  withStyles(styles, { name: 'MyComponent', index: 0 })(() => <div />);
packages/material-ui/test/typescript/styling-comparison.spec.tsx:3:import { withStyles, WithStyles, createStyles, Theme } from '../../src/styles';
packages/material-ui/test/typescript/styling-comparison.spec.tsx:20:const DecoratedSFC = withStyles(styles)(({ text, variant, color, classes }: Props) => (
packages/material-ui/test/typescript/styling-comparison.spec.tsx:26:const DecoratedClass = withStyles(styles)(
packages/material-ui/test/typescript/styling-comparison.spec.tsx:39:const DecoratedNoProps = withStyles(styles)(
packages/material-ui/test/typescript/styling-comparison.spec.tsx:63:const DecoratedUnionProps = withStyles(styles)<ArtProps>( // <-- without the type argument, we'd get a compiler error!
packages/material-ui/test/typescript/components.spec.tsx:67:  withMobileDialog,
packages/material-ui/test/typescript/components.spec.tsx:69:import { withStyles, StyleRulesCallback, WithStyles, Theme, createStyles } from '../../src/styles';
packages/material-ui/test/typescript/components.spec.tsx:735:  return withStyles(styles)(BasicTable);
packages/material-ui/test/typescript/components.spec.tsx:783:  return withStyles(styles)(BasicTabs);
packages/material-ui/test/typescript/components.spec.tsx:815:  const ResponsiveComponent = withMobileDialog({
packages/material-ui/test/typescript/components.spec.tsx:822:  const ResponsiveDialogComponent = withMobileDialog<DialogProps>()(Dialog);
470c3e5c3 [theme] Add border-radius to the theme (#11847)
66e42d782 [core] Upgrade eslint (#11957)
c44f4e50d [withWidth] Reading initialWidth from the theme (#11831)
7dc5fce44 [core] Remove parser specification to fix JSON issue (#11763)
ea0840dcc [withWidth] Second iteration on the component (#11730)
3a5dfa9de [typescript] createStyles and improved WithStyles helpers (#11609)
1dfeb7a4c [core] Upgrade dependencies (#11684)
f4be18260 [core] Flatten the import path (#11330)

~~~

**Result 6**

~~~
exit code 0, 0.3s
32:## withWidth()
33-
34-Sometimes, using CSS isn't enough.
35-You might want to change the React rendering tree based on the breakpoint value, in JavaScript.
36:We provide a `withWidth()` higher-order component for this use case.
37-
38-In the following demo, we change the rendered DOM element (*em*, <u>u</u>, ~~del~~ & span) based on the screen width.
39-
40-{{"demo": "pages/layout/breakpoints/WithWidth.js"}}
41-
42:⚠️ `withWidth()` server-side rendering support is limited.
43-
44-## API
45-
46:### `withWidth([options]) => higher-order component`
47-
48-Inject a `width` property.
49-It does not modify the component passed to it; instead, it returns a new component.
50-This `width` breakpoint property match the current screen width.
51-It can be one of the following breakpoints:
52-
53-```ts
54-type Breakpoint = 'xs' | 'sm' | 'md' | 'lg' | 'xl';
55-```
56-
57-Some implementation details that might be interesting to being aware of:
58-- It forwards *non React static* properties so this HOC is more "transparent".
59-For instance, it can be used to defined a `getInitialProps()` static method (next.js).
60-
61-#### Arguments
62-
63-1. `options` (*Object* [optional]):
64:  - `options.withTheme` (*Boolean* [optional]): Defaults to `false`. Provide the `theme` object to the component as a property.
65-  - `options.noSSR` (*Boolean* [optional]): Defaults to `false`.
66-  In order to perform the server-side rendering reconciliation, we need to render twice.
67-  A first time with nothing and a second time with the children.
68-  This double pass rendering cycle comes with a drawback. The UI might blink.
69-  You can set this flag to `true` if you are not doing server-side rendering.
70-  - `options.initialWidth` (*Breakpoint* [optional]):
71-  As `window.innerWidth` is unavailable on the server,
72-  we default to rendering an empty component during the first mount.
73-  In some situation, you might want to use an heuristic to approximate
74-  the screen width of the client browser screen width.
75-  For instance, you could be using the user-agent or the client-hints.
76-  http://caniuse.com/#search=client%20hint, we also can set the initial width
77-  globally using [`custom properties`](/customization/themes/#properties) on the theme.
78-  In order to set the initialWidth we need to pass a custom property with this shape:
79-
80-```js
81-const theme = createMuiTheme({
82-  props: {
83:    // withWidth component ⚛️
84-    MuiWithWidth: {
85-      // Initial width property
86-      initialWidth: 'lg', // Breakpoint being globally set 🌎!
87-    },
88-  },
89-});
90-```
91-  - `options.resizeInterval` (*Number* [optional]): Defaults to 166, corresponds to 10 frames at 60 Hz. Number of milliseconds to wait before responding to a screen resize event.
92-
93-#### Returns
94-
95-`higher-order component`: Should be used to wrap a component.
96-
97-#### Examples
98-
99-```jsx
100:import withWidth, { isWidthUp } from '@material-ui/core/withWidth';
101-
102-class MyComponent extends React.Component {
103-  render () {
104-    if (isWidthUp('sm', this.props.width)) {
105-      return <span />
106-    }
107-
108-    return <div />;
109-  }
110-}
111-
112:export default withWidth()(MyComponent);
113-```
114-
115-### `theme.breakpoints.up(key) => media query`
116-
117-#### Arguments
118-
119-1. `key` (*String* | *Number*): A breakpoint key (`xs`, `sm`, etc.) or a screen width number in pixels.
120-
121-#### Returns
122-
123-`media query`: A media query string ready to be used with JSS.
124-
125-#### Examples
126-
127-```js
128-const styles = theme => ({
129-  root: {
130-    backgroundColor: 'blue',
131-    // Match [md, ∞[
132-    //       [960px, ∞[
133-    [theme.breakpoints.up('md')]: {
134-      backgroundColor: 'red',
135-    },
136-  },
137-});
138-```
139-
140-### `theme.breakpoints.down(key) => media query`
141-
142-#### Arguments
docs/src/pages/demos/dialogs/dialogs.md:70:You may make a `Dialog` responsively full screen the dialog using `withMobileDialog`. By default, `withMobileDialog()(Dialog)` responsively full screens *at or below* the `sm` [screen size](/layout/basics).
docs/src/pages/demos/dialogs/dialogs.md-71-
docs/src/pages/demos/dialogs/dialogs.md-72-{{"demo": "pages/demos/dialogs/ResponsiveDialog.js"}}
docs/src/pages/demos/dialogs/dialogs.md-73-
docs/src/pages/demos/dialogs/dialogs.md-74-## Accessibility
docs/src/pages/demos/dialogs/dialogs.md-75-
docs/src/pages/demos/dialogs/dialogs.md-76-Be sure to add `aria-labelledby="id..."`, referencing the modal title, to the `Dialog`. Additionally, you may give a description of your modal dialog with the `aria-describedby="id..."` property on the `Dialog`.
docs/src/pages/demos/dialogs/dialogs.md-77-
docs/src/pages/demos/dialogs/dialogs.md-78-## Scrolling long content
docs/src/pages/demos/dialogs/dialogs.md-79-
docs/src/pages/demos/dialogs/dialogs.md-80-When dialogs become too long for the user’s viewport or device, they scroll.
docs/src/pages/demos/dialogs/dialogs.md-81-- `scroll=paper` the content of the dialog scrolls within the paper element.
docs/src/pages/demos/dialogs/dialogs.md-82-- `scroll=body` the content of the dialog scrolls within the body element.
--
docs/src/pages/getting-started/faq/faq.md:64:## How do I combine the `withStyles()` and `withTheme()` HOCs?
docs/src/pages/getting-started/faq/faq.md-65-
docs/src/pages/getting-started/faq/faq.md-66-There are a number of different options:
docs/src/pages/getting-started/faq/faq.md-67-
docs/src/pages/getting-started/faq/faq.md:68:### `withTheme` option:
docs/src/pages/getting-started/faq/faq.md-69-
docs/src/pages/getting-started/faq/faq.md-70-```js
docs/src/pages/getting-started/faq/faq.md:71:export default withStyles(styles, { withTheme: true })(Modal);
docs/src/pages/getting-started/faq/faq.md-72-```
docs/src/pages/getting-started/faq/faq.md-73-
docs/src/pages/getting-started/faq/faq.md-74-### `compose()` helper function:
docs/src/pages/getting-started/faq/faq.md-75-
docs/src/pages/getting-started/faq/faq.md-76-```js
docs/src/pages/getting-started/faq/faq.md-77-import { compose } from 'recompose';
docs/src/pages/getting-started/faq/faq.md-78-
docs/src/pages/getting-started/faq/faq.md-79-export default compose(
docs/src/pages/getting-started/faq/faq.md:80:  withTheme(),
docs/src/pages/getting-started/faq/faq.md-81-  withStyles(styles)
docs/src/pages/getting-started/faq/faq.md-82-)(Modal);
docs/src/pages/getting-started/faq/faq.md-83-```
docs/src/pages/getting-started/faq/faq.md-84-
docs/src/pages/getting-started/faq/faq.md-85-### raw function chaining:
docs/src/pages/getting-started/faq/faq.md-86-
docs/src/pages/getting-started/faq/faq.md-87-```js
docs/src/pages/getting-started/faq/faq.md:88:export default withTheme()(withStyles(styles)(Modal));
docs/src/pages/getting-started/faq/faq.md-89-```
docs/src/pages/getting-started/faq/faq.md-90-
docs/src/pages/getting-started/faq/faq.md-91-## How can I access the DOM element?
docs/src/pages/getting-started/faq/faq.md-92-
docs/src/pages/getting-started/faq/faq.md-93-Wrap the component with the [`<RootRef>`](/api/root-ref) helper.
docs/src/pages/getting-started/faq/faq.md-94-
docs/src/pages/getting-started/faq/faq.md-95-## Why are the colors I am seeing different from what I see here?
docs/src/pages/getting-started/faq/faq.md-96-
docs/src/pages/getting-started/faq/faq.md-97-The documentation site is using a custom theme. Hence, the color palette is
docs/src/pages/getting-started/faq/faq.md-98-different from the default theme that Material-UI ships. Please refer to [this
docs/src/pages/getting-started/faq/faq.md-99-page](/customization/themes) to learn about theme customization.
docs/src/pages/getting-started/faq/faq.md-100-
--
docs/src/pages/layout/breakpoints/breakpoints.md:64:  - `options.withTheme` (*Boolean* [optional]): Defaults to `false`. Provide the `theme` object to the component as a property.
docs/src/pages/layout/breakpoints/breakpoints.md-65-  - `options.noSSR` (*Boolean* [optional]): Defaults to `false`.
docs/src/pages/layout/breakpoints/breakpoints.md-66-  In order to perform the server-side rendering reconciliation, we need to render twice.
docs/src/pages/layout/breakpoints/breakpoints.md-67-  A first time with nothing and a second time with the children.
docs/src/pages/layout/breakpoints/breakpoints.md-68-  This double pass rendering cycle comes with a drawback. The UI might blink.
docs/src/pages/layout/breakpoints/breakpoints.md-69-  You can set this flag to `true` if you are not doing server-side rendering.
docs/src/pages/layout/breakpoints/breakpoints.md-70-  - `options.initialWidth` (*Breakpoint* [optional]):
docs/src/pages/layout/breakpoints/breakpoints.md-71-  As `window.innerWidth` is unavailable on the server,
docs/src/pages/layout/breakpoints/breakpoints.md-72-  we default to rendering an empty component during the first mount.
docs/src/pages/layout/breakpoints/breakpoints.md-73-  In some situation, you might want to use an heuristic to approximate
docs/src/pages/layout/breakpoints/breakpoints.md-74-  the screen width of the client browser screen width.
docs/src/pages/layout/breakpoints/breakpoints.md-75-  For instance, you could be using the user-agent or the client-hints.
docs/src/pages/layout/breakpoints/breakpoints.md-76-  http://caniuse.com/#search=client%20hint, we also can set the initial width
--
docs/src/pages/customization/themes/themes.md:352:Let's say you want to display the value of the primary color, you can use the `withTheme()` higher-order component to do so. Here is an example:
docs/src/pages/customization/themes/themes.md-353-
docs/src/pages/customization/themes/themes.md-354-{{"demo": "pages/customization/themes/WithTheme.js"}}
docs/src/pages/customization/themes/themes.md-355-
docs/src/pages/customization/themes/themes.md-356-## Nesting the theme
docs/src/pages/customization/themes/themes.md-357-
docs/src/pages/customization/themes/themes.md-358-The theming solution is very flexible, as you can nest multiple theme providers.
docs/src/pages/customization/themes/themes.md-359-This can be really useful when dealing with different area of your application that have distinct appearance from each other.
docs/src/pages/customization/themes/themes.md-360-
docs/src/pages/customization/themes/themes.md-361-{{"demo": "pages/customization/themes/Nested.js"}}
docs/src/pages/customization/themes/themes.md-362-
docs/src/pages/customization/themes/themes.md-363-#### A note on performance
docs/src/pages/customization/themes/themes.md-364-
--
docs/src/pages/customization/themes/themes.md:430:### `withTheme()(Component) => Component`
docs/src/pages/customization/themes/themes.md-431-
docs/src/pages/customization/themes/themes.md-432-Provide the `theme` object as a property of the input component.
docs/src/pages/customization/themes/themes.md-433-
docs/src/pages/customization/themes/themes.md-434-#### Arguments
docs/src/pages/customization/themes/themes.md-435-
docs/src/pages/customization/themes/themes.md-436-1. `Component`: The component that will be wrapped.
docs/src/pages/customization/themes/themes.md-437-
docs/src/pages/customization/themes/themes.md-438-#### Returns
docs/src/pages/customization/themes/themes.md-439-
docs/src/pages/customization/themes/themes.md-440-`Component`: The new component created.
docs/src/pages/customization/themes/themes.md-441-
docs/src/pages/customization/themes/themes.md-442-#### Examples
--
docs/src/pages/customization/themes/themes.md:445:import { withTheme } from '@material-ui/core/styles'
docs/src/pages/customization/themes/themes.md-446-
docs/src/pages/customization/themes/themes.md:447:export default withTheme()(MyComponent);
docs/src/pages/customization/themes/themes.md-448-```
--
docs/src/pages/customization/css-in-js/css-in-js.md:257:  - `options.withTheme` (*Boolean* [optional]): Defaults to `false`. Provide the `theme` object to the component as a property.
docs/src/pages/customization/css-in-js/css-in-js.md-258-  - `options.name` (*String* [optional]): The name of the style sheet. Useful for debugging.
docs/src/pages/customization/css-in-js/css-in-js.md-259-    If the value isn't provided, it will try to fallback to the name of the component.
docs/src/pages/customization/css-in-js/css-in-js.md-260-  - `options.flip` (*Boolean* [optional]): When set to `false`, this sheet will opt-out the `rtl` transformation. When set to `true`, the styles are inversed. When set to `null`, it follows `theme.direction`.
docs/src/pages/customization/css-in-js/css-in-js.md-261-  - The other keys are forwarded to the options argument of [jss.createStyleSheet([styles], [options])](http://cssinjs.org/js-api/#create-style-sheet).
docs/src/pages/customization/css-in-js/css-in-js.md-262-
docs/src/pages/customization/css-in-js/css-in-js.md-263-#### Returns
docs/src/pages/customization/css-in-js/css-in-js.md-264-
docs/src/pages/customization/css-in-js/css-in-js.md-265-`higher-order component`: Should be used to wrap a component.
docs/src/pages/customization/css-in-js/css-in-js.md-266-
docs/src/pages/customization/css-in-js/css-in-js.md-267-#### Examples
docs/src/pages/customization/css-in-js/css-in-js.md-268-
docs/src/pages/customization/css-in-js/css-in-js.md-269-```jsx

~~~

**Assistant**

~~~
`withWidth` is built on `withTheme`, and `withMobileDialog` on `withWidth`, so all three need the same `innerRef` rule. I'll check a few details, then write the tests first.
~~~

#### 7. bash

~~~
cd /testbed; sed -n 1,50p packages/material-ui/src/styles/withStyles.test.js; sed -n 155,180p packages/material-ui/test/typescript/styles.spec.tsx; sed -n 805,835p packages/material-ui/test/typescript/components.spec.tsx; grep '"version"' node_modules/react/package.json node_modules/react-dom/package.json node_modules/typescript/package.json; cat packages/material-ui/src/test-utils/createShallow.js; ls pages/api | grep with; grep -rn "withTheme()\|withWidth()" packages/*/src --include=*.js | grep -v test; sed -n 60,74p docs/src/pages/demos/dialogs/dialogs.md; grep -n "withWidth\|withTheme\|withMobileDialog" -B3 -A15 examples/create-react-app-with-flow/flow-typed/npm/material-ui_v1.x.x.js | head -80
~~~

**Result 7**

~~~
exit code 0, 0.8s
// @flow

import React from 'react';
import { spy } from 'sinon';
import { assert } from 'chai';
import JssProvider from 'react-jss/lib/JssProvider';
import { create, SheetsRegistry } from 'jss';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import jssPreset from './jssPreset';
import withStyles from './withStyles';
import MuiThemeProvider from './MuiThemeProvider';
import createMuiTheme from './createMuiTheme';
import createGenerateClassName from './createGenerateClassName';
import { createShallow, createMount, getClasses } from '../test-utils';

// eslint-disable-next-line react/prefer-stateless-function
class Empty extends React.Component<{}> {
  render() {
    return <div />;
  }
}

describe('withStyles', () => {
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow();
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  describe('props', () => {
    let StyledComponent1;
    let classes;

    before(() => {
      const styles = { root: { display: 'flex' } };
      StyledComponent1 = withStyles(styles, { name: 'MuiTextField' })(Empty);
      classes = getClasses(<StyledComponent1 />);
    });

    it('should provide a classes property', () => {
      const wrapper = shallow(<StyledComponent1 />);
      assert.deepEqual(wrapper.props().classes, classes, 'Should provide the classes property');
    });


function OverridesTheme() {
  return (
    <MuiThemeProvider theme={theme}>
      <Button>{'Overrides'}</Button>
    </MuiThemeProvider>
  );
}

// withTheme
const ComponentWithTheme = withTheme()(({ theme }) => <div>{theme.spacing.unit}</div>);

<ComponentWithTheme />;

// withStyles + withTheme
type AllTheProps = WithTheme & WithStyles<typeof styles>;

const AllTheComposition = withTheme()(
  withStyles(styles)(({ theme, classes }: AllTheProps) => (
    <div className={classes.root}>{theme.palette.text.primary}</div>
  )),
);

<AllTheComposition />;

// Can't use withStyles effectively as a decorator in TypeScript
    </MenuItem>
    <MenuItem value={10}>Ten</MenuItem>
    <MenuItem value={20}>Twenty</MenuItem>
    <MenuItem value={30}>Thirty</MenuItem>
  </Select>
);

const InputAdornmentTest = () => <InputAdornment position="end" onClick={() => alert('Hello')} />;

const ResponsiveComponentTest = () => {
  const ResponsiveComponent = withMobileDialog({
    breakpoint: 'sm',
  })(({ children, width, fullScreen }) => (
    <div style={{ width, position: fullScreen ? 'fixed' : 'static' }}>{children}</div>
  ));
  <ResponsiveComponent />;

  const ResponsiveDialogComponent = withMobileDialog<DialogProps>()(Dialog);
};

const TooltipComponentTest = () => (
  <div>
    <Tooltip id="tooltip-top-start" title="Add" placement="top-start">
      <Button>top-start</Button>
    </Tooltip>
    <Tooltip id="tooltip-top-start" title={<strong>Add</strong>} placement="top-start">
      <Button>top-start</Button>
    </Tooltip>
  </div>
);

node_modules/react/package.json:  "version": "16.4.1",
node_modules/react-dom/package.json:  "version": "16.4.1",
node_modules/typescript/package.json:    "version": "2.9.2",
// @flow weak

import { shallow as enzymeShallow } from 'enzyme';
import type { Element } from 'react';
import until from './until';

// Generate an enhanced shallow function.
export default function createShallow(options1: Object = {}) {
  const { shallow = enzymeShallow, dive = false, untilSelector = false, ...other1 } = options1;

  const shallowWithContext = function shallowWithContext(
    node: Element<any>,
    options2: Object = {},
  ) {
    const options = {
      ...other1,
      ...options2,
      context: {
        ...other1.context,
        ...options2.context,
      },
    };

    const wrapper = shallow(node, options);

    if (dive) {
      return wrapper.dive();
    }

    if (untilSelector) {
      return until.call(wrapper, untilSelector, options);
    }

    return wrapper;
  };

  return shallowWithContext;
}
packages/material-ui/src/Popper/Popper.js:279:export default withTheme()(Popper);
packages/material-ui/src/Zoom/Zoom.js:121:export default withTheme()(Zoom);
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js:87:export default withTheme()(TablePaginationActions);
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:458:export default withTheme()(SwipeableDrawer);
packages/material-ui/src/Hidden/HiddenJs.js:135:export default withWidth()(HiddenJs);
packages/material-ui/src/styles/withStyles.js:282:      // So we don't have to use the `withTheme()` Higher-order Component.
packages/material-ui/src/Fade/Fade.js:120:export default withTheme()(Fade);
packages/material-ui/src/Grow/Grow.js:186:export default withTheme()(Grow);
packages/material-ui/src/Slide/Slide.js:286:export default withTheme()(Slide);
packages/material-ui/src/withWidth/withWidth.js:163:  return withTheme()(WithWidth);
packages/material-ui/src/withMobileDialog/withMobileDialog.js:21:  return withWidth()(WithMobileDialog);

## Form dialogs

Form dialogs allow users to fill out form fields within a dialog.
For example, if your site prompts for potential subscribers to fill in their email address, they can fill out the email field and touch 'Submit'

{{"demo": "pages/demos/dialogs/FormDialog.js"}}

## Responsive full-screen

You may make a `Dialog` responsively full screen the dialog using `withMobileDialog`. By default, `withMobileDialog()(Dialog)` responsively full screens *at or below* the `sm` [screen size](/layout/basics).

{{"demo": "pages/demos/dialogs/ResponsiveDialog.js"}}

## Accessibility
439-    "material-ui/Dialog/DialogContentText"
440-  >;
441-  declare export var DialogTitle: $Exports<"material-ui/Dialog/DialogTitle">;
442:  declare export var withMobileDialog: $Exports<
443:    "material-ui/Dialog/withMobileDialog"
444-  >;
445-  declare export default $Exports<"material-ui/Dialog/Dialog">;
446-}
447-
448:declare module "material-ui/Dialog/withMobileDialog" {
449-  declare module.exports: any;
450-}
451-
452-declare module "material-ui/Divider/Divider" {
453-  declare module.exports: React$ComponentType<{
454-    absolute?: boolean,
455-    className?: string,
456-    classes?: Object,
457-    inset?: boolean,
458-    light?: boolean
459-  }>;
460-}
461-
462-declare module "material-ui/Divider" {
463-  declare module.exports: $Exports<"material-ui/Divider/Divider">;
--
1650-  declare module.exports: {
1651-    MuiThemeProvider: $Exports<"material-ui/styles/MuiThemeProvider">,
1652-    withStyles: $Exports<"material-ui/styles/withStyles">,
1653:    withTheme: $Exports<"material-ui/styles/withTheme">,
1654-    createMuiTheme: $Exports<"material-ui/styles/createMuiTheme">,
1655-    jssPreset: $Exports<"material-ui/styles/jssPreset">
1656-  };
1657-}
1658-
1659-declare module "material-ui/styles/MuiThemeProvider" {
1660-  declare module.exports: React$ComponentType<Object>;
1661-}
1662-
1663-declare module "material-ui/styles/shadows" {
1664-  declare module.exports: Array<any>;
1665-}
1666-
1667-declare module "material-ui/styles/spacing" {
1668-  declare module.exports: Object;
--
1685-declare module "material-ui/styles/withStyles" {
1686-  declare type Options = {
1687-    flip?: boolean,
1688:    withTheme?: boolean,
1689-    name?: string,
1690-    media?: string,
1691-    meta?: string,
1692-    index?: number,
1693-    link?: boolean,
1694-    element?: HTMLStyleElement,
1695-    generateClassName?: Function
1696-  };
1697-
1698-  declare module.exports: (
1699-    stylesOrCreator: Object,
1700-    options?: Options
1701-  ) => <
1702-    OwnProps: {},
1703-    Props: $Supertype<
--
1711-  ) => React$ComponentType<OwnProps>;
1712-}
1713-
1714:declare module "material-ui/styles/withTheme" {
1715-  declare module.exports: () => <Props: {}>(
1716-    Component: React$ComponentType<Props>
1717-  ) => React$ComponentType<Props>;
1718-}
1719-
1720-declare module "material-ui/styles/zIndex" {
1721-  declare module.exports: Object;
1722-}
1723-
1724-declare module "material-ui/svg-icons/ArrowDownward" {

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; (time npx tsc -p tsconfig.json) 2>&1 | tail -20; npx cross-env NODE_ENV=test mocha 'packages/material-ui/src/{withWidth,withMobileDialog,styles}/*.test.js' 2>&1 | tail -30",
 "timeout_s": 600
}
~~~

**Result 8**

~~~
exit code 0, 21.4s
node_modules/@types/sinon/index.d.ts(1271,74): error TS1109: Expression expected.
node_modules/@types/sinon/index.d.ts(1271,87): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1271,88): error TS1005: ';' expected.
node_modules/@types/sinon/index.d.ts(1271,89): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1271,120): error TS1005: '(' expected.
node_modules/@types/sinon/index.d.ts(1275,27): error TS1005: ';' expected.
node_modules/@types/sinon/index.d.ts(1275,35): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1275,48): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1275,56): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1276,13): error TS1109: Expression expected.
node_modules/@types/sinon/index.d.ts(1276,26): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1277,9): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1277,10): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1277,41): error TS1005: '(' expected.
node_modules/@types/sinon/index.d.ts(1278,5): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1460,1): error TS1128: Declaration or statement expected.

real	0m3.977s
user	0m4.186s
sys	0m0.770s
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․!!․․․․․․

  196 passing (1s)
  2 failing

  1) withWidth
       handle resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'
      at /testbed/node_modules/lolex/src/lolex-src.js:756:53
      at Array.forEach (<anonymous>)
      at createClock (node_modules/lolex/src/lolex-src.js:754:22)
      at Object.install (node_modules/lolex/src/lolex-src.js:808:21)
      at exports.useFakeTimers (node_modules/sinon/lib/sinon/util/fake_timers.js:26:21)
      at useFakeTimers (node_modules/sinon/lib/sinon/sandbox.js:331:46)
      at Context.<anonymous> (packages/material-ui/src/withWidth/withWidth.test.js:95:15)
      at processImmediate (node:internal/timers:466:21)

  2) withWidth
       handle resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')
      at Context.<anonymous> (packages/material-ui/src/withWidth/withWidth.test.js:99:13)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Baseline: two `handle resize` failures already exist (a lolex/Node incompatibility), and `tsc` trips over sinon's typings. Now the tests.
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.test.js",
 "old": "  describe('browser', () => {",
 "new": "  describe('prop: innerRef', () => {\n    // eslint-disable-next-line react/prefer-stateless-function\n    class MyComponent extends React.Component {\n      render() {\n        return <div />;\n      }\n    }\n    const MyComponentWithWidth = withWidth()(MyComponent);\n\n    it('should provide a ref on the inner component', () => {\n      const handleRef = spy();\n      const wrapper = mount(<MyComponentWithWidth innerRef={handleRef} />);\n      assert.strictEqual(handleRef.callCount, 1);\n      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyComponent).instance());\n      assert.strictEqual(handleRef.args[0][0] instanceof MyComponent, true);\n    });\n\n    it('should support a ref object', () => {\n      const ref = React.createRef();\n      mount(<MyComponentWithWidth innerRef={ref} />);\n      assert.strictEqual(ref.current instanceof MyComponent, true);\n    });\n\n    it('should not forward the property to the inner component', () => {\n      const wrapper = mount(<MyComponentWithWidth innerRef={() => {}} id=\"foo\" />);\n      assert.deepEqual(wrapper.find(MyComponent).props(), { id: 'foo', width: TEST_ENV_WIDTH });\n    });\n\n    it('should work with the options', () => {\n      const ref = React.createRef();\n      const Component = withWidth({ withTheme: true, noSSR: true })(MyComponent);\n      mount(<Component innerRef={ref} />);\n      assert.strictEqual(ref.current instanceof MyComponent, true);\n      assert.strictEqual(typeof ref.current.props.theme, 'object');\n    });\n  });\n\n  describe('browser', () => {"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/withWidth/withWidth.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.test.js",
 "old": "import { useFakeTimers } from 'sinon';",
 "new": "import { spy, useFakeTimers } from 'sinon';"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/withWidth/withWidth.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.test.js",
 "old": "  it('should rerender when the theme is updated', () => {",
 "new": "  describe('prop: innerRef', () => {\n    // eslint-disable-next-line react/prefer-stateless-function\n    class MyComponent extends React.Component {\n      render() {\n        return <div />;\n      }\n    }\n    const ThemedComponent = withTheme()(MyComponent);\n\n    it('should provide a ref on the inner component', () => {\n      const handleRef = spy();\n      const wrapper = mount(<ThemedComponent innerRef={handleRef} />);\n      assert.strictEqual(handleRef.callCount, 1);\n      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyComponent).instance());\n      assert.strictEqual(wrapper.find(MyComponent).props().innerRef, undefined);\n    });\n\n    it('should support a ref object', () => {\n      const ref = React.createRef();\n      mount(<ThemedComponent innerRef={ref} />);\n      assert.strictEqual(ref.current instanceof MyComponent, true);\n    });\n  });\n\n  it('should rerender when the theme is updated', () => {"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/styles/withTheme.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.test.js",
 "old": "import { assert } from 'chai';\n",
 "new": "import { assert } from 'chai';\nimport { spy } from 'sinon';\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/styles/withTheme.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.test.js",
 "old": "  describe('screen width: xs', () => {",
 "new": "  describe('prop: innerRef', () => {\n    let mount;\n\n    before(() => {\n      mount = createMount();\n    });\n\n    after(() => {\n      mount.cleanUp();\n    });\n\n    it('should provide a ref on the inner component', () => {\n      // eslint-disable-next-line react/prefer-stateless-function\n      class MyDialog extends React.Component {\n        render() {\n          return <div />;\n        }\n      }\n      const ResponsiveDialog = withMobileDialog()(MyDialog);\n      const handleRef = spy();\n      const wrapper = mount(<ResponsiveDialog innerRef={handleRef} width=\"xs\" />);\n      assert.strictEqual(handleRef.callCount, 1);\n      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyDialog).instance());\n      assert.deepEqual(wrapper.find(MyDialog).props(), { fullScreen: true, width: 'xs' });\n    });\n  });\n\n  describe('screen width: xs', () => {"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.test.js",
 "old": "import { createShallow, getClasses } from '../test-utils';",
 "new": "import { spy } from 'sinon';\nimport { createMount, createShallow, getClasses } from '../test-utils';"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.spec.tsx",
 "old": "<Decorated name=\"Bob\" />;\n",
 "new": "<Decorated name=\"Bob\" />;\n<Decorated name=\"Bob\" innerRef={instance => {}} />;\n\nconst HelloWithWidth = withWidth()((props: WithWidthProps & { name: string }) => <div />);\nconst helloRef = React.createRef<any>();\n\n<HelloWithWidth name=\"Bob\" innerRef={helloRef} />;\n<HelloWithWidth name=\"Bob\" innerRef={instance => {}} />;\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/withWidth/withWidth.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/test/typescript/styles.spec.tsx",
 "old": "<ComponentWithTheme />;\n",
 "new": "<ComponentWithTheme />;\n<ComponentWithTheme innerRef={React.createRef<any>()} />;\n<ComponentWithTheme innerRef={instance => {}} />;\n"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/test/typescript/styles.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "  <ResponsiveComponent />;\n",
 "new": "  <ResponsiveComponent />;\n  <ResponsiveComponent innerRef={React.createRef<any>()} />;\n  <ResponsiveComponent innerRef={instance => {}} />;\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx tsc -p tsconfig.json --types node,react 2>&1 | tail -30; npx cross-env NODE_ENV=test mocha 'packages/material-ui/src/{withWidth,withMobileDialog,styles}/*.test.js' 2>&1 | grep -A200 passing | grep -v \"    at \"",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 32.7s
packages/material-ui/src/withWidth/withWidth.spec.tsx(45,28): error TS2339: Property 'innerRef' does not exist on type 'IntrinsicAttributes & IntrinsicClassAttributes<Component<Overwrite<{ name: string; }, Partial<Wit...'.
packages/material-ui/src/withWidth/withWidth.spec.tsx(46,28): error TS2339: Property 'innerRef' does not exist on type 'IntrinsicAttributes & IntrinsicClassAttributes<Component<Overwrite<{ name: string; }, Partial<Wit...'.
packages/material-ui/src/withWidth/withWidth.spec.tsx(46,38): error TS7006: Parameter 'instance' implicitly has an 'any' type.
packages/material-ui/test/typescript/components.spec.tsx(821,4): error TS2559: Type '{ innerRef: RefObject<any>; }' has no properties in common with type 'IntrinsicAttributes & Partial<WithWidthProps> & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx(822,4): error TS2559: Type '{ innerRef: (instance: any) => void; }' has no properties in common with type 'IntrinsicAttributes & Partial<WithWidthProps> & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx(822,34): error TS7006: Parameter 'instance' implicitly has an 'any' type.
packages/material-ui/test/typescript/styles.spec.tsx(168,21): error TS2339: Property 'innerRef' does not exist on type 'IntrinsicAttributes & IntrinsicClassAttributes<Component<{}, ComponentState, any>> & Readonly<{ c...'.
packages/material-ui/test/typescript/styles.spec.tsx(169,21): error TS2339: Property 'innerRef' does not exist on type 'IntrinsicAttributes & IntrinsicClassAttributes<Component<{}, ComponentState, any>> & Readonly<{ c...'.
packages/material-ui/test/typescript/styles.spec.tsx(169,31): error TS7006: Parameter 'instance' implicitly has an 'any' type.
  196 passing (3s)
  9 failing

  1) withTheme
       prop: innerRef
         should provide a ref on the inner component:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1


  2) withTheme
       prop: innerRef
         should support a ref object:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  3) withMobileDialog
       prop: innerRef
         should provide a ref on the inner component:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1


  4) withWidth
       prop: innerRef
         should provide a ref on the inner component:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1


  5) withWidth
       prop: innerRef
         should support a ref object:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  6) withWidth
       prop: innerRef
         should not forward the property to the inner component:

      AssertionError: expected { Object (width, innerRef, ...) } to deeply equal { id: 'foo', width: 'md' }
      + expected - actual

       {
         "id": "foo"
      -  "innerRef": [Function]
         "width": "md"
       }


  7) withWidth
       prop: innerRef
         should work with the options:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  8) withWidth
       handle resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  9) withWidth
       handle resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')




~~~

**Solver note**

~~~
All the new tests fail because innerRef isn't supported yet, so I'm making each HOC pass it along as ref, and letting outer wrappers forward it to the wrapped component.


~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.js",
 "old": "// Provide the theme object as a property to the input component.\nconst withTheme = () => Component => {\n  class",
 "new": "// Provide the theme object as a property to the input component.\nconst withTheme = (options = {}) => Component => {\n  const {\n    // Private. Leave `innerRef` in the properties, for the higher-order components\n    // built on top of this one that attach the ref to their own inner component.\n    forwardInnerRef = false,\n  } = options;\n\n  class"
}
~~~

**Result 19**

~~~
Edited packages/material-ui/src/styles/withTheme.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.js",
 "old": "      return <Component theme={this.state.theme} {...this.props} />;\n    }\n  }\n",
 "new": "      if (forwardInnerRef) {\n        return <Component theme={this.state.theme} {...this.props} />;\n      }\n\n      const { innerRef, ...other } = this.props;\n\n      return <Component theme={this.state.theme} ref={innerRef} {...other} />;\n    }\n  }\n\n  WithTheme.propTypes = {\n    /**\n     * Use that property to pass a ref callback to the decorated component.\n     */\n    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),\n  };\n"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/styles/withTheme.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.js",
 "old": "import React from 'react';\n",
 "new": "import React from 'react';\nimport PropTypes from 'prop-types';\n"
}
~~~

**Result 21**

~~~
Edited packages/material-ui/src/styles/withTheme.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.js",
 "old": "    resizeInterval = 166, // Corresponds to 10 frames at 60 Hz.\n  } = options;",
 "new": "    resizeInterval = 166, // Corresponds to 10 frames at 60 Hz.\n    // Private. Leave `innerRef` in the properties, for the higher-order components\n    // built on top of this one that attach the ref to their own inner component.\n    forwardInnerRef = false,\n  } = options;"
}
~~~

**Result 22**

~~~
Edited packages/material-ui/src/withWidth/withWidth.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.js",
 "old": "      const { initialWidth, theme, width, ...other } = this.props;",
 "new": "      const { initialWidth, innerRef, theme, width, ...other } = this.props;"
}
~~~

**Result 23**

~~~
Edited packages/material-ui/src/withWidth/withWidth.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.js",
 "old": "        more.theme = theme;\n      }\n",
 "new": "        more.theme = theme;\n      }\n\n      if (forwardInnerRef) {\n        more.innerRef = innerRef;\n      } else {\n        more.ref = innerRef;\n      }\n"
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/withWidth/withWidth.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.js",
 "old": "    initialWidth: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),\n",
 "new": "    initialWidth: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),\n    /**\n     * Use that property to pass a ref callback to the decorated component.\n     */\n    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),\n"
}
~~~

**Result 25**

~~~
Edited packages/material-ui/src/withWidth/withWidth.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.js",
 "old": "  return withTheme()(WithWidth);",
 "new": "  return withTheme({ forwardInnerRef: true })(WithWidth);"
}
~~~

**Result 26**

~~~
Edited packages/material-ui/src/withWidth/withWidth.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.js",
 "old": "    return <Component fullScreen={isWidthDown(breakpoint, props.width)} {...props} />;\n  }\n\n  WithMobileDialog.propTypes = {\n",
 "new": "    const { innerRef, ...other } = props;\n\n    return (\n      <Component fullScreen={isWidthDown(breakpoint, props.width)} ref={innerRef} {...other} />\n    );\n  }\n\n  WithMobileDialog.propTypes = {\n    /**\n     * Use that property to pass a ref callback to the decorated component.\n     */\n    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),\n"
}
~~~

**Result 27**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.js",
 "old": "  return withWidth()(WithMobileDialog);",
 "new": "  return withWidth({ forwardInnerRef: true })(WithMobileDialog);"
}
~~~

**Result 28**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.d.ts",
 "old": "declare const withTheme: () => <P extends ConsistentWith<P, WithTheme>>(\n  component: React.ComponentType<P & WithTheme>,\n) => React.ComponentClass<P>;",
 "new": "/**\n * The property added by the higher-order components to access the decorated component.\n *\n * @internal\n */\nexport interface InnerRefProps {\n  innerRef?: React.Ref<any> | React.RefObject<any>;\n}\n\ndeclare const withTheme: () => <P extends ConsistentWith<P, WithTheme>>(\n  component: React.ComponentType<P & WithTheme>,\n) => React.ComponentClass<Overwrite<P, InnerRefProps>>;"
}
~~~

**Result 29**

~~~
Edited packages/material-ui/src/styles/withTheme.d.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "packages/material-ui/src/styles/withTheme.d.ts",
 "old": "import { ConsistentWith } from '..';",
 "new": "import { ConsistentWith, Overwrite } from '..';"
}
~~~

**Result 30**

~~~
Edited packages/material-ui/src/styles/withTheme.d.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.d.ts",
 "old": ") => React.ComponentClass<Overwrite<P, Partial<WithWidthProps>>>;",
 "new": ") => React.ComponentClass<Overwrite<P, Partial<WithWidthProps> & InnerRefProps>>;"
}
~~~

**Result 31**

~~~
Edited packages/material-ui/src/withWidth/withWidth.d.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.d.ts",
 "old": "import { ConsistentWith, Overwrite } from '..';",
 "new": "import { InnerRefProps } from '../styles/withTheme';\nimport { ConsistentWith, Overwrite } from '..';"
}
~~~

**Result 32**

~~~
Edited packages/material-ui/src/withWidth/withWidth.d.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts",
 "old": ") => React.ComponentType<P & Partial<WithWidthProps>>;",
 "new": ") => React.ComponentType<P & Partial<WithWidthProps> & InnerRefProps>;"
}
~~~

**Result 33**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts",
 "old": "import { WithWidthProps } from '../withWidth';",
 "new": "import { InnerRefProps } from '../styles/withTheme';\nimport { WithWidthProps } from '../withWidth';"
}
~~~

**Result 34**

~~~
Edited packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "docs/src/pages/layout/breakpoints/breakpoints.md",
 "old": "- It forwards *non React static* properties so this HOC is more \"transparent\".",
 "new": "- It adds an `innerRef` property so you can get a reference to the wrapped component. The usage of `innerRef` is identical to `ref`.\n- It forwards *non React static* properties so this HOC is more \"transparent\"."
}
~~~

**Result 35**

~~~
Edited docs/src/pages/layout/breakpoints/breakpoints.md (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "docs/src/pages/customization/themes/themes.md",
 "old": "Provide the `theme` object as a property of the input component.\n",
 "new": "Provide the `theme` object as a property of the input component.\n\nSome implementation details that might be interesting to being aware of:\n- It adds an `innerRef` property so you can get a reference to the wrapped component. The usage of `innerRef` is identical to `ref`.\n- It forwards *non React static* properties so this HOC is more \"transparent\".\nFor instance, it can be used to defined a `getInitialProps()` static method (next.js).\n"
}
~~~

**Result 36**

~~~
Edited docs/src/pages/customization/themes/themes.md (1 replacement(s)).
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed; npx tsc -p tsconfig.json --types node,react 2>&1 | tail -30; npx cross-env NODE_ENV=test mocha 'packages/material-ui/test/**/*.test.js' 'packages/material-ui/src/{,**/}*.test.js' 'docs/src/**/*.test.js' 2>&1 | grep -A200 passing | grep -v \"    at \"; F=$(git diff --name-only | grep -E '\\.(js|ts|tsx)$'); npx eslint $(echo \"$F\" | grep js$); npx prettier -l $F; git status --short",
 "timeout_s": 900
}
~~~

**Result 37**

~~~
exit code 0, 99.0s
  1540 passing (19s)
  40 failing

  1) <ButtonBase />
       mounted tab press listener
         "before each" hook for "should detect the keyboard":
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  2) <ButtonBase />
       mounted tab press listener
         "after each" hook for "should detect the keyboard":
     TypeError: Cannot read properties of undefined (reading 'restore')

  3) <ButtonBase />
       handleFocus()
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  4) <ButtonBase />
       handleFocus()
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  5) <Ripple />
       pulsating and stopping
         "before each" hook for "handleExit should trigger a timer":
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  6) <Ripple />
       pulsating and stopping
         "after each" hook for "handleExit should trigger a timer":
     TypeError: Cannot read properties of undefined (reading 'restore')

  7) <TouchRipple />
       mobile
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  8) <TouchRipple />
       mobile
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  9) <Collapse />
       handleRequestTimeout()
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  10) <Collapse />
       handleRequestTimeout()
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  11) <GridListTile />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  12) <GridListTile />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  13) <Grow />
       addEndListener()
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  14) <Grow />
       addEndListener()
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  15) <Textarea />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  16) <Textarea />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  17) <Popover />
       on window resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  18) <Popover />
       on window resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  19) <Slide />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  20) <Slide />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')
(node:916) [ESLINT_LEGACY_OBJECT_REST_SPREAD] DeprecationWarning: The 'parserOptions.ecmaFeatures.experimentalObjectRestSpread' option is deprecated. Use 'parserOptions.ecmaVersion' instead. (found in "node_modules/eslint-config-airbnb-base/index.js")
(Use `node --trace-deprecation ...` to show where the warning was created)
 M docs/src/pages/customization/themes/themes.md
 M docs/src/pages/layout/breakpoints/breakpoints.md
 M package.json
 M packages/material-ui/src/styles/withTheme.d.ts
 M packages/material-ui/src/styles/withTheme.js
 M packages/material-ui/src/styles/withTheme.test.js
 M packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts
 M packages/material-ui/src/withMobileDialog/withMobileDialog.js
 M packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
 M packages/material-ui/src/withWidth/withWidth.d.ts
 M packages/material-ui/src/withWidth/withWidth.js
 M packages/material-ui/src/withWidth/withWidth.spec.tsx
 M packages/material-ui/src/withWidth/withWidth.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M packages/material-ui/test/typescript/styles.spec.tsx
 M yarn.lock
?? custom-reporter.js

~~~

**Solver note**

~~~
Types, lint and formatting pass. The visible failures all stem from the fake-timer issue, so I'm rerunning with a shim outside the repo that removes the read-only `performance` global.


~~~

#### 38. bash

~~~
{
 "command": "cd /testbed; echo 'delete globalThis.performance;' > /tmp/shim.js; NODE_ENV=test npx mocha --require /tmp/shim.js 'packages/material-ui/test/**/*.test.js' 'packages/material-ui/src/{,**/}*.test.js' 'docs/src/**/*.test.js' > /tmp/o 2>&1; grep -A80 passing /tmp/o; grep -c \"cannot be given refs\" /tmp/o; git diff packages/material-ui/src/*/with*.js packages/material-ui/src/*/*.d.ts | grep '^[+-]'",
 "timeout_s": 900
}
~~~

**Result 38**

~~~
exit code 0, 38.4s
  1593 passing (21s)

0
--- a/packages/material-ui/src/styles/withTheme.d.ts
+++ b/packages/material-ui/src/styles/withTheme.d.ts
-import { ConsistentWith } from '..';
+import { ConsistentWith, Overwrite } from '..';
+/**
+ * The property added by the higher-order components to access the decorated component.
+ *
+ * @internal
+ */
+export interface InnerRefProps {
+  innerRef?: React.Ref<any> | React.RefObject<any>;
+}
+
-) => React.ComponentClass<P>;
+) => React.ComponentClass<Overwrite<P, InnerRefProps>>;
--- a/packages/material-ui/src/styles/withTheme.js
+++ b/packages/material-ui/src/styles/withTheme.js
+import PropTypes from 'prop-types';
-const withTheme = () => Component => {
+const withTheme = (options = {}) => Component => {
+  const {
+    // Private. Leave `innerRef` in the properties, for the higher-order components
+    // built on top of this one that attach the ref to their own inner component.
+    forwardInnerRef = false,
+  } = options;
+
-      return <Component theme={this.state.theme} {...this.props} />;
+      if (forwardInnerRef) {
+        return <Component theme={this.state.theme} {...this.props} />;
+      }
+
+      const { innerRef, ...other } = this.props;
+
+      return <Component theme={this.state.theme} ref={innerRef} {...other} />;
+  WithTheme.propTypes = {
+    /**
+     * Use that property to pass a ref callback to the decorated component.
+     */
+    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
+  };
+
--- a/packages/material-ui/src/styles/withTheme.test.js
+++ b/packages/material-ui/src/styles/withTheme.test.js
+import { spy } from 'sinon';
+  describe('prop: innerRef', () => {
+    // eslint-disable-next-line react/prefer-stateless-function
+    class MyComponent extends React.Component {
+      render() {
+        return <div />;
+      }
+    }
+    const ThemedComponent = withTheme()(MyComponent);
+
+    it('should provide a ref on the inner component', () => {
+      const handleRef = spy();
+      const wrapper = mount(<ThemedComponent innerRef={handleRef} />);
+      assert.strictEqual(handleRef.callCount, 1);
+      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyComponent).instance());
+      assert.strictEqual(wrapper.find(MyComponent).props().innerRef, undefined);
+    });
+
+    it('should support a ref object', () => {
+      const ref = React.createRef();
+      mount(<ThemedComponent innerRef={ref} />);
+      assert.strictEqual(ref.current instanceof MyComponent, true);
+    });
+  });
+
--- a/packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts
+++ b/packages/material-ui/src/withMobileDialog/withMobileDialog.d.ts
+import { InnerRefProps } from '../styles/withTheme';
-) => React.ComponentType<P & Partial<WithWidthProps>>;
+) => React.ComponentType<P & Partial<WithWidthProps> & InnerRefProps>;
--- a/packages/material-ui/src/withMobileDialog/withMobileDialog.js
+++ b/packages/material-ui/src/withMobileDialog/withMobileDialog.js
-    return <Component fullScreen={isWidthDown(breakpoint, props.width)} {...props} />;
+    const { innerRef, ...other } = props;
+
+    return (
+      <Component fullScreen={isWidthDown(breakpoint, props.width)} ref={innerRef} {...other} />
+    );
+    /**
+     * Use that property to pass a ref callback to the decorated component.
+     */
+    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
-  return withWidth()(WithMobileDialog);
+  return withWidth({ forwardInnerRef: true })(WithMobileDialog);
--- a/packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
+++ b/packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
-import { createShallow, getClasses } from '../test-utils';
+import { spy } from 'sinon';
+import { createMount, createShallow, getClasses } from '../test-utils';
+  describe('prop: innerRef', () => {
+    let mount;
+
+    before(() => {
+      mount = createMount();
+    });
+
+    after(() => {
+      mount.cleanUp();
+    });
+
+    it('should provide a ref on the inner component', () => {
+      // eslint-disable-next-line react/prefer-stateless-function
+      class MyDialog extends React.Component {
+        render() {
+          return <div />;
+        }
+      }
+      const ResponsiveDialog = withMobileDialog()(MyDialog);
+      const handleRef = spy();
+      const wrapper = mount(<ResponsiveDialog innerRef={handleRef} width="xs" />);
+      assert.strictEqual(handleRef.callCount, 1);
+      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyDialog).instance());
+      assert.deepEqual(wrapper.find(MyDialog).props(), { fullScreen: true, width: 'xs' });
+    });
+  });
+
--- a/packages/material-ui/src/withWidth/withWidth.d.ts
+++ b/packages/material-ui/src/withWidth/withWidth.d.ts
+import { InnerRefProps } from '../styles/withTheme';
-) => React.ComponentClass<Overwrite<P, Partial<WithWidthProps>>>;
+) => React.ComponentClass<Overwrite<P, Partial<WithWidthProps> & InnerRefProps>>;
--- a/packages/material-ui/src/withWidth/withWidth.js
+++ b/packages/material-ui/src/withWidth/withWidth.js
+    // Private. Leave `innerRef` in the properties, for the higher-order components
+    // built on top of this one that attach the ref to their own inner component.
+    forwardInnerRef = false,
-      const { initialWidth, theme, width, ...other } = this.props;
+      const { initialWidth, innerRef, theme, width, ...other } = this.props;
+      if (forwardInnerRef) {
+        more.innerRef = innerRef;
+      } else {
+        more.ref = innerRef;
+      }
+
+    /**
+     * Use that property to pass a ref callback to the decorated component.
+     */
+    innerRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
-  return withTheme()(WithWidth);
+  return withTheme({ forwardInnerRef: true })(WithWidth);
--- a/packages/material-ui/src/withWidth/withWidth.test.js
+++ b/packages/material-ui/src/withWidth/withWidth.test.js
-import { useFakeTimers } from 'sinon';
+import { spy, useFakeTimers } from 'sinon';
+  describe('prop: innerRef', () => {
+    // eslint-disable-next-line react/prefer-stateless-function
+    class MyComponent extends React.Component {
+      render() {
+        return <div />;
+      }
+    }
+    const MyComponentWithWidth = withWidth()(MyComponent);
+
+    it('should provide a ref on the inner component', () => {
+      const handleRef = spy();
+      const wrapper = mount(<MyComponentWithWidth innerRef={handleRef} />);
+      assert.strictEqual(handleRef.callCount, 1);
+      assert.strictEqual(handleRef.args[0][0], wrapper.find(MyComponent).instance());
+      assert.strictEqual(handleRef.args[0][0] instanceof MyComponent, true);
+    });
+
+    it('should support a ref object', () => {
+      const ref = React.createRef();
+      mount(<MyComponentWithWidth innerRef={ref} />);
+      assert.strictEqual(ref.current instanceof MyComponent, true);
+    });
+
+    it('should not forward the property to the inner component', () => {
+      const wrapper = mount(<MyComponentWithWidth innerRef={() => {}} id="foo" />);
+      assert.deepEqual(wrapper.find(MyComponent).props(), { id: 'foo', width: TEST_ENV_WIDTH });
+    });
+
+    it('should work with the options', () => {
+      const ref = React.createRef();
+      const Component = withWidth({ withTheme: true, noSSR: true })(MyComponent);
+      mount(<Component innerRef={ref} />);
+      assert.strictEqual(ref.current instanceof MyComponent, true);
+      assert.strictEqual(typeof ref.current.props.theme, 'object');
+    });
+  });
+

~~~

**Assistant**

~~~
Components wrapped in `withWidth()` now accept `innerRef`, and it gives you a ref to your own component, just as `withStyles` does. Callback refs and `React.createRef()` objects both work.

**What changed**
- **Same rule for the related wrappers:** `withWidth` is built on `withTheme`, and `withMobileDialog` on `withWidth`. All three now support `innerRef`, and it always points at the component you wrapped, not at an internal layer.
- **Internal option:** the wrappers pass `innerRef` through each other using a private, undocumented `forwardInnerRef` option.
- **Types and docs:** the `.d.ts` files for all three accept `innerRef`. I also added it to the `withWidth` and `withTheme` docs.

**Testing**
- I added runtime and TypeScript tests for all three wrappers. The new runtime tests and type checks failed before the fix and pass now.
- A plain run here shows failures in tests that use fake timers, because the installed timer library doesn't work with this Node version. The two in the `withWidth` tests were there before I changed anything. With a temporary workaround kept outside the repo, all 1593 tests pass.
- Type-checking is clean when limited to the `node` and `react` typings. The plain `tsc` command already failed on sinon's typings.

**Behaviour change to know about:** with nested wrappers such as `withTheme()(withStyles(styles)(Modal))`, `innerRef` used to slip through to `Modal`. It now refers to the component directly wrapped, which is the `withStyles` one. The same applies to `withWidth` and `withMobileDialog`. This matches how `withStyles` already works, but it's worth a changelog line for anyone relying on the old behaviour.
~~~

Session completed.
