# mui__material-ui-19072

Local evaluation result: unresolved.

Submitted patch SHA-256: `e0d0edf3f6275dd001c181320a74b0423e95f2695ec0e0d40888d399a563d347`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3 && git status --short | head && grep -n "\"test\|\"typescript\|\"docs:api\|\"version" package.json && grep -rn "Enter'" packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete && sed -n 440,720p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 1**

~~~
exit code 0, 0.7s
e1705939c [Rating] Fix hover state stuck (#19071)
b313200b1 [Snackbar] Improve accessibility (#19043)
d9ced3a21 [Badge] Improve demos (#18981)
 M package.json
 M yarn.lock
?? custom-reporter.js
2:  "version": "4.8.2",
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
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:601:      case 'Enter':
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:538:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:606:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:609:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:626:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:629:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:649:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:724:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:775:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:778:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:813:      fireEvent.keyDown(document.activeElement, { key: 'Enter' });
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
        } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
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


~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; ls packages/material-ui-lab/src/useAutocomplete; git log --oneline -8 -- packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; grep -rn "freeSolo" docs/src/pages/components/autocomplete/autocomplete.md docs/pages/api/autocomplete.md packages/material-ui-lab/src --include=*.md --include=*.js --include=*.ts
~~~

**Result 2**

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
      expect(buttons[0]).to.have.att
...[18632 characters omitted]...
.to.equal(1);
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
index.d.ts
index.js
useAutocomplete.d.ts
useAutocomplete.js
7f0be941e [Autocomplete] Warn when mixing uncontrolled and controlled (#19060)
c76876cf0 [core] Batch small changes (#19016)
6ad77f048 [Autocomplete] Zero (0) integer key display throws (#18994)
c5f1b4887 [Autocomplete] Call onInputChange before onChange (#18897)
ab6e802db [Autocomplete] Prevent focusing control / opening dropdown on clear (#18889)
1ccba13d0 [Autocomplete] Add blurOnSelect prop (#18827)
ae4f62643 [Autocomplete] Add reason to onInputChange callback (#18796)
f196f948d [Autocomplete] Fix double change event issue (#18786)
docs/src/pages/components/autocomplete/autocomplete.md:35:Set `freeSolo` to true so the textbox can contain any arbitrary value.
docs/pages/api/autocomplete.md:48:| <span class="prop-name">freeSolo</span> | <span class="prop-type">bool</span> | <span class="prop-default">false</span> | If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options. |
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:241:    freeSolo = false,
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:386:                {(!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false ? (
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:427:            {groupedOptions.length === 0 && !freeSolo && !loading ? (
packages/material-ui-lab/src/Autocomplete/Autocomplete.js:573:  freeSolo: PropTypes.bool,
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:530:          freeSolo
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:761:  describe('prop: freeSolo', () => {
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:767:          freeSolo
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:95:    freeSolo = false,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:289:  popupOpen = freeSolo && filteredOptions.length === 0 ? false : popupOpen;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:614:        } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:664:    } else if (!freeSolo) {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:772:  let dirty = freeSolo && inputValue.length > 0;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:953:  freeSolo: PropTypes.bool,
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.d.ts:92:  freeSolo?: boolean;

~~~

#### 3. bash

~~~
cd /testbed && sed -n 175,292p packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js; sed -n 510,560p packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; grep -rn "defaultPrevented" packages/material-ui*/src --include=*.test.js | head; grep -n "setProps" -B3 -A8 test/utils/createClientRender.js | head -40
~~~

**Result 3**

~~~
exit code 0, 0.2s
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
packages/material-ui/src/ButtonBase/ButtonBase.test.js:683:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:700:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:714:        // defaultPrevented?
packages/material-ui/src/ButtonBase/ButtonBase.test.js:719:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:745:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:759:        // defaultPrevented?
packages/material-ui/src/ButtonBase/ButtonBase.test.js:764:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:781:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:798:        const onClickSpy = spy(event => event.defaultPrevented);
packages/material-ui/src/ButtonBase/ButtonBase.test.js:810:        // defaultPrevented?
33- * @param {boolean} [options.baseElement] - https://testing-library.com/docs/react-testing-library/api#baseelement-1
34- * @param {boolean} [options.disableUnnmount] - if true does not cleanup before mount
35- * @param {boolean} [options.strict] - wrap in React.StrictMode?
36: * @returns {import('@testing-library/react').RenderResult<typeof queries & typeof customQueries> & { setProps(props: object): void}}
37: * TODO: type return RenderResult in setProps
38- */
39-function clientRender(element, options = {}) {
40-  const { baseElement, strict = true, wrapper: InnerWrapper = React.Fragment } = options;
41-
42-  const Mode = strict ? React.StrictMode : React.Fragment;
43-  function Wrapper({ children }) {
44-    return (
45-      <Mode>
--
58-  /**
59-   * convenience helper. Better than repeating all props.
60-   */
61:  result.setProps = function setProps(props) {
62-    result.rerender(React.cloneElement(element, props));
63-    return result;
64-  };
65-
66-  return result;
67-}
68-
69-export function createClientRender(globalOptions = {}) {

~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: onInputChange', () => {",
 "new": "  describe('form submit with enter', () => {\n    // The browser submits the form unless the keydown event is default prevented.\n    // fireEvent returns false when the event was default prevented.\n    const pressEnter = () => fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n\n    it('should not submit when adding a free value with freeSolo and multiple', () => {\n      const handleChange = spy();\n      render(\n        <Autocomplete\n          freeSolo\n          multiple\n          onChange={handleChange}\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      fireEvent.change(document.activeElement, { target: { value: 'free' } });\n      expect(pressEnter()).to.equal(false);\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.deep.equal(['free']);\n      expect(document.activeElement.value).to.equal('');\n\n      // Nothing left to add, the form can be submitted.\n      expect(pressEnter()).to.equal(true);\n      expect(handleChange.callCount).to.equal(1);\n    });\n\n    it('should not submit when the popup is open without a highlighted option', () => {\n      const handleChange = spy();\n      render(\n        <Autocomplete\n          freeSolo\n          multiple\n          onChange={handleChange}\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      fireEvent.change(document.activeElement, { target: { value: 'o' } });\n      expect(pressEnter()).to.equal(false);\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.deep.equal(['o']);\n    });\n\n    it('should not submit when selecting an option', () => {\n      [{}, { multiple: true }, { freeSolo: true }, { freeSolo: true, multiple: true }].forEach(\n        props => {\n          const { unmount } = render(\n            <Autocomplete\n              options={['one', 'two']}\n              renderInput={params => <TextField {...params} autoFocus />}\n              {...props}\n            />,\n          );\n          fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n          expect(pressEnter()).to.equal(false);\n          expect(pressEnter()).to.equal(true);\n          unmount();\n        },\n      );\n    });\n\n    it('should submit a free value with freeSolo and a single value', () => {\n      const handleChange = spy();\n      render(\n        <Autocomplete\n          freeSolo\n          onChange={handleChange}\n          options={['one', 'two']}\n          renderInput={params => <TextField {...params} autoFocus />}\n        />,\n      );\n      fireEvent.change(document.activeElement, { target: { value: 'free' } });\n      expect(pressEnter()).to.equal(true);\n      expect(handleChange.callCount).to.equal(1);\n      expect(handleChange.args[0][1]).to.equal('free');\n    });\n  });\n\n  describe('prop: onInputChange', () => {"
}
~~~

**Result 4**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -80",
 "timeout_s": 300
}
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 80.5s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!!․․․․․․․

  51 passing (5s)
  4 failing

  1) <Autocomplete />
       form submit with enter
         should not submit when adding a free value with freeSolo and multiple:
     AssertionError: expected undefined to equal false
      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:800:31)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       form submit with enter
         should not submit when the popup is open without a highlighted option:
     AssertionError: expected undefined to equal false
      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:822:31)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       form submit with enter
         should not submit when selecting an option:
     AssertionError: expected undefined to equal false
      at forEach (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:838:35)
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:828:88)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       form submit with enter
         should submit a free value with freeSolo and a single value:
     AssertionError: expected undefined to equal true
      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:856:31)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The project's `fireEvent` wrapper returns nothing, so these failures come from my helper and not from the issue. I'll read `defaultPrevented` from the event itself.
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "    // fireEvent returns false when the event was default prevented.\n    const pressEnter = () => fireEvent.keyDown(document.activeElement, { key: 'Enter' });",
 "new": "    // Returns true when the form would be submitted.\n    const pressEnter = () => {\n      const handleKeyDown = spy();\n      // React listens on the document, the window is reached after its handlers.\n      window.addEventListener('keydown', handleKeyDown);\n      fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n      window.removeEventListener('keydown', handleKeyDown);\n      expect(handleKeyDown.callCount).to.equal(1);\n      return !handleKeyDown.args[0][0].defaultPrevented;\n    };"
}
~~~

**Result 6**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -50",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 8.3s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․

  53 passing (4s)
  2 failing

  1) <Autocomplete />
       form submit with enter
         should not submit when adding a free value with freeSolo and multiple:

      AssertionError: expected true to equal false
      + expected - actual

      -true
      +false

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:808:31)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       form submit with enter
         should not submit when the popup is open without a highlighted option:

      AssertionError: expected true to equal false
      + expected - actual

      -true
      +false

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:830:31)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Now only the two `freeSolo` + `multiple` cases fail, and they fail for the issue's reason. Next is the source fix.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js",
 "old": "inputValueIsSelectedValue === false) {\n          selectNewValue",
 "new": "inputValueIsSelectedValue === false) {\n          if (multiple) {\n            // Allow people to add new values before they submit the form.\n            event.preventDefault();\n          }\n          selectNewValue"
}
~~~

**Result 8**

~~~
Edited packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -30; npx eslint packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; npx prettier --check packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; git diff packages/material-ui-lab/src/useAutocomplete",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 22.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  55 passing (6s)

Checking formatting...
All matched files use Prettier code style!
diff --git a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
index bfa880b3d..ca76cec2b 100644
--- a/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
@@ -612,6 +612,10 @@ export default function useAutocomplete(props) {
             );
           }
         } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
+          if (multiple) {
+            // Allow people to add new values before they submit the form.
+            event.preventDefault();
+          }
           selectNewValue(event, inputValue);
         }
         break;

~~~

**Assistant**

~~~
With `freeSolo` and `multiple` set, pressing Enter on typed text now adds it as a tag without submitting the surrounding form. Pressing Enter again with an empty input submits the form as usual.

The fix is in the Enter handling in `packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js`. The branch that adds a free-typed value now calls `event.preventDefault()` when `multiple` is on. Selecting a highlighted option already did this.

**Unchanged:** with `freeSolo` and a single value, Enter still selects the text and submits the form in one press, like a search box. The issue only covers `multiple`, so I left that alone.

**Tests:** I added four cases to `Autocomplete.test.js`:
- adding a free value, then pressing Enter again to submit
- pressing Enter while the popup is open with nothing highlighted
- selecting an option, across all four combinations of `freeSolo` and `multiple`
- `freeSolo` with a single value still submitting

The first two failed before the fix. All 55 tests in that file now pass, and ESLint and Prettier are clean on both files. I didn't run a type-check, since no props or types changed.
~~~

Session completed.
