# mui__material-ui-17829

Local evaluation result: unresolved.

Submitted patch SHA-256: `7a7c9d2a644e76c65428de8ea7b4dc748d850dd0af5af6375dba2396d5d472be`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls packages/material-ui/src/Chip; cat packages/material-ui/src/Chip/Chip.js packages/material-ui/src/Chip/Chip.d.ts; cat package.json | grep -n '"test\|"docs\|"proptypes\|typescript"\|"t"'
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Chip/Chip.test.js; cat docs/pages/api-docs/chip.md; git log --oneline -8 -- packages/material-ui/src/Chip
~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui/src/ButtonBase/ButtonBase.js packages/material-ui/src/ButtonBase/ButtonBase.d.ts; grep -rln "Chip" packages/*/src docs/src docs/pages test --include=*.js --include=*.ts --include=*.tsx --include=*.md | grep -v "^packages/material-ui-icons" | head -60
~~~

**Result 1**

~~~
exit code 0, 2.8s
5d564f9c1 [Popper] Revert position fix (#17914)
7dec0aab1 [docs] Add demo for prominent app bar (#17894)
dd2abbbf6 [docs] Prevent layout shift when rendering ads (#17893)
 M package.json
 M yarn.lock
?? custom-reporter.js
Chip.d.ts
Chip.js
Chip.test.js
index.d.ts
index.js
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import CancelIcon from '../internal/svg-icons/Cancel';
import withStyles from '../styles/withStyles';
import { emphasize, fade } from '../styles/colorManipulator';
import useForkRef from '../utils/useForkRef';
import unsupportedProp from '../utils/unsupportedProp';
import capitalize from '../utils/capitalize';
import '../Avatar'; // So we don't have any override priority issue.

export const styles = theme => {
  const backgroundColor =
    theme.palette.type === 'light' ? theme.palette.grey[300] : theme.palette.grey[700];
  const deleteIconColor = fade(theme.palette.text.primary, 0.26);

  return {
    /* Styles applied to the root element. */
    root: {
      fontFamily: theme.typography.fontFamily,
      fontSize: theme.typography.pxToRem(13),
      display: 'inline-flex',
      alignItems: 'center',
      justifyContent: 'center',
      height: 32,
      color: theme.palette.getContrastText(backgroundColor),
      backgroundColor,
      borderRadius: 32 / 2,
      whiteSpace: 'nowrap',
      transition: theme.transitions.create(['background-color', 'box-shadow']),
      // label will inherit this from root, then `clickable` class overrides this for both
      cursor: 'default',
      // We disable the focus ring for mouse, touch and keyboard users.
      outline: 0,
      textDecoration: 'none',
      border: 'none', // Remove `button` border
      padding: 0, // Remove `button` padding
      verticalAlign: 'middle',
      boxSizing: 'border-box',
      '&$disabled': {
        opacity: 0.5,
        pointerEvents: 'none',
      },
    },
    /* Styles applied to the root element if `size="small"`. */
    sizeSmall: {
      height: 24,
    },
    /* Styles applied to the root element if `color="primary"`. */
    colorPrimary: {
      backgroundColor: theme.palette.primary.main,
      color: theme.palette.primary.contrastText,
    },
    /* Styles applied to the root element if `color="secondary"`. */
    colorSecondary: {
      backgroundColor: theme.palette.secondary.main,
      color: theme.palette.secondary.contrastText,
    },
    /* Pseudo-class applied to the root element if `disabled={true}`. */
    disabled: {},
    /* Styles applied to the root element if `onClick` is defined or `clickable={true}`. */
    clickable: {
      WebkitTapHighlightColor: 'transparent', // Remove grey highlight
      cursor: 'pointer',
      '&:hover, &:focus': {
        backgroundColor: emphasize(backgroundColor, 0.08),
      },
      '&:active': {
        boxShadow: theme.shadows[1],
        backgroundColor: emphasize(backgroundColor, 0.12),
      },
    },
    /* Styles applied to the root element if `onClick` and `color="primary"` is defined or `clickable={true}`. */
    clickableColorPrimary: {
      '&:hover, &:focus': {
        backgroundColor: emphasize(theme.palette.primary.main, 0.08),
      },
      '&:active': {
        backgroundColor: emphasize(theme.palette.primary.main, 0.12),
      },
    },
    /* Styles applied to the root element if `onClick` and `color="secondary"` is defined or `clickable={true}`. */
    clickableColorSecondary: {
      '&:hover, &:focus': {
        backgroundColor: emphasize(theme.palette.secondary.main, 0.08),
      },
      '&:active': {
        backgroundColor: emphasize(theme.palette.secondary.main, 0.12),
      },
    },
    /* Styles applied to the root element if `onDelete` is defined. */
    deletable: {
      '&:focus': {
        backgroundColor: emphasize(backgroundColor, 0.08),
      },
    },
    /* Styles applied to the root element if `onDelete` and `color="primary"` is defined. */
    deletableColorPrimary: {
      '&:focus': {
        backgroundColor: emphasize(theme.palette.primary.main, 0.2),
      },
    },
    /* Styles applied to the root element if `onDelete` and `color="secondary"` is defined. */
    deletableColorSecondary: {
      '&:focus': {
        backgroundColor: emphasize(theme.palette.secondary.main, 0.2),
      },
    },
    /* Styles applied to the root element if `variant="outlined"`. */
    outlined: {
      backgroundColor: 'transparent',
      border: `1px solid ${
        theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.23)' : 'rgba(255, 255, 255, 0.23)'
      }`,
      '$clickable&:hover, $clickable&:focus, $deletable&:focus': {
        backgroundColor: fade(theme.palette.text.primary, theme.palette.action.hoverOpacity),
      },
      '& $avatar': {
        marginLeft: 4,
      },
      '& $avatarSmall': {
        marginLeft: 2,
      },
      '& $icon': {
        marginLeft: 4,
      },
      '& $iconSmall': {
        marginLeft: 2,
      },
      '& $deleteIcon': {
        marginRight: 5,
      },
      '& $deleteIconSmall': {
        marginRight: 3,
      },
    },
    /* Styles applied to the root element if `variant="outlined"` and `color="primary"`. */
    outlinedPrimary: {
      color: theme.palette.primary.main,
      border: `1px solid ${theme.palette.primary.main}`,
      '$clickable&:hover, $clickable&:focus, $deletable&:focus': {
        backgroundColor: fade(theme.palette.primary.main, theme.palette.action.hoverOpacity),
      },
    },
    /* Styles applied to the root element if `variant="outlined"` and `color="secondary"`. */
    outlinedSecondary: {
      color: theme.palette.secondary.main,
      border: `1px solid ${theme.palette.secondary.main}`,
      '$clickable&:hover, $clickable&:focus, $deletable&:focus': {
        backgroundColor: fade(theme.palette.secondary.main, theme.palette.action.hoverOpacity),
      },
    },
    /* Styles applied to the `avatar` element. */
    avatar: {
      marginLeft: 5,
      marginRight: -6,
      width: 24,
...[3701 characters omitted]...
  icon: iconProp,
    label,
    onClick,
    onDelete,
    onKeyDown,
    onKeyUp,
    size = 'medium',
    variant = 'default',
    ...other
  } = props;

  const chipRef = React.useRef(null);
  const handleRef = useForkRef(chipRef, ref);

  const handleDeleteIconClick = event => {
    // Stop the event from bubbling up to the `Chip`
    event.stopPropagation();
    if (onDelete) {
      onDelete(event);
    }
  };

  const handleKeyDown = event => {
    if (onKeyDown) {
      onKeyDown(event);
    }

    // Ignore events from children of `Chip`.
    if (event.currentTarget !== event.target) {
      return;
    }

    if ([' ', 'Enter', 'Backspace', 'Delete', 'Escape'].indexOf(event.key) !== -1) {
      event.preventDefault();
    }
  };

  const handleKeyUp = event => {
    if (onKeyUp) {
      onKeyUp(event);
    }

    // Ignore events from children of `Chip`.
    if (event.currentTarget !== event.target) {
      return;
    }

    const key = event.key;
    if (onClick && (key === ' ' || key === 'Enter')) {
      onClick(event);
    } else if (onDelete && (key === 'Backspace' || key === 'Delete')) {
      onDelete(event);
    } else if (key === 'Escape' && chipRef.current) {
      chipRef.current.blur();
    }
  };

  const clickable = clickableProp !== false && onClick ? true : clickableProp;
  const small = size === 'small';

  let deleteIcon = null;
  if (onDelete) {
    const customClasses = clsx({
      [classes.deleteIconSmall]: small,
      [classes[`deleteIconColor${capitalize(color)}`]]:
        color !== 'default' && variant !== 'outlined',
      [classes[`deleteIconOutlinedColor${capitalize(color)}`]]:
        color !== 'default' && variant === 'outlined',
    });

    deleteIcon =
      deleteIconProp && React.isValidElement(deleteIconProp) ? (
        React.cloneElement(deleteIconProp, {
          className: clsx(deleteIconProp.props.className, classes.deleteIcon, customClasses),
          onClick: handleDeleteIconClick,
        })
      ) : (
        <CancelIcon
          className={clsx(classes.deleteIcon, customClasses)}
          onClick={handleDeleteIconClick}
        />
      );
  }

  let avatar = null;
  if (avatarProp && React.isValidElement(avatarProp)) {
    avatar = React.cloneElement(avatarProp, {
      className: clsx(classes.avatar, avatarProp.props.className, {
        [classes.avatarSmall]: small,
        [classes[`avatarColor${capitalize(color)}`]]: color !== 'default',
      }),
    });
  }

  let icon = null;
  if (iconProp && React.isValidElement(iconProp)) {
    icon = React.cloneElement(iconProp, {
      className: clsx(classes.icon, iconProp.props.className, {
        [classes.iconSmall]: small,
        [classes[`iconColor${capitalize(color)}`]]: color !== 'default',
      }),
    });
  }

  if (process.env.NODE_ENV !== 'production') {
    if (avatar && icon) {
      console.error(
        'Material-UI: the Chip component can not handle the avatar ' +
          'and the icon prop at the same time. Pick one.',
      );
    }
  }

  return (
    <Component
      role={clickable || onDelete ? 'button' : undefined}
      className={clsx(
        classes.root,
        {
          [classes.disabled]: disabled,
          [classes.sizeSmall]: small,
          [classes[`color${capitalize(color)}`]]: color !== 'default',
          [classes.clickable]: clickable,
          [classes[`clickableColor${capitalize(color)}`]]: clickable && color !== 'default',
          [classes.deletable]: onDelete,
          [classes[`deletableColor${capitalize(color)}`]]: onDelete && color !== 'default',
          [classes.outlined]: variant === 'outlined',
          [classes.outlinedPrimary]: variant === 'outlined' && color === 'primary',
          [classes.outlinedSecondary]: variant === 'outlined' && color === 'secondary',
        },
        className,
      )}
      tabIndex={clickable || onDelete ? 0 : undefined}
      onClick={onClick}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      ref={handleRef}
      {...other}
    >
      {avatar || icon}
      <span
        className={clsx(classes.label, {
          [classes.labelSmall]: small,
        })}
      >
        {label}
      </span>
      {deleteIcon}
    </Component>
  );
});

Chip.propTypes = {
  /**
   * Avatar element.
   */
  avatar: PropTypes.element,
  /**
   * This prop isn't supported.
   * Use the `component` prop if you need to change the children structure.
   */
  children: unsupportedProp,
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
   * If true, the chip will appear clickable, and will raise when pressed,
   * even if the onClick prop is not defined.
   * If false, the chip will not be clickable, even if onClick prop is defined.
   * This can be used, for example,
   * along with the component prop to indicate an anchor Chip is clickable.
   */
  clickable: PropTypes.bool,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['default', 'primary', 'secondary']),
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   */
  component: PropTypes.elementType,
  /**
   * Override the default delete icon element. Shown only if `onDelete` is set.
   */
  deleteIcon: PropTypes.element,
  /**
   * If `true`, the chip should be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * Icon element.
   */
  icon: PropTypes.element,
  /**
   * The content of the label.
   */
  label: PropTypes.node,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
  /**
   * Callback function fired when the delete icon is clicked.
   * If set, the delete icon will be shown.
   */
  onDelete: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * @ignore
   */
  onKeyUp: PropTypes.func,
  /**
   * The size of the chip.
   */
  size: PropTypes.oneOf(['small', 'medium']),
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['default', 'outlined']),
};

export default withStyles(styles, { name: 'MuiChip' })(Chip);
import * as React from 'react';
import { PropTypes } from '..';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';

export interface ChipTypeMap<P = {}, D extends React.ElementType = 'div'> {
  props: P & {
    avatar?: React.ReactElement;
    clickable?: boolean;
    color?: PropTypes.Color;
    deleteIcon?: React.ReactElement;
    disabled?: boolean;
    icon?: React.ReactElement;
    label?: React.ReactNode;
    onDelete?: React.EventHandler<any>;
    size?: 'small' | 'medium';
    variant?: 'default' | 'outlined';
  };
  defaultComponent: D;
  classKey: ChipClassKey;
}

declare const Chip: OverridableComponent<ChipTypeMap>;

export type ChipClassKey =
  | 'root'
  | 'sizeSmall'
  | 'colorPrimary'
  | 'colorSecondary'
  | 'disabled'
  | 'clickable'
  | 'clickableColorPrimary'
  | 'clickableColorSecondary'
  | 'deletable'
  | 'deletableColorPrimary'
  | 'deletableColorSecondary'
  | 'outlined'
  | 'outlinedPrimary'
  | 'outlinedSecondary'
  | 'avatar'
  | 'avatarSmall'
  | 'avatarColorPrimary'
  | 'avatarColorSecondary'
  | 'icon'
  | 'iconSmall'
  | 'iconColorPrimary'
  | 'iconColorSecondary'
  | 'label'
  | 'labelSmall'
  | 'deleteIcon'
  | 'deleteIconSmall'
  | 'deleteIconColorPrimary'
  | 'deleteIconColorSecondary'
  | 'deleteIconOutlinedColorPrimary'
  | 'deleteIconOutlinedColorSecondary';

export type ChipProps<
  D extends React.ElementType = ChipTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<ChipTypeMap<P, D>, D>;

export default Chip;
5:    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
10:    "docs:build": "yarn workspace docs build",
11:    "docs:build-sw": "yarn workspace docs build-sw",
12:    "docs:deploy": "yarn workspace docs deploy",
13:    "docs:dev": "yarn workspace docs dev",
14:    "docs:export": "yarn workspace docs export",
15:    "docs:icons": "yarn workspace docs icons",
16:    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
17:    "docs:start": "yarn workspace docs icons",
18:    "docs:i18n": "cross-env BABEL_ENV=test babel-node ./docs/scripts/i18n.js",
19:    "docs:typescript": "yarn workspace docs typescript:transpile:dev",
20:    "docs:typescript:check": "yarn workspace docs typescript",
21:    "docs:typescript:formatted": "yarn workspace docs typescript:transpile",
22:    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
33:    "test": "yarn lint && yarn typescript && yarn test:coverage",
34:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
35:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
36:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
37:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
38:    "test:umd": "yarn node packages/material-ui/test/umd/run.js",
39:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
40:    "test:watch": "yarn test:unit --watch",
41:    "typescript": "lerna run typescript --parallel"
135:    "typescript": "3.2.4",
170:    "docs"

~~~

**Result 2**

~~~
exit code 0, 0.7s
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import CheckBox from '../internal/svg-icons/CheckBox';
import { createMount, findOutermostIntrinsic, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import Avatar from '../Avatar';
import Chip from './Chip';

describe('<Chip />', () => {
  let classes;
  let mount;

  before(() => {
    classes = getClasses(<Chip />);
    mount = createMount({ strict: true });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Chip />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'span',
  }));

  describe('text only', () => {
    it('should render a div containing a label', () => {
      const wrapper = mount(<Chip label="My text Chip" />);
      const chip = wrapper.find(`.${classes.root}`).hostNodes();
      const label = chip.find(`.${classes.label}`).hostNodes();

      assert.strictEqual(chip.type(), 'div');
      assert.strictEqual(label.type(), 'span');
      assert.strictEqual(label.text(), 'My text Chip');
      assert.strictEqual(chip.hasClass(classes.root), true);
      assert.strictEqual(chip.props().tabIndex, undefined);

      assert.strictEqual(chip.hasClass(classes.root), true);
      assert.strictEqual(chip.hasClass(classes.colorPrimary), false);
      assert.strictEqual(chip.hasClass(classes.colorSecondary), false);
      assert.strictEqual(chip.hasClass(classes.clickable), false);
      assert.strictEqual(chip.hasClass(classes.clickableColorPrimary), false);
      assert.strictEqual(chip.hasClass(classes.clickableColorSecondary), false);
      assert.strictEqual(chip.hasClass(classes.deletable), false);
      assert.strictEqual(chip.hasClass(classes.deletableColorPrimary), false);
      assert.strictEqual(chip.hasClass(classes.deletableColorSecondary), false);
    });

    it('should render with the root and the primary class', () => {
      const wrapper = mount(<Chip className="my-Chip" color="primary" />);
      const chip = wrapper.find(`.${classes.root}`).hostNodes();

      assert.strictEqual(chip.hasClass(classes.root), true);
      assert.strictEqual(chip.hasClass(classes.colorPrimary), true);
    });

    it('should render with the root and the secondary class', () => {
      const wrapper = mount(<Chip className="my-Chip" color="secondary" />);
      const chip = wrapper.find(`.${classes.root}`);

      assert.strictEqual(chip.exists(), true);
      assert.strictEqual(chip.hasClass(classes.colorSecondary), true);
    });
  });

  describe('clickable text chip', () => {
    let chip;
    let wrapper;
    let handleClick;

    before(() => {
      handleClick = () => {};
      wrapper = mount(<Chip label="My Chip" onClick={handleClick} />);
      chip = wrapper.find(`.${classes.root}`).hostNodes();
    });

    it('should render a div containing a label', () => {
      assert.strictEqual(chip.type(), 'div');

      const label = chip.find(`.${classes.label}`).hostNodes();
      assert.strictEqual(label.exists(), true);
      assert.strictEqual(label.type(), 'span');
      assert.strictEqual(label.text(), 'My Chip');
    });

    it('should have a tabIndex prop', () => {
      assert.strictEqual(chip.props().tabIndex, 0);
    });

    it('should apply user value of tabIndex', () => {
      const tabIndexWrapper = mount(
        // eslint-disable-next-line jsx-a11y/tabindex-no-positive
        <Chip onClick={() => {}} tabIndex={5} />,
      );
      const tabIndexChip = tabIndexWrapper.find(`.${classes.root}`).hostNodes();
      assert.strictEqual(tabIndexChip.props().tabIndex, 5);
    });

    it('should render with the root and clickable class', () => {
      assert.strictEqual(chip.hasClass(classes.root), true);
      assert.strictEqual(chip.hasClass(classes.clickable), true);
    });

    it('should render with the root and clickable primary class', () => {
      const primaryWrapper = mount(
        <Chip className="my-Chip" data-my-prop="woofChip" onClick={handleClick} color="primary" />,
      );
      const primaryChip = primaryWrapper.find('.my-Chip').hostNodes();

      assert.strictEqual(primaryChip.hasClass(classes.root), true);
      assert.strictEqual(primaryChip.hasClass(classes.colorPrimary), true);
      assert.strictEqual(primaryChip.hasClass(classes.clickable), true);
      assert.strictEqual(primaryChip.hasClass(classes.clickableColorPrimary), true);
    });

    it('should render with the root and outlined clickable primary class', () => {
      const outlinedWrapper = mount(
        <Chip
          className="my-Chip"
          data-my-prop="woofChip"
          onClick={handleClick}
          color="primary"
          variant="outlined"
        />,
      );
      const outlinedChip = outlinedWrapper.find('.my-Chip').hostNodes();

      assert.strictEqual(outlinedChip.hasClass(classes.root), true);
      assert.strictEqual(outlinedChip.hasClass(classes.colorPrimary), true);
      assert.strictEqual(outlinedChip.hasClass(classes.clickable), true);
      assert.strictEqual(outlinedChip.hasClass(classes.clickableColorPrimary), true);
      assert.strictEqual(outlinedChip.hasClass(classes.outlined), true);
      assert.strictEqual(outlinedChip.hasClass(classes.outlinedPrimary), true);
    });

    it('should render with the root and clickable secondary class', () => {
      const secondaryWrapper = mount(
        <Chip
          className="my-Chip"
          data-my-prop="woofChip"
          onClick={handleClick}
          color="secondary"
        />,
      );
      const secondaryChip = secondaryWrapper.find('.my-Chip').hostNodes();

      assert.strictEqual(secondaryChip.hasClass(classes.root), true);
      assert.strictEqual(secondaryChip.hasClass(classes.colorSecondary), true);
      assert.strictEqual(secondaryChip.hasClass(classes.clickable), true);
      assert.strictEqual(secondaryChip.hasCl
...[6820 characters omitted]...
lass', () => {
      const wrapper = mount(
        <Chip label="Custom delete icon Chip" onDelete={() => {}} color="primary" />,
      );
      const chip = wrapper.find(`.${classes.root}`);

      assert.strictEqual(chip.exists(), true);
      assert.strictEqual(chip.hasClass(classes.colorPrimary), true);
      assert.strictEqual(chip.hasClass(classes.deletable), true);
      assert.strictEqual(chip.hasClass(classes.deletableColorPrimary), true);

      const iconWrapper = wrapper.find('svg[data-mui-test="CancelIcon"]');
      assert.strictEqual(iconWrapper.hasClass(classes.deleteIcon), true);
      assert.strictEqual(iconWrapper.hasClass(classes.deleteIconColorPrimary), true);
    });

    it('should render a default icon with the root, deletable, deleteIcon secondary class', () => {
      const wrapper = mount(
        <Chip label="Custom delete icon Chip" onDelete={() => {}} color="secondary" />,
      );
      const chip = wrapper.find(`.${classes.root}`);
      assert.strictEqual(chip.exists(), true);
      assert.strictEqual(chip.hasClass(classes.colorSecondary), true);
      assert.strictEqual(chip.hasClass(classes.deletable), true);
      assert.strictEqual(chip.hasClass(classes.deletableColorSecondary), true);

      const iconWrapper = wrapper.find('svg[data-mui-test="CancelIcon"]');
      assert.strictEqual(iconWrapper.hasClass(classes.deleteIcon), true);
      assert.strictEqual(iconWrapper.hasClass(classes.deleteIconColorSecondary), true);
    });
  });

  describe('reacts to keyboard chip', () => {
    describe('onKeyDown is defined', () => {
      it('should call onKeyDown when a key is pressed', () => {
        const anyKeydownEvent = { key: 'p' };
        const onKeyDownSpy = spy();
        const wrapper = mount(<Chip onKeyDown={onKeyDownSpy} />);
        wrapper.find('div').simulate('keyDown', anyKeydownEvent);
        assert.strictEqual(onKeyDownSpy.callCount, 1);
        assert.strictEqual(onKeyDownSpy.args[0][0].keyCode, anyKeydownEvent.keyCode);
      });
    });

    describe('escape', () => {
      it('should unfocus when a esc key is pressed', () => {
        const ref = React.createRef();
        const wrapper = mount(<Chip ref={ref} />);
        const handleBlur = spy();
        ref.current.blur = handleBlur;
        wrapper.find('div').simulate('keyUp', {
          preventDefault: () => {},
          key: 'Escape',
        });
        assert.strictEqual(handleBlur.callCount, 1);
      });
    });

    describe('onClick is defined', () => {
      let onClickSpy;
      let wrapper;

      before(() => {
        onClickSpy = spy();
        wrapper = mount(<Chip onClick={onClickSpy} />);
      });

      afterEach(() => {
        onClickSpy.resetHistory();
      });

      it('should call onClick when `space` is pressed ', () => {
        const preventDefaultSpy = spy();
        const spaceKeyDown = {
          preventDefault: preventDefaultSpy,
          key: ' ',
        };
        wrapper.find('div').simulate('keyDown', spaceKeyDown);
        assert.strictEqual(preventDefaultSpy.callCount, 1);
        assert.strictEqual(onClickSpy.callCount, 0);

        const spaceKeyUp = {
          key: ' ',
        };
        wrapper.find('div').simulate('keyUp', spaceKeyUp);
        assert.strictEqual(onClickSpy.callCount, 1);
        assert.strictEqual(onClickSpy.args[0][0].keyCode, spaceKeyUp.keyCode);
      });

      it('should call onClick when `enter` is pressed ', () => {
        const preventDefaultSpy = spy();
        const enterKeyDown = {
          preventDefault: preventDefaultSpy,
          key: 'Enter',
        };
        wrapper.find('div').simulate('keyDown', enterKeyDown);
        assert.strictEqual(preventDefaultSpy.callCount, 1);
        assert.strictEqual(onClickSpy.callCount, 0);

        const enterKeyUp = {
          key: 'Enter',
        };
        wrapper.find('div').simulate('keyUp', enterKeyUp);
        assert.strictEqual(onClickSpy.callCount, 1);
        assert.strictEqual(onClickSpy.args[0][0].keyCode, enterKeyUp.keyCode);
      });
    });

    describe('prop: onDelete', () => {
      it('should call onDelete `backspace` is pressed', () => {
        const preventDefaultSpy = spy();
        const onDeleteSpy = spy();
        const wrapper = mount(<Chip onDelete={onDeleteSpy} />);

        const backspaceKeyDown = {
          preventDefault: preventDefaultSpy,
          key: 'Backspace',
        };
        wrapper.find('div').simulate('keyDown', backspaceKeyDown);
        assert.strictEqual(preventDefaultSpy.callCount, 1);
        assert.strictEqual(onDeleteSpy.callCount, 0);

        const backspaceKeyUp = {
          key: 'Backspace',
        };
        wrapper.find('div').simulate('keyUp', backspaceKeyUp);
        assert.strictEqual(onDeleteSpy.callCount, 1);
        assert.strictEqual(onDeleteSpy.args[0][0].keyCode, backspaceKeyUp.keyCode);
      });

      it('should call onDelete `delete` is pressed', () => {
        const preventDefaultSpy = spy();
        const onDeleteSpy = spy();
        const wrapper = mount(<Chip onDelete={onDeleteSpy} />);

        const backspaceKeyDown = {
          preventDefault: preventDefaultSpy,
          key: 'Delete',
        };
        wrapper.find('div').simulate('keyDown', backspaceKeyDown);
        assert.strictEqual(preventDefaultSpy.callCount, 1);
        assert.strictEqual(onDeleteSpy.callCount, 0);

        const backspaceKeyUp = {
          key: 'Delete',
        };
        wrapper.find('div').simulate('keyUp', backspaceKeyUp);
        assert.strictEqual(onDeleteSpy.callCount, 1);
        assert.strictEqual(onDeleteSpy.args[0][0].keyCode, backspaceKeyUp.keyCode);
      });
    });

    describe('has children that generate events', () => {
      let onClickSpy;
      let onDeleteSpy;
      let onKeyDownSpy;
      let onKeyUpSpy;
      let wrapper;

      before(() => {
        onClickSpy = spy();
        onDeleteSpy = spy();
        onKeyDownSpy = spy();
        onKeyUpSpy = spy();

        wrapper = mount(
          <Chip
            onClick={onClickSpy}
            onDelete={onDeleteSpy}
            onKeyDown={onKeyDownSpy}
            onKeyUp={onKeyUpSpy}
            label={<input className="child-input" />}
          />,
        );
      });

      afterEach(() => {
        onClickSpy.resetHistory();
        onDeleteSpy.resetHistory();
      });

      it('should not call onDelete for child event', () => {
        wrapper.find('.child-input').simulate('keyDown', { key: 'Backspace' });
        assert.strictEqual(onDeleteSpy.callCount, 0);
      });

      it('should not call onClick for child event when `space` is pressed', () => {
        wrapper.find('.child-input').simulate('keyDown', { key: ' ' });
        assert.strictEqual(onClickSpy.callCount, 0);
      });

      it('should not call onClick for child event when `enter` is pressed', () => {
        wrapper.find('.child-input').simulate('keyDown', { key: 'Enter' });
        assert.strictEqual(onClickSpy.callCount, 0);
      });

      it('should call handlers for child event', () => {
        onKeyDownSpy.resetHistory();
        wrapper.find('.child-input').simulate('keyDown', { key: 'p' });
        assert.strictEqual(onKeyDownSpy.callCount, 1);

        onKeyUpSpy.resetHistory();
        wrapper.find('.child-input').simulate('keyUp', { key: 'p' });
        assert.strictEqual(onKeyUpSpy.callCount, 1);
      });
    });
  });

  describe('prop: icon', () => {
    it('should render the icon', () => {
      const wrapper = mount(<Chip icon={<span id="test-icon" />} />);
      assert.strictEqual(wrapper.find('span#test-icon').hasClass(classes.icon), true);
    });
  });

  describe('prop: size', () => {
    it('should render with the sizeSmall class', () => {
      const wrapper = mount(<Chip size="small" />);
      const chip = wrapper.find(`.${classes.root}`).hostNodes();

      assert.strictEqual(chip.hasClass(classes.sizeSmall), true);
    });

    it('should render the label with the labelSmall class', () => {
      const wrapper = mount(<Chip size="small" />);
      const chip = wrapper.find(`.${classes.root}`).hostNodes();
      const label = chip.find(`.${classes.label}`).hostNodes();

      assert.strictEqual(label.hasClass(classes.labelSmall), true);
    });

    it('should render an avatar with the avatarSmall class', () => {
      const wrapper = mount(
        <Chip size="small" avatar={<Avatar className="my-Avatar">MB</Avatar>} />,
      );
      const chip = wrapper.find(`.${classes.root}`).hostNodes();
      const avatar = chip.find('.my-Avatar').hostNodes();

      assert.strictEqual(avatar.hasClass(classes.avatar), true);
      assert.strictEqual(avatar.hasClass(classes.avatarSmall), true);
    });

    it('should render an icon with the icon and iconSmall classes', () => {
      const wrapper = mount(<Chip size="small" icon={<span id="test-icon" />} />);
      const icon = wrapper.find('span#test-icon');

      assert.strictEqual(icon.hasClass(classes.icon), true);
      assert.strictEqual(icon.hasClass(classes.iconSmall), true);
    });

    it('should render the delete icon with the deleteIcon and deleteIconSmall classes', () => {
      const wrapper = mount(<Chip size="small" onDelete={() => {}} />);
      const iconWrapper = wrapper.find('svg[data-mui-test="CancelIcon"]');

      assert.strictEqual(iconWrapper.hasClass(classes.deleteIcon), true);
      assert.strictEqual(iconWrapper.hasClass(classes.deleteIconSmall), true);
    });
  });
});
/usr/bin/cat: docs/pages/api-docs/chip.md: No such file or directory
2bcc874cf [core] Batch small changes (#17673)
cb1d09fc2 [Chip] Update style to match the specification (#17584)
20f3a3092 [Chip] Load the right version of Avatar (#17469)
2b1bad30e [core] Replace warning with manual console.error (#17404)
225badba7 [core] Generify props with component property (#16487)
cc21255a8 Batch small changes (#16864)
83521f748 [docs] Batch changes (#16621)
b3cace62f [Chip] Add size prop for small option (#15751)

~~~

**Result 3**

~~~
exit code 0, 1.1s
import React from 'react';
import PropTypes from 'prop-types';
import ReactDOM from 'react-dom';
import clsx from 'clsx';
import { elementTypeAcceptingRef, refType } from '@material-ui/utils';
import useForkRef from '../utils/useForkRef';
import useEventCallback from '../utils/useEventCallback';
import withStyles from '../styles/withStyles';
import NoSsr from '../NoSsr';
import { useIsFocusVisible } from '../utils/focusVisible';
import TouchRipple from './TouchRipple';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'inline-flex',
    alignItems: 'center',
    justifyContent: 'center',
    position: 'relative',
    // Remove grey highlight
    WebkitTapHighlightColor: 'transparent',
    backgroundColor: 'transparent', // Reset default value
    // We disable the focus ring for mouse, touch and keyboard users.
    outline: 0,
    border: 0,
    margin: 0, // Remove the margin in Safari
    borderRadius: 0,
    padding: 0, // Remove the padding in Firefox
    cursor: 'pointer',
    userSelect: 'none',
    verticalAlign: 'middle',
    '-moz-appearance': 'none', // Reset
    '-webkit-appearance': 'none', // Reset
    textDecoration: 'none',
    // So we take precedent over the style of a native <a /> element.
    color: 'inherit',
    '&::-moz-focus-inner': {
      borderStyle: 'none', // Remove Firefox dotted outline.
    },
    '&$disabled': {
      pointerEvents: 'none', // Disable link interactions
      cursor: 'default',
    },
  },
  /* Pseudo-class applied to the root element if `disabled={true}`. */
  disabled: {},
  /* Pseudo-class applied to the root element if keyboard focused. */
  focusVisible: {},
};

/**
 * `ButtonBase` contains as few styles as possible.
 * It aims to be a simple building block for creating a button.
 * It contains a load of style reset and some focus/ripple logic.
 */
const ButtonBase = React.forwardRef(function ButtonBase(props, ref) {
  const {
    action,
    buttonRef: buttonRefProp,
    centerRipple = false,
    children,
    classes,
    className,
    component = 'button',
    disabled = false,
    disableRipple = false,
    disableTouchRipple = false,
    focusRipple = false,
    focusVisibleClassName,
    onBlur,
    onClick,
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
    onDragLeave,
    tabIndex = 0,
    TouchRippleProps,
    type = 'button',
    ...other
  } = props;

  const buttonRef = React.useRef(null);
  function getButtonNode() {
    // #StrictMode ready
    return ReactDOM.findDOMNode(buttonRef.current);
  }

  const rippleRef = React.useRef(null);

  const [focusVisible, setFocusVisible] = React.useState(false);
  if (disabled && focusVisible) {
    setFocusVisible(false);
  }
  const { isFocusVisible, onBlurVisible, ref: focusVisibleRef } = useIsFocusVisible();

  React.useImperativeHandle(
    action,
    () => ({
      focusVisible: () => {
        setFocusVisible(true);
        buttonRef.current.focus();
      },
    }),
    [],
  );

  React.useEffect(() => {
    if (focusVisible && focusRipple && !disableRipple) {
      rippleRef.current.pulsate();
    }
  }, [disableRipple, focusRipple, focusVisible]);

  function useRippleHandler(rippleAction, eventCallback, skipRippleAction = disableTouchRipple) {
    return useEventCallback(event => {
      if (eventCallback) {
        eventCallback(event);
      }

      const ignore = event.defaultPrevented || skipRippleAction;
      if (!ignore && rippleRef.current) {
        rippleRef.current[rippleAction](event);
      }

      return true;
    });
  }

  const handleMouseDown = useRippleHandler('start', onMouseDown);
  const handleDragLeave = useRippleHandler('stop', onDragLeave);
  const handleMouseUp = useRippleHandler('stop', onMouseUp);
  const handleMouseLeave = useRippleHandler('stop', event => {
    if (focusVisible) {
      event.preventDefault();
    }
    if (onMouseLeave) {
      onMouseLeave(event);
    }
  });
  const handleTouchStart = useRippleHandler('start', onTouchStart);
  const handleTouchEnd = useRippleHandler('stop', onTouchEnd);
  const handleTouchMove = useRippleHandler('stop', onTouchMove);
  const handleBlur = useRippleHandler(
    'stop',
    event => {
      if (focusVisible) {
        onBlurVisible(event);
        setFocusVisible(false);
      }
      if (onBlur) {
        onBlur(event);
      }
    },
    false,
  );
  const handleFocus = useEventCallback(event => {
    if (disabled) {
      return;
    }

    // Fix for https://github.com/facebook/react/issues/7769
    if (!buttonRef.current) {
      buttonRef.current = event.currentTarget;
    }

    if (isFocusVisible(event)) {
      setFocusVisible(true);

      if (onFocusVisible) {
        onFocusVisible(event);
      }
    }

    if (onFocus) {
      onFocus(event);
    }
  });

  /**
   * IE 11 shim for https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat
   */
  const keydownRef = React.useRef(false);
  const handleKeyDown = useEventCallback(event => {
    // Check if key is already down to avoid repeats being counted as multiple activations
    if (
      focusRipple &&
      !keydownRef.current &&
      focusVisible &&
      rippleRef.current &&
      event.key === ' '
    ) {
      keydownRef.current = true;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.start(event);
      });
    }

    if (onKeyDown) {
      onKeyDown(event);
    }

    const button = getButtonNode();
    // Keyboard accessibility for non interactive elements
    if (
      event.target === event.currentTarget &&
      component &&
      component !== 'button' &&
      (event.key === ' ' || event.key === 'Enter') &&
      !(button.tagName === 'A' && button.href)
    ) {
      event.preventDefault();
      if (onClick) {
        onClick(event);
      }
    }
  });
  const handleKeyUp = useEventCallback(event => {
    if (focusRipple && event.key === ' ' && rippleRef.current && focusVisible) {
      keydownRef.current = false;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.pulsate(event);
      });
    }
    if (onKeyUp) {
      onKeyUp(event);
    }
  });

  let ComponentProp = component;

  if (ComponentProp === 'button' && other.href) {
    ComponentProp = 'a';
  }

  const buttonProps = {};
  if (ComponentProp === 'button') {
    buttonProps.type = type;
    buttonProps.disabled = disabled;
  } else {
    if (ComponentProp !== 'a' || !other.href) {
      buttonProps.role = 'button';
    }
    buttonProps['aria-disabled'] = disabled;
  }

  const handleUserRef = useForkRef(buttonRefProp, ref);
  const handleOwnRef = useForkRef(focusVisibleRef, buttonRef);
  const handleRef = useForkRef(handleUserRef, handleOwnRef);

  return (
    <ComponentProp
      className={clsx(
        classes.root,
        {
          [classes.disabled]: disabled,
          [classes.focusVisible]: focusVisible,
          [focusVisibleClassName]: focusVisible,
        },
        className,
      )}
      onBlur={handleBlur}
      onClick={onClick}
      onFocus={handleFocus}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      onMouseDown={handleMouseDown}
      onMouseLeave={handleMouseLeave}
      onMouseUp={handleMouseUp}
      onDragLeave={handleDragLeave}
      onTouchEnd={handleTouchEnd}
      onTouchMove={handleTouchMove}
      onTouchStart={handleTouchStart}
      ref={handleRef}
      tabIndex={disabled ? -1 : tabIndex}
      {...buttonProps}
      {...other}
    >
      {children}
      {!disableRipple && !disabled ? (
        <NoSsr>
          {/* TouchRipple is only needed client-side, x2 boost on the server. */}
          <TouchRipple ref={rippleRef} center={centerRipple} {...TouchRippleProps} />
        </NoSsr>
      ) : null}
    </ComponentProp>
  );
});

ButtonBase.propTypes = {
  /**
   * A ref for imperative actions.
   * It currently only supports `focusVisible()` action.
   */
  action: refType,
  /**
   * Use that prop to pass a ref to the native button component.
   * @deprecated Use `ref` instead.
   */
  buttonRef: refType,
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
  component: elementTypeAcceptingRef,
  /**
   * If `true`, the base button will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the ripple effect will be disabled.
   *
   * ⚠️ Without a ripple there is no styling for :focus-visible by default. Be sure
   * to highlight the element by applying separate styles with the `focusVisibleClassName`.
   */
  disableRipple: PropTypes.bool,
  /**
   * If `true`, the touch ripple effect will be disabled.
   */
  disableTouchRipple: PropTypes.bool,
  /**
   * If `true`, the base button will have a keyboard focus ripple.
   * `disableRipple` must also be `false`.
   */
  focusRipple: PropTypes.bool,
  /**
   * This prop can help a person know which element has the keyboard focus.
   * The class name will be applied when the element gain the focus through a keyboard interaction.
   * It's a polyfill for the [CSS :focus-visible selector](https://drafts.csswg.org/selectors-4/#the-focus-visible-pseudo).
   * The rationale for using this feature [is explained here](https://github.com/WICG/focus-visible/blob/master/explainer.md).
   * A [polyfill can be used](https://github.com/WICG/focus-visible) to apply a `focus-visible` class to other components
   * if needed.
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
  onDragLeave: PropTypes.func,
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
   * Props applied to the `TouchRipple` element.
   */
  TouchRippleProps: PropTypes.object,
  /**
   * Used to control the button's purpose.
   * This prop passes the value to the `type` attribute of the native button component.
   */
  type: PropTypes.oneOf(['submit', 'reset', 'button']),
};

export default withStyles(styles, { name: 'MuiButtonBase' })(ButtonBase);
import * as React from 'react';
import { TouchRippleProps } from './TouchRipple';
import { OverrideProps, OverridableComponent, OverridableTypeMap } from '../OverridableComponent';

export interface ButtonBaseTypeMap<P = {}, D extends React.ElementType = 'button'> {
  props: P & {
    action?: React.Ref<ButtonBaseActions>;
    /**
     * Prefer `ref` instead.
     */
    buttonRef?: React.Ref<unknown>;
    centerRipple?: boolean;
    disabled?: boolean;
    disableRipple?: boolean;
    disableTouchRipple?: boolean;
    focusRipple?: boolean;
    focusVisibleClassName?: string;
    onFocusVisible?: React.FocusEventHandler<any>;
    TouchRippleProps?: Partial<TouchRippleProps>;
  };
  defaultComponent: D;
  classKey: ButtonBaseClassKey;
}

/**
 * utility to create component types that inherit props from ButtonBase.
 * This component has an additional overload if the `href` prop is set which
 * can make extension quite tricky
 */
export interface ExtendButtonBaseTypeMap<M extends OverridableTypeMap> {
  props: ButtonBaseTypeMap['props'] & M['props'];
  defaultComponent: M['defaultComponent'];
  classKey: M['classKey'];
}

export type ExtendButtonBase<M extends OverridableTypeMap> = ((
  props: { href: string } & OverrideProps<ExtendButtonBaseTypeMap<M>, 'a'>,
) => JSX.Element) &
  OverridableComponent<ExtendButtonBaseTypeMap<M>>;

declare const ButtonBase: ExtendButtonBase<ButtonBaseTypeMap>;

export type ButtonBaseProps<
  D extends React.ElementType = ButtonBaseTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<ButtonBaseTypeMap<P, D>, D>;

export type ButtonBaseClassKey = 'root' | 'disabled' | 'focusVisible';

export interface ButtonBaseActions {
  focusVisible(): void;
}

export default ButtonBase;
packages/material-ui/src/index.d.ts
packages/material-ui/src/Chip/index.d.ts
packages/material-ui/src/Chip/Chip.d.ts
packages/material-ui/src/Chip/index.js
packages/material-ui/src/Chip/Chip.test.js
packages/material-ui/src/Chip/Chip.js
packages/material-ui/src/index.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
docs/src/pages/getting-started/supported-components/supported-components-de.md
docs/src/pages/getting-started/supported-components/supported-components-zh.md
docs/src/pages/getting-started/supported-components/supported-components-ja.md
docs/src/pages/getting-started/supported-components/supported-components-pt.md
docs/src/pages/getting-started/supported-components/supported-components-ru.md
docs/src/pages/getting-started/supported-components/supported-components-es.md
docs/src/pages/getting-started/supported-components/supported-components-fr.md
docs/src/pages/getting-started/supported-components/supported-components.md
docs/src/pages/components/chips/chips-zh.md
docs/src/pages/components/chips/SmallOutlinedChips.js
docs/src/pages/components/chips/chips-de.md
docs/src/pages/components/chips/SmallChips.js
docs/src/pages/components/chips/ChipsArray.tsx
docs/src/pages/components/chips/OutlinedChips.tsx
docs/src/pages/components/chips/Chips.js
docs/src/pages/components/chips/chips-fr.md
docs/src/pages/components/chips/chips-ja.md
docs/src/pages/components/chips/ChipsPlayground.js
docs/src/pages/components/chips/SmallOutlinedChips.tsx
docs/src/pages/components/chips/ChipsArray.js
docs/src/pages/components/chips/chips.md
docs/src/pages/components/chips/chips-es.md
docs/src/pages/components/chips/chips-pt.md
docs/src/pages/components/chips/Chips.tsx
docs/src/pages/components/chips/SmallChips.tsx
docs/src/pages/components/chips/chips-ru.md
docs/src/pages/components/chips/OutlinedChips.js
docs/src/pages/components/autocomplete/IntegrationDownshift.tsx
docs/src/pages/components/autocomplete/IntegrationReactSelect.js
docs/src/pages/components/autocomplete/IntegrationReactSelect.tsx
docs/src/pages/components/autocomplete/IntegrationDownshift.js
docs/src/pages/components/breadcrumbs/CustomizedBreadcrumbs.js
docs/src/pages/components/breadcrumbs/CustomizedBreadcrumbs.tsx
docs/src/pages/components/expansion-panels/DetailedExpansionPanel.js
docs/src/pages/components/expansion-panels/DetailedExpansionPanel.tsx
docs/src/pages/components/selects/MultipleSelect.tsx
docs/src/pages/components/selects/MultipleSelect.js
docs/src/pages/components/dividers/MiddleDividers.tsx
docs/src/pages/components/dividers/MiddleDividers.js
docs/pages/api/chip.md
test/regressions/tests/Chip/DeletableAvatarChip.js
test/regressions/index.js

~~~

#### 4. bash

~~~
cd /testbed; grep -rn -i "ripple" packages/material-ui/src --include=*.test.js | grep -v "ButtonBase/" | head -50; sed -n 1,140p packages/material-ui/src/ButtonBase/ButtonBase.test.js; cat packages/material-ui/package.json | grep -n '"typescript'; git diff | head -40; cat .mocharc.js test/mocha.opts 2>/dev/null
~~~

#### 5. bash

~~~
cd /testbed; cat docs/pages/api/chip.md; sed -n 170,275p packages/material-ui/src/Chip/Chip.js; sed -n 1,60p docs/src/pages/components/chips/chips.md; NODE_ENV=test npx mocha packages/material-ui/src/Chip/Chip.test.js 2>&1 | tail -15; grep -rn "Chip" packages/material-ui/test packages/material-ui/src/styles --include=*.tsx --include=*.ts | head
~~~

**Result 4**

~~~
exit code 1, 1.3s
packages/material-ui/src/Button/Button.test.js:291:  it('should have a ripple by default', () => {
packages/material-ui/src/Button/Button.test.js:293:      <Button TouchRippleProps={{ className: 'touch-ripple' }}>Hello World</Button>,
packages/material-ui/src/Button/Button.test.js:297:    expect(button.querySelector('.touch-ripple')).to.be.ok;
packages/material-ui/src/Button/Button.test.js:300:  it('can disable the ripple', () => {
packages/material-ui/src/Button/Button.test.js:302:      <Button disableRipple TouchRippleProps={{ className: 'touch-ripple' }}>
packages/material-ui/src/Button/Button.test.js:308:    expect(button.querySelector('.touch-ripple')).to.be.null;
packages/material-ui/src/Button/Button.test.js:311:  it('should have a focusRipple by default', () => {
packages/material-ui/src/Button/Button.test.js:313:      <Button TouchRippleProps={{ classes: { ripplePulsate: 'pulsate-focus-visible' } }}>
packages/material-ui/src/Button/Button.test.js:327:  it('can disable the focusRipple', () => {
packages/material-ui/src/Button/Button.test.js:330:        disableFocusRipple
packages/material-ui/src/Button/Button.test.js:331:        TouchRippleProps={{ classes: { ripplePulsate: 'pulsate-focus-visible' } }}
packages/material-ui/src/internal/SwitchBase.test.js:62:  it('should have a ripple by default', () => {
packages/material-ui/src/internal/SwitchBase.test.js:68:        TouchRippleProps={{ 'data-testid': 'TouchRipple' }}
packages/material-ui/src/internal/SwitchBase.test.js:72:    expect(getByTestId('TouchRipple')).to.be.ok;
packages/material-ui/src/internal/SwitchBase.test.js:75:  it('can disable the ripple ', () => {
packages/material-ui/src/internal/SwitchBase.test.js:81:        disableRipple
packages/material-ui/src/internal/SwitchBase.test.js:82:        TouchRippleProps={{ 'data-testid': 'TouchRipple' }}
packages/material-ui/src/internal/SwitchBase.test.js:86:    expect(queryByTestId('TouchRipple')).to.be.null;
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:154:  it('should have a ripple by default', () => {
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:157:        <Button TouchRippleProps={{ classes: { root: 'touchRipple' } }}>Hello World</Button>
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:160:    assert.strictEqual(wrapper.find('.touchRipple').exists(), true);
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:163:  it('can disable the ripple', () => {
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:165:      <ButtonGroup disableRipple>
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:166:        <Button TouchRippleProps={{ classes: { root: 'touchRipple' } }}>Hello World</Button>
packages/material-ui/src/ButtonGroup/ButtonGroup.test.js:169:    assert.strictEqual(wrapper.find('.touchRipple').exists(), false);
packages/material-ui/src/MenuItem/MenuItem.test.js:33:  it('should render a button ListItem with with ripple', () => {
packages/material-ui/src/MenuItem/MenuItem.test.js:37:    assert.strictEqual(wrapper.find(ListItem).props().disableRipple, undefined);
packages/material-ui/src/styles/createMuiTheme.test.js:82:          disableRipple: true,
packages/material-ui/src/IconButton/IconButton.test.js:54:  it('should have a ripple by default', () => {
packages/material-ui/src/IconButton/IconButton.test.js:56:      <IconButton TouchRippleProps={{ className: 'touch-ripple' }}>book</IconButton>,
packages/material-ui/src/IconButton/IconButton.test.js:58:    expect(container.querySelector('.touch-ripple')).to.be.ok;
packages/material-ui/src/IconButton/IconButton.test.js:61:  it('can disable the ripple', () => {
packages/material-ui/src/IconButton/IconButton.test.js:63:      <IconButton disableRipple TouchRippleProps={{ className: 'touch-ripple' }}>
packages/material-ui/src/IconButton/IconButton.test.js:67:    expect(container.querySelector('.touch-ripple')).to.be.null;
packages/material-ui/src/IconButton/IconButton.test.js:70:  it('should pass centerRipple={true} to ButtonBase', () => {
packages/material-ui/src/IconButton/IconButton.test.js:72:    expect(wrapper.find(ButtonBase).props()).to.have.property('centerRipple', true);
packages/material-ui/src/IconButton/IconButton.test.js:75:  it('should have a focusRipple by default', () => {
packages/material-ui/src/IconButton/IconButton.test.js:77:    expect(wrapper.find(ButtonBase).props()).to.have.property('focusRipple', true);
packages/material-ui/src/IconButton/IconButton.test.js:80:  it('should pass disableFocusRipple to ButtonBase', () => {
packages/material-ui/src/IconButton/IconButton.test.js:81:    const wrapper = mount(<IconButton disableFocusRipple>book</IconButton>);
packages/material-ui/src/IconButton/IconButton.test.js:82:    expect(wrapper.find(ButtonBase).props()).to.have.property('focusRipple', false);
packages/material-ui/src/Fab/Fab.test.js:90:  it('should have a ripple by default', () => {
packages/material-ui/src/Fab/Fab.test.js:93:    expect(wrapper.find(ButtonBase).props()).not.to.have.property('disableRipple');
packages/material-ui/src/Fab/Fab.test.js:96:  it('should pass disableRipple to ButtonBase', () => {
packages/material-ui/src/Fab/Fab.test.js:97:    const wrapper = mount(<Fab disableRipple>Fab</Fab>);
packages/material-ui/src/Fab/Fab.test.js:99:    expect(wrapper.find(ButtonBase).props()).to.have.property('disableRipple', true);
packages/material-ui/src/Fab/Fab.test.js:102:  it('should have a focusRipple by default', () => {
packages/material-ui/src/Fab/Fab.test.js:105:    expect(wrapper.find(ButtonBase).props()).to.have.property('focusRipple', true);
packages/material-ui/src/Fab/Fab.test.js:108:  it('should pass disableFocusRipple to ButtonBase', () => {
packages/material-ui/src/Fab/Fab.test.js:109:    const wrapper = mount(<Fab disableFocusRipple>Fab</Fab>);
// @ts-check
import React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import TouchRipple from './TouchRipple';
import ButtonBase from './ButtonBase';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { act, createClientRender, fireEvent } from 'test/utils/createClientRender';
import * as PropTypes from 'prop-types';

/**
 * @param {HTMLElement} element
 */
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
  fireEvent.pointerDown(document.body);
}

describe('<ButtonBase />', () => {
  const render = createClientRender({ strict: true });
  /**
   * @type {ReturnType<typeof createMount>}
   */
  let mount;
  /**
   * @type {Record<string, string>}
   */
  let classes;
  // https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/14156632/
  let canFireDragEvents = true;

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<ButtonBase />);
    // browser testing config
    try {
      const EventConstructor = window.DragEvent || window.Event;
      // eslint-disable-next-line no-new
      new EventConstructor('');
    } catch (err) {
      canFireDragEvents = false;
    }
  });

  describeConformance(<ButtonBase />, () => ({
    classes,
    inheritComponent: 'button',
    mount,
    refInstanceof: window.HTMLButtonElement,
    testComponentPropWith: 'a',
    after: () => mount.cleanUp(),
  }));

  describe('root node', () => {
    it('should change the button type', () => {
      const { getByText } = render(<ButtonBase type="submit">Hello</ButtonBase>);
      expect(getByText('Hello')).to.have.attribute('type', 'submit');
    });

    it('should change the button component and add accessibility requirements', () => {
      const { getByRole } = render(
        <ButtonBase component="span" role="checkbox" aria-checked={false} />,
      );
      const checkbox = getByRole('checkbox');
      expect(checkbox).to.have.property('nodeName', 'SPAN');
      expect(checkbox)
        .attribute('tabIndex')
        .to.equal('0');
    });

    it('should not apply role="button" if type="button"', () => {
      const { getByText } = render(<ButtonBase type="button">Hello</ButtonBase>);
      expect(getByText('Hello')).to.not.have.attribute('role');
    });

    it('should change the button type to span and set role="button"', () => {
      const { getByRole } = render(<ButtonBase component="span">Hello</ButtonBase>);
      const button = getByRole('button');

      expect(button).to.have.property('nodeName', 'SPAN');
      expect(button).to.not.have.attribute('type');
    });

    it('should automatically change the button to an anchor element when href is provided', () => {
      const { getByText } = render(<ButtonBase href="https://google.com">Hello</ButtonBase>);
      const button = getByText('Hello');

      expect(button).to.have.property('nodeName', 'A');
      expect(button).not.to.have.attribute('role');
      expect(button).to.have.attribute('href', 'https://google.com');
    });

    it('applies role="button" when an anchor is used without href', () => {
      const { getByRole } = render(<ButtonBase component="a">Hello</ButtonBase>);
      const button = getByRole('button');

      expect(button).to.have.property('nodeName', 'A');
      expect(button).not.to.have.attribute('type');
    });

    it('should not use an anchor element if explicit component and href is passed', () => {
      const { getByRole } = render(
        // @ts-ignore
        <ButtonBase component="span" href="https://google.com">
          Hello
        </ButtonBase>,
      );
      const button = getByRole('button');
      expect(button).to.have.property('nodeName', 'SPAN');
      expect(button).to.have.attribute('href', 'https://google.com');
    });
  });

  describe('event callbacks', () => {
    it('should fire event callbacks', () => {
      const eventHandlerNames = [
        'onClick',
        'onFocus',
        'onBlur',
        'onKeyUp',
        'onKeyDown',
        'onMouseDown',
        'onMouseLeave',
        'onMouseUp',
      ];

      /**
       * @type {Record<string, ReturnType<typeof spy>>}
       */
33:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"
diff --git a/package.json b/package.json
index bed625ee9..119444e08 100644
--- a/package.json
+++ b/package.json
@@ -53,17 +53,20 @@
     "@babel/register": "^7.6.2",
     "@testing-library/dom": "^6.8.1",
     "@testing-library/react": "^9.2.0",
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
diff --git a/yarn.lock b/yarn.lock
index 6c312f091..edb9296c5 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -2020,18 +2020,25 @@
   resolved "https://registry.yarnpkg.com/@types/autosuggest-highlight/-/autosuggest-highlight-3.1.0.tgz#62045417c2f6d841f9f12e715336218e4db0fcb1"
   integrity sha512-rJWvrDFKf2NkB3CkeJPcnX3oD0XAQriJOhYC5DUwiK6X/KTM96e1rW+1/PgI0U4tL6GQ2K7dvoiYFhMnAaNLUw==

-"@types/chai-dom@^0.0.8":
-  version "0.0.8"
-  resolved "https://registry.yarnpkg.com/@types/chai-dom/-/chai-dom-0.0.8.tgz#832b68d78390c80030e64d8fd4990e514484e91d"
-  integrity sha512-F5vAuz2hp7VY+0UmkFLgTwyeHDddIw1c/JbAQZp2lgpZOd3ujlHFijWO4sHdo7sun9HrzwnSJlZfINdKrUwI+w==
--require @babel/register
--reporter dot
--recursive
--require test/utils/setup.js

~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 195.4s
---
filename: /packages/material-ui/src/Chip/Chip.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Chip API

<p class="description">The API documentation of the Chip React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import Chip from '@material-ui/core/Chip';
// or
import { Chip } from '@material-ui/core';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).

Chips represent complex entities in small blocks, such as a contact.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">avatar</span> | <span class="prop-type">element</span> |  | Avatar element. |
| <span class="prop-name">children</span> | <span class="prop-type">unsupportedProp</span> |  | This prop isn't supported. Use the `component` prop if you need to change the children structure. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">clickable</span> | <span class="prop-type">bool</span> |  | If true, the chip will appear clickable, and will raise when pressed, even if the onClick prop is not defined. If false, the chip will not be clickable, even if onClick prop is defined. This can be used, for example, along with the component prop to indicate an anchor Chip is clickable. |
| <span class="prop-name">color</span> | <span class="prop-type">'default'<br>&#124;&nbsp;'primary'<br>&#124;&nbsp;'secondary'</span> | <span class="prop-default">'default'</span> | The color of the component. It supports those theme colors that make sense for this component. |
| <span class="prop-name">component</span> | <span class="prop-type">elementType</span> | <span class="prop-default">'div'</span> | The component used for the root node. Either a string to use a DOM element or a component. |
| <span class="prop-name">deleteIcon</span> | <span class="prop-type">element</span> |  | Override the default delete icon element. Shown only if `onDelete` is set. |
| <span class="prop-name">disabled</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the chip should be displayed in a disabled state. |
| <span class="prop-name">icon</span> | <span class="prop-type">element</span> |  | Icon element. |
| <span class="prop-name">label</span> | <span class="prop-type">node</span> |  | The content of the label. |
| <span class="prop-name">onDelete</span> | <span class="prop-type">func</span> |  | Callback function fired when the delete icon is clicked. If set, the delete icon will be shown. |
| <span class="prop-name">size</span> | <span class="prop-type">'small'<br>&#124;&nbsp;'medium'</span> | <span class="prop-default">'medium'</span> | The size of the chip. |
| <span class="prop-name">variant</span> | <span class="prop-type">'default'<br>&#124;&nbsp;'outlined'</span> | <span class="prop-default">'default'</span> | The variant to use. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element (native element).

## CSS

- Style sheet name: `MuiChip`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">MuiChip-root</span> | Styles applied to the root element.
| <span class="prop-name">sizeSmall</span> | <span class="prop-name">MuiChip-sizeSmall</span> | Styles applied to the root element if `size="small"`.
| <span class="prop-name">colorPrimary</span> | <span class="prop-name">MuiChip-colorPrimary</span> | Styles applied to the root element if `color="primary"`.
| <span class="prop-name">colorSecondary</span> | <span class="prop-name">MuiChip-colorSecondary</span> | Styles applied to the root element if `color="secondary"`.
| <span class="prop-name">disabled</span> | <span class="prop-name">Mui-disabled</span> | Pseudo-class applied to the root element if `disabled={true}`.
| <span class="prop-name">clickable</span> | <span class="prop-name">MuiChip-clickable</span> | Styles applied to the root element if `onClick` is defined or `clickable={true}`.
| <span class="prop-name">clickableColorPrimary</span> | <span class="prop-name">MuiChip-clickableColorPrimary</span> | Styles applied to the root element if `onClick` and `color="primary"` is defined or `clickable={true}`.
| <span class="prop-name">clickableColorSecondary</span> | <span class="prop-name">MuiChip-clickableColorSecondary</span> | Styles applied to the root element if `onClick` and `color="secondary"` is defined or `clickable={true}`.
| <span class="prop-name">deletable</span> | <span class="prop-name">MuiChip-deletable</span> | Styles applied to the root element if `onDelete` is defined.
| <span class="prop-name">deletableColorPrimary</span> | <span class="prop-name">MuiChip-deletableColorPrimary</span> | Styles applied to the root element if `onDelete` and `color="primary"` is defined.
| <span class="prop-name">deletableColorSecondary</span> | <span class="prop-name">MuiChip-deletableColorSecondary</span> | Styles applied to the root element if `onDelete` and `color="secondary"` is defined.
| <span class="prop-name">outlined</span> | <span class="prop-name">MuiChip-outlined</span> | Styles applied to the root element if `variant="outlined"`.
| <span class="prop-name">outlinedPrimary</span> | <span class="prop-name">MuiChip-outlinedPrimary</span> | Styles applied to the root element if `variant="outlined"` and `color="primary"`.
| <span class="prop-name">outlinedSecondary</span> | <span class="prop-name">MuiChip-outlinedSecondary</span> | Styles applied to the root element if `variant="outlined"` and `color="secondary"`.
| <span class="prop-name">avatar</span> | <span class="prop-name">MuiChip-avatar</span> | Styles applied to the `avatar` element.
| <span class="prop-name">avatarSmall</span> | <span class="prop-name">MuiChip-avatarSmall</span> |
| <span class="prop-name">avatarColorPrimary</span> | <span class="prop-name">MuiChip-avatarColorPrimary</span> | Styles applied to the `avatar` element if `color="primary"`.
| <span class="prop-name">avatarColorSecondary</span> | <span class="prop-name">MuiChip-avatarColorSecondary</span> | Styles applied to the `avatar` element if `color="secondary"`.
| <span class="prop-name">icon</span> | <span class="prop-name">MuiChip-icon</span> | Styles applied to the `icon` element.
| <span class="prop-name">iconSmall</span> | <span class="prop-name">MuiChip-iconSmall</span> | Styles applied to the `icon` element if `size="small"`.
| <span class="prop-name">iconColorPrimary</span> | <span class="prop-name">MuiChip-iconColorPrimary</span> | Styles applied to the `icon` element if `color="primary"`.
| <span class="prop-name">iconColorSecondary</span> | <span class="prop-name">MuiChip-iconColorSecondary</span> | Styles applied to the `icon` element if `color="secondary"`.
| <span class="prop-name">label</span> | <span class="prop-name">MuiChip-label</span> | Styles applied to the label `span` element`.
| <span class="prop-name">labelSmall</span> | <span class="prop-name">MuiChip-labelSmall</span> |
| <span class="prop-name">deleteIcon</span> | <span class="prop-name">MuiChip-deleteIcon</span> | Styles applied to the `deleteIcon` element.
| <span class="prop-name">deleteIconSmall</span> | <span class="prop-name">MuiChip-deleteIconSmall</span> | Styles applied to the `deleteIcon` element if `size="small"`.
| <span class="prop-name">deleteIconColorPrimary</span> | <span class="prop-name">MuiChip-deleteIconColorPrimary</span> | Styles applied to the deleteIcon element if `color="primary"` and `variant="default"`.
| <span class="prop-name">deleteIconColorSecondary</span> | <span class="prop-name">MuiChip-deleteIconColorSecondary</span> | Styles applied to the deleteIcon element if `color="secondary"` and `variant="default"`.
| <span class="prop-name">deleteIconOutlinedColorPrimary</span> | <span class="prop-name">MuiChip-deleteIconOutlinedColorPrimary</span> | Styles applied to the deleteIcon element if `color="primary"` and `variant="outlined"`.
| <span class="prop-name">deleteIconOutlinedColorSecondary</span> | <span class="prop-name">MuiChip-deleteIconOutlinedColorSecondary</span> | Styles applied to the deleteIcon element if `color="secondary"` and `variant="outlined"`.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/Chip/Chip.js) for more detail.

## Demos

- [Chips](/components/chips/)

    avatarColorPrimary: {
      color: theme.palette.primary.contrastText,
      backgroundColor: theme.palette.primary.dark,
    },
    /* Styles applied to the `avatar` element if `color="secondary"`. */
    avatarColorSecondary: {
      color: theme.palette.secondary.contrastText,
      backgroundColor: theme.palette.secondary.dark,
    },
    /* Styles applied to the `icon` element. */
    icon: {
      color: theme.palette.type === 'light' ? theme.palette.grey[700] : theme.palette.grey[300],
      marginLeft: 5,
      marginRight: -6,
    },
    /* Styles applied to the `icon` element if `size="small"`. */
    iconSmall: {
      width: 18,
      height: 18,
      marginLeft: 4,
      marginRight: -4,
    },
    /* Styles applied to the `icon` element if `color="primary"`. */
    iconColorPrimary: {
      color: 'inherit',
    },
    /* Styles applied to the `icon` element if `color="secondary"`. */
    iconColorSecondary: {
      color: 'inherit',
    },
    /* Styles applied to the label `span` element`. */
    label: {
      display: 'flex',
      alignItems: 'center',
      paddingLeft: 12,
      paddingRight: 12,
      userSelect: 'none',
      whiteSpace: 'nowrap',
      cursor: 'inherit',
    },
    labelSmall: {
      paddingLeft: 8,
      paddingRight: 8,
    },
    /* Styles applied to the `deleteIcon` element. */
    deleteIcon: {
      // Remove grey highlight
      WebkitTapHighlightColor: 'transparent',
      color: deleteIconColor,
      height: 22,
      width: 22,
      cursor: 'pointer',
      margin: '0 5px 0 -6px',
      '&:hover': {
        color: fade(deleteIconColor, 0.4),
      },
    },
    /* Styles applied to the `deleteIcon` element if `size="small"`. */
    deleteIconSmall: {
      height: 16,
      width: 16,
      marginRight: 4,
      marginLeft: -4,
    },
    /* Styles applied to the deleteIcon element if `color="primary"` and `variant="default"`. */
    deleteIconColorPrimary: {
      color: fade(theme.palette.primary.contrastText, 0.7),
      '&:hover, &:active': {
        color: theme.palette.primary.contrastText,
      },
    },
    /* Styles applied to the deleteIcon element if `color="secondary"` and `variant="default"`. */
    deleteIconColorSecondary: {
      color: fade(theme.palette.secondary.contrastText, 0.7),
      '&:hover, &:active': {
        color: theme.palette.secondary.contrastText,
      },
    },
    /* Styles applied to the deleteIcon element if `color="primary"` and `variant="outlined"`. */
    deleteIconOutlinedColorPrimary: {
      color: fade(theme.palette.primary.main, 0.7),
      '&:hover, &:active': {
        color: theme.palette.primary.main,
      },
    },
    /* Styles applied to the deleteIcon element if `color="secondary"` and `variant="outlined"`. */
    deleteIconOutlinedColorSecondary: {
      color: fade(theme.palette.secondary.main, 0.7),
      '&:hover, &:active': {
        color: theme.palette.secondary.main,
      },
    },
  };
};

/**
 * Chips represent complex entities in small blocks, such as a contact.
 */
const Chip = React.forwardRef(function Chip(props, ref) {
  const {
    avatar: avatarProp,
    classes,
    className,
    clickable: clickableProp,
    color = 'default',
    component: Component = 'div',
---
title: Chip React component
components: Chip
---

# Chips

<p class="description">Chips are compact elements that represent an input, attribute, or action.</p>

[Chips](https://material.io/design/components/chips.html) allow users to enter information, make selections, filter content, or trigger actions.

While included here as a standalone component, the most common use will
be in some form of input, so some of the behaviour demonstrated here is
not shown in context.

## Chip

Examples of Chips, using an image Avatar, SVG Icon Avatar, "Letter"
and (string) Avatar.

- Chips with the `onClick` property defined change appearance on focus,
  hover, and click.
- Chips with the `onDelete` property defined will display a delete
  icon which changes appearance on hover.

{{"demo": "pages/components/chips/Chips.js"}}

### Outlined Chips

Outlined chips offer an alternative style.

{{"demo": "pages/components/chips/OutlinedChips.js"}}

## Chip array

An example of rendering multiple Chips from an array of values.
Deleting a chip removes it from the array. Note that since no
`onClick` property is defined, the Chip can be focused, but does not
gain depth while clicked or touched.

{{"demo": "pages/components/chips/ChipsArray.js"}}

## Small Chip

You can use the `size` prop to define a small Chip.

### Default variant

{{"demo": "pages/components/chips/SmallChips.js"}}

### Outlined variant

{{"demo": "pages/components/chips/SmallOutlinedChips.js"}}

## Chip Playground

{{"demo": "pages/components/chips/ChipsPlayground.js", "hideHeader": true}}
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  47 passing (2s)

Terminated
packages/material-ui/test/typescript/components.spec.tsx:16:  Chip,
packages/material-ui/test/typescript/components.spec.tsx:285:const ChipsTest = () => (
packages/material-ui/test/typescript/components.spec.tsx:287:    <Chip label="Basic Chip" />
packages/material-ui/test/typescript/components.spec.tsx:288:    <Chip avatar={<Avatar>M</Avatar>} label="Clickable Chip" onClick={e => log(e)} />
packages/material-ui/test/typescript/components.spec.tsx:289:    <Chip avatar={<Avatar src={'image.bmp'} />} label="Deletable Chip" onDelete={e => log(e)} />
packages/material-ui/test/typescript/components.spec.tsx:290:    <Chip
packages/material-ui/test/typescript/components.spec.tsx:296:      label="Clickable Deletable Chip"
packages/material-ui/src/styles/props.d.ts:18:import { ChipProps } from '../Chip';
packages/material-ui/src/styles/props.d.ts:122:  MuiChip: ChipProps;
packages/material-ui/src/styles/overrides.d.ts:20:import { ChipClassKey } from '../Chip';

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.test.js",
 "old": "  describe('prop: icon', () => {",
 "new": "  describe('ripple', () => {\n    const TouchRippleProps = {\n      className: 'touch-ripple',\n      classes: { rippleVisible: 'ripple-visible' },\n    };\n\n    [\n      ['onClick', { onClick: () => {} }],\n      ['clickable', { clickable: true }],\n      ['onClick and onDelete', { onClick: () => {}, onDelete: () => {} }],\n      ['a custom component', { clickable: true, component: 'a', href: '#chip' }],\n      ['color and variant', { onClick: () => {}, color: 'primary', variant: 'outlined' }],\n    ].forEach(([name, props]) => {\n      it(`should ripple when pressed with ${name}`, () => {\n        const { container } = render(\n          <Chip label=\"chip\" TouchRippleProps={TouchRippleProps} {...props} />,\n        );\n        const chip = container.querySelector(`.${classes.root}`);\n        expect(chip.querySelector('.touch-ripple')).to.be.ok;\n        expect(chip.querySelectorAll('.ripple-visible')).to.have.lengthOf(0);\n\n        fireEvent.mouseDown(chip);\n        expect(chip.querySelectorAll('.ripple-visible')).to.have.lengthOf(1);\n      });\n    });\n\n    [\n      ['by default', {}],\n      ['with only onDelete', { onDelete: () => {} }],\n      ['with clickable={false}', { clickable: false, onClick: () => {} }],\n    ].forEach(([name, props]) => {\n      it(`should not render a ButtonBase ${name}`, () => {\n        const wrapper = mount(<Chip label=\"chip\" {...props} />);\n        assert.strictEqual(wrapper.find(ButtonBase).exists(), false);\n      });\n    });\n\n    it('should not ripple nor be focusable when disabled', () => {\n      const { getByRole } = render(\n        <Chip label=\"chip\" onClick={() => {}} disabled TouchRippleProps={TouchRippleProps} />,\n      );\n      const chip = getByRole('button');\n      expect(chip.querySelector('.touch-ripple')).to.be.null;\n      expect(chip).to.have.attribute('tabindex', '-1');\n      expect(chip).to.have.attribute('aria-disabled', 'true');\n    });\n  });\n\n  describe('activation', () => {\n    ['div', 'span', 'a'].forEach(component => {\n      [' ', 'Enter'].forEach(key => {\n        it(`should click once on keyUp of \"${key}\" with component=\"${component}\"`, () => {\n          const handleClick = spy();\n          const { getByRole } = render(\n            <Chip label=\"chip\" component={component} onClick={handleClick} />,\n          );\n          const chip = getByRole('button');\n          chip.focus();\n\n          fireEvent.keyDown(chip, { key });\n          fireEvent.keyDown(chip, { key, repeat: true });\n          expect(handleClick.callCount).to.equal(0);\n          fireEvent.keyUp(chip, { key });\n          expect(handleClick.callCount).to.equal(1);\n        });\n      });\n    });\n\n    [['button', {}], ['a', { href: '#chip' }]].forEach(([component, props]) => {\n      it(`should leave Enter to the browser with a native ${component}`, () => {\n        const handleClick = spy();\n        const { getByRole } = render(\n          <Chip label=\"chip\" component={component} onClick={handleClick} {...props} />,\n        );\n        const chip = getByRole('button');\n\n        // not prevented: the browser dispatches the click by itself\n        expect(fireEvent.keyDown(chip, { key: 'Enter' })).to.equal(true);\n        fireEvent.click(chip);\n        fireEvent.keyUp(chip, { key: 'Enter' });\n        expect(handleClick.callCount).to.equal(1);\n      });\n    });\n\n    it('should call onClick on click', () => {\n      const handleClick = spy();\n      const { getByRole } = render(<Chip label=\"chip\" onClick={handleClick} />);\n      fireEvent.click(getByRole('button'));\n      expect(handleClick.callCount).to.equal(1);\n    });\n\n    it('should keep the keyboard activation with clickable={false} and onDelete', () => {\n      const handleClick = spy();\n      const { getByRole } = render(\n        <Chip label=\"chip\" clickable={false} onClick={handleClick} onDelete={() => {}} />,\n      );\n      const chip = getByRole('button');\n      fireEvent.keyDown(chip, { key: 'Enter' });\n      fireEvent.keyUp(chip, { key: 'Enter' });\n      expect(handleClick.callCount).to.equal(1);\n    });\n  });\n\n  describe('prop: icon', () => {"
}
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.test.js",
 "old": "import { assert } from 'chai';",
 "new": "import { assert, expect } from 'chai';"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.test.js",
 "old": "import Avatar from '../Avatar';\nimport Chip from './Chip';\n\ndescribe('<Chip />', () => {\n",
 "new": "import { createClientRender, fireEvent } from 'test/utils/createClientRender';\nimport Avatar from '../Avatar';\nimport ButtonBase from '../ButtonBase';\nimport Chip from './Chip';\n\ndescribe('<Chip />', () => {\n  const render = createClientRender({ strict: true });\n"
}
~~~

#### 9. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Chip.test.js 2>&1 | grep -v "^ *at " | head -120
~~~

**Result 8**

~~~
Edited packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 0, 34.8s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <div> component:
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <div> component:
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <div> component:
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in a (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <a> component:
    in a (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <div> component:
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!․․․Warning: React does not recognize the `TouchRippleProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `touchrippleprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <div> component:
    in div (created by ForwardRef(Chip))
    in ForwardRef(Chip) (created by WithStyles(ForwardRef(Chip)))
    in WithStyles(ForwardRef(Chip))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!․․․․․․
  !!․․․․․․․․

  58 passing (3s)
  8 failing

  1) <Chip />
       ripple
         should ripple when pressed with onClick:
     Error: Warning: React does not recognize the `%s` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `%s` instead. If you accidentally passed it from a parent component, remove it from the DOM element.%s

  2) <Chip />
       ripple
         should ripple when pressed with clickable:
     Error: Warning: React does not recognize the `%s` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `%s` instead. If you accidentally passed it from a parent component, remove it from the DOM element.%s

  3) <Chip />
       ripple
         should ripple when pressed with onClick and onDelete:
     Error: Warning: React does not recognize the `%s` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `%s` instead. If you accidentally passed it from a parent component, remove it from the DOM element.%s

  4) <Chip />
       ripple
         should ripple when pressed with a custom component:
     Error: Warning: React does not recognize the `%s` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `%s` instead. If you accidentally passed it from a parent component, remove it from the DOM element.%s

  5) <Chip />

~~~

#### 10. bash

~~~
cd /testbed; grep -n "component: Component\|const chipRef\|const handleRef" -A1 packages/material-ui/src/Chip/Chip.js; grep -n "const Chip = React" -A28 packages/material-ui/src/Chip/Chip.js
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "import '../Avatar'; // So we don't have any override priority issue.\n",
 "new": "import ButtonBase from '../ButtonBase';\nimport '../Avatar'; // So we don't have any override priority issue.\n"
}
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "    component: Component = 'div',",
 "new": "    component = 'div',"
}
~~~

**Result 10**

~~~
exit code 0, 2.9s
275:    component: Component = 'div',
276-    deleteIcon: deleteIconProp,
--
289:  const chipRef = React.useRef(null);
290:  const handleRef = useForkRef(chipRef, ref);
291-
268:const Chip = React.forwardRef(function Chip(props, ref) {
269-  const {
270-    avatar: avatarProp,
271-    classes,
272-    className,
273-    clickable: clickableProp,
274-    color = 'default',
275-    component: Component = 'div',
276-    deleteIcon: deleteIconProp,
277-    disabled = false,
278-    icon: iconProp,
279-    label,
280-    onClick,
281-    onDelete,
282-    onKeyDown,
283-    onKeyUp,
284-    size = 'medium',
285-    variant = 'default',
286-    ...other
287-  } = props;
288-
289-  const chipRef = React.useRef(null);
290-  const handleRef = useForkRef(chipRef, ref);
291-
292-  const handleDeleteIconClick = event => {
293-    // Stop the event from bubbling up to the `Chip`
294-    event.stopPropagation();
295-    if (onDelete) {
296-      onDelete(event);

~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "  const handleRef = useForkRef(chipRef, ref);\n",
 "new": "  const handleRef = useForkRef(chipRef, ref);\n  // The key which will trigger `onClick` once released.\n  const activationKeyRef = React.useRef(null);\n\n  const clickable = clickableProp !== false && onClick ? true : clickableProp;\n  const small = size === 'small';\n\n  const handleClick = event => {\n    // ButtonBase emulates the click of non-native buttons on keydown.\n    // The chip is activated on keyup instead.\n    if (event.type === 'keydown') {\n      activationKeyRef.current = event.key;\n      return;\n    }\n\n    onClick(event);\n  };\n"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "    if ([' ', 'Enter', 'Backspace', 'Delete', 'Escape'].indexOf(event.key) !== -1) {\n      event.preventDefault();\n    }\n  };",
 "new": "    const key = event.key;\n    if (key === ' ' || key === 'Enter') {\n      // ButtonBase handles these keys when the chip is clickable.\n      if (!clickable) {\n        event.preventDefault();\n        activationKeyRef.current = key;\n      }\n    } else if (['Backspace', 'Delete', 'Escape'].indexOf(key) !== -1) {\n      event.preventDefault();\n    }\n  };"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

**Result 14**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "    if (onClick && (key === ' ' || key === 'Enter')) {\n      onClick(event);\n    } else if",
 "new": "    if (key === ' ' || key === 'Enter') {\n      const activated = activationKeyRef.current === key;\n      activationKeyRef.current = null;\n      if (onClick && activated) {\n        onClick(event);\n      }\n    } else if"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "  const clickable = clickableProp !== false && onClick ? true : clickableProp;\n  const small = size === 'small';\n\n  let deleteIcon",
 "new": "  let deleteIcon"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "  return (\n    <Component\n      role",
 "new": "  const Component = clickable ? ButtonBase : component;\n  const buttonProps = clickable ? { component, disabled } : {};\n\n  return (\n    <Component\n      role"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.js",
 "old": "      onClick={onClick}\n      onKeyDown={handleKeyDown}\n      onKeyUp={handleKeyUp}\n      ref={handleRef}\n",
 "new": "      onClick={onClick ? handleClick : undefined}\n      onKeyDown={handleKeyDown}\n      onKeyUp={handleKeyUp}\n      ref={handleRef}\n      {...buttonProps}\n"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Chip.test.js 2>&1 | grep -v \"^ *at \" | tail -60; git stash list | head -2; npx eslint packages/material-ui/src/Chip/*.js; npx prettier --check packages/material-ui/src/Chip/*.js; grep -rn \"<Chip\" -A8 docs/src/pages --include=*.js | grep -n \"component=\\|tabIndex\\|disabled\"",
 "timeout_s": 170
}
~~~

**Result 19**

~~~
exit code 0, 53.8s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  !!․․․․․․․․

  64 passing (7s)
  2 failing

  1) <Chip />
       activation
         should leave Enter to the browser with a native button:
     AssertionError: expected undefined to equal true

  2) <Chip />
       activation
         should leave Enter to the browser with a native a:
     AssertionError: expected undefined to equal true



Checking formatting...
All matched files use Prettier code style!
35:docs/src/pages/components/chips/SmallOutlinedChips.js-66-        component="a"
98:docs/src/pages/components/chips/SmallChips.js:54:      <Chip size="small" label="Clickable Link" component="a" href="#chip" clickable />
129:docs/src/pages/components/chips/Chips.js:33:      <Chip label="Disabled" disabled />
148:docs/src/pages/components/chips/Chips.js:52:      <Chip label="Clickable Link" component="a" href="#chip" clickable />
206:docs/src/pages/components/chips/OutlinedChips.js:33:      <Chip label="Disabled" disabled variant="outlined" />
233:docs/src/pages/components/chips/OutlinedChips.js:60:      <Chip label="Clickable link" component="a" href="#chip" clickable variant="outlined" />
264:docs/src/pages/components/autocomplete/IntegrationReactSelect.js-296-      tabIndex={-1}
275:docs/src/pages/components/autocomplete/IntegrationDownshift.js-186-                    tabIndex={-1}

~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/Chip/Chip.test.js",
 "old": "        // not prevented: the browser dispatches the click by itself\n        expect(fireEvent.keyDown(chip, { key: 'Enter' })).to.equal(true);\n        fireEvent.click(chip);",
 "new": "        const handleKeyDown = spy(event => event.defaultPrevented);\n        document.addEventListener('keydown', handleKeyDown);\n        fireEvent.keyDown(chip, { key: 'Enter' });\n        document.removeEventListener('keydown', handleKeyDown);\n\n        // not prevented: the browser dispatches the click by itself\n        expect(handleKeyDown.returnValues).to.deep.equal([false]);\n        fireEvent.click(chip);"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Chip.test.js packages/material-ui/src/ButtonBase/ButtonBase.test.js packages/material-ui/src/Avatar/Avatar.test.js 2>&1 | grep -v \"^ *at \" | tail -30; git stash list; npx prettier --check packages/material-ui/src/Chip/*.js; npx eslint packages/material-ui/src/Chip; git diff packages/material-ui/src/Chip/Chip.js",
 "timeout_s": 170
}
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; git show HEAD:packages/material-ui/src/Chip/Chip.test.js > packages/material-ui/src/Chip/Orig.test.js; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Orig.test.js 2>&1 | tail -8; rm packages/material-ui/src/Chip/Orig.test.js; git status --short",
 "timeout_s": 170
}
~~~

**Result 21**

~~~
exit code 0, 41.3s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․

  133 passing (5s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Chip/Chip.js b/packages/material-ui/src/Chip/Chip.js
index 5a7d605d7..9a259b6c8 100644
--- a/packages/material-ui/src/Chip/Chip.js
+++ b/packages/material-ui/src/Chip/Chip.js
@@ -7,6 +7,7 @@ import { emphasize, fade } from '../styles/colorManipulator';
 import useForkRef from '../utils/useForkRef';
 import unsupportedProp from '../utils/unsupportedProp';
 import capitalize from '../utils/capitalize';
+import ButtonBase from '../ButtonBase';
 import '../Avatar'; // So we don't have any override priority issue.

 export const styles = theme => {
@@ -272,7 +273,7 @@ const Chip = React.forwardRef(function Chip(props, ref) {
     className,
     clickable: clickableProp,
     color = 'default',
-    component: Component = 'div',
+    component = 'div',
     deleteIcon: deleteIconProp,
     disabled = false,
     icon: iconProp,
@@ -288,6 +289,22 @@ const Chip = React.forwardRef(function Chip(props, ref) {

   const chipRef = React.useRef(null);
   const handleRef = useForkRef(chipRef, ref);
+  // The key which will trigger `onClick` once released.
+  const activationKeyRef = React.useRef(null);
+
+  const clickable = clickableProp !== false && onClick ? true : clickableProp;
+  const small = size === 'small';
+
+  const handleClick = event => {
+    // ButtonBase emulates the click of non-native buttons on keydown.
+    // The chip is activated on keyup instead.
+    if (event.type === 'keydown') {
+      activationKeyRef.current = event.key;
+      return;
+    }
+
+    onClick(event);
+  };

   const handleDeleteIconClick = event => {
     // Stop the event from bubbling up to the `Chip`
@@ -307,7 +324,14 @@ const Chip = React.forwardRef(function Chip(props, ref) {
       return;
     }

-    if ([' ', 'Enter', 'Backspace', 'Delete', 'Escape'].indexOf(event.key) !== -1) {
+    const key = event.key;
+    if (key === ' ' || key === 'Enter') {
+      // ButtonBase handles these keys when the chip is clickable.
+      if (!clickable) {
+        event.preventDefault();
+        activationKeyRef.current = key;
+      }
+    } else if (['Backspace', 'Delete', 'Escape'].indexOf(key) !== -1) {
       event.preventDefault();
     }
   };
@@ -323,8 +347,12 @@ const Chip = React.forwardRef(function Chip(props, ref) {
     }

     const key = event.key;
-    if (onClick && (key === ' ' || key === 'Enter')) {
-      onClick(event);
+    if (key === ' ' || key === 'Enter') {
+      const activated = activationKeyRef.current === key;
+      activationKeyRef.current = null;
+      if (onClick && activated) {
+        onClick(event);
+      }
     } else if (onDelete && (key === 'Backspace' || key === 'Delete')) {
       onDelete(event);
     } else if (key === 'Escape' && chipRef.current) {
@@ -332,9 +360,6 @@ const Chip = React.forwardRef(function Chip(props, ref) {
     }
   };

-  const clickable = clickableProp !== false && onClick ? true : clickableProp;
-  const small = size === 'small';
-
   let deleteIcon = null;
   if (onDelete) {
     const customClasses = clsx({
@@ -388,6 +413,9 @@ const Chip = React.forwardRef(function Chip(props, ref) {
     }
   }

+  const Component = clickable ? ButtonBase : component;
+  const buttonProps = clickable ? { component, disabled } : {};
+
   return (
     <Component
       role={clickable || onDelete ? 'button' : undefined}
@@ -408,10 +436,11 @@ const Chip = React.forwardRef(function Chip(props, ref) {
         className,
       )}
       tabIndex={clickable || onDelete ? 0 : undefined}
-      onClick={onClick}
+      onClick={onClick ? handleClick : undefined}
       onKeyDown={handleKeyDown}
       onKeyUp={handleKeyUp}
       ref={handleRef}
+      {...buttonProps}
       {...other}
     >
       {avatar || icon}

~~~

**Result 22**

~~~
exit code 0, 17.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  47 passing (2s)

 M package.json
 M packages/material-ui/src/Chip/Chip.js
 M packages/material-ui/src/Chip/Chip.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Clickable chips now show the ripple when pressed. A chip that is clickable (through `onClick` or `clickable`) renders on top of `ButtonBase`, as the other button-like components do.

The Chip, ButtonBase and Avatar test files pass, and so does the original Chip test file run unchanged. I didn't run the full suite or a type-check, since no type definitions changed. I haven't looked at the ripple in a real browser either.

**What stays the same**
- The root element is still a `div` by default, or whatever you pass as `component`. Links like `component="a"` get the ripple too.
- Chips that aren't clickable don't use `ButtonBase` and don't ripple: plain ones, ones with only `onDelete`, and `clickable={false}`.
- Space and Enter still call `onClick` once, when the key is released. `ButtonBase` normally fires on key press, so I handled that in `Chip.js` to avoid a double call.

**What behaves differently**
- **Links and native buttons:** the browser now handles the keyboard for clickable chips rendered as a `button` or as an `a` with `href`. Enter follows the link, which the chip used to block. Space no longer triggers `onClick` on chips that are links, as with the other link buttons.
- **Disabled chips:** a disabled clickable chip has no ripple, can't be reached with Tab and gets `aria-disabled`.
- **Delete icon:** on a chip with both `onClick` and `onDelete`, pressing the delete icon also shows the chip's ripple.

The source change is all in `packages/material-ui/src/Chip/Chip.js`. I also added tests to `Chip.test.js` for the ripple, disabled chips and keyboard behaviour.
~~~

Session completed.
