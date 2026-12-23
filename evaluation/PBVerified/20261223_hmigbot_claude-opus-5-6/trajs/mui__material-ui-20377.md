# mui__material-ui-20377

Local evaluation result: unresolved.

Submitted patch SHA-256: `3c86c4184b39c310e24d561f4df901773cb5cc6615f8d743b833e8e7ecf3c861`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head; cd packages/material-ui/src; cat MenuItem/MenuItem.js MenuItem/MenuItem.d.ts MenuItem/MenuItem.test.js ListItem/ListItem.js ListItem/ListItem.d.ts; ls MenuItem ListItem; cat /testbed/docs/pages/api-docs/menu-item.md
~~~

**Result 1**

~~~
exit code 0, 0.5s
b3446f4eb [Chip] Fix input integration (#20368)
c253b2813 [Select] Fix validator.w3.org error (#20356)
151834f4e [core] Add missing test case for restricted-path-imports (#20350)
 M package.json
 M yarn.lock
?? custom-reporter.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import ListItem from '../ListItem';

export const styles = (theme) => ({
  /* Styles applied to the root element. */
  root: {
    ...theme.typography.body1,
    minHeight: 48,
    paddingTop: 6,
    paddingBottom: 6,
    boxSizing: 'border-box',
    width: 'auto',
    overflow: 'hidden',
    whiteSpace: 'nowrap',
    [theme.breakpoints.up('sm')]: {
      minHeight: 'auto',
    },
  },
  // TODO v5: remove
  /* Styles applied to the root element if `disableGutters={false}`. */
  gutters: {},
  /* Styles applied to the root element if `selected={true}`. */
  selected: {},
  /* Styles applied to the root element if dense. */
  dense: {
    ...theme.typography.body2,
    minHeight: 'auto',
  },
});

const MenuItem = React.forwardRef(function MenuItem(props, ref) {
  const {
    classes,
    className,
    component = 'li',
    disableGutters = false,
    role = 'menuitem',
    selected,
    tabIndex: tabIndexProp,
    ...other
  } = props;

  let tabIndex;
  if (!props.disabled) {
    tabIndex = tabIndexProp !== undefined ? tabIndexProp : -1;
  }
  return (
    <ListItem
      button
      role={role}
      tabIndex={tabIndex}
      component={component}
      selected={selected}
      disableGutters={disableGutters}
      classes={{ dense: classes.dense }}
      className={clsx(
        classes.root,
        {
          [classes.selected]: selected,
          [classes.gutters]: !disableGutters,
        },
        className,
      )}
      ref={ref}
      {...other}
    />
  );
});

MenuItem.propTypes = {
  /**
   * Menu item contents.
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
  component: PropTypes.elementType,
  /**
   * If `true`, compact vertical padding designed for keyboard and mouse input will be used.
   */
  dense: PropTypes.bool,
  /**
   * @ignore
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the left and right padding is removed.
   */
  disableGutters: PropTypes.bool,
  /**
   * @ignore
   */
  role: PropTypes.string,
  /**
   * @ignore
   */
  selected: PropTypes.bool,
  /**
   * @ignore
   */
  tabIndex: PropTypes.number,
};

export default withStyles(styles, { name: 'MuiMenuItem' })(MenuItem);
import { ListItemTypeMap } from '../ListItem';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';
import { ExtendButtonBase } from '../ButtonBase';
import { Omit } from '@material-ui/types';

export type MenuItemClassKey = 'root' | 'gutters' | 'selected' | 'dense';

export type MenuItemTypeMap<P = {}, D extends React.ElementType = 'li'> = Omit<
  ListItemTypeMap<P, D>,
  'classKey'
> & {
  classKey: MenuItemClassKey;
};

/**
 *
 * Demos:
 *
 * - [Menus](https://material-ui.com/components/menus/)
 *
 * API:
 *
 * - [MenuItem API](https://material-ui.com/api/menu-item/)
 * - inherits [ListItem API](https://material-ui.com/api/list-item/)
 */
declare const MenuItem: OverridableComponent<
  MenuItemTypeMap<{ button: false }, MenuItemTypeMap['defaultComponent']>
> &
  ExtendButtonBase<MenuItemTypeMap<{ button?: true }, MenuItemTypeMap['defaultComponent']>>;

export type MenuItemProps<
  D extends React.ElementType = MenuItemTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<MenuItemTypeMap<P, D>, D>;

export default MenuItem;
import * as React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createShallow, getClasses, createMount } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import ListItem from '../ListItem';
import ListItemSecondaryAction from '../ListItemSecondaryAction';
import MenuItem from './MenuItem';

describe('<MenuItem />', () => {
  let shallow;
  let classes;
  let mount;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<MenuItem />);
    mount = createMount({ strict: true });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<MenuItem />, () => ({
    classes,
    inheritComponent: ListItem,
    mount,
    refInstanceof: window.HTMLLIElement,
    testComponentPropWith: 'a',
  }));

  it('should render a button ListItem with with ripple', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.type(), ListItem);
    assert.strictEqual(wrapper.find(ListItem).props().button, true);
    assert.strictEqual(wrapper.find(ListItem).props().disableRipple, undefined);
  });

  it('should render with the selected class', () => {
    const wrapper = shallow(<MenuItem selected />);
    assert.strictEqual(wrapper.hasClass(classes.selected), true);
  });

  it('should have a default role of menuitem', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.props().role, 'menuitem');
  });

  it('should have a role of option', () => {
    const wrapper = shallow(<MenuItem role="option" aria-selected={false} />);
    assert.strictEqual(wrapper.props().role, 'option');
  });

  it('should have a tabIndex of -1 by default', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.props().tabIndex, -1);
  });

  describe('event callbacks', () => {
    it('should fire event callbacks', () => {
      const events = [
        'onClick',
        'onFocus',
        'onBlur',
        'onKeyUp',
        'onKeyDown',
        'onMouseDown',
        'onM
...[4905 characters omitted]...
mRef.current.focus();
      } else if (process.env.NODE_ENV !== 'production') {
        console.error(
          'Material-UI: unable to set focus to a ListItem whose component has not been rendered.',
        );
      }
    }
  }, [autoFocus]);

  const children = React.Children.toArray(childrenProp);
  const hasSecondaryAction =
    children.length && isMuiElement(children[children.length - 1], ['ListItemSecondaryAction']);

  const handleOwnRef = React.useCallback((instance) => {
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
  }

  return (
    <ListContext.Provider value={childContext}>
      <Component ref={handleRef} {...componentProps}>
        {children}
      </Component>
    </ListContext.Provider>
  );
});

ListItem.propTypes = {
  /**
   * Defines the `align-items` style property.
   */
  alignItems: PropTypes.oneOf(['flex-start', 'center']),
  /**
   * If `true`, the list item will be focused during the first mount.
   * Focus will also be triggered if the value changes from false to true.
   */
  autoFocus: PropTypes.bool,
  /**
   * If `true`, the list item will be a button (using `ButtonBase`). Props intended
   * for `ButtonBase` can then be applied to `ListItem`.
   */
  button: PropTypes.bool,
  /**
   * The content of the component. If a `ListItemSecondaryAction` is used it must
   * be the last child.
   */
  children: chainPropTypes(PropTypes.node, (props) => {
    const children = React.Children.toArray(props.children);

    // React.Children.toArray(props.children).findLastIndex(isListItemSecondaryAction)
    let secondaryActionIndex = -1;
    for (let i = children.length - 1; i >= 0; i -= 1) {
      const child = children[i];
      if (isMuiElement(child, ['ListItemSecondaryAction'])) {
        secondaryActionIndex = i;
        break;
      }
    }

    //  is ListItemSecondaryAction the last child of ListItem
    if (secondaryActionIndex !== -1 && secondaryActionIndex !== children.length - 1) {
      return new Error(
        'Material-UI: you used an element after ListItemSecondaryAction. ' +
          'For ListItem to detect that it has a secondary action ' +
          'you must pass it as the last child to ListItem.',
      );
    }

    return null;
  }),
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
   * By default, it's a `li` when `button` is `false` and a `div` when `button` is `true`.
   */
  component: PropTypes.elementType,
  /**
   * The container component used when a `ListItemSecondaryAction` is the last child.
   */
  ContainerComponent: PropTypes.elementType,
  /**
   * Props applied to the container component if used.
   */
  ContainerProps: PropTypes.object,
  /**
   * If `true`, compact vertical padding designed for keyboard and mouse input will be used.
   */
  dense: PropTypes.bool,
  /**
   * If `true`, the list item will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the left and right padding is removed.
   */
  disableGutters: PropTypes.bool,
  /**
   * If `true`, a 1px light border is added to the bottom of the list item.
   */
  divider: PropTypes.bool,
  /**
   * @ignore
   */
  focusVisibleClassName: PropTypes.string,
  /**
   * Use to apply selected styling.
   */
  selected: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiListItem' })(ListItem);
import * as React from 'react';
import { ExtendButtonBase } from '../ButtonBase';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';

export interface ListItemTypeMap<P, D extends React.ElementType> {
  props: P & {
    alignItems?: 'flex-start' | 'center';
    autoFocus?: boolean;
    button?: boolean;
    ContainerComponent?: React.ElementType<React.HTMLAttributes<HTMLDivElement>>;
    ContainerProps?: React.HTMLAttributes<HTMLDivElement>;
    dense?: boolean;
    disabled?: boolean;
    disableGutters?: boolean;
    divider?: boolean;
    focusVisibleClassName?: string;
    selected?: boolean;
  };
  defaultComponent: D;
  classKey: ListItemClassKey;
}

/**
 * Uses an additional container component if `ListItemSecondaryAction` is the last child.
 * Demos:
 *
 * - [Lists](https://material-ui.com/components/lists/)
 * - [Transfer List](https://material-ui.com/components/transfer-list/)
 *
 * API:
 *
 * - [ListItem API](https://material-ui.com/api/list-item/)
 */
declare const ListItem: OverridableComponent<ListItemTypeMap<{ button?: false }, 'li'>> &
  ExtendButtonBase<ListItemTypeMap<{ button: true }, 'div'>>;

export type ListItemClassKey =
  | 'root'
  | 'container'
  | 'focusVisible'
  | 'default'
  | 'dense'
  | 'disabled'
  | 'divider'
  | 'gutters'
  | 'button'
  | 'secondaryAction'
  | 'selected';

export type ListItemProps<D extends React.ElementType = 'li', P = {}> = OverrideProps<
  ListItemTypeMap<P, D>,
  D
>;

export default ListItem;
ListItem:
ListItem.d.ts
ListItem.js
ListItem.spec.tsx
ListItem.test.js
index.d.ts
index.js

MenuItem:
MenuItem.d.ts
MenuItem.js
MenuItem.test.js
index.d.ts
index.js
---
filename: /packages/material-ui/src/MenuItem/MenuItem.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# MenuItem API

<p class="description">The API documentation of the MenuItem React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import MenuItem from '@material-ui/core/MenuItem';
// or
import { MenuItem } from '@material-ui/core';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node</span> |  | Menu item contents. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">component</span> | <span class="prop-type">elementType</span> | <span class="prop-default">'li'</span> | The component used for the root node. Either a string to use a DOM element or a component. |
| <span class="prop-name">dense</span> | <span class="prop-type">bool</span> |  | If `true`, compact vertical padding designed for keyboard and mouse input will be used. |
| <span class="prop-name">disableGutters</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the left and right padding is removed. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element ([ListItem](/api/list-item/)).

## CSS

- Style sheet name: `MuiMenuItem`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiMenuItem-root</span> | Styles applied to the root element.
| <span class="prop-name">gutters</span> | <span class="prop-name">.MuiMenuItem-gutters</span> | Styles applied to the root element if `disableGutters={false}`.
| <span class="prop-name">selected</span> | <span class="prop-name">.Mui-selected</span> | Styles applied to the root element if `selected={true}`.
| <span class="prop-name">dense</span> | <span class="prop-name">.MuiMenuItem-dense</span> | Styles applied to the root element if dense.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/MenuItem/MenuItem.js) for more detail.

## Inheritance

The props of the [ListItem](/api/list-item/) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api/#spread).

## Demos

- [Menus](/components/menus/)


~~~

#### 2. bash

~~~
cd /testbed && git log --oneline -8 -- packages/material-ui/src/MenuItem; git log -S"dense: classes.dense" --oneline | head; grep -rnE "classes=\{\{ ?(dense|\.\.\.)" packages/*/src --include=*.js | head -30; grep -n '"test\|"docs:api\|"typescript\|"proptypes' package.json; grep -rn "<ListItem$\|<ListItem \|<ButtonBase\|<MenuItem" packages/*/src --include=*.js | grep -v test | head -40
~~~

**Result 2**

~~~
exit code 0, 2.9s
27471b456 Bump prettier to 2.0.0 (#20211)
f1831df82 [docs] Link to demos and API in IntelliSense (#20078)
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
bdebdfd48 [core] Batch small changes (#19416)
cef3287ab [MenuItem] Update size on desktop to match spec (#17332)
225badba7 [core] Generify props with component property (#16487)
6d31fc417 [MenuItem] Add missing dense classkey (#17103)
86de52547 [Ripple] Use custom transition logic (#16525)
1388c2a1a [MenuItem] Fix dense prop support (#16510)
packages/material-ui/src/NativeSelect/NativeSelectInput.test.js:75:        classes={{ ...defaultProps.classes, outlined }}
packages/material-ui/src/NativeSelect/NativeSelectInput.test.js:88:        classes={{ ...defaultProps.classes, filled }}
packages/material-ui/src/MenuItem/MenuItem.js:58:      classes={{ dense: classes.dense }}
5:    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
9:    "docs:api": "rimraf ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api-docs",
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
148:    "typescript-to-proptypes": "^1.4.2",
packages/material-ui-benchmark/src/core.js:27:        <ButtonBase>Material-UI</ButtonBase>
packages/material-ui-benchmark/src/core.js:46:    ReactDOMServer.renderToString(<ButtonBase>Material-UI</ButtonBase>);
packages/material-ui-benchmark/src/core.js:49:    ReactDOMServer.renderToString(<ButtonBase disableRipple>Material-UI</ButtonBase>);
packages/material-ui-lab/src/ToggleButton/ToggleButton.js:101:    <ButtonBase
packages/material-ui-lab/src/PaginationItem/PaginationItem.js:240:    <ButtonBase
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:107:    <ButtonBase
packages/material-ui/src/Button/Button.js:294:    <ButtonBase
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:81:    <ButtonBase
packages/material-ui/src/TableSortLabel/TableSortLabel.js:74:    <ButtonBase
packages/material-ui/src/CardActionArea/CardActionArea.js:44:    <ButtonBase
packages/material-ui/src/MenuItem/MenuItem.js:51:    <ListItem
packages/material-ui/src/TablePagination/TablePagination.js:129:              <MenuItemComponent
packages/material-ui/src/StepButton/StepButton.js:64:    <ButtonBase
packages/material-ui/src/IconButton/IconButton.js:109:    <ButtonBase
packages/material-ui/src/Breadcrumbs/BreadcrumbCollapsed.js:38:    <ButtonBase component="li" className={classes.root} focusRipple {...other}>
packages/material-ui/src/Fab/Fab.js:138:    <ButtonBase
packages/material-ui/src/Select/SelectInput.js:403:   * Can be some `<MenuItem>` elements.
packages/material-ui/src/Tabs/TabScrollButton.js:43:    <ButtonBase
packages/material-ui/src/Tab/Tab.js:125:    <ButtonBase

~~~

#### 3. bash

~~~
cd /testbed && sed -n 55,200p packages/material-ui/src/MenuItem/MenuItem.test.js; sed -n 1,125p packages/material-ui/src/ListItem/ListItem.js; grep -rn "disabled=\|disabled: {}" -B1 packages/material-ui/src/*/*.js | grep "\*\|disabled: {}" | head -30; grep -n "disabled" docs/pages/api-docs/list-item.md; grep -rn "MenuItemClassKey\|MenuItem" packages/material-ui/test/typescript packages/material-ui/src --include=*.ts --include=*.tsx -l; grep -n typescript packages/material-ui/package.json; grep -rnE "^\s+\w+Classes(,|\?:)" packages/*/src | head
~~~

**Result 3**

~~~
exit code 0, 0.3s
  it('should have a tabIndex of -1 by default', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.props().tabIndex, -1);
  });

  describe('event callbacks', () => {
    it('should fire event callbacks', () => {
      const events = [
        'onClick',
        'onFocus',
        'onBlur',
        'onKeyUp',
        'onKeyDown',
        'onMouseDown',
        'onMouseLeave',
        'onMouseUp',
        'onTouchEnd',
        'onTouchStart',
      ];

      const handlers = events.reduce((result, n) => {
        result[n] = spy();
        return result;
      }, {});

      const wrapper = shallow(<MenuItem {...handlers} />);

      events.forEach((n) => {
        const event = n.charAt(2).toLowerCase() + n.slice(3);
        wrapper.simulate(event, { persist: () => {} });
        assert.strictEqual(handlers[n].callCount, 1, `should have called the ${n} handler`);
      });
    });
  });

  describe('mount', () => {
    it('should not fail with a li > li error message', () => {
      const wrapper1 = mount(
        <MenuItem>
          <ListItemSecondaryAction>
            <div />
          </ListItemSecondaryAction>
        </MenuItem>,
      );
      assert.strictEqual(wrapper1.find('li').length, 1);
      const wrapper2 = mount(
        <MenuItem button={false}>
          <ListItemSecondaryAction>
            <div />
          </ListItemSecondaryAction>
        </MenuItem>,
      );
      assert.strictEqual(wrapper2.find('li').length, 1);
    });
  });
});
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { chainPropTypes } from '@material-ui/utils';
import withStyles from '../styles/withStyles';
import ButtonBase from '../ButtonBase';
import isMuiElement from '../utils/isMuiElement';
import useForkRef from '../utils/useForkRef';
import ListContext from '../List/ListContext';
import * as ReactDOM from 'react-dom';

export const styles = (theme) => ({
  /* Styles applied to the (normally root) `component` element. May be wrapped by a `container`. */
  root: {
    display: 'flex',
    justifyContent: 'flex-start',
    alignItems: 'center',
    position: 'relative',
    textDecoration: 'none',
    width: '100%',
    boxSizing: 'border-box',
    textAlign: 'left',
    paddingTop: 8,
    paddingBottom: 8,
    '&$focusVisible': {
      backgroundColor: theme.palette.action.selected,
    },
    '&$selected, &$selected:hover': {
      backgroundColor: theme.palette.action.selected,
    },
    '&$disabled': {
      opacity: 0.5,
    },
  },
  /* Styles applied to the `container` element if `children` includes `ListItemSecondaryAction`. */
  container: {
    position: 'relative',
  },
  /* Pseudo-class applied to the `component`'s `focusVisibleClassName` prop if `button={true}`. */
  focusVisible: {},
  /* Styles applied to the `component` element if dense. */
  dense: {
    paddingTop: 4,
    paddingBottom: 4,
  },
  /* Styles applied to the `component` element if `alignItems="flex-start"`. */
  alignItemsFlexStart: {
    alignItems: 'flex-start',
  },
  /* Pseudo-class applied to the inner `component` element if `disabled={true}`. */
  disabled: {},
  /* Styles applied to the inner `component` element if `divider={true}`. */
  divider: {
    borderBottom: `1px solid ${theme.palette.divider}`,
    backgroundClip: 'padding-box',
  },
  /* Styles applied to the inner `component` element if `disableGutters={false}`. */
  gutters: {
    paddingLeft: 16,
    paddingRight: 16,
  },
  /* Styles applied to the inner `component` element if `button={true}`. */
  button: {
    transition: theme.transitions.create('background-color', {
      duration: theme.transitions.duration.shortest,
    }),
    '&:hover': {
      textDecoration: 'none',
      backgroundColor: theme.palette.action.hover,
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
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
  };
  const listItemRef = React.useRef(null);
  useEnhancedEffect(() => {
    if (autoFocus) {
      if (listItemRef.current) {
        listItemRef.current.focus();
      } else if (process.env.NODE_ENV !== 'production') {
        console.error(
          'Material-UI: unable to set focus to a ListItem whose component has not been rendered.',
        );
      }
packages/material-ui/src/Button/Button.js:179:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/Button/Button.js:180:  disabled: {},
packages/material-ui/src/ButtonBase/ButtonBase.js:44:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/ButtonBase/ButtonBase.js:45:  disabled: {},
packages/material-ui/src/ButtonGroup/ButtonGroup.js:24:  /* Pseudo-class applied to child elements if `disabled={true}`. */
packages/material-ui/src/ButtonGroup/ButtonGroup.js:25:  disabled: {},
packages/material-ui/src/Checkbox/Checkbox.js:20:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/Checkbox/Checkbox.js:21:  disabled: {},
packages/material-ui/src/Chip/Chip.js:82:    /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/Chip/Chip.js:83:    disabled: {},
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:78:    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:79:    disabled: {},
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:38:    /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:39:    disabled: {},
packages/material-ui/src/Fab/Fab.js:104:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/Fab/Fab.js:105:  disabled: {},
packages/material-ui/src/FilledInput/FilledInput.js:90:    /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/FilledInput/FilledInput.js:91:    disabled: {},
packages/material-ui/src/FormControlLabel/FormControlLabel.js:41:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/FormControlLabel/FormControlLabel.js:42:  disabled: {},
packages/material-ui/src/FormHelperText/FormHelperText.js:25:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/FormHelperText/FormHelperText.js:26:  disabled: {},
packages/material-ui/src/FormLabel/FormLabel.js:34:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/FormLabel/FormLabel.js:35:  disabled: {},
packages/material-ui/src/IconButton/IconButton.js:75:  /* Pseudo-class applied to the root element if `disabled={true}`. */
packages/material-ui/src/IconButton/IconButton.js:76:  disabled: {},
packages/material-ui/src/Input/Input.js:25:    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/Input/Input.js:26:    disabled: {},
packages/material-ui/src/InputBase/InputBase.js:59:    /* Styles applied to the root element if `disabled={true}`. */
packages/material-ui/src/InputBase/InputBase.js:60:    disabled: {},
36:| <span class="prop-name">disabled</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the list item will be disabled. |
57:| <span class="prop-name">disabled</span> | <span class="prop-name">.Mui-disabled</span> | Pseudo-class applied to the inner `component` element if `disabled={true}`.
packages/material-ui/test/typescript/components.spec.tsx
packages/material-ui/src/index.d.ts
packages/material-ui/src/Menu/Menu.d.ts
packages/material-ui/src/MenuItem/index.d.ts
packages/material-ui/src/MenuItem/MenuItem.d.ts
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/Select/Select.d.ts
packages/material-ui/src/MenuList/MenuList.d.ts
37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:87:    TooltipClasses,
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.d.ts:23:  TooltipClasses?: TooltipProps['classes'];
packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js:7:  getClasses,
packages/material-ui/src/Link/Link.d.ts:9:      TypographyClasses?: TypographyProps['classes'];
packages/material-ui/src/Link/Link.js:65:    TypographyClasses,
packages/material-ui/src/Menu/Menu.js:50:    PopoverClasses,
packages/material-ui/src/Menu/Menu.d.ts:84:  PopoverClasses?: PopoverProps['classes'];

~~~

**Assistant**

~~~
Writing the tests first: the issue's case, the enabled case, and `dense`, which must keep working.
~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.test.js",
 "old": "  describe('mount', () => {\n",
 "new": "  describe('prop: classes', () => {\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    it('should have the disabled pseudo-class', () => {\n      assert.strictEqual(classes.disabled, 'Mui-disabled');\n    });\n\n    ['disabled', 'dense', 'selected'].forEach((name) => {\n      it(`should apply the ${name} class without warning when ${name}`, () => {\n        const wrapper = mount(<MenuItem {...{ [name]: true }} classes={{ [name]: 'custom' }} />);\n        assert.strictEqual(wrapper.find('li').hasClass('custom'), true);\n        assert.strictEqual(wrapper.find('li').hasClass(classes[name]), true);\n        assert.strictEqual(consoleErrorMock.callCount(), 0);\n      });\n\n      it(`should not apply the ${name} class when not ${name}`, () => {\n        const wrapper = mount(<MenuItem classes={{ [name]: 'custom' }} />);\n        assert.strictEqual(wrapper.find('li').hasClass('custom'), false);\n        assert.strictEqual(consoleErrorMock.callCount(), 0);\n      });\n    });\n\n    it('should apply the disabled class to the inner element with a secondary action', () => {\n      const wrapper = mount(\n        <MenuItem disabled classes={{ disabled: 'custom' }}>\n          <ListItemSecondaryAction>\n            <div />\n          </ListItemSecondaryAction>\n        </MenuItem>,\n      );\n      assert.strictEqual(wrapper.find('li').hasClass('custom'), false);\n      assert.strictEqual(wrapper.find('div.custom').length, 1);\n    });\n  });\n\n  describe('mount', () => {\n"
}
~~~

**Result 4**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.test.js",
 "old": "import describeConformance from '../test-utils/describeConformance';\n",
 "new": "import consoleErrorMock from 'test/utils/consoleErrorMock';\nimport describeConformance from '../test-utils/describeConformance';\n"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed && grep -rn "consoleErrorMock'" packages/material-ui/src | head -3; cat test/utils/consoleErrorMock.js; grep -n "MenuItem" -A6 packages/material-ui/test/typescript/components.spec.tsx | head -40; NODE_ENV=test npx mocha packages/material-ui/src/MenuItem/MenuItem.test.js 2>&1 | tail -80
~~~

**Result 6**

~~~
exit code 124 (went idle without ending and was stopped), 85.5s
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:6:import consoleErrorMock from 'test/utils/consoleErrorMock';
packages/material-ui/src/utils/deprecatedPropType.test.js:3:import consoleErrorMock from 'test/utils/consoleErrorMock';
packages/material-ui/src/utils/index.test.js:5:import consoleErrorMock from 'test/utils/consoleErrorMock';
/* eslint-disable no-console */
import utilFormat from 'format-util';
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
export class ConsoleMock {
  consoleErrorContainer;

  constructor(methodName) {
    this.methodName = methodName;
  }

  spy = () => {
    this.consoleErrorContainer = console[this.methodName];
    console[this.methodName] = spy();
  };

  reset = () => {
    console[this.methodName] = this.consoleErrorContainer;
    delete this.consoleErrorContainer;
  };

  callCount = () => {
    if (this.consoleErrorContainer) {
      return console[this.methodName].callCount;
    }

    throw new Error('Requested call count before spy() was called');
  };

  args = () => {
    throw new TypeError(
      'args() was removed in favor of messages(). ' +
        'Use messages() to match against the actual error message that will be displayed in the console.',
    );
  };

  /**
   * returns the formatted message for each call
   *
   * you could call console[this.methodName]("type %s", "foo") which would log
   * "type foo". If you  want to assert on the actual message use messages() instead
   */
  messages = () => {
    if (!this.consoleErrorContainer) {
      throw new Error('Requested call count before spy() was called');
    }

    /**
     * @type {import('sinon').SinonSpy}
     */
    const consoleSpy = console[this.methodName];
    return consoleSpy.args.map((loggerArgs) => {
      return utilFormat(...loggerArgs);
    });
  };
}

export const consoleWarnMock = new ConsoleMock('warn');

export default new ConsoleMock('error');
51:  MenuItem,
52-  MobileStepper,
53-  Paper,
54-  Popover,
55-  Select,
56-  Snackbar,
57-  SnackbarContent,
--
574:        <MenuItem
575-          key={option}
576-          selected={false}
577-          ref={(elem) => {
578-            elem; // $ExpectType HTMLLIElement | null
579-          }}
580-          onClick={(e) => {
--
586:        </MenuItem>
587-      ))}
588:      <MenuItem<'a'>
589-        action={(action) => {
590-          buttonActionRef.current = action;
591-        }}
592-        component="a"
593-        ref={(elem) => {
594-          elem; // $ExpectType HTMLAnchorElement | null
--
602:      </MenuItem>
603:      <MenuItem
604-        button={false}
605-        ref={(elem) => {
606-          elem; // $ExpectType HTMLLIElement | null
607-        }}
608-      />
609:      <MenuItem
610-        action={(action) => {
611-          buttonActionRef.current = action;
612-        }}
613-        // 'false' is not assignable to true | undefined
614-        button={false} // $ExpectError
615-        ref={(elem) => {
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․!!!․․․․!․

  17 passing (321ms)
  4 failing

  1) <MenuItem />
       prop: classes
         should have the disabled pseudo-class:
     AssertionError: expected undefined to equal 'Mui-disabled'
      at Context.<anonymous> (packages/material-ui/src/MenuItem/MenuItem.test.js:101:14)
      at processImmediate (node:internal/timers:466:21)

  2) <MenuItem />
       prop: classes
         should apply the disabled class without warning when disabled:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/MenuItem/MenuItem.test.js:107:16)
      at processImmediate (node:internal/timers:466:21)

  3) <MenuItem />
       prop: classes
         should not apply the disabled class when not disabled:

      AssertionError: expected 2 to equal 0
      + expected - actual

      -2
      +0

      at Context.<anonymous> (packages/material-ui/src/MenuItem/MenuItem.test.js:115:16)
      at processImmediate (node:internal/timers:466:21)

  4) <MenuItem />
       prop: classes
         should apply the disabled class to the inner element with a secondary action:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.<anonymous> (packages/material-ui/src/MenuItem/MenuItem.test.js:128:14)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The four failures are exactly the issue; `dense` and `selected` already pass. Now the fix, covering runtime code, types and API docs.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.js",
 "old": "    minHeight: 'auto',\n  },\n});",
 "new": "    minHeight: 'auto',\n  },\n  /* Pseudo-class applied to the inner `component` element if `disabled={true}`. */\n  disabled: {},\n});"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.js",
 "old": "classes={{ dense: classes.dense }}",
 "new": "classes={{ dense: classes.dense, disabled: classes.disabled }}"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.d.ts",
 "old": "'selected' | 'dense';",
 "new": "'selected' | 'dense' | 'disabled';"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.d.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "docs/pages/api-docs/menu-item.md",
 "old": "Styles applied to the root element if dense.\n",
 "new": "Styles applied to the root element if dense.\n| <span class=\"prop-name\">disabled</span> | <span class=\"prop-name\">.Mui-disabled</span> | Pseudo-class applied to the inner `component` element if `disabled={true}`.\n"
}
~~~

**Result 10**

~~~
Edited docs/pages/api-docs/menu-item.md (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "      <MenuItem\n        button={false}\n        ref={(elem) => {\n          elem; // $ExpectType HTMLLIElement | null\n        }}\n      />",
 "new": "      <MenuItem disabled classes={{ dense: 'dense', disabled: 'disabled' }} />\n      <MenuItem\n        button={false}\n        ref={(elem) => {\n          elem; // $ExpectType HTMLLIElement | null\n        }}\n      />"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui/src/{MenuItem,ListItem,Menu,MenuList,Select,TablePagination,TextField}/*.test.js 2>&1 | tail -30; npx eslint packages/material-ui/src/MenuItem --ext .js; npx prettier --check packages/material-ui/src/MenuItem/*; cd packages/material-ui && time npx tsc -p tsconfig.test.json | tail; cd /testbed; git status --short",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
exit code 0, 18.7s
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:216:43)
      at processImmediate (node:internal/timers:466:21)

  2) <Select />
       "after each" hook for "should get selected element from arguments":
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



Checking formatting...
All matched files use Prettier code style!
../../node_modules/@types/react-dom/index.d.ts(44,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,59): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,75): error TS1005: ',' expected.

real	0m5.099s
user	0m5.494s
sys	0m0.879s
 M docs/pages/api-docs/menu-item.md
 M package.json
 M packages/material-ui/src/MenuItem/MenuItem.d.ts
 M packages/material-ui/src/MenuItem/MenuItem.js
 M packages/material-ui/src/MenuItem/MenuItem.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The two Select failures (`performance.mark`) and the `@types/react-dom` syntax errors look environmental, and those syntax errors also stop `tsc` from reporting type errors. I'll check both directly.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed && for f in MenuItem ListItem Menu MenuList TablePagination TextField Snackbar Select; do echo \"== $f\"; NODE_ENV=test npx mocha --exit packages/material-ui/src/$f/*.test.js 2>&1 | grep -E \"passing|failing|TypeError|AssertionError\" | sort | uniq -c; done\ngrep -n \"useFakeTimers\" packages/material-ui/src/S{elect,nackbar}/*.test.js\ncd packages/material-ui && node -e '\nconst ts=require(\"typescript\");const c=ts.getParsedCommandLineOfConfigFile(\"tsconfig.test.json\",{}, {...ts.sys,onUnRecoverableConfigFileDiagnostic:console.error});\nconst p=ts.createProgram(c.fileNames,c.options);\nfor(const s of p.getSourceFiles()){ if(!/MenuItem\\/|typescript\\/components.spec|styles\\/overrides/.test(s.fileName))continue;\nconst d=p.getSemanticDiagnostics(s);console.log(s.fileName,d.length);d.forEach(x=>console.log(s.getLineAndCharacterOfPosition(x.start).line+1,ts.flattenDiagnosticMessageText(x.messageText,\"\\n\").slice(0,300)))}'\ncd /testbed; git diff -- packages/material-ui/src/MenuItem/MenuItem.js packages/material-ui/src/MenuItem/MenuItem.d.ts docs",
 "timeout_s": 600
}
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed && D=$(mktemp -d) && git archive HEAD | tar x -C $D && ln -s /testbed/node_modules $D/node_modules && cd $D && NODE_ENV=test npx mocha --exit packages/material-ui/src/Select/Select.test.js 2>&1 | grep -E \"passing|failing|TypeError|AssertionError|Error:\"",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 28.5s
== MenuItem
      1   21 passing (297ms)
== ListItem
      1   19 passing (446ms)
== Menu
      1   20 passing (597ms)
== MenuList
      1   10 passing (278ms)
== TablePagination
      1   16 passing (756ms)
== TextField
      1   21 passing (456ms)
== Snackbar
      4      TypeError: performance.mark is not a function
      1   4 failing
      1   5 passing (253ms)
== Select
      2      TypeError: performance.mark is not a function
      1   2 failing
      1   20 passing (923ms)
packages/material-ui/src/Select/Select.test.js:10:import { spy, stub, useFakeTimers } from 'sinon';
packages/material-ui/src/Select/Select.test.js:207:      clock = useFakeTimers();
packages/material-ui/src/Select/Select.test.js:501:      clock = useFakeTimers();
packages/material-ui/src/Select/Select.test.js:589:      clock = useFakeTimers();
packages/material-ui/src/Snackbar/Snackbar.test.js:3:import { spy, useFakeTimers } from 'sinon';
packages/material-ui/src/Snackbar/Snackbar.test.js:54:      clock = useFakeTimers();
packages/material-ui/src/Snackbar/Snackbar.test.js:109:      clock = useFakeTimers();
packages/material-ui/src/Snackbar/Snackbar.test.js:249:      clock = useFakeTimers();
packages/material-ui/src/Snackbar/Snackbar.test.js:331:      clock = useFakeTimers();
/testbed/packages/material-ui/src/MenuItem/MenuItem.d.ts 0
/testbed/packages/material-ui/src/MenuItem/index.d.ts 0
/testbed/packages/material-ui/src/styles/overrides.d.ts 0
/testbed/packages/material-ui/src/MenuItem/MenuItem.test.js 0
diff --git a/docs/pages/api-docs/menu-item.md b/docs/pages/api-docs/menu-item.md
index 1fbf2421d..c732c306d 100644
--- a/docs/pages/api-docs/menu-item.md
+++ b/docs/pages/api-docs/menu-item.md
@@ -45,6 +45,7 @@ Any other props supplied will be provided to the root element ([ListItem](/api/l
 | <span class="prop-name">gutters</span> | <span class="prop-name">.MuiMenuItem-gutters</span> | Styles applied to the root element if `disableGutters={false}`.
 | <span class="prop-name">selected</span> | <span class="prop-name">.Mui-selected</span> | Styles applied to the root element if `selected={true}`.
 | <span class="prop-name">dense</span> | <span class="prop-name">.MuiMenuItem-dense</span> | Styles applied to the root element if dense.
+| <span class="prop-name">disabled</span> | <span class="prop-name">.Mui-disabled</span> | Pseudo-class applied to the inner `component` element if `disabled={true}`.

 You can override the style of the component thanks to one of these customization points:

diff --git a/packages/material-ui/src/MenuItem/MenuItem.d.ts b/packages/material-ui/src/MenuItem/MenuItem.d.ts
index a412b4cbc..00e334d2c 100644
--- a/packages/material-ui/src/MenuItem/MenuItem.d.ts
+++ b/packages/material-ui/src/MenuItem/MenuItem.d.ts
@@ -3,7 +3,7 @@ import { OverridableComponent, OverrideProps } from '../OverridableComponent';
 import { ExtendButtonBase } from '../ButtonBase';
 import { Omit } from '@material-ui/types';

-export type MenuItemClassKey = 'root' | 'gutters' | 'selected' | 'dense';
+export type MenuItemClassKey = 'root' | 'gutters' | 'selected' | 'dense' | 'disabled';

 export type MenuItemTypeMap<P = {}, D extends React.ElementType = 'li'> = Omit<
   ListItemTypeMap<P, D>,
diff --git a/packages/material-ui/src/MenuItem/MenuItem.js b/packages/material-ui/src/MenuItem/MenuItem.js
index fa0eee22a..297f34819 100644
--- a/packages/material-ui/src/MenuItem/MenuItem.js
+++ b/packages/material-ui/src/MenuItem/MenuItem.js
@@ -29,6 +29,8 @@ export const styles = (theme) => ({
     ...theme.typography.body2,
     minHeight: 'auto',
   },
+  /* Pseudo-class applied to the inner `component` element if `disabled={true}`. */
+  disabled: {},
 });

 const MenuItem = React.forwardRef(function MenuItem(props, ref) {
@@ -55,7 +57,7 @@ const MenuItem = React.forwardRef(function MenuItem(props, ref) {
       component={component}
       selected={selected}
       disableGutters={disableGutters}
-      classes={{ dense: classes.dense }}
+      classes={{ dense: classes.dense, disabled: classes.disabled }}
       className={clsx(
         classes.root,
         {

~~~

**Result 14**

~~~
exit code 0, 13.4s
  20 passing (2s)
  2 failing
     TypeError: performance.mark is not a function
     TypeError: performance.mark is not a function

~~~

**Assistant**

~~~
The Select failures also happen on a clean checkout. The typed spec wasn't in that program, so I'll check it separately.
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed/packages/material-ui && cat tsconfig.json tsconfig.test.json; node -e '\nconst ts=require(\"typescript\");const c=ts.getParsedCommandLineOfConfigFile(\"tsconfig.json\",{noEmit:true}, {...ts.sys,onUnRecoverableConfigFileDiagnostic:console.error});\nconst f=require(\"path\").resolve(\"test/typescript/components.spec.tsx\");\nconst p=ts.createProgram([f],c.options);const s=p.getSourceFile(f);\nconst d=p.getSemanticDiagnostics(s);console.log(\"diags\",d.length);d.forEach(x=>{const l=s.getLineAndCharacterOfPosition(x.start).line;console.log(l+1,s.text.split(\"\\n\")[l].trim().slice(0,90),\"|\",ts.flattenDiagnosticMessageText(x.messageText,\" \").slice(0,120))})'; grep -n \"MenuItem disabled\" test/typescript/components.spec.tsx",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 8.3s
{
  "extends": "../../tsconfig"
}
{
  "extends": "./tsconfig",
  "compilerOptions": {
    "types": ["mocha", "node", "react"]
  },
  "include": ["../../test/utils/createDOM.d.ts", "../../test/utils/init.d.ts", "src/**/*.test.js"]
}
diags 2
151 <Avatar component={TestOverride} onClick={log} /> | No overload matches this call.   Overload 1 of 2, '(props: { component: ForwardRefExoticComponent<{ x?: number | undefin
615 button={false} // $ExpectError | No overload matches this call.   The last overload gave the following error.     Type 'false' is not assignable to type
603:      <MenuItem disabled classes={{ dense: 'dense', disabled: 'disabled' }} />

~~~

**Assistant**

~~~
`MenuItem` now accepts a `disabled` key in `classes` and passes it to the inner `ListItem`, the same way it does for `dense`. The class is applied when the item is disabled, and the warning is gone.

**What changed**
- `MenuItem.js`: added the `disabled` style rule (global class `.Mui-disabled`, as in `ListItem`) and passed it through to `ListItem`.
- `MenuItem.d.ts`: added `'disabled'` to `MenuItemClassKey`, so it also type-checks in theme overrides.
- `docs/pages/api-docs/menu-item.md`: added the matching CSS row. I edited this generated file by hand and didn't run `yarn docs:api`.

**Tests**
- I added `MenuItem` tests for `disabled`, `dense` and `selected`, each on and off with no warning, plus a disabled item with a secondary action. The `disabled` cases failed before the fix, and all 21 tests in the file pass now.
- I also added a typed example to `components.spec.tsx`, and it type-checks.
- The `ListItem`, `Menu`, `MenuList`, `TablePagination` and `TextField` tests pass.

**Existing problems in this environment**
- Two `Select` tests fail with `performance.mark is not a function`. They fail the same way on a clean checkout.
- `tsc` stops on syntax errors in the installed `@types/react-dom`, so I ran the type check on the affected files directly. The only unexpected error is on an `Avatar` line in `components.spec.tsx` that I didn't touch.

**Other `ListItem` classes:** keys such as `divider` and `focusVisible` still can't be set through `MenuItem`, since the issue only asks for `disabled`. If you want them all, a `ListItemClasses` prop would fit the existing pattern (`PopoverClasses` on `Menu`, `TypographyClasses` on `Link`).
~~~

Session completed.
