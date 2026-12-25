# mui__material-ui-23229

Local evaluation result: unresolved.

Submitted patch SHA-256: `a51a9f8921a724aa220606effdfd1b2f0fa5ad75a1787a065ee49d55ac171526`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -rln "useAutocomplete\|InputProps.ref\|getInputProps" --include=*.ts --include=*.tsx --include=*.js --include=*.md packages docs/src docs/data docs/pages 2>/dev/null | grep -v node_modules | grep -v build/; grep -n '"test\|"typescript\|"proptypes\|"docs:api' package.json
~~~

**Result 1**

~~~
exit code 0, 0.9s
56520e757 v5.0.0-alpha.14
c9a02f91b [benchmark] Create separate workspace (#23209)
d23107ebb [Box] Deprecate system props (#23206)
 M package.json
 M yarn.lock
?? custom-reporter.js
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
docs/src/pages/components/autocomplete/GitHubLabel.js
docs/src/pages/components/autocomplete/autocomplete-pt.md
docs/src/pages/components/autocomplete/autocomplete-ja.md
docs/src/pages/components/autocomplete/autocomplete-fr.md
docs/src/pages/components/autocomplete/GitHubLabel.tsx
docs/src/pages/components/autocomplete/UseAutocomplete.js
docs/src/pages/components/autocomplete/CustomInputAutocomplete.tsx
docs/src/pages/components/autocomplete/autocomplete.md
docs/src/pages/components/autocomplete/CustomizedHook.js
docs/src/pages/components/autocomplete/autocomplete-de.md
docs/src/pages/components/autocomplete/autocomplete-es.md
docs/src/pages/components/autocomplete/UseAutocomplete.tsx
docs/src/pages/components/autocomplete/autocomplete-zh.md
docs/src/pages/components/autocomplete/autocomplete-ru.md
docs/src/pages/components/autocomplete/CustomizedHook.tsx
docs/src/pages/components/autocomplete/CustomInputAutocomplete.js
docs/pages/blog/2020-q3-update.md
docs/pages/blog/2020-q1-update.md
5:    "proptypes": "cross-env BABEL_ENV=test babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
10:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
11:    "docs:api:build": "cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui/src ./packages/material-ui-lab/src",
37:    "test": "yarn lint && yarn typescript && yarn test:coverage",
38:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
39:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
40:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
41:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
42:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
43:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
44:    "test:umd": "node packages/material-ui/test/umd/run.js",
45:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:watch": "yarn test:unit --watch",
47:    "typescript": "lerna run typescript --parallel"
153:    "typescript": "^4.0.2",

~~~

#### 2. bash

~~~
cd /testbed; f=$(find packages -name "useAutocomplete.js" -not -path "*/node_modules/*" -not -path "*/build/*"); echo $f; for x in $f; do grep -n "handleInputMouseDown\|handleClick\|handleMouseDown\|handlePopupToggle\|setAnchorEl\|anchorEl\|firstFocus\|inputRef" $x; done; sed -n '/const handleFocus = /,$p' $(echo $f | cut -d' ' -f1)
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui/src/useAutocomplete/useAutocomplete.js
124:  const firstFocus = React.useRef(true);
125:  const inputRef = React.useRef(null);
127:  const [anchorEl, setAnchorEl] = React.useState(null);
235:      inputRef.current.focus();
237:      anchorEl.querySelector(`[data-tag-index="${tagToFocus}"]`).focus();
286:      inputRef.current.removeAttribute('aria-activedescendant');
288:      inputRef.current.setAttribute('aria-activedescendant', `${id}-option-${index}`);
401:          inputRef.current.value = inputValue;
404:          inputRef.current.value = option;
410:            inputRef.current.setSelectionRange(inputValue.length, option.length);
578:      inputRef.current.blur();
598:      const option = anchorEl.querySelector(`[data-tag-index="${nextFocus}"]`);
735:              inputRef.current.setSelectionRange(
736:                inputRef.current.value.length,
737:                inputRef.current.value.length,
796:      inputRef.current.focus();
801:    firstFocus.current = true;
876:  const handleMouseDown = (event) => {
883:  const handleClick = () => {
884:    inputRef.current.focus();
888:      firstFocus.current &&
889:      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0
891:      inputRef.current.select();
894:    firstFocus.current = false;
897:  const handleInputMouseDown = (event) => {
948:      onMouseDown: handleMouseDown,
949:      onClick: handleClick,
961:      onMouseDown: handleInputMouseDown,
970:      ref: inputRef,
1023:    anchorEl,
1024:    setAnchorEl,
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
cd /testbed; f=$(find packages -name "Autocomplete.js" -not -path "*/node_modules/*" -not -path "*/build/*"); echo $f; sed -n 1,20p $f | head -40; cat $(echo $f | cut -d' ' -f1) | sed -n '60,700p'
~~~

**Result 3**

~~~
exit code 0, 0.2s
packages/material-ui-lab/src/Autocomplete/Autocomplete.js packages/material-ui/src/Autocomplete/Autocomplete.js
import React from 'react';
import Autocomplete from '@material-ui/core/Autocomplete';

let warnedOnce = false;

/**
 * @ignore - do not document.
 */
export default React.forwardRef(function DeprecatedAutocomplete(props, ref) {
  if (!warnedOnce) {
    console.warn(
      [
        'Material-UI: The Autocomplete component was moved from the lab to the core.',
        '',
        "You should use `import { Autocomplete } from '@material-ui/core'`",
        "or `import Autocomplete from '@material-ui/core/Autocomplete'`",
      ].join('\n'),
    );

    warnedOnce = true;

~~~

#### 4. bash

~~~
cd /testbed; sed -n '60,660p' packages/material-ui/src/Autocomplete/Autocomplete.js
~~~

**Result 4**

~~~
exit code 0, 0.1s
      minWidth: 30,
    },
    '&[class*="MuiInput-root"]': {
      paddingBottom: 1,
      '& $input': {
        padding: 4,
      },
      '& $input:first-child': {
        padding: '6px 0',
      },
    },
    '&[class*="MuiInput-root"][class*="MuiInput-marginDense"]': {
      '& $input': {
        padding: '2px 4px 3px',
      },
      '& $input:first-child': {
        padding: '1px 0 4px',
      },
    },
    '&[class*="MuiOutlinedInput-root"]': {
      padding: 9,
      '$hasPopupIcon &, $hasClearIcon &': {
        paddingRight: 26 + 4 + 9,
      },
      '$hasPopupIcon$hasClearIcon &': {
        paddingRight: 52 + 4 + 9,
      },
      '& $input': {
        padding: '7.5px 4px',
      },
      '& $input:first-child': {
        paddingLeft: 6,
      },
      '& $endAdornment': {
        right: 9,
      },
    },
    '&[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]': {
      padding: 6,
      '& $input': {
        padding: '2.5px 4px',
      },
    },
    '&[class*="MuiFilledInput-root"]': {
      paddingTop: 19,
      paddingLeft: 8,
      '$hasPopupIcon &, $hasClearIcon &': {
        paddingRight: 26 + 4 + 9,
      },
      '$hasPopupIcon$hasClearIcon &': {
        paddingRight: 52 + 4 + 9,
      },
      '& $input': {
        padding: '7px 4px',
      },
      '& $endAdornment': {
        right: 9,
      },
    },
    '&[class*="MuiFilledInput-root"][class*="MuiFilledInput-marginDense"]': {
      paddingBottom: 1,
      '& $input': {
        padding: '2.5px 4px',
      },
    },
  },
  /* Styles applied to the input element. */
  input: {
    flexGrow: 1,
    textOverflow: 'ellipsis',
    opacity: 0,
  },
  /* Styles applied to the input element if tag focused. */
  inputFocused: {
    opacity: 1,
  },
  /* Styles applied to the endAdornment element. */
  endAdornment: {
    // We use a position absolute to support wrapping tags.
    position: 'absolute',
    right: 0,
    top: 'calc(50% - 14px)', // Center vertically
  },
  /* Styles applied to the clear indicator. */
  clearIndicator: {
    marginRight: -2,
    padding: 4,
    visibility: 'hidden',
  },
  /* Styles applied to the clear indicator if the input is dirty. */
  clearIndicatorDirty: {},
  /* Styles applied to the popup indicator. */
  popupIndicator: {
    padding: 2,
    marginRight: -2,
  },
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
    overflow: 'auto',
    margin: '4px 0',
  },
  /* Styles applied to the `listbox` component. */
  listbox: {
    listStyle: 'none',
    margin: 0,
    padding: '8px 0',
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
    overflow: 'hidden',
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
  /* eslint-disable @typescript-eslint/no-unused-vars */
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
    getOptionLabel = (option) => option.label ?? option,
    getOptionSelected,
    groupBy,
    handleHomeEndKeys = !props.freeSolo,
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
    Pop
...[1264 characters omitted]...
tOptionLabel(option)}
          size={size}
          {...getCustomizedTagProps({ index })}
          {...ChipProps}
        />
      ));
    }
  }

  if (limitTags > -1 && Array.isArray(startAdornment)) {
    const more = startAdornment.length - limitTags;
    if (!focused && more > 0) {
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
  const defaultRenderOption = (props2, option) => <li {...props2}>{getOptionLabel(option)}</li>;
  const renderOption = renderOptionProp || defaultRenderOption;

  const renderListOption = (option, index) => {
    const optionProps = getOptionProps({ option, index });

    return renderOption({ ...optionProps, className: classes.option }, option, {
      selected: optionProps['aria-selected'],
      inputValue,
    });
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
   * @default false
   */
  autoComplete: PropTypes.bool,
  /**
   * If `true`, the first option is automatically highlighted.
   * @default false
   */
  autoHighlight: PropTypes.bool,
  /**
   * If `true`, the selected option becomes the value of the input
   * when the Autocomplete loses focus unless the user chooses
   * a different option or changes the character string in the input.
   * @default false
   */
  autoSelect: PropTypes.bool,
  /**
   * Control if the input should be blurred when an option is selected:
   *
   * - `false` the input is not blurred.
   * - `true` the input is always blurred.
   * - `touch` the input is blurred after a touch event.
   * - `mouse` the input is blurred after a mouse event.
   * @default false
   */
  blurOnSelect: PropTypes.oneOfType([PropTypes.oneOf(['mouse', 'touch']), PropTypes.bool]),
  /**
   * Props applied to the [`Chip`](/api/chip/) element.
   */
  ChipProps: PropTypes.object,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * If `true`, the input's text will be cleared on blur if no value is selected.
   *
   * Set to `true` if you want to help the user enter a new value.
   * Set to `false` if you want to help the user resume his search.
   * @default !props.freeSolo
   */
  clearOnBlur: PropTypes.bool,
  /**
   * If `true`, clear all values when the user presses escape and the popup is closed.
   * @default false
   */
  clearOnEscape: PropTypes.bool,
  /**
   * Override the default text for the *clear* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default 'Clear'
   */
  clearText: PropTypes.string,
  /**
   * The icon to display in place of the default close icon.
   * @default <CloseIcon fontSize="small" />
   */
  closeIcon: PropTypes.node,
  /**
   * Override the default text for the *close popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default 'Close'
   */
  closeText: PropTypes.string,
  /**
   * If `true`, the popup will ignore the blur event if the input is filled.
   * You can inspect the popup markup with your browser tools.
   * Consider this option when you need to customize the component.
   * @default false
   */
  debug: PropTypes.bool,
  /**
   * The default input value. Use when the component is not controlled.
   * @default props.multiple ? [] : null
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the input can't be cleared.
   * @default false
   */
  disableClearable: PropTypes.bool,
  /**
   * If `true`, the popup won't close when a value is selected.
   * @default false
   */
  disableCloseOnSelect: PropTypes.bool,
  /**
   * If `true`, the input will be disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, will allow focus on disabled items.
   * @default false
   */
  disabledItemsFocusable: PropTypes.bool,
  /**
   * If `true`, the list box in the popup will not wrap focus.
   * @default false
   */
  disableListWrap: PropTypes.bool,
  /**
   * The `Popper` content will be inside the DOM hierarchy of the parent component.
   * @default false
   */
  disablePortal: PropTypes.bool,
  /**
   * A filter function that determines the options that are eligible.
   *
   * @param {T[]} options The options to render.
   * @param {object} state The state of the component.
   * @returns {T[]}
   */
  filterOptions: PropTypes.func,
  /**
   * If `true`, hide the selected options from the list box.
   * @default false
   */
  filterSelectedOptions: PropTypes.bool,
  /**
   * Force the visibility display of the popup icon.
   * @default 'auto'
   */
  forcePopupIcon: PropTypes.oneOfType([PropTypes.oneOf(['auto']), PropTypes.bool]),
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   * @default false
   */
  freeSolo: PropTypes.bool,
  /**
   * If `true`, the input will take up the full width of its container.
   * @default false
   */
  fullWidth: PropTypes.bool,
  /**
   * The label to display when the tags are truncated (`limitTags`).
   *
   * @param {number} more The number of truncated tags.
   * @returns {ReactNode}

~~~

#### 5. bash

~~~
cd /testbed; cd packages/material-ui/src; grep -n "describe(\|it(" Autocomplete/Autocomplete.test.js; grep -n "mouseDown\|parentElement\|\.click(" Autocomplete/Autocomplete.test.js; sed -n '/click input/,/^  });/p' Autocomplete/Autocomplete.test.js; sed -n 1,60p Autocomplete/Autocomplete.test.js; cat useAutocomplete/useAutocomplete.test.js | head -40
~~~

**Result 5**

~~~
exit code 0, 0.2s
26:describe('<Autocomplete />', () => {
43:  describe('combobox', () => {
44:    it('should clear the input when blur', () => {
63:    it('should apply the icon classes', () => {
72:  describe('prop: loading', () => {
73:    it('should show a loading message when open', () => {
87:  describe('prop: autoHighlight', () => {
88:    it('should set the focus on the first item', () => {
106:    it('should keep the highlight on the first item', () => {
123:    it('should set the focus on the first item when possible', () => {
144:    it('should set the highlight on selected item when dropdown is expanded', () => {
159:    it('should keep the current highlight if possible', () => {
179:    it('should work with filterSelectedOptions too', () => {
203:  describe('highlight synchronisation', () => {
204:    it('should not update the highlight when multiple open and value change', () => {
223:  describe('prop: limitTags', () => {
224:    it('show all items on focus', () => {
249:    it('show 0 item on close when set 0 to limitTags', () => {
275:  describe('prop: filterSelectedOptions', () => {
276:    it('when the last item is selected, highlights the new last item', () => {
299:  describe('prop: autoSelect', () => {
300:    it('should not clear on blur when value does not match any option', () => {
325:    it('should add new value when autoSelect & multiple on blur', () => {
351:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
374:  describe('prop: multiple', () => {
375:    it('should not crash', () => {
393:    it('should remove the last option', () => {
410:    it('navigates between different tags', () => {
437:    it('should not crash if a tag is missing', () => {
466:    it('has no textbox value', () => {
479:    it('should fail validation if a required field has no value', function test() {
503:    it('should fail validation if a required field has a value', function test() {
530:  it('should trigger a form expectedly', () => {
537:            handleSubmit();
574:  describe('prop: getOptionDisabled', () => {
575:    it('should disable the option but allow focus with disabledItemsFocusable', () => {
584:              handleSubmit();
617:  describe('WAI-ARIA conforming markup', () => {
697:    it('should add and remove aria-activedescendant', () => {
720:  describe('when popup closed', () => {
721:    it('opens when the textbox is focused when `openOnFocus`', () => {
735:    it('does not open on clear', () => {
757:      it(`opens on ${key} when focus is on the textbox and \`openOnFocus\` without moving focus`, () => {
778:    it('does not clear the textbox on Escape', () => {
796:  describe('prop: clearOnEscape', () => {
797:    it('should clear on escape', () => {
816:  describe('when popup open', () => {
817:    it('closes the popup if Escape is pressed ', () => {
832:    it('does not close the popup when option selected if Control is pressed', () => {
848:    it('does not close the popup when option selected if Meta is pressed', () => {
864:    it('moves focus to the first option on ArrowDown', () => {
880:    it('moves focus to the last option on ArrowUp', () => {
897:    it('should ignore keydown event until the IME is confirmed', () => {
916:  describe('prop: openOnFocus', () => {
917:    it('enables open on input focus', () => {
953:  describe('listbox wrapping behavior', () => {
954:    it('wraps around when navigating the list by default', () => {
974:    it('selects the first item if on the last item and pressing up by default', () => {
991:    describe('prop: includeInputInList', () => {
992:      it('considers the textbox the predessor of the first option when pressing Up', () => {
1010:      it('considers the textbox the successor of the last option when pressing Down', () => {
1029:    describe('prop: disableListWrap', () => {
1030:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
1051:      it('focuses the last item when pressing Up when no option is active', () => {
1072:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
1097:  describe('prop: disabled', () => {
1098:    it('should disable the input', () => {
1110:    it('should disable the popup button', () => {
1121:    it('should not render the clear button', () => {
1132:    it('should not apply the hasClearIcon class', () => {
1145:  describe('prop: disableClearable', () => {
1146:    it('should not render the clear button', () => {
1160:  describe('warnings', () => {
1161:    it('warn if getOptionLabel do not return a string', () => {
1188:    it('warn if getOptionSelected match multiple values for a given option', () => {
1219:    it('warn if value does not exist in options list', () => {
1240:    it('warn if groups options are not sorted', () => {
1271:  describe('prop: options', () => {
1272:    it('should keep focus on selected option and not reset to top option when options updated', () => {
1293:    it('should not select undefined', () => {
1313:    it('should work if options are the default data structure', () => {
1338:    it("should display a 'no options' message if no options are available", () => {
1352:  describe('enter', () => {
1353:    it('select a single value when enter is pressed', () => {
1373:    it('select multiple value when enter is pressed', () => {
1398:  describe('prop: autoComplete', () => {
1399:    it('add a completion string', () => {
1428:  describe('click input', () => {
1429:    it('when `openOnFocus` toggles if empty', () => {
1446:    it('selects all the first time', () => {
1460:    it('should focus the input when clicking on the open action', () => {
1481:    it('should mantain list box open clicking on input when it is not empty', () => {
1505:    it('should not toggle list box', () => {
1526:  describe('controlled', () => {
1527:    it('controls the input value', () => {
1554:    it('should fire the input change event before the change event', () => {
1575:  describe('prop: filterOptions', () => {
1576:    it('should ignore object keys by default', () => {
1607:    it('limits the amount of rendered options when `limit` is set in `createFilterOptions`', () => {
1620:    it('does not limit the amount of rendered options when `limit` is not set in `createFilterOptions`', () => {
1634:  describe('prop: freeSolo', () => {
1635:    it('pressing twice enter should not call onChange listener twice', () => {
1661:    it('should not delete exiting tag when try to add it twice', () => {
1687:    it('should not fire change event until the IME is confirmed', () => {
1712:  describe('prop: onChange', () => {
1713:    it('provides a reason and details on option creation', () => {
1735:    it('provides a reason and details on option selection', () => {
1757:    it('provides a reason and details on option removing', () => {
1779:    it('provides a reason and details on blur', () => {
1804:    it('provides a reason and details on clear', () => {
1826:  describe('prop: onInputChange', () => {
1827:    it('provides a reason on input change', () => {
1844:    it('provides a reason on select reset', () => {
1867:  describe('prop: blurOnSelect', () => {
1868:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
1893:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
1916:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
1940:  describe('prop: getOptionLabel', () => {
1941:    it('is considered for falsy values when filtering the list of options', () => {
1956:    it('is not considered for nullish values when filtering the list of options', () => {
1972:  describe('prop: fullWidth', () => {
1973:    it('should have the fullWidth class', () => {
1987:  describe('prop: onHighlightChange', () => {
1988:    it('should trigger event when default value is passed', () => {
2006:    it('should support keyboard event', () => {
2032:    it('should support mouse event', () => {
2051:    it('should pass to onHighlightChange the correct value after filtering', () => {
2074:  it('should filter options when new input value matches option', () => {
405:      fireEvent.click(getAllByTestId('CancelIcon')[1]);
498:      screen.getByRole('button', { name: 'Submit' }).click();
524:      screen.getByRole('button', { name: 'Submit' }).click();
750:      fireEvent.click(clear);
844:      fireEvent.click(options[0], { ctrlKey: true });
860:      fireEvent.click(options[0], { metaKey: true });
931:      fireEvent.mouseDown(textbox);
932:      fireEvent.click(textbox);
942:      fireEvent.mouseDown(textbox);
943:      fireEvent.click(textbox);
947:      fireEvent.mouseDown(textbox);
948:      fireEvent.click(textbox);
1304:      fireEvent.click(input);
1308:      fireEvent.click(firstOption);
1330:      fireEvent.click(input);
1440:      fireEvent.mouseDown(textbox);
1442:      fireEvent.mouseDown(textbox);
1455:      fireEvent.click(textbox);
1470:      fireEvent.click(textbox);
1476:      fireEvent.click(queryByTitle('Open'));
1494:      fireEvent.mouseDown(textbox); // Open listbox
1497:      fireEvent.click(options[0]);
1499:      fireEvent.mouseDown(textbox); // Open listbox
1501:      fireEvent.mouseDown(textbox); // Remain open listbox
1519:      fireEvent.mouseDown(textbox);
1521:      fireEvent.mouseDown(textbox);
1818:      fireEvent.click(button);
1882:      fireEvent.click(firstOption);
1885:      fireEvent.click(queryByTitle('Open'));
1889:      fireEvent.click(firstOption);
1906:      fireEvent.click(firstOption);
1909:      fireEvent.click(queryByTitle('Open'));
1912:      fireEvent.click(firstOption);
1930:      fireEvent.click(firstOption);
1933:      fireEvent.click(queryByTitle('Open'));
1935:      fireEvent.click(firstOption);
  describe('click input', () => {
    it('when `openOnFocus` toggles if empty', () => {
      const { getByRole } = render(
        <Autocomplete
          openOnFocus
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} />}
        />,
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
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      const textbox = getByRole('textbox');
      fireEvent.click(textbox);
      expect(textbox.selectionStart).to.equal(0);
      expect(textbox.selectionEnd).to.equal(3);
    });

    it('should focus the input when clicking on the open action', () => {
      const { getByRole, queryByTitle } = render(
        <Autocomplete
          value="one"
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );

      const textbox = getByRole('textbox');
      fireEvent.click(textbox);
      expect(textbox).toHaveFocus();

      act(() => {
        textbox.blur();
      });
      fireEvent.click(queryByTitle('Open'));

      expect(textbox).toHaveFocus();
    });

    it('should mantain list box open clicking on input when it is not empty', () => {
      const handleHighlightChange = spy();
      const { getByRole, getAllByRole } = render(
        <Autocomplete
          onHighlightChange={handleHighlightChange}
          options={['one']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      const combobox = getByRole('combobox');
      const textbox = getByRole('textbox');

      expect(combobox).to.have.attribute('aria-expanded', 'false');
      fireEvent.mouseDown(textbox); // Open listbox
      expect(combobox).to.have.attribute('aria-expanded', 'true');
      const options = getAllByRole('option');
      fireEvent.click(options[0]);
      expect(combobox).to.have.attribute('aria-expanded', 'false');
      fireEvent.mouseDown(textbox); // Open listbox
      expect(combobox).to.have.attribute('aria-expanded', 'true');
      fireEvent.mouseDown(textbox); // Remain open listbox
      expect(combobox).to.have.attribute('aria-expanded', 'true');
    });

    it('should not toggle list box', () => {
      const handleHighlightChange = spy();
      const { getByRole } = render(
        <Autocomplete
          value="one"
          onHighlightChange={handleHighlightChange}
          options={['one']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      const combobox = getByRole('combobox');
      const textbox = getByRole('textbox');

      expect(combobox).to.have.attribute('aria-expanded', 'false');
      fireEvent.mouseDown(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'true');
      fireEvent.mouseDown(textbox);
      expect(combobox).to.have.attribute('aria-expanded', 'true');
    });
  });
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
        input.focus();
        fireEvent.change(document.activeElement, { target: { value: 'a' } });
      });

      expect(input.value).to.equal('a');

      act(() => {
        document.activeElement.blur();
      });
      expect(input.value).to.equal('');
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

~~~

#### 6. bash

~~~
cd /testbed; sed -n 225,420p packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts; grep -n "InputProps\|params" -A3 packages/material-ui/src/Autocomplete/Autocomplete.d.ts; cat packages/material-ui/src/InputBase/InputBase.js | sed -n '200,520p'; cat docs/src/pages/components/autocomplete/{CustomInputAutocomplete,GitHubLabel,CustomizedHook,UseAutocomplete}.tsx; grep -rn "InputProps.ref\|params.InputProps" docs/src packages --include=*.tsx --include=*.md --include=*.js| grep -v node_modules | grep -v build/
~~~

**Result 6**

~~~
exit code 0, 0.4s
   */
  openOnFocus?: boolean;
  /**
   * Array of options.
   */
  options: T[];
  /**
   * If `true`, the input's text will be selected on focus.
   * It helps the user clear the selected value.
   * @default !props.freeSolo
   */
  selectOnFocus?: boolean;
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   * @default false
   */
  multiple?: Multiple;
  /**
   * The value of the autocomplete.
   *
   * The value must have reference equality with the option in order to be selected.
   * You can customize the equality behavior with the `getOptionSelected` prop.
   */
  value?: Value<T, Multiple, DisableClearable, FreeSolo>;
  /**
   * The default input value. Use when the component is not controlled.
   * @default props.multiple ? [] : null
   */
  defaultValue?: Value<T, Multiple, DisableClearable, FreeSolo>;
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {T|T[]} value The new value of the component.
   * @param {string} reason One of "create-option", "select-option", "remove-option", "blur" or "clear".
   */
  onChange?: (
    event: React.SyntheticEvent,
    value: Value<T, Multiple, DisableClearable, FreeSolo>,
    reason: AutocompleteChangeReason,
    details?: AutocompleteChangeDetails<T>
  ) => void;
}

export type AutocompleteHighlightChangeReason = 'keyboard' | 'mouse' | 'auto';

export type AutocompleteChangeReason =
  | 'create-option'
  | 'select-option'
  | 'remove-option'
  | 'clear'
  | 'blur';
export interface AutocompleteChangeDetails<T = string> {
  option: T;
}
export type AutocompleteCloseReason =
  | 'toggleInput'
  | 'escape'
  | 'select-option'
  | 'remove-option'
  | 'blur';
export type AutocompleteInputChangeReason = 'input' | 'reset' | 'clear';

export default function useAutocomplete<
  T,
  Multiple extends boolean | undefined = undefined,
  DisableClearable extends boolean | undefined = undefined,
  FreeSolo extends boolean | undefined = undefined
>(
  props: UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>
): {
  getRootProps: () => React.HTMLAttributes<HTMLDivElement>;
  getInputProps: () => React.HTMLAttributes<HTMLInputElement>;
  // We pass `getInputLabelProps()` to `@material-ui/core/InputLabel` which does not implement HTMLLabelElement#color.
  getInputLabelProps: () => Omit<React.HTMLAttributes<HTMLLabelElement>, 'color'>;
  getClearProps: () => React.HTMLAttributes<HTMLDivElement>;
  getPopupIndicatorProps: () => React.HTMLAttributes<HTMLDivElement>;
  getTagProps: ({ index }: { index: number }) => React.HTMLAttributes<HTMLDivElement>;
  getListboxProps: () => React.HTMLAttributes<HTMLUListElement>;
  getOptionProps: ({
    option,
    index,
  }: {
    option: T;
    index: number;
  }) => React.HTMLAttributes<HTMLLIElement>;
  id: string;
  inputValue: string;
  value: Value<T, Multiple, DisableClearable, FreeSolo>;
  dirty: boolean;
  popupOpen: boolean;
  focused: boolean;
  anchorEl: null | HTMLElement;
  setAnchorEl: () => void;
  focusedTag: number;
  groupedOptions: T[];
};
41:  InputProps: {
42-    ref: React.Ref<any>;
43-    className: string;
44-    startAdornment: React.ReactNode;
--
47:  inputProps: ReturnType<ReturnType<typeof useAutocomplete>['getInputProps']>;
48-}
49-
50-export interface AutocompleteProps<
--
224:  renderGroup?: (params: AutocompleteRenderGroupParams) => React.ReactNode;
225-  /**
226-   * Render the input.
227-   *
228:   * @param {object} params
229-   * @returns {ReactNode}
230-   */
231:  renderInput: (params: AutocompleteRenderInputParams) => React.ReactNode;
232-  /**
233-   * Render the option, use `getOptionLabel` by default.
234-   *
    value: valueProp,
    ...other
  } = props;

  const value = inputPropsProp.value != null ? inputPropsProp.value : valueProp;
  const { current: isControlled } = React.useRef(value != null);

  const inputRef = React.useRef();
  const handleInputRefWarning = React.useCallback((instance) => {
    if (process.env.NODE_ENV !== 'production') {
      if (instance && instance.nodeName !== 'INPUT' && !instance.focus) {
        console.error(
          [
            'Material-UI: You have provided a `inputComponent` to the input component',
            'that does not correctly handle the `ref` prop.',
            'Make sure the `ref` prop is called with a HTMLInputElement.',
          ].join('\n'),
        );
      }
    }
  }, []);
  const handleInputPropsRefProp = useForkRef(inputPropsProp.ref, handleInputRefWarning);
  const handleInputRefProp = useForkRef(inputRefProp, handleInputPropsRefProp);
  const handleInputRef = useForkRef(inputRef, handleInputRefProp);

  const [focused, setFocused] = React.useState(false);
  const muiFormControl = useFormControl();

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (muiFormControl) {
        return muiFormControl.registerEffect();
      }

      return undefined;
    }, [muiFormControl]);
  }

  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['color', 'disabled', 'error', 'hiddenLabel', 'margin', 'required', 'filled'],
  });

  fcs.focused = muiFormControl ? muiFormControl.focused : focused;

  // The blur won't fire when the disabled state is set on a focused input.
  // We need to book keep the focused state manually.
  React.useEffect(() => {
    if (!muiFormControl && disabled && focused) {
      setFocused(false);
      if (onBlur) {
        onBlur();
      }
    }
  }, [muiFormControl, disabled, focused, onBlur]);

  const onFilled = muiFormControl && muiFormControl.onFilled;
  const onEmpty = muiFormControl && muiFormControl.onEmpty;

  const checkDirty = React.useCallback(
    (obj) => {
      if (isFilled(obj)) {
        if (onFilled) {
          onFilled();
        }
      } else if (onEmpty) {
        onEmpty();
      }
    },
    [onFilled, onEmpty],
  );

  useEnhance
...[24398 characters omitted]...
    'Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb',
    year: 1964,
  },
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
  {
    title: 'Star Wars: Episode VI - Return of the Jedi',
    year: 1983,
  },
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
  {
    title: 'Eternal Sunshine of the Spotless Mind',
    year: 2004,
  },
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
/* eslint-disable @typescript-eslint/no-use-before-define */
import * as React from 'react';
import useAutocomplete from '@material-ui/core/useAutocomplete';
import { makeStyles, Theme, createStyles } from '@material-ui/core/styles';

const useStyles = makeStyles((theme: Theme) =>
  createStyles({
    label: {
      display: 'block',
    },
    input: {
      width: 200,
      backgroundColor: theme.palette.background.paper,
      color: theme.palette.getContrastText(theme.palette.background.paper),
    },
    listbox: {
      width: 200,
      margin: 0,
      padding: 0,
      zIndex: 1,
      position: 'absolute',
      listStyle: 'none',
      backgroundColor: theme.palette.background.paper,
      overflow: 'auto',
      maxHeight: 200,
      border: '1px solid rgba(0,0,0,.25)',
      '& li[data-focus="true"]': {
        backgroundColor: '#4a8df6',
        color: 'white',
        cursor: 'pointer',
      },
      '& li:active': {
        backgroundColor: '#2977f5',
        color: 'white',
      },
    },
  }),
);

export default function UseAutocomplete() {
  const classes = useStyles();
  const {
    getRootProps,
    getInputLabelProps,
    getInputProps,
    getListboxProps,
    getOptionProps,
    groupedOptions,
  } = useAutocomplete({
    id: 'use-autocomplete-demo',
    options: top100Films,
    getOptionLabel: (option) => option.title,
  });

  return (
    <div>
      <div {...getRootProps()}>
        {/* eslint-disable-next-line jsx-a11y/label-has-associated-control -- props getter set htmlFor */}
        <label className={classes.label} {...getInputLabelProps()}>
          useAutocomplete
        </label>
        <input className={classes.input} {...getInputProps()} />
      </div>
      {groupedOptions.length > 0 ? (
        <ul className={classes.listbox} {...getListboxProps()}>
          {groupedOptions.map((option, index) => (
            <li {...getOptionProps({ option, index })}>{option.title}</li>
          ))}
        </ul>
      ) : null}
    </div>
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
  {
    title: 'The Lord of the Rings: The Return of the King',
    year: 2003,
  },
  { title: 'The Good, the Bad and the Ugly', year: 1966 },
  { title: 'Fight Club', year: 1999 },
  {
    title: 'The Lord of the Rings: The Fellowship of the Ring',
    year: 2001,
  },
  {
    title: 'Star Wars: Episode V - The Empire Strikes Back',
    year: 1980,
  },
  { title: 'Forrest Gump', year: 1994 },
  { title: 'Inception', year: 2010 },
  {
    title: 'The Lord of the Rings: The Two Towers',
    year: 2002,
  },
  { title: "One Flew Over the Cuckoo's Nest", year: 1975 },
  { title: 'Goodfellas', year: 1990 },
  { title: 'The Matrix', year: 1999 },
  { title: 'Seven Samurai', year: 1954 },
  {
    title: 'Star Wars: Episode IV - A New Hope',
    year: 1977,
  },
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
  {
    title:
      'Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb',
    year: 1964,
  },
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
  {
    title: 'Star Wars: Episode VI - Return of the Jedi',
    year: 1983,
  },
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
  {
    title: 'Eternal Sunshine of the Spotless Mind',
    year: 2004,
  },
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
docs/src/pages/components/autocomplete/GitHubLabel.js:245:                  ref={params.InputProps.ref}
docs/src/pages/components/autocomplete/Asynchronous.js:70:            ...params.InputProps,
docs/src/pages/components/autocomplete/Asynchronous.js:76:                {params.InputProps.endAdornment}
docs/src/pages/components/autocomplete/Asynchronous.tsx:77:            ...params.InputProps,
docs/src/pages/components/autocomplete/Asynchronous.tsx:83:                {params.InputProps.endAdornment}
docs/src/pages/components/autocomplete/GitHubLabel.tsx:260:                  ref={params.InputProps.ref}
docs/src/pages/components/autocomplete/CustomInputAutocomplete.tsx:25:        <div ref={params.InputProps.ref}>
docs/src/pages/components/autocomplete/FreeSolo.tsx:34:              ...params.InputProps,
docs/src/pages/components/autocomplete/CustomInputAutocomplete.js:23:        <div ref={params.InputProps.ref}>
docs/src/pages/components/autocomplete/FreeSolo.js:34:              ...params.InputProps,

~~~

#### 7. bash

~~~
cd /testbed; git log --oneline -15 -- packages/material-ui/src/Autocomplete packages/material-ui/src/useAutocomplete packages/material-ui-lab/src/useAutocomplete packages/material-ui-lab/src/Autocomplete
~~~

**Result 7**

~~~
exit code 0, 0.2s
9ffdaeda5 [Autocomplete] Ignore keydown event until IME is confirmed (#23050)
689d8b528 [Autocomplete] Fix autoHighlight synchronization (#23025)
661adf79d [CHANGELOG] Prepare v5.0.0-alpha.12 (#22977)
a652d4f56 [Autocomplete] Fix filtering when value is already selected (#22935)
9691ba77f [Autocomplete] Fix virtualization example in IE 11 (#22940)
0c7a7ba2b [test] Autocomplete drop "defaultProps" pattern (#22896)
4d50a9ed6 [Autocomplete] Move from lab to core (#22715)
6b81af414 [Autocomplete] Restrict component props in `renderInput` (#22789)
ad2fd9208 [useAutocomplete] Fix getXProps functions type (#22749)
4f21dfc2d [core] Replace ChangeEvent<{}> with SyntheticEvent (#22716)
4767e783d [Autocomplete] Fix accessibility issue with empty option set (#22712)
c5fe5f3df [Autocomplete] Don't close popup when Ctrl/Meta is pressed (#22696)
a3797dc80 [Autocomplete] Add "remove-option" to AutocompleteCloseReason type (#22672)
5a28de78c [icons] Expose a data-test-id attribute on all svg icons (#22634)
0f602ffef [Autocomplete] Get root elements of options via renderOption (#22591)

~~~

**Solver note**

~~~
The click handler sits only on the input, so the padding and end-adornment wrapper swallow clicks when the clear button is hidden. I'm writing the failing tests first.


~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.test.js",
 "old": "      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n    });\n  });\n",
 "new": "      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n      fireEvent.mouseDown(textbox);\n      expect(combobox).to.have.attribute('aria-expanded', 'true');\n    });\n\n    describe('area around the input', () => {\n      function press(element) {\n        fireEvent.mouseDown(element);\n        fireEvent.mouseUp(element);\n        fireEvent.click(element);\n      }\n      const getInputRoot = () => screen.getByRole('textbox').parentElement;\n      const getEndAdornment = () => getInputRoot().querySelector(`.${classes.endAdornment}`);\n      const expectExpanded = (expanded) =>\n        expect(screen.getByRole('combobox')).to.have.attribute('aria-expanded', String(expanded));\n\n      ['standard', 'outlined', 'filled'].forEach((variant) => {\n        [\n          ['input root', getInputRoot],\n          ['end adornment', getEndAdornment],\n        ].forEach(([name, getElement]) => {\n          it(`toggles the popup when clicking on the ${name} (${variant})`, () => {\n            render(\n              <Autocomplete\n                options={['one', 'two']}\n                renderInput={(params) => (\n                  <TextField {...params} label=\"Combo box\" variant={variant} />\n                )}\n              />,\n            );\n            expectExpanded(false);\n            press(getElement());\n            expectExpanded(true);\n            expect(screen.getByRole('textbox')).toHaveFocus();\n            press(getElement());\n            expectExpanded(false);\n          });\n        });\n      });\n\n      it('calls onOpen once with `openOnFocus`', () => {\n        const handleOpen = spy();\n        render(\n          <Autocomplete\n            openOnFocus\n            onOpen={handleOpen}\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        press(getInputRoot());\n        expectExpanded(true);\n        expect(handleOpen.callCount).to.equal(1);\n      });\n\n      it('keeps the popup open when the input is not empty', () => {\n        render(\n          <Autocomplete\n            value=\"one\"\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        press(getInputRoot());\n        expectExpanded(true);\n        press(getEndAdornment());\n        expectExpanded(true);\n      });\n\n      it('does not open the popup when disabled', () => {\n        render(\n          <Autocomplete\n            disabled\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        press(getInputRoot());\n        expectExpanded(false);\n        press(getEndAdornment());\n        expectExpanded(false);\n      });\n\n      it('toggles only once when clicking on the input or the popup indicator', () => {\n        render(\n          <Autocomplete\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        press(screen.getByRole('textbox'));\n        expectExpanded(true);\n        press(screen.getByTitle('Close'));\n        expectExpanded(false);\n        press(screen.getByTitle('Open'));\n        expectExpanded(true);\n      });\n\n      it('does not open the popup when clicking on the clear button or a tag', () => {\n        render(\n          <Autocomplete\n            multiple\n            defaultValue={['one', 'two']}\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        press(screen.getByText('one'));\n        expectExpanded(false);\n        press(screen.getAllByTestId('CancelIcon')[0]);\n        expectExpanded(false);\n        expect(screen.queryByText('one')).to.equal(null);\n        press(screen.getByTitle('Clear'));\n        expectExpanded(false);\n        expect(screen.queryByText('two')).to.equal(null);\n      });\n    });\n  });\n"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Autocomplete/Autocomplete.test.js 2>&1 | tail -150 | cut -c1-200 | grep -v \"^ *at \"; sed -n 25,50p packages/material-ui/src/Autocomplete/Autocomplete.d.ts; grep -n \"getInputProps\\|getRootProps\" packages/material-ui/src/Autocomplete/Autocomplete.js; grep -rn \"AutocompleteRenderInputParams\" packages docs/src --include=*.ts --include=*.tsx | grep -v node_modules | grep -v /build/",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 124 (went idle without ending and was stopped), 120.9s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․!!!!!!․!․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  103 passing (5s)
  2 pending
  7 failing

  1) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the input root (standard):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  2) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the end adornment (standard):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  3) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the input root (outlined):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  4) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the end adornment (outlined):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  5) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the input root (filled):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  6) <Autocomplete />
       click input
         area around the input
           toggles the popup when clicking on the end adornment (filled):

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true


  7) <Autocomplete />
       click input
         area around the input
           keeps the popup open when the input is not empty:

      AssertionError: expected div.MuiAutocomplete-root.Mui-focused.MuiAutocomplete-hasClearIcon.MuiAutocomplete-hasPopupIcon[role="combobox"][aria-expanded="false"] to have an attribute 'aria-expande
      + expected - actual

      -false
      +true




}

export type AutocompleteGetTagProps = ({ index }: { index: number }) => {};

export interface AutocompleteRenderGroupParams {
  key: string;
  group: string;
  children?: React.ReactNode;
}

export interface AutocompleteRenderInputParams {
  id: string;
  disabled: boolean;
  fullWidth: boolean;
  size: 'small' | undefined;
  InputLabelProps: ReturnType<ReturnType<typeof useAutocomplete>['getInputLabelProps']>;
  InputProps: {
    ref: React.Ref<any>;
    className: string;
    startAdornment: React.ReactNode;
    endAdornment: React.ReactNode;
  };
  inputProps: ReturnType<ReturnType<typeof useAutocomplete>['getInputProps']>;
}

export interface AutocompleteProps<
314:    getRootProps,
315:    getInputProps,
410:        {...getRootProps(other)}
458:            ...getInputProps(),
packages/material-ui/src/Autocomplete/Autocomplete.d.ts:35:export interface AutocompleteRenderInputParams {
packages/material-ui/src/Autocomplete/Autocomplete.d.ts:231:  renderInput: (params: AutocompleteRenderInputParams) => React.ReactNode;

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The seven failures are the reported bug, and the guard cases already pass. Now the fix.
~~~

#### 10. bash

~~~
cd /testbed; sed -n 308,345p packages/material-ui/src/Autocomplete/Autocomplete.js; sed -n 385,425p packages/material-ui/src/Autocomplete/Autocomplete.js
~~~

**Result 10**

~~~
exit code 0, 0.1s
  } = props;
  /* eslint-enable @typescript-eslint/no-unused-vars */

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
    const optionProps = getOptionProps({ option, index });

    return renderOption({ ...optionProps, className: classes.option }, option, {
      selected: optionProps['aria-selected'],
      inputValue,
    });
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

~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.js",
 "old": "  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;\n\n  return (",
 "new": "  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;\n\n  const endAdornmentRef = React.useRef(null);\n  const inputProps = getInputProps();\n\n  // The empty space around the input behaves like the input.\n  // The tags, the buttons and the input itself have their own handlers.\n  const handleInputRootMouseDown = (event) => {\n    if (\n      !disabled &&\n      (event.target === event.currentTarget || event.target === endAdornmentRef.current)\n    ) {\n      inputProps.onMouseDown(event);\n    }\n  };\n\n  return ("
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.js",
 "old": "            className: classes.inputRoot,\n            startAdornment,\n            endAdornment: (\n              <div className={classes.endAdornment}>",
 "new": "            className: classes.inputRoot,\n            onMouseDown: handleInputRootMouseDown,\n            startAdornment,\n            endAdornment: (\n              <div ref={endAdornmentRef} className={classes.endAdornment}>"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.js",
 "old": "            ...getInputProps(),",
 "new": "            ...inputProps,"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.d.ts",
 "old": "    className: string;\n    startAdornment: React.ReactNode;",
 "new": "    className: string;\n    onMouseDown: React.MouseEventHandler<HTMLElement>;\n    startAdornment: React.ReactNode;"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.d.ts (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Autocomplete/Autocomplete.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -40 | cut -c1-200\nnpx eslint --ext .js,.ts packages/material-ui/src/Autocomplete; npx prettier --check packages/material-ui/src/Autocomplete/*\ngit status --short; grep '\"typescript\"' packages/material-ui/package.json",
 "timeout_s": 300
}
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed/packages/material-ui; time npx tsc -p tsconfig.json --noEmit 2>&1 | tail -20; cd ../../docs; ls tsconfig.json && time npx tsc -p tsconfig.json --noEmit 2>&1 | grep -i \"autocomplete\" | head",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 18.7s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․

  117 passing (5s)
  2 pending

(node:431) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/eslint-config-airbnb-typescript/package.json' of 'dist/eslint-config-airbnb-typescript.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui/src/Autocomplete/Autocomplete.d.ts
 M packages/material-ui/src/Autocomplete/Autocomplete.js
 M packages/material-ui/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json && tsc -p tsconfig.build.json"

~~~

**Result 16**

~~~
exit code 0, 44.9s
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"../../react"' has no exported member 'act'.

real	0m18.687s
user	0m25.259s
sys	0m0.865s
tsconfig.json

real	0m26.101s
user	0m33.102s
sys	0m1.110s

~~~

**Assistant**

~~~
Clicking anywhere in the empty space of an Autocomplete field now opens or closes the list, just like clicking the text input.

**Cause:** only the `<input>` itself opened the list. Two areas next to it just moved focus to the input:
- the padding reserved on the right for the icons
- the wrapper around the icons, which also receives clicks where the clear button is hidden

**Fix:** in `Autocomplete.js`, the field container now passes mouse presses on those two empty areas to the input's own handler. An empty field therefore toggles the list, and a filled one keeps it open. Tags, the clear button and the arrow button behave as before, and a disabled Autocomplete still doesn't open.

`renderInput`'s `params.InputProps` now also contains `onMouseDown`, and I updated `Autocomplete.d.ts` to match. Inputs that spread `params.InputProps`, as `TextField` does, get the fix automatically. Custom inputs that only use `params.InputProps.ref` need to pass `onMouseDown` along too.

**Not covered:** custom content you add inside the field, such as a search icon or loading spinner, still only focuses the input when clicked.

**Checks:** I added tests for:
- both areas in the standard, outlined and filled variants
- `openOnFocus`, filled and disabled fields
- clicks on the input, arrow button, clear button and tags

The seven tests that reproduced the bug failed before the fix, and all Autocomplete and `useAutocomplete` tests now pass. ESLint and Prettier are clean. Type-checking the package shows errors only in the installed `@types/react-dom` files, none in the code I changed. I haven't tried it in a real browser.
~~~

Session completed.
