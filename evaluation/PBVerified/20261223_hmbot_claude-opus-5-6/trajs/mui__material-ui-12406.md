# mui__material-ui-12406

Local evaluation result: resolved.

Submitted patch SHA-256: `439e6493e75a4772032d22342ecd5996a48f6aa9014b11378499c2da5fbadbae`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat packages/material-ui/src/Input/Textarea.js packages/material-ui/src/Input/Textarea.test.js; ls packages/material-ui/src/Input packages/material-ui/test 2>/dev/null; grep -n '"test\|react-test-renderer\|"react' package.json; git log --oneline -8 -- packages/material-ui/src/Input/Textarea.js
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Input/Input.js | sed -n 150,520p; grep -rln "react-test-renderer" --include=*.js --include=*.md --include=*.json . --exclude-dir=node_modules | head; ls node_modules/react-test-renderer; grep -rn "Ref\b.*null\|test-renderer" packages/material-ui/src --include=*.js | head -40
~~~

**Result 1**

~~~
exit code 0, 1.7s
cbc6828c9 [MobileStepper] Add a LinearProgressProps property (#12404)
81c8d84e4 [docs] Add Tomahawk boilerplate to the related projects (#12393)
f6036ed61 [palette] Better defensive logic (#12402)
72716a537 [Tooltip] Fix hover issues (#12394)
809f0758f [docs] Fix ChipPlayground generated code (#12401)
 M package.json
 M yarn.lock
?? custom-reporter.js
import React from 'react';
import PropTypes from 'prop-types';
import classnames from 'classnames';
import debounce from 'debounce'; // < 1kb payload overhead when lodash/debounce is > 3kb.
import EventListener from 'react-event-listener';
import withStyles from '../styles/withStyles';

const ROWS_HEIGHT = 19;

export const styles = {
  /* Styles applied to the root element. */
  root: {
    position: 'relative', // because the shadow has position: 'absolute',
    width: '100%',
  },
  textarea: {
    width: '100%',
    height: '100%',
    resize: 'none',
    font: 'inherit',
    padding: 0,
    cursor: 'inherit',
    boxSizing: 'border-box',
    lineHeight: 'inherit',
    border: 'none',
    outline: 'none',
    background: 'transparent',
  },
  shadow: {
    // Overflow also needed to here to remove the extra row
    // added to textareas in Firefox.
    overflow: 'hidden',
    // Visibility needed to hide the extra text area on ipads
    visibility: 'hidden',
    position: 'absolute',
    height: 'auto',
    whiteSpace: 'pre-wrap',
  },
};

/**
 * @ignore - internal component.
 */
class Textarea extends React.Component {
  isControlled = this.props.value != null;

  shadowRef = null;

  singlelineShadowRef = null;

  inputRef = null;

  value = null;

  handleResize = debounce(() => {
    this.syncHeightWithShadow();
  }, 166); // Corresponds to 10 frames at 60 Hz.

  constructor(props) {
    super(props);

    // <Input> expects the components it renders to respond to 'value'
    // so that it can check whether they are filled.
    this.value = props.value || props.defaultValue || '';
    this.state = {
      height: Number(props.rows) * ROWS_HEIGHT,
    };
  }

  state = {
    height: null,
  };

  componentDidMount() {
    this.syncHeightWithShadow();
  }

  componentDidUpdate() {
    this.syncHeightWithShadow();
  }

  componentWillUnmount() {
    this.handleResize.clear();
  }

  handleRefInput = ref => {
    this.inputRef = ref;

    const { textareaRef } = this.props;
    if (textareaRef) {
      if (typeof textareaRef === 'function') {
        textareaRef(ref);
      } else {
        textareaRef.current = ref;
      }
    }
  };

  handleRefSinglelineShadow = ref => {
    this.singlelineShadowRef = ref;
  };

  handleRefShadow = ref => {
    this.shadowRef = ref;
  };

  handleChange = event => {
    this.value = event.target.value;

    if (!this.isControlled) {
      // The component is not controlled, we need to update the shallow value.
      this.shadowRef.value = this.value;
      this.syncHeightWithShadow();
    }

    if (this.props.onChange) {
      this.props.onChange(event);
    }
  };

  syncHeightWithShadow() {
    const props = this.props;

    if (this.isControlled) {
      // The component is controlled, we need to update the shallow value.
      this.shadowRef.value = props.value == null ? '' : String(props.value);
    }

    const lineHeight = this.singlelineShadowRef.scrollHeight;
    let newHeight = this.shadowRef.scrollHeight;

    // Guarding for jsdom, where scrollHeight isn't present.
    // See https://github.com/tmpvar/jsdom/issues/1013
    if (newHeight === undefined) {
      return;
    }

    if (Number(props.rowsMax) >= Number(props.rows)) {
      newHeight = Math.min(Number(props.rowsMax) * lineHeight, newHeight);
    }

    newHeight = Math.max(newHeight, lineHeight);

    // Need a large enough different to update the height.
    // This prevents infinite rendering loop.
    if (Math.abs(this.state.height - newHeight) > 1) {
      this.setState({
        height: newHeight,
      });
    }
  }

  render() {
    const {
      classes,
      className,
      defaultValue,
      onChange,
      rows,
      rowsMax,
      textareaRef,
      value,
      ...other
    } = this.props;

    return (
      <div className={classes.root} style={{ height: this.state.height }}>
        <EventListener target="window" onResize={this.handleResize} />
        <textarea
          aria-hidden="true"
          className={classnames(classes.textarea, classes.shadow)}
          readOnly
          ref={this.handleRefSinglelineShadow}
          rows="1"
          tabIndex={-1}
          value=""
        />
        <textarea
          aria-hidden="true"
          className={classnames(classes.textarea, classes.shadow)}
          defaultValue={defaultValue}
          readOnly
          ref={this.handleRefShadow}
          rows={rows}
          tabIndex={-1}
          value={value}
        />
        <textarea
          rows={rows}
          className={classnames(classes.textarea, className)}
          defaultValue={defaultValue}
          value={value}
          onChange={this.handleChange}
          ref={this.handleRefInput}
          {...other}
        />
      </div>
    );
  }
}

Textarea.propTypes = {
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
   */
  defaultValue: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * @ignore
   */
  disabled: PropTypes.bool,
  /**
   * @ignore
   */
  onChange: PropTypes.func,
  /**
   * Number of rows to display when multiline option is set to true.
   */
  rows: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Maximum number of rows to display when multiline option is set to true.
   */
  rowsMax: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
  /**
   * Use that property to pass a ref callback to the native textarea element.
   */
  textareaRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * @ignore
   */
  value: PropTypes.oneOfType([PropTypes.string, PropTypes.number]),
};

Textarea.defaultProps = {
  rows: 1,
};

export default withStyles(styles)(Textarea);
import React from 'react';
import { assert } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import { createShallow, createMount, unwrap } from '../test-utils';
import Textarea from './Textarea';

function assignRefs(wrapper) {
  // refs don't work with shallow renders in enzyme so here we directly define
  // 'this.input', 'this.shadow', etc. for this Textarea via wrapper.instance()
  const inputRef = wrapper.find('textarea').last();
  wrapper.instance().inputRef = inputRef;
  const textareaShadowRef = wrapper.find('textarea').at(2);
  wrapper.instance().shadowRef = textareaShadowRef;
  const singlelineShadowRef = wrapper.find('textarea').first();
  wrapper.instance().singlelineShadowRef = singlelineShadowRef;

  return {
    inputRef,
    singlelineShadowRef,
    textareaShadowRef,
  };
}

const TextareaNaked = unwrap(Textarea);

describe('<Textarea />', () => {
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow({ disableLifecycleMethods: true });
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render 3 textareas', () => {
    const wrapper = shallow(<TextareaNaked classes={{}} />);
    assert.strictEqual(wrapper.find('textarea').length, 3);
  });

  it('should change its height when the height of its shadows changes', () => {
    const wrapper = shallow(<TextareaNaked classes={{}} />);
    assert.strictEqual(wrapper.state().height, 19);

    const refs = assignRefs(wrapper);

    // jsdom doesn't support scroll height so we have to simulate it changing
    // which makes this not so great of a test :(
    refs.textareaShadowRef.scrollHeight = 43;
    refs.singlelineShadowRef.scrollHeight = 43;
    // this is needed to trigger the resize
    refs.inputRef.simulate('change', { target: { value: 'x' } });
    assert.strictEqual(wrapper.state().height, 43);

    refs.textareaShadowRef.scrollHeight = 19;
    refs.singlelineShadowRef.scrollHeight = 19;
    refs.inputRef.simulate('change', { target: { value: '' } });
    assert.strictEqual(wrapper.state().height, 19);
  });

  describe('height behavior', () => {
    let wrapper;

    beforeEach(() => {
      wrapper = mount(<TextareaNaked classes={{}} value="f" />);
    });

    afterEach(() => {
      wrapper.unmount();
    });

    it('should update the height when the value change', () => {
      const instance = wrapper.instance();
      instance.singlelineShadowRef = { scrollHeight: 19 };
      instance.shadowRef = { scrollHeight: 19 };
      wrapper.setProps({ value: 'fo' });
      assert.strictEqual(wrapper.state().height, 19);
      instance.shadowRef = { scrollHeight: 48 };
      wrapper.setProps({ value: 'foooooo' });
      assert.strictEqual(wrapper.state().height, 48);
    });

    it('should respect the rowsMax property', () => {
      const instance = wrapper.instance();
      const rowsMax = 4;
      const lineHeight = 19;
      instance.singlelineShadowRef = { scrollHeight: lineHeight };
      instance.shadowRef = { scrollHeight: lineHeight * 5 };
      wrapper.setProps({ rowsMax });
      assert.strictEqual(wrapper.state().height, lineHeight * rowsMax);
    });
  });

  it('should set filled', () => {
    const wrapper = shallow(<TextareaNaked classes={{}} />);
    assert.strictEqual(wrapper.find('textarea').length, 3);

    const refs = assignRefs(wrapper);
    // this is needed to trigger the resize
    refs.inputRef.simulate('change', { target: { value: 'x' } });
    assert.strictEqual(wrapper.instance().value, 'x');
    // this is needed to trigger the resize
    refs.inputRef.simulate('change', { target: { value: '' } });
    assert.strictEqual(wrapper.instance().value, '');
  });

  describe('prop: textareaRef', () => {
    it('should be able to access the native textarea', () => {
      const handleRef = spy();
      mount(<Textarea textareaRef={handleRef} />);
      assert.strictEqual(handleRef.callCount, 1);
    });
  });

  describe('prop: onChange', () => {
    it('should be call the callback', () => {
      const handleChange = spy();
      const wrapper = shallow(<TextareaNaked classes={{}} value="x" onChange={handleChange} />);
      assert.strictEqual(wrapper.find('textarea').length, 3);

      const refs = assignRefs(wrapper);
      const event = { target: { value: 'xx' } };
      refs.inputRef.simulate('change', event);
      assert.strictEqual(wrapper.instance().value, 'xx');
      assert.strictEqual(handleChange.callCount, 1);
      assert.deepEqual(handleChange.args[0], [event]);
    });
  });

  describe('resize', () => {
    let clock;

    before(() => {
      clock = useFakeTimers();
    });

    after(() => {
      clock.restore();
    });

    it('should handle the resize event', () => {
      const wrapper = shallow(<TextareaNaked classes={{}} />);
      const refs = assignRefs(wrapper);
      refs.textareaShadowRef.scrollHeight = 43;
      refs.singlelineShadowRef.scrollHeight = 43;
      wrapper
        .find('EventListener')
        .at(0)
        .simulate('resize');
      assert.strictEqual(wrapper.state().height, 19);
      clock.tick(166);
      assert.strictEqual(wrapper.state().height, 43);
    });
  });

  describe('prop: textareaRef', () => {
    it('should be able to return the input node via a ref object', () => {
      const ref = React.createRef();
      mount(<Textarea textareaRef={ref} />);
      assert.strictEqual(ref.current.tagName, 'TEXTAREA');
    });
  });
});
packages/material-ui/src/Input:
Input.d.ts
Input.js
Input.test.js
Textarea.d.ts
Textarea.js
Textarea.test.js
index.d.ts
index.js

packages/material-ui/test:
integration
typescript
8:    "react",
9:    "react-component",
42:    "test": "yarn lint && yarn flow && yarn typescript && yarn test:unit",
43:    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
44:    "test:watch": "yarn test:unit --watch",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
46:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
47:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
48:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
54:    "react": "*",
55:    "react-dom": "*"
135:    "react": "^16.4.0",
136:    "react-autosuggest": "^9.3.2",
137:    "react-docgen": "^3.0.0-beta10",
138:    "react-dom": "^16.4.0",
139:    "react-inspector": "^2.2.2",
140:    "react-number-format": "^3.0.2",
141:    "react-redux": "^5.0.6",
142:    "react-router": "^4.2.0",
143:    "react-router-dom": "^4.2.2",
144:    "react-select": "^2.0.0",
145:    "react-swipeable-views": "^0.12.10",
146:    "react-test-renderer": "^16.1.1",
147:    "react-text-mask": "^5.0.2",
c65d419ac [Textarea] Simplification of the code (#12238)
e506d416d [core] Rename node to ref (#12235)
a20780840 [docs] Document the CSS API (#12174)
470c3e5c3 [theme] Add border-radius to the theme (#11847)
66e42d782 [core] Upgrade eslint (#11957)
30edbc8a2 [core] Add React.createRef support (#11757)
3c792b824 [core] Upgrade react and marked (#11689)
3630ac86e [core] Remove lodash 💃 (#11521)

~~~

**Result 2**

~~~
exit code 0, 0.9s
      // Make the flex item shrink with Firefox
      minWidth: 0,
      flexGrow: 1,
      '&::-webkit-input-placeholder': placeholder,
      '&::-moz-placeholder': placeholder, // Firefox 19+
      '&:-ms-input-placeholder': placeholder, // IE 11
      '&::-ms-input-placeholder': placeholder, // Edge
      '&:focus': {
        outline: 0,
      },
      // Reset Firefox invalid required input style
      '&:invalid': {
        boxShadow: 'none',
      },
      '&::-webkit-search-decoration': {
        // Remove the padding when type=search.
        '-webkit-appearance': 'none',
      },
      // Show and hide the placeholder logic
      'label[data-shrink=false] + $formControl &': {
        '&::-webkit-input-placeholder': placeholderHidden,
        '&::-moz-placeholder': placeholderHidden, // Firefox 19+
        '&:-ms-input-placeholder': placeholderHidden, // IE 11
        '&::-ms-input-placeholder': placeholderHidden, // Edge
        '&:focus::-webkit-input-placeholder': placeholderVisible,
        '&:focus::-moz-placeholder': placeholderVisible, // Firefox 19+
        '&:focus:-ms-input-placeholder': placeholderVisible, // IE 11
        '&:focus::-ms-input-placeholder': placeholderVisible, // Edge
      },
      '&$disabled': {
        opacity: 1, // Reset iOS opacity
      },
    },
    /* Styles applied to the `input` element if `margin="dense"`. */
    inputMarginDense: {
      paddingTop: 4 - 1,
    },
    /* Styles applied to the `input` element if `multiline={true}`. */
    inputMultiline: {
      resize: 'none',
      padding: 0,
    },
    /* Styles applied to the `input` element if `type` is not "text"`. */
    inputType: {
      // type="date" or type="time", etc. have specific styles we need to reset.
      height: '1.1875em', // Reset (19px), match the native input line-height
    },
    /* Styles applied to the `input` element if `type="search"`. */
    inputTypeSearch: {
      // Improve type search style.
      '-moz-appearance': 'textfield',
      '-webkit-appearance': 'textfield',
    },
  };
};

function formControlState(props, context) {
  let disabled = props.disabled;
  let error = props.error;
  let margin = props.margin;
  let required = props.required;

  if (context && context.muiFormControl) {
    if (typeof disabled === 'undefined') {
      disabled = context.muiFormControl.disabled;
    }
    if (typeof error === 'undefined') {
      error = context.muiFormControl.error;
    }
    if (typeof margin === 'undefined') {
      margin = context.muiFormControl.margin;
    }
    if (typeof required === 'undefined') {
      required = context.muiFormControl.required;
    }
  }

  return {
    disabled,
    error,
    margin,
    required,
  };
}

class Input extends React.Component {
  isControlled = this.props.value != null;

  input = null; // Holds the input reference

  constructor(props, context) {
    super(props, context);

    if (this.isControlled) {
      this.checkDirty(props);
    }

    const componentWillReceiveProps = (nextProps, nextContext) => {
      // The blur won't fire when the disabled state is set on a focused input.
      // We need to book keep the focused state manually.
      if (
        !formControlState(this.props, this.context).disabled &&
        formControlState(nextProps, nextContext).disabled
      ) {
        this.setState({
          focused: false,
        });
      }
    };

    const componentWillUpdate = (nextProps, nextState, nextContext) => {
      // Book keep the focused state.
      if (
        !formControlState(this.props, this.context).disabled &&
        formControlState(nextProps, nextContext).disabled
      ) {
        const { muiFormControl } = this.context;
        if (muiFormControl && muiFormControl.onBlur) {
          muiFormControl.onBlur();
        }
      }
    };

    // Support for react >= 16.3.0 && < 17.0.0
    /* istanbul ignore else */
    if (React.createContext) {
      this.UNSAFE_componentWillReceiveProps = componentWillReceiveProps;
      this.UNSAFE_componentWillUpdate = componentWillUpdate;
    } else {
      this.componentWillReceiveProps = componentWillReceiveProps;
      this.componentWillUpdate = componentWillUpdate;
    }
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
    if (formControlState(this.props, this.context).disabled) {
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

  handleChange = event => {
    if (!this.isControlled) {
      this.checkDirty(this.inputRef);
    }

    // Perform in the willUpdate
    if (this.props.onChange) {
      this.props.onChange(event);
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

    if (refProp) {
      if (typeof refProp === 'function') {
        refProp(ref);
      } else {
        refProp.current = ref;
      }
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
      disabled: disabledProp,
      disableUnderline,
      endAdornment,
      error: errorProp,
      fullWidth,
      id,
      inputComponent,
      inputProps: { className: inputPropsClassName, ...inputPropsProp } = {},
      inputRef,
      margin: marginProp,
      multiline,
      name,
      onBlur,
      onChange,
      onEmpty,
      onFilled,
      onFocus,
      onKeyDown,
      onKeyUp,
      placeholder,
      readOnly,
      rows,
      rowsMax,
      startAdornment,
      type,
      value,
      ...other
    } = this.props;

    const { muiFormControl } = this.context;
    const { disabled, error, margin, required } = formControlState(this.props, this.context);

    const className = classNames(
      classes.root,
      {
        [classes.disabled]: disabled,
        [classes.error]: error,
        [classes.fullWidth]: fullWidth,
        [classes.focused]: this.state.focused,
        [classes.formControl]: muiFormControl,
        [classes.multiline]: multiline,
        [classes.underline]: !disableUnderline,
      },
      classNameProp,
    );

    const inputClassName = classNames(
      classes.input,
      {
        [classes.disabled]: disabled,
        [classes.inputType]: type !== 'text',
        [classes.inputTypeSearch]: type === 'search',
        [classes.inputMultiline]: multiline,
        [classes.inputMarginDense]: margin === 'dense',
      },
      inputPropsClassName,
    );

    let InputComponent = 'input';
    let inputProps = {
      ...inputPropsProp,
      ref: this.handleRefInput,
    };

    if (inputComponent) {
      InputComponent = inputComponent;
      inputProps = {
        // Rename ref to inputRef as we don't know the
        // provided `inputComponent` structure.
        inputRef: this.handleRefInput,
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
    }

    return (
      <div className={className} {...other}>
        {startAdornment}
        <InputComponent
          aria-invalid={error}
          autoComplete={autoComplete}
          autoFocus={autoFocus}
          className={inputClassName}
          defaultValue={defaultValue}
          disabled={disabled}
          id={id}
          name={name}
          onBlur={this.handleBlur}
          onChange={this.handleChange}
          onFocus={this.handleFocus}
          onKeyDown={onKeyDown}
          onKeyUp={onKeyUp}
          placeholder={placeholder}
          readOnly={readOnly}
          required={required}
          rows={rows}
          type={type}
          value={value}
          {...inputProps}
        />
        {endAdornment}
      </div>
    );
  }
}

Input.propTypes = {
  /**
   * This property helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it here:
./package.json
./flow-typed/npm/react-test-renderer_vx.x.x.js
LICENSE
README.md
cjs
index.js
package.json
shallow.js
umd
packages/material-ui/src/Chip/Chip.js:170:  chipRef = null;
packages/material-ui/src/RootRef/RootRef.js:51:      setRef(prevProps.rootRef, null);
packages/material-ui/src/RootRef/RootRef.js:57:    setRef(this.props.rootRef, null);
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js:485:    wrapper.instance().handlePaperRef(null);
packages/material-ui/src/Menu/Menu.js:34:  menuListRef = null;
packages/material-ui/src/Popover/Popover.js:86:  paperRef = null;
packages/material-ui/src/Tooltip/Tooltip.js:70:  childrenRef = null;
packages/material-ui/src/Select/SelectInput.js:15:  displayRef = null;
packages/material-ui/src/Modal/Modal.js:51:  modalRef = null;
packages/material-ui/src/Modal/Modal.js:53:  dialogRef = null;
packages/material-ui/src/MenuList/MenuList.js:12:  listRef = null;
packages/material-ui/src/MenuList/MenuList.js:14:  selectedItemRef = null;
packages/material-ui/src/Input/Textarea.js:47:  shadowRef = null;
packages/material-ui/src/Input/Textarea.js:49:  singlelineShadowRef = null;
packages/material-ui/src/Input/Textarea.js:51:  inputRef = null;
packages/material-ui/src/Input/Textarea.js:126:      this.shadowRef.value = props.value == null ? '' : String(props.value);

~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui/src/Input/Input.js | sed -n 1,50p; git log --oneline -i --grep="test-renderer\|jest\|snapshot\|null ref" | head -20; git show c65d419ac --stat; git show c65d419ac -- packages/material-ui/src/Input/Textarea.js; git diff package.json; cat .mocharc* test/mocha.opts; ls packages/material-ui/test/integration; grep -n "describe(\|  it(" packages/material-ui/src/Input/Input.test.js packages/material-ui/src/TextField/TextField.test.js; grep -rn "Ref\.\|findDOMNode" packages/material-ui/src --include=*.js | grep -v test.js | grep -v "Ref.current = "
~~~

**Result 3**

~~~
exit code 0, 1.4s
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import Textarea from './Textarea';

// Supports determination of isControlled().
// Controlled input accepts its current value as a prop.
//
// @see https://facebook.github.io/react/docs/forms.html#controlled-components
// @param value
// @returns {boolean} true if string (including '') or number (including zero)
export function hasValue(value) {
  return value != null && !(Array.isArray(value) && value.length === 0);
}

// Determine if field is empty or filled.
// Response determines if label is presented above field or as placeholder.
//
// @param obj
// @param SSR
// @returns {boolean} False when not present or empty string.
//                    True when any number or string with length.
export function isFilled(obj, SSR = false) {
  return (
    obj &&
    ((hasValue(obj.value) && obj.value !== '') ||
      (SSR && hasValue(obj.defaultValue) && obj.defaultValue !== ''))
  );
}

// Determine if an Input is adorned on start.
// It's corresponding to the left with LTR.
//
// @param obj
// @returns {boolean} False when no adornments.
//                    True when adorned at the start.
export function isAdornedStart(obj) {
  return obj.startAdornment;
}

export const styles = theme => {
  const light = theme.palette.type === 'light';
  const placeholder = {
    color: 'currentColor',
    opacity: light ? 0.42 : 0.5,
    transition: theme.transitions.create('opacity', {
      duration: theme.transitions.duration.shorter,
    }),
  };
bacb056ca [core] More aggressive transpilation (#11492)
97ef906be [core] Add esm bundle to start tracking treeshakability (#11489)
e509b0f9f [core] Bundle UMD with rollup (#11360)
8ecf76fa6 Fix test-utils paths for theme and MUIThemeProvider (#6493)
1789ad3de let -> const + extra check to avoid null reference.
5ea3cc152 Merge pull request #186 from jcouyang/master
9d65b0810 require react/addons instead so jest test will not pop up addons from undefine error
commit c65d419ac8bab183d3a8af41de45205479fa1a13
Author: [author removed]
Date:   Sun Jul 22 19:57:31 2018 +0200

    [Textarea] Simplification of the code (#12238)

 packages/material-ui/src/Input/Textarea.js      | 30 ++++++++++++-------------
 packages/material-ui/src/Input/Textarea.test.js | 15 +++++++------
 2 files changed, 22 insertions(+), 23 deletions(-)
commit c65d419ac8bab183d3a8af41de45205479fa1a13
Author: [author removed]
Date:   Sun Jul 22 19:57:31 2018 +0200

    [Textarea] Simplification of the code (#12238)

diff --git a/packages/material-ui/src/Input/Textarea.js b/packages/material-ui/src/Input/Textarea.js
index 60b26ebf5..8dfa1a7ae 100644
--- a/packages/material-ui/src/Input/Textarea.js
+++ b/packages/material-ui/src/Input/Textarea.js
@@ -27,7 +27,6 @@ export const styles = {
     background: 'transparent',
   },
   shadow: {
-    resize: 'none',
     // Overflow also needed to here to remove the extra row
     // added to textareas in Firefox.
     overflow: 'hidden',
@@ -43,6 +42,8 @@ export const styles = {
  * @ignore - internal component.
  */
 class Textarea extends React.Component {
+  isControlled = this.props.value != null;
+
   shadowRef = null;

   singlelineShadowRef = null;
@@ -106,7 +107,7 @@ class Textarea extends React.Component {
   handleChange = event => {
     this.value = event.target.value;

-    if (typeof this.props.value === 'undefined' && this.shadowRef) {
+    if (!this.isControlled) {
       // The component is not controlled, we need to update the shallow value.
       this.shadowRef.value = this.value;
       this.syncHeightWithShadow();
@@ -119,12 +120,9 @@ class Textarea extends React.Component {

   syncHeightWithShadow() {
     const props = this.props;
-    if (!this.shadowRef || !this.singlelineShadowRef) {
-      return;
-    }

-    // The component is controlled, we need to update the shallow value.
-    if (typeof props.value !== 'undefined') {
+    if (this.isControlled) {
+      // The component is controlled, we need to update the shallow value.
       this.shadowRef.value = props.value == null ? '' : String(props.value);
     }

@@ -169,22 +167,22 @@ class Textarea extends React.Component {
       <div className={classes.root} style={{ height: this.state.height }}>
         <EventListener target="window" onResize={this.handleResize} />
         <textarea
+          aria-hidden="true"
+          className={classnames(classes.textarea, classes.shadow)}
+          readOnly
           ref={this.handleRefSinglelineShadow}
-          className={classnames(classes.shadow, classes.textarea)}
-          tabIndex={-1}
           rows="1"
-          readOnly
-          aria-hidden="true"
+          tabIndex={-1}
           value=""
         />
         <textarea
-          ref={this.handleRefShadow}
-          className={classnames(classes.shadow, classes.textarea)}
-          tabIndex={-1}
-          rows={rows}
           aria-hidden="true"
-          readOnly
+          className={classnames(classes.textarea, classes.shadow)}
           defaultValue={defaultValue}
+          readOnly
+          ref={this.handleRefShadow}
+          rows={rows}
+          tabIndex={-1}
           value={value}
         />
         <textarea
diff --git a/package.json b/package.json
index 94d17b2a4..9bdd03db6 100644
--- a/package.json
+++ b/package.json
@@ -66,8 +66,14 @@
     "@babel/preset-react": "7.0.0-beta.42",
     "@babel/preset-stage-1": "7.0.0-beta.42",
     "@babel/register": "7.0.0-beta.42",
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
     "autosuggest-highlight": "^
...[6182 characters omitted]...
ackages/material-ui/src/Input/Input.test.js:471:  describe('prop: inputProps', () => {
packages/material-ui/src/Input/Input.test.js:472:    it('should apply the props on the input', () => {
packages/material-ui/src/Input/Input.test.js:480:    it('should be able to get a ref', () => {
packages/material-ui/src/Input/Input.test.js:487:  describe('prop: startAdornment, prop: endAdornment', () => {
packages/material-ui/src/Input/Input.test.js:488:    it('should render adornment before input', () => {
packages/material-ui/src/Input/Input.test.js:496:    it('should render adornment after input', () => {
packages/material-ui/src/Input/Input.test.js:505:  describe('prop: inputRef', () => {
packages/material-ui/src/Input/Input.test.js:506:    it('should be able to return the input node via a ref object', () => {
packages/material-ui/src/Input/Input.test.js:512:    it('should be able to return the textarea node via a ref object', () => {
packages/material-ui/src/TextField/TextField.test.js:11:describe('<TextField />', () => {
packages/material-ui/src/TextField/TextField.test.js:24:  describe('shallow', () => {
packages/material-ui/src/TextField/TextField.test.js:31:    describe('structure', () => {
packages/material-ui/src/TextField/TextField.test.js:32:      it('should be a FormControl', () => {
packages/material-ui/src/TextField/TextField.test.js:36:      it('should pass className to the FormControl', () => {
packages/material-ui/src/TextField/TextField.test.js:41:      it('should pass margin to the FormControl', () => {
packages/material-ui/src/TextField/TextField.test.js:46:      it('should have an Input as the only child', () => {
packages/material-ui/src/TextField/TextField.test.js:51:      it('should forward the multiline prop to Input', () => {
packages/material-ui/src/TextField/TextField.test.js:56:      it('should forward the fullWidth prop to Input', () => {
packages/material-ui/src/TextField/TextField.test.js:62:    describe('with a label', () => {
packages/material-ui/src/TextField/TextField.test.js:67:      it('should have 2 children', () => {
packages/material-ui/src/TextField/TextField.test.js:71:      it('should have an InputLabel as the first child', () => {
packages/material-ui/src/TextField/TextField.test.js:75:      it('should apply the className to the InputLabel', () => {
packages/material-ui/src/TextField/TextField.test.js:80:      it('should have an Input as the second child', () => {
packages/material-ui/src/TextField/TextField.test.js:85:    describe('with a helper text', () => {
packages/material-ui/src/TextField/TextField.test.js:90:      it('should have 2 children', () => {
packages/material-ui/src/TextField/TextField.test.js:94:      it('should have an FormHelperText as the second child', () => {
packages/material-ui/src/TextField/TextField.test.js:98:      it('should apply the className to the FormHelperText', () => {
packages/material-ui/src/TextField/TextField.test.js:103:      it('should have an Input as the first child', () => {
packages/material-ui/src/TextField/TextField.test.js:108:    describe('prop: InputProps', () => {
packages/material-ui/src/TextField/TextField.test.js:109:      it('should apply additional properties to the Input component', () => {
packages/material-ui/src/TextField/TextField.test.js:116:  describe('prop: InputProps', () => {
packages/material-ui/src/TextField/TextField.test.js:117:    it('should apply additional properties to the Input component', () => {
packages/material-ui/src/TextField/TextField.test.js:123:  describe('prop: select', () => {
packages/material-ui/src/TextField/TextField.test.js:124:    it('should be able to render a select as expected', () => {
packages/material-ui/src/Collapse/Collapse.js:59:    const wrapperHeight = this.wrapperRef ? this.wrapperRef.clientHeight : 0;
packages/material-ui/src/Collapse/Collapse.js:90:    const wrapperHeight = this.wrapperRef ? this.wrapperRef.clientHeight : 0;
packages/material-ui/src/Collapse/Collapse.js:100:    const wrapperHeight = this.wrapperRef ? this.wrapperRef.clientHeight : 0;
packages/material-ui/src/Popper/Popper.js:95:    const popperNode = ReactDOM.findDOMNode(this);
packages/material-ui/src/Portal/Portal.js:9:  return ReactDOM.findDOMNode(container) || defaultContainer;
packages/material-ui/src/Portal/Portal.js:13:  return ownerDocument(ReactDOM.findDOMNode(element));
packages/material-ui/src/Portal/Portal.js:50:      this.mountNode = ReactDOM.findDOMNode(this).parentElement;
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:21:    this.node = ReactDOM.findDOMNode(this);
packages/material-ui/src/Chip/Chip.js:199:        this.chipRef.blur();
packages/material-ui/src/RootRef/RootRef.js:31: *     console.log(this.domRef.current); // DOM node
packages/material-ui/src/RootRef/RootRef.js:46:    setRef(this.props.rootRef, ReactDOM.findDOMNode(this));
packages/material-ui/src/RootRef/RootRef.js:52:      setRef(this.props.rootRef, ReactDOM.findDOMNode(this));
packages/material-ui/src/RootRef/RootRef.js:65:RootRef.propTypes = {
packages/material-ui/src/RootRef/RootRef.js:77:RootRef.propTypes = exactProp(RootRef.propTypes);
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:313:    this.backdrop = node ? ReactDOM.findDOMNode(node) : null;
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:317:    this.paper = node ? ReactDOM.findDOMNode(node) : null;
packages/material-ui/src/Menu/Menu.js:43:    if (!this.menuListRef || !this.menuListRef.selectedItemRef) {
packages/material-ui/src/Menu/Menu.js:44:      return ReactDOM.findDOMNode(this.menuListRef).firstChild;
packages/material-ui/src/Menu/Menu.js:47:    return ReactDOM.findDOMNode(this.menuListRef.selectedItemRef);
packages/material-ui/src/Menu/Menu.js:51:    if (this.menuListRef && this.menuListRef.selectedItemRef) {
packages/material-ui/src/Menu/Menu.js:52:      ReactDOM.findDOMNode(this.menuListRef.selectedItemRef).focus();
packages/material-ui/src/Menu/Menu.js:56:    const menuList = ReactDOM.findDOMNode(this.menuListRef);
packages/material-ui/src/Menu/Menu.js:64:    const menuList = ReactDOM.findDOMNode(this.menuListRef);
packages/material-ui/src/Popover/Popover.js:329:              this.paperRef = ReactDOM.findDOMNode(ref);
packages/material-ui/src/Tooltip/Tooltip.js:109:      !this.childrenRef.disabled || !this.childrenRef.tagName.toLowerCase() === 'button',
packages/material-ui/src/Tooltip/Tooltip.js:124:    // Rerender with this.defaultId and this.childrenRef.
packages/material-ui/src/Tooltip/Tooltip.js:178:    this.childrenRef.setAttribute('title', '');
packages/material-ui/src/ButtonBase/ButtonBase.js:104:    this.button = ReactDOM.findDOMNode(this);
packages/material-ui/src/ButtonBase/TouchRipple.js:138:    const element = fakeElement ? null : ReactDOM.findDOMNode(this);
packages/material-ui/src/Select/SelectInput.js:28:      this.displayRef.focus();
packages/material-ui/src/Select/SelectInput.js:34:      this.displayRef.focus();
packages/material-ui/src/Select/SelectInput.js:50:      menuMinWidth: this.props.autoWidth ? null : this.displayRef.clientWidth,
packages/material-ui/src/Select/SelectInput.js:252:      menuMinWidth = this.displayRef.clientWidth;
packages/material-ui/src/Modal/Modal.js:17:  return ReactDOM.findDOMNode(container) || defaultContainer;
packages/material-ui/src/Modal/Modal.js:114:    this.modalRef.scrollTop = 0;
packages/material-ui/src/Modal/Modal.js:187:    if (this.dialogRef && !this.dialogRef.contains(currentActiveElement)) {
packages/material-ui/src/Modal/Modal.js:188:      this.dialogRef.focus();
packages/material-ui/src/Modal/Modal.js:199:    if (this.dialogRef && !this.dialogRef.contains(currentActiveElement)) {
packages/material-ui/src/Modal/Modal.js:202:      if (!this.dialogRef.hasAttribute('tabIndex')) {
packages/material-ui/src/Modal/Modal.js:211:        this.dialogRef.setAttribute('tabIndex', -1);
packages/material-ui/src/Modal/Modal.js:214:      this.dialogRef.focus();
packages/material-ui/src/MenuList/MenuList.js:60:        this.selectedItemRef.focus();
packages/material-ui/src/MenuList/MenuList.js:136:          this.listRef = ReactDOM.findDOMNode(ref);
packages/material-ui/src/MenuList/MenuList.js:160:                  this.selectedItemRef = ReactDOM.findDOMNode(ref);
packages/material-ui/src/Tabs/ScrollbarSize.js:51:    this.scrollbarHeight = nodeRef.offsetHeight - nodeRef.clientHeight;
packages/material-ui/src/Tabs/ScrollbarSize.js:52:    this.scrollbarWidth = nodeRef.offsetWidth - nodeRef.clientWidth;
packages/material-ui/src/Tabs/Tabs.js:152:      const rect = this.tabsRef.getBoundingClientRect();
packages/material-ui/src/Tabs/Tabs.js:155:        clientWidth: this.tabsRef.clientWidth,
packages/material-ui/src/Tabs/Tabs.js:156:        scrollLeft: this.tabsRef.scrollLeft,
packages/material-ui/src/Tabs/Tabs.js:158:        scrollWidth: this.tabsRef.scrollWidth,
packages/material-ui/src/Tabs/Tabs.js:166:      const children = this.tabsRef.children[0].children;
packages/material-ui/src/Tabs/Tabs.js:178:    this.moveTabsScroll(-this.tabsRef.clientWidth);
packages/material-ui/src/Tabs/Tabs.js:182:    this.moveTabsScroll(this.tabsRef.clientWidth);
packages/material-ui/src/Tabs/Tabs.js:197:    const nextScrollLeft = this.tabsRef.scrollLeft + delta * multiplier;
packages/material-ui/src/Slide/Slide.js:178:      this.transitionRef.style.visibility = 'inherit';
packages/material-ui/src/Slide/Slide.js:220:            this.transitionRef = ReactDOM.findDOMNode(ref);
packages/material-ui/src/Input/Textarea.js:112:      this.shadowRef.value = this.value;
packages/material-ui/src/Input/Textarea.js:126:      this.shadowRef.value = props.value == null ? '' : String(props.value);
packages/material-ui/src/Input/Textarea.js:129:    const lineHeight = this.singlelineShadowRef.scrollHeight;
packages/material-ui/src/Input/Textarea.js:130:    let newHeight = this.shadowRef.scrollHeight;
packages/material-ui/src/Tab/Tab.js:142:      const labelWrapped = this.labelRef.getClientRects().length > 1;

~~~

#### 4. create

~~~
{
 "path": "/testbed/packages/material-ui/src/zz.test.js",
 "content": "import React from 'react';\nimport TestRenderer from 'react-test-renderer';\nimport * as M from './index';\n\nconst noop = () => {};\nconst cases = {\n  multiline: <M.TextField multiline />,\n  multilineControlled: <M.TextField multiline value=\"a\" />,\n  multilineDefault: <M.TextField multiline defaultValue=\"a\" />,\n  multilineRows: <M.TextField multiline rows={3} />,\n  multilineRowsMax: <M.TextField multiline rows={3} rowsMax={4} />,\n  single: <M.TextField />,\n  singleControlled: <M.TextField value=\"a\" />,\n  outlinedless: <M.Input />,\n  inputMultiline: <M.Input multiline />,\n  select: (\n    <M.Select value={1}>\n      <M.MenuItem value={1}>a</M.MenuItem>\n    </M.Select>\n  ),\n  selectAutoFocus: (\n    <M.Select value={1} autoFocus>\n      <M.MenuItem value={1}>a</M.MenuItem>\n    </M.Select>\n  ),\n  native: <M.Select native />,\n  button: <M.Button>a</M.Button>,\n  checkbox: <M.Checkbox />,\n  tabs: (\n    <M.Tabs value={0} onChange={noop}>\n      <M.Tab label=\"a\" />\n    </M.Tabs>\n  ),\n  tabsScroll: (\n    <M.Tabs value={0} onChange={noop} scrollable scrollButtons=\"on\">\n      <M.Tab label=\"a\" />\n    </M.Tabs>\n  ),\n  tooltip: (\n    <M.Tooltip title=\"a\">\n      <span>a</span>\n    </M.Tooltip>\n  ),\n  menuList: (\n    <M.MenuList>\n      <M.MenuItem>a</M.MenuItem>\n    </M.MenuList>\n  ),\n  listItem: <M.ListItem button>a</M.ListItem>,\n  collapse: <M.Collapse in>a</M.Collapse>,\n  gridlist: (\n    <M.GridListTile>\n      <img alt=\"a\" />\n    </M.GridListTile>\n  ),\n};\n\ndescribe('explore', () => {\n  Object.keys(cases).forEach(k => {\n    it(k, () => {\n      const r = TestRenderer.create(cases[k]);\n      r.toJSON();\n      r.update(React.cloneElement(cases[k], { className: 'x' }));\n      r.unmount();\n    });\n  });\n});\n"
}
~~~

**Result 4**

~~~
Created /testbed/packages/material-ui/src/zz.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
The cause is clear: c65d419ac ("Simplification of the code") removed the null guards from Textarea. I'll check which components fail under the test renderer.
~~~

#### 5. bash

~~~
cd /testbed; cat test/mocha.opts; NODE_ENV=test npx mocha packages/material-ui/src/zz.test.js 2>&1 | grep -v "^ *at .*node_modules" | head -150
~~~

#### 6. bash

~~~
cd /testbed; sed -n 15,70p packages/material-ui/src/Select/SelectInput.js; sed -n 1,35p packages/material-ui/src/Input/Input.test.js; sed -n 1,30p packages/material-ui/src/TextField/TextField.test.js; sed -n 110,150p packages/material-ui/src/TextField/TextField.test.js; git log --oneline -5 -- packages/material-ui/src/Select/SelectInput.js; git show c65d419ac -- packages/material-ui/src/Input/Textarea.test.js; sed -n 95,130p packages/material-ui/src/Tooltip/Tooltip.js
~~~

**Result 5**

~~~
exit code 0, 50.7s
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js

Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
    at Context.<anonymous> (/testbed/packages/material-ui/src/zz.test.js:61:30)
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'scrollHeight')
    at Textarea.syncHeightWithShadow (/testbed/packages/material-ui/src/Input/Textarea.js:129:49)
    at Textarea.componentDidMount (/testbed/packages/material-ui/src/Input/Textarea.js:75:10)
    at Context.<anonymous> (/testbed/packages/material-ui/src/zz.test.js:61:30)
    at processImmediate (node:internal/timers:466:21)

  !․․․․․․․․․․․․․․․․․․․․

  20 passing (898ms)
  1 failing

  1) explore
       multiline:
     Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
    at Context.<anonymous> (/testbed/packages/material-ui/src/zz.test.js:61:30)
    at processImmediate (node:internal/timers:466:21)
  Error: Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
      at Context.<anonymous> (packages/material-ui/src/zz.test.js:61:30)
      at processImmediate (node:internal/timers:466:21)
      at console.error (test/utils/consoleError.js:8:5)
      at VirtualConsole.emit (node:events:513:28)
      at Context.<anonymous> (packages/material-ui/src/zz.test.js:61:30)
      at processImmediate (node:internal/timers:466:21)




~~~

**Result 6**

~~~
exit code 0, 1.2s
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

import React from 'react';
import PropTypes from 'prop-types';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createShallow, createMount, getClasses, unwrap } from '../test-utils';
import InputAdornment from '../InputAdornment';
import Textarea from './Textarea';
import Input, { hasValue, isFilled } from './Input';

describe('<Input />', () => {
  let shallow;
  let classes;
  let mount;
  const NakedInput = unwrap(Input);

  before(() => {
    shallow = createShallow({ untilSelector: 'Input' });
    mount = createMount();
    classes = getClasses(<Input />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a <div />', () => {
    const wrapper = shallow(<Input />);
    assert.strictEqual(wrapper.name(), 'div');
    assert.strictEqual(wrapper.hasClass(classes.root), true);
    assert.strictEqual(
      wrapper.hasClass(classes.underline),
      true,
      'should have the underline class',
    );
  });
import React from 'react';
import { assert } from 'chai';
import { createShallow, createMount } from '../test-utils';
import Input from '../Input';
import InputLabel from '../InputLabel';
import FormHelperText from '../FormHelperText';
import FormControl from '../FormControl';
import TextField from './TextField';
import Select from '../Select';

describe('<TextField />', () => {
  let shallow;
  let mount;

  before(() => {
    shallow = createShallow();
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  describe('shallow', () => {
    let wrapper;

    beforeEach(() => {
      wrapper = shallow(<TextField />);
    });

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
      );
    });
  });
});
e506d416d [core] Rename node to ref (#12235)
969042a01 [Select] Simpler onChange event.target logic (#12231)
2af3c82e4 [Tooltip] Rework the implementation (#12085)
c377e618d [core] Warn about Children.map & Fragment (#12021)
91ecbbd79 [Select] Fix some W3C issues (#11983)
commit c65d419ac8bab183d3a8af41de45205479fa1a13
Author: [author removed]
Date:   Sun Jul 22 19:57:31 2018 +0200

    [Textarea] Simplification of the code (#12238)

diff --git a/packages/material-ui/src/Input/Textarea.test.js b/packages/material-ui/src/Input/Textarea.test.js
index 03262f5a6..7372a4db5 100644
--- a/packages/material-ui/src/Input/Textarea.test.js
+++ b/packages/material-ui/src/Input/Textarea.test.js
@@ -21,12 +21,14 @@ function assignRefs(wrapper) {
   };
 }

+const TextareaNaked = unwrap(Textarea);
+
 describe('<Textarea />', () => {
   let shallow;
   let mount;

   before(() => {
-    shallow = createShallow({ dive: true });
+    shallow = createShallow({ disableLifecycleMethods: true });
     mount = createMount();
   });

@@ -35,12 +37,12 @@ describe('<Textarea />', () => {
   });

   it('should render 3 textareas', () => {
-    const wrapper = shallow(<Textarea />);
+    const wrapper = shallow(<TextareaNaked classes={{}} />);
     assert.strictEqual(wrapper.find('textarea').length, 3);
   });

   it('should change its height when the height of its shadows changes', () => {
-    const wrapper = shallow(<Textarea />);
+    const wrapper = shallow(<TextareaNaked classes={{}} />);
     assert.strictEqual(wrapper.state().height, 19);

     const refs = assignRefs(wrapper);
@@ -63,7 +65,6 @@ describe('<Textarea />', () => {
     let wrapper;

     beforeEach(() => {
-      const TextareaNaked = unwrap(Textarea);
       wrapper = mount(<TextareaNaked classes={{}} value="f" />);
     });

@@ -94,7 +95,7 @@ describe('<Textarea />', () => {
   });

   it('should set filled', () => {
-    const wrapper = shallow(<Textarea />);
+    const wrapper = shallow(<TextareaNaked classes={{}} />);
     assert.strictEqual(wrapper.find('textarea').length, 3);

     const refs = assignRefs(wrapper);
@@ -117,7 +118,7 @@ describe('<Textarea />', () => {
   describe('prop: onChange', () => {
     it('should be call the callback', () => {
       const handleChange = spy();
-      const wrapper = shallow(<Textarea value="x" onChange={handleChange} />);
+      const wrapper = shallow(<TextareaNaked classes={{}} value="x" onChange={handleChange} />);
       assert.strictEqual(wrapper.find('textarea').length, 3);

       const refs = assignRefs(wrapper);
@@ -141,7 +142,7 @@ describe('<Textarea />', () => {
     });

     it('should handle the resize event', () => {
-      const wrapper = shallow(<Textarea />);
+      const wrapper = shallow(<TextareaNaked classes={{}} />);
       const refs = assignRefs(wrapper);
       refs.textareaShadowRef.scrollHeight = 43;
       refs.singlelineShadowRef.scrollHeight = 43;

    this.isControlled = props.open != null;
    this.state = {
      open: null,
    };

    if (!this.isControlled) {
      // not controlled, use internal state
      this.state.open = false;
    }
  }

  componentDidMount() {
    warning(
      !this.childrenRef.disabled || !this.childrenRef.tagName.toLowerCase() === 'button',
      [
        'Material-UI: you are providing a disabled `button` child to the Tooltip component.',
        'A disabled element does not fire events.',
        "Tooltip needs to listen to the child element's events to display the title.",
        '',
        'Place a `div` container on top of the element.',
      ].join('\n'),
    );

    // Fallback to this default id when possible.
    // Use the random value for client side rendering only.
    // We can't use it server side.
    this.defaultId = `mui-tooltip-${Math.round(Math.random() * 1e5)}`;

    // Rerender with this.defaultId and this.childrenRef.
    if (this.props.open) {
      this.forceUpdate();
    }
  }

  componentWillUnmount() {

~~~

**Assistant**

~~~
A crash in one case seems to be masking the others (Tooltip and controlled multiline can't really pass), so I'll run each case in isolation.
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; cat test/utils/consoleError.js test/utils/setup.js; for k in multilineControlled multilineDefault multilineRows multilineRowsMax inputMultiline single select selectAutoFocus native button checkbox tabs tabsScroll tooltip menuList listItem collapse gridlist; do echo \"== $k\"; NODE_ENV=test timeout 100 npx mocha packages/material-ui/src/zz.test.js -g \"explore $k\\$\" 2>&1 | grep -m3 \"passing\\|failing\\|TypeError\\|Error:\\|Unable\" ; done",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 194.2s
/* eslint-disable no-console */

// Makes sure the tests fails when a PropType validation fails.
function consoleError() {
  console.error = (...args) => {
    // Can't use log as karma is not displaying them.
    console.info(...args);
    throw new Error(...args);
  };
}

module.exports = consoleError;
const createDOM = require('./createDOM');

createDOM();
require('./init');
== multilineControlled
Error: Uncaught [TypeError: Cannot set properties of null (setting 'value')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot set properties of null (setting 'value')
  0 passing (933ms)
== multilineDefault
Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'scrollHeight')
  0 passing (642ms)
== multilineRows
  1 passing (664ms)
== multilineRowsMax
Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'scrollHeight')
  0 passing (724ms)
== inputMultiline
Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'scrollHeight')
  0 passing (522ms)
== single
  1 passing (1s)
== select
  1 passing (597ms)
== selectAutoFocus
Error: Uncaught [TypeError: Cannot read properties of null (reading 'focus')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'focus')
  0 passing (810ms)
== native
  1 passing (431ms)
== button
  1 passing (390ms)
== checkbox
  1 passing (443ms)
== tabs
  1 passing (1s)
== tabsScroll
Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollWidth')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'scrollWidth')
  0 passing (491ms)
== tooltip
Error: The above error occurred in the <WithStyles(Tooltip)> component:
Error: Uncaught [Error: Error: The above error occurred in the <WithStyles(Tooltip)> component:
    at processImmediate (node:internal/timers:466:21) Error: Error: The above error occurred in the <WithStyles(Tooltip)> component:
== menuList
  1 passing (721ms)
== listItem
  1 passing (355ms)
== collapse
  1 passing (481ms)
== gridlist
  1 passing (896ms)

~~~

**Solver note**

~~~
The cause is confirmed: `Textarea` is the regression, and the `rows`-only case passes only because it renders a native textarea. I'm adding the real tests to the project and running them to see them fail before fixing.


~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Input/Textarea.test.js",
 "old": "import { spy, useFakeTimers } from 'sinon';\n",
 "new": "import { spy, useFakeTimers } from 'sinon';\nimport TestRenderer from 'react-test-renderer';\n"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/Input/Textarea.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Input/Textarea.test.js",
 "old": "      assert.strictEqual(ref.current.tagName, 'TEXTAREA');\n    });\n  });\n});",
 "new": "      assert.strictEqual(ref.current.tagName, 'TEXTAREA');\n    });\n  });\n\n  // react-test-renderer, used for the jest snapshots, provides null refs by default.\n  describe('without DOM refs', () => {\n    [\n      ['no value', {}],\n      ['a defaultValue', { defaultValue: 'x' }],\n      ['a value', { value: 'x' }],\n      ['an empty value', { value: '' }],\n      ['rowsMax', { rows: 2, rowsMax: 4 }],\n    ].forEach(([name, props]) => {\n      it(`should mount, update and unmount with ${name}`, () => {\n        const renderer = TestRenderer.create(<Textarea {...props} />);\n        const height = Number(props.rows || 1) * 19;\n        assert.strictEqual(renderer.toJSON().props.style.height, height);\n        renderer.update(<Textarea {...props} className=\"updated\" />);\n        assert.strictEqual(renderer.toJSON().props.style.height, height);\n        assert.strictEqual(renderer.root.findAllByType('textarea').length, 3);\n        renderer.unmount();\n      });\n    });\n\n    [['uncontrolled', {}], ['controlled', { value: 'x' }]].forEach(([name, props]) => {\n      it(`should handle the change event when ${name}`, () => {\n        const handleChange = spy();\n        const renderer = TestRenderer.create(<Textarea {...props} onChange={handleChange} />);\n        const event = { target: { value: 'xx' } };\n        renderer.root.findAllByType('textarea')[2].props.onChange(event);\n        assert.strictEqual(handleChange.callCount, 1);\n        assert.deepEqual(handleChange.args[0], [event]);\n        renderer.unmount();\n      });\n    });\n\n    it('should still use the refs when they are mocked', () => {\n      const renderer = TestRenderer.create(<Textarea value=\"x\" />, {\n        createNodeMock: () => ({ scrollHeight: 43 }),\n      });\n      assert.strictEqual(renderer.toJSON().props.style.height, 43);\n      renderer.unmount();\n    });\n  });\n});"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/Input/Textarea.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TextField/TextField.test.js",
 "old": "import { assert } from 'chai';\n",
 "new": "import { assert } from 'chai';\nimport TestRenderer from 'react-test-renderer';\n"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/TextField/TextField.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TextField/TextField.test.js",
 "old": "  describe('prop: select', () => {",
 "new": "  describe('prop: multiline', () => {\n    it('should render with react-test-renderer', () => {\n      const renderer = TestRenderer.create(<TextField multiline />);\n      assert.strictEqual(renderer.root.findAllByType('textarea').length, 3);\n      renderer.unmount();\n    });\n  });\n\n  describe('prop: select', () => {"
}
~~~

#### 12. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Input/Textarea.test.js packages/material-ui/src/TextField/TextField.test.js 2>&1 | grep -v "^ *at " | tail -60
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/TextField/TextField.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
exit code 0, 20.1s
  11 failing

  1) <Textarea />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  2) <Textarea />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  3) <Textarea />
       without DOM refs
         should mount, update and unmount with no value:
     Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]
  Error: Error: Uncaught [TypeError: Cannot read properties of null (reading 'scrollHeight')]

  4) <Textarea />
       without DOM refs
         should mount, update and unmount with a defaultValue:
     TypeError: Cannot read properties of null (reading 'props')

  5) <Textarea />
       without DOM refs
         should mount, update and unmount with a value:
     TypeError: Cannot read properties of null (reading 'props')

  6) <Textarea />
       without DOM refs
         should mount, update and unmount with an empty value:
     TypeError: Cannot read properties of null (reading 'props')

  7) <Textarea />
       without DOM refs
         should mount, update and unmount with rowsMax:
     TypeError: Cannot read properties of null (reading 'props')

  8) <Textarea />
       without DOM refs
         should handle the change event when uncontrolled:
     Error: Can't access .root on unmounted test renderer

  9) <Textarea />
       without DOM refs
         should handle the change event when controlled:
     Error: Can't access .root on unmounted test renderer

  10) <Textarea />
       without DOM refs
         should still use the refs when they are mocked:
     TypeError: Cannot read properties of null (reading 'props')

  11) <TextField />
       prop: multiline
         should render with react-test-renderer:
     Error: Can't access .root on unmounted test renderer




~~~

**Assistant**

~~~
These fail for the issue's reason. The two `resize` hook failures come from the old sinon on this Node version and have nothing to do with this issue. Now the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Input/Textarea.js",
 "old": "    if (!this.isControlled) {\n      // The component is not controlled, we need to update the shallow value.",
 "new": "    if (!this.isControlled && this.shadowRef) {\n      // The component is not controlled, we need to update the shallow value."
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/Input/Textarea.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Input/Textarea.js",
 "old": "    const props = this.props;\n\n    if (this.isControlled) {",
 "new": "    const props = this.props;\n\n    // Guarding for renderers without DOM refs, like react-test-renderer (jest snapshots).\n    // There is no layout to measure, we keep the current height.\n    if (!this.shadowRef || !this.singlelineShadowRef) {\n      return;\n    }\n\n    if (this.isControlled) {"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/Input/Textarea.js (1 replacement(s)).
~~~

#### 15. bash

~~~
cd /testbed; rm packages/material-ui/src/zz.test.js; NODE_ENV=test npx mocha packages/material-ui/src/Input/*.test.js packages/material-ui/src/TextField/TextField.test.js 2>&1 | grep -v "^ *at " | tail -30; npx eslint packages/material-ui/src/Input packages/material-ui/src/TextField; npx prettier -l packages/material-ui/src/Input/*.js packages/material-ui/src/TextField/*.js; git status --short
~~~

**Result 15**

~~~
exit code 0, 40.8s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․!!․․․․․․․․․․․․․․․․․․․․․․․․․․․

  91 passing (2s)
  2 failing

  1) <Textarea />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  2) <Textarea />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')



(node:1010) [ESLINT_LEGACY_OBJECT_REST_SPREAD] DeprecationWarning: The 'parserOptions.ecmaFeatures.experimentalObjectRestSpread' option is deprecated. Use 'parserOptions.ecmaVersion' instead. (found in "node_modules/eslint-config-airbnb-base/index.js")
(Use `node --trace-deprecation ...` to show where the warning was created)
 M package.json
 M packages/material-ui/src/Input/Textarea.js
 M packages/material-ui/src/Input/Textarea.test.js
 M packages/material-ui/src/TextField/TextField.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`<TextField multiline />` renders under `react-test-renderer` again, so jest snapshots of it no longer crash.

**Cause:** commit c65d419ac ("[Textarea] Simplification of the code") removed the null checks on `Textarea`'s refs. `react-test-renderer` gives null refs by default, so measuring the height crashed on mount.

**Fix:** in `packages/material-ui/src/Input/Textarea.js`, `syncHeightWithShadow()` now does nothing when the refs are missing and keeps the height calculated from `rows`. `handleChange` skips the ref update in the same case but still calls `onChange`. Behaviour in the browser is unchanged, and no public types needed changing.

**Tests:**
- **Coverage:** in `Textarea.test.js` I added null-ref cases for no value, default, controlled and empty values, `rowsMax`, change events and mocked refs. `TextField.test.js` has the issue's own example. They failed before the fix and pass now.
- **Results:** the Input and TextField test files give 91 passing and 2 failing. Both failures are setup/teardown hooks in the existing `resize` tests, where the installed sinon can't fake timers on this Node version. They failed the same way before the fix, so the resize test itself couldn't run here.
- **Not run:** I didn't run the full test suite.

**Other components:** `Select` with `autoFocus`, scrollable `Tabs` and `Tooltip` also crash under `react-test-renderer` without mocked refs. I left them alone because the issue is only about the multiline text field, but they could be worth a follow-up.
~~~

Session completed.
