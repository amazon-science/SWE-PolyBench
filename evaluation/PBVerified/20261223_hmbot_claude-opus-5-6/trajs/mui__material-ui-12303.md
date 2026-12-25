# mui__material-ui-12303

Local evaluation result: unresolved.

Submitted patch SHA-256: `30d3bef00493d3219d3befba27dce42867d840516beeafa1ecf65c43834d7b3e`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; ls; grep -n '"test\|"typescript\|"docs:api\|"lint' package.json; cd packages/material-ui/src/FormControlLabel; ls; cat *; git log --oneline -- . | head
~~~

#### 2. bash

~~~
cd /testbed; cat pages/api/form-control-label.md; grep -rln "FormControlLabel" --include=* docs packages pages test 2>/dev/null | grep -v node_modules | head -60; cat docs/src/pages/demos/selection-controls/selection-controls.md; ls docs/src/pages/demos/selection-controls; cat pages/demos/selection-controls.js
~~~

**Result 1**

~~~
exit code 0, 1.2s
f432f8a73 [DialogContentText] Inherit TypographyProps in type definition (#12301)
2ce95c00d [docs] Add placeholder for search bar (#12296)
d5bab6c0e [docs] Improve ListItem and BottomNavigationAction docs (#12295)
19bf9cfaa [TextField] Improve onChange type definition (#12294)
ca6919db8 [Card] Align icons with ListItem (#12292)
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
custom-reporter.js
docker-compose.yml
docs
examples
flow
flow-typed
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
yarn.lock
25:    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26:    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27:    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
35:    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
36:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
42:    "test": "yarn lint && yarn flow && yarn typescript && yarn test:unit",
43:    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
44:    "test:watch": "yarn test:unit --watch",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
46:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
47:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
48:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
49:    "typescript": "tsc -p tsconfig.json",
161:    "typescript": "^2.8.0",
FormControlLabel.d.ts
FormControlLabel.js
FormControlLabel.test.js
index.d.ts
index.js
import * as React from 'react';
import { StandardProps } from '..';

export interface FormControlLabelProps
  extends StandardProps<
      React.LabelHTMLAttributes<HTMLLabelElement>,
      FormControlLabelClassKey,
      'onChange'
    > {
  checked?: boolean | string;
  control: React.ReactElement<any>;
  disabled?: boolean;
  inputRef?: React.Ref<any>;
  label: React.ReactNode;
  name?: string;
  onChange?: (event: React.ChangeEvent<{}>, checked: boolean) => void;
  value?: string;
}

export type FormControlLabelClassKey = 'root' | 'disabled' | 'label';

declare const FormControlLabel: React.ComponentType<FormControlLabelProps>;

export default FormControlLabel;
/* eslint-disable jsx-a11y/label-has-for */

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import Typography from '../Typography';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    display: 'inline-flex',
    alignItems: 'center',
    cursor: 'pointer',
    // For correct alignment with the text.
    verticalAlign: 'middle',
    // Remove grey highlight
    WebkitTapHighlightColor: 'transparent',
    marginLeft: -14,
    marginRight: 16, // used for row presentation of radio/checkbox
    '&$disabled': {
      cursor: 'default',
    },
  },
  /* Styles applied to the root element if `disabled={true}`. */
  disabled: {},
  /* Styles applied to the label's Typography component. */
  label: {
    '&$disabled': {
      color: theme.palette.text.disabled,
    },
  },
});

/**
 * Drop in replacement of the `Radio`, `Switch` and `Checkbox` component.
 * Use this component if you want to display an extra label.
 */
function FormControlLabel(props, context) {
  const {
    checked,
    classes,
    className: classNameProp,
    control,
    disabled: disabledProp,
    inputRef,
    label,
    name,
    onChange,
    value,
    ...other
  } = props;
  const { muiFormControl } = context;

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
  ['checked', 'name', 'onChange', 'value', 'inputRef'].forEach(key => {
    if (typeof control.props[key] === 'undefined' && typeof props[key] !== 'undefined') {
      controlProps[key] = props[key];
    }
  });

  return (
    <label
      className={classNames(
        classes.root,
        {
          [classes.disabled]: disabled,
        },
        classNameProp,
      )}
      {...other}
    >
      {React.cloneElement(control, controlProps)}
      <Typography
        component="span"
        className={classNames(classes.label, { [classes.disabled]: disabled })}
      >
        {label}
      </Typography>
    </label>
  );
}

FormControlLabel.propTypes = {
  /**
   * If `true`, the component appears selected.
   */
  checked: PropTypes.oneOfType([PropTypes.bool, PropTypes.string]),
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
   * A control element. For instance, it can be be a `Radio`, a `Switch` or a `Checkbox`.
   */
  control: PropTypes.element,
  /**
   * If `true`, the control will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * Use that property to pass a ref callback to the native input component.
   */
  inputRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  /**
   * The text to be used in an enclosing label element.
   */
  label: PropTypes.node,
  /*
   * @ignore
   */
  name: PropTypes.string,
  /**
   * Callback fired when the state is changed.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.checked`.
   * @param {boolean} checked The `checked` value of the switch
   */
  onChange: PropTypes.func,
  /**
   * The value of the component.
   */
  value: PropTypes.string,
};

FormControlLabel.contextTypes = {
  muiFormControl: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiFormControlLabel' })(FormControlLabel);
import React from 'react';
import { assert } from 'chai';
import { createShallow, createMount, getClasses } from '../test-utils';
import Checkbox from '../Checkbox';
import FormControlLabel from './FormControlLabel';

describe('<FormControlLabel />', () => {
  let shallow;
  let mount;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    mount = createMount();
    classes = getClasses(<FormControlLabel label="Pizza" control={<div />} />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render the label text inside an additional element', () => {
    const wrapper = shallow(<FormControlLabel label="Pizza" control={<div />} />);
    const label = wrapper.childAt(1);
    assert.strictEqual(wrapper.name(), 'label');
    assert.strictEqual(label.childAt(0).text(), 'Pizza', 'should be the label text');
    assert.strictEqual(wrapper.hasClass(classes.root), true, 'should have the "root" class');
  });

  describe('prop: disabled', () => {
    it('should disable everything 1', () => {
      const wrapper = shallow(<FormControlLabel label="Pizza" disabled control={<div />} />);
      const label = wrapper.childAt(1);
      assert.strictEqual(
        wrapper.hasClass(classes.disabled),
        true,
        'should have the disabled class',
      );
      assert.strictEqual(wrapper.hasClass(classes.disabled), true);
      assert.strictEqual(wrapper.find('div').props().disabled, true);
      assert.strictEqual(label.hasClass(classes.disabled), true);
    });

    it('should disable everything 2', () => {
      const wrapper = shallow(<FormControlLabel label="Pizza" control={<div disabled />} />);
      const label = wrapper.childAt(1);
      assert.strictEqual(
        wrapper.hasClass(classes.disabled),
        true,
        'should have the disabled class',
      );
      assert.strictEqual(wrapper.hasClass(classes.disabled), true);
      assert.strictEqual(wrapper.find('div').props().disabled, true);
      assert.strictEqual(label.hasClass(classes.disabled), true);
    });
  });

  it('should mount without issue', () => {
    const wrapper = mount(<FormControlLabel label="Pizza" control={<Checkbox />} />);
    assert.strictEqual(wrapper.type(), FormControlLabel);
  });

  describe('with muiFormControl context', () => {
    let wrapper;
    let muiFormControl;

    function setFormControlContext(muiFormControlContext) {
      muiFormControl = muiFormControlContext;
      wrapper.setContext({ muiFormControl });
    }

    beforeEach(() => {
      wrapper = shallow(<FormControlLabel label="Pizza" control={<div />} />);
    });

    describe('enabled', () => {
      beforeEach(() => {
        setFormControlContext({});
      });

      it('should not have the disabled class', () => {
        assert.strictEqual(wrapper.hasClass(classes.disabled), false);
      });

      it('should be overridden by props', () => {
        assert.strictEqual(wrapper.hasClass(classes.disabled), false);
        wrapper.setProps({ disabled: true });
        assert.strictEqual(wrapper.hasClass(classes.disabled), true);
      });
    });

    describe('disabled', () => {
      beforeEach(() => {
        setFormControlContext({ disabled: true });
      });

      it('should have the disabled class', () => {
        assert.strictEqual(wrapper.hasClass(classes.disabled), true);
      });

      it('should honor props', () => {
        assert.strictEqual(wrapper.hasClass(classes.disabled), true);
        wrapper.setProps({ disabled: false });
        assert.strictEqual(wrapper.hasClass(classes.disabled), false);
      });
    });
  });

  it('should not inject extra properties', () => {
    // eslint-disable-next-line react/prop-types
    const Control = ({ inputRef, ...props }) => <div name="name" {...props} />;
    const wrapper = mount(<FormControlLabel label="Pizza" control={<Control />} />);
    assert.strictEqual(wrapper.find('div').props().name, 'name');
  });

  it('should forward some properties', () => {
    const wrapper = mount(<FormControlLabel value="value" label="Pizza" control={<div />} />);
    assert.strictEqual(wrapper.find('div').props().value, 'value');
  });
});
export { default } from './FormControlLabel';
export * from './FormControlLabel';
export { default } from './FormControlLabel';
a20780840 [docs] Document the CSS API (#12174)
3902d8a10 [FormControlLabel] Add a failing test case and fix it (#12141)
c92d9f293 [core] Remove usage of theme.spacing.unit (#12022)
30edbc8a2 [core] Add React.createRef support (#11757)
303199d39 [docs] Eradicate 'Useful to' (#11353)
f4be18260 [core] Flatten the import path (#11330)

~~~

**Result 2**

~~~
exit code 0, 0.4s
---
filename: /packages/material-ui/src/FormControlLabel/FormControlLabel.js
title: FormControlLabel API
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# FormControlLabel

<p class="description">The API documentation of the FormControlLabel React component.</p>

Drop in replacement of the `Radio`, `Switch` and `Checkbox` component.
Use this component if you want to display an extra label.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">checked</span> | <span class="prop-type">union:&nbsp;bool&nbsp;&#124;<br>&nbsp;string<br> |   | If `true`, the component appears selected. |
| <span class="prop-name">classes</span> | <span class="prop-type">object |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">control</span> | <span class="prop-type">element |   | A control element. For instance, it can be be a `Radio`, a `Switch` or a `Checkbox`. |
| <span class="prop-name">disabled</span> | <span class="prop-type">bool |   | If `true`, the control will be disabled. |
| <span class="prop-name">inputRef</span> | <span class="prop-type">union:&nbsp;func&nbsp;&#124;<br>&nbsp;object<br> |   | Use that property to pass a ref callback to the native input component. |
| <span class="prop-name">label</span> | <span class="prop-type">node |   | The text to be used in an enclosing label element. |
| <span class="prop-name">name</span> | <span class="prop-type">string |   |  |
| <span class="prop-name">onChange</span> | <span class="prop-type">func |   | Callback fired when the state is changed.<br><br>**Signature:**<br>`function(event: object, checked: boolean) => void`<br>*event:* The event source of the callback. You can pull out the new value by accessing `event.target.checked`.<br>*checked:* The `checked` value of the switch |
| <span class="prop-name">value</span> | <span class="prop-type">string |   | The value of the component. |

Any other properties supplied will be spread to the root element (native element).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the root element.
| <span class="prop-name">disabled</span> | Styles applied to the root element if `disabled={true}`.
| <span class="prop-name">label</span> | Styles applied to the label's Typography component.

Have a look at [overriding with classes](/customization/overrides#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/FormControlLabel/FormControlLabel.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiFormControlLabel`.

## Demos

- [Selection Controls](/demos/selection-controls)

docs/src/pages/utils/popper/ScrollPlayground.js
docs/src/pages/utils/popover/AnchorPlayground.js
docs/src/pages/demos/dialogs/ConfirmationDialog.js
docs/src/pages/demos/lists/InteractiveList.js
docs/src/pages/demos/app-bar/MenuAppBar.js
docs/src/pages/demos/selection-controls/SwitchLabels.js
docs/src/pages/demos/selection-controls/SwitchesGroup.js
docs/src/pages/demos/selection-controls/CheckboxLabels.js
docs/src/pages/demos/selection-controls/CheckboxesGroup.js
docs/src/pages/demos/selection-controls/CustomizedSwitches.js
docs/src/pages/demos/selection-controls/selection-controls.md
docs/src/pages/demos/selection-controls/RadioButtonsGroup.js
docs/src/pages/layout/grid/SpacingGrid.js
docs/src/pages/layout/grid/InteractiveGrid.js
docs/src/pages/customization/default-theme/DefaultTheme.js
docs/src/pages/customization/overrides/DynamicThemeNesting.js
docs/src/pages/customization/overrides/DynamicClassName.js
docs/src/pages/customization/overrides/DynamicInlineStyle.js
docs/src/pages/customization/overrides/DynamicCSSVariables.js
packages/material-ui-codemod/src/v1.0.0/import-path.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/expected.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/actual.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts
packages/material-ui/src/FormControlLabel/index.d.ts
packages/material-ui/src/FormControlLabel/FormControlLabel.test.js
packages/material-ui/src/FormControlLabel/index.js
packages/material-ui/src/FormControlLabel/FormControlLabel.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/test/typescript/components.spec.tsx
pages/api/form-control-label.md
test/regressions/tests/RadioGroup/RadioGroupWithLabelRequired.js
test/regressions/tests/RadioGroup/RadioGroupWithLabel.js
test/regressions/tests/RadioGroup/RadioGroupWithLabelError.js
test/regressions/tests/RadioGroup/SimpleRadioGroup.js
---
title: Checkbox, Radio, Switch React component
components: FormControl, FormGroup, FormLabel, FormControlLabel, RadioGroup, Checkbox, Radio, Switch
---

# Selection Controls

<p class="description">Selection controls allow the user to select options.</p>

[Selection controls](https://material.io/design/components/selection-controls.html) allow users to complete tasks that involve making choices such as selecting options, or switching settings on or off. Selection controls are found on screens that ask users to make decisions or declare preferences such as settings or dialogs.

Three types of selection controls are covered in this section:

- **[Checkboxes](#checkboxes)** allow the selection of multiple options from a set.
- **[Radio Buttons](#radio-buttons)** allow the selection of a single option from a set.
- **[Switches](#switches)** allow a selection to be turned on or off.

## Checkboxes

[Checkboxes](https://material.io/design/components/selection-controls.html#checkboxes)
allow the user to select one or more items from a set.
Checkboxes can be used to turn an option on or off.

If you have multiple options appearing in a list,
you can preserve space by using checkboxes instead of on/off switches.
If you have a single option, avoid using a checkbox and use an on/off switch instead.

{{"demo": "pages/demos/selection-controls/Checkboxes.js"}}

`Checkbox` can also be used with a label description thanks to the `FormControlLabel` component.

{{"demo": "pages/demos/selection-controls/CheckboxLabels.js"}}

## Checkboxes with FormGroup

`FormGroup` is a helpful wrapper used to group selection controls components that provides an easier API.

{{"demo": "pages/demos/selection-controls/CheckboxesGroup.js"}}

## Radio Buttons

[Radio buttons](https://material.io/design/components/selection-controls.html#radio-buttons)
allow the user to select one option from a set.
Use radio buttons when the user needs to see all available options.
If available options can be collapsed, consider using a dropdown menu because it uses less space.

Radio buttons should have the most commonly used option selected by default.

`RadioGroup` is a helpful wrapper used to group `Radio` components that provides an easier API, and proper keyboard accessibility to the group.

{{"demo": "pages/demos/selection-controls/RadioButtonsGroup.js"}}

### Standalone Radio Buttons

`Radio` can also be used standalone, without the wrapper.

{{"demo": "pages/demos/selection-controls/RadioButtons.js"}}

## Switches

[Switches](https://material.io/design/components/selection-controls.html#switches)
toggle the state of a single setting on or off.
They are the preferred way to adjust settings on mobile.

The option that the switch controls, as well as the state it’s in,
should be made clear from the corresponding inline label.

{{"demo": "pages/demos/selection-controls/Switches.js"}}

### Switches with FormControlLabel
`Switch` can also be used with a label description thanks to the `FormControlLabel` component.

{{"demo": "pages/demos/selection-controls/SwitchLabels.js"}}

### Switches with FormGroup

`FormGroup` is a helpful wrapper used to group selection controls components that provides an easier API.
However, we encourage you to use a [Checkbox](#checkboxes) instead.

{{"demo": "pages/demos/selection-controls/SwitchesGroup.js"}}

### Customized Switches

If you have been reading the [overrides documentation page](/customization/overrides)
but you are not confident jumping in, here's an example of how you can change the color of a Switch, and an iOS style Switch.

{{"demo": "pages/demos/selection-controls/CustomizedSwitches.js"}}
CheckboxLabels.js
Checkboxes.js
CheckboxesGroup.js
CustomizedSwitches.js
RadioButtons.js
RadioButtonsGroup.js
SwitchLabels.js
Switches.js
SwitchesGroup.js
selection-controls.md
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';
import markdown from 'docs/src/pages/demos/selection-controls/selection-controls.md';

function Page() {
  return (
    <MarkdownDocs
      markdown={markdown}
      demos={{
        'pages/demos/selection-controls/Checkboxes.js': {
          js: require('docs/src/pages/demos/selection-controls/Checkboxes').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/Checkboxes'), 'utf8')
`,
        },
        'pages/demos/selection-controls/CheckboxLabels.js': {
          js: require('docs/src/pages/demos/selection-controls/CheckboxLabels').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/CheckboxLabels'), 'utf8')
`,
        },
        'pages/demos/selection-controls/CheckboxesGroup.js': {
          js: require('docs/src/pages/demos/selection-controls/CheckboxesGroup').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/CheckboxesGroup'), 'utf8')
`,
        },
        'pages/demos/selection-controls/RadioButtonsGroup.js': {
          js: require('docs/src/pages/demos/selection-controls/RadioButtonsGroup').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require
    .resolve('docs/src/pages/demos/selection-controls/RadioButtonsGroup'), 'utf8')
`,
        },
        'pages/demos/selection-controls/RadioButtons.js': {
          js: require('docs/src/pages/demos/selection-controls/RadioButtons').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/RadioButtons'), 'utf8')
`,
        },
        'pages/demos/selection-controls/Switches.js': {
          js: require('docs/src/pages/demos/selection-controls/Switches').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/Switches'), 'utf8')
`,
        },
        'pages/demos/selection-controls/SwitchLabels.js': {
          js: require('docs/src/pages/demos/selection-controls/SwitchLabels').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/SwitchLabels'), 'utf8')
`,
        },
        'pages/demos/selection-controls/SwitchesGroup.js': {
          js: require('docs/src/pages/demos/selection-controls/SwitchesGroup').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/selection-controls/SwitchesGroup'), 'utf8')
`,
        },
        'pages/demos/selection-controls/CustomizedSwitches.js': {
          js: require('docs/src/pages/demos/selection-controls/CustomizedSwitches').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve(
    'docs/src/pages/demos/selection-controls/CustomizedSwitches'
  ), 'utf8')
`,
        },
      }}
    />
  );
}

export default withRoot(Page);

~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -S"labelPlacement" | head; grep -rn "labelPlacement\|Placement" packages/*/src --include=*.js --include=*.ts | grep -v node_modules | head -20; cat docs/src/pages/demos/selection-controls/RadioButtonsGroup.js; grep -rn "capitalize(" packages/material-ui/src --include=*.js | grep -v test | head -40
~~~

**Result 3**

~~~
exit code 0, 3.6s
packages/material-ui/src/Popper/Popper.d.ts:6:export type PopperPlacementType =
packages/material-ui/src/Popper/Popper.d.ts:25:      placement: PopperPlacementType;
packages/material-ui/src/Popper/Popper.d.ts:34:  placement?: PopperPlacementType;
packages/material-ui/src/Popper/Popper.js:8:function flipPlacement(theme, placement) {
packages/material-ui/src/Popper/Popper.js:107:      placement: flipPlacement(theme, placement),
packages/material-ui/src/Popper/Popper.js:171:      placement: placement || flipPlacement(theme, placementProps),
packages/material-ui/src/Tooltip/Tooltip.js:35:  tooltipPlacementLeft: {
packages/material-ui/src/Tooltip/Tooltip.js:43:  tooltipPlacementRight: {
packages/material-ui/src/Tooltip/Tooltip.js:51:  tooltipPlacementTop: {
packages/material-ui/src/Tooltip/Tooltip.js:59:  tooltipPlacementBottom: {
packages/material-ui/src/Tooltip/Tooltip.js:350:                  classes[`tooltipPlacement${capitalize(placementInner.split('-')[0])}`],
packages/material-ui/src/Tooltip/Tooltip.d.ts:43:  | 'tooltipPlacementLeft'
packages/material-ui/src/Tooltip/Tooltip.d.ts:44:  | 'tooltipPlacementRight'
packages/material-ui/src/Tooltip/Tooltip.d.ts:45:  | 'tooltipPlacementTop'
packages/material-ui/src/Tooltip/Tooltip.d.ts:46:  | 'tooltipPlacementBottom';
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Radio from '@material-ui/core/Radio';
import RadioGroup from '@material-ui/core/RadioGroup';
import FormHelperText from '@material-ui/core/FormHelperText';
import FormControlLabel from '@material-ui/core/FormControlLabel';
import FormControl from '@material-ui/core/FormControl';
import FormLabel from '@material-ui/core/FormLabel';

const styles = theme => ({
  root: {
    display: 'flex',
  },
  formControl: {
    margin: theme.spacing.unit * 3,
  },
  group: {
    margin: `${theme.spacing.unit}px 0`,
  },
});

class RadioButtonsGroup extends React.Component {
  state = {
    value: 'female',
  };

  handleChange = event => {
    this.setState({ value: event.target.value });
  };

  render() {
    const { classes } = this.props;

    return (
      <div className={classes.root}>
        <FormControl component="fieldset" required className={classes.formControl}>
          <FormLabel component="legend">Gender</FormLabel>
          <RadioGroup
            aria-label="Gender"
            name="gender1"
            className={classes.group}
            value={this.state.value}
            onChange={this.handleChange}
          >
            <FormControlLabel value="female" control={<Radio />} label="Female" />
            <FormControlLabel value="male" control={<Radio />} label="Male" />
            <FormControlLabel value="other" control={<Radio />} label="Other" />
            <FormControlLabel
              value="disabled"
              disabled
              control={<Radio />}
              label="(Disabled option)"
            />
          </RadioGroup>
        </FormControl>
        <FormControl component="fieldset" required error className={classes.formControl}>
          <FormLabel component="legend">Gender</FormLabel>
          <RadioGroup
            aria-label="gender"
            name="gender2"
            className={classes.group}
            value={this.state.value}
            onChange={this.handleChange}
          >
            <FormControlLabel value="female" control={<Radio color="primary" />} label="Female" />
            <FormControlLabel value="male" control={<Radio color="primary" />} label="Male" />
            <FormControlLabel value="other" control={<Radio color="primary" />} label="Other" />
            <FormControlLabel
              value="disabled"
              disabled
              control={<Radio />}
              label="(Disabled option)"
            />
          </RadioGroup>
          <FormHelperText>You can display an error</FormHelperText>
        </FormControl>
      </div>
    );
  }
}

RadioButtonsGroup.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(RadioButtonsGroup);
packages/material-ui/src/utils/helpers.js:5:export function capitalize(string) {
packages/material-ui/src/utils/helpers.js:7:    throw new Error('Material-UI: capitalize(string) expects a string argument.');
packages/material-ui/src/Button/Button.js:231:      [classes[`size${capitalize(size)}`]]: size !== 'medium',
packages/material-ui/src/Icon/Icon.js:53:          [classes[`color${capitalize(color)}`]]: color !== 'inherit',
packages/material-ui/src/Icon/Icon.js:54:          [classes[`fontSize${capitalize(fontSize)}`]]: fontSize !== 'default',
packages/material-ui/src/Switch/Switch.js:107:          root: classNames(classes.switchBase, classes[`color${capitalize(color)}`]),
packages/material-ui/src/FormControl/FormControl.js:138:            [classes[`margin${capitalize(margin)}`]]: margin !== 'none',
packages/material-ui/src/Radio/Radio.js:48:        root: classNames(classes.root, classes[`color${capitalize(color)}`]),
packages/material-ui/src/ListSubheader/ListSubheader.js:47:          [classes[`color${capitalize(color)}`]]: color !== 'default',
packages/material-ui/src/SwipeableDrawer/SwipeArea.js:43:      className={classNames(classes.root, classes[`discoveryAnchor${capitalize(anchor)}`])}
packages/material-ui/src/TableSortLabel/TableSortLabel.js:70:        className={classNames(classes.icon, classes[`iconDirection${capitalize(direction)}`])}
packages/material-ui/src/TableCell/TableCell.js:103:      [classes[`padding${capitalize(padding)}`]]: padding !== 'default',
packages/material-ui/src/Hidden/HiddenCss.js:14:    acc[`only${capitalize(key)}`] = {
packages/material-ui/src/Hidden/HiddenCss.js:80:      classNames.push(classes[`only${capitalize(breakpoint)}`]);
packages/material-ui/src/MobileStepper/MobileStepper.js:77:    classes[`position${capitalize(position)}`],
packages/material-ui/src/Checkbox/Checkbox.js:47:        root: classNames(classes.root, classes[`color${capitalize(color)}`]),
packages/material-ui/src/AppBar/AppBar.js:72:    classes[`position${capitalize(position)}`],
packages/material-ui/src/AppBar/AppBar.js:74:      [classes[`color${capitalize(color)}`]]: color !== 'inherit',
packages/material-ui/src/Badge/Badge.js:67:    [classes[`color${capitalize(color)}`]]: color !== 'default',
packages/material-ui/src/Typography/Typography.js:106:      [classes[`color${capitalize(color)}`]]: color !== 'default',
packages/material-ui/src/Typography/Typography.js:110:      [classes[`align${capitalize(align)}`]]: align !== 'inherit',
packages/material-ui/src/Snackbar/Snackbar.js:243:            classes[`anchorOrigin${capitalize(vertical)}${capitalize(horizontal)}`],
packages/material-ui/src/Drawer/Drawer.js:135:        className={classNames(classes.paper, classes[`paperAnchor${capitalize(anchor)}`], {
packages/material-ui/src/Drawer/Drawer.js:136:          [classes[`paperAnchorDocked${capitalize(anchor)}`]]: variant !== 'temporary',
packages/material-ui/src/Tooltip/Tooltip.js:350:                  classes[`tooltipPlacement${capitalize(placementInner.split('-')[0])}`],
packages/material-ui/src/SvgIcon/SvgIcon.js:65:      [classes[`color${capitalize(color)}`]]: color !== 'inherit',
packages/material-ui/src/IconButton/IconButton.js:88:          [classes[`color${capitalize(color)}`]]: color !== 'default',
packages/material-ui/src/CircularProgress/CircularProgress.js:122:          [classes[`color${capitalize(color)}`]]: color !== 'inherit',
packages/material-ui/src/Tabs/TabIndicator.js:35:      className={classNames(classes.root, classes[`color${capitalize(color)}`], className)}
packages/material-ui/src/Dialog/Dialog.js:122:      className={classNames(classes.root, classes[`scroll${capitalize(scroll)}`], className)}
packages/material-ui/src/Dialog/Dialog.js:150:          className={classNames(classes.paper, classes[`paperScroll${capitalize(scroll)}`], {
packages/material-ui/src/Dialog/Dialog.js:151:            [classes[`paperWidth${maxWidth ? capitalize(maxWidth) : ''}`]]: maxWidth,
packages/material-ui/src/Tab/Tab.js:186:      classes[`textColor${capitalize(textColor)}`],

~~~

**Assistant**

~~~
The control always comes first here, so I'll add a `labelPlacement` prop (`'start' | 'end'`, default `'end'`), following the class naming other components use. Tests come first.
~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "  it('should mount without issue', () => {",
 "new": "  describe('prop: labelPlacement', () => {\n    it('should have the `labelPlacementStart` class when `start`', () => {\n      const wrapper = shallow(\n        <FormControlLabel label=\"Pizza\" labelPlacement=\"start\" control={<div />} />,\n      );\n      assert.strictEqual(typeof classes.labelPlacementStart, 'string');\n      assert.strictEqual(wrapper.hasClass(classes.root), true);\n      assert.strictEqual(wrapper.hasClass(classes.labelPlacementStart), true);\n      assert.strictEqual(wrapper.props().labelPlacement, undefined, 'should not reach the DOM');\n    });\n\n    it('should not have the `labelPlacementStart` class by default nor when `end`', () => {\n      const wrapper = shallow(<FormControlLabel label=\"Pizza\" control={<div />} />);\n      assert.strictEqual(wrapper.props().className, classes.root);\n      wrapper.setProps({ labelPlacement: 'end' });\n      assert.strictEqual(wrapper.props().className, classes.root);\n      assert.strictEqual(wrapper.props().labelPlacement, undefined, 'should not reach the DOM');\n    });\n\n    [Switch, Checkbox, Radio].forEach(Control => {\n      it(`should place the label before a ${Control.Naked.name}`, () => {\n        const wrapper = mount(\n          <FormControlLabel label=\"Pizza\" labelPlacement=\"start\" control={<Control />} />,\n        );\n        const root = wrapper.find('label');\n        assert.strictEqual(root.hasClass(classes.labelPlacementStart), true);\n        assert.strictEqual(\n          window.getComputedStyle(root.getDOMNode()).getPropertyValue('flex-direction'),\n          'row-reverse',\n        );\n      });\n    });\n  });\n\n  it('should mount without issue', () => {"
}
~~~

**Result 4**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "import Checkbox from '../Checkbox';\n",
 "new": "import Checkbox from '../Checkbox';\nimport Radio from '../Radio';\nimport Switch from '../Switch';\n"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/FormControlLabel/FormControlLabel.test.js 2>&1 | tail -70; grep -n "FormControlLabel" -A12 packages/material-ui/test/typescript/components.spec.tsx | head -60; cat packages/material-ui/src/InputAdornment/InputAdornment.js | sed -n 1,100p; cat .size-limit.js; cat docs/src/pages/demos/selection-controls/SwitchLabels.js; grep -n "defaultProps\|default" -i docs/src/modules/utils/generateMarkdown.js | head; ls pages/api | head -3; sed -n 1,20p packages/material-ui/src/Tooltip/Tooltip.js; cat test/regressions/tests/RadioGroup/SimpleRadioGroup.js
~~~

**Result 6**

~~~
exit code 0, 15.6s
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:16812:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:16839:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:17122:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:17277:12)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:17317:12)
      at Object.render (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:218:50)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:98:16)
      at mount (node_modules/enzyme/build/mount.js:19:10)
      at mountWithContext (packages/material-ui/src/test-utils/createMount.js:17:12)
      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:81:25)
      at processImmediate (node:internal/timers:466:21)
      at console.error (test/utils/consoleError.js:8:5)
      at VirtualConsole.<anonymous> (node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
      at VirtualConsole.emit (node:events:513:28)
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:70:28)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:209:9)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:119:9)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:82:17)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:157:21)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:138:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:187:29)
      at replayUnitOfWork (node_modules/react-dom/cjs/react-dom.development.js:15310:5)
      at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:15962:11)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:16560:22)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:16482:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:16454:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:16354:5)
      at scheduleWork$1 (node_modules/react-dom/cjs/react-dom.development.js:16218:11)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:16785:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:16812:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:16839:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:17122:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:17277:12)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:17317:12)
      at Object.render (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:218:50)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:98:16)
      at mount (node_modules/enzyme/build/mount.js:19:10)
      at mountWithContext (packages/material-ui/src/test-utils/createMount.js:17:12)
      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:81:25)
      at processImmediate (node:internal/timers:466:21)

  4) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Checkbox:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:85:16)
      at processImmediate (node:internal/timers:466:21)

  5) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Radio:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:85:16)
      at processImmediate (node:internal/timers:466:21)



31:  FormControlLabel,
32-  FormGroup,
33-  Grid,
34-  GridList,
35-  GridListTile,
36-  Grow,
37-  IconButton,
38-  Input,
39-  InputAdornment,
40-  LinearProgress,
41-  List,
42-  ListItem,
43-  ListItemAvatar,
--
526:      <FormControlLabel
527-        control={
528-          <Checkbox checked={state.checkedA} onChange={handleChange('checkedA')} value="checkedA" />
529-        }
530-        label="Option A"
531-      />
532:      <FormControlLabel
533-        control={
534-          <Checkbox checked={state.checkedB} onChange={handleChange('checkedB')} value="checkedB" />
535-        }
536-        label="Option B"
537-      />
538:      <FormControlLabel control={<Checkbox value="checkedC" />} label="Option C" />
539:      <FormControlLabel disabled control={<Checkbox value="checkedD" />} label="Disabled" />
540:      <FormControlLabel disabled control={<Checkbox checked value="checkedE" />} label="Disabled" />
541:      <FormControlLabel
542-        disabled
543-        control={<Checkbox checked value="checkedE" indeterminate />}
544-        label="Indeterminate"
545-      />
546:      <FormControlLabel
547-        control={<Checkbox checked={true} onChange={handleChange('checkedF')} value="checkedF" />}
548-        label="Custom color"
549-      />
550-    </FormGroup>
551-  );
552-};
553-
554-const SwitchTest = () => {
555-  const state = {
556-    checkedA: true,
557-    checkedB: false,
558-    checkedE: true,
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
    ...other
  } = props;

  return (
    <Component
      className={classNames(
        classes.root,
        {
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
};

InputAdornment.defaultProps = {
  component: 'div',
  disableTypography: false,
};

export default withStyles(styles, { name: 'MuiInputAdornment' })(InputAdornment);
const fs = require('fs');

function getMainFile() {
  const dirname = '.next/static/commons';
  const files = fs.readdirSync(dirname);
  const [file] = files
    .reduce((result, filename) => {
      if (!/^main-[a-f0-9]+\.js$/.test(filename)) {
        return result;
      }

      const path = `${dirname}/${filename}`;
      return [...result, { path, ctime: fs.statSync(path).ctimeMs }];
    }, [])
    .sort((x, y) => y.ctime - x.ctime);
  return file;
}

module.exports = [
  {
    name: 'The initial cost people pay for using one component',
    webpack: true,
    path: 'packages/material-ui/build/Paper/index.js',
    limit: '17.9 KB',
  },
  {
    name: 'The size of all the modules of material-ui.',
    webpack: true,
    path: 'packages/material-ui/build/index.js',
    limit: '95.1 KB',
  },
  {
    name: 'The main bundle of the docs',
    webpack: false,
    path: getMainFile().path,
    limit: '179 KB',
  },
  {
    name: 'The home page of the docs',
    webpack: false,
    path: '.next/bundles/pages/index.js',
    limit: '5.9 KB',
  },
];
import React from 'react';
import FormGroup from '@material-ui/core/FormGroup';
import FormControlLabel from '@material-ui/core/FormControlLabel';
import Switch from '@material-ui/core/Switch';

class SwitchLabels extends React.Component {
  state = {
    checkedA: true,
    checkedB: true,
  };

  handleChange = name => event => {
    this.setState({ [name]: event.target.checked });
  };

  render() {
    return (
      <FormGroup row>
        <FormControlLabel
          control={
            <Switch
              checked={this.state.checkedA}
              onChange={this.handleChange('checkedA')}
              value="checkedA"
            />
          }
          label="Secondary"
        />
        <FormControlLabel
          control={
            <Switch
              checked={this.state.checkedB}
              onChange={this.handleChange('checkedB')}
              value="checkedB"
              color="primary"
            />
          }
          label="Primary"
        />
        <FormControlLabel control={<Switch value="checkedC" />} label="Uncontrolled" />
        <FormControlLabel disabled control={<Switch value="checkedD" />} label="Disabled" />
        <FormControlLabel disabled control={<Switch checked value="checkedE" />} label="Disabled" />
      </FormGroup>
    );
  }
}

export default SwitchLabels;
158:    default:
170:    default:
180:| Name | Type | Default | Description |
196:    let defaultValue = '\u00a0';
198:    if (prop.defaultValue) {
199:      defaultValue = `<span class="prop-default">${escapeCell(
200:        prop.defaultValue.value.replace(/\n/g, ''),
218:    )} | ${defaultValue} | ${description} |\n`;
299:    default:
333:export default function generateMarkdown(reactAPI) {
app-bar.js
app-bar.md
avatar.js
import React from 'react';
import PropTypes from 'prop-types';
import warning from 'warning';
import classNames from 'classnames';
import RootRef from '../RootRef';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import exactProp from '../utils/exactProp';
import Grow from '../Grow';
import Popper from '../Popper';

export const styles = theme => ({
  /* Styles applied to the Popper component. */
  popper: {
    zIndex: theme.zIndex.tooltip,
    opacity: 0.9,
  },
  /* Styles applied to the tooltip (label wrapper) element. */
  tooltip: {
    backgroundColor: theme.palette.grey[700],
// @flow

import React from 'react';
import FormControlLabel from '@material-ui/core/FormControlLabel';
import RadioGroup from '@material-ui/core/RadioGroup';
import Radio from '@material-ui/core/Radio';

export default function SimpleRadioGroup() {
  return (
    <div style={{ width: 100 }}>
      <RadioGroup value="home">
        <FormControlLabel value="home" control={<Radio />} label="Home" />
        <FormControlLabel value="work" control={<Radio />} label="Work" />
      </RadioGroup>
    </div>
  );
}

~~~

**Solver note**

~~~
The new tests fail as expected, since the prop doesn't exist yet. Next I'm implementing it and adjusting the root's margins, because the control moves to the opposite edge.


~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.js",
 "old": "  /* Styles applied to the root element if `disabled={true}`. */",
 "new": "  /* Styles applied to the root element if `labelPlacement=\"start\"`. */\n  labelPlacementStart: {\n    flexDirection: 'row-reverse',\n    // The control is on the other side, swap the margins of the root.\n    marginLeft: 16,\n    marginRight: -14,\n  },\n  /* Styles applied to the root element if `disabled={true}`. */"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.js",
 "old": "    label,\n    name,",
 "new": "    label,\n    labelPlacement,\n    name,"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.js",
 "old": "        {\n          [classes.disabled]: disabled,\n        },",
 "new": "        {\n          [classes.labelPlacementStart]: labelPlacement === 'start',\n          [classes.disabled]: disabled,\n        },"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.js",
 "old": "  label: PropTypes.node,\n  /*",
 "new": "  label: PropTypes.node,\n  /**\n   * The position of the label relative to the control.\n   */\n  labelPlacement: PropTypes.oneOf(['end', 'start']),\n  /*"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.js",
 "old": "FormControlLabel.contextTypes = {",
 "new": "FormControlLabel.defaultProps = {\n  labelPlacement: 'end',\n};\n\nFormControlLabel.contextTypes = {"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts",
 "old": "  label: React.ReactNode;\n",
 "new": "  label: React.ReactNode;\n  labelPlacement?: 'end' | 'start';\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts",
 "old": "'root' | 'disabled' | 'label';",
 "new": "'root' | 'labelPlacementStart' | 'disabled' | 'label';"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "      <FormControlLabel control={<Checkbox value=\"checkedC\" />} label=\"Option C\" />\n",
 "new": "      <FormControlLabel control={<Checkbox value=\"checkedC\" />} label=\"Option C\" />\n      <FormControlLabel\n        classes={{ labelPlacementStart: 'start' }}\n        control={<Checkbox value=\"checkedC\" />}\n        label=\"Option C\"\n        labelPlacement=\"start\"\n      />\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "pages/api/form-control-label.md",
 "old": "| <span class=\"prop-name\">name</span>",
 "new": "| <span class=\"prop-name\">labelPlacement</span> | <span class=\"prop-type\">enum:&nbsp;'end'&nbsp;&#124;<br>&nbsp;'start'<br> | <span class=\"prop-default\">'end'</span> | The position of the label relative to the control. |\n| <span class=\"prop-name\">name</span>"
}
~~~

**Result 15**

~~~
Edited pages/api/form-control-label.md (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "pages/api/form-control-label.md",
 "old": "| <span class=\"prop-name\">disabled</span> | Styles",
 "new": "| <span class=\"prop-name\">labelPlacementStart</span> | Styles applied to the root element if `labelPlacement=\"start\"`.\n| <span class=\"prop-name\">disabled</span> | Styles"
}
~~~

**Result 16**

~~~
Edited pages/api/form-control-label.md (1 replacement(s)).
~~~

#### 17. create

~~~
{
 "path": "docs/src/pages/demos/selection-controls/FormControlLabelPosition.js",
 "content": "import React from 'react';\nimport Checkbox from '@material-ui/core/Checkbox';\nimport FormControlLabel from '@material-ui/core/FormControlLabel';\nimport FormGroup from '@material-ui/core/FormGroup';\nimport Radio from '@material-ui/core/Radio';\nimport Switch from '@material-ui/core/Switch';\n\nfunction FormControlLabelPosition() {\n  return (\n    <FormGroup row>\n      <FormControlLabel\n        control={<Switch value=\"switch\" color=\"primary\" />}\n        label=\"Switch\"\n        labelPlacement=\"start\"\n      />\n      <FormControlLabel\n        control={<Checkbox value=\"checkbox\" color=\"primary\" />}\n        label=\"Checkbox\"\n        labelPlacement=\"start\"\n      />\n      <FormControlLabel\n        control={<Radio value=\"radio\" color=\"primary\" />}\n        label=\"Radio\"\n        labelPlacement=\"start\"\n      />\n    </FormGroup>\n  );\n}\n\nexport default FormControlLabelPosition;\n"
}
~~~

**Result 17**

~~~
Created docs/src/pages/demos/selection-controls/FormControlLabelPosition.js.
~~~

#### 18. edit

~~~
{
 "path": "docs/src/pages/demos/selection-controls/selection-controls.md",
 "old": "{{\"demo\": \"pages/demos/selection-controls/CustomizedSwitches.js\"}}",
 "new": "{{\"demo\": \"pages/demos/selection-controls/CustomizedSwitches.js\"}}\n\n## Label placement\n\nYou can place the label before the control, on the left in a left-to-right layout,\nwith the `labelPlacement` property of the `FormControlLabel` component.\n\n{{\"demo\": \"pages/demos/selection-controls/FormControlLabelPosition.js\"}}"
}
~~~

**Result 18**

~~~
Edited docs/src/pages/demos/selection-controls/selection-controls.md (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "pages/demos/selection-controls.js",
 "old": "    'docs/src/pages/demos/selection-controls/CustomizedSwitches'\n  ), 'utf8')\n`,\n        },\n",
 "new": "    'docs/src/pages/demos/selection-controls/CustomizedSwitches'\n  ), 'utf8')\n`,\n        },\n        'pages/demos/selection-controls/FormControlLabelPosition.js': {\n          js: require('docs/src/pages/demos/selection-controls/FormControlLabelPosition').default,\n          raw: preval`\nmodule.exports = require('fs')\n  .readFileSync(require.resolve(\n    'docs/src/pages/demos/selection-controls/FormControlLabelPosition'\n  ), 'utf8')\n`,\n        },\n"
}
~~~

**Result 19**

~~~
Edited pages/demos/selection-controls.js (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/FormControlLabel/FormControlLabel.test.js 2>&1 | head -60; npx eslint packages/material-ui/src/FormControlLabel docs/src/pages/demos/selection-controls pages/demos/selection-controls.js; ls packages/material-ui/tsconfig.json; npx tsc -p tsconfig.json --noEmit | tail -20\nmkdir -p /tmp/api && BABEL_ENV=docs-development npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src /tmp/api 2>&1 | tail -3; diff /tmp/api/form-control-label.md pages/api/form-control-label.md && echo same; git status --short",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 0, 52.7s


  ․․․․․․․․!!!․․․․

  12 passing (1s)
  3 failing

  1) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Switch:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:133:22)
      at processImmediate (node:internal/timers:466:21)

  2) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Checkbox:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:133:22)
      at processImmediate (node:internal/timers:466:21)

  3) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Radio:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:133:22)
      at processImmediate (node:internal/timers:466:21)



(node:513) [ESLINT_LEGACY_OBJECT_REST_SPREAD] DeprecationWarning: The 'parserOptions.ecmaFeatures.experimentalObjectRestSpread' option is deprecated. Use 'parserOptions.ecmaVersion' instead. (found in "node_modules/eslint-config-airbnb-base/index.js")
(Use `node --trace-deprecation ...` to show where the warning was created)
/usr/bin/ls: cannot access 'packages/material-ui/tsconfig.json': No such file or directory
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
Built markdown docs for Typography
Built markdown docs for Zoom
Built markdown docs for MuiThemeProvider
same
 M docs/src/pages/demos/selection-controls/selection-controls.md
 M package.json
 M packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts
 M packages/material-ui/src/FormControlLabel/FormControlLabel.js
 M packages/material-ui/src/FormControlLabel/FormControlLabel.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/form-control-label.md
 M pages/demos/selection-controls.js
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/demos/selection-controls/FormControlLabelPosition.js

~~~

**Solver note**

~~~
The class change is working; three test failures come from detached nodes in jsdom, which I'm fixing by attaching the node, and I'll type-check around the broken @types/sinon syntax errors.


~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "        assert.strictEqual(\n          window.getComputedStyle(root.getDOMNode()).getPropertyValue('flex-direction'),\n          'row-reverse',\n        );",
 "new": "        const container = root.getDOMNode().parentNode;\n        document.body.appendChild(container);\n        const style = window.getComputedStyle(root.getDOMNode());\n        const direction = style.getPropertyValue('flex-direction');\n        const margins = [style.marginLeft, style.marginRight];\n        document.body.removeChild(container);\n        assert.strictEqual(direction, 'row-reverse');\n        assert.deepEqual(margins, ['16px', '-14px']);"
}
~~~

**Result 21**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/FormControlLabel/FormControlLabel.test.js 2>&1 | head -40; npx eslint packages/material-ui/src/FormControlLabel 2>/dev/null\ncat tsconfig.json; npx tsc -p tsconfig.json --noEmit --types react | grep -v \"^ \" | head -20\necho ---; NODE_ENV=test npx mocha 'packages/material-ui/src/{Radio,RadioGroup,Checkbox,Switch,FormControl,FormGroup}/*.test.js' packages/material-ui/src/index.test.js 2>&1 | tail -20\ngit diff packages/material-ui/src/FormControlLabel/FormControlLabel.js; rm -rf /tmp/api",
 "timeout_s": 600
}
~~~

**Result 22**

~~~
exit code 0, 72.9s


  ․․․․․․․․!!!․․․․!

  12 passing (815ms)
  4 failing

  1) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Switch:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:92:16)
      at processImmediate (node:internal/timers:466:21)

  2) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Checkbox:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

      at Context.<anonymous> (packages/material-ui/src/FormControlLabel/FormControlLabel.test.js:92:16)
      at processImmediate (node:internal/timers:466:21)

  3) <FormControlLabel />
       prop: labelPlacement
         should place the label before a Radio:

      AssertionError: expected '' to equal 'row-reverse'
      + expected - actual

      +row-reverse

{
  "compilerOptions": {
    "module": "commonjs",
    "target": "es5",
    "lib": ["es6", "dom"],
    "sourceMap": true,
    "jsx": "react",
    "moduleResolution": "node",
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "forceConsistentCasingInFileNames": true,
    "suppressImplicitAnyIndexErrors": true,
    "noEmit": true,
    "experimentalDecorators": true
  },
  "include": ["packages/material-ui/src/**/*", "packages/material-ui/test/typescript/*"]
}
---


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  54 passing (2s)

diff --git a/packages/material-ui/src/FormControlLabel/FormControlLabel.js b/packages/material-ui/src/FormControlLabel/FormControlLabel.js
index fb7f8204d..93838ae24 100644
--- a/packages/material-ui/src/FormControlLabel/FormControlLabel.js
+++ b/packages/material-ui/src/FormControlLabel/FormControlLabel.js
@@ -22,6 +22,13 @@ export const styles = theme => ({
       cursor: 'default',
     },
   },
+  /* Styles applied to the root element if `labelPlacement="start"`. */
+  labelPlacementStart: {
+    flexDirection: 'row-reverse',
+    // The control is on the other side, swap the margins of the root.
+    marginLeft: 16,
+    marginRight: -14,
+  },
   /* Styles applied to the root element if `disabled={true}`. */
   disabled: {},
   /* Styles applied to the label's Typography component. */
@@ -45,6 +52,7 @@ function FormControlLabel(props, context) {
     disabled: disabledProp,
     inputRef,
     label,
+    labelPlacement,
     name,
     onChange,
     value,
@@ -74,6 +82,7 @@ function FormControlLabel(props, context) {
       className={classNames(
         classes.root,
         {
+          [classes.labelPlacementStart]: labelPlacement === 'start',
           [classes.disabled]: disabled,
         },
         classNameProp,
@@ -121,6 +130,10 @@ FormControlLabel.propTypes = {
    * The text to be used in an enclosing label element.
    */
   label: PropTypes.node,
+  /**
+   * The position of the label relative to the control.
+   */
+  labelPlacement: PropTypes.oneOf(['end', 'start']),
   /*
    * @ignore
    */
@@ -139,6 +152,10 @@ FormControlLabel.propTypes = {
   value: PropTypes.string,
 };

+FormControlLabel.defaultProps = {
+  labelPlacement: 'end',
+};
+
 FormControlLabel.contextTypes = {
   muiFormControl: PropTypes.object,
 };

~~~

**Solver note**

~~~
The source type-checks and the sibling suites pass, but jsdom ignores the JSS rules injected through insertRule, so I'll check the exported style rule instead.


~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "        const container = root.getDOMNode().parentNode;\n        document.body.appendChild(container);\n        const style = window.getComputedStyle(root.getDOMNode());\n        const direction = style.getPropertyValue('flex-direction');\n        const margins = [style.marginLeft, style.marginRight];\n        document.body.removeChild(container);\n        assert.strictEqual(direction, 'row-reverse');\n        assert.deepEqual(margins, ['16px', '-14px']);\n      });\n    });",
 "new": "      });\n    });\n\n    it('should reverse the row and swap the margins of the root', () => {\n      const { root, labelPlacementStart } = styles(createMuiTheme());\n      assert.strictEqual(labelPlacementStart.flexDirection, 'row-reverse');\n      assert.strictEqual(labelPlacementStart.marginLeft, root.marginRight);\n      assert.strictEqual(labelPlacementStart.marginRight, root.marginLeft);\n    });"
}
~~~

**Result 23**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/FormControlLabel/FormControlLabel.test.js",
 "old": "import FormControlLabel from './FormControlLabel';",
 "new": "import createMuiTheme from '../styles/createMuiTheme';\nimport FormControlLabel, { styles } from './FormControlLabel';"
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/FormControlLabel/FormControlLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/FormControlLabel/FormControlLabel.test.js 2>&1 | head -40; npx eslint packages/material-ui/src/FormControlLabel docs/src/pages/demos/selection-controls pages/demos 2>/dev/null; npx prettier -l packages/material-ui/src/FormControlLabel/*.{js,ts} docs/src/pages/demos/selection-controls/*.js; git status --short",
 "timeout_s": 300
}
~~~

**Result 25**

~~~
exit code 0, 38.2s


  ․․․․․․․․․․․․․․․․

  16 passing (1s)

 M docs/src/pages/demos/selection-controls/selection-controls.md
 M package.json
 M packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts
 M packages/material-ui/src/FormControlLabel/FormControlLabel.js
 M packages/material-ui/src/FormControlLabel/FormControlLabel.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/form-control-label.md
 M pages/demos/selection-controls.js
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/demos/selection-controls/FormControlLabelPosition.js

~~~

**Assistant**

~~~
You can now put the label to the left of a `Switch` with a new `labelPlacement` prop on `FormControlLabel`, so the `rtl` workaround is no longer needed:

```jsx
<FormControlLabel control={<Switch />} label="Wi-Fi" labelPlacement="start" />
```

**Behaviour**
- `labelPlacement` accepts `'end'` (the default, which looks the same as today) or `'start'`. It works the same way for `Switch`, `Checkbox` and `Radio`.
- I used `start`/`end` to match `InputAdornment`, so `start` means the left in a left-to-right layout.
- `'start'` adds a new class, `labelPlacementStart`, which you can override through `classes` or the theme. It reverses the row and swaps the left and right margins, so the control still lines up with the edge it now sits on.

**Types and docs**
- I updated the `.d.ts` file for the new prop and class.
- The API page is updated and matches what the docs generator produces.
- The selection controls page has a new "Label placement" section with a demo.

**Checks**
- The `FormControlLabel` tests pass, including the new ones. The existing `Radio`, `RadioGroup`, `Checkbox`, `Switch`, `FormControl` and `FormGroup` tests pass too, and lint is clean on the files I changed.
- Plain `tsc` stops on syntax errors in the installed `@types/sinon`, which this change doesn't touch. I type-checked with `--types react` instead, and that was clean.
- I haven't looked at the result in a browser. The test environment can't compute the injected styles, so the tests check the class and the style rule rather than the rendered layout.
~~~

Session completed.
