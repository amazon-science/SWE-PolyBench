# mui__material-ui-14638

Local evaluation result: unresolved.

Submitted patch SHA-256: `0b5cd9f8ec04d2db41cf1848aa8631345313b62ab14f2fca3ef4ec3e91abace9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat packages/material-ui/src/Tab/Tab.js packages/material-ui/src/Tab/Tab.d.ts; cat packages/material-ui/src/Tab/Tab.test.js; ls packages/material-ui/src/Tab; grep -rn "labelContainer\|labelWrapped\|MuiTab\b" --include=*.js --include=*.ts --include=*.tsx --include=*.md . --exclude-dir=node_modules --exclude-dir=build | head -40
~~~

#### 2. bash

~~~
cd /testbed; cat pages/api/tab.md; cat package.json | head -60; git log --oneline -8 -- packages/material-ui/src/Tab; ls test/regressions/tests | head -50; ls test/regressions/tests/Tab* ; ls docs/src/pages/demos/tabs; cat packages/material-ui/src/styles/createTypography.js
~~~

**Result 1**

~~~
exit code 0, 1.2s
cbed92306 [Link] Color property is defined with a wrong type (#14631)
cca9cdc41 [docs] Fix broken hash link in css-in-js (#14633)
ac57a7c37 [core] Add eslint-plugin-react-hooks (#14629)
 M package.json
 M yarn.lock
?? custom-reporter.js
// @inheritedComponent ButtonBase

import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import ButtonBase from '../ButtonBase';
import { capitalize } from '../utils/helpers';
import unsupportedProp from '../utils/unsupportedProp';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    ...theme.typography.button,
    maxWidth: 264,
    minWidth: 72,
    position: 'relative',
    boxSizing: 'border-box',
    padding: 0,
    minHeight: 48,
    flexShrink: 0,
    overflow: 'hidden',
    whiteSpace: 'normal',
    textAlign: 'center',
    [theme.breakpoints.up('md')]: {
      fontSize: theme.typography.pxToRem(13),
      minWidth: 160,
    },
  },
  /* Styles applied to the root element if both `icon` and `label` are provided. */
  labelIcon: {
    minHeight: 72,
    // paddingTop supposed to be 12px
    // - 3px from the paddingBottom
    paddingTop: 9,
    // paddingBottom supposed to be 12px
    // -3px for line-height of the label
    // -6px for label padding
    // = 3px
  },
  /* Styles applied to the root element if `textColor="inherit"`. */
  textColorInherit: {
    color: 'inherit',
    opacity: 0.7,
    '&$selected': {
      opacity: 1,
    },
    '&$disabled': {
      opacity: 0.4,
    },
  },
  /* Styles applied to the root element if `textColor="primary"`. */
  textColorPrimary: {
    color: theme.palette.text.secondary,
    '&$selected': {
      color: theme.palette.primary.main,
    },
    '&$disabled': {
      color: theme.palette.text.disabled,
    },
  },
  /* Styles applied to the root element if `textColor="secondary"`. */
  textColorSecondary: {
    color: theme.palette.text.secondary,
    '&$selected': {
      color: theme.palette.secondary.main,
    },
    '&$disabled': {
      color: theme.palette.text.disabled,
    },
  },
  /* Styles applied to the root element if `selected={true}` (controlled by the Tabs component). */
  selected: {},
  /* Styles applied to the root element if `disabled={true}` (controlled by the Tabs component). */
  disabled: {},
  /* Styles applied to the root element if `fullWidth={true}` (controlled by the Tabs component). */
  fullWidth: {
    flexShrink: 1,
    flexGrow: 1,
    maxWidth: 'none',
  },
  /* Styles applied to the `icon` and `label`'s wrapper element. */
  wrapper: {
    display: 'inline-flex',
    alignItems: 'center',
    justifyContent: 'center',
    width: '100%',
    flexDirection: 'column',
  },
  /* Styles applied to the label container element if `label` is provided. */
  labelContainer: {
    width: '100%', // Fix an IE 11 issue
    boxSizing: 'border-box',
    padding: '6px 12px',
    [theme.breakpoints.up('md')]: {
      padding: '6px 24px',
    },
  },
  /* Styles applied to the label wrapper element if `label` is provided. */
  label: {},
  /* Deprecated, the styles will be removed in v4. */
  labelWrapped: {},
});

class Tab extends React.Component {
  state = {
    labelWrapped: false,
  };

  componentDidMount() {
    this.checkTextWrap();
  }

  componentDidUpdate(prevProps, prevState) {
    if (this.state.labelWrapped === prevState.labelWrapped) {
      /**
       * At certain text and tab lengths, a larger font size may wrap to two lines while the smaller
       * font size still only requires one line.  This check will prevent an infinite render loop
       * from occurring in that scenario.
       */
      this.checkTextWrap();
    }
  }

  handleChange = event => {
    const { onChange, value, onClick } = this.props;

    if (onChange) {
      onChange(event, value);
    }

    if (onClick) {
      onClick(event);
    }
  };

  checkTextWrap = () => {
    if (this.labelRef) {
      const labelWrapped = this.labelRef.getClientRects().length > 1;
      if (this.state.labelWrapped !== labelWrapped) {
        this.setState({ labelWrapped });
      }
    }
  };

  render() {
    const {
      classes,
      className,
      disabled,
      fullWidth,
      icon,
      indicator,
      label: labelProp,
      onChange,
      selected,
      textColor,
      value,
      ...other
    } = this.props;

    let label;

    if (labelProp !== undefined) {
      label = (
        <span className={classes.labelContainer}>
          <span
            className={clsx(classes.label, {
              [classes.labelWrapped]: this.state.labelWrapped,
            })}
            ref={ref => {
              this.labelRef = ref;
            }}
          >
            {labelProp}
          </span>
        </span>
      );
    }

    return (
      <ButtonBase
        focusRipple
        className={clsx(
          classes.root,
          classes[`textColor${capitalize(textColor)}`],
          {
            [classes.disabled]: disabled,
            [classes.selected]: selected,
            [classes.labelIcon]: icon && label,
            [classes.fullWidth]: fullWidth,
          },
          className,
        )}
        role="tab"
        aria-selected={selected}
        disabled={disabled}
        {...other}
        onClick={this.handleChange}
      >
        <span className={classes.wrapper}>
          {icon}
          {label}
        </span>
        {indicator}
      </ButtonBase>
    );
  }
}

Tab.propTypes = {
  /**
   * This property isn't supported.
   * Use the `component` property if you need to change the children structure.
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
   * If `true`, the tab will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * @ignore

...[445 characters omitted]...
 PropTypes.bool,
  /**
   * @ignore
   */
  textColor: PropTypes.oneOf(['secondary', 'primary', 'inherit']),
  /**
   * You can provide your own value. Otherwise, we fallback to the child position index.
   */
  value: PropTypes.any,
};

Tab.defaultProps = {
  disabled: false,
  textColor: 'inherit',
};

export default withStyles(styles, { name: 'MuiTab' })(Tab);
import * as React from 'react';
import { StandardProps } from '..';
import { ButtonBaseProps } from '../ButtonBase';

export interface TabProps extends StandardProps<ButtonBaseProps, TabClassKey, 'onChange'> {
  disabled?: boolean;
  fullWidth?: boolean;
  icon?: string | React.ReactElement<any>;
  value?: any;
  label?: React.ReactNode;
  onChange?: (event: React.ChangeEvent<{ checked: boolean }>, value: any) => void;
  onClick?: React.EventHandler<any>;
  selected?: boolean;
  style?: React.CSSProperties;
  textColor?: string | 'secondary' | 'primary' | 'inherit';
}

export type TabClassKey =
  | 'root'
  | 'labelIcon'
  | 'textColorInherit'
  | 'textColorPrimary'
  | 'textColorSecondary'
  | 'selected'
  | 'disabled'
  | 'fullWidth'
  | 'wrapper'
  | 'labelContainer'
  | 'label'
  | 'labelWrapped';

declare const Tab: React.ComponentType<TabProps>;

export default Tab;
import React from 'react';
import { assert } from 'chai';
import { spy, stub } from 'sinon';
import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
import Tab from './Tab';
import ButtonBase from '../ButtonBase';
import Icon from '../Icon';

describe('<Tab />', () => {
  let shallow;
  let mount;
  let classes;
  const icon = <Icon>restore</Icon>;

  before(() => {
    shallow = createShallow({ dive: true });
    mount = createMount();
    classes = getClasses(<Tab textColor="inherit" />);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render with the root class', () => {
    const wrapper = shallow(<Tab textColor="inherit" />);
    assert.strictEqual(wrapper.type(), ButtonBase);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  describe('prop: className', () => {
    it('should render with the user and root classes', () => {
      const wrapper = shallow(<Tab textColor="inherit" className="woofTab" />);
      assert.strictEqual(wrapper.hasClass('woofTab'), true);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
    });
  });

  describe('prop: selected', () => {
    it('should render with the selected and root classes', () => {
      const wrapper = shallow(<Tab selected textColor="secondary" />);
      assert.strictEqual(wrapper.hasClass(classes.selected), true);
      assert.strictEqual(wrapper.hasClass(classes.textColorSecondary), true);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
      assert.strictEqual(wrapper.props()['aria-selected'], true);
    });
  });

  describe('prop: disabled', () => {
    it('should render with the disabled and root classes', () => {
      const wrapper = shallow(<Tab disabled textColor="secondary" />);
      assert.strictEqual(wrapper.hasClass(classes.disabled), true);
      assert.strictEqual(wrapper.hasClass(classes.textColorSecondary), true);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
    });
  });

  describe('prop: onClick', () => {
    it('should be called when a click is triggered', () => {
      const handleClick = spy();
      const wrapper = shallow(
        <Tab textColor="inherit" onClick={handleClick} onChange={() => {}} />,
      );
      wrapper.simulate('click');
      assert.strictEqual(handleClick.callCount, 1, 'it should forward the onClick');
    });
  });

  describe('prop: label', () => {
    it('should render label with the label class', () => {
      const wrapper = shallow(<Tab textColor="inherit" label="foo" />);
      const label = wrapper
        .childAt(0)
        .childAt(0)
        .childAt(0);
      assert.strictEqual(label.hasClass(classes.label), true);
    });

    it('should render with text wrapping', () => {
      const wrapper = shallow(<Tab textColor="inherit" label="foo" />);
      const instance = wrapper.instance();
      instance.labelRef = { getClientRects: stub().returns({ length: 2 }) };
      instance.checkTextWrap();
      wrapper.update();
      const label = wrapper
        .childAt(0)
        .childAt(0)
        .childAt(0);
      assert.strictEqual(
        label.hasClass(classes.labelWrapped),
        true,
        'should have labelWrapped class',
      );
      assert.strictEqual(wrapper.state().labelWrapped, true, 'labelWrapped state should be true');
    });
  });

  describe('prop: classes', () => {
    it('should render label with a custom label class', () => {
      const wrapper = shallow(
        <Tab textColor="inherit" label="foo" classes={{ label: 'MyLabel' }} />,
      );
      const label = wrapper
        .childAt(0)
        .childAt(0)
        .childAt(0);
      assert.strictEqual(label.hasClass(classes.label), true);
      assert.strictEqual(label.hasClass('MyLabel'), true);
    });
  });

  describe('prop: icon', () => {
    it('should render icon element', () => {
      const wrapper = shallow(<Tab textColor="inherit" icon={icon} />);
      const iconWrapper = wrapper.childAt(0).childAt(0);
      assert.strictEqual(iconWrapper.is(Icon), true);
    });
  });

  describe('prop: textColor', () => {
    it('should support the inherit value', () => {
      const wrapper = shallow(<Tab selected textColor="inherit" />);
      assert.strictEqual(wrapper.hasClass(classes.selected), true);
      assert.strictEqual(wrapper.hasClass(classes.textColorInherit), true);
      assert.strictEqual(wrapper.hasClass(classes.root), true);
    });
  });

  describe('prop: fullWidth', () => {
    it('should have the fullWidth class', () => {
      const wrapper = shallow(<Tab textColor="inherit" fullWidth />);
      assert.strictEqual(wrapper.hasClass(classes.fullWidth), true);
    });
  });

  describe('prop: style', () => {
    it('should be able to override everything', () => {
      const style = { width: '80%', color: 'red', alignText: 'center' };
      const wrapper = shallow(<Tab fullWidth style={style} />);
      assert.deepEqual(wrapper.props().style, style);
    });
  });

  it('should have a ref on label property', () => {
    const TabNaked = unwrap(Tab);
    const instance = mount(
      <TabNaked textColor="inherit" label="foo" classes={classes} />,
    ).instance();
    assert.isDefined(instance.labelRef, 'should be defined');
  });
});
Tab.d.ts
Tab.js
Tab.test.js
index.d.ts
index.js
./packages/material-ui/src/styles/props.d.ts:166:  MuiTab: TabProps;
./packages/material-ui/src/styles/overrides.d.ts:180:  MuiTab: TabClassKey;
./packages/material-ui/src/StepLabel/StepLabel.d.ts:34:  | 'labelContainer';
./packages/material-ui/src/StepLabel/StepLabel.js:63:  labelContainer: {
./packages/material-ui/src/StepLabel/StepLabel.js:122:      <span className={classes.labelContainer}>
./packages/material-ui/src/Tab/Tab.test.js:90:        label.hasClass(classes.labelWrapped),
./packages/material-ui/src/Tab/Tab.test.js:92:        'should have labelWrapped class',
./packages/material-ui/src/Tab/Tab.test.js:94:      assert.strictEqual(wrapper.state().labelWrapped, true, 'labelWrapped state should be true');
./packages/material-ui/src/Tab/Tab.js:91:  labelContainer: {
./packages/material-ui/src/Tab/Tab.js:102:  labelWrapped: {},
./packages/material-ui/src/Tab/Tab.js:107:    labelWrapped: false,
./packages/material-ui/src/Tab/Tab.js:115:    if (this.state.labelWrapped === prevState.labelWrapped) {
./packages/material-ui/src/Tab/Tab.js:139:      const labelWrapped = this.labelRef.getClientRects().length > 1;
./packages/material-ui/src/Tab/Tab.js:140:      if (this.state.labelWrapped !== labelWrapped) {
./packages/material-ui/src/Tab/Tab.js:141:        this.setState({ labelWrapped });
./packages/material-ui/src/Tab/Tab.js:166:        <span className={classes.labelContainer}>
./packages/material-ui/src/Tab/Tab.js:169:              [classes.labelWrapped]: this.state.labelWrapped,
./packages/material-ui/src/Tab/Tab.js:275:export default withStyles(styles, { name: 'MuiTab' })(Tab);
./packages/material-ui/src/Tab/Tab.d.ts:28:  | 'labelContainer'
./packages/material-ui/src/Tab/Tab.d.ts:30:  | 'labelWrapped';
./docs/src/pages/premium-themes/instapaper/theme/instapaper/variables.js:31:    MuiTab: {
./docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js:16:  MuiTab: {
./docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js:39:      '& .MuiTab-wrapper': {
./docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js:53:    labelContainer: {
./docs/src/pages/premium-themes/instapaper/components/molecules/Tab.js:3:import MuiTab from '@material-ui/core/Tab';
./docs/src/pages/premium-themes/instapaper/components/molecules/Tab.js:7:  <MuiTab
./docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js:15:  MuiTab: {
./docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js:43:    labelContainer: {
./docs/src/pages/premium-themes/tweeper/components/molecules/Tab.js:3:import MuiTab from '@material-ui/core/Tab';
./docs/src/pages/premium-themes/tweeper/components/molecules/Tab.js:7:  <MuiTab
./docs/src/pages/premium-themes/paperbase/Paperbase.js:60:    MuiTab: {
./docs/src/pages/premium-themes/paperbase/Paperbase.js:69:      labelContainer: {
./docs/src/pages/premium-themes/paperbase/Paperbase.js:113:    MuiTab: {
./pages/api/step-label.md:50:| <span class="prop-name">labelContainer</span> | Styles applied to the container element which wraps `Typography` and `optional`.
./pages/api/tab.md:47:| <span class="prop-name">labelContainer</span> | Styles applied to the label container element if `label` is provided.
./pages/api/tab.md:49:| <span class="prop-name">labelWrapped</span> | Deprecated, the styles will be removed in v4.
./pages/api/tab.md:56:you need to use the following style sheet name: `MuiTab`.

~~~

**Result 2**

~~~
exit code 0, 0.5s
---
filename: /packages/material-ui/src/Tab/Tab.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Tab API

<p class="description">The API documentation of the Tab React component. Learn more about the properties and the CSS customization points.</p>

```js
import Tab from '@material-ui/core/Tab';
```



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">unsupportedProp</span> |   | This property isn't supported. Use the `component` property if you need to change the children structure. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |   | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">disabled</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the tab will be disabled. |
| <span class="prop-name">icon</span> | <span class="prop-type">node</span> |   | The icon element. |
| <span class="prop-name">label</span> | <span class="prop-type">node</span> |   | The label element. |
| <span class="prop-name">value</span> | <span class="prop-type">any</span> |   | You can provide your own value. Otherwise, we fallback to the child position index. |

Any other properties supplied will be spread to the root element ([ButtonBase](/api/button-base/)).

## CSS

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the root element.
| <span class="prop-name">labelIcon</span> | Styles applied to the root element if both `icon` and `label` are provided.
| <span class="prop-name">textColorInherit</span> | Styles applied to the root element if `textColor="inherit"`.
| <span class="prop-name">textColorPrimary</span> | Styles applied to the root element if `textColor="primary"`.
| <span class="prop-name">textColorSecondary</span> | Styles applied to the root element if `textColor="secondary"`.
| <span class="prop-name">selected</span> | Styles applied to the root element if `selected={true}` (controlled by the Tabs component).
| <span class="prop-name">disabled</span> | Styles applied to the root element if `disabled={true}` (controlled by the Tabs component).
| <span class="prop-name">fullWidth</span> | Styles applied to the root element if `fullWidth={true}` (controlled by the Tabs component).
| <span class="prop-name">wrapper</span> | Styles applied to the `icon` and `label`'s wrapper element.
| <span class="prop-name">labelContainer</span> | Styles applied to the label container element if `label` is provided.
| <span class="prop-name">label</span> | Styles applied to the label wrapper element if `label` is provided.
| <span class="prop-name">labelWrapped</span> | Deprecated, the styles will be removed in v4.

Have a look at [overriding with classes](/customization/overrides/#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/Tab/Tab.js)
for more detail.

If using the `overrides` [key of the theme](/customization/themes/#css),
you need to use the following style sheet name: `MuiTab`.

## Inheritance

The properties of the [ButtonBase](/api/button-base/) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api/#spread).

## Demos

- [Tabs](/demos/tabs/)

{
  "name": "@material-ui/workspace",
  "private": true,
  "author": "Material-UI Team",
  "version": "4.0.0-alpha.1",
  "description": "Material-UI's workspace package",
  "keywords": [
    "react",
    "react-component",
    "material design",
    "material-ui"
  ],
  "repository": {
    "type": "git",
    "url": "https://github.com/mui-org/material-ui.git"
  },
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mui-org/material-ui/issues"
  },
  "homepage": "https://material-ui.com/",
  "scripts": {
    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN",
    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
    "docs:build": "rimraf .next && cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
    "docs:deploy": "git push material-ui-docs master:latest",
    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
    "docs:export": "rimraf docs/export && next export -o docs/export && yarn docs:build-sw && cp -r docs/static/. docs/export",
    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:start": "next start",
    "docs:typescript": "cross-env NODE_ENV=development babel docs/src --config-file ./docs/babel.config.ts.js --extensions .tsx --out-dir docs/src",
    "docs:typescript:formatted": "node docs/scripts/formattedTSDemos",
    "jsonlint": "yarn --silent jsonlint:files | xargs -n1 jsonlint -q -c && echo \"jsonlint: no lint errors\"",
    "jsonlint:files": "find . -name \"*.json\" | grep -v -f .eslintignore",
    "lint": "eslint . --cache --report-unused-disable-directives && echo \"eslint: no lint errors\"",
    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
    "prettier": "yarn babel-node ./scripts/prettier.js",
    "prettier:all": "yarn babel-node ./scripts/prettier.js write",
    "size:snapshot": "node scripts/createSizeSnapshot",
    "size:why": "size-limit --why packages/material-ui/build/index.js",
    "start": "yarn docs:dev",
    "test": "yarn lint && yarn typescript && yarn test:coverage",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
    "test:watch": "yarn test:unit --watch",
    "typescript": "lerna run typescript && tslint -p docs/tsconfig.json"
  },
  "peerDependencies": {
    "react": "*",
    "react-dom": "*"
  },
  "devDependencies": {
617c09526 [docs] Fix css anchor link (#14554)
8374f4805 [styles] Replace classnames with clsx (#14152)
1621c8a19 [core] Fix running docs:api on Windows and other minor spelling mistakes (#13989)
91753ee88 [Tab] Remove font size change logic (#13969)
87e75a087 [layout] Add new useMediaQuery hook (#13867)
052830dbb [docs] Add a Firebase example in the premium-theme section (#13579)
83adb95e5 @material-ui/styles (#13503)
7f79a9aaa [Tabs] Fix misaligned tab (#13421)
Button
Chip
Dialog
Grid
Input
LinearProgress
List
ListSubheader
Menu
Paper
RadioGroup
Select
SpeedDial
Table
Tabs
TextField
Tooltip
test/regressions/tests/Table:
PaddingTable.js

test/regressions/tests/Tabs:
AdvancedTabs.js
SimpleTabs.js
CenteredTabs.hooks.js
CenteredTabs.js
CustomizedTabs.hooks.js
CustomizedTabs.js
DisabledTabs.hooks.js
DisabledTabs.js
FullWidthTabs.hooks.js
FullWidthTabs.js
IconLabelTabs.hooks.js
IconLabelTabs.js
IconTabs.hooks.js
IconTabs.js
NavTabs.hooks.js
NavTabs.js
ScrollableTabsButtonAuto.hooks.js
ScrollableTabsButtonAuto.js
ScrollableTabsButtonForce.hooks.js
ScrollableTabsButtonForce.js
ScrollableTabsButtonPrevent.hooks.js
ScrollableTabsButtonPrevent.js
SimpleTabs.hooks.js
SimpleTabs.js
TabsWrappedLabel.hooks.js
TabsWrappedLabel.js
tabs-de.md
tabs-es.md
tabs-fr.md
tabs-ja.md
tabs-pt.md
tabs-ru.md
tabs-zh.md
tabs.md
import deepmerge from 'deepmerge'; // < 1kb payload overhead when lodash/merge is > 3kb.

function round(value) {
  return Math.round(value * 1e5) / 1e5;
}

const caseAllCaps = {
  textTransform: 'uppercase',
};
const defaultFontFamily = '"Roboto", "Helvetica", "Arial", sans-serif';

/**
 * @see @link{https://material.io/design/typography/the-type-system.html}
 * @see @link{https://material.io/design/typography/understanding-typography.html}
 */
export default function createTypography(palette, typography) {
  const {
    fontFamily = defaultFontFamily,
    // The default font size of the Material Specification.
    fontSize = 14, // px
    fontWeightLight = 300,
    fontWeightRegular = 400,
    fontWeightMedium = 500,
    // Tell Material-UI what's the font-size on the html element.
    // 16px is the default font-size used by browsers.
    htmlFontSize = 16,
    // Apply the CSS properties to all the variants.
    allVariants,
    ...other
  } = typeof typography === 'function' ? typography(palette) : typography;

  const coef = fontSize / 14;
  const pxToRem = size => `${(size / htmlFontSize) * coef}rem`;
  const buildVariant = (fontWeight, size, lineHeight, letterSpacing, casing) => ({
    color: palette.text.primary,
    fontFamily,
    fontWeight,
    fontSize: pxToRem(size),
    // Unitless following http://meyerweb.com/eric/thoughts/2006/02/08/unitless-line-heights/
    lineHeight,
    // The letter spacing was designed for the Roboto font-family. Using the same letter-spacing
    // across font-families can cause issues with the kerning.
    ...(fontFamily === defaultFontFamily
      ? { letterSpacing: `${round(letterSpacing / size)}em` }
      : {}),
    ...casing,
    ...allVariants,
  });

  const variants = {
    h1: buildVariant(fontWeightLight, 96, 1, -1.5),
    h2: buildVariant(fontWeightLight, 60, 1, -0.5),
    h3: buildVariant(fontWeightRegular, 48, 1.04, 0),
    h4: buildVariant(fontWeightRegular, 34, 1.17, 0.25),
    h5: buildVariant(fontWeightRegular, 24, 1.33, 0),
    h6: buildVariant(fontWeightMedium, 20, 1.6, 0.15),
    subtitle1: buildVariant(fontWeightRegular, 16, 1.75, 0.15),
    subtitle2: buildVariant(fontWeightMedium, 14, 1.57, 0.1),
    body1: buildVariant(fontWeightRegular, 16, 1.5, 0.15),
    body2: buildVariant(fontWeightRegular, 14, 1.5, 0.15),
    button: buildVariant(fontWeightMedium, 14, 1.75, 0.4, caseAllCaps),
    caption: buildVariant(fontWeightRegular, 12, 1.66, 0.4),
    overline: buildVariant(fontWeightRegular, 12, 2.66, 1, caseAllCaps),
  };

  return deepmerge(
    {
      pxToRem,
      round,
      fontFamily,
      fontSize,
      fontWeightLight,
      fontWeightRegular,
      fontWeightMedium,
      ...variants,
    },
    other,
    {
      clone: false, // No need to clone deep
    },
  );
}

~~~

**Assistant**

~~~
The cause is that the tab root inherits `lineHeight: 1.75` from `typography.button`. Next I'll check who overrides these styles, how the project tests styles, and what the wrapped-label demos cover.
~~~

#### 3. bash

~~~
cd /testbed; cat docs/src/pages/premium-themes/{instapaper,tweeper}/theme/*/components/tabs.js; sed -n 55,125p docs/src/pages/premium-themes/paperbase/Paperbase.js; cat docs/src/pages/demos/tabs/TabsWrappedLabel.js test/regressions/tests/Tabs/*.js; grep -rn "lineHeight" packages/*/src --include=*.js | head -40; grep -rln "import.*styles.*from '\./\|getComputedStyle" packages/*/src --include=*.test.js; git log --oneline -5 -S'lineHeight' -- packages/material-ui/src/Tab packages/material-ui/src/Button
~~~

**Result 3**

~~~
exit code 0, 0.4s
export default ({ attach, theme, nest, ICON, TAB }) => ({
  MuiTabs: {
    root: {
      borderTop: '1px solid #efefef',
      overflow: 'visible',
    },
    fixed: {
      overflowX: 'visible',
    },
    indicator: {
      height: 1,
      transform: 'translateY(-53px)',
      backgroundColor: '#262626',
    },
  },
  MuiTab: {
    root: {
      lineHeight: 'inherit',
      minWidth: 0,
      marginRight: theme.spacing(1),
      marginLeft: theme.spacing(1),
      [theme.breakpoints.up('md')]: {
        minWidth: 0,
        marginRight: 30,
        marginLeft: 30,
      },
      [attach(TAB.selected)]: {
        [nest(TAB.label)]: {
          fontWeight: 600,
        },
        '& *': {
          color: '#262626 !important',
        },
      },
    },
    labelIcon: {
      minHeight: 53,
      paddingTop: 0,
      '& .MuiTab-wrapper': {
        flexDirection: 'row',
      },
      [nest(ICON.root)]: {
        fontSize: 16,
        marginRight: 6,
      },
    },
    wrapper: {
      flexDirection: 'row',
      '& *': {
        color: '#999',
      },
    },
    labelContainer: {
      padding: 0,
      [theme.breakpoints.up('md')]: {
        padding: 0,
        paddingLeft: 0,
        paddingRight: 0,
      },
    },
    label: {
      letterSpacing: 1,
      textTransform: 'uppercase',
    },
  },
});
export default ({ theme, attach, nest, ICON, TABS, TAB }) => ({
  MuiTabs: {
    root: {
      [attach(TABS.underline)]: {
        borderBottom: '1px solid #e6ecf0',
      },
      [`& .${TAB.selected} .${TAB.wrapper} *`]: {
        color: theme.palette.primary.main,
      },
    },
    indicator: {
      backgroundColor: theme.palette.primary.main,
    },
  },
  MuiTab: {
    root: {
      minHeight: 53,
      minWidth: 0,
      [theme.breakpoints.up('md')]: {
        minWidth: 0,
      },
      [attach(TAB.onlyIcon)]: {
        [nest(TAB.wrapper)]: {
          width: 'auto',
          padding: 8,
          borderRadius: 25,
          color: '#657786',
          '&:hover': {
            color: theme.palette.primary.main,
            backgroundColor: 'rgba(29, 161, 242, 0.1)',
          },
        },
      },
    },
    textColorInherit: {
      opacity: 1,
    },
    wrapper: {
      [nest(ICON.root)]: {
        fontSize: 26.25,
      },
    },
    labelContainer: {
      width: '100%',
      padding: 15,
      [theme.breakpoints.up('md')]: {
        padding: 15,
      },
      '&:hover': {
        backgroundColor: 'rgba(29, 161, 242, 0.1)',
      },
    },
    label: {
      textTransform: 'none',
      fontSize: 15,
      fontWeight: 700,
      color: '#657786',
    },
  },
});
        borderTopLeftRadius: 3,
        borderTopRightRadius: 3,
        backgroundColor: theme.palette.common.white,
      },
    },
    MuiTab: {
      root: {
        textTransform: 'initial',
        margin: '0 16px',
        minWidth: 0,
        [theme.breakpoints.up('md')]: {
          minWidth: 0,
        },
      },
      labelContainer: {
        padding: 0,
        [theme.breakpoints.up('md')]: {
          padding: 0,
        },
      },
    },
    MuiIconButton: {
      root: {
        padding: theme.spacing(1),
      },
    },
    MuiTooltip: {
      tooltip: {
        borderRadius: 4,
      },
    },
    MuiDivider: {
      root: {
        backgroundColor: '#404854',
      },
    },
    MuiListItemText: {
      primary: {
        fontWeight: theme.typography.fontWeightMedium,
      },
    },
    MuiListItemIcon: {
      root: {
        color: 'inherit',
        marginRight: 0,
        '& svg': {
          fontSize: 20,
        },
      },
    },
    MuiAvatar: {
      root: {
        width: 32,
        height: 32,
      },
    },
  },
  props: {
    MuiTab: {
      disableRipple: true,
    },
  },
  mixins: {
    ...theme.mixins,
    toolbar: {
      minHeight: 48,
    },
  },
};

const drawerWidth = 256;
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import AppBar from '@material-ui/core/AppBar';
import Tabs from '@material-ui/core/Tabs';
import Tab from '@material-ui/core/Tab';
import Typography from '@material-ui/core/Typography';

function TabContainer(props) {
  return (
    <Typography component="div" style={{ padding: 8 * 3 }}>
      {props.children}
    </Typography>
  );
}

TabContainer.propTypes = {
  children: PropTypes.node.isRequired,
};

const styles = theme => ({
  root: {
    flexGrow: 1,
    backgroundColor: theme.palette.background.paper,
  },
});

class TabsWrappedLabel extends React.Component {
  state = {
    value: 'one',
  };

  handleChange = (event, value) => {
    this.setState({ value });
  };

  render() {
    const { classes } = this.props;
    const { value } = this.state;

    return (
      <div className={classes.root}>
        <AppBar position="static">
          <Tabs value={value} onChange={this.handleChange}>
            <Tab value="one" label="New Arrivals in the Longest Text of Nonfiction" />
            <Tab value="two" label="Item Two" />
            <Tab value="three" label="Item Three" />
          </Tabs>
        </AppBar>
        {value === 'one' && <TabContainer>Item One</TabContainer>}
        {value === 'two' && <TabContainer>Item Two</TabContainer>}
        {value === 'three' && <TabContainer>Item Three</TabContainer>}
      </div>
    );
  }
}

TabsWrappedLabel.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(TabsWrappedLabel);
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Icon from '@material-ui/core/Icon';
import Paper from '@material-ui/core/Paper';
import Tabs from '@material-ui/core/Tabs';
import Tab from '@material-ui/core/Tab';

const noop = () => {};

const styles = theme => ({
  root: {
    width: 600,
  },
  appBar: {
    backgroundColor: theme.palette.primary.main,
    color: theme.palette.primary.contrastText,
  },
});

function AdvancedTabs(props) {
  const { classes } = props;

  return (
    <div className={classes.root}>
      <Paper className={classes.appBar}>
        <Tabs onChange={noop} value={0}>
          <Tab label="New Arrivals in the Longest Text of Nonfiction" />
          <Tab label="Item Two" />
          <Tab label="Item Three" />
        </Tabs>
      </Paper>
      <Paper className={classes.appBar}>
        <Tabs onChange={noop} value="two" scrollable scrollButtons="auto">
          <Tab label="Item One" />
          <Tab value="two" label="Item Two" />
          <Tab label="Item Three" />
          <Tab label="Item Four" />
          <Tab label="Item Five" />
          <Tab label="Item Six" />
          <Tab label="Item Seven" />
        </Tabs>
      </Paper>
      <Paper className={classes.root}>
        <Tabs onChange={noop} value={0} scrollable scrollButtons="on" textColor="secondary">
          <Tab label="Item One" icon={<Icon>phone</Icon>} />
          <Tab label="Item Two" icon={<Icon>favorite</Icon>} />
          <Tab label="Item Three" icon={<Icon>person_pin</Icon>} />
          <Tab label="Item Four" icon={<Icon>help</Icon>} />
          <Tab label="Item Five" icon={<Icon>shopping_basket</Icon>} />
          <Tab label="Item Six" icon={<Icon>thumb_down</Icon>} />
          <Tab label="Item Seven" icon={<Icon>thumb_up</Icon>} />
        </Tabs>
      </Paper>
      <Paper className={classes.appBar}>
        <Tabs onChange={noop} value={0} scrollable scrollButtons="off">
          <Tab icon={<Icon>phone</Icon>} />
          <Tab icon={<Icon>favorite</Icon>} />
          <Tab icon={<Icon>person_pin</Icon>} />
          <Tab icon={<Icon>help</Icon>} />
          <Tab icon={<Icon>shopping_basket</Icon>} />
          <Tab icon={<Icon>thumb_down</Icon>} />
          <Tab icon={<Icon>thumb_up</Icon>} />
        </Tabs>
      </Paper>
    </div>
  );
}

AdvancedTabs.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(AdvancedTabs);
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Icon from '@material-ui/core/Icon';
import Paper from '@material-ui/core/Paper';
import Tabs from '@material-ui/core/Tabs';
import Tab from '@material-ui/core/Tab';

const noop = () => {};

const styles = theme => ({
  root: {
    width: 600,
  },
  appBar: {
    backgroundColor: theme.palette.primary.main,
    color: theme.palette.primary.contrastText,
  },
});

function SimpleTabs(props) {
  const { classes } = props;

  return (
    <div className={classes.root}>
      <Paper className={classes.appBar}>
        <Tabs onChange={noop} value={0}>
          <Tab label="Item One" />
          <Tab label="Item Two" />
          <Tab label="Item Three" disabled />
        </Tabs>
      </Paper>
      <Paper className={classes.root}>
        <Tabs onChange={noop} value={1} textColor="secondary" centered>
          <Tab label="Item One" />
          <Tab label="Item Two" />
          <Tab label="Item Three" disabled />
        </Tabs>
      </Paper>
      <Paper>
        <Tabs onChange={noop} value={2} textColor="secondary" variant="fullWidth">
          <Tab label="Item One" />
          <Tab label="Item Two" />
          <Tab label="Item Three" />
        </Tabs>
      </Paper>
      <Paper>
        <Tabs onChange={noop} value={0} textColor="secondary" variant="fullWidth">
          <Tab icon={<Icon>phone</Icon>} />
          <Tab icon={<Icon>favorite</Icon>} />
          <Tab icon={<Icon>person_pin</Icon>} disabled />
        </Tabs>
      </Paper>
      <Paper>
        <Tabs onChange={noop} value={1} variant="fullWidth" textColor="secondary">
          <Tab icon={<Icon>phone</Icon>} label="RECENTS" />
          <Tab icon={<Icon>favorite</Icon>} label="FAVORITES" />
          <Tab icon={<Icon>person_pin</Icon>} label="NEARBY" disabled />
        </Tabs>
      </Paper>
    </div>
  );
}

SimpleTabs.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(SimpleTabs);
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:114:      lineHeight: 1.6,
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:123:      lineHeight: 1.6,
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:150:      lineHeight: 1.6,
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:155:        lineHeight: 'inherit',
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:212:      lineHeight: 1.5,
packages/material-ui-docs/src/MarkdownElement/MarkdownElement.js:228:      lineHeight: 1.6,
packages/material-ui/src/Button/Button.js:14:    lineHeight: 1.75, // To remove with v4.
packages/material-ui/src/GridListTileBar/GridListTileBar.js:49:    lineHeight: '24px',
packages/material-ui/src/GridListTileBar/GridListTileBar.js:57:    lineHeight: 1,
packages/material-ui/src/InputBase/InputBase.js:38:      lineHeight: '1.1875em', // Reset (19px), match the native input line-height
packages/material-ui/src/InputBase/Textarea.js:25:    lineHeight: 'inherit',
packages/material-ui/src/InputBase/Textarea.js:118:    let lineHeight = this.singlelineShadowRef.scrollHeight;
packages/material-ui/src/InputBase/Textarea.js:121:    lineHeight = lineHeight === 0 ? ROWS_HEIGHT : lineHeight;
packages/material-ui/src/InputBase/Textarea.js:132:      newHeight = Math.min(Number(props.rowsMax) * lineHeight, newHeight);
packages/material-ui/src/InputBase/Textarea.js:135:    newHeight = Math.max(newHeight, lineHeight);
packages/material-ui/src/InputBase/Textarea.test.js:89:      const lineHeight = 19;
packages/material-ui/src/InputBase/Textarea.test.js:90:      instance.singlelineShadowRef = { scrollHeight: lineHeight };
packages/material-ui/src/InputBase/Textarea.test.js:91:      instance.shadowRef = { scrollHeight: lineHeight * 5 };
packages/material-ui/src/InputBase/Textarea.test.js:93:      assert.strictEqual(wrapper.state().height, lineHeight * rowsMax);
packages/material-ui/src/ListSubheader/ListSubheader.js:11:    lineHeight: '48px',
packages/material-ui/src/DialogContentText/DialogContentText.js:12:    lineHeight: 1.5,
packages/material-ui/src/FormHelperText/FormHelperText.js:16:    lineHeight: '1em',
packages/material-ui/src/styles/createTypography.js:34:  const buildVariant = (fontWeight, size, lineHeight, letterSpacing, casing) => ({
packages/material-ui/src/styles/createTypography.js:40:    lineHeight,
packages/material-ui/src/OutlinedInput/NotchedOutline.js:34:      lineHeight: '11px',
packages/material-ui/src/Tooltip/Tooltip.js:30:    lineHeight: `${theme.typography.round(14 / 10)}em`,
packages/material-ui/src/Tooltip/Tooltip.js:37:    lineHeight: `${theme.typography.round(16 / 14)}em`,
packages/material-ui/src/CircularProgress/CircularProgress.js:30:    lineHeight: 1, // Keep the progress centered
packages/material-ui/src/FormLabel/FormLabel.js:14:    lineHeight: 1,
3a43aef83 [Button] Fix vertical text alignment by reducing padding (#13931)
6e62caf38 [Typography] Run the e2e tests with the next variant (#13136)
3e4854b39 [core] Move to the packages structure (#11033)

~~~

#### 4. bash

~~~
cd /testbed; git show 91753ee88 --stat; git show 7f79a9aaa --stat -p | head -150; grep -n "tab" -i docs/src/pages/guides/migration-v3/migration-v3.md; sed -n 1,60p test/regressions/index.js; grep -n '"typescript"\|"test' packages/material-ui/package.json; grep -n "lineHeight" -B3 -A3 packages/material-ui/src/Button/Button.js packages/material-ui-lab/src/ToggleButton/*.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
commit 91753ee88980f35f9f31b7519467a38873d2bc34
Author: [author removed]
Date:   Fri Dec 21 19:21:24 2018 +0000

    [Tab] Remove font size change logic (#13969)

    * [Tab] Remove font size change logic

    * Remove unused variable

    * Update tab api documentation

    * try a safer removal plan

 packages/material-ui/src/Tab/Tab.js | 8 ++------
 pages/api/tab.md                    | 2 +-
 2 files changed, 3 insertions(+), 7 deletions(-)
commit 7f79a9aaa28cb0b8327b88683e92e9a48bdddb93
Author: [author removed]
Date:   Mon Oct 29 01:34:27 2018 +0800

    [Tabs] Fix misaligned tab (#13421)

    * [Tabs] Fix misaligned tab

    * green build
---
 packages/material-ui/src/Tab/Tab.js | 36 +++++++++++++++++++++---------------
 1 file changed, 21 insertions(+), 15 deletions(-)

diff --git a/packages/material-ui/src/Tab/Tab.js b/packages/material-ui/src/Tab/Tab.js
index 41b57c7e0..5deea84ba 100644
--- a/packages/material-ui/src/Tab/Tab.js
+++ b/packages/material-ui/src/Tab/Tab.js
@@ -13,8 +13,9 @@ export const styles = theme => ({
   root: {
     ...theme.typography.button,
     maxWidth: 264,
-    position: 'relative',
     minWidth: 72,
+    position: 'relative',
+    boxSizing: 'border-box',
     padding: 0,
     minHeight: 48,
     flexShrink: 0,
@@ -29,6 +30,13 @@ export const styles = theme => ({
   /* Styles applied to the root element if both `icon` and `label` are provided. */
   labelIcon: {
     minHeight: 72,
+    // paddingTop supposed to be 12px
+    // - 3px from the paddingBottom
+    paddingTop: 9,
+    // paddingBottom supposed to be 12px
+    // -3px for line-height of the label
+    // -6px for label padding
+    // = 3px
   },
   /* Styles applied to the root element if `textColor="inherit"`. */
   textColorInherit: {
@@ -146,7 +154,7 @@ class Tab extends React.Component {
   render() {
     const {
       classes,
-      className: classNameProp,
+      className,
       disabled,
       fullWidth,
       icon,
@@ -178,22 +186,20 @@ class Tab extends React.Component {
       );
     }

-    const className = classNames(
-      classes.root,
-      classes[`textColor${capitalize(textColor)}`],
-      {
-        [classes.disabled]: disabled,
-        [classes.selected]: selected,
-        [classes.labelIcon]: icon && label,
-        [classes.fullWidth]: fullWidth,
-      },
-      classNameProp,
-    );
-
     return (
       <ButtonBase
         focusRipple
-        className={className}
+        className={classNames(
+          classes.root,
+          classes[`textColor${capitalize(textColor)}`],
+          {
+            [classes.disabled]: disabled,
+            [classes.selected]: selected,
+            [classes.labelIcon]: icon && label,
+            [classes.fullWidth]: fullWidth,
+          },
+          className,
+        )}
         role="tab"
         aria-selected={selected}
         disabled={disabled}
/usr/bin/grep: docs/src/pages/guides/migration-v3/migration-v3.md: No such file or directory
import React from 'react';
import ReactDOM from 'react-dom';
import vrtest from 'vrtest/client';
import webfontloader from 'webfontloader';
import { createMuiTheme, MuiThemeProvider } from '@material-ui/core/styles';
import TestViewer from './TestViewer';

const theme = createMuiTheme();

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

  // Documentation extension
  'docs-getting-started-page-layout-examples',
  'docs-customization-default-theme',

  // Less important
  'docs-layouts',
  'docs-getting-started-page-layout-examples-album',
  'docs-getting-started-page-layout-examples-blog',
  'docs-getting-started-page-layout-examples-checkout',
  'docs-getting-started-page-layout-examples-dashboard',
  'docs-getting-started-page-layout-examples-pricing',
  'docs-getting-started-page-layout-examples-sign-in',

  // Useless
  'docs-', // Home
  'docs-discover-more-showcase',
  'docs-guides',
  'docs-style-color', // non important demo
  'docs-versions',
];

const blacklistFilename = [
  'docs-demos-grid-list/tileData.png', // no component
  'docs-demos-steppers/SwipeableTextMobileStepper.png', // external img
31:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui/**/*.test.js' --exclude '**/node_modules/**'",
32:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\""
packages/material-ui/src/Button/Button.js-11-export const styles = theme => ({
packages/material-ui/src/Button/Button.js-12-  /* Styles applied to the root element. */
packages/material-ui/src/Button/Button.js-13-  root: {
packages/material-ui/src/Button/Button.js:14:    lineHeight: 1.75, // To remove with v4.
packages/material-ui/src/Button/Button.js-15-    ...theme.typography.button,
packages/material-ui/src/Button/Button.js-16-    boxSizing: 'border-box',
packages/material-ui/src/Button/Button.js-17-    minWidth: 64,

~~~

**Solver note**

~~~
The tab's line height is set at the root, so that's where the fix goes, and `labelIcon`'s paddings need recalculating since they were based on the old value. I'm writing tests first.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tab/Tab.test.js",
 "old": "import Tab from './Tab';\nimport ButtonBase from '../ButtonBase';\nimport Icon from '../Icon';\n",
 "new": "import Tab, { styles } from './Tab';\nimport ButtonBase from '../ButtonBase';\nimport Icon from '../Icon';\nimport { createMuiTheme } from '../styles';\n"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui/src/Tab/Tab.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tab/Tab.test.js",
 "old": "  it('should have a ref on label property', () => {",
 "new": "  describe('line height', () => {\n    const theme = createMuiTheme();\n    const { root, labelIcon, labelContainer } = styles(theme);\n    const labelPadding = parseInt(labelContainer.padding, 10);\n\n    it('should fit a label of two lines in the minimum height', () => {\n      // 14px is the largest default font size of the label.\n      const height = 2 * 14 * root.lineHeight + 2 * labelPadding;\n      assert.strictEqual(height <= root.minHeight, true, `${height}px is too high`);\n    });\n\n    it('should keep the other button typography styles', () => {\n      const { lineHeight, fontSize, ...button } = theme.typography.button;\n      assert.include(root, { ...button, fontSize });\n    });\n\n    it('should keep 12px around an icon and a label', () => {\n      assert.strictEqual(labelIcon.paddingTop, 12);\n      assert.strictEqual(labelIcon.paddingBottom + labelPadding, 12);\n      const height = 12 + 24 + labelPadding + 14 * root.lineHeight + 12;\n      assert.strictEqual(height <= labelIcon.minHeight, true, `${height}px is too high`);\n    });\n  });\n\n  it('should have a ref on label property', () => {"
}
~~~

#### 7. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Tab/Tab.test.js 2>&1 | tail -60
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/Tab/Tab.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
exit code 124 (went idle without ending and was stopped), 70.6s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․!․!

  14 passing (394ms)
  2 failing

  1) <Tab />
       line height
         should fit a label of two lines in the minimum height:

      61px is too high
      + expected - actual

      -false
      +true

      at Context.strictEqual (packages/material-ui/src/Tab/Tab.test.js:153:14)
      at processImmediate (node:internal/timers:466:21)

  2) <Tab />
       line height
         should keep 12px around an icon and a label:

      AssertionError: expected 9 to equal 12
      + expected - actual

      -9
      +12

      at Context.strictEqual (packages/material-ui/src/Tab/Tab.test.js:162:14)
      at processImmediate (node:internal/timers:466:21)



Terminated

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
Both failures come from the issue: a two-line label needs 61px in a 48px tab. Now the source, plus the two demo themes that relied on the old metrics.
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tab/Tab.js",
 "old": "    ...theme.typography.button,\n    maxWidth: 264,",
 "new": "    ...theme.typography.button,\n    lineHeight: 1.25, // Two lines of label fit in the minHeight.\n    maxWidth: 264,"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/Tab/Tab.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Tab/Tab.js",
 "old": "    // paddingTop supposed to be 12px\n    // - 3px from the paddingBottom\n    paddingTop: 9,\n    // paddingBottom supposed to be 12px\n    // -3px for line-height of the label\n    // -6px for label padding\n    // = 3px\n  },",
 "new": "    paddingTop: 12,\n    // paddingBottom supposed to be 12px\n    // -6px for label padding\n    // = 6px\n    paddingBottom: 6,\n  },"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/Tab/Tab.js (1 replacement(s)).
~~~

#### 10. bash

~~~
cd /testbed; grep -rn "paddingTop: 0" docs/src/pages/premium-themes; ls docs/src/pages/premium-themes/*/theme/*/components/tabs* ; grep -rln "labelIcon" docs packages --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build
~~~

**Result 10**

~~~
exit code 0, 0.4s
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js:38:      paddingTop: 0,
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/appBar.js:7:          paddingTop: 0,
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/list.js:68:      paddingTop: 0,
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js
docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
packages/material-ui/src/Tab/Tab.test.js
packages/material-ui/src/Tab/Tab.js
packages/material-ui/src/Tab/Tab.d.ts

~~~

#### 11. edit

~~~
{
 "path": "/testbed/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js",
 "old": "      paddingTop: 0,\n",
 "new": "      paddingTop: 0,\n      paddingBottom: 0,\n"
}
~~~

**Result 11**

~~~
Edited /testbed/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js",
 "old": "    root: {\n      minHeight: 53,",
 "new": "    root: {\n      lineHeight: 1.75,\n      minHeight: 53,"
}
~~~

**Result 12**

~~~
Edited /testbed/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js (1 replacement(s)).
~~~

#### 13. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tab/Tab.test.js packages/material-ui/src/Tabs/*.test.js 2>&1 | tail -30; npx eslint packages/material-ui/src/Tab docs/src/pages/premium-themes/{instapaper,tweeper}/theme; git diff -- packages docs
~~~

**Result 13**

~~~
exit code 0, 14.9s
     Error: Method “instance” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:321:21)
      at Context.instance (packages/material-ui/src/Tabs/Tabs.test.js:292:35)
      at processImmediate (node:internal/timers:466:21)

  11) <Tabs />
       prop: onChange
         should call onChange when clicking:
     Error: Method “simulate” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.simulate (node_modules/enzyme/build/ReactWrapper.js:932:21)
      at Context.simulate (packages/material-ui/src/Tabs/Tabs.test.js:342:10)
      at processImmediate (node:internal/timers:466:21)

  12) <Tabs />
       prop: variant="scrollable"
         should get a scrollbar size listener:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Tabs/Tabs.test.js:396:14)
      at processImmediate (node:internal/timers:466:21)



diff --git a/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js b/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
index 51472c3b7..6fded2a55 100644
--- a/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
+++ b/docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
@@ -36,6 +36,7 @@ export default ({ attach, theme, nest, ICON, TAB }) => ({
     labelIcon: {
       minHeight: 53,
       paddingTop: 0,
+      paddingBottom: 0,
       '& .MuiTab-wrapper': {
         flexDirection: 'row',
       },
diff --git a/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js b/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js
index fc53fbb10..f97be791a 100644
--- a/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js
+++ b/docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js
@@ -14,6 +14,7 @@ export default ({ theme, attach, nest, ICON, TABS, TAB }) => ({
   },
   MuiTab: {
     root: {
+      lineHeight: 1.75,
       minHeight: 53,
       minWidth: 0,
       [theme.breakpoints.up('md')]: {
diff --git a/packages/material-ui/src/Tab/Tab.js b/packages/material-ui/src/Tab/Tab.js
index 225674eb5..48e3dcead 100644
--- a/packages/material-ui/src/Tab/Tab.js
+++ b/packages/material-ui/src/Tab/Tab.js
@@ -12,6 +12,7 @@ export const styles = theme => ({
   /* Styles applied to the root element. */
   root: {
     ...theme.typography.button,
+    lineHeight: 1.25, // Two lines of label fit in the minHeight.
     maxWidth: 264,
     minWidth: 72,
     position: 'relative',
@@ -30,13 +31,11 @@ export const styles = theme => ({
   /* Styles applied to the root element if both `icon` and `label` are provided. */
   labelIcon: {
     minHeight: 72,
-    // paddingTop supposed to be 12px
-    // - 3px from the paddingBottom
-    paddingTop: 9,
+    paddingTop: 12,
     // paddingBottom supposed to be 12px
-    // -3px for line-height of the label
     // -6px for label padding
-    // = 3px
+    // = 6px
+    paddingBottom: 6,
   },
   /* Styles applied to the root element if `textColor="inherit"`. */
   textColorInherit: {
diff --git a/packages/material-ui/src/Tab/Tab.test.js b/packages/material-ui/src/Tab/Tab.test.js
index 5f743d2fb..748d9b331 100644
--- a/packages/material-ui/src/Tab/Tab.test.js
+++ b/packages/material-ui/src/Tab/Tab.test.js
@@ -2,9 +2,10 @@ import React from 'react';
 import { assert } from 'chai';
 import { spy, stub } from 'sinon';
 import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
-import Tab from './Tab';
+import Tab, { styles } from './Tab';
 import ButtonBase from '../ButtonBase';
 import Icon from '../Icon';
+import { createMuiTheme } from '../styles';

 describe('<Tab />', () => {
   let shallow;
@@ -141,6 +142,30 @@ describe('<Tab />', () => {
     });
   });

+  describe('line height', () => {
+    const theme = createMuiTheme();
+    const { root, labelIcon, labelContainer } = styles(theme);
+    const labelPadding = parseInt(labelContainer.padding, 10);
+
+    it('should fit a label of two lines in the minimum height', () => {
+      // 14px is the largest default font size of the label.
+      const height = 2 * 14 * root.lineHeight + 2 * labelPadding;
+      assert.strictEqual(height <= root.minHeight, true, `${height}px is too high`);
+    });
+
+    it('should keep the other button typography styles', () => {
+      const { lineHeight, fontSize, ...button } = theme.typography.button;
+      assert.include(root, { ...button, fontSize });
+    });
+
+    it('should keep 12px around an icon and a label', () => {
+      assert.strictEqual(labelIcon.paddingTop, 12);
+      assert.strictEqual(labelIcon.paddingBottom + labelPadding, 12);
+      const height = 12 + 24 + labelPadding + 14 * root.lineHeight + 12;
+      assert.strictEqual(height <= labelIcon.minHeight, true, `${height}px is too high`);
+    });
+  });
+
   it('should have a ref on label property', () => {
     const TabNaked = unwrap(Tab);
     const instance = mount(

~~~

**Assistant**

~~~
The Tab tests pass, but `Tabs.test.js` has failures. I'll check whether they also occur on an untouched copy of HEAD.
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tabs/*.test.js > /tmp/new.txt 2>&1; mkdir -p /tmp/base && git archive HEAD | tar x -C /tmp/base; ln -s /testbed/node_modules /tmp/base/node_modules; [ -d packages/material-ui/node_modules ] && ln -s /testbed/packages/material-ui/node_modules /tmp/base/packages/material-ui/node_modules; cp package.json /tmp/base/; cd /tmp/base; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tabs/*.test.js > /tmp/old.txt 2>&1; grep -E \"passing|failing|Error:\" /tmp/new.txt | sort | uniq -c; echo ---; grep -E \"passing|failing|Error:\" /tmp/old.txt | sort | uniq -c; cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tab/Tab.test.js 2>&1 | tail -5; npx prettier --list-different packages/material-ui/src/Tab/Tab.js packages/material-ui/src/Tab/Tab.test.js; rm -rf /tmp/base; git status --short",
 "timeout_s": 200
}
~~~

**Result 14**

~~~
exit code 0, 20.4s
     10      TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      1      TypeError: Cannot read properties of undefined (reading 'unmount')
      1      TypeError: performance.mark is not a function
      1   12 failing
      1   34 passing (536ms)
---
     10      TypeError: Cannot read properties of null (reading '_reactInternalFiber')
      1      TypeError: Cannot read properties of undefined (reading 'unmount')
      1      TypeError: performance.mark is not a function
      1   12 failing
      1   34 passing (265ms)

  ․․․․․․․․․․․․․․․․

  16 passing (304ms)

 M docs/src/pages/premium-themes/instapaper/theme/instapaper/components/tabs.js
 M docs/src/pages/premium-themes/tweeper/theme/tweeper/components/tabs.js
 M package.json
 M packages/material-ui/src/Tab/Tab.js
 M packages/material-ui/src/Tab/Tab.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Two-line tab labels now use a line height of `1.25` instead of the `1.75` they inherited from the button typography. By my calculation, two lines plus padding take about 47px, so they fit the tab's 48px minimum height (it was 61px before). I haven't checked this in a browser: the visual regression suite wasn't run.

**In `Tab.js`:**
- **Line height:** it's set on the tab's root style, so a theme can still override it there.
- **Tabs with an icon and a label:** their padding had been worked out from the old line height. It now gives the 12px above and below that the code comments ask for. The icon and label sit about 1–2px closer together vertically.

**Demo themes:** I adjusted two that relied on the old values.
- **Instapaper:** resets the new bottom padding.
- **Tweeper:** keeps `1.75`, so its hover background still fills the tab.

**Tests:** all 16 tests in `Tab.test.js` pass, including three I added for the line height and icon padding. ESLint is clean on the files I changed. `Tabs.test.js` has 12 failures, with the same counts and error types on a clean copy of the original code. They're errors like `performance.mark is not a function`, which look like a problem with the test environment.

**For custom themes:**
- Setting `typography.button.lineHeight` no longer affects tabs; use `overrides.MuiTab.root.lineHeight` instead.
- Themes that override only `paddingTop` on `labelIcon` may also need to set `paddingBottom`.

No class names, props or types changed, so the `.d.ts` file and API docs stay as they are.
~~~

Session completed.
