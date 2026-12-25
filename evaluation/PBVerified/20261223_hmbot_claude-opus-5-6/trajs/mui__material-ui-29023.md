# mui__material-ui-29023

Local evaluation result: resolved.

Submitted patch SHA-256: `aefa02671198ebd6be8fbf17dcae49480807a1b281645c5a5c4418199f3cf2ac`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd packages/mui-material/src/Tooltip; ls; git log --oneline -5 -- .; sed -n 1,60p Tooltip.js; sed -n 200,900p Tooltip.js; cat Tooltip.d.ts
~~~

**Result 1**

~~~
exit code 0, 0.2s
Tooltip.d.ts
Tooltip.js
Tooltip.test.js
index.d.ts
index.js
tooltipClasses.ts
640219f9b1 [Tooltip] Correct inconsistent prop precedence (#29132)
08458734df [Popper] Move from mui-material to mui-core (#28923)
18423828eb [transitions] Mark `children` as required where nullish `children` would crash at runtime (#29028)
f98d52b1fc [Tooltip] Allow overriding internal components and their props (#28692)
ffabc891d3 [test] Assert on user-select that has the same value across browsers (#28378)
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { elementAcceptingRef } from '@mui/utils';
import { unstable_composeClasses as composeClasses, appendOwnerState } from '@mui/core';
import { alpha } from '@mui/system';
import styled from '../styles/styled';
import useTheme from '../styles/useTheme';
import useThemeProps from '../styles/useThemeProps';
import capitalize from '../utils/capitalize';
import Grow from '../Grow';
import Popper from '../Popper';
import useEventCallback from '../utils/useEventCallback';
import useForkRef from '../utils/useForkRef';
import useId from '../utils/useId';
import useIsFocusVisible from '../utils/useIsFocusVisible';
import useControlled from '../utils/useControlled';
import tooltipClasses, { getTooltipUtilityClass } from './tooltipClasses';

function round(value) {
  return Math.round(value * 1e5) / 1e5;
}

const useUtilityClasses = (ownerState) => {
  const { classes, disableInteractive, arrow, touch, placement } = ownerState;

  const slots = {
    popper: ['popper', !disableInteractive && 'popperInteractive', arrow && 'popperArrow'],
    tooltip: [
      'tooltip',
      arrow && 'tooltipArrow',
      touch && 'touch',
      `tooltipPlacement${capitalize(placement.split('-')[0])}`,
    ],
    arrow: ['arrow'],
  };

  return composeClasses(slots, getTooltipUtilityClass, classes);
};

const TooltipPopper = styled(Popper, {
  name: 'MuiTooltip',
  slot: 'Popper',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.popper,
      !ownerState.disableInteractive && styles.popperInteractive,
      ownerState.arrow && styles.popperArrow,
      !ownerState.open && styles.popperClose,
    ];
  },
})(({ theme, ownerState, open }) => ({
  zIndex: theme.zIndex.tooltip,
  pointerEvents: 'none', // disable jss-rtl plugin
  ...(!ownerState.disableInteractive && {
    pointerEvents: 'auto',
  }),
  ...(!open && {
  '&::before': {
    content: '""',
    margin: 'auto',
    display: 'block',
    width: '100%',
    height: '100%',
    backgroundColor: 'currentColor',
    transform: 'rotate(45deg)',
  },
}));

let hystersisOpen = false;
let hystersisTimer = null;

export function testReset() {
  hystersisOpen = false;
  clearTimeout(hystersisTimer);
}

function composeEventHandler(handler, eventHandler) {
  return (event) => {
    if (eventHandler) {
      eventHandler(event);
    }
    handler(event);
  };
}

// TODO v6: Remove PopperComponent, PopperProps, TransitionComponent and TransitionProps.
const Tooltip = React.forwardRef(function Tooltip(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTooltip' });
  const {
    arrow = false,
    children,
    classes: classesProp,
    components = {},
    componentsProps = {},
    describeChild = false,
    disableFocusListener = false,
    disableHoverListener = false,
    disableInteractive: disableInteractiveProp = false,
    disableTouchListener = false,
    enterDelay = 100,
    enterNextDelay = 0,
    enterTouchDelay = 700,
    followCursor = false,
    id: idProp,
    leaveDelay = 0,
    leaveTouchDelay = 1500,
    onClose,
    onOpen,
    open: openProp,
    placement = 'bottom',
    PopperComponent: PopperComponentProp,
    PopperProps = {},
    title,
    TransitionComponent: TransitionComponentProp = Grow,
    TransitionProps,
    ...other
  } = props;

  const theme = useTheme();
  const isRtl = theme.direction === 'rtl';

  const [childNode, setChildNode] = React.useState();
  const [arrowRef, setArrowRef] = React.useState(null);
  const ignoreNonTouchEvents = React.useRef(false);

  const disableInteractive = disableInteractiveProp || followCursor;

  const closeTimer = React.useRef();
  const enterTimer = React.useRef();
  const leaveTimer = React.useRef();
  const touchTimer = React.useRef();

  const [openState, setOpenState] = useControlled({
    controlled: openProp,
    default: false,
    name: 'Tooltip',
    state: 'open',
  });

  let open = openState;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    const { current: isControlled } = React.useRef(openProp !== undefined);

    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (
        childNode &&
        childNode.disabled &&
        !isControlled &&
        title !== '' &&
        childNode.tagName.toLowerCase() === 'button'
      ) {
        console.error(
          [
            'MUI: You are providing a disabled `button` child to the Tooltip component.',
            'A disabled element does not fire events.',
            "Tooltip needs to listen to the child element's events to display the title.",
            '',
            'Add a simple wrapper element, such as a `span`.',
          ].join('\n'),
        );
      }
    }, [title, childNode, isControlled]);
  }

  const id = useId(idProp);

  const prevUserSelect = React.useRef();
  const stopTouchInteraction = React.useCallback(() => {
    if (prevUserSelect.current !== undefined) {
      document.body.style.WebkitUserSelect = prevUserSelect.current;
      prevUserSelect.current = undefined;
    }
    clearTimeout(touchTimer.current);
  }, []);

  React.useEffect(() => {
    return () => {
      clearTimeout(closeTimer.current);
      clearTimeout(enterTimer.current);
      clearTimeout(leaveTimer.current);
      stopTouchInteraction();
    };
  }, [stopTouchInteraction]);

  const handl
...[11289 characters omitted]...
---------------------------
  /**
   * If `true`, adds an arrow to the tooltip.
   * @default false
   */
  arrow: PropTypes.bool,
  /**
   * Tooltip reference element.
   */
  children: elementAcceptingRef.isRequired,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The components used for each slot inside the Tooltip.
   * Either a string to use a HTML element or a component.
   * @default {}
   */
  components: PropTypes.shape({
    Arrow: PropTypes.elementType,
    Popper: PropTypes.elementType,
    Tooltip: PropTypes.elementType,
    Transition: PropTypes.elementType,
  }),
  /**
   * The props used for each slot inside the Tooltip.
   * @default {}
   */
  componentsProps: PropTypes.object,
  /**
   * Set to `true` if the `title` acts as an accessible description.
   * By default the `title` acts as an accessible label for the child.
   * @default false
   */
  describeChild: PropTypes.bool,
  /**
   * Do not respond to focus-visible events.
   * @default false
   */
  disableFocusListener: PropTypes.bool,
  /**
   * Do not respond to hover events.
   * @default false
   */
  disableHoverListener: PropTypes.bool,
  /**
   * Makes a tooltip not interactive, i.e. it will close when the user
   * hovers over the tooltip before the `leaveDelay` is expired.
   * @default false
   */
  disableInteractive: PropTypes.bool,
  /**
   * Do not respond to long press touch events.
   * @default false
   */
  disableTouchListener: PropTypes.bool,
  /**
   * The number of milliseconds to wait before showing the tooltip.
   * This prop won't impact the enter touch delay (`enterTouchDelay`).
   * @default 100
   */
  enterDelay: PropTypes.number,
  /**
   * The number of milliseconds to wait before showing the tooltip when one was already recently opened.
   * @default 0
   */
  enterNextDelay: PropTypes.number,
  /**
   * The number of milliseconds a user must touch the element before showing the tooltip.
   * @default 700
   */
  enterTouchDelay: PropTypes.number,
  /**
   * If `true`, the tooltip follow the cursor over the wrapped element.
   * @default false
   */
  followCursor: PropTypes.bool,
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * The number of milliseconds to wait before hiding the tooltip.
   * This prop won't impact the leave touch delay (`leaveTouchDelay`).
   * @default 0
   */
  leaveDelay: PropTypes.number,
  /**
   * The number of milliseconds after the user stops touching an element before hiding the tooltip.
   * @default 1500
   */
  leaveTouchDelay: PropTypes.number,
  /**
   * Callback fired when the component requests to be closed.
   *
   * @param {React.SyntheticEvent} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the component requests to be open.
   *
   * @param {React.SyntheticEvent} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * If `true`, the component is shown.
   */
  open: PropTypes.bool,
  /**
   * Tooltip placement.
   * @default 'bottom'
   */
  placement: PropTypes.oneOf([
    'bottom-end',
    'bottom-start',
    'bottom',
    'left-end',
    'left-start',
    'left',
    'right-end',
    'right-start',
    'right',
    'top-end',
    'top-start',
    'top',
  ]),
  /**
   * The component used for the popper.
   * @default Popper
   */
  PopperComponent: PropTypes.elementType,
  /**
   * Props applied to the [`Popper`](/api/popper/) element.
   * @default {}
   */
  PopperProps: PropTypes.object,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.object,
  /**
   * Tooltip title. Zero-length titles string are never displayed.
   */
  title: PropTypes /* @typescript-to-proptypes-ignore */.node.isRequired,
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   * @default Grow
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Props applied to the transition element.
   * By default, the element is based on this [`Transition`](https://reactcommunity.org/react-transition-group/transition) component.
   */
  TransitionProps: PropTypes.object,
};

export default Tooltip;
import * as React from 'react';
import { MUIStyledCommonProps, SxProps } from '@mui/system';
import { PopperProps } from '@mui/core/Popper';
import { InternalStandardProps as StandardProps, Theme } from '..';
import { TransitionProps } from '../transitions/transition';
import { TooltipClasses } from './tooltipClasses';

export interface TooltipComponentsPropsOverrides {}

export interface TooltipProps extends StandardProps<React.HTMLAttributes<HTMLDivElement>, 'title'> {
  /**
   * If `true`, adds an arrow to the tooltip.
   * @default false
   */
  arrow?: boolean;
  /**
   * Tooltip reference element.
   */
  children: React.ReactElement<any, any>;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<TooltipClasses>;
  /**
   * The components used for each slot inside the Tooltip.
   * Either a string to use a HTML element or a component.
   * @default {}
   */
  components?: {
    Popper?: React.ElementType;
    Transition?: React.ElementType;
    Tooltip?: React.ElementType;
    Arrow?: React.ElementType;
  };
  /**
   * The props used for each slot inside the Tooltip.
   * @default {}
   */
  componentsProps?: {
    popper?: PopperProps & TooltipComponentsPropsOverrides;
    transition?: TransitionProps & TooltipComponentsPropsOverrides;
    tooltip?: React.HTMLProps<HTMLDivElement> &
      MUIStyledCommonProps &
      TooltipComponentsPropsOverrides;
    arrow?: React.HTMLProps<HTMLSpanElement> &
      MUIStyledCommonProps &
      TooltipComponentsPropsOverrides;
  };
  /**
   * Set to `true` if the `title` acts as an accessible description.
   * By default the `title` acts as an accessible label for the child.
   * @default false
   */
  describeChild?: boolean;
  /**
   * Do not respond to focus-visible events.
   * @default false
   */
  disableFocusListener?: boolean;
  /**
   * Do not respond to hover events.
   * @default false
   */
  disableHoverListener?: boolean;
  /**
   * Makes a tooltip not interactive, i.e. it will close when the user
   * hovers over the tooltip before the `leaveDelay` is expired.
   * @default false
   */
  disableInteractive?: boolean;
  /**
   * Do not respond to long press touch events.
   * @default false
   */
  disableTouchListener?: boolean;
  /**
   * The number of milliseconds to wait before showing the tooltip.
   * This prop won't impact the enter touch delay (`enterTouchDelay`).
   * @default 100
   */
  enterDelay?: number;
  /**
   * The number of milliseconds to wait before showing the tooltip when one was already recently opened.
   * @default 0
   */
  enterNextDelay?: number;
  /**
   * The number of milliseconds a user must touch the element before showing the tooltip.
   * @default 700
   */
  enterTouchDelay?: number;
  /**
   * If `true`, the tooltip follow the cursor over the wrapped element.
   * @default false
   */
  followCursor?: boolean;
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id?: string;
  /**
   * The number of milliseconds to wait before hiding the tooltip.
   * This prop won't impact the leave touch delay (`leaveTouchDelay`).
   * @default 0
   */
  leaveDelay?: number;
  /**
   * The number of milliseconds after the user stops touching an element before hiding the tooltip.
   * @default 1500
   */
  leaveTouchDelay?: number;
  /**
   * Callback fired when the component requests to be closed.
   *
   * @param {React.SyntheticEvent} event The event source of the callback.
   */
  onClose?: (event: React.SyntheticEvent | Event) => void;
  /**
   * Callback fired when the component requests to be open.
   *
   * @param {React.SyntheticEvent} event The event source of the callback.
   */
  onOpen?: (event: React.SyntheticEvent) => void;
  /**
   * If `true`, the component is shown.
   */
  open?: boolean;
  /**
   * Tooltip placement.
   * @default 'bottom'
   */
  placement?:
    | 'bottom-end'
    | 'bottom-start'
    | 'bottom'
    | 'left-end'
    | 'left-start'
    | 'left'
    | 'right-end'
    | 'right-start'
    | 'right'
    | 'top-end'
    | 'top-start'
    | 'top';
  /**
   * The component used for the popper.
   * @default Popper
   */
  PopperComponent?: React.JSXElementConstructor<PopperProps>;
  /**
   * Props applied to the [`Popper`](/api/popper/) element.
   * @default {}
   */
  PopperProps?: Partial<PopperProps>;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
  /**
   * Tooltip title. Zero-length titles string are never displayed.
   */
  title: NonNullable<React.ReactNode>;
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   * @default Grow
   */
  TransitionComponent?: React.JSXElementConstructor<
    TransitionProps & { children: React.ReactElement<any, any> }
  >;
  /**
   * Props applied to the transition element.
   * By default, the element is based on this [`Transition`](https://reactcommunity.org/react-transition-group/transition) component.
   */
  TransitionProps?: TransitionProps;
}

/**
 *
 * Demos:
 *
 * - [Tooltips](https://mui.com/components/tooltips/)
 *
 * API:
 *
 * - [Tooltip API](https://mui.com/api/tooltip/)
 */
export default function Tooltip(props: TooltipProps): JSX.Element;

~~~

#### 2. bash

~~~
cd packages/mui-material/src/Tooltip; cat Tooltip.spec.tsx; grep -n "describe(\|it(" Tooltip.test.js; grep -n "componentsProps\|PopperProps" -r Tooltip.test.js; sed -n 1,75p Tooltip.test.js; tail -150 Tooltip.test.js; cd /testbed; grep -rn "componentsProps" docs/pages/api-docs/tooltip.json docs/translations/api-docs/tooltip/tooltip.json; grep -n '"test\|"typescript\|"proptypes\|"docs:api' package.json packages/mui-material/package.json; git status --short; git log -3 --oneline
~~~

#### 3. bash

~~~
grep -rn "componentsProps?" packages/*/src --include=*.d.ts --include=*.ts --include=*.tsx -A6 | head -150; cat packages/mui-material/src/Popper/Popper.d.ts packages/mui-material/src/Popper/Popper.tsx 2>/dev/null | head -80; cat packages/mui-core/src/utils/appendOwnerState.ts
~~~

**Result 2**

~~~
exit code 0, 1.3s
/usr/bin/cat: Tooltip.spec.tsx: No such file or directory
31:describe('<Tooltip />', () => {
71:  it('should render a popper', () => {
81:  describe('prop: disableHoverListener', () => {
82:    it('should hide the native title', () => {
93:  describe('prop: title', () => {
94:    it('should display if the title is present', () => {
106:    it('should not display if the title is an empty string', () => {
117:    it('should label the child when closed', () => {
129:    it('cannot label the child when closed with an exotic title', () => {
141:    it('should label the child when open', () => {
153:    it('should label the child when open with an exotic title', () => {
165:    it('can describe the child when closed', () => {
180:    it('cannot describe the child when closed with an exotic title', () => {
195:    it('can describe the child when open', () => {
210:    it('can describe the child when open with an exotic title', () => {
226:  describe('prop: placement', () => {
227:    it('should have top placement', () => {
245:  it('should respond to external events', () => {
280:  it('should be controllable', () => {
320:  it('should not call onOpen again if already open', () => {
338:  it('should not call onClose if already closed', () => {
354:  it('is dismissable by pressing Escape', () => {
384:  describe('touch screen', () => {
385:    it('should not respond to quick events', () => {
398:    it('should open on long press', () => {
433:    it('should not open if disableTouchListener', () => {
448:  describe('mount', () => {
449:    it('should mount without any issue', () => {
459:    it('should handle autoFocus + onFocus forwarding', () => {
487:  describe('prop: delay', () => {
488:    it('should take the enterDelay into account', async () => {
508:    it('should use hysteresis with the enterDelay', () => {
556:    it('should take the leaveDelay into account', () => {
598:  describe('prop: overrides', () => {
607:      it(`should be transparent for the ${name} event`, () => {
622:    it(`should be transparent for the focus and blur event`, () => {
649:    it('should ignore event from the tooltip', () => {
665:  describe('disabled button warning', () => {
666:    it('should not raise a warning if title is empty', () => {
678:    it('should raise a warning when we are uncontrolled and can not listen to events', () => {
690:    it('should not raise a warning when we are controlled', () => {
703:  describe('prop: disableInteractive', () => {
704:    it('when false should keep the overlay open if the popper element is hovered', () => {
735:    it('when `true` should not keep the overlay open if the popper element is hovered', () => {
769:  describe('prop: PopperProps', () => {
770:    it('should pass PopperProps to Popper Component', () => {
782:    it('should merge popperOptions with arrow modifier', () => {
818:    it('should merge popperOptions with custom modifier', () => {
852:  describe('prop forwarding', () => {
853:    it('should forward props to the child element', () => {
863:    it('should respect the props priority', () => {
873:  describe('focus', () => {
874:    it('ignores base focus', () => {
895:    it('opens on focus-visible', () => {
912:    it('closes on blur', () => {
944:    it('should not prevent event handlers of children', () => {
973:  describe('warnings', () => {
974:    it('should warn when switching between uncontrolled to controlled', () => {
990:    it('should warn when not forwarding props', () => {
1005:  it('should use the same Popper.js instance between two renders', () => {
1025:  describe('prop: PopperComponent', () => {
1026:    it('can render a different component', () => {
1039:  describe('prop: followCursor', () => {
1040:    it('should use the position of the mouse', async function test() {
1095:  describe('prop: components', () => {
1096:    it('can render a different Popper component', () => {
1108:    it('can render a different Tooltip component', () => {
1122:    it('can render a different Arrow component', () => {
1137:  describe('prop: componentsProps', () => {
1138:    it('can provide custom props for the inner Popper component', () => {
1153:    it('can provide custom props for the inner Tooltip component', () => {
1168:    it('can provide custom props for the inner Arrow component', () => {
1185:  describe('user-select state', () => {
1195:    it('prevents text-selection during touch-longpress', () => {
1223:    it('ensures text-selection is reset after single press', () => {
1240:    it('restores user-select when unmounted during longpress', () => {
769:  describe('prop: PopperProps', () => {
770:    it('should pass PopperProps to Popper Component', () => {
772:        <Tooltip title="Hello World" open PopperProps={{ 'data-testid': 'popper' }}>
789:          PopperProps={{
825:          PopperProps={{
1011:        PopperProps={{
1060:          PopperProps={{ 'data-testid': 'popper' }}
1137:  describe('prop: componentsProps', () => {
1143:          componentsProps={{ popper: { 'data-testid': 'CustomPopper' } }}
1158:          componentsProps={{ tooltip: { 'data-testid': 'CustomTooltip' } }}
1174:          componentsProps={{ arrow: { 'data-testid': 'CustomArrow' } }}
import * as React from 'react';
import { expect } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import {
  describeConformance,
  act,
  createClientRender,
  fireEvent,
  screen,
  simulatePointerDevice,
  focusVisible,
  programmaticFocusTriggersFocusVisible,
} from 'test/utils';
import { camelCase } from 'lodash/string';
import Tooltip, { tooltipClasses as classes } from '@mui/material/Tooltip';
import { testReset } from './Tooltip';

async function raf() {
  return new Promise((resolve) => {
    // Chrome and Safari have a bug where calling rAF once returns the current
    // frame instead of the next frame, so we need to call a double rAF here.
    // See crbug.com/675795 for more.
    requestAnimationFrame(() => {
      requestAnimationFrame(() => {
        resolve();
      });
    });
  });
}

describe('<Tooltip />', () => {
  /**
   * @type {ReturnType<typeof useFakeTimers>}
   */
  let clock;
  beforeEach(() => {
    testReset();
    clock = useFakeTimers();
  });

  afterEach(() => {
    act(() => {
      clock.restore();
    });
  });

  const render = createClientRender();

  describeConformance(
    <Tooltip title="Hello World" open>
      <button type="submit">Hello World</button>
    </Tooltip>,
    () => ({
      classes,
      inheritComponent: 'button',
      render,
      muiName: 'MuiTooltip',
      refInstanceof: window.HTMLButtonElement,
      testRootOverrides: { slotName: 'popper', slotClassName: classes.popper },
      testDeepOverrides: { slotName: 'tooltip', slotClassName: classes.tooltip },
      skip: [
        'componentProp',
        'componentsProp',
        'themeVariants',
        // react-transition-group issue
        'reactTestRenderer',
      ],
    }),
  );

  it('should render a popper', () => {
    const { getByRole } = render(
      <Tooltip title="Hello World" open>
        <button type="submit">Hello World</button>
      </Tooltip>,
      );
      expect(getByTestId('CustomTooltip')).toBeVisible();
    });

    it('can render a different Arrow component', () => {
      const CustomArrow = React.forwardRef((props, ref) => (
        <div data-testid="CustomArrow" ref={ref} />
      ));
      const { getByTestId } = render(
        <Tooltip title="Hello World" open arrow components={{ Arrow: CustomArrow }}>
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );
      expect(getByTestId('CustomArrow')).toBeVisible();
    });
  });

  describe('prop: componentsProps', () => {
    it('can provide custom props for the inner Popper component', () => {
      const { getByTestId } = render(
        <Tooltip
          title="Hello World"
          open
          componentsProps={{ popper: { 'data-testid': 'CustomPopper' } }}
        >
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );
      expect(getByTestId('CustomPopper')).toBeVisible();
    });

    it('can provide custom props for the inner Tooltip component', () => {
      const { getByTestId } = render(
        <Tooltip
          title="Hello World"
          open
          componentsProps={{ tooltip: { 'data-testid': 'CustomTooltip' } }}
        >
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );
      expect(getByTestId('CustomTooltip')).toBeVisible();
    });

    it('can provide custom props for the inner Arrow component', () => {
      const { getByTestId } = render(
        <Tooltip
          title="Hello World"
          open
          arrow
          componentsProps={{ arrow: { 'data-testid': 'CustomArrow' } }}
        >
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );
      expect(getByTestId('CustomArrow')).toBeVisible();
    });
  });

  describe('user-select state', () => {
    let prevWebkitUserSelect;
    beforeEach(() => {
      prevWebkitUserSelect = document.body.style.WebkitUserSelect;
    });

    afterEach(() => {
      document.body.style.WebkitUserSelect = prevWebkitUserSelect;
    });

    it('prevents text-selection during touch-longpress', () => {
      const enterTouchDelay = 700;
      const enterDelay = 100;
      const leaveTouchDelay = 1500;
      const transitionTimeout = 10;
      const { getByRole } = render(
        <Tooltip
          enterTouchDelay={enterTouchDelay}
          enterDelay={enterDelay}
          leaveTouchDelay={leaveTouchDelay}
          title="Hello World"
          TransitionProps={{ timeout: transitionTimeout }}
        >
          <button type="submit">Hello World</button>
        </Tooltip>,
      );
      document.body.style.WebkitUserSelect = 'text';

      fireEvent.touchStart(getByRole('button'));

      expect(document.body.style.WebkitUserSelect).to.equal('none');

      act(() => {
        clock.tick(enterTouchDelay + enterDelay);
      });
      expect(document.body.style.WebkitUserSelect).to.equal('text');
    });

    it('ensures text-selection is reset after single press', () => {
      const { getByRole } = render(
        <Tooltip title="Hello World">
          <button type="submit">Hello World</button>
        </Tooltip>,
      );
      document.body.style.WebkitUserSelect = 'text';

      fireEvent.touchStart(getByRole('button'));

      expect(document.body.style.WebkitUserSelect).to.equal('none');

      fireEvent.touchEnd(getByRole('button'));

      expect(document.body.style.WebkitUserSelect).to.equal('text');
    });

    it('restores user-select when unmounted during longpress', () => {
      const enterTouchDelay = 700;
      const enterDelay = 100;
      const leaveTouchDelay = 1500;
      const transitionTimeout = 10;
      const { unmount, getByRole } = render(
        <Tooltip
          enterTouchDelay={enterTouchDelay}
          enterDelay={enterDelay}
          leaveTouchDelay={leaveTouchDelay}
          title="Hello World"
          TransitionProps={{ timeout: transitionTimeout }}
        >
          <button type="submit">Hello World</button>
        </Tooltip>,
      );

      document.body.style.WebkitUserSelect = 'text';
      // Let updates flush before unmounting
      act(() => {
        fireEvent.touchStart(getByRole('button'));
      });
      unmount();

      expect(document.body.style.WebkitUserSelect).to.equal('text');
    });
  });
});
docs/pages/api-docs/tooltip.json:14:    "componentsProps": { "type": { "name": "object" }, "default": "{}" },
docs/translations/api-docs/tooltip/tooltip.json:8:    "componentsProps": "The props used for each slot inside the Tooltip.",
package.json:5:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
package.json:15:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
package.json:16:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/mui-core/src ./packages/mui-material/src ./packages/mui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js",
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
package.json:60:    "test:umd": "node packages/mui-material/test/umd/run.js",
package.json:61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:62:    "test:argos": "node ./scripts/pushArgos.js",
package.json:63:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:64:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
package.json:177:    "typescript": "^4.4.4",
package.json:222:    "test"
packages/mui-material/package.json:39:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-material/**/*.test.{js,ts,tsx}'",
packages/mui-material/package.json:40:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
packages/mui-material/package.json:41:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"
 M package.json
 M yarn.lock
?? custom-reporter.js
d11ef0f82f [docs] Fix typo in CSP policy (#29187)
0ad9a185f3 [core] Order repro methods by preference (#29156)
0ff9cb54a9 [Masonry] Implement Masonry using Flexbox (#28059)

~~~

**Result 3**

~~~
exit code 0, 0.2s
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts:44:    componentsProps?: {
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-45-      root?: React.HTMLAttributes<HTMLDivElement> & ModalUnstyledComponentsPropsOverrides;
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-46-    };
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-47-    /**
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-48-     * An HTML element or function that returns one.
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-49-     * The `container` will have the portal children appended to it.
packages/mui-core/src/ModalUnstyled/ModalUnstyled.d.ts-50-     *
--
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts:35:    componentsProps?: {
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-36-      root?: React.HTMLAttributes<HTMLSpanElement> & BadgeUnstyledComponentsPropsOverrides;
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-37-      badge?: React.HTMLAttributes<HTMLSpanElement> & BadgeUnstyledComponentsPropsOverrides;
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-38-    };
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-39-    /**
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-40-     * Wrapped shape the badge should overlap.
packages/mui-core/src/BadgeUnstyled/BadgeUnstyled.d.ts-41-     * @default 'rectangular'
--
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts:25:  componentsProps?: {
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-26-    root?: React.HTMLAttributes<HTMLDivElement> & FormControlUnstyledComponentsPropsOverrides;
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-27-  };
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-28-  defaultValue?: unknown;
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-29-  /**
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-30-   * If `true`, the label, input and helper text should be displayed in a disabled state.
packages/mui-core/src/FormControlUnstyled/FormControlUnstyledProps.ts-31-   * @default false
--
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts:18:  componentsProps?: {
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-19-    root?: React.ButtonHTMLAttributes<HTMLButtonElement> & ButtonUnstyledComponentsPropsOverrides;
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-20-  };
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-21-}
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-22-
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-23-type ButtonUnstyledProps<
packages/mui-core/src/ButtonUnstyled/ButtonUnstyledProps.ts-24-  D extends React.ElementType = ButtonUnstyledTypeMap['defaultComponent'],
--
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts:70:  componentsProps?: {
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-71-    root?: React.ComponentPropsWithRef<'div'> & { ownerState: InputOwnerState };
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-72-    input?: React.ComponentPropsWithRef<'input'> & { ownerState: InputOwnerState };
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-73-  };
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-74-  /**
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-75-   * Trailing adornment for this input.
packages/mui-core/src/InputUnstyled/InputUnstyledProps.ts-76-   */
--
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx:37:  componentsProps?: {
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-38-    root?: React.HTMLAttributes<HTMLSpanElement> & SwitchUnstyledComponentsPropsOverrides;
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-39-    thumb?: React.HTMLAttributes<HTMLSpanElement> & SwitchUnstyledComponentsPropsOverrides;
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-40-    input?: React.InputHTMLAttributes<HTMLInputElement> & SwitchUnstyledComponentsPropsOverrides;
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-41-    track?: React.HTMLAttributes<HTMLSpanElement> & SwitchUnstyledComponentsPropsOverrides;
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-42-  };
packages/mui-core/src/SwitchUnstyled/SwitchUnstyled.tsx-43-}
--
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts:25:    componentsProps?: {
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-26-      root?: React.HTMLAttributes<HTMLDivElement> & BackdropUnstyledComponentsPropsOverrides;
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-27-    };
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-28-    /**
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-29-     * Override or extend the styles applied to the component.
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-30-     */
packages/mui-core/src/BackdropUnstyled/BackdropUnstyled.d.ts-31-    classes?: Partial<BackdropUnstyledClasses>;
--
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts:57:    componentsProps?: {
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-58-      root?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-59-      track?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-60-      rail?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-61-      thumb?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-62-      mark?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
packages/mui-core/src/SliderUnstyled/SliderUnstyled.d.ts-63-      markLabel?: React.HTMLAttributes<HTMLSpanElement> & SliderUnstyledComponentsPropsOverrides;
--
packages/mui-lab/src/ClockPicker/ClockPicker.tsx:108:  componentsProps?: {
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-109-    leftArrowButton?: React.SVGAttributes<SVGSVGElement> & ClockPickerComponentsPropsOverrides;
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-110-    rightArrowButton?: React.SVGAttributes<SVGSVGElement> & ClockPickerComponentsPropsOverrides;
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-111-  };
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-112-
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-113-  /**
packages/mui-lab/src/ClockPicker/ClockPicker.tsx-114-   * Selected date @DateIOType.
--
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx:24:  componentsProps?: {
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-25-    leftArrowButton?: Record<string, any>;
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-26-    rightArrowButton?: Record<string, any>;
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-27-  };
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-28-  /**
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-29-   * Left arrow icon aria-label text.
packages/mui-lab/src/internal/pickers/PickersArrowSwitcher.tsx-30-   */
--
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx:47:  componentsProps?: ExportedArrowSwitcherProps['componentsProps'] & {
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-48-    switchViewButton?: React.ComponentPropsWithRef<typeof IconButton> &
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-49-      PickersCalendarHeaderComponentsPropsOverides;
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-50-  };
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-51-  currentMonth: TDate;
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-52-  views: readonly CalendarPickerView[];
packages/mui-lab/src/CalendarPicker/PickersCalendarHeader.tsx-53-  /**
--
packages/mui-material-next/src/Input/Input.d.ts:58:  componentsProps?: {
packages/mui-material-next/src/Input/Input.d.ts-59-    root?: React.HTMLAttributes<HTMLDivElement> & InputComponentsPropsOverrides;
packages/mui-material-next/src/Input/Input.d.ts-60-    input?: React.InputHTMLAttributes<HTMLInputElement> & InputComponentsPropsOverrides;
packages/mui-material-next/src/Input/Input.d.ts-61-  };
packages/mui-material-next/src/Input/Input.d.ts-62-  /**
packages/mui-material-next/src/Input/Input.d.ts-63-   * The default value. Use when the component is not controlled.
packages/mui-material-next/src/Input/Input.d.ts-64-   */
--
packages/mui-material/src/InputBase/InputBase.d.ts:60:  componentsProps?: {
packages/mui-material/src/InputBase/InputBase.d.ts-61-    root?: React.HTMLAttributes<HTMLDivElement> & InputBaseComponentsPropsOverrides;
packages/mui-material/src/InputBase/InputBase.d.ts-62-    input?: React.InputHTMLAttributes<HTMLInputElement> & InputBaseComponentsPropsOverrides;
packages/mui-material/src/InputBase/InputBase.d.ts-63-  };
packages/mui-material/src/InputBase/InputBase.d.ts-64-  /**
packages/mui-material/src/InputBase/InputBase.d.ts-65-   * The default value. Use when the component is not controlled.
packages/mui-material/src/InputBase/InputBase.d.ts-66-   */
--
packages/mui-material/src/Autocomplete/Autocomplete.d.ts:102:  componentsProps?: {
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-103-    clearIndicator?: Partial<IconButtonProps>;
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-104-  };
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-105-  /**
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-106-   * If `true`, the component is disabled.
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-107-   * @default false
packages/mui-material/src/Autocomplete/Autocomplete.d.ts-108-   */
--
packages/mui-material/src/ListItem/ListItem.d.ts:102:      componentsProps?: {
packages/mui-material/src/ListItem/ListItem.d.ts-103-        root?: React.HTMLAttributes<HTMLDivElement> & ListItemComponentsPropsOverrides;
packages/mui-material/src/ListItem/ListItem.d.ts-104-      };
packages/mui-material/src/ListItem/ListItem.d.ts-105-    };
packages/mui-material/src/ListItem/ListItem.d.ts-106-  defaultComponent: D;
packages/mui-material/src/ListItem/ListItem.d.ts-107-}
packages/mui-material/src/ListItem/ListItem.d.ts-108-
--
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts:21:  componentsProps?: {
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-22-    /**
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-23-     * Props applied to the Typography wrapper of the passed label.
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-24-     * This is unused if disableTpography is true.
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-25-     * @default {}
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-26-     */
packages/mui-material/src/FormControlLabel/FormControlLabel.d.ts-27-    typography?: TypographyProps;
--
packages/mui-material/src/Tooltip/Tooltip.d.ts:39:  componentsProps?: {
packages/mui-material/src/Tooltip/Tooltip.d.ts-40-    popper?: PopperProps & TooltipComponentsPropsOverrides;
packages/mui-material/src/Tooltip/Tooltip.d.ts-41-    transition?: TransitionProps & TooltipComponentsPropsOverrides;
packages/mui-material/src/Tooltip/Tooltip.d.ts-42-    tooltip?: React.HTMLProps<HTMLDivElement> &
packages/mui-material/src/Tooltip/Tooltip.d.ts-43-      MUIStyledCommonProps &
packages/mui-material/src/Tooltip/Tooltip.d.ts-44-      TooltipComponentsPropsOverrides;
packages/mui-material/src/Tooltip/Tooltip.d.ts-45-    arrow?: React.HTMLProps<HTMLSpanElement> &
--
packages/mui-material/src/StepLabel/StepLabel.d.ts:21:  componentsProps?: {
packages/mui-material/src/StepLabel/StepLabel.d.ts-22-    /**
packages/mui-material/src/StepLabel/StepLabel.d.ts-23-     * Props applied to the label element.
packages/mui-material/src/StepLabel/StepLabel.d.ts-24-     * @default {}
packages/mui-material/src/StepLabel/StepLabel.d.ts-25-     */
packages/mui-material/src/StepLabel/StepLabel.d.ts-26-    label?: React.HTMLProps<HTMLSpanElement>;
packages/mui-material/src/StepLabel/StepLabel.d.ts-27-  };
import isHostComponent from './isHostComponent';

/**
 * Appends the ownerState object to the props, merging with the existing one if necessary.
 *
 * @param elementType Type of the element that owns the `existingProps`. If the element is a DOM node, `ownerState` are not applied.
 * @param existingProps Props of the element.
 * @param ownerState
 */
export default function appendOwnerState(
  elementType: React.ElementType,
  existingProps: Record<string, any>,
  ownerState: object,
) {
  if (isHostComponent(elementType)) {
    return existingProps;
  }

  return {
    ...existingProps,
    ownerState: { ...existingProps.ownerState, ...ownerState },
  };
}

~~~

#### 4. bash

~~~
cd packages/mui-material/src/Tooltip; grep -n "Main content\|const childrenProps\|^  return" Tooltip.js; awk '/const handleMouseMove|const nameOrDescProps/{p=1} /Remove this function|^Tooltip.propTypes/{p=0} p' Tooltip.js; git show 640219f9b1 --stat; git show 640219f9b1 -- . ; grep -rn "PopperProps\|TooltipProps" /testbed/packages /testbed/docs/src --include=*.spec.tsx --include=*.tsx -l | grep -v node_modules | head -30
~~~

**Result 4**

~~~
exit code 0, 0.3s
21:  return Math.round(value * 1e5) / 1e5;
38:  return composeClasses(slots, getTooltipUtilityClass, classes);
220:  return (event) => {
435:    const childrenProps = children.props;
507:    const childrenProps = children.props;
529:  const childrenProps = {
656:  return (
  const handleMouseMove = (event) => {
    const childrenProps = children.props;
    if (childrenProps.onMouseMove) {
      childrenProps.onMouseMove(event);
    }

    positionRef.current = { x: event.clientX, y: event.clientY };

    if (popperRef.current) {
      popperRef.current.update();
    }
  };

  const nameOrDescProps = {};
  const titleIsString = typeof title === 'string';
  if (describeChild) {
    nameOrDescProps.title = !open && titleIsString && !disableHoverListener ? title : null;
    nameOrDescProps['aria-describedby'] = open ? id : null;
  } else {
    nameOrDescProps['aria-label'] = titleIsString ? title : null;
    nameOrDescProps['aria-labelledby'] = open && !titleIsString ? id : null;
  }

  const childrenProps = {
    ...nameOrDescProps,
    ...other,
    ...children.props,
    className: clsx(other.className, children.props.className),
    onTouchStart: detectTouchStart,
    ref: handleRef,
    ...(followCursor ? { onMouseMove: handleMouseMove } : {}),
  };

  if (process.env.NODE_ENV !== 'production') {
    childrenProps['data-mui-internal-clone-element'] = true;

    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (childNode && !childNode.getAttribute('data-mui-internal-clone-element')) {
        console.error(
          [
            'MUI: The `children` component of the Tooltip is not forwarding its props correctly.',
            'Please make sure that props are spread on the same element that the ref is applied to.',
          ].join('\n'),
        );
      }
    }, [childNode]);
  }

  const interactiveWrapperListeners = {};

  if (!disableTouchListener) {
    childrenProps.onTouchStart = handleTouchStart;
    childrenProps.onTouchEnd = handleTouchEnd;
  }

  if (!disableHoverListener) {
    childrenProps.onMouseOver = composeEventHandler(handleMouseOver, childrenProps.onMouseOver);
    childrenProps.onMouseLeave = composeEventHandler(handleMouseLeave, childrenProps.onMouseLeave);

    if (!disableInteractive) {
      interactiveWrapperListeners.onMouseOver = handleMouseOver;
      interactiveWrapperListeners.onMouseLeave = handleMouseLeave;
    }
  }

  if (!disableFocusListener) {
    childrenProps.onFocus = composeEventHandler(handleFocus, childrenProps.onFocus);
    childrenProps.onBlur = composeEventHandler(handleBlur, childrenProps.onBlur);

    if (!disableInteractive) {
      interactiveWrapperListeners.onFocus = handleFocus;
      interactiveWrapperListeners.onBlur = handleBlur;
    }
  }

  if (process.env.NODE_ENV !== 'production') {
    if (children.props.title) {
      console.error(
        [
          'MUI: You have provided a `title` prop to the child of <Tooltip />.',
          `Remove this title prop \`${children.props.title}\` or the Tooltip component.`,
        ].join('\n'),
      );
    }
  }

  const popperOptions = React.useMemo(() => {
    let tooltipModifiers = [
      {
        name: 'arrow',
        enabled: Boolean(arrowRef),
        options: {
          element: arrowRef,
          padding: 4,
        },
      },
    ];

    if (PopperProps.popperOptions?.modifiers) {
      tooltipModifiers = tooltipModifiers.concat(PopperProps.popperOptions.modifiers);
    }

    return {
      ...PopperProps.popperOptions,
      modifiers: tooltipModifiers,
    };
  }, [arrowRef, PopperProps]);

  const ownerState = {
    ...props,
    isRtl,
    arrow,
    disableInteractive,
    placement,
    PopperComponentProp,
    touch: ignoreNonTouchEvents.current,
  };

  const classes = useUtilityClasses(ownerState);

  const PopperComponent = components.Popper ?? TooltipPopper;
  const TransitionComponent = components.Transition ?? TransitionComponentProp ?? Grow;
  const TooltipComponent = components.Tooltip ?? TooltipTooltip;
  const ArrowComponent = components.Arrow ?? TooltipArrow;

  const popperProps = appendOwnerState(
    PopperComponent,
    { ...PopperProps, ...componentsProps.popper },
    ownerState,
  );

  const transitionProps = appendOwnerState(
    TransitionComponent,
    { ...TransitionProps, ...componentsProps.transition },
    ownerState,
  );

  const tooltipProps = appendOwnerState(
    TooltipComponent,
    { ...componentsProps.tooltip },
    ownerState,
  );

  const tooltipArrowProps = appendOwnerState(
    ArrowComponent,
    { ...componentsProps.arrow },
    ownerState,
  );

  return (
    <React.Fragment>
      {React.cloneElement(children, childrenProps)}
      <PopperComponent
        as={PopperComponentProp ?? Popper}
        placement={placement}
        anchorEl={
          followCursor
            ? {
                getBoundingClientRect: () => ({
                  top: positionRef.current.y,
                  left: positionRef.current.x,
                  right: positionRef.current.x,
                  bottom: positionRef.current.y,
                  width: 0,
                  height: 0,
                }),
              }
            : childNode
        }
        popperRef={popperRef}
        open={childNode ? open : false}
        id={id}
        transition
        {...interactiveWrapperListeners}
        {...popperProps}
        className={clsx(classes.popper, componentsProps.popper?.className)}
        popperOptions={popperOptions}
      >
        {({ TransitionProps: TransitionPropsInner }) => (
          <TransitionComponent
            timeout={theme.transitions.duration.shorter}
            {...TransitionPropsInner}
            {...transitionProps}
          >
            <TooltipComponent
              {...tooltipProps}
              className={clsx(classes.tooltip, componentsProps.tooltip?.className)}
            >
              {title}
              {arrow ? (
                <ArrowComponent
                  {...tooltipArrowProps}
                  className={clsx(classes.arrow, componentsProps.arrow?.className)}
                  ref={setArrowRef}
                />
              ) : null}
            </TooltipComponent>
          </TransitionComponent>
        )}
      </PopperComponent>
    </React.Fragment>
  );
});

commit 640219f9b196498858d129333bba68fcb32b95df
Author: [author removed]
Date:   Tue Oct 19 15:28:05 2021 +0200

    [Tooltip] Correct inconsistent prop precedence (#29132)

 packages/mui-material/src/Tooltip/Tooltip.js | 4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
commit 640219f9b196498858d129333bba68fcb32b95df
Author: [author removed]
Date:   Tue Oct 19 15:28:05 2021 +0200

    [Tooltip] Correct inconsistent prop precedence (#29132)

diff --git a/packages/mui-material/src/Tooltip/Tooltip.js b/packages/mui-material/src/Tooltip/Tooltip.js
index df5e0b2422..920e22f237 100644
--- a/packages/mui-material/src/Tooltip/Tooltip.js
+++ b/packages/mui-material/src/Tooltip/Tooltip.js
@@ -225,7 +225,7 @@ function composeEventHandler(handler, eventHandler) {
   };
 }

-// TODO (v6) Remove PopperComponent, PopperProps, TransitionComponent and TransitionProps.
+// TODO v6: Remove PopperComponent, PopperProps, TransitionComponent and TransitionProps.
 const Tooltip = React.forwardRef(function Tooltip(inProps, ref) {
   const props = useThemeProps({ props: inProps, name: 'MuiTooltip' });
   const {
@@ -625,7 +625,7 @@ const Tooltip = React.forwardRef(function Tooltip(inProps, ref) {
   const classes = useUtilityClasses(ownerState);

   const PopperComponent = components.Popper ?? TooltipPopper;
-  const TransitionComponent = TransitionComponentProp ?? components.Transition ?? Grow;
+  const TransitionComponent = components.Transition ?? TransitionComponentProp ?? Grow;
   const TooltipComponent = components.Tooltip ?? TooltipTooltip;
   const ArrowComponent = components.Arrow ?? TooltipArrow;

/testbed/packages/mui-core/src/Popper/Popper.spec.tsx
/testbed/packages/mui-lab/src/DesktopDateRangePicker/DesktopDateRangePicker.test.tsx
/testbed/packages/mui-lab/src/DesktopDateRangePicker/DesktopDateRangePicker.tsx
/testbed/packages/mui-lab/src/DesktopDateTimePicker/DesktopDateTimePicker.test.tsx
/testbed/packages/mui-lab/src/DesktopDateTimePicker/DesktopDateTimePicker.tsx
/testbed/packages/mui-lab/src/internal/pickers/wrappers/ResponsiveWrapper.tsx
/testbed/packages/mui-lab/src/internal/pickers/wrappers/DesktopTooltipWrapper.tsx
/testbed/packages/mui-lab/src/internal/pickers/wrappers/DesktopWrapper.tsx
/testbed/packages/mui-lab/src/internal/pickers/PickersPopper.tsx
/testbed/packages/mui-lab/src/DatePicker/DatePicker.tsx
/testbed/packages/mui-lab/src/DateRangePicker/DateRangePicker.tsx
/testbed/packages/mui-lab/src/DesktopTimePicker/DesktopTimePicker.tsx
/testbed/packages/mui-lab/src/DesktopTimePicker/DesktopTimePicker.test.tsx
/testbed/packages/mui-lab/src/DesktopDatePicker/DesktopDatePicker.test.tsx
/testbed/packages/mui-lab/src/DesktopDatePicker/DesktopDatePicker.tsx
/testbed/packages/mui-lab/src/DateTimePicker/DateTimePicker.tsx
/testbed/packages/mui-lab/src/TimePicker/TimePicker.tsx
/testbed/docs/src/pages/guides/interoperability/StyledComponentsPortal.tsx
/testbed/docs/src/pages/components/tooltips/CustomizedTooltips.tsx
/testbed/docs/src/pages/components/tooltips/AnchorElTooltips.tsx
/testbed/docs/src/pages/components/tooltips/VariableWidth.tsx
/testbed/docs/src/pages/components/tooltips/TriggersTooltips.tsx
/testbed/docs/src/pages/components/popper/VirtualElementPopper.tsx

~~~

#### 5. bash

~~~
git log --stat -2 f98d52b1fc | head -60; ls packages/mui-material/test/typescript packages/mui-material/src/*/*.spec.tsx; grep -n "Tooltip" -r packages/mui-material/test packages/mui-material/src --include=*.spec.tsx; cat .mocharc.js; sed -n 1095,1110p packages/mui-material/src/Tooltip/Tooltip.test.js; cat packages/mui-core/src/PopperUnstyled/PopperUnstyled.d.ts packages/mui-core/src/Popper/*.d.ts packages/mui-core/src/Popper/*.tsx 2>/dev/null | head -130; ls packages/mui-core/src/Popper packages/mui-material/src/Popper
~~~

**Result 5**

~~~
exit code 0, 0.3s
commit f98d52b1fcf9ab91b3e8d760bf59906c860fca49
Author: [author removed]
Date:   Mon Oct 4 09:24:49 2021 +0200

    [Tooltip] Allow overriding internal components and their props (#28692)

 docs/pages/api-docs/tooltip.json                  |  8 ++
 docs/translations/api-docs/tooltip/tooltip.json   |  2 +
 packages/mui-material/src/Tooltip/Tooltip.d.ts    | 29 +++++++-
 packages/mui-material/src/Tooltip/Tooltip.js      | 82 +++++++++++++++++----
 packages/mui-material/src/Tooltip/Tooltip.test.js | 90 +++++++++++++++++++++++
 packages/mui-system/src/createStyled.d.ts         | 49 +++---------
 6 files changed, 208 insertions(+), 52 deletions(-)

commit 1ed2c4a7008c0f7f97ce7e84509c0714e224d3c5
Author: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Date:   Sun Oct 3 12:13:12 2021 +0200

    Bump concurrently to ^6.3.0 (#28786)

    Co-authored-by: Renovate Bot <[email removed]>

 package.json | 2 +-
 yarn.lock    | 9 ++++-----
 2 files changed, 5 insertions(+), 6 deletions(-)
packages/mui-material/src/Accordion/Accordion.spec.tsx
packages/mui-material/src/AppBar/AppBar.spec.tsx
packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx
packages/mui-material/src/BottomNavigation/BottomNavigation.spec.tsx
packages/mui-material/src/Button/Button.spec.tsx
packages/mui-material/src/CardHeader/CardHeader.spec.tsx
packages/mui-material/src/Dialog/Dialog.spec.tsx
packages/mui-material/src/DialogContentText/DialogContentText.spec.tsx
packages/mui-material/src/FilledInput/FilledInput.spec.tsx
packages/mui-material/src/Grid/Grid.spec.tsx
packages/mui-material/src/Link/Link.spec.tsx
packages/mui-material/src/List/List.spec.tsx
packages/mui-material/src/ListItem/ListItem.spec.tsx
packages/mui-material/src/ListItemText/ListItemText.spec.tsx
packages/mui-material/src/Modal/Modal.spec.tsx
packages/mui-material/src/Paper/Paper.spec.tsx
packages/mui-material/src/Select/Select.spec.tsx
packages/mui-material/src/Slider/Slider.spec.tsx
packages/mui-material/src/TablePagination/TablePagination.spec.tsx
packages/mui-material/src/Tabs/Tabs.spec.tsx
packages/mui-material/src/TextField/TextField.spec.tsx
packages/mui-material/src/Typography/typography.spec.tsx
packages/mui-material/src/colors/colors.spec.tsx
packages/mui-material/src/styles/styled.spec.tsx

packages/mui-material/test/typescript:
OverridableComponent.spec.tsx
color-palette-prop.spec.tsx
colors.spec.ts
components.spec.tsx
hoc-interop.spec.tsx
moduleAugmentation
styles.spec.tsx
packages/mui-material/test/typescript/components.spec.tsx:71:  Tooltip,
packages/mui-material/test/typescript/components.spec.tsx:891:const TooltipComponentTest = () => (
packages/mui-material/test/typescript/components.spec.tsx:893:    <Tooltip id="tooltip-top-start" title="Add" placement="top-start">
packages/mui-material/test/typescript/components.spec.tsx:895:    </Tooltip>
packages/mui-material/test/typescript/components.spec.tsx:896:    <Tooltip id="tooltip-top-start" title={<strong>Add</strong>} placement="top-start">
packages/mui-material/test/typescript/components.spec.tsx:898:    </Tooltip>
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
  describe('prop: components', () => {
    it('can render a different Popper component', () => {
      const CustomPopper = () => <div data-testid="CustomPopper" />;
      const { getByTestId } = render(
        <Tooltip title="Hello World" open components={{ Popper: CustomPopper }}>
          <button id="testChild" type="submit">
            Hello World
          </button>
        </Tooltip>,
      );
      expect(getByTestId('CustomPopper')).toBeVisible();
    });

    it('can render a different Tooltip component', () => {
      const CustomTooltip = React.forwardRef((props, ref) => (
        <div data-testid="CustomTooltip" ref={ref} />
import * as React from 'react';
import { Instance, VirtualElement, Options, OptionsGeneric } from '@popperjs/core';
import { PortalProps } from '../Portal';

export type PopperPlacementType = Options['placement'];

export interface PopperProps extends Omit<React.HTMLAttributes<HTMLDivElement>, 'children'> {
  ref?: React.Ref<HTMLDivElement>;
  /**
   * An HTML element, [virtualElement](https://popper.js.org/docs/v2/virtual-elements/),
   * or a function that returns either.
   * It's used to set the position of the popper.
   * The return value will passed as the reference object of the Popper instance.
   */
  anchorEl?: null | VirtualElement | (() => VirtualElement);
  /**
   * Popper render function or node.
   */
  children?:
    | React.ReactNode
    | ((props: {
        placement: PopperPlacementType;
        TransitionProps?: {
          in: boolean;
          onEnter: () => {};
          onExited: () => {};
        };
      }) => React.ReactNode);
  /**
   * An HTML element or function that returns one.
   * The `container` will have the portal children appended to it.
   *
   * By default, it uses the body of the top-level document object,
   * so it's simply `document.body` most of the time.
   */
  container?: PortalProps['container'];
  /**
   * The `children` will be under the DOM hierarchy of the parent component.
   * @default false
   */
  disablePortal?: PortalProps['disablePortal'];
  /**
   * Always keep the children in the DOM.
   * This prop can be useful in SEO situation or
   * when you want to maximize the responsiveness of the Popper.
   * @default false
   */
  keepMounted?: boolean;
  /**
   * Popper.js is based on a "plugin-like" architecture,
   * most of its features are fully encapsulated "modifiers".
   *
   * A modifier is a function that is called each time Popper.js needs to
   * compute the position of the popper.
   * For this reason, modifiers should be very performant to avoid bottlenecks.
   * To learn how to create a modifier, [read the modifiers documentation](https://popper.js.org/docs/v2/modifiers/).
   */
  modifiers?: Options['modifiers'];
  /**
   * If `true`, the component is shown.
   */
  open: boolean;
  /**
   * Popper placement.
   * @default 'bottom'
   */
  placement?: PopperPlacementType;
  /**
   * Options provided to the [`Popper.js`](https://popper.js.org/docs/v2/constructors/#options) instance.
   * @default {}
   */
  popperOptions?: Partial<OptionsGeneric<any>>;
  /**
   * A ref that points to the used popper instance.
   */
  popperRef?: React.Ref<Instance>;
  /**
   * Help supporting a react-transition-group/Transition component.
   * @default false
   */
  transition?: boolean;
}

/**
 * Poppers rely on the 3rd party library [Popper.js](https://popper.js.org/docs/v2/) for positioning.
 *
 * Demos:
 *
 * - [Autocomplete](https://mui.com/components/autocomplete/)
 * - [Menus](https://mui.com/components/menus/)
 * - [Popper](https://mui.com/components/popper/)
 *
 * API:
 *
 * - [Popper API](https://mui.com/api/popper/)
 */
export default function Popper(props: PopperProps): JSX.Element;
export { default } from './Popper';
export * from './Popper';
import * as React from 'react';
import Tooltip from '@mui/material/Tooltip';
import { Instance } from '@popperjs/core';

interface Props {
  children: React.ReactElement;
  value: number;
}

export default function ValueLabelComponent(props: Props) {
  const { children, value } = props;

  const popperRef = React.useRef<Instance | null>(null);
  React.useEffect(() => {
    if (popperRef.current) {
      popperRef.current.update();
    }
  });

  return (
    <Tooltip
      PopperProps={{
        popperRef,
      }}
      enterTouchDelay={0}
      placement="top"
      title={value}
    >
      {children}
    </Tooltip>
  );
packages/mui-core/src/Popper:
Popper.d.ts
Popper.js
Popper.spec.tsx
Popper.test.js
index.d.ts
index.js

packages/mui-material/src/Popper:
index.d.ts
index.js

~~~

**Solver note**

~~~
The className on the popper is being set after the spread, so PopperProps.className gets dropped, and the types for componentsProps.popper aren't Partial. I'm writing the tests first.


~~~

#### 6. edit

~~~
{
 "path": "packages/mui-material/src/Tooltip/Tooltip.test.js",
 "old": "      expect(getByTestId('CustomArrow')).toBeVisible();\n    });\n  });\n\n  describe('user-select state', () => {",
 "new": "      expect(getByTestId('CustomArrow')).toBeVisible();\n    });\n  });\n\n  describe('className', () => {\n    it('should allow className from PopperProps', () => {\n      const { getByTestId } = render(\n        <Tooltip\n          title=\"Hello World\"\n          open\n          PopperProps={{ 'data-testid': 'popper', className: 'my-class' }}\n        >\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n\n      expect(getByTestId('popper')).to.have.class('my-class');\n      expect(getByTestId('popper')).to.have.class(classes.popper);\n    });\n\n    it('should allow className from componentsProps.popper', () => {\n      const { getByTestId } = render(\n        <Tooltip\n          title=\"Hello World\"\n          open\n          componentsProps={{ popper: { 'data-testid': 'popper', className: 'my-class' } }}\n        >\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n\n      expect(getByTestId('popper')).to.have.class('my-class');\n      expect(getByTestId('popper')).to.have.class(classes.popper);\n    });\n\n    it('should apply both the className from PopperProps and componentsProps.popper if both are passed', () => {\n      const { getByTestId } = render(\n        <Tooltip\n          title=\"Hello World\"\n          open\n          componentsProps={{ popper: { 'data-testid': 'popper', className: 'my-class' } }}\n          PopperProps={{ className: 'my-class-2' }}\n        >\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n\n      expect(getByTestId('popper')).to.have.class('my-class');\n      expect(getByTestId('popper')).to.have.class('my-class-2');\n      expect(getByTestId('popper')).to.have.class(classes.popper);\n    });\n\n    it('should pass the className from PopperProps to a custom Popper component', () => {\n      const CustomPopper = ({ className }) => <div data-testid=\"popper\" className={className} />;\n      const { getByTestId } = render(\n        <Tooltip\n          title=\"Hello World\"\n          open\n          components={{ Popper: CustomPopper }}\n          PopperProps={{ className: 'my-class' }}\n        >\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n\n      expect(getByTestId('popper')).to.have.class('my-class');\n      expect(getByTestId('popper')).to.have.class(classes.popper);\n    });\n\n    it('should allow className from componentsProps.tooltip and componentsProps.arrow', () => {\n      const { getByTestId } = render(\n        <Tooltip\n          title=\"Hello World\"\n          open\n          arrow\n          componentsProps={{\n            tooltip: { 'data-testid': 'tooltip', className: 'my-tooltip' },\n            arrow: { 'data-testid': 'arrow', className: 'my-arrow' },\n          }}\n        >\n          <button type=\"submit\">Hello World</button>\n        </Tooltip>,\n      );\n\n      expect(getByTestId('tooltip')).to.have.class('my-tooltip');\n      expect(getByTestId('tooltip')).to.have.class(classes.tooltip);\n      expect(getByTestId('arrow')).to.have.class('my-arrow');\n      expect(getByTestId('arrow')).to.have.class(classes.arrow);\n    });\n  });\n\n  describe('user-select state', () => {"
}
~~~

**Result 6**

~~~
Edited packages/mui-material/src/Tooltip/Tooltip.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "packages/mui-material/src/Tooltip/Tooltip.spec.tsx",
 "content": "import * as React from 'react';\nimport Tooltip from '@mui/material/Tooltip';\n\n<Tooltip title=\"Hello\" PopperProps={{ className: 'my-class' }}>\n  <button type=\"button\">Hover Me!</button>\n</Tooltip>;\n\n// every slot accepts a subset of its props\n<Tooltip title=\"Hello\" componentsProps={{ popper: { className: 'my-class' } }}>\n  <button type=\"button\">Hover Me!</button>\n</Tooltip>;\n\n<Tooltip\n  title=\"Hello\"\n  componentsProps={{\n    popper: { disablePortal: true },\n    transition: { timeout: 100 },\n    tooltip: { className: 'my-class' },\n    arrow: { className: 'my-class' },\n  }}\n>\n  <button type=\"button\">Hover Me!</button>\n</Tooltip>;\n\n<Tooltip title=\"Hello\" componentsProps={{ popper: {}, transition: {}, tooltip: {}, arrow: {} }}>\n  <button type=\"button\">Hover Me!</button>\n</Tooltip>;\n\n// @ts-expect-error className must be a string\n<Tooltip title=\"Hello\" componentsProps={{ popper: { className: 1 } }}>\n  <button type=\"button\">Hover Me!</button>\n</Tooltip>;\n"
}
~~~

#### 8. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/mui-material/src/Tooltip/Tooltip.test.js 2>&1 | tail -60; cd packages/mui-material; time npx tsc -p tsconfig.json 2>&1 | tail -30",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
Created packages/mui-material/src/Tooltip/Tooltip.spec.tsx. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 129.8s
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ............,,,.........................................
  ....,......!.!!....

  68 passing (2s)
  4 pending
  3 failing

  1) <Tooltip />
       className
         should allow className from PopperProps:
     AssertionError: expected div#mui-206700827.MuiTooltip-popper.MuiTooltip-popperInteractive.emotion-client-render-1twearc-MuiTooltip-popper[role="tooltip"][data-testid="popper"][style="position: absolute; top: 0px; left: 0px; margin: 0px; transform: translate(0px, 0px);"][data-popper-reference-hidden][data-popper-escaped][data-popper-placement="bottom"] to have class 'my-class'
      at Context.<anonymous> (packages/mui-material/src/Tooltip/Tooltip.test.js:1197:50)
      at processImmediate (node:internal/timers:466:21)

  2) <Tooltip />
       className
         should apply both the className from PopperProps and componentsProps.popper if both are passed:
     AssertionError: expected div#mui-318274264.MuiTooltip-popper.MuiTooltip-popperInteractive.my-class.emotion-client-render-1twearc-MuiTooltip-popper[role="tooltip"][data-testid="popper"][style="position: absolute; top: 0px; left: 0px; margin: 0px; transform: translate(0px, 0px);"][data-popper-reference-hidden][data-popper-escaped][data-popper-placement="bottom"] to have class 'my-class-2'
      at Context.<anonymous> (packages/mui-material/src/Tooltip/Tooltip.test.js:1229:50)
      at processImmediate (node:internal/timers:466:21)

  3) <Tooltip />
       className
         should pass the className from PopperProps to a custom Popper component:
     AssertionError: expected div.MuiTooltip-popper.MuiTooltip-popperInteractive[data-testid="popper"] to have class 'my-class'
      at Context.<anonymous> (packages/mui-material/src/Tooltip/Tooltip.test.js:1246:50)
      at processImmediate (node:internal/timers:466:21)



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
src/Tooltip/Tooltip.spec.tsx(9,43): error TS2322: Type '{ className: string; }' is not assignable to type 'PopperProps & TooltipComponentsPropsOverrides'.
  Property 'open' is missing in type '{ className: string; }' but required in type 'PopperProps'.
src/Tooltip/Tooltip.spec.tsx(16,5): error TS2322: Type '{ disablePortal: true; }' is not assignable to type 'PopperProps & TooltipComponentsPropsOverrides'.
  Property 'open' is missing in type '{ disablePortal: true; }' but required in type 'PopperProps'.
src/Tooltip/Tooltip.spec.tsx(25,43): error TS2322: Type '{}' is not assignable to type 'PopperProps & TooltipComponentsPropsOverrides'.
  Property 'open' is missing in type '{}' but required in type 'PopperProps'.

real	0m23.954s
user	0m32.066s
sys	0m1.748s

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The tests fail for the reasons given in the issue, so I'll fix the source.
~~~

#### 9. edit

~~~
{
 "path": "packages/mui-material/src/Tooltip/Tooltip.js",
 "old": "        className={clsx(classes.popper, componentsProps.popper?.className)}",
 "new": "        className={clsx(\n          classes.popper,\n          PopperProps.className,\n          componentsProps.popper?.className,\n        )}"
}
~~~

**Result 9**

~~~
Edited packages/mui-material/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/mui-material/src/Tooltip/Tooltip.d.ts",
 "old": "    popper?: PopperProps & TooltipComponentsPropsOverrides;",
 "new": "    popper?: Partial<PopperProps> & TooltipComponentsPropsOverrides;"
}
~~~

**Result 10**

~~~
Edited packages/mui-material/src/Tooltip/Tooltip.d.ts (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "NODE_ENV=test npx mocha --exit packages/mui-material/src/Tooltip/Tooltip.test.js 2>&1 | tail -20; npx prettier --check packages/mui-material/src/Tooltip/*; npx eslint --ext .js,.ts,.tsx packages/mui-material/src/Tooltip; cd packages/mui-material; npx tsc -p tsconfig.json 2>&1 | grep -v \"^../../node_modules\"",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 1, 33.6s
Browserslist: caniuse-lite is outdated. Please run:
  npx browserslist@latest --update-db
  Why you should do it regularly: https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ............,,,.........................................
  ....,..............

  71 passing (2s)
  4 pending

Checking formatting...
[warn] packages/mui-material/src/Tooltip/Tooltip.js
[warn] Code style issues found in the above file(s). Forgot to run Prettier?

~~~

**Assistant**

~~~
Prettier flags `Tooltip.js`, so I'll check what it wants.
~~~

#### 12. bash

~~~
npx prettier packages/mui-material/src/Tooltip/Tooltip.js | diff packages/mui-material/src/Tooltip/Tooltip.js -; git diff -- packages/mui-material/src/Tooltip/Tooltip.js packages/mui-material/src/Tooltip/Tooltip.d.ts
~~~

**Result 12**

~~~
exit code 0, 2.4s
682,686c682
<         className={clsx(
<           classes.popper,
<           PopperProps.className,
<           componentsProps.popper?.className,
<         )}
---
>         className={clsx(classes.popper, PopperProps.className, componentsProps.popper?.className)}
diff --git a/packages/mui-material/src/Tooltip/Tooltip.d.ts b/packages/mui-material/src/Tooltip/Tooltip.d.ts
index bad0ac0dd5..999e2eefd0 100644
--- a/packages/mui-material/src/Tooltip/Tooltip.d.ts
+++ b/packages/mui-material/src/Tooltip/Tooltip.d.ts
@@ -37,7 +37,7 @@ export interface TooltipProps extends StandardProps<React.HTMLAttributes<HTMLDiv
    * @default {}
    */
   componentsProps?: {
-    popper?: PopperProps & TooltipComponentsPropsOverrides;
+    popper?: Partial<PopperProps> & TooltipComponentsPropsOverrides;
     transition?: TransitionProps & TooltipComponentsPropsOverrides;
     tooltip?: React.HTMLProps<HTMLDivElement> &
       MUIStyledCommonProps &
diff --git a/packages/mui-material/src/Tooltip/Tooltip.js b/packages/mui-material/src/Tooltip/Tooltip.js
index 920e22f237..fdf584c46b 100644
--- a/packages/mui-material/src/Tooltip/Tooltip.js
+++ b/packages/mui-material/src/Tooltip/Tooltip.js
@@ -679,7 +679,11 @@ const Tooltip = React.forwardRef(function Tooltip(inProps, ref) {
         transition
         {...interactiveWrapperListeners}
         {...popperProps}
-        className={clsx(classes.popper, componentsProps.popper?.className)}
+        className={clsx(
+          classes.popper,
+          PopperProps.className,
+          componentsProps.popper?.className,
+        )}
         popperOptions={popperOptions}
       >
         {({ TransitionProps: TransitionPropsInner }) => (

~~~

#### 13. edit

~~~
{
 "path": "packages/mui-material/src/Tooltip/Tooltip.js",
 "old": "        className={clsx(\n          classes.popper,\n          PopperProps.className,\n          componentsProps.popper?.className,\n        )}",
 "new": "        className={clsx(classes.popper, PopperProps.className, componentsProps.popper?.className)}"
}
~~~

**Result 13**

~~~
Edited packages/mui-material/src/Tooltip/Tooltip.js (1 replacement(s)).
~~~

#### 14. bash

~~~
npx prettier --check packages/mui-material/src/Tooltip/*; NODE_ENV=test npx mocha --exit packages/mui-material/src/Tooltip/Tooltip.test.js 2>&1 | tail -5
~~~

**Result 14**

~~~
exit code 0, 9.1s
Checking formatting...
All matched files use Prettier code style!
  ....,..............

  71 passing (3s)
  4 pending


~~~

**Assistant**

~~~
I fixed both halves of the issue: `className` from `PopperProps` is now applied, and TypeScript accepts partial props in `componentsProps.popper`. The Tooltip tests, ESLint and Prettier pass. Type-checking `mui-material` gives no errors in the project's own files. The errors that remain are in `node_modules` type packages and were there before the fix.

**Fix**
- **`Tooltip.js`**: the popper's `className` only used the internal class and `componentsProps.popper.className`, which overwrote the one from `PopperProps`. All three are now combined, so if you pass both props, both classes apply.
- **`Tooltip.d.ts`**: `componentsProps.popper` is now `Partial<PopperProps>`, matching the existing `PopperProps` prop. `{ className: '…' }` no longer needs `open`.

**Tests** (these won't be in the patch)
- In `Tooltip.test.js` I added cases for `className` from either prop, from both together, with a custom `Popper` component, and on the tooltip and arrow slots.
- A new `Tooltip.spec.tsx` covers the types. The cases for this bug failed before the fix and pass now.

**Not changed:** `componentsProps.popper.popperOptions` is still ignored at runtime, because only `PopperProps.popperOptions` is read. It's a similar problem but outside this issue, so it may deserve a follow-up.
~~~

Session completed.
