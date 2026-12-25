# mui__material-ui-20732

Local evaluation result: resolved.

Submitted patch SHA-256: `129b5078b83c14d040ddbeac2c63e31ee8d1e5ac737ac4c28f26b4da7bb27841`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && ls packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete && cat packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 1**

~~~
exit code 0, 0.2s
2231349c3 [Autocomplete] Remove startAfter props (#20729)
ed84f5feb [Snackbar] Improve consecutive demos (#20721)
96dc46d39 [ExpansionPanel] Increase contrast for focus state (#20720)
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
useAutocomplete.test.js
/* eslint-disable no-constant-condition */
import * as React from 'react';
import {
  setRef,
  useEventCallback,
  useControlled,
  unstable_useId as useId,
} from '@material-ui/core/utils';

// https://stackoverflow.com/questions/990904/remove-accents-diacritics-in-a-string-in-javascript
// Give up on IE 11 support for this feature
function stripDiacritics(string) {
  return typeof string.normalize !== 'undefined'
    ? string.normalize('NFD').replace(/[\u0300-\u036f]/g, '')
    : string;
}

export function createFilterOptions(config = {}) {
  const {
    ignoreAccents = true,
    ignoreCase = true,
    limit,
    matchFrom = 'any',
    stringify,
    trim = false,
  } = config;

  return (options, { inputValue, getOptionLabel }) => {
    let input = trim ? inputValue.trim() : inputValue;
    if (ignoreCase) {
      input = input.toLowerCase();
    }
    if (ignoreAccents) {
      input = stripDiacritics(input);
    }

    const filteredOptions = options.filter((option) => {
      let candidate = (stringify || getOptionLabel)(option);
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
    clearOnBlur = !props.freeSolo,
    clearOnEscape = false,
    componentName = 'useAutocomplete',
    debug = false,
    defaultValue = props.multiple ? [] : null,
    disableClearable = false,
    disableCloseOnSelect = false,
    disabledItemsFocusable = false,
    disableListWrap = false,
    filterOptions = defaultFilterOptions,
    filterSelectedOptions = false,
    freeSolo = false,
    getOptionDisabled,
    getOptionLabel = (x) => x,
    getOptionSelected = (option, value) => option === value,
    groupBy,
    id: idProp,
    includeInputInList = false,
    inputValue: inputValueProp,
    multiple = false,
    onChange,
    onClose,
    onHighlightChange,
    onInputChange,
    onOpen,
    open: openProp,
    openOnFocus = false,
    options,
    selectOnFocus = !props.freeSolo,
    value: valueProp,
  } = props;

  const id = useId(idProp);

  const ignoreFocus = React.useRef(false);
  const firstFocus = React.useRef(true);
  const inputRef = React.useRef(null);
  const listboxRef = React.useRef(null);
  const [anchorEl, setAnchorEl] = React.useState(null);

  const [focusedTag, setFocusedTag] = React.useState(-1);
  const defaultHighlighted = autoHighlight ? 0 : -1;
  const highlightedIndexRef = React.useRef(defaultHighlighted);

  const setHighlightedIndex = useEventCallback((index, reason = 'auto', event) => {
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

    if (onHighlightChange) {
      onHighlightChange(event, options[index], reason);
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
    if (listboxNode.scrollHeight > listboxNode.clientHeight && reason !== 'mouse') {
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
  });

  const [value, setValue] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: componentName,
  });
  const [inputValue, setInputValue] = useControlled({
    controlled: inputValueProp,
    default: '',
    name: componentName,
    state: 'inputValue',
  });

  const [focused, setFocused] = React.useState(false);

  const resetInputValue = useEventCallback((event, newVal
...[11639 characters omitted]...
oll of the page
        event.preventDefault();
        changeHighlightedIndex(-pageSize, 'previous', 'keyboard', event);
        handleOpen(event);
        break;
      case 'PageDown':
        // Prevent scroll of the page
        event.preventDefault();
        changeHighlightedIndex(pageSize, 'next', 'keyboard', event);
        handleOpen(event);
        break;
      case 'ArrowDown':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex(1, 'next', 'keyboard', event);
        handleOpen(event);
        break;
      case 'ArrowUp':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex(-1, 'previous', 'keyboard', event);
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
          const option = filteredOptions[highlightedIndexRef.current];
          const disabled = getOptionDisabled ? getOptionDisabled(option) : false;

          if (disabled) {
            return;
          }

          // We don't want to validate the form.
          event.preventDefault();
          selectNewValue(event, option, 'select-option');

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
          selectNewValue(event, inputValue, 'create-option', 'freeSolo');
        }
        break;
      case 'Escape':
        if (popupOpen) {
          // Avoid Opera to exit fullscreen mode.
          event.preventDefault();
          // Avoid the Modal to handle the event.
          event.stopPropagation();
          handleClose(event, 'escape');
        } else if (clearOnEscape && (inputValue !== '' || (multiple && value.length > 0))) {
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
          handleValue(event, newValue, 'remove-option', {
            option: value[index],
          });
        }
        break;
      default:
    }

    if (other.onKeyDown) {
      other.onKeyDown(event);
    }
  };

  const handleFocus = (event) => {
    setFocused(true);

    if (openOnFocus && !ignoreFocus.current) {
      handleOpen(event);
    }
  };

  const handleBlur = (event) => {
    // Ignore the event when using the scrollbar with IE 11
    if (
      listboxRef.current !== null &&
      document.activeElement === listboxRef.current.parentElement
    ) {
      inputRef.current.focus();
      return;
    }

    setFocused(false);
    firstFocus.current = true;
    ignoreFocus.current = false;

    if (debug && inputValue !== '') {
      return;
    }

    if (autoSelect && highlightedIndexRef.current !== -1 && popupOpen) {
      selectNewValue(event, filteredOptions[highlightedIndexRef.current], 'blur');
    } else if (autoSelect && freeSolo && inputValue !== '') {
      selectNewValue(event, inputValue, 'blur', 'freeSolo');
    } else if (clearOnBlur) {
      resetInputValue(event, value);
    }

    handleClose(event, 'blur');
  };

  const handleInputChange = (event) => {
    const newValue = event.target.value;

    if (inputValue !== newValue) {
      setInputValue(newValue);

      if (onInputChange) {
        onInputChange(event, newValue, 'input');
      }
    }

    if (newValue === '') {
      if (!disableClearable && !multiple) {
        handleValue(event, null, 'clear');
      }
    } else {
      handleOpen(event);
    }
  };

  const handleOptionMouseOver = (event) => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    setHighlightedIndex(index, 'mouse', event);
  };

  const handleOptionTouchStart = () => {
    isTouch.current = true;
  };

  const handleOptionClick = (event) => {
    const index = Number(event.currentTarget.getAttribute('data-option-index'));
    selectNewValue(event, filteredOptions[index], 'select-option');

    isTouch.current = false;
  };

  const handleTagDelete = (index) => (event) => {
    const newValue = [...value];
    newValue.splice(index, 1);
    handleValue(event, newValue, 'remove-option', {
      option: value[index],
    });
  };

  const handleListboxRef = useEventCallback((node) => {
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

  const handlePopupIndicator = (event) => {
    if (open) {
      handleClose(event, 'toggleInput');
    } else {
      handleOpen(event);
    }
  };

  // Prevent input blur when interacting with the combobox
  const handleMouseDown = (event) => {
    if (event.target.getAttribute('id') !== id) {
      event.preventDefault();
    }
  };

  // Focus the input when interacting with the combobox
  const handleClick = () => {
    inputRef.current.focus();

    if (
      selectOnFocus &&
      firstFocus.current &&
      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0
    ) {
      inputRef.current.select();
    }

    firstFocus.current = false;
  };

  const handleInputMouseDown = (event) => {
    if (inputValue === '') {
      handlePopupIndicator(event);
    }
  };

  let dirty = freeSolo && inputValue.length > 0;
  dirty = dirty || (multiple ? value.length > 0 : value !== null);

  let groupedOptions = filteredOptions;
  if (groupBy) {
    // used to keep track of key and indexes in the result array
    const indexBy = new Map();
    let warn = false;

    groupedOptions = filteredOptions.reduce((acc, option, index) => {
      const group = groupBy(option);

      if (acc.length > 0 && acc[acc.length - 1].group === group) {
        acc[acc.length - 1].options.push(option);
      } else {
        if (process.env.NODE_ENV !== 'production') {
          if (indexBy.get(group) && !warn) {
            console.warn(
              `Material-UI: the options provided combined with the \`groupBy\` method of ${componentName} returns duplicated headers.`,
              'You can solve the issue by sorting the options with the output of `groupBy`.',
            );
            warn = true;
          }
          indexBy.set(group, true);
        }

        acc.push({
          key: index,
          index,
          group,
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
      onMouseDown: (event) => {
        // Prevent blur
        event.preventDefault();
      },
    }),
    getOptionProps: ({ index, option }) => {
      const selected = (multiple ? value : [value]).some(
        (value2) => value2 != null && getOptionSelected(option, value2),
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

~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; grep -n '"test\|"typescript\|"lint' package.json; git log --oneline -15 -- packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 2**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import consoleErrorMock, { consoleWarnMock } from 'test/utils/consoleErrorMock';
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
    openOnFocus: true,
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
        <Autocomplete {...defaultProps} renderInput={(params) => <TextField {...params} />} />,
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
        <Autocomplete {...defaultProps} renderInput={(params) => <TextField {...params} />} />,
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
          renderInput={(params) => <TextField autoFocus {...params} />}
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

    it('should keep the highlight on the first item', () => {
      const options = ['one', 'two'];
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          value="one"
          autoHighlight
          options={options}
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      fireEvent.change(document.activeElement, { target: { value: 'two' } });
      checkHighlightIs('two');
    });

    it('should set the highlight on selected item when dropdown is expanded', () => {
      const { getByRole, setProps } = render(
        <Autocomplete
          {...defaultProps}
          value="one"
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      setProps({ value: 'two' });
      checkHighlightIs('two');
    });

    it('should keep the current highlight if possible', () => {
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          multiple
          defaultValue={['one']}
          options={['one', 'two', 'three']}
          disableCloseOnSelect
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      checkHighlightIs('two');
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
      checkHighlightIs('two');
    });
  });

  describe('prop: limitTags', () => {
    it('show all items on focus', () => {
      const { container, getAllByRole, getByRole } = render(
        <Autocomplete
          multiple
          limitTags={2}
          {...defaultProps}
          options={['one', 'two', 'three']}
          defaultValue={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );

      let tags;
      tags = getAllByRole('button');
      expect(container.textContent).to.equal('onetwo+1');
      expect(tags.length).to.be.equal(4);

      getByRole('textbox').focus();
      tags = getAllByRole('button');
      expect(container.textContent).to.equal('onetwothree');
      expect(tags.length).to.be.equal(5);
    });
  });

  describe('prop: filterSelectedOptions', () => {
    it('when the last item is selected, highlights the new last item', () => {
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          filterSelectedOptions
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      function checkHighlightIs(expected)
...[42858 characters omitted]...
      {...defaultProps}
          onInputChange={handleInputChange}
          options={options}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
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
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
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
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
          blurOnSelect
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      expect(textbox).toHaveFocus();
      fireEvent.click(firstOption);
      expect(textbox).not.toHaveFocus();

      fireEvent.click(queryByTitle('Open'));
      expect(textbox).toHaveFocus();
      firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).not.toHaveFocus();
    });

    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
      const options = [{ name: 'foo' }];
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          {...defaultProps}
          options={options}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
          blurOnSelect="touch"
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      fireEvent.click(firstOption);
      expect(textbox).toHaveFocus();

      fireEvent.click(queryByTitle('Open'));
      firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).not.toHaveFocus();
    });

    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
      const options = [{ name: 'foo' }];
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          {...defaultProps}
          options={options}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
          blurOnSelect="mouse"
        />,
      );
      const textbox = getByRole('textbox');
      let firstOption = getByRole('option');
      fireEvent.touchStart(firstOption);
      fireEvent.click(firstOption);
      expect(textbox).toHaveFocus();

      fireEvent.click(queryByTitle('Open'));
      firstOption = getByRole('option');
      fireEvent.click(firstOption);
      expect(textbox).not.toHaveFocus();
    });
  });

  describe('prop: getOptionLabel', () => {
    it('is considered for falsy values when filtering the the list of options', () => {
      const { getAllByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={[0, 10, 20]}
          getOptionLabel={(option) => (option === 0 ? 'Any' : option.toString())}
          renderInput={(params) => <TextField {...params} autoFocus />}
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
          getOptionLabel={(option) => (option === null ? 'Any' : option.toString())}
          renderInput={(params) => <TextField {...params} autoFocus />}
          value={null}
        />,
      );

      const options = getAllByRole('option');
      expect(options).to.have.length(3);
    });
  });

  describe('prop: fullWidth', () => {
    it('should have the fullWidth class', () => {
      const { container } = render(
        <Autocomplete
          {...defaultProps}
          fullWidth
          options={[0, 10, 20]}
          renderInput={(params) => <TextField {...params} />}
          value={null}
        />,
      );

      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.fullWidth);
    });
  });

  describe('prop: onHighlightChange', () => {
    it('should trigger event when default value is passed', () => {
      const handleChange = spy();
      const options = ['one', 'two', 'three'];
      render(
        <Autocomplete
          defaultValue={options[0]}
          onHighlightChange={handleChange}
          options={options}
          open
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][0]).to.equal(undefined);
      expect(handleChange.args[0][1]).to.equal(options[0]);
      expect(handleChange.args[0][2]).to.equal('auto');
    });

    it('should support keyboard event', () => {
      const handleChange = spy();
      const options = ['one', 'two', 'three'];
      render(
        <Autocomplete
          onHighlightChange={handleChange}
          options={options}
          open
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      expect(handleChange.callCount).to.equal(2);
      expect(handleChange.args[1][0]).to.not.equal(undefined);
      expect(handleChange.args[1][1]).to.equal(options[0]);
      expect(handleChange.args[1][2]).to.equal('keyboard');
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      expect(handleChange.callCount).to.equal(3);
      expect(handleChange.args[2][0]).to.not.equal(undefined);
      expect(handleChange.args[2][1]).to.equal(options[1]);
      expect(handleChange.args[2][2]).to.equal('keyboard');
    });

    it('should support mouse event', () => {
      const handleChange = spy();
      const options = ['one', 'two', 'three'];
      const { getAllByRole } = render(
        <Autocomplete
          onHighlightChange={handleChange}
          options={options}
          open
          renderInput={(params) => <TextField autoFocus {...params} />}
        />,
      );
      const firstOption = getAllByRole('option')[0];
      fireEvent.mouseOver(firstOption);
      expect(handleChange.callCount).to.equal(2);
      expect(handleChange.args[1][0]).to.not.equal(undefined);
      expect(handleChange.args[1][1]).to.equal(options[0]);
      expect(handleChange.args[1][2]).to.equal('mouse');
    });
  });
});
26:    "lint": "eslint . --cache --report-unused-disable-directives",
27:    "lint:ci": "eslint . --report-unused-disable-directives",
28:    "lint:fix": "eslint . --cache --fix",
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
40:    "test:umd": "node packages/material-ui/test/umd/run.js",
41:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
42:    "test:watch": "yarn test:unit --watch",
43:    "typescript": "lerna run typescript --parallel"
147:    "typescript": "^3.8.2",
148:    "typescript-to-proptypes": "^1.5.0",
2231349c3 [Autocomplete] Remove startAfter props (#20729)
4359f8523 [Autocomplete] Add new feature onHighlightChange (#20691)
324f9c547 [Autocomplete] Remove dead code (#20663)
77f6fe0a7 [Autocomplete] Improve search box & create options support (#20624)
b9c73c167 [Autocomplete] Update doc for method getOptionSelected (#20617)
0067ea780 [Autocomplete] Fix autoHighlight behavior (#20606)
e7ffe6b18 [Autocomplete] Reset input on blur for freeSolo mode too (#20603)
a4fb7b4b0 [test] Use method calls over property access expressions (#20545)
73a5ddd8d [Autocomplete] Add missing startAfter type (#20542)
a4af02cae [Autocomplete] Add fullWidth prop (#20538)
dc0578cd1 [Autocomplete] Add test cases for createFilterOptions (#20499)
899d7203c [core] Introduce useId hook (#20407)
98263e747 [core] Fix support for older versions of TypeScript (#20443)
1e8b29315 [Autocomplete] Warn when mixing controlled/uncontrolled inputValue states (#20403)
79c6dfd99 [Autocomplete] Go back to the initial groupBy tradeoff (#20376)

~~~

#### 3. bash

~~~
cd /testbed && sed -n 150,520p packages/material-ui-lab/src/Autocomplete/Autocomplete.js; grep -rn "openOnFocus\|disableOpenOnFocus" --include=* -r docs packages --exclude-dir=node_modules --exclude-dir=build | head -40
~~~

**Result 3**

~~~
exit code 0, 0.2s
  /* Styles applied to the popup indicator if the popup is open. */
  popupIndicatorOpen: {
    transform: 'rotate(180deg)',
  },
  /* Styles applied to the popper element. */
  popper: {
    zIndex: theme.zIndex.modal,
  },
  /* Styles applied to the popper element if `disablePortal={true}`. */
  popperDisablePortal: {
    position: 'absolute',
  },
  /* Styles applied to the `Paper` component. */
  paper: {
    ...theme.typography.body1,
    overflow: 'hidden',
    margin: '4px 0',
  },
  /* Styles applied to the `listbox` component. */
  listbox: {
    listStyle: 'none',
    margin: 0,
    padding: '8px 0px',
    maxHeight: '40vh',
    overflow: 'auto',
  },
  /* Styles applied to the loading wrapper. */
  loading: {
    color: theme.palette.text.secondary,
    padding: '14px 16px',
  },
  /* Styles applied to the no option wrapper. */
  noOptions: {
    color: theme.palette.text.secondary,
    padding: '14px 16px',
  },
  /* Styles applied to the option elements. */
  option: {
    minHeight: 48,
    display: 'flex',
    justifyContent: 'flex-start',
    alignItems: 'center',
    cursor: 'pointer',
    paddingTop: 6,
    boxSizing: 'border-box',
    outline: '0',
    WebkitTapHighlightColor: 'transparent',
    paddingBottom: 6,
    paddingLeft: 16,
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
    '& $option': {
      paddingLeft: 24,
    },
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
    clearOnBlur = !props.freeSolo,
    clearOnEscape = false,
    clearText = 'Clear',
    closeIcon = <CloseIcon fontSize="small" />,
    closeText = 'Close',
    debug = false,
    defaultValue = props.multiple ? [] : null,
    disableClearable = false,
    disableCloseOnSelect = false,
    disabled = false,
    disabledItemsFocusable = false,
    disableListWrap = false,
    disablePortal = false,
    filterOptions,
    filterSelectedOptions = false,
    forcePopupIcon = 'auto',
    freeSolo = false,
    fullWidth = false,
    getLimitTagsText = (more) => `+${more}`,
    getOptionDisabled,
    getOptionLabel = (x) => x,
    getOptionSelected,
    groupBy,
    id: idProp,
    includeInputInList = false,
    inputValue: inputValueProp,
    limitTags = -1,
    ListboxComponent = 'ul',
    ListboxProps,
    loading = false,
    loadingText = 'Loading…',
    multiple = false,
    noOptionsText = 'No options',
    onChange,
    onClose,
    onHighlightChange,
    onInputChange,
    onOpen,
    open,
    openOnFocus = false,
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
    const getCustomizedTagProps = (params) => ({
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

  if (limitTags > -1 && Array.isArray(startAdornment)) {
    const more = startAdornment.length - limitTags;
    if (limitTags && !focused && more > 0) {
      startAdornment = startAdornment.splice(0, limitTags);
      startAdornment.push(
        <span className={classes.tag} key={startAdornment.length}>
          {getLimitTagsText(more)}
        </span>,
      );
    }
  }

  const defaultRenderGroup = (params) => (
    <li key={params.key}>
      <ListSubheader className={classes.groupLabel} component="div">
        {params.group}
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
            [classes.fullWidth]: fullWidth,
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
          fullWidth: true,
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
                      group: option.group,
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
docs/src/modules/components/AppSearch.js:171:          openOnFocus: true,
docs/src/pages/components/autocomplete/Playground.js:84:        openOnFocus
docs/src/pages/components/autocomplete/Playground.js:85:        renderInput={(params) => <TextField {...params} label="openOnFocus" margin="normal" />}
docs/src/pages/components/autocomplete/Playground.tsx:82:        openOnFocus
docs/src/pages/components/autocomplete/Playground.tsx:83:        renderInput={(params) => <TextField {...params} label="openOnFocus" margin="normal" />}
docs/pages/api-docs/autocomplete.md:76:| <span class="prop-name">openOnFocus</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the popup will open on input focus. |
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:286:    openOnFocus = false,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:763:  openOnFocus: PropTypes.bool,
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:18:    openOnFocus: true,
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:605:  describe('prop: openOnFocus', () => {
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:611:          openOnFocus
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:101:    openOnFocus = false,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:738:    if (openOnFocus && !ignoreFocus.current) {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:191:  openOnFocus?: boolean;

~~~

#### 4. bash

~~~
cd /testbed && sed -n 172,300p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; echo -------; sed -n 370,560p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.1s
        listboxNode.scrollTop = elementBottom - listboxNode.clientHeight;
      } else if (
        element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0) <
        listboxNode.scrollTop
      ) {
        listboxNode.scrollTop = element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0);
      }
    }
  });

  const [value, setValue] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: componentName,
  });
  const [inputValue, setInputValue] = useControlled({
    controlled: inputValueProp,
    default: '',
    name: componentName,
    state: 'inputValue',
  });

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
          const erroneousReturn =
            optionLabel === undefined ? 'undefined' : `${typeof optionLabel} (${optionLabel})`;
          console.error(
            `Material-UI: the \`getOptionLabel\` method of ${componentName} returned ${erroneousReturn} instead of a string for ${JSON.stringify(
              newValue,
            )}.`,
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
        options.filter((option) => {
          if (
            filterSelectedOptions &&
            (multiple ? value : [value]).some(
              (value2) => value2 !== null && getOptionSelected(option, value2),
            )
          ) {
            return false;
          }
          return true;
        }),
        // we use the empty string to manipulate `filterOptions` to not filter any options
        // i.e. the filter predicate always returns true
        { inputValue: inputValueIsSelectedValue ? '' : inputValue, getOptionLabel },
      )
    : [];

  popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;

  if (process.env.NODE_ENV !== 'production') {
    if (value !== null && !freeSolo && options.length > 0) {
      const missingValue = (multiple ? value : [value]).filter(
        (value2) => !options.some((option) => getOptionSelected(option, value2)),
      );

      if (missingValue.length > 0) {
        console.warn(
          [
            `Material-UI: the value provided to ${componentName} is invalid.`,
            `None of the options match with \`${
              missingValue.length > 1
                ? JSON.stringify(missingValue)
                : JSON.stringify(missingValue[0])
            }\`.`,
            'You can use the `getOptionSelected` prop to customize the equality test.',
          ].join('\n'),
        );
      }
    }
  }

  const focusTag = useEventCallback((tagToFocus) => {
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
-------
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
    setHighlightedIndex(nextIndex, reason, event);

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
  });

  React.useEffect(() => {
    if (!open) {
      return;
    }

    const valueItem = multiple ? value[0] : value;

    // The popup is empty
    if (filteredOptions.length === 0 || valueItem == null) {
      changeHighlightedIndex('reset', 'next');
      return;
    }

    // Synchronize the value with the highlighted index
    if (!filterSelectedOptions && valueItem != null) {
      const currentOption = filteredOptions[highlightedIndexRef.current];

      // Keep the current highlighted index if possible
      if (
        multiple &&
        currentOption &&
        findIndex(value, (val) => getOptionSelected(currentOption, val)) !== -1
      ) {
        return;
      }

      const itemIndex = findIndex(filteredOptions, (optionItem) =>
        getOptionSelected(optionItem, valueItem),
      );

      if (itemIndex === -1) {
        changeHighlightedIndex('reset', 'next');
      } else {
        setHighlightedIndex(itemIndex);
      }
      return;
    }

    // Keep the index in the boundaries
    if (highlightedIndexRef.current >= filteredOptions.length - 1) {
      setHighlightedIndex(filteredOptions.length - 1);
    }

    // Ignore filterOptions => options, getOptionSelected, getOptionLabel)
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [
    value,
    open,
    filterSelectedOptions,
    changeHighlightedIndex,
    setHighlightedIndex,
    inputValue,
    multiple,
  ]);

  const handleOpen = (event) => {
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

  const handleClose = (event, reason) => {
    if (!open) {
      return;
    }

    if (onClose) {
      onClose(event, reason);
    }
    if (!isOpenControlled) {
      setOpenState(false);
    }
  };

  const handleValue = (event, newValue, reason, details) => {
    if (value === newValue) {
      return;
    }

    if (onChange) {
      onChange(event, newValue, reason, details);
    }

    setValue(newValue);
  };

  const isTouch = React.useRef(false);

  const selectNewValue = (event, option, reasonProp = 'select-option', origin = 'options') => {
    let reason = reasonProp;
    let newValue = option;

    if (multiple) {
      newValue = Array.isArray(value) ? [...value] : [];

      if (process.env.NODE_ENV !== 'production') {
        const matches = newValue.filter((val) => getOptionSelected(option, val));

        if (matches.length > 1) {
          console.error(
            [
              `Material-UI: the \`getOptionSelected\` method of ${componentName} do not handle the arguments correctly.`,
              `The component expects a single value to match a given option but found ${matches.length} matches.`,
            ].join('\n'),
          );
        }
      }

      const itemIndex = findIndex(newValue, (valueItem) => getOptionSelected(option, valueItem));

      if (itemIndex === -1) {
        newValue.push(option);
      } else if (origin !== 'freeSolo') {
        newValue.splice(itemIndex, 1);
        reason = 'remove-option';
      }
    }

    resetInputValue(event, newValue);

    handleValue(event, newValue, reason, { option });
    if (!disableCloseOnSelect) {
      handleClose(event, reason);
    }

    if (
      blurOnSelect === true ||
      (blurOnSelect === 'touch' && isTouch.current) ||
      (blurOnSelect === 'mouse' && !isTouch.current)
    ) {
      inputRef.current.blur();
    }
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


~~~

#### 5. bash

~~~
cd /testbed && F=packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; grep -n "describe(\|it('" $F; grep -n "mouseDown\|aria-expanded" $F; sed -n 600,700p $F; grep -rn "handleInputMouseDown\|onMouseDown" packages/material-ui-lab/src docs/src/modules/components/AppSearch.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
12:describe('<Autocomplete />', () => {
35:  describe('combobox', () => {
36:    it('should clear the input when blur', () => {
48:    it('should apply the icon classes', () => {
57:  describe('prop: autoHighlight', () => {
58:    it('should set the focus on the first item', () => {
80:    it('should keep the highlight on the first item', () => {
101:    it('should set the highlight on selected item when dropdown is expanded', () => {
120:    it('should keep the current highlight if possible', () => {
144:  describe('prop: limitTags', () => {
145:    it('show all items on focus', () => {
169:  describe('prop: filterSelectedOptions', () => {
170:    it('when the last item is selected, highlights the new last item', () => {
194:  describe('prop: autoSelect', () => {
195:    it('should not clear on blur when value does not match any option', () => {
217:    it('should add new value when autoSelect & multiple on blur', () => {
238:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
257:  describe('prop: multiple', () => {
258:    it('should not crash', () => {
272:    it('should remove the last option', () => {
290:    it('navigates between different tags', () => {
314:  it('should trigger a form expectedly', () => {
351:  describe('WAI-ARIA conforming markup', () => {
429:    it('should add and remove aria-activedescendant', () => {
453:  describe('when popup closed', () => {
454:    it('opens when the textbox is focused', () => {
467:    it('does not open on clear', () => {
509:    it('does not clear the textbox on Escape', () => {
528:  describe('prop: clearOnEscape', () => {
529:    it('should clear on escape', () => {
551:  describe('when popup open', () => {
552:    it('closes the popup if Escape is pressed ', () => {
569:    it('moves focus to the first option on ArrowDown', () => {
586:    it('moves focus to the last option on ArrowUp', () => {
605:  describe('prop: openOnFocus', () => {
606:    it('enables open on input focus', () => {
640:  describe('wrapping behavior', () => {
641:    it('wraps around when navigating the list by default', () => {
660:    it('selects the first item if on the last item and pressing up by default', () => {
679:    describe('prop: inlcudeInputInList', () => {
680:      it('considers the textbox the predessor of the first option when pressing Up', () => {
696:      it('considers the textbox the successor of the last option when pressing Down', () => {
713:    describe('prop: disableListWrap', () => {
714:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
733:      it('focuses the last item when pressing Up when no option is active', () => {
754:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
777:    describe('prop: disabled', () => {
778:      it('should disable the input', () => {
791:      it('should disable the popup button', () => {
803:      it('should not render the clear button', () => {
815:      it('should not apply the hasClearIcon class', () => {
829:    describe('prop: disableClearable', () => {
830:      it('should not render the clear button', () => {
846:  describe('warnings', () => {
857:    it('warn if getOptionLabel do not return a string', () => {
879:    it('warn if getOptionSelected match multiple values for a given option', () => {
911:    it('warn if value does not exist in options list', () => {
930:    it('warn if groups options are not sorted', () => {
958:  describe('prop: options', () => {
959:    it('should keep focus on selected option and not reset to top option when options updated', () => {
986:    it('should not select undefined ', () => {
1007:  describe('enter', () => {
1008:    it('select a single value when enter is pressed', () => {
1026:    it('select multiple value when enter is pressed', () => {
1048:  describe('prop: autoComplete', () => {
1049:    it('add a completion string', () => {
1071:  describe('click input', () => {
1072:    it('toggles if empty', () => {
1089:    it('selects all the first time', () => {
1104:    it('should focus the input when clicking on the open action', () => {
1124:  describe('controlled', () => {
1125:    it('controls the input value', () => {
1152:    it('should fire the input change event before the change event', () => {
1170:  describe('prop: filterOptions', () => {
1171:    it('should ignore object keys by default', () => {
1202:    it('limits the amount of rendered options when `limit` is set in `createFilterOptions`', () => {
1215:    it('does not limit the amount of rendered options when `limit` is not set in `createFilterOptions`', () => {
1229:  describe('prop: freeSolo', () => {
1230:    it('pressing twice enter should not call onChange listener twice', () => {
1251:    it('should not delete exiting tag when try to add it twice', () => {
1273:    it('should not fire change event until the IME is confirmed', () => {
1293:  describe('prop: onChange', () => {
1294:    it('provides a reason and details on option creation', () => {
1313:    it('provides a reason and details on option selection', () => {
1332:    it('provides a reason and details on option removing', () => {
1351:    it('provides a reason and details on blur', () => {
1371:    it('provides a reason and details on clear', () => {
1393:  describe('prop: onInputChange', () => {
1394:    it('provides a reason on input change', () => {
1412:    it('provides a reason on select reset', () => {
1432:  describe('prop: blurOnSelect', () => {
1433:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
1458:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
1481:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
1505:  describe('prop: getOptionLabel', () => {
1506:    it('is considered for falsy values when filtering the the list of options', () => {
1521:    it('is not considered for nullish values when filtering the list of options', () => {
1537:  describe('prop: fullWidth', () => {
1538:    it('should have the fullWidth class', () => {
1553:  describe('prop: onHighlightChange', () => {
1554:    it('should trigger event when default value is passed', () => {
1572:    it('should support keyboard event', () => {
1595:    it('should support mouse event', () => {
358:      expect(combobox).to.have.attribute('aria-expanded', 'false');
398:      expect(combobox).to.have.attribute('aria-expanded', 'true');
618:      expect(combobox).to.have.attribute('aria-expanded', 'true');
621:      fireEvent.mouseDown(textbox);
623:      expect(combobox).to.have.attribute('aria-expanded', 'false');
626:      expect(combobox).to.have.attribute('aria-expanded', 'false');
629:      fireEvent.mouseDown(textbox);
631:      expect(combobox).to.have.attribute('aria-expanded', 'true');
634:      fireEvent.mouseDown(textbox);
636:      expect(combobox).to.have.attribute('aria-expanded', 'false');
1082:      expect(combobox).to.have.attribute('aria-expanded', 'false');
1083:      fireEvent.mouseDown(textbox);
1084:      expect(combobox).to.have.attribute('aria-expanded', 'true');
1085:      fireEvent.mouseDown(textbox);
1086:      expect(combobox).to.have.attribute('aria-expanded', 'false');
        options[options.length - 1].getAttribute('id'),
      );
    });
  });

  describe('prop: openOnFocus', () => {
    it('enables open on input focus', () => {
      const { getByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two', 'three']}
          openOnFocus
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = getByRole('textbox');
      const combobox = getByRole('combobox');

      expect(combobox).to.have.attribute('aria-expanded', 'true');
      expect(textbox).toHaveFocus();

      fireEvent.mouseDown(textbox);
      fireEvent.click(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'false');

      document.activeElement.blur();
      expect(combobox).to.have.attribute('aria-expanded', 'false');
      expect(textbox).not.toHaveFocus();

      fireEvent.mouseDown(textbox);
      fireEvent.click(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'true');
      expect(textbox).toHaveFocus();

      fireEvent.mouseDown(textbox);
      fireEvent.click(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'false');
    });
  });

  describe('wrapping behavior', () => {
    it('wraps around when navigating the list by default', () => {
      const { getAllByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });

      const options = getAllByRole('option');
      expect(document.activeElement).toHaveFocus();
      expect(document.activeElement).to.have.attribute(
        'aria-activedescendant',
        options[options.length - 1].getAttribute('id'),
      );
    });

    it('selects the first item if on the last item and pressing up by default', () => {
      const { getAllByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });
      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });

      const options = getAllByRole('option');
      expect(document.activeElement).toHaveFocus();
      expect(document.activeElement).to.have.attribute(
        'aria-activedescendant',
        options[0].getAttribute('id'),
      );
    });

    describe('prop: inlcudeInputInList', () => {
      it('considers the textbox the predessor of the first option when pressing Up', () => {
        render(
          <Autocomplete
            {...defaultProps}
            includeInputInList
            options={['one', 'two', 'three']}
            renderInput={(params) => <TextField {...params} autoFocus />}
          />,
        );
        fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
        fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });

        expect(document.activeElement).toHaveFocus();
        expect(document.activeElement).not.to.have.attribute('aria-activedescendant');
      });

      it('considers the textbox the successor of the last option when pressing Down', () => {
        render(
          <Autocomplete
            {...defaultProps}
            includeInputInList
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:862:  const handleInputMouseDown = (event) => {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:913:      onMouseDown: handleMouseDown,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:926:      onMouseDown: handleInputMouseDown,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:958:      onMouseDown: (event) => {
packages/material-ui-lab/src/TreeItem/TreeItem.js:97:    onMouseDown,
packages/material-ui-lab/src/TreeItem/TreeItem.js:193:    if (onMouseDown) {
packages/material-ui-lab/src/TreeItem/TreeItem.js:194:      onMouseDown(event);
packages/material-ui-lab/src/TreeItem/TreeItem.js:386:        onMouseDown={handleMouseDown}
packages/material-ui-lab/src/TreeItem/TreeItem.js:467:  onMouseDown: PropTypes.func,

~~~

#### 6. bash

~~~
cd /testbed && grep -n -A75 "describe('click input'\|describe('enter'" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git log --oneline -S"handleInputMouseDown" -- packages/material-ui-lab/src
~~~

**Result 6**

~~~
exit code 0, 0.3s
1007:  describe('enter', () => {
1008-    it('select a single value when enter is pressed', () => {
1009-      const handleChange = spy();
1010-      render(
1011-        <Autocomplete
1012-          {...defaultProps}
1013-          onChange={handleChange}
1014-          options={['one', 'two']}
1015-          renderInput={(params) => <TextField {...params} autoFocus />}
1016-        />,
1017-      );
1018-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
1019-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
1020-      expect(handleChange.callCount).to.equal(1);
1021-      expect(handleChange.args[0][1]).to.equal('one');
1022-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
1023-      expect(handleChange.callCount).to.equal(1);
1024-    });
1025-
1026-    it('select multiple value when enter is pressed', () => {
1027-      const handleChange = spy();
1028-      const options = [{ name: 'one' }, { name: 'two ' }];
1029-      render(
1030-        <Autocomplete
1031-          {...defaultProps}
1032-          multiple
1033-          onChange={handleChange}
1034-          options={options}
1035-          getOptionLabel={(option) => option.name}
1036-          renderInput={(params) => <TextField {...params} autoFocus />}
1037-        />,
1038-      );
1039-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
1040-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
1041-      expect(handleChange.callCount).to.equal(1);
1042-      expect(handleChange.args[0][1]).to.deep.equal([options[0]]);
1043-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
1044-      expect(handleChange.callCount).to.equal(1);
1045-    });
1046-  });
1047-
1048-  describe('prop: autoComplete', () => {
1049-    it('add a completion string', () => {
1050-      render(
1051-        <Autocomplete
1052-          {...defaultProps}
1053-          autoComplete
1054-          options={['one', 'two']}
1055-          renderInput={(params) => <TextField {...params} autoFocus />}
1056-        />,
1057-      );
1058-      fireEvent.change(document.activeElement, { target: { value: 'O' } });
1059-      expect(document.activeElement.value).to.equal('O');
1060-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
1061-      expect(document.activeElement.value).to.equal('one');
1062-      expect(document.activeElement.selectionStart).to.equal(1);
1063-      expect(document.activeElement.selectionEnd).to.equal(3);
1064-      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
1065-      expect(document.activeElement.value).to.equal('one');
1066-      expect(document.activeElement.selectionStart).to.equal(3);
1067-      expect(document.activeElement.selectionEnd).to.equal(3);
1068-    });
1069-  });
1070-
1071:  describe('click input', () => {
1072-    it('toggles if empty', () => {
1073-      const { getByRole } = render(
1074-        <Autocomplete
1075-          {...defaultProps}
1076-          options={['one', 'two']}
1077-          renderInput={(params) => <TextField {...params} />}
1078-        />,
1079-      );
1080-      const textbox = getByRole('textbox');
1081-      const combobox = getByRole('combobox');
1082-      expect(combobox).to.have.attribute('aria-expanded', 'false');
1083-      fireEvent.mouseDown(textbox);
1084-      expect(combobox).to.have.attribute('aria-expanded', 'true');
1085-      fireEvent.mouseDown(textbox);
1086-      expect(combobox).to.have.attribute('aria-expanded', 'false');
1087-    });
1088-
1089-    it('selects all the first time', () => {
1090-      const { getByRole } = render(
1091-        <Autocomplete
1092-          {...defaultProps}
1093-          value="one"
1094-          options={['one', 'two']}
1095-          renderInput={(params) => <TextField {...params} />}
1096-        />,
1097-      );
1098-      const textbox = getByRole('textbox');
1099-      fireEvent.click(textbox);
1100-      expect(textbox.selectionStart).to.equal(0);
1101-      expect(textbox.selectionEnd).to.equal(3);
1102-    });
1103-
1104-    it('should focus the input when clicking on the open action', () => {
1105-      const { getByRole, queryByTitle } = render(
1106-        <Autocomplete
1107-          {...defaultProps}
1108-          value="one"
1109-          options={['one', 'two']}
1110-          renderInput={(params) => <TextField {...params} />}
1111-        />,
1112-      );
1113-
1114-      const textbox = getByRole('textbox');
1115-      fireEvent.click(textbox);
1116-      expect(textbox).toHaveFocus();
1117-      textbox.blur();
1118-
1119-      fireEvent.click(queryByTitle('Open'));
1120-      expect(textbox).toHaveFocus();
1121-    });
1122-  });
1123-
1124-  describe('controlled', () => {
1125-    it('controls the input value', () => {
1126-      const handleChange = spy();
1127-      function MyComponent() {
1128-        const [, setInputValue] = React.useState('');
1129-        const handleInputChange = (event, value) => {
1130-          handleChange(value);
1131-          setInputValue(value);
1132-        };
1133-        return (
1134-          <Autocomplete
1135-            {...defaultProps}
1136-            inputValue=""
1137-            onInputChange={handleInputChange}
1138-            renderInput={(params) => <TextField {...params} autoFocus />}
1139-          />
1140-        );
1141-      }
1142-
1143-      render(<MyComponent />);
1144-
1145-      expect(handleChange.callCount).to.equal(0);
1146-      fireEvent.change(document.activeElement, { target: { value: 'a' } });
779dbcfe2 [Autocomplete] Improve focus logic (#18286)

~~~

**Assistant**

~~~
The existing rule only toggles the popup when the input is empty. I'm adding tests first.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "      fireEvent.click(queryByTitle('Open'));\n      expect(textbox).toHaveFocus();\n    });\n  });\n\n  describe('controlled', () => {",
 "new": "      fireEvent.click(queryByTitle('Open'));\n      expect(textbox).toHaveFocus();\n    });\n\n    [false, true].forEach((openOnFocus) => {\n      it(`opens again after selecting an option when openOnFocus=${openOnFocus}`, () => {\n        const { getAllByRole, getByRole } = render(\n          <Autocomplete\n            {...defaultProps}\n            openOnFocus={openOnFocus}\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        const textbox = getByRole('textbox');\n        const combobox = getByRole('combobox');\n\n        fireEvent.mouseDown(textbox);\n        fireEvent.click(textbox);\n        expect(combobox).to.have.attribute('aria-expanded', 'true');\n\n        fireEvent.click(getAllByRole('option')[0]);\n        expect(textbox.value).to.equal('one');\n        expect(textbox).toHaveFocus();\n        expect(combobox).to.have.attribute('aria-expanded', 'false');\n\n        fireEvent.mouseDown(textbox);\n        fireEvent.click(textbox);\n        expect(combobox).to.have.attribute('aria-expanded', 'true');\n        expect(getAllByRole('option')).to.have.length(2);\n      });\n    });\n\n    it('opens and remains open when the input is not empty', () => {\n      const handleOpen = spy();\n      const handleClose = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          openOnFocus={false}\n          value=\"one\"\n          onOpen={handleOpen}\n          onClose={handleClose}\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      const combobox = getByRole('combobox');\n      expect(combobox).to.have.attribute('aria-expanded', 'false');\n\n      fireEvent.mouseDown(textbox);\n      fireEvent.click(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n\n      // Clicking again moves the caret, it shouldn't close the popup.\n      fireEvent.mouseDown(textbox);\n      fireEvent.click(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n      expect(handleOpen.callCount).to.equal(1);\n      expect(handleClose.callCount).to.equal(0);\n    });\n\n    it('opens again after selecting an option with freeSolo', () => {\n      const { getAllByRole, getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          freeSolo\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} autoFocus />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      const combobox = getByRole('combobox');\n\n      fireEvent.click(getAllByRole('option')[0]);\n      expect(combobox).to.have.attribute('aria-expanded', 'false');\n      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n    });\n\n    it('opens again after closing with Escape while text is typed', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          multiple\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} autoFocus />}\n        />,\n      );\n      const textbox = getByRole('textbox');\n      const combobox = getByRole('combobox');\n\n      fireEvent.change(textbox, { target: { value: 'o' } });\n      fireEvent.keyDown(textbox, { key: 'Escape' });\n      expect(combobox).to.have.attribute('aria-expanded', 'false');\n      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n    });\n\n    it('requests to open when `open` is controlled', () => {\n      const handleOpen = spy();\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          openOnFocus={false}\n          open={false}\n          value=\"one\"\n          onOpen={handleOpen}\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      fireEvent.mouseDown(getByRole('textbox'));\n      expect(handleOpen.callCount).to.equal(1);\n      expect(getByRole('combobox')).to.have.attribute('aria-expanded', 'false');\n    });\n\n    it('does not open when disabled', () => {\n      const { getByRole } = render(\n        <Autocomplete\n          {...defaultProps}\n          disabled\n          value=\"one\"\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      fireEvent.mouseDown(getByRole('textbox'));\n      expect(getByRole('combobox')).to.have.attribute('aria-expanded', 'false');\n    });\n  });\n\n  describe('controlled', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -120",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 80.6s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․!!!!!!․․․․․․․․․․․․․․․․․․․․․․․․․

  83 passing (6s)
  6 failing

  1) <Autocomplete />
       click input
         opens again after selecting an option when openOnFocus=false:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expanded' with the value 'true', but the value was 'false'
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1147:34)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       click input
         opens again after selecting an option when openOnFocus=true:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expanded' with the value 'true', but the value was 'false'
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1147:34)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       click input
         opens and remains open when the input is not empty:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expanded' with the value 'true', but the value was 'false'
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1172:32)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       click input
         opens again after selecting an option with freeSolo:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expanded' with the value 'true', but the value was 'false'
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1197:32)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       click input
         opens again after closing with Escape while text is typed:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expanded' with the value 'true', but the value was 'false'
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1216:32)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       click input
         requests to open when `open` is controlled:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1233:39)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
All six fail for the issue's reason: a click on a non-empty input doesn't open the popup. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "    if (inputValue === '') {\n      handlePopupIndicator(event);",
 "new": "    // Keep an open popup open when there is text, the click might be used to move the caret.\n    if (inputValue === '' || !open) {\n      handlePopupIndicator(event);"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -40; npx eslint packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete && echo LINT OK; npx prettier --check packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git status --short",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 18.8s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  95 passing (6s)

LINT OK
Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Clicking the `Autocomplete` input now reopens the option list after you've selected an option. All 95 tests in the `Autocomplete` and `useAutocomplete` files pass, and lint and formatting are clean. I didn't run the type-check, since no types or props changed.

**Cause:** the input's mouse-down handler only opened the popup when the input was empty. After a single selection the input holds the option's label and keeps focus, so another click did nothing.

**Fix:** in `packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js`, a click on the input now follows one rule:
- **Popup closed:** the click opens it, whatever the input contains.
- **Popup open, input empty:** the click closes it, as before.
- **Popup open, input has text:** it stays open, as before, so you can click to move the caret.

This goes a little beyond the reported case. The popup also opens on click for a preset value, in `freeSolo` mode, and after pressing Escape with text typed. If you control `open` yourself, `onOpen` is now called on those clicks.

I added tests to `Autocomplete.test.js` for the issue's steps (with and without `openOnFocus`) and for each of these cases. They failed before the fix. Another test confirms that a disabled input still doesn't open.
~~~

Session completed.
