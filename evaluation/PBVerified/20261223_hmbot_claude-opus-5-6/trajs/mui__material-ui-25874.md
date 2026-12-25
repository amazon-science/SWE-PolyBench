# mui__material-ui-25874

Local evaluation result: resolved.

Submitted patch SHA-256: `8141ec592691358b36745709907798b2639db7c0a2fa2935effd9a7a6596c11a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rniE "pending" --include=* packages docs/src docs/pages docs/translations test framer scripts -l --exclude-dir=node_modules --exclude-dir=build | head -80; ls packages/material-ui-lab/src/LoadingButton; cat packages/material-ui-lab/src/LoadingButton/*
~~~

**Result 1**

~~~
exit code 0, 0.7s
a4d8c4ffad [Container] Fix maxWidth="false" resulting in incorrect css (#25869)
dec603b271 [styled-engine] Skip variants resolver for non root slots by default (#25865)
de07013633 [core] Update slot components to use overridesResolver part 1 (#25853)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-icons/src/PendingActionsSharp.js
packages/material-ui-icons/src/PendingSharp.js
packages/material-ui-icons/src/PendingActionsRounded.js
packages/material-ui-icons/src/PendingRounded.js
packages/material-ui-icons/src/PendingOutlined.js
packages/material-ui-icons/src/PendingActionsOutlined.js
packages/material-ui-icons/src/index.js
packages/material-ui-icons/src/PendingActionsTwoTone.js
packages/material-ui-icons/src/Pending.js
packages/material-ui-icons/src/PendingActions.js
packages/material-ui-icons/src/PendingTwoTone.js
packages/material-ui-utils/src/debounce.test.js
packages/material-ui-styles/src/makeStyles/makeStyles.test.js
packages/material-ui-styles/src/withStyles/withStyles.test.js
packages/material-ui-styled-engine-sc/README.md
packages/material-ui-unstyled/src/SliderUnstyled/SliderUnstyled.d.ts
packages/material-ui-lab/src/LoadingButton/LoadingButton.d.ts
packages/material-ui-lab/src/LoadingButton/LoadingButton.js
packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js
packages/material-ui/src/TextareaAutosize/TextareaAutosize.js
packages/material-ui/src/Autocomplete/Autocomplete.test.js
packages/material-ui/src/TableCell/TableCell.d.ts
packages/material-ui/src/styles/colorManipulator.js
packages/material-ui/src/TextField/TextField.js
packages/material-ui/src/TextField/TextField.d.ts
docs/src/modules/branding/ComparisonTable.tsx
docs/src/modules/branding/icons/Pending.js
docs/src/pages/discover-more/roadmap/roadmap.md
docs/src/pages/versions/versions-de.md
docs/src/pages/versions/versions-ja.md
docs/src/pages/versions/versions-ru.md
docs/src/pages/versions/versions.md
docs/src/pages/versions/versions-es.md
docs/src/pages/versions/versions-fr.md
docs/src/pages/premium-themes/onepirate/modules/form/RFTextField.js
docs/src/pages/premium-themes/onepirate/modules/components/TextField.js
docs/src/pages/guides/interoperability/interoperability-es.md
docs/src/pages/guides/interoperability/interoperability.md
docs/src/pages/guides/interoperability/interoperability-ja.md
docs/src/pages/guides/interoperability/interoperability-ru.md
docs/src/pages/guides/interoperability/interoperability-fr.md
docs/src/pages/guides/interoperability/interoperability-de.md
docs/src/pages/guides/migration-v4/migration-v4.md
docs/src/pages/guides/migration-v4/migration-v4-fr.md
docs/src/pages/guides/migration-v4/migration-v4-es.md
docs/src/pages/guides/migration-v4/migration-v4-de.md
docs/src/pages/guides/migration-v4/migration-v4-ja.md
docs/src/pages/components/tooltips/tooltips-fr.md
docs/src/pages/components/tooltips/tooltips-ja.md
docs/src/pages/components/tooltips/tooltips-de.md
docs/src/pages/components/tooltips/tooltips-es.md
docs/src/pages/components/tooltips/tooltips.md
docs/src/pages/components/drawers/drawers.md
docs/src/pages/components/drawers/drawers-fr.md
docs/src/pages/components/material-icons/synonyms.js
docs/src/pages/components/buttons/LoadingButtons.js
docs/src/pages/components/buttons/buttons-de.md
docs/src/pages/components/buttons/buttons-fr.md
docs/src/pages/components/buttons/LoadingButtons.tsx
docs/src/pages/components/buttons/LoadingButtonsTransition.js
docs/src/pages/components/buttons/buttons-ru.md
docs/src/pages/components/buttons/buttons-es.md
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx
docs/src/pages/components/buttons/buttons.md
docs/src/pages/components/buttons/buttons-ja.md
docs/src/pages/components/autocomplete/GitHubLabel.js
docs/src/pages/components/autocomplete/autocomplete-ja.md
docs/src/pages/components/autocomplete/autocomplete-fr.md
docs/src/pages/components/autocomplete/GitHubLabel.tsx
docs/src/pages/components/autocomplete/autocomplete.md
docs/src/pages/components/autocomplete/autocomplete-de.md
docs/src/pages/components/autocomplete/autocomplete-es.md
docs/src/pages/components/autocomplete/autocomplete-ru.md
docs/src/pages/components/selects/selects-es.md
docs/src/pages/components/selects/selects-de.md
docs/src/pages/components/selects/selects-pt.md
docs/src/pages/components/selects/selects.md
docs/src/pages/components/selects/selects-ru.md
docs/src/pages/components/selects/selects-zh.md
docs/src/pages/components/selects/selects-fr.md
LoadingButton.d.ts
LoadingButton.js
LoadingButton.test.js
index.d.ts
index.js
import { ExtendButton, ExtendButtonTypeMap } from '@material-ui/core/Button';
import { OverrideProps } from '@material-ui/core/OverridableComponent';

export type LoadingButtonTypeMap<
  P = {},
  D extends React.ElementType = 'button'
> = ExtendButtonTypeMap<{
  props: P & {
    /**
     * Override or extend the styles applied to the component.
     */
    classes?: {
      /** Styles applied to the root element. */
      root?: string;
      /** Styles applied to the root element if `pending={true}`. */
      pending?: string;
      /** Styles applied to the pendingIndicator element. */
      pendingIndicator?: string;
      /** Styles applied to the pendingIndicator element if `pendingPosition="center"`. */
      pendingIndicatorCenter?: string;
      /** Styles applied to the pendingIndicator element if `pendingPosition="start"`. */
      pendingIndicatorStart?: string;
      /** Styles applied to the pendingIndicator element if `pendingPosition="end"`. */
      pendingIndicatorEnd?: string;
      /** Styles applied to the endIcon element if `pending={true}` and `pendingPosition="end"`. */
      endIconPendingEnd?: string;
      /** Styles applied to the startIcon element if `pending={true}` and `pendingPosition="start"`. */
      startIconPendingStart?: string;
      /** Styles applied to the label element if `pending={true}` and `pendingPosition="center"`. */
      labelPendingCenter?: string;
    };
    /**
     * If `true`, the pending indicator is shown.
     * @default false
     */
    pending?: boolean;
    /**
     * Element placed before the children if the button is in pending state.
     * @default <CircularProgress color="inherit" size={16} />
     */
    pendingIndicator?: React.ReactNode;
    /**
     * The pending indicator can be positioned on the start, end, or the center of the button.
     * @default 'center'
     */
    pendingPosition?: 'start' | 'end' | 'center';
  };
  defaultComponent: D;
}>;

/**
 *
 * Demos:
 *
 * - [Buttons](https://material-ui.com/components/buttons/)
 *
 * API:
 *
 * - [LoadingButton API](https://material-ui.com/api/loading-button/)
 * - inherits [Button API](https://material-ui.com/api/button/)
 */
declare const LoadingButton: ExtendButton<LoadingButtonTypeMap>;

export type LoadingButtonProps<
  D extends React.ElementType = LoadingButtonTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<LoadingButtonTypeMap<P, D>, D>;

export type LoadingButtonClassKey = keyof NonNullable<LoadingButtonTypeMap['props']['classes']>;

export default LoadingButton;
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { chainPropTypes } from '@material-ui/utils';
import { capitalize } from '@material-ui/core/utils';
import { withStyles } from '@material-ui/core/styles';
import Button from '@material-ui/core/Button';
import CircularProgress from '@material-ui/core/CircularProgress';

export const styles = () => ({
  /* Styles applied to the root element. */
  root: {},
  /* Styles applied to the root element if `pending={true}`. */
  pending: {},
  /* Styles applied to the pendingIndicator element. */
  pendingIndicator: {
    position: 'absolute',
    visibility: 'visible',
    display: 'flex',
  },
  /* Styles applied to the pendingIndicator element if `pendingPosition="center"`. */
  pendingIndicatorCenter: {
    left: '50%',
    transform: 'translate(-50%)',
  },
  /* Styles applied to the pendingIndicator element if `pendingPosition="start"`. */
  pendingIndicatorStart: {
    left: 14,
  },
  /* Styles applied to the pendingIndicator element if `pendingPosition="end"`. */
  pendingIndicatorEnd: {
    right: 14,
  },
  /* Styles applied to the endIcon element if `pending={true}` and `pendingPosition="end"`. */
  endIconPendingEnd: {
    visibility: 'hidden',
  },
  /* Styles applied to the startIcon element if `pending={true}` and `pendingPosition="start"`. */
  startIconPendingStart: {
    visibility: 'hidden',
  },
  /* Styles applied to the label element if `pending={true}` and `pendingPosition="center"`. */
  labelPendingCenter: {
    visibility: 'hidden',
  },
});

const PendingIndicator = <CircularProgress color="inherit" size={16} />;

const LoadingButton = React.forwardRef(function LoadingButton(props, ref) {
  const {
    children,
    classes,
    className,
    disabled = false,
    pending = false,
    pendingIndicator = PendingIndicator,
    pendingPosition = 'center',
    ...other
  } = props;

  return (
    <Button
      className={clsx(
        classes.root,
        {
          [classes.pending]: pending,
        },
        className,
      )}
      disabled={disabled || pending}
      ref={ref}
      classes={{
        startIcon: classes[`startIcon${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],
        endIcon: classes[`endIcon${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],
        label: classes[`label${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],
      }}
      {...other}
    >
      {pending && (
        <div
          className={clsx(
            classes.pendingIndicator,
            classes[`pendingIndicator${capitalize(pendingPosition)}`],
          )}
        >
          {pendingIndicator}
        </div>
      )}

      {children}
    </Button>
  );
});

LoadingButton.propTypes /* remove-proptypes */ = {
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
   * If `true`, the component is disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the pending indicator is shown.
   * @default false
   */
  pending: PropTypes.bool,
  /**
   * Element placed before the children if the button is in pending state.
   * @default <CircularProgress color="inherit" size={16} />
   */
  pendingIndicator: PropTypes.node,
  /**
   * The pending indicator can be positioned on the start, end, or the center of the button.
   * @default 'center'
   */
  pendingPosition: chainPropTypes(PropTypes.oneOf(['start', 'end', 'center']), (props) => {
    if (props.pendingPosition === 'start' && !props.startIcon) {
      return new Error(
        `Material-UI: The pendingPosition="start" should be used in combination with startIcon.`,
      );
    }
    if (props.pendingPosition === 'end' && !props.endIcon) {
      return new Error(
        `Material-UI: The pendingPosition="end" should be used in combination with endIcon.`,
      );
    }
    return null;
  }),
};

export default withStyles(styles, { name: 'MuiLoadingButton' })(LoadingButton);
import * as React from 'react';
import {
  createClientRender,
  getClasses,
  createMount,
  describeConformance,
  screen,
} from 'test/utils';
import { expect } from 'chai';
import Button from '@material-ui/core/Button';
import LoadingButton from './LoadingButton';

describe('<LoadingButton />', () => {
  const mount = createMount();
  const render = createClientRender();
  let classes;

  before(() => {
    classes = getClasses(<LoadingButton>Hello World</LoadingButton>);
  });

  describeConformance(<LoadingButton>Conformance?</LoadingButton>, () => ({
    classes,
    inheritComponent: Button,
    mount,
    refInstanceof: window.HTMLButtonElement,
    skip: ['componentProp'],
  }));

  it('is in tab-order by default', () => {
    render(<LoadingButton />);

    expect(screen.getByRole('button')).to.have.property('tabIndex', 0);
  });

  describe('prop: pending', () => {
    it('disables the button', () => {
      render(<LoadingButton pending />);

      const button = screen.getByRole('button');
      expect(button).to.have.property('tabIndex', -1);
      expect(button).to.have.property('disabled', true);
    });

    it('cannot be enabled while `pending`', () => {
      render(<LoadingButton disabled={false} pending />);

      expect(screen.getByRole('button')).to.have.property('disabled', true);
    });
  });

  describe('prop: pendingIndicator', () => {
    it('is not rendered by default', () => {
      render(<LoadingButton pendingIndicator="pending">Test</LoadingButton>);

      expect(screen.getByRole('button')).to.have.text('Test');
    });

    it('is rendered before the children when `pending`', () => {
      render(
        <LoadingButton pendingIndicator="pending..." pending>
          Test
        </LoadingButton>,
      );

      expect(screen.getByRole('button')).to.have.text('pending...Test');
    });
  });
});
export { default } from './LoadingButton';
export * from './LoadingButton';
export { default } from './LoadingButton';

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "LoadingButton" --include=* packages docs test scripts CHANGELOG.md --exclude-dir=node_modules --exclude-dir=build --exclude-dir=.next | grep -v "^packages/material-ui-lab/src/LoadingButton/" | cut -c1-220 | head -80; grep -n '"' package.json | sed -n 1,75p
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/themeAugmentation/props.d.ts:10:import { LoadingButtonProps } from '../LoadingButton';
packages/material-ui-lab/src/themeAugmentation/props.d.ts:43:  MuiLoadingButton: LoadingButtonProps;
packages/material-ui-lab/src/themeAugmentation/overrides.d.ts:10:import { LoadingButtonClassKey } from '../LoadingButton';
packages/material-ui-lab/src/themeAugmentation/overrides.d.ts:51:  MuiLoadingButton: LoadingButtonClassKey;
packages/material-ui-lab/src/themeAugmentation/components.d.ts:113:  MuiLoadingButton?: {
packages/material-ui-lab/src/themeAugmentation/components.d.ts:114:    defaultProps?: ComponentsProps['MuiLoadingButton'];
packages/material-ui-lab/src/themeAugmentation/components.d.ts:115:    styleOverrides?: ComponentsOverrides['MuiLoadingButton'];
packages/material-ui-lab/src/index.d.ts:46:export { default as LoadingButton } from './LoadingButton';
packages/material-ui-lab/src/index.d.ts:47:export * from './LoadingButton';
packages/material-ui-lab/src/index.js:44:export { default as LoadingButton } from './LoadingButton';
packages/material-ui-lab/src/index.js:45:export * from './LoadingButton';
docs/src/pages/components/buttons/LoadingButtons.js:3:import LoadingButton from '@material-ui/lab/LoadingButton';
docs/src/pages/components/buttons/LoadingButtons.js:6:export default function LoadingButtons() {
docs/src/pages/components/buttons/LoadingButtons.js:13:      <LoadingButton pending variant="outlined">
docs/src/pages/components/buttons/LoadingButtons.js:15:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtons.js:16:      <LoadingButton pending pendingIndicator="Loading..." variant="outlined">
docs/src/pages/components/buttons/LoadingButtons.js:18:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtons.js:19:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtons.js:26:      </LoadingButton>
docs/src/pages/components/buttons/buttons-de.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-de.md:102:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/src/pages/components/buttons/buttons-fr.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-fr.md:102:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/src/pages/components/buttons/LoadingButtons.tsx:3:import LoadingButton from '@material-ui/lab/LoadingButton';
docs/src/pages/components/buttons/LoadingButtons.tsx:6:export default function LoadingButtons() {
docs/src/pages/components/buttons/LoadingButtons.tsx:13:      <LoadingButton pending variant="outlined">
docs/src/pages/components/buttons/LoadingButtons.tsx:15:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtons.tsx:16:      <LoadingButton pending pendingIndicator="Loading..." variant="outlined">
docs/src/pages/components/buttons/LoadingButtons.tsx:18:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtons.tsx:19:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtons.tsx:26:      </LoadingButton>
docs/src/pages/components/buttons/buttons-pt.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/LoadingButtonsTransition.js:2:import LoadingButton from '@material-ui/lab/LoadingButton';
docs/src/pages/components/buttons/LoadingButtonsTransition.js:9:export default function LoadingButtonsTransition() {
docs/src/pages/components/buttons/LoadingButtonsTransition.js:37:      <LoadingButton onClick={handleClick} pending={pending} variant="outlined">
docs/src/pages/components/buttons/LoadingButtonsTransition.js:39:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.js:40:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.js:47:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.js:48:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.js:56:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.js:57:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.js:66:      </LoadingButton>
docs/src/pages/components/buttons/buttons-ru.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-es.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-es.md:102:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:2:import LoadingButton from '@material-ui/lab/LoadingButton';
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:9:export default function LoadingButtonsTransition() {
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:37:      <LoadingButton onClick={handleClick} pending={pending} variant="outlined">
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:39:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:40:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:47:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:48:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:56:      </LoadingButton>
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:57:      <LoadingButton
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx:66:      </LoadingButton>
docs/src/pages/components/buttons/buttons.md:3:components: Button, IconButton, ButtonBase, LoadingButton
docs/src/pages/components/buttons/buttons.md:111:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons.md:115:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/src/pages/components/buttons/buttons-ja.md:98:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-ja.md:102:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/src/pages/components/buttons/buttons-zh.md:3:components: Button, IconButton, ButtonBase, LoadingButton
docs/src/pages/components/buttons/buttons-zh.md:104:{{"demo": "pages/components/buttons/LoadingButtons.js"}}
docs/src/pages/components/buttons/buttons-zh.md:108:{{"demo": "pages/components/buttons/LoadingButtonsTransition.js"}}
docs/pages/api-docs/loading-button.json:19:  "name": "LoadingButton",
docs/pages/api-docs/loading-button.json:33:    "name": "MuiLoadingButton"
docs/pages/api-docs/loading-button.json:37:  "filename": "/packages/material-ui-lab/src/LoadingButton/LoadingButton.js",
docs/pages/blog/2020-q2-update.md:29:- 🔄 `LoadingButton` – [a new component in the lab](https://next.material-ui.com/components/buttons/#loading-buttons). This work is influenced by the [concurrent UI patterns](http
docs/pages/blog/2020.md:46:  - [LoadingButton](https://next.material-ui.com/components/buttons/#loading-buttons)
CHANGELOG.md:2373:- [docs] Document LoadingButton behavior (#22878) @eps1lon
CHANGELOG.md:3674:- 🔄 Introduce a new `LoadingButton` component in the lab (#21389) @mnajdova.
CHANGELOG.md:3807:- [LoadingButton] Introduce new component (#21389) @mnajdova
2:  "version": "5.0.0-alpha.31",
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
73:    "@babel/plugin-transform-object-assign": "^7.10.1",
74:    "@babel/plugin-transform-react-constant-elements": "^7.10.1",
75:    "@babel/plugin-transform-runtime": "^7.10.1",
76:    "@babel/preset-env": "^7.10.2",
77:    "@babel/preset-react": "^7.10.1",

~~~

#### 3. bash

~~~
cd /testbed; cat docs/pages/api-docs/loading-button.json; ls docs/translations/api-docs/loading-button; cat docs/translations/api-docs/loading-button/*; cat docs/src/pages/components/buttons/LoadingButtons.tsx docs/src/pages/components/buttons/LoadingButtonsTransition.tsx; diff docs/src/pages/components/buttons/LoadingButtonsTransition.{js,tsx}; diff docs/src/pages/components/buttons/LoadingButtons.{js,tsx}; grep -n -i pending docs/src/pages/components/buttons/*.md
~~~

**Result 3**

~~~
exit code 0, 0.2s
{
  "props": {
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "disabled": { "type": { "name": "bool" } },
    "pending": { "type": { "name": "bool" } },
    "pendingIndicator": {
      "type": { "name": "node" },
      "default": "<CircularProgress color=\"inherit\" size={16} />"
    },
    "pendingPosition": {
      "type": {
        "name": "custom",
        "description": "'start'<br>&#124;&nbsp;'end'<br>&#124;&nbsp;'center'"
      },
      "default": "'center'"
    }
  },
  "name": "LoadingButton",
  "styles": {
    "classes": [
      "root",
      "pending",
      "pendingIndicator",
      "pendingIndicatorCenter",
      "pendingIndicatorStart",
      "pendingIndicatorEnd",
      "endIconPendingEnd",
      "startIconPendingStart",
      "labelPendingCenter"
    ],
    "globalClasses": {},
    "name": "MuiLoadingButton"
  },
  "spread": true,
  "forwardsRefTo": "HTMLButtonElement",
  "filename": "/packages/material-ui-lab/src/LoadingButton/LoadingButton.js",
  "inheritance": { "component": "Button", "pathname": "/api/button/" },
  "demos": "<ul><li><a href=\"/components/buttons/\">Buttons</a></li></ul>",
  "styledComponent": false,
  "cssComponent": false
}
loading-button-de.json
loading-button-es.json
loading-button-fr.json
loading-button-ja.json
loading-button-pt.json
loading-button-ru.json
loading-button-zh.json
loading-button.json
{
  "componentDescription": "",
  "propDescriptions": {
    "children": "The content of the component.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "disabled": "If <code>true</code>, the accordion is displayed in a disabled state.",
    "pending": "If <code>true</code>, the pending indicator is shown.",
    "pendingIndicator": "Element placed before the children if the button is in pending state.",
    "pendingPosition": "The pending indicator can be positioned on the start, end, or the center of the button."
  },
  "classDescriptions": {
    "root": {
      "description": "Styles applied to the root element."
    },
    "pending": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>pending={true}</code>"
    },
    "pendingIndicator": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the pendingIndicator element"
    },
    "pendingIndicatorCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"center\"</code>"
    },
    "pendingIndicatorStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"start\"</code>"
    },
    "pendingIndicatorEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"end\"</code>"
    },
    "endIconPendingEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the endIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"end\"</code>"
    },
    "startIconPendingStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the startIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"start\"</code>"
    },
    "labelPendingCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the label element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"center\"</code>"
    }
  }
}
{
  "componentDescription": "",
  "propDescriptions": {
    "children": "The content of the component.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "disabled": "If <code>true</code>, the accordion is displayed in a disabled state.",
    "pending": "If <code>true</code>, the pending indicator is shown.",
    "pendingIndicator": "Element placed before the children if the button is in pending state.",
    "pendingPosition": "The pending indicator can be positioned on the start, end, or the center of the button."
  },
  "classDescriptions": {
    "root": {
      "description": "Styles applied to the root element."
    },
    "pending": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>pending={true}</code>"
    },
    "pendingIndicator": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the pendingIndicator element"
    },
    "pendingIndicatorCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"center\"</code>"
    },
    "pendingIndicatorStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"start\"</code>"
    },
    "pendingIndicatorEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"end\"</code>"
    },
    "endIconPendingEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the endIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"end\"</code>"
    },
    "startIconPendingStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the startIcon element",
      "conditions": "<code>pending={true}</cod
...[8003 characters omitted]...
icator is shown.",
    "pendingIndicator": "Element placed before the children if the button is in pending state.",
    "pendingPosition": "The pending indicator can be positioned on the start, end, or the center of the button."
  },
  "classDescriptions": {
    "root": {
      "description": "Styles applied to the root element."
    },
    "pending": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>pending={true}</code>"
    },
    "pendingIndicator": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the pendingIndicator element"
    },
    "pendingIndicatorCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"center\"</code>"
    },
    "pendingIndicatorStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"start\"</code>"
    },
    "pendingIndicatorEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"end\"</code>"
    },
    "endIconPendingEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the endIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"end\"</code>"
    },
    "startIconPendingStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the startIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"start\"</code>"
    },
    "labelPendingCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the label element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"center\"</code>"
    }
  }
}
{
  "componentDescription": "",
  "propDescriptions": {
    "children": "The content of the component.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "disabled": "如果被设置为 <code>true</code>，那么该组件将会被禁用。",
    "pending": "If <code>true</code>, the pending indicator is shown.",
    "pendingIndicator": "Element placed before the children if the button is in pending state.",
    "pendingPosition": "The pending indicator can be positioned on the start, end, or the center of the button."
  },
  "classDescriptions": {
    "root": {
      "description": "Styles applied to the root element."
    },
    "pending": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>pending={true}</code>"
    },
    "pendingIndicator": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the pendingIndicator element"
    },
    "pendingIndicatorCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"center\"</code>"
    },
    "pendingIndicatorStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"start\"</code>"
    },
    "pendingIndicatorEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"end\"</code>"
    },
    "endIconPendingEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the endIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"end\"</code>"
    },
    "startIconPendingStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the startIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"start\"</code>"
    },
    "labelPendingCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the label element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"center\"</code>"
    }
  }
}
{
  "componentDescription": "",
  "propDescriptions": {
    "children": "The content of the component.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "disabled": "If <code>true</code>, the component is disabled.",
    "pending": "If <code>true</code>, the pending indicator is shown.",
    "pendingIndicator": "Element placed before the children if the button is in pending state.",
    "pendingPosition": "The pending indicator can be positioned on the start, end, or the center of the button."
  },
  "classDescriptions": {
    "root": { "description": "Styles applied to the root element." },
    "pending": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>pending={true}</code>"
    },
    "pendingIndicator": {
      "description": "Styles applied to {{nodeName}}.",
      "nodeName": "the pendingIndicator element"
    },
    "pendingIndicatorCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"center\"</code>"
    },
    "pendingIndicatorStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"start\"</code>"
    },
    "pendingIndicatorEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the pendingIndicator element",
      "conditions": "<code>pendingPosition=\"end\"</code>"
    },
    "endIconPendingEnd": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the endIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"end\"</code>"
    },
    "startIconPendingStart": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the startIcon element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"start\"</code>"
    },
    "labelPendingCenter": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the label element",
      "conditions": "<code>pending={true}</code> and <code>pendingPosition=\"center\"</code>"
    }
  }
}
import * as React from 'react';
import Box from '@material-ui/core/Box';
import LoadingButton from '@material-ui/lab/LoadingButton';
import SaveIcon from '@material-ui/icons/Save';

export default function LoadingButtons() {
  return (
    <Box
      sx={{
        '& > :not(style)': { m: 1 },
      }}
    >
      <LoadingButton pending variant="outlined">
        Submit
      </LoadingButton>
      <LoadingButton pending pendingIndicator="Loading..." variant="outlined">
        Fetch data
      </LoadingButton>
      <LoadingButton
        pending
        pendingPosition="start"
        startIcon={<SaveIcon />}
        variant="outlined"
      >
        Save
      </LoadingButton>
    </Box>
  );
}
import * as React from 'react';
import LoadingButton from '@material-ui/lab/LoadingButton';
import Box from '@material-ui/core/Box';
import FormControlLabel from '@material-ui/core/FormControlLabel';
import Switch from '@material-ui/core/Switch';
import SaveIcon from '@material-ui/icons/Save';
import SendIcon from '@material-ui/icons/Send';

export default function LoadingButtonsTransition() {
  const [pending, setPending] = React.useState(false);
  function handleClick() {
    setPending(true);
  }

  return (
    <Box
      sx={{
        '& > button': {
          m: 1,
        },
      }}
    >
      <FormControlLabel
        sx={{
          display: 'block',
        }}
        control={
          <Switch
            checked={pending}
            onChange={() => setPending(!pending)}
            name="pending"
            color="primary"
          />
        }
        label="Pending"
      />
      <LoadingButton onClick={handleClick} pending={pending} variant="outlined">
        Submit
      </LoadingButton>
      <LoadingButton
        onClick={handleClick}
        pending={pending}
        pendingIndicator="Loading..."
        variant="outlined"
      >
        Fetch data
      </LoadingButton>
      <LoadingButton
        onClick={handleClick}
        endIcon={<SendIcon />}
        pending={pending}
        pendingPosition="end"
        variant="contained"
      >
        Send
      </LoadingButton>
      <LoadingButton
        color="secondary"
        onClick={handleClick}
        pending={pending}
        pendingPosition="start"
        startIcon={<SaveIcon />}
        variant="contained"
      >
        Save
      </LoadingButton>
    </Box>
  );
}
docs/src/pages/components/buttons/buttons-de.md:96:The loading buttons can show pending state and disable interactions.
docs/src/pages/components/buttons/buttons-es.md:96:The loading buttons can show pending state and disable interactions.
docs/src/pages/components/buttons/buttons-fr.md:96:The loading buttons can show pending state and disable interactions.
docs/src/pages/components/buttons/buttons-ja.md:96:The loading buttons can show pending state and disable interactions.
docs/src/pages/components/buttons/buttons-ru.md:96:The loading buttons can show pending state and disable interactions.
docs/src/pages/components/buttons/buttons.md:109:The loading buttons can show pending state and disable interactions.

~~~

#### 4. bash

~~~
cd /testbed; grep -niE "pending|@material-ui/lab|^#|LoadingB" docs/src/pages/guides/migration-v4/migration-v4.md | head -150; head -60 CHANGELOG.md; grep -rn "LoadingButton\|pendingInd" packages/material-ui-codemod framer docs/src/pages/components/about-the-lab test --include=* --exclude-dir=node_modules| head; grep -rnE "loadingText|aria-busy" packages/material-ui-lab/src packages/material-ui/src -l | head; git log --oneline -5 -- packages/material-ui-lab/src/LoadingButton
~~~

**Result 4**

~~~
exit code 0, 0.3s
1:# Migration from v4 to v5
11:## Introduction
17:## Why you should migrate
22:## Updating your dependencies
26:### Update Material-UI version
48:## Handling breaking changes
50:### Supported browsers and node versions
69:### non-ref-forwarding class components
75:### Supported React version
79:### Supported TypeScript version
86:### Styled engine
126:### Theme
161:#### Upgrade helper
178:#### Changes
271:### Styles
286:### System
310:### Core components
316:### AppBar
320:### Alert
325:  -import Alert from '@material-ui/lab/Alert';
326:  -import AlertTitle from '@material-ui/lab/AlertTitle';
333:### Autocomplete
338:  -import Autocomplete from '@material-ui/lab/Autocomplete';
339:  -import useAutocomplete  from '@material-ui/lab/useAutocomplete';
376:### Avatar
390:  -import AvatarGroup from '@material-ui/lab/AvatarGroup';
394:### Badge
421:### BottomNavigation
430:### Box
470:### Button
481:### Chip
489:### CircularProgress
505:### Collapse
521:### CssBaseline
561:### Dialog
617:### Divider
628:### ExpansionPanel
691:### Fab
700:### FormControl
713:### Grid
744:### GridList
778:### Icon
788:### Menu
813:### Modal
845:  Depending on your use case either use a [callback ref](https://reactjs.org/docs/refs-and-the-dom.html#callback-refs) on the child element or an effect hook in the child component.
847:### Pagination
852:  -import Pagination from '@material-ui/lab/Pagination';
853:  -import PaginationItem from '@material-ui/lab/PaginationItem';
854:  -import { usePagination } from '@material-ui/lab/Pagination';
871:### Popover
896:### Popper
923:### Portal
926:  Depending on your use case either use a [callback ref](https://reactjs.org/docs/refs-and-the-dom.html#callback-refs) on the child element or an effect hook in the child component.
928:### Rating
933:  -import Rating from '@material-ui/lab/Rating';
960:### RootRef
973:### Select
986:### Skeleton
991:  -import Skeleton from '@material-ui/lab/Skeleton';
1008:### Slider
1031:### Snackbar
1063:### SpeedDial
1068:  -import SpeedDial from '@material-ui/lab/SpeedDial';
1069:  -import SpeedDialAction from '@material-ui/lab/SpeedDialAction';
1070:  -import SpeedDialIcon from '@material-ui/lab/SpeedDialIcon';
1078:### Stepper
1112:### SvgIcon
1124:### Table
1154:### Tabs
1173:  - The `scrollButtons` prop controls when the scroll buttons are displayed depending on the space available.
1185:### TextField
1239:### TextareaAutosize
1263:### ToggleButton
1268:  -import ToggleButton from '@material-ui/lab/ToggleButton';
1269:  -import ToggleButtonGroup from '@material-ui/lab/ToggleButtonGroup';
1276:### Tooltip
1293:### Typography
1326:### `@material-ui/types`
### [Versions](https://material-ui.com/versions/)

## 5.0.0-alpha.31

<!-- generated comparing v5.0.0-alpha.30..next -->

_Apr 20, 2021_

Big thanks to the 19 contributors who made this release possible. Here are some highlights ✨:

- 👩‍🎤 Migrate 4 components to emotion.
- 💥 Resume work on the breaking changes, aim for v5.0.0-beta.0 in the next coming months.
- And many more 🐛 bug fixes and 📚 improvements.

### `@material-ui/core@5.0.0-alpha.31`

#### Breaking changes

- [FormControl] Change default variant from standard to outlined (#24895) @petyosi
  Standard has been removed from the Material Design guidelines. [This codemod](https://github.com/mui-org/material-ui/tree/next/packages/material-ui-codemod#variant-prop) will automatically update your code.

  ```diff
  -<FormControl value="Standard" />
  -<FormControl value="Outlined" variant="outlined" />
  +<FormControl value="Standard" variant="standard" />
  +<FormControl value="Outlined" />
  ```

- [Menu] The `selectedMenu` variant will not vertically align the selected item with the anchor anymore. (#25691) @m4theushw
- [Popover] Remove the `getContentAnchorEl` prop to simplify the positioning logic. (#25691) @m4theushw
- [Select] Change default variant from standard to outlined (#24895) @petyosi
  Standard has been removed from the Material Design guidelines. [This codemod](https://github.com/mui-org/material-ui/tree/next/packages/material-ui-codemod#variant-prop) will automatically update your code.

  ```diff
  -<Select value="Standard" />
  -<Select value="Outlined" variant="outlined" />
  +<Select value="Standard" variant="standard" />
  +<Select value="Outlined" />
  ```

#### Changes

- <!-- 17 --> [Alert] Fix action to be aligned with the text (#25768) @mnajdova
- <!-- 30 --> [Avatar] Fix onload event not firing when img cached (#25793) @npandrei
- <!-- 35 --> [Box] Add utility mui class (#25802) @mnajdova
- <!-- 24 --> [core] Don't call noop event.persist() (#25782) @eps1lon
- <!-- 52 --> [Dialog] Fix support of custom breakpoint units (#25788) @Vikram710
- <!-- 26 --> [List] Fix support for list item container style overrides (#25777) @mnajdova
- <!-- 21 --> [Rating] Allow clearing ratings with arrow keys (#25645) @Vikram710
- <!-- 05 --> [Rating] Fix focus visible regression (#25698) @oliviertassinari
- <!-- 46 --> [Select] Fix specificity of style overrides (#25766) @robphoenix
- <!-- 39 --> [Select] Fix className overwritten (#25815) @siriwatknp
- <!-- 33 --> [Select] Fix overrides for slots (#25796) @mnajdova
- <!-- 19 --> [Snackbar] Fix hidden overlay blocking interactions regression (#25739) @MieleVL
- <!-- 13 --> [TextField] Fix InputAdornment classes (#25749) @mnajdova
- <!-- 07 --> [theme] Avoid mutating args in createSpacing (#25745) @eps1lon

### `@material-ui/lab@5.0.0-alpha.31`

#### Breaking changes
packages/material-ui/src/Autocomplete/Autocomplete.js
packages/material-ui/src/Autocomplete/Autocomplete.d.ts
packages/material-ui/src/LinearProgress/LinearProgress.js
packages/material-ui/src/LinearProgress/LinearProgress.d.ts
packages/material-ui/src/locale/index.ts
packages/material-ui/src/CircularProgress/CircularProgress.d.ts
packages/material-ui/src/CircularProgress/CircularProgress.js
89137655b7 [lab] Remove propTypes in production for exotic components (#25261)
82cb267723 [docs] Standardize some API descriptions (#24274)
86c7577e98 [docs] Use present tense for bool prop descriptions (#23274)
d1d21fdd95 [docs] Document LoadingButton behavior (#22878)
d9ca53dcdc [docs] Include default values in IntelliSense (#22447)

~~~

**Solver note**

~~~
The component is still in alpha in the lab, so I'm renaming the whole `pending*` family (props, class keys and messages), starting with the tests.


~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js",
 "old": "  describe('prop: pending', () => {\n    it('disables the button', () => {\n      render(<LoadingButton pending />);\n\n      const button = screen.getByRole('button');\n      expect(button).to.have.property('tabIndex', -1);\n      expect(button).to.have.property('disabled', true);\n    });\n\n    it('cannot be enabled while `pending`', () => {\n      render(<LoadingButton disabled={false} pending />);\n\n      expect(screen.getByRole('button')).to.have.property('disabled', true);\n    });\n  });\n\n  describe('prop: pendingIndicator', () => {\n    it('is not rendered by default', () => {\n      render(<LoadingButton pendingIndicator=\"pending\">Test</LoadingButton>);\n\n      expect(screen.getByRole('button')).to.have.text('Test');\n    });\n\n    it('is rendered before the children when `pending`', () => {\n      render(\n        <LoadingButton pendingIndicator=\"pending...\" pending>\n          Test\n        </LoadingButton>,\n      );\n\n      expect(screen.getByRole('button')).to.have.text('pending...Test');\n    });\n  });\n});",
 "new": "  describe('prop: loading', () => {\n    it('is not loading by default', () => {\n      render(<LoadingButton>Test</LoadingButton>);\n\n      const button = screen.getByRole('button');\n      expect(button).to.have.property('disabled', false);\n      expect(button).not.to.have.class(classes.loading);\n      expect(screen.queryByRole('progressbar')).to.equal(null);\n    });\n\n    it('disables the button', () => {\n      render(<LoadingButton loading />);\n\n      const button = screen.getByRole('button');\n      expect(button).to.have.property('tabIndex', -1);\n      expect(button).to.have.property('disabled', true);\n      expect(button).to.have.class(classes.loading);\n    });\n\n    it('cannot be enabled while `loading`', () => {\n      render(<LoadingButton disabled={false} loading />);\n\n      expect(screen.getByRole('button')).to.have.property('disabled', true);\n    });\n\n    it('can be disabled without `loading`', () => {\n      render(<LoadingButton disabled loading={false} />);\n\n      const button = screen.getByRole('button');\n      expect(button).to.have.property('disabled', true);\n      expect(button).not.to.have.class(classes.loading);\n    });\n  });\n\n  describe('prop: loadingIndicator', () => {\n    it('is not rendered by default', () => {\n      render(<LoadingButton loadingIndicator=\"loading\">Test</LoadingButton>);\n\n      expect(screen.getByRole('button')).to.have.text('Test');\n    });\n\n    it('is a circular progress by default when `loading`', () => {\n      render(<LoadingButton loading>Test</LoadingButton>);\n\n      expect(screen.getByRole('progressbar', { hidden: true })).not.to.equal(null);\n    });\n\n    it('is rendered before the children when `loading`', () => {\n      render(\n        <LoadingButton loadingIndicator=\"loading...\" loading>\n          Test\n        </LoadingButton>,\n      );\n\n      expect(screen.getByRole('button')).to.have.text('loading...Test');\n    });\n  });\n\n  describe('prop: loadingPosition', () => {\n    it('is centered by default', () => {\n      render(\n        <LoadingButton loading loadingIndicator={<span data-testid=\"indicator\" />}>\n          Test\n        </LoadingButton>,\n      );\n\n      const indicator = screen.getByTestId('indicator').parentElement;\n      expect(indicator).to.have.class(classes.loadingIndicator);\n      expect(indicator).to.have.class(classes.loadingIndicatorCenter);\n      expect(indicator.parentElement).to.have.class(classes.labelLoadingCenter);\n    });\n\n    it('hides the startIcon when `loadingPosition=\"start\"`', () => {\n      render(\n        <LoadingButton\n          loading\n          loadingIndicator={<span data-testid=\"indicator\" />}\n          loadingPosition=\"start\"\n          startIcon={<span data-testid=\"icon\" />}\n        >\n          Test\n        </LoadingButton>,\n      );\n\n      expect(screen.getByTestId('indicator').parentElement).to.have.class(\n        classes.loadingIndicatorStart,\n      );\n      expect(screen.getByTestId('icon').parentElement).to.have.class(classes.startIconLoadingStart);\n    });\n\n    it('hides the endIcon when `loadingPosition=\"end\"`', () => {\n      render(\n        <LoadingButton\n          loading\n          loadingIndicator={<span data-testid=\"indicator\" />}\n          loadingPosition=\"end\"\n          endIcon={<span data-testid=\"icon\" />}\n        >\n          Test\n        </LoadingButton>,\n      );\n\n      expect(screen.getByTestId('indicator').parentElement).to.have.class(\n        classes.loadingIndicatorEnd,\n      );\n      expect(screen.getByTestId('icon').parentElement).to.have.class(classes.endIconLoadingEnd);\n    });\n\n    describe('warnings', () => {\n      beforeEach(() => {\n        PropTypes.resetWarningCache();\n      });\n\n      it('warns when `loadingPosition=\"start\"` is used without startIcon', () => {\n        expect(() => {\n          PropTypes.checkPropTypes(\n            LoadingButton.Naked.propTypes,\n            { classes: {}, loadingPosition: 'start' },\n            'prop',\n            'LoadingButton',\n          );\n        }).toErrorDev(\n          'Material-UI: The loadingPosition=\"start\" should be used in combination with startIcon.',\n        );\n      });\n\n      it('warns when `loadingPosition=\"end\"` is used without endIcon', () => {\n        expect(() => {\n          PropTypes.checkPropTypes(\n            LoadingButton.Naked.propTypes,\n            { classes: {}, loadingPosition: 'end' },\n            'prop',\n            'LoadingButton',\n          );\n        }).toErrorDev(\n          'Material-UI: The loadingPosition=\"end\" should be used in combination with endIcon.',\n        );\n      });\n    });\n  });\n});"
}
~~~

**Result 5**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js",
 "old": "import * as React from 'react';\nimport {",
 "new": "import * as React from 'react';\nimport PropTypes from 'prop-types';\nimport {"
}
~~~

**Result 6**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js 2>&1 | head -150; git diff package.json | head -30; git log --oneline -4 -- docs/translations/api-docs/loading-button/loading-button-de.json; git log --oneline -4 -- docs/translations/api-docs/loading-button/loading-button.json; git log --oneline -4 -- docs/src/pages/components/buttons/buttons-de.md; grep -rn "api-docs" docs/src/modules/utils/*.js docs/pages/api-docs/loading-button.js; sed -n 60,110p CHANGELOG.md; grep -n "classDescriptions\|propDescriptions" docs/src/modules/components/ApiPage.js; sed -n 1,45p docs/src/modules/utils/mapApiPageTranslations.js
~~~

**Result 7**

~~~
exit code 124 (went idle without ending and was stopped), 76.0s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․!!!․․!!!!!!!!!

  9 passing (548ms)
  12 failing

  1) <LoadingButton />
       prop: loading
         disables the button:

      AssertionError: expected <button class="MuiButton-root MuiButton-text MuiButton-textPrimary MuiButton-sizeMedium MuiButton-textSizeMedium MuiButtonBase-root MuiLoadingButton-root emotion-client-render-d0ukip-MuiButtonBase-root-MuiButton-root" tabindex="0" type="button"><span class="MuiButton-label emotion-client-render-8xplcm-MuiButton-label"></span><span class="MuiTouchRipple-root emotion-client-render-8je8zh-MuiTouchRipple-root"></span></button> to have property 'tabIndex' of -1, but got 0
      + expected - actual

      -0
      +-1

      at Context.<anonymous> (packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js:51:30)
      at processImmediate (node:internal/timers:466:21)

  2) <LoadingButton />
       prop: loading
         disables the button:
     Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js

console.error message #1:
  Warning: Received `true` for a non-boolean attribute `loading`.

If you want to write it to the DOM, pass a string instead: loading="true" or loading={value.toString()}.
    at button
    at /testbed/node_modules/@emotion/react/dist/emotion-element-cb6e9ca7.cjs.dev.js:35:23
    at ButtonBase (/testbed/packages/material-ui/src/ButtonBase/ButtonBase.js:91:44)
    at /testbed/node_modules/@emotion/react/dist/emotion-element-cb6e9ca7.cjs.dev.js:35:23
    at Button (/testbed/packages/material-ui/src/Button/Button.js:223:44)
    at LoadingButton (/testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.js:63:7)
    at WithStyles (/testbed/packages/material-ui-styles/src/withStyles/withStyles.js:51:9)
    at Wrapper (/testbed/test/utils/createClientRender.tsx:178:5)

Stack:
    at printWarning (/testbed/node_modules/react-dom/cjs/react-dom.development.js:67:30)
    at error (/testbed/node_modules/react-dom/cjs/react-dom.development.js:43:5)
    at validateProperty$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3521:9)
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
    at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:95:26)
    at callback (/testbed/test/utils/createClientRender.tsx:259:25)
    at trace (/testbed/test/utils/createClientRender.tsx:22:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:258:38)
    at render (/testbed/test/utils/createClientRender.tsx:384:12)
    at Context.<anonymous> (/testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js:48:7)
    at processImmediate (node:internal/timers:466:21)


  3) <LoadingButton />
       prop: loading
         cannot be enabled while `loading`:

      AssertionError: expected <button class="MuiButton-root MuiButton-text MuiButton-textPrimary MuiButton-sizeMedium MuiButton-textSizeMedium MuiButtonBase-root MuiLoadingButton-root emotion-client-render-d0ukip-MuiButtonBase-root-MuiButton-root" tabindex="0" type="button"><span class="MuiButton-label emotion-client-render-8xplcm-MuiButton-label"></span><span class="MuiTouchRipple-root emotion-client-render-8je8zh-MuiTouchRipple-root"></span></button> to have property 'disabled' of true, but got false
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js:59:50)
      at processImmediate (node:internal/timers:466:21)

  4) <LoadingButton />
       prop: loadingIndicator
         is not rendered by default:
     Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js

console.error message #1:
  Warning: React does not recognize the `loadingIndicator` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `loadingindicator` instead. If you accidentally passed it from a parent component, remove it from the DOM element.
    at button
    at /testbed/node_modules/@emotion/react/dist/emotion-element-cb6e9ca7.cjs.dev.js:35:23
    at ButtonBase (/testbed/packages/material-ui/src/ButtonBase/ButtonBase.js:91:44)
    at /testbed/node_modules/@emotion/react/dist/emotion-element-cb6e9ca7.cjs.dev.js:35:23
    at Button (/testbed/packages/material-ui/src/Button/Button.js:223:44)
    at LoadingButton (/testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.js:63:7)
    at WithStyles (/testbed/packages/material-ui-styles/src/withStyles/withStyles.js:51:9)
    at Wrapper (/testbed/test/utils/createClientRender.tsx:178:5)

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
    at /testbed/node_modules/@testing-library/react/dist/pure.js:99:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:95:26)
    at callback (/testbed/test/utils/createClientRender.tsx:259:25)
    at trace (/testbed/test/utils/createClientRender.tsx:22:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:258:38)
    at render (/testbed/test/utils/createClientRender.tsx:384:12)
    at Context.<anonymous> (/testbed/packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js:73:7)
    at processImmediate (node:internal/timers:466:21)


  5) <LoadingButton />
       prop: loadingIndicator
         is a circular progress by default when `loading`:
diff --git a/package.json b/package.json
index 5388080d7b..183ea031c0 100644
--- a/package.json
+++ b/package.json
@@ -83,18 +83,21 @@
     "@rollup/plugin-replace": "^2.3.1",
     "@testing-library/dom": "^7.22.1",
     "@testing-library/react": "^11.0.2",
-    "@types/chai": "^4.2.3",
+    "@types/chai": "^4.3.20",
     "@types/chai-dom": "^0.0.10",
     "@types/enzyme": "^3.10.3",
-    "@types/format-util": "^1.0.1",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^9.0.0",
     "@types/jsdom": "^16.1.0",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^8.0.0",
     "@types/prettier": "^2.0.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^17.0.3",
+    "@types/react-dom": "^19.1.8",
     "@types/scheduler": "^0.16.1",
-    "@types/sinon": "^9.0.0",
+    "@types/sinon": "^9.0.11",
+    "@types/testing-library__react": "^10.2.0",
     "@types/webpack": "^4.41.22",
     "@types/yargs": "^16.0.0",
     "@typescript-eslint/eslint-plugin": "^4.11.1",
3360c9da2f [docs] Sync translations (#24404)
8e1e856974 [docs] Add infrastructure to translate API pages (#23852)
fd07304ffa [docs] Further template the CSS API descriptions (#24360)
82cb267723 [docs] Standardize some API descriptions (#24274)
8e1e856974 [docs] Add infrastructure to translate API pages (#23852)
3360c9da2f [docs] Sync translations (#24404)
377deb77cc [docs] Sync translations (#24161)
b4d4a325c4 [docs] Sync translations (#24152)
b3d431a0ff [docs] Sync translations (#22851)
docs/src/modules/utils/find.js:119:      pathname.indexOf('/api-docs') === -1
docs/pages/api-docs/loading-button.js:13:    'docs/translations/api-docs/loading-button',
#### Breaking changes

- <!-- 37 --> [Pickers] Rename DayPicker to CalendarPicker (#25810) @eps1lon

  ```diff
  -import DayPicker from '@material-ui/lab/DayPicker';
  +import CalendarPicker from '@material-ui/lab/CalendarPicker';

  createMuiTheme({
    components: {
  -   MuiDayPicker: {},
  +   MuiCalendarPicker: {},
    }
  })
  ```

- <!-- 04 --> [Pickers] Rename PickersCalendarSkeleton to CalendarPickerSkeleton (#25679) @eps1lon

  ```diff
  -import PickersCalendarSkeleton from '@material-ui/lab/PickersCalendarSkeleton';
  +import CalendarPickerSkeleton from '@material-ui/lab/CalendarPickerSkeleton';
  ```

- <!-- 06 --> [Pickers] Rename `date` `view` to `day` (#25685) @eps1lon

  ```diff
  -<DatePicker openTo="date" views={['date', 'month']} />
  +<DatePicker openTo="day" views={['day', 'month']} />
  ```

#### Changes

- <!-- 16 --> [DateRangePicker] Add DateRangePickerDay to theme augmentation list (#25758) @ifndefdeadmau5
- <!-- 38 --> [Pickers] Rename internal DayPickerView to CalendarPickerView (#25817) @eps1lon
- <!-- 41 --> [Pickers] Remove `TView` generic in CalendarPicker (#25818) @eps1lon
- <!-- 40 --> [Pickers] Use passive effect to attach close-on-escape listener (#25819) @eps1lon
- <!-- 50 --> [Timeline] Migrate TimelineDot to emotion (#25830) @vicasas
- <!-- 28 --> [Timeline] Migrate TimelineContent to emotion (#25781) @siriwatknp
- <!-- 53 --> [Timeline] Migrate TimelineItem to emotion (#25822) @vicasas
- <!-- 47 --> [Timeline] Migrate TimelineOppositeContent to emotion (#25816) @vicasas
- <!-- 54 --> [TrapFocus] Make isEnabled and getDoc optional (#25784) @m4theushw

### `@material-ui/styled-engine@5.0.0-alpha.31`

- <!-- 27 --> [styled-engine] Fix shouldForwardProp on slots (#25780) @mnajdova
- <!-- 11 --> [styled-engine] Improve GlobalStyles props (#25751) @mnajdova

### `@material-ui/unstyled@5.0.0-alpha.31`

- <!-- 14 --> [unstyled] Convert generateUtilityClass(es) to TypeScript (#25753) @eps1lon

13:  const { componentProps, propDescriptions } = props;
55:                    __html: propDescriptions[propName] || '',
69:  propDescriptions: PropTypes.object.isRequired,
73:  const { componentName, componentStyles, classDescriptions } = props;
100:                  classDescriptions[className] &&
101:                  classDescriptions[className].description
102:                    .replace(/{{conditions}}/, classDescriptions[className].conditions)
103:                    .replace(/{{nodeName}}/, classDescriptions[className].nodeName),
114:  classDescriptions: PropTypes.object.isRequired,
185:    classDescriptions,
186:    propDescriptions,
286:        <PropsTable componentProps={componentProps} propDescriptions={propDescriptions} />
322:              classDescriptions={classDescriptions}
import { createRender } from './parseMarkdown';

const notEnglishJsonRegExp = /-([a-z]{2})\.json$/;

export default function mapApiPageTranslations(req) {
  const headingHashes = {};
  const translations = {};

  // Process the English markdown before the other locales.
  // English ToC anchor links are used in all languages
  let filenames = [];
  req.keys().forEach((filename) => {
    if (filename.match(notEnglishJsonRegExp)) {
      filenames.push(filename);
    } else {
      filenames = [filename].concat(filenames);
    }
  });

  filenames.forEach((filename) => {
    const matchNotEnglishMarkdown = filename.match(notEnglishJsonRegExp);
    const userLanguage = matchNotEnglishMarkdown !== null ? matchNotEnglishMarkdown[1] : 'en';
    const translation = req(filename) || null;

    if (translation !== null && translation.componentDescription) {
      const componentDescriptionToc = [];
      const render = createRender({ headingHashes, toc: componentDescriptionToc, userLanguage });
      translation.componentDescription = render(translation.componentDescription);
      translation.componentDescriptionToc = componentDescriptionToc;
    }

    translations[userLanguage] = translation;
  });

  return translations;
}

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new cases fail because the `loading*` props don't exist yet. The localized docs come from "Sync translations" commits, so I'll change only the English sources. Next, the runtime and types.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.js",
 "old": "  /* Styles applied to the root element if `pending={true}`. */\n  pending: {},\n  /* Styles applied to the pendingIndicator element. */\n  pendingIndicator: {\n    position: 'absolute',\n    visibility: 'visible',\n    display: 'flex',\n  },\n  /* Styles applied to the pendingIndicator element if `pendingPosition=\"center\"`. */\n  pendingIndicatorCenter: {\n    left: '50%',\n    transform: 'translate(-50%)',\n  },\n  /* Styles applied to the pendingIndicator element if `pendingPosition=\"start\"`. */\n  pendingIndicatorStart: {\n    left: 14,\n  },\n  /* Styles applied to the pendingIndicator element if `pendingPosition=\"end\"`. */\n  pendingIndicatorEnd: {\n    right: 14,\n  },\n  /* Styles applied to the endIcon element if `pending={true}` and `pendingPosition=\"end\"`. */\n  endIconPendingEnd: {\n    visibility: 'hidden',\n  },\n  /* Styles applied to the startIcon element if `pending={true}` and `pendingPosition=\"start\"`. */\n  startIconPendingStart: {\n    visibility: 'hidden',\n  },\n  /* Styles applied to the label element if `pending={true}` and `pendingPosition=\"center\"`. */\n  labelPendingCenter: {\n    visibility: 'hidden',\n  },\n});\n\nconst PendingIndicator = <CircularProgress color=\"inherit\" size={16} />;",
 "new": "  /* Styles applied to the root element if `loading={true}`. */\n  loading: {},\n  /* Styles applied to the loadingIndicator element. */\n  loadingIndicator: {\n    position: 'absolute',\n    visibility: 'visible',\n    display: 'flex',\n  },\n  /* Styles applied to the loadingIndicator element if `loadingPosition=\"center\"`. */\n  loadingIndicatorCenter: {\n    left: '50%',\n    transform: 'translate(-50%)',\n  },\n  /* Styles applied to the loadingIndicator element if `loadingPosition=\"start\"`. */\n  loadingIndicatorStart: {\n    left: 14,\n  },\n  /* Styles applied to the loadingIndicator element if `loadingPosition=\"end\"`. */\n  loadingIndicatorEnd: {\n    right: 14,\n  },\n  /* Styles applied to the endIcon element if `loading={true}` and `loadingPosition=\"end\"`. */\n  endIconLoadingEnd: {\n    visibility: 'hidden',\n  },\n  /* Styles applied to the startIcon element if `loading={true}` and `loadingPosition=\"start\"`. */\n  startIconLoadingStart: {\n    visibility: 'hidden',\n  },\n  /* Styles applied to the label element if `loading={true}` and `loadingPosition=\"center\"`. */\n  labelLoadingCenter: {\n    visibility: 'hidden',\n  },\n});\n\nconst LoadingIndicator = <CircularProgress color=\"inherit\" size={16} />;"
}
~~~

**Result 8**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.js",
 "old": "    pending = false,\n    pendingIndicator = PendingIndicator,\n    pendingPosition = 'center',\n    ...other\n  } = props;\n\n  return (\n    <Button\n      className={clsx(\n        classes.root,\n        {\n          [classes.pending]: pending,\n        },\n        className,\n      )}\n      disabled={disabled || pending}\n      ref={ref}\n      classes={{\n        startIcon: classes[`startIcon${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],\n        endIcon: classes[`endIcon${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],\n        label: classes[`label${pending ? 'Pending' : ''}${capitalize(pendingPosition)}`],\n      }}\n      {...other}\n    >\n      {pending && (\n        <div\n          className={clsx(\n            classes.pendingIndicator,\n            classes[`pendingIndicator${capitalize(pendingPosition)}`],\n          )}\n        >\n          {pendingIndicator}\n        </div>",
 "new": "    loading = false,\n    loadingIndicator = LoadingIndicator,\n    loadingPosition = 'center',\n    ...other\n  } = props;\n\n  return (\n    <Button\n      className={clsx(\n        classes.root,\n        {\n          [classes.loading]: loading,\n        },\n        className,\n      )}\n      disabled={disabled || loading}\n      ref={ref}\n      classes={{\n        startIcon: classes[`startIcon${loading ? 'Loading' : ''}${capitalize(loadingPosition)}`],\n        endIcon: classes[`endIcon${loading ? 'Loading' : ''}${capitalize(loadingPosition)}`],\n        label: classes[`label${loading ? 'Loading' : ''}${capitalize(loadingPosition)}`],\n      }}\n      {...other}\n    >\n      {loading && (\n        <div\n          className={clsx(\n            classes.loadingIndicator,\n            classes[`loadingIndicator${capitalize(loadingPosition)}`],\n          )}\n        >\n          {loadingIndicator}\n        </div>"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.js",
 "old": "   * If `true`, the pending indicator is shown.\n   * @default false\n   */\n  pending: PropTypes.bool,\n  /**\n   * Element placed before the children if the button is in pending state.\n   * @default <CircularProgress color=\"inherit\" size={16} />\n   */\n  pendingIndicator: PropTypes.node,\n  /**\n   * The pending indicator can be positioned on the start, end, or the center of the button.\n   * @default 'center'\n   */\n  pendingPosition: chainPropTypes(PropTypes.oneOf(['start', 'end', 'center']), (props) => {\n    if (props.pendingPosition === 'start' && !props.startIcon) {\n      return new Error(\n        `Material-UI: The pendingPosition=\"start\" should be used in combination with startIcon.`,\n      );\n    }\n    if (props.pendingPosition === 'end' && !props.endIcon) {\n      return new Error(\n        `Material-UI: The pendingPosition=\"end\" should be used in combination with endIcon.`,",
 "new": "   * If `true`, the loading indicator is shown.\n   * @default false\n   */\n  loading: PropTypes.bool,\n  /**\n   * Element placed before the children if the button is in loading state.\n   * @default <CircularProgress color=\"inherit\" size={16} />\n   */\n  loadingIndicator: PropTypes.node,\n  /**\n   * The loading indicator can be positioned on the start, end, or the center of the button.\n   * @default 'center'\n   */\n  loadingPosition: chainPropTypes(PropTypes.oneOf(['start', 'end', 'center']), (props) => {\n    if (props.loadingPosition === 'start' && !props.startIcon) {\n      return new Error(\n        `Material-UI: The loadingPosition=\"start\" should be used in combination with startIcon.`,\n      );\n    }\n    if (props.loadingPosition === 'end' && !props.endIcon) {\n      return new Error(\n        `Material-UI: The loadingPosition=\"end\" should be used in combination with endIcon.`,"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/LoadingButton/LoadingButton.d.ts",
 "old": "      /** Styles applied to the root element if `pending={true}`. */\n      pending?: string;\n      /** Styles applied to the pendingIndicator element. */\n      pendingIndicator?: string;\n      /** Styles applied to the pendingIndicator element if `pendingPosition=\"center\"`. */\n      pendingIndicatorCenter?: string;\n      /** Styles applied to the pendingIndicator element if `pendingPosition=\"start\"`. */\n      pendingIndicatorStart?: string;\n      /** Styles applied to the pendingIndicator element if `pendingPosition=\"end\"`. */\n      pendingIndicatorEnd?: string;\n      /** Styles applied to the endIcon element if `pending={true}` and `pendingPosition=\"end\"`. */\n      endIconPendingEnd?: string;\n      /** Styles applied to the startIcon element if `pending={true}` and `pendingPosition=\"start\"`. */\n      startIconPendingStart?: string;\n      /** Styles applied to the label element if `pending={true}` and `pendingPosition=\"center\"`. */\n      labelPendingCenter?: string;\n    };\n    /**\n     * If `true`, the pending indicator is shown.\n     * @default false\n     */\n    pending?: boolean;\n    /**\n     * Element placed before the children if the button is in pending state.\n     * @default <CircularProgress color=\"inherit\" size={16} />\n     */\n    pendingIndicator?: React.ReactNode;\n    /**\n     * The pending indicator can be positioned on the start, end, or the center of the button.\n     * @default 'center'\n     */\n    pendingPosition?: 'start' | 'end' | 'center';",
 "new": "      /** Styles applied to the root element if `loading={true}`. */\n      loading?: string;\n      /** Styles applied to the loadingIndicator element. */\n      loadingIndicator?: string;\n      /** Styles applied to the loadingIndicator element if `loadingPosition=\"center\"`. */\n      loadingIndicatorCenter?: string;\n      /** Styles applied to the loadingIndicator element if `loadingPosition=\"start\"`. */\n      loadingIndicatorStart?: string;\n      /** Styles applied to the loadingIndicator element if `loadingPosition=\"end\"`. */\n      loadingIndicatorEnd?: string;\n      /** Styles applied to the endIcon element if `loading={true}` and `loadingPosition=\"end\"`. */\n      endIconLoadingEnd?: string;\n      /** Styles applied to the startIcon element if `loading={true}` and `loadingPosition=\"start\"`. */\n      startIconLoadingStart?: string;\n      /** Styles applied to the label element if `loading={true}` and `loadingPosition=\"center\"`. */\n      labelLoadingCenter?: string;\n    };\n    /**\n     * If `true`, the loading indicator is shown.\n     * @default false\n     */\n    loading?: boolean;\n    /**\n     * Element placed before the children if the button is in loading state.\n     * @default <CircularProgress color=\"inherit\" size={16} />\n     */\n    loadingIndicator?: React.ReactNode;\n    /**\n     * The loading indicator can be positioned on the start, end, or the center of the button.\n     * @default 'center'\n     */\n    loadingPosition?: 'start' | 'end' | 'center';"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/LoadingButton/LoadingButton.d.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "docs/pages/api-docs/loading-button.json",
 "old": "    \"pending\": { \"type\": { \"name\": \"bool\" } },\n    \"pendingIndicator\": {",
 "new": "    \"loading\": { \"type\": { \"name\": \"bool\" } },\n    \"loadingIndicator\": {"
}
~~~

**Result 12**

~~~
Edited docs/pages/api-docs/loading-button.json (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "docs/pages/api-docs/loading-button.json",
 "old": "    \"pendingPosition\": {",
 "new": "    \"loadingPosition\": {"
}
~~~

**Result 13**

~~~
Edited docs/pages/api-docs/loading-button.json (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "docs/pages/api-docs/loading-button.json",
 "old": "      \"pending\",\n      \"pendingIndicator\",\n      \"pendingIndicatorCenter\",\n      \"pendingIndicatorStart\",\n      \"pendingIndicatorEnd\",\n      \"endIconPendingEnd\",\n      \"startIconPendingStart\",\n      \"labelPendingCenter\"",
 "new": "      \"loading\",\n      \"loadingIndicator\",\n      \"loadingIndicatorCenter\",\n      \"loadingIndicatorStart\",\n      \"loadingIndicatorEnd\",\n      \"endIconLoadingEnd\",\n      \"startIconLoadingStart\",\n      \"labelLoadingCenter\""
}
~~~

**Result 14**

~~~
Edited docs/pages/api-docs/loading-button.json (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "docs/translations/api-docs/loading-button/loading-button.json",
 "old": "    \"pending\": \"If <code>true</code>, the pending indicator is shown.\",\n    \"pendingIndicator\": \"Element placed before the children if the button is in pending state.\",\n    \"pendingPosition\": \"The pending indicator can be positioned on the start, end, or the center of the button.\"",
 "new": "    \"loading\": \"If <code>true</code>, the loading indicator is shown.\",\n    \"loadingIndicator\": \"Element placed before the children if the button is in loading state.\",\n    \"loadingPosition\": \"The loading indicator can be positioned on the start, end, or the center of the button.\""
}
~~~

**Result 15**

~~~
Edited docs/translations/api-docs/loading-button/loading-button.json (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "docs/translations/api-docs/loading-button/loading-button.json",
 "old": "    \"pending\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the root element\",\n      \"conditions\": \"<code>pending={true}</code>\"\n    },\n    \"pendingIndicator\": {\n      \"description\": \"Styles applied to {{nodeName}}.\",\n      \"nodeName\": \"the pendingIndicator element\"\n    },\n    \"pendingIndicatorCenter\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the pendingIndicator element\",\n      \"conditions\": \"<code>pendingPosition=\\\"center\\\"</code>\"\n    },\n    \"pendingIndicatorStart\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the pendingIndicator element\",\n      \"conditions\": \"<code>pendingPosition=\\\"start\\\"</code>\"\n    },\n    \"pendingIndicatorEnd\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the pendingIndicator element\",\n      \"conditions\": \"<code>pendingPosition=\\\"end\\\"</code>\"\n    },\n    \"endIconPendingEnd\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the endIcon element\",\n      \"conditions\": \"<code>pending={true}</code> and <code>pendingPosition=\\\"end\\\"</code>\"\n    },\n    \"startIconPendingStart\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the startIcon element\",\n      \"conditions\": \"<code>pending={true}</code> and <code>pendingPosition=\\\"start\\\"</code>\"\n    },\n    \"labelPendingCenter\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the label element\",\n      \"conditions\": \"<code>pending={true}</code> and <code>pendingPosition=\\\"center\\\"</code>\"\n    }",
 "new": "    \"loading\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the root element\",\n      \"conditions\": \"<code>loading={true}</code>\"\n    },\n    \"loadingIndicator\": {\n      \"description\": \"Styles applied to {{nodeName}}.\",\n      \"nodeName\": \"the loadingIndicator element\"\n    },\n    \"loadingIndicatorCenter\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the loadingIndicator element\",\n      \"conditions\": \"<code>loadingPosition=\\\"center\\\"</code>\"\n    },\n    \"loadingIndicatorStart\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the loadingIndicator element\",\n      \"conditions\": \"<code>loadingPosition=\\\"start\\\"</code>\"\n    },\n    \"loadingIndicatorEnd\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the loadingIndicator element\",\n      \"conditions\": \"<code>loadingPosition=\\\"end\\\"</code>\"\n    },\n    \"endIconLoadingEnd\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the endIcon element\",\n      \"conditions\": \"<code>loading={true}</code> and <code>loadingPosition=\\\"end\\\"</code>\"\n    },\n    \"startIconLoadingStart\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the startIcon element\",\n      \"conditions\": \"<code>loading={true}</code> and <code>loadingPosition=\\\"start\\\"</code>\"\n    },\n    \"labelLoadingCenter\": {\n      \"description\": \"Styles applied to {{nodeName}} if {{conditions}}.\",\n      \"nodeName\": \"the label element\",\n      \"conditions\": \"<code>loading={true}</code> and <code>loadingPosition=\\\"center\\\"</code>\"\n    }"
}
~~~

**Result 16**

~~~
Edited docs/translations/api-docs/loading-button/loading-button.json (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/src/pages/components/buttons/buttons.md",
 "old": "can show pending state",
 "new": "can show loading state"
}
~~~

**Result 17**

~~~
Edited docs/src/pages/components/buttons/buttons.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtons.js",
 "old": "      <LoadingButton pending variant=\"outlined\">\n        Submit\n      </LoadingButton>\n      <LoadingButton pending pendingIndicator=\"Loading...\" variant=\"outlined\">\n        Fetch data\n      </LoadingButton>\n      <LoadingButton\n        pending\n        pendingPosition=\"start\"",
 "new": "      <LoadingButton loading variant=\"outlined\">\n        Submit\n      </LoadingButton>\n      <LoadingButton loading loadingIndicator=\"Loading...\" variant=\"outlined\">\n        Fetch data\n      </LoadingButton>\n      <LoadingButton\n        loading\n        loadingPosition=\"start\""
}
~~~

**Result 18**

~~~
Edited docs/src/pages/components/buttons/LoadingButtons.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtons.tsx",
 "old": "      <LoadingButton pending variant=\"outlined\">\n        Submit\n      </LoadingButton>\n      <LoadingButton pending pendingIndicator=\"Loading...\" variant=\"outlined\">\n        Fetch data\n      </LoadingButton>\n      <LoadingButton\n        pending\n        pendingPosition=\"start\"",
 "new": "      <LoadingButton loading variant=\"outlined\">\n        Submit\n      </LoadingButton>\n      <LoadingButton loading loadingIndicator=\"Loading...\" variant=\"outlined\">\n        Fetch data\n      </LoadingButton>\n      <LoadingButton\n        loading\n        loadingPosition=\"start\""
}
~~~

**Result 19**

~~~
Edited docs/src/pages/components/buttons/LoadingButtons.tsx (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.js",
 "old": "  const [pending, setPending] = React.useState(false);\n  function handleClick() {\n    setPending(true);",
 "new": "  const [loading, setLoading] = React.useState(false);\n  function handleClick() {\n    setLoading(true);"
}
~~~

**Result 20**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.js",
 "old": "            checked={pending}\n            onChange={() => setPending(!pending)}\n            name=\"pending\"\n            color=\"primary\"\n          />\n        }\n        label=\"Pending\"\n      />",
 "new": "            checked={loading}\n            onChange={() => setLoading(!loading)}\n            name=\"loading\"\n            color=\"primary\"\n          />\n        }\n        label=\"Loading\"\n      />"
}
~~~

**Result 21**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.js",
 "old": "pending={pending}",
 "new": "loading={loading}",
 "replace_all": true
}
~~~

**Result 22**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.js (4 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.js",
 "old": "pendingIndicator=",
 "new": "loadingIndicator="
}
~~~

**Result 23**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.js",
 "old": "pendingPosition=",
 "new": "loadingPosition=",
 "replace_all": true
}
~~~

**Result 24**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.js (2 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.tsx",
 "old": "  const [pending, setPending] = React.useState(false);\n  function handleClick() {\n    setPending(true);",
 "new": "  const [loading, setLoading] = React.useState(false);\n  function handleClick() {\n    setLoading(true);"
}
~~~

**Result 25**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.tsx (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.tsx",
 "old": "            checked={pending}\n            onChange={() => setPending(!pending)}\n            name=\"pending\"\n            color=\"primary\"\n          />\n        }\n        label=\"Pending\"\n      />",
 "new": "            checked={loading}\n            onChange={() => setLoading(!loading)}\n            name=\"loading\"\n            color=\"primary\"\n          />\n        }\n        label=\"Loading\"\n      />"
}
~~~

**Result 26**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.tsx (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.tsx",
 "old": "pending={pending}",
 "new": "loading={loading}",
 "replace_all": true
}
~~~

**Result 27**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.tsx (4 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.tsx",
 "old": "pendingIndicator=",
 "new": "loadingIndicator="
}
~~~

**Result 28**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.tsx (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "docs/src/pages/components/buttons/LoadingButtonsTransition.tsx",
 "old": "pendingPosition=",
 "new": "loadingPosition=",
 "replace_all": true
}
~~~

**Result 29**

~~~
Edited docs/src/pages/components/buttons/LoadingButtonsTransition.tsx (2 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js 2>&1 | tail -60",
 "timeout_s": 180
}
~~~

#### 31. bash

~~~
{
 "command": "cd /testbed; F=$(git diff --name-only | grep -E \"oading|buttons.md\"); echo \"$F\"; npx prettier --check $F; npx eslint --ext .js,.ts,.tsx $(echo \"$F\" | grep -E \"\\.(js|tsx|ts)$\") 2>&1 | tail -30; grep -n -i pending $F; diff docs/src/pages/components/buttons/LoadingButtons.{js,tsx} && diff docs/src/pages/components/buttons/LoadingButtonsTransition.{js,tsx} && echo same; grep -n '\"typescript\"' packages/material-ui-lab/package.json docs/package.json",
 "timeout_s": 300
}
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed/packages/material-ui-lab; npx tsc -p tsconfig.json --noEmit > /tmp/lab.txt 2>&1; echo \"exit $?\"; wc -l /tmp/lab.txt; grep -i \"loadingbutton\" /tmp/lab.txt; head -8 /tmp/lab.txt | cut -c1-250",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 4.0s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․

  18 passing (568ms)


~~~

**Result 31**

~~~
exit code 0, 7.5s
docs/pages/api-docs/loading-button.json
docs/src/pages/components/buttons/LoadingButtons.js
docs/src/pages/components/buttons/LoadingButtons.tsx
docs/src/pages/components/buttons/LoadingButtonsTransition.js
docs/src/pages/components/buttons/LoadingButtonsTransition.tsx
docs/src/pages/components/buttons/buttons.md
docs/translations/api-docs/loading-button/loading-button.json
packages/material-ui-lab/src/LoadingButton/LoadingButton.d.ts
packages/material-ui-lab/src/LoadingButton/LoadingButton.js
packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js
Checking formatting...
All matched files use Prettier code style!
same
packages/material-ui-lab/package.json:36:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json"
docs/package.json:16:    "typescript": "tsc -p tsconfig.json && tsc -p scripts/tsconfig.json",

~~~

**Result 32**

~~~
exit code 0, 14.4s
exit 2
58 /tmp/lab.txt
src/CalendarPicker/CalendarPicker.test.tsx(15,40): error TS2419: Types of construct signatures are incompatible.
  Type 'new ({ locale, formats, }?: { formats?: Partial<DateIOFormats<string>> | undefined; locale?: Locale | undefined; } | undefined) => DateFnsUtils' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
    Type 'DateFnsUtils' is missing the following properties from type 'IUtils<unknown>': yearFormat, yearMonthFormat, dateTime12hFormat, dateTime24hFormat, and 12 more.
src/ClockPicker/ClockPicker.test.tsx(12,29): error TS2322: Type 'typeof AdapterClassToUse' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
src/DatePicker/DatePickerToolbar.tsx(48,20): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DatePicker/DatePickerToolbar.tsx(62,28): error TS2339: Property 'getCurrentLocaleCode' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DatePicker/shared.ts(20,26): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DatePicker/shared.ts(27,26): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?

~~~

**Assistant**

~~~
The tests, lint and formatting checks pass. The remaining lab type errors are all in the date pickers. I'll check the types in the demos too.
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; grep -oE \"^[^(]+\\(\" /tmp/lab.txt | sort | uniq -c; cd docs; npx tsc -p tsconfig.json --noEmit > /tmp/docs.txt 2>&1; echo \"exit $?\"; wc -l < /tmp/docs.txt; grep -iE \"LoadingButton|components/buttons\" /tmp/docs.txt; cd ..; git status --short",
 "timeout_s": 900
}
~~~

**Result 33**

~~~
exit code 0, 28.9s
      2   Type 'new (
      1 src/CalendarPicker/CalendarPicker.test.tsx(
      1 src/ClockPicker/ClockPicker.test.tsx(
      2 src/DatePicker/DatePickerToolbar.tsx(
      3 src/DatePicker/shared.ts(
      1 src/DateRangePicker/DateRangePicker.tsx(
      4 src/DateRangePicker/DateRangePickerToolbar.tsx(
      1 src/DateRangePicker/DateRangePickerView.tsx(
      2 src/DateRangePicker/date-range-manager.test.ts(
      1 src/DateRangePickerDay/DateRangePickerDay.test.tsx(
      4 src/DateTimePicker/DateTimePicker.tsx(
      1 src/DateTimePicker/DateTimePickerToolbar.tsx(
      1 src/DesktopDateRangePicker/DesktopDateRangePicker.tsx(
      1 src/LocalizationProvider/LocalizationProvider.tsx(
      1 src/MobileDateRangePicker/MobileDateRangePicker.tsx(
      1 src/MonthPicker/MonthPicker.test.tsx(
      2 src/PickersDay/PickersDay.tsx(
      1 src/StaticDateRangePicker/StaticDateRangePicker.tsx(
      4 src/TimePicker/TimePicker.tsx(
      1 src/YearPicker/YearPicker.test.tsx(
     12 src/internal/pickers/date-utils.test.ts(
      1 src/internal/pickers/date-utils.ts(
      1 src/internal/pickers/hooks/useMaskedInput.tsx(
      2 src/internal/pickers/test-utils.tsx(
      1 src/internal/pickers/text-field-helper.test.ts(
      4 src/internal/pickers/text-field-helper.ts(
exit 2
67
 M docs/pages/api-docs/loading-button.json
 M docs/src/pages/components/buttons/LoadingButtons.js
 M docs/src/pages/components/buttons/LoadingButtons.tsx
 M docs/src/pages/components/buttons/LoadingButtonsTransition.js
 M docs/src/pages/components/buttons/LoadingButtonsTransition.tsx
 M docs/src/pages/components/buttons/buttons.md
 M docs/translations/api-docs/loading-button/loading-button.json
 M package.json
 M packages/material-ui-lab/src/LoadingButton/LoadingButton.d.ts
 M packages/material-ui-lab/src/LoadingButton/LoadingButton.js
 M packages/material-ui-lab/src/LoadingButton/LoadingButton.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`LoadingButton` now uses `loading` instead of `pending`, matching `Autocomplete`. I renamed the related props and style classes too, so no `pending` naming is left in the component.

| | Before | After |
|---|---|---|
| Props | `pending`, `pendingIndicator`, `pendingPosition` | `loading`, `loadingIndicator`, `loadingPosition` |
| Classes | `pending`, `pendingIndicator` and its `Center`/`Start`/`End` variants, `endIconPendingEnd`, `startIconPendingStart`, `labelPendingCenter` | the same names with `loading`/`Loading` |

**Breaking change:** there is no alias or deprecation warning for the old names. The component is still in the alpha lab package, where other recent renames were done the same way. For the release notes:

```diff
-<LoadingButton pending pendingIndicator="Pending..." pendingPosition="end" />
+<LoadingButton loading loadingIndicator="Pending..." loadingPosition="end" />
```

**What changed:** the runtime code, the `.d.ts` types, the prop warning messages, the button demos, the `buttons.md` page and the English API docs. I edited the generated API docs by hand and didn't run the `proptypes` or `docs:api` generators.

**Translations:** I left the translated docs alone because the project updates them through its "Sync translations" commits. Until the next sync, the translated API pages will have no descriptions for the renamed props.

**Checks:** all 18 tests in the `LoadingButton` test file pass, including new ones for defaults, indicator position and the warnings. ESLint and Prettier are clean on the changed files. Type-checking the lab and docs packages still reports errors, but none are in `LoadingButton` or the button demos. The lab ones are all in the date and time picker code, which I didn't touch.
~~~

Session completed.
