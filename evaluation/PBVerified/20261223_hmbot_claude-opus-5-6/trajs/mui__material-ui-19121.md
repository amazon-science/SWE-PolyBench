# mui__material-ui-19121

Local evaluation result: resolved.

Submitted patch SHA-256: `e5dff7fcf9a66d0f410a8ebc184149860a694420fbd92c90821e3180da6679a1`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; ls packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete; grep -rn "groupBy\|groupedOptions" --include=* -r packages/*/src docs/src docs/pages/api-docs docs/translations 2>/dev/null | grep -v node_modules; grep -n '"test\|"typescript\|"docs:api\|"scripts"' package.json
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 1**

~~~
exit code 0, 0.7s
c99bd0dbb [Rating] Add default value prop (#19103)
cbdcb3808 [docs] Update the translations (#19111)
d0c928c82 v4.8.3
6e3c7abce [docs] Add company page (#18964)
15cea5118 [core] Fix missing type peer deps (#17211)
 M package.json
 M yarn.lock
?? custom-reporter.js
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
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:245:    groupBy,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:295:    groupedOptions,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:423:            {loading && groupedOptions.length === 0 ? (
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:426:            {groupedOptions.length === 0 && !freeSolo && !loading ? (
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:429:            {groupedOptions.length > 0 ? (
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:435:                {groupedOptions.map((option, index) => {
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:436:                  if (groupBy) {
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:589:   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:594:  groupBy: PropTypes.func,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:99:    groupBy,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:783:  let groupedOptions = filteredOptions;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:784:  if (groupBy) {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:785:    groupedOptions = filteredOptions.reduce((acc, option, index) => {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:786:      const key = groupBy(option);
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:887:    groupedOptions,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:974:   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:979:  groupBy: PropTypes.func,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:109:   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:114:  groupBy?: (option: any) => string;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:198:  groupedOptions: any[];
docs/src/pages/components/autocomplete/Virtualize.tsx:117:      groupBy={option => option[0].toUpperCase()}
docs/src/pages/components/autocomplete/Grouped.js:19:      groupBy={option => option.firstLetter}
docs/src/pages/components/autocomplete/Grouped.tsx:19:      groupBy={(option: FilmOptionType) => option.firstLetter}
docs/src/pages/components/autocomplete/UseAutocomplete.js:44:    groupedOptions,
docs/src/pages/components/autocomplete/UseAutocomplete.js:59:      {groupedOptions.length > 0 ? (
docs/src/pages/components/autocomplete/UseAutocomplete.js:61:          {groupedOptions.map((option, index) => (
docs/src/pages/components/autocomplete/Virtualize.js:122:      groupBy={option => option[0].toUpperCase()}
docs/src/pages/components/autocomplete/CustomizedHook.js:133:    groupedOptions,
docs/src/pages/components/autocomplete/CustomizedHook.js:157:      {groupedOptions.length > 0 ? (
docs/src/pages/components/autocomplete/CustomizedHook.js:159:          {groupedOptions.map((option, index) => (
docs/src/pages/components/autocomplete/UseAutocomplete.tsx:46:    groupedOptions,
docs/src/pages/components/autocomplete/UseAutocomplete.tsx:61:      {groupedOptions.length > 0 ? (
docs/src/pages/components/autocomplete/UseAutocomplete.tsx:63:          {groupedOptions.map((option, index) => (
docs/src/pages/components/autocomplete/CustomizedHook.tsx:133:    groupedOptions,
docs/src/pages/components/autocomplete/CustomizedHook.tsx:156:      {groupedOptions.length > 0 ? (
docs/src/pages/components/autocomplete/CustomizedHook.tsx:158:          {groupedOptions.map((option, index) => (
4:  "scripts": {
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:umd": "node packages/material-ui/test/umd/run.js",
40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
41:    "test:watch": "yarn test:unit --watch",
42:    "typescript": "lerna run typescript --parallel"
137:    "typescript": "3.2.4",
138:    "typescript-to-proptypes": "^1.4.0",

~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; cat packages/material-ui-lab/src/useAutocomplete/*.test.js; git log --oneline -15 -- packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 2**

~~~
exit code 0, 0.1s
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

// To replace with .findIndex() once we stop IE 11 support.
function findIndex(array, comp) {
  for (let i = 0; i < array.length; i += 1) {
    if (comp(array[i])) {
      return i;
    }
  }

  return -1;
}

const defaultFilterOptions = createFilterOptions();

// Number of options to jump in list box when pageup and pagedown keys are used.
const pageSize = 5;

export default function useAutocomplete(props) {
  const {
    autoComplete = false,
    autoHighlight = false,
    autoSelect = false,
    blurOnSelect = false,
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

  const ignoreFocus = React.useRef(false);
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

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (isControlled !== (valueProp !== undefined)) {
        console.error(
          [
            `Material-UI: A component is changing ${
              isControlled ? 'a ' : 'an un'
            }controlled useAutocomplete to be ${isControlled ? 'un' : ''}controlled.`,
            'Elements should not switch from uncontrolled to controlled (or vice versa).',
            '
...[12123 characters omitted]...
    handleValue(event, filteredOptions[selectedIndexRef.current]);
    } else if (!freeSolo) {
      resetInputValue(event, value);
    }

    handleClose(event);
  };

  const handleInputChange = event => {
    const newValue = event.target.value;

    if (inputValue !== newValue) {
      setInputValue(newValue);

      if (onInputChange) {
        onInputChange(event, newValue, 'input');
      }
    }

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
  };

  const handleOptionMouseOver = event => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    setHighlightedIndex(index, 'mouse');
  };

  const isTouch = React.useRef(false);

  const handleOptionTouchStart = () => {
    isTouch.current = true;
  };

  const handleOptionClick = event => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    selectNewValue(event, filteredOptions[index]);

    if (
      blurOnSelect === true ||
      (blurOnSelect === 'touch' && isTouch.current) ||
      (blurOnSelect === 'mouse' && !isTouch.current)
    ) {
      inputRef.current.blur();
    }

    isTouch.current = false;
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
    if (open) {
      handleClose(event);
    } else {
      handleOpen(event);
    }
  };

  // Prevent input blur when interacting with the combobox
  const handleMouseDown = event => {
    if (event.target.nodeName !== 'INPUT') {
      event.preventDefault();
    }
  };

  // Focus the input when first interacting with the combobox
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
    getRootProps: (other = {}) => ({
      'aria-owns': popupOpen ? `${id}-popup` : null,
      role: 'combobox',
      'aria-expanded': popupOpen,
      ...other,
      onKeyDown: handleKeyDown(other),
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
        onTouchStart: handleOptionTouchStart,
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
  /**
   * If `true`, clear all values when the user presses escape and the popup is closed.
   */
  clearOnEscape: PropTypes.bool,
  /**
   * If `true`, the popup will ignore the blur event if the input if filled.
   * You can inspect the popup markup with your browser tools.
   * Consider this option when you need to customize the component.
   */
  debug: PropTypes.bool,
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
   * Callback fired when the text input value changes.
   *
   * @param {object} event The event source of the callback
   * @param {string} value The new value of the text input
   * @param {string} reason One of "input" (user input) or "reset" (programmatic change)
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
   * Array of options.
   */
  options: PropTypes.array,
  /**
   * The input value.
   */
  value: PropTypes.any,
};

~~~

**Result 3**

~~~
exit code 0, 0.2s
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
  const render = createClientRender();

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

  it('should trigger a form expectedly', () => {
    const handleSubmit = spy();
    const { setProps } = render(
      <Autocomplete
        options={['one', 'two']}
        onKeyDown={event => {
          if (!event.defaultPrevented && event.key === 'Enter') {
            handleSubmit();
          }
        }}
        renderInput={props2 => <TextField {...props2} autoFocus />}
      />,
    );
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(1);

    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(1);
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(2);

    setProps({ key: 'test-2', multiple: true, freeSolo: true });
    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(2);
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(3);

    setProps({ key: 'test-3', freeSolo: true });
    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(4);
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
      expect(buttons[0]).to.
...[18678 characters omitted]...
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

  describe('controlled', () => {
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

    it('should fire the input change event before the change event', () => {
      const handleChange = spy();
      const handleInputChange = spy();
      render(
        <Autocomplete
          onChange={handleChange}
          onInputChange={handleInputChange}
          options={['foo']}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleInputChange.calledBefore(handleChange)).to.equal(true);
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

  describe('prop: onInputChange', () => {
    it('provides a reason on input change', () => {
      const handleInputChange = spy();
      const options = [{ name: 'foo' }];
      render(
        <Autocomplete
          onInputChange={handleInputChange}
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      expect(handleInputChange.callCount).to.equal(1);
      expect(handleInputChange.args[0][1]).to.equal('a');
      expect(handleInputChange.args[0][2]).to.equal('input');
    });

    it('provides a reason on select reset', () => {
      const handleInputChange = spy();
      const options = [{ name: 'foo' }];
      render(
        <Autocomplete
          onInputChange={handleInputChange}
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(handleInputChange.callCount).to.equal(1);
      expect(handleInputChange.args[0][1]).to.equal(options[0].name);
      expect(handleInputChange.args[0][2]).to.equal('reset');
    });
  });

  describe('prop: blurOnSelect', () => {
    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
      const options = [{ name: 'foo' }];
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
          blurOnSelect
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      expect(textbox).to.have.focus;
      fireEvent.click(firstOption);
      expect(textbox).to.not.have.focus;

      const opener = queryByTitle('Open');
      fireEvent.click(opener);
      expect(textbox).to.have.focus;
      firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).to.not.have.focus;
    });

    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
      const options = [{ name: 'foo' }];
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
          blurOnSelect="touch"
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      fireEvent.click(firstOption);
      expect(textbox).to.have.focus;

      const opener = queryByTitle('Open');
      fireEvent.click(opener);
      firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).to.not.have.focus;
    });

    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
      const options = [{ name: 'foo' }];
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          options={options}
          getOptionLabel={option => option.name}
          renderInput={params => <TextField {...params} autoFocus />}
          blurOnSelect="mouse"
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).to.have.focus;

      const opener = queryByTitle('Open');
      fireEvent.click(opener);
      firstOption = getByRole('option');
      fireEvent.click(firstOption);
      expect(textbox).to.not.have.focus;
    });
  });

  describe('prop: getOptionLabel', () => {
    it('is considered for falsy values when filtering the the list of options', () => {
      const { getAllByRole } = render(
        <Autocomplete
          options={[0, 10, 20]}
          getOptionLabel={option => (option === 0 ? 'Any' : option.toString())}
          renderInput={params => <TextField {...params} autoFocus />}
          value={0}
        />,
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(3);
    });

    it('is not considered for nullish values when filtering the list of options', () => {
      const { getAllByRole } = render(
        <Autocomplete
          options={[null, 10, 20]}
          getOptionLabel={option => (option === null ? 'Any' : option.toString())}
          renderInput={params => <TextField {...params} autoFocus />}
          value={null}
        />,
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(3);
    });
  });
});
/usr/bin/cat: 'packages/material-ui-lab/src/useAutocomplete/*.test.js': No such file or directory
baab8d577 [Autocomplete] Fix form submit with freeSolo and multiple (#19072)
7f0be941e [Autocomplete] Warn when mixing uncontrolled and controlled (#19060)
a07f18029 [Autocomplete] Fix disabled + multiple combination support (#19041)
c76876cf0 [core] Batch small changes (#19016)
f3218f20e [Autocomplete] Fix option height border-box (#19000)
6ad77f048 [Autocomplete] Zero (0) integer key display throws (#18994)
f57707d1c [core] Batch small changes (#18961)
bf4234047 [Autocomplete] Support `ChipProps` prop (#18917)
e40082e6f [Autocomplete] Pass ListboxProps (#18916)
c5f1b4887 [Autocomplete] Call onInputChange before onChange (#18897)
6ced01417 [Autocomplete] Add ListboxProps prop (#18887)
162515b50 [Autocomplete] Add forcePopupIcon prop (#18886)
ab6e802db [Autocomplete] Prevent focusing control / opening dropdown on clear (#18889)
d6028532f [Autocomplete] Fix padding to make visual height consistent (#18851)
1ccba13d0 [Autocomplete] Add blurOnSelect prop (#18827)

~~~

#### 4. bash

~~~
cd /testbed; sed -n 185,420p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
      }
    }
  }

  const { current: isControlled } = React.useRef(valueProp !== undefined);
  const [valueState, setValue] = React.useState(() => {
    return !isControlled ? defaultValue || (multiple ? [] : null) : null;
  });
  const value = isControlled ? valueProp : valueState;

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (isControlled !== (valueProp !== undefined)) {
        console.error(
          [
            `Material-UI: A component is changing ${
              isControlled ? 'a ' : 'an un'
            }controlled useAutocomplete to be ${isControlled ? 'un' : ''}controlled.`,
            'Elements should not switch from uncontrolled to controlled (or vice versa).',
            'Decide between using a controlled or uncontrolled useAutocomplete ' +
              'element for the lifetime of the component.',
            'More info: https://fb.me/react-controlled-components',
          ].join('\n'),
        );
      }
    }, [valueProp, isControlled]);
  }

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
      onInputChange(event, newInputValue, 'reset');
    }
  });

  React.useEffect(() => {
    resetInputValue(null, value);
  }, [value, resetInputValue]);

  const { current: isOpenControlled } = React.useRef(openProp != null);
  const [openState, setOpenState] = React.useState(false);
  const open = isOpenControlled ? openProp : openState;

  const inputValueIsSelectedValue =
    !multiple && value != null && inputValue === getOptionLabel(value);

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
        // we use the empty string to manipulate `filterOptions` to not filter any options
        // i.e. the filter predicate always returns true
        { inputValue: inputValueIsSelectedValue ? '' : inputValue },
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

~~~

#### 5. bash

~~~
cd /testbed; sed -n 420,680p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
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

      const itemIndex = findIndex(newValue, valueItem => getOptionSelected(item, valueItem));

      if (itemIndex === -1) {
        newValue.push(item);
      } else {
        newValue.splice(itemIndex, 1);
      }
    }

    resetInputValue(event, newValue);

    handleValue(event, newValue);
    if (!disableCloseOnSelect) {
      handleClose(event);
    }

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
    ignoreFocus.current = true;
    setInputValue('');

    if (onInputChange) {
      onInputChange(event, '', 'clear');
    }

    handleValue(event, multiple ? [] : null);
  };

  const handleKeyDown = other => event => {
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
        } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
          if (multiple) {
            // Allow people to add new values before they submit the form.
            event.preventDefault();
          }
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

    if (other.onKeyDown) {
      other.onKeyDown(event);
    }
  };

  const handleFocus = event => {
    setFocused(true);

    if (!disableOpenOnFocus && !ignoreFocus.current) {
      handleOpen(event);
    }
  };

  const handleBlur = event => {
    setFocused(false);
    firstFocus.current = true;
    ignoreFocus.current = false;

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

~~~

#### 6. bash

~~~
cd /testbed; sed -n 340,480p packages/material-ui-lab/src/Autocomplete/Autocomplete.js; sed -n 95,118p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts; sed -n 185,205p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts; cat docs/src/pages/components/autocomplete/Grouped.js; grep -rn -i -A4 "group" docs/src/pages/components/autocomplete/autocomplete.md; grep -rn "new Map()" packages/material-ui*/src | head
~~~

**Result 6**

~~~
exit code 0, 0.6s
        {renderOption(option, {
          selected: optionProps['aria-selected'],
          inputValue,
        })}
      </li>
    );
  };

  return (
    <React.Fragment>
      <div
        ref={ref}
        className={clsx(
          classes.root,
          {
            [classes.focused]: focused,
          },
          className,
        )}
        {...getRootProps(other)}
      >
        {renderInput({
          id,
          disabled,
          size: size === 'small' ? 'small' : undefined,
          InputLabelProps: getInputLabelProps(),
          InputProps: {
            ref: setAnchorEl,
            className: classes.inputRoot,
            startAdornment,
            endAdornment: (
              <div className={classes.endAdornment}>
                {disableClearable || disabled ? null : (
                  <IconButton
                    {...getClearProps()}
                    aria-label={clearText}
                    title={clearText}
                    className={clsx(classes.clearIndicator, {
                      [classes.clearIndicatorDirty]: dirty,
                    })}
                  >
                    {closeIcon}
                  </IconButton>
                )}

                {(!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false ? (
                  <IconButton
                    {...getPopupIndicatorProps()}
                    disabled={disabled}
                    aria-label={popupOpen ? closeText : openText}
                    title={popupOpen ? closeText : openText}
                    className={clsx(classes.popupIndicator, {
                      [classes.popupIndicatorOpen]: popupOpen,
                    })}
                  >
                    {popupIcon}
                  </IconButton>
                ) : null}
              </div>
            ),
          },
          inputProps: {
            className: clsx(classes.input, {
              [classes.inputFocused]: focusedTag === -1,
            }),
            disabled,
            ...getInputProps(),
          },
        })}
      </div>
      {popupOpen && anchorEl ? (
        <PopperComponent
          className={clsx(classes.popper, {
            [classes.popperDisablePortal]: disablePortal,
          })}
          style={{
            width: anchorEl ? anchorEl.clientWidth : null,
          }}
          role="presentation"
          anchorEl={anchorEl}
          open
        >
          <PaperComponent className={classes.paper}>
            {loading && groupedOptions.length === 0 ? (
              <div className={classes.loading}>{loadingText}</div>
            ) : null}
            {groupedOptions.length === 0 && !freeSolo && !loading ? (
              <div className={classes.noOptions}>{noOptionsText}</div>
            ) : null}
            {groupedOptions.length > 0 ? (
              <ListboxComponent
                className={classes.listbox}
                {...getListboxProps()}
                {...ListboxProps}
              >
                {groupedOptions.map((option, index) => {
                  if (groupBy) {
                    return renderGroup({
                      key: option.key,
                      children: option.options.map((option2, index2) =>
                        renderListOption(option2, option.index + index2),
                      ),
                    });
                  }
                  return renderListOption(option, index);
                })}
              </ListboxComponent>
            ) : null}
          </PaperComponent>
        </PopperComponent>
      ) : null}
    </React.Fragment>
  );
});

Autocomplete.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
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
   * Control if the input should be blurred when an option is selected:
   *
   * - `false` the input is not blurred.
   * - `true` the input is always blurred.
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
/* eslint-disable no-use-before-define */
import React from 'react';
import TextField from '@material-ui/core/TextField';
import Autocomplete from '@material-ui/lab/Autocomplete';

export default function Grouped() {
  const options = top100Films.map(option => {
    const firstLetter = option.title[0].toUpperCase();
    return {
      firstLetter: /[0-9]/.test(firstLetter) ? '0-9' : firstLetter,
      ...option,
    };
  });

  return (
    <Autocomplete
      id="grouped-demo"
      options={options.sort((a, b) => -b.firstLetter.localeCompare(a.firstLetter))}
      groupBy={option => option.firstLetter}
      getOptionLabel={option => option.title}
      style={{ width: 300 }}
      renderInput={params => (
        <TextField {...params} label="With categories" variant="outlined" fullWidth />
      )}
    />
  );
}

// Top 100 films as rated by IMDb users. http://www.imdb.com/chart/top
const top100Films = [
  { title: 'The Shawshank Redemption', year: 1994 },
  { title: 'The Godfather', year: 1972 },
  { title: 'The Godfather: Part II', year: 1974 },
  { title: 'The Dark Knight', year: 2008 },
  { title: '12 Angry Men', year: 1957 },
  { title: "Schindler's List", year: 1993 },
  { title: 'Pulp Fiction', year: 1994 },
  { title: 'The Lord of the Rings: The Return of the King', year: 2003 },
  { title: 'The Good, the Bad and the Ugly', year: 1966 },
  { title: 'Fight Club', year: 1999 },
  { title: 'The Lord of the Rings: The Fellowship of the Ring', year: 2001 },
  { title: 'Star Wars: Episode V - The Empire Strikes Back', year: 1980 },
  { title: 'Forrest Gump', year: 1994 },
  { title: 'Inception', year: 2010 },
  { title: 'The Lord of the Rings: The Two Towers', year: 2002 },
  { title: "One Flew Over the Cuckoo's Nest", year: 1975 },
  { title: 'Goodfellas', year: 1990 },
  { title: 'The Matrix', year: 1999 },
  { title: 'Seven Samurai', year: 1954 },
  { title: 'Star Wars: Episode IV - A New Hope', year: 1977 },
  { title: 'City of God', year: 2002 },
  { title: 'Se7en', year: 1995 },
  { title: 'The Silence of the Lambs', year: 1991 },
  { title: "It's a Wonderful Life", year: 1946 },
  { title: 'Life Is Beautiful', year: 1997 },
  { title: 'The Usual Suspects', year: 1995 },
  { title: 'Léon: The Professional', year: 1994 },
  { title: 'Spirited Away', year: 2001 },
  { title: 'Saving Private Ryan', year: 1998 },
  { title: 'Once Upon a Time in the West', year: 1968 },
  { title: 'American History X', year: 1998 },
  { title: 'Interstellar', year: 2014 },
  { title: 'Casablanca', year: 1942 },
  { title: 'City Lights', year: 1931 },
  { title: 'Psycho', year: 1960 },
  { title: 'The Green Mile', year: 1999 },
  { title: 'The Intouchables', year: 2011 },
  { title: 'Modern Times', year: 1936 },
  { title: 'Raiders of the Lost Ark', year: 1981 },
  { title: 'Rear Window', year: 1954 },
  { title: 'The Pianist', year: 2002 },
  { title: 'The Departed', year: 2006 },
  { title: 'Terminator 2: Judgment Day', year: 1991 },
  { title: 'Back to the Future', year: 1985 },
  { title: 'Whiplash', year: 2014 },
  { title: 'Gladiator', year: 2000 },
  { title: 'Memento', year: 2000 },
  { title: 'The Prestige', year: 2006 },
  { title: 'The Lion King', year: 1994 },
  { title: 'Apocalypse Now', year: 1979 },
  { title: 'Alien', year: 1979 },
  { title: 'Sunset Boulevard', year: 1950 },
  { title: 'Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb', year: 1964 },
  { title: 'The Great Dictator', year: 1940 },
  { title: 'Cinema Paradiso', year: 1988 },
  { title: 'The Lives of Others', year: 2006 },
  { title: 'Grave of the Fireflies', year: 1988 },
  { title: 'Paths of Glory', year: 1957 },
  { title: 'Django Unchained', year: 2012 },
  { title: 'The Shining', year: 1980 },
  { title: 'WALL·E', year: 2008 },
  { title: 'American Beauty', year: 1999 },
  { title: 'The Dark Knight Rises', year: 2012 },
  { title: 'Princess Mononoke', year: 1997 },
  { title: 'Aliens', year: 1986 },
  { title: 'Oldboy', year: 2003 },
  { title: 'Once Upon a Time in America', year: 1984 },
  { title: 'Witness for the Prosecution', year: 1957 },
  { title: 'Das Boot', year: 1981 },
  { title: 'Citizen Kane', year: 1941 },
  { title: 'North by Northwest', year: 1959 },
  { title: 'Vertigo', year: 1958 },
  { title: 'Star Wars: Episode VI - Return of the Jedi', year: 1983 },
  { title: 'Reservoir Dogs', year: 1992 },
  { title: 'Braveheart', year: 1995 },
  { title: 'M', year: 1931 },
  { title: 'Requiem for a Dream', year: 2000 },
  { title: 'Amélie', year: 2001 },
  { title: 'A Clockwork Orange', year: 1971 },
  { title: 'Like Stars on Earth', year: 2007 },
  { title: 'Taxi Driver', year: 1976 },
  { title: 'Lawrence of Arabia', year: 1962 },
  { title: 'Double Indemnity', year: 1944 },
  { title: 'Eternal Sunshine of the Spotless Mind', year: 2004 },
  { title: 'Amadeus', year: 1984 },
  { title: 'To Kill a Mockingbird', year: 1962 },
  { title: 'Toy Story 3', year: 2010 },
  { title: 'Logan', year: 2017 },
  { title: 'Full Metal Jacket', year: 1987 },
  { title: 'Dangal', year: 2016 },
  { title: 'The Sting', year: 1973 },
  { title: '2001: A Space Odyssey', year: 1968 },
  { title: "Singin' in the Rain", year: 1952 },
  { title: 'Toy Story', year: 1995 },
  { title: 'Bicycle Thieves', year: 1948 },
  { title: 'The Kid', year: 1921 },
  { title: 'Inglourious Basterds', year: 2009 },
  { title: 'Snatch', year: 2000 },
  { title: '3 Idiots', year: 2009 },
  { title: 'Monty Python and the Holy Grail', year: 1975 },
];
39:## Grouped
40-
41:{{"demo": "pages/components/autocomplete/Grouped.js"}}
42-
43-## Disabled options
44-
45-{{"demo": "pages/components/autocomplete/DisabledOptions.js"}}
packages/material-ui-benchmark/src/core.js:26:      <StylesProvider sheetsManager={new Map()}>
packages/material-ui-benchmark/src/styles.js:94:      <StylesProvider sheetsManager={new Map()} sheetsRegistry={sheetsRegistry}>
packages/material-ui-benchmark/src/styles.js:105:      <StylesProvider sheetsManager={new Map()} sheetsRegistry={sheetsRegistry}>
packages/material-ui-benchmark/src/styles.js:163:      <StylesProvider sheetsManager={new Map()} sheetsRegistry={sheetsRegistry}>
packages/material-ui-benchmark/src/styles.js:174:      <StylesProvider sheetsManager={new Map()} sheetsRegistry={sheetsRegistry}>
packages/material-ui-benchmark/src/server.js:56:      sheetsManager={new Map()}
packages/material-ui-benchmark/src/server.js:73:      sheetsManager={new Map()}
packages/material-ui-benchmark/src/server.js:92:      sheetsManager={new Map()}
packages/material-ui-benchmark/src/server.js:109:      sheetsManager={new Map()}
packages/material-ui-codemod/src/v4.0.0/optimal-imports.js:24:  const resultSpecifiers = new Map();

~~~

#### 7. bash

~~~
cd /testbed; grep -n "describe(\|  it(\|specify(" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; tail -25 packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; cat .mocharc* test/mocha.opts 2>/dev/null; cat docs/src/pages/components/autocomplete/Virtualize.js | head -80; grep -n "consoleErrorMock" -A3 packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
~~~

**Result 7**

~~~
exit code 0, 0.5s
11:describe('<Autocomplete />', () => {
30:  describe('combobox', () => {
31:    it('should clear the input when blur', () => {
44:  describe('multiple', () => {
45:    it('should not crash', () => {
55:    it('should remove the last option', () => {
72:    it('navigates between different tags', () => {
95:  it('should trigger a form expectedly', () => {
131:  describe('WAI-ARIA conforming markup', () => {
132:    specify('when closed', () => {
167:    specify('when open', () => {
208:    it('should add and remove aria-activedescendant', () => {
231:  describe('when popup closed', () => {
232:    it('opens when the textbox is focused', () => {
244:    it('does not open on clear', () => {
266:      it(`opens on ${key} when focus is on the textbox without moving focus`, () => {
284:    it('does not clear the textbox on Escape', () => {
302:  describe('when popup open', () => {
303:    it('closes the popup if Escape is pressed ', () => {
319:    it('moves focus to the first option on ArrowDown', () => {
335:    it('moves focus to the last option on ArrowUp', () => {
353:  describe('prop: disableOpenOnFocus', () => {
354:    it('disables open on input focus', () => {
387:  describe('wrapping behavior', () => {
388:    it('wraps around when navigating the list by default', () => {
406:    it('selects the first item if on the last item and pressing up by default', () => {
424:    describe('prop: inlcudeInputInList', () => {
425:      it('considers the textbox the predessor of the first option when pressing Up', () => {
440:      it('considers the textbox the successor of the last option when pressing Down', () => {
456:    describe('prop: disableListWrap', () => {
457:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
475:      it('focuses the last item when pressing Up when no option is active', () => {
495:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
517:    describe('prop: disabled', () => {
518:      it('should disable the input', () => {
529:      it('should disable the popup button', () => {
540:      it('should not render the clear button', () => {
553:  describe('warnings', () => {
562:    it('warn if getOptionLabel do not return a string', () => {
584:  describe('prop: options', () => {
585:    it('should keep focus on selected option and not reset to top option when options updated', () => {
611:    it('should not select undefined ', () => {
631:  describe('enter', () => {
632:    it('select a single value when enter is pressed', () => {
649:    it('select multiple value when enter is pressed', () => {
670:  describe('prop: autoComplete', () => {
671:    it('add a completion string', () => {
692:  describe('click input', () => {
693:    it('toggles if empty', () => {
706:    it('selects all the first time', () => {
721:  describe('controlled', () => {
722:    it('controls the input value', () => {
748:    it('should fire the input change event before the change event', () => {
765:  describe('prop: filterOptions', () => {
766:    it('should ignore object keys by default', () => {
797:  describe('prop: freeSolo', () => {
798:    it('pressing twice enter should not call onChange listener twice', () => {
819:  describe('prop: onInputChange', () => {
820:    it('provides a reason on input change', () => {
837:    it('provides a reason on select reset', () => {
856:  describe('prop: blurOnSelect', () => {
857:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
882:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
905:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
929:  describe('prop: getOptionLabel', () => {
930:    it('is considered for falsy values when filtering the the list of options', () => {
944:    it('is not considered for nullish values when filtering the list of options', () => {
          getOptionLabel={option => (option === 0 ? 'Any' : option.toString())}
          renderInput={params => <TextField {...params} autoFocus />}
          value={0}
        />,
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(3);
    });

    it('is not considered for nullish values when filtering the list of options', () => {
      const { getAllByRole } = render(
        <Autocomplete
          options={[null, 10, 20]}
          getOptionLabel={option => (option === null ? 'Any' : option.toString())}
          renderInput={params => <TextField {...params} autoFocus />}
          value={null}
        />,
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(3);
    });
  });
});
--require @babel/register
--reporter dot
--recursive
--require test/utils/setup.js
import React from 'react';
import PropTypes from 'prop-types';
import TextField from '@material-ui/core/TextField';
import Autocomplete from '@material-ui/lab/Autocomplete';
import useMediaQuery from '@material-ui/core/useMediaQuery';
import ListSubheader from '@material-ui/core/ListSubheader';
import { useTheme, makeStyles } from '@material-ui/core/styles';
import { VariableSizeList } from 'react-window';
import { Typography } from '@material-ui/core';

const LISTBOX_PADDING = 8; // px

function renderRow(props) {
  const { data, index, style } = props;
  return React.cloneElement(data[index], {
    style: {
      ...style,
      top: style.top + LISTBOX_PADDING,
    },
  });
}

const OuterElementContext = React.createContext({});

const OuterElementType = React.forwardRef((props, ref) => {
  const outerProps = React.useContext(OuterElementContext);
  return <div ref={ref} {...props} {...outerProps} />;
});

// Adapter for react-window
const ListboxComponent = React.forwardRef(function ListboxComponent(props, ref) {
  const { children, ...other } = props;
  const itemData = React.Children.toArray(children);
  const theme = useTheme();
  const smUp = useMediaQuery(theme.breakpoints.up('sm'), { noSsr: true });
  const itemCount = itemData.length;
  const itemSize = smUp ? 36 : 48;

  const getChildSize = child => {
    if (React.isValidElement(child) && child.type === ListSubheader) {
      return 48;
    }

    return itemSize;
  };

  const getHeight = () => {
    if (itemCount > 8) {
      return 8 * itemSize;
    }
    return itemData.map(getChildSize).reduce((a, b) => a + b, 0);
  };

  return (
    <div ref={ref}>
      <OuterElementContext.Provider value={other}>
        <VariableSizeList
          itemData={itemData}
          height={getHeight() + 2 * LISTBOX_PADDING}
          width="100%"
          key={itemCount}
          outerElementType={OuterElementType}
          innerElementType="ul"
          itemSize={index => getChildSize(itemData[index])}
          overscanCount={5}
          itemCount={itemCount}
        >
          {renderRow}
        </VariableSizeList>
      </OuterElementContext.Provider>
    </div>
  );
});

ListboxComponent.propTypes = {
  children: PropTypes.node,
};

function random(length) {
  const characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
5:import consoleErrorMock from 'test/utils/consoleErrorMock';
6-import { spy } from 'sinon';
7-import { createClientRender, fireEvent } from 'test/utils/createClientRender';
8-import Autocomplete from './Autocomplete';
--
555:      consoleErrorMock.spy();
556-    });
557-
558-    afterEach(() => {
559:      consoleErrorMock.reset();
560-    });
561-
562-    it('warn if getOptionLabel do not return a string', () => {
--
577:      expect(consoleErrorMock.callCount()).to.equal(2); // strict mode renders twice
578:      expect(consoleErrorMock.args()[0][0]).to.include(
579-        'For the input option: "a", `getOptionLabel` returns: undefined',
580-      );
581-    });

~~~

**Solver note**

~~~
Limiting the fix to `groupedOptions` would leave a second bug, since click, Enter, autoSelect and autoComplete all index into `filteredOptions`. I'm writing tests for those paths next.


~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: getOptionLabel', () => {",
 "new": "  describe('prop: groupBy', () => {\n    const data = [\n      { group: 1, value: 'A' },\n      { group: 2, value: 'B' },\n      { group: 2, value: 'C' },\n      { group: 1, value: 'D' },\n      { group: 3, value: 'E' },\n      { group: 2, value: 'F' },\n      { group: 1, value: 'G' },\n    ];\n    const defaultProps = {\n      options: data,\n      getOptionLabel: option => option.value,\n      groupBy: option => option.group,\n      renderInput: params => <TextField {...params} autoFocus />,\n    };\n    const getItems = listbox => Array.from(listbox.children).map(node => node.textContent);\n\n    beforeEach(() => {\n      consoleErrorMock.spy();\n    });\n\n    afterEach(() => {\n      consoleErrorMock.reset();\n    });\n\n    it('groups the options and preserves the order in each group', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          options={[\n            { group: 1, value: 'A', intrinsicProperty: '#' },\n            { group: 2, value: 'B', intrinsicProperty: '#' },\n            { group: 2, value: 'C', intrinsicProperty: '#' },\n            { group: 1, value: 'D', intrinsicProperty: '#' },\n          ]}\n        />,\n      );\n      expect(getItems(getByRole('listbox'))).to.deep.equal(['1', 'A', 'D', '2', 'B', 'C']);\n      expect(consoleErrorMock.callCount()).to.equal(0);\n    });\n\n    it('groups interleaved options with consecutive indexes', () => {\n      const { getByRole, getAllByRole } = render(<Autocomplete {...defaultProps} />);\n      expect(getItems(getByRole('listbox'))).to.deep.equal(\n        ['1', 'A', 'D', 'G', '2', 'B', 'C', 'F', '3', 'E'],\n      );\n      expect(\n        getAllByRole('option').map(node => node.getAttribute('data-option-index')),\n      ).to.deep.equal(['0', '1', '2', '3', '4', '5', '6']);\n      expect(consoleErrorMock.callCount()).to.equal(0);\n    });\n\n    it('does not mutate the options', () => {\n      const options = [...data];\n      render(<Autocomplete {...defaultProps} options={options} />);\n      expect(options).to.deep.equal(data);\n    });\n\n    it('groups the options left after filtering', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          filterOptions={options => options.filter(option => option.value !== 'A')}\n        />,\n      );\n      expect(getItems(getByRole('listbox'))).to.deep.equal(\n        ['2', 'B', 'C', 'F', '1', 'D', 'G', '3', 'E'],\n      );\n    });\n\n    it('groups keys that are rendered as the same header', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          options={[\n            { group: 1, value: 'A' },\n            { group: '__proto__', value: 'B' },\n            { group: '', value: 'C' },\n            { group: '1', value: 'D' },\n            { group: '', value: 'E' },\n          ]}\n        />,\n      );\n      expect(getItems(getByRole('listbox'))).to.deep.equal(\n        ['1', 'A', 'D', '__proto__', 'B', '', 'C', 'E'],\n      );\n      expect(consoleErrorMock.callCount()).to.equal(0);\n    });\n\n    it('selects the clicked option', () => {\n      const handleChange = spy();\n      const { getAllByRole } = render(<Autocomplete {...defaultProps} onChange={handleChange} />);\n      const option = getAllByRole('option')[1];\n      expect(option).to.have.text('D');\n      fireEvent.click(option);\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal(data[3]);\n    });\n\n    it('selects the highlighted option with the keyboard', () => {\n      const handleChange = spy();\n      render(<Autocomplete {...defaultProps} autoComplete onChange={handleChange} />);\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      expect(document.activeElement.value).to.equal('D');\n      fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal(data[3]);\n    });\n\n    it('selects the highlighted option on blur with autoSelect', () => {\n      const handleChange = spy();\n      render(<Autocomplete {...defaultProps} autoSelect onChange={handleChange} />);\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      document.activeElement.blur();\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal(data[3]);\n    });\n\n    it('keeps the order of the options without groupBy', () => {\n      const { getByRole } = render(<Autocomplete {...defaultProps} groupBy={undefined} />);\n      expect(getItems(getByRole('listbox'))).to.deep.equal(data.map(option => option.value));\n    });\n  });\n\n  describe('prop: getOptionLabel', () => {"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js",
 "content": "import React from 'react';\nimport { expect } from 'chai';\nimport { createClientRender } from 'test/utils/createClientRender';\nimport useAutocomplete from './useAutocomplete';\n\ndescribe('useAutocomplete', () => {\n  const render = createClientRender();\n\n  function getGroupedOptions(props) {\n    let result;\n    function Test() {\n      const { groupedOptions, getRootProps, getInputProps } = useAutocomplete({\n        getOptionLabel: option => option.value,\n        open: true,\n        ...props,\n      });\n      result = groupedOptions;\n      return (\n        <div {...getRootProps()}>\n          <input {...getInputProps()} />\n        </div>\n      );\n    }\n    render(<Test />);\n    return result;\n  }\n\n  it('returns one entry per group, with the index of its first option', () => {\n    const [A, B, C, D, E, F, G] = [\n      { group: 1, value: 'A' },\n      { group: 2, value: 'B' },\n      { group: 2, value: 'C' },\n      { group: 1, value: 'D' },\n      { group: 3, value: 'E' },\n      { group: 2, value: 'F' },\n      { group: 1, value: 'G' },\n    ];\n    expect(\n      getGroupedOptions({ options: [A, B, C, D, E, F, G], groupBy: option => option.group }),\n    ).to.deep.equal([\n      { key: 1, index: 0, options: [A, D, G] },\n      { key: 2, index: 3, options: [B, C, F] },\n      { key: 3, index: 6, options: [E] },\n    ]);\n  });\n\n  it('returns an empty array without options', () => {\n    expect(getGroupedOptions({ options: [], groupBy: option => option.group })).to.deep.equal([]);\n  });\n});\n"
}
~~~

**Result 9**

~~~
Created /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -230 | cut -c1-200; grep -n \"renderGroup\" -A12 packages/material-ui-lab/src/Autocomplete/Autocomplete.js | head -40",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 124 (went idle without ending and was stopped), 125.8s

  1) <Autocomplete />
       prop: groupBy
         groups the options and preserves the order in each group:

      AssertionError: expected [ '1A', '2BC', '1D' ] to deeply equal [ '1', 'A', 'D', '2', 'B', 'C' ]
      + expected - actual

       [
      -  "1A"
      -  "2BC"
      -  "1D"
      +  "1"
      +  "A"
      +  "D"
      +  "2"
      +  "B"
      +  "C"
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:967:54)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       prop: groupBy
         groups interleaved options with consecutive indexes:

      AssertionError: expected [ '1A', '2BC', '1D', '3E', '2F', '1G' ] to deeply equal [ Array(10) ]
      + expected - actual

       [
      -  "1A"
      -  "2BC"
      -  "1D"
      -  "3E"
      -  "2F"
      -  "1G"
      +  "1"
      +  "A"
      +  "D"
      +  "G"
      +  "2"
      +  "B"
      +  "C"
      +  "F"
      +  "3"
      +  "E"
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:973:54)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       prop: groupBy
         groups the options left after filtering:

      AssertionError: expected [ '2BC', '1D', '3E', '2F', '1G' ] to deeply equal [ Array(9) ]
      + expected - actual

       [
      -  "2BC"
      -  "1D"
      -  "3E"
      -  "2F"
      -  "1G"
      +  "2"
      +  "B"
      +  "C"
      +  "F"
      +  "1"
      +  "D"
      +  "G"
      +  "3"
      +  "E"
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:995:54)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       prop: groupBy
         groups keys that are rendered as the same header:

      AssertionError: expected [ '1A', '__proto__B', 'C', '1D', 'E' ] to deeply equal [ Array(8) ]
      + expected - actual

       [
      -  "1A"
      -  "__proto__B"
      +  "1"
      +  "A"
      +  "D"
      +  "__proto__"
      +  "B"
      +  ""
         "C"
      -  "1D"
         "E"
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1013:54)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       prop: groupBy
         selects the clicked option:

      AssertionError: expected li#mui-autocomplete-54127-option-1.MuiAutocomplete-option[tabindex="-1"][role="option"][data-option-index="1"][aria-disabled="false"][aria-selected="false"] to have text
      + expected - actual

      -B
      +D

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1023:30)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       prop: groupBy
         selects the highlighted option with the keyboard:

      AssertionError: expected 'B' to equal 'D'
      + expected - actual

      -B
      +D

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1034:47)
      at processImmediate (node:internal/timers:466:21)

  7) <Autocomplete />
       prop: groupBy
         selects the highlighted option on blur with autoSelect:

      AssertionError: expected { group: 2, value: 'B' } to equal { group: 1, value: 'D' }
      + expected - actual

       {
      -  "group": 2
      -  "value": "B"
      +  "group": 1
      +  "value": "D"
       }

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1047:42)
      at processImmediate (node:internal/timers:466:21)

  8) useAutocomplete
       returns one entry per group, with the index of its first option:

      AssertionError: expected [ Array(6) ] to deeply equal [ Array(3) ]
      + expected - actual

             {
               "group": 1
               "value": "A"
             }
      +      {
      +        "group": 1
      +        "value": "D"
      +      }
      +      {
      +        "group": 1
      +        "value": "G"
      +      }
           ]
         }
         {
      -    "index": 1
      +    "index": 3
           "key": 2
           "options": [
             {
               "group": 2
--
             {
               "group": 2
               "value": "C"
             }
      -    ]
      -  }
      -  {
      -    "index": 3
      -    "key": 1
      -    "options": [
             {
      -        "group": 1
      -        "value": "D"
      +        "group": 2
      +        "value": "F"
             }
           ]
         }
         {
      -    "index": 4
      +    "index": 6
           "key": 3
           "options": [
             {
               "group": 3
               "value": "E"
             }
           ]
         }
      -  {
      -    "index": 5
      -    "key": 2
      -    "options": [
      -      {
      -        "group": 2
      -        "value": "F"
      -      }
      -    ]
      -  }
      -  {
      -    "index": 6
      -    "key": 1
      -    "options": [
      -      {
      -        "group": 1
      -        "value": "G"
      -      }
      -    ]
      -  }
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js:40:15)
      at processImmediate (node:internal/timers:466:21)



265:    renderGroup: renderGroupProp,
266-    renderInput,
267-    renderOption: renderOptionProp,
268-    renderTags,
269-    size = 'medium',
270-    value: valueProp,
271-    ...other
272-  } = props;
273-  /* eslint-enable no-unused-vars */
274-
275-  const PopperComponent = disablePortal ? DisablePortal : PopperComponentProp;
276-
277-  const {
--
332:  const renderGroup = renderGroupProp || defaultRenderGroup;
333-  const renderOption = renderOptionProp || getOptionLabel;
334-
335-  const renderListOption = (option, index) => {
336-    const optionProps = getOptionProps({ option, index });
337-
338-    return (
339-      <li {...optionProps} className={classes.option}>
340-        {renderOption(option, {
341-          selected: optionProps['aria-selected'],
342-          inputValue,
343-        })}
344-      </li>
--
437:                    return renderGroup({
438-                      key: option.key,
439-                      children: option.options.map((option2, index2) =>
440-                        renderListOption(option2, option.index + index2),
441-                      ),
442-                    });
443-                  }
444-                  return renderListOption(option, index);
445-                })}
446-              </ListboxComponent>
447-            ) : null}
448-          </PaperComponent>

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The failures all share the issue's cause, but my helper wrongly assumed flat markup, since each group is one `<li>`. I'll fix that expectation, then group once right after filtering so every index lookup uses the displayed order.


~~~

#### 11. bash

~~~
cd /testbed; grep -n "const filteredOptions = popupOpen" -B3 -A22 packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; grep -rn "new Map()" packages/material-ui-styles/src packages/material-ui/src | grep -v test | head -4
~~~

**Result 11**

~~~
exit code 0, 0.2s
267-
268-  let popupOpen = open;
269-
270:  const filteredOptions = popupOpen
271-    ? filterOptions(
272-        options.filter(option => {
273-          if (
274-            filterSelectedOptions &&
275-            (multiple ? value : [value]).some(
276-              value2 => value2 !== null && getOptionSelected(option, value2),
277-            )
278-          ) {
279-            return false;
280-          }
281-          return true;
282-        }),
283-        // we use the empty string to manipulate `filterOptions` to not filter any options
284-        // i.e. the filter predicate always returns true
285-        { inputValue: inputValueIsSelectedValue ? '' : inputValue },
286-      )
287-    : [];
288-
289-  popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;
290-
291-  const focusTag = useEventCallback(tagToFocus => {
292-    if (tagToFocus === -1) {
packages/material-ui-styles/src/ServerStyleSheets/ServerStyleSheets.js:13:    const sheetsManager = new Map();
packages/material-ui-styles/src/StylesProvider/StylesProvider.js:18:export const sheetsManager = new Map();
packages/material-ui-styles/src/makeStyles/multiKeyStore.js:8:      subCache = new Map();
packages/material-ui/src/Tabs/Tabs.js:123:  const valueToIndex = new Map();

~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "const defaultFilterOptions = createFilterOptions();\n",
 "new": "// Gather the options that share the same group, wherever they are in the list.\n// The groups are sorted by first appearance, the order of the options is preserved in each group.\nfunction groupOptions(options, groupBy) {\n  const groups = [];\n  const groupByKey = new Map();\n\n  options.forEach(option => {\n    const key = groupBy(option);\n    // The key is used as a React key and as a header, 1 and '1' are the same group.\n    const id = String(key);\n    let group = groupByKey.get(id);\n\n    if (!group) {\n      group = { key, index: 0, options: [] };\n      groupByKey.set(id, group);\n      groups.push(group);\n    }\n\n    group.options.push(option);\n  });\n\n  // The index of a group is the index of its first option in the displayed list.\n  let index = 0;\n  groups.forEach(group => {\n    group.index = index;\n    index += group.options.length;\n  });\n\n  return groups;\n}\n\nconst defaultFilterOptions = createFilterOptions();\n"
}
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "  const filteredOptions = popupOpen\n",
 "new": "  let filteredOptions = popupOpen\n"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "    : [];\n\n  popupOpen = freeSolo",
 "new": "    : [];\n\n  let groupedOptions = filteredOptions;\n  if (groupBy) {\n    groupedOptions = groupOptions(filteredOptions, groupBy);\n    // Keep the options in the order they are displayed, they are accessed by index.\n    filteredOptions = groupedOptions.reduce((acc, group) => acc.concat(group.options), []);\n  }\n\n  popupOpen = freeSolo"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "  let groupedOptions = filteredOptions;\n  if (groupBy) {\n    groupedOptions = filteredOptions.reduce((acc, option, index) => {\n      const key = groupBy(option);\n\n      if (acc.length > 0 && acc[acc.length - 1].key === key) {\n        acc[acc.length - 1].options.push(option);\n      } else {\n        acc.push({\n          key,\n          index,\n          options: [option],\n        });\n      }\n\n      return acc;\n    }, []);\n  }\n\n",
 "new": ""
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "to.deep.equal(['1', 'A', 'D', '2', 'B', 'C']);",
 "new": "to.deep.equal(['1AD', '2BC']);"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "to.deep.equal(\n        ['1', 'A', 'D', 'G', '2', 'B', 'C', 'F', '3', 'E'],\n      );",
 "new": "to.deep.equal(['1ADG', '2BCF', '3E']);"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "to.deep.equal(\n        ['2', 'B', 'C', 'F', '1', 'D', 'G', '3', 'E'],\n      );",
 "new": "to.deep.equal(['2BCF', '1DG', '3E']);"
}
~~~

**Result 18**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "to.deep.equal(\n        ['1', 'A', 'D', '__proto__', 'B', '', 'C', 'E'],\n      );",
 "new": "to.deep.equal(['1AD', '__proto__B', 'CE']);"
}
~~~

**Result 19**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -60 | cut -c1-200; npx eslint packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete; npx prettier --check packages/material-ui-lab/src/useAutocomplete/*.js packages/material-ui-lab/src/Autocomplete/*.js; git diff -- packages/material-ui-lab/src/useAutocomplete",
 "timeout_s": 300
}
~~~

**Result 20**

~~~
exit code 0, 18.7s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․

  63 passing (5s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index 4037be9ee..e367538aa 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -72,6 +72,37 @@ function findIndex(array, comp) {
   return -1;
 }

+// Gather the options that share the same group, wherever they are in the list.
+// The groups are sorted by first appearance, the order of the options is preserved in each group.
+function groupOptions(options, groupBy) {
+  const groups = [];
+  const groupByKey = new Map();
+
+  options.forEach(option => {
+    const key = groupBy(option);
+    // The key is used as a React key and as a header, 1 and '1' are the same group.
+    const id = String(key);
+    let group = groupByKey.get(id);
+
+    if (!group) {
+      group = { key, index: 0, options: [] };
+      groupByKey.set(id, group);
+      groups.push(group);
+    }
+
+    group.options.push(option);
+  });
+
+  // The index of a group is the index of its first option in the displayed list.
+  let index = 0;
+  groups.forEach(group => {
+    group.index = index;
+    index += group.options.length;
+  });
+
+  return groups;
+}
+
 const defaultFilterOptions = createFilterOptions();

 // Number of options to jump in list box when pageup and pagedown keys are used.
@@ -267,7 +298,7 @@ export default function useAutocomplete(props) {

   let popupOpen = open;

-  const filteredOptions = popupOpen
+  let filteredOptions = popupOpen
     ? filterOptions(
         options.filter(option => {
           if (
@@ -286,6 +317,13 @@ export default function useAutocomplete(props) {
       )
     : [];

+  let groupedOptions = filteredOptions;
+  if (groupBy) {
+    groupedOptions = groupOptions(filteredOptions, groupBy);
+    // Keep the options in the order they are displayed, they are accessed by index.
+    filteredOptions = groupedOptions.reduce((acc, group) => acc.concat(group.options), []);
+  }
+
   popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;

   const focusTag = useEventCallback(tagToFocus => {
@@ -780,25 +818,6 @@ export default function useAutocomplete(props) {
   let dirty = freeSolo && inputValue.length > 0;
   dirty = dirty || (multiple ? value.length > 0 : value !== null);

-  let groupedOptions = filteredOptions;
-  if (groupBy) {
-    groupedOptions = filteredOptions.reduce((acc, option, index) => {
-      const key = groupBy(option);
-
-      if (acc.length > 0 && acc[acc.length - 1].key === key) {
-        acc[acc.length - 1].options.push(option);
-      } else {
-        acc.push({
-          key,
-          index,
-          options: [option],
-        });
-      }
-
-      return acc;
-    }, []);
-  }
-
   return {
     getRootProps: (other = {}) => ({
       'aria-owns': popupOpen ? `${id}-popup` : null,

~~~

**Assistant**

~~~
`Autocomplete` now puts options with the same `groupBy` value under one header, even when they are scattered through the list. The issue's first example renders as `1: A D` and `2: B C`, with no duplicate-key warning.

**The fix:** it is all in `packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js`.
- Groups appear in the order their first option appears, and options keep their original order within each group. Your `options` array is not changed.
- For the issue's longer example, `groupedOptions` has the shape the issue asks for, with group indexes 0, 3 and 6.
- The issue's suggested code would have shown the right groups but selected the wrong option. Click, Enter, `autoSelect` and `autoComplete` look options up by position in the ungrouped list, so clicking "D" would have picked "B". They now use the displayed order.
- Values that print the same, such as `1` and `'1'`, count as one group, because they would share a header and a React key.

**Tests:** I added cases to `Autocomplete.test.js` and a new `useAutocomplete.test.js`. They cover both issue examples, filtering, each way of selecting, unusual keys, and lists without `groupBy`. These two files pass (63 tests), and lint and formatting are clean. I didn't run the rest of the test suite.

No public types changed, so the `.d.ts` files are untouched and I didn't run a type-check.
~~~

Session completed.
