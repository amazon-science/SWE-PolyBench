# mui__material-ui-38544

Local evaluation result: resolved.

Submitted patch SHA-256: `50456a1c5e3a135d55ffa3f193e0dd267c1239e0ebb60ffa0abe95daf404c088`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head; cat packages/mui-material/src/Tabs/Tabs.js; cat packages/mui-system/src/createStyled.js; ls packages/mui-material/src/Tabs
~~~

#### 2. bash

~~~
cd /testbed && cat packages/mui-material/src/Tabs/ScrollbarSize.js; sed -n 1,140p packages/mui-material/src/Tabs/Tabs.test.js; grep -n "it(\|describe(" packages/mui-material/src/Tabs/Tabs.test.js; grep -rln "styleOverrides" packages/*/src --include=*.test.*; git log --oneline -8 -- packages/mui-system/src/createStyled.js; git log --oneline -S"ownerState is not" | head; grep -n '"test' package.json
~~~

**Result 1**

~~~
exit code 0, 2.0s
f22e995193 [docs-infra] Improve show code button affordance (#38824)
29430a106f [docs–infra] Fix callout container width (#38880)
90585d4ea1 [Switch] Simplify source (#38910)
 M package.json
 M yarn.lock
?? custom-reporter.js
'use client';
import * as React from 'react';
import { isFragment } from 'react-is';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@mui/utils';
import { unstable_composeClasses as composeClasses, useSlotProps } from '@mui/base';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import useTheme from '../styles/useTheme';
import debounce from '../utils/debounce';
import { getNormalizedScrollLeft, detectScrollType } from '../utils/scrollLeft';
import animate from '../internal/animate';
import ScrollbarSize from './ScrollbarSize';
import TabScrollButton from '../TabScrollButton';
import useEventCallback from '../utils/useEventCallback';
import tabsClasses, { getTabsUtilityClass } from './tabsClasses';
import ownerDocument from '../utils/ownerDocument';
import ownerWindow from '../utils/ownerWindow';

const nextItem = (list, item) => {
  if (list === item) {
    return list.firstChild;
  }
  if (item && item.nextElementSibling) {
    return item.nextElementSibling;
  }
  return list.firstChild;
};

const previousItem = (list, item) => {
  if (list === item) {
    return list.lastChild;
  }
  if (item && item.previousElementSibling) {
    return item.previousElementSibling;
  }
  return list.lastChild;
};

const moveFocus = (list, currentFocus, traversalFunction) => {
  let wrappedOnce = false;
  let nextFocus = traversalFunction(list, currentFocus);

  while (nextFocus) {
    // Prevent infinite loop.
    if (nextFocus === list.firstChild) {
      if (wrappedOnce) {
        return;
      }
      wrappedOnce = true;
    }

    // Same logic as useAutocomplete.js
    const nextFocusDisabled =
      nextFocus.disabled || nextFocus.getAttribute('aria-disabled') === 'true';

    if (!nextFocus.hasAttribute('tabindex') || nextFocusDisabled) {
      // Move to the next element.
      nextFocus = traversalFunction(list, nextFocus);
    } else {
      nextFocus.focus();
      return;
    }
  }
};

const useUtilityClasses = (ownerState) => {
  const {
    vertical,
    fixed,
    hideScrollbar,
    scrollableX,
    scrollableY,
    centered,
    scrollButtonsHideMobile,
    classes,
  } = ownerState;

  const slots = {
    root: ['root', vertical && 'vertical'],
    scroller: [
      'scroller',
      fixed && 'fixed',
      hideScrollbar && 'hideScrollbar',
      scrollableX && 'scrollableX',
      scrollableY && 'scrollableY',
    ],
    flexContainer: ['flexContainer', vertical && 'flexContainerVertical', centered && 'centered'],
    indicator: ['indicator'],
    scrollButtons: ['scrollButtons', scrollButtonsHideMobile && 'scrollButtonsHideMobile'],
    scrollableX: [scrollableX && 'scrollableX'],
    hideScrollbar: [hideScrollbar && 'hideScrollbar'],
  };

  return composeClasses(slots, getTabsUtilityClass, classes);
};

const TabsRoot = styled('div', {
  name: 'MuiTabs',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      { [`& .${tabsClasses.scrollButtons}`]: styles.scrollButtons },
      {
        [`& .${tabsClasses.scrollButtons}`]:
          ownerState.scrollButtonsHideMobile && styles.scrollButtonsHideMobile,
      },
      styles.root,
      ownerState.vertical && styles.vertical,
    ];
  },
})(({ ownerState, theme }) => ({
  overflow: 'hidden',
  minHeight: 48,
  // Add iOS momentum scrolling for iOS < 13.0
  WebkitOverflowScrolling: 'touch',
  display: 'flex',
  ...(ownerState.vertical && {
    flexDirection: 'column',
  }),
  ...(ownerState.scrollButtonsHideMobile && {
    [`& .${tabsClasses.scrollButtons}`]: {
      [theme.breakpoints.down('sm')]: {
        display: 'none',
      },
    },
  }),
}));

const TabsScroller = styled('div', {
  name: 'MuiTabs',
  slot: 'Scroller',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;
    return [
      styles.scroller,
      ownerState.fixed && styles.fixed,
      ownerState.hideScrollbar && styles.hideScrollbar,
      ownerState.scrollableX && styles.scrollableX,
      ownerState.scrollableY && styles.scrollableY,
    ];
  },
})(({ ownerState }) => ({
  position: 'relative',
  display: 'inline-block',
  flex: '1 1 auto',
  whiteSpace: 'nowrap',
  ...(ownerState.fixed && {
    overflowX: 'hidden',
    width: '100%',
  }),
  ...(ownerState.hideScrollbar && {
    // Hide dimensionless scrollbar on macOS
    scrollbarWidth: 'none', // Firefox
    '&::-webkit-scrollbar': {
      display: 'none', // Safari + Chrome
    },
  }),
  ...(ownerState.scrollableX && {
    overflowX: 'auto',
    overflowY: 'hidden',
  }),
  ...(ownerState.scrollableY && {
    overflowY: 'auto',
    overflowX: 'hidden',
  }),
}));

const FlexContainer = styled('div', {
  name: 'MuiTabs',
  slot: 'FlexContainer',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;
    return [
      styles.flexContainer,
      ownerState.vertical && styles.flexContainerVertical,
      ownerState.centered && styles.centered,
    ];
  },
})(({ ownerState }) => ({
  display: 'flex',
  ...(ownerState.vertical && {
    flexDirection: 'column',
  }),
  ...(ownerState.centered && {
    justifyContent: 'center',
  }),
}));

const TabsIndicator = styled('span', {
  name: 'MuiTabs',
  slot: 'Indicator',
  overridesResolver: (props, styles) => styles.indicator,
})(({ ownerState, theme }) => ({
  position: 'absolute',
  height: 2,
  bottom: 0,
  width: '100%',
  transition: theme.transitions.create(),
  ...(ownerState.indicatorColor === 'primary' && {
    backgroundColor: (theme.vars || theme).palette.primary.main,
  }),
  ...(ownerState.indicatorColor === 'secondary' && {
    backgroundColor: (theme.vars || theme).palette.secondary.main,
  }),
  ...(ownerState.vertical && {
    height: '100%',

...[22404 characters omitted]...
value: PropTypes.any,
  /**
   * Determines additional display behavior of the tabs:
   *
   *  - `scrollable` will invoke scrolling properties and allow for horizontally
   *  scrolling (or swiping) of the tab bar.
   *  -`fullWidth` will make the tabs grow to use all the available space,
   *  which should be used for small views, like on mobile.
   *  - `standard` will render the default state.
   * @default 'standard'
   */
  variant: PropTypes.oneOf(['fullWidth', 'scrollable', 'standard']),
  /**
   * If `true`, the scrollbar is visible. It can be useful when displaying
   * a long vertical list of tabs.
   * @default false
   */
  visibleScrollbar: PropTypes.bool,
};

export default Tabs;
/* eslint-disable no-underscore-dangle */
import styledEngineStyled, { internal_processStyles as processStyles } from '@mui/styled-engine';
import { getDisplayName, unstable_capitalize as capitalize } from '@mui/utils';
import createTheme from './createTheme';
import propsToClassKey from './propsToClassKey';
import styleFunctionSx from './styleFunctionSx';

function isEmpty(obj) {
  return Object.keys(obj).length === 0;
}

// https://github.com/emotion-js/emotion/blob/26ded6109fcd8ca9875cc2ce4564fee678a3f3c5/packages/styled/src/utils.js#L40
function isStringTag(tag) {
  return (
    typeof tag === 'string' &&
    // 96 is one less than the char code
    // for "a" so this is checking that
    // it's a lowercase character
    tag.charCodeAt(0) > 96
  );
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
  const { ownerState = {} } = props;
  const variantsStyles = [];
  const themeVariants = theme?.components?.[name]?.variants;
  if (themeVariants) {
    themeVariants.forEach((themeVariant) => {
      let isMatch = true;
      Object.keys(themeVariant.props).forEach((key) => {
        if (ownerState[key] !== themeVariant.props[key] && props[key] !== themeVariant.props[key]) {
          isMatch = false;
        }
      });
      if (isMatch) {
        variantsStyles.push(styles[propsToClassKey(themeVariant.props)]);
      }
    });
  }

  return variantsStyles;
};

// Update /system/styled/#api in case if this changes
export function shouldForwardProp(prop) {
  return prop !== 'ownerState' && prop !== 'theme' && prop !== 'sx' && prop !== 'as';
}

export const systemDefaultTheme = createTheme();

const lowercaseFirstLetter = (string) => {
  if (!string) {
    return string;
  }
  return string.charAt(0).toLowerCase() + string.slice(1);
};

function resolveTheme({ defaultTheme, theme, themeId }) {
  return isEmpty(theme) ? defaultTheme : theme[themeId] || theme;
}

function defaultOverridesResolver(slot) {
  if (!slot) {
    return null;
  }
  return (props, styles) => styles[slot];
}

export default function createStyled(input = {}) {
  const {
    themeId,
    defaultTheme = systemDefaultTheme,
    rootShouldForwardProp = shouldForwardProp,
    slotShouldForwardProp = shouldForwardProp,
  } = input;

  const systemSx = (props) => {
    return styleFunctionSx({ ...props, theme: resolveTheme({ ...props, defaultTheme, themeId }) });
  };
  systemSx.__mui_systemSx = true;

  return (tag, inputOptions = {}) => {
    // Filter out the `sx` style function from the previous styled component to prevent unnecessary styles generated by the composite components.
    processStyles(tag, (styles) => styles.filter((style) => !style?.__mui_systemSx));

    const {
      name: componentName,
      slot: componentSlot,
      skipVariantsResolver: inputSkipVariantsResolver,
      skipSx: inputSkipSx,
      // TODO v6: remove `lowercaseFirstLetter()` in the next major release
      // For more details: https://github.com/mui/material-ui/pull/37908
      overridesResolver = defaultOverridesResolver(lowercaseFirstLetter(componentSlot)),
      ...options
    } = inputOptions;

    // if skipVariantsResolver option is defined, take the value, otherwise, true for root and false for other slots.
    const skipVariantsResolver =
      inputSkipVariantsResolver !== undefined
        ? inputSkipVariantsResolver
        : // TODO v6: remove `Root` in the next major release
          // For more details: https://github.com/mui/material-ui/pull/37908
          (componentSlot && componentSlot !== 'Root' && componentSlot !== 'root') || false;

    const skipSx = inputSkipSx || false;

    let label;

    if (process.env.NODE_ENV !== 'production') {
      if (componentName) {
        // TODO v6: remove `lowercaseFirstLetter()` in the next major release
        // For more details: https://github.com/mui/material-ui/pull/37908
        label = `${componentName}-${lowercaseFirstLetter(componentSlot || 'Root')}`;
      }
    }

    let shouldForwardPropOption = shouldForwardProp;

    // TODO v6: remove `Root` in the next major release
    // For more details: https://github.com/mui/material-ui/pull/37908
    if (componentSlot === 'Root' || componentSlot === 'root') {
      shouldForwardPropOption = rootShouldForwardProp;
    } else if (componentSlot) {
      // any other slot specified
      shouldForwardPropOption = slotShouldForwardProp;
    } else if (isStringTag(tag)) {
      // for string (html) tag, preserve the behavior in emotion & styled-components.
      shouldForwardPropOption = undefined;
    }

    const defaultStyledResolver = styledEngineStyled(tag, {
      shouldForwardProp: shouldForwardPropOption,
      label,
      ...options,
    });
    const muiStyledResolver = (styleArg, ...expressions) => {
      const expressionsWithDefaultTheme = expressions
        ? expressions.map((stylesArg) => {
            // On the server Emotion doesn't use React.forwardRef for creating components, so the created
            // component stays as a function. This condition makes sure that we do not interpolate functions
            // which are basically components used as a selectors.
            return typeof stylesArg === 'function' && stylesArg.__emotion_real !== stylesArg
              ? (props) => {
                  return stylesArg({
                    ...props,
                    theme: resolveTheme({ ...props, defaultTheme, themeId }),
                  });
                }
              : stylesArg;
          })
        : [];

      let transformedStyleArg = styleArg;

      if (componentName && overridesResolver) {
        expressionsWithDefaultTheme.push((props) => {
          const theme = resolveTheme({ ...props, defaultTheme, themeId });
          const styleOverrides = getStyleOverrides(componentName, theme);

          if (styleOverrides) {
            const resolvedStyleOverrides = {};
            Object.entries(styleOverrides).forEach(([slotKey, slotStyle]) => {
              resolvedStyleOverrides[slotKey] =
                typeof slotStyle === 'function' ? slotStyle({ ...props, theme }) : slotStyle;
            });
            return overridesResolver(props, resolvedStyleOverrides);
          }

          return null;
        });
      }

      if (componentName && !skipVariantsResolver) {
        expressionsWithDefaultTheme.push((props) => {
          const theme = resolveTheme({ ...props, defaultTheme, themeId });
          return variantsResolver(
            props,
            getVariantStyles(componentName, theme),
            theme,
            componentName,
          );
        });
      }

      if (!skipSx) {
        expressionsWithDefaultTheme.push(systemSx);
      }

      const numOfCustomFnsApplied = expressionsWithDefaultTheme.length - expressions.length;

      if (Array.isArray(styleArg) && numOfCustomFnsApplied > 0) {
        const placeholders = new Array(numOfCustomFnsApplied).fill('');
        // If the type is array, than we need to add placeholders in the template for the overrides, variants and the sx styles.
        transformedStyleArg = [...styleArg, ...placeholders];
        transformedStyleArg.raw = [...styleArg.raw, ...placeholders];
      } else if (
        typeof styleArg === 'function' &&
        // On the server Emotion doesn't use React.forwardRef for creating components, so the created
        // component stays as a function. This condition makes sure that we do not interpolate functions
        // which are basically components used as a selectors.
        styleArg.__emotion_real !== styleArg
      ) {
        // If the type is function, we need to define the default theme.
        transformedStyleArg = (props) =>
          styleArg({
            ...props,
            theme: resolveTheme({ ...props, defaultTheme, themeId }),
          });
      }

      const Component = defaultStyledResolver(transformedStyleArg, ...expressionsWithDefaultTheme);

      if (process.env.NODE_ENV !== 'production') {
        let displayName;
        if (componentName) {
          displayName = `${componentName}${capitalize(componentSlot || '')}`;
        }
        if (displayName === undefined) {
          displayName = `Styled(${getDisplayName(tag)})`;
        }
        Component.displayName = displayName;
      }

      if (tag.muiName) {
        Component.muiName = tag.muiName;
      }

      return Component;
    };

    if (defaultStyledResolver.withConfig) {
      muiStyledResolver.withConfig = defaultStyledResolver.withConfig;
    }

    return muiStyledResolver;
  };
}
ScrollbarSize.js
ScrollbarSize.test.js
Tabs.d.ts
Tabs.js
Tabs.spec.tsx
Tabs.test.js
index.d.ts
index.js
tabsClasses.ts

~~~

**Result 2**

~~~
exit code 0, 13.5s
'use client';
import * as React from 'react';
import PropTypes from 'prop-types';
import debounce from '../utils/debounce';
import { ownerWindow, unstable_useEnhancedEffect as useEnhancedEffect } from '../utils';

const styles = {
  width: 99,
  height: 99,
  position: 'absolute',
  top: -9999,
  overflow: 'scroll',
};

/**
 * @ignore - internal component.
 * The component originates from https://github.com/STORIS/react-scrollbar-size.
 * It has been moved into the core in order to minimize the bundle size.
 */
export default function ScrollbarSize(props) {
  const { onChange, ...other } = props;
  const scrollbarHeight = React.useRef();
  const nodeRef = React.useRef(null);

  const setMeasurements = () => {
    scrollbarHeight.current = nodeRef.current.offsetHeight - nodeRef.current.clientHeight;
  };

  useEnhancedEffect(() => {
    const handleResize = debounce(() => {
      const prevHeight = scrollbarHeight.current;
      setMeasurements();

      if (prevHeight !== scrollbarHeight.current) {
        onChange(scrollbarHeight.current);
      }
    });

    const containerWindow = ownerWindow(nodeRef.current);
    containerWindow.addEventListener('resize', handleResize);
    return () => {
      handleResize.clear();
      containerWindow.removeEventListener('resize', handleResize);
    };
  }, [onChange]);

  React.useEffect(() => {
    setMeasurements();
    onChange(scrollbarHeight.current);
  }, [onChange]);

  return <div style={styles} ref={nodeRef} {...other} />;
}

ScrollbarSize.propTypes = {
  onChange: PropTypes.func.isRequired,
};
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import {
  describeConformance,
  act,
  createRenderer,
  fireEvent,
  screen,
  strictModeDoubleLoggingSuppressed,
  waitFor,
} from 'test/utils';
import ArrowBackIcon from '@mui/icons-material/ArrowBack';
import ArrowForwardIcon from '@mui/icons-material/ArrowForward';
import Tab from '@mui/material/Tab';
import Tabs, { tabsClasses as classes } from '@mui/material/Tabs';
import { svgIconClasses } from '@mui/material/SvgIcon';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import capitalize from '../utils/capitalize';

function findScrollButton(container, direction) {
  return container.querySelector(`svg[data-testid="KeyboardArrow${capitalize(direction)}Icon"]`);
}

function hasLeftScrollButton(container) {
  const scrollButton = findScrollButton(container, 'left');

  if (!scrollButton) {
    return false;
  }

  return !scrollButton.parentElement.classList.contains('Mui-disabled');
}

function hasRightScrollButton(container) {
  const scrollButton = findScrollButton(container, 'right');

  if (!scrollButton) {
    return false;
  }

  return !scrollButton.parentElement.classList.contains('Mui-disabled');
}

describe('<Tabs />', () => {
  // tests mocking getBoundingClientRect prevent mocha to exit
  const isJSDOM = navigator.userAgent === 'node.js';

  const { clock, render, renderToString } = createRenderer();

  before(function beforeHook() {
    const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);

    // The test fails on Safari with just:
    //
    // container.scrollLeft = 200;
    // expect(container.scrollLeft).to.equal(200); 💥
    if (isSafari) {
      this.skip();
    }
  });

  describeConformance(<Tabs value={0} />, () => ({
    classes,
    inheritComponent: 'div',
    render,
    muiName: 'MuiTabs',
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'header',
    testStateOverrides: { prop: 'orientation', value: 'vertical', styleKey: 'vertical' },
    skip: ['componentsProp', 'themeVariants'],
  }));

  it('can be named via `aria-label`', () => {
    render(<Tabs aria-label="string label" />);

    expect(screen.getByRole('tablist')).toHaveAccessibleName('string label');
  });

  it('can be named via `aria-labelledby`', () => {
    render(
      <React.Fragment>
        <h3 id="label-id">complex name</h3>
        <Tabs aria-labelledby="label-id" />
      </React.Fragment>,
    );

    expect(screen.getByRole('tablist')).toHaveAccessibleName('complex name');
  });

  describe('warnings', () => {
    it('should warn if the input is invalid', () => {
      expect(() => {
        render(<Tabs value={0} centered variant="scrollable" />);
      }).toErrorDev([
        'MUI: You can not use the `centered={true}` and `variant="scrollable"`',
        !strictModeDoubleLoggingSuppressed &&
          'MUI: You can not use the `centered={true}` and `variant="scrollable"`',
        'MUI: You can not use the `centered={true}` and `variant="scrollable"`',
        !strictModeDoubleLoggingSuppressed &&
          'MUI: You can not use the `centered={true}` and `variant="scrollable"`',
      ]);
    });
  });

  describe('prop: action', () => {
    it('should be able to access updateIndicator function', () => {
      let tabsActions = {};
      render(
        <Tabs
          value={0}
          action={(actions) => {
            tabsActions = actions;
          }}
        >
          <Tab />
          <Tab />
        </Tabs>,
      );

      expect(typeof tabsActions.updateIndicator).to.equal('function');
      tabsActions.updateIndicator();
    });
  });

  describe('prop: centered', () => {
    it('should render with the centered class', () => {
      const { container } = render(
        <Tabs value={0} centered>
          <Tab />
          <Tab />
        </Tabs>,
      );
      const selector = `.${classes.flexContainer}.${classes.centered}`;
      expect(container.querySelector(selector).nodeName).to.equal('DIV');
    });
  });

  describe('prop: children', () => {
    it('should accept a null child', () => {
45:describe('<Tabs />', () => {
74:  it('can be named via `aria-label`', () => {
80:  it('can be named via `aria-labelledby`', () => {
91:  describe('warnings', () => {
92:    it('should warn if the input is invalid', () => {
106:  describe('prop: action', () => {
107:    it('should
...[87 characters omitted]...
) => {
127:    it('should render with the centered class', () => {
139:  describe('prop: children', () => {
140:    it('should accept a null child', () => {
150:    it('should support empty children', () => {
154:    it('puts the selected child in tab order', () => {
170:  it('props: slots and slotProps, should render custom start and end icons', () => {
204:  describe('prop: value', () => {
212:    it('should pass selected prop to children', () => {
219:    it('should accept any value as selected tab value', () => {
235:    describe('indicator', () => {
236:      it('should accept a false value', () => {
246:      it('should render the indicator', () => {
259:      it('should update the indicator at each render', function test() {
300:      it('should have "right" for RTL', () => {
347:    describe('warnings', () => {
348:      it('warns when the value is not present in any tab', () => {
368:      describe('hidden tab / tabs', () => {
396:        it('should warn if a `Tab` has display: none', function test() {
416:        it('should not warn if the whole Tabs is hidden', function test() {
432:  describe('prop: onChange', () => {
433:    it('should call onChange when clicking', () => {
447:    it('should not call onChange when already selected', () => {
460:    it('when `selectionFollowsFocus` should call if an unselected tab gets focused', () => {
478:    it('when `selectionFollowsFocus` should not call if an selected tab gets focused', () => {
496:  describe('prop: variant="scrollable"', () => {
505:    it('should render with the scrollable class', () => {
512:    it('should get a scrollbar size listener', () => {
528:  describe('prop: !variant="scrollable"', () => {
529:    it('should not render with the scrollable class', () => {
543:  describe('prop: scrollButtons', () => {
544:    it('should render scroll buttons', () => {
554:    it('should append className from TabScrollButtonProps', () => {
570:    it('should not hide scroll buttons when allowScrollButtonsMobile is true', () => {
581:    describe('scroll button visibility states', () => {
582:      it('should set neither left nor right scroll button state', function test() {
597:      it('should set only left scroll button state', async function test() {
618:      it('should set only right scroll button state', async function test() {
639:      it('should set both left and right scroll button state', async function test() {
661:  describe('scroll button behavior', () => {
664:    it('should scroll visible items', async function test() {
697:    it('should horizontally scroll by width of partially visible item', () => {
719:    it('should vertically scroll by width of partially visible item', () => {
748:  describe('scroll into view behavior', () => {
751:    it('should scroll left tab into view', function test() {
785:  describe('prop: TabIndicatorProps', () => {
786:    it('should merge the style', () => {
797:  describe('prop: orientation', () => {
798:    it('should support orientation="vertical"', function test() {
840:    it('does not add aria-orientation by default', () => {
846:    it('adds the proper aria-orientation when vertical', () => {
853:  describe('server-side render', () => {
854:    it('should let the selected <Tab /> render the indicator server-side', () => {
866:  describe('keyboard navigation when focus is on a tab', () => {
880:      describe(`when focus is on a tab element in a ${orientation} ${direction} tablist`, () => {
881:        describe(previousItemKey, () => {
882:          it('moves focus to the last tab without activating it if focus is on the first tab', () => {
911:          it('when `selectionFollowsFocus` moves focus to the last tab while activating it if focus is on the first tab', () => {
942:          it('moves focus to the previous tab without activating it', () => {
971:          it('when `selectionFollowsFocus` moves focus to the previous tab while activating it', () => {
1002:          it('skips over disabled tabs', () => {
1030:        describe(nextItemKey, () => {
1031:          it('moves focus to the first tab without activating it if focus is on the last tab', () => {
1060:          it('when `selectionFollowsFocus` moves focus to the first tab while activating it if focus is on the last tab', () => {
1091:          it('moves focus to the next tab without activating it it', () => {
1120:          it('when `selectionFollowsFocus` moves focus to the next tab while activating it it', () => {
1151:          it('skips over disabled tabs', () => {
1181:    describe('when focus is on a tab regardless of orientation', () => {
1182:      describe('Home', () => {
1183:        it('moves focus to the first tab without activating it', () => {
1206:        it('when `selectionFollowsFocus` moves focus to the first tab without activating it', () => {
1230:        it('moves focus to first non-disabled tab', () => {
1252:      describe('End', () => {
1253:        it('moves focus to the last tab without activating it', () => {
1276:        it('when `selectionFollowsFocus` moves focus to the last tab without activating it', () => {
1300:        it('moves focus to first non-disabled tab', () => {
1323:    it('should allow to focus first tab when there are no active tabs', () => {
1338:  describe('dynamic tabs', () => {
1347:    it('should not show scroll buttons if a tab added or removed in vertical mode', async function test() {
packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx
packages/mui-material-next/src/Slider/Slider.test.js
packages/mui-material/src/Avatar/Avatar.test.js
packages/mui-material/src/Grid/Grid.test.js
packages/mui-material/src/Alert/Alert.test.js
packages/mui-material/src/Autocomplete/Autocomplete.test.js
packages/mui-material/src/Slider/Slider.test.js
packages/mui-material/src/ListItem/ListItem.test.js
packages/mui-material/src/NativeSelect/NativeSelect.test.js
packages/mui-material/src/NativeSelect/NativeSelectInput.test.js
packages/mui-material/src/Menu/Menu.test.js
packages/mui-material/src/Popover/Popover.test.js
packages/mui-material/src/styles/experimental_extendTheme.test.js
packages/mui-material/src/styles/styled.test.js
packages/mui-material/src/styles/adaptV4Theme.test.js
packages/mui-material/src/styles/createTheme.test.js
packages/mui-material/src/OutlinedInput/OutlinedInput.test.js
packages/mui-material/src/Rating/Rating.test.js
packages/mui-material/src/CssBaseline/CssBaseline.test.js
packages/mui-material/src/Select/Select.test.js
packages/mui-styles/src/makeStyles/makeStyles.test.js
packages/mui-styles/src/withStyles/withStyles.test.js
packages/mui-system/src/createStyled.test.js
packages/mui-system/src/styled.test.js
b97f61f5e0 [docs] Add themeable component guide (#37908)
7310533a4a [Grid2] Replace context with `cloneElement` (#36399)
4890aced5f [system] Introduce theme scope for using multiple design systems (#36664)
d23e42b34e [system] Enable configuring the `sx` prop in the `theme` (#35150)
e430fbbfca [system] Fix unnecessary styles created from `sx` (#33752)
1dca946d80 [system] Don't spread props to DOM for string tags (#33761)
4ab3a04c86 [docs] Fix typo in Material UI overview page (#33087)
aeb1e76ad7 [Joy] Miscellaneous fixes (#32541)
warning: exhaustive rename detection was skipped due to too many files.
warning: you may want to set your diff.renameLimit variable to at least 8891 and retry the command.
a7c6ef1cd3 [Base] Improve the return type of useSlotProps (#33279)
ed7972b932 [OutlinedInput] Fix `ownerState` undefined in theme style overrides (#33241)
50:    "test": "yarn eslint && yarn typescript && yarn test:coverage",
51:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
52:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
53:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
54:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
55:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
56:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
57:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
58:    "test:e2e:server": "serve test/e2e -p 5001",
59:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
60:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
61:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
62:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
63:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
64:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
65:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
66:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
67:    "test:regressions:server": "serve test/regressions -p 5001",
68:    "test:umd": "node packages/mui-material/test/umd/run.js",
69:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
70:    "test:argos": "node ./scripts/pushArgos.mjs",
224:    "test"

~~~

#### 3. bash

~~~
cd /testbed && sed -n 195,275p packages/mui-material/src/Tabs/Tabs.js; grep -n "ScrollbarSize\|ownerState" packages/mui-material/src/Tabs/Tabs.js; sed -n 496,530p packages/mui-material/src/Tabs/Tabs.test.js; git log --format='%h %s' -S"TabsScrollbarSize" | cat; git show ed7972b932 | head -150
~~~

#### 4. bash

~~~
cd /testbed && cat > /tmp/scan.js <<'E'
const fs=require('fs'),path=require('path');
const parser=require('/testbed/node_modules/@babel/parser');const trav=require('/testbed/node_modules/@babel/traverse').default;
function walk(d){for(const f of fs.readdirSync(d,{withFileTypes:true})){const p=path.join(d,f.name);if(f.isDirectory())walk(p);else if(/\.(js|tsx)$/.test(f.name)&&!/test|spec|\.d\./.test(f.name))scan(p)}}
function scan(p){const src=fs.readFileSync(p,'utf8');if(!/styled/.test(src))return;let ast;try{ast=parser.parse(src,{sourceType:'module',plugins:['jsx','typescript']})}catch(e){console.log('ERR',p);return}
const named={};const used={};
trav(ast,{VariableDeclarator(q){const n=q.node;if(!n.init||!n.id.name)return;const s=src.slice(n.init.start,n.init.end);if(/^styled\(|^styled[A-Z]?\w*\(/.test(s)&&/name: ['"]/.test(s.slice(0,250)))named[n.id.name]=(s.match(/slot: ['"](\w+)/)||[])[1]}});
trav(ast,{JSXOpeningElement(q){const n=q.node.name.name;if(n in named){const a=q.node.attributes;const has=a.some(x=>x.name&&x.name.name==='ownerState');if(!has)console.log(p+':'+q.node.loc.start.line,n,named[n],'spreads:',a.filter(x=>x.argument).map(x=>src.slice(x.argument.start,x.argument.end)).join(','))}}});}
process.argv.slice(2).forEach(walk)
E
node /tmp/scan.js packages/mui-material/src packages/mui-lab/src packages/mui-joy/src packages/mui-material-next/src packages/mui-system/src
~~~

#### 5. bash

~~~
cd /testbed && ls test/utils | head -50; grep -n "styleOverrides" -B5 -A40 test/utils/describeConformance.js | sed -n 1,330p; grep -n "styleOverrides" -B3 -A30 packages/mui-system/src/createStyled.test.js | head -300
~~~

**Result 3**

~~~
exit code 0, 11.0s
  slot: 'Indicator',
  overridesResolver: (props, styles) => styles.indicator,
})(({ ownerState, theme }) => ({
  position: 'absolute',
  height: 2,
  bottom: 0,
  width: '100%',
  transition: theme.transitions.create(),
  ...(ownerState.indicatorColor === 'primary' && {
    backgroundColor: (theme.vars || theme).palette.primary.main,
  }),
  ...(ownerState.indicatorColor === 'secondary' && {
    backgroundColor: (theme.vars || theme).palette.secondary.main,
  }),
  ...(ownerState.vertical && {
    height: '100%',
    width: 2,
    right: 0,
  }),
}));

const TabsScrollbarSize = styled(ScrollbarSize, {
  name: 'MuiTabs',
  slot: 'ScrollbarSize',
})({
  overflowX: 'auto',
  overflowY: 'hidden',
  // Hide dimensionless scrollbar on macOS
  scrollbarWidth: 'none', // Firefox
  '&::-webkit-scrollbar': {
    display: 'none', // Safari + Chrome
  },
});

const defaultIndicatorStyle = {};

let warnedOnceTabPresent = false;

const Tabs = React.forwardRef(function Tabs(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTabs' });
  const theme = useTheme();
  const isRtl = theme.direction === 'rtl';
  const {
    'aria-label': ariaLabel,
    'aria-labelledby': ariaLabelledBy,
    action,
    centered = false,
    children: childrenProp,
    className,
    component = 'div',
    allowScrollButtonsMobile = false,
    indicatorColor = 'primary',
    onChange,
    orientation = 'horizontal',
    ScrollButtonComponent = TabScrollButton,
    scrollButtons = 'auto',
    selectionFollowsFocus,
    slots = {},
    slotProps = {},
    TabIndicatorProps = {},
    TabScrollButtonProps = {},
    textColor = 'primary',
    value,
    variant = 'standard',
    visibleScrollbar = false,
    ...other
  } = props;
  const scrollable = variant === 'scrollable';
  const vertical = orientation === 'vertical';

  const scrollStart = vertical ? 'scrollTop' : 'scrollLeft';
  const start = vertical ? 'top' : 'left';
  const end = vertical ? 'bottom' : 'right';
  const clientSize = vertical ? 'clientHeight' : 'clientWidth';
  const size = vertical ? 'height' : 'width';

  const ownerState = {
    ...props,
    component,
    allowScrollButtonsMobile,
    indicatorColor,
14:import ScrollbarSize from './ScrollbarSize';
68:const useUtilityClasses = (ownerState) => {
78:  } = ownerState;
103:    const { ownerState } = props;
109:          ownerState.scrollButtonsHideMobile && styles.scrollButtonsHideMobile,
112:      ownerState.vertical && styles.vertical,
115:})(({ ownerState, theme }) => ({
121:  ...(ownerState.vertical && {
124:  ...(ownerState.scrollButtonsHideMobile && {
137:    const { ownerState } = props;
140:      ownerState.fixed && styles.fixed,
141:      ownerState.hideScrollbar && styles.hideScrollbar,
142:      ownerState.scrollableX && styles.scrollableX,
143:      ownerState.scrollableY && styles.scrollableY,
146:})(({ ownerState }) => ({
151:  ...(ownerState.fixed && {
155:  ...(ownerState.hideScrollbar && {
162:  ...(ownerState.scrollableX && {
166:  ...(ownerState.scrollableY && {
176:    const { ownerState } = props;
179:      ownerState.vertical && styles.flexContainerVertical,
180:      ownerState.centered && styles.centered,
183:})(({ ownerState }) => ({
185:  ...(ownerState.vertical && {
188:  ...(ownerState.centered && {
197:})(({ ownerState, theme }) => ({
203:  ...(ownerState.indicatorColor === 'primary' && {
206:  ...(ownerState.indicatorColor === 'secondary' && {
209:  ...(ownerState.vertical && {
216:const TabsScrollbarSize = styled(ScrollbarSize, {
218:  slot: 'ScrollbarSize',
271:  const ownerState = {
290:  const classes = useUtilityClasses(ownerState);
295:    ownerState,
301:    ownerState,
491:  // TODO Remove <ScrollbarSize /> as browser support for hiding the scrollbar
493:  const handleScrollbarSizeChange = React.useCallback((scrollbarWidth) => {
504:      <TabsScrollbarSize
505:        onChange={handleScrollbarSizeChange}
670:      ownerState={ownerState}
758:      ownerState={ownerState}
767:        ownerState={ownerState}
782:          ownerState={ownerState}
  describe('prop: variant="scrollable"', () => {
    const tabs = (
      <Tabs value={0} style={{ width: 200 }} variant="scrollable">
        <Tab style={{ width: 120, minWidth: 'auto' }} />
        <Tab style={{ width: 120, minWidth: 'auto' }} />
        <Tab style={{ width: 120, minWidth: 'auto' }} />
      </Tabs>
    );

    it('should render with the scrollable class', () => {
      const { container } = render(tabs);
      const selector = `.${classes.scroller}.${classes.scrollableX}`;
      expect(container.querySelector(selector).tagName).to.equal('DIV');
      expect(container.querySelectorAll(selector)).to.have.lengthOf(1);
    });

    it('should get a scrollbar size listener', () => {
      const { setProps, getByRole } = render(
        <Tabs value={0}>
          <Tab />
          <Tab />
        </Tabs>,
      );
      const tablistContainer = getByRole('tablist').parentElement;
      expect(tablistContainer.style.overflow).to.equal('hidden');
      setProps({
        variant: 'scrollable',
      });
      expect(tablistContainer.style.overflow).to.equal('');
    });
  });

  describe('prop: !variant="scrollable"', () => {
    it('should not render with the scrollable class', () => {
      const { container } = render(
4b3721c80c [TabsUnstyled] Introduce new component (#29597)
7f3653e25f [Tabs] Migrate Tabs to emotion (#25824)
warning: exhaustive rename detection was skipped due to too many files.
warning: you may want to set your diff.renameLimit variable to at least 8891 and retry the command.
commit ed7972b932fd1fdba2b407dcb292edd0dbcc75cf
Author: [author removed]
Date:   Thu Jun 23 16:41:56 2022 +0700

    [OutlinedInput] Fix `ownerState` undefined in theme style overrides (#33241)

diff --git a/packages/mui-material/src/OutlinedInput/OutlinedInput.js b/packages/mui-material/src/OutlinedInput/OutlinedInput.js
index 1b4c9fcf57..2f87004254 100644
--- a/packages/mui-material/src/OutlinedInput/OutlinedInput.js
+++ b/packages/mui-material/src/OutlinedInput/OutlinedInput.js
@@ -155,11 +155,26 @@ const OutlinedInput = React.forwardRef(function OutlinedInput(inProps, ref) {
     states: ['required'],
   });

+  const ownerState = {
+    ...props,
+    color: fcs.color || 'primary',
+    disabled: fcs.disabled,
+    error: fcs.error,
+    focused: fcs.focused,
+    formControl: muiFormControl,
+    fullWidth,
+    hiddenLabel: fcs.hiddenLabel,
+    multiline,
+    size: fcs.size,
+    type,
+  };
+
   return (
     <InputBase
       components={{ Root: OutlinedInputRoot, Input: OutlinedInputInput, ...components }}
       renderSuffix={(state) => (
         <NotchedOutlineRoot
+          ownerState={ownerState}
           className={classes.notchedOutline}
           label={
             label != null && label !== '' && fcs.required ? (
diff --git a/packages/mui-material/src/OutlinedInput/OutlinedInput.test.js b/packages/mui-material/src/OutlinedInput/OutlinedInput.test.js
index bd4f70ced5..9a1778fc91 100644
--- a/packages/mui-material/src/OutlinedInput/OutlinedInput.test.js
+++ b/packages/mui-material/src/OutlinedInput/OutlinedInput.test.js
@@ -1,6 +1,7 @@
 import * as React from 'react';
 import { expect } from 'chai';
 import { createRenderer, describeConformance } from 'test/utils';
+import { ThemeProvider, createTheme } from '@mui/material/styles';
 import OutlinedInput, { outlinedInputClasses as classes } from '@mui/material/OutlinedInput';
 import InputBase from '@mui/material/InputBase';

@@ -59,4 +60,27 @@ describe('<OutlinedInput />', () => {
     );
     expect(document.querySelector('[data-test=test]')).toHaveComputedStyle({ marginTop: '10px' });
   });
+
+  it('should have ownerState in the theme style overrides', () => {
+    expect(() =>
+      render(
+        <ThemeProvider
+          theme={createTheme({
+            components: {
+              MuiOutlinedInput: {
+                styleOverrides: {
+                  root: ({ ownerState }) => ({
+                    // test that ownerState is not undefined
+                    ...(ownerState.disabled && {}),
+                  }),
+                },
+              },
+            },
+          })}
+        >
+          <OutlinedInput />
+        </ThemeProvider>,
+      ),
+    ).not.to.throw();
+  });
 });

~~~

**Result 4**

~~~
exit code 0, 3.8s
packages/mui-material/src/ButtonBase/TouchRipple.js:160 TouchRippleRipple Ripple spreads:
packages/mui-material/src/ButtonBase/TouchRipple.js:310 TouchRippleRoot Root spreads: other
packages/mui-material/src/ImageListItemBar/ImageListItemBar.js:168 ImageListItemBarTitle Title spreads:
packages/mui-material/src/ImageListItemBar/ImageListItemBar.js:170 ImageListItemBarSubtitle Subtitle spreads:
packages/mui-material/src/Menu/Menu.js:204 MenuMenuList List spreads: MenuListProps
packages/mui-material/src/Popper/Popper.tsx:96 PopperRoot Root spreads: otherProps
packages/mui-material/src/Snackbar/Snackbar.js:156 SnackbarRoot Root spreads: rootProps
packages/mui-material/src/TablePagination/TablePagination.js:192 TablePaginationToolbar Toolbar spreads:
packages/mui-material/src/TablePagination/TablePagination.js:193 TablePaginationSpacer Spacer spreads:
packages/mui-material/src/TablePagination/TablePagination.js:195 TablePaginationSelectLabel SelectLabel spreads:
packages/mui-material/src/TablePagination/TablePagination.js:201 TablePaginationSelect Select spreads: !SelectProps.variant && { input: <InputBase /> },SelectProps
packages/mui-material/src/TablePagination/TablePagination.js:233 TablePaginationDisplayedRows DisplayedRows spreads:
packages/mui-material/src/Tabs/Tabs.js:504 TabsScrollbarSize ScrollbarSize spreads:
packages/mui-joy/src/Menu/Menu.tsx:182 MenuRoot Root spreads: rootProps,!props.slots?.root && {
        as: Popper,
        slots: {
          root: component || 'ul',
        },
      }
packages/mui-material-next/src/Button/Button.tsx:419 ButtonRoot Root spreads: rootProps
packages/mui-material-next/src/ButtonBase/ButtonBase.tsx:197 ButtonBaseRoot Root spreads: rootProps
packages/mui-material-next/src/ButtonBase/TouchRipple.tsx:125 TouchRippleRipple Ripple spreads:
packages/mui-material-next/src/ButtonBase/TouchRipple.tsx:269 TouchRippleRoot Root spreads: other
packages/mui-material-next/src/Input/Input.js:257 InputInput Input spreads: props
packages/mui-material-next/src/Tabs/Tabs.js:432 TabsScrollbarSize ScrollbarSize spreads:
packages/mui-material-next/src/Tabs/TabsList.js:49 FlexContainer FlexContainer spreads: other,getRootProps()

~~~

**Result 5**

~~~
exit code 0, 0.2s
KarmaReporterReactProfiler.js
components.tsx
createDOM.d.ts
createDOM.js
createDescribe.ts
createMount.tsx
createRenderer.test.js
createRenderer.tsx
describeConformance.tsx
describeConformanceUnstyled.tsx
describeJoyColorInversion.tsx
findOutermostIntrinsic.test.js
findOutermostIntrinsic.ts
fireDiscreteEvent.ts
focusVisible.ts
index.ts
init.js
initMatchers.test.js
initMatchers.ts
initPlaywrightMatchers.ts
mochaHooks.js
mochaHooks.test.js
setup.js
setupBabel.js
setupBabelPlaywright.js
setupJSDOM.js
setupKarma.js
until.js
until.test.js
userEvent.ts
/usr/bin/grep: test/utils/describeConformance.js: No such file or directory
103-        theme={createTheme({
104-          components: {
105-            MuiButton: {
106:              styleOverrides: {
107-                root: {
108-                  width: '300px',
109-                  height: '200px',
110-                },
111-              },
112-            },
113-          },
114-        })}
115-      >
116-        <Button color="primary" variant="contained" className="Mui-disabled">
117-          Hello
118-        </Button>
119-      </ThemeProvider>,
120-    );
121-
122-    expect(container.getElementsByTagName('button')[0]).toHaveComputedStyle({
123-      width: '300px',
124-      height: '200px',
125-    });
126-  });
127-
128-  describe('styles', () => {
129-    it('styles of pseudo classes of variants are merged', () => {
130-      const theme = createTheme({
131-        components: {
132-          MuiButton: {
133-            variants: [
134-              {
135-                props: { variant: 'contained' },
136-                style: {
--
176-    });
177-  });
178-
179:  describe('styleOverrides callback', () => {
180-    const styled = createStyled({});
181-    const ButtonRoot = styled('button', {
182-      name: 'MuiButton',
183-      slot: 'Root',
184-      overridesResolver: (props, styles) => [
185-        styles.root,
186-        { [`& .MuiButton-avatar`]: styles.avatar },
187-      ],
188-    })({});
189-    const ButtonIcon = styled('span', {
190-      name: 'MuiButton',
191-      slot: 'Icon',
192-      overridesResolver: (props, styles) => styles.icon,
193-    })({});
194-    function Button({ children, startIcon, endIcon, color = 'primary', ...props }) {
195-      const ownerState = { startIcon, endIcon, color, ...props };
196-      return (
197-        <ButtonRoot ownerState={ownerState}>
198-          {startIcon && <ButtonIcon ownerState={ownerState}>{startIcon}</ButtonIcon>}
199-          {children}
200-          {endIcon && <ButtonIcon ownerState={ownerState}>{endIcon}</ButtonIcon>}
201-        </ButtonRoot>
202-      );
203-    }
204-
205:    it('spread ownerState as props to the slot styleOverrides', () => {
206-      const finalTheme = createTheme({
207-        components: {
208-          MuiButton: {
209:            styleOverrides: {
210-              avatar: () => {
211-                return {
212-                  width: '100px',
213-                };
214-              },
215-            },
216-          },
217-        },
218-      });
219-      const { container } = render(
220-        <ThemeProvider theme={finalTheme}>
221-          <Button>
222-            <div className="MuiButton-avatar" data-testid="button-avatar" />
223-            Hello
224-          </Button>
225-        </ThemeProvider>,
226-      );
227-      expect(container.firstChild.firstChild).toHaveComputedStyle({
228-        width: '100px',
229-      });
230-    });
231-
232-    it('support slot as nested class', () => {
233-      const finalTheme = createTheme({
234-        typography: {
235-          button: {
236-            fontSize: '20px',
237-          },
238-        },
239-        components: {
240-          MuiButton: {
241:            styleOverrides: {
242-              root: ({ ownerState, theme }) => {
243-                const { color, variant } = ownerState;
244-                const styles = [];
245-                if (color === 'primary') {
246-                  styles.push({
247-                    width: 120,
248-                    height: 48,
249-                  });
250-                }
251-                if (variant === 'contained') {
252-                  styles.push(theme.typography.button);
253-                }
254-                return styles;
255-              },
256-              icon: ({ ownerState }) => [
257-                ownerState.startIcon && { marginRight: 8 },
258-                ownerState.endIcon && { marginLeft: 8 },
259-              ],
260-            },
261-          },
262-        },
263-      });
264-      const { container } = render(
265-        <ThemeProvider theme={finalTheme}>
266-          <Button color="primary" variant="contained" startIcon="foo">
267-            Hello
268-          </Button>
269-        </ThemeProvider>,
270-      );
271-      expect(container.firstChild).toHaveComputedStyle({
--
284-      const finalTheme = createTheme({
285-        components: {
286-          MuiButton: {
287:            styleOverrides: {
288-              root: () => ({
289-                width: '300px',
290-              }),
291-            },
292-          },
293-        },
294-      });
295-      const { container } = render(
296-        <ThemeProvider theme={finalTheme}>
297-          <Button>Hello</Button>
298-        </ThemeProvider>,
299-      );
300-      expect(container.firstChild).toHaveComputedStyle({
301-        width: '300px',
302-      });
303-    });
304-
305-    it('support template string return from the callback', () => {
306-      const finalTheme = createTheme({
307-        components: {
308-          MuiButton: {
309:            styleOverrides: {
310-              root: () => `
311-                width: 300px;
312-              `,
313-            },
314-          },
315-        },
316-      });
317-      const { container } = render(
318-        <ThemeProvider theme={finalTheme}>
319-          <Button>Hello</Button>
320-        </ThemeProvider>,
321-      );
322-      expect(container.firstChild).toHaveComputedStyle({
323-        width: '300px',
324-      });
325-    });
326-
327-    it('works with sx', () => {
328-      const finalTheme = createTheme({
329-        components: {
330-          MuiButton: {
331:            styleOverrides: {
332-              root: ({ theme }) =>
333-                theme.unstable_sx({
334-                  pt: 10,
335-                }),
336-              icon: ({ ownerState, theme }) => [
337-                ownerState.color === 'primary' &&
338-                  theme.unstable_sx({
339-                    mr: 10,
340-                  }),
341-              ],
342-            },
343-          },
344-        },
345-      });
346-      const { container } = render(
347-        <ThemeProvider theme={finalTheme}>
348-          <Button startIcon="✅">Hello</Button>
349-        </ThemeProvider>,
350-      );
351-      expect(container.firstChild).toHaveComputedStyle({
352-        paddingTop: '80px',
353-      });
354-      expect(container.firstChild.firstChild).toHaveComputedStyle({
355-        marginRight: '80px',
356-      });
357-    });
358-  });
359-
360-  it('does not spread `sx` prop to DOM', () => {
361-    const styled = createStyled({});

~~~

#### 6. bash

~~~
cd /testbed/packages/mui-material/src && sed -n 95,215p ImageListItemBar/ImageListItemBar.js; echo =====MENU; sed -n 25,75p Menu/Menu.js; sed -n 80,225p Menu/Menu.js; echo ====TP; sed -n 20,275p TablePagination/TablePagination.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
  slot: 'Title',
  overridesResolver: (props, styles) => styles.title,
})(({ theme }) => {
  return {
    fontSize: theme.typography.pxToRem(16),
    lineHeight: '24px',
    textOverflow: 'ellipsis',
    overflow: 'hidden',
    whiteSpace: 'nowrap',
  };
});

const ImageListItemBarSubtitle = styled('div', {
  name: 'MuiImageListItemBar',
  slot: 'Subtitle',
  overridesResolver: (props, styles) => styles.subtitle,
})(({ theme }) => {
  return {
    fontSize: theme.typography.pxToRem(12),
    lineHeight: 1,
    textOverflow: 'ellipsis',
    overflow: 'hidden',
    whiteSpace: 'nowrap',
  };
});

const ImageListItemBarActionIcon = styled('div', {
  name: 'MuiImageListItemBar',
  slot: 'ActionIcon',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.actionIcon,
      styles[`actionIconActionPos${capitalize(ownerState.actionPosition)}`],
    ];
  },
})(({ ownerState }) => {
  return {
    ...(ownerState.actionPosition === 'left' && {
      order: -1,
    }),
  };
});

const ImageListItemBar = React.forwardRef(function ImageListItemBar(inProps, ref) {
  const props = useThemeProps({
    props: inProps,
    name: 'MuiImageListItemBar',
  });

  const {
    actionIcon,
    actionPosition = 'right',
    className,
    subtitle,
    title,
    position = 'bottom',
    ...other
  } = props;

  const ownerState = { ...props, position, actionPosition };

  const classes = useUtilityClasses(ownerState);

  return (
    <ImageListItemBarRoot
      ownerState={ownerState}
      className={clsx(classes.root, className)}
      ref={ref}
      {...other}
    >
      <ImageListItemBarTitleWrap ownerState={ownerState} className={classes.titleWrap}>
        <ImageListItemBarTitle className={classes.title}>{title}</ImageListItemBarTitle>
        {subtitle ? (
          <ImageListItemBarSubtitle className={classes.subtitle}>
            {subtitle}
          </ImageListItemBarSubtitle>
        ) : null}
      </ImageListItemBarTitleWrap>
      {actionIcon ? (
        <ImageListItemBarActionIcon ownerState={ownerState} className={classes.actionIcon}>
          {actionIcon}
        </ImageListItemBarActionIcon>
      ) : null}
    </ImageListItemBarRoot>
  );
});

ImageListItemBar.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * An IconButton element to be used as secondary action target
   * (primary action target is the item itself).
   */
  actionIcon: PropTypes.node,
  /**
   * Position of secondary action IconButton.
   * @default 'right'
   */
  actionPosition: PropTypes.oneOf(['left', 'right']),
  /**
   * @ignore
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
   * Position of the title bar.
   * @default 'bottom'
   */
  position: PropTypes.oneOf(['below', 'bottom', 'top']),
=====MENU

const useUtilityClasses = (ownerState) => {
  const { classes } = ownerState;

  const slots = {
    root: ['root'],
    paper: ['paper'],
    list: ['list'],
  };

  return composeClasses(slots, getMenuUtilityClass, classes);
};

const MenuRoot = styled(Popover, {
  shouldForwardProp: (prop) => rootShouldForwardProp(prop) || prop === 'classes',
  name: 'MuiMenu',
  slot: 'Root',
  overridesResolver: (props, styles) => styles.root,
})({});

export const MenuPaper = styled(PopoverPaper, {
  name: 'MuiMenu',
  slot: 'Paper',
  overridesResolver: (props, styles) => styles.paper,
})({
  // specZ: The maximum height of a simple menu should be one or more rows less than the view
  // height. This ensures a tappable area outside of the simple menu with which to dismiss
  // the menu.
  maxHeight: 'calc(100% - 96px)',
  // Add iOS momentum scrolling for iOS < 13.0
  WebkitOverflowScrolling: 'touch',
});

const MenuMenuList = styled(MenuList, {
  name: 'MuiMenu',
  slot: 'List',
  overridesResolver: (props, styles) => styles.list,
})({
  // We disable the focus ring for mouse, touch and keyboard users.
  outline: 0,
});

const Menu = React.forwardRef(function Menu(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiMenu' });

  const {
    autoFocus = true,
    children,
    className,
    disableAutoFocusItem = false,
    MenuListProps = {},
    transitionDuration = 'auto',
    TransitionProps: { onEntering, ...TransitionProps } = {},
    variant = 'selectedMenu',
    slots = {},
    slotProps = {},
    ...other
  } = props;

  const theme = useTheme();
  const isRtl = theme.direction === 'rtl';

  const ownerState = {
    ...props,
    autoFocus,
    disableAutoFocusItem,
    MenuListProps,
    onEntering,
    PaperProps,
    transitionDuration,
    TransitionProps,
    variant,
  };

  const classes = useUtilityClasses(ownerState);

  const autoFocusItem = autoFocus && !disableAutoFocusItem && open;

  const menuListActionsRef = React.useRef(null);

  const handleEntering = (element, isAppearing) => {
    if (menuListActionsRef.current) {
      menuListActionsRef.current.adjustStyleForScrollbar(element, theme);
    }

    if (onEntering) {
      onEntering(element, isAppearing);
    }
  };

  const handleListKeyDown = (event) => {
    if (event.key === 'Tab') {
      event.preventDefault();

      if (onClose) {
        onClose(event, 'tabKeyDown');
      }
    }
  };

  /**
   * the index of the item should receive focus
   * in a `variant="selectedMenu"` it's the first `selected` item
   * otherwise it's the very first item.
   */
  let activeItemIndex = -1;
  // since we inject focus related props into children we have to do a lookahead
  // to check if there is a `selected` item. We're looking for the last `s
...[449 characters omitted]...
 );
      }
    }

    if (!child.props.disabled) {
      if (variant === 'selectedMenu' && child.props.selected) {
        activeItemIndex = index;
      } else if (activeItemIndex === -1) {
        activeItemIndex = index;
      }
    }
  });

  const PaperSlot = slots.paper ?? MenuPaper;
  const paperExternalSlotProps = slotProps.paper ?? PaperProps;

  const rootSlotProps = useSlotProps({
    elementType: slots.root,
    externalSlotProps: slotProps.root,
    ownerState,
    className: [classes.root, className],
  });

  const paperSlotProps = useSlotProps({
    elementType: PaperSlot,
    externalSlotProps: paperExternalSlotProps,
    ownerState,
    className: classes.paper,
  });

  return (
    <MenuRoot
      onClose={onClose}
      anchorOrigin={{
        vertical: 'bottom',
        horizontal: isRtl ? 'right' : 'left',
      }}
      transformOrigin={isRtl ? RTL_ORIGIN : LTR_ORIGIN}
      slots={{
        paper: PaperSlot,
        root: slots.root,
      }}
      slotProps={{
        root: rootSlotProps,
        paper: paperSlotProps,
      }}
      open={open}
      ref={ref}
      transitionDuration={transitionDuration}
      TransitionProps={{ onEntering: handleEntering, ...TransitionProps }}
      ownerState={ownerState}
      {...other}
      classes={PopoverClasses}
    >
      <MenuMenuList
        onKeyDown={handleListKeyDown}
        actions={menuListActionsRef}
        autoFocus={autoFocus && (activeItemIndex === -1 || disableAutoFocusItem)}
        autoFocusItem={autoFocusItem}
        variant={variant}
        {...MenuListProps}
        className={clsx(classes.list, MenuListProps.className)}
      >
        {children}
      </MenuMenuList>
    </MenuRoot>
  );
});

Menu.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * An HTML element, or a function that returns one.
====TP
  slot: 'Root',
  overridesResolver: (props, styles) => styles.root,
})(({ theme }) => ({
  overflow: 'auto',
  color: (theme.vars || theme).palette.text.primary,
  fontSize: theme.typography.pxToRem(14),
  // Increase the specificity to override TableCell.
  '&:last-child': {
    padding: 0,
  },
}));

const TablePaginationToolbar = styled(Toolbar, {
  name: 'MuiTablePagination',
  slot: 'Toolbar',
  overridesResolver: (props, styles) => ({
    [`& .${tablePaginationClasses.actions}`]: styles.actions,
    ...styles.toolbar,
  }),
})(({ theme }) => ({
  minHeight: 52,
  paddingRight: 2,
  [`${theme.breakpoints.up('xs')} and (orientation: landscape)`]: {
    minHeight: 52,
  },
  [theme.breakpoints.up('sm')]: {
    minHeight: 52,
    paddingRight: 2,
  },
  [`& .${tablePaginationClasses.actions}`]: {
    flexShrink: 0,
    marginLeft: 20,
  },
}));

const TablePaginationSpacer = styled('div', {
  name: 'MuiTablePagination',
  slot: 'Spacer',
  overridesResolver: (props, styles) => styles.spacer,
})({
  flex: '1 1 100%',
});

const TablePaginationSelectLabel = styled('p', {
  name: 'MuiTablePagination',
  slot: 'SelectLabel',
  overridesResolver: (props, styles) => styles.selectLabel,
})(({ theme }) => ({
  ...theme.typography.body2,
  flexShrink: 0,
}));

const TablePaginationSelect = styled(Select, {
  name: 'MuiTablePagination',
  slot: 'Select',
  overridesResolver: (props, styles) => ({
    [`& .${tablePaginationClasses.selectIcon}`]: styles.selectIcon,
    [`& .${tablePaginationClasses.select}`]: styles.select,
    ...styles.input,
    ...styles.selectRoot,
  }),
})({
  color: 'inherit',
  fontSize: 'inherit',
  flexShrink: 0,
  marginRight: 32,
  marginLeft: 8,
  [`& .${tablePaginationClasses.select}`]: {
    paddingLeft: 8,
    paddingRight: 24,
    textAlign: 'right',
    textAlignLast: 'right', // Align <select> on Chrome.
  },
});

const TablePaginationMenuItem = styled(MenuItem, {
  name: 'MuiTablePagination',
  slot: 'MenuItem',
  overridesResolver: (props, styles) => styles.menuItem,
})({});

const TablePaginationDisplayedRows = styled('p', {
  name: 'MuiTablePagination',
  slot: 'DisplayedRows',
  overridesResolver: (props, styles) => styles.displayedRows,
})(({ theme }) => ({
  ...theme.typography.body2,
  flexShrink: 0,
}));

function defaultLabelDisplayedRows({ from, to, count }) {
  return `${from}–${to} of ${count !== -1 ? count : `more than ${to}`}`;
}

function defaultGetAriaLabel(type) {
  return `Go to ${type} page`;
}

const useUtilityClasses = (ownerState) => {
  const { classes } = ownerState;
  const slots = {
    root: ['root'],
    toolbar: ['toolbar'],
    spacer: ['spacer'],
    selectLabel: ['selectLabel'],
    select: ['select'],
    input: ['input'],
    selectIcon: ['selectIcon'],
    menuItem: ['menuItem'],
    displayedRows: ['displayedRows'],
    actions: ['actions'],
  };

  return composeClasses(slots, getTablePaginationUtilityClass, classes);
};

/**
 * A `TableCell` based component for placing inside `TableFooter` for pagination.
 */
const TablePagination = React.forwardRef(function TablePagination(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTablePagination' });
  const {
    ActionsComponent = TablePaginationActions,
    backIconButtonProps,
    className,
    colSpan: colSpanProp,
    component = TableCell,
    count,
    getItemAriaLabel = defaultGetAriaLabel,
    labelDisplayedRows = defaultLabelDisplayedRows,
    labelRowsPerPage = 'Rows per page:',
    nextIconButtonProps,
    onPageChange,
    onRowsPerPageChange,
    page,
    rowsPerPage,
    rowsPerPageOptions = [10, 25, 50, 100],
    SelectProps = {},
    showFirstButton = false,
    showLastButton = false,
    ...other
  } = props;

  const ownerState = props;
  const classes = useUtilityClasses(ownerState);

  const MenuItemComponent = SelectProps.native ? 'option' : TablePaginationMenuItem;

  let colSpan;
  if (component === TableCell || component === 'td') {
    colSpan = colSpanProp || 1000; // col-span over everything
  }

  const selectId = useId(SelectProps.id);
  const labelId = useId(SelectProps.labelId);

  const getLabelDisplayedRowsTo = () => {
    if (count === -1) {
      return (page + 1) * rowsPerPage;
    }
    return rowsPerPage === -1 ? count : Math.min(count, (page + 1) * rowsPerPage);
  };

  return (
    <TablePaginationRoot
      colSpan={colSpan}
      ref={ref}
      as={component}
      ownerState={ownerState}
      className={clsx(classes.root, className)}
      {...other}
    >
      <TablePaginationToolbar className={classes.toolbar}>
        <TablePaginationSpacer className={classes.spacer} />
        {rowsPerPageOptions.length > 1 && (
          <TablePaginationSelectLabel className={classes.selectLabel} id={labelId}>
            {labelRowsPerPage}
          </TablePaginationSelectLabel>
        )}

        {rowsPerPageOptions.length > 1 && (
          <TablePaginationSelect
            variant="standard"
            {...(!SelectProps.variant && { input: <InputBase /> })}
            value={rowsPerPage}
            onChange={onRowsPerPageChange}
            id={selectId}
            labelId={labelId}
            {...SelectProps}
            classes={{
              ...SelectProps.classes,
              // TODO v5 remove `classes.input`
              root: clsx(classes.input, classes.selectRoot, (SelectProps.classes || {}).root),
              select: clsx(classes.select, (SelectProps.classes || {}).select),
              // TODO v5 remove `selectIcon`
              icon: clsx(classes.selectIcon, (SelectProps.classes || {}).icon),
            }}
          >
            {rowsPerPageOptions.map((rowsPerPageOption) => (
              <MenuItemComponent
                {...(!isHostComponent(MenuItemComponent) && {
                  ownerState,
                })}
                className={classes.menuItem}
                key={rowsPerPageOption.label ? rowsPerPageOption.label : rowsPerPageOption}
                value={rowsPerPageOption.value ? rowsPerPageOption.value : rowsPerPageOption}
              >
                {rowsPerPageOption.label ? rowsPerPageOption.label : rowsPerPageOption}
              </MenuItemComponent>
            ))}
          </TablePaginationSelect>
        )}

        <TablePaginationDisplayedRows className={classes.displayedRows}>
          {labelDisplayedRows({
            from: count === 0 ? 0 : page * rowsPerPage + 1,
            to: getLabelDisplayedRowsTo(),
            count: count === -1 ? -1 : count,
            page,
          })}
        </TablePaginationDisplayedRows>
        <ActionsComponent
          className={classes.actions}
          backIconButtonProps={backIconButtonProps}
          count={count}
          nextIconButtonProps={nextIconButtonProps}
          onPageChange={onPageChange}
          page={page}
          rowsPerPage={rowsPerPage}
          showFirstButton={showFirstButton}
          showLastButton={showLastButton}
          getItemAriaLabel={getItemAriaLabel}
        />
      </TablePaginationToolbar>
    </TablePaginationRoot>
  );
});

TablePagination.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The component used for displaying the actions.
   * Either a string to use a HTML element or a component.
   * @default TablePaginationActions
   */
  ActionsComponent: PropTypes.elementType,
  /**
   * Props applied to the back arrow [`IconButton`](/material-ui/api/icon-button/) component.
   */
  backIconButtonProps: PropTypes.object,
  /**
   * Override or extend the styles applied to the component.
   */

~~~

#### 7. bash

~~~
cd /testbed/packages/mui-material/src && cat Popper/Popper.tsx | sed -n 1,125p; echo ====TR; sed -n 65,330p ButtonBase/TouchRipple.js; echo ===Snack; sed -n 95,185p Snackbar/Snackbar.js; sed -n 488,515p Tabs/Tabs.js; cat ../../mui-types/package.json | head -5; grep -n "MuiPopper\|MuiTouchRipple\|MuiImageListItemBar\|MuiTablePagination\|MuiMenu\b" styles/*.d.ts; cat styles/overrides.d.ts | sed -n 110,150p; ls */*.test.* | grep -i "ImageListItemBar\|TablePagination\|Menu/\|Popper\|TouchRipple"
~~~

**Result 7**

~~~
exit code 0, 0.2s
'use client';
import { Popper as BasePopper, PopperProps as BasePopperProps } from '@mui/base/Popper';
import { Direction, SxProps, useThemeWithoutDefault as useTheme } from '@mui/system';
import { HTMLElementType, refType } from '@mui/utils';
import PropTypes from 'prop-types';
import * as React from 'react';
import { styled, Theme, useThemeProps } from '../styles';

export type PopperProps = Omit<BasePopperProps, 'direction'> & {
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component?: React.ElementType;
  /**
   * The components used for each slot inside the Popper.
   * Either a string to use a HTML element or a component.
   * @default {}
   */
  components?: {
    Root?: React.ElementType;
  };
  /**
   * The props used for each slot inside the Popper.
   * @default {}
   */
  componentsProps?: BasePopperProps['slotProps'];
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
};

const PopperRoot = styled(BasePopper, {
  name: 'MuiPopper',
  slot: 'Root',
  overridesResolver: (props, styles) => styles.root,
})({});

/**
 *
 * Demos:
 *
 * - [Autocomplete](https://mui.com/material-ui/react-autocomplete/)
 * - [Menu](https://mui.com/material-ui/react-menu/)
 * - [Popper](https://mui.com/material-ui/react-popper/)
 *
 * API:
 *
 * - [Popper API](https://mui.com/material-ui/api/popper/)
 */
const Popper = React.forwardRef(function Popper(
  inProps: PopperProps,
  ref: React.ForwardedRef<HTMLDivElement>,
) {
  const theme = useTheme<{ direction?: Direction }>();
  const props = useThemeProps({
    props: inProps,
    name: 'MuiPopper',
  });

  const {
    anchorEl,
    component,
    components,
    componentsProps,
    container,
    disablePortal,
    keepMounted,
    modifiers,
    open,
    placement,
    popperOptions,
    popperRef,
    transition,
    slots,
    slotProps,
    ...other
  } = props;

  const RootComponent = slots?.root ?? components?.Root;
  const otherProps = {
    anchorEl,
    container,
    disablePortal,
    keepMounted,
    modifiers,
    open,
    placement,
    popperOptions,
    popperRef,
    transition,
    ...other,
  };
  return (
    <PopperRoot
      as={component}
      direction={theme?.direction}
      slots={{ root: RootComponent }}
      slotProps={slotProps ?? componentsProps}
      {...otherProps}
      ref={ref}
    />
  );
}) as React.ForwardRefExoticComponent<PopperProps & React.RefAttributes<HTMLDivElement>>;

Popper.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * An HTML element, [virtualElement](https://popper.js.org/docs/v2/virtual-elements/),
   * or a function that returns either.
   * It's used to set the position of the popper.
   * The return value will passed as the reference object of the Popper instance.
   */
  anchorEl: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    HTMLElementType,
    PropTypes.object,
    PropTypes.func,
  ]),
  /**
   * Popper render function or node.
   */
====TR

// This `styled()` function invokes keyframes. `styled-components` only supports keyframes
// in string templates. Do not convert these styles in JS object as it will break.
export const TouchRippleRipple = styled(Ripple, {
  name: 'MuiTouchRipple',
  slot: 'Ripple',
})`
  opacity: 0;
  position: absolute;

  &.${touchRippleClasses.rippleVisible} {
    opacity: 0.3;
    transform: scale(1);
    animation-name: ${enterKeyframe};
    animation-duration: ${DURATION}ms;
    animation-timing-function: ${({ theme }) => theme.transitions.easing.easeInOut};
  }

  &.${touchRippleClasses.ripplePulsate} {
    animation-duration: ${({ theme }) => theme.transitions.duration.shorter}ms;
  }

  & .${touchRippleClasses.child} {
    opacity: 1;
    display: block;
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background-color: currentColor;
  }

  & .${touchRippleClasses.childLeaving} {
    opacity: 0;
    animation-name: ${exitKeyframe};
    animation-duration: ${DURATION}ms;
    animation-timing-function: ${({ theme }) => theme.transitions.easing.easeInOut};
  }

  & .${touchRippleClasses.childPulsate} {
    position: absolute;
    /* @noflip */
    left: 0px;
    top: 0;
    animation-name: ${pulsateKeyframe};
    animation-duration: 2500ms;
    animation-timing-function: ${({ theme }) => theme.transitions.easing.easeInOut};
    animation-iteration-count: infinite;
    animation-delay: 200ms;
  }
`;

/**
 * @ignore - internal component.
 *
 * TODO v5: Make private
 */
const TouchRipple = React.forwardRef(function TouchRipple(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTouchRipple' });

  const { center: centerProp = false, classes = {}, className, ...other } = props;
  const [ripples, setRipples] = React.useState([]);
  const nextKey = React.useRef(0);
  const rippleCallback = React.useRef(null);

  React.useEffect(() => {
    if (rippleCallback.current) {
      rippleCallback.current();
      rippleCallback.current = null;
    }
  }, [ripples]);

  // Used to filter out mouse emulated events on mobile.
  const ignoringMouseDown = React.useRef(false);
  // We use a timer in order to only show the ripples for touch "click" like events.
  // We don't want to display the ripple for touch scroll events.
  const startTimer = React.useRef(0);

  // This is the hook called once the previous timeout is ready.
  const startTimerCommit = React.useRef(null);
  const container = React.useRef(null);

  React.useEffect(() => {
    return () => {
      if (startTimer.current) {
        clearTimeout(startTimer.current);
      }
    };
  }, []);

  const startCommit =
...[2314 characters omitted]...
;
      }

      if (center) {
        rippleSize = Math.sqrt((2 * rect.width ** 2 + rect.height ** 2) / 3);

        // For some reason the animation is broken on Mobile Chrome if the size is even.
        if (rippleSize % 2 === 0) {
          rippleSize += 1;
        }
      } else {
        const sizeX =
          Math.max(Math.abs((element ? element.clientWidth : 0) - rippleX), rippleX) * 2 + 2;
        const sizeY =
          Math.max(Math.abs((element ? element.clientHeight : 0) - rippleY), rippleY) * 2 + 2;
        rippleSize = Math.sqrt(sizeX ** 2 + sizeY ** 2);
      }

      // Touche devices
      if (event?.touches) {
        // check that this isn't another touchstart due to multitouch
        // otherwise we will only clear a single timer when unmounting while two
        // are running
        if (startTimerCommit.current === null) {
          // Prepare the ripple effect.
          startTimerCommit.current = () => {
            startCommit({ pulsate, rippleX, rippleY, rippleSize, cb });
          };
          // Delay the execution of the ripple effect.
          startTimer.current = setTimeout(() => {
            if (startTimerCommit.current) {
              startTimerCommit.current();
              startTimerCommit.current = null;
            }
          }, DELAY_RIPPLE); // We have to make a tradeoff with this value.
        }
      } else {
        startCommit({ pulsate, rippleX, rippleY, rippleSize, cb });
      }
    },
    [centerProp, startCommit],
  );

  const pulsate = React.useCallback(() => {
    start({}, { pulsate: true });
  }, [start]);

  const stop = React.useCallback((event, cb) => {
    clearTimeout(startTimer.current);

    // The touch interaction occurs too quickly.
    // We still want to show ripple effect.
    if (event?.type === 'touchend' && startTimerCommit.current) {
      startTimerCommit.current();
      startTimerCommit.current = null;
      startTimer.current = setTimeout(() => {
        stop(event, cb);
      });
      return;
    }

    startTimerCommit.current = null;

    setRipples((oldRipples) => {
      if (oldRipples.length > 0) {
        return oldRipples.slice(1);
      }
      return oldRipples;
    });
    rippleCallback.current = cb;
  }, []);

  React.useImperativeHandle(
    ref,
    () => ({
      pulsate,
      start,
      stop,
    }),
    [pulsate, start, stop],
  );

  return (
    <TouchRippleRoot
      className={clsx(touchRippleClasses.root, classes.root, className)}
      ref={container}
      {...other}
    >
      <TransitionGroup component={null} exit>
        {ripples}
      </TransitionGroup>
    </TouchRippleRoot>
  );
});

TouchRipple.propTypes = {
  /**
   * If `true`, the ripple starts at the center of the component
   * rather than at the point of interaction.
   */
  center: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
===Snack
    onClose,
    onFocus,
    onMouseEnter,
    onMouseLeave,
    open,
    resumeHideDuration,
    TransitionComponent = Grow,
    transitionDuration = defaultTransitionDuration,
    TransitionProps: { onEnter, onExited, ...TransitionProps } = {},
    ...other
  } = props;

  const ownerState = {
    ...props,
    anchorOrigin: { vertical, horizontal },
    autoHideDuration,
    disableWindowBlurListener,
    TransitionComponent,
    transitionDuration,
  };

  const classes = useUtilityClasses(ownerState);

  const { getRootProps, onClickAway } = useSnackbar({ ...ownerState });

  const [exited, setExited] = React.useState(true);

  const rootProps = useSlotProps({
    elementType: SnackbarRoot,
    getSlotProps: getRootProps,
    externalForwardedProps: other,
    ownerState,
    additionalProps: {
      ref,
    },
    className: [classes.root, className],
  });

  const handleExited = (node) => {
    setExited(true);

    if (onExited) {
      onExited(node);
    }
  };

  const handleEnter = (node, isAppearing) => {
    setExited(false);

    if (onEnter) {
      onEnter(node, isAppearing);
    }
  };

  // So we only render active snackbars.
  if (!open && exited) {
    return null;
  }

  return (
    <ClickAwayListener onClickAway={onClickAway} {...ClickAwayListenerProps}>
      <SnackbarRoot {...rootProps}>
        <TransitionComponent
          appear
          in={open}
          timeout={transitionDuration}
          direction={vertical === 'top' ? 'down' : 'up'}
          onEnter={handleEnter}
          onExited={handleExited}
          {...TransitionProps}
        >
          {children || <SnackbarContent message={message} action={action} {...ContentProps} />}
        </TransitionComponent>
      </SnackbarRoot>
    </ClickAwayListener>
  );
});

Snackbar.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The action to display. It renders after the message, at the end of the snackbar.
   */
  action: PropTypes.node,
  /**
   * The anchor of the `Snackbar`.
   * On smaller screens, the component grows to occupy all the available width,
   * the horizontal alignment is ignored.
    moveTabsScroll(getScrollSize());
  };

  // TODO Remove <ScrollbarSize /> as browser support for hiding the scrollbar
  // with CSS improves.
  const handleScrollbarSizeChange = React.useCallback((scrollbarWidth) => {
    setScrollerStyle({
      overflow: null,
      scrollbarWidth,
    });
  }, []);

  const getConditionalElements = () => {
    const conditionalElements = {};

    conditionalElements.scrollbarSizeListener = scrollable ? (
      <TabsScrollbarSize
        onChange={handleScrollbarSizeChange}
        className={clsx(classes.scrollableX, classes.hideScrollbar)}
      />
    ) : null;

    const scrollButtonsActive = displayStartScroll || displayEndScroll;
    const showScrollButtons =
      scrollable && ((scrollButtons === 'auto' && scrollButtonsActive) || scrollButtons === true);

    conditionalElements.scrollButtonStart = showScrollButtons ? (
      <ScrollButtonComponent
{
  "name": "@mui/types",
  "version": "7.2.4",
  "private": false,
  "author": "MUI Team",
styles/components.d.ts:246:  MuiImageListItemBar?: {
styles/components.d.ts:247:    defaultProps?: ComponentsProps['MuiImageListItemBar'];
styles/components.d.ts:248:    styleOverrides?: ComponentsOverrides<Theme>['MuiImageListItemBar'];
styles/components.d.ts:249:    variants?: ComponentsVariants['MuiImageListItemBar'];
styles/components.d.ts:331:  MuiMenu?: {
styles/components.d.ts:332:    defaultProps?: ComponentsProps['MuiMenu'];
styles/components.d.ts:333:    styleOverrides?: ComponentsOverrides<Theme>['MuiMenu'];
styles/components.d.ts:334:    variants?: ComponentsVariants['MuiMenu'];
styles/components.d.ts:381:  MuiPopper?: {
styles/components.d.ts:382:    defaultProps?: ComponentsProps['MuiPopper'];
styles/components.d.ts:532:  MuiTablePagination?: {
styles/components.d.ts:533:    defaultProps?: ComponentsProps['MuiTablePagination'];
styles/components.d.ts:534:    styleOverrides?: ComponentsOverrides<Theme>['MuiTablePagination'];
styles/components.d.ts:535:    variants?: ComponentsVariants['MuiTablePagination'];
styles/components.d.ts:577:  MuiTouchRipple?: {
styles/components.d.ts:578:    defaultProps?: ComponentsProps['MuiTouchRipple'];
styles/components.d.ts:579:    styleOverrides?: ComponentsOverrides<Theme>['MuiTouchRipple'];
styles/components.d.ts:580:    variants?: ComponentsVariants['MuiTouchRipple'];
styles/overrides.d.ts:192:  MuiImageListItemBar: ImageListItemBarClassKey;
styles/overrides.d.ts:207:  MuiMenu: MenuClassKey;
styles/overrides.d.ts:246:  MuiTablePagination: TablePaginationClassKey;
styles/overrides.d.ts:255:  MuiTouchRipple: TouchRippleClassKey;
styles/props.d.ts:174:  MuiImageListItemBar: ImageListItemBarProps;
styles/props.d.ts:191:  MuiMenu: MenuProps;
styles/props.d.ts:201:  MuiPopper: PopperProps;
styles/props.d.ts:233:  MuiTablePagination: TablePaginationProps;
styles/props.d.ts:242:  MuiTouchRipple: TouchRippleProps;
import { TextFieldClassKey } from '../TextField';
import { ToggleButtonClassKey } from '../ToggleButton';
import { ToggleButtonGroupClassKey } from '../ToggleButtonGroup';
import { ToolbarClassKey } from '../Toolbar';
import { TooltipClassKey } from '../Tooltip';
import { TouchRippleClassKey } from '../ButtonBase/TouchRipple';
import { TypographyClassKey } from '../Typography';

export type OverridesStyleRules<
  ClassKey extends string = string,
  ComponentName = keyof ComponentsPropsList,
  Theme = unknown,
> = Record<
  ClassKey,
  | CSSInterpolation
  | ((
      // Record<string, unknown> is for other props that the slot receive internally
      // Documenting all ownerStates could be a huge work, let's wait until we have a real needs from developers.
      props: (ComponentName extends keyof ComponentsPropsList
        ? { ownerState: ComponentsPropsList[ComponentName] & Record<string, unknown> }
        : {}) & { theme: Theme } & Record<string, unknown>,
    ) => CSSInterpolation)
>;

export type ComponentsOverrides<Theme = unknown> = {
  [Name in keyof ComponentNameToClassKey]?: Partial<
    OverridesStyleRules<ComponentNameToClassKey[Name], Name, Theme>
  >;
} & {
  MuiCssBaseline?: CSSObject | string | ((theme: Theme) => CSSInterpolation);
};

export interface ComponentNameToClassKey {
  MuiAlert: AlertClassKey;
  MuiAlertTitle: AlertTitleClassKey;
  MuiAppBar: AppBarClassKey;
  MuiAutocomplete: AutocompleteClassKey;
  MuiAvatar: AvatarClassKey;
  MuiAvatarGroup: AvatarGroupClassKey;
  MuiBackdrop: BackdropClassKey;
  MuiBadge: BadgeClassKey;
ButtonBase/TouchRipple.test.js
ImageListItemBar/ImageListItemBar.test.js
Menu/Menu.test.js
Popper/Popper.test.js
TablePagination/TablePagination.test.js

~~~

#### 8. bash

~~~
cd /testbed/packages/ && sed -n 200,225p mui-material-next/src/Tabs/Tabs.js; sed -n 270,470p mui-material-next/src/Tabs/Tabs.js; cat mui-material-next/src/Tabs/TabsList.js; sed -n 110,290p mui-material-next/src/ButtonBase/TouchRipple.tsx; sed -n 235,275p mui-material-next/src/Input/Input.js; sed -n 140,200p mui-joy/src/Menu/Menu.tsx; ls mui-material-next/src/Tabs mui-material-next/src/ButtonBase
~~~

**Result 8**

~~~
exit code 0, 0.2s
  const size = vertical ? 'height' : 'width';

  const { contextValue: tabsContextValue } = useTabs({
    ...props,
    direction: theme.direction ?? 'ltr',
  });

  const ownerState = {
    ...props,
    component,
    allowScrollButtonsMobile,
    indicatorColor,
    orientation,
    vertical,
    scrollButtons,
    textColor,
    variant,
    visibleScrollbar,
    fixed: !scrollable,
    hideScrollbar: scrollable && !visibleScrollbar,
    scrollableX: scrollable && !vertical,
    scrollableY: scrollable && vertical,
    centered: centered && !scrollable,
    scrollButtonsHideMobile: !allowScrollButtonsMobile,
  };

      tabsMeta = {
        clientWidth: tabsNode.clientWidth,
        scrollLeft: tabsNode.scrollLeft,
        scrollTop: tabsNode.scrollTop,
        scrollLeftNormalized: getNormalizedScrollLeft(tabsNode, theme.direction),
        scrollWidth: tabsNode.scrollWidth,
        top: rect.top,
        bottom: rect.bottom,
        left: rect.left,
        right: rect.right,
      };
    }

    let tabMeta;
    if (tabsNode && value !== null) {
      const currentChildren = tabListRef.current.children;

      if (currentChildren.length > 0) {
        const tab = currentChildren[valueToIndex.get(value)];
        if (process.env.NODE_ENV !== 'production') {
          if (!tab) {
            console.error(
              [
                `MUI: The \`value\` provided to the Tabs component is invalid.`,
                `None of the Tabs' children match with "${value}".`,
                valueToIndex.keys
                  ? `You can provide one of the following values: ${Array.from(
                      valueToIndex.keys(),
                    ).join(', ')}.`
                  : null,
              ].join('\n'),
            );
          }
        }
        tabMeta = tab ? tab.getBoundingClientRect() : null;

        if (process.env.NODE_ENV !== 'production') {
          if (
            process.env.NODE_ENV !== 'test' &&
            !warnedOnceTabPresent &&
            tabMeta &&
            tabMeta.width === 0 &&
            tabMeta.height === 0
          ) {
            tabsMeta = null;
            console.error(
              [
                'MUI: The `value` provided to the Tabs component is invalid.',
                `The Tab with this \`value\` ("${value}") is not part of the document layout.`,
                "Make sure the tab item is present in the document or that it's not `display: none`.",
              ].join('\n'),
            );

            warnedOnceTabPresent = true;
          }
        }
      }
    }
    return { tabsMeta, tabMeta };
  };

  const updateIndicatorState = useEventCallback(() => {
    const { tabsMeta, tabMeta } = getTabsMeta();
    let startValue = 0;
    let startIndicator;

    if (vertical) {
      startIndicator = 'top';
      if (tabMeta && tabsMeta) {
        startValue = tabMeta.top - tabsMeta.top + tabsMeta.scrollTop;
      }
    } else {
      startIndicator = isRtl ? 'right' : 'left';
      if (tabMeta && tabsMeta) {
        const correction = isRtl
          ? tabsMeta.scrollLeftNormalized + tabsMeta.clientWidth - tabsMeta.scrollWidth
          : tabsMeta.scrollLeft;
        startValue =
          (isRtl ? -1 : 1) * (tabMeta[startIndicator] - tabsMeta[startIndicator] + correction);
      }
    }

    const newIndicatorStyle = {
      [startIndicator]: startValue,
      // May be wrong until the font is loaded.
      [size]: tabMeta ? tabMeta[size] : 0,
    };

    // IE11 support, replace with Number.isNaN
    // eslint-disable-next-line no-restricted-globals
    if (isNaN(indicatorStyle[startIndicator]) || isNaN(indicatorStyle[size])) {
      setIndicatorStyle(newIndicatorStyle);
    } else {
      const dStart = Math.abs(indicatorStyle[startIndicator] - newIndicatorStyle[startIndicator]);
      const dSize = Math.abs(indicatorStyle[size] - newIndicatorStyle[size]);

      if (dStart >= 1 || dSize >= 1) {
        setIndicatorStyle(newIndicatorStyle);
      }
    }
  });

  const scroll = (scrollValue, { animation = true } = {}) => {
    if (animation) {
      animate(scrollStart, tabsRef.current, scrollValue, {
        duration: theme.transitions.duration.standard,
      });
    } else {
      tabsRef.current[scrollStart] = scrollValue;
    }
  };

  const moveTabsScroll = (delta) => {
    let scrollValue = tabsRef.current[scrollStart];

    if (vertical) {
      scrollValue += delta;
    } else {
      scrollValue += delta * (isRtl ? -1 : 1);
      // Fix for Edge
      scrollValue *= isRtl && detectScrollType() === 'reverse' ? -1 : 1;
    }

    scroll(scrollValue);
  };

  const getScrollSize = () => {
    const containerSize = tabsRef.current[clientSize];
    let totalSize = 0;
    const currentChildren = Array.from(tabListRef.current.children);

    for (let i = 0; i < currentChildren.length; i += 1) {
      const tab = currentChildren[i];
      if (totalSize + tab[clientSize] > containerSize) {
        break;
      }
      totalSize += tab[clientSize];
    }
    return totalSize;
  };

  const handleStartScrollClick = () => {
    moveTabsScroll(-1 * getScrollSize());
  };

  const handleEndScrollClick = () => {
    moveTabsScroll(getScrollSize());
  };

  // TODO Remove <ScrollbarSize /> as browser support for hiding the scrollbar
  // with CSS improves.
  const handleScrollbarSizeChange = React.useCallback((scrollbarWidth) => {
    setScrollerStyle({
      overflow: null,
      scrollbarWidth,
    });
  }, []);

  const getConditionalElements = () => {
    const conditionalElements = {};

    conditionalElements.scrollbarSizeListener = scrollable ? (
      <TabsScrollbarSize
        onChange={handleScrollbarSizeChange}
        className={clsx(classes.scrollableX, classes.hideScrollbar)}
      />
    ) : null;

    const scrollButtonsActive = displayScroll.start || displayScroll.end;
    const showScrollButtons =
      scrollable && ((scrollButtons === 'auto' && scrollButtonsActive) || scrollButtons === true);

    conditionalElem
...[1193 characters omitted]...
xt';

const FlexContainer = styled('div', {
  name: 'MuiTabs',
  slot: 'FlexContainer',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;
    return [
      styles.flexContainer,
      ownerState.vertical && styles.flexContainerVertical,
      ownerState.centered && styles.centered,
    ];
  },
})(({ ownerState }) => ({
  display: 'flex',
  ...(ownerState.vertical && {
    flexDirection: 'column',
  }),
  ...(ownerState.centered && {
    justifyContent: 'center',
  }),
}));

/**
 * @ignore - internal component.
 */
const TabsList = React.forwardRef((props, ref) => {
  const { variant, indicator, textColor, children, ...other } = props;

  const { getRootProps, contextValue } = useTabsList({ ...props, rootRef: ref });

  const tabsListContextValue = React.useMemo(
    () => ({
      indicator,
      textColor,
      fullWidth: variant === 'fullWidth',
    }),
    [indicator, textColor, variant],
  );

  return (
    <TabsListProvider value={contextValue}>
      <TabsListContext.Provider value={tabsListContextValue}>
        <FlexContainer {...other} {...getRootProps()}>
          {children}
        </FlexContainer>
      </TabsListContext.Provider>
    </TabsListProvider>
  );
});

TabsList.propTypes = {
  children: PropTypes.node,
  indicator: PropTypes.node,
  textColor: PropTypes.oneOf(['primary', 'secondary']),
  variant: PropTypes.oneOf(['fullWidth', 'scrollable', 'standard']),
};

export default TabsList;
  const startTimerCommit = React.useRef<(() => void) | null>(null);
  const container = React.useRef<HTMLSpanElement>(null);

  React.useEffect(() => {
    return () => {
      clearTimeout(startTimer.current);
    };
  }, []);

  const startCommit = React.useCallback(
    (params: { rippleX: number; rippleY: number; rippleSize: number; cb: () => void }) => {
      const { rippleX, rippleY, rippleSize, cb } = params;

      setRipples((oldRipples) => [
        ...oldRipples,
        <TouchRippleRipple
          key={nextKey.current}
          classes={{
            ripple: clsx(classes.ripple, touchRippleClasses.ripple),
            rippleVisible: clsx(classes.rippleVisible, touchRippleClasses.rippleVisible),
            child: clsx(classes.child, touchRippleClasses.child),
            childLeaving: clsx(classes.childLeaving, touchRippleClasses.childLeaving),
          }}
          timeout={DURATION}
          rippleX={rippleX}
          rippleY={rippleY}
          rippleSize={rippleSize}
        />,
      ]);
      nextKey.current += 1;
      rippleCallback.current = cb;
    },
    [classes],
  );

  const start = React.useCallback<TouchRippleActions['start']>(
    (event, options = {}, cb = () => {}) => {
      const {
        center = centerProp,
        // @ts-ignore For test purposes
        fakeElement = false,
      } = options;

      if (event?.type === 'mousedown' && ignoringMouseDown.current) {
        ignoringMouseDown.current = false;
        return;
      }

      if (event?.type === 'touchstart') {
        ignoringMouseDown.current = true;
      }

      const element = fakeElement ? null : container.current;
      const rect = element
        ? element.getBoundingClientRect()
        : {
            width: 0,
            height: 0,
            left: 0,
            top: 0,
          };

      // Get the size of the ripple
      let rippleX: number;
      let rippleY: number;
      let rippleSize: number;

      if (
        center ||
        ((event as React.MouseEvent)?.clientX === 0 &&
          (event as React.MouseEvent)?.clientY === 0) ||
        (!(event as React.MouseEvent)?.clientX && !(event as React.TouchEvent)?.touches)
      ) {
        rippleX = Math.round(rect.width / 2);
        rippleY = Math.round(rect.height / 2);
      } else {
        const { clientX, clientY } =
          event && (event as React.TouchEvent).touches
            ? (event as React.TouchEvent).touches[0]
            : (event as React.MouseEvent);
        rippleX = Math.round(clientX - rect.left);
        rippleY = Math.round(clientY - rect.top);
      }

      if (center) {
        rippleSize = Math.max(rect.width, rect.height);

        // For some reason the animation is broken on Mobile Chrome if the size is even.
        if (rippleSize % 2 === 0) {
          rippleSize += 1;
        }
      } else {
        const sizeX =
          Math.max(Math.abs((element ? element.clientWidth : 0) - rippleX), rippleX) * 2 + 2;
        const sizeY =
          Math.max(Math.abs((element ? element.clientHeight : 0) - rippleY), rippleY) * 2 + 2;
        rippleSize = Math.sqrt(sizeX ** 2 + sizeY ** 2);
      }

      // Touche devices
      if ((event as React.TouchEvent)?.touches) {
        // check that this isn't another touchstart due to multitouch
        // otherwise we will only clear a single timer when unmounting while two
        // are running
        if (startTimerCommit.current === null) {
          // Prepare the ripple effect.
          startTimerCommit.current = () => {
            startCommit({ rippleX, rippleY, rippleSize, cb });
          };
          // Delay the execution of the ripple effect.
          startTimer.current = setTimeout(() => {
            if (startTimerCommit.current) {
              startTimerCommit.current();
              startTimerCommit.current = null;
            }
          }, DELAY_RIPPLE); // We have to make a tradeoff with this value.
        }
      } else {
        startCommit({ rippleX, rippleY, rippleSize, cb });
      }
    },
    [centerProp, startCommit],
  );

  const stop = React.useCallback<TouchRippleActions['stop']>((event, cb) => {
    clearTimeout(startTimer.current);

    // The touch interaction occurs too quickly.
    // We still want to show ripple effect.
    if (event?.type === 'touchend' && startTimerCommit.current) {
      startTimerCommit.current();
      startTimerCommit.current = null;
      startTimer.current = setTimeout(() => {
        stop(event, cb);
      });
      return;
    }

    startTimerCommit.current = null;

    setRipples((oldRipples) => {
      if (oldRipples.length > 0) {
        return oldRipples.slice(1);
      }
      return oldRipples;
    });
    rippleCallback.current = cb;
  }, []);

  React.useImperativeHandle(
    ref,
    () => ({
      start,
      stop,
    }),
    [start, stop],
  );

  return (
    <TouchRippleRoot
      className={clsx(classes.root, touchRippleClasses.root, className)}
      {...other}
      ref={container}
    >
      <TransitionGroup component={null} exit>
        {ripples}
      </TransitionGroup>
    </TouchRippleRoot>
  );
}) as React.ForwardRefExoticComponent<TouchRippleProps & React.RefAttributes<TouchRippleActions>>;

TouchRipple.propTypes = {
  /**
   * If `true`, the ripple starts at the center of the component
   * rather than at the point of interaction.
   */
  center: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
    '&:-webkit-autofill': {
      animationDuration: '5000s',
      animationName: 'mui-auto-fill',
    },
    ...(ownerState.size === 'small' && {
      paddingTop: 1,
    }),
    ...(ownerState.multiline && {
      height: 'auto',
      resize: 'none',
      padding: 0,
      paddingTop: 0,
    }),
    ...(ownerState.type === 'search' && {
      // Improve type search style.
      MozAppearance: 'textfield',
      WebkitAppearance: 'textfield',
    }),
  };
});

const InputTextarea = React.forwardRef(function TextareaInput(props, ref) {
  return <InputInput {...props} ref={ref} as={TextareaAutosize} />;
});

const Input = React.forwardRef(function Input(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiInput' });
  const {
    classes: classesProp,
    className,
    color,
    component,
    components: componentsProp = {},
    componentsProps = {},
    disableUnderline = false,
    endAdornment,
    fullWidth = false,
    hiddenLabel = false,
    size,
    slotProps,
    slots,
        name: 'offset',
        options: {
          offset: [0, 4],
        },
      },
      ...(modifiersProp || []),
    ],
    [modifiersProp],
  );

  const rootProps = useSlotProps({
    elementType: MenuRoot,
    getSlotProps: getListboxProps,
    externalForwardedProps,
    externalSlotProps: {},
    ownerState: ownerState as MenuOwnerState & ListOwnerState,
    additionalProps: {
      anchorEl: triggerElement,
      open: open && triggerElement !== null,
      disablePortal,
      keepMounted,
      modifiers,
    },
    className: classes.root,
  });

  let result = (
    <MenuProvider value={contextValue}>
      {/* If `invertedColors` is true, let the children use their default variant */}
      <VariantColorProvider variant={invertedColors ? undefined : variant} color={colorProp}>
        <GroupListContext.Provider value="menu">
          <ListProvider nested>{children}</ListProvider>
        </GroupListContext.Provider>
      </VariantColorProvider>
    </MenuProvider>
  );

  if (invertedColors) {
    result = <ColorInversionProvider variant={variant}>{result}</ColorInversionProvider>;
  }

  result = (
    <MenuRoot
      {...rootProps}
      {...(!props.slots?.root && {
        as: Popper,
        slots: {
          root: component || 'ul',
        },
      })}
    >
      {result}
    </MenuRoot>
  );

  return disablePortal ? (
    result
  ) : (
    // For portal popup, the children should not inherit color inversion from the upper parent.
    <ColorInversion.Provider value={undefined}>{result}</ColorInversion.Provider>
  );
mui-material-next/src/ButtonBase:
ButtonBase.test.tsx
ButtonBase.tsx
ButtonBase.types.ts
Ripple.test.js
Ripple.tsx
TouchRipple.test.js
TouchRipple.tsx
TouchRipple.types.ts
buttonBaseClasses.ts
index.ts
touchRippleClasses.ts
useTouchRipple.ts

mui-material-next/src/Tabs:
ScrollbarSize.js
ScrollbarSize.test.js
Tabs.d.ts
Tabs.js
Tabs.spec.tsx
Tabs.test.js
TabsList.js
TabsListContext.js
index.d.ts
index.js
tabsClasses.ts

~~~

#### 9. bash

~~~
cd /testbed/packages/mui-material/src && for f in ImageListItemBar/ImageListItemBar Menu/Menu TablePagination/TablePagination ButtonBase/TouchRipple ../../mui-material-next/src/ButtonBase/TouchRipple ../../mui-material-next/src/Tabs/Tabs; do echo "=== $f"; sed -n 1,75p $f.test.js; echo ...; tail -45 $f.test.js; done; tail -12 Tabs/Tabs.test.js
~~~

**Result 9**

~~~
exit code 0, 0.3s
=== ImageListItemBar/ImageListItemBar
import { expect } from 'chai';
import * as React from 'react';
import { createRenderer, describeConformance } from 'test/utils';
import ImageListItemBar, {
  imageListItemBarClasses as classes,
} from '@mui/material/ImageListItemBar';

describe('<ImageListItemBar />', () => {
  const { render } = createRenderer();

  describeConformance(<ImageListItemBar title="conform?" />, () => ({
    classes,
    inheritComponent: 'div',
    render,
    refInstanceof: window.HTMLDivElement,
    muiName: 'MuiImageListItemBar',
    testDeepOverrides: { slotName: 'titleWrap', slotClassName: classes.titleWrap },
    testVariantProps: { position: 'top', actionPosition: 'left' },
    skip: ['componentProp', 'componentsProp'],
  }));

  const itemData = {
    img: '/fake.png',
    title: 'Breakfast',
    author: 'jill111',
  };

  describe('props:', () => {
    describe('prop: title', () => {
      it('should render a title', () => {
        const { container } = render(<ImageListItemBar title={itemData.title} />);

        expect(container.querySelector('div')).to.have.text(itemData.title);
      });
    });

    describe('prop: subtitle', () => {
      it('should render a subtitle', () => {
        const { container } = render(<ImageListItemBar subtitle={itemData.author} />);

        expect(container.querySelector('div')).to.have.text(itemData.author);
      });
    });

    describe('prop: position', () => {
      describe('position="top"', () => {
        it('should render the positionTop class', () => {
          const { container } = render(<ImageListItemBar title="text" position="top" />);

          expect(container.querySelector('div')).to.have.class(classes.root);
          expect(container.querySelector('div')).to.have.class(classes.positionTop);
        });
      });

      describe('position="below"', () => {
        it('should render the positionBelow class', () => {
          const { container } = render(<ImageListItemBar title="text" position="below" />);

          expect(container.querySelector('div')).to.have.class(classes.root);
          expect(container.querySelector('div')).to.have.class(classes.positionBelow);
        });

        it('should render a child div with the titleWrapBelow class', () => {
          const { container } = render(<ImageListItemBar title="text" position="below" />);

          expect(container.firstChild.querySelector('div')).to.have.class(classes.titleWrap);
          expect(container.firstChild.querySelector('div')).to.have.class(classes.titleWrapBelow);
        });
      });
    });

    describe('prop: actionPosition', () => {
      it('should render a child div with the titleWrapActionPosLeft class', () => {
        const { container } = render(
          <ImageListItemBar title="text" actionIcon={<div />} actionPosition="left" />,
...
          expect(container.querySelector('div')).to.have.class(classes.root);
          expect(container.querySelector('div')).to.have.class(classes.positionTop);
        });
      });

      describe('position="below"', () => {
        it('should render the positionBelow class', () => {
          const { container } = render(<ImageListItemBar title="text" position="below" />);

          expect(container.querySelector('div')).to.have.class(classes.root);
          expect(container.querySelector('div')).to.have.class(classes.positionBelow);
        });

        it('should render a child div with the titleWrapBelow class', () => {
          const { container } = render(<ImageListItemBar title="text" position="below" />);

          expect(container.firstChild.querySelector('div')).to.have.class(classes.titleWrap);
          expect(container.firstChild.querySelector('div')).to.have.class(classes.titleWrapBelow);
        });
      });
    });

    describe('prop: actionPosition', () => {
      it('should render a child div with the titleWrapActionPosLeft class', () => {
        const { container } = render(
          <ImageListItemBar title="text" actionIcon={<div />} actionPosition="left" />,
        );

        expect(container.firstChild.querySelector('div')).to.have.class(classes.titleWrap);
        expect(container.firstChild.querySelector('div')).to.have.class(
          classes.titleWrapActionPosLeft,
        );
      });
    });
  });

  describe('classes:', () => {
    it('should render with the root and positionBottom classes by default', () => {
      const { container } = render(<ImageListItemBar title="text" />);

      expect(container.querySelector('div')).to.have.class(classes.root);
      expect(container.querySelector('div')).to.have.class(classes.positionBottom);
    });
  });
});
=== Menu/Menu
import * as React from 'react';
import { spy } from 'sinon';
import { expect } from 'chai';
import {
  createRenderer,
  createMount,
  describeConformance,
  screen,
  fireEvent,
  strictModeDoubleLoggingSuppressed,
} from 'test/utils';
import Menu, { menuClasses as classes } from '@mui/material/Menu';
import Popover from '@mui/material/Popover';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import { MenuPaper } from './Menu';

describe('<Menu />', () => {
  const { render } = createRenderer({ clock: 'fake' });
  const mount = createMount();

  describeConformance(<Menu anchorEl={() => document.createElement('div')} open />, () => ({
    classes,
    inheritComponent: Popover,
    render,
    muiName: 'MuiMenu',
    refInstanceof: window.HTMLDivElement,
    slots: {
      root: {
        expectedClassName: classes.root,
      },
      paper: {
        expectedClassName: classes.paper,
      },
    },
    testDeepOverrides: { slotName: 'list', slotClassName: classes.list },
    testRootOverrides: { slotName: 'root', slotClassName: classes.root },
    testVariantProps: { variant: 'menu' },
    skip: [
      'rootClass', // portal, can't determine the root
      'componentProp',
      'componentsProp',
      'reactTestRenderer', // react-transition-group issue

...[7024 characters omitted]...
 return container.querySelector('.ripple');
      },
      unmount,
    };
  }

  describeConformance(<TouchRipple />, () => ({
    classes: {},
    inheritComponent: 'span',
    render,
    refInstanceof: Object,
    muiName: 'MuiTouchRipple',
    skip: [
      'componentProp',
      'componentsProp',
      'refForwarding',
      'themeStyleOverrides',
      'themeVariants',
    ],
  }));

  describe('prop: center', () => {
    it('should compute the right ripple dimensions', () => {
      const { instance, queryRipple } = renderTouchRipple({ center: true });

      act(() => {
        instance.start(
          {},
          {
            fakeElement: true,
          },
          cb,
        );
      });

      expect(queryRipple()).toHaveInlineStyle({ height: '1px' });
      expect(queryRipple()).toHaveInlineStyle({ width: '1px' });
    });
...
      clock.tick(1);

      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(1);
    });

    it('should interrupt the ripple schedule', () => {
      const { instance, queryAllActiveRipples, queryAllStoppingRipples } = renderTouchRipple();

      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      instance.start({ touches: [], clientX: 0, clientY: 0 }, { fakeElement: true }, cb);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      clock.tick(DELAY_RIPPLE / 2);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      instance.stop({ type: 'touchmove' });
      clock.tick(DELAY_RIPPLE);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);
    });

    it('should not leak on multi-touch', function multiTouchTest() {
      const { instance, unmount } = renderTouchRipple();

      instance.start({ type: 'touchstart', touches: [{}] }, () => {});
      instance.start({ type: 'touchstart', touches: [{}] }, () => {});
      unmount();

      // expect this to run gracefully without
      // "react state update on an unmounted component"
      clock.runAll();
    });

    it('should handle empty event.touches', () => {
      const { instance } = renderTouchRipple();

      expect(() => instance.start({ type: 'touchstart', touches: [] })).not.toErrorDev();
    });
  });
});
=== ../../mui-material-next/src/ButtonBase/TouchRipple
import * as React from 'react';
import { expect } from 'chai';
import { describeConformance, act, createRenderer } from 'test/utils';
import TouchRipple, { DELAY_RIPPLE } from './TouchRipple';

const cb = () => {};

describe('<TouchRipple />', () => {
  const { clock, render } = createRenderer();

  /**
   * @param {object} other props to spread to TouchRipple
   */
  function renderTouchRipple(other) {
    const touchRippleRef = React.createRef();
    const { container, unmount } = render(
      <TouchRipple
        ref={touchRippleRef}
        classes={{
          ripple: 'ripple',
          rippleVisible: 'ripple-visible',
          child: 'child',
          childLeaving: 'child-leaving',
        }}
        {...other}
      />,
    );

    return {
      instance: touchRippleRef.current,
      queryAllActiveRipples() {
        return container.querySelectorAll('.ripple-visible .child:not(.child-leaving)');
      },
      queryAllStoppingRipples() {
        return container.querySelectorAll('.ripple-visible .child-leaving');
      },
      queryRipple() {
        return container.querySelector('.ripple');
      },
      unmount,
    };
  }

  describeConformance(<TouchRipple />, () => ({
    classes: {},
    inheritComponent: 'span',
    render,
    refInstanceof: Object,
    muiName: 'PrivateTouchRipple',
    skip: [
      'componentProp',
      'componentsProp',
      'refForwarding',
      'themeStyleOverrides',
      'themeVariants',
    ],
  }));

  describe('prop: center', () => {
    it('should compute the right ripple dimensions', () => {
      const { instance, queryRipple } = renderTouchRipple({ center: true });

      act(() => {
        instance.start(
          {},
          {
            fakeElement: true,
          },
          cb,
        );
      });

      expect(queryRipple()).toHaveInlineStyle({ height: '1px' });
      expect(queryRipple()).toHaveInlineStyle({ width: '1px' });
    });
...
        instance.stop({ type: 'touchend' }, cb);
      });

      expect(queryAllActiveRipples()).to.have.lengthOf(1);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      clock.tick(1);

      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(1);
    });

    it('should interrupt the ripple schedule', () => {
      const { instance, queryAllActiveRipples, queryAllStoppingRipples } = renderTouchRipple();

      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      instance.start({ touches: [], clientX: 0, clientY: 0 }, { fakeElement: true }, cb);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      clock.tick(DELAY_RIPPLE / 2);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);

      instance.stop({ type: 'touchmove' });
      clock.tick(DELAY_RIPPLE);
      expect(queryAllActiveRipples()).to.have.lengthOf(0);
      expect(queryAllStoppingRipples()).to.have.lengthOf(0);
    });

    it('should not leak on multi-touch', function multiTouchTest() {
      const { instance, unmount } = renderTouchRipple();

      instance.start({ type: 'touchstart', touches: [{}] }, () => {});
      instance.start({ type: 'touchstart', touches: [{}] }, () => {});
      unmount();

      // expect this to run gracefully without
      // "react state update on an unmounted component"
      clock.runAll();
    });
  });
});
=== ../../mui-material-next/src/Tabs/Tabs
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import {
  describeConformance,
  act,
  createRenderer,
  fireEvent,
  screen,
  strictModeDoubleLoggingSuppressed,
} from 'test/utils';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import { unstable_capitalize as capitalize } from '@mui/utils';
import Tab from '@mui/material-next/Tab';
import Tabs, { tabsClasses as classes } from '@mui/material-next/Tabs';

function findScrollButton(container, direction) {
  return container.querySelector(`svg[data-testid="KeyboardArrow${capitalize(direction)}Icon"]`);
}

function hasLeftScrollButton(container) {
  const scrollButton = findScrollButton(container, 'left');

  if (!scrollButton) {
    return false;
  }

  return !scrollButton.parentElement.classList.contains('Mui-disabled');
}

function hasRightScrollButton(container) {
  const scrollButton = findScrollButton(container, 'right');

  if (!scrollButton) {
    return false;
  }

  return !scrollButton.parentElement.classList.contains('Mui-disabled');
}

describe('<Tabs />', () => {
  // tests mocking getBoundingClientRect prevent mocha to exit
  const isJSDOM = navigator.userAgent === 'node.js';

  const { clock, render, renderToString } = createRenderer();

  before(function beforeHook() {
    const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);

    // The test fails on Safari with just:
    //
    // container.scrollLeft = 200;
    // expect(container.scrollLeft).to.equal(200); 💥
    if (isSafari) {
      this.skip();
    }
  });

  describeConformance(<Tabs value={0} />, () => ({
    classes,
    inheritComponent: 'div',
    render,
    muiName: 'MuiTabs',
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'header',
    testStateOverrides: { prop: 'orientation', value: 'vertical', styleKey: 'vertical' },
    skip: ['componentsProp', 'themeVariants'],
  }));

  it('can be named via `aria-label`', () => {
    render(<Tabs aria-label="string label" />);

    expect(screen.getByRole('tablist')).toHaveAccessibleName('string label');
  });

...
          expect(lastTab).toHaveFocus();
          expect(handleChange.callCount).to.equal(1);
          expect(handleChange.firstCall.args[1]).to.equal(2);
          expect(handleKeyDown.callCount).to.equal(1);
          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
        });

        it('moves focus to first non-disabled tab', () => {
          const handleKeyDown = spy();
          const { getAllByRole } = render(
            <Tabs onKeyDown={handleKeyDown} selectionFollowsFocus value={2}>
              <Tab />
              <Tab />
              <Tab disabled />
            </Tabs>,
          );
          const [firstTab, secondTab] = getAllByRole('tab');
          act(() => {
            firstTab.focus();
          });

          fireEvent.keyDown(firstTab, { key: 'End' });

          expect(secondTab).toHaveFocus();
          expect(handleKeyDown.callCount).to.equal(1);
          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
        });
      });
    });

    it('should allow to focus first tab when there are no active tabs', () => {
      const { getAllByRole } = render(
        <Tabs value={null}>
          <Tab />
          <Tab />
        </Tabs>,
      );

      expect(getAllByRole('tab').map((tab) => tab.getAttribute('tabIndex'))).to.deep.equal([
        '0',
        '-1',
      ]);
    });
  });
});

      const tabs = getAllByRole('tab');
      const lastTab = tabs[tabs.length - 1];
      fireEvent.click(lastTab);
      await pause(400);

      fireEvent.click(deleteButton);
      expect(hasLeftScrollButton(container)).to.equal(false);
      expect(hasRightScrollButton(container)).to.equal(false);
    });
  });
});

~~~

#### 10. bash

~~~
cd /testbed/packages && sed -n 1,110p mui-material-next/src/ButtonBase/TouchRipple.tsx; cat mui-material-next/src/ButtonBase/TouchRipple.types.ts; sed -n 462,560p mui-material-next/src/Tabs/Tabs.js; sed -n 45,64p mui-material/src/ButtonBase/TouchRipple.js; sed -n 150,190p mui-material/src/ButtonBase/TouchRipple.js; grep -n "MuiTouchRipple\|MuiTabs" -r mui-material-next/src --include=*.ts --include=*.tsx --include=*.js | grep -v test
~~~

**Result 10**

~~~
exit code 0, 0.3s
'use client';
/* eslint-disable material-ui/mui-name-matches-component-name */
import * as React from 'react';
import PropTypes from 'prop-types';
import { TransitionGroup } from 'react-transition-group';
import clsx from 'clsx';
import { keyframes, useThemeProps } from '@mui/system';
import styled from '@mui/material/styles/styled';
import { TouchRippleActions, TouchRippleProps } from './TouchRipple.types';
import Ripple from './Ripple';
import touchRippleClasses from './touchRippleClasses';

const DURATION = 550;
export const DELAY_RIPPLE = 80;

const enterKeyframe = keyframes`
  0% {
    transform: scale(0);
    opacity: 0.1;
  }
  100% {
    transform: scale(1);
    opacity: 0.12;
  }
`;

const exitKeyframe = keyframes`
  0% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
`;

export const TouchRippleRoot = styled('span', {
  name: 'PrivateTouchRipple',
  slot: 'Root',
})({
  overflow: 'hidden',
  pointerEvents: 'none',
  position: 'absolute',
  zIndex: 0,
  top: 0,
  right: 0,
  bottom: 0,
  left: 0,
  borderRadius: 'inherit',
});

// This `styled()` function invokes keyframes. `styled-components` only supports keyframes
// in string templates. Do not convert these styles in JS object as it will break.
export const TouchRippleRipple = styled(Ripple, {
  name: 'PrivateTouchRipple',
  slot: 'Ripple',
})`
  opacity: 0;
  position: absolute;
  &.${touchRippleClasses.rippleVisible} {
    opacity: 0.12;
    transform: scale(1);
    animation-name: ${enterKeyframe};
    animation-duration: ${DURATION}ms;
    animation-timing-function: ${({ theme }) => theme.transitions.easing.easeInOut};
  }
  & .${touchRippleClasses.child} {
    opacity: 1;
    display: block;
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background-color: currentColor;
  }
  & .${touchRippleClasses.childLeaving} {
    opacity: 0;
    animation-name: ${exitKeyframe};
    animation-duration: ${DURATION}ms;
    animation-timing-function: ${({ theme }) => theme.transitions.easing.easeInOut};
  }
`;

/**
 * @ignore - internal component.
 */
const TouchRipple = React.forwardRef<TouchRippleActions, TouchRippleProps>(function TouchRipple(
  inProps,
  ref,
) {
  const props = useThemeProps({ props: inProps, name: 'PrivateTouchRipple' });

  const { center: centerProp = false, classes = {}, className, ...other } = props;
  const [ripples, setRipples] = React.useState<React.ReactNode[]>([]);
  const nextKey = React.useRef(0);
  const rippleCallback = React.useRef<(() => void) | null>();

  React.useEffect(() => {
    if (rippleCallback.current) {
      rippleCallback.current();
      rippleCallback.current = null;
    }
  }, [ripples]);

  // Used to filter out mouse emulated events on mobile.
  const ignoringMouseDown = React.useRef(false);
  // We use a timer in order to only show the ripples for touch "click" like events.
  // We don't want to display the ripple for touch scroll events.
  const startTimer = React.useRef<ReturnType<typeof setTimeout>>();

  // This is the hook called once the previous timeout is ready.
  const startTimerCommit = React.useRef<(() => void) | null>(null);
import * as React from 'react';
// eslint-disable-next-line no-restricted-imports
import { InternalStandardProps as StandardProps } from '@mui/material';
import { TouchRippleClasses } from './touchRippleClasses';

export type { TouchRippleClassKey } from './touchRippleClasses';

export interface StartActionOptions {
  pulsate?: boolean;
  center?: boolean;
}

export interface TouchRippleActions {
  start: (
    event?: React.SyntheticEvent,
    options?: StartActionOptions,
    callback?: () => void,
  ) => void;
  stop: (event?: React.SyntheticEvent, callback?: () => void) => void;
}

export type TouchRippleProps = StandardProps<React.HTMLAttributes<HTMLElement>> & {
  center?: boolean;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<TouchRippleClasses>;
};
    ) : null;

    return conditionalElements;
  };

  const scrollSelectedIntoView = useEventCallback((animation) => {
    const { tabsMeta, tabMeta } = getTabsMeta();

    if (!tabMeta || !tabsMeta) {
      return;
    }

    if (tabMeta[start] < tabsMeta[start]) {
      // left side of button is out of view
      const nextScrollStart = tabsMeta[scrollStart] + (tabMeta[start] - tabsMeta[start]);
      scroll(nextScrollStart, { animation });
    } else if (tabMeta[end] > tabsMeta[end]) {
      // right side of button is out of view
      const nextScrollStart = tabsMeta[scrollStart] + (tabMeta[end] - tabsMeta[end]);
      scroll(nextScrollStart, { animation });
    }
  });

  const updateScrollButtonState = useEventCallback(() => {
    if (scrollable && scrollButtons !== false) {
      const { scrollTop, scrollHeight, clientHeight, scrollWidth, clientWidth } = tabsRef.current;
      let showStartScroll;
      let showEndScroll;

      if (vertical) {
        showStartScroll = scrollTop > 1;
        showEndScroll = scrollTop < scrollHeight - clientHeight - 1;
      } else {
        const scrollLeft = getNormalizedScrollLeft(tabsRef.current, theme.direction);
        // use 1 for the potential rounding error with browser zooms.
        showStartScroll = isRtl ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
        showEndScroll = !isRtl ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
      }

      if (showStartScroll !== displayScroll.start || showEndScroll !== displayScroll.end) {
        setDisplayScroll({ start: showStartScroll, end: showEndScroll });
      }
    }
  });

  React.useEffect(() => {
    const handleResize = debounce(() => {
      updateIndicatorState();
      updateScrollButtonState();
    });
    const win = ownerWindow(tabsRef.current);
    win.addEventListener('resize', handleResize);

    let resizeObserver;

    if (typeof ResizeObserver !== 'undefined') {
      resizeObserver = new ResizeObserver(handleResize);
      Array.from(tabListRef.current.children).forEach((child) => {
        resizeObserver.observe(child);
      });
    }

    return () => {
      handleResize.clear();
      win.removeEventListener('resize', handleResize);
      if (resizeObserver) {
        resizeObserver.disconnect();
      }
    };
  }, [updateIndicatorState, updateScrollButtonState]);

  const handleTabsScroll = React.useMemo(
    () =>
      debounce(() => {
        updateScrollButtonState();
      }),
    [updateScrollButtonState],
  );

  React.useEffect(() => {
    return () => {
      handleTabsScroll.clear();
    };
  }, [handleTabsScroll]);

  React.useEffect(() => {
    setMounted(true);
  }, []);

  React.useEffect(() => {
    updateIndicatorState();
    updateScrollButtonState();
  });

  React.useEffect(() => {
    // Don't animate on the first render.
    scrollSelectedIntoView(defaultIndicatorStyle !== indicatorStyle);
  }, [scrollSelectedIntoView, indicatorStyle]);


  100% {
    transform: scale(1);
  }
`;

export const TouchRippleRoot = styled('span', {
  name: 'MuiTouchRipple',
  slot: 'Root',
})({
  overflow: 'hidden',
  pointerEvents: 'none',
  position: 'absolute',
  zIndex: 0,
  top: 0,
  right: 0,
  bottom: 0,
  left: 0,
  borderRadius: 'inherit',
});
      }
    };
  }, []);

  const startCommit = React.useCallback(
    (params) => {
      const { pulsate, rippleX, rippleY, rippleSize, cb } = params;

      setRipples((oldRipples) => [
        ...oldRipples,
        <TouchRippleRipple
          key={nextKey.current}
          classes={{
            ripple: clsx(classes.ripple, touchRippleClasses.ripple),
            rippleVisible: clsx(classes.rippleVisible, touchRippleClasses.rippleVisible),
            ripplePulsate: clsx(classes.ripplePulsate, touchRippleClasses.ripplePulsate),
            child: clsx(classes.child, touchRippleClasses.child),
            childLeaving: clsx(classes.childLeaving, touchRippleClasses.childLeaving),
            childPulsate: clsx(classes.childPulsate, touchRippleClasses.childPulsate),
          }}
          timeout={DURATION}
          pulsate={pulsate}
          rippleX={rippleX}
          rippleY={rippleY}
          rippleSize={rippleSize}
        />,
      ]);
      nextKey.current += 1;
      rippleCallback.current = cb;
    },
    [classes],
  );

  const start = React.useCallback(
    (event = {}, options = {}, cb = () => {}) => {
      const {
        pulsate = false,
        center = centerProp || options.pulsate,
        fakeElement = false, // For test purposes
      } = options;

mui-material-next/src/ButtonBase/touchRippleClasses.ts:24:  return generateUtilityClass('MuiTouchRipple', slot);
mui-material-next/src/ButtonBase/touchRippleClasses.ts:27:const touchRippleClasses: TouchRippleClasses = generateUtilityClasses('MuiTouchRipple', [
mui-material-next/src/Tabs/tabsClasses.ts:36:  return generateUtilityClass('MuiTabs', slot);
mui-material-next/src/Tabs/tabsClasses.ts:39:const tabsClasses: TabsClasses = generateUtilityClasses('MuiTabs', [
mui-material-next/src/Tabs/TabsList.js:9:  name: 'MuiTabs',
mui-material-next/src/Tabs/Tabs.js:54:  name: 'MuiTabs',
mui-material-next/src/Tabs/Tabs.js:88:  name: 'MuiTabs',
mui-material-next/src/Tabs/Tabs.js:127:  name: 'MuiTabs',
mui-material-next/src/Tabs/Tabs.js:150:  name: 'MuiTabs',
mui-material-next/src/Tabs/Tabs.js:167:  const props = useThemeProps({ props: inProps, name: 'MuiTabs' });

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed/packages/mui-material/src && cat > ownerStateSweep.test.js <<'E'\nimport * as React from 'react';\nimport { createRenderer } from 'test/utils';\nimport * as M from '@mui/material';\n\ndescribe('sweep', () => {\n  const { render } = createRenderer();\n  const missing = {};\n  const names = Object.keys(M).filter((k) => /^[A-Z]/.test(k));\n  const components = {};\n  [...names, 'TouchRipple', 'SwitchBase', 'PrivateSwitchBase'].forEach((n) => {\n    if (n === 'CssBaseline') return;\n    components[`Mui${n}`] = {\n      styleOverrides: {\n        root: (p) => {\n          if (!p.ownerState) (missing[n] ??= new Set()).add(p.className || '?');\n          return {};\n        },\n      },\n    };\n  });\n  const theme = M.createTheme({ components });\n  const opts = ['a', 'b'];\n  const extra = {\n    Tabs: { variant: 'scrollable', value: 0, scrollButtons: true, children: <M.Tab label=\"x\" /> },\n    TablePagination: { count: 10, page: 0, rowsPerPage: 10, onPageChange() {}, component: 'div' },\n    ImageListItemBar: { title: 't', subtitle: 's', actionIcon: <i /> },\n    Autocomplete: { options: opts, multiple: true, defaultValue: ['a'], open: true, renderInput: (p) => <M.TextField {...p} label=\"l\" /> },\n    Slider: { marks: [{ value: 1, label: 'a' }], valueLabelDisplay: 'on', defaultValue: 3 },\n    Select: { value: 'a', open: true, children: <M.MenuItem value=\"a\">a</M.MenuItem> },\n    TextField: { label: 'x', helperText: 'h', required: true },\n    Tooltip: { title: 'x', open: true, arrow: true, children: <button>a</button> },\n    SpeedDial: { ariaLabel: 'x', open: true, icon: <M.SpeedDialIcon />, children: <M.SpeedDialAction icon={<i />} tooltipTitle=\"t\" tooltipOpen /> },\n    Stepper: { activeStep: 1, children: [<M.Step key=\"1\"><M.StepLabel error optional=\"o\">a</M.StepLabel></M.Step>, <M.Step key=\"2\"><M.StepLabel>a</M.StepLabel></M.Step>] },\n    Rating: { precision: 0.5, defaultValue: 1.5 },\n    Alert: { onClose() {}, children: 'x' },\n    CardHeader: { title: 'x', subheader: 'y', avatar: 'a', action: 'b' },\n    Chip: { label: 'x', onDelete() {}, avatar: <M.Avatar>a</M.Avatar> },\n    Pagination: { count: 20, showFirstButton: true },\n    Breadcrumbs: { maxItems: 2, children: [1, 2, 3, 4].map((i) => <a key={i}>{i}</a>) },\n    MobileStepper: { steps: 3, variant: 'progress', activeStep: 1 },\n    Snackbar: { open: true, message: 'x', action: 'a' },\n    LinearProgress: { variant: 'buffer', value: 1, valueBuffer: 2 },\n    AvatarGroup: { max: 2, children: [1, 2, 3].map((i) => <M.Avatar key={i} />) },\n    FormControlLabel: { control: <M.Checkbox />, label: 'x', required: true },\n    BottomNavigationAction: { label: 'x', icon: <i /> },\n    ListItemText: { primary: 'a', secondary: 'b' },\n    SwipeableDrawer: { open: true, onOpen() {}, onClose() {} },\n    AccordionSummary: { expandIcon: <i />, children: 'x' },\n    Accordion: { children: [<M.AccordionSummary key=\"1\" />, <M.AccordionDetails key=\"2\" />] },\n    ButtonBase: { children: 'x' },\n    Menu: { open: true, anchorEl: () => document.body },\n    Popover: { open: true, anchorEl: () => document.body },\n    Popper: { open: true, anchorEl: () => document.body, children: 'x' },\n    Button: { startIcon: <i />, endIcon: <i />, children: 'x' },\n    ScopedCssBaseline: {}, TableSortLabel: { active: true }, NativeSelect: { children: <option /> },\n    Backdrop: { open: true }, Dialog: { open: true }, Drawer: { open: true }, Modal: { open: true, children: <div /> },\n  };\n  names.forEach((n) => {\n    if (/Provider|^Css|^Styled|^Global|Listener|^Hidden|^NoSsr|^Portal|^Textarea/.test(n)) return;\n    const C = M[n];\n    it(n, () => {\n      try {\n        render(<M.ThemeProvider theme={theme}><C {...(extra[n] || {})} /></M.ThemeProvider>);\n      } catch (e) {\n        console.log('SKIP', n, e.message.slice(0, 80));\n      }\n    });\n  });\n  after(() => console.log('MISSING', Object.entries(missing).map(([k, v]) => `${k}: ${[...v].join(' | ')}`)));\n});\nE\ncd /testbed && NODE_ENV=test npx mocha packages/mui-material/src/ownerStateSweep.test.js --reporter min 2>&1 | grep -A40 \"SKIP\\|MISSING\\|passing\" | cut -c1-220 | head -80",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 23.4s
SKIP Fade Cannot read properties of undefined (reading 'ref')
SKIP Grow Cannot read properties of undefined (reading 'ref')
SKIP InputAdornment MUI: `capitalize(string)` expects a string argument.
SKIP Slide Cannot read properties of undefined (reading 'ref')
SKIP Unstable_TrapFocus Cannot read properties of undefined (reading 'ref')
SKIP Zoom Cannot read properties of undefined (reading 'ref')
SKIP THEME_ID "$$material" did not match the Name production
SKIP FormLabelRoot Cannot read properties of undefined (reading 'color')
SKIP ModalManager Class constructor ModalManager cannot be invoked without 'new'
SKIP PopoverRoot Cannot read properties of undefined (reading 'props')
SKIP SliderMark Cannot read properties of undefined (reading 'orientation')
SKIP SliderMarkLabel Cannot read properties of undefined (reading 'orientation')
SKIP SliderRail Cannot read properties of undefined (reading 'orientation')
SKIP SliderRoot Cannot read properties of undefined (reading 'color')
SKIP SliderThumb Cannot read properties of undefined (reading 'size')
SKIP SliderTrack Cannot read properties of undefined (reading 'color')
SKIP SliderValueLabel Cannot read properties of undefined (reading 'orientation')
SKIP StepContext render is not a function
SKIP StepperContext render is not a function
MISSING [
  'TouchRipple: MuiTouchRipple-root | MuiTouchRipple-root MuiStepButton-touchRipple',
  'Popper: MuiAutocomplete-popper emotion-client-render-1tk94cz-MuiAutocomplete-popper | ? | MuiTooltip-popper MuiTooltip-popperInteractive emotion-client-render-1v4w1m-MuiTooltip-popper | MuiTooltip-popper MuiTooltip-po
  'ImageListItemBar: MuiImageListItemBar-title | MuiImageListItemBar-subtitle',
  'Menu: MuiMenu-list',
  'TablePagination: MuiTablePagination-toolbar | MuiTablePagination-spacer | MuiTablePagination-selectLabel | ? | MuiTablePagination-displayedRows',
  'Tabs: MuiTabs-scrollableX MuiTabs-hideScrollbar',
  'Popover: ?'
]

  137 passing (2s)
  32 failing

  1) sweep
       CardMedia:
     Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/mui-material/src/ownerStateSweep.test.js

console.error message #1:
  Warning: Failed prop type: MUI: Either `children`, `image`, `src` or `component` prop must be specified.
    at CardMedia (/testbed/packages/mui-material/src/CardMedia/CardMedia.js:62:44)

Stack:
    at printWarning (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:87:30)
    at error (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:61:7)
    at checkPropTypes (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:631:11)
    at validatePropTypes (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:1164:7)
    at jsxWithValidation (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:1284:7)
    at jsxWithValidationDynamic (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:1301:12)
    at Context.<anonymous> (/testbed/packages/mui-material/src/ownerStateSweep.test.js:63:47)
    at processImmediate (node:internal/timers:466:21)


  2) sweep
       Fade:
     Expected test not to call console.error() but instead received 4 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/mui-material/src/ownerStateSweep.test.js

console.error message #1:
  Warning: Failed prop type: The prop `children` is marked as required in `ForwardRef(Fade)`, but its value is `undefined`.
    at Fade (/testbed/packages/mui-material/src/Fade/Fade.js:35:39)

Stack:
    at printWarning (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:87:30)
    at error (/testbed/node_modules/react/cjs/react-jsx-runtime.development.js:61:7)

~~~

**Solver note**

~~~
The same missing `ownerState` shows up in ImageListItemBar, Menu, TablePagination and TouchRipple, and the mui-material-next Tabs copy has it too. I'm writing tests for these first.


~~~

#### 12. bash

~~~
rm /testbed/packages/mui-material/src/ownerStateSweep.test.js; cd /testbed/packages/mui-material/src; sed -n 40,75p Menu/Menu.test.js; tail -40 Menu/Menu.test.js; sed -n 1,45p TablePagination/TablePagination.test.js; tail -30 TablePagination/TablePagination.test.js; sed -n 1,50p ButtonBase/TouchRipple.test.js; cat ../../mui-material-next/src/Tabs/ScrollbarSize.js | tail -10; sed -n 560,660p ../../mui-material-next/src/Tabs/Tabs.js; sed -n 140,165p ../../mui-material-next/src/Tabs/Tabs.js
~~~

**Result 12**

~~~
exit code 0, 0.3s
      'componentProp',
      'componentsProp',
      'reactTestRenderer', // react-transition-group issue
      'themeDefaultProps', // portal, can't determine the root
    ],
  }));

  describe('event callbacks', () => {
    describe('entering', () => {
      it('should fire callbacks', () => {
        const handleEnter = spy();
        const handleEntering = spy();
        render(
          <Menu
            anchorEl={document.createElement('div')}
            open
            TransitionProps={{
              onEnter: handleEnter,
              onEntering: handleEntering,
            }}
          />,
        );

        expect(handleEnter.callCount).to.equal(
          // onEnter is called on mount which is run twice with Strict Effects
          React.version.startsWith('18') ? 2 : 1,
        );
        expect(handleEnter.args[0].length).to.equal(2);
        expect(handleEntering.callCount).to.equal(1);
        expect(handleEntering.args[0].length).to.equal(2);
      });
    });

    describe('exiting', () => {
      it('should fire callbacks', () => {
        const handleExit = spy();
              'data-testid': 'paper',
            }}
          />
        </ThemeProvider>,
      );

      const paper = screen.getByTestId('paper');
      expect(paper).toHaveComputedStyle({
        borderTopLeftRadius: '90px',
        borderBottomLeftRadius: '90px',
        borderTopRightRadius: '90px',
        borderBottomRightRadius: '90px',
      });
    });
  });

  describe('paper', () => {
    it('should use MenuPaper component', () => {
      const wrapper = mount(
        <Menu anchorEl={document.createElement('div')} open>
          <div />
        </Menu>,
      );

      expect(wrapper.find(MenuPaper)).to.have.length(1);
    });
  });

  describe('slots', () => {
    it('should merge slots with existing values', () => {
      const wrapper = mount(
        <Menu slots={{ root: 'span' }} anchorEl={document.createElement('div')} open>
          <div />
        </Menu>,
      );

      expect(wrapper.find(MenuPaper)).to.have.length(1);
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import PropTypes from 'prop-types';
import { describeConformance, fireEvent, createRenderer } from 'test/utils';
import TableFooter from '@mui/material/TableFooter';
import TableCell from '@mui/material/TableCell';
import TableRow from '@mui/material/TableRow';
import TablePagination, { tablePaginationClasses as classes } from '@mui/material/TablePagination';
import { inputClasses } from '@mui/material/Input';
import { outlinedInputClasses } from '@mui/material/OutlinedInput';
import { filledInputClasses } from '@mui/material/FilledInput';

describe('<TablePagination />', () => {
  const noop = () => {};
  const { render } = createRenderer();

  describeConformance(
    <TablePagination count={1} onPageChange={noop} page={0} rowsPerPage={10} />,
    () => ({
      classes,
      inheritComponent: TableCell,
      render: (node) => {
        const { container, ...other } = render(
          <table>
            <tbody>
              <tr>{node}</tr>
            </tbody>
          </table>,
        );
        return { container: container.firstChild.firstChild.firstChild, ...other };
      },
      wrapMount: (mount) => (node) => {
        const wrapper = mount(
          <table>
            <tbody>
              <tr>{node}</tr>
            </tbody>
          </table>,
        );
        return wrapper.find('tr').childAt(0);
      },
      muiName: 'MuiTablePagination',
      refInstanceof: window.HTMLTableCellElement,
      testComponentPropWith: 'td',
              />
            </TableRow>
          </TableFooter>
        </table>,
      );
    });
  });

  it('should not have "variant" attribute on TablePaginationSelect', () => {
    const { getAllByRole } = render(
      <table>
        <TableFooter>
          <TableRow>
            <TablePagination
              count={1}
              page={0}
              onPageChange={noop}
              onRowsPerPageChange={noop}
              rowsPerPage={10}
            />
          </TableRow>
        </TableFooter>
      </table>,
    );

    const [combobox] = getAllByRole('button');

    expect(combobox.parentElement).not.to.have.attribute('variant');
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { describeConformance, act, createRenderer } from 'test/utils';
import TouchRipple, { DELAY_RIPPLE } from './TouchRipple';

const cb = () => {};

describe('<TouchRipple />', () => {
  const { clock, render } = createRenderer();

  /**
   * @param {object} other props to spread to TouchRipple
   */
  function renderTouchRipple(other) {
    const touchRippleRef = React.createRef();
    const { container, unmount } = render(
      <TouchRipple
        ref={touchRippleRef}
        classes={{
          ripple: 'ripple',
          rippleVisible: 'ripple-visible',
          child: 'child',
          childLeaving: 'child-leaving',
        }}
        {...other}
      />,
    );

    return {
      instance: touchRippleRef.current,
      queryAllActiveRipples() {
        return container.querySelectorAll('.ripple-visible .child:not(.child-leaving)');
      },
      queryAllStoppingRipples() {
        return container.querySelectorAll('.ripple-visible .child-leaving');
      },
      queryRipple() {
        return container.querySelector('.ripple');
      },
      unmount,
    };
  }

  describeConformance(<TouchRipple />, () => ({
    classes: {},
    inheritComponent: 'span',
    render,
    refInstanceof: Object,
    muiName: 'MuiTouchRipple',
    skip: [
    setMeasurements();
    onChange(scrollbarHeight.current);
  }, [onChange]);

  return <div style={styles} ref={nodeRef} {...other} />;
}

ScrollbarSize.propTypes = {
  onChange: PropTypes.func.isRequired,
};

  React.useImperativeHandle(
    action,
    () => ({
      updateIndicator: updateIndicatorState,
      updateScrollButtons: updateScrollButtonState,
    }),
    [updateIndicatorState, updateScrollButtonState],
  );

  const indicator = (
    <TabsIndicator
      {...TabIndicatorProps}
      className={clsx(classes.indicator, TabIndicatorProps.className)}
      ownerState={ownerState}
      style={{
        ...indicatorStyle,
        ...TabIndicatorProps.style,
      }}
    />
  );

  const conditionalElements = getConditionalElements();

  return (
    <TabsProvider value={tabsContextValue}>
      <TabsRoot
        className={clsx(classes.root, className)}
        ownerState={ownerState}
        ref={ref}
        as={component}
        {...other}
      >
        {conditionalElements.scrollButtonStart}
        {conditionalElements.scrollbarSizeListener}
        <TabsScroller
          className={classes.scroller}
          ownerState={ownerState}
          style={{
            overflow: scrollerStyle.overflow,
            [vertical ? `margin${isRtl ? 'Left' : 'Right'}` : 'marginBottom']: visibleScrollbar
              ? undefined
              : -scrollerStyle.scrollbarWidth,
          }}
          ref={tabsRef}
          onScroll={handleTabsScroll}
        >
          {/* The tablist isn't interactive but the tabs are */}
          <TabsList
            aria-label={ariaLabel}
            aria-labelledby={ariaLabelledBy}
            variant={variant}
            indicator={!mounted && indicator}
            textColor={textColor}
            className={classes.flexContainer}
            ownerState={ownerState}
            ref={tabListRef}
          >
            {children}
          </TabsList>
          {mounted && indicator}
        </TabsScroller>
        {conditionalElements.scrollButtonEnd}
      </TabsRoot>
    </TabsProvider>
  );
});

Tabs.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Callback fired when the component mounts.
   * This is useful when you want to trigger an action programmatically.
   * It supports two actions: `updateIndicator()` and `updateScrollButtons()`
   *
   * @param {object} actions This object contains all possible actions
   * that can be triggered programmatically.
   */
  action: refType,
  /**
   * If `true`, the scroll buttons aren't forced hidden on mobile.
   * By default the scroll buttons are hidden on mobile and takes precedence over `scrollButtons`.
   * @default false
   */
  allowScrollButtonsMobile: PropTypes.bool,
  /**
   * The label for the Tabs as a string.
   */
  'aria-label': PropTypes.string,
  /**
   * An id or list of ids separated by a space that label the Tabs.
   */
  'aria-labelledby': PropTypes.string,
  /**
   * If `true`, the tabs are centered.
   * This prop is intended for large views.
   * @default false
   */
    backgroundColor: theme.palette.secondary.main,
  }),
  ...(ownerState.vertical && {
    height: '100%',
    width: 2,
    right: 0,
  }),
}));

const TabsScrollbarSize = styled(ScrollbarSize, {
  name: 'MuiTabs',
  slot: 'ScrollbarSize',
})({
  overflowX: 'auto',
  overflowY: 'hidden',
  // Hide dimensionless scrollbar on macOS
  scrollbarWidth: 'none', // Firefox
  '&::-webkit-scrollbar': {
    display: 'none', // Safari + Chrome
  },
});

const defaultIndicatorStyle = {};

let warnedOnceTabPresent = false;


~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Tabs/Tabs.test.js",
 "old": "  describe('prop: !variant=\"scrollable\"', () => {",
 "new": "  describe('theme styleOverrides callback', () => {\n    [\n      { variant: 'standard' },\n      { variant: 'fullWidth' },\n      { variant: 'scrollable' },\n      { variant: 'scrollable', orientation: 'vertical' },\n      { variant: 'scrollable', visibleScrollbar: true, scrollButtons: true },\n    ].forEach((tabsProps) => {\n      it(`should always receive the ownerState with ${JSON.stringify(tabsProps)}`, () => {\n        const root = spy(({ ownerState: { orientation } }) => ({\n          marginTop: orientation === 'vertical' ? 10 : 5,\n        }));\n        const theme = createTheme({ components: { MuiTabs: { styleOverrides: { root } } } });\n\n        const { container } = render(\n          <ThemeProvider theme={theme}>\n            <Tabs value={0} {...tabsProps}>\n              <Tab />\n            </Tabs>\n          </ThemeProvider>,\n        );\n\n        root.args.forEach(([props]) => {\n          expect(props.ownerState.variant).to.equal(tabsProps.variant);\n          expect(props.ownerState.orientation).to.equal(tabsProps.orientation || 'horizontal');\n        });\n        expect(container.firstChild).toHaveComputedStyle({\n          marginTop: tabsProps.orientation === 'vertical' ? '10px' : '5px',\n        });\n        expect(container.querySelector('[ownerstate]')).to.equal(null);\n      });\n    });\n  });\n\n  describe('prop: !variant=\"scrollable\"', () => {"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/mui-material/src/Tabs/Tabs.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/mui-material-next/src/Tabs/Tabs.test.js",
 "old": "  describe('prop: !variant=\"scrollable\"', () => {",
 "new": "  describe('theme styleOverrides callback', () => {\n    ['standard', 'fullWidth', 'scrollable'].forEach((variant) => {\n      it(`should always receive the ownerState with variant=\"${variant}\"`, () => {\n        const root = spy(({ ownerState: { orientation } }) => ({\n          marginTop: orientation === 'vertical' ? 10 : 5,\n        }));\n        const theme = createTheme({ components: { MuiTabs: { styleOverrides: { root } } } });\n\n        const { container } = render(\n          <ThemeProvider theme={theme}>\n            <Tabs value={0} variant={variant} orientation=\"vertical\">\n              <Tab />\n            </Tabs>\n          </ThemeProvider>,\n        );\n\n        root.args.forEach(([props]) => {\n          expect(props.ownerState.variant).to.equal(variant);\n        });\n        expect(container.firstChild).toHaveComputedStyle({ marginTop: '10px' });\n      });\n    });\n  });\n\n  describe('prop: !variant=\"scrollable\"', () => {"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/mui-material-next/src/Tabs/Tabs.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js",
 "old": "  describe('classes:', () => {",
 "new": "  it('should provide the ownerState to the theme styleOverrides callback', () => {\n    const theme = createTheme({\n      components: {\n        MuiImageListItemBar: {\n          styleOverrides: {\n            title: ({ ownerState }) => ({ marginTop: ownerState.position === 'top' ? 10 : 5 }),\n            subtitle: ({ ownerState }) => ({ marginTop: ownerState.position === 'top' ? 20 : 5 }),\n          },\n        },\n      },\n    });\n\n    const { container } = render(\n      <ThemeProvider theme={theme}>\n        <ImageListItemBar title=\"title\" subtitle=\"subtitle\" actionIcon={<div />} position=\"top\" />\n      </ThemeProvider>,\n    );\n\n    expect(container.querySelector(`.${classes.title}`)).toHaveComputedStyle({ marginTop: '10px' });\n    expect(container.querySelector(`.${classes.subtitle}`)).toHaveComputedStyle({\n      marginTop: '20px',\n    });\n  });\n\n  describe('classes:', () => {"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js",
 "old": "} from '@mui/material/ImageListItemBar';\n",
 "new": "} from '@mui/material/ImageListItemBar';\nimport { createTheme, ThemeProvider } from '@mui/material/styles';\n"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Menu/Menu.test.js",
 "old": "  describe('slots', () => {",
 "new": "  it('should provide the ownerState to the list theme styleOverrides callback', () => {\n    const theme = createTheme({\n      components: {\n        MuiMenu: {\n          styleOverrides: {\n            list: ({ ownerState }) => ({ marginTop: ownerState.variant === 'menu' ? 10 : 5 }),\n          },\n        },\n      },\n    });\n\n    render(\n      <ThemeProvider theme={theme}>\n        <Menu anchorEl={document.createElement('div')} open variant=\"menu\" />\n      </ThemeProvider>,\n    );\n\n    expect(screen.getByRole('menu')).toHaveComputedStyle({ marginTop: '10px' });\n  });\n\n  describe('slots', () => {"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/mui-material/src/Menu/Menu.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/TablePagination/TablePagination.test.js",
 "old": "  it('should not have \"variant\" attribute on TablePaginationSelect', () => {",
 "new": "  [false, true].forEach((native) => {\n    it(`should provide the ownerState to the theme styleOverrides callbacks with native=${native}`, () => {\n      const marginTop = ({ ownerState }) => ({ marginTop: ownerState.page === 1 ? 10 : 5 });\n      const theme = createTheme({\n        components: {\n          MuiTablePagination: {\n            styleOverrides: {\n              toolbar: marginTop,\n              spacer: marginTop,\n              selectLabel: marginTop,\n              selectRoot: marginTop,\n              displayedRows: marginTop,\n            },\n          },\n        },\n      });\n\n      const { container } = render(\n        <ThemeProvider theme={theme}>\n          <TablePagination\n            component=\"div\"\n            count={30}\n            page={1}\n            onPageChange={noop}\n            onRowsPerPageChange={noop}\n            rowsPerPage={10}\n            SelectProps={{ native }}\n          />\n        </ThemeProvider>,\n      );\n\n      ['toolbar', 'spacer', 'selectLabel', 'input', 'displayedRows'].forEach((slot) => {\n        expect(container.querySelector(`.${classes[slot]}`)).toHaveComputedStyle({\n          marginTop: '10px',\n        });\n      });\n    });\n  });\n\n  it('should not have \"variant\" attribute on TablePaginationSelect', () => {"
}
~~~

**Result 18**

~~~
Edited /testbed/packages/mui-material/src/TablePagination/TablePagination.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/TablePagination/TablePagination.test.js",
 "old": "import { inputClasses } from '@mui/material/Input';\n",
 "new": "import { createTheme, ThemeProvider } from '@mui/material/styles';\nimport { inputClasses } from '@mui/material/Input';\n"
}
~~~

**Result 19**

~~~
Edited /testbed/packages/mui-material/src/TablePagination/TablePagination.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.test.js",
 "old": "  describe('prop: center', () => {",
 "new": "  it('should provide the ownerState to the theme styleOverrides callbacks', () => {\n    const marginTop = ({ ownerState }) => ({ marginTop: ownerState.center ? 10 : 5 });\n    const theme = createTheme({\n      components: {\n        MuiTouchRipple: { styleOverrides: { root: marginTop, ripple: marginTop } },\n      },\n    });\n    const ref = React.createRef();\n    const { container } = render(\n      <ThemeProvider theme={theme}>\n        <TouchRipple ref={ref} center />\n      </ThemeProvider>,\n    );\n\n    act(() => {\n      ref.current.start({}, { fakeElement: true }, cb);\n    });\n\n    expect(container.firstChild).toHaveComputedStyle({ marginTop: '10px' });\n    expect(container.querySelector('.MuiTouchRipple-ripple')).toHaveComputedStyle({\n      marginTop: '10px',\n    });\n  });\n\n  describe('prop: center', () => {"
}
~~~

**Result 20**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.test.js",
 "old": "import TouchRipple, {",
 "new": "import { createTheme, ThemeProvider } from '@mui/material/styles';\nimport TouchRipple, {"
}
~~~

**Result 21**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed && for f in mui-material/src/Tabs/Tabs mui-material-next/src/Tabs/Tabs mui-material/src/ImageListItemBar/ImageListItemBar mui-material/src/Menu/Menu mui-material/src/TablePagination/TablePagination mui-material/src/ButtonBase/TouchRipple; do echo \"== $f\"; NODE_ENV=test npx mocha packages/$f.test.js --reporter dot 2>&1 | grep -E \"passing|failing|^ +[0-9]+\\)|should .*:$|Error:\" | cut -c1-160 | head -30; done",
 "timeout_s": 400
}
~~~

**Result 22**

~~~
exit code 0, 40.6s
== mui-material/src/Tabs/Tabs
  77 passing (3s)
  6 failing
  1) <Tabs />
         should always receive the ownerState with {"variant":"scrollable"}:
     TypeError: Cannot read properties of undefined (reading 'orientation')
  2) <Tabs />
         should always receive the ownerState with {"variant":"scrollable"}:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  3) <Tabs />
         should always receive the ownerState with {"variant":"scrollable","orientation":"vertical"}:
     TypeError: Cannot read properties of undefined (reading 'orientation')
  4) <Tabs />
         should always receive the ownerState with {"variant":"scrollable","orientation":"vertical"}:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  5) <Tabs />
         should always receive the ownerState with {"variant":"scrollable","visibleScrollbar":true,"scrollButtons":true}:
     TypeError: Cannot read properties of undefined (reading 'orientation')
  6) <Tabs />
         should always receive the ownerState with {"variant":"scrollable","visibleScrollbar":true,"scrollButtons":true}:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
== mui-material-next/src/Tabs/Tabs
  80 passing (3s)
  2 failing
  1) <Tabs />
         should always receive the ownerState with variant="scrollable":
     TypeError: Cannot read properties of undefined (reading 'orientation')
  2) <Tabs />
         should always receive the ownerState with variant="scrollable":
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'orientation')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'orientation')
== mui-material/src/ImageListItemBar/ImageListItemBar
  13 passing (486ms)
  2 failing
  1) <ImageListItemBar />
       should provide the ownerState to the theme styleOverrides callback:
     TypeError: Cannot read properties of undefined (reading 'position')
  2) <ImageListItemBar />
       should provide the ownerState to the theme styleOverrides callback:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'position')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'position')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'position')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'position')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'position')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'position')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'position')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'position')
== mui-material/src/Menu/Menu
  31 passing (1s)
  2 failing
  1) <Menu />
       should provide the ownerState to the list theme styleOverrides callback:
     TypeError: Cannot read properties of undefined (reading 'variant')
  2) <Menu />
       should provide the ownerState to the list theme styleOverrides callback:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'variant')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'variant')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'variant')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'variant')
== mui-material/src/TablePagination/TablePagination
  28 passing (2s)
  4 failing
  1) <TablePagination />
       should provide the ownerState to the theme styleOverrides callbacks with native=false:
     TypeError: Cannot read properties of undefined (reading 'page')
  2) <TablePagination />
       should provide the ownerState to the theme styleOverrides callbacks with native=false:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'page')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'page')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'page')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'page')
  3) <TablePagination />
       should provide the ownerState to the theme styleOverrides callbacks with native=true:
     TypeError: Cannot read properties of undefined (reading 'page')
  4) <TablePagination />
       should provide the ownerState to the theme styleOverrides callbacks with native=true:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'page')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'page')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'page')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'page')
== mui-material/src/ButtonBase/TouchRipple
  15 passing (533ms)
  2 failing
  1) <TouchRipple />
       should provide the ownerState to the theme styleOverrides callbacks:
     TypeError: Cannot read properties of undefined (reading 'center')
  2) <TouchRipple />
       should provide the ownerState to the theme styleOverrides callbacks:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'center')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'center')
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'center')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of undefined (reading 'center')

~~~

**Assistant**

~~~
All the new cases fail for the issue's reason. Now the fix.
~~~

#### 23. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Tabs/Tabs.js",
 "old": "        className={clsx(classes.scrollableX, classes.hideScrollbar)}\n",
 "new": "        className={clsx(classes.scrollableX, classes.hideScrollbar)}\n        ownerState={ownerState}\n"
}
~~~

**Result 23**

~~~
Edited /testbed/packages/mui-material/src/Tabs/Tabs.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/packages/mui-material-next/src/Tabs/Tabs.js",
 "old": "        className={clsx(classes.scrollableX, classes.hideScrollbar)}\n",
 "new": "        className={clsx(classes.scrollableX, classes.hideScrollbar)}\n        ownerState={ownerState}\n"
}
~~~

**Result 24**

~~~
Edited /testbed/packages/mui-material-next/src/Tabs/Tabs.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js",
 "old": "        <ImageListItemBarTitle className={classes.title}>{title}</ImageListItemBarTitle>\n        {subtitle ? (\n          <ImageListItemBarSubtitle className={classes.subtitle}>",
 "new": "        <ImageListItemBarTitle ownerState={ownerState} className={classes.title}>\n          {title}\n        </ImageListItemBarTitle>\n        {subtitle ? (\n          <ImageListItemBarSubtitle ownerState={ownerState} className={classes.subtitle}>"
}
~~~

**Result 25**

~~~
Edited /testbed/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Menu/Menu.js",
 "old": "        variant={variant}\n        {...MenuListProps}",
 "new": "        variant={variant}\n        ownerState={ownerState}\n        {...MenuListProps}"
}
~~~

**Result 26**

~~~
Edited /testbed/packages/mui-material/src/Menu/Menu.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/TablePagination/TablePagination.js",
 "old": "      <TablePaginationToolbar className={classes.toolbar}>\n        <TablePaginationSpacer className={classes.spacer} />\n        {rowsPerPageOptions.length > 1 && (\n          <TablePaginationSelectLabel className={classes.selectLabel} id={labelId}>\n            {labelRowsPerPage}",
 "new": "      <TablePaginationToolbar ownerState={ownerState} className={classes.toolbar}>\n        <TablePaginationSpacer ownerState={ownerState} className={classes.spacer} />\n        {rowsPerPageOptions.length > 1 && (\n          <TablePaginationSelectLabel\n            ownerState={ownerState}\n            className={classes.selectLabel}\n            id={labelId}\n          >\n            {labelRowsPerPage}"
}
~~~

**Result 27**

~~~
Edited /testbed/packages/mui-material/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/TablePagination/TablePagination.js",
 "old": "            labelId={labelId}\n            {...SelectProps}",
 "new": "            labelId={labelId}\n            ownerState={ownerState}\n            {...SelectProps}"
}
~~~

**Result 28**

~~~
Edited /testbed/packages/mui-material/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/TablePagination/TablePagination.js",
 "old": "        <TablePaginationDisplayedRows className={classes.displayedRows}>",
 "new": "        <TablePaginationDisplayedRows ownerState={ownerState} className={classes.displayedRows}>"
}
~~~

**Result 29**

~~~
Edited /testbed/packages/mui-material/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.js",
 "old": "  const { center: centerProp = false, classes = {}, className, ...other } = props;\n",
 "new": "  const { center: centerProp = false, classes = {}, className, ...other } = props;\n  const ownerState = React.useMemo(() => ({ ...props, center: centerProp }), [props, centerProp]);\n"
}
~~~

**Result 30**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.js (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.js",
 "old": "          rippleSize={rippleSize}\n        />,",
 "new": "          rippleSize={rippleSize}\n          ownerState={ownerState}\n        />,"
}
~~~

**Result 31**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.js (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.js",
 "old": "    [classes],\n  );",
 "new": "    [classes, ownerState],\n  );"
}
~~~

**Result 32**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.js (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/ButtonBase/TouchRipple.js",
 "old": "      className={clsx(touchRippleClasses.root, classes.root, className)}\n      ref={container}",
 "new": "      className={clsx(touchRippleClasses.root, classes.root, className)}\n      ownerState={ownerState}\n      ref={container}"
}
~~~

**Result 33**

~~~
Edited /testbed/packages/mui-material/src/ButtonBase/TouchRipple.js (1 replacement(s)).
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha 'packages/mui-material/src/**/*.test.{js,ts,tsx}' 'packages/mui-material-next/src/**/*.test.{js,ts,tsx}' --reporter dot 2>&1 | grep -A60 -E \"[0-9]+ passing\" | cut -c1-200; F=$(git diff --name-only -- packages); npx eslint --ext .js $F; npx prettier --check $F; git status --short",
 "timeout_s": 900
}
~~~

#### 35. bash

~~~
{
 "command": "cd /testbed && for p in mui-material mui-material-next; do (cd packages/$p && grep '\"typescript\"' package.json && npx tsc -p tsconfig.json --noEmit 2>&1 | tail -5; echo \"$p tsc done\"); done",
 "timeout_s": 900
}
~~~

**Result 34**

~~~
exit code 0, 149.5s
  3801 passing (2m)
  683 pending
  1 failing

  1) <Button />
       should render focused class:
     AssertionError: expected button.MuiButtonBase-root.MuiButton-root.MuiButton-text.MuiButton-colorPrimary.MuiButton-sizeMedium.emotion-client-render-3r602j-MuiButtonBase-root-MuiButton-root[tabinde
      at Context.<anonymous> (packages/mui-material-next/src/Button/Button.test.js:188:33)
      at processImmediate (node:internal/timers:466:21)



Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/mui-material-next/src/Tabs/Tabs.js
 M packages/mui-material-next/src/Tabs/Tabs.test.js
 M packages/mui-material/src/ButtonBase/TouchRipple.js
 M packages/mui-material/src/ButtonBase/TouchRipple.test.js
 M packages/mui-material/src/ImageListItemBar/ImageListItemBar.js
 M packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js
 M packages/mui-material/src/Menu/Menu.js
 M packages/mui-material/src/Menu/Menu.test.js
 M packages/mui-material/src/TablePagination/TablePagination.js
 M packages/mui-material/src/TablePagination/TablePagination.test.js
 M packages/mui-material/src/Tabs/Tabs.js
 M packages/mui-material/src/Tabs/Tabs.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Result 35**

~~~
exit code 0, 65.6s
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
          Type 'number' is not assignable to type 'string'.
  Overload 2 of 3, '(node: ReactElement<any, string | JSXElementConstructor<any>>, options?: MountRendererProps | undefined): ReactWrapper<...>', gave the following error.
    Argument of type 'Element' is not assignable to parameter of type 'ReactElement<any, string | JSXElementConstructor<any>>'.
  Overload 3 of 3, '(node: ReactElement<any, string | JSXElementConstructor<any>>, options?: MountRendererProps | undefined): ReactWrapper<...>', gave the following error.
    Argument of type 'Element' is not assignable to parameter of type 'ReactElement<any, string | JSXElementConstructor<any>>'.
mui-material tsc done
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
          Type 'number' is not assignable to type 'string'.
  Overload 2 of 3, '(node: ReactElement<any, string | JSXElementConstructor<any>>, options?: MountRendererProps | undefined): ReactWrapper<...>', gave the following error.
    Argument of type 'Element' is not assignable to parameter of type 'ReactElement<any, string | JSXElementConstructor<any>>'.
  Overload 3 of 3, '(node: ReactElement<any, string | JSXElementConstructor<any>>, options?: MountRendererProps | undefined): ReactWrapper<...>', gave the following error.
    Argument of type 'Element' is not assignable to parameter of type 'ReactElement<any, string | JSXElementConstructor<any>>'.
mui-material-next tsc done

~~~

**Assistant**

~~~
One failure in `mui-material-next` Button, plus some `tsc` errors. I'm checking whether either comes from my change.
~~~

#### 36. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/mui-material-next/src/Button/Button.test.js --reporter dot 2>&1 | grep -A8 -E \"passing\"; rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD packages test babel.config.js package.json tsconfig.json .mocharc.js | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules; sed -n 175,190p packages/mui-material-next/src/Button/Button.test.js; grep -n \"@mui/material'\" packages/mui-material-next/src/Button/*.tsx packages/mui-material-next/src/ButtonBase/*.tsx\nfor p in mui-material mui-material-next; do (cd packages/$p; npx tsc -p tsconfig.json --noEmit | grep -oE \"^[^ (]+\\([0-9]+.*error TS[0-9]+\" ); done",
 "timeout_s": 600
}
~~~

#### 37. bash

~~~
{
 "command": "cd /testbed && for i in 1 2; do NODE_ENV=test npx mocha 'packages/mui-material-next/src/**/*.test.{js,ts,tsx}' --reporter dot 2>&1 | grep -A6 -E \"[0-9]+ passing\" | cut -c1-160; done; git diff -- packages/*/src/*/*.js ':!*.test.js'",
 "timeout_s": 600
}
~~~

**Result 36**

~~~
exit code 0, 86.2s
  33 passing (916ms)
  5 pending


  it('should render focused class', () => {
    const focusedClassName = 'testFocusedClassName';
    const { container } = render(<Button classes={{ focusVisible: focusedClassName }} />);

    const button = container.querySelector('button');
    expect(button).not.to.equal(null);
    expect(button).not.to.have.class(focusedClassName);

    act(() => {
      button.focus();
    });

    expect(button).to.have.class(focusedClassName);
  });

../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3186,14): error TS2300
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3200,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3201,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3202,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3203,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3204,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3205,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3206,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3207,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3208,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3209,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3210,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3211,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3212,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3213,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3214,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3215,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3216,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3217,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3218,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3219,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3220,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3221,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3222,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3223,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3224,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3225,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3226,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3227,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3228,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3229,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3230,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3231,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3232,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3233,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3234,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3235,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3236,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3237,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3238,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3239,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3240,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3241,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3242,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3243,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3244,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3245,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3246,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3247,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3248,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3249,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3250,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3251,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3252,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3253,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3254,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3255,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3256,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3257,13): error TS2717
../../node_modules/@types/enzyme/
...[17984 characters omitted]...
ct/index.d.ts(3271,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3272,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3273,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3274,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3275,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3276,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3277,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3278,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3279,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3280,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3281,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3282,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3283,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3284,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3285,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3286,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3287,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3288,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3289,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3290,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3291,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3292,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3293,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3294,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3295,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3296,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3297,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3298,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3299,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3300,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3301,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3302,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3303,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3304,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3305,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3306,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3307,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3308,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3309,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3310,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3311,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3312,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3313,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3314,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3315,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3316,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3319,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3321,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3322,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3323,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3324,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3325,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3326,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3327,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3328,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3329,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3330,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3331,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3332,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3333,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3334,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3335,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3336,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3337,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3338,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3339,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3340,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3341,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3342,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3343,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3344,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3345,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3346,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3347,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3348,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3349,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3350,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3351,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3352,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3353,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3354,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3355,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3356,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3357,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3358,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3359,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3360,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3361,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3362,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3363,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3364,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3365,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3366,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3367,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3368,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3369,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3370,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3371,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3372,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3373,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3374,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3375,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3376,13): error TS2717
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3377,13): error TS2717
../../node_modules/@types/react/index.d.ts(3245,19): error TS2320
../../node_modules/@types/react/index.d.ts(3246,19): error TS2320
../../node_modules/@types/react/index.d.ts(3246,19): error TS2320
../../node_modules/@types/react/index.d.ts(3246,19): error TS2320
../../node_modules/@types/react/index.d.ts(3254,14): error TS2300
../../test/utils/createMount.tsx(112,7): error TS2769

~~~

**Result 37**

~~~
exit code 0, 36.6s
  566 passing (15s)
  92 pending

  566 passing (9s)
  92 pending

diff --git a/packages/mui-material-next/src/Tabs/Tabs.js b/packages/mui-material-next/src/Tabs/Tabs.js
index bff171b48e..36ed273036 100644
--- a/packages/mui-material-next/src/Tabs/Tabs.js
+++ b/packages/mui-material-next/src/Tabs/Tabs.js
@@ -432,6 +432,7 @@ const Tabs = React.forwardRef(function Tabs(inProps, ref) {
       <TabsScrollbarSize
         onChange={handleScrollbarSizeChange}
         className={clsx(classes.scrollableX, classes.hideScrollbar)}
+        ownerState={ownerState}
       />
     ) : null;

diff --git a/packages/mui-material/src/ButtonBase/TouchRipple.js b/packages/mui-material/src/ButtonBase/TouchRipple.js
index fc6b3f2ba3..3903fac4be 100644
--- a/packages/mui-material/src/ButtonBase/TouchRipple.js
+++ b/packages/mui-material/src/ButtonBase/TouchRipple.js
@@ -122,6 +122,7 @@ const TouchRipple = React.forwardRef(function TouchRipple(inProps, ref) {
   const props = useThemeProps({ props: inProps, name: 'MuiTouchRipple' });

   const { center: centerProp = false, classes = {}, className, ...other } = props;
+  const ownerState = React.useMemo(() => ({ ...props, center: centerProp }), [props, centerProp]);
   const [ripples, setRipples] = React.useState([]);
   const nextKey = React.useRef(0);
   const rippleCallback = React.useRef(null);
@@ -172,12 +173,13 @@ const TouchRipple = React.forwardRef(function TouchRipple(inProps, ref) {
           rippleX={rippleX}
           rippleY={rippleY}
           rippleSize={rippleSize}
+          ownerState={ownerState}
         />,
       ]);
       nextKey.current += 1;
       rippleCallback.current = cb;
     },
-    [classes],
+    [classes, ownerState],
   );

   const start = React.useCallback(
@@ -309,6 +311,7 @@ const TouchRipple = React.forwardRef(function TouchRipple(inProps, ref) {
   return (
     <TouchRippleRoot
       className={clsx(touchRippleClasses.root, classes.root, className)}
+      ownerState={ownerState}
       ref={container}
       {...other}
     >
diff --git a/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js b/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js
index db01f732ed..b1afc7beae 100644
--- a/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js
+++ b/packages/mui-material/src/ImageListItemBar/ImageListItemBar.js
@@ -165,9 +165,11 @@ const ImageListItemBar = React.forwardRef(function ImageListItemBar(inProps, ref
       {...other}
     >
       <ImageListItemBarTitleWrap ownerState={ownerState} className={classes.titleWrap}>
-        <ImageListItemBarTitle className={classes.title}>{title}</ImageListItemBarTitle>
+        <ImageListItemBarTitle ownerState={ownerState} className={classes.title}>
+          {title}
+        </ImageListItemBarTitle>
         {subtitle ? (
-          <ImageListItemBarSubtitle className={classes.subtitle}>
+          <ImageListItemBarSubtitle ownerState={ownerState} className={classes.subtitle}>
             {subtitle}
           </ImageListItemBarSubtitle>
         ) : null}
diff --git a/packages/mui-material/src/Menu/Menu.js b/packages/mui-material/src/Menu/Menu.js
index 0643211bd3..866dcd3ef0 100644
--- a/packages/mui-material/src/Menu/Menu.js
+++ b/packages/mui-material/src/Menu/Menu.js
@@ -207,6 +207,7 @@ const Menu = React.forwardRef(function Menu(inProps, ref) {
         autoFocus={autoFocus && (activeItemIndex === -1 || disableAutoFocusItem)}
         autoFocusItem={autoFocusItem}
         variant={variant}
+        ownerState={ownerState}
         {...MenuListProps}
         className={clsx(classes.list, MenuListProps.className)}
       >
diff --git a/packages/mui-material/src/TablePagination/TablePagination.js b/packages/mui-material/src/TablePagination/TablePagination.js
index 4e040523ca..ebc58ca97f 100644
--- a/packages/mui-material/src/TablePagination/TablePagination.js
+++ b/packages/mui-material/src/TablePagination/TablePagination.js
@@ -189,10 +189,14 @@ const TablePagination = React.forwardRef(function TablePagination(inProps, ref)
       className={clsx(classes.root, className)}
       {...other}
     >
-      <TablePaginationToolbar className={classes.toolbar}>
-        <TablePaginationSpacer className={classes.spacer} />
+      <TablePaginationToolbar ownerState={ownerState} className={classes.toolbar}>
+        <TablePaginationSpacer ownerState={ownerState} className={classes.spacer} />
         {rowsPerPageOptions.length > 1 && (
-          <TablePaginationSelectLabel className={classes.selectLabel} id={labelId}>
+          <TablePaginationSelectLabel
+            ownerState={ownerState}
+            className={classes.selectLabel}
+            id={labelId}
+          >
             {labelRowsPerPage}
           </TablePaginationSelectLabel>
         )}
@@ -205,6 +209,7 @@ const TablePagination = React.forwardRef(function TablePagination(inProps, ref)
             onChange={onRowsPerPageChange}
             id={selectId}
             labelId={labelId}
+            ownerState={ownerState}
             {...SelectProps}
             classes={{
               ...SelectProps.classes,
@@ -230,7 +235,7 @@ const TablePagination = React.forwardRef(function TablePagination(inProps, ref)
           </TablePaginationSelect>
         )}

-        <TablePaginationDisplayedRows className={classes.displayedRows}>
+        <TablePaginationDisplayedRows ownerState={ownerState} className={classes.displayedRows}>
           {labelDisplayedRows({
             from: count === 0 ? 0 : page * rowsPerPage + 1,
             to: getLabelDisplayedRowsTo(),
diff --git a/packages/mui-material/src/Tabs/Tabs.js b/packages/mui-material/src/Tabs/Tabs.js
index 12a9f9ba9f..530e568311 100644
--- a/packages/mui-material/src/Tabs/Tabs.js
+++ b/packages/mui-material/src/Tabs/Tabs.js
@@ -504,6 +504,7 @@ const Tabs = React.forwardRef(function Tabs(inProps, ref) {
       <TabsScrollbarSize
         onChange={handleScrollbarSizeChange}
         className={clsx(classes.scrollableX, classes.hideScrollbar)}
+        ownerState={ownerState}
       />
     ) : null;


~~~

**Solver note**

~~~
The type errors come from node_modules/@types and the enzyme helper, not from my changes. I'm running the combined suite on the unmodified code to compare.


~~~

#### 38. bash

~~~
{
 "command": "cd /tmp/base && NODE_ENV=test npx mocha 'packages/mui-material/src/**/*.test.{js,ts,tsx}' 'packages/mui-material-next/src/**/*.test.{js,ts,tsx}' --reporter dot 2>&1 | grep -A9 -E \"[0-9]+ passing\" | cut -c1-160; cd /testbed; NODE_ENV=test npx mocha 'packages/mui-material/src/**/*.test.{js,ts,tsx}' --reporter dot 2>&1 | grep -A9 -E \"[0-9]+ passing\" | cut -c1-160; rm -rf /tmp/base /tmp/scan.js",
 "timeout_s": 900
}
~~~

**Result 38**

~~~
exit code 0, 86.2s
  3236 passing (1m)
  591 pending


~~~

#### 39. bash

~~~
{
 "command": "mkdir /tmp/base && cd /testbed && git archive HEAD | tar x -C /tmp/base --exclude=docs/public && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && NODE_ENV=test npx mocha 'packages/mui-material/src/**/*.test.{js,ts,tsx}' 'packages/mui-material-next/src/**/*.test.{js,ts,tsx}' --reporter dot > /tmp/out.txt 2>&1; grep -A9 -E \"[0-9]+ passing\" /tmp/out.txt | cut -c1-160 || tail -20 /tmp/out.txt; tail -5 /tmp/out.txt | cut -c1-300; rm -rf /tmp/base",
 "timeout_s": 900
}
~~~

**Result 39**

~~~
exit code 0, 11.0s
    at formattedImport (/testbed/node_modules/mocha/lib/nodejs/esm-utils.js:9:14)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/nodejs/esm-utils.js:42:28)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/nodejs/esm-utils.js:100:20)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:3)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:370:5)

~~~

**Assistant**

~~~
The copy doesn't load outside the repo, so I'll repeat the combined run in place to see whether the failure is consistent.
~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; for i in 1 2; do NODE_ENV=test npx mocha 'packages/mui-material/src/**/*.test.{js,ts,tsx}' 'packages/mui-material-next/src/**/*.test.{js,ts,tsx}' --reporter dot 2>&1 | grep -A7 -E \"[0-9]+ passing\" | cut -c1-160; done; git status --short",
 "timeout_s": 900
}
~~~

**Result 40**

~~~
exit code 0, 206.0s
  3801 passing (2m)
  683 pending
  1 failing

  1) <Button />
       should render focused class:
     AssertionError: expected button.MuiButtonBase-root.MuiButton-root.MuiButton-text.MuiButton-colorPrimary.MuiButton-sizeMedium.emotion-client-render-3r602j-M
      at Context.<anonymous> (packages/mui-material-next/src/Button/Button.test.js:188:33)
  3801 passing (1m)
  683 pending
  1 failing

  1) <Button />
       should render focused class:
     AssertionError: expected button.MuiButtonBase-root.MuiButton-root.MuiButton-text.MuiButton-colorPrimary.MuiButton-sizeMedium.emotion-client-render-3r602j-M
      at Context.<anonymous> (packages/mui-material-next/src/Button/Button.test.js:188:33)
 M package.json
 M packages/mui-material-next/src/Tabs/Tabs.js
 M packages/mui-material-next/src/Tabs/Tabs.test.js
 M packages/mui-material/src/ButtonBase/TouchRipple.js
 M packages/mui-material/src/ButtonBase/TouchRipple.test.js
 M packages/mui-material/src/ImageListItemBar/ImageListItemBar.js
 M packages/mui-material/src/ImageListItemBar/ImageListItemBar.test.js
 M packages/mui-material/src/Menu/Menu.js
 M packages/mui-material/src/Menu/Menu.test.js
 M packages/mui-material/src/TablePagination/TablePagination.js
 M packages/mui-material/src/TablePagination/TablePagination.test.js
 M packages/mui-material/src/Tabs/Tabs.js
 M packages/mui-material/src/Tabs/Tabs.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Consistent, so I'll test for order dependence: run that Button file after `Tooltip` and `useIsFocusVisible`, which don't render anything I changed.
~~~

#### 41. bash

~~~
{
 "command": "cd /testbed; for f in Tooltip/Tooltip utils/useIsFocusVisible; do echo \"== $f\"; NODE_ENV=test npx mocha packages/mui-material/src/$f.test.js packages/mui-material-next/src/Button/Button.test.js --reporter dot 2>&1 | grep -A6 -E \"[0-9]+ passing\" | cut -c1-120; done; grep -n \"hadKeyboardEvent\" packages/mui-utils/src/useIsFocusVisible.*; sed -n 1,20p packages/mui-material/src/utils/useIsFocusVisible.test.js; grep -n \"ButtonBase\\|TouchRipple\" packages/mui-material/src/Tooltip/Tooltip.test.js packages/mui-material/src/utils/useIsFocusVisible.test.js",
 "timeout_s": 300
}
~~~

**Result 41**

~~~
exit code 2, 19.3s
== Tooltip/Tooltip
  136 passing (4s)
  8 pending
  1 failing

  1) <Button />
       should render focused class:
     AssertionError: expected button.MuiButtonBase-root.MuiButton-root.MuiButton-text.MuiButton-colorPrimary.MuiButton-s
== utils/useIsFocusVisible
  33 passing (2s)
  5 pending

packages/mui-utils/src/useIsFocusVisible.ts:5:let hadKeyboardEvent = true;
packages/mui-utils/src/useIsFocusVisible.ts:51: * Keep track of our keyboard modality state with `hadKeyboardEvent`.
packages/mui-utils/src/useIsFocusVisible.ts:61:  hadKeyboardEvent = true;
packages/mui-utils/src/useIsFocusVisible.ts:72:  hadKeyboardEvent = false;
packages/mui-utils/src/useIsFocusVisible.ts:82:      hadKeyboardEvent = true;
packages/mui-utils/src/useIsFocusVisible.ts:116:  return hadKeyboardEvent || focusTriggersKeyboardModality(target);
/usr/bin/sed: can't read packages/mui-material/src/utils/useIsFocusVisible.test.js: No such file or directory
/usr/bin/grep: packages/mui-material/src/utils/useIsFocusVisible.test.js: No such file or directory

~~~

**Assistant**

~~~
Scrollable `Tabs` no longer crashes when a theme `styleOverrides` callback reads `ownerState`. The callback now gets `ownerState` for every part of `Tabs`, as the typings say.

**Cause:** as the issue suspected, the internal `TabsScrollbarSize` was rendered without `ownerState`. Since #37908, styled parts without their own `overridesResolver` also run the theme callbacks. That is why it broke on upgrading.

**Fix:** I passed `ownerState` to that element. I then rendered the Material components with a callback theme and found the same gap in others, so I fixed those the same way:
- **`Tabs`** in both `@mui/material` and `@mui/material-next`: the scrollbar-size element.
- **`ImageListItemBar`**: title and subtitle.
- **`Menu`**: the list.
- **`TablePagination`**: toolbar, spacer, select label, select and displayed rows.
- **`TouchRipple`**: the root and each ripple.

No public types changed, because the typings already promised `ownerState`.

**Tests:** I added cases for each of these to the existing test files. They failed with the issue's error before the fix and pass now. The `mui-material` and `mui-material-next` suites each pass when run separately, and ESLint and Prettier are clean.

- **Running both suites together:** one `mui-material-next` Button test ("should render focused class") fails. It depends on test order: running the `Tooltip` tests first is enough to trigger it, probably through the shared keyboard-focus flag in `useIsFocusVisible`. I couldn't run the original code separately to confirm it failed before my change.
- **Type-check:** `tsc` reports errors, but only in `node_modules/@types` and `test/utils/createMount.tsx`, not in any file I changed.

**Not changed:** `Popper`'s root and `material-next`'s `PrivateTouchRipple` also don't pass `ownerState`. The theme typings don't offer `styleOverrides` for `MuiPopper`, and `PrivateTouchRipple` is internal.
~~~

Session completed.
