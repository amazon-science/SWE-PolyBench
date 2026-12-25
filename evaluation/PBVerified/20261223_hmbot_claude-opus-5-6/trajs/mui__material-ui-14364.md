# mui__material-ui-14364

Local evaluation result: resolved.

Submitted patch SHA-256: `96542edbf76792c48af21f66229f7275d1f5b6c788e0e5a442831d10cfcff70c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5; git status --short | head; grep -n '"test\|"version\|typescript"' package.json packages/material-ui/package.json; cat packages/material-ui/src/InputBase/InputBase.js packages/material-ui/src/InputAdornment/InputAdornment.js; ls packages/material-ui/src/FormControl packages/material-ui/src/InputBase packages/material-ui/src/InputAdornment; grep -rln "FormControlContext\|muiFormControl" packages docs/src pages --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build
~~~

#### 2. bash

~~~
cd /testbed/packages/material-ui/src && cat FormControl/FormControl.js FormControl/FormControlContext.js FormControl/withFormControlContext.js FormControl/formControlState.js InputAdornment/InputAdornment.test.js InputAdornment/InputAdornment.d.ts; cat InputBase/InputBase.test.js; git log --oneline -8 -- InputBase InputAdornment FormControl
~~~

**Result 1**

~~~
exit code 0, 1.2s
b5d9b243d [docs] Remove recompose/compose (#14421)
937b1623a [core] Enable innerRef on ListItem and MenuItem (#14423)
cce90f18f [core] Use common copy-files script (#14406)
bd5b8a7b7 [theme] Improve the state warning (#14412)
dcb0ff150 [Drawer] Add 'root' to class declaration (#14408)
 M package.json
 M yarn.lock
?? custom-reporter.js
package.json:5:  "version": "3.9.1",
package.json:35:    "docs:typescript": "cross-env NODE_ENV=development babel docs/src --config-file ./docs/babel.config.ts.js --extensions .tsx --out-dir docs/src",
package.json:47:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:48:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:49:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:50:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
package.json:51:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:52:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
package.json:53:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
package.json:54:    "test:watch": "yarn test:unit --watch",
package.json:55:    "typescript": "lerna run typescript && tslint -p docs/tsconfig.json"
package.json:71:    "@babel/preset-typescript": "^7.1.0",
package.json:194:    "typescript": "3.1.6",
packages/material-ui/package.json:5:  "version": "3.9.1",
packages/material-ui/package.json:31:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui/package.json:32:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""
/* eslint-disable jsx-a11y/click-events-have-key-events, jsx-a11y/no-static-element-interactions */

import React from 'react';
import PropTypes from 'prop-types';
import warning from 'warning';
import classNames from 'classnames';
import { componentPropType } from '@material-ui/utils';
import formControlState from '../FormControl/formControlState';
import FormControlContext from '../FormControl/FormControlContext';
import withFormControlContext from '../FormControl/withFormControlContext';
import withStyles from '../styles/withStyles';
import { setRef } from '../utils/reactHelpers';
import Textarea from './Textarea';
import { isFilled } from './utils';

export const styles = theme => {
  const light = theme.palette.type === 'light';
  const placeholder = {
    color: 'currentColor',
    opacity: light ? 0.42 : 0.5,
    transition: theme.transitions.create('opacity', {
      duration: theme.transitions.duration.shorter,
    }),
  };
  const placeholderHidden = {
    opacity: 0,
  };
  const placeholderVisible = {
    opacity: light ? 0.42 : 0.5,
  };

  return {
    /* Styles applied to the root element. */
    root: {
      // Mimics the default input display property used by browsers for an input.
      fontFamily: theme.typography.fontFamily,
      color: theme.palette.text.primary,
      fontSize: theme.typography.pxToRem(16),
      lineHeight: '1.1875em', // Reset (19px), match the native input line-height
      cursor: 'text',
      display: 'inline-flex',
      alignItems: 'center',
      '&$disabled': {
        color: theme.palette.text.disabled,
        cursor: 'default',
      },
    },
    /* Styles applied to the root element if the component is a descendant of `FormControl`. */
    formControl: {},
    /* Styles applied to the root element if the component is focused. */
    focused: {},
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {},
    /* Styles applied to the root element if `startAdornment` is provided. */
    adornedStart: {},
    /* Styles applied to the root element if `endAdornment` is provided. */
    adornedEnd: {},
    /* Styles applied to the root element if `error={true}`. */
    error: {},
    /* Styles applied to the `input` element if `margin="dense"`. */
    marginDense: {},
    /* Styles applied to the root element if `multiline={true}`. */
    multiline: {
      padding: `${8 - 2}px 0 ${8 - 1}px`,
    },
    /* Styles applied to the root element if `fullWidth={true}`. */
    fullWidth: {
      width: '100%',
    },
    /* Styles applied to the `input` element. */
    input: {
      font: 'inherit',
      color: 'currentColor',
      padding: `${8 - 2}px 0 ${8 - 1}px`,
      border: 0,
      boxSizing: 'content-box',
      background: 'none',
      margin: 0, // Reset for Safari
      // Remove grey highlight
      WebkitTapHighlightColor: 'transparent',
      display: 'block',
      // Make the flex item shrink with Firefox
      minWidth: 0,
      width: '100%', // Fix IE 11 width issue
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
        '&:-ms-input-placeholder': placeholderHidd
...[8536 characters omitted]...
eadOnly}
            required={fcs.required}
            rows={rows}
            value={value}
            {...inputProps}
          />
        </FormControlContext.Provider>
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
  defaultValue: PropTypes.oneOfType([
    PropTypes.string,
    PropTypes.number,
    PropTypes.bool,
    PropTypes.object,
    PropTypes.arrayOf(
      PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool, PropTypes.object]),
    ),
  ]),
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
  inputComponent: componentPropType,
  /**
   * Attributes applied to the `input` element.
   */
  inputProps: PropTypes.object,
  /**
   * Use that property to pass a ref callback to the native input component.
   */
  inputRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * If `dense`, will adjust vertical spacing. This is normally obtained via context from
   * FormControl.
   */
  margin: PropTypes.oneOf(['dense', 'none']),
  /**
   * @ignore
   */
  muiFormControl: PropTypes.object,
  /**
   * If `true`, a textarea element will be rendered.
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
  onClick: PropTypes.func,
  /**
   * @ignore
   */
  onEmpty: PropTypes.func,
  /**
   * @ignore
   */
  onFilled: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * @ignore
   */
  onKeyUp: PropTypes.func,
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
   * @ignore
   */
  renderPrefix: PropTypes.func,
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
    PropTypes.object,
    PropTypes.arrayOf(
      PropTypes.oneOfType([PropTypes.string, PropTypes.number, PropTypes.bool, PropTypes.object]),
    ),
  ]),
};

InputBase.defaultProps = {
  fullWidth: false,
  inputComponent: 'input',
  multiline: false,
  type: 'text',
};

export default withStyles(styles, { name: 'MuiInputBase' })(withFormControlContext(InputBase));
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import { componentPropType } from '@material-ui/utils';
import warning from 'warning';
import Typography from '../Typography';
import withStyles from '../styles/withStyles';
import withFormControlContext from '../FormControl/withFormControlContext';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'flex',
    height: '0.01em', // Fix IE 11 flexbox alignment. To remove at some point.
    maxHeight: '2em',
    alignItems: 'center',
  },
  /* Styles applied to the root element if `variant="filled"`. */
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
  /* Styles applied to the root element if `disablePointerEvents=true`. */
  disablePointerEvents: {
    pointerEvents: 'none',
  },
};

function InputAdornment(props) {
  const {
    children,
    component: Component,
    classes,
    className,
    disablePointerEvents,
    disableTypography,
    muiFormControl,
    position,
    variant: variantProp,
    ...other
  } = props;

  let variant = variantProp;

  if (variantProp && muiFormControl) {
    warning(
      variantProp !== muiFormControl.variant,
      'Material-UI: The `InputAdornment` variant infers the variant property ' +
        'you do not have to provide one.',
    );
  }

  if (muiFormControl && !variant) {
    variant = muiFormControl.variant;
  }

  return (
    <Component
      className={classNames(
        classes.root,
        {
          [classes.filled]: variant === 'filled',
          [classes.positionStart]: position === 'start',
          [classes.positionEnd]: position === 'end',
          [classes.disablePointerEvents]: disablePointerEvents,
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
  component: componentPropType,
  /**
   * Disable pointer events on the root.
   * This allows for the content of the adornment to focus the input on click.
   */
  disablePointerEvents: PropTypes.bool,
  /**
   * If children is a string then disable wrapping in a Typography component.
   */
  disableTypography: PropTypes.bool,
  /**
   * @ignore
   */
  muiFormControl: PropTypes.object,
  /**
   * The position this adornment should appear relative to the `Input`.
   */
  position: PropTypes.oneOf(['start', 'end']),
  /**
   * The variant to use.
   * Note: If you are using the `TextField` component or the `FormControl` component
   * you do not have to set this manually.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

InputAdornment.defaultProps = {
  component: 'div',
  disablePointerEvents: false,
  disableTypography: false,
};

export default withStyles(styles, { name: 'MuiInputAdornment' })(
  withFormControlContext(InputAdornment),
);
packages/material-ui/src/FormControl:
FormControl.d.ts
FormControl.js
FormControl.spec.tsx
FormControl.test.js
FormControlContext.d.ts
FormControlContext.js
formControlState.js
index.d.ts
index.js
withFormControlContext.js

packages/material-ui/src/InputAdornment:
InputAdornment.d.ts
InputAdornment.js
InputAdornment.test.js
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
packages/material-ui/src/InputBase/InputBase.js
packages/material-ui/src/InputBase/InputBase.test.js
packages/material-ui/src/InputLabel/InputLabel.test.js
packages/material-ui/src/InputLabel/InputLabel.js
packages/material-ui/src/FormControl/FormControlContext.js
packages/material-ui/src/FormControl/formControlState.js
packages/material-ui/src/FormControl/FormControlContext.d.ts
packages/material-ui/src/FormControl/withFormControlContext.js
packages/material-ui/src/FormControl/FormControl.test.js
packages/material-ui/src/FormControl/FormControl.js
packages/material-ui/src/internal/SwitchBase.test.js
packages/material-ui/src/internal/SwitchBase.js
packages/material-ui/src/InputAdornment/InputAdornment.js
packages/material-ui/src/FormHelperText/FormHelperText.js
packages/material-ui/src/FormHelperText/FormHelperText.test.js
packages/material-ui/src/NativeSelect/NativeSelect.js
packages/material-ui/src/FormControlLabel/FormControlLabel.test.js
packages/material-ui/src/FormControlLabel/FormControlLabel.js
packages/material-ui/src/Select/Select.js
packages/material-ui/src/FormLabel/FormLabel.js
packages/material-ui/src/FormLabel/FormLabel.test.js

~~~

**Result 2**

~~~
exit code 0, 0.3s
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import { componentPropType } from '@material-ui/utils';
import { isFilled, isAdornedStart } from '../InputBase/utils';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import { isMuiElement } from '../utils/reactHelpers';
import FormControlContext from './FormControlContext';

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
 * Relying on the context provides high flexibility and ensures that the state always stays
 * consistent across the children of the `FormControl`.
 * This context is used by the following components:
 *  - FormLabel
 *  - FormHelperText
 *  - Input
 *  - InputLabel
 *
 * ⚠️ Only one input can be used within a FormControl.
 */
class FormControl extends React.Component {
  static getDerivedStateFromProps(props, state) {
    if (props.disabled && state.focused) {
      return { focused: false };
    }
    return null;
  }

  constructor(props) {
    super();

    this.state = {
      adornedStart: false,
      filled: false,
      focused: false,
    };

    // We need to iterate through the children and find the Input in order
    // to fully support server-side rendering.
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
    const { adornedStart, filled, focused } = this.state;

    const childContext = {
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
    };

    return (
      <FormControlContext.Provider value={childContext}>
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
      </FormControlContext.Provider>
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
  component: componentPropType,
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

export default withStyles(styles, { name: 'MuiFormControl' })(FormControl);
import React from 'react';

/**
 * @ignore - internal component.
 */
const FormControlContext = React.createContext();

export default FormControlContext;
import React from 'react';
import hoistNonReactStatics from 'hoist-non-react-statics';
import FormControlContext from './FormControlContext';
import { getDisplayName } from '@material-ui/utils';

export default function withFormControlContext(Component) {
  const EnhancedComponent = props => (
    <FormControlContext.Consumer>
      {context => <Component muiFormControl={context} {...props} />}
    </FormControlContext.Consumer>
  );

  if (process.env.NODE_ENV !== 'production') {
    EnhancedComponent.displayName = `WithFormControlContext(${getDispl
...[14659 characters omitted]...
 {
      // Because of mount() this hasn't fired since there is no mounting
      assert.strictEqual(handleEmpty.callCount, 0);
      wrapper.find('InputBase').instance().inputRef.value = '';
      wrapper.find('input').simulate('change');
      assert.strictEqual(handleEmpty.callCount, 1);
    });
  });

  describe('with muiFormControl context', () => {
    let wrapper;
    let muiFormControl;

    function setFormControlContext(muiFormControlContext) {
      muiFormControl = muiFormControlContext;
      wrapper.setProps({ context: muiFormControlContext });
    }

    beforeEach(() => {
      // we need a class for enzyme otherwise: "Can't call ::setState on functional component"
      /* eslint-disable-next-line react/prefer-stateless-function */
      class Provider extends React.Component {
        render() {
          const { context, ...other } = this.props;

          return (
            <FormControlContext.Provider value={context}>
              <InputBase {...other} />
            </FormControlContext.Provider>
          );
        }
      }
      Provider.propTypes = {
        context: PropTypes.object,
      };

      wrapper = mount(<Provider />);
    });

    it('should have the formControl class', () => {
      setFormControlContext({});
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.formControl), true);
    });

    describe('callbacks', () => {
      let focus;

      beforeEach(() => {
        focus = spy();
        wrapper.find('InputBase').instance().inputRef = { value: '', focus };
        setFormControlContext({
          onFilled: spy(),
          onEmpty: spy(),
          onFocus: spy(),
          onBlur: spy(),
        });
      });

      it('should fire the onFilled muiFormControl and props callback when dirtied', () => {
        const handleFilled = spy();
        wrapper.setProps({
          onFilled: handleFilled,
        });

        wrapper.find('InputBase').instance().inputRef.value = 'hello';
        wrapper.find('input').simulate('change');
        assert.strictEqual(handleFilled.callCount, 1);
        assert.strictEqual(muiFormControl.onFilled.callCount, 1);
      });

      it('should fire the onEmpty muiFormControl and props callback when cleaned', () => {
        const handleEmpty = spy();
        wrapper.setProps({
          onEmpty: handleEmpty,
        });

        wrapper.find('InputBase').instance().inputRef.value = '';
        wrapper.find('input').simulate('change');
        assert.strictEqual(handleEmpty.callCount, 1);
        assert.strictEqual(muiFormControl.onEmpty.callCount, 1);
      });

      it('should fire the onFocus muiFormControl', () => {
        const handleFocus = spy();
        wrapper.setProps({
          onFocus: handleFocus,
        });

        wrapper.find('input').simulate('focus');
        assert.strictEqual(handleFocus.callCount, 1);
        assert.strictEqual(muiFormControl.onFocus.callCount, 1);
      });

      it('should fire the onBlur muiFormControl', () => {
        const handleBlur = spy();
        wrapper.setProps({
          onBlur: handleBlur,
        });

        wrapper.find('input').simulate('blur');
        assert.strictEqual(handleBlur.callCount, 1);
        assert.strictEqual(muiFormControl.onBlur.callCount, 1);
      });

      it('should focus and fire the onClick prop', () => {
        const event = {};
        const handleClick = spy();
        wrapper.setProps({
          onClick: handleClick,
        });

        wrapper.find('div').simulate('click', event);
        assert.strictEqual(handleClick.callCount, 1);
        assert.strictEqual(focus.callCount, 1);
      });
    });

    describe('error', () => {
      beforeEach(() => {
        setFormControlContext({ error: true });
      });

      it('should have the error class', () => {
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.error), true);
      });

      it('should be overridden by props', () => {
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.error), true);
        wrapper.setProps({ error: false });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.error), false);
        wrapper.setProps({ error: true });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.error), true);
      });
    });

    describe('margin', () => {
      describe('context margin: dense', () => {
        beforeEach(() => {
          setFormControlContext({ margin: 'dense' });
        });

        it('should have the inputMarginDense class', () => {
          assert.strictEqual(wrapper.find('input').hasClass(classes.inputMarginDense), true);
        });
      });

      it('should be overridden by props', () => {
        assert.strictEqual(wrapper.find('input').hasClass(classes.inputMarginDense), false);
        wrapper.setProps({ margin: 'dense' });
        assert.strictEqual(wrapper.find('input').hasClass(classes.inputMarginDense), true);
      });
    });

    describe('required', () => {
      it('should have the aria-required prop with value true', () => {
        setFormControlContext({ required: true });
        const input = wrapper.find('input');
        assert.strictEqual(input.props().required, true);
      });
    });

    describe('focused', () => {
      it('prioritizes context focus', () => {
        setState(wrapper, { focused: true });

        setFormControlContext({ focused: false });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.focused), false);

        setFormControlContext({ focused: true });
        assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.focused), true);
      });
    });
  });

  describe('componentDidMount', () => {
    let wrapper;
    let instance;

    before(() => {
      wrapper = mount(<NakedInputBase classes={classes} />);
      instance = wrapper.find('InputBase').instance();
    });

    beforeEach(() => {
      instance.checkDirty = spy();
    });

    it('should not call checkDirty if controlled', () => {
      instance.isControlled = true;
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.callCount, 0);
    });

    it('should call checkDirty if controlled', () => {
      instance.isControlled = false;
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.callCount, 1);
    });

    it('should call checkDirty with input value', () => {
      instance.isControlled = false;
      instance.inputRef = 'woofinput';
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.calledWith(instance.inputRef), true);
    });

    it('should call or not call checkDirty consistently', () => {
      instance.isControlled = true;
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.callCount, 0);
      instance.isControlled = false;
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.callCount, 1);
      instance.isControlled = true;
      instance.componentDidMount();
      assert.strictEqual(instance.checkDirty.callCount, 1);
    });
  });

  describe('mount', () => {
    it('should be able to access the native input', () => {
      const handleRef = spy();
      mount(<InputBase inputRef={handleRef} />);
      assert.strictEqual(handleRef.callCount, 1);
    });

    it('should be able to access the native textarea', () => {
      const handleRef = spy();
      mount(<InputBase multiline inputRef={handleRef} />);
      assert.strictEqual(handleRef.callCount, 1);
    });
  });

  describe('prop: inputProps', () => {
    it('should apply the props on the input', () => {
      const wrapper = mount(<InputBase inputProps={{ className: 'foo', maxLength: 5 }} />);
      const input = wrapper.find('input');
      assert.strictEqual(input.hasClass('foo'), true);
      assert.strictEqual(input.hasClass(classes.input), true);
      assert.strictEqual(input.props().maxLength, 5);
    });

    it('should be able to get a ref', () => {
      const handleRef = spy();
      mount(<InputBase inputProps={{ ref: handleRef }} />);
      assert.strictEqual(handleRef.callCount, 1);
    });
  });

  describe('prop: startAdornment, prop: endAdornment', () => {
    it('should render adornment before input', () => {
      const wrapper = mount(
        <InputBase startAdornment={<InputAdornment position="start">$</InputAdornment>} />,
      );

      assert.strictEqual(
        findOutermostIntrinsic(wrapper)
          .childAt(0)
          .type(),
        InputAdornment,
      );
    });

    it('should render adornment after input', () => {
      const wrapper = mount(
        <InputBase endAdornment={<InputAdornment position="end">$</InputAdornment>} />,
      );

      assert.strictEqual(
        findOutermostIntrinsic(wrapper)
          .childAt(1)
          .type(),
        InputAdornment,
      );
    });
  });

  describe('prop: inputRef', () => {
    it('should be able to return the input node via a ref object', () => {
      const ref = React.createRef();
      mount(<InputBase inputRef={ref} />);
      assert.strictEqual(ref.current.tagName, 'INPUT');
    });

    it('should be able to return the textarea node via a ref object', () => {
      const ref = React.createRef();
      mount(<InputBase multiline inputRef={ref} />);
      assert.strictEqual(ref.current.tagName, 'TEXTAREA');
    });
  });
});
941fcbebf [TextField] Fix to expose helperText for accessibility (#14266)
34cf51f52 [InputAdornment] Automatically inherit the variant (#14023)
d7486875e [Textarea] Fix line height visibility issue on SSR (#14197)
e89a1b798 [core] Upgrade the dependencies (#14196)
35fd3b8cf [core] Remove unnecessary plugins in .eslintrc (#14161)
963e36374 [InputAdornment] Add disablePointerEvents prop (#14123)
7e7570f36 [InputBase] Fix the `InputBaseComponentProps` type (#14082)
1621c8a19 [core] Fix running docs:api on Windows and other minor spelling mistakes (#13989)

~~~

#### 3. bash

~~~
cd /testbed/packages/material-ui/src && sed -n 135,420p InputBase/InputBase.js; cat FormControl/withFormControlContext.js FormControl/formControlState.js FormControl/FormControlContext.d.ts
~~~

**Result 3**

~~~
exit code 0, 0.3s
    /* Styles applied to the `input` element if `startAdornment` is provided. */
    inputAdornedStart: {},
    /* Styles applied to the `input` element if `endAdornment` is provided. */
    inputAdornedEnd: {},
  };
};

/**
 * `InputBase` contains as few styles as possible.
 * It aims to be a simple building block for creating an input.
 * It contains a load of style reset and some state logic.
 */
class InputBase extends React.Component {
  static getDerivedStateFromProps(props, state) {
    // The blur won't fire when the disabled state is set on a focused input.
    // We need to book keep the focused state manually.
    if (props.disabled && state.focused) {
      return { focused: false };
    }
    return null;
  }

  constructor(props) {
    super(props);
    this.isControlled = props.value != null;
    if (this.isControlled) {
      this.checkDirty(props);
    }
  }

  state = {
    focused: false,
  };

  componentDidMount() {
    if (!this.isControlled) {
      this.checkDirty(this.inputRef);
    }
  }

  componentDidUpdate(prevProps) {
    // Book keep the focused state.
    if (!prevProps.disabled && this.props.disabled) {
      const { muiFormControl } = this.props;
      if (muiFormControl && muiFormControl.onBlur) {
        muiFormControl.onBlur();
      }
    }
    if (this.isControlled) {
      this.checkDirty(this.props);
    } // else performed in the onChange
  }

  handleFocus = event => {
    const { muiFormControl } = this.props;
    // Fix a bug with IE 11 where the focus/blur events are triggered
    // while the input is disabled.
    if (formControlState({ props: this.props, muiFormControl, states: ['disabled'] }).disabled) {
      event.stopPropagation();
      return;
    }

    this.setState({ focused: true });
    if (this.props.onFocus) {
      this.props.onFocus(event);
    }

    if (muiFormControl && muiFormControl.onFocus) {
      muiFormControl.onFocus(event);
    }
  };

  handleBlur = event => {
    this.setState({ focused: false });
    if (this.props.onBlur) {
      this.props.onBlur(event);
    }

    const { muiFormControl } = this.props;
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

    warning(
      !ref || ref instanceof HTMLInputElement || ref.focus,
      [
        'Material-UI: you have provided a `inputComponent` to the input component',
        'that does not correctly handle the `inputRef` property.',
        'Make sure the `inputRef` property is called with a HTMLInputElement.',
      ].join('\n'),
    );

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
    const { muiFormControl } = this.props;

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
      muiFormControl,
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

    const ariaDescribedby = other['aria-describedby'];
    delete other['aria-describedby'];

    const fcs = formControlState({
      props: this.props,
      muiFormControl,
      states: ['disabled', 'error', 'margin', 'required', 'filled'],
    });

    const focused = muiFormControl ? muiFormControl.focused : this.state.focused;

    const className = classNames(
      classes.root,
      {
        [classes.disabled]: fcs.disabled,
        [classes.error]: fcs.error,
        [classes.fullWidth]: fullWidth,
        [classes.focused]: focused,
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
              focused,
            })
          : null}
        {startAdornment}
        <FormControlContext.Provider value={null}>
          <InputComponent
            aria-invalid={fcs.error}
            aria-describedby={ariaDescribedby}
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
import React from 'react';
import hoistNonReactStatics from 'hoist-non-react-statics';
import FormControlContext from './FormControlContext';
import { getDisplayName } from '@material-ui/utils';

export default function withFormControlContext(Component) {
  const EnhancedComponent = props => (
    <FormControlContext.Consumer>
      {context => <Component muiFormControl={context} {...props} />}
    </FormControlContext.Consumer>
  );

  if (process.env.NODE_ENV !== 'production') {
    EnhancedComponent.displayName = `WithFormControlContext(${getDisplayName(Component)})`;
  }

  hoistNonReactStatics(EnhancedComponent, Component);

  return EnhancedComponent;
}
export default function formControlState({ props, states, muiFormControl }) {
  return states.reduce((acc, state) => {
    acc[state] = props[state];

    if (muiFormControl) {
      if (typeof props[state] === 'undefined') {
        acc[state] = muiFormControl[state];
      }
    }

    return acc;
  }, {});
}
import { Context } from 'react';
import { FormControlProps } from './FormControl';

type ContextFromPropsKey = 'disabled' | 'error' | 'margin' | 'required' | 'variant';

export interface FormControlContextProps extends Pick<FormControlProps, ContextFromPropsKey> {
  adornedStart: boolean;
  filled: boolean;
  focused: boolean;
  onBlur: () => void;
  onEmpty: () => void;
  onFilled: () => void;
  onFocus: () => void;
}

declare const FormControlContext: Context<FormControlContextProps | null | undefined>;

export default FormControlContext;

~~~

#### 4. bash

~~~
cd /testbed/packages/material-ui/src && cat InputAdornment/InputAdornment.test.js; sed -n 1,60p InputBase/InputBase.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
import React from 'react';
import { assert } from 'chai';
import { createMount, getClasses, findOutermostIntrinsic } from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import Typography from '../Typography';
import InputAdornment from './InputAdornment';
import TextField from '../TextField';
import FormControl from '../FormControl';
import Input from '../Input';

describe('<InputAdornment />', () => {
  let mount;
  let classes;

  before(() => {
    mount = createMount();
    classes = getClasses(<InputAdornment position="start">foo</InputAdornment>);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a div', () => {
    const wrapper = mount(<InputAdornment position="start">foo</InputAdornment>);
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.name(), 'div');
  });

  it('should render given component', () => {
    const wrapper = mount(
      <InputAdornment component="span" position="start">
        foo
      </InputAdornment>,
    );
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.name(), 'span');
  });

  it('should wrap text children in a Typography', () => {
    const wrapper = mount(<InputAdornment position="start">foo</InputAdornment>);
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.childAt(0).type(), Typography);
  });

  it('should have the root and start class when position is start', () => {
    const wrapper = mount(<InputAdornment position="start">foo</InputAdornment>);
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.hasClass(classes.root), true);
    assert.strictEqual(adornment.hasClass(classes.positionStart), true);
  });

  it('should have the root and end class when position is end', () => {
    const wrapper = mount(<InputAdornment position="end">foo</InputAdornment>);
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.hasClass(classes.root), true);
    assert.strictEqual(adornment.hasClass(classes.positionEnd), true);
  });

  describe('prop: variant', () => {
    it("should inherit the TextField's variant", () => {
      const wrapper = mount(
        <TextField
          fullWidth
          placeholder="Search"
          label="Search"
          variant="filled"
          InputProps={{ startAdornment: <InputAdornment position="start">foo</InputAdornment> }}
        />,
      );
      const adornment = findOutermostIntrinsic(wrapper.find(InputAdornment));
      assert.strictEqual(adornment.hasClass(classes.root), true);
      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
      assert.strictEqual(adornment.hasClass(classes.filled), true);
    });

    it("should inherit the FormControl's variant", () => {
      const wrapper = mount(
        <FormControl variant="filled">
          <Input startAdornment={<InputAdornment position="start">foo</InputAdornment>} />
        </FormControl>,
      );
      const adornment = findOutermostIntrinsic(wrapper.find(InputAdornment));
      assert.strictEqual(adornment.hasClass(classes.root), true);
      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
      assert.strictEqual(adornment.hasClass(classes.filled), true);
    });

    it('should override the inherited variant', () => {
      const wrapper = mount(
        <TextField
          fullWidth
          placeholder="Search"
          label="Search"
          variant="filled"
          InputProps={{
            startAdornment: (
              <InputAdornment variant="standard" position="start">
                foo
              </InputAdornment>
            ),
          }}
        />,
      );
      const adornment = findOutermostIntrinsic(wrapper.find(InputAdornment));
      assert.strictEqual(adornment.hasClass(classes.root), true);
      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
      assert.strictEqual(adornment.hasClass(classes.filled), false);
    });

    it('should have the filled root and class when variant is filled', () => {
      const wrapper = mount(
        <InputAdornment variant="filled" position="start">
          foo
        </InputAdornment>,
      );
      const adornment = findOutermostIntrinsic(wrapper);
      assert.strictEqual(adornment.hasClass(classes.root), true);
      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
      assert.strictEqual(adornment.hasClass(classes.filled), true);
    });

    describe('warnings', () => {
      before(() => {
        consoleErrorMock.spy();
      });

      after(() => {
        consoleErrorMock.reset();
      });

      it('should warn if the variant supplied is equal to the variant inferred', () => {
        mount(
          <FormControl variant="filled">
            <Input
              startAdornment={
                <InputAdornment variant="filled" position="start">
                  foo
                </InputAdornment>
              }
            />
          </FormControl>,
        );
        assert.strictEqual(consoleErrorMock.callCount(), 1);
        assert.strictEqual(
          consoleErrorMock.args()[0][0],
          'Warning: Material-UI: The `InputAdornment` variant infers the variant ' +
            'property you do not have to provide one.',
        );
      });
    });
  });

  it('should have the disabled pointer events class when disabledPointerEvents true', () => {
    const wrapper = mount(
      <InputAdornment disablePointerEvents position="start">
        foo
      </InputAdornment>,
    );
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.hasClass(classes.disablePointerEvents), true);
  });

  it('should not wrap text children in a Typography when disableTypography true', () => {
    const wrapper = mount(
      <InputAdornment disableTypography position="start">
        foo
      </InputAdornment>,
    );
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.text(), 'foo');
  });

  it('should render children', () => {
    const wrapper = mount(
      <InputAdornment position="start">
        <div>foo</div>
      </InputAdornment>,
    );
    const adornment = findOutermostIntrinsic(wrapper);
    assert.strictEqual(adornment.childAt(0).name(), 'div');
  });
});
import React from 'react';
import PropTypes from 'prop-types';
import { assert } from 'chai';
import { spy } from 'sinon';
import {
  createMount,
  findOutermostIntrinsic,
  getClasses,
  unwrap,
} from '@material-ui/core/test-utils';
import FormControlContext from '../FormControl/FormControlContext';
import InputAdornment from '../InputAdornment';
import Textarea from './Textarea';
import InputBase from './InputBase';

describe('<InputBase />', () => {
  let classes;
  let mount;
  const NakedInputBase = unwrap(InputBase);

  function setState(wrapper, state) {
    return wrapper.find('InputBase').setState(state);
  }

  before(() => {
    mount = createMount();
    classes = getClasses(<InputBase />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a <div />', () => {
    const wrapper = mount(<InputBase />);
    assert.strictEqual(findOutermostIntrinsic(wrapper).name(), 'div');
    assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.root), true);
  });

  it('should render an <input /> inside the div', () => {
    const wrapper = mount(<InputBase />);
    const input = wrapper.find('input');
    assert.strictEqual(input.name(), 'input');
    assert.strictEqual(input.props().type, 'text');
    assert.strictEqual(input.hasClass(classes.input), true);
    assert.strictEqual(input.props().required, undefined);
  });

  describe('multiline', () => {
    it('should render an <Textarea /> when passed the multiline prop', () => {
      const wrapper = mount(<InputBase multiline />);
      assert.strictEqual(wrapper.find(Textarea).length, 1);
    });

    it('should render an <textarea /> when passed the multiline and rows props', () => {
      const wrapper = mount(<InputBase multiline rows="4" />);
      assert.strictEqual(wrapper.find('textarea').length, 1);
    });

    it('should forward the value to the Textarea', () => {

~~~

#### 5. bash

~~~
cd /testbed/packages/material-ui/src && git show 34cf51f52 --stat; git show 34cf51f52 -- . | head -400; grep -n "variant\|Adornment" OutlinedInput/*.js FilledInput/*.js Input/Input.js TextField/TextField.js; grep -rn "startAdornment\|endAdornment" --include=*.js /testbed/packages/*/src -l; sed -n 1,80p Select/Select.js; cat InputAdornment/InputAdornment.d.ts
~~~

**Result 5**

~~~
exit code 0, 1.1s
commit 34cf51f524366224fa9d3da1685a2b4fe2860efd
Author: [author removed]
Date:   Fri Jan 18 08:51:04 2019 +0000

    [InputAdornment] Automatically inherit the variant (#14023)

    * Automatically inherit the InputAdornment variant

    * let's merge

 .../text-fields/FilledInputAdornments.hooks.js     |  26 +---
 .../demos/text-fields/FilledInputAdornments.js     |  26 +---
 .../demos/text-fields/FormattedInputs.hooks.js     |   4 +-
 .../src/InputAdornment/InputAdornment.js           |  29 +++-
 .../src/InputAdornment/InputAdornment.test.js      | 159 +++++++++++++++++----
 packages/material-ui/src/InputBase/InputBase.js    |  26 ++--
 pages/api/input-adornment.md                       |   2 +-
 7 files changed, 183 insertions(+), 89 deletions(-)
commit 34cf51f524366224fa9d3da1685a2b4fe2860efd
Author: [author removed]
Date:   Fri Jan 18 08:51:04 2019 +0000

    [InputAdornment] Automatically inherit the variant (#14023)

    * Automatically inherit the InputAdornment variant

    * let's merge

diff --git a/packages/material-ui/src/InputAdornment/InputAdornment.js b/packages/material-ui/src/InputAdornment/InputAdornment.js
index 6c95db69d..52493e3b0 100644
--- a/packages/material-ui/src/InputAdornment/InputAdornment.js
+++ b/packages/material-ui/src/InputAdornment/InputAdornment.js
@@ -2,8 +2,10 @@ import React from 'react';
 import PropTypes from 'prop-types';
 import classNames from 'classnames';
 import { componentPropType } from '@material-ui/utils';
+import warning from 'warning';
 import Typography from '../Typography';
 import withStyles from '../styles/withStyles';
+import withFormControlContext from '../FormControl/withFormControlContext';

 export const styles = {
   /* Styles applied to the root element. */
@@ -41,11 +43,26 @@ function InputAdornment(props) {
     className,
     disablePointerEvents,
     disableTypography,
+    muiFormControl,
     position,
-    variant,
+    variant: variantProp,
     ...other
   } = props;

+  let variant = variantProp;
+
+  if (variantProp && muiFormControl) {
+    warning(
+      variantProp !== muiFormControl.variant,
+      'Material-UI: The `InputAdornment` variant infers the variant property ' +
+        'you do not have to provide one.',
+    );
+  }
+
+  if (muiFormControl && !variant) {
+    variant = muiFormControl.variant;
+  }
+
   return (
     <Component
       className={classNames(
@@ -97,12 +114,18 @@ InputAdornment.propTypes = {
    * If children is a string then disable wrapping in a Typography component.
    */
   disableTypography: PropTypes.bool,
+  /**
+   * @ignore
+   */
+  muiFormControl: PropTypes.object,
   /**
    * The position this adornment should appear relative to the `Input`.
    */
   position: PropTypes.oneOf(['start', 'end']),
   /**
    * The variant to use.
+   * Note: If you are using the `TextField` component or the `FormControl` component
+   * you do not have to set this manually.
    */
   variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
 };
@@ -113,4 +136,6 @@ InputAdornment.defaultProps = {
   disableTypography: false,
 };

-export default withStyles(styles, { name: 'MuiInputAdornment' })(InputAdornment);
+export default withStyles(styles, { name: 'MuiInputAdornment' })(
+  withFormControlContext(InputAdornment),
+);
diff --git a/packages/material-ui/src/InputAdornment/InputAdornment.test.js b/packages/material-ui/src/InputAdornment/InputAdornment.test.js
index 907ff1243..a5c3e6973 100644
--- a/packages/material-ui/src/InputAdornment/InputAdornment.test.js
+++ b/packages/material-ui/src/InputAdornment/InputAdornment.test.js
@@ -1,84 +1,183 @@
 import React from 'react';
 import { assert } from 'chai';
-import { createShallow, getClasses } from '@material-ui/core/test-utils';
+import { createMount, getClasses, findOutermostIntrinsic } from '@material-ui/core/test-utils';
+import consoleErrorMock from 'test/utils/consoleErrorMock';
 import Typography from '../Typography';
 import InputAdornment from './InputAdornment';
+import TextField from '../TextField';
+import FormControl from '../FormControl';
+import Input from '../Input';

 describe('<InputAdornment />', () => {
-  let shallow;
+  let mount;
   let classes;

   before(() => {
-    shallow = createShallow({ dive: true });
+    mount = createMount();
     classes = getClasses(<InputAdornment position="start">foo</InputAdornment>);
   });

+  after(() => {
+    mount.cleanUp();
+  });
+
   it('should render a div', () => {
-    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
-    assert.strictEqual(wrapper.name(), 'div');
+    const wrapper = mount(<InputAdornment position="start">foo</InputAdornment>);
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.name(), 'div');
   });

   it('should render given component', () => {
-    const wrapper = shallow(
+    const wrapper = mount(
       <InputAdornment component="span" position="start">
         foo
       </InputAdornment>,
     );
-    assert.strictEqual(wrapper.name(), 'span');
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.name(), 'span');
   });

   it('should wrap text children in a Typography', () => {
-    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
-    assert.strictEqual(wrapper.childAt(0).type(), Typography);
+    const wrapper = mount(<InputAdornment position="start">foo</InputAdornment>);
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.childAt(0).type(), Typography);
   });

   it('should have the root and start class when position is start', () => {
-    const wrapper = shallow(<InputAdornment position="start">foo</InputAdornment>);
-    assert.strictEqual(wrapper.hasClass(classes.root), true);
-    assert.strictEqual(wrapper.hasClass(classes.positionStart), tr
...[2989 characters omitted]...
rmostIntrinsic(wrapper.find(InputAdornment));
+      assert.strictEqual(adornment.hasClass(classes.root), true);
+      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
+      assert.strictEqual(adornment.hasClass(classes.filled), false);
+    });
+
+    it('should have the filled root and class when variant is filled', () => {
+      const wrapper = mount(
+        <InputAdornment variant="filled" position="start">
+          foo
+        </InputAdornment>,
+      );
+      const adornment = findOutermostIntrinsic(wrapper);
+      assert.strictEqual(adornment.hasClass(classes.root), true);
+      assert.strictEqual(adornment.hasClass(classes.positionStart), true);
+      assert.strictEqual(adornment.hasClass(classes.filled), true);
+    });
+
+    describe('warnings', () => {
+      before(() => {
+        consoleErrorMock.spy();
+      });
+
+      after(() => {
+        consoleErrorMock.reset();
+      });
+
+      it('should warn if the variant supplied is equal to the variant inferred', () => {
+        mount(
+          <FormControl variant="filled">
+            <Input
+              startAdornment={
+                <InputAdornment variant="filled" position="start">
+                  foo
+                </InputAdornment>
+              }
+            />
+          </FormControl>,
+        );
+        assert.strictEqual(consoleErrorMock.callCount(), 1);
+        assert.strictEqual(
+          consoleErrorMock.args()[0][0],
+          'Warning: Material-UI: The `InputAdornment` variant infers the variant ' +
+            'property you do not have to provide one.',
+        );
+      });
+    });
   });

   it('should have the disabled pointer events class when disabledPointerEvents true', () => {
-    const wrapper = shallow(
+    const wrapper = mount(
       <InputAdornment disablePointerEvents position="start">
         foo
       </InputAdornment>,
     );
-    assert.strictEqual(wrapper.hasClass(classes.disablePointerEvents), true);
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.hasClass(classes.disablePointerEvents), true);
   });

   it('should not wrap text children in a Typography when disableTypography true', () => {
-    const wrapper = shallow(
+    const wrapper = mount(
       <InputAdornment disableTypography position="start">
         foo
       </InputAdornment>,
     );
-    assert.strictEqual(wrapper.childAt(0).text(), 'foo');
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.text(), 'foo');
   });

   it('should render children', () => {
-    const wrapper = shallow(
+    const wrapper = mount(
       <InputAdornment position="start">
         <div>foo</div>
       </InputAdornment>,
     );
-    assert.strictEqual(wrapper.childAt(0).name(), 'div');
+    const adornment = findOutermostIntrinsic(wrapper);
+    assert.strictEqual(adornment.childAt(0).name(), 'div');
   });
 });
diff --git a/packages/material-ui/src/InputBase/InputBase.js b/packages/material-ui/src/InputBase/InputBase.js
index 96426cfe5..d3c018bd6 100644
--- a/packages/material-ui/src/InputBase/InputBase.js
+++ b/packages/material-ui/src/InputBase/InputBase.js
@@ -392,16 +392,16 @@ class InputBase extends React.Component {
     }

     return (
-      <FormControlContext.Provider value={null}>
-        <div className={className} onClick={this.handleClick} {...other}>
-          {renderPrefix
-            ? renderPrefix({
-                ...fcs,
-                startAdornment,
-                focused,
-              })
-            : null}
-          {startAdornment}
+      <div className={className} onClick={this.handleClick} {...other}>
+        {renderPrefix
+          ? renderPrefix({
+              ...fcs,
+              startAdornment,
+              focused,
+            })
+          : null}
+        {startAdornment}
+        <FormControlContext.Provider value={null}>
           <InputComponent
             aria-invalid={fcs.error}
             autoComplete={autoComplete}
@@ -423,9 +423,9 @@ class InputBase extends React.Component {
             value={value}
             {...inputProps}
           />
-          {endAdornment}
-        </div>
-      </FormControlContext.Provider>
+        </FormControlContext.Provider>
+        {endAdornment}
+      </div>
     );
   }
 }
OutlinedInput/OutlinedInput.js:44:    /* Styles applied to the root element if `startAdornment` is provided. */
OutlinedInput/OutlinedInput.js:48:    /* Styles applied to the root element if `endAdornment` is provided. */
OutlinedInput/OutlinedInput.js:74:    /* Styles applied to the `input` element if `startAdornment` is provided. */
OutlinedInput/OutlinedInput.js:78:    /* Styles applied to the `input` element if `endAdornment` is provided. */
OutlinedInput/OutlinedInput.js:97:              : Boolean(state.startAdornment || state.filled || state.focused)
OutlinedInput/OutlinedInput.js:149:   * End `InputAdornment` for this component.
OutlinedInput/OutlinedInput.js:151:  endAdornment: PropTypes.node,
OutlinedInput/OutlinedInput.js:228:   * Start `InputAdornment` for this component.
OutlinedInput/OutlinedInput.js:230:  startAdornment: PropTypes.node,
FilledInput/FilledInput.js:88:    /* Styles applied to the root element if `startAdornment` is provided. */
FilledInput/FilledInput.js:92:    /* Styles applied to the root element if `endAdornment` is provided. */
FilledInput/FilledInput.js:116:    /* Styles applied to the `input` element if `startAdornment` is provided. */
FilledInput/FilledInput.js:120:    /* Styles applied to the `input` element if `endAdornment` is provided. */
FilledInput/FilledInput.js:186:   * End `InputAdornment` for this component.
FilledInput/FilledInput.js:188:  endAdornment: PropTypes.node,
FilledInput/FilledInput.js:257:   * Start `InputAdornment` for this component.
FilledInput/FilledInput.js:259:  startAdornment: PropTypes.node,
Input/Input.js:155:   * End `InputAdornment` for this component.
Input/Input.js:157:  endAdornment: PropTypes.node,
Input/Input.js:226:   * Start `InputAdornment` for this component.
Input/Input.js:228:  startAdornment: PropTypes.node,
TextField/TextField.js:17:const variantComponent = {
TextField/TextField.js:63:    if (this.props.variant === 'outlined') {
TextField/TextField.js:100:      variant,
TextField/TextField.js:111:    if (variant === 'outlined') {
TextField/TextField.js:120:    const InputComponent = variantComponent[variant];
TextField/TextField.js:152:        variant={variant}
TextField/TextField.js:322:   * The variant to use.
TextField/TextField.js:324:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
TextField/TextField.js:330:  variant: 'standard',
/testbed/packages/material-ui/src/InputBase/utils.js
/testbed/packages/material-ui/src/InputBase/InputBase.js
/testbed/packages/material-ui/src/InputBase/InputBase.test.js
/testbed/packages/material-ui/src/FormControl/FormControl.test.js
/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js
/testbed/packages/material-ui/src/OutlinedInput/OutlinedInput.js
/testbed/packages/material-ui/src/FilledInput/FilledInput.js
/testbed/packages/material-ui/src/Input/Input.js
// @inheritedComponent Input

import React from 'react';
import PropTypes from 'prop-types';
import { componentPropType } from '@material-ui/utils';
import SelectInput from './SelectInput';
import formControlState from '../FormControl/formControlState';
import withFormControlContext from '../FormControl/withFormControlContext';
import withStyles from '../styles/withStyles';
import mergeClasses from '../styles/mergeClasses';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
// To replace with InputBase in v4
import Input from '../Input';
import { styles as nativeSelectStyles } from '../NativeSelect/NativeSelect';
import NativeSelectInput from '../NativeSelect/NativeSelectInput';

export const styles = nativeSelectStyles;

function Select(props) {
  const {
    autoWidth,
    children,
    classes,
    displayEmpty,
    IconComponent,
    input,
    inputProps,
    MenuProps,
    muiFormControl,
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
    muiFormControl,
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
      multiple,
      ...(native
        ? {}
        : {
            autoWidth,
            displayEmpty,
            MenuProps,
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
import * as React from 'react';
import { StandardProps } from '..';

export interface InputAdornmentProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, InputAdornmentClassKey> {
  component?: React.ReactType<InputAdornmentProps>;
  disablePointerEvents?: boolean;
  disableTypography?: boolean;
  position: 'start' | 'end';
  variant?: 'standard' | 'outlined' | 'filled';
}

export type InputAdornmentClassKey =
  | 'root'
  | 'filled'
  | 'positionStart'
  | 'positionEnd'
  | 'disablePointerEvents';

declare const InputAdornment: React.ComponentType<InputAdornmentProps>;

export default InputAdornment;

~~~

**Assistant**

~~~
The adornment sits inside the outer `FormControl` context, so a nested input reports its filled and empty state to the outer control. I'll write the tests first.
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "    assert.strictEqual(adornment.childAt(0).name(), 'div');\n  });\n});",
 "new": "    assert.strictEqual(adornment.childAt(0).name(), 'div');\n  });\n\n  describe('nested form controls', () => {\n    const units = ['kg', 'gram'].map(unit => (\n      <MenuItem key={unit} value={unit}>\n        {unit}\n      </MenuItem>\n    ));\n\n    it('should allow a Select as an adornment', () => {\n      const wrapper = mount(\n        <TextField\n          value=\"123\"\n          InputProps={{\n            endAdornment: (\n              <InputAdornment position=\"end\">\n                <Select value=\"kg\">{units}</Select>\n              </InputAdornment>\n            ),\n          }}\n        />,\n      );\n      wrapper.setProps({ value: '' });\n      wrapper.setProps({ value: '12' });\n      assert.strictEqual(wrapper.find(Select).text(), 'kg');\n    });\n\n    ['standard', 'filled', 'outlined'].forEach(variant => {\n      ['start', 'end'].forEach(position => {\n        [\n          ['Select', <Select value=\"kg\">{units}</Select>],\n          [\n            'native Select',\n            <Select native value=\"kg\" onChange={() => {}}>\n              <option value=\"kg\">kg</option>\n            </Select>,\n          ],\n          [\n            'NativeSelect',\n            <NativeSelect value=\"kg\" onChange={() => {}}>\n              <option value=\"kg\">kg</option>\n            </NativeSelect>,\n          ],\n          ['Input', <Input value=\"kg\" onChange={() => {}} />],\n          ['uncontrolled Input', <Input defaultValue=\"kg\" />],\n        ].forEach(([name, child]) => {\n          it(`should not share the filled state: ${variant}, ${position}, ${name}`, () => {\n            const wrapper = mount(\n              <TextField\n                label=\"Weight\"\n                variant={variant}\n                value=\"\"\n                onChange={() => {}}\n                InputProps={{\n                  [`${position}Adornment`]: (\n                    <InputAdornment position={position}>{child}</InputAdornment>\n                  ),\n                }}\n              />,\n            );\n            const isFilled = () => wrapper.find('FormControl').state('filled');\n            assert.strictEqual(isFilled(), false);\n            wrapper.setProps({ value: '12' });\n            assert.strictEqual(isFilled(), true);\n            wrapper.setProps({ value: '' });\n            assert.strictEqual(isFilled(), false);\n          });\n        });\n      });\n    });\n\n    it('should not share the focused, disabled and error state', () => {\n      const wrapper = mount(\n        <FormControl error>\n          <Input\n            endAdornment={\n              <InputAdornment position=\"end\">\n                <Input id=\"nested\" />\n              </InputAdornment>\n            }\n          />\n        </FormControl>,\n      );\n      const nested = () => wrapper.find('input#nested');\n      assert.strictEqual(nested().props()['aria-invalid'], undefined);\n      nested().simulate('focus');\n      assert.strictEqual(wrapper.find('FormControl').state('focused'), false);\n      wrapper.setProps({ disabled: true });\n      assert.strictEqual(nested().props().disabled, undefined);\n    });\n  });\n});"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "import Input from '../Input';\n",
 "new": "import Input from '../Input';\nimport MenuItem from '../MenuItem';\nimport NativeSelect from '../NativeSelect';\nimport Select from '../Select';\n"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/InputAdornment/InputAdornment.test.js 2>&1 | cut -c1-200 | grep -v \"^ *in \\|^ *at \" | head -150; cat .size-limit.js 2>/dev/null | head -40",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 115.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․Error: Uncaught [Invariant Violation: Maximum update depth exceeded. This can happen when a component repeatedly calls setState inside componentWillUpdate or c
  framesToPop: 1
}
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

  13 passing (1s)
  32 failing

  1) <InputAdornment />
       nested form controls
         should allow a Select as an adornment:
     Error: Uncaught [Invariant Violation: Maximum update depth exceeded. This can happen when a component repeatedly calls setState inside componentWillUpdate or componentDidUpdate. React limits the
  Error: Error: Uncaught [Invariant Violation: Maximum update depth exceeded. This can happen when a component repeatedly calls setState inside componentWillUpdate or componentDidUpdate. React limits

  2) <InputAdornment />
       nested form controls
         should not share the filled state: standard, start, Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  3) <InputAdornment />
       nested form controls
         should not share the filled state: standard, start, native Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  4) <InputAdornment />
       nested form controls
         should not share the filled state: standard, start, NativeSelect:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  5) <InputAdornment />
       nested form controls
         should not share the filled state: standard, start, Input:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  6) <InputAdornment />
       nested form controls
         should not share the filled state: standard, start, uncontrolled Input:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  7) <InputAdornment />
       nested form controls
         should not share the filled state: standard, end, Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  8) <InputAdornment />
       nested form controls
         should not share the filled state: standard, end, native Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  9) <InputAdornment />
       nested form controls
         should not share the filled state: standard, end, NativeSelect:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  10) <InputAdornment />
       nested form controls
         should not share the filled state: standard, end, Input:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  11) <InputAdornment />
       nested form controls
         should not share the filled state: standard, end, uncontrolled Input:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  12) <InputAdornment />
       nested form controls
         should not share the filled state: filled, start, Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  13) <InputAdornment />
       nested form controls
         should not share the filled state: filled, start, native Select:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


  14) <InputAdornment />
const fs = require('fs');

const buildId = fs.readFileSync('.next/BUILD_ID', 'utf8');

const dirname = '.next/static/chunks';
const [main] = fs.readdirSync(dirname).reduce((result, filename) => {
  if (filename.length === 31) {
    return [...result, { path: `${dirname}/${filename}` }];
  }

  return result;
}, []);

module.exports = [
  {
    name: 'The initial cost paid for using one component',
    webpack: true,
    path: 'packages/material-ui/build/Paper/index.js',
    limit: '18.8 KB',
  },
  {
    name: 'The initial cost paid for using one component with ES modules',
    webpack: true,
    path: 'packages/material-ui/build/esm/Paper/index.js',
    limit: '17.9 KB',
  },
  {
    name: 'The size of the @material-ui/core modules',
    webpack: true,
    path: 'packages/material-ui/build/index.js',
    limit: '91.3 KB',
  },
  {
    name: 'The size of the @material-ui/styles modules',
    webpack: true,
    path: 'packages/material-ui-styles/build/index.js',
    limit: '16.3 KB',
  },
  {
    name: 'The size of the @material-ui/system modules',

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The issue's exact error reproduces. The fix goes in `InputAdornment`: it reads the inherited variant itself, then resets the context for its children, as `InputBase` already does around its input.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.js",
 "old": "    <Component\n      className={classNames(\n        classes.root,\n        {\n          [classes.filled]: variant === 'filled',\n          [classes.positionStart]: position === 'start',\n          [classes.positionEnd]: position === 'end',\n          [classes.disablePointerEvents]: disablePointerEvents,\n        },\n        className,\n      )}\n      {...other}\n    >\n      {typeof children === 'string' && !disableTypography ? (\n        <Typography color=\"textSecondary\">{children}</Typography>\n      ) : (\n        children\n      )}\n    </Component>\n  );",
 "new": "    // The children don't belong to the parent `FormControl`. Without this reset, an input used\n    // in the adornment would compete with the main input over the state of the `FormControl`.\n    <FormControlContext.Provider value={null}>\n      <Component\n        className={classNames(\n          classes.root,\n          {\n            [classes.filled]: variant === 'filled',\n            [classes.positionStart]: position === 'start',\n            [classes.positionEnd]: position === 'end',\n            [classes.disablePointerEvents]: disablePointerEvents,\n          },\n          className,\n        )}\n        {...other}\n      >\n        {typeof children === 'string' && !disableTypography ? (\n          <Typography color=\"textSecondary\">{children}</Typography>\n        ) : (\n          children\n        )}\n      </Component>\n    </FormControlContext.Provider>\n  );"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.js",
 "old": "import withFormControlContext from",
 "new": "import FormControlContext from '../FormControl/FormControlContext';\nimport withFormControlContext from"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.js (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui/src/InputAdornment/InputAdornment.test.js 2>&1 | cut -c1-200 | grep -v \"^ *in \\|^ *at \" | head -60; npx eslint packages/material-ui/src/InputAdornment; npx prettier -l packages/material-ui/src/InputAdornment/*.js",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 14.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  45 passing (2s)


~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/material-ui/src/{Input*,Form*,TextField,Select,NativeSelect,FilledInput,OutlinedInput,internal,TablePagination}/**/*.test.js' 2>&1 | tail -30; git status --short; git diff packages/material-ui/src/InputAdornment/InputAdornment.js | head -30",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 14.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․

  306 passing (5s)

 M package.json
 M packages/material-ui/src/InputAdornment/InputAdornment.js
 M packages/material-ui/src/InputAdornment/InputAdornment.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui/src/InputAdornment/InputAdornment.js b/packages/material-ui/src/InputAdornment/InputAdornment.js
index 52493e3b0..d141b662d 100644
--- a/packages/material-ui/src/InputAdornment/InputAdornment.js
+++ b/packages/material-ui/src/InputAdornment/InputAdornment.js
@@ -5,6 +5,7 @@ import { componentPropType } from '@material-ui/utils';
 import warning from 'warning';
 import Typography from '../Typography';
 import withStyles from '../styles/withStyles';
+import FormControlContext from '../FormControl/FormControlContext';
 import withFormControlContext from '../FormControl/withFormControlContext';

 export const styles = {
@@ -64,25 +65,29 @@ function InputAdornment(props) {
   }

   return (
-    <Component
-      className={classNames(
-        classes.root,
-        {
-          [classes.filled]: variant === 'filled',
-          [classes.positionStart]: position === 'start',
-          [classes.positionEnd]: position === 'end',
-          [classes.disablePointerEvents]: disablePointerEvents,
-        },
-        className,
-      )}
-      {...other}
-    >
-      {typeof children === 'string' && !disableTypography ? (

~~~

**Assistant**

~~~
A `Select` inside an `InputAdornment` no longer crashes the app. The input-related test files in `packages/material-ui` pass (306 tests), and eslint is clean on the changed folder. I didn't run the full test suite.

**Cause:** since #14023, adornments sit inside the parent `FormControl` context so they can inherit its `variant`. That also exposed the context to anything inside the adornment. The nested `Select` reported "filled" while the empty text field reported "empty", and each report triggered the other until React stopped with "Maximum update depth exceeded".

**Fix:** in `packages/material-ui/src/InputAdornment/InputAdornment.js`, `InputAdornment` still reads the inherited `variant`, then resets the context for its children. `InputBase` already does the same around its own input. Focus, error, disabled and filled state no longer leak between the main input and controls in the adornment, as in 3.9.0. No public types or props changed.

**Tests:** I added these to `InputAdornment.test.js`; they failed before the fix, and the first gave the exact error from the issue:
- The issue's example, with the text field cleared and refilled.
- `Select`, native `Select`, `NativeSelect` and controlled or uncontrolled `Input`, in both positions and all three variants.
- Focus, disabled and error state staying separate.

**Not covered:** a `Select` passed straight to `endAdornment` or `startAdornment`, without the `InputAdornment` wrapper, still shares the parent's context and can probably still loop. The docs describe those props as taking an `InputAdornment`. Resetting the context in `InputBase` instead would break the variant inheritance.
~~~

Session completed.
