# mui__material-ui-34158

Local evaluation result: unresolved.

Submitted patch SHA-256: `e7a4c06dee76346c98be7c6a5048fce2b308c90368d6594ca6da40464fe39b36`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head; grep -rlE "SelectUnstyled|useSelect|useListbox|ListboxUnstyled|MultiSelect" --include=* packages docs/data docs/src docs/pages/experiments test 2>/dev/null | grep -v node_modules | grep -v /build/ | head -100
~~~

#### 2. bash

~~~
cd /testbed/packages/mui-base/src && ls SelectUnstyled MultiSelectUnstyled ListboxUnstyled; cat ListboxUnstyled/useListbox.ts ListboxUnstyled/useControllableReducer.ts ListboxUnstyled/useListbox.types.ts
~~~

#### 3. bash

~~~
cd /testbed/packages/mui-base/src && cat SelectUnstyled/useSelect.ts SelectUnstyled/useSelect.types.ts; cat SelectUnstyled/SelectUnstyled.tsx MultiSelectUnstyled/MultiSelectUnstyled.tsx
~~~

**Result 1**

~~~
exit code 0, 2.4s
d88ab9ebdc [docs] Add notification for MUI Base announcement post (#34295)
608f8f7031 [blog] Correct 2021 survey data interpretation (#34291)
1eadbf9738 Lock file maintenance (#34161)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.types.ts
packages/mui-base/src/MultiSelectUnstyled/index.ts
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.tsx
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx
packages/mui-base/src/index.d.ts
packages/mui-base/src/OptionGroupUnstyled/OptionGroupUnstyled.tsx
packages/mui-base/src/index.js
packages/mui-base/src/OptionUnstyled/OptionUnstyled.types.ts
packages/mui-base/src/OptionUnstyled/OptionUnstyled.tsx
packages/mui-base/src/OptionUnstyled/OptionUnstyled.test.tsx
packages/mui-base/src/MenuUnstyled/useMenu.ts
packages/mui-base/src/MenuUnstyled/useMenu.types.ts
packages/mui-base/src/ListboxUnstyled/useControllableReducer.test.tsx
packages/mui-base/src/ListboxUnstyled/index.ts
packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts
packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts
packages/mui-base/src/ListboxUnstyled/useListbox.ts
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts
packages/mui-base/src/SelectUnstyled/useSelect.ts
packages/mui-base/src/SelectUnstyled/index.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx
packages/mui-base/src/SelectUnstyled/defaultOptionStringifier.ts
packages/mui-base/src/SelectUnstyled/useSelect.types.ts
packages/mui-base/src/SelectUnstyled/utils.tsx
packages/mui-base/src/SelectUnstyled/SelectUnstyled.tsx
packages/mui-base/src/SelectUnstyled/SelectUnstyled.types.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyledContext.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx
packages/mui-base/src/SelectUnstyled/selectUnstyledClasses.ts
packages/mui-base/test/typescript/moduleAugmentation/selectUnstyledComponentsProps.spec.tsx
packages/mui-base/test/integration/SelectUnstyled.test.tsx
packages/mui-joy/src/List/List.tsx
packages/mui-joy/src/Option/OptionProps.ts
packages/mui-joy/src/Option/Option.tsx
packages/mui-joy/src/Select/Select.tsx
packages/mui-joy/src/Select/SelectProps.ts
packages/mui-codemod/src/v5.0.0/jss-to-styled.test/eighth.expected.js
packages/mui-codemod/src/v5.0.0/jss-to-styled.test/eighth.actual.js
packages/mui-material/src/OverridableComponent.d.ts
packages/mui-types/index.d.ts
packages/mui-lab/src/TreeView/TreeView.d.ts
docs/data/material/components/tree-view/MultiSelectTreeView.js
docs/data/material/components/tree-view/tree-view-pt.md
docs/data/material/components/tree-view/tree-view.md
docs/data/material/components/tree-view/tree-view-zh.md
docs/data/material/components/tree-view/MultiSelectTreeView.tsx
docs/data/base/components/select/UnstyledSelectGrouping.tsx
docs/data/base/components/select/UnstyledSelectMultiple.tsx.preview
docs/data/base/components/select/select-zh.md
docs/data/base/components/select/UnstyledSelectIntroduction.js
docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx
docs/data/base/components/select/UnstyledSelectRichOptions.tsx
docs/data/base/components/select/UnstyledSelectGrouping.js
docs/data/base/components/select/UnstyledSelectControlled.tsx
docs/data/base/components/select/UnstyledSelectMultiple.js
docs/data/base/components/select/UnstyledSelectObjectValues.js
docs/data/base/components/select/UnstyledSelectMultiple.tsx
docs/data/base/components/select/UseSelect.tsx
docs/data/base/components/select/UnstyledSelectCustomRenderValue.js
docs/data/base/components/select/UnstyledSelectObjectValues.tsx
docs/data/base/components/select/UnstyledSelectRichOptions.js
docs/data/base/components/select/UnstyledSelectSimple.tsx
docs/data/base/components/select/select-pt.md
docs/data/base/components/select/UnstyledSelectObjectValuesForm.js
docs/data/base/components/select/UseSelect.js
docs/data/base/components/select/UnstyledSelectIntroduction.tsx
docs/data/base/components/select/UnstyledSelectControlled.js
docs/data/base/components/select/select.md
docs/data/base/components/select/UnstyledSelectSimple.js
docs/data/base/components/select/UnstyledSelectCustomRenderValue.tsx
test/regressions/index.js

~~~

**Result 2**

~~~
exit code 0, 0.2s
ListboxUnstyled:
defaultListboxReducer.test.ts
defaultListboxReducer.ts
index.ts
useControllableReducer.test.tsx
useControllableReducer.ts
useListbox.test.tsx
useListbox.ts
useListbox.types.ts

MultiSelectUnstyled:
MultiSelectUnstyled.spec.tsx
MultiSelectUnstyled.test.tsx
MultiSelectUnstyled.tsx
MultiSelectUnstyled.types.ts
index.ts

SelectUnstyled:
SelectUnstyled.spec.tsx
SelectUnstyled.test.tsx
SelectUnstyled.tsx
SelectUnstyled.types.ts
SelectUnstyledContext.ts
defaultOptionStringifier.ts
index.ts
selectUnstyledClasses.ts
useSelect.ts
useSelect.types.ts
utils.tsx
import * as React from 'react';
import { unstable_useForkRef as useForkRef, unstable_useId as useId } from '@mui/utils';
import {
  UseListboxParameters,
  UseListboxPropsWithDefaults,
  ActionTypes,
  OptionState,
  UseListboxOptionSlotProps,
  UseListboxRootSlotProps,
} from './useListbox.types';
import defaultReducer from './defaultListboxReducer';
import useControllableReducer from './useControllableReducer';
import areArraysEqual from '../utils/areArraysEqual';
import { EventHandlers } from '../utils/types';

const TEXT_NAVIGATION_RESET_TIMEOUT = 500; // milliseconds

const defaultOptionComparer = <TOption>(optionA: TOption, optionB: TOption) => optionA === optionB;
const defaultIsOptionDisabled = () => false;
const defaultOptionStringifier = <TOption>(option: TOption) =>
  typeof option === 'string' ? option : String(option);

export default function useListbox<TOption>(props: UseListboxParameters<TOption>) {
  const {
    disabledItemsFocusable = false,
    disableListWrap = false,
    focusManagement = 'activeDescendant',
    id: idProp,
    isOptionDisabled = defaultIsOptionDisabled,
    listboxRef: externalListboxRef,
    multiple = false,
    optionComparer = defaultOptionComparer,
    optionStringifier = defaultOptionStringifier,
    options,
    stateReducer: externalReducer,
  } = props;

  const id = useId(idProp);

  function defaultIdGenerator(_: TOption, index: number) {
    return `${id}-option-${index}`;
  }

  const optionIdGenerator = props.optionIdGenerator ?? defaultIdGenerator;

  const propsWithDefaults: UseListboxPropsWithDefaults<TOption> = {
    ...props,
    disabledItemsFocusable,
    disableListWrap,
    focusManagement,
    isOptionDisabled,
    multiple,
    optionComparer,
    optionStringifier,
  };

  const listboxRef = React.useRef<HTMLUListElement>(null);
  const handleRef = useForkRef(externalListboxRef, listboxRef);

  const textCriteriaRef = React.useRef<{
    searchString: string;
    lastTime: number | null;
  }>({
    searchString: '',
    lastTime: null,
  });

  const [{ highlightedValue, selectedValue }, dispatch] = useControllableReducer(
    defaultReducer,
    externalReducer,
    propsWithDefaults,
  );

  const highlightedIndex = React.useMemo(() => {
    return highlightedValue == null
      ? -1
      : options.findIndex((option) => optionComparer(option, highlightedValue));
  }, [highlightedValue, options, optionComparer]);

  const previousOptions = React.useRef<TOption[]>([]);

  React.useEffect(() => {
    if (areArraysEqual(previousOptions.current, options, optionComparer)) {
      return;
    }

    dispatch({
      type: ActionTypes.optionsChange,
      options,
      previousOptions: previousOptions.current,
      props: propsWithDefaults,
    });

    previousOptions.current = options;

    // No need to re-run this effect if props change
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [options, optionComparer, dispatch]);

  const setSelectedValue = React.useCallback(
    (option: TOption | TOption[] | null) => {
      dispatch({
        type: ActionTypes.setValue,
        value: option,
      });
    },
    [dispatch],
  );

  const setHighlightedValue = React.useCallback(
    (option: TOption | null) => {
      dispatch({
        type: ActionTypes.setHighlight,
        highlight: option,
      });
    },
    [dispatch],
  );

  const createHandleOptionClick =
    (option: TOption, other: Record<string, React.EventHandler<any>>) =>
    (event: React.MouseEvent) => {
      other.onClick?.(event);
      if (event.defaultPrevented) {
        return;
      }

      event.preventDefault();

      dispatch({
        type: ActionTypes.optionClick,
        option,
        event,
        props: propsWithDefaults,
      });
    };

  const createHandleOptionMouseOver =
    (option: TOption, other: Record<string, React.EventHandler<any>>) =>
    (event: React.MouseEvent) => {
      other.onMouseOver?.(event);
      if (event.defaultPrevented) {
        return;
      }

      dispatch({
        type: ActionTypes.optionHover,
        option,
        event,
        props: propsWithDefaults,
      });
    };

  const createHandleKeyDown =
    (other: Record<string, React.EventHandler<any>>) =>
    (event: React.KeyboardEvent<HTMLElement>) => {
      other.onKeyDown?.(event);

      if (event.defaultPrevented) {
        return;
      }

      const keysToPreventDefault = ['ArrowUp', 'ArrowDown', 'Home', 'End', 'PageUp', 'PageDown'];

      if (focusManagement === 'activeDescendant') {
        // When the child element is focused using the activeDescendant attribute,
        // the listbox handles keyboard events on its behalf.
        // We have to `preventDefault()` is this case to prevent the browser from
        // scrolling the view when space is pressed or submitting forms when enter is pressed.
        keysToPreventDefault.push(' ', 'Enter');
      }

      if (keysToPreventDefault.includes(event.key)) {
        event.preventDefault();
      }

      dispatch({
        type: ActionTypes.keyDown,
        event,
        props: propsWithDefaults,
      });

      // Handle text navigation
      if (event.key.length === 1 && event.key !== ' ') {
        const textCriteria = textCriteriaRef.current;
        const lowerKey = event.key.toLowerCase();
        const currentTime = performance.now();
        if (
          textCriteria.searchString.length > 0 &&

...[4597 characters omitted]...
 event handlers when reducer returns changed state.
 */
function useStateChangeDetection<TOption>(
  nextState: ListboxState<TOption>,
  internalPreviousState: ListboxState<TOption>,
  propsRef: React.RefObject<UseListboxPropsWithDefaults<TOption>>,
  hasDispatchedActionRef: React.MutableRefObject<boolean>,
) {
  React.useEffect(() => {
    if (!propsRef.current || !hasDispatchedActionRef.current) {
      // Detect changes only if an action has been dispatched.
      return;
    }

    hasDispatchedActionRef.current = false;

    const previousState = getControlledState(internalPreviousState, propsRef.current);
    const { multiple, optionComparer } = propsRef.current;

    if (multiple) {
      const previousSelectedValues = (previousState?.selectedValue ?? []) as TOption[];
      const nextSelectedValues = nextState.selectedValue as TOption[];
      const onChange = propsRef.current.onChange as ((value: TOption[]) => void) | undefined;

      if (!areArraysEqual(nextSelectedValues, previousSelectedValues, optionComparer)) {
        onChange?.(nextSelectedValues);
      }
    } else {
      const previousSelectedValue = previousState?.selectedValue as TOption | null;
      const nextSelectedValue = nextState.selectedValue as TOption | null;
      const onChange = propsRef.current.onChange as ((value: TOption | null) => void) | undefined;

      if (!areOptionsEqual(nextSelectedValue, previousSelectedValue, optionComparer)) {
        onChange?.(nextSelectedValue);
      }
    }
  }, [nextState.selectedValue, internalPreviousState, propsRef, hasDispatchedActionRef]);

  React.useEffect(() => {
    if (!propsRef.current) {
      return;
    }

    // Fires the highlightChange event when reducer returns changed `highlightedValue`.
    if (
      !areOptionsEqual(
        internalPreviousState.highlightedValue,
        nextState.highlightedValue,
        propsRef.current.optionComparer,
      )
    ) {
      propsRef.current?.onHighlightChange?.(nextState.highlightedValue);
    }
  }, [nextState.highlightedValue, internalPreviousState.highlightedValue, propsRef]);
}

export default function useControllableReducer<TOption>(
  internalReducer: ListboxReducer<TOption>,
  externalReducer: ListboxReducer<TOption> | undefined,
  props: UseListboxPropsWithDefaults<TOption>,
): [ListboxState<TOption>, (action: ListboxAction<TOption>) => void] {
  const { value, defaultValue } = props;

  const propsRef = React.useRef(props);
  propsRef.current = props;

  const hasDispatchedActionRef = React.useRef(false);

  const initialSelectedValue =
    (value === undefined ? defaultValue : value) ?? (props.multiple ? [] : null);

  const initalState = {
    highlightedValue: null,
    selectedValue: initialSelectedValue,
  };

  const combinedReducer = React.useCallback(
    (state: ListboxState<TOption>, action: ListboxAction<TOption>) => {
      hasDispatchedActionRef.current = true;

      if (externalReducer) {
        return externalReducer(getControlledState(state, propsRef.current), action);
      }

      return internalReducer(getControlledState(state, propsRef.current), action);
    },
    [externalReducer, internalReducer, propsRef],
  );

  const [nextState, dispatch] = React.useReducer(combinedReducer, initalState);

  const previousState = React.useRef<ListboxState<TOption>>(initalState);
  React.useEffect(() => {
    previousState.current = nextState;
  }, [previousState, nextState]);

  useStateChangeDetection<TOption>(
    nextState,
    previousState.current,
    propsRef,
    hasDispatchedActionRef,
  );
  return [getControlledState(nextState, propsRef.current), dispatch];
}
import * as React from 'react';

type UseListboxStrictPropsRequiredKeys =
  | 'isOptionDisabled'
  | 'disableListWrap'
  | 'disabledItemsFocusable'
  | 'optionComparer'
  | 'optionStringifier'
  | 'multiple';

export type UseListboxPropsWithDefaults<TOption> = Omit<
  UseListboxParameters<TOption>,
  UseListboxStrictPropsRequiredKeys
> &
  Required<Pick<UseListboxParameters<TOption>, UseListboxStrictPropsRequiredKeys>>;

export type FocusManagementType = 'DOM' | 'activeDescendant';

enum ActionTypes {
  blur = 'blur',
  focus = 'focus',
  keyDown = 'keyDown',
  optionClick = 'optionClick',
  optionHover = 'optionHover',
  optionsChange = 'optionsChange',
  setValue = 'setValue',
  setHighlight = 'setHighlight',
  textNavigation = 'textNagivation',
}

// split declaration and export due to https://github.com/codesandbox/codesandbox-client/issues/6435
export { ActionTypes };

interface OptionClickAction<TOption> {
  type: ActionTypes.optionClick;
  option: TOption;
  event: React.MouseEvent;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface OptionHoverAction<TOption> {
  type: ActionTypes.optionHover;
  option: TOption;
  event: React.MouseEvent;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface FocusAction<TOption> {
  type: ActionTypes.focus;
  event: React.FocusEvent;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface BlurAction<TOption> {
  type: ActionTypes.blur;
  event: React.FocusEvent;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface KeyDownAction<TOption> {
  type: ActionTypes.keyDown;
  event: React.KeyboardEvent;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface SetValueAction<TOption> {
  type: ActionTypes.setValue;
  value: TOption | TOption[] | null;
}

interface SetHighlightAction<TOption> {
  type: ActionTypes.setHighlight;
  highlight: TOption | null;
}

interface TextNavigationAction<TOption> {
  type: ActionTypes.textNavigation;
  searchString: string;
  props: UseListboxPropsWithDefaults<TOption>;
}

interface OptionsChangeAction<TOption> {
  type: ActionTypes.optionsChange;
  options: TOption[];
  previousOptions: TOption[];
  props: UseListboxPropsWithDefaults<TOption>;
}

export type ListboxAction<TOption> =
  | OptionClickAction<TOption>
  | OptionHoverAction<TOption>
  | FocusAction<TOption>
  | BlurAction<TOption>
  | KeyDownAction<TOption>
  | SetHighlightAction<TOption>
  | TextNavigationAction<TOption>
  | SetValueAction<TOption>
  | OptionsChangeAction<TOption>;

export interface ListboxState<TOption> {
  highlightedValue: TOption | null;
  selectedValue: TOption | TOption[] | null;
}

export type ListboxReducer<TOption> = (
  state: ListboxState<TOption>,
  action: ListboxAction<TOption>,
) => ListboxState<TOption>;

interface UseListboxCommonProps<TOption> {
  /**
   * If `true`, it will be possible to highlight disabled options.
   * @default false
   */
  disabledItemsFocusable?: boolean;
  /**
   * If `true`, the highlight will not wrap around the list if arrow keys are used.
   * @default false
   */
  disableListWrap?: boolean;
  focusManagement?: FocusManagementType;
  /**
   * Id attribute of the listbox.
   */
  id?: string;
  /**
   * A function that determines if a particular option is disabled.
   * @default () => false
   */
  isOptionDisabled?: (option: TOption, index: number) => boolean;
  /**
   * Ref of the listbox DOM element.
   */
  listboxRef?: React.Ref<any>;
  /**
   * Callback fired when the highlighted option changes.
   */
  onHighlightChange?: (option: TOption | null) => void;
  /**
   * A function that tests equality between two options.
   * @default (a, b) => a === b
   */
  optionComparer?: (optionA: TOption, optionB: TOption) => boolean;
  /**
   * A function that generates the id attribute of individual options.
   */
  optionIdGenerator?: (option: TOption, index: number) => string;
  /**
   * A function that converts an object to its string representation
   * @default (o) => o
   */
  optionStringifier?: (option: TOption) => string | undefined;
  /**
   * Array of options to be rendered in the list.
   */
  options: TOption[];
  /**
   * Custom state reducer function. It calculates the new state (highlighted and selected options)
   * based on the previous one and the performed action.
   */
  stateReducer?: ListboxReducer<TOption>;
}

interface UseSingleSelectListboxParameters<TOption> extends UseListboxCommonProps<TOption> {
  /**
   * The default selected value. Use when the component is not controlled.
   */
  defaultValue?: TOption | null;
  /**
   * If `true`, the component will allow to select multiple options.
   * @default false
   */
  multiple?: false;
  /**
   * The selected value. Use when the component is controlled.
   */
  value?: TOption | null;
  /**
   * Callback fired when the value changes.
   */
  onChange?: (value: TOption) => void;
}

interface UseMultiSelectListboxParameters<TOption> extends UseListboxCommonProps<TOption> {
  /**
   * The default selected value. Use when the component is not controlled.
   */
  defaultValue?: TOption[];
  /**
   * If `true`, the component will allow to select multiple options.
   * @default false
   */
  multiple: true;
  /**
   * The selected value. Use when the component is controlled.
   */
  value?: TOption[];
  /**
   * Callback fired when the value changes.
   */
  onChange?: (value: TOption[]) => void;
}

export type UseListboxParameters<TOption> =
  | UseSingleSelectListboxParameters<TOption>
  | UseMultiSelectListboxParameters<TOption>;

export interface OptionState {
  disabled: boolean;
  highlighted: boolean;
  selected: boolean;
}

interface UseListboxRootSlotOwnProps {
  'aria-activedescendant'?: React.AriaAttributes['aria-activedescendant'];
  id?: string;
  onBlur: React.FocusEventHandler;
  onKeyDown: React.KeyboardEventHandler;
  role: React.AriaRole;
  tabIndex: number;
  ref: React.Ref<any>;
}

export type UseListboxRootSlotProps<TOther = {}> = TOther & UseListboxRootSlotOwnProps;

interface UseListboxOptionSlotOwnProps {
  'aria-disabled': React.AriaAttributes['aria-disabled'];
  'aria-selected': React.AriaAttributes['aria-selected'];
  id?: string;
  onClick: React.MouseEventHandler;
  role: React.AriaRole;
}

export type UseListboxOptionSlotProps<TOther = {}> = Omit<
  TOther,
  keyof UseListboxOptionSlotOwnProps
> &
  UseListboxOptionSlotOwnProps;

~~~

**Result 3**

~~~
exit code 0, 0.2s
import * as React from 'react';
import {
  unstable_useControlled as useControlled,
  unstable_useForkRef as useForkRef,
} from '@mui/utils';
import { useButton } from '../ButtonUnstyled';
import {
  SelectOption,
  UseSelectButtonSlotProps,
  UseSelectListboxSlotProps,
  UseSelectMultiParameters,
  UseSelectMultiResult,
  UseSelectOptionSlotProps,
  UseSelectParameters,
  UseSelectSingleParameters,
  UseSelectSingleResult,
} from './useSelect.types';
import {
  ListboxReducer,
  useListbox,
  defaultListboxReducer,
  ActionTypes,
  UseListboxParameters,
} from '../ListboxUnstyled';
import { EventHandlers } from '../utils/types';
import defaultOptionStringifier from './defaultOptionStringifier';

function useSelect<TValue>(props: UseSelectSingleParameters<TValue>): UseSelectSingleResult<TValue>;
function useSelect<TValue>(props: UseSelectMultiParameters<TValue>): UseSelectMultiResult<TValue>;
function useSelect<TValue>(props: UseSelectParameters<TValue>) {
  const {
    buttonRef: buttonRefProp,
    defaultValue,
    disabled = false,
    listboxId,
    listboxRef: listboxRefProp,
    multiple = false,
    onChange,
    onOpenChange,
    open = false,
    options,
    optionStringifier = defaultOptionStringifier,
    value: valueProp,
  } = props;

  const buttonRef = React.useRef<HTMLElement>(null);
  const handleButtonRef = useForkRef(buttonRefProp, buttonRef);

  const listboxRef = React.useRef<HTMLElement | null>(null);

  const [value, setValue] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: 'SelectUnstyled',
    state: 'value',
  });

  // prevents closing the listbox on keyUp right after opening it
  const ignoreEnterKeyUp = React.useRef(false);

  // prevents reopening the listbox when button is clicked
  // (listbox closes on lost focus, then immediately reopens on click)
  const ignoreClick = React.useRef(false);

  // Ensure the listbox is focused after opening
  const [listboxFocusRequested, requestListboxFocus] = React.useState(false);

  const focusListboxIfRequested = React.useCallback(() => {
    if (listboxFocusRequested && listboxRef.current != null) {
      listboxRef.current.focus();
      requestListboxFocus(false);
    }
  }, [listboxFocusRequested]);

  const updateListboxRef = (listboxElement: HTMLUListElement | null) => {
    listboxRef.current = listboxElement;
    focusListboxIfRequested();
  };

  const handleListboxRef = useForkRef(useForkRef(listboxRefProp, listboxRef), updateListboxRef);

  React.useEffect(() => {
    focusListboxIfRequested();
  }, [focusListboxIfRequested]);

  React.useEffect(() => {
    requestListboxFocus(open);
  }, [open]);

  const createHandleMouseDown =
    (otherHandlers?: Record<string, React.EventHandler<any>>) =>
    (event: React.MouseEvent<HTMLElement>) => {
      otherHandlers?.onMouseDown?.(event);
      if (!event.defaultPrevented && open) {
        ignoreClick.current = true;
      }
    };

  const createHandleButtonClick =
    (otherHandlers?: Record<string, React.EventHandler<any>>) => (event: React.MouseEvent) => {
      otherHandlers?.onClick?.(event);
      if (!event.defaultPrevented && !ignoreClick.current) {
        onOpenChange?.(!open);
      }

      ignoreClick.current = false;
    };

  const createHandleButtonKeyDown =
    (otherHandlers?: Record<string, React.EventHandler<any>>) => (event: React.KeyboardEvent) => {
      otherHandlers?.onKeyDown?.(event);
      if (event.defaultPrevented) {
        return;
      }

      if (event.key === 'Enter') {
        ignoreEnterKeyUp.current = true;
      }

      if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
        event.preventDefault();
        onOpenChange?.(true);
      }
    };

  const createHandleListboxKeyUp =
    (otherHandlers?: Record<string, React.EventHandler<any>>) => (event: React.KeyboardEvent) => {
      otherHandlers?.onKeyUp?.(event);
      if (event.defaultPrevented) {
        return;
      }

      const closingKeys = multiple ? ['Escape'] : ['Escape', 'Enter', ' '];

      if (open && !ignoreEnterKeyUp.current && closingKeys.includes(event.key)) {
        buttonRef?.current?.focus();
      }

      ignoreEnterKeyUp.current = false;
    };

  const createHandleListboxItemClick =
    (otherHandlers?: Record<string, React.EventHandler<any>>) => (event: React.MouseEvent) => {
      otherHandlers?.onClick?.(event);
      if (event.defaultPrevented) {
        return;
      }

      if (!multiple) {
        onOpenChange?.(false);
      }
    };

  const createHandleListboxBlur =
    (otherHandlers?: Record<string, React.EventHandler<any>>) => (event: React.FocusEvent) => {
      otherHandlers?.onBlur?.(event);
      if (!event.defaultPrevented) {
        onOpenChange?.(false);
      }
    };

  const listboxReducer: ListboxReducer<SelectOption<TValue>> = (state, action) => {
    const newState = defaultListboxReducer(state, action);

    // change selection when listbox is closed
    if (
      action.type === ActionTypes.keyDown &&
      !open &&
      (action.event.key === 'ArrowUp' || action.event.key === 'ArrowDown')
    ) {
      return {
        ...newState,
        selectedValue: newState.highlightedValue,
      };
    }

    if (
      action.type === ActionTypes.blur ||
      action.type === ActionTypes.setValue ||
      action.type === ActionTypes.optionsChange
    ) {
      return {
        ...newState,
        highlightedValue: newState.selectedValue as SelectOption<TValue>,
      };
    }

    return newState;
  };

  const {
    getRootProps: getButtonRootProps,
    active: buttonActive,
    focusVisible: buttonFocusVisible,
  } = useButton({
    disabled,
    ref: handleButtonRef,
  });

  const selectedOption = React.useMemo(
    () =>
      props.multiple
        ? props.options.filter((o) => (value as TValue[]).includes(o.value))
        : props.options.find((o) => o.value === value) ?? null,
    [props.multiple, props.options, value],
  );

  let useListboxParameters: UseListboxPar
...[16448 characters omitted]...
s,
  MultiSelectUnstyledRootSlotProps,
  MultiSelectUnstyledType,
} from './MultiSelectUnstyled.types';
import { flattenOptionGroups, getOptionsFromChildren } from '../SelectUnstyled/utils';
import useSelect from '../SelectUnstyled/useSelect';
import { SelectChild, SelectOption } from '../SelectUnstyled/useSelect.types';
import { useSlotProps, WithOptionalOwnerState } from '../utils';
import PopperUnstyled from '../PopperUnstyled';
import {
  SelectUnstyledContext,
  SelectUnstyledContextType,
} from '../SelectUnstyled/SelectUnstyledContext';
import composeClasses from '../composeClasses';
import { getSelectUnstyledUtilityClass } from '../SelectUnstyled/selectUnstyledClasses';
import defaultOptionStringifier from '../SelectUnstyled/defaultOptionStringifier';

function defaultRenderMultipleValues<TValue>(selectedOptions: SelectOption<TValue>[]) {
  return <React.Fragment>{selectedOptions.map((o) => o.label).join(', ')}</React.Fragment>;
}

function defaultFormValueProvider<TValue>(selectedOptions: SelectOption<TValue>[]) {
  if (selectedOptions.length === 0) {
    return '';
  }

  if (
    selectedOptions.every(
      (o) =>
        typeof o.value === 'string' || typeof o.value === 'number' || typeof o.value === 'boolean',
    )
  ) {
    return selectedOptions.map((o) => String(o.value));
  }

  return JSON.stringify(selectedOptions.map((o) => o.value));
}

function useUtilityClasses(ownerState: MultiSelectUnstyledOwnerState<any>) {
  const { active, disabled, open, focusVisible } = ownerState;

  const slots = {
    root: [
      'root',
      disabled && 'disabled',
      focusVisible && 'focusVisible',
      active && 'active',
      open && 'expanded',
    ],
    listbox: ['listbox', disabled && 'disabled'],
    popper: ['popper'],
  };

  return composeClasses(slots, getSelectUnstyledUtilityClass, {});
}

/**
 * The foundation for building custom-styled multi-selection select components.
 *
 * Demos:
 *
 * - [Unstyled select](https://mui.com/base/react-select/)
 *
 * API:
 *
 * - [MultiSelectUnstyled API](https://mui.com/base/api/multi-select-unstyled/)
 */
const MultiSelectUnstyled = React.forwardRef(function MultiSelectUnstyled<TValue extends {}>(
  props: MultiSelectUnstyledProps<TValue>,
  forwardedRef: React.ForwardedRef<any>,
) {
  const {
    autoFocus,
    children,
    component,
    components = {},
    componentsProps = {},
    defaultListboxOpen = false,
    defaultValue = [],
    disabled: disabledProp,
    getSerializedValue = defaultFormValueProvider,
    listboxId,
    listboxOpen: listboxOpenProp,
    name,
    onChange,
    onListboxOpenChange,
    optionStringifier = defaultOptionStringifier,
    value: valueProp,
    ...other
  } = props;

  const renderValue = props.renderValue ?? defaultRenderMultipleValues;

  const [groupedOptions, setGroupedOptions] = React.useState<SelectChild<TValue>[]>([]);
  const options = React.useMemo(() => flattenOptionGroups(groupedOptions), [groupedOptions]);
  const [listboxOpen, setListboxOpen] = useControlled({
    controlled: listboxOpenProp,
    default: defaultListboxOpen,
    name: 'MultiSelectUnstyled',
    state: 'listboxOpen',
  });

  React.useEffect(() => {
    setGroupedOptions(getOptionsFromChildren(children));
  }, [children]);

  const [buttonDefined, setButtonDefined] = React.useState(false);
  const buttonRef = React.useRef<HTMLElement | null>(null);
  const listboxRef = React.useRef<HTMLElement>(null);

  const Button = component ?? components.Root ?? 'button';
  const ListboxRoot = components.Listbox ?? 'ul';
  const Popper = components.Popper ?? PopperUnstyled;

  const handleButtonRefChange = React.useCallback((element: HTMLElement | null) => {
    setButtonDefined(element != null);
  }, []);

  const handleButtonRef = useForkRef(forwardedRef, useForkRef(buttonRef, handleButtonRefChange));

  React.useEffect(() => {
    if (autoFocus) {
      buttonRef.current!.focus();
    }
  }, [autoFocus]);

  const handleOpenChange = (isOpen: boolean) => {
    setListboxOpen(isOpen);
    onListboxOpenChange?.(isOpen);
  };

  const {
    buttonActive,
    buttonFocusVisible,
    disabled,
    getButtonProps,
    getListboxProps,
    getOptionProps,
    getOptionState,
    value,
  } = useSelect<TValue>({
    buttonRef: handleButtonRef,
    defaultValue,
    disabled: disabledProp,
    listboxId,
    multiple: true,
    onChange,
    onOpenChange: handleOpenChange,
    open: listboxOpen,
    options,
    optionStringifier,
    value: valueProp,
  });

  const ownerState: MultiSelectUnstyledOwnerState<TValue> = {
    ...props,
    active: buttonActive,
    defaultListboxOpen,
    disabled,
    focusVisible: buttonFocusVisible,
    open: listboxOpen,
    renderValue,
    value,
  };

  const classes = useUtilityClasses(ownerState);

  const selectedOptions = React.useMemo(() => {
    if (value == null) {
      return [];
    }
    return options.filter((o) => (value as TValue[]).includes(o.value));
  }, [options, value]);

  const buttonProps: WithOptionalOwnerState<MultiSelectUnstyledRootSlotProps<TValue>> =
    useSlotProps({
      elementType: Button,
      getSlotProps: getButtonProps,
      externalSlotProps: componentsProps.root,
      externalForwardedProps: other,
      ownerState,
      className: classes.root,
    });

  const listboxProps: WithOptionalOwnerState<MultiSelectUnstyledListboxSlotProps<TValue>> =
    useSlotProps({
      elementType: ListboxRoot,
      getSlotProps: getListboxProps,
      externalSlotProps: componentsProps.listbox,
      additionalProps: {
        ref: listboxRef,
      },
      ownerState,
      className: classes.listbox,
    });

  const popperProps: MultiSelectUnstyledPopperSlotProps<TValue> = useSlotProps({
    elementType: Popper,
    externalSlotProps: componentsProps.popper,
    additionalProps: {
      anchorEl: buttonRef.current,
      disablePortal: true,
      open: listboxOpen,
      placement: 'bottom-start' as const,
      role: undefined,
    },
    ownerState,
    className: classes.popper,
  });

  const context: SelectUnstyledContextType = {
    getOptionProps,
    getOptionState,
    listboxRef,
  };

  return (
    <React.Fragment>
      <Button {...buttonProps}>{renderValue(selectedOptions)}</Button>
      {buttonDefined && (
        <Popper {...popperProps}>
          <ListboxRoot {...listboxProps}>
            <SelectUnstyledContext.Provider value={context}>
              {children}
            </SelectUnstyledContext.Provider>
          </ListboxRoot>
        </Popper>
      )}

      {name && <input type="hidden" name={name} value={getSerializedValue(selectedOptions)} />}
    </React.Fragment>
  );
}) as MultiSelectUnstyledType;

MultiSelectUnstyled.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * If `true`, the select element is focused during the first mount
   * @default false
   */
  autoFocus: PropTypes.bool,
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * The components used for each slot inside the Select.
   * Either a string to use a HTML element or a component.
   * @default {}
   */
  components: PropTypes /* @typescript-to-proptypes-ignore */.shape({
    Listbox: PropTypes.elementType,
    Popper: PropTypes.elementType,
    Root: PropTypes.elementType,
  }),
  /**
   * The props used for each slot inside the Input.
   * @default {}
   */
  componentsProps: PropTypes.shape({
    listbox: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    popper: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    root: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
  }),
  /**
   * If `true`, the select will be initially open.
   * @default false
   */
  defaultListboxOpen: PropTypes.bool,
  /**
   * The default selected values. Use when the component is not controlled.
   * @default []
   */
  defaultValue: PropTypes.array,
  /**
   * If `true`, the select is disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * A function to convert the currently selected values to a type accepted by HTML input.
   * Used to set a value of a hidden input associated with the select,
   * so that the selected values can be posted with a form.
   */
  getSerializedValue: PropTypes.func,
  /**
   * `id` attribute of the listbox element.
   * Also used to derive the `id` attributes of options.
   */
  listboxId: PropTypes.string,
  /**
   * Controls the open state of the select's listbox.
   * @default undefined
   */
  listboxOpen: PropTypes.bool,
  /**
   * Name of the element. For example used by the server to identify the fields in form submits.
   * If the name is provided, the component will render a hidden input element that can be submitted to a server.
   */
  name: PropTypes.string,
  /**
   * Callback fired when an option is selected.
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see listboxOpen).
   */
  onListboxOpenChange: PropTypes.func,
  /**
   * A function used to convert the option label to a string.
   * It's useful when labels are elements and need to be converted to plain text
   * to enable navigation using character keys on a keyboard.
   *
   * @default defaultOptionStringifier
   */
  optionStringifier: PropTypes.func,
  /**
   * Function that customizes the rendering of the selected values.
   */
  renderValue: PropTypes.func,
  /**
   * The selected values.
   * Set to an empty array to deselect all options.
   */
  value: PropTypes.array,
} as any;

export default MultiSelectUnstyled;

~~~

#### 4. bash

~~~
cd /testbed/packages/mui-base/src && sed -n 215,420p SelectUnstyled/useSelect.ts; sed -n 210,340p ListboxUnstyled/useListbox.ts; sed -n 1,50p ListboxUnstyled/useControllableReducer.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
      listboxRef: handleListboxRef,
      multiple: true,
      onChange: (newOptions) => {
        const newValues = newOptions.map((o) => o.value);
        setValue(newValues);
        (onChange as (value: TValue[]) => void)?.(newValues);
      },
      options,
      optionStringifier,
      value: selectedOption as SelectOption<TValue>[],
    };
  } else {
    useListboxParameters = {
      id: listboxId,
      isOptionDisabled: (o) => o?.disabled ?? false,
      optionComparer: (o, v) => o?.value === v?.value,
      listboxRef: handleListboxRef,
      multiple: false,
      onChange: (option: SelectOption<TValue> | null) => {
        setValue(option?.value ?? null);
        (onChange as (value: TValue | null) => void)?.(option?.value ?? null);
      },
      options,
      optionStringifier,
      stateReducer: listboxReducer,
      value: selectedOption as SelectOption<TValue> | null,
    };
  }

  const {
    getRootProps: getListboxRootProps,
    getOptionProps: getListboxOptionProps,
    getOptionState,
    highlightedOption,
    selectedOption: listboxSelectedOption,
  } = useListbox(useListboxParameters);

  const getButtonProps = <TOther extends EventHandlers>(
    otherHandlers: TOther = {} as TOther,
  ): UseSelectButtonSlotProps<TOther> => {
    return {
      ...getButtonRootProps({
        ...otherHandlers,
        onClick: createHandleButtonClick(otherHandlers),
        onMouseDown: createHandleMouseDown(otherHandlers),
        onKeyDown: createHandleButtonKeyDown(otherHandlers),
      }),
      'aria-expanded': open,
      'aria-haspopup': 'listbox' as const,
    };
  };

  const getListboxProps = <TOther extends EventHandlers>(
    otherHandlers: TOther = {} as TOther,
  ): UseSelectListboxSlotProps<TOther> =>
    getListboxRootProps({
      ...otherHandlers,
      onBlur: createHandleListboxBlur(otherHandlers),
      onKeyUp: createHandleListboxKeyUp(otherHandlers),
    });

  const getOptionProps = <TOther extends EventHandlers>(
    option: SelectOption<TValue>,
    otherHandlers: TOther = {} as TOther,
  ): UseSelectOptionSlotProps<TOther> => {
    return getListboxOptionProps(option, {
      ...otherHandlers,
      onClick: createHandleListboxItemClick(otherHandlers),
    });
  };

  React.useDebugValue({
    selectedOption: listboxSelectedOption,
    highlightedOption,
    open,
  });

  return {
    buttonActive,
    buttonFocusVisible,
    disabled,
    getButtonProps,
    getListboxProps,
    getOptionProps,
    getOptionState,
    open,
    value,
  };
}

export default useSelect;
    };

  const createHandleBlur =
    (other: Record<string, React.EventHandler<any>>) => (event: React.FocusEvent<HTMLElement>) => {
      other.onBlur?.(event);

      if (event.defaultPrevented) {
        return;
      }

      if (listboxRef.current?.contains(document.activeElement)) {
        // focus is within the listbox
        return;
      }

      dispatch({
        type: ActionTypes.blur,
        event,
        props: propsWithDefaults,
      });
    };

  const getRootProps = <TOther extends EventHandlers = {}>(
    otherHandlers: TOther = {} as TOther,
  ): UseListboxRootSlotProps<TOther> => {
    return {
      ...otherHandlers,
      'aria-activedescendant':
        focusManagement === 'activeDescendant' && highlightedValue != null
          ? optionIdGenerator(highlightedValue, highlightedIndex)
          : undefined,
      id,
      onBlur: createHandleBlur(otherHandlers),
      onKeyDown: createHandleKeyDown(otherHandlers),
      role: 'listbox',
      tabIndex: focusManagement === 'DOM' ? -1 : 0,
      ref: handleRef,
    };
  };

  const getOptionState = (option: TOption): OptionState => {
    let selected: boolean;
    const index = options.findIndex((opt) => optionComparer(opt, option));
    if (multiple) {
      selected = ((selectedValue as TOption[]) ?? []).some(
        (value) => value != null && optionComparer(option, value),
      );
    } else {
      selected = optionComparer(option, selectedValue as TOption);
    }

    const disabled = isOptionDisabled(option, index);

    return {
      selected,
      disabled,
      highlighted: highlightedIndex === index,
    };
  };

  const getOptionTabIndex = (optionState: OptionState) => {
    if (focusManagement === 'activeDescendant') {
      return undefined;
    }

    if (!optionState.highlighted) {
      return -1;
    }

    if (optionState.disabled && !disabledItemsFocusable) {
      return -1;
    }

    return 0;
  };

  const getOptionProps = <TOther extends EventHandlers = {}>(
    option: TOption,
    otherHandlers: TOther = {} as TOther,
  ): UseListboxOptionSlotProps<TOther> => {
    const optionState = getOptionState(option);
    const index = options.findIndex((opt) => optionComparer(opt, option));

    return {
      ...otherHandlers,
      'aria-disabled': optionState.disabled || undefined,
      'aria-selected': optionState.selected,
      tabIndex: getOptionTabIndex(optionState),
      id: optionIdGenerator(option, index),
      onClick: createHandleOptionClick(option, otherHandlers),
      onMouseOver: createHandleOptionMouseOver(option, otherHandlers),
      role: 'option',
    };
  };

  React.useDebugValue({
    highlightedOption: options[highlightedIndex],
    selectedOption: selectedValue,
  });

  return {
    getRootProps,
    getOptionProps,
    getOptionState,
    highlightedOption: options[highlightedIndex] ?? null,
    selectedOption: selectedValue,
    setSelectedValue,
    setHighlightedValue,
  };
}
import * as React from 'react';
import {
  ListboxAction,
  ListboxReducer,
  ListboxState,
  UseListboxPropsWithDefaults,
} from './useListbox.types';
import areArraysEqual from '../utils/areArraysEqual';

/**
 * Gets the current state. If the selectedValue is controlled,
 * the `value` prop is the source of truth instead of the internal state.
 */
function getControlledState<TOption>(
  internalState: ListboxState<TOption>,
  props: UseListboxPropsWithDefaults<TOption>,
) {
  if (props.value !== undefined) {
    return { ...internalState, selectedValue: props.value };
  }

  return internalState;
}

function areOptionsEqual<TOption>(
  option1: TOption | null,
  option2: TOption | null,
  optionComparer: (optionA: TOption, optionB: TOption) => boolean,
) {
  if (option1 === option2) {
    return true;
  }

  if (option1 === null || option2 === null) {
    return false;
  }

  return optionComparer(option1, option2);
}

/**
 * Triggers change event handlers when reducer returns changed state.
 */
function useStateChangeDetection<TOption>(
  nextState: ListboxState<TOption>,
  internalPreviousState: ListboxState<TOption>,
  propsRef: React.RefObject<UseListboxPropsWithDefaults<TOption>>,
  hasDispatchedActionRef: React.MutableRefObject<boolean>,
) {
  React.useEffect(() => {

~~~

#### 5. bash

~~~
cd /testbed/packages/mui-base/src && cat SelectUnstyled/useSelect.types.ts; grep -n "onChange" -B4 -A3 */*.types.ts | grep -iE "select|listbox|menu"; cat MenuUnstyled/useMenu.ts; cat ListboxUnstyled/index.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
import React from 'react';
import { UseButtonRootSlotProps } from '../ButtonUnstyled';
import {
  OptionState,
  UseListboxOptionSlotProps,
  UseListboxRootSlotProps,
} from '../ListboxUnstyled';
import { EventHandlers } from '../utils/types';

export interface SelectOption<TValue> {
  value: TValue;
  label: React.ReactNode;
  disabled?: boolean;
}

export interface SelectOptionGroup<TValue> {
  options: SelectChild<TValue>[];
  label: React.ReactNode;
  disabled?: boolean;
}

export type SelectChild<TValue> = SelectOption<TValue> | SelectOptionGroup<TValue>;

export function isOptionGroup<TValue>(
  child: SelectChild<TValue>,
): child is SelectOptionGroup<TValue> {
  return !!(child as SelectOptionGroup<TValue>).options;
}

interface UseSelectCommonProps<TValue> {
  buttonRef?: React.Ref<Element>;
  disabled?: boolean;
  listboxId?: string;
  listboxRef?: React.Ref<Element>;
  onOpenChange?: (open: boolean) => void;
  open?: boolean;
  options: SelectOption<TValue>[];
  optionStringifier?: (option: SelectOption<TValue>) => string;
}

export interface UseSelectSingleParameters<TValue> extends UseSelectCommonProps<TValue> {
  defaultValue?: TValue | null;
  multiple?: false;
  onChange?: (value: TValue | null) => void;
  value?: TValue | null;
}

export interface UseSelectMultiParameters<TValue> extends UseSelectCommonProps<TValue> {
  defaultValue?: TValue[];
  multiple: true;
  onChange?: (value: TValue[]) => void;
  value?: TValue[];
}

export type UseSelectParameters<TValue> =
  | UseSelectSingleParameters<TValue>
  | UseSelectMultiParameters<TValue>;

interface UseSelectButtonSlotEventHandlers {
  onClick: React.MouseEventHandler;
  onKeyDown: React.KeyboardEventHandler;
  onMouseDown: React.MouseEventHandler<HTMLElement>;
}

export type UseSelectButtonSlotProps<TOther = {}> = UseButtonRootSlotProps<
  Omit<TOther, keyof UseSelectButtonSlotEventHandlers> & UseSelectButtonSlotEventHandlers
> & {
  'aria-expanded': React.AriaAttributes['aria-expanded'];
  'aria-haspopup': React.AriaAttributes['aria-haspopup'];
};

interface UseSelectListboxSlotEventHandlers {
  onBlur: React.FocusEventHandler;
  onKeyUp: React.KeyboardEventHandler;
}

export type UseSelectListboxSlotProps<TOther = {}> = UseListboxRootSlotProps<
  Omit<TOther, keyof UseSelectListboxSlotEventHandlers> & UseSelectListboxSlotEventHandlers
>;

interface UseSelectOptionSlotEventHandlers {
  onClick: React.MouseEventHandler;
}

export type UseSelectOptionSlotProps<TOther = {}> = UseListboxOptionSlotProps<
  Omit<TOther, keyof UseSelectOptionSlotEventHandlers> & UseSelectOptionSlotEventHandlers
>;

interface UseSelectCommonResult<TValue> {
  buttonActive: boolean;
  buttonFocusVisible: boolean;
  disabled: boolean;
  getButtonProps: <TOther extends EventHandlers = {}>(
    otherHandlers?: TOther,
  ) => UseSelectButtonSlotProps<TOther>;
  getListboxProps: <TOther extends EventHandlers = {}>(
    otherHandlers?: TOther,
  ) => UseSelectListboxSlotProps<TOther>;
  getOptionProps: <TOther extends EventHandlers = {}>(
    option: SelectOption<TValue>,
    otherHandlers?: TOther,
  ) => UseSelectOptionSlotProps<TOther>;
  getOptionState: (option: SelectOption<TValue>) => OptionState;
  open: boolean;
}

export interface UseSelectSingleResult<TValue> extends UseSelectCommonResult<TValue> {
  value: TValue | null;
}

export interface UseSelectMultiResult<TValue> extends UseSelectCommonResult<TValue> {
  value: TValue[];
}
ListboxUnstyled/useListbox.types.ts-177-  value?: TOption | null;
ListboxUnstyled/useListbox.types.ts-178-  /**
ListboxUnstyled/useListbox.types.ts-179-   * Callback fired when the value changes.
ListboxUnstyled/useListbox.types.ts-180-   */
ListboxUnstyled/useListbox.types.ts:181:  onChange?: (value: TOption) => void;
ListboxUnstyled/useListbox.types.ts-182-}
ListboxUnstyled/useListbox.types.ts-183-
ListboxUnstyled/useListbox.types.ts-184-interface UseMultiSelectListboxParameters<TOption> extends UseListboxCommonProps<TOption> {
ListboxUnstyled/useListbox.types.ts-197-  value?: TOption[];
ListboxUnstyled/useListbox.types.ts-198-  /**
ListboxUnstyled/useListbox.types.ts-199-   * Callback fired when the value changes.
ListboxUnstyled/useListbox.types.ts-200-   */
ListboxUnstyled/useListbox.types.ts:201:  onChange?: (value: TOption[]) => void;
ListboxUnstyled/useListbox.types.ts-202-}
ListboxUnstyled/useListbox.types.ts-203-
ListboxUnstyled/useListbox.types.ts-204-export type UseListboxParameters<TOption> =
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-58-  ) => React.InputHTMLAttributes<HTMLInputElement>['value'];
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-59-  /**
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-60-   * Callback fired when an option is selected.
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-61-   */
MultiSelectUnstyled/MultiSelectUnstyled.types.ts:62:  onChange?: (value: TValue[]) => void;
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-63-  /**
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-64-   * A function used to convert the option label to a string.
MultiSelectUnstyled/MultiSelectUnstyled.types.ts-65-   * It's useful when labels are elements and need to be converted to plain text
SelectUnstyled/SelectUnstyled.types.ts-96-  ) => React.InputHTMLAttributes<HTMLInputElement>['value'];
SelectUnstyled/SelectUnstyled.types.ts-97-  /**
SelectUnstyled/SelectUnstyled.types.ts-98-   * Callback fired when an option is selected.
SelectUnstyled/SelectUnstyled.types.ts-99-   */
SelectUnstyled/SelectUnstyled.types.ts:100:  onChange?: (value: TValue | null) => void;
SelectUnstyled/SelectUnstyled.types.ts-101-  /**
SelectUnstyled/SelectUnstyled.types.ts-102-   * A function used to convert the option label to a string.
SelectUnstyled/SelectUnstyled.types.ts-103-   * It's useful when labels are elements and need to be converted to plain text
SelectUnstyled/useSelect.types.ts-40-
SelectUnstyled/useSelect.types.ts-41-export interface UseSelectSingleParameters<TValue> extends UseSelectCommonProps<TValue> {
SelectUnstyled/useSelect.types.ts-42-  defaultValue?: TValue | null;
SelectUnstyled/useSelect.types.ts-43-  multiple?: false;
SelectUnstyled/useSelect.types.ts:44:  onChange?: (value: TValue | null) => void;
SelectUnstyled/useSelect.types.ts-45-  value?: TValue | null;
SelectUnstyled/useSelect.types.ts-46-}
SelectUnstyled/useSelect.types.ts-47-
SelectUnstyled/useSelect.types.ts-48-export interface UseSelectMultiParameters<TValue> extends UseSelectCommonProps<TValue> {
SelectUnstyled/useSelect.types.ts-49-  defaultValue?: TValue[];
SelectUnstyled/useSelect.types.ts-50-  multiple: true;
SelectUnstyled/useSelect.types.ts:51:  onChange?: (value: TValue[]) => void;
SelectUnstyled/useSelect.types.ts-52-  value?: TValue[];
SelectUnstyled/useSelect.types.ts-53-}
SelectUnstyled/useSelect.types.ts-54-
TablePaginationUnstyled/TablePaginationUnstyled.types.ts-192-  value: React.SelectHTMLAttributes<HTMLSelectElement>['value'];
TabsUnstyled/TabsUnstyled.types.ts-56-   * If `true` the selected tab changes on focus. Otherwise it only
import * as React from 'react';
import { unstable_useForkRef as useForkRef } from '@mui/utils';
import {
  defaultListboxReducer,
  ListboxAction,
  ListboxState,
  useListbox,
  ActionTypes,
} from '../ListboxUnstyled';
import {
  MenuItemMetadata,
  MenuItemState,
  UseMenuListboxSlotProps,
  UseMenuParameters,
} from './useMenu.types';
import { EventHandlers } from '../utils';

function stateReducer(
  state: ListboxState<string>,
  action: ListboxAction<string>,
): ListboxState<string> {
  if (
    action.type === ActionTypes.blur ||
    action.type === ActionTypes.optionHover ||
    action.type === ActionTypes.setValue
  ) {
    return state;
  }

  const newState = defaultListboxReducer(state, action);

  if (
    action.type !== ActionTypes.setHighlight &&
    newState.highlightedValue === null &&
    action.props.options.length > 0
  ) {
    return {
      ...newState,
      highlightedValue: action.props.options[0],
    };
  }

  return newState;
}

export default function useMenu(parameters: UseMenuParameters = {}) {
  const { listboxRef: listboxRefProp, open = false, onClose, listboxId } = parameters;

  const [menuItems, setMenuItems] = React.useState<Record<string, MenuItemMetadata>>({});

  const listboxRef = React.useRef<HTMLElement | null>(null);
  const handleRef = useForkRef(listboxRef, listboxRefProp);

  const registerItem = React.useCallback((id: string, metadata: MenuItemMetadata) => {
    setMenuItems((previousState) => {
      const newState = { ...previousState };
      newState[id] = metadata;
      return newState;
    });
  }, []);

  const unregisterItem = React.useCallback((id: string) => {
    setMenuItems((previousState) => {
      const newState = { ...previousState };
      delete newState[id];
      return newState;
    });
  }, []);

  const {
    getOptionState,
    getOptionProps,
    getRootProps,
    highlightedOption,
    setHighlightedValue: setListboxHighlight,
  } = useListbox({
    options: Object.keys(menuItems),
    optionStringifier: (id: string) => menuItems[id].label || menuItems[id].ref.current?.innerText,
    isOptionDisabled: (id) => menuItems?.[id]?.disabled || false,
    listboxRef: handleRef,
    focusManagement: 'DOM',
    id: listboxId,
    stateReducer,
    disabledItemsFocusable: true,
  });

  const highlightFirstItem = React.useCallback(() => {
    if (Object.keys(menuItems).length > 0) {
      setListboxHighlight(menuItems[Object.keys(menuItems)[0]].id);
    }
  }, [menuItems, setListboxHighlight]);

  const highlightLastItem = React.useCallback(() => {
    if (Object.keys(menuItems).length > 0) {
      setListboxHighlight(menuItems[Object.keys(menuItems)[Object.keys(menuItems).length - 1]].id);
    }
  }, [menuItems, setListboxHighlight]);

  React.useEffect(() => {
    if (!open) {
      highlightFirstItem();
    }
  }, [open, highlightFirstItem]);

  const createHandleKeyDown = (otherHandlers: EventHandlers) => (e: React.KeyboardEvent) => {
    otherHandlers.onKeyDown?.(e);
    if (e.defaultPrevented) {
      return;
    }

    if (e.key === 'Escape' && open) {
      onClose?.();
    }
  };

  const createHandleBlur = (otherHandlers: EventHandlers) => (e: React.FocusEvent) => {
    otherHandlers.onBlur?.(e);

    if (!listboxRef.current?.contains(e.relatedTarget)) {
      onClose?.();
    }
  };

  React.useEffect(() => {
    // set focus to the highlighted item (but prevent stealing focus from other elements on the page)
    if (listboxRef.current?.contains(document.activeElement) && highlightedOption !== null) {
      menuItems?.[highlightedOption]?.ref.current?.focus();
    }
  }, [highlightedOption, menuItems]);

  const getListboxProps = <TOther extends EventHandlers>(
    otherHandlers: TOther = {} as TOther,
  ): UseMenuListboxSlotProps => {
    const rootProps = getRootProps({
      ...otherHandlers,
      onBlur: createHandleBlur(otherHandlers),
      onKeyDown: createHandleKeyDown(otherHandlers),
    });
    return {
      ...otherHandlers,
      ...rootProps,
      role: 'menu',
    };
  };

  const getItemState = (id: string): MenuItemState => {
    const { disabled, highlighted } = getOptionState(id);
    return { disabled, highlighted };
  };

  React.useDebugValue({ menuItems, highlightedOption });

  return {
    registerItem,
    unregisterItem,
    menuItems,
    getListboxProps,
    getItemState,
    getItemProps: getOptionProps,
    highlightedOption,
    highlightFirstItem,
    highlightLastItem,
  };
}
export { default as useListbox } from './useListbox';
export { default as defaultListboxReducer } from './defaultListboxReducer';

export * from './useListbox.types';

~~~

#### 6. bash

~~~
cd /testbed/packages/mui-base/src && cat ListboxUnstyled/useControllableReducer.test.tsx; cat ListboxUnstyled/useListbox.test.tsx | head -330
~~~

**Result 6**

~~~
exit code 0, 0.2s
import { expect } from 'chai';
import * as React from 'react';
import { spy } from 'sinon';
import { createRenderer } from 'test/utils';
import useControllableReducer from './useControllableReducer';
import {
  ActionTypes,
  ListboxAction,
  ListboxState,
  UseListboxPropsWithDefaults,
} from './useListbox.types';

describe('useControllableReducer', () => {
  const { render } = createRenderer();

  describe('dispatch', () => {
    it('calls the provided internal reducer', () => {
      // eslint-disable-next-line @typescript-eslint/no-unused-vars
      const reducer = spy((state: ListboxState<string>, action: ListboxAction<string>) => {
        return state;
      });

      const actionToDispatch = { type: ActionTypes.setValue as const, value: 'b' };
      const TestComponent = () => {
        const props: UseListboxPropsWithDefaults<string> = {
          options: ['a', 'b', 'c'],
          defaultValue: 'a',
          isOptionDisabled: () => false,
          disableListWrap: false,
          disabledItemsFocusable: false,
          optionComparer: (a, b) => a === b,
          optionStringifier: (option) => option,
          multiple: false,
        };
        const [, dispatch] = useControllableReducer(reducer, undefined, props);
        React.useEffect(() => dispatch(actionToDispatch), [dispatch]);
        return null;
      };

      render(<TestComponent />);
      expect(reducer.getCalls()[0].args[1]).to.equal(actionToDispatch);
    });

    it('calls the provided external reducer', () => {
      // eslint-disable-next-line @typescript-eslint/no-unused-vars
      const internalReducer = spy((state: ListboxState<string>, action: ListboxAction<string>) => {
        return state;
      });

      // eslint-disable-next-line @typescript-eslint/no-unused-vars
      const externalReducer = spy((state: ListboxState<string>, action: ListboxAction<string>) => {
        return state;
      });

      const actionToDispatch = { type: ActionTypes.setValue as const, value: 'b' };
      const TestComponent = () => {
        const props: UseListboxPropsWithDefaults<string> = {
          options: ['a', 'b', 'c'],
          defaultValue: 'a',
          isOptionDisabled: () => false,
          disableListWrap: false,
          disabledItemsFocusable: false,
          optionComparer: (a, b) => a === b,
          optionStringifier: (option) => option,
          multiple: false,
        };
        const [, dispatch] = useControllableReducer(internalReducer, externalReducer, props);
        React.useEffect(() => dispatch(actionToDispatch), [dispatch]);
        return null;
      };

      render(<TestComponent />);
      expect(internalReducer.notCalled).to.equal(true);
      expect(externalReducer.getCalls()[0].args[1]).to.equal(actionToDispatch);
    });

    it('calls onChange when the reducer returns a modified selected value', () => {
      const reducer = spy((state: ListboxState<string>) => {
        return {
          ...state,
          selectedValue: 'b',
        };
      });

      const actionToDispatch = { type: ActionTypes.setValue as const, value: 'b' };
      const handleChange = spy();
      const handleHighlightChange = spy();

      const TestComponent = () => {
        const props: UseListboxPropsWithDefaults<string> = {
          options: ['a', 'b', 'c'],
          defaultValue: 'a',
          isOptionDisabled: () => false,
          disableListWrap: false,
          disabledItemsFocusable: false,
          optionComparer: (a, b) => a === b,
          optionStringifier: (option) => option,
          multiple: false,
          onChange: handleChange,
          onHighlightChange: handleHighlightChange,
        };
        const [, dispatch] = useControllableReducer(reducer, undefined, props);
        React.useEffect(() => dispatch(actionToDispatch), [dispatch]);
        return null;
      };

      render(<TestComponent />);
      expect(handleChange.getCalls()[0].args[0]).to.equal('b');
      expect(handleHighlightChange.notCalled).to.equal(true);
    });

    it('calls onHighlightChange when the reducer returns a modified highlighted value', () => {
      const reducer = spy((state: ListboxState<string>) => {
        return {
          ...state,
          highlightedValue: 'b',
        };
      });

      const actionToDispatch = { type: ActionTypes.setHighlight as const, highlight: 'b' };
      const handleChange = spy();
      const handleHighlightChange = spy();

      const TestComponent = () => {
        const props: UseListboxPropsWithDefaults<string> = {
          options: ['a', 'b', 'c'],
          defaultValue: 'a',
          isOptionDisabled: () => false,
          disableListWrap: false,
          disabledItemsFocusable: false,
          optionComparer: (a, b) => a === b,
          optionStringifier: (option) => option,
          multiple: false,
          onChange: handleChange,
          onHighlightChange: handleHighlightChange,
        };
        const [, dispatch] = useControllableReducer(reducer, undefined, props);
        React.useEffect(() => dispatch(actionToDispatch), [dispatch]);
        return null;
      };

      render(<TestComponent />);
      expect(handleHighlightChange.getCalls()[0].args[0]).to.equal('b');
      expect(handleChange.notCalled).to.equal(true);
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { SinonSpy, spy } from 'sinon';
import { useListbox } from '@mui/base/ListboxUnstyled';
import { createRenderer, createEvent, fireEvent } from 'test/utils';

describe('useListbox', () => {
  const { render } = createRenderer();
  describe('prop: id', () => {
    it('propagates it to the root element', () => {
      const Listbox = () => {
        const { getRootProps } = useListbox({ options: [], id: 'test-id' });
        return <ul {...getRootProps()} />;
      };
      const { getByRole } = render(<Listbox />);

      const listbox = getByRole('listbox');
      expect(listbox).to.have.attribute('id', 'test-id');
    });

    it('uses the provided id to create option ids', () => {
      const options = ['one', 'two'];
      const Listbox = () => {
        const { getRootProps, getOptionProps } = useListbox({ options, id: 'test-id' });
        return (
          <ul {...getRootProps()}>
            {options.map((o) => (
              <li key={o} {...getOptionProps(o)}>
                {o}
              </li>
            ))}
          </ul>
        );
      };
      const { getAllByRole } = render(<Listbox />);

      const optionElements = getAllByRole('option');
      optionElements.forEach((opt, index) =>
        expect(opt).to.have.attribute('id', `test-id-option-${index}`),
      );
    });

    it('generates a unique id if not provided explicitly', () => {
      const Listbox = () => {
        const { getRootProps } = useListbox({ options: [] });
        return <ul {...getRootProps()} />;
      };

      const { getAllByRole } = render(
        <React.Fragment>
          <Listbox />
          <Listbox />
        </React.Fragment>,
      );

      const listboxes = getAllByRole('listbox');
      expect(listboxes[0].id).not.to.equal(listboxes[1].id);
    });
  });

  describe('preventing default behavior on keyDown', () => {
    ['ArrowUp', 'ArrowDown', 'Home', 'End', 'PageUp', 'PageDown', 'Enter', ' '].forEach((key) =>
      it(`prevents default behavior when ${key} is pressed in activeDescendant focus management mode`, () => {
        const Listbox = () => {
          const { getRootProps } = useListbox({ options: [], focusManagement: 'activeDescendant' });
          return <div {...getRootProps()} />;
        };

        const { getByRole } = render(<Listbox />);
        const listbox = getByRole('listbox');
        listbox.focus();

        const event = createEvent.keyDown(listbox, {
          key,
        });

        event.preventDefault = spy();
        fireEvent(listbox, event);

        expect((event.preventDefault as SinonSpy).calledOnce).to.equal(true);
      }),
    );

    ['ArrowUp', 'ArrowDown', 'Home', 'End', 'PageUp', 'PageDown'].forEach((key) =>
      it(`prevents default behavior when ${key} is pressed in DOM focus management mode`, () => {
        const Listbox = () => {
          const { getRootProps } = useListbox({ options: [], focusManagement: 'DOM' });
          return <div {...getRootProps()} />;
        };

        const { getByRole } = render(<Listbox />);
        const listbox = getByRole('listbox');
        listbox.focus();

        const event = createEvent.keyDown(listbox, {
          key,
        });

        event.preventDefault = spy();
        fireEvent(listbox, event);

        expect((event.preventDefault as SinonSpy).calledOnce).to.equal(true);
      }),
    );

    ['Enter', ' '].forEach((key) =>
      it(`does not prevent default behavior when ${key} is pressed in DOM focus management mode`, () => {
        const Listbox = () => {
          const { getRootProps } = useListbox({ options: [], focusManagement: 'DOM' });
          return <div {...getRootProps()} />;
        };

        const { getByRole } = render(<Listbox />);
        const listbox = getByRole('listbox');
        listbox.focus();

        const event = createEvent.keyDown(listbox, {
          key,
        });

        event.preventDefault = spy();
        fireEvent(listbox, event);

        expect((event.preventDefault as SinonSpy).notCalled).to.equal(true);
      }),
    );
  });
});

~~~

#### 7. bash

~~~
cd /testbed/packages/mui-base && cat src/SelectUnstyled/SelectUnstyled.spec.tsx src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx; cat src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx; grep -n "describe(\|it(\|onChange" src/SelectUnstyled/SelectUnstyled.test.tsx test/integration/SelectUnstyled.test.tsx
~~~

**Result 7**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expectType } from '@mui/types';
import {
  SelectUnstyled,
  SelectUnstyledRootSlotProps,
  SelectUnstyledPopperSlotProps,
  PopperUnstyled,
} from '@mui/base';

const SelectUnstyledComponentsPropsOverridesTest = (
  <SelectUnstyled
    componentsProps={{
      root: {
        // @ts-expect-error - requires module augmentation
        size: 'red',
        className: 'test',
      },
      popper: {
        className: 'popper',
        disablePortal: true,
      },
      listbox: {
        className: 'listbox',
        onMouseOver: () => {},
      },
    }}
  />
);

function CustomRoot<TValue extends {}>(props: SelectUnstyledRootSlotProps<TValue>) {
  const { ownerState, ...other } = props;
  return <div {...other} />;
}

function CustomPopper<TValue extends {}>(props: SelectUnstyledPopperSlotProps<TValue>) {
  const { ownerState, ...other } = props;
  return <PopperUnstyled {...other} />;
}

const SelectUnstyledRootComponentOverridesTest = (
  <SelectUnstyled
    components={{
      Root: CustomRoot,
      Listbox: 'ul',
      Popper: PopperUnstyled,
    }}
  />
);

const SelectUnstyledPopperComponentOverridesTest = (
  <SelectUnstyled
    components={{
      Popper: CustomPopper,
    }}
  />
);

function InvalidPopper({ requiredProp }: { requiredProp: string }) {
  return <div />;
}

const SelectUnstyledComponentsOverridesUsingInvalidComponentTest = (
  <SelectUnstyled
    components={{
      // @ts-expect-error - provided a component that requires a prop SelectUnstyled does not provide
      Popper: InvalidPopper,
    }}
  />
);

const SelectUnstyledComponentsOverridesUsingHostComponentTest = (
  <SelectUnstyled
    components={{
      // @ts-expect-error - provided a host element instead of a component
      Popper: 'div',
    }}
  />
);

const PolymorphicComponentTest = () => {
  const CustomComponent: React.FC<{ stringProp: string; numberProp: number }> = () => <div />;

  return (
    <div>
      {/* @ts-expect-error */}
      <SelectUnstyled invalidProp={0} />

      <SelectUnstyled component="a" href="#" />

      <SelectUnstyled component={CustomComponent} stringProp="test" numberProp={0} />
      {/* @ts-expect-error */}
      <SelectUnstyled component={CustomComponent} />

      <SelectUnstyled
        component="button"
        onClick={(e: React.MouseEvent<HTMLButtonElement>) => e.currentTarget.checkValidity()}
      />

      <SelectUnstyled<string, 'button'>
        component="button"
        ref={(elem) => {
          expectType<HTMLButtonElement | null, typeof elem>(elem);
        }}
        onMouseDown={(e) => {
          expectType<React.MouseEvent<HTMLButtonElement, MouseEvent>, typeof e>(e);
          e.currentTarget.checkValidity();
        }}
      />
    </div>
  );
};
import * as React from 'react';
import { expectType } from '@mui/types';
import {
  MultiSelectUnstyled,
  MultiSelectUnstyledRootSlotProps,
  MultiSelectUnstyledPopperSlotProps,
  PopperUnstyled,
} from '@mui/base';

const MultiSelectUnstyledComponentsPropsOverridesTest = (
  <MultiSelectUnstyled
    componentsProps={{
      root: {
        // @ts-expect-error - requires module augmentation
        size: 'red',
        className: 'test',
      },
      popper: {
        className: 'popper',
        disablePortal: true,
      },
      listbox: {
        className: 'listbox',
        onMouseOver: () => {},
      },
    }}
  />
);

function CustomRoot<TValue extends {}>(props: MultiSelectUnstyledRootSlotProps<TValue>) {
  const { ownerState, ...other } = props;
  return <div {...other} />;
}

function CustomPopper<TValue extends {}>(props: MultiSelectUnstyledPopperSlotProps<TValue>) {
  const { ownerState, ...other } = props;
  return <PopperUnstyled {...other} />;
}

const MultiSelectUnstyledRootComponentOverridesTest = (
  <MultiSelectUnstyled
    components={{
      Root: CustomRoot,
      Listbox: 'ul',
      Popper: PopperUnstyled,
    }}
  />
);

const MultiSelectUnstyledPopperComponentOverridesTest = (
  <MultiSelectUnstyled
    components={{
      Popper: CustomPopper,
    }}
  />
);

function InvalidPopper({ requiredProp }: { requiredProp: string }) {
  return <div />;
}

const MultiSelectUnstyledComponentsOverridesUsingInvalidComponentTest = (
  <MultiSelectUnstyled
    components={{
      // @ts-expect-error - provided a component that requires a prop MultiSelectUnstyled does not provide
      Popper: InvalidPopper,
    }}
  />
);

const MultiSelectUnstyledComponentsOverridesUsingHostComponentTest = (
  <MultiSelectUnstyled
    components={{
      // @ts-expect-error - provided a host element instead of a component
      Popper: 'div',
    }}
  />
);

const PolymorphicComponentTest = () => {
  const CustomComponent: React.FC<{ stringProp: string; numberProp: number }> = () => <div />;

  return (
    <div>
      {/* @ts-expect-error */}
      <MultiSelectUnstyled invalidProp={0} />

      <MultiSelectUnstyled component="a" href="#" />

      <MultiSelectUnstyled component={CustomComponent} stringProp="test" numberProp={0} />
      {/* @ts-expect-error */}
      <MultiSelectUnstyled component={CustomComponent} />

      <MultiSelectUnstyled
        component="button"
        onClick={(e: React.MouseEvent<HTMLButtonElement>) => e.currentTarget.checkValidity()}
      />

      <MultiSelectUnstyled<string, 'button'>
        component="button"
        ref={(elem) => {
          expectType<HTMLButtonElement | null, typeof elem>(elem);
        }}
        onMouseDown={(e) => {
          expectType<React.MouseEvent<HTMLButtonElement, MouseEvent>, typeof e>(e);
          e.currentTarget.checkValidity();
        }}
      />
    </div>
  );
};
import * as React from 'react';
import { expect } from 'chai';
import sinon from 'sinon';
import MultiSelectUnstyled from '@mui/base/MultiSelectUnstyled';
import { SelectOption, selectUnstyledClasses } from '@mui/base/SelectUnstyled';
import OptionUnstyled from '@mui/base/OptionUnstyled';
import OptionGroupUnstyled from '@
...[3506 characters omitted]...
OptionUnstyled>
        </MultiSelectUnstyled>,
      );

      const button = getByRole('button');

      act(() => {
        button.click();
      });

      const listbox = getByRole('listbox');
      userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '2'
      userEvent.keyPress(listbox, { key: 'Escape' });

      expect(button).to.have.attribute('aria-expanded', 'false');
      expect(button).to.have.text('1');
      expect(queryByRole('listbox')).to.equal(null);
    });
  });

  describe('form submission', () => {
    it('includes the Select value in the submitted form data when the `name` attribute is provided', function test() {
      if (/jsdom/.test(window.navigator.userAgent)) {
        // FormData is not available in JSDOM
        this.skip();
      }

      const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
        event.preventDefault();
        const formData = new FormData(event.currentTarget);
        expect(formData.get('test-select')).to.equal('2,3');
      };

      const { getByText } = render(
        <form onSubmit={handleSubmit}>
          <MultiSelectUnstyled defaultValue={[2, 3]} name="test-select">
            <OptionUnstyled value={1}>1</OptionUnstyled>
            <OptionUnstyled value={2}>2</OptionUnstyled>
            <OptionUnstyled value={3}>3</OptionUnstyled>
          </MultiSelectUnstyled>
          <button type="submit">Submit</button>
        </form>,
      );

      const button = getByText('Submit');
      act(() => {
        button.click();
      });
    });

    it('transforms the selected value before posting using the getSerializedValue prop, if provided', function test() {
      if (/jsdom/.test(window.navigator.userAgent)) {
        // FormData is not available in JSDOM
        this.skip();
      }

      const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
        event.preventDefault();
        const formData = new FormData(event.currentTarget);
        expect(formData.get('test-select')).to.equal('2; 3');
      };

      const customFormValueProvider = (options: SelectOption<number>[]) =>
        options.map((o) => o.value).join('; ');

      const { getByText } = render(
        <form onSubmit={handleSubmit}>
          <MultiSelectUnstyled
            defaultValue={[2, 3]}
            name="test-select"
            getSerializedValue={customFormValueProvider}
          >
            <OptionUnstyled value={1}>1</OptionUnstyled>
            <OptionUnstyled value={2}>2</OptionUnstyled>
            <OptionUnstyled value={3}>3</OptionUnstyled>
          </MultiSelectUnstyled>
          <button type="submit">Submit</button>
        </form>,
      );

      const button = getByText('Submit');
      act(() => {
        button.click();
      });
    });

    it('formats the object values as JSON before posting', function test() {
      if (/jsdom/.test(window.navigator.userAgent)) {
        // FormData is not available in JSDOM
        this.skip();
      }

      const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
        event.preventDefault();
        const formData = new FormData(event.currentTarget);
        expect(formData.get('test-select')).to.equal('[{"firstName":"Olivia"}]');
      };

      const options = [
        { value: { firstName: 'Alice' }, label: 'Alice' },
        { value: { firstName: 'Olivia' }, label: 'Olivia' },
      ];

      const { getByText } = render(
        <form onSubmit={handleSubmit}>
          <MultiSelectUnstyled defaultValue={[options[1].value]} name="test-select">
            {options.map((o) => (
              <OptionUnstyled key={o.value.firstName} value={o.value}>
                {o.label}
              </OptionUnstyled>
            ))}
          </MultiSelectUnstyled>
          <button type="submit">Submit</button>
        </form>,
      );

      const button = getByText('Submit');
      act(() => {
        button.click();
      });
    });
  });

  it('does not call onChange if `value` is modified externally', () => {
    function TestComponent({ onChange }: { onChange: (value: number[]) => void }) {
      const [value, setValue] = React.useState([1]);
      const handleChange = (newValue: number[]) => {
        setValue(newValue);
        onChange(newValue);
      };

      return (
        <div>
          <button onClick={() => setValue([1, 2])}>Update value</button>
          <MultiSelectUnstyled value={value} onChange={handleChange}>
            <OptionUnstyled value={1}>1</OptionUnstyled>
            <OptionUnstyled value={2}>2</OptionUnstyled>
          </MultiSelectUnstyled>
        </div>
      );
    }

    const onChange = sinon.spy();
    const { getByText } = render(<TestComponent onChange={onChange} />);

    const button = getByText('Update value');
    act(() => button.click());
    expect(onChange.notCalled).to.equal(true);
  });

  it('sets a value correctly when interacted by a user and external code', () => {
    function TestComponent() {
      const [value, setValue] = React.useState<number[]>([]);

      return (
        <div>
          <button data-testid="update-externally" onClick={() => setValue([1])}>
            Update value
          </button>
          <MultiSelectUnstyled
            value={value}
            onChange={setValue}
            componentsProps={{
              root: {
                'data-testid': 'select',
              } as any,
            }}
          >
            <OptionUnstyled value={1}>1</OptionUnstyled>
            <OptionUnstyled value={2}>2</OptionUnstyled>
          </MultiSelectUnstyled>
        </div>
      );
    }

    const { getByTestId, getByText } = render(<TestComponent />);
    const updateButton = getByTestId('update-externally');
    const selectButton = getByTestId('select');

    act(() => updateButton.click());
    act(() => selectButton.click());

    const option2 = getByText('2');
    act(() => option2.click());

    expect(selectButton).to.have.text('1, 2');
  });

  it('closes the listbox without selecting an option when focus is lost', () => {
    const { getByRole, getByTestId } = render(
      <div>
        <MultiSelectUnstyled defaultValue={[1]}>
          <OptionUnstyled value={1}>1</OptionUnstyled>
          <OptionUnstyled value={2}>2</OptionUnstyled>
        </MultiSelectUnstyled>
        <p data-testid="focus-target" tabIndex={0}>
          focus target
        </p>
      </div>,
    );

    const button = getByRole('button');

    act(() => {
      button.click();
    });

    const listbox = getByRole('listbox');
    userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '2'

    const focusTarget = getByTestId('focus-target');
    act(() => {
      focusTarget.focus();
    });

    expect(button).to.have.attribute('aria-expanded', 'false');
    expect(button).to.have.text('1');
  });

  it('focuses the listbox after it is opened', () => {
    const { getByRole } = render(
      <MultiSelectUnstyled>
        <OptionUnstyled value={1}>1</OptionUnstyled>
      </MultiSelectUnstyled>,
    );

    const button = getByRole('button');
    act(() => {
      button.click();
    });

    expect(document.activeElement).to.equal(getByRole('listbox'));
  });
});
src/SelectUnstyled/SelectUnstyled.test.tsx:15:describe('SelectUnstyled', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:49:  describe('keyboard navigation', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:51:      it(`opens the dropdown when the "${key}" key is down on the button`, () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:66:    it(`opens the dropdown when the " " key is let go on the button`, () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:81:      it(`closes the dropdown when the "${key}" key is pressed`, () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:100:    describe('item selection', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:102:        it(`selects a highlighted item using the "${key}" key`, () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:126:    describe('text navigation', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:127:      it('navigate to matched key', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:154:      it('navigate to next element with same starting character on repeated keys', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:181:      it('navigate using the label prop', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:220:      it('skips the non-stringifiable options', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:250:      it('navigate to options with diacritic characters', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:277:      it('navigate to next options with beginning diacritic characters', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:311:    it('closes the listbox without selecting an option when "Escape" is pressed', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:334:  describe('form submission', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:335:    it('includes the Select value in the submitted form data when the `name` attribute is provided', function test() {
src/SelectUnstyled/SelectUnstyled.test.tsx:368:    it('transforms the selected value before posting using the getSerializedValue prop, if provided', function test() {
src/SelectUnstyled/SelectUnstyled.test.tsx:408:    it('formats the object values as JSON before posting', function test() {
src/SelectUnstyled/SelectUnstyled.test.tsx:450:  it('closes the listbox without selecting an option when focus is lost', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:481:  it('closes the listbox when already selected option is selected again with a click', () => {
src/SelectUnstyled/SelectUnstyled.test.tsx:504:  it('focuses the listbox after it is opened', () => {
test/integration/SelectUnstyled.test.tsx:7:describe('<SelectUnstyled> integration', () => {
test/integration/SelectUnstyled.test.tsx:10:  it('should scroll to highlighted option so it is visible', function test() {

~~~

#### 8. bash

~~~
cd /testbed && cat packages/mui-joy/src/Select/Select.tsx packages/mui-joy/src/Select/SelectProps.ts | grep -n "onChange\|useSelect" ; ls packages/mui-joy/src/Select; grep -rn "onChange" packages/mui-joy/src/Select docs/data/base/components/select docs/translations/api-docs/*select-unstyled* docs/pages/base/api/*select*; grep -rlE "<(Multi)?SelectUnstyled|<CustomSelect|useSelect\(|@mui/joy/Select|useListbox" docs packages --include=*.js --include=*.tsx --include=*.md --include=*.ts --exclude-dir=node_modules --exclude-dir=build; git log --oneline -8 -- packages/mui-base/src/SelectUnstyled packages/mui-base/src/ListboxUnstyled; grep -n '"test\|"typesc\|proptypes\|docs:api\|docs:ty' package.json packages/mui-base/package.json
~~~

**Result 8**

~~~
exit code 0, 1.1s
11:  useSelect,
272:    onChange,
376:  } = useSelect({
382:    onChange,
633:  onChange: PropTypes.func,
787:  onChange?: (value: TValue | null) => void;
Select.spec.tsx
Select.test.tsx
Select.tsx
SelectProps.ts
index.ts
selectClasses.ts
packages/mui-joy/src/Select/Select.tsx:272:    onChange,
packages/mui-joy/src/Select/Select.tsx:382:    onChange,
packages/mui-joy/src/Select/Select.tsx:633:  onChange: PropTypes.func,
packages/mui-joy/src/Select/SelectProps.ts:107:  onChange?: (value: TValue | null) => void;
packages/mui-joy/src/Select/Select.spec.tsx:8:  onChange={(val) => {
packages/mui-joy/src/Select/Select.spec.tsx:14:  onChange={(val) => {
packages/mui-joy/src/Select/Select.spec.tsx:21:  onChange={(val) => {
packages/mui-joy/src/Select/Select.spec.tsx:33:  onChange={(val) => {
packages/mui-joy/src/Select/Select.test.tsx:92:      <Select defaultListboxOpen onChange={handleChange} onClose={handleClose} value="second">
packages/mui-joy/src/Select/Select.test.tsx:114:  describe('prop: onChange', () => {
packages/mui-joy/src/Select/Select.test.tsx:116:      const onChangeHandler = spy();
packages/mui-joy/src/Select/Select.test.tsx:118:        <Select onChange={onChangeHandler} value="0">
packages/mui-joy/src/Select/Select.test.tsx:129:      expect(onChangeHandler.calledOnce).to.equal(true);
packages/mui-joy/src/Select/Select.test.tsx:130:      expect(onChangeHandler.args[0][0]).to.equal('1');
packages/mui-joy/src/Select/Select.test.tsx:134:      const onChangeHandler = spy();
packages/mui-joy/src/Select/Select.test.tsx:136:        <Select onChange={onChangeHandler} value="1">
packages/mui-joy/src/Select/Select.test.tsx:147:      expect(onChangeHandler.callCount).to.equal(0);
packages/mui-joy/src/Select/Select.test.tsx:438:        <Select defaultListboxOpen onChange={handleChange} value="second">
packages/mui-joy/src/Select/Select.test.tsx:458:      <Select defaultListboxOpen onChange={handleChange} value="second">
docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview:1:<CustomSelect value={character} onChange={setCharacter}>
docs/data/base/components/select/UnstyledSelectIntroduction.js:66:    onChange: PropTypes.func,
docs/data/base/components/select/UnstyledSelectControlled.tsx.preview:1:<CustomSelect value={value} onChange={setValue}>
docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx:202:        <CustomSelect value={character} onChange={setCharacter} name="character">
docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx:217:          onChange={setCharacter}
docs/data/base/components/select/UnstyledSelectControlled.tsx:157:      <CustomSelect value={value} onChange={setValue}>
docs/data/base/components/select/UnstyledSelectObjectValues.js:190:      <CustomSelect value={character} onChange={setCharacter}>
docs/data/base/components/select/UnstyledSelectObjectValues.tsx:184:      <CustomSelect value={character} onChange={setCharacter}>
docs/data/base/components/select/UnstyledSelectObjectValuesForm.js:207:        <CustomSelect value={character} onChange={setCharacter} name="character">
docs/data/base/components/select/UnstyledSelectObjectValuesForm.js:222:          onChange={setCharacter}
docs/data/base/components/select/UnstyledSelectControlled.js:168:      <CustomSelect value={value} onChange={setValue}>
docs/translations/api-docs/multi-select-unstyled/multi-select-unstyled.json:15:    "onChange": "Callback fired when an option is selected.",
docs/translations/api-docs/multi-select-unstyled/multi-select-unstyled-zh.json:15:    "onChange": "Callback fired when an option is selected.",
docs/translations/api-docs/multi-select-unstyled/multi-select-unstyled-pt.json:15:    "onChange": "Callback fired when an option is selected.",
docs/translations/api-docs/select-unstyled/select-unstyled.json:15:    "onChange": "Callback fired when an option is selected.",
docs/translations/api-docs/select-unstyled/select-unstyled-zh.json:15:    "onChange": "Callback fired when an option is selected.",
docs/translations/api-docs/select-unstyled/select-unstyled-pt.json:15:    "onChange": "Callback fired when an option is selected.",
docs/pages/base/api/multi-select-unstyled.json:26:    "onChange": { "type": { "name": "func" } },
docs/pages/base/api/select-unstyled.json:26:    "onChange": { "type": { "name": "func" } },
docs/src/modules/components/JoyUsageDemo.tsx
docs/data/base/components/select/UnstyledSelectGrouping.tsx
docs/data/base/components/select/select-zh.md
docs/data/base/components/select/UnstyledSelectIntroduction.js
docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx
docs/data/base/components/select/UnstyledSelectRichOptions.tsx
docs/data/base/components/select/UnstyledSelectGrouping.js
docs/data/base/components/select/UnstyledSelectControlled.tsx
docs/data/base/components/select/UnstyledSelectMultiple.js
docs/data/base/components/select/UnstyledSelectObjectValues.js
docs/data/base/components/select/UnstyledSelectMultiple.tsx
docs/data/base/components/select/UseSelect.tsx
docs/data/base/components/select/UnstyledSelectCustomRenderValue.js
docs/data/base/components/select/UnstyledSelectObjectValues.tsx
docs/data/base/components/select/UnstyledSelectRichOptions.js
docs/data/base/components/select/UnstyledSelectSimple.tsx
docs/data/base/components/select/select-pt.md
docs/data/base/components/select/UnstyledSelectObjectValuesForm.js
docs/data/base/components/select/UseSelect.js
docs/data/base/components/select/UnstyledSelectIntroduction.tsx
docs/data/base/components/select/UnstyledSelectControlled.js
docs/data/base/components/select/select.md
docs/data/base/components/select/UnstyledSelectSimple.js
docs/data/base/components/select/UnstyledSelectCustomRenderValue.tsx
docs/data/joy/components/select/SelectDecorators.js
docs/data/joy/components/select/SelectFieldDemo.js
docs/data/joy/components/select/select-zh.md
docs/data/joy/components/select/SelectCustomValueAppearance.js
docs/data/joy/components/select/SelectIndicator.js
docs/data/joy/components/select/SelectUsage.js
docs/data/joy/components/select/SelectBasic.js
docs/data/joy/components/select/SelectCustomOption.js
docs/data/joy/components/select/select-pt.md
docs/data/joy/components/select/SelectClearable.js
docs/data/joy/components/select/select.md
docs/data/joy/components/select/SelectGroupedOptions.js
docs/data/joy/customization/approaches/ButtonThemes.js
docs/data/joy/main-features/automatic-adjustment/ListThemes.js
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.types.ts
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.tsx
packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx
packages/mui-base/src/OptionUnstyled/OptionUnstyled.test.tsx
packages/mui-base/src/MenuUnstyled/useMenu.ts
packages/mui-base/src/ListboxUnstyled/useControllableReducer.test.tsx
packages/mui-base/src/ListboxUnstyled/index.ts
packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts
packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts
packages/mui-base/src/ListboxUnstyled/useListbox.ts
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts
packages/mui-base/src/SelectUnstyled/useSelect.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx
packages/mui-base/src/SelectUnstyled/SelectUnstyled.tsx
packages/mui-base/src/SelectUnstyled/SelectUnstyled.types.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyledContext.ts
packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx
packages/mui-base/test/typescript/moduleAugmentation/selectUnstyledComponentsProps.spec.tsx
packages/mui-base/test/integration/SelectUnstyled.test.tsx
packages/mui-joy/src/FormControl/FormControl.test.tsx
packages/mui-joy/src/List/List.test.js
packages/mui-joy/src/styles/extendTheme.spec.ts
packages/mui-joy/src/Select/Select.tsx
packages/mui-joy/src/Select/Select.spec.tsx
packages/mui-joy/src/Select/Select.test.tsx
packages/mui-codemod/src/v5.0.0/variant-prop.test/expected.js
packages/mui-codemod/src/v5.0.0/variant-prop.test/actual.js
6fd17fc75a [docs] Move 5 component names to Title Case (#34118)
67073cc35a [Select][base] Fix type issues that appeared with TS 4.8 (#34132)
a0c538543a [Button][base] Prevent too many ref updates (#33882)
524233ca54 [Select][base] Fix typo in listbox blur event handler (#34120)
2b968402e8 [SelectUnstyled] Add ability to post the select's value when submitting a form (#33697)
ad4cdac240 [Joy] Add `Select` component (#33630)
75b693b8b4 [Base] Ensure all components are OverridableComponent (#33506)
c87c068b82 [Base] Add missing type definitions in useControllableReducer (#33496)
package.json:6:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
package.json:16:    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
package.json:17:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts",
package.json:28:    "docs:typescript": "yarn docs:typescript:formatted --watch",
package.json:29:    "docs:typescript:check": "yarn workspace docs typescript",
package.json:30:    "docs:typescript:formatted": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/formattedTSDemos",
package.json:46:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:47:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:48:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:49:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:50:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
package.json:51:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
package.json:52:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
package.json:53:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
package.json:54:    "test:e2e:server": "serve test/e2e",
package.json:55:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:56:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:57:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:58:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
package.json:59:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
package.json:60:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
package.json:61:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
package.json:62:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
package.json:63:    "test:regressions:server": "serve test/regressions",
package.json:64:    "test:umd": "node packages/mui-material/test/umd/run.js",
package.json:65:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:66:    "test:argos": "node ./scripts/pushArgos.js",
package.json:67:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:68:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
package.json:193:    "typescript": "^4.8.3",
package.json:238:    "test"
packages/mui-base/package.json:39:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-base/**/*.test.{js,ts,tsx}'",
packages/mui-base/package.json:40:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
packages/mui-base/package.json:41:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"

~~~

#### 9. bash

~~~
cd /testbed && for f in $(grep -rlE "@mui/joy" docs packages test --include=*.js --include=*.tsx --include=*.ts --include=*.md --include=*.preview --exclude-dir=node_modules --exclude-dir=build --exclude-dir=.next| xargs grep -lE "<Select\b"); do echo "== $f"; grep -nE -A12 "<Select\b" $f | grep -nE "onChange|<Select\b" ; done; grep -n "onChange" -B12 -A8 docs/src/modules/components/JoyUsageDemo.tsx; grep -rn "onChange" docs/data/joy/components/select
~~~

#### 10. bash

~~~
cd /testbed && cat packages/mui-joy/src/Select/Select.spec.tsx; sed -n 60,150p packages/mui-joy/src/Select/Select.test.tsx; sed -n 425,480p packages/mui-joy/src/Select/Select.test.tsx; sed -n 95,112p packages/mui-joy/src/Select/SelectProps.ts; sed -n 775,795p packages/mui-joy/src/Select/Select.tsx
~~~

**Result 9**

~~~
exit code 0, 1.4s
== docs/src/modules/components/JoyUsageDemo.tsx
1:431:                  <Select
11:441-                    onChange={(val) =>
== docs/data/joy/components/select/SelectDecorators.js
1:9:    <Select
== docs/data/joy/components/select/SelectFieldDemo.js
1:18:      <Select defaultValue="dog" value={value} onChange={setValue}>
== docs/data/joy/components/select/select-zh.md
1:30:    <Select defaultValue="dog">
15:80:    <Select>...options</Select>
29:111:<Select
== docs/data/joy/components/select/SelectCustomValueAppearance.js
1:22:    <Select
== docs/data/joy/components/select/SelectIndicator.js
1:8:    <Select
== docs/data/joy/components/select/SelectUsage.js
1:48:        <Select
5:52-          onChange={setValue}
== docs/data/joy/components/select/SelectBasic.js
1:7:    <Select defaultValue="dog">
== docs/data/joy/components/select/SelectCustomOption.js
1:10:    <Select
== docs/data/joy/components/select/select-pt.md
1:30:    <Select defaultValue="dog">
15:80:    <Select>...options</Select>
29:111:<Select
== docs/data/joy/components/select/SelectClearable.js
1:11:    <Select
5:15-      onChange={setValue}
== docs/data/joy/components/select/select.md
1:34:    <Select defaultValue="dog">
15:78:    <Select>...options</Select>
29:114:<Select
43:140:<Select
== docs/data/joy/components/select/SelectGroupedOptions.js
1:26:    <Select
== docs/data/joy/customization/approaches/ButtonThemes.js
1:555:            <Select
9:563-              onChange={setDesign}
== docs/data/joy/main-features/automatic-adjustment/ListThemes.js
1:110:          <Select
9:118-            onChange={setPreset}
== packages/mui-joy/src/FormControl/FormControl.test.tsx
1:148:          <Select />
11:158:          <Select data-testid="select" />
21:168:          <Select data-testid="select" />
32:179:          <Select />
== packages/mui-joy/src/List/List.test.js
1:128:        <Select defaultListboxOpen>
10:137:        <Select size="sm" defaultListboxOpen>
19:146:        <Select size="sm" defaultListboxOpen>
== packages/mui-joy/src/Select/Select.spec.tsx
1:5:<Select defaultListboxOpen />;
2:6:<Select
4:8-  onChange={(val) => {
8:12:<Select
10:14-  onChange={(val) => {
15:19:<Select
17:21-  onChange={(val) => {
26:30:<Select<Value>
29:33-  onChange={(val) => {
33:37:<Select sx={{ bgcolor: (theme) => theme.vars.palette.background.body }} />;
34:38:<Select
48:58:<Select invalidProp={0} />;
50:60:<Select component="a" href="#" />;
== packages/mui-joy/src/Select/Select.test.tsx
1:12:describe('Joy <Select />', () => {
4:15:  describeConformance(<Select value="" />, () => ({
17:28:      <Select value={10}>
31:43:      <Select value="">
41:53:      <Select defaultListboxOpen value={10}>
51:63:      <Select
65:92:      <Select defaultListboxOpen onChange={handleChange} onClose={handleClose} value="second">
79:107:    const { getByRole } = render(<Select value="" autoFocus />);
86:114-  describe('prop: onChange', () => {
88:116-      const onChangeHandler = spy();
90:118:        <Select onChange={onChangeHandler} value="0">
101:129-      expect(onChangeHandler.calledOnce).to.equal(true);
102:130-      expect(onChangeHandler.args[0][0]).to.equal('1');
104:136:        <Select onChange={onChangeHandler} value="1">
115:147-      expect(onChangeHandler.callCount).to.equal(0);
118:153:      const { getByRole } = render(<Select defaultListboxOpen value="" />);
126:161:        <Select defaultListboxOpen value={20}>
140:176:        <Select defaultListboxOpen value="20">
154:193:        <Select defaultListboxOpen value={obj1}>
168:207:        <Select value={value}>
182:224:        <Select value={1}>
193:235:        <Select value={1} indicator={<span data-testid="foo" />}>
204:246:        <Select value={1} indicator={null}>
218:261:          <Select id="foo-bar" />
228:271:      const { getByRole } = render(<Select defaultListboxOpen value="" />);
234:277:      const { getByRole } = render(<Select value="" />);
242:285:    //   const { getByRole } = render(<Select disabled value="" />);
247:290:      const { getByRole } = render(<Select disabled={false} value="" />);
253:296:      const { getByRole } = render(<Select value="" />);
259:302:      const { getByRole } = render(<Select defaultListboxOpen value="" />);
265:308:      const { getByRole } = render(<Select defaultListboxOpen value="" />);
272:315:        <Select defaultListboxOpen value="">
285:328:        <Select defaultListboxOpen value="2">
297:340:          <Select
311:370:      const { getByRole } = render(<Select value="" />);
317:376:      const { getByRole } = render(<Select defaultListboxOpen value="" />);
325:384:          <Select value="" aria-describedby="select-helper-text" />
339:399:        <Select renderValue={renderValue} value={4}>
351:411:      const { getByRole } = render(<Select value="" />);
360:420:      <Select defaultListboxOpen value="30">
374:438:        <Select defaultListboxOpen onChange={handleChange} value="second">
388:458:      <Select defaultListboxOpen onChange={handleChange} value="second">
402:476:        <Select value="" />
== test/regressions/fixtures/SelectJoy/GroupedOptionSelect.js
1:26:      <Select
266-            }
267-            if (knob === 'switch') {
268-              return (
269-                <FormControl
270-                  key={propName}
271-                  size="sm"
272-                  orientation="horizontal"
273-                  sx={{ justifyContent: 'space-between' }}
274-                >
275-                  <FormLabel sx={{ textTransform: 'capitalize' }}>{propName}</FormLabel>
276-                  <Switch
277-                    checked={Boolean(resolvedValue)}
278:                    onChange={(event) =>
279-                      setProps((latestProps) => ({
280-                        ...latestProps,
281-                        [propName]: event.target.checked,
282-                      }))
283-                    }
284-                    endDecorator={resolvedValue ? 'True' : 'False'}
285-                    componentsProps={{
286-                      endDecorator: {
--
304-                </FormControl>
305-              );
306-            }
307-            if (knob === 'radio') {
308-              const labelId = `${componentName}-${propName}`;
309-              return (
310-                <FormControl key={propName} size="sm">
311-                  <FormLabel sx={{ textTransform: 'capitalize' }}>{propName}</FormLabel>
312-                  <RadioGroup
313-                    row
314-                    name={labelId}
315-                    value={resolvedValue}
316:                    onChange={(event) =>
317-                      setProps((latestProps) => ({
318-                        ...latestProps,
319-                        [propName]: event.target.value,
320-                      }))
321-                    }
322-                    sx={{ flexWrap: 'wrap', gap: 1 }}
323-                  >
324-                    {options.map((value) => {
--
346-                  </RadioGroup>
347-                </FormControl>
348-              );
349-            }
350-            if (knob === 'color') {
351-              return (
352-                <FormControl key={propName} sx={{ mb: 1 }} size="sm">
353-                  <FormLabel>Color</FormLabel>
354-                  <RadioGroup
355-                    row
356-                    name={`${componentName}-color`}
357-                    value={resolvedValue || ''}
358:                    onChange={(event) =>
359-                      setProps((latestProps) => ({
360-                        ...latestProps,
361-                        color: event.target.value,
362-                      }))
363-                    }
364-                    sx={{ flexWrap: 'wrap', gap: 1.5 }}
365-                  >
366-                    {['primary', 'neutral', 'danger', 'info', 'success', 'warning'].map((value) => {
--
429-                <FormControl key={propName} size="sm">
430-                  <FormLabel sx={{ textTransform: 'capitalize' }}>{propName}</FormLabel>
431-                  <Select
432-                    placeholder="Select a variant..."
433-                    componentsProps={{
434-                      listbox: {
435-                        sx: {
436-                          '--List-decorator-size': '24px',
437-                        },
438-                      },
439-                    }}
440-                    value={(resolvedValue || 'none') as string}
441:                    onChange={(val) =>
442-                      setProps((latestProps) => ({
443-                        ...latestProps,
444-                        [propName]: val,
445-                      }))
446-                    }
447-                  >
448-                    {options.map((value) => (
449-                      <Option
--
470-            }
471-            if (knob === 'input') {
472-              return (
473-                <TextField
474-                  key={propName}
475-                  label={propName}
476-                  size="sm"
477-                  value={
478-                    typeof props[propName] === 'string'
479-                      ? props[propName] || ''
480-                      : String(defaultValue) || ''
481-                  }
482:                  onChange={(event) =>
483-                    setProps((latestProps) => ({
484-                      ...latestProps,
485-                      [propName]: event.target.value,
486-                    }))
487-                  }
488-                  sx={{
489-                    textTransform: 'capitalize',
490-                    [`& .${inputClasses.root}`]: {
--
497-            if (knob === 'number') {
498-              return (
499-                <TextField
500-                  key={propName}
501-                  label={propName}
502-                  size="sm"
503-                  type="number"
504-                  value={
505-                    typeof props[propName] === 'number'
506-                      ? (props[propName] as number)
507-                      : (defaultValue as string)
508-                  }
509:                  onChange={(event) =>
510-                    setProps((latestProps) => ({
511-                      ...latestProps,
512-                      [propName]: Number.isNaN(event.target.valueAsNumber)
513-                        ? undefined
514-                        : event.target.valueAsNumber,
515-                    }))
516-                  }
517-                  sx={{
docs/data/joy/components/select/SelectFieldDemo.js:18:      <Select defaultValue="dog" value={value} onChange={setValue}>
docs/data/joy/components/select/SelectUsage.js:52:          onChange={setValue}
docs/data/joy/components/select/SelectClearable.js:15:      onChange={setValue}

~~~

**Result 10**

~~~
exit code 0, 0.3s
import * as React from 'react';
import { expectType } from '@mui/types';
import Select from '@mui/joy/Select';

<Select defaultListboxOpen />;
<Select
  value=""
  onChange={(val) => {
    expectType<string | null, typeof val>(val);
  }}
/>;
<Select
  value={2}
  onChange={(val) => {
    expectType<number | null, typeof val>(val);
  }}
/>;
// any object
<Select
  value={{ name: '' }}
  onChange={(val) => {
    expectType<{ name: string } | null, typeof val>(val);
  }}
/>;

interface Value {
  key: string;
  name: { id: string };
}
<Select<Value>
  // @ts-expect-error the provided value type does not match the Value
  value={{ name: '' }}
  onChange={(val) => {
    expectType<Value | null, typeof val>(val);
  }}
/>;
<Select sx={{ bgcolor: (theme) => theme.vars.palette.background.body }} />;
<Select
  componentsProps={{
    button: {
      'aria-labelledby': 'some-id',
      'aria-describedby': 'some-id',
      onClick: () => {},
      sx: {
        bgcolor: (theme) => theme.vars.palette.background.body,
      },
    },
    listbox: {
      component: 'div',
      sx: {
        '--List-padding': '8px',
      },
    },
  }}
/>;

// @ts-expect-error
<Select invalidProp={0} />;

<Select component="a" href="#" />;
  it('should pass "name" as part of the event.target for onBlur', () => {
    const handleBlur = stub().callsFake((event) => event.target.name);
    const { getByRole } = render(
      <Select
        name="blur-testing"
        componentsProps={{
          button: {
            onBlur: handleBlur,
          },
        }}
        value=""
      >
        <Option value="">none</Option>
      </Select>,
    );
    const button = getByRole('button');
    act(() => {
      button.focus();
    });

    act(() => {
      button.blur();
    });

    expect(handleBlur.callCount).to.equal(1);
    expect(handleBlur.firstCall.returnValue).to.equal('blur-testing');
  });

  it('should call onClose when the same option is selected', () => {
    const handleChange = spy();
    const handleClose = spy();
    render(
      <Select defaultListboxOpen onChange={handleChange} onClose={handleClose} value="second">
        <Option value="first" />
        <Option value="second" />
      </Select>,
    );

    act(() => {
      screen.getByRole('option', { selected: true }).click();
    });

    expect(handleChange.callCount).to.equal(0);
    expect(handleClose.callCount).to.equal(1);
  });

  it('should focus list if no selection', () => {
    const { getByRole } = render(<Select value="" autoFocus />);

    fireEvent.keyDown(getByRole('button'), { key: 'ArrowDown' });

    expect(getByRole('listbox')).toHaveFocus();
  });

  describe('prop: onChange', () => {
    it('should get selected value from the 1st argument', () => {
      const onChangeHandler = spy();
      const { getAllByRole, getByRole } = render(
        <Select onChange={onChangeHandler} value="0">
          <Option value="0" />
          <Option value="1" />
          <Option value="2" />
        </Select>,
      );
      fireEvent.click(getByRole('button'));
      act(() => {
        getAllByRole('option')[1].click();
      });

      expect(onChangeHandler.calledOnce).to.equal(true);
      expect(onChangeHandler.args[0][0]).to.equal('1');
    });

    it('should not be called if selected element has the current value (value did not change)', () => {
      const onChangeHandler = spy();
      const { getAllByRole, getByRole } = render(
        <Select onChange={onChangeHandler} value="1">
          <Option value="0" />
          <Option value="1" />
          <Option value="2" />
        </Select>,
      );
      fireEvent.click(getByRole('button'));
      act(() => {
        getAllByRole('option')[1].click();
      });

      expect(onChangeHandler.callCount).to.equal(0);
    });
  });

    );

    const options = getAllByRole('option');
    fireEvent.click(options[0]);

    expect(onClick.callCount).to.equal(1);
  });

  it('should not override the event.target on mouse events', () => {
    const handleChange = spy();
    const handleClick = spy();
    render(
      <div onClick={handleClick}>
        <Select defaultListboxOpen onChange={handleChange} value="second">
          <Option value="first" />
          <Option value="second" />
        </Select>
      </div>,
    );

    const options = screen.getAllByRole('option');
    act(() => {
      options[0].click();
    });

    expect(handleChange.callCount).to.equal(1);
    expect(handleClick.callCount).to.equal(1);
    expect(handleClick.firstCall.args[0]).to.have.property('target', options[0]);
  });

  it('should only select options', () => {
    const handleChange = spy();
    render(
      <Select defaultListboxOpen onChange={handleChange} value="second">
        <Option value="first" />
        <ListDivider />
        <Option value="second" />
      </Select>,
    );

    const divider = screen.getByRole('separator');
    act(() => {
      divider.click();
    });
    expect(handleChange.callCount).to.equal(0);
  });

  it('should not focus select when clicking an arbitrary element with id="undefined"', () => {
    const { getByRole, getByTestId } = render(
      <React.Fragment>
        <div id="undefined" data-testid="test-element" />
        <Select value="" />
      </React.Fragment>,
    );

    fireEvent.click(getByTestId('test-element'));
  variant?: OverridableStringUnion<VariantProp, SelectPropsVariantOverrides>;
}

export interface SelectOwnProps<TValue extends {}> extends SelectStaticProps {
  /**
   * The default selected value. Use when the component is not controlled.
   */
  defaultValue?: TValue | null;

  /**
   * Callback fired when an option is selected.
   */
  onChange?: (value: TValue | null) => void;
  /**
   * Function that customizes the rendering of the selected value.
   */
  renderValue?: (option: SelectOption<TValue> | null) => React.ReactNode;
  /**

~~~

#### 11. bash

~~~
cd /testbed && sed -n 1,125p packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx; sed -n 448,530p packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx; sed -n 1,110p packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx; grep -n "textNavigation" -A12 packages/mui-base/src/ListboxUnstyled/*.ts; sed -n 185,212p packages/mui-base/src/ListboxUnstyled/useListbox.ts
~~~

**Result 11**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import SelectUnstyled, { SelectOption, selectUnstyledClasses } from '@mui/base/SelectUnstyled';
import OptionUnstyled, { OptionUnstyledProps } from '@mui/base/OptionUnstyled';
import OptionGroupUnstyled from '@mui/base/OptionGroupUnstyled';
import {
  createMount,
  createRenderer,
  describeConformanceUnstyled,
  fireEvent,
  userEvent,
  act,
} from 'test/utils';

describe('SelectUnstyled', () => {
  const mount = createMount();
  const { render } = createRenderer();

  const componentToTest = (
    <SelectUnstyled defaultListboxOpen>
      <OptionGroupUnstyled label="Group">
        <OptionUnstyled value={1}>1</OptionUnstyled>
      </OptionGroupUnstyled>
    </SelectUnstyled>
  );

  describeConformanceUnstyled(componentToTest, () => ({
    inheritComponent: 'button',
    render,
    mount,
    refInstanceof: window.HTMLButtonElement,
    testComponentPropWith: 'span',
    muiName: 'MuiSelectUnstyled',
    slots: {
      root: {
        expectedClassName: selectUnstyledClasses.root,
      },
      listbox: {
        expectedClassName: selectUnstyledClasses.listbox,
        testWithElement: 'ul',
      },
      popper: {
        expectedClassName: selectUnstyledClasses.popper,
        testWithElement: null,
      },
    },
  }));

  describe('keyboard navigation', () => {
    ['Enter', 'ArrowDown', 'ArrowUp'].forEach((key) => {
      it(`opens the dropdown when the "${key}" key is down on the button`, () => {
        // can't use the default native `button` as it doesn't treat enter or space press as a click
        const { getByRole } = render(<SelectUnstyled components={{ Root: 'div' }} />);
        const button = getByRole('button');
        act(() => {
          button.focus();
        });
        fireEvent.keyDown(button, { key });

        expect(button).to.have.attribute('aria-expanded', 'true');
        expect(getByRole('listbox')).not.to.equal(null);
        expect(document.activeElement).to.equal(getByRole('listbox'));
      });
    });

    it(`opens the dropdown when the " " key is let go on the button`, () => {
      // can't use the default native `button` as it doesn't treat enter or space press as a click
      const { getByRole } = render(<SelectUnstyled components={{ Root: 'div' }} />);
      const button = getByRole('button');
      act(() => {
        button.focus();
      });
      fireEvent.keyUp(button, { key: ' ' });

      expect(button).to.have.attribute('aria-expanded', 'true');
      expect(getByRole('listbox')).not.to.equal(null);
      expect(document.activeElement).to.equal(getByRole('listbox'));
    });

    ['Enter', ' ', 'Escape'].forEach((key) => {
      it(`closes the dropdown when the "${key}" key is pressed`, () => {
        const { getByRole, queryByRole } = render(
          <SelectUnstyled>
            <OptionUnstyled value={1}>1</OptionUnstyled>
          </SelectUnstyled>,
        );
        const button = getByRole('button');
        act(() => {
          button.click();
        });

        const listbox = getByRole('listbox');
        userEvent.keyPress(listbox, { key });

        expect(button).to.have.attribute('aria-expanded', 'false');
        expect(queryByRole('listbox')).to.equal(null);
      });
    });

    describe('item selection', () => {
      ['Enter', ' '].forEach((key) =>
        it(`selects a highlighted item using the "${key}" key`, () => {
          const { getByRole } = render(
            <SelectUnstyled>
              <OptionUnstyled value={1}>1</OptionUnstyled>
              <OptionUnstyled value={2}>2</OptionUnstyled>
            </SelectUnstyled>,
          );

          const button = getByRole('button');
          act(() => {
            button.click();
          });

          const listbox = getByRole('listbox');

          userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '1'
          userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '2'
          userEvent.keyPress(listbox, { key });

          expect(button).to.have.text('2');
        }),
      );
    });

  });

  it('closes the listbox without selecting an option when focus is lost', () => {
    const { getByRole, getByTestId } = render(
      <div>
        <SelectUnstyled defaultValue={1}>
          <OptionUnstyled value={1}>1</OptionUnstyled>
          <OptionUnstyled value={2}>2</OptionUnstyled>
        </SelectUnstyled>
        <p data-testid="focus-target" tabIndex={0}>
          focus target
        </p>
      </div>,
    );

    const button = getByRole('button');

    act(() => {
      button.click();
    });

    const listbox = getByRole('listbox');
    userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '2'

    const focusTarget = getByTestId('focus-target');
    act(() => {
      focusTarget.focus();
    });

    expect(button).to.have.attribute('aria-expanded', 'false');
    expect(button).to.have.text('1');
  });

  it('closes the listbox when already selected option is selected again with a click', () => {
    const { getByRole, getByTestId } = render(
      <SelectUnstyled defaultValue={1}>
        <OptionUnstyled data-testid="selected-option" value={1}>
          1
        </OptionUnstyled>
        <OptionUnstyled value={2}>2</OptionUnstyled>
      </SelectUnstyled>,
    );

    const button = getByRole('button');

    act(() => {
      button.click();
    });

    const selectedOption = getByTestId('selected-option');
    fireEvent.click(selectedOption);

    expect(button).to.have.attribute('aria-expanded', 'false');
    expect(button).to.have.text('1');
  });

  it('focuses the listbox after it is opened', () => {
    const { getByRole } = render(
      <SelectUnstyled>
        <OptionUnstyled value={1}>1</OptionUnstyled>
      </SelectUnstyled>,
    );

    const button = getByRole('button');
    act(() => {
      button.click();
    });

    expect(document.activeElement).to.equal(getByRole('listbox'));
  });
});
import * as Rea
...[6384 characters omitted]...
ducer.test.ts-356-          disableListWrap: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-357-          disabledItemsFocusable: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-358-          isOptionDisabled: () => false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-359-          optionComparer: (o, v) => o === v,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-360-          multiple: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-361-          optionStringifier: (option) => option,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-362-        },
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-363-      };
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-364-
--
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts:376:        type: ActionTypes.textNavigation,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-377-        searchString: 't',
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-378-        props: {
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-379-          options: ['one', 'two', 'three', 'four', 'five'],
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-380-          disableListWrap: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-381-          disabledItemsFocusable: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-382-          isOptionDisabled: (_, i) => i === 1,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-383-          optionComparer: (o, v) => o === v,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-384-          multiple: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-385-          optionStringifier: (option) => option,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-386-        },
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-387-      };
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-388-
--
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts:400:        type: ActionTypes.textNavigation,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-401-        searchString: 't',
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-402-        props: {
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-403-          options: ['one', 'two', 'three', 'four', 'five'],
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-404-          disableListWrap: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-405-          disabledItemsFocusable: true,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-406-          isOptionDisabled: (_, i) => i === 1,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-407-          optionComparer: (o, v) => o === v,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-408-          multiple: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-409-          optionStringifier: (option) => option,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-410-        },
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-411-      };
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-412-
--
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts:424:        type: ActionTypes.textNavigation,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-425-        searchString: 'one',
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-426-        props: {
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-427-          options: ['one', 'two', 'three', 'four', 'five'],
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-428-          disableListWrap: true,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-429-          disabledItemsFocusable: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-430-          isOptionDisabled: (_, i) => i === 1,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-431-          optionComparer: (o, v) => o === v,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-432-          multiple: false,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-433-          optionStringifier: (option) => option,
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-434-        },
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-435-      };
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.test.ts-436-
--
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts:362:    case ActionTypes.textNavigation:
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-363-      return handleTextNavigation(state, action.searchString, action.props);
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-364-    case ActionTypes.optionsChange:
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-365-      return handleOptionsChange(action.options, action.previousOptions, state, action.props);
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-366-    default:
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-367-      return state;
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-368-  }
packages/mui-base/src/ListboxUnstyled/defaultListboxReducer.ts-369-}
--
packages/mui-base/src/ListboxUnstyled/useListbox.ts:205:          type: ActionTypes.textNavigation,
packages/mui-base/src/ListboxUnstyled/useListbox.ts-206-          searchString: textCriteria.searchString,
packages/mui-base/src/ListboxUnstyled/useListbox.ts-207-          props: propsWithDefaults,
packages/mui-base/src/ListboxUnstyled/useListbox.ts-208-        });
packages/mui-base/src/ListboxUnstyled/useListbox.ts-209-      }
packages/mui-base/src/ListboxUnstyled/useListbox.ts-210-    };
packages/mui-base/src/ListboxUnstyled/useListbox.ts-211-
packages/mui-base/src/ListboxUnstyled/useListbox.ts-212-  const createHandleBlur =
packages/mui-base/src/ListboxUnstyled/useListbox.ts-213-    (other: Record<string, React.EventHandler<any>>) => (event: React.FocusEvent<HTMLElement>) => {
packages/mui-base/src/ListboxUnstyled/useListbox.ts-214-      other.onBlur?.(event);
packages/mui-base/src/ListboxUnstyled/useListbox.ts-215-
packages/mui-base/src/ListboxUnstyled/useListbox.ts-216-      if (event.defaultPrevented) {
packages/mui-base/src/ListboxUnstyled/useListbox.ts-217-        return;
--
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts:28:  textNavigation = 'textNagivation',
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-29-}
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-30-
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-31-// split declaration and export due to https://github.com/codesandbox/codesandbox-client/issues/6435
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-32-export { ActionTypes };
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-33-
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-34-interface OptionClickAction<TOption> {
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-35-  type: ActionTypes.optionClick;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-36-  option: TOption;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-37-  event: React.MouseEvent;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-38-  props: UseListboxPropsWithDefaults<TOption>;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-39-}
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-40-
--
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts:77:  type: ActionTypes.textNavigation;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-78-  searchString: string;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-79-  props: UseListboxPropsWithDefaults<TOption>;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-80-}
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-81-
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-82-interface OptionsChangeAction<TOption> {
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-83-  type: ActionTypes.optionsChange;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-84-  options: TOption[];
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-85-  previousOptions: TOption[];
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-86-  props: UseListboxPropsWithDefaults<TOption>;
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-87-}
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-88-
packages/mui-base/src/ListboxUnstyled/useListbox.types.ts-89-export type ListboxAction<TOption> =
        const textCriteria = textCriteriaRef.current;
        const lowerKey = event.key.toLowerCase();
        const currentTime = performance.now();
        if (
          textCriteria.searchString.length > 0 &&
          textCriteria.lastTime &&
          currentTime - textCriteria.lastTime > TEXT_NAVIGATION_RESET_TIMEOUT
        ) {
          textCriteria.searchString = lowerKey;
        } else if (
          textCriteria.searchString.length !== 1 ||
          lowerKey !== textCriteria.searchString
        ) {
          // If there is just one character in the buffer and the key is the same, do not append
          textCriteria.searchString += lowerKey;
        }

        textCriteria.lastTime = currentTime;

        dispatch({
          type: ActionTypes.textNavigation,
          searchString: textCriteria.searchString,
          props: propsWithDefaults,
        });
      }
    };

  const createHandleBlur =

~~~

#### 12. bash

~~~
cd /testbed && sed -n 145,175p docs/data/base/components/select/UnstyledSelectControlled.tsx; sed -n 175,195p docs/data/base/components/select/UnstyledSelectObjectValues.tsx; sed -n 175,235p docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx; grep -n "Select" packages/mui-base/src/index.d.ts; grep -n "Listbox" packages/mui-base/src/index.*; cat .mocharc.js; grep -n -i "onchange\|event" docs/data/base/components/select/select.md docs/data/joy/components/select/select.md; git log --oneline -5 -S"onChangeHandler" -- packages/mui-joy/src/Select; tail -n +150 docs/data/base/components/select/UseSelect.tsx | head -60
~~~

**Result 12**

~~~
exit code 0, 0.5s
    Listbox: StyledListbox,
    Popper: StyledPopper,
    ...props.components,
  };

  return <SelectUnstyled {...props} components={components} />;
}

export default function UnstyledSelectsMultiple() {
  const [value, setValue] = React.useState<number | null>(10);
  return (
    <div>
      <CustomSelect value={value} onChange={setValue}>
        <StyledOption value={10}>Ten</StyledOption>
        <StyledOption value={20}>Twenty</StyledOption>
        <StyledOption value={30}>Thirty</StyledOption>
      </CustomSelect>

      <Paragraph>Selected value: {value}</Paragraph>
    </div>
  );
}
  { name: 'Merry', race: 'Hobbit' },
  { name: 'Gandalf', race: 'Maia' },
  { name: 'Gimli', race: 'Dwarf' },
];

export default function UnstyledSelectObjectValues() {
  const [character, setCharacter] = React.useState<Character | null>(characters[0]);
  return (
    <div>
      <CustomSelect value={character} onChange={setCharacter}>
        {characters.map((c) => (
          <StyledOption key={c.name} value={c}>
            {c.name}
          </StyledOption>
        ))}
      </CustomSelect>

      <Paragraph>Selected character:</Paragraph>
      <Pre>{JSON.stringify(character, null, 2)}</Pre>
    </div>
  );
  { name: 'Sam', race: 'Hobbit' },
  { name: 'Merry', race: 'Hobbit' },
  { name: 'Gandalf', race: 'Maia' },
  { name: 'Gimli', race: 'Dwarf' },
];

export default function UnstyledSelectObjectValues() {
  const [character, setCharacter] = React.useState<Character | null>(characters[0]);

  const getSerializedValue = (option: SelectOption<Character> | null) => {
    if (option?.value == null) {
      return '';
    }

    return `${option.value.race}.${option.value.name}`;
  };

  const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    alert(`character=${formData.get('character')}`);
  };

  return (
    <div>
      <Header>Default behavior</Header>
      <form onSubmit={handleSubmit}>
        <CustomSelect value={character} onChange={setCharacter} name="character">
          {characters.map((c) => (
            <StyledOption key={c.name} value={c}>
              {c.name}
            </StyledOption>
          ))}
        </CustomSelect>

        <Button type="submit">Submit</Button>
      </form>

      <Header>Custom getSerializedValue</Header>
      <form onSubmit={handleSubmit}>
        <CustomSelect
          value={character}
          onChange={setCharacter}
          getSerializedValue={getSerializedValue}
          name="character"
        >
          {characters.map((c) => (
            <StyledOption key={c.name} value={c}>
              {c.name}
            </StyledOption>
          ))}
        </CustomSelect>

        <Button type="submit">Submit</Button>
      </form>
    </div>
  );
}
40:export { default as MultiSelectUnstyled } from './MultiSelectUnstyled';
41:export * from './MultiSelectUnstyled';
57:export { default as SelectUnstyled } from './SelectUnstyled';
58:export * from './SelectUnstyled';
packages/mui-base/src/index.d.ts:29:export * from './ListboxUnstyled';
packages/mui-base/src/index.js:26:export * from './ListboxUnstyled';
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
ad4cdac240 [Joy] Add `Select` component (#33630)
    value: '#4CAF50',
  },
  {
    label: 'Blue',
    value: '#2196F3',
  },
];

export default function UseSelect() {
  return <CustomSelect placeholder="Select a color…" options={options} />;
}

~~~

**Assistant**

~~~
Nothing selects outside this one change path: `useControllableReducer` → `useListbox` → `useSelect` → both unstyled selects and Joy's `Select`. I'm writing the tests first.
~~~

#### 13. bash

~~~
cd /testbed && ls packages/mui-base/src/SelectUnstyled packages/mui-joy/src/Select; tail -5 packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx; grep -n "spec" packages/mui-base/tsconfig*.json packages/mui-joy/tsconfig*.json docs/tsconfig.json; grep -n '"typescript"' packages/mui-joy/package.json docs/package.json; for f in docs/data/joy/components/select/Select{FieldDemo,Usage,Clearable}.js; do echo "== $f"; sed -n 1,62p $f; done; sed -n 548,570p docs/data/joy/customization/approaches/ButtonThemes.js; sed -n 105,124p docs/data/joy/main-features/automatic-adjustment/ListThemes.js; sed -n 105,175p docs/data/joy/components/select/select.md; grep -n "setDesign\|setPreset" docs/data/joy/customization/approaches/ButtonThemes.js docs/data/joy/main-features/automatic-adjustment/ListThemes.js; ls docs/data/joy/components/select | grep preview; grep -n "onChange" -B3 -A3 docs/data/base/components/select/*.preview
~~~

**Result 13**

~~~
exit code 0, 0.4s
packages/mui-base/src/SelectUnstyled:
SelectUnstyled.spec.tsx
SelectUnstyled.test.tsx
SelectUnstyled.tsx
SelectUnstyled.types.ts
SelectUnstyledContext.ts
defaultOptionStringifier.ts
index.ts
selectUnstyledClasses.ts
useSelect.ts
useSelect.types.ts
utils.tsx

packages/mui-joy/src/Select:
Select.spec.tsx
Select.test.tsx
Select.tsx
SelectProps.ts
index.ts
selectClasses.ts
        expect((event.preventDefault as SinonSpy).notCalled).to.equal(true);
      }),
    );
  });
});
packages/mui-base/tsconfig.build.json:14:  "exclude": ["src/**/*.spec.ts*", "src/**/*.test.ts*"]
packages/mui-joy/tsconfig.build.json:14:  "exclude": ["src/**/*.spec.ts*", "src/**/*.test.ts*"],
packages/mui-joy/package.json:37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
docs/package.json:16:    "typescript": "tsc -p tsconfig.json && tsc -p scripts/tsconfig.json",
== docs/data/joy/components/select/SelectFieldDemo.js
import * as React from 'react';
import FormControl from '@mui/joy/FormControl';
import FormLabel from '@mui/joy/FormLabel';
import FormHelperText from '@mui/joy/FormHelperText';
import Select from '@mui/joy/Select';
import Option from '@mui/joy/Option';

export default function SelectFieldDemo() {
  const [value, setValue] = React.useState('dog');
  return (
    <FormControl sx={{ width: 240 }}>
      <FormLabel
        // screen readers will announce "Favorite pet, dog selected" when the select is focused.
        aria-label={`Favorite pet, ${value} selected.`}
      >
        Favorite pet
      </FormLabel>
      <Select defaultValue="dog" value={value} onChange={setValue}>
        <Option value="dog">Dog</Option>
        <Option value="cat">Cat</Option>
        <Option value="fish">Fish</Option>
        <Option value="bird">Bird</Option>
      </Select>
      <FormHelperText>This is a helper text.</FormHelperText>
    </FormControl>
  );
}
== docs/data/joy/components/select/SelectUsage.js
import * as React from 'react';
import Select from '@mui/joy/Select';
import Option from '@mui/joy/Option';
import IconButton from '@mui/joy/IconButton';
import JoyUsageDemo from 'docs/src/modules/components/JoyUsageDemo';
import CloseRounded from '@mui/icons-material/CloseRounded';

export default function SelectUsage() {
  const [value, setValue] = React.useState(null);
  const action = React.useRef(null);
  return (
    <JoyUsageDemo
      componentName="Select"
      data={[
        {
          propName: 'variant',
          knob: 'select',
          defaultValue: 'outlined',
          options: ['plain', 'outlined', 'soft', 'solid'],
        },
        {
          propName: 'color',
          knob: 'color',
          defaultValue: 'neutral',
        },
        {
          propName: 'size',
          knob: 'radio',
          options: ['sm', 'md', 'lg'],
          defaultValue: 'md',
        },
        {
          propName: 'placeholder',
          knob: 'input',
          defaultValue: 'Choose one...',
          codeBlockDisplay: true,
        },
        {
          propName: 'disabled',
          knob: 'switch',
        },
        {
          propName: 'children',
          defaultValue: `<Option>...</Option>`,
        },
      ]}
      renderDemo={(props) => (
        <Select
          {...props}
          action={action}
          value={value}
          onChange={setValue}
          {...(value && {
            endDecorator: (
              <IconButton
                size="sm"
                variant={props.variant}
                color="neutral"
                disabled={props.disabled}
                onMouseDown={(event) => {
                  event.stopPropagation();
                }}
== docs/data/joy/components/select/SelectClearable.js
import * as React from 'react';
import Select from '@mui/joy/Select';
import Option from '@mui/joy/Option';
import IconButton from '@mui/joy/IconButton';
import CloseRounded from '@mui/icons-material/CloseRounded';

export default function SelectBasic() {
  const [value, setValue] = React.useState('dog');
  const action = React.useRef(null);
  return (
    <Select
      action={action}
      value={value}
      placeholder="Favorite pet…"
      onChange={setValue}
      {...(value && {
        // display the button and remove select indicator
        // when user has selected a value
        endDecorator: (
          <IconButton
            size="sm"
            variant="plain"
            color="neutral"
            onMouseDown={(event) => {
              // don't open the popup when clicking on this button
              event.stopPropagation();
            }}
            onClick={() => {
              setValue(null);
              action.current?.focusVisible();
            }}
          >
            <CloseRounded />
          </IconButton>
        ),
        indicator: null,
      })}
      sx={{ minWidth: 160 }}
    >
      <Option value="dog">Dog</Option>
      <Option value="cat">Cat</Option>
      <Option value="fish">Fish</Option>
      <Option value="bird">Bird</Option>
    </Select>
  );
}
              alignItems: 'center',
              justifyContent: 'center',
              borderTop: '1px solid',
              borderColor: 'neutral.200',
            }}
          >
            <FormLabel htmlFor="button-theme">Change the theme:</FormLabel>
            <Select
              componentsProps={{
                button: {
                  id: 'button-theme',
                },
              }}
              size="sm"
              value={design}
              onChange={setDesign}
              sx={{ minWidth: 160 }}
            >
              <Option value="github">GitHub</Option>
              <Option value="fluent">Fluent</Option>
              <Option value="chakra">Chakra</Option>
              <Option value="mantine">Mantine</Option>
            </Select>
            alignItems: 'center',
            justifyContent: 'center',
          }}
        >
          <FormLabel htmlFor="list-theme">Change the preset:</FormLabel>
          <Select
            size="sm"
            componentsProps={{
              button: {
                id: 'list-theme',
              },
            }}
            value={preset}
            onChange={setPreset}
            sx={{ minWidth: 160 }}
          >
            <Option value="">Default</Option>
            <Option value="dense">Dense</Option>
            <Option value="cozy">Cozy</Option>
          </Select>
To create a [listbox with grouped options](https://www.w3.org/WAI/ARIA/apg/example-index/listbox/listbox-grouped.html), wrap the `Option` with `List` component and provide an associated label using `ListItem`.
That way, you'll have a consistent height and will be able to leverage nested CSS variables.

{{"demo": "SelectGroupedOptions.js"}}

:::info
💡 **Keep in mind:** If you'd like to set a `max-height` for a long list of options, make sure to specify it to the `listbox` slot so that keyboard-based navigation works as expected.

```jsx
<Select
  componentsProps={{
    listbox: {
      sx: {
        maxHeight: 300,
        overflow: 'auto', // required for scrolling
      }
    }
  }}
>
```

:::

## Accessibility

In order for the select to be accessible, **it should be linked to a label**.

The `FormControl` automatically generates a unique id that links the select with the `FormLabel` component:

{{"demo": "SelectFieldDemo.js"}}

Alternatively, you can do it manually by targeting the button slot:

```jsx
<label htmlFor="unique-id">Label</label>
<Select
  componentsProps={{
    button: {
      id: 'unique-id',
    }
  }}
>
  <Option value="option1">Option I</Option>
  <Option value="option2">Option II</Option>
</Select>
```

## Common examples

### Clear action

Use the `IconButton` component as a decorator to the `Select` to add a clear action.

The `Select` will set the focus-visible state back to the select button after the select value is cleared, ensuring a great keyboard-navigation experience.

{{"demo": "SelectClearable.js"}}

### Selected value appearance

The select will display the value of the `label` prop when the option is selected.

The value can be `string`, `number`, or any valid React element.

{{"demo": "SelectCustomValueAppearance.js"}}

## Debugging

To keep the listbox open for inspecting elements, enable the `Emulate a focused page` option from the [Chrome DevTool Rendering](https://developer.chrome.com/docs/devtools/rendering/apply-effects/#emulate-a-focused-page) tab.
You can also access this option by using [command menu and search for it](https://developer.chrome.com/docs/devtools/command-menu/).
docs/data/joy/customization/approaches/ButtonThemes.js:476:  const [design, setDesign] = React.useState('github');
docs/data/joy/customization/approaches/ButtonThemes.js:563:              onChange={setDesign}
docs/data/joy/main-features/automatic-adjustment/ListThemes.js:16:  const [preset, setPreset] = React.useState('');
docs/data/joy/main-features/automatic-adjustment/ListThemes.js:118:            onChange={setPreset}
docs/data/base/components/select/UnstyledSelectControlled.tsx.preview:1:<CustomSelect value={value} onChange={setValue}>
docs/data/base/components/select/UnstyledSelectControlled.tsx.preview-2-  <StyledOption value={10}>Ten</StyledOption>
docs/data/base/components/select/UnstyledSelectControlled.tsx.preview-3-  <StyledOption value={20}>Twenty</StyledOption>
docs/data/base/components/select/UnstyledSelectControlled.tsx.preview-4-  <StyledOption value={30}>Thirty</StyledOption>
--
docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview:1:<CustomSelect value={character} onChange={setCharacter}>
docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview-2-  {characters.map((c) => (
docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview-3-    <StyledOption key={c.name} value={c}>
docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview-4-      {c.name}

~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.test.tsx",
 "old": "      expect(handleChange.getCalls()[0].args[0]).to.equal('b');\n      expect(handleHighlightChange.notCalled).to.equal(true);\n    });\n",
 "new": "      expect(handleChange.getCalls()[0].args).to.deep.equal([null, 'b']);\n      expect(handleHighlightChange.notCalled).to.equal(true);\n    });\n"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx",
 "old": "  describe('preventing default behavior on keyDown', () => {",
 "new": "  describe('prop: onChange', () => {\n    const options = ['one', 'two'];\n\n    [false, true].forEach((multiple) => {\n      const expectedValue = multiple ? ['two'] : 'two';\n\n      const Listbox = ({ onChange }: { onChange: (...args: any[]) => void }) => {\n        const { getRootProps, getOptionProps, setSelectedValue } = useListbox<string>({\n          options,\n          multiple: multiple as any,\n          onChange,\n        });\n        return (\n          <React.Fragment>\n            <button onClick={() => setSelectedValue(expectedValue)}>Set</button>\n            <ul {...getRootProps()}>\n              {options.map((o) => (\n                <li key={o} {...getOptionProps(o)}>\n                  {o}\n                </li>\n              ))}\n            </ul>\n          </React.Fragment>\n        );\n      };\n\n      describe(`multiple: ${multiple}`, () => {\n        it('is called with the click event and the value', () => {\n          const handleChange = spy();\n          const { getAllByRole } = render(<Listbox onChange={handleChange} />);\n          const option = getAllByRole('option')[1];\n\n          fireEvent.click(option);\n\n          expect(handleChange.callCount).to.equal(1);\n          expect(handleChange.firstCall.args[0]).to.have.property('type', 'click');\n          expect(handleChange.firstCall.args[0]).to.have.property('target', option);\n          expect(handleChange.firstCall.args[1]).to.deep.equal(expectedValue);\n        });\n\n        it('is called with the keyboard event and the value', () => {\n          const handleChange = spy();\n          const { getByRole } = render(<Listbox onChange={handleChange} />);\n          const listbox = getByRole('listbox');\n          listbox.focus();\n\n          fireEvent.keyDown(listbox, { key: 't' }); // highlights 'two'\n          expect(handleChange.callCount).to.equal(0);\n          fireEvent.keyDown(listbox, { key: 'Enter' });\n\n          expect(handleChange.callCount).to.equal(1);\n          expect(handleChange.firstCall.args[0]).to.have.property('type', 'keydown');\n          expect(handleChange.firstCall.args[0]).to.have.property('key', 'Enter');\n          expect(handleChange.firstCall.args[1]).to.deep.equal(expectedValue);\n        });\n\n        it('is called with a null event when the value is set programmatically', () => {\n          const handleChange = spy();\n          const { getByRole } = render(<Listbox onChange={handleChange} />);\n\n          fireEvent.click(getByRole('button'));\n\n          expect(handleChange.callCount).to.equal(1);\n          expect(handleChange.firstCall.args).to.deep.equal([null, expectedValue]);\n        });\n      });\n    });\n\n    it('is called with the keyboard event when the reducer selects an option on text navigation', () => {\n      const handleChange = spy();\n      const Listbox = () => {\n        const { getRootProps } = useListbox<string>({\n          options,\n          onChange: handleChange,\n          stateReducer: (state, action) => {\n            const newState = defaultListboxReducer(state, action);\n            return { ...newState, selectedValue: newState.highlightedValue };\n          },\n        });\n        return <ul {...getRootProps()} />;\n      };\n      const { getByRole } = render(<Listbox />);\n      const listbox = getByRole('listbox');\n      listbox.focus();\n\n      fireEvent.keyDown(listbox, { key: 't' });\n\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.firstCall.args[0]).to.have.property('key', 't');\n      expect(handleChange.firstCall.args[1]).to.equal('two');\n    });\n  });\n\n  describe('preventing default behavior on keyDown', () => {"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx",
 "old": "import { useListbox } from",
 "new": "import { defaultListboxReducer, useListbox } from"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx",
 "old": "  it('closes the listbox without selecting an option when focus is lost', () => {",
 "new": "  describe('prop: onChange', () => {\n    it('is called with the click event and the selected value', () => {\n      const handleChange = spy();\n      const { getByRole, getByText } = render(\n        <SelectUnstyled defaultValue={1} onChange={handleChange}>\n          <OptionUnstyled value={1}>One</OptionUnstyled>\n          <OptionUnstyled value={2}>Two</OptionUnstyled>\n        </SelectUnstyled>,\n      );\n\n      act(() => {\n        getByRole('button').click();\n      });\n      const option = getByText('Two');\n      act(() => {\n        option.click();\n      });\n\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.firstCall.args[0]).to.have.property('type', 'click');\n      expect(handleChange.firstCall.args[0]).to.have.property('target', option);\n      expect(handleChange.firstCall.args[1]).to.equal(2);\n    });\n\n    ['Enter', ' '].forEach((key) => {\n      it(`is called with the keyboard event and the selected value when \"${key}\" is pressed`, () => {\n        const handleChange = spy();\n        const { getByRole } = render(\n          <SelectUnstyled defaultValue={1} onChange={handleChange}>\n            <OptionUnstyled value={1}>One</OptionUnstyled>\n            <OptionUnstyled value={2}>Two</OptionUnstyled>\n          </SelectUnstyled>,\n        );\n\n        act(() => {\n          getByRole('button').click();\n        });\n        const listbox = getByRole('listbox');\n        userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '2'\n        userEvent.keyPress(listbox, { key });\n\n        expect(handleChange.callCount).to.equal(1);\n        expect(handleChange.firstCall.args[0]).to.have.property('type', 'keydown');\n        expect(handleChange.firstCall.args[0]).to.have.property('key', key);\n        expect(handleChange.firstCall.args[1]).to.equal(2);\n      });\n    });\n\n    it('is not called when the already selected option is clicked', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <SelectUnstyled defaultListboxOpen defaultValue={1} onChange={handleChange}>\n          <OptionUnstyled value={1}>One</OptionUnstyled>\n        </SelectUnstyled>,\n      );\n\n      fireEvent.click(getByRole('option'));\n\n      expect(handleChange.callCount).to.equal(0);\n    });\n  });\n\n  it('closes the listbox without selecting an option when focus is lost', () => {"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx",
 "old": "import { expect } from 'chai';\n",
 "new": "import { expect } from 'chai';\nimport { spy } from 'sinon';\n"
}
~~~

**Result 18**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx",
 "old": "  it('does not call onChange if `value` is modified externally', () => {\n    function TestComponent({ onChange }: { onChange: (value: number[]) => void }) {\n      const [value, setValue] = React.useState([1]);\n      const handleChange = (newValue: number[]) => {\n        setValue(newValue);\n        onChange(newValue);\n      };",
 "new": "  describe('prop: onChange', () => {\n    it('is called with the click event and the selected values', () => {\n      const handleChange = sinon.spy();\n      const { getByRole, getByText } = render(\n        <MultiSelectUnstyled defaultValue={[1]} onChange={handleChange}>\n          <OptionUnstyled value={1}>One</OptionUnstyled>\n          <OptionUnstyled value={2}>Two</OptionUnstyled>\n        </MultiSelectUnstyled>,\n      );\n\n      act(() => {\n        getByRole('button').click();\n      });\n      const option = getByText('Two');\n      act(() => {\n        option.click();\n      });\n\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.firstCall.args[0]).to.have.property('type', 'click');\n      expect(handleChange.firstCall.args[0]).to.have.property('target', option);\n      expect(handleChange.firstCall.args[1]).to.deep.equal([1, 2]);\n    });\n\n    it('is called with the keyboard event and an empty array when the last option is deselected', () => {\n      const handleChange = sinon.spy();\n      const { getByRole } = render(\n        <MultiSelectUnstyled defaultValue={[1]} onChange={handleChange}>\n          <OptionUnstyled value={1}>One</OptionUnstyled>\n          <OptionUnstyled value={2}>Two</OptionUnstyled>\n        </MultiSelectUnstyled>,\n      );\n\n      act(() => {\n        getByRole('button').click();\n      });\n      const listbox = getByRole('listbox');\n      userEvent.keyPress(listbox, { key: 'ArrowDown' }); // highlights '1'\n      userEvent.keyPress(listbox, { key: 'Enter' });\n\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.firstCall.args[0]).to.have.property('type', 'keydown');\n      expect(handleChange.firstCall.args[0]).to.have.property('key', 'Enter');\n      expect(handleChange.firstCall.args[1]).to.deep.equal([]);\n    });\n  });\n\n  it('does not call onChange if `value` is modified externally', () => {\n    function TestComponent({\n      onChange,\n    }: {\n      onChange: (\n        event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        value: number[],\n      ) => void;\n    }) {\n      const [value, setValue] = React.useState([1]);\n      const handleChange = (\n        event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        newValue: number[],\n      ) => {\n        setValue(newValue);\n        onChange(event, newValue);\n      };"
}
~~~

**Result 19**

~~~
Edited /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx",
 "old": "            onChange={setValue}",
 "new": "            onChange={(_, newValue) => setValue(newValue)}"
}
~~~

**Result 20**

~~~
Edited /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Select/Select.test.tsx",
 "old": "    it('should get selected value from the 1st argument', () => {",
 "new": "    it('should get the event from the 1st argument and the selected value from the 2nd argument', () => {"
}
~~~

**Result 21**

~~~
Edited /testbed/packages/mui-joy/src/Select/Select.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Select/Select.test.tsx",
 "old": "      expect(onChangeHandler.args[0][0]).to.equal('1');",
 "new": "      expect(onChangeHandler.args[0][0]).to.have.property('type', 'click');\n      expect(onChangeHandler.args[0][1]).to.equal('1');"
}
~~~

**Result 22**

~~~
Edited /testbed/packages/mui-joy/src/Select/Select.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Select/Select.spec.tsx",
 "old": "  onChange={(val) => {",
 "new": "  onChange={(event, val) => {\n    expectType<\n      React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n      typeof event\n    >(event);",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited /testbed/packages/mui-joy/src/Select/Select.spec.tsx (4 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx",
 "old": "const PolymorphicComponentTest = () => {",
 "new": "const SelectUnstyledOnChangeTest = (\n  <SelectUnstyled<number>\n    onChange={(event, value) => {\n      expectType<\n        React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        typeof event\n      >(event);\n      expectType<number | null, typeof value>(value);\n    }}\n  />\n);\n\nconst PolymorphicComponentTest = () => {"
}
~~~

**Result 24**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx",
 "old": "const PolymorphicComponentTest = () => {",
 "new": "const MultiSelectUnstyledOnChangeTest = (\n  <MultiSelectUnstyled<number>\n    onChange={(event, value) => {\n      expectType<\n        React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        typeof event\n      >(event);\n      expectType<number[], typeof value>(value);\n    }}\n  />\n);\n\nconst PolymorphicComponentTest = () => {"
}
~~~

**Result 25**

~~~
Edited /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/mui-base/src/{ListboxUnstyled,SelectUnstyled,MultiSelectUnstyled}/*.test.{ts,tsx} packages/mui-joy/src/Select/Select.test.tsx 2>&1 | grep -v \"^ *at \" | head -230",
 "timeout_s": 300
}
~~~

**Result 26**

~~~
exit code 0, 25.3s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default
Warning: Cannot find any files matching pattern "packages/mui-base/src/SelectUnstyled/*.test.ts"
Warning: Cannot find any files matching pattern "packages/mui-base/src/MultiSelectUnstyled/*.test.ts"


  ...................!....!!!!!!!.........................
  ..................................,,,!!!..!!............
  .....................,,,!!...............,,,,,!.........
  ...............

  156 passing (11s)
  11 pending
  16 failing

  1) useControllableReducer
       dispatch
         calls onChange when the reducer returns a modified selected value:

      AssertionError: expected [ 'b' ] to deeply equal [ null, 'b' ]
      + expected - actual

       [
      +  [null]
         "b"
       ]


  2) useListbox
       prop: onChange
         is called with the keyboard event when the reducer selects an option on text navigation:
     AssertionError: expected 'two' to have property 'key'

  3) useListbox
       prop: onChange
         multiple: false
           is called with the click event and the value:
     AssertionError: expected 'two' to have property 'type'

  4) useListbox
       prop: onChange
         multiple: false
           is called with the keyboard event and the value:
     AssertionError: expected 'two' to have property 'type'

  5) useListbox
       prop: onChange
         multiple: false
           is called with a null event when the value is set programmatically:

      AssertionError: expected [ 'two' ] to deeply equal [ null, 'two' ]
      + expected - actual

       [
      +  [null]
         "two"
       ]


  6) useListbox
       prop: onChange
         multiple: true
           is called with the click event and the value:
     AssertionError: expected [ 'two' ] to have property 'type'

  7) useListbox
       prop: onChange
         multiple: true
           is called with the keyboard event and the value:
     AssertionError: expected [ 'two' ] to have property 'type'

  8) useListbox
       prop: onChange
         multiple: true
           is called with a null event when the value is set programmatically:

      AssertionError: expected [ [ 'two' ] ] to deeply equal [ null, [ 'two' ] ]
      + expected - actual

       [
      +  [null]
         [
           "two"
         ]
       ]


  9) SelectUnstyled
       prop: onChange
         is called with the click event and the selected value:
     AssertionError: expected 2 to have property 'type'

  10) SelectUnstyled
       prop: onChange
         is called with the keyboard event and the selected value when "Enter" is pressed:
     AssertionError: expected 2 to have property 'type'

  11) SelectUnstyled
       prop: onChange
         is called with the keyboard event and the selected value when " " is pressed:
     AssertionError: expected 2 to have property 'type'

  12) MultiSelectUnstyled
       sets a value correctly when interacted by a user and external code:
     TypeError: Cannot read properties of undefined (reading 'includes')

  13) MultiSelectUnstyled
       sets a value correctly when interacted by a user and external code:
     Expected test not to call console.error() but instead received 3 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx

console.error message #1:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'includes')]

Stack:

console.error message #2:
  Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'includes')]

Stack:

console.error message #3:
  The above error occurred in the <ForwardRef(MultiSelectUnstyled)> component:


Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://reactjs.org/link/error-boundaries to learn more about error boundaries.

Stack:


  14) MultiSelectUnstyled
       prop: onChange
         is called with the click event and the selected values:
     AssertionError: expected [ 1, 2 ] to have property 'type'

  15) MultiSelectUnstyled
       prop: onChange
         is called with the keyboard event and an empty array when the last option is deselected:
     AssertionError: expected [] to have property 'type'

  16) Joy <Select />
       prop: onChange
         should get the event from the 1st argument and the selected value from the 2nd argument:
     AssertionError: expected '1' to have property 'type'




~~~

**Assistant**

~~~
The failures are all for the issue's reason. Next, the source.
~~~

#### 27. bash

~~~
cd /testbed/packages/mui-base/src && grep -n "" ListboxUnstyled/useControllableReducer.ts | sed -n 38,175p; sed -n 196,222p SelectUnstyled/useSelect.ts
~~~

**Result 27**

~~~
exit code 0, 0.1s
38:  return optionComparer(option1, option2);
39:}
40:
41:/**
42: * Triggers change event handlers when reducer returns changed state.
43: */
44:function useStateChangeDetection<TOption>(
45:  nextState: ListboxState<TOption>,
46:  internalPreviousState: ListboxState<TOption>,
47:  propsRef: React.RefObject<UseListboxPropsWithDefaults<TOption>>,
48:  hasDispatchedActionRef: React.MutableRefObject<boolean>,
49:) {
50:  React.useEffect(() => {
51:    if (!propsRef.current || !hasDispatchedActionRef.current) {
52:      // Detect changes only if an action has been dispatched.
53:      return;
54:    }
55:
56:    hasDispatchedActionRef.current = false;
57:
58:    const previousState = getControlledState(internalPreviousState, propsRef.current);
59:    const { multiple, optionComparer } = propsRef.current;
60:
61:    if (multiple) {
62:      const previousSelectedValues = (previousState?.selectedValue ?? []) as TOption[];
63:      const nextSelectedValues = nextState.selectedValue as TOption[];
64:      const onChange = propsRef.current.onChange as ((value: TOption[]) => void) | undefined;
65:
66:      if (!areArraysEqual(nextSelectedValues, previousSelectedValues, optionComparer)) {
67:        onChange?.(nextSelectedValues);
68:      }
69:    } else {
70:      const previousSelectedValue = previousState?.selectedValue as TOption | null;
71:      const nextSelectedValue = nextState.selectedValue as TOption | null;
72:      const onChange = propsRef.current.onChange as ((value: TOption | null) => void) | undefined;
73:
74:      if (!areOptionsEqual(nextSelectedValue, previousSelectedValue, optionComparer)) {
75:        onChange?.(nextSelectedValue);
76:      }
77:    }
78:  }, [nextState.selectedValue, internalPreviousState, propsRef, hasDispatchedActionRef]);
79:
80:  React.useEffect(() => {
81:    if (!propsRef.current) {
82:      return;
83:    }
84:
85:    // Fires the highlightChange event when reducer returns changed `highlightedValue`.
86:    if (
87:      !areOptionsEqual(
88:        internalPreviousState.highlightedValue,
89:        nextState.highlightedValue,
90:        propsRef.current.optionComparer,
91:      )
92:    ) {
93:      propsRef.current?.onHighlightChange?.(nextState.highlightedValue);
94:    }
95:  }, [nextState.highlightedValue, internalPreviousState.highlightedValue, propsRef]);
96:}
97:
98:export default function useControllableReducer<TOption>(
99:  internalReducer: ListboxReducer<TOption>,
100:  externalReducer: ListboxReducer<TOption> | undefined,
101:  props: UseListboxPropsWithDefaults<TOption>,
102:): [ListboxState<TOption>, (action: ListboxAction<TOption>) => void] {
103:  const { value, defaultValue } = props;
104:
105:  const propsRef = React.useRef(props);
106:  propsRef.current = props;
107:
108:  const hasDispatchedActionRef = React.useRef(false);
109:
110:  const initialSelectedValue =
111:    (value === undefined ? defaultValue : value) ?? (props.multiple ? [] : null);
112:
113:  const initalState = {
114:    highlightedValue: null,
115:    selectedValue: initialSelectedValue,
116:  };
117:
118:  const combinedReducer = React.useCallback(
119:    (state: ListboxState<TOption>, action: ListboxAction<TOption>) => {
120:      hasDispatchedActionRef.current = true;
121:
122:      if (externalReducer) {
123:        return externalReducer(getControlledState(state, propsRef.current), action);
124:      }
125:
126:      return internalReducer(getControlledState(state, propsRef.current), action);
127:    },
128:    [externalReducer, internalReducer, propsRef],
129:  );
130:
131:  const [nextState, dispatch] = React.useReducer(combinedReducer, initalState);
132:
133:  const previousState = React.useRef<ListboxState<TOption>>(initalState);
134:  React.useEffect(() => {
135:    previousState.current = nextState;
136:  }, [previousState, nextState]);
137:
138:  useStateChangeDetection<TOption>(
139:    nextState,
140:    previousState.current,
141:    propsRef,
142:    hasDispatchedActionRef,
143:  );
144:  return [getControlledState(nextState, propsRef.current), dispatch];
145:}
    disabled,
    ref: handleButtonRef,
  });

  const selectedOption = React.useMemo(
    () =>
      props.multiple
        ? props.options.filter((o) => (value as TValue[]).includes(o.value))
        : props.options.find((o) => o.value === value) ?? null,
    [props.multiple, props.options, value],
  );

  let useListboxParameters: UseListboxParameters<SelectOption<TValue>>;

  if (props.multiple) {
    useListboxParameters = {
      id: listboxId,
      isOptionDisabled: (o) => o?.disabled ?? false,
      optionComparer: (o, v) => o?.value === v?.value,
      listboxRef: handleListboxRef,
      multiple: true,
      onChange: (newOptions) => {
        const newValues = newOptions.map((o) => o.value);
        setValue(newValues);
        (onChange as (value: TValue[]) => void)?.(newValues);
      },
      options,

~~~

#### 28. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts",
 "old": "  type: ActionTypes.textNavigation;\n  searchString: string;",
 "new": "  type: ActionTypes.textNavigation;\n  searchString: string;\n  event: React.KeyboardEvent;"
}
~~~

**Result 28**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts",
 "old": "   * Callback fired when the value changes.\n   */\n  onChange?: (value: TOption) => void;",
 "new": "   * Callback fired when the value changes.\n   * The event is `null` when the change was not caused by a user interaction.\n   */\n  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TOption,\n  ) => void;"
}
~~~

**Result 29**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts",
 "old": "   * Callback fired when the value changes.\n   */\n  onChange?: (value: TOption[]) => void;",
 "new": "   * Callback fired when the value changes.\n   * The event is `null` when the change was not caused by a user interaction.\n   */\n  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TOption[],\n  ) => void;"
}
~~~

**Result 30**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.ts",
 "old": "          searchString: textCriteria.searchString,\n",
 "new": "          searchString: textCriteria.searchString,\n          event,\n"
}
~~~

**Result 31**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/useSelect.types.ts",
 "old": "  onChange?: (value: TValue | null) => void;",
 "new": "  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TValue | null,\n  ) => void;"
}
~~~

**Result 32**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/useSelect.types.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/useSelect.types.ts",
 "old": "  onChange?: (value: TValue[]) => void;",
 "new": "  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TValue[],\n  ) => void;"
}
~~~

**Result 33**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/useSelect.types.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.types.ts",
 "old": "  onChange?: (value: TValue | null) => void;",
 "new": "  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TValue | null,\n  ) => void;"
}
~~~

**Result 34**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.types.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.types.ts",
 "old": "  onChange?: (value: TValue[]) => void;",
 "new": "  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TValue[],\n  ) => void;"
}
~~~

**Result 35**

~~~
Edited /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.types.ts (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Select/SelectProps.ts",
 "old": "  onChange?: (value: TValue | null) => void;",
 "new": "  onChange?: (\n    event: React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n    value: TValue | null,\n  ) => void;"
}
~~~

**Result 36**

~~~
Edited /testbed/packages/mui-joy/src/Select/SelectProps.ts (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/useSelect.ts",
 "old": "      onChange: (newOptions) => {\n        const newValues = newOptions.map((o) => o.value);\n        setValue(newValues);\n        (onChange as (value: TValue[]) => void)?.(newValues);\n      },",
 "new": "      onChange: (event, newOptions) => {\n        const newValues = newOptions.map((o) => o.value);\n        setValue(newValues);\n        (onChange as UseSelectMultiParameters<TValue>['onChange'])?.(event, newValues);\n      },"
}
~~~

**Result 37**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/useSelect.ts (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/useSelect.ts",
 "old": "      onChange: (option: SelectOption<TValue> | null) => {\n        setValue(option?.value ?? null);\n        (onChange as (value: TValue | null) => void)?.(option?.value ?? null);\n      },",
 "new": "      onChange: (event, option: SelectOption<TValue> | null) => {\n        const newValue = option?.value ?? null;\n        setValue(newValue);\n        (onChange as UseSelectSingleParameters<TValue>['onChange'])?.(event, newValue);\n      },"
}
~~~

**Result 38**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/useSelect.ts (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "  hasDispatchedActionRef: React.MutableRefObject<boolean>,\n) {\n  React.useEffect(() => {\n    if (!propsRef.current || !hasDispatchedActionRef.current) {\n      // Detect changes only if an action has been dispatched.\n      return;\n    }\n\n    hasDispatchedActionRef.current = false;\n",
 "new": "  lastActionRef: React.MutableRefObject<ListboxAction<TOption> | null>,\n) {\n  React.useEffect(() => {\n    const lastAction = lastActionRef.current;\n    if (!propsRef.current || lastAction === null) {\n      // Detect changes only if an action has been dispatched.\n      return;\n    }\n\n    lastActionRef.current = null;\n\n    // Actions that don't originate from a user interaction have no associated event.\n    const event = 'event' in lastAction ? lastAction.event : null;\n"
}
~~~

**Result 39**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "      const onChange = propsRef.current.onChange as ((value: TOption[]) => void) | undefined;\n\n      if (!areArraysEqual(nextSelectedValues, previousSelectedValues, optionComparer)) {\n        onChange?.(nextSelectedValues);",
 "new": "      const onChange = propsRef.current.onChange as\n        | ((eventParam: typeof event, value: TOption[]) => void)\n        | undefined;\n\n      if (!areArraysEqual(nextSelectedValues, previousSelectedValues, optionComparer)) {\n        onChange?.(event, nextSelectedValues);"
}
~~~

**Result 40**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "      const onChange = propsRef.current.onChange as ((value: TOption | null) => void) | undefined;\n\n      if (!areOptionsEqual(nextSelectedValue, previousSelectedValue, optionComparer)) {\n        onChange?.(nextSelectedValue);\n      }\n    }\n  }, [nextState.selectedValue, internalPreviousState, propsRef, hasDispatchedActionRef]);",
 "new": "      const onChange = propsRef.current.onChange as\n        | ((eventParam: typeof event, value: TOption | null) => void)\n        | undefined;\n\n      if (!areOptionsEqual(nextSelectedValue, previousSelectedValue, optionComparer)) {\n        onChange?.(event, nextSelectedValue);\n      }\n    }\n  }, [nextState.selectedValue, internalPreviousState, propsRef, lastActionRef]);"
}
~~~

**Result 41**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "  const hasDispatchedActionRef = React.useRef(false);",
 "new": "  // The last dispatched action that hasn't been processed by the change detection yet.\n  const lastActionRef = React.useRef<ListboxAction<TOption> | null>(null);"
}
~~~

**Result 42**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "      hasDispatchedActionRef.current = true;",
 "new": "      lastActionRef.current = action;"
}
~~~

**Result 43**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "  useStateChangeDetection<TOption>(\n    nextState,\n    previousState.current,\n    propsRef,\n    hasDispatchedActionRef,\n  );",
 "new": "  useStateChangeDetection<TOption>(nextState, previousState.current, propsRef, lastActionRef);"
}
~~~

**Result 44**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/docs/src/modules/components/JoyUsageDemo.tsx",
 "old": "                    onChange={(val) =>",
 "new": "                    onChange={(event, val) =>"
}
~~~

**Result 45**

~~~
Edited /testbed/docs/src/modules/components/JoyUsageDemo.tsx (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/docs/data/joy/components/select/SelectFieldDemo.js",
 "old": "      <Select defaultValue=\"dog\" value={value} onChange={setValue}>",
 "new": "      <Select\n        defaultValue=\"dog\"\n        value={value}\n        onChange={(event, newValue) => setValue(newValue)}\n      >"
}
~~~

**Result 46**

~~~
Edited /testbed/docs/data/joy/components/select/SelectFieldDemo.js (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/docs/data/joy/components/select/SelectUsage.js",
 "old": "onChange={setValue}",
 "new": "onChange={(event, newValue) => setValue(newValue)}"
}
~~~

**Result 47**

~~~
Edited /testbed/docs/data/joy/components/select/SelectUsage.js (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/docs/data/joy/components/select/SelectClearable.js",
 "old": "onChange={setValue}",
 "new": "onChange={(event, newValue) => setValue(newValue)}"
}
~~~

**Result 48**

~~~
Edited /testbed/docs/data/joy/components/select/SelectClearable.js (1 replacement(s)).
~~~

#### 49. edit

~~~
{
 "path": "/testbed/docs/data/joy/customization/approaches/ButtonThemes.js",
 "old": "onChange={setDesign}",
 "new": "onChange={(event, newDesign) => setDesign(newDesign)}"
}
~~~

**Result 49**

~~~
Edited /testbed/docs/data/joy/customization/approaches/ButtonThemes.js (1 replacement(s)).
~~~

#### 50. edit

~~~
{
 "path": "/testbed/docs/data/joy/main-features/automatic-adjustment/ListThemes.js",
 "old": "onChange={setPreset}",
 "new": "onChange={(event, newPreset) => setPreset(newPreset)}"
}
~~~

**Result 50**

~~~
Edited /testbed/docs/data/joy/main-features/automatic-adjustment/ListThemes.js (1 replacement(s)).
~~~

#### 51. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectControlled.tsx",
 "old": "onChange={setValue}",
 "new": "onChange={(e, newValue) => setValue(newValue)}"
}
~~~

**Result 51**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectControlled.tsx (1 replacement(s)).
~~~

#### 52. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectControlled.js",
 "old": "onChange={setValue}",
 "new": "onChange={(e, newValue) => setValue(newValue)}"
}
~~~

**Result 52**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectControlled.js (1 replacement(s)).
~~~

#### 53. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectControlled.tsx.preview",
 "old": "onChange={setValue}",
 "new": "onChange={(e, newValue) => setValue(newValue)}"
}
~~~

**Result 53**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectControlled.tsx.preview (1 replacement(s)).
~~~

#### 54. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValues.tsx",
 "old": "      <CustomSelect value={character} onChange={setCharacter}>",
 "new": "      <CustomSelect\n        value={character}\n        onChange={(e, newValue) => setCharacter(newValue)}\n      >"
}
~~~

**Result 54**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValues.tsx (1 replacement(s)).
~~~

#### 55. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValues.js",
 "old": "      <CustomSelect value={character} onChange={setCharacter}>",
 "new": "      <CustomSelect\n        value={character}\n        onChange={(e, newValue) => setCharacter(newValue)}\n      >"
}
~~~

**Result 55**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValues.js (1 replacement(s)).
~~~

#### 56. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview",
 "old": "<CustomSelect value={character} onChange={setCharacter}>",
 "new": "<CustomSelect\n  value={character}\n  onChange={(e, newValue) => setCharacter(newValue)}\n>"
}
~~~

**Result 56**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview (1 replacement(s)).
~~~

#### 57. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx",
 "old": "        <CustomSelect value={character} onChange={setCharacter} name=\"character\">",
 "new": "        <CustomSelect\n          value={character}\n          onChange={(e, newValue) => setCharacter(newValue)}\n          name=\"character\"\n        >"
}
~~~

**Result 57**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx (1 replacement(s)).
~~~

#### 58. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx",
 "old": "onChange={setCharacter}",
 "new": "onChange={(e, newValue) => setCharacter(newValue)}"
}
~~~

**Result 58**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx (1 replacement(s)).
~~~

#### 59. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.js",
 "old": "        <CustomSelect value={character} onChange={setCharacter} name=\"character\">",
 "new": "        <CustomSelect\n          value={character}\n          onChange={(e, newValue) => setCharacter(newValue)}\n          name=\"character\"\n        >"
}
~~~

#### 60. edit

~~~
{
 "path": "/testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.js",
 "old": "onChange={setCharacter}",
 "new": "onChange={(e, newValue) => setCharacter(newValue)}"
}
~~~

**Result 59**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.js (1 replacement(s)).
~~~

**Result 60**

~~~
Edited /testbed/docs/data/base/components/select/UnstyledSelectObjectValuesForm.js (1 replacement(s)).
~~~

#### 61. bash

~~~
{
 "command": "cd /testbed && git diff --name-only --diff-filter=M | grep -E \"\\.(js|tsx?)$\" | grep -v custom | xargs npx prettier --check; git diff --name-only | grep -E \"^(packages|docs).*\\.(js|tsx?)$\" | xargs npx eslint --ext .js,.ts,.tsx; NODE_ENV=test npx mocha 'packages/mui-base/**/*.test.{js,ts,tsx}' packages/mui-joy/src/Select/Select.test.tsx packages/mui-joy/src/Option/*.test.tsx packages/mui-joy/src/FormControl/*.test.tsx 2>&1 | grep -v \"^ *at \" | tail -40",
 "timeout_s": 900
}
~~~

#### 62. bash

~~~
{
 "command": "cd /testbed/packages/mui-base && npx tsc -p tsconfig.json --noEmit 2>&1 | head -30; echo JOY; cd ../mui-joy && npx tsc -p tsconfig.json --noEmit 2>&1 | head -30; git status --short | head -50",
 "timeout_s": 1200
}
~~~

#### 63. bash

~~~
{
 "command": "cd /testbed/docs && timeout 1100 npx tsc -p tsconfig.json --noEmit 2>&1 | grep -iE \"select|joy|error\" | head -20; echo done",
 "timeout_s": 1200
}
~~~

**Result 61**

~~~
exit code 0, 44.9s
Checking formatting...
[warn] packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx
[warn] packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx
[warn] packages/mui-joy/src/Select/Select.spec.tsx
[warn] Code style issues found in 3 files. Forgot to run Prettier?
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default
Warning: Cannot find any files matching pattern "packages/mui-joy/src/Option/*.test.tsx"


  ........................................................
  ........................................................
  ........................................................
  ......................................,,.,,,............
  ........................................................
  .,,,....................................................
  ................................................,,,.....
  ....................................,..,,,..............
  ........................................................
  ........................................................
  ........................................................
  ................................,...............,,,,,...
  .............................,,,,,......................
  ...........

  713 passing (16s)
  26 pending


~~~

**Result 62**

~~~
exit code 0, 64.1s
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
src/ListboxUnstyled/defaultListboxReducer.test.ts(327,13): error TS2322: Type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: () => false; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' is not assignable to type 'ListboxAction<string>'.
  Property 'event' is missing in type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: () => false; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' but required in type 'TextNavigationAction<string>'.
src/ListboxUnstyled/defaultListboxReducer.test.ts(351,13): error TS2322: Type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: () => false; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' is not assignable to type 'ListboxAction<string>'.
  Property 'event' is missing in type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: () => false; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' but required in type 'TextNavigationAction<string>'.
src/ListboxUnstyled/defaultListboxReducer.test.ts(375,13): error TS2322: Type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' is not assignable to type 'ListboxAction<string>'.
  Property 'event' is missing in type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: false; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' but required in type 'TextNavigationAction<string>'.
src/ListboxUnstyled/defaultListboxReducer.test.ts(399,13): error TS2322: Type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: true; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' is not assignable to type 'ListboxAction<string>'.
  Property 'event' is missing in type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: false; disabledItemsFocusable: true; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' but required in type 'TextNavigationAction<string>'.
src/ListboxUnstyled/defaultListboxReducer.test.ts(423,13): error TS2322: Type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: true; disabledItemsFocusable: false; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' is not assignable to type 'ListboxAction<string>'.
  Property 'event' is missing in type '{ type: ActionTypes.textNavigation; searchString: string; props: { options: string[]; disableListWrap: true; disabledItemsFocusable: false; isOptionDisabled: (_: string, i: number) => boolean; optionComparer: (o: string, v: string) => boolean; multiple: false; optionStringifier: (option: string) => string; }; }' but required in type 'TextNavigationAction<string>'.
JOY
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
 M ../../docs/data/base/components/select/UnstyledSelectControlled.js
 M ../../docs/data/base/components/select/UnstyledSelectControlled.tsx
 M ../../docs/data/base/components/select/UnstyledSelectControlled.tsx.preview
 M ../../docs/data/base/components/select/UnstyledSelectObjectValues.js
 M ../../docs/data/base/components/select/UnstyledSelectObjectValues.tsx
 M ../../docs/data/base/components/select/UnstyledSelectObjectValues.tsx.preview
 M ../../docs/data/base/components/select/UnstyledSelectObjectValuesForm.js
 M ../../docs/data/base/components/select/UnstyledSelectObjectValuesForm.tsx
 M ../../docs/data/joy/components/select/SelectClearable.js
 M ../../docs/data/joy/components/select/SelectFieldDemo.js
 M ../../docs/data/joy/components/select/SelectUsage.js
 M ../../docs/data/joy/customization/approaches/ButtonThemes.js
 M ../../docs/data/joy/main-features/automatic-adjustment/ListThemes.js
 M ../../docs/src/modules/components/JoyUsageDemo.tsx
 M ../../package.json
 M ../mui-base/src/ListboxUnstyled/useControllableReducer.test.tsx
 M ../mui-base/src/ListboxUnstyled/useControllableReducer.ts
 M ../mui-base/src/ListboxUnstyled/useListbox.test.tsx
 M ../mui-base/src/ListboxUnstyled/useListbox.ts
 M ../mui-base/src/ListboxUnstyled/useListbox.types.ts
 M ../mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx
 M ../mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.test.tsx
 M ../mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.types.ts
 M ../mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx
 M ../mui-base/src/SelectUnstyled/SelectUnstyled.test.tsx
 M ../mui-base/src/SelectUnstyled/SelectUnstyled.types.ts
 M ../mui-base/src/SelectUnstyled/useSelect.ts
 M ../mui-base/src/SelectUnstyled/useSelect.types.ts
 M src/Select/Select.spec.tsx
 M src/Select/Select.test.tsx
 M src/Select/SelectProps.ts
 M ../../yarn.lock
?? ../../custom-reporter.js

~~~

**Result 63**

~~~
exit code 0, 72.5s
../packages/typescript-to-proptypes/src/injector.ts(128,35): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(380,48): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(381,43): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
../packages/typescript-to-proptypes/src/injector.ts(384,48): error TS2345: Argument of type 'object | null | undefined' is not assignable to parameter of type 'Node | null | undefined'.
done

~~~

**Assistant**

~~~
The required `event` on the text-navigation action breaks type-checking of the existing reducer tests, and of any code that builds these actions. Making it optional avoids both.
~~~

#### 64. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts",
 "old": "  searchString: string;\n  event: React.KeyboardEvent;",
 "new": "  searchString: string;\n  event?: React.KeyboardEvent;"
}
~~~

**Result 64**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useListbox.types.ts (1 replacement(s)).
~~~

#### 65. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "old": "    const event = 'event' in lastAction ? lastAction.event : null;",
 "new": "    const event = ('event' in lastAction ? lastAction.event : null) ?? null;"
}
~~~

**Result 65**

~~~
Edited /testbed/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts (1 replacement(s)).
~~~

#### 66. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx",
 "old": "      expectType<\n        React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        typeof event\n      >(event);",
 "new": "      expectType<React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null, typeof event>(\n        event,\n      );"
}
~~~

**Result 66**

~~~
Edited /testbed/packages/mui-base/src/SelectUnstyled/SelectUnstyled.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 67. edit

~~~
{
 "path": "/testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx",
 "old": "      expectType<\n        React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n        typeof event\n      >(event);",
 "new": "      expectType<React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null, typeof event>(\n        event,\n      );"
}
~~~

**Result 67**

~~~
Edited /testbed/packages/mui-base/src/MultiSelectUnstyled/MultiSelectUnstyled.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 68. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Select/Select.spec.tsx",
 "old": "    expectType<\n      React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null,\n      typeof event\n    >(event);",
 "new": "    expectType<React.MouseEvent | React.KeyboardEvent | React.FocusEvent | null, typeof event>(\n      event,\n    );",
 "replace_all": true
}
~~~

**Result 68**

~~~
Edited /testbed/packages/mui-joy/src/Select/Select.spec.tsx (4 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 69. bash

~~~
{
 "command": "cd /testbed && F=$(git diff --name-only | grep -E \"^(packages|docs).*\\.(js|tsx?)$\"); npx prettier --check $F; npx eslint --ext .js,.ts,.tsx $F && echo LINT_OK; for p in base joy; do echo \"== $p\"; (cd packages/mui-$p && npx tsc -p tsconfig.json --noEmit); done; NODE_ENV=test npx mocha packages/mui-base/src/{ListboxUnstyled,SelectUnstyled,MultiSelectUnstyled,MenuUnstyled}/*.test.{ts,tsx} packages/mui-joy/src/Select/Select.test.tsx 2>&1 | grep -v \"^ *at \" | tail -8; git stash list; git diff packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts",
 "timeout_s": 900
}
~~~

**Result 69**

~~~
exit code 0, 94.1s
Checking formatting...
All matched files use Prettier code style!
LINT_OK
== base
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
== joy
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
  ........................................................
  ..................................,,,...................
  ....................,,,...............,,.,,,............
  ...,,,,,.........................

  185 passing (10s)
  16 pending

diff --git a/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts b/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts
index 305c5d9f9a..ef0865d8cc 100644
--- a/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts
+++ b/packages/mui-base/src/ListboxUnstyled/useControllableReducer.ts
@@ -45,15 +45,19 @@ function useStateChangeDetection<TOption>(
   nextState: ListboxState<TOption>,
   internalPreviousState: ListboxState<TOption>,
   propsRef: React.RefObject<UseListboxPropsWithDefaults<TOption>>,
-  hasDispatchedActionRef: React.MutableRefObject<boolean>,
+  lastActionRef: React.MutableRefObject<ListboxAction<TOption> | null>,
 ) {
   React.useEffect(() => {
-    if (!propsRef.current || !hasDispatchedActionRef.current) {
+    const lastAction = lastActionRef.current;
+    if (!propsRef.current || lastAction === null) {
       // Detect changes only if an action has been dispatched.
       return;
     }

-    hasDispatchedActionRef.current = false;
+    lastActionRef.current = null;
+
+    // Actions that don't originate from a user interaction have no associated event.
+    const event = ('event' in lastAction ? lastAction.event : null) ?? null;

     const previousState = getControlledState(internalPreviousState, propsRef.current);
     const { multiple, optionComparer } = propsRef.current;
@@ -61,21 +65,25 @@ function useStateChangeDetection<TOption>(
     if (multiple) {
       const previousSelectedValues = (previousState?.selectedValue ?? []) as TOption[];
       const nextSelectedValues = nextState.selectedValue as TOption[];
-      const onChange = propsRef.current.onChange as ((value: TOption[]) => void) | undefined;
+      const onChange = propsRef.current.onChange as
+        | ((eventParam: typeof event, value: TOption[]) => void)
+        | undefined;

       if (!areArraysEqual(nextSelectedValues, previousSelectedValues, optionComparer)) {
-        onChange?.(nextSelectedValues);
+        onChange?.(event, nextSelectedValues);
       }
     } else {
       const previousSelectedValue = previousState?.selectedValue as TOption | null;
       const nextSelectedValue = nextState.selectedValue as TOption | null;
-      const onChange = propsRef.current.onChange as ((value: TOption | null) => void) | undefined;
+      const onChange = propsRef.current.onChange as
+        | ((eventParam: typeof event, value: TOption | null) => void)
+        | undefined;

       if (!areOptionsEqual(nextSelectedValue, previousSelectedValue, optionComparer)) {
-        onChange?.(nextSelectedValue);
+        onChange?.(event, nextSelectedValue);
       }
     }
-  }, [nextState.selectedValue, internalPreviousState, propsRef, hasDispatchedActionRef]);
+  }, [nextState.selectedValue, internalPreviousState, propsRef, lastActionRef]);

   React.useEffect(() => {
     if (!propsRef.current) {
@@ -105,7 +113,8 @@ export default function useControllableReducer<TOption>(
   const propsRef = React.useRef(props);
   propsRef.current = props;

-  const hasDispatchedActionRef = React.useRef(false);
+  // The last dispatched action that hasn't been processed by the change detection yet.
+  const lastActionRef = React.useRef<ListboxAction<TOption> | null>(null);

   const initialSelectedValue =
     (value === undefined ? defaultValue : value) ?? (props.multiple ? [] : null);
@@ -117,7 +126,7 @@ export default function useControllableReducer<TOption>(

   const combinedReducer = React.useCallback(
     (state: ListboxState<TOption>, action: ListboxAction<TOption>) => {
-      hasDispatchedActionRef.current = true;
+      lastActionRef.current = action;

       if (externalReducer) {
         return externalReducer(getControlledState(state, propsRef.current), action);
@@ -135,11 +144,6 @@ export default function useControllableReducer<TOption>(
     previousState.current = nextState;
   }, [previousState, nextState]);

-  useStateChangeDetection<TOption>(
-    nextState,
-    previousState.current,
-    propsRef,
-    hasDispatchedActionRef,
-  );
+  useStateChangeDetection<TOption>(nextState, previousState.current, propsRef, lastActionRef);
   return [getControlledState(nextState, propsRef.current), dispatch];
 }

~~~

**Assistant**

~~~
`SelectUnstyled` and `MultiSelectUnstyled` now call `onChange(event, value)`: the event comes first and the selected value second.

The final test run (Base listbox, select, multi-select and menu, plus Joy `Select`) passes, and ESLint and Prettier are clean. Type-checking Base and Joy leaves one error in each, inside `@types/react-dom` in `node_modules`, not in the files I changed.

**What the event is:** it is the click or key press that caused the change. It is `null` when no user interaction was involved, for example when the value is set from code through `setSelectedValue`.

**What else changed with it:** the callback comes from shared code, so the same new signature applies to:
- the `useSelect` and `useListbox` hooks
- Joy's `Select`, which is built on `useSelect`

I updated the public types and every docs demo that passed a setter straight to `onChange`, including the `.preview` files.

**Things to know before merging:**
- **Breaking change:** code like `onChange={setValue}` must become `onChange={(event, newValue) => setValue(newValue)}`.
- **Old tests that will fail:** a few existing tests check the old signature, so they can't pass unchanged. They are the `onChange` cases in `useControllableReducer.test.tsx`, `MultiSelectUnstyled.test.tsx` and Joy's `Select.test.tsx`, plus the type checks in Joy's `Select.spec.tsx`. I updated them in the working tree and added new cases for click, keyboard, deselecting and code-driven changes. Test files are left out of the patch, so your versions need the same update.
- **Left alone:** `onHighlightChange` and `onListboxOpenChange` keep their current signatures, since the issue only covers `onChange`.
~~~

Session completed.
