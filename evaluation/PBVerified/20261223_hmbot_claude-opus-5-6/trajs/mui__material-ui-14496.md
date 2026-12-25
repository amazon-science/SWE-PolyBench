# mui__material-ui-14496

Local evaluation result: resolved.

Submitted patch SHA-256: `b6f7cd23d0fbb957463e9c4fe2afb315ecc113eea0ef5ecde33d925cf2a82157`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short | head && cat packages/material-ui/src/Tooltip/Tooltip.js && cat packages/material-ui/src/Tooltip/Tooltip.test.js && ls packages/material-ui/src/Tooltip packages/material-ui/test 2>/dev/null; grep -n '"test\|"typescript\|"lint' package.json packages/material-ui/package.json
~~~

**Result 1**

~~~
exit code 0, 0.5s
9ecc8db8a [Select] Open select when focused with enter (#14452)
6b42a6189 [docs] Improve overrides.md wording (#14403)
64e19ddf9 [docs] Update translations (#14401)
dbc788f7d v3.9.2
8664348ce [CHANGELOG] Prepare v3.9.2 (#14399)
 M package.json
 M yarn.lock
?? custom-reporter.js
import React from 'react';
import PropTypes from 'prop-types';
import warning from 'warning';
import classNames from 'classnames';
import { componentPropType } from '@material-ui/utils';
import RootRef from '../RootRef';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import Grow from '../Grow';
import Popper from '../Popper';

export const styles = theme => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    opacity: 0.9,
    pointerEvents: 'none',
  },
  /* Styles applied to the Popper component if `interactive={true}`. */
  popperInteractive: {
    pointerEvents: 'auto',
  },
  /* Styles applied to the tooltip (label wrapper) element. */
  tooltip: {
    backgroundColor: theme.palette.grey[700],
    borderRadius: theme.shape.borderRadius,
    color: theme.palette.common.white,
    fontFamily: theme.typography.fontFamily,
    padding: '4px 8px',
    fontSize: theme.typography.pxToRem(10),
    lineHeight: `${theme.typography.round(14 / 10)}em`,
    maxWidth: 300,
  },
  /* Styles applied to the tooltip (label wrapper) element if the tooltip is opened by touch. */
  touch: {
    padding: '8px 16px',
    fontSize: theme.typography.pxToRem(14),
    lineHeight: `${theme.typography.round(16 / 14)}em`,
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "left". */
  tooltipPlacementLeft: {
    transformOrigin: 'right center',
    margin: '0 24px ',
    [theme.breakpoints.up('sm')]: {
      margin: '0 14px',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "right". */
  tooltipPlacementRight: {
    transformOrigin: 'left center',
    margin: '0 24px',
    [theme.breakpoints.up('sm')]: {
      margin: '0 14px',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "top". */
  tooltipPlacementTop: {
    transformOrigin: 'center bottom',
    margin: '24px 0',
    [theme.breakpoints.up('sm')]: {
      margin: '14px 0',
    },
  },
  /* Styles applied to the tooltip (label wrapper) element if `placement` contains "bottom". */
  tooltipPlacementBottom: {
    transformOrigin: 'center top',
    margin: '24px 0',
    [theme.breakpoints.up('sm')]: {
      margin: '14px 0',
    },
  },
});

class Tooltip extends React.Component {
  ignoreNonTouchEvents = false;

  constructor(props) {
    super();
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
      !this.childrenRef.disabled ||
        (this.childrenRef.disabled && this.props.title === '') ||
        this.childrenRef.tagName.toLowerCase() !== 'button',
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
    // We can't use it server-side.
    this.defaultId = `mui-tooltip-${Math.round(Math.random() * 1e5)}`;

    // Rerender with this.defaultId and this.childrenRef.
    if (this.props.open) {
      this.forceUpdate();
    }
  }

  componentWillUnmount() {
    clearTimeout(this.closeTimer);
    clearTimeout(this.enterTimer);
    clearTimeout(this.focusTimer);
    clearTimeout(this.leaveTimer);
    clearTimeout(this.touchTimer);
  }

  onRootRef = ref => {
    this.childrenRef = ref;
  };

  handleFocus = event => {
    event.persist();
    // The autoFocus of React might trigger the event before the componentDidMount.
    // We need to account for this eventuality.
    this.focusTimer = setTimeout(() => {
      // We need to make sure the focus hasn't moved since the event was triggered.
      if (this.childrenRef === document.activeElement) {
        this.handleEnter(event);
      }
    });

    const childrenProps = this.props.children.props;
    if (childrenProps.onFocus) {
      childrenProps.onFocus(event);
    }
  };

  handleEnter = event => {
    const { children, enterDelay } = this.props;
    const childrenProps = children.props;

    if (event.type === 'mouseover' && childrenProps.onMouseOver) {
      childrenProps.onMouseOver(event);
    }

    if (this.ignoreNonTouchEvents && event.type !== 'touchstart') {
      return;
    }

    // Remove the title ahead of time.
    // We don't want to wait for the next render commit.
    // We would risk displaying two tooltips at the same time (native + this one).
    this.childrenRef.setAttribute('title', '');

    clearTimeout(this.enterTimer);
    clearTimeout(this.leaveTimer);
    if (enterDelay) {
      event.persist();
      this.enterTimer = setTimeout(() => {
        this.handleOpen(event);
      }, enterDelay);
    } else {
      this.handleOpen(event);
    }
  };

  handleOpen = event => {
    // The mouseover event will trigger for every nested element in the tooltip.
    // We can skip rerendering when the tooltip is already open.
    // We are using the mouseover event instead of the mouseenter event to fix a hide/show issue.
    if (!this.isControlled && !this.state.open) {
      this.setState({ open: true });
    }

    if (this.props.onOpen) {
      this.props.onOpen(event);
    }
  };

  handleLeave = event => {
    const { children, leaveDelay } = this.props;
    const childrenProps = children.props;

    if (event.ty
...[11190 characters omitted]...
> {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    wrapper.instance().childrenRef = document.createElement('div');
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('mouseOver', { type: 'mouseover' });
    assert.strictEqual(wrapper.state().open, true);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(wrapper.state().open, false);
  });

  it('should be controllable', () => {
    const handleRequestOpen = spy();
    const handleClose = spy();

    const wrapper = shallow(
      <Tooltip {...defaultProps} open onOpen={handleRequestOpen} onClose={handleClose} />,
    );
    wrapper.instance().childrenRef = document.createElement('div');
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(handleRequestOpen.callCount, 0);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseOver', { type: 'mouseover' });
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 0);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(handleRequestOpen.callCount, 1);
    assert.strictEqual(handleClose.callCount, 1);
  });

  it('should close when the interaction is over', () => {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    const childrenRef = document.createElement('div');
    childrenRef.tabIndex = 0;
    wrapper.instance().childrenRef = childrenRef;
    const children = wrapper.childAt(0).childAt(0);
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('mouseOver', { type: 'mouseover' });
    childrenRef.focus();
    children.simulate('focus', { type: 'focus', persist });
    clock.tick(0);
    assert.strictEqual(wrapper.state().open, true);
    children.simulate('mouseLeave', { type: 'mouseleave' });
    assert.strictEqual(wrapper.state().open, false);
    children.simulate('blur', { type: 'blur' });
    assert.strictEqual(wrapper.state().open, false);
  });

  describe('touch screen', () => {
    it('should not respond to quick events', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} />);
      const childrenRef = document.createElement('div');
      childrenRef.tabIndex = 0;
      wrapper.instance().childrenRef = childrenRef;
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('touchStart', { type: 'touchstart', persist });
      children.simulate('touchEnd', { type: 'touchend', persist });
      childrenRef.focus();
      children.simulate('focus', { type: 'focus', persist });
      assert.strictEqual(wrapper.state().open, false);
    });

    it('should open on long press', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} />);
      const childrenRef = document.createElement('div');
      childrenRef.tabIndex = 0;
      wrapper.instance().childrenRef = childrenRef;
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('touchStart', { type: 'touchstart', persist });
      childrenRef.focus();
      children.simulate('focus', { type: 'focus', persist });
      clock.tick(1e3);
      assert.strictEqual(wrapper.state().open, true);
      children.simulate('touchEnd', { type: 'touchend', persist });
      children.simulate('blur', { type: 'blur' });
      clock.tick(1500);
      assert.strictEqual(wrapper.state().open, false);
    });
  });

  describe('mount', () => {
    it('should mount without any issue', () => {
      mount(<Tooltip {...defaultProps} open />);
    });
  });

  describe('prop: delay', () => {
    it('should take the enterDelay into account', () => {
      const wrapper = mount(<TooltipNaked classes={{}} enterDelay={111} {...defaultProps} />);
      const childrenRef = wrapper.instance().childrenRef;
      childrenRef.tabIndex = 0;
      childrenRef.focus();
      assert.strictEqual(document.activeElement, childrenRef);
      assert.strictEqual(wrapper.state().open, false);
      clock.tick(111);
      assert.strictEqual(wrapper.state().open, true);
    });

    it('should take the leaveDelay into account', () => {
      const wrapper = mount(<TooltipNaked classes={{}} leaveDelay={111} {...defaultProps} />);
      const childrenRef = wrapper.instance().childrenRef;
      childrenRef.tabIndex = 0;
      childrenRef.focus();
      assert.strictEqual(document.activeElement, childrenRef);
      clock.tick(0);
      assert.strictEqual(wrapper.state().open, true);
      childrenRef.blur();
      assert.strictEqual(wrapper.state().open, true);
      clock.tick(111);
      assert.strictEqual(wrapper.state().open, false);
    });
  });

  describe('prop: overrides', () => {
    [
      'onTouchStart',
      'onTouchEnd',
      'onMouseEnter',
      'onMouseOver',
      'onMouseLeave',
      'onFocus',
      'onBlur',
    ].forEach(name => {
      it(`should be transparent for the ${name} event`, () => {
        const handler = spy();
        const wrapper = shallow(
          <Tooltip {...defaultProps} title="Hello World">
            <button type="submit" {...{ [name]: handler }}>
              Hello World
            </button>
          </Tooltip>,
        );
        wrapper.instance().childrenRef = document.createElement('div');
        const children = wrapper.childAt(0).childAt(0);
        const type = name.slice(2).toLowerCase();
        children.simulate(type, { type, persist });
        clock.tick(0);
        assert.strictEqual(handler.callCount, 1);
      });
    });
  });

  describe('disabled button warning', () => {
    before(() => {
      consoleErrorMock.spy();
    });

    after(() => {
      consoleErrorMock.reset();
    });

    it('should not raise a warning if title is empty', () => {
      mount(
        <Tooltip title="">
          <button type="submit" disabled>
            Hello World
          </button>
        </Tooltip>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 0, 'should not call console.error');
    });

    it('should raise a warning when we can listen to events', () => {
      mount(
        <Tooltip title="Hello World">
          <button type="submit" disabled>
            Hello World
          </button>
        </Tooltip>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 1, 'should call console.error');
      assert.match(
        consoleErrorMock.args()[0][0],
        /Material-UI: you are providing a disabled `button` child to the Tooltip component/,
      );
    });
  });

  describe('prop: interactive', () => {
    it('should keep the overlay open if the popper element is hovered', () => {
      const wrapper = mount(
        <Tooltip title="Hello World" interactive leaveDelay={111}>
          <button type="submit">Hello World</button>
        </Tooltip>,
      );
      const tooltipNaked = wrapper.find(TooltipNaked);
      const children = wrapper.childAt(0).childAt(0);
      children.simulate('mouseOver', { type: 'mouseOver' });
      clock.tick(0);
      assert.strictEqual(tooltipNaked.state().open, true);
      const popper = wrapper.find(Popper);
      children.simulate('mouseLeave', { type: 'mouseleave' });
      assert.strictEqual(tooltipNaked.state().open, true);
      popper.simulate('mouseOver', { type: 'mouseover' });
      clock.tick(111);
      assert.strictEqual(tooltipNaked.state().open, true);
    });
  });

  describe('forward', () => {
    it('should forward properties to the child element', () => {
      const wrapper = shallow(
        <Tooltip className="foo" {...defaultProps}>
          <h1 className="bar">H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().className, 'foo bar');
    });

    it('should respect the properties priority', () => {
      const wrapper = shallow(
        <Tooltip hidden {...defaultProps}>
          <h1 hidden={false}>H1</h1>
        </Tooltip>,
      );
      assert.strictEqual(wrapper.find('h1').props().hidden, false);
    });
  });
});
packages/material-ui/src/Tooltip:
Tooltip.d.ts
Tooltip.js
Tooltip.test.js
index.d.ts
index.js

packages/material-ui/test:
integration
typescript
umd
package.json:39:    "lint": "eslint . --cache --report-unused-disable-directives && echo \"eslint: no lint errors\"",
package.json:40:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
package.json:47:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:48:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:49:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:50:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
package.json:51:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:52:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
package.json:53:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
package.json:54:    "test:watch": "yarn test:unit --watch",
package.json:55:    "typescript": "lerna run typescript && tslint -p docs/tsconfig.json"
package.json:194:    "typescript": "3.1.6",
packages/material-ui/package.json:31:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui/package.json:32:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""

~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/TextField/TextField.js packages/material-ui/src/FormControl/FormControl.js; cat packages/material-ui/src/TextField/TextField.test.js packages/material-ui/src/TextField/TextField.d.ts; git log --oneline -12 -- packages/material-ui/src/Tooltip/Tooltip.js; git log --oneline -8 -- packages/material-ui/src/FormControl/FormControl.js packages/material-ui/src/TextField/TextField.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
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
 * - [FormControl](/api/form-control/)
 * - [InputLabel](/api/input-label/)
 * - [Input](/api/input/)
 * - [FormHelperText](/api/form-helper-text/)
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

      InputMore.labelWidth = (this.labelNode && this.labelNode.offsetWidth) || 0;
    }

    const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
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
          <Select
            aria-describedby={helperTextId}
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
   * Properties applied to the [`FormHelperText`](/api/form-helper-text/) element.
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
   * Use this property to make `label` and `helperText` accessible for screen readers.
   */
  id: PropTypes.string,
  /**
   * Properties applied to the [`InputLabel`](/api/input-label/) element.
   */
  InputLabelProps: PropTypes.object,
  /**
   * Properties applied to the `Input` element.
   */
  InputProps: PropTypes.object,
  /**
   * Attributes applied to the native `input` element.

...[6552 characters omitted]...
ect.isRequired,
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
import { assert } from 'chai';
import { createShallow, createMount } from '@material-ui/core/test-utils';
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

    describe('structure', () => {
      it('should be a FormControl', () => {
        assert.strictEqual(wrapper.type(), FormControl);
        wrapper.setProps({ className: 'foo' });
        assert.strictEqual(wrapper.hasClass('foo'), true);
      });

      it('should pass margin to the FormControl', () => {
        wrapper.setProps({ margin: 'normal' });
        assert.strictEqual(wrapper.props().margin, 'normal');
      });

      it('should have an Input as the only child', () => {
        assert.strictEqual(wrapper.children().length, 1);
        assert.strictEqual(wrapper.childAt(0).type(), Input);
      });

      it('should forward the multiline prop to Input', () => {
        wrapper = shallow(<TextField multiline />);
        assert.strictEqual(wrapper.childAt(0).props().multiline, true);
      });

      it('should forward the fullWidth prop to Input', () => {
        wrapper = shallow(<TextField fullWidth />);
        assert.strictEqual(wrapper.childAt(0).props().fullWidth, true);
      });
    });

    describe('with a label', () => {
      beforeEach(() => {
        wrapper.setProps({ label: 'Foo bar' });
      });

      it('should have 2 children', () => {
        assert.strictEqual(wrapper.children().length, 2);
        assert.strictEqual(wrapper.childAt(0).type(), InputLabel);
      });

      it('should apply the className to the InputLabel', () => {
        wrapper.setProps({ InputLabelProps: { className: 'foo' } });
        assert.strictEqual(wrapper.childAt(0).hasClass('foo'), true);
      });

      it('should have an Input as the second child', () => {
        assert.strictEqual(wrapper.childAt(1).type(), Input);
      });
    });

    describe('with a helper text', () => {
      beforeEach(() => {
        wrapper.setProps({ helperText: 'Foo bar' });
      });

      it('should have 2 children', () => {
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

      it('should add accessibility labels to the input', () => {
        wrapper.setProps({ id: 'aria-test' });
        assert.strictEqual(wrapper.childAt(0).props()['aria-describedby'], 'aria-test-helper-text');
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
      );
    });
  });
});
import * as React from 'react';
import { StandardProps, PropTypes } from '..';
import { FormControlClassKey, FormControlProps } from '../FormControl';
import { FormHelperTextProps } from '../FormHelperText';
import { InputProps as StandardInputProps } from '../Input';
import { FilledInputProps } from '../FilledInput';
import { OutlinedInputProps } from '../OutlinedInput';
import { InputLabelProps } from '../InputLabel';
import { SelectProps } from '../Select';

export interface BaseTextFieldProps
  extends StandardProps<FormControlProps, TextFieldClassKey, 'onChange' | 'defaultValue'> {
  autoComplete?: string;
  autoFocus?: boolean;
  children?: React.ReactNode;
  defaultValue?: string | number;
  disabled?: boolean;
  error?: boolean;
  FormHelperTextProps?: Partial<FormHelperTextProps>;
  fullWidth?: boolean;
  helperText?: React.ReactNode;
  id?: string;
  InputLabelProps?: Partial<InputLabelProps>;
  inputRef?: React.Ref<any> | React.RefObject<any>;
  label?: React.ReactNode;
  margin?: PropTypes.Margin;
  multiline?: boolean;
  name?: string;
  onChange?: React.ChangeEventHandler<HTMLInputElement | HTMLTextAreaElement | HTMLSelectElement>;
  placeholder?: string;
  required?: boolean;
  rows?: string | number;
  rowsMax?: string | number;
  select?: boolean;
  SelectProps?: Partial<SelectProps>;
  type?: string;
  value?: Array<string | number | boolean> | string | number | boolean;
}

export interface StandardTextFieldProps extends BaseTextFieldProps {
  variant?: 'standard';
  InputProps?: Partial<StandardInputProps>;
  inputProps?: StandardInputProps['inputProps'];
}

export interface FilledTextFieldProps extends BaseTextFieldProps {
  variant: 'filled';
  InputProps?: Partial<FilledInputProps>;
  inputProps?: FilledInputProps['inputProps'];
}

export interface OutlinedTextFieldProps extends BaseTextFieldProps {
  variant: 'outlined';
  InputProps?: Partial<OutlinedInputProps>;
  inputProps?: OutlinedInputProps['inputProps'];
}

export type TextFieldProps = StandardTextFieldProps | FilledTextFieldProps | OutlinedTextFieldProps;

export type TextFieldClassKey = FormControlClassKey;

declare const TextField: React.ComponentType<TextFieldProps>;

export default TextField;
83d58c157 [Portal] Fix onRendered being called before child componentDidUpdate (#14305)
87e75a087 [layout] Add new useMediaQuery hook (#13867)
6b41e03ef [Tooltip] Fix hover display issue (#13911)
fb2122b34 [Dialog] Add a `PaperComponent ` property & draggable demo (#13879)
cb30b43e9 [Tooltip] Supress warning if button is disabled and title is empty (#13785)
0b7704443 [Tooltip] Hide native title when disableHoverListener is true (#13690)
c7a1dcded [Tooltip] Fix the property forwarding priority (#13667)
aabb967f5 [docs] Add language menu (#13544)
ad8695b57 [Tooltip] Allow to interact with the tooltip (#13305)
c70f4c4d7 [Tooltip] Prevent onOpen, onClose to pass through (#13139)
36aa30d78 [Tooltip] Forward the properties to the child element (#13138)
0cf866a89 [docs] We did it, no more 3xx :)
941fcbebf [TextField] Fix to expose helperText for accessibility (#14266)
1621c8a19 [core] Fix running docs:api on Windows and other minor spelling mistakes (#13989)
87e75a087 [layout] Add new useMediaQuery hook (#13867)
5be50c86e [utils] Add component propType (#13816)
94609ca93 [FormControl] Use stable context API (#13590)
447806338 [InputBase] Remove legacy lifecycle methods (#13487)
a9b0e2612 [FormControl] Issue 13246 revert (#13380)
a424f2b45 [FormControl] Reset stacking context (#13327)

~~~

#### 3. bash

~~~
cd /testbed && cat packages/material-ui/src/FormControl/FormControl.test.js packages/material-ui/src/FormControl/FormControl.d.ts packages/material-ui/src/Tooltip/Tooltip.d.ts; cat packages/material-ui/src/InputBase/InputBase.js; grep -rn "RootRef" packages/material-ui/src --include=*.js -l; grep -rn -i "tooltip" docs/src/pages/demos/tooltips/*.md | head -60
~~~

**Result 3**

~~~
exit code 0, 0.4s
import React from 'react';
import { assert } from 'chai';
import { createMount, findOutermostIntrinsic, getClasses } from '@material-ui/core/test-utils';
import Input from '../Input';
import Select from '../Select';
import FormControl from './FormControl';
import FormControlContext from './FormControlContext';

describe('<FormControl />', () => {
  let mount;
  let classes;

  function setState(wrapper, state) {
    return wrapper.find('FormControl').setState(state);
  }

  function getState(wrapper) {
    return wrapper.find('FormControl').state();
  }

  before(() => {
    mount = createMount();
    classes = getClasses(<FormControl />);
  });

  after(() => {
    mount.cleanUp();
  });

  describe('initial state', () => {
    it('should render a div with the root and user classes', () => {
      const wrapper = mount(<FormControl className="woofFormControl" />);

      assert.strictEqual(wrapper.getDOMNode().nodeName, 'DIV');
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.root), true);
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass('woofFormControl'), true);
    });

    it('should have no margin', () => {
      const wrapper = mount(<FormControl />);

      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.marginNormal), false);
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.marginDense), false);
    });

    it('should have the margin normal class', () => {
      const wrapper = mount(<FormControl margin="normal" />);

      assert.strictEqual(wrapper.getDOMNode().nodeName, 'DIV');
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.marginNormal), true);
    });

    it('should have the margin dense class', () => {
      const wrapper = mount(<FormControl margin="dense" />);

      assert.strictEqual(findOutermostIntrinsic(wrapper).name(), 'div');
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.marginDense), true);
      assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.marginNormal), false);
    });

    it('should not be filled initially', () => {
      const wrapper = mount(<FormControl />);
      assert.strictEqual(getState(wrapper).filled, false);
    });

    it('should not be focused initially', () => {
      const wrapper = mount(<FormControl />);
      assert.strictEqual(getState(wrapper).focused, false);
    });
  });

  describe('prop: required', () => {
    it('should not apply it to the DOM', () => {
      const wrapper = mount(<FormControl required />);
      assert.strictEqual(findOutermostIntrinsic(wrapper).props().required, undefined);
    });
  });

  describe('prop: disabled', () => {
    it('will be unfocused if it gets disabled', () => {
      const wrapper = mount(<FormControl />);
      setState(wrapper, { focused: true });
      wrapper.setProps({ disabled: true });
      assert.strictEqual(getState(wrapper).focused, false);
    });
  });

  describe('input', () => {
    it('should be filled with a value', () => {
      const wrapper = mount(
        <FormControl>
          <Input value="bar" />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).filled, true);
    });

    it('should be filled with a defaultValue', () => {
      const wrapper = mount(
        <FormControl>
          <Input defaultValue="bar" />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).filled, true);
    });

    it('should be adorned with an endAdornment', () => {
      const wrapper = mount(
        <FormControl>
          <Input endAdornment={<div />} />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).adornedStart, false);
    });

    it('should be adorned with a startAdornment', () => {
      const wrapper = mount(
        <FormControl>
          <Input startAdornment={<div />} />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).adornedStart, true);
    });
  });

  describe('select', () => {
    it('should not be adorned without a startAdornment', () => {
      const wrapper = mount(
        <FormControl>
          <Select value="" />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).adornedStart, false);
    });

    it('should be adorned with a startAdornment', () => {
      const wrapper = mount(
        <FormControl>
          <Select value="" input={<Input startAdornment={<div />} />} />
        </FormControl>,
      );
      assert.strictEqual(getState(wrapper).adornedStart, true);
    });
  });

  describe('muiFormControl child context', () => {
    let wrapper;
    let muiFormControlContext;

    beforeEach(() => {
      wrapper = mount(
        <FormControl>
          <FormControlContext.Consumer>
            {context => {
              muiFormControlContext = context;
            }}
          </FormControlContext.Consumer>
        </FormControl>,
      );
    });

    describe('from state', () => {
      it('should have the filled state from the instance', () => {
        assert.strictEqual(muiFormControlContext.filled, false);
        setState(wrapper, { filled: true });
        assert.strictEqual(muiFormControlContext.filled, true);
      });

      it('should have the focused state from the instance', () => {
        assert.strictEqual(muiFormControlContext.focused, false);
        setState(wrapper, { focused: true });
        assert.strictEqual(muiFormControlContext.focused, true);
      });

      it('should have the adornedStart state from the instance', () => {
        assert.strictEqual(muiFormControlContext.adornedStart, false);
        setState(wrapper, { adornedStart: true });
        assert.strictEqual(muiFormControlContext.adornedStart, true);
      });
    });

    describe('from props', () => {
      it('should have the required prop from the instance', () => {
        assert.strictEqual(muiFormControlContext.required, false);
        wrapper.setProps({ required: true })
...[19404 characters omitted]...
 source of the callback.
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
packages/material-ui/src/RootRef/index.js
packages/material-ui/src/RootRef/RootRef.test.js
packages/material-ui/src/RootRef/RootRef.js
packages/material-ui/src/index.js
packages/material-ui/src/Tooltip/Tooltip.test.js
packages/material-ui/src/Tooltip/Tooltip.js
packages/material-ui/src/Modal/Modal.js
docs/src/pages/demos/tooltips/tooltips-de.md:2:title: Tooltip React component
docs/src/pages/demos/tooltips/tooltips-de.md:3:components: Tooltip
docs/src/pages/demos/tooltips/tooltips-de.md:5:# Tooltips
docs/src/pages/demos/tooltips/tooltips-de.md:7:<p class="description">Tooltips display informative text when users hover over, focus on, or tap an element.</p>
docs/src/pages/demos/tooltips/tooltips-de.md:9:When activated, [Tooltips](https://material.io/design/components/tooltips.html) display a text label identifying an element, such as a description of its function.
docs/src/pages/demos/tooltips/tooltips-de.md:11:## Simple Tooltips
docs/src/pages/demos/tooltips/tooltips-de.md:13:{{"demo": "pages/demos/tooltips/SimpleTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:15:## Positioned Tooltips
docs/src/pages/demos/tooltips/tooltips-de.md:17:The `Tooltip` has 12 **placements** choice. They don’t have directional arrows; instead, they rely on motion emanating from the source to convey direction.
docs/src/pages/demos/tooltips/tooltips-de.md:19:{{"demo": "pages/demos/tooltips/PositionedTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:21:## Customized Tooltips
docs/src/pages/demos/tooltips/tooltips-de.md:23:If you have been reading the [overrides documentation page](/customization/overrides/) but you are not confident jumping in, here's an example of how you can theme a tooltip.
docs/src/pages/demos/tooltips/tooltips-de.md:27:{{"demo": "pages/demos/tooltips/CustomizedTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:31:The tooltip needs to apply DOM event listeners to its child element. If the child is a custom React element, you need to make sure that it spreads its properties to the underlying DOM element.
docs/src/pages/demos/tooltips/tooltips-de.md:41:<Tooltip title="Delete">
docs/src/pages/demos/tooltips/tooltips-de.md:43:</Tooltip>
docs/src/pages/demos/tooltips/tooltips-de.md:50:You can define the types of events that cause a tooltip to show.
docs/src/pages/demos/tooltips/tooltips-de.md:52:{{"demo": "pages/demos/tooltips/TriggersTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:54:## Controlled Tooltips
docs/src/pages/demos/tooltips/tooltips-de.md:56:You can use the `open`, `onOpen` and `onClose` properties to control the behavior of the tooltip.
docs/src/pages/demos/tooltips/tooltips-de.md:58:{{"demo": "pages/demos/tooltips/ControlledTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:62:The `Tooltip` wraps long text by default to make it readable.
docs/src/pages/demos/tooltips/tooltips-de.md:64:{{"demo": "pages/demos/tooltips/VariableWidth.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:68:A tooltip can be interactive. It won't close when the user hovers over the tooltip before the `leaveDelay` is expired.
docs/src/pages/demos/tooltips/tooltips-de.md:70:{{"demo": "pages/demos/tooltips/InteractiveTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:74:By default disabled elements like `<button>` do not trigger user interactions so a `Tooltip` will not activate on normal events like hover. To accommodate disabled elements, add a simple wrapper element like a `span`.
docs/src/pages/demos/tooltips/tooltips-de.md:76:{{"demo": "pages/demos/tooltips/DisabledTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:82:{{"demo": "pages/demos/tooltips/TransitionsTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-de.md:86:The tooltip is normally shown immediately when the user's mouse hovers over the element, and hides immediately when the user's mouse leaves. A delay in showing or hiding the tooltip can be added through the properties `enterDelay` and `leaveDelay`, as shown in the Controlled Tooltips demo above.
docs/src/pages/demos/tooltips/tooltips-de.md:88:On mobile, the tooltip is displayed when the user longpresses the element and hides after a delay of 1500ms. You can disable this feature with the `disableTouchListener` property.
docs/src/pages/demos/tooltips/tooltips-de.md:90:{{"demo": "pages/demos/tooltips/DelayTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:2:title: Tooltip React component
docs/src/pages/demos/tooltips/tooltips-es.md:3:components: Tooltip
docs/src/pages/demos/tooltips/tooltips-es.md:5:# Tooltips
docs/src/pages/demos/tooltips/tooltips-es.md:7:<p class="description">Tooltips display informative text when users hover over, focus on, or tap an element.</p>
docs/src/pages/demos/tooltips/tooltips-es.md:9:When activated, [Tooltips](https://material.io/design/components/tooltips.html) display a text label identifying an element, such as a description of its function.
docs/src/pages/demos/tooltips/tooltips-es.md:11:## Simple Tooltips
docs/src/pages/demos/tooltips/tooltips-es.md:13:{{"demo": "pages/demos/tooltips/SimpleTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:15:## Positioned Tooltips
docs/src/pages/demos/tooltips/tooltips-es.md:17:The `Tooltip` has 12 **placements** choice. They don’t have directional arrows; instead, they rely on motion emanating from the source to convey direction.
docs/src/pages/demos/tooltips/tooltips-es.md:19:{{"demo": "pages/demos/tooltips/PositionedTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:21:## Customized Tooltips
docs/src/pages/demos/tooltips/tooltips-es.md:23:If you have been reading the [overrides documentation page](/customization/overrides/) but you are not confident jumping in, here's an example of how you can theme a tooltip.
docs/src/pages/demos/tooltips/tooltips-es.md:27:{{"demo": "pages/demos/tooltips/CustomizedTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:31:The tooltip needs to apply DOM event listeners to its child element. If the child is a custom React element, you need to make sure that it spreads its properties to the underlying DOM element.
docs/src/pages/demos/tooltips/tooltips-es.md:41:<Tooltip title="Delete">
docs/src/pages/demos/tooltips/tooltips-es.md:43:</Tooltip>
docs/src/pages/demos/tooltips/tooltips-es.md:50:You can define the types of events that cause a tooltip to show.
docs/src/pages/demos/tooltips/tooltips-es.md:52:{{"demo": "pages/demos/tooltips/TriggersTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:54:## Controlled Tooltips
docs/src/pages/demos/tooltips/tooltips-es.md:56:You can use the `open`, `onOpen` and `onClose` properties to control the behavior of the tooltip.
docs/src/pages/demos/tooltips/tooltips-es.md:58:{{"demo": "pages/demos/tooltips/ControlledTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:62:The `Tooltip` wraps long text by default to make it readable.
docs/src/pages/demos/tooltips/tooltips-es.md:64:{{"demo": "pages/demos/tooltips/VariableWidth.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:68:A tooltip can be interactive. It won't close when the user hovers over the tooltip before the `leaveDelay` is expired.
docs/src/pages/demos/tooltips/tooltips-es.md:70:{{"demo": "pages/demos/tooltips/InteractiveTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:74:By default disabled elements like `<button>` do not trigger user interactions so a `Tooltip` will not activate on normal events like hover. To accommodate disabled elements, add a simple wrapper element like a `span`.
docs/src/pages/demos/tooltips/tooltips-es.md:76:{{"demo": "pages/demos/tooltips/DisabledTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:82:{{"demo": "pages/demos/tooltips/TransitionsTooltips.js"}}
docs/src/pages/demos/tooltips/tooltips-es.md:86:The tooltip is normally shown immediately when the user's mouse hovers over the element, and hides immediately when the user's mouse leaves. A delay in showing or hiding the tooltip can be added through the properties `enterDelay` and `leaveDelay`, as shown in the Controlled Tooltips demo above.

~~~

#### 4. bash

~~~
cd /testbed && sed -n 195,420p packages/material-ui/src/Tooltip/Tooltip.js; sed -n 1,75p packages/material-ui/src/Tooltip/Tooltip.test.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
      childrenProps.onMouseLeave(event);
    }

    clearTimeout(this.enterTimer);
    clearTimeout(this.leaveTimer);
    if (leaveDelay) {
      event.persist();
      this.leaveTimer = setTimeout(() => {
        this.handleClose(event);
      }, leaveDelay);
    } else {
      this.handleClose(event);
    }
  };

  handleClose = event => {
    if (!this.isControlled) {
      this.setState({ open: false });
    }

    if (this.props.onClose) {
      this.props.onClose(event);
    }

    clearTimeout(this.closeTimer);
    this.closeTimer = setTimeout(() => {
      this.ignoreNonTouchEvents = false;
    }, this.props.theme.transitions.duration.shortest);
  };

  handleTouchStart = event => {
    this.ignoreNonTouchEvents = true;
    const { children, enterTouchDelay } = this.props;

    if (children.props.onTouchStart) {
      children.props.onTouchStart(event);
    }

    clearTimeout(this.leaveTimer);
    clearTimeout(this.closeTimer);
    clearTimeout(this.touchTimer);
    event.persist();
    this.touchTimer = setTimeout(() => {
      this.handleEnter(event);
    }, enterTouchDelay);
  };

  handleTouchEnd = event => {
    const { children, leaveTouchDelay } = this.props;

    if (children.props.onTouchEnd) {
      children.props.onTouchEnd(event);
    }

    clearTimeout(this.touchTimer);
    clearTimeout(this.leaveTimer);
    event.persist();
    this.leaveTimer = setTimeout(() => {
      this.handleClose(event);
    }, leaveTouchDelay);
  };

  render() {
    const {
      children,
      classes,
      disableFocusListener,
      disableHoverListener,
      disableTouchListener,
      enterDelay,
      enterTouchDelay,
      id,
      interactive,
      leaveDelay,
      leaveTouchDelay,
      onClose,
      onOpen,
      open: openProp,
      placement,
      PopperProps,
      theme,
      title,
      TransitionComponent,
      TransitionProps,
      ...other
    } = this.props;

    let open = this.isControlled ? openProp : this.state.open;

    // There is no point in displaying an empty tooltip.
    if (title === '') {
      open = false;
    }

    // For accessibility and SEO concerns, we render the title to the DOM node when
    // the tooltip is hidden. However, we have made a tradeoff when
    // `disableHoverListener` is set. This title logic is disabled.
    // It's allowing us to keep the implementation size minimal.
    // We are open to change the tradeoff.
    const shouldShowNativeTitle = !open && !disableHoverListener;
    const childrenProps = {
      'aria-describedby': open ? id || this.defaultId : null,
      title: shouldShowNativeTitle && typeof title === 'string' ? title : null,
      ...other,
      ...children.props,
      className: classNames(other.className, children.props.className),
    };

    if (!disableTouchListener) {
      childrenProps.onTouchStart = this.handleTouchStart;
      childrenProps.onTouchEnd = this.handleTouchEnd;
    }

    if (!disableHoverListener) {
      childrenProps.onMouseOver = this.handleEnter;
      childrenProps.onMouseLeave = this.handleLeave;
    }

    if (!disableFocusListener) {
      childrenProps.onFocus = this.handleFocus;
      childrenProps.onBlur = this.handleLeave;
    }

    const interactiveWrapperListeners = interactive
      ? {
          onMouseOver: childrenProps.onMouseOver,
          onMouseLeave: childrenProps.onMouseLeave,
          onFocus: childrenProps.onFocus,
          onBlur: childrenProps.onBlur,
        }
      : {};

    warning(
      !children.props.title,
      [
        'Material-UI: you have provided a `title` property to the child of <Tooltip />.',
        `Remove this title property \`${children.props.title}\` or the Tooltip component.`,
      ].join('\n'),
    );

    return (
      <React.Fragment>
        <RootRef rootRef={this.onRootRef}>{React.cloneElement(children, childrenProps)}</RootRef>
        <Popper
          className={classNames(classes.popper, {
            [classes.popperInteractive]: interactive,
          })}
          placement={placement}
          anchorEl={this.childrenRef}
          open={open}
          id={childrenProps['aria-describedby']}
          transition
          {...interactiveWrapperListeners}
          {...PopperProps}
        >
          {({ placement: placementInner, TransitionProps: TransitionPropsInner }) => (
            <TransitionComponent
              timeout={theme.transitions.duration.shorter}
              {...TransitionPropsInner}
              {...TransitionProps}
            >
              <div
                className={classNames(
                  classes.tooltip,
                  {
                    [classes.touch]: this.ignoreNonTouchEvents,
                  },
                  classes[`tooltipPlacement${capitalize(placementInner.split('-')[0])}`],
                )}
              >
                {title}
              </div>
            </TransitionComponent>
          )}
        </Popper>
      </React.Fragment>
    );
  }
}

Tooltip.propTypes = {
  /**
   * Tooltip reference element.
   */
  children: PropTypes.element.isRequired,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * Do not respond to focus events.
   */
  disableFocusListener: PropTypes.bool,
  /**
   * Do not respond to hover events.
   */
  disableHoverListener: PropTypes.bool,
  /**
   * Do not respond to long press touch events.
   */
  disableTouchListener: PropTypes.bool,
  /**
   * The number of milliseconds to wait before showing the tooltip.
   * This property won't impact the enter touch delay (`enterTouchDelay`).
   */
  enterDelay: PropTypes.number,
  /**
   * The number of milliseconds a user must touch the element before showing the tooltip.
   */
  enterTouchDelay: PropTypes.number,
  /**
   * The relationship between the tooltip and the wrapper component is not clear from the DOM.
   * This property is used with aria-describedby to solve the accessibility issue.
   * If you don't provide this property. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * Makes a tooltip interactive, i.e. will not close when the user
   * hovers over the tooltip before the `leaveDelay` is expired.
   */
  interactive: PropTypes.bool,
  /**
   * The number of milliseconds to wait before hiding the tooltip.
   * This property won't impact the leave touch delay (`leaveTouchDelay`).
   */
import React from 'react';
import { assert } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
import Popper from '../Popper';
import Tooltip from './Tooltip';
import createMuiTheme from '../styles/createMuiTheme';

function persist() {}

const TooltipNaked = unwrap(Tooltip);
const theme = createMuiTheme();

describe('<Tooltip />', () => {
  let shallow;
  let mount;
  let classes;
  let clock;
  const defaultProps = {
    children: <span>Hello World</span>,
    theme,
    title: 'Hello World',
  };

  before(() => {
    shallow = createShallow({ dive: true, disableLifecycleMethods: true });
    mount = createMount();
    classes = getClasses(<Tooltip {...defaultProps} />);
    clock = useFakeTimers();
  });

  after(() => {
    clock.restore();
    mount.cleanUp();
  });

  it('should render the correct structure', () => {
    const wrapper = shallow(<Tooltip {...defaultProps} />);
    assert.strictEqual(wrapper.type(), React.Fragment);
    assert.strictEqual(wrapper.childAt(0).name(), 'RootRef');
    assert.strictEqual(wrapper.childAt(1).name(), 'Popper');
    assert.strictEqual(wrapper.childAt(1).hasClass(classes.popper), true);
  });

  describe('prop: disableHoverListener', () => {
    it('should hide the native title', () => {
      const wrapper = shallow(
        <Tooltip {...defaultProps} title="Hello World" disableHoverListener>
          <button type="submit">Hello World</button>
        </Tooltip>,
      );

      const children = wrapper.find('button');
      assert.strictEqual(children.props().title, null);
    });
  });

  describe('prop: title', () => {
    it('should display if the title is present', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} open />);
      assert.strictEqual(wrapper.find(Popper).props().open, true);
    });

    it('should not display if the title is an empty string', () => {
      const wrapper = shallow(<Tooltip {...defaultProps} title="" open />);
      assert.strictEqual(wrapper.find(Popper).props().open, false);
    });

    it('should be passed down to the child as a native title', () => {
      const wrapper = shallow(
        <Tooltip {...defaultProps} title="Hello World">
          <button type="submit">Hello World</button>
        </Tooltip>,
      );

~~~

#### 5. bash

~~~
cd /testbed && sed -n 1,215p packages/material-ui/src/FormControl/FormControl.js; git log --format='%h %ad %s' -S'document.activeElement' -- packages/material-ui/src/Tooltip/Tooltip.js; git log -3 -p -S'document.activeElement' -- packages/material-ui/src/Tooltip | head -300
~~~

#### 6. bash

~~~
cd /testbed && sed -n 180,460p packages/material-ui/src/InputBase/InputBase.js; cat packages/material-ui/src/Select/SelectInput.js | sed -n 1,330p
~~~

**Result 5**

~~~
exit code 0, 0.7s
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
e962d833f Wed Sep 19 11:28:42 2018 +0300 [Tooltip] Fix unwanted tooltip opening (#12929)
commit e962d833f45873f2be2206168c6c65d7699c5628
Author: [author removed]
Date:   Wed Sep 19 11:28:42 2018 +0300

    [Tooltip] Fix unwanted tooltip opening (#12929)

    * [Tooltip] Fixed unwanted tooltip opening, when wrapped element is not active (#12853)

    * fix the tests

diff --git a/packages/material-ui/src/Tooltip/Tooltip.js b/packages/material-ui/src/Tooltip/Tooltip.js
index 4fade1485..c235bda73 100644
--- a/packages/material-ui/src/Tooltip/Tooltip.js
+++ b/packages/material-ui/src/Tooltip/Tooltip.js
@@ -138,18 +138,22 @@ class Tooltip extends React.Component {
     // The autoFocus of React might trigger the event before the componentDidMount.
     // We need to account for this eventuality.
     this.focusTimer = setTimeout(() => {
-      this.handleEnter(event);
-    });
+      // We need to make sure the focus hasn't moved since the event was triggered.
+      if (this.childrenRef === document.activeElement) {
+        this.handleEnter(event);
+      }
+    }, 0);
+
+    const childrenProps = this.props.children.props;
+    if (childrenProps.onFocus) {
+      childrenProps.onFocus(event);
+    }
   };

   handleEnter = event => {
     const { children, enterDelay } = this.props;
     const childrenProps = children.props;

-    if (event.type === 'focus' && childrenProps.onFocus) {
-      childrenProps.onFocus(event);
-    }
-
     if (event.type === 'mouseover' && childrenProps.onMouseOver) {
       childrenProps.onMouseOver(event);
     }
diff --git a/packages/material-ui/src/Tooltip/Tooltip.test.js b/packages/material-ui/src/Tooltip/Tooltip.test.js
index 667e6e835..1a1d33b9c 100644
--- a/packages/material-ui/src/Tooltip/Tooltip.test.js
+++ b/packages/material-ui/src/Tooltip/Tooltip.test.js
@@ -4,12 +4,16 @@ import React from 'react';
 import { assert } from 'chai';
 import { spy, useFakeTimers } from 'sinon';
 import consoleErrorMock from 'test/utils/consoleErrorMock';
-import { createShallow, createMount, getClasses } from '../test-utils';
+import { createShallow, createMount, getClasses, unwrap } from '../test-utils';
 import Popper from '../Popper';
 import Tooltip from './Tooltip';
+import createMuiTheme from '../styles/createMuiTheme';

 function persist() {}

+const TooltipNaked = unwrap(Tooltip);
+const theme = createMuiTheme();
+
 describe('<Tooltip />', () => {
   let shallow;
   let mount;
@@ -138,23 +142,29 @@ describe('<Tooltip />', () => {

   describe('prop: delay', () => {
     it('should take the enterDelay into account', () => {
-      const wrapper = shallow(<Tooltip enterDelay={111} {...defaultProps} />);
-      wrapper.instance().childrenRef = document.createElement('div');
-      const children = wrapper.childAt(0).childAt(0);
-      children.simulate('focus', { type: 'focus', persist });
+      const wrapper = mount(
+        <TooltipNaked classes={{}} theme={theme} enterDelay={111} {...defaultProps} />,
+      );
+      const childrenRef = wrapper.instance().childrenRef;
+      childrenRef.tabIndex = 0;
+      childrenRef.focus();
+      assert.strictEqual(document.activeElement, childrenRef);
       assert.strictEqual(wrapper.state().open, false);
       clock.tick(111);
       assert.strictEqual(wrapper.state().open, true);
     });

     it('should take the leaveDelay into account', () => {
-      const wrapper = shallow(<Tooltip leaveDelay={111} {...defaultProps} />);
-      wrapper.instance().childrenRef = document.createElement('div');
-      const children = wrapper.childAt(0).childAt(0);
-      children.simulate('focus', { type: 'focus', persist });
+      const wrapper = mount(
+        <TooltipNaked classes={{}} theme={theme} leaveDelay={111} {...defaultProps} />,
+      );
+      const childrenRef = wrapper.instance().childrenRef;
+      childrenRef.tabIndex = 0;
+      childrenRef.focus();
+      assert.strictEqual(document.activeElement, childrenRef);
       clock.tick(0);
       assert.strictEqual(wrapper.state().open, true);
-      children.simulate('blur', { type: 'blur', persist });
+      childrenRef.blur();
       assert.strictEqual(wrapper.state().open, true);
       clock.tick(111);
       assert.strictEqual(wrapper.state().open, false);

~~~

**Result 6**

~~~
exit code 0, 0.3s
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
            onKeyDown={onKeyDown}
            onKeyUp={onKeyUp}
            placeholder={placeholder}
            readOnly={readOnly}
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
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import warning from 'warning';
import { componentPropType } from '@material-ui/utils';
import Menu from '../Menu/Menu';
import { isFilled } from '../InputBase/utils';
import { setRef } from '../utils/reactHelpers';

function areEqualValues(a, b) {
  if (typeof b === 'object' && b !== null) {
    return a === b;
  }

  return String(a) === String(b);
}

/**
 * @ignore - internal component.
 */
class SelectInput extends React.Component {
  ignoreNextBlur = false;

  constructor(props) {
    super();
    this.isOpenControlled = props.open !== undefined;
    this.state = {
      menuMinWidth: null,
      open: false,
    };
  }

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
      // Perform the layout computation outside of the render method.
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
      event.target = { value, name };
      onChange(event, child);
    }
  };

  handleBlur = event => {
    if (this.ignoreNextBlur === true) {
      // The parent components are relying on the bubbling of the event.
      event.stopPropagation();
      this.ignoreNextBlur = false;
      return;
    }

    if (this.props.onBlur) {
      const { value, name } = this.props;
      event.persist();
      event.target = { value, name };
      this.props.onBlur(event);
    }
  };

  handleKeyDown = event => {
    if (this.props.readOnly) {
      return;
    }

    if (
      [
        ' ',
        'ArrowUp',
        'ArrowDown',
        // The native select doesn't respond to enter on MacOS, but it's recommended by
        // https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html
        'Enter',
      ].indexOf(event.key) !== -1
    ) {
      event.preventDefault();
      // Opening the menu is going to blur the. It will be focused back when closed.
      this.ignoreNextBlur = true;
      this.update({
        open: true,
        event,
      });
    }
  };

  handleDisplayRef = ref => {
    this.displayRef = ref;
  };

  handleInputRef = ref => {
    const { inputRef } = this.props;

    if (!inputRef) {
      return;
    }

    const nodeProxy = {
      node: ref,
      // By pass the native input as we expose a rich object (array).
      value: this.props.value,
      focus: () => {
        this.displayRef.focus();
      },
    };

    setRef(inputRef, nodeProxy);
  };

  render() {
    const {
      autoWidth,
      children,
      classes,
      className,
      disabled,
      displayEmpty,
      IconComponent,
      inputRef,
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
          aria-owns={open ? `menu-${name || ''}` : undefined}
          aria-haspopup="true"
          onKeyDown={this.handleKeyDown}
          onBlur={this.handleBlur}
          onClick={disabled || readOnly ? null : this.handleClick}
          onFocus={onFocus}
          // The id can help with end-to-end testing automation.
          id={name ? `select-${name}` : undefined}
          {...SelectDisplayProps}
        >
          {/* So the vertical align positioning algorithm kicks in. */}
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

~~~

**Solver note**

~~~
The Tooltip bug comes from handleFocus requiring the child's root node to be the focused element, which misses TextFields that focus an inner input; that check must stay for #12853. I'm checking the DOM helpers and RootRef before writing tests.


~~~

#### 7. bash

~~~
cd /testbed && grep -rnE "contains\(|dom-helpers|ownerDocument" packages/material-ui/src --include=*.js | grep -v test.js; cat node_modules/dom-helpers/query/contains.js; sed -n 25,80p packages/material-ui/src/RootRef/RootRef.js; cat packages/material-ui/src/test-utils/createMount.js; cat docs/src/pages/demos/tooltips/TriggersTooltips.js; grep -n '"browser\|chromedriver\|IE\|ie ' babel.config.js .browserslistrc 2>/dev/null; ls packages/material-ui/test/integration; grep -rn "Tooltip" packages/material-ui/test test --include=*.js --include=*.tsx -l
~~~

**Result 7**

~~~
exit code 0, 0.5s
packages/material-ui/src/utils/helpers.js:15:export function contains(obj, pred) {
packages/material-ui/src/utils/helpers.js:25:    if (predType === 'object' && contains(arr[i], pred)) {
packages/material-ui/src/utils/ownerDocument.js:1:function ownerDocument(node) {
packages/material-ui/src/utils/ownerDocument.js:2:  return (node && node.ownerDocument) || document;
packages/material-ui/src/utils/ownerDocument.js:5:export default ownerDocument;
packages/material-ui/src/utils/ownerWindow.js:1:import ownerDocument from './ownerDocument';
packages/material-ui/src/utils/ownerWindow.js:4:  const doc = ownerDocument(node);
packages/material-ui/src/Portal/Portal.js:4:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/Portal/Portal.js:13:  return ownerDocument(ReactDOM.findDOMNode(element));
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:7:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:51:    const doc = ownerDocument(this.node);
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:55:      doc.documentElement.contains(event.target) &&
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:56:      !this.node.contains(event.target)
packages/material-ui/src/Menu/Menu.js:6:import getScrollbarSize from 'dom-helpers/util/scrollbarSize';
packages/material-ui/src/Popover/Popover.js:10:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/Popover/Popover.js:219:    const anchorElement = getAnchorEl(anchorEl) || ownerDocument(this.paperRef).body;
packages/material-ui/src/Popover/Popover.js:237:      if (contentAnchorEl && element.contains(contentAnchorEl)) {
packages/material-ui/src/Popover/Popover.js:317:      containerProp || (anchorEl ? ownerDocument(getAnchorEl(anchorEl)).body : undefined);
packages/material-ui/src/ButtonBase/focusVisible.js:2:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/ButtonBase/focusVisible.js:25:    const doc = ownerDocument(element);
packages/material-ui/src/ButtonBase/focusVisible.js:30:      (activeElement === element || element.contains(activeElement))
packages/material-ui/src/Modal/ModalManager.js:1:import css from 'dom-helpers/style';
packages/material-ui/src/Modal/ModalManager.js:2:import getScrollbarSize from 'dom-helpers/util/scrollbarSize';
packages/material-ui/src/Modal/ModalManager.js:3:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/Modal/ModalManager.js:41:    const fixedNodes = ownerDocument(data.container).querySelectorAll('.mui-fixed');
packages/material-ui/src/Modal/ModalManager.js:62:  const fixedNodes = ownerDocument(data.container).querySelectorAll('.mui-fixed');
packages/material-ui/src/Modal/isOverflowing.js:1:import isWindow from 'dom-helpers/query/isWindow';
packages/material-ui/src/Modal/isOverflowing.js:2:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/Modal/isOverflowing.js:11:  const doc = ownerDocument(container);
packages/material-ui/src/Modal/Modal.js:7:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/Modal/Modal.js:80:      this.lastFocus = ownerDocument(this.mountNode).activeElement;
packages/material-ui/src/Modal/Modal.js:111:    const doc = ownerDocument(this.mountNode);
packages/material-ui/src/Modal/Modal.js:151:    const doc = ownerDocument(this.mountNode);
packages/material-ui/src/Modal/Modal.js:210:    const currentActiveElement = ownerDocument(this.mountNode).activeElement;
packages/material-ui/src/Modal/Modal.js:212:    if (!this.dialogRef.contains(currentActiveElement)) {
packages/material-ui/src/Modal/Modal.js:235:    const currentActiveElement = ownerDocument(this.mountNode).activeElement;
packages/material-ui/src/Modal/Modal.js:237:    if (!this.dialogRef.contains(currentActiveElement)) {
packages/material-ui/src/MenuList/MenuList.js:7:import ownerDocument from '../utils/ownerDocument';
packages/material-ui/src/MenuList/MenuList.js:31:        const currentFocus = ownerDocument(list).activeElement;
packages/material-ui/src/MenuList/MenuList.js:32:        if (!list.contains(currentFocus)) {
packages/material-ui/src/MenuList/MenuList.js:46:    const currentFocus = ownerDocument(list).activeElement;
packages/material-ui/src/MenuList/MenuList.js:50:      (!currentFocus || (currentFocus && !list.contains(currentFocus)))
packages/material-ui/src/MenuList/MenuList.js:112:    const currentFocus = ownerDocument(list).activeElement;
"use strict";

var _interopRequireDefault = require("@babel/runtime/helpers/interopRequireDefault");

exports.__esModule = true;
exports.default = void 0;

var _inDOM = _interopRequireDefault(require("../util/inDOM"));

var _default = function () {
  // HTML DOM and SVG DOM may have different support levels,
  // so we need to check on context instead of a document root element.
  return _inDOM.default ? function (context, node) {
    if (context.contains) {
      return context.contains(node);
    } else if (context.compareDocumentPosition) {
      return context === node || !!(context.compareDocumentPosition(node) & 16);
    } else {
      return fallback(context, node);
    }
  } : fallback;
}();

exports.default = _default;

function fallback(context, node) {
  if (node) do {
    if (node === context) return true;
  } while (node = node.parentNode);
  return false;
}

module.exports = exports["default"]; *   }
 *
 *   render() {
 *     return (
 *       <RootRef rootRef={this.domRef}>
 *         <SomeChildComponent />
 *       </RootRef>
 *     );
 *   }
 * }
 * ```
 */
class RootRef extends React.Component {
  componentDidMount() {
    this.ref = ReactDOM.findDOMNode(this);
    setRef(this.props.rootRef, this.ref);
  }

  componentDidUpdate(prevProps) {
    const ref = ReactDOM.findDOMNode(this);

    if (prevProps.rootRef !== this.props.rootRef || this.ref !== ref) {
      if (prevProps.rootRef !== this.props.rootRef) {
        setRef(prevProps.rootRef, null);
      }

      this.ref = ref;
      setRef(this.props.rootRef, this.ref);
    }
  }

  componentWillUnmount() {
    this.ref = null;
    setRef(this.props.rootRef, null);
  }

  render() {
    return this.props.children;
  }
}

RootRef.propTypes = {
  /**
   * The wrapped element.
   */
  children: PropTypes.element.isRequired,
  /**
   * Provide a way to access the DOM node of the wrapped element.
   * You can provide a callback ref or a `React.createRef()` ref.
   */
  rootRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]).isRequired,
};

if (process.env.NODE_ENV !== 'production') {
  RootRef.propTypes = exactProp(RootRef.propTypes);
}
import ReactDOM from 'react-dom';
import { mount as enzymeMount } from 'enzyme';

// Generate an enhanced mount function.
export default function createMount(options1 = {}) {
  const { mount = enzymeMount, ...other1 } = options1;

  const attachTo = window.document.createElement('div');
  attachTo.className = 'app';
  attachTo.setAttribute('id', 'app');
  window.document.body.insertBefore(attachTo, window.document.body.firstChild);

  const mountWithContext = function mountWithContext(node, options2 = {}) {
    return mount(node, {
      attachTo,
      ...other1,
      ...options2,
    });
  };

  mountWithContext.attachTo = attachTo;
  mountWithContext.cleanUp = () => {
    ReactDOM.unmountComponentAtNode(attachTo);
    attachTo.parentNode.removeChild(attachTo);
  };

  return mountWithContext;
}
import React from 'react';
import Grid from '@material-ui/core/Grid';
import Button from '@material-ui/core/Button';
import Tooltip from '@material-ui/core/Tooltip';
import ClickAwayListener from '@material-ui/core/ClickAwayListener';

class TriggersTooltips extends React.Component {
  state = {
    open: false,
  };

  handleTooltipClose = () => {
    this.setState({ open: false });
  };

  handleTooltipOpen = () => {
    this.setState({ open: true });
  };

  render() {
    return (
      <div>
        <Grid container justify="center">
          <Grid item>
            <Tooltip disableFocusListener title="Add">
              <Button>Hover or touch</Button>
            </Tooltip>
          </Grid>
          <Grid item>
            <Tooltip disableHoverListener title="Add">
              <Button>Focus or touch</Button>
            </Tooltip>
          </Grid>
          <Grid item>
            <Tooltip disableFocusListener disableTouchListener title="Add">
              <Button>Hover</Button>
            </Tooltip>
          </Grid>
          <Grid item>
            <ClickAwayListener onClickAway={this.handleTooltipClose}>
              <div>
                <Tooltip
                  PopperProps={{
                    disablePortal: true,
                  }}
                  onClose={this.handleTooltipClose}
                  open={this.state.open}
                  disableFocusListener
                  disableHoverListener
                  disableTouchListener
                  title="Add"
                >
                  <Button onClick={this.handleTooltipOpen}>Click</Button>
                </Tooltip>
              </div>
            </ClickAwayListener>
          </Grid>
        </Grid>
      </div>
    );
  }
}

export default TriggersTooltips;
.browserslistrc:1:ie 11
Menu.test.js
MenuList.test.js
NestedMenu.test.js
Select.test.js
TableCell.test.js
TableRow.test.js
fixtures
packages/material-ui/test/typescript/components.spec.tsx
test/regressions/tests/SpeedDial/Directions.js
test/regressions/tests/Tooltip/PositionedTooltips.js

~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "  describe('forward', () => {\n    it('should forward",
 "new": "  describe('focus inside the child element', () => {\n    const currencies = [{ value: 'USD', label: '$' }, { value: 'BTC', label: '฿' }];\n\n    function isOpen(wrapper) {\n      wrapper.update();\n      return wrapper.find(Popper).props().open;\n    }\n\n    function assertFocusBehavior(element, selector) {\n      const wrapper = mount(element);\n      const target = wrapper\n        .find(selector)\n        .first()\n        .getDOMNode();\n      assert.strictEqual(isOpen(wrapper), false);\n      target.focus();\n      assert.strictEqual(document.activeElement, target);\n      clock.tick(0);\n      assert.strictEqual(isOpen(wrapper), true);\n      target.blur();\n      clock.tick(0);\n      assert.strictEqual(isOpen(wrapper), false);\n    }\n\n    it('should display the tooltip when a TextField is focused', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" />\n        </Tooltip>,\n        'input',\n      );\n    });\n\n    it('should not require disableHoverListener', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\">\n          <TextField label=\"TestTooltip\" />\n        </Tooltip>,\n        'input',\n      );\n    });\n\n    ['filled', 'outlined'].forEach(variant => {\n      it(`should work with the ${variant} TextField`, () => {\n        assertFocusBehavior(\n          <Tooltip title=\"TestTooltip\" disableHoverListener>\n            <TextField label=\"TestTooltip\" variant={variant} />\n          </Tooltip>,\n          'input',\n        );\n      });\n    });\n\n    it('should work with a multiline TextField', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" multiline rows={2} />\n        </Tooltip>,\n        'textarea',\n      );\n    });\n\n    it('should work with a select TextField', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" select value=\"USD\">\n            {currencies.map(option => (\n              <option key={option.value} value={option.value}>\n                {option.label}\n              </option>\n            ))}\n          </TextField>\n        </Tooltip>,\n        'div[data-mui-test=\"SelectDisplay\"]',\n      );\n    });\n\n    it('should work with a native select TextField', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" select SelectProps={{ native: true }}>\n            {currencies.map(option => (\n              <option key={option.value} value={option.value}>\n                {option.label}\n              </option>\n            ))}\n          </TextField>\n        </Tooltip>,\n        'select',\n      );\n    });\n\n    it('should work with an Input', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <Input />\n        </Tooltip>,\n        'input',\n      );\n    });\n\n    it('should work with a FormControl', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <FormControl>\n            <Input />\n          </FormControl>\n        </Tooltip>,\n        'input',\n      );\n    });\n\n    it('should work with a native element wrapping the focused element', () => {\n      assertFocusBehavior(\n        <Tooltip title=\"TestTooltip\">\n          <span>\n            <button type=\"button\">Hello World</button>\n          </span>\n        </Tooltip>,\n        'button',\n      );\n    });\n\n    it('should work with an autoFocus TextField', () => {\n      const wrapper = mount(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" autoFocus />\n        </Tooltip>,\n      );\n      clock.tick(0);\n      assert.strictEqual(isOpen(wrapper), true);\n    });\n\n    it('should call the onFocus and onBlur properties of the TextField', () => {\n      const handleFocus = spy();\n      const handleBlur = spy();\n      const wrapper = mount(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" onFocus={handleFocus} onBlur={handleBlur} />\n        </Tooltip>,\n      );\n      const input = wrapper.find('input').getDOMNode();\n      input.focus();\n      clock.tick(0);\n      assert.strictEqual(handleFocus.callCount, 1);\n      input.blur();\n      assert.strictEqual(handleBlur.callCount, 1);\n    });\n\n    it('should not display the tooltip with disableFocusListener', () => {\n      const wrapper = mount(\n        <Tooltip title=\"TestTooltip\" disableFocusListener>\n          <TextField label=\"TestTooltip\" />\n        </Tooltip>,\n      );\n      wrapper\n        .find('input')\n        .getDOMNode()\n        .focus();\n      clock.tick(0);\n      assert.strictEqual(isOpen(wrapper), false);\n    });\n\n    it('should not display the tooltip if the focus has moved outside', () => {\n      const wrapper = mount(\n        <Tooltip title=\"TestTooltip\" disableHoverListener>\n          <TextField label=\"TestTooltip\" />\n        </Tooltip>,\n      );\n      const outside = document.createElement('button');\n      document.body.appendChild(outside);\n      wrapper\n        .find('input')\n        .getDOMNode()\n        .focus();\n      outside.focus();\n      assert.strictEqual(document.activeElement, outside);\n      clock.tick(0);\n      assert.strictEqual(isOpen(wrapper), false);\n      document.body.removeChild(outside);\n    });\n  });\n\n  describe('forward', () => {\n    it('should forward"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.test.js",
 "old": "import Popper from '../Popper';\n",
 "new": "import FormControl from '../FormControl';\nimport Input from '../Input';\nimport Popper from '../Popper';\nimport TextField from '../TextField';\n"
}
~~~

#### 10. bash

~~~
cd /testbed && NODE_ENV=test npx mocha packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | head -190; git diff package.json | head -30; cat test/mocha.opts
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
exit code 124 (went idle without ending and was stopped), 110.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․!!!․․․․․․․!!!!!!!!!!!!!!!!!․․

  20 passing (358ms)
  20 failing

  1) <Tooltip />
       mount
         should mount without any issue:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:9019:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9277:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:18266:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:19159:7)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:19071:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:19045:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:18914:5)
      at scheduleWork (node_modules/react-dom/cjs/react-dom.development.js:18723:5)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:19391:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:19419:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:19476:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:19771:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:19911:14
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:19274:10)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:19907:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:19968:12)
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:49:25)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:174:7)
      at processImmediate (node:internal/timers:466:21)

  2) <Tooltip />
       prop: delay
         should take the enterDelay into account:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:180:23)
      at processImmediate (node:internal/timers:466:21)

  3) <Tooltip />
       prop: delay
         should take the leaveDelay into account:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:191:23)
      at processImmediate (node:internal/timers:466:21)

  4) <Tooltip />
       disabled button warning
         should not raise a warning if title is empty:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:244:7)
      at processImmediate (node:internal/timers:466:21)

  5) <Tooltip />
       disabled button warning
         should raise a warning when we can listen to events:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:255:7)
      at processImmediate (node:internal/timers:466:21)

  6) <Tooltip />
       prop: interactive
         should keep the overlay open if the popper element is hovered:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Tooltip/Tooltip.test.js:272:23)
      at processImmediate (node:internal/timers:466:21)

  7) <Tooltip />
       focus inside the child element
         should display the tooltip when a TextField is focused:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at mount (packages/material-ui/src/Tooltip/Tooltip.test.js:300:23)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:316:7)
      at processImmediate (node:internal/timers:466:21)

  8) <Tooltip />
       focus inside the child element
         should not require disableHoverListener:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at mount (packages/material-ui/src/Tooltip/Tooltip.test.js:300:23)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:325:7)
      at processImmediate (node:internal/timers:466:21)

  9) <Tooltip />
       focus inside the child element
         should work with the filled TextField:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at mount (packages/material-ui/src/Tooltip/Tooltip.test.js:300:23)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:335:9)
      at processImmediate (node:internal/timers:466:21)

  10) <Tooltip />
       focus inside the child element
         should work with the outlined TextField:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at mount (packages/material-ui/src/Tooltip/Tooltip.test.js:300:23)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:335:9)
      at processImmediate (node:internal/timers:466:21)

  11) <Tooltip />
       focus inside the child element
         should work with a multiline TextField:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
      at ReactSixteenAdapter.createRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:588:25)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:132:30)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at mount (packages/material-ui/src/Tooltip/Tooltip.test.js:300:23)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:345:7)
      at processImmediate (node:internal/timers:466:21)

  12) <Tooltip />
       focus inside the child element
         should work with a select TextField:
     TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      at getFiber (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:50:15)
      at detectFiberTags (node_modules/enzyme-adapter-react-16/build/detectFiberTags.js:101:17)
      at ReactSixteenAdapter.createMountRenderer (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:329:56)
diff --git a/package.json b/package.json
index de6c6ecb5..5d00c08ff 100644
--- a/package.json
+++ b/package.json
@@ -73,12 +73,17 @@
     "@date-io/date-fns": "^1.0.0",
     "@emotion/core": "^10.0.0",
     "@emotion/styled": "^10.0.0",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/classnames": "^2.2.6",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.7.10",
-    "@types/react-dom": "^16.0.9",
+    "@types/react-dom": "^19.1.8",
     "@types/react-router-dom": "^4.3.1",
     "@types/react-text-mask": "^5.4.2",
+    "@types/sinon": "^17.0.4",
     "@weco/next-plugin-transpile-modules": "0.0.2",
     "accept-language": "^3.0.18",
     "argos-cli": "^0.0.9",
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
Every `mount` test here fails, including the existing ones, because this Node version's global `performance.mark` clashes with the old fake timers. I'll use a preload file outside the repo for my runs only so the failures reflect the actual issue.


~~~

#### 11. bash

~~~
{
 "command": "mkdir -p /tmp/pre && echo 'try { delete globalThis.performance; } catch (e) {} if (globalThis.performance) { Object.defineProperty(globalThis, \"performance\", { value: undefined, configurable: true, writable: true }); }' > /tmp/pre/noperf.js; cd /testbed && NODE_ENV=test npx mocha --exit --reporter spec --require /tmp/pre/noperf.js packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | head -170",
 "timeout_s": 120
}
~~~

**Result 11**

~~~
exit code 0, 4.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  <Tooltip />
    ✓ should render the correct structure
    ✓ should respond to external events
    ✓ should be controllable
    ✓ should close when the interaction is over
    prop: disableHoverListener
      ✓ should hide the native title
    prop: title
      ✓ should display if the title is present
      ✓ should not display if the title is an empty string
      ✓ should be passed down to the child as a native title
    prop: placement
      ✓ should have top placement
    touch screen
      ✓ should not respond to quick events
      ✓ should open on long press
    mount
      ✓ should mount without any issue (124ms)
    prop: delay
      ✓ should take the enterDelay into account
      ✓ should take the leaveDelay into account (54ms)
    prop: overrides
      ✓ should be transparent for the onTouchStart event
      ✓ should be transparent for the onTouchEnd event
      ✓ should be transparent for the onMouseEnter event
      ✓ should be transparent for the onMouseOver event
      ✓ should be transparent for the onMouseLeave event
      ✓ should be transparent for the onFocus event
      ✓ should be transparent for the onBlur event
    disabled button warning
      ✓ should not raise a warning if title is empty
      ✓ should raise a warning when we can listen to events
    prop: interactive
      ✓ should keep the overlay open if the popper element is hovered (54ms)
    focus inside the child element
      1) should display the tooltip when a TextField is focused
      2) should not require disableHoverListener
      3) should work with the filled TextField
      4) should work with the outlined TextField
      5) should work with a multiline TextField
      6) should work with a select TextField
      7) should work with a native select TextField
      8) should work with an Input
      9) should work with a FormControl
      10) should work with a native element wrapping the focused element
      11) should work with an autoFocus TextField
      ✓ should call the onFocus and onBlur properties of the TextField
      ✓ should not display the tooltip with disableFocusListener
      ✓ should not display the tooltip if the focus has moved outside
    forward
      ✓ should forward properties to the child element
      ✓ should respect the properties priority


  29 passing (844ms)
  11 failing

  1) <Tooltip />
       focus inside the child element
         should display the tooltip when a TextField is focused:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:316:7)
      at processImmediate (node:internal/timers:466:21)

  2) <Tooltip />
       focus inside the child element
         should not require disableHoverListener:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:325:7)
      at processImmediate (node:internal/timers:466:21)

  3) <Tooltip />
       focus inside the child element
         should work with the filled TextField:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:335:9)
      at processImmediate (node:internal/timers:466:21)

  4) <Tooltip />
       focus inside the child element
         should work with the outlined TextField:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:335:9)
      at processImmediate (node:internal/timers:466:21)

  5) <Tooltip />
       focus inside the child element
         should work with a multiline TextField:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:345:7)
      at processImmediate (node:internal/timers:466:21)

  6) <Tooltip />
       focus inside the child element
         should work with a select TextField:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:354:7)
      at processImmediate (node:internal/timers:466:21)

  7) <Tooltip />
       focus inside the child element
         should work with a native select TextField:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:369:7)
      at processImmediate (node:internal/timers:466:21)

  8) <Tooltip />
       focus inside the child element
         should work with an Input:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at strictEqual (packages/material-ui/src/Tooltip/Tooltip.test.js:309:14)
      at Context.assertFocusBehavior (packages/material-ui/src/Tooltip/Tooltip.test.js:384:7)

~~~

**Solver note**

~~~
The 11 failing tests are the reported bug, and the three must-stay-the-same cases already pass. For the fix I'll keep the focus-moved-away check but accept focus anywhere inside the child, using dom-helpers since IE 11 lacks contains on SVG elements.


~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "      // We need to make sure the focus hasn't moved since the event was triggered.\n      if (this.childrenRef === document.activeElement) {",
 "new": "      // We need to make sure the focus hasn't moved since the event was triggered.\n      // The focused element can be a descendant of the child, e.g. the input of a TextField.\n      if (this.childrenRef && contains(this.childrenRef, document.activeElement)) {"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tooltip/Tooltip.js",
 "old": "import classNames from 'classnames';\n",
 "new": "import classNames from 'classnames';\nimport contains from 'dom-helpers/query/contains';\n"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed && grep -n dom-helpers packages/material-ui/package.json; NODE_ENV=test npx mocha --exit --require /tmp/pre/noperf.js packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | tail -40; NODE_ENV=test npx mocha --exit --require /tmp/pre/noperf.js 'packages/material-ui/src/{TextField,FormControl,InputBase,Select}/*.test.js' 2>&1 | tail -30; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tooltip/Tooltip.test.js 2>&1 | grep -E \"passing|failing\"; npx eslint packages/material-ui/src/Tooltip; git status --short",
 "timeout_s": 240
}
~~~

**Result 14**

~~~
exit code 0, 26.0s
49:    "dom-helpers": "^3.2.1",
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  40 passing (1s)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  151 passing (2s)

  20 passing (281ms)
  20 failing
 M package.json
 M packages/material-ui/src/Tooltip/Tooltip.js
 M packages/material-ui/src/Tooltip/Tooltip.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Tooltips now show when you focus a `TextField`, including the exact example from the issue. All 40 Tooltip tests pass, as do the 151 `TextField`, `FormControl`, `InputBase` and `Select` tests, but only with a workaround for this container's Node version (below).

**Cause:** since #12929 (the fix for unwanted opening, #12853), `Tooltip` only opened on focus if its child's root element was itself the focused element. A `TextField` focuses an `<input>` inside its root, so that check never passed.

**Fix:** in `packages/material-ui/src/Tooltip/Tooltip.js`, the tooltip now opens if focus is on the child or anything inside it. If focus has already moved elsewhere, it still stays closed, so the earlier fix keeps working. It uses the `contains` helper from `dom-helpers`, already a dependency, because IE 11 lacks `contains` on SVG elements. No props changed, so the `.d.ts` files are untouched and I didn't run a type-check.

**Tests:** I added 14 cases to `Tooltip.test.js`; 11 failed before the fix.
- **Now opens on focus:** all three `TextField` variants, multiline, select, native select and `autoFocus`, plus `Input`, `FormControl` and a plain wrapper element.
- **Unchanged:** `onFocus`/`onBlur` handlers still run, `disableFocusListener` is respected, and the tooltip stays closed when focus moves outside.

**Running the tests here:** in this container, every test in `Tooltip.test.js` that uses `mount` fails when you run that file alone, including the ones that were already there. The error is `performance.mark is not a function`, a clash between this Node version and the project's old fake timers. I got the passing results by hiding the global `performance` object with a small script outside the repo; without it, the file shows 20 passing and 20 failing.
~~~

Session completed.
