# mui__material-ui-22696

Local evaluation result: resolved.

Submitted patch SHA-256: `52bbb507fe4ba3306194978b0535e75bd3f4eaf2309839191cad19e7cfd7a20a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head && grep -rln "disableCloseOnSelect" --include=* packages docs --exclude-dir=node_modules --exclude-dir=build | head -50 && grep -n "disableCloseOnSelect\|selectNewValue\|ctrlKey\|metaKey\|shiftKey" -r packages/*/src/useAutocomplete packages/*/src/Autocomplete
~~~

**Result 1**

~~~
exit code 0, 0.6s
fad48de8f [theme] Rename `type` to `mode` (#22687)
d104cded8 [icons] Synchronize with Google (#22680)
4df378432 [Stepper] Add slight transition (#22654)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
docs/src/pages/components/autocomplete/GitHubLabel.js
docs/src/pages/components/autocomplete/Playground.js
docs/src/pages/components/autocomplete/GitHubLabel.tsx
docs/src/pages/components/autocomplete/CheckboxesTags.tsx
docs/src/pages/components/autocomplete/CheckboxesTags.js
docs/src/pages/components/autocomplete/Playground.tsx
docs/pages/api-docs/autocomplete.md
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:81:    disableCloseOnSelect = false,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:533:  const selectNewValue = (event, option, reasonProp = 'select-option', origin = 'options') => {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:566:    if (!disableCloseOnSelect) {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:725:          selectNewValue(event, option, 'select-option');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:739:          selectNewValue(event, inputValue, 'create-option', 'freeSolo');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:802:      selectNewValue(event, filteredOptions[highlightedIndexRef.current], 'blur');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:804:      selectNewValue(event, inputValue, 'blur', 'freeSolo');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:846:    selectNewValue(event, filteredOptions[index], 'select-option');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:97:  disableCloseOnSelect?: boolean;
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:261:    disableCloseOnSelect = false,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:606:  disableCloseOnSelect: PropTypes.bool,
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:174:          disableCloseOnSelect

~~~

#### 2. bash

~~~
cd /testbed && grep -n '"test\|"typescript\|"proptypes\|"docs:api' package.json; F=$(find packages -name "useAutocomplete.js" -not -path "*/node_modules/*" -not -path "*/build/*"); echo $F; grep -n "blurOnSelect\|handleClose\|resetInputValue" $F
~~~

**Result 2**

~~~
exit code 0, 0.2s
5:    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
9:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
10:    "docs:api:build": "cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui/src ./packages/material-ui-lab/src",
35:    "test": "yarn lint && yarn typescript && yarn test:coverage",
36:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}' --exclude '**/node_modules/**' && nyc report --reporter=lcovonly",
37:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}' --exclude '**/node_modules/**' && nyc report --reporter=html",
38:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
39:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
40:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
41:    "test:umd": "node packages/material-ui/test/umd/run.js",
42:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}' --exclude '**/node_modules/**'",
43:    "test:watch": "yarn test:unit --watch",
44:    "typescript": "lerna run typescript --parallel"
149:    "typescript": "^4.0.2",
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
74:    blurOnSelect = false,
152:  const resetInputValue = useEventCallback((event, newValue) => {
175:    resetInputValue(null, value);
176:  }, [value, resetInputValue]);
507:  const handleClose = (event, reason) => {
563:    resetInputValue(event, newValue);
567:      handleClose(event, reason);
571:      blurOnSelect === true ||
572:      (blurOnSelect === 'touch' && isTouch.current) ||
573:      (blurOnSelect === 'mouse' && !isTouch.current)
616:    handleClose(event, 'toggleInput');
748:          handleClose(event, 'escape');
806:      resetInputValue(event, value);
809:    handleClose(event, 'blur');
861:      handleClose(event, 'toggleInput');

~~~

#### 3. bash

~~~
cd /testbed && sed -n 495,960p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
  const handleOpen = (event) => {
    if (open) {
      return;
    }

    setOpenState(true);

    if (onOpen) {
      onOpen(event);
    }
  };

  const handleClose = (event, reason) => {
    if (!open) {
      return;
    }

    setOpenState(false);

    if (onClose) {
      onClose(event, reason);
    }
  };

  const handleValue = (event, newValue, reason, details) => {
    if (value === newValue) {
      return;
    }

    if (onChange) {
      onChange(event, newValue, reason, details);
    }

    setValueState(newValue);
  };

  const isTouch = React.useRef(false);

  const selectNewValue = (event, option, reasonProp = 'select-option', origin = 'options') => {
    let reason = reasonProp;
    let newValue = option;

    if (multiple) {
      newValue = Array.isArray(value) ? value.slice() : [];

      if (process.env.NODE_ENV !== 'production') {
        const matches = newValue.filter((val) => getOptionSelected(option, val));

        if (matches.length > 1) {
          console.error(
            [
              `Material-UI: The \`getOptionSelected\` method of ${componentName} do not handle the arguments correctly.`,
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

      const option = anchorEl.querySelector(`[data-tag-index="${nextFocus}"]`);

      // Same logic as MenuList.js
      if (
        !option ||
        !option.hasAttribute('tabindex') ||
        option.disabled ||
        option.getAttribute('aria-disabled') === 'true'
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

    handleClose(event, 'toggleInput');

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

  const handleClear = (event) => {
    ignoreFocus.current = true;
    setInputValueState('');

    if (onInputChange) {
      onInputChange(event, '', 'clear');
    }

    handleValue(event, multiple ? [] : null, 'clear');
  };

  const handleKeyDown = (other) => (event) => {
    if (focusedTag !== -1 && ['ArrowLeft', 'ArrowRight'].indexOf(event.key) === -1) {
      setFocusedTag(-1);
      focusTag(-1);
    }

    switch (event.key) {
      case 'Home':
        if (popupOpen && handleHomeEndKeys) {
          // Prevent scroll of the page
          event.preventDefault();
          changeHighlightedIndex({ diff: 'start', direction: 'next', reason: 'keyboard', event });
        }
        break;
      case 'End':
        if (popupOpen && handleHomeEndKeys) {
          // Prevent scroll of the page
          event.preventDefault();
          changeHighlightedIndex({ diff: 'end', direction: 'previous', reason: 'keyboard', event });
        }
        break;
      case 'PageUp':
        // Prevent scroll of the page
        event.preventDefault();
        changeHighlightedIndex({
          diff: -pageSize,
          direction: 'previous',
          reason: 'keyboard',
          event,
        });
        handleOpen(event);
        break;
      case 'PageDown':
        // Prevent scroll of the page
        event.preventDefault();
        changeHighlightedIndex({ diff: pageSize, direction: 'next', reason: 'keyboard', event });
        handleOpen(event);
        break;
      case 'ArrowDown':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex({ diff: 1, direction: 'next', reason: 'keyboard', event });
        handleOpen(event);
        break;
      case 'ArrowUp':
        // Prevent cursor move
        event.preventDefault();
        changeHighlightedIndex({ diff: -1, direction: 'previous', reason: 'keyboard', event });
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

          // We don't want to validate the form.
          event.preventDefault();

          if (disabled) {
            return;
          }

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
          const newValue = value.slice();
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
      setInputValueState(newValue);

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
    setHighlightedIndex({
      event,
      index: Number(event.currentTarget.getAttribute('data-option-index')),
      reason: 'mouse',
    });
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
    const newValue = value.slice();
    newValue.splice(index, 1);
    handleValue(event, newValue, 'remove-option', {
      option: value[index],
    });
  };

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
    if (inputValue === '' || !open) {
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
              `Material-UI: The options provided combined with the \`groupBy\` method of ${componentName} returns duplicated headers.`,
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

~~~

#### 4. bash

~~~
cd /testbed && cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js | sed -n '1,330p'; grep -n "describe(\|  it(" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; ls packages/material-ui-lab/src/useAutocomplete; sed -n 80,110p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import {
  getClasses,
  createMount,
  describeConformance,
  act,
  createClientRender,
  fireEvent,
  screen,
} from 'test/utils';
import { spy } from 'sinon';
import TextField from '@material-ui/core/TextField';
import Chip from '@material-ui/core/Chip';
import { createFilterOptions } from '../useAutocomplete/useAutocomplete';
import Autocomplete from './Autocomplete';

describe('<Autocomplete />', () => {
  const mount = createMount();
  let classes;
  const render = createClientRender();
  const defaultProps = {
    options: [],
    openOnFocus: true,
  };

  before(() => {
    classes = getClasses(<Autocomplete {...defaultProps} renderInput={() => null} />);
  });

  describeConformance(<Autocomplete {...defaultProps} renderInput={() => null} />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'div',
  }));

  describe('combobox', () => {
    it('should clear the input when blur', () => {
      const { getByRole } = render(
        <Autocomplete {...defaultProps} renderInput={(params) => <TextField {...params} />} />,
      );
      const input = getByRole('textbox');

      act(() => {
        input.focus();
        fireEvent.change(document.activeElement, { target: { value: 'a' } });
      });

      expect(input.value).to.equal('a');

      act(() => {
        document.activeElement.blur();
      });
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

  describe('prop: loading', () => {
    it('should show a loading message when open', () => {
      render(
        <Autocomplete
          {...defaultProps}
          freeSolo
          loading
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'ArrowDown' });
      expect(document.querySelector(`.${classes.paper}`).textContent).to.equal('Loading…');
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
          renderInput={(params) => <TextField {...params} autoFocus />}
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
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      fireEvent.change(document.activeElement, { target: { value: 'two' } });
      checkHighlightIs('two');
    });

    it('should set the focus on the first item when possible', () => {
      const options = ['one', 'two'];
      const { getByRole, setProps } = render(
        <Autocomplete
          {...defaultProps}
          options={[]}
          autoHighlight
          loading
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = getByRole('textbox');
      expect(textbox).not.to.have.attribute('aria-activedescendant');

      setProps({ options, loading: false });
      expect(textbox).to.have.attribute(
        'aria-activedescendant',
        screen.getAllByRole('option')[0].getAttribute('id'),
      );
    });

    it('should set the highlight on selected item when dropdown is expanded', () => {
      const { getByRole, setProps } = render(
        <Autocomplete
          {...defaultProps}
          value="one"
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} autoFocus />}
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
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = getByRole('textbox');

      function checkHighlightIs(expected) {
        expect(getByRole('listbox').querySelector('li[data-focus]')).to.have.text(expected);
      }

      checkHighlightIs('one');
      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      checkHighlightIs('two');
      fireEvent.keyDown(textbox, { key: 'Enter' });
      checkHighlightIs('two');
    });
  });

  describe('highlight synchronisation', () => {
    it('should not update the highlight when multiple open and value change', () => {
      const { setProp
...[2942 characters omitted]...
ByRole('textbox');
      act(() => {
        input.blur();
        input.focus(); // opens the listbox again
      });
      checkHighlightIs('two');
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
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.change(textbox, { target: { value: 'o' } });
      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.change(textbox, { target: { value: 'oo' } });
      act(() => {
        textbox.blur();
      });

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
          renderInput={(params) => <TextField {...params} autoFocus />}
18:describe('<Autocomplete />', () => {
39:  describe('combobox', () => {
40:    it('should clear the input when blur', () => {
59:    it('should apply the icon classes', () => {
68:  describe('prop: loading', () => {
69:    it('should show a loading message when open', () => {
83:  describe('prop: autoHighlight', () => {
84:    it('should set the focus on the first item', () => {
106:    it('should keep the highlight on the first item', () => {
127:    it('should set the focus on the first item when possible', () => {
148:    it('should set the highlight on selected item when dropdown is expanded', () => {
167:    it('should keep the current highlight if possible', () => {
192:  describe('highlight synchronisation', () => {
193:    it('should not update the highlight when multiple open and value change', () => {
216:  describe('prop: limitTags', () => {
217:    it('show all items on focus', () => {
240:    it('show 0 item on close when set 0 to limitTags', () => {
264:  describe('prop: filterSelectedOptions', () => {
265:    it('when the last item is selected, highlights the new last item', () => {
292:  describe('prop: autoSelect', () => {
293:    it('should not clear on blur when value does not match any option', () => {
319:    it('should add new value when autoSelect & multiple on blur', () => {
345:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
368:  describe('prop: multiple', () => {
369:    it('should not crash', () => {
386:    it('should remove the last option', () => {
404:    it('navigates between different tags', () => {
432:    it('should not crash if a tag is missing', () => {
462:    it('has no textbox value', () => {
475:    it('should fail validation if a required field has no value', function test() {
499:    it('should fail validation if a required field has a value', function test() {
526:  it('should trigger a form expectedly', () => {
571:  describe('prop: getOptionDisabled', () => {
572:    it('should disable the option but allow focus with disabledItemsFocusable', () => {
614:  describe('WAI-ARIA conforming markup', () => {
698:    it('should add and remove aria-activedescendant', () => {
722:  describe('when popup closed', () => {
723:    it('opens when the textbox is focused', () => {
736:    it('does not open on clear', () => {
759:      it(`opens on ${key} when focus is on the textbox without moving focus`, () => {
779:    it('does not clear the textbox on Escape', () => {
798:  describe('prop: clearOnEscape', () => {
799:    it('should clear on escape', () => {
820:  describe('when popup open', () => {
821:    it('closes the popup if Escape is pressed ', () => {
837:    it('moves focus to the first option on ArrowDown', () => {
853:    it('moves focus to the last option on ArrowUp', () => {
871:  describe('prop: openOnFocus', () => {
872:    it('enables open on input focus', () => {
909:  describe('listbox wrapping behavior', () => {
910:    it('wraps around when navigating the list by default', () => {
931:    it('selects the first item if on the last item and pressing up by default', () => {
949:    describe('prop: includeInputInList', () => {
950:      it('considers the textbox the predessor of the first option when pressing Up', () => {
968:      it('considers the textbox the successor of the last option when pressing Down', () => {
987:    describe('prop: disableListWrap', () => {
988:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
1009:      it('focuses the last item when pressing Up when no option is active', () => {
1030:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
1055:  describe('prop: disabled', () => {
1056:    it('should disable the input', () => {
1069:    it('should disable the popup button', () => {
1081:    it('should not render the clear button', () => {
1093:    it('should not apply the hasClearIcon class', () => {
1107:  describe('prop: disableClearable', () => {
1108:    it('should not render the clear button', () => {
1123:  describe('warnings', () => {
1124:    it('warn if getOptionLabel do not return a string', () => {
1152:    it('warn if getOptionSelected match multiple values for a given option', () => {
1184:    it('warn if value does not exist in options list', () => {
1206:    it('warn if groups options are not sorted', () => {
1237:  describe('prop: options', () => {
1238:    it('should keep focus on selected option and not reset to top option when options updated', () => {
1263:    it('should not select undefined', () => {
1283:    it('should work if options are the default data structure', () => {
1309:  describe('enter', () => {
1310:    it('select a single value when enter is pressed', () => {
1330:    it('select multiple value when enter is pressed', () => {
1355:  describe('prop: autoComplete', () => {
1356:    it('add a completion string', () => {
1385:  describe('click input', () => {
1386:    it('toggles if empty', () => {
1403:    it('selects all the first time', () => {
1418:    it('should focus the input when clicking on the open action', () => {
1440:    it('should mantain list box open clicking on input when it is not empty', () => {
1464:    it('should not toggle list box', () => {
1485:  describe('controlled', () => {
1486:    it('controls the input value', () => {
1513:    it('should fire the input change event before the change event', () => {
1534:  describe('prop: filterOptions', () => {
1535:    it('should ignore object keys by default', () => {
1566:    it('limits the amount of rendered options when `limit` is set in `createFilterOptions`', () => {
1579:    it('does not limit the amount of rendered options when `limit` is not set in `createFilterOptions`', () => {
1593:  describe('prop: freeSolo', () => {
1594:    it('pressing twice enter should not call onChange listener twice', () => {
1620:    it('should not delete exiting tag when try to add it twice', () => {
1647:    it('should not fire change event until the IME is confirmed', () => {
1672:  describe('prop: onChange', () => {
1673:    it('provides a reason and details on option creation', () => {
1695:    it('provides a reason and details on option selection', () => {
1717:    it('provides a reason and details on option removing', () => {
1739:    it('provides a reason and details on blur', () => {
1764:    it('provides a reason and details on clear', () => {
1786:  describe('prop: onInputChange', () => {
1787:    it('provides a reason on input change', () => {
1805:    it('provides a reason on select reset', () => {
1828:  describe('prop: blurOnSelect', () => {
1829:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
1854:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
1877:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
1901:  describe('prop: getOptionLabel', () => {
1902:    it('is considered for falsy values when filtering the list of options', () => {
1917:    it('is not considered for nullish values when filtering the list of options', () => {
1933:  describe('prop: fullWidth', () => {
1934:    it('should have the fullWidth class', () => {
1949:  describe('prop: onHighlightChange', () => {
1950:    it('should trigger event when default value is passed', () => {
1968:    it('should support keyboard event', () => {
1994:    it('should support mouse event', () => {
2013:    it('should pass to onHighlightChange the correct value after filtering', () => {
index.d.ts
index.js
useAutocomplete.d.ts
useAutocomplete.js
useAutocomplete.spec.ts
useAutocomplete.test.js
  componentName?: string;
  /**
   * If `true`, the popup will ignore the blur event if the input is filled.
   * You can inspect the popup markup with your browser tools.
   * Consider this option when you need to customize the component.
   * @default false
   */
  debug?: boolean;
  /**
   * If `true`, the input can't be cleared.
   * @default false
   */
  disableClearable?: DisableClearable;
  /**
   * If `true`, the popup won't close when a value is selected.
   * @default false
   */
  disableCloseOnSelect?: boolean;
  /**
   * If `true`, will allow focus on disabled items.
   * @default false
   */
  disabledItemsFocusable?: boolean;
  /**
   * If `true`, the list box in the popup will not wrap focus.
   * @default false
   */
  disableListWrap?: boolean;
  /**
   * A filter function that determines the options that are eligible.
   *

~~~

#### 5. bash

~~~
cd /testbed && grep -rn "ctrlKey\|metaKey" packages/*/src --include=*.js --include=*.tsx | head -30; grep -n -i "ctrl\|multiple\|disableClose" docs/src/pages/components/autocomplete/autocomplete.md docs/pages/api-docs/autocomplete.md; git log --oneline -8 -- packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 5**

~~~
exit code 0, 0.3s
packages/material-ui-lab/src/TreeView/TreeView.js:638:    const ctrlPressed = event.ctrlKey || event.metaKey;
packages/material-ui-lab/src/TreeView/TreeView.test.js:259:    fireEvent.click(getByText('two'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:899:          fireEvent.keyDown(getByRole('tree'), { key: 'v', ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:903:          fireEvent.keyDown(getByRole('tree'), { key: 'v', metaKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1139:            fireEvent.click(getByText('one'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1154:            fireEvent.click(getByText('one'), { metaKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1294:          fireEvent.click(getByText('six'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1379:            ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1391:            ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1430:              ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1439:            ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1489:          fireEvent.click(getByText('two'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1492:          fireEvent.click(getByText('two'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1582:          fireEvent.keyDown(getByRole('tree'), { key: ' ', ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1623:          fireEvent.click(getByText('two'), { ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1641:          fireEvent.click(getByText('two'), { metaKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1661:        fireEvent.keyDown(getByRole('tree'), { key: 'a', ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1680:        fireEvent.keyDown(getByRole('tree'), { key: 'a', ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1879:          fireEvent.keyDown(getByRole('tree'), { key: 'a', ctrlKey: true });
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1901:            ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:1929:            ctrlKey: true,
packages/material-ui-lab/src/TreeItem/TreeItem.js:188:      const multiple = multiSelect && (event.shiftKey || event.ctrlKey || event.metaKey);
packages/material-ui-lab/src/TreeItem/TreeItem.js:212:    if (event.shiftKey || event.ctrlKey || event.metaKey || disabled) {
packages/material-ui/src/utils/useIsFocusVisible.js:57:  if (event.metaKey || event.altKey || event.ctrlKey) {
docs/src/pages/components/autocomplete/autocomplete.md:169:## Multiple values
docs/pages/api-docs/autocomplete.md:43:| <span class="prop-name">defaultValue</span> | <span class="prop-type">any</span> | <span class="prop-default">props.multiple ? [] : null</span> | The default input value. Use when the component is not controlled. |
docs/pages/api-docs/autocomplete.md:45:| <span class="prop-name">disableCloseOnSelect</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the popup won't close when a value is selected. |
docs/pages/api-docs/autocomplete.md:69:| <span class="prop-name">multiple</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, `value` must be an array and the menu will support multiple selections. |
d9cc8fba5 [SpeedDial] Add support for uncontrolled open state (#22248)
a93ed588c [Autocomplete] Add support for "{label: string}" data type as a default for "options" (#21992)
d1287f187 [Autocomplete] Fail form validation if required is filled when `multiple` (#21692)
877c33b96 [Autocomplete] Improve form validation support (#21670)
35d11d306 [Autocomplete] Fix support for renderTags={() => null} (#21460)
c2cffeb5b [Autocomplete] Prevent default event for disabled options (#21390)
c78e57c88 [Autocomplete] Fix scroll reset after unselect the only option (#21280)
36c02be0b [Autocomplete] Improve getOptionLabel usage warning (#21207)

~~~

**Assistant**

~~~
The title covers Ctrl and Shift. The sibling `TreeItem` treats shift, ctrl and meta as the same "multi-select" modifier. I'll write the tests first.
~~~

#### 6. bash

~~~
cd /testbed && sed -n 818,870p packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; sed -n 1826,1900p packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; sed -n 160,215p docs/src/pages/components/autocomplete/autocomplete.md; grep -n "getListboxProps" -A12 packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
  });

  describe('when popup open', () => {
    it('closes the popup if Escape is pressed ', () => {
      const handleClose = spy();
      render(
        <Autocomplete
          {...defaultProps}
          onClose={handleClose}
          open
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'Escape' });
      expect(handleClose.callCount).to.equal(1);
    });

    it('moves focus to the first option on ArrowDown', () => {
      const { getAllByRole, getByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'ArrowDown' });
      expect(getByRole('textbox')).to.have.attribute(
        'aria-activedescendant',
        getAllByRole('option')[0].getAttribute('id'),
      );
    });

    it('moves focus to the last option on ArrowUp', () => {
      const { getAllByRole, getByRole } = render(
        <Autocomplete
          {...defaultProps}
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'ArrowUp' });
      const options = getAllByRole('option');
      expect(getByRole('textbox')).to.have.attribute(
        'aria-activedescendant',
        options[options.length - 1].getAttribute('id'),
      );
    });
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


A customized UI for Google Maps Places Autocomplete.

{{"demo": "pages/components/autocomplete/GoogleMaps.js"}}

For this demo, we need to load the [Google Maps JavaScript](https://developers.google.com/maps/documentation/javascript/tutorial) API.

> ⚠️ Before you can start using the Google Maps JavaScript API, you must sign up and create a billing account.

## Multiple values

Also known as tags, the user is allowed to enter more than one value.

{{"demo": "pages/components/autocomplete/Tags.js"}}

### Fixed options

In the event that you need to lock certain tag so that they can't be removed in the interface, you can set the chips disabled.

{{"demo": "pages/components/autocomplete/FixedTags.js"}}

### Checkboxes

{{"demo": "pages/components/autocomplete/CheckboxesTags.js"}}

### Limit tags

You can use the `limitTags` prop to limit the number of displayed options when not focused.

{{"demo": "pages/components/autocomplete/LimitTags.js"}}

## Sizes

Fancy smaller inputs? Use the `size` prop.

{{"demo": "pages/components/autocomplete/Sizes.js"}}

## Customization

### Custom input

The `renderInput` prop allows you to customize the rendered input.
The first argument of this render prop contains props that you need to forward.
Pay specific attention to the `ref` and `inputProps` keys.

{{"demo": "pages/components/autocomplete/CustomInputAutocomplete.js"}}

### GitHub's picker

This demo reproduces the GitHub's label picker:

{{"demo": "pages/components/autocomplete/GitHubLabel.js"}}

Head to the [Customized hook](#customized-hook) section for a customization example with the `useAutocomplete` hook instead of the component.

## Highlights
980:    getListboxProps: () => ({
981-      role: 'listbox',
982-      id: `${id}-popup`,
983-      'aria-labelledby': `${id}-label`,
984-      ref: handleListboxRef,
985-      onMouseDown: (event) => {
986-        // Prevent blur
987-        event.preventDefault();
988-      },
989-    }),
990-    getOptionProps: ({ index, option }) => {
991-      const selected = (multiple ? value : [value]).some(
992-        (value2) => value2 != null && getOptionSelected(option, value2),

~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: getOptionLabel', () => {",
 "new": "  describe('closing the popup on select', () => {\n    [true, false].forEach((multiple) => {\n      describe(`multiple={${multiple}}`, () => {\n        function renderOpen(props) {\n          const handleClose = spy();\n          const handleChange = spy();\n          render(\n            <Autocomplete\n              {...defaultProps}\n              multiple={multiple}\n              options={['one', 'two']}\n              onClose={handleClose}\n              onChange={handleChange}\n              renderInput={(params) => <TextField {...params} autoFocus />}\n              {...props}\n            />,\n          );\n          return { handleClose, handleChange };\n        }\n\n        it('closes when an option is clicked', () => {\n          const { handleClose, handleChange } = renderOpen();\n          fireEvent.click(screen.getAllByRole('option')[0]);\n          expect(handleChange.callCount).to.equal(1);\n          expect(handleClose.callCount).to.equal(1);\n          expect(handleClose.args[0][1]).to.equal('select-option');\n          expect(screen.queryByRole('listbox')).to.equal(null);\n        });\n\n        it('closes when an option is selected with Enter', () => {\n          const { handleClose } = renderOpen();\n          const textbox = screen.getByRole('textbox');\n          fireEvent.keyDown(textbox, { key: 'ArrowDown' });\n          fireEvent.keyDown(textbox, { key: 'Enter' });\n          expect(handleClose.callCount).to.equal(1);\n          expect(screen.queryByRole('listbox')).to.equal(null);\n        });\n\n        ['ctrlKey', 'metaKey', 'shiftKey'].forEach((modifier) => {\n          it(`does not close when an option is clicked with ${modifier}`, () => {\n            const { handleClose, handleChange } = renderOpen();\n            fireEvent.click(screen.getAllByRole('option')[0], { [modifier]: true });\n            expect(handleChange.callCount).to.equal(1);\n            expect(handleChange.args[0][1]).to.deep.equal(multiple ? ['one'] : 'one');\n            expect(handleClose.callCount).to.equal(0);\n            expect(screen.queryByRole('listbox')).not.to.equal(null);\n          });\n\n          it(`does not close when an option is selected with Enter and ${modifier}`, () => {\n            const { handleClose, handleChange } = renderOpen();\n            const textbox = screen.getByRole('textbox');\n            fireEvent.keyDown(textbox, { key: 'ArrowDown' });\n            fireEvent.keyDown(textbox, { key: 'Enter', [modifier]: true });\n            expect(handleChange.callCount).to.equal(1);\n            expect(handleClose.callCount).to.equal(0);\n          });\n        });\n\n        it('still closes on Escape and blur when a modifier was used to select', () => {\n          const { handleClose } = renderOpen();\n          fireEvent.click(screen.getAllByRole('option')[0], { ctrlKey: true });\n          act(() => {\n            screen.getByRole('textbox').blur();\n          });\n          expect(handleClose.callCount).to.equal(1);\n          expect(handleClose.args[0][1]).to.equal('blur');\n        });\n      });\n    });\n\n    it('allows to select and unselect several options with ctrl + click', () => {\n      const handleChange = spy();\n      render(\n        <Autocomplete\n          {...defaultProps}\n          multiple\n          options={['one', 'two', 'three']}\n          onChange={handleChange}\n          renderInput={(params) => <TextField {...params} autoFocus />}\n        />,\n      );\n      fireEvent.click(screen.getAllByRole('option')[0], { ctrlKey: true });\n      fireEvent.click(screen.getAllByRole('option')[1], { ctrlKey: true });\n      expect(handleChange.args[1][1]).to.deep.equal(['one', 'two']);\n      fireEvent.click(screen.getAllByRole('option')[0], { ctrlKey: true });\n      expect(handleChange.args[2][1]).to.deep.equal(['two']);\n      expect(screen.queryByRole('listbox')).not.to.equal(null);\n\n      fireEvent.click(screen.getAllByRole('option')[2]);\n      expect(handleChange.args[3][1]).to.deep.equal(['two', 'three']);\n      expect(screen.queryByRole('listbox')).to.equal(null);\n    });\n  });\n\n  describe('prop: getOptionLabel', () => {"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -90 | cut -c1-200",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 120.8s

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1945:46)
      at processImmediate (node:internal/timers:466:21)

  10) <Autocomplete />
       closing the popup on select
         multiple={false}
           does not close when an option is selected with Enter and ctrlKey:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1955:46)
      at processImmediate (node:internal/timers:466:21)

  11) <Autocomplete />
       closing the popup on select
         multiple={false}
           does not close when an option is clicked with metaKey:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1945:46)
      at processImmediate (node:internal/timers:466:21)

  12) <Autocomplete />
       closing the popup on select
         multiple={false}
           does not close when an option is selected with Enter and metaKey:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1955:46)
      at processImmediate (node:internal/timers:466:21)

  13) <Autocomplete />
       closing the popup on select
         multiple={false}
           does not close when an option is clicked with shiftKey:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1945:46)
      at processImmediate (node:internal/timers:466:21)

  14) <Autocomplete />
       closing the popup on select
         multiple={false}
           does not close when an option is selected with Enter and shiftKey:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1955:46)
      at processImmediate (node:internal/timers:466:21)

  15) <Autocomplete />
       closing the popup on select
         multiple={false}
           still closes on Escape and blur when a modifier was used to select:

      AssertionError: expected 'select-option' to equal 'blur'
      + expected - actual

      -select-option
      +blur

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1966:45)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new cases fail because the popup closes, which is the bug in the issue. Now the fix, placed where every selection path decides whether to close.
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "    if (!disableCloseOnSelect) {\n      handleClose(event, reason);",
 "new": "\n    // Holding a multi-selection modifier key keeps the popup open to select more options.\n    const keepOpen = event.ctrlKey || event.metaKey || event.shiftKey;\n    if (!disableCloseOnSelect && !keepOpen) {\n      handleClose(event, reason);"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/docs/src/pages/components/autocomplete/autocomplete.md",
 "old": "Also known as tags, the user is allowed to enter more than one value.\n",
 "new": "Also known as tags, the user is allowed to enter more than one value.\nBy default, the popup closes when an option is selected. Hold <kbd>Ctrl</kbd>, <kbd>⌘ Command</kbd> or <kbd>Shift</kbd> while selecting to keep it open, or use the `disableCloseOnSelect` prop to never close it on select.\n"
}
~~~

**Result 10**

~~~
Edited /testbed/docs/src/pages/components/autocomplete/autocomplete.md (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "still closes on Escape and blur when",
 "new": "still closes on blur when"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -40 | cut -c1-200; npx eslint packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; npx prettier --check docs/src/pages/components/autocomplete/autocomplete.md packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; grep -rn \"<kbd>\" docs/src/pages --include=*.md | head -4; git diff -- docs packages/material-ui-lab/src/useAutocomplete",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 0, 27.2s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․

  118 passing (4s)
  2 pending

(node:372) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/eslint-config-airbnb-typescript/package.json' of 'dist/eslint-config-airbnb-typescript.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
Checking formatting...
All matched files use Prettier code style!
docs/src/pages/components/trap-focus/trap-focus-pt.md:14:When `open={true}` the trap is enabled, and pressing <kbd>Tab</kbd> or <kbd>Shift</kbd>+<kbd>Tab</kbd> will rotate focus within the inner focusable elements of the component.
docs/src/pages/components/trap-focus/trap-focus-ru.md:14:When `open={true}` the trap is enabled, and pressing <kbd>Tab</kbd> or <kbd>Shift</kbd>+<kbd>Tab</kbd> will rotate focus within the inner focusable elements of the component.
docs/src/pages/components/trap-focus/trap-focus-es.md:14:When `open={true}` the trap is enabled, and pressing <kbd>Tab</kbd> or <kbd>Shift</kbd>+<kbd>Tab</kbd> will rotate focus within the inner focusable elements of the component.
docs/src/pages/components/trap-focus/trap-focus-zh.md:14:当使用 `open={true}` 来启用陷阱时，按夏 <kbd>Tab</kbd> 或 <kbd>Shift</kbd> + <kbd>Tab</kbd> 将在组件的内部可聚焦元素内变动焦点位置。
diff --git a/docs/src/pages/components/autocomplete/autocomplete.md b/docs/src/pages/components/autocomplete/autocomplete.md
index aee5a2a94..2e1acc012 100644
--- a/docs/src/pages/components/autocomplete/autocomplete.md
+++ b/docs/src/pages/components/autocomplete/autocomplete.md
@@ -169,6 +169,7 @@ For this demo, we need to load the [Google Maps JavaScript](https://developers.g
 ## Multiple values

 Also known as tags, the user is allowed to enter more than one value.
+By default, the popup closes when an option is selected. Hold <kbd>Ctrl</kbd>, <kbd>⌘ Command</kbd> or <kbd>Shift</kbd> while selecting to keep it open, or use the `disableCloseOnSelect` prop to never close it on select.

 {{"demo": "pages/components/autocomplete/Tags.js"}}

diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index a9d8d48de..cde7d9137 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -563,7 +563,10 @@ export default function useAutocomplete(props) {
     resetInputValue(event, newValue);

     handleValue(event, newValue, reason, { option });
-    if (!disableCloseOnSelect) {
+
+    // Holding a multi-selection modifier key keeps the popup open to select more options.
+    const keepOpen = event.ctrlKey || event.metaKey || event.shiftKey;
+    if (!disableCloseOnSelect && !keepOpen) {
       handleClose(event, reason);
     }


~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
I'll confirm the edits are still in place and rerun the checks before I sum up.
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed && git status --short && grep -n \"keepOpen\" packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js packages/material-ui-lab/src/useAutocomplete/useAutocomplete.test.js 2>&1 | grep -E \"passing|failing|pending\"",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 15.4s
 M docs/src/pages/components/autocomplete/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
 M yarn.lock
?? custom-reporter.js
568:    const keepOpen = event.ctrlKey || event.metaKey || event.shiftKey;
569:    if (!disableCloseOnSelect && !keepOpen) {
  118 passing (8s)
  2 pending

~~~

**Assistant**

~~~
The Autocomplete popup now stays open when you select an option while holding Ctrl, ⌘/Meta or Shift. A plain click still selects and closes it. The Autocomplete and `useAutocomplete` tests pass, including the ones I added.

**The fix:** the change is in `useAutocomplete.js`, at the one place that decides whether to close the popup after a selection. Holding one of those keys now works like a temporary `disableCloseOnSelect`. I included Meta because `TreeItem` already treats Ctrl, Meta and Shift alike for multi-selection. No props changed, so the `.d.ts` file didn't need an update, and I didn't run a type-check.

**Docs:** I added a sentence about this to the "Multiple values" section of `autocomplete.md`.

**Tests:** the new cases in `Autocomplete.test.js` cover:
- clicking and pressing Enter, with and without each key
- selecting and unselecting several options with Ctrl+click
- the popup still closing on blur

**Behaviours to know about:**
- **Without `multiple`:** the keys also keep the popup open for single selection, as `disableCloseOnSelect` does. The issue only describes `multiple`, so if you want it limited to that, add `multiple &&` to the condition.
- **Keyboard:** pressing Enter with one of the keys held also keeps the popup open, although the issue only mentions clicks.
- **`blurOnSelect`:** if this prop applies to the selection, the popup still closes because the input loses focus.

`package.json`, `yarn.lock` and `custom-reporter.js` also show up in `git status`, but those changes were there before I started and I left them alone.
~~~

Session completed.
