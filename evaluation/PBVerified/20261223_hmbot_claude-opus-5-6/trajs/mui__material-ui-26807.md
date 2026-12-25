# mui__material-ui-26807

Local evaluation result: resolved.

Submitted patch SHA-256: `fd0b970f1a4b2895749e900816f975e029698bd779305b9668dc5895d7add5a0`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd packages/mui-material/src/StepLabel && ls && cat StepLabel.js StepLabel.d.ts StepLabel.test.js; git log --oneline | head -3; cat /testbed/docs/pages/api-docs/step-label.json /testbed/docs/translations/api-docs/step-label/step-label.json
~~~

**Result 1**

~~~
exit code 0, 0.2s
/usr/bin/bash: line 1: cd: packages/mui-material/src/StepLabel: No such file or directory
567e6cf97d [IconButton] Remove label span (#26801)
15413e8761 [docs] Improve notification color (#26796)
2bd2db5f63 [system] Add ThemeProvider component (#26787)
{
  "props": {
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "error": { "type": { "name": "bool" } },
    "icon": { "type": { "name": "node" } },
    "optional": { "type": { "name": "node" } },
    "StepIconComponent": { "type": { "name": "elementType" } },
    "StepIconProps": { "type": { "name": "object" } },
    "sx": { "type": { "name": "object" } }
  },
  "name": "StepLabel",
  "styles": {
    "classes": [
      "root",
      "horizontal",
      "vertical",
      "label",
      "active",
      "completed",
      "error",
      "disabled",
      "iconContainer",
      "alternativeLabel",
      "labelContainer"
    ],
    "globalClasses": { "error": "Mui-error", "disabled": "Mui-disabled" },
    "name": "MuiStepLabel"
  },
  "spread": true,
  "forwardsRefTo": "HTMLSpanElement",
  "filename": "/packages/material-ui/src/StepLabel/StepLabel.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/components/steppers/\">Steppers</a></li></ul>",
  "styledComponent": true,
  "cssComponent": false
}
{
  "componentDescription": "",
  "propDescriptions": {
    "children": "In most cases will simply be a string containing a title for the label.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "error": "If <code>true</code>, the step is marked as failed.",
    "icon": "Override the default label of the step icon.",
    "optional": "The optional node to display.",
    "StepIconComponent": "The component to render in place of the <a href=\"/api/step-icon/\"><code>StepIcon</code></a>.",
    "StepIconProps": "Props applied to the <a href=\"/api/step-icon/\"><code>StepIcon</code></a> element.",
    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/basics/#the-sx-prop\">`sx` page</a> for more details."
  },
  "classDescriptions": {
    "root": { "description": "Styles applied to the root element." },
    "horizontal": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>orientation=\"horizontal\"</code>"
    },
    "vertical": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>orientation=\"vertical\"</code>"
    },
    "label": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the Typography component that wraps `children`"
    },
    "active": {
      "description": "Pseudo-class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the `Typography` component",
      "conditions": "<code>active={true}</code>"
    },
    "completed": {
      "description": "Pseudo-class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the `Typography` component",
      "conditions": "<code>completed={true}</code>"
    },
    "error": {
      "description": "Pseudo-class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element and `Typography` component",
      "conditions": "<code>error={true}</code>"
    },
    "disabled": {
      "description": "Pseudo-class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element and `Typography` component",
      "conditions": "<code>disabled={true}</code>"
    },
    "iconContainer": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the `icon` container element"
    },
    "alternativeLabel": {
      "description": "Pseudo-class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root and icon container and `Typography`",
      "conditions": "<code>alternativeLabel={true}</code>"
    },
    "labelContainer": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the container element which wraps `Typography` and `optional`"
    }
  }
}

~~~

#### 2. bash

~~~
grep -rn "componentsProps" packages/mui-material/src --include=*.js --include=*.d.ts --include=*.ts --include=*.tsx | head -80; grep -n '"' package.json | sed -n 1,70p; ls packages/mui-material/src/Step*
~~~

**Result 2**

~~~
exit code 2, 0.2s
/usr/bin/grep: packages/mui-material/src: No such file or directory
2:  "version": "5.0.0-alpha.37",
3:  "private": true,
4:  "scripts": {
5:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
6:    "deduplicate": "node scripts/deduplicate.js",
7:    "benchmark:browser": "yarn workspace benchmark browser",
8:    "build:codesandbox": "lerna run --parallel --scope \"@material-ui/*\" build",
9:    "release:version": "lerna version --exact --no-changelog --no-push --no-git-tag-version",
10:    "release:build": "lerna run --parallel --scope \"@material-ui/*\" build",
11:    "release:changelog": "node scripts/releaseChangelog",
12:    "release:publish": "lerna publish from-package --dist-tag next --contents build",
13:    "release:publish:dry-run": "lerna publish from-package --dist-tag next --contents build --registry=\"http://localhost:4873/\"",
14:    "release:tag": "node scripts/releaseTag",
15:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
16:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js",
17:    "docs:build": "yarn workspace docs build",
18:    "docs:build-sw": "yarn workspace docs build-sw",
19:    "docs:build-color-preview": "babel-node scripts/buildColorTypes",
20:    "docs:deploy": "yarn workspace docs deploy",
21:    "docs:dev": "yarn workspace docs dev",
22:    "docs:export": "yarn workspace docs export",
23:    "docs:icons": "yarn workspace docs icons",
24:    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
25:    "docs:start": "yarn workspace docs start",
26:    "docs:i18n": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/i18n.js",
27:    "docs:typescript": "yarn docs:typescript:formatted --watch",
28:    "docs:typescript:check": "yarn workspace docs typescript",
29:    "docs:typescript:formatted": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/formattedTSDemos",
30:    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
31:    "extract-error-codes": "cross-env MUI_EXTRACT_ERROR_CODES=true lerna run --parallel build:modern",
32:    "framer:build": "yarn workspace framer build",
33:    "install:codesandbox": "PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 yarn install --ignore-engines",
34:    "jsonlint": "node ./scripts/jsonlint.js",
35:    "lint": "eslint . --cache --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
36:    "lint:ci": "eslint . --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
37:    "stylelint": "stylelint --reportInvalidScopeDisables --reportNeedlessDisables 'docs/**/*.{js,ts,tsx}'",
38:    "prettier": "node ./scripts/prettier.js",
39:    "prettier:all": "node ./scripts/prettier.js write",
40:    "size:snapshot": "node --max-old-space-size=2048 ./scripts/sizeSnapshot/create",
41:    "size:why": "yarn size:snapshot --analyze",
42:    "start": "yarn && yarn docs:dev",
43:    "t": "node test/cli.js",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
52:    "test:e2e:server": "serve test/e2e",
53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
59:    "test:regressions:server": "serve test/regressions",
60:    "test:umd": "node packages/material-ui/test/umd/run.js",
61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
62:    "test:watch": "yarn test:unit --watch",
63:    "test:argos": "node ./scripts/pushArgos.js",
64:    "typescript": "lerna run --no-bail --parallel typescript",
65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
67:  "devDependencies": {
68:    "@babel/cli": "^7.10.1",
69:    "@babel/core": "^7.10.2",
70:    "@babel/node": "^7.10.1",
71:    "@babel/plugin-proposal-class-properties": "^7.10.1",
72:    "@babel/plugin-proposal-object-rest-spread": "^7.10.1",
/usr/bin/ls: cannot access 'packages/mui-material/src/Step*': No such file or directory

~~~

#### 3. bash

~~~
cd packages/material-ui/src/StepLabel && ls && cat StepLabel.js StepLabel.d.ts StepLabel.test.js
~~~

**Result 3**

~~~
exit code 0, 0.2s
StepLabel.d.ts
StepLabel.js
StepLabel.test.js
index.d.ts
index.js
stepLabelClasses.ts
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { unstable_composeClasses as composeClasses } from '@material-ui/unstyled';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import Typography from '../Typography';
import StepIcon from '../StepIcon';
import StepperContext from '../Stepper/StepperContext';
import StepContext from '../Step/StepContext';
import stepLabelClasses, { getStepLabelUtilityClass } from './stepLabelClasses';

const useUtilityClasses = (styleProps) => {
  const { classes, orientation, active, completed, error, disabled, alternativeLabel } = styleProps;

  const slots = {
    root: [
      'root',
      orientation,
      error && 'error',
      disabled && 'disabled',
      alternativeLabel && 'alternativeLabel',
    ],
    label: [
      'label',
      active && 'active',
      completed && 'completed',
      error && 'error',
      disabled && 'disabled',
      alternativeLabel && 'alternativeLabel',
    ],
    iconContainer: ['iconContainer', alternativeLabel && 'alternativeLabel'],
    labelContainer: ['labelContainer'],
  };

  return composeClasses(slots, getStepLabelUtilityClass, classes);
};

const StepLabelRoot = styled('span', {
  name: 'MuiStepLabel',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { styleProps } = props;

    return {
      ...styles.root,
      ...styles[styleProps.orientation],
    };
  },
})(({ styleProps }) => ({
  /* Styles applied to the root element. */
  display: 'flex',
  alignItems: 'center',
  [`&.${stepLabelClasses.alternativeLabel}`]: {
    flexDirection: 'column',
  },
  [`&.${stepLabelClasses.disabled}`]: {
    cursor: 'default',
  },
  /* Styles applied to the root element if `orientation="vertical"`. */
  ...(styleProps.orientation === 'vertical' && {
    textAlign: 'left',
    padding: '8px 0',
  }),
}));

const StepLabelLabel = styled(Typography, {
  name: 'MuiStepLabel',
  slot: 'Label',
  overridesResolver: (props, styles) => styles.label,
})(({ theme }) => ({
  /* Styles applied to the Typography component that wraps `children`. */
  transition: theme.transitions.create('color', {
    duration: theme.transitions.duration.shortest,
  }),
  [`&.${stepLabelClasses.active}`]: {
    color: theme.palette.text.primary,
    fontWeight: 500,
  },
  [`&.${stepLabelClasses.completed}`]: {
    color: theme.palette.text.primary,
    fontWeight: 500,
  },
  [`&.${stepLabelClasses.alternativeLabel}`]: {
    textAlign: 'center',
    marginTop: 16,
  },
  [`&.${stepLabelClasses.error}`]: {
    color: theme.palette.error.main,
  },
}));

const StepLabelIconContainer = styled('span', {
  name: 'MuiStepLabel',
  slot: 'IconContainer',
  overridesResolver: (props, styles) => styles.iconContainer,
})(() => ({
  /* Styles applied to the `icon` container element. */
  flexShrink: 0, // Fix IE11 issue
  display: 'flex',
  paddingRight: 8,
  [`&.${stepLabelClasses.alternativeLabel}`]: {
    paddingRight: 0,
  },
}));

const StepLabelLabelContainer = styled('span', {
  name: 'MuiStepLabel',
  slot: 'LabelContainer',
  overridesResolver: (props, styles) => styles.labelContainer,
})(({ theme }) => ({
  /* Styles applied to the container element which wraps `Typography` and `optional`. */
  width: '100%',
  color: theme.palette.text.secondary,
}));

const StepLabel = React.forwardRef(function StepLabel(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStepLabel' });
  const {
    children,
    className,
    error = false,
    icon: iconProp,
    optional,
    StepIconComponent: StepIconComponentProp,
    StepIconProps,
    ...other
  } = props;

  const { alternativeLabel, orientation } = React.useContext(StepperContext);
  const { active, disabled, completed, icon: iconContext } = React.useContext(StepContext);
  const icon = iconProp || iconContext;

  let StepIconComponent = StepIconComponentProp;

  if (icon && !StepIconComponent) {
    StepIconComponent = StepIcon;
  }

  const styleProps = {
    ...props,
    active,
    alternativeLabel,
    completed,
    disabled,
    error,
    orientation,
  };

  const classes = useUtilityClasses(styleProps);

  return (
    <StepLabelRoot
      className={clsx(classes.root, className)}
      ref={ref}
      styleProps={styleProps}
      {...other}
    >
      {icon || StepIconComponent ? (
        <StepLabelIconContainer className={classes.iconContainer} styleProps={styleProps}>
          <StepIconComponent
            completed={completed}
            active={active}
            error={error}
            icon={icon}
            {...StepIconProps}
          />
        </StepLabelIconContainer>
      ) : null}
      <StepLabelLabelContainer className={classes.labelContainer} styleProps={styleProps}>
        {children ? (
          <StepLabelLabel
            variant="body2"
            component="span"
            display="block"
            className={classes.label}
            styleProps={styleProps}
          >
            {children}
          </StepLabelLabel>
        ) : null}
        {optional}
      </StepLabelLabelContainer>
    </StepLabelRoot>
  );
});

StepLabel.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * In most cases will simply be a string containing a title for the label.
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
   * If `true`, the step is marked as failed.
   * @default false
   */
  error: PropTypes.bool,
  /**
   * Override the default label of the step icon.
   */
  icon: PropTypes.node,
  /**
   * The optional node to display.
   */
  optional: PropTypes.node,
  /**
   * The component to render in place of the [`StepIcon`](/api/step-icon/).
   */
  StepIconComponent: PropTypes.elementType,
  /**
   * Props applied to the [`StepIcon`](/api/step-icon/) element.
   */
  StepIconProps: PropTypes.object,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.object,
};

StepLabel.muiName = 'StepLabel';

export default StepLabel;
import * as React from 'react';
import { SxProps } from '@material-ui/system';
import { InternalStandardProps as StandardProps } from '..';
import { StepIconProps } from '../StepIcon';
import { Theme } from '../styles';
import { StepLabelClasses } from './stepLabelClasses';

export interface StepLabelProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {
  /**
   * In most cases will simply be a string containing a title for the label.
   */
  children?: React.ReactNode;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<StepLabelClasses>;
  /**
   * If `true`, the step is marked as failed.
   * @default false
   */
  error?: boolean;
  /**
   * Override the default label of the step icon.
   */
  icon?: React.ReactNode;
  /**
   * The optional node to display.
   */
  optional?: React.ReactNode;
  /**
   * The component to render in place of the [`StepIcon`](/api/step-icon/).
   */
  StepIconComponent?: React.ElementType;
  /**
   * Props applied to the [`StepIcon`](/api/step-icon/) element.
   */
  StepIconProps?: Partial<StepIconProps>;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

export type StepLabelClasskey = keyof NonNullable<StepLabelProps['classes']>;

/**
 *
 * Demos:
 *
 * - [Steppers](https://material-ui.com/components/steppers/)
 *
 * API:
 *
 * - [StepLabel API](https://material-ui.com/api/step-label/)
 */
declare const StepLabel: ((props: StepLabelProps) => JSX.Element) & { muiName: string };

export default StepLabel;
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender, createMount, describeConformanceV5 } from 'test/utils';
import Typography, { typographyClasses } from '@material-ui/core/Typography';
import Stepper from '@material-ui/core/Stepper';
import Step from '@material-ui/core/Step';
import { stepIconClasses as iconClasses } from '@material-ui/core/StepIcon';
import StepLabel, { stepLabelClasses as classes } from '@material-ui/core/StepLabel';

describe('<StepLabel />', () => {
  const mount = createMount();
  const render = createClientRender();

  describeConformanceV5(<StepLabel />, () => ({
    classes,
    inheritComponent: 'span',
    muiName: 'MuiStepLabel',
    mount,
    render,
    refInstanceof: window.HTMLSpanElement,
    testVariantProps: { error: true },
    skip: ['componentProp', 'componentsProp'],
  }));

  describe('label content', () => {
    it('renders the label from children', () => {
      const { getByText } = render(<StepLabel>Step One</StepLabel>);
      getByText('Step One');
    });

    it('renders <StepIcon> with props passed through StepIconProps', () => {
      const stepIconProps = { error: true };

      const { container } = render(
        <Stepper alternativeLabel>
          <Step active completed>
            <StepLabel StepIconProps={stepIconProps}>Step One</StepLabel>
          </Step>
        </Stepper>,
      );

      const icon = container.querySelector(`.${iconClasses.root}`);
      // Should render WarningIcon instead of CheckCircleIcon because of { error: true } props
      expect(icon).to.have.attribute('data-testid').equal('WarningIcon');
    });
  });

  describe('prop: StepIconComponent', () => {
    it('should render', () => {
      const CustomizedIcon = () => <div data-testid="custom-icon" />;
      const { container, getByTestId } = render(
        <Step active completed>
          <StepLabel StepIconComponent={CustomizedIcon}>Step One</StepLabel>
        </Step>,
      );

      const icon = container.querySelector(`.${classes.iconContainer}`);
      const label = container.querySelector(`.${classes.label}`);

      getByTestId('custom-icon');
      expect(icon).not.to.equal(null);
      expect(icon).not.to.have.attribute('data-testid').equal('CheckCircleIcon');
      expect(label).to.have.class(classes.active);
      expect(label).to.have.class(classes.completed);
    });

    it('should not render', () => {
      const { container } = render(
        <Step active completed>
          <StepLabel>Step One</StepLabel>
        </Step>,
      );

      const icon = container.querySelector(`.${iconClasses.root}`);
      expect(icon).to.equal(null);
    });
  });

  describe('<Step /> prop: active', () => {
    it('renders <Typography> with the className active', () => {
      const { container } = render(
        <Step active>
          <StepLabel>Step One</StepLabel>
        </Step>,
      );

      const typography = container.querySelector(`.${typographyClasses.root}`);
      expect(typography).to.have.class(classes.active);
    });

    it('renders <StepIcon> with the <Step /> prop active set to true', () => {
      const { container } = render(
        <Stepper>
          <Step active>
            <StepLabel>Step One</StepLabel>
          </Step>
        </Stepper>,
      );

      const icon = container.querySelector(`.${iconClasses.root}`);
      expect(icon).to.have.class(iconClasses.active);
    });

    it('renders <Typography> without the className active', () => {
      const { container } = render(
        <Step active={false}>
          <StepLabel>Step One</StepLabel>
        </Step>,
      );

      const typography = container.querySelector(`.${typographyClasses.root}`);
      expect(typography).not.to.have.class(classes.active);
    });
  });

  describe('<Step /> prop: completed', () => {
    it('renders <Typography> with the className completed', () => {
      const { container } = render(
        <Step completed>
          <StepLabel>Step One</StepLabel>
        </Step>,
      );

      const typography = container.querySelector(`.${typographyClasses.root}`);
      expect(typography).to.have.class(classes.active);
    });

    it('renders <StepIcon> with the prop completed set to true', () => {
      const { container } = render(
        <Stepper>
          <Step completed>
            <StepLabel>Step One</StepLabel>
          </Step>
        </Stepper>,
      );

      const icon = container.querySelector(`.${iconClasses.root}`);
      expect(icon).to.have.class(iconClasses.active);
    });
  });

  describe('prop: error', () => {
    it('renders <Typography> with the className error', () => {
      const { container } = render(<StepLabel error>Step One</StepLabel>);

      const typography = container.querySelector(`.${typographyClasses.root}`);
      expect(typography).to.have.class(classes.error);
    });

    it('renders <StepIcon> with the prop error set to true', () => {
      const { container } = render(
        <Stepper>
          <Step>
            <StepLabel error>Step One</StepLabel>
          </Step>
        </Stepper>,
      );

      const icon = container.querySelector(`.${iconClasses.root}`);
      expect(icon).to.have.class(classes.error);
    });
  });

  describe('<Step /> prop: disabled', () => {
    it('renders with disabled className when disabled', () => {
      const { container } = render(
        <Step disabled>
          <StepLabel>Step One</StepLabel>
        </Step>,
      );

      const label = container.querySelector(`.${classes.root}`);
      expect(label).to.have.class(classes.disabled);
    });
  });

  describe('prop: optional = Optional Text', () => {
    it('creates a <Typography> component with text "Optional Text"', () => {
      const { getByText } = render(
        <StepLabel optional={<Typography variant="caption">Optional Text</Typography>}>
          Step One
        </StepLabel>,
      );

      getByText('Optional Text');
    });
  });
});

~~~

#### 4. bash

~~~
cd packages; grep -rnE "componentsProps|TypographyProps" material-ui/src material-ui-lab/src material-ui-unstyled/src | cut -c1-200 | head -120; ls -d material-ui/src/Step*; grep -rn "componentsProps" ../docs/pages/api-docs/*.json; git log --oneline -S"componentsProps" -- material-ui/src | head
~~~

**Result 4**

~~~
exit code 0, 0.3s
material-ui/src/InputBase/InputBase.d.ts:56:  componentsProps?: {
material-ui/src/InputBase/InputBase.d.ts:59:      styleProps?: Omit<InputBaseProps, 'components' | 'componentsProps'> & {
material-ui/src/InputBase/InputBase.d.ts:66:      styleProps?: Omit<InputBaseProps, 'components' | 'componentsProps'> & {
material-ui/src/InputBase/InputBase.js:230:    componentsProps = {},
material-ui/src/InputBase/InputBase.js:480:  const rootProps = componentsProps.root || {};
material-ui/src/InputBase/InputBase.js:483:  inputProps = { ...inputProps, ...componentsProps.input };
material-ui/src/InputBase/InputBase.js:598:  componentsProps: PropTypes.object,
material-ui/src/Slider/Slider.d.ts:56:type SliderRootProps = NonNullable<SliderTypeMap['props']['componentsProps']>['root'];
material-ui/src/Slider/Slider.d.ts:57:type SliderMarkProps = NonNullable<SliderTypeMap['props']['componentsProps']>['mark'];
material-ui/src/Slider/Slider.d.ts:58:type SliderMarkLabelProps = NonNullable<SliderTypeMap['props']['componentsProps']>['markLabel'];
material-ui/src/Slider/Slider.d.ts:59:type SliderRailProps = NonNullable<SliderTypeMap['props']['componentsProps']>['rail'];
material-ui/src/Slider/Slider.d.ts:60:type SliderTrackProps = NonNullable<SliderTypeMap['props']['componentsProps']>['track'];
material-ui/src/Slider/Slider.d.ts:61:type SliderThumbProps = NonNullable<SliderTypeMap['props']['componentsProps']>['thumb'];
material-ui/src/Slider/Slider.d.ts:62:type SliderValueLabelProps = NonNullable<SliderTypeMap['props']['componentsProps']>['valueLabel'];
material-ui/src/Slider/Slider.js:430:    componentsProps = {},
material-ui/src/Slider/Slider.js:454:      componentsProps={{
material-ui/src/Slider/Slider.js:455:        ...componentsProps,
material-ui/src/Slider/Slider.js:457:          ...componentsProps.root,
material-ui/src/Slider/Slider.js:459:            styleProps: { ...componentsProps.root?.styleProps, color, size },
material-ui/src/Slider/Slider.js:463:          ...componentsProps.thumb,
material-ui/src/Slider/Slider.js:465:            styleProps: { ...componentsProps.thumb?.styleProps, color, size },
material-ui/src/Slider/Slider.js:469:          ...componentsProps.track,
material-ui/src/Slider/Slider.js:471:            styleProps: { ...componentsProps.track?.styleProps, color, size },
material-ui/src/Slider/Slider.js:475:          ...componentsProps.valueLabel,
material-ui/src/Slider/Slider.js:477:            styleProps: { ...componentsProps.valueLabel?.styleProps, color, size },
material-ui/src/Slider/Slider.js:558:  componentsProps: PropTypes.object,
material-ui/src/Slider/Slider.test.js:220:          componentsProps={{ thumb: { 'data-testid': 'thumb' } }}
material-ui/src/Slider/Slider.test.js:705:          componentsProps={{ thumb: { 'data-testid': 'thumb' } }}
material-ui/src/Slider/Slider.test.js:722:          componentsProps={{ thumb: { 'data-testid': 'thumb' } }}
material-ui/src/Slider/Slider.test.js:847:            componentsProps={{ thumb: { 'data-testid': 'thumb' } }}
material-ui/src/Backdrop/Backdrop.d.ts:39:type BackdropRootProps = NonNullable<BackdropTypeMap['props']['componentsProps']>['root'];
material-ui/src/Backdrop/Backdrop.js:49:    componentsProps = {},
material-ui/src/Backdrop/Backdrop.js:75:        componentsProps={{
material-ui/src/Backdrop/Backdrop.js:77:            ...componentsProps.root,
material-ui/src/Backdrop/Backdrop.js:79:              styleProps: { ...componentsProps.root?.styleProps },
material-ui/src/Backdrop/Backdrop.js:121:  componentsProps: PropTypes.object,
material-ui/src/Link/Link.d.ts:6:import { TypographyProps } from '../Typography';
material-ui/src/Link/Link.d.ts:24:      color?: TypographyProps['color'];
material-ui/src/Link/Link.d.ts:32:      TypographyClasses?: TypographyProps['classes'];
material-ui/src/Link/Link.d.ts:42:      variant?: TypographyProps['variant'];
material-ui/src/Link/Link.d.ts:62:  DistributiveOmit<TypographyProps, 'children' | 'component' | 'color' | 'variant'>;
material-ui/src/ListItem/ListItem.js:181:    componentsProps = {},
material-ui/src/ListItem/ListItem.js:240:  const rootProps = componentsProps.root || {};
material-ui/src/ListItem/ListItem.js:395:  componentsProps: PropTypes.object,
material-ui/src/ListItem/ListItem.d.ts:100:      componentsProps?: {
material-ui/src/ListItem/ListItem.d.ts:103:          styleProps?: Omit<ListItemBaseProps, 'components' | 'componentsProps'> & {
material-ui/src/FormControlLabel/FormControlLabel.d.ts:4:import { TypographyProps } from '../Typography';
material-ui/src/FormControlLabel/FormControlLabel.d.ts:27:    typography?: TypographyProps;
material-ui/src/Badge/Badge.d.ts:52:type BadgeRootProps = NonNullable<BadgeTypeMap['props']['componentsProps']>['root'];
material-ui/src/Badge/Badge.d.ts:53:type BadgeBadgeProps = NonNullable<BadgeTypeMap['props']['componentsProps']>['badge'];
material-ui/src/Badge/Badge.js:196:    componentsProps = {},
material-ui/src/Badge/Badge.js:235:      componentsProps={{
material-ui/src/Badge/Badge.js:237:          ...componentsProps.root,
material-ui/src/Badge/Badge.js:239:            styleProps: { ...componentsProps.root?.styleProps, color },
material-ui/src/Badge/Badge.js:243:          ...componentsProps.badge,
material-ui/src/Badge/Badge.js:245:            styleProps: { ...componentsProps.badge?.styleProps, color },
material-ui/src/Badge/Badge.js:304:  componentsProps: PropTypes.object,
material-ui/src/styles/props.d.ts:116:import { TypographyProps } from '../Typography';
material-ui/src/styles/props.d.ts:237:  MuiTypography: TypographyProps;
material-ui/src/Typography/Typography.d.ts:9:export interface TypographyPropsVariantOverrides {}
material-ui/src/Typography/Typography.d.ts:53:      variant?: OverridableStringUnion<Variant | 'inherit', TypographyPropsVariantOverrides>;
material-ui/src/Typography/Typography.d.ts:74:        Record<OverridableStringUnion<Variant | 'inherit', TypographyPropsVariantOverrides>, string>
material-ui/src/Typography/Typography.d.ts:93:export type TypographyProps<
material-ui/src/FilledInput/FilledInput.js:204:      componentsProps={{ root: { styleProps }, input: { styleProps } }}
material-ui/src/TablePagination/TablePagination.test.js:48:      skip: ['themeVariants', 'componentsProps'],
material-ui/src/ListItemText/ListItemText.js:64:    primaryTypographyProps,
material-ui/src/ListItemText/ListItemText.js:66:    secondaryTypographyProps,
material-ui/src/ListItemText/ListItemText.js:92:        {...primaryTypographyProps}
material-ui/src/ListItemText/ListItemText.js:106:        {...secondaryTypographyProps}
material-ui/src/ListItemText/ListItemText.js:165:  primaryTypographyProps: PropTypes.object,
material-ui/src/ListItemText/ListItemText.js:174:  secondaryTypographyProps: PropTypes.object,
material-ui/src/ListItemText/ListItemText.spec.tsx:8:  <ListItemText primaryTypographyProps={{ component: 'incorrectComponent' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:9:  <ListItemText primaryTypographyProps={{ component: 'a', href: 'href' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:11:    primaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:18:    primaryTypographyProps={{ component: CustomComponent, prop1: 'prop1', prop2: 2 }}
material-ui/src/ListItemText/ListItemText.spec.tsx:21:  <ListItemText primaryTypographyProps={{ component: CustomComponent, prop2: 2 }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:22:  <ListItemText primaryTypographyProps={{ variant: 'h1' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:23:  <ListItemText primaryTypographyProps={{ align: 'left' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:25:    primaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:35:function secondaryTypographyPropsTest() {
material-ui/src/ListItemText/ListItemText.spec.tsx:37:  <ListItemText secondaryTypographyProps={{ component: 'incorrectComponent' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:38:  <ListItemText secondaryTypographyProps={{ component: 'a', href: 'href' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:40:    secondaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:47:    secondaryTypographyProps={{ component: CustomComponent, prop1: 'prop1', prop2: 2 }}
material-ui/src/ListItemText/ListItemText.spec.tsx:50:  <ListItemText secondaryTypographyProps={{ component: CustomComponent, prop2: 2 }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:51:  <ListItemText secondaryTypographyProps={{ variant: 'h1' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:52:  <ListItemText secondaryTypographyProps={{ align: 'left' }} />;
material-ui/src/ListItemText/ListItemText.spec.tsx:54:    secondaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:64:function mixedTypographyPropsTest() {
material-ui/src/ListItemText/ListItemText.spec.tsx:67:    primaryTypographyProps={{ component: 'incorrectComponent' }}
material-ui/src/ListItemText/ListItemText.spec.tsx:69:    secondaryTypographyProps={{ component: 'incorrectComponent' }}
material-ui/src/ListItemText/ListItemText.spec.tsx:72:    primaryTypographyProps={{ component: 'a', href: 'href' }}
material-ui/src/ListItemText/ListItemText.spec.tsx:73:    secondaryTypographyProps={{ component: 'a', href: 'href' }}
material-ui/src/ListItemText/ListItemText.spec.tsx:76:    primaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:81:    secondaryTypographyProps={{
material-ui/src/ListItemText/ListItemText.spec.tsx:88:    primaryTypographyProps={{ component: CustomComponent, prop1: 'prop1', prop2: 2 }}
material-ui/src/ListItemText/ListItemText.spec.tsx:89:    secondaryTypographyProps={{ component: CustomComponent, prop1: 'prop1', prop2: 2 }}
material-ui/src/ListItemText/ListItemText.spec.tsx:93:    primaryTypographyProps={{ component: CustomComponent, prop2: 2 }}
material-ui/src/ListItemText/ListItemText.spec.tsx:95:    secondaryTypographyProps={{ component: CustomComponent, prop2: 2 }}
material-ui/src/ListItemText/ListItemText.d.ts:4:import { TypographyProps } from '../Typography';
material-ui/src/ListItemText/ListItemText.d.ts:41:  primaryTypographyProps?: TypographyProps<
material-ui/src/ListItemText/ListItemText.d.ts:53:  secondaryTypographyProps?: TypographyProps<
material-ui/src/ListItemText/ListItemText.test.js:160:  it('should pass primaryTypographyProps to primary Typography component', () => {
material-ui/src/ListItemText/ListItemText.test.js:164:        primaryTypographyProps={{ 'data-test': 'foo' }}
material-ui/src/ListItemText/ListItemText.test.js:170:  it('should pass secondaryTypographyProps to secondary Typography component', () => {
material-ui/src/ListItemText/ListItemText.test.js:175:        secondaryTypographyProps={{ 'data-test': 'foo' }}
material-ui/src/Modal/Modal.d.ts:30:type ModalRootProps = NonNullable<ModalTypeMap['props']['componentsProps']>['root'];
material-ui/src/Modal/Modal.js:62:    componentsProps = {},
material-ui/src/Modal/Modal.js:102:      componentsProps={{
material-ui/src/Modal/Modal.js:104:          ...componentsProps.root,
material-ui/src/Modal/Modal.js:106:            styleProps: { ...componentsProps.root?.styleProps },
material-ui/src/Modal/Modal.js:162:  componentsProps: PropTypes.object,
material-ui/src/CardHeader/CardHeader.d.ts:3:import { TypographyProps } from '../Typography';
material-ui/src/CardHeader/CardHeader.d.ts:43:    subheaderTypographyProps?: TypographyProps<
material-ui/src/CardHeader/CardHeader.d.ts:59:    titleTypographyProps?: TypographyProps<
material-ui/src/CardHeader/CardHeader.js:82:    subheaderTypographyProps,
material-ui/src/CardHeader/CardHeader.js:84:    titleTypographyProps,
material-ui/src/CardHeader/CardHeader.js:104:        {...titleTypographyProps}
material-ui/src/CardHeader/CardHeader.js:120:        {...subheaderTypographyProps}
material-ui/src/CardHeader/CardHeader.js:200:  subheaderTypographyProps: PropTypes.object,
material-ui/src/Step
material-ui/src/StepButton
material-ui/src/StepConnector
material-ui/src/StepContent
material-ui/src/StepIcon
material-ui/src/StepLabel
material-ui/src/Stepper
../docs/pages/api-docs/backdrop-unstyled.json:10:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/backdrop.json:11:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/badge-unstyled.json:18:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/badge.json:25:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/clock-picker.json:15:    "componentsProps": { "type": { "name": "object" } },
../docs/pages/api-docs/date-picker.json:21:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/date-range-picker.json:32:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/date-time-picker.json:23:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/desktop-date-picker.json:18:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/desktop-date-range-picker.json:29:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/desktop-date-time-picker.json:20:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/input-base.json:16:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/list-item.json:16:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/mobile-date-picker.json:21:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/mobile-date-range-picker.json:32:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/mobile-date-time-picker.json:23:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/modal-unstyled.json:14:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/modal.json:14:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/slider-unstyled.json:15:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/slider.json:22:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/static-date-picker.json:18:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/static-date-range-picker.json:29:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
../docs/pages/api-docs/static-date-time-picker.json:20:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
b8120baea6 [Slider] Adjust css to match the specification (#26632)
1406f5137b [Menu] Use ButtonBase in MenuItem (#26591)
c5d91065dc [Slider] Fix support for non primary colors (#26285)
352e0a8f92 [Table] Migrate TablePagination to emotion (#25809)
c42535314e [Modal] Migrate to emotion + unstyled (#24857)
e5fa0c67c5 [Backdrop] Migrate to unstyled (#24985)
22491f2568 [Menu] Migrate MenuItem to emotion (#24631)
74eea69384 [TextField] Migrate Input component to emotion (#24638)
4aca56747d [TextField] Migrate FilledInput to emotion (#24634)
9499083503 [Slider] Allow mobile VO users to interact with Sliders (#23902)

~~~

**Solver note**

~~~
The title's `componentsProps.label` follows an existing convention here, while the body's `TypographyProps` is what was originally requested. I'm checking how the closest siblings type, document and test this before writing tests.


~~~

#### 5. bash

~~~
cd packages/material-ui; cat src/FormControlLabel/FormControlLabel.d.ts | sed -n 1,60p; grep -n "ypography" -A3 src/FormControlLabel/FormControlLabel.js src/FormControlLabel/FormControlLabel.test.js; sed -n 25,65p src/ListItemText/ListItemText.d.ts; sed -n 45,75p src/InputBase/InputBase.d.ts; sed -n 590,600p src/InputBase/InputBase.js; sed -n 90,115p src/Typography/Typography.d.ts; cat src/StepButton/StepButton.js | sed -n 55,125p; ls src/*/*.spec.tsx test/typescript; cat package.json | grep -n typescript
~~~

**Result 5**

~~~
exit code 0, 0.3s
import * as React from 'react';
import { SxProps } from '@material-ui/system';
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
  componentProps?: {
    /**
     * Props applied to the Typography wrapper of the passed label.
     * This is unused if disableTpography is true.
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
   * The text to be used in an enclosing label element.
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
   * @param {object} event The event source of the callback.
   * You can pull out the new checked state by accessing `event.target.checked` (boolean).
   */
src/FormControlLabel/FormControlLabel.js:7:import Typography from '../Typography';
src/FormControlLabel/FormControlLabel.js-8-import capitalize from '../utils/capitalize';
src/FormControlLabel/FormControlLabel.js-9-import styled from '../styles/styled';
src/FormControlLabel/FormControlLabel.js-10-import useThemeProps from '../styles/useThemeProps';
--
src/FormControlLabel/FormControlLabel.js:81:    disableTypography,
src/FormControlLabel/FormControlLabel.js-82-    inputRef,
src/FormControlLabel/FormControlLabel.js-83-    label,
src/FormControlLabel/FormControlLabel.js-84-    labelPlacement = 'end',
--
src/FormControlLabel/FormControlLabel.js:128:      {label.type === Typography || disableTypography ? (
src/FormControlLabel/FormControlLabel.js-129-        label
src/FormControlLabel/FormControlLabel.js-130-      ) : (
src/FormControlLabel/FormControlLabel.js:131:        <Typography component="span" className={classes.label} {...componentProps.typography}>
src/FormControlLabel/FormControlLabel.js-132-          {label}
src/FormControlLabel/FormControlLabel.js:133:        </Typography>
src/FormControlLabel/FormControlLabel.js-134-      )}
src/FormControlLabel/FormControlLabel.js-135-    </FormControlLabelRoot>
src/FormControlLabel/FormControlLabel.js-136-  );
--
src/FormControlLabel/FormControlLabel.js:170:   * If `true`, the label is rendered as it is passed without an additional typography node.
src/FormControlLabel/FormControlLabel.js-171-   */
src/FormControlLabel/FormControlLabel.js:172:  disableTypography: PropTypes.bool,
src/FormControlLabel/FormControlLabel.js-173-  /**
src/FormControlLabel/FormControlLabel.js-174-   * Pass a ref to the `input` element.
src/FormControlLabel/FormControlLabel.js-175-   */
--
src/FormControlLabel/FormControlLabel.test.js:9:import Typography from '@material-ui/core/Typography';
src/FormControlLabel/FormControlLabel.test.js-10-
src/FormControlLabel/FormControlLabel.test.js-11-describe('<FormControlLabel />', () => {
src/FormControlLabel/FormControlLabel.test.js-12-  const render = createClientRender();
--
src/FormControlLabel/FormControlLabel.test.js:94:  describe('prop: disableTypography', () => {
src/FormControlLabel/FormControlLabel.test.js:95:    it('should not add a typography component', () => {
src/FormControlLabel/FormControlLabel.test.js-96-      const { getByTestId } = render(
src/FormControlLabel/FormControlLabel.test.js-97-        <FormControlLabel
src/FormControlLabel/FormControlLabel.test.js-98-          label={<div name="test">Pizza</div>}
src/FormControlLabel/FormControlLabel.test.js:99:          disableTypography
src/FormControlLabel/FormControlLabel.test.js-100-          data-testid="FormControlLabel"
src/FormControlLabel/FormControlLabel.test.js-101-          control={<div />}
src/FormControlLabel/FormControlLabel.test.js-102-        />,
--
src/FormControlLabel/FormControlLabel.test.js:108:    it('should auto disable when passed a Typography component', () => {
src/FormControlLabel/FormControlLabel.test.js-109-      const { getByTestId } = render(
src/FormControlLabel/FormControlLabel.test.js-110-        <FormControlLabel
src/FormControlLabel/FormControlLabel.test.js:111:          label={<Typography name="test">Pizza</Typography>}
src/FormControlLabel/FormControlLabel.test.js-112-          data-testid="FormControlLabel"
src/FormControlLabel/FormControlLabel.test.js-113-          control={<div />}
src/FormControlLabel/FormControlLabel.test.js-114-        />,
--
src/FormControlLabel/FormControlLabel.test.js:121:  describe('componentProps: typography', () => {
src/FormControlLabel/FormControlLabel.test.js:122:    it('should spread its contents to the typography element', () => {
src/FormControlLabel/FormControlLabel.test.js-123-      const { getByTestId } = render(
src/FormControlLabel/FormControlLabel.test.js-124-        <FormControlLabel
src/FormControlLabel/FormControlLabel.test.js-125-          label="Pizza"
--
src/FormControlLabel/FormControlLabel.test.js:127:            typography: {
src/FormControlLabel/FormControlLabel.test.js:128:              'data-testid': 'labelTypography',
src/FormControlLabel/FormControlLabel.test.js-129-              name: 'test',
src/FormControlLabel/FormControlLabel.test.js-130-            },
src/FormControlLabel/FormControlLabel.test.js-131-          }}
--
src/FormControlLabel/FormControlLabel.test.js:136:      expect(getByTestId('labelTypography')).to.have.attribute('name', 'test');
src/FormControlLabel/FormControlLabel.test.js-137-    });
src/FormControlLabel/FormControlLabel.test.js-138-  });
src/FormControlLabel/FormControlLabel.test.js-139-
   */
  disableTypography?: boolean;
  /**
   * If `true`, the children are indented.
   * This should be used if there is no left avatar or left icon.
   * @default false
   */
  inset?: boolean;
  /**
   * The main content element.
   */
  primary?: React.ReactNode;
  /**
   * These props will be forwarded to the primary typography component
   * (as long as disableTypography is not `true`).
   */
  primaryTypographyProps?: TypographyProps<
    PrimaryTypographyComponent,
    { component?: PrimaryTypographyComponent }
  >;
  /**
   * The secondary content element.
   */
  secondary?: React.ReactNode;
  /**
   * These props will be forwarded to the secondary typography component
   * (as long as disableTypography is not `true`).
   */
  secondaryTypographyProps?: TypographyProps<
    SecondaryTypographyComponent,
    { component?: SecondaryTypographyComponent }
  >;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

/**
 *
 * Demos:
   * @default {}
   */
  components?: {
    Root?: React.ElementType;
    Input?: React.ElementType;
  };

  /**
   * The props used for each slot inside the Input.
   * @default {}
   */
  componentsProps?: {
    root?: {
      as: React.ElementType;
      styleProps?: Omit<InputBaseProps, 'components' | 'componentsProps'> & {
        hiddenLabel?: boolean;
        focused?: boolean;
      };
    };
    input?: {
      as?: React.ElementType;
      styleProps?: Omit<InputBaseProps, 'components' | 'componentsProps'> & {
        hiddenLabel?: boolean;
        focused?: boolean;
      };
    };
  };
  /**
   * The default value. Use when the component is not controlled.
   */
  defaultValue?: unknown;
  components: PropTypes.shape({
    Input: PropTypes.elementType,
    Root: PropTypes.elementType,
  }),
  /**
   * The props used for each slot inside the Input.
   * @default {}
   */
  componentsProps: PropTypes.object,
  /**
   * The default value. Use when the component is not controlled.
 */
declare const Typography: OverridableComponent<TypographyTypeMap>;

export type TypographyProps<
  D extends React.ElementType = TypographyTypeMap['defaultComponent'],
  P = {},
> = OverrideProps<TypographyTypeMap<P, D>, D>;

export default Typography;
const StepButton = React.forwardRef(function StepButton(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStepButton' });
  const { children, className, icon, optional, ...other } = props;

  const { disabled } = React.useContext(StepContext);
  const { orientation } = React.useContext(StepperContext);

  const styleProps = { ...props, orientation };

  const classes = useUtilityClasses(styleProps);

  const childProps = {
    icon,
    optional,
  };

  const child = isMuiElement(children, ['StepLabel']) ? (
    React.cloneElement(children, childProps)
  ) : (
    <StepLabel {...childProps}>{children}</StepLabel>
  );

  return (
    <StepButtonRoot
      focusRipple
      disabled={disabled}
      TouchRippleProps={{ className: classes.touchRipple }}
      className={clsx(classes.root, className)}
      ref={ref}
      styleProps={styleProps}
      {...other}
    >
      {child}
    </StepButtonRoot>
  );
});

StepButton.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Can be a `StepLabel` or a node to place inside `StepLabel` as children.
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
   * The icon displayed by the step label.
   */
  icon: PropTypes.node,
  /**
   * The optional node to display.
   */
  optional: PropTypes.node,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.object,
};

export default StepButton;
src/Accordion/Accordion.spec.tsx
src/AppBar/AppBar.spec.tsx
src/Autocomplete/Autocomplete.spec.tsx
src/BottomNavigation/BottomNavigation.spec.tsx
src/Button/Button.spec.tsx
src/CardHeader/CardHeader.spec.tsx
src/Dialog/Dialog.spec.tsx
src/DialogContentText/DialogContentText.spec.tsx
src/FilledInput/FilledInput.spec.tsx
src/Grid/Grid.spec.tsx
src/List/List.spec.tsx
src/ListItem/ListItem.spec.tsx
src/ListItemText/ListItemText.spec.tsx
src/Paper/Paper.spec.tsx
src/Popper/Popper.spec.tsx
src/Select/Select.spec.tsx
src/Slider/Slider.spec.tsx
src/TablePagination/TablePagination.spec.tsx
src/Tabs/Tabs.spec.tsx
src/TextField/TextField.spec.tsx
src/Typography/typography.spec.tsx
src/colors/colors.spec.tsx
src/styles/styled.spec.tsx

test/typescript:
OverridableComponent.spec.tsx
colors.spec.ts
components.spec.tsx
hoc-interop.spec.tsx
moduleAugmentation
styles.spec.tsx
40:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
41:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"

~~~

#### 6. bash

~~~
grep -rn '"componentsProps"' docs/translations/api-docs | grep -v -- '-[a-z][a-z].json' | cut -c1-250; grep -rn "StepLabel" docs/src/pages/guides/migration-v4/*.md docs/src/pages/components/steppers/*.md; git status --short; git log --stat -3 --format=%s -- packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts; ls docs/translations/api-docs/step-label
~~~

**Result 6**

~~~
exit code 0, 1.1s
docs/translations/api-docs/modal/modal.json:10:    "componentsProps": "The props used for each slot inside the Modal.",
docs/translations/api-docs/date-picker/date-picker.json:11:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/clock-picker/clock-picker.json:9:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/date-range-picker/date-range-picker.json:12:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/modal-unstyled/modal-unstyled.json:11:    "componentsProps": "The props used for each slot inside the Modal.",
docs/translations/api-docs/desktop-date-time-picker/desktop-date-time-picker.json:10:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/static-date-time-picker/static-date-time-picker.json:10:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/mobile-date-time-picker/mobile-date-time-picker.json:13:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/mobile-date-range-picker/mobile-date-range-picker.json:12:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/backdrop-unstyled/backdrop-unstyled.json:8:    "componentsProps": "The props used for each slot inside the Backdrop.",
docs/translations/api-docs/static-date-range-picker/static-date-range-picker.json:9:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/backdrop/backdrop.json:7:    "componentsProps": "The props used for each slot inside the Backdrop.",
docs/translations/api-docs/slider/slider.json:10:    "componentsProps": "The props used for each slot inside the Slider.",
docs/translations/api-docs/desktop-date-picker/desktop-date-picker.json:8:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/list-item/list-item.json:11:    "componentsProps": "The props used for each slot inside the Input.",
docs/translations/api-docs/input-base/input-base.json:9:    "componentsProps": "The props used for each slot inside the Input.",
docs/translations/api-docs/badge/badge.json:10:    "componentsProps": "The props used for each slot inside the Badge.",
docs/translations/api-docs/mobile-date-picker/mobile-date-picker.json:11:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/static-date-picker/static-date-picker.json:8:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/badge-unstyled/badge-unstyled.json:10:    "componentsProps": "The props used for each slot inside the Badge.",
docs/translations/api-docs/date-time-picker/date-time-picker.json:13:    "componentsProps": "The props used for each slot inside.",
docs/translations/api-docs/slider-unstyled/slider-unstyled.json:10:    "componentsProps": "The props used for each slot inside the Slider.",
docs/translations/api-docs/desktop-date-range-picker/desktop-date-range-picker.json:9:    "componentsProps": "The props used for each slot inside.",
docs/src/pages/guides/migration-v4/migration-v4-de.md:972:  - <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-de.md:978:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-de.md:989:  - <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-de.md:994:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-es.md:970:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-es.md:976:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-es.md:987:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-es.md:992:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-fr.md:970:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-fr.md:976:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-fr.md:987:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-fr.md:992:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ja.md:970:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ja.md:976:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ja.md:987:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ja.md:992:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-pt.md:967:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-pt.md:973:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-pt.md:984:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-pt.md:989:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ru.md:970:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ru.md:976:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ru.md:987:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-ru.md:992:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-zh.md:967:  -    <StepLabel>你好世界</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-zh.md:973:  +      <StepLabel>你好世界</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-zh.md:984:  -    <StepLabel>你好世界</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4-zh.md:989:  +    <StepLabel>你好世界</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4.md:1435:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4.md:1441:  +      <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4.md:1452:  -    <StepLabel>Hello world</StepLabel>
docs/src/pages/guides/migration-v4/migration-v4.md:1457:  +    <StepLabel>Hello world</StepLabel>
docs/src/pages/components/steppers/steppers-de.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-es.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-fr.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-ja.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-pt.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-ru.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers-zh.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
docs/src/pages/components/steppers/steppers.md:3:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
 M package.json
 M yarn.lock
?? custom-reporter.js
[core] Ensure component class keys aren't missing (#25754)

 .../src/FormControlLabel/FormControlLabel.d.ts         | 18 ++----------------
 1 file changed, 2 insertions(+), 16 deletions(-)
[TextField] Allow to customize Typography in FormControlLabel (#25883)

 .../src/FormControlLabel/FormControlLabel.d.ts          | 17 +++++++++++++++++
 1 file changed, 17 insertions(+)
[TextField] Migrate FormControlLabel to emotion (#25007)

 packages/material-ui/src/FormControlLabel/FormControlLabel.d.ts | 7 ++++++-
 1 file changed, 6 insertions(+), 1 deletion(-)
step-label-de.json
step-label-es.json
step-label-fr.json
step-label-ja.json
step-label-pt.json
step-label-ru.json
step-label-zh.json
step-label.json

~~~

**Assistant**

~~~
The tests come first: the issue's example in `componentsProps.label` form, the cases around it, and a type spec.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.test.js",
 "old": "  describe('prop: StepIconComponent', () => {",
 "new": "  describe('componentsProps: label', () => {\n    it('spreads the props on the label element', () => {\n      const { getByText, container } = render(\n        <StepLabel componentsProps={{ label: { 'aria-current': 'step', 'data-testid': 'label' } }}>\n          Label\n        </StepLabel>,\n      );\n\n      const label = getByText('Label');\n      expect(label).to.have.class(classes.label);\n      expect(label).to.have.attribute('aria-current', 'step');\n      expect(label).to.have.attribute('data-testid', 'label');\n      expect(container.querySelectorAll('[aria-current]')).to.have.lengthOf(1);\n      expect(container.firstChild).not.to.have.attribute('componentsprops');\n    });\n\n    it('merges the className with the classes of the label', () => {\n      const { getByText } = render(\n        <Step active>\n          <StepLabel\n            classes={{ label: 'from-classes' }}\n            componentsProps={{ label: { className: 'custom' } }}\n          >\n            Label\n          </StepLabel>\n        </Step>,\n      );\n\n      const label = getByText('Label');\n      expect(label).to.have.class('custom');\n      expect(label).to.have.class('from-classes');\n      expect(label).to.have.class(classes.label);\n      expect(label).to.have.class(classes.active);\n    });\n\n    it('can override the default Typography props', () => {\n      const { getByText } = render(\n        <StepLabel componentsProps={{ label: { variant: 'h6' } }}>Label</StepLabel>,\n      );\n\n      expect(getByText('Label')).to.have.class(typographyClasses.h6);\n      expect(getByText('Label')).not.to.have.class(typographyClasses.body2);\n      expect(getByText('Label')).to.have.tagName('span');\n    });\n\n    it('is applied when the label is inside a StepButton', () => {\n      const { getByText } = render(\n        <Step>\n          <StepButton>\n            <StepLabel componentsProps={{ label: { 'aria-current': 'step' } }}>Label</StepLabel>\n          </StepButton>\n        </Step>,\n      );\n\n      expect(getByText('Label')).to.have.attribute('aria-current', 'step');\n    });\n\n    it('does not render the label without children', () => {\n      const { container } = render(\n        <StepLabel componentsProps={{ label: { 'aria-current': 'step' } }} />,\n      );\n\n      expect(container.querySelector(`.${classes.label}`)).to.equal(null);\n    });\n\n    it('renders the default label when the slot props are empty', () => {\n      const { getByText } = render(<StepLabel componentsProps={{}}>Label</StepLabel>);\n\n      expect(getByText('Label')).to.have.class(classes.label);\n      expect(getByText('Label')).to.have.class(typographyClasses.body2);\n    });\n  });\n\n  describe('prop: StepIconComponent', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.test.js",
 "old": "import Step from '@material-ui/core/Step';\n",
 "new": "import Step from '@material-ui/core/Step';\nimport StepButton from '@material-ui/core/StepButton';\n"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.spec.tsx",
 "content": "import * as React from 'react';\nimport StepLabel from '@material-ui/core/StepLabel';\n\n<StepLabel componentsProps={{ label: { 'aria-current': 'step' } }}>Label</StepLabel>;\n<StepLabel componentsProps={{ label: { className: 'custom', variant: 'h6' } }}>Label</StepLabel>;\n<StepLabel componentsProps={{}}>Label</StepLabel>;\n// @ts-expect-error unknown variant\n<StepLabel componentsProps={{ label: { variant: 'unknown' } }}>Label</StepLabel>;\n// @ts-expect-error unknown slot\n<StepLabel componentsProps={{ unknown: {} }}>Label</StepLabel>;\n"
}
~~~

**Result 9**

~~~
Created packages/material-ui/src/StepLabel/StepLabel.spec.tsx. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/material-ui/src/StepLabel/StepLabel.test.js 2>&1 | tail -90",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 124 (went idle without ending and was stopped), 80.6s
Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ......,,,..!!!!!.............

  21 passing (445ms)
  3 pending
  5 failing

  1) <StepLabel />
       componentsProps: label
         spreads the props on the label element:
     AssertionError: expected span.MuiTypography-root.MuiTypography-body2.MuiStepLabel-label.emotion-client-render-1u6ozv-MuiTypography-root-MuiStepLabel-label to have an attribute 'aria-current'
      at Context.<anonymous> (packages/material-ui/src/StepLabel/StepLabel.test.js:59:29)
      at processImmediate (node:internal/timers:466:21)

  2) <StepLabel />
       componentsProps: label
         spreads the props on the label element:
     Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/material-ui/src/StepLabel/StepLabel.test.js

console.error message #1:
  Warning: React does not recognize the `componentsProps` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `componentsprops` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    at span
    at /testbed/node_modules/@emotion/react/dist/emotion-element-deca0de5.cjs.dev.js:35:23
    at StepLabel (/testbed/packages/material-ui/src/StepLabel/StepLabel.js:120:44)
    at Wrapper (/testbed/test/utils/createClientRender.tsx:190:5)

Stack:
    at printWarning (/testbed/node_modules/react-dom/cjs/react-dom.development.js:67:30)
    at error (/testbed/node_modules/react-dom/cjs/react-dom.development.js:43:5)
    at validateProperty$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3513:7)
    at warnUnknownProperties (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3559:21)
    at validateProperties$2 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3583:3)
    at validatePropertiesInDevelopment (/testbed/node_modules/react-dom/cjs/react-dom.development.js:8765:5)
    at setInitialProperties (/testbed/node_modules/react-dom/cjs/react-dom.development.js:9041:5)
    at finalizeInitialChildren (/testbed/node_modules/react-dom/cjs/react-dom.development.js:10201:3)
    at completeWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19470:17)
    at completeUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22815:16)
    at performUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22787:5)
    at workLoopSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22707:5)
    at renderRootSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22670:7)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22293:18)
    at scheduleUpdateOnFiber (/testbed/node_modules/react-dom/cjs/react-dom.development.js:21881:7)
    at updateContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25482:3)
    at /testbed/node_modules/react-dom/cjs/react-dom.development.js:26021:7
    at unbatchedUpdates (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22431:12)
    at legacyRenderSubtreeIntoContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26020:5)
    at Object.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26103:10)
    at /testbed/node_modules/@testing-library/react/dist/pure.js:101:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:97:26)
    at callback (/testbed/test/utils/createClientRender.tsx:272:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:271:38)
    at render (/testbed/test/utils/createClientRender.tsx:397:12)
    at Context.<anonymous> (/testbed/packages/material-ui/src/StepLabel/StepLabel.test.js:51:40)
    at processImmediate (node:internal/timers:466:21)


  3) <StepLabel />
       componentsProps: label
         merges the className with the classes of the label:
     AssertionError: expected span.MuiTypography-root.MuiTypography-body2.from-classes.MuiStepLabel-label.Mui-active.emotion-client-render-1u6ozv-MuiTypography-root-MuiStepLabel-label to have class 'custom'
      at Context.<anonymous> (packages/material-ui/src/StepLabel/StepLabel.test.js:78:34)
      at processImmediate (node:internal/timers:466:21)

  4) <StepLabel />
       componentsProps: label
         can override the default Typography props:
     AssertionError: expected span.MuiTypography-root.MuiTypography-body2.MuiStepLabel-label.emotion-client-render-1u6ozv-MuiTypography-root-MuiStepLabel-label to have class 'MuiTypography-h6'
      at Context.<anonymous> (packages/material-ui/src/StepLabel/StepLabel.test.js:89:47)
      at processImmediate (node:internal/timers:466:21)

  5) <StepLabel />
       componentsProps: label
         is applied when the label is inside a StepButton:
     AssertionError: expected span.MuiTypography-root.MuiTypography-body2.MuiStepLabel-label.Mui-active.emotion-client-render-1u6ozv-MuiTypography-root-MuiStepLabel-label to have an attribute 'aria-current'
      at Context.<anonymous> (packages/material-ui/src/StepLabel/StepLabel.test.js:103:42)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
They fail for the right reason: the prop isn't recognised and leaks to the root. Next is the implementation, with types, propTypes and API docs.
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.js",
 "old": "            className={classes.label}\n            styleProps={styleProps}\n          >",
 "new": "            {...componentsProps.label}\n            className={clsx(classes.label, componentsProps.label?.className)}\n            styleProps={styleProps}\n          >"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.js",
 "old": "    className,\n    error = false,",
 "new": "    className,\n    componentsProps = {},\n    error = false,"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.js",
 "old": "  className: PropTypes.string,\n",
 "new": "  className: PropTypes.string,\n  /**\n   * The props used for each slot inside.\n   * @default {}\n   */\n  componentsProps: PropTypes.object,\n"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.d.ts",
 "old": "  classes?: Partial<StepLabelClasses>;\n",
 "new": "  classes?: Partial<StepLabelClasses>;\n  /**\n   * The props used for each slot inside.\n   * @default {}\n   */\n  componentsProps?: {\n    /**\n     * Props applied to the Typography element that wraps the label.\n     * @default {}\n     */\n    label?: TypographyProps;\n  };\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.d.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/StepLabel/StepLabel.d.ts",
 "old": "import { Theme } from '../styles';\n",
 "new": "import { Theme } from '../styles';\nimport { TypographyProps } from '../Typography';\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/StepLabel/StepLabel.d.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "docs/pages/api-docs/step-label.json",
 "old": "    \"classes\": { \"type\": { \"name\": \"object\" } },\n",
 "new": "    \"classes\": { \"type\": { \"name\": \"object\" } },\n    \"componentsProps\": { \"type\": { \"name\": \"object\" }, \"default\": \"{}\" },\n"
}
~~~

**Result 16**

~~~
Edited docs/pages/api-docs/step-label.json (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/translations/api-docs/step-label/step-label.json",
 "old": "    \"error\": \"If <code>true</code>, the step",
 "new": "    \"componentsProps\": \"The props used for each slot inside.\",\n    \"error\": \"If <code>true</code>, the step"
}
~~~

**Result 17**

~~~
Edited docs/translations/api-docs/step-label/step-label.json (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "NODE_ENV=test npx mocha --exit 'packages/material-ui/src/Step*/*.test.js' 2>&1 | tail -30; F=\"packages/material-ui/src/StepLabel/*\"; npx eslint --ext .js,.ts,.tsx packages/material-ui/src/StepLabel; npx prettier --check $F docs/pages/api-docs/step-label.json docs/translations/api-docs/step-label/step-label.json; git diff --stat",
 "timeout_s": 400
}
~~~

#### 19. bash

~~~
{
 "command": "cd packages/material-ui && time npx tsc -p tsconfig.json --noEmit 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 12.2s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  .......,,,...............,,.......,,............,,......
  ......,,,......,,,............................,,,.......
  ...

  97 passing (951ms)
  18 pending

Checking formatting...
All matched files use Prettier code style!
 docs/pages/api-docs/step-label.json                |     1 +
 .../api-docs/step-label/step-label.json            |     1 +
 package.json                                       |     9 +-
 packages/material-ui/src/StepLabel/StepLabel.d.ts  |    12 +
 packages/material-ui/src/StepLabel/StepLabel.js    |     9 +-
 .../material-ui/src/StepLabel/StepLabel.test.js    |    74 +
 yarn.lock                                          | 31187 ++++++++++---------
 7 files changed, 16451 insertions(+), 14842 deletions(-)

~~~

**Result 19**

~~~
exit code 0, 16.4s
../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.

real	0m16.249s
user	0m22.091s
sys	0m1.062s

~~~

**Assistant**

~~~
You can now pass props to the label's own `span` in `StepLabel` with `componentsProps.label`, so the extra inner element isn't needed:

```jsx
<StepLabel componentsProps={{ label: { 'aria-current': 'step' } }}>Label</StepLabel>
```

I followed the issue's title and the way other components here do it (`Slider`, `Badge`, `InputBase`). The `TypographyProps` prop suggested in the issue's body is **not** added, so that exact example won't work as written.

**How it behaves**
- **Overrides:** the props go onto the `Typography` around the label and can replace its defaults, such as `variant`.
- **Class names:** a `className` you pass is added to the label's existing classes, so the active, completed and error styles still apply.
- **Unchanged cases:** without the prop, or with no label text, `StepLabel` renders as before.

**What changed:** `StepLabel.js` (including its propTypes), `StepLabel.d.ts`, and the English API docs. I edited the propTypes and docs by hand instead of running `yarn proptypes` and `yarn docs:api`.

**Checks**
- All the Step component tests pass, including new ones for the ARIA attribute, class merging, overrides, use inside `StepButton`, and empty cases.
- ESLint and Prettier are clean.
- Type-checking `packages/material-ui` reports no errors in its own code, including a new type spec for this prop. It does report 10 errors in third-party type packages under `node_modules` (such as `@types/react-dom` and `@types/sinon`), in files I didn't touch.

`package.json` and `yarn.lock` already had uncommitted changes when I started, and I left them alone.
~~~

Session completed.
