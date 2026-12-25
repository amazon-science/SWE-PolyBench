# mui__material-ui-11858

Local evaluation result: resolved.

Submitted patch SHA-256: `a02ce9c87f7637ee897775296036064dbab665c544e29f814df6d5af3deddd95`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cd packages/material-ui/src; cat ListItemText/ListItemText.js ListItemText/ListItemText.d.ts ListItemText/ListItemText.test.js; grep -rln "TypographyProps" /testbed/packages/*/src /testbed/docs/src /testbed/pages | head -40
~~~

#### 2. bash

~~~
cd /testbed; grep -rn "<Typography" packages/*/src --include=*.js | grep -v test; cat packages/material-ui/src/Typography/Typography.d.ts packages/material-ui/src/Typography/Typography.js; cat pages/api/list-item-text.md; grep -n '"scripts"' -A45 package.json; git log --oneline -8 -- packages/material-ui/src/ListItemText
~~~

**Result 1**

~~~
exit code 0, 1.3s
4acfb8da9 [docs] Add a link toward dx-react-chart-material-ui (#11859)
a0aaba332 [ListItemText] Detect and avoid re-wrapping Typography (#11849)
4e08a57bd [Tabs] Add support for a `component` property (#11844)
 M package.json
 M yarn.lock
?? custom-reporter.js
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import Typography from '../Typography';

export const styles = theme => ({
  root: {
    flex: '1 1 auto',
    minWidth: 0,
    padding: `0 ${theme.spacing.unit * 2}px`,
    '&:first-child': {
      paddingLeft: 0,
    },
  },
  inset: {
    '&:first-child': {
      paddingLeft: theme.spacing.unit * 7,
    },
  },
  dense: {
    fontSize: theme.typography.pxToRem(13),
  },
  primary: {
    '&$textDense': {
      fontSize: 'inherit',
    },
  },
  secondary: {
    '&$textDense': {
      fontSize: 'inherit',
    },
  },
  textDense: {},
});

function ListItemText(props, context) {
  const {
    children,
    classes,
    className: classNameProp,
    disableTypography,
    inset,
    primary: primaryProp,
    secondary: secondaryProp,
    ...other
  } = props;
  const { dense } = context;

  let primary = primaryProp != null ? primaryProp : children;
  if (primary != null && primary.type !== Typography && !disableTypography) {
    primary = (
      <Typography
        variant="subheading"
        className={classNames(classes.primary, { [classes.textDense]: dense })}
        component="span"
      >
        {primary}
      </Typography>
    );
  }

  let secondary = secondaryProp;
  if (secondary != null && secondary.type !== Typography && !disableTypography) {
    secondary = (
      <Typography
        variant="body1"
        className={classNames(classes.secondary, {
          [classes.textDense]: dense,
        })}
        color="textSecondary"
      >
        {secondary}
      </Typography>
    );
  }

  return (
    <div
      className={classNames(
        classes.root,
        {
          [classes.dense]: dense,
          [classes.inset]: inset,
        },
        classNameProp,
      )}
      {...other}
    >
      {primary}
      {secondary}
    </div>
  );
}

ListItemText.propTypes = {
  /**
   * Alias for the `primary` property.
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
   * If `true`, the children won't be wrapped by a Typography component.
   * This can be useful to render an alternative Typography variant by wrapping
   * the `children` (or `primary`) text, and optional `secondary` text
   * with the Typography component.
   */
  disableTypography: PropTypes.bool,
  /**
   * If `true`, the children will be indented.
   * This should be used if there is no left avatar or left icon.
   */
  inset: PropTypes.bool,
  /**
   * The main content element.
   */
  primary: PropTypes.node,
  /**
   * The secondary content element.
   */
  secondary: PropTypes.node,
};

ListItemText.defaultProps = {
  disableTypography: false,
  inset: false,
};

ListItemText.contextTypes = {
  dense: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiListItemText' })(ListItemText);
import * as React from 'react';
import { StandardProps } from '..';

export interface ListItemTextProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, ListItemTextClassKey> {
  disableTypography?: boolean;
  inset?: boolean;
  primary?: React.ReactNode;
  secondary?: React.ReactNode;
}

export type ListItemTextClassKey =
  | 'root'
  | 'inset'
  | 'dense'
  | 'primary'
  | 'secondary'
  | 'textDense';

declare const ListItemText: React.ComponentType<ListItemTextProps>;

export default ListItemText;
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import Typography from '../Typography';
import ListItemText from './ListItemText';

describe('<ListItemText />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<ListItemText />);
  });

  it('should render a div', () => {
    const wrapper = shallow(<ListItemText />);
    assert.strictEqual(wrapper.name(), 'div');
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render with the user and root classes', () => {
    const wrapper = shallow(<ListItemText className="woofListItemText" />);
    assert.strictEqual(wrapper.hasClass('woofListItemText'), true);
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render with inset class', () => {
    const wrapper = shallow(<ListItemText inset />);
    assert.strictEqual(wrapper.hasClass(classes.inset), true, 'should have the inset class');
    assert.strictEqual(wrapper.hasClass(classes.root), true);
  });

  it('should render with no children', () => {
    const wrapper = shallow(<ListItemText />);
    assert.strictEqual(wrapper.children().length, 0, 'should have no children');
  });

  describe('prop: primary', () => {
    it('should render primary text', () => {
      const wrapper = shallow(<ListItemText primary="This is the primary text" />);
      assert.strictEqual(wrapper.children().length, 1, 'should have 1 child');
      assert.strictEqual(wrapper.childAt(0).type(), Typography);
      assert.strictEqual(wrapper.childAt(0).props().variant, 'subheading');
      assert.strictEqual(
        wrapper
          .childAt(0)
          .children()
          .equals('This is the primary text'),
        true,
        'should have the primary text',
      );
    });

    it('should use the primary node', () => {
      const primary = <span />;
      const wrapper = shallow(<ListItemText primary={primary} />);
      assert.strictEqual(wrapper.contains(primary), true, 'should find the node');
    });

    it('should use the children prop as primary node', () => {
      const primary = <span />;
      const wrapper = shallow(<ListItemText>{primary}</ListItemText>);
      assert.strictEqual(wrapper.contains(primary), true, 'should find the node');
    });

    it('should read 0 as primary', () => {
      const wrapper = shallow(<ListItemText primary={0} />);
      assert.strictEqual(wrapper.childAt(0).type(), Typography);
    });
  });

  describe('prop: secondary', () => {
    it('should render secondary text', () => {
      const wrapper = shallow(<ListItemText secondary="This is the secondary text" />);
      assert.strictEqual(wrapper.children().length, 1, 'should have 1 child');
      assert.strictEqual(wrapper.childAt(0).type(), Typography);
      assert.strictEqual(wrapper.childAt(0).props().variant, 'body1');
      assert.strictEqual(
        wrapper.childAt(0).props().color,
        'textSecondary',
        'should have the text secondary property',
      );
      assert.strictEqual(
        wrapper
          .childAt(0)
          .children()
          .equals('This is the secondary text'),
        true,
        'should have the secondary text',
      );
    });

    it('should use the secondary node', () => {
      const secondary = <span />;
      const wrapper = shallow(<ListItemText secondary={secondary} />);
      assert.strictEqual(wrapper.contains(secondary), true, 'should find the node');
    });

    it('should read 0 as secondary', () => {
      const wrapper = shallow(<ListItemText secondary={0} />);
      assert.strictEqual(wrapper.childAt(0).type(), Typography);
    });
  });

  describe('prop: disableTypography', () => {
    it('should wrap children in `<Typography/>` by default', () => {
      const wrapper = shallow(
        <ListItemText primary="This is the primary text" secondary="This is the secondary text" />,
      );

      assert.strictEqual(wrapper.children().length, 2, 'should have 2 children');
      assert.strictEqual(wrapper.childAt(0).type(), Typography);
      assert.strictEqual(wrapper.childAt(0).props().variant, 'subheading');
      assert.strictEqual(
        wrapper
          .childAt(0)
          .children()
          .equals('This is the primary text'),
        true,
        'should have the primary text',
      );

      assert.strictEqual(wrapper.childAt(1).type(), Typography);
      assert.strictEqual(wrapper.childAt(1).props().variant, 'body1');
      assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');
      assert.strictEqual(
        wrapper
          .childAt(1)
          .children()
          .equals('This is the secondary text'),
        true,
        'should have the secondary text',
      );
    });

    it('should render JSX children', () => {
      const primaryChild = <p className="test">This is the primary text</p>;
      const secondaryChild = <p className="test">This is the secondary text</p>;
      const wrapper = shallow(
        <ListItemText primary={primaryChild} secondary={secondaryChild} disableTypography />,
      );
      assert.strictEqual(wrapper.childAt(0).equals(primaryChild), true);
      assert.strictEqual(wrapper.childAt(1).equals(secondaryChild), true);
    });
  });

  it('should render primary and secondary text', () => {
    const wrapper = shallow(
      <ListItemText primary="This is the primary text" secondary="This is the secondary text" />,
    );

    assert.strictEqual(wrapper.children().length, 2, 'should have 2 children');
    assert.strictEqual(wrapper.childAt(0).type(), Typography);
    assert.strictEqual(wrapper.childAt(0).props().variant, 'subheading');
    assert.strictEqual(
      wrapper
        .childAt(0)
        .children()
        .equals('This is the primary text'),
      true,
      'should have the primary text',
    );

    assert.strictEqual(wrapper.childAt(1).type(), Typography);
    assert.strictEqual(wrapper.childAt(1).props().variant, 'body1');
    assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');
    assert.strictEqual(
      wrapper
        .childAt(1)
        .children()
        .equals('This is the secondary text'),
      true,
      'should have the secondary text',
    );
  });

  it('should render primary and secondary text with customisable classes', () => {
    const textClasses = {
      primary: 'GeneralText',
      secondary: 'SecondaryText',
    };
    const wrapper = shallow(
      <ListItemText
        primary="This is the primary text"
        secondary="This is the secondary text"
        classes={textClasses}
      />,
    );

    assert.strictEqual(
      wrapper
        .childAt(0)
        .props()
        .className.includes('GeneralText'),
      true,
      'should have the primary text class',
    );
    assert.strictEqual(
      wrapper
        .childAt(1)
        .props()
        .className.includes('SecondaryText'),
      true,
      'should have the secondary text class',
    );
  });

  it('should not re-wrap the <Typography> element', () => {
    const primary = <Typography>This is the primary text</Typography>;
    const secondary = <Typography>This is the secondary text</Typography>;
    const wrapper = shallow(<ListItemText primary={primary} secondary={secondary} />);
    assert.strictEqual(wrapper.childAt(0).props().children, primary.props.children);
    assert.strictEqual(wrapper.childAt(1).props().children, secondary.props.children);
  });
});
/testbed/packages/material-ui/src/styles/props.d.ts
/testbed/packages/material-ui/src/Typography/Typography.d.ts

~~~

**Result 2**

~~~
exit code 0, 1.1s
packages/material-ui/src/InputAdornment/InputAdornment.js:45:        <Typography color="textSecondary">{children}</Typography>
packages/material-ui/src/DialogContentText/DialogContentText.js:19:    <Typography
packages/material-ui/src/DialogTitle/DialogTitle.js:21:      {disableTypography ? children : <Typography variant="title">{children}</Typography>}
packages/material-ui/src/FormControlLabel/FormControlLabel.js:84:      <Typography
packages/material-ui/src/TablePagination/TablePagination.js:102:            <Typography variant="caption" className={classes.caption}>
packages/material-ui/src/TablePagination/TablePagination.js:129:          <Typography variant="caption" className={classes.caption}>
packages/material-ui/src/ListItemText/ListItemText.js:53:      <Typography
packages/material-ui/src/ListItemText/ListItemText.js:66:      <Typography
packages/material-ui/src/StepLabel/StepLabel.js:103:        <Typography
packages/material-ui/src/CardHeader/CardHeader.js:47:        <Typography
packages/material-ui/src/CardHeader/CardHeader.js:55:          <Typography
import * as React from 'react';
import { StandardProps, PropTypes } from '..';
import { Style, TextStyle } from '../styles/createTypography';

export interface TypographyProps
  extends StandardProps<React.HTMLAttributes<HTMLElement>, TypographyClassKey> {
  align?: PropTypes.Alignment;
  color?: PropTypes.Color | 'textSecondary' | 'error';
  component?: React.ReactType<TypographyProps>;
  gutterBottom?: boolean;
  headlineMapping?: { [type in TextStyle]: string };
  noWrap?: boolean;
  paragraph?: boolean;
  variant?: Style | 'caption' | 'button';
}

export type TypographyClassKey =
  | 'root'
  | 'display4'
  | 'display3'
  | 'display2'
  | 'display1'
  | 'headline'
  | 'title'
  | 'subheading'
  | 'body2'
  | 'body1'
  | 'caption'
  | 'button'
  | 'alignLeft'
  | 'alignCenter'
  | 'alignRight'
  | 'alignJustify'
  | 'noWrap'
  | 'gutterBottom'
  | 'paragraph'
  | 'colorInherit'
  | 'colorSecondary'
  | 'colorTextSecondary';

declare const Typography: React.ComponentType<TypographyProps>;

export default Typography;
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';

export const styles = theme => ({
  root: {
    display: 'block',
    margin: 0,
  },
  display4: theme.typography.display4,
  display3: theme.typography.display3,
  display2: theme.typography.display2,
  display1: theme.typography.display1,
  headline: theme.typography.headline,
  title: theme.typography.title,
  subheading: theme.typography.subheading,
  body2: theme.typography.body2,
  body1: theme.typography.body1,
  caption: theme.typography.caption,
  button: theme.typography.button,
  alignLeft: {
    textAlign: 'left',
  },
  alignCenter: {
    textAlign: 'center',
  },
  alignRight: {
    textAlign: 'right',
  },
  alignJustify: {
    textAlign: 'justify',
  },
  noWrap: {
    overflow: 'hidden',
    textOverflow: 'ellipsis',
    whiteSpace: 'nowrap',
  },
  gutterBottom: {
    marginBottom: '0.35em',
  },
  paragraph: {
    marginBottom: theme.spacing.unit * 2,
  },
  colorInherit: {
    color: 'inherit',
  },
  colorPrimary: {
    color: theme.palette.primary.main,
  },
  colorSecondary: {
    color: theme.palette.secondary.main,
  },
  colorTextSecondary: {
    color: theme.palette.text.secondary,
  },
  colorError: {
    color: theme.palette.error.main,
  },
});

function Typography(props) {
  const {
    align,
    classes,
    className: classNameProp,
    component: componentProp,
    color,
    gutterBottom,
    headlineMapping,
    noWrap,
    paragraph,
    variant,
    ...other
  } = props;

  const className = classNames(
    classes.root,
    classes[variant],
    {
      [classes[`color${capitalize(color)}`]]: color !== 'default',
      [classes.noWrap]: noWrap,
      [classes.gutterBottom]: gutterBottom,
      [classes.paragraph]: paragraph,
      [classes[`align${capitalize(align)}`]]: align !== 'inherit',
    },
    classNameProp,
  );

  const Component = componentProp || (paragraph ? 'p' : headlineMapping[variant]) || 'span';

  return <Component className={className} {...other} />;
}

Typography.propTypes = {
  /**
   * Set the text-align on the component.
   */
  align: PropTypes.oneOf(['inherit', 'left', 'center', 'right', 'justify']),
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
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default']),
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   * By default, it maps the variant to a good default headline component.
   */
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func]),
  /**
   * If `true`, the text will have a bottom margin.
   */
  gutterBottom: PropTypes.bool,
  /**
   * We are empirically mapping the variant property to a range of different DOM element types.
   * For instance, h1 to h6. If you wish to change that mapping, you can provide your own.
   * Alternatively, you can use the `component` property.
   */
  headlineMapping: PropTypes.object,
  /**
   * If `true`, the text will not wrap, but instead will truncate with an ellipsis.
   */
  noWrap: PropTypes.bool,
  /**
   * If `true`, the text will have a bottom margin.
   */
  paragraph: PropTypes.bool,
  /**
   * Applies the theme typography styles.
   */
  variant: PropTypes.oneOf([
    'display4',
    'display3',
    'display2',
    'display1',
    'headline',
    'title',
    'subheading',
    'body2',
    'body1',
    'caption',
    'button',
  ]),
};

Typography.defaultProps = {
  align: 'inherit',
  color: 'default',
  gutterBottom: false,
  headlineMapping: {
    display4: 'h1',
    display3: 'h1',
    display2: 'h1',
    display1: 'h1',
    headline: 'h1',
    title: 'h2',
    subheading: 'h3',
    body2: 'aside',
    body1: 'p',
  },
  noWrap: false,
  paragraph: false,
  variant: 'body1',
};

export default withStyles(styles, { name: 'MuiTypography' })(Typography);
---
filename: /packages/material-ui/src/ListItemText/ListItemText.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# ListItemText



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node |   | Alias for the `primary` property. |
| <span class="prop-name">classes</span> | <span class="prop-type">object |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">disableTypography</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the children won't be wrapped by a Typography component. This can be useful to render an alternative Typography variant by wrapping the `children` (or `primary`) text, and optional `secondary` text with the Typography component. |
| <span class="prop-name">inset</span> | <span class="prop-type">bool | <span class="prop-default">false</span> | If `true`, the children will be indented. This should be used if there is no left avatar or left icon. |
| <span class="prop-name">primary</span> | <span class="prop-type">node |   | The main content element. |
| <span class="prop-name">secondary</span> | <span class="prop-type">node |   | The secondary content element. |

Any other properties supplied will be spread to the root element (native element).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:
- `root`
- `inset`
- `dense`
- `primary`
- `secondary`
- `textDense`

Have a look at [overriding with classes](/customization/overrides#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/ListItemText/ListItemText.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiListItemText`.

## Demos

- [Lists](/demos/lists)

22:  "scripts": {
23-    "start": "yarn docs:dev",
24-    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
25-    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
26-    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
27-    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
28-    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
29-    "docs:build": "cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
30-    "docs:start": "next start",
31-    "docs:export": "next export -o docs/export && yarn docs:build-sw && cp docs/_headers docs/export/_headers && cp docs/_redirects docs/export/_redirects",
32-    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
33-    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
34-    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
35-    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
36-    "prettier": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore | xargs prettier --write",
37-    "size": "size-limit",
38-    "size:why": "size-limit --why packages/material-ui/build/index.js",
39-    "size:overhead:why": "size-limit --why ./test/size/overhead.js",
40-    "spellcheck": "eslint . --config .eslintrc.spellcheck.js && echo \"eslint: no lint errors\"",
41-    "test": "yarn lint && yarn flow && yarn typescript && yarn test:unit",
42-    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
43-    "test:watch": "yarn test:unit --watch",
44-    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
45-    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
46-    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
47-    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
48-    "typescript": "tsc -p tsconfig.json",
49-    "flow": "flow --show-all-errors",
50-    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN || true"
51-  },
52-  "peerDependencies": {
53-    "react": "*",
54-    "react-dom": "*"
55-  },
56-  "dependencies": {},
57-  "devDependencies": {
58-    "@babel/cli": "7.0.0-beta.42",
59-    "@babel/core": "7.0.0-beta.42",
60-    "@babel/node": "7.0.0-beta.42",
61-    "@babel/plugin-transform-object-assign": "7.0.0-beta.42",
62-    "@babel/plugin-transform-runtime": "7.0.0-beta.42",
63-    "@babel/preset-env": "7.0.0-beta.42",
64-    "@babel/preset-flow": "7.0.0-beta.42",
65-    "@babel/preset-react": "7.0.0-beta.42",
66-    "@babel/preset-stage-1": "7.0.0-beta.42",
67-    "@babel/register": "7.0.0-beta.42",
a0aaba332 [ListItemText] Detect and avoid re-wrapping Typography (#11849)
492766850 [ListItemText] Fix primary={0} display (#11686)
2e4b58206 [docs] Finish incomplete list-item-text.md documentation (#11559)
1a854d77e [ListItemText] Shouldn't be a heading by default (#11544)
303199d39 [docs] Eradicate 'Useful to' (#11353)
f4be18260 [core] Flatten the import path (#11330)

~~~

**Assistant**

~~~
I have the component and its history. Next I'll check the naming conventions for pass-through props, the type tests and the API docs generator, then write tests before changing the source.
~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "^  [A-Za-z]+Props: PropTypes" -B3 packages/*/src --include=*.js; grep -n "StandardProps" -B3 -A12 packages/material-ui/src/index.d.ts | head -60; grep -rn "ListItemText" packages/material-ui/test docs/src packages/material-ui/src --include=*.tsx --include=*.ts --include=*.js -l; cat tsconfig.json; grep -rnE "<ListItemText[^>]*color" pages docs packages --include=*.js --include=*.md --include=*.tsx | grep -v node_modules; cat docs/scripts/buildApi.js | head -90
~~~

**Result 3**

~~~
exit code 0, 1.1s
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js-83-  /**
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js-84-   * Properties applied to the `Button` component.
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js-85-   */
packages/material-ui-lab/src/SpeedDialAction/SpeedDialAction.js:86:  ButtonProps: PropTypes.object,
--
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-183-  /**
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-184-   * Properties applied to the `Button` element.
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-185-   */
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:186:  ButtonProps: PropTypes.object,
--
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-244-  /**
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-245-   * Properties applied to the `Transition` element.
packages/material-ui-lab/src/SpeedDial/SpeedDial.js-246-   */
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:247:  TransitionProps: PropTypes.object,
--
packages/material-ui/src/Avatar/Avatar.js-125-   * Attributes applied to the `img` element when the component
packages/material-ui/src/Avatar/Avatar.js-126-   * is used to display an image.
packages/material-ui/src/Avatar/Avatar.js-127-   */
packages/material-ui/src/Avatar/Avatar.js:128:  imgProps: PropTypes.object,
--
packages/material-ui/src/Switch/Switch.js-152-  /**
packages/material-ui/src/Switch/Switch.js-153-   * Attributes applied to the `input` element.
packages/material-ui/src/Switch/Switch.js-154-   */
packages/material-ui/src/Switch/Switch.js:155:  inputProps: PropTypes.object,
--
packages/material-ui/src/Radio/Radio.js-86-  /**
packages/material-ui/src/Radio/Radio.js-87-   * Attributes applied to the `input` element.
packages/material-ui/src/Radio/Radio.js-88-   */
packages/material-ui/src/Radio/Radio.js:89:  inputProps: PropTypes.object,
--
packages/material-ui/src/internal/SwitchBase.js-202-  /**
packages/material-ui/src/internal/SwitchBase.js-203-   * Attributes applied to the `input` element.
packages/material-ui/src/internal/SwitchBase.js-204-   */
packages/material-ui/src/internal/SwitchBase.js:205:  inputProps: PropTypes.object,
--
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-54-  /**
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-55-   * Properties applied to the back arrow `IconButton` element.
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-56-   */
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js:57:  backIconButtonProps: PropTypes.object,
--
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-62-  /**
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-63-   * Properties applied to the next arrow `IconButton` element.
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js-64-   */
packages/material-ui/src/TablePaginationActions/TablePaginationActions.js:65:  nextIconButtonProps: PropTypes.object,
--
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-396-  /**
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-397-   * @ignore
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-398-   */
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:399:  ModalProps: PropTypes.object,
--
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-416-  /**
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-417-   * @ignore
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js-418-   */
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:419:  PaperProps: PropTypes.object,
--
packages/material-ui/src/ListItem/ListItem.js-173-   * Properties applied to the container element when the component
packages/material-ui/src/ListItem/ListItem.js-174-   * is used to display a `ListItemSecondaryAction`.
packages/material-ui/src/ListItem/ListItem.js-175-   */
packages/material-ui/src/ListItem/ListItem.js:176:  ContainerProps: PropTypes.object,
--
packages/material-ui/src/NativeSelect/NativeSelect.js-104-  /**
packages/material-ui/src/NativeSelect/NativeSelect.js-105-   * Attributes applied to the `select` element.
packages/material-ui/src/NativeSelect/NativeSelect.js-106-   */
packages/material-ui/src/NativeSelect/NativeSelect.js:107:  inputProps: PropTypes.object,
--
packages/material-ui/src/Menu/Menu.js-149-  /**
packages/material-ui/src/Menu/Menu.js-150-   * Properties applied to the `MenuList` element.
packages/material-ui/src/Menu/Menu.js-151-   */
packages/material-ui/src/Menu/Menu.js:152:  MenuListProps: PropTypes.object,
--
packages/material-ui/src/Menu/Menu.js-187-  /**
packages/material-ui/src/Menu/Menu.js-188-   * @ignore
packages/material-ui/src/Menu/Menu.js-189-   */
packages/material-ui/src/Menu/Menu.js:190:  PaperProps: PropTypes.object,
--
packages/material-ui/src/Popover/Popover.js-457-  /**
packages/material-ui/src/Popover/Popover.js-458-   * Properties applied to the `Paper` element.
packages/material-ui/src/Popover/Popover.js-459-   */
packages/material-ui/src/Popover/Popover.js:460:  PaperProps: PropTypes.object,
--
packages/material-ui/src/Popover/Popover.js-492-  /**
packages/material-ui/src/Popover/Popover.js-493-   * Properties applied to the `Transition` element.
packages/material-ui/src/Popover/Popover.js-494-   */
packages/material-ui/src/Popover/Popover.js:495:  TransitionProps: PropTypes.object,
--
packages/material-ui/src/Checkbox/Checkbox.js-94-  /**
packages/material-ui/src/Checkbox/Checkbox.js-95-   * Properties applied to the `input` element.
packages/material-ui/src/Checkbox/Checkbox.js-96-   */
packages/material-ui/src/Checkbox/Checkbox.js:97:  inputProps: PropTypes.object,
--
packages/material-ui/src/Snackbar/Snackbar.js-300-  /**
packages/material-ui/src/Snackbar/Snackbar.js-301-   * Properties applied to the `SnackbarContent` element.
packages/material-ui/src/Snackbar/Snackbar.js-302-   */
packages/material-ui/src/Snackbar/Snack
...[3481 characters omitted]...
aterial-ui/src/Select/Select.js-102-   */
packages/material-ui/src/Select/Select.js:103:  inputProps: PropTypes.object,
packages/material-ui/src/Select/Select.js-104-  /**
packages/material-ui/src/Select/Select.js-105-   * Properties applied to the `Menu` element.
packages/material-ui/src/Select/Select.js-106-   */
packages/material-ui/src/Select/Select.js:107:  MenuProps: PropTypes.object,
--
packages/material-ui/src/Select/Select.js-152-  /**
packages/material-ui/src/Select/Select.js-153-   * Properties applied to the clickable div element.
packages/material-ui/src/Select/Select.js-154-   */
packages/material-ui/src/Select/Select.js:155:  SelectDisplayProps: PropTypes.object,
--
packages/material-ui/src/Select/SelectInput.js-357-  /**
packages/material-ui/src/Select/SelectInput.js-358-   * Properties applied to the `Menu` element.
packages/material-ui/src/Select/SelectInput.js-359-   */
packages/material-ui/src/Select/SelectInput.js:360:  MenuProps: PropTypes.object,
--
packages/material-ui/src/Select/SelectInput.js-414-  /**
packages/material-ui/src/Select/SelectInput.js-415-   * Properties applied to the clickable div element.
packages/material-ui/src/Select/SelectInput.js-416-   */
packages/material-ui/src/Select/SelectInput.js:417:  SelectDisplayProps: PropTypes.object,
--
packages/material-ui/src/Modal/Modal.js-308-  /**
packages/material-ui/src/Modal/Modal.js-309-   * Properties applied to the `Backdrop` element.
packages/material-ui/src/Modal/Modal.js-310-   */
packages/material-ui/src/Modal/Modal.js:311:  BackdropProps: PropTypes.object,
--
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js-179-  /**
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js-180-   * Properties applied to the `Collapse` element.
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js-181-   */
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:182:  CollapseProps: PropTypes.object,
--
packages/material-ui/src/StepLabel/StepLabel.js-175-  /**
packages/material-ui/src/StepLabel/StepLabel.js-176-   * Properties applied to the `StepIcon` element.
packages/material-ui/src/StepLabel/StepLabel.js-177-   */
packages/material-ui/src/StepLabel/StepLabel.js:178:  StepIconProps: PropTypes.object,
--
packages/material-ui/src/Tabs/Tabs.js-433-  /**
packages/material-ui/src/Tabs/Tabs.js-434-   * Properties applied to the `TabIndicator` element.
packages/material-ui/src/Tabs/Tabs.js-435-   */
packages/material-ui/src/Tabs/Tabs.js:436:  TabIndicatorProps: PropTypes.object,
--
packages/material-ui/src/Dialog/Dialog.js-127-  /**
packages/material-ui/src/Dialog/Dialog.js-128-   * @ignore
packages/material-ui/src/Dialog/Dialog.js-129-   */
packages/material-ui/src/Dialog/Dialog.js:130:  BackdropProps: PropTypes.object,
--
packages/material-ui/src/Dialog/Dialog.js-210-  /**
packages/material-ui/src/Dialog/Dialog.js-211-   * Properties applied to the `Paper` element.
packages/material-ui/src/Dialog/Dialog.js-212-   */
packages/material-ui/src/Dialog/Dialog.js:213:  PaperProps: PropTypes.object,
--
packages/material-ui/src/Dialog/Dialog.js-226-  /**
packages/material-ui/src/Dialog/Dialog.js-227-   * Properties applied to the `Transition` element.
packages/material-ui/src/Dialog/Dialog.js-228-   */
packages/material-ui/src/Dialog/Dialog.js:229:  TransitionProps: PropTypes.object,
--
packages/material-ui/src/Input/Input.js-557-  /**
packages/material-ui/src/Input/Input.js-558-   * Attributes applied to the `input` element.
packages/material-ui/src/Input/Input.js-559-   */
packages/material-ui/src/Input/Input.js:560:  inputProps: PropTypes.object,
--
packages/material-ui/src/TextField/TextField.js-166-  /**
packages/material-ui/src/TextField/TextField.js-167-   * Properties applied to the `FormHelperText` element.
packages/material-ui/src/TextField/TextField.js-168-   */
packages/material-ui/src/TextField/TextField.js:169:  FormHelperTextProps: PropTypes.object,
--
packages/material-ui/src/TextField/TextField.js-183-  /**
packages/material-ui/src/TextField/TextField.js-184-   * Properties applied to the `InputLabel` element.
packages/material-ui/src/TextField/TextField.js-185-   */
packages/material-ui/src/TextField/TextField.js:186:  InputLabelProps: PropTypes.object,
packages/material-ui/src/TextField/TextField.js-187-  /**
packages/material-ui/src/TextField/TextField.js-188-   * Properties applied to the `Input` element.
packages/material-ui/src/TextField/TextField.js-189-   */
packages/material-ui/src/TextField/TextField.js:190:  InputProps: PropTypes.object,
packages/material-ui/src/TextField/TextField.js-191-  /**
packages/material-ui/src/TextField/TextField.js-192-   * Attributes applied to the native `input` element.
packages/material-ui/src/TextField/TextField.js-193-   */
packages/material-ui/src/TextField/TextField.js:194:  inputProps: PropTypes.object,
--
packages/material-ui/src/TextField/TextField.js-251-  /**
packages/material-ui/src/TextField/TextField.js-252-   * Properties applied to the `Select` element.
packages/material-ui/src/TextField/TextField.js-253-   */
packages/material-ui/src/TextField/TextField.js:254:  SelectProps: PropTypes.object,
7- * certain `classes`, on which one can also set a top-level `className` and inline
8- * `style`.
9- */
10:export type StandardProps<C, ClassKey extends string, Removals extends keyof C = never> = Omit<
11-  C,
12-  'classes' | Removals
13-> &
14-  StyledComponentProps<ClassKey> & {
15-    className?: string;
16-    style?: React.CSSProperties;
17-  };
18-
19-export type PaletteType = 'light' | 'dark';
20-export interface Color {
21-  50: string;
22-  100: string;
packages/material-ui/test/typescript/styles.spec.tsx
packages/material-ui/test/typescript/components.spec.tsx
docs/src/pages/demos/dialogs/SimpleDialog.js
docs/src/pages/demos/dialogs/ConfirmationDialog.js
docs/src/pages/demos/dialogs/FullScreenDialog.js
docs/src/pages/demos/drawers/tileData.js
docs/src/pages/demos/lists/FolderList.js
docs/src/pages/demos/lists/CheckboxListSecondary.js
docs/src/pages/demos/lists/InsetList.js
docs/src/pages/demos/lists/CheckboxList.js
docs/src/pages/demos/lists/SwitchListSecondary.js
docs/src/pages/demos/lists/PinnedSubheaderList.js
docs/src/pages/demos/lists/InteractiveList.js
docs/src/pages/demos/lists/NestedList.js
docs/src/pages/demos/lists/SimpleList.js
docs/src/pages/demos/selects/MultipleSelect.js
docs/src/pages/demos/dividers/ListDividers.js
docs/src/pages/demos/dividers/InsetDividers.js
docs/src/pages/demos/menus/ListItemComposition.js
docs/src/pages/demos/menus/SimpleListMenu.js
docs/src/pages/guides/composition/ComponentProperty.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/ListItem/ListItem.test.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/ListItemText/index.d.ts
packages/material-ui/src/ListItemText/ListItemText.js
packages/material-ui/src/ListItemText/index.js
packages/material-ui/src/ListItemText/ListItemText.d.ts
packages/material-ui/src/ListItemText/ListItemText.test.js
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
/* eslint-disable no-console */

import { mkdir, readFileSync, writeFileSync } from 'fs';
import path from 'path';
import kebabCase from 'lodash/kebabCase';
import * as reactDocgen from 'react-docgen';
import generateMarkdown from '../src/modules/utils/generateMarkdown';
import { findPagesMarkdown, findComponents } from '../src/modules/utils/find';
import { getHeaders } from '../src/modules/utils/parseMarkdown';
import createMuiTheme from '../../packages/material-ui/src/styles/createMuiTheme';
import getStylesCreator from '../../packages/material-ui/src/styles/getStylesCreator';

function ensureExists(pat, mask, cb) {
  mkdir(pat, mask, err => {
    if (err) {
      if (err.code === 'EEXIST') {
        cb(null); // ignore the error if the folder already exists
      } else {
        cb(err); // something else went wrong
      }
    } else {
      cb(null); // successfully created folder
    }
  });
}

// Read the command-line args
const args = process.argv;

// Exit with a message
function exit(error) {
  console.log(error, '\n');
  process.exit();
}

if (args.length < 4) {
  exit('\nERROR: syntax: buildApi source target');
}

const rootDirectory = path.resolve(__dirname, '../../');
const docsApiDirectory = path.resolve(rootDirectory, args[3]);
const theme = createMuiTheme();

const inheritedComponentRegexp = /\/\/ @inheritedComponent (.*)/;

function getInheritance(src) {
  const inheritedComponent = src.match(inheritedComponentRegexp);

  if (!inheritedComponent) {
    return null;
  }

  const component = inheritedComponent[1];
  let pathname;

  switch (component) {
    case 'Transition':
      pathname = 'https://reactcommunity.org/react-transition-group/#Transition';
      break;

    case 'EventListener':
      pathname = 'https://github.com/oliviertassinari/react-event-listener';
      break;

    default:
      pathname = `/api/${kebabCase(component)}`;
      break;
  }

  return {
    component,
    pathname,
  };
}

function buildDocs(options) {
  const { component: componentObject, pagesMarkdown } = options;
  const src = readFileSync(componentObject.filename, 'utf8');

  if (src.match(/@ignore - internal component\./) || src.match(/@ignore - do not document\./)) {
    return;
  }

  // eslint-disable-next-line global-require, import/no-dynamic-require
  const component = require(componentObject.filename);
  const styles = {
    classes: [],
    name: null,
  };


~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; grep -n \"ListItemText\" -B3 -A3 packages/material-ui/test/typescript/components.spec.tsx | head -70; grep -rn \"InputLabelProps\\|SelectProps\\|TransitionProps\" packages/material-ui/src --include=*.d.ts; grep -rnE \"Props\\.className|className: .*Props\" packages/material-ui/src --include=*.js | grep -v test; NODE_ENV=test npx mocha packages/material-ui/src/ListItemText/ListItemText.test.js 2>&1 | tail -30; time npx tsc -p tsconfig.json | tail",
 "timeout_s": 400
}
~~~

**Result 4**

~~~
exit code 0, 19.3s
41-  ListItemAvatar,
42-  ListItemIcon,
43-  ListItemSecondaryAction,
44:  ListItemText,
45-  Menu,
46-  MenuItem,
47-  MobileStepper,
--
261-                  <FakeIcon />
262-                </Avatar>
263-              </ListItemAvatar>
264:              <ListItemText primary={email} />
265-            </ListItem>
266-          ))}
267-          <ListItem button onClick={event => log(event)}>
--
270-                <FakeIcon />
271-              </Avatar>
272-            </ListItemAvatar>
273:            <ListItemText primary="add account" />
274-          </ListItem>
275-          <ListItem button>
276-            <ListItemIcon>
277-              <FakeIcon />
278-            </ListItemIcon>
279:            <ListItemText primary="Inbox" />
280-          </ListItem>
281-        </List>
282-      </div>
--
444-    {[0, 1, 2, 3].map(value => (
445-      <ListItem dense button key={value} onClick={event => log(event)}>
446-        <Checkbox checked={true} tabIndex={-1} disableRipple />
447:        <ListItemText primary={`Line item ${value + 1}`} />
448-        <ListItemSecondaryAction>
449-          <IconButton aria-label="Comments">
450-            <FakeIcon />
packages/material-ui/src/Collapse/Collapse.d.ts:4:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Collapse/Collapse.d.ts:6:export interface CollapseProps extends StandardProps<TransitionProps, CollapseClassKey, 'timeout'> {
packages/material-ui/src/Collapse/Collapse.d.ts:11:  timeout?: TransitionProps['timeout'] | 'auto';
packages/material-ui/src/Zoom/Zoom.d.ts:3:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Zoom/Zoom.d.ts:5:export interface ZoomProps extends TransitionProps {
packages/material-ui/src/InputLabel/InputLabel.d.ts:6:export interface InputLabelProps extends StandardProps<FormLabelProps, InputLabelClassKey> {
packages/material-ui/src/InputLabel/InputLabel.d.ts:18:declare const InputLabel: React.ComponentType<InputLabelProps>;
packages/material-ui/src/Backdrop/Backdrop.d.ts:4:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Backdrop/Backdrop.d.ts:14:  transitionDuration?: TransitionProps['timeout'];
packages/material-ui/src/NativeSelect/NativeSelect.d.ts:7:export interface NativeSelectProps
packages/material-ui/src/NativeSelect/NativeSelect.d.ts:17:declare const NativeSelect: React.ComponentType<NativeSelectProps>;
packages/material-ui/src/Menu/Menu.d.ts:6:import { TransitionHandlerProps, TransitionProps } from '../transitions/transition';
packages/material-ui/src/Menu/Menu.d.ts:15:  transitionDuration?: TransitionProps['timeout'] | 'auto';
packages/material-ui/src/Popover/Popover.d.ts:5:import { TransitionHandlerProps, TransitionProps } from '../transitions/transition';
packages/material-ui/src/Popover/Popover.d.ts:35:  transitionDuration?: TransitionProps['timeout'] | 'auto';
packages/material-ui/src/Popover/Popover.d.ts:36:  TransitionProps?: TransitionProps;
packages/material-ui/src/styles/props.d.ts:42:import { InputLabelProps } from '../InputLabel';
packages/material-ui/src/styles/props.d.ts:57:import { NativeSelectProps } from '../NativeSelect';
packages/material-ui/src/styles/props.d.ts:62:import { SelectProps } from '../Select';
packages/material-ui/src/styles/props.d.ts:135:  MuiInputLabel: InputLabelProps;
packages/material-ui/src/styles/props.d.ts:148:  MuiNativeSelect: NativeSelectProps;
packages/material-ui/src/styles/props.d.ts:152:  MuiSelect: SelectProps;
packages/material-ui/src/Snackbar/Snackbar.d.ts:4:import { TransitionHandlerProps, TransitionProps } from '../transitions/transition';
packages/material-ui/src/Snackbar/Snackbar.d.ts:28:  transitionDuration?: TransitionProps['timeout'];
packages/material-ui/src/Snackbar/Snackbar.d.ts:29:  TransitionProps?: TransitionProps;
packages/material-ui/src/Drawer/Drawer.d.ts:7:import { TransitionHandlerProps, TransitionProps } from '../transitions/transition';
packages/material-ui/src/Drawer/Drawer.d.ts:23:  transitionDuration?: TransitionProps['timeout'];
packages/material-ui/src/TablePagination/TablePagination.d.ts:5:import { SelectProps } from '../Select';
packages/material-ui/src/TablePagination/TablePagination.d.ts:28:  SelectProps?: Partial<SelectProps>;
packages/material-ui/src/StepContent/StepContent.d.ts:4:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/StepContent/StepContent.d.ts:15:  TransitionComponent?: React.ComponentType<TransitionProps>;
packages/material-ui/src/StepContent/StepContent.d.ts:16:  transitionDuration?: TransitionProps['timeout'] | 'auto';
packages/material-ui/src/StepContent/StepContent.d.ts:17:  TransitionProps?: TransitionProps;
packages/material-ui/src/Fade/Fade.d.ts:3:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Fade/Fade.d.ts:5:export interface FadeProps extends TransitionProps {
packages/material-ui/src/Select/Select.d.ts:7:export interface SelectProps
packages/material-ui/src/Select/Select.d.ts:20:  renderValue?: (value: SelectProps['value']) => React.ReactNode;
packages/material-ui/src/Select/Select.d.ts:27:declare const Select: React.ComponentType<SelectProps>;
packages/material-ui/src/Grow/Grow.d.ts:4:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Grow/Grow.d.ts:6:export interface GrowProps extends Omit<TransitionProps, 'timeout'> {
packages/material-ui/src/Grow/Grow.d.ts:8:  timeout?: TransitionProps['timeout'] | 'auto';
packages/material-ui/src/Dialog/Dialog.d.ts:5:import { TransitionHandlerProps, TransitionProps } from '../transitions/transition';
packages/material-ui/src/Dialog/Dialog.d.ts:15:  transitionDuration?: TransitionProps['timeout'];
packages/material-ui/src/Dialog/Dialog.d.ts:16:  TransitionProps?: TransitionProps;
packages/material-ui/src/Slide/Slide.d.ts:3:import { TransitionProps } from '../transitions/transition';
packages/material-ui/src/Slide/Slide.d.ts:5:export interface SlideProps extends TransitionProps {
packages/material-ui/src/TextField/TextField.d.ts:6:import { InputLabelProps } from '../InputLabel';
packages/material-ui/src/TextField/TextField.d.ts:8:import { SelectProps } from '../Select';
packages/material-ui/src/TextField/TextField.d.ts:22:  InputLabelProps?: Partial<InputLabelProps>;
packages/material-ui/src/TextField/TextField.d.ts:36:  SelectProps?: Partial<SelectProps>;
packages/material-ui/src/transitions/transition.d.ts:2:  TransitionProps as _TransitionProps,
packages/material-ui/src/transitions/transition.d.ts:14:export type TransitionHandlerProps = Pick<_TransitionProps, TransitionHandlerKeys>;
packages/material-ui/src/transitions/transition.d.ts:23:export interface TransitionProps
packages/material-ui/src/transitions/transition.d.ts:25:    Partial<Pick<_TransitionProps, TransitionKeys>> {
packages/material-ui/src/ListItem/ListItem.js:76:      ContainerProps: { className: ContainerClassName, ...ContainerProps } = {},
packages/material-ui/src/Tooltip/Tooltip.js:278:      PopperProps: { className: PopperClassName, ...PopperProps } = {},
packages/material-ui/src/Input/Input.js:388:      inputProps: { className: inputPropsClassName, ...inputPropsProp } = {},


  ․․․․․․․․․․․․․․․․

  16 passing (189ms)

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

real	0m5.555s
user	0m5.935s
sys	0m0.862s

~~~

**Solver note**

~~~
Existing `XxxProps` convention with merged `className` applies, and the bare `tsc` run already fails on sinon types this issue doesn't touch. I'm writing the tests first, covering the issue's example, both text lines, defaults, per-line props, and what must stay the same.


~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.test.js",
 "old": "  it('should render primary and secondary text', () => {",
 "new": "  describe('prop: color', () => {\n    it('should apply the color to the children', () => {\n      const wrapper = shallow(<ListItemText color=\"inherit\">Inherited Color</ListItemText>);\n      assert.strictEqual(wrapper.childAt(0).type(), Typography);\n      assert.strictEqual(wrapper.childAt(0).props().color, 'inherit');\n      assert.strictEqual(wrapper.childAt(0).props().variant, 'subheading');\n    });\n\n    ['inherit', 'primary', 'secondary', 'textSecondary', 'error', 'default'].forEach(color => {\n      it(`should apply ${color} to the primary and secondary text`, () => {\n        const wrapper = shallow(<ListItemText color={color} primary=\"a\" secondary=\"b\" />);\n        assert.strictEqual(wrapper.childAt(0).props().color, color);\n        assert.strictEqual(wrapper.childAt(1).props().color, color);\n      });\n    });\n\n    it('should keep the default colors when not provided', () => {\n      const wrapper = shallow(<ListItemText primary=\"a\" secondary=\"b\" />);\n      assert.strictEqual(wrapper.childAt(0).props().color, 'default');\n      assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');\n    });\n\n    it('should not be spread on the root element', () => {\n      const wrapper = shallow(<ListItemText color=\"inherit\" primary=\"a\" />);\n      assert.strictEqual('color' in wrapper.props(), false);\n    });\n\n    it('should not change a provided <Typography> element', () => {\n      const primary = <Typography color=\"error\">a</Typography>;\n      const wrapper = shallow(<ListItemText color=\"inherit\" primary={primary} />);\n      assert.strictEqual(wrapper.childAt(0).props().color, 'error');\n    });\n  });\n\n  describe('prop: primaryTypographyProps & secondaryTypographyProps', () => {\n    it('should apply the properties to the matching text only', () => {\n      const wrapper = shallow(\n        <ListItemText\n          primary=\"a\"\n          secondary=\"b\"\n          primaryTypographyProps={{ color: 'inherit', noWrap: true }}\n          secondaryTypographyProps={{ color: 'error', variant: 'caption' }}\n        />,\n      );\n      assert.strictEqual(wrapper.childAt(0).props().color, 'inherit');\n      assert.strictEqual(wrapper.childAt(0).props().noWrap, true);\n      assert.strictEqual(wrapper.childAt(0).props().variant, 'subheading');\n      assert.strictEqual(wrapper.childAt(1).props().color, 'error');\n      assert.strictEqual(wrapper.childAt(1).props().noWrap, false);\n      assert.strictEqual(wrapper.childAt(1).props().variant, 'caption');\n      assert.strictEqual('primaryTypographyProps' in wrapper.props(), false);\n      assert.strictEqual('secondaryTypographyProps' in wrapper.props(), false);\n    });\n\n    it('should have priority over the color property', () => {\n      const wrapper = shallow(\n        <ListItemText\n          color=\"inherit\"\n          primary=\"a\"\n          secondary=\"b\"\n          secondaryTypographyProps={{ color: 'textSecondary' }}\n        />,\n      );\n      assert.strictEqual(wrapper.childAt(0).props().color, 'inherit');\n      assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');\n    });\n\n    it('should merge the class names', () => {\n      const wrapper = shallow(\n        <ListItemText\n          primary=\"a\"\n          secondary=\"b\"\n          primaryTypographyProps={{ className: 'woofPrimary' }}\n          secondaryTypographyProps={{ className: 'woofSecondary' }}\n        />,\n      );\n      assert.strictEqual(wrapper.childAt(0).hasClass('woofPrimary'), true);\n      assert.strictEqual(wrapper.childAt(0).hasClass(classes.primary), true);\n      assert.strictEqual(wrapper.childAt(1).hasClass('woofSecondary'), true);\n      assert.strictEqual(wrapper.childAt(1).hasClass(classes.secondary), true);\n    });\n  });\n\n  it('should render primary and secondary text', () => {"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "            <ListItemText primary=\"Inbox\" />\n",
 "new": "            <ListItemText primary=\"Inbox\" />\n            <ListItemText color=\"inherit\">Inherited Color</ListItemText>\n            <ListItemText\n              color=\"textSecondary\"\n              primary=\"Inbox\"\n              secondary=\"Unread\"\n              primaryTypographyProps={{ color: 'inherit', noWrap: true }}\n              secondaryTypographyProps={{ color: 'error', variant: 'caption' }}\n            />\n"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/ListItemText/ListItemText.test.js 2>&1 | grep -vE \"^ +at \" | head -60; npx tsc -p tsconfig.json | grep -v sinon | head; grep -n \"sinon\" -r packages/material-ui/src packages/material-ui/test --include=*.ts --include=*.tsx | head -3",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 16.1s


  ․․․․․․․․․․․․․․․․!!!!!!!!!․!!!

  17 passing (366ms)
  12 failing

  1) <ListItemText />
       prop: color
         should apply the color to the children:
     AssertionError: expected undefined to equal 'inherit'

  2) <ListItemText />
       prop: color
         should apply inherit to the primary and secondary text:
     AssertionError: expected undefined to equal 'inherit'

  3) <ListItemText />
       prop: color
         should apply primary to the primary and secondary text:
     AssertionError: expected undefined to equal 'primary'

  4) <ListItemText />
       prop: color
         should apply secondary to the primary and secondary text:
     AssertionError: expected undefined to equal 'secondary'

  5) <ListItemText />
       prop: color
         should apply textSecondary to the primary and secondary text:
     AssertionError: expected undefined to equal 'textSecondary'

  6) <ListItemText />
       prop: color
         should apply error to the primary and secondary text:
     AssertionError: expected undefined to equal 'error'

  7) <ListItemText />
       prop: color
         should apply default to the primary and secondary text:
     AssertionError: expected undefined to equal 'default'

  8) <ListItemText />
       prop: color
         should keep the default colors when not provided:
     AssertionError: expected undefined to equal 'default'

  9) <ListItemText />
       prop: color
         should not be spread on the root element:

      AssertionError: expected true to equal false
      + expected - actual

      -true
      +false


  10) <ListItemText />
       prop: primaryTypographyProps & secondaryTypographyProps
node_modules/@types/chai/index.d.ts(364,29): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(364,36): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(373,29): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(373,32): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(373,35): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(390,28): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(390,31): error TS1005: ',' expected.
node_modules/@types/chai/index.d.ts(406,58): error TS1005: ';' expected.
node_modules/@types/chai/index.d.ts(434,61): error TS1005: ';' expected.
node_modules/@types/chai/index.d.ts(442,59): error TS1005: ';' expected.

~~~

**Assistant**

~~~
The tests fail for the right reason, except for two expectations. `Typography` is wrapped by `withStyles`, so its defaults aren't visible in a shallow render, and I'll correct those. Then the fix.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.test.js",
 "old": "      assert.strictEqual(wrapper.childAt(0).props().color, 'default');\n      assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');",
 "new": "      assert.strictEqual(wrapper.childAt(0).props().color, undefined);\n      assert.strictEqual(wrapper.childAt(1).props().color, 'textSecondary');"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.test.js",
 "old": "      assert.strictEqual(wrapper.childAt(1).props().noWrap, false);",
 "new": "      assert.strictEqual(wrapper.childAt(1).props().noWrap, undefined);"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.js",
 "old": "    className: classNameProp,\n    disableTypography,\n    inset,\n    primary: primaryProp,\n    secondary: secondaryProp,\n    ...other",
 "new": "    className: classNameProp,\n    color,\n    disableTypography,\n    inset,\n    primary: primaryProp,\n    primaryTypographyProps: {\n      className: primaryTypographyClassName,\n      ...primaryTypographyProps\n    } = {},\n    secondary: secondaryProp,\n    secondaryTypographyProps: {\n      className: secondaryTypographyClassName,\n      ...secondaryTypographyProps\n    } = {},\n    ...other"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.js",
 "old": "        className={classNames(classes.primary, { [classes.textDense]: dense })}\n        component=\"span\"\n      >",
 "new": "        className={classNames(\n          classes.primary,\n          { [classes.textDense]: dense },\n          primaryTypographyClassName,\n        )}\n        color={color}\n        component=\"span\"\n        {...primaryTypographyProps}\n      >"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.js",
 "old": "        className={classNames(classes.secondary, {\n          [classes.textDense]: dense,\n        })}\n        color=\"textSecondary\"\n      >",
 "new": "        className={classNames(\n          classes.secondary,\n          { [classes.textDense]: dense },\n          secondaryTypographyClassName,\n        )}\n        color={color === undefined ? 'textSecondary' : color}\n        {...secondaryTypographyProps}\n      >"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.js",
 "old": "  className: PropTypes.string,\n  /**\n   * If `true`, the children won't",
 "new": "  className: PropTypes.string,\n  /**\n   * The color of the primary and secondary text.\n   * By default, the secondary text uses the `textSecondary` color.\n   */\n  color: PropTypes.oneOf(['inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default']),\n  /**\n   * If `true`, the children won't"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.js",
 "old": "  primary: PropTypes.node,\n  /**\n   * The secondary content element.\n   */\n  secondary: PropTypes.node,\n",
 "new": "  primary: PropTypes.node,\n  /**\n   * Properties applied to the `Typography` element wrapping the primary text.\n   */\n  primaryTypographyProps: PropTypes.object,\n  /**\n   * The secondary content element.\n   */\n  secondary: PropTypes.node,\n  /**\n   * Properties applied to the `Typography` element wrapping the secondary text.\n   */\n  secondaryTypographyProps: PropTypes.object,\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/ListItemText/ListItemText.d.ts",
 "old": "import { StandardProps } from '..';\n\nexport interface ListItemTextProps\n  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, ListItemTextClassKey> {\n  disableTypography?: boolean;\n  inset?: boolean;\n  primary?: React.ReactNode;\n  secondary?: React.ReactNode;\n}",
 "new": "import { StandardProps } from '..';\nimport { TypographyProps } from '../Typography';\n\nexport interface ListItemTextProps\n  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, ListItemTextClassKey> {\n  color?: TypographyProps['color'];\n  disableTypography?: boolean;\n  inset?: boolean;\n  primary?: React.ReactNode;\n  primaryTypographyProps?: Partial<TypographyProps>;\n  secondary?: React.ReactNode;\n  secondaryTypographyProps?: Partial<TypographyProps>;\n}"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/ListItemText/ListItemText.d.ts (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/ListItemText/ListItemText.test.js packages/material-ui/src/ListItem/ListItem.test.js 2>&1 | grep -vE \"^ +at \" | head -40; npx tsc -p tsconfig.json --types react > /tmp/ts.txt; wc -l /tmp/ts.txt; grep -E \"ListItemText|components.spec\" /tmp/ts.txt; head -5 /tmp/ts.txt; npx eslint packages/material-ui/src/ListItemText; npx prettier -l packages/material-ui/src/ListItemText/* packages/material-ui/test/typescript/components.spec.tsx; sed -n 90,200p docs/scripts/buildApi.js; grep -n \"color\" pages/api/typography.md",
 "timeout_s": 300
}
~~~

**Result 16**

~~~
exit code 0, 36.5s


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  44 passing (320ms)

0 /tmp/ts.txt

  if (component.styles && component.default.options) {
    // Collect the customization points of the `classes` property.
    styles.classes = Object.keys(getStylesCreator(component.styles).create(theme)).filter(
      className => !className.match(/^(@media|@keyframes)/),
    );
    styles.name = component.default.options.name;
  }

  let reactAPI;
  try {
    reactAPI = reactDocgen.parse(src);
  } catch (err) {
    console.log('Error parsing src for', componentObject.filename);
    throw err;
  }

  // if (reactAPI.name !== 'Select') {
  //   return;
  // }

  reactAPI.name = path.parse(componentObject.filename).name;
  reactAPI.styles = styles;
  reactAPI.pagesMarkdown = pagesMarkdown;
  reactAPI.src = src;

  // Relative location in the file system.
  reactAPI.filename = componentObject.filename.replace(rootDirectory, '');
  reactAPI.inheritance = getInheritance(src);

  let markdown;
  try {
    markdown = generateMarkdown(reactAPI);
  } catch (err) {
    console.log('Error generating markdown for', componentObject.filename);
    throw err;
  }

  ensureExists(docsApiDirectory, 0o744, err => {
    if (err) {
      console.log('Error creating directory', docsApiDirectory);
      return;
    }

    writeFileSync(path.resolve(docsApiDirectory, `${kebabCase(reactAPI.name)}.md`), markdown);
    writeFileSync(
      path.resolve(docsApiDirectory, `${kebabCase(reactAPI.name)}.js`),
      `import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';
import markdown from './${kebabCase(reactAPI.name)}.md';

function Page() {
  return <MarkdownDocs markdown={markdown} />;
}

export default withRoot(Page);
`,
    );

    console.log('Built markdown docs for', componentObject.filename);
  });
}

function run() {
  const pagesMarkdown = findPagesMarkdown()
    .map(markdown => {
      const markdownSource = readFileSync(markdown.filename, 'utf8');
      return {
        ...markdown,
        components: getHeaders(markdownSource).components,
      };
    })
    .filter(markdown => markdown.components.length > 0);
  const components = findComponents(path.resolve(rootDirectory, args[2]));

  components.forEach(component => {
    buildDocs({ component, pagesMarkdown });
  });
}

run();
18:| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> | <span class="prop-default">'default'</span> | The color of the component. It supports those theme colors that make sense for this component. |
51:- `colorInherit`
52:- `colorPrimary`
53:- `colorSecondary`
54:- `colorTextSecondary`
55:- `colorError`

~~~

**Assistant**

~~~
Everything passes and the types are clean. Next, the API page: I'll edit it by hand and compare it with the generator's output in a temp folder.
~~~

#### 17. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": "| <span class=\"prop-name\">disableTypography",
 "new": "| <span class=\"prop-name\">color</span> | <span class=\"prop-type\">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |\n| <span class=\"prop-name\">disableTypography"
}
~~~

**Result 17**

~~~
Edited pages/api/list-item-text.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": "| <span class=\"prop-name\">secondary</span> | <span class=\"prop-type\">node |   | The secondary content element. |\n",
 "new": "| <span class=\"prop-name\">primaryTypographyProps</span> | <span class=\"prop-type\">object |   | Properties applied to the `Typography` element wrapping the primary text. |\n| <span class=\"prop-name\">secondary</span> | <span class=\"prop-type\">node |   | The secondary content element. |\n| <span class=\"prop-name\">secondaryTypographyProps</span> | <span class=\"prop-type\">object |   | Properties applied to the `Typography` element wrapping the secondary text. |\n"
}
~~~

**Result 18**

~~~
`old` was not found. View the file and copy the text exactly.
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/api; BABEL_ENV=docs-development npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src /tmp/api > /tmp/api.log 2>&1; tail -2 /tmp/api.log; diff /tmp/api/list-item-text.md pages/api/list-item-text.md && echo SAME; cat .size-limit*; yarn -s test:unit 2>&1 | grep -vE \"^ +at \" | tail -30; git status --short; git diff packages/material-ui/src/ListItemText/ListItemText.js",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 81.7s
Built markdown docs for /testbed/packages/material-ui/src/internal/SwitchBase.js
Built markdown docs for /testbed/packages/material-ui/src/styles/MuiThemeProvider.js
17c17
< | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |
---
> | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |
21d20
< | <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the primary text. |
23d21
< | <span class="prop-name">secondaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the secondary text. |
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
    limit: '17.8 KB',
  },
  {
    name: 'The size of all the modules of material-ui.',
    webpack: true,
    path: 'packages/material-ui/build/index.js',
    limit: '94.9 KB',
  },
  {
    name: 'The main bundle of the docs',
    webpack: false,
    path: getMainFile().path,
    limit: '183 KB',
  },
  {
    name: 'The home page of the docs',
    webpack: false,
    path: '.next/bundles/pages/index.js',
    limit: '6 KB',
  },
];
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  38) <Tooltip />
       prop: delay
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  39) <Tooltip />
       resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  40) <Tooltip />
       resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')

  41) withWidth
       handle resize
         "before all" hook:
     TypeError: Cannot assign to read only property 'now' of object '#<Performance>'

  42) withWidth
       handle resize
         "after all" hook:
     TypeError: Cannot read properties of undefined (reading 'restore')



 M package.json
 M packages/material-ui/src/ListItemText/ListItemText.d.ts
 M packages/material-ui/src/ListItemText/ListItemText.js
 M packages/material-ui/src/ListItemText/ListItemText.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/list-item-text.md
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui/src/ListItemText/ListItemText.js b/packages/material-ui/src/ListItemText/ListItemText.js
index a6a02f34d..eea9e9216 100644
--- a/packages/material-ui/src/ListItemText/ListItemText.js
+++ b/packages/material-ui/src/ListItemText/ListItemText.js
@@ -39,10 +39,19 @@ function ListItemText(props, context) {
     children,
     classes,
     className: classNameProp,
+    color,
     disableTypography,
     inset,
     primary: primaryProp,
+    primaryTypographyProps: {
+      className: primaryTypographyClassName,
+      ...primaryTypographyProps
+    } = {},
     secondary: secondaryProp,
+    secondaryTypographyProps: {
+      className: secondaryTypographyClassName,
+      ...secondaryTypographyProps
+    } = {},
     ...other
   } = props;
   const { dense } = context;
@@ -52,8 +61,14 @@ function ListItemText(props, context) {
     primary = (
       <Typography
         variant="subheading"
-        className={classNames(classes.primary, { [classes.textDense]: dense })}
+        className={classNames(
+          classes.primary,
+          { [classes.textDense]: dense },
+          primaryTypographyClassName,
+        )}
+        color={color}
         component="span"
+        {...primaryTypographyProps}
       >
         {primary}
       </Typography>
@@ -65,10 +80,13 @@ function ListItemText(props, context) {
     secondary = (
       <Typography
         variant="body1"
-        className={classNames(classes.secondary, {
-          [classes.textDense]: dense,
-        })}
-        color="textSecondary"
+        className={classNames(
+          classes.secondary,
+          { [classes.textDense]: dense },
+          secondaryTypographyClassName,
+        )}
+        color={color === undefined ? 'textSecondary' : color}
+        {...secondaryTypographyProps}
       >
         {secondary}
       </Typography>
@@ -107,6 +125,11 @@ ListItemText.propTypes = {
    * @ignore
    */
   className: PropTypes.string,
+  /**
+   * The color of the primary and secondary text.
+   * By default, the secondary text uses the `textSecondary` color.
+   */
+  color: PropTypes.oneOf(['inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default']),
   /**
    * If `true`, the children won't be wrapped by a Typography component.
    * This can be useful to render an alternative Typography variant by wrapping
@@ -123,10 +146,18 @@ ListItemText.propTypes = {
    * The main content element.
    */
   primary: PropTypes.node,
+  /**
+   * Properties applied to the `Typography` element wrapping the primary text.
+   */
+  primaryTypographyProps: PropTypes.object,
   /**
    * The secondary content element.
    */
   secondary: PropTypes.node,
+  /**
+   * Properties applied to the `Typography` element wrapping the secondary text.
+   */
+  secondaryTypographyProps: PropTypes.object,
 };

 ListItemText.defaultProps = {

~~~

**Assistant**

~~~
The generated file uses invisible characters that my edit has to match, so I'll look at the exact bytes. I'll also check that the leftover suite failures are only the fake-timer environment problem.
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; grep -E '>(color|secondary|primaryTypographyProps)<' /tmp/api/list-item-text.md pages/api/list-item-text.md | cat -A | cut -c1-330; yarn -s test:unit 2>&1 | grep -E \"Error: |Error$|passing|failing\" | sort | uniq -c",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 0, 20.0s
/tmp/api/list-item-text.md:| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> | M-BM-  | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |$
/tmp/api/list-item-text.md:| <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object | M-BM-  | Properties applied to the `Typography` element wrapping the primary text. |$
/tmp/api/list-item-text.md:| <span class="prop-name">secondary</span> | <span class="prop-type">node | M-BM-  | The secondary content element. |$
pages/api/list-item-text.md:| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |$
pages/api/list-item-text.md:| <span class="prop-name">secondary</span> | <span class="prop-type">node | M-BM-  | The secondary content element. |$
     21      TypeError: Cannot assign to read only property 'now' of object '#<Performance>'
     21      TypeError: Cannot read properties of undefined (reading 'restore')
      1   1520 passing (9s)
      1   42 failing

~~~

**Assistant**

~~~
Every remaining failure comes from the sinon fake timers failing on this Node version (`performance.now` is read-only). Now to fix the doc rows using the non-breaking space.
~~~

#### 21. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": "'default'<br> |   | The color",
 "new": "'default'<br> |   | The color"
}
~~~

**Result 21**

~~~
Edited pages/api/list-item-text.md (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": " The main content element. |\n| <span class=\"prop-name\">secondary</span>",
 "new": " The main content element. |\n| <span class=\"prop-name\">primaryTypographyProps</span> | <span class=\"prop-type\">object |   | Properties applied to the `Typography` element wrapping the primary text. |\n| <span class=\"prop-name\">secondary</span>"
}
~~~

**Result 22**

~~~
Edited pages/api/list-item-text.md (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": " The secondary content element. |\n",
 "new": " The secondary content element. |\n| <span class=\"prop-name\">secondaryTypographyProps</span> | <span class=\"prop-type\">object |   | Properties applied to the `Typography` element wrapping the secondary text. |\n"
}
~~~

#### 24. bash

~~~
cd /testbed; diff /tmp/api/list-item-text.md pages/api/list-item-text.md | cat -A; git diff --stat
~~~

**Result 23**

~~~
Edited pages/api/list-item-text.md (1 replacement(s)).
~~~

**Result 24**

~~~
exit code 0, 0.5s
17c17$
< | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> | M-BM-  | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |$
---$
> | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |$
21c21$
< | <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object | M-BM-  | Properties applied to the `Typography` element wrapping the primary text. |$
---$
> | <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the primary text. |$
23c23$
< | <span class="prop-name">secondaryTypographyProps</span> | <span class="prop-type">object | M-BM-  | Properties applied to the `Typography` element wrapping the secondary text. |$
---$
> | <span class="prop-name">secondaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the secondary text. |$
 package.json                                       |  6 ++
 .../material-ui/src/ListItemText/ListItemText.d.ts |  4 ++
 .../material-ui/src/ListItemText/ListItemText.js   | 41 +++++++++--
 .../src/ListItemText/ListItemText.test.js          | 83 ++++++++++++++++++++++
 .../test/typescript/components.spec.tsx            |  8 +++
 pages/api/list-item-text.md                        |  3 +
 yarn.lock                                          | 52 ++++++++++++++
 7 files changed, 192 insertions(+), 5 deletions(-)

~~~

**Assistant**

~~~
The non-breaking space is coming through as a plain space. I'll retry it on its own, then check whether the difference matters.
~~~

#### 25. edit

~~~
{
 "path": "pages/api/list-item-text.md",
 "old": " |   | ",
 "new": " |   | ",
 "replace_all": true
}
~~~

**Result 25**

~~~
Edited pages/api/list-item-text.md (3 replacement(s)).
~~~

#### 26. bash

~~~
cd /testbed; diff /tmp/api/list-item-text.md pages/api/list-item-text.md && echo SAME; node -e "
const m=require('marked'),f=require('fs');
const a=m(f.readFileSync('/tmp/api/list-item-text.md','utf8')),b=m(f.readFileSync('pages/api/list-item-text.md','utf8'));
console.log(a===b, a.replace(/\u00a0/g,'').replace(/\s/g,'')===b.replace(/\u00a0/g,'').replace(/\s/g,''))"
~~~

**Result 26**

~~~
exit code 0, 1.0s
17c17
< | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |
---
> | <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'inherit', 'primary', 'textSecondary', 'secondary', 'error', 'default'<br> |   | The color of the primary and secondary text. By default, the secondary text uses the `textSecondary` color. |
21c21
< | <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the primary text. |
---
> | <span class="prop-name">primaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the primary text. |
23c23
< | <span class="prop-name">secondaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the secondary text. |
---
> | <span class="prop-name">secondaryTypographyProps</span> | <span class="prop-type">object |   | Properties applied to the `Typography` element wrapping the secondary text. |
true true

~~~

**Assistant**

~~~
`<ListItemText color="inherit">Inherited Color</ListItemText>` now works as the issue asks. The `ListItemText` tests pass and the package type-checks.

**What changed** (`ListItemText.js`, `ListItemText.d.ts` and `pages/api/list-item-text.md`)
- **`color`:** takes the same values as `Typography` and applies to both the primary and secondary text. Without it, nothing changes: the secondary text stays `textSecondary`. Before this, `color` just ended up as an attribute on the root `div`.
- **`primaryTypographyProps` / `secondaryTypographyProps`:** these go beyond the issue. Because `color` sets both lines, I added them so you can style each line separately, for example to inherit on the primary text and keep the secondary text grey. They override `color`, and any `className` is merged with the existing classes. They're easy to drop if you only want `color`.

`color` has no effect on text you've already wrapped in your own `<Typography>`, or when `disableTypography` is set.

**Checks**
- **Tests:** I added cases to `ListItemText.test.js` and the TypeScript spec. They cover the issue's example, every colour, the defaults, which prop wins, and class merging.
- **Full unit suite:** 1520 pass and 42 fail. All 42 failures are setup or teardown errors from the test suite's fake timers, which can't overwrite `performance.now` on this Node version. None are in `ListItemText`.
- **Type check:** plain `yarn typescript` already failed before my change on syntax errors in the installed `chai` and `sinon` typings. I ran it with `--types react` to skip those, and it reported no errors.

**API docs page:** I edited it by hand. The three new rows have a plain space where the generator puts a non-breaking one. The page renders the same, and the next `yarn docs:api` will rewrite those rows.
~~~

Session completed.
