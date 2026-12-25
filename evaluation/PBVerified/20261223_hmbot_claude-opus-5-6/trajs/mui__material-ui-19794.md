# mui__material-ui-19794

Local evaluation result: resolved.

Submitted patch SHA-256: `da684f4c42f995515d496bf367ba1606df94bf7478b0fc33f63bc7d49fd4b9b3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n '"test\|"typescript\|"docs:api\|"version"' package.json; ls packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete; cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git log --oneline -15 -- packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 1**

~~~
exit code 0, 1.3s
eec5b6086 [Framer] Release v1.1.0 (#19800)
670b858d3 [Tooltip] Add enterNextDelay prop (#19766)
e12d0dc78 [CardMedia] Fix propTypes to allow `component` prop (#19790)
 M package.json
 M yarn.lock
?? custom-reporter.js
2:  "version": "4.9.3",
9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
33:    "test": "yarn lint && yarn typescript && yarn test:coverage",
34:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
35:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
36:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
37:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
38:    "test:umd": "node packages/material-ui/test/umd/run.js",
39:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
40:    "test:watch": "yarn test:unit --watch",
41:    "typescript": "lerna run typescript --parallel"
142:    "typescript": "3.2.4",
143:    "typescript-to-proptypes": "^1.4.0",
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
/* eslint-disable no-constant-condition */
import React from 'react';
import PropTypes from 'prop-types';
import { setRef, useEventCallback, useControlled } from '@material-ui/core/utils';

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
    limit,
  } = config;

  return (options, { inputValue }) => {
    let input = trim ? inputValue.trim() : inputValue;
    if (ignoreCase) {
      input = input.toLowerCase();
    }
    if (ignoreAccents) {
      input = stripDiacritics(input);
    }
    const filteredOptions = options.filter(option => {
      let candidate = stringify(option);
      if (ignoreCase) {
        candidate = candidate.toLowerCase();
      }
      if (ignoreAccents) {
        candidate = stripDiacritics(candidate);
      }

      return matchFrom === 'start' ? candidate.indexOf(input) === 0 : candidate.indexOf(input) > -1;
    });

    return typeof limit === 'number' ? filteredOptions.slice(0, limit) : filteredOptions;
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
    defaultValue = props.multiple ? [] : null,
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
    options,
    selectOnFocus = !props.freeSolo,
    value: valueProp,
    componentName = 'useAutocomplete',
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
      prev.removeAttribute
...[14775 characters omitted]...
dex'));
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

    // Automatically select the first option as the listbox become visible.
    if (highlightedIndexRef.current === -1 && autoHighlight) {
      changeHighlightedIndex('reset', 'next');
    } else {
      // Restore the focus to the correct option.
      setHighlightedIndex(highlightedIndexRef.current);
    }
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
    if (event.target.getAttribute('id') !== id) {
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

      if (selectOnFocus) {
        inputRef.current.select();
      }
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
    const result = [];

    // used to keep track of key and indexes in the result array
    const indexByKey = new Map();
    let currentResultIndex = 0;

    filteredOptions.forEach(option => {
      const key = groupBy(option);
      if (indexByKey.get(key) === undefined) {
        indexByKey.set(key, currentResultIndex);
        result.push({
          key,
          options: [],
        });
        currentResultIndex += 1;
      }
      result[indexByKey.get(key)].options.push(option);
    });

    // now we can add the `index` property based on the options length
    let indexCounter = 0;
    result.forEach(option => {
      option.index = indexCounter;
      indexCounter += option.options.length;
    });

    groupedOptions = result;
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
   * The component name that is using this hook. Used for warnings.
   */
  componentName: PropTypes.string,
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
   * @param {object} event The event source of the callback.
   * @param {string} value The new value of the text input.
   * @param {string} reason One of "input" (user input) or "reset" (programmatic change).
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

#### 3. bash

~~~
cd /testbed; sed -n 200,520p packages/material-ui-lab/src/Autocomplete/Autocomplete.js
~~~

**Result 2**

~~~
exit code 0, 0.5s
import React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { spy } from 'sinon';
import { createClientRender, fireEvent } from 'test/utils/createClientRender';
import { createFilterOptions } from '../useAutocomplete/useAutocomplete';
import Autocomplete from './Autocomplete';
import TextField from '@material-ui/core/TextField';

describe('<Autocomplete />', () => {
  let mount;
  let classes;
  const render = createClientRender();
  const defaultProps = {
    options: [],
  };

  before(() => {
    classes = getClasses(<Autocomplete {...defaultProps} renderInput={() => null} />);
    mount = createMount({ strict: true });
  });

  describeConformance(<Autocomplete {...defaultProps} renderInput={() => null} />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'div',
    after: () => mount.cleanUp(),
  }));

  describe('combobox', () => {
    it('should clear the input when blur', () => {
      const { getByRole } = render(
        <Autocomplete {...defaultProps} renderInput={params => <TextField {...params} />} />,
      );
      const input = getByRole('textbox');
      input.focus();
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      expect(input.value).to.equal('a');
      document.activeElement.blur();
      expect(input.value).to.equal('');
    });

    it('should apply the icon classes', () => {
      const { container } = render(
        <Autocomplete {...defaultProps} renderInput={params => <TextField {...params} />} />,
      );
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasClearIcon);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
    });
  });

  describe('prop: autoHighlight', () => {
    it('should set the focus on the first item', () => {
      const options = ['one', 'two'];
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          freeSolo
          autoHighlight
          options={options}
          renderInput={params => <TextField autoFocus {...params} />}
        />,
      );

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      fireEvent.change(document.activeElement, { target: { value: 'oo' } });
      fireEvent.change(document.activeElement, { target: { value: 'o' } });
      checkHighlightIs('one');
    });
  });

  describe('prop: autoSelect', () => {
    it('should not clear on blur when value does not match any option', () => {
      const handleChange = spy();
      const options = ['one', 'two'];

      render(
        <Autocomplete
          {...defaultProps}
          freeSolo
          autoSelect
          options={options}
          onChange={handleChange}
          renderInput={params => <TextField autoFocus {...params} />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'o' } });
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.change(document.activeElement, { target: { value: 'oo' } });
      document.activeElement.blur();
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal('oo');
    });

    it('should add new value when autoSelect & multiple on blur', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      render(
        <Autocomplete
          {...defaultProps}
          autoSelect
          multiple
          value={[options[0]]}
          options={options}
          onChange={handleChange}
          renderInput={params => <TextField autoFocus {...params} />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 't' } });
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      document.activeElement.blur();
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal(options);
    });

    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          {...defaultProps}
          autoSelect
          freeSolo
          multiple
          onChange={handleChange}
          renderInput={params => <TextField autoFocus {...params} />}
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      document.activeElement.blur();
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal(['a']);
    });
  });

  describe('prop: multiple', () => {
    it('should not crash', () => {
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          renderInput={params => <TextField {...params} />}
          multiple
        />,
      );
      const input = getByRole('textbox');
      input.focus();
      document.activeElement.blur();
      input.focus();
    });

    it('should remove the last option', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      const { container } = render(
        <Autocomplete
          {...defaultProps}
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
      cons
...[29219 characters omitted]...
ions`', () => {
      const filterOptions = createFilterOptions({});
      const { queryAllByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two', 'three']}
          renderInput={params => <TextField {...params} autoFocus />}
          filterOptions={filterOptions}
        />,
      );
      expect(queryAllByRole('option').length).to.equal(3);
    });
  });

  describe('prop: freeSolo', () => {
    it('pressing twice enter should not call onChange listener twice', () => {
      const handleChange = spy();
      const options = [{ name: 'foo' }];
      render(
        <Autocomplete
          {...defaultProps}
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

    it('should not delete exiting tag when try to add it twice', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      const { container } = render(
        <Autocomplete
          {...defaultProps}
          defaultValue={options}
          options={options}
          onChange={handleChange}
          freeSolo
          renderInput={params => <TextField {...params} autoFocus />}
          multiple
        />,
      );
      fireEvent.change(document.activeElement, { target: { value: 'three' } });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(container.querySelectorAll('[class*="MuiChip-root"]')).to.have.length(3);
      fireEvent.change(document.activeElement, { target: { value: 'three' } });
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      expect(container.querySelectorAll('[class*="MuiChip-root"]')).to.have.length(3);
    });

    it('should not fire change event until the IME is confirmed', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          {...defaultProps}
          freeSolo
          onChange={handleChange}
          renderInput={params => <TextField {...params} autoFocus />}
        />,
      );
      // Actual behavior when "あ" (Japanese) is entered on macOS/Safari with IME
      fireEvent.change(document.activeElement, { target: { value: 'あ' } });
      fireEvent.keyDown(document.activeElement, { key: 'Enter', keyCode: 229 });
      expect(handleChange.callCount).to.equal(0);
      fireEvent.keyDown(document.activeElement, { key: 'Enter', keyCode: 13 });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('あ');
    });
  });

  describe('prop: onInputChange', () => {
    it('provides a reason on input change', () => {
      const handleInputChange = spy();
      const options = [{ name: 'foo' }];
      render(
        <Autocomplete
          {...defaultProps}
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
          {...defaultProps}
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
          {...defaultProps}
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
          {...defaultProps}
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
          {...defaultProps}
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
          {...defaultProps}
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
          {...defaultProps}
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

  describe('prop: groupBy', () => {
    it('correctly groups options and preserves option order in each group', () => {
      const data = [
        { group: 1, value: 'A' },
        { group: 2, value: 'D' },
        { group: 2, value: 'E' },
        { group: 1, value: 'B' },
        { group: 3, value: 'G' },
        { group: 2, value: 'F' },
        { group: 1, value: 'C' },
      ];
      const { getAllByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={data}
          getOptionLabel={option => option.value}
          renderInput={params => <TextField {...params} autoFocus />}
          open
          groupBy={option => option.group}
        />,
      );

      const options = getAllByRole('option').map(el => el.textContent);
      expect(options).to.have.length(7);
      expect(options).to.deep.equal(['A', 'B', 'C', 'D', 'E', 'F', 'G']);
    });
  });
});
a5a378570 [Autocomplete] Warn when using wrong getOptionSelected (#19699)
fde234345 [docs] Fix typo in Autocomplete (#19775)
6ab24fd82 [Autocomplete] Improve freeSolo UX (#19663)
9c053f85f [Pagination] Second iteration (#19612)
337822c82 [Autocomplete] Make options required (#19648)
2d157cf58 [Autocomplete] Support limiting the amount of options (#19539)
6a61ec874 [Autocomplete] Fix unexpected clearing (#19511)
860fc72ef [Autocomplete] Should not fire change until IME is confirmed (#19499)
be457b79d [docs] Fix typo in Autocomplete CSS API (#19503)
bdebdfd48 [core] Batch small changes (#19416)
f649826b8 [Autocomplete] Update docs for defaultValue prop (#19431)
7648a6c68 [Autocomplete] Fix autoSelect logic (#19384)
0d56ff237 [Autocomplete] Fix group labels hiding items during keybd navigation (#19305)
a0abfca16 [Autocomplete] Add missing 'clear' to onInputChange typing (#19286)
d165216c3 [useAutocomplete] Add selectOnFocus prop (#19281)

~~~

**Result 3**

~~~
exit code 0, 0.3s
    paddingRight: 16,
    [theme.breakpoints.up('sm')]: {
      minHeight: 'auto',
    },
    '&[aria-selected="true"]': {
      backgroundColor: theme.palette.action.selected,
    },
    '&[data-focus="true"]': {
      backgroundColor: theme.palette.action.hover,
    },
    '&:active': {
      backgroundColor: theme.palette.action.selected,
    },
    '&[aria-disabled="true"]': {
      opacity: theme.palette.action.disabledOpacity,
      pointerEvents: 'none',
    },
  },
  /* Styles applied to the group's label elements. */
  groupLabel: {
    backgroundColor: theme.palette.background.paper,
    top: -8,
  },
  /* Styles applied to the group's ul elements. */
  groupUl: {
    padding: 0,
  },
});

function DisablePortal(props) {
  // eslint-disable-next-line react/prop-types
  const { anchorEl, open, ...other } = props;
  return <div {...other} />;
}

const Autocomplete = React.forwardRef(function Autocomplete(props, ref) {
  /* eslint-disable no-unused-vars */
  const {
    autoComplete = false,
    autoHighlight = false,
    autoSelect = false,
    blurOnSelect = false,
    ChipProps,
    classes,
    className,
    clearOnEscape = false,
    clearText = 'Clear',
    closeIcon = <CloseIcon fontSize="small" />,
    closeText = 'Close',
    debug = false,
    defaultValue = props.multiple ? [] : null,
    disableClearable = false,
    disableCloseOnSelect = false,
    disabled = false,
    disableListWrap = false,
    disableOpenOnFocus = false,
    disablePortal = false,
    filterOptions,
    filterSelectedOptions = false,
    forcePopupIcon = 'auto',
    freeSolo = false,
    getOptionDisabled,
    getOptionLabel = x => x,
    getOptionSelected,
    groupBy,
    id: idProp,
    includeInputInList = false,
    inputValue: inputValueProp,
    ListboxComponent = 'ul',
    ListboxProps,
    loading = false,
    loadingText = 'Loading…',
    multiple = false,
    noOptionsText = 'No options',
    onChange,
    onClose,
    onInputChange,
    onOpen,
    open,
    openText = 'Open',
    options,
    PaperComponent = Paper,
    PopperComponent: PopperComponentProp = Popper,
    popupIcon = <ArrowDropDownIcon />,
    renderGroup: renderGroupProp,
    renderInput,
    renderOption: renderOptionProp,
    renderTags,
    selectOnFocus = !props.freeSolo,
    size = 'medium',
    value: valueProp,
    ...other
  } = props;
  /* eslint-enable no-unused-vars */

  const PopperComponent = disablePortal ? DisablePortal : PopperComponentProp;

  const {
    getRootProps,
    getInputProps,
    getInputLabelProps,
    getPopupIndicatorProps,
    getClearProps,
    getTagProps,
    getListboxProps,
    getOptionProps,
    value,
    dirty,
    id,
    popupOpen,
    focused,
    focusedTag,
    anchorEl,
    setAnchorEl,
    inputValue,
    groupedOptions,
  } = useAutocomplete({ ...props, componentName: 'Autocomplete' });

  let startAdornment;

  if (multiple && value.length > 0) {
    const getCustomizedTagProps = params => ({
      className: clsx(classes.tag, {
        [classes.tagSizeSmall]: size === 'small',
      }),
      disabled,
      ...getTagProps(params),
    });

    if (renderTags) {
      startAdornment = renderTags(value, getCustomizedTagProps);
    } else {
      startAdornment = value.map((option, index) => (
        <Chip
          label={getOptionLabel(option)}
          size={size}
          {...getCustomizedTagProps({ index })}
          {...ChipProps}
        />
      ));
    }
  }

  const defaultRenderGroup = params => (
    <li key={params.key}>
      <ListSubheader className={classes.groupLabel} component="div">
        {params.key}
      </ListSubheader>
      <ul className={classes.groupUl}>{params.children}</ul>
    </li>
  );

  const renderGroup = renderGroupProp || defaultRenderGroup;
  const renderOption = renderOptionProp || getOptionLabel;

  const renderListOption = (option, index) => {
    const optionProps = getOptionProps({ option, index });

    return (
      <li {...optionProps} className={classes.option}>
        {renderOption(option, {
          selected: optionProps['aria-selected'],
          inputValue,
        })}
      </li>
    );
  };

  const hasClearIcon = !disableClearable && !disabled;
  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;

  return (
    <React.Fragment>
      <div
        ref={ref}
        className={clsx(
          classes.root,
          {
            [classes.focused]: focused,
            [classes.hasClearIcon]: hasClearIcon,
            [classes.hasPopupIcon]: hasPopupIcon,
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
                {hasClearIcon ? (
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
                ) : null}

                {hasPopupIcon ? (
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
   * - `touch` the input is blurred after a touch event.
   * - `mouse` the input is blurred after a mouse event.
   */
  blurOnSelect: PropTypes.oneOfType([PropTypes.oneOf(['mouse', 'touch']), PropTypes.bool]),
  /**
   * Props applied to the [`Chip`](/api/chip/) element.
   */
  ChipProps: PropTypes.object,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore

~~~

#### 4. bash

~~~
cd /testbed; sed -n 165,480p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.3s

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
      } else if (
        element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0) <
        listboxNode.scrollTop
      ) {
        listboxNode.scrollTop = element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0);
      }
    }
  }

  const [value, setValue] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: componentName,
  });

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
              )}, \`getOptionLabel\` returns: ${optionLabel}.`,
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

    setValue(newValue);
  };

  const selectNewValue = (event, newValue, origin = 'option') => {
    if (multiple) {
      const item = newValue;
      newValue = Array.isArray(value) ? [...value] : [];

      if (process.env.NODE_ENV !== 'production') {
        const matches = newValue.filter(val => getOptionSelected(item, val));

        if (matches.length > 1) {
          console.error(
            [
              'Material-UI: the `getOptionSelected` method of useAutocomplete do not handle the arguments correctly.',
              `The component expects a single value to match a given option but found ${
                matches.length
              } matches.`,
            ].join('\n'),
          );
        }
      }

      const itemIndex = findIndex(newValue, valueItem => getOptionSelected(item, valueItem));

      if (itemIndex === -1) {
        newValue.push(item);
      } else if (origin !== 'freeSolo') {
        newValue.splice(itemIndex, 1);
      }
    }

    resetInputValue(event, newValue);

    handleValue(event, newValue);
    if (!disableCloseOnSelect) {
      handleClose(event);
    }
  };

  function validTagIndex(index, direction) {
    if (index === -1) {
      return -1;
    }

    let nextFocus = index;


~~~

#### 5. bash

~~~
cd /testbed; sed -n 480,860p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 5**

~~~
exit code 0, 0.3s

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
        // Wait until IME is settled.
        if (event.which === 229) {
          break;
        }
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
          selectNewValue(event, inputValue, 'freeSolo');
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

    if (autoSelect && highlightedIndexRef.current !== -1 && popupOpen) {
      selectNewValue(event, filteredOptions[highlightedIndexRef.current]);
    } else if (autoSelect && freeSolo && inputValue !== '') {
      selectNewValue(event, inputValue, 'freeSolo');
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

    // Automatically select the first option as the listbox become visible.
    if (highlightedIndexRef.current === -1 && autoHighlight) {
      changeHighlightedIndex('reset', 'next');
    } else {
      // Restore the focus to the correct option.
      setHighlightedIndex(highlightedIndexRef.current);
    }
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
    if (event.target.getAttribute('id') !== id) {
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

      if (selectOnFocus) {
        inputRef.current.select();
      }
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
    const result = [];

    // used to keep track of key and indexes in the result array
    const indexByKey = new Map();
    let currentResultIndex = 0;

    filteredOptions.forEach(option => {
      const key = groupBy(option);
      if (indexByKey.get(key) === undefined) {
        indexByKey.set(key, currentResultIndex);
        result.push({
          key,
          options: [],
        });
        currentResultIndex += 1;
      }
      result[indexByKey.get(key)].options.push(option);
    });

    // now we can add the `index` property based on the options length
    let indexCounter = 0;
    result.forEach(option => {
      option.index = indexCounter;
      indexCounter += option.options.length;
    });

    groupedOptions = result;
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

~~~

#### 6. bash

~~~
cd /testbed; grep -n "describe(\|  it(" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git log --oneline -S'firstFocus' -- packages/material-ui-lab/src/useAutocomplete; grep -n "click input" -A75 packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; cat custom-reporter.js | head -20; git diff package.json; grep -rn "to.have.focus" test/utils | head
~~~

**Result 6**

~~~
exit code 0, 0.9s
12:describe('<Autocomplete />', () => {
34:  describe('combobox', () => {
35:    it('should clear the input when blur', () => {
47:    it('should apply the icon classes', () => {
56:  describe('prop: autoHighlight', () => {
57:    it('should set the focus on the first item', () => {
80:  describe('prop: autoSelect', () => {
81:    it('should not clear on blur when value does not match any option', () => {
103:    it('should add new value when autoSelect & multiple on blur', () => {
124:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
143:  describe('prop: multiple', () => {
144:    it('should not crash', () => {
158:    it('should remove the last option', () => {
176:    it('navigates between different tags', () => {
200:  it('should trigger a form expectedly', () => {
237:  describe('WAI-ARIA conforming markup', () => {
315:    it('should add and remove aria-activedescendant', () => {
339:  describe('when popup closed', () => {
340:    it('opens when the textbox is focused', () => {
353:    it('does not open on clear', () => {
376:      it(`opens on ${key} when focus is on the textbox without moving focus`, () => {
395:    it('does not clear the textbox on Escape', () => {
414:  describe('when popup open', () => {
415:    it('closes the popup if Escape is pressed ', () => {
432:    it('moves focus to the first option on ArrowDown', () => {
449:    it('moves focus to the last option on ArrowUp', () => {
468:  describe('prop: disableOpenOnFocus', () => {
469:    it('disables open on input focus', () => {
503:  describe('wrapping behavior', () => {
504:    it('wraps around when navigating the list by default', () => {
523:    it('selects the first item if on the last item and pressing up by default', () => {
542:    describe('prop: inlcudeInputInList', () => {
543:      it('considers the textbox the predessor of the first option when pressing Up', () => {
559:      it('considers the textbox the successor of the last option when pressing Down', () => {
576:    describe('prop: disableListWrap', () => {
577:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
596:      it('focuses the last item when pressing Up when no option is active', () => {
617:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
640:    describe('prop: disabled', () => {
641:      it('should disable the input', () => {
654:      it('should disable the popup button', () => {
666:      it('should not render the clear button', () => {
678:      it('should not apply the hasClearIcon class', () => {
692:    describe('prop: disableClearable', () => {
693:      it('should not render the clear button', () => {
709:  describe('warnings', () => {
718:    it('warn if getOptionLabel do not return a string', () => {
740:    it('warn if getOptionSelected match multiple values for a given option', () => {
771:  describe('prop: options', () => {
772:    it('should keep focus on selected option and not reset to top option when options updated', () => {
799:    it('should not select undefined ', () => {
820:  describe('enter', () => {
821:    it('select a single value when enter is pressed', () => {
839:    it('select multiple value when enter is pressed', () => {
861:  describe('prop: autoComplete', () => {
862:    it('add a completion string', () => {
884:  describe('click input', () => {
885:    it('toggles if empty', () => {
902:    it('selects all the first time', () => {
918:  describe('controlled', () => {
919:    it('controls the input value', () => {
946:    it('should fire the input change event before the change event', () => {
964:  describe('prop: filterOptions', () => {
965:    it('should ignore object keys by default', () => {
996:    it('limits the amount of rendered options when `limit` is set in `createFilterOptions`', () => {
1009:    it('does not limit the amount of rendered options when `limit` is not set in `createFilterOptions`', () => {
1023:  describe('prop: freeSolo', () => {
1024:    it('pressing twice enter should not call onChange listener twice', () => {
1045:    it('should not delete exiting tag when try to add it twice', () => {
1067:    it('should not fire change event until the IME is confirmed', () => {
1087:  describe('prop: onInputChange', () => {
1088:    it('provides a reason on input change', () => {
1106:    it('provides a reason on select reset', () => {
1126:  describe('prop: blurOnSelect', () => {
1127:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
1153:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
1177:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
1202:  describe('prop: getOptionLabel', () => {
1203:    it('is considered for falsy values when filtering the the list of options', () => {
1218:    it('is not considered for nullish values when filtering the list of options', () => {
1234:  describe('prop: groupBy', () => {
1235:    it('correctly groups options and preserves option order in each group', () => {
779dbcfe2 [Autocomplete] Improve focus logic (#18286)
884:  describe('click input', () => {
885-    it('toggles if empty', () => {
886-      const { getByRole } = render(
887-        <Autocomplete
888-          {...defaultProps}
889-          options={['one', 'two']}
890-          renderInput={params => <TextField {...params} />}
891-        />,
892-      );
893-      const textbox = getByRole('textbox');
894-      const combobox = getByRole('combobox');
895-      expect(combobox).to.have.attribute('aria-expanded', 'false');
896-      fireEvent.mouseDown(textbox);
897-      expect(combobox).to.have.attribute('aria-expanded', 'true');
898-      fireEvent.mouseDown(textbox);
899-      expect(combobox).to.have.attribute('aria-expanded', 'false');
900-    });
901-
902-    it('selects all the first time', () => {
903-      const { getByRole } = render(
904-        <Autocomplete
905-          {...defaultProps}
906-          value="one"
907-          options={['one', 'two']}
908-          renderInput={params => <TextField {...params} />}
909-        />,
910-      );
911-      const textbox = getByRole('textbox');
912-      fireEvent.click(textbox);
913-      expect(textbox.selectionStart).to.equal(0);
914-      expect(textbox.selectionEnd).to.equal(3);
915-    });
916-  });
917-
918-  describe('controlled', () => {
919-    it('controls the input value', () => {
920-      const handleChange = spy();
921-      function MyComponent() {
922-        const [, setInputValue] = React.useState('');
923-        const handleInputChange = (event, value) => {
924-          handleChange(value);
925-          setInputValue(value);
926-        };
927-        return (
928-          <Autocomplete
929-            {...defaultProps}
930-            inputValue=""
931-            onInputChange={handleInputChange}
932-            renderInput={params => <TextField {...params} autoFocus />}
933-          />
934-        );
935-      }
936-
937-      render(<MyComponent />);
938-
939-      expect(handleChange.callCount).to.equal(0);
940-      fireEvent.change(document.activeElement, { target: { value: 'a' } });
941-      expect(handleChange.callCount).to.equal(1);
942-      expect(handleChange.args[0][0]).to.equal('a');
943-      expect(document.activeElement.value).to.equal('');
944-    });
945-
946-    it('should fire the input change event before the change event', () => {
947-      const handleChange = spy();
948-      const handleInputChange = spy();
949-      render(
950-        <Autocomplete
951-          {...defaultProps}
952-          onChange={handleChange}
953-          onInputChange={handleInputChange}
954-          options={['foo']}
955-          renderInput={params => <TextField {...params} autoFocus />}
956-        />,
957-      );
958-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
959-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
var mocha = require("mocha");
var path = require("path");
function CustomReporter(runner) {
  mocha.reporters.Base.call(this, runner);
  var tests = [];
  var failures = [];
  runner.on("test end", function(test) {
    var fullTitle = test.fullTitle();
    var functionName = test.fn ? test.fn.toString().match(/^function\s*([^\s(]+)/m) : null;
    var testInfo = {
      title: test.title,
      file: path.relative(process.cwd(), test.file),
      suite: test.parent.title,
      fullTitle: fullTitle,
      functionName: functionName ? functionName[1] : "anonymous",
      status: test.state || "pending",
      duration: test.duration
    };
    if (test.err) {
      testInfo.error = {
diff --git a/package.json b/package.json
index 2678596db..8b4e1ca08 100644
--- a/package.json
+++ b/package.json
@@ -55,17 +55,20 @@
     "@testing-library/dom": "^6.8.1",
     "@testing-library/react": "^9.3.2",
     "@testing-library/react-hooks": "3.2.1",
-    "@types/chai": "^4.2.3",
-    "@types/chai-dom": "^0.0.8",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.3",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^8.0.0",
     "@types/glob": "^7.1.1",
     "@types/jsdom": "^16.1.0",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^7.0.1",
     "@types/prettier": "^1.18.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.9.3",
-    "@types/sinon": "^7.0.13",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "argos-cli": "^0.1.2",
     "babel-core": "^7.0.0-bridge.0",
     "babel-eslint": "^10.0.3",
@@ -104,7 +107,6 @@
     "fs-extra": "^8.1.0",
     "glob": "^7.1.2",
     "glob-gitignore": "^1.0.11",
-    "lodash": "^4.17.15",
     "jsdom": "^16.0.0",
     "karma": "^4.3.0",
     "karma-browserstack-launcher": "~1.4.0",
@@ -114,6 +116,7 @@
     "karma-sourcemap-loader": "^0.3.7",
     "karma-webpack": "^4.0.2",
     "lerna": "^3.16.4",
+    "lodash": "^4.17.15",
     "mocha": "^7.0.0",
     "node-fetch": "^ 2.6.0",
     "nyc": "^15.0.0",
test/utils/initMatchers.js:10:  // use as `.to.have.focus` to match `toHaveFocus` from `jest-dom`

~~~

**Solver note**

~~~
The popup stays open because handleClick skips focusing the input when it still holds a selection, so nothing can trigger a blur. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "      expect(textbox.selectionStart).to.equal(0);\n      expect(textbox.selectionEnd).to.equal(3);\n    });\n  });\n",
 "new": "      expect(textbox.selectionStart).to.equal(0);\n      expect(textbox.selectionEnd).to.equal(3);\n    });\n\n    it('should focus the input when clicking on the open action', () => {\n      const { getByRole, queryByTitle } = render(\n        <Autocomplete\n          {...defaultProps}\n          value=\"one\"\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      fireEvent.click(textbox);\n      expect(textbox).to.have.focus;\n      textbox.blur();\n\n      fireEvent.click(queryByTitle('Open'));\n      expect(textbox).to.have.focus;\n    });\n\n    [\n      ['default', {}],\n      ['disableOpenOnFocus', { disableOpenOnFocus: true }],\n      ['selectOnFocus={false}', { selectOnFocus: false }],\n      ['freeSolo', { freeSolo: true, forcePopupIcon: true }],\n    ].forEach(([name, props]) => {\n      it(`closes on blur when opened while the input text is selected: ${name}`, () => {\n        const { getByRole, queryByTitle } = render(\n          <Autocomplete\n            {...defaultProps}\n            defaultValue=\"one\"\n            options={['one', 'two']}\n            renderInput={params => <TextField {...params} />}\n            {...props}\n          />,\n        );\n        const textbox = getByRole('textbox');\n        const combobox = getByRole('combobox');\n        textbox.setSelectionRange(0, 3);\n\n        fireEvent.click(queryByTitle('Open'));\n        expect(combobox).to.have.attribute('aria-expanded', 'true');\n        expect(textbox).to.have.focus;\n\n        document.activeElement.blur();\n        expect(combobox).to.have.attribute('aria-expanded', 'false');\n      });\n    });\n\n    it('focuses the input without opening when clearing selected text', () => {\n      const { getByRole, queryByTitle } = render(\n        <Autocomplete\n          {...defaultProps}\n          defaultValue=\"one\"\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      textbox.setSelectionRange(0, 3);\n\n      fireEvent.click(queryByTitle('Clear'));\n      expect(textbox.value).to.equal('');\n      expect(textbox).to.have.focus;\n      expect(getByRole('combobox')).to.have.attribute('aria-expanded', 'false');\n    });\n\n    it('does not select the text again on the following clicks', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          value=\"one\"\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      fireEvent.click(textbox);\n      textbox.setSelectionRange(1, 1);\n      fireEvent.click(textbox);\n      expect(textbox.selectionStart).to.equal(1);\n      expect(textbox.selectionEnd).to.equal(1);\n    });\n  });\n"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -120",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 130.7s
      +  id="mui-autocomplete-12340"
      +  spellcheck="false"
      +  type="text"
      +  value="one"
      +/>

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:957:9)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       click input
         focuses the input without opening when clearing selected text:

      AssertionError: focus expected '\u001b[36m<input\u001b[39m\n  \u001b[33maria-autocomplete\u001b[39m=\u001b[32m"list"\u001b[39m\n  \u001b[33maria-invalid\u001b[39m=\u001b[32m"false"\u001b[39m\n  \u001b[33mautocapitalize\u001b[39m=\u001b[32m"none"\u001b[39m\n  \u001b[33mautocomplete\u001b[39m=\u001b[32m"off"\u001b[39m\n  \u001b[33mclass\u001b[39m=\u001b[32m"MuiInputBase-input MuiInput-input MuiAutocomplete-input MuiAutocomplete-inputFocused MuiInputBase-inputAdornedEnd"\u001b[39m\n  \u001b[33mid\u001b[39m=\u001b[32m"mui-autocomplete-38736"\u001b[39m\n  \u001b[33mspellcheck\u001b[39m=\u001b[32m"false"\u001b[39m\n  \u001b[33mtype\u001b[39m=\u001b[32m"text"\u001b[39m\n  \u001b[33mvalue\u001b[39m=\u001b[32m""\u001b[39m\n\u001b[36m/>\u001b[39m', but '\u001b[36m<body>\u001b[39m\n  \u001b[36m<div>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33maria-expanded\u001b[39m=\u001b[32m"false"\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiAutocomplete-root MuiAutocomplete-hasClearIcon MuiAutocomplete-hasPopupIcon"\u001b[39m\n      \u001b[33mrole\u001b[39m=\u001b[32m"combobox"\u001b[39m\n    \u001b[36m>\u001b[39m\n      \u001b[36m<div\u001b[39m\n        \u001b[33mclass\u001b[39m=\u001b[32m"MuiFormControl-root MuiTextField-root"\u001b[39m\n      \u001b[36m>\u001b[39m\n        \u001b[36m<div\u001b[39m\n          \u001b[33mclass\u001b[39m=\u001b[32m"MuiInputBase-root MuiInput-root MuiInput-underline MuiAutocomplete-inputRoot MuiInputBase-formControl MuiInput-formControl MuiInputBase-adornedEnd"\u001b[39m\n        \u001b[36m>\u001b[39m\n          \u001b[36m<input\u001b[39m\n            \u001b[33maria-autocomplete\u001b[39m=\u001b[32m"list"\u001b[39m\n            \u001b[33maria-invalid\u001b[39m=\u001b[32m"false"\u001b[39m\n            \u001b[33mautocapitalize\u001b[39m=\u001b[32m"none"\u001b[39m\n            \u001b[33mautocomplete\u001b[39m=\u001b[32m"off"\u001b[39m\n            \u001b[33mclass\u001b[39m=\u001b[32m"MuiInputBase-input MuiInput-input MuiAutocomplete-input MuiAutocomplete-inputFocused MuiInputBase-inputAdornedEnd"\u001b[39m\n            \u001b[33mid\u001b[39m=\u001b[32m"mui-autocomplete-38736"\u001b[39m\n            \u001b[33mspellcheck\u001b[39m=\u001b[32m"false"\u001b[39m\n            \u001b[33mtype\u001b[39m=\u001b[32m"text"\u001b[39m\n            \u001b[33mvalue\u001b[39m=\u001b[32m""\u001b[39m\n          \u001b[36m/>\u001b[39m\n          \u001b[36m<div\u001b[39m\n            \u001b[33mclass\u001b[39m=\u001b[32m"MuiAutocomplete-endAdornment"\u001b[39m\n          \u001b[36m>\u001b[39m\n            \u001b[36m<button\u001b[39m\n              \u001b[33maria-label\u001b[39m=\u001b[32m"Clear"\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiButtonBase-root MuiIconButton-root MuiAutocomplete-clearIndicator"\u001b[39m\n              \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n              \u001b[33mtitle\u001b[39m=\u001b[32m"Clear"\u001b[39m\n              \u001b[33mtype\u001b[39m=\u001b[32m"button"\u001b[39m\n            \u001b[36m>\u001b[39m\n              \u001b[36m<span\u001b[39m\n                \u001b[33mclass\u001b[39m=\u001b[32m"MuiIconButton-label"\u001b[39m\n              \u001b[36m>\u001b[39m\n                \u001b[36m<svg\u001b[39m\n                  \u001b[33maria-hidden\u001b[39m=\u001b[32m"true"\u001b[39m\n                  \u001b[33mclass\u001b[39m=\u001b[32m"MuiSvgIcon-root MuiSvgIcon-fontSizeSmall"\u001b[39m\n                  \u001b[33mdata-mui-test\u001b[39m=\u001b[32m"CloseIcon"\u001b[39m\n                  \u001b[33mfocusable\u001b[39m=\u001b[32m"false"\u001b[39m\n                  \u001b[33mrole\u001b[39m=\u001b[32m"presentation"\u001b[39m\n                  \u001b[33mviewBox\u001b[39m=\u001b[32m"0 0 24 24"\u001b[39m\n                \u001b[36m>\u001b[39m\n                  \u001b[36m<path\u001b[39m\n                    \u001b[33md\u001b[39m=\u001b[32m"M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"\u001b[39m\n                  \u001b[36m/>\u001b[39m\n                \u001b[36m</svg>\u001b[39m\n              \u001b[36m</span>\u001b[39m\n              \u001b[36m<span\u001b[39m\n                \u001b[33mclass\u001b[39m=\u001b[32m"MuiTouchRipple-root"\u001b[39m\n              \u001b[36m/>\u001b[39m\n            \u001b[36m</button>\u001b[39m\n            \u001b[36m<button\u001b[39m\n              \u001b[33maria-label\u001b[39m=\u001b[32m"Open"\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiButtonBase-root MuiIconButton-root MuiAutocomplete-popupIndicator"\u001b[39m\n              \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n              \u001b[33mtitle\u001b[39m=\u001b[32m"Open"\u001b[39m\n              \u001b[33mtype\u001b[39m=\u001b[32m"button"\u001b[39m\n            \u001b[36m>\u001b[39m\n              \u001b[36m<span\u001b[39m\n                \u001b[33mclass\u001b[39m=\u001b[32m"MuiIconButton-label"\u001b[39m\n              \u001b[36m>\u001b[39m\n                \u001b[36m<svg\u001b[39m\n                  \u001b[33maria-hidden\u001b[39m=\u001b[32m"true"\u001b[39m\n                  \u001b[33mclass\u001b[39m=\u001b[32m"MuiSvgIcon-root"\u001b[39m\n                  \u001b[33mdata-mui-test\u001b[39m=\u001b[32m"ArrowDropDownIcon"\u001b[39m\n                  \u001b[33mfocusable\u001b[39m=\u001b[32m"false"\u001b[39m\n                  \u001b[33mrole\u001b[39m=\u001b[32m"presentation"\u001b[39m\n                  \u001b[33mviewBox\u001b[39m=\u001b[32m"0 0 24 24"\u001b[39m\n                \u001b[36m>\u001b[39m\n                  \u001b[36m<path\u001b[39m\n                    \u001b[33md\u001b[39m=\u001b[32m"M7 10l5 5 5-5z"\u001b[39m\n                  \u001b[36m/>\u001b[39m\n                \u001b[36m</svg>\u001b[39m\n              \u001b[36m</span>\u001b[39m\n              \u001b[36m<span\u001b[39m\n                \u001b[33mclass\u001b[39m=\u001b[32m"MuiTouchRipple-root"\u001b[39m\n              \u001b[36m/>\u001b[39m\n            \u001b[36m</button>\u001b[39m\n          \u001b[36m</div>\u001b[39m\n        \u001b[36m</div>\u001b[39m\n      \u001b[36m</div>\u001b[39m\n    \u001b[36m</div>\u001b[39m\n  \u001b[36m</div>\u001b[39m\n\u001b[36m</body>\u001b[39m' was instead
      + expected - actual

      -<body>
      -  <div>
      -    <div
      -      aria-expanded="false"
      -      class="MuiAutocomplete-root MuiAutocomplete-hasClearIcon MuiAutocomplete-hasPopupIcon"
      -      role="combobox"
      -    >
      -      <div
      -        class="MuiFormControl-root MuiTextField-root"
      -      >
      -        <div
      -          class="MuiInputBase-root MuiInput-root MuiInput-underline MuiAutocomplete-inputRoot MuiInputBase-formControl MuiInput-formControl MuiInputBase-adornedEnd"
      -        >
      -          <input
      -            aria-autocomplete="list"
      -            aria-invalid="false"
      -            autocapitalize="none"
      -            autocomplete="off"
      -            class="MuiInputBase-input MuiInput-input MuiAutocomplete-input MuiAutocomplete-inputFocused MuiInputBase-inputAdornedEnd"
      -            id="mui-autocomplete-38736"
      -            spellcheck="false"
      -            type="text"
      -            value=""
      -          />
      -          <div
      -            class="MuiAutocomplete-endAdornment"
      -          >
      -            <button
      -              aria-label="Clear"
      -              class="MuiButtonBase-root MuiIconButton-root MuiAutocomplete-clearIndicator"
      -              tabindex="-1"
      -              title="Clear"
      -              type="button"
      -            >
      -              <span
      -                class="MuiIconButton-label"
      -              >
      -                <svg
      -                  aria-hidden="true"
      -                  class="MuiSvgIcon-root MuiSvgIcon-fontSizeSmall"
      -                  data-mui-test="CloseIcon"
      -                  focusable="false"
      -                  role="presentation"
      -                  viewBox="0 0 24 24"
      -                >
      -                  <path
      -                    d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"
      -                  />
      -                </svg>
      -              </span>
      -              <span
      -                class="MuiTouchRipple-root"
      -              />
      -            </button>
      -            <button
      -              aria-label="Open"
      -              class="MuiButtonBase-root MuiIconButton-root MuiAutocomplete-popupIndicator"
      -              tabindex="-1"
      -              title="Open"
      -              type="button"
      -            >
      -              <span
      -                class="MuiIconButton-label"
      -              >
      -                <svg
      -                  aria-hidden="true"
      -                  class="MuiSvgIcon-root"
      -                  data-mui-test="ArrowDropDownIcon"
      -                  focusable="false"
      -                  role="presentation"
      -                  viewBox="0 0 24 24"
      -                >
      -                  <path
      -                    d="M7 10l5 5 5-5z"
      -                  />
      -                </svg>
      -              </span>
      -              <span
      -                class="MuiTouchRipple-root"
      -              />
      -            </button>
      -          </div>
      -        </div>
      -      </div>
      -    </div>
      -  </div>
      -</body>
      +<input
      +  aria-autocomplete="list"
      +  aria-invalid="false"
      +  autocapitalize="none"
      +  autocomplete="off"
      +  class="MuiInputBase-input MuiInput-input MuiAutocomplete-input MuiAutocomplete-inputFocused MuiInputBase-inputAdornedEnd"
      +  id="mui-autocomplete-38736"
      +  spellcheck="false"
      +  type="text"
      +  value=""
      +/>

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:978:7)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The six new focus and close cases fail for the expected reason: focus stays on `<body>`. Next is the fix.
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "  // Focus the input when first interacting with the combobox\n  const handleClick = () => {\n    if (\n      firstFocus.current &&\n      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0\n    ) {\n      inputRef.current.focus();\n\n      if (selectOnFocus) {\n        inputRef.current.select();\n      }\n    }\n",
 "new": "  // Focus the input when interacting with the combobox.\n  // The popup is closed when the input blurs, it needs to have the focus first.\n  const handleClick = () => {\n    inputRef.current.focus();\n\n    // Select the text during the first interaction, unless there is already a selection.\n    if (\n      selectOnFocus &&\n      firstFocus.current &&\n      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0\n    ) {\n      inputRef.current.select();\n    }\n"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/{Autocomplete,useAutocomplete}/*.test.js' 2>&1 | cut -c1-300 | tail -110; npx eslint packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete --ext .js; npx prettier --check packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 18.3s
Browserslist: caniuse-lite is outdated. Please run the following command: `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․

  72 passing (5s)

Checking formatting...
All matched files use Prettier code style!

~~~

**Assistant**

~~~
I fixed the stuck drop list. Clicking anywhere on the Autocomplete, including the arrow, now always focuses the input, so clicking outside closes the list again. All 72 Autocomplete tests pass, and lint and formatting are clean. I couldn't view the GIF, so I worked from the title ("no close outline mouse", which I read as "doesn't close on outside click") and the code. I haven't tried it in a real browser.

**Cause:** the list closes when the input loses focus. The click handler only focused the input if none of its text was selected. The first click on a filled Autocomplete selects the text, and that selection stays after you click away. Clicking the arrow then opened the list without focusing the input, so clicking outside had nothing to close.

**Fix:** the change is in `handleClick` in `packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js`. The text is still selected only on the first click, and only when nothing is selected already. No props or types changed, so the `.d.ts` files stay as they were and I didn't run a type-check.

**Clear button:** clicking it while the text is selected now also focuses the input, without opening the list.

**Tests:** I added seven cases to `Autocomplete.test.js`; six failed before the fix:
- The arrow focuses the input on a second visit.
- The list closes on blur by default and with `disableOpenOnFocus`, `selectOnFocus={false}` and `freeSolo`.
- The clear button focuses the input without opening the list.
- Later clicks don't select the text again; this already worked and is there as a guard.
~~~

Session completed.
