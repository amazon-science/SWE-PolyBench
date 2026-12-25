# mui__material-ui-11451

Local evaluation result: resolved.

Submitted patch SHA-256: `ee5ba1701ef6838c4d8d0be8ebac7263883be28b5e382ff3bd4015dfce2b6c60`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rn "focusVisible" packages/*/src docs/src pages --include=*.js --include=*.ts --include=*.tsx --include=*.md -l | grep -v node_modules; cat packages/material-ui/src/ListItem/ListItem.js packages/material-ui/src/ListItem/ListItem.d.ts packages/material-ui/src/MenuItem/MenuItem.js packages/material-ui/src/MenuItem/MenuItem.d.ts; grep -n '"test\|"lint\|"typesc\|"docs:api\|"prettier' package.json
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/ListItem/ListItem.test.js packages/material-ui/src/MenuItem/MenuItem.test.js; cat packages/material-ui/src/ButtonBase/ButtonBase.js; grep -rn "focusVisible" packages/*/src --include=*.js --include=*.ts --include=*.tsx | grep -v "ButtonBase/"; git log --oneline -8 -S focusVisibleClassName
~~~

**Result 1**

~~~
exit code 0, 1.2s
04fae47c2 [BACKERS] Add 3 new backers :)
8667b66ba [docs] Specify correct corner to locate directional toggle (#11479)
fe3512955 [Backdrop] Fix export paths (#11481)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/Button/Button.d.ts
packages/material-ui/src/Button/Button.js
packages/material-ui/src/ListItem/ListItem.js
packages/material-ui/src/ListItem/ListItem.d.ts
packages/material-ui/src/styles/MuiThemeProvider.test.js
packages/material-ui/src/ButtonBase/ButtonBase.test.js
packages/material-ui/src/ButtonBase/ButtonBase.js
packages/material-ui/src/ButtonBase/ButtonBase.d.ts
packages/material-ui/src/ButtonBase/focusVisible.d.ts
packages/material-ui/src/ButtonBase/focusVisible.js
docs/src/pages/demos/buttons/ButtonBases.js
pages/api/list-item.md
pages/api/button.md
pages/api/button-base.md
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import ButtonBase from '../ButtonBase';
import { isMuiElement } from '../utils/reactHelpers';

export const styles = theme => ({
  root: {
    display: 'flex',
    justifyContent: 'flex-start',
    alignItems: 'center',
    position: 'relative',
    textDecoration: 'none',
    width: '100%',
    boxSizing: 'border-box',
    textAlign: 'left',
  },
  container: {
    position: 'relative',
  },
  focusVisible: {
    backgroundColor: theme.palette.action.hover,
  },
  default: {
    paddingTop: 12,
    paddingBottom: 12,
  },
  dense: {
    paddingTop: theme.spacing.unit,
    paddingBottom: theme.spacing.unit,
  },
  disabled: {
    opacity: 0.5,
  },
  divider: {
    borderBottom: `1px solid ${theme.palette.divider}`,
    backgroundClip: 'padding-box',
  },
  gutters: theme.mixins.gutters(),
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
  secondaryAction: {
    // Add some space to avoid collision as `ListItemSecondaryAction`
    // is absolutely positionned.
    paddingRight: theme.spacing.unit * 4,
  },
});

class ListItem extends React.Component {
  getChildContext() {
    return {
      dense: this.props.dense || this.context.dense || false,
    };
  }

  render() {
    const {
      button,
      children: childrenProp,
      classes,
      className: classNameProp,
      component: componentProp,
      ContainerComponent,
      ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
      dense,
      disabled,
      disableGutters,
      divider,
      ...other
    } = this.props;

    const isDense = dense || this.context.dense || false;
    const children = React.Children.toArray(childrenProp);
    const hasAvatar = children.some(value => isMuiElement(value, ['ListItemAvatar']));
    const hasSecondaryAction =
      children.length && isMuiElement(children[children.length - 1], ['ListItemSecondaryAction']);

    const className = classNames(
      classes.root,
      isDense || hasAvatar ? classes.dense : classes.default,
      {
        [classes.gutters]: !disableGutters,
        [classes.divider]: divider,
        [classes.disabled]: disabled,
        [classes.button]: button,
        [classes.secondaryAction]: hasSecondaryAction,
      },
      classNameProp,
    );

    const componentProps = { className, disabled, ...other };
    let Component = componentProp || 'li';

    if (button) {
      componentProps.component = componentProp || 'div';
      componentProps.focusVisibleClassName = classes.focusVisible;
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
        <ContainerComponent
          className={classNames(classes.container, ContainerClassName)}
          {...ContainerProps}
        >
          <Component {...componentProps}>{children}</Component>
          {children.pop()}
        </ContainerComponent>
      );
    }

    return <Component {...componentProps}>{children}</Component>;
  }
}

ListItem.propTypes = {
  /**
   * If `true`, the list item will be a button (using `ButtonBase`).
   */
  button: PropTypes.bool,
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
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
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func]),
  /**
   * The container component used when a `ListItemSecondaryAction` is rendered.
   */
  ContainerComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func]),
  /**
   * Properties applied to the container element when the component
   * is used to display a `ListItemSecondaryAction`.
   */
  ContainerProps: PropTypes.object,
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
   * If `true`, a 1px light border is added to the bottom of the list item.
   */
  divider: PropTypes.bool,
};

ListItem.defaultProps = {
  button: false,
  ContainerComponent: 'li',
  dense: false,
  disabled: false,
  disableGutters: false,
  divider: false,
};

ListItem.contextTypes = {
  dense: PropTypes.bool,
};

ListItem.childContextTypes = {
  dense: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiListItem' })(ListItem);
import * as React from 'react';
import { StandardProps } from '..';
import { ButtonBaseProps } from '../ButtonBase';

export interface ListItemProps
  extends StandardProps<
      ButtonBaseProps & React.LiHTMLAttributes<HTMLElement>,
      ListItemClassKey,
      'component'
    > {
  button?: boolean;
  component?: React.ReactType<ListItemProps>;
  ContainerComponent?: React.ReactType<React.HTMLAttributes<HTMLDivElement>>;
  ContainerProps?: React.HTMLAttributes<HTMLDivElement>;
  dense?: boolean;
  disabled?: boolean;
  disableGutters?: boolean;
  divider?: boolean;
}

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
  | 'secondaryAction';

declare const ListItem: React.ComponentType<ListItemProps>;

export default ListItem;
// @inheritedComponent ListItem

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import ListItem from '../ListItem';

export const styles = theme => ({
  root: {
    ...theme.typography.subheading,
    height: theme.spacing.unit * 3,
    boxSizing: 'content-box',
    width: 'auto',
    overflow: 'hidden',
    textOverflow: 'ellipsis',
    whiteSpace: 'nowrap',
    paddingLeft: theme.spacing.unit * 2,
    paddingRight: theme.spacing.unit * 2,
    '&$selected': {
      backgroundColor: theme.palette.action.selected,
    },
  },
  selected: {},
});

function MenuItem(props) {
  const { classes, className, component, selected, role, ...other } = props;

  return (
    <ListItem
      button
      role={role}
      tabIndex={-1}
      className={classNames(classes.root, { [classes.selected]: selected }, className)}
      component={component}
      {...other}
    />
  );
}

MenuItem.propTypes = {
  /**
   * Menu item contents.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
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
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func]),
  /**
   * @ignore
   */
  role: PropTypes.string,
  /**
   * Use to apply selected styling.
   */
  selected: PropTypes.bool,
};

MenuItem.defaultProps = {
  component: 'li',
  role: 'menuitem',
  selected: false,
};

export default withStyles(styles, { name: 'MuiMenuItem' })(MenuItem);
import * as React from 'react';
import { StandardProps } from '..';
import { ListItemProps } from '../ListItem';

export interface MenuItemProps extends StandardProps<ListItemProps, MenuItemClassKey> {
  component?: React.ReactType<MenuItemProps>;
  role?: string;
  selected?: boolean;
}

export type MenuItemClassKey = 'root' | 'selected';

declare const MenuItem: React.ComponentType<MenuItemProps>;

export default MenuItem;
25:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development && babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
35:    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
36:    "prettier": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore | xargs prettier --write",
41:    "test": "yarn lint && yarn flow && yarn typescript && yarn test:unit",
42:    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
43:    "test:watch": "yarn test:unit --watch",
44:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
45:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
46:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
47:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
48:    "typescript": "tsc -p tsconfig.json",
133:    "prettier": "^1.8.2",
160:    "typescript": "^2.6.1",

~~~

**Result 2**

~~~
exit code 0, 5.0s
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import ListItemText from '../ListItemText';
import ListItemSecondaryAction from '../ListItemSecondaryAction';
import ListItem from './ListItem';
import ListItemAvatar from '../ListItemAvatar';
import Avatar from '../Avatar';
import ButtonBase from '../ButtonBase';

describe('<ListItem />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<ListItem />);
  });

  it('should render a div', () => {
    const wrapper = shallow(<ListItem component="div" />);
    assert.strictEqual(wrapper.name(), 'div');
  });

  it('should render a li', () => {
    const wrapper = shallow(<ListItem />);
    assert.strictEqual(wrapper.name(), 'li');
  });

  it('should render with the user, root and gutters classes', () => {
    const wrapper = shallow(<ListItem className="woofListItem" />);
    assert.strictEqual(wrapper.hasClass('woofListItem'), true);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.gutters), true, 'should have the gutters class');
  });

  it('should disable the gutters', () => {
    const wrapper = shallow(<ListItem disableGutters />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(
      wrapper.hasClass(classes.gutters),
      false,
      'should not have the gutters class',
    );
  });

  it('should use dense class when ListItemAvatar is present', () => {
    const wrapper = shallow(
      <ListItem>
        <ListItemAvatar>
          <Avatar />
        </ListItemAvatar>
      </ListItem>,
      {
        context: {
          dense: false,
        },
      },
    );

    assert.strictEqual(wrapper.hasClass(classes.dense), true);
  });

  describe('prop: button', () => {
    it('should render a div', () => {
      const wrapper = shallow(<ListItem button />);
      assert.strictEqual(wrapper.props().component, 'div');
    });
  });

  describe('prop: component', () => {
    it('should change the component', () => {
      const wrapper = shallow(<ListItem button component="a" />);
      assert.strictEqual(wrapper.props().component, 'a');
    });

    it('should change the component', () => {
      const wrapper = shallow(<ListItem button component="li" />);
      assert.strictEqual(wrapper.props().component, 'li');
    });
  });

  describe('context: dense', () => {
    it('should forward the context', () => {
      const wrapper = shallow(<ListItem />);
      assert.strictEqual(
        wrapper.instance().getChildContext().dense,
        false,
        'dense should be false by default',
      );

      wrapper.setProps({ dense: true });
      assert.strictEqual(
        wrapper.instance().getChildContext().dense,
        true,
        'dense should be true when set',
      );
    });
  });

  describe('secondary action', () => {
    it('should wrap with a container', () => {
      const wrapper = shallow(
        <ListItem>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      assert.strictEqual(wrapper.hasClass(classes.container), true);
      assert.strictEqual(wrapper.type(), 'li');
      assert.strictEqual(wrapper.childAt(0).type(), 'div');
    });

    it('should accept a component property', () => {
      const wrapper = shallow(
        <ListItem component="span">
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      assert.strictEqual(wrapper.hasClass(classes.container), true);
      assert.strictEqual(wrapper.type(), 'li');
      assert.strictEqual(wrapper.childAt(0).type(), 'span');
    });

    it('should accet a button property', () => {
      const wrapper = shallow(
        <ListItem button>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      assert.strictEqual(wrapper.hasClass(classes.container), true);
      assert.strictEqual(wrapper.type(), 'li');
      assert.strictEqual(wrapper.childAt(0).type(), ButtonBase);
    });

    it('should accept a ContainerComponent property', () => {
      const wrapper = shallow(
        <ListItem ContainerComponent="div">
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      assert.strictEqual(wrapper.hasClass(classes.container), true);
      assert.strictEqual(wrapper.type(), 'div');
      assert.strictEqual(wrapper.childAt(0).type(), 'div');
    });

    it('should allow customization of the wrapper', () => {
      const wrapper = shallow(
        <ListItem ContainerProps={{ className: 'bubu' }}>
          <ListItemText primary="primary" />
          <ListItemSecondaryAction />
        </ListItem>,
      );
      assert.strictEqual(wrapper.hasClass(classes.container), true);
      assert.strictEqual(wrapper.hasClass('bubu'), true);
    });
  });
});
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createShallow, getClasses, createMount } from '../test-utils';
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
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a button ListItem with with ripple', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.type(), ListItem);
    assert.strictEqual(wrapper.props().button, true, 'should have the button prop');
    assert.strictEqual(wrapper.props().disableRipple, undefined, 'should have a ripple');
  });

  it('should render with the user and root classes', () => {

...[4725 characters omitted]...
xtProps.disabled && prevState.focusVisible) {
      return {
        focusVisible: false,
        lastDisabled: nextProps.disabled,
      };
    }

    return {
      lastDisabled: nextProps.disabled,
    };
  }

  state = {};

  componentDidMount() {
    this.button = ReactDOM.findDOMNode(this);
    listenForFocusKeys(ownerWindow(this.button));

    if (this.props.action) {
      this.props.action({
        focusVisible: () => {
          this.setState({ focusVisible: true });
          this.button.focus();
        },
      });
    }
  }

  componentDidUpdate(prevProps, prevState) {
    if (
      this.props.focusRipple &&
      !this.props.disableRipple &&
      !prevState.focusVisible &&
      this.state.focusVisible
    ) {
      this.ripple.pulsate();
    }
  }

  componentWillUnmount() {
    this.button = null;
    clearTimeout(this.focusVisibleTimeout);
  }

  onFocusVisibleHandler = event => {
    this.keyDown = false;
    this.setState({ focusVisible: true });

    if (this.props.onFocusVisible) {
      this.props.onFocusVisible(event);
    }
  };

  onRippleRef = node => {
    this.ripple = node;
  };

  ripple = null;
  keyDown = false; // Used to help track keyboard activation keyDown
  button = null;
  focusVisibleTimeout = null;
  focusVisibleCheckTime = 50;
  focusVisibleMaxCheckTimes = 5;

  handleKeyDown = event => {
    const { component, focusRipple, onKeyDown, onClick } = this.props;
    const key = keycode(event);

    // Check if key is already down to avoid repeats being counted as multiple activations
    if (focusRipple && !this.keyDown && this.state.focusVisible && this.ripple && key === 'space') {
      this.keyDown = true;
      event.persist();
      this.ripple.stop(event, () => {
        this.ripple.start(event);
      });
    }

    if (onKeyDown) {
      onKeyDown(event);
    }

    // Keyboard accessibility for non interactive elements
    if (
      event.target === event.currentTarget &&
      component &&
      component !== 'button' &&
      (key === 'space' || key === 'enter')
    ) {
      event.preventDefault();
      if (onClick) {
        onClick(event);
      }
    }
  };

  handleKeyUp = event => {
    if (
      this.props.focusRipple &&
      keycode(event) === 'space' &&
      this.ripple &&
      this.state.focusVisible
    ) {
      this.keyDown = false;
      event.persist();
      this.ripple.stop(event, () => this.ripple.pulsate(event));
    }
    if (this.props.onKeyUp) {
      this.props.onKeyUp(event);
    }
  };

  handleMouseDown = createRippleHandler(this, 'MouseDown', 'start', () => {
    clearTimeout(this.focusVisibleTimeout);
    if (this.state.focusVisible) {
      this.setState({ focusVisible: false });
    }
  });

  handleMouseUp = createRippleHandler(this, 'MouseUp', 'stop');

  handleMouseLeave = createRippleHandler(this, 'MouseLeave', 'stop', event => {
    if (this.state.focusVisible) {
      event.preventDefault();
    }
  });

  handleTouchStart = createRippleHandler(this, 'TouchStart', 'start');

  handleTouchEnd = createRippleHandler(this, 'TouchEnd', 'stop');

  handleTouchMove = createRippleHandler(this, 'TouchMove', 'stop');

  handleBlur = createRippleHandler(this, 'Blur', 'stop', () => {
    clearTimeout(this.focusVisibleTimeout);
    if (this.state.focusVisible) {
      this.setState({ focusVisible: false });
    }
  });

  handleFocus = event => {
    if (this.props.disabled) {
      return;
    }

    // Fix for https://github.com/facebook/react/issues/7769
    if (!this.button) {
      this.button = event.currentTarget;
    }

    event.persist();
    detectFocusVisible(this, this.button, () => {
      this.onFocusVisibleHandler(event);
    });

    if (this.props.onFocus) {
      this.props.onFocus(event);
    }
  };

  render() {
    const {
      action,
      buttonRef,
      centerRipple,
      children,
      classes,
      className: classNameProp,
      component,
      disabled,
      disableRipple,
      focusRipple,
      focusVisibleClassName,
      onBlur,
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
      tabIndex,
      TouchRippleProps,
      type,
      ...other
    } = this.props;

    const className = classNames(
      classes.root,
      {
        [classes.disabled]: disabled,
        [classes.focusVisible]: this.state.focusVisible,
        [focusVisibleClassName]: this.state.focusVisible,
      },
      classNameProp,
    );

    const buttonProps = {};

    let ComponentProp = component;

    if (!ComponentProp) {
      if (other.href) {
        ComponentProp = 'a';
      } else {
        ComponentProp = 'button';
      }
    }

    if (ComponentProp === 'button') {
      buttonProps.type = type || 'button';
      buttonProps.disabled = disabled;
    } else {
      buttonProps.role = 'button';
    }

    return (
      <ComponentProp
        onBlur={this.handleBlur}
        onFocus={this.handleFocus}
        onKeyDown={this.handleKeyDown}
        onKeyUp={this.handleKeyUp}
        onMouseDown={this.handleMouseDown}
        onMouseLeave={this.handleMouseLeave}
        onMouseUp={this.handleMouseUp}
        onTouchEnd={this.handleTouchEnd}
        onTouchMove={this.handleTouchMove}
        onTouchStart={this.handleTouchStart}
        tabIndex={disabled ? '-1' : tabIndex}
        className={className}
        ref={buttonRef}
        {...buttonProps}
        {...other}
      >
        {children}
        {!disableRipple && !disabled ? (
          <TouchRipple innerRef={this.onRippleRef} center={centerRipple} {...TouchRippleProps} />
        ) : null}
      </ComponentProp>
    );
  }
}

ButtonBase.propTypes = {
  /**
   * Callback fired when the component mounts.
   * This is useful when you want to trigger an action programmatically.
   * It currently only supports `focusVisible()` action.
   *
   * @param {object} actions This object contains all possible actions
   * that can be triggered programmatically.
   */
  action: PropTypes.func,
  /**
   * Use that property to pass a ref callback to the native button component.
   */
  buttonRef: PropTypes.func,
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
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   * The default value is a `button`.
   */
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func]),
  /**
   * If `true`, the base button will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the ripple effect will be disabled.
   */
  disableRipple: PropTypes.bool,
  /**
   * If `true`, the base button will have a keyboard focus ripple.
   * `disableRipple` must also be `false`.
   */
  focusRipple: PropTypes.bool,
  /**
   * This property can help a person know which element has the keyboard focus.
   * The class name will be applied when the element gain the focus throught a keyboard interaction.
   * It's a polyfill for the [CSS :focus-visible feature](https://drafts.csswg.org/selectors-4/#the-focus-visible-pseudo).
   * The rational for using this feature [is explain here](https://github.com/WICG/focus-visible/blob/master/explainer.md).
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
   * @ignore
   */
  type: PropTypes.string,
};

ButtonBase.defaultProps = {
  centerRipple: false,
  disableRipple: false,
  focusRipple: false,
  tabIndex: '0',
  type: 'button',
};

export default withStyles(styles, { name: 'MuiButtonBase' })(ButtonBase);
packages/material-ui/src/Button/Button.d.ts:26:  | 'focusVisible'
packages/material-ui/src/Button/Button.js:78:    '&$focusVisible': {
packages/material-ui/src/Button/Button.js:122:  focusVisible: {},
packages/material-ui/src/Button/Button.js:166:    focusVisibleClassName,
packages/material-ui/src/Button/Button.js:200:      focusVisibleClassName={classNames(classes.focusVisible, focusVisibleClassName)}
packages/material-ui/src/Button/Button.js:248:  focusVisibleClassName: PropTypes.string,
packages/material-ui/src/ListItem/ListItem.js:22:  focusVisible: {
packages/material-ui/src/ListItem/ListItem.js:108:      componentProps.focusVisibleClassName = classes.focusVisible;
packages/material-ui/src/ListItem/ListItem.d.ts:24:  | 'focusVisible'
packages/material-ui/src/styles/MuiThemeProvider.test.js:94:          focusVisible: 'MuiButtonBase-focusVisible-19',
25a89f166 [ButtonBase] Add a focusVisible action (#9712)
679beb2cd [core] Upgrade dev dependencies (#11096)
1d9e57606 [ButtonBase] Better keyboard focused story (#11090)

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "<ButtonBase|= ButtonBase|<ListItem$|<ListItem |<IconButton" packages/*/src --include=*.js | grep -v test.js; cat packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js; cat packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.d.ts
~~~

**Result 3**

~~~
exit code 0, 0.4s
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:108:      <ButtonBase
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:132:          <IconButton
packages/material-ui/src/Button/Button.js:196:    <ButtonBase
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js:97:      <ButtonBase className={className} focusRipple onClick={this.handleChange} {...other}>
packages/material-ui/src/internal/SwitchBase.js:94:      <IconButton
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js:34:        <IconButton
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js:41:        <IconButton
packages/material-ui/src/TableSortLabel/TableSortLabel.js:57:    <ButtonBase
packages/material-ui/src/ListItem/ListItem.js:109:      Component = ButtonBase;
packages/material-ui/src/MenuItem/MenuItem.js:31:    <ListItem
packages/material-ui/src/StepButton/StepButton.js:58:    <ButtonBase
packages/material-ui/src/IconButton/IconButton.js:78:    <ButtonBase
packages/material-ui/src/Tabs/TabScrollButton.js:29:    <ButtonBase className={className} onClick={onClick} tabIndex={-1} {...other}>
packages/material-ui/src/Tab/Tab.js:182:      <ButtonBase
// @inheritedComponent ButtonBase

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import ButtonBase from '../ButtonBase';
import IconButton from '../IconButton';
import withStyles from '../styles/withStyles';

export const styles = theme => {
  const transition = {
    duration: theme.transitions.duration.shortest,
  };
  return {
    root: {
      display: 'flex',
      minHeight: theme.spacing.unit * 6,
      transition: theme.transitions.create(['min-height', 'background-color'], transition),
      padding: `0 ${theme.spacing.unit * 3}px 0 ${theme.spacing.unit * 3}px`,
      '&:hover:not($disabled)': {
        cursor: 'pointer',
      },
      '&$expanded': {
        minHeight: 64,
      },
      '&$focused': {
        backgroundColor: theme.palette.grey[300],
      },
      '&$disabled': {
        opacity: 0.38,
      },
    },
    expanded: {},
    focused: {},
    disabled: {},
    content: {
      display: 'flex',
      flexGrow: 1,
      transition: theme.transitions.create(['margin'], transition),
      margin: '12px 0',
      '& > :last-child': {
        paddingRight: theme.spacing.unit * 4,
      },
      '&$expanded': {
        margin: '20px 0',
      },
    },
    expandIcon: {
      position: 'absolute',
      top: '50%',
      right: theme.spacing.unit,
      transform: 'translateY(-50%) rotate(0deg)',
      transition: theme.transitions.create('transform', transition),
      '&:hover': {
        // Disable the hover effect for the IconButton,
        // because a hover effect should apply to the entire Expand button and
        // not only to the IconButton.
        backgroundColor: 'transparent',
      },
      '&$expanded': {
        transform: 'translateY(-50%) rotate(180deg)',
      },
    },
  };
};

class ExpansionPanelSummary extends React.Component {
  state = {
    focused: false,
  };

  handleFocus = () => {
    this.setState({
      focused: true,
    });
  };

  handleBlur = () => {
    this.setState({
      focused: false,
    });
  };

  handleChange = event => {
    const { onChange, onClick } = this.props;
    if (onChange) {
      onChange(event);
    }
    if (onClick) {
      onClick(event);
    }
  };

  render() {
    const {
      children,
      classes,
      className,
      disabled,
      expanded,
      expandIcon,
      onChange,
      ...other
    } = this.props;
    const { focused } = this.state;

    return (
      <ButtonBase
        focusRipple={false}
        disableRipple
        disabled={disabled}
        component="div"
        aria-expanded={expanded}
        className={classNames(
          classes.root,
          {
            [classes.disabled]: disabled,
            [classes.expanded]: expanded,
            [classes.focused]: focused,
          },
          className,
        )}
        {...other}
        onFocusVisible={this.handleFocus}
        onBlur={this.handleBlur}
        onClick={this.handleChange}
      >
        <div className={classNames(classes.content, { [classes.expanded]: expanded })}>
          {children}
        </div>
        {expandIcon && (
          <IconButton
            disabled={disabled}
            className={classNames(classes.expandIcon, {
              [classes.expanded]: expanded,
            })}
            component="div"
            tabIndex={-1}
            aria-hidden="true"
          >
            {expandIcon}
          </IconButton>
        )}
      </ButtonBase>
    );
  }
}

ExpansionPanelSummary.propTypes = {
  /**
   * The content of the expansion panel summary.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * @ignore
   * If `true`, the summary will be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * @ignore
   * If `true`, expands the summary, otherwise collapse it.
   */
  expanded: PropTypes.bool,
  /**
   * The icon to display as the expand indicator.
   */
  expandIcon: PropTypes.node,
  /**
   * @ignore
   */
  onChange: PropTypes.func,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
};

ExpansionPanelSummary.defaultProps = {
  disabled: false,
};

ExpansionPanelSummary.muiName = 'ExpansionPanelSummary';

export default withStyles(styles, { name: 'MuiExpansionPanelSummary' })(ExpansionPanelSummary);
import * as React from 'react';
import { StandardProps } from '..';
import { ButtonBaseProps } from '../ButtonBase';

export interface ExpansionPanelSummaryProps
  extends StandardProps<ButtonBaseProps, ExpansionPanelSummaryClassKey> {
  disabled?: boolean;
  expanded?: boolean;
  expandIcon?: React.ReactNode;
  onChange?: React.ReactEventHandler<{}>;
}

export type ExpansionPanelSummaryClassKey =
  | 'root'
  | 'expanded'
  | 'focused'
  | 'disabled'
  | 'content'
  | 'expandIcon';

declare const ExpansionPanelSummary: React.ComponentType<ExpansionPanelSummaryProps>;

export default ExpansionPanelSummary;

~~~

#### 4. bash

~~~
cd /testbed; cat packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.test.js; tail -90 packages/material-ui/src/MenuItem/MenuItem.test.js; sed -n 1,45p pages/api/list-item.md; grep -n -i focusvis -B3 -A3 pages/api/button.md; grep -n -A14 -i "focusVisible" packages/material-ui/src/ButtonBase/ButtonBase.test.js | head -150; sed -n 235,255p packages/material-ui/src/Button/Button.js; cat packages/material-ui/src/CardActionArea/*.js 2>/dev/null|head -5
~~~

**Result 4**

~~~
exit code 0, 0.4s
// @flow

import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createShallow, createMount, getClasses, unwrap } from '../test-utils';
import ButtonBase from '../ButtonBase';
import ExpansionPanelSummary from './ExpansionPanelSummary';

describe('<ExpansionPanelSummary />', () => {
  let mount;
  let shallow;
  let classes;
  const ExpansionPanelSummaryNaked = unwrap(ExpansionPanelSummary);

  before(() => {
    shallow = createShallow({ dive: true });
    mount = createMount();
    classes = getClasses(<ExpansionPanelSummary />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a ButtonBase', () => {
    const wrapper = shallow(<ExpansionPanelSummary />);
    assert.strictEqual(wrapper.type(), ButtonBase);
  });

  it('should render with the user and root classes', () => {
    const wrapper = shallow(<ExpansionPanelSummary className="woofExpansionPanelSummary" />);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass('woofExpansionPanelSummary'), true);
  });

  it('should render with the content', () => {
    const wrapper = shallow(<ExpansionPanelSummary />);
    const itemsWrap = wrapper.childAt(0);
    assert.strictEqual(itemsWrap.hasClass(classes.content), true);
  });

  it('when disabled should have disabled class', () => {
    const wrapper = shallow(<ExpansionPanelSummary disabled />);
    assert.strictEqual(wrapper.hasClass(classes.disabled), true);
  });

  it('when expanded should have expanded class', () => {
    const wrapper = shallow(<ExpansionPanelSummary expanded />);
    assert.strictEqual(wrapper.hasClass(classes.expanded), true);
  });

  it('should render with the expand icon and have the expandIcon class', () => {
    const wrapper = shallow(<ExpansionPanelSummary expandIcon={<div>Icon</div>} />);
    const iconWrap = wrapper.childAt(1);
    assert.strictEqual(iconWrap.hasClass(classes.expandIcon), true);
  });

  it('handleFocus() should set focused state', () => {
    const eventMock = 'woofExpansionPanelSummary';
    const wrapper = mount(<ExpansionPanelSummaryNaked classes={{}} />);
    wrapper.instance().handleFocus(eventMock);
    assert.strictEqual(wrapper.state().focused, true);
  });

  it('handleBlur() should unset focused state', () => {
    const eventMock = 'woofExpansionPanelSummary';
    const wrapper = mount(<ExpansionPanelSummaryNaked classes={{}} />);
    wrapper.setState({ focused: true });
    wrapper.instance().handleBlur(eventMock);
    assert.strictEqual(wrapper.state().focused, false);
  });

  describe('prop: onChange', () => {
    it('should propagate call to onChange prop', () => {
      const eventMock = 'woofExpansionPanelSummary';
      const handleChange = spy();
      const wrapper = mount(<ExpansionPanelSummaryNaked classes={{}} onChange={handleChange} />);
      wrapper.instance().handleChange(eventMock);
      assert.strictEqual(handleChange.callCount, 1);
      assert.strictEqual(handleChange.calledWith(eventMock), true);
    });

    it('should not propagate call to onChange prop', () => {
      const eventMock = 'woofExpansionPanelSummary';
      const handleChange = spy();
      const wrapper = mount(<ExpansionPanelSummaryNaked classes={{}} onChange={handleChange} />);
      wrapper.setProps({ onChange: undefined });
      wrapper.instance().handleChange(eventMock);
      assert.strictEqual(handleChange.callCount, 0);
    });
  });

  describe('prop: click', () => {
    it('should trigger onClick', () => {
      const handleClick = spy();
      const wrapper = shallow(<ExpansionPanelSummary onClick={handleClick} />);
      wrapper.simulate('click');
      assert.strictEqual(handleClick.callCount, 1);
    });
  });
});
    assert.strictEqual(wrapper.props().button, true, 'should have the button prop');
    assert.strictEqual(wrapper.props().disableRipple, undefined, 'should have a ripple');
  });

  it('should render with the user and root classes', () => {
    const wrapper = shallow(<MenuItem className="woofMenuItem" />);
    assert.strictEqual(wrapper.hasClass('woofMenuItem'), true);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render with the selected class', () => {
    const wrapper = shallow(<MenuItem selected />);
    assert.strictEqual(wrapper.hasClass(classes.selected), true, 'should have the selected class');
  });

  it('should have a default role of menuitem', () => {
    const wrapper = shallow(<MenuItem />);
    assert.strictEqual(wrapper.props().role, 'menuitem', 'should have the menuitem role');
  });

  it('should have a role of option', () => {
    const wrapper = shallow(<MenuItem role="option" aria-selected={false} />);
    assert.strictEqual(wrapper.props().role, 'option', 'should have the option role');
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

      events.forEach(n => {
        const event = n.charAt(2).toLowerCase() + n.slice(3);
        wrapper.simulate(event, { persist: () => {} });
        assert.strictEqual(handlers[n].callCount, 1, `should have called the ${n} handler`);
      });
    });
  });

  describe('prop: component', () => {
    it('should be able to override the rendered component', () => {
      const wrapper = shallow(<MenuItem component="a" />);

      assert.strictEqual(wrapper.props().component, 'a');
      assert.strictEqual(wrapper.props().disableRipple, undefined);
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
---
filename: /packages/material-ui/src/ListItem/ListItem.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# ListItem



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">button</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the list item will be a button (using `ButtonBase`). |
| <span class="prop-name">children</span> | <span class="prop-type">node |  | The content of the component. |
| <span class="prop-name">classes</span> | <span class="prop-type">object |  | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">component</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;func<br> |  | The component used for the root node. Either a string to use a DOM element or a component. By default, it's a `li` when `button` is `false` and a `div` when `button` is `true`. |
| <span class="prop-name">ContainerComponent</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;func<br> | <span class="prop-default">'li'</span> | The container component used when a `ListItemSecondaryAction` is rendered. |
| <span class="prop-name">ContainerProps</span> | <span class="prop-type">object |  | Properties applied to the container element when the component is used to display a `ListItemSecondaryAction`. |
| <span class="prop-name">dense</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, compact vertical padding designed for keyboard and mouse input will be used. |
| <span class="prop-name">disableGutters</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the left and right padding is removed. |
| <span class="prop-name">divider</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, a 1px light border is added to the bottom of the list item. |

Any other properties supplied will be [spread to the root element](/guides/api#spread).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:
- `root`
- `container`
- `focusVisible`
- `default`
- `dense`
- `disabled`
- `divider`
- `gutters`
- `button`
- `secondaryAction`

Have a look at [overriding with classes](/customization/overrides#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/ListItem/ListItem.js)
for more detail.

40-- `raised`
41-- `raisedPrimary`
42-- `raisedSecondary`
43:- `focusVisible`
44-- `disabled`
45-- `fab`
46-- `mini`
147:      wrapper.setState({ focusVisible: true });
148-
149-      assert.strictEqual(
150-        wrapper.instance().ripple.pulsate.callCount,
151-        0,
152-        'should not call pulsate on the ripple',
153-      );
154-    });
155-
156-    it('should start the ripple when the mouse is pressed', () => {
157-      wrapper.instance().ripple = { start: spy() };
158-      wrapper.simulate('mouseDown', {});
159-
160-      assert.strictEqual(
161-        wrapper.instance().ripple.start.callCount,
--
249:    it('should pulsate the ripple when focusVisible', () => {
250-      wrapper.instance().ripple = { pulsate: spy() };
251:      wrapper.setState({ focusVisible: true });
252-
253-      assert.strictEqual(
254-        wrapper.instance().ripple.pulsate.callCount,
255-        1,
256-        'should call pulsate on the ripple',
257-      );
258-    });
259-
260-    it('should not stop the ripple when the mouse leaves', () => {
261-      wrapper.instance().ripple = { stop: spy() };
262-      wrapper.simulate('mouseLeave', {
263-        defaultPrevented: false,
264-        preventDefault() {
265-          this.defaultPrevented = true;
--
310:    it('should stop on blur and set focusVisible to false', () => {
311-      wrapper.instance().ripple = { stop: spy() };
312-      wrapper.simulate('blur', {});
313-
314-      assert.strictEqual(
315-        wrapper.instance().ripple.stop.callCount,
316-        1,
317-        'should call stop on the ripple',
318-      );
319:      assert.strictEqual(wrapper.state().focusVisible, false, 'should not be focusVisible');
320-    });
321-  });
322-
323-  describe('mounted tab press listener', () => {
324-    let wrapper;
325-    let instance;
326-    let button;
327-    let clock;
328-
329-    beforeEach(() => {
330-      clock = useFakeTimers();
331-      wrapper = mount(
332-        <ButtonBaseNaked theme={{}} classes={{}} id="test-button">
333-          Hello
--
354:        wrapper.state().focusVisible,
355-        false,
356-        'should not set keyboard focus before time has passed',
357-      );
358:      clock.tick(instance.focusVisibleCheckTime * instance.focusVisibleMaxCheckTimes);
359-      assert.strictEqual(
360:        wrapper.state().focusVisible,
361-        true,
362-        'should listen for tab presses and set keyboard focus',
363-      );
364-    });
365-
366-    it('should ignore the keyboard after 1s', () => {
367:      clock.tick(instance.focusVisibleCheckTime * instance.focusVisibleMaxCheckTimes);
368:      assert.strictEqual(wrapper.state().focusVisible, true, 'should think it is keyboard based');
369-      button.blur();
370:      assert.strictEqual(wrapper.state().focusVisible, false, 'should has lost the focus');
371-      button.focus();
372:      clock.tick(instance.focusVisibleCheckTime * instance.focusVisibleMaxCheckTimes);
373-      assert.strictEqual(
374:        wrapper.state().focusVisible,
375-        true,
376-        'should still think it is keyboard based',
377-      );
378-      clock.tick(1e3);
379-      button.blur();
380:      assert.strictEqual(wrapper.state().focusVisible, false, 'should has lost the focus');
381-      button.focus();
382:      clock.tick(instance.focusVisibleCheckTime * instance.focusVisibleMaxCheckTimes);
383-      assert.strictEqual(
384:        wrapper.state().focusVisible,
385-        false,
386-        'should stop think it is keyboard based',
387-      );
388-    });
389-  });
390-
391-  describe('prop: disabled', () => {
392-    it('should apply the right tabIndex', () => {
393-      const wrapper = shallow(<ButtonBase disabled>Hello</ButtonBase>);
394-      assert.strictEqual(wrapper.props().tabIndex, '-1', 'should not receive the focus');
395-    });
396-
397-    it('should also apply it when using component', () => {
398-      const wrapper = shallow(
--
408:      // We simulate a focusVisible button that is getting disabled.
409-      wrapper.setState({
410:        focusVisible: true,
411-      });
412-      wrapper.setProps({
413-        disabled: true,
414-      });
415:      assert.strictEqual(wrapper.state().focusVisible, false);
416-    });
417-
418-    it('should not apply disabled on a span', () => {
419-      const wrapper = shallow(
420-        <ButtonBase component="span" disabled>
421-          Hello
422-        </ButtonBase>,
423-      );
424-      assert.strictEqual(wrapper.props().disabled, undefined);
425-    });
426-  });
427-
428-  describe('prop: component', () => {
429-    it('should allow to use a link component', () => {
--
459:    it('onFocusVisibleHandler() should propogate call to onFocusVisible prop', () => {
460-      const eventMock = 'woofButtonBase';
461:      const onFocusVisibleSpy = spy();
462-      const wrapper = mount(
463-        <ButtonBaseNaked
464-          theme={{}}
465-          classes={{}}
466-          component="span"
467:          onFocusVisible={onFocusVisibleSpy}
468-        >
469-          Hello
470-        </ButtonBaseNaked>,
471-      );
472-      const instance = wrapper.instance();
473:      instance.onFocusVisibleHandler(eventMock);
474:      assert.strictEqual(onFocusVisibleSpy.callCount, 1);
475:      assert.strictEqual(onFocusVisibleSpy.calledWith(eventMock), true);
476-    });
477-
478-    it('should work with a functionnal component', () => {
479-      const MyLink = props => (
480-        <a href="/foo" {...props}>
  disabled: PropTypes.bool,
  /**
   * If `true`, the  keyboard focus ripple will be disabled.
   * `disableRipple` must also be true.
   */
  disableFocusRipple: PropTypes.bool,
  /**
   * If `true`, the ripple effect will be disabled.
   */
  disableRipple: PropTypes.bool,
  /**
   * @ignore
   */
  focusVisibleClassName: PropTypes.string,
  /**
   * If `true`, the button will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * The URL to link to when the button is clicked.
   * If defined, an `a` element will be used as the root node.

~~~

**Assistant**

~~~
`ListItem` overwrites the prop when `button` is set. `Button` merges it, and the other `ButtonBase` wrappers pass it through. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.test.js",
 "old": "      assert.strictEqual(wrapper.hasClass('bubu'), true);\n    });\n  });\n",
 "new": "      assert.strictEqual(wrapper.hasClass('bubu'), true);\n    });\n  });\n\n  describe('prop: focusVisibleClassName', () => {\n    it('should merge the class names', () => {\n      const wrapper = shallow(<ListItem button focusVisibleClassName=\"focusVisibleClassName\" />);\n      assert.strictEqual(wrapper.type(), ButtonBase);\n      assert.strictEqual(\n        wrapper.props().focusVisibleClassName,\n        `${classes.focusVisible} focusVisibleClassName`,\n      );\n    });\n\n    it('should only use the focusVisible class by default', () => {\n      const wrapper = shallow(<ListItem button />);\n      assert.strictEqual(wrapper.props().focusVisibleClassName, classes.focusVisible);\n    });\n\n    it('should merge the class names with a secondary action', () => {\n      const wrapper = shallow(\n        <ListItem button focusVisibleClassName=\"focusVisibleClassName\">\n          <ListItemText primary=\"primary\" />\n          <ListItemSecondaryAction />\n        </ListItem>,\n      );\n      assert.strictEqual(\n        wrapper.childAt(0).props().focusVisibleClassName,\n        `${classes.focusVisible} focusVisibleClassName`,\n      );\n    });\n\n    it('should not be forwarded to the DOM element when not a button', () => {\n      const wrapper = shallow(<ListItem focusVisibleClassName=\"focusVisibleClassName\" />);\n      assert.strictEqual(wrapper.name(), 'li');\n      assert.strictEqual('focusVisibleClassName' in wrapper.props(), false);\n    });\n  });\n"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/ListItem/ListItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/MenuItem/MenuItem.test.js",
 "old": "  describe('mount', () => {\n",
 "new": "  describe('prop: focusVisibleClassName', () => {\n    it('should apply the class name when focused with the keyboard', () => {\n      const wrapper = mount(<MenuItem focusVisibleClassName=\"focusVisibleClassName\" />);\n      assert.strictEqual(wrapper.find('li').hasClass('focusVisibleClassName'), false);\n      wrapper\n        .find('ButtonBase')\n        .instance()\n        .setState({ focusVisible: true });\n      wrapper.update();\n      assert.strictEqual(wrapper.find('li').hasClass('focusVisibleClassName'), true);\n    });\n  });\n\n  describe('mount', () => {\n"
}
~~~

#### 7. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/ListItem/ListItem.test.js packages/material-ui/src/MenuItem/MenuItem.test.js 2>&1 | tail -80
~~~

**Result 6**

~~~
Edited packages/material-ui/src/MenuItem/MenuItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
exit code 0, 12.6s


  ․․․․․․․․․․․․․․!․!!․․․․․․․․!․

  24 passing (453ms)
  4 failing

  1) <ListItem />
       prop: focusVisibleClassName
         should merge the class names:

      AssertionError: expected 'MuiListItem-focusVisible-3' to equal 'MuiListItem-focusVisible-3 focusVisibleClassName'
      + expected - actual

      -MuiListItem-focusVisible-3
      +MuiListItem-focusVisible-3 focusVisibleClassName

      at Context.<anonymous> (packages/material-ui/src/ListItem/ListItem.test.js:166:14)
      at processImmediate (node:internal/timers:466:21)

  2) <ListItem />
       prop: focusVisibleClassName
         should merge the class names with a secondary action:

      AssertionError: expected 'MuiListItem-focusVisible-3' to equal 'MuiListItem-focusVisible-3 focusVisibleClassName'
      + expected - actual

      -MuiListItem-focusVisible-3
      +MuiListItem-focusVisible-3 focusVisibleClassName

      at Context.<anonymous> (packages/material-ui/src/ListItem/ListItem.test.js:184:14)
      at processImmediate (node:internal/timers:466:21)

  3) <ListItem />
       prop: focusVisibleClassName
         should not be forwarded to the DOM element when not a button:

      AssertionError: expected true to equal false
      + expected - actual

      -true
      +false

      at Context.<anonymous> (packages/material-ui/src/ListItem/ListItem.test.js:193:14)
      at processImmediate (node:internal/timers:466:21)

  4) <MenuItem />
       prop: focusVisibleClassName
         should apply the class name when focused with the keyboard:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/MenuItem/MenuItem.test.js:105:14)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
They fail for the reason in the issue. Now the fix, following `Button`'s pattern.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "      divider,\n      ...other\n    } = this.props;",
 "new": "      divider,\n      focusVisibleClassName,\n      ...other\n    } = this.props;"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "      componentProps.focusVisibleClassName = classes.focusVisible;",
 "new": "      componentProps.focusVisibleClassName = classNames(\n        classes.focusVisible,\n        focusVisibleClassName,\n      );"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/ListItem/ListItem.js",
 "old": "  divider: PropTypes.bool,\n};",
 "new": "  divider: PropTypes.bool,\n  /**\n   * @ignore\n   */\n  focusVisibleClassName: PropTypes.string,\n};"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/ListItem/ListItem.js (1 replacement(s)).
~~~

#### 11. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/ListItem/ListItem.test.js packages/material-ui/src/MenuItem/MenuItem.test.js packages/material-ui/src/ExpansionPanelSummary/*.test.js 2>&1 | tail -40; npx eslint packages/material-ui/src/ListItem packages/material-ui/src/MenuItem; npx prettier -l packages/material-ui/src/{ListItem,MenuItem}/*.js; git diff --stat; grep -n "focusVisibleClassName" packages/material-ui/src/ButtonBase/ButtonBase.d.ts
~~~

**Result 11**

~~~
exit code 0, 27.7s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  39 passing (888ms)

 package.json                                       |  6 +++
 packages/material-ui/src/ListItem/ListItem.js      | 10 ++++-
 packages/material-ui/src/ListItem/ListItem.test.js | 35 +++++++++++++++
 packages/material-ui/src/MenuItem/MenuItem.test.js | 13 ++++++
 yarn.lock                                          | 52 ++++++++++++++++++++++
 5 files changed, 115 insertions(+), 1 deletion(-)
16:  focusVisibleClassName?: string;

~~~

**Assistant**

~~~
`MenuItem` now respects `focusVisibleClassName`: your class is applied when the item gets keyboard focus. The `ListItem`, `MenuItem` and `ExpansionPanelSummary` tests pass, and ESLint and Prettier are clean. I didn't run the full test suite or a type-check.

**Cause:** `MenuItem` passed the prop on correctly, but `ListItem` overwrote it with its own `focusVisible` class whenever `button` was set. So `<ListItem button>` had the same bug.

**Fix (`packages/material-ui/src/ListItem/ListItem.js`):** `ListItem` now combines its own class with yours, the same way `Button` does. This also works when the item has a secondary action. The typings already allowed the prop, so no `.d.ts` files changed. I marked the new prop type `@ignore`, as in `Button`, so the generated API docs stay the same.

**Behaviour change:** without `button`, `ListItem` no longer passes `focusVisibleClassName` on. This keeps an invalid attribute off the `<li>`. However, anyone using `<ListItem component={ButtonBase} focusVisibleClassName="…">` without `button` will need to add `button`.

**Other components:** the others built on `ButtonBase` already handle the prop, so I left them alone.

**Tests:** I added cases to the `ListItem` and `MenuItem` test files. They cover the combined classes, the default, secondary actions, non-button items and the class appearing on a focused `MenuItem`. The ones covering the bug failed before the fix.
~~~

Session completed.
