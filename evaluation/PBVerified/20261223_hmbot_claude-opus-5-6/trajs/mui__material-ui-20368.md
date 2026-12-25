# mui__material-ui-20368

Local evaluation result: resolved.

Submitted patch SHA-256: `1454813b3afcf41d56fa1ebc65d91e9621cb0435e7431a98a3eddec3115510e0`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat packages/material-ui/src/Chip/Chip.js | sed -n 270,480p; git log --oneline -8 -- packages/material-ui/src/Chip/Chip.js; grep -n '"test' package.json
~~~

**Result 1**

~~~
exit code 0, 0.2s
151834f4e [core] Add missing test case for restricted-path-imports (#20350)
67468679f [ExpansionPanel] Use theme.spacing in summary (#20344)
07c94a9dc [Select] onChange fired with current value (#20361)
    className,
    clickable: clickableProp,
    color = 'default',
    component: ComponentProp,
    deleteIcon: deleteIconProp,
    disabled = false,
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

  const handleDeleteIconClick = (event) => {
    // Stop the event from bubbling up to the `Chip`
    event.stopPropagation();
    if (onDelete) {
      onDelete(event);
    }
  };

  const isDeleteKeyboardEvent = (keyboardEvent) =>
    keyboardEvent.key === 'Backspace' || keyboardEvent.key === 'Delete';

  const handleKeyDown = (event) => {
    if (isDeleteKeyboardEvent(event)) {
      // will be handled in keyUp, otherwise some browsers
      // might init navigation
      event.preventDefault();
    }

    if (onKeyDown) {
      onKeyDown(event);
    }
  };

  const handleKeyUp = (event) => {
    if (onKeyUp) {
      onKeyUp(event);
    }

    // Ignore events from children of `Chip`.
    if (event.currentTarget !== event.target) {
      return;
    }

    if (onDelete && isDeleteKeyboardEvent(event)) {
      onDelete(event);
    } else if (event.key === 'Escape' && chipRef.current) {
      chipRef.current.blur();
    }
  };

  const clickable = clickableProp !== false && onClick ? true : clickableProp;
  const small = size === 'small';

  const Component = ComponentProp || (clickable ? ButtonBase : 'div');
  const moreProps = Component === ButtonBase ? { component: 'div' } : {};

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
      aria-disabled={disabled ? true : undefined}
      tabIndex={clickable || onDelete ? 0 : undefined}
      onClick={onClick}
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      ref={handleRef}
      {...moreProps}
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
   * If `true`, the chip will appear clickable, and will raise when pressed,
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
27471b456 Bump prettier to 2.0.0 (#20211)
c5f4a8691 [Chip] prevent event default when onDelete is triggered (#20051)
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
bdebdfd48 [core] Batch small changes (#19416)
04ca9bbc0 [core] Batch small changes (#19097)
e8703bfda [Chip] Support text-overflow ellipsis by default (#18708)
2c41ac930 [Rating] Improve mobile support (#18603)
a83a7b3de [core] Batch changes (#18395)
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
40:    "test:umd": "node packages/material-ui/test/umd/run.js",
41:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
42:    "test:watch": "yarn test:unit --watch",

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Chip/Chip.test.js; cat packages/material-ui/src/ButtonBase/ButtonBase.js | sed -n 150,300p; grep -rn "isContentEditable\|event.target !== event.currentTarget\|event.target === event.currentTarget\|currentTarget === event.target" packages/*/src --include=*.js --include=*.tsx --include=*.ts
~~~

**Result 2**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { spy, stub } from 'sinon';
import CheckBox from '../internal/svg-icons/CheckBox';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import { createClientRender, fireEvent } from 'test/utils/createClientRender';
import Avatar from '../Avatar';
import Chip from './Chip';

describe('<Chip />', () => {
  let classes;
  let mount;
  const render = createClientRender();

  before(() => {
    classes = getClasses(<Chip />);
    mount = createMount({ strict: true });
  });

  describeConformance(<Chip />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'span',
    after: () => mount.cleanUp(),
  }));

  describe('text only', () => {
    it('is not in tab order', () => {
      const { container } = render(<Chip label="My text Chip" />);

      expect(container.querySelectorAll('[tabindex]')).to.have.length(0);
    });

    it('should renders certain classes and contains a label', () => {
      const { container } = render(<Chip label="My text Chip" />);

      const chip = container.querySelector(`.${classes.root}`);
      const label = container.querySelector(`.${classes.label}`);

      expect(label).to.have.property('tagName', 'SPAN');
      expect(label).to.have.text('My text Chip');

      expect(chip).to.have.class(classes.root);
      expect(chip).not.to.have.class(classes.colorPrimary);
      expect(chip).not.to.have.class(classes.colorSecondary);
      expect(chip).not.to.have.class(classes.clickable);
      expect(chip).not.to.have.class(classes.clickableColorPrimary);
      expect(chip).not.to.have.class(classes.clickableColorSecondary);
      expect(chip).not.to.have.class(classes.deletable);
      expect(chip).not.to.have.class(classes.deletableColorPrimary);
      expect(chip).not.to.have.class(classes.deletableColorSecondary);
    });

    it('should render with the root and the primary class', () => {
      const { container } = render(<Chip color="primary" />);

      const chip = container.querySelector(`.${classes.root}`);
      expect(chip).to.have.class(classes.colorPrimary);
    });

    it('should render with the root and the secondary class', () => {
      const { container } = render(<Chip color="secondary" />);

      const chip = container.querySelector(`.${classes.root}`);
      expect(chip).to.have.class(classes.colorSecondary);
    });
  });

  describe('clickable chip', () => {
    it('renders as a button in taborder with the label as the accessible name', () => {
      const { getByRole } = render(<Chip label="My Chip" onClick={() => {}} />);

      const button = getByRole('button');
      expect(button).to.have.property('tabIndex', 0);
      expect(button).to.have.accessibleName('My Chip');
    });

    it('should apply user value of tabIndex', () => {
      // eslint-disable-next-line jsx-a11y/tabindex-no-positive
      const { getByRole } = render(<Chip label="My Chip" onClick={() => {}} tabIndex={5} />);

      expect(getByRole('button')).to.have.property('tabIndex', 5);
    });

    it('should render with the root and clickable class', () => {
      const { container } = render(<Chip label="My Chip" onClick={() => {}} />);

      const chip = container.querySelector(`.${classes.root}`);
      expect(chip).to.have.class(classes.root);
      expect(chip).to.have.class(classes.clickable);
    });

    it('should render with the root and clickable primary class', () => {
      const { getByRole } = render(<Chip label="My Chip" onClick={() => {}} color="primary" />);

      const button = getByRole('button');
      expect(button).to.have.class(classes.root);
      expect(button).to.have.class(classes.colorPrimary);
      expect(button).to.have.class(classes.clickable);
      expect(button).to.have.class(classes.clickableColorPrimary);
    });

    it('should render with the root and outlined clickable primary class', () => {
      const { container } = render(
        <Chip color="primary" label="My Chip" onClick={() => {}} variant="outlined" />,
      );

      const chip = container.querySelector(`.${classes.root}`);
      expect(chip).to.have.class(classes.root);
      expect(chip).to.have.class(classes.colorPrimary);
      expect(chip).to.have.class(classes.clickable);
      expect(chip).to.have.class(classes.clickableColorPrimary);
      expect(chip).to.have.class(classes.outlined);
      expect(chip).to.have.class(classes.outlinedPrimary);
    });

    it('should render with the root and clickable secondary class', () => {
      const { getByRole } = render(
        <Chip color="secondary" label="My Chip" onClick={() => {}} variant="outlined" />,
      );

      const button = getByRole('button');
      expect(button).to.have.class(classes.root);
      expect(button).to.have.class(classes.colorSecondary);
      expect(button).to.have.class(classes.clickable);
      expect(button).to.have.class(classes.clickableColorSecondary);
    });
  });

  describe('deletable Avatar chip', () => {
    it('should render a button in tab order with the avatar', () => {
      const { container, getByRole } = render(
        <Chip
          avatar={<Avatar id="avatar">MB</Avatar>}
          label="Text Avatar Chip"
          onDelete={() => {}}
        />,
      );

      expect(getByRole('button')).to.have.property('tabIndex', 0);
      expect(container.querySelector('#avatar')).to.be.ok;
    });

    it('should apply user value of tabIndex', () => {
      const { container, getByRole } = render(
        <Chip
          avatar={<Avatar id="avatar">MB</Avatar>}
          label="Text Avatar Chip"
          onDelete={() => {}}
          // eslint-disable-next-line jsx-a11y/tabindex-no-positive
          tabIndex={5}
        />,
      );

      expect(getByRole('button')).to.have.property('tabIndex', 5);
      const elementsInTabOrder = A
...[7431 characters omitted]...
  const handleDelete = spy();
          const handleKeyDown = spy((event) => {
            return event.defaultPrevented;
          });
          const { getAllByRole } = render(
            <Chip onClick={() => {}} onKeyDown={handleKeyDown} onDelete={handleDelete} />,
          );
          const chip = getAllByRole('button')[0];
          chip.focus();

          fireEvent.keyDown(document.activeElement, { key });

          // defaultPrevented?
          expect(handleKeyDown.returnValues[0]).to.equal(true);
          expect(handleDelete.callCount).to.equal(0);

          fireEvent.keyUp(document.activeElement, { key });

          expect(handleDelete.callCount).to.equal(1);
        });
      });
    });

    describe('with children that generate events', () => {
      ['Backspace', 'Delete'].forEach((key) => {
        it(`should not call onDelete for child keyup event when '${key}' is released`, () => {
          const handleDelete = spy();
          const handleKeyUp = spy();
          render(
            <Chip
              onDelete={handleDelete}
              label={<input autoFocus className="child-input" onKeyUp={handleKeyUp} />}
            />,
          );

          fireEvent.keyUp(document.activeElement, { key });
          expect(handleKeyUp.callCount).to.equal(1);
          expect(handleDelete.callCount).to.equal(0);
        });
      });

      it(`should not call onClick for child keyup event when 'Space' is released`, () => {
        const handleClick = spy();
        const handleKeyUp = spy();
        render(
          <Chip
            onClick={handleClick}
            label={<input autoFocus className="child-input" onKeyUp={handleKeyUp} />}
          />,
        );

        fireEvent.keyUp(document.activeElement, { key: ' ' });
        expect(handleKeyUp.callCount).to.equal(1);
        expect(handleClick.callCount).to.equal(0);
      });

      it(`should not call onClick for child keydown event when 'Enter' is pressed`, () => {
        const handleClick = spy();
        const handleKeyDown = spy();
        render(
          <Chip
            onClick={handleClick}
            label={<input autoFocus className="child-input" onKeyDown={handleKeyDown} />}
          />,
        );

        fireEvent.keyDown(document.activeElement, { key: 'Enter' });
        expect(handleKeyDown.callCount).to.equal(1);
        expect(handleClick.callCount).to.equal(0);
      });

      it('should not call onClick for child event when `space` is released', () => {
        const handleClick = spy();
        const handleKeyUp = spy();
        render(
          <Chip
            onClick={handleClick}
            label={<input autoFocus className="child-input" onKeyUp={handleKeyUp} />}
          />,
        );

        fireEvent.keyUp(document.activeElement, { key: ' ' });

        expect(handleClick.callCount).to.equal(0);
        expect(handleKeyUp.callCount).to.equal(1);
      });

      it('should not call onClick for child event when `enter` is pressed', () => {
        const handleClick = spy();
        const handleKeyDown = spy();
        render(
          <Chip
            onClick={handleClick}
            label={<input autoFocus className="child-input" onKeyDown={handleKeyDown} />}
          />,
        );

        fireEvent.keyDown(document.activeElement, { key: 'Enter' });

        expect(handleClick.callCount).to.equal(0);
        expect(handleKeyDown.callCount).to.equal(1);
      });
    });
  });

  describe('prop: icon', () => {
    it('should render the icon', () => {
      const { getByTestId } = render(<Chip icon={<span data-testid="test-icon" />} />);

      expect(getByTestId('test-icon')).to.have.class(classes.icon);
    });
  });

  describe('prop: size', () => {
    it('should render with the sizeSmall class', () => {
      const { container } = render(<Chip size="small" />);

      const chip = container.querySelector(`.${classes.root}`);
      expect(chip).to.have.class(classes.sizeSmall);
    });

    it('should render the label with the labelSmall class', () => {
      const { container } = render(<Chip size="small" label="small chip" />);

      const label = container.querySelector(`.${classes.label}`);
      expect(label).to.have.class(classes.labelSmall);
    });

    it('should render an avatar with the avatarSmall class', () => {
      const { container } = render(
        <Chip size="small" avatar={<Avatar className="my-Avatar">MB</Avatar>} />,
      );

      const avatar = container.querySelector('.my-Avatar');
      expect(avatar).to.have.class(classes.avatar);
      expect(avatar).to.have.class(classes.avatarSmall);
    });

    it('should render an icon with the icon and iconSmall classes', () => {
      const { container } = render(<Chip size="small" icon={<span id="test-icon" />} />);

      const icon = container.querySelector('#test-icon');
      expect(icon).to.have.class(classes.icon);
      expect(icon).to.have.class(classes.iconSmall);
    });

    it('should render the delete icon with the deleteIcon and deleteIconSmall classes', () => {
      const { container } = render(<Chip size="small" onDelete={() => {}} />);

      const icon = container.querySelector('svg[data-mui-test="CancelIcon"]');
      expect(icon).to.have.class(classes.deleteIcon);
      expect(icon).to.have.class(classes.deleteIconSmall);
    });
  });
});
    (event) => {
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

  const handleFocus = useEventCallback((event) => {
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

  const isNonNativeButton = () => {
    const button = getButtonNode();
    return component && component !== 'button' && !(button.tagName === 'A' && button.href);
  };

  /**
   * IE 11 shim for https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat
   */
  const keydownRef = React.useRef(false);
  const handleKeyDown = useEventCallback((event) => {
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

    if (event.target === event.currentTarget && isNonNativeButton() && event.key === ' ') {
      event.preventDefault();
    }

    if (onKeyDown) {
      onKeyDown(event);
    }

    // Keyboard accessibility for non interactive elements
    if (
      event.target === event.currentTarget &&
      isNonNativeButton() &&
      event.key === 'Enter' &&
      !disabled
    ) {
      event.preventDefault();
      if (onClick) {
        onClick(event);
      }
    }
  });
  const handleKeyUp = useEventCallback((event) => {
    // calling preventDefault in keyUp on a <button> will not dispatch a click event if Space is pressed
    // https://codesandbox.io/s/button-keyup-preventdefault-dn7f0
    if (
      focusRipple &&
      event.key === ' ' &&
      rippleRef.current &&
      focusVisible &&
      !event.defaultPrevented
    ) {
      keydownRef.current = false;
      event.persist();
      rippleRef.current.stop(event, () => {
        rippleRef.current.pulsate(event);
      });
    }
    if (onKeyUp) {
      onKeyUp(event);
    }

    // Keyboard accessibility for non interactive elements
    if (
      onClick &&
      event.target === event.currentTarget &&
      isNonNativeButton() &&
      event.key === ' ' &&
      !event.defaultPrevented
    ) {
      onClick(event);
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
packages/material-ui-lab/src/TreeItem/TreeItem.js:318:    if (!focused && event.currentTarget === event.target) {
packages/material-ui/src/utils/focusVisible.js:43:  if (node.isContentEditable) {
packages/material-ui/src/InputBase/InputBase.js:347:    if (inputRef.current && event.currentTarget === event.target) {
packages/material-ui/src/ButtonBase/ButtonBase.js:206:    if (event.target === event.currentTarget && isNonNativeButton() && event.key === ' ') {
packages/material-ui/src/ButtonBase/ButtonBase.js:216:      event.target === event.currentTarget &&
packages/material-ui/src/ButtonBase/ButtonBase.js:250:      event.target === event.currentTarget &&
packages/material-ui/src/Modal/Modal.js:172:    if (event.target !== event.currentTarget) {
packages/material-ui/src/Dialog/Dialog.js:182:    if (event.target !== event.currentTarget) {

~~~

**Assistant**

~~~
The cause is in `handleKeyDown`: it calls `preventDefault` for events that bubble up from children, while `handleKeyUp` already ignores those. I'll write the tests first.
~~~

#### 3. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.test.js",
 "old": "          expect(handleKeyUp.callCount).to.equal(1);\n          expect(handleDelete.callCount).to.equal(0);\n        });\n      });\n",
 "new": "          expect(handleKeyUp.callCount).to.equal(1);\n          expect(handleDelete.callCount).to.equal(0);\n        });\n\n        [\n          ['a TextField', <TextField autoFocus defaultValue=\"foo\" />],\n          ['an input', <input autoFocus defaultValue=\"foo\" />],\n          ['a textarea', <textarea autoFocus defaultValue=\"foo\" />],\n        ].forEach(([name, label]) => {\n          [\n            ['no handlers', {}],\n            ['onClick', { onClick: () => {} }],\n            ['onDelete', { onDelete: () => {} }],\n          ].forEach(([propsName, props]) => {\n            it(`should not prevent default of '${key}' pressed in ${name} with ${propsName}`, () => {\n              const handleKeyDown = spy((event) => event.defaultPrevented);\n              render(<Chip {...props} label={label} onKeyDown={handleKeyDown} />);\n\n              // fireEvent returns false if the default was prevented\n              expect(fireEvent.keyDown(document.activeElement, { key })).to.equal(true);\n              expect(handleKeyDown.callCount).to.equal(1);\n              expect(handleKeyDown.returnValues[0]).to.equal(false);\n            });\n          });\n        });\n      });\n"
}
~~~

**Result 3**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.test.js",
 "old": "import Avatar from '../Avatar';\n",
 "new": "import Avatar from '../Avatar';\nimport TextField from '../TextField';\n"
}
~~~

**Result 4**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Chip/Chip.test.js 2>&1 | head -120; grep -n "keyboard\|Escape\|blur" -A22 packages/material-ui/src/Chip/Chip.test.js | head -120
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 80.5s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!!!!!!․!!!!!!!!!․․
  ․․․․․․․․

  46 passing (649ms)
  18 failing

  1) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a TextField with no handlers:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  2) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a TextField with onClick:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  3) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a TextField with onDelete:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  4) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in an input with no handlers:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  5) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in an input with onClick:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  6) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in an input with onDelete:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  7) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a textarea with no handlers:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  8) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a textarea with onClick:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  9) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a textarea with onDelete:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  10) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Delete' pressed in a TextField with no handlers:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  11) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Delete' pressed in a TextField with onClick:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  12) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Delete' pressed in a TextField with onDelete:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  13) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Delete' pressed in an input with no handlers:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
      at processImmediate (node:internal/timers:466:21)

  14) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Delete' pressed in an input with onClick:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:420:77)
312:  describe('reacts to keyboard chip', () => {
313-    it('should call onKeyDown when a key is pressed', () => {
314-      const handleKeydown = stub().callsFake((event) => event.key);
315-      const { getByRole } = render(<Chip onClick={() => {}} onKeyDown={handleKeydown} />);
316-      const chip = getByRole('button');
317-      chip.focus();
318-
319-      fireEvent.keyDown(document.activeElement, { key: 'p' });
320-
321-      expect(handleKeydown.callCount).to.equal(1);
322-      expect(handleKeydown.firstCall.returnValue).to.equal('p');
323-    });
324-
325-    it('should unfocus when a esc key is pressed', () => {
326-      const handleBlur = spy();
327-      const handleKeydown = spy();
328-      const { getByRole } = render(
329-        <Chip onBlur={handleBlur} onClick={() => {}} onKeyDown={handleKeydown} />,
330-      );
331-      const chip = getByRole('button');
332-      chip.focus();
333-
334:      fireEvent.keyUp(document.activeElement, { key: 'Escape' });
335-
336-      expect(handleBlur.callCount).to.equal(1);
337-      expect(chip).not.to.to.have.focus;
338-    });
339-
340-    it('should call onClick when `space` is released ', () => {
341-      const handleClick = spy();
342-      const { getByRole } = render(<Chip onClick={handleClick} />);
343-      const chip = getByRole('button');
344-      chip.focus();
345-
346-      fireEvent.keyUp(document.activeElement, { key: ' ' });
347-
348-      expect(handleClick.callCount).to.equal(1);
349-    });
350-
351-    it('should call onClick when `enter` is pressed ', () => {
352-      const handleClick = spy();
353-      const { getByRole } = render(<Chip onClick={handleClick} />);
354-      const chip = getByRole('button');
355-      chip.focus();
356-

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
Those failures came from my test, not the bug: this repo's `fireEvent.keyDown` wrapper returns `undefined`. I'll drop that assertion and re-run before touching the source.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.test.js",
 "old": "              // fireEvent returns false if the default was prevented\n              expect(fireEvent.keyDown(document.activeElement, { key })).to.equal(true);\n              expect(",
 "new": "              fireEvent.keyDown(document.activeElement, { key });\n\n              expect("
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Chip.test.js 2>&1 | head -30
~~~

**Result 7**

~~~
exit code 0, 4.9s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!!!!!!․!!!!!!!!!․․
  ․․․․․․․․

  46 passing (927ms)
  18 failing

  1) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a TextField with no handlers:

      AssertionError: expected true to equal false
      + expected - actual

      -true
      +false

      at Context.<anonymous> (packages/material-ui/src/Chip/Chip.test.js:422:56)
      at processImmediate (node:internal/timers:466:21)

  2) <Chip />
       reacts to keyboard chip
         with children that generate events
           should not prevent default of 'Backspace' pressed in a TextField with onClick:

      AssertionError: expected true to equal false

~~~

**Assistant**

~~~
Now they fail because of the bug itself. Next, the fix.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Chip/Chip.js",
 "old": "    if (isDeleteKeyboardEvent(event)) {\n      // will",
 "new": "    // Ignore events from children of `Chip`.\n    if (event.currentTarget === event.target && isDeleteKeyboardEvent(event)) {\n      // will"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/Chip/Chip.js (1 replacement(s)).
~~~

#### 9. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Chip/Chip.test.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -30; npx eslint packages/material-ui/src/Chip; npx prettier --check packages/material-ui/src/Chip/*.js; git diff packages/material-ui/src/Chip/Chip.js
~~~

**Result 9**

~~~
exit code 0, 14.5s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  141 passing (3s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Chip/Chip.js b/packages/material-ui/src/Chip/Chip.js
index f80d27599..38328e963 100644
--- a/packages/material-ui/src/Chip/Chip.js
+++ b/packages/material-ui/src/Chip/Chip.js
@@ -299,7 +299,8 @@ const Chip = React.forwardRef(function Chip(props, ref) {
     keyboardEvent.key === 'Backspace' || keyboardEvent.key === 'Delete';

   const handleKeyDown = (event) => {
-    if (isDeleteKeyboardEvent(event)) {
+    // Ignore events from children of `Chip`.
+    if (event.currentTarget === event.target && isDeleteKeyboardEvent(event)) {
       // will be handled in keyUp, otherwise some browsers
       // might init navigation
       event.preventDefault();

~~~

**Assistant**

~~~
Backspace and Delete now work again in a `TextField`, or any other editable element, nested in a `Chip`'s label.

**Cause:** `Chip` cancels the browser's default action for these keys so that pressing them on the chip doesn't trigger page navigation. It also did this when the key press came from an element inside the chip, so the nested input never deleted anything.

**Fix:** in `packages/material-ui/src/Chip/Chip.js`, the key-down handler now only cancels the default when the chip itself is the target. The key-up handler already had this check. Pressing Backspace or Delete on the focused chip still calls `onDelete` as before. No public types or props changed.

**Tests:** I added cases to `Chip.test.js` for both keys in a `TextField`, an `input` and a `textarea`, with no handlers, with `onClick` and with `onDelete`. They failed before the fix and pass now. The existing `Chip` and `Autocomplete` tests, which I ran alongside them, also pass, and lint is clean. I didn't try it in a real browser: the tests check that the default action is no longer cancelled, not that the text is actually deleted.
~~~

Session completed.
