# mui__material-ui-26170

Local evaluation result: resolved.

Submitted patch SHA-256: `01a8806cbdca707bf4e0cd55c35a9186c81bcdbd5ce041d537e0647dd5fce2e9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; ls packages/material-ui-lab/src/TabList; cat packages/material-ui-lab/src/TabList/TabList.{js,tsx,d.ts,test.*} 2>/dev/null; grep -n '"test\|"typescript' package.json packages/material-ui-lab/package.json
~~~

**Result 1**

~~~
exit code 0, 0.7s
215794b567 [docs] Add new customized switch examples (#26096)
1b9514d28e Bump lodash from 4.17.19 to 4.17.21 in /framer/Material-UI.framerfx (#26167)
963f2e9e19 [withWidth] Remove API (#26136)
 M package.json
 M yarn.lock
?? custom-reporter.js
TabList.d.ts
TabList.js
TabList.test.js
index.d.ts
index.js
import * as React from 'react';
import PropTypes from 'prop-types';
import Tabs from '@material-ui/core/Tabs';
import { useTabContext, getTabId, getPanelId } from '../TabContext';

const TabList = React.forwardRef(function TabList(props, ref) {
  const { children: childrenProp, ...other } = props;
  const context = useTabContext();
  if (context === null) {
    throw new TypeError('No TabContext provided');
  }
  const children = React.Children.map(childrenProp, (child) => {
    return React.cloneElement(child, {
      // SOMEDAY: `Tabs` will set those themselves
      'aria-controls': getPanelId(context, child.props.value),
      id: getTabId(context, child.props.value),
    });
  });

  return (
    <Tabs {...other} ref={ref} value={context.value}>
      {children}
    </Tabs>
  );
});

TabList.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * A list of `<Tab />` elements.
   */
  children: PropTypes.arrayOf(PropTypes.element),
};

export default TabList;
import * as React from 'react';
import { TabsTypeMap } from '@material-ui/core/Tabs';
import { DistributiveOmit } from '@material-ui/types';
import { OverridableComponent, OverrideProps } from '@material-ui/core/OverridableComponent';

export interface TabListTypeMap<
  P = {},
  D extends React.ElementType = TabsTypeMap['defaultComponent']
> {
  props: P & {
    /**
     * A list of `<Tab />` elements.
     */
    children?: React.ReactElement[];
  } & DistributiveOmit<TabsTypeMap['props'], 'children' | 'value'>;
  defaultComponent: D;
}
/**
 *
 * Demos:
 *
 * - [Tabs](https://material-ui.com/components/tabs/)
 *
 * API:
 *
 * - [TabList API](https://material-ui.com/api/tab-list/)
 * - inherits [Tabs API](https://material-ui.com/api/tabs/)
 */
declare const TabList: OverridableComponent<TabListTypeMap>;

export type TabListClassKey = keyof NonNullable<TabListTypeMap['props']['classes']>;

export type TabListProps<
  D extends React.ElementType = TabListTypeMap['defaultComponent'],
  P = {}
> = OverrideProps<TabListTypeMap<P, D>, D>;

export default TabList;
// @ts-check
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender, createMount, describeConformance } from 'test/utils';
import Tab from '@material-ui/core/Tab';
import Tabs, { tabsClasses as classes } from '@material-ui/core/Tabs';
import TabList from './TabList';
import TabContext from '../TabContext';

describe('<TabList />', () => {
  const mount = createMount();
  const render = createClientRender();

  /**
   *
   * @param {React.ReactNode} node
   */
  function mountInContext(node) {
    const wrapper = mount(<TabContext value="0">{node}</TabContext>);
    return wrapper.childAt(0);
  }

  describeConformance(<TabList />, () => ({
    classes,
    inheritComponent: Tabs,
    /**
     * @param {React.ReactNode} node
     */
    render: (node) => render(<TabContext value="0">{node}</TabContext>),
    mount: mountInContext,
    refInstanceof: window.HTMLDivElement,
    // TODO: no idea why reactTestRenderer fails
    skip: [/** @type {'reactTestRenderer'} */ ('reactTestRenderer')],
  }));

  // outside of TabContext pass every test in Tabs

  it('provides the active value to Tab so that they can be indicated as selected', () => {
    const { getAllByRole } = render(
      <TabContext value="0">
        <TabList>
          <Tab value="0" />
          <Tab value="1" />
        </TabList>
      </TabContext>,
    );
    const [tabOne, tabTwo] = getAllByRole('tab');

    expect(tabOne).to.have.attribute('aria-selected', 'true');
    expect(tabTwo).to.have.attribute('aria-selected', 'false');
  });
});
package.json:44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
package.json:49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
package.json:50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
package.json:51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
package.json:52:    "test:e2e:server": "serve test/e2e",
package.json:53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
package.json:55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
package.json:56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
package.json:57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
package.json:58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
package.json:59:    "test:regressions:server": "serve test/regressions",
package.json:60:    "test:umd": "node packages/material-ui/test/umd/run.js",
package.json:61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:62:    "test:watch": "yarn test:unit --watch",
package.json:63:    "test:argos": "node ./scripts/pushArgos.js",
package.json:64:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
package.json:177:    "typescript": "^4.1.2",
package.json:225:    "test"
packages/material-ui-lab/package.json:35:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-lab/**/*.test.{js,ts,tsx}'",
packages/material-ui-lab/package.json:36:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json"

~~~

#### 2. bash

~~~
cd /testbed && grep -rnE "cloneElement\(" packages/material-ui-lab/src packages/material-ui/src packages/material-ui-unstyled/src --include=*.js --include=*.tsx | grep -v test; grep -n "null" packages/material-ui/src/Tabs/Tabs.test.js; grep -rn -i "null child\|accept.*null\|invalid child\|conditional" packages/material-ui*/src --include=*.test.*
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/TabList/TabList.js:13:    return React.cloneElement(child, {
packages/material-ui-lab/src/CalendarPicker/PickersFadeTransitionGroup.tsx:74:        React.cloneElement(element, {
packages/material-ui-lab/src/CalendarPicker/PickersSlideTransition.tsx:111:        React.cloneElement(element, {
packages/material-ui/src/SpeedDialIcon/SpeedDialIcon.js:81:      return React.cloneElement(icon, { className: newClassName });
packages/material-ui/src/Zoom/Zoom.js:124:        return React.cloneElement(children, {
packages/material-ui/src/ClickAwayListener/ClickAwayListener.tsx:207:  return <React.Fragment>{React.cloneElement(children, childrenProps)}</React.Fragment>;
packages/material-ui/src/Radio/Radio.js:106:      icon={React.cloneElement(defaultIcon, { fontSize: size === 'small' ? 'small' : 'medium' })}
packages/material-ui/src/Radio/Radio.js:107:      checkedIcon={React.cloneElement(defaultCheckedIcon, {
packages/material-ui/src/Chip/Chip.js:430:        React.cloneElement(deleteIconProp, {
packages/material-ui/src/Chip/Chip.js:444:    avatar = React.cloneElement(avatarProp, {
packages/material-ui/src/Chip/Chip.js:451:    icon = React.cloneElement(iconProp, {
packages/material-ui/src/ButtonGroup/ButtonGroup.js:232:        return React.cloneElement(child, {
packages/material-ui/src/BottomNavigation/BottomNavigation.js:82:        return React.cloneElement(child, {
packages/material-ui/src/SpeedDialAction/SpeedDialAction.js:190:        {React.cloneElement(fab, {
packages/material-ui/src/SpeedDial/SpeedDial.js:371:    return React.cloneElement(child, {
packages/material-ui/src/SpeedDial/SpeedDial.js:415:            ? React.cloneElement(icon, { open })
packages/material-ui/src/Stepper/Stepper.js:75:    return React.cloneElement(step, {
packages/material-ui/src/NativeSelect/NativeSelect.js:35:  return React.cloneElement(input, {
packages/material-ui/src/FormControlLabel/FormControlLabel.js:131:      {React.cloneElement(control, controlProps)}
packages/material-ui/src/Checkbox/Checkbox.js:107:      icon={React.cloneElement(icon, {
packages/material-ui/src/Checkbox/Checkbox.js:111:      checkedIcon={React.cloneElement(indeterminateIcon, {
packages/material-ui/src/Tooltip/Tooltip.js:616:      {React.cloneElement(children, childrenProps)}
packages/material-ui/src/StepButton/StepButton.js:76:    React.cloneElement(children, childProps)
packages/material-ui/src/AvatarGroup/AvatarGroup.js:137:          return React.cloneElement(child, {
packages/material-ui/src/ToggleButtonGroup/ToggleButtonGroup.js:164:        return React.cloneElement(child, {
packages/material-ui/src/Fade/Fade.js:123:        return React.cloneElement(children, {
packages/material-ui/src/Select/Select.js:60:  return React.cloneElement(InputComponent, {
packages/material-ui/src/Select/SelectInput.js:386:    return React.cloneElement(child, {
packages/material-ui/src/MenuList/MenuList.js:247:      return React.cloneElement(child, newChildProps);
packages/material-ui/src/Grow/Grow.js:183:        return React.cloneElement(children, {
packages/material-ui/src/ImageListItem/ImageListItem.js:131:          return React.cloneElement(child, {
packages/material-ui/src/Tabs/Tabs.js:626:    return React.cloneElement(child, {
packages/material-ui/src/Stack/Stack.js:27:      output.push(React.cloneElement(separator, { key: `separator-${index}` }));
packages/material-ui/src/Slide/Slide.js:229:        return React.cloneElement(children, {
packages/material-ui-unstyled/src/Portal/Portal.js:44:      return React.cloneElement(children, {
packages/material-ui-unstyled/src/ModalUnstyled/ModalUnstyled.js:280:          {React.cloneElement(children, childProps)}
packages/material-ui-unstyled/src/Unstable_TrapFocus/Unstable_TrapFocus.js:355:      {React.cloneElement(children, { ref: handleRef, onFocus })}
packages/material-ui-unstyled/src/SliderUnstyled/SliderValueLabelUnstyled.js:27:  return React.cloneElement(
141:    it('should accept a null child', () => {
144:          {null}
221:        expect(tabElements[0].querySelector(`.${classes.indicator}`)).to.equal(null);
222:        expect(tabElements[1].querySelector(`.${classes.indicator}`)).to.equal(null);
223:        expect(container.querySelector(`.${classes.indicator}`)).not.to.equal(null);
431:      expect(container.querySelector(baseSelector)).not.to.equal(null);
432:      expect(container.querySelector(selector)).to.equal(null);
packages/material-ui-lab/src/TreeView/TreeView.test.js:302:  it('should support conditional rendered tree items', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:109:  it('should allow conditional child', () => {
packages/material-ui-system/src/spacing.test.js:563:  it('should allow to conditionally set a value', () => {
packages/material-ui-utils/src/elementTypeAcceptingRef.test.tsx:53:    it('accepts nully values', () => {
packages/material-ui-utils/src/elementAcceptingRef.test.tsx:49:    it('accepts nully values', () => {
packages/material-ui/src/Step/Step.test.js:55:    it('should handle null children', () => {
packages/material-ui/src/ClickAwayListener/ClickAwayListener.test.js:335:  it('should handle null child', () => {
packages/material-ui/src/BottomNavigation/BottomNavigation.test.js:35:  it('renders with a null child', () => {
packages/material-ui/src/SpeedDial/SpeedDial.test.js:75:  it('should render with a null child', () => {
packages/material-ui/src/Stepper/Stepper.test.js:226:  it('renders with a null child', () => {
packages/material-ui/src/Menu/Menu.test.js:208:  it('ignores invalid children', () => {
packages/material-ui/src/Menu/Menu.test.js:213:        {/* testing conditional rendering */}
packages/material-ui/src/Select/Select.test.js:76:  it('should accept null child', () => {
packages/material-ui/src/MenuList/MenuList.test.js:32:    it('should support null children', () => {
packages/material-ui/src/Tabs/Tabs.test.js:141:    it('should accept a null child', () => {
packages/material-ui/src/RadioGroup/RadioGroup.test.js:193:  it('should accept invalid child', () => {

~~~

#### 3. bash

~~~
cd /testbed && sed -n 595,650p packages/material-ui/src/Tabs/Tabs.js; sed -n 130,155p packages/material-ui/src/Tabs/Tabs.test.js; sed -n 215,250p packages/material-ui/src/Stepper/Stepper.test.js; sed -n 55,90p packages/material-ui/src/Stepper/Stepper.js; grep -n -B4 "children?" packages/material-ui/src/Tabs/Tabs.d.ts packages/material-ui/src/Stepper/Stepper.d.ts packages/material-ui-lab/src/{TabPanel,TabContext,Timeline*}/*.d.ts; cat docs/pages/api-docs/tab-list.json; grep -rn "TabList" --include=*.spec.tsx --include=*.json --include=*.ts packages docs scripts -l | grep -v node_modules; grep -n "proptypes\|docs:api" package.json; grep -n "useTabContext\|getPanelId\|getTabId" -A8 packages/material-ui-lab/src/TabContext/TabContext.js; ls packages/material-ui-lab/src/*/*.spec.tsx; grep -n "isValidElement\|Children\." -r packages/material-ui-lab/src | grep -v test
~~~

**Result 3**

~~~
exit code 0, 0.4s
      className={clsx(classes.indicator, TabIndicatorProps.className)}
      styleProps={styleProps}
      style={{
        ...indicatorStyle,
        ...TabIndicatorProps.style,
      }}
    />
  );

  let childIndex = 0;
  const children = React.Children.map(childrenProp, (child) => {
    if (!React.isValidElement(child)) {
      return null;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: The Tabs component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    const childValue = child.props.value === undefined ? childIndex : child.props.value;
    valueToIndex.set(childValue, childIndex);
    const selected = childValue === value;

    childIndex += 1;
    return React.cloneElement(child, {
      fullWidth: variant === 'fullWidth',
      indicator: selected && !mounted && indicator,
      selected,
      selectionFollowsFocus,
      onChange,
      textColor,
      value: childValue,
      ...(childIndex === 1 && value === false && !child.props.tabIndex ? { tabIndex: 0 } : {}),
    });
  });

  const handleKeyDown = (event) => {
    const list = tabListRef.current;
    const currentFocus = ownerDocument(list).activeElement;
    // Keyboard navigation assumes that [role="tab"] are siblings
    // though we might warn in the future about nested, interactive elements
    // as a a11y violation
    const role = currentFocus.getAttribute('role');
    if (role !== 'tab') {
      return;
    }

    let previousItemKey = orientation === 'horizontal' ? 'ArrowLeft' : 'ArrowUp';
    let nextItemKey = orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
        <Tabs value={0} centered>
          <Tab />
          <Tab />
        </Tabs>,
      );
      const selector = `.${classes.flexContainer}.${classes.centered}`;
      expect(container.querySelector(selector).nodeName).to.equal('DIV');
    });
  });

  describe('prop: children', () => {
    it('should accept a null child', () => {
      const { getAllByRole } = render(
        <Tabs value={0}>
          {null}
          <Tab />
        </Tabs>,
      );
      expect(getAllByRole('tab')).to.have.lengthOf(1);
    });

    it('should support empty children', () => {
      render(<Tabs value={1} />);
    });

    it('puts the selected child in tab order', () => {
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

  it('should be able to force a state', () => {
    const { container } = render(
      <Stepper>
        <Step />
        <Step active />
        <Step />
      </Stepper>,
    );

    const steps = container.querySelectorAll(`.${stepClasses.root}`);

    expect(steps[0]).not.to.have.class(stepClasses.active);
    activeStep = 0,
    alternativeLabel = false,
    children,
    className,
    connector = defaultConnector,
    nonLinear = false,
    orientation = 'horizontal',
    ...other
  } = props;

  const styleProps = {
    ...props,
    alternativeLabel,
    orientation,
  };

  const classes = useUtilityClasses(styleProps);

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
        styleProps={styleProps}
        className={clsx(classes.root, className)}
packages/material-ui/src/Tabs/Tabs.d.ts-38-    centered?: boolean;
packages/material-ui/src/Tabs/Tabs.d.ts-39-    /**
packages/material-ui/src/Tabs/Tabs.d.ts-40-     * The content of the component.
packages/material-ui/src/Tabs/Tabs.d.ts-41-     */
packages/material-ui/src/Tabs/Tabs.d.ts:42:    children?: React.ReactNode;
--
packages/material-ui/src/Stepper/Stepper.d.ts-21-  alternativeLabel?: boolean;
packages/material-ui/src/Stepper/Stepper.d.ts-22-  /**
packages/material-ui/src/Stepper/Stepper.d.ts-23-   * Two or more `<Step />` components.
packages/material-ui/src/Stepper/Stepper.d.ts-24-   */
packages/material-ui/src/Stepper/Stepper.d.ts:25:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TabPanel/TabPanel.d.ts-8-export interface TabPanelProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {
packages/material-ui-lab/src/TabPanel/TabPanel.d.ts-9-  /**
packages/material-ui-lab/src/TabPanel/TabPanel.d.ts-10-   * The content of the component.
packages/material-ui-lab/src/TabPanel/TabPanel.d.ts-11-   */
packages/material-ui-lab/src/TabPanel/TabPanel.d.ts:12:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TabContext/TabContext.d.ts-8-export interface TabContextProps {
packages/material-ui-lab/src/TabContext/TabContext.d.ts-9-  /**
packages/material-ui-lab/src/TabContext/TabContext.d.ts-10-   * The content of the component.
packages/material-ui-lab/src/TabContext/TabContext.d.ts-11-   */
packages/material-ui-lab/src/TabContext/TabContext.d.ts:12:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.d.ts-7-  extends StandardProps<React.HTMLAttributes<HTMLSpanElement>> {
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.d.ts-8-  /**
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.d.ts-9-   * The content of the component.
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.d.ts-10-   */
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.d.ts:11:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineContent/TimelineContent.d.ts-6-export interface TimelineContentProps extends StandardProps<TypographyProps> {
packages/material-ui-lab/src/TimelineContent/TimelineContent.d.ts-7-  /**
packages/material-ui-lab/src/TimelineContent/TimelineContent.d.ts-8-   * The content of the component.
packages/material-ui-lab/src/TimelineContent/TimelineContent.d.ts-9-   */
packages/material-ui-lab/src/TimelineContent/TimelineContent.d.ts:10:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineDot/TimelineDot.d.ts-9-export interface TimelineDotProps extends StandardProps<React.HTMLAttributes<HTMLSpanElement>> {
packages/material-ui-lab/src/TimelineDot/TimelineDot.d.ts-10-  /**
packages/material-ui-lab/src/TimelineDot/TimelineDot.d.ts-11-   * The content of the component.
packages/material-ui-lab/src/TimelineDot/TimelineDot.d.ts-12-   */
packages/material-ui-lab/src/TimelineDot/TimelineDot.d.ts:13:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineItem/TimelineItem.d.ts-10-  position?: 'left' | 'right';
packages/material-ui-lab/src/TimelineItem/TimelineItem.d.ts-11-  /**
packages/material-ui-lab/src/TimelineItem/TimelineItem.d.ts-12-   * The content of the component.
packages/material-ui-lab/src/TimelineItem/TimelineItem.d.ts-13-   */
packages/material-ui-lab/src/TimelineItem/TimelineItem.d.ts:14:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.d.ts-6-export interface TimelineOppositeContentProps extends StandardProps<TypographyProps> {
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.d.ts-7-  /**
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.d.ts-8-   * The content of the component.
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.d.ts-9-   */
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.d.ts:10:  children?: React.ReactNode;
--
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.d.ts-7-  extends StandardProps<React.HTMLAttributes<HTMLDivElement>> {
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.d.ts-8-  /**
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.d.ts-9-   * The content of the component.
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.d.ts-10-   */
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.d.ts:11:  children?: React.ReactNode;
{
  "props": { "children": { "type": { "name": "arrayOf", "description": "Array&lt;element&gt;" } } },
  "name": "TabList",
  "styles": { "classes": [], "globalClasses": {}, "name": null },
  "spread": true,
  "forwardsRefTo": "HTMLDivElement",
  "filename": "/packages/material-ui-lab/src/TabList/TabList.js",
  "inheritance": { "component": "Tabs", "pathname": "/api/tabs/" },
  "demos": "<ul><li><a href=\"/components/tabs/\">Tabs</a></li></ul>",
  "styledComponent": true,
  "cssComponent": false
}
packages/material-ui-lab/src/themeAugmentation/props.d.ts
packages/material-ui-lab/src/themeAugmentation/overrides.d.ts
packages/material-ui-lab/src/themeAugmentation/components.d.ts
packages/material-ui-lab/src/TabList/index.d.ts
packages/material-ui-lab/src/TabList/TabList.d.ts
packages/material-ui-lab/src/index.d.ts
docs/pages/api-docs/tab-list.json
5:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
15:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
16:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js",
49:export function useTabContext() {
50-  return React.useContext(Context);
51-}
52-
53:export function getPanelId(context, value) {
54-  const { idPrefix } = context;
55-  if (idPrefix === null) {
56-    return null;
57-  }
58-  return `${context.idPrefix}-P-${value}`;
59-}
60-
61:export function getTabId(context, value) {
62-  const { idPrefix } = context;
63-  if (idPrefix === null) {
64-    return null;
65-  }
66-  return `${context.idPrefix}-T-${value}`;
67-}
packages/material-ui-lab/src/CalendarPicker/CalendarPicker.spec.tsx
packages/material-ui-lab/src/ClockPicker/ClockPicker.spec.tsx
packages/material-ui-lab/src/DatePicker/DatePicker.spec.tsx
packages/material-ui-lab/src/DateTimePicker/DateTimePicker.spec.tsx
packages/material-ui-lab/src/PickersDay/PickersDay.spec.tsx
packages/material-ui-lab/src/StaticDatePicker/StaticDatePicker.spec.tsx
packages/material-ui-lab/src/TimePicker/TimePicker.spec.tsx
packages/material-ui-lab/src/TabList/TabList.js:12:  const children = React.Children.map(childrenProp, (child) => {
packages/material-ui-lab/src/TimelineItem/TimelineItem.js:79:  React.Children.forEach(props.children, (child) => {

~~~

#### 4. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TabList/TabList.test.js",
 "old": "    expect(tabTwo).to.have.attribute('aria-selected', 'false');\n  });\n",
 "new": "    expect(tabTwo).to.have.attribute('aria-selected', 'false');\n  });\n\n  describe('prop: children', () => {\n    it('should accept a null child', () => {\n      const { getAllByRole } = render(\n        <TabContext value=\"0\">\n          <TabList>\n            <Tab value=\"0\" />\n            {null}\n          </TabList>\n        </TabContext>,\n      );\n      const tabs = getAllByRole('tab');\n\n      expect(tabs).to.have.lengthOf(1);\n      expect(tabs[0]).to.have.attribute('aria-selected', 'true');\n    });\n\n    it('should accept false and undefined children', () => {\n      const { getAllByRole } = render(\n        <TabContext value=\"1\">\n          <TabList>\n            {false}\n            <Tab value=\"0\" />\n            {undefined}\n            <Tab value=\"1\" />\n          </TabList>\n        </TabContext>,\n      );\n      const tabs = getAllByRole('tab');\n\n      expect(tabs).to.have.lengthOf(2);\n      expect(tabs[0]).to.have.attribute('aria-selected', 'false');\n      expect(tabs[1]).to.have.attribute('aria-selected', 'true');\n      expect(tabs[1].id).to.match(/-T-1$/);\n      expect(tabs[1].getAttribute('aria-controls')).to.match(/-P-1$/);\n    });\n\n    it('should accept a single child', () => {\n      const { getAllByRole } = render(\n        <TabContext value=\"0\">\n          <TabList>\n            <Tab value=\"0\" />\n          </TabList>\n        </TabContext>,\n      );\n\n      expect(getAllByRole('tab')).to.have.lengthOf(1);\n    });\n\n    it('should accept a mapped list next to a conditional child', () => {\n      const { getAllByRole } = render(\n        <TabContext value=\"1\">\n          <TabList>\n            {['0', '1'].map((value) => (\n              <Tab key={value} value={value} />\n            ))}\n            {null}\n          </TabList>\n        </TabContext>,\n      );\n\n      expect(getAllByRole('tab')).to.have.lengthOf(2);\n    });\n\n    it('should support empty children', () => {\n      const { queryAllByRole } = render(\n        <TabContext value=\"0\">\n          <TabList>{null}</TabList>\n        </TabContext>,\n      );\n\n      expect(queryAllByRole('tab')).to.have.lengthOf(0);\n    });\n  });\n"
}
~~~

**Result 4**

~~~
Edited /testbed/packages/material-ui-lab/src/TabList/TabList.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TabList/TabList.spec.tsx",
 "content": "import * as React from 'react';\nimport Tab from '@material-ui/core/Tab';\nimport TabList from '@material-ui/lab/TabList';\n\ndeclare const condition: boolean;\n\n<TabList />;\n<TabList>\n  <Tab value=\"0\" />\n</TabList>;\n<TabList>\n  <Tab value=\"0\" />\n  <Tab value=\"1\" />\n</TabList>;\n<TabList>\n  <Tab value=\"0\" />\n  {condition ? <Tab value=\"1\" /> : null}\n  {condition && <Tab value=\"2\" />}\n</TabList>;\n<TabList>\n  {['0', '1'].map((value) => (\n    <Tab key={value} value={value} />\n  ))}\n  {null}\n</TabList>;\n"
}
~~~

**Result 5**

~~~
Created /testbed/packages/material-ui-lab/src/TabList/TabList.spec.tsx. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui-lab/src/TabList/TabList.test.js 2>&1 | tail -90; cd packages/material-ui-lab; cat tsconfig.json; time npx tsc -p tsconfig.json 2>&1 | tail -30; cat ../../docs/pages/api-docs/tabs.json | head -14",
 "timeout_s": 900
}
~~~

**Result 6**

~~~
exit code 124 (went idle without ending and was stopped), 98.5s
    at next (/testbed/node_modules/mocha/lib/runner.js:594:14)
    at /testbed/node_modules/mocha/lib/runner.js:604:7
    at next (/testbed/node_modules/mocha/lib/runner.js:486:14)
    at Immediate._onImmediate (/testbed/node_modules/mocha/lib/runner.js:572:5)
    at processImmediate (node:internal/timers:466:21)

Stack:
    at VirtualConsole.<anonymous> (/testbed/node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
    at VirtualConsole.emit (node:events:513:28)
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:28)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3994:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4056:31)
    at beginWork$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23964:7)
    at performUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22776:12)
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
    at callback (/testbed/test/utils/createClientRender.tsx:277:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:276:38)
    at render (/testbed/test/utils/createClientRender.tsx:402:12)
    at Context.<anonymous> (/testbed/packages/material-ui-lab/src/TabList/TabList.test.js:102:32)
    at processImmediate (node:internal/timers:466:21)

console.error message #3:
  The above error occurred in the <ForwardRef(TabList)> component:

    at TabList (/testbed/packages/material-ui-lab/src/TabList/TabList.js:17:17)
    at TabContext (/testbed/packages/material-ui-lab/src/TabContext/TabContext.js:30:5)
    at Wrapper (/testbed/test/utils/createClientRender.tsx:189:5)

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://reactjs.org/link/error-boundaries to learn more about error boundaries.

Stack:
    at logCapturedError (/testbed/node_modules/react-dom/cjs/react-dom.development.js:20085:23)
    at update.callback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:20118:5)
    at callCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:12318:12)
    at commitUpdateQueue (/testbed/node_modules/react-dom/cjs/react-dom.development.js:12339:9)
    at commitLifeCycles (/testbed/node_modules/react-dom/cjs/react-dom.development.js:20736:11)
    at commitLayoutEffects (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23426:7)
    at HTMLUnknownElement.callCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3945:14)
    at HTMLUnknownElement.callTheUserObjectsOperation (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventListener.js:26:30)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:338:25)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3994:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4056:31)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23151:9)
    at unstable_runWithPriority (/testbed/node_modules/scheduler/cjs/scheduler.development.js:468:12)
    at runWithPriority$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:11276:10)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22990:3)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22329:3)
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
    at callback (/testbed/test/utils/createClientRender.tsx:277:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:276:38)
    at render (/testbed/test/utils/createClientRender.tsx:402:12)
    at Context.<anonymous> (/testbed/packages/material-ui-lab/src/TabList/TabList.test.js:102:32)
    at processImmediate (node:internal/timers:466:21)




{
  "extends": "../../tsconfig",
  "compilerOptions": {
    // @date-io libraries produce duplicate type `DateType`
    "skipLibCheck": true
  },
  "include": ["src/**/*", "test/**/*"]
}
  Overload 2 of 2, '(props: DefaultComponentProps<TabListTypeMap<{}, ExtendButtonBase<ButtonBaseTypeMap<{}, "button">>>>): Element', gave the following error.
    Type 'null' is not assignable to type 'ReactElement<any, string | JSXElementConstructor<any>>[] | undefined'.
src/TimePicker/shared.tsx(61,37): error TS2339: Property 'is12HourCycleInCurrentLocale' does not exist on type 'MuiPickersAdapter<unknown>'.
src/TimePicker/shared.tsx(76,26): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/TimePicker/shared.tsx(77,22): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/TimePicker/shared.tsx(78,22): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/YearPicker/YearPicker.test.tsx(15,40): error TS2322: Type 'typeof DateFnsUtils' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
src/internal/pickers/date-utils.test.ts(19,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(33,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(49,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(65,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(82,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(98,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(113,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(127,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(143,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(159,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(175,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.test.ts(193,7): error TS2322: Type 'AdapterClassToUse' is not assignable to type 'MuiPickersAdapter<Date>'.
src/internal/pickers/date-utils.ts(104,46): error TS2339: Property 'isWithinRange' does not exist on type 'MuiPickersAdapter<TDate>'.
src/internal/pickers/hooks/useMaskedInput.tsx(45,34): error TS2339: Property 'getFormatHelperText' does not exist on type 'MuiPickersAdapter<unknown>'.
src/internal/pickers/test-utils.tsx(45,33): error TS2419: Types of construct signatures are incompatible.
  Type 'new ({ locale, formats, }?: { formats?: Partial<DateIOFormats<string>> | undefined; locale?: Locale | undefined; } | undefined) => AdapterClassToUse' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
    Type 'AdapterClassToUse' is missing the following properties from type 'IUtils<unknown>': yearFormat, yearMonthFormat, dateTime12hFormat, dateTime24hFormat, and 12 more.
src/internal/pickers/test-utils.tsx(56,45): error TS2322: Type 'typeof AdapterClassToUse' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
src/internal/pickers/text-field-helper.test.ts(63,68): error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<unknown>'.
src/internal/pickers/text-field-helper.ts(29,13): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<TDate>'.
src/internal/pickers/text-field-helper.ts(65,41): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/internal/pickers/text-field-helper.ts(75,6): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/internal/pickers/text-field-helper.ts(81,29): error TS2339: Property 'lib' does not exist on type 'MuiPickersAdapter<unknown>'.

real	0m12.887s
user	0m16.860s
sys	0m1.117s
{
  "props": {
    "action": { "type": { "name": "custom", "description": "ref" } },
    "allowScrollButtonsMobile": { "type": { "name": "bool" } },
    "aria-label": { "type": { "name": "string" } },
    "aria-labelledby": { "type": { "name": "string" } },
    "centered": { "type": { "name": "bool" } },
    "children": { "type": { "name": "node" } },
    "classes": { "type": { "name": "object" } },
    "component": { "type": { "name": "elementType" } },
    "indicatorColor": {
      "type": { "name": "enum", "description": "'primary'<br>&#124;&nbsp;'secondary'" },
      "default": "'primary'"
    },

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new cases fail for the issue's reason, in both the runtime and the types. The date-io type errors were there before I changed anything. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TabList/TabList.js",
 "old": "(child) => {\n    return",
 "new": "(child) => {\n    if (!React.isValidElement(child)) {\n      return null;\n    }\n\n    return"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui-lab/src/TabList/TabList.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TabList/TabList.js",
 "old": "PropTypes.arrayOf(PropTypes.element)",
 "new": "PropTypes.node"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui-lab/src/TabList/TabList.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TabList/TabList.d.ts",
 "old": "React.ReactElement[]",
 "new": "React.ReactNode"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui-lab/src/TabList/TabList.d.ts (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/docs/pages/api-docs/tab-list.json",
 "old": "{ \"name\": \"arrayOf\", \"description\": \"Array&lt;element&gt;\" }",
 "new": "{ \"name\": \"node\" }"
}
~~~

**Result 10**

~~~
Edited /testbed/docs/pages/api-docs/tab-list.json (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/TabList/TabList.test.js 2>&1 | tail -50; npx eslint packages/material-ui-lab/src/TabList --ext .js,.ts,.tsx; npx prettier --check packages/material-ui-lab/src/TabList/* docs/pages/api-docs/tab-list.json; cd packages/material-ui-lab; npx tsc -p tsconfig.json 2>&1 | grep -c \"error TS\"; npx tsc -p tsconfig.json | grep -A5 \"src/Tab\"; cd /testbed; git status --short",
 "timeout_s": 900
}
~~~

**Result 11**

~~~
exit code 0, 35.3s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․

  11 passing (494ms)

Checking formatting...
All matched files use Prettier code style!
55
 M docs/pages/api-docs/tab-list.json
 M package.json
 M packages/material-ui-lab/src/TabList/TabList.d.ts
 M packages/material-ui-lab/src/TabList/TabList.js
 M packages/material-ui-lab/src/TabList/TabList.test.js
 M yarn.lock
?? custom-reporter.js
?? packages/material-ui-lab/src/TabList/TabList.spec.tsx

~~~

**Assistant**

~~~
`TabList` now ignores children that aren't valid elements, so conditionally rendering a `Tab` no longer throws. `Tabs` already handled this the same way.

**The fix**
- **`TabList.js`**: `null`, `false` and `undefined` children are skipped before the tab ids are added.
- **Types and prop types**: `children` in `TabList.d.ts` is now `React.ReactNode` instead of an array of elements, and the prop type is `node`. Without this, conditional children would still have failed type-checking. A single `Tab` child, or a mapped list next to a conditional one, is now accepted too.
- **API docs**: I updated `docs/pages/api-docs/tab-list.json` by hand to match, and did not run the prop-types or docs generators.

**Tests**
- I added cases to `TabList.test.js` for `null`, `false`/`undefined`, a single child, a mapped list with a conditional child, and an empty list. The conditional-child case failed before the fix, and all 11 tests in the file now pass.
- A new `TabList.spec.tsx` checks the types, and it no longer produces any errors.
- Both are test files, so they are left out of the patch.

Type-checking the lab package still reports 55 errors, none of them in the `Tab*` components. The ones I looked at are date-picker adapter type mismatches that were there before this change.
~~~

Session completed.
