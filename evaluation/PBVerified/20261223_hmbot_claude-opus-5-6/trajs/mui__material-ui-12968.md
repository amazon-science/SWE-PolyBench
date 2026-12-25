# mui__material-ui-12968

Local evaluation result: unresolved.

Submitted patch SHA-256: `e51aaa68c79b4b2227e01b4141aeb720800753c9bdc5600d9be7c6a9bba28353`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; ls; ls packages/material-ui/src/{FormControl,Select,NativeSelect,FilledInput,OutlinedInput,Input,TextField,InputLabel,InputBase} docs/src/pages/demos/{selects,text-fields}; cat packages/material-ui/src/Select/Select.{js,d.ts} packages/material-ui/src/NativeSelect/NativeSelect.{js,d.ts}
~~~

#### 2. bash

~~~
cd /testbed/packages/material-ui/src; cat Select/Select.test.js NativeSelect/NativeSelect.test.js Select/SelectInput.js NativeSelect/NativeSelectInput.js TextField/TextField.js FormControl/FormControl.js
~~~

#### 3. bash

~~~
cd /testbed; grep -n '"' package.json | head -60; cat docs/src/pages/demos/selects/selects.md docs/src/pages/demos/text-fields/text-fields.md; grep -rn "variant" packages/material-ui/src --include=*.js -l; cat pages/api/select.md pages/api/native-select.md
~~~

**Result 1**

~~~
exit code 0, 2.1s
ea462822d [docs] Fix IconButton Snackbar demos (#12964)
3204104bb [docs] Add Emotion to style interoperability guide (#12966)
72a7d2f57 [docs] Glamorous is deprecated for emotion (#12963)
 M package.json
 M yarn.lock
?? custom-reporter.js
BACKERS.md
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
GOVERNANCE.md
LICENSE
README.md
ROADMAP.md
SUPPORT.md
babel.config.js
custom-reporter.js
docker-compose.yml
docs
examples
modules
next.config.js
node_modules
package.json
packages
pages
prettier.config.js
static
test
tsconfig.json
tslint.json
yarn.lock
docs/src/pages/demos/selects:
ControlledOpenSelect.js
DialogSelect.js
MultipleSelect.js
NativeSelects.js
SimpleSelect.js
selects.md

docs/src/pages/demos/text-fields:
ComposedTextField.js
CustomizedInputs.js
FilledInputAdornments.js
FilledTextFields.js
FormattedInputs.js
InputAdornments.js
InputWithIcon.js
Inputs.js
OutlinedInputAdornments.js
OutlinedTextFields.js
TextFieldMargins.js
TextFields.js
text-fields.md

packages/material-ui/src/FilledInput:
FilledInput.d.ts
FilledInput.js
FilledInput.test.js
index.d.ts
index.js

packages/material-ui/src/FormControl:
FormControl.d.ts
FormControl.js
FormControl.test.js
index.d.ts
index.js

packages/material-ui/src/Input:
Input.d.ts
Input.js
Input.test.js
index.d.ts
index.js

packages/material-ui/src/InputBase:
InputBase.d.ts
InputBase.js
InputBase.test.js
Textarea.d.ts
Textarea.js
Textarea.test.js
index.d.ts
index.js
utils.js
utils.test.js

packages/material-ui/src/InputLabel:
InputLabel.d.ts
InputLabel.js
InputLabel.test.js
index.d.ts
index.js

packages/material-ui/src/NativeSelect:
NativeSelect.d.ts
NativeSelect.js
NativeSelect.test.js
NativeSelectInput.d.ts
NativeSelectInput.js
NativeSelectInput.test.js
index.d.ts
index.js

packages/material-ui/src/OutlinedInput:
NotchedOutline.d.ts
NotchedOutline.js
NotchedOutline.test.js
OutlinedInput.d.ts
OutlinedInput.js
OutlinedInput.test.js
index.d.ts
index.js

packages/material-ui/src/Select:
Select.d.ts
Select.js
Select.test.js
SelectInput.d.ts
SelectInput.js
SelectInput.test.js
index.d.ts
index.js

packages/material-ui/src/TextField:
TextField.d.ts
TextField.js
TextField.test.js
index.d.ts
index.js
// @inheritedComponent Input

import React from 'react';
import PropTypes from 'prop-types';
import SelectInput from './SelectInput';
import withStyles from '../styles/withStyles';
import mergeClasses from '../styles/mergeClasses';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
// To replace with InputBase in v4.0.0
import Input from '../Input';
import { formControlState } from '../InputBase/InputBase';
import { styles as nativeSelectStyles } from '../NativeSelect/NativeSelect';
import NativeSelectInput from '../NativeSelect/NativeSelectInput';

export const styles = nativeSelectStyles;

function Select(props, context) {
  const {
    autoWidth,
    children,
    classes,
    displayEmpty,
    IconComponent,
    input,
    inputProps,
    MenuProps,
    multiple,
    native,
    onClose,
    onOpen,
    open,
    renderValue,
    SelectDisplayProps,
    variant,
    ...other
  } = props;

  const inputComponent = native ? NativeSelectInput : SelectInput;
  const fcs = formControlState({
    props,
    context,
    states: ['variant'],
  });

  return React.cloneElement(input, {
    // Most of the logic is implemented in `SelectInput`.
    // The `Select` component is a simple API wrapper to expose something better to play with.
    inputComponent,
    inputProps: {
      children,
      IconComponent,
      variant: fcs.variant,
      type: undefined, // We render a select. We can ignore the type provided by the `Input`.
      ...(native
        ? {}
        : {
            autoWidth,
            displayEmpty,
            MenuProps,
            multiple,
            onClose,
            onOpen,
            open,
            renderValue,
            SelectDisplayProps,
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
    ...other,
  });
}

Select.propTypes = {
  /**
   * If true, the width of the popover will automatically be set according to the items inside the
   * menu, otherwise it will be at least the width of the select input.
   */
  autoWidth: PropTypes.bool,
  /**
   * The option elements to populate the select with.
   * Can be some `MenuItem` when `native` is false and `option` when `native` is true.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * If `true`, the selected item is displayed even if its value is empty.
   * You can only use it when the `native` property is `false` (default).
   */
  displayEmpty: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * An `Input` element; does not have to be a material-ui specific `Input`.
   */
  input: PropTypes.element,
  /**
   * Attributes applied to the `input` element.
   * When `native` is `true`, the attributes are applied on the `select` element.
   */
  inputProps: PropTypes.object,
  /**
   * Properties applied to the [`Menu`](/api/menu) element.
   */
  MenuProps: PropTypes.object,
  /**
   * If true, `value` must be an array and the menu will support multiple selections.
   * You can only use it when the `native` property is `false` (default).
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
   * You can pull out the new value by accessing `event.target.value`.
   * @param {object} [child] The react element that was selected when `native` is `false` (default).
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback
   */
  onOpen: PropTypes.func,
  /**
   * Control `select` open state.
   * You can only use it when the `native` property is `false` (default).
   */
  open: PropTypes.bool,
  /**
   * Render the selected value.
   * You can only use it when the `native` property is `false` (default).
   *
   * @param {*} value The `value` provided to the component.
   * @returns {ReactElement}
   */
  renderValue: PropTypes.func,
  /**
   * Properties applied to the clickable div element.
   */
  SelectDisplayProps: PropTypes.object,
  /**
   * The input value.
   * This property is required when the `native` property is `false` (default).
   */
  value: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number,
    PropTypes.bool,
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool])),
  ]),
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

Select.defaultProps = {
  autoWidth: false,
  displayEmpty: false,
  IconComponent: ArrowDropDownIcon,
  input: <Input />,
  multiple: false,
  native: false,
};

Select.contextTypes = {
  muiFormControl: PropTypes.object,
};

Select.muiName = 'Select';

export default withStyles(nativeSelectStyles, { name: 'MuiSelect' })(Select);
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
  IconComponent?: React.ReactType;
  input?: React.ReactNode;
  MenuProps?: Partial<MenuProps>;
  multiple?: boolean;
  native?: boolean;
  onClose?: (event: React.ChangeEvent<{}>) => void;
  onOpen?: (event: React.ChangeEvent<{}>) => void;
  open?: boolean;
  renderValue?: (value: SelectProps['value']) => React.ReactNode;
  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
  value?: Array<string | number | boolean> | string | number | boolean;
  variant?: 'standard' | 'outlined' | 'filled';
}

export type SelectClassKey =
  | 'root'
  | 'select'
  | 'selectMenu'
  | 'disabled'
  | 'icon'
  | 'filled'
  | 'outlined';

declare const Select: React.ComponentType<SelectProps>;

export default Select;
// @inheritedComponent Input

import React from 'react';
import PropTypes from 'prop-types';
import NativeSelectInput from './NativeSelectInput';
import withStyles from '../styles/withStyles';
import { formControlState } from '../InputBase/InputBase';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
import Input from '../Input';

export const styles = theme => ({
  /* Styles applied to the `Input` component `root` class. */
  root: {
    position: 'relative',
    width: '100%',
  },
  /* Styles applied to the `Input` component `select` class. */
  select: {
    '-moz-appearance': 'none', // Reset
    '-webkit-appearance': 'none', // Reset
    // When interacting quickly, the text can end up selected.
    // Native select can't be selected either.
    userSelect: 'none',
    paddingRight: 32,
    borderRadius: 0, // Reset
    width: 'calc(100% - 32px)',
    minWidth: 16, // So it doesn't collapse.
    cursor: 'pointer',
    '&:focus': {
      // Show that it's not an text input
      background:
        theme.palette.type === 'light' ? 'rgba(0, 0, 0, 0.05)' : 'rgba(255, 255, 255, 0.05)',
      borderRadius: 0, // Reset Chrome style
    },
    // Remove Firefox focus border
    '&:-moz-focusring': {
      color: 'transparent',
      textShadow: '0 0 0 #000',
    },
    // Remove IE11 arrow
    '&::-ms-expand': {
      display: 'none',
    },
    '&$disabled': {
      cursor: 'default',
    },
  },
  /* Styles applied to the `Input` component if `variant="filled"`. */
  filled: {
    width: 'calc(100% - 44px)',
  },
  /* Styles applied to the `Input` component if `variant="outlined"`. */
  outlined: {
    width: 'calc(100% - 46px)',
    borderRadius: theme.shape.borderRadius,
  },
  /* Styles applied to the `Input` component `selectMenu` class. */
  selectMenu: {
    width: 'auto', // Fix Safari textOverflow
    textOverflow: 'ellipsis',
    whiteSpace: 'nowrap',
    overflow: 'hidden',
    minHeight: '1.1875em', // Reset (19px), match the native input line-height
  },
  /* Styles applied to the `Input` component `disabled` class. */
  disabled: {},
  /* Styles applied to the `Input` component `icon` class. */
  icon: {
    // We use a position absolute over a flexbox in order to forward the pointer events
    // to the input.
    position: 'absolute',
    right: 0,
    top: 'calc(50% - 12px)', // Center vertically
    color: theme.palette.action.active,
    'pointer-events': 'none', // Don't block pointer events on the select under the icon.
  },
});

/**
 * An alternative to `<Select native />` with a much smaller bundle size footprint.
 */
function NativeSelect(props, context) {
  const { children, classes, IconComponent, input, inputProps, variant, ...other } = props;
  const fcs = formControlState({
    props,
    context,
    states: ['variant'],
  });

  return React.cloneElement(input, {
    // Most of the logic is implemented in `NativeSelectInput`.
    // The `Select` component is a simple API wrapper to expose something better to play with.
    inputComponent: NativeSelectInput,
    inputProps: {
      children,
      classes,
      IconComponent,
      variant: fcs.variant,
      type: undefined, // We render a select. We can ignore the type provided by the `Input`.
      ...inputProps,
      ...(input ? input.props.inputProps : {}),
    },
    ...other,
  });
}

NativeSelect.propTypes = {
  /**
   * The option elements to populate the select with.
   * Can be some `<option>` elements.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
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
   * You can pull out the new value by accessing `event.target.value`.
   */
  onChange: PropTypes.func,
  /**
   * The input value.
   */
  value: PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool]),
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

NativeSelect.defaultProps = {
  IconComponent: ArrowDropDownIcon,
  input: <Input />,
};

NativeSelect.contextTypes = {
  muiFormControl: PropTypes.object,
};

NativeSelect.muiName = 'Select';

export default withStyles(styles, { name: 'MuiNativeSelect' })(NativeSelect);
import * as React from 'react';
import { StandardProps } from '..';
import { InputProps } from '../Input';
import { MenuProps } from '../Menu';
import { NativeSelectInputProps } from './NativeSelectInput';

export interface NativeSelectProps
  extends StandardProps<InputProps, NativeSelectClassKey, 'value' | 'onChange'>,
    Pick<NativeSelectInputProps, 'onChange'> {
  IconComponent?: React.ReactType;
  input?: React.ReactNode;
  value?: string | number | boolean;
  variant?: 'standard' | 'outlined' | 'filled';
}

export type NativeSelectClassKey =
  | 'root'
  | 'select'
  | 'selectMenu'
  | 'disabled'
  | 'icon'
  | 'filled'
  | 'outlined';

declare const NativeSelect: React.ComponentType<NativeSelectProps>;

export default NativeSelect;

~~~

**Result 2**

~~~
exit code 0, 1.0s
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses, createMount } from '../test-utils';
import MenuItem from '../MenuItem';
import Input from '../Input';
import Select from './Select';
import { spy } from 'sinon';

describe('<Select />', () => {
  let shallow;
  let classes;
  let mount;
  const defaultProps = {
    input: <Input />,
    children: [<MenuItem value="1">1</MenuItem>, <MenuItem value="2">2</MenuItem>],
  };

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<Select {...defaultProps} />);
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a correct top element', () => {
    const wrapper = shallow(<Select {...defaultProps} />);
    assert.strictEqual(wrapper.type(), Input);
  });

  it('should provide the classes to the input component', () => {
    const wrapper = shallow(<Select {...defaultProps} />);
    assert.deepEqual(wrapper.props().inputProps.classes, classes);
  });

  describe('prop: inputProps', () => {
    it('should be able to provide a custom classes property', () => {
      const wrapper = shallow(
        <Select
          {...defaultProps}
          inputProps={{
            classes: { root: 'root' },
          }}
        />,
      );
      assert.deepEqual(wrapper.props().inputProps.classes, {
        ...classes,
        root: `${classes.root} root`,
      });
    });
  });

  it('should be able to mount the component', () => {
    const wrapper = mount(
      <Select {...defaultProps} value={10}>
        <MenuItem value="">
          <em>None</em>
        </MenuItem>
        <MenuItem value={10}>Ten</MenuItem>
        <MenuItem value={20}>Twenty</MenuItem>
        <MenuItem value={30}>Thirty</MenuItem>
      </Select>,
    );
    assert.strictEqual(wrapper.find('input').props().value, 10);
  });
  describe('prop: onChange', () => {
    it('should get selected element from arguments', () => {
      const onChangeHandler = spy();
      const wrapper = mount(<Select onChange={onChangeHandler} {...defaultProps} value={'1'} />);
      wrapper.find('[role="button"]').simulate('click');
      wrapper
        .find(MenuItem)
        .at(1)
        .simulate('click');
      const selected = onChangeHandler.args[0][1];
      assert.strictEqual(React.isValidElement(selected), true, 'should b be a element');
    });
  });
});
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses, createMount } from '../test-utils';
import Input from '../Input';
import NativeSelect from './NativeSelect';

describe('<NativeSelect />', () => {
  let shallow;
  let classes;
  let mount;
  const props = {
    input: <Input />,
    children: [<option value="1">1</option>, <option value="2">2</option>],
  };

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<NativeSelect {...props} />);
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a correct top element', () => {
    const wrapper = shallow(<NativeSelect {...props} />);
    assert.strictEqual(wrapper.type(), Input);
  });

  it('should provide the classes to the input component', () => {
    const wrapper = shallow(<NativeSelect {...props} />);
    assert.deepEqual(wrapper.props().inputProps.classes, classes);
  });

  it('should be able to mount the component', () => {
    const wrapper = mount(
      <NativeSelect {...props} value={10}>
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
import PropTypes from 'prop-types';
import classNames from 'classnames';
import keycode from 'keycode';
import warning from 'warning';
import Menu from '../Menu/Menu';
import { isFilled } from '../InputBase/utils';
import { setRef } from '../utils/reactHelpers';

/**
 * @ignore - internal component.
 */
class SelectInput extends React.Component {
  ignoreNextBlur = false;

  displayRef = null;

  isOpenControlled = this.props.open !== undefined;

  state = {
    menuMinWidth: null,
    open: false,
  };

  componentDidMount() {
    if (this.isOpenControlled && this.props.open) {
      // Focus the display node so the focus is restored on this element once
      // the menu is closed.
      this.displayRef.focus();
      // Rerender with the resolve `displayRef` reference.
      this.forceUpdate();
    }

    if (this.props.autoFocus) {
      this.displayRef.focus();
    }
  }

  update = ({ event, open }) => {
    if (this.isOpenControlled) {
      if (open) {
        this.props.onOpen(event);
      } else {
        this.props.onClose(event);
      }
      return;
    }

    this.setState({
      // Perfom the layout computation outside of the render method.
      menuMinWidth: this.props.autoWidth ? null : this.displayRef.clientWidth,
      open,
    });
  };

  handleClick = event => {
    // Opening the menu is going to blur the. It will be focused back when closed.
    this.ignoreNextBlur = true;
    this.update({
      open: true,
      event,
    });
  };

  handleClose = event => {
    this.update({
      open: false,
      event,
    });
  };

  handleItemClick = child => event => {
    if (!this.props.multiple) {
      this.update({
        open: false,
        event,
      });
    }

    const { onChange, name } = this.props;

    if (onChange) {
      let value;

      if (this.props.multiple) {
        value = Array.isArray(this.props.value) ? [...this.props.value] : [];
        const itemIndex = value.indexOf(child.props.value);
        if (itemIndex === -1) {
          value.push(child.props.value);
        } else {
          value.splice(itemIndex, 1);
        }
      } else {
        value = child.props.value;
      }

      event.persist();
      event.target
...[14994 characters omitted]...
   {...InputMore}
        {...InputProps}
      />
    );

    return (
      <FormControl
        aria-describedby={helperTextId}
        className={className}
        error={error}
        fullWidth={fullWidth}
        required={required}
        variant={variant}
        {...other}
      >
        {label && (
          <InputLabel htmlFor={id} ref={this.labelRef} {...InputLabelProps}>
            {label}
          </InputLabel>
        )}
        {select ? (
          <Select value={value} input={InputElement} {...SelectProps}>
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
  }
}

TextField.propTypes = {
  /**
   * This property helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it here:
   * https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the input will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The default value of the `Input` element.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * If `true`, the input will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label will be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * Properties applied to the [`FormHelperText`](/api/form-helper-text) element.
   */
  FormHelperTextProps: PropTypes.object,
  /**
   * If `true`, the input will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * The helper text content.
   */
  helperText: PropTypes.node,
  /**
   * The id of the `input` element.
   * Use that property to make `label` and `helperText` accessible for screen readers.
   */
  id: PropTypes.string,
  /**
   * Properties applied to the [`InputLabel`](/api/input-label) element.
   */
  InputLabelProps: PropTypes.object,
  /**
   * Properties applied to the `Input` element.
   */
  InputProps: PropTypes.object,
  /**
   * Attributes applied to the native `input` element.
   */
  inputProps: PropTypes.object,
  /**
   * Use that property to pass a ref callback to the native input component.
   */
  inputRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * The label content.
   */
  label: PropTypes.node,
  /**
   * If `dense` or `normal`, will adjust vertical spacing of this and contained components.
   */
  margin: PropTypes.oneOf(['none', 'dense', 'normal']),
  /**
   * If `true`, a textarea element will be rendered instead of an input.
   */
  multiline: PropTypes.bool,
  /**
   * Name attribute of the `input` element.
   */
  name: PropTypes.string,
  /**
   * @ignore
   */
  onBlur: PropTypes.func,
  /**
   * Callback fired when the value is changed.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value`.
   */
  onChange: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * The short hint displayed in the input before the user enters a value.
   */
  placeholder: PropTypes.string,
  /**
   * If `true`, the label is displayed as required and the input will be required.
   */
  required: PropTypes.bool,
  /**
   * Number of rows to display when multiline option is set to true.
   */
  rows: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Maximum number of rows to display when multiline option is set to true.
   */
  rowsMax: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Render a `Select` element while passing the `Input` element to `Select` as `input` parameter.
   * If this option is set you must pass the options of the select as children.
   */
  select: PropTypes.bool,
  /**
   * Properties applied to the [`Select`](/api/select) element.
   */
  SelectProps: PropTypes.object,
  /**
   * Type attribute of the `Input` element. It should be a valid HTML5 input type.
   */
  type: PropTypes.string,
  /**
   * The value of the `Input` element, required for a controlled component.
   */
  value: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number,
    PropTypes.bool,
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool])),
  ]),
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

TextField.defaultProps = {
  required: false,
  select: false,
  variant: 'standard',
};

export default TextField;
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import { isFilled, isAdornedStart } from '../InputBase/utils';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import { isMuiElement } from '../utils/reactHelpers';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'inline-flex',
    flexDirection: 'column',
    position: 'relative',
    // Reset fieldset default style.
    minWidth: 0,
    padding: 0,
    margin: 0,
    border: 0,
    verticalAlign: 'top', // Fix alignment issue on Safari.
  },
  /* Styles applied to the root element if `margin="normal"`. */
  marginNormal: {
    marginTop: 16,
    marginBottom: 8,
  },
  /* Styles applied to the root element if `margin="dense"`. */
  marginDense: {
    marginTop: 8,
    marginBottom: 4,
  },
  /* Styles applied to the root element if `fullWidth={true}`. */
  fullWidth: {
    width: '100%',
  },
};

/**
 * Provides context such as filled/focused/error/required for form inputs.
 * Relying on the context provides high flexibilty and ensures that the state always stays
 * consistent across the children of the `FormControl`.
 * This context is used by the following components:
 *  - FormLabel
 *  - FormHelperText
 *  - Input
 *  - InputLabel
 */
class FormControl extends React.Component {
  constructor(props) {
    super();
    // We need to iterate through the children and find the Input in order
    // to fully support server side rendering.
    const { children } = props;
    if (children) {
      React.Children.forEach(children, child => {
        if (!isMuiElement(child, ['Input', 'Select'])) {
          return;
        }

        if (isFilled(child.props, true)) {
          this.state.filled = true;
        }

        const input = isMuiElement(child, ['Select']) ? child.props.input : child;

        if (input && isAdornedStart(input.props)) {
          this.state.adornedStart = true;
        }
      });
    }
  }

  state = {
    adornedStart: false,
    filled: false,
    focused: false,
  };

  getChildContext() {
    const { disabled, error, required, margin, variant } = this.props;
    const { adornedStart, filled, focused } = this.state;

    return {
      muiFormControl: {
        adornedStart,
        disabled,
        error,
        filled,
        focused,
        margin,
        onBlur: this.handleBlur,
        onEmpty: this.handleClean,
        onFilled: this.handleDirty,
        onFocus: this.handleFocus,
        required,
        variant,
      },
    };
  }

  handleFocus = () => {
    this.setState(state => (!state.focused ? { focused: true } : null));
  };

  handleBlur = () => {
    this.setState(state => (state.focused ? { focused: false } : null));
  };

  handleDirty = () => {
    if (!this.state.filled) {
      this.setState({ filled: true });
    }
  };

  handleClean = () => {
    if (this.state.filled) {
      this.setState({ filled: false });
    }
  };

  render() {
    const {
      classes,
      className,
      component: Component,
      disabled,
      error,
      fullWidth,
      margin,
      required,
      variant,
      ...other
    } = this.props;

    return (
      <Component
        className={classNames(
          classes.root,
          {
            [classes[`margin${capitalize(margin)}`]]: margin !== 'none',
            [classes.fullWidth]: fullWidth,
          },
          className,
        )}
        {...other}
      />
    );
  }
}

FormControl.propTypes = {
  /**
   * The contents of the form control.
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
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * If `true`, the label, input and helper text should be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label should be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the component will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * If `dense` or `normal`, will adjust vertical spacing of this and contained components.
   */
  margin: PropTypes.oneOf(['none', 'dense', 'normal']),
  /**
   * If `true`, the label will indicate that the input is required.
   */
  required: PropTypes.bool,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

FormControl.defaultProps = {
  component: 'div',
  disabled: false,
  error: false,
  fullWidth: false,
  margin: 'none',
  required: false,
  variant: 'standard',
};

FormControl.childContextTypes = {
  muiFormControl: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiFormControl' })(FormControl);

~~~

**Result 3**

~~~
exit code 0, 1.6s
2:  "name": "material-ui-workspace",
3:  "private": true,
4:  "author": "Material-UI Team",
5:  "version": "3.1.0",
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
21:  "homepage": "http://material-ui.com/",
22:  "scripts": {
23:    "start": "yarn docs:dev",
24:    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
25:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
28:    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
29:    "docs:build": "cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
30:    "docs:start": "next start",
31:    "docs:export": "next export -o docs/export && yarn docs:build-sw && cp docs/_headers docs/export/_headers && cp docs/_redirects docs/export/_redirects",
32:    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
33:    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
34:    "docs:deploy": "git push material-ui-docs master:latest",
35:    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
36:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
37:    "prettier": "yarn --silent prettier:files | xargs prettier --write",
38:    "prettier:files": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore",
39:    "prettier:check": "yarn --silent prettier:files | xargs prettier --list-different",
40:    "prettier:ci": "prettier --list-different",
41:    "size": "size-limit",
42:    "size:why": "size-limit --why packages/material-ui/build/index.js",
43:    "size:overhead:why": "size-limit --why ./test/size/overhead.js",
44:    "spellcheck": "eslint . --config .eslintrc.spellcheck.js && echo \"eslint: no lint errors\"",
45:    "test": "yarn lint && yarn typescript && yarn test:coverage",
46:    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
47:    "test:watch": "yarn test:unit --watch",
48:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
49:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
50:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
51:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
52:    "typescript": "tslint -p tsconfig.json \"packages/*/{src,test}/**/*.{ts,tsx}\"",
53:    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN || true"
55:  "peerDependencies": {
56:    "react": "*",
57:    "react-dom": "*"
59:  "dependencies": {},
60:  "devDependencies": {
61:    "@babel/cli": "7.0.0",
62:    "@babel/core": "7.0.0",
63:    "@babel/node": "7.0.0",
64:    "@babel/plugin-proposal-class-properties": "7.0.0",
65:    "@babel/plugin-proposal-object-rest-spread": "7.0.0",
66:    "@babel/plugin-transform-object-assign": "7.0.0",
---
title: Select React component
components: Select, NativeSelect
---

# Selects

<p class="description">Select components are used for collecting user provided information from a list of options.</p>

## Simple Select

Menus are positioned over their emitting elements such that the currently selected menu item appears on top of the emitting element.

{{"demo": "pages/demos/selects/SimpleSelect.js"}}

## Native Select

As the user experience can be improved on mobile using the native select of the platform,
we allow such pattern.

{{"demo": "pages/demos/selects/NativeSelects.js"}}

## Multiple Select

The `Select` component can handle multiple selections.
It's enabled with the `multiple` property.

Like with the single selection, you can pull out the new value by accessing `event.target.value` in the `onChange` callback. It's always an array.

{{"demo": "pages/demos/selects/MultipleSelect.js"}}

## With a Dialog

While it's discouraged by the Material Design specification, you can use a select inside a dialog.

{{"demo": "pages/demos/selects/DialogSelect.js"}}

## Text Fields

The `TextField` wrapper component is a complete form control including a label, input and help text. You can find an example with the select mode [in this section](/demos/text-fields#textfield).

## Controlled open Select

{{"demo": "pages/demos/selects/ControlledOpenSelect.js"}}
---
title: Text Field React component
components: FilledInput, FormControl, FormHelperText, Input, InputAdornment, InputBase, InputLabel, OutlinedInput, TextField
---

# Text Fields

<p class="description">Text fields let users enter and edit text.</p>

[Text fields](https://material.io/design/components/text-fields.html) allow users to enter text into a UI. They typically appear in forms and dialogs.

## TextField

The `TextField` wrapper component is a complete form control including a label, input and help text.

{{"demo": "pages/demos/text-fields/TextFields.js"}}

## Outlined

`TextField` supports outlined styling.

{{"demo": "pages/demos/text-fields/OutlinedTextFields.js"}}

## Fil
...[5792 characters omitted]...
ct/Select.js
title: Select API
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Select

<p class="description">The API documentation of the Select React component.</p>

```js
import Select from '@material-ui/core/Select';
```



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">autoWidth</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If true, the width of the popover will automatically be set according to the items inside the menu, otherwise it will be at least the width of the select input. |
| <span class="prop-name">children</span> | <span class="prop-type">node |   | The option elements to populate the select with. Can be some `MenuItem` when `native` is false and `option` when `native` is true. |
| <span class="prop-name">classes</span> | <span class="prop-type">object |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">displayEmpty</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the selected item is displayed even if its value is empty. You can only use it when the `native` property is `false` (default). |
| <span class="prop-name">IconComponent</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;func&nbsp;&#124;<br>&nbsp;object<br> | <span class="prop-default">ArrowDropDownIcon</span> | The icon that displays the arrow. |
| <span class="prop-name">input</span> | <span class="prop-type">element | <span class="prop-default">&lt;Input /></span> | An `Input` element; does not have to be a material-ui specific `Input`. |
| <span class="prop-name">inputProps</span> | <span class="prop-type">object |   | Attributes applied to the `input` element. When `native` is `true`, the attributes are applied on the `select` element. |
| <span class="prop-name">MenuProps</span> | <span class="prop-type">object |   | Properties applied to the [`Menu`](/api/menu) element. |
| <span class="prop-name">multiple</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If true, `value` must be an array and the menu will support multiple selections. You can only use it when the `native` property is `false` (default). |
| <span class="prop-name">native</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the component will be using a native `select` element. |
| <span class="prop-name">onChange</span> | <span class="prop-type">func |   | Callback function fired when a menu item is selected.<br><br>**Signature:**<br>`function(event: object, child?: object) => void`<br>*event:* The event source of the callback. You can pull out the new value by accessing `event.target.value`.<br>*child:* The react element that was selected when `native` is `false` (default). |
| <span class="prop-name">onClose</span> | <span class="prop-type">func |   | Callback fired when the component requests to be closed. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback |
| <span class="prop-name">onOpen</span> | <span class="prop-type">func |   | Callback fired when the component requests to be opened. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback |
| <span class="prop-name">open</span> | <span class="prop-type">bool |   | Control `select` open state. You can only use it when the `native` property is `false` (default). |
| <span class="prop-name">renderValue</span> | <span class="prop-type">func |   | Render the selected value. You can only use it when the `native` property is `false` (default).<br><br>**Signature:**<br>`function(value: any) => ReactElement`<br>*value:* The `value` provided to the component. |
| <span class="prop-name">SelectDisplayProps</span> | <span class="prop-type">object |   | Properties applied to the clickable div element. |
| <span class="prop-name">value</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;number&nbsp;&#124;<br>&nbsp;bool&nbsp;&#124;<br>&nbsp;arrayOf<br> |   | The input value. This property is required when the `native` property is `false` (default). |
| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'standard'&nbsp;&#124;<br>&nbsp;'outlined'&nbsp;&#124;<br>&nbsp;'filled'<br> |   | The variant to use. |

Any other properties supplied will be spread to the root element ([Input](/api/input)).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the `Input` component `root` class.
| <span class="prop-name">select</span> | Styles applied to the `Input` component `select` class.
| <span class="prop-name">filled</span> | Styles applied to the `Input` component if `variant="filled"`.
| <span class="prop-name">outlined</span> | Styles applied to the `Input` component if `variant="outlined"`.
| <span class="prop-name">selectMenu</span> | Styles applied to the `Input` component `selectMenu` class.
| <span class="prop-name">disabled</span> | Styles applied to the `Input` component `disabled` class.
| <span class="prop-name">icon</span> | Styles applied to the `Input` component `icon` class.

Have a look at [overriding with classes](/customization/overrides#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/Select/Select.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiSelect`.

## Inheritance

The properties of the [Input](/api/input) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api#spread).

## Demos

- [Selects](/demos/selects)

---
filename: /packages/material-ui/src/NativeSelect/NativeSelect.js
title: NativeSelect API
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# NativeSelect

<p class="description">The API documentation of the NativeSelect React component.</p>

```js
import NativeSelect from '@material-ui/core/NativeSelect';
```

An alternative to `<Select native />` with a much smaller bundle size footprint.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node |   | The option elements to populate the select with. Can be some `<option>` elements. |
| <span class="prop-name">classes</span> | <span class="prop-type">object |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">IconComponent</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;func&nbsp;&#124;<br>&nbsp;object<br> | <span class="prop-default">ArrowDropDownIcon</span> | The icon that displays the arrow. |
| <span class="prop-name">input</span> | <span class="prop-type">element | <span class="prop-default">&lt;Input /></span> | An `Input` element; does not have to be a material-ui specific `Input`. |
| <span class="prop-name">inputProps</span> | <span class="prop-type">object |   | Attributes applied to the `select` element. |
| <span class="prop-name">onChange</span> | <span class="prop-type">func |   | Callback function fired when a menu item is selected.<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback. You can pull out the new value by accessing `event.target.value`. |
| <span class="prop-name">value</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;number&nbsp;&#124;<br>&nbsp;bool<br> |   | The input value. |
| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'standard'&nbsp;&#124;<br>&nbsp;'outlined'&nbsp;&#124;<br>&nbsp;'filled'<br> |   | The variant to use. |

Any other properties supplied will be spread to the root element ([Input](/api/input)).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the `Input` component `root` class.
| <span class="prop-name">select</span> | Styles applied to the `Input` component `select` class.
| <span class="prop-name">filled</span> | Styles applied to the `Input` component if `variant="filled"`.
| <span class="prop-name">outlined</span> | Styles applied to the `Input` component if `variant="outlined"`.
| <span class="prop-name">selectMenu</span> | Styles applied to the `Input` component `selectMenu` class.
| <span class="prop-name">disabled</span> | Styles applied to the `Input` component `disabled` class.
| <span class="prop-name">icon</span> | Styles applied to the `Input` component `icon` class.

Have a look at [overriding with classes](/customization/overrides#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/NativeSelect/NativeSelect.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiNativeSelect`.

## Inheritance

The properties of the [Input](/api/input) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api#spread).

## Demos

- [Selects](/demos/selects)


~~~

#### 4. bash

~~~
cd /testbed/packages/material-ui/src; grep -rnE "variant|labelWidth" InputLabel InputAdornment FormHelperText FormLabel InputBase Input FilledInput OutlinedInput TextField FormControl Select NativeSelect TablePagination; cat InputBase/InputBase.js | sed -n 130,420p
~~~

#### 5. bash

~~~
cd /testbed/packages/material-ui/src; cat InputLabel/InputLabel.js InputLabel/InputLabel.d.ts FormHelperText/FormHelperText.js InputAdornment/InputAdornment.js InputAdornment/InputAdornment.d.ts
~~~

**Result 4**

~~~
exit code 0, 0.7s
InputLabel/InputLabel.js:40:  /* Styles applied to the root element if `variant="filled"`. */
InputLabel/InputLabel.js:58:  /* Styles applied to the root element if `variant="outlined"`. */
InputLabel/InputLabel.js:81:    variant: variantProp,
InputLabel/InputLabel.js:95:    states: ['margin', 'variant'],
InputLabel/InputLabel.js:105:      [classes.filled]: fcs.variant === 'filled',
InputLabel/InputLabel.js:106:      [classes.outlined]: fcs.variant === 'outlined',
InputLabel/InputLabel.js:166:   * The variant to use.
InputLabel/InputLabel.js:168:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
InputAdornment/InputAdornment.js:14:  /* Styles applied to the root element if `variant="filled"` */
InputAdornment/InputAdornment.js:38:    variant,
InputAdornment/InputAdornment.js:47:          [classes.filled]: variant === 'filled',
InputAdornment/InputAdornment.js:92:   * The variant to use.
InputAdornment/InputAdornment.js:94:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
InputAdornment/InputAdornment.test.js:47:  it('should have the filled root and class when variant is filled', () => {
InputAdornment/InputAdornment.test.js:49:      <InputAdornment variant="filled" position="start">
FormHelperText/FormHelperText.js:33:  /* Styles applied to the root element if `variant="filled"` or `variant="outlined"`. */
FormHelperText/FormHelperText.js:56:    variant,
FormHelperText/FormHelperText.js:63:    states: ['variant', 'margin', 'disabled', 'error', 'filled', 'focused', 'required'],
FormHelperText/FormHelperText.js:71:          [classes.contained]: fcs.variant === 'filled' || fcs.variant === 'outlined',
FormHelperText/FormHelperText.js:131:   * The variant to use.
FormHelperText/FormHelperText.js:133:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
FormHelperText/FormHelperText.d.ts:13:  variant?: 'standard' | 'outlined' | 'filled';
OutlinedInput/OutlinedInput.js:68:  const { classes, labelWidth, notched, ...other } = props;
OutlinedInput/OutlinedInput.js:78:          labelWidth={labelWidth}
OutlinedInput/OutlinedInput.js:158:  labelWidth: PropTypes.number.isRequired,
OutlinedInput/NotchedOutline.d.ts:9:  labelWidth: number;
OutlinedInput/OutlinedInput.test.js:22:    const wrapper = shallow(<OutlinedInput labelWidth={0} />);
OutlinedInput/OutlinedInput.test.js:27:    const wrapper = mount(<OutlinedInput labelWidth={0} />);
OutlinedInput/OutlinedInput.d.ts:7:  labelWidth: number;
OutlinedInput/NotchedOutline.js:75:    labelWidth,
OutlinedInput/NotchedOutline.js:88:        [`padding${capitalize(align)}`]: 8 + (notched ? 0 : labelWidth / 2),
OutlinedInput/NotchedOutline.js:108:          width: notched ? labelWidth : 0.01,
OutlinedInput/NotchedOutline.js:140:  labelWidth: PropTypes.number.isRequired,
OutlinedInput/NotchedOutline.test.js:13:    labelWidth: 36,
TextField/TextField.test.js:101:        wrapper = shallow(<TextField variant="outlined" />);
TextField/TextField.test.js:102:        assert.strictEqual(wrapper.props().variant, 'outlined');
TextField/TextField.test.js:104:          wrapper.find('WithStyles(OutlinedInput)').props().labelWidth,
TextField/TextField.test.js:110:        wrapper = shallow(<TextField variant="outlined" InputLabelProps={{ shrink: true }} />);
TextField/TextField.js:15:const variantComponent = {
TextField/TextField.js:60:    if (this.props.variant === 'outlined') {
TextField/TextField.js:96:      variant,
TextField/TextField.js:107:    if (variant === 'outlined') {
TextField/TextField.js:112:      InputMore.labelWidth = this.labelNode ? this.labelNode.offsetWidth * 0.75 + 8 : 0;
TextField/TextField.js:116:    const InputComponent = variantComponent[variant];
TextField/TextField.js:148:        variant={variant}
TextField/TextField.js:308:   * The variant to use.
TextField/TextField.js:310:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
TextField/TextField.js:316:  variant: 'standard',
TextField/TextField.d.ts:38:  variant?: 'standard' | 'outlined' | 'filled';
FormControl/FormControl.js:80:    const { disabled, error, required, margin, variant } = this.props;
FormControl/FormControl.js:96:        variant,
FormControl/FormControl.js:131:      variant,
FormControl/FormControl.js:191:   * The variant to use.
FormControl/FormControl.js:193:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
FormControl/FormControl.js:203:  variant: 'standard',
Select/SelectInput.d.ts:27:  variant?: 'standard' | 'outlined' | 'filled';
Select/Select.js:34:    variant,
Select/Select.js:42:    states: ['variant'],
Select/Select.js:52:      variant: fcs.variant,
Select/Select.js:178:   * The variant to use.
Select/Select.js:180:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
Select/Select.d.ts:23:  variant?: 'standard' | 'outlined' | 'filled';
Select/SelectInput.js:181:      variant,
Select/SelectInput.js:271:              [classes.filled]: variant === 'filled',
Select/SelectInput.js:272:              [classes.outlined]: variant === 'outlined',
Select/SelectInput.js:449:   * The variant to use.
Select/SelectInput.js:451:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
NativeSelect/NativeSelectInput.d.ts:12:  variant?: 'standard' | 'outlined' | 'filled';
NativeSelect/NativeSelect.js:48:  /* Styles applied to the `Input` component if `variant="filled"`. */
NativeSelect/NativeSelect.js:52:  /* Styles applied to the `Input` component if `variant="outlined"`. */
NativeSelect/NativeSelect.js:83:  const { children, classes, IconComponent, input, inputProps, variant, ...other } = props;
NativeSelect/NativeSelect.js:87:    states: ['variant'],
NativeSelect/NativeSelect.js:98:      variant: fcs.variant,
NativeSelect/NativeSelect.js:142:   * The variant to use.
NativeSelect/NativeSelect.js:144:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
NativeSelect/NativeSelectInput.test.js:64:    const outlined = 'class for outlined variant';
NativeSelect/NativeSelectInput.test.js:68:        variant="outlined"
NativeSelect/NativeSelectInput.test.js:77:    const filled = 'class for filled variant';
NativeSelect/NativeSelectInput.test.js:81:        variant="filled"
NativeSelect/NativeSelect.d.ts:13:  variant?: 'standard' | 'outlined' | 'filled';
NativeSelect/NativeSelectInput.js:19:    variant,
NativeSelect/NativeSelectInput.js:29:            [classes.filled]: variant === 'filled',
NativeSelect/NativeSelectInput.js:30:            [classes.outlined]: variant === 'outlined',
NativeSelect/NativeSelectInput.js:92:   * The variant to use.
NativeSelect/NativeSelectInput.js:94:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
TablePagination/TablePagination.js:33:  /* Styles applied to the caption Typography components if `variant="caption"`. */
TablePagination/TablePagination.js:112:            <Typography variant="caption" className={classes.caption}>
TablePagination/TablePagination.js:139:          <Typography variant="caption" className={classes.caption}>
    inputAdornedStart: {},
    /* Styles applied to the `input` element if `endAdornment` is provided. */
    inputAdornedEnd: {},
  };
};

export function formControlState({ props, states, context }) {
  return states.reduce((acc, state) => {
    acc[state] = props[state];

    if (context && context.muiFormControl) {
      if (typeof props[state] === 'undefined') {
        acc[state] = context.muiFormControl[state];
      }
    }

    return acc;
  }, {});
}

/**
 * `InputBase` contains as few styles as possible.
 * It aims to be a simple building block for creating an input.
 * It contains a load of style reset and some state logic.
 */
class InputBase extends React.Component {
  isControlled = null;

  input = null; // Holds the input reference

  constructor(props, context) {
    super(props, context);

    this.isControlled = props.value != null;

    if (this.isControlled) {
      this.checkDirty(props);
    }

    const componentWillReceiveProps = (nextProps, nextContext) => {
      // The blur won't fire when the disabled state is set on a focused input.
      // We need to book keep the focused state manually.
      if (
        !formControlState({ props: this.props, context: this.context, states: ['disabled'] })
          .disabled &&
        formControlState({ props: nextProps, context: nextContext, states: ['disabled'] }).disabled
      ) {
        this.setState({
          focused: false,
        });
      }
    };

    const componentWillUpdate = (nextProps, nextState, nextContext) => {
      // Book keep the focused state.
      if (
        !formControlState({ props: this.props, context: this.context, states: ['disabled'] })
          .disabled &&
        formControlState({ props: nextProps, context: nextContext, states: ['disabled'] }).disabled
      ) {
        const { muiFormControl } = this.context;
        if (muiFormControl && muiFormControl.onBlur) {
          muiFormControl.onBlur();
        }
      }
    };

    /* eslint-disable no-underscore-dangle */
    this.componentWillReceiveProps = componentWillReceiveProps;
    this.componentWillReceiveProps.__suppressDeprecationWarning = true;
    this.componentWillUpdate = componentWillUpdate;
    this.componentWillUpdate.__suppressDeprecationWarning = true;
    /* eslint-enable no-underscore-dangle */
  }

  state = {
    focused: false,
  };

  getChildContext() {
    // We are consuming the parent muiFormControl context.
    // We don't want a child to consume it a second time.
    return {
      muiFormControl: null,
    };
  }

  componentDidMount() {
    if (!this.isControlled) {
      this.checkDirty(this.inputRef);
    }
  }

  componentDidUpdate() {
    if (this.isControlled) {
      this.checkDirty(this.props);
    } // else performed in the onChange
  }

  handleFocus = event => {
    // Fix a bug with IE11 where the focus/blur events are triggered
    // while the input is disabled.
    if (
      formControlState({ props: this.props, context: this.context, states: ['disabled'] }).disabled
    ) {
      event.stopPropagation();
      return;
    }

    this.setState({ focused: true });
    if (this.props.onFocus) {
      this.props.onFocus(event);
    }

    const { muiFormControl } = this.context;
    if (muiFormControl && muiFormControl.onFocus) {
      muiFormControl.onFocus(event);
    }
  };

  handleBlur = event => {
    this.setState({ focused: false });
    if (this.props.onBlur) {
      this.props.onBlur(event);
    }

    const { muiFormControl } = this.context;
    if (muiFormControl && muiFormControl.onBlur) {
      muiFormControl.onBlur(event);
    }
  };

  handleChange = (...args) => {
    if (!this.isControlled) {
      this.checkDirty(this.inputRef);
    }

    // Perform in the willUpdate
    if (this.props.onChange) {
      this.props.onChange(...args);
    }
  };

  handleRefInput = ref => {
    this.inputRef = ref;

    let refProp;

    if (this.props.inputRef) {
      refProp = this.props.inputRef;
    } else if (this.props.inputProps && this.props.inputProps.ref) {
      refProp = this.props.inputProps.ref;
    }

    setRef(refProp, ref);
  };

  handleClick = event => {
    if (this.inputRef && event.currentTarget === event.target) {
      this.inputRef.focus();
    }

    if (this.props.onClick) {
      this.props.onClick(event);
    }
  };

  checkDirty(obj) {
    const { muiFormControl } = this.context;

    if (isFilled(obj)) {
      if (muiFormControl && muiFormControl.onFilled) {
        muiFormControl.onFilled();
      }
      if (this.props.onFilled) {
        this.props.onFilled();
      }
      return;
    }

    if (muiFormControl && muiFormControl.onEmpty) {
      muiFormControl.onEmpty();
    }
    if (this.props.onEmpty) {
      this.props.onEmpty();
    }
  }

  render() {
    const {
      autoComplete,
      autoFocus,
      classes,
      className: classNameProp,
      defaultValue,
      disabled,
      endAdornment,
      error,
      fullWidth,
      id,
      inputComponent,
      inputProps: { className: inputPropsClassName, ...inputPropsProp } = {},
      inputRef,
      margin,
      multiline,
      name,
      onBlur,
      onChange,
      onClick,
      onEmpty,
      onFilled,
      onFocus,
      onKeyDown,
      onKeyUp,
      placeholder,
      readOnly,
      renderPrefix,
      rows,
      rowsMax,
      startAdornment,
      type,
      value,
      ...other
    } = this.props;

    const { muiFormControl } = this.context;
    const fcs = formControlState({
      props: this.props,
      context: this.context,
      states: ['disabled', 'error', 'margin', 'required', 'filled'],
    });

    const className = classNames(
      classes.root,
      {
        [classes.disabled]: fcs.disabled,
        [classes.error]: fcs.error,
        [classes.fullWidth]: fullWidth,
        [classes.focused]: this.state.focused,
        [classes.formControl]: muiFormControl,
        [classes.marginDense]: fcs.margin === 'dense',
        [classes.multiline]: multiline,
        [classes.adornedStart]: startAdornment,
        [classes.adornedEnd]: endAdornment,
      },
      classNameProp,
    );

    const inputClassName = classNames(
      classes.input,
      {
        [classes.disabled]: fcs.disabled,
        [classes.inputType]: type !== 'text',
        [classes.inputTypeSearch]: type === 'search',
        [classes.inputMultiline]: multiline,
        [classes.inputMarginDense]: fcs.margin === 'dense',
        [classes.inputAdornedStart]: startAdornment,
        [classes.inputAdornedEnd]: endAdornment,
      },
      inputPropsClassName,
    );

    let InputComponent = inputComponent;
    let inputProps = {
      ...inputPropsProp,
      ref: this.handleRefInput,
    };

    if (typeof InputComponent !== 'string') {
      inputProps = {
        // Rename ref to inputRef as we don't know the
        // provided `inputComponent` structure.
        inputRef: this.handleRefInput,
        type,
        ...inputProps,
        ref: null,
      };
    } else if (multiline) {
      if (rows && !rowsMax) {
        InputComponent = 'textarea';
      } else {
        inputProps = {
          rowsMax,
          textareaRef: this.handleRefInput,
          ...inputProps,
          ref: null,
        };
        InputComponent = Textarea;
      }
    } else {
      inputProps = {

~~~

**Result 5**

~~~
exit code 0, 0.3s
// @inheritedComponent FormLabel

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import FormLabel from '../FormLabel';
import { formControlState } from '../InputBase/InputBase';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    transformOrigin: 'top left',
  },
  /* Styles applied to the root element if the component is a descendant of `FormControl`. */
  formControl: {
    position: 'absolute',
    left: 0,
    top: 0,
    // slight alteration to spec spacing to match visual spec result
    transform: 'translate(0, 24px) scale(1)',
  },
  /* Styles applied to the root element if `margin="dense"`. */
  marginDense: {
    // Compensation for the `Input.inputDense` style.
    transform: 'translate(0, 21px) scale(1)',
  },
  /* Styles applied to the `input` element if `shrink={true}`. */
  shrink: {
    transform: 'translate(0, 1.5px) scale(0.75)',
    transformOrigin: 'top left',
  },
  /* Styles applied to the `input` element if `disableAnimation={false}`. */
  animated: {
    transition: theme.transitions.create(['color', 'transform'], {
      duration: theme.transitions.duration.shorter,
      easing: theme.transitions.easing.easeOut,
    }),
  },
  /* Styles applied to the root element if `variant="filled"`. */
  filled: {
    // Chrome's autofill feature gives the input field a yellow background.
    // Since the input field is behind the label in the HTML tree,
    // the input field is drawn last and hides the label with an opaque background color.
    // zIndex: 1 will raise the label above opaque background-colors of input.
    zIndex: 1,
    transform: 'translate(12px, 22px) scale(1)',
    '&$marginDense': {
      transform: 'translate(12px, 19px) scale(1)',
    },
    '&$shrink': {
      transform: 'translate(12px, 10px) scale(0.75)',
      '&$marginDense': {
        transform: 'translate(12px, 7px) scale(0.75)',
      },
    },
  },
  /* Styles applied to the root element if `variant="outlined"`. */
  outlined: {
    // see comment above on filled.zIndex
    zIndex: 1,
    transform: 'translate(14px, 22px) scale(1)',
    '&$marginDense': {
      transform: 'translate(14px, 17.5px) scale(1)',
    },
    '&$shrink': {
      transform: 'translate(14px, -6px) scale(0.75)',
    },
  },
});

function InputLabel(props, context) {
  const {
    children,
    classes,
    className: classNameProp,
    disableAnimation,
    FormLabelClasses,
    margin: marginProp,
    shrink: shrinkProp,
    variant: variantProp,
    ...other
  } = props;

  const { muiFormControl } = context;

  let shrink = shrinkProp;
  if (typeof shrink === 'undefined' && muiFormControl) {
    shrink = muiFormControl.filled || muiFormControl.focused || muiFormControl.adornedStart;
  }

  const fcs = formControlState({
    props,
    context,
    states: ['margin', 'variant'],
  });

  const className = classNames(
    classes.root,
    {
      [classes.formControl]: muiFormControl,
      [classes.animated]: !disableAnimation,
      [classes.shrink]: shrink,
      [classes.marginDense]: fcs.margin === 'dense',
      [classes.filled]: fcs.variant === 'filled',
      [classes.outlined]: fcs.variant === 'outlined',
    },
    classNameProp,
  );

  return (
    <FormLabel data-shrink={shrink} className={className} classes={FormLabelClasses} {...other}>
      {children}
    </FormLabel>
  );
}

InputLabel.propTypes = {
  /**
   * The contents of the `InputLabel`.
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
   * If `true`, the transition animation is disabled.
   */
  disableAnimation: PropTypes.bool,
  /**
   * If `true`, apply disabled class.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label will be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the input of this label is focused.
   */
  focused: PropTypes.bool,
  /**
   * `classes` property applied to the [`FormLabel`](/api/form-label) element.
   */
  FormLabelClasses: PropTypes.object,
  /**
   * If `dense`, will adjust vertical spacing. This is normally obtained via context from
   * FormControl.
   */
  margin: PropTypes.oneOf(['dense']),
  /**
   * if `true`, the label will indicate that the input is required.
   */
  required: PropTypes.bool,
  /**
   * If `true`, the label is shrunk.
   */
  shrink: PropTypes.bool,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

InputLabel.defaultProps = {
  disableAnimation: false,
};

InputLabel.contextTypes = {
  muiFormControl: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiInputLabel' })(InputLabel);
import * as React from 'react';
import { StandardProps } from '..';
import { FormLabelProps } from '../FormLabel';

export interface InputLabelProps extends StandardProps<FormLabelProps, InputLabelClassKey> {
  disableAnimation?: boolean;
  disabled?: boolean;
  error?: boolean;
  FormLabelClasses?: FormLabelProps['classes'];
  focused?: boolean;
  required?: boolean;
  shrink?: boolean;
}

export type InputLabelClassKey =
  | 'root'
  | 'formControl'
  | 'marginDense'
  | 'shrink'
  | 'animated'
  | 'contained'
  | 'filled'
  | 'outlined';

declare const InputLabel: React.ComponentType<InputLabelProps>;

export default InputLabel;
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import { formControlState } from '../InputBase/InputBase';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    color: theme.palette.text.secondary,
    fontFamily: theme.typography.fontFamily,
    fontSize: theme.typography.pxToRem(12),
    textAlign: 'left',
    marginTop: 8,
    lineHeight: '1em',
    minHeight: '1em',
    margin: 0,
    '&$error': {
      color: theme.palette.error.main,
    },
    '&$disabled': {
      color: theme.palette.text.disabled,
    },
  },
  /* Styles applied to the root element if `error={true}`. */
  error: {},
  /* Styles applied to the root element if `disabled={true}`. */
  disabled: {},
  /* Styles applied to the root element if `margin="dense"`. */
  marginDense: {
    marginTop: 4,
  },
  /* Styles applied to the root element if `variant="filled"` or `variant="outlined"`. */
  contained: {
    margin: '8px 12px 0',
  },
  /* Styles applied to the root element if `focused={true}`. */
  focused: {},
  /* Styles applied to the root element if `filled={true}`. */
  filled: {},
  /* Styles applied to the root element if `required={true}`. */
  required: {},
});

function FormHelperText(props, context) {
  const {
    classes,
    className: classNameProp,
    component: Component,
    disabled,
    error,
    filled,
    focused,
    margin,
    required,
    variant,
    ...other
  } = props;

  const fcs = formControlState({
    props,
    context,
    states: ['variant', 'margin', 'disabled', 'error', 'filled', 'focused', 'required'],
  });

  return (
    <Component
      className={classNames(
        classes.root,
        {
          [classes.contained]: fcs.variant === 'filled' || fcs.variant === 'outlined',
          [classes.marginDense]: fcs.margin === 'dense',
          [classes.disabled]: fcs.disabled,
          [classes.error]: fcs.error,
          [classes.filled]: fcs.filled,
          [classes.focused]: fcs.focused,
          [classes.required]: fcs.required,
        },
        classNameProp,
      )}
      {...other}
    />
  );
}

FormHelperText.propTypes = {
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
   */
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * If `true`, the helper text should be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, helper text should be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the helper text should use filled classes key.
   */
  filled: PropTypes.bool,
  /**
   * If `true`, the helper text should use focused classes key.
   */
  focused: PropTypes.bool,
  /**
   * If `dense`, will adjust vertical spacing. This is normally obtained via context from
   * FormControl.
   */
  margin: PropTypes.oneOf(['dense']),
  /**
   * If `true`, the helper text should use required classes key.
   */
  required: PropTypes.bool,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

FormHelperText.defaultProps = {
  component: 'p',
};

FormHelperText.contextTypes = {
  muiFormControl: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiFormHelperText' })(FormHelperText);
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import Typography from '../Typography';
import withStyles from '../styles/withStyles';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'flex',
    maxHeight: '2em',
    alignItems: 'center',
  },
  /* Styles applied to the root element if `variant="filled"` */
  filled: {
    '&$positionStart': {
      marginTop: 16,
    },
  },
  /* Styles applied to the root element if `position="start"`. */
  positionStart: {
    marginRight: 8,
  },
  /* Styles applied to the root element if `position="end"`. */
  positionEnd: {
    marginLeft: 8,
  },
};

function InputAdornment(props) {
  const {
    children,
    component: Component,
    classes,
    className,
    disableTypography,
    position,
    variant,
    ...other
  } = props;

  return (
    <Component
      className={classNames(
        classes.root,
        {
          [classes.filled]: variant === 'filled',
          [classes.positionStart]: position === 'start',
          [classes.positionEnd]: position === 'end',
        },
        className,
      )}
      {...other}
    >
      {typeof children === 'string' && !disableTypography ? (
        <Typography color="textSecondary">{children}</Typography>
      ) : (
        children
      )}
    </Component>
  );
}

InputAdornment.propTypes = {
  /**
   * The content of the component, normally an `IconButton` or string.
   */
  children: PropTypes.node.isRequired,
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
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * If children is a string then disable wrapping in a Typography component.
   */
  disableTypography: PropTypes.bool,
  /**
   * The position this adornment should appear relative to the `Input`.
   */
  position: PropTypes.oneOf(['start', 'end']),
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

InputAdornment.defaultProps = {
  component: 'div',
  disableTypography: false,
};

export default withStyles(styles, { name: 'MuiInputAdornment' })(InputAdornment);
import * as React from 'react';
import { StandardProps } from '..';

export interface InputAdornmentProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, InputAdornmentClassKey> {
  component?: React.ReactType<InputAdornmentProps>;
  disableTypography?: boolean;
  position: 'start' | 'end';
}

export type InputAdornmentClassKey = 'root' | 'positionStart' | 'positionEnd' | 'filled';

declare const InputAdornment: React.ComponentType<InputAdornmentProps>;

export default InputAdornment;

~~~

#### 6. bash

~~~
cd /testbed/packages/material-ui/src; cat InputAdornment/InputAdornment.test.js InputLabel/InputLabel.test.js FormHelperText/FormHelperText.test.js; cat OutlinedInput/OutlinedInput.{js,d.ts} OutlinedInput/OutlinedInput.test.js OutlinedInput/NotchedOutline.js
~~~

**Result 6**

~~~
exit code 0, 0.6s
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import Typography from '../Typography';
import InputAdornment from './InputAdornment';

describe('<InputAdornment />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<InputAdornment position="start">foo</InputAdornment>);
  });

  it('should render a div', () => {
    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
    assert.strictEqual(wrapper.name(), 'div');
  });

  it('should render given component', () => {
    const wrapper = shallow(
      <InputAdornment component="span" position="start">
        foo
      </InputAdornment>,
    );
    assert.strictEqual(wrapper.name(), 'span');
  });

  it('should wrap text children in a Typography', () => {
    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
    assert.strictEqual(wrapper.childAt(0).type(), Typography);
  });

  it('should have the root and start class when position is start', () => {
    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.positionStart), true);
  });

  it('should have the root and end class when position is end', () => {
    const wrapper = shallow(<InputAdornment position="end">foo</InputAdornment>);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.positionEnd), true);
  });

  it('should have the filled root and class when variant is filled', () => {
    const wrapper = shallow(
      <InputAdornment variant="filled" position="start">
        foo
      </InputAdornment>,
    );
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.positionStart), true);
    assert.strictEqual(wrapper.hasClass(classes.filled), true);
  });

  it('should not wrap text children in a Typography when disableTypography true', () => {
    const wrapper = shallow(
      <InputAdornment disableTypography position="start">
        foo
      </InputAdornment>,
    );
    assert.strictEqual(wrapper.childAt(0).text(), 'foo');
  });

  it('should render children', () => {
    const wrapper = shallow(
      <InputAdornment position="start">
        <div>foo</div>
      </InputAdornment>,
    );
    assert.strictEqual(wrapper.childAt(0).name(), 'div');
  });
});
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import FormLabel from '../FormLabel';
import InputLabel from './InputLabel';

describe('<InputLabel />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<InputLabel />);
  });

  it('should render a FormLabel', () => {
    const wrapper = shallow(<InputLabel>Foo</InputLabel>);
    assert.strictEqual(wrapper.type(), FormLabel);
    assert.strictEqual(wrapper.childAt(0).text(), 'Foo');
  });

  it('should have the root and animated classes by default', () => {
    const wrapper = shallow(<InputLabel>Foo</InputLabel>);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass(classes.animated), true);
  });

  it('should not have the animated class when disabled', () => {
    const wrapper = shallow(<InputLabel disableAnimation>Foo</InputLabel>);
    assert.strictEqual(wrapper.hasClass(classes.animated), false);
  });

  describe('prop: FormLabelClasses', () => {
    it('should be able to change the FormLabel style', () => {
      const wrapper = shallow(<InputLabel FormLabelClasses={{ foo: 'bar' }}>Foo</InputLabel>);
      assert.strictEqual(wrapper.props().classes.foo, 'bar');
    });
  });

  describe('with muiFormControl context', () => {
    let wrapper;
    let muiFormControl;

    function setFormControlContext(muiFormControlContext) {
      muiFormControl = muiFormControlContext;
      wrapper.setContext({ muiFormControl });
    }

    beforeEach(() => {
      wrapper = shallow(<InputLabel />);
    });

    it('should have the formControl class', () => {
      setFormControlContext({});
      assert.strictEqual(wrapper.hasClass(classes.formControl), true);
    });

    it('should have the labelDense class when margin is dense', () => {
      setFormControlContext({ margin: 'dense' });
      assert.strictEqual(wrapper.hasClass(classes.marginDense), true);
    });

    ['filled', 'focused'].forEach(state => {
      describe(state, () => {
        beforeEach(() => {
          setFormControlContext({ [state]: true });
        });

        it('should have the shrink class', () => {
          assert.strictEqual(wrapper.hasClass(classes.shrink), true);
        });

        it('should be overridden by the shrink prop', () => {
          assert.strictEqual(wrapper.hasClass(classes.shrink), true);
          wrapper.setProps({ shrink: false });
          assert.strictEqual(wrapper.hasClass(classes.shrink), false);
          wrapper.setProps({ shrink: true });
          assert.strictEqual(wrapper.hasClass(classes.shrink), true);
        });
      });
    });
  });
});
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import FormHelperText from './FormHelperText';

describe('<FormHelperText />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<FormHelperText />);
  });

  it('should render a <p />', () => {
    const wrapper = shallow(<FormHelperText className="woofHelperText" />);
    assert.strictEqual(wrapper.name(), 'p');
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(wrapper.hasClass('woofHelperText'), true, 'should have the user class');
  });

  describe('prop: c
...[4251 characters omitted]...
 props;

  return (
    <InputBase
      renderPrefix={state => (
        <NotchedOutline
          className={classes.notchedOutline}
          disabled={state.disabled}
          error={state.error}
          focused={state.focused}
          labelWidth={labelWidth}
          notched={
            typeof notched !== 'undefined'
              ? notched
              : Boolean(state.startAdornment || state.filled || state.focused)
          }
        />
      )}
      classes={{
        ...classes,
        root: classNames(classes.root, classes.underline, {}),
        notchedOutline: null,
      }}
      {...other}
    />
  );
}

OutlinedInput.propTypes = {
  /**
   * This property helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it here:
   * https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the input will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the wrapper element.
   */
  className: PropTypes.string,
  /**
   * The default input value, useful when not controlling the component.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * If `true`, the input will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * End `InputAdornment` for this component.
   */
  endAdornment: PropTypes.node,
  /**
   * If `true`, the input will indicate an error. This is normally obtained via context from
   * FormControl.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the input will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * The id of the `input` element.
   */
  id: PropTypes.string,
  /**
   * The component used for the native input.
   * Either a string to use a DOM element or a component.
   */
  inputComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * Attributes applied to the `input` element.
   */
  inputProps: PropTypes.object,
  /**
   * Use that property to pass a ref callback to the native input component.
   */
  inputRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * The width of the legend.
   */
  labelWidth: PropTypes.number.isRequired,
  /**
   * If `dense`, will adjust vertical spacing. This is normally obtained via context from
   * FormControl.
   */
  margin: PropTypes.oneOf(['dense', 'none']),
  /**
   * If `true`, a textarea element will be rendered.
   */
  multiline: PropTypes.bool,
  /**
   * Name attribute of the `input` element.
   */
  name: PropTypes.string,
  /**
   * If `true`, the outline is notched to accommodate the label.
   */
  notched: PropTypes.bool,
  /**
   * Callback fired when the value is changed.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value`.
   */
  onChange: PropTypes.func,
  /**
   * The short hint displayed in the input before the user enters a value.
   */
  placeholder: PropTypes.string,
  /**
   * It prevents the user from changing the value of the field
   * (not from interacting with the field).
   */
  readOnly: PropTypes.bool,
  /**
   * If `true`, the input will be required.
   */
  required: PropTypes.bool,
  /**
   * Number of rows to display when multiline option is set to true.
   */
  rows: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Maximum number of rows to display when multiline option is set to true.
   */
  rowsMax: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Start `InputAdornment` for this component.
   */
  startAdornment: PropTypes.node,
  /**
   * Type of the input element. It should be a valid HTML5 input type.
   */
  type: PropTypes.string,
  /**
   * The input value, required for a controlled component.
   */
  value: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number,
    PropTypes.bool,
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool])),
  ]),
};

InputBase.defaultProps = {
  fullWidth: false,
  inputComponent: 'input',
  multiline: false,
  type: 'text',
};

OutlinedInput.muiName = 'Input';

export default withStyles(styles, { name: 'MuiOutlinedInput' })(OutlinedInput);
import * as React from 'react';
import { StandardProps, PropTypes } from '..';
import { InputBaseProps } from '../InputBase';

export interface OutlinedInputProps extends StandardProps<InputBaseProps, OutlinedInputClassKey> {
  notched?: number;
  labelWidth: number;
}

export type OutlinedInputClassKey =
  | 'root'
  | 'focused'
  | 'disabled'
  | 'adornedStart'
  | 'adornedEnd'
  | 'error'
  | 'multiline'
  | 'notchedOutline'
  | 'input'
  | 'inputMarginDense'
  | 'inputMultiline'
  | 'inputAdornedStart'
  | 'inputAdornedEnd';

declare const OutlinedInput: React.ComponentType<OutlinedInputProps>;

export default OutlinedInput;
import React from 'react';
import { assert } from 'chai';
import { createShallow, createMount } from '../test-utils';
import InputBase from '../InputBase';
import OutlinedInput from './OutlinedInput';
import NotchedOutline from './NotchedOutline';

describe('<OutlinedInput />', () => {
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow({ untilSelector: 'OutlinedInput' });
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a <div />', () => {
    const wrapper = shallow(<OutlinedInput labelWidth={0} />);
    assert.strictEqual(wrapper.type(), InputBase);
  });

  it('should mount', () => {
    const wrapper = mount(<OutlinedInput labelWidth={0} />);
    assert.strictEqual(wrapper.find(NotchedOutline).length, 1);
  });
});
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import { withStyles } from '../styles';
import { capitalize } from '../utils/helpers';

export const styles = theme => {
  const light = theme.palette.type === 'light';
  const align = theme.direction === 'rtl' ? 'right' : 'left';

  return {
    /* Styles applied to the root element. */
    root: {
      position: 'absolute',
      width: '100%',
      height: '100%',
      boxSizing: 'border-box',
      top: 0,
      left: 0,
      margin: 0,
      padding: 0,
      pointerEvents: 'none',
      borderRadius: theme.shape.borderRadius,
      borderStyle: 'solid',
      borderWidth: 1,
      borderColor: light ? 'rgba(0, 0, 0, 0.23)' : 'rgba(255, 255, 255, 0.23)',
      // Match the Input Label
      transition: theme.transitions.create([`padding-${align}`, 'border-color', 'border-width'], {
        duration: theme.transitions.duration.shorter,
        easing: theme.transitions.easing.easeOut,
      }),
    },
    /* Styles applied to the legend element. */
    legend: {
      textAlign: 'left',
      padding: 0,
      transition: theme.transitions.create('width', {
        duration: theme.transitions.duration.shorter,
        easing: theme.transitions.easing.easeOut,
      }),
      // Firefox workaround. Firefox will only obscure the
      // rendered height of the legend and, unlike other browsers,
      // will not push fieldset contents.
      '@supports (-moz-appearance:none)': {
        height: 2,
      },
    },
    /* Styles applied to the root element if the control is focused. */
    focused: {
      borderColor: theme.palette.primary.main,
      borderWidth: 2,
    },
    /* Styles applied to the root element if `error={true}`. */
    error: {
      borderColor: theme.palette.error.main,
    },
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {
      borderColor: theme.palette.action.disabled,
    },
  };
};

/**
 * @ignore - internal component.
 */
function NotchedOutline(props) {
  const {
    children,
    classes,
    className,
    disabled,
    error,
    focused,
    labelWidth,
    notched,
    style,
    theme,
    ...other
  } = props;

  const align = theme.direction === 'rtl' ? 'right' : 'left';

  return (
    <fieldset
      aria-hidden
      style={{
        [`padding${capitalize(align)}`]: 8 + (notched ? 0 : labelWidth / 2),
        ...style,
      }}
      className={classNames(
        classes.root,
        {
          [classes.focused]: focused,
          [classes.error]: error,
          [classes.disabled]: disabled,
        },
        className,
      )}
      {...other}
    >
      <legend
        className={classes.legend}
        style={{
          // IE 11: fieldset with legend does not render
          // a border radius. This maintains consistency
          // by always having a legend rendered
          width: notched ? labelWidth : 0.01,
        }}
      />
    </fieldset>
  );
}

NotchedOutline.propTypes = {
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * If `true`, the outline should be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the outline should be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the outline should be displayed in a focused state.
   */
  focused: PropTypes.bool,
  /**
   * The width of the legend.
   */
  labelWidth: PropTypes.number.isRequired,
  /**
   * If `true`, the outline is notched to accommodate the label.
   */
  notched: PropTypes.bool.isRequired,
  /**
   * @ignore
   */
  style: PropTypes.object,
  /**
   * @ignore
   */
  theme: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiNotchedOutline', withTheme: true })(NotchedOutline);

~~~

#### 7. bash

~~~
cd /testbed; git log --oneline -25; for f in Select NativeSelect InputAdornment InputLabel OutlinedInput FormControl TextField; do echo "== $f"; git log --oneline -6 -- packages/material-ui/src/$f; done; cat docs/src/pages/demos/text-fields/{ComposedTextField,InputAdornments}.js docs/src/pages/demos/selects/{SimpleSelect,NativeSelects}.js; sed -n 1,140p packages/material-ui/src/TextField/TextField.js; cat docs/src/pages/demos/text-fields/text-fields.md
~~~

**Result 7**

~~~
exit code 0, 2.1s
ea462822d [docs] Fix IconButton Snackbar demos (#12964)
3204104bb [docs] Add Emotion to style interoperability guide (#12966)
72a7d2f57 [docs] Glamorous is deprecated for emotion (#12963)
2fd258e40 [CONTRIBUTING] Encouragea an up to date version of yarn
814909b27 [docs] Minor style update of the tabs demos (#12958)
659241b72 [SpeedDialAction] Add missing TypeScript property (#12959)
68c7d0fc7 [docs] Fix documentation error in <Input /> (#12955)
809c46501 [Tooltip] Back to 100% test coverage (#12954)
a4b65b7df [docs] Fix broken backers images
bbd57a867 [test] Fix size-limit
5045d1558 [Grid] Fix rounding errors (#12952)
93bedc29c [RootRef] Keep track of the DOM node changes (#12953)
0605423e4 [docs] Update themes.md (#12942)
be6b5a679 [Button] Make the outlined button border grey when disabled (#12933)
27ec6dea4 [TextField] Fix RTL support of outlined (#12939)
a9c490127 [typescript] Add missing `MuiFilledInput` to 'Overrides' (#12938)
e962d833f [Tooltip] Fix unwanted tooltip opening (#12929)
3057f970a [docs] Display the backers avatars correctly
9fd66391f [InputLabel] Fix Chrome's autofill (#12926)
55d08b6db [TextField] Fix alignment bug in Safari (#12906)
9edf56118 [docs] Reference the new input components
a59903abd [Slider] Remove touchend event listener (#12923)
103ab9b53 [core] Use .browserlistrc as single point of thruth for target env (#12912)
a6556d3eb [docs] Use core package for (peer-)dependency badges (#12911)
0281b652d [docs] Correct misspelling (dasboard => dashboard) (#12910)
== Select
1567864db [core] Add setRef helper (#12901)
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
560a0351a [Select] Test if child passed to onChange handler (#12852)
fdb3eaf9f [core] Upgrade dev dependencies (#12658)
2a205a3a6 [Input] Extract helpers to their own module (#12657)
20944983d [SelectInput] Add "name" to event.target for onBlur callback (#12467)
== NativeSelect
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
a9309bb76 [Select] Accept boolean (#12429)
a20780840 [docs] Document the CSS API (#12174)
c92d9f293 [core] Remove usage of theme.spacing.unit (#12022)
3353f4400 [core] Better `component` prop types (#11863)
30edbc8a2 [core] Add React.createRef support (#11757)
== InputAdornment
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
57e8a88fa [core] Upgrade to babel@rc.1 (#12581)
a20780840 [docs] Document the CSS API (#12174)
c92d9f293 [core] Remove usage of theme.spacing.unit (#12022)
3353f4400 [core] Better `component` prop types (#11863)
303199d39 [docs] Eradicate 'Useful to' (#11353)
== InputLabel
9fd66391f [InputLabel] Fix Chrome's autofill (#12926)
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
047dab506 [typescript] Fix ModalClasses prop type on popover (#12761)
8610f8705 [Popover] Allow to pass repeated props to modal (#12459)
a20780840 [docs] Document the CSS API (#12174)
c92d9f293 [core] Remove usage of theme.spacing.unit (#12022)
== OutlinedInput
68c7d0fc7 [docs] Fix documentation error in <Input /> (#12955)
27ec6dea4 [TextField] Fix RTL support of outlined (#12939)
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
== FormControl
55d08b6db [TextField] Fix alignment bug in Safari (#12906)
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
2a205a3a6 [Input] Extract helpers to their own module (#12657)
382b7ce10 [core] Same some bytes in the super() logic (#12476)
a20780840 [docs] Document the CSS API (#12174)
c92d9f293 [core] Remove usage of theme.spacing.unit (#12022)
== TextField
8b5cd6af2 [TextField] Add outlined and filled variants (#12076)
570377d97 [test] Lint typescript definitions (#12637)
281868600 [TextField] Accept boolean (#12538)
26aaa8d11 [TextField] Fix disabled prop only affecting the Input component (#12489)
19bf9cfaa [TextField] Improve onChange type definition (#12294)
18aa6293a [input] Forward required, readOnly and autoFocus (#12234)
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Input from '@material-ui/core/Input';
import InputLabel from '@material-ui/core/InputLabel';
import FormHelperText from '@material-ui/core/FormHelperText';
import FormControl from '@material-ui/core/FormControl';

const styles = theme => ({
  container: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  formControl: {
    margin: theme.spacing.unit,
  },
});

class ComposedTextField extends React.Component {
  state = {
    name: 'Composed TextField',
  };

  handleChange = event => {
    this.setState({ name: event.target.value });
  };

  render() {
    const { classes } = this.props;

    return (
      <div className={classes.container}>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="name-simple">Name</InputLabel>
          <Input id="name-simple" value={this.state.name} onChange={this.handleChange} />
        </FormControl>
        <FormControl className={classes.formControl} aria-describedby="name-helper-text">
          <InputLabel htmlFor="name-helper">Name</InputLabel>
          <Input id="name-helper" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText id="name-helper-text">Some important helper text</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} disabled>
          <InputLabel htmlFor="name-disabled">Name</InputLabel>
          <Input id="name-disabled" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText>Disabled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} error aria-describedby="name-error-text">
          <InputLabel htmlFor="name-error">Name</InputLabel>
          <Input id="name-error" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText id="name-error-text">Error</FormHelperText>
        </FormControl>
      </div>
    );
  }
}

ComposedTextField.propTypes = {
  classes: PropTypes.objec
...[15884 characters omitted]...
>Kevin</option>
            </optgroup>
          </NativeSelect>
          <FormHelperText>Disabled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} error>
          <InputLabel htmlFor="name-native-error">Name</InputLabel>
          <NativeSelect
            value={this.state.name}
            onChange={this.handleChange('name')}
            name="name"
            input={<Input id="name-native-error" />}
          >
            <option value="" />
            <optgroup label="Author">
              <option value="hai">Hai</option>
            </optgroup>
            <optgroup label="Contributors">
              <option value="olivier">Olivier</option>
              <option value="kevin">Kevin</option>
            </optgroup>
          </NativeSelect>
          <FormHelperText>Error</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="uncontrolled-native">Name</InputLabel>
          <NativeSelect defaultValue={30} input={<Input name="name" id="uncontrolled-native" />}>
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Uncontrolled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <NativeSelect
            className={classes.selectEmpty}
            value={this.state.age}
            name="age"
            onChange={this.handleChange('age')}
          >
            <option value="" disabled>
              Placeholder
            </option>
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Placeholder</FormHelperText>
        </FormControl>
        <FormControl required className={classes.formControl}>
          <InputLabel htmlFor="age-native-required">Age</InputLabel>
          <Select
            native
            value={this.state.age}
            onChange={this.handleChange('age')}
            name="age"
            inputProps={{
              id: 'age-native-required',
            }}
          >
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </Select>
          <FormHelperText>Required</FormHelperText>
        </FormControl>
      </div>
    );
  }
}

NativeSelects.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(NativeSelects);
// @inheritedComponent FormControl

import React from 'react';
import ReactDOM from 'react-dom';
import warning from 'warning';
import PropTypes from 'prop-types';
import Input from '../Input';
import FilledInput from '../FilledInput';
import OutlinedInput from '../OutlinedInput';
import InputLabel from '../InputLabel';
import FormControl from '../FormControl';
import FormHelperText from '../FormHelperText';
import Select from '../Select';

const variantComponent = {
  standard: Input,
  filled: FilledInput,
  outlined: OutlinedInput,
};

/**
 * The `TextField` is a convenience wrapper for the most common cases (80%).
 * It cannot be all things to all people, otherwise the API would grow out of control.
 *
 * ## Advanced Configuration
 *
 * It's important to understand that the text field is a simple abstraction
 * on top of the following components:
 * - [FormControl](/api/form-control)
 * - [InputLabel](/api/input-label)
 * - [Input](/api/input)
 * - [FormHelperText](/api/form-helper-text)
 *
 * If you wish to alter the properties applied to the native input, you can do so as follows:
 *
 * ```jsx
 * const inputProps = {
 *   step: 300,
 * };
 *
 * return <TextField id="time" type="time" inputProps={inputProps} />;
 * ```
 *
 * For advanced cases, please look at the source of TextField by clicking on the
 * "Edit this page" button above. Consider either:
 * - using the upper case props for passing values directly to the components
 * - using the underlying components directly as shown in the demos
 */
class TextField extends React.Component {
  labelNode = null;

  labelRef = null;

  constructor(props) {
    super(props);
    this.labelRef = React.createRef();
  }

  componentDidMount() {
    if (this.props.variant === 'outlined') {
      this.labelNode = ReactDOM.findDOMNode(this.labelRef.current);
      this.forceUpdate();
    }
  }

  render() {
    const {
      autoComplete,
      autoFocus,
      children,
      className,
      defaultValue,
      error,
      FormHelperTextProps,
      fullWidth,
      helperText,
      id,
      InputLabelProps,
      inputProps,
      InputProps,
      inputRef,
      label,
      multiline,
      name,
      onBlur,
      onChange,
      onFocus,
      placeholder,
      required,
      rows,
      rowsMax,
      select,
      SelectProps,
      type,
      value,
      variant,
      ...other
    } = this.props;

    warning(
      !select || Boolean(children),
      'Material-UI: `children` must be passed when using the `TextField` component with `select`.',
    );

    const InputMore = {};

    if (variant === 'outlined') {
      if (InputLabelProps && typeof InputLabelProps.shrink !== 'undefined') {
        InputMore.notched = InputLabelProps.shrink;
      }

      InputMore.labelWidth = this.labelNode ? this.labelNode.offsetWidth * 0.75 + 8 : 0;
    }

    const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
    const InputComponent = variantComponent[variant];
    const InputElement = (
      <InputComponent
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

---
title: Text Field React component
components: FilledInput, FormControl, FormHelperText, Input, InputAdornment, InputBase, InputLabel, OutlinedInput, TextField
---

# Text Fields

<p class="description">Text fields let users enter and edit text.</p>

[Text fields](https://material.io/design/components/text-fields.html) allow users to enter text into a UI. They typically appear in forms and dialogs.

## TextField

The `TextField` wrapper component is a complete form control including a label, input and help text.

{{"demo": "pages/demos/text-fields/TextFields.js"}}

## Outlined

`TextField` supports outlined styling.

{{"demo": "pages/demos/text-fields/OutlinedTextFields.js"}}

## Filled

`TextField` supports filled styling.

{{"demo": "pages/demos/text-fields/FilledTextFields.js"}}

## Components

`TextField` is composed of smaller components ([`FormControl`](/api/form-control), [`InputLabel`](/api/input-label), [`Input`](/api/input), and [`FormHelperText`](/api/form-helper-text)) that you can leverage directly to significantly customize your form inputs.

You might also have noticed that some native HTML input properties are missing from the `TextField` component.
This is on purpose.
The component takes care of the most used properties, then it's up to the user to use the underlying component shown in the following demo. Still, you can use `inputProps` (and `InputProps`, `InputLabelProps` properties) if you want to avoid some boilerplate.

{{"demo": "pages/demos/text-fields/ComposedTextField.js"}}

## Inputs

{{"demo": "pages/demos/text-fields/Inputs.js"}}

## Layout

`TextField`, `FormControl` allow the specification of `margin` to alter the vertical spacing of inputs. Using
`none` (default) will not apply margins to the `FormControl`, whereas `dense` and `normal` will as well as alter
other styles to meet the specification.

{{"demo": "pages/demos/text-fields/TextFieldMargins.js"}}

## Input Adornments

`Input` allows the provision of `InputAdornment`.
These can be used to add a prefix, a suffix or an action to an input.
For instance, you can use an icon button to hide or reveal the password.

{{"demo": "pages/demos/text-fields/InputAdornments.js"}}

## Filled Input Adornments

{{"demo": "pages/demos/text-fields/FilledInputAdornments.js"}}

## Outlined Input Adornments

{{"demo": "pages/demos/text-fields/OutlinedInputAdornments.js"}}

## Formatted inputs

You can use third-party libraries to format an input.
You have to provide a custom implementation of the `<input>` element with the `inputComponent` property.

The following demo uses the [react-text-mask](https://github.com/text-mask/text-mask) and [react-number-format](https://github.com/s-yadav/react-number-format) libraries.

{{"demo": "pages/demos/text-fields/FormattedInputs.js"}}

## Customized inputs

If you have been reading the [overrides documentation page](/customization/overrides)
but you are not confident jumping in, here's an example of how you can change the main color of an Input.

{{"demo": "pages/demos/text-fields/CustomizedInputs.js"}}

## With icon

Icons can be specified as prepended or appended.

{{"demo": "pages/demos/text-fields/InputWithIcon.js"}}

## Limitations

The input label "shrink" state isn't always correct.
The input label is supposed to shrink as soon as the input is displaying something.
In some circumstances, we can't determine the "shrink" state (number input, datetime input, Stripe input). You might notice an overlap.

![shrink](/static/images/text-fields/shrink.png)

To workaround the issue, you can force the "shrink" state of the label.
```jsx
<TextField InputLabelProps={{ shrink: true }} />
```
or
```jsx
<InputLabel shrink>Count</InputLabel>
```

~~~

#### 8. bash

~~~
cd /testbed/packages/material-ui/src; sed -n 1,185p FilledInput/FilledInput.js; cat FilledInput/FilledInput.{d.ts,test.js}; diff <(sed -n '/propTypes/,$p' Input/Input.js) <(sed -n '/propTypes/,$p' FilledInput/FilledInput.js); diff <(sed -n '/propTypes/,$p' FilledInput/FilledInput.js) <(sed -n '/propTypes/,$p' OutlinedInput/OutlinedInput.js); sed -n 1,68p OutlinedInput/OutlinedInput.js
~~~

**Result 8**

~~~
exit code 0, 0.8s
// @inheritedComponent InputBase

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import InputBase from '../InputBase';
import withStyles from '../styles/withStyles';

export const styles = theme => {
  const light = theme.palette.type === 'light';
  const bottomLineColor = light ? 'rgba(0, 0, 0, 0.42)' : 'rgba(255, 255, 255, 0.7)';

  return {
    /* Styles applied to the root element. */
    root: {
      position: 'relative',
      backgroundColor: light ? 'rgba(0, 0, 0, 0.09)' : 'rgba(255, 255, 255, 0.09)',
      borderTopLeftRadius: theme.shape.borderRadius,
      borderTopRightRadius: theme.shape.borderRadius,
      transition: theme.transitions.create('background-color', {
        duration: theme.transitions.duration.shorter,
        easing: theme.transitions.easing.easeOut,
      }),
      '&:hover': {
        backgroundColor: light ? 'rgba(0, 0, 0, 0.13)' : 'rgba(255, 255, 255, 0.13)',
      },
      '&$focused': {
        backgroundColor: light ? 'rgba(0, 0, 0, 0.18)' : 'rgba(255, 255, 255, 0.18)',
      },
      '&$disabled': {
        backgroundColor: light ? 'rgba(0, 0, 0, 0.14)' : 'rgba(255, 255, 255, 0.14)',
      },
    },
    /* Styles applied to the root element. */
    underline: {
      '&:after': {
        borderBottom: `2px solid ${theme.palette.primary[light ? 'dark' : 'light']}`,
        left: 0,
        bottom: 0,
        // Doing the other way around crash on IE11 "''" https://github.com/cssinjs/jss/issues/242
        content: '""',
        position: 'absolute',
        right: 0,
        transform: 'scaleX(0)',
        transition: theme.transitions.create('transform', {
          duration: theme.transitions.duration.shorter,
          easing: theme.transitions.easing.easeOut,
        }),
        pointerEvents: 'none', // Transparent to the hover style.
      },
      '&$focused:after': {
        transform: 'scaleX(1)',
      },
      '&$error:after': {
        borderBottomColor: theme.palette.error.main,
        transform: 'scaleX(1)', // error is always underlined in red
      },
      '&:before': {
        borderBottom: `1px solid ${bottomLineColor}`,
        left: 0,
        bottom: 0,
        // Doing the other way around crash on IE11 "''" https://github.com/cssinjs/jss/issues/242
        content: '"\\00a0"',
        position: 'absolute',
        right: 0,
        transition: theme.transitions.create('border-bottom-color', {
          duration: theme.transitions.duration.shorter,
        }),
        pointerEvents: 'none', // Transparent to the hover style.
      },
      '&:hover:not($disabled):not($focused):not($error):before': {
        borderBottom: `1px solid ${theme.palette.text.primary}`,
      },
      '&$disabled:before': {
        borderBottom: `1px dotted ${bottomLineColor}`,
      },
    },
    /* Styles applied to the root element if the component is focused. */
    focused: {},
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {},
    /* Styles applied to the root element if `startAdornment` is provided. */
    adornedStart: {
      paddingLeft: 12,
    },
    /* Styles applied to the root element if `endAdornment` is provided. */
    adornedEnd: {
      paddingRight: 12,
    },
    /* Styles applied to the root element if `error={true}`. */
    error: {},
    /* Styles applied to the root element if `multiline={true}`. */
    multiline: {
      padding: '27px 12px 10px',
    },
    /* Styles applied to the `input` element. */
    input: {
      padding: '27px 12px 10px',
    },
    /* Styles applied to the `input` element if `margin="dense"`. */
    inputMarginDense: {
      paddingTop: 24,
      paddingBottom: 6,
    },
    /* Styles applied to the `input` element if `multiline={true}`. */
    inputMultiline: {
      padding: 0,
    },
    /* Styles applied to the `input` element if `startAdornment` is provided. */
    inputAdornedStart: {
      paddingLeft: 0,
    },
    /* Styles applied to the `input` element if `endAdornment` is provided. */
    inputAdornedEnd: {
      paddingRight: 0,
    },
  };
};

function FilledInput(props) {
  const { classes, ...other } = props;

  return (
    <InputBase
      classes={{
        ...classes,
        root: classNames(classes.root, classes.underline, {}),
        underline: null,
      }}
      {...other}
    />
  );
}

FilledInput.propTypes = {
  /**
   * This property helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it here:
   * https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the input will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the wrapper element.
   */
  className: PropTypes.string,
  /**
   * The default input value, useful when not controlling the component.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * If `true`, the input will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * End `InputAdornment` for this component.
   */
  endAdornment: PropTypes.node,
  /**
   * If `true`, the input will indicate an error. This is normally obtained via context from
   * FormControl.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the input will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * The id of the `input` element.
   */
  id: PropTypes.string,
  /**
   * The component used for the native input.
   * Either a string to use a DOM element or a component.
   */
  inputComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
import * as React from 'react';
import { StandardProps, PropTypes } from '..';
import { InputBaseProps } from '../InputBase';

export interface FilledInputProps extends StandardProps<InputBaseProps, FilledInputClassKey> {}

export type FilledInputClassKey =
  | 'root'
  | 'underline'
  | 'focused'
  | 'disabled'
  | 'adornedStart'
  | 'adornedEnd'
  | 'error'
  | 'multiline'
  | 'input'
  | 'inputMarginDense'
  | 'inputMultiline'
  | 'inputAdornedStart'
  | 'inputAdornedEnd';

declare const FilledInput: React.ComponentType<FilledInputProps>;

export default FilledInput;
import React from 'react';
import { assert } from 'chai';
import { createShallow } from '../test-utils';
import InputBase from '../InputBase';
import FilledInput from './FilledInput';

describe('<FilledInput />', () => {
  let shallow;

  before(() => {
    shallow = createShallow({ untilSelector: 'FilledInput' });
  });

  it('should render a <div />', () => {
    const wrapper = shallow(<FilledInput />);
    assert.strictEqual(wrapper.type(), InputBase);
  });
});
1c1
< Input.propTypes = {
---
> FilledInput.propTypes = {
31,34d30
<    * If `true`, the input will not have an underline.
<    */
<   disableUnderline: PropTypes.bool,
<   /**
131c127
< Input.muiName = 'Input';
---
> FilledInput.muiName = 'Input';
133c129
< export default withStyles(styles, { name: 'MuiInput' })(Input);
---
> export default withStyles(styles, { name: 'MuiFilledInput' })(FilledInput);
1c1
< FilledInput.propTypes = {
---
> OutlinedInput.propTypes = {
60a61,64
>    * The width of the legend.
>    */
>   labelWidth: PropTypes.number.isRequired,
>   /**
73a78,81
>    * If `true`, the outline is notched to accommodate the label.
>    */
>   notched: PropTypes.bool,
>   /**
127c135
< FilledInput.muiName = 'Input';
---
> OutlinedInput.muiName = 'Input';
129c137
< export default withStyles(styles, { name: 'MuiFilledInput' })(FilledInput);
---
> export default withStyles(styles, { name: 'MuiOutlinedInput' })(OutlinedInput);
// @inheritedComponent InputBase

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import InputBase from '../InputBase';
import NotchedOutline from './NotchedOutline';
import withStyles from '../styles/withStyles';

export const styles = theme => {
  return {
    /* Styles applied to the root element. */
    root: {
      position: 'relative',
      '&:hover:not($disabled):not($focused):not($error) $notchedOutline': {
        borderColor: theme.palette.text.primary,
      },
    },
    /* Styles applied to the root element if the component is focused. */
    focused: {},
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {},
    /* Styles applied to the root element if `startAdornment` is provided. */
    adornedStart: {
      paddingLeft: 14,
    },
    /* Styles applied to the root element if `endAdornment` is provided. */
    adornedEnd: {
      paddingRight: 14,
    },
    /* Styles applied to the root element if `error={true}`. */
    error: {},
    /* Styles applied to the root element if `multiline={true}`. */
    multiline: {
      padding: '18.5px 14px',
      // // These values are needed to prevent us from
      // // overrunning the notched outline (including label)
      // paddingTop: 27,
      // paddingBottom: 10,
    },
    /* Styles applied to the `NotchedOutline` element. */
    notchedOutline: {},
    /* Styles applied to the `input` element. */
    input: {
      padding: '18.5px 14px',
    },
    /* Styles applied to the `input` element if `margin="dense"`. */
    inputMarginDense: {
      paddingTop: 15,
      paddingBottom: 15,
    },
    /* Styles applied to the `input` element if `multiline={true}`. */
    inputMultiline: {
      padding: 0,
    },
    /* Styles applied to the `input` element if `startAdornment` is provided. */
    inputAdornedStart: {
      paddingLeft: 0,
    },
    /* Styles applied to the `input` element if `endAdornment` is provided. */
    inputAdornedEnd: {
      paddingRight: 0,
    },
  };
};

function OutlinedInput(props) {
  const { classes, labelWidth, notched, ...other } = props;

~~~

#### 9. bash

~~~
cd /testbed/packages/material-ui/src; cat Input/Input.d.ts InputBase/InputBase.d.ts FormControl/FormControl.d.ts OutlinedInput/NotchedOutline.d.ts; sed -n 420,520p InputBase/InputBase.js; sed -n '/defaultProps/,$p' InputBase/InputBase.js; cat Input/Input.test.js; sed -n 165,370p Select/SelectInput.js
~~~

**Result 9**

~~~
exit code 0, 0.6s
import * as React from 'react';
import { StandardProps, PropTypes } from '..';
import { InputBaseProps } from '../InputBase';

export interface InputProps extends StandardProps<InputBaseProps, InputClassKey> {}

export type InputClassKey =
  | 'root'
  | 'formControl'
  | 'focused'
  | 'disabled'
  | 'underline'
  | 'error'
  | 'multiline'
  | 'fullWidth'
  | 'input'
  | 'inputMarginDense'
  | 'inputMultiline'
  | 'inputType'
  | 'inputTypeSearch';

declare const Input: React.ComponentType<InputProps>;

export default Input;
import * as React from 'react';
import { StandardProps } from '..';

export interface InputBaseProps
  extends StandardProps<
      React.HTMLAttributes<HTMLDivElement>,
      InputBaseClassKey,
      'onChange' | 'onKeyUp' | 'onKeyDown' | 'defaultValue'
    > {
  autoComplete?: string;
  autoFocus?: boolean;
  defaultValue?: string | number;
  disabled?: boolean;
  disableUnderline?: boolean;
  endAdornment?: React.ReactNode;
  error?: boolean;
  fullWidth?: boolean;
  id?: string;
  inputComponent?: React.ReactType<InputBaseComponentProps>;
  inputProps?: InputBaseComponentProps;
  inputRef?: React.Ref<any> | React.RefObject<any>;
  margin?: 'dense';
  multiline?: boolean;
  name?: string;
  placeholder?: string;
  readOnly?: boolean;
  required?: boolean;
  rows?: string | number;
  rowsMax?: string | number;
  startAdornment?: React.ReactNode;
  type?: string;
  value?: Array<string | number | boolean> | string | number | boolean;
  /**
   * `onChange`, `onKeyUp` + `onKeyDown` are applied to the inner `InputComponent`,
   * which by default is an input or textarea. Since these handlers differ from the
   * ones inherited by `React.HTMLAttributes<HTMLDivElement>` we need to omit them.
   *
   * Note that  `blur` and `focus` event handler are applied to the outter `<div>`.
   * So these can just be inherited from the native `<div>`.
   */
  onChange?: React.ChangeEventHandler<HTMLTextAreaElement | HTMLInputElement>;
  onKeyUp?: React.KeyboardEventHandler<HTMLTextAreaElement | HTMLInputElement>;
  onKeyDown?: React.KeyboardEventHandler<HTMLTextAreaElement | HTMLInputElement>;
}

export interface InputBaseComponentProps extends InputBaseProps {
  // Accommodate arbitrary additional props coming from the `inputProps` prop
  [arbitrary: string]: any;
}

export type InputBaseClassKey =
  | 'root'
  | 'formControl'
  | 'focused'
  | 'disabled'
  | 'error'
  | 'multiline'
  | 'fullWidth'
  | 'input'
  | 'inputMarginDense'
  | 'inputDisabled'
  | 'inputMultiline'
  | 'inputType'
  | 'inputTypeSearch';

declare const InputBase: React.ComponentType<InputBaseProps>;

export default InputBase;
import * as React from 'react';
import { StandardProps, PropTypes } from '..';

export interface FormControlProps
  extends StandardProps<React.HtmlHTMLAttributes<HTMLDivElement>, FormControlClassKey> {
  component?: React.ReactType<FormControlProps>;
  disabled?: boolean;
  error?: boolean;
  fullWidth?: boolean;
  margin?: PropTypes.Margin;
  onBlur?: React.EventHandler<any>;
  onFocus?: React.EventHandler<any>;
  required?: boolean;
}

export type FormControlClassKey = 'root' | 'marginNormal' | 'marginDense' | 'fullWidth';

declare const FormControl: React.ComponentType<FormControlProps>;

export default FormControl;
import * as React from 'react';
import { StandardProps, PropTypes } from '..';

export interface NotchedOutlineProps
  extends StandardProps<React.FieldsetHTMLAttributes<HTMLFieldSetElement>, NotchedOutlineClassKey> {
  disabled?: boolean;
  error?: boolean;
  focused?: boolean;
  labelWidth: number;
  notched: boolean;
}

export type NotchedOutlineClassKey = 'root' | 'legend' | 'focused' | 'error' | 'disabled';

declare const NotchedOutline: React.ComponentType<NotchedOutlineProps>;

export default NotchedOutline;
      inputProps = {
        type,
        ...inputProps,
      };
    }

    return (
      <div className={className} onClick={this.handleClick} {...other}>
        {renderPrefix
          ? renderPrefix({
              ...fcs,
              startAdornment,
              focused: this.state.focused,
            })
          : null}
        {startAdornment}
        <InputComponent
          aria-invalid={fcs.error}
          autoComplete={autoComplete}
          autoFocus={autoFocus}
          className={inputClassName}
          defaultValue={defaultValue}
          disabled={fcs.disabled}
          id={id}
          name={name}
          onBlur={this.handleBlur}
          onChange={this.handleChange}
          onFocus={this.handleFocus}
          onKeyDown={onKeyDown}
          onKeyUp={onKeyUp}
          placeholder={placeholder}
          readOnly={readOnly}
          required={fcs.required}
          rows={rows}
          value={value}
          {...inputProps}
        />
        {endAdornment}
      </div>
    );
  }
}

InputBase.propTypes = {
  /**
   * This property helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it here:
   * https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the input will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the wrapper element.
   */
  className: PropTypes.string,
  /**
   * The default input value, useful when not controlling the component.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * If `true`, the input will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * End `InputAdornment` for this component.
   */
  endAdornment: PropTypes.node,
  /**
   * If `true`, the input will indicate an error. This is normally obtained via context from
   * FormControl.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the input will take up the full width of its container.
   */
  fullWidth: PropTypes.bool,
  /**
   * The id of the `input` element.
   */
  id: PropTypes.string,
  /**
   * The component used for the native input.
   * Either a string to use a DOM element or a component.
   */
  inputComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * Attributes applied to the `input` element.
   */
  inputProps: PropTypes.object,
  /**
   * Use that property to pass a ref callback to the native input component.
   */
InputBase.defaultProps = {
  fullWidth: false,
  inputComponent: 'input',
  multiline: false,
  type: 'text',
};

InputBase.contextTypes = {
  muiFormControl: PropTypes.object,
};

InputBase.childContextTypes = {
  muiFormControl: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiInputBase' })(InputBase);
import React from 'react';
import { assert } from 'chai';
import { createShallow } from '../test-utils';
import InputBase from '../InputBase';
import Input from './Input';

describe('<Input />', () => {
  let shallow;

  before(() => {
    shallow = createShallow({ untilSelector: 'Input' });
  });

  it('should render a <div />', () => {
    const wrapper = shallow(<Input />);
    assert.strictEqual(wrapper.type(), InputBase);
  });
});
      MenuProps = {},
      multiple,
      name,
      onBlur,
      onChange,
      onClose,
      onFocus,
      onOpen,
      open: openProp,
      readOnly,
      renderValue,
      required,
      SelectDisplayProps,
      tabIndex: tabIndexProp,
      type = 'hidden',
      value,
      variant,
      ...other
    } = this.props;
    const open = this.isOpenControlled && this.displayRef ? openProp : this.state.open;

    delete other['aria-invalid'];

    let display;
    let displaySingle = '';
    const displayMultiple = [];
    let computeDisplay = false;

    // No need to display any value if the field is empty.
    if (isFilled(this.props) || displayEmpty) {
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

      warning(
        child.type !== React.Fragment,
        [
          "Material-UI: the Select component doesn't accept a Fragment as a child.",
          'Consider providing an array instead.',
        ].join('\n'),
      );

      let selected;

      if (multiple) {
        if (!Array.isArray(value)) {
          throw new Error(
            'Material-UI: the `value` property must be an array ' +
              'when using the `Select` component with `multiple`.',
          );
        }

        selected = value.indexOf(child.props.value) !== -1;
        if (selected && computeDisplay) {
          displayMultiple.push(child.props.children);
        }
      } else {
        selected = value === child.props.value;
        if (selected && computeDisplay) {
          displaySingle = child.props.children;
        }
      }

      return React.cloneElement(child, {
        onClick: this.handleItemClick(child),
        role: 'option',
        selected,
        value: undefined, // The value is most likely not a valid HTML attribute.
        'data-value': child.props.value, // Instead, we provide it as a data attribute.
      });
    });

    if (computeDisplay) {
      display = multiple ? displayMultiple.join(', ') : displaySingle;
    }

    // Avoid performing a layout computation in the render method.
    let menuMinWidth = this.state.menuMinWidth;

    if (!autoWidth && this.isOpenControlled && this.displayRef) {
      menuMinWidth = this.displayRef.clientWidth;
    }

    let tabIndex;
    if (typeof tabIndexProp !== 'undefined') {
      tabIndex = tabIndexProp;
    } else {
      tabIndex = disabled ? null : 0;
    }

    return (
      <div className={classes.root}>
        <div
          className={classNames(
            classes.select,
            classes.selectMenu,
            {
              [classes.disabled]: disabled,
              [classes.filled]: variant === 'filled',
              [classes.outlined]: variant === 'outlined',
            },
            className,
          )}
          ref={this.handleDisplayRef}
          data-mui-test="SelectDisplay"
          aria-pressed={open ? 'true' : 'false'}
          tabIndex={tabIndex}
          role="button"
          aria-owns={open ? `menu-${name || ''}` : null}
          aria-haspopup="true"
          onKeyDown={this.handleKeyDown}
          onBlur={this.handleBlur}
          onClick={disabled || readOnly ? null : this.handleClick}
          onFocus={onFocus}
          {...SelectDisplayProps}
        >
          {/* So the vertical align positioning algorithm quicks in. */}
          {/* eslint-disable-next-line react/no-danger */}
          {display || <span dangerouslySetInnerHTML={{ __html: '&#8203;' }} />}
        </div>
        <input
          value={Array.isArray(value) ? value.join(',') : value}
          name={name}
          ref={this.handleInputRef}
          type={type}
          {...other}
        />
        <IconComponent className={classes.icon} />
        <Menu
          id={`menu-${name || ''}`}
          anchorEl={this.displayRef}
          open={open}
          onClose={this.handleClose}
          {...MenuProps}
          MenuListProps={{
            role: 'listbox',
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
      </div>
    );
  }
}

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
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the select element.
   */
  className: PropTypes.string,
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
  IconComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * Use that property to pass a ref callback to the native select element.
   */
  inputRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * Properties applied to the [`Menu`](/api/menu) element.
   */
  MenuProps: PropTypes.object,
  /**

~~~

#### 10. bash

~~~
cd /testbed; cat docs/src/pages/demos/text-fields/ComposedTextField.js docs/src/pages/demos/selects/SimpleSelect.js
~~~

**Result 10**

~~~
exit code 0, 0.3s
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Input from '@material-ui/core/Input';
import InputLabel from '@material-ui/core/InputLabel';
import FormHelperText from '@material-ui/core/FormHelperText';
import FormControl from '@material-ui/core/FormControl';

const styles = theme => ({
  container: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  formControl: {
    margin: theme.spacing.unit,
  },
});

class ComposedTextField extends React.Component {
  state = {
    name: 'Composed TextField',
  };

  handleChange = event => {
    this.setState({ name: event.target.value });
  };

  render() {
    const { classes } = this.props;

    return (
      <div className={classes.container}>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="name-simple">Name</InputLabel>
          <Input id="name-simple" value={this.state.name} onChange={this.handleChange} />
        </FormControl>
        <FormControl className={classes.formControl} aria-describedby="name-helper-text">
          <InputLabel htmlFor="name-helper">Name</InputLabel>
          <Input id="name-helper" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText id="name-helper-text">Some important helper text</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} disabled>
          <InputLabel htmlFor="name-disabled">Name</InputLabel>
          <Input id="name-disabled" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText>Disabled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} error aria-describedby="name-error-text">
          <InputLabel htmlFor="name-error">Name</InputLabel>
          <Input id="name-error" value={this.state.name} onChange={this.handleChange} />
          <FormHelperText id="name-error-text">Error</FormHelperText>
        </FormControl>
      </div>
    );
  }
}

ComposedTextField.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(ComposedTextField);
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Input from '@material-ui/core/Input';
import InputLabel from '@material-ui/core/InputLabel';
import MenuItem from '@material-ui/core/MenuItem';
import FormHelperText from '@material-ui/core/FormHelperText';
import FormControl from '@material-ui/core/FormControl';
import Select from '@material-ui/core/Select';

const styles = theme => ({
  root: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  formControl: {
    margin: theme.spacing.unit,
    minWidth: 120,
  },
  selectEmpty: {
    marginTop: theme.spacing.unit * 2,
  },
});

class SimpleSelect extends React.Component {
  state = {
    age: '',
    name: 'hai',
  };

  handleChange = event => {
    this.setState({ [event.target.name]: event.target.value });
  };

  render() {
    const { classes } = this.props;

    return (
      <form className={classes.root} autoComplete="off">
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="age-simple">Age</InputLabel>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            inputProps={{
              name: 'age',
              id: 'age-simple',
            }}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="age-helper">Age</InputLabel>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            input={<Input name="age" id="age-helper" />}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Some important helper text</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            displayEmpty
            name="age"
            className={classes.selectEmpty}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Without label</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel shrink htmlFor="age-label-placeholder">
            Age
          </InputLabel>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            input={<Input name="age" id="age-label-placeholder" />}
            displayEmpty
            name="age"
            className={classes.selectEmpty}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Label + placeholder</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} disabled>
          <InputLabel htmlFor="name-disabled">Name</InputLabel>
          <Select
            value={this.state.name}
            onChange={this.handleChange}
            input={<Input name="name" id="name-disabled" />}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value="hai">Hai</MenuItem>
            <MenuItem value="olivier">Olivier</MenuItem>
            <MenuItem value="kevin">Kevin</MenuItem>
          </Select>
          <FormHelperText>Disabled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} error>
          <InputLabel htmlFor="name-error">Name</InputLabel>
          <Select
            value={this.state.name}
            onChange={this.handleChange}
            name="name"
            renderValue={value => `⚠️  - ${value}`}
            input={<Input id="name-error" />}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value="hai">Hai</MenuItem>
            <MenuItem value="olivier">Olivier</MenuItem>
            <MenuItem value="kevin">Kevin</MenuItem>
          </Select>
          <FormHelperText>Error</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="name-readonly">Name</InputLabel>
          <Select
            value={this.state.name}
            onChange={this.handleChange}
            input={<Input name="name" id="name-readonly" readOnly />}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value="hai">Hai</MenuItem>
            <MenuItem value="olivier">Olivier</MenuItem>
            <MenuItem value="kevin">Kevin</MenuItem>
          </Select>
          <FormHelperText>Read only</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="age-auto-width">Age</InputLabel>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            input={<Input name="age" id="age-auto-width" />}
            autoWidth
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Auto width</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            name="age"
            displayEmpty
            className={classes.selectEmpty}
          >
            <MenuItem value="" disabled>
              Placeholder
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Placeholder</FormHelperText>
        </FormControl>
        <FormControl required className={classes.formControl}>
          <InputLabel htmlFor="age-required">Age</InputLabel>
          <Select
            value={this.state.age}
            onChange={this.handleChange}
            name="age"
            inputProps={{
              id: 'age-required',
            }}
            className={classes.selectEmpty}
          >
            <MenuItem value="">
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
          <FormHelperText>Required</FormHelperText>
        </FormControl>
      </form>
    );
  }
}

SimpleSelect.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(SimpleSelect);

~~~

#### 11. bash

~~~
cd /testbed; cat docs/src/pages/demos/selects/NativeSelects.js docs/src/pages/demos/text-fields/Inputs.js; ls packages/material-ui/test/typescript test; cat test/regressions/index.js | head -60; ls test/regressions/tests/{Select,TextField,Input,OutlinedInput}* ; cat docs/src/pages/demos/text-fields/InputAdornments.js pages/api/input-adornment.md pages/api/input-label.md pages/api/form-control.md | grep -n -i variant; git log -3 --format=%H%n%B | head -40; git diff package.json | head -40; cat custom-reporter.js | head -30
~~~

**Result 11**

~~~
exit code 0, 1.3s
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Input from '@material-ui/core/Input';
import InputLabel from '@material-ui/core/InputLabel';
import FormHelperText from '@material-ui/core/FormHelperText';
import FormControl from '@material-ui/core/FormControl';
import Select from '@material-ui/core/Select';
import NativeSelect from '@material-ui/core/NativeSelect';

const styles = theme => ({
  root: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  formControl: {
    margin: theme.spacing.unit,
    minWidth: 120,
  },
  selectEmpty: {
    marginTop: theme.spacing.unit * 2,
  },
});

class NativeSelects extends React.Component {
  state = {
    age: '',
    name: 'hai',
  };

  handleChange = name => event => {
    this.setState({ [name]: event.target.value });
  };

  render() {
    const { classes } = this.props;

    return (
      <div className={classes.root}>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="age-native-simple">Age</InputLabel>
          <Select
            native
            value={this.state.age}
            onChange={this.handleChange('age')}
            inputProps={{
              name: 'age',
              id: 'age-native-simple',
            }}
          >
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </Select>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="age-native-helper">Age</InputLabel>
          <NativeSelect
            value={this.state.age}
            onChange={this.handleChange('age')}
            input={<Input name="age" id="age-native-helper" />}
          >
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Some important helper text</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <NativeSelect
            value={this.state.age}
            onChange={this.handleChange('age')}
            name="age"
            className={classes.selectEmpty}
          >
            <option value="">None</option>
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Without label</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel shrink htmlFor="age-native-label-placeholder">
            Age
          </InputLabel>
          <NativeSelect
            value={this.state.age}
            onChange={this.handleChange('age')}
            input={<Input name="age" id="age-native-label-placeholder" />}
          >
            <option value="">None</option>
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Label + placeholder</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} disabled>
          <InputLabel htmlFor="name-native-disabled">Name</InputLabel>
          <NativeSelect
            value={this.state.name}
            onChange={this.handleChange('name')}
            input={<Input name="name" id="name-native-disabled" />}
          >
            <option value="" />
            <optgroup label="Author">
              <option value="hai">Hai</option>
            </optgroup>
            <optgroup label="Contributors">
              <option value="olivier">Olivier</option>
              <option value="kevin">Kevin</option>
            </optgroup>
          </NativeSelect>
          <FormHelperText>Disabled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl} error>
          <InputLabel htmlFor="name-native-error">Name</InputLabel>
          <NativeSelect
            value={this.state.name}
            onChange={this.handleChange('name')}
            name="name"
            input={<Input id="name-native-error" />}
          >
            <option value="" />
            <optgroup label="Author">
              <option value="hai">Hai</option>
            </optgroup>
            <optgroup label="Contributors">
              <option value="olivier">Olivier</option>
              <option value="kevin">Kevin</option>
            </optgroup>
          </NativeSelect>
          <FormHelperText>Error</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <InputLabel htmlFor="uncontrolled-native">Name</InputLabel>
          <NativeSelect defaultValue={30} input={<Input name="name" id="uncontrolled-native" />}>
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Uncontrolled</FormHelperText>
        </FormControl>
        <FormControl className={classes.formControl}>
          <NativeSelect
            className={classes.selectEmpty}
            value={this.state.age}
            name="age"
            onChange={this.handleChange('age')}
          >
            <option value="" disabled>
              Placeholder
            </option>
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </NativeSelect>
          <FormHelperText>Placeholder</FormHelperText>
        </FormControl>
        <FormControl required className={classes.formControl}>
          <InputLabel htmlFor="age-native-required">Age</InputLabel>
          <Select
            native
            value={this.state.age}
            onChange={this.handleChange('age')}
            name="age"
            inputProps={{
              id: 'age-native-required',
            }}
          >
            <option value="" />
            <option value={10}>Ten</option>
            <option value={20}>Twenty</option>
            <option value={30}>Thirty</option>
          </Select>
          <FormHelperText>Required</FormHelperText>
        </FormControl>
      </div>
    );
  }
}

NativeSelects.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(NativeSelects);
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Input from '@material-ui/core/Input';

const styles = theme => ({
  container: {
    display: 'flex',
    flexWrap: 'wrap',
  },
  input: {
    margin: theme.spacing.unit,
  },
});

function Inputs(props) {
  const { classes } = props;
  return (
    <div className={classes.container}>
      <Input
        defaultValue="Hello world"
        className={classes.input}
        inputProps={{
          'aria-label': 'Description',
        }}
      />
      <Input
        placeholder="Placeholder"
        className={classes.input}
        inputProps={{
          'aria-label': 'Description',
        }}
      />
      <Input
        value="Disabled"
        className={classes.input}
        disabled
        inputProps={{
          'aria-label': 'Description',
        }}
      />
      <Input
        defaultValue="Error"
        className={classes.input}
        error
        inputProps={{
          'aria-label': 'Description',
        }}
      />
    </div>
  );
}

Inputs.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(Inputs);
packages/material-ui/test/typescript:
colors.spec.ts
components.spec.tsx
styles.spec.tsx
stylingComparison.spec.tsx

test:
README.md
docs-regressions-before.png
docs-regressions-diff.png
karma.conf.js
karma.tests.js
mocha.opts
regressions
utils
vrtest.config.js
import React from 'react';
import ReactDOM from 'react-dom';
import vrtest from 'vrtest/client';
import webfontloader from 'webfontloader';
import TestViewer from './TestViewer';

// Get all the tests specifically written for preventing regressions.
const requireRegression = require.context('./tests', true, /js$/);
const regressions = requireRegression.keys().reduce((res, path) => {
  const [suite, name] = path
    .replace('./', '')
    .replace('.js', '')
    .split('/');
  res.push({
    path,
    suite: `regression-${suite}`,
    name,
    case: requireRegression(path).default,
  });
  return res;
}, []);

const blacklistSuite = [
  // Flaky
  'docs-demos-progress',
  'docs-discover-more-team', // GitHub images

  // Needs interaction
  'docs-demos-dialogs',
  'docs-demos-menus',
  'docs-demos-tooltips',
  'docs-utils-transitions',

  // Less important
  'docs-layouts',
  'docs-page-layout-examples-album',
  'docs-page-layout-examples-blog',
  'docs-page-layout-examples-checkout',
  'docs-page-layout-examples-dashboard',
  'docs-page-layout-examples-pricing',
  'docs-page-layout-examples-sign-in',

  // Useless
  'docs-', // Home
  'docs-discover-more-showcase',
  'docs-guides',
  'docs-premium-themes',
  'docs-style-color', // non important demo
  'docs-versions',
];

const blacklistFilename = [
  'docs-demos-drawers/tileData.png', // no component
  'docs-demos-grid-list/tileData.png', // no component
  'docs-getting-started-usage/Usage.png', // codesandbox iframe
];

// Also use some of the demos to avoid code duplication.
const requireDemos = require.context('docs/src/pages', true, /js$/);
const demos = requireDemos.keys().reduce((res, path) => {
/usr/bin/ls: cannot access 'test/regressions/tests/OutlinedInput*': No such file or directory
test/regressions/tests/Input:
InputLabels.js
InputSearch.js
Inputs.js

test/regressions/tests/Select:
SelectAlignment.js
SelectOverflow.js

test/regressions/tests/TextField:
TextFieldError.js
TextFieldMargin.js
TextFieldMultiline.js
TextFieldRequired.js
172:| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'standard'&nbsp;&#124;<br>&nbsp;'outlined'&nbsp;&#124;<br>&nbsp;'filled'<br> |   | The variant to use. |
185:| <span class="prop-name">filled</span> | Styles applied to the root element if `variant="filled"`
232:| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'standard'&nbsp;&#124;<br>&nbsp;'outlined'&nbsp;&#124;<br>&nbsp;'filled'<br> |   | The variant to use. |
249:| <span class="prop-name">filled</span> | Styles applied to the root element if `variant="filled"`.
250:| <span class="prop-name">outlined</span> | Styles applied to the root element if `variant="outlined"`.
305:| <span class="prop-name">variant</span> | <span class="prop-type">enum:&nbsp;'standard'&nbsp;&#124;<br>&nbsp;'outlined'&nbsp;&#124;<br>&nbsp;'filled'<br> | <span class="prop-default">'standard'</span> | The variant to use. |
ea462822d9881478efcf08829a60e3ff818f5d2d
[docs] Fix IconButton Snackbar demos (#12964)

* Remove styles for IconButton

* Prettify the changes

* keep the height invariant

3204104bbe75a05997d7b5245a43bacc2fd30fb5
[docs] Add Emotion to style interoperability guide (#12966)

* [docs] Add Emotion to style interoperability guide

* Add note on controlling priority to React Emotion section

* Remove extra spaces

* let's merge

72a7d2f57f9516070e552092ea30addcc2e391e9
[docs] Glamorous is deprecated for emotion (#12963)


diff --git a/package.json b/package.json
index b5563268d..01d05b8fb 100644
--- a/package.json
+++ b/package.json
@@ -68,8 +68,14 @@
     "@babel/preset-env": "7.0.0",
     "@babel/preset-react": "7.0.0",
     "@babel/register": "7.0.0",
+    "@types/chai": "^5.2.3",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.3.14",
+    "@types/react-dom": "^19.2.3",
+    "@types/sinon": "^21.0.0",
     "argos-cli": "^0.0.9",
     "autoprefixer": "^9.0.0",
     "autosuggest-highlight": "^3.1.1",
var mocha = require("mocha");
var path = require("path");
function CustomReporter(runner) {
  mocha.reporters.Base.call(this, runner);
  var tests = [];
  var failures = [];
  runner.on("test end", function(test) {
    var fullTitle = test.fullTitle();
    var functionName = test.fn ? test.fn.toString().match(/^function\s*([^\s(]+)/m) : null;
    var testInfo = {
      title: test.title,
      file: path.relative(process.cwd(), test.file),
      suite: test.parent.title,
      fullTitle: fullTitle,
      functionName: functionName ? functionName[1] : "anonymous",
      status: test.state || "pending",
      duration: test.duration
    };
    if (test.err) {
      testInfo.error = {
        message: test.err.message,
        stack: test.err.stack
      };
    }
    tests.push(testInfo);
    if (test.state === "failed") {
      failures.push(testInfo);
    }
  });
  runner.on("end", function() {

~~~

#### 12. bash

~~~
cd /testbed; cat packages/material-ui/src/OutlinedInput/NotchedOutline.test.js; sed -n 85,150p packages/material-ui/src/TextField/TextField.test.js; grep -rnE "labelWidth|0\.75" docs/src pages packages/*/src test/regressions --include=*.js --include=*.md --include=*.tsx --include=*.ts | grep -v node_modules; cat test/mocha.opts; grep -nE "FormControl|InputAdornment|InputLabel|TextField|OutlinedInput" packages/material-ui/test/typescript/components.spec.tsx; ls tsconfig.json packages/material-ui/tsconfig* ; grep -n '"scripts"' -A12 packages/material-ui/package.json; cat pages/api/{outlined-input,form-control}.md | grep -nE "labelWidth|notched"; grep -rn "Inputs\b" docs/src/pages/demos/text-fields/text-fields.md pages/demos/text-fields.js
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{TextField,OutlinedInput,Select,NativeSelect}/*.test.js 2>&1 | tail -30; cat tsconfig.json; (time npx tsc -p tsconfig.json --noEmit) 2>&1 | tail -25; cat pages/demos/text-fields.js | head -40; grep -rn \"ReactDOM\\|findDOMNode\" docs/src/pages -l | head",
 "timeout_s": 400
}
~~~

**Result 12**

~~~
exit code 0, 1.5s
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import NotchedOutline from './NotchedOutline';

describe('<NotchedOutline />', () => {
  let shallow;
  let classes;
  const theme = {
    direction: 'ltr',
  };
  const defaultProps = {
    labelWidth: 36,
    notched: true,
  };

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<NotchedOutline {...defaultProps} />);
  });

  it('should be a fieldset', () => {
    const wrapper = shallow(<NotchedOutline {...defaultProps} />);
    assert.strictEqual(wrapper.name(), 'fieldset');
    assert.strictEqual(wrapper.props()['aria-hidden'], true);
    assert.strictEqual(wrapper.children().length, 1);
    assert.strictEqual(wrapper.childAt(0).name(), 'legend');
  });

  it('should pass props', () => {
    const wrapper = shallow(
      <NotchedOutline
        {...defaultProps}
        className="notched-outline"
        style={{
          width: 17,
        }}
      />,
    );

    // Ensure that these overrides are properly spread
    assert.notStrictEqual(wrapper.props().style, 17);
    assert.strictEqual(wrapper.hasClass('notched-outline'), true);
    const legend = wrapper.find('legend');
    assert.strictEqual(legend.hasClass(classes.legend), true);
  });

  it('should set alignment rtl', () => {
    const wrapper1 = shallow(<NotchedOutline {...defaultProps} theme={theme} />);
    assert.deepEqual(wrapper1.props().style, { paddingLeft: 8 });
    assert.deepEqual(wrapper1.childAt(0).props().style, { width: 36 });

    const wrapper2 = shallow(
      <NotchedOutline
        {...defaultProps}
        theme={{
          ...theme,
          direction: 'rtl',
        }}
      />,
    );
    assert.deepEqual(wrapper2.props().style, { paddingRight: 8 });
    assert.deepEqual(wrapper2.childAt(0).props().style, { width: 36 });
  });
});
        assert.strictEqual(wrapper.children().length, 2);
      });

      it('should apply the className to the FormHelperText', () => {
        wrapper.setProps({ FormHelperTextProps: { className: 'foo' } });
        assert.strictEqual(wrapper.childAt(1).hasClass('foo'), true);
      });

      it('should have an Input as the first child', () => {
        assert.strictEqual(wrapper.childAt(0).type(), Input);
        assert.strictEqual(wrapper.childAt(1).type(), FormHelperText);
      });
    });

    describe('with an outline', () => {
      it('should set outline props', () => {
        wrapper = shallow(<TextField variant="outlined" />);
        assert.strictEqual(wrapper.props().variant, 'outlined');
        assert.strictEqual(
          wrapper.find('WithStyles(OutlinedInput)').props().labelWidth,
          wrapper.instance().inputLabelNode ? wrapper.instance().inputLabelNode.offsetWidth : 0,
        );
      });

      it('should set shrink prop on outline from label', () => {
        wrapper = shallow(<TextField variant="outlined" InputLabelProps={{ shrink: true }} />);
        assert.strictEqual(wrapper.find('WithStyles(OutlinedInput)').props().notched, true);
      });
    });

    describe('prop: InputProps', () => {
      it('should apply additional properties to the Input component', () => {
        wrapper.setProps({ InputProps: { inputClassName: 'fullWidth' } });
        assert.strictEqual(wrapper.find(Input).props().inputClassName, 'fullWidth');
      });
    });
  });

  describe('prop: InputProps', () => {
    it('should apply additional properties to the Input component', () => {
      const wrapper = mount(<TextField InputProps={{ readOnly: true }} />);
      assert.strictEqual(wrapper.find('input').props().readOnly, true);
    });
  });

  describe('prop: select', () => {
    it('should be able to render a select as expected', () => {
      const currencies = [{ value: 'USD', label: '$' }, { value: 'BTC', label: '฿' }];

      const wrapper = shallow(
        <TextField select SelectProps={{ native: true }}>
          {currencies.map(option => (
            <option key={option.value} value={option.value}>
              {option.label}
            </option>
          ))}
        </TextField>,
      );
      assert.strictEqual(wrapper.childAt(0).type(), Select);
      assert.strictEqual(wrapper.childAt(0).props().input.type, Input);
      assert.strictEqual(
        wrapper
          .childAt(0)
          .children()
          .every('option'),
        true,
pages/api/outlined-input.md:35:| <span class="prop-name required">labelWidth *</span> | <span class="prop-type">number |   | The width of the legend. |
packages/material-ui-icons/src/AlarmOff.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0z" /><path d="M12 6c3.87 0 7 3.13 7 7 0 .84-.16 1.65-.43 2.4l1.52 1.52c.58-1.19.91-2.51.91-3.92 0-4.97-4.03-9-9-9-1.41 0-2.73.33-3.92.91L9.6 6.43C10.35 6.16 11.16 6 12 6zm10-.28l-4.6-3.86-1.29 1.53 4.6 3.86L22 5.72zM2.92 2.29L1.65 3.57 2.98 4.9l-1.11.93 1.42 1.42 1.11-.94.8.8C3.83 8.69 3 10.75 3 13c0 4.97 4.02 9 9 9 2.25 0 4.31-.83 5.89-2.2l2.2 2.2 1.27-1.27L3.89 3.27l-.97-.98zm13.55 16.1C15.26 19.39 13.7 20 12 20c-3.87 0-7-3.13-7-7 0-1.7.61-3.26 1.61-4.47l9.86 9.86zM8.02 3.28L6.6 1.86l-.86.71 1.42 1.42.86-.71z" /></React.Fragment>
packages/material-ui-icons/src/AlarmOffRounded.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M10.04 6.29C10.66 6.11 11.32 6 12 6c3.86 0 7 3.14 7 7 0 .68-.11 1.34-.29 1.96l1.56 1.56c.47-1.08.73-2.27.73-3.52 0-4.97-4.03-9-9-9-1.25 0-2.44.26-3.53.72l1.57 1.57zM3.71 2.79c-.38-.38-1-.38-1.39 0l-.02.03c-.39.39-.39 1.01 0 1.39l.68.68-.17.14c-.42.34-.47.96-.13 1.38l.03.03c.35.42.96.47 1.38.12l.31-.25.8.8C3.83 8.69 3 10.75 3 13c0 4.97 4.03 9 9 9 2.25 0 4.31-.83 5.89-2.2l1.41 1.41c.38.38 1 .38 1.39 0l.03-.03c.38-.38.38-1 0-1.39l-17.01-17zM12 20c-3.86 0-7-3.14-7-7 0-1.7.61-3.26 1.62-4.47l9.85 9.85C15.26 19.39 13.7 20 12 20zM19.91 6.56c.42.35 1.03.29 1.38-.12l.03-.03c.35-.42.29-1.03-.12-1.38l-3.1-2.59c-.42-.35-1.03-.29-1.38.12l-.03.03c-.35.42-.29 1.03.12 1.38
...[528 characters omitted]...
.64-4.39-3.98-4.39H7.23c-2.87 0-5.44 2.1-5.71 4.96-.3 3.29 2.26 6.04 5.48 6.04h10.75c.41 0 .75-.34.75-.75s-.34-.75-.75-.75z" /></React.Fragment>
packages/material-ui-icons/src/EjectRounded.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M6 17h12c.55 0 1 .45 1 1s-.45 1-1 1H6c-.55 0-1-.45-1-1s.45-1 1-1zm5.17-10.75l-4.8 7.2c-.45.66.03 1.55.83 1.55h9.6c.8 0 1.28-.89.83-1.55l-4.8-7.2c-.39-.6-1.27-.6-1.66 0z" /></g></React.Fragment>
packages/material-ui-icons/src/AlarmOffOutlined.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M10.04 6.29C10.66 6.11 11.32 6 12 6c3.86 0 7 3.14 7 7 0 .68-.11 1.34-.29 1.96l1.56 1.56c.47-1.08.73-2.27.73-3.52 0-4.97-4.03-9-9-9-1.25 0-2.44.26-3.53.72l1.57 1.57zM17.3365 1.811l4.6074 3.8436-1.2812 1.5358-4.6074-3.8436zM3.02 2.1L1.61 3.51l1.37 1.37-.92.77 1.28 1.54 1.06-.88.8.8C3.83 8.69 3 10.75 3 13c0 4.97 4.03 9 9 9 2.25 0 4.31-.83 5.89-2.2l2.1 2.1 1.41-1.41L3.02 2.1zM12 20c-3.86 0-7-3.14-7-7 0-1.7.61-3.26 1.62-4.47l9.85 9.85C15.26 19.39 13.7 20 12 20zM7.48 3.73l.46-.38-1.28-1.54-.6.5z" /></g></React.Fragment>
packages/material-ui-icons/src/HttpRounded.js:5:  <React.Fragment><path fill="none" d="M24 24H0V0h24v24z" opacity=".87" /><path d="M4.5 11h-2V9.75c0-.41-.34-.75-.75-.75S1 9.34 1 9.75v4.5c0 .41.34.75.75.75s.75-.34.75-.75V12.5h2v1.75c0 .41.34.75.75.75s.75-.34.75-.75v-4.5C6 9.34 5.66 9 5.25 9s-.75.34-.75.75V11zm3.25-.5h.75v3.75c0 .41.34.75.75.75s.75-.34.75-.75V10.5h.75c.41 0 .75-.34.75-.75S11.16 9 10.75 9h-3c-.41 0-.75.34-.75.75s.34.75.75.75zm5.5 0H14v3.75c0 .41.34.75.75.75s.75-.34.75-.75V10.5h.75c.41 0 .75-.34.75-.75S16.66 9 16.25 9h-3c-.41 0-.75.34-.75.75s.34.75.75.75zM21.5 9H19c-.55 0-1 .45-1 1v4.25c0 .41.34.75.75.75s.75-.34.75-.75V13h2c.83 0 1.5-.68 1.5-1.5v-1c0-.82-.67-1.5-1.5-1.5zm0 2.5h-2v-1h2v1z" /></React.Fragment>
packages/material-ui-icons/src/AccessibilityNewRounded.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M20.75 6.99c-.14-.55-.69-.87-1.24-.75-2.38.53-5.03.76-7.51.76s-5.13-.23-7.51-.76c-.55-.12-1.1.2-1.24.75-.14.56.2 1.13.75 1.26 1.61.36 3.35.61 5 .75v12c0 .55.45 1 1 1s1-.45 1-1v-5h2v5c0 .55.45 1 1 1s1-.45 1-1V9c1.65-.14 3.39-.39 4.99-.75.56-.13.9-.7.76-1.26zM12 6c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2z" /></g></React.Fragment>
packages/material-ui-icons/src/Brightness3Rounded.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M18.87 10.37c-.75-4.76-5-8.35-9.82-8.37-.49 0-.97.03-1.44.1-.5.07-.6.73-.14.96C10.75 4.69 13 8.08 13 12s-2.25 7.31-5.53 8.95c-.45.23-.36.89.14.96.47.06.95.09 1.44.09 4.82-.02 9.07-3.61 9.82-8.37.09-.55.11-1.09.11-1.63 0-.54-.02-1.08-.11-1.63z" /></g></React.Fragment>
packages/material-ui-icons/src/AlarmOffTwoTone.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M10.04 6.29C10.66 6.11 11.32 6 12 6c3.86 0 7 3.14 7 7 0 .68-.11 1.34-.29 1.96l1.56 1.56c.47-1.08.73-2.27.73-3.52 0-4.97-4.03-9-9-9-1.25 0-2.44.26-3.53.72l1.57 1.57zM17.3365 1.811l4.6074 3.8436-1.2812 1.5358-4.6074-3.8436zM19.24 18.32l-1.43-1.43-9.7-9.7-1.43-1.43-.74-.74L4.52 3.6l-1.5-1.5-1.41 1.41 1.37 1.37-.92.77 1.28 1.54 1.06-.88.8.8C3.83 8.69 3 10.75 3 13c0 4.97 4.03 9 9 9 2.25 0 4.31-.83 5.89-2.2l2.1 2.1 1.41-1.41-2.16-2.17zM12 20c-3.86 0-7-3.14-7-7 0-1.7.61-3.26 1.62-4.47l9.85 9.85C15.26 19.39 13.7 20 12 20zM7.48 3.73l.46-.38-1.28-1.54-.6.5z" /></g></React.Fragment>
packages/material-ui-icons/src/AlarmOffSharp.js:5:  <React.Fragment><path fill="none" d="M0 0h24v24H0V0z" /><g><path d="M10.04 6.29C10.66 6.11 11.32 6 12 6c3.86 0 7 3.14 7 7 0 .68-.11 1.34-.29 1.96l1.56 1.56c.47-1.08.73-2.27.73-3.52 0-4.97-4.03-9-9-9-1.25 0-2.44.26-3.53.72l1.57 1.57zM17.3365 1.811l4.6074 3.8436-1.2812 1.5358-4.6074-3.8436zM3.02 2.1L1.61 3.51l1.37 1.37-.92.77 1.28 1.54 1.06-.88.8.8C3.83 8.69 3 10.75 3 13c0 4.97 4.03 9 9 9 2.25 0 4.31-.83 5.89-2.2l2.1 2.1 1.41-1.41L3.02 2.1zM12 20c-3.86 0-7-3.14-7-7 0-1.7.61-3.26 1.62-4.47l9.85 9.85C15.26 19.39 13.7 20 12 20zM7.48 3.73l.46-.38-1.28-1.54-.6.5z" /></g></React.Fragment>
packages/material-ui/src/InputLabel/InputLabel.js:30:    transform: 'translate(0, 1.5px) scale(0.75)',
packages/material-ui/src/InputLabel/InputLabel.js:52:      transform: 'translate(12px, 10px) scale(0.75)',
packages/material-ui/src/InputLabel/InputLabel.js:54:        transform: 'translate(12px, 7px) scale(0.75)',
packages/material-ui/src/InputLabel/InputLabel.js:67:      transform: 'translate(14px, -6px) scale(0.75)',
packages/material-ui/src/OutlinedInput/OutlinedInput.js:68:  const { classes, labelWidth, notched, ...other } = props;
packages/material-ui/src/OutlinedInput/OutlinedInput.js:78:          labelWidth={labelWidth}
packages/material-ui/src/OutlinedInput/OutlinedInput.js:158:  labelWidth: PropTypes.number.isRequired,
packages/material-ui/src/OutlinedInput/NotchedOutline.d.ts:9:  labelWidth: number;
packages/material-ui/src/OutlinedInput/OutlinedInput.test.js:22:    const wrapper = shallow(<OutlinedInput labelWidth={0} />);
packages/material-ui/src/OutlinedInput/OutlinedInput.test.js:27:    const wrapper = mount(<OutlinedInput labelWidth={0} />);
packages/material-ui/src/OutlinedInput/OutlinedInput.d.ts:7:  labelWidth: number;
packages/material-ui/src/OutlinedInput/NotchedOutline.js:75:    labelWidth,
packages/material-ui/src/OutlinedInput/NotchedOutline.js:88:        [`padding${capitalize(align)}`]: 8 + (notched ? 0 : labelWidth / 2),
packages/material-ui/src/OutlinedInput/NotchedOutline.js:108:          width: notched ? labelWidth : 0.01,
packages/material-ui/src/OutlinedInput/NotchedOutline.js:140:  labelWidth: PropTypes.number.isRequired,
packages/material-ui/src/OutlinedInput/NotchedOutline.test.js:13:    labelWidth: 36,
packages/material-ui/src/Grow/Grow.js:96:    node.style.transform = getScale(0.75);
packages/material-ui/src/Grow/Grow.js:130:              transform: getScale(0.75),
packages/material-ui/src/Grow/Grow.test.js:116:          'scale(0.75, 0.5625)',
packages/material-ui/src/TextField/TextField.test.js:104:          wrapper.find('WithStyles(OutlinedInput)').props().labelWidth,
packages/material-ui/src/TextField/TextField.js:112:      InputMore.labelWidth = this.labelNode ? this.labelNode.offsetWidth * 0.75 + 8 : 0;
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
31:  FormControlLabel,
39:  InputAdornment,
40:  InputLabel,
67:  TextField,
510:      <FormControlLabel
516:      <FormControlLabel
522:      <FormControlLabel control={<Checkbox value="checkedC" />} label="Option C" />
523:      <FormControlLabel disabled control={<Checkbox value="checkedD" />} label="Disabled" />
524:      <FormControlLabel disabled control={<Checkbox checked value="checkedE" />} label="Disabled" />
525:      <FormControlLabel
530:      <FormControlLabel
777:const TextFieldTest = () => (
779:    <TextField id="name" label="Name" value={'Alice'} />
780:    <TextField id="name" label={<strong>Name</strong>} value={'Alice'} />
781:    <TextField
787:    <TextField id="name" label="Name" value={'Alice'} InputProps={{ classes: { root: 'foo' } }} />
788:    <TextField
814:const InputAdornmentTest = () => <InputAdornment position="end" onClick={() => alert('Hello')} />;
862:const InputLabelTest = () => (
863:  <InputLabel
/usr/bin/ls: cannot access 'packages/material-ui/tsconfig*': No such file or directory
tsconfig.json
22:  "scripts": {
23-    "prebuild": "rimraf build",
24-    "build:es2015": "cross-env NODE_ENV=production babel --config-file ../../babel.config.js ./src --out-dir ./build --ignore *.test.js",
25-    "build:es2015modules": "cross-env NODE_ENV=production BABEL_ENV=modules babel --config-file ../../babel.config.js ./src/index.js --out-file ./build/index.es.js",
26-    "build:es": "cross-env NODE_ENV=production BABEL_ENV=es babel --config-file ../../babel.config.js ./src --out-dir ./build/es --ignore *.test.js",
27-    "build:umd": "cross-env BABEL_ENV=production-umd rollup -c scripts/rollup.config.js",
28-    "build:copy-files": "babel-node --config-file ../../babel.config.js ./scripts/copy-files.js",
29-    "build": "yarn build:es2015 && yarn build:es2015modules && yarn build:es && yarn build:umd && yarn build:copy-files",
30-    "release": "yarn build && npm publish build"
31-  },
32-  "peerDependencies": {
33-    "react": "^16.3.0",
34-    "react-dom": "^16.3.0"
35:| <span class="prop-name required">labelWidth *</span> | <span class="prop-type">number |   | The width of the legend. |
39:| <span class="prop-name">notched</span> | <span class="prop-type">bool |   | If `true`, the outline is notched to accommodate the label. |
67:| <span class="prop-name">notchedOutline</span> | Styles applied to the `NotchedOutline` element.
docs/src/pages/demos/text-fields/text-fields.md:40:## Inputs
docs/src/pages/demos/text-fields/text-fields.md:42:{{"demo": "pages/demos/text-fields/Inputs.js"}}
docs/src/pages/demos/text-fields/text-fields.md:75:{{"demo": "pages/demos/text-fields/FormattedInputs.js"}}
docs/src/pages/demos/text-fields/text-fields.md:82:{{"demo": "pages/demos/text-fields/CustomizedInputs.js"}}
pages/demos/text-fields.js:67:        'pages/demos/text-fields/Inputs.js': {
pages/demos/text-fields.js:68:          js: require('docs/src/pages/demos/text-fields/Inputs').default,
pages/demos/text-fields.js:71:  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/Inputs'), 'utf8')
pages/demos/text-fields.js:74:        'pages/demos/text-fields/FormattedInputs.js': {
pages/demos/text-fields.js:75:          js: require('docs/src/pages/demos/text-fields/FormattedInputs').default,
pages/demos/text-fields.js:78:  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/FormattedInputs'), 'utf8')
pages/demos/text-fields.js:81:        'pages/demos/text-fields/CustomizedInputs.js': {
pages/demos/text-fields.js:82:          js: require('docs/src/pages/demos/text-fields/CustomizedInputs').default,
pages/demos/text-fields.js:85:  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/CustomizedInputs'), 'utf8')

~~~

**Result 13**

~~~
exit code 0, 35.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․

  60 passing (3s)

{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5",
    "lib": ["es6", "dom"],
    "jsx": "react",
    "moduleResolution": "node",
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "noEmit": true,
    "experimentalDecorators": true,
    "baseUrl": "./packages",
    "paths": {
      "@material-ui/core": ["./material-ui/src"],
      "@material-ui/core/*": ["./material-ui/src/*"],
      "@material-ui/lab": ["./material-ui-lab/src"],
      "@material-ui/lab/*": ["./material-ui-lab/src/*"]
    }
  },
}
node_modules/@types/sinon/index.d.ts(1267,115): error TS1005: '(' expected.
node_modules/@types/sinon/index.d.ts(1271,22): error TS1005: ';' expected.
node_modules/@types/sinon/index.d.ts(1271,30): error TS1128: Declaration or statement expected.
node_modules/@types/sinon/index.d.ts(1271,43): error TS1011: An element access expression should take an argument.
node_modules/@types/sinon/index.d.ts(1271,51): error TS1011: An element access expression should take an argument.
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

real	0m13.744s
user	0m12.889s
sys	0m2.553s
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';
import markdown from 'docs/src/pages/demos/text-fields/text-fields.md';

function Page() {
  return (
    <MarkdownDocs
      markdown={markdown}
      demos={{
        'pages/demos/text-fields/TextFields.js': {
          js: require('docs/src/pages/demos/text-fields/TextFields').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/TextFields'), 'utf8')
`,
        },
        'pages/demos/text-fields/FilledTextFields.js': {
          js: require('docs/src/pages/demos/text-fields/FilledTextFields').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/FilledTextFields'), 'utf8')
`,
        },
        'pages/demos/text-fields/OutlinedTextFields.js': {
          js: require('docs/src/pages/demos/text-fields/OutlinedTextFields').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/OutlinedTextFields'), 'utf8')
`,
        },
        'pages/demos/text-fields/ComposedTextField.js': {
          js: require('docs/src/pages/demos/text-fields/ComposedTextField').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/text-fields/ComposedTextField'), 'utf8')
`,
        },
        'pages/demos/text-fields/TextFieldMargins.js': {
          js: require('docs/src/pages/demos/text-fields/TextFieldMargins').default,
docs/src/pages/getting-started/usage/usage.md
docs/src/pages/guides/server-rendering/server-rendering.md

~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; grep -nE \"FilledInput|OutlinedInput|InputBase|InputLabel'\" packages/material-ui/src/index.{js,d.ts} packages/material-ui/src/styles/overrides.d.ts; sed -n 1,75p packages/material-ui/test/typescript/components.spec.tsx; sed -n 810,875p packages/material-ui/test/typescript/components.spec.tsx; npx tsc -p tsconfig.json --noEmit --types node 2>&1 | grep -v \"^ \" | cut -c1-180 | awk -F'(' '{print $1}' | sort | uniq -c | head -20; sed -n 95,130p pages/demos/text-fields.js; sed -n 1,30p pages/demos/selects.js",
 "timeout_s": 200
}
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.test.js",
 "old": "    assert.strictEqual(wrapper.find(NotchedOutline).length, 1);\n  });\n",
 "new": "    assert.strictEqual(wrapper.find(NotchedOutline).length, 1);\n  });\n\n  describe('prop: labelWidth', () => {\n    it('should notch the outline for the shrunk label', () => {\n      const wrapper = mount(<OutlinedInput labelWidth={36} notched />);\n      // The label is scaled by 0.75 when shrunk, 8px are added for the spacing.\n      assert.strictEqual(wrapper.find('legend').props().style.width, 35);\n    });\n\n    it('should not notch the outline without a label', () => {\n      const wrapper = mount(<OutlinedInput labelWidth={0} notched />);\n      assert.strictEqual(wrapper.find('legend').props().style.width, 0);\n    });\n  });\n\n  it('should render the same outline when composed as with a TextField', () => {\n    const composed = mount(\n      <FormControl variant=\"outlined\">\n        <InputLabel>Name</InputLabel>\n        <OutlinedInput labelWidth={36} value=\"foo\" />\n      </FormControl>,\n    );\n    const textField = mount(\n      <TextField\n        label=\"Name\"\n        variant=\"outlined\"\n        value=\"foo\"\n        onChange={() => {}}\n        InputProps={{ labelWidth: 36 }}\n      />,\n    );\n    assert.strictEqual(composed.find('legend').props().style.width, 35);\n    assert.strictEqual(\n      composed.find('fieldset').html(),\n      textField.find('fieldset').html(),\n    );\n  });\n"
}
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.test.js",
 "old": "import InputBase from '../InputBase';\n",
 "new": "import FormControl from '../FormControl';\nimport InputBase from '../InputBase';\nimport InputLabel from '../InputLabel';\nimport TextField from '../TextField';\n"
}
~~~

**Result 14**

~~~
exit code 0, 7.3s
packages/material-ui/src/index.js:46:export { default as FilledInput } from './FilledInput';
packages/material-ui/src/index.js:62:export { default as InputBase } from './InputBase';
packages/material-ui/src/index.js:63:export { default as InputLabel } from './InputLabel';
packages/material-ui/src/index.js:79:export { default as OutlinedInput } from './OutlinedInput';
packages/material-ui/src/index.d.ts:138:export { default as FilledInput } from './FilledInput';
packages/material-ui/src/index.d.ts:154:export { default as InputBase } from './InputBase';
packages/material-ui/src/index.d.ts:155:export { default as InputLabel } from './InputLabel';
packages/material-ui/src/index.d.ts:171:export { default as OutlinedInput } from './OutlinedInput';
packages/material-ui/src/styles/overrides.d.ts:30:import { FilledInputClassKey } from '../FilledInput';
packages/material-ui/src/styles/overrides.d.ts:43:import { InputBaseClassKey } from '../InputBase';
packages/material-ui/src/styles/overrides.d.ts:45:import { InputLabelClassKey } from '../InputLabel';
packages/material-ui/src/styles/overrides.d.ts:60:import { OutlinedInputClassKey } from '../OutlinedInput';
packages/material-ui/src/styles/overrides.d.ts:128:  MuiFilledInput: FilledInputClassKey;
packages/material-ui/src/styles/overrides.d.ts:142:  MuiInputBase: InputBaseClassKey;
packages/material-ui/src/styles/overrides.d.ts:157:  MuiOutlinedInput: OutlinedInputClassKey;
import * as React from 'react';
import {
  AppBar,
  Avatar,
  Backdrop,
  Badge,
  BottomNavigation,
  BottomNavigationAction,
  Button,
  Card,
  CardActions,
  CardContent,
  CardHeader,
  CardMedia,
  Checkbox,
  Chip,
  CircularProgress,
  ClickAwayListener,
  Collapse,
  Dialog,
  DialogTitle,
  DialogContent,
  DialogContentText,
  Divider,
  Drawer,
  ExpansionPanel,
  ExpansionPanelActions,
  ExpansionPanelDetails,
  ExpansionPanelSummary,
  Fade,
  FormControlLabel,
  FormGroup,
  Grid,
  GridList,
  GridListTile,
  Grow,
  IconButton,
  Input,
  InputAdornment,
  InputLabel,
  LinearProgress,
  List,
  ListItem,
  ListItemAvatar,
  ListItemIcon,
  ListItemSecondaryAction,
  ListItemText,
  Menu,
  MenuItem,
  MobileStepper,
  Paper,
  Popover,
  Select,
  Snackbar,
  SnackbarContent,
  SwipeableDrawer,
  Switch,
  Tab,
  Table,
  TableBody,
  TableCell,
  TableFooter,
  TableHead,
  TablePagination,
  TableRow,
  Tabs,
  TextField,
  Toolbar,
  Tooltip,
  Typography,
  withMobileDialog,
} from '@material-ui/core';
import {
  withStyles,
  StyleRulesCallback,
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

const ClickAwayListenerComponentTest = () => (
  <ClickAwayListener onClickAway={() => {}}>
    <div />
  </ClickAwayListener>
);

const TransitionTest = () => (
  <>
    <Fade in={false}>
      <div />
    </Fade>
    <Collapse in={false} mountOnEnter unmountOnExit timeout={200}>
      <div />
    </Collapse>
    <Grow in={false} timeout="auto" onEnter={() => {}}>
      <div />
    </Grow>
  </>
);

const BackdropTest = () => <Backdrop open onTouchMove={() => {}} />;

const PopoverTest = () => <Popover open ModalClasses={{ root: 'foo', hidden: 'bar' }} />;

const InputLabelTest = () => (
  <InputLabel
    FormLabelClasses={{
      root: 'foo',
      asterisk: 'foo',
      disabled: 'foo',
      error: 'foo',
      filled: 'foo',
      focused: 'foo',
      required: 'foo',
    }}
  />
);
      6 node_modules/@types/react-dom/index.d.ts
      }}
    />
  );
}

export default withRoot(Page);
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';
import markdown from 'docs/src/pages/demos/selects/selects.md';

function Page() {
  return (
    <MarkdownDocs
      markdown={markdown}
      demos={{
        'pages/demos/selects/SimpleSelect.js': {
          js: require('docs/src/pages/demos/selects/SimpleSelect').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selects/SimpleSelect'), 'utf8')
`,
        },
        'pages/demos/selects/NativeSelects.js': {
          js: require('docs/src/pages/demos/selects/NativeSelects').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selects/NativeSelects'), 'utf8')
`,
        },
        'pages/demos/selects/MultipleSelect.js': {
          js: require('docs/src/pages/demos/selects/MultipleSelect').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selects/MultipleSelect'), 'utf8')
`,

~~~

**Result 15**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/TextField/TextField.test.js",
 "old": "      it('should set shrink prop on outline from label', () => {",
 "new": "      it('should provide the width of the label to the outline', () => {\n        wrapper = shallow(<TextField label=\"Name\" variant=\"outlined\" />);\n        wrapper.instance().labelNode = { offsetWidth: 36 };\n        wrapper.instance().forceUpdate();\n        wrapper.update();\n        assert.strictEqual(wrapper.find('WithStyles(OutlinedInput)').props().labelWidth, 36);\n      });\n\n      it('should set shrink prop on outline from label', () => {"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/TextField/TextField.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/InputLabel/InputLabel.test.js",
 "old": "    ['filled', 'focused'].forEach(state => {",
 "new": "    ['filled', 'outlined'].forEach(variant => {\n      it(`should have the ${variant} class when the variant is ${variant}`, () => {\n        setFormControlContext({ variant });\n        assert.strictEqual(wrapper.hasClass(classes[variant]), true);\n        wrapper.setProps({ variant: 'standard' });\n        assert.strictEqual(wrapper.hasClass(classes[variant]), false);\n      });\n    });\n\n    ['filled', 'focused'].forEach(state => {"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/InputLabel/InputLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "const InputLabelTest = () => (",
 "new": "const ComposedVariantsTest = () => (\n  <>\n    <FormControl variant=\"outlined\">\n      <InputLabel variant=\"outlined\">Name</InputLabel>\n      <OutlinedInput labelWidth={36} notched />\n    </FormControl>\n    <FormControl variant=\"filled\">\n      <InputLabel variant=\"filled\">Name</InputLabel>\n      <FilledInput\n        startAdornment={\n          <InputAdornment variant=\"filled\" position=\"start\">\n            Kg\n          </InputAdornment>\n        }\n      />\n    </FormControl>\n    <Select input={<OutlinedInput labelWidth={36} notched={false} />} />\n  </>\n);\n\nconst InputLabelTest = () => ("
}
~~~

**Result 19**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "  Fade,\n  FormControlLabel,",
 "new": "  Fade,\n  FilledInput,\n  FormControl,\n  FormControlLabel,"
}
~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "  MobileStepper,\n  Paper,",
 "new": "  MobileStepper,\n  OutlinedInput,\n  Paper,"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 21**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "/tmp/tscheck/check.js",
 "content": "const ts = require('/testbed/node_modules/typescript');\nconst files = ['/testbed/packages/material-ui/test/typescript/components.spec.tsx'];\nconst cfg = ts.parseJsonConfigFileContent(\n  ts.readConfigFile('/testbed/tsconfig.json', ts.sys.readFile).config,\n  ts.sys,\n  '/testbed',\n);\nconst program = ts.createProgram(files, { ...cfg.options, types: [] });\nprogram.getSourceFiles().forEach(f => {\n  if (!f.fileName.includes('/packages/')) return;\n  program\n    .getSemanticDiagnostics(f)\n    .concat(program.getSyntacticDiagnostics(f))\n    .forEach(d => {\n      const { line } = f.getLineAndCharacterOfPosition(d.start);\n      const msg = ts.flattenDiagnosticMessageText(d.messageText, ' ').slice(0, 260);\n      console.log(`${f.fileName.replace('/testbed/', '')}:${line + 1} ${msg}`);\n    });\n});\nconsole.log('done');\n"
}
~~~

**Result 22**

~~~
Created /tmp/tscheck/check.js.
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{TextField,OutlinedInput,InputLabel}/*.test.js 2>&1 | grep -A60 passing; node /tmp/tscheck/check.js",
 "timeout_s": 200
}
~~~

**Result 23**

~~~
exit code 0, 18.8s
  34 passing (903ms)
  3 failing

  1) <TextField />
       shallow
         with an outline
           should provide the width of the label to the outline:

      AssertionError: expected 35 to equal 36
      + expected - actual

      -35
      +36

      at Context.strictEqual (packages/material-ui/src/TextField/TextField.test.js:114:16)
      at processImmediate (node:internal/timers:466:21)

  2) <OutlinedInput />
       should render the same outline when composed as with a TextField:

      AssertionError: expected 36 to equal 35
      + expected - actual

      -36
      +35

      at Context.strictEqual (packages/material-ui/src/OutlinedInput/OutlinedInput.test.js:63:12)
      at processImmediate (node:internal/timers:466:21)

  3) <OutlinedInput />
       prop: labelWidth
         should notch the outline for the shrunk label:

      AssertionError: expected 36 to equal 35
      + expected - actual

      -36
      +35

      at Context.strictEqual (packages/material-ui/src/OutlinedInput/OutlinedInput.test.js:38:14)
      at processImmediate (node:internal/timers:466:21)



packages/material-ui/test/typescript/components.spec.tsx:867 Property 'variant' does not exist on type 'IntrinsicAttributes & FormControlProps & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx:868 Property 'variant' does not exist on type 'IntrinsicAttributes & InputLabelProps & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx:869 Type 'true' is not assignable to type 'number | undefined'.
packages/material-ui/test/typescript/components.spec.tsx:871 Property 'variant' does not exist on type 'IntrinsicAttributes & FormControlProps & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx:872 Property 'variant' does not exist on type 'IntrinsicAttributes & InputLabelProps & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx:875 Property 'variant' does not exist on type 'IntrinsicAttributes & InputAdornmentProps & { children?: ReactNode; }'.
packages/material-ui/test/typescript/components.spec.tsx:881 Type 'false' is not assignable to type 'number | undefined'.
done

~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.js",
 "old": "          labelWidth={labelWidth}",
 "new": "          // The label is scaled by 0.75 when it's shrunk, we add 4px of spacing on each side.\n          labelWidth={labelWidth > 0 ? labelWidth * 0.75 + 8 : 0}"
}
~~~

#### 25. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.js",
 "old": "   * The width of the legend.\n",
 "new": "   * The width of the label, in pixels, before it's shrunk.\n   * It's used to notch the outline. Use `0` when there is no label.\n"
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "pages/api/outlined-input.md",
 "old": "The width of the legend. |",
 "new": "The width of the label, in pixels, before it's shrunk. It's used to notch the outline. Use `0` when there is no label. |"
}
~~~

**Result 25**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "packages/material-ui/src/TextField/TextField.js",
 "old": "this.labelNode ? this.labelNode.offsetWidth * 0.75 + 8 : 0;",
 "new": "this.labelNode ? this.labelNode.offsetWidth : 0;"
}
~~~

**Result 26**

~~~
Edited pages/api/outlined-input.md (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "packages/material-ui/src/TextField/TextField.js",
 "old": " * - [Input](/api/input)\n",
 "new": " * - [Input](/api/input), [FilledInput](/api/filled-input) or [OutlinedInput](/api/outlined-input)\n"
}
~~~

**Result 27**

~~~
Edited packages/material-ui/src/TextField/TextField.js (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.d.ts",
 "old": "  notched?: number;",
 "new": "  notched?: boolean;"
}
~~~

**Result 28**

~~~
Edited packages/material-ui/src/TextField/TextField.js (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "packages/material-ui/src/FormControl/FormControl.d.ts",
 "old": "  required?: boolean;\n",
 "new": "  required?: boolean;\n  variant?: 'standard' | 'outlined' | 'filled';\n"
}
~~~

**Result 29**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.d.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "packages/material-ui/src/InputLabel/InputLabel.d.ts",
 "old": "  shrink?: boolean;\n",
 "new": "  shrink?: boolean;\n  variant?: 'standard' | 'outlined' | 'filled';\n"
}
~~~

**Result 30**

~~~
Edited packages/material-ui/src/FormControl/FormControl.d.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "packages/material-ui/src/InputAdornment/InputAdornment.d.ts",
 "old": "  position: 'start' | 'end';\n",
 "new": "  position: 'start' | 'end';\n  variant?: 'standard' | 'outlined' | 'filled';\n"
}
~~~

**Result 31**

~~~
Edited packages/material-ui/src/InputLabel/InputLabel.d.ts (1 replacement(s)).
~~~

**Result 32**

~~~
Edited packages/material-ui/src/InputAdornment/InputAdornment.d.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/ComposedTextField.js",
 "old": "          <FormHelperText id=\"name-error-text\">Error</FormHelperText>\n        </FormControl>\n",
 "new": "          <FormHelperText id=\"name-error-text\">Error</FormHelperText>\n        </FormControl>\n        <FormControl className={classes.formControl} variant=\"outlined\">\n          <InputLabel ref={this.labelRef} htmlFor=\"name-outlined\">\n            Name\n          </InputLabel>\n          <OutlinedInput\n            id=\"name-outlined\"\n            value={this.state.name}\n            onChange={this.handleChange}\n            labelWidth={this.state.labelWidth}\n          />\n        </FormControl>\n        <FormControl className={classes.formControl} variant=\"filled\">\n          <InputLabel htmlFor=\"name-filled\">Name</InputLabel>\n          <FilledInput id=\"name-filled\" value={this.state.name} onChange={this.handleChange} />\n        </FormControl>\n"
}
~~~

**Result 33**

~~~
Edited docs/src/pages/demos/text-fields/ComposedTextField.js (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/ComposedTextField.js",
 "old": "  state = {\n    name: 'Composed TextField',\n  };\n",
 "new": "  labelRef = React.createRef();\n\n  state = {\n    labelWidth: 0,\n    name: 'Composed TextField',\n  };\n\n  componentDidMount() {\n    // The outline needs the width of the label to be notched.\n    this.setState({ labelWidth: ReactDOM.findDOMNode(this.labelRef.current).offsetWidth });\n  }\n"
}
~~~

**Result 34**

~~~
Edited docs/src/pages/demos/text-fields/ComposedTextField.js (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/ComposedTextField.js",
 "old": "import PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\n",
 "new": "import ReactDOM from 'react-dom';\nimport PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\nimport OutlinedInput from '@material-ui/core/OutlinedInput';\nimport FilledInput from '@material-ui/core/FilledInput';\n"
}
~~~

**Result 35**

~~~
Edited docs/src/pages/demos/text-fields/ComposedTextField.js (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "docs/src/pages/demos/selects/SimpleSelect.js",
 "old": "          <FormHelperText>Required</FormHelperText>\n        </FormControl>\n",
 "new": "          <FormHelperText>Required</FormHelperText>\n        </FormControl>\n        <FormControl variant=\"outlined\" className={classes.formControl}>\n          <InputLabel ref={this.labelRef} htmlFor=\"age-outlined\">\n            Age\n          </InputLabel>\n          <Select\n            value={this.state.age}\n            onChange={this.handleChange}\n            input={\n              <OutlinedInput labelWidth={this.state.labelWidth} name=\"age\" id=\"age-outlined\" />\n            }\n          >\n            <MenuItem value=\"\">\n              <em>None</em>\n            </MenuItem>\n            <MenuItem value={10}>Ten</MenuItem>\n            <MenuItem value={20}>Twenty</MenuItem>\n            <MenuItem value={30}>Thirty</MenuItem>\n          </Select>\n        </FormControl>\n        <FormControl variant=\"filled\" className={classes.formControl}>\n          <InputLabel htmlFor=\"age-filled\">Age</InputLabel>\n          <Select\n            value={this.state.age}\n            onChange={this.handleChange}\n            input={<FilledInput name=\"age\" id=\"age-filled\" />}\n          >\n            <MenuItem value=\"\">\n              <em>None</em>\n            </MenuItem>\n            <MenuItem value={10}>Ten</MenuItem>\n            <MenuItem value={20}>Twenty</MenuItem>\n            <MenuItem value={30}>Thirty</MenuItem>\n          </Select>\n        </FormControl>\n"
}
~~~

**Result 36**

~~~
Edited docs/src/pages/demos/selects/SimpleSelect.js (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "docs/src/pages/demos/selects/SimpleSelect.js",
 "old": "  state = {\n    age: '',\n    name: 'hai',\n  };\n",
 "new": "  labelRef = React.createRef();\n\n  state = {\n    age: '',\n    labelWidth: 0,\n    name: 'hai',\n  };\n\n  componentDidMount() {\n    // The outline needs the width of the label to be notched.\n    this.setState({ labelWidth: ReactDOM.findDOMNode(this.labelRef.current).offsetWidth });\n  }\n"
}
~~~

**Result 37**

~~~
Edited docs/src/pages/demos/selects/SimpleSelect.js (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "docs/src/pages/demos/selects/SimpleSelect.js",
 "old": "import PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\n",
 "new": "import ReactDOM from 'react-dom';\nimport PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\nimport OutlinedInput from '@material-ui/core/OutlinedInput';\nimport FilledInput from '@material-ui/core/FilledInput';\n"
}
~~~

**Result 38**

~~~
Edited docs/src/pages/demos/selects/SimpleSelect.js (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "docs/src/pages/demos/selects/NativeSelects.js",
 "old": "          <FormHelperText>Required</FormHelperText>\n        </FormControl>\n",
 "new": "          <FormHelperText>Required</FormHelperText>\n        </FormControl>\n        <FormControl variant=\"outlined\" className={classes.formControl}>\n          <InputLabel ref={this.labelRef} htmlFor=\"age-native-outlined\">\n            Age\n          </InputLabel>\n          <NativeSelect\n            value={this.state.age}\n            onChange={this.handleChange('age')}\n            input={\n              <OutlinedInput\n                labelWidth={this.state.labelWidth}\n                name=\"age\"\n                id=\"age-native-outlined\"\n              />\n            }\n          >\n            <option value=\"\" />\n            <option value={10}>Ten</option>\n            <option value={20}>Twenty</option>\n            <option value={30}>Thirty</option>\n          </NativeSelect>\n        </FormControl>\n        <FormControl variant=\"filled\" className={classes.formControl}>\n          <InputLabel htmlFor=\"age-native-filled\">Age</InputLabel>\n          <NativeSelect\n            value={this.state.age}\n            onChange={this.handleChange('age')}\n            input={<FilledInput name=\"age\" id=\"age-native-filled\" />}\n          >\n            <option value=\"\" />\n            <option value={10}>Ten</option>\n            <option value={20}>Twenty</option>\n            <option value={30}>Thirty</option>\n          </NativeSelect>\n        </FormControl>\n"
}
~~~

**Result 39**

~~~
Edited docs/src/pages/demos/selects/NativeSelects.js (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "docs/src/pages/demos/selects/NativeSelects.js",
 "old": "  state = {\n    age: '',\n    name: 'hai',\n  };\n",
 "new": "  labelRef = React.createRef();\n\n  state = {\n    age: '',\n    labelWidth: 0,\n    name: 'hai',\n  };\n\n  componentDidMount() {\n    // The outline needs the width of the label to be notched.\n    this.setState({ labelWidth: ReactDOM.findDOMNode(this.labelRef.current).offsetWidth });\n  }\n"
}
~~~

**Result 40**

~~~
Edited docs/src/pages/demos/selects/NativeSelects.js (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "docs/src/pages/demos/selects/NativeSelects.js",
 "old": "import PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\n",
 "new": "import ReactDOM from 'react-dom';\nimport PropTypes from 'prop-types';\nimport { withStyles } from '@material-ui/core/styles';\nimport Input from '@material-ui/core/Input';\nimport OutlinedInput from '@material-ui/core/OutlinedInput';\nimport FilledInput from '@material-ui/core/FilledInput';\n"
}
~~~

**Result 41**

~~~
Edited docs/src/pages/demos/selects/NativeSelects.js (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "docs/src/pages/demos/text-fields/text-fields.md",
 "old": "[`InputLabel`](/api/input-label), [`Input`](/api/input), and [`FormHelperText`](/api/form-helper-text)) that you can leverage directly to significantly customize your form inputs.\n",
 "new": "[`InputLabel`](/api/input-label), [`Input`](/api/input), [`FilledInput`](/api/filled-input), [`OutlinedInput`](/api/outlined-input), and [`FormHelperText`](/api/form-helper-text)) that you can leverage directly to significantly customize your form inputs.\n\nThe `variant` property of `FormControl` styles the label and the helper text, it doesn't change the input component. You have to use the input matching the variant:\n\n- `standard`: `Input`\n- `filled`: `FilledInput`\n- `outlined`: `OutlinedInput`. You also need to provide the width of the label with the `labelWidth` property, so the outline can be notched.\n"
}
~~~

**Result 42**

~~~
Edited docs/src/pages/demos/text-fields/text-fields.md (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "docs/src/pages/demos/selects/selects.md",
 "old": "{{\"demo\": \"pages/demos/selects/SimpleSelect.js\"}}\n",
 "new": "{{\"demo\": \"pages/demos/selects/SimpleSelect.js\"}}\n\nThe select uses an `Input` by default. With the `filled` and `outlined` variants of `FormControl`, you have to provide a [`FilledInput`](/api/filled-input) or an [`OutlinedInput`](/api/outlined-input) with the `input` property.\n"
}
~~~

#### 44. bash

~~~
cd /testbed; grep -n "api/input)" pages/api/text-field.md; ls pages/api/filled-input* ; grep -n "Input" pages/api/form-control.md
~~~

**Result 43**

~~~
Edited docs/src/pages/demos/selects/selects.md (1 replacement(s)).
~~~

**Result 44**

~~~
exit code 0, 0.5s
25:- [Input](/api/input)
pages/api/filled-input.js
pages/api/filled-input.md
22: - Input
23: - InputLabel

~~~

#### 45. edit

~~~
{
 "path": "pages/api/text-field.md",
 "old": "- [Input](/api/input)\n",
 "new": "- [Input](/api/input), [FilledInput](/api/filled-input) or [OutlinedInput](/api/outlined-input)\n"
}
~~~

**Result 45**

~~~
Edited pages/api/text-field.md (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.js",
 "old": "          // The label is scaled by 0.75 when it's shrunk, we add 4px of spacing on each side.\n",
 "new": "          // InputLabel scales the label by 0.75 when it's shrunk, 8px are added for the spacing.\n"
}
~~~

**Result 46**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.js (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "packages/material-ui/src/OutlinedInput/OutlinedInput.test.js",
 "old": "    assert.strictEqual(\n      composed.find('fieldset').html(),\n      textField.find('fieldset').html(),\n    );",
 "new": "    assert.strictEqual(composed.find('fieldset').html(), textField.find('fieldset').html());"
}
~~~

**Result 47**

~~~
Edited packages/material-ui/src/OutlinedInput/OutlinedInput.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 48. create

~~~
{
 "path": "/tmp/tscheck/demos.test.js",
 "content": "const React = require('/testbed/node_modules/react');\nconst { mount } = require('/testbed/node_modules/enzyme');\n\ndescribe('demos', () => {\n  ['text-fields/ComposedTextField', 'selects/SimpleSelect', 'selects/NativeSelects'].forEach(d => {\n    it(d, () => {\n      const errors = [];\n      const orig = console.error;\n      console.error = (...a) => errors.push(a.join(' ').slice(0, 300));\n      const proto = window.HTMLElement.prototype;\n      const desc = Object.getOwnPropertyDescriptor(proto, 'offsetWidth');\n      Object.defineProperty(proto, 'offsetWidth', { configurable: true, get: () => 36 });\n      const Demo = require(`/testbed/docs/src/pages/demos/${d}`).default;\n      const w = mount(React.createElement(Demo));\n      w.update();\n      console.error = orig;\n      Object.defineProperty(proto, 'offsetWidth', desc);\n      console.log(d, w.find('fieldset').html(), errors);\n      w.unmount();\n    });\n  });\n});\n"
}
~~~

**Result 48**

~~~
Created /tmp/tscheck/demos.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 49. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha '/tmp/tscheck/demos.test.js' 2>&1 | tail -40; node /tmp/tscheck/check.js\nF=$(git diff --name-only | grep -E '\\.(js|ts|tsx)$'); npx prettier --list-different $F; npx eslint $(echo \"$F\" | grep '\\.js$'); npx tslint -p tsconfig.json $(echo \"$F\" | grep ts) | head\nmkdir -p /tmp/api && BABEL_ENV=docs-development npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src /tmp/api >/dev/null 2>&1; for f in outlined-input text-field; do diff /tmp/api/$f.md pages/api/$f.md && echo same; done\nyarn -s test:unit 2>&1 | grep -A40 passing; git status --short",
 "timeout_s": 900
}
~~~

**Result 49**

~~~
exit code 0, 118.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`

text-fields/ComposedTextField <fieldset aria-hidden="true" style="padding-left: 8px;" class="MuiNotchedOutline-root-72 MuiOutlinedInput-notchedOutline-66"><legend class="MuiNotchedOutline-legend-73" style="width: 35px;"></legend></fieldset> []

  !selects/SimpleSelect <fieldset aria-hidden="true" style="padding-left: 25.5px;" class="MuiNotchedOutline-root-182 MuiOutlinedInput-notchedOutline-176"><legend class="MuiNotchedOutline-legend-183" style="width: 0.01px;"></legend></fieldset> []
․selects/NativeSelects <fieldset aria-hidden="true" style="padding-left: 25.5px;" class="MuiNotchedOutline-root-295 MuiOutlinedInput-notchedOutline-289"><legend class="MuiNotchedOutline-legend-296" style="width: 0.01px;"></legend></fieldset> []
․

  2 passing (3s)
  1 failing

  1) demos
       text-fields/ComposedTextField:
     Error: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/tscheck/demos.test.js)
      at processImmediate (node:internal/timers:466:21)



done
'/testbed/docs/src/pages/demos/selects/NativeSelects.js' is not included in project.
same
same
  1363 passing (27s)
  218 failing

  1) <ButtonBase />
       mounted tab press listener
         "before each" hook for "should detect the keyboard":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:8903:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9161:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:16528:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:17386:7)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:17294:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:17266:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:17154:5)
      at scheduleWork (node_modules/react-dom/cjs/react-dom.development.js:16948:5)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:17636:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:17663:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:17690:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:17956:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:18111:12)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:18151:12)
      at Object.render (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:314:114)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:119:16)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/ButtonBase/ButtonBase.test.js:331:17)
      at processImmediate (node:internal/timers:466:21)

  2) <ButtonBase />
       handleFocus()
         when disabled should not persist event:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/ButtonBase/ButtonBase.test.js:456:14)
      at processImmediate (node:internal/timers:466:21)

--
         should allow to control closing by passing onClose props:
     Error: Method “simulate” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1638:17)
      at ReactWrapper.simulate (node_modules/enzyme/build/ReactWrapper.js:916:21)
      at Context.simulate (packages/material-ui/src/Select/SelectInput.test.js:239:55)
      at processImmediate (node:internal/timers:466:21)

  138) <SelectInput />
       prop: open (controlled)
         should work when open is initially true:
     Error: Method “props” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1638:17)
      at ReactWrapper.props (node_modules/enzyme/build/ReactWrapper.js:976:21)
      at Context.props (packages/material-ui/src/Select/SelectInput.test.js:255:46)
      at processImmediate (node:internal/timers:466:21)

  139) <SelectInput />
       prop: multiple
         prop: onChange
           should call onChange when clicking an item:
     Error: Method “simulate” is only meant to be run on a single node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1638:17)
      at ReactWrapper.simulate (node_modules/enzyme/build/ReactWrapper.js:916:21)
      at Context.simulate (packages/material-ui/src/Select/SelectInput.test.js:322:57)
      at processImmediate (node:internal/timers:466:21)

  140) <SelectInput />
       prop: multiple
         prop: autoFocus
           should focus select after SelectInput did mount:

      AssertionError: expected 'focus-container' to equal 'select'
      + expected - actual

      -focus-container
      +select

      at Context.strictEqual (packages/material-ui/src/Select/SelectInput.test.js:346:16)
      at processImmediate (node:internal/timers:466:21)

  141) <SelectInput />
 M docs/src/pages/demos/selects/NativeSelects.js
 M docs/src/pages/demos/selects/SimpleSelect.js
 M docs/src/pages/demos/selects/selects.md
 M docs/src/pages/demos/text-fields/ComposedTextField.js
 M docs/src/pages/demos/text-fields/text-fields.md
 M package.json
 M packages/material-ui/src/FormControl/FormControl.d.ts
 M packages/material-ui/src/InputAdornment/InputAdornment.d.ts
 M packages/material-ui/src/InputLabel/InputLabel.d.ts
 M packages/material-ui/src/InputLabel/InputLabel.test.js
 M packages/material-ui/src/OutlinedInput/OutlinedInput.d.ts
 M packages/material-ui/src/OutlinedInput/OutlinedInput.js
 M packages/material-ui/src/OutlinedInput/OutlinedInput.test.js
 M packages/material-ui/src/TextField/TextField.js
 M packages/material-ui/src/TextField/TextField.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/outlined-input.md
 M pages/api/text-field.md
 M yarn.lock
?? custom-reporter.js

~~~

#### 50. bash

~~~
{
 "command": "cd /testbed; npx tslint -p tsconfig.json $(git diff --name-only | grep -E '\\.tsx?$') && echo tslint ok\nfor d in TextField OutlinedInput InputLabel Select NativeSelect FormControl InputAdornment FilledInput Input InputBase FormHelperText; do echo \"$d: $(NODE_ENV=test npx mocha packages/material-ui/src/$d/*.test.js 2>&1 | grep -E 'passing|failing' | tr '\\n' ' ')\"; done\nmkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base && cp -a /testbed/node_modules /tmp/base/node_modules 2>/dev/null; cd /tmp/base && NODE_ENV=test npx mocha 'packages/material-ui/test/**/*.test.js' 'packages/material-ui/src/{,**/}*.test.js' 'docs/src/**/*.test.js' 2>&1 | grep -E 'passing|failing|performance.mark' | sort | uniq -c; ls -la /tmp/base/node_modules/@material-ui 2>/dev/null",
 "timeout_s": 1200
}
~~~

**Result 50**

~~~
exit code 0, 145.6s
tslint ok
TextField:   17 passing (657ms)
OutlinedInput:   8 passing (572ms)
InputLabel:   12 passing (568ms)
Select:   32 passing (2s)
NativeSelect:   7 passing (629ms)
FormControl:   24 passing (351ms)
InputAdornment:   8 passing (374ms)
FilledInput:   1 passing (589ms)
Input:   1 passing (465ms)
InputBase:   67 passing (864ms)
FormHelperText:   9 passing (469ms)
      1          should allow to control closing by passing onClose props:
      1      TypeError: performance.mark is not a function
      1   1360 passing (23s)
      1   215 failing
total 44
drwxr-xr-x    2 root root  4096 Dec 14  2025 .
drwxr-xr-x 1266 root root 36864 Dec 23 03:44 ..
lrwxrwxrwx    1 root root    34 Dec 14  2025 codemod -> ../../packages/material-ui-codemod
lrwxrwxrwx    1 root root    26 Dec 14  2025 core -> ../../packages/material-ui
lrwxrwxrwx    1 root root    31 Dec 14  2025 docs -> ../../packages/material-ui-docs
lrwxrwxrwx    1 root root    32 Dec 14  2025 icons -> ../../packages/material-ui-icons
lrwxrwxrwx    1 root root    30 Dec 14  2025 lab -> ../../packages/material-ui-lab

~~~

**Assistant**

~~~
The full run has 3 more failures than the baseline, and I added 6 tests. I'll check which ones they are.
~~~

#### 51. bash

~~~
{
 "command": "run(){ NODE_ENV=test npx mocha --reporter json 'packages/material-ui/test/**/*.test.js' 'packages/material-ui/src/{,**/}*.test.js' 'docs/src/**/*.test.js' 2>/dev/null > $1; node -e '\nconst s=require(\"fs\").readFileSync(process.argv[1],\"utf8\");const j=JSON.parse(s.slice(s.indexOf(\"{\\n  \\\"stats\\\"\")));console.log(j.failures.map(f=>f.fullTitle+\" :: \"+f.err.message.split(\"\\n\")[0]).sort().join(\"\\n\"))' $1 > $1.txt; wc -l $1.txt; }\ncd /tmp/base && run /tmp/b.json; cd /testbed && run /tmp/a.json; diff /tmp/b.json.txt /tmp/a.json.txt; git -C /testbed status --short | grep -v '^ M'",
 "timeout_s": 600
}
~~~

**Result 51**

~~~
exit code 0, 60.9s
215 /tmp/b.json.txt
218 /tmp/a.json.txt
76a77,78
> <OutlinedInput /> prop: labelWidth should not notch the outline without a label :: Method “props” is only meant to be run on a single node. 0 found instead.
> <OutlinedInput /> prop: labelWidth should notch the outline for the shrunk label :: Method “props” is only meant to be run on a single node. 0 found instead.
78,86c80,89
< <Popover /> positioning on an anchor should be positioned over the bottom left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> positioning on an anchor should be positioned over the bottom right of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> positioning on an anchor should be positioned over the center center of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> positioning on an anchor should be positioned over the center left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> positioning on an anchor should be positioned over the top left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> positioning on an anchor should be positioned over the top right of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> prop anchorReference="anchorPosition" should be positioned according to the passed coordinates :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> prop anchorReference="anchorPosition" should ignore the anchorOrigin prop when being positioned :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
< <Popover /> prop anchorReference="none" should not try to change the position :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/tmp/base/packages/material-ui/src/Popover/Popover.test.js)
---
> <OutlinedInput /> should render the same outline when composed as with a TextField :: Method “props” is only meant to be run on a single node. 0 found instead.
> <Popover /> positioning on an anchor should be positioned over the bottom left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> positioning on an anchor should be positioned over the bottom right of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> positioning on an anchor should be positioned over the center center of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> positioning on an anchor should be positioned over the center left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> positioning on an anchor should be positioned over the top left of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> positioning on an anchor should be positioned over the top right of the anchor :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> prop anchorReference="anchorPosition" should be positioned according to the passed coordinates :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> prop anchorReference="anchorPosition" should ignore the anchorOrigin prop when being positioned :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
> <Popover /> prop anchorReference="none" should not try to change the position :: Timeout of 2000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui/src/Popover/Popover.test.js)
?? custom-reporter.js

~~~

**Assistant**

~~~
The docs and demos now show that filled and outlined fields built from `FormControl` need `FilledInput` or `OutlinedInput` instead of `Input`. I also fixed two problems that got in the way of building them.

**Docs and demos**
- The text field page says `FormControl`'s `variant` only styles the label and helper text, and lists which input goes with each variant. The select page has a similar note about its `input` property.
- `ComposedTextField`, `SimpleSelect` and `NativeSelects` each have a new outlined and a new filled example.
- I updated the matching API pages.

**Outline gap for the label**
- `TextField` scaled the label width itself before passing it to `OutlinedInput`. Anyone using `OutlinedInput` directly with the label's real width got a gap of the wrong size.
- `OutlinedInput` now does that scaling, so you pass the label's `offsetWidth`, or `0` if there is no label.
- **Behaviour change:** anyone already passing a pre-scaled `labelWidth` should now pass the plain label width. An outlined `TextField` with a label looks the same as before.

**Types**
- `variant` was missing from the `FormControl`, `InputLabel` and `InputAdornment` types, so TypeScript rejected it.
- `OutlinedInput`'s `notched` was typed as a number and is now a boolean.

**Tests**
- I added tests for the outline width, for a composed field matching `TextField`, for the label's variant classes and for the types. The width, composed-field and type checks failed before the fix; the label class tests cover behaviour that already worked.
- All test files for the input, select and form control components pass when run per component. Type-check, lint and formatting are clean on the changed files.
- **Full suite:** it already has 215 failures here without my change, starting with `performance.mark is not a function` in the `ButtonBase` tests. The same 215 still fail. Three of my new tests also fail there, because they mount components as many of those 215 do, but they pass when their file is run separately.
- I didn't check the demos visually in a browser. They mounted without React warnings, though one hit the 2-second test timeout after rendering.

`FormControl` still doesn't pick the input for you; I followed the issue title, which treats this as a documentation gap.
~~~

Session completed.
