# mui__material-ui-19278

Local evaluation result: resolved.

Submitted patch SHA-256: `43ab34e5c25ea1a85f0641425c07e1fcb6d09fbfbd69329d8e8d7f0ba162fba3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls packages/material-ui-lab/src/Skeleton; cat packages/material-ui-lab/src/Skeleton/*; grep -rln "Skeleton" docs packages --include=*.{js,ts,tsx,md,json} --exclude-dir=node_modules --exclude-dir=build; git log --oneline -- packages/material-ui-lab/src/Skeleton | head -20; grep -n '"test\|"docs:api\|"typescript\|"lint\|"prettier' package.json packages/material-ui-lab/package.json
~~~

**Result 1**

~~~
exit code 0, 0.8s
05c90044e [core] Fix TypographyStyle not allowing media queries and allowing unsafe undefined access (#19269)
020b7469d [docs] Improve EnhancedTable.tsx demo  (#19266)
985cc8b5c [docs] Fix link in switches.md (#19256)
 M package.json
 M yarn.lock
?? custom-reporter.js
Skeleton.d.ts
Skeleton.js
Skeleton.test.js
index.d.ts
index.js
import * as React from 'react';
import { OverridableComponent, OverrideProps } from '@material-ui/core/OverridableComponent';

export interface SkeletonTypeMap<P = {}, D extends React.ElementType = 'hr'> {
  props: P & {
    animation?: 'pulse' | 'wave' | false;
    height?: number | string;
    variant?: 'text' | 'rect' | 'circle';
    width?: number | string;
  };
  defaultComponent: 'div';
  classKey: SkeletonClassKey;
}

declare const Skeleton: OverridableComponent<SkeletonTypeMap>;

export type SkeletonClassKey = 'root' | 'text' | 'rect' | 'circle' | 'animate';

export type SkeletonProps<
  D extends React.ElementType = SkeletonTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<SkeletonTypeMap<P, D>, D>;

export default Skeleton;
import React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import { withStyles } from '@material-ui/core/styles';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    display: 'block',
    backgroundColor: theme.palette.action.hover,
    height: '1.2em',
  },
  /* Styles applied to the root element if `variant="text"`. */
  text: {
    marginTop: 0,
    marginBottom: 0,
    height: 'auto',
    transformOrigin: '0 60%',
    transform: 'scale(1, 0.60)',
    borderRadius: theme.shape.borderRadius,
    '&:empty:before': {
      content: '"\\00a0"',
    },
  },
  /* Styles applied to the root element if `variant="rect"`. */
  rect: {},
  /* Styles applied to the root element if `variant="circle"`. */
  circle: {
    borderRadius: '50%',
  },
  /* Styles applied to the root element if `animation="pulse"`. */
  pulse: {
    animation: '$pulse 1.5s ease-in-out 0.5s infinite',
  },
  '@keyframes pulse': {
    '0%': {
      opacity: 1,
    },
    '50%': {
      opacity: 0.4,
    },
    '100%': {
      opacity: 1,
    },
  },
  /* Styles applied to the root element if `animation="wave"`. */
  wave: {
    position: 'relative',
    overflow: 'hidden',
    '&::after': {
      animation: '$wave 1.5s linear 0.5s infinite',
      background: 'linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent)',
      content: '""',
      position: 'absolute',
      bottom: 0,
      left: 0,
      right: 0,
      top: 0,
      zIndex: 1,
    },
  },
  '@keyframes wave': {
    '0%': {
      transform: 'translateX(-100%)',
    },
    '100%': {
      transform: 'translateX(100%)',
    },
  },
});

const Skeleton = React.forwardRef(function Skeleton(props, ref) {
  const {
    animation = 'pulse',
    classes,
    className,
    component: Component = 'div',
    height,
    variant = 'text',
    width,
    ...other
  } = props;

  return (
    <Component
      ref={ref}
      className={clsx(
        classes.root,
        classes[variant],
        {
          [classes[animation]]: animation !== false,
        },
        className,
      )}
      {...other}
      style={{
        width,
        height,
        ...other.style,
      }}
    />
  );
});

Skeleton.propTypes = {
  /**
   * The animation.
   * If `false` the animation effect is disabled.
   */
  animation: PropTypes.oneOf(['pulse', 'wave', false]),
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
   * Height of the skeleton.
   * Useful when you don't want to adapt the skeleton to a text element but for instance a card.
   */
  height: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
  /**
   * The type of content that will be rendered.
   */
  variant: PropTypes.oneOf(['text', 'rect', 'circle']),
  /**
   * Width of the skeleton.
   * Useful when the skeleton is inside an inline element with no width of its own.
   */
  width: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
};

export default withStyles(styles, { name: 'MuiSkeleton' })(Skeleton);
import React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { createClientRender } from 'test/utils/createClientRender';
import Skeleton from './Skeleton';

describe('<Skeleton />', () => {
  let mount;
  const render = createClientRender();
  let classes;

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<Skeleton />);
  });

  after(() => {
    mount.cleanUp();
  });

  describeConformance(<Skeleton />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
  }));

  it('should render', () => {
    const { container } = render(<Skeleton />);

    expect(container.firstChild).to.have.class(classes.root);
  });
});
export { default } from './Skeleton';
export * from './Skeleton';
export { default } from './Skeleton';
docs/translations/translations.json
docs/translations/translations-pt.json
docs/translations/translations-fr.json
docs/translations/translations-es.json
docs/translations/translations-de.json
docs/src/pages/discover-more/roadmap/roadmap.md
docs/src/pages/components/skeleton/skeleton-pt.md
docs/src/pages/components/skeleton/skeleton-de.md
docs/src/pages/components/skeleton/skeleton-ja.md
docs/src/pages/components/skeleton/Variants.js
docs/src/pages/components/skeleton/skeleton-ru.md
docs/src/pages/components/skeleton/Animations.js
docs/src/pages/components/skeleton/YouTube.tsx
docs/src/pages/components/skeleton/YouTube.js
docs/src/pages/components/skeleton/skeleton.md
docs/src/pages/components/skeleton/skeleton-es.md
docs/src/pages/components/skeleton/Variants.tsx
docs/src/pages/components/skeleton/Facebook.tsx
docs/src/pages/components/skeleton/skeleton-fr.md
docs/src/pages/components/skeleton/Animations.tsx
docs/src/pages/components/skeleton/skeleton-zh.md
docs/src/pages/components/skeleton/Facebook.js
docs/pages/api/skeleton.md
docs/pages/blog/august-2019-update.md
docs/pages/blog/material-ui-v4-is-out.md
docs/pages/blog/july-2019-update.md
docs/pages/blog/april-2019-update.md
packages/material-ui-lab/src/index.d.ts
packages/material-ui-lab/src/Skeleton/index.d.ts
packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
packages/material-ui-lab/src/Skeleton/index.js
packages/material-ui-lab/src/Skeleton/Skeleton.js
packages/material-ui-lab/src/Skeleton/Skeleton.test.js
packages/material-ui-lab/src/index.js
25d70408d [Skeleton] Add wave animation support (#19014)
f57707d1c [core] Batch small changes (#18961)
aad704e50 [Skeleton] Delay the animation by 500ms (#18913)
73fb52abd [Skeleton] Fix non-breakable space (#18548)
8d5abd0f0 [Skeleton] Keep the size 1:1 to replaced text content (#18451)
f005567cb [core] Batch small changes (#17910)
8fff931e0 [Skeleton] Make default CSS display mode to block (#17406)
225badba7 [core] Generify props with component property (#16487)
f55f3a4f8 [docs] Batch small changes (#17268)
3cabfe00d [Rating] Improve signature in docs (#17093)
843a67f68 [Skeleton] New component (#16786)
package.json:9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
package.json:26:    "lint": "eslint . --cache --report-unused-disable-directives",
package.json:27:    "lint:ci": "eslint . --report-unused-disable-directives",
package.json:28:    "lint:fix": "eslint . --cache --fix",
package.json:29:    "prettier": "node ./scripts/prettier.js",
package.json:30:    "prettier:all": "node ./scripts/prettier.js write",
package.json:34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:39:    "test:umd": "node packages/material-ui/test/umd/run.js",
package.json:40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
package.json:41:    "test:watch": "yarn test:unit --watch",
package.json:42:    "typescript": "lerna run typescript --parallel"
package.json:119:    "prettier": "1.17.0",
package.json:137:    "typescript": "3.2.4",
package.json:138:    "typescript-to-proptypes": "^1.4.0",
packages/material-ui-lab/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-lab/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-lab/package.json:34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""

~~~

#### 2. bash

~~~
cd /testbed; cat docs/pages/api/skeleton.md docs/src/pages/components/skeleton/skeleton.md; grep -rn "Skeleton" docs/src packages --include=*.js --include=*.tsx --exclude-dir=node_modules --exclude-dir=build | grep "<Skeleton"; git log -5 --format='%h %s' -S"component=" -- docs/src/pages/components/skeleton; head -60 CHANGELOG.md
~~~

**Result 2**

~~~
exit code 0, 0.4s
---
filename: /packages/material-ui-lab/src/Skeleton/Skeleton.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# Skeleton API

<p class="description">The API documentation of the Skeleton React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import Skeleton from '@material-ui/lab/Skeleton';
// or
import { Skeleton } from '@material-ui/lab';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).



## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">animation</span> | <span class="prop-type">'pulse'<br>&#124;&nbsp;'wave'<br>&#124;&nbsp;false</span> | <span class="prop-default">'pulse'</span> | The animation. If `false` the animation effect is disabled. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">component</span> | <span class="prop-type">elementType</span> | <span class="prop-default">'div'</span> | The component used for the root node. Either a string to use a DOM element or a component. |
| <span class="prop-name">height</span> | <span class="prop-type">number<br>&#124;&nbsp;string</span> |  | Height of the skeleton. Useful when you don't want to adapt the skeleton to a text element but for instance a card. |
| <span class="prop-name">variant</span> | <span class="prop-type">'text'<br>&#124;&nbsp;'rect'<br>&#124;&nbsp;'circle'</span> | <span class="prop-default">'text'</span> | The type of content that will be rendered. |
| <span class="prop-name">width</span> | <span class="prop-type">number<br>&#124;&nbsp;string</span> |  | Width of the skeleton. Useful when the skeleton is inside an inline element with no width of its own. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element (native element).

## CSS

- Style sheet name: `MuiSkeleton`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiSkeleton-root</span> | Styles applied to the root element.
| <span class="prop-name">text</span> | <span class="prop-name">.MuiSkeleton-text</span> | Styles applied to the root element if `variant="text"`.
| <span class="prop-name">rect</span> | <span class="prop-name">.MuiSkeleton-rect</span> | Styles applied to the root element if `variant="rect"`.
| <span class="prop-name">circle</span> | <span class="prop-name">.MuiSkeleton-circle</span> | Styles applied to the root element if `variant="circle"`.
| <span class="prop-name">pulse</span> | <span class="prop-name">.MuiSkeleton-pulse</span> | Styles applied to the root element if `animation="pulse"`.
| <span class="prop-name">wave</span> | <span class="prop-name">.MuiSkeleton-wave</span> | Styles applied to the root element if `animation="wave"`.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui-lab/src/Skeleton/Skeleton.js) for more detail.

## Demos

- [Skeleton](/components/skeleton/)

---
title: Skeleton React component
components: Skeleton
---

# Skeleton

<p class="description">Display a placeholder preview of your content before the data gets loaded to reduce load-time frustration.</p>

The data for your components might not be immediately available. You can increase the perceived performance for users by using skeletons. It feels like things are happening immediately, then the information is incrementally displayed on the screen (Cf. [Avoid The Spinner](https://www.lukew.com/ff/entry.asp?1797)).

The component is designed to be used **directly in your components**.
For instance:

```jsx
{item ? (
  <img style={{ width: 210, height: 118 }} alt={item.title} src={item.src} />
) : (
  <Skeleton variant="rect" width={210} height={118} />
)}
```

## Variants

The component supports 3 shape variants.

{{"demo": "pages/components/skeleton/Variants.js"}}

## Animations

By default, the skeleton pulsate, but you can change the animation for a wave or disable it entirely.

{{"demo": "pages/components/skeleton/Animations.js"}}

## YouTube example

{{"demo": "pages/components/skeleton/YouTube.js", "defaultCodeOpen": false}}

## Facebook example

{{"demo": "pages/components/skeleton/Facebook.js", "defaultCodeOpen": false, "bg": true}}
docs/src/pages/components/skeleton/Variants.js:7:      <Skeleton variant="text" />
docs/src/pages/components/skeleton/Variants.js:8:      <Skeleton variant="circle" width={40} height={40} />
docs/src/pages/components/skeleton/Variants.js:9:      <Skeleton variant="rect" width={210} height={118} />
docs/src/pages/components/skeleton/Animations.js:15:      <Skeleton />
docs/src/pages/components/skeleton/Animations.js:16:      <Skeleton animation={false} />
docs/src/pages/components/skeleton/Animations.js:17:      <Skeleton animation="wave" />
docs/src/pages/components/skeleton/YouTube.tsx:48:            <Skeleton variant="rect" width={210} height={118} />
docs/src/pages/components/skeleton/YouTube.tsx:64:              <Skeleton />
docs/src/pages/components/skeleton/YouTube.tsx:65:              <Skeleton width="60%" />
docs/src/pages/components/skeleton/YouTube.js:45:            <Skeleton variant="rect" width={210} height={118} />
docs/src/pages/components/skeleton/YouTube.js:62:              <Skeleton />
docs/src/pages/components/skeleton/YouTube.js:63:              <Skeleton width="60%" />
docs/src/pages/components/skeleton/Variants.tsx:7:      <Skeleton variant="text" />
docs/src/pages/components/skeleton/Variants.tsx:8:      <Skeleton variant="circle" width={40} height={40} />
docs/src/pages/components/skeleton/Variants.tsx:9:      <Skeleton variant="rect" width={210} height={118} />
docs/src/pages/components/skeleton/Facebook.tsx:38:            <Skeleton variant="circle" width={40} height={40} />
docs/src/pages/components/skeleton/Facebook.tsx:53:        title={loading ? <Skeleton height={10} width="80%" style={{ marginBottom: 6 }} /> : 'Ted'}
docs/src/pages/components/skeleton/Facebook.tsx:54:        subheader={loading ? <Skeleton height={10} width="40%" /> : '5 hours ago'}
docs/src/pages/components/skeleton/Facebook.tsx:57:        <Skeleton variant="rect" className={classes.media} />
docs/src/pages/components/skeleton/Facebook.tsx:68:            <Skeleton height={10} style={{ marginBottom: 6 }} />
docs/src/pages/components/skeleton/Facebook.tsx:69:            <Skeleton height={10} width="80%" />
docs/src/pages/components/skeleton/Animations.tsx:15:      <Skeleton />
docs/src/pages/components/skeleton/Animations.tsx:16:      <Skeleton animation={false} />
docs/src/pages/components/skeleton/Animations.tsx:17:      <Skeleton animation="wave" />
docs/src/pages/components/skeleton/Facebook.js:33:            <Skeleton variant="circle" width={40} height={40} />
docs/src/pages/components/skeleton/Facebook.js:48:        title={loading ? <Skeleton height={10} width="80%" style={{ marginBottom: 6 }} /> : 'Ted'}
docs/src/pages/components/skeleton/Facebook.js:49:        subheader={loading ? <Skeleton height={10} width="40%" /> : '5 hours ago'}
docs/src/pages/components/skeleton/Facebook.js:52:        <Skeleton variant="rect" className={classes.media} />
docs/src/pages/components/skeleton/Facebook.js:64:            <Skeleton height={10} style={{ marginBottom: 6 }} />
docs/src/pages/components/skeleton/Facebook.js:65:            <Skeleton height={10} width="80%" />
packages/material-ui-lab/src/Skeleton/Skeleton.test.js:8:describe('<Skeleton />', () => {
packages/material-ui-lab/src/Skeleton/Skeleton.test.js:15:    classes = getClasses(<Skeleton />);
packages/material-ui-lab/src/Skeleton/Skeleton.test.js:22:  describeConformance(<Skeleton />, () => ({
packages/material-ui-lab/src/Skeleton/Skeleton.test.js:30:    const { container } = render(<Skeleton />);
843a67f68 [Skeleton] New component (#16786)
### [Versions](https://material-ui.com/versions/)

## 4.8.3
###### *Jan 6, 2020*

Big thanks to the 19 contributors who made this release possible.

Here are some highlights since 4.8.0 ✨:

- 💄 Introduce a new Alert component in the lab (#18702) @dimitropoulos.
- 💄 Improve skeleton animation, add wave support (#18913, #19014) @bowann, @oliviertassinari.
- 🔍 13 patches on the Autocomplete component.
- 🌎 Add 6 new locales (ko-KR, az-AZ, cs-CZ, sk-SK, uk-UA, pt-PT).

### `@material-ui/core@v4.8.3`

- [Badge] Improve demos (#18981) @ypresto
- [Collapse] Add `hidden` class key to Collapse typings (#19044) @pvdstel
- [Grid] Update TypeScript classes definitions (#19050) @Rikpat
- [Popover] Fix position when changing state or updated (#19046) @SandraMarcelaHerreraArriaga
- [Snackbar] Improve accessibility (#19043) @oliviertassinari
- [theme] Support breakpoints.between(a, b) with number (#19003) @ulises-lara

### `@material-ui/lab@v4.0.0-alpha.39`

- [Alert] Introduce new component (#18702) @dimitropoulos
- [Autocomplete] Fix disabled + multiple combination support (#19041) @cvanem
- [Autocomplete] Fix form submit with freeSolo and multiple (#19072) @haseebdaone
- [Autocomplete] Warn when mixing uncontrolled and controlled (#19060) @m4theushw
- [Rating] Fix hover state stuck (#19071) @fyodore82

### Docs

- [example] Make sure next.js Links can accept url objects as href (#19073) @Janpot
- [docs] Add company page (#18964) @oliviertassinari
- [docs] Add hexToRgb rename to v3 to v4 changelog (#19058) @zettca
- [docs] Disable in-context translations (#19056) @mbrookes
- [docs] Fix grammar (#19062) @RDIL
- [docs] Improve Next.js usage (#19075) @chrisweb
- [docs] Improve theme.breakpoints description (#19065) @littleee

### Core

- [core] Fix missing type peer deps (#17211) @eps1lon

## 4.8.2
###### *Dec 30, 2019*

Big thanks to the 22 contributors who made this release possible.

### `@material-ui/core@v4.8.2`

- [Badge] Fix doc about anchorOrigin (#18982) @ypresto
- [DialogContent] Add missing `dividers` class types (#18984) @NickCis
- [RadioGroup] Add useRadioGroup Hook (#18920) @NMinhNguyen
- [Slider] Fix discrete mark highlighting (#18993) @ulises-lara
- [Slider] Improve the pointer event logic (#19010) @oliviertassinari
- [TablePagination] Fix duplicate key error (#18988) @afzalsayed96
- [TableSortLabel] Relax IconComponent prop requirements in TypeScript (#18936) @Igorbek
- [TableSortLabel] Sort asc by default (#19013) @oliviertassinari

~~~

**Solver note**

~~~
The default render already is `text` and `root` already sets `display: block`, so the change won't affect layout. I'm writing the tests next, after checking how the repo handles console errors and type tests.


~~~

#### 3. bash

~~~
cd /testbed; cat test/utils/consoleError.js test/mocharc.js .mocharc.js 2>/dev/null; grep -rn "consoleErrorMock" packages/material-ui-lab/src -l; cat packages/material-ui/test-utils/consoleErrorMock.js 2>/dev/null; find packages/material-ui-lab packages/material-ui/src -name "*.spec.tsx" -not -path "*/node_modules/*" | head; cat packages/material-ui-lab/tsconfig.json; git log --oneline -i --grep="span" -8; sed -n 60,130p packages/material-ui/src/ListItemText/ListItemText.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
/* eslint-disable no-console */
// Makes sure the tests fails when a PropType validation fails.
function consoleError() {
  console.error = (...args) => {
    // Can't use log as karma is not displaying them.
    console.info(...args);
    throw new Error(...args);
  };

  console.warn = (...args) => {
    // Can't use log as karma is not displaying them.
    console.info(...args);
    throw new Error(...args);
  };
}

module.exports = consoleError;
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
packages/material-ui-lab/src/TreeView/TreeView.test.js
packages/material-ui/src/Button/Button.spec.tsx
packages/material-ui/src/Popper/Popper.spec.tsx
packages/material-ui/src/Grid/Grid.spec.tsx
packages/material-ui/src/Box/Box.spec.tsx
packages/material-ui/src/List/List.spec.tsx
packages/material-ui/src/DialogContentText/DialogContentText.spec.tsx
packages/material-ui/src/ListItem/ListItem.spec.tsx
packages/material-ui/src/Typography/typography.spec.tsx
packages/material-ui/src/TablePagination/TablePagination.spec.tsx
packages/material-ui/src/withWidth/withWidth.spec.tsx
{
  "extends": "../../tsconfig"
}
c78b343ad [ButtonBase] Improve test coverage (#16361)
e8ecc8f61 [docs] Add TypeScript demos for Simple and Spanning Table (#14985)
6f81dffe4 New Crowdin translations (#14315)
7e32503b4 [Table] Add rowspan and colspan examples (#13490)
9b5ea5d4f [docs] Add missing </span> for prop-type (#13401)
1a854d77e [ListItemText] Shouldn't be a heading by default (#11544)
93ca9671b [StepLabel] Give more flexibility to the style of span surrounding label (#10218)
c1da22328 [Switch] Update missed div to span for valid HTML (#9334)
  }

  let secondary = secondaryProp;
  if (secondary != null && secondary.type !== Typography && !disableTypography) {
    secondary = (
      <Typography
        variant="body2"
        className={classes.secondary}
        color="textSecondary"
        {...secondaryTypographyProps}
      >
        {secondary}
      </Typography>
    );
  }

  return (
    <div
      className={clsx(
        classes.root,
        {
          [classes.dense]: dense,
          [classes.inset]: inset,
          [classes.multiline]: primary && secondary,
        },
        className,
      )}
      ref={ref}
      {...other}
    >
      {primary}
      {secondary}
    </div>
  );
});

ListItemText.propTypes = {
  /**
   * Alias for the `primary` property.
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
   * These props will be forwarded to the primary typography component
   * (as long as disableTypography is not `true`).
   */
  primaryTypographyProps: PropTypes.object,

~~~

#### 4. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.test.js",
 "old": "    inheritComponent: 'div',\n    mount,\n    refInstanceof: window.HTMLDivElement,\n  }));\n\n  it('should render', () => {\n    const { container } = render(<Skeleton />);\n\n    expect(container.firstChild).to.have.class(classes.root);\n  });\n",
 "new": "    inheritComponent: 'span',\n    mount,\n    refInstanceof: window.HTMLSpanElement,\n  }));\n\n  it('should render', () => {\n    const { container } = render(<Skeleton />);\n\n    expect(container.firstChild).to.have.class(classes.root);\n  });\n\n  it('should render the element given by the component prop', () => {\n    const { container } = render(<Skeleton component=\"div\" />);\n\n    expect(container.firstChild).to.have.property('nodeName', 'DIV');\n    expect(container.firstChild).to.have.class(classes.root);\n  });\n\n  describe('inside a paragraph', () => {\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    it('should not warn in the secondary prop of ListItemText', () => {\n      const { container } = render(<ListItemText primary=\"foo\" secondary={<Skeleton />} />);\n\n      expect(container.querySelector(`p > .${classes.root}`)).to.have.property('nodeName', 'SPAN');\n      expect(consoleErrorMock.callCount()).to.equal(0);\n    });\n\n    // React only reports each invalid nesting once, so the element is asserted as well.\n    ['text', 'rect', 'circle'].forEach(variant => {\n      it(`should render valid content with variant=\"${variant}\"`, () => {\n        const { container } = render(\n          <p>\n            <Skeleton variant={variant} />\n          </p>,\n        );\n\n        expect(container.querySelector(`.${classes[variant]}`)).to.have.property(\n          'nodeName',\n          'SPAN',\n        );\n        expect(consoleErrorMock.callCount()).to.equal(0);\n      });\n    });\n  });\n"
}
~~~

**Result 4**

~~~
Edited /testbed/packages/material-ui-lab/src/Skeleton/Skeleton.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.test.js",
 "old": "import { createClientRender } from 'test/utils/createClientRender';\n",
 "new": "import consoleErrorMock from 'test/utils/consoleErrorMock';\nimport { createClientRender } from 'test/utils/createClientRender';\nimport ListItemText from '@material-ui/core/ListItemText';\n"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui-lab/src/Skeleton/Skeleton.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
cd /testbed; grep -n consoleErrorMock packages/material-ui-lab/src/*/*.test.js | head -4; NODE_ENV=test npx mocha packages/material-ui-lab/src/Skeleton/Skeleton.test.js 2>&1 | tail -80
~~~

**Result 6**

~~~
exit code 124 (went idle without ending and was stopped), 85.6s
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:5:import consoleErrorMock from 'test/utils/consoleErrorMock';
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:555:      consoleErrorMock.spy();
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:559:      consoleErrorMock.reset();
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:577:      expect(consoleErrorMock.callCount()).to.equal(2); // strict mode renders twice


  ․․․!․․․!!!!!

  6 passing (371ms)
  6 failing

  1) <Skeleton />
       Material-UI component API
         does spread props to the root component:
     Error: Method “props” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/src/ReactWrapper.js:1168:13)
      at ReactWrapper.props (node_modules/enzyme/src/ReactWrapper.js:710:17)
      at Context.<anonymous> (packages/material-ui/src/test-utils/describeConformance.js:96:29)
      at processImmediate (node:internal/timers:466:21)

  2) <Skeleton />
       Material-UI component API
         ref
           attaches the ref:
     AssertionError: expected <div class="MuiSkeleton-root MuiSkeleton-text MuiSkeleton-pulse"></div> to be an instance of HTMLSpanElement
      at onRef (packages/material-ui/src/test-utils/describeConformance.js:116:16)
      at testRef (packages/material-ui/src/test-utils/testRef.js:20:3)
      at Context.<anonymous> (packages/material-ui/src/test-utils/describeConformance.js:115:7)
      at processImmediate (node:internal/timers:466:21)

  3) <Skeleton />
       inside a paragraph
         should not warn in the secondary prop of ListItemText:

      AssertionError: expected <div class="MuiSkeleton-root MuiSkeleton-text MuiSkeleton-pulse"></div> to have property 'nodeName' of 'SPAN', but got 'DIV'
      + expected - actual

      -DIV
      +SPAN

      at Context.<anonymous> (packages/material-ui-lab/src/Skeleton/Skeleton.test.js:56:71)
      at processImmediate (node:internal/timers:466:21)

  4) <Skeleton />
       inside a paragraph
         should render valid content with variant="text":

      AssertionError: expected <div class="MuiSkeleton-root MuiSkeleton-text MuiSkeleton-pulse"></div> to have property 'nodeName' of 'SPAN', but got 'DIV'
      + expected - actual

      -DIV
      +SPAN

      at Context.<anonymous> (packages/material-ui-lab/src/Skeleton/Skeleton.test.js:69:73)
      at processImmediate (node:internal/timers:466:21)

  5) <Skeleton />
       inside a paragraph
         should render valid content with variant="rect":

      AssertionError: expected <div class="MuiSkeleton-root MuiSkeleton-rect MuiSkeleton-pulse"></div> to have property 'nodeName' of 'SPAN', but got 'DIV'
      + expected - actual

      -DIV
      +SPAN

      at Context.<anonymous> (packages/material-ui-lab/src/Skeleton/Skeleton.test.js:69:73)
      at processImmediate (node:internal/timers:466:21)

  6) <Skeleton />
       inside a paragraph
         should render valid content with variant="circle":

      AssertionError: expected <div class="MuiSkeleton-root MuiSkeleton-circle MuiSkeleton-pulse"></div> to have property 'nodeName' of 'SPAN', but got 'DIV'
      + expected - actual

      -DIV
      +SPAN

      at Context.<anonymous> (packages/material-ui-lab/src/Skeleton/Skeleton.test.js:69:73)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The failures are the ones the issue describes. Next I'll fix the runtime code, the types and the API docs.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.js",
 "old": "component: Component = 'div'",
 "new": "component: Component = 'span'"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui-lab/src/Skeleton/Skeleton.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts",
 "old": "D extends React.ElementType = 'hr'>",
 "new": "D extends React.ElementType = 'span'>"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts",
 "old": "  defaultComponent: 'div';",
 "new": "  defaultComponent: D;"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/docs/pages/api/skeleton.md",
 "old": "<span class=\"prop-default\">'div'</span>",
 "new": "<span class=\"prop-default\">'span'</span>"
}
~~~

**Result 10**

~~~
Edited /testbed/docs/pages/api/skeleton.md (1 replacement(s)).
~~~

#### 11. bash

~~~
cd /testbed; grep -rn "defaultComponent: " packages/material-ui/src packages/material-ui-lab/src --include=*.d.ts | awk -F'defaultComponent' '{print $2}' | sort | uniq -c
~~~

**Result 11**

~~~
exit code 0, 0.2s
     29 : D;
      1 : M['
      1 : React.ElementType;

~~~

**Solver note**

~~~
The types now follow `defaultComponent: D` like every sibling. Next I'll run the tests, type check, lint and prettier, then compare the generated docs.


~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Skeleton/Skeleton.test.js 2>&1 | tail -30\nnpx eslint packages/material-ui-lab/src/Skeleton; npx prettier --check packages/material-ui-lab/src/Skeleton/*\nmkdir -p /tmp/api && BABEL_ENV=test timeout 100 npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src /tmp/api 2>&1 | tail -3; diff /tmp/api/skeleton.md docs/pages/api/skeleton.md && echo docs same; git status --short",
 "timeout_s": 240
}
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed/packages/material-ui-lab; cat > src/Skeleton/tmpcheck.tsx <<'E'\nimport * as React from 'react';\nimport Skeleton, { SkeletonProps } from '@material-ui/lab/Skeleton';\nconst r = React.createRef<HTMLSpanElement>();\nconst props: SkeletonProps = { ref: r, variant: 'rect', width: 1 };\nconst a: SkeletonProps<'a'> = { href: 'x' };\n<Skeleton onClick={e => { const s: HTMLSpanElement = e.currentTarget; }} />;\n<Skeleton {...props} />;\n<Skeleton component=\"a\" href=\"x\" />;\n// error expected\n<Skeleton href=\"x\" />;\nE\nnpx tsc --noEmit -p tsconfig.json 2>&1 | grep -v node_modules | head -20; rm src/Skeleton/tmpcheck.tsx; npx tslint -p tsconfig.json \"src/Skeleton/*.ts\"; cd /testbed; git status --short; git diff packages/*/src/Skeleton/Skeleton.d.ts",
 "timeout_s": 240
}
~~~

**Result 12**

~~~
exit code 0, 40.5s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․

  12 passing (377ms)

Checking formatting...
All matched files use Prettier code style!
Built markdown docs for TreeView
Built markdown docs for TreeItem
Built markdown docs for Alert
docs same
 M docs/pages/api/skeleton.md
 M package.json
 M packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
 M packages/material-ui-lab/src/Skeleton/Skeleton.js
 M packages/material-ui-lab/src/Skeleton/Skeleton.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Result 13**

~~~
exit code 0, 20.8s
 M docs/pages/api/skeleton.md
 M package.json
 M packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
 M packages/material-ui-lab/src/Skeleton/Skeleton.js
 M packages/material-ui-lab/src/Skeleton/Skeleton.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts b/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
index 1401fec02..622d85263 100644
--- a/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
+++ b/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
@@ -1,14 +1,14 @@
 import * as React from 'react';
 import { OverridableComponent, OverrideProps } from '@material-ui/core/OverridableComponent';

-export interface SkeletonTypeMap<P = {}, D extends React.ElementType = 'hr'> {
+export interface SkeletonTypeMap<P = {}, D extends React.ElementType = 'span'> {
   props: P & {
     animation?: 'pulse' | 'wave' | false;
     height?: number | string;
     variant?: 'text' | 'rect' | 'circle';
     width?: number | string;
   };
-  defaultComponent: 'div';
+  defaultComponent: D;
   classKey: SkeletonClassKey;
 }


~~~

**Assistant**

~~~
The type check printed nothing, but my deliberate error (`<Skeleton href>`) should have been reported. So that check hasn't proven anything yet, and I need to find out why.
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed/packages/material-ui-lab; cat ../../tsconfig.json; cat > src/Skeleton/tmpcheck.tsx <<'E'\nimport * as React from 'react';\nimport Skeleton, { SkeletonProps } from '@material-ui/lab/Skeleton';\nconst r = React.createRef<HTMLSpanElement>();\nconst props: SkeletonProps = { ref: r, variant: 'rect', width: 1 };\nconst a: SkeletonProps<'a'> = { href: 'x' };\n<Skeleton onClick={e => { const s: HTMLSpanElement = e.currentTarget; }} />;\n<Skeleton {...props} />;\n<Skeleton component=\"a\" href=\"x\" />;\n// errors expected\n<Skeleton href=\"x\" />;\nconst bad: number = 'x';\nE\nnpx tsc --version; npx tsc --noEmit -p tsconfig.json > /tmp/o 2>&1; echo rc $?; grep -c . /tmp/o; grep -n \"tmpcheck\" /tmp/o; head -5 /tmp/o; npx tsc --noEmit -p tsconfig.json --listFiles | grep -i skeleton; rm src/Skeleton/tmpcheck.tsx; cd /testbed; git status --short",
 "timeout_s": 240
}
~~~

**Result 14**

~~~
exit code 0, 19.8s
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
    "baseUrl": "./",
    "allowSyntheticDefaultImports": true,
    "noErrorTruncation": true,
    "allowJs": true,
    "paths": {
      "@material-ui/core": ["./packages/material-ui/src"],
      "@material-ui/core/*": ["./packages/material-ui/src/*"],
      "@material-ui/lab": ["./packages/material-ui-lab/src"],
      "@material-ui/lab/*": ["./packages/material-ui-lab/src/*"],
      "@material-ui/styles": ["./packages/material-ui-styles/src"],
      "@material-ui/styles/*": ["./packages/material-ui-styles/src/*"],
      "@material-ui/system": ["./packages/material-ui-system/src"],
      "@material-ui/types": ["./packages/material-ui-types"],
      "test/*": ["./test/*"]
    }
  },
  "exclude": ["**/build/"]
}
Version 3.2.4
rc 1
1105
../../node_modules/@types/chai/index.d.ts(363,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(363,36): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,32): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,35): error TS1005: ',' expected.
/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
/testbed/packages/material-ui-lab/src/Skeleton/index.d.ts
/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.js
/testbed/packages/material-ui-lab/src/Skeleton/Skeleton.test.js
/testbed/packages/material-ui-lab/src/Skeleton/index.js
/testbed/packages/material-ui-lab/src/Skeleton/tmpcheck.tsx
 M docs/pages/api/skeleton.md
 M package.json
 M packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
 M packages/material-ui-lab/src/Skeleton/Skeleton.js
 M packages/material-ui-lab/src/Skeleton/Skeleton.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Solver note**

~~~
The installed @types/chai has syntax that TypeScript 3.2.4 can't parse, which blocks semantic checks across the package. I'm checking only the Skeleton types with ambient types turned off.


~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; D=packages/material-ui-lab/src/Skeleton; cat > $D/tmpcheck.tsx <<'E'\nimport * as React from 'react';\nimport Skeleton, { SkeletonProps } from '@material-ui/lab/Skeleton';\nconst r = React.createRef<HTMLSpanElement>();\nconst props: SkeletonProps = { ref: r, variant: 'rect', width: 1 };\nconst a: SkeletonProps<'a'> = { href: 'x' };\n<Skeleton onClick={e => { const s: HTMLSpanElement = e.currentTarget; }} />;\n<Skeleton {...props} />;\n<Skeleton component=\"a\" href=\"x\" />;\n// errors expected\n<Skeleton href=\"x\" />;\nconst bad: number = 'x';\nE\ncat > tmp.tsconfig.json <<E\n{\"extends\":\"./tsconfig.json\",\"compilerOptions\":{\"types\":[],\"allowJs\":false,\"skipLibCheck\":true},\"files\":[\"$D/tmpcheck.tsx\"]}\nE\nnpx tsc -p tmp.tsconfig.json > /tmp/o 2>&1; echo rc $?; cut -c1-250 /tmp/o | head -20; rm $D/tmpcheck.tsx tmp.tsconfig.json; git status --short",
 "timeout_s": 240
}
~~~

**Result 15**

~~~
exit code 0, 8.7s
rc 1
packages/material-ui-lab/src/Skeleton/tmpcheck.tsx(10,2): error TS2322: Type '{ href: string; }' is not assignable to type 'IntrinsicAttributes & { animation?: false | "pulse" | "wave" | undefined; height?: string | number | undefined; variant?: "cir
  Property 'href' does not exist on type 'IntrinsicAttributes & { animation?: false | "pulse" | "wave" | undefined; height?: string | number | undefined; variant?: "circle" | "rect" | "text" | undefined; width?: string | number | undefined; } & Commo
packages/material-ui-lab/src/Skeleton/tmpcheck.tsx(11,7): error TS2322: Type '"x"' is not assignable to type 'number'.
 M docs/pages/api/skeleton.md
 M package.json
 M packages/material-ui-lab/src/Skeleton/Skeleton.d.ts
 M packages/material-ui-lab/src/Skeleton/Skeleton.js
 M packages/material-ui-lab/src/Skeleton/Skeleton.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`Skeleton` now renders a `<span>` by default instead of a `<div>`, so putting one in `ListItemText`'s `secondary` prop, or in any `<p>`, no longer logs the nesting error.

**What changed**
- **`Skeleton.js`**: the default `component` is now `'span'`. The issue only suggested this for `variant="text"`, but `rect` and `circle` are just as invalid inside a `<p>`, so it applies to all three. The styles already set `display: block`, so the layout stays the same. Passing `component="div"` still gives you a `<div>`.
- **`Skeleton.d.ts`**: the default element type is now `span`. It previously mixed `'hr'` and `'div'`. I also set `defaultComponent: D`, as the sibling components do, so `SkeletonProps<'a'>` accepts link props such as `href`.
- **`docs/pages/api/skeleton.md`**: the default is updated and matches the output of the docs generator.

**Checks**
- All 12 tests in the updated `Skeleton.test.js` pass; 6 of them failed before the fix. They cover the `ListItemText` case, each variant inside a `<p>`, and the `component` override. ESLint and Prettier are clean.
- The existing `Skeleton.test.js` expected a `<div>` root, so its two conformance checks fail against the fix if that file is run unchanged. I updated them to `span`, but test changes are left out of the patch.
- The full type check of the lab package can't run here, because the installed `@types/chai` uses syntax TypeScript 3.2.4 can't parse. I checked the Skeleton types on their own instead: correct usage compiles and incorrect props are rejected.

**For existing users:** refs typed as `HTMLDivElement`, or CSS that targets `div`, will need updating.

I also noticed that `SkeletonClassKey` still lists `animate`, although the actual classes are `pulse` and `wave`. That's a separate problem, so I left it alone.
~~~

Session completed.
