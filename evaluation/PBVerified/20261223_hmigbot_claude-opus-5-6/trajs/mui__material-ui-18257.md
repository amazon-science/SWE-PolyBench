# mui__material-ui-18257

Local evaluation result: resolved.

Submitted patch SHA-256: `a7045ea0b514daf678cc8a6e3f15de31d7cbcdc39e5c8836dabcebc0ea9437f1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head; ls packages/material-ui/src/Select packages/material-ui/src/NativeSelect packages/material-ui/src/TextField packages/material-ui/src/TablePagination; cat packages/material-ui/src/Select/Select.js packages/material-ui/src/Select/Select.d.ts; grep -n '"test\|"typescript\|"docs:api' package.json packages/material-ui/package.json
~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/NativeSelect/NativeSelect.js packages/material-ui/src/NativeSelect/NativeSelectInput.js packages/material-ui/src/TextField/TextField.js; cat packages/material-ui/src/Select/SelectInput.js
~~~

**Result 1**

~~~
exit code 0, 1.6s
b29c294f5 [TextField] Add demo for color prop (#18220)
a2cc73199 [Autocomplete] Fix Enter key clearing selected option (#18229)
4d260e8ce Bump emotion from 10.0.17 to 10.0.23 (#18186)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/NativeSelect:
NativeSelect.d.ts
NativeSelect.js
NativeSelect.test.js
NativeSelectInput.d.ts
NativeSelectInput.js
NativeSelectInput.test.js
index.d.ts
index.js

packages/material-ui/src/Select:
Select.d.ts
Select.js
Select.test.js
SelectInput.d.ts
SelectInput.js
index.d.ts
index.js

packages/material-ui/src/TablePagination:
TablePagination.d.ts
TablePagination.js
TablePagination.spec.tsx
TablePagination.test.js
TablePaginationActions.d.ts
TablePaginationActions.js
index.d.ts
index.js

packages/material-ui/src/TextField:
TextField.d.ts
TextField.js
TextField.spec.tsx
TextField.test.js
index.d.ts
index.js
import React from 'react';
import PropTypes from 'prop-types';
import { mergeClasses } from '@material-ui/styles';
import SelectInput from './SelectInput';
import formControlState from '../FormControl/formControlState';
import useFormControl from '../FormControl/useFormControl';
import withStyles from '../styles/withStyles';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
import Input from '../Input';
import { styles as nativeSelectStyles } from '../NativeSelect/NativeSelect';
import NativeSelectInput from '../NativeSelect/NativeSelectInput';
import FilledInput from '../FilledInput';
import OutlinedInput from '../OutlinedInput';

export const styles = nativeSelectStyles;

const Select = React.forwardRef(function Select(props, ref) {
  const {
    autoWidth = false,
    children,
    classes,
    displayEmpty = false,
    IconComponent = ArrowDropDownIcon,
    id,
    input,
    inputProps,
    labelId,
    MenuProps,
    multiple = false,
    native = false,
    onClose,
    onOpen,
    open,
    renderValue,
    SelectDisplayProps,
    variant: variantProps = 'standard',
    labelWidth = 0,
    ...other
  } = props;

  const inputComponent = native ? NativeSelectInput : SelectInput;

  const muiFormControl = useFormControl();
  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['variant'],
  });

  const variant = fcs.variant || variantProps;

  const InputComponent =
    input ||
    {
      standard: <Input />,
      outlined: <OutlinedInput labelWidth={labelWidth} />,
      filled: <FilledInput />,
    }[variant];

  return React.cloneElement(InputComponent, {
    // Most of the logic is implemented in `SelectInput`.
    // The `Select` component is a simple API wrapper to expose something better to play with.
    inputComponent,
    select: true,
    inputProps: {
      children,
      IconComponent,
      variant,
      type: undefined, // We render a select. We can ignore the type provided by the `Input`.
      multiple,
      ...(native
        ? {}
        : {
            autoWidth,
            displayEmpty,
            labelId,
            MenuProps,
            onClose,
            onOpen,
            open,
            renderValue,
            SelectDisplayProps: { id, ...SelectDisplayProps },
          }),
      ...inputProps,
      classes: inputProps
        ? mergeClasses({
            baseClasses: classes,
            newClasses: inputProps.classes,
            Component: Select,
          })
        : classes,
      ...(input ? input.props.inputProps : {}),
    },
    ref,
    ...other,
  });
});

Select.propTypes = {
  /**
   * If true, the width of the popover will automatically be set according to the items inside the
   * menu, otherwise it will be at least the width of the select input.
   */
  autoWidth: PropTypes.bool,
  /**
   * The option elements to populate the select with.
   * Can be some `MenuItem` when `native` is false and `option` when `native` is true.
   *
   * ⚠️The `MenuItem` elements **must** be direct descendants when `native` is false.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The default element value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, a value is displayed even if no items are selected.
   *
   * In order to display a meaningful value, a function should be passed to the `renderValue` prop which returns the value to be displayed when no items are selected.
   * You can only use it when the `native` prop is `false` (default).
   */
  displayEmpty: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType,
  /**
   * @ignore
   */
  id: PropTypes.string,
  /**
   * An `Input` element; does not have to be a material-ui specific `Input`.
   */
  input: PropTypes.element,
  /**
   * [Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes) applied to the `input` element.
   * When `native` is `true`, the attributes are applied on the `select` element.
   */
  inputProps: PropTypes.object,
  /**
   * The idea of an element that acts as an additional label. The Select will
   * be labelled by the additional label and the selected value.
   */
  labelId: PropTypes.string,
  /**
   * The label width to be used on OutlinedInput.
   * This prop is required when the `variant` prop is `outlined`.
   */
  labelWidth: PropTypes.number,
  /**
   * Props applied to the [`Menu`](/api/menu/) element.
   */
  MenuProps: PropTypes.object,
  /**
   * If true, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * If `true`, the component will be using a native `select` element.
   */
  native: PropTypes.bool,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (any).
   * @param {object} [child] The react element that was selected when `native` is `false` (default).
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control `select` open state.
   * You can only use it when the `native` prop is `false` (default).
   */
  open: PropTypes.bool,
  /**
   * Render the selected value.
   * You can only use it when the `native` prop is `false` (default).
   *
   * @param {any} value The `value` provided to the component.
   * @returns {ReactNode}
   */
  renderValue: PropTypes.func,
  /**
   * Props applied to the clickable div element.
   */
  SelectDisplayProps: PropTypes.object,
  /**
   * The input value. Providing an empty string will select no options.
   * This prop is required when the `native` prop is `false` (default).
   * Set to an empty string `''` if you don't want any of the available options to be selected.
   *
   * If the value is an object it must have reference equality with the option in order to be selected.
   * If the value is not an object, the string representation must match with the string representation of the option in order to be selected.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

Select.muiName = 'Select';

export default withStyles(styles, { name: 'MuiSelect' })(Select);
import * as React from 'react';
import { StandardProps } from '..';
import { InputProps } from '../Input';
import { MenuProps } from '../Menu';
import { SelectInputProps } from './SelectInput';

export interface SelectProps
  extends StandardProps<InputProps, SelectClassKey, 'value' | 'onChange'>,
    Pick<SelectInputProps, 'onChange'> {
  autoWidth?: boolean;
  displayEmpty?: boolean;
  IconComponent?: React.ElementType;
  input?: React.ReactNode;
  labelId?: string;
  labelWidth?: number;
  MenuProps?: Partial<MenuProps>;
  multiple?: boolean;
  native?: boolean;
  onClose?: (event: React.ChangeEvent<{}>) => void;
  onOpen?: (event: React.ChangeEvent<{}>) => void;
  open?: boolean;
  renderValue?: (value: SelectProps['value']) => React.ReactNode;
  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
  value?: unknown;
  variant?: 'standard' | 'outlined' | 'filled';
}

export type SelectClassKey =
  | 'root'
  | 'select'
  | 'filled'
  | 'outlined'
  | 'selectMenu'
  | 'disabled'
  | 'icon'
  | 'iconOpen'
  | 'iconFilled'
  | 'iconOutlined';

declare const Select: React.ComponentType<SelectProps>;

export default Select;
package.json:9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
package.json:34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:39:    "test:umd": "node packages/material-ui/test/umd/run.js",
package.json:40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
package.json:41:    "test:watch": "yarn test:unit --watch",
package.json:42:    "typescript": "lerna run typescript --parallel"
package.json:136:    "typescript": "3.2.4",
package.json:137:    "typescript-to-proptypes": "^1.3.0",
packages/material-ui/package.json:32:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui/package.json:33:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"

~~~

**Result 2**

~~~
exit code 0, 0.6s
import React from 'react';
import PropTypes from 'prop-types';
import NativeSelectInput from './NativeSelectInput';
import withStyles from '../styles/withStyles';
import formControlState from '../FormControl/formControlState';
import useFormControl from '../FormControl/useFormControl';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
import Input from '../Input';

export const styles = theme => ({
  /* Styles applied to the select component `root` class. */
  root: {},
  /* Styles applied to the select component `select` class. */
  select: {
    '-moz-appearance': 'none', // Reset
    '-webkit-appearance': 'none', // Reset
    // When interacting quickly, the text can end up selected.
    // Native select can't be selected either.
    userSelect: 'none',
    borderRadius: 0, // Reset
    minWidth: 16, // So it doesn't collapse.
    cursor: 'pointer',
    '&:focus': {
      // Show that it's not an text input
      backgroundColor:
        theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.05)' : 'rgba(255, 255, 255, 0.05)',
      borderRadius: 0, // Reset Chrome style
    },
    // Remove IE 11 arrow
    '&::-ms-expand': {
      display: 'none',
    },
    '&$disabled': {
      cursor: 'default',
    },
    '&[multiple]': {
      height: 'auto',
    },
    '&:not([multiple]) option, &:not([multiple]) optgroup': {
      backgroundColor: theme.palette.background.paper,
    },
  },
  /* Styles applied to the select component if `variant="filled"`. */
  filled: {},
  /* Styles applied to the select component if `variant="outlined"`. */
  outlined: {
    borderRadius: theme.shape.borderRadius,
  },
  /* Styles applied to the select component `selectMenu` class. */
  selectMenu: {
    height: 'auto', // Reset
    textOverflow: 'ellipsis',
    whiteSpace: 'nowrap',
    overflow: 'hidden',
  },
  /* Pseudo-class applied to the select component `disabled` class. */
  disabled: {},
  /* Styles applied to the icon component. */
  icon: {
    // We use a position absolute over a flexbox in order to forward the pointer events
    // to the input.
    position: 'absolute',
    right: 0,
    top: 'calc(50% - 12px)', // Center vertically
    color: theme.palette.action.active,
    pointerEvents: 'none', // Don't block pointer events on the select under the icon.
  },
  /* Styles applied to the icon component if the popup is open. */
  iconOpen: {
    transform: 'rotate(180deg)',
  },
  /* Styles applied to the icon component if `variant="filled"`. */
  iconFilled: {
    right: 7,
  },
  /* Styles applied to the icon component if `variant="outlined"`. */
  iconOutlined: {
    right: 7,
  },
});

const defaultInput = <Input />;
/**
 * An alternative to `<Select native />` with a much smaller bundle size footprint.
 */
const NativeSelect = React.forwardRef(function NativeSelect(props, ref) {
  const {
    children,
    classes,
    IconComponent = ArrowDropDownIcon,
    input = defaultInput,
    inputProps,
    variant,
    ...other
  } = props;

  const muiFormControl = useFormControl();
  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['variant'],
  });

  return React.cloneElement(input, {
    // Most of the logic is implemented in `NativeSelectInput`.
    // The `Select` component is a simple API wrapper to expose something better to play with.
    inputComponent: NativeSelectInput,
    select: true,
    inputProps: {
      children,
      classes,
      IconComponent,
      variant: fcs.variant,
      type: undefined, // We render a select. We can ignore the type provided by the `Input`.
      ...inputProps,
      ...(input ? input.props.inputProps : {}),
    },
    ref,
    ...other,
  });
});

NativeSelect.propTypes = {
  /**
   * The option elements to populate the select with.
   * Can be some `<option>` elements.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType,
  /**
   * An `Input` element; does not have to be a material-ui specific `Input`.
   */
  input: PropTypes.element,
  /**
   * Attributes applied to the `select` element.
   */
  inputProps: PropTypes.object,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (string).
   */
  onChange: PropTypes.func,
  /**
   * The input value. The DOM API casts this to a string.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

NativeSelect.muiName = 'Select';

export default withStyles(styles, { name: 'MuiNativeSelect' })(NativeSelect);
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@material-ui/utils';
import capitalize from '../utils/capitalize';

/**
 * @ignore - internal component.
 */
const NativeSelectInput = React.forwardRef(function NativeSelectInput(props, ref) {
  const {
    classes,
    className,
    disabled,
    IconComponent,
    inputRef,
    variant = 'standard',
    ...other
  } = props;

  return (
    <React.Fragment>
      <select
        className={clsx(
          classes.root, // TODO v5: merge root and select
          classes.select,
          classes[variant],
          {
            [classes.disabled]: disabled,
          },
          className,
        )}
        disabled={disabled}
        ref={inputRef || ref}
        {...other}
      />
      {props.multiple ? null : (
        <IconComponent className={clsx(classes.icon, classes[`icon${capitalize(variant)}`])} />
      )}
    </React.Fragment>
  );
});

NativeSelectInput.propTypes = {
  /**
   * The option elements to populate the select with.
   * Can be some `<option>` elements.
   */
  childr
...[14359 characters omitted]...
if (itemIndex === -1) {
        newValue.push(child.props.value);
      } else {
        newValue.splice(itemIndex, 1);
      }
    } else {
      newValue = child.props.value;
    }

    if (!isControlled) {
      setValueState(newValue);
    }

    if (onChange) {
      event.persist();
      // Preact support, target is read only property on a native event.
      Object.defineProperty(event, 'target', { writable: true, value: { value: newValue, name } });
      onChange(event, child);
    }
  };

  const handleKeyDown = event => {
    if (!readOnly) {
      const validKeys = [
        ' ',
        'ArrowUp',
        'ArrowDown',
        // The native select doesn't respond to enter on MacOS, but it's recommended by
        // https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html
        'Enter',
      ];

      if (validKeys.indexOf(event.key) !== -1) {
        event.preventDefault();
        update(true, event);
      }
    }
  };

  const open = displayNode !== null && (isOpenControlled ? openProp : openState);

  const handleBlur = event => {
    // if open event.stopImmediatePropagation
    if (!open && onBlur) {
      event.persist();
      // Preact support, target is read only property on a native event.
      Object.defineProperty(event, 'target', { writable: true, value: { value, name } });
      onBlur(event);
    }
  };

  delete other['aria-invalid'];

  let display;
  let displaySingle;
  const displayMultiple = [];
  let computeDisplay = false;
  let foundMatch = false;

  // No need to display any value if the field is empty.
  if (isFilled({ value }) || displayEmpty) {
    if (renderValue) {
      display = renderValue(value);
    } else {
      computeDisplay = true;
    }
  }

  const items = React.Children.map(children, child => {
    if (!React.isValidElement(child)) {
      return null;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (child.type === React.Fragment) {
        console.error(
          [
            "Material-UI: the Select component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    let selected;

    if (multiple) {
      if (!Array.isArray(value)) {
        throw new Error(
          'Material-UI: the `value` prop must be an array ' +
            'when using the `Select` component with `multiple`.',
        );
      }

      selected = value.some(v => areEqualValues(v, child.props.value));
      if (selected && computeDisplay) {
        displayMultiple.push(child.props.children);
      }
    } else {
      selected = areEqualValues(value, child.props.value);
      if (selected && computeDisplay) {
        displaySingle = child.props.children;
      }
    }

    if (selected) {
      foundMatch = true;
    }

    return React.cloneElement(child, {
      'aria-selected': selected ? 'true' : undefined,
      onClick: handleItemClick(child),
      role: 'option',
      selected,
      value: undefined, // The value is most likely not a valid HTML attribute.
      'data-value': child.props.value, // Instead, we provide it as a data attribute.
    });
  });

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (!foundMatch && !multiple && value !== '') {
        const values = React.Children.toArray(children).map(child => child.props.value);
        console.warn(
          [
            `Material-UI: you have provided an out-of-range value \`${value}\` for the select ${
              name ? `(name="${name}") ` : ''
            }component.`,
            "Consider providing a value that matches one of the available options or ''.",
            `The available values are ${values
              .filter(x => x != null)
              .map(x => `\`${x}\``)
              .join(', ') || '""'}.`,
          ].join('\n'),
        );
      }
    }, [foundMatch, children, multiple, name, value]);
  }

  if (computeDisplay) {
    display = multiple ? displayMultiple.join(', ') : displaySingle;
  }

  // Avoid performing a layout computation in the render method.
  let menuMinWidth = menuMinWidthState;

  if (!autoWidth && isOpenControlled && displayNode) {
    menuMinWidth = displayNode.clientWidth;
  }

  let tabIndex;
  if (typeof tabIndexProp !== 'undefined') {
    tabIndex = tabIndexProp;
  } else {
    tabIndex = disabled ? null : 0;
  }

  const buttonId = SelectDisplayProps.id || (name ? `mui-component-select-${name}` : undefined);

  return (
    <React.Fragment>
      <div
        className={clsx(
          classes.root, // TODO v5: merge root and select
          classes.select,
          classes.selectMenu,
          classes[variant],
          {
            [classes.disabled]: disabled,
          },
          className,
        )}
        ref={setDisplayNode}
        data-mui-test="SelectDisplay"
        tabIndex={tabIndex}
        role="button"
        aria-expanded={open ? 'true' : undefined}
        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
        aria-haspopup="listbox"
        onKeyDown={handleKeyDown}
        onClick={disabled || readOnly ? null : handleClick}
        onBlur={handleBlur}
        onFocus={onFocus}
        {...SelectDisplayProps}
        // The id is required for proper a11y
        id={buttonId}
      >
        {/* So the vertical align positioning algorithm kicks in. */}
        {isEmpty(display) ? (
          // eslint-disable-next-line react/no-danger
          <span dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
        ) : (
          display
        )}
      </div>
      <input
        value={Array.isArray(value) ? value.join(',') : value}
        name={name}
        ref={inputRef}
        type="hidden"
        autoFocus={autoFocus}
        {...other}
      />
      <IconComponent
        className={clsx(classes.icon, classes[`icon${capitalize(variant)}`], {
          [classes.iconOpen]: open,
        })}
      />
      <Menu
        id={`menu-${name || ''}`}
        anchorEl={displayNode}
        open={open}
        onClose={handleClose}
        {...MenuProps}
        MenuListProps={{
          'aria-labelledby': labelId,
          role: 'listbox',
          disableListWrap: true,
          ...MenuProps.MenuListProps,
        }}
        PaperProps={{
          ...MenuProps.PaperProps,
          style: {
            minWidth: menuMinWidth,
            ...(MenuProps.PaperProps != null ? MenuProps.PaperProps.style : null),
          },
        }}
      >
        {items}
      </Menu>
    </React.Fragment>
  );
});

SelectInput.propTypes = {
  /**
   * @ignore
   */
  autoFocus: PropTypes.bool,
  /**
   * If true, the width of the popover will automatically be set according to the items inside the
   * menu, otherwise it will be at least the width of the select input.
   */
  autoWidth: PropTypes.bool,
  /**
   * The option elements to populate the select with.
   * Can be some `<MenuItem>` elements.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the select element.
   */
  className: PropTypes.string,
  /**
   * The default element value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the select will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the selected item is displayed even if its value is empty.
   */
  displayEmpty: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType.isRequired,
  /**
   * Imperative handle implementing `{ value: T, node: HTMLElement, focus(): void }`
   * Equivalent to `ref`
   */
  inputRef: refType,
  /**
   * The idea of an element that acts as an additional label. The Select will
   * be labelled by the additional label and the selected value.
   */
  labelId: PropTypes.string,
  /**
   * Props applied to the [`Menu`](/api/menu/) element.
   */
  MenuProps: PropTypes.object,
  /**
   * If true, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * Name attribute of the `select` or hidden `input` element.
   */
  name: PropTypes.string,
  /**
   * @ignore
   */
  onBlur: PropTypes.func,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (any).
   * @param {object} [child] The react element that was selected.
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control `select` open state.
   */
  open: PropTypes.bool,
  /**
   * @ignore
   */
  readOnly: PropTypes.bool,
  /**
   * Render the selected value.
   *
   * @param {any} value The `value` provided to the component.
   * @returns {ReactNode}
   */
  renderValue: PropTypes.func,
  /**
   * @ignore
   */
  required: PropTypes.bool,
  /**
   * Props applied to the clickable div element.
   */
  SelectDisplayProps: PropTypes.object,
  /**
   * @ignore
   */
  tabIndex: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
  /**
   * @ignore
   */
  type: PropTypes.any,
  /**
   * The input value.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

export default SelectInput;

~~~

#### 3. bash

~~~
cd /testbed && cat packages/material-ui/src/Select/Select.test.js | sed -n 1,80p; grep -n "describe(\|it(" packages/material-ui/src/Select/Select.test.js; grep -n -B3 -A25 "native\|labelId\| id" packages/material-ui/src/Select/Select.test.js | tail -230; cat packages/material-ui/src/NativeSelect/NativeSelect.test.js packages/material-ui/src/TextField/TextField.test.js; git log --oneline -8 -- packages/material-ui/src/Select/Select.js; git log --oneline -S"SelectDisplayProps" -- packages/material-ui/src/Select/Select.js
~~~

**Result 3**

~~~
exit code 0, 1.3s
import React from 'react';
import { expect } from 'chai';
import { getClasses, createMount } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { act, createClientRender, fireEvent } from 'test/utils/createClientRender';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import MenuItem from '../MenuItem';
import Input from '../Input';
import Select from './Select';
import { spy, stub, useFakeTimers } from 'sinon';

describe('<Select />', () => {
  let classes;
  let mount;
  const render = createClientRender({ strict: false });

  before(() => {
    classes = getClasses(<Select />);
    // StrictModeViolation: uses Menu
    mount = createMount({ strict: false });
  });

  describeConformance(<Select value="" />, () => ({
    classes,
    inheritComponent: Input,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp', 'rootClass'],
    after: () => mount.cleanUp(),
  }));

  describe('prop: inputProps', () => {
    it('should be able to provide a custom classes property', () => {
      const { container } = render(
        <Select
          inputProps={{
            classes: { root: 'root' },
          }}
          value=""
        />,
      );

      expect(container.querySelector(`.${classes.root}`)).to.have.class('root');
    });
  });

  it('should be able to mount the component', () => {
    const { container } = render(
      <Select value={10}>
        <MenuItem value="">
          <em>None</em>
        </MenuItem>
        <MenuItem value={10}>Ten</MenuItem>
        <MenuItem value={20}>Twenty</MenuItem>
        <MenuItem value={30}>Thirty</MenuItem>
      </Select>,
    );

    expect(container.querySelector('input')).to.have.property('value', '10');
  });

  specify('the trigger is in tab order', () => {
    const { getByRole } = render(
      <Select value="">
        <MenuItem value="">None</MenuItem>
      </Select>,
    );

    expect(getByRole('button')).to.have.property('tabIndex', 0);
  });

  it('should accept null child', () => {
    render(
      <Select open value={10}>
        {null}
        <MenuItem value={10}>Ten</MenuItem>
      </Select>,
    );
  });

12:describe('<Select />', () => {
32:  describe('prop: inputProps', () => {
33:    it('should be able to provide a custom classes property', () => {
47:  it('should be able to mount the component', () => {
72:  it('should accept null child', () => {
81:  it('should have an input with [type="hidden"] by default', () => {
91:  it('should ignore onBlur when the menu opens', () => {
131:  it('options should have a data-value attribute', () => {
146:    it(`should open menu when pressed ${key} key on select`, () => {
160:  it('should pass "name" as part of the event.target for onBlur', () => {
176:  it('should call onClose when the backdrop is clicked', () => {
196:  it('should focus list if no selection', () => {
207:  describe('prop: onChange', () => {
218:    it('should get selected element from arguments', () => {
236:  describe('prop: value', () => {
237:    it('should select the option based on the number value', () => {
253:    it('should select the option based on the string value', () => {
269:    it('should select only the option that matches the object', () => {
285:    it('should be able to use an object', () => {
301:    describe('warnings', () => {
314:      it('warns when the value is not present in any option', () => {
329:  describe('SVG icon', () => {
330:    it('should not present an SVG icon when native and multiple are specified', () => {
341:    it('should present an SVG icon', () => {
353:  describe('accessibility', () => {
354:    it('sets aria-expanded="true" when the listbox is displayed', () => {
368:    it('indicates that activating the button displays a listbox', () => {
374:    it('renders an element with listbox behavior', () => {
388:    it('identifies each selectable element containing an option', () => {
401:    it('indicates the selected option', () => {
412:    it('it will fallback to its content for the accessible name when it has no name', () => {
418:    it('is labelled by itself when it has a name', () => {
427:    it('is labelled by itself when it has an id which is preferred over name', () => {
449:    it('can be labelled by an additional element if its id is provided in `labelId`', () => {
481:  describe('prop: readOnly', () => {
482:    it('should not trigger any event with readOnly', () => {
498:  describe('prop: MenuProps', () => {
509:    it('should apply additional props to the Menu component', () => {
531:    it('should be able to override PaperProps minWidth', () => {
546:  describe('prop: SelectDisplayProps', () => {
547:    it('should apply additional props to trigger element', () => {
558:  describe('prop: displayEmpty', () => {
559:    it('should display the selected item even if its value is empty', () => {
572:  describe('prop: renderValue', () => {
573:    it('should use the prop to render the value', () => {
586:  describe('prop: open (controlled)', () => {
597:    it('should allow to control closing by passing onClose props', () => {
637:    it('should be open when initially true', () => {
648:  describe('prop: autoWidth', () => {
649:    it('should take the trigger width into account by default', () => {
665:    it('should not take the triger width into account when autoWidth is true', () => {
682:  describe('prop: multiple', () => {
683:    it('should serialize multiple select value', () => {
699:    it('selects value based on their stringified equality when theyre not objects', () => {
714:    it('selects values based on strict equlity if theyre objects', () => {
732:    describe('errors', () => {
741:      it('should throw if non array', function test() {
763:    describe('prop: onChange', () => {
764:      it('should call onChange when clicking an item', () => {
815:  describe('prop: autoFocus', () => {
816:    it('should focus select after Select
...[5768 characters omitted]...
490-      getByRole('button').focus();
491-
492-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
493-
494-      expect(queryByRole('listbox')).not.to.be.ok;
495-    });
496-  });
497-
498-  describe('prop: MenuProps', () => {
--
712-    });
713-
714-    it('selects values based on strict equlity if theyre objects', () => {
715:      const obj1 = { id: 1 };
716:      const obj2 = { id: 2 };
717:      const obj3 = { id: 3 };
718-      const { getAllByRole } = render(
719-        <Select multiple open value={[obj1, obj3]}>
720-          <MenuItem value={obj1}>ID: 1</MenuItem>
721-          <MenuItem value={obj2}>ID: 2</MenuItem>
722-          <MenuItem value={obj3}>ID: 3</MenuItem>
723-        </Select>,
724-      );
725-      const options = getAllByRole('option');
726-
727-      expect(options[0]).to.have.attribute('aria-selected', 'true');
728-      expect(options[1]).not.to.have.attribute('aria-selected', 'true');
729-      expect(options[2]).to.have.attribute('aria-selected', 'true');
730-    });
731-
732-    describe('errors', () => {
733-      beforeEach(() => {
734-        consoleErrorMock.spy();
735-      });
736-
737-      afterEach(() => {
738-        consoleErrorMock.reset();
739-      });
740-
741-      it('should throw if non array', function test() {
742-        if (!/jsdom/.test(window.navigator.userAgent)) {
--
855-  });
856-
857-  describe('prop: name', () => {
858:    it('should have no id when name is not provided', () => {
859-      const { getByRole } = render(<Select value="" />);
860-
861-      expect(getByRole('button')).not.to.have.attribute('id');
862-    });
863-
864:    it('should have select-`name` id when name is provided', () => {
865-      const { getByRole } = render(<Select name="foo" value="" />);
866-
867-      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');
868-    });
869-  });
870-});
import React from 'react';
import { assert } from 'chai';
import { getClasses, createMount } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import Input from '../Input';
import NativeSelect from './NativeSelect';

describe('<NativeSelect />', () => {
  let classes;
  let mount;
  const defaultProps = {
    input: <Input />,
    children: [
      <option key="1" value="1">
        1
      </option>,
      <option key="2" value="2">
        2
      </option>,
    ],
  };

  before(() => {
    classes = getClasses(<NativeSelect {...defaultProps} />);
    mount = createMount({ strict: true });
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<NativeSelect {...defaultProps} />, () => ({
    classes,
    inheritComponent: Input,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp', 'rootClass'],
  }));

  it('should provide the classes to the input component', () => {
    const wrapper = mount(<NativeSelect {...defaultProps} />);
    assert.deepEqual(wrapper.find(Input).props().inputProps.classes, classes);
  });

  it('should be able to mount the component', () => {
    const wrapper = mount(
      <NativeSelect {...defaultProps} value={10}>
        <option value="" />
        <option value={10}>Ten</option>
        <option value={20}>Twenty</option>
        <option value={30}>Thirty</option>
      </NativeSelect>,
    );
    assert.strictEqual(wrapper.find('select').props().value, 10);
  });
});
import React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import { createClientRender } from 'test/utils/createClientRender';
import FormControl from '../FormControl';
import Input from '../Input';
import OutlinedInput from '../OutlinedInput';
import TextField from './TextField';
import MenuItem from '../MenuItem';

describe('<TextField />', () => {
  let classes;
  let mount;
  const render = createClientRender({ strict: true });

  before(() => {
    classes = getClasses(<TextField />);
    mount = createMount({ strict: true });
  });

  describeConformance(<TextField />, () => ({
    classes,
    inheritComponent: FormControl,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
    after: () => mount.cleanUp(),
  }));

  describe('structure', () => {
    it('should have an input as the only child', () => {
      const { getAllByRole } = render(<TextField />);

      expect(getAllByRole('textbox')).to.have.lengthOf(1);
    });

    it('should forward the multiline prop to Input', () => {
      const wrapper = mount(<TextField multiline />);

      expect(wrapper.find(Input).props()).to.have.property('multiline', true);
    });

    it('should forward the fullWidth prop to Input', () => {
      const wrapper = mount(<TextField fullWidth />);

      expect(wrapper.find(Input).props()).to.have.property('fullWidth', true);
    });
  });

  describe('with a label', () => {
    it('label the input', () => {
      const { getByLabelText } = render(<TextField id="labelled" label="Foo bar" />);

      expect(getByLabelText('Foo bar')).to.be.ok;
    });

    it('should apply the className to the label', () => {
      const { container } = render(
        <TextField id="labelled" label="Foo bar" InputLabelProps={{ className: 'foo' }} />,
      );

      expect(container.querySelector('label')).to.have.class('foo');
    });
  });

  describe('with a helper text', () => {
    it('should apply the className to the FormHelperText', () => {
      const { getDescriptionOf, getByRole } = render(
        <TextField
          id="aria-test"
          helperText="Foo bar"
          FormHelperTextProps={{ className: 'foo' }}
        />,
      );

      expect(getDescriptionOf(getByRole('textbox'))).to.have.class('foo');
    });

    it('should add accessibility labels to the input', () => {
      const { getDescriptionOf, getByRole } = render(
        <TextField
          id="aria-test"
          helperText="Foo bar"
          FormHelperTextProps={{ className: 'foo' }}
        />,
      );

      expect(getDescriptionOf(getByRole('textbox'))).to.have.text('Foo bar');
    });
  });

  describe('with an outline', () => {
    it('should set outline props', () => {
      const wrapper = mount(<TextField variant="outlined" />);

      expect(wrapper.find(OutlinedInput).props()).to.have.property('labelWidth', 0);
    });

    it('should set shrink prop on outline from label', () => {
      const wrapper = mount(
        <TextField variant="outlined" InputLabelProps={{ shrink: true }} classes={{}} />,
      );

      expect(wrapper.find(OutlinedInput).props()).to.have.property('notched', true);
    });
  });

  describe('prop: InputProps', () => {
    it('should apply additional props to the Input component', () => {
      const { getByTestId } = render(
        <TextField InputProps={{ 'data-testid': 'InputComponent' }} />,
      );

      expect(getByTestId('InputComponent')).to.be.ok;
    });
  });

  describe('prop: select', () => {
    it('can render a <select /> when `native`', () => {
      const currencies = [{ value: 'USD', label: '$' }, { value: 'BTC', label: '฿' }];

      const { container } = render(
        <TextField select SelectProps={{ native: true }}>
          {currencies.map(option => (
            <option key={option.value} value={option.value}>
              {option.label}
            </option>
          ))}
        </TextField>,
      );

      const select = container.querySelector('select');
      expect(select).to.be.ok;
      expect(select.options).to.have.lengthOf(2);
    });

    it('associates the label with the <select /> when `native={true}` and `id`', () => {
      const { getByLabelText } = render(
        <TextField
          label="Currency:"
          id="labelled-select"
          select
          SelectProps={{ native: true }}
          value="$"
        >
          <option value="dollar">$</option>
        </TextField>,
      );

      expect(getByLabelText('Currency:')).to.have.property('value', 'dollar');
    });

    it('renders a combobox with the appropriate accessible name', () => {
      const { getByRole } = render(
        <TextField select id="my-select" label="Release: " value="stable">
          <MenuItem value="alpha">Alpha</MenuItem>
          <MenuItem value="beta">Beta</MenuItem>
          <MenuItem value="stable">Stable</MenuItem>
        </TextField>,
      );

      const label = getByRole('button')
        .getAttribute('aria-labelledby')
        .split(' ')
        .map(idref => document.getElementById(idref))
        .reduce((partial, element) => `${partial} ${element.textContent}`, '');
      // this whitespace is ok since actual AT will only use so called "flat strings"
      // https://w3c.github.io/accname/#mapping_additional_nd_te
      expect(label).to.equal(' Release:  Stable');
    });

    it('creates an input[hidden] that has no accessible properties', () => {
      const { container } = render(
        <TextField select id="my-select" label="Release: " value="stable">
          <MenuItem value="stable">Stable</MenuItem>
        </TextField>,
      );

      const input = container.querySelector('input[type="hidden"]');
      expect(input).not.to.have.attribute('id');
      expect(input).not.to.have.attribute('aria-describedby');
    });
  });
});
75c06bcda [Autocomplete] Introduce new component (#17037)
fdafbc588 [Select] Add labelId to implement proper labelling (#17892)
0a6d9a5a9 [Select] Document how values are compared (#17912)
49128baf0 [Select] Warn for unmatched value (#17691)
fdc7de2d5 [Select] Changes the default input based on variant prop (#17304)
2df26ad7b [RadioGroup] Make value accept any (#17132)
57f559b56 [core] Batch changes (#16691)
83521f748 [docs] Batch changes (#16621)
fdafbc588 [Select] Add labelId to implement proper labelling (#17892)
3e4854b39 [core] Move to the packages structure (#11033)

~~~

#### 4. bash

~~~
cd /testbed && sed -n 60,215p packages/material-ui/src/TextField/TextField.js; echo =======; grep -n "\bid\b\|inputProps" packages/material-ui/src/InputBase/InputBase.js; sed -n '/let InputComponent = inputComponent/,/^});/p' packages/material-ui/src/InputBase/InputBase.js; grep -n -A40 "Select" packages/material-ui/src/TablePagination/TablePagination.js | sed -n 1,90p
~~~

**Result 4**

~~~
exit code 0, 0.6s
    autoComplete,
    autoFocus = false,
    children,
    classes,
    className,
    color = 'primary',
    defaultValue,
    disabled = false,
    error = false,
    FormHelperTextProps,
    fullWidth = false,
    helperText,
    hiddenLabel,
    id,
    InputLabelProps,
    inputProps,
    InputProps,
    inputRef,
    label,
    multiline = false,
    name,
    onBlur,
    onChange,
    onFocus,
    placeholder,
    required = false,
    rows,
    rowsMax,
    select = false,
    SelectProps,
    type,
    value,
    variant = 'standard',
    ...other
  } = props;

  const [labelWidth, setLabelWidth] = React.useState(0);
  const labelRef = React.useRef(null);
  React.useEffect(() => {
    if (variant === 'outlined') {
      // #StrictMode ready
      const labelNode = ReactDOM.findDOMNode(labelRef.current);
      setLabelWidth(labelNode != null ? labelNode.offsetWidth : 0);
    }
  }, [variant, required, label]);

  if (process.env.NODE_ENV !== 'production') {
    if (select && !children) {
      console.error(
        'Material-UI: `children` must be passed when using the `TextField` component with `select`.',
      );
    }
  }

  const InputMore = {};

  if (variant === 'outlined') {
    if (InputLabelProps && typeof InputLabelProps.shrink !== 'undefined') {
      InputMore.notched = InputLabelProps.shrink;
    }

    InputMore.labelWidth = labelWidth;
  }
  if (select) {
    // unset defaults from textbox inputs
    if (!SelectProps || !SelectProps.native) {
      InputMore.id = undefined;
    }
    InputMore['aria-describedby'] = undefined;
  }

  const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
  const inputLabelId = label && id ? `${id}-label` : undefined;
  const InputComponent = variantComponent[variant];
  const InputElement = (
    <InputComponent
      aria-describedby={helperTextId}
      autoComplete={autoComplete}
      autoFocus={autoFocus}
      defaultValue={defaultValue}
      fullWidth={fullWidth}
      multiline={multiline}
      name={name}
      rows={rows}
      rowsMax={rowsMax}
      type={type}
      value={value}
      id={id}
      inputRef={inputRef}
      onBlur={onBlur}
      onChange={onChange}
      onFocus={onFocus}
      placeholder={placeholder}
      inputProps={inputProps}
      {...InputMore}
      {...InputProps}
    />
  );

  return (
    <FormControl
      className={clsx(classes.root, className)}
      disabled={disabled}
      error={error}
      fullWidth={fullWidth}
      hiddenLabel={hiddenLabel}
      ref={ref}
      required={required}
      color={color}
      variant={variant}
      {...other}
    >
      {label && (
        <InputLabel htmlFor={id} ref={labelRef} id={inputLabelId} {...InputLabelProps}>
          {label}
        </InputLabel>
      )}
      {select ? (
        <Select
          aria-describedby={helperTextId}
          id={id}
          labelId={inputLabelId}
          value={value}
          input={InputElement}
          {...SelectProps}
        >
          {children}
        </Select>
      ) : (
        InputElement
      )}
      {helperText && (
        <FormHelperText id={helperTextId} {...FormHelperTextProps}>
          {helperText}
        </FormHelperText>
      )}
    </FormControl>
  );
});

TextField.propTypes = {
  /**
   * This prop helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it [following the specification](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill).
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the `input` element will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
 =======
181:    id,
183:    inputProps: inputPropsProp = {},
206:  const value = inputPropsProp.value != null ? inputPropsProp.value : valueProp;
223:  const handleInputPropsRefProp = useForkRef(inputPropsProp.ref, handleInputRefWarning);
292:    if (inputPropsProp.onFocus) {
293:      inputPropsProp.onFocus(event);
307:    if (inputPropsProp.onBlur) {
308:      inputPropsProp.onBlur(event);
334:    if (inputPropsProp.onChange) {
335:      inputPropsProp.onChange(event, ...args);
361:  let inputProps = {
362:    ...inputPropsProp,
367:    inputProps = {
372:      ...inputProps,
379:      inputProps = {
382:        ...inputProps,
387:    inputProps = {
389:      ...inputProps,
437:          id={id}
447:          {...inputProps}
460:            inputPropsProp.className,
528:   * The id of the `input` element.
530:  id: PropTypes.string,
539:  inputProps: PropTypes.object,
  let InputComponent = inputComponent;
  let inputProps = {
    ...inputPropsProp,
    ref: handleInputRef,
  };

  if (typeof InputComponent !== 'string') {
    inputProps = {
      // Rename ref to inputRef as we don't know the
      // provided `inputComponent` structure.
      inputRef: handleInputRef,
      type,
      ...inputProps,
      ref: null,
    };
  } else if (multiline) {
    if (rows && !rowsMax) {
      InputComponent = 'textarea';
    } else {
      inputProps = {
        rows,
        rowsMax,
        ...inputProps,
      };
      InputComponent = TextareaAutosize;
    }
  } else {
    inputProps = {
      type,
      ...inputProps,
    };
  }

  const handleAutoFill = event => {
    // Provide a fake value as Chrome might not let you access it for security reasons.
    checkDirty(
      event.animationName.indexOf('auto-fill-cancel') !== -1 ? inputRef.current : { value: 'x' },
    );
  };

  React.useEffect(() => {
    if (muiFormControl) {
      muiFormControl.setAdornedStart(Boolean(startAdornment));
    }
  }, [muiFormControl, startAdornment]);

  return (
    <div
      className={clsx(
        classes.root,
        classes[`color${capitalize(fcs.color || 'primary')}`],
        {
          [classes.disabled]: fcs.disabled,
          [classes.error]: fcs.error,
          [classes.fullWidth]: fullWidth,
          [classes.focused]: fcs.focused,
          [classes.formControl]: muiFormControl,
          [classes.marginDense]: fcs.margin === 'dense',
          [classes.multiline]: multiline,
          [classes.adornedStart]: startAdornment,
          [classes.adornedEnd]: endAdornment,
        },
        className,
      )}
      onClick={handleClick}
      ref={ref}
      {...other}
    >
      {startAdornment}
      <FormControlContext.Provider value={null}>
        <InputComponent
          aria-invalid={fcs.error}
          aria-describedby={ariaDescribedby}
          autoComplete={autoComplete}
          autoFocus={autoFocus}
          defaultValue={defaultValue}
          disabled={fcs.disabled}
          id={id}
          onAnimationStart={handleAutoFill}
          name={name}
          placeholder={placeholder}
          readOnly={readOnly}
          required={fcs.required}
          rows={rows}
          value={value}
          onKeyDown={onKeyDown}
          onKeyUp={onKeyUp}
          {...inputProps}
          className={clsx(
            classes.input,
            {
              [classes.disabled]: fcs.disabled,
              [classes.inputTypeSearch]: type === 'search',
              [classes.inputMultiline]: multiline,
              [classes.inputSelect]: select,
              [classes.inputMarginDense]: fcs.margin === 'dense',
              [classes.inputHiddenLabel]: fcs.hiddenLabel,
              [classes.inputAdornedStart]: startAdornment,
              [classes.inputAdornedEnd]: endAdornment,
            },
            inputPropsProp.className,
          )}
          onBlur={handleBlur}
          onChange={handleChange}
          onFocus={handleFocus}
        />
      </FormControlContext.Provider>
      {endAdornment}
      {renderSuffix
        ? renderSuffix({
            ...fcs,
            startAdornment,
          })
        : null}
    </div>
  );
});
8:import Select from '../Select';
9-import TableCell from '../TableCell';
10-import Toolbar from '../Toolbar';
11-import Typography from '../Typography';
12-import TablePaginationActions from './TablePaginationActions';
13-
14-export const styles = theme => ({
15-  /* Styles applied to the root element. */
16-  root: {
17-    color: theme.palette.text.primary,
18-    fontSize: theme.typography.pxToRem(14),
19-    // Increase the specificity to override TableCell.
20-    '&:last-child': {
21-      padding: 0,
22-    },
23-  },
24-  /* Styles applied to the Toolbar component. */
25-  toolbar: {
26-    minHeight: 52,
27-    paddingRight: 2,
28-  },
29-  /* Styles applied to the spacer element. */
30-  spacer: {
31-    flex: '1 1 100%',
32-  },
33-  /* Styles applied to the caption Typography components if `variant="caption"`. */
34-  caption: {
35-    flexShrink: 0,
36-  },
37:  /* Styles applied to the Select component root element. */
38-  selectRoot: {
39-    // `.selectRoot` should be merged with `.input` in v5.
40-    marginRight: 32,
41-    marginLeft: 8,
42-  },
43:  /* Styles applied to the Select component `select` class. */
44-  select: {
45-    paddingLeft: 8,
46-    paddingRight: 24,
47-    textAlign: 'right',
48-    textAlignLast: 'right', // Align <select> on Chrome.
49-  },
50:  /* Styles applied to the Select component `icon` class. */
51-  selectIcon: {
52-    top: 1,
53-  },
54-  /* Styles applied to the `InputBase` component. */
55-  input: {
56-    color: 'inherit',
57-    fontSize: 'inherit',
58-    flexShrink: 0,
59-  },
60-  /* Styles applied to the MenuItem component. */
61-  menuItem: {},
62-  /* Styles applied to the internal `TablePaginationActions` component. */
63-  actions: {
64-    flexShrink: 0,
65-    marginLeft: 20,
66-  },
67-});
68-
69-const defaultLabelDisplayedRows = ({ from, to, count }) =>
70-  `${from}-${to === -1 ? count : to} of ${count}`;
71-const defaultRowsPerPageOptions = [10, 25, 50, 100];
72-
73-/**
74- * A `TableCell` based component for placing inside `TableFooter` for pagination.
75- */
76-const TablePagination = React.forwardRef(function TablePagination(props, ref) {
77-  const {
78-    ActionsComponent = TablePaginationActions,
79-    backIconButtonProps,
80-    classes,
81-    className,
82-    colSpan: colSpanProp,
83-    component: Component = TableCell,
84-    count,
85-    labelDisplayedRows = defaultLabelDisplayedRows,
86-    labelRowsPerPage = 'Rows per page:',
87-    nextIconButtonProps,
88-    onChangePage,
89-    onChangeRowsPerPage,
90-    page,
--
93:    SelectProps = {},
94-    ...other
95-  } = props;
96-
97-  let colSpan;
98-

~~~

#### 5. bash

~~~
cd /testbed && sed -n 325,352p packages/material-ui/src/Select/Select.test.js; sed -n 425,480p packages/material-ui/src/Select/Select.test.js; sed -n 812,870p packages/material-ui/src/Select/Select.test.js; git show fdafbc588 --stat; git show fdafbc588 -- packages/material-ui/src/Select/Select.js packages/material-ui/src/TextField/TextField.js packages/material-ui/src/Select/SelectInput.js; grep -rn "native" docs/src/pages/components/selects/*.js docs/src/pages/components/text-fields/*.js | head -40
~~~

**Result 5**

~~~
exit code 0, 0.9s
      });
    });
  });

  describe('SVG icon', () => {
    it('should not present an SVG icon when native and multiple are specified', () => {
      const { container } = render(
        <Select native multiple value={[0, 1]}>
          <option value={0}>Zero</option>
          <option value={1}>One</option>
          <option value={2}>Two</option>
        </Select>,
      );
      expect(container.querySelector('svg')).to.be.null;
    });

    it('should present an SVG icon', () => {
      const { container } = render(
        <Select native value={1}>
          <option value={0}>Zero</option>
          <option value={1}>One</option>
          <option value={2}>Two</option>
        </Select>,
      );
      expect(container.querySelector('svg')).to.be.visible;
    });
  });

    });

    it('is labelled by itself when it has an id which is preferred over name', () => {
      const { getAllByRole } = render(
        <React.Fragment>
          <span id="select-1-label">Chose first option:</span>
          <Select id="select-1" labelId="select-1-label" name="select" value="" />
          <span id="select-2-label">Chose second option:</span>
          <Select id="select-2" labelId="select-2-label" name="select" value="" />
        </React.Fragment>,
      );

      const triggers = getAllByRole('button');

      expect(triggers[0]).to.have.attribute(
        'aria-labelledby',
        `select-1-label ${triggers[0].getAttribute('id')}`,
      );
      expect(triggers[1]).to.have.attribute(
        'aria-labelledby',
        `select-2-label ${triggers[1].getAttribute('id')}`,
      );
    });

    it('can be labelled by an additional element if its id is provided in `labelId`', () => {
      const { getByRole } = render(
        <React.Fragment>
          <span id="select-label">Choose one:</span>
          <Select labelId="select-label" name="select" value="" />
        </React.Fragment>,
      );

      expect(getByRole('button')).to.have.attribute(
        'aria-labelledby',
        `select-label ${getByRole('button').getAttribute('id')}`,
      );
    });

    specify('the list of options is not labelled by default', () => {
      const { getByRole } = render(<Select open value="" />);

      expect(getByRole('listbox')).not.to.have.attribute('aria-labelledby');
    });

    specify('the list of options can be labelled by providing `labelId`', () => {
      const { getByRole } = render(
        <React.Fragment>
          <span id="select-label">Choose one:</span>
          <Select labelId="select-label" open value="" />
        </React.Fragment>,
      );

      expect(getByRole('listbox')).to.have.attribute('aria-labelledby', 'select-label');
    });
  });

    });
  });

  describe('prop: autoFocus', () => {
    it('should focus select after Select did mount', () => {
      const { getByRole } = render(<Select value="" autoFocus />);

      expect(getByRole('button')).to.be.focused;
    });
  });

  it('should be able to return the input node via a ref object', () => {
    const ref = React.createRef();
    const { setProps } = render(<Select inputProps={{ ref }} value="" />);

    expect(ref.current.node).to.have.property('tagName', 'INPUT');

    setProps({
      value: '',
    });
    expect(ref.current.node).to.have.property('tagName', 'INPUT');
  });

  describe('prop: inputRef', () => {
    it('should be able to return the input node via a ref object', () => {
      const ref = React.createRef();
      render(<Select inputRef={ref} value="" />);

      expect(ref.current.node).to.have.property('tagName', 'INPUT');
    });

    // TODO: This might be confusing a prop called input!Ref can imperatively
    // focus a button. This implies <input type="button" /> is still used.
    it('should be able focus the trigger imperatively', () => {
      const ref = React.createRef();
      const { getByRole } = render(<Select inputRef={ref} value="" />);

      act(() => {
        ref.current.focus();
      });

      expect(getByRole('button')).to.be.focused;
    });
  });

  describe('prop: name', () => {
    it('should have no id when name is not provided', () => {
      const { getByRole } = render(<Select value="" />);

      expect(getByRole('button')).not.to.have.attribute('id');
    });

    it('should have select-`name` id when name is provided', () => {
      const { getByRole } = render(<Select name="foo" value="" />);

      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');
    });
  });
});
commit fdafbc588a53723f17d7985bf1ee31c7d0392c43
Author: [author removed]
Date:   Thu Oct 24 12:55:52 2019 +0200

    [Select] Add labelId to implement proper labelling (#17892)

 docs/pages/api/select.md                           |   1 +
 .../components/selects/ControlledOpenSelect.js     |   8 +-
 .../components/selects/ControlledOpenSelect.tsx    |   8 +-
 .../pages/components/selects/CustomizedSelects.js  |  15 ++-
 .../pages/components/selects/CustomizedSelects.tsx |  15 ++-
 docs/src/pages/components/selects/DialogSelect.js  |  34 ++---
 docs/src/pages/components/selects/DialogSelect.tsx |  36 +++--
 .../src/pages/components/selects/MultipleSelect.js |  18 ++-
 .../pages/components/selects/MultipleSelect.tsx    |  18 ++-
 docs/src/pages/components/selects/SimpleSelect.js  | 147 ++++++++------------
 docs/src/pages/components/selects/SimpleSelect.tsx | 149 ++++++++-------------
 docs/src/pages/components/selects/selects.md       |  23 ++++
 packages/material-ui/src/Select/Select.d.ts        |   1 +
 packages/material-ui/src/Select/Select.js          |  14 +-
 packages/material-ui/src/Select/Select.test.js     |  70 +++++++++-
 packages/material-ui/src/Select/SelectInput.js     |  17 ++-
 packages/material-ui/src/TextField/TextField.js    |  17 ++-
 .../material-ui/src/TextField/TextField.test.js    |  32 +++++
 18 files changed, 358 insertions(+), 265 deletions(-)
commit fdafbc588a53723f17d7985bf1ee31c7d0392c43
Author: [author removed]
Date:   Thu Oct 24 12:55:52 2019 +0200

    [Select] Add labelId to implement proper labelling (#17892)

diff --git a/packages/material-ui/src/Select/Select.js b/packages/material-ui/src/Select/Select.js
index 14d8cadb3..1300862d6 100644
--- a/packages/material-ui/src/Select/Select.js
+++ b/packages/material-ui/src/Select/Select.js
@@ -21,8 +21,10 @@ const Select = React.forwardRef(function Select(props, ref) {
     classes,
     displayEmpty = false,
     IconComponent = ArrowDropDownIcon,
+    id,
     input,
     inputProps,
+    labelId,
     MenuProps,
     multiple = false,
     native = false,
@@ -71,12 +73,13 @@ const Select = React.forwardRef(function Select(props, ref) {
         : {
             autoWidth,
             displayEmpty,
+            labelId,
             MenuProps,
             onClose,
             onOpen,
             open,
             renderValue,
-            SelectDisplayProps,
+            SelectDisplayProps: { id, ...SelectDisplayProps },
           }),
       ...inputProps,
       classes: inputProps
@@ -122,6 +125,10 @@ Select.propTypes = {
    * The icon that displays the arrow.
    */
   IconComponent: PropTypes.elementType,
+  /**
+   * @ignore
+   */
+  id: PropTypes.string,
   /**
    * An `Input` element; does not have to be a material-ui specific `Input`.
    */
@@ -131,6 +138,11 @@ Select.propTypes = {
    * When `native` is `true`, the attributes are applied on the `select` element.
    */
   inputProps: PropTypes.object,
+  /**
+   * The idea of an element that acts as an additional label. The Select will
+   * be labelled by the additional label and the selected value.
+   */
+  labelId: PropTypes.string,
   /**
    * The label width to be used on OutlinedInput.
    * This prop is required when the `variant` prop is `outlined`.
diff --git a/packages/material-ui/src/Select/SelectInput.js b/packages/material-ui/src/Select/SelectInput.js
index 9b42a632c..8e3f63172 100644
--- a/packages/material-ui/src/Select/SelectInput.js
+++ b/packages/material-ui/src/Select/SelectInput.js
@@ -31,6 +31,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     className,
     disabled,
     displayEmpty,
+    labelId,
     IconComponent,
     inputRef: inputRefProp,
     MenuProps = {},
@@ -45,7 +46,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     readOnly,
     renderValue,
     required,
-    SelectDisplayProps,
+    SelectDisplayProps = {},
     tabIndex: tabIndexProp,
     // catching `type` from Input which makes no sense for SelectInput
     type,
@@ -264,6 +265,8 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     tabIndex = disabled ? null : 0;
   }

+  const buttonId = SelectDisplayProps.id || (name ? `mui-component-select-${name}` : undefined);
+
   return (
     <React.Fragment>
       <div
@@ -282,15 +285,15 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
         tabIndex={tabIndex}
         role="button"
         aria-expanded={open ? 'true' : undefined}
+        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
         aria-haspopup="listbox"
-        aria-owns={open ? `menu-${name || ''}` : undefined}
         onKeyDown={handleKeyDown}
         onClick={disabled || readOnly ? null : handleClick}
         onBlur={handleBlur}
         onFocus={onFocus}
-        // The id can help with end-to-end testing automation.
-        id={name ? `select-${name}` : undefined}
         {...SelectDisplayProps}
+        // The id is required for proper a11y
+        id={buttonId}
       >
         {/* So the vertical align positioning algorithm kicks in. */}
         {isEmpty(display) ? (
@@ -316,6 +319,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
         onClose={handleClose}
         {...MenuProps}
         MenuListProps={{
+          'aria-labelledby': labelId,
           role: 'listbox',
           disableListWrap: true,
           ...MenuProps.MenuListProps,
@@ -375,6 +379,11 @@ SelectInput.propTypes = {
    * Equivalent to `ref`
    */
   inputRef: refType,
+  /**
+   * The idea of an element that acts as an additional label. The Select will
+   * be labelled by the additional label and the selected value.
+   */
+  labelId: PropTypes.string,
   /**
    * Props applied to the [`Menu`](/api/menu/) element.
    */
diff --git a/packages/material-ui/src/TextField/TextField.js b/packages/material-ui/src/TextField/TextField.js
index b739e8dab..0f89f9678 100644
--- a/packages/material-ui/src/TextField/TextField.js
+++ b/packages/material-ui/src/TextField/TextField.js
@@ -118,8 +118,14 @@ const TextField = React.forwardRef(function TextField(props, ref) {

     InputMore.labelWidth = labelWidth;
   }
+  if (select) {
+    // unset defaults from textbox inputs
+    InputMore.id = undefined;
+    InputMore['aria-describedby'] = undefined;
+  }

   const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
+  const inputLabelId = label && id ? `${id}-label` : undefined;
   const InputComponent = variantComponent[variant];
   const InputElement = (
     <InputComponent
@@ -158,12 +164,19 @@ const TextField = React.forwardRef(function TextField(props, ref) {
       {...other}
     >
       {label && (
-        <InputLabel htmlFor={id} ref={labelRef} {...InputLabelProps}>
+        <InputLabel htmlFor={id} ref={labelRef} id={inputLabelId} {...InputLabelProps}>
           {label}
         </InputLabel>
       )}
       {select ? (
-        <Select aria-describedby={helperTextId} value={value} input={InputElement} {...SelectProps}>
+        <Select
+          aria-describedby={helperTextId}
+          id={id}
+          labelId={inputLabelId}
+          value={value}
+          input={InputElement}
+          {...SelectProps}
+        >
           {children}
         </Select>
       ) : (
docs/src/pages/components/selects/CustomizedSelects.js:81:        <InputLabel htmlFor="demo-customized-select-native">Age</InputLabel>
docs/src/pages/components/selects/CustomizedSelects.js:83:          id="demo-customized-select-native"
docs/src/pages/components/selects/DialogSelect.js:50:              <InputLabel htmlFor="demo-dialog-native">Age</InputLabel>
docs/src/pages/components/selects/DialogSelect.js:52:                native
docs/src/pages/components/selects/DialogSelect.js:55:                input={<Input id="demo-dialog-native" />}
docs/src/pages/components/selects/GroupedSelect.js:23:        <InputLabel htmlFor="grouped-native-select">Grouping</InputLabel>
docs/src/pages/components/selects/GroupedSelect.js:24:        <Select native defaultValue="" input={<Input id="grouped-native-select" />}>
docs/src/pages/components/selects/MultipleSelect.js:176:        <InputLabel shrink htmlFor="select-multiple-native">
docs/src/pages/components/selects/MultipleSelect.js:181:          native
docs/src/pages/components/selects/MultipleSelect.js:185:            id: 'select-multiple-native',
docs/src/pages/components/selects/NativeSelects.js:42:        <InputLabel htmlFor="age-native-simple">Age</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:44:          native
docs/src/pages/components/selects/NativeSelects.js:49:            id: 'age-native-simple',
docs/src/pages/components/selects/NativeSelects.js:59:        <InputLabel htmlFor="age-native-helper">Age</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:65:            id: 'age-native-helper',
docs/src/pages/components/selects/NativeSelects.js:91:        <InputLabel shrink htmlFor="age-native-label-placeholder">
docs/src/pages/components/selects/NativeSelects.js:99:            id: 'age-native-label-placeholder',
docs/src/pages/components/selects/NativeSelects.js:110:        <InputLabel htmlFor="name-native-disabled">Name</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:116:            id: 'name-native-disabled',
docs/src/pages/components/selects/NativeSelects.js:131:        <InputLabel htmlFor="name-native-error">Name</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:137:            id: 'name-native-error',
docs/src/pages/components/selects/NativeSelects.js:152:        <InputLabel htmlFor="uncontrolled-native">Name</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:157:            id: 'uncontrolled-native',
docs/src/pages/components/selects/NativeSelects.js:185:        <InputLabel htmlFor="age-native-required">Age</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:187:          native
docs/src/pages/components/selects/NativeSelects.js:192:            id: 'age-native-required',
docs/src/pages/components/selects/NativeSelects.js:203:        <InputLabel ref={inputLabel} htmlFor="outlined-age-native-simple">
docs/src/pages/components/selects/NativeSelects.js:207:          native
docs/src/pages/components/selects/NativeSelects.js:213:            id: 'outlined-age-native-simple',
docs/src/pages/components/selects/NativeSelects.js:223:        <InputLabel htmlFor="filled-age-native-simple">Age</InputLabel>
docs/src/pages/components/selects/NativeSelects.js:225:          native
docs/src/pages/components/selects/NativeSelects.js:230:            id: 'filled-age-native-simple',
docs/src/pages/components/text-fields/SelectTextFields.js:73:          id="standard-select-currency-native"
docs/src/pages/components/text-fields/SelectTextFields.js:80:            native: true,
docs/src/pages/components/text-fields/SelectTextFields.js:119:          id="filled-select-currency-native"
docs/src/pages/components/text-fields/SelectTextFields.js:126:            native: true,
docs/src/pages/components/text-fields/SelectTextFields.js:166:          id="outlined-select-currency-native"
docs/src/pages/components/text-fields/SelectTextFields.js:173:            native: true,

~~~

**Solver note**

~~~
The cause is in `Select.js`, where `id` is only forwarded by the non-native branch. I'm writing the tests first.


~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Select/Select.test.js",
 "old": "      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');\n    });\n  });\n});",
 "new": "      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');\n    });\n  });\n\n  describe('prop: id', () => {\n    it('should set the id on the trigger element', () => {\n      const { getByRole } = render(<Select id=\"select-id\" value=\"\" />);\n\n      expect(getByRole('button')).to.have.attribute('id', 'select-id');\n    });\n  });\n\n  describe('prop: native', () => {\n    it('renders a <select />', () => {\n      const { container } = render(<Select native />);\n\n      expect(container.querySelector('select')).to.be.ok;\n    });\n\n    it('should have no id when id is not provided', () => {\n      const { container } = render(<Select native name=\"foo\" />);\n\n      expect(container.querySelector('select')).not.to.have.attribute('id');\n    });\n\n    ['standard', 'outlined', 'filled'].forEach(variant => {\n      it(`can be labelled with a <label /> when variant=\"${variant}\"`, () => {\n        const { container, getByLabelText } = render(\n          <React.Fragment>\n            <label htmlFor=\"select-id\">A select</label>\n            <Select id=\"select-id\" native variant={variant} />\n          </React.Fragment>,\n        );\n\n        expect(getByLabelText('A select')).to.have.property('tagName', 'SELECT');\n        expect(container.querySelectorAll('#select-id')).to.have.lengthOf(1);\n      });\n    });\n\n    it('should set the id on the <select /> when multiple', () => {\n      const { container } = render(<Select id=\"select-id\" native multiple value={[]} />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'select-id');\n    });\n\n    it('should set the id on the <select /> with a custom input', () => {\n      const { container } = render(<Select id=\"select-id\" native input={<Input />} />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'select-id');\n    });\n\n    it('should keep the id of the input element when id is not provided', () => {\n      const { container } = render(<Select native input={<Input id=\"input-id\" />} />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'input-id');\n    });\n\n    it('should prefer the id of inputProps', () => {\n      const { container } = render(\n        <Select id=\"select-id\" native inputProps={{ id: 'input-props-id' }} />,\n      );\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'input-props-id');\n    });\n  });\n});"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Select/Select.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/NativeSelect/NativeSelect.test.js",
 "old": "    assert.strictEqual(wrapper.find('select').props().value, 10);\n  });\n",
 "new": "    assert.strictEqual(wrapper.find('select').props().value, 10);\n  });\n\n  it('should set the id on the select element', () => {\n    const wrapper = mount(<NativeSelect {...defaultProps} id=\"select-id\" />);\n    assert.strictEqual(wrapper.find('select').props().id, 'select-id');\n  });\n"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/NativeSelect/NativeSelect.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/TextField/TextField.test.js",
 "old": "    it('renders a combobox with the appropriate accessible name', () => {",
 "new": "    it('sets the id of SelectProps on the <select /> when `native={true}`', () => {\n      const { container } = render(\n        <TextField select SelectProps={{ native: true, id: 'select-id' }} value=\"dollar\">\n          <option value=\"dollar\">$</option>\n        </TextField>,\n      );\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'select-id');\n    });\n\n    it('renders a combobox with the appropriate accessible name', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/TextField/TextField.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/{Select/Select,NativeSelect/NativeSelect,TextField/TextField}.test.js 2>&1 | grep -v \"✓\" | head -90",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 124 (went idle without ending and was stopped), 101.6s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․․․․․․․․․․․․․․․․!․․

  45 passing (6s)
  3 failing

  1) <Select />
       prop: onChange
         should get selected element from arguments:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11293:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11550:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24233:7)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23665:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27061:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27485:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24400:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27484:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:27572:12)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24353:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1090:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at clientRender (test/utils/createClientRender.js:81:12)
      at Context.render (packages/material-ui/src/Select/Select.test.js:220:43)
      at processImmediate (node:internal/timers:466:21)

  2) <Select />
       "after each" hook for "should get selected element from arguments":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11293:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11550:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24233:7)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23665:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27061:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27501:5)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27609:9
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24400:12)
      at Object.unmountComponentAtNode (node_modules/react-dom/cjs/react-dom.development.js:27608:7)
      at cleanupAtContainer (node_modules/@testing-library/react/dist/pure.js:123:21)
      at Set.forEach (<anonymous>)
      at cleanup (node_modules/@testing-library/react/dist/pure.js:117:21)
      at /testbed/test/utils/createClientRender.js:74:7
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24353:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1090:14)
      at Context.<anonymous> (test/utils/createClientRender.js:73:5)
      at processImmediate (node:internal/timers:466:21)

  3) <TextField />
       prop: select
         sets the id of SelectProps on the <select /> when `native={true}`:
     AssertionError: expected select.MuiSelect-root.MuiSelect-select.MuiInputBase-input.MuiInput-input.MuiInputBase-inputSelect[aria-invalid="false"] to have an attribute 'id'
      at Context.attribute (packages/material-ui/src/TextField/TextField.test.js:161:57)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The Select suite halts at the fake-timer tests because of a `performance.mark` clash with this Node version, which is an environment issue. I'm running the affected groups by filter instead.


~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit --reporter spec packages/material-ui/src/Select/Select.test.js -g \"prop: (id|native|name)\" 2>&1 | grep -v \"^ *at \" | head -90; grep -n \"useFakeTimers\" -B12 packages/material-ui/src/Select/Select.test.js | grep \"describe\\|it(\"",
 "timeout_s": 200
}
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Select/Select.js",
 "old": "  const variant = fcs.variant || variantProps;\n",
 "new": "  const variant = fcs.variant || variantProps;\n\n  // An undefined `id` must not override the one set on the `input` element.\n  const nativeInputProps = id === undefined ? {} : { id };\n"
}
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Select/Select.js",
 "old": "        ? {}\n        : {",
 "new": "        ? nativeInputProps\n        : {"
}
~~~

**Result 10**

~~~
exit code 0, 6.3s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  <Select />
    prop: name
      ✓ should have no id when name is not provided (314ms)
      ✓ should have select-`name` id when name is provided (89ms)
    prop: id
      ✓ should set the id on the trigger element (83ms)
    prop: native
      ✓ renders a <select /> (64ms)
      ✓ should have no id when id is not provided
      1) can be labelled with a <label /> when variant="standard"
      2) can be labelled with a <label /> when variant="outlined"
      3) can be labelled with a <label /> when variant="filled"
      4) should set the id on the <select /> when multiple
      5) should set the id on the <select /> with a custom input
      ✓ should keep the id of the input element when id is not provided
      ✓ should prefer the id of inputProps


  7 passing (1s)
  5 failing

  1) <Select />
       prop: native
         can be labelled with a <label /> when variant="standard":
     Error: Found a label with the text of: A select, however no form control was found associated to that label. Make sure you're using the "for" attribute or "aria-labelledby" attribute correctly.

<body>
  <div
    class="app"
    id="app"
  />
  <div>
    <label
      for="select-id"
    >
      A select
    </label>
    <div
      class="MuiInputBase-root MuiInput-root MuiInput-underline"
    >
      <select
        class="MuiSelect-root MuiSelect-select MuiInputBase-input MuiInput-input MuiInputBase-inputSelect"
      />
      <svg
        aria-hidden="true"
        class="MuiSvgIcon-root MuiSelect-icon"
        data-mui-test="ArrowDropDownIcon"
        focusable="false"
        role="presentation"
        viewBox="0 0 24 24"
      >
        <path
          d="M7 10l5 5 5-5z"
        />
      </svg>
    </div>
  </div>
</body>

  2) <Select />
       prop: native
         can be labelled with a <label /> when variant="outlined":
     Error: Found a label with the text of: A select, however no form control was found associated to that label. Make sure you're using the "for" attribute or "aria-labelledby" attribute correctly.

<body>
  <div
    class="app"
    id="app"
  />
  <div>
    <label
      for="select-id"
    >
      A select
    </label>
    <div
      class="MuiInputBase-root MuiOutlinedInput-root"
    >
      <select
        class="MuiSelect-root MuiSelect-select MuiSelect-outlined MuiInputBase-input MuiOutlinedInput-input MuiInputBase-inputSelect MuiOutlinedInput-inputSelect"
      />
      <svg
        aria-hidden="true"
        class="MuiSvgIcon-root MuiSelect-icon MuiSelect-iconOutlined"
        data-mui-test="ArrowDropDownIcon"
        focusable="false"
        role="presentation"
4-import describeConformance from '@material-ui/core/test-utils/describeConformance';
207-  describe('prop: onChange', () => {
498-  describe('prop: MenuProps', () => {
586-  describe('prop: open (controlled)', () => {

~~~

**Result 11**

~~~
Edited packages/material-ui/src/Select/Select.js (1 replacement(s)).
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Select/Select.js (1 replacement(s)).
~~~

**Assistant**

~~~
The failures are the ones the issue describes. The fix is in, so I'm re-running the tests, linting, and checking the other users of `Select`.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed && export NODE_ENV=test; npx mocha --exit packages/material-ui/src/Select/Select.test.js -i -g \"prop: (onChange|MenuProps|open)\" 2>&1 | grep -v \"^ *at \" | head -60; npx mocha --exit packages/material-ui/src/{NativeSelect/NativeSelect,NativeSelect/NativeSelectInput,TextField/TextField,TablePagination/TablePagination,InputBase/InputBase}.test.js 2>&1 | tail -40; npx eslint packages/material-ui/src/{Select,NativeSelect,TextField}/*.js && npx prettier --check packages/material-ui/src/Select/Select.js; git diff packages/material-ui/src/Select/Select.js",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 30.5s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․

  64 passing (4s)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  88 passing (3s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Select/Select.js b/packages/material-ui/src/Select/Select.js
index 0fec819d6..3cd731c3b 100644
--- a/packages/material-ui/src/Select/Select.js
+++ b/packages/material-ui/src/Select/Select.js
@@ -49,6 +49,9 @@ const Select = React.forwardRef(function Select(props, ref) {

   const variant = fcs.variant || variantProps;

+  // An undefined `id` must not override the one set on the `input` element.
+  const nativeInputProps = id === undefined ? {} : { id };
+
   const InputComponent =
     input ||
     {
@@ -69,7 +72,7 @@ const Select = React.forwardRef(function Select(props, ref) {
       type: undefined, // We render a select. We can ignore the type provided by the `Input`.
       multiple,
       ...(native
-        ? {}
+        ? nativeInputProps
         : {
             autoWidth,
             displayEmpty,

~~~

**Assistant**

~~~
`<Select native id="my-id">` now puts the id on the rendered `<select>`, so `document.getElementById` and `<label htmlFor>` find it again.

**Cause:** when `labelId` was added in #17892, `Select` began taking `id` out of its props. It only passed it on in the non-native case, so native selects lost it.

**Fix** (`packages/material-ui/src/Select/Select.js`): the native case now passes `id` to the `<select>` too.
- **No `id` on `Select`:** an id set through `input={<Input id="…" />}`, which the docs demos use, still works.
- **`inputProps.id`:** it still takes priority over `id`, as before.
- **`TextField`:** `SelectProps={{ native: true, id }}` had the same problem and is fixed by the same change. If a native `TextField` has both `id` and `InputProps.id`, the `TextField` `id` now wins, which matches its label.

`NativeSelect` already worked. The TypeScript types already allow `id`, so they didn't change and I didn't run a type-check.

**Tests:** I added cases for:
- all three variants, `multiple`, a custom `input`, no `id`, and `inputProps.id`
- the non-native `Select`, `NativeSelect` and `TextField`

The six that covered the bug failed before the fix. All the new tests pass now, as do the existing `NativeSelect`, `TextField`, `TablePagination` and `InputBase` tests, ESLint and Prettier.

**Not run:** I left out the `onChange`, `MenuProps` and `open` groups in `Select.test.js`. The first `onChange` test already failed before the fix with `performance.mark is not a function`, which looks like a clash between the fake timers and this Node version. That failure stops the rest of the file, and the other two groups use the same timers.
~~~

Session completed.
