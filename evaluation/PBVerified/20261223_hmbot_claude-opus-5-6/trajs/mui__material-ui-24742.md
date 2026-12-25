# mui__material-ui-24742

Local evaluation result: unresolved.

Submitted patch SHA-256: `c953ba2bdc013a4dbdc42f2ddc4926461750e35a86f3e1447845330a6d63c931`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; P=$(find packages -path '*src/InputAdornment*' -not -path '*/node_modules/*'); echo "$P"; cat packages/material-ui/src/InputAdornment/InputAdornment.js packages/material-ui/src/InputAdornment/InputAdornment.test.js; grep -rln "InputAdornment" packages docs/src test --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build| head -60
~~~

**Result 1**

~~~
exit code 0, 0.7s
ee6dd6d2ee [website] Implement website's header (#24707)
1dfc67368d Bump @typescript-eslint/eslint-plugin from 4.13.0 to 4.14.1 (#24712)
ad2c196c9f [test] Avoid visual flakiness (#24737)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/InputAdornment
packages/material-ui/src/InputAdornment/index.d.ts
packages/material-ui/src/InputAdornment/InputAdornment.d.ts
packages/material-ui/src/InputAdornment/index.js
packages/material-ui/src/InputAdornment/InputAdornment.js
packages/material-ui/src/InputAdornment/InputAdornment.test.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import Typography from '../Typography';
import withStyles from '../styles/withStyles';
import FormControlContext, { useFormControl } from '../FormControl/FormControlContext';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    display: 'flex',
    height: '0.01em', // Fix IE11 flexbox alignment. To remove at some point.
    maxHeight: '2em',
    alignItems: 'center',
    whiteSpace: 'nowrap',
  },
  /* Styles applied to the root element if `variant="filled"`. */
  filled: {
    '&$positionStart:not($hiddenLabel)': {
      marginTop: 16,
    },
  },
  /* Styles applied to the root element if `position="start"`. */
  positionStart: {
    marginRight: 8,
  },
  /* Styles applied to the root element if `position="end"`. */
  positionEnd: {
    marginLeft: 8,
  },
  /* Styles applied to the root element if `disablePointerEvents={true}`. */
  disablePointerEvents: {
    pointerEvents: 'none',
  },
  /* Styles applied if the adornment is used inside <FormControl hiddenLabel />. */
  hiddenLabel: {},
  /* Styles applied if the adornment is used inside <FormControl size="small" />. */
  sizeSmall: {},
};

const InputAdornment = React.forwardRef(function InputAdornment(props, ref) {
  const {
    children,
    classes,
    className,
    component: Component = 'div',
    disablePointerEvents = false,
    disableTypography = false,
    position,
    variant: variantProp,
    ...other
  } = props;
  const muiFormControl = useFormControl() || {};

  let variant = variantProp;

  if (variantProp && muiFormControl.variant) {
    if (process.env.NODE_ENV !== 'production') {
      if (variantProp === muiFormControl.variant) {
        console.error(
          'Material-UI: The `InputAdornment` variant infers the variant prop ' +
            'you do not have to provide one.',
        );
      }
    }
  }

  if (muiFormControl && !variant) {
    variant = muiFormControl.variant;
  }

  return (
    <FormControlContext.Provider value={null}>
      <Component
        className={clsx(
          classes.root,
          {
            [classes.filled]: variant === 'filled',
            [classes.positionStart]: position === 'start',
            [classes.positionEnd]: position === 'end',
            [classes.disablePointerEvents]: disablePointerEvents,
            [classes.sizeSmall]: muiFormControl.size === 'small',
            [classes.hiddenLabel]: muiFormControl.hiddenLabel,
          },
          className,
        )}
        ref={ref}
        {...other}
      >
        {typeof children === 'string' && !disableTypography ? (
          <Typography color="textSecondary">{children}</Typography>
        ) : (
          children
        )}
      </Component>
    </FormControlContext.Provider>
  );
});

InputAdornment.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The content of the component, normally an `IconButton` or string.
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
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * Disable pointer events on the root.
   * This allows for the content of the adornment to focus the `input` on click.
   * @default false
   */
  disablePointerEvents: PropTypes.bool,
  /**
   * If children is a string then disable wrapping in a Typography component.
   * @default false
   */
  disableTypography: PropTypes.bool,
  /**
   * The position this adornment should appear relative to the `Input`.
   */
  position: PropTypes.oneOf(['end', 'start']),
  /**
   * The variant to use.
   * Note: If you are using the `TextField` component or the `FormControl` component
   * you do not have to set this manually.
   */
  variant: PropTypes.oneOf(['filled', 'outlined', 'standard']),
};

export default withStyles(styles, { name: 'MuiInputAdornment' })(InputAdornment);
import * as React from 'react';
import { expect } from 'chai';
import { getClasses, createMount, createClientRender, describeConformance } from 'test/utils';
import { typographyClasses } from '../Typography';
import InputAdornment from './InputAdornment';
import TextField from '../TextField';
import FormControl from '../FormControl';
import Input from '../Input';

describe('<InputAdornment />', () => {
  const mount = createMount();
  const render = createClientRender();
  let classes;

  before(() => {
    classes = getClasses(<InputAdornment position="start">foo</InputAdornment>);
  });

  describeConformance(<InputAdornment position="start">foo</InputAdornment>, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'span',
  }));

  it('should wrap text children in a Typography', () => {
    const { container } = render(<InputAdornment position="start">foo</InputAdornment>);
    const typography = container.querySelector(`.${typographyClasses.root}`);

    expect(typography).not.to.equal(null);
    expect(typography).to.have.text('foo');
  });

  it('should have the root and start class when position is start', () => {
    const { container } = render(<InputAdornment position="start">foo</InputAdornment>);
    const adornment = container.firstChild;

    expect(adornment).to.have.class(classes.root);
    expect(adornment).to.have.class(classes.positionStart);
  });

  it('should have the root and end class when position is end', () => {
    const { container } = render(<InputAdornment position="end">foo</InputAdornment>);
    const adornment = container.firstChild;

    expect(adornment).to.have.class(classes.root);
    expect(adornment).to.have.class(classes.positionEnd);
  });

  describe('prop: variant', () => {
    it("should inherit the TextField's variant", () => {
      const { getByTestId } = render(
        <TextField
          fullWidth
          placeholder="Search"
          label="Search"
          variant="filled"
          InputProps={{
            startAdornment: (
              <InputAdornment data-testid="InputAdornment" position="start">
                foo
              </InputAdornment>
            ),
          }}
        />,
      );
      const adornment = getByTestId('InputAdornment');

      expect(adornment).to.have.class(classes.root);
      expect(adornment).to.have.class(classes.positionStart);
      expect(adornment).to.have.class(classes.filled);
    });

    it("should inherit the FormControl's variant", () => {
      const { getByTestId } = render(
        <FormControl variant="filled">
          <InputAdornment data-testid="InputAdornment" position="start">
            foo
          </InputAdornment>
        </FormControl>,
      );
      const adornment = getByTestId('InputAdornment');

      expect(adornment).to.have.class(classes.root);
      expect(adornment).to.have.class(classes.positionStart);
      expect(adornment).to.have.class(classes.filled);
    });

    it('should override the inherited variant', () => {
      const { getByTestId } = render(
        <TextField
          fullWidth
          placeholder="Search"
          label="Search"
          variant="filled"
          InputProps={{
            startAdornment: (
              <InputAdornment data-testid="InputAdornment" variant="standard" position="start">
                foo
              </InputAdornment>
            ),
          }}
        />,
      );
      const adornment = getByTestId('InputAdornment');

      expect(adornment).to.have.class(classes.root);
      expect(adornment).to.have.class(classes.positionStart);
      expect(adornment).not.to.have.class(classes.filled);
    });

    it('should have the filled root and class when variant is filled', () => {
      const { container } = render(
        <InputAdornment variant="filled" position="start">
          foo
        </InputAdornment>,
      );
      const adornment = container.firstChild;

      expect(adornment).to.have.class(classes.root);
      expect(adornment).to.have.class(classes.positionStart);
      expect(adornment).to.have.class(classes.filled);
    });

    it('should warn if the variant supplied is equal to the variant inferred', () => {
      expect(() => {
        render(
          <FormControl variant="filled">
            <Input
              startAdornment={
                <InputAdornment variant="filled" position="start">
                  foo
                </InputAdornment>
              }
            />
          </FormControl>,
        );
      }).toErrorDev(
        'Material-UI: The `InputAdornment` variant infers the variant ' +
          'prop you do not have to provide one.',
      );
    });
  });

  it('should have the disabled pointer events class when disabledPointerEvents true', () => {
    const { container } = render(
      <InputAdornment disablePointerEvents position="start">
        foo
      </InputAdornment>,
    );
    const adornment = container.firstChild;

    expect(adornment).to.have.class(classes.disablePointerEvents);
  });

  it('should not wrap text children in a Typography when disableTypography true', () => {
    const { container } = render(
      <InputAdornment disableTypography position="start">
        foo
      </InputAdornment>,
    );

    expect(container.querySelector(`.${typographyClasses.root}`)).to.equal(null);
  });

  it('should render children', () => {
    const { container } = render(
      <InputAdornment position="start">
        <div>foo</div>
      </InputAdornment>,
    );
    const adornment = container.firstChild;

    expect(adornment.firstChild).to.have.property('nodeName', 'DIV');
  });

  it('applies a size small class inside <FormControl size="small" />', () => {
    const { getByTestId } = render(
      <FormControl size="small">
        <InputAdornment data-testid="root">$</InputAdornment>
      </FormControl>,
    );

    expect(getByTestId('root')).to.have.class(classes.sizeSmall);
  });

  it('applies a hiddenLabel class inside <FormControl hiddenLabel />', () => {
    const { getByTestId } = render(
      <FormControl hiddenLabel>
        <InputAdornment data-testid="root">$</InputAdornment>
      </FormControl>,
    );

    expect(getByTestId('root')).to.have.class(classes.hiddenLabel);
  });
});
packages/material-ui-lab/src/StaticTimePicker/StaticTimePicker.tsx
packages/material-ui-lab/src/DesktopDateRangePicker/DesktopDateRangePicker.tsx
packages/material-ui-lab/src/MobileDateRangePicker/MobileDateRangePicker.tsx
packages/material-ui-lab/src/DesktopDateTimePicker/DesktopDateTimePicker.tsx
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx
packages/material-ui-lab/src/internal/pickers/hooks/useMaskedInput.tsx
packages/material-ui-lab/src/internal/pickers/PureDateInput.tsx
packages/material-ui-lab/src/MobileTimePicker/MobileTimePicker.tsx
packages/material-ui-lab/src/DatePicker/DatePicker.tsx
packages/material-ui-lab/src/MobileDateTimePicker/MobileDateTimePicker.tsx
packages/material-ui-lab/src/DateRangePicker/DateRangePicker.tsx
packages/material-ui-lab/src/StaticDatePicker/StaticDatePicker.tsx
packages/material-ui-lab/src/DesktopTimePicker/DesktopTimePicker.tsx
packages/material-ui-lab/src/StaticDateRangePicker/StaticDateRangePicker.tsx
packages/material-ui-lab/src/StaticDateTimePicker/StaticDateTimePicker.tsx
packages/material-ui-lab/src/DesktopDatePicker/DesktopDatePicker.test.tsx
packages/material-ui-lab/src/DesktopDatePicker/DesktopDatePicker.tsx
packages/material-ui-lab/src/DateTimePicker/DateTimePicker.tsx
packages/material-ui-lab/src/MobileDatePicker/MobileDatePicker.tsx
packages/material-ui-lab/src/TimePicker/TimePicker.tsx
packages/material-ui/src/index.d.ts
packages/material-ui/src/InputBase/InputBase.d.ts
packages/material-ui/src/InputBase/InputBase.js
packages/material-ui/src/InputBase/InputBase.test.js
packages/material-ui/src/InputAdornment/index.d.ts
packages/material-ui/src/InputAdornment/InputAdornment.d.ts
packages/material-ui/src/InputAdornment/index.js
packages/material-ui/src/InputAdornment/InputAdornment.js
packages/material-ui/src/InputAdornment/InputAdornment.test.js
packages/material-ui/src/index.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/styles/components.d.ts
packages/material-ui/src/OutlinedInput/OutlinedInput.js
packages/material-ui/src/FilledInput/FilledInput.js
packages/material-ui/src/Input/Input.js
packages/material-ui/test/typescript/components.spec.tsx
docs/src/pages/components/text-fields/InputAdornments.tsx
docs/src/pages/components/text-fields/InputWithIcon.js
docs/src/pages/components/text-fields/InputAdornments.js
docs/src/pages/components/text-fields/InputWithIcon.tsx

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- packages/material-ui/src/InputAdornment; grep -rn "8203\|200B\|200b\|zero-width\|zero width" packages/*/src docs/src test --include=*.js --include=*.ts --include=*.tsx | head -30; grep -n '"test\|"typescript\|"t"' package.json; cat packages/material-ui/src/InputLabel/InputLabel.js | head -90
~~~

**Result 2**

~~~
exit code 0, 0.3s
227f5f1fa9 [docs] Misc API fixes (#24357)
259253daff [Typography] Migrate styles to Emotion (#23841)
e9f3d28eff [TextField] Add size prop for outlined and filled input (#23832)
407d2bbf10 [docs] Fix few propTypes in Inputs (#23331)
661adf79d8 [CHANGELOG] Prepare v5.0.0-alpha.12 (#22977)
d9ca53dcdc [docs] Include default values in IntelliSense (#22447)
afac5cd043 [docs] Add IntelliSense for each class in the `classes` prop (#22312)
400f8a6401 [core] Change children to be optional (#22134)
packages/material-ui-utils/src/exactProp.ts:6:const specialProperty = 'exact-prop: \u200b';
packages/material-ui/src/FormHelperText/FormHelperText.js:115:        // notranslate needed while Google Translate will not fix zero-width space issue
packages/material-ui/src/FormHelperText/FormHelperText.js:117:        <span className="notranslate" dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
packages/material-ui/src/OutlinedInput/NotchedOutline.js:101:            // notranslate needed while Google Translate will not fix zero-width space issue
packages/material-ui/src/OutlinedInput/NotchedOutline.js:103:            <span className="notranslate" dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
packages/material-ui/src/OutlinedInput/NotchedOutline.js:134:        {/* notranslate needed while Google Translate will not fix zero-width space issue */}
packages/material-ui/src/OutlinedInput/NotchedOutline.js:136:        <span className="notranslate" dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
packages/material-ui/src/Select/SelectInput.js:393:          // notranslate needed while Google Translate will not fix zero-width space issue
packages/material-ui/src/Select/SelectInput.js:395:          <span className="notranslate" dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
docs/src/modules/utils/parseMarkdown.js:168:      const displayText = headingText.replace(/([^\s]\()/g, '$1&#8203;');
docs/src/modules/utils/parseMarkdown.test.js:129:              text: 'responsiveFontSizes(&#8203;theme, options) =&gt; theme',
docs/src/modules/utils/parseMarkdown.test.js:134:              text: 'createMuiTheme(&#8203;options, ...args) =&gt; theme',
docs/src/modules/branding/icons/Help.js:6:    d="m10 0c-4.4064334 0-8 3.5935666-8 8 0 4.067304 3.0633895 7.436276 7 7.931641v2.068359h-9v2h20v-2h-9v-2.068359c3.93661-.495365 7-3.864337 7-7.931641 0-4.4064334-3.593567-8-8-8zm0 2c1.644742 0 3.129502.6551535 4.210938 1.71875l-1.425782 1.4257812c-.722289-.7047366-1.704351-1.1445312-2.785156-1.1445312-1.098647 0-2.0988806.4504431-2.8242188 1.1757812l-1.4238281-1.4238281c1.0843059-1.0843058 2.5852699-1.7519531 4.2480469-1.7519531zm0 4c1.116414 0 2 .8835859 2 2 0 1.116414-.883586 2-2 2s-2-.883586-2-2c0-1.1164141.883586-2 2-2zm-2.8242188 4.824219c.7253382.725338 1.7255718 1.175781 2.8242188 1.175781 1.055116 0 2.013232-.422226 2.730469-1.097656l1.427734 1.427734c-1.076847 1.033953-2.539489 1.669922-4.158203 1.669922-1.662777 0-3.163741-.667647-4.2480469-1.751953z"
docs/src/modules/branding/icons/Finance.js:6:    d="m11.125.88085938-7.0625 2.70898442-2.9609375 3.6855468c-.713.888-1.1015625 1.9928594-1.1015625 3.1308594v3.59375c0 1.305084.8436639 2.406719 2.0097656 2.818359-.0018316.060826-.0097656.120379-.0097656.181641 0 3.309 2.691 6 6 6s6-2.691 6-6c0-.601761-.094135-1.1802-.259766-1.728516l.705078-.505859c.412-.296 2.338282-2.036375 2.488282-2.609375s1.066406-3.06825 1.066406-6.15625v-.5351562zm-2.503906 7.11914062c.37975-.007375.761781.0862031 1.113281.2832031.589.33 1.152625 1.0727969 1.265625 1.7167969v1.613281l-.123047.123047-1.517578 1.517578-.658203.658203c-.935.935-.935 2.451719 0 3.386719l1.005859.869141 2.25586-1.621094c.017122.149421.037109.299.037109.453125 0 2.206-1.794 4-4 4s-4-1.794-4-4c0-1.752 1.1399375-3.227578 2.7109375-3.767578.166-.259.3491715-.509328.5761715-.736328l1.449219-1.447266c-.242-.029-.487328-.048828-.736328-.048828-1.5379444 0-2.9371807.586541-4 1.541016v-1.417969c.514-.468 2.9664844-2.4568751 3.521484-2.7968751.3425-.2095.71986-.3187969 1.09961-.3261719z"
43:    "t": "node test/cli.js",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
49:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
50:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
51:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
52:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
53:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
54:    "test:regressions:server": "serve test/regressions",
55:    "test:umd": "node packages/material-ui/test/umd/run.js",
56:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
57:    "test:watch": "yarn test:unit --watch",
58:    "test:argos": "node ./scripts/pushArgos.js",
59:    "typescript": "lerna run --no-bail --parallel typescript"
172:    "typescript": "^4.1.2",
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import formControlState from '../FormControl/formControlState';
import useFormControl from '../FormControl/useFormControl';
import withStyles from '../styles/withStyles';
import FormLabel from '../FormLabel';

export const styles = (theme) => ({
  /* Styles applied to the root element. */
  root: {
    display: 'block',
    transformOrigin: 'top left',
  },
  /* Pseudo-class applied to the root element if `focused={true}`. */
  focused: {},
  /* Pseudo-class applied to the root element if `disabled={true}`. */
  disabled: {},
  /* Pseudo-class applied to the root element if `error={true}`. */
  error: {},
  /* Pseudo-class applied to the root element if `required={true}`. */
  required: {},
  /* Pseudo-class applied to the asterisk element. */
  asterisk: {},
  /* Styles applied to the root element if the component is a descendant of `FormControl`. */
  formControl: {
    position: 'absolute',
    left: 0,
    top: 0,
    // slight alteration to spec spacing to match visual spec result
    transform: 'translate(0, 24px) scale(1)',
  },
  /* Styles applied to the root element if `size="small"`. */
  sizeSmall: {
    // Compensation for the `Input.inputSizeSmall` style.
    transform: 'translate(0, 21px) scale(1)',
  },
  /* Styles applied to the input element if `shrink={true}`. */
  shrink: {
    transform: 'translate(0, 1.5px) scale(0.75)',
    transformOrigin: 'top left',
  },
  /* Styles applied to the input element unless `disableAnimation={true}`. */
  animated: {
    transition: theme.transitions.create(['color', 'transform'], {
      duration: theme.transitions.duration.shorter,
      easing: theme.transitions.easing.easeOut,
    }),
  },
  /* Styles applied to the root element if `variant="filled"`. */
  filled: {
    // Chrome's autofill feature gives the input field a yellow background.
    // Since the input field is behind the label in the HTML tree,
    // the input field is drawn last and hides the label with an opaque background color.
    // zIndex: 1 will raise the label above opaque background-colors of input.
    zIndex: 1,
    pointerEvents: 'none',
    transform: 'translate(12px, 20px) scale(1)',
    '&$sizeSmall': {
      transform: 'translate(12px, 17px) scale(1)',
    },
    '&$shrink': {
      transform: 'translate(12px, 10px) scale(0.75)',
      '&$sizeSmall': {
        transform: 'translate(12px, 7px) scale(0.75)',
      },
    },
  },
  /* Styles applied to the root element if `variant="outlined"`. */
  outlined: {
    // see comment above on filled.zIndex
    zIndex: 1,
    pointerEvents: 'none',
    transform: 'translate(14px, 20px) scale(1)',
    '&$sizeSmall': {
      transform: 'translate(14px, 12px) scale(1)',
    },
    '&$shrink': {
      transform: 'translate(14px, -6px) scale(0.75)',
    },
  },
});

const InputLabel = React.forwardRef(function InputLabel(props, ref) {
  const {
    classes,
    className,
    disableAnimation = false,
    margin,
    shrink: shrinkProp,

~~~

**Solver note**

~~~
The sibling components use a zero-width span as the fix, but the existing test needs the first child of a start adornment to be the user's div, so I'm checking the sibling tests, existing CSS precedents, and whether a browser is available for layout measurement.


~~~

#### 3. bash

~~~
cd /testbed; ls test/regressions test/regressions/tests 2>/dev/null | head -80; find test/regressions -ipath '*TextField*' -o -ipath '*Input*' -path '*regressions*' | grep -v node_modules; grep -rni "baseline" test/regressions packages/material-ui/src packages/material-ui-lab/src --include=*.js --include=*.tsx | head -20; grep -rn "notranslate\|8203" packages/*/src --include=*.test.* | head; grep -rn "00a0\|content: '" packages/material-ui/src --include=*.js | head -20; which chromium google-chrome chrome firefox; ls ~/.cache/ms-playwright ~/.cache/puppeteer 2>/dev/null; cat .mocharc.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
test/regressions:
TestViewer.js
index.js
index.test.js
serve.json
template.html
tests
webpack.config.js

test/regressions/tests:
Button
Dialog
Grid
Input
LinearProgress
ListSubheader
Menu
Select
Skeleton
SpeedDial
Table
TextField
Textarea
Tooltip
test/regressions/tests/Input
test/regressions/tests/Input/Inputs.js
test/regressions/tests/Input/InputLabels.js
test/regressions/tests/TextField
test/regressions/tests/TextField/FilledMultilineHiddenLabelTextField.js
test/regressions/tests/TextField/OutlinedHiddenRequiredIndicator.js
test/regressions/tests/Skeleton/SkeletonChildren.js:2:import CssBaseline from '@material-ui/core/CssBaseline';
test/regressions/tests/Skeleton/SkeletonChildren.js:10:      <CssBaseline />
packages/material-ui/src/index.js:104:export { default as CssBaseline } from './CssBaseline';
packages/material-ui/src/index.js:105:export * from './CssBaseline';
packages/material-ui/src/index.js:266:export { default as ScopedCssBaseline } from './ScopedCssBaseline';
packages/material-ui/src/index.js:267:export * from './ScopedCssBaseline';
packages/material-ui/src/CssBaseline/CssBaseline.test.js:4:import CssBaseline from './CssBaseline';
packages/material-ui/src/CssBaseline/CssBaseline.test.js:8:describe('<CssBaseline />', () => {
packages/material-ui/src/CssBaseline/CssBaseline.test.js:13:      <CssBaseline>
packages/material-ui/src/CssBaseline/CssBaseline.test.js:15:      </CssBaseline>,
packages/material-ui/src/CssBaseline/CssBaseline.test.js:25:      components: { MuiCssBaseline: { styleOverrides: { div: { marginTop: '10px' } } } },
packages/material-ui/src/CssBaseline/CssBaseline.test.js:30:        <CssBaseline>
packages/material-ui/src/CssBaseline/CssBaseline.test.js:32:        </CssBaseline>
packages/material-ui/src/CssBaseline/index.js:1:export { default } from './CssBaseline';
packages/material-ui/src/CssBaseline/CssBaseline.js:80:  const themeOverrides = theme.components?.MuiCssBaseline?.styleOverrides;
packages/material-ui/src/CssBaseline/CssBaseline.js:89: * Kickstart an elegant, consistent, and simple baseline to build upon.
packages/material-ui/src/CssBaseline/CssBaseline.js:91:function CssBaseline(inProps) {
packages/material-ui/src/CssBaseline/CssBaseline.js:92:  const props = useThemeProps({ props: inProps, name: 'MuiCssBaseline' });
packages/material-ui/src/CssBaseline/CssBaseline.js:102:CssBaseline.propTypes = {
packages/material-ui/src/CssBaseline/CssBaseline.js:113:export default CssBaseline;
packages/material-ui/src/Slider/Slider.js:197:    content: '""',
packages/material-ui/src/Skeleton/Skeleton.js:38:        content: '"\\00a0"',
packages/material-ui/src/Skeleton/Skeleton.js:71:        content: '""',
packages/material-ui/src/Accordion/Accordion.js:67:        content: '""',
packages/material-ui/src/FilledInput/FilledInput.js:70:        content: '""',
packages/material-ui/src/FilledInput/FilledInput.js:95:        content: '"\\00a0"',
packages/material-ui/src/Tooltip/Tooltip.js:99:      content: '""',
packages/material-ui/src/Divider/Divider.js:129:        content: '""',
packages/material-ui/src/Dialog/Dialog.js:32:      content: '""',
packages/material-ui/src/Input/Input.js:52:        content: '""',
packages/material-ui/src/Input/Input.js:77:        content: '"\\00a0"',
packages/material-ui/src/TextField/TextField.test.js:125:      expect(notch).to.have.text('label\u00a0*');
packages/material-ui/src/TextField/TextField.js:114:          {displayRequired && '\u00a0*'}
/usr/bin/google-chrome
/usr/bin/firefox
/root/.cache/ms-playwright:
chromium-844399
firefox-1225
webkit-1423
module.exports = {
  extension: ['js', 'ts', 'tsx'],
  ignore: [
    '**/build/**',
    '**/node_modules/**',
    // Mocha seems to ignore .next anyway (maybe because dotfiles?).
    // We're leaving this to make sure.
    'docs/.next/**',
  ],
  recursive: true,
  timeout: (process.env.CIRCLECI === 'true' ? 4 : 2) * 1000, // Circle CI has low-performance CPUs.
  reporter: 'dot',
  require: [require.resolve('./test/utils/setupBabel'), require.resolve('./test/utils/setupJSDOM')],
  'watch-ignore': [
    // default
    '.git',
    // node_modules can be nested with workspaces
    '**/node_modules/**',
    // Unrelated directories with a large number of files
    '**/build/**',
    'docs/.next/**',
  ],
};

~~~

#### 4. bash

~~~
cd /testbed; grep -rn "jsdom/.test\|toHaveComputedStyle" packages/material-ui/src --include=*.test.js | head -30; grep -n "Adornment" -B3 -A25 packages/material-ui/src/InputBase/InputBase.test.js | sed -n 1,140p; sed -n 1,110p packages/material-ui/src/InputBase/InputBase.js; grep -n "dornment" packages/material-ui-lab/src/DesktopDatePicker/DesktopDatePicker.test.tsx packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx; NODE_ENV=test npx mocha packages/material-ui/src/InputAdornment/InputAdornment.test.js 2>&1 | tail -40
~~~

**Result 4**

~~~
exit code 124 (went idle without ending and was stopped), 85.7s
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:38:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Button/Button.test.js:361:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Popper/Popper.test.js:101:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Grid/Grid.test.js:69:      if (/jsdom/.test(window.navigator.userAgent)) this.skip();
packages/material-ui/src/Grid/Grid.test.js:88:      expect(screen.getByTestId('grid')).toHaveComputedStyle({
packages/material-ui/src/Grid/Grid.test.js:94:      expect(screen.getByTestId('first-custom-theme')).toHaveComputedStyle({
packages/material-ui/src/Grid/Grid.test.js:108:      expect(screen.getByTestId('grid')).toHaveComputedStyle({
packages/material-ui/src/Grid/Grid.test.js:114:      expect(screen.getByTestId('first-default-theme')).toHaveComputedStyle({
packages/material-ui/src/Grid/Grid.test.js:124:    expect(container.firstChild).toHaveComputedStyle({
packages/material-ui/src/Portal/Portal.test.js:14:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/ToggleButton/ToggleButton.test.js:126:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:255:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:280:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:491:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:516:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Box/Box.test.js:50:    const isJSDOM = /jsdom/.test(window.navigator.userAgent);
packages/material-ui/src/Box/Box.test.js:58:    expect(testCaseBorderColorWins.container.firstChild).toHaveComputedStyle({
packages/material-ui/src/Box/Box.test.js:75:    expect(testCaseBorderWins.container.firstChild).toHaveComputedStyle({
packages/material-ui/src/Box/Box.test.js:92:    const isJSDOM = /jsdom/.test(window.navigator.userAgent);
packages/material-ui/src/Box/Box.test.js:102:    expect(testCaseBorderColorWins.container.firstChild).toHaveComputedStyle({
packages/material-ui/src/Box/Box.test.js:119:    expect(testCaseBorderWins.container.firstChild).toHaveComputedStyle({
packages/material-ui/src/Box/Box.test.js:138:    expect(container.firstChild).toHaveComputedStyle({
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:39:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Slider/Slider.test.js:481:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Slider/Slider.test.js:518:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js:61:    if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js:645:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js:691:    if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.test.js:726:    if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/ImageList/ImageList.test.js:101:      if (!/jsdom/.test(window.navigator.userAgent)) {
5-import { createMount, describeConformanceV5, act, createClientRender, fireEvent } from 'test/utils';
6-import FormControl, { useFormControl } from '../FormControl';
7-import classes from './inputBaseClasses';
8:import InputAdornment from '../InputAdornment';
9-import InputBase from './InputBase';
10-import TextField from '../TextField';
11-import Select from '../Select';
12-
13-describe('<InputBase />', () => {
14-  const mount = createMount();
15-  const render = createClientRender();
16-
17-  describeConformanceV5(<InputBase />, () => ({
18-    classes,
19-    inheritComponent: 'div',
20-    mount,
21-    refInstanceof: window.HTMLDivElement,
22-    muiName: 'MuiInputBase',
23-    testVariantProps: { size: 'small' },
24-    skip: ['componentProp'],
25-  }));
26-
27-  it('should render an <input /> inside the div', () => {
28-    const { container } = render(<InputBase />);
29-    const input = container.querySelector('input');
30-    expect(input).to.have.attribute('type', 'text');
31-    expect(input).to.have.class(classes.input);
32-    expect(input).not.to.have.attribute('required');
33-  });
--
577-    });
578-  });
579-
580:  describe('prop: startAdornment, prop: endAdornment', () => {
581-    it('should render adornment before input', () => {
582-      const { getByTestId } = render(
583-        <InputBase
584:          startAdornment={
585:            <InputAdornment data-testid="adornment" position="start">
586-              $
587:            </InputAdornment>
588-          }
589-        />,
590-      );
591-
592-      expect(getByTestId('adornment')).not.to.equal(null);
593-    });
594-
595-    it('should render adornment after input', () => {
596-      const { getByTestId } = render(
597-        <InputBase
598:          endAdornment={
599:            <InputAdornment data-testid="adornment" position="end">
600-              $
601:            </InputAdornment>
602-          }
603-        />,
604-      );
605-
606-      expect(getByTestId('adornment')).not.to.equal(null);
607-    });
608-
609-    it('should allow a Select as an adornment', () => {
610-      render(
611-        <TextField
612-          value=""
613-          name="text"
614-          InputProps={{
615:            endAdornment: (
616:              <InputAdornment position="end">
617-                <Select value="" name="suffix" />
618:              </InputAdornment>
619-            ),
620-          }}
621-          variant="standard"
622-        />,
623-      );
624-    });
625-  });
626-
627-  describe('prop: inputRef', () => {
628-    it('should be able to access the native input', () => {
629-      const inputRef = React.createRef();
630-      const { container } = render(<InputBase inputRef={inputRef} />);
631-      expect(inputRef.current).to.equal(container.querySelector('input'));
632-    });
633-
634-    it('should be able to access the native textarea', () => {
635-      const inputRef = React.createRef();
636-      const { container } = render(<InputBase multiline inputRef={inputRef} />);
637-      expect(inputRef.current).to.equal(container.querySelector('textarea'));
638-    });
639-  });
640-});
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType, elementTypeAcceptingRef, deepmerge } from '@material-ui/utils';
import MuiError from '@material-ui/utils/macros/MuiError.macro';
import { unstable_composeClasses as composeClasses, isHostComponent } from '@material-ui/unstyled';
import formControlState from '../FormControl/formControlState';
import FormControlContext, { useFormControl } from '../FormControl/FormControlContext';
import experimentalStyled, { shouldForwardProp } from '../styles/experimentalStyled';
import useThemeProps from '../styles/useThemeProps';
import capitalize from '../utils/capitalize';
import useForkRef from '../utils/useForkRef';
import useEnhancedEffect from '../utils/useEnhancedEffect';
import TextareaAutosize from '../TextareaAutosize';
import GlobalStyles from '../GlobalStyles';
import { isFilled } from './utils';
import inputBaseClasses, { getInputBaseUtilityClass } from './inputBaseClasses';

export const overridesResolver = (props, styles) => {
  const { styleProps } = props;

  return deepmerge(styles.root || {}, {
    ...(styleProps.formControl && styles.formControl),
    ...(styleProps.startAdornment && styles.adornedStart),
    ...(styleProps.endAdornment && styles.adornedEnd),
    ...(styleProps.error && styles.error),
    ...(styleProps.size === 'small' && styles.sizeSmall),
    ...(styleProps.multiline && styles.multiline),
    ...(styleProps.color && styles[`color${capitalize(styleProps.color)}`]),
    ...(styleProps.fullWidth && styles.fullWidth),
    ...(styleProps.hiddenLabel && styles.hiddenLabel),
    [`& .${inputBaseClasses.input}`]: {
      ...styles.input,
      ...(styleProps.size === 'small' && styles.inputSizeSmall),
      ...(styleProps.multiline && styles.inputMultiline),
      ...(styleProps.type === 'search' && styles.inputTypeSearch),
      ...(styleProps.startAdornment && styles.inputAdornedStart),
      ...(styleProps.endAdornment && styles.inputAdornedEnd),
      ...(styleProps.hiddenLabel && styles.inputHiddenLabel),
    },
  });
};

const useUtilityClasses = (styleProps) => {
  const {
    classes,
    color,
    disabled,
    error,
    endAdornment,
    focused,
    formControl,
    fullWidth,
    hiddenLabel,
    multiline,
    size,
    startAdornment,
    type,
  } = styleProps;
  const slots = {
    root: [
      'root',
      `color${capitalize(color)}`,
      disabled && 'disabled',
      error && 'error',
      fullWidth && 'fullWidth',
      focused && 'focused',
      formControl && 'formControl',
      size === 'small' && 'sizeSmall',
      multiline && 'multiline',
      startAdornment && 'adornedStart',
      endAdornment && 'adornedEnd',
      hiddenLabel && 'hiddenLabel',
    ],
    input: [
      'input',
      disabled && 'disabled',
      type === 'search' && 'inputTypeSearch',
      multiline && 'inputMultiline',
      size === 'small' && 'inputSizeSmall',
      hiddenLabel && 'inputHiddenLabel',
      startAdornment && 'inputAdornedStart',
      endAdornment && 'inputAdornedEnd',
    ],
  };

  return composeClasses(slots, getInputBaseUtilityClass, classes);
};

export const InputBaseRoot = experimentalStyled(
  'div',
  {},
  {
    name: 'MuiInputBase',
    slot: 'Root',
    overridesResolver,
  },
)(({ theme, styleProps }) => ({
  ...theme.typography.body1,
  color: theme.palette.text.primary,
  lineHeight: '1.4375em', // 23px
  boxSizing: 'border-box', // Prevent padding issue with fullWidth.
  position: 'relative',
  cursor: 'text',
  display: 'inline-flex',
  alignItems: 'center',
  '&.Mui-disabled': {
    color: theme.palette.text.disabled,
    cursor: 'default',
  },
packages/material-ui-lab/src/DesktopDatePicker/DesktopDatePicker.test.tsx:197:        InputAdornmentProps={{
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:4:import InputAdornment from '@material-ui/core/InputAdornment';
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:18:  InputAdornmentProps,
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:29:  const adornmentPosition = InputAdornmentProps?.position || 'end';
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:37:      [`${adornmentPosition}Adornment`]: hideOpenPickerButton ? undefined : (
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:38:        <InputAdornment position={adornmentPosition} {...InputAdornmentProps}>
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:40:            edge={adornmentPosition}
packages/material-ui-lab/src/internal/pickers/KeyboardDateInput.tsx:49:        </InputAdornment>
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․

  19 passing (371ms)


[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
A browser is available, so I'll write layout tests that run in one before changing the source.


~~~

#### 5. bash

~~~
cd /testbed; cat test/karma.tests.js test/karma.conf.js; sed -n 60,100p packages/material-ui/src/Grid/Grid.test.js; cat test/regressions/tests/TextField/*.js; sed -n 65,95p packages/material-ui/src/Input/Input.js; sed -n 30,42p packages/material-ui/src/Skeleton/Skeleton.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
import './utils/init';
import './utils/setupKarma';

const integrationContext = require.context(
  '../packages/material-ui/test/integration',
  true,
  /\.test\.(js|ts|tsx)$/,
);
integrationContext.keys().forEach(integrationContext);

const coreUnitContext = require.context(
  '../packages/material-ui/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
coreUnitContext.keys().forEach(coreUnitContext);

const labUnitContext = require.context(
  '../packages/material-ui-lab/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
labUnitContext.keys().forEach(labUnitContext);

const styledEngineContext = require.context(
  '../packages/material-ui-styled-engine/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
styledEngineContext.keys().forEach(styledEngineContext);

const styledEngineSCContext = require.context(
  '../packages/material-ui-styled-engine-sc/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
styledEngineSCContext.keys().forEach(styledEngineSCContext);

const systemContext = require.context(
  '../packages/material-ui-system/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
systemContext.keys().forEach(systemContext);

const unstyledContext = require.context(
  '../packages/material-ui-unstyled/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
unstyledContext.keys().forEach(unstyledContext);
const playwright = require('playwright');
const webpack = require('webpack');

const browserStack = {
  username: process.env.BROWSERSTACK_USERNAME,
  accessKey: process.env.BROWSERSTACK_ACCESS_KEY,
  build: `material-ui-${new Date().toISOString()}`,
};

process.env.CHROME_BIN = playwright.chromium.executablePath();

// Karma configuration
module.exports = function setKarmaConfig(config) {
  const baseConfig = {
    basePath: '../',
    browsers: ['chromeHeadless'],
    browserDisconnectTimeout: 120000, // default 2000
    browserDisconnectTolerance: 1, // default 0
    browserNoActivityTimeout: 300000, // default 10000
    colors: true,
    client: {
      mocha: {
        // Some BrowserStack browsers can be slow.
        timeout: (process.env.CIRCLECI === 'true' ? 4 : 2) * 1000,
      },
    },
    frameworks: ['mocha'],
    files: [
      {
        pattern: 'test/karma.tests.js',
        watched: true,
        served: true,
        included: true,
      },
      {
        pattern: 'test/assets/*.png',
        watched: false,
        included: false,
        served: true,
      },
    ],
    plugins: ['karma-mocha', 'karma-chrome-launcher', 'karma-sourcemap-loader', 'karma-webpack'],
    /**
     * possible values:
     * - config.LOG_DISABLE
     * - config.LOG_ERROR
     * - config.LOG_WARN
     * - config.LOG_INFO
     * - config.LOG_DEBUG
     */
    logLevel: config.LOG_INFO,
    port: 9876,
    preprocessors: {
      'test/karma.tests.js': ['webpack', 'sourcemap'],
    },
    proxies: {
      '/fake.png': '/base/test/assets/fake.png',
      '/fake2.png': '/base/test/assets/fake2.png',
    },
    reporters: ['dots'],
    webpack: {
      mode: 'development',
      devtool: 'inline-source-map',
      plugins: [
        new webpack.DefinePlugin({
          'process.env.NODE_ENV': JSON.stringify('test'),
          'process.env.CI': JSON.stringify(process.env.CI),
          'process.env.KARMA': JSON.stringify(true),
          'process.env.TEST_GATE': JSON.stringify(process.env.TEST_GATE),
        }),
      ],
      module: {
        rules: [
          {
            test: /\.(js|ts|tsx)$/,
            loader: 'babel-loader',
            exclude: /node_modules/,
            options: {
              envName: 'stable',
            },
          },
        ],
      },
      node: {
        // Some tests import fs
        fs: 'empty',
      },
      resolve: {
        extensions: ['.js', '.ts', '.tsx'],
      },
    },
    webpackMiddleware: {
      noInfo: true,
      writeToDisk: Boolean(process.env.CI),
    },
    customLaunchers: {
      chromeHeadless: {
        base: 'ChromeHeadless',
        flags: ['--no-sandbox'],
      },
    },
    singleRun: Boolean(process.env.CI),
  };

  let newConfig = baseConfig;

  if (browserStack.accessKey) {
    newConfig = {
      ...baseConfig,
      browserStack,
      browsers: baseConfig.browsers.concat(['chrome', 'firefox', 'safar', 'edge']),
      plugins: baseConfig.plugins.concat(['karma-browserstack-launcher']),
      customLaunchers: {
        ...baseConfig.customLaunchers,
        chrome: {
          base: 'BrowserStack',
          os: 'OS X',
          os_version: 'Catalina',
          browser: 'chrome',
          browser_version: '84.0',
        },
        firefox: {
          base: 'BrowserStack',
          os: 'Windows',
          os_version: '10',
          browser: 'firefox',
          browser_version: '78.0',
        },
        safar: {
          base: 'BrowserStack',
          os: 'OS X',
          os_version: 'Catalina',
          browser: 'safari',
          // We support 12.2 on iOS.
          // However, 12.1 is very flaky on desktop (mobile is always flaky).
          browser_version: '13.0',
        },
        edge: {
          base: 'BrowserStack',
          os: 'Windows',
          os_version: '10',
          browser: 'edge',
          browser_version: '85.0',
        },
      },
    };
  }

  config.set(newConfig);
};
    it('should have a spacing', () => {
      const { container } = render(<Grid container spacing={1} />);

      expect(container.firstChild).to.have.class(classes['spacing-xs-1']);
    });
  });

  describe('gutter', () => {
    it('should generate the right values', function test() {
      if (/jsdom/.test(window.navigator.userAgent)) this.skip();

      const parentWidth = 500;
      const remValue = 16;
      const remTheme = createMuiTheme({
        spacing: (factor) => `${0.25 * factor}rem`,
      });

      const { rerender } = render(
        <div style={{ width: parentWidth }}>
          <ThemeProvider theme={remTheme}>
            <Grid data-testid="grid" container spacing={2}>
              <Grid item data-testid="first-custom-theme" />
              <Grid item />
            </Grid>
          </ThemeProvider>
        </div>,
      );

      expect(screen.getByTestId('grid')).toHaveComputedStyle({
        marginTop: `${-1 * remValue * 0.5}px`, // '-0.5rem'
        marginLeft: `${-1 * remValue * 0.5}px`, // '-0.5rem'
        width: `${parentWidth + remValue * 0.5}px`, // 'calc(100% + 0.5rem)'
      });

      expect(screen.getByTestId('first-custom-theme')).toHaveComputedStyle({
        paddingTop: `${0.5 * remValue}px`, // 0.5rem
        paddingLeft: `${0.5 * remValue}px`, // 0.5rem
      });

      rerender(
        <div style={{ width: parentWidth }}>
import * as React from 'react';
import TextField from '@material-ui/core/TextField';

export default function FilledMultilineHiddenLabelTextField() {
  return (
    <div>
      <TextField
        variant="filled"
        defaultValue="Multiline Default Value"
        multiline
        rows={1}
        hiddenLabel
      />
      <TextField variant="filled" defaultValue="Default Value" rows={1} hiddenLabel />
    </div>
  );
}
import * as React from 'react';
import TextField from '@material-ui/core/TextField';

export default function OutlinedHiddenRequiredIndicator() {
  return (
    <TextField
      label="Name"
      variant="outlined"
      required
      InputLabelProps={{
        shrink: true,
        required: false,
      }}
    />
  );
}
      '&.Mui-focused:after': {
        transform: 'scaleX(1)',
      },
      '&.Mui-error:after': {
        borderBottomColor: theme.palette.error.main,
        transform: 'scaleX(1)', // error is always underlined in red
      },
      '&:before': {
        borderBottom: `1px solid ${bottomLineColor}`,
        left: 0,
        bottom: 0,
        // Doing the other way around crash on IE11 "''" https://github.com/cssinjs/jss/issues/242
        content: '"\\00a0"',
        position: 'absolute',
        right: 0,
        transition: theme.transitions.create('border-bottom-color', {
          duration: theme.transitions.duration.shorter,
        }),
        pointerEvents: 'none', // Transparent to the hover style.
      },
      '&:hover:not(.Mui-disabled):before': {
        borderBottom: `2px solid ${theme.palette.text.primary}`,
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          borderBottom: `1px solid ${bottomLineColor}`,
        },
      },
      '&.Mui-disabled:before': {
        borderBottomStyle: 'dotted',
      },
    }),
      marginBottom: 0,
      height: 'auto',
      transformOrigin: '0 55%',
      transform: 'scale(1, 0.60)',
      borderRadius: `${radiusValue}${radiusUnit}/${
        Math.round((radiusValue / 0.6) * 10) / 10
      }${radiusUnit}`,
      '&:empty:before': {
        content: '"\\00a0"',
      },
    },
    /* Styles applied to the root element if `variant="rectangular"`. */
    rectangular: {},

~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "  it('applies a size small class inside <FormControl size=\"small\" />', () => {",
 "new": "  describe('baseline alignment', () => {\n    before(function beforeHook() {\n      // Requires layout.\n      if (/jsdom/.test(window.navigator.userAgent)) {\n        this.skip();\n      }\n    });\n\n    const icon = <svg width={24} height={24} />;\n\n    function getTop(node) {\n      return node.getBoundingClientRect().top;\n    }\n\n    ['standard', 'outlined', 'filled'].forEach((variant) => {\n      ['start', 'end'].forEach((position) => {\n        [\n          ['an icon', icon],\n          ['a button', <button type=\"button\">{icon}</button>],\n          ['a string', 'kg'],\n          ['no children', undefined],\n        ].forEach(([description, children]) => {\n          it(`keeps the baseline of a ${variant} TextField with ${description} at the ${position}`, () => {\n            const adornment = <InputAdornment position={position}>{children}</InputAdornment>;\n            render(\n              <div style={{ display: 'flex', alignItems: 'baseline' }}>\n                Test\n                <TextField\n                  variant={variant}\n                  hiddenLabel\n                  defaultValue=\"foo\"\n                  inputProps={{ 'data-testid': 'reference' }}\n                />\n                <TextField\n                  variant={variant}\n                  hiddenLabel\n                  defaultValue=\"foo\"\n                  inputProps={{ 'data-testid': 'adorned' }}\n                  InputProps={{ [`${position}Adornment`]: adornment }}\n                />\n              </div>,\n            );\n\n            expect(getTop(screen.getByTestId('adorned'))).to.be.closeTo(\n              getTop(screen.getByTestId('reference')),\n              1,\n            );\n          });\n        });\n      });\n    });\n  });\n\n  it('applies a size small class inside <FormControl size=\"small\" />', () => {"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "import { getClasses, createMount, createClientRender, describeConformance } from 'test/utils';",
 "new": "import {\n  getClasses,\n  createMount,\n  createClientRender,\n  describeConformance,\n  screen,\n} from 'test/utils';"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Now a throwaway Karma config outside the repo that runs only this file.
~~~

#### 8. create

~~~
{
 "path": "/tmp/karma1/entry.js",
 "content": "require('/testbed/test/utils/init');\nrequire('/testbed/test/utils/setupKarma');\nrequire('/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js');\n"
}
~~~

**Result 8**

~~~
Created /tmp/karma1/entry.js.
~~~

#### 9. create

~~~
{
 "path": "/tmp/karma1/karma.conf.js",
 "content": "const base = require('/testbed/test/karma.conf.js');\n\nmodule.exports = (config) => {\n  base(config);\n  config.set({\n    basePath: '/testbed',\n    files: ['/tmp/karma1/entry.js'],\n    preprocessors: { '/tmp/karma1/entry.js': ['webpack', 'sourcemap'] },\n    singleRun: true,\n  });\n};\n"
}
~~~

**Result 9**

~~~
Created /tmp/karma1/karma.conf.js.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "                  variant={variant}\n                  hiddenLabel\n",
 "new": "                  variant={variant}\n                  label=\"Label\"\n",
 "replace_all": true
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "          ['a button', <button type=\"button\">{icon}</button>],\n          ['a string', 'kg'],\n          ['no children', undefined],\n        ].forEach(([description, children]) => {",
 "new": "          ['a string', 'kg'],\n          ['no children', undefined],\n        ].forEach(([description, children]) => {"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 280 npx karma start /tmp/karma1/karma.conf.js --single-run 2>&1 | grep -v \"^\\s*at \" | tail -60",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 11.6s
ℹ ｢wdm｣: Hash: 9d2c943b68425fd58dd0
Version: webpack 4.46.0
Time: 30ms
Built at: 12/23/2026 4:55:04 AM
ℹ ｢wdm｣: Compiled successfully.
ℹ ｢wdm｣: Compiling...
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
ℹ ｢wdm｣: Hash: 4a9e982eb8c5197d81b8
Version: webpack 4.46.0
Time: 5997ms
Built at: 12/23/2026 4:55:10 AM
                 Asset      Size               Chunks             Chunk Names
../tmp/karma1/entry.js  19.3 MiB  ../tmp/karma1/entry  [emitted]  ../tmp/karma1/entry
Entrypoint ../tmp/karma1/entry = ../tmp/karma1/entry.js
[../tmp/karma1/entry.js] /tmp/karma1/entry.js 163 bytes {../tmp/karma1/entry} [built]
[./node_modules/@testing-library/react/pure.js] 108 bytes {../tmp/karma1/entry} [built]
[./node_modules/chai/index.js] 40 bytes {../tmp/karma1/entry} [built]
[./node_modules/enzyme-adapter-react-16/build/index.js] 543 bytes {../tmp/karma1/entry} [built]
[./node_modules/enzyme/build/index.js] 2.16 KiB {../tmp/karma1/entry} [built]
[./node_modules/react/index.js] 190 bytes {../tmp/karma1/entry} [built]
[./node_modules/source-map-support/source-map-support.js] 19.3 KiB {../tmp/karma1/entry} [built]
[./packages/material-ui/src/FormControl/index.js] 102 bytes {../tmp/karma1/entry} [built]
[./packages/material-ui/src/Input/index.js] 124 bytes {../tmp/karma1/entry} [built]
[./packages/material-ui/src/InputAdornment/InputAdornment.js] 4.43 KiB {../tmp/karma1/entry} [built]
[./packages/material-ui/src/InputAdornment/InputAdornment.test.js] 8.48 KiB {../tmp/karma1/entry} [built]
[./packages/material-ui/src/TextField/index.js] 38 bytes {../tmp/karma1/entry} [built]
[./packages/material-ui/src/Typography/index.js] 134 bytes {../tmp/karma1/entry} [built]
[./test/utils/init.js] 691 bytes {../tmp/karma1/entry} [built]
[./test/utils/setupKarma.js] 2.77 KiB {../tmp/karma1/entry} [built]
    + 1420 hidden modules
ℹ ｢wdm｣: Compiled successfully.
23 12 2026 04:55:11.371:INFO [karma-server]: Karma v5.2.3 server started at http://localhost:9876/
23 12 2026 04:55:11.373:INFO [launcher]: Launching browsers chromeHeadless with concurrency unlimited
23 12 2026 04:55:11.433:INFO [launcher]: Starting browser ChromeHeadless
23 12 2026 04:55:13.137:INFO [Chrome Headless 90.0.4392.0 (Linux x86_64)]: Connected on socket afN3y4UrqcxzojQ2AAAA with id 99219135
Chrome Headless 90.0.4392.0 (Linux x86_64) WARN: 'including inaccessible elements by default'
...................
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a standard TextField with an icon at the start FAILED
	AssertionError: expected 24 to be close to 31 +/- 1
.
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a standard TextField with no children at the start FAILED
	AssertionError: expected 28.921875 to be close to 24 +/- 1
...
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a outlined TextField with an icon at the start FAILED
	AssertionError: expected 8 to be close to 15 +/- 1
.
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a outlined TextField with no children at the start FAILED
	AssertionError: expected 12.921875 to be close to 8 +/- 1
...
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a filled TextField with an icon at the start FAILED
	AssertionError: expected 8 to be close to 14 +/- 1
.
Chrome Headless 90.0.4392.0 (Linux x86_64) <InputAdornment /> baseline alignment keeps the baseline of a filled TextField with no children at the start FAILED
	AssertionError: expected 13.921875 to be close to 8 +/- 1
...
Chrome Headless 90.0.4392.0 (Linux x86_64): Executed 37 of 37 (6 FAILED) (0.494 secs / 0.228 secs)

~~~

**Solver note**

~~~
The bug reproduces: all six failures are start adornments with no text, across the three variants, while every end and string case passes. I'm adding the strut as a ::before inside positionStart so the DOM and its first-child contract stay the same.


~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.js",
 "old": "    marginRight: 8,\n  },",
 "new": "    marginRight: 8,\n    // The first item of the input defines its baseline.\n    // The zero-width space gives the adornment the baseline of the input's text, even without text children.\n    '&:before': {\n      content: '\"\\\\200b\"',\n    },\n  },"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.js (1 replacement(s)).
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/regressions/tests/TextField/BaselineAlignTextField.js",
 "content": "import * as React from 'react';\nimport InputAdornment from '@material-ui/core/InputAdornment';\nimport TextField from '@material-ui/core/TextField';\nimport Visibility from '@material-ui/icons/Visibility';\n\nexport default function BaselineAlignTextField() {\n  return (\n    <div>\n      {['standard', 'outlined', 'filled'].map((variant) => (\n        <div key={variant} style={{ display: 'flex', alignItems: 'baseline' }}>\n          Base\n          <TextField\n            label=\"label\"\n            variant={variant}\n            defaultValue=\"start\"\n            InputProps={{\n              startAdornment: (\n                <InputAdornment position=\"start\">\n                  <Visibility />\n                </InputAdornment>\n              ),\n            }}\n          />\n          <TextField\n            label=\"label\"\n            variant={variant}\n            defaultValue=\"end\"\n            InputProps={{\n              endAdornment: (\n                <InputAdornment position=\"end\">\n                  <Visibility />\n                </InputAdornment>\n              ),\n            }}\n          />\n        </div>\n      ))}\n    </div>\n  );\n}\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/regressions/tests/TextField/BaselineAlignTextField.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 200 npx karma start /tmp/karma1/karma.conf.js --single-run 2>&1 | grep -A3 \"FAILED\\|Executed\\|Error\"\nNODE_ENV=test npx mocha --exit 'packages/material-ui/src/{InputAdornment,InputBase,Input,TextField,FilledInput,OutlinedInput}/*.test.js' packages/material-ui-lab/src/DesktopDatePicker/DesktopDatePicker.test.tsx 2>&1 | tail -15\nF=\"packages/material-ui/src/InputAdornment/*.js test/regressions/tests/TextField/BaselineAlignTextField.js\"; npx eslint $F; npx prettier --check $F; git status --short; ls packages/material-ui-icons/src/Visibility.js",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 27.0s
Chrome Headless 90.0.4392.0 (Linux x86_64): Executed 37 of 37 SUCCESS (0.261 secs / 0.225 secs)
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․,,,․․․․․․,,,․․․․․․․․․․․․․․․․․․․,,,,,,,,,,,,,,,,,
  ,․․․․․․․․․․,,,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  132 passing (3s)
  27 pending


/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js
  221:19  error  No duplicate props allowed  react/jsx-no-duplicate-props

✖ 1 problem (1 error, 0 warnings)

Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui/src/InputAdornment/InputAdornment.js
 M packages/material-ui/src/InputAdornment/InputAdornment.test.js
 M yarn.lock
?? custom-reporter.js
?? test/regressions/tests/TextField/BaselineAlignTextField.js
packages/material-ui-icons/src/Visibility.js

~~~

**Assistant**

~~~
All green. One lint error is left in my test, so I'll fix that and re-run.
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js",
 "old": "                  inputProps={{ 'data-testid': 'adorned' }}\n                  InputProps={{ [`${position}Adornment`]: adornment }}",
 "new": "                  InputProps={{\n                    [`${position}Adornment`]: adornment,\n                    inputProps: { 'data-testid': 'adorned' },\n                  }}"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/InputAdornment/InputAdornment.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 200 npx karma start /tmp/karma1/karma.conf.js --single-run 2>&1 | grep -A3 \"FAILED\\|Executed\\|Error\"\nF=\"packages/material-ui/src/InputAdornment/*.js\"; npx eslint $F && npx prettier --check $F; NODE_ENV=test npx mocha --exit packages/material-ui/src/InputAdornment/*.test.js 2>&1 | tail -6; git diff packages/material-ui/src/InputAdornment/InputAdornment.js; rm -r /tmp/karma1",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
exit code 0, 22.5s
Chrome Headless 90.0.4392.0 (Linux x86_64): Executed 37 of 37 SUCCESS (0.377 secs / 0.269 secs)
Checking formatting...
All matched files use Prettier code style!

  ․․․․․․․․․․․․․․․․․․․,,,,,,,,,,,,,,,,,,

  19 passing (384ms)
  18 pending

diff --git a/packages/material-ui/src/InputAdornment/InputAdornment.js b/packages/material-ui/src/InputAdornment/InputAdornment.js
index 4d04077933..2332b9d1a4 100644
--- a/packages/material-ui/src/InputAdornment/InputAdornment.js
+++ b/packages/material-ui/src/InputAdornment/InputAdornment.js
@@ -23,6 +23,11 @@ export const styles = {
   /* Styles applied to the root element if `position="start"`. */
   positionStart: {
     marginRight: 8,
+    // The first item of the input defines its baseline.
+    // The zero-width space gives the adornment the baseline of the input's text, even without text children.
+    '&:before': {
+      content: '"\\200b"',
+    },
   },
   /* Styles applied to the root element if `position="end"`. */
   positionEnd: {

~~~

**Assistant**

~~~
I've fixed the issue: a field with a start adornment, such as an icon or the date picker's button, now lines up with the text next to it, just as end adornments already did.

**Cause:** the input takes its baseline from its first item. With a start adornment, that item is the adornment. If it holds no text, its bottom edge is used as the baseline, which shifted the input text by 6–7px in my browser tests. An empty adornment shifted it by 5–6px.

**Fix:** in `packages/material-ui/src/InputAdornment/InputAdornment.js`, the `positionStart` style now adds an invisible zero-width character through `:before`. That gives the adornment the same baseline as the input's text. `DatePicker` and the other pickers use `InputAdornment`, so they should get the fix too. Props and types are unchanged.

**Tests:**
- **Layout tests in Chrome:** these cover the standard, outlined and filled variants, start and end positions, and icon, text and empty adornments. Six start cases failed before the fix, and all pass now. They need real layout, so they are skipped in the normal jsdom run.
- **Existing tests:** the ones for `InputAdornment`, the input components, `TextField` and `DesktopDatePicker` pass. I didn't run the full suite or measure the issue's `DatePicker` example itself.
- **Visual regression:** I added a `BaselineAlignTextField` page but haven't run the screenshot comparison.

**Decision for you:** `Select`, `FormHelperText` and the outlined notch solve similar problems by rendering a hidden `<span className="notranslate">`. I didn't do that here because the existing `should render children` test requires the first element inside a start adornment to be the user's own. If you prefer the span for consistency, that test would have to change. Any new test that looks for the span would fail against this version.
~~~

Session completed.
