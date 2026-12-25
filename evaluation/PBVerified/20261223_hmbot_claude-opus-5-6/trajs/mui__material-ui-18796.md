# mui__material-ui-18796

Local evaluation result: resolved.

Submitted patch SHA-256: `60b76b5ed49777fbec94319eb914d447766dd0225277ed9d93d54ca901c430a5`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "onInputChange" packages docs --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build; cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts; grep -n '"test\|"docs:api\|"typescript\|mocha' package.json
~~~

**Result 1**

~~~
exit code 0, 0.9s
c4c5a03e1 [docs] Change `readOnly` to `disabled` in text-fields.md example (#18792)
355d6610c [ClickAwayListener] Fix preventDefault logic (#18768)
264e5d5fe [Select] Fix incorrect auto-sizing of native select (#18787)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
docs/pages/api/autocomplete.md
/* eslint-disable no-constant-condition */
import React from 'react';
import PropTypes from 'prop-types';
import { setRef, useEventCallback } from '@material-ui/core/utils';

// https://stackoverflow.com/questions/990904/remove-accents-diacritics-in-a-string-in-javascript
// Give up on IE 11 support for this feature
function stripDiacritics(string) {
  return typeof string.normalize !== 'undefined'
    ? string.normalize('NFD').replace(/[\u0300-\u036f]/g, '')
    : string;
}

function defaultStringify(value) {
  if (value == null) {
    return '';
  }

  if (typeof value === 'string') {
    return value;
  }

  if (typeof value === 'object') {
    return Object.keys(value)
      .map(key => value[key])
      .join(' ');
  }

  return JSON.stringify(value);
}

export function createFilterOptions(config = {}) {
  const {
    ignoreAccents = true,
    ignoreCase = true,
    matchFrom = 'any',
    stringify = defaultStringify,
    trim = false,
  } = config;

  return (options, { inputValue }) => {
    let input = trim ? inputValue.trim() : inputValue;
    if (ignoreCase) {
      input = input.toLowerCase();
    }
    if (ignoreAccents) {
      input = stripDiacritics(input);
    }

    return options.filter(option => {
      let candidate = stringify(option);
      if (ignoreCase) {
        candidate = candidate.toLowerCase();
      }
      if (ignoreAccents) {
        candidate = stripDiacritics(candidate);
      }

      return matchFrom === 'start' ? candidate.indexOf(input) === 0 : candidate.indexOf(input) > -1;
    });
  };
}

const defaultFilterOptions = createFilterOptions();

// Number of options to jump in list box when pageup and pagedown keys are used.
const pageSize = 5;

export default function useAutocomplete(props) {
  const {
    autoComplete = false,
    autoHighlight = false,
    autoSelect = false,
    clearOnEscape = false,
    debug = false,
    defaultValue,
    disableClearable = false,
    disableCloseOnSelect = false,
    disableListWrap = false,
    disableOpenOnFocus = false,
    filterOptions = defaultFilterOptions,
    filterSelectedOptions = false,
    freeSolo = false,
    getOptionDisabled,
    getOptionLabel = x => x,
    getOptionSelected = (option, value) => option === value,
    groupBy,
    id: idProp,
    includeInputInList = false,
    inputValue: inputValueProp,
    multiple = false,
    onChange,
    onClose,
    onOpen,
    onInputChange,
    open: openProp,
    options = [],
    value: valueProp,
  } = props;

  const [defaultId, setDefaultId] = React.useState();
  const id = idProp || defaultId;
  React.useEffect(() => {
    // Fallback to this default id when possible.
    // Use the random value for client-side rendering only.
    // We can't use it server-side.
    setDefaultId(`mui-autocomplete-${Math.round(Math.random() * 1e5)}`);
  }, []);

  const firstFocus = React.useRef(true);
  const inputRef = React.useRef(null);
  const listboxRef = React.useRef(null);
  const [anchorEl, setAnchorEl] = React.useState(null);

  const [focusedTag, setFocusedTag] = React.useState(-1);
  const defaultHighlighted = autoHighlight ? 0 : -1;
  const highlightedIndexRef = React.useRef(defaultHighlighted);
  const selectedIndexRef = React.useRef(-1);

  function setHighlightedIndex(index, mouse = false) {
    highlightedIndexRef.current = index;
    // does the index exist?
    if (index === -1) {
      inputRef.current.removeAttribute('aria-activedescendant');
    } else {
      inputRef.current.setAttribute('aria-activedescendant', `${id}-option-${index}`);
    }

    if (!listboxRef.current) {
      return;
    }

    const prev = listboxRef.current.querySelector('[data-focus]');
    if (prev) {
      prev.removeAttribute('data-focus');
    }

    const listboxNode = listboxRef.current.parentElement.querySelector('[role="listbox"]');

    // "No results"
    if (!listboxNode) {
      return;
    }

    if (index === -1) {
      listboxNode.scrollTop = 0;
      return;
    }

    const option = listboxRef.current.querySelector(`[data-option-index="${index}"]`);

    if (!option) {
      return;
    }

    option.setAttribute('data-focus', 'true');

    // Scroll active descendant into view.
    // Logic copied from https://www.w3.org/TR/wai-aria-practices/examples/listbox/js/listbox.js
    //
    // Consider this API instead once it has a better browser support:
    // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
    if (listboxNode.scrollHeight > listboxNode.clientHeight && !mouse) {
      const element = option;

      const scrollBottom = listboxNode.clientHeight + listboxNode.scrollTop;
      const elementBottom = element.offsetTop + element.offsetHeight;
      if (elementBottom > scrollBottom) {
        listboxNode.scrollTop = elementBottom - listboxNode.clientHeight;
      } else if (element.offsetTop < listboxNode.scrollTop) {
        listboxNode.scrollTop = element.offsetTop;
      }
    }
  }

  const { current: isControlled } = React.useRef(valueProp !== undefined);
  const [valueState, setValue] = React.useState(() => {
    return !isControlled ? defaultValue || (multiple ? [] : null) : null;
  });
  const value = isControlled ? valueProp : valueState;

  const { current: isInputValueControlled } = React.useRef(inputValueProp != null);
  const [inputValueState, setInputValue] = React.useState('');
  const inputValue = isInputValueControlled ? inputValueProp : inputValueState;

  const [fo
...[17552 characters omitted]...
 PropTypes.bool,
  /**
   * The default input value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the input can't be cleared.
   */
  disableClearable: PropTypes.bool,
  /**
   * If `true`, the popup won't close when a value is selected.
   */
  disableCloseOnSelect: PropTypes.bool,
  /**
   * If `true`, the list box in the popup will not wrap focus.
   */
  disableListWrap: PropTypes.bool,
  /**
   * If `true`, the popup won't open on input focus.
   */
  disableOpenOnFocus: PropTypes.bool,
  /**
   * A filter function that determins the options that are eligible.
   *
   * @param {any} options The options to render.
   * @param {object} state The state of the component.
   * @returns {boolean}
   */
  filterOptions: PropTypes.func,
  /**
   * If `true`, hide the selected options from the list box.
   */
  filterSelectedOptions: PropTypes.bool,
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   */
  freeSolo: PropTypes.bool,
  /**
   * Used to determine the disabled state for a given option.
   */
  getOptionDisabled: PropTypes.func,
  /**
   * Used to determine the string value for a given option.
   * It's used to fill the input (and the list box options if `renderOption` is not provided).
   */
  getOptionLabel: PropTypes.func,
  /**
   * If provided, the options will be grouped under the returned string.
   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
   *
   * @param {any} options The option to group.
   * @returns {string}
   */
  groupBy: PropTypes.func,
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * If `true`, the highlight can move to the input.
   */
  includeInputInList: PropTypes.bool,
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback
   * @param {any} value
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control the popup` open state.
   */
  open: PropTypes.bool,
  /**
   * Array of options.
   */
  options: PropTypes.array,
  /**
   * The input value.
   */
  value: PropTypes.any,
};
import * as React from 'react';

export interface CreateFilterOptionsConfig {
  ignoreAccents?: boolean;
  ignoreCase?: boolean;
  matchFrom?: 'any' | 'start';
  stringify?: (option: any) => string;
  trim?: boolean;
}

export interface FilterOptionsState {
  inputValue: string;
}

export type CreateFilterOptions = (
  config?: CreateFilterOptionsConfig,
) => (option: any, state: FilterOptionsState) => any[];

export const createFilterOptions: CreateFilterOptions;

export interface UseAutocompleteProps {
  /**
   * If `true`, the portion of the selected suggestion that has not been typed by the user,
   * known as the completion string, appears inline after the input cursor in the textbox.
   * The inline completion string is visually highlighted and has a selected state.
   */
  autoComplete?: boolean;
  /**
   * If `true`, the first option is automatically highlighted.
   */
  autoHighlight?: boolean;
  /**
   * If `true`, the selected option becomes the value of the input
   * when the Autocomplete loses focus unless the user chooses
   * a different option or changes the character string in the input.
   */
  autoSelect?: boolean;
  /**
   * If `true`, clear all values when the user presses escape and the popup is closed.
   */
  clearOnEscape?: boolean;
  /**
   * If `true`, the popup will ignore the blur event if the input if filled.
   * You can inspect the popup markup with your browser tools.
   * Consider this option when you need to customize the component.
   */
  debug?: boolean;
  /**
   * The default input value. Use when the component is not controlled.
   */
  defaultValue?: any;
  /**
   * If `true`, the input can't be cleared.
   */
  disableClearable?: boolean;
  /**
   * If `true`, the popup won't close when a value is selected.
   */
  disableCloseOnSelect?: boolean;
  /**
   * If `true`, the list box in the popup will not wrap focus.
   */
  disableListWrap?: boolean;
  /**
   * If `true`, the popup won't open on input focus.
   */
  disableOpenOnFocus?: boolean;
  /**
   * A filter function that determines the options that are eligible.
   *
   * @param {any[]} options The options to render.
   * @param {object} state The state of the component.
   * @returns {any[]}
   */
  filterOptions?: (options: any[], state: FilterOptionsState) => any[];
  /**
   * If `true`, hide the selected options from the list box.
   */
  filterSelectedOptions?: boolean;
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   */
  freeSolo?: boolean;
  /**
   * Used to determine the disabled state for a given option.
   */
  getOptionDisabled?: (option: any) => boolean;
  /**
   * Used to determine the string value for a given option.
   * It's used to fill the input (and the list box options if `renderOption` is not provided).
   */
  getOptionLabel?: (option: any) => string;
  /**
   * Used to determine if an option is selected.
   * Uses strict equality by default.
   */
  getOptionSelected?: (option: any, value: any) => boolean;
  /**
   * If provided, the options will be grouped under the returned string.
   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
   *
   * @param {any} options The option to group.
   * @returns {string}
   */
  groupBy?: (option: any) => string;
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id?: string;
  /**
   * If `true`, the highlight can move to the input.
   */
  includeInputInList?: boolean;
  /**
   * The input value.
   */
  inputValue?: string;
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple?: boolean;
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback
   * @param {any} value
   */
  onChange?: (event: React.ChangeEvent<{}>, value: any) => void;
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose?: (event: React.ChangeEvent<{}>) => void;
  /**
   * Callback fired when the input value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {string} value
   */
  onInputChange?: (event: React.ChangeEvent<{}>, value: any) => void;
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen?: (event: React.ChangeEvent<{}>) => void;
  /**
   * Control the popup` open state.
   */
  open?: boolean;
  /**
   * Array of options.
   */
  options?: any[];
  /**
   * The value of the autocomplete.
   *
   * The value must have reference equality with the option in order to be selected.
   * You can customize the equality behavior with the `getOptionSelected` prop.
   */
  value?: any;
}

export default function useAutocomplete(
  props: UseAutocompleteProps,
): {
  getRootProps: () => {};
  getInputProps: () => {};
  getInputLabelProps: () => {};
  getClearProps: () => {};
  getPopupIndicatorProps: () => {};
  getTagProps: ({ index }: { index: number }) => {};
  getListboxProps: () => {};
  getOptionProps: ({ option, index }: { option: any; index: number }) => {};
  id: string;
  inputValue: string;
  value: any;
  dirty: boolean;
  popupOpen: boolean;
  focused: boolean;
  anchorEl: null | HTMLElement;
  setAnchorEl: () => void;
  focusedTag: number;
  groupedOptions: any[];
};
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:umd": "node packages/material-ui/test/umd/run.js",
40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
41:    "test:watch": "yarn test:unit --watch",
42:    "typescript": "lerna run typescript --parallel"
65:    "@types/mocha": "^5.2.7",
100:    "eslint-plugin-mocha": "^6.1.1",
112:    "karma-mocha": "^1.3.0",
113:    "karma-mocha-reporter": "^2.2.5",
117:    "mocha": "^6.2.0",
137:    "typescript": "3.2.4",
138:    "typescript-to-proptypes": "^1.4.0",

~~~

#### 2. bash

~~~
cd /testbed; grep -rn -B3 -A12 "onInputChange" packages/material-ui-lab/src/Autocomplete/ docs/pages/api/autocomplete.md docs/src/pages/components/autocomplete | head -400; ls packages/material-ui-lab/src/Autocomplete packages/material-ui-lab/src/useAutocomplete; git log --oneline -15 -- packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-248-    noOptionsText = 'No options',
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-249-    onChange,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-250-    onClose,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:251:    onInputChange,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-252-    onOpen,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-253-    open,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-254-    openText = 'Open',
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-255-    options = [],
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-256-    PaperComponent = Paper,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-257-    PopperComponent: PopperComponentProp = Popper,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-258-    popupIcon = <ArrowDropDownIcon />,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-259-    renderGroup: renderGroupProp,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-260-    renderInput,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-261-    renderOption: renderOptionProp,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-262-    renderTags,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-263-    size = 'medium',
--
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-624-   * @param {object} event The event source of the callback.
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-625-   * @param {string} value
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-626-   */
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:627:  onInputChange: PropTypes.func,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-628-  /**
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-629-   * Callback fired when the popup requests to be opened.
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-630-   * Use in controlled mode (see open).
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-631-   *
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-632-   * @param {object} event The event source of the callback.
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-633-   */
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-634-  onOpen: PropTypes.func,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-635-  /**
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-636-   * Control the popup` open state.
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-637-   */
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-638-  open: PropTypes.bool,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js-639-  /**
--
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-673-        return (
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-674-          <Autocomplete
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-675-            inputValue=""
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:676:            onInputChange={handleInputChange}
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-677-            renderInput={params => <TextField {...params} autoFocus />}
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-678-          />
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-679-        );
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-680-      }
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-681-
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-682-      render(<MyComponent />);
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-683-
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-684-      expect(handleChange.callCount).to.equal(0);
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-685-      fireEvent.change(document.activeElement, { target: { value: 'a' } });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-686-      expect(handleChange.callCount).to.equal(1);
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-687-      expect(handleChange.args[0][0]).to.equal('a');
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js-688-      expect(document.activeElement.value).to.equal('');
--
docs/pages/api/autocomplete.md-57-| <span class="prop-name">noOptionsText</span> | <span class="prop-type">node</span> | <span class="prop-default">'No options'</span> | Text to display when there are no options.<br>For localization purposes, you can use the provided [translations](/guides/localization/). |
docs/pages/api/autocomplete.md-58-| <span class="prop-name">onChange</span> | <span class="prop-type">func</span> |  | Callback fired when the value changes.<br><br>**Signature:**<br>`function(event: object, value: any) => void`<br>*event:* The event source of the callback<br>*value:* null |
docs/pages/api/autocomplete.md-59-| <span class="prop-name">onClose</span> | <span class="prop-type">func</span> |  | Callback fired when the popup requests to be closed. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback. |
docs/pages/api/autocomplete.md:60:| <span class="prop-name">onInputChange</span> | <span class="prop-type">func</span> |  | Callback fired when the input value changes.<br><br>**Signature:**<br>`function(event: object, value: string) => void`<br>*event:* The event source of the callback.<br>*value:* null |
docs/pages/api/autocomplete.md-61-| <span class="prop-name">onOpen</span> | <span class="prop-type">func</span> |  | Callback fired when the popup requests to be opened. Use in controlled mode (see open).<br><br>**Signature:**<br>`function(event: object) => void`<br>*event:* The event source of the callback. |
docs/pages/api/autocomplete.md-62-| <span class="prop-name">open</span> | <span class="prop-type">bool</span> |  | Control the popup` open state. |
docs/pages/api/autocomplete.md-63-| <span class="prop-name">openText</span> | <span class="prop-type">string</span> | <span class="prop-default">'Open'</span> | Override the default text for the *open popup* icon button.<br>For localization purposes, you can use the provided [translations](/guides/localization/). |
docs/pages/api/autocomplete.md-64-| <span class="prop-name">options</span> | <span class="prop-type">array</span> | <span class="prop-default">[]</span> | Array of options. |
docs/pages/api/autocomplete.md-65-| <span class="prop-name">PaperComponent</span> | <span class="prop-type">elementType</span> | <span class="prop-default">Paper</span> | The component used to render the body of the popup. |
docs/pages/api/autocomplete.md-66-| <span class="prop-name">PopperComponent</span> | <span class="prop-type">elementType</span> | <span class="prop-default">Popper</span> | The component used to position the popup. |
docs/pages/api/autocomplete.md-67-| <span class="prop-name">popupIcon</span> | <span class="prop-type">node</span> | <span class="prop-default">&lt;ArrowDropDownIcon /></span> | The icon to display in place of the default popup icon. |
docs/pages/api/autocomplete.md-68-| <span class="prop-name">renderGroup</span> | <span class="prop-type">func</span> |  | Render the group.<br><br>**Signature:**<br>`function(option: any) => ReactNode`<br>*option:* The group to render. |
docs/pages/api/autocomplete.md-69-| <span class="prop-name required">renderInput&nbsp;*</span> | <span class="prop-type">func</span> |  | Render the input.<br><br>**Signature:**<br>`function(params: object) => ReactNode`<br>*params:* null |
docs/pages/api/autocomplete.md-70-| <span class="prop-name">renderOption</span> | <span class="prop-type">func</span> |  | Render the option, use `getOptionLabel` by default.<br><br>**Signature:**<br>`function(option: any, state: object) => ReactNode`<br>*option:* The option to render.<br>*state:* The state of the component. |
docs/pages/api/autocomplete.md-71-| <span class="prop-name">renderTags</span> | <span class="prop-type">func</span> |  | Render the selected value.<br><br>**Signature:**<br>`function(value: any, getTagProps: function) => ReactNode`<br>*value:* The `value` provided to the component.<br>*getTagProps:* A tag props getter. |
docs/pages/api/autocomplete.md-72-| <span class="prop-name">size</span> | <span class="prop-type">'medium'<br>&#124;&nbsp;'small'</span> | <span class="prop-default">'medium'</span> | The size of the autocomplete. |
packages/material-ui-lab/src/Autocomplete:
Autocomplete.d.ts
Autocomplete.js
Autocomplete.test.js
index.d.ts
index.js

packages/material-ui-lab/src/useAutocomplete:
index.d.ts
index.js
useAutocomplete.d.ts
useAutocomplete.js
f196f948d [Autocomplete] Fix double change event issue (#18786)
8ba328313 [Autocomplete] Add getOptionSelected prop (#18695)
b2c5e2d86 [Autocomplete] Prevent tag overflow (#18662)
78a042432 [Autocomplete] Add size prop (#18624)
ac5c1c1d0 [test] Assert accessible name (#18609)
4c6fd4132 [Autocomplete] Fix selecting undefined on updated options (#18611)
2c41ac930 [Rating] Improve mobile support (#18603)
84ac5d1c0 [l10n] Add svSE translations (Swedish) (#18591)
69d36bb73 [Autocomplete] Fix CSS specificity issue (#18578)
98ccb4ee4 [Autocomplete] Only call .focus() when necessary (#18584)
73a599a81 [Autocomplete] Only trigger onInputChange when the value changes (#18571)
4fc3f453f [Autocomplete] Show loading text when there are no options (#18570)
f6a9ea17d [Autocomplete] Improve icons display (#18520)
8dc0be9bf [core] Export everything from the second level (#18306)
a186ae341 [Autocomplete] Document value equality check (#18516)

~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
import React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { spy } from 'sinon';
import { createClientRender, fireEvent } from 'test/utils/createClientRender';
import Autocomplete from './Autocomplete';
import TextField from '@material-ui/core/TextField';

describe('<Autocomplete />', () => {
  let mount;
  let classes;
  const render = createClientRender({ strict: true });

  before(() => {
    classes = getClasses(<Autocomplete renderInput={() => null} />);
    mount = createMount({ strict: true });
  });

  describeConformance(<Autocomplete renderInput={() => null} />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'div',
    after: () => mount.cleanUp(),
  }));

  describe('combobox', () => {
    it('should clear the input when blur', () => {
      const { container } = render(
        <Autocomplete renderInput={params => <TextField {...params} />} />,
      );
      const input = container.querySelector('input');
      input.focus();
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      expect(input.value).to.equal('a');
      document.activeElement.blur();
      expect(input.value).to.equal('');
    });
  });

  describe('multiple', () => {
    it('should not crash', () => {
      const { container } = render(
        <Autocomplete renderInput={params => <TextField {...params} />} multiple />,
      );
      const input = container.querySelector('input');
      input.focus();
      document.activeElement.blur();
      input.focus();
    });

    it('should remove the last option', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      const { container } = render(
        <Autocomplete
          defaultValue={options}
          options={options}
          onChange={handleChange}
          renderInput={params => <TextField {...params} />}
          multiple
        />,
      );
      fireEvent.click(container.querySelectorAll('svg[data-mui-test="CancelIcon"]')[1]);
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal([options[0]]);
    });

    it('navigates between different tags', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      const { getByRole } = render(
        <Autocomplete
          defaultValue={options}
          options={options}
          onChange={handleChange}
          renderInput={params => <TextField {...params} autoFocus />}
          multiple
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowLeft' });
      expect(document.activeElement).to.have.text('two');
      fireEvent.keyDown(document.activeElement, { key: 'ArrowLeft' });
      expect(document.activeElement).to.have.text('one');
      fireEvent.keyDown(document.activeElement, { key: 'Backspace' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal([options[1]]);
      expect(document.activeElement).to.equal(getByRole('textbox'));
    });
  });

  describe('WAI-ARIA conforming markup', () => {
    specify('when closed', () => {
      const { getAllByRole, getByRole, queryByRole } = render(
        <Autocomplete renderInput={params => <TextField {...params} />} />,
      );

      const combobox = getByRole('combobox');
      expect(combobox).to.have.attribute('aria-expanded', 'false');
      // reflected aria-haspopup is `listbox`
      // this assertion can fail if the value is `listbox`
      expect(combobox).not.to.have.attribute('aria-haspopup');

      const textbox = getByRole('textbox');
      expect(combobox).to.contain(textbox);
      // reflected aria-multiline has to be false i.e. not present or false
      expect(textbox).not.to.have.attribute('aria-multiline');
      expect(textbox).to.have.attribute('aria-autocomplete', 'list');
      expect(textbox, 'no option is focused when openened').not.to.have.attribute(
        'aria-activedescendant',
      );

      // listbox is not only inaccessible but not in the DOM
      const listbox = queryByRole('listbox', { hidden: true });
      expect(listbox).to.be.null;

      const buttons = getAllByRole('button');
      expect(buttons).to.have.length(2);
      expect(buttons[0]).to.have.accessibleName('Clear');
      expect(buttons[0]).to.have.attribute('title', 'Clear');
      expect(buttons[1]).to.have.accessibleName('Open');
      expect(buttons[1]).to.have.attribute('title', 'Open');
      buttons.forEach(button => {
        expect(button, 'button is not in tab order').to.have.property('tabIndex', -1);
      });
    });

    specify('when open', () => {
      const { getAllByRole, getByRole } = render(
        <Autocomplete
          open
          options={['one', 'two']}
          renderInput={params => <TextField {...params} />}
        />,
      );

      const combobox = getByRole('combobox');
      expect(combobox).to.have.attribute('aria-expanded', 'true');

      const textbox = getByRole('textbox');

      const listbox = getByRole('listbox');
      expect(combobox, 'combobox owns listbox').to.have.attribute(
        'aria-owns',
        listbox.getAttribute('id'),
      );
      expect(textbox).to.have.attribute('aria-controls', listbox.getAttribute('id'));
      expect(textbox, 'no option is focused when openened').not.to.have.attribute(
        'aria-activedescendant',
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(2);
      options.forEach(option => {
        expect(listbox).to.contain(option);
      });

      const buttons = getAllByRole('button');
      expect(buttons).to.have.length(2);
      expect(buttons[0]).to.have.accessibleName('Clear');
      expect(buttons
...[9992 characters omitted]...
box).to.have.attribute(
          'aria-activedescendant',
          options[options.length - 1].getAttribute('id'),
        );
      });
    });

    describe('prop: disabled', () => {
      it('should disable the input', () => {
        const { container } = render(
          <Autocomplete
            disabled
            options={['one', 'two', 'three']}
            renderInput={params => <TextField {...params} />}
          />,
        );
        expect(container.querySelector('input').disabled).to.be.true;
      });

      it('should disable the popup button', () => {
        const { queryByTitle } = render(
          <Autocomplete
            disabled
            options={['one', 'two', 'three']}
            renderInput={params => <TextField {...params} />}
          />,
        );
        expect(queryByTitle('Open').disabled).to.be.true;
      });

      it('should not render the clear button', () => {
        const { queryByTitle } = render(
          <Autocomplete
            disabled
            options={['one', 'two', 'three']}
            renderInput={params => <TextField {...params} />}
          />,
        );
        expect(queryByTitle('Clear')).to.be.null;
      });
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('warn if getOptionLabel do not return a string', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          freeSolo
          onChange={handleChange}
          options={[{ name: 'one' }, { name: 'two ' }]}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('a');
      expect(consoleErrorMock.callCount()).to.equal(2); // strict mode renders twice
      expect(consoleErrorMock.args()[0][0]).to.include(
        'For the input option: "a", `getOptionLabel` returns: undefined',
      );
    });
  });

  describe('prop: options', () => {
    it('should keep focus on selected option and not reset to top option when options updated', () => {
      const { getByRole, setProps } = render(
        <Autocomplete
          options={['one', 'two']}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      const listbox = getByRole('listbox');
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' }); // goes to 'one'
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' }); // goes to 'two'

      function checkHighlightIs(expected) {
        expect(listbox.querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('two');

      // three option is added and autocomplete re-renders, two should still be highlighted
      setProps({ options: ['one', 'two', 'three'] });
      checkHighlightIs('two');

      // user presses down, three should be highlighted
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      checkHighlightIs('three');
    });

    it('should not select undefined ', () => {
      const handleChange = spy();
      const { container, getByRole } = render(
        <Autocomplete
          onChange={handleChange}
          options={['one', 'two']}
          renderInput={params => <TextField {...params} />}
        />,
      );
      const input = container.querySelector('input');
      fireEvent.click(input);

      const listbox = getByRole('listbox');
      const firstItem = listbox.querySelector('li');
      fireEvent.click(firstItem);

      expect(handleChange.args[0][1]).to.equal('one');
    });
  });

  describe('enter', () => {
    it('select a single value when enter is pressed', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          onChange={handleChange}
          options={['one', 'two']}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('one');
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
    });

    it('select multiple value when enter is pressed', () => {
      const handleChange = spy();
      const options = [{ name: 'one' }, { name: 'two ' }];
      render(
        <Autocomplete
          multiple
          onChange={handleChange}
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal([options[0]]);
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
    });
  });

  describe('prop: autoComplete', () => {
    it('add a completion string', () => {
      render(
        <Autocomplete
          autoComplete
          options={['one', 'two']}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'O' } });
      expect(document.activeElement.value).to.equal('O');
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      expect(document.activeElement.value).to.equal('one');
      expect(document.activeElement.selectionStart).to.equal(1);
      expect(document.activeElement.selectionEnd).to.equal(3);
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(document.activeElement.value).to.equal('one');
      expect(document.activeElement.selectionStart).to.equal(3);
      expect(document.activeElement.selectionEnd).to.equal(3);
    });
  });

  describe('click input', () => {
    it('toggles if empty', () => {
      const { getByRole } = render(
        <Autocomplete options={['one', 'two']} renderInput={params => <TextField {...params} />} />,
      );
      const textbox = getByRole('textbox');
      const combobox = getByRole('combobox');
      expect(combobox).to.have.attribute('aria-expanded', 'false');
      fireEvent.mouseDown(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'true');
      fireEvent.mouseDown(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'false');
    });

    it('selects all the first time', () => {
      const { getByRole } = render(
        <Autocomplete
          value="one"
          options={['one', 'two']}
          renderInput={params => <TextField {...params} />}
        />,
      );
      const textbox = getByRole('textbox');
      fireEvent.click(textbox);
      expect(textbox.selectionStart).to.equal(0);
      expect(textbox.selectionEnd).to.equal(3);
    });
  });

  describe('controlled input', () => {
    it('controls the input value', () => {
      const handleChange = spy();
      function MyComponent() {
        const [, setInputValue] = React.useState('');
        const handleInputChange = (event, value) => {
          handleChange(value);
          setInputValue(value);
        };
        return (
          <Autocomplete
            inputValue=""
            onInputChange={handleInputChange}
            renderInput={params => <TextField {...params} autoFocus />}
          />
        );
      }

      render(<MyComponent />);

      expect(handleChange.callCount).to.equal(0);
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][0]).to.equal('a');
      expect(document.activeElement.value).to.equal('');
    });
  });

  describe('prop: filterOptions', () => {
    it('should ignore object keys by default', () => {
      const { queryAllByRole } = render(
        <Autocomplete
          options={[
            {
              value: 'one',
              label: 'One',
            },
            {
              value: 'two',
              label: 'Two',
            },
          ]}
          getOptionLabel={option => option.label}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      let options;
      options = queryAllByRole('option');
      expect(options.length).to.equal(2);

      fireEvent.change(document.activeElement, { target: { value: 'value' } });
      options = queryAllByRole('option');
      expect(options.length).to.equal(0);

      fireEvent.change(document.activeElement, { target: { value: 'one' } });
      options = queryAllByRole('option');
      expect(options.length).to.equal(1);
    });
  });

  describe('prop: freeSolo', () => {
    it('pressing twice enter should not call onChange listener twice', () => {
      const handleChange = spy();
      const options = [{ name: 'foo' }];
      render(
        <Autocomplete
          freeSolo
          onChange={handleChange}
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal(options[0]);
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
    });
  });
});

~~~

#### 4. bash

~~~
cd /testbed; sed -n 178,480p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
    return !isControlled ? defaultValue || (multiple ? [] : null) : null;
  });
  const value = isControlled ? valueProp : valueState;

  const { current: isInputValueControlled } = React.useRef(inputValueProp != null);
  const [inputValueState, setInputValue] = React.useState('');
  const inputValue = isInputValueControlled ? inputValueProp : inputValueState;

  const [focused, setFocused] = React.useState(false);

  const resetInputValue = useEventCallback((event, newValue) => {
    let newInputValue;
    if (multiple) {
      newInputValue = '';
    } else if (newValue == null) {
      newInputValue = '';
    } else {
      const optionLabel = getOptionLabel(newValue);

      if (process.env.NODE_ENV !== 'production') {
        if (typeof optionLabel !== 'string') {
          console.error(
            [
              'Material-UI: the `getOptionLabel` method of useAutocomplete do not handle the options correctly.',
              `The component expect a string but received ${typeof optionLabel}.`,
              `For the input option: ${JSON.stringify(
                newValue,
              )}, \`getOptionLabel\` returns: ${newInputValue}.`,
            ].join('\n'),
          );
        }
      }

      newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
    }

    if (inputValue === newInputValue) {
      return;
    }

    setInputValue(newInputValue);

    if (onInputChange) {
      onInputChange(event, newInputValue);
    }
  });

  React.useEffect(() => {
    resetInputValue(null, value);
  }, [value, resetInputValue]);

  const { current: isOpenControlled } = React.useRef(openProp != null);
  const [openState, setOpenState] = React.useState(false);
  const open = isOpenControlled ? openProp : openState;

  const inputValueFilter =
    !multiple && value && inputValue === getOptionLabel(value) ? '' : inputValue;

  let popupOpen = open;

  const filteredOptions = popupOpen
    ? filterOptions(
        options.filter(option => {
          if (
            filterSelectedOptions &&
            (multiple ? value : [value]).some(
              value2 => value2 !== null && getOptionSelected(option, value2),
            )
          ) {
            return false;
          }
          return true;
        }),
        { inputValue: inputValueFilter },
      )
    : [];

  popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;

  const focusTag = useEventCallback(tagToFocus => {
    if (tagToFocus === -1) {
      inputRef.current.focus();
    } else {
      anchorEl.querySelector(`[data-tag-index="${tagToFocus}"]`).focus();
    }
  });

  // Ensure the focusedTag is never inconsistent
  React.useEffect(() => {
    if (multiple && focusedTag > value.length - 1) {
      setFocusedTag(-1);
      focusTag(-1);
    }
  }, [value, multiple, focusedTag, focusTag]);

  function validOptionIndex(index, direction) {
    if (!listboxRef.current || index === -1) {
      return -1;
    }

    let nextFocus = index;

    while (true) {
      // Out of range
      if (
        (direction === 'next' && nextFocus === filteredOptions.length) ||
        (direction === 'previous' && nextFocus === -1)
      ) {
        return -1;
      }

      const option = listboxRef.current.querySelector(`[data-option-index="${nextFocus}"]`);

      // Same logic as MenuList.js
      if (
        option &&
        (!option.hasAttribute('tabindex') ||
          option.disabled ||
          option.getAttribute('aria-disabled') === 'true')
      ) {
        nextFocus += direction === 'next' ? 1 : -1;
      } else {
        return nextFocus;
      }
    }
  }

  const changeHighlightedIndex = (diff, direction) => {
    if (!popupOpen) {
      return;
    }

    const getNextIndex = () => {
      const maxIndex = filteredOptions.length - 1;

      if (diff === 'reset') {
        return defaultHighlighted;
      }

      if (diff === 'start') {
        return 0;
      }

      if (diff === 'end') {
        return maxIndex;
      }

      const newIndex = highlightedIndexRef.current + diff;

      if (newIndex < 0) {
        if (newIndex === -1 && includeInputInList) {
          return -1;
        }

        if ((disableListWrap && highlightedIndexRef.current !== -1) || Math.abs(diff) > 1) {
          return 0;
        }

        return maxIndex;
      }

      if (newIndex > maxIndex) {
        if (newIndex === maxIndex + 1 && includeInputInList) {
          return -1;
        }

        if (disableListWrap || Math.abs(diff) > 1) {
          return maxIndex;
        }

        return 0;
      }

      return newIndex;
    };

    const nextIndex = validOptionIndex(getNextIndex(), direction);
    setHighlightedIndex(nextIndex);
    selectedIndexRef.current = nextIndex;

    if (autoComplete && diff !== 'reset') {
      if (nextIndex === -1) {
        inputRef.current.value = inputValue;
      } else {
        const option = getOptionLabel(filteredOptions[nextIndex]);
        inputRef.current.value = option;

        // The portion of the selected suggestion that has not been typed by the user,
        // a completion string, appears inline after the input cursor in the textbox.
        const index = option.toLowerCase().indexOf(inputValue.toLowerCase());
        if (index === 0 && inputValue.length > 0) {
          inputRef.current.setSelectionRange(inputValue.length, option.length);
        }
      }
    }
  };

  React.useEffect(() => {
    changeHighlightedIndex('reset', 'next');
  }, [inputValue]); // eslint-disable-line react-hooks/exhaustive-deps

  const handleOpen = event => {
    if (open) {
      return;
    }

    if (onOpen) {
      onOpen(event);
    }
    if (!isOpenControlled) {
      setOpenState(true);
    }
  };

  const handleClose = event => {
    if (!open) {
      return;
    }

    if (onClose) {
      onClose(event);
    }
    if (!isOpenControlled) {
      setOpenState(false);
    }
  };

  const handleValue = (event, newValue) => {
    if (value === newValue) {
      return;
    }

    if (onChange) {
      onChange(event, newValue);
    }
    if (!isControlled) {
      setValue(newValue);
    }
  };

  const selectNewValue = (event, newValue) => {
    if (multiple) {
      const item = newValue;
      newValue = Array.isArray(value) ? [...value] : [];

      let itemIndex = -1;
      // To replace with .findIndex() once we stop IE 11 support.
      for (let i = 0; i < newValue.length; i += 1) {
        if (getOptionSelected(item, newValue[i])) {
          itemIndex = i;
        }
      }

      if (itemIndex === -1) {
        newValue.push(item);
      } else {
        newValue.splice(itemIndex, 1);
      }
    }
    handleValue(event, newValue);
    if (!disableCloseOnSelect) {
      handleClose(event);
    }

    resetInputValue(event, newValue);

    selectedIndexRef.current = -1;
  };

  function validTagIndex(index, direction) {
    if (index === -1) {
      return -1;
    }

    let nextFocus = index;

    while (true) {
      // Out of range
      if (
        (direction === 'next' && nextFocus === value.length) ||
        (direction === 'previous' && nextFocus === -1)
      ) {
        return -1;
      }

      const option = anchorEl.querySelector(`[data-tag-index="${nextFocus}"]`);

      // Same logic as MenuList.js
      if (
        option &&
        (!option.hasAttribute('tabindex') ||
          option.disabled ||
          option.getAttribute('aria-disabled') === 'true')
      ) {
        nextFocus += direction === 'next' ? 1 : -1;
      } else {
        return nextFocus;
      }
    }
  }

  const handleFocusTag = (event, direction) => {
    if (!multiple) {

~~~

#### 5. bash

~~~
cd /testbed; sed -n 480,860p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
    if (!multiple) {
      return;
    }

    handleClose(event);

    let nextTag = focusedTag;

    if (focusedTag === -1) {
      if (inputValue === '' && direction === 'previous') {
        nextTag = value.length - 1;
      }
    } else {
      nextTag += direction === 'next' ? 1 : -1;

      if (nextTag < 0) {
        nextTag = 0;
      }

      if (nextTag === value.length) {
        nextTag = -1;
      }
    }

    nextTag = validTagIndex(nextTag, direction);

    setFocusedTag(nextTag);
    focusTag(nextTag);
  };

  const handleClear = event => {
    handleValue(event, multiple ? [] : null);
    if (disableOpenOnFocus) {
      handleClose();
    }
    setInputValue('');
  };

  const handleKeyDown = event => {
    if (focusedTag !== -1 && ['ArrowLeft', 'ArrowRight'].indexOf(event.key) === -1) {
      setFocusedTag(-1);
      focusTag(-1);
    }

    switch (event.key) {
      case 'Home':
        if (popupOpen) {
          // Prevent scroll of the page
          event.preventDefault();
          changeHighlightedIndex('start', 'next');
        }
        break;
      case 'End':
        if (popupOpen) {
          // Prevent scroll of the page
          event.preventDefault();
          changeHighlightedIndex('end', 'previous');
        }
        break;
      case 'PageUp':
        // Prevent scroll of the page
        event.preventDefault();
        changeHighlightedIndex(-pageSize, 'previous');
        handleOpen(event);
        break;
      case 'PageDown':
        // Prevent scroll of the page
        event.preventDefault();
        changeHighlightedIndex(pageSize, 'next');
        handleOpen(event);
        break;
      case 'ArrowDown':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex(1, 'next');
        handleOpen(event);
        break;
      case 'ArrowUp':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex(-1, 'previous');
        handleOpen(event);
        break;
      case 'ArrowLeft':
        handleFocusTag(event, 'previous');
        break;
      case 'ArrowRight':
        handleFocusTag(event, 'next');
        break;
      case 'Enter':
        if (highlightedIndexRef.current !== -1 && popupOpen) {
          // We don't want to validate the form.
          event.preventDefault();
          selectNewValue(event, filteredOptions[highlightedIndexRef.current]);

          // Move the selection to the end.
          if (autoComplete) {
            inputRef.current.setSelectionRange(
              inputRef.current.value.length,
              inputRef.current.value.length,
            );
          }
        } else if (freeSolo && inputValueFilter !== '') {
          selectNewValue(event, inputValue);
        }
        break;
      case 'Escape':
        if (popupOpen) {
          // Avoid Opera to exit fullscreen mode.
          event.preventDefault();
          // Avoid the Modal to handle the event.
          event.stopPropagation();
          handleClose(event);
        } else if (clearOnEscape && inputValue !== '') {
          // Avoid Opera to exit fullscreen mode.
          event.preventDefault();
          // Avoid the Modal to handle the event.
          event.stopPropagation();
          handleClear(event);
        }
        break;
      case 'Backspace':
        if (multiple && inputValue === '' && value.length > 0) {
          const index = focusedTag === -1 ? value.length - 1 : focusedTag;
          const newValue = [...value];
          newValue.splice(index, 1);
          handleValue(event, newValue);
        }
        break;
      default:
    }
  };

  const handleFocus = event => {
    setFocused(true);

    if (!disableOpenOnFocus) {
      handleOpen(event);
    }
  };

  const handleBlur = event => {
    setFocused(false);
    firstFocus.current = true;

    if (debug && inputValue !== '') {
      return;
    }

    if (autoSelect && selectedIndexRef.current !== -1) {
      handleValue(event, filteredOptions[selectedIndexRef.current]);
    } else if (!freeSolo) {
      resetInputValue(event, value);
    }

    handleClose(event);
  };

  const handleInputChange = event => {
    const newValue = event.target.value;

    if (newValue === '') {
      if (disableOpenOnFocus) {
        handleClose(event);
      }

      if (!disableClearable && !multiple) {
        handleValue(event, null);
      }
    } else {
      handleOpen(event);
    }

    if (inputValue === newValue) {
      return;
    }

    setInputValue(newValue);

    if (onInputChange) {
      onInputChange(event, newValue);
    }
  };

  const handleOptionMouseOver = event => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    setHighlightedIndex(index, 'mouse');
  };

  const handleOptionClick = event => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    selectNewValue(event, filteredOptions[index]);
  };

  const handleTagDelete = index => event => {
    const newValue = [...value];
    newValue.splice(index, 1);
    handleValue(event, newValue);
  };

  const handleListboxRef = useEventCallback(node => {
    setRef(listboxRef, node);

    if (!node) {
      return;
    }

    // Restore the focus to the correct option.
    setHighlightedIndex(highlightedIndexRef.current);
  });

  const handlePopupIndicator = event => {
    inputRef.current.focus();

    if (open) {
      handleClose(event);
    } else {
      handleOpen(event);
    }
  };

  const handleMouseDown = event => {
    if (event.target.nodeName !== 'INPUT') {
      // Prevent blur
      event.preventDefault();
    }
  };

  const handleClick = () => {
    if (
      firstFocus.current &&
      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0
    ) {
      inputRef.current.focus();
      inputRef.current.select();
    }

    firstFocus.current = false;
  };

  const handleInputMouseDown = event => {
    if (inputValue === '' && (!disableOpenOnFocus || inputRef.current === document.activeElement)) {
      handlePopupIndicator(event);
    }
  };

  let dirty = freeSolo && inputValue.length > 0;
  dirty = dirty || (multiple ? value.length > 0 : value !== null);

  let groupedOptions = filteredOptions;
  if (groupBy) {
    groupedOptions = filteredOptions.reduce((acc, option, index) => {
      const key = groupBy(option);

      if (acc.length > 0 && acc[acc.length - 1].key === key) {
        acc[acc.length - 1].options.push(option);
      } else {
        acc.push({
          key,
          index,
          options: [option],
        });
      }

      return acc;
    }, []);
  }

  return {
    getRootProps: () => ({
      'aria-owns': popupOpen ? `${id}-popup` : null,
      role: 'combobox',
      'aria-expanded': popupOpen,
      onKeyDown: handleKeyDown,
      onMouseDown: handleMouseDown,
      onClick: handleClick,
    }),
    getInputLabelProps: () => ({
      id: `${id}-label`,
      htmlFor: id,
    }),
    getInputProps: () => ({
      id,
      value: inputValue,
      onBlur: handleBlur,
      onFocus: handleFocus,
      onChange: handleInputChange,
      onMouseDown: handleInputMouseDown,
      // if open then this is handled imperativeley so don't let react override
      // only have an opinion about this when closed
      'aria-activedescendant': popupOpen ? '' : null,
      'aria-autocomplete': autoComplete ? 'both' : 'list',
      'aria-controls': popupOpen ? `${id}-popup` : null,
      // Disable browser's suggestion that might overlap with the popup.
      // Handle autocomplete but not autofill.
      autoComplete: 'off',
      ref: inputRef,
      autoCapitalize: 'none',
      spellCheck: 'false',
    }),
    getClearProps: () => ({
      tabIndex: -1,
      onClick: handleClear,
    }),
    getPopupIndicatorProps: () => ({
      tabIndex: -1,
      onClick: handlePopupIndicator,
    }),
    getTagProps: ({ index }) => ({
      key: index,
      'data-tag-index': index,
      tabIndex: -1,
      onDelete: handleTagDelete(index),
    }),
    getListboxProps: () => ({
      role: 'listbox',
      id: `${id}-popup`,
      'aria-labelledby': `${id}-label`,
      ref: handleListboxRef,
      onMouseDown: event => {
        // Prevent blur
        event.preventDefault();
      },
    }),
    getOptionProps: ({ index, option }) => {
      const selected = (multiple ? value : [value]).some(
        value2 => value2 != null && getOptionSelected(option, value2),
      );
      const disabled = getOptionDisabled ? getOptionDisabled(option) : false;

      return {
        key: index,
        tabIndex: -1,
        role: 'option',
        id: `${id}-option-${index}`,
        onMouseOver: handleOptionMouseOver,
        onClick: handleOptionClick,
        'data-option-index': index,
        'aria-disabled': disabled,
        'aria-selected': selected,
      };
    },
    id,
    inputValue,
    value,
    dirty,
    popupOpen,
    focused: focused || focusedTag !== -1,
    anchorEl,
    setAnchorEl,
    focusedTag,
    groupedOptions,
  };
}

useAutocomplete.propTypes = {
  /**
   * If `true`, the portion of the selected suggestion that has not been typed by the user,
   * known as the completion string, appears inline after the input cursor in the textbox.
   * The inline completion string is visually highlighted and has a selected state.
   */
  autoComplete: PropTypes.bool,
  /**
   * If `true`, the first option is automatically highlighted.
   */
  autoHighlight: PropTypes.bool,
  /**
   * If `true`, the selected option becomes the value of the input
   * when the Autocomplete loses focus unless the user chooses
   * a different option or changes the character string in the input.
   */
  autoSelect: PropTypes.bool,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,

~~~

#### 6. bash

~~~
cd /testbed; git show 73a599a81 f196f948d | head -250; grep -rln "Autocomplete" docs/src/pages; cat docs/src/pages/components/autocomplete/GoogleMaps.tsx; sed -n 590,680p packages/material-ui-lab/src/Autocomplete/Autocomplete.js; grep -rn "reason" packages/*/src docs/src/pages --include=*.d.ts --include=*.js | head -30
~~~

**Result 6**

~~~
exit code 0, 0.5s
commit 73a599a8136535af8b58909398716737b3b51d84
Author: [author removed]
Date:   Tue Nov 26 08:26:52 2019 -0300

    [Autocomplete] Only trigger onInputChange when the value changes (#18571)

diff --git a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
index a53d7bfbf..fee476af9 100644
--- a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
+++ b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
@@ -650,11 +650,10 @@ describe('<Autocomplete />', () => {
       const { getByRole } = render(<MyComponent />);

       const textbox = getByRole('textbox');
-      expect(handleChange.callCount).to.equal(1);
-      expect(handleChange.args[0][0]).to.equal('');
+      expect(handleChange.callCount).to.equal(0);
       fireEvent.change(textbox, { target: { value: 'a' } });
-      expect(handleChange.callCount).to.equal(2);
-      expect(handleChange.args[1][0]).to.equal('a');
+      expect(handleChange.callCount).to.equal(1);
+      expect(handleChange.args[0][0]).to.equal('a');
       expect(textbox.value).to.equal('');
     });
   });
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index f833a0c0c..cc44ea60a 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -210,6 +210,10 @@ export default function useAutocomplete(props) {
       newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
     }

+    if (inputValue === newInputValue) {
+      return;
+    }
+
     setInputValue(newInputValue);

     if (onInputChange) {
@@ -635,6 +639,10 @@ export default function useAutocomplete(props) {
       handleOpen(event);
     }

+    if (inputValue === newValue) {
+      return;
+    }
+
     setInputValue(newValue);

     if (onInputChange) {

commit f196f948db7798a942afeaa42714d52f7faba768
Author: [author removed]
Date:   Wed Dec 11 07:26:58 2019 -0500

    [Autocomplete] Fix double change event issue (#18786)

diff --git a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
index 457b1095a..3411cdcbf 100644
--- a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
+++ b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
@@ -720,4 +720,26 @@ describe('<Autocomplete />', () => {
       expect(options.length).to.equal(1);
     });
   });
+
+  describe('prop: freeSolo', () => {
+    it('pressing twice enter should not call onChange listener twice', () => {
+      const handleChange = spy();
+      const options = [{ name: 'foo' }];
+      render(
+        <Autocomplete
+          freeSolo
+          onChange={handleChange}
+          options={options}
+          getOptionLabel={option => option.name}
+          renderInput={params => <TextField {...params} autoFocus />}
+        />,
+      );
+      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
+      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
+      expect(handleChange.callCount).to.equal(1);
+      expect(handleChange.args[0][1]).to.deep.equal(options[0]);
+      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
+      expect(handleChange.callCount).to.equal(1);
+    });
+  });
 });
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index 95d714e81..38f9ee430 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -579,7 +579,7 @@ export default function useAutocomplete(props) {
               inputRef.current.value.length,
             );
           }
-        } else if (freeSolo && inputValue !== '') {
+        } else if (freeSolo && inputValueFilter !== '') {
           selectNewValue(event, inputValue);
         }
         break;
docs/src/pages/discover-more/roadmap/roadmap.md
docs/src/pages/guides/migration-v0x/migration-v0x-de.md
docs/src/pages/guides/migration-v0x/migration-v0x-ru.md
docs/src/pages/guides/migration-v0x/migration-v0x.md
docs/src/pages/guides/migration-v0x/migration-v0x-zh.md
docs/src/pages/guides/migration-v0x/migration-v0x-fr.md
docs/src/pages/guides/migration-v0x/migration-v0x-ja.md
docs/src/pages/guides/migration-v0x/migration-v0x-es.md
docs/src/pages/guides/localization/Locales.js
docs/src/pages/guides/localization/Locales.tsx
docs/src/pages/components/autocomplete/GitHubLabel.js
docs/src/pages/components/autocomplete/Virtualize.tsx
docs/src/pages/components/autocomplete/Tags.js
docs/src/pages/components/autocomplete/Asynchronous.js
docs/src/pages/components/autocomplete/autocomplete-pt.md
docs/src/pages/components/autocomplete/Playground.js
docs/src/pages/components/autocomplete/autocomplete-ja.md
docs/src/pages/components/autocomplete/Asynchronous.tsx
docs/src/pages/components/autocomplete/Filter.tsx
docs/src/pages/components/autocomplete/Grouped.js
docs/src/pages/components/autocomplete/GoogleMaps.tsx
docs/src/pages/components/autocomplete/autocomplete-fr.md
docs/src/pages/components/autocomplete/Grouped.tsx
docs/src/pages/components/autocomplete/FixedTags.js
docs/src/pages/components/autocomplete/Sizes.tsx
docs/src/pages/components/autocomplete/GitHubLabel.tsx
docs/src/pages/components/autocomplete/CheckboxesTags.tsx
docs/src/pages/components/autocomplete/UseAutocomplete.js
docs/src/pages/components/autocomplete/CountrySelect.js
docs/src/pages/components/autocomplete/Highlights.js
docs/src/pages/components/autocomplete/Sizes.js
docs/src/pages/components/autocomplete/ComboBox.tsx
docs/src/pages/components/autocomplete/DisabledOptions.tsx
docs/src/pages/components/autocomplete/autocomplete.md
docs/src/pages/components/autocomplete/ComboBox.js
doc
...[1380 characters omitted]...
ore/styles';
import parse from 'autosuggest-highlight/parse';
import throttle from 'lodash/throttle';

function loadScript(src: string, position: HTMLElement | null, id: string) {
  if (!position) {
    return;
  }

  const script = document.createElement('script');
  script.setAttribute('async', '');
  script.setAttribute('id', id);
  script.src = src;
  position.appendChild(script);
}

const autocompleteService = { current: null };

const useStyles = makeStyles(theme => ({
  icon: {
    color: theme.palette.text.secondary,
    marginRight: theme.spacing(2),
  },
}));

interface PlaceType {
  structured_formatting: {
    secondary_text: string;
    main_text_matched_substrings: [
      {
        offset: number;
        length: number;
      }
    ];
  };
}

export default function GoogleMaps() {
  const classes = useStyles();
  const [inputValue, setInputValue] = React.useState('');
  const [options, setOptions] = React.useState<PlaceType[]>([]);
  const loaded = React.useRef(false);

  if (typeof window !== 'undefined' && !loaded.current) {
    if (!document.querySelector('#google-maps')) {
      loadScript(
        'https://maps.googleapis.com/maps/api/js?key=AIzaSyBwRp1e12ec1vOTtGiA4fcCt2sCUS78UYc&libraries=places',
        document.querySelector('head'),
        'google-maps',
      );
    }

    loaded.current = true;
  }

  const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    setInputValue(event.target.value);
  };

  const fetch = React.useMemo(
    () =>
      throttle((input, callback) => {
        (autocompleteService.current as any).getPlacePredictions(input, callback);
      }, 200),
    [],
  );

  React.useEffect(() => {
    let active = true;

    if (!autocompleteService.current && (window as any).google) {
      autocompleteService.current = new (window as any).google.maps.places.AutocompleteService();
    }
    if (!autocompleteService.current) {
      return undefined;
    }

    if (inputValue === '') {
      setOptions([]);
      return undefined;
    }

    fetch({ input: inputValue }, (results?: PlaceType[]) => {
      if (active) {
        setOptions(results || []);
      }
    });

    return () => {
      active = false;
    };
  }, [inputValue, fetch]);

  return (
    <Autocomplete
      id="google-map-demo"
      style={{ width: 300 }}
      getOptionLabel={option => (typeof option === 'string' ? option : option.description)}
      filterOptions={x => x}
      options={options}
      autoComplete
      includeInputInList
      freeSolo
      disableOpenOnFocus
      renderInput={params => (
        <TextField
          {...params}
          label="Add a location"
          variant="outlined"
          fullWidth
          onChange={handleChange}
        />
      )}
      renderOption={option => {
        const matches = option.structured_formatting.main_text_matched_substrings;
        const parts = parse(
          option.structured_formatting.main_text,
          matches.map((match: any) => [match.offset, match.offset + match.length]),
        );

        return (
          <Grid container alignItems="center">
            <Grid item>
              <LocationOnIcon className={classes.icon} />
            </Grid>
            <Grid item xs>
              {parts.map((part, index) => (
                <span key={index} style={{ fontWeight: part.highlight ? 700 : 400 }}>
                  {part.text}
                </span>
              ))}
              <Typography variant="body2" color="textSecondary">
                {option.structured_formatting.secondary_text}
              </Typography>
            </Grid>
          </Grid>
        );
      }}
    />
  );
}
  loading: PropTypes.bool,
  /**
   * Text to display when in a loading state.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  loadingText: PropTypes.node,
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * Text to display when there are no options.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  noOptionsText: PropTypes.node,
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback
   * @param {any} value
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the input value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {string} value
   */
  onInputChange: PropTypes.func,
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control the popup` open state.
   */
  open: PropTypes.bool,
  /**
   * Override the default text for the *open popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  openText: PropTypes.string,
  /**
   * Array of options.
   */
  options: PropTypes.array,
  /**
   * The component used to render the body of the popup.
   */
  PaperComponent: PropTypes.elementType,
  /**
   * The component used to position the popup.
   */
  PopperComponent: PropTypes.elementType,
  /**
   * The icon to display in place of the default popup icon.
   */
  popupIcon: PropTypes.node,
  /**
   * Render the group.
   *
   * @param {any} option The group to render.
   * @returns {ReactNode}
   */
  renderGroup: PropTypes.func,
  /**
   * Render the input.
   *
   * @param {object} params
   * @returns {ReactNode}
   */
  renderInput: PropTypes.func.isRequired,
  /**
   * Render the option, use `getOptionLabel` by default.
   *
   * @param {any} option The option to render.
   * @param {object} state The state of the component.
   * @returns {ReactNode}
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts:46:   * @param {string} reason Can be:`"toggle"`, `"blur"`, `"mouseLeave"`, `"escapeKeyDown"`.
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts:48:  onClose?: (event: React.SyntheticEvent<{}>, reason: CloseReason) => void;
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts:53:   * @param {string} reason Can be:`"toggle"`, `"focus"`, `"mouseEnter"`.
packages/material-ui-lab/src/SpeedDial/SpeedDial.d.ts:55:  onOpen?: (event: React.SyntheticEvent<{}>, reason: OpenReason) => void;
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:405:   * @param {string} reason Can be:`"toggle"`, `"blur"`, `"mouseLeave"`, `"escapeKeyDown"`.
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:428:   * @param {string} reason Can be:`"toggle"`, `"focus"`, `"mouseEnter"`.
packages/material-ui-styles/src/index.js:18:          'specificity issues, and makes your application bigger without a good reason.',
packages/material-ui/src/utils/deprecatedPropType.test.js:23:        [propName]: deprecatedPropType(PropTypes.string, 'give me a reason'),
packages/material-ui/src/utils/deprecatedPropType.test.js:39:        [propName]: deprecatedPropType(PropTypes.string, 'give me a reason'),
packages/material-ui/src/utils/deprecatedPropType.test.js:46:    assert.match(consoleErrorMock.args()[0][0], /give me a reason/);
packages/material-ui/src/utils/deprecatedPropType.test.js:49:        [propName]: deprecatedPropType(PropTypes.string, 'give me a reason'),
packages/material-ui/src/utils/deprecatedPropType.js:1:function deprecatedPropType(validator, reason) {
packages/material-ui/src/utils/deprecatedPropType.js:13:          `\`${componentNameSafe}\` is deprecated. ${reason}`,
packages/material-ui/src/Popper/Popper.js:301:   * For this reason, modifiers should be very performant to avoid bottlenecks.
packages/material-ui/src/InputBase/InputBase.js:388:    // Provide a fake value as Chrome might not let you access it for security reasons.
packages/material-ui/src/InputBase/InputBase.test.js:245:         * input value for security reasons e.g. react-stripe-element.
packages/material-ui/src/Menu/Menu.js:204:   * @param {string} reason Can be:`"escapeKeyDown"`, `"backdropClick"`, `"tabKeyDown"`.
packages/material-ui/src/Popover/Popover.js:530:   * @param {string} reason Can be:`"escapeKeyDown"`, `"backdropClick"`
packages/material-ui/src/Snackbar/Snackbar.d.ts:24:  onClose?: (event: React.SyntheticEvent<any>, reason: string) => void;
packages/material-ui/src/Snackbar/Snackbar.js:311:   * The `reason` parameter can optionally be used to control the response to `onClose`,
packages/material-ui/src/Snackbar/Snackbar.js:315:   * @param {string} reason Can be:`"timeout"` (`autoHideDuration` expired) or: `"clickaway"`.
packages/material-ui/src/ButtonBase/TouchRipple.js:196:        // For some reason the animation is broken on Mobile Chrome if the size if even.
packages/material-ui/src/Select/Select.test.js:735:          // can't catch render errors in the browser for unknown reason
packages/material-ui/src/Modal/Modal.d.ts:25:    bivarianceHack(event: {}, reason: 'backdropClick' | 'escapeKeyDown'): void;
packages/material-ui/src/Modal/Modal.js:338:   * The `reason` parameter can optionally be used to control the response to `onClose`.
packages/material-ui/src/Modal/Modal.js:341:   * @param {string} reason Can be:`"escapeKeyDown"`, `"backdropClick"`.
packages/material-ui/src/Dialog/Dialog.js:324:   * @param {string} reason Can be:`"escapeKeyDown"`, `"backdropClick"`.
docs/src/pages/components/skeleton/Facebook.js:37:              src="https://pbs.twimg.com/profile_images/877631054525472768/Xp5FAPD5_reasonably_small.jpg"
docs/src/pages/components/snackbars/SimpleSnackbar.js:22:  const handleClose = (event, reason) => {
docs/src/pages/components/snackbars/SimpleSnackbar.js:23:    if (reason === 'clickaway') {

~~~

**Solver note**

~~~
The issue doesn't ask for a selection callback, but a controlled `inputValue` needs one to pass the selected text back to the parent. Following the project's `reason` pattern, I'm adding that argument and writing tests for each path that changes the input first.


~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: filterOptions', () => {",
 "new": "  describe('prop: onInputChange', () => {\n    const options = [{ name: 'foo' }, { name: 'bar' }];\n\n    function renderAutocomplete(props) {\n      const handleInputChange = spy();\n      const utils = render(\n        <Autocomplete\n          onInputChange={handleInputChange}\n          options={options}\n          getOptionLabel={option => option.name}\n          renderInput={params => <TextField {...params} autoFocus />}\n          {...props}\n        />,\n      );\n      return { handleInputChange, ...utils };\n    }\n\n    const getCalls = handler => handler.args.map(args => args.slice(1));\n\n    it('provides the \"input\" reason when the user types', () => {\n      const { handleInputChange } = renderAutocomplete();\n      fireEvent.change(document.activeElement, { target: { value: 'a' } });\n      expect(getCalls(handleInputChange)).to.deep.equal([['a', 'input']]);\n    });\n\n    it('provides the \"input\" reason when the user empties the input', () => {\n      const { handleInputChange } = renderAutocomplete({ defaultValue: options[0] });\n      handleInputChange.resetHistory();\n      fireEvent.change(document.activeElement, { target: { value: '' } });\n      expect(getCalls(handleInputChange)).to.deep.equal([['', 'input']]);\n    });\n\n    it('provides the \"reset\" reason when an option is selected with the keyboard', () => {\n      const handleChange = spy();\n      const { handleInputChange } = renderAutocomplete({ onChange: handleChange });\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n      expect(handleChange.callCount).to.equal(1);\n      expect(getCalls(handleInputChange)).to.deep.equal([['foo', 'reset']]);\n    });\n\n    it('provides the \"reset\" reason when an option is clicked', () => {\n      const { handleInputChange, getAllByRole } = renderAutocomplete();\n      fireEvent.click(getAllByRole('option')[1]);\n      expect(getCalls(handleInputChange)).to.deep.equal([['bar', 'reset']]);\n    });\n\n    it('provides the \"reset\" reason when a selection empties the input with multiple', () => {\n      const { handleInputChange, getAllByRole } = renderAutocomplete({ multiple: true });\n      fireEvent.change(document.activeElement, { target: { value: 'f' } });\n      fireEvent.click(getAllByRole('option')[0]);\n      expect(getCalls(handleInputChange)).to.deep.equal([['f', 'input'], ['', 'reset']]);\n    });\n\n    it('provides the \"reset\" reason when the input is cleared on blur', () => {\n      const { handleInputChange } = renderAutocomplete();\n      fireEvent.change(document.activeElement, { target: { value: 'a' } });\n      document.activeElement.blur();\n      expect(getCalls(handleInputChange)).to.deep.equal([['a', 'input'], ['', 'reset']]);\n    });\n\n    it('provides the \"reset\" reason when the value is selected on blur', () => {\n      const { handleInputChange } = renderAutocomplete({ autoSelect: true });\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      document.activeElement.blur();\n      expect(getCalls(handleInputChange)).to.deep.equal([['foo', 'reset']]);\n    });\n\n    it('provides the \"reset\" reason when the value prop changes', () => {\n      const { handleInputChange, setProps } = renderAutocomplete({ value: options[0] });\n      setProps({ value: options[1] });\n      expect(getCalls(handleInputChange)).to.deep.equal([['foo', 'reset'], ['bar', 'reset']]);\n    });\n\n    it('keeps a controlled input in sync with the selected option', () => {\n      function MyComponent() {\n        const [inputValue, setInputValue] = React.useState('');\n        return (\n          <Autocomplete\n            inputValue={inputValue}\n            onInputChange={(event, value) => setInputValue(value)}\n            options={options}\n            getOptionLabel={option => option.name}\n            renderInput={params => <TextField {...params} autoFocus />}\n          />\n        );\n      }\n\n      render(<MyComponent />);\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n      expect(document.activeElement.value).to.equal('foo');\n    });\n  });\n\n  describe('prop: filterOptions', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; npx cross-env NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -150; cat packages/material-ui-lab/package.json | grep -n typescript; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts | head -40",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 125.9s
       prop: onInputChange
         provides the "input" reason when the user types:

      AssertionError: expected [ [ 'a' ] ] to deeply equal [ [ 'a', 'input' ] ]
      + expected - actual

       [
         [
           "a"
      +    "input"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:714:51)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       prop: onInputChange
         provides the "input" reason when the user empties the input:

      AssertionError: expected [ [ '' ] ] to deeply equal [ [ '', 'input' ] ]
      + expected - actual

       [
         [
           ""
      +    "input"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:721:51)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when an option is selected with the keyboard:

      AssertionError: expected [ [ 'foo' ] ] to deeply equal [ [ 'foo', 'reset' ] ]
      + expected - actual

       [
         [
           "foo"
      +    "reset"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:730:51)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when an option is clicked:

      AssertionError: expected [ [ 'bar' ] ] to deeply equal [ [ 'bar', 'reset' ] ]
      + expected - actual

       [
         [
           "bar"
      +    "reset"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:736:51)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when a selection empties the input with multiple:

      AssertionError: expected [ [ 'f' ], [ '' ] ] to deeply equal [ [ 'f', 'input' ], [ '', 'reset' ] ]
      + expected - actual

       [
         [
           "f"
      +    "input"
         ]
         [
           ""
      +    "reset"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:743:51)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when the input is cleared on blur:

      AssertionError: expected [ [ 'a' ], [ '' ] ] to deeply equal [ [ 'a', 'input' ], [ '', 'reset' ] ]
      + expected - actual

       [
         [
           "a"
      +    "input"
         ]
         [
           ""
      +    "reset"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:750:51)
      at processImmediate (node:internal/timers:466:21)

  7) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when the value is selected on blur:

      AssertionError: expected [] to deeply equal [ [ 'foo', 'reset' ] ]
      + expected - actual

      -[]
      +[
      +  [
      +    "foo"
      +    "reset"
      +  ]
      +]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:757:51)
      at processImmediate (node:internal/timers:466:21)

  8) <Autocomplete />
       prop: onInputChange
         provides the "reset" reason when the value prop changes:

      AssertionError: expected [ [ 'foo' ], [ 'bar' ] ] to deeply equal [ Array(2) ]
      + expected - actual

       [
         [
           "foo"
      +    "reset"
         ]
         [
           "bar"
      +    "reset"
         ]
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:763:51)
      at processImmediate (node:internal/timers:466:21)



34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
import * as React from 'react';
import { StandardProps } from '@material-ui/core';
import { UseAutocompleteProps, CreateFilterOptions, createFilterOptions } from '../useAutocomplete';

export { createFilterOptions };

export interface PopperProps extends React.HTMLAttributes<HTMLElement> {
  anchorEl?: HTMLElement;
  open: boolean;
  popperRef: React.Ref<unknown>;
}

export interface RenderOptionState {
  inputValue: string;
  selected: boolean;
}

export type GetTagProps = ({ index }: { index: number }) => {};

export interface RenderGroupParams {
  key: string;
  children: React.ReactNode;
}

export interface RenderInputParams {
  id: string;
  disabled: boolean;
  InputLabelProps: object;
  InputProps: {
    ref: React.Ref<any>;
    className: string;
    startAdornment: React.ReactNode;
    endAdornment: React.ReactNode;
  };
  inputProps: object;
}

export interface AutocompleteProps
  extends UseAutocompleteProps,
    StandardProps<

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
Eight tests fail, seven only for a missing reason, and the `autoSelect` one is my own test's fault since a native `.blur()` runs outside `act`. I'm switching it to `fireEvent.blur` and making the source change next.


~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      document.activeElement.blur();\n      expect(getCalls(",
 "new": "      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      fireEvent.blur(document.activeElement);\n      expect(getCalls("
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "      onInputChange(event, newInputValue);",
 "new": "      onInputChange(event, newInputValue, 'reset');"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "      onInputChange(event, newValue);",
 "new": "      onInputChange(event, newValue, 'input');"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts",
 "old": "   * @param {string} value\n   */\n  onInputChange?: (event: React.ChangeEvent<{}>, value: any) => void;",
 "new": "   * @param {string} value The new value of the text input\n   * @param {string} reason Can be: `\"input\"` (user input), `\"reset\"` (programmatic change, e.g. an option is selected)\n   */\n  onInputChange?: (event: React.ChangeEvent<{}>, value: any, reason: 'input' | 'reset') => void;"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "   * @param {string} value\n   */\n  onInputChange: PropTypes.func,",
 "new": "   * @param {string} value The new value of the text input\n   * @param {string} reason Can be: `\"input\"` (user input), `\"reset\"` (programmatic change, e.g. an option is selected)\n   */\n  onInputChange: PropTypes.func,"
}
~~~

**Result 13**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "docs/pages/api/autocomplete.md",
 "old": "`function(event: object, value: string) => void`<br>*event:* The event source of the callback.<br>*value:* null |",
 "new": "`function(event: object, value: string, reason: string) => void`<br>*event:* The event source of the callback.<br>*value:* The new value of the text input<br>*reason:* Can be: `\"input\"` (user input), `\"reset\"` (programmatic change, e.g. an option is selected) |"
}
~~~

**Result 14**

~~~
Edited docs/pages/api/autocomplete.md (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; npx cross-env NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -90",
 "timeout_s": 300
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; F=\"packages/material-ui-lab/src/Autocomplete/Autocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js\"; npx eslint $F; npx prettier --check $F packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts; (cd packages/material-ui-lab && npx tsc --noEmit -p tsconfig.json | head -20; yarn -s typescript | tail -20)\nmkdir -p /tmp/api; BABEL_ENV=test npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src /tmp/api 2>&1 | tail -5; diff /tmp/api/autocomplete.md docs/pages/api/autocomplete.md && echo docs-same; git status --short",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 7.4s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  51 passing (3s)


~~~

**Result 16**

~~~
exit code 0, 20.1s
Checking formatting...
All matched files use Prettier code style!
../../node_modules/@types/chai/index.d.ts(363,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(363,36): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,32): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,35): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,28): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,31): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(405,58): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(433,61): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(441,59): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,63): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,69): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(600,72): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,26): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(608,45): error TS1109: Expression expected.
../../node_modules/@types/chai/index.d.ts(608,54): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,64): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,70): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(608,73): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(617,31): error TS1005: ',' expected.
warning You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries.
Built markdown docs for SpeedDialIcon
Built markdown docs for ToggleButton
Built markdown docs for ToggleButtonGroup
Built markdown docs for TreeItem
Built markdown docs for TreeView
docs-same
 M docs/pages/api/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.js
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
 M packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`tsc` stops at syntax errors in the installed `@types/chai`, so it hasn't checked our types yet. I'll check them directly without that package.
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/check.tsx <<'E'\nimport * as React from 'react';\nimport Autocomplete from '/testbed/packages/material-ui-lab/src/Autocomplete';\nconst a = <Autocomplete renderInput={() => null} onInputChange={(e, v) => {}} />;\nconst b = <Autocomplete renderInput={() => null} onInputChange={(e, v, reason) => { const r: 'input' | 'reset' = reason; }} />;\nconst c = <Autocomplete renderInput={() => null} onInputChange={(e, v, reason) => { const r: 'input' = reason; }} />;\nE\ncat > /tmp/tsconfig.check.json <<'E'\n{\"extends\":\"/testbed/tsconfig.json\",\"compilerOptions\":{\"noEmit\":true,\"types\":[],\"typeRoots\":[],\"skipLibCheck\":true,\"baseUrl\":\"/testbed\",\"paths\":{\"react\":[\"node_modules/@types/react\"],\"@material-ui/core\":[\"packages/material-ui/src\"],\"@material-ui/core/*\":[\"packages/material-ui/src/*\"],\"@material-ui/*\":[\"packages/material-ui-*/src\"],\"*\":[\"node_modules/*\",\"node_modules/@types/*\"]}},\"files\":[\"/tmp/check.tsx\"],\"include\":[]}\nE\nnpx tsc -p /tmp/tsconfig.check.json | head -20",
 "timeout_s": 200
}
~~~

**Result 17**

~~~
exit code 0, 4.5s
node_modules/@types/prop-types/index.d.ts(102,39): error TS1005: ',' expected.
node_modules/@types/prop-types/index.d.ts(102,40): error TS1005: ',' expected.

~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/check.js <<'E'\nconst ts=require('/testbed/node_modules/typescript');\nconst c=ts.getParsedCommandLineOfConfigFile('/tmp/tsconfig.check.json',{},{...ts.sys,onUnRecoverableConfigFileDiagnostic:console.error});\nconst p=ts.createProgram(c.fileNames,c.options);\nfor(const f of p.getSourceFiles().filter(f=>/check\\.tsx|material-ui-lab/.test(f.fileName))){\n const d=[...p.getSyntacticDiagnostics(f),...p.getSemanticDiagnostics(f)];\n console.log(f.fileName,d.length);\n d.forEach(x=>console.log('  ',x.file.getLineAndCharacterOfPosition(x.start).line+1,ts.flattenDiagnosticMessageText(x.messageText,'\\n')));\n}\nE\nnode /tmp/check.js; rm -rf /tmp/check.* /tmp/tsconfig.check.json /tmp/api",
 "timeout_s": 200
}
~~~

**Result 18**

~~~
exit code 0, 3.2s
/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts 0
/testbed/packages/material-ui-lab/src/useAutocomplete/index.d.ts 0
/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts 0
/testbed/packages/material-ui-lab/src/Autocomplete/index.d.ts 0
/tmp/check.tsx 1
   5 Type '"input" | "reset"' is not assignable to type '"input"'.
  Type '"reset"' is not assignable to type '"input"'.

~~~

**Assistant**

~~~
`onInputChange` now gets a third argument, `reason`, so you can tell typing apart from a selection. It still fires when an option is selected, which is not literally what the issue asks for.

- **`'input'`**: the user typed in the field, or emptied it by hand.
- **`'reset'`**: the component changed the text, for example after an option was selected, on blur, or when `value` changed.

The issue's API request can then be limited to typing:

```jsx
onInputChange={(event, value, reason) => {
  if (reason === 'input') fetchOptions(value);
}}
```

**Why it still fires on selection:** when `inputValue` is controlled, this callback is the only way the parent learns the selected option's text. Without it, the field would not show the selection. `SpeedDial`, `Modal` and `Snackbar` already pass a `reason` in the same way, and existing two-argument callbacks keep working.

**Changes:** the runtime change is in `useAutocomplete.js`. I updated the types in `useAutocomplete.d.ts`, the prop description in `Autocomplete.js` and the API page `autocomplete.md`, which matches the docs generator's output.

**Checks**
- All 51 tests in the Autocomplete file pass. That includes nine new ones for typing, emptying, keyboard and click selection, `multiple`, blur, `autoSelect`, a changed `value`, and controlled input.
- ESLint, Prettier and tslint are clean.
- A plain `tsc` run on the lab package stops at syntax errors in the installed `@types/chai`, which the repo's TypeScript 3.2.4 can't parse. I checked the Autocomplete types separately through the compiler API, with no errors.

**Not changed:** the clear button does not call `onInputChange` itself. It is only called, with `'reset'`, if clearing changes `value` while the input is controlled. With `freeSolo`, a controlled input and no selected value, the clear button therefore looks like it does nothing. I saw this in the code but did not test it, and it would be a separate fix.
~~~

Session completed.
