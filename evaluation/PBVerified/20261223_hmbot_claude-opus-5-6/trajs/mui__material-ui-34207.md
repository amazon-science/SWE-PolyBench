# mui__material-ui-34207

Local evaluation result: resolved.

Submitted patch SHA-256: `13317e8e7ab214505a11e87565fa8e72e7cd6ff17209198e7f25b46c4a40d556`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd packages/mui-material/src/FormControlLabel && ls && cat FormControlLabel.js FormControlLabel.d.ts formControlLabelClasses.ts && cat FormControlLabel.test.js; git log --oneline | head -3; git status --short | head
~~~

#### 2. bash

~~~
cat packages/mui-material/src/FormLabel/FormLabel.js packages/mui-material/src/FormLabel/FormLabel.test.js; cat docs/pages/material-ui/api/form-control-label.json docs/translations/api-docs/form-control-label/form-control-label.json; grep -rln "FormControlLabel" --include=* packages docs/data docs/pages test --exclude-dir=node_modules --exclude-dir=build | head -80; grep -n '"docs:api\|"proptypes\|"test:unit\|"typescript\|"docs:typescript' package.json
~~~

**Result 1**

~~~
exit code 0, 2.4s
FormControlLabel.d.ts
FormControlLabel.js
FormControlLabel.test.js
formControlLabelClasses.ts
index.d.ts
index.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@mui/utils';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import { useFormControl } from '../FormControl';
import Typography from '../Typography';
import capitalize from '../utils/capitalize';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import formControlLabelClasses, {
  getFormControlLabelUtilityClasses,
} from './formControlLabelClasses';
import formControlState from '../FormControl/formControlState';

const useUtilityClasses = (ownerState) => {
  const { classes, disabled, labelPlacement, error } = ownerState;
  const slots = {
    root: [
      'root',
      disabled && 'disabled',
      `labelPlacement${capitalize(labelPlacement)}`,
      error && 'error',
    ],
    label: ['label', disabled && 'disabled'],
  };

  return composeClasses(slots, getFormControlLabelUtilityClasses, classes);
};

export const FormControlLabelRoot = styled('label', {
  name: 'MuiFormControlLabel',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      { [`& .${formControlLabelClasses.label}`]: styles.label },
      styles.root,
      styles[`labelPlacement${capitalize(ownerState.labelPlacement)}`],
    ];
  },
})(({ theme, ownerState }) => ({
  display: 'inline-flex',
  alignItems: 'center',
  cursor: 'pointer',
  // For correct alignment with the text.
  verticalAlign: 'middle',
  WebkitTapHighlightColor: 'transparent',
  marginLeft: -11,
  marginRight: 16, // used for row presentation of radio/checkbox
  [`&.${formControlLabelClasses.disabled}`]: {
    cursor: 'default',
  },
  ...(ownerState.labelPlacement === 'start' && {
    flexDirection: 'row-reverse',
    marginLeft: 16, // used for row presentation of radio/checkbox
    marginRight: -11,
  }),
  ...(ownerState.labelPlacement === 'top' && {
    flexDirection: 'column-reverse',
    marginLeft: 16,
  }),
  ...(ownerState.labelPlacement === 'bottom' && {
    flexDirection: 'column',
    marginLeft: 16,
  }),
  [`& .${formControlLabelClasses.label}`]: {
    [`&.${formControlLabelClasses.disabled}`]: {
      color: (theme.vars || theme).palette.text.disabled,
    },
  },
}));

/**
 * Drop-in replacement of the `Radio`, `Switch` and `Checkbox` component.
 * Use this component if you want to display an extra label.
 */
const FormControlLabel = React.forwardRef(function FormControlLabel(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiFormControlLabel' });
  const {
    checked,
    className,
    componentsProps = {},
    control,
    disabled: disabledProp,
    disableTypography,
    inputRef,
    label: labelProp,
    labelPlacement = 'end',
    name,
    onChange,
    slotProps = {},
    value,
    ...other
  } = props;

  const muiFormControl = useFormControl();

  let disabled = disabledProp;
  if (typeof disabled === 'undefined' && typeof control.props.disabled !== 'undefined') {
    disabled = control.props.disabled;
  }
  if (typeof disabled === 'undefined' && muiFormControl) {
    disabled = muiFormControl.disabled;
  }

  const controlProps = {
    disabled,
  };

  ['checked', 'name', 'onChange', 'value', 'inputRef'].forEach((key) => {
    if (typeof control.props[key] === 'undefined' && typeof props[key] !== 'undefined') {
      controlProps[key] = props[key];
    }
  });

  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['error'],
  });

  const ownerState = {
    ...props,
    disabled,
    labelPlacement,
    error: fcs.error,
  };

  const classes = useUtilityClasses(ownerState);

  const typographySlotProps = slotProps.typography ?? componentsProps.typography;

  let label = labelProp;
  if (label != null && label.type !== Typography && !disableTypography) {
    label = (
      <Typography
        component="span"
        {...typographySlotProps}
        className={clsx(classes.label, typographySlotProps?.className)}
      >
        {label}
      </Typography>
    );
  }

  return (
    <FormControlLabelRoot
      className={clsx(classes.root, className)}
      ownerState={ownerState}
      ref={ref}
      {...other}
    >
      {React.cloneElement(control, controlProps)}
      {label}
    </FormControlLabelRoot>
  );
});

FormControlLabel.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * If `true`, the component appears selected.
   */
  checked: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The props used for each slot inside.
   * @default {}
   */
  componentsProps: PropTypes.shape({
    typography: PropTypes.object,
  }),
  /**
   * A control element. For instance, it can be a `Radio`, a `Switch` or a `Checkbox`.
   */
  control: PropTypes.element.isRequired,
  /**
   * If `true`, the control is disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label is rendered as it is passed without an additional typography node.
   */
  disableTypography: PropTypes.bool,
  /**
   * Pass a ref to the `input` element.
   */
  inputRef: refType,
  /**
   * A text or an element to be used in an enclosing label element.
   */
  label: PropTypes.node,
  /**
   * The position of the label.
   * @default 'end'
   */
  labelPlacement: PropTypes.oneOf(['bottom', 'end', 'start', 'top']),
  /**
   * @ignore
   */
  name: PropTypes.string,
  /**
   * Callback fired when the state is changed.
   *

...[4307 characters omitted]...
ing;
  /** State class applied to the root element if `error={true}`. */
  error: string;
}

export type FormControlLabelClassKey = keyof FormControlLabelClasses;

export function getFormControlLabelUtilityClasses(slot: string): string {
  return generateUtilityClass('MuiFormControlLabel', slot);
}

const formControlLabelClasses: FormControlLabelClasses = generateUtilityClasses(
  'MuiFormControlLabel',
  [
    'root',
    'labelPlacementStart',
    'labelPlacementTop',
    'labelPlacementBottom',
    'disabled',
    'label',
    'error',
  ],
);

export default formControlLabelClasses;
import * as React from 'react';
import { expect } from 'chai';
import { createRenderer, describeConformance } from 'test/utils';
import FormControlLabel, {
  formControlLabelClasses as classes,
} from '@mui/material/FormControlLabel';
import Checkbox from '@mui/material/Checkbox';
import FormControl from '@mui/material/FormControl';
import Typography from '@mui/material/Typography';

describe('<FormControlLabel />', () => {
  const { render } = createRenderer();

  describeConformance(<FormControlLabel label="Pizza" control={<Checkbox />} />, () => ({
    classes,
    inheritComponent: 'label',
    render,
    muiName: 'MuiFormControlLabel',
    testVariantProps: { disabled: true },
    testLegacyComponentsProp: true,
    refInstanceof: window.HTMLLabelElement,
    slots: {
      typography: { expectedClassName: classes.label },
    },
    skip: [
      'componentProp',
      'componentsProp',
      'slotsProp',
      'slotPropsCallback', // not supported yet
    ],
  }));

  describe('prop: label', () => {
    it('should render the label text inside an additional element', () => {
      const { container, getByText } = render(<FormControlLabel label="Pizza" control={<div />} />);
      const root = container.firstChild;

      expect(root).to.have.property('nodeName', 'LABEL');
      expect(root).to.have.class(classes.root);
      expect(getByText(/Pizza/)).not.to.have.class(classes.root);
      expect(getByText(/Pizza/)).to.have.class(classes.label);
    });

    it('should render numeric labels', () => {
      const { getByText } = render(<FormControlLabel label={5} control={<div />} />);

      expect(getByText(/5/)).not.to.equal(null);
    });

    it('should render node labels', () => {
      const { getByText } = render(<FormControlLabel label={<p>Pizza</p>} control={<div />} />);

      expect(getByText(/Pizza/)).not.to.equal(null);
      expect(getByText(/Pizza/).tagName).to.equal('P');
    });

    it('should render fragment labels', () => {
      const { getByText } = render(
        <FormControlLabel
          label={
            <React.Fragment>
              <strong>Delicious</strong>
              <p>Pizza</p>
            </React.Fragment>
          }
          control={<div />}
        />,
      );

      expect(getByText(/Pizza/)).not.to.equal(null);
      expect(getByText(/Pizza/).tagName).to.equal('P');
    });

    it('should render with nullish labels', () => {
      const { getByTestId } = render(
        <React.Fragment>
          <FormControlLabel
            data-testid="undefined-form-label"
            control={<div data-testid="undefined-control" />}
          />
          <FormControlLabel
            data-testid="null-form-label"
            label={null}
            control={<div data-testid="null-control" />}
          />
        </React.Fragment>,
      );

      expect(getByTestId('undefined-form-label')).not.to.equal(null);
      expect(getByTestId('undefined-control')).not.to.equal(null);

      expect(getByTestId('null-form-label')).not.to.equal(null);
      expect(getByTestId('null-control')).not.to.equal(null);
    });
  });

  describe('prop: disabled', () => {
    it('should disable everything 1', () => {
      const { container, getByTestId, getByText } = render(
        <FormControlLabel label="Pizza" disabled control={<div data-testid="control" />} />,
      );
      const root = container.firstChild;
      const control = getByTestId('control');
      const label = getByText(/Pizza/);

      expect(root).to.have.class(classes.disabled);
      expect(control).to.have.attribute('disabled');
      expect(label).to.have.class(classes.disabled);
    });

    it('should disable everything 2', () => {
      const { container, getByTestId, getByText } = render(
        <FormControlLabel
          label="Pizza"
          disabled
          control={<div data-testid="control" disabled />}
        />,
      );
      const root = container.firstChild;
      const control = getByTestId('control');
      const label = getByText(/Pizza/);

      expect(root).to.have.class(classes.disabled);
      expect(control).to.have.attribute('disabled');
      expect(label).to.have.class(classes.disabled);
    });
  });

  describe('prop: labelPlacement', () => {
    it('should have the `start` class', () => {
      const { container } = render(
        <FormControlLabel label="Pizza" labelPlacement="start" control={<div />} />,
      );

      expect(container.firstChild).to.have.class(classes.labelPlacementStart);
    });

    it('should have the `top` class', () => {
      const { container } = render(
        <FormControlLabel label="Pizza" labelPlacement="top" control={<div />} />,
      );

      expect(container.firstChild).to.have.class(classes.labelPlacementTop);
    });

    it('should have the `bottom` class', () => {
      const { container } = render(
        <FormControlLabel label="Pizza" labelPlacement="bottom" control={<div />} />,
      );

      expect(container.firstChild).to.have.class(classes.labelPlacementBottom);
    });
  });

  describe('prop: disableTypography', () => {
    it('should not add a typography component', () => {
      const { getByTestId } = render(
        <FormControlLabel
          label={<div name="test">Pizza</div>}
          disableTypography
          data-testid="FormControlLabel"
          control={<div />}
        />,
      );

      expect(getByTestId('FormControlLabel').children[1]).to.have.attribute('name', 'test');
    });

    it('should auto disable when passed a Typography component', () => {
      const { getByTestId } = render(
        <FormControlLabel
          label={<Typography name="test">Pizza</Typography>}
          data-testid="FormControlLabel"
          control={<div />}
        />,
      );

      expect(getByTestId('FormControlLabel').children[1]).to.have.attribute('name', 'test');
    });
  });

  describe('componentsProps: typography', () => {
    it('should spread its contents to the typography element', () => {
      const { getByTestId } = render(
        <FormControlLabel
          label="Pizza"
          componentsProps={{
            typography: {
              'data-testid': 'labelTypography',
              name: 'test',
            },
          }}
          control={<div />}
        />,
      );

      expect(getByTestId('labelTypography')).to.have.attribute('name', 'test');
    });
  });

  describe('with FormControl', () => {
    describe('error', () => {
      it('should have the error class', () => {
        const { getByTestId } = render(
          <FormControl error>
            <FormControlLabel data-testid="FormControlLabel" control={<div />} label="Pizza" />
          </FormControl>,
        );

        expect(getByTestId('FormControlLabel')).to.have.class(classes.error);
      });
    });
    describe('enabled', () => {
      it('should not have the disabled class', () => {
        const { getByTestId } = render(
          <FormControl>
            <FormControlLabel data-testid="FormControlLabel" control={<div />} label="Pizza" />
          </FormControl>,
        );

        expect(getByTestId('FormControlLabel')).not.to.have.class(classes.disabled);
      });

      it('should be overridden by props', () => {
        const { getByTestId } = render(
          <FormControl>
            <FormControlLabel
              data-testid="FormControlLabel"
              control={<div />}
              disabled
              label="Pizza"
            />
          </FormControl>,
        );

        expect(getByTestId('FormControlLabel')).to.have.class(classes.disabled);
      });
    });

    describe('disabled', () => {
      it('should have the disabled class', () => {
        const { getByTestId } = render(
          <FormControl disabled>
            <FormControlLabel data-testid="FormControlLabel" control={<div />} label="Pizza" />
          </FormControl>,
        );

        expect(getByTestId('FormControlLabel')).to.have.class(classes.disabled);
      });

      it('should be overridden by props', () => {
        const { getByTestId } = render(
          <FormControl disabled>
            <FormControlLabel
              data-testid="FormControlLabel"
              control={<div />}
              disabled={false}
              label="Pizza"
            />
          </FormControl>,
        );

        expect(getByTestId('FormControlLabel')).not.to.have.class(classes.disabled);
      });
    });
  });

  it('should not inject extra props', () => {
    function Control(props) {
      return <div data-testid="control" name="Dave" {...props} />;
    }
    const { getByTestId } = render(<FormControlLabel label="Pizza" control={<Control />} />);

    expect(getByTestId('control')).to.have.attribute('name', 'Dave');
  });

  it('should forward some props', () => {
    const { getByTestId } = render(
      <FormControlLabel value="test" label="Pizza" control={<div data-testid="control" />} />,
    );

    expect(getByTestId('control')).to.have.attribute('value', 'test');
  });
});
1a4263a50a  [docs][base] Move styles to the bottom of demos code for `BadgeUnstyled` (#36723)
c6b330bf88 [docs][base] Move styles to the bottom of demos code for `ModalUnstyled` (#36580)
0a4fe40804 [docs][base] Move styles to the bottom of demos code for `Tabs` (#36577)
 M ../../../../package.json
 M ../../../../yarn.lock
?? ../../../../custom-reporter.js

~~~

**Result 2**

~~~
exit code 0, 0.6s
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import formControlState from '../FormControl/formControlState';
import useFormControl from '../FormControl/useFormControl';
import capitalize from '../utils/capitalize';
import useThemeProps from '../styles/useThemeProps';
import styled from '../styles/styled';
import formLabelClasses, { getFormLabelUtilityClasses } from './formLabelClasses';

const useUtilityClasses = (ownerState) => {
  const { classes, color, focused, disabled, error, filled, required } = ownerState;
  const slots = {
    root: [
      'root',
      `color${capitalize(color)}`,
      disabled && 'disabled',
      error && 'error',
      filled && 'filled',
      focused && 'focused',
      required && 'required',
    ],
    asterisk: ['asterisk', error && 'error'],
  };

  return composeClasses(slots, getFormLabelUtilityClasses, classes);
};

export const FormLabelRoot = styled('label', {
  name: 'MuiFormLabel',
  slot: 'Root',
  overridesResolver: ({ ownerState }, styles) => {
    return {
      ...styles.root,
      ...(ownerState.color === 'secondary' && styles.colorSecondary),
      ...(ownerState.filled && styles.filled),
    };
  },
})(({ theme, ownerState }) => ({
  color: (theme.vars || theme).palette.text.secondary,
  ...theme.typography.body1,
  lineHeight: '1.4375em',
  padding: 0,
  position: 'relative',
  [`&.${formLabelClasses.focused}`]: {
    color: (theme.vars || theme).palette[ownerState.color].main,
  },
  [`&.${formLabelClasses.disabled}`]: {
    color: (theme.vars || theme).palette.text.disabled,
  },
  [`&.${formLabelClasses.error}`]: {
    color: (theme.vars || theme).palette.error.main,
  },
}));

const AsteriskComponent = styled('span', {
  name: 'MuiFormLabel',
  slot: 'Asterisk',
  overridesResolver: (props, styles) => styles.asterisk,
})(({ theme }) => ({
  [`&.${formLabelClasses.error}`]: {
    color: (theme.vars || theme).palette.error.main,
  },
}));

const FormLabel = React.forwardRef(function FormLabel(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiFormLabel' });
  const {
    children,
    className,
    color,
    component = 'label',
    disabled,
    error,
    filled,
    focused,
    required,
    ...other
  } = props;

  const muiFormControl = useFormControl();
  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['color', 'required', 'focused', 'disabled', 'error', 'filled'],
  });

  const ownerState = {
    ...props,
    color: fcs.color || 'primary',
    component,
    disabled: fcs.disabled,
    error: fcs.error,
    filled: fcs.filled,
    focused: fcs.focused,
    required: fcs.required,
  };

  const classes = useUtilityClasses(ownerState);

  return (
    <FormLabelRoot
      as={component}
      ownerState={ownerState}
      className={clsx(classes.root, className)}
      ref={ref}
      {...other}
    >
      {children}
      {fcs.required && (
        <AsteriskComponent ownerState={ownerState} aria-hidden className={classes.asterisk}>
          &thinsp;{'*'}
        </AsteriskComponent>
      )}
    </FormLabelRoot>
  );
});

FormLabel.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The color of the component.
   * It supports both default and custom theme colors, which can be added as shown in the
   * [palette customization guide](https://mui.com/material-ui/customization/palette/#adding-new-colors).
   */
  color: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['error', 'info', 'primary', 'secondary', 'success', 'warning']),
    PropTypes.string,
  ]),
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * If `true`, the label should be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the label is displayed in an error state.
   */
  error: PropTypes.bool,
  /**
   * If `true`, the label should use filled classes key.
   */
  filled: PropTypes.bool,
  /**
   * If `true`, the input of this label is focused (used by `FormGroup` components).
   */
  focused: PropTypes.bool,
  /**
   * If `true`, the label will indicate that the `input` is required.
   */
  required: PropTypes.bool,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default FormLabel;
import * as React from 'react';
import PropTypes from 'prop-types';
import { expect } from 'chai';
import { describeConformance, act, createRenderer } from 'test/utils';
import FormLabel, { formLabelClasses as classes } from '@mui/material/FormLabel';
import FormControl, { useFormControl } from '@mui/material/FormControl';
import { hexToRgb } from '@mui/material/styles';
import defaultTheme from '../styles/defaultTheme';

describe('<FormLabel />', () => {
  const { render } = createRenderer();

  describeConformance(<FormLabel />, () => ({
    classes,
    inheritComponent: 'label',
    render,
    refInstanceof: window.HTMLLabelElement,
    testComponentPropWith: 'div',
    muiName: 'MuiFormLabel',
    testVariantProps: { color: 'secondary' },
    skip: ['componentsProp'],
  })
...[6291 characters omitted]...
art'<br>&#124;&nbsp;'top'"
      },
      "default": "'end'"
    },
    "onChange": { "type": { "name": "func" } },
    "slotProps": {
      "type": { "name": "shape", "description": "{ typography?: object }" },
      "default": "{}"
    },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    },
    "value": { "type": { "name": "any" } }
  },
  "name": "FormControlLabel",
  "styles": {
    "classes": [
      "root",
      "labelPlacementStart",
      "labelPlacementTop",
      "labelPlacementBottom",
      "disabled",
      "label",
      "error"
    ],
    "globalClasses": { "disabled": "Mui-disabled", "error": "Mui-error" },
    "name": "MuiFormControlLabel"
  },
  "spread": true,
  "themeDefaultProps": true,
  "muiName": "MuiFormControlLabel",
  "forwardsRefTo": "HTMLLabelElement",
  "filename": "/packages/mui-material/src/FormControlLabel/FormControlLabel.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/material-ui/react-checkbox/\">Checkbox</a></li>\n<li><a href=\"/material-ui/react-radio-button/\">Radio Group</a></li>\n<li><a href=\"/material-ui/react-switch/\">Switch</a></li></ul>",
  "cssComponent": false
}
{
  "componentDescription": "Drop-in replacement of the `Radio`, `Switch` and `Checkbox` component.\nUse this component if you want to display an extra label.",
  "propDescriptions": {
    "checked": "If <code>true</code>, the component appears selected.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "componentsProps": "The props used for each slot inside.",
    "control": "A control element. For instance, it can be a <code>Radio</code>, a <code>Switch</code> or a <code>Checkbox</code>.",
    "disabled": "If <code>true</code>, the control is disabled.",
    "disableTypography": "If <code>true</code>, the label is rendered as it is passed without an additional typography node.",
    "inputRef": "Pass a ref to the <code>input</code> element.",
    "label": "A text or an element to be used in an enclosing label element.",
    "labelPlacement": "The position of the label.",
    "onChange": "Callback fired when the state is changed.<br><br><strong>Signature:</strong><br><code>function(event: React.SyntheticEvent) =&gt; void</code><br><em>event:</em> The event source of the callback. You can pull out the new checked state by accessing <code>event.target.checked</code> (boolean).",
    "slotProps": "The props used for each slot inside.",
    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/getting-started/the-sx-prop/\">`sx` page</a> for more details.",
    "value": "The value of the component."
  },
  "classDescriptions": {
    "root": { "description": "Styles applied to the root element." },
    "labelPlacementStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>labelPlacement=\"start\"</code>"
    },
    "labelPlacementTop": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>labelPlacement=\"top\"</code>"
    },
    "labelPlacementBottom": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>labelPlacement=\"bottom\"</code>"
    },
    "disabled": {
      "description": "State class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>disabled={true}</code>"
    },
    "label": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the label's Typography component"
    },
    "error": {
      "description": "State class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>error={true}</code>"
    }
  }
}
packages/mui-codemod/src/v1.0.0/import-path.js
packages/mui-codemod/src/v1.0.0/import-path.test/expected.js
packages/mui-codemod/src/v1.0.0/import-path.test/actual.js
packages/mui-codemod/src/v4.0.0/optimal-imports.test/expected.js
packages/mui-codemod/src/v4.0.0/optimal-imports.test/actual.js
packages/mui-codemod/src/v4.0.0/top-level-imports.test/expected.js
packages/mui-codemod/src/v4.0.0/top-level-imports.test/actual.js
packages/mui-codemod/src/v5.0.0/top-level-imports.test/expected.js
packages/mui-codemod/src/v5.0.0/top-level-imports.test/actual.js
packages/mui-material/src/index.d.ts
packages/mui-material/src/index.js
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts
packages/mui-material/src/FormControlLabel/index.d.ts
packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts
packages/mui-material/src/FormControlLabel/FormControlLabel.test.js
packages/mui-material/src/FormControlLabel/index.js
packages/mui-material/src/FormControlLabel/FormControlLabel.js
packages/mui-material/src/styles/props.d.ts
packages/mui-material/src/styles/overrides.d.ts
packages/mui-material/src/styles/createTheme.spec.ts
packages/mui-material/src/styles/components.d.ts
packages/mui-material/test/typescript/components.spec.tsx
docs/data/material/getting-started/templates/sign-in/SignIn.js
docs/data/material/getting-started/templates/sign-in/SignIn.tsx
docs/data/material/getting-started/templates/sign-up/SignUp.js
docs/data/material/getting-started/templates/sign-up/SignUp.tsx
docs/data/material/getting-started/templates/sign-in-side/SignInSide.js
docs/data/material/getting-started/templates/sign-in-side/SignInSide.tsx
docs/data/material/getting-started/templates/checkout/AddressForm.tsx
docs/data/material/getting-started/templates/checkout/AddressForm.js
docs/data/material/getting-started/templates/checkout/PaymentForm.js
docs/data/material/getting-started/templates/checkout/PaymentForm.tsx
docs/data/material/migration/migration-v4/v5-component-changes-pt.md
docs/data/material/migration/migration-v4/v5-component-changes.md
docs/data/material/migration/migration-v4/v5-component-changes-zh.md
docs/data/material/guides/right-to-left/RtlOptOutStylis.tsx.preview
docs/data/material/guides/right-to-left/RtlOptOutStylis.tsx
docs/data/material/guides/right-to-left/RtlOptOutStylis.js
docs/data/material/components/radio-buttons/RowRadioButtonsGroup.tsx
docs/data/material/components/radio-buttons/ErrorRadios.js
docs/data/material/components/radio-buttons/ControlledRadioButtonsGroup.js
docs/data/material/components/radio-buttons/RadioButtonsGroup.tsx.preview
docs/data/material/components/radio-buttons/ControlledRadioButtonsGroup.tsx.preview
docs/data/material/components/radio-buttons/RadioButtonsGroup.tsx
docs/data/material/components/radio-buttons/UseRadioGroup.js
docs/data/material/components/radio-buttons/UseRadioGroup.tsx.preview
docs/data/material/components/radio-buttons/CustomizedRadios.tsx
docs/data/material/components/radio-buttons/CustomizedRadios.js
docs/data/material/components/radio-buttons/ErrorRadios.tsx
docs/data/material/components/radio-buttons/UseRadioGroup.tsx
docs/data/material/components/radio-buttons/FormControlLabelPlacement.js
docs/data/material/components/radio-buttons/radio-buttons.md
docs/data/material/components/radio-buttons/radio-buttons-zh.md
docs/data/material/components/radio-buttons/radio-buttons-pt.md
docs/data/material/components/radio-buttons/FormControlLabelPlacement.tsx
docs/data/material/components/radio-buttons/RowRadioButtonsGroup.js
docs/data/material/components/radio-buttons/RadioButtonsGroup.js
docs/data/material/components/radio-buttons/ControlledRadioButtonsGroup.tsx
docs/data/material/components/badges/BadgeVisibility.tsx
docs/data/material/components/badges/BadgeAlignment.js
docs/data/material/components/badges/BadgeVisibility.js
docs/data/material/components/dialogs/MaxWidthDialog.js
docs/data/material/components/dialogs/ConfirmationDialog.js
docs/data/material/components/dialogs/MaxWidthDialog.tsx
docs/data/material/components/dialogs/ConfirmationDialog.tsx
docs/data/material/components/material-icons/SearchIcons.js
docs/data/material/components/buttons/LoadingButtonsTransition.js
docs/data/material/components/buttons/LoadingButtonsTransition.tsx
docs/data/material/components/chips/ChipsPlayground.js
docs/data/material/components/popper/ScrollPlayground.js
docs/data/material/components/stack/InteractiveStack.js
docs/data/material/components/stack/InteractiveStack.tsx
docs/data/material/components/checkboxes/checkboxes-zh.md
docs/data/material/components/checkboxes/CheckboxLabels.tsx.preview
docs/data/material/components/checkboxes/CheckboxLabels.js
docs/data/material/components/checkboxes/checkboxes-pt.md
docs/data/material/components/checkboxes/FormControlLabelPosition.tsx
docs/data/material/components/checkboxes/IndeterminateCheckbox.tsx
docs/data/material/components/checkboxes/CheckboxesGroup.js
docs/data/material/components/checkboxes/CheckboxLabels.tsx
6:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
16:    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
17:    "docs:api:build": "ts-node ./packages/api-docs-builder/buildApi.ts",
30:    "docs:typescript": "yarn docs:typescript:formatted --watch",
31:    "docs:typescript:check": "yarn workspace docs typescript",
32:    "docs:typescript:formatted": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/formattedTSDemos",
67:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
69:    "typescript": "lerna run --no-bail --parallel typescript",
70:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
204:    "typescript": "^4.9.5",

~~~

#### 3. bash

~~~
cd packages/mui-material/src/FormControlLabel; cat FormControlLabel.d.ts; head -30 formControlLabelClasses.ts; sed -n 225,280p FormControlLabel.js; cat ../FormLabel/formLabelClasses.ts; cat ../FormControl/formControlState.js; cat ../internal/SwitchBase.d.ts | grep -n -B4 required
~~~

**Result 3**

~~~
exit code 0, 0.3s
import * as React from 'react';
import { SxProps } from '@mui/system';
import { Theme, InternalStandardProps as StandardProps } from '..';
import { TypographyProps } from '../Typography';
import { FormControlLabelClasses } from './formControlLabelClasses';

export interface FormControlLabelProps
  extends StandardProps<React.LabelHTMLAttributes<HTMLLabelElement>, 'children' | 'onChange'> {
  /**
   * If `true`, the component appears selected.
   */
  checked?: boolean;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<FormControlLabelClasses>;
  /**
   * The props used for each slot inside.
   * @default {}
   */
  componentsProps?: {
    /**
     * Props applied to the Typography wrapper of the passed label.
     * This is unused if disableTypography is true.
     * @default {}
     */
    typography?: TypographyProps;
  };
  /**
   * A control element. For instance, it can be a `Radio`, a `Switch` or a `Checkbox`.
   */
  control: React.ReactElement<any, any>;
  /**
   * If `true`, the control is disabled.
   */
  disabled?: boolean;
  /**
   * If `true`, the label is rendered as it is passed without an additional typography node.
   */
  disableTypography?: boolean;
  /**
   * Pass a ref to the `input` element.
   */
  inputRef?: React.Ref<any>;
  /**
   * A text or an element to be used in an enclosing label element.
   */
  label: React.ReactNode;
  /**
   * The position of the label.
   * @default 'end'
   */
  labelPlacement?: 'end' | 'start' | 'top' | 'bottom';
  name?: string;
  /**
   * Callback fired when the state is changed.
   *
   * @param {React.SyntheticEvent} event The event source of the callback.
   * You can pull out the new checked state by accessing `event.target.checked` (boolean).
   */
  onChange?: (event: React.SyntheticEvent, checked: boolean) => void;
  /**
   * The props used for each slot inside.
   * @default {}
   */
  slotProps?: {
    /**
     * Props applied to the Typography wrapper of the passed label.
     * This is unused if disableTypography is true.
     * @default {}
     */
    typography?: TypographyProps;
  };
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
  /**
   * The value of the component.
   */
  value?: unknown;
}

/**
 * Drop-in replacement of the `Radio`, `Switch` and `Checkbox` component.
 * Use this component if you want to display an extra label.
 *
 * Demos:
 *
 * - [Checkbox](https://mui.com/material-ui/react-checkbox/)
 * - [Radio Group](https://mui.com/material-ui/react-radio-button/)
 * - [Switch](https://mui.com/material-ui/react-switch/)
 *
 * API:
 *
 * - [FormControlLabel API](https://mui.com/material-ui/api/form-control-label/)
 */
export default function FormControlLabel(props: FormControlLabelProps): JSX.Element;
import { unstable_generateUtilityClasses as generateUtilityClasses } from '@mui/utils';
import generateUtilityClass from '../generateUtilityClass';

export interface FormControlLabelClasses {
  /** Styles applied to the root element. */
  root: string;
  /** Styles applied to the root element if `labelPlacement="start"`. */
  labelPlacementStart: string;
  /** Styles applied to the root element if `labelPlacement="top"`. */
  labelPlacementTop: string;
  /** Styles applied to the root element if `labelPlacement="bottom"`. */
  labelPlacementBottom: string;
  /** State class applied to the root element if `disabled={true}`. */
  disabled: string;
  /** Styles applied to the label's Typography component. */
  label: string;
  /** State class applied to the root element if `error={true}`. */
  error: string;
}

export type FormControlLabelClassKey = keyof FormControlLabelClasses;

export function getFormControlLabelUtilityClasses(slot: string): string {
  return generateUtilityClass('MuiFormControlLabel', slot);
}

const formControlLabelClasses: FormControlLabelClasses = generateUtilityClasses(
  'MuiFormControlLabel',
  [
    'root',
  slotProps: PropTypes.shape({
    typography: PropTypes.object,
  }),
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
  /**
   * The value of the component.
   */
  value: PropTypes.any,
};

export default FormControlLabel;
import { unstable_generateUtilityClasses as generateUtilityClasses } from '@mui/utils';
import generateUtilityClass from '../generateUtilityClass';

export interface FormLabelClasses {
  /** Styles applied to the root element. */
  root: string;
  /** Styles applied to the root element if the color is secondary. */
  colorSecondary: string;
  /** State class applied to the root element if `focused={true}`. */
  focused: string;
  /** State class applied to the root element if `disabled={true}`. */
  disabled: string;
  /** State class applied to the root element if `error={true}`. */
  error: string;
  /** State class applied to the root element if `filled={true}`. */
  filled: string;
  /** State class applied to the root element if `required={true}`. */
  required: string;
  /** Styles applied to the asterisk element. */
  asterisk: string;
}

export type FormLabelClassKey = keyof FormLabelClasses;

export function getFormLabelUtilityClasses(slot: string): string {
  return generateUtilityClass('MuiFormLabel', slot);
}

const formLabelClasses: FormLabelClasses = generateUtilityClasses('MuiFormLabel', [
  'root',
  'colorSecondary',
  'focused',
  'disabled',
  'error',
  'filled',
  'required',
  'asterisk',
]);

export default formLabelClasses;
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
67-   */
68-  onChange?: (event: React.ChangeEvent<HTMLInputElement>, checked: boolean) => void;
69-  readOnly?: boolean;
70-  /**
71:   * If `true`, the `input` element is required.
72-   * @default false
73-   */
74:  required?: boolean;

~~~

#### 4. bash

~~~
grep -n -i "required\|asterisk" -A12 packages/mui-material/src/FormLabel/FormLabel.test.js | head -120; grep -n '"required"\|"asterisk"' -B3 -A4 docs/pages/material-ui/api/form-label.json docs/translations/api-docs/form-label/form-label.json; cat docs/pages/material-ui/api/form-control-label.json | head -45; cat docs/translations/api-docs/form-control-label/form-control-label-pt.json | tail -c 900; ls docs/translations/api-docs/form-control-label
~~~

**Result 4**

~~~
exit code 0, 0.3s
24:  describe('prop: required', () => {
25:    it('should visually show an asterisk but not include it in the a11y tree', () => {
26:      const { container } = render(<FormLabel required>name</FormLabel>);
27-
28-      expect(container.querySelector('label')).to.have.text('name\u2009*');
29:      expect(container.querySelectorAll(`.${classes.asterisk}`)).to.have.lengthOf(1);
30:      expect(container.querySelectorAll(`.${classes.asterisk}`)[0]).toBeAriaHidden();
31-    });
32-
33:    it('should not show an asterisk by default', () => {
34-      const { container } = render(<FormLabel>name</FormLabel>);
35-
36-      expect(container.querySelector('label')).to.have.text('name');
37:      expect(container.querySelectorAll(`.${classes.asterisk}`)).to.have.lengthOf(0);
38-    });
39-  });
40-
41-  describe('prop: error', () => {
42-    it('should have an error class', () => {
43:      const { container } = render(<FormLabel required error />);
44-
45:      expect(container.querySelectorAll(`.${classes.asterisk}`)).to.have.lengthOf(1);
46:      expect(container.querySelector(`.${classes.asterisk}`)).to.have.class(classes.error);
47:      expect(container.querySelectorAll(`.${classes.asterisk}`)[0]).toBeAriaHidden();
48-      expect(container.firstChild).to.have.class(classes.error);
49-    });
50-  });
51-
52-  describe('with FormControl', () => {
53-    describe('error', () => {
54-      function Wrapper(props) {
55-        return <FormControl error {...props} />;
56-      }
57-
58-      it(`should have the error class`, () => {
59-        const { container } = render(<FormLabel />, {
--
133:    describe('required', () => {
134:      it('should show an asterisk', () => {
135-        const { container } = render(
136:          <FormControl required>
137-            <FormLabel>name</FormLabel>
138-          </FormControl>,
139-        );
140-
141-        expect(container).to.have.text('name\u2009*');
142-      });
143-
144-      it('should be overridden by props', () => {
145:        const { container, setProps } = render(<FormLabel required={false}>name</FormLabel>, {
146:          wrapper: (props) => <FormControl required {...props} />,
147-        });
148-
149-        expect(container).to.have.text('name');
150-
151:        setProps({ required: true });
152-        expect(container).to.have.text('name\u2009*');
153-      });
154-    });
155-  });
156-
157-  describe('prop: color', () => {
158-    it('should have color secondary class', () => {
159-      const { container } = render(<FormLabel color="secondary" />);
160-      expect(container.firstChild).to.have.class(classes.colorSecondary);
161-    });
162-
163-    it('should have the focused class and style', () => {
docs/pages/material-ui/api/form-label.json-13-    "error": { "type": { "name": "bool" } },
docs/pages/material-ui/api/form-label.json-14-    "filled": { "type": { "name": "bool" } },
docs/pages/material-ui/api/form-label.json-15-    "focused": { "type": { "name": "bool" } },
docs/pages/material-ui/api/form-label.json:16:    "required": { "type": { "name": "bool" } },
docs/pages/material-ui/api/form-label.json-17-    "sx": {
docs/pages/material-ui/api/form-label.json-18-      "type": {
docs/pages/material-ui/api/form-label.json-19-        "name": "union",
docs/pages/material-ui/api/form-label.json-20-        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
--
docs/pages/material-ui/api/form-label.json-30-      "disabled",
docs/pages/material-ui/api/form-label.json-31-      "error",
docs/pages/material-ui/api/form-label.json-32-      "filled",
docs/pages/material-ui/api/form-label.json:33:      "required",
docs/pages/material-ui/api/form-label.json:34:      "asterisk"
docs/pages/material-ui/api/form-label.json-35-    ],
docs/pages/material-ui/api/form-label.json-36-    "globalClasses": {
docs/pages/material-ui/api/form-label.json-37-      "focused": "Mui-focused",
docs/pages/material-ui/api/form-label.json-38-      "disabled": "Mui-disabled",
docs/pages/material-ui/api/form-label.json-39-      "error": "Mui-error",
docs/pages/material-ui/api/form-label.json:40:      "required": "Mui-required"
docs/pages/material-ui/api/form-label.json-41-    },
docs/pages/material-ui/api/form-label.json-42-    "name": "MuiFormLabel"
docs/pages/material-ui/api/form-label.json-43-  },
docs/pages/material-ui/api/form-label.json-44-  "spread": true,
--
docs/translations/api-docs/form-label/form-label.json-9-    "error": "If <code>true</code>, the label is displayed in an error state.",
docs/translations/api-docs/form-label/form-label.json-10-    "filled": "If <code>true</code>, the label should use filled classes key.",
docs/translations/api-docs/form-label/form-label.json-11-    "focused": "If <code>true</code>, the input of this label is focused (used by <code>FormGroup</code> components).",
docs/translations/api-docs/form-label/form-label.json:12:    "required": "If <code>true</code>, the label will indicate that the <code>input</code> is required.",
docs/translations/api-docs/form-label/form-label.json-13-    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/getting-started/the-sx-prop/\">`sx` page</a> for more details."
docs/translations/api-docs/form-label/form-label.json-14-  },
docs/translations/api-docs/form-label/form-label.json-15-  "classDescriptions": {
docs/translations/api-docs/form-label/form-label.json-16-    "root": { "description": "Styles applied to the root element." },
--
docs/translations/api-docs/form-label/form-label.json-39-      "nodeName": "the root element",
docs/translations/api-docs/form-label/form-label.json-40-      "conditions": "<code>filled={true}</code>"
docs/translations/api-docs/form-label/form-label.json-41-    },
docs/translations/api-docs/form-label/form-label.json:42:    "required": {
docs/translations/api-docs/form-label/form-label.json-43-      "description": "State class applied to {{nodeName}} if {{conditions}}.",
docs/translations/api-docs/form-label/form-label.json-44-      "nodeName": "the root element",
docs/translations/api-docs/form-label/form-label.json-45-      "conditions": "<code>required={true}</code>"
docs/translations/api-docs/form-label/form-label.json-46-    },
docs/translations/api-docs/form-label/form-label.json:47:    "asterisk": {
docs/translations/api-docs/form-label/form-label.json-48-      "description": "Styles applied to {{nodeName}}.",
docs/translations/api-docs/form-label/form-label.json-49-      "nodeName": "the asterisk element"
docs/translations/api-docs/form-label/form-label.json-50-    }
docs/translations/api-docs/form-label/form-label.json-51-  }
{
  "props": {
    "control": { "type": { "name": "element" }, "required": true },
    "checked": { "type": { "name": "bool" } },
    "classes": { "type": { "name": "object" } },
    "componentsProps": {
      "type": { "name": "shape", "description": "{ typography?: object }" },
      "default": "{}"
    },
    "disabled": { "type": { "name": "bool" } },
    "disableTypography": { "type": { "name": "bool" } },
    "inputRef": { "type": { "name": "custom", "description": "ref" } },
    "label": { "type": { "name": "node" } },
    "labelPlacement": {
      "type": {
        "name": "enum",
        "description": "'bottom'<br>&#124;&nbsp;'end'<br>&#124;&nbsp;'start'<br>&#124;&nbsp;'top'"
      },
      "default": "'end'"
    },
    "onChange": { "type": { "name": "func" } },
    "slotProps": {
      "type": { "name": "shape", "description": "{ typography?: object }" },
      "default": "{}"
    },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    },
    "value": { "type": { "name": "any" } }
  },
  "name": "FormControlLabel",
  "styles": {
    "classes": [
      "root",
      "labelPlacementStart",
      "labelPlacementTop",
      "labelPlacementBottom",
      "disabled",
      "label",
      "error"
    ],
    "globalClasses": { "disabled": "Mui-disabled", "error": "Mui-error" },
ption": "Estilos aplicados para {{nodeName}} se {{conditions}}.",
      "nodeName": "o elemento raiz",
      "conditions": "<code>labelPlacement=\"top\"</code>"
    },
    "labelPlacementBottom": {
      "description": "Estilos aplicados para {{nodeName}} se {{conditions}}.",
      "nodeName": "o elemento raiz",
      "conditions": "<code>labelPlacement=\"bottom\"</code>"
    },
    "disabled": {
      "description": "Pseudo-class aplicada a {{nodeName}} se {{conditions}}.",
      "nodeName": "o elemento raiz",
      "conditions": "<code>disabled={true}</code>"
    },
    "label": {
      "description": "Estilos aplicados a {{nodeName}}.",
      "nodeName": "the label's Typography component"
    },
    "error": {
      "description": "State class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>error={true}</code>"
    }
  }
}
form-control-label-pt.json
form-control-label-zh.json
form-control-label.json

~~~

#### 5. bash

~~~
cat docs/data/material/components/checkboxes/CheckboxLabels.{js,tsx,tsx.preview} docs/data/material/components/checkboxes/CheckboxesGroup.tsx; sed -n 1,75p docs/data/material/components/checkboxes/checkboxes.md; grep -rn "<FormControl[^L].*required\|<FormControl required" docs/data/material | head; grep -n "required" packages/mui-material/src/internal/SwitchBase.js packages/mui-material/src/{Radio,Switch,Checkbox}/*.js; git log --oneline -5 -- packages/mui-material/src/FormControlLabel; git log -S"'error'" --stat --oneline -2 -- packages/mui-material/src/FormControlLabel/FormControlLabel.js
~~~

**Result 5**

~~~
exit code 0, 0.7s
import * as React from 'react';
import FormGroup from '@mui/material/FormGroup';
import FormControlLabel from '@mui/material/FormControlLabel';
import Checkbox from '@mui/material/Checkbox';

export default function CheckboxLabels() {
  return (
    <FormGroup>
      <FormControlLabel control={<Checkbox defaultChecked />} label="Label" />
      <FormControlLabel disabled control={<Checkbox />} label="Disabled" />
    </FormGroup>
  );
}
import * as React from 'react';
import FormGroup from '@mui/material/FormGroup';
import FormControlLabel from '@mui/material/FormControlLabel';
import Checkbox from '@mui/material/Checkbox';

export default function CheckboxLabels() {
  return (
    <FormGroup>
      <FormControlLabel control={<Checkbox defaultChecked />} label="Label" />
      <FormControlLabel disabled control={<Checkbox />} label="Disabled" />
    </FormGroup>
  );
}
<FormGroup>
  <FormControlLabel control={<Checkbox defaultChecked />} label="Label" />
  <FormControlLabel disabled control={<Checkbox />} label="Disabled" />
</FormGroup>import * as React from 'react';
import Box from '@mui/material/Box';
import FormLabel from '@mui/material/FormLabel';
import FormControl from '@mui/material/FormControl';
import FormGroup from '@mui/material/FormGroup';
import FormControlLabel from '@mui/material/FormControlLabel';
import FormHelperText from '@mui/material/FormHelperText';
import Checkbox from '@mui/material/Checkbox';

export default function CheckboxesGroup() {
  const [state, setState] = React.useState({
    gilad: true,
    jason: false,
    antoine: false,
  });

  const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setState({
      ...state,
      [event.target.name]: event.target.checked,
    });
  };

  const { gilad, jason, antoine } = state;
  const error = [gilad, jason, antoine].filter((v) => v).length !== 2;

  return (
    <Box sx={{ display: 'flex' }}>
      <FormControl sx={{ m: 3 }} component="fieldset" variant="standard">
        <FormLabel component="legend">Assign responsibility</FormLabel>
        <FormGroup>
          <FormControlLabel
            control={
              <Checkbox checked={gilad} onChange={handleChange} name="gilad" />
            }
            label="Gilad Gray"
          />
          <FormControlLabel
            control={
              <Checkbox checked={jason} onChange={handleChange} name="jason" />
            }
            label="Jason Killian"
          />
          <FormControlLabel
            control={
              <Checkbox checked={antoine} onChange={handleChange} name="antoine" />
            }
            label="Antoine Llorca"
          />
        </FormGroup>
        <FormHelperText>Be careful</FormHelperText>
      </FormControl>
      <FormControl
        required
        error={error}
        component="fieldset"
        sx={{ m: 3 }}
        variant="standard"
      >
        <FormLabel component="legend">Pick two</FormLabel>
        <FormGroup>
          <FormControlLabel
            control={
              <Checkbox checked={gilad} onChange={handleChange} name="gilad" />
            }
            label="Gilad Gray"
          />
          <FormControlLabel
            control={
              <Checkbox checked={jason} onChange={handleChange} name="jason" />
            }
            label="Jason Killian"
          />
          <FormControlLabel
            control={
              <Checkbox checked={antoine} onChange={handleChange} name="antoine" />
            }
            label="Antoine Llorca"
          />
        </FormGroup>
        <FormHelperText>You can display an error</FormHelperText>
      </FormControl>
    </Box>
  );
}
---
product: material-ui
title: React Checkbox component
components: Checkbox, FormControl, FormGroup, FormLabel, FormControlLabel
materialDesign: https://m2.material.io/components/selection-controls#checkboxes
githubLabel: 'component: checkbox'
waiAria: https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/
---

# Checkbox

<p class="description">Checkboxes allow the user to select one or more items from a set.</p>

Checkboxes can be used to turn an option on or off.

If you have multiple options appearing in a list,
you can preserve space by using checkboxes instead of on/off switches.
If you have a single option, avoid using a checkbox and use an on/off switch instead.

{{"component": "modules/components/ComponentLinkHeader.js"}}

## Basic checkboxes

{{"demo": "Checkboxes.js"}}

## Label

You can provide a label to the `Checkbox` thanks to the `FormControlLabel` component.

{{"demo": "CheckboxLabels.js"}}

## Size

Use the `size` prop or customize the font size of the svg icons to change the size of the checkboxes.

{{"demo": "SizeCheckboxes.js"}}

## Color

{{"demo": "ColorCheckboxes.js"}}

## Icon

{{"demo": "IconCheckboxes.js"}}

## Controlled

You can control the checkbox with the `checked` and `onChange` props:

{{"demo": "ControlledCheckbox.js"}}

## Indeterminate

A checkbox input can only have two states in a form: checked or unchecked.
It either submits its value or doesn't.
Visually, there are **three** states a checkbox can be in: checked, unchecked, or indeterminate.

{{"demo": "IndeterminateCheckbox.js"}}

:::warning
When indeterminate is set, the value of the `checked` prop only impacts the form submitted values.
It has no accessibility or UX implications.
:::

## FormGroup

`FormGroup` is a helpful wrapper used to group selection control components.

{{"demo": "CheckboxesGroup.js"}}

## Label placement

You can change the placement of the label:

{{"demo": "FormControlLabelPosition.js"}}
docs/data/material/components/selects/SelectOtherProps.tsx:73:      <FormControl required sx={{ m: 1, minWidth: 120 }}>
docs/data/material/components/selects/SelectOtherProps.js:73:      <FormControl required sx={{ m: 1, minWidth: 120 }}>
packages/mui-material/src/internal/SwitchBase.js:70:    required = false,
packages/mui-material/src/internal/SwitchBase.js:167:        required={required}
packages/mui-material/src/internal/SwitchBase.js:265:   * If `true`, the `input` element is required.
packages/mui-material/src/internal/SwitchBase.js:267:  required: PropTypes.bool,
packages/mui-material/src/Radio/Radio.js:207:   * If `true`, the `input` element is required.
packages/mui-material/src/Radio/Radio.js:210:  required: PropTypes.bool,
packages/mui-material/src/Radio/Radio.test.js:22:    it('should have the classes required for SwitchBase', () => {
packages/mui-material/src/Switch/Switch.js:314:   * If `true`, the `input` element is required.
packages/mui-material/src/Switch/Switch.js:317:  required: PropTypes.bool,
packages/mui-material/src/Switch/Switch.test.js:23:    it('should have the classes required for SwitchBase', () => {
packages/mui-material/src/Checkbox/Checkbox.js:212:   * If `true`, the `input` element is required.
packages/mui-material/src/Checkbox/Checkbox.js:215:  required: PropTypes.bool,
packages/mui-material/src/Checkbox/Checkbox.test.js:23:  it('should have the classes required for Checkbox', () => {
6c6a39c5a0 [docs] Fix 100+ typos throughout the Material UI docs (#36194)
0c7a5cb5c0 [test] Scope the tests to just Material UI components (#35219)
acc033cd56 [core] ESLint fixes for tests (#34924)
547b76032b [material-ui] Introduce the slots API (#34873)
c39a2e5ee3 [docs] Update new links to MD2 (#34848)
fce6e59288 [FormControlLabel][FormGroup] add Mui-error class (#30656)
 .../src/FormControlLabel/FormControlLabel.js            | 17 +++++++++++++++--
 1 file changed, 15 insertions(+), 2 deletions(-)

~~~

#### 6. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.test.js",
 "old": "  describe('componentsProps: typography', () => {",
 "new": "  describe('prop: required', () => {\n    it('should visually show an asterisk but not include it in the a11y tree', () => {\n      const { container } = render(<FormControlLabel required label=\"Pizza\" control={<div />} />);\n\n      expect(container.querySelector('label')).to.have.text('Pizza\\u2009*');\n      expect(container.querySelector('label')).to.have.class(classes.required);\n      expect(container.querySelectorAll(`.${classes.asterisk}`)).to.have.lengthOf(1);\n      expect(container.querySelector(`.${classes.asterisk}`)).toBeAriaHidden();\n    });\n\n    it('should not show an asterisk by default', () => {\n      const { container } = render(<FormControlLabel label=\"Pizza\" control={<div />} />);\n\n      expect(container.querySelector('label')).to.have.text('Pizza');\n      expect(container.querySelector('label')).not.to.have.class(classes.required);\n      expect(container.querySelectorAll(`.${classes.asterisk}`)).to.have.lengthOf(0);\n    });\n\n    [\n      ['Checkbox', <Checkbox />],\n      ['Radio', <Radio />],\n      ['Switch', <Switch />],\n    ].forEach(([name, control]) => {\n      it(`should make the input of a ${name} required`, () => {\n        const { container, setProps } = render(\n          <FormControlLabel required label=\"Pizza\" control={control} />,\n        );\n\n        expect(container.querySelector('input')).to.have.property('required', true);\n\n        setProps({ required: undefined });\n        expect(container.querySelector('input')).to.have.property('required', false);\n      });\n    });\n\n    it('should use the required prop of the control', () => {\n      const { container, setProps } = render(\n        <FormControlLabel label=\"Pizza\" control={<Checkbox required />} />,\n      );\n\n      expect(container.querySelector('label')).to.have.text('Pizza\\u2009*');\n      expect(container.querySelector('input')).to.have.property('required', true);\n\n      setProps({ required: false });\n      expect(container.querySelector('label')).to.have.text('Pizza');\n      expect(container.querySelector('input')).to.have.property('required', false);\n    });\n\n    it('should not override the required default of a custom control', () => {\n      function Control(props) {\n        return <Checkbox required {...props} />;\n      }\n      const { container } = render(<FormControlLabel label=\"Pizza\" control={<Control />} />);\n\n      expect(container.querySelector('input')).to.have.property('required', true);\n    });\n\n    it('should keep the label and the asterisk together for every kind of label', () => {\n      const { container, setProps } = render(\n        <FormControlLabel required label={<Typography>Pizza</Typography>} control={<div />} />,\n      );\n      const root = container.querySelector('label');\n\n      expect(root.children).to.have.lengthOf(2);\n      expect(root.children[1]).to.have.text('Pizza\\u2009*');\n\n      setProps({ label: 'Pizza', disableTypography: true });\n      expect(root.children).to.have.lengthOf(2);\n      expect(root.children[1]).to.have.text('Pizza\\u2009*');\n\n      setProps({ disableTypography: false });\n      expect(root.children).to.have.lengthOf(2);\n      expect(root.children[1]).to.have.text('Pizza\\u2009*');\n    });\n\n    it('should show the asterisk in an error state', () => {\n      const { container } = render(\n        <FormControl error>\n          <FormControlLabel required label=\"Pizza\" control={<div />} />\n        </FormControl>,\n      );\n\n      expect(container.querySelector(`.${classes.asterisk}`)).to.have.class(classes.error);\n    });\n  });\n\n  describe('componentsProps: typography', () => {"
}
~~~

**Result 6**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.test.js",
 "old": "        expect(getByTestId('FormControlLabel')).not.to.have.class(classes.disabled);\n      });\n    });\n  });\n\n  it('should not inject",
 "new": "        expect(getByTestId('FormControlLabel')).not.to.have.class(classes.disabled);\n      });\n    });\n\n    describe('required', () => {\n      // A required group is marked once, on its FormLabel.\n      it('should not be inherited', () => {\n        const { getByTestId } = render(\n          <FormControl required>\n            <FormControlLabel data-testid=\"FormControlLabel\" control={<Checkbox />} label=\"Pizza\" />\n          </FormControl>,\n        );\n\n        expect(getByTestId('FormControlLabel')).not.to.have.class(classes.required);\n        expect(getByTestId('FormControlLabel')).to.have.text('Pizza');\n        expect(getByTestId('FormControlLabel').querySelector('input')).to.have.property(\n          'required',\n          false,\n        );\n      });\n\n      it('should be overridden by props', () => {\n        const { getByTestId } = render(\n          <FormControl required>\n            <FormControlLabel\n              data-testid=\"FormControlLabel\"\n              control={<div />}\n              required\n              label=\"Pizza\"\n            />\n          </FormControl>,\n        );\n\n        expect(getByTestId('FormControlLabel')).to.have.class(classes.required);\n        expect(getByTestId('FormControlLabel')).to.have.text('Pizza\\u2009*');\n      });\n    });\n  });\n\n  it('should not inject"
}
~~~

**Result 7**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.test.js",
 "old": "import Typography from '@mui/material/Typography';",
 "new": "import Radio from '@mui/material/Radio';\nimport Switch from '@mui/material/Switch';\nimport Typography from '@mui/material/Typography';"
}
~~~

**Result 8**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/mui-material/src/FormControlLabel/FormControlLabel.test.js 2>&1 | tail -150 | cut -c1-200; grep -n \"FormControlLabel\" -B3 -A8 packages/mui-material/test/typescript/components.spec.tsx | head -60",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 16.1s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ............,,,,,............!.!!!!.!!.......!

  33 passing (948ms)
  5 pending
  8 failing

  1) <FormControlLabel />
       prop: required
         should visually show an asterisk but not include it in the a11y tree:

      AssertionError: expected label.MuiFormControlLabel-root.MuiFormControlLabel-labelPlacementEnd.emotion-client-render-j204z7-MuiFormControlLabel-root[required] to have text 'Pizza *', but the te
      + expected - actual

      -Pizza
      +Pizza *

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:188:56)
      at processImmediate (node:internal/timers:466:21)

  2) <FormControlLabel />
       prop: required
         should make the input of a Checkbox required:

      AssertionError: expected <input …(3)></input> to have property 'required' of true, but got false
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:212:58)
      at processImmediate (node:internal/timers:466:21)

  3) <FormControlLabel />
       prop: required
         should make the input of a Radio required:

      AssertionError: expected <input …(3)></input> to have property 'required' of true, but got false
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:212:58)
      at processImmediate (node:internal/timers:466:21)

  4) <FormControlLabel />
       prop: required
         should make the input of a Switch required:

      AssertionError: expected <input …(2)></input> to have property 'required' of true, but got false
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:212:58)
      at processImmediate (node:internal/timers:466:21)

  5) <FormControlLabel />
       prop: required
         should use the required prop of the control:

      AssertionError: expected label.MuiFormControlLabel-root.MuiFormControlLabel-labelPlacementEnd.emotion-client-render-j204z7-MuiFormControlLabel-root to have text 'Pizza *', but the text was 'Pi
      + expected - actual

      -Pizza
      +Pizza *

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:224:56)
      at processImmediate (node:internal/timers:466:21)

  6) <FormControlLabel />
       prop: required
         should keep the label and the asterisk together for every kind of label:

      AssertionError: expected p.MuiTypography-root.MuiTypography-body1.emotion-client-render-ahj2mt-MuiTypography-root to have text 'Pizza *', but the text was 'Pizza'
      + expected - actual

      -Pizza
      +Pizza *

      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:248:40)
      at processImmediate (node:internal/timers:466:21)

  7) <FormControlLabel />
       prop: required
         should show the asterisk in an error state:
     TypeError: Cannot read properties of null (reading 'classList')
      at Proxy.<anonymous> (node_modules/chai-dom/chai-dom.js:93:10)
      at Proxy.methodWrapper (node_modules/chai/lib/chai/utils/addMethod.js:57:25)
      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:266:76)
      at processImmediate (node:internal/timers:466:21)

  8) <FormControlLabel />
       with FormControl
         required
           should be overridden by props:
     AssertionError: expected label.MuiFormControlLabel-root.MuiFormControlLabel-labelPlacementEnd.emotion-client-render-j204z7-MuiFormControlLabel-root[data-testid="FormControlLabel"][required] to ha
      at Context.<anonymous> (packages/mui-material/src/FormControlLabel/FormControlLabel.test.js:384:62)
      at processImmediate (node:internal/timers:466:21)



29-  AccordionDetails,
30-  AccordionSummary,
31-  Fade,
32:  FormControlLabel,
33-  FormGroup,
34-  Grid,
35-  ImageList,
36-  ImageListItem,
37-  Grow,
38-  IconButton,
39-  Input,
40-  InputAdornment,
--
677-
678-  return (
679-    <FormGroup row>
680:      <FormControlLabel
681-        control={
682-          <Checkbox
683-            checked={state.checkedA}
684-            onChange={handleChange}
685-            name="checkedA"
686-            value="checkedA"
687-          />
688-        }
689-        label="Option A"
690-      />
691:      <FormControlLabel
692-        control={
693-          <Checkbox
694-            checked={state.checkedB}
695-            onChange={handleChange}
696-            name="checkedB"
697-            value="checkedB"
698-          />
699-        }
700-        label="Option B"
701-      />
702:      <FormControlLabel control={<Checkbox value="checkedC" />} label="Option C" />
703:      <FormControlLabel disabled control={<Checkbox value="checkedD" />} label="Disabled" />
704:      <FormControlLabel disabled control={<Checkbox checked value="checkedE" />} label="Disabled" />
705:      <FormControlLabel
706-        disabled
707-        control={<Checkbox checked value="checkedE" indeterminate />}
708-        label="Indeterminate"
709-      />
710:      <FormControlLabel
711-        control={<Checkbox checked onChange={handleChange} name="checkedF" value="checkedF" />}
712-        label="Custom color"
713-      />
714-    </FormGroup>
715-  );
716-}
717-
718-function SwitchTest() {

~~~

#### 10. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "  const { classes, disabled, labelPlacement, error } = ownerState;",
 "new": "  const { classes, disabled, labelPlacement, error, required } = ownerState;"
}
~~~

**Result 10**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "      error && 'error',\n    ],\n    label: ['label', disabled && 'disabled'],\n  };",
 "new": "      error && 'error',\n      required && 'required',\n    ],\n    label: ['label', disabled && 'disabled'],\n    asterisk: ['asterisk', error && 'error'],\n  };"
}
~~~

**Result 11**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "/**\n * Drop-in replacement of",
 "new": "const AsteriskComponent = styled('span', {\n  name: 'MuiFormControlLabel',\n  slot: 'Asterisk',\n  overridesResolver: (props, styles) => styles.asterisk,\n})(({ theme }) => ({\n  [`&.${formControlLabelClasses.error}`]: {\n    color: (theme.vars || theme).palette.error.main,\n  },\n}));\n\n// Keeps the asterisk next to a label that is rendered as passed, whatever its `display`\n// and the `labelPlacement` are.\nconst RequiredLabel = styled('span')({\n  display: 'flex',\n});\n\n/**\n * Drop-in replacement of"
}
~~~

**Result 12**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "    onChange,\n    slotProps = {},",
 "new": "    onChange,\n    required: requiredProp,\n    slotProps = {},"
}
~~~

**Result 13**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "  const controlProps = {\n    disabled,\n  };\n",
 "new": "  // Not inherited from the FormControl: a required group is marked by its FormLabel,\n  // it doesn't make each of its controls required.\n  const required = requiredProp ?? control.props.required;\n\n  const controlProps = {\n    disabled,\n  };\n\n  if (typeof required !== 'undefined') {\n    controlProps.required = required;\n  }\n"
}
~~~

**Result 14**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "    labelPlacement,\n    error: fcs.error,\n  };",
 "new": "    labelPlacement,\n    required,\n    error: fcs.error,\n  };"
}
~~~

**Result 15**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "  let label = labelProp;\n  if (",
 "new": "  const asterisk = required ? (\n    <AsteriskComponent ownerState={ownerState} aria-hidden className={classes.asterisk}>\n      &thinsp;{'*'}\n    </AsteriskComponent>\n  ) : null;\n\n  let label = labelProp;\n  if ("
}
~~~

**Result 16**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "        {label}\n      </Typography>\n    );\n  }",
 "new": "        {label}\n        {asterisk}\n      </Typography>\n    );\n  } else if (required) {\n    label = (\n      <RequiredLabel>\n        <span>{label}</span>\n        {asterisk}\n      </RequiredLabel>\n    );\n  }"
}
~~~

**Result 17**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.js",
 "old": "  onChange: PropTypes.func,\n",
 "new": "  onChange: PropTypes.func,\n  /**\n   * If `true`, the label will indicate that the `input` is required.\n   */\n  required: PropTypes.bool,\n"
}
~~~

**Result 18**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts",
 "old": "  onChange?: (event: React.SyntheticEvent, checked: boolean) => void;\n",
 "new": "  onChange?: (event: React.SyntheticEvent, checked: boolean) => void;\n  /**\n   * If `true`, the label will indicate that the `input` is required.\n   */\n  required?: boolean;\n"
}
~~~

**Result 19**

~~~
Edited packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts",
 "old": "  error: string;\n}",
 "new": "  error: string;\n  /** State class applied to the root element if `required={true}`. */\n  required: string;\n  /** Styles applied to the asterisk element. */\n  asterisk: string;\n}"
}
~~~

**Result 20**

~~~
Edited packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts",
 "old": "    'error',\n",
 "new": "    'error',\n    'required',\n    'asterisk',\n"
}
~~~

**Result 21**

~~~
Edited packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "docs/pages/material-ui/api/form-control-label.json",
 "old": "    \"onChange\": { \"type\": { \"name\": \"func\" } },\n",
 "new": "    \"onChange\": { \"type\": { \"name\": \"func\" } },\n    \"required\": { \"type\": { \"name\": \"bool\" } },\n"
}
~~~

**Result 22**

~~~
Edited docs/pages/material-ui/api/form-control-label.json (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "docs/pages/material-ui/api/form-control-label.json",
 "old": "      \"error\"\n    ],\n    \"globalClasses\": { \"disabled\": \"Mui-disabled\", \"error\": \"Mui-error\" },",
 "new": "      \"error\",\n      \"required\",\n      \"asterisk\"\n    ],\n    \"globalClasses\": {\n      \"disabled\": \"Mui-disabled\",\n      \"error\": \"Mui-error\",\n      \"required\": \"Mui-required\"\n    },"
}
~~~

#### 24. edit

~~~
{
 "path": "docs/translations/api-docs/form-control-label/form-control-label.json",
 "old": "    \"slotProps\": ",
 "new": "    \"required\": \"If <code>true</code>, the label will indicate that the <code>input</code> is required.\",\n    \"slotProps\": "
}
~~~

**Result 23**

~~~
Edited docs/pages/material-ui/api/form-control-label.json (1 replacement(s)).
~~~

**Result 24**

~~~
Edited docs/translations/api-docs/form-control-label/form-control-label.json (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "docs/translations/api-docs/form-control-label/form-control-label.json",
 "old": "      \"conditions\": \"<code>error={true}</code>\"\n    }",
 "new": "      \"conditions\": \"<code>error={true}</code>\"\n    },\n    \"required\": {\n      \"description\": \"State class applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the root element\",\n      \"conditions\": \"<code>required={true}</code>\"\n    },\n    \"asterisk\": {\n      \"description\": \"Styles applied to {{nodeName}}.\",\n      \"nodeName\": \"the asterisk element\"\n    }"
}
~~~

**Result 25**

~~~
Edited docs/translations/api-docs/form-control-label/form-control-label.json (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "docs/data/material/components/checkboxes/CheckboxLabels.js",
 "old": "      <FormControlLabel disabled",
 "new": "      <FormControlLabel required control={<Checkbox />} label=\"Required\" />\n      <FormControlLabel disabled"
}
~~~

**Result 26**

~~~
Edited docs/data/material/components/checkboxes/CheckboxLabels.js (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "docs/data/material/components/checkboxes/CheckboxLabels.tsx",
 "old": "      <FormControlLabel disabled",
 "new": "      <FormControlLabel required control={<Checkbox />} label=\"Required\" />\n      <FormControlLabel disabled"
}
~~~

**Result 27**

~~~
Edited docs/data/material/components/checkboxes/CheckboxLabels.tsx (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "docs/data/material/components/checkboxes/CheckboxLabels.tsx.preview",
 "old": "  <FormControlLabel disabled",
 "new": "  <FormControlLabel required control={<Checkbox />} label=\"Required\" />\n  <FormControlLabel disabled"
}
~~~

**Result 28**

~~~
Edited docs/data/material/components/checkboxes/CheckboxLabels.tsx.preview (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "packages/mui-material/test/typescript/components.spec.tsx",
 "old": "      <FormControlLabel disabled control={<Checkbox value=\"checkedD\" />} label=\"Disabled\" />",
 "new": "      <FormControlLabel required control={<Checkbox />} label=\"Required\" />\n      <FormControlLabel disabled control={<Checkbox value=\"checkedD\" />} label=\"Disabled\" />"
}
~~~

**Result 29**

~~~
Edited packages/mui-material/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "NODE_ENV=test npx mocha 'packages/mui-material/src/{FormControlLabel,FormLabel,Checkbox,Radio,RadioGroup,Switch,FormGroup}/*.test.js' 2>&1 | tail -40 | cut -c1-250\nF=$(git diff --name-only | grep -v 'package.json\\|yarn.lock'); echo $F\nnpx prettier --check $(echo $F | tr ' ' '\\n' | grep -v preview)\nnpx eslint --ext .js,.ts,.tsx $(echo \"$F\" | grep -E '\\.(js|ts|tsx)$')",
 "timeout_s": 600
}
~~~

#### 31. bash

~~~
{
 "command": "cd packages/mui-material && grep '\"typescript\"' package.json; time npx tsc -p tsconfig.json --noEmit 2>&1 | tail -15",
 "timeout_s": 1200
}
~~~

#### 32. bash

~~~
grep -rn "Mui-required\|required" docs/data/material/customization/how-to-customize/how-to-customize.md | head; sed -n 1,200p scripts/generateProptypes.ts | grep -n "argv\|pattern" ; grep -n "argv\|grep" packages/api-docs-builder/buildApi.ts | head
~~~

**Result 30**

~~~
exit code 0, 28.1s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ..........,,,,,.................,,,,,...................
  .................,,,,,........,,,,,..................,,,
  ,,................................................,,,...
  ..

  142 passing (3s)
  28 pending

docs/data/material/components/checkboxes/CheckboxLabels.js docs/data/material/components/checkboxes/CheckboxLabels.tsx docs/data/material/components/checkboxes/CheckboxLabels.tsx.preview docs/pages/material-ui/api/form-control-label.json docs/translations/api-docs/form-control-label/form-control-label.json packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts packages/mui-material/src/FormControlLabel/FormControlLabel.js packages/mui-material/src/FormControlLabel/FormControlLabel.test.js packages/mui-material/src/FormControlLabel/formControlLabelClasses.ts packages/mui-material/test/typescript/components.spec.tsx
Checking formatting...
All matched files use Prettier code style!

~~~

**Result 31**

~~~
exit code 0, 57.8s
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../test/utils/createMount.tsx(88,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(106,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.

real	0m57.628s
user	1m12.617s
sys	0m1.921s

~~~

**Result 32**

~~~
exit code 0, 0.2s
117:| required      | `.Mui-required`     |
186:type CommandOptions = { grep?: string };
188:async function run(argv: yargs.ArgumentsCamelCase<CommandOptions>) {
189:  const grep = argv.grep == null ? null : new RegExp(argv.grep);
220:          if (grep === null) {
223:          return grep.test(component.filename);
228:        if (grep === null) {
231:        return grep.test(hook.filename);
330:  if (grep === null) {
347:      return command.option('grep', {

~~~

**Assistant**

~~~
`FormControlLabel` now supports `required`, so the issue's `<FormControlLabel required label={label} control={<Checkbox />} />` shows the asterisk and makes the input required.

The tests I added pass, as do the existing ones for `FormControlLabel`, `FormLabel`, `FormGroup`, `Checkbox`, `Radio`, `RadioGroup` and `Switch`. ESLint and Prettier are clean. Type-checking `mui-material` reports three errors, all about `react`/`react-dom` types in files I didn't touch (`node_modules` and `test/utils/createMount.tsx`).

**How it behaves**
- **Asterisk:** it matches `FormLabel`: hidden from screen readers, and red in the error state. It stays next to the label text for every `labelPlacement`, for a custom `Typography` label and with `disableTypography`.
- **Input:** `required` is passed on to the control, so it works for `Checkbox`, `Radio` and `Switch`.
- **Set on the control instead:** `control={<Checkbox required />}` now also shows the asterisk, the same way `disabled` already works. Existing code that does this will look different. `required={false}` on the label turns it off.
- **Inside `<FormControl required>`:** the prop is not inherited. The "Pick two" checkbox demo shows why: the group is marked once on its `FormLabel`, and inheriting would make every checkbox in it mandatory.
- **Styling:** there are new `required` and `asterisk` classes, and the asterisk can be styled through the theme.

I updated the types, prop types and API docs to match, and added a "Required" example to the checkbox label demo. I edited the prop types and API JSON by hand in the generators' format, so run `yarn proptypes` and `yarn docs:api` to confirm they produce no diff.
~~~

Session completed.
