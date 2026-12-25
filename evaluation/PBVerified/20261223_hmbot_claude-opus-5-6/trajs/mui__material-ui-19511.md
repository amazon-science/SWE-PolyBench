# mui__material-ui-19511

Local evaluation result: unresolved.

Submitted patch SHA-256: `c6472c32dbc80e0522a9efa638a9f932a5c3eea49b226b89cb15fbbf2ea98a67`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; ls packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete; grep -n '"test' package.json; cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; cat packages/material-ui-lab/src/useAutocomplete/*.test.js; git log --oneline -15 -- packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 1**

~~~
exit code 0, 0.9s
4f074722a [docs] Notification blog post
62e439b70 [AppBar] Add color transparent support  (#19393)
f05d9a2da [docs] Fix typo in the Avatar docs (#19544)
5d1bab67f [docs] Add generic props usage examples (#19341)
4a96d14df [docs] Improve entry points for issue repros (#19501)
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
33:    "test": "yarn lint && yarn typescript && yarn test:coverage",
34:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
35:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
36:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
37:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
38:    "test:umd": "node packages/material-ui/test/umd/run.js",
39:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
40:    "test:watch": "yarn test:unit --watch",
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
    options = [],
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

...[13715 characters omitted]...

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

**Result 2**

~~~
exit code 0, 0.3s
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
      const { getByRole } = render(
        <Autocomplete renderInput={params => <TextField {...params} />} />,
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
        <Autocomplete renderInput={params => <TextField {...params} />} />,
      );
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasClearIcon);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
    });
  });

  describe('prop: autoSelect', () => {
    it('should add new value when autoSelect & multiple on blur', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      render(
        <Autocomplete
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
        <Autocomplete renderInput={params => <TextField {...params} />} multiple />,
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
    fir
...[23992 characters omitted]...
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

    it('should not delete exiting tag when try to add it twice', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      const { container } = render(
        <Autocomplete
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
/usr/bin/cat: 'packages/material-ui-lab/src/useAutocomplete/*.test.js': No such file or directory
860fc72ef [Autocomplete] Should not fire change until IME is confirmed (#19499)
be457b79d [docs] Fix typo in Autocomplete CSS API (#19503)
bdebdfd48 [core] Batch small changes (#19416)
f649826b8 [Autocomplete] Update docs for defaultValue prop (#19431)
7648a6c68 [Autocomplete] Fix autoSelect logic (#19384)
0d56ff237 [Autocomplete] Fix group labels hiding items during keybd navigation (#19305)
a0abfca16 [Autocomplete] Add missing 'clear' to onInputChange typing (#19286)
d165216c3 [useAutocomplete] Add selectOnFocus prop (#19281)
aa61ced2e [Autocomplete] Decrease padding when icon buttons aren't rendered (#19257)
46d4e6a90 [Autocomplete] Extend support to textarea (#19232)
e4f33b7c1 [Autocomplete] Don't delete tag if exists (in freesolo mode) (#19215)
61b0b347a [Autocomplete] Fix misleading warning (#19177)
2a872f81d [Autocomplete] Improve typings (#18854)
5757d97b4 [core] Warn when defaultValue changes (#19070)
1974edd6b [Autocomplete] Fix option grouping (#19121)

~~~

#### 3. view

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "start": 135,
 "end": 440
}
~~~

**Result 3**

~~~
/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js, lines 135-440 of 1044
135	  function setHighlightedIndex(index, mouse = false) {
136	    highlightedIndexRef.current = index;
137	    // does the index exist?
138	    if (index === -1) {
139	      inputRef.current.removeAttribute('aria-activedescendant');
140	    } else {
141	      inputRef.current.setAttribute('aria-activedescendant', `${id}-option-${index}`);
142	    }
143
144	    if (!listboxRef.current) {
145	      return;
146	    }
147
148	    const prev = listboxRef.current.querySelector('[data-focus]');
149	    if (prev) {
150	      prev.removeAttribute('data-focus');
151	    }
152
153	    const listboxNode = listboxRef.current.parentElement.querySelector('[role="listbox"]');
154
155	    // "No results"
156	    if (!listboxNode) {
157	      return;
158	    }
159
160	    if (index === -1) {
161	      listboxNode.scrollTop = 0;
162	      return;
163	    }
164
165	    const option = listboxRef.current.querySelector(`[data-option-index="${index}"]`);
166
167	    if (!option) {
168	      return;
169	    }
170
171	    option.setAttribute('data-focus', 'true');
172
173	    // Scroll active descendant into view.
174	    // Logic copied from https://www.w3.org/TR/wai-aria-practices/examples/listbox/js/listbox.js
175	    //
176	    // Consider this API instead once it has a better browser support:
177	    // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
178	    if (listboxNode.scrollHeight > listboxNode.clientHeight && !mouse) {
179	      const element = option;
180
181	      const scrollBottom = listboxNode.clientHeight + listboxNode.scrollTop;
182	      const elementBottom = element.offsetTop + element.offsetHeight;
183	      if (elementBottom > scrollBottom) {
184	        listboxNode.scrollTop = elementBottom - listboxNode.clientHeight;
185	      } else if (
186	        element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0) <
187	        listboxNode.scrollTop
188	      ) {
189	        listboxNode.scrollTop = element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0);
190	      }
191	    }
192	  }
193
194	  const [value, setValue] = useControlled({
195	    controlled: valueProp,
196	    default: defaultValue,
197	    name: componentName,
198	  });
199
200	  const { current: isInputValueControlled } = React.useRef(inputValueProp != null);
201	  const [inputValueState, setInputValue] = React.useState('');
202	  const inputValue = isInputValueControlled ? inputValueProp : inputValueState;
203
204	  const [focused, setFocused] = React.useState(false);
205
206	  const resetInputValue = useEventCallback((event, newValue) => {
207	    let newInputValue;
208	    if (multiple) {
209	      newInputValue = '';
210	    } else if (newValue == null) {
211	      newInputValue = '';
212	    } else {
213	      const optionLabel = getOptionLabel(newValue);
214
215	      if (process.env.NODE_ENV !== 'production') {
216	        if (typeof optionLabel !== 'string') {
217	          console.error(
218	            [
219	              'Material-UI: the `getOptionLabel` method of useAutocomplete do not handle the options correctly.',
220	              `The component expect a string but received ${typeof optionLabel}.`,
221	              `For the input option: ${JSON.stringify(
222	                newValue,
223	              )}, \`getOptionLabel\` returns: ${optionLabel}.`,
224	            ].join('\n'),
225	          );
226	        }
227	      }
228
229	      newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
230	    }
231
232	    if (inputValue === newInputValue) {
233	      return;
234	    }
235
236	    setInputValue(newInputValue);
237
238	    if (onInputChange) {
239	      onInputChange(event, newInputValue, 'reset');
240	    }
241	  });
242
243	  React.useEffect(() => {
244	    resetInputValue(null, value);
245	  }, [value, resetInputValue]);
246
247	  const { current: isOpenControlled } = React.useRef(openProp != null);
248	  const [openState, setOpenState] = React.useState(false);
249	  const open = isOpenControlled ? openProp : openState;
250
251	  const inputValueIsSelectedValue =
252	    !multiple && value != null && inputValue === getOptionLabel(value);
253
254	  let popupOpen = open;
255
256	  const filteredOptions = popupOpen
257	    ? filterOptions(
258	        options.filter(option => {
259	          if (
260	            filterSelectedOptions &&
261	            (multiple ? value : [value]).some(
262	              value2 => value2 !== null && getOptionSelected(option, value2),
263	            )
264	          ) {
265	            return false;
266	          }
267	          return true;
268	        }),
269	        // we use the empty string to manipulate `filterOptions` to not filter any options
270	        // i.e. the filter predicate always returns true
271	        { inputValue: inputValueIsSelectedValue ? '' : inputValue },
272	      )
273	    : [];
274
275	  popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;
276
277	  const focusTag = useEventCallback(tagToFocus => {
278	    if (tagToFocus === -1) {
279	      inputRef.current.focus();
280	    } else {
281	      anchorEl.querySelector(`[data-tag-index="${tagToFocus}"]`).focus();
282	    }
283	  });
284
285	  // Ensure the focusedTag is never inconsistent
286	  React.useEffect(() => {
287	    if (multiple && focusedTag > value.length - 1) {
288	      setFocusedTag(-1);
289	      focusTag(-1);
290	    }
291	  }, [value, multiple, focusedTag, focusTag]);
292
293	  function validOptionIndex(index, direction) {
294	    if (!listboxRef.current || index === -1) {
295	      return -1;
296	    }
297
298	    let nextFocus = index;
299
300	    while (true) {
301	      // Out of range
302	      if (
303	        (direction === 'next' && nextFocus === filteredOptions.length) ||
304	        (direction === 'previous' && nextFocus === -1)
305	      ) {
306	        return -1;
307	      }
308
309	      const option = listboxRef.current.querySelector(`[data-option-index="${nextFocus}"]`);
310
311	      // Same logic as MenuList.js
312	      if (
313	        option &&
314	        (!option.hasAttribute('tabindex') ||
315	          option.disabled ||
316	          option.getAttribute('aria-disabled') === 'true')
317	      ) {
318	        nextFocus += direction === 'next' ? 1 : -1;
319	      } else {
320	        return nextFocus;
321	      }
322	    }
323	  }
324
325	  const changeHighlightedIndex = (diff, direction) => {
326	    if (!popupOpen) {
327	      return;
328	    }
329
330	    const getNextIndex = () => {
331	      const maxIndex = filteredOptions.length - 1;
332
333	      if (diff === 'reset') {
334	        return defaultHighlighted;
335	      }
336
337	      if (diff === 'start') {
338	        return 0;
339	      }
340
341	      if (diff === 'end') {
342	        return maxIndex;
343	      }
344
345	      const newIndex = highlightedIndexRef.current + diff;
346
347	      if (newIndex < 0) {
348	        if (newIndex === -1 && includeInputInList) {
349	          return -1;
350	        }
351
352	        if ((disableListWrap && highlightedIndexRef.current !== -1) || Math.abs(diff) > 1) {
353	          return 0;
354	        }
355
356	        return maxIndex;
357	      }
358
359	      if (newIndex > maxIndex) {
360	        if (newIndex === maxIndex + 1 && includeInputInList) {
361	          return -1;
362	        }
363
364	        if (disableListWrap || Math.abs(diff) > 1) {
365	          return maxIndex;
366	        }
367
368	        return 0;
369	      }
370
371	      return newIndex;
372	    };
373
374	    const nextIndex = validOptionIndex(getNextIndex(), direction);
375	    setHighlightedIndex(nextIndex);
376	    selectedIndexRef.current = nextIndex;
377
378	    if (autoComplete && diff !== 'reset') {
379	      if (nextIndex === -1) {
380	        inputRef.current.value = inputValue;
381	      } else {
382	        const option = getOptionLabel(filteredOptions[nextIndex]);
383	        inputRef.current.value = option;
384
385	        // The portion of the selected suggestion that has not been typed by the user,
386	        // a completion string, appears inline after the input cursor in the textbox.
387	        const index = option.toLowerCase().indexOf(inputValue.toLowerCase());
388	        if (index === 0 && inputValue.length > 0) {
389	          inputRef.current.setSelectionRange(inputValue.length, option.length);
390	        }
391	      }
392	    }
393	  };
394
395	  React.useEffect(() => {
396	    changeHighlightedIndex('reset', 'next');
397	  }, [inputValue]); // eslint-disable-line react-hooks/exhaustive-deps
398
399	  const handleOpen = event => {
400	    if (open) {
401	      return;
402	    }
403
404	    if (onOpen) {
405	      onOpen(event);
406	    }
407	    if (!isOpenControlled) {
408	      setOpenState(true);
409	    }
410	  };
411
412	  const handleClose = event => {
413	    if (!open) {
414	      return;
415	    }
416
417	    if (onClose) {
418	      onClose(event);
419	    }
420	    if (!isOpenControlled) {
421	      setOpenState(false);
422	    }
423	  };
424
425	  const handleValue = (event, newValue) => {
426	    if (value === newValue) {
427	      return;
428	    }
429
430	    if (onChange) {
431	      onChange(event, newValue);
432	    }
433
434	    setValue(newValue);
435	  };
436
437	  const selectNewValue = (event, newValue, origin = 'option') => {
438	    if (multiple) {
439	      const item = newValue;
440	      newValue = Array.isArray(value) ? [...value] : [];
~~~

#### 4. view

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "start": 440,
 "end": 740
}
~~~

**Result 4**

~~~
/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js, lines 440-740 of 1044
440	      newValue = Array.isArray(value) ? [...value] : [];
441
442	      const itemIndex = findIndex(newValue, valueItem => getOptionSelected(item, valueItem));
443
444	      if (itemIndex === -1) {
445	        newValue.push(item);
446	      } else if (origin !== 'freeSolo') {
447	        newValue.splice(itemIndex, 1);
448	      }
449	    }
450
451	    resetInputValue(event, newValue);
452
453	    handleValue(event, newValue);
454	    if (!disableCloseOnSelect) {
455	      handleClose(event);
456	    }
457
458	    selectedIndexRef.current = -1;
459	  };
460
461	  function validTagIndex(index, direction) {
462	    if (index === -1) {
463	      return -1;
464	    }
465
466	    let nextFocus = index;
467
468	    while (true) {
469	      // Out of range
470	      if (
471	        (direction === 'next' && nextFocus === value.length) ||
472	        (direction === 'previous' && nextFocus === -1)
473	      ) {
474	        return -1;
475	      }
476
477	      const option = anchorEl.querySelector(`[data-tag-index="${nextFocus}"]`);
478
479	      // Same logic as MenuList.js
480	      if (
481	        option &&
482	        (!option.hasAttribute('tabindex') ||
483	          option.disabled ||
484	          option.getAttribute('aria-disabled') === 'true')
485	      ) {
486	        nextFocus += direction === 'next' ? 1 : -1;
487	      } else {
488	        return nextFocus;
489	      }
490	    }
491	  }
492
493	  const handleFocusTag = (event, direction) => {
494	    if (!multiple) {
495	      return;
496	    }
497
498	    handleClose(event);
499
500	    let nextTag = focusedTag;
501
502	    if (focusedTag === -1) {
503	      if (inputValue === '' && direction === 'previous') {
504	        nextTag = value.length - 1;
505	      }
506	    } else {
507	      nextTag += direction === 'next' ? 1 : -1;
508
509	      if (nextTag < 0) {
510	        nextTag = 0;
511	      }
512
513	      if (nextTag === value.length) {
514	        nextTag = -1;
515	      }
516	    }
517
518	    nextTag = validTagIndex(nextTag, direction);
519
520	    setFocusedTag(nextTag);
521	    focusTag(nextTag);
522	  };
523
524	  const handleClear = event => {
525	    ignoreFocus.current = true;
526	    setInputValue('');
527
528	    if (onInputChange) {
529	      onInputChange(event, '', 'clear');
530	    }
531
532	    handleValue(event, multiple ? [] : null);
533	  };
534
535	  const handleKeyDown = other => event => {
536	    if (focusedTag !== -1 && ['ArrowLeft', 'ArrowRight'].indexOf(event.key) === -1) {
537	      setFocusedTag(-1);
538	      focusTag(-1);
539	    }
540
541	    switch (event.key) {
542	      case 'Home':
543	        if (popupOpen) {
544	          // Prevent scroll of the page
545	          event.preventDefault();
546	          changeHighlightedIndex('start', 'next');
547	        }
548	        break;
549	      case 'End':
550	        if (popupOpen) {
551	          // Prevent scroll of the page
552	          event.preventDefault();
553	          changeHighlightedIndex('end', 'previous');
554	        }
555	        break;
556	      case 'PageUp':
557	        // Prevent scroll of the page
558	        event.preventDefault();
559	        changeHighlightedIndex(-pageSize, 'previous');
560	        handleOpen(event);
561	        break;
562	      case 'PageDown':
563	        // Prevent scroll of the page
564	        event.preventDefault();
565	        changeHighlightedIndex(pageSize, 'next');
566	        handleOpen(event);
567	        break;
568	      case 'ArrowDown':
569	        // Prevent cursor move
570	        event.preventDefault();
571	        changeHighlightedIndex(1, 'next');
572	        handleOpen(event);
573	        break;
574	      case 'ArrowUp':
575	        // Prevent cursor move
576	        event.preventDefault();
577	        changeHighlightedIndex(-1, 'previous');
578	        handleOpen(event);
579	        break;
580	      case 'ArrowLeft':
581	        handleFocusTag(event, 'previous');
582	        break;
583	      case 'ArrowRight':
584	        handleFocusTag(event, 'next');
585	        break;
586	      case 'Enter':
587	        // Wait until IME is settled.
588	        if (event.which === 229) {
589	          break;
590	        }
591	        if (highlightedIndexRef.current !== -1 && popupOpen) {
592	          // We don't want to validate the form.
593	          event.preventDefault();
594	          selectNewValue(event, filteredOptions[highlightedIndexRef.current]);
595
596	          // Move the selection to the end.
597	          if (autoComplete) {
598	            inputRef.current.setSelectionRange(
599	              inputRef.current.value.length,
600	              inputRef.current.value.length,
601	            );
602	          }
603	        } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
604	          if (multiple) {
605	            // Allow people to add new values before they submit the form.
606	            event.preventDefault();
607	          }
608	          selectNewValue(event, inputValue, 'freeSolo');
609	        }
610	        break;
611	      case 'Escape':
612	        if (popupOpen) {
613	          // Avoid Opera to exit fullscreen mode.
614	          event.preventDefault();
615	          // Avoid the Modal to handle the event.
616	          event.stopPropagation();
617	          handleClose(event);
618	        } else if (clearOnEscape && inputValue !== '') {
619	          // Avoid Opera to exit fullscreen mode.
620	          event.preventDefault();
621	          // Avoid the Modal to handle the event.
622	          event.stopPropagation();
623	          handleClear(event);
624	        }
625	        break;
626	      case 'Backspace':
627	        if (multiple && inputValue === '' && value.length > 0) {
628	          const index = focusedTag === -1 ? value.length - 1 : focusedTag;
629	          const newValue = [...value];
630	          newValue.splice(index, 1);
631	          handleValue(event, newValue);
632	        }
633	        break;
634	      default:
635	    }
636
637	    if (other.onKeyDown) {
638	      other.onKeyDown(event);
639	    }
640	  };
641
642	  const handleFocus = event => {
643	    setFocused(true);
644
645	    if (!disableOpenOnFocus && !ignoreFocus.current) {
646	      handleOpen(event);
647	    }
648	  };
649
650	  const handleBlur = event => {
651	    setFocused(false);
652	    firstFocus.current = true;
653	    ignoreFocus.current = false;
654
655	    if (debug && inputValue !== '') {
656	      return;
657	    }
658
659	    if (autoSelect && selectedIndexRef.current !== -1) {
660	      selectNewValue(event, filteredOptions[selectedIndexRef.current]);
661	    } else if (autoSelect && freeSolo && inputValue !== '') {
662	      selectNewValue(event, inputValue, 'freeSolo');
663	    } else if (!freeSolo) {
664	      resetInputValue(event, value);
665	    }
666
667	    handleClose(event);
668	  };
669
670	  const handleInputChange = event => {
671	    const newValue = event.target.value;
672
673	    if (inputValue !== newValue) {
674	      setInputValue(newValue);
675
676	      if (onInputChange) {
677	        onInputChange(event, newValue, 'input');
678	      }
679	    }
680
681	    if (newValue === '') {
682	      if (disableOpenOnFocus) {
683	        handleClose(event);
684	      }
685
686	      if (!disableClearable && !multiple) {
687	        handleValue(event, null);
688	      }
689	    } else {
690	      handleOpen(event);
691	    }
692	  };
693
694	  const handleOptionMouseOver = event => {
695	    const index = Number(event.currentTarget.getAttribute('data-option-index'));
696	    setHighlightedIndex(index, 'mouse');
697	  };
698
699	  const isTouch = React.useRef(false);
700
701	  const handleOptionTouchStart = () => {
702	    isTouch.current = true;
703	  };
704
705	  const handleOptionClick = event => {
706	    const index = Number(event.currentTarget.getAttribute('data-option-index'));
707	    selectNewValue(event, filteredOptions[index]);
708
709	    if (
710	      blurOnSelect === true ||
711	      (blurOnSelect === 'touch' && isTouch.current) ||
712	      (blurOnSelect === 'mouse' && !isTouch.current)
713	    ) {
714	      inputRef.current.blur();
715	    }
716
717	    isTouch.current = false;
718	  };
719
720	  const handleTagDelete = index => event => {
721	    const newValue = [...value];
722	    newValue.splice(index, 1);
723	    handleValue(event, newValue);
724	  };
725
726	  const handleListboxRef = useEventCallback(node => {
727	    setRef(listboxRef, node);
728
729	    if (!node) {
730	      return;
731	    }
732
733	    // Restore the focus to the correct option.
734	    setHighlightedIndex(highlightedIndexRef.current);
735	  });
736
737	  const handlePopupIndicator = event => {
738	    if (open) {
739	      handleClose(event);
740	    } else {
~~~

#### 5. bash

~~~
cd /testbed; git show 7648a6c68 a0abfca16 860fc72ef | head -330; grep -n "describe(\|  it(" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
commit 7648a6c6832cc058aef68369c3db573bde5d0fc7
Author: [author removed]
Date:   Sun Jan 26 00:38:23 2020 +0100

    [Autocomplete] Fix autoSelect logic (#19384)

diff --git a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
index f73305a3f..633763d7d 100644
--- a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
+++ b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
@@ -29,10 +29,10 @@ describe('<Autocomplete />', () => {

   describe('combobox', () => {
     it('should clear the input when blur', () => {
-      const { container } = render(
+      const { getByRole } = render(
         <Autocomplete renderInput={params => <TextField {...params} />} />,
       );
-      const input = container.querySelector('input');
+      const input = getByRole('textbox');
       input.focus();
       fireEvent.change(document.activeElement, { target: { value: 'a' } });
       expect(input.value).to.equal('a');
@@ -49,12 +49,51 @@ describe('<Autocomplete />', () => {
     });
   });

-  describe('multiple', () => {
+  describe('prop: autoSelect', () => {
+    it('should add new value when autoSelect & multiple on blur', () => {
+      const handleChange = spy();
+      const options = ['one', 'two'];
+      render(
+        <Autocomplete
+          autoSelect
+          multiple
+          value={[options[0]]}
+          options={options}
+          onChange={handleChange}
+          renderInput={params => <TextField autoFocus {...params} />}
+        />,
+      );
+      fireEvent.change(document.activeElement, { target: { value: 't' } });
+      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
+      document.activeElement.blur();
+      expect(handleChange.callCount).to.equal(1);
+      expect(handleChange.args[0][1]).to.deep.equal(options);
+    });
+
+    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
+      const handleChange = spy();
+      render(
+        <Autocomplete
+          autoSelect
+          freeSolo
+          multiple
+          onChange={handleChange}
+          renderInput={params => <TextField autoFocus {...params} />}
+        />,
+      );
+      fireEvent.change(document.activeElement, { target: { value: 'a' } });
+      document.activeElement.blur();
+      expect(handleChange.callCount).to.equal(1);
+      expect(handleChange.args[0][1]).to.deep.equal(['a']);
+    });
+  });
+
+  describe('prop: multiple', () => {
     it('should not crash', () => {
-      const { container } = render(
+      const { getByRole } = render(
         <Autocomplete renderInput={params => <TextField {...params} />} multiple />,
       );
-      const input = container.querySelector('input');
+      const input = getByRole('textbox');
       input.focus();
       document.activeElement.blur();
       input.focus();
@@ -524,14 +563,15 @@ describe('<Autocomplete />', () => {

     describe('prop: disabled', () => {
       it('should disable the input', () => {
-        const { container } = render(
+        const { getByRole } = render(
           <Autocomplete
             disabled
             options={['one', 'two', 'three']}
             renderInput={params => <TextField {...params} />}
           />,
         );
-        expect(container.querySelector('input').disabled).to.be.true;
+        const input = getByRole('textbox');
+        expect(input.disabled).to.be.true;
       });

       it('should disable the popup button', () => {
@@ -645,14 +685,14 @@ describe('<Autocomplete />', () => {

     it('should not select undefined ', () => {
       const handleChange = spy();
-      const { container, getByRole } = render(
+      const { getByRole } = render(
         <Autocomplete
           onChange={handleChange}
           options={['one', 'two']}
           renderInput={params => <TextField {...params} />}
         />,
       );
-      const input = container.querySelector('input');
+      const input = getByRole('textbox');
       fireEvent.click(input);

       const listbox = getByRole('listbox');
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index 031f372f2..6e5cfcb14 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -653,7 +653,9 @@ export default function useAutocomplete(props) {
     }

     if (autoSelect && selectedIndexRef.current !== -1) {
-      handleValue(event, filteredOptions[selectedIndexRef.current]);
+      selectNewValue(event, filteredOptions[selectedIndexRef.current]);
+    } else if (autoSelect && freeSolo && inputValue !== '') {
+      selectNewValue(event, inputValue, 'freeSolo');
     } else if (!freeSolo) {
       resetInputValue(event, value);
     }

commit a0abfca164f5166b9caa01dac7b43a134dae79b5
Author: [author removed]
Date:   Sat Jan 18 21:49:54 2020 +0100

    [Autocomplete] Add missing 'clear' to onInputChange typing (#19286)

diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
index 77626bbb2..fc2ff41ad 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
@@ -137,7 +137,11 @@ export interface UseAutocompleteCommonProps<T> {
    * @param {string} value The new value of the text input.
    * @param {string} reason Can be: "input" (user input), "reset" (programmatic change), `"clear"`.
    */
-  onInputChange?: (event: React.ChangeEvent<{}>, value: string, reason: 'input' | 'reset') => void;
+  onInputChange?: (
+    event: React.ChangeEvent<{}>,
+    value: string,
+    reason: 'input' | 'reset' | 'clear',
+  ) => void;
   /**
    * Callback fired when the popup requests to be opened.
    * Use in controlled mode (see open).

commit 860fc72efad99142c3cf25f3677e7ed24679e112
Author: [author removed]
Date:   Sat Feb 1 18:46:58 2020 +0900

    [Autocomplete] Should not fire change until IME is confirmed (#19499)

diff --git a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
index 633763d7d..d8da9d3a9 100644
--- a/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
+++ b/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
@@ -910,6 +910,24 @@ describe('<Autocomplete />', () => {
       fireEvent.keyDown(document.activeElement, { key: 'Enter' });
       expect(container.querySelectorAll('[class*="MuiChip-root"]')).to.have.length(3);
     });
+
+    it('should not fire change event until the IME is confirmed', () => {
+      const handleChange = spy();
+      render(
+        <Autocomplete
+          freeSolo
+          onChange={handleChange}
+          renderInput={params => <TextField {...params} autoFocus />}
+        />,
+      );
+      // Actual behavior when "あ" (Japanese) is entered on macOS/Safari with IME
+      fireEvent.change(document.activeElement, { target: { value: 'あ' } });
+      fireEvent.keyDown(document.activeElement, { key: 'Enter', keyCode: 229 });
+      expect(handleChange.callCount).to.equal(0);
+      fireEvent.keyDown(document.activeElement, { key: 'Enter', keyCode: 13 });
+      expect(handleChange.callCount).to.equal(1);
+      expect(handleChange.args[0][1]).to.equal('あ');
+    });
   });

   describe('prop: onInputChange', () => {
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index 00e7ca020..632fb2bf4 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -584,6 +584,10 @@ export default function useAutocomplete(props) {
         handleFocusTag(event, 'next');
         break;
       case 'Enter':
+        // Wait until IME is settled.
+        if (event.which === 229) {
+          break;
+        }
         if (highlightedIndexRef.current !== -1 && popupOpen) {
           // We don't want to validate the form.
           event.preventDefault();
11:describe('<Autocomplete />', () => {
30:  describe('combobox', () => {
31:    it('should clear the input when blur', () => {
43:    it('should apply the icon classes', () => {
52:  describe('prop: autoSelect', () => {
53:    it('should add new value when autoSelect & multiple on blur', () => {
73:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
91:  describe('prop: multiple', () => {
92:    it('should not crash', () => {
102:    it('should remove the last option', () => {
119:    it('navigates between different tags', () => {
142:  it('should trigger a form expectedly', () => {
178:  describe('WAI-ARIA conforming markup', () => {
255:    it('should add and remove aria-activedescendant', () => {
278:  describe('when popup closed', () => {
279:    it('opens when the textbox is focused', () => {
291:    it('does not open on clear', () => {
313:      it(`opens on ${key} when focus is on the textbox without moving focus`, () => {
331:    it('does not clear the textbox on Escape', () => {
349:  describe('when popup open', () => {
350:    it('closes the popup if Escape is pressed ', () => {
366:    it('moves focus to the first option on ArrowDown', () => {
382:    it('moves focus to the last option on ArrowUp', () => {
400:  describe('prop: disableOpenOnFocus', () => {
401:    it('disables open on input focus', () => {
434:  describe('wrapping behavior', () => {
435:    it('wraps around when navigating the list by default', () => {
453:    it('selects the first item if on the last item and pressing up by default', () => {
471:    describe('prop: inlcudeInputInList', () => {
472:      it('considers the textbox the predessor of the first option when pressing Up', () => {
487:      it('considers the textbox the successor of the last option when pressing Down', () => {
503:    describe('prop: disableListWrap', () => {
504:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
522:      it('focuses the last item when pressing Up when no option is active', () => {
542:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
564:    describe('prop: disabled', () => {
565:      it('should disable the input', () => {
577:      it('should disable the popup button', () => {
588:      it('should not render the clear button', () => {
599:      it('should not apply the hasClearIcon class', () => {
612:    describe('prop: disableClearable', () => {
613:      it('should not render the clear button', () => {
628:  describe('warnings', () => {
637:    it('warn if getOptionLabel do not return a string', () => {
659:  describe('prop: options', () => {
660:    it('should keep focus on selected option and not reset to top option when options updated', () => {
686:    it('should not select undefined ', () => {
706:  describe('enter', () => {
707:    it('select a single value when enter is pressed', () => {
724:    it('select multiple value when enter is pressed', () => {
745:  describe('prop: autoComplete', () => {
746:    it('add a completion string', () => {
767:  describe('click input', () => {
768:    it('toggles if empty', () => {
781:    it('selects all the first time', () => {
796:  describe('controlled', () => {
797:    it('controls the input value', () => {
823:    it('should fire the input change event before the change event', () => {
840:  describe('prop: filterOptions', () => {
841:    it('should ignore object keys by default', () => {
872:  describe('prop: freeSolo', () => {
873:    it('pressing twice enter should not call onChange listener twice', () => {
893:    it('should not delete exiting tag when try to add it twice', () => {
914:    it('should not fire change event until the IME is confirmed', () => {
933:  describe('prop: onInputChange', () => {
934:    it('provides a reason on input change', () => {
951:    it('provides a reason on select reset', () => {
970:  describe('prop: blurOnSelect', () => {
971:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
996:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
1019:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
1043:  describe('prop: getOptionLabel', () => {
1044:    it('is considered for falsy values when filtering the the list of options', () => {
1058:    it('is not considered for nullish values when filtering the list of options', () => {
1073:  describe('prop: groupBy', () => {
1074:    it('correctly groups options and preserves option order in each group', () => {

~~~

#### 6. bash

~~~
cd /testbed; grep -n "autoHighlight" -r packages/material-ui-lab/src docs/src/pages docs/pages | head -30
~~~

**Result 6**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:239:    autoHighlight = false,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:494:  autoHighlight: PropTypes.bool,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:83:    autoHighlight = false,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:131:  const defaultHighlighted = autoHighlight ? 0 : -1;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:907:  autoHighlight: PropTypes.bool,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:29:  autoHighlight?: boolean;
docs/src/pages/components/autocomplete/Playground.js:102:        autoHighlight
docs/src/pages/components/autocomplete/Playground.js:104:          <TextField {...params} label="autoHighlight" margin="normal" fullWidth />
docs/src/pages/components/autocomplete/CountrySelect.js:36:      autoHighlight
docs/src/pages/components/autocomplete/Playground.tsx:100:        autoHighlight
docs/src/pages/components/autocomplete/Playground.tsx:102:          <TextField {...params} label="autoHighlight" margin="normal" fullWidth />
docs/src/pages/components/autocomplete/CountrySelect.tsx:36:      autoHighlight
docs/pages/api/autocomplete.md:28:| <span class="prop-name">autoHighlight</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the first option is automatically highlighted. |

~~~

**Solver note**

~~~
The blur bug comes from `handleBlur` selecting `filteredOptions[0]` after typing empties the list and leaves `selectedIndexRef` stale. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "      expect(handleChange.args[0][1]).to.deep.equal(['a']);\n    });\n  });\n\n  describe('prop: multiple', () => {",
 "new": "      expect(handleChange.args[0][1]).to.deep.equal(['a']);\n    });\n\n    it('should not clear the input on blur when freeSolo & autoHighlight and no option matches', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoHighlight\n          autoSelect\n          freeSolo\n          options={['bar', 'baz']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} />}\n        />,\n      );\n      const input = getByRole('textbox');\n      input.focus();\n      fireEvent.change(input, { target: { value: 'a' } });\n      fireEvent.change(input, { target: { value: 'aa' } });\n      fireEvent.change(input, { target: { value: 'aaa' } });\n      input.blur();\n      expect(input.value).to.equal('aaa');\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('aaa');\n\n      // same string a second time, then again after the input was emptied\n      input.focus();\n      input.blur();\n      expect(input.value).to.equal('aaa');\n      input.focus();\n      fireEvent.change(input, { target: { value: '' } });\n      fireEvent.change(input, { target: { value: 'a' } });\n      fireEvent.change(input, { target: { value: 'aaa' } });\n      input.blur();\n      expect(input.value).to.equal('aaa');\n    });\n\n    it('should not clear the input on blur when freeSolo and the highlighted option is filtered out', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoSelect\n          freeSolo\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      fireEvent.keyDown(input, { key: 'ArrowDown' });\n      fireEvent.change(input, { target: { value: 'oo' } });\n      input.blur();\n      expect(input.value).to.equal('oo');\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('oo');\n    });\n\n    it('should add the typed value on blur when freeSolo & multiple & autoHighlight', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoHighlight\n          autoSelect\n          freeSolo\n          multiple\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      fireEvent.change(input, { target: { value: 'oo' } });\n      input.blur();\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.deep.equal(['oo']);\n    });\n\n    it('should keep the typed value on blur when freeSolo and the popup was closed', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoHighlight\n          autoSelect\n          freeSolo\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      fireEvent.keyDown(input, { key: 'Escape' });\n      input.blur();\n      expect(input.value).to.equal('o');\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('o');\n    });\n\n    it('should not select undefined on blur when the popup was closed', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoHighlight\n          autoSelect\n          defaultValue=\"two\"\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      fireEvent.keyDown(input, { key: 'Escape' });\n      input.blur();\n      expect(input.value).to.equal('two');\n      expect(handleChange.callCount).to.equal(0);\n    });\n\n    it('should not clear the input on blur when freeSolo and the options shrink', () => {\n      const handleChange = spy();\n      const { getByRole, setProps } = render(\n        <Autocomplete\n          autoSelect\n          freeSolo\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      fireEvent.keyDown(input, { key: 'ArrowUp' });\n      setProps({ options: ['one'] });\n      input.blur();\n      expect(input.value).to.equal('o');\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('o');\n    });\n\n    it('should select the highlighted option on blur when freeSolo & autoHighlight', () => {\n      const handleChange = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          autoHighlight\n          autoSelect\n          freeSolo\n          options={['one', 'two']}\n          onChange={handleChange}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      const input = getByRole('textbox');\n      fireEvent.change(input, { target: { value: 'o' } });\n      input.blur();\n      expect(input.value).to.equal('one');\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('one');\n    });\n  });\n\n  describe('prop: multiple', () => {"
}
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; npx cross-env NODE_ENV=test mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -150",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 152.4s
Browserslist: caniuse-lite is outdated. Please run the following command: `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․!!!!!!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․

  61 passing (12s)
  6 failing

  1) <Autocomplete />
       prop: autoSelect
         should not clear the input on blur when freeSolo & autoHighlight and no option matches:

      AssertionError: expected '' to equal 'aaa'
      + expected - actual

      +aaa

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:108:30)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       prop: autoSelect
         should not clear the input on blur when freeSolo and the highlighted option is filtered out:

      AssertionError: expected '' to equal 'oo'
      + expected - actual

      +oo

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:140:30)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       prop: autoSelect
         should add the typed value on blur when freeSolo & multiple & autoHighlight:

      AssertionError: expected [ undefined ] to deeply equal [ 'oo' ]
      + expected - actual

       [
      -  [undefined]
      +  "oo"
       ]

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:163:47)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       prop: autoSelect
         should keep the typed value on blur when freeSolo and the popup was closed:

      AssertionError: expected '' to equal 'o'
      + expected - actual

      +o

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:182:30)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       prop: autoSelect
         should not select undefined on blur when the popup was closed:

      AssertionError: expected '' to equal 'two'
      + expected - actual

      +two

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:203:30)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       prop: autoSelect
         should not clear the input on blur when freeSolo and the options shrink:

      AssertionError: expected '' to equal 'o'
      + expected - actual

      +o

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:223:30)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
All six failures come from the reported bug, and the regression guard passes. The fix is one rule: on blur, `autoSelect` only takes the highlighted option if it's still in the displayed list.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "    if (autoSelect && selectedIndexRef.current !== -1) {\n      selectNewValue(",
 "new": "    // The index can be outdated, e.g. when the popup closed because no options match the input.\n    const selectedIndexIsValid =\n      selectedIndexRef.current !== -1 && selectedIndexRef.current < filteredOptions.length;\n\n    if (autoSelect && selectedIndexIsValid) {\n      selectNewValue("
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; npx cross-env NODE_ENV=test mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -50; npx eslint packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete; npx prettier --check packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git diff packages/material-ui-lab/src/useAutocomplete",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 23.1s
Browserslist: caniuse-lite is outdated. Please run the following command: `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․

  67 passing (5s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index 632fb2bf4..71a3661c1 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -656,7 +656,11 @@ export default function useAutocomplete(props) {
       return;
     }

-    if (autoSelect && selectedIndexRef.current !== -1) {
+    // The index can be outdated, e.g. when the popup closed because no options match the input.
+    const selectedIndexIsValid =
+      selectedIndexRef.current !== -1 && selectedIndexRef.current < filteredOptions.length;
+
+    if (autoSelect && selectedIndexIsValid) {
       selectNewValue(event, filteredOptions[selectedIndexRef.current]);
     } else if (autoSelect && freeSolo && inputValue !== '') {
       selectNewValue(event, inputValue, 'freeSolo');

~~~

**Assistant**

~~~
The input no longer clears on blur when `freeSolo`, `autoHighlight` and `autoSelect` are combined; the text the user typed is kept as the value. All 67 `Autocomplete` tests pass, and ESLint and Prettier are clean. I didn't run a type-check, because no props or types changed.

**Cause:** when the typed text stopped matching any option, the popup closed but the component still remembered the previously highlighted option. On blur, `autoSelect` tried to select that option from a now-empty list, got `undefined`, and cleared the input.

**Fix** (`packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js`): on blur, `autoSelect` now only picks the highlighted option if it's still in the displayed list. Otherwise `freeSolo` keeps the typed text, and without `freeSolo` the input goes back to the current value.

I added seven tests to `Autocomplete.test.js`. Six failed before the fix, all from this same bug:
- **The issue's own case:** typing "aaa", including typing it again after emptying the input.
- **Arrow-key highlight:** the same problem without `autoHighlight`, when further typing filters out the highlighted option.
- **`multiple`:** this was adding `undefined` as a tag.
- **Escape before blur:** tested with and without `freeSolo`.
- **Options shrinking:** the `options` list gets shorter while the popup is open.

The seventh confirms that a matching highlighted option is still selected on blur.

**Not changed:** pressing Enter also uses a remembered highlight. It already checks that the popup is open, so the issue's case isn't affected. From reading the code, it could still pick a missing option if `options` shrinks while the popup is open; I didn't test that.
~~~

Session completed.
