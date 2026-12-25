# mui__material-ui-13534

Local evaluation result: resolved.

Submitted patch SHA-256: `88d2552b4ceb1db0913b1df21a275da9f38a5b07ead7c4dc14d915b72f321d52`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; F=$(git ls-files | grep -i badge); echo "$F"; for f in $(echo "$F" | grep -v png); do echo "=== $f"; cat $f; done; cat package.json | head -70; ls
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- packages/material-ui/src/Badge src/Badge; grep -rniE "invisible" --include=*.js --include=*.d.ts --include=*.md packages/material-ui/src docs/src pages | grep -v node_modules | head -40; grep -rn "Badge" --include=*.js --include=*.ts* -l packages docs pages test 2>/dev/null | grep -v node_modules | head -40
~~~

**Result 1**

~~~
exit code 0, 1.6s
20cd3e33a [docs] Save one component in the demo (#13537)
c9a192ef9 [docs] Advanced filter added to the documentation (#13528)
edcaba7a1 [core] Remove recompose/wrapDisplayName usage (#13525)
 M package.json
 M yarn.lock
?? custom-reporter.js
docs/src/pages/demos/badges/CustomizedBadge.js
docs/src/pages/demos/badges/SimpleBadge.js
docs/src/pages/demos/badges/badges-zh.md
docs/src/pages/demos/badges/badges.md
packages/material-ui/src/Badge/Badge.d.ts
packages/material-ui/src/Badge/Badge.js
packages/material-ui/src/Badge/Badge.test.js
packages/material-ui/src/Badge/index.d.ts
packages/material-ui/src/Badge/index.js
pages/api/badge.js
pages/api/badge.md
pages/demos/badges.js
=== docs/src/pages/demos/badges/CustomizedBadge.js
import React from 'react';
import PropTypes from 'prop-types';
import IconButton from '@material-ui/core/IconButton';
import Badge from '@material-ui/core/Badge';
import { withStyles } from '@material-ui/core/styles';
import ShoppingCartIcon from '@material-ui/icons/ShoppingCart';

const styles = theme => ({
  badge: {
    top: 1,
    right: -15,
    // The border color match the background color.
    border: `2px solid ${
      theme.palette.type === 'light' ? theme.palette.grey[200] : theme.palette.grey[900]
    }`,
  },
});

function CustomizedBadge(props) {
  const { classes } = props;

  return (
    <IconButton aria-label="Cart">
      <Badge badgeContent={4} color="primary" classes={{ badge: classes.badge }}>
        <ShoppingCartIcon />
      </Badge>
    </IconButton>
  );
}

CustomizedBadge.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(CustomizedBadge);
=== docs/src/pages/demos/badges/SimpleBadge.js
import React from 'react';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';
import Badge from '@material-ui/core/Badge';
import IconButton from '@material-ui/core/IconButton';
import MailIcon from '@material-ui/icons/Mail';
import AppBar from '@material-ui/core/AppBar';
import Tabs from '@material-ui/core/Tabs';
import Tab from '@material-ui/core/Tab';
import Typography from '@material-ui/core/Typography';
import Button from '@material-ui/core/Button';

const styles = theme => ({
  margin: {
    margin: theme.spacing.unit * 2,
  },
  padding: {
    padding: `0 ${theme.spacing.unit * 2}px`,
  },
});

function SimpleBadge(props) {
  const { classes } = props;
  return (
    <div>
      <div>
        <Badge className={classes.margin} badgeContent={4} color="primary">
          <MailIcon />
        </Badge>
        <Badge className={classes.margin} badgeContent={10} color="secondary">
          <MailIcon />
        </Badge>
        <IconButton aria-label="4 pending messages" className={classes.margin}>
          <Badge badgeContent={4} color="primary">
            <MailIcon />
          </Badge>
        </IconButton>
      </div>
      <AppBar position="static" className={classes.margin}>
        <Tabs value={0}>
          <Tab
            label={
              <Badge className={classes.padding} color="secondary" badgeContent={4}>
                Item One
              </Badge>
            }
          />
          <Tab label="Item Two" />
          <Tab label="Item Three" />
        </Tabs>
      </AppBar>
      <Badge color="primary" badgeContent={4} className={classes.margin}>
        <Typography className={classes.padding}>Typography</Typography>
      </Badge>
      <Badge color="primary" badgeContent={4} className={classes.margin}>
        <Button variant="contained">Button</Button>
      </Badge>
    </div>
  );
}

SimpleBadge.propTypes = {
  classes: PropTypes.object.isRequired,
};

export default withStyles(styles)(SimpleBadge);
=== docs/src/pages/demos/badges/badges-zh.md
---
title: React 徽章组件
components: Badge
---
# 徽章

<p class="description">徽章会在其子项的右上角生成一个小徽章。</p>

## 简单的徽章

包含文本的徽章示例，使用主要和次要颜色。 徽章会被应用于其子项组件上。

{{"demo": "pages/demos/badges/SimpleBadge.js"}}

## 自定义徽章

{{"demo": "pages/demos/badges/CustomizedBadge.js"}}=== docs/src/pages/demos/badges/badges.md
---
title: Badge React component
components: Badge
---

# Badge

<p class="description">Badge generates a small badge to the top-right of its child(ren).</p>

## Simple Badges

Examples of badges containing text, using primary and secondary colors. The badge is applied to its children.

{{"demo": "pages/demos/badges/SimpleBadge.js"}}

## Customized Badge

{{"demo": "pages/demos/badges/CustomizedBadge.js"}}
=== packages/material-ui/src/Badge/Badge.d.ts
import * as React from 'react';
import { StandardProps, PropTypes } from '..';

export interface BadgeProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, BadgeClassKey> {
  badgeContent: React.ReactNode;
  children: React.ReactNode;
  color?: PropTypes.Color | 'error';
  component?: React.ReactType<BadgeProps>;
}

export type BadgeClassKey = 'root' | 'badge' | 'colorPrimary' | 'colorSecondary';

declare const Badge: React.ComponentType<BadgeProps>;

export default Badge;
=== packages/material-ui/src/Badge/Badge.js
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';

const RADIUS = 11;

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    position: 'relative',
    display: 'inline-flex',
    // For correct alignment with the text.
    verticalAlign: 'middle',
  },
  /* Styles applied to the badge `span` element. */
  badge: {
    display: 'flex',
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'center',
    alignContent: 'center',
    alignItems: 'center',
    position: 'absolute',
    top: -RADIUS,
    right: -RADIUS,
    fontFamily: theme.typography.fontFamily,
    fontWeight: theme.typography.fontWeight,
    fontSize: theme.typography.pxToRem(12),
    width: RADIUS * 2,
    height: RADIUS * 2,
    borderRadius: '50%',
    backgroundColor: theme.palette.c
...[3815 characters omitted]...
n and have primary styles', () => {
    const wrapper = shallow(
      <Badge badgeContent={10} color="primary">
        {testChildren}
      </Badge>,
    );

    assert.strictEqual(wrapper.contains(testChildren), true);
    assert.strictEqual(
      wrapper
        .find('span')
        .at(1)
        .hasClass(classes.colorPrimary),
      true,
    );
  });

  it('renders children and have secondary styles', () => {
    const wrapper = shallow(
      <Badge badgeContent={10} color="secondary">
        {testChildren}
      </Badge>,
    );

    assert.strictEqual(wrapper.contains(testChildren), true);
    assert.strictEqual(
      wrapper
        .find('span')
        .at(1)
        .hasClass(classes.colorSecondary),
      true,
    );
  });

  it('have error class', () => {
    const wrapper = shallow(
      <Badge badgeContent={10} color="error">
        <span />
      </Badge>,
    );

    assert.strictEqual(
      wrapper
        .find('span')
        .at(2)
        .hasClass(classes.colorError),
      true,
    );
  });

  it('renders children and overwrite root styles', () => {
    const style = { backgroundColor: 'red' };
    const wrapper = shallow(
      <Badge badgeContent={10} style={style}>
        {testChildren}
      </Badge>,
    );

    assert.strictEqual(wrapper.contains(testChildren), true);
    assert.strictEqual(wrapper.props().style.backgroundColor, style.backgroundColor);
  });
});
=== packages/material-ui/src/Badge/index.d.ts
export { default } from './Badge';
export * from './Badge';
=== packages/material-ui/src/Badge/index.js
export { default } from './Badge';
=== pages/api/badge.js
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';
import markdown from './badge.md';

function Page() {
  return <MarkdownDocs markdown={markdown} />;
}

export default withRoot(Page);
=== pages/api/badge.md
---
filename: /packages/material-ui/src/Badge/Badge.js
title: Badge API
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Badge

<p class="description">The API documentation of the Badge React component. Learn more about the properties and the CSS customization points.</p>

```js
import Badge from '@material-ui/core/Badge';
```



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name required">badgeContent *</span> | <span class="prop-type">node</span> |   | The content rendered within the badge. |
| <span class="prop-name required">children *</span> | <span class="prop-type">node</span> |   | The badge will be added relative to this node. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |   | Override or extend the styles applied to the component. See [CSS API](#css-api) below for more details. |
| <span class="prop-name">color</span> | <span class="prop-type">enum:&nbsp;'default'&nbsp;&#124;<br>&nbsp;'primary'&nbsp;&#124;<br>&nbsp;'secondary'&nbsp;&#124;<br>&nbsp;'error'<br></span> | <span class="prop-default">'default'</span> | The color of the component. It supports those theme colors that make sense for this component. |
| <span class="prop-name">component</span> | <span class="prop-type">union:&nbsp;string&nbsp;&#124;<br>&nbsp;func&nbsp;&#124;<br>&nbsp;object<br></span> | <span class="prop-default">'span'</span> | The component used for the root node. Either a string to use a DOM element or a component. |

Any other properties supplied will be spread to the root element (native element).

## CSS API

You can override all the class names injected by Material-UI thanks to the `classes` property.
This property accepts the following keys:


| Name | Description |
|:-----|:------------|
| <span class="prop-name">root</span> | Styles applied to the root element.
| <span class="prop-name">badge</span> | Styles applied to the badge `span` element.
| <span class="prop-name">colorPrimary</span> | Styles applied to the root element if `color="primary"`.
| <span class="prop-name">colorSecondary</span> | Styles applied to the root element if `color="secondary"`.
| <span class="prop-name">colorError</span> | Styles applied to the root element if `color="error"`.

Have a look at [overriding with classes](/customization/overrides/#overriding-with-classes) section
and the [implementation of the component](https://github.com/mui-org/material-ui/tree/master/packages/material-ui/src/Badge/Badge.js)
for more detail.

If using the `overrides` key of the theme as documented
[here](/customization/themes/#customizing-all-instances-of-a-component-type),
you need to use the following style sheet name: `MuiBadge`.

## Demos

- [Badges](/demos/badges/)

=== pages/demos/badges.js
import React from 'react';
import withRoot from 'docs/src/modules/components/withRoot';
import MarkdownDocs from 'docs/src/modules/components/MarkdownDocs';

const req = require.context('markdown', true, /.md$/);

function Page(props) {
  return (
    <MarkdownDocs
      markdown={req(`./badges${props.lang}.md`)}
      demos={{
        'pages/demos/badges/SimpleBadge.js': {
          js: require('docs/src/pages/demos/badges/SimpleBadge').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/badges/SimpleBadge'), 'utf8')
`,
        },
        'pages/demos/badges/CustomizedBadge.js': {
          js: require('docs/src/pages/demos/badges/CustomizedBadge').default,
          raw: preval`
module.exports = require('fs')
  .readFileSync(require.resolve('docs/src/pages/demos/badges/CustomizedBadge'), 'utf8')
`,
        },
      }}
    />
  );
}

export default withRoot(Page);
{
  "name": "@material-ui/workspace",
  "private": true,
  "author": "Material-UI Team",
  "version": "3.4.0",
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
    "start": "yarn docs:dev",
    "docs:dev": "rimraf node_modules/.cache/babel-loader && cross-env BABEL_ENV=docs-development next dev",
    "docs:api": "yarn docs:api:core && yarn docs:api:lab",
    "docs:api:core": "rimraf ./pages/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./pages/api",
    "docs:api:lab": "rimraf ./pages/lab/api && cross-env BABEL_ENV=docs-development babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./pages/lab/api",
    "docs:icons": "rimraf static/icons/* && babel-node ./docs/scripts/buildIcons.js",
    "docs:build": "cross-env NODE_ENV=production BABEL_ENV=docs-production next build",
    "docs:start": "next start",
    "docs:export": "next export -o docs/export && yarn docs:build-sw && cp -r docs/static/. docs/export",
    "docs:size-why": "DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:build-sw": "babel-node ./docs/scripts/buildServiceWorker.js",
    "docs:deploy": "git push material-ui-docs master:latest",
    "jsonlint": "yarn --silent jsonlint:files | xargs -n1 jsonlint -q -c && echo \"jsonlint: no lint errors\"",
    "jsonlint:files": "find . -name \"*.json\" | grep -v -f .eslintignore",
    "lint": "eslint . --cache && echo \"eslint: no lint errors\"",
    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
    "prettier": "yarn --silent prettier:files | xargs prettier --write",
    "prettier:files": "find . -name \"*.js\" -o -name \"*.d.ts\" -o -name \"*.tsx\" | grep -v -f .eslintignore",
    "prettier:check": "yarn --silent prettier:files | xargs prettier --list-different",
    "prettier:ci": "prettier --list-different",
    "size": "size-limit",
    "size:why": "size-limit --why packages/material-ui/build/index.js",
    "size:overhead:why": "size-limit --why ./test/size/overhead.js",
    "test": "yarn lint && yarn typescript && yarn test:coverage",
    "test:unit": "cross-env NODE_ENV=test mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js docs/src/**/*.test.js",
    "test:watch": "yarn test:unit --watch",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report -r lcovonly",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha packages/material-ui/test/**/*.test.js packages/material-ui/src/{,**/}*.test.js && nyc report --reporter=html",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
    "typescript": "tslint -p tsconfig.json \"packages/*/{src,test}/**/*.{ts,tsx}\"",
    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN || true"
  },
  "peerDependencies": {
    "react": "*",
    "react-dom": "*"
  },
  "dependencies": {},
  "devDependencies": {
    "@babel/cli": "7.1.2",
    "@babel/core": "7.1.2",
    "@babel/node": "7.0.0",
    "@babel/plugin-proposal-class-properties": "7.1.0",
    "@babel/plugin-proposal-object-rest-spread": "7.0.0",
    "@babel/plugin-transform-object-assign": "7.0.0",
    "@babel/plugin-transform-runtime": "7.0.0",
    "@babel/preset-env": "7.1.0",
    "@babel/preset-react": "7.0.0",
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
crowdin.yml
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

~~~

**Result 2**

~~~
exit code 0, 0.5s
edcaba7a1 [core] Remove recompose/wrapDisplayName usage (#13525)
a4435f818 [core] Better assertion (#13035)
778b036e8 [Badge] Increase readability (#12221)
a20780840 [docs] Document the CSS API (#12174)
3353f4400 [core] Better `component` prop types (#11863)
303199d39 [docs] Eradicate 'Useful to' (#11353)
3e4854b39 [core] Move to the packages structure (#11033)
961edfa68 [core] Rename .spec.js to .test.js (#10854)
packages/material-ui/src/Backdrop/Backdrop.d.ts:11:  invisible?: boolean;
packages/material-ui/src/Backdrop/Backdrop.d.ts:17:export type BackdropClassKey = 'root' | 'invisible';
packages/material-ui/src/Backdrop/Backdrop.js:22:  /* Styles applied to the root element if `invisible={true}`. */
packages/material-ui/src/Backdrop/Backdrop.js:23:  invisible: {
packages/material-ui/src/Backdrop/Backdrop.js:29:  const { classes, className, invisible, open, transitionDuration, ...other } = props;
packages/material-ui/src/Backdrop/Backdrop.js:38:            [classes.invisible]: invisible,
packages/material-ui/src/Backdrop/Backdrop.js:59:   * If `true`, the backdrop is invisible.
packages/material-ui/src/Backdrop/Backdrop.js:62:  invisible: PropTypes.bool,
packages/material-ui/src/Backdrop/Backdrop.js:78:  invisible: false,
packages/material-ui/src/Popover/Popover.test.js:33:    it('should render a Modal with an invisible backdrop as the root node', () => {
packages/material-ui/src/Popover/Popover.test.js:39:      assert.strictEqual(wrapper.props().BackdropProps.invisible, true);
packages/material-ui/src/Popover/Popover.js:318:        BackdropProps={{ invisible: true }}
docs/src/pages/demos/progress/progress.md:24:- **Determinate** circular indicators fill the invisible, circular track with color, as the indicator moves from 0 to 360 degrees.
docs/src/pages/demos/progress/progress.md:25:- **Indeterminate** circular indicators grow and shrink in size while moving along the invisible track.
docs/src/pages/style/icons/icons-zh.md:113:If your icons are purely decorative, you’re already done! We add the `aria-hidden=true` attribute so that your icons are properly accessible (invisible).
docs/src/pages/style/icons/icons-zh.md:136:If your icons are purely decorative, you’re already done! We add the `aria-hidden=true` attribute so that your icons are properly accessible (invisible).
docs/src/pages/style/icons/icons.md:136:We add the `aria-hidden=true` attribute so that your icons are properly accessible (invisible).
docs/src/pages/style/icons/icons.md:161:We add the `aria-hidden=true` attribute so that your icons are properly accessible (invisible).
pages/api/backdrop.md:23:| <span class="prop-name">invisible</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the backdrop is invisible. It can be used when rendering a popover or a custom select component. |
pages/api/backdrop.md:38:| <span class="prop-name">invisible</span> | Styles applied to the root element if `invisible={true}`.
packages/material-ui-codemod/src/v0.15.0/import-path.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/Badge/index.d.ts
packages/material-ui/src/Badge/Badge.test.js
packages/material-ui/src/Badge/index.js
packages/material-ui/src/Badge/Badge.d.ts
packages/material-ui/src/Badge/Badge.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/test/typescript/components.spec.tsx
docs/src/pages/demos/badges/CustomizedBadge.js
docs/src/pages/demos/badges/SimpleBadge.js
docs/src/pages/demos/app-bar/PrimarySearchAppBar.js
docs/src/pages/page-layout-examples/dashboard/Dashboard.js
pages/demos/badges.js

~~~

**Assistant**

~~~
The repo already has `invisible` on Backdrop, so I'm checking that sibling and the rest of the Badge files before writing tests.
~~~

#### 3. bash

~~~
cd /testbed; sed -n 40,140p packages/material-ui/src/Badge/Badge.js; echo ======; sed -n 1,45p packages/material-ui/src/Badge/Badge.test.js; echo =====; cat packages/material-ui/src/Backdrop/Backdrop.js packages/material-ui/src/Backdrop/Backdrop.test.js; grep -n -A12 "Badge" packages/material-ui/test/typescript/components.spec.tsx; git diff package.json; cat test/mocha.opts; cat .size-limit.js
~~~

**Result 3**

~~~
exit code 0, 0.7s
    backgroundColor: theme.palette.primary.main,
    color: theme.palette.primary.contrastText,
  },
  /* Styles applied to the root element if `color="secondary"`. */
  colorSecondary: {
    backgroundColor: theme.palette.secondary.main,
    color: theme.palette.secondary.contrastText,
  },
  /* Styles applied to the root element if `color="error"`. */
  colorError: {
    backgroundColor: theme.palette.error.main,
    color: theme.palette.error.contrastText,
  },
});

function Badge(props) {
  const {
    badgeContent,
    children,
    classes,
    className,
    color,
    component: ComponentProp,
    ...other
  } = props;

  const badgeClassName = classNames(classes.badge, {
    [classes[`color${capitalize(color)}`]]: color !== 'default',
  });

  return (
    <ComponentProp className={classNames(classes.root, className)} {...other}>
      {children}
      <span className={badgeClassName}>{badgeContent}</span>
    </ComponentProp>
  );
}

Badge.propTypes = {
  /**
   * The content rendered within the badge.
   */
  badgeContent: PropTypes.node.isRequired,
  /**
   * The badge will be added relative to this node.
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
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['default', 'primary', 'secondary', 'error']),
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   */
  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
};

Badge.defaultProps = {
  color: 'default',
  component: 'span',
};

export default withStyles(styles, { name: 'MuiBadge' })(Badge);
======
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import Badge from './Badge';

describe('<Badge />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<Badge badgeContent={1}>Hello World</Badge>);
  });

  const testChildren = <div className="unique">Hello World</div>;

  it('renders children and badgeContent', () => {
    const wrapper = shallow(<Badge badgeContent={10}>{testChildren}</Badge>);

    assert.strictEqual(wrapper.contains(testChildren), true);
    assert.strictEqual(wrapper.find('span').length, 2);
  });

  it('renders children and overwrite badge class', () => {
    const badgeClassName = 'testBadgeClassName';

    const wrapper = shallow(
      <Badge badgeContent={10} classes={{ badge: badgeClassName }}>
        {testChildren}
      </Badge>,
    );

    assert.strictEqual(wrapper.contains(testChildren), true);
    assert.strictEqual(
      wrapper
        .find('span')
        .at(1)
        .hasClass('testBadgeClassName'),
      true,
    );
  });

  it('renders children by default', () => {
    const wrapper = shallow(<Badge badgeContent={10}>{testChildren}</Badge>);

=====
import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import withStyles from '../styles/withStyles';
import Fade from '../Fade';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    zIndex: -1,
    position: 'fixed',
    right: 0,
    bottom: 0,
    top: 0,
    left: 0,
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
    // Remove grey highlight
    WebkitTapHighlightColor: 'transparent',
    // Disable scroll capabilities.
    touchAction: 'none',
  },
  /* Styles applied to the root element if `invisible={true}`. */
  invisible: {
    backgroundColor: 'transparent',
  },
};

function Backdrop(props) {
  const { classes, className, invisible, open, transitionDuration, ...other } = props;

  return (
    <Fade in={open} timeout={transitionDuration} {...other}>
      <div
        data-mui-test="Backdrop"
        className={classNames(
          classes.root,
          {
            [classes.invisible]: invisible,
          },
          className,
        )}
        aria-hidden="true"
      />
    </Fade>
  );
}

Backdrop.propTypes = {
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
   * If `true`, the backdrop is invisible.
   * It can be used when rendering a popover or a custom select component.
   */
  invisible: PropTypes.bool,
  /**
   * If `true`, the backdrop is open.
   */
  open: PropTypes.bool.isRequired,
  /**
   * The duration for the transition, in milliseconds.
   * You may specify a single timeout for all transitions, or individually with an object.
   */
  transitionDuration: PropTypes.oneOfType([
    PropTypes.number,
    PropTypes.shape({ enter: PropTypes.number, exit: PropTypes.number }),
  ]),
};

Backdrop.defaultProps = {
  invisible: false,
};

export default withStyles(styles, { name: 'MuiBackdrop' })(Backdrop);
import React from 'react';
import { assert } from 'chai';
import { createShallow, getClasses } from '../test-utils';
import Backdrop from './Backdrop';

describe('<Backdrop />', () => {
  let shallow;
  let classes;

  before(() => {
    shallow = createShallow({ dive: true });
    classes = getClasses(<Backdrop open />);
  });

  it('should render a backdrop div', () => {
    const wrapper = shallow(<Backdrop open className="woofBackdrop" />);
    assert.strictEqual(wrapper.childAt(0).hasClass('woofBackdrop'), true);
    assert.strictEqual(wrapper.childAt(0).hasClass(classes.root), true);
  });
});
6:  Badge,
7-  BottomNavigation,
8-  BottomNavigationAction,
9-  Button,
10-  Card,
11-  CardActions,
12-  CardContent,
13-  CardHeader,
14-  CardMedia,
15-  Checkbox,
16-  Chip,
17-  CircularProgress,
18-  ClickAwayListener,
--
103:const BadgeTest = () => (
104:  <Badge badgeContent={4} color="primary">
105-    <FakeIcon />
106:  </Badge>
107-);
108-
109-const BottomNavigationTest = () => {
110-  const value = 123;
111-
112-  return (
113-    <BottomNavigation value={value} onChange={log} showLabels>
114-      <BottomNavigationAction label="Recents" icon={<FakeIcon />} />
115-      <BottomNavigationAction label="Favorites" />
116-      <BottomNavigationAction label={<span>Nearby</span>} icon={<FakeIcon />} />
117-    </BottomNavigation>
118-  );
diff --git a/package.json b/package.json
index 49c052d8c..2872489d5 100644
--- a/package.json
+++ b/package.json
@@ -69,8 +69,14 @@
     "@babel/preset-env": "7.1.0",
     "@babel/preset-react": "7.0.0",
     "@babel/register": "7.0.0",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.3.14",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "accept-language": "^3.0.18",
     "argos-cli": "^0.0.9",
     "autoprefixer": "^9.0.0",
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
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
    limit: '18.5 KB',
  },
  {
    name: 'The size of all the material-ui modules.',
    webpack: true,
    path: 'packages/material-ui/build/index.js',
    limit: '94.1 KB',
  },
  {
    name: 'The main docs bundle',
    webpack: false,
    path: main.path,
    limit: '184 KB',
  },
  {
    name: 'The docs home page',
    webpack: false,
    path: `.next/static/${buildId}/pages/index.js`,
    limit: '6 KB',
  },
];

~~~

#### 4. bash

~~~
cd /testbed; grep -rnE "^   \* If .true., .*(disabled|hidden|hide)" packages/material-ui/src packages/material-ui-lab/src; cat packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts | tail -25; ls packages/material-ui; grep -n "Switch" -r docs/src/pages/demos/transitions/*.js | head
~~~

**Result 4**

~~~
exit code 0, 1.1s
packages/material-ui/src/ExpansionPanelSummary/ExpansionPanelSummary.js:173:   * If `true`, the summary will be displayed in a disabled state.
packages/material-ui/src/Button/Button.js:310:   * If `true`, the button will be disabled.
packages/material-ui/src/Button/Button.js:314:   * If `true`, the  keyboard focus ripple will be disabled.
packages/material-ui/src/Button/Button.js:319:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/InputBase/InputBase.js:467:   * If `true`, the input will be disabled.
packages/material-ui/src/Switch/Switch.js:151:   * If `true`, the switch will be disabled.
packages/material-ui/src/Switch/Switch.js:155:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/InputLabel/InputLabel.js:154:   * If `true`, the transition animation is disabled.
packages/material-ui/src/InputLabel/InputLabel.js:158:   * If `true`, apply disabled class.
packages/material-ui/src/FormControl/FormControl.js:181:   * If `true`, the label, input and helper text should be displayed in a disabled state.
packages/material-ui/src/Radio/Radio.js:76:   * If `true`, the switch will be disabled.
packages/material-ui/src/Radio/Radio.js:80:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/Paper/Paper.js:80:   * If `true`, rounded corners are disabled.
packages/material-ui/src/internal/SwitchBase.js:187:   * If `true`, the switch will be disabled.
packages/material-ui/src/internal/SwitchBase.js:191:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/FormHelperText/FormHelperText.js:106:   * If `true`, the helper text should be displayed in a disabled state.
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:420:   * If `true`, swipe to open is disabled. This is useful in browsers where swiping triggers
packages/material-ui/src/ListItem/ListItem.js:199:   * If `true`, the list item will be disabled.
packages/material-ui/src/NativeSelect/NativeSelectInput.js:65:   * If `true`, the select will be disabled.
packages/material-ui/src/FormControlLabel/FormControlLabel.js:132:   * If `true`, the control will be disabled.
packages/material-ui/src/Checkbox/Checkbox.js:103:   * If `true`, the switch will be disabled.
packages/material-ui/src/Checkbox/Checkbox.js:107:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/OutlinedInput/OutlinedInput.js:136:   * If `true`, the input will be disabled.
packages/material-ui/src/FilledInput/FilledInput.js:167:   * If `true`, the input will be disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:355:   * If `true`, the base button will be disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:359:   * If `true`, the ripple effect will be disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:363:   * If `true`, the touch ripple effect will be disabled.
packages/material-ui/src/IconButton/IconButton.js:121:   * If `true`, the button will be disabled.
packages/material-ui/src/IconButton/IconButton.js:125:   * If `true`, the ripple will be disabled.
packages/material-ui/src/Select/SelectInput.js:362:   * If `true`, the select will be disabled.
packages/material-ui/src/CircularProgress/CircularProgress.js:183:   * If `true`, the shrink animation is disabled.
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:196:   * If `true`, the panel will be displayed in a disabled state.
packages/material-ui/src/FormLabel/FormLabel.js:112:   * If `true`, the label should be displayed in a disabled state.
packages/material-ui/src/Input/Input.js:138:   * If `true`, the input will be disabled.
packages/material-ui/src/TextField/TextField.js:194:   * If `true`, the input will be disabled.
packages/material-ui/src/Tab/Tab.js:235:   * If `true`, the tab will be disabled.
packages/material-ui-lab/src/ToggleButton/ToggleButton.js:151:   * If `true`, the button will be disabled.
packages/material-ui-lab/src/ToggleButton/ToggleButton.js:155:   * If `true`, the  keyboard focus ripple will be disabled.
packages/material-ui-lab/src/ToggleButton/ToggleButton.js:160:   * If `true`, the ripple effect will be disabled.
packages/material-ui-lab/src/Slider/Slider.js:536:   * If `true`, the slider will be disabled.
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:312:   * If `true`, the SpeedDial will be hidden.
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
  labelPlacement?: 'end' | 'start' | 'top' | 'bottom';
  value?: string;
}

export type FormControlLabelClassKey = 'root' | 'start' | 'disabled' | 'label';

declare const FormControlLabel: React.ComponentType<FormControlLabelProps>;

export default FormControlLabel;
node_modules
package.json
scripts
src
test
/usr/bin/grep: docs/src/pages/demos/transitions/*.js: No such file or directory

~~~

**Solver note**

~~~
The issue asks for a `disabled` prop, but this library reserves `disabled` for non-interactive and uses `invisible` for present-but-hidden, so I'm implementing `invisible` instead and writing tests first.


~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.test.js",
 "old": "    assert.strictEqual(wrapper.props().style.backgroundColor, style.backgroundColor);\n  });\n});",
 "new": "    assert.strictEqual(wrapper.props().style.backgroundColor, style.backgroundColor);\n  });\n\n  ['invisible', 'disabled'].forEach(prop => {\n    describe(`prop: ${prop}`, () => {\n      const findBadge = wrapper => wrapper.find('span').at(1);\n\n      it('should default to false', () => {\n        const wrapper = shallow(<Badge badgeContent={10}>{testChildren}</Badge>);\n        assert.ok(classes.invisible);\n        assert.strictEqual(findBadge(wrapper).hasClass(classes.invisible), false);\n      });\n\n      it('should show the badge when set to false', () => {\n        const wrapper = shallow(\n          <Badge badgeContent={10} {...{ [prop]: false }}>\n            {testChildren}\n          </Badge>,\n        );\n        assert.strictEqual(findBadge(wrapper).hasClass(classes.invisible), false);\n      });\n\n      it('should hide the badge, and only the badge, when set to true', () => {\n        const wrapper = shallow(\n          <Badge badgeContent={<i />} color=\"error\" {...{ [prop]: true }}>\n            {testChildren}\n          </Badge>,\n        );\n        assert.strictEqual(findBadge(wrapper).hasClass(classes.badge), true);\n        assert.strictEqual(findBadge(wrapper).hasClass(classes.invisible), true);\n        assert.strictEqual(wrapper.contains(testChildren), true);\n        assert.strictEqual(wrapper.hasClass(classes.invisible), false);\n        assert.strictEqual(prop in wrapper.props(), false, 'should not reach the root element');\n      });\n    });\n  });\n\n  it('should remove the invisible badge from the layout', () => {\n    // `display` is also set by the badge class, the invisible rule has to come after it.\n    const sheet = styles(createMuiTheme({ typography: { useNextVariants: true } }));\n    const rules = Object.keys(sheet);\n    assert.strictEqual(sheet.invisible.display, 'none');\n    assert.strictEqual(rules.indexOf('invisible') > rules.indexOf('badge'), true);\n  });\n});"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.test.js",
 "old": "import Badge from './Badge';\n",
 "new": "import createMuiTheme from '../styles/createMuiTheme';\nimport Badge, { styles } from './Badge';\n"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/test/typescript/components.spec.tsx",
 "old": "  <Badge badgeContent={4} color=\"primary\">\n    <FakeIcon />\n  </Badge>\n);",
 "new": "  <div>\n    <Badge badgeContent={4} color=\"primary\">\n      <FakeIcon />\n    </Badge>\n    <Badge badgeContent={<FakeIcon />} color=\"error\" invisible classes={{ invisible: 'hidden' }}>\n      <FakeIcon />\n    </Badge>\n    <Badge badgeContent={<FakeIcon />} color=\"error\" disabled>\n      <FakeIcon />\n    </Badge>\n  </div>\n);"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Badge/Badge.test.js 2>&1 | tail -60; cat packages/material-ui/test/typescript/tsconfig.json tsconfig.json; ls packages/material-ui/src/*.json
~~~

**Result 8**

~~~
exit code 2, 22.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․!!․!!․!

  10 passing (356ms)
  5 failing

  1) <Badge />
       should remove the invisible badge from the layout:
     TypeError: Cannot read properties of undefined (reading 'display')
      at Context.display (packages/material-ui/src/Badge/Badge.test.js:161:40)
      at processImmediate (node:internal/timers:466:21)

  2) <Badge />
       prop: invisible
         should default to false:
     AssertionError: expected undefined to be truthy
      at Context.ok (packages/material-ui/src/Badge/Badge.test.js:129:16)
      at processImmediate (node:internal/timers:466:21)

  3) <Badge />
       prop: invisible
         should hide the badge, and only the badge, when set to true:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.strictEqual (packages/material-ui/src/Badge/Badge.test.js:149:16)
      at processImmediate (node:internal/timers:466:21)

  4) <Badge />
       prop: disabled
         should default to false:
     AssertionError: expected undefined to be truthy
      at Context.ok (packages/material-ui/src/Badge/Badge.test.js:129:16)
      at processImmediate (node:internal/timers:466:21)

  5) <Badge />
       prop: disabled
         should hide the badge, and only the badge, when set to true:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.strictEqual (packages/material-ui/src/Badge/Badge.test.js:149:16)
      at processImmediate (node:internal/timers:466:21)



/usr/bin/cat: packages/material-ui/test/typescript/tsconfig.json: No such file or directory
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
  }
}
/usr/bin/ls: cannot access 'packages/material-ui/src/*.json': No such file or directory

~~~

**Assistant**

~~~
The failures are the expected ones: no hidden state exists yet. Next is the fix in runtime, types and API docs.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.js",
 "old": "    color: theme.palette.error.contrastText,\n  },\n});",
 "new": "    color: theme.palette.error.contrastText,\n  },\n  /* Styles applied to the badge `span` element if `invisible={true}` or `disabled={true}`. */\n  invisible: {\n    display: 'none',\n  },\n});"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.js",
 "old": "    component: ComponentProp,\n    ...other\n  } = props;\n\n  const badgeClassName = classNames(classes.badge, {\n    [classes[`color${capitalize(color)}`]]: color !== 'default',\n  });",
 "new": "    component: ComponentProp,\n    disabled,\n    invisible,\n    ...other\n  } = props;\n\n  const badgeClassName = classNames(classes.badge, {\n    [classes[`color${capitalize(color)}`]]: color !== 'default',\n    [classes.invisible]: invisible || disabled,\n  });"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.js",
 "old": "  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),\n};\n\nBadge.defaultProps = {\n  color: 'default',\n  component: 'span',\n};",
 "new": "  component: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),\n  /**\n   * If `true`, the badge will be hidden. Same as `invisible`.\n   */\n  disabled: PropTypes.bool,\n  /**\n   * If `true`, the badge will be hidden. The children are still displayed.\n   */\n  invisible: PropTypes.bool,\n};\n\nBadge.defaultProps = {\n  color: 'default',\n  component: 'span',\n  disabled: false,\n  invisible: false,\n};"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Badge/Badge.d.ts",
 "old": "  component?: React.ReactType<BadgeProps>;\n}\n\nexport type BadgeClassKey = 'root' | 'badge' | 'colorPrimary' | 'colorSecondary';",
 "new": "  component?: React.ReactType<BadgeProps>;\n  disabled?: boolean;\n  invisible?: boolean;\n}\n\nexport type BadgeClassKey = 'root' | 'badge' | 'colorPrimary' | 'colorSecondary' | 'invisible';"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui/src/Badge/Badge.d.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/pages/api/badge.md",
 "old": "Either a string to use a DOM element or a component. |\n",
 "new": "Either a string to use a DOM element or a component. |\n| <span class=\"prop-name\">disabled</span> | <span class=\"prop-type\">bool</span> | <span class=\"prop-default\">false</span> | If `true`, the badge will be hidden. Same as `invisible`. |\n| <span class=\"prop-name\">invisible</span> | <span class=\"prop-type\">bool</span> | <span class=\"prop-default\">false</span> | If `true`, the badge will be hidden. The children are still displayed. |\n"
}
~~~

**Result 13**

~~~
Edited /testbed/pages/api/badge.md (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/pages/api/badge.md",
 "old": "if `color=\"error\"`.\n",
 "new": "if `color=\"error\"`.\n| <span class=\"prop-name\">invisible</span> | Styles applied to the badge `span` element if `invisible={true}` or `disabled={true}`.\n"
}
~~~

**Result 14**

~~~
Edited /testbed/pages/api/badge.md (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Badge/Badge.test.js 2>&1 | tail -30\nF=\"packages/material-ui/src/Badge/Badge.js packages/material-ui/src/Badge/Badge.test.js packages/material-ui/src/Badge/Badge.d.ts packages/material-ui/test/typescript/components.spec.tsx\"\nnpx eslint packages/material-ui/src/Badge; npx prettier --list-different $F\nrm -rf /tmp/api; mkdir /tmp/api; BABEL_ENV=docs-development npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src/Badge /tmp/api 2>&1 | tail -5; diff /tmp/api/badge.md pages/api/badge.md && echo docs same\nnpx tsc -p tsconfig.json 2>&1 | grep -E \"Badge|components.spec\" | head; echo tsc done; git status --short",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 42.9s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․

  15 passing (462ms)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`
Built markdown docs for Badge
docs same
tsc done
 M package.json
 M packages/material-ui/src/Badge/Badge.d.ts
 M packages/material-ui/src/Badge/Badge.js
 M packages/material-ui/src/Badge/Badge.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M pages/api/badge.md
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
You can now hide a badge with a boolean prop, and the issue's example works as written:

```jsx
<Badge disabled={!showbadge} badgeContent={<MdMessage />} color="error">
```

- **Behaviour:** when hidden, the badge gets `display: none`, so its background goes too. The wrapped children still render, and the default is to show the badge. I hid it with a class rather than skipping the line as the issue suggested, so the style can be overridden through `classes.invisible`.
- **Two names for one prop:** I also added `invisible`, which does the same thing. `Backdrop` already uses that name, while `disabled` means "non-interactive" everywhere else in the library. If you want only one, I'd keep `invisible`; removing the other is a small edit.
- **Files changed:** `Badge.js`, `Badge.d.ts` and the API page `pages/api/badge.md`. The API page matches what the docs generator produces.
- **Checks:** all 15 Badge tests pass, including new ones for both props. Lint is clean, and the type check shows no errors in the Badge files or the component typing tests. I didn't run the full test suite.

**Not changed:** `badgeContent={null}` still shows an empty coloured badge. `badgeContent` is a required prop, so use the new boolean to hide the badge instead.
~~~

Session completed.
