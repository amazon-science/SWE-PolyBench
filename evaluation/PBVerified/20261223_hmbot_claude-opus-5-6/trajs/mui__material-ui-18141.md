# mui__material-ui-18141

Local evaluation result: resolved.

Submitted patch SHA-256: `e2b4a96fd32505b7784e53ac6dbfeef5d3f6864cb9a9ed1267c93b1d484ccad1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat packages/material-ui/src/TextField/TextField.js packages/material-ui/src/TextField/TextField.test.js; git log --oneline -8 -- packages/material-ui/src/Select packages/material-ui/src/TextField
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Select/Select.js packages/material-ui/src/Select/SelectInput.js; cat packages/material-ui/src/NativeSelect/NativeSelect.js packages/material-ui/src/NativeSelect/NativeSelectInput.js; cat packages/material-ui/src/Select/Select*.d.ts; grep -n '"test\|"typesc\|"docs:api\|"lint' package.json
~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui/src/Select/Select.test.js; grep -rn "SelectDisplayProps\|labelId" --include=*.js --include=*.ts --include=*.tsx --include=*.md packages docs/src docs/pages | grep -v node_modules | grep -v "/build/" | head -60
~~~

**Result 1**

~~~
exit code 0, 13.2s
13b3a0d31 [Autocomplete] Rename autoHightlight prop to autoHighlight (#18137)
eabe5c8d0 [OutlinedInput] Simplify customizations (#18127)
94a6ff1da [TextField] Fix typo in FromControl warning (#18129)
b3f87314c [InputBase] Fix onChange event handler callback of inputProps (#18131)
661068674 [Autocomplete] Fix multiple blur/focus crash (#18117)
 M package.json
 M yarn.lock
?? custom-reporter.js
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@material-ui/utils';
import Input from '../Input';
import FilledInput from '../FilledInput';
import OutlinedInput from '../OutlinedInput';
import InputLabel from '../InputLabel';
import FormControl from '../FormControl';
import FormHelperText from '../FormHelperText';
import Select from '../Select';
import withStyles from '../styles/withStyles';

const variantComponent = {
  standard: Input,
  filled: FilledInput,
  outlined: OutlinedInput,
};

export const styles = {
  /* Styles applied to the root element. */
  root: {},
};

/**
 * The `TextField` is a convenience wrapper for the most common cases (80%).
 * It cannot be all things to all people, otherwise the API would grow out of control.
 *
 * ## Advanced Configuration
 *
 * It's important to understand that the text field is a simple abstraction
 * on top of the following components:
 *
 * - [FormControl](/api/form-control/)
 * - [InputLabel](/api/input-label/)
 * - [FilledInput](/api/filled-input/)
 * - [OutlinedInput](/api/outlined-input/)
 * - [Input](/api/input/)
 * - [FormHelperText](/api/form-helper-text/)
 *
 * If you wish to alter the props applied to the `input` element, you can do so as follows:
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
 *
 * - using the upper case props for passing values directly to the components
 * - using the underlying components directly as shown in the demos
 */
const TextField = React.forwardRef(function TextField(props, ref) {
  const {
    autoComplete,
    autoFocus,
    children,
    classes,
    className,
    color = 'primary',
    defaultValue,
    error,
    FormHelperTextProps,
    fullWidth,
    helperText,
    hiddenLabel,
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
    InputMore.id = undefined;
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
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['primary', 'secondary']),
  /**
   * The default value of the `input` element.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the `input` element will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label will be displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * Props applied to the [`FormHelperText`](/api/form-helper-text/) element.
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
   * @ignore
   */
  hiddenLabel: PropTypes.bool,
  /**
   * The id of the `input` element.
   * Use this prop to make `label` and `helperText` accessible for screen readers.
   */
  id: PropTypes.string,
  /**
   * Props applied to the [`InputLabel`](/api/input-label/) element.
   */
  InputLabelProps: PropTypes.object,
  /**
   * Props applied to the Input element.
   * It will be a [`FilledInput`](/api/filled-input/),
   * [`OutlinedInput`](/api/outlined-input/) or [`Input`](/api/input/)
   * component depending on the `variant` prop value.
   */
  InputProps: PropTypes.object,
  /**
   * [Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes) applied to the `input` element.
   */
  inputProps: PropTypes.object,
  /**
   * Pass a ref to the `input` element.
   */
  inputRef: refType,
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
   * You can pull out the new value by accessing `event.target.value` (string).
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
   * If `true`, the label is displayed as required and the `input` element` will be required.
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
   * Render a [`Select`](/api/select/) element while passing the Input element to `Select` as `input` parameter.
   * If this option is set you must pass the options of the select as children.
   */
  select: PropTypes.bool,
  /**
   * Props applied to the [`Select`](/api/select/) element.
   */
  SelectProps: PropTypes.object,
  /**
   * Type of the `input` element. It should be [a valid HTML5 input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types).
   */
  type: PropTypes.string,
  /**
   * The value of the `input` element, required for a controlled component.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

export default withStyles(styles, { name: 'MuiTextField' })(TextField);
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
    it('should be able to render a select as expected', () => {
      const currencies = [{ value: 'USD', label: '$' }, { value: 'BTC', label: '฿' }];

      const { getByRole } = render(
        <TextField select SelectProps={{ native: true }}>
          {currencies.map(option => (
            <option key={option.value} value={option.value}>
              {option.label}
            </option>
          ))}
        </TextField>,
      );

      const select = getByRole('listbox');

      expect(select).to.be.ok;
      expect(select.querySelectorAll('option')).to.have.lengthOf(2);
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
c28697d0b [TextField] Add support for "secondary" color (#17891)
e168bc694 [core] Batch small changes (#18041)
75c06bcda [Autocomplete] Introduce new component (#17037)
c1007ed11 [Select] Better support Preact (#18027)
fdafbc588 [Select] Add labelId to implement proper labelling (#17892)
41ca73ee5 [test] Reduce ByRole calls (#18015)
0a6d9a5a9 [Select] Document how values are compared (#17912)
83f5e19df [ExpansionPanelSummary] Test in StrictMode  (#17873)

~~~

**Result 2**

~~~
exit code 0, 1.1s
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
   * @param {any} value The `value` provided to the component
...[15410 characters omitted]...
us': {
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
   * If `true`, the select will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType,
  /**
   * Use that prop to pass a ref to the native select element.
   * @deprecated
   */
  inputRef: refType,
  /**
   * @ignore
   */
  multiple: PropTypes.bool,
  /**
   * Name attribute of the `select` or hidden `input` element.
   */
  name: PropTypes.string,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (string).
   */
  onChange: PropTypes.func,
  /**
   * The input value.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

export default NativeSelectInput;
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
import * as React from 'react';
import { MenuProps } from '../Menu';

export interface SelectInputProps {
  autoFocus?: boolean;
  autoWidth: boolean;
  disabled?: boolean;
  IconComponent?: React.ElementType;
  inputRef?: (
    ref: HTMLSelectElement | { node: HTMLInputElement; value: SelectInputProps['value'] },
  ) => void;
  MenuProps?: Partial<MenuProps>;
  multiple: boolean;
  name?: string;
  native: boolean;
  onBlur?: React.FocusEventHandler<any>;
  onChange?: (
    event: React.ChangeEvent<{ name?: string; value: unknown }>,
    child: React.ReactNode,
  ) => void;
  onClose?: (event: React.ChangeEvent<{}>) => void;
  onFocus?: React.FocusEventHandler<any>;
  onOpen?: (event: React.ChangeEvent<{}>) => void;
  open?: boolean;
  readOnly?: boolean;
  renderValue?: (value: SelectInputProps['value']) => React.ReactNode;
  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
  tabIndex?: number;
  value?: unknown;
  variant?: 'standard' | 'outlined' | 'filled';
}

declare const SelectInput: React.ComponentType<SelectInputProps>;

export default SelectInput;
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
25:    "lint": "eslint . --cache --report-unused-disable-directives",
26:    "lint:ci": "eslint . --report-unused-disable-directives",
27:    "lint:fix": "eslint . --cache --fix",
33:    "test": "yarn lint && yarn typescript && yarn test:coverage",
34:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
35:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
36:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
37:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
38:    "test:umd": "node packages/material-ui/test/umd/run.js",
39:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
40:    "test:watch": "yarn test:unit --watch",
41:    "typescript": "lerna run typescript --parallel"
135:    "typescript": "3.2.4",
136:    "typescript-to-proptypes": "^1.3.0",

~~~

**Result 3**

~~~
exit code 0, 3.0s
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

  it('should have an input with [type="hidden"] by default', () => {
    const { container } = render(
      <Select value="10">
        <MenuItem value="10">Ten</MenuItem>
      </Select>,
    );

    expect(container.querySelector('input')).to.have.property('type', 'hidden');
  });

  it('should ignore onBlur when the menu opens', () => {
    // mousedown calls focus while click opens moving the focus to an item
    // this means the trigger is blurred immediately
    const handleBlur = spy();
    const { getByRole, getAllByRole, queryByRole } = render(
      <Select
        onBlur={handleBlur}
        onMouseDown={event => {
          // simulating certain platforms that focus on mousedown
          if (event.defaultPrevented === false) {
            event.currentTarget.focus();
          }
        }}
        value=""
      >
        <MenuItem value="">none</MenuItem>
        <MenuItem value={10}>Ten</MenuItem>
      </Select>,
    );
    const trigger = getByRole('button');

    // simulating user click
    act(() => {
      fireEvent.mouseDown(trigger);
      trigger.click();
    });

    expect(handleBlur.callCount).to.equal(0);
    expect(getByRole('listbox')).to.be.ok;

    act(() => {
      const options = getAllByRole('option');
      fireEvent.mouseDown(options[0]);
      options[0].click();
    });

    expect(handleBlur.callCount).to.equal(0);
    expect(queryByRole('listbox')).to.be.null;
  });

  it('options should have a data-value attribute', () => {
    const { getAllByRole } = render(
      <Select open value={10}>
        <MenuItem value={10}>Ten</MenuItem>
        <MenuItem value={20}>Twenty</MenuItem>
      </Select>,
      { baseElement: document.body },
    );
    const options = getAllByRole('option');

    expect(options[0]).to.have.attribute('data-value', '10');
    expect(options[1]).to.have.attribute('data-value', '20');
  });

  [' ', 'ArrowUp', 'ArrowDown', 'Enter'].forEach(key => {
    it(`should open menu when pressed ${key} key on select`, () => {
      const { getByRole } = render(
        <Select value="">
          <MenuItem value="">none</MenuItem>
        </Select>,
      );
      getByRole('button').focus();

      fireEvent.keyDown(document.activeElement, { key });

      expect(getByRole('listbox')).to.be.ok;
    });
  });

  it('should pass "name" as part of the event.target for onBlur', () => {
    const handleBlur = stub().callsFake(event => event.target.name);
    const { getByRole } = render(
      <Select onBlur={handleBlur} name="blur-testing" value="">
        <MenuItem value="">none</MenuItem>
      </Select>,
    );
    const button = getByRole('button');
    button.focus();

    button.blur();

    expect(handleBlur.callCount).to.equal(1);
    expect(handleBlur.firstCall.returnValue).to.equal('blur-testing');
  });

  it('should call onClose when the backdrop is clicked', () => {
    const handleClose = spy();
    const { getByTestId } = render(
      <Select
        MenuProps={{ BackdropProps: { 'data-testid': 'backdrop' } }}
        onClose={handleClose}
        open
        value=""
      >
        <MenuItem value="">none</MenuItem>
      </Select>,
    );

    act(() => {
      getByTestId('backdrop').click();
    });

    expect(handleClose.callCount).to.equal(1);
  });

  it('should focus list if no selection', () => {
    const { getByRole } = render(<Select value="" autoFocus />);

    act(() => {
      getByRole('button').click();
    });

    // TODO not matching WAI-ARIA authoring practices. It should focus the first (or selected) item.
    expect(getByRole('listbox')).to.be.focused;
  });

  describe('prop: onChange', () => {
    let clock;

    before(() => {
      clock = useFakeTimers();
    });

    after(() => {
      clock.restore();

...[17839 characters omitted]...
 } = props;
          const [values, clickedValue] = React.useReducer((currentValues, valueClicked) => {
            if (currentValues.indexOf(valueClicked) === -1) {
              return currentValues.concat(valueClicked);
            }
            return currentValues.filter(value => {
              return value !== valueClicked;
            });
          }, []);

          const handleChange = event => {
            onChange(event);
            clickedValue(event.target.value);
          };

          return (
            <Select multiple name="age" onChange={handleChange} value={values}>
              <MenuItem value={10}>Ten</MenuItem>
              <MenuItem value={20}>Ten</MenuItem>
              <MenuItem value={30}>Ten</MenuItem>
            </Select>
          );
        }
        const onChange = stub().callsFake(event => {
          return {
            name: event.target.name,
            value: event.target.value,
          };
        });
        const { getByRole, getAllByRole } = render(<ControlledSelectInput onChange={onChange} />);

        fireEvent.click(getByRole('button'));
        const options = getAllByRole('option');
        fireEvent.click(options[2]);

        expect(onChange.callCount).to.equal(1);
        expect(onChange.firstCall.returnValue).to.deep.equal({ name: 'age', value: [30] });

        act(() => {
          options[0].click();
        });

        expect(onChange.callCount).to.equal(2);
        expect(onChange.secondCall.returnValue).to.deep.equal({ name: 'age', value: [30, 10] });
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
packages/material-ui/src/Select/SelectInput.d.ts:27:  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
packages/material-ui/src/Select/Select.test.js:431:          <Select id="select-1" labelId="select-1-label" name="select" value="" />
packages/material-ui/src/Select/Select.test.js:433:          <Select id="select-2" labelId="select-2-label" name="select" value="" />
packages/material-ui/src/Select/Select.test.js:449:    it('can be labelled by an additional element if its id is provided in `labelId`', () => {
packages/material-ui/src/Select/Select.test.js:453:          <Select labelId="select-label" name="select" value="" />
packages/material-ui/src/Select/Select.test.js:469:    specify('the list of options can be labelled by providing `labelId`', () => {
packages/material-ui/src/Select/Select.test.js:473:          <Select labelId="select-label" open value="" />
packages/material-ui/src/Select/Select.test.js:546:  describe('prop: SelectDisplayProps', () => {
packages/material-ui/src/Select/Select.test.js:549:        <Select SelectDisplayProps={{ 'data-test': 'SelectDisplay' }} value="10">
packages/material-ui/src/Select/Select.js:27:    labelId,
packages/material-ui/src/Select/Select.js:35:    SelectDisplayProps,
packages/material-ui/src/Select/Select.js:76:            labelId,
packages/material-ui/src/Select/Select.js:82:            SelectDisplayProps: { id, ...SelectDisplayProps },
packages/material-ui/src/Select/Select.js:149:  labelId: PropTypes.string,
packages/material-ui/src/Select/Select.js:205:  SelectDisplayProps: PropTypes.object,
packages/material-ui/src/Select/Select.d.ts:14:  labelId?: string;
packages/material-ui/src/Select/Select.d.ts:23:  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
packages/material-ui/src/Select/SelectInput.js:35:    labelId,
packages/material-ui/src/Select/SelectInput.js:50:    SelectDisplayProps = {},
packages/material-ui/src/Select/SelectInput.js:301:  const buttonId = SelectDisplayProps.id || (name ? `mui-component-select-${name}` : undefined);
packages/material-ui/src/Select/SelectInput.js:321:        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
packages/material-ui/src/Select/SelectInput.js:327:        {...SelectDisplayProps}
packages/material-ui/src/Select/SelectInput.js:359:          'aria-labelledby': labelId,
packages/material-ui/src/Select/SelectInput.js:427:  labelId: PropTypes.string,
packages/material-ui/src/Select/SelectInput.js:492:  SelectDisplayProps: PropTypes.object,
packages/material-ui/src/TextField/TextField.js:177:          labelId={inputLabelId}
docs/src/pages/components/tables/EnhancedTable.tsx:331:                  const labelId = `enhanced-table-checkbox-${index}`;
docs/src/pages/components/tables/EnhancedTable.tsx:346:                          inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/tables/EnhancedTable.tsx:349:                      <TableCell component="th" id={labelId} scope="row" padding="none">
docs/src/pages/components/tables/EnhancedTable.js:303:                  const labelId = `enhanced-table-checkbox-${index}`;
docs/src/pages/components/tables/EnhancedTable.js:318:                          inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/tables/EnhancedTable.js:321:                      <TableCell component="th" id={labelId} scope="row" padding="none">
docs/src/pages/components/lists/CheckboxListSecondary.js:39:        const labelId = `checkbox-list-secondary-label-${value}`;
docs/src/pages/components/lists/CheckboxListSecondary.js:48:            <ListItemText id={labelId} primary={`Line item ${value + 1}`} />
docs/src/pages/components/lists/CheckboxListSecondary.js:54:                inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/lists/CheckboxList.js:40:        const labelId = `checkbox-list-label-${value}`;
docs/src/pages/components/lists/CheckboxList.js:50:                inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/lists/CheckboxList.js:53:            <ListItemText id={labelId} primary={`Line item ${value + 1}`} />
docs/src/pages/components/lists/CheckboxList.tsx:42:        const labelId = `checkbox-list-label-${value}`;
docs/src/pages/components/lists/CheckboxList.tsx:52:                inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/lists/CheckboxList.tsx:55:            <ListItemText id={labelId} primary={`Line item ${value + 1}`} />
docs/src/pages/components/lists/CheckboxListSecondary.tsx:41:        const labelId = `checkbox-list-secondary-label-${value}`;
docs/src/pages/components/lists/CheckboxListSecondary.tsx:50:            <ListItemText id={labelId} primary={`Line item ${value + 1}`} />
docs/src/pages/components/lists/CheckboxListSecondary.tsx:56:                inputProps={{ 'aria-labelledby': labelId }}
docs/src/pages/components/selects/MultipleSelect.tsx:91:          labelId="demo-mutiple-name-label"
docs/src/pages/components/selects/MultipleSelect.tsx:109:          labelId="demo-mutiple-checkbox-label"
docs/src/pages/components/selects/MultipleSelect.tsx:129:          labelId="demo-mutiple-chip-label"
docs/src/pages/components/selects/DialogSelect.js:66:                labelId="demo-dialog-select-label"
docs/src/pages/components/selects/CustomizedSelects.tsx:70:          labelId="demo-customized-select-label"
docs/src/pages/components/selects/SimpleSelect.js:38:          labelId="demo-simple-select-label"
docs/src/pages/components/selects/SimpleSelect.js:51:          labelId="demo-simple-select-helper-label"
docs/src/pages/components/selects/SimpleSelect.js:81:          labelId="demo-simple-select-placeholder-label-label"
docs/src/pages/components/selects/SimpleSelect.js:100:          labelId="demo-simple-select-disabled-label"
docs/src/pages/components/selects/SimpleSelect.js:117:          labelId="demo-simple-select-error-label"
docs/src/pages/components/selects/SimpleSelect.js:135:          labelId="demo-simple-select-readonly-label"
docs/src/pages/components/selects/SimpleSelect.js:153:          labelId="demo-simple-select-autowidth-label"
docs/src/pages/components/selects/SimpleSelect.js:182:          labelId="demo-simple-select-required-label"
docs/src/pages/components/selects/SimpleSelect.js:202:          labelId="demo-simple-select-outlined-label"
docs/src/pages/components/selects/SimpleSelect.js:219:          labelId="demo-simple-select-filled-label"
docs/src/pages/components/selects/selects-es.md:54:To properly label your `Select` input you need an extra element with an `id` that contains a label. That `id` needs to match the `labelId` of the `Select` e.g.

~~~

#### 4. bash

~~~
cd /testbed; grep -n "id\b\|inputProps\|describedby" packages/material-ui/src/InputBase/InputBase.js; sed -n 340,480p packages/material-ui/src/InputBase/InputBase.js; sed -n 25,70p packages/material-ui/src/Select/SelectInput.js; sed -n 285,385p packages/material-ui/src/Select/SelectInput.js
~~~

**Result 4**

~~~
exit code 0, 1.1s
99:      // Reset Firefox invalid required input style
100:      '&:invalid': {
170:    'aria-describedby': ariaDescribedby,
181:    id,
183:    inputProps: inputPropsProp = {},
206:  const value = inputPropsProp.value != null ? inputPropsProp.value : valueProp;
223:  const handleInputPropsRefProp = useForkRef(inputPropsProp.ref, handleInputRefWarning);
292:    if (inputPropsProp.onFocus) {
293:      inputPropsProp.onFocus(event);
307:    if (inputPropsProp.onBlur) {
308:      inputPropsProp.onBlur(event);
323:          'Material-UI: Expected valid input target. ' +
324:            'Did you use a custom `inputComponent` and forget to forward refs? ' +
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
431:          aria-invalid={fcs.error}
432:          aria-describedby={ariaDescribedby}
437:          id={id}
447:          {...inputProps}
460:            inputPropsProp.className,
482:  'aria-describedby': PropTypes.string,
528:   * The id of the `input` element.
530:  id: PropTypes.string,
539:  inputProps: PropTypes.object,
618:   * Type of the `input` element. It should be [a valid HTML5 input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types).
      onChange(event, ...args);
    }
  };

  // Check the input state on mount, in case it was filled by the user
  // or auto filled by the browser before the hydration (for SSR).
  React.useEffect(() => {
    checkDirty(inputRef.current);
  }, []); // eslint-disable-line react-hooks/exhaustive-deps

  const handleClick = event => {
    if (inputRef.current && event.currentTarget === event.target) {
      inputRef.current.focus();
    }

    if (onClick) {
      onClick(event);
    }
  };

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

InputBase.propTypes = {
  /**
   * @ignore
const SelectInput = React.forwardRef(function SelectInput(props, ref) {
  const {
    autoFocus,
    autoWidth,
    children,
    classes,
    className,
    defaultValue,
    disabled,
    displayEmpty,
    labelId,
    IconComponent,
    inputRef: inputRefProp,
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
    SelectDisplayProps = {},
    tabIndex: tabIndexProp,
    // catching `type` from Input which makes no sense for SelectInput
    type,
    value: valueProp,
    variant = 'standard',
    ...other
  } = props;

  const { current: isControlled } = React.useRef(valueProp != null);
  const [valueState, setValueState] = React.useState(defaultValue);
  const value = isControlled ? valueProp : valueState;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (isControlled !== (valueProp != null)) {
        console.error(
          [
            `Material-UI: A component is changing ${
              isControlled ? 'a ' : 'an un'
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

~~~

#### 5. bash

~~~
cd /testbed; sed -n 415,580p packages/material-ui/src/Select/Select.test.js; cat packages/material-ui/src/NativeSelect/NativeSelect.test.js; git show fdafbc588 --stat; git show fdafbc588 -- packages/material-ui/src docs/src/pages/components/selects/NativeSelects.js docs/src/pages/components/selects/selects.md| head -500; grep -n "id=\|htmlFor\|id:\|<Select\|<Native" docs/src/pages/components/selects/NativeSelects.js; grep -rn "<Select" docs/src --include=*.js -A3| grep native
~~~

**Result 5**

~~~
exit code 0, 1.3s
      expect(getByRole('button')).to.have.attribute('aria-labelledby', ' ');
    });

    it('is labelled by itself when it has a name', () => {
      const { getByRole } = render(<Select name="select" value="" />);

      expect(getByRole('button')).to.have.attribute(
        'aria-labelledby',
        ` ${getByRole('button').getAttribute('id')}`,
      );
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

  describe('prop: readOnly', () => {
    it('should not trigger any event with readOnly', () => {
      const { getByRole, queryByRole } = render(
        <Select readOnly value="10">
          <MenuItem value={10}>Ten</MenuItem>
          <MenuItem value={20}>Twenty</MenuItem>
        </Select>,
        { baseElement: document.body },
      );
      getByRole('button').focus();

      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });

      expect(queryByRole('listbox')).not.to.be.ok;
    });
  });

  describe('prop: MenuProps', () => {
    let clock;

    beforeEach(() => {
      clock = useFakeTimers();
    });

    afterEach(() => {
      clock.restore();
    });

    it('should apply additional props to the Menu component', () => {
      const onEntered = spy();
      const { getByRole } = render(
        <Select MenuProps={{ onEntered, transitionDuration: 100 }} value="10">
          <MenuItem value="10">Ten</MenuItem>
        </Select>,
      );

      fireEvent.click(getByRole('button'));
      act(() => {
        clock.tick(99);
      });

      expect(onEntered.callCount).to.equal(0);

      act(() => {
        clock.tick(1);
      });

      expect(onEntered.callCount).to.equal(1);
    });

    it('should be able to override PaperProps minWidth', () => {
      const { getByTestId } = render(
        <Select
          MenuProps={{ PaperProps: { 'data-testid': 'paper', style: { minWidth: 12 } } }}
          open
          value="10"
        >
          <MenuItem value="10">Ten</MenuItem>
        </Select>,
      );

      expect(getByTestId('paper').style).to.have.property('minWidth', '12px');
    });
  });

  describe('prop: SelectDisplayProps', () => {
    it('should apply additional props to trigger element', () => {
      const { getByRole } = render(
        <Select SelectDisplayProps={{ 'data-test': 'SelectDisplay' }} value="10">
          <MenuItem value="10">Ten</MenuItem>
        </Select>,
      );

      expect(getByRole('button')).to.have.attribute('data-test', 'SelectDisplay');
    });
  });

  describe('prop: displayEmpty', () => {
    it('should display the selected item even if its value is empty', () => {
      const { getByRole } = render(
        <Select value="" displayEmpty>
          <MenuItem value="">Ten</MenuItem>
          <MenuItem value={20}>Twenty</MenuItem>
          <MenuItem value={30}>Thirty</MenuItem>
        </Select>,
      );

      expect(getByRole('button')).to.have.text('Ten');
    });
  });

  describe('prop: renderValue', () => {
    it('should use the prop to render the value', () => {
      const renderValue = x => `0b${x.toString(2)}`;
      const { getByRole } = render(
        <Select renderValue={renderValue} value={4}>
          <MenuItem value={2}>2</MenuItem>
          <MenuItem value={4}>4</MenuItem>
        </Select>,
      );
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
    refInstanceof: window
...[6993 characters omitted]...
:</span>
+          <Select id="select-2" labelId="select-2-label" name="select" value="" />
+        </React.Fragment>,
+      );
+
+      const triggers = getAllByRole('button');
+
+      expect(triggers[0]).to.have.attribute(
+        'aria-labelledby',
+        `select-1-label ${triggers[0].getAttribute('id')}`,
+      );
+      expect(triggers[1]).to.have.attribute(
+        'aria-labelledby',
+        `select-2-label ${triggers[1].getAttribute('id')}`,
+      );
+    });
+
+    it('can be labelled by an additional element if its id is provided in `labelId`', () => {
+      const { getByRole } = render(
+        <React.Fragment>
+          <span id="select-label">Choose one:</span>
+          <Select labelId="select-label" name="select" value="" />
+        </React.Fragment>,
+      );
+
+      expect(getByRole('button')).to.have.attribute(
+        'aria-labelledby',
+        `select-label ${getByRole('button').getAttribute('id')}`,
+      );
+    });
+
+    specify('the list of options is not labelled by default', () => {
+      const { getByRole } = render(<Select open value="" />);
+
+      expect(getByRole('listbox')).not.to.have.attribute('aria-labelledby');
+    });
+
+    specify('the list of options can be labelled by providing `labelId`', () => {
+      const { getByRole } = render(
+        <React.Fragment>
+          <span id="select-label">Choose one:</span>
+          <Select labelId="select-label" open value="" />
+        </React.Fragment>,
+      );
+
+      expect(getByRole('listbox')).to.have.attribute('aria-labelledby', 'select-label');
+    });
   });

   describe('prop: readOnly', () => {
@@ -796,7 +864,7 @@ describe('<Select />', () => {
     it('should have select-`name` id when name is provided', () => {
       const { getByRole } = render(<Select name="foo" value="" />);

-      expect(getByRole('button')).to.have.attribute('id', 'select-foo');
+      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');
     });
   });
 });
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
diff --git a/packages/material-ui/src/TextField/TextField.test.js b/packages/material-ui/src/TextField/TextField.test.js
index 1d27f6501..238d350f5 100644
--- a/packages/material-ui/src/TextField/TextField.test.js
+++ b/packages/material-ui/src/TextField/TextField.test.js
@@ -7,6 +7,7 @@ import FormControl from '../FormControl';
 import Input from '../Input';
 import OutlinedInput from '../OutlinedInput';
 import TextField from './TextField';
+import MenuItem from '../MenuItem';

 describe('<TextField />', () => {
   let classes;
@@ -134,5 +135,36 @@ describe('<TextField />', () => {
       expect(select).to.be.ok;
       expect(select.querySelectorAll('option')).to.have.lengthOf(2);
     });
+
+    it('renders a combobox with the appropriate accessible name', () => {
+      const { getByRole } = render(
+        <TextField select id="my-select" label="Release: " value="stable">
+          <MenuItem value="alpha">Alpha</MenuItem>
+          <MenuItem value="beta">Beta</MenuItem>
+          <MenuItem value="stable">Stable</MenuItem>
+        </TextField>,
+      );
+
+      const label = getByRole('button')
+        .getAttribute('aria-labelledby')
+        .split(' ')
+        .map(idref => document.getElementById(idref))
+        .reduce((partial, element) => `${partial} ${element.textContent}`, '');
+      // this whitespace is ok since actual AT will only use so called "flat strings"
+      // https://w3c.github.io/accname/#mapping_additional_nd_te
+      expect(label).to.equal(' Release:  Stable');
+    });
+
+    it('creates an input[hidden] that has no accessible properties', () => {
+      const { container } = render(
+        <TextField select id="my-select" label="Release: " value="stable">
+          <MenuItem value="stable">Stable</MenuItem>
+        </TextField>,
+      );
+
+      const input = container.querySelector('input[type="hidden"]');
+      expect(input).not.to.have.attribute('id');
+      expect(input).not.to.have.attribute('aria-describedby');
+    });
   });
 });
42:        <InputLabel htmlFor="age-native-simple">Age</InputLabel>
43:        <Select
49:            id: 'age-native-simple',
59:        <InputLabel htmlFor="age-native-helper">Age</InputLabel>
60:        <NativeSelect
65:            id: 'age-native-helper',
76:        <NativeSelect
91:        <InputLabel shrink htmlFor="age-native-label-placeholder">
94:        <NativeSelect
99:            id: 'age-native-label-placeholder',
110:        <InputLabel htmlFor="name-native-disabled">Name</InputLabel>
111:        <NativeSelect
116:            id: 'name-native-disabled',
131:        <InputLabel htmlFor="name-native-error">Name</InputLabel>
132:        <NativeSelect
137:            id: 'name-native-error',
152:        <InputLabel htmlFor="uncontrolled-native">Name</InputLabel>
153:        <NativeSelect
157:            id: 'uncontrolled-native',
168:        <NativeSelect
185:        <InputLabel htmlFor="age-native-required">Age</InputLabel>
186:        <Select
192:            id: 'age-native-required',
203:        <InputLabel ref={inputLabel} htmlFor="outlined-age-native-simple">
206:        <Select
213:            id: 'outlined-age-native-simple',
223:        <InputLabel htmlFor="filled-age-native-simple">Age</InputLabel>
224:        <Select
230:            id: 'filled-age-native-simple',
docs/src/pages/components/selects/DialogSelect.js-52-                native
docs/src/pages/components/selects/NativeSelects.js-44-          native
docs/src/pages/components/selects/NativeSelects.js-187-          native
docs/src/pages/components/selects/NativeSelects.js-207-          native
docs/src/pages/components/selects/NativeSelects.js-225-          native
docs/src/pages/components/selects/GroupedSelect.js:24:        <Select native defaultValue="" input={<Input id="grouped-native-select" />}>
docs/src/pages/components/selects/MultipleSelect.js-181-          native

~~~

**Solver note**

~~~
The `id` prop is dropped before it reaches the native `<select>`, which is why the docs' `<Select native input={<Input id="…" />}>` pattern breaks. I'm writing the tests first, and the fix must keep that `id` working.


~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/TextField/TextField.test.js",
 "old": "    it('renders a combobox with the appropriate accessible name', () => {",
 "new": "    ['standard', 'outlined', 'filled'].forEach(variant => {\n      it(`associates the label with the <select /> when native with variant ${variant}`, () => {\n        const { getByLabelText, getByRole } = render(\n          <TextField\n            id=\"labelled-select\"\n            label=\"Currency:\"\n            select\n            SelectProps={{ native: true }}\n            variant={variant}\n          >\n            <option value=\"dollar\">$</option>\n          </TextField>,\n        );\n\n        expect(getByRole('listbox')).to.have.attribute('id', 'labelled-select');\n        expect(getByLabelText('Currency:')).to.equal(getByRole('listbox'));\n      });\n    });\n\n    it('describes the native <select /> with the helper text', () => {\n      const { getDescriptionOf, getByRole } = render(\n        <TextField id=\"described\" helperText=\"Foo bar\" select SelectProps={{ native: true }}>\n          <option value=\"dollar\">$</option>\n        </TextField>,\n      );\n\n      expect(getDescriptionOf(getByRole('listbox'))).to.have.text('Foo bar');\n    });\n\n    it('has no id on the native <select /> by default', () => {\n      const { getByRole } = render(\n        <TextField select SelectProps={{ native: true }}>\n          <option value=\"dollar\">$</option>\n        </TextField>,\n      );\n\n      expect(getByRole('listbox')).not.to.have.attribute('id');\n    });\n\n    it('applies the id to the trigger when not native', () => {\n      const { getByRole } = render(\n        <TextField select id=\"my-select\" label=\"Release: \" value=\"stable\">\n          <MenuItem value=\"stable\">Stable</MenuItem>\n        </TextField>,\n      );\n\n      expect(getByRole('button')).to.have.attribute('id', 'my-select');\n    });\n\n    it('renders a combobox with the appropriate accessible name', () => {"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/TextField/TextField.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Select/Select.test.js",
 "old": "  describe('prop: name', () => {\n    it('should have no id",
 "new": "  describe('prop: native', () => {\n    it('can be labelled with a <label />', () => {\n      const { getByLabelText, container } = render(\n        <React.Fragment>\n          <label htmlFor=\"select\">A select</label>\n          <Select id=\"select\" native />\n        </React.Fragment>,\n      );\n\n      expect(getByLabelText('A select')).to.equal(container.querySelector('select'));\n    });\n\n    it('applies the id to the <select /> of a custom input', () => {\n      const { container } = render(<Select id=\"select\" input={<Input />} native />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'select');\n    });\n\n    it('keeps the id of the input element if there is no id', () => {\n      const { container } = render(<Select input={<Input id=\"input-id\" />} native />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'input-id');\n    });\n\n    it('prefers the id of inputProps', () => {\n      const { container } = render(<Select id=\"select\" inputProps={{ id: 'inner' }} native />);\n\n      expect(container.querySelector('select')).to.have.attribute('id', 'inner');\n    });\n\n    it('has no id by default', () => {\n      const { container } = render(<Select native />);\n\n      expect(container.querySelector('select')).not.to.have.attribute('id');\n    });\n  });\n\n  describe('prop: name', () => {\n    it('should have no id"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Select/Select.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/NativeSelect/NativeSelect.test.js",
 "old": "  describeConformance(",
 "new": "  it('should apply the id to the select element', () => {\n    const wrapper = mount(<NativeSelect {...defaultProps} id=\"native-select\" />);\n    assert.strictEqual(wrapper.find('select').props().id, 'native-select');\n  });\n\n  describeConformance("
}
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{TextField,Select,NativeSelect}/*.test.js 2>&1 | tail -90",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/NativeSelect/NativeSelect.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
exit code 124 (went idle without ending and was stopped), 233.4s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․!!!․․․․․․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․․․
  ․

  52 passing (8s)
  5 failing

  1) <TextField />
       prop: select
         associates the label with the <select /> when native with variant standard:
     AssertionError: expected select.MuiSelect-root.MuiSelect-select.MuiInputBase-input.MuiInput-input.MuiInputBase-inputSelect[aria-invalid="false"] to have an attribute 'id'
      at Context.attribute (packages/material-ui/src/TextField/TextField.test.js:153:46)
      at processImmediate (node:internal/timers:466:21)

  2) <TextField />
       prop: select
         associates the label with the <select /> when native with variant outlined:
     AssertionError: expected select.MuiSelect-root.MuiSelect-select.MuiSelect-outlined.MuiInputBase-input.MuiOutlinedInput-input.MuiInputBase-inputSelect.MuiOutlinedInput-inputSelect[aria-invalid="false"] to have an attribute 'id'
      at Context.attribute (packages/material-ui/src/TextField/TextField.test.js:153:46)
      at processImmediate (node:internal/timers:466:21)

  3) <TextField />
       prop: select
         associates the label with the <select /> when native with variant filled:
     AssertionError: expected select.MuiSelect-root.MuiSelect-select.MuiSelect-filled.MuiInputBase-input.MuiFilledInput-input.MuiInputBase-inputSelect.MuiFilledInput-inputSelect[aria-invalid="false"] to have an attribute 'id'
      at Context.attribute (packages/material-ui/src/TextField/TextField.test.js:153:46)
      at processImmediate (node:internal/timers:466:21)

  4) <Select />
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

  5) <Select />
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




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The TextField cases fail for the reported reason, and a Node version clash with sinon's fake timers is breaking the Select file's performance.mark tests. I'm running my new Select cases with a filter, then fixing it.


~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 100 npx mocha --exit packages/material-ui/src/Select/Select.test.js -g \"prop: native\" 2>&1 | grep -v \"^      at\"",
 "timeout_s": 120
}
~~~

#### 11. bash

~~~
cd /testbed; grep -n '"typescript"' packages/material-ui/package.json; which node; node -v; ls ~/.nvm/versions/node 2>/dev/null; cat docs/pages/api/select.md | sed -n 20,60p
~~~

**Result 10**

~~~
exit code 0, 5.4s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  !!․․․

  3 passing (586ms)
  2 failing

  1) <Select />
       prop: native
         can be labelled with a <label />:
     Error: Found a label with the text of: A select, however no form control was found associated to that label. Make sure you're using the "for" attribute or "aria-labelledby" attribute correctly.

<body>
  <div
    class="app"
    id="app"
  />
  <div>
    <label
      for="select"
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
         applies the id to the <select /> of a custom input:
     AssertionError: expected select.MuiSelect-root.MuiSelect-select.MuiInputBase-input.MuiInput-input.MuiInputBase-inputSelect to have an attribute 'id'




~~~

**Result 11**

~~~
exit code 0, 0.6s
33:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"
/usr/local/nvm/versions/node/v16.20.2/bin/node
v16.20.2



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">autoWidth</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If true, the width of the popover will automatically be set according to the items inside the menu, otherwise it will be at least the width of the select input. |
| <span class="prop-name">children</span> | <span class="prop-type">node</span> |  | The option elements to populate the select with. Can be some `MenuItem` when `native` is false and `option` when `native` is true.<br>⚠️The `MenuItem` elements **must** be direct descendants when `native` is false. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">defaultValue</span> | <span class="prop-type">any</span> |  | The default element value. Use when the component is not controlled. |
| <span class="prop-name">displayEmpty</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, a value is displayed even if no items are selected.<br>In order to display a meaningful value, a function should be passed to the `renderValue` prop which returns the value to be displayed when no items are selected. You can only use it when the `native` prop is `false` (default). |
| <span class="prop-name">IconComponent</span> | <span class="prop-type">elementType</span> | <span class="prop-default">ArrowDropDownIcon</span> | The icon that displays the arrow. |
| <span class="prop-name">input</span> | <span class="prop-type">element</span> |  | An `Input` element; does not have to be a material-ui specific `Input`. |
| <span class="prop-name">inputProps</span> | <span class="prop-type">object</span> |  | [Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes) applied to the `input` element. When `native` is `true`, the attributes are applied on the `select` element. |
| <span class="prop-name">labelId</span> | <span class="prop-type">string</span> |  | The idea of an element that acts as an additional label. The Select will be labelled by the additional label and the selected value. |
| <span class="prop-name">labelWidth</span> | <span class="prop-type">number</span> | <span class="prop-default">0</span> | The label width to be used on OutlinedInput. This prop is required when the `variant` prop is `outlined`. |
| <span class="prop-name">MenuProps</span> | <span class="prop-type">object</span> |  | Props applied to the [`Menu`](/api/menu/) element. |
| <span class="prop-name">multiple</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If true, `value` must be an array and the menu will support multiple selections. |
| <span class="prop-name">native</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the component will be using a native `select` element. |
| <span class="prop-name">onChange</span> | <span class="prop-type">func</span> |  | Callback function fired when a menu item is selected.<br><br>**Signature:**<br>`function(event: object, child?: object) => void`<br>*event:* The event source of the callback. You can pull out the new value by accessing `event.target.value` (any).<br>*child:* The react element that was selected when `native` is `false` (default). |
| <span class="prop-name">onClose</span> | <span class="prop-type">func</span> |  | Callback fired when the component requests to be closed. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback. |
| <span class="prop-name">onOpen</span> | <span class="prop-type">func</span> |  | Callback fired when the component requests to be opened. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback. |
| <span class="prop-name">open</span> | <span class="prop-type">bool</span> |  | Control `select` open state. You can only use it when the `native` prop is `false` (default). |
| <span class="prop-name">renderValue</span> | <span class="prop-type">func</span> |  | Render the selected value. You can only use it when the `native` prop is `false` (default).<br><br>**Signature:**<br>`function(value: any) => ReactNode`<br>*value:* The `value` provided to the component. |
| <span class="prop-name">SelectDisplayProps</span> | <span class="prop-type">object</span> |  | Props applied to the clickable div element. |
| <span class="prop-name">value</span> | <span class="prop-type">any</span> |  | The input value. Providing an empty string will select no options. This prop is required when the `native` prop is `false` (default). Set to an empty string `''` if you don't want any of the available options to be selected.<br>If the value is an object it must have reference equality with the option in order to be selected. If the value is not an object, the string representation must match with the string representation of the option in order to be selected. |
| <span class="prop-name">variant</span> | <span class="prop-type">'standard'<br>&#124;&nbsp;'outlined'<br>&#124;&nbsp;'filled'</span> | <span class="prop-default">'standard'</span> | The variant to use. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element ([Input](/api/input/)).

## CSS

- Style sheet name: `MuiSelect`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiSelect-root</span> | Styles applied to the select component `root` class.

~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Select/Select.js",
 "old": "      ...(native\n        ? {}\n        : {",
 "new": "      ...(native\n        ? // An undefined id would override the id of the `input` element.\n          id !== undefined && { id }\n        : {"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Select/Select.js (1 replacement(s)).
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; for f in TextField/TextField NativeSelect/NativeSelect InputBase/InputBase; do NODE_ENV=test timeout 100 npx mocha --exit packages/material-ui/src/$f.test.js 2>&1 | tail -30; done\nNODE_ENV=test timeout 100 npx mocha --exit packages/material-ui/src/Select/Select.test.js -i -g \"prop: (onChange|MenuProps)|multiple\" 2>&1 | grep -v \"^      at\"| tail -40\nnpx eslint packages/material-ui/src/{Select,TextField,NativeSelect}; npx prettier --check packages/material-ui/src/Select/Select.js; git diff packages/material-ui/src/Select/Select.js",
 "timeout_s": 400
}
~~~

**Result 13**

~~~
exit code 0, 37.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․

  24 passing (2s)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․

  7 passing (644ms)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  41 passing (1s)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!

  42 passing (3s)
  2 failing

  1) <Select />
       prop: open (controlled)
         should allow to control closing by passing onClose props:
     TypeError: performance.mark is not a function

  2) <Select />
       "after each" hook for "should allow to control closing by passing onClose props":
     TypeError: performance.mark is not a function



Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui/src/Select/Select.js b/packages/material-ui/src/Select/Select.js
index 0fec819d6..c4995a906 100644
--- a/packages/material-ui/src/Select/Select.js
+++ b/packages/material-ui/src/Select/Select.js
@@ -69,7 +69,8 @@ const Select = React.forwardRef(function Select(props, ref) {
       type: undefined, // We render a select. We can ignore the type provided by the `Input`.
       multiple,
       ...(native
-        ? {}
+        ? // An undefined id would override the id of the `input` element.
+          id !== undefined && { id }
         : {
             autoWidth,
             displayEmpty,

~~~

**Assistant**

~~~
The abort skipped the groups after it, so I'll run those separately.
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 100 npx mocha --exit packages/material-ui/src/Select/Select.test.js -g \"prop: (native|name|inputRef|autoFocus|multiple|SelectDisplayProps|displayEmpty|renderValue)|ref object\" 2>&1 | grep -v \"^      at\"| tail -40; git stash list; git status --short",
 "timeout_s": 120
}
~~~

**Result 14**

~~~
exit code 0, 5.0s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`


  ․․․․․․․․․․․․․․․․․․․

  19 passing (1s)

 M package.json
 M packages/material-ui/src/NativeSelect/NativeSelect.test.js
 M packages/material-ui/src/Select/Select.js
 M packages/material-ui/src/Select/Select.test.js
 M packages/material-ui/src/TextField/TextField.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
A native `TextField` select now puts its `id` on the `<select>`, so the label's `for` points to a real element again.

**Cause:** since `labelId` support was added, `Select` took `id` out of its props and only passed it to the non-native display element. With `native`, the `id` was dropped.

**Fix:** in `packages/material-ui/src/Select/Select.js`, `Select` now passes `id` through to the native `<select>`. It does this only when an `id` is given, so `<Select native input={<Input id="…" />}>`, which the docs use, keeps the input's own `id`. An `id` in `inputProps` still wins. No public types changed, because `id` was already accepted.

**With `native` set to `false`:** I changed nothing here. This repo's code already puts the `id` on the visible button element and names it through `aria-labelledby`, and I added a test to confirm the `id` is there.

**Tests:** I added cases for:
- `TextField`: all three variants, the helper text description, no `id`, and non-native
- `Select native`: label association, a custom input, which `id` wins, and no `id`
- `NativeSelect`: the `id` reaches the `<select>`

The new cases that reproduce the bug failed before the fix and pass now. The `TextField`, `NativeSelect` and `InputBase` test files pass, and lint is clean. I didn't run a type-check, since only a `.js` file changed.

**Not fully run:** `Select.test.js` can't finish in this environment. Its fake-timer tests crash with `performance.mark is not a function`, which also happened before the fix, and each crash stops the rest of the file. I ran it in filtered groups instead, and everything that got to run passed apart from those crashes. The fake-timer tests themselves (`onChange`, `MenuProps` and at least one controlled `open` case) weren't checked.
~~~

Session completed.
