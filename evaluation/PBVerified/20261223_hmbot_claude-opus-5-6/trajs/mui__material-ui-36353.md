# mui__material-ui-36353

Local evaluation result: resolved.

Submitted patch SHA-256: `f99c6dca98d7e94fe3ff499d82d6ed62a683ea90710e3482562c93530ce0ff67`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; ls packages; cat packages/mui-material/src/DialogTitle/DialogTitle.js packages/mui-material/src/DialogTitle/*.test.js packages/mui-material/src/DialogTitle/DialogTitle.d.ts packages/mui-material/src/Dialog/DialogContext*; grep -rln "DialogTitle" packages --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build | head -40
~~~

**Result 1**

~~~
exit code 0, 0.4s
d57bd96cfc [test] Remove duplicate `combobox` role queries in Autocomplete tests (#36394)
f380432a99 Revert "Bump rimraf to ^4.1.3" (#36420)
db9df8734d [website] Clarify redistribution
api-docs-builder
docs-utilities
eslint-plugin-material-ui
feedback
markdown
markdownlint-rule-mui
mui-base
mui-codemod
mui-core-downloads-tracker
mui-docs
mui-envinfo
mui-icons-material
mui-joy
mui-lab
mui-material
mui-material-next
mui-private-theming
mui-styled-engine
mui-styled-engine-sc
mui-styles
mui-system
mui-types
mui-utils
netlify-plugin-cache-docs
typescript-to-proptypes
waterfall
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import Typography from '../Typography';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import { getDialogTitleUtilityClass } from './dialogTitleClasses';
import DialogContext from '../Dialog/DialogContext';

const useUtilityClasses = (ownerState) => {
  const { classes } = ownerState;

  const slots = {
    root: ['root'],
  };

  return composeClasses(slots, getDialogTitleUtilityClass, classes);
};

const DialogTitleRoot = styled(Typography, {
  name: 'MuiDialogTitle',
  slot: 'Root',
  overridesResolver: (props, styles) => styles.root,
})({
  padding: '16px 24px',
  flex: '0 0 auto',
});

const DialogTitle = React.forwardRef(function DialogTitle(inProps, ref) {
  const props = useThemeProps({
    props: inProps,
    name: 'MuiDialogTitle',
  });

  const { className, id: idProp, ...other } = props;
  const ownerState = props;
  const classes = useUtilityClasses(ownerState);

  const { titleId: id = idProp } = React.useContext(DialogContext);

  return (
    <DialogTitleRoot
      component="h2"
      className={clsx(classes.root, className)}
      ownerState={ownerState}
      ref={ref}
      variant="h6"
      id={id}
      {...other}
    />
  );
});

DialogTitle.propTypes /* remove-proptypes */ = {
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
   * @ignore
   */
  id: PropTypes.string,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default DialogTitle;
import * as React from 'react';
import { describeConformance, createRenderer } from 'test/utils';
import DialogTitle, { dialogTitleClasses as classes } from '@mui/material/DialogTitle';

describe('<DialogTitle />', () => {
  const { render } = createRenderer();

  describeConformance(<DialogTitle>foo</DialogTitle>, () => ({
    classes,
    inheritComponent: 'h2',
    render,
    muiName: 'MuiDialogTitle',
    refInstanceof: window.HTMLHeadingElement,
    testVariantProps: { 'data-color': 'red' },
    skip: ['componentProp', 'componentsProp'],
  }));

  it('should render JSX children', () => {
    const children = <span data-testid="test-children" />;
    const { getByTestId } = render(<DialogTitle>{children}</DialogTitle>);

    getByTestId('test-children');
  });

  it('should render string children as given string', () => {
    const children = 'Hello';
    const { getByText } = render(<DialogTitle>{children}</DialogTitle>);

    getByText('Hello');
  });
});
import * as React from 'react';
import { SxProps } from '@mui/system';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';
import { Theme } from '../styles';
import { TypographyTypeMap } from '../Typography';
import { DialogTitleClasses } from './dialogTitleClasses';

export interface DialogTitleTypeMap<
  P = {},
  D extends React.ElementType = TypographyTypeMap['defaultComponent'],
> {
  props: P & {
    /**
     * The content of the component.
     */
    children?: React.ReactNode;
    /**
     * Override or extend the styles applied to the component.
     */
    classes?: Partial<DialogTitleClasses>;
    /**
     * The system prop that allows defining system overrides as well as additional CSS styles.
     */
    sx?: SxProps<Theme>;
  } & Omit<TypographyTypeMap['props'], 'classes'>;
  defaultComponent: D;
}

/**
 *
 * Demos:
 *
 * - [Dialog](https://mui.com/material-ui/react-dialog/)
 *
 * API:
 *
 * - [DialogTitle API](https://mui.com/material-ui/api/dialog-title/)
 */
declare const DialogTitle: OverridableComponent<DialogTitleTypeMap>;

export type DialogTitleProps<
  D extends React.ElementType = DialogTitleTypeMap['defaultComponent'],
  P = { component?: React.ElementType },
> = OverrideProps<DialogTitleTypeMap<P, D>, D>;

export default DialogTitle;
import * as React from 'react';

interface DialogContextValue {
  titleId?: string;
}

const DialogContext = React.createContext<DialogContextValue>({});

if (process.env.NODE_ENV !== 'production') {
  DialogContext.displayName = 'DialogContext';
}

export default DialogContext;
packages/mui-codemod/src/v1.0.0/import-path.js
packages/mui-codemod/src/v1.0.0/import-path.test/expected.js
packages/mui-codemod/src/v1.0.0/import-path.test/actual.js
packages/mui-codemod/src/v4.0.0/optimal-imports.test/expected.js
packages/mui-codemod/src/v4.0.0/optimal-imports.test/actual.js
packages/mui-codemod/src/v4.0.0/top-level-imports.test/expected.js
packages/mui-codemod/src/v4.0.0/top-level-imports.test/actual.js
packages/mui-codemod/src/v5.0.0/dialog-title-props.test/expected.js
packages/mui-codemod/src/v5.0.0/dialog-title-props.test/actual.js
packages/mui-codemod/src/v5.0.0/preset-safe.js
packages/mui-codemod/src/v5.0.0/preset-safe.test/expected.js
packages/mui-codemod/src/v5.0.0/preset-safe.test/actual.js
packages/mui-codemod/src/v5.0.0/top-level-imports.test/expected.js
packages/mui-codemod/src/v5.0.0/top-level-imports.test/actual.js
packages/mui-codemod/src/v5.0.0/dialog-title-props.js
packages/mui-material/src/index.d.ts
packages/mui-material/src/DialogContent/DialogContent.js
packages/mui-material/src/index.js
packages/mui-material/src/DialogTitle/DialogTitle.js
packages/mui-material/src/DialogTitle/dialogTitleClasses.ts
packages/mui-material/src/DialogTitle/index.d.ts
packages/mui-material/src/DialogTitle/index.js
packages/mui-material/src/DialogTitle/DialogTitle.spec.tsx
packages/mui-material/src/DialogTitle/DialogTitle.d.ts
packages/mui-material/src/DialogTitle/DialogTitle.test.js
packages/mui-material/src/styles/props.d.ts
packages/mui-material/src/styles/overrides.d.ts
packages/mui-material/src/styles/components.d.ts
packages/mui-material/test/typescript/index.spec.tsx
packages/mui-material/test/typescript/components.spec.tsx
packages/mui-material/test/integration/DialogIntegration.test.js

~~~

#### 2. bash

~~~
cd /testbed; cat packages/mui-material/src/Dialog/Dialog.js | sed -n 150,300p; grep -n "labelledby\|titleId" -r packages/*/src --include=Dialog* --include=ModalDialog* ; grep -n '"test\|"typescript\|"proptypes\|"docs:api' package.json; cat docs/pages/material-ui/api/dialog-title.json
~~~

**Result 2**

~~~
exit code 0, 0.2s
    maxWidth: '100%',
    height: '100%',
    maxHeight: 'none',
    borderRadius: 0,
    [`&.${dialogClasses.paperScrollBody}`]: {
      margin: 0,
      maxWidth: '100%',
    },
  }),
}));

/**
 * Dialogs are overlaid modal paper based components with a backdrop.
 */
const Dialog = React.forwardRef(function Dialog(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiDialog' });
  const theme = useTheme();
  const defaultTransitionDuration = {
    enter: theme.transitions.duration.enteringScreen,
    exit: theme.transitions.duration.leavingScreen,
  };

  const {
    'aria-describedby': ariaDescribedby,
    'aria-labelledby': ariaLabelledbyProp,
    BackdropComponent,
    BackdropProps,
    children,
    className,
    disableEscapeKeyDown = false,
    fullScreen = false,
    fullWidth = false,
    maxWidth = 'sm',
    onBackdropClick,
    onClose,
    open,
    PaperComponent = Paper,
    PaperProps = {},
    scroll = 'paper',
    TransitionComponent = Fade,
    transitionDuration = defaultTransitionDuration,
    TransitionProps,
    ...other
  } = props;

  const ownerState = {
    ...props,
    disableEscapeKeyDown,
    fullScreen,
    fullWidth,
    maxWidth,
    scroll,
  };

  const classes = useUtilityClasses(ownerState);

  const backdropClick = React.useRef();
  const handleMouseDown = (event) => {
    // We don't want to close the dialog when clicking the dialog content.
    // Make sure the event starts and ends on the same DOM element.
    backdropClick.current = event.target === event.currentTarget;
  };
  const handleBackdropClick = (event) => {
    // Ignore the events not coming from the "backdrop".
    if (!backdropClick.current) {
      return;
    }

    backdropClick.current = null;

    if (onBackdropClick) {
      onBackdropClick(event);
    }

    if (onClose) {
      onClose(event, 'backdropClick');
    }
  };

  const ariaLabelledby = useId(ariaLabelledbyProp);
  const dialogContextValue = React.useMemo(() => {
    return { titleId: ariaLabelledby };
  }, [ariaLabelledby]);

  return (
    <DialogRoot
      className={clsx(classes.root, className)}
      closeAfterTransition
      components={{ Backdrop: DialogBackdrop }}
      componentsProps={{
        backdrop: {
          transitionDuration,
          as: BackdropComponent,
          ...BackdropProps,
        },
      }}
      disableEscapeKeyDown={disableEscapeKeyDown}
      onClose={onClose}
      open={open}
      ref={ref}
      onClick={handleBackdropClick}
      ownerState={ownerState}
      {...other}
    >
      <TransitionComponent
        appear
        in={open}
        timeout={transitionDuration}
        role="presentation"
        {...TransitionProps}
      >
        {/* roles are applied via cloneElement from TransitionComponent */}
        {/* roles needs to be applied on the immediate child of Modal or it'll inject one */}
        <DialogContainer
          className={clsx(classes.container)}
          onMouseDown={handleMouseDown}
          ownerState={ownerState}
        >
          <DialogPaper
            as={PaperComponent}
            elevation={24}
            role="dialog"
            aria-describedby={ariaDescribedby}
            aria-labelledby={ariaLabelledby}
            {...PaperProps}
            className={clsx(classes.paper, PaperProps.className)}
            ownerState={ownerState}
          >
            <DialogContext.Provider value={dialogContextValue}>{children}</DialogContext.Provider>
          </DialogPaper>
        </DialogContainer>
      </TransitionComponent>
    </DialogRoot>
  );
});

Dialog.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The id(s) of the element(s) that describe the dialog.
   */
  'aria-describedby': PropTypes.string,
  /**
   * The id(s) of the element(s) that label the dialog.
   */
  'aria-labelledby': PropTypes.string,
  /**
   * A backdrop component. This prop enables custom backdrop rendering.
packages/mui-joy/src/ModalDialog/ModalDialog.tsx:95:  [`& [id="${ownerState['aria-labelledby']}"]`]: {
packages/mui-material/src/DialogTitle/DialogTitle.js:40:  const { titleId: id = idProp } = React.useContext(DialogContext);
packages/mui-material/src/Dialog/DialogContext.ts:4:  titleId?: string;
packages/mui-material/src/Dialog/Dialog.js:174:    'aria-labelledby': ariaLabelledbyProp,
packages/mui-material/src/Dialog/Dialog.js:231:    return { titleId: ariaLabelledby };
packages/mui-material/src/Dialog/Dialog.js:273:            aria-labelledby={ariaLabelledby}
packages/mui-material/src/Dialog/Dialog.js:298:  'aria-labelledby': PropTypes.string,
packages/mui-material/src/Dialog/Dialog.d.ts:17:  'aria-labelledby'?: string;
packages/mui-material/src/Dialog/Dialog.test.js:289:        <Dialog open aria-labelledby="dialog-title">
packages/mui-material/src/Dialog/Dialog.test.js:296:      expect(dialog).to.have.attr('aria-labelledby', 'dialog-title');
packages/mui-material/src/Dialog/Dialog.test.js:297:      const label = document.getElementById(dialog.getAttribute('aria-labelledby'));
6:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
16:    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
17:    "docs:api:build": "ts-node ./packages/api-docs-builder/buildApi.ts",
48:    "test": "yarn lint && yarn typescript && yarn test:coverage",
49:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
50:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
52:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
53:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
54:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
55:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
56:    "test:e2e:server": "serve test/e2e",
57:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
58:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
59:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
60:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
61:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
62:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
63:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
64:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
65:    "test:regressions:server": "serve test/regressions",
66:    "test:umd": "node packages/mui-material/test/umd/run.js",
67:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
68:    "test:argos": "node ./scripts/pushArgos.mjs",
69:    "typescript": "lerna run --no-bail --parallel typescript",
70:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
201:    "typescript": "^4.9.5",
247:    "test"
{
  "props": {
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    }
  },
  "name": "DialogTitle",
  "styles": { "classes": ["root"], "globalClasses": {}, "name": "MuiDialogTitle" },
  "spread": true,
  "forwardsRefTo": "HTMLHeadingElement",
  "filename": "/packages/mui-material/src/DialogTitle/DialogTitle.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/material-ui/react-dialog/\">Dialog</a></li></ul>",
  "cssComponent": false
}

~~~

**Assistant**

~~~
The cause is clear: `titleId` from the context always beats the `id` prop. I'll write the tests first, and check for existing usages whose behaviour would change.
~~~

#### 3. edit

~~~
{
 "path": "packages/mui-material/src/DialogTitle/DialogTitle.test.js",
 "old": "    getByText('Hello');\n  });\n});",
 "new": "    getByText('Hello');\n  });\n\n  describe('prop: id', () => {\n    it('should apply the id attribute provided to the Dialog title', () => {\n      const { getByText } = render(\n        <Dialog open>\n          <DialogTitle id=\"custom-id\">title test</DialogTitle>\n        </Dialog>,\n      );\n\n      expect(getByText('title test')).to.have.attribute('id', 'custom-id');\n    });\n\n    it('should prefer its own id over the aria-labelledby of the Dialog', () => {\n      const { getByText, getByRole } = render(\n        <Dialog open aria-labelledby=\"dialog-title\">\n          <DialogTitle id=\"custom-id\">title test</DialogTitle>\n        </Dialog>,\n      );\n\n      expect(getByText('title test')).to.have.attribute('id', 'custom-id');\n      expect(getByRole('dialog')).to.have.attribute('aria-labelledby', 'dialog-title');\n    });\n\n    it('should fallback to the aria-labelledby from the Dialog', () => {\n      const { getByText } = render(\n        <Dialog open aria-labelledby=\"dialog-title\">\n          <DialogTitle>title test</DialogTitle>\n        </Dialog>,\n      );\n\n      expect(getByText('title test')).to.have.attribute('id', 'dialog-title');\n    });\n\n    it('should fallback to the generated id of the Dialog when the id is undefined', () => {\n      const { getByText, getByRole } = render(\n        <Dialog open>\n          <DialogTitle id={undefined}>title test</DialogTitle>\n        </Dialog>,\n      );\n\n      const { id } = getByText('title test');\n      expect(id).not.to.equal('');\n      expect(getByRole('dialog')).to.have.attribute('aria-labelledby', id);\n    });\n\n    it('should apply the id outside of a Dialog', () => {\n      const { getByText } = render(<DialogTitle id=\"custom-id\">title test</DialogTitle>);\n\n      expect(getByText('title test')).to.have.attribute('id', 'custom-id');\n    });\n  });\n});"
}
~~~

**Result 3**

~~~
Edited packages/mui-material/src/DialogTitle/DialogTitle.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "packages/mui-material/src/DialogTitle/DialogTitle.test.js",
 "old": "import * as React from 'react';\nimport { describeConformance, createRenderer } from 'test/utils';\n",
 "new": "import * as React from 'react';\nimport { expect } from 'chai';\nimport { describeConformance, createRenderer } from 'test/utils';\nimport Dialog from '@mui/material/Dialog';\n"
}
~~~

**Result 4**

~~~
Edited packages/mui-material/src/DialogTitle/DialogTitle.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
cd /testbed; grep -rnE "<DialogTitle[^>]* id=" docs/data docs/src docs/pages packages/*/src packages/*/test test --include=*.js --include=*.tsx --include=*.md --exclude-dir=node_modules | head -60; echo; grep -rnE "aria-labelledby=.*dialog" docs/data docs/src docs/pages test packages/*/test --include=*.js --include=*.tsx --include=*.md | head -40; echo; grep -rln "DialogContext\b" packages docs/data docs/src --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build; grep -rn " ?? " packages/mui-material/src --include=*.js | head -4
NODE_ENV=test npx mocha packages/mui-material/src/DialogTitle/DialogTitle.test.js 2>&1 | tail -60
~~~

**Result 5**

~~~
exit code 0, 10.9s
docs/data/material/components/dialogs/ResponsiveDialog.tsx:35:        <DialogTitle id="responsive-dialog-title">
docs/data/material/components/dialogs/DraggableDialog.tsx:44:        <DialogTitle style={{ cursor: 'move' }} id="draggable-dialog-title">
docs/data/material/components/dialogs/ScrollDialog.tsx:43:        <DialogTitle id="scroll-dialog-title">Subscribe</DialogTitle>
docs/data/material/components/dialogs/AlertDialog.js:31:        <DialogTitle id="alert-dialog-title">
docs/data/material/components/dialogs/ScrollDialog.js:43:        <DialogTitle id="scroll-dialog-title">Subscribe</DialogTitle>
docs/data/material/components/dialogs/AlertDialog.tsx:31:        <DialogTitle id="alert-dialog-title">
docs/data/material/components/dialogs/DraggableDialog.js:44:        <DialogTitle style={{ cursor: 'move' }} id="draggable-dialog-title">
docs/data/material/components/dialogs/ResponsiveDialog.js:35:        <DialogTitle id="responsive-dialog-title">
packages/mui-codemod/src/v5.0.0/preset-safe.test/expected.js:159:        <DialogTitle id="alert-dialog-title">{"Use Google's location service?"}</DialogTitle>
packages/mui-codemod/src/v5.0.0/preset-safe.test/actual.js:161:          <DialogTitle id="alert-dialog-title">{"Use Google's location service?"}</DialogTitle>
packages/mui-material/src/DialogTitle/DialogTitle.test.js:38:          <DialogTitle id="custom-id">title test</DialogTitle>
packages/mui-material/src/DialogTitle/DialogTitle.test.js:48:          <DialogTitle id="custom-id">title test</DialogTitle>
packages/mui-material/src/DialogTitle/DialogTitle.test.js:69:          <DialogTitle id={undefined}>title test</DialogTitle>
packages/mui-material/src/DialogTitle/DialogTitle.test.js:79:      const { getByText } = render(<DialogTitle id="custom-id">title test</DialogTitle>);
packages/mui-material/test/integration/DialogIntegration.test.js:23:        <DialogTitle id="dialog-title">Set backup account</DialogTitle>

docs/data/material/components/dialogs/ResponsiveDialog.tsx:33:        aria-labelledby="responsive-dialog-title"
docs/data/material/components/dialogs/DraggableDialog.tsx:42:        aria-labelledby="draggable-dialog-title"
docs/data/material/components/dialogs/ScrollDialog.tsx:40:        aria-labelledby="scroll-dialog-title"
docs/data/material/components/dialogs/AlertDialog.js:28:        aria-labelledby="alert-dialog-title"
docs/data/material/components/dialogs/CustomizedDialogs.tsx:68:        aria-labelledby="customized-dialog-title"
docs/data/material/components/dialogs/CustomizedDialogs.js:68:        aria-labelledby="customized-dialog-title"
docs/data/material/components/dialogs/ScrollDialog.js:40:        aria-labelledby="scroll-dialog-title"
docs/data/material/components/dialogs/AlertDialog.tsx:28:        aria-labelledby="alert-dialog-title"
docs/data/material/components/dialogs/DraggableDialog.js:42:        aria-labelledby="draggable-dialog-title"
docs/data/material/components/dialogs/ResponsiveDialog.js:33:        aria-labelledby="responsive-dialog-title"
docs/data/joy/components/modal/FadeModalDialog.js:39:              aria-labelledby="fade-modal-dialog-title"
docs/data/joy/components/modal/DialogVerticalScroll.js:33:          aria-labelledby="dialog-vertical-scroll-title"
docs/data/joy/components/modal/BasicModalDialog.js:26:          aria-labelledby="basic-modal-dialog-title"
docs/data/joy/components/modal/AlertDialogModal.js:27:          aria-labelledby="alert-dialog-modal-title"
packages/mui-material/test/integration/DialogIntegration.test.js:22:      <Dialog open aria-labelledby="dialog-title">

packages/mui-material/src/DialogTitle/DialogTitle.js
packages/mui-material/src/Dialog/DialogContext.ts
packages/mui-material/src/Dialog/Dialog.js
packages/mui-material/src/InputBase/InputBase.js:510:  inputProps = { ...inputProps, ...(slotProps.input ?? componentsProps.input) };
packages/mui-material/src/Alert/Alert.js:169:  const AlertCloseButton = slots.closeButton ?? components.CloseButton ?? IconButton;
packages/mui-material/src/Alert/Alert.js:170:  const AlertCloseIcon = slots.closeIcon ?? components.CloseIcon ?? CloseIcon;
packages/mui-material/src/Alert/Alert.js:172:  const closeButtonProps = slotProps.closeButton ?? componentsProps.closeButton;
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ........,,,,,!!...

  11 passing (396ms)
  5 pending
  2 failing

  1) <DialogTitle />
       prop: id
         should apply the id attribute provided to the Dialog title:

      AssertionError: expected h2#:r1:.MuiTypography-root.MuiTypography-h6.MuiDialogTitle-root.emotion-client-render-bdhsul-MuiTypography-root-MuiDialogTitle-root to have an attribute 'id' with the value 'custom-id', but the value was ':r1:'
      + expected - actual

      -:r1:
      +custom-id

      at Context.<anonymous> (packages/mui-material/src/DialogTitle/DialogTitle.test.js:42:47)
      at processImmediate (node:internal/timers:466:21)

  2) <DialogTitle />
       prop: id
         should prefer its own id over the aria-labelledby of the Dialog:

      AssertionError: expected h2#dialog-title.MuiTypography-root.MuiTypography-h6.MuiDialogTitle-root.emotion-client-render-bdhsul-MuiTypography-root-MuiDialogTitle-root to have an attribute 'id' with the value 'custom-id', but the value was 'dialog-title'
      + expected - actual

      -dialog-title
      +custom-id

      at Context.<anonymous> (packages/mui-material/src/DialogTitle/DialogTitle.test.js:52:47)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Exactly the two cases from the issue fail; the fallback cases already pass. The docs demos all pair `id` with a matching `aria-labelledby`, so they aren't affected.
~~~

#### 6. edit

~~~
{
 "path": "packages/mui-material/src/DialogTitle/DialogTitle.js",
 "old": "  const { titleId: id = idProp } = React.useContext(DialogContext);",
 "new": "  const { titleId } = React.useContext(DialogContext);"
}
~~~

**Result 6**

~~~
Edited packages/mui-material/src/DialogTitle/DialogTitle.js (1 replacement(s)).
~~~

#### 7. edit

~~~
{
 "path": "packages/mui-material/src/DialogTitle/DialogTitle.js",
 "old": "      id={id}",
 "new": "      id={idProp ?? titleId}"
}
~~~

**Result 7**

~~~
Edited packages/mui-material/src/DialogTitle/DialogTitle.js (1 replacement(s)).
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha 'packages/mui-material/src/Dialog*/*.test.js' packages/mui-material/test/integration/DialogIntegration.test.js 2>&1 | tail -30; npx eslint packages/mui-material/src/DialogTitle; npx prettier --check packages/mui-material/src/DialogTitle/*; (cd packages/mui-material && grep '\"typescript\"' package.json && time npx tsc -p tsconfig.json --noEmit | tail); git status --short",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 70.2s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ........,,,..............,,,......,,,,,.......,,,,,.....
  ..,,,.........,,,,,.......

  58 passing (1s)
  24 pending

Checking formatting...
All matched files use Prettier code style!
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../test/utils/createMount.tsx(88,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(106,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.

real	0m49.190s
user	1m1.090s
sys	0m1.674s
 M package.json
 M packages/mui-material/src/DialogTitle/DialogTitle.js
 M packages/mui-material/src/DialogTitle/DialogTitle.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
An `id` you pass to `<DialogTitle />` now ends up on the rendered element, whether or not the surrounding `Dialog` has an `aria-labelledby`.

**Cause:** `DialogTitle` always used the id it got from `Dialog` (its `aria-labelledby`, or a generated one). Your own `id` only applied outside a `Dialog`.

**Fix:** in `packages/mui-material/src/DialogTitle/DialogTitle.js`, your `id` now comes first and the `Dialog`'s id is the fallback. With no `id`, nothing changes: the title and the dialog are still linked automatically. No type changes were needed, since `id` was already accepted.

**Tests:** I added five cases to `DialogTitle.test.js`:
- a custom `id` without `aria-labelledby`
- a custom `id` with a different `aria-labelledby`
- the fallback to `aria-labelledby`
- the fallback to the generated id
- a title outside a `Dialog`

The first two failed before the fix. All the Dialog unit and integration tests now pass, and lint and formatting are clean. Type-checking `mui-material` reports three errors, all in files I didn't touch (`@types/react-dom` and `test/utils/createMount.tsx`). They look like a React types version mismatch.

**Accessibility side effect:** `Dialog` doesn't know about a custom title `id`. If you set one, pass the same value as `aria-labelledby` on the `Dialog`, as the docs demos already do. Otherwise the dialog points to an id that doesn't exist and loses its accessible name. Code that sets only the title `id` was linked automatically until now, so this may deserve a changelog note. Having `Dialog` pick up the title's `id` automatically would be a larger change, so I left it out.
~~~

Session completed.
