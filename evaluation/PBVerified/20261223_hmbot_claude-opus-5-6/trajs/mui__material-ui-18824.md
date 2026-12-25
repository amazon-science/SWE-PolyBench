# mui__material-ui-18824

Local evaluation result: resolved.

Submitted patch SHA-256: `8bc0f1c3d64f69b25d02a2d9542dd1725adaa5faa51ef4222e36a3a611bfe595`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd packages/material-ui/src; git log --oneline | head -3; git status --short | head; cat Paper/Paper.js Paper/Paper.d.ts Paper/Paper.test.js; ls Paper Card AppBar ExpansionPanel; cat Card/Card.js Card/Card.d.ts Card/Card.test.js
~~~

**Result 1**

~~~
exit code 0, 0.7s
ad6fe1bfc [blog] November 2019 Update (#18805)
86b540205 [l10n] Add Romanian (roRO) locale (#18825)
500084342 [core] Fix @material-ui/lab homepage url (#18823)
 M ../../../package.json
 M ../../../yarn.lock
?? ../../../custom-reporter.js
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';

export const styles = theme => {
  const elevations = {};
  theme.shadows.forEach((shadow, index) => {
    elevations[`elevation${index}`] = {
      boxShadow: shadow,
    };
  });

  return {
    /* Styles applied to the root element. */
    root: {
      backgroundColor: theme.palette.background.paper,
      color: theme.palette.text.primary,
      transition: theme.transitions.create('box-shadow'),
    },
    /* Styles applied to the root element if `square={false}`. */
    rounded: {
      borderRadius: theme.shape.borderRadius,
    },
    ...elevations,
  };
};

const Paper = React.forwardRef(function Paper(props, ref) {
  const {
    classes,
    className,
    component: Component = 'div',
    square = false,
    elevation = 1,
    ...other
  } = props;

  if (process.env.NODE_ENV !== 'production') {
    if (classes[`elevation${elevation}`] === undefined) {
      console.error(`Material-UI: this elevation \`${elevation}\` is not implemented.`);
    }
  }

  return (
    <Component
      className={clsx(
        classes.root,
        classes[`elevation${elevation}`],
        {
          [classes.rounded]: !square,
        },
        className,
      )}
      ref={ref}
      {...other}
    />
  );
});

Paper.propTypes = {
  /**
   * The content of the component.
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
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   */
  component: PropTypes.elementType,
  /**
   * Shadow depth, corresponds to `dp` in the spec.
   * It accepts values between 0 and 24 inclusive.
   */
  elevation: PropTypes.number,
  /**
   * If `true`, rounded corners are disabled.
   */
  square: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiPaper' })(Paper);
import * as React from 'react';
import { StandardProps } from '..';

export interface PaperProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, PaperClassKey> {
  component?: React.ElementType<React.HTMLAttributes<HTMLElement>>;
  elevation?: number;
  square?: boolean;
}

export type PaperClassKey =
  | 'root'
  | 'rounded'
  | 'elevation0'
  | 'elevation1'
  | 'elevation2'
  | 'elevation3'
  | 'elevation4'
  | 'elevation5'
  | 'elevation6'
  | 'elevation7'
  | 'elevation8'
  | 'elevation9'
  | 'elevation10'
  | 'elevation11'
  | 'elevation12'
  | 'elevation13'
  | 'elevation14'
  | 'elevation15'
  | 'elevation16'
  | 'elevation17'
  | 'elevation18'
  | 'elevation19'
  | 'elevation20'
  | 'elevation21'
  | 'elevation22'
  | 'elevation23'
  | 'elevation24';

declare const Paper: React.ComponentType<PaperProps>;

export default Paper;
import React from 'react';
import { assert } from 'chai';
import { createMount, createShallow, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import Paper from './Paper';
import { createMuiTheme, ThemeProvider } from '../styles';
import consoleErrorMock from 'test/utils/consoleErrorMock';

describe('<Paper />', () => {
  let mount;
  let shallow;
  let classes;

  beforeEach(() => {
    consoleErrorMock.spy();
  });

  afterEach(() => {
    consoleErrorMock.reset();
  });

  before(() => {
    mount = createMount({ strict: true });
    shallow = createShallow({ dive: true });
    classes = getClasses(<Paper />);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Paper />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'header',
  }));

  describe('prop: square', () => {
    it('can disable the rounded class', () => {
      const wrapper = mount(<Paper square>Hello World</Paper>);
      assert.strictEqual(wrapper.find(`.${classes.root}`).some(`.${classes.rounded}`), false);
    });

    it('adds a rounded class to the root when omitted', () => {
      const wrapper = mount(<Paper>Hello World</Paper>);
      assert.strictEqual(wrapper.find(`.${classes.root}`).every(`.${classes.rounded}`), true);
    });
  });

  it('should set the elevation elevation class', () => {
    const wrapper = shallow(<Paper elevation={16}>Hello World</Paper>);
    assert.strictEqual(
      wrapper.hasClass(classes.elevation16),
      true,
      'should have the 16 elevation class',
    );
    wrapper.setProps({ elevation: 24 });
    assert.strictEqual(
      wrapper.hasClass(classes.elevation24),
      true,
      'should have the 24 elevation class',
    );
    wrapper.setProps({ elevation: 2 });
    assert.strictEqual(
      wrapper.hasClass(classes.elevation2),
      true,
      'should have the 2 elevation class',
    );
  });

  it('warns if the given `elevation` is not implemented in the theme', () => {
    mount(<Paper elevation={25} />);

    assert.strictEqual(consoleErrorMock.callCount(), 1);
    assert.include(
      consoleErrorMock.args()[0][0],
      'Material-UI: this elevation `25` is not implemented.',
    );
  });

  it('allows custom elevations via theme.shadows', () => {
    const theme = createMuiTheme();
    theme.shadows.push('20px 20px');
    const wrapper = mount(
      <ThemeProvider theme={theme}>
        <Paper data-testid="paper" classes={{ elevation25: 'custom-elevation' }} elevation={25} />
      </ThemeProvider>,
    );

    assert.strictEqual(wrapper.find('div[data-testid="paper"]').hasClass('custom-elevation'), true);
  });
});
AppBar:
AppBar.d.ts
AppBar.js
AppBar.test.js
index.d.ts
index.js

Card:
Card.d.ts
Card.js
Card.test.js
index.d.ts
index.js

ExpansionPanel:
ExpansionPanel.d.ts
ExpansionPanel.js
ExpansionPanel.test.js
ExpansionPanelContext.js
index.d.ts
index.js

Paper:
Paper.d.ts
Paper.js
Paper.test.js
index.d.ts
index.js
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import Paper from '../Paper';
import withStyles from '../styles/withStyles';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    overflow: 'hidden',
  },
};

const Card = React.forwardRef(function Card(props, ref) {
  const { classes, className, raised = false, ...other } = props;

  return (
    <Paper
      className={clsx(classes.root, className)}
      elevation={raised ? 8 : 1}
      ref={ref}
      {...other}
    />
  );
});

Card.propTypes = {
  /**
   * The content of the component.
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
   * If `true`, the card will use raised styling.
   */
  raised: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiCard' })(Card);
import * as React from 'react';
import { StandardProps } from '..';
import { PaperProps } from '../Paper';

export interface CardProps extends StandardProps<PaperProps, CardClassKey> {
  raised?: boolean;
}

export type CardClassKey = 'root';

declare const Card: React.ComponentType<CardProps>;

export default Card;
import React from 'react';
import { assert } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import Card from './Card';
import Paper from '../Paper';

describe('<Card />', () => {
  let mount;
  let classes;

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<Card />);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Card />, () => ({
    classes,
    inheritComponent: Paper,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
  }));

  it('when raised should render Paper with 8dp', () => {
    const wrapper = mount(<Card raised />);
    assert.strictEqual(wrapper.find(Paper).props().elevation, 8);
  });
});

~~~

#### 2. bash

~~~
cat package.json | head -60; grep -rln "Paper" packages/*/src docs/src/pages/components docs/pages/api --include=* | head -80; cat docs/pages/api/paper.md docs/pages/api/card.md; ls docs/src/pages/components/{paper,cards}; cat docs/src/pages/components/paper/paper.md docs/src/pages/components/cards/cards.md
~~~

**Result 2**

~~~
exit code 0, 0.3s
{
  "version": "4.7.2",
  "private": true,
  "scripts": {
    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
    "deduplicate": "node scripts/deduplicate.js",
    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN",
    "build:codesandbox": "lerna run --parallel --scope \"@material-ui/*\" build",
    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
    "docs:build": "yarn workspace docs build",
    "docs:build-sw": "yarn workspace docs build-sw",
    "docs:deploy": "yarn workspace docs deploy",
    "docs:dev": "yarn workspace docs dev",
    "docs:export": "yarn workspace docs export",
    "docs:icons": "yarn workspace docs icons",
    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:start": "yarn workspace docs icons",
    "docs:i18n": "cross-env BABEL_ENV=test babel-node ./docs/scripts/i18n.js",
    "docs:typescript": "yarn workspace docs typescript:transpile:dev",
    "docs:typescript:check": "yarn workspace docs typescript",
    "docs:typescript:formatted": "yarn workspace docs typescript:transpile",
    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
    "framer:build": "yarn workspace framer build",
    "jsonlint": "yarn --silent jsonlint:files | xargs -n1 jsonlint -q -c && echo \"jsonlint: no lint errors\"",
    "jsonlint:files": "find . -name \"*.json\" | grep -v -f .eslintignore",
    "lint": "eslint . --cache --report-unused-disable-directives",
    "lint:ci": "eslint . --report-unused-disable-directives",
    "lint:fix": "eslint . --cache --fix",
    "prettier": "node ./scripts/prettier.js",
    "prettier:all": "node ./scripts/prettier.js write",
    "size:snapshot": "node scripts/sizeSnapshot/create",
    "size:why": "size-limit --why packages/material-ui/build/index.js",
    "start": "yarn docs:dev",
    "test": "yarn lint && yarn typescript && yarn test:coverage",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
    "test:umd": "node packages/material-ui/test/umd/run.js",
    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
    "test:watch": "yarn test:unit --watch",
    "typescript": "lerna run typescript --parallel"
  },
  "devDependencies": {
    "@babel/cli": "^7.7.4",
    "@babel/core": "^7.7.4",
    "@babel/node": "^7.7.4",
    "@babel/plugin-proposal-class-properties": "^7.7.4",
    "@babel/plugin-proposal-object-rest-spread": "^7.7.4",
    "@babel/plugin-transform-object-assign": "^7.7.4",
    "@babel/plugin-transform-runtime": "^7.7.4",
    "@babel/preset-env": "^7.7.4",
    "@babel/preset-react": "^7.7.4",
    "@babel/register": "^7.7.4",
    "@testing-library/dom": "^6.8.1",
    "@testing-library/react": "^9.3.2",
    "@types/chai": "^5.2.2",
    "@types/chai-dom": "^1.11.3",
    "@types/enzyme": "^3.10.3",
    "@types/format-util": "^1.0.4",
packages/material-ui-codemod/src/v0.15.0/import-path.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
packages/material-ui/src/index.d.ts
packages/material-ui/src/Grid/Grid.spec.tsx
packages/material-ui/src/Paper/Paper.test.js
packages/material-ui/src/Paper/index.d.ts
packages/material-ui/src/Paper/Paper.js
packages/material-ui/src/Paper/index.js
packages/material-ui/src/Paper/Paper.d.ts
packages/material-ui/src/Stepper/Stepper.d.ts
packages/material-ui/src/Stepper/Stepper.js
packages/material-ui/src/Stepper/Stepper.test.js
packages/material-ui/src/index.js
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js
packages/material-ui/src/SnackbarContent/SnackbarContent.js
packages/material-ui/src/SnackbarContent/SnackbarContent.d.ts
packages/material-ui/src/SnackbarContent/SnackbarContent.test.js
packages/material-ui/src/Menu/Menu.test.js
packages/material-ui/src/Menu/Menu.js
packages/material-ui/src/Menu/Menu.d.ts
packages/material-ui/src/MobileStepper/MobileStepper.d.ts
packages/material-ui/src/MobileStepper/MobileStepper.js
packages/material-ui/src/MobileStepper/MobileStepper.test.js
packages/material-ui/src/Popover/Popover.test.js
packages/material-ui/src/Popover/Popover.d.ts
packages/material-ui/src/Popover/Popover.js
packages/material-ui/src/AppBar/AppBar.test.js
packages/material-ui/src/AppBar/AppBar.d.ts
packages/material-ui/src/AppBar/AppBar.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/Drawer/Drawer.test.js
packages/material-ui/src/Drawer/Drawer.js
packages/material-ui/src/Drawer/Drawer.d.ts
packages/material-ui/src/Select/Select.test.js
packages/material-ui/src/Select/SelectInput.js
packages/material-ui/src/ExpansionPanel/ExpansionPanel.d.ts
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js
packages/material-ui/src/ExpansionPanel/ExpansionPanel.test.js
packages/material-ui/src/Dialog/Dialog.js
packages/material-ui/src/Dialog/Dialog.d.ts
packages/material-ui/src/Dialog/Dialog.test.js
packages/material-ui/src/Card/Card.d.ts
packages/material-ui/src/Card/Card.js
packages/material-ui/src/Card/Card.test.js
docs/src/pages/components/steppers/
...[1865 characters omitted]...
n of the Paper React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import Paper from '@material-ui/core/Paper';
// or
import { Paper } from '@material-ui/core';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node</span> |  | The content of the component. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">component</span> | <span class="prop-type">elementType</span> | <span class="prop-default">'div'</span> | The component used for the root node. Either a string to use a DOM element or a component. |
| <span class="prop-name">elevation</span> | <span class="prop-type">number</span> | <span class="prop-default">1</span> | Shadow depth, corresponds to `dp` in the spec. It accepts values between 0 and 24 inclusive. |
| <span class="prop-name">square</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, rounded corners are disabled. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element (native element).

## CSS

- Style sheet name: `MuiPaper`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiPaper-root</span> | Styles applied to the root element.
| <span class="prop-name">rounded</span> | <span class="prop-name">.MuiPaper-rounded</span> | Styles applied to the root element if `square={false}`.
| <span class="prop-name">elevation0</span> | <span class="prop-name">.MuiPaper-elevation0</span> |
| <span class="prop-name">elevation1</span> | <span class="prop-name">.MuiPaper-elevation1</span> |
| <span class="prop-name">elevation2</span> | <span class="prop-name">.MuiPaper-elevation2</span> |
| <span class="prop-name">elevation3</span> | <span class="prop-name">.MuiPaper-elevation3</span> |
| <span class="prop-name">elevation4</span> | <span class="prop-name">.MuiPaper-elevation4</span> |
| <span class="prop-name">elevation5</span> | <span class="prop-name">.MuiPaper-elevation5</span> |
| <span class="prop-name">elevation6</span> | <span class="prop-name">.MuiPaper-elevation6</span> |
| <span class="prop-name">elevation7</span> | <span class="prop-name">.MuiPaper-elevation7</span> |
| <span class="prop-name">elevation8</span> | <span class="prop-name">.MuiPaper-elevation8</span> |
| <span class="prop-name">elevation9</span> | <span class="prop-name">.MuiPaper-elevation9</span> |
| <span class="prop-name">elevation10</span> | <span class="prop-name">.MuiPaper-elevation10</span> |
| <span class="prop-name">elevation11</span> | <span class="prop-name">.MuiPaper-elevation11</span> |
| <span class="prop-name">elevation12</span> | <span class="prop-name">.MuiPaper-elevation12</span> |
| <span class="prop-name">elevation13</span> | <span class="prop-name">.MuiPaper-elevation13</span> |
| <span class="prop-name">elevation14</span> | <span class="prop-name">.MuiPaper-elevation14</span> |
| <span class="prop-name">elevation15</span> | <span class="prop-name">.MuiPaper-elevation15</span> |
| <span class="prop-name">elevation16</span> | <span class="prop-name">.MuiPaper-elevation16</span> |
| <span class="prop-name">elevation17</span> | <span class="prop-name">.MuiPaper-elevation17</span> |
| <span class="prop-name">elevation18</span> | <span class="prop-name">.MuiPaper-elevation18</span> |
| <span class="prop-name">elevation19</span> | <span class="prop-name">.MuiPaper-elevation19</span> |
| <span class="prop-name">elevation20</span> | <span class="prop-name">.MuiPaper-elevation20</span> |
| <span class="prop-name">elevation21</span> | <span class="prop-name">.MuiPaper-elevation21</span> |
| <span class="prop-name">elevation22</span> | <span class="prop-name">.MuiPaper-elevation22</span> |
| <span class="prop-name">elevation23</span> | <span class="prop-name">.MuiPaper-elevation23</span> |
| <span class="prop-name">elevation24</span> | <span class="prop-name">.MuiPaper-elevation24</span> |

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/Paper/Paper.js) for more detail.

## Demos

- [Cards](/components/cards/)
- [Paper](/components/paper/)

---
filename: /packages/material-ui/src/Card/Card.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Card API

<p class="description">The API documentation of the Card React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import Card from '@material-ui/core/Card';
// or
import { Card } from '@material-ui/core';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node</span> |  | The content of the component. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">raised</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the card will use raised styling. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element ([Paper](/api/paper/)).

## CSS

- Style sheet name: `MuiCard`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiCard-root</span> | Styles applied to the root element.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/Card/Card.js) for more detail.

## Inheritance

The props of the [Paper](/api/paper/) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api/#spread).

## Demos

- [Cards](/components/cards/)

docs/src/pages/components/cards:
ImgMediaCard.js
ImgMediaCard.tsx
MediaCard.js
MediaCard.tsx
MediaControlCard.js
MediaControlCard.tsx
RecipeReviewCard.js
RecipeReviewCard.tsx
SimpleCard.js
SimpleCard.tsx
cards-aa.md
cards-de.md
cards-es.md
cards-fr.md
cards-ja.md
cards-pt.md
cards-ru.md
cards-zh.md
cards.md

docs/src/pages/components/paper:
PaperSheet.js
PaperSheet.tsx
paper-aa.md
paper-de.md
paper-es.md
paper-fr.md
paper-ja.md
paper-pt.md
paper-ru.md
paper-zh.md
paper.md
---
title: Paper React component
components: Paper
---

# Paper

<p class="description">In Material Design, the physical properties of paper are translated to the screen. </p>

The background of an application resembles the flat, opaque texture of a sheet of paper, and an application’s behavior mimics paper’s ability to be re-sized, shuffled, and bound together in multiple sheets.

{{"demo": "pages/components/paper/PaperSheet.js", "bg": true}}
---
title: Card React component
components: Card, CardActionArea, CardActions, CardContent, CardHeader, CardMedia, Collapse, Paper
---

# Card

<p class="description">Cards contain content and actions about a single subject.</p>

[Cards](https://material.io/design/components/cards.html) are surfaces that display content and actions on a single topic.

They should be easy to scan for relevant and actionable information. Elements, like text and images, should be placed on them in a way that clearly indicates hierarchy.

## Simple Card

Although cards can support multiple actions, UI controls, and an overflow menu, use restraint and remember that cards are entry points to more complex and detailed information.

{{"demo": "pages/components/cards/SimpleCard.js", "bg": true}}

## Complex Interaction

On desktop, card content can expand.

{{"demo": "pages/components/cards/RecipeReviewCard.js", "bg": true}}

## Media

Example of a card using an image to reinforce the content.

{{"demo": "pages/components/cards/MediaCard.js", "bg": true}}

By default, we use the combination of a `<div>` element and a *background image* to display the media. It can be problematic in some situations. For instance, you might want to display a video or a responsive image. Use the `component` property for these use cases:

{{"demo": "pages/components/cards/ImgMediaCard.js", "bg": true}}

> ⚠️ When `component="img"`, CardMedia relies on `object-fit` for centering the image. It's not supported by IE 11.

## UI Controls

Supplemental actions within the card are explicitly called out using icons, text, and UI controls, typically placed at the bottom of the card.

Here's an example of a media control card.

{{"demo": "pages/components/cards/MediaControlCard.js", "bg": true}}

~~~

#### 3. bash

~~~
cd packages/material-ui/src; grep -rn "variant" --include=*.d.ts . | head -50; grep -rn "outlined" --include=*.js . | grep -v test | head -40; grep -rn "theme.palette.divider" --include=*.js . | head; cat ExpansionPanel/ExpansionPanel.js AppBar/AppBar.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
./Button/Button.d.ts:18:    variant?: 'text' | 'outlined' | 'contained';
./Avatar/Avatar.d.ts:11:    variant?: 'circle' | 'rounded' | 'square';
./InputLabel/InputLabel.d.ts:13:  variant?: 'standard' | 'outlined' | 'filled';
./FormControl/FormControl.d.ts:15:    variant?: 'standard' | 'outlined' | 'filled';
./FormControl/useFormControl.d.ts:7:type ContextFromPropsKey = 'disabled' | 'error' | 'hiddenLabel' | 'margin' | 'required' | 'variant';
./Chip/Chip.d.ts:16:    variant?: 'default' | 'outlined';
./LinearProgress/LinearProgress.d.ts:9:  variant?: 'determinate' | 'indeterminate' | 'buffer' | 'query';
./InputAdornment/InputAdornment.d.ts:10:  variant?: 'standard' | 'outlined' | 'filled';
./ButtonGroup/ButtonGroup.d.ts:14:    variant?: 'text' | 'outlined' | 'contained';
./FormHelperText/FormHelperText.d.ts:13:  variant?: 'standard' | 'outlined' | 'filled';
./NativeSelect/NativeSelectInput.d.ts:12:  variant?: 'standard' | 'outlined' | 'filled';
./NativeSelect/NativeSelect.d.ts:12:  variant?: 'standard' | 'outlined' | 'filled';
./Menu/Menu.d.ts:16:  variant?: 'menu' | 'selectedMenu';
./Table/Tablelvl2Context.d.ts:4:  variant: 'head' | 'body' | 'footer';
./TableCell/TableCell.d.ts:22:  variant?: 'head' | 'body' | 'footer';
./MobileStepper/MobileStepper.d.ts:13:  variant?: 'text' | 'dots' | 'progress';
./Badge/Badge.d.ts:49:   * The variant to use.
./Badge/Badge.d.ts:51:  variant?: 'standard' | 'dot';
./styles/responsiveFontSizes.d.ts:9:  variants?: ThemeStyle[];
./Typography/Typography.d.ts:23:  variant?: Style | 'inherit';
./Typography/Typography.d.ts:24:  variantMapping?: Partial<Record<Style, string>>;
./Drawer/Drawer.d.ts:24:  variant?: 'permanent' | 'persistent' | 'temporary';
./Divider/Divider.d.ts:8:    variant?: 'fullWidth' | 'inset' | 'middle';
./Fab/Fab.d.ts:11:    variant?: 'round' | 'extended';
./Select/SelectInput.d.ts:30:  variant?: 'standard' | 'outlined' | 'filled';
./Select/Select.d.ts:25:  variant?: 'standard' | 'outlined' | 'filled';
./Toolbar/Toolbar.d.ts:8:  variant?: 'regular' | 'dense';
./MenuList/MenuList.d.ts:9:  variant?: 'menu' | 'selectedMenu';
./CircularProgress/CircularProgress.d.ts:11:  variant?: 'determinate' | 'indeterminate' | 'static';
./Tabs/Tabs.d.ts:18:    variant?: 'standard' | 'scrollable' | 'fullWidth';
./TextField/TextField.d.ts:50:  variant?: 'standard';
./TextField/TextField.d.ts:59:  variant: 'filled';
./TextField/TextField.d.ts:68:  variant: 'outlined';
./Button/Button.js:69:  /* Styles applied to the root element if `variant="outlined"`. */
./Button/Button.js:70:  outlined: {
./Button/Button.js:79:  /* Styles applied to the root element if `variant="outlined"` and `color="primary"`. */
./Button/Button.js:80:  outlinedPrimary: {
./Button/Button.js:92:  /* Styles applied to the root element if `variant="outlined"` and `color="secondary"`. */
./Button/Button.js:93:  outlinedSecondary: {
./Button/Button.js:196:  /* Styles applied to the root element if `size="small"` and `variant="outlined"`. */
./Button/Button.js:197:  outlinedSizeSmall: {
./Button/Button.js:201:  /* Styles applied to the root element if `size="large"` and `variant="outlined"`. */
./Button/Button.js:202:  outlinedSizeLarge: {
./Button/Button.js:402:  variant: PropTypes.oneOf(['text', 'outlined', 'contained']),
./InputLabel/InputLabel.js:69:  /* Styles applied to the root element if `variant="outlined"`. */
./InputLabel/InputLabel.js:70:  outlined: {
./InputLabel/InputLabel.js:119:          [classes.outlined]: fcs.variant === 'outlined',
./InputLabel/InputLabel.js:186:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
./FormControl/FormControl.js:256:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
./Chip/Chip.js:126:    /* Styles applied to the root element if `variant="outlined"`. */
./Chip/Chip.js:127:    outlined: {
./Chip/Chip.js:154:    /* Styles applied to the root element if `variant="outlined"` and `color="primary"`. */
./Chip/Chip.js:155:    outlinedPrimary: {
./Chip/Chip.js:162:    /* Styles applied to the root element if `variant="outlined"` and `color="secondary"`. */
./Chip/Chip.js:163:    outlinedSecondary: {
./Chip/Chip.js:245:    /* Styles applied to the deleteIcon element if `color="primary"` and `variant="outlined"`. */
./Chip/Chip.js:252:    /* Styles applied to the deleteIcon element if `color="secondary"` and `variant="outlined"`. */
./Chip/Chip.js:325:        color !== 'default' && variant !== 'outlined',
./Chip/Chip.js:327:        color !== 'default' && variant === 'outlined',
./Chip/Chip.js:386:          [classes.outlined]: variant === 'outlined',
./Chip/Chip.js:387:          [classes.outlinedPrimary]: variant === 'outlined' && color === 'primary',
./Chip/Chip.js:388:          [classes.outlinedSecondary]: variant === 'outlined' && color === 'secondary',
./Chip/Chip.js:489:  variant: PropTypes.oneOf(['default', 'outlined']),
./InputAdornment/InputAdornment.js:141:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
./ButtonGroup/ButtonGroup.js:90:  /* Styles applied to the children if `variant="outlined"`. */
./ButtonGroup/ButtonGroup.js:92:  /* Styles applied to the children if `variant="outlined"` and `orientation="horizontal"`. */
./ButtonGroup/ButtonGroup.js:101:  /* Styles applied to the children if `variant="outlined"` and `orientation="vertical"`. */
./ButtonGroup/ButtonGroup.js:110:  /* Styles applied to the children if `variant="outlined"` and `color="primary"`. */
./ButtonGroup/ButtonGroup.js:116:  /* Styles applied to the children if `variant="outlined"` and `color="secondary"`. */
./ButtonGroup/ButtonGroup.js:172:    variant = 'outlined',
./ButtonGroup/ButtonGroup.js:285:  variant: PropTypes.oneOf(['text', 'outlined', 'contained']),
./FormHelperText/FormHelperText.js:33:  /* Styles applied to the root element if `variant="filled"` or `variant="outlined"`. */
./FormHelperText/FormHelperText.js:72:          [classes.contained]: fcs.variant === 'filled' || fcs.variant === 'outlined',
./DialogContent/DialogContent
...[1376 characters omitted]...
create(['margin'], transition),
      '&:before': {
        position: 'absolute',
        left: 0,
        top: -1,
        right: 0,
        height: 1,
        content: '""',
        opacity: 1,
        backgroundColor: theme.palette.divider,
        transition: theme.transitions.create(['opacity', 'background-color'], transition),
      },
      '&:first-child': {
        '&:before': {
          display: 'none',
        },
      },
      '&$expanded': {
        margin: '16px 0',
        '&:first-child': {
          marginTop: 0,
        },
        '&:last-child': {
          marginBottom: 0,
        },
        '&:before': {
          opacity: 0,
        },
      },
      '&$expanded + &': {
        '&:before': {
          display: 'none',
        },
      },
      '&$disabled': {
        backgroundColor: theme.palette.action.disabledBackground,
      },
    },
    /* Styles applied to the root element if `square={false}`. */
    rounded: {
      borderRadius: 0,
      '&:first-child': {
        borderTopLeftRadius: theme.shape.borderRadius,
        borderTopRightRadius: theme.shape.borderRadius,
      },
      '&:last-child': {
        borderBottomLeftRadius: theme.shape.borderRadius,
        borderBottomRightRadius: theme.shape.borderRadius,
        // Fix a rendering issue on Edge
        '@supports (-ms-ime-align: auto)': {
          borderBottomLeftRadius: 0,
          borderBottomRightRadius: 0,
        },
      },
    },
    /* Styles applied to the root element if `expanded={true}`. */
    expanded: {},
    /* Styles applied to the root element if `disabled={true}`. */
    disabled: {},
  };
};

const ExpansionPanel = React.forwardRef(function ExpansionPanel(props, ref) {
  const {
    children: childrenProp,
    classes,
    className,
    defaultExpanded = false,
    disabled = false,
    expanded: expandedProp,
    onChange,
    square = false,
    TransitionComponent = Collapse,
    TransitionProps,
    ...other
  } = props;

  const { current: isControlled } = React.useRef(expandedProp != null);
  const [expandedState, setExpandedState] = React.useState(defaultExpanded);
  const expanded = isControlled ? expandedProp : expandedState;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (isControlled !== (expandedProp != null)) {
        console.error(
          [
            `Material-UI: A component is changing ${
              isControlled ? 'a ' : 'an un'
            }controlled ExpansionPanel to be ${isControlled ? 'un' : ''}controlled.`,
            'Elements should not switch from uncontrolled to controlled (or vice versa).',
            'Decide between using a controlled or uncontrolled ExpansionPanel ' +
              'element for the lifetime of the component.',
            'More info: https://fb.me/react-controlled-components',
          ].join('\n'),
        );
      }
    }, [expandedProp, isControlled]);
  }

  const handleChange = React.useCallback(
    event => {
      if (!isControlled) {
        setExpandedState(!expanded);
      }

      if (onChange) {
        onChange(event, !expanded);
      }
    },
    [expanded, isControlled, onChange],
  );

  const [summary, ...children] = React.Children.toArray(childrenProp);
  const contextValue = React.useMemo(() => ({ expanded, disabled, toggle: handleChange }), [
    expanded,
    disabled,
    handleChange,
  ]);

  return (
    <Paper
      className={clsx(
        classes.root,
        {
          [classes.expanded]: expanded,
          [classes.disabled]: disabled,
          [classes.rounded]: !square,
        },
        className,
      )}
      ref={ref}
      square={square}
      {...other}
    >
      <ExpansionPanelContext.Provider value={contextValue}>
        {summary}
      </ExpansionPanelContext.Provider>
      <TransitionComponent in={expanded} timeout="auto" {...TransitionProps}>
        <div aria-labelledby={summary.props.id} id={summary.props['aria-controls']} role="region">
          {children}
        </div>
      </TransitionComponent>
    </Paper>
  );
});

ExpansionPanel.propTypes = {
  /**
   * The content of the expansion panel.
   */
  children: chainPropTypes(PropTypes.node.isRequired, props => {
    const summary = React.Children.toArray(props.children)[0];
    if (isFragment(summary)) {
      return new Error(
        "Material-UI: the ExpansionPanel doesn't accept a Fragment as a child. " +
          'Consider providing an array instead.',
      );
    }

    if (!React.isValidElement(summary)) {
      return new Error(
        'Material-UI: expected the first child of ExpansionPanel to be a valid element.',
      );
    }

    return null;
  }),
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
   * If `true`, expands the panel by default.
   */
  defaultExpanded: PropTypes.bool,
  /**
   * If `true`, the panel will be displayed in a disabled state.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, expands the panel, otherwise collapse it.
   * Setting this prop enables control over the panel.
   */
  expanded: PropTypes.bool,
  /**
   * Callback fired when the expand/collapse state is changed.
   *
   * @param {object} event The event source of the callback.
   * @param {boolean} expanded The `expanded` state of the panel.
   */
  onChange: PropTypes.func,
  /**
   * @ignore
   */
  square: PropTypes.bool,
  /**
   * The component used for the collapse effect.
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Props applied to the `Transition` element.
   */
  TransitionProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiExpansionPanel' })(ExpansionPanel);
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import capitalize from '../utils/capitalize';
import Paper from '../Paper';

export const styles = theme => {
  const backgroundColorDefault =
    theme.palette.type === 'light' ? theme.palette.grey[100] : theme.palette.grey[900];

  return {
    /* Styles applied to the root element. */
    root: {
      display: 'flex',
      flexDirection: 'column',
      width: '100%',
      boxSizing: 'border-box', // Prevent padding issue with the Modal and fixed positioned AppBar.
      zIndex: theme.zIndex.appBar,
      flexShrink: 0,
    },
    /* Styles applied to the root element if `position="fixed"`. */
    positionFixed: {
      position: 'fixed',
      top: 0,
      left: 'auto',
      right: 0,
      '@media print': {
        // Prevent the app bar to be visible on each printed page.
        position: 'absolute',
      },
    },
    /* Styles applied to the root element if `position="absolute"`. */
    positionAbsolute: {
      position: 'absolute',
      top: 0,
      left: 'auto',
      right: 0,
    },
    /* Styles applied to the root element if `position="sticky"`. */
    positionSticky: {
      // ⚠️ sticky is not supported by IE 11.
      position: 'sticky',
      top: 0,
      left: 'auto',
      right: 0,
    },
    /* Styles applied to the root element if `position="static"`. */
    positionStatic: {
      position: 'static',
      transform: 'translateZ(0)', // Make sure we can see the elevation.
    },
    /* Styles applied to the root element if `position="relative"`. */
    positionRelative: {
      position: 'relative',
    },
    /* Styles applied to the root element if `color="default"`. */
    colorDefault: {
      backgroundColor: backgroundColorDefault,
      color: theme.palette.getContrastText(backgroundColorDefault),
    },
    /* Styles applied to the root element if `color="primary"`. */
    colorPrimary: {
      backgroundColor: theme.palette.primary.main,
      color: theme.palette.primary.contrastText,
    },
    /* Styles applied to the root element if `color="secondary"`. */
    colorSecondary: {
      backgroundColor: theme.palette.secondary.main,
      color: theme.palette.secondary.contrastText,
    },
  };
};

const AppBar = React.forwardRef(function AppBar(props, ref) {
  const { classes, className, color = 'primary', position = 'fixed', ...other } = props;

  return (
    <Paper
      square
      component="header"
      elevation={4}
      className={clsx(
        classes.root,
        classes[`position${capitalize(position)}`],
        {
          [classes[`color${capitalize(color)}`]]: color !== 'inherit',
          'mui-fixed': position === 'fixed', // Useful for the Dialog
        },
        className,
      )}
      ref={ref}
      {...other}
    />
  );
});

AppBar.propTypes = {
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
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   */
  color: PropTypes.oneOf(['default', 'inherit', 'primary', 'secondary']),
  /**
   * The positioning type. The behavior of the different options is described
   * [in the MDN web docs](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Positioning).
   * Note: `sticky` is not universally supported and will fall back to `static` when unavailable.
   */
  position: PropTypes.oneOf(['absolute', 'fixed', 'relative', 'static', 'sticky']),
};

export default withStyles(styles, { name: 'MuiAppBar' })(AppBar);

~~~

#### 4. bash

~~~
cd packages/material-ui; cat src/MobileStepper/MobileStepper.d.ts; grep -rn "PaperProps" --include=*.d.ts --include=*.ts --include=*.tsx src ../material-ui-lab/src test ; grep -n "Paper\|variant" src/MobileStepper/MobileStepper.js src/Drawer/Drawer.js src/Stepper/Stepper.js src/SnackbarContent/SnackbarContent.js src/ExpansionPanel/ExpansionPanel.js; cat package.json | grep -n typescript; ls test/typescript src/Paper src/Chip; grep -n "Paper\|Card\|MobileStepper" -r test/typescript | head -40; grep -n "StandardProps" -A12 src/index.d.ts | head -40; cat src/Stepper/Stepper.d.ts
~~~

**Result 4**

~~~
exit code 0, 0.4s
import * as React from 'react';
import { StandardProps } from '..';
import { PaperProps } from '../Paper';
import { LinearProgressProps } from '../LinearProgress';

export interface MobileStepperProps extends StandardProps<PaperProps, MobileStepperClassKey> {
  activeStep?: number;
  backButton: React.ReactElement;
  LinearProgressProps?: Partial<LinearProgressProps>;
  nextButton: React.ReactElement;
  position?: 'bottom' | 'top' | 'static';
  steps: number;
  variant?: 'text' | 'dots' | 'progress';
}

export type MobileStepperClassKey =
  | 'root'
  | 'positionBottom'
  | 'positionTop'
  | 'positionStatic'
  | 'dots'
  | 'dot'
  | 'dotActive'
  | 'progress';

declare const MobileStepper: React.ComponentType<MobileStepperProps>;

export default MobileStepper;
src/Paper/Paper.d.ts:4:export interface PaperProps
src/Paper/Paper.d.ts:40:declare const Paper: React.ComponentType<PaperProps>;
src/Stepper/Stepper.d.ts:3:import { PaperProps } from '../Paper';
src/Stepper/Stepper.d.ts:7:export interface StepperProps extends StandardProps<PaperProps, StepperClasskey> {
src/SnackbarContent/SnackbarContent.d.ts:3:import { PaperProps } from '../Paper';
src/SnackbarContent/SnackbarContent.d.ts:5:export interface SnackbarContentProps extends StandardProps<PaperProps, SnackbarContentClassKey> {
src/Menu/Menu.d.ts:4:import { PaperProps } from '../Paper';
src/Menu/Menu.d.ts:13:  PaperProps?: Partial<PaperProps>;
src/MobileStepper/MobileStepper.d.ts:3:import { PaperProps } from '../Paper';
src/MobileStepper/MobileStepper.d.ts:6:export interface MobileStepperProps extends StandardProps<PaperProps, MobileStepperClassKey> {
src/Popover/Popover.d.ts:3:import { PaperProps } from '../Paper';
src/Popover/Popover.d.ts:31:  PaperProps?: Partial<PaperProps>;
src/AppBar/AppBar.d.ts:2:import { PaperProps } from '../Paper';
src/AppBar/AppBar.d.ts:4:export interface AppBarProps extends StandardProps<PaperProps, AppBarClassKey> {
src/styles/props.d.ts:68:import { PaperProps } from '../Paper';
src/styles/props.d.ts:173:  MuiPaper: PaperProps;
src/Drawer/Drawer.d.ts:5:import { PaperProps } from '../Paper';
src/Drawer/Drawer.d.ts:20:  PaperProps?: Partial<PaperProps>;
src/ExpansionPanel/ExpansionPanel.d.ts:4:import { PaperProps } from '../Paper';
src/ExpansionPanel/ExpansionPanel.d.ts:7:  extends StandardProps<PaperProps, ExpansionPanelClassKey, 'onChange'> {
src/Dialog/Dialog.d.ts:3:import { PaperProps } from '../Paper';
src/Dialog/Dialog.d.ts:13:  PaperComponent?: React.ComponentType<PaperProps>;
src/Dialog/Dialog.d.ts:14:  PaperProps?: Partial<PaperProps>;
src/Card/Card.d.ts:3:import { PaperProps } from '../Paper';
src/Card/Card.d.ts:5:export interface CardProps extends StandardProps<PaperProps, CardClassKey> {
src/MobileStepper/MobileStepper.js:5:import Paper from '../Paper';
src/MobileStepper/MobileStepper.js:37:  /* Styles applied to the dots container if `variant="dots"`. */
src/MobileStepper/MobileStepper.js:42:  /* Styles applied to each dot if `variant="dots"`. */
src/MobileStepper/MobileStepper.js:50:  /* Styles applied to a dot if `variant="dots"` and this is the active step. */
src/MobileStepper/MobileStepper.js:54:  /* Styles applied to the Linear Progress component if `variant="progress"`. */
src/MobileStepper/MobileStepper.js:70:    variant = 'dots',
src/MobileStepper/MobileStepper.js:75:    <Paper
src/MobileStepper/MobileStepper.js:83:      {variant === 'text' && (
src/MobileStepper/MobileStepper.js:88:      {variant === 'dots' && (
src/MobileStepper/MobileStepper.js:100:      {variant === 'progress' && (
src/MobileStepper/MobileStepper.js:103:          variant="determinate"
src/MobileStepper/MobileStepper.js:109:    </Paper>
src/MobileStepper/MobileStepper.js:116:   * Defines which dot is highlighted when the variant is 'dots'.
src/MobileStepper/MobileStepper.js:149:   * The variant to use.
src/MobileStepper/MobileStepper.js:151:  variant: PropTypes.oneOf(['text', 'dots', 'progress']),
src/Drawer/Drawer.js:8:import Paper from '../Paper';
src/Drawer/Drawer.js:16:  /* Styles applied to the root element if `variant="permanent or persistent"`. */
src/Drawer/Drawer.js:20:  /* Styles applied to the `Paper` component. */
src/Drawer/Drawer.js:37:  /* Styles applied to the `Paper` component if `anchor="left"`. */
src/Drawer/Drawer.js:42:  /* Styles applied to the `Paper` component if `anchor="right"`. */
src/Drawer/Drawer.js:47:  /* Styles applied to the `Paper` component if `anchor="top"`. */
src/Drawer/Drawer.js:56:  /* Styles applied to the `Paper` component if `anchor="bottom"`. */
src/Drawer/Drawer.js:65:  /* Styles applied to the `Paper` component if `anchor="left"` and `variant` is not "temporary". */
src/Drawer/Drawer.js:69:  /* Styles applied to the `Paper` component if `anchor="top"` and `variant` is not "temporary". */
src/Drawer/Drawer.js:73:  /* Styles applied to the `Paper` component if `anchor="right"` and `variant` is not "temporary". */
src/Drawer/Drawer.js:77:  /* Styles applied to the `Paper` component if `anchor="bottom"` and `variant` is not "temporary". */
src/Drawer/Drawer.js:103: * when `variant="temporary"` is set.
src/Drawer/Drawer.js:116:    PaperProps = {},
src/Drawer/Drawer.js:119:    variant = 'temporary',
src/Drawer/Drawer.js:134:    <Paper
src/Drawer/Drawer.js:135:      elevation={variant === 'temporary' ? elevation : 0}
src/Drawer/Drawer.js:141:          [classes[`paperAnchorDocked${capitalize(anchor)}`]]: variant !== 'temporary',
src/Drawer/Drawer.js:143:        PaperProps.className,
src/Drawer/Drawer.js:145:      {...PaperProps}
src/Drawer/Drawer.js:148:    </Paper>
src/Drawer/Drawer.js:151:  if (variant === 'permanent') {
src/Drawer/Drawer.js:171:  if (variant === 'persistent') {
src/Drawer/Drawer.js:179:  // variant === temporary
src/Drawer/Drawer.js:241:   * Props applied to the [`Paper`](/api/paper/) element.
src/Drawer/Drawer.js:243:  PaperProps: PropTypes.object,
src/Drawer/Drawer.js:257:   * The variant to use.
src/Drawer/Drawer.js:259:  variant: PropTypes.oneOf(['permanent', 'persistent', 'temporary']),
src/Stepper/Stepper.js:5:import Paper from '../Paper';
src/Stepper/Stepper.js:84:    <Paper
src/Stepper/Stepper.js:99:    </Paper>
src/SnackbarContent/SnackbarContent.js:5:import Paper from '../Paper';
src/SnackbarContent/SnackbarContent.js:48:    <Paper
src/SnackbarContent/SnackbarContent.js:50:      variant="body2"
src/SnackbarContent/SnackbarContent.js:51:      variantMapping={{
src/SnackbarContent/SnackbarContent.js:64:    </Paper>
src/ExpansionPanel/ExpansionPanel.js:7:import Paper from '../Paper';
src/ExpansionPanel/ExpansionPanel.js:141:    <Paper
src/ExpansionPanel/ExpansionPanel.js:163:    </Paper>
37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"
src/Chip:
Chip.d.ts
Chip.js
Chip.test.js
index.d.ts
index.js

src/Paper:
Paper.d.ts
Paper.js
Paper.test.js
index.d.ts
index.js

test/typescript:
OverridableComponent.spec.tsx
colors.spec.ts
components.spec.tsx
hoc-interop.spec.tsx
styles.spec.tsx
stylingComparison.spec.tsx
test/typescript/components.spec.tsx:10:  Card,
test/typescript/components.spec.tsx:11:  CardActions,
test/typescript/components.spec.tsx:12:  CardContent,
test/typescript/components.spec.tsx:13:  CardHeader,
test/typescript/components.spec.tsx:14:  CardMedia,
test/typescript/components.spec.tsx:51:  MobileStepper,
test/typescript/components.spec.tsx:52:  Paper,
test/typescript/components.spec.tsx:206:const CardTest = () => (
test/typescript/components.spec.tsx:207:  <Card>
test/typescript/components.spec.tsx:208:    <CardContent>
test/typescript/components.spec.tsx:219:    </CardContent>
test/typescript/components.spec.tsx:220:    <CardActions>
test/typescript/components.spec.tsx:222:    </CardActions>
test/typescript/components.spec.tsx:223:  </Card>
test/typescript/components.spec.tsx:226:const CardMediaTest = () => (
test/typescript/components.spec.tsx:227:  <Card>
test/typescript/components.spec.tsx:228:    <CardHeader
test/typescript/components.spec.tsx:233:    <CardMedia image="src.png" component="div">
test/typescript/components.spec.tsx:235:    </CardMedia>
test/typescript/components.spec.tsx:236:    <CardContent>
test/typescript/components.spec.tsx:241:    </CardContent>
test/typescript/components.spec.tsx:242:    <CardActions disableSpacing>
test/typescript/components.spec.tsx:252:    </CardActions>
test/typescript/components.spec.tsx:254:      <CardContent>
test/typescript/components.spec.tsx:280:      </CardContent>
test/typescript/components.spec.tsx:282:  </Card>
test/typescript/components.spec.tsx:510:  <Grid component={Paper} container>
test/typescript/components.spec.tsx:623:const PaperTest = () => (
test/typescript/components.spec.tsx:624:  <Paper elevation={4}>
test/typescript/components.spec.tsx:629:      Paper can be used to build surface or other elements for your application.
test/typescript/components.spec.tsx:631:  </Paper>
test/typescript/components.spec.tsx:768:  class DotsMobileStepper extends React.Component<{
test/typescript/components.spec.tsx:795:        <MobileStepper
test/typescript/components.spec.tsx:838:      <Paper className={classes.paper}>
test/typescript/components.spec.tsx:874:      </Paper>
test/typescript/components.spec.tsx:1037:  <Paper ref={genericRef} />;
test/typescript/components.spec.tsx:1038:  <Paper ref={divRef} />;
test/typescript/components.spec.tsx:1040:  <Paper ref={inputRef} />;
test/typescript/components.spec.tsx:1043:  <Paper
19:export type StandardProps<C, ClassKey extends string, Removals extends keyof C = never> = Omit<
20-  C,
21-  'classes' | Removals
22-> &
23-  StyledComponentProps<ClassKey> & {
24-    className?: string;
25-    ref?: C extends { ref?: infer RefType } ? RefType : React.Ref<unknown>;
26-    style?: React.CSSProperties;
27-  };
28-
29-export type PaletteType = 'light' | 'dark';
30-export interface Color {
31-  50: string;
import * as React from 'react';
import { StandardProps } from '..';
import { PaperProps } from '../Paper';

export type Orientation = 'horizontal' | 'vertical';

export interface StepperProps extends StandardProps<PaperProps, StepperClasskey> {
  activeStep?: number;
  alternativeLabel?: boolean;
  children: React.ReactNode;
  connector?: React.ReactElement | React.ReactNode;
  nonLinear?: boolean;
  orientation?: Orientation;
}

export type StepperClasskey = 'root' | 'horizontal' | 'vertical' | 'alternativeLabel';

declare const Stepper: React.ComponentType<StepperProps>;

export default Stepper;

~~~

#### 5. bash

~~~
cat docs/src/pages/components/cards/SimpleCard.tsx docs/src/pages/components/paper/PaperSheet.tsx; grep -rn "SimpleCard\|PaperSheet" docs test --include=*.js --include=*.md --include=*.ts --include=*.tsx -l | grep -v node_modules; git log --oneline -8 -- packages/material-ui/src/Avatar/Avatar.js; git log -3 --stat --format='%h %s' -S"'rounded' | 'square'" -- packages/material-ui/src/Avatar; cat scripts/generateProptypes.ts | head -60; grep -n "Styles applied" docs/src/modules/utils/generateMarkdown.js | head; cat .mocharc.js
~~~

**Result 5**

~~~
exit code 1, 0.6s
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import Card from '@material-ui/core/Card';
import CardActions from '@material-ui/core/CardActions';
import CardContent from '@material-ui/core/CardContent';
import Button from '@material-ui/core/Button';
import Typography from '@material-ui/core/Typography';

const useStyles = makeStyles({
  card: {
    minWidth: 275,
  },
  bullet: {
    display: 'inline-block',
    margin: '0 2px',
    transform: 'scale(0.8)',
  },
  title: {
    fontSize: 14,
  },
  pos: {
    marginBottom: 12,
  },
});

export default function SimpleCard() {
  const classes = useStyles();
  const bull = <span className={classes.bullet}>•</span>;

  return (
    <Card className={classes.card}>
      <CardContent>
        <Typography className={classes.title} color="textSecondary" gutterBottom>
          Word of the Day
        </Typography>
        <Typography variant="h5" component="h2">
          be
          {bull}
          nev
          {bull}o{bull}
          lent
        </Typography>
        <Typography className={classes.pos} color="textSecondary">
          adjective
        </Typography>
        <Typography variant="body2" component="p">
          well meaning and kindly.
          <br />
          {'"a benevolent smile"'}
        </Typography>
      </CardContent>
      <CardActions>
        <Button size="small">Learn More</Button>
      </CardActions>
    </Card>
  );
}
import React from 'react';
import { Theme, createStyles, makeStyles } from '@material-ui/core/styles';
import Paper from '@material-ui/core/Paper';
import Typography from '@material-ui/core/Typography';

const useStyles = makeStyles((theme: Theme) =>
  createStyles({
    root: {
      padding: theme.spacing(3, 2),
    },
  }),
);

export default function PaperSheet() {
  const classes = useStyles();

  return (
    <Paper className={classes.root}>
      <Typography variant="h5" component="h3">
        This is a sheet of paper.
      </Typography>
      <Typography component="p">
        Paper can be used to build surface or other elements for your application.
      </Typography>
    </Paper>
  );
}
docs/src/pages/components/cards/SimpleCard.tsx
docs/src/pages/components/cards/cards.md
docs/src/pages/components/cards/cards-zh.md
docs/src/pages/components/cards/cards-es.md
docs/src/pages/components/cards/SimpleCard.js
docs/src/pages/components/cards/cards-fr.md
docs/src/pages/components/cards/cards-de.md
docs/src/pages/components/cards/cards-ru.md
docs/src/pages/components/cards/cards-ja.md
docs/src/pages/components/cards/cards-pt.md
docs/src/pages/components/paper/paper-de.md
docs/src/pages/components/paper/paper-pt.md
docs/src/pages/components/paper/paper-ja.md
docs/src/pages/components/paper/PaperSheet.js
docs/src/pages/components/paper/PaperSheet.tsx
docs/src/pages/components/paper/paper-fr.md
docs/src/pages/components/paper/paper-ru.md
docs/src/pages/components/paper/paper-zh.md
docs/src/pages/components/paper/paper-es.md
docs/src/pages/components/paper/paper.md
f8464a1ba [Avatar] Fallback images when fails to load (#18711)
a54729e64 [Avatar] Tip about what srcset can be used for (#18366)
21fb133f8 [Avatar] Add square variant and documentation (#18116)
e168bc694 [core] Batch small changes (#18041)
0d5af7da3 [Avatar] Revert #17694, correct the API docs, add tests (#18026)
67f6bdadd [Avatar] Allow to set src and children (#17694)
cb1d09fc2 [Chip] Update style to match the specification (#17584)
d183b449d [docs] Add custom default props handler (#15473)
a973b2f8e [Avatar] Add missing 'fallback' AvatarClassKey (#18717)

 packages/material-ui/src/Avatar/Avatar.d.ts | 9 ++++++++-
 1 file changed, 8 insertions(+), 1 deletion(-)
21fb133f8 [Avatar] Add square variant and documentation (#18116)

 packages/material-ui/src/Avatar/Avatar.d.ts | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
import * as path from 'path';
import * as fse from 'fs-extra';
import * as ttp from 'typescript-to-proptypes';
import * as prettier from 'prettier';
import * as globCallback from 'glob';
import { promisify } from 'util';
import * as _ from 'lodash';
import { fixBabelGeneratorIssues, fixLineEndings } from '../docs/scripts/helpers';

const glob = promisify(globCallback);

const ignoreCache = process.argv.includes('--disable-cache');
const verbose = process.argv.includes('--verbose');

enum GenerateResult {
  Success,
  Skipped,
  NoComponent,
  Failed,
}

const tsconfig = ttp.loadConfig(path.resolve(__dirname, '../tsconfig.json'));

const prettierConfig = prettier.resolveConfig.sync(process.cwd(), {
  config: path.join(__dirname, '../prettier.config.js'),
});

async function generateProptypes(
  tsFile: string,
  jsFile: string,
  program: ttp.ts.Program,
): Promise<GenerateResult> {
  const proptypes = ttp.parseFromProgram(tsFile, program, {
    shouldResolveObject: ({ name }) => {
      if (name.toLowerCase().endsWith('classes') || name === 'theme' || name.endsWith('Props')) {
        return false;
      }
      return undefined;
    },
  });

  if (proptypes.body.length === 0) {
    return GenerateResult.NoComponent;
  }

  proptypes.body.forEach(component => {
    component.types.forEach(prop => {
      if (prop.name === 'classes' && prop.jsDoc) {
        prop.jsDoc += '\nSee [CSS API](#css) below for more details.';
      } else if (prop.name === 'children' && !prop.jsDoc) {
        prop.jsDoc = 'The content of the component.';
      } else if (!prop.jsDoc) {
        prop.jsDoc = '@ignore';
      }
    });
  });

  const jsContent = await fse.readFile(jsFile, 'utf8');

  const result = ttp.inject(proptypes, jsContent, {
/usr/bin/cat: .mocharc.js: No such file or directory

~~~

#### 6. bash

~~~
cd packages/material-ui; cat src/SnackbarContent/SnackbarContent.js src/SnackbarContent/SnackbarContent.d.ts src/SnackbarContent/SnackbarContent.test.js; sed -n 60,112p src/MobileStepper/MobileStepper.js; cat src/MobileStepper/MobileStepper.test.js | head -60; cat src/Dialog/DialogContext.d.ts; git log --oneline -5 -- src/SnackbarContent/SnackbarContent.js; git log -S'variantMapping' --oneline -- src/SnackbarContent/SnackbarContent.js; grep -n "Paper" -B2 -A8 src/Typography/Typography.js | head -20; sed -n 610,635p test/typescript/components.spec.tsx; sed -n 760,830p test/typescript/components.spec.tsx; ls src/*/*.spec.tsx
~~~

**Result 6**

~~~
exit code 0, 0.8s
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import withStyles from '../styles/withStyles';
import Paper from '../Paper';
import Typography from '../Typography';
import { emphasize } from '../styles/colorManipulator';

export const styles = theme => {
  const emphasis = theme.palette.type === 'light' ? 0.8 : 0.98;
  const backgroundColor = emphasize(theme.palette.background.default, emphasis);

  return {
    /* Styles applied to the root element. */
    root: {
      color: theme.palette.getContrastText(backgroundColor),
      backgroundColor,
      display: 'flex',
      alignItems: 'center',
      flexWrap: 'wrap',
      padding: '6px 16px',
      borderRadius: theme.shape.borderRadius,
      flexGrow: 1,
      [theme.breakpoints.up('sm')]: {
        flexGrow: 'initial',
        minWidth: 288,
      },
    },
    /* Styles applied to the message wrapper element. */
    message: {
      padding: '8px 0',
    },
    /* Styles applied to the action wrapper element if `action` is provided. */
    action: {
      display: 'flex',
      alignItems: 'center',
      marginLeft: 'auto',
      paddingLeft: 16,
      marginRight: -8,
    },
  };
};

const SnackbarContent = React.forwardRef(function SnackbarContent(props, ref) {
  const { action, classes, className, message, role = 'alert', ...other } = props;

  return (
    <Paper
      component={Typography}
      variant="body2"
      variantMapping={{
        body1: 'div',
        body2: 'div',
      }}
      role={role}
      square
      elevation={6}
      className={clsx(classes.root, className)}
      ref={ref}
      {...other}
    >
      <div className={classes.message}>{message}</div>
      {action ? <div className={classes.action}>{action}</div> : null}
    </Paper>
  );
});

SnackbarContent.propTypes = {
  /**
   * The action to display.
   */
  action: PropTypes.node,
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
   * The message to display.
   */
  message: PropTypes.node,
  /**
   * The role of the SnackbarContent. If the Snackbar requires focus
   * to be closed, the `alertdialog` role should be used instead.
   */
  role: PropTypes.oneOf(['alert', 'alertdialog']),
};

export default withStyles(styles, { name: 'MuiSnackbarContent' })(SnackbarContent);
import * as React from 'react';
import { StandardProps } from '..';
import { PaperProps } from '../Paper';

export interface SnackbarContentProps extends StandardProps<PaperProps, SnackbarContentClassKey> {
  action?: React.ReactNode;
  message?: React.ReactNode;
}

export type SnackbarContentClassKey = 'root' | 'message' | 'action';

declare const SnackbarContent: React.ComponentType<SnackbarContentProps>;

export default SnackbarContent;
import React from 'react';
import { expect } from 'chai';
import { createClientRender } from 'test/utils/createClientRender';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import Paper from '../Paper';
import SnackbarContent from './SnackbarContent';

describe('<SnackbarContent />', () => {
  let mount;
  let classes;
  const render = createClientRender({ strict: true });

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<SnackbarContent message="message" />);
  });

  describeConformance(<SnackbarContent message="conform?" />, () => ({
    classes,
    inheritComponent: Paper,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
    after: () => mount.cleanUp(),
  }));

  describe('prop: action', () => {
    it('should render the action', () => {
      const action = <span>action</span>;
      const { container } = render(
        <SnackbarContent message="message" data-testid="action" action={action} />,
      );
      expect(container.querySelector(`.${classes.action}`)).to.have.class(classes.action);
      expect(container.querySelector(`.${classes.action}`)).to.contain('span');
    });

    it('should render an array of elements', () => {
      const action0 = <span key={0}>action0</span>;
      const action1 = <span key={1}>action1</span>;
      const { getByText } = render(
        <SnackbarContent message="message" action={[action0, action1]} />,
      );
      expect(getByText('action0')).to.not.be.null;
      expect(getByText('action1')).to.not.be.null;
    });
  });

  describe('prop: message', () => {
    it('should render the message', () => {
      const message = 'message prop text';
      const { getByRole } = render(<SnackbarContent message={<span>{message}</span>} />);
      expect(getByRole('alert')).to.have.text(message);
    });
  });

  describe('prop: role', () => {
    it('renders the default role', () => {
      const { getByRole } = render(<SnackbarContent message="alert message" />);
      expect(getByRole('alert')).to.have.text('alert message');
    });

    it('can override the role', () => {
      const { queryByRole } = render(
        <SnackbarContent message="alertdialog message" role="alertdialog" />,
      );
      expect(queryByRole('alertdialog')).to.have.text('alertdialog message');
    });
  });
});
const MobileStepper = React.forwardRef(function MobileStepper(props, ref) {
  const {
    activeStep = 0,
    backButton,
    classes,
    className,
    LinearProgressProps,
    nextButton,
    position = 'bottom',
    steps,
    variant = 'dots',
    ...other
  } = props;

  return (
    <Paper
      square
      elevation={0}
      className={clsx(classes.root, classes[`position${capitalize(position)}`], className)}
      ref={ref}
      {...other}
    >
      {backButton}
      {variant === 'text' && (
        <React.Fragment>
          {activeStep + 1} / {steps}
        </React.Fragment>
      )}
      {variant === 'dots' && (
        <div className={classes.dots}>
          {[...new Array(steps)].map((_, index) => (
            <div
              key={index}
              className={clsx(classes.dot, {
                [classes.dotActive]: index === activeStep,
              })}
            />
          ))}
        </div>
      )}
      {variant === 'progress' && (
        <LinearProgress
          className={classes.progress}
          variant="determinate"
          value={Math.ceil((activeStep / (steps - 1)) * 100)}
          {...LinearProgressProps}
        />
      )}
      {nextButton}
    </Paper>
  );
});

import React from 'react';
import { assert } from 'chai';
import { createMount, getClasses, findOutermostIntrinsic } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import KeyboardArrowLeft from '../internal/svg-icons/KeyboardArrowLeft';
import KeyboardArrowRight from '../internal/svg-icons/KeyboardArrowRight';
import Paper from '../Paper';
import Button from '../Button/Button';
import LinearProgress from '../LinearProgress';
import MobileStepper from './MobileStepper';

describe('<MobileStepper />', () => {
  let mount;
  let classes;
  const defaultProps = {
    steps: 2,
    nextButton: (
      <Button aria-label="next">
        Next
        <KeyboardArrowRight />
      </Button>
    ),
    backButton: (
      <Button aria-label="back">
        <KeyboardArrowLeft />
        Back
      </Button>
    ),
  };

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<MobileStepper {...defaultProps} />);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<MobileStepper {...defaultProps} />, () => ({
    classes,
    inheritComponent: Paper,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
  }));

  it('should render a Paper with 0 elevation', () => {
    const wrapper = mount(<MobileStepper {...defaultProps} />);
    assert.strictEqual(wrapper.find(Paper).props().elevation, 0);
  });

  it('should render with the bottom class if position prop is set to bottom', () => {
    const wrapper = mount(<MobileStepper {...defaultProps} position="bottom" />);
    assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.positionBottom), true);
  });

  it('should render with the top class if position prop is set to top', () => {
    const wrapper = mount(<MobileStepper {...defaultProps} position="top" />);
    assert.strictEqual(findOutermostIntrinsic(wrapper).hasClass(classes.positionTop), true);
/usr/bin/cat: src/Dialog/DialogContext.d.ts: No such file or directory
187917a56 [Snackbar] Change default role from 'alertdialog' to 'alert' (#17897)
d2055bc63 [docs] Extract inherited component from test (#15562)
25ea3bf3e [Snackbar] Match the new specification (#15122)
aa196b41b [Typography] Better defaults (#15100)
8a13bc294 [core] forward innerRef for certain components (#14536)
6a92083d6 [Typography] Remove deprecated Typography variants and v4 changes (#14562)
        }}
        // 'false' is not assignable to true | undefined
        button={false} // $ExpectError
        ref={elem => {
          // previous error throws type checker off. Since this is an error anyway
          // `any` is fine
          elem; // $ExpectType any
        }}
      />
    </Menu>
  );
};

const PaperTest = () => (
  <Paper elevation={4}>
    <Typography variant="h5" component="h3">
      This is a sheet of paper.
    </Typography>
    <Typography variant="body1" component="p">
      Paper can be used to build surface or other elements for your application.
    </Typography>
  </Paper>
);

const CircularProgressTest = () => (
  <div>
        }
        action={action}
      />
    </div>
  );
};

const StepperTest = () =>
  class DotsMobileStepper extends React.Component<{
    classes: { root: string };
  }> {
    state = {
      activeStep: 0,
    };

    handleNext = () => {
      this.setState({
        activeStep: this.state.activeStep + 1,
      });
    };

    handleBack = () => {
      this.setState({
        activeStep: this.state.activeStep - 1,
      });
    };

    render() {
      const classes = this.props.classes;
      const defaultProps = {
        steps: 2,
        nextButton: <Button>Next</Button>,
        backButton: <Button>Back</Button>,
      };
      return (
        <MobileStepper
          variant="dots"
          steps={6}
          position="static"
          activeStep={this.state.activeStep}
          className={classes.root}
          {...defaultProps}
        />
      );
    }
  };

const TableTest = () => {
  const styles = (theme: Theme) => {
    const backgroundColor: string = theme.palette.secondary.light;
    return createStyles({
      paper: {
        width: '100%',
        marginTop: theme.spacing(3),
        backgroundColor,
        overflowX: 'auto',
      },
    });
  };

  let id = 0;
  function createData(name: string, calories: number, fat: number, carbs: number, protein: number) {
    id += 1;
    return { id, name, calories, fat, carbs, protein };
  }

  const data = [
    createData('Frozen yoghurt', 159, 6.0, 24, 4.0),
    createData('Ice cream sandwich', 237, 9.0, 37, 4.3),
    createData('Eclair', 262, 16.0, 24, 6.0),
    createData('Cupcake', 305, 3.7, 67, 4.3),
src/Box/Box.spec.tsx
src/Button/Button.spec.tsx
src/Grid/Grid.spec.tsx
src/List/List.spec.tsx
src/ListItem/ListItem.spec.tsx
src/Popper/Popper.spec.tsx
src/TablePagination/TablePagination.spec.tsx
src/TextField/TextField.spec.tsx
src/withMobileDialog/withMobileDialog.spec.tsx
src/withWidth/withWidth.spec.tsx

~~~

#### 7. bash

~~~
{
 "command": "cd packages/material-ui; grep -n \"variant\" -r src/ExpansionPanel src/Dialog/Dialog.js src/Popover src/Menu/Menu.js src/AppBar src/Select/SelectInput.js; grep -rn \"<Paper\" ../../packages/*/src ../../docs/src --include=*.js -A6 | grep -n variant; sed -n 80,150p src/Avatar/Avatar.js; cat src/Avatar/Avatar.d.ts; (time npx tsc -p tsconfig.test.json) 2>&1 | tail -20; cat tsconfig.test.json; cat ../../docs/pages/api/snackbar-content.md | sed -n 25,60p",
 "timeout_s": 600
}
~~~

**Result 7**

~~~
exit code 0, 6.4s
src/Menu/Menu.js:52:    variant = 'selectedMenu',
src/Menu/Menu.js:86:   * in a `variant="selectedMenu"` it's the first `selected` item
src/Menu/Menu.js:110:      if (variant === 'selectedMenu' && child.props.selected) {
src/Menu/Menu.js:158:        variant={variant}
src/Menu/Menu.js:252:   * The variant to use. Use `menu` to prevent selected items from impacting the initial focus
src/Menu/Menu.js:255:  variant: PropTypes.oneOf(['menu', 'selectedMenu']),
src/Select/SelectInput.js:56:    variant = 'standard',
src/Select/SelectInput.js:327:          classes[variant],
src/Select/SelectInput.js:365:        className={clsx(classes.icon, classes[`icon${capitalize(variant)}`], {
src/Select/SelectInput.js:523:   * The variant to use.
src/Select/SelectInput.js:525:  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
77:../../packages/material-ui/src/SnackbarContent/SnackbarContent.js-50-      variant="body2"
78:../../packages/material-ui/src/SnackbarContent/SnackbarContent.js-51-      variantMapping={{
108:../../packages/material-ui/src/Drawer/Drawer.js-135-      elevation={variant === 'temporary' ? elevation : 0}
140:../../docs/src/modules/components/Ad.js-31-      <Typography variant="body2" display="block" component="span" gutterBottom>
143:../../docs/src/modules/components/Ad.js-34-      <Typography variant="body2" display="block" component="span" gutterBottom>
161:../../docs/src/pages/discover-more/languages/Languages.js-28-                <Typography variant="body2">{language.text}</Typography>
192:../../docs/src/pages/getting-started/templates/blog/Sidebar.js-26-        <Typography variant="h6" gutterBottom>
197:../../docs/src/pages/getting-started/templates/blog/Sidebar.js-31-      <Typography variant="h6" gutterBottom className={classes.sidebarSection}>
200:../../docs/src/pages/getting-started/templates/checkout/Checkout.js-106-          <Typography component="h1" variant="h4" align="center">
426:../../docs/src/pages/components/paper/PaperSheet.js-17-      <Typography variant="h5" component="h3">
434:../../docs/src/pages/components/app-bar/BottomAppBar.js-107-        <Typography className={classes.text} variant="h5" gutterBottom>
484:../../docs/src/pages/components/grid/CSSGrid.js-55-      <Typography variant="subtitle1" gutterBottom>
648:../../docs/src/pages/components/tabs/IconLabelTabs.js-30-        variant="fullWidth"
664:../../docs/src/pages/components/tabs/IconTabs.js-30-        variant="fullWidth"
698:../../docs/src/pages/components/menus/TypographyMenu.js-28-          <Typography variant="inherit">A short message</Typography>
    };
    image.onerror = () => {
      if (!active) {
        return;
      }
      setLoaded('error');
    };

    return () => {
      active = false;
    };
  }, [src, srcSet]);

  return loaded;
}

const Avatar = React.forwardRef(function Avatar(props, ref) {
  const {
    alt,
    children: childrenProp,
    classes,
    className,
    component: Component = 'div',
    imgProps,
    sizes,
    src,
    srcSet,
    variant = 'circle',
    ...other
  } = props;

  let children = null;

  // Use a hook instead of onError on the img element to support server-side rendering.
  const loaded = useLoaded({ src, srcSet });
  const hasImg = src || srcSet;
  const hasImgNotFailing = hasImg && loaded !== 'error';

  if (hasImgNotFailing) {
    children = (
      <img
        alt={alt}
        src={src}
        srcSet={srcSet}
        sizes={sizes}
        className={classes.img}
        {...imgProps}
      />
    );
  } else if (childrenProp != null) {
    children = childrenProp;
  } else if (hasImg && alt) {
    children = alt[0];
  } else {
    children = <Person className={classes.fallback} />;
  }

  return (
    <Component
      className={clsx(
        classes.root,
        classes.system,
        classes[variant],
        {
          [classes.colorDefault]: !hasImgNotFailing,
        },
        className,
      )}
      ref={ref}
      {...other}
    >
import * as React from 'react';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';

export interface AvatarTypeMap<P = {}, D extends React.ElementType = 'div'> {
  props: P & {
    alt?: string;
    imgProps?: React.ImgHTMLAttributes<HTMLImageElement>;
    sizes?: string;
    src?: string;
    srcSet?: string;
    variant?: 'circle' | 'rounded' | 'square';
  };
  defaultComponent: D;
  classKey: AvatarClassKey;
}

declare const Avatar: OverridableComponent<AvatarTypeMap>;

export type AvatarClassKey =
  | 'root'
  | 'colorDefault'
  | 'circle'
  | 'rounded'
  | 'square'
  | 'img'
  | 'fallback';

export type AvatarProps<
  D extends React.ElementType = AvatarTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<AvatarTypeMap<P, D>, D>;

export default Avatar;
../../node_modules/@types/sinon/index.d.ts(1533,74): error TS1109: Expression expected.
../../node_modules/@types/sinon/index.d.ts(1533,87): error TS1011: An element access expression should take an argument.
../../node_modules/@types/sinon/index.d.ts(1533,88): error TS1005: ';' expected.
../../node_modules/@types/sinon/index.d.ts(1533,89): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1533,120): error TS1005: '(' expected.
../../node_modules/@types/sinon/index.d.ts(1537,27): error TS1005: ';' expected.
../../node_modules/@types/sinon/index.d.ts(1537,35): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1537,48): error TS1011: An element access expression should take an argument.
../../node_modules/@types/sinon/index.d.ts(1537,56): error TS1011: An element access expression should take an argument.
../../node_modules/@types/sinon/index.d.ts(1538,13): error TS1109: Expression expected.
../../node_modules/@types/sinon/index.d.ts(1538,26): error TS1011: An element access expression should take an argument.
../../node_modules/@types/sinon/index.d.ts(1539,9): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,10): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1539,41): error TS1005: '(' expected.
../../node_modules/@types/sinon/index.d.ts(1540,5): error TS1128: Declaration or statement expected.
../../node_modules/@types/sinon/index.d.ts(1750,1): error TS1128: Declaration or statement expected.

real	0m5.976s
user	0m6.688s
sys	0m1.090s
{
  "extends": "./tsconfig",
  "compilerOptions": {
    "types": ["mocha", "node", "react"]
  },
  "include": ["../../test/utils/createDOM.d.ts", "../../test/utils/init.d.ts", "src/**/*.test.js"]
}
| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">action</span> | <span class="prop-type">node</span> |  | The action to display. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">message</span> | <span class="prop-type">node</span> |  | The message to display. |
| <span class="prop-name">role</span> | <span class="prop-type">'alert'<br>&#124;&nbsp;'alertdialog'</span> | <span class="prop-default">'alert'</span> | The role of the SnackbarContent. If the Snackbar requires focus to be closed, the `alertdialog` role should be used instead. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element ([Paper](/api/paper/)).

## CSS

- Style sheet name: `MuiSnackbarContent`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiSnackbarContent-root</span> | Styles applied to the root element.
| <span class="prop-name">message</span> | <span class="prop-name">.MuiSnackbarContent-message</span> | Styles applied to the message wrapper element.
| <span class="prop-name">action</span> | <span class="prop-name">.MuiSnackbarContent-action</span> | Styles applied to the action wrapper element if `action` is provided.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/SnackbarContent/SnackbarContent.js) for more detail.

## Inheritance

The props of the [Paper](/api/paper/) component are also available.
You can take advantage of this behavior to [target nested components](/guides/api/#spread).

## Demos

~~~

**Solver note**

~~~
Paper's new prop clashes with `variant` in both SnackbarContent (which passes it to Typography) and MobileStepperProps. I'm writing tests for both cases first.


~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.test.js",
 "old": "  it('should set the elevation elevation class', () => {",
 "new": "  describe('prop: variant', () => {\n    it('adds the outlined class and no elevation class when outlined', () => {\n      const wrapper = mount(<Paper variant=\"outlined\">Hello World</Paper>);\n      const root = wrapper.find(`div.${classes.root}`);\n      assert.strictEqual(root.hasClass(classes.outlined), true);\n      assert.strictEqual(root.hasClass(classes.rounded), true);\n      assert.strictEqual(root.hasClass(classes.elevation1), false);\n      assert.strictEqual(root.getDOMNode().hasAttribute('variant'), false);\n    });\n\n    it('has no elevation when outlined, even if `elevation` is provided', () => {\n      const wrapper = mount(<Paper variant=\"outlined\" elevation={8} square />);\n      const root = wrapper.find(`div.${classes.root}`);\n      assert.strictEqual(root.hasClass(classes.outlined), true);\n      assert.strictEqual(root.hasClass(classes.elevation8), false);\n      assert.strictEqual(root.hasClass(classes.rounded), false);\n    });\n\n    it('is not outlined by default, including with 0 elevation', () => {\n      const wrapper = mount(<Paper elevation={0} />);\n      const root = wrapper.find(`div.${classes.root}`);\n      assert.strictEqual(root.hasClass(classes.elevation0), true);\n      assert.strictEqual(root.hasClass(classes.outlined), false);\n    });\n\n    it('can be set with the default props of the theme', () => {\n      const theme = createMuiTheme({ props: { MuiPaper: { variant: 'outlined' } } });\n      const wrapper = mount(\n        <ThemeProvider theme={theme}>\n          <Paper data-testid=\"paper\" classes={{ outlined: 'custom-outlined' }} />\n        </ThemeProvider>,\n      );\n      assert.strictEqual(\n        wrapper.find('div[data-testid=\"paper\"]').hasClass('custom-outlined'),\n        true,\n      );\n    });\n  });\n\n  it('should set the elevation elevation class', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/Paper/Paper.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/Card/Card.test.js",
 "old": "    assert.strictEqual(wrapper.find(Paper).props().elevation, 8);\n  });",
 "new": "    assert.strictEqual(wrapper.find(Paper).props().elevation, 8);\n  });\n\n  it('can be outlined', () => {\n    const paperClasses = getClasses(<Paper />);\n    const wrapper = mount(<Card variant=\"outlined\" />);\n    const root = wrapper.find(`div.${classes.root}`);\n    assert.strictEqual(root.hasClass(paperClasses.outlined), true);\n    assert.strictEqual(root.hasClass(paperClasses.elevation1), false);\n  });"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/Card/Card.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui/src/MobileStepper/MobileStepper.test.js",
 "old": "  it('should render with the bottom class if position prop is set to bottom', () => {",
 "new": "  it('should not forward its own variant to the Paper', () => {\n    const wrapper = mount(<MobileStepper {...defaultProps} variant=\"text\" />);\n    assert.strictEqual(wrapper.find(Paper).props().variant, undefined);\n  });\n\n  it('should render with the bottom class if position prop is set to bottom', () => {"
}
~~~

**Result 10**

~~~
Edited packages/material-ui/src/MobileStepper/MobileStepper.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/SnackbarContent/SnackbarContent.test.js",
 "old": "  describe('prop: role', () => {",
 "new": "  describe('Paper', () => {\n    it('should render an elevated div by default', () => {\n      const paperClasses = getClasses(<Paper />);\n      const { getByRole } = render(<SnackbarContent message=\"message\" />);\n      expect(getByRole('alert').tagName).to.equal('DIV');\n      expect(getByRole('alert')).to.have.class(paperClasses.elevation6);\n      expect(getByRole('alert')).to.not.have.attribute('variant');\n    });\n\n    it('should use the body2 typography', () => {\n      const theme = createMuiTheme();\n      expect(styles(theme).root).to.include(theme.typography.body2);\n    });\n\n    it('can be outlined', () => {\n      const paperClasses = getClasses(<Paper />);\n      const { getByRole } = render(<SnackbarContent message=\"message\" variant=\"outlined\" />);\n      expect(getByRole('alert')).to.have.class(paperClasses.outlined);\n      expect(getByRole('alert')).to.not.have.class(paperClasses.elevation6);\n    });\n  });\n\n  describe('prop: role', () => {"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/SnackbarContent/SnackbarContent.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/SnackbarContent/SnackbarContent.test.js",
 "old": "import SnackbarContent from './SnackbarContent';",
 "new": "import { createMuiTheme } from '../styles';\nimport SnackbarContent, { styles } from './SnackbarContent';"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/SnackbarContent/SnackbarContent.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "const CircularProgressTest = () => (",
 "new": "const PaperVariantTest = () => (\n  <div>\n    <Paper variant=\"elevation\" />\n    <Paper variant=\"outlined\" classes={{ outlined: 'outlined' }} />\n    <Card variant=\"outlined\" />\n    // $ExpectError\n    <Paper variant=\"text\" />\n  </div>\n);\n\nconst CircularProgressTest = () => ("
}
~~~

**Result 13**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/material-ui/src/{Paper,Card,MobileStepper,SnackbarContent}/*.test.js 2>&1 | grep -v \"✓\" | head -90; cd packages/material-ui; npx tsc -p tsconfig.json 2>&1 | grep -v \"^../../node_modules\" | head; ls ../; grep -rln \"Paper\" ../framer --include=*.ts* --exclude-dir=node_modules | head",
 "timeout_s": 600
}
~~~

**Result 14**

~~~
exit code 124 (went idle without ending and was stopped), 89.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․!!․!․!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!Warning: Failed prop type: Invalid prop `variant` of value `outlined` supplied to `ForwardRef(Typography)`, expected one of ["h1","h2","h3","h4","h5","h6","subtitle1","subtitle2","body1","body2","caption","button","overline","srOnly","inherit"].
    in ForwardRef(Typography) (created by WithStyles(ForwardRef(Typography)))
    in WithStyles(ForwardRef(Typography)) (created by ForwardRef(Paper))
    in ForwardRef(Paper) (created by WithStyles(ForwardRef(Paper)))
    in WithStyles(ForwardRef(Paper)) (created by ForwardRef(SnackbarContent))
    in ForwardRef(SnackbarContent) (created by WithStyles(ForwardRef(SnackbarContent)))
    in WithStyles(ForwardRef(SnackbarContent))
    in StrictMode (created by Wrapper)
    in Wrapper
The above error occurred in the <WithStyles(ForwardRef(Typography))> component:
    in WithStyles(ForwardRef(Typography)) (created by ForwardRef(Paper))
    in ForwardRef(Paper) (created by WithStyles(ForwardRef(Paper)))
    in WithStyles(ForwardRef(Paper)) (created by ForwardRef(SnackbarContent))
    in ForwardRef(SnackbarContent) (created by WithStyles(ForwardRef(SnackbarContent)))
    in WithStyles(ForwardRef(SnackbarContent))
    in StrictMode (created by Wrapper)
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!․․

  48 passing (1s)
  6 failing

  1) <Paper />
       prop: variant
         adds the outlined class and no elevation class when outlined:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/Paper/Paper.test.js:56:14)
      at processImmediate (node:internal/timers:466:21)

  2) <Paper />
       prop: variant
         has no elevation when outlined, even if `elevation` is provided:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/Paper/Paper.test.js:65:14)
      at processImmediate (node:internal/timers:466:21)

  3) <Paper />
       prop: variant
         can be set with the default props of the theme:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/Paper/Paper.test.js:84:14)
      at processImmediate (node:internal/timers:466:21)

  4) <Card />
       can be outlined:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/Card/Card.test.js:38:12)
      at processImmediate (node:internal/timers:466:21)

  5) <SnackbarContent />
       Paper
         should use the body2 typography:
     AssertionError: expected { Object (color, backgroundColor, ...) } to have property 'fontFamily'
      at Context.<anonymous> (packages/material-ui/src/SnackbarContent/SnackbarContent.test.js:69:37)
      at processImmediate (node:internal/timers:466:21)

  6) <SnackbarContent />
       Paper
         can be outlined:
babel-plugin-unwrap-createstyles
eslint-plugin-material-ui
material-ui
material-ui-benchmark
material-ui-codemod
material-ui-docs
material-ui-icons
material-ui-lab
material-ui-styles
material-ui-system
material-ui-types
material-ui-utils
/usr/bin/grep: ../framer: No such file or directory

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.js",
 "old": "      borderRadius: theme.shape.borderRadius,\n    },\n    ...elevations,",
 "new": "      borderRadius: theme.shape.borderRadius,\n    },\n    /* Styles applied to the root element if `variant=\"outlined\"`. */\n    outlined: {\n      border: `1px solid ${theme.palette.divider}`,\n    },\n    ...elevations,"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/Paper/Paper.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.js",
 "old": "    elevation = 1,\n    ...other",
 "new": "    elevation = 1,\n    variant = 'elevation',\n    ...other"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/Paper/Paper.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.js",
 "old": "        classes.root,\n        classes[`elevation${elevation}`],\n",
 "new": "        classes.root,\n        variant === 'outlined' ? classes.outlined : classes[`elevation${elevation}`],\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/Paper/Paper.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.js",
 "old": "   * It accepts values between 0 and 24 inclusive.\n   */",
 "new": "   * It accepts values between 0 and 24 inclusive.\n   * It has no effect if `variant=\"outlined\"`.\n   */"
}
~~~

**Result 18**

~~~
Edited packages/material-ui/src/Paper/Paper.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.js",
 "old": "  square: PropTypes.bool,\n};",
 "new": "  square: PropTypes.bool,\n  /**\n   * The variant to use.\n   */\n  variant: PropTypes.oneOf(['elevation', 'outlined']),\n};"
}
~~~

**Result 19**

~~~
Edited packages/material-ui/src/Paper/Paper.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.d.ts",
 "old": "  square?: boolean;\n}",
 "new": "  square?: boolean;\n  variant?: 'elevation' | 'outlined';\n}"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/Paper/Paper.d.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui/src/Paper/Paper.d.ts",
 "old": "  | 'rounded'\n",
 "new": "  | 'rounded'\n  | 'outlined'\n"
}
~~~

**Result 21**

~~~
Edited packages/material-ui/src/Paper/Paper.d.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui/src/MobileStepper/MobileStepper.d.ts",
 "old": "export interface MobileStepperProps extends StandardProps<PaperProps, MobileStepperClassKey> {",
 "new": "export interface MobileStepperProps\n  extends StandardProps<PaperProps, MobileStepperClassKey, 'variant'> {"
}
~~~

**Result 22**

~~~
Edited packages/material-ui/src/MobileStepper/MobileStepper.d.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui/src/SnackbarContent/SnackbarContent.js",
 "old": "      component={Typography}\n      variant=\"body2\"\n      variantMapping={{\n        body1: 'div',\n        body2: 'div',\n      }}\n",
 "new": ""
}
~~~

**Result 23**

~~~
Edited packages/material-ui/src/SnackbarContent/SnackbarContent.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "packages/material-ui/src/SnackbarContent/SnackbarContent.js",
 "old": "import Typography from '../Typography';\n",
 "new": ""
}
~~~

**Result 24**

~~~
Edited packages/material-ui/src/SnackbarContent/SnackbarContent.js (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "packages/material-ui/src/SnackbarContent/SnackbarContent.js",
 "old": "    root: {\n      color:",
 "new": "    root: {\n      ...theme.typography.body2,\n      color:"
}
~~~

**Result 25**

~~~
Edited packages/material-ui/src/SnackbarContent/SnackbarContent.js (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "packages/material-ui/test/typescript/components.spec.tsx",
 "old": "const PaperVariantTest = () => (\n  <div>\n    <Paper variant=\"elevation\" />\n    <Paper variant=\"outlined\" classes={{ outlined: 'outlined' }} />\n    <Card variant=\"outlined\" />\n    // $ExpectError\n    <Paper variant=\"text\" />\n  </div>\n);",
 "new": "const PaperVariantTest = () => {\n  <Paper variant=\"elevation\" />;\n  <Paper variant=\"outlined\" classes={{ outlined: 'outlined' }} />;\n  <Card variant=\"outlined\" />;\n  <Paper variant=\"text\" />; // $ExpectError\n};"
}
~~~

**Result 26**

~~~
Edited packages/material-ui/test/typescript/components.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
cat docs/src/pages/components/cards/SimpleCard.js; grep -n "elevation" docs/pages/api/paper.md | head -2; grep -rn "SimpleCard\|PaperSheet" test/regressions docs/src/modules | head; grep -n '"docs:api"' package.json; grep -rn "SnackbarContent\|<Paper" packages/material-ui-lab/src --include=*.js | head
~~~

**Result 27**

~~~
exit code 0, 0.3s
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import Card from '@material-ui/core/Card';
import CardActions from '@material-ui/core/CardActions';
import CardContent from '@material-ui/core/CardContent';
import Button from '@material-ui/core/Button';
import Typography from '@material-ui/core/Typography';

const useStyles = makeStyles({
  card: {
    minWidth: 275,
  },
  bullet: {
    display: 'inline-block',
    margin: '0 2px',
    transform: 'scale(0.8)',
  },
  title: {
    fontSize: 14,
  },
  pos: {
    marginBottom: 12,
  },
});

export default function SimpleCard() {
  const classes = useStyles();
  const bull = <span className={classes.bullet}>•</span>;

  return (
    <Card className={classes.card}>
      <CardContent>
        <Typography className={classes.title} color="textSecondary" gutterBottom>
          Word of the Day
        </Typography>
        <Typography variant="h5" component="h2">
          be
          {bull}
          nev
          {bull}o{bull}
          lent
        </Typography>
        <Typography className={classes.pos} color="textSecondary">
          adjective
        </Typography>
        <Typography variant="body2" component="p">
          well meaning and kindly.
          <br />
          {'"a benevolent smile"'}
        </Typography>
      </CardContent>
      <CardActions>
        <Button size="small">Learn More</Button>
      </CardActions>
    </Card>
  );
}
30:| <span class="prop-name">elevation</span> | <span class="prop-type">number</span> | <span class="prop-default">1</span> | Shadow depth, corresponds to `dp` in the spec. It accepts values between 0 and 24 inclusive. |
46:| <span class="prop-name">elevation0</span> | <span class="prop-name">.MuiPaper-elevation0</span> |
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:412:          <PaperComponent className={classes.paper}>

~~~

**Assistant**

~~~
Now the docs: the API page and an outlined card demo in both JS and TSX.
~~~

#### 28. edit

~~~
{
 "path": "docs/pages/api/paper.md",
 "old": "It accepts values between 0 and 24 inclusive. |",
 "new": "It accepts values between 0 and 24 inclusive. It has no effect if `variant=\"outlined\"`. |"
}
~~~

**Result 28**

~~~
Edited docs/pages/api/paper.md (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "docs/pages/api/paper.md",
 "old": "If `true`, rounded corners are disabled. |\n",
 "new": "If `true`, rounded corners are disabled. |\n| <span class=\"prop-name\">variant</span> | <span class=\"prop-type\">'elevation'<br>&#124;&nbsp;'outlined'</span> | <span class=\"prop-default\">'elevation'</span> | The variant to use. |\n"
}
~~~

**Result 29**

~~~
Edited docs/pages/api/paper.md (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "docs/pages/api/paper.md",
 "old": "Styles applied to the root element if `square={false}`.\n",
 "new": "Styles applied to the root element if `square={false}`.\n| <span class=\"prop-name\">outlined</span> | <span class=\"prop-name\">.MuiPaper-outlined</span> | Styles applied to the root element if `variant=\"outlined\"`.\n"
}
~~~

**Result 30**

~~~
Edited docs/pages/api/paper.md (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "docs/src/pages/components/cards/cards.md",
 "old": "{{\"demo\": \"pages/components/cards/SimpleCard.js\", \"bg\": true}}\n",
 "new": "{{\"demo\": \"pages/components/cards/SimpleCard.js\", \"bg\": true}}\n\n### Outlined Card\n\nSet `variant=\"outlined\"` to render an outlined card, without elevation.\n\n{{\"demo\": \"pages/components/cards/OutlinedCard.js\", \"bg\": true}}\n"
}
~~~

**Result 31**

~~~
Edited docs/src/pages/components/cards/cards.md (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "docs/src/pages/components/paper/paper.md",
 "old": "{{\"demo\": \"pages/components/paper/PaperSheet.js\", \"bg\": true}}",
 "new": "{{\"demo\": \"pages/components/paper/PaperSheet.js\", \"bg\": true}}\n\n## Variants\n\nIf you need an outlined surface, without elevation, use the `variant=\"outlined\"` prop. The [outlined card](/components/cards/#outlined-card) is an example."
}
~~~

**Result 32**

~~~
Edited docs/src/pages/components/paper/paper.md (1 replacement(s)).
~~~

#### 33. create

~~~
{
 "path": "docs/src/pages/components/cards/OutlinedCard.js",
 "content": "import React from 'react';\nimport { makeStyles } from '@material-ui/core/styles';\nimport Card from '@material-ui/core/Card';\nimport CardActions from '@material-ui/core/CardActions';\nimport CardContent from '@material-ui/core/CardContent';\nimport Button from '@material-ui/core/Button';\nimport Typography from '@material-ui/core/Typography';\n\nconst useStyles = makeStyles({\n  card: {\n    minWidth: 275,\n  },\n  bullet: {\n    display: 'inline-block',\n    margin: '0 2px',\n    transform: 'scale(0.8)',\n  },\n  title: {\n    fontSize: 14,\n  },\n  pos: {\n    marginBottom: 12,\n  },\n});\n\nexport default function OutlinedCard() {\n  const classes = useStyles();\n  const bull = <span className={classes.bullet}>•</span>;\n\n  return (\n    <Card className={classes.card} variant=\"outlined\">\n      <CardContent>\n        <Typography className={classes.title} color=\"textSecondary\" gutterBottom>\n          Word of the Day\n        </Typography>\n        <Typography variant=\"h5\" component=\"h2\">\n          be\n          {bull}\n          nev\n          {bull}o{bull}\n          lent\n        </Typography>\n        <Typography className={classes.pos} color=\"textSecondary\">\n          adjective\n        </Typography>\n        <Typography variant=\"body2\" component=\"p\">\n          well meaning and kindly.\n          <br />\n          {'\"a benevolent smile\"'}\n        </Typography>\n      </CardContent>\n      <CardActions>\n        <Button size=\"small\">Learn More</Button>\n      </CardActions>\n    </Card>\n  );\n}\n"
}
~~~

**Result 33**

~~~
Created docs/src/pages/components/cards/OutlinedCard.js.
~~~

#### 34. create

~~~
{
 "path": "docs/src/pages/components/cards/OutlinedCard.tsx",
 "content": "import React from 'react';\nimport { makeStyles } from '@material-ui/core/styles';\nimport Card from '@material-ui/core/Card';\nimport CardActions from '@material-ui/core/CardActions';\nimport CardContent from '@material-ui/core/CardContent';\nimport Button from '@material-ui/core/Button';\nimport Typography from '@material-ui/core/Typography';\n\nconst useStyles = makeStyles({\n  card: {\n    minWidth: 275,\n  },\n  bullet: {\n    display: 'inline-block',\n    margin: '0 2px',\n    transform: 'scale(0.8)',\n  },\n  title: {\n    fontSize: 14,\n  },\n  pos: {\n    marginBottom: 12,\n  },\n});\n\nexport default function OutlinedCard() {\n  const classes = useStyles();\n  const bull = <span className={classes.bullet}>•</span>;\n\n  return (\n    <Card className={classes.card} variant=\"outlined\">\n      <CardContent>\n        <Typography className={classes.title} color=\"textSecondary\" gutterBottom>\n          Word of the Day\n        </Typography>\n        <Typography variant=\"h5\" component=\"h2\">\n          be\n          {bull}\n          nev\n          {bull}o{bull}\n          lent\n        </Typography>\n        <Typography className={classes.pos} color=\"textSecondary\">\n          adjective\n        </Typography>\n        <Typography variant=\"body2\" component=\"p\">\n          well meaning and kindly.\n          <br />\n          {'\"a benevolent smile\"'}\n        </Typography>\n      </CardContent>\n      <CardActions>\n        <Button size=\"small\">Learn More</Button>\n      </CardActions>\n    </Card>\n  );\n}\n"
}
~~~

**Result 34**

~~~
Created docs/src/pages/components/cards/OutlinedCard.tsx.
~~~

#### 35. bash

~~~
{
 "command": "export NODE_ENV=test\nnpx mocha --exit 'packages/material-ui/src/**/*.test.js' 'packages/material-ui-lab/src/**/*.test.js' 2>&1 | tail -60\nnpx eslint packages/material-ui/src/{Paper,Card,SnackbarContent,MobileStepper} docs/src/pages/components/cards\nnpx prettier --config prettier.config.js --check $(git diff --name-only | grep -E '\\.(js|tsx?)$') docs/src/pages/components/cards/OutlinedCard.*\ncd packages/material-ui; npx tsc --noEmit -p tsconfig.json 2>&1 | cut -d'(' -f1 | sort | uniq -c; npx tsc --noEmit -p tsconfig.json | grep -v node_modules/\nnpx tslint -p tsconfig.json test/typescript/components.spec.tsx src/*/*.d.ts 2>&1 | tail -15\ncd ../..; git status --short",
 "timeout_s": 900
}
~~~

#### 36. bash

~~~
{
 "command": "mkdir -p /tmp/api && BABEL_ENV=test timeout 100 npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src /tmp/api 2>&1 | tail -3; for f in paper snackbar-content mobile-stepper card; do diff /tmp/api/$f.md docs/pages/api/$f.md && echo same $f; done; git status --short",
 "timeout_s": 200
}
~~~

**Result 35**

~~~
exit code 0, 56.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․!․!

  193 passing (3s)
  2 failing

  1) <Ripple />
       pulsating and stopping 2
         handleExit should trigger a timer:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11569:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24266:7)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:12199:24
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:697:12)
      at runWithPriority$2 (node_modules/react-dom/cjs/react-dom.development.js:12149:10)
      at flushSyncCallbackQueueImpl (node_modules/react-dom/cjs/react-dom.development.js:12194:7)
      at flushSyncCallbackQueue (node_modules/react-dom/cjs/react-dom.development.js:12182:3)
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24392:7)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1092:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at Object.rerender (node_modules/@testing-library/react/dist/pure.js:97:7)
      at Object.setProps (test/utils/createClientRender.js:62:12)
      at Context.<anonymous> (packages/material-ui/src/ButtonBase/Ripple.test.js:117:15)
      at processImmediate (node:internal/timers:466:21)

  2) <Ripple />
       pulsating and stopping 2
         unmount should defuse the handleExit timer:
     Uncaught Error: Should not already be working.
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24247:15)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:12199:24
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:697:12)
      at runWithPriority$2 (node_modules/react-dom/cjs/react-dom.development.js:12149:10)
      at flushSyncCallbackQueueImpl (node_modules/react-dom/cjs/react-dom.development.js:12194:7)
      at workLoop (node_modules/scheduler/cjs/scheduler.development.js:641:34)
      at flushWork (node_modules/scheduler/cjs/scheduler.development.js:596:16)
      at MessagePort.performWorkUntilDeadline (node_modules/scheduler/cjs/scheduler.development.js:203:27)
      at MessagePort.eventHandler (node:internal/event_target:1021:12)
      at MessagePort.[nodejs.internal.kHybridDispatch] (node:internal/event_target:736:20)
      at MessagePort.exports.emitMessage (node:internal/per_context/messageport:23:28)



Checking formatting...
All matched files use Prettier code style!
    830 ../../node_modules/@types/chai/index.d.ts
      2 ../../node_modules/@types/prop-types/index.d.ts
      6 ../../node_modules/@types/react-dom/index.d.ts
    267 ../../node_modules/@types/sinon/index.d.ts
 M docs/pages/api/paper.md
 M docs/src/pages/components/cards/cards.md
 M docs/src/pages/components/paper/paper.md
 M package.json
 M packages/material-ui/src/Card/Card.test.js
 M packages/material-ui/src/MobileStepper/MobileStepper.d.ts
 M packages/material-ui/src/MobileStepper/MobileStepper.test.js
 M packages/material-ui/src/Paper/Paper.d.ts
 M packages/material-ui/src/Paper/Paper.js
 M packages/material-ui/src/Paper/Paper.test.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/components/cards/OutlinedCard.js
?? docs/src/pages/components/cards/OutlinedCard.tsx

~~~

**Result 36**

~~~
exit code 0, 13.7s
Built markdown docs for Tooltip
Built markdown docs for Typography
Built markdown docs for Zoom
same paper
same snackbar-content
same mobile-stepper
same card
 M docs/pages/api/paper.md
 M docs/src/pages/components/cards/cards.md
 M docs/src/pages/components/paper/paper.md
 M package.json
 M packages/material-ui/src/Card/Card.test.js
 M packages/material-ui/src/MobileStepper/MobileStepper.d.ts
 M packages/material-ui/src/MobileStepper/MobileStepper.test.js
 M packages/material-ui/src/Paper/Paper.d.ts
 M packages/material-ui/src/Paper/Paper.js
 M packages/material-ui/src/Paper/Paper.test.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/components/cards/OutlinedCard.js
?? docs/src/pages/components/cards/OutlinedCard.tsx

~~~

**Solver note**

~~~
The docs match the generator's output, but the type check and the tests aren't conclusive yet. I'm asking tsc for semantic diagnostics on our files directly, and running the Paper-dependent components separately since the Ripple test crash stopped the full run.


~~~

#### 37. bash

~~~
{
 "command": "cat > /tmp/check.js <<'E'\nconst ts=require('/testbed/node_modules/typescript');\nconst cfg=ts.getParsedCommandLineOfConfigFile('tsconfig.json',{noEmit:true},{...ts.sys,onUnRecoverableConfigFileDiagnostic:console.error});\nconst files=cfg.fileNames.concat(process.argv.slice(2));\nconst p=ts.createProgram(files,cfg.options);\nlet n=0;\nfor(const f of p.getSourceFiles()){ if(f.fileName.includes('node_modules'))continue; n++;\n for(const d of [...p.getSyntacticDiagnostics(f),...p.getSemanticDiagnostics(f)]){const l=f.getLineAndCharacterOfPosition(d.start).line; const src=f.text.split('\\n'); if([src[l],src[l-1]].some(s=>/ExpectError/.test(s||'')))continue; console.log(f.fileName+':'+(l+1),ts.flattenDiagnosticMessageText(d.messageText,'\\n').slice(0,250));}}\nconst s=p.getSourceFile(process.cwd()+'/test/typescript/components.spec.tsx')||p.getSourceFiles().find(f=>/components.spec/.test(f.fileName));\nif(s){const l0=s.text.split('\\n').findIndex(x=>/variant=\"text\" \\/>; \\/\\/ \\$Exp/.test(x)); console.log('expected error reported:',p.getSemanticDiagnostics(s).some(d=>s.getLineAndCharacterOfPosition(d.start).line===l0));}\nconsole.log('checked',n);\nE\ncd packages/material-ui && timeout 200 node /tmp/check.js /testbed/docs/src/pages/components/cards/OutlinedCard.tsx | tail -30",
 "timeout_s": 250
}
~~~

#### 38. bash

~~~
{
 "command": "export NODE_ENV=test; for d in packages/material-ui/src/*/ packages/material-ui-lab/src/*/; do f=$(ls $d*.test.js 2>/dev/null); [ -z \"$f\" ] && continue; o=$(timeout 60 npx mocha --exit $f 2>&1); echo \"$o\" | grep -q \"[0-9] failing\\|Error:\" && { echo \"== $d\"; echo \"$o\" | grep -A6 \"failing\"; }; done; echo done",
 "timeout_s": 1200
}
~~~

**Result 37**

~~~
exit code 0, 9.7s
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:4 Module '"../../../../node_modules/@types/sinon"' has no exported member 'spy'.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:48 Property 'DragEvent' does not exist on type 'Window'.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:48 Property 'Event' does not exist on type 'Window'. Did you mean 'event'?
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:60 Property 'HTMLButtonElement' does not exist on type 'Window'.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:139 Generic type 'SinonSpy<TArgs, any>' requires 2 type argument(s).
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:182 Property 'callCount' does not exist on type 'SinonSpy<any, any>'.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:683 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:700 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:719 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:745 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:764 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:781 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:798 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/ButtonBase/ButtonBase.test.js:816 Parameter 'event' implicitly has an 'any' type.
/testbed/packages/material-ui/src/Typography/Typography.test.js:38 Property 'HTMLParagraphElement' does not exist on type 'Window'.
expected error reported: true
checked 868

~~~

**Result 38**

~~~
exit code 0, 612.9s
== packages/material-ui/src/ButtonBase/
  2 failing

  1) <Ripple />
       pulsating and stopping 2
         handleExit should trigger a timer:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Collapse/
  12 failing

  1) <Collapse />
       transition lifecycle
         in
           "before all" hook in "in":
     TypeError: performance.mark is not a function
== packages/material-ui/src/Dialog/
  2 failing

  1) <Dialog />
       should render with a TransitionComponent:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11569:5)
== packages/material-ui/src/Fade/
  1 failing

  1) <Fade />
       transition lifecycle
         "before all" hook in "transition lifecycle":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/GridListTile/
  1 failing

  1) <GridListTile />
       resize
         should handle the resize event:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Grow/
  7 failing

  1) <Grow />
       transition lifecycle
         "before all" hook in "transition lifecycle":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Modal/
  2 failing

  1) <Modal />
       focus

           contains the focus if the active element is removed:
     TypeError: performance.mark is not a function
== packages/material-ui/src/Popover/
  4 failing

  1) <Popover />
       transition
         uses Grow as the Transition of the modal:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Popper/
  1 failing

  1) <Popper />
       prop: transition
         should work:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Select/
  2 failing

  1) <Select />
       prop: onChange
         should get selected element from arguments:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Slide/
  11 failing

  1) <Slide />
       transition lifecycle
         in
           "before all" hook in "in":
     TypeError: performance.mark is not a function
== packages/material-ui/src/Snackbar/
  4 failing

  1) <Snackbar />
       Consecutive messages
         should support synchronous onExited callback:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/Tabs/
  5 failing

  1) <ScrollbarSize />
       mount
         should not call on initial load:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
== packages/material-ui/src/TextareaAutosize/
  1 failing

  1) <TextareaAutosize />
       layout
         resize
           should handle the resize event:
     TypeError: performance.mark is not a function
== packages/material-ui/src/Tooltip/
  18 failing

  1) <Tooltip />
       should render the correct structure:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:11569:5)
== packages/material-ui/src/Zoom/
  1 failing

  1) <Zoom />
       transition lifecycle
         "before all" hook in "transition lifecycle":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:11312:15)
done

~~~

**Solver note**

~~~
The remaining test failures look like a clash between sinon's fake timers and this Node version's `performance`. I'm disabling React's user-timing detection for one full run to check that nothing else is hiding behind them.


~~~

#### 39. bash

~~~
{
 "command": "cat > /tmp/perf.js <<'E'\nObject.defineProperty(globalThis,'performance',{value:{now:()=>Date.now()},configurable:true,writable:true});\nE\nNODE_ENV=test npx mocha --exit -r /tmp/perf.js 'packages/material-ui/src/**/*.test.js' 'packages/material-ui-lab/src/**/*.test.js' 2>&1 | grep -A70 \"passing\"; git diff packages/*/src/{Paper,SnackbarContent}/*.js | grep '^[+-]' | head -60; git status --short",
 "timeout_s": 600
}
~~~

**Result 39**

~~~
exit code 0, 28.8s
  2412 passing (25s)
  1 failing

  1) <SpeedDial />
       dial focus
         actions navigation
           considers the first arrow key press as forward navigation:
     Error: Timeout of 5000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/packages/material-ui-lab/src/SpeedDial/SpeedDial.test.js)




--- a/packages/material-ui/src/Paper/Paper.js
+++ b/packages/material-ui/src/Paper/Paper.js
+    /* Styles applied to the root element if `variant="outlined"`. */
+    outlined: {
+      border: `1px solid ${theme.palette.divider}`,
+    },
+    variant = 'elevation',
-        classes[`elevation${elevation}`],
+        variant === 'outlined' ? classes.outlined : classes[`elevation${elevation}`],
+   * It has no effect if `variant="outlined"`.
+  /**
+   * The variant to use.
+   */
+  variant: PropTypes.oneOf(['elevation', 'outlined']),
--- a/packages/material-ui/src/Paper/Paper.test.js
+++ b/packages/material-ui/src/Paper/Paper.test.js
+  describe('prop: variant', () => {
+    it('adds the outlined class and no elevation class when outlined', () => {
+      const wrapper = mount(<Paper variant="outlined">Hello World</Paper>);
+      const root = wrapper.find(`div.${classes.root}`);
+      assert.strictEqual(root.hasClass(classes.outlined), true);
+      assert.strictEqual(root.hasClass(classes.rounded), true);
+      assert.strictEqual(root.hasClass(classes.elevation1), false);
+      assert.strictEqual(root.getDOMNode().hasAttribute('variant'), false);
+    });
+
+    it('has no elevation when outlined, even if `elevation` is provided', () => {
+      const wrapper = mount(<Paper variant="outlined" elevation={8} square />);
+      const root = wrapper.find(`div.${classes.root}`);
+      assert.strictEqual(root.hasClass(classes.outlined), true);
+      assert.strictEqual(root.hasClass(classes.elevation8), false);
+      assert.strictEqual(root.hasClass(classes.rounded), false);
+    });
+
+    it('is not outlined by default, including with 0 elevation', () => {
+      const wrapper = mount(<Paper elevation={0} />);
+      const root = wrapper.find(`div.${classes.root}`);
+      assert.strictEqual(root.hasClass(classes.elevation0), true);
+      assert.strictEqual(root.hasClass(classes.outlined), false);
+    });
+
+    it('can be set with the default props of the theme', () => {
+      const theme = createMuiTheme({ props: { MuiPaper: { variant: 'outlined' } } });
+      const wrapper = mount(
+        <ThemeProvider theme={theme}>
+          <Paper data-testid="paper" classes={{ outlined: 'custom-outlined' }} />
+        </ThemeProvider>,
+      );
+      assert.strictEqual(
+        wrapper.find('div[data-testid="paper"]').hasClass('custom-outlined'),
+        true,
+      );
+    });
+  });
+
--- a/packages/material-ui/src/SnackbarContent/SnackbarContent.js
+++ b/packages/material-ui/src/SnackbarContent/SnackbarContent.js
-import Typography from '../Typography';
+      ...theme.typography.body2,
-      component={Typography}
 M docs/pages/api/paper.md
 M docs/src/pages/components/cards/cards.md
 M docs/src/pages/components/paper/paper.md
 M package.json
 M packages/material-ui/src/Card/Card.test.js
 M packages/material-ui/src/MobileStepper/MobileStepper.d.ts
 M packages/material-ui/src/MobileStepper/MobileStepper.test.js
 M packages/material-ui/src/Paper/Paper.d.ts
 M packages/material-ui/src/Paper/Paper.js
 M packages/material-ui/src/Paper/Paper.test.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.js
 M packages/material-ui/src/SnackbarContent/SnackbarContent.test.js
 M packages/material-ui/test/typescript/components.spec.tsx
 M yarn.lock
?? custom-reporter.js
?? docs/src/pages/components/cards/OutlinedCard.js
?? docs/src/pages/components/cards/OutlinedCard.tsx

~~~

**Assistant**

~~~
`Paper` and `Card` now accept `variant="outlined"`, which draws a 1px border in the theme's divider colour and has no shadow. The new tests pass, and so does everything else in the core and lab packages apart from environment-related failures (below).

**Answers to the issue's questions**
- **Does outlined set elevation to 0?** Effectively yes: an outlined Paper ignores `elevation`, and an outlined Card ignores `raised`.
- **Can you still have a card with no outline and no shadow?** Yes, `elevation={0}` looks the same as before.
- **Does the default change on desktop?** No, the default is still `variant="elevation"`. You can make outlined the default for an app through the theme's `props.MuiPaper`.

**What changed**
- **`Paper`:** has the new prop and an `outlined` class you can override, with matching types.
- **`Card`:** needed no code change, because it passes its props on to `Paper`.
- **`SnackbarContent`:** it was passing `variant="body2"` through `Paper` to `Typography`, which would have clashed with the new prop. It now applies the `body2` text styles itself and is still a `div`. It no longer has the `MuiTypography-*` classes, so any CSS targeting those on a snackbar will stop matching.
- **`MobileStepper`:** its types now leave out `Paper`'s `variant`, because it has its own.
- **Docs:** I updated the Paper API page and added an outlined card demo and a short note on the Paper page.

**Test results**
- **Unit tests:** many existing tests crash in this container with `performance.mark is not a function`, a clash between the fake timers and this Node version. With a temporary workaround outside the repo, 2412 tests passed and one `SpeedDial` keyboard test timed out. That test passed without the workaround, and `SpeedDial` doesn't use `Paper`.
- **Types:** plain `tsc` stops at syntax errors in third-party type packages, so I checked the project's files through the compiler API. The only errors were in the `ButtonBase` and `Typography` test files, which I didn't touch.
~~~

Session completed.
