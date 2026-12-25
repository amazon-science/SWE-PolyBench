# mui__material-ui-34138

Local evaluation result: resolved.

Submitted patch SHA-256: `2a43542e143006dd606edd380468c57886e76ea9f30326e3faa1c7734f3b92a3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; ls packages/mui-material/src/Step packages/mui-material/src/Stepper; cat packages/mui-material/src/Step/Step.{js,d.ts,test.js} packages/mui-material/src/Stepper/Stepper.{js,d.ts}; ls packages/mui-material/src/Step/ packages/mui-material/src/Stepper
~~~

#### 2. bash

~~~
cat packages/mui-material/src/Stepper/Stepper.test.*; grep -rlE "Stepper|StepConnector|StepLabel|StepContent" --include=* . --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=build | grep -v translations/.*-[a-z][a-z] | head -100
~~~

**Result 1**

~~~
exit code 0, 1.4s
67073cc35a [Select][base] Fix type issues that appeared with TS 4.8 (#34132)
f8a1779c3a [Joy] Add tests / classes for `Breadcrumbs` component (#33860)
b8b76fb952 [test] Allow to pass options to `mousePress` function (#34124)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/mui-material/src/Step:
Step.d.ts
Step.js
Step.test.js
StepContext.ts
index.d.ts
index.js
stepClasses.ts

packages/mui-material/src/Stepper:
Stepper.d.ts
Stepper.js
Stepper.test.tsx
StepperContext.ts
index.d.ts
index.js
stepperClasses.ts
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { integerPropType } from '@mui/utils';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import StepperContext from '../Stepper/StepperContext';
import StepContext from './StepContext';
import useThemeProps from '../styles/useThemeProps';
import styled from '../styles/styled';
import { getStepUtilityClass } from './stepClasses';

const useUtilityClasses = (ownerState) => {
  const { classes, orientation, alternativeLabel, completed } = ownerState;

  const slots = {
    root: ['root', orientation, alternativeLabel && 'alternativeLabel', completed && 'completed'],
  };

  return composeClasses(slots, getStepUtilityClass, classes);
};

const StepRoot = styled('div', {
  name: 'MuiStep',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.root,
      styles[ownerState.orientation],
      ownerState.alternativeLabel && styles.alternativeLabel,
      ownerState.completed && styles.completed,
    ];
  },
})(({ ownerState }) => ({
  ...(ownerState.orientation === 'horizontal' && {
    paddingLeft: 8,
    paddingRight: 8,
  }),
  ...(ownerState.alternativeLabel && {
    flex: 1,
    position: 'relative',
  }),
}));

const Step = React.forwardRef(function Step(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStep' });
  const {
    active: activeProp,
    children,
    className,
    completed: completedProp,
    disabled: disabledProp,
    expanded = false,
    index,
    last,
    ...other
  } = props;

  const { activeStep, connector, alternativeLabel, orientation, nonLinear } =
    React.useContext(StepperContext);

  let [active = false, completed = false, disabled = false] = [
    activeProp,
    completedProp,
    disabledProp,
  ];

  if (activeStep === index) {
    active = activeProp !== undefined ? activeProp : true;
  } else if (!nonLinear && activeStep > index) {
    completed = completedProp !== undefined ? completedProp : true;
  } else if (!nonLinear && activeStep < index) {
    disabled = disabledProp !== undefined ? disabledProp : true;
  }

  const contextValue = React.useMemo(
    () => ({ index, last, expanded, icon: index + 1, active, completed, disabled }),
    [index, last, expanded, active, completed, disabled],
  );

  const ownerState = {
    ...props,
    active,
    orientation,
    alternativeLabel,
    completed,
    disabled,
    expanded,
  };

  const classes = useUtilityClasses(ownerState);

  const newChildren = (
    <StepRoot
      className={clsx(classes.root, className)}
      ref={ref}
      ownerState={ownerState}
      {...other}
    >
      {connector && alternativeLabel && index !== 0 ? connector : null}
      {children}
    </StepRoot>
  );

  return (
    <StepContext.Provider value={contextValue}>
      {connector && !alternativeLabel && index !== 0 ? (
        <React.Fragment>
          {connector}
          {newChildren}
        </React.Fragment>
      ) : (
        newChildren
      )}
    </StepContext.Provider>
  );
});

Step.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Sets the step as active. Is passed to child components.
   */
  active: PropTypes.bool,
  /**
   * Should be `Step` sub-components such as `StepLabel`, `StepContent`.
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
   * Mark the step as completed. Is passed to child components.
   */
  completed: PropTypes.bool,
  /**
   * If `true`, the step is disabled, will also disable the button if
   * `StepButton` is a child of `Step`. Is passed to child components.
   */
  disabled: PropTypes.bool,
  /**
   * Expand the step.
   * @default false
   */
  expanded: PropTypes.bool,
  /**
   * The position of the step.
   * The prop defaults to the value inherited from the parent Stepper component.
   */
  index: integerPropType,
  /**
   * If `true`, the Step is displayed as rendered last.
   * The prop defaults to the value inherited from the parent Stepper component.
   */
  last: PropTypes.bool,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default Step;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { InternalStandardProps as StandardProps, Theme } from '..';
import { StepClasses } from './stepClasses';

export interface StepProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {
  /**
   * Sets the step as active. Is passed to child components.
   */
  active?: boolean;
  /**
   * Should be `Step` sub-components such as `StepLabel`, `StepContent`.
   */
  children?: React.ReactNode;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<StepClasses>;
  /**
   * Mark the step as completed. Is passed t
...[888 characters omitted]...

 *
 * API:
 *
 * - [Step API](https://mui.com/material-ui/api/step/)
 */
export default function Step(props: StepProps): JSX.Element;
import * as React from 'react';
import { expect } from 'chai';
import { createRenderer, describeConformance } from 'test/utils';
import Step, { stepClasses as classes } from '@mui/material/Step';
import Stepper from '@mui/material/Stepper';
import StepLabel, { stepLabelClasses } from '@mui/material/StepLabel';
import StepButton, { stepButtonClasses } from '@mui/material/StepButton';

describe('<Step />', () => {
  const { render } = createRenderer();

  describeConformance(<Step />, () => ({
    classes,
    inheritComponent: 'div',
    render,
    muiName: 'MuiStep',
    testVariantProps: { variant: 'foo' },
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp', 'componentsProp'],
  }));

  it('merges styles and other props into the root node', () => {
    const { getByTestId } = render(
      <Step
        index={1}
        style={{ paddingRight: 200, color: 'purple', border: '1px solid tomato' }}
        data-testid="root"
        orientation="horizontal"
      />,
    );

    const rootNode = getByTestId('root');
    expect(rootNode.style).to.have.property('paddingRight', '200px');
    expect(rootNode.style).to.have.property('color', 'purple');
    expect(rootNode.style).to.have.property('border', '1px solid tomato');
  });

  describe('rendering children', () => {
    it('renders children', () => {
      const { container } = render(
        <Step>
          <StepButton />
          <StepLabel />
        </Step>,
      );

      const stepLabel = container.querySelector(`.${stepLabelClasses.root}`);
      const stepButton = container.querySelector(`.${stepButtonClasses.root}`);
      expect(stepLabel).not.to.equal(null);
      expect(stepButton).not.to.equal(null);
    });

    it('should handle null children', () => {
      const { container } = render(
        <Step>
          <StepButton />
          {null}
        </Step>,
      );

      const stepButton = container.querySelector(`.${stepButtonClasses.root}`);
      expect(stepButton).not.to.equal(null);
    });
  });

  describe('overriding context props', () => {
    it('overrides "active" context value', () => {
      const { getByText } = render(
        <Stepper activeStep={1}>
          <Step>
            <StepLabel>Step 1</StepLabel>
          </Step>
          <Step>
            <StepLabel>Step 2</StepLabel>
          </Step>
          <Step active>
            <StepLabel>Step 3</StepLabel>
          </Step>
        </Stepper>,
      );

      const stepLabel = getByText('Step 3');
      expect(stepLabel).to.have.class(stepLabelClasses.active);
    });

    it('overrides "completed" context value', () => {
      const { getByText } = render(
        <Stepper activeStep={1}>
          <Step>
            <StepLabel>Step 1</StepLabel>
          </Step>
          <Step>
            <StepLabel>Step 2</StepLabel>
          </Step>
          <Step completed>
            <StepLabel>Step 3</StepLabel>
          </Step>
        </Stepper>,
      );

      const stepLabel = getByText('Step 3');
      expect(stepLabel).to.have.class(stepLabelClasses.completed);
    });

    it('overrides "disabled" context value', () => {
      const { container } = render(
        <Stepper activeStep={1}>
          <Step>
            <StepLabel>Step 1</StepLabel>
          </Step>
          <Step disabled>
            <StepLabel>Step 2</StepLabel>
          </Step>
          <Step>
            <StepLabel>Step 3</StepLabel>
          </Step>
        </Stepper>,
      );

      const stepLabels = container.querySelectorAll(`.${stepLabelClasses.root}`);
      expect(stepLabels[1]).to.have.class(stepLabelClasses.disabled);
    });
  });
});
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { integerPropType } from '@mui/utils';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import useThemeProps from '../styles/useThemeProps';
import styled from '../styles/styled';
import { getStepperUtilityClass } from './stepperClasses';
import StepConnector from '../StepConnector';
import StepperContext from './StepperContext';

const useUtilityClasses = (ownerState) => {
  const { orientation, alternativeLabel, classes } = ownerState;
  const slots = {
    root: ['root', orientation, alternativeLabel && 'alternativeLabel'],
  };

  return composeClasses(slots, getStepperUtilityClass, classes);
};

const StepperRoot = styled('div', {
  name: 'MuiStepper',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;
    return [
      styles.root,
      styles[ownerState.orientation],
      ownerState.alternativeLabel && styles.alternativeLabel,
    ];
  },
})(({ ownerState }) => ({
  display: 'flex',
  ...(ownerState.orientation === 'horizontal' && {
    flexDirection: 'row',
    alignItems: 'center',
  }),
  ...(ownerState.orientation === 'vertical' && {
    flexDirection: 'column',
  }),
  ...(ownerState.alternativeLabel && {
    alignItems: 'flex-start',
  }),
}));

const defaultConnector = <StepConnector />;

const Stepper = React.forwardRef(function Stepper(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStepper' });
  const {
    activeStep = 0,
    alternativeLabel = false,
    children,
    className,
    connector = defaultConnector,
    nonLinear = false,
    orientation = 'horizontal',
    ...other
  } = props;

  const ownerState = {
    ...props,
    alternativeLabel,
    orientation,
  };

  const classes = useUtilityClasses(ownerState);

  const childrenArray = React.Children.toArray(children).filter(Boolean);
  const steps = childrenArray.map((step, index) => {
    return React.cloneElement(step, {
      index,
      last: index + 1 === childrenArray.length,
      ...step.props,
    });
  });
  const contextValue = React.useMemo(
    () => ({ activeStep, alternativeLabel, connector, nonLinear, orientation }),
    [activeStep, alternativeLabel, connector, nonLinear, orientation],
  );

  return (
    <StepperContext.Provider value={contextValue}>
      <StepperRoot
        ownerState={ownerState}
        className={clsx(classes.root, className)}
        ref={ref}
        {...other}
      >
        {steps}
      </StepperRoot>
    </StepperContext.Provider>
  );
});

Stepper.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Set the active step (zero based index).
   * Set to -1 to disable all the steps.
   * @default 0
   */
  activeStep: integerPropType,
  /**
   * If set to 'true' and orientation is horizontal,
   * then the step label will be positioned under the icon.
   * @default false
   */
  alternativeLabel: PropTypes.bool,
  /**
   * Two or more `<Step />` components.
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
   * An element to be placed between each step.
   * @default <StepConnector />
   */
  connector: PropTypes.element,
  /**
   * If set the `Stepper` will not assist in controlling steps for linear flow.
   * @default false
   */
  nonLinear: PropTypes.bool,
  /**
   * The component orientation (layout flow direction).
   * @default 'horizontal'
   */
  orientation: PropTypes.oneOf(['horizontal', 'vertical']),
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default Stepper;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { Theme } from '../styles';
import { InternalStandardProps as StandardProps } from '..';
import { PaperProps } from '../Paper';
import { StepperClasses } from './stepperClasses';

export type Orientation = 'horizontal' | 'vertical';

export interface StepperProps extends StandardProps<PaperProps> {
  /**
   * Set the active step (zero based index).
   * Set to -1 to disable all the steps.
   * @default 0
   */
  activeStep?: number;
  /**
   * If set to 'true' and orientation is horizontal,
   * then the step label will be positioned under the icon.
   * @default false
   */
  alternativeLabel?: boolean;
  /**
   * Two or more `<Step />` components.
   */
  children?: React.ReactNode;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<StepperClasses>;
  /**
   * An element to be placed between each step.
   * @default <StepConnector />
   */
  connector?: React.ReactElement<any, any> | null;
  /**
   * If set the `Stepper` will not assist in controlling steps for linear flow.
   * @default false
   */
  nonLinear?: boolean;
  /**
   * The component orientation (layout flow direction).
   * @default 'horizontal'
   */
  orientation?: Orientation;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

export type StepperClasskey = keyof NonNullable<StepperProps['classes']>;

/**
 *
 * Demos:
 *
 * - [Steppers](https://mui.com/material-ui/react-stepper/)
 *
 * API:
 *
 * - [Stepper API](https://mui.com/material-ui/api/stepper/)
 */
export default function Stepper(props: StepperProps): JSX.Element;
packages/mui-material/src/Step/:
Step.d.ts
Step.js
Step.test.js
StepContext.ts
index.d.ts
index.js
stepClasses.ts

packages/mui-material/src/Stepper:
Stepper.d.ts
Stepper.js
Stepper.test.tsx
StepperContext.ts
index.d.ts
index.js
stepperClasses.ts

~~~

**Result 2**

~~~
exit code 0, 0.4s
import * as React from 'react';
import { expect } from 'chai';
import { createRenderer, describeConformance } from 'test/utils';
import Step, { StepProps, stepClasses } from '@mui/material/Step';
import StepLabel from '@mui/material/StepLabel';
import StepConnector, { stepConnectorClasses } from '@mui/material/StepConnector';
import StepContent, { stepContentClasses } from '@mui/material/StepContent';
import Stepper, { stepperClasses as classes } from '@mui/material/Stepper';

describe('<Stepper />', () => {
  const { render } = createRenderer();

  describeConformance(
    <Stepper>
      <Step />
    </Stepper>,
    () => ({
      classes,
      inheritComponent: 'div',
      render,
      muiName: 'MuiStepper',
      refInstanceof: window.HTMLDivElement,
      testVariantProps: { variant: 'foo' },
      testStateOverrides: { prop: 'alternativeLabel', value: true, styleKey: 'alternativeLabel' },
      skip: ['componentProp', 'componentsProp'],
    }),
  );

  describe('rendering children', () => {
    it('renders 3 Step and 2 StepConnector components', () => {
      const { container } = render(
        <Stepper>
          <Step />
          <Step />
          <Step />
        </Stepper>,
      );

      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);
      const steps = container.querySelectorAll(`.${stepClasses.root}`);

      expect(connectors).to.have.length(2);
      expect(steps).to.have.length(3);
    });
  });

  describe('controlling child props', () => {
    it('controls children linearly based on the activeStep prop', () => {
      const { container, setProps } = render(
        <Stepper activeStep={0}>
          <Step />
          <Step />
          <Step />
        </Stepper>,
      );

      const steps = container.querySelectorAll(`.${stepClasses.root}`);
      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);

      expect(steps[0]).not.to.have.class(stepClasses.completed);
      expect(steps[1]).not.to.have.class(stepClasses.completed);
      expect(steps[2]).not.to.have.class(stepClasses.completed);
      expect(connectors[0]).to.have.class(stepConnectorClasses.disabled);
      expect(connectors[1]).to.have.class(stepConnectorClasses.disabled);

      setProps({ activeStep: 1 });

      expect(steps[0]).to.have.class(stepClasses.completed);
      expect(steps[1]).not.to.have.class(stepClasses.completed);
      expect(steps[2]).not.to.have.class(stepClasses.completed);
      expect(connectors[0]).not.to.have.class(stepConnectorClasses.disabled);
      expect(connectors[0]).to.have.class(stepConnectorClasses.active);
      expect(connectors[1]).to.have.class(stepConnectorClasses.disabled);
    });

    it('controls children non-linearly based on the activeStep prop', () => {
      const { container, setProps } = render(
        <Stepper nonLinear activeStep={0}>
          <Step />
          <Step />
          <Step />
        </Stepper>,
      );

      const steps = container.querySelectorAll(`.${stepClasses.root}`);
      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);

      expect(steps[0]).not.to.have.class(stepClasses.completed);
      expect(steps[1]).not.to.have.class(stepClasses.completed);
      expect(steps[2]).not.to.have.class(stepClasses.completed);
      expect(connectors[0]).not.to.have.class(stepConnectorClasses.disabled);
      expect(connectors[1]).not.to.have.class(stepConnectorClasses.disabled);

      setProps({ activeStep: 1 });

      expect(steps[0]).not.to.have.class(stepClasses.completed);
      expect(steps[1]).not.to.have.class(stepClasses.completed);
      expect(steps[2]).not.to.have.class(stepClasses.completed);
      expect(connectors[0]).not.to.have.class(stepConnectorClasses.disabled);
      expect(connectors[0]).to.have.class(stepConnectorClasses.active);
      expect(connectors[1]).not.to.have.class(stepConnectorClasses.disabled);

      setProps({ activeStep: 2 });

      expect(steps[0]).not.to.have.class(stepClasses.completed);
      expect(steps[1]).not.to.have.class(stepClasses.completed);
      expect(steps[2]).not.to.have.class(stepClasses.completed);
      expect(connectors[0]).not.to.have.class(stepConnectorClasses.disabled);
      expect(connectors[1]).not.to.have.class(stepConnectorClasses.disabled);
      expect(connectors[1]).to.have.class(stepConnectorClasses.active);
    });

    it('passes index down correctly when rendering children containing arrays', () => {
      const CustomStep = ({ index }: StepProps) => <div data-index={index} data-testid="step" />;

      const { getAllByTestId } = render(
        <Stepper nonLinear>
          <CustomStep />
          {[<CustomStep key={1} />, <CustomStep key={2} />]}
        </Stepper>,
      );

      const steps = getAllByTestId('step');

      expect(steps[0]).to.have.attribute('data-index', '0');
      expect(steps[1]).to.have.attribute('data-index', '1');
      expect(steps[2]).to.have.attribute('data-index', '2');
    });
  });

  describe('step connector', () => {
    it('should have a default step connector', () => {
      const { container } = render(
        <Stepper>
          <Step />
          <Step />
        </Stepper>,
      );

      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);

      expect(connectors).to.have.length(1);
    });

    it('should allow the developer to specify a custom step connector', () => {
      const CustomConnector = () => <div className="CustomConnector" />;
      const { container } = render(
        <Stepper connector={<CustomConnector />}>
          <Step />
          <Step />
        </Stepper>,
      );

      const defaultConnectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);
      const customConnectors = container.querySelectorAll('.CustomConnector');

      expect(defaultConnectors).to.have.length(0);
      expect(customConnectors).to.have.length(1);
    });

    it('should allow the step connector to be removed', () => {
      const { container } = render(
        <Stepper connector={null}>
          <Step />
          <Step />
        </Stepper>,
      );

      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);

      expect(connectors).to.have.length(0);
    });

    it('should pass active prop to connector when second step is active', () => {
      const { container } = render(
        <Stepper activeStep={1}>
          <Step />
          <Step />
        </Stepper>,
      );

      const connector = container.querySelector(`.${stepConnectorClasses.root}`);

      expect(connector).to.have.class(stepConnectorClasses.active);
    });

    it('should pass completed prop to connector when second step is completed', () => {
      const { container } = render(
        <Stepper activeStep={2}>
          <Step />
          <Step />
        </Stepper>,
      );

      const connector = container.querySelector(`.${stepConnectorClasses.root}`);

      expect(connector).to.have.class(stepConnectorClasses.completed);
    });

    it('should pass correct active and completed props to the StepConnector with nonLinear prop', () => {
      const steps = ['Step1', 'Step2', 'Step3'];

      const { container } = render(
        <Stepper orientation="horizontal" nonLinear connector={<StepConnector />}>
          {steps.map((label, index) => (
            <Step key={label} active completed={index === 2}>
              <StepLabel>{label}</StepLabel>
            </Step>
          ))}
        </Stepper>,
      );

      const connectors = container.querySelectorAll(`.${stepConnectorClasses.root}`);

      expect(connectors).to.have.length(2);
      expect(connectors[0]).to.have.class(stepConnectorClasses.active);
      expect(connectors[0]).not.to.have.class(stepConnectorClasses.completed);

      expect(connectors[1]).to.have.class(stepConnectorClasses.active);
      expect(connectors[1]).to.have.class(stepConnectorClasses.completed);
    });
  });

  it('renders with a null child', () => {
    const { container } = render(
      <Stepper>
        <Step />
        {null}
      </Stepper>,
    );

    const steps = container.querySelectorAll(`.${stepClasses.root}`);

    expect(steps).to.have.length(1);
  });

  it('should hide the last connector', () => {
    const { container } = render(
      <Stepper orientation="vertical">
        <Step>
          <StepLabel>one</StepLabel>
          <StepContent />
        </Step>
        <Step>
          <StepLabel>two</StepLabel>
          <StepContent />
        </Step>
      </Stepper>,
    );

    const stepContent = container.querySelectorAll(`.${stepContentClasses.root}`);

    expect(stepContent[0]).not.to.have.class(stepContentClasses.last);
    expect(stepContent[1]).to.have.class(stepContentClasses.last);
  });
});
./docs/translations/translations.json
./docs/src/pages.ts
./docs/src/components/productCore/CoreHero.tsx
./docs/data/material/getting-started/supported-components/supported-components-zh.md
./docs/data/material/getting-started/supported-components/supported-components-pt.md
./docs/data/material/getting-started/supported-components/supported-components.md
./docs/data/material/getting-started/templates/checkout/Checkout.js
./docs/data/material/getting-started/templates/checkout/Checkout.tsx
./docs/data/material/migration/migration-v4/v5-component-changes-pt.md
./docs/data/material/migration/migration-v4/v5-component-changes.md
./docs/data/material/migration/migration-v4/v5-component-changes-zh.md
./docs/data/material/components/steppers/CustomizedSteppers.js
./docs/data/material/components/steppers/ProgressMobileStepper.js
./docs/data/material/components/steppers/steppers.md
./docs/data/material/components/steppers/DotsMobileStepper.js
./docs/data/material/components/steppers/SwipeableTextMobileStepper.js
./docs/data/material/components/steppers/steppers-pt.md
./docs/data/material/components/steppers/HorizontalStepperWithError.tsx
./docs/data/material/components/steppers/HorizontalLinearAlternativeLabelStepper.tsx.preview
./docs/data/material/components/steppers/SwipeableTextMobileStepper.tsx
./docs/data/material/components/steppers/VerticalLinearStepper.js
./docs/data/material/components/steppers/HorizontalNonLinearStepper.tsx
./docs/data/material/components/steppers/HorizontalLinearAlternativeLabelStepper.js
./docs/data/material/components/steppers/HorizontalNonLinearStepper.js
./docs/data/material/components/steppers/CustomizedSteppers.tsx
./docs/data/material/components/steppers/CustomizedSteppers.tsx.preview
./docs/data/material/components/steppers/HorizontalStepperWithError.js
./docs/data/material/components/steppers/TextMobileStepper.tsx
./docs/data/material/components/steppers/HorizontalLinearAlternativeLabelStepper.tsx
./docs/data/material/components/steppers/DotsMobileStepper.tsx
./docs/data/material/components/steppers/HorizontalLinearStepper.js
./docs/data/material/components/steppers/VerticalLinearStepper.tsx
./docs/data/material/components/steppers/TextMobileStepper.js
./docs/data/material/components/steppers/HorizontalLinearStepper.tsx
./docs/data/material/components/steppers/ProgressMobileStepper.tsx
./docs/data/material/components/steppers/steppers-zh.md
./docs/data/joy/guides/using-joy-ui-and-material-ui/using-joy-ui-and-material-ui.md
./docs/data/joy/guides/using-joy-ui-and-material-ui/using-joy-ui-and-material-ui-zh.md
./docs/data/joy/guides/using-joy-ui-and-material-ui/using-joy-ui-and-material-ui-pt.md
./docs/pages/material-ui/api/stepper.json
./docs/pages/material-ui/api/step-label.json
./docs/pages/material-ui/api/step-button.json
./docs/pages/material-ui/api/step.json
./docs/pages/material-ui/api/step-connector.json
./docs/pages/material-ui/api/step-content.json
./docs/pages/material-ui/api/mobile-stepper.json
./docs/pages/material-ui/api/step-icon.json
./packages/mui-codemod/src/v1.0.0/import-path.js
./packages/mui-codemod/src/v1.0.0/import-path.test/expected.js
./packages/mui-codemod/src/v1.0.0/import-path.test/actual.js
./packages/mui-codemod/src/v4.0.0/optimal-imports.test/expected.js
./packages/mui-codemod/src/v4.0.0/optimal-imports.test/actual.js
./packages/mui-codemod/src/v4.0.0/top-level-imports.test/expected.js
./packages/mui-codemod/src/v4.0.0/top-level-imports.test/actual.js
./packages/mui-codemod/src/v5.0.0/jss-to-styled.test/eighth.expected.js
./packages/mui-codemod/src/v5.0.0/jss-to-styled.test/eighth.actual.js
./packages/mui-codemod/src/v5.0.0/top-level-imports.test/expected.js
./packages/mui-codemod/src/v5.0.0/top-level-imports.test/actual.js
./packages/mui-material/src/Collapse/Collapse.js
./packages/mui-material/src/Collapse/Collapse.d.ts
./packages/mui-material/src/Step/Step.test.js
./packages/mui-material/src/Step/Step.d.ts
./packages/mui-material/src/Step/StepContext.ts
./packages/mui-material/src/Step/Step.js
./packages/mui-material/src/index.d.ts
./packages/mui-material/src/Stepper/index.d.ts
./packages/mui-material/src/Stepper/Stepper.d.ts
./packages/mui-material/src/Stepper/index.js
./packages/mui-material/src/Stepper/Stepper.test.tsx
./packages/mui-material/src/Stepper/stepperClasses.ts
./packages/mui-material/src/Stepper/Stepper.js
./packages/mui-material/src/Stepper/StepperContext.ts
./packages/mui-material/src/index.js
./packages/mui-material/src/StepIcon/StepIcon.d.ts
./packages/mui-material/src/MobileStepper/index.d.ts
./packages/mui-material/src/MobileStepper/mobileStepperClasses.ts
./packages/mui-material/src/MobileStepper/index.js
./packages/mui-material/src/MobileStepper/MobileStepper.d.ts
./packages/mui-material/src/MobileStepper/MobileStepper.js
./packages/mui-material/src/MobileStepper/MobileStepper.test.js
./packages/mui-material/src/styles/index.d.ts
./packages/mui-material/src/styles/experimental_extendTheme.js
./packages/mui-material/src/styles/zIndex.d.ts
./packages/mui-material/src/styles/experimental_extendTheme.d.ts
./packages/mui-material/src/styles/props.d.ts
./packages/mui-material/src/styles/overrides.d.ts
./packages/mui-material/src/styles/zIndex.js
./packages/mui-material/src/styles/components.d.ts
./packages/mui-material/src/StepButton/StepButton.test.js
./packages/mui-material/src/StepButton/StepButton.d.ts
./packages/mui-material/src/StepButton/StepButton.js
./packages/mui-material/src/StepContent/index.d.ts
./packages/mui-material/src/StepContent/StepContent.test.js
./packages/mui-material/src/StepContent/StepContent.d.ts
./packages/mui-material/src/StepContent/StepContent.spec.tsx
./packages/mui-material/src/StepContent/StepContent.js
./packages/mui-material/src/StepContent/index.js
./packages/mui-material/src/StepContent/stepContentClasses.ts
./packages/mui-material/src/StepConnector/StepConnector.d.ts
./packages/mui-material/src/StepConnector/index.d.ts

~~~

#### 3. bash

~~~
cd packages/mui-material/src; cat StepConnector/StepConnector.{js,d.ts} StepContent/StepContent.js StepLabel/StepLabel.js StepButton/StepButton.js MobileStepper/MobileStepper.js; ls StepConnector StepContent StepLabel StepButton; cat List/List.d.ts List/List.js; cat /testbed/package.json | head -90
~~~

**Result 3**

~~~
exit code 0, 0.2s
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import capitalize from '../utils/capitalize';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import StepperContext from '../Stepper/StepperContext';
import StepContext from '../Step/StepContext';
import { getStepConnectorUtilityClass } from './stepConnectorClasses';

const useUtilityClasses = (ownerState) => {
  const { classes, orientation, alternativeLabel, active, completed, disabled } = ownerState;

  const slots = {
    root: [
      'root',
      orientation,
      alternativeLabel && 'alternativeLabel',
      active && 'active',
      completed && 'completed',
      disabled && 'disabled',
    ],
    line: ['line', `line${capitalize(orientation)}`],
  };

  return composeClasses(slots, getStepConnectorUtilityClass, classes);
};

const StepConnectorRoot = styled('div', {
  name: 'MuiStepConnector',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.root,
      styles[ownerState.orientation],
      ownerState.alternativeLabel && styles.alternativeLabel,
      ownerState.completed && styles.completed,
    ];
  },
})(({ ownerState }) => ({
  flex: '1 1 auto',
  ...(ownerState.orientation === 'vertical' && {
    marginLeft: 12, // half icon
  }),
  ...(ownerState.alternativeLabel && {
    position: 'absolute',
    top: 8 + 4,
    left: 'calc(-50% + 20px)',
    right: 'calc(50% + 20px)',
  }),
}));

const StepConnectorLine = styled('span', {
  name: 'MuiStepConnector',
  slot: 'Line',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [styles.line, styles[`line${capitalize(ownerState.orientation)}`]];
  },
})(({ ownerState, theme }) => {
  const borderColor =
    theme.palette.mode === 'light' ? theme.palette.grey[400] : theme.palette.grey[600];
  return {
    display: 'block',
    borderColor: theme.vars ? theme.vars.palette.StepConnector.border : borderColor,
    ...(ownerState.orientation === 'horizontal' && {
      borderTopStyle: 'solid',
      borderTopWidth: 1,
    }),
    ...(ownerState.orientation === 'vertical' && {
      borderLeftStyle: 'solid',
      borderLeftWidth: 1,
      minHeight: 24,
    }),
  };
});

const StepConnector = React.forwardRef(function StepConnector(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStepConnector' });
  const { className, ...other } = props;

  const { alternativeLabel, orientation = 'horizontal' } = React.useContext(StepperContext);
  const { active, disabled, completed } = React.useContext(StepContext);

  const ownerState = { ...props, alternativeLabel, orientation, active, completed, disabled };
  const classes = useUtilityClasses(ownerState);

  return (
    <StepConnectorRoot
      className={clsx(classes.root, className)}
      ref={ref}
      ownerState={ownerState}
      {...other}
    >
      <StepConnectorLine className={classes.line} ownerState={ownerState} />
    </StepConnectorRoot>
  );
});

StepConnector.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default StepConnector;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { InternalStandardProps as StandardProps } from '..';
import { Theme } from '../styles';
import { StepConnectorClasses } from './stepConnectorClasses';

export type StepConnectorIcon = React.ReactElement | string | number;

export interface StepConnectorProps
  extends StandardProps<React.HTMLAttributes<HTMLDivElement>, 'children'> {
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<StepConnectorClasses>;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

export type StepConnectorClasskey = keyof NonNullable<StepConnectorProps['classes']>;

/**
 *
 * Demos:
 *
 * - [Steppers](https://mui.com/material-ui/react-stepper/)
 *
 * API:
 *
 * - [StepConnector API](https://mui.com/material-ui/api/step-connector/)
 */
export default function StepConnector(props: StepConnectorProps): JSX.Element;
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { unstable_composeClasses as composeClasses } from '@mui/base';
import styled from '../styles/styled';
import useThemeProps from '../styles/useThemeProps';
import Collapse from '../Collapse';
import StepperContext from '../Stepper/StepperContext';
import StepContext from '../Step/StepContext';
import { getStepContentUtilityClass } from './stepContentClasses';

const useUtilityClasses = (ownerState) => {
  const { classes, last } = ownerState;

  const slots = { root: ['root', last && 'last'], transition: ['transition'] };

  return composeClasses(slots, getStepContentUtilityClass, classes);
};

const StepContentRoot = styled('div', {
  name: 'MuiStepContent',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [styles.root, ownerState.last && styles.last];
  },
})(({ ownerState, theme }) => ({
  marginLeft: 12, // half icon
  paddingLeft: 8 + 12, // margin + half icon

...[22847 characters omitted]...
t useUtilityClasses = (ownerState) => {
  const { classes, disablePadding, dense, subheader } = ownerState;

  const slots = {
    root: ['root', !disablePadding && 'padding', dense && 'dense', subheader && 'subheader'],
  };

  return composeClasses(slots, getListUtilityClass, classes);
};

const ListRoot = styled('ul', {
  name: 'MuiList',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.root,
      !ownerState.disablePadding && styles.padding,
      ownerState.dense && styles.dense,
      ownerState.subheader && styles.subheader,
    ];
  },
})(({ ownerState }) => ({
  listStyle: 'none',
  margin: 0,
  padding: 0,
  position: 'relative',
  ...(!ownerState.disablePadding && {
    paddingTop: 8,
    paddingBottom: 8,
  }),
  ...(ownerState.subheader && {
    paddingTop: 0,
  }),
}));

const List = React.forwardRef(function List(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiList' });
  const {
    children,
    className,
    component = 'ul',
    dense = false,
    disablePadding = false,
    subheader,
    ...other
  } = props;

  const context = React.useMemo(() => ({ dense }), [dense]);

  const ownerState = {
    ...props,
    component,
    dense,
    disablePadding,
  };

  const classes = useUtilityClasses(ownerState);

  return (
    <ListContext.Provider value={context}>
      <ListRoot
        as={component}
        className={clsx(classes.root, className)}
        ref={ref}
        ownerState={ownerState}
        {...other}
      >
        {subheader}
        {children}
      </ListRoot>
    </ListContext.Provider>
  );
});

List.propTypes /* remove-proptypes */ = {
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
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * If `true`, compact vertical padding designed for keyboard and mouse input is used for
   * the list and list items.
   * The prop is available to descendant components as the `dense` context.
   * @default false
   */
  dense: PropTypes.bool,
  /**
   * If `true`, vertical padding is removed from the list.
   * @default false
   */
  disablePadding: PropTypes.bool,
  /**
   * The content of the subheader, normally `ListSubheader`.
   */
  subheader: PropTypes.node,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
};

export default List;
{
  "name": "@mui/monorepo",
  "version": "5.10.3",
  "private": true,
  "scripts": {
    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
    "deduplicate": "node scripts/deduplicate.js",
    "benchmark:browser": "yarn workspace benchmark browser",
    "build:codesandbox": "lerna run --parallel --scope \"@mui/*\" build",
    "release:version": "lerna version --no-changelog --no-push --no-git-tag-version --force-publish=@mui/core-downloads-tracker",
    "release:build": "lerna run --parallel --scope \"@mui/*\" build",
    "release:changelog": "node scripts/releaseChangelog",
    "release:publish": "lerna publish from-package --dist-tag latest --contents build",
    "release:publish:dry-run": "lerna publish from-package --dist-tag latest --contents build --registry=\"http://localhost:4873/\"",
    "release:tag": "node scripts/releaseTag",
    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts",
    "docs:build": "yarn workspace docs build",
    "docs:build-sw": "yarn workspace docs build-sw",
    "docs:build-color-preview": "babel-node scripts/buildColorTypes",
    "docs:deploy": "yarn workspace docs deploy",
    "docs:dev": "yarn workspace docs dev",
    "docs:export": "yarn workspace docs export",
    "docs:icons": "yarn workspace docs icons",
    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:start": "yarn workspace docs start",
    "docs:i18n": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/i18n.js",
    "docs:typescript": "yarn docs:typescript:formatted --watch",
    "docs:typescript:check": "yarn workspace docs typescript",
    "docs:typescript:formatted": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/formattedTSDemos",
    "docs:mdicons:synonyms": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/updateIconSynonyms",
    "extract-error-codes": "cross-env MUI_EXTRACT_ERROR_CODES=true lerna run --parallel build:modern",
    "template:screenshot": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/generateTemplateScreenshots",
    "install:codesandbox": "PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 yarn install --ignore-engines",
    "jsonlint": "node ./scripts/jsonlint.js",
    "lint": "eslint . --cache --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
    "lint:ci": "eslint . --report-unused-disable-directives --ext .js,.ts,.tsx --max-warnings 0",
    "stylelint": "stylelint --reportInvalidScopeDisables --reportNeedlessDisables docs/**/*.{js,ts,tsx}",
    "markdownlint": "markdownlint \"**/*.md\" --config .markdownlint.jsonc",
    "prettier": "node ./scripts/prettier.js",
    "prettier:all": "node ./scripts/prettier.js write",
    "size:snapshot": "node --max-old-space-size=4096 ./scripts/sizeSnapshot/create",
    "size:why": "yarn size:snapshot --analyze",
    "start": "yarn && yarn docs:dev",
    "t": "node test/cli.js",
    "test": "yarn lint && yarn typescript && yarn test:coverage",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
    "test:e2e:server": "serve test/e2e",
    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
    "test:regressions:server": "serve test/regressions",
    "test:umd": "node packages/mui-material/test/umd/run.js",
    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
    "test:argos": "node ./scripts/pushArgos.js",
    "typescript": "lerna run --no-bail --parallel typescript",
    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
    "validate-declarations": "babel-node --extensions \".ts\" scripts/validateTypescriptDeclarations.ts"
  },
  "devDependencies": {
    "@babel/cli": "^7.18.10",
    "@babel/core": "^7.18.13",
    "@babel/node": "^7.18.10",
    "@babel/plugin-proposal-class-properties": "^7.18.6",
    "@babel/plugin-proposal-object-rest-spread": "^7.18.9",
    "@babel/plugin-transform-object-assign": "^7.18.6",
    "@babel/plugin-transform-react-constant-elements": "^7.18.12",
    "@babel/plugin-transform-runtime": "^7.18.10",
    "@babel/preset-env": "^7.18.10",
    "@babel/preset-react": "^7.18.6",
    "@babel/register": "^7.18.9",
    "@emotion/react": "^11.10.0",
    "@emotion/styled": "^11.10.0",
    "@mnajdova/enzyme-adapter-react-18": "^0.2.0",
    "@octokit/rest": "^19.0.4",
    "@playwright/test": "1.25.1",
    "@rollup/plugin-replace": "^4.0.0",
    "@testing-library/dom": "^8.17.1",
    "@testing-library/react": "^13.3.0",

~~~

**Solver note**

~~~
The issue wants `ol`/`li` defaults and a `component` override, but the repo is on 5.10 while the issue targets v6, and the existing conformance tests require `div` by default. I'm checking how sibling components declare `component` next.


~~~

#### 4. bash

~~~
cd packages/mui-material/src; cat List/List.d.ts ListSubheader/ListSubheader.d.ts Paper/Paper.d.ts Step/Step.d.ts; grep -rn "StepProps\|StepperProps\|StepperClasskey\|StepClasskey" /testbed/packages/*/src /testbed/docs/{data,src} | grep -v "^/testbed/packages/mui-material/src/Step\(per\)\?/"; ls */*.spec.tsx; git log --oneline -8 -S"OverridableComponent<" -- '*.d.ts'
~~~

**Result 4**

~~~
exit code 0, 0.6s
import * as React from 'react';
import { SxProps } from '@mui/system';
import { Theme } from '..';
import { OverridableComponent, OverridableTypeMap, OverrideProps } from '../OverridableComponent';
import { ListClasses } from './listClasses';

export interface ListTypeMap<P = {}, D extends React.ElementType = 'ul'> {
  props: P & {
    /**
     * The content of the component.
     */
    children?: React.ReactNode;
    /**
     * Override or extend the styles applied to the component.
     */
    classes?: Partial<ListClasses>;
    /**
     * If `true`, compact vertical padding designed for keyboard and mouse input is used for
     * the list and list items.
     * The prop is available to descendant components as the `dense` context.
     * @default false
     */
    dense?: boolean;
    /**
     * If `true`, vertical padding is removed from the list.
     * @default false
     */
    disablePadding?: boolean;
    /**
     * The content of the subheader, normally `ListSubheader`.
     */
    subheader?: React.ReactNode;
    /**
     * The system prop that allows defining system overrides as well as additional CSS styles.
     */
    sx?: SxProps<Theme>;
  };
  defaultComponent: D;
}

/**
 * utility to create component types that inherit props from List.
 */
export interface ExtendListTypeMap<M extends OverridableTypeMap> {
  props: M['props'] & ListTypeMap['props'];
  defaultComponent: M['defaultComponent'];
}

export type ExtendList<M extends OverridableTypeMap> = OverridableComponent<ExtendListTypeMap<M>>;

/**
 *
 * Demos:
 *
 * - [Lists](https://mui.com/material-ui/react-list/)
 * - [Transfer list](https://mui.com/material-ui/react-transfer-list/)
 *
 * API:
 *
 * - [List API](https://mui.com/material-ui/api/list/)
 */
declare const List: ExtendList<ListTypeMap>;

export type ListProps<
  D extends React.ElementType = ListTypeMap['defaultComponent'],
  P = {},
> = OverrideProps<ListTypeMap<P, D>, D>;

export default List;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { Theme } from '..';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';
import { ListSubheaderClasses } from './listSubheaderClasses';

export interface ListSubheaderTypeMap<P = {}, D extends React.ElementType = 'li'> {
  props: P & {
    /**
     * The content of the component.
     */
    children?: React.ReactNode;
    /**
     * Override or extend the styles applied to the component.
     */
    classes?: Partial<ListSubheaderClasses>;
    /**
     * The color of the component. It supports those theme colors that make sense for this component.
     * @default 'default'
     */
    color?: 'default' | 'primary' | 'inherit';
    /**
     * If `true`, the List Subheader will not have gutters.
     * @default false
     */
    disableGutters?: boolean;
    /**
     * If `true`, the List Subheader will not stick to the top during scroll.
     * @default false
     */
    disableSticky?: boolean;
    /**
     * If `true`, the List Subheader is indented.
     * @default false
     */
    inset?: boolean;
    /**
     * The system prop that allows defining system overrides as well as additional CSS styles.
     */
    sx?: SxProps<Theme>;
  };
  defaultComponent: D;
}

/**
 *
 * Demos:
 *
 * - [Lists](https://mui.com/material-ui/react-list/)
 *
 * API:
 *
 * - [ListSubheader API](https://mui.com/material-ui/api/list-subheader/)
 */
declare const ListSubheader: OverridableComponent<ListSubheaderTypeMap>;

export type ListSubheaderProps<
  D extends React.ElementType = ListSubheaderTypeMap['defaultComponent'],
  P = {},
> = OverrideProps<ListSubheaderTypeMap<P, D>, D>;

export default ListSubheader;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { OverridableStringUnion } from '@mui/types';
import { Theme } from '../styles';
import { OverrideProps, OverridableComponent } from '../OverridableComponent';
import { PaperClasses } from './paperClasses';

export interface PaperPropsVariantOverrides {}

export interface PaperTypeMap<P = {}, D extends React.ElementType = 'div'> {
  props: P & {
    /**
     * The content of the component.
     */
    children?: React.ReactNode;
    /**
     * Override or extend the styles applied to the component.
     */
    classes?: Partial<PaperClasses>;
    /**
     * Shadow depth, corresponds to `dp` in the spec.
     * It accepts values between 0 and 24 inclusive.
     * @default 1
     */
    elevation?: number;
    /**
     * If `true`, rounded corners are disabled.
     * @default false
     */
    square?: boolean;
    /**
     * The system prop that allows defining system overrides as well as additional CSS styles.
     */
    sx?: SxProps<Theme>;
    /**
     * The variant to use.
     * @default 'elevation'
     */
    variant?: OverridableStringUnion<'elevation' | 'outlined', PaperPropsVariantOverrides>;
  };
  defaultComponent: D;
}

/**
 *
 * Demos:
 *
 * - [Cards](https://mui.com/material-ui/react-card/)
 * - [Paper](https://mui.com/material-ui/react-paper/)
 *
 * API:
 *
 * - [Paper API](https://mui.com/material-ui/api/paper/)
 */
declare const Paper: OverridableComponent<PaperTypeMap>;

export type PaperProps<
  D extends React.ElementType = PaperTypeMap['defaultComponent'],
  P = {},
> = OverrideProps<PaperTypeMap<P, D>, D>;

export default Paper;
import * as React from 'react';
import { SxProps } from '@mui/system';
import { InternalStandardProps as StandardProps, Theme } from '..';
import { StepClasses } from './stepClasses';

export interface StepProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {
  /**
   * Sets the step as active. Is passed to child components.
   */
  active?: boolean;
  /**
   * Should be `Step` sub-components such as `StepLabel`, `StepContent`.
   */
  children?: React.ReactNode;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<StepClasses>;
  /**
   * Mark the step as completed. Is passed to child components.
   */
  completed?: boolean;
  /**
   * If `true`, the step is disabled, will also disable the button if
   * `StepButton` is a child of `Step`. Is passed to child components.
   */
  disabled?: boolean;
  /**
   * Expand the step.
   * @default false
   */
  expanded?: boolean;
  /**
   * The position of the step.
   * The prop defaults to the value inherited from the parent Stepper component.
   */
  index?: number;
  /**
   * If `true`, the Step is displayed as rendered last.
   * The prop defaults to the value inherited from the parent Stepper component.
   */
  last?: boolean;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

export type StepClasskey = keyof NonNullable<StepProps['classes']>;

/**
 *
 * Demos:
 *
 * - [Steppers](https://mui.com/material-ui/react-stepper/)
 *
 * API:
 *
 * - [Step API](https://mui.com/material-ui/api/step/)
 */
export default function Step(props: StepProps): JSX.Element;
/testbed/packages/mui-material/src/MobileStepper/MobileStepper.d.ts:8:export interface MobileStepperProps extends StandardProps<PaperProps, 'children' | 'variant'> {
/testbed/packages/mui-material/src/MobileStepper/MobileStepper.d.ts:62:export default function MobileStepper(props: MobileStepperProps): JSX.Element;
/testbed/packages/mui-material/src/styles/props.d.ts:69:import { MobileStepperProps } from '../MobileStepper';
/testbed/packages/mui-material/src/styles/props.d.ts:96:import { StepperProps } from '../Stepper';
/testbed/packages/mui-material/src/styles/props.d.ts:97:import { StepProps } from '../Step';
/testbed/packages/mui-material/src/styles/props.d.ts:194:  MuiMobileStepper: MobileStepperProps;
/testbed/packages/mui-material/src/styles/props.d.ts:216:  MuiStep: StepProps;
/testbed/packages/mui-material/src/styles/props.d.ts:222:  MuiStepper: StepperProps;
/testbed/packages/mui-material/src/styles/overrides.d.ts:89:import { StepClasskey } from '../Step';
/testbed/packages/mui-material/src/styles/overrides.d.ts:94:import { StepperClasskey } from '../Stepper';
/testbed/packages/mui-material/src/styles/overrides.d.ts:226:  MuiStep: StepClasskey;
/testbed/packages/mui-material/src/styles/overrides.d.ts:232:  MuiStepper: StepperClasskey;
Accordion/Accordion.spec.tsx
AppBar/AppBar.spec.tsx
Autocomplete/Autocomplete.spec.tsx
Avatar/Avatar.spec.tsx
Badge/Badge.spec.tsx
BottomNavigation/BottomNavigation.spec.tsx
Box/Box.spec.tsx
Button/Button.spec.tsx
CardHeader/CardHeader.spec.tsx
Dialog/Dialog.spec.tsx
DialogContentText/DialogContentText.spec.tsx
DialogTitle/DialogTitle.spec.tsx
FilledInput/FilledInput.spec.tsx
GlobalStyles/GlobalStyles.spec.tsx
Grid/Grid.spec.tsx
Link/Link.spec.tsx
List/List.spec.tsx
ListItem/ListItem.spec.tsx
ListItemText/ListItemText.spec.tsx
MenuList/MenuList.spec.tsx
Modal/Modal.spec.tsx
Paper/Paper.spec.tsx
Popper/Popper.spec.tsx
ScopedCssBaseline/ScopedCssBaseline.spec.tsx
Select/Select.spec.tsx
Slider/Slider.spec.tsx
StepContent/StepContent.spec.tsx
TablePagination/TablePagination.spec.tsx
Tabs/Tabs.spec.tsx
TextField/TextField.spec.tsx
ToggleButton/ToggleButton.spec.tsx
Typography/typography.spec.tsx
colors/colors.spec.tsx
styles/CssVarsProvider.spec.tsx
styles/styled.spec.tsx
transitions/transition.spec.tsx
50c01822e3 [Dialog] The `component` prop is not available in `DialogTitleProps` (#32389)
49b3469442 [core] Rename directories to match the new package names (#28185)

~~~

#### 5. bash

~~~
cat docs/pages/material-ui/api/{step,stepper,list}.json; cat docs/translations/api-docs/step/step.json docs/translations/api-docs/stepper/stepper.json; ls docs/translations/api-docs/step; grep -n "component" docs/translations/api-docs/list/list.json; sed -n 1,140p test/utils/describeConformance.js; grep -n "MuiPaper\|Stepper" -r docs/data/material/components/steppers/steppers.md; cat packages/mui-material/src/StepContent/StepContent.spec.tsx; cat packages/mui-types/index.d.ts | head -60; cat packages/mui-material/src/OverridableComponent.d.ts; grep -n "typescript" packages/mui-material/package.json; grep -rn "component=\"" packages/mui-material/test/typescript/OverridableComponent.spec.tsx packages/mui-material/test/typescript/components.spec.tsx | head -20; grep -n -i step -r packages/mui-material/test/typescript
~~~

**Result 5**

~~~
exit code 0, 0.3s
{
  "props": {
    "active": { "type": { "name": "bool" } },
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "completed": { "type": { "name": "bool" } },
    "disabled": { "type": { "name": "bool" } },
    "expanded": { "type": { "name": "bool" } },
    "index": { "type": { "name": "custom", "description": "integer" } },
    "last": { "type": { "name": "bool" } },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    }
  },
  "name": "Step",
  "styles": {
    "classes": ["root", "horizontal", "vertical", "alternativeLabel", "completed"],
    "globalClasses": { "completed": "Mui-completed" },
    "name": "MuiStep"
  },
  "spread": true,
  "forwardsRefTo": "HTMLDivElement",
  "filename": "/packages/mui-material/src/Step/Step.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/material-ui/react-stepper/\">Steppers</a></li></ul>",
  "cssComponent": false
}
{
  "props": {
    "activeStep": { "type": { "name": "custom", "description": "integer" }, "default": "0" },
    "alternativeLabel": { "type": { "name": "bool" } },
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "connector": { "type": { "name": "element" }, "default": "<StepConnector />" },
    "nonLinear": { "type": { "name": "bool" } },
    "orientation": {
      "type": { "name": "enum", "description": "'horizontal'<br>&#124;&nbsp;'vertical'" },
      "default": "'horizontal'"
    },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    }
  },
  "name": "Stepper",
  "styles": {
    "classes": ["root", "horizontal", "vertical", "alternativeLabel"],
    "globalClasses": {},
    "name": "MuiStepper"
  },
  "spread": true,
  "forwardsRefTo": "HTMLDivElement",
  "filename": "/packages/mui-material/src/Stepper/Stepper.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/material-ui/react-stepper/\">Steppers</a></li></ul>",
  "cssComponent": false
}
{
  "props": {
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "component": { "type": { "name": "elementType" } },
    "dense": { "type": { "name": "bool" } },
    "disablePadding": { "type": { "name": "bool" } },
    "subheader": { "type": { "name": "node" } },
    "sx": {
      "type": {
        "name": "union",
        "description": "Array&lt;func<br>&#124;&nbsp;object<br>&#124;&nbsp;bool&gt;<br>&#124;&nbsp;func<br>&#124;&nbsp;object"
      }
    }
  },
  "name": "List",
  "styles": {
    "classes": ["root", "padding", "dense", "subheader"],
    "globalClasses": {},
    "name": "MuiList"
  },
  "spread": true,
  "forwardsRefTo": "HTMLUListElement",
  "filename": "/packages/mui-material/src/List/List.js",
  "inheritance": null,
  "demos": "<ul><li><a href=\"/material-ui/react-list/\">Lists</a></li>\n<li><a href=\"/material-ui/react-transfer-list/\">Transfer list</a></li></ul>",
  "cssComponent": false
}
{
  "componentDescription": "",
  "propDescriptions": {
    "active": "Sets the step as active. Is passed to child components.",
    "children": "Should be <code>Step</code> sub-components such as <code>StepLabel</code>, <code>StepContent</code>.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "completed": "Mark the step as completed. Is passed to child components.",
    "disabled": "If <code>true</code>, the step is disabled, will also disable the button if <code>StepButton</code> is a child of <code>Step</code>. Is passed to child components.",
    "expanded": "Expand the step.",
    "index": "The position of the step. The prop defaults to the value inherited from the parent Stepper component.",
    "last": "If <code>true</code>, the Step is displayed as rendered last. The prop defaults to the value inherited from the parent Stepper component.",
    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/getting-started/the-sx-prop/\">`sx` page</a> for more details."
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
    "alternativeLabel": {
      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>alternativeLabel={true}</code>"
    },
    "completed": {
      "description": "State class applied to {{nodeName}} if {{conditions}}.",
      "nodeName": "the root element",
      "conditions": "<code>completed={true}</code>"
    }
  }
}
{
  "componentDescription": "",
  "propDescriptions": {
    "activeStep": "Set the active step (zero based index). Set to -1 to disable all the steps.",
    "alternativeLabel": "If set to &#39;true&#39; and orientation is horizontal, then the step label will be positioned under the icon.",
    "children": "Two or more <code>&lt;Step /&gt;</code> components.",
    "classes": "Override or extend the styles applied to the component. See <a href=\"#css\">CSS API</a> below for more details.",
    "connector": "An element to be placed between each step.",
    "nonLinear": "If set the <code>Stepper</code> will not assist in controlling steps for linear flow.",
    "orientation": "The component orientation (layout flow direction).",
    "sx": "The system prop that
...[4692 characters omitted]...
ditional props to a documented component.
 * @param {React.ReactElement} element
 * @param {() => ConformanceOptions} getOptions
 */
export function testPropsSpread(element, getOptions) {
  it(`spreads props to the root component`, () => {
    // type def in ConformanceOptions
    const { inheritComponent, mount } = getOptions();
    if (inheritComponent === undefined) {
      throw new TypeError(
        'Unable to test props spread without `inheritComponent`. Either skip the test or pass a React element type.',
      );
    }

    const testProp = 'data-test-props-spread';
    const value = randomStringValue();

    const wrapper = mount(React.cloneElement(element, { [testProp]: value }));
    const root = findRootComponent(wrapper, { component: inheritComponent });

    expect(root.props()).to.have.property(testProp, value);
  });
}

/**
 * Tests that the `ref` of a component will return the correct instance
 *
 * This is determined by a given constructor i.e. a React.Component or HTMLElement for
 * components that forward their ref and attach it to a host component.
 * @param {React.ReactElement} element
 * @param {() => ConformanceOptions} getOptions
 */
export function describeRef(element, getOptions) {
  describe('ref', () => {
    it(`attaches the ref`, () => {
      // type def in ConformanceOptions
      const { inheritComponent, mount, refInstanceof } = getOptions();

      testRef(element, mount, (instance, wrapper) => {
        expect(instance).to.be.instanceof(refInstanceof);

        if (inheritComponent !== undefined && instance.nodeType === 1) {
          const rootHost = findOutermostIntrinsic(wrapper);
          expect(instance).to.equal(rootHost.instance());
        }
      });
3:title: React Stepper component
4:components: MobileStepper, Step, StepButton, StepConnector, StepContent, StepIcon, StepLabel, Stepper
9:# Stepper
11:<p class="description">Steppers convey progress through numbered steps. It provides a wizard-like workflow.</p>
13:Steppers display progress through a sequence of logical and numbered steps. They may also be used for navigation.
14:Steppers may display a transient feedback message after a step is saved.
17:- **Types of Steppers**: Horizontal, Vertical, Linear, Non-linear
22:**Note:** Steppers are no longer documented in the [Material Design guidelines](https://material.io/), but Material UI will continue to support them.
35:The `Stepper` can be controlled by passing the current step index (zero-based) as the `activeStep` prop. `Stepper` orientation is set using the `orientation` prop.
39:{{"demo": "HorizontalLinearStepper.js"}}
51:{{"demo": "HorizontalNonLinearStepper.js"}}
55:Labels can be placed below the step icon by setting the `alternativeLabel` prop on the `Stepper` component.
57:{{"demo": "HorizontalLinearAlternativeLabelStepper.js"}}
61:{{"demo": "HorizontalStepperWithError.js"}}
68:{{"demo": "CustomizedSteppers.js"}}
74:{{"demo": "VerticalLinearStepper.js"}}
95:{{"demo": "TextMobileStepper.js", "bg": true}}
102:{{"demo": "SwipeableTextMobileStepper.js", "bg": true}}
108:{{"demo": "DotsMobileStepper.js", "bg": true}}
114:{{"demo": "ProgressMobileStepper.js", "bg": true}}
import * as React from 'react';
import StepContent from '@mui/material/StepContent';
import Fade from '@mui/material/Fade';
import Collapse from '@mui/material/Collapse';
import Grow from '@mui/material/Grow';
import Slide from '@mui/material/Slide';
import Zoom from '@mui/material/Zoom';

<StepContent TransitionComponent={Fade}>Step Content</StepContent>;
<StepContent TransitionComponent={Collapse}>Step Content</StepContent>;
<StepContent TransitionComponent={Grow}>Step Content</StepContent>;
<StepContent TransitionComponent={Slide}>Step Content</StepContent>;
<StepContent TransitionComponent={Zoom}>Step Content</StepContent>;
import * as React from 'react';

// disable automatic export
export {};

/**
 * `T extends ConsistentWith<T, U>` means that where `T` has overlapping properties with
 * `U`, their value types do not conflict.
 *
 * @internal
 */
export type ConsistentWith<DecorationTargetProps, InjectedProps> = {
  [P in keyof DecorationTargetProps]: P extends keyof InjectedProps
    ? InjectedProps[P] extends DecorationTargetProps[P]
      ? DecorationTargetProps[P]
      : InjectedProps[P]
    : DecorationTargetProps[P];
};

/**
 * a function that takes {component} and returns a component that passes along
 * all the props to {component} except the {InjectedProps} and will accept
 * additional {AdditionalProps}
 */
export type PropInjector<InjectedProps, AdditionalProps = {}> = <
  C extends React.JSXElementConstructor<ConsistentWith<React.ComponentProps<C>, InjectedProps>>,
>(
  component: C,
) => React.JSXElementConstructor<
  DistributiveOmit<JSX.LibraryManagedAttributes<C, React.ComponentProps<C>>, keyof InjectedProps> &
    AdditionalProps
>;

/**
 * Remove properties `K` from `T`.
 * Distributive for union types.
 *
 * @internal
 */
export type DistributiveOmit<T, K extends keyof any> = T extends any ? Omit<T, K> : never;

/**
 * Generate a set of string literal types with the given default record `T` and
 * override record `U`.
 *
 * If the property value was `true`, the property key will be added to the
 * string union.
 *
 * @internal
 */
export type OverridableStringUnion<T extends string | number, U = {}> = GenerateStringUnion<
  Overwrite<Record<T, true>, U>
>;

/**
 * Like `T & U`, but using the value types from `U` where their properties overlap.
 *
 * @internal
 */
export type Overwrite<T, U> = DistributiveOmit<T, keyof U> & U;
import * as React from 'react';
import { DistributiveOmit } from '@mui/types';
import { StyledComponentProps } from './styles';

/**
 * A component whose root component can be controlled via a `component` prop.
 *
 * Adjusts valid props based on the type of `component`.
 */
export interface OverridableComponent<M extends OverridableTypeMap> {
  // If you make any changes to this interface, please make sure to update the
  // `OverridableComponent` type in `mui-types/index.d.ts` as well.
  // Also, there are types in MUI Base that have a similar shape to this interface
  // (e.g. SelectUnstyledType, OptionUnstyledType, etc.).
  <C extends React.ElementType>(
    props: {
      /**
       * The component used for the root node.
       * Either a string to use a HTML element or a component.
       */
      component: C;
    } & OverrideProps<M, C>,
  ): JSX.Element;
  (props: DefaultComponentProps<M>): JSX.Element;
}

/**
 * Props of the component if `component={Component}` is used.
 */
// prettier-ignore
export type OverrideProps<
  M extends OverridableTypeMap,
  C extends React.ElementType
> = (
  & BaseProps<M>
  & DistributiveOmit<React.ComponentPropsWithRef<C>, keyof BaseProps<M>>
);

/**
 * Props if `component={Component}` is NOT used.
 */
// prettier-ignore
export type DefaultComponentProps<M extends OverridableTypeMap> =
  & BaseProps<M>
  & DistributiveOmit<React.ComponentPropsWithRef<M['defaultComponent']>, keyof BaseProps<M>>;

/**
 * Props defined on the component (+ common material-ui props).
 */
// prettier-ignore
export type BaseProps<M extends OverridableTypeMap> =
  & M['props']
  & CommonProps;

/**
 * Props that are valid for material-ui components.
 */
// each component declares it's classes in a separate interface for proper JSDoc.
export interface CommonProps extends StyledComponentProps<never> {
  className?: string;
  style?: React.CSSProperties;
}

export interface OverridableTypeMap {
  props: {};
  defaultComponent: React.ElementType;
}
41:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
42:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"
packages/mui-material/test/typescript/OverridableComponent.spec.tsx:66:  component="button"
packages/mui-material/test/typescript/OverridableComponent.spec.tsx:74:  component="button"
packages/mui-material/test/typescript/OverridableComponent.spec.tsx:145:  component="div"
packages/mui-material/test/typescript/OverridableComponent.spec.tsx:169:  <Bar ref={ref} component="header" {...props} />
packages/mui-material/test/typescript/components.spec.tsx:117:      component="button"
packages/mui-material/test/typescript/components.spec.tsx:129:      component="button"
packages/mui-material/test/typescript/components.spec.tsx:208:      <Typography variant="h5" component="h2">
packages/mui-material/test/typescript/components.spec.tsx:212:      <Typography component="p">
packages/mui-material/test/typescript/components.spec.tsx:230:    <CardMedia image="src.png" component="div">
packages/mui-material/test/typescript/components.spec.tsx:234:      <Typography component="p">
packages/mui-material/test/typescript/components.spec.tsx:349:            component="a"
packages/mui-material/test/typescript/components.spec.tsx:592:        component="a"
packages/mui-material/test/typescript/styles.spec.tsx:30:      step: 3,
packages/mui-material/test/typescript/components.spec.tsx:52:  MobileStepper,
packages/mui-material/test/typescript/components.spec.tsx:780:const StepperTest = () =>
packages/mui-material/test/typescript/components.spec.tsx:781:  class DotsMobileStepper extends React.Component<{
packages/mui-material/test/typescript/components.spec.tsx:785:      activeStep: 0,
packages/mui-material/test/typescript/components.spec.tsx:790:        activeStep: this.state.activeStep + 1,
packages/mui-material/test/typescript/components.spec.tsx:796:        activeStep: this.state.activeStep - 1,
packages/mui-material/test/typescript/components.spec.tsx:803:        steps: 2,
packages/mui-material/test/typescript/components.spec.tsx:808:        <MobileStepper
packages/mui-material/test/typescript/components.spec.tsx:811:          steps={6}
packages/mui-material/test/typescript/components.spec.tsx:813:          activeStep={this.state.activeStep}
packages/mui-material/test/typescript/components.spec.tsx:864:        step: '1',

~~~

#### 6. bash

~~~
grep -n "componentProp" -B3 -A32 test/utils/describeConformance.js | sed -n 1,75p; cat packages/mui-material/src/ListSubheader/ListSubheader.test.js | head -30; cat packages/mui-material/src/List/List.spec.tsx; grep -n "StandardProps" -A22 packages/mui-material/src/index.d.ts | head -60; git log -3 --stat 50c01822e3 | head -30; grep -rln "Changing\|semantic\|## Accessibility" docs/data/material/components/*/*.md | grep -v -- '-\(pt\|zh\).md'; sed -n 60,95p docs/data/material/components/steppers/steppers.md; du -sh --exclude=node_modules --exclude=.git .
~~~

**Result 6**

~~~
exit code 0, 0.6s
587-}
588-
589-const fullSuite = {
590:  componentProp: testComponentProp,
591-  componentsProp: testComponentsProp,
592-  mergeClassName: testClassName,
593-  propsSpread: testPropsSpread,
594-  refForwarding: describeRef,
595-  rootClass: testRootClass,
596-  reactTestRenderer: testReactTestRenderer,
597-  themeDefaultProps: testThemeDefaultProps,
598-  themeStyleOverrides: testThemeStyleOverrides,
599-  themeVariants: testThemeVariants,
600-};
601-
602-/**
603- * Tests various aspects of a component that should be equal across MUI
604- * components.
605- * @param {React.ReactElement} minimalElement - the component with it's minimal required props
606- * @param {() => ConformanceOptions} getOptions
607- */
608-export default function describeConformance(minimalElement, getOptions) {
609-  describe('MUI component API', () => {
610-    const {
611-      after: runAfterHook = () => {},
612-      only = Object.keys(fullSuite),
613-      skip = [],
614-      wrapMount,
615-    } = getOptions();
616-
617-    const filteredTests = Object.keys(fullSuite).filter(
618-      (testKey) => only.indexOf(testKey) !== -1 && skip.indexOf(testKey) === -1,
619-    );
620-
621-    const baseMount = createMount();
622-    const mount = wrapMount !== undefined ? wrapMount(baseMount) : baseMount;
import * as React from 'react';
import { expect } from 'chai';
import { describeConformance, createRenderer } from 'test/utils';
import ListSubheader, { listSubheaderClasses as classes } from '@mui/material/ListSubheader';

describe('<ListSubheader />', () => {
  const { render } = createRenderer();

  describeConformance(<ListSubheader />, () => ({
    classes,
    inheritComponent: 'li',
    render,
    muiName: 'MuiListSubheader',
    refInstanceof: window.HTMLLIElement,
    testVariantProps: { disableGutters: true },
    skip: ['componentsProp'],
  }));

  it('should display primary color', () => {
    const { container } = render(<ListSubheader color="primary" />);

    expect(container.firstChild).to.have.class(classes.colorPrimary);
    expect(container.firstChild).to.have.class(classes.root);
  });

  it('should display inset class', () => {
    const { container } = render(<ListSubheader inset />);

    expect(container.firstChild).to.have.class(classes.inset);
    expect(container.firstChild).to.have.class(classes.root);
import * as React from 'react';
import List from '@mui/material/List';

// custom host
// https://github.com/mui/material-ui/issues/13746
{
  <List component="div" />;
  <List
    component="div"
    onChange={(event: React.FormEvent<HTMLDivElement>) => {
      event.currentTarget;
    }}
  />;
}
13:export type StandardProps<
14-  C,
15-  ClassKey extends string,
16-  Removals extends keyof C = never,
17-> = DistributiveOmit<C, 'classes' | Removals> &
18-  StyledComponentProps<ClassKey> & {
19-    className?: string;
20-    ref?: C extends { ref?: infer RefType } ? RefType : React.Ref<unknown>;
21-    style?: React.CSSProperties;
22-  };
23-
24-/**
25- * @internal
26- * ONLY USE FROM WITHIN mui/material-ui
27- *
28- * Internal helper type for conform (describeConformance) components
29- * However, we don't declare classes on this type.
30- * It is recommended to declare them manually with an interface so that each class can have a separate JSDoc.
31- */
32:export type InternalStandardProps<C, Removals extends keyof C = never> = DistributiveOmit<
33-  C,
34-  'classes' | Removals
35-> &
36-  // each component declares it's classes in a separate interface for proper JSDoc
37-  StyledComponentProps<never> & {
38-    ref?: C extends { ref?: infer RefType } ? RefType : React.Ref<unknown>;
39-    // TODO: Remove implicit props. Up to each component.
40-    className?: string;
41-    style?: React.CSSProperties;
42-  };
43-
44-export type PaletteMode = 'light' | 'dark';
45-export interface Color {
46-  50: string;
47-  100: string;
48-  200: string;
49-  300: string;
50-  400: string;
51-  500: string;
52-  600: string;
53-  700: string;
54-  800: string;
commit 50c01822e3428fced2bcd30147d68d1389b15c1e
Author: [author removed]
Date:   Thu Apr 21 08:46:29 2022 +0100

    [Dialog] The `component` prop is not available in `DialogTitleProps` (#32389)

 .../mui-material/src/DialogTitle/DialogTitle.d.ts  | 45 ++++++++++++++--------
 .../src/DialogTitle/DialogTitle.spec.tsx           |  8 ++++
 2 files changed, 38 insertions(+), 15 deletions(-)

commit 17b3695faf8d6f04b13a65cf47d64ea342b65de1
Author: [author removed]
Date:   Wed Apr 20 22:10:54 2022 +0300

    [docs] Change label on `FormControlLabelPlacement` (#32322)

 .../data/material/components/radio-buttons/FormControlLabelPlacement.js | 2 +-
 .../material/components/radio-buttons/FormControlLabelPlacement.tsx     | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)

commit 99469c284d03674a30321692b820b2528a9ab5c5
Author: [author removed]
Date:   Wed Apr 20 15:12:04 2022 +0700

    [Joy] Add `Radio`, `RadioGroup` components (#32279)

 docs/pages/experiments/joy/chip.tsx                | 116 ++++
 docs/pages/experiments/joy/radio.tsx               | 707 +++++++++++++++++++++
 packages/mui-joy/src/Chip/Chip.tsx                 |  43 +-
 packages/mui-joy/src/Chip/ChipProps.ts             |   2 +-
docs/data/material/components/accordion/accordion.md
docs/data/material/components/alert/alert.md
docs/data/material/components/autocomplete/autocomplete.md
docs/data/material/components/badges/badges.md
docs/data/material/components/breadcrumbs/breadcrumbs.md
docs/data/material/components/checkboxes/checkboxes.md
docs/data/material/components/chips/chips.md
docs/data/material/components/click-away-listener/click-away-listener.md
docs/data/material/components/dialogs/dialogs.md
docs/data/material/components/dividers/dividers.md
docs/data/material/components/icons/icons.md
docs/data/material/components/links/links.md
docs/data/material/components/modal/modal.md
docs/data/material/components/pagination/pagination.md
docs/data/material/components/radio-buttons/radio-buttons.md
docs/data/material/components/rating/rating.md
docs/data/material/components/selects/selects.md
docs/data/material/components/skeleton/skeleton.md
docs/data/material/components/slider/slider.md
docs/data/material/components/snackbars/snackbars.md
docs/data/material/components/speed-dial/speed-dial.md
docs/data/material/components/switches/switches.md
docs/data/material/components/tables/tables.md
docs/data/material/components/tabs/tabs.md
docs/data/material/components/text-fields/text-fields.md
docs/data/material/components/toggle-button/toggle-button.md
docs/data/material/components/tooltips/tooltips.md
docs/data/material/components/tree-view/tree-view.md
docs/data/material/components/typography/typography.md

{{"demo": "HorizontalStepperWithError.js"}}

### Customized horizontal stepper

Here is an example of customizing the component.
You can learn more about this in the [overrides documentation page](/material-ui/customization/how-to-customize/).

{{"demo": "CustomizedSteppers.js"}}

## Vertical stepper

Vertical steppers are designed for narrow screen sizes. They are ideal for mobile. All the features of the horizontal stepper can be implemented.

{{"demo": "VerticalLinearStepper.js"}}

### Performance

The content of a step is unmounted when closed.
If you need to make the content available to search engines or render expensive component trees inside your modal while optimizing for interaction responsiveness it might be a good idea to keep the step mounted with:

```jsx
<StepContent TransitionProps={{ unmountOnExit: false }} />
```

## Mobile stepper

This component implements a compact stepper suitable for a mobile device. It has more limited functionality than the vertical stepper. See [mobile steps](https://material.io/archive/guidelines/components/steppers.html#steppers-types-of-steps) for its inspiration.

The mobile stepper supports three variants to display progress through the available steps: text, dots, and progress.

### Text

The current step and total number of steps are displayed as text.

{{"demo": "TextMobileStepper.js", "bg": true}}
237M	.

~~~

#### 7. bash

~~~
cat scripts/generateProptypes.ts; grep -n "component = '" -A3 packages/mui-material/src/{ListSubheader,Paper,TableContainer}/*.js; grep -n "component" -B4 -A2 packages/mui-material/src/Container/Container.d.ts docs/pages/material-ui/api/{paper,table-container}.json; grep '"component"' docs/translations/api-docs/{list,paper}/*.json
~~~

**Result 7**

~~~
exit code 0, 0.2s
/* eslint-disable no-console */
import * as path from 'path';
import * as fse from 'fs-extra';
import * as ttp from 'typescript-to-proptypes';
import * as prettier from 'prettier';
import glob from 'fast-glob';
import * as _ from 'lodash';
import * as yargs from 'yargs';
import {
  fixBabelGeneratorIssues,
  fixLineEndings,
  getUnstyledFilename,
} from '../docs/scripts/helpers';

const useExternalPropsFromInputBase = [
  'autoComplete',
  'autoFocus',
  'color',
  'defaultValue',
  'disabled',
  'endAdornment',
  'error',
  'id',
  'inputProps',
  'inputRef',
  'margin',
  'maxRows',
  'minRows',
  'name',
  'onChange',
  'placeholder',
  'readOnly',
  'required',
  'rows',
  'startAdornment',
  'value',
];

/**
 * A map of components and their props that should be documented
 * but are not used directly in their implementation.
 *
 * TODO: In the future we want to remove them from the API docs in favor
 * of dynamically loading them. At that point this list should be removed.
 * TODO: typecheck values
 */
const useExternalDocumentation: Record<string, '*' | readonly string[]> = {
  Button: ['disableRipple'],
  // `classes` is always external since it is applied from a HOC
  // In DialogContentText we pass it through
  // Therefore it's considered "unused" in the actual component but we still want to document it.
  DialogContentText: ['classes'],
  DatePicker: '*',
  MobileDatePicker: '*',
  StaticDatePicker: '*',
  DesktopDatePicker: '*',
  TimePicker: '*',
  MobileTimePicker: '*',
  StaticTimePicker: '*',
  DesktopTimePicker: '*',
  DateTimePicker: '*',
  MobileDateTimePicker: '*',
  StaticDateTimePicker: '*',
  DesktopDateTimePicker: '*',
  DateRangePicker: '*',
  MobileDateRangePicker: '*',
  StaticDateRangePicker: '*',
  DesktopDateRangePicker: '*',
  FilledInput: useExternalPropsFromInputBase,
  IconButton: ['disableRipple'],
  Input: useExternalPropsFromInputBase,
  MenuItem: ['dense'],
  OutlinedInput: useExternalPropsFromInputBase,
  Radio: ['disableRipple', 'id', 'inputProps', 'inputRef', 'required'],
  Checkbox: ['defaultChecked'],
  Container: ['component'],
  Switch: [
    'checked',
    'defaultChecked',
    'disabled',
    'disableRipple',
    'edge',
    'id',
    'inputProps',
    'inputRef',
    'onChange',
    'required',
    'value',
  ],
  SwipeableDrawer: [
    'anchor',
    'hideBackdrop',
    'ModalProps',
    'PaperProps',
    'transitionDuration',
    'variant',
  ],
  Tab: ['disableRipple'],
  TextField: ['margin'],
  ToggleButton: ['disableRipple'],
};
const transitionCallbacks = [
  'onEnter',
  'onEntered',
  'onEntering',
  'onExit',
  'onExiting',
  'onExited',
];
/**
 * These are components that use props implemented by external components.
 * Those props have their own JSDoc which we don't want to emit in our docs
 * but do want them to have JSDoc in IntelliSense
 * TODO: In the future we want to ignore external docs on the initial load anyway
 * since they will be fetched dynamically.
 */
const ignoreExternalDocumentation: Record<string, readonly string[]> = {
  Button: ['focusVisibleClassName', 'type'],
  Collapse: transitionCallbacks,
  CardActionArea: ['focusVisibleClassName'],
  AccordionSummary: ['onFocusVisible'],
  Dialog: ['BackdropProps'],
  Drawer: ['BackdropProps'],
  Fab: ['focusVisibleClassName'],
  Fade: transitionCallbacks,
  Grow: transitionCallbacks,
  ListItem: ['focusVisibleClassName'],
  InputBase: ['aria-describedby'],
  Menu: ['PaperProps'],
  MenuItem: ['button', 'disabled', 'selected'],
  Slide: transitionCallbacks,
  SwipeableDrawer: ['anchor', 'hideBackdrop', 'ModalProps', 'PaperProps', 'variant'],
  TextField: ['hiddenLabel'],
  Zoom: transitionCallbacks,
};

function sortBreakpointsLiteralByViewportAscending(a: ttp.LiteralType, b: ttp.LiteralType) {
  // default breakpoints ordered by their size ascending
  const breakpointOrder: readonly unknown[] = ['"xs"', '"sm"', '"md"', '"lg"', '"xl"'];

  return breakpointOrder.indexOf(a.value) - breakpointOrder.indexOf(b.value);
}

function sortSizeByScaleAscending(a: ttp.LiteralType, b: ttp.LiteralType) {
  const sizeOrder: readonly unknown[] = ['"small"', '"medium"', '"large"'];
  return sizeOrder.indexOf(a.value) - sizeOrder.indexOf(b.value);
}

// Custom order of literal unions by component
const getSortLiteralUnions: ttp.InjectOptions['getSortLiteralUnions'] = (component, propType) => {
  if (
    component.name === 'Hidden' &&
    (propType.name === 'initialWidth' || propType.name === 'only')
  ) {
    return sortBreakpointsLiteralByViewportAscending;
  }

  if (propType.name === 'size') {
    return sortSizeByScaleAscending;
  }

  return undefined;
};

const tsconfig = ttp.loadConfig(path.resolve(__dirname, '../tsconfig.json'));

const prettierConfig = prettier.resolveConfig.sync(process.cwd(), {
  config: path.join(__dirname, '../prettier.config.js'),
});

async function generateProptypes(
  program: ttp.ts.Program,
  sourceFile: string,
  tsFile: string = sourceFile,
): Promise<void> {
  const proptypes = ttp.parseFromProgram(tsFile, program, {
    shouldResolveObject: ({ name }) => {
      if (
        name.toLowerCase().endsWith('classes') ||
        name === 'theme' ||
        (name.endsWith('Props') && name !== 'componentsProps')
      ) {
        return false;
      }
      return undefined;
    },
    checkDeclarations: true,
  });

  if (proptypes.body.length === 0) {
    return;
  }

  // exclude internal slot components, eg. ButtonRoot
  proptypes.body = proptypes.body.filter((data) => {
    if (data.propsFilename?.endsWith('.tsx')) {
      // only check for .tsx
      const match = data.propsFilename.match(/.*\/([A-Z][a-zA-Z]+)\.tsx/);
      if (match) {
        return data.name === match[1];
      }
    }
    return true;
  });

  proptypes.body.forEach((component) => {
    component.types.forEach((prop) => {
      if (
        !prop.jsDoc ||
        (ignoreExternalDocumentation[component.name] &&
          ignoreExternalDocumentation[component.name].includes(prop.name))
      ) {
        prop.jsDoc = '@ignore';
      }
    });
  });

  const sourceContent = await fse.readFile(sourceFile, 'utf8');

  const isTsFile = /(\.(ts|tsx))/.test(sourceFile);

  const unstyledFile = getUnstyledFilename(tsFile, true);
  const unstyledPropsFile = unstyledFile.replace('.d.ts', '.types.ts');

  const propsFile = tsFile.replace(/(\.d\.ts|\.tsx|\.ts)/g, 'Props.ts');
  const generatedForTypeScriptFile = sourceFile === tsFile;
  const result = ttp.inject(proptypes, sourceContent, {
    disablePropTypesTypeChecking: generatedForTypeScriptFile,
    babelOptions: {
      filename: sourceFile,
    },
    comment: [
      '----------------------------- Warning --------------------------------',
      '| These PropTypes are generated from the TypeScript type definitions |',
      isTsFile
        ? '|     To update them edit TypeScript types and run "yarn proptypes"  |'
        : '|     To update them edit the d.ts file and run "yarn proptypes"     |',
      '----------------------------------------------------------------------',
    ].join('\n'),
    ensureBabelPluginTransformReactRemovePropTypesIntegration: true,
    getSortLiteralUnions,
    reconcilePropTypes: (prop, previous, generated) => {
      const usedCustomValidator = previous !== undefined && !previous.startsWith('PropTypes');
      const ignoreGenerated =
        previous !== undefined &&
        previous.startsWith('PropTypes /* @typescript-to-proptypes-ignore */');

      if (
        ignoreGenerated &&
        // `ignoreGenerated` implies that `previous !== undefined`
        previous!
          .replace('PropTypes /* @typescript-to-proptypes-ignore */', 'PropTypes')
          .replace(/\s/g, '') === generated.replace(/\s/g, '')
      ) {
        throw new Error(
          `Unused \`@typescript-to-proptypes-ignore\` directive for prop '${prop.name}'.`,
        );
      }

      if (usedCustomValidator || ignoreGenerated) {
        // `usedCustomValidator` and `ignoreGenerated` narrow `previous` to `string`
        return previous!;
      }

      return generated;
    },
    shouldInclude: ({ component, prop }) => {
      if (prop.name === 'children') {
        return true;
      }
      let shouldDocument;
      const { name: componentName } = component;

      prop.filenames.forEach((filename) => {
        const isExternal = filename !== tsFile;
        const implementedByUnstyledVariant =
          filename === unstyledFile || filename === unstyledPropsFile;
        const implementedBySelfPropsFile = filename === propsFile;
        if (!isExternal || implementedByUnstyledVariant || implementedBySelfPropsFile) {
          shouldDocument = true;
        }
      });

      if (
        useExternalDocumentation[componentName] &&
        (useExternalDocumentation[componentName] === '*' ||
          useExternalDocumentation[componentName].includes(prop.name))
      ) {
        shouldDocument = true;
      }

      return shouldDocument;
    },
  });

  if (!result) {
    throw new Error('Unable to produce inject propTypes into code.');
  }

  const prettified = prettier.format(result, { ...prettierConfig, filepath: sourceFile });
  const formatted = fixBabelGeneratorIssues(prettified);
  const correctedLineEndings = fixLineEndings(sourceContent, formatted);

  await fse.writeFile(sourceFile, correctedLineEndings);
}

interface HandlerArgv {
  pattern: string;
}
async function run(argv: HandlerArgv) {
  const { pattern } = argv;

  const filePattern = new RegExp(pattern);
  if (pattern.length > 0) {
    console.log(`Only considering declaration files matching ${filePattern}`);
  }

  // Matches files where the folder and file both start with uppercase letters
  // Example: AppBar/AppBar.d.ts

  const allFiles = await Promise.all(
    [
      path.resolve(__dirname, '../packages/mui-system/src'),
      path.resolve(__dirname, '../packages/mui-base/src'),
      path.resolve(__dirname, '../packages/mui-material/src'),
      path.resolve(__dirname, '../packages/mui-lab/src'),
      path.resolve(__dirname, '../packages/mui-material-next/src'),
      path.resolve(__dirname, '../packages/mui-joy/src'),
    ].map((folderPath) =>
      glob('+([A-Z])*/+([A-Z])*.*@(d.ts|ts|tsx)', {
        absolute: true,
        cwd: folderPath,
      }),
    ),
  );

  const files = _.flatten(allFiles)
    .filter((filePath) => {
      const folderName = path.basename(path.dirname(filePath));
      const fileName = path.basename(filePath).replace(/(\.d\.ts|\.tsx|\.ts)/g, '');

      return (
        // Filter out files where the directory name and filename doesn't match
        // Example: Modal/ModalManager.d.ts
        fileName === folderName
      );
    })
    .filter((filePath) => {
      return filePattern.test(filePath);
    });
  // May not be able to understand all files due to mismatch in TS versions.
  // Check `programm.getSyntacticDiagnostics()` if referenced files could not be compiled.
  const program = ttp.createTSProgram(files, tsconfig);

  const promises = files.map<Promise<void>>(async (tsFile) => {
    const sourceFile = tsFile.includes('.d.ts') ? tsFile.replace('.d.ts', '.js') : tsFile;
    try {
      await generateProptypes(program, sourceFile, tsFile);
    } catch (error) {
      error.message = `${tsFile}: ${error.message}`;
      throw error;
    }
  });

  const results = await Promise.allSettled(promises);

  const fails = results.filter((result): result is PromiseRejectedResult => {
    return result.status === 'rejected';
  });

  fails.forEach((result) => {
    console.error(result.reason);
  });
  if (fails.length > 0) {
    process.exit(1);
  }
}

yargs
  .command({
    command: '$0',
    describe: 'Generates Component.propTypes from TypeScript declarations',
    builder: (command) => {
      return command.option('pattern', {
        default: '',
        describe: 'Only considers declaration files matching this pattern.',
        type: 'string',
      });
    },
    handler: run,
  })
  .help()
  .strict(true)
  .version(false)
  .parse();
packages/mui-material/src/ListSubheader/ListSubheader.js:74:    component = 'li',
packages/mui-material/src/ListSubheader/ListSubheader.js-75-    disableGutters = false,
packages/mui-material/src/ListSubheader/ListSubheader.js-76-    disableSticky = false,
packages/mui-material/src/ListSubheader/ListSubheader.js-77-    inset = false,
--
packages/mui-material/src/Paper/Paper.js:81:    component = 'div',
packages/mui-material/src/Paper/Paper.js-82-    elevation = 1,
packages/mui-material/src/Paper/Paper.js-83-    square = false,
packages/mui-material/src/Paper/Paper.js-84-    variant = 'elevation',
--
packages/mui-material/src/TableContainer/TableContainer.js:30:  const { className, component = 'div', ...other } = props;
packages/mui-material/src/TableContainer/TableContainer.js-31-
packages/mui-material/src/TableContainer/TableContainer.js-32-  const ownerState = {
packages/mui-material/src/TableContainer/TableContainer.js-33-    ...props,
packages/mui-material/src/Container/Container.d.ts-7-export interface ContainerTypeMap<P = {}, D extends React.ElementType = 'div'> {
packages/mui-material/src/Container/Container.d.ts-8-  props: P & {
packages/mui-material/src/Container/Container.d.ts-9-    children?: React.ReactNode;
packages/mui-material/src/Container/Container.d.ts-10-    /**
packages/mui-material/src/Container/Container.d.ts:11:     * Override or extend the styles applied to the component.
packages/mui-material/src/Container/Container.d.ts-12-     */
packages/mui-material/src/Container/Container.d.ts-13-    classes?: Partial<ContainerClasses>;
--
docs/pages/material-ui/api/paper.json-1-{
docs/pages/material-ui/api/paper.json-2-  "props": {
docs/pages/material-ui/api/paper.json-3-    "children": { "type": { "name": "node" } },
docs/pages/material-ui/api/paper.json-4-    "classes": { "type": { "name": "object" } },
docs/pages/material-ui/api/paper.json:5:    "component": { "type": { "name": "elementType" } },
docs/pages/material-ui/api/paper.json-6-    "elevation": { "type": { "name": "custom", "description": "integer" }, "default": "1" },
docs/pages/material-ui/api/paper.json-7-    "square": { "type": { "name": "bool" } },
--
docs/pages/material-ui/api/table-container.json-1-{
docs/pages/material-ui/api/table-container.json-2-  "props": {
docs/pages/material-ui/api/table-container.json-3-    "children": { "type": { "name": "node" } },
docs/pages/material-ui/api/table-container.json-4-    "classes": { "type": { "name": "object" } },
docs/pages/material-ui/api/table-container.json:5:    "component": { "type": { "name": "elementType" } },
docs/pages/material-ui/api/table-container.json-6-    "sx": {
docs/pages/material-ui/api/table-container.json-7-      "type": {
docs/translations/api-docs/list/list-pt.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",
docs/translations/api-docs/list/list-zh.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",
docs/translations/api-docs/list/list.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",
docs/translations/api-docs/paper/paper-pt.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",
docs/translations/api-docs/paper/paper-zh.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",
docs/translations/api-docs/paper/paper.json:    "component": "The component used for the root node. Either a string to use a HTML element or a component.",

~~~

**Assistant**

~~~
Every overridable sibling here (`List`, `Paper`, `ListSubheader`) uses the same pattern: a `TypeMap` with `OverridableComponent`, plus `as={component}`. I'm writing the tests first.
~~~

#### 8. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.test.js",
 "old": "    skip: ['componentProp', 'componentsProp'],\n  }));\n",
 "new": "    skip: ['componentsProp'],\n  }));\n\n  it('should render a div by default', () => {\n    const { container } = render(<Step />);\n\n    expect(container.firstChild).to.have.property('nodeName', 'DIV');\n  });\n\n  it('should render the element given by the `component` prop', () => {\n    const ref = React.createRef();\n    const { container } = render(\n      <Step component=\"li\" ref={ref}>\n        One\n      </Step>,\n    );\n\n    const step = container.firstChild;\n    expect(step).to.have.property('nodeName', 'LI');\n    expect(step).to.have.class(classes.root);\n    expect(step).not.to.have.attribute('component');\n    expect(ref.current).to.equal(step);\n  });\n\n  it('should render a custom component given by the `component` prop', () => {\n    const CustomStep = React.forwardRef(({ ownerState, ...props }, ref) => (\n      <li ref={ref} data-testid=\"custom\" {...props} />\n    ));\n    const { getByTestId } = render(<Step component={CustomStep}>One</Step>);\n\n    expect(getByTestId('custom')).to.have.class(classes.root);\n    expect(getByTestId('custom')).to.have.text('One');\n  });\n"
}
~~~

**Result 8**

~~~
Edited packages/mui-material/src/Step/Step.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.test.tsx",
 "old": "      skip: ['componentProp', 'componentsProp'],\n    }),\n  );\n",
 "new": "      skip: ['componentsProp'],\n    }),\n  );\n\n  describe('prop: component', () => {\n    it('should render divs by default', () => {\n      const { container } = render(\n        <Stepper activeStep={1}>\n          <Step key={1}>One</Step>\n          <Step key={2}>Two</Step>\n        </Stepper>,\n      );\n\n      expect(container.firstChild).to.have.property('nodeName', 'DIV');\n      container.querySelectorAll(`.${stepClasses.root}`).forEach((step) => {\n        expect(step).to.have.property('nodeName', 'DIV');\n      });\n    });\n\n    (['horizontal', 'vertical'] as const).forEach((orientation) => {\n      it(`should render an ordered list when ${orientation}`, () => {\n        const { getByRole, getAllByRole } = render(\n          <Stepper activeStep={1} component=\"ol\" orientation={orientation}>\n            <Step component=\"li\">One</Step>\n            <Step component=\"li\">Two</Step>\n          </Stepper>,\n        );\n\n        const list = getByRole('list');\n        expect(list).to.have.property('nodeName', 'OL');\n        expect(list).to.have.class(classes.root);\n        expect(list).to.have.class(classes[orientation]);\n        expect(list).not.to.have.attribute('component');\n\n        const steps = getAllByRole('listitem');\n        expect(steps).to.have.length(2);\n        expect(steps[0]).to.have.class(stepClasses.completed);\n        expect(steps[1]).to.have.text('Two');\n      });\n    });\n\n    it('should only contain list items with `alternativeLabel`', () => {\n      const { getByRole } = render(\n        <Stepper alternativeLabel component=\"ol\">\n          <Step component=\"li\">One</Step>\n          <Step component=\"li\">Two</Step>\n        </Stepper>,\n      );\n\n      expect(Array.from(getByRole('list').children).map((child) => child.nodeName)).to.deep.equal([\n        'LI',\n        'LI',\n      ]);\n    });\n\n    (['ol', 'ul'] as const).forEach((component) => {\n      it(`should remove the browser list styles of ${component}`, () => {\n        const { getByRole } = render(\n          <Stepper component={component}>\n            <Step component=\"li\">One</Step>\n          </Stepper>,\n        );\n\n        const style = window.getComputedStyle(getByRole('list'));\n        expect(style.listStyle).to.include('none');\n        expect(style.paddingLeft).to.equal('0px');\n        expect(style.marginTop).to.equal('0px');\n      });\n    });\n  });\n"
}
~~~

**Result 9**

~~~
Edited packages/mui-material/src/Stepper/Stepper.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.spec.tsx",
 "content": "import * as React from 'react';\nimport { expectType } from '@mui/types';\nimport Stepper, { StepperProps } from '@mui/material/Stepper';\n\nconst CustomComponent: React.FC<{ stringProp: string; numberProp: number }> = () => <div />;\n\n<Stepper component=\"ol\" />;\n<Stepper component={CustomComponent} stringProp=\"test\" numberProp={0} />;\n// @ts-expect-error missing stringProp and numberProp\n<Stepper component={CustomComponent} />;\n\n<Stepper\n  component=\"a\"\n  href=\"/\"\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLAnchorElement, MouseEvent>, typeof event>(event);\n  }}\n/>;\n\n<Stepper\n  ref={React.createRef<HTMLDivElement>()}\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLDivElement, MouseEvent>, typeof event>(event);\n  }}\n/>;\n\n// props that were accepted before the `component` prop was added\n<Stepper elevation={0} square variant=\"outlined\" />;\n\nconst props: StepperProps = { activeStep: 1, orientation: 'vertical', elevation: 0 };\n<Stepper {...props} />;\n\nconst listProps: StepperProps<'ol'> = { reversed: true };\n<Stepper component=\"ol\" {...listProps} />;\n"
}
~~~

**Result 10**

~~~
Created packages/mui-material/src/Stepper/Stepper.spec.tsx. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "packages/mui-material/src/Step/Step.spec.tsx",
 "content": "import * as React from 'react';\nimport { expectType } from '@mui/types';\nimport Step, { StepProps } from '@mui/material/Step';\n\nconst CustomComponent: React.FC<{ stringProp: string; numberProp: number }> = () => <div />;\n\n<Step component=\"li\" value={1} />;\n<Step component={CustomComponent} stringProp=\"test\" numberProp={0} />;\n// @ts-expect-error missing stringProp and numberProp\n<Step component={CustomComponent} />;\n\n<Step\n  component=\"a\"\n  href=\"/\"\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLAnchorElement, MouseEvent>, typeof event>(event);\n  }}\n/>;\n\n<Step\n  ref={React.createRef<HTMLDivElement>()}\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLDivElement, MouseEvent>, typeof event>(event);\n  }}\n/>;\n\nconst props: StepProps = { completed: true, index: 1 };\n<Step {...props} />;\n\nconst listItemProps: StepProps<'li'> = { value: 1 };\n<Step component=\"li\" {...listItemProps} />;\n"
}
~~~

**Result 11**

~~~
Created packages/mui-material/src/Step/Step.spec.tsx. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "npx cross-env NODE_ENV=test mocha packages/mui-material/src/Step/Step.test.js packages/mui-material/src/Stepper/Stepper.test.tsx 2>&1 | tail -150 | cut -c1-200 | head -120; git diff package.json; cat .mocharc.js",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 12.6s
         should render an ordered list when vertical:
     TestingLibraryElementError: Unable to find an element with the role "list"

There are no available roles.

Ignored nodes: comments, script, style
<body>
  <div />
  <div>
    <div
      class="MuiStepper-root MuiStepper-vertical emotion-client-render-9tmuzo-MuiStepper-root"
      component="ol"
    >
      <div
        class="MuiStep-root MuiStep-vertical Mui-completed emotion-client-render-8wcvy5-MuiStep-root"
        component="li"
      >
        One
      </div>
      <div
        class="MuiStepConnector-root MuiStepConnector-vertical Mui-active emotion-client-render-1pe7n21-MuiStepConnector-root"
      >
        <span
          class="MuiStepConnector-line MuiStepConnector-lineVertical emotion-client-render-8t49rw-MuiStepConnector-line"
        />
      </div>
      <div
        class="MuiStep-root MuiStep-vertical emotion-client-render-8wcvy5-MuiStep-root"
        component="li"
      >
        Two
      </div>
    </div>
  </div>
</body>
      at Object.getElementError (node_modules/@testing-library/dom/dist/config.js:40:19)
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:90:38
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:62:17
      at getByRole (node_modules/@testing-library/dom/dist/query-helpers.js:111:19)
      at Context.<anonymous> (packages/mui-material/src/Stepper/Stepper.test.tsx:53:22)
      at processImmediate (node:internal/timers:466:21)

  7) <Stepper />
       prop: component
         should only contain list items with `alternativeLabel`:
     TestingLibraryElementError: Unable to find an element with the role "list"

There are no available roles.

Ignored nodes: comments, script, style
<body>
  <div />
  <div>
    <div
      class="MuiStepper-root MuiStepper-horizontal MuiStepper-alternativeLabel emotion-client-render-10mg1vw-MuiStepper-root"
      component="ol"
    >
      <div
        class="MuiStep-root MuiStep-horizontal MuiStep-alternativeLabel emotion-client-render-n7tliy-MuiStep-root"
        component="li"
      >
        One
      </div>
      <div
        class="MuiStep-root MuiStep-horizontal MuiStep-alternativeLabel emotion-client-render-n7tliy-MuiStep-root"
        component="li"
      >
        <div
          class="MuiStepConnector-root MuiStepConnector-horizontal MuiStepConnector-alternativeLabel Mui-disabled emotion-client-render-zpcwqm-MuiStepConnector-root"
        >
          <span
            class="MuiStepConnector-line MuiStepConnector-lineHorizontal emotion-client-render-z7uhs0-MuiStepConnector-line"
          />
        </div>
        Two
      </div>
    </div>
  </div>
</body>
      at Object.getElementError (node_modules/@testing-library/dom/dist/config.js:40:19)
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:90:38
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:62:17
      at getByRole (node_modules/@testing-library/dom/dist/query-helpers.js:111:19)
      at Context.<anonymous> (packages/mui-material/src/Stepper/Stepper.test.tsx:74:25)
      at processImmediate (node:internal/timers:466:21)

  8) <Stepper />
       prop: component
         should remove the browser list styles of ol:
     TestingLibraryElementError: Unable to find an element with the role "list"

There are no available roles.

Ignored nodes: comments, script, style
<body>
  <div />
  <div>
    <div
      class="MuiStepper-root MuiStepper-horizontal emotion-client-render-m5vj9m-MuiStepper-root"
      component="ol"
    >
      <div
        class="MuiStep-root MuiStep-horizontal emotion-client-render-1bw0nnu-MuiStep-root"
        component="li"
      >
        One
      </div>
    </div>
  </div>
</body>
      at Object.getElementError (node_modules/@testing-library/dom/dist/config.js:40:19)
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:90:38
      at /testbed/node_modules/@testing-library/dom/dist/query-helpers.js:62:17
      at getByRole (node_modules/@testing-library/dom/dist/query-helpers.js:111:19)
      at Context.<anonymous> (packages/mui-material/src/Stepper/Stepper.test.tsx:88:47)
      at processImmediate (node:internal/timers:466:21)

  9) <Stepper />
       prop: component
         should remove the browser list styles of ul:
diff --git a/package.json b/package.json
index 9ec249c2fb..b332176814 100644
--- a/package.json
+++ b/package.json
@@ -88,19 +88,22 @@
     "@rollup/plugin-replace": "^4.0.0",
     "@testing-library/dom": "^8.17.1",
     "@testing-library/react": "^13.3.0",
-    "@types/chai": "^4.3.3",
+    "@types/chai": "^4.3.20",
     "@types/chai-dom": "^0.0.13",
     "@types/enzyme": "^3.10.12",
-    "@types/format-util": "^1.0.2",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^9.0.13",
     "@types/jsdom": "^16.2.15",
     "@types/lodash": "^4.14.184",
     "@types/mocha": "^9.1.1",
     "@types/prettier": "^2.7.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^18.0.17",
+    "@types/react-dom": "^19.1.8",
     "@types/react-is": "^17.0.3",
-    "@types/sinon": "^10.0.13",
+    "@types/sinon": "^10.0.20",
     "@types/stylis": "^4.0.2",
+    "@types/testing-library__react": "^10.2.0",
     "@types/webpack": "^5.28.0",
     "@types/yargs": "^17.0.11",
     "@typescript-eslint/eslint-plugin": "^5.32.0",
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
  timeout: (process.env.CIRCLECI === 'true' ? 5 : 2) * 1000, // Circle CI has low-performance CPUs.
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

**Assistant**

~~~
The failures are the issue itself: `component` reaches the DOM as an attribute. Now the source changes.
~~~

#### 13. bash

~~~
cat packages/mui-material/src/Stepper/index.d.ts packages/mui-material/src/Step/index.d.ts; grep -n "LANGUAGES\|-pt\|language" docs/scripts/buildApi.ts docs/scripts/buildApiUtils.ts docs/scripts/ApiBuilders/*.ts | head -20; grep -n "from '../Paper'\|PaperTypeMap\|ExtendPaper" -r packages/mui-material/src --include=*.d.ts
~~~

**Result 13**

~~~
exit code 0, 0.2s
export { default } from './Stepper';
export * from './Stepper';

export { default as stepperClasses } from './stepperClasses';
export * from './stepperClasses';

export { default as StepperContext } from './StepperContext';
export * from './StepperContext';
export { default } from './Step';
export * from './Step';

export { default as stepClasses } from './stepClasses';
export * from './stepClasses';

export { default as StepContext } from './StepContext';
export * from './StepContext';
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:13:import { LANGUAGES } from 'docs/src/modules/constants';
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:289:  function resolveApiDocsTranslationsComponentLanguagePath(language: typeof LANGUAGES[0]): string {
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:290:    const languageSuffix = language === 'en' ? '' : `-${language}`;
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:292:    return path.join(apiDocsTranslationPath, `${kebabCase(componentName)}${languageSuffix}.json`);
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:305:  LANGUAGES.forEach((language) => {
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:306:    if (language !== 'en') {
docs/scripts/ApiBuilders/ComponentApiBuilder.ts:309:          resolveApiDocsTranslationsComponentLanguagePath(language),
packages/mui-material/src/Alert/Alert.d.ts:5:import { PaperProps } from '../Paper';
packages/mui-material/src/Paper/index.d.ts:2:export type { PaperProps, PaperPropsVariantOverrides, PaperTypeMap } from './Paper';
packages/mui-material/src/Paper/Paper.d.ts:10:export interface PaperTypeMap<P = {}, D extends React.ElementType = 'div'> {
packages/mui-material/src/Paper/Paper.d.ts:55:declare const Paper: OverridableComponent<PaperTypeMap>;
packages/mui-material/src/Paper/Paper.d.ts:58:  D extends React.ElementType = PaperTypeMap['defaultComponent'],
packages/mui-material/src/Paper/Paper.d.ts:60:> = OverrideProps<PaperTypeMap<P, D>, D>;
packages/mui-material/src/Stepper/Stepper.d.ts:5:import { PaperProps } from '../Paper';
packages/mui-material/src/SnackbarContent/SnackbarContent.d.ts:5:import { PaperProps } from '../Paper';
packages/mui-material/src/MobileStepper/MobileStepper.d.ts:4:import { PaperProps } from '../Paper';
packages/mui-material/src/Accordion/Accordion.d.ts:5:import { PaperProps } from '../Paper';
packages/mui-material/src/Popover/Popover.d.ts:4:import { PaperProps } from '../Paper';
packages/mui-material/src/AppBar/AppBar.d.ts:6:import { PaperProps } from '../Paper';
packages/mui-material/src/styles/props.d.ts:76:import { PaperProps } from '../Paper';
packages/mui-material/src/styles/overrides.d.ts:75:import { PaperClassKey } from '../Paper';
packages/mui-material/src/Drawer/Drawer.d.ts:6:import { PaperProps } from '../Paper';
packages/mui-material/src/Dialog/Dialog.d.ts:4:import { PaperProps } from '../Paper';
packages/mui-material/src/Card/Card.d.ts:6:import { PaperProps } from '../Paper';

~~~

#### 14. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.js",
 "old": "    completed: completedProp,\n    disabled: disabledProp,\n    expanded = false,",
 "new": "    completed: completedProp,\n    component = 'div',\n    disabled: disabledProp,\n    expanded = false,"
}
~~~

**Result 14**

~~~
Edited packages/mui-material/src/Step/Step.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.js",
 "old": "    disabled,\n    expanded,\n  };",
 "new": "    disabled,\n    expanded,\n    component,\n  };"
}
~~~

**Result 15**

~~~
Edited packages/mui-material/src/Step/Step.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.js",
 "old": "    <StepRoot\n",
 "new": "    <StepRoot\n      as={component}\n"
}
~~~

**Result 16**

~~~
Edited packages/mui-material/src/Step/Step.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.js",
 "old": "  completed: PropTypes.bool,\n",
 "new": "  completed: PropTypes.bool,\n  /**\n   * The component used for the root node.\n   * Either a string to use a HTML element or a component.\n   */\n  component: PropTypes.elementType,\n"
}
~~~

**Result 17**

~~~
Edited packages/mui-material/src/Step/Step.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.js",
 "old": "    className,\n    connector = defaultConnector,",
 "new": "    className,\n    component = 'div',\n    connector = defaultConnector,"
}
~~~

**Result 18**

~~~
Edited packages/mui-material/src/Stepper/Stepper.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.js",
 "old": "    alternativeLabel,\n    orientation,\n  };",
 "new": "    alternativeLabel,\n    orientation,\n    component,\n  };"
}
~~~

**Result 19**

~~~
Edited packages/mui-material/src/Stepper/Stepper.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.js",
 "old": "      <StepperRoot\n",
 "new": "      <StepperRoot\n        as={component}\n"
}
~~~

**Result 20**

~~~
Edited packages/mui-material/src/Stepper/Stepper.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.js",
 "old": "  display: 'flex',\n",
 "new": "  display: 'flex',\n  // Reset the browser styles of lists, the step icons already display the numbers.\n  ...((ownerState.component === 'ol' || ownerState.component === 'ul') && {\n    listStyle: 'none',\n    margin: 0,\n    padding: 0,\n  }),\n"
}
~~~

**Result 21**

~~~
Edited packages/mui-material/src/Stepper/Stepper.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.js",
 "old": "  className: PropTypes.string,\n",
 "new": "  className: PropTypes.string,\n  /**\n   * The component used for the root node.\n   * Either a string to use a HTML element or a component.\n   */\n  component: PropTypes.elementType,\n"
}
~~~

**Result 22**

~~~
Edited packages/mui-material/src/Stepper/Stepper.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.d.ts",
 "old": "import { InternalStandardProps as StandardProps, Theme } from '..';\nimport { StepClasses } from './stepClasses';\n\nexport interface StepProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {\n  /**\n   * Sets the step as active. Is passed to child components.\n   */\n  active?: boolean;\n  /**\n   * Should be `Step` sub-components such as `StepLabel`, `StepContent`.\n   */\n  children?: React.ReactNode;\n  /**\n   * Override or extend the styles applied to the component.\n   */\n  classes?: Partial<StepClasses>;\n  /**\n   * Mark the step as completed. Is passed to child components.\n   */\n  completed?: boolean;\n  /**\n   * If `true`, the step is disabled, will also disable the button if\n   * `StepButton` is a child of `Step`. Is passed to child components.\n   */\n  disabled?: boolean;\n  /**\n   * Expand the step.\n   * @default false\n   */\n  expanded?: boolean;\n  /**\n   * The position of the step.\n   * The prop defaults to the value inherited from the parent Stepper component.\n   */\n  index?: number;\n  /**\n   * If `true`, the Step is displayed as rendered last.\n   * The prop defaults to the value inherited from the parent Stepper component.\n   */\n  last?: boolean;\n  /**\n   * The system prop that allows defining system overrides as well as additional CSS styles.\n   */\n  sx?: SxProps<Theme>;\n}\n\nexport type",
 "new": "import { Theme } from '..';\nimport { OverridableComponent, OverrideProps } from '../OverridableComponent';\nimport { StepClasses } from './stepClasses';\n\nexport interface StepTypeMap<P = {}, D extends React.ElementType = 'div'> {\n  props: P & {\n    /**\n     * Sets the step as active. Is passed to child components.\n     */\n    active?: boolean;\n    /**\n     * Should be `Step` sub-components such as `StepLabel`, `StepContent`.\n     */\n    children?: React.ReactNode;\n    /**\n     * Override or extend the styles applied to the component.\n     */\n    classes?: Partial<StepClasses>;\n    /**\n     * Mark the step as completed. Is passed to child components.\n     */\n    completed?: boolean;\n    /**\n     * If `true`, the step is disabled, will also disable the button if\n     * `StepButton` is a child of `Step`. Is passed to child components.\n     */\n    disabled?: boolean;\n    /**\n     * Expand the step.\n     * @default false\n     */\n    expanded?: boolean;\n    /**\n     * The position of the step.\n     * The prop defaults to the value inherited from the parent Stepper component.\n     */\n    index?: number;\n    /**\n     * If `true`, the Step is displayed as rendered last.\n     * The prop defaults to the value inherited from the parent Stepper component.\n     */\n    last?: boolean;\n    /**\n     * The system prop that allows defining system overrides as well as additional CSS styles.\n     */\n    sx?: SxProps<Theme>;\n  };\n  defaultComponent: D;\n}\n\nexport type StepProps<\n  D extends React.ElementType = StepTypeMap['defaultComponent'],\n  P = {},\n> = OverrideProps<StepTypeMap<P, D>, D>;\n\nexport type"
}
~~~

**Result 23**

~~~
Edited packages/mui-material/src/Step/Step.d.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.d.ts",
 "old": "export default function Step(props: StepProps): JSX.Element;",
 "new": "declare const Step: OverridableComponent<StepTypeMap>;\n\nexport default Step;"
}
~~~

**Result 24**

~~~
Edited packages/mui-material/src/Step/Step.d.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.d.ts",
 "old": "import { InternalStandardProps as StandardProps } from '..';\nimport { PaperProps } from '../Paper';\nimport { StepperClasses } from './stepperClasses';\n\nexport type Orientation = 'horizontal' | 'vertical';\n\nexport interface StepperProps extends StandardProps<PaperProps> {\n  /**\n   * Set the active step (zero based index).\n   * Set to -1 to disable all the steps.\n   * @default 0\n   */\n  activeStep?: number;\n  /**\n   * If set to 'true' and orientation is horizontal,\n   * then the step label will be positioned under the icon.\n   * @default false\n   */\n  alternativeLabel?: boolean;\n  /**\n   * Two or more `<Step />` components.\n   */\n  children?: React.ReactNode;\n  /**\n   * Override or extend the styles applied to the component.\n   */\n  classes?: Partial<StepperClasses>;\n  /**\n   * An element to be placed between each step.\n   * @default <StepConnector />\n   */\n  connector?: React.ReactElement<any, any> | null;\n  /**\n   * If set the `Stepper` will not assist in controlling steps for linear flow.\n   * @default false\n   */\n  nonLinear?: boolean;\n  /**\n   * The component orientation (layout flow direction).\n   * @default 'horizontal'\n   */\n  orientation?: Orientation;\n  /**\n   * The system prop that allows defining system overrides as well as additional CSS styles.\n   */\n  sx?: SxProps<Theme>;\n}\n",
 "new": "import { OverridableComponent, OverrideProps } from '../OverridableComponent';\nimport { PaperProps } from '../Paper';\nimport { StepperClasses } from './stepperClasses';\n\nexport type Orientation = 'horizontal' | 'vertical';\n\nexport interface StepperTypeMap<P = {}, D extends React.ElementType = 'div'> {\n  props: P &\n    Pick<PaperProps, 'elevation' | 'square' | 'variant'> & {\n      /**\n       * Set the active step (zero based index).\n       * Set to -1 to disable all the steps.\n       * @default 0\n       */\n      activeStep?: number;\n      /**\n       * If set to 'true' and orientation is horizontal,\n       * then the step label will be positioned under the icon.\n       * @default false\n       */\n      alternativeLabel?: boolean;\n      /**\n       * Two or more `<Step />` components.\n       */\n      children?: React.ReactNode;\n      /**\n       * Override or extend the styles applied to the component.\n       */\n      classes?: Partial<StepperClasses>;\n      /**\n       * An element to be placed between each step.\n       * @default <StepConnector />\n       */\n      connector?: React.ReactElement<any, any> | null;\n      /**\n       * If set the `Stepper` will not assist in controlling steps for linear flow.\n       * @default false\n       */\n      nonLinear?: boolean;\n      /**\n       * The component orientation (layout flow direction).\n       * @default 'horizontal'\n       */\n      orientation?: Orientation;\n      /**\n       * The system prop that allows defining system overrides as well as additional CSS styles.\n       */\n      sx?: SxProps<Theme>;\n    };\n  defaultComponent: D;\n}\n\nexport type StepperProps<\n  D extends React.ElementType = StepperTypeMap['defaultComponent'],\n  P = {},\n> = OverrideProps<StepperTypeMap<P, D>, D>;\n"
}
~~~

**Result 25**

~~~
Edited packages/mui-material/src/Stepper/Stepper.d.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.d.ts",
 "old": "export default function Stepper(props: StepperProps): JSX.Element;",
 "new": "declare const Stepper: OverridableComponent<StepperTypeMap>;\n\nexport default Stepper;"
}
~~~

**Result 26**

~~~
Edited packages/mui-material/src/Stepper/Stepper.d.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "docs/pages/material-ui/api/step.json",
 "old": "    \"completed\": { \"type\": { \"name\": \"bool\" } },\n",
 "new": "    \"completed\": { \"type\": { \"name\": \"bool\" } },\n    \"component\": { \"type\": { \"name\": \"elementType\" } },\n"
}
~~~

**Result 27**

~~~
Edited docs/pages/material-ui/api/step.json (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "docs/pages/material-ui/api/stepper.json",
 "old": "    \"classes\": { \"type\": { \"name\": \"object\" } },\n",
 "new": "    \"classes\": { \"type\": { \"name\": \"object\" } },\n    \"component\": { \"type\": { \"name\": \"elementType\" } },\n"
}
~~~

**Result 28**

~~~
Edited docs/pages/material-ui/api/stepper.json (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "docs/translations/api-docs/step/step.json",
 "old": "    \"completed\": \"Mark the step as completed. Is passed to child components.\",\n",
 "new": "    \"completed\": \"Mark the step as completed. Is passed to child components.\",\n    \"component\": \"The component used for the root node. Either a string to use a HTML element or a component.\",\n"
}
~~~

#### 30. edit

~~~
{
 "path": "docs/translations/api-docs/stepper/stepper.json",
 "old": "    \"connector\": \"An",
 "new": "    \"component\": \"The component used for the root node. Either a string to use a HTML element or a component.\",\n    \"connector\": \"An"
}
~~~

**Result 29**

~~~
Edited docs/translations/api-docs/step/step.json (1 replacement(s)).
~~~

**Result 30**

~~~
Edited docs/translations/api-docs/stepper/stepper.json (1 replacement(s)).
~~~

#### 31. bash

~~~
{
 "command": "npx cross-env NODE_ENV=test mocha 'packages/mui-material/src/Step*/*.test.{js,tsx}' 'packages/mui-material/src/MobileStepper/*.test.js' 2>&1 | tail -40 | cut -c1-200; npx prettier --check $(git diff --name-only | grep -E 'Step|step') packages/mui-material/src/Step*/*.spec.tsx; npx eslint --ext .js,.ts,.tsx packages/mui-material/src/Step packages/mui-material/src/Stepper; git status --short",
 "timeout_s": 400
}
~~~

#### 32. bash

~~~
{
 "command": "cd packages/mui-material; time npx tsc -p tsconfig.json --noEmit > /tmp/tsc.txt; wc -l /tmp/tsc.txt; grep -i step /tmp/tsc.txt; cut -d'(' -f1 /tmp/tsc.txt | sort | uniq -c | sort -rn | head",
 "timeout_s": 900
}
~~~

#### 33. bash

~~~
{
 "command": "rm -rf /tmp/c && mkdir /tmp/c && tar -c --exclude=./node_modules --exclude=./.git --exclude=./docs/public --exclude=./docs/.next . | tar -x -C /tmp/c && ln -s /testbed/node_modules /tmp/c/node_modules; cd /tmp/c && BABEL_ENV=development npx babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts --pattern 'mui-material/src/Step(per)?/' 2>&1 | tail -20; for f in Step Stepper; do diff /testbed/packages/mui-material/src/$f/$f.js packages/mui-material/src/$f/$f.js && echo same $f; done",
 "timeout_s": 600
}
~~~

**Result 31**

~~~
exit code 0, 17.1s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  ...........,,,,,...............,,,.......,,,............
  ,,,............,,,,,......,,,,,.........................
  ,,,,,...................................,,,,,

  123 passing (1s)
  34 pending

Checking formatting...
All matched files use Prettier code style!
 M docs/pages/material-ui/api/step.json
 M docs/pages/material-ui/api/stepper.json
 M docs/translations/api-docs/step/step.json
 M docs/translations/api-docs/stepper/stepper.json
 M package.json
 M packages/mui-material/src/Step/Step.d.ts
 M packages/mui-material/src/Step/Step.js
 M packages/mui-material/src/Step/Step.test.js
 M packages/mui-material/src/Stepper/Stepper.d.ts
 M packages/mui-material/src/Stepper/Stepper.js
 M packages/mui-material/src/Stepper/Stepper.test.tsx
 M yarn.lock
?? custom-reporter.js
?? packages/mui-material/src/Step/Step.spec.tsx
?? packages/mui-material/src/Stepper/Stepper.spec.tsx

~~~

**Result 32**

~~~
exit code 0, 49.4s

real	0m49.217s
user	1m2.315s
sys	0m1.868s
5 /tmp/tsc.txt
src/Step/Step.spec.tsx(15,13): error TS7006: Parameter 'event' implicitly has an 'any' type.
src/Step/Step.spec.tsx(16,79): error TS2345: Argument of type 'any' is not assignable to parameter of type 'never'.
src/Stepper/Stepper.spec.tsx(15,13): error TS7006: Parameter 'event' implicitly has an 'any' type.
src/Stepper/Stepper.spec.tsx(16,79): error TS2345: Argument of type 'any' is not assignable to parameter of type 'never'.
      2 src/Stepper/Stepper.spec.tsx
      2 src/Step/Step.spec.tsx
      1 ../../node_modules/@types/react-dom/test-utils/index.d.ts

~~~

**Result 33**

~~~
exit code 0, 16.0s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Only considering declaration files matching /mui-material\/src\/Step(per)?\//
same Step
same Stepper

~~~

**Solver note**

~~~
Runtime tests pass and the regenerated propTypes match my edits, but two spec lines fail on inferring the `event` type for `component="a"`. I'm checking whether existing overridable components hit the same problem and type-checking the docs that use them next.


~~~

#### 34. bash

~~~
{
 "command": "cd /tmp/c/packages/mui-material && cat > src/Zz.spec.tsx <<'E'\nimport * as React from 'react';\nimport List from '@mui/material/List';\nimport Paper from '@mui/material/Paper';\n<List component=\"a\" href=\"/\" onClick={(event) => { event.currentTarget; }} />;\n<Paper component=\"a\" href=\"/\" onClick={(event) => { event.currentTarget; }} />;\nE\nnpx tsc -p tsconfig.json --noEmit | grep Zz; grep -rn \"component=\\\"a\\\"\" -A5 src/*/*.spec.tsx | grep -i \"onclick\"; rm -rf /tmp/zz",
 "timeout_s": 600
}
~~~

#### 35. bash

~~~
{
 "command": "cd docs && grep '\"typescript\"' package.json; npx tsc -p tsconfig.json --noEmit > /tmp/docs.txt; wc -l /tmp/docs.txt; grep -i \"step\\|checkout\" /tmp/docs.txt | head",
 "timeout_s": 1500
}
~~~

**Result 34**

~~~
exit code 0, 41.3s
src/Zz.spec.tsx(4,40): error TS7006: Parameter 'event' implicitly has an 'any' type.
src/Zz.spec.tsx(5,41): error TS7006: Parameter 'event' implicitly has an 'any' type.
src/Step/Step.spec.tsx-15-  onClick={(event) => {
src/Stepper/Stepper.spec.tsx-15-  onClick={(event) => {

~~~

**Result 35**

~~~
exit code 0, 65.0s
    "typescript": "tsc -p tsconfig.json && tsc -p scripts/tsconfig.json",
5 /tmp/docs.txt

~~~

**Solver note**

~~~
`List` and `Paper` hit the same failure, so it's a known limitation of `OverridableComponent`; I'm annotating the event the way `List.spec.tsx` does and adding a short docs note about opting in.


~~~

#### 36. edit

~~~
{
 "path": "packages/mui-material/src/Step/Step.spec.tsx",
 "old": "  href=\"/\"\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLAnchorElement, MouseEvent>, typeof event>(event);\n  }}",
 "new": "  href=\"/\"\n  onClick={(event: React.MouseEvent<HTMLAnchorElement>) => {\n    event.currentTarget;\n  }}"
}
~~~

**Result 36**

~~~
Edited packages/mui-material/src/Step/Step.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. edit

~~~
{
 "path": "packages/mui-material/src/Stepper/Stepper.spec.tsx",
 "old": "  href=\"/\"\n  onClick={(event) => {\n    expectType<React.MouseEvent<HTMLAnchorElement, MouseEvent>, typeof event>(event);\n  }}",
 "new": "  href=\"/\"\n  onClick={(event: React.MouseEvent<HTMLAnchorElement>) => {\n    event.currentTarget;\n  }}"
}
~~~

**Result 37**

~~~
Edited packages/mui-material/src/Stepper/Stepper.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 38. edit

~~~
{
 "path": "docs/data/material/components/steppers/steppers.md",
 "old": "## Mobile stepper\n\n",
 "new": "## Accessibility\n\nBy default, the `Stepper` and `Step` components render `<div>` elements.\nUse the `component` prop to render an ordered list, so that screen readers can announce the number of steps and the position of each one:\n\n```jsx\n<Stepper component=\"ol\" alternativeLabel>\n  <Step component=\"li\">…</Step>\n  <Step component=\"li\">…</Step>\n</Stepper>\n```\n\nWithout `alternativeLabel`, the connectors are rendered between the steps, as direct children of the list.\nSet `connector={null}`, or provide a custom `connector` that renders an `<li>` element, to keep the list markup valid.\n\n## Mobile stepper\n\n"
}
~~~

**Result 38**

~~~
Edited docs/data/material/components/steppers/steppers.md (1 replacement(s)).
~~~

#### 39. bash

~~~
{
 "command": "cat /tmp/docs.txt | cut -c1-200; npx prettier --check docs/data/material/components/steppers/steppers.md packages/mui-material/src/Step*/*.spec.tsx; npx markdownlint docs/data/material/components/steppers/steppers.md --config .markdownlint.jsonc; npx eslint --ext .tsx,.js,.ts packages/mui-material/src/Step packages/mui-material/src/Stepper; cd packages/mui-material && npx tsc -p tsconfig.json --noEmit; npx tslint -p tsconfig.json \"src/Step*/*.{spec,d}.{ts,tsx}\"; rm -rf /tmp/c; git -C /testbed stash list; cd /testbed; git status --short",
 "timeout_s": 600
}
~~~

#### 40. bash

~~~
{
 "command": "mkdir -p /tmp/orig && for f in Step/Step.test.js Stepper/Stepper.test.tsx; do git show HEAD:packages/mui-material/src/$f > packages/mui-material/src/$(dirname $f)/Orig$(basename $f); done; npx cross-env NODE_ENV=test mocha packages/mui-material/src/Step/OrigStep.test.js packages/mui-material/src/Stepper/OrigStepper.test.tsx 2>&1 | tail -8; rm packages/mui-material/src/Step*/Orig*; git status --short | grep Orig",
 "timeout_s": 300
}
~~~

**Result 39**

~~~
exit code 0, 78.2s
../packages/typescript-to-proptypes/src/injector.ts(128,35): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
  Type 'object' is not assignable to type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(380,48): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(381,43): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(384,48): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
Checking formatting...
All matched files use Prettier code style!
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
 M docs/data/material/components/steppers/steppers.md
 M docs/pages/material-ui/api/step.json
 M docs/pages/material-ui/api/stepper.json
 M docs/translations/api-docs/step/step.json
 M docs/translations/api-docs/stepper/stepper.json
 M package.json
 M packages/mui-material/src/Step/Step.d.ts
 M packages/mui-material/src/Step/Step.js
 M packages/mui-material/src/Step/Step.test.js
 M packages/mui-material/src/Stepper/Stepper.d.ts
 M packages/mui-material/src/Stepper/Stepper.js
 M packages/mui-material/src/Stepper/Stepper.test.tsx
 M yarn.lock
?? custom-reporter.js
?? packages/mui-material/src/Step/Step.spec.tsx
?? packages/mui-material/src/Stepper/Stepper.spec.tsx

~~~

**Result 40**

~~~
exit code 1, 7.5s
including inaccessible elements by default


  .......,,,,,.............,,,,,..........

  30 passing (771ms)
  10 pending


~~~

**Assistant**

~~~
`Stepper` and `Step` now accept a `component` prop, so you can render the list markup from the issue: `<Stepper component="ol">` with `<Step component="li">`. Before this, `component` just ended up as an attribute on a `<div>`.

**The default is still `<div>`.** The issue asks for `<ol>`/`<li>` defaults in v6, but this repo is at 5.10. Changing them now would break refs, selectors and styles for existing users, and the current tests expect a `<div>`.

**What changed**
- **Components:** both render whatever `component` you pass, either an HTML element or a custom component. With `ol` or `ul`, `Stepper` also removes the browser's default list markers, margin and padding.
- **Types:** both use the same typing pattern as `List` and `Paper`, so props follow the chosen element. `StepperProps` still accepts `elevation`, `square` and `variant`. `StepProps` and `StepperProps` are now type aliases instead of interfaces, so any code that extends them through declaration merging would need updating.
- **Docs:** I updated the API pages and added a short Accessibility section to the Stepper page.

**Connectors can still break the list markup.** Without `alternativeLabel`, the connector `<div>`s sit between the `<li>`s, which isn't valid inside an `<ol>`. The docs note suggests `alternativeLabel`, `connector={null}` or a custom `<li>` connector. A `component` prop on `StepConnector` would be a sensible follow-up.

**Checks:** the original and new `Step` and `Stepper` tests pass, and the propTypes generator produces the same output as my edits. Type-checking `mui-material` and the docs shows no errors in the changed files; the few it reports are in `@types/react-dom` and `typescript-to-proptypes`, which I didn't touch. I haven't checked the list styling in a real browser.

I added test cases to the two existing test files, plus `Step.spec.tsx` and `Stepper.spec.tsx` for the types. As test files, these are left out of the patch.
~~~

Session completed.
