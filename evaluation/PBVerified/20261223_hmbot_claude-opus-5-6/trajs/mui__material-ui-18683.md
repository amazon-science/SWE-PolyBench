# mui__material-ui-18683

Local evaluation result: resolved.

Submitted patch SHA-256: `7845d2f1b0aab6957a39270f37d2cba20d32fe92e7557eda58d041d2075dfd66`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "useMediaQuery\|hydrationCompleted" packages docs --include=* --exclude-dir=node_modules --exclude-dir=build | head -50; ls packages/material-ui/src/useMediaQuery; cat packages/material-ui/src/useMediaQuery/*; git log --oneline -- packages/material-ui/src/useMediaQuery | head -20; grep -n '"test\|"typescript\|"lint' package.json packages/material-ui/package.json
~~~

#### 2. bash

~~~
cd /testbed; cat docs/src/pages/components/use-media-query/use-media-query.md; cat packages/material-ui/src/withWidth/withWidth.js packages/material-ui/src/withWidth/withWidth.test.js
~~~

**Result 1**

~~~
exit code 0, 1.7s
dfe2779b8 [docs] `ssrMatchMedia` required for client rending as well (#18680)
b14c7a4d4 [TablePagination] Fix responsive display issue (#18668)
b2c5e2d86 [Autocomplete] Prevent tag overflow (#18662)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/useMediaQuery/useMediaQueryTheme.d.ts
packages/material-ui/src/useMediaQuery/useMediaQuery.d.ts
packages/material-ui/src/useMediaQuery/index.d.ts
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js
packages/material-ui/src/useMediaQuery/useMediaQueryTheme.js
packages/material-ui/src/useMediaQuery/index.js
packages/material-ui/src/useMediaQuery/useMediaQuery.js
packages/material-ui/src/index.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/withWidth/withWidth.test.js
packages/material-ui/src/withWidth/withWidth.js
docs/translations/translations.json
docs/translations/translations-ru.json
docs/translations/translations-pt.json
docs/translations/translations-fr.json
docs/translations/translations-zh.json
docs/translations/translations-es.json
docs/translations/translations-ja.json
docs/translations/translations-de.json
docs/src/pages.js
docs/src/modules/components/AppSearch.js
docs/src/modules/components/ThemeContext.js
docs/src/modules/components/Demo.js
docs/src/pages/guides/responsive-ui/responsive-ui-zh.md
docs/src/pages/guides/responsive-ui/responsive-ui-fr.md
docs/src/pages/guides/responsive-ui/responsive-ui-pt.md
docs/src/pages/guides/responsive-ui/responsive-ui-de.md
docs/src/pages/guides/responsive-ui/responsive-ui.md
docs/src/pages/guides/responsive-ui/responsive-ui-es.md
docs/src/pages/guides/responsive-ui/responsive-ui-ru.md
docs/src/pages/guides/responsive-ui/responsive-ui-ja.md
docs/src/pages/components/dialogs/dialogs-fr.md
docs/src/pages/components/dialogs/ResponsiveDialog.tsx
docs/src/pages/components/dialogs/dialogs-ru.md
docs/src/pages/components/dialogs/dialogs.md
docs/src/pages/components/dialogs/dialogs-de.md
docs/src/pages/components/dialogs/dialogs-ja.md
docs/src/pages/components/dialogs/dialogs-es.md
docs/src/pages/components/dialogs/dialogs-pt.md
docs/src/pages/components/dialogs/dialogs-zh.md
docs/src/pages/components/dialogs/ResponsiveDialog.js
docs/src/pages/components/use-media-query/use-media-query-fr.md
docs/src/pages/components/use-media-query/use-media-query-ja.md
docs/src/pages/components/use-media-query/ServerSide.js
docs/src/pages/components/use-media-query/use-media-query-ru.md
docs/src/pages/components/use-media-query/use-media-query-es.md
docs/src/pages/components/use-media-query/ThemeHelper.tsx
docs/src/pages/components/use-media-query/use-media-query-zh.md
docs/src/pages/components/use-media-query/SimpleMediaQuery.js
index.d.ts
index.js
useMediaQuery.d.ts
useMediaQuery.js
useMediaQuery.test.js
useMediaQueryTheme.d.ts
useMediaQueryTheme.js
export { default } from './useMediaQuery';
export * from './useMediaQuery';
export { default } from './useMediaQuery';
export interface MuiMediaQueryListEvent {
  matches: boolean;
}

export interface MuiMediaQueryList {
  matches: boolean;
  addListener: (listener: MuiMediaQueryListListener) => void;
  removeListener: (listener: MuiMediaQueryListListener) => void;
}

export type MuiMediaQueryListListener = (event: MuiMediaQueryListEvent) => void;

export interface Options {
  defaultMatches?: boolean;
  noSsr?: boolean;
  ssrMatchMedia?: (query: string) => { matches: boolean };
}

export default function useMediaQuery<Theme = unknown>(
  query: string | ((theme: Theme) => string),
  options?: Options,
): boolean;
import React from 'react';
import { getThemeProps, useTheme } from '@material-ui/styles';

// This variable will be true once the server-side hydration is completed.
let hydrationCompleted = false;

function useMediaQuery(queryInput, options = {}) {
  const theme = useTheme();
  const props = getThemeProps({
    theme,
    name: 'MuiUseMediaQuery',
    props: {},
  });

  if (process.env.NODE_ENV !== 'production') {
    if (typeof queryInput === 'function' && theme === null) {
      console.error(
        [
          'Material-UI: the `query` argument provided is invalid.',
          'You are providing a function without a theme in the context.',
          'One of the parent elements needs to use a ThemeProvider.',
        ].join('\n'),
      );
    }
  }

  let query = typeof queryInput === 'function' ? queryInput(theme) : queryInput;
  query = query.replace(/^@media( ?)/m, '');

  // Wait for jsdom to support the match media feature.
  // All the browsers Material-UI support have this built-in.
  // This defensive check is here for simplicity.
  // Most of the time, the match media logic isn't central to people tests.
  const supportMatchMedia =
    typeof window !== 'undefined' && typeof window.matchMedia !== 'undefined';

  const { defaultMatches = false, noSsr = false, ssrMatchMedia = null } = {
    ...props,
    ...options,
  };

  const [match, setMatch] = React.useState(() => {
    if ((hydrationCompleted || noSsr) && supportMatchMedia) {
      return window.matchMedia(query).matches;
    }
    if (ssrMatchMedia) {
      return ssrMatchMedia(query).matches;
    }

    // Once the component is mounted, we rely on the
    // event listeners to return the correct matches value.
    return defaultMatches;
  });

  React.useEffect(() => {
    let active = true;
    hydrationCompleted = true;

    if (!supportMatchMedia) {
      return undefined;
    }

    const queryList = window.matchMedia(query);
    const updateMatch = () => {
      // Workaround Safari wrong implementation of matchMedia
      // TODO can we remove it?
      // https://github.com/mui-org/material-ui/pull/17315#issuecomment-528286677
      if (active) {
        setMatch(queryList.matches);
      }
    };
    updateMatch();
    queryList.addListener(updateMatch);
    return () => {
      active = false;
      queryList.removeListener(updateMatch);
    };
  }, [query, supportMatchMedia]);

  return
...[2165 characters omitted]...
 jsdom does not implement window.matchMedia
      if (window.matchMedia === undefined) {
        window.matchMedia = fakeMatchMedia;
        window.matchMedia.restore = () => {
          delete window.matchMedia;
        };
      } else {
        stub(window, 'matchMedia').callsFake(fakeMatchMedia);
      }
    });

    afterEach(() => {
      window.matchMedia.restore();
    });

    describe('option: defaultMatches', () => {
      it('should be false by default', () => {
        const ref = React.createRef();
        const text = () => ref.current.textContent;
        const Test = () => {
          const matches = useMediaQuery('(min-width:2000px)');
          React.useEffect(() => values(matches));
          return <span ref={ref}>{`${matches}`}</span>;
        };

        render(<Test />);
        expect(text()).to.equal('false');
        expect(values.callCount).to.equal(1);
      });

      it('should take the option into account', () => {
        const ref = React.createRef();
        const text = () => ref.current.textContent;
        const Test = () => {
          const matches = useMediaQuery('(min-width:2000px)', {
            defaultMatches: true,
          });
          React.useEffect(() => values(matches));
          return <span ref={ref}>{`${matches}`}</span>;
        };

        render(<Test />);
        expect(text()).to.equal('false');
        expect(values.callCount).to.equal(2);
      });
    });

    describe('option: noSsr', () => {
      it('should render once if the default value match the expectation', () => {
        const ref = React.createRef();
        const text = () => ref.current.textContent;
        const Test = () => {
          const matches = useMediaQuery('(min-width:2000px)', {
            defaultMatches: false,
          });
          React.useEffect(() => values(matches));
          return <span ref={ref}>{`${matches}`}</span>;
        };

        render(<Test />);
        expect(text()).to.equal('false');
        expect(values.callCount).to.equal(1);
      });

      it('should render twice if the default value does not match the expectation', () => {
        const ref = React.createRef();
        const text = () => ref.current.textContent;
        const Test = () => {
          const matches = useMediaQuery('(min-width:2000px)', {
            defaultMatches: true,
          });
          React.useEffect(() => values(matches));
          return <span ref={ref}>{`${matches}`}</span>;
        };

        render(<Test />);
        expect(text()).to.equal('false');
        expect(values.callCount).to.equal(2);
      });

      it('should render once if the default value does not match the expectation', () => {
        const ref = React.createRef();
        const text = () => ref.current.textContent;
        const Test = () => {
          const matches = useMediaQuery('(min-width:2000px)', {
            defaultMatches: true,
            noSsr: true,
          });
          React.useEffect(() => values(matches));
          return <span ref={ref}>{`${matches}`}</span>;
        };

        render(<Test />);
        expect(text()).to.equal('false');
        expect(values.callCount).to.equal(1);
      });
    });

    it('should try to reconcile only the first time', () => {
      const ref = React.createRef();
      const text = () => ref.current.textContent;
      const Test = () => {
        const matches = useMediaQuery('(min-width:2000px)', {
          defaultMatches: true,
        });
        React.useEffect(() => values(matches));
        return <span ref={ref}>{`${matches}`}</span>;
      };

      const { unmount } = render(<Test />);
      expect(text()).to.equal('false');
      expect(values.callCount).to.equal(2);

      unmount();

      render(<Test />);
      expect(text()).to.equal('false');
      expect(values.callCount).to.equal(3);
    });

    it('should be able to change the query dynamically', () => {
      const ref = React.createRef();
      const text = () => ref.current.textContent;
      const Test = props => {
        const matches = useMediaQuery(props.query, {
          defaultMatches: true,
        });
        React.useEffect(() => values(matches));
        return <span ref={ref}>{`${matches}`}</span>;
      };
      Test.propTypes = {
        query: PropTypes.string.isRequired,
      };

      const { setProps } = render(<Test query="(min-width:2000px)" />);
      expect(text()).to.equal('false');
      expect(values.callCount).to.equal(2);
      setProps({ query: '(min-width:100px)' });
      expect(text()).to.equal('true');
      expect(values.callCount).to.equal(4);
    });

    it('should observe the media query', () => {
      const ref = React.createRef();
      const text = () => ref.current.textContent;
      const Test = props => {
        const matches = useMediaQuery(props.query);
        React.useEffect(() => values(matches));
        return <span ref={ref}>{`${matches}`}</span>;
      };
      Test.propTypes = {
        query: PropTypes.string.isRequired,
      };

      render(<Test query="(min-width:2000px)" />);
      expect(values.callCount).to.equal(1);
      expect(text()).to.equal('false');

      act(() => {
        matchMediaInstances[0].instance.matches = true;
        matchMediaInstances[0].listeners[0]();
      });
      expect(text()).to.equal('true');
      expect(values.callCount).to.equal(2);
    });
  });

  describe('server-side', () => {
    let serverRender;

    before(() => {
      serverRender = createRender();
    });

    it('should use the ssr match media ponyfill', () => {
      const ref = React.createRef();
      function MyComponent() {
        const matches = useMediaQuery('(min-width:2000px)');
        values(matches);
        return <span ref={ref}>{`${matches}`}</span>;
      }

      const Test = () => {
        const ssrMatchMedia = query => ({
          matches: mediaQuery.match(query, {
            width: 3000,
          }),
        });

        return (
          <ThemeProvider theme={{ props: { MuiUseMediaQuery: { ssrMatchMedia } } }}>
            <MyComponent />
          </ThemeProvider>
        );
      };

      const markup = serverRender(<Test />);
      expect(markup.text()).to.equal('true');
      expect(values.callCount).to.equal(1);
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

    it('warns on invalid `query` argument', () => {
      function MyComponent() {
        useMediaQuery(() => '(min-width:2000px)');
        return null;
      }

      render(<MyComponent />);
      expect(consoleErrorMock.args()[0][0]).to.include('the `query` argument provided is invalid');
    });
  });
});
import useMediaQuery from './useMediaQuery';

export default useMediaQuery;
import useMediaQuery from './useMediaQuery';

// TODO to deprecate in v4.x and remove in v5
function useMediaQueryTheme(...args) {
  return useMediaQuery(...args);
}

export default useMediaQueryTheme;
aa1705c9d [useMediaQuery] Fix ssrMatchMedia requiring listener mixin (#18501)
373ecdd7e [test] Fix tests failing on subsequent runs in watchmode (#18076)
274aeb8cf [test] Isolate each test case using testing-library (#17394)
2b1bad30e [core] Replace warning with manual console.error (#17404)
93e9ab602 [useMediaQuery] Workaround Safari wrong implementation of matchMedia (#17315)
42a2bf354 Batch small changes (#16883)
02c62f625 [useMediaQuery] Accept function as argument & more (#16343)
73d78149e [useMediaQuery] Defensive logic against matchMedia not available (#16196)
942fbf244 [withWidth] Migrate to hooks (#15678)
701a61dab [core] Add `strict` option to createMount (#15317)
e7cae4a10 [test] Update enzyme (#14987)
4fa33add4 [useMediaQuery] Remove unstable prefix (#14593)
ac57a7c37 [core] Add eslint-plugin-react-hooks (#14629)
138aef16f [useMediaQuery] Fix typings for options object (#14339)
941fcbebf [TextField] Fix to expose helperText for accessibility (#14266)
715ff8071 [useMediaQuery] Synchronize typescript definition with js one (#14214)
1621c8a19 [core] Fix running docs:api on Windows and other minor spelling mistakes (#13989)
87e75a087 [layout] Add new useMediaQuery hook (#13867)
package.json:26:    "lint": "eslint . --cache --report-unused-disable-directives",
package.json:27:    "lint:ci": "eslint . --report-unused-disable-directives",
package.json:28:    "lint:fix": "eslint . --cache --fix",
package.json:34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:39:    "test:umd": "node packages/material-ui/test/umd/run.js",
package.json:40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
package.json:41:    "test:watch": "yarn test:unit --watch",
package.json:42:    "typescript": "lerna run typescript --parallel"
package.json:137:    "typescript": "3.2.4",
package.json:138:    "typescript-to-proptypes": "^1.4.0",
packages/material-ui/package.json:36:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui/package.json:37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"

~~~

**Result 2**

~~~
exit code 0, 0.3s
---
title: Media queries in React for responsive design
---

# useMediaQuery

<p class="description">This is a CSS media query hook for React. It listens for matches to a CSS media query. It allows the rendering of components based on whether the query matches or not.</p>

Some of the key features:

- ⚛️ It has an idiomatic React API.
- 🚀 It's performant, it observes the document to detect when its media queries change, instead of polling the values periodically.
- 📦 [1 kB gzipped](/size-snapshot).
- 🤖 It supports server-side rendering.

## Simple media query

You should provide a media query to the first argument of the hook.
The media query string can be any valid CSS media query, e.g. [`'(prefers-color-scheme: dark)'`](/customization/palette/#user-preference).

{{"demo": "pages/components/use-media-query/SimpleMediaQuery.js", "defaultCodeOpen": true}}

⚠️ You can't use `'print'` per browsers limitation, e.g. [Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=774398).

## Using Material-UI's breakpoint helpers

You can use Material-UI's [breakpoint helpers](/customization/breakpoints/) as follows:

```jsx
import { useTheme } from '@material-ui/core/styles';
import useMediaQuery from '@material-ui/core/useMediaQuery';

function MyComponent() {
  const theme = useTheme();
  const matches = useMediaQuery(theme.breakpoints.up('sm'));

  return <span>{`theme.breakpoints.up('sm') matches: ${matches}`}</span>;
}
```

{{"demo": "pages/components/use-media-query/ThemeHelper.js", "defaultCodeOpen": false}}

Alternatively, you can use a callback function, accepting the theme as a first argument:

```jsx
import useMediaQuery from '@material-ui/core/useMediaQuery';

function MyComponent() {
  const matches = useMediaQuery(theme => theme.breakpoints.up('sm'));

  return <span>{`theme.breakpoints.up('sm') matches: ${matches}`}</span>;
}
```

⚠️ There is **no default** theme support, you have to inject it in a parent theme provider.

## Using JavaScript syntax

You can use [json2mq](https://github.com/akiran/json2mq) to generate media query string from a JavaScript object.

{{"demo": "pages/components/use-media-query/JavaScriptMedia.js", "defaultCodeOpen": true}}

## Testing

You need an implementation of [matchMedia](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) in your test environment.

For instance, [jsdom doesn't support it yet](https://github.com/jsdom/jsdom/blob/master/test/web-platform-tests/to-upstream/html/browsers/the-window-object/window-properties-dont-upstream.html). You should polyfill it.
Using [css-mediaquery](https://github.com/ericf/css-mediaquery) to emulate it is recommended.

```js
import mediaQuery from 'css-mediaquery';

function createMatchMedia(width) {
  return query => ({
    matches: mediaQuery.match(query, { width }),
    addListener: () => {},
    removeListener: () => {},
  });
}

describe('MyTests', () => {
  beforeAll(() => {
    window.matchMedia = createMatchMedia(window.innerWidth);
  });
});
```

## Server-side rendering

> ⚠️ Server-side rendering and client-side media queries are fundamentally at odds.
Be aware of the tradeoff. The support can only be partial.

Try relying on client-side CSS media queries first.
For instance, you could use:

- [`<Box display>`](/system/display/#hiding-elements)
- [`themes.breakpoints.up(x)`](/customization/breakpoints/#css-media-queries)
- or [`<Hidden implementation="css">`](/components/hidden/#css)

If none of the above alternatives are an option, you can proceed reading this section of the documentation.

First, you need to guess the characteristics of the client request, from the server.
You have the choice between using:

- **User agent**. Parse the user agent string of the client to extract information. Using [ua-parser-js](https://github.com/faisalman/ua-parser-js) to parse the user agent is recommended.
- **Client hints**. Read the hints the client is sending to the server. Be aware that this feature is [not supported everywhere](https://caniuse.com/#search=client%20hint).

Finally, you need to provide an implementation of [matchMedia](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) to the `useMediaQuery` with the previously guessed characteristics.
Using [css-mediaquery](https://github.com/ericf/css-mediaquery) to emulate matchMedia is recommended.

For instance on the server-side:

```js
import ReactDOMServer from 'react-dom/server';
import parser from 'ua-parser-js';
import mediaQuery from 'css-mediaquery';
import { ThemeProvider } from '@material-ui/core/styles';

function handleRender(req, res) {
  const deviceType = parser(req.headers['user-agent']).device.type || 'desktop';
  const ssrMatchMedia = query => ({
    matches: mediaQuery.match(query, {
      // The estimated CSS width of the browser.
      width: deviceType === 'mobile' ? '0px' : '1024px',
    }),
  });

  const html = ReactDOMServer.renderToString(
    <ThemeProvider
      theme={{
        props: {
          // Change the default options of useMediaQuery
          MuiUseMediaQuery: { ssrMatchMedia },
        },
      }}
    >
      <App />
    </ThemeProvider>,
  );

  // …
}
```

{{"demo": "pages/components/use-media-query/ServerSide.js", "defaultCodeOpen": false}}

Make sure you provide the same custom match media implementation to the client-side to guarantee a hydration match.

## Migrating from `withWidth()`

The `withWidth()` higher-order component injects the screen width of the page.
You can reproduce the same behavior with a `useWidth` hook:

{{"demo": "pages/components/use-media-query/UseWidth.js"}}

## API

### `useMediaQuery(query, [options]) => matches`

#### Arguments

1. `query` (*String* | *Function*): A string representing the media query to handle or a callback function accepting the theme (in the context) that returns a string.
2. `options` (*Object* [optional]):
  - `options.defaultMatches` (*Boolean* [optional]):
  As `window.matchMedia()` is unavailable on the server,
  we return a de
...[1661 characters omitted]...
han the given breakpoint.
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

const useEnhancedEffect = typeof window === 'undefined' ? React.useEffect : React.useLayoutEffect;

const withWidth = (options = {}) => Component => {
  const {
    withTheme: withThemeOption = false,
    noSSR = false,
    initialWidth: initialWidthOption,
  } = options;

  function WithWidth(props) {
    const contextTheme = useTheme();
    const theme = props.theme || contextTheme;
    const { initialWidth, width, ...other } = getThemeProps({
      theme,
      name: 'MuiWithWidth',
      props: { ...props },
    });

    const [mountedState, setMountedState] = React.useState(false);
    useEnhancedEffect(() => {
      setMountedState(true);
    }, []);

    /**
     * innerWidth |xs      sm      md      lg      xl
     *            |-------|-------|-------|-------|------>
     * width      |  xs   |  sm   |  md   |  lg   |  xl
     */
    const keys = [...theme.breakpoints.keys].reverse();
    const widthComputed = keys.reduce((output, key) => {
      // eslint-disable-next-line react-hooks/rules-of-hooks
      const matches = useMediaQuery(theme.breakpoints.up(key));
      return !output && matches ? key : output;
    }, null);

    const more = {
      width:
        width ||
        (mountedState || noSSR ? widthComputed : undefined) ||
        initialWidth ||
        initialWidthOption,
      ...(withThemeOption ? { theme } : {}),
      ...other,
    };

    // When rendering the component on the server,
    // we have no idea about the client browser screen width.
    // In order to prevent blinks and help the reconciliation of the React tree
    // we are not rendering the child component.
    //
    // An alternative is to use the `initialWidth` property.
    if (more.width === undefined) {
      return null;
    }

    return <Component {...more} />;
  }

  WithWidth.propTypes = {
    /**
     * As `window.innerWidth` is unavailable on the server,
     * we default to rendering an empty component during the first mount.
     * You might want to use an heuristic to approximate
     * the screen width of the client browser screen width.
     *
     * For instance, you could be using the user-agent or the client-hints.
     * https://caniuse.com/#search=client%20hint
     */
    initialWidth: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),
    /**
     * @ignore
     */
    theme: PropTypes.object,
    /**
     * Bypass the width calculation logic.
     */
    width: PropTypes.oneOf(['xs', 'sm', 'md', 'lg', 'xl']),
  };

  if (process.env.NODE_ENV !== 'production') {
    WithWidth.displayName = `WithWidth(${getDisplayName(Component)})`;
  }

  hoistNonReactStatics(WithWidth, Component);

  return WithWidth;
};

export default withWidth;
import React from 'react';
import { act } from 'react-dom/test-utils';
import { assert } from 'chai';
import { stub } from 'sinon';
import { createMount, createShallow } from '@material-ui/core/test-utils';
import mediaQuery from 'css-mediaquery';
import withWidth, { isWidthDown, isWidthUp } from './withWidth';
import { testReset } from '../useMediaQuery/useMediaQuery';
import createMuiTheme from '../styles/createMuiTheme';

function createMatchMedia(width, ref) {
  return query => {
    const listeners = [];
    const instance = {
      matches: mediaQuery.match(query, {
        width,
      }),
      addListener: listener => {
        listeners.push(listener);
      },
      removeListener: listener => {
        const index = listeners.indexOf(listener);
        if (index > -1) {
          listeners.splice(index, 1);
        }
      },
    };
    ref.push({
      instance,
      listeners,
    });
    return instance;
  };
}

const Empty = () => <div />;
const EmptyWithWidth = withWidth()(Empty);

describe('withWidth', () => {
  let matchMediaInstances;
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow({ disableLifecycleMethods: true });
    mount = createMount({ strict: true });
  });

  beforeEach(() => {
    matchMediaInstances = [];
    testReset();
    const fakeMatchMedia = createMatchMedia(1200, matchMediaInstances);
    // can't stub non-existent properties with sinon
    // jsdom does not implement window.matchMedia
    if (window.matchMedia === undefined) {
      window.matchMedia = fakeMatchMedia;
      window.matchMedia.restore = () => {
        delete window.matchMedia;
      };
    } else {
      stub(window, 'matchMedia').callsFake(fakeMatchMedia);
    }
  });

  afterEach(() => {
    window.matchMedia.restore();
  });

  after(() => {
    mount.cleanUp();
  });

  describe('server-side rendering', () => {
    it('should not render the children as the width is unknown', () => {
      const wrapper = shallow(<EmptyWithWidth />);
      assert.strictEqual(wrapper.type(), null);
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
      assert.strictEqual(wrapper.find(Empty).props().width, 'md');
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

  it('should observe the media queries', () => {
    const wrapper = mount(<EmptyWithWidth />);
    assert.strictEqual(wrapper.find(Empty).props().width, 'md');
    act(() => {
      matchMediaInstances[2].instance.matches = false;
      matchMediaInstances[0].instance.matches = true;
      matchMediaInstances[0].listeners[0]();
    });
    wrapper.update();
    assert.strictEqual(wrapper.find(Empty).props().width, 'xl');
  });

  describe('prop: initialWidth', () => {
    it('should work as expected', () => {
      const element = <EmptyWithWidth initialWidth="lg" />;

      // First mount on the server
      const wrapper1 = shallow(element);
      assert.strictEqual(wrapper1.find(Empty).props().width, 'lg');

      // Second mount on the client
      const wrapper2 = mount(element);
      assert.strictEqual(wrapper2.find(Empty).props().width, 'md');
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
      assert.strictEqual(wrapper2.find(Empty).props().width, 'md');
    });
  });

  describe('theme prop: MuiWithWidth.initialWidth', () => {
    it('should use theme prop', () => {
      const theme = createMuiTheme({ props: { MuiWithWidth: { initialWidth: 'lg' } } });
      const element = <EmptyWithWidth theme={theme} />;
      // First mount on the server
      const wrapper1 = shallow(element);
      assert.strictEqual(wrapper1.find(Empty).props().width, 'lg');

      // Second mount on the client
      const wrapper2 = mount(element);
      assert.strictEqual(wrapper2.find(Empty).props().width, 'md');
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
      const wrapper = mount(<EmptyWithWidth2 />);
      assert.strictEqual(wrapper.find(Empty).props().width, 'md');
    });
  });
});

~~~

#### 3. bash

~~~
cd /testbed; grep -rn "testReset\|hydrationCompleted" packages docs test --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build; sed -n 80,130p packages/material-ui/src/useMediaQuery/useMediaQuery.js; head -60 packages/material-ui/src/useMediaQuery/useMediaQuery.test.js; sed -n '/^## API/,$p' docs/src/pages/components/use-media-query/use-media-query.md; grep -n "noSsr\|defer" -r docs/src/pages/components/no-ssr/no-ssr.md packages/material-ui/src/NoSsr/NoSsr.js; grep -rn "useMediaQuery(" docs/src packages/*/src --include=*.js --include=*.tsx | grep -v test.js
~~~

**Result 3**

~~~
exit code 0, 0.7s
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:10:import useMediaQuery, { testReset } from './useMediaQuery';
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:48:    testReset();
packages/material-ui/src/useMediaQuery/useMediaQuery.js:5:let hydrationCompleted = false;
packages/material-ui/src/useMediaQuery/useMediaQuery.js:43:    if ((hydrationCompleted || noSsr) && supportMatchMedia) {
packages/material-ui/src/useMediaQuery/useMediaQuery.js:57:    hydrationCompleted = true;
packages/material-ui/src/useMediaQuery/useMediaQuery.js:83:export function testReset() {
packages/material-ui/src/useMediaQuery/useMediaQuery.js:84:  hydrationCompleted = false;
packages/material-ui/src/Tooltip/Tooltip.test.js:10:import Tooltip, { testReset } from './Tooltip';
packages/material-ui/src/Tooltip/Tooltip.test.js:51:    testReset();
packages/material-ui/src/Tooltip/Tooltip.js:156:export function testReset() {
packages/material-ui/src/withWidth/withWidth.test.js:8:import { testReset } from '../useMediaQuery/useMediaQuery';
packages/material-ui/src/withWidth/withWidth.test.js:51:    testReset();
  return match;
}

export function testReset() {
  hydrationCompleted = false;
}

export default useMediaQuery;
import React from 'react';
import PropTypes from 'prop-types';
import { ThemeProvider } from '@material-ui/styles';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { act, createClientRender } from 'test/utils/createClientRender';
import { createRender } from '@material-ui/core/test-utils';
import mediaQuery from 'css-mediaquery';
import { expect } from 'chai';
import { spy, stub } from 'sinon';
import useMediaQuery, { testReset } from './useMediaQuery';

function createMatchMedia(width, ref) {
  const listeners = [];
  return query => {
    const instance = {
      matches: mediaQuery.match(query, {
        width,
      }),
      addListener: listener => {
        listeners.push(listener);
      },
      removeListener: listener => {
        const index = listeners.indexOf(listener);
        if (index > -1) {
          listeners.splice(index, 1);
        }
      },
    };
    ref.push({
      instance,
      listeners,
    });
    return instance;
  };
}

describe('useMediaQuery', () => {
  // Only run the test on node.
  // Waiting for https://github.com/facebook/react/issues/14050
  if (!/jsdom/.test(window.navigator.userAgent)) {
    return;
  }

  const render = createClientRender({ strict: true });
  let values;

  beforeEach(() => {
    testReset();
    values = spy();
  });

  describe('without feature', () => {
    it('should work without window.matchMedia available', () => {
      expect(typeof window.matchMedia).to.equal('undefined');
      const ref = React.createRef();
      const text = () => ref.current.textContent;
      const Test = () => {
        const matches = useMediaQuery('(min-width:100px)');
        return <span ref={ref}>{`${matches}`}</span>;
      };
## API

### `useMediaQuery(query, [options]) => matches`

#### Arguments

1. `query` (*String* | *Function*): A string representing the media query to handle or a callback function accepting the theme (in the context) that returns a string.
2. `options` (*Object* [optional]):
  - `options.defaultMatches` (*Boolean* [optional]):
  As `window.matchMedia()` is unavailable on the server,
  we return a default matches during the first mount. The default value is `false`.
  - `options.noSsr` (*Boolean* [optional]): Defaults to `false`.
  In order to perform the server-side rendering reconciliation, it needs to render twice.
  A first time with nothing and a second time with the children.
  This double pass rendering cycle comes with a drawback. It's slower.
  You can set this flag to `true` if you are **not doing server-side rendering**.
  - `options.ssrMatchMedia` (*Function* [optional]) You can provide your own implementation of *matchMedia*. This especially useful for [server-side rendering support](#server-side-rendering).

Note: You can change the default options using the [`default props`](/customization/globals/#default-props) feature of the theme with the `MuiUseMediaQuery` key.

#### Returns

`matches`: Matches is `true` if the document currently matches the media query and `false` when it does not.

#### Examples

```jsx
import React from 'react';
import useMediaQuery from '@material-ui/core/useMediaQuery';

export default function SimpleMediaQuery() {
  const matches = useMediaQuery('(min-width:600px)');

  return <span>{`(min-width:600px) matches: ${matches}`}</span>;
}
```
docs/src/pages/components/no-ssr/no-ssr.md:16:- Improve the time-to-interactive by only rendering what's important (with the `defer` property).
docs/src/pages/components/no-ssr/no-ssr.md:18:## Client side deferring
docs/src/pages/components/no-ssr/no-ssr.md:22:## Frame deferring
docs/src/pages/components/no-ssr/no-ssr.md:24:In it's core, the NoSsr component purpose is to **defer rendering**.
docs/src/pages/components/no-ssr/no-ssr.md:25:As it's illustrated in the previous demo, you can use it to defer the rendering from the server to the client.
docs/src/pages/components/no-ssr/no-ssr.md:27:But you can also use it to defer the rendering within the client itself.
docs/src/pages/components/no-ssr/no-ssr.md:28:You can **wait a screen frame** with the `defer` property to render the children.
packages/material-ui/src/NoSsr/NoSsr.js:20:  const { children, defer = false, fallback = null } = props;
packages/material-ui/src/NoSsr/NoSsr.js:24:    if (!defer) {
packages/material-ui/src/NoSsr/NoSsr.js:27:  }, [defer]);
packages/material-ui/src/NoSsr/NoSsr.js:30:    if (defer) {
packages/material-ui/src/NoSsr/NoSsr.js:33:  }, [defer]);
packages/material-ui/src/NoSsr/NoSsr.js:46:   * It will also defer the rendering of the children into a different screen frame.
packages/material-ui/src/NoSsr/NoSsr.js:48:  defer: PropTypes.bool,
docs/src/modules/components/AppSearch.js:154:  const desktop = useMediaQuery(theme.breakpoints.up('sm'));
docs/src/modules/components/ThemeContext.js:151:  const prefersDarkMode = useMediaQuery('(prefers-color-scheme: dark)');
docs/src/modules/components/Demo.js:297:  const match = useMediaQuery(theme => theme.breakpoints.up('sm'));
docs/src/pages/components/dialogs/ResponsiveDialog.tsx:14:  const fullScreen = useMediaQuery(theme.breakpoints.down('sm'));
docs/src/pages/components/dialogs/ResponsiveDialog.js:14:  const fullScreen = useMediaQuery(theme.breakpoints.down('sm'));
docs/src/pages/components/use-media-query/ServerSide.js:7:  const matches = useMediaQuery('(min-width:600px)');
docs/src/pages/components/use-media-query/ThemeHelper.tsx:7:  const matches = useMediaQuery(theme.breakpoints.up('sm'));
docs/src/pages/components/use-media-query/SimpleMediaQuery.js:5:  const matches = useMediaQuery('(min-width:600px)');
docs/src/pages/components/use-media-query/JavaScriptMedia.tsx:6:  const matches = useMediaQuery(
docs/src/pages/components/use-media-query/UseWidth.tsx:19:      const matches = useMediaQuery(theme.breakpoints.up(key));
docs/src/pages/components/use-media-query/SimpleMediaQuery.tsx:5:  const matches = useMediaQuery('(min-width:600px)');
docs/src/pages/components/use-media-query/ThemeHelper.js:7:  const matches = useMediaQuery(theme.breakpoints.up('sm'));
docs/src/pages/components/use-media-query/JavaScriptMedia.js:6:  const matches = useMediaQuery(
docs/src/pages/components/use-media-query/UseWidth.js:16:      const matches = useMediaQuery(theme.breakpoints.up(key));
docs/src/pages/components/use-media-query/ServerSide.tsx:7:  const matches = useMediaQuery('(min-width:600px)');
docs/src/pages/components/autocomplete/Virtualize.tsx:27:    const smUp = useMediaQuery(theme.breakpoints.up('sm'));
docs/src/pages/components/autocomplete/Virtualize.js:27:  const smUp = useMediaQuery(theme.breakpoints.up('sm'));
packages/material-ui/src/useMediaQuery/useMediaQueryTheme.js:5:  return useMediaQuery(...args);
packages/material-ui/src/useMediaQuery/useMediaQuery.js:7:function useMediaQuery(queryInput, options = {}) {
packages/material-ui/src/withWidth/withWidth.js:57:      const matches = useMediaQuery(theme.breakpoints.up(key));

~~~

#### 4. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/useMediaQuery/useMediaQuery.test.js packages/material-ui/src/withWidth/withWidth.test.js 2>&1 | tail -70; cat test/utils/createClientRender.js; ls packages/material-ui/src/Hidden; cat packages/material-ui/src/test-utils/createRender.js; grep -rn "hydrate" packages/*/src test --include=*.js -l; git diff package.json
~~~

**Result 4**

~~~
exit code 124 (went idle without ending and was stopped), 86.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․

  25 passing (431ms)

/* eslint-env mocha */
import React from 'react';
import PropTypes from 'prop-types';
import {
  act,
  buildQueries,
  cleanup,
  createEvent,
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
  const { baseElement, strict = false, wrapper: InnerWrapper = React.Fragment } = options;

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

  return result;
}

export function createClientRender(globalOptions = {}) {
  const { strict: globalStrict } = globalOptions;

  afterEach(() => {
    act(() => {
      cleanup();
    });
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
Hidden.d.ts
Hidden.js
Hidden.test.js
HiddenCss.d.ts
HiddenCss.js
HiddenCss.test.js
HiddenJs.d.ts
HiddenJs.js
HiddenJs.test.js
index.d.ts
index.js
import { render as enzymeRender } from 'enzyme';
import React from 'react';
import { RenderContext } from './RenderMode';

/**
 * Generate a render to string function.
 * @deprecated
 */
export default function createRender(options1 = {}) {
  const { render = enzymeRender, ...other1 } = options1;

  const renderWithContext = function renderWithContext(node, options2 = {}) {
    return render(<RenderContext>{node}</RenderContext>, {
      ...other1,
      ...options2,
    });
  };

  return renderWithContext;
}
diff --git a/package.json b/package.json
index f33926ca9..9fa089604 100644
--- a/package.json
+++ b/package.json
@@ -54,17 +54,20 @@
     "@babel/register": "^7.7.4",
     "@testing-library/dom": "^6.8.1",
     "@testing-library/react": "^9.3.2",
-    "@types/chai": "^4.2.3",
-    "@types/chai-dom": "^0.0.8",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.3",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^8.0.0",
     "@types/glob": "^7.1.1",
     "@types/jsdom": "^12.2.4",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^5.2.7",
     "@types/prettier": "^1.18.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.9.3",
-    "@types/sinon": "^7.0.13",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "argos-cli": "^0.1.2",
     "babel-core": "^7.0.0-bridge.0",
     "babel-eslint": "^10.0.3",

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The hook's "hydration is done" check relies on a module-level flag that any root's effect can flip, so I'm writing tests first: the two-root scenario, the option variants, and the existing "reconcile only the first time" case that depends on this cross-component effect.


~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.test.js",
 "old": "    it('should try to reconcile only the first time', () => {",
 "new": "    describe('hydration', () => {\n      let containers;\n\n      beforeEach(() => {\n        containers = [document.createElement('div'), document.createElement('div')];\n        consoleErrorMock.spy();\n      });\n\n      afterEach(() => {\n        containers.forEach(container => ReactDOM.unmountComponentAtNode(container));\n        consoleErrorMock.reset();\n      });\n\n      // https://github.com/mui-org/material-ui/issues/18210\n      function hydrateAfterOtherRoot(element) {\n        const [clientContainer, serverContainer] = containers;\n        serverContainer.innerHTML = ReactDOMServer.renderToString(element);\n        const serverText = serverContainer.textContent;\n\n        const ClientOnly = () => `${useMediaQuery('(min-width:100px)')}`;\n        act(() => {\n          ReactDOM.render(<ClientOnly />, clientContainer);\n        });\n        expect(clientContainer.textContent).to.equal('true');\n\n        act(() => {\n          ReactDOM.hydrate(element, serverContainer);\n        });\n        return { serverText, clientText: serverContainer.textContent };\n      }\n\n      // eslint-disable-next-line react/prop-types\n      function Test({ query = '(min-width:100px)', options }) {\n        const matches = useMediaQuery(query, options);\n        values(matches);\n        return <span className={`matches-${matches}`}>{`${matches}`}</span>;\n      }\n\n      it('should match the server markup when another root is already mounted', () => {\n        const { serverText, clientText } = hydrateAfterOtherRoot(<Test />);\n        expect(serverText).to.equal('false');\n        expect(clientText).to.equal('true');\n        // server, hydration, update\n        expect(values.args).to.deep.equal([[false], [false], [true]]);\n        expect(consoleErrorMock.callCount()).to.equal(0);\n      });\n\n      it('should hydrate with defaultMatches when another root is already mounted', () => {\n        const { serverText, clientText } = hydrateAfterOtherRoot(\n          <Test query=\"(min-width:2000px)\" options={{ defaultMatches: true }} />,\n        );\n        expect(serverText).to.equal('true');\n        expect(clientText).to.equal('false');\n        expect(consoleErrorMock.callCount()).to.equal(0);\n      });\n\n      it('should hydrate with ssrMatchMedia when another root is already mounted', () => {\n        const ssrMatchMedia = query => ({ matches: mediaQuery.match(query, { width: 3000 }) });\n        const { serverText, clientText } = hydrateAfterOtherRoot(\n          <Test query=\"(min-width:2000px)\" options={{ ssrMatchMedia }} />,\n        );\n        expect(serverText).to.equal('true');\n        expect(clientText).to.equal('false');\n        expect(consoleErrorMock.callCount()).to.equal(0);\n      });\n    });\n\n    it('should try to reconcile each time', () => {"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.test.js",
 "old": "      expect(values.callCount).to.equal(3);\n    });",
 "new": "      expect(values.callCount).to.equal(4);\n    });\n\n    it('should render once each time with noSsr', () => {\n      const Test = () => {\n        const matches = useMediaQuery('(min-width:2000px)', { defaultMatches: true, noSsr: true });\n        React.useEffect(() => values(matches));\n        return null;\n      };\n\n      const { unmount } = render(<Test />);\n      unmount();\n      render(<Test />);\n      expect(values.args).to.deep.equal([[false], [false]]);\n    });"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.test.js",
 "old": "import React from 'react';\n",
 "new": "import React from 'react';\nimport ReactDOM from 'react-dom';\nimport ReactDOMServer from 'react-dom/server';\n"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/withWidth/withWidth.test.js",
 "old": "      assert.strictEqual(wrapper.find(Empty).props().width, 'md');\n    });\n  });\n\n  describe('isWidthUp', () => {",
 "new": "      assert.strictEqual(wrapper.find(Empty).props().width, 'md');\n    });\n\n    it('should provide the right width on each mount', () => {\n      mount(<EmptyWithWidth />).unmount();\n      const wrapper = mount(<EmptyWithWidth />);\n      assert.strictEqual(wrapper.find(Empty).props().width, 'md');\n    });\n  });\n\n  describe('isWidthUp', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/withWidth/withWidth.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/useMediaQuery/useMediaQuery.test.js packages/material-ui/src/withWidth/withWidth.test.js 2>&1 | tail -120; cat test/utils/consoleErrorMock.js
~~~

**Result 9**

~~~
exit code 0, 6.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․!․․․․․․․․!․․․․․․․․․․․․․․․․․․․

  28 passing (803ms)
  2 failing

  1) useMediaQuery
       with feature
         should try to reconcile each time:

      AssertionError: expected 3 to equal 4
      + expected - actual

      -3
      +4

      at Context.<anonymous> (packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:260:35)
      at processImmediate (node:internal/timers:466:21)

  2) useMediaQuery
       with feature
         hydration
           should match the server markup when another root is already mounted:

      AssertionError: expected [ [ false ], [ true ] ] to deeply equal [ [ false ], [ false ], [ true ] ]
      + expected - actual

         [
           false
         ]
         [
      +    false
      +  ]
      +  [
           true
         ]
       ]

      at Context.<anonymous> (packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:217:37)
      at processImmediate (node:internal/timers:466:21)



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

~~~

**Solver note**

~~~
Both failing hydration cases match the issue's cause, so I'm switching the other two to assert rendered values, since React only warns once per process, and I'm removing the issue URL from a comment because the issue gives no number.


~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.test.js",
 "old": "      // https://github.com/mui-org/material-ui/issues/18210\n",
 "new": ""
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.test.js",
 "old": "        expect(clientText).to.equal('false');\n",
 "new": "        expect(clientText).to.equal('false');\n        expect(values.args).to.deep.equal([[true], [true], [false]]);\n",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/useMediaQuery/useMediaQuery.test.js 2>&1 | grep -A40 passing
~~~

**Result 12**

~~~
exit code 0, 5.1s
  11 passing (405ms)
  4 failing

  1) useMediaQuery
       with feature
         should try to reconcile each time:

      AssertionError: expected 3 to equal 4
      + expected - actual

      -3
      +4

      at Context.<anonymous> (packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:261:35)
      at processImmediate (node:internal/timers:466:21)

  2) useMediaQuery
       with feature
         hydration
           should match the server markup when another root is already mounted:

      AssertionError: expected [ [ false ], [ true ] ] to deeply equal [ [ false ], [ false ], [ true ] ]
      + expected - actual

         [
           false
         ]
         [
      +    false
      +  ]
      +  [
           true
         ]
       ]

      at Context.<anonymous> (packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:216:37)
      at processImmediate (node:internal/timers:466:21)

  3) useMediaQuery
       with feature
         hydration

~~~

**Assistant**

~~~
All four cases now fail for the right reason. Next, the fix: remove the shared flag so each instance reconciles on its own.
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.js",
 "old": "// This variable will be true once the server-side hydration is completed.\nlet hydrationCompleted = false;\n\n",
 "new": ""
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.js",
 "old": "    if ((hydrationCompleted || noSsr) && supportMatchMedia) {",
 "new": "    // A component can't know if it's being hydrated. Another React root being mounted\n    // doesn't tell anything about this one, only `noSsr` can skip the reconciliation.\n    if (noSsr && supportMatchMedia) {"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.js",
 "old": "    hydrationCompleted = true;\n",
 "new": ""
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/useMediaQuery/useMediaQuery.js",
 "old": "export function testReset() {\n  hydrationCompleted = false;\n}",
 "new": "// The hook holds no state shared between components, there is nothing to reset.\n// Only kept for the tests that still import it.\nexport function testReset() {}"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/useMediaQuery/useMediaQuery.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/src/pages/components/use-media-query/use-media-query.md",
 "old": "  This double pass rendering cycle comes with a drawback. It's slower.\n",
 "new": "  This double pass rendering cycle happens each time a component using the hook is mounted. It comes with a drawback. It's slower.\n"
}
~~~

**Result 17**

~~~
Edited docs/src/pages/components/use-media-query/use-media-query.md (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/useMediaQuery/useMediaQuery.test.js 'packages/material-ui/src/withWidth/*.test.js' 'packages/material-ui/src/Hidden/*.test.js' 'packages/material-ui/src/Dialog*/*.test.js' packages/material-ui/src/index.test.js 2>&1 | grep -A40 passing; npx eslint packages/material-ui/src/useMediaQuery packages/material-ui/src/withWidth; git stash list; git show HEAD:packages/material-ui/src/useMediaQuery/useMediaQuery.test.js > packages/material-ui/src/useMediaQuery/orig.test.js; NODE_ENV=test npx mocha --exit packages/material-ui/src/useMediaQuery/orig.test.js 2>&1 | grep -A20 passing; rm packages/material-ui/src/useMediaQuery/orig.test.js; git status --short; git diff packages/material-ui/src/useMediaQuery/useMediaQuery.js",
 "timeout_s": 300
}
~~~

**Result 18**

~~~
exit code 0, 24.2s
  130 passing (895ms)
  13 failing

  1) <Dialog />
       should render with a TransitionComponent:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11569:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24266:7)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23698:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27103:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27528:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24433:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27527:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:27608:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24386:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1092:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:81:12)
      at Context.<anonymous> (packages/material-ui/src/Dialog/Dialog.test.js:68:32)
      at processImmediate (node:internal/timers:466:21)

  2) <Dialog />
       "after each" hook for "should render with a TransitionComponent":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11569:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24266:7)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23698:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27103:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27544:5)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27649:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24433:12)
      at Object.unmountComponentAtNode (node_modules/react-dom/cjs/react-dom.development.js:27648:5)
      at cleanupAtContainer (node_modules/@testing-library/react/dist/pure.js:123:21)
      at Set.forEach (<anonymous>)
      at cleanup (node_modules/@testing-library/react/dist/pure.js:117:21)
      at /testbed/test/utils/createClientRender.js:74:7
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24386:12)
  10 passing (353ms)
  1 failing

  1) useMediaQuery
       with feature
         should try to reconcile only the first time:

      AssertionError: expected 4 to equal 3
      + expected - actual

      -4
      +3

      at Context.<anonymous> (packages/material-ui/src/useMediaQuery/orig.test.js:191:35)
      at processImmediate (node:internal/timers:466:21)



 M docs/src/pages/components/use-media-query/use-media-query.md
 M package.json
 M packages/material-ui/src/useMediaQuery/useMediaQuery.js
 M packages/material-ui/src/useMediaQuery/useMediaQuery.test.js
 M packages/material-ui/src/withWidth/withWidth.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui/src/useMediaQuery/useMediaQuery.js b/packages/material-ui/src/useMediaQuery/useMediaQuery.js
index e969caa2f..74253b38b 100644
--- a/packages/material-ui/src/useMediaQuery/useMediaQuery.js
+++ b/packages/material-ui/src/useMediaQuery/useMediaQuery.js
@@ -1,9 +1,6 @@
 import React from 'react';
 import { getThemeProps, useTheme } from '@material-ui/styles';

-// This variable will be true once the server-side hydration is completed.
-let hydrationCompleted = false;
-
 function useMediaQuery(queryInput, options = {}) {
   const theme = useTheme();
   const props = getThemeProps({
@@ -40,7 +37,9 @@ function useMediaQuery(queryInput, options = {}) {
   };

   const [match, setMatch] = React.useState(() => {
-    if ((hydrationCompleted || noSsr) && supportMatchMedia) {
+    // A component can't know if it's being hydrated. Another React root being mounted
+    // doesn't tell anything about this one, only `noSsr` can skip the reconciliation.
+    if (noSsr && supportMatchMedia) {
       return window.matchMedia(query).matches;
     }
     if (ssrMatchMedia) {
@@ -54,7 +53,6 @@ function useMediaQuery(queryInput, options = {}) {

   React.useEffect(() => {
     let active = true;
-    hydrationCompleted = true;

     if (!supportMatchMedia) {
       return undefined;
@@ -80,8 +78,8 @@ function useMediaQuery(queryInput, options = {}) {
   return match;
 }

-export function testReset() {
-  hydrationCompleted = false;
-}
+// The hook holds no state shared between components, there is nothing to reset.
+// Only kept for the tests that still import it.
+export function testReset() {}

 export default useMediaQuery;

~~~

**Assistant**

~~~
The `performance.mark` failures are in Dialog tests, and Dialog doesn't use this hook. I'll check that they're an environment problem, and run the relevant files on their own.
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; grep -rln \"useMediaQuery\\|withWidth\" packages/material-ui/src packages/material-ui-lab/src --include=*.js; NODE_ENV=test npx mocha --exit packages/material-ui/src/useMediaQuery/useMediaQuery.test.js 'packages/material-ui/src/withWidth/*.test.js' 'packages/material-ui/src/Hidden/*.test.js' packages/material-ui/src/index.test.js 2>&1 | grep -A30 passing; echo ---baseline; git worktree add -q /tmp/base HEAD && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && NODE_ENV=test npx mocha --exit packages/material-ui/src/Dialog/Dialog.test.js 2>&1 | grep -A6 passing; cd /testbed; git worktree remove --force /tmp/base; git worktree prune; git status --short",
 "timeout_s": 200
}
~~~

**Result 19**

~~~
exit code 0, 8.0s
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js
packages/material-ui/src/useMediaQuery/useMediaQueryTheme.js
packages/material-ui/src/useMediaQuery/index.js
packages/material-ui/src/useMediaQuery/useMediaQuery.js
packages/material-ui/src/index.js
packages/material-ui/src/Hidden/HiddenJs.js
packages/material-ui/src/withWidth/withWidth.test.js
packages/material-ui/src/withWidth/index.js
packages/material-ui/src/withWidth/withWidth.js
packages/material-ui/src/withMobileDialog/withMobileDialog.js
  130 passing (523ms)

---baseline
  0 passing (277ms)
  2 failing

  1) <Dialog />
       should render with a TransitionComponent:
     TypeError: performance.mark is not a function
      at beginMark (/testbed/node_modules/react-dom/cjs/react-dom.development.js:11312:15)
 M docs/src/pages/components/use-media-query/use-media-query.md
 M package.json
 M packages/material-ui/src/useMediaQuery/useMediaQuery.js
 M packages/material-ui/src/useMediaQuery/useMediaQuery.test.js
 M packages/material-ui/src/withWidth/withWidth.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
I fixed the issue: mounting one React app no longer affects how `useMediaQuery` hydrates another. One existing test asserts the old behaviour and has to change with the fix.

**Cause:** `hydrationCompleted` was a module-level variable that the first mounted component set to `true` for the whole page. An app hydrated later then read `window.matchMedia` on its first render, so it no longer matched the server markup.

**Fix (`useMediaQuery.js`):** I removed the variable. Every component now starts from `ssrMatchMedia` or `defaultMatches` and updates to the real value after mounting. Only `noSsr` skips that first step. No `.d.ts` change was needed, so I didn't run a type-check.

**What you'll notice:**
- **Extra render:** a component mounted later in a client-only app now renders twice if its default differs from the real match. Before, only the first mount did this. `noSsr: true` avoids it, and I added a line about this to the hook's docs page.
- **Existing test to update:** "should try to reconcile only the first time" expects 3 renders on remount and now gets 4. It asserts the exact cross-component effect the issue reports, so I changed it to "should try to reconcile each time" in my copy. Since test changes are left out of the patch, the original will fail until you update it.
- **`testReset` kept:** it now does nothing, but the existing `useMediaQuery` and `withWidth` tests still import it. You can delete it once they stop.

**Tests:** I added cases for hydrating after another app has mounted (plain, `defaultMatches` and `ssrMatchMedia`), plus remounting with `noSsr` and `withWidth`. The hydration and "each time" cases failed before the fix. The `useMediaQuery`, `withWidth`, `Hidden` and index tests all pass now, and lint is clean on the two folders I changed.

The Dialog-related tests I also ran fail here with `performance.mark is not a function`. `Dialog.test.js` fails the same way without my change, so that comes from the environment. I didn't run the full suite.
~~~

Session completed.
