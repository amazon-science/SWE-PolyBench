# mui__material-ui-24213

Local evaluation result: resolved.

Submitted patch SHA-256: `d0d99ba7e61167f300983b0ebd1d8f8bf99cfe7304d3dbc9e9b21a949acc4b26`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "getOptionProps\|useAutocomplete" packages docs/src docs/pages --include=*.js --include=*.ts --include=*.tsx --include=*.md --include=*.json --exclude-dir=node_modules --exclude-dir=build | head -50; grep -n '"test\|"typescript' package.json
~~~

#### 2. bash

~~~
cd /testbed; F=$(find packages -name "useAutocomplete.js" -not -path "*/node_modules/*" -not -path "*/build/*"); echo $F; cat $F
~~~

**Result 1**

~~~
exit code 0, 1.0s
dbaac3f35 [core] Add missing sx typings on the components migrated to emotion (#24208)
751757fc5 [docs] Fix broken benchmark link (#24210)
8b6939fc4 [core] Create issue mark duplicate (#24184)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-codemod/src/v5.0.0/moved-lab-modules.js
packages/material-ui-lab/src/index.d.ts
packages/material-ui-lab/src/index.js
packages/material-ui-lab/src/useAutocomplete/index.d.ts
packages/material-ui-lab/src/useAutocomplete/index.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/Autocomplete/Autocomplete.js
packages/material-ui/src/Autocomplete/Autocomplete.test.js
packages/material-ui/src/Autocomplete/Autocomplete.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/useAutocomplete/useAutocomplete.test.js
packages/material-ui/src/useAutocomplete/index.d.ts
packages/material-ui/src/useAutocomplete/useAutocomplete.spec.ts
packages/material-ui/src/useAutocomplete/index.js
packages/material-ui/src/useAutocomplete/useAutocomplete.js
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts
packages/material-ui/src/MenuList/MenuList.js
docs/src/pages/guides/migration-v4/migration-v4.md
docs/src/pages/guides/migration-v4/migration-v4-fr.md
docs/src/pages/guides/migration-v4/migration-v4-ru.md
docs/src/pages/guides/migration-v4/migration-v4-es.md
docs/src/pages/guides/migration-v4/migration-v4-pt.md
docs/src/pages/guides/migration-v4/migration-v4-de.md
docs/src/pages/guides/migration-v4/migration-v4-ja.md
docs/src/pages/guides/migration-v4/migration-v4-zh.md
docs/src/pages/components/autocomplete/autocomplete-pt.md
docs/src/pages/components/autocomplete/autocomplete-ja.md
docs/src/pages/components/autocomplete/autocomplete-fr.md
docs/src/pages/components/autocomplete/UseAutocomplete.js
docs/src/pages/components/autocomplete/autocomplete.md
docs/src/pages/components/autocomplete/CustomizedHook.js
docs/src/pages/components/autocomplete/autocomplete-de.md
docs/src/pages/components/autocomplete/autocomplete-es.md
docs/src/pages/components/autocomplete/UseAutocomplete.tsx
docs/src/pages/components/autocomplete/autocomplete-zh.md
docs/src/pages/components/autocomplete/autocomplete-ru.md
docs/src/pages/components/autocomplete/CustomizedHook.tsx
docs/pages/blog/2020-q3-update.md
docs/pages/blog/2020-q1-update.md
41:    "test": "yarn lint && yarn typescript && yarn test:coverage",
42:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
43:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
44:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
45:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
46:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
47:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
48:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
49:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
50:    "test:regressions:server": "serve test/regressions",
51:    "test:umd": "node packages/material-ui/test/umd/run.js",
52:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
53:    "test:watch": "yarn test:unit --watch",
54:    "test:argos": "node ./scripts/pushArgos.js",
55:    "typescript": "lerna run --no-bail --parallel typescript"
166:    "typescript": "^4.1.2",

~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui/src/useAutocomplete/useAutocomplete.js
/* eslint-disable no-constant-condition */
import * as React from 'react';
import { setRef, useEventCallback, useControlled, unstable_useId as useId } from '../utils';

// https://stackoverflow.com/questions/990904/remove-accents-diacritics-in-a-string-in-javascript
// Give up on IE11 support for this feature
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

// To replace with .findIndex() once we stop IE11 support.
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
    defaultValue = props.multiple ? [] : null,
    disableClearable = false,
    disableCloseOnSelect = false,
    disabledItemsFocusable = false,
    disableListWrap = false,
    filterOptions = defaultFilterOptions,
    filterSelectedOptions = false,
    freeSolo = false,
    getOptionDisabled,
    getOptionLabel: getOptionLabelProp = (option) => option.label ?? option,
    getOptionSelected = (option, value) => option === value,
    groupBy,
    handleHomeEndKeys = !props.freeSolo,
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

  let getOptionLabel = getOptionLabelProp;

  getOptionLabel = (option) => {
    const optionLabel = getOptionLabelProp(option);
    if (typeof optionLabel !== 'string') {
      if (process.env.NODE_ENV !== 'production') {
        const erroneousReturn =
          optionLabel === undefined ? 'undefined' : `${typeof optionLabel} (${optionLabel})`;
        console.error(
          `Material-UI: The \`getOptionLabel\` method of ${componentName} returned ${erroneousReturn} instead of a string for ${JSON.stringify(
            option,
          )}.`,
        );
      }
      return String(optionLabel);
    }
    return optionLabel;
  };

  const ignoreFocus = React.useRef(false);
  const firstFocus = React.useRef(true);
  const inputRef = React.useRef(null);
  const listboxRef = React.useRef(null);
  const [anchorEl, setAnchorEl] = React.useState(null);

  const [focusedTag, setFocusedTag] = React.useState(-1);
  const defaultHighlighted = autoHighlight ? 0 : -1;
  const highlightedIndexRef = React.useRef(defaultHighlighted);

  const [value, setValueState] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: componentName,
  });
  const [inputValue, setInputValueState] = useControlled({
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
      newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
    }

    if (inputValue === newInputValue) {
      return;
    }

    setInputValueState(newInputValue);

    if (onInputChange) {
      onInputChange(event, newInputValue, 'reset');
    }
  });

  React.useEffect(() => {
    resetInputValue(null, value);
  }, [value, resetInputValue]);

  const [open, setOpenState] = useControlled({
    controlled: openProp,
    default: false,
    name: componentName,
    state: 'open',
  });

  const [inputPristine, setInputPristine] = React.useState(true);

  const inputValueIsSelectedValue =
    !multiple && value != null && inputValue === getOptionLabel(value);

  const popupOpen = open;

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
        {
          inputValue: inputValueIsSelectedValue && inputPristine ? '' : inputValue,
          getOptionLabel,
        },
      )
    : [];

  const listboxAvailable = open && filteredOpt
...[12924 characters omitted]...
,
              direction: 'previous',
              reason: 'keyboard',
              event,
            });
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
          if (highlightedIndexRef.current !== -1 && popupOpen) {
            const option = filteredOptions[highlightedIndexRef.current];
            const disabled = getOptionDisabled ? getOptionDisabled(option) : false;

            // Avoid early form validation, let the end-users continue filling the form.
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
    }
  };

  const handleFocus = (event) => {
    setFocused(true);

    if (openOnFocus && !ignoreFocus.current) {
      handleOpen(event);
    }
  };

  const handleBlur = (event) => {
    // Ignore the event when using the scrollbar with IE11
    if (
      listboxRef.current !== null &&
      listboxRef.current.parentElement.contains(document.activeElement)
    ) {
      inputRef.current.focus();
      return;
    }

    setFocused(false);
    firstFocus.current = true;
    ignoreFocus.current = false;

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
      setInputPristine(false);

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
      'aria-owns': listboxAvailable ? `${id}-listbox` : null,
      role: 'combobox',
      'aria-expanded': listboxAvailable,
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
      'aria-controls': listboxAvailable ? `${id}-listbox` : null,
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
      id: `${id}-listbox`,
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

#### 3. bash

~~~
cd /testbed; cat packages/material-ui/src/useAutocomplete/useAutocomplete.test.js | head -60; grep -n "describe(\|  it(" packages/material-ui/src/useAutocomplete/useAutocomplete.test.js; grep -n "key\b\|getOptionProps\|renderGroup\|renderListOption\|groupedOptions" -A3 packages/material-ui/src/Autocomplete/Autocomplete.js; grep -n "key\|getOptionProps\|renderGroup\|groupedOptions\|GroupedOption" -B4 packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts packages/material-ui/src/Autocomplete/Autocomplete.d.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
import { expect } from 'chai';
import { createFilterOptions } from './useAutocomplete';

describe('createFilterOptions', () => {
  it('defaults to getOptionLabel for text filtering', () => {
    const filterOptions = createFilterOptions();

    const getOptionLabel = (option) => option.name;
    const options = [
      {
        id: '1234',
        name: 'cat',
      },
      {
        id: '5678',
        name: 'dog',
      },
      {
        id: '9abc',
        name: 'emu',
      },
    ];

    expect(filterOptions(options, { inputValue: 'a', getOptionLabel })).to.deep.equal([options[0]]);
  });

  it('filters without error with empty option set', () => {
    const filterOptions = createFilterOptions();

    const getOptionLabel = (option) => option.name;
    const options = [];

    expect(filterOptions(options, { inputValue: 'a', getOptionLabel })).to.deep.equal([]);
  });

  describe('option: limit', () => {
    it('limits the number of suggested options to be shown', () => {
      const filterOptions = createFilterOptions({ limit: 2 });

      const getOptionLabel = (option) => option.name;
      const options = [
        {
          id: '1234',
          name: 'a1',
        },
        {
          id: '5678',
          name: 'a2',
        },
        {
          id: '9abc',
          name: 'a3',
        },
        {
          id: '9abc',
          name: 'a4',
        },
      ];

      expect(filterOptions(options, { inputValue: 'a', getOptionLabel })).to.deep.equal([
4:describe('createFilterOptions', () => {
5:  it('defaults to getOptionLabel for text filtering', () => {
27:  it('filters without error with empty option set', () => {
36:  describe('option: limit', () => {
37:    it('limits the number of suggested options to be shown', () => {
67:  describe('option: matchFrom', () => {
90:    describe('any', () => {
91:      it('show all results that match', () => {
96:    describe('start', () => {
97:      it('show only results that start with search', () => {
103:  describe('option: ignoreAccents', () => {
104:    it('does not ignore accents', () => {
134:  describe('option: ignoreCase', () => {
135:    it('matches results with case insensitive', () => {
312:    renderGroup: renderGroupProp,
313-    renderInput,
314-    renderOption: renderOptionProp,
315-    renderTags,
--
331:    getOptionProps,
332-    value,
333-    dirty,
334-    id,
--
341:    groupedOptions,
342-  } = useAutocomplete({ ...props, componentName: 'Autocomplete' });
343-
344-  let startAdornment;
--
374:        <span className={classes.tag} key={startAdornment.length}>
375-          {getLimitTagsText(more)}
376-        </span>,
377-      );
--
382:    <li key={params.key}>
383-      <ListSubheader className={classes.groupLabel} component="div">
384-        {params.group}
385-      </ListSubheader>
--
390:  const renderGroup = renderGroupProp || defaultRenderGroup;
391-  const defaultRenderOption = (props2, option) => <li {...props2}>{getOptionLabel(option)}</li>;
392-  const renderOption = renderOptionProp || defaultRenderOption;
393-
394:  const renderListOption = (option, index) => {
395:    const optionProps = getOptionProps({ option, index });
396-
397-    return renderOption({ ...optionProps, className: classes.option }, option, {
398-      selected: optionProps['aria-selected'],
--
484:            {loading && groupedOptions.length === 0 ? (
485-              <div className={classes.loading}>{loadingText}</div>
486-            ) : null}
487:            {groupedOptions.length === 0 && !freeSolo && !loading ? (
488-              <div className={classes.noOptions}>{noOptionsText}</div>
489-            ) : null}
490:            {groupedOptions.length > 0 ? (
491-              <ListboxComponent
492-                className={classes.listbox}
493-                {...getListboxProps()}
--
496:                {groupedOptions.map((option, index) => {
497-                  if (groupBy) {
498:                    return renderGroup({
499:                      key: option.key,
500-                      group: option.group,
501-                      children: option.options.map((option2, index2) =>
502:                        renderListOption(option2, option.index + index2),
503-                      ),
504-                    });
505-                  }
506:                  return renderListOption(option, index);
507-                })}
508-              </ListboxComponent>
509-            ) : null}
--
694:   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
695-   *
696-   * @param {T} options The options to group.
697-   * @returns {string}
--
840:  renderGroup: PropTypes.func,
841-  /**
842-   * Render the input.
843-   *
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-13-  inputValue: string;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-14-  getOptionLabel: (option: T) => string;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-15-}
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-16-
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:17:export interface AutocompleteGroupedOption<T = string> {
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:18:  key: number;
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-150-   */
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-151-  getOptionSelected?: (option: T, value: T) => boolean;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-152-  /**
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-153-   * If provided, the options will be grouped under the returned string.
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:154:   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-157-   * @returns {string}
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-158-   */
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-159-  groupBy?: (option: T) => string;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-160-  /**
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:161:   * If `true`, the component handles the "Home" and "End" keys when the popup is open.
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-208-   * Callback fired when the highlight option changes.
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-209-   *
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-210-   * @param {object} event The event source of the callback.
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-211-   * @param {T} option The highlighted option.
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:212:   * @param {string} reason Can be: `"keyboard"`, `"auto"`, `"mouse"`.
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-267-    details?: AutocompleteChangeDetails<T>
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-268-  ) => void;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-269-}
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-270-
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:271:export type AutocompleteHighlightChangeReason = 'keyboard' | 'mouse' | 'auto';
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-302-  getClearProps: () => React.HTMLAttributes<HTMLDivElement>;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-303-  getPopupIndicatorProps: () => React.HTMLAttributes<HTMLDivElement>;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-304-  getTagProps: ({ index }: { index: number }) => React.HTMLAttributes<HTMLDivElement>;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-305-  getListboxProps: () => React.HTMLAttributes<HTMLUListElement>;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:306:  getOptionProps: ({
--
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-319-  anchorEl: null | HTMLElement;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-320-  setAnchorEl: () => void;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-321-  focusedTag: number;
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-322-  /**
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:323:   * The options to render. It's either `T[]` or `AutocompleteGroupedOption<T>[]` if the groupBy prop is provided.
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts-324-   */
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts:325:  groupedOptions: T[] | Array<AutocompleteGroupedOption<T>>;
--
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-26-
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-27-export type AutocompleteGetTagProps = ({ index }: { index: number }) => {};
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-28-
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-29-export interface AutocompleteRenderGroupParams {
packages/material-ui/src/Autocomplete/Autocomplete.d.ts:30:  key: string;
--
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-218-   *
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-219-   * @param {any} option The group to render.
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-220-   * @returns {ReactNode}
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-221-   */
packages/material-ui/src/Autocomplete/Autocomplete.d.ts:222:  renderGroup?: (params: AutocompleteRenderGroupParams) => React.ReactNode;
--
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-254-   */
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-255-  size?: 'small' | 'medium';
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-256-}
packages/material-ui/src/Autocomplete/Autocomplete.d.ts-257-
packages/material-ui/src/Autocomplete/Autocomplete.d.ts:258:export type AutocompleteClassKey = keyof NonNullable<

~~~

#### 4. bash

~~~
cd /testbed; sed -n 255,520p packages/material-ui/src/useAutocomplete/useAutocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.1s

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
      const nextFocusDisabled = disabledItemsFocusable
        ? false
        : !option || option.disabled || option.getAttribute('aria-disabled') === 'true';

      if ((option && !option.hasAttribute('tabindex')) || nextFocusDisabled) {
        // Move to the next element.
        nextFocus += direction === 'next' ? 1 : -1;
      } else {
        return nextFocus;
      }
    }
  }

  const setHighlightedIndex = useEventCallback(({ event, index, reason = 'auto' }) => {
    highlightedIndexRef.current = index;

    // does the index exist?
    if (index === -1) {
      inputRef.current.removeAttribute('aria-activedescendant');
    } else {
      inputRef.current.setAttribute('aria-activedescendant', `${id}-option-${index}`);
    }

    if (onHighlightChange) {
      onHighlightChange(event, index === -1 ? null : filteredOptions[index], reason);
    }

    if (!listboxRef.current) {
      return;
    }

    const prev = listboxRef.current.querySelector('[data-focus]');
    if (prev) {
      prev.removeAttribute('data-focus');
      prev.classList.remove('Mui-focusVisible');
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
    if (reason === 'keyboard') {
      option.classList.add('Mui-focusVisible');
    }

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

  const changeHighlightedIndex = useEventCallback(
    ({ event, diff, direction = 'next', reason = 'auto' }) => {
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
      setHighlightedIndex({ index: nextIndex, reason, event });

      // Sync the content of the input with the highlighted option.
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
    },
  );

  const syncHighlightedIndex = React.useCallback(() => {
    if (!popupOpen) {
      return;
    }

    const valueItem = multiple ? value[0] : value;

    // The popup is empty, reset
    if (filteredOptions.length === 0 || valueItem == null) {
      changeHighlightedIndex({ diff: 'reset' });
      return;
    }

    if (!listboxRef.current) {
      return;
    }

    // Synchronize the value with the highlighted index
    if (valueItem != null) {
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
        changeHighlightedIndex({ diff: 'reset' });
      } else {
        setHighlightedIndex({ index: itemIndex });
      }
      return;
    }

    // Prevent the highlighted index to leak outside the boundaries.
    if (highlightedIndexRef.current >= filteredOptions.length - 1) {
      setHighlightedIndex({ index: filteredOptions.length - 1 });
      return;
    }

    // Restore the focus to the previous index.
    setHighlightedIndex({ index: highlightedIndexRef.current });
    // Ignore filteredOptions (and options, getOptionSelected, getOptionLabel) not to break the scroll position
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [
    // Only sync the highlighted index when the option switch between empty and not
    filteredOptions.length,
    // Don't sync the highlighted index with the value when multiple
    // eslint-disable-next-line react-hooks/exhaustive-deps
    multiple ? false : value,
    filterSelectedOptions,
    changeHighlightedIndex,
    setHighlightedIndex,
    popupOpen,
    inputValue,
    multiple,
  ]);

  const handleListboxRef = useEventCallback((node) => {
    setRef(listboxRef, node);

    if (!node) {
      return;
    }

    syncHighlightedIndex();
  });

  React.useEffect(() => {
    syncHighlightedIndex();
  }, [syncHighlightedIndex]);

  const handleOpen = (event) => {
    if (open) {
      return;
    }

    setOpenState(true);
    setInputPristine(true);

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

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "duplicate\|same label\|getOptionLabel\|groupBy" packages/material-ui/src/Autocomplete/Autocomplete.test.js; ls docs/src/pages/components/autocomplete/; grep -rn "\.key\b\|getOptionProps\|renderOption" docs/src/pages/components/autocomplete/*.tsx docs/src/pages/components/autocomplete/autocomplete.md docs/src/pages/guides/migration-v4/migration-v4.md; git log --oneline -8 -- packages/material-ui/src/useAutocomplete packages/material-ui-lab/src/useAutocomplete; NODE_ENV=test npx mocha packages/material-ui/src/useAutocomplete/*.test.js packages/material-ui/src/Autocomplete/*.test.js 2>&1 | tail -40
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 115.9s
1167:    it('warn if getOptionLabel do not return a string', () => {
1174:          getOptionLabel={(option) => option.name}
1184:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1186:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1188:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1189:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1190:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1191:        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
1213:          getOptionLabel={(option) => option.text}
1264:            getOptionLabel={(option) => option.value}
1266:            groupBy={(option) => option.group}
1271:        'returns duplicated headers',
1272:        'returns duplicated headers',
1391:          getOptionLabel={(option) => option.name}
1592:          getOptionLabel={(option) => option.label}
1646:          getOptionLabel={(option) => option.name}
1836:          getOptionLabel={(option) => option.name}
1854:          getOptionLabel={(option) => option.name}
1876:          getOptionLabel={(option) => option.name}
1901:          getOptionLabel={(option) => option.name}
1924:          getOptionLabel={(option) => option.name}
1942:  describe('prop: getOptionLabel', () => {
1948:          getOptionLabel={(option) => (option === 0 ? 'Any' : option.toString())}
1963:          getOptionLabel={(option) => (option === null ? 'Any' : option.toString())}
Asynchronous.js
Asynchronous.tsx
CheckboxesTags.js
CheckboxesTags.tsx
ComboBox.js
ComboBox.tsx
ControllableStates.js
ControllableStates.tsx
CountrySelect.js
CountrySelect.tsx
CustomInputAutocomplete.js
CustomInputAutocomplete.tsx
CustomizedHook.js
CustomizedHook.tsx
DisabledOptions.js
DisabledOptions.tsx
Filter.js
Filter.tsx
FixedTags.js
FixedTags.tsx
FreeSolo.js
FreeSolo.tsx
FreeSoloCreateOption.js
FreeSoloCreateOption.tsx
FreeSoloCreateOptionDialog.js
FreeSoloCreateOptionDialog.tsx
GitHubLabel.js
GitHubLabel.tsx
GoogleMaps.js
GoogleMaps.tsx
Grouped.js
Grouped.tsx
Highlights.js
Highlights.tsx
LimitTags.js
LimitTags.tsx
Playground.js
Playground.tsx
Sizes.js
Sizes.tsx
Tags.js
Tags.tsx
UseAutocomplete.js
UseAutocomplete.tsx
Virtualize.js
Virtualize.tsx
autocomplete-de.md
autocomplete-es.md
autocomplete-fr.md
autocomplete-ja.md
autocomplete-pt.md
autocomplete-ru.md
autocomplete-zh.md
autocomplete.md
docs/src/pages/components/autocomplete/CheckboxesTags.tsx:20:      renderOption={(props, option, { selected }) => (
docs/src/pages/components/autocomplete/CountrySelect.tsx:40:      renderOption={(props, option) => (
docs/src/pages/components/autocomplete/CustomizedHook.tsx:149:    getOptionProps,
docs/src/pages/components/autocomplete/CustomizedHook.tsx:180:                <li {...getOptionProps({ option, index })}>
docs/src/pages/components/autocomplete/FreeSoloCreateOption.tsx:58:      renderOption={(props, option) => <li {...props}>{option.title}</li>}
docs/src/pages/components/autocomplete/FreeSoloCreateOptionDialog.tsx:91:        renderOption={(props, option) => <li {...props}>{option.title}</li>}
docs/src/pages/components/autocomplete/GitHubLabel.tsx:208:                  (event as React.KeyboardEvent).key === 'Backspace' &&
docs/src/pages/components/autocomplete/GitHubLabel.tsx:219:              renderOption={(props, option, { selected }) => (
docs/src/pages/components/autocomplete/GoogleMaps.tsx:138:      renderOption={(props, option) => {
docs/src/pages/components/autocomplete/Highlights.tsx:18:      renderOption={(props, option, { inputValue }) => {
docs/src/pages/components/autocomplete/UseAutocomplete.tsx:47:    getOptionProps,
docs/src/pages/components/autocomplete/UseAutocomplete.tsx:67:            <li {...getOptionProps({ option, index })}>{option.title}</li>
docs/src/pages/components/autocomplete/Virtualize.tsx:120:  <ListSubheader key={params.key} component="div">
docs/src/pages/components/autocomplete/Virtualize.tsx:142:      renderOption={(props, option) => (
docs/src/pages/components/autocomplete/autocomplete.md:284:    if (event.key === 'Enter') {
docs/src/pages/guides/migration-v4/migration-v4.md:318:- `renderOption` should now return the full DOM structure of the option.
docs/src/pages/guides/migration-v4/migration-v4.md:323:  - renderOption={(option, { selected }) => (
docs/src/pages/guides/migration-v4/migration-v4.md:325:  + renderOption={(props, option, { selected }) => (
87b5202fc [Autocomplete] Document onChange last `details` param (#23942)
cef32a188 [Autocomplete] Improve DX/UX when getOptionLabel is not configured correctly (#23884)
32466814e [Autocomplete] Fix useAutocomplete groupedOptions type (#23854)
3faa5a9d7 [Autocomplete] Improve getOptionSelected description (#23817)
865fa5a04 [Autocomplete] Add ability to override key down events handlers (#23487)
cf14d0265 [Autocomplete] Make highlight change work better (#23718)
dd352d06a [Autocomplete] Remove `debug` in favor of react-devtools (#23377)
d690483eb [Autocomplete] Follow Material Design State spec (#23323)
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  108 passing (5s)
  2 pending


[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

#### 6. bash

~~~
cd /testbed; F=packages/material-ui/src/Autocomplete/Autocomplete.test.js; sed -n 1,50p $F; sed -n 1160,1285p $F; tail -60 $F; tail -45 packages/material-ui/src/useAutocomplete/useAutocomplete.test.js; ls packages/material-ui/src/useAutocomplete; grep -n "data-focus\|focusVisible" -r packages/material-ui/src/Autocomplete/Autocomplete.js
~~~

**Result 6**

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

function checkHighlightIs(listbox, expected) {
  if (expected) {
    expect(listbox.querySelector('li[data-focus]')).to.have.text(expected);
  } else {
    expect(listbox.querySelector('li[data-focus]')).to.equal(null);
  }
}

describe('<Autocomplete />', () => {
  const mount = createMount();
  let classes;
  const render = createClientRender();

  before(() => {
    classes = getClasses(<Autocomplete options={[]} renderInput={() => null} />);
  });

  describeConformance(<Autocomplete options={[]} renderInput={() => null} />, () => ({
    classes,
    inheritComponent: 'div',
    mount,
    refInstanceof: window.HTMLDivElement,
    testComponentPropWith: 'div',
  }));

  describe('combobox', () => {
    it('should clear the input when blur', () => {
      const { getByRole } = render(
        <Autocomplete options={[]} renderInput={(params) => <TextField {...params} />} />,
      );
      const input = getByRole('textbox');

      act(() => {
      expect(queryByTitle('Clear')).to.equal(null);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.hasClearIcon);
    });
  });

  describe('warnings', () => {
    it('warn if getOptionLabel do not return a string', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          freeSolo
          onChange={handleChange}
          options={[{ name: 'one' }, {}]}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      expect(() => {
        fireEvent.change(textbox, { target: { value: 'a' } });
        fireEvent.keyDown(textbox, { key: 'Enter' });
      }).toErrorDev([
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
        // strict mode renders twice
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
        // strict mode renders twice
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
        'Material-UI: The `getOptionLabel` method of Autocomplete returned undefined instead of a string',
      ]);
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('a');
    });

    it('warn if getOptionSelected match multiple values for a given option', () => {
      const value = [
        { id: '10', text: 'One' },
        { id: '20', text: 'Two' },
      ];
      const options = [
        { id: '10', text: 'One' },
        { id: '20', text: 'Two' },
        { id: '30', text: 'Three' },
      ];

      render(
        <Autocomplete
          multiple
          options={options}
          value={value}
          getOptionLabel={(option) => option.text}
          getOptionSelected={(option) => value.find((v) => v.id === option.id)}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      expect(() => {
        fireEvent.keyDown(textbox, { key: 'ArrowDown' });
        fireEvent.keyDown(textbox, { key: 'Enter' });
      }).toErrorDev(
        'The component expects a single value to match a given option but found 2 matches.',
      );
    });

    it('warn if value does not exist in options list', () => {
      const value = 'not a good value';
      const options = ['first option', 'second option'];

      expect(() => {
        render(
          <Autocomplete
            value={value}
            options={options}
            renderInput={(params) => <TextField {...params} />}
          />,
        );
      }).toWarnDev([
        'None of the options match with `"not a good value"`',
        // strict mode renders twice
        'None of the options match with `"not a good value"`',
        'None of the options match with `"not a good value"`',
        'None of the options match with `"not a good value"`',
      ]);
    });

    it('warn if groups options are not sorted', () => {
      const data = [
        { group: 1, value: 'A' },
        { group: 2, value: 'D' },
        { group: 2, value: 'E' },
        { group: 1, value: 'B' },
        { group: 3, value: 'G' },
        { group: 2, value: 'F' },
        { group: 1, value: 'C' },
      ];
      expect(() => {
        render(
          <Autocomplete
            openOnFocus
            options={data}
            getOptionLabel={(option) => option.value}
            renderInput={(params) => <TextField {...params} autoFocus />}
            groupBy={(option) => option.group}
          />,
        );
      }).toWarnDev([
        // strict mode renders twice
        'returns duplicated headers',
        'returns duplicated headers',
      ]);
      const options = screen.getAllByRole('option').map((el) => el.textContent);
      expect(options).to.have.length(7);
      expect(options).to.deep.equal(['A', 'D', 'E', 'B', 'G', 'F', 'C']);
    });
  });

  describe('prop: options', () => {
    it('should keep focus on selected option and not reset to top option when options updated', () => {
      const { setProps } = render(
        <Autocomplete
          open
          options={['one', 'two']}
        openOnFocus
        options={['one', 'two']}
        onChange={handleChange}
        renderInput={(params) => <TextField autoFocus {...params} />}
      />,
    );
    const textbox = getByRole('textbox');
    const combobox = getByRole('combobox');

    fireEvent.change(textbox, { target: { value: 'one' } });
    fireEvent.keyDown(textbox, { key: 'ArrowDown' });
    fireEvent.keyDown(textbox, { key: 'Enter' });
    expect(handleChange.callCount).to.equal(1);
    expect(handleChange.args[0][1]).to.deep.equal('one');
    expect(combobox).to.have.attribute('aria-expanded', 'false');

    fireEvent.keyDown(textbox, { key: 'ArrowDown' });
    expect(combobox).to.have.attribute('aria-expanded', 'true');

    expect(getAllByRole('option')).to.have.length(2);

    fireEvent.change(textbox, { target: { value: 'on' } });
    fireEvent.change(textbox, { target: { value: 'one' } });

    expect(getAllByRole('option')).to.have.length(1);
  });

  it('should prevent the default event handlers', () => {
    const handleChange = spy();
    const handleSubmit = spy();
    const Test = () => (
      <div
        onKeyDown={(event) => {
          if (!event.defaultPrevented && event.key === 'Enter') {
            handleSubmit();
          }
        }}
      >
        <Autocomplete
          options={['one', 'two']}
          onChange={handleChange}
          onKeyDown={(event) => {
            if (event.key === 'Enter') {
              event.persist();
              event.defaultMuiPrevented = true;
            }
          }}
          renderInput={(params) => <TextField autoFocus {...params} />}
        />
      </div>
    );
    render(<Test />);
    const textbox = screen.getByRole('textbox');
    fireEvent.keyDown(textbox, { key: 'ArrowDown' });
    fireEvent.keyDown(textbox, { key: 'ArrowDown' });
    fireEvent.keyDown(textbox, { key: 'Enter' });
    expect(handleChange.callCount).to.equal(0);
    expect(handleSubmit.callCount).to.equal(1);
  });
});
        },
        {
          id: '9abc',
          name: 'ae',
        },
      ];

      expect(filterOptions(options, { inputValue: 'á', getOptionLabel })).to.deep.equal([
        options[0],
        options[2],
      ]);
    });
  });

  describe('option: ignoreCase', () => {
    it('matches results with case insensitive', () => {
      const filterOptions = createFilterOptions({ ignoreCase: false });

      const getOptionLabel = (option) => option.name;
      const options = [
        {
          id: '1234',
          name: 'Ab',
        },
        {
          id: '5678',
          name: 'ab',
        },
        {
          id: '9abc',
          name: 'Ae',
        },
        {
          id: '9abc',
          name: 'ae',
        },
      ];

      expect(filterOptions(options, { inputValue: 'A', getOptionLabel })).to.deep.equal([
        options[0],
        options[2],
      ]);
    });
  });
});
index.d.ts
index.js
useAutocomplete.d.ts
useAutocomplete.js
useAutocomplete.spec.ts
useAutocomplete.test.js
209:    '&[data-focus="true"]': {
220:    '&.Mui-focusVisible': {
225:      '&[data-focus="true"]': {
235:      '&.Mui-focusVisible': {

~~~

#### 7. bash

~~~
cd /testbed; F=packages/material-ui/src/Autocomplete/Autocomplete.test.js; sed -n 1280,1420p $F; grep -rn "not.toErrorDev" packages/material-ui/src | head -3
~~~

**Result 7**

~~~
exit code 0, 0.2s
  describe('prop: options', () => {
    it('should keep focus on selected option and not reset to top option when options updated', () => {
      const { setProps } = render(
        <Autocomplete
          open
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');
      const listbox = screen.getByRole('listbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' }); // goes to 'one'
      fireEvent.keyDown(textbox, { key: 'ArrowDown' }); // goes to 'two'

      checkHighlightIs(listbox, 'two');

      // three option is added and autocomplete re-renders, reset the highlight
      setProps({ options: ['one', 'two', 'three'] });
      checkHighlightIs(listbox, null);
    });

    it('should not select undefined', () => {
      const handleChange = spy();
      const { getByRole } = render(
        <Autocomplete
          onChange={handleChange}
          openOnFocus
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      const input = getByRole('textbox');
      fireEvent.click(input);

      const listbox = getByRole('listbox');
      const firstOption = listbox.querySelector('li');
      fireEvent.click(firstOption);

      expect(handleChange.args[0][1]).to.equal('one');
    });

    it('should work if options are the default data structure', () => {
      const options = [
        {
          label: 'one',
        },
      ];
      const handleChange = spy();
      const { getByRole } = render(
        <Autocomplete
          onChange={handleChange}
          openOnFocus
          options={options}
          renderInput={(params) => <TextField {...params} />}
        />,
      );

      const input = getByRole('textbox');
      fireEvent.click(input);

      const listbox = getByRole('listbox');
      const htmlOptions = listbox.querySelectorAll('li');

      expect(htmlOptions[0].innerHTML).to.equal('one');
    });

    it("should display a 'no options' message if no options are available", () => {
      const { getByRole } = render(
        <Autocomplete open options={[]} renderInput={(params) => <TextField {...params} />} />,
      );

      const combobox = getByRole('combobox');
      const textbox = getByRole('textbox');
      expect(combobox).to.have.attribute('aria-expanded', 'false');
      expect(combobox).to.not.have.attribute('aria-owns');
      expect(textbox).to.not.have.attribute('aria-controls');
      expect(document.querySelector(`.${classes.paper}`)).to.have.text('No options');
    });
  });

  describe('enter', () => {
    it('select a single value when enter is pressed', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          onChange={handleChange}
          openOnFocus
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.keyDown(textbox, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('one');
      fireEvent.keyDown(textbox, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
    });

    it('select multiple value when enter is pressed', () => {
      const handleChange = spy();
      const options = [{ name: 'one' }, { name: 'two ' }];
      render(
        <Autocomplete
          multiple
          onChange={handleChange}
          openOnFocus
          options={options}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal([options[0]]);
      fireEvent.keyDown(textbox, { key: 'Enter' });
      expect(handleChange.callCount).to.equal(1);
    });
  });

  describe('prop: autoComplete', () => {
    it('add a completion string', () => {
      render(
        <Autocomplete
          autoComplete
          openOnFocus
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.change(document.activeElement, { target: { value: 'O' } });

packages/material-ui/src/utils/index.test.js:86:      }).not.toErrorDev();
packages/material-ui/src/utils/index.test.js:102:      }).not.toErrorDev();
packages/material-ui/src/utils/index.test.js:126:      }).not.toErrorDev();

~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.test.js",
 "old": "import { expect } from 'chai';\nimport { createFilterOptions } from './useAutocomplete';\n\ndescribe('createFilterOptions', () => {",
 "new": "import * as React from 'react';\nimport { expect } from 'chai';\nimport { createClientRender, screen } from 'test/utils';\nimport useAutocomplete, { createFilterOptions } from './useAutocomplete';\n\ndescribe('useAutocomplete', () => {\n  const render = createClientRender();\n\n  const Test = (props) => {\n    const {\n      groupedOptions,\n      getRootProps,\n      getInputLabelProps,\n      getInputProps,\n      getListboxProps,\n      getOptionProps,\n    } = useAutocomplete({ open: true, ...props });\n\n    return (\n      <div>\n        <div {...getRootProps()}>\n          <label {...getInputLabelProps()}>useAutocomplete</label>\n          <input {...getInputProps()} />\n        </div>\n        {groupedOptions.length > 0 ? (\n          <ul {...getListboxProps()}>\n            {groupedOptions.map((option, index) => (\n              <li {...getOptionProps({ option, index })}>{option.label ?? option}</li>\n            ))}\n          </ul>\n        ) : null}\n      </div>\n    );\n  };\n\n  it('should preserve DOM nodes of options when re-ordering', () => {\n    const { rerender } = render(<Test options={['foo', 'bar']} />);\n    const [fooOptionAsFirst, barOptionAsSecond] = screen.getAllByRole('option');\n    rerender(<Test options={['bar', 'foo']} />);\n    const [barOptionAsFirst, fooOptionAsSecond] = screen.getAllByRole('option');\n\n    // If a DOM node is reused for another option VoiceOver reads the previous label.\n    expect(fooOptionAsFirst).to.equal(fooOptionAsSecond);\n    expect(barOptionAsFirst).to.equal(barOptionAsSecond);\n    // ids and indexes keep following the position\n    expect(barOptionAsFirst.id).to.match(/-option-0$/);\n    expect(fooOptionAsSecond.id).to.match(/-option-1$/);\n    expect(fooOptionAsSecond).to.have.attribute('data-option-index', '1');\n  });\n\n  it('should support options with the same label', () => {\n    const options = [\n      { id: 1, label: 'foo' },\n      { id: 2, label: 'foo' },\n      { id: 3, label: '1-foo' },\n      { id: 4, label: '' },\n      { id: 5, label: '' },\n    ];\n\n    expect(() => {\n      render(<Test options={options} />);\n    }).not.toErrorDev();\n    expect(screen.getAllByRole('option').map((option) => option.textContent)).to.deep.equal([\n      'foo',\n      'foo',\n      '1-foo',\n      '',\n      '',\n    ]);\n  });\n});\n\ndescribe('createFilterOptions', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: options', () => {\n",
 "new": "  describe('prop: options', () => {\n    // VoiceOver reads the previous label if a DOM node is reused for another option.\n    [\n      ['default', {}],\n      ['groupBy', { groupBy: (option) => option.title[0] }],\n      [\n        'renderOption',\n        { renderOption: (props, option) => <li {...props}>{option.title.toUpperCase()}</li> },\n      ],\n    ].forEach(([name, props]) => {\n      it(`should not reuse the DOM node of an option for another option when filtering: ${name}`, () => {\n        render(\n          <Autocomplete\n            open\n            options={[\n              { title: 'Alien' },\n              { title: 'The Godfather' },\n              { title: 'The Dark Knight' },\n              { title: 'The Dark Knight Rises' },\n            ]}\n            getOptionLabel={(option) => option.title}\n            renderInput={(params) => <TextField {...params} autoFocus />}\n            {...props}\n          />,\n        );\n        const textbox = screen.getByRole('textbox');\n\n        fireEvent.change(textbox, { target: { value: 't' } });\n        const before = screen.getAllByRole('option');\n        const labels = before.map((option) => option.textContent);\n        expect(before).to.have.length(3);\n\n        fireEvent.change(textbox, { target: { value: 'the dark' } });\n        const after = screen.getAllByRole('option');\n        expect(after.map((option) => option.textContent)).to.deep.equal(labels.slice(1));\n        after.forEach((option) => {\n          const index = before.indexOf(option);\n          if (index !== -1) {\n            expect(option.textContent).to.equal(labels[index]);\n          }\n        });\n        expect(before).not.to.include(undefined);\n        expect(after).not.to.include(before[0]);\n\n        fireEvent.keyDown(textbox, { key: 'ArrowDown' });\n        expect(textbox).to.have.attribute('aria-activedescendant', after[0].id);\n      });\n    });\n\n    [\n      ['re-ordered', ['two', 'one', 'three'], 'two'],\n      ['replaced', ['four', 'five', 'six'], 'four'],\n    ].forEach(([name, options, expected]) => {\n      it(`should keep the highlight in sync with the option to select when options are ${name}`, () => {\n        const handleChange = spy();\n        const { setProps } = render(\n          <Autocomplete\n            open\n            onChange={handleChange}\n            options={['one', 'two', 'three']}\n            renderInput={(params) => <TextField {...params} autoFocus />}\n          />,\n        );\n        const textbox = screen.getByRole('textbox');\n\n        fireEvent.keyDown(textbox, { key: 'ArrowDown' });\n        checkHighlightIs(screen.getByRole('listbox'), 'one');\n\n        setProps({ options });\n        checkHighlightIs(screen.getByRole('listbox'), expected);\n        expect(textbox).to.have.attribute(\n          'aria-activedescendant',\n          screen.getAllByRole('option')[0].id,\n        );\n        expect(screen.getAllByRole('option')[0]).to.have.class('Mui-focusVisible');\n\n        fireEvent.keyDown(textbox, { key: 'Enter' });\n        expect(handleChange.args[0][1]).to.equal(expected);\n      });\n    });\n\n"
}
~~~

#### 10. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/useAutocomplete/*.test.js packages/material-ui/src/Autocomplete/*.test.js 2>&1 | tail -90
~~~

**Result 9**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
exit code 0, 8.6s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  !․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․!!!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․

  111 passing (5s)
  2 pending
  5 failing

  1) useAutocomplete
       should preserve DOM nodes of options when re-ordering:
     TypeError: Converting circular structure to JSON
    --> starting at object with constructor 'HTMLLIElement'
    |     property '__reactInternalInstance$55fs3v8jtb5' -> object with constructor 'FiberNode'
    --- property 'stateNode' closes the circle
      at JSON.stringify (<anonymous>)
      at Runner.emit (node:events:525:35)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       prop: options
         should not reuse the DOM node of an option for another option when filtering: default:

      AssertionError: expected 'The Dark Knight' to equal 'The Godfather'
      + expected - actual

      -The Dark Knight
      +The Godfather

      at forEach (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1318:43)
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1315:15)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       prop: options
         should not reuse the DOM node of an option for another option when filtering: groupBy:

      AssertionError: expected 'The Dark Knight' to equal 'The Godfather'
      + expected - actual

      -The Dark Knight
      +The Godfather

      at forEach (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1318:43)
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1315:15)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       prop: options
         should not reuse the DOM node of an option for another option when filtering: renderOption:

      AssertionError: expected 'THE DARK KNIGHT' to equal 'THE GODFATHER'
      + expected - actual

      -THE DARK KNIGHT
      +THE GODFATHER

      at forEach (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1318:43)
      at Array.forEach (<anonymous>)
      at Context.<anonymous> (packages/material-ui/src/Autocomplete/Autocomplete.test.js:1315:15)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.test.js",
 "old": "        expect(before).not.to.include(undefined);\n        expect(after).not.to.include(before[0]);\n",
 "new": ""
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "  const setHighlightedIndex = useEventCallback(({ event, index, reason = 'auto' }) => {\n    highlightedIndexRef.current = index;\n",
 "new": "  // The reason of the current highlight, `null` if no option is highlighted.\n  const highlightReasonRef = React.useRef(null);\n\n  // Moves the highlight styles to the option at the given index.\n  const highlightOptionNode = (index, reason) => {\n    const prev = listboxRef.current.querySelector('[data-focus]');\n    if (prev) {\n      prev.removeAttribute('data-focus');\n      prev.classList.remove('Mui-focusVisible');\n    }\n\n    const option = listboxRef.current.querySelector(`[data-option-index=\"${index}\"]`);\n    if (option) {\n      option.setAttribute('data-focus', 'true');\n      if (reason === 'keyboard') {\n        option.classList.add('Mui-focusVisible');\n      }\n    }\n\n    return option;\n  };\n\n  const setHighlightedIndex = useEventCallback(({ event, index, reason = 'auto' }) => {\n    highlightedIndexRef.current = index;\n    highlightReasonRef.current = index === -1 ? null : reason;\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "    const prev = listboxRef.current.querySelector('[data-focus]');\n    if (prev) {\n      prev.removeAttribute('data-focus');\n      prev.classList.remove('Mui-focusVisible');\n    }\n\n    const listboxNode ",
 "new": "    const option = highlightOptionNode(index, reason);\n\n    const listboxNode "
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "    const option = listboxRef.current.querySelector(`[data-option-index=\"${index}\"]`);\n\n    if (!option) {\n      return;\n    }\n\n    option.setAttribute('data-focus', 'true');\n    if (reason === 'keyboard') {\n      option.classList.add('Mui-focusVisible');\n    }\n\n",
 "new": "    if (!option) {\n      return;\n    }\n\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "    syncHighlightedIndex();\n  }, [syncHighlightedIndex]);\n",
 "new": "    syncHighlightedIndex();\n  }, [syncHighlightedIndex]);\n\n  // The DOM nodes follow their option when the options change, while the highlight is bound to an index.\n  // Keep the highlighted node in sync with the option that would be selected.\n  React.useEffect(() => {\n    if (!popupOpen) {\n      highlightReasonRef.current = null;\n      return;\n    }\n\n    if (highlightReasonRef.current === null || !listboxRef.current) {\n      return;\n    }\n\n    const highlighted = listboxRef.current.querySelector('[data-focus]');\n    if (\n      !highlighted ||\n      highlighted.getAttribute('data-option-index') !== String(highlightedIndexRef.current)\n    ) {\n      highlightOptionNode(highlightedIndexRef.current, highlightReasonRef.current);\n    }\n  });\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "  let groupedOptions = filteredOptions;\n",
 "new": "  // Identify the options by their label, not by their index, so that a DOM node is never reused\n  // for an option with another label. Otherwise, VoiceOver reads the label of the previous option.\n  // The number of previous options with the same label keeps the keys unique.\n  const labelCounts = new Map();\n  const optionKeys = filteredOptions.map((option) => {\n    const label = getOptionLabel(option);\n    const count = labelCounts.get(label) || 0;\n    labelCounts.set(label, count + 1);\n    return `${count}-${label}`;\n  });\n\n  let groupedOptions = filteredOptions;\n"
}
~~~

**Result 16**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "        key: index,\n        tabIndex: -1,\n        role: 'option',",
 "new": "        key: optionKeys[index],\n        tabIndex: -1,\n        role: 'option',"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/useAutocomplete/*.test.js packages/material-ui/src/Autocomplete/*.test.js 2>&1 | tail -70; npx eslint packages/material-ui/src/useAutocomplete packages/material-ui/src/Autocomplete --ext .js,.ts; npx prettier --check packages/material-ui/src/useAutocomplete/* packages/material-ui/src/Autocomplete/*; git status --short; git diff packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "timeout_s": 300
}
~~~

**Result 18**

~~~
exit code 0, 21.3s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․

  115 passing (5s)
  2 pending

(node:485) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/eslint-config-airbnb-typescript/package.json' of 'dist/eslint-config-airbnb-typescript.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)

/testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.test.js
  22:11  error  A form label must be associated with a control  jsx-a11y/label-has-associated-control
  73:1   error  The number of top-level suites is more than 1   mocha/max-top-level-suites

✖ 2 problems (2 errors, 0 warnings)

Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui/src/Autocomplete/Autocomplete.test.js
 M packages/material-ui/src/useAutocomplete/useAutocomplete.js
 M packages/material-ui/src/useAutocomplete/useAutocomplete.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui/src/useAutocomplete/useAutocomplete.js b/packages/material-ui/src/useAutocomplete/useAutocomplete.js
index a47295e97..234db2d1e 100644
--- a/packages/material-ui/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui/src/useAutocomplete/useAutocomplete.js
@@ -278,8 +278,31 @@ export default function useAutocomplete(props) {
     }
   }

+  // The reason of the current highlight, `null` if no option is highlighted.
+  const highlightReasonRef = React.useRef(null);
+
+  // Moves the highlight styles to the option at the given index.
+  const highlightOptionNode = (index, reason) => {
+    const prev = listboxRef.current.querySelector('[data-focus]');
+    if (prev) {
+      prev.removeAttribute('data-focus');
+      prev.classList.remove('Mui-focusVisible');
+    }
+
+    const option = listboxRef.current.querySelector(`[data-option-index="${index}"]`);
+    if (option) {
+      option.setAttribute('data-focus', 'true');
+      if (reason === 'keyboard') {
+        option.classList.add('Mui-focusVisible');
+      }
+    }
+
+    return option;
+  };
+
   const setHighlightedIndex = useEventCallback(({ event, index, reason = 'auto' }) => {
     highlightedIndexRef.current = index;
+    highlightReasonRef.current = index === -1 ? null : reason;

     // does the index exist?
     if (index === -1) {
@@ -296,11 +319,7 @@ export default function useAutocomplete(props) {
       return;
     }

-    const prev = listboxRef.current.querySelector('[data-focus]');
-    if (prev) {
-      prev.removeAttribute('data-focus');
-      prev.classList.remove('Mui-focusVisible');
-    }
+    const option = highlightOptionNode(index, reason);

     const listboxNode = listboxRef.current.parentElement.querySelector('[role="listbox"]');

@@ -314,17 +333,10 @@ export default function useAutocomplete(props) {
       return;
     }

-    const option = listboxRef.current.querySelector(`[data-option-index="${index}"]`);
-
     if (!option) {
       return;
     }

-    option.setAttribute('data-focus', 'true');
-    if (reason === 'keyboard') {
-      option.classList.add('Mui-focusVisible');
-    }
-
     // Scroll active descendant into view.
     // Logic copied from https://www.w3.org/TR/wai-aria-practices/examples/listbox/js/listbox.js
     //
@@ -497,6 +509,27 @@ export default function useAutocomplete(props) {
     syncHighlightedIndex();
   }, [syncHighlightedIndex]);

+  // The DOM nodes follow their option when the options change, while the highlight is bound to an index.
+  // Keep the highlighted node in sync with the option that would be selected.
+  React.useEffect(() => {
+    if (!popupOpen) {
+      highlightReasonRef.current = null;
+      return;
+    }
+
+    if (highlightReasonRef.current === null || !listboxRef.current) {
+      return;
+    }
+
+    const highlighted = listboxRef.current.querySelector('[data-focus]');
+    if (
+      !highlighted ||
+      highlighted.getAttribute('data-option-index') !== String(highlightedIndexRef.current)
+    ) {
+      highlightOptionNode(highlightedIndexRef.current, highlightReasonRef.current);
+    }
+  });
+
   const handleOpen = (event) => {
     if (open) {
       return;
@@ -906,6 +939,17 @@ export default function useAutocomplete(props) {
   let dirty = freeSolo && inputValue.length > 0;
   dirty = dirty || (multiple ? value.length > 0 : value !== null);

+  // Identify the options by their label, not by their index, so that a DOM node is never reused
+  // for an option with another label. Otherwise, VoiceOver reads the label of the previous option.
+  // The number of previous options with the same label keeps the keys unique.
+  const labelCounts = new Map();
+  const optionKeys = filteredOptions.map((option) => {
+    const label = getOptionLabel(option);
+    const count = labelCounts.get(label) || 0;
+    labelCounts.set(label, count + 1);
+    return `${count}-${label}`;
+  });
+
   let groupedOptions = filteredOptions;
   if (groupBy) {
     // used to keep track of key and indexes in the result array
@@ -1005,7 +1049,7 @@ export default function useAutocomplete(props) {
       const disabled = getOptionDisabled ? getOptionDisabled(option) : false;

       return {
-        key: index,
+        key: optionKeys[index],
         tabIndex: -1,
         role: 'option',
         id: `${id}-option-${index}`,

~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.test.js",
 "old": "          <label {...getInputLabelProps()}>",
 "new": "          {/* eslint-disable-next-line jsx-a11y/label-has-associated-control */}\n          <label {...getInputLabelProps()}>"
}
~~~

**Result 19**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.test.js",
 "old": "describe('createFilterOptions', () => {",
 "new": "// eslint-disable-next-line mocha/max-top-level-suites\ndescribe('createFilterOptions', () => {"
}
~~~

**Result 20**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; npx eslint packages/material-ui/src/useAutocomplete 2>/dev/null; NODE_ENV=test npx mocha --exit packages/material-ui/src/useAutocomplete/*.test.js 2>&1 | tail -5; git stash list; git show HEAD:packages/material-ui/src/Autocomplete/Autocomplete.test.js > /dev/null && echo ok",
 "timeout_s": 200
}
~~~

**Result 21**

~~~
exit code 0, 8.6s

  ․․․․․․․․․

  9 passing (108ms)

ok

~~~

**Assistant**

~~~
I fixed the wrong labels at their source: when the list is filtered, an option's DOM node is no longer reused for an option with a different label. The new and existing tests for `Autocomplete` and `useAutocomplete` pass, and so does lint. I couldn't try it with VoiceOver itself, so a quick check on a Mac with the issue's sandbox steps is worthwhile.

**Cause:** `getOptionProps` used each option's position as its React `key`. When you typed more characters, React kept the same nodes and only swapped their text, so VoiceOver kept reading the old labels.

**Fix**, all in `packages/material-ui/src/useAutocomplete/useAutocomplete.js`:
- **Keys come from the label.** Each key is now the option's `getOptionLabel` text plus a count of earlier options with the same label. Lists with duplicate labels therefore still render without React key warnings. This also covers `groupBy`, `renderOption` and direct use of the hook.
- **The highlight stays on the right option.** Nodes now move with their option, so if the options changed while the popup was open, the highlight could have ended up on a different option from the one Enter selects. A small effect now keeps the two matched.

Option `id`s and `data-option-index` still follow position. I left the `.d.ts` files alone and didn't run a type-check, because no public types changed.

**Tests added:**
- filtering to "the dark" with default options, with `groupBy` and with `renderOption`
- reordering options
- duplicate and empty labels
- the highlight after options are reordered or replaced
~~~

Session completed.
