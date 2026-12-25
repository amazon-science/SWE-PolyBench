# mui__material-ui-27312

Local evaluation result: resolved.

Submitted patch SHA-256: `5449dc7be2d6d6fa4ff80816d5666519e2b586e392f5172741d131374c6e3a23`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "useAutocomplete\b" packages --include=*.js --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build; grep -n "disabled\|popupOpen\|focused\|readOnly" $(git ls-files | grep -i "useAutocomplete.js$") $(git ls-files | grep "/Autocomplete.js$")
~~~

#### 2. bash

~~~
cd /testbed; for f in $(git ls-files | grep "Autocomplete.test.js$"); do echo "== $f"; grep -n "describe(\|disabled" $f; done; grep -n '"test\|"typescript' package.json; git log --oneline -8 -- $(git ls-files | grep "Autocomplete.test.js$")
~~~

**Result 1**

~~~
exit code 0, 1.3s
bd6e492ee5 [system] Adds missing type for `shouldForwardProp` (#27310)
aff6e2cd1c [Pagination] Fix :hover effect on previous/next button (#27304)
3c95b618a5 [pickers] Minify error when LocalizationProvider is missing (#27295)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-codemod/src/v5.0.0/use-autocomplete.js
packages/material-ui-codemod/src/v5.0.0/use-autocomplete.test/expected.js
packages/material-ui-codemod/src/v5.0.0/use-autocomplete.test/actual.js
packages/material-ui-lab/src/index.d.ts
packages/material-ui-lab/src/index.js
packages/material-ui-lab/src/useAutocomplete/index.d.ts
packages/material-ui-lab/src/useAutocomplete/index.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/Autocomplete/Autocomplete.js
packages/material-ui/src/Autocomplete/Autocomplete.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/useAutocomplete/useAutocomplete.test.js
packages/material-ui/src/useAutocomplete/index.d.ts
packages/material-ui/src/useAutocomplete/useAutocomplete.spec.ts
packages/material-ui/src/useAutocomplete/index.js
packages/material-ui/src/useAutocomplete/useAutocomplete.js
packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts
packages/material-ui/src/MenuList/MenuList.js
packages/material-ui/src/Tabs/Tabs.js
packages/material-ui/src/useAutocomplete/useAutocomplete.js:76:    disabledItemsFocusable = false,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:129:  const [focusedTag, setFocusedTag] = React.useState(-1);
packages/material-ui/src/useAutocomplete/useAutocomplete.js:145:  const [focused, setFocused] = React.useState(false);
packages/material-ui/src/useAutocomplete/useAutocomplete.js:185:  const popupOpen = open;
packages/material-ui/src/useAutocomplete/useAutocomplete.js:187:  const filteredOptions = popupOpen
packages/material-ui/src/useAutocomplete/useAutocomplete.js:241:  // Ensure the focusedTag is never inconsistent
packages/material-ui/src/useAutocomplete/useAutocomplete.js:243:    if (multiple && focusedTag > value.length - 1) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:247:  }, [value, multiple, focusedTag, focusTag]);
packages/material-ui/src/useAutocomplete/useAutocomplete.js:268:      const nextFocusDisabled = disabledItemsFocusable
packages/material-ui/src/useAutocomplete/useAutocomplete.js:270:        : !option || option.disabled || option.getAttribute('aria-disabled') === 'true';
packages/material-ui/src/useAutocomplete/useAutocomplete.js:299:    const prev = listboxRef.current.querySelector('[role="option"].Mui-focused');
packages/material-ui/src/useAutocomplete/useAutocomplete.js:301:      prev.classList.remove('Mui-focused');
packages/material-ui/src/useAutocomplete/useAutocomplete.js:323:    option.classList.add('Mui-focused');
packages/material-ui/src/useAutocomplete/useAutocomplete.js:351:      if (!popupOpen) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:422:    if (!popupOpen) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:481:    popupOpen,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:625:        option.disabled ||
packages/material-ui/src/useAutocomplete/useAutocomplete.js:626:        option.getAttribute('aria-disabled') === 'true'
packages/material-ui/src/useAutocomplete/useAutocomplete.js:642:    let nextTag = focusedTag;
packages/material-ui/src/useAutocomplete/useAutocomplete.js:644:    if (focusedTag === -1) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:686:    if (focusedTag !== -1 && ['ArrowLeft', 'ArrowRight'].indexOf(event.key) === -1) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:695:          if (popupOpen && handleHomeEndKeys) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:702:          if (popupOpen && handleHomeEndKeys) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:749:          if (highlightedIndexRef.current !== -1 && popupOpen) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:751:            const disabled = getOptionDisabled ? getOptionDisabled(option) : false;
packages/material-ui/src/useAutocomplete/useAutocomplete.js:756:            if (disabled) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:778:          if (popupOpen) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:794:            const index = focusedTag === -1 ? value.length - 1 : focusedTag;
packages/material-ui/src/useAutocomplete/useAutocomplete.js:829:    if (autoSelect && highlightedIndexRef.current !== -1 && popupOpen) {
packages/material-ui/src/useAutocomplete/useAutocomplete.js:985:      'aria-activedescendant': popupOpen ? '' : null,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:1023:      const disabled = getOptionDisabled ? getOptionDisabled(option) : false;
packages/material-ui/src/useAutocomplete/useAutocomplete.js:1034:        'aria-disabled': disabled,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:1042:    popupOpen,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:1043:    focused: focused || focusedTag !== -1,
packages/material-ui/src/useAutocomplete/useAutocomplete.js:1046:    focusedTag,
packages/material-ui/src/Autocomplete/Autocomplete.js:24:    focused,
packages/material-ui/src/Autocomplete/Autocomplete.js:29:    popupOpen,
packages/material-ui/src/Autocomplete/Autocomplete.js:36:      focused && 'focused',
packages/material-ui/src/Autocomplete/Autocomplete.js:46:    popupIndicator: ['popupIndicator', popupOpen && 'popupIndicatorOpen'],
packages/material-ui/src/Autocomplete/Autocomplete.js:81:  [`&.${autocompleteClasses.focused} .${autocompleteClasses.clearIndicator}`]: {
packages/material-ui/src/Autocomplete/Autocomplete.js:177:    /* Styles applied to the input element if tag focused. */
packages/material-ui/src/Autocomplete/Autocomplete.js:212:    ...(styleProps.popupOpen && styles.popupIndicatorOpen),
packages/material-ui/src/Autocomplete/Autocomplete.js:219:  ...(styleProps.popupOpen && {
packages/material-ui/src/Autocomplete/Autocomplete.js:304:    [`&.${autocompleteClasses.focused}`]: {
packages/material-ui/src/Autocomplete/Autocomplete.js:311:    '&[aria-disabled="true"]': {
packages/material-ui/src/Autocomplete/Autocomplete.js:312:      opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/Autocomplete/Autocomplete.js:320:      [`&.${autocompleteClasses.focused}`]: {
packages/material-ui/src/Autocomplete/Autocomplete.js:383:    disabled = false,
packages/material-ui/src/Autocomplete/Autocomplete.js:384:    disabledItemsFocusable = false,
packages/material-ui/src/Autocomplete/Autocomplete.js:443:    popupOpen,
packages/material-ui/src/Autocomplete/Autocomplete.js:444:    focused,
packages/material-ui/src/Autocomplete/Autocomplete.js:445:    focusedTag,
packages/material-ui/src/Autocomplete/Autocomplete.js:452:  const hasClearIcon = !disableClearable && !disabled && dirty;
packages/material-ui/src/Autocomplete/Autocomplete.js:458:    focused,
packages/material-ui/src/Autocomplete/Autocomplete.js:462:    inputFocused: focusedTag === -1,
packages/material-ui/src/Autocomplete/Autocomplete.js:463:    popupOpen,
packages/material-ui/src/Autocomplete/Autocomplete.js:474:      disabled,
packages/material-ui/src/Autocomplete/Autocomplete.js:494:    if (!focused && more > 0) {
packages/material-ui/src/Autocomplete/Autocomplete.js:542:          disabled,
packages/material-ui/src/Autocomplete/Autocomplete.js:571:                    disabled={disabled}
packages/material-ui/src/Autocomplete/Autocomplete.js:572:                    aria-label={popupOpen ? closeText : openText}
packages/material-ui/src/Autocomplete/Autocomplete.js:573:                    title={popupOpen ? closeText : openText}
packages/material-ui/src/Autocomplete/Autocomplete.js:585:            disabled,
packages/material-ui/src/Autocomplete/Autocomplete.js:590:      {popupOpen && anchorEl ? (
packages/material-ui/src/Autocomplete/Autocomplete.js:750:   * If `true`, the component is disabled.
packages/material-ui/src/Autocomplete/Autocomplete.js:753:  disabled: PropTypes.bool,
packages/material-ui/src/Autocomplete/Autocomplete.js:755:   * If `true`, will allow focus on disabled items.
packages/material-ui/src/Autocomplete/Autocomplete.js:758:  disabledItemsFocusable: PropTypes.bool,
packages/material-ui/src/Autocomplete/Autocomplete.js:806:   * Used to determine the disabled state for a given option.
packages/material-ui/src/Autocomplete/Autocomplete.js:860:   * The maximum number of tags that will be visible when not focused.

~~~

**Result 2**

~~~
exit code 0, 0.3s
== packages/material-ui/src/Autocomplete/Autocomplete.test.js
29:describe('<Autocomplete />', () => {
71:  describe('combobox', () => {
104:  describe('prop: loading', () => {
119:  describe('prop: autoHighlight', () => {
235:  describe('highlight synchronisation', () => {
255:  describe('prop: limitTags', () => {
307:  describe('prop: filterSelectedOptions', () => {
331:  describe('prop: autoSelect', () => {
406:  describe('prop: multiple', () => {
611:  describe('prop: getOptionDisabled', () => {
612:    it('should prevent the disabled option to trigger actions but allow focus with disabledItemsFocusable', () => {
624:            disabledItemsFocusable
657:  describe('WAI-ARIA conforming markup', () => {
750:  describe('when popup closed', () => {
826:  describe('prop: clearOnEscape', () => {
846:  describe('when popup open', () => {
950:  describe('prop: openOnFocus', () => {
987:  describe('listbox wrapping behavior', () => {
1025:    describe('prop: includeInputInList', () => {
1063:    describe('prop: disableListWrap', () => {
1131:  describe('prop: disabled', () => {
1135:          disabled
1141:      expect(input).to.have.property('disabled', true);
1147:          disabled
1152:      expect(queryByTitle('Open').disabled).to.equal(true);
1158:          disabled
1169:          disabled
1179:  describe('prop: disableClearable', () => {
1194:  describe('warnings', () => {
1330:  describe('prop: options', () => {
1411:  describe('enter', () => {
1457:  describe('prop: autoComplete', () => {
1487:  describe('click input', () => {
1578:  describe('controlled', () => {
1627:  describe('prop: filterOptions', () => {
1686:  describe('prop: freeSolo', () => {
1764:  describe('prop: onChange', () => {
1878:  describe('prop: onInputChange', () => {
1919:  describe('prop: blurOnSelect', () => {
1992:  describe('prop: getOptionLabel', () => {
2024:  describe('prop: fullWidth', () => {
2039:  describe('prop: onHighlightChange', () => {
== packages/material-ui/src/useAutocomplete/useAutocomplete.test.js
6:describe('useAutocomplete', () => {
51:  describe('createFilterOptions', () => {
85:    describe('option: limit', () => {
116:    describe('option: matchFrom', () => {
139:      describe('any', () => {
147:      describe('start', () => {
156:    describe('option: ignoreAccents', () => {
187:    describe('option: ignoreCase', () => {
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
46:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
49:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
50:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
51:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
52:    "test:e2e:server": "serve test/e2e",
53:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
54:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
55:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
56:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
57:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
58:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
59:    "test:regressions:server": "serve test/regressions",
60:    "test:umd": "node packages/material-ui/test/umd/run.js",
61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
62:    "test:watch": "yarn test:unit --watch",
63:    "test:argos": "node ./scripts/pushArgos.js",
64:    "typescript": "lerna run --no-bail --parallel typescript",
65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
176:    "typescript": "^4.1.2",
223:    "test"
3cd11c0743 [test] Document broken React 18 behavior of Autocomplete (#27242)
3d44cc47f4 [test] Narrow down React 18 compat issues (#27134)
699b5e9ce0 [test] Run React 18 integration tests with new createRoot API (#26672)
d5943120c0 [test] Add a default mount implementation to conformance tests (#26949)
17168d2218 [test] Update tests to pass react@next (#26967)
c2362d7679 [test] Adjust expected useAutocomplete error messages for React 18 (#26858)
71452ff004 [Autocomplete] Rename `getOptionSelected` to `isOptionEqualToValue` (#26173)
205258b56f [Autocomplete] Apply .Mui-focused instead of data-focus on the focused option (#26181)

~~~

#### 3. view

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "start": 55,
 "end": 640
}
~~~

**Result 3**

~~~
packages/material-ui/src/useAutocomplete/useAutocomplete.js, lines 55-640 of 1049
55
56	  return -1;
57	}
58
59	const defaultFilterOptions = createFilterOptions();
60
61	// Number of options to jump in list box when pageup and pagedown keys are used.
62	const pageSize = 5;
63
64	export default function useAutocomplete(props) {
65	  const {
66	    autoComplete = false,
67	    autoHighlight = false,
68	    autoSelect = false,
69	    blurOnSelect = false,
70	    clearOnBlur = !props.freeSolo,
71	    clearOnEscape = false,
72	    componentName = 'useAutocomplete',
73	    defaultValue = props.multiple ? [] : null,
74	    disableClearable = false,
75	    disableCloseOnSelect = false,
76	    disabledItemsFocusable = false,
77	    disableListWrap = false,
78	    filterOptions = defaultFilterOptions,
79	    filterSelectedOptions = false,
80	    freeSolo = false,
81	    getOptionDisabled,
82	    getOptionLabel: getOptionLabelProp = (option) => option.label ?? option,
83	    isOptionEqualToValue = (option, value) => option === value,
84	    groupBy,
85	    handleHomeEndKeys = !props.freeSolo,
86	    id: idProp,
87	    includeInputInList = false,
88	    inputValue: inputValueProp,
89	    multiple = false,
90	    onChange,
91	    onClose,
92	    onHighlightChange,
93	    onInputChange,
94	    onOpen,
95	    open: openProp,
96	    openOnFocus = false,
97	    options,
98	    selectOnFocus = !props.freeSolo,
99	    value: valueProp,
100	  } = props;
101
102	  const id = useId(idProp);
103
104	  let getOptionLabel = getOptionLabelProp;
105
106	  getOptionLabel = (option) => {
107	    const optionLabel = getOptionLabelProp(option);
108	    if (typeof optionLabel !== 'string') {
109	      if (process.env.NODE_ENV !== 'production') {
110	        const erroneousReturn =
111	          optionLabel === undefined ? 'undefined' : `${typeof optionLabel} (${optionLabel})`;
112	        console.error(
113	          `Material-UI: The \`getOptionLabel\` method of ${componentName} returned ${erroneousReturn} instead of a string for ${JSON.stringify(
114	            option,
115	          )}.`,
116	        );
117	      }
118	      return String(optionLabel);
119	    }
120	    return optionLabel;
121	  };
122
123	  const ignoreFocus = React.useRef(false);
124	  const firstFocus = React.useRef(true);
125	  const inputRef = React.useRef(null);
126	  const listboxRef = React.useRef(null);
127	  const [anchorEl, setAnchorEl] = React.useState(null);
128
129	  const [focusedTag, setFocusedTag] = React.useState(-1);
130	  const defaultHighlighted = autoHighlight ? 0 : -1;
131	  const highlightedIndexRef = React.useRef(defaultHighlighted);
132
133	  const [value, setValueState] = useControlled({
134	    controlled: valueProp,
135	    default: defaultValue,
136	    name: componentName,
137	  });
138	  const [inputValue, setInputValueState] = useControlled({
139	    controlled: inputValueProp,
140	    default: '',
141	    name: componentName,
142	    state: 'inputValue',
143	  });
144
145	  const [focused, setFocused] = React.useState(false);
146
147	  const resetInputValue = useEventCallback((event, newValue) => {
148	    let newInputValue;
149	    if (multiple) {
150	      newInputValue = '';
151	    } else if (newValue == null) {
152	      newInputValue = '';
153	    } else {
154	      const optionLabel = getOptionLabel(newValue);
155	      newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
156	    }
157
158	    if (inputValue === newInputValue) {
159	      return;
160	    }
161
162	    setInputValueState(newInputValue);
163
164	    if (onInputChange) {
165	      onInputChange(event, newInputValue, 'reset');
166	    }
167	  });
168
169	  React.useEffect(() => {
170	    resetInputValue(null, value);
171	  }, [value, resetInputValue]);
172
173	  const [open, setOpenState] = useControlled({
174	    controlled: openProp,
175	    default: false,
176	    name: componentName,
177	    state: 'open',
178	  });
179
180	  const [inputPristine, setInputPristine] = React.useState(true);
181
182	  const inputValueIsSelectedValue =
183	    !multiple && value != null && inputValue === getOptionLabel(value);
184
185	  const popupOpen = open;
186
187	  const filteredOptions = popupOpen
188	    ? filterOptions(
189	        options.filter((option) => {
190	          if (
191	            filterSelectedOptions &&
192	            (multiple ? value : [value]).some(
193	              (value2) => value2 !== null && isOptionEqualToValue(option, value2),
194	            )
195	          ) {
196	            return false;
197	          }
198	          return true;
199	        }),
200	        // we use the empty string to manipulate `filterOptions` to not filter any options
201	        // i.e. the filter predicate always returns true
202	        {
203	          inputValue: inputValueIsSelectedValue && inputPristine ? '' : inputValue,
204	          getOptionLabel,
205	        },
206	      )
207	    : [];
208
209	  const listboxAvailable = open && filteredOptions.length > 0;
210
211	  if (process.env.NODE_ENV !== 'production') {
212	    if (value !== null && !freeSolo && options.length > 0) {
213	      const missingValue = (multiple ? value : [value]).filter(
214	        (value2) => !options.some((option) => isOptionEqualToValue(option, value2)),
215	      );
216
217	      if (missingValue.length > 0) {
218	        console.warn(
219	          [
220	            `Material-UI: The value provided to ${componentName} is invalid.`,
221	            `None of the options match with \`${
222	              missingValue.length > 1
223	                ? JSON.stringify(missingValue)
224	                : JSON.stringify(missingValue[0])
225	            }\`.`,
226	            'You can use the `isOptionEqualToValue` prop to customize the equality test.',
227	          ].join('\n'),
228	        );
229	      }
230	    }
231	  }
232
233	  const focusTag = useEventCallback((tagToFocus) => {
234	    if (tagToFocus === -1) {
235	      inputRef.current.focus();
236	    } else {
237	      anchorEl.querySelector(`[data-tag-index="${tagToFocus}"]`).focus();
238	    }
239	  });
240
241	  // Ensure the focusedTag is never inconsistent
242	  React.useEffect(() => {
243	    if (multiple && focusedTag > value.length - 1) {
244	      setFocusedTag(-1);
245	      focusTag(-1);
246	    }
247	  }, [value, multiple, focusedTag, focusTag]);
248
249	  function validOptionIndex(index, direction) {
250	    if (!listboxRef.current || index === -1) {
251	      return -1;
252	    }
253
254	    let nextFocus = index;
255
256	    while (true) {
257	      // Out of range
258	      if (
259	        (direction === 'next' && nextFocus === filteredOptions.length) ||
260	        (direction === 'previous' && nextFocus === -1)
261	      ) {
262	        return -1;
263	      }
264
265	      const option = listboxRef.current.querySelector(`[data-option-index="${nextFocus}"]`);
266
267	      // Same logic as MenuList.js
268	      const nextFocusDisabled = disabledItemsFocusable
269	        ? false
270	        : !option || option.disabled || option.getAttribute('aria-disabled') === 'true';
271
272	      if ((option && !option.hasAttribute('tabindex')) || nextFocusDisabled) {
273	        // Move to the next element.
274	        nextFocus += direction === 'next' ? 1 : -1;
275	      } else {
276	        return nextFocus;
277	      }
278	    }
279	  }
280
281	  const setHighlightedIndex = useEventCallback(({ event, index, reason = 'auto' }) => {
282	    highlightedIndexRef.current = index;
283
284	    // does the index exist?
285	    if (index === -1) {
286	      inputRef.current.removeAttribute('aria-activedescendant');
287	    } else {
288	      inputRef.current.setAttribute('aria-activedescendant', `${id}-option-${index}`);
289	    }
290
291	    if (onHighlightChange) {
292	      onHighlightChange(event, index === -1 ? null : filteredOptions[index], reason);
293	    }
294
295	    if (!listboxRef.current) {
296	      return;
297	    }
298
299	    const prev = listboxRef.current.querySelector('[role="option"].Mui-focused');
300	    if (prev) {
301	      prev.classList.remove('Mui-focused');
302	      prev.classList.remove('Mui-focusVisible');
303	    }
304
305	    const listboxNode = listboxRef.current.parentElement.querySelector('[role="listbox"]');
306
307	    // "No results"
308	    if (!listboxNode) {
309	      return;
310	    }
311
312	    if (index === -1) {
313	      listboxNode.scrollTop = 0;
314	      return;
315	    }
316
317	    const option = listboxRef.current.querySelector(`[data-option-index="${index}"]`);
318
319	    if (!option) {
320	      return;
321	    }
322
323	    option.classList.add('Mui-focused');
324	    if (reason === 'keyboard') {
325	      option.classList.add('Mui-focusVisible');
326	    }
327
328	    // Scroll active descendant into view.
329	    // Logic copied from https://www.w3.org/TR/wai-aria-practices/examples/listbox/js/listbox.js
330	    //
331	    // Consider this API instead once it has a better browser support:
332	    // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
333	    if (listboxNode.scrollHeight > listboxNode.clientHeight && reason !== 'mouse') {
334	      const element = option;
335
336	      const scrollBottom = listboxNode.clientHeight + listboxNode.scrollTop;
337	      const elementBottom = element.offsetTop + element.offsetHeight;
338	      if (elementBottom > scrollBottom) {
339	        listboxNode.scrollTop = elementBottom - listboxNode.clientHeight;
340	      } else if (
341	        element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0) <
342	        listboxNode.scrollTop
343	      ) {
344	        listboxNode.scrollTop = element.offsetTop - element.offsetHeight * (groupBy ? 1.3 : 0);
345	      }
346	    }
347	  });
348
349	  const changeHighlightedIndex = useEventCallback(
350	    ({ event, diff, direction = 'next', reason = 'auto' }) => {
351	      if (!popupOpen) {
352	        return;
353	      }
354
355	      const getNextIndex = () => {
356	        const maxIndex = filteredOptions.length - 1;
357
358	        if (diff === 'reset') {
359	          return defaultHighlighted;
360	        }
361
362	        if (diff === 'start') {
363	          return 0;
364	        }
365
366	        if (diff === 'end') {
367	          return maxIndex;
368	        }
369
370	        const newIndex = highlightedIndexRef.current + diff;
371
372	        if (newIndex < 0) {
373	          if (newIndex === -1 && includeInputInList) {
374	            return -1;
375	          }
376
377	          if ((disableListWrap && highlightedIndexRef.current !== -1) || Math.abs(diff) > 1) {
378	            return 0;
379	          }
380
381	          return maxIndex;
382	        }
383
384	        if (newIndex > maxIndex) {
385	          if (newIndex === maxIndex + 1 && includeInputInList) {
386	            return -1;
387	          }
388
389	          if (disableListWrap || Math.abs(diff) > 1) {
390	            return maxIndex;
391	          }
392
393	          return 0;
394	        }
395
396	        return newIndex;
397	      };
398
399	      const nextIndex = validOptionIndex(getNextIndex(), direction);
400	      setHighlightedIndex({ index: nextIndex, reason, event });
401
402	      // Sync the content of the input with the highlighted option.
403	      if (autoComplete && diff !== 'reset') {
404	        if (nextIndex === -1) {
405	          inputRef.current.value = inputValue;
406	        } else {
407	          const option = getOptionLabel(filteredOptions[nextIndex]);
408	          inputRef.current.value = option;
409
410	          // The portion of the selected suggestion that has not been typed by the user,
411	          // a completion string, appears inline after the input cursor in the textbox.
412	          const index = option.toLowerCase().indexOf(inputValue.toLowerCase());
413	          if (index === 0 && inputValue.length > 0) {
414	            inputRef.current.setSelectionRange(inputValue.length, option.length);
415	          }
416	        }
417	      }
418	    },
419	  );
420
421	  const syncHighlightedIndex = React.useCallback(() => {
422	    if (!popupOpen) {
423	      return;
424	    }
425
426	    const valueItem = multiple ? value[0] : value;
427
428	    // The popup is empty, reset
429	    if (filteredOptions.length === 0 || valueItem == null) {
430	      changeHighlightedIndex({ diff: 'reset' });
431	      return;
432	    }
433
434	    if (!listboxRef.current) {
435	      return;
436	    }
437
438	    // Synchronize the value with the highlighted index
439	    if (valueItem != null) {
440	      const currentOption = filteredOptions[highlightedIndexRef.current];
441
442	      // Keep the current highlighted index if possible
443	      if (
444	        multiple &&
445	        currentOption &&
446	        findIndex(value, (val) => isOptionEqualToValue(currentOption, val)) !== -1
447	      ) {
448	        return;
449	      }
450
451	      const itemIndex = findIndex(filteredOptions, (optionItem) =>
452	        isOptionEqualToValue(optionItem, valueItem),
453	      );
454	      if (itemIndex === -1) {
455	        changeHighlightedIndex({ diff: 'reset' });
456	      } else {
457	        setHighlightedIndex({ index: itemIndex });
458	      }
459	      return;
460	    }
461
462	    // Prevent the highlighted index to leak outside the boundaries.
463	    if (highlightedIndexRef.current >= filteredOptions.length - 1) {
464	      setHighlightedIndex({ index: filteredOptions.length - 1 });
465	      return;
466	    }
467
468	    // Restore the focus to the previous index.
469	    setHighlightedIndex({ index: highlightedIndexRef.current });
470	    // Ignore filteredOptions (and options, isOptionEqualToValue, getOptionLabel) not to break the scroll position
471	    // eslint-disable-next-line react-hooks/exhaustive-deps
472	  }, [
473	    // Only sync the highlighted index when the option switch between empty and not
474	    filteredOptions.length,
475	    // Don't sync the highlighted index with the value when multiple
476	    // eslint-disable-next-line react-hooks/exhaustive-deps
477	    multiple ? false : value,
478	    filterSelectedOptions,
479	    changeHighlightedIndex,
480	    setHighlightedIndex,
481	    popupOpen,
482	    inputValue,
483	    multiple,
484	  ]);
485
486	  const handleListboxRef = useEventCallback((node) => {
487	    setRef(listboxRef, node);
488
489	    if (!node) {
490	      return;
491	    }
492
493	    syncHighlightedIndex();
494	  });
495
496	  if (process.env.NODE_ENV !== 'production') {
497	    // eslint-disable-next-line react-hooks/rules-of-hooks
498	    React.useEffect(() => {
499	      if (!inputRef.current || inputRef.current.nodeName !== 'INPUT') {
500	        console.error(
501	          [
502	            `Material-UI: Unable to find the input element. It was resolved to ${inputRef.current} while an HTMLInputElement was expected.`,
503	            `Instead, ${componentName} expects an input element.`,
504	            '',
505	            componentName === 'useAutocomplete'
506	              ? 'Make sure you have binded getInputProps correctly and that the normal ref/effect resolutions order is guaranteed.'
507	              : 'Make sure you have customized the input component correctly.',
508	          ].join('\n'),
509	        );
510	      }
511	    }, [componentName]);
512	  }
513
514	  React.useEffect(() => {
515	    syncHighlightedIndex();
516	  }, [syncHighlightedIndex]);
517
518	  const handleOpen = (event) => {
519	    if (open) {
520	      return;
521	    }
522
523	    setOpenState(true);
524	    setInputPristine(true);
525
526	    if (onOpen) {
527	      onOpen(event);
528	    }
529	  };
530
531	  const handleClose = (event, reason) => {
532	    if (!open) {
533	      return;
534	    }
535
536	    setOpenState(false);
537
538	    if (onClose) {
539	      onClose(event, reason);
540	    }
541	  };
542
543	  const handleValue = (event, newValue, reason, details) => {
544	    if (value === newValue) {
545	      return;
546	    }
547
548	    if (onChange) {
549	      onChange(event, newValue, reason, details);
550	    }
551
552	    setValueState(newValue);
553	  };
554
555	  const isTouch = React.useRef(false);
556
557	  const selectNewValue = (event, option, reasonProp = 'selectOption', origin = 'options') => {
558	    let reason = reasonProp;
559	    let newValue = option;
560
561	    if (multiple) {
562	      newValue = Array.isArray(value) ? value.slice() : [];
563
564	      if (process.env.NODE_ENV !== 'production') {
565	        const matches = newValue.filter((val) => isOptionEqualToValue(option, val));
566
567	        if (matches.length > 1) {
568	          console.error(
569	            [
570	              `Material-UI: The \`isOptionEqualToValue\` method of ${componentName} do not handle the arguments correctly.`,
571	              `The component expects a single value to match a given option but found ${matches.length} matches.`,
572	            ].join('\n'),
573	          );
574	        }
575	      }
576
577	      const itemIndex = findIndex(newValue, (valueItem) => isOptionEqualToValue(option, valueItem));
578
579	      if (itemIndex === -1) {
580	        newValue.push(option);
581	      } else if (origin !== 'freeSolo') {
582	        newValue.splice(itemIndex, 1);
583	        reason = 'removeOption';
584	      }
585	    }
586
587	    resetInputValue(event, newValue);
588
589	    handleValue(event, newValue, reason, { option });
590	    if (!disableCloseOnSelect && !event.ctrlKey && !event.metaKey) {
591	      handleClose(event, reason);
592	    }
593
594	    if (
595	      blurOnSelect === true ||
596	      (blurOnSelect === 'touch' && isTouch.current) ||
597	      (blurOnSelect === 'mouse' && !isTouch.current)
598	    ) {
599	      inputRef.current.blur();
600	    }
601	  };
602
603	  function validTagIndex(index, direction) {
604	    if (index === -1) {
605	      return -1;
606	    }
607
608	    let nextFocus = index;
609
610	    while (true) {
611	      // Out of range
612	      if (
613	        (direction === 'next' && nextFocus === value.length) ||
614	        (direction === 'previous' && nextFocus === -1)
615	      ) {
616	        return -1;
617	      }
618
619	      const option = anchorEl.querySelector(`[data-tag-index="${nextFocus}"]`);
620
621	      // Same logic as MenuList.js
622	      if (
623	        !option ||
624	        !option.hasAttribute('tabindex') ||
625	        option.disabled ||
626	        option.getAttribute('aria-disabled') === 'true'
627	      ) {
628	        nextFocus += direction === 'next' ? 1 : -1;
629	      } else {
630	        return nextFocus;
631	      }
632	    }
633	  }
634
635	  const handleFocusTag = (event, direction) => {
636	    if (!multiple) {
637	      return;
638	    }
639
640	    handleClose(event, 'toggleInput');
~~~

#### 4. view

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "start": 640,
 "end": 1070
}
~~~

**Result 4**

~~~
packages/material-ui/src/useAutocomplete/useAutocomplete.js, lines 640-1049 of 1049
640	    handleClose(event, 'toggleInput');
641
642	    let nextTag = focusedTag;
643
644	    if (focusedTag === -1) {
645	      if (inputValue === '' && direction === 'previous') {
646	        nextTag = value.length - 1;
647	      }
648	    } else {
649	      nextTag += direction === 'next' ? 1 : -1;
650
651	      if (nextTag < 0) {
652	        nextTag = 0;
653	      }
654
655	      if (nextTag === value.length) {
656	        nextTag = -1;
657	      }
658	    }
659
660	    nextTag = validTagIndex(nextTag, direction);
661
662	    setFocusedTag(nextTag);
663	    focusTag(nextTag);
664	  };
665
666	  const handleClear = (event) => {
667	    ignoreFocus.current = true;
668	    setInputValueState('');
669
670	    if (onInputChange) {
671	      onInputChange(event, '', 'clear');
672	    }
673
674	    handleValue(event, multiple ? [] : null, 'clear');
675	  };
676
677	  const handleKeyDown = (other) => (event) => {
678	    if (other.onKeyDown) {
679	      other.onKeyDown(event);
680	    }
681
682	    if (event.defaultMuiPrevented) {
683	      return;
684	    }
685
686	    if (focusedTag !== -1 && ['ArrowLeft', 'ArrowRight'].indexOf(event.key) === -1) {
687	      setFocusedTag(-1);
688	      focusTag(-1);
689	    }
690
691	    // Wait until IME is settled.
692	    if (event.which !== 229) {
693	      switch (event.key) {
694	        case 'Home':
695	          if (popupOpen && handleHomeEndKeys) {
696	            // Prevent scroll of the page
697	            event.preventDefault();
698	            changeHighlightedIndex({ diff: 'start', direction: 'next', reason: 'keyboard', event });
699	          }
700	          break;
701	        case 'End':
702	          if (popupOpen && handleHomeEndKeys) {
703	            // Prevent scroll of the page
704	            event.preventDefault();
705	            changeHighlightedIndex({
706	              diff: 'end',
707	              direction: 'previous',
708	              reason: 'keyboard',
709	              event,
710	            });
711	          }
712	          break;
713	        case 'PageUp':
714	          // Prevent scroll of the page
715	          event.preventDefault();
716	          changeHighlightedIndex({
717	            diff: -pageSize,
718	            direction: 'previous',
719	            reason: 'keyboard',
720	            event,
721	          });
722	          handleOpen(event);
723	          break;
724	        case 'PageDown':
725	          // Prevent scroll of the page
726	          event.preventDefault();
727	          changeHighlightedIndex({ diff: pageSize, direction: 'next', reason: 'keyboard', event });
728	          handleOpen(event);
729	          break;
730	        case 'ArrowDown':
731	          // Prevent cursor move
732	          event.preventDefault();
733	          changeHighlightedIndex({ diff: 1, direction: 'next', reason: 'keyboard', event });
734	          handleOpen(event);
735	          break;
736	        case 'ArrowUp':
737	          // Prevent cursor move
738	          event.preventDefault();
739	          changeHighlightedIndex({ diff: -1, direction: 'previous', reason: 'keyboard', event });
740	          handleOpen(event);
741	          break;
742	        case 'ArrowLeft':
743	          handleFocusTag(event, 'previous');
744	          break;
745	        case 'ArrowRight':
746	          handleFocusTag(event, 'next');
747	          break;
748	        case 'Enter':
749	          if (highlightedIndexRef.current !== -1 && popupOpen) {
750	            const option = filteredOptions[highlightedIndexRef.current];
751	            const disabled = getOptionDisabled ? getOptionDisabled(option) : false;
752
753	            // Avoid early form validation, let the end-users continue filling the form.
754	            event.preventDefault();
755
756	            if (disabled) {
757	              return;
758	            }
759
760	            selectNewValue(event, option, 'selectOption');
761
762	            // Move the selection to the end.
763	            if (autoComplete) {
764	              inputRef.current.setSelectionRange(
765	                inputRef.current.value.length,
766	                inputRef.current.value.length,
767	              );
768	            }
769	          } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
770	            if (multiple) {
771	              // Allow people to add new values before they submit the form.
772	              event.preventDefault();
773	            }
774	            selectNewValue(event, inputValue, 'createOption', 'freeSolo');
775	          }
776	          break;
777	        case 'Escape':
778	          if (popupOpen) {
779	            // Avoid Opera to exit fullscreen mode.
780	            event.preventDefault();
781	            // Avoid the Modal to handle the event.
782	            event.stopPropagation();
783	            handleClose(event, 'escape');
784	          } else if (clearOnEscape && (inputValue !== '' || (multiple && value.length > 0))) {
785	            // Avoid Opera to exit fullscreen mode.
786	            event.preventDefault();
787	            // Avoid the Modal to handle the event.
788	            event.stopPropagation();
789	            handleClear(event);
790	          }
791	          break;
792	        case 'Backspace':
793	          if (multiple && inputValue === '' && value.length > 0) {
794	            const index = focusedTag === -1 ? value.length - 1 : focusedTag;
795	            const newValue = value.slice();
796	            newValue.splice(index, 1);
797	            handleValue(event, newValue, 'removeOption', {
798	              option: value[index],
799	            });
800	          }
801	          break;
802	        default:
803	      }
804	    }
805	  };
806
807	  const handleFocus = (event) => {
808	    setFocused(true);
809
810	    if (openOnFocus && !ignoreFocus.current) {
811	      handleOpen(event);
812	    }
813	  };
814
815	  const handleBlur = (event) => {
816	    // Ignore the event when using the scrollbar with IE11
817	    if (
818	      listboxRef.current !== null &&
819	      listboxRef.current.parentElement.contains(document.activeElement)
820	    ) {
821	      inputRef.current.focus();
822	      return;
823	    }
824
825	    setFocused(false);
826	    firstFocus.current = true;
827	    ignoreFocus.current = false;
828
829	    if (autoSelect && highlightedIndexRef.current !== -1 && popupOpen) {
830	      selectNewValue(event, filteredOptions[highlightedIndexRef.current], 'blur');
831	    } else if (autoSelect && freeSolo && inputValue !== '') {
832	      selectNewValue(event, inputValue, 'blur', 'freeSolo');
833	    } else if (clearOnBlur) {
834	      resetInputValue(event, value);
835	    }
836
837	    handleClose(event, 'blur');
838	  };
839
840	  const handleInputChange = (event) => {
841	    const newValue = event.target.value;
842
843	    if (inputValue !== newValue) {
844	      setInputValueState(newValue);
845	      setInputPristine(false);
846
847	      if (onInputChange) {
848	        onInputChange(event, newValue, 'input');
849	      }
850	    }
851
852	    if (newValue === '') {
853	      if (!disableClearable && !multiple) {
854	        handleValue(event, null, 'clear');
855	      }
856	    } else {
857	      handleOpen(event);
858	    }
859	  };
860
861	  const handleOptionMouseOver = (event) => {
862	    setHighlightedIndex({
863	      event,
864	      index: Number(event.currentTarget.getAttribute('data-option-index')),
865	      reason: 'mouse',
866	    });
867	  };
868
869	  const handleOptionTouchStart = () => {
870	    isTouch.current = true;
871	  };
872
873	  const handleOptionClick = (event) => {
874	    const index = Number(event.currentTarget.getAttribute('data-option-index'));
875	    selectNewValue(event, filteredOptions[index], 'selectOption');
876
877	    isTouch.current = false;
878	  };
879
880	  const handleTagDelete = (index) => (event) => {
881	    const newValue = value.slice();
882	    newValue.splice(index, 1);
883	    handleValue(event, newValue, 'removeOption', {
884	      option: value[index],
885	    });
886	  };
887
888	  const handlePopupIndicator = (event) => {
889	    if (open) {
890	      handleClose(event, 'toggleInput');
891	    } else {
892	      handleOpen(event);
893	    }
894	  };
895
896	  // Prevent input blur when interacting with the combobox
897	  const handleMouseDown = (event) => {
898	    if (event.target.getAttribute('id') !== id) {
899	      event.preventDefault();
900	    }
901	  };
902
903	  // Focus the input when interacting with the combobox
904	  const handleClick = () => {
905	    inputRef.current.focus();
906
907	    if (
908	      selectOnFocus &&
909	      firstFocus.current &&
910	      inputRef.current.selectionEnd - inputRef.current.selectionStart === 0
911	    ) {
912	      inputRef.current.select();
913	    }
914
915	    firstFocus.current = false;
916	  };
917
918	  const handleInputMouseDown = (event) => {
919	    if (inputValue === '' || !open) {
920	      handlePopupIndicator(event);
921	    }
922	  };
923
924	  let dirty = freeSolo && inputValue.length > 0;
925	  dirty = dirty || (multiple ? value.length > 0 : value !== null);
926
927	  let groupedOptions = filteredOptions;
928	  if (groupBy) {
929	    // used to keep track of key and indexes in the result array
930	    const indexBy = new Map();
931	    let warn = false;
932
933	    groupedOptions = filteredOptions.reduce((acc, option, index) => {
934	      const group = groupBy(option);
935
936	      if (acc.length > 0 && acc[acc.length - 1].group === group) {
937	        acc[acc.length - 1].options.push(option);
938	      } else {
939	        if (process.env.NODE_ENV !== 'production') {
940	          if (indexBy.get(group) && !warn) {
941	            console.warn(
942	              `Material-UI: The options provided combined with the \`groupBy\` method of ${componentName} returns duplicated headers.`,
943	              'You can solve the issue by sorting the options with the output of `groupBy`.',
944	            );
945	            warn = true;
946	          }
947	          indexBy.set(group, true);
948	        }
949
950	        acc.push({
951	          key: index,
952	          index,
953	          group,
954	          options: [option],
955	        });
956	      }
957
958	      return acc;
959	    }, []);
960	  }
961
962	  return {
963	    getRootProps: (other = {}) => ({
964	      'aria-owns': listboxAvailable ? `${id}-listbox` : null,
965	      role: 'combobox',
966	      'aria-expanded': listboxAvailable,
967	      ...other,
968	      onKeyDown: handleKeyDown(other),
969	      onMouseDown: handleMouseDown,
970	      onClick: handleClick,
971	    }),
972	    getInputLabelProps: () => ({
973	      id: `${id}-label`,
974	      htmlFor: id,
975	    }),
976	    getInputProps: () => ({
977	      id,
978	      value: inputValue,
979	      onBlur: handleBlur,
980	      onFocus: handleFocus,
981	      onChange: handleInputChange,
982	      onMouseDown: handleInputMouseDown,
983	      // if open then this is handled imperativeley so don't let react override
984	      // only have an opinion about this when closed
985	      'aria-activedescendant': popupOpen ? '' : null,
986	      'aria-autocomplete': autoComplete ? 'both' : 'list',
987	      'aria-controls': listboxAvailable ? `${id}-listbox` : null,
988	      // Disable browser's suggestion that might overlap with the popup.
989	      // Handle autocomplete but not autofill.
990	      autoComplete: 'off',
991	      ref: inputRef,
992	      autoCapitalize: 'none',
993	      spellCheck: 'false',
994	    }),
995	    getClearProps: () => ({
996	      tabIndex: -1,
997	      onClick: handleClear,
998	    }),
999	    getPopupIndicatorProps: () => ({
1000	      tabIndex: -1,
1001	      onClick: handlePopupIndicator,
1002	    }),
1003	    getTagProps: ({ index }) => ({
1004	      key: index,
1005	      'data-tag-index': index,
1006	      tabIndex: -1,
1007	      onDelete: handleTagDelete(index),
1008	    }),
1009	    getListboxProps: () => ({
1010	      role: 'listbox',
1011	      id: `${id}-listbox`,
1012	      'aria-labelledby': `${id}-label`,
1013	      ref: handleListboxRef,
1014	      onMouseDown: (event) => {
1015	        // Prevent blur
1016	        event.preventDefault();
1017	      },
1018	    }),
1019	    getOptionProps: ({ index, option }) => {
1020	      const selected = (multiple ? value : [value]).some(
1021	        (value2) => value2 != null && isOptionEqualToValue(option, value2),
1022	      );
1023	      const disabled = getOptionDisabled ? getOptionDisabled(option) : false;
1024
1025	      return {
1026	        key: getOptionLabel(option),
1027	        tabIndex: -1,
1028	        role: 'option',
1029	        id: `${id}-option-${index}`,
1030	        onMouseOver: handleOptionMouseOver,
1031	        onClick: handleOptionClick,
1032	        onTouchStart: handleOptionTouchStart,
1033	        'data-option-index': index,
1034	        'aria-disabled': disabled,
1035	        'aria-selected': selected,
1036	      };
1037	    },
1038	    id,
1039	    inputValue,
1040	    value,
1041	    dirty,
1042	    popupOpen,
1043	    focused: focused || focusedTag !== -1,
1044	    anchorEl,
1045	    setAnchorEl,
1046	    focusedTag,
1047	    groupedOptions,
1048	  };
1049	}
~~~

#### 5. bash

~~~
cd /testbed/packages/material-ui; sed -n 1,30p src/Autocomplete/Autocomplete.test.js; sed -n 1125,1195p src/Autocomplete/Autocomplete.test.js; sed -n 1575,1626p src/Autocomplete/Autocomplete.test.js; sed -n 365,660p src/Autocomplete/Autocomplete.js; cat src/useAutocomplete/useAutocomplete.d.ts; cat src/useAutocomplete/useAutocomplete.test.js | head -50; grep -n "disabled" -B4 -A3 src/Autocomplete/Autocomplete.d.ts; ls /testbed/docs/pages/api-docs | grep -i autoc
~~~

**Result 5**

~~~
exit code 0, 0.2s
import * as React from 'react';
import PropTypes from 'prop-types';
import { expect } from 'chai';
import { describeConformanceV5, act, createClientRender, fireEvent, screen } from 'test/utils';
import { spy } from 'sinon';
import { ThemeProvider, createTheme } from '@material-ui/core/styles';
import TextField from '@material-ui/core/TextField';
import Chip from '@material-ui/core/Chip';
import Autocomplete, {
  autocompleteClasses as classes,
  createFilterOptions,
} from '@material-ui/core/Autocomplete';

function checkHighlightIs(listbox, expected) {
  const focused = listbox.querySelector(`.${classes.focused}`);

  if (expected) {
    if (focused) {
      expect(focused).to.have.text(expected);
    } else {
      // No options selected
      expect(null).to.equal(expected);
    }
  } else {
    expect(focused).to.equal(null);
  }
}

describe('<Autocomplete />', () => {
  const render = createClientRender();
          options[options.length - 1].getAttribute('id'),
        );
      });
    });
  });

  describe('prop: disabled', () => {
    it('should disable the input', () => {
      const { getByRole } = render(
        <Autocomplete
          disabled
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      const input = getByRole('textbox');
      expect(input).to.have.property('disabled', true);
    });

    it('should disable the popup button', () => {
      const { queryByTitle } = render(
        <Autocomplete
          disabled
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      expect(queryByTitle('Open').disabled).to.equal(true);
    });

    it('should not render the clear button', () => {
      const { queryByTitle } = render(
        <Autocomplete
          disabled
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      expect(queryByTitle('Clear')).to.equal(null);
    });

    it('should not apply the hasClearIcon class', () => {
      const { container } = render(
        <Autocomplete
          disabled
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.hasClearIcon);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
    });
  });

  describe('prop: disableClearable', () => {
    it('should not render the clear button', () => {
      const { queryByTitle, container } = render(
        <Autocomplete
          disableClearable
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      expect(queryByTitle('Clear')).to.equal(null);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.hasClearIcon);
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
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
            options={[]}
            inputValue=""
            onInputChange={handleInputChange}
            renderInput={(params) => <TextField {...params} autoFocus />}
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
          open
          options={['foo']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(handleInputChange.calledBefore(handleChange)).to.equal(true);
    });
  });

  const props = useThemeProps({ props: inProps, name: 'MuiAutocomplete' });
  /* eslint-disable @typescript-eslint/no-unused-vars */
  const {
    autoComplete = false,
    autoHighlight = false,
    autoSelect = false,
    blurOnSelect = false,
    ChipProps,
    className,
    clearIcon = <ClearIcon fontSize="small" />,
    clearOnBlur = !props.freeSolo,
    clearOnEscape = false,
    clearText = 'Clear',
    closeText = 'Close',
    componentsProps = {},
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
    isOptionEqualToValue,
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
    noOptionsText = 'No options'
...[11145 characters omitted]...
the list box in the popup will not wrap focus.
   * @default false
   */
  disableListWrap?: boolean;
  /**
   * A filter function that determines the options that are eligible.
   *
   * @param {T[]} options The options to render.
   * @param {object} state The state of the component.
   * @returns {T[]}
   */
  filterOptions?: (options: T[], state: FilterOptionsState<T>) => T[];
  /**
   * If `true`, hide the selected options from the list box.
   * @default false
   */
  filterSelectedOptions?: boolean;
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   * @default false
   */
  freeSolo?: FreeSolo;
  /**
   * Used to determine the disabled state for a given option.
   *
   * @param {T} option The option to test.
   * @returns {boolean}
   */
  getOptionDisabled?: (option: T) => boolean;
  /**
   * Used to determine the string value for a given option.
   * It's used to fill the input (and the list box options if `renderOption` is not provided).
   *
   * @param {T} option
   * @returns {string}
   * @default (option) => option.label ?? option
   */
  getOptionLabel?: (option: T) => string;
  /**
   * Used to determine if the option represents the given value.
   * Uses strict equality by default.
   * ⚠️ Both arguments need to be handled, an option can only match with one value.
   *
   * @param {T} option The option to test.
   * @param {T} value The value to test against.
   * @returns {boolean}
   */
  isOptionEqualToValue?: (option: T, value: T) => boolean;
  /**
   * If provided, the options will be grouped under the returned string.
   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
   *
   * @param {T} options The options to group.
   * @returns {string}
   */
  groupBy?: (option: T) => string;
  /**
   * If `true`, the component handles the "Home" and "End" keys when the popup is open.
   * It should move focus to the first option and last option, respectively.
   * @default !props.freeSolo
   */
  handleHomeEndKeys?: boolean;
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide an id it will fall back to a randomly generated one.
   */
  id?: string;
  /**
   * If `true`, the highlight can move to the input.
   * @default false
   */
  includeInputInList?: boolean;
  /**
   * The input value.
   */
  inputValue?: string;
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   * @param {string} reason Can be: `"toggleInput"`, `"escape"`, `"selectOption"`, `"removeOption"`, `"blur"`.
   */
  onClose?: (event: React.SyntheticEvent, reason: AutocompleteCloseReason) => void;
  /**
   * Callback fired when the input value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {string} value The new value of the text input.
   * @param {string} reason Can be: `"input"` (user input), `"reset"` (programmatic change), `"clear"`.
   */
  onInputChange?: (
    event: React.SyntheticEvent,
    value: string,
    reason: AutocompleteInputChangeReason,
  ) => void;
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen?: (event: React.SyntheticEvent) => void;
  /**
   * Callback fired when the highlight option changes.
   *
   * @param {object} event The event source of the callback.
   * @param {T} option The highlighted option.
   * @param {string} reason Can be: `"keyboard"`, `"auto"`, `"mouse"`.
   */
  onHighlightChange?: (
    event: React.SyntheticEvent,
    option: T | null,
    reason: AutocompleteHighlightChangeReason,
  ) => void;
  /**
   * If `true`, the component is shown.
   */
  open?: boolean;
  /**
   * If `true`, the popup will open on input focus.
   * @default false
   */
  openOnFocus?: boolean;
  /**
   * Array of options.
   */
  options: ReadonlyArray<T>;
  /**
   * If `true`, the input's text is selected on focus.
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
   * You can customize the equality behavior with the `isOptionEqualToValue` prop.
   */
  value?: Value<T, Multiple, DisableClearable, FreeSolo>;
  /**
   * The default value. Use when the component is not controlled.
   * @default props.multiple ? [] : null
   */
  defaultValue?: Value<T, Multiple, DisableClearable, FreeSolo>;
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {T|T[]} value The new value of the component.
   * @param {string} reason One of "createOption", "selectOption", "removeOption", "blur" or "clear".
   * @param {string} [details]
   */
  onChange?: (
    event: React.SyntheticEvent,
    value: Value<T, Multiple, DisableClearable, FreeSolo>,
    reason: AutocompleteChangeReason,
    details?: AutocompleteChangeDetails<T>,
  ) => void;
}

export type AutocompleteHighlightChangeReason = 'keyboard' | 'mouse' | 'auto';

export type AutocompleteChangeReason =
  | 'createOption'
  | 'selectOption'
  | 'removeOption'
  | 'clear'
  | 'blur';
export interface AutocompleteChangeDetails<T = string> {
  option: T;
}
export type AutocompleteCloseReason =
  | 'createOption'
  | 'toggleInput'
  | 'escape'
  | 'selectOption'
  | 'removeOption'
  | 'blur';
export type AutocompleteInputChangeReason = 'input' | 'reset' | 'clear';

export type AutocompleteGetTagProps = ({ index }: { index: number }) => {
  key: number;
  'data-tag-index': number;
  tabIndex: -1;
  onDelete: (event: any) => void;
};

export default function useAutocomplete<
  T,
  Multiple extends boolean | undefined = undefined,
  DisableClearable extends boolean | undefined = undefined,
  FreeSolo extends boolean | undefined = undefined,
>(
  props: UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>,
): {
  getRootProps: () => React.HTMLAttributes<HTMLDivElement>;
  getInputProps: () => React.HTMLAttributes<HTMLInputElement>;
  // We pass `getInputLabelProps()` to `@material-ui/core/InputLabel` which does not implement HTMLLabelElement#color.
  getInputLabelProps: () => Omit<React.HTMLAttributes<HTMLLabelElement>, 'color'>;
  getClearProps: () => React.HTMLAttributes<HTMLDivElement>;
  getPopupIndicatorProps: () => React.HTMLAttributes<HTMLDivElement>;
  getTagProps: AutocompleteGetTagProps;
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
  /**
   * The options to render. It's either `T[]` or `AutocompleteGroupedOption<T>[]` if the groupBy prop is provided.
   */
  groupedOptions: T[] | Array<AutocompleteGroupedOption<T>>;
};
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender, screen, ErrorBoundary } from 'test/utils';
import useAutocomplete, { createFilterOptions } from '@material-ui/core/useAutocomplete';

describe('useAutocomplete', () => {
  const render = createClientRender();

  it('should preserve DOM nodes of options when re-ordering', () => {
    const Test = (props) => {
      const { options } = props;
      const {
        groupedOptions,
        getRootProps,
        getInputLabelProps,
        getInputProps,
        getListboxProps,
        getOptionProps,
      } = useAutocomplete({
        options,
        open: true,
      });

      return (
        <div>
          <div {...getRootProps()}>
            <label {...getInputLabelProps()}>useAutocomplete</label>
            <input {...getInputProps()} />
          </div>
          {groupedOptions.length > 0 ? (
            <ul {...getListboxProps()}>
              {groupedOptions.map((option, index) => {
                return <li {...getOptionProps({ option, index })}>{option}</li>;
              })}
            </ul>
          ) : null}
        </div>
      );
    };

    const { rerender } = render(<Test options={['foo', 'bar']} />);
    const [fooOptionAsFirst, barOptionAsSecond] = screen.getAllByRole('option');
    rerender(<Test options={['bar', 'foo']} />);
    const [barOptionAsFirst, fooOptionAsSecond] = screen.getAllByRole('option');

    // If the DOM nodes are not preserved VO will not read the first option again since it thinks it didn't change.
    expect(fooOptionAsFirst).to.equal(fooOptionAsSecond);
    expect(barOptionAsFirst).to.equal(barOptionAsSecond);
  });

24-
25-export type AutocompleteRenderGetTagProps = ({ index }: { index: number }) => {
26-  key: number;
27-  className: string;
28:  disabled: boolean;
29-  'data-tag-index': number;
30-  tabIndex: -1;
31-  onDelete: (event: any) => void;
--
43-}
44-
45-export interface AutocompleteRenderInputParams {
46-  id: string;
47:  disabled: boolean;
48-  fullWidth: boolean;
49-  size: 'small' | undefined;
50-  InputLabelProps: ReturnType<ReturnType<typeof useAutocomplete>['getInputLabelProps']>;
--
101-  componentsProps?: {
102-    clearIndicator?: Partial<IconButtonProps>;
103-  };
104-  /**
105:   * If `true`, the component is disabled.
106-   * @default false
107-   */
108:  disabled?: boolean;
109-  /**
110-   * If `true`, the `Popper` content will be under the DOM hierarchy of the parent component.
111-   * @default false
autocomplete.js
autocomplete.json

~~~

#### 6. bash

~~~
cd /testbed/packages/material-ui; sed -n 1,130p src/Select/SelectInput.js | grep -n "disabled\|open"; grep -n "disabled\|focused" src/InputBase/InputBase.js | head -40; grep -n "disabled\|focused" src/FormControl/FormControl.js; git log --oneline -12 -- src/useAutocomplete/useAutocomplete.js src/useAutocomplete/useAutocomplete.d.ts; grep -rn "disabled" /testbed/docs/src/pages/components/autocomplete/*.md
~~~

**Result 6**

~~~
exit code 0, 0.3s
51:      styleProps.open && styles.iconOpen,
84:  const { classes, variant, disabled, open } = styleProps;
87:    select: ['select', variant, disabled && 'disabled'],
88:    icon: ['icon', `icon${capitalize(variant)}`, open && 'iconOpen', disabled && 'disabled'],
107:    disabled,
120:    open: openProp,
56:    disabled,
59:    focused,
72:      disabled && 'disabled',
75:      focused && 'focused',
85:      disabled && 'disabled',
111:  [`&.${inputBaseClasses.disabled}`]: {
112:    color: theme.palette.text.disabled,
191:    [`&.${inputBaseClasses.disabled}`]: {
193:      WebkitTextFillColor: theme.palette.text.disabled, // Fix opacity Safari bug
233:    disabled,
286:  const [focused, setFocused] = React.useState(false);
303:    states: ['color', 'disabled', 'error', 'hiddenLabel', 'size', 'required', 'filled'],
306:  fcs.focused = muiFormControl ? muiFormControl.focused : focused;
308:  // The blur won't fire when the disabled state is set on a focused input.
309:  // We need to book keep the focused state manually.
311:    if (!muiFormControl && disabled && focused) {
317:  }, [muiFormControl, disabled, focused, onBlur]);
343:    // while the component is disabled.
344:    if (fcs.disabled) {
465:    disabled: fcs.disabled,
468:    focused: fcs.focused,
514:            disabled={fcs.disabled}
567:   * If `true`, the `input` element is focused during the first mount.
605:   * If `true`, the component is disabled.
608:  disabled: PropTypes.bool,
56: * Provides context such as filled/focused/error/required for form inputs.
77: * For instance, only one input can be focused at the same time, the state shouldn't be shared.
86:    disabled = false,
88:    focused: visuallyFocused,
102:    disabled,
155:  const [focusedState, setFocused] = React.useState(false);
156:  if (disabled && focusedState) {
160:  const focused = visuallyFocused !== undefined && !disabled ? visuallyFocused : focusedState;
195:    disabled,
198:    focused,
261:   * If `true`, the label, input and helper text should be displayed in a disabled state.
264:  disabled: PropTypes.bool,
271:   * If `true`, the component is displayed in focused state.
273:  focused: PropTypes.bool,
36a9ed9567 Bump prettier from 2.2.1 to 2.3.0
71452ff004 [Autocomplete] Rename `getOptionSelected` to `isOptionEqualToValue` (#26173)
205258b56f [Autocomplete] Apply .Mui-focused instead of data-focus on the focused option (#26181)
d7e85c3d9d [Autocomplete] Fix missing 'createOption' in AutocompleteCloseReason type (#26197)
ac3506a076 [Autocomplete] Rename values of the reason argument (#26172)
47c8b0b950 [docs] Grammar correction in autocomplete API (#25910)
e0e959a13d [core] Enable trailing comma in TypeScript files (#25931)
b5ec1a02de [Autocomplete] Warn when the input didn't resolve in time (#25311)
3d0efb1660 [Autocomplete] Support readonly type for the options (#25155)
0375486c8b [Autocomplete] Fix the return type of AutocompleteGetTagProps (#24950)
82cb267723 [docs] Standardize some API descriptions (#24274)
8ffde9e212 [Autocomplete] Fix opton accessibility (#24213)
/testbed/docs/src/pages/components/autocomplete/autocomplete-ru.md:175:В случае, если вам нужно зафиксировать определенный тег (так что он не мог быть удалён через интерфейс), вы можете установить chips в состояние disabled.
/testbed/docs/src/pages/components/autocomplete/autocomplete.md:176:In the event that you need to lock certain tag so that they can't be removed in the interface, you can set the chips disabled.

~~~

**Assistant**

~~~
The hook never learns about `disabled`, and a disabled input never fires the `blur` that normally closes the popup. I'll write the tests first.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Autocomplete/Autocomplete.test.js",
 "old": "      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.hasClearIcon);\n      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);\n    });\n  });\n\n  describe('prop: disableClearable', () => {",
 "new": "      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.hasClearIcon);\n      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);\n    });\n\n    it('should close the popup when it becomes disabled', () => {\n      const handleClose = spy();\n      const { container, setProps } = render(\n        <Autocomplete\n          onClose={handleClose}\n          options={['one', 'two', 'three']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      const textbox = screen.getByRole('textbox');\n      act(() => {\n        textbox.focus();\n      });\n      fireEvent.keyDown(textbox, { key: 'ArrowDown' });\n      expect(screen.queryByRole('listbox')).not.to.equal(null);\n\n      setProps({ disabled: true });\n      expect(screen.queryByRole('listbox')).to.equal(null);\n      expect(container.querySelector(`.${classes.root}`)).not.to.have.class(classes.focused);\n      expect(handleClose.callCount).to.equal(1);\n      expect(handleClose.args[0][1]).to.equal('blur');\n\n      setProps({ disabled: false });\n      expect(screen.queryByRole('listbox')).to.equal(null);\n    });\n\n    it('should close the popup when the value of another Autocomplete it depends on is removed', () => {\n      function Test() {\n        const [value, setValue] = React.useState(['a']);\n        return (\n          <React.Fragment>\n            <Autocomplete\n              multiple\n              value={value}\n              onChange={(event, newValue) => setValue(newValue)}\n              options={['a', 'b']}\n              renderInput={(params) => <TextField {...params} label=\"first\" />}\n            />\n            <Autocomplete\n              multiple\n              disabled={value.length === 0}\n              options={['one', 'two']}\n              renderInput={(params) => <TextField {...params} label=\"second\" />}\n            />\n          </React.Fragment>\n        );\n      }\n      render(<Test />);\n      const [, second] = screen.getAllByRole('textbox');\n      act(() => {\n        second.focus();\n      });\n      fireEvent.mouseDown(second);\n      expect(screen.queryByRole('listbox')).not.to.equal(null);\n\n      fireEvent.click(screen.getByTestId('CancelIcon'));\n      expect(second).to.have.property('disabled', true);\n      expect(screen.queryByRole('listbox')).to.equal(null);\n    });\n\n    it('should close the \"No options\" popup when it becomes disabled', () => {\n      const { setProps } = render(\n        <Autocomplete options={[]} renderInput={(params) => <TextField {...params} />} />,\n      );\n      fireEvent.mouseDown(screen.getByRole('textbox'));\n      expect(screen.queryByText('No options')).not.to.equal(null);\n\n      setProps({ disabled: true });\n      expect(screen.queryByText('No options')).to.equal(null);\n    });\n\n    it('should request to be closed but stay open when `open` is controlled', () => {\n      const handleClose = spy();\n      const { setProps } = render(\n        <Autocomplete\n          open\n          onClose={handleClose}\n          options={['one', 'two', 'three']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      expect(handleClose.callCount).to.equal(0);\n\n      setProps({ disabled: true });\n      expect(handleClose.callCount).to.equal(1);\n      expect(screen.queryByRole('listbox')).not.to.equal(null);\n\n      setProps({ open: false });\n      expect(screen.queryByRole('listbox')).to.equal(null);\n      expect(handleClose.callCount).to.equal(1);\n    });\n\n    [false, true].forEach((freeSolo) => {\n      it(`should not change the value when it becomes disabled with autoSelect and freeSolo=${freeSolo}`, () => {\n        const handleChange = spy();\n        const { setProps } = render(\n          <Autocomplete\n            autoSelect\n            autoHighlight\n            freeSolo={freeSolo}\n            onChange={handleChange}\n            options={['one', 'two', 'three']}\n            renderInput={(params) => <TextField {...params} />}\n          />,\n        );\n        const textbox = screen.getByRole('textbox');\n        act(() => {\n          textbox.focus();\n        });\n        fireEvent.change(textbox, { target: { value: 't' } });\n        checkHighlightIs(screen.getByRole('listbox'), 'two');\n\n        setProps({ disabled: true });\n        expect(screen.queryByRole('listbox')).to.equal(null);\n        expect(handleChange.callCount).to.equal(0);\n        // same as `clearOnBlur`\n        expect(textbox.value).to.equal(freeSolo ? 't' : '');\n      });\n    });\n  });\n\n  describe('prop: disableClearable', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.test.js",
 "old": "  describe('createFilterOptions', () => {",
 "new": "  it('should close the popup when disabled', () => {\n    const Test = ({ disabled }) => {\n      const { popupOpen, getRootProps, getInputProps } = useAutocomplete({\n        disabled,\n        options: ['foo', 'bar'],\n      });\n\n      return (\n        <div {...getRootProps()} data-popup-open={popupOpen}>\n          <input {...getInputProps()} disabled={disabled} />\n        </div>\n      );\n    };\n\n    const { setProps } = render(<Test />);\n    fireEvent.mouseDown(screen.getByRole('textbox'));\n    expect(screen.getByRole('combobox')).to.have.attribute('data-popup-open', 'true');\n\n    setProps({ disabled: true });\n    expect(screen.getByRole('combobox')).to.have.attribute('data-popup-open', 'false');\n  });\n\n  describe('createFilterOptions', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.test.js",
 "old": "import { createClientRender, screen, ErrorBoundary } from",
 "new": "import { createClientRender, fireEvent, screen, ErrorBoundary } from"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Autocomplete/Autocomplete.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js 2>&1 | tail -150; grep -n \"useAutocomplete({\" -A2 packages/material-ui/src/Autocomplete/Autocomplete.js; sed -n 120,215p packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 124 (went idle without ending and was stopped), 130.9s
      at traceSync (test/utils/createClientRender.tsx:27:10)
      at clientRender (test/utils/createClientRender.tsx:282:38)
      at render (test/utils/createClientRender.tsx:418:12)
      at callback (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:298:7)
      at Proxy.matcher (test/utils/initMatchers.ts:514:11)
      at Proxy.toErrorDev (node_modules/chai/lib/chai/utils/addMethod.js:57:25)
      at Context.test (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:303:8)
      at processImmediate (node:internal/timers:466:21)"
      at VirtualConsole.<anonymous> (node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
      at VirtualConsole.emit (node:events:513:28)
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:70:28)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:3994:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:4056:31)
      at commitRootImpl (node_modules/react-dom/cjs/react-dom.development.js:23151:9)
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at commitRoot (node_modules/react-dom/cjs/react-dom.development.js:22990:3)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:22329:3)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21881:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:25482:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:26021:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:22431:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:26020:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:26103:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:101:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:22380:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
      at render (node_modules/@testing-library/react/dist/pure.js:97:26)
      at callback (test/utils/createClientRender.tsx:283:25)
      at traceSync (test/utils/createClientRender.tsx:27:10)
      at clientRender (test/utils/createClientRender.tsx:282:38)
      at render (test/utils/createClientRender.tsx:418:12)
      at callback (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:298:7)
      at Proxy.matcher (test/utils/initMatchers.ts:514:11)
      at Proxy.toErrorDev (node_modules/chai/lib/chai/utils/addMethod.js:57:25)
      at Context.test (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:303:8)
      at processImmediate (node:internal/timers:466:21)

  -  Expected #3 "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]" to be included in
  "Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:3994:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:4056:31)
      at flushPassiveEffectsImpl (node_modules/react-dom/cjs/react-dom.development.js:23574:9)
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushPassiveEffects (node_modules/react-dom/cjs/react-dom.development.js:23447:14)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:22269:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:11327:26
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushSyncCallbackQueueImpl (node_modules/react-dom/cjs/react-dom.development.js:11322:9)
      at flushSyncCallbackQueue (node_modules/react-dom/cjs/react-dom.development.js:11309:3)
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:22387:7)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
      at render (node_modules/@testing-library/react/dist/pure.js:97:26)
      at callback (test/utils/createClientRender.tsx:283:25)
      at traceSync (test/utils/createClientRender.tsx:27:10)
      at clientRender (test/utils/createClientRender.tsx:282:38)
      at render (test/utils/createClientRender.tsx:418:12)
      at callback (packages/material-ui/src
...[442 characters omitted]...
l-ui/src/useAutocomplete/useAutocomplete.js:286:24
      at setHighlightedIndex (packages/material-ui-utils/src/useEventCallback.ts:18:23)
      at /testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:400:7
      at changeHighlightedIndex (packages/material-ui-utils/src/useEventCallback.ts:18:23)
      at syncHighlightedIndex (packages/material-ui/src/useAutocomplete/useAutocomplete.js:430:7)
      at /testbed/packages/material-ui/src/useAutocomplete/useAutocomplete.js:515:5
      at invokePassiveEffectCreate (node_modules/react-dom/cjs/react-dom.development.js:23487:20)
      at HTMLUnknownElement.callCallback (node_modules/react-dom/cjs/react-dom.development.js:3945:14)
      at HTMLUnknownElement.callTheUserObjectsOperation (node_modules/jsdom/lib/jsdom/living/generated/EventListener.js:26:30)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:338:25)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:3994:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:4056:31)
      at flushPassiveEffectsImpl (node_modules/react-dom/cjs/react-dom.development.js:23574:9)
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushPassiveEffects (node_modules/react-dom/cjs/react-dom.development.js:23447:14)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:22269:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:11327:26
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushSyncCallbackQueueImpl (node_modules/react-dom/cjs/react-dom.development.js:11322:9)
      at flushSyncCallbackQueue (node_modules/react-dom/cjs/react-dom.development.js:11309:3)
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:22387:7)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
      at render (node_modules/@testing-library/react/dist/pure.js:97:26)
      at callback (test/utils/createClientRender.tsx:283:25)
      at traceSync (test/utils/createClientRender.tsx:27:10)
      at clientRender (test/utils/createClientRender.tsx:282:38)
      at render (test/utils/createClientRender.tsx:418:12)
      at callback (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:298:7)
      at Proxy.matcher (test/utils/initMatchers.ts:514:11)
      at Proxy.toErrorDev (node_modules/chai/lib/chai/utils/addMethod.js:57:25)
      at Context.test (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:303:8)
      at processImmediate (node:internal/timers:466:21)"
      at VirtualConsole.<anonymous> (node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
      at VirtualConsole.emit (node:events:513:28)
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:70:28)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:3994:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:4056:31)
      at flushPassiveEffectsImpl (node_modules/react-dom/cjs/react-dom.development.js:23574:9)
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushPassiveEffects (node_modules/react-dom/cjs/react-dom.development.js:23447:14)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:22269:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:11327:26
      at unstable_runWithPriority (node_modules/scheduler/cjs/scheduler.development.js:468:12)
      at runWithPriority$1 (node_modules/react-dom/cjs/react-dom.development.js:11276:10)
      at flushSyncCallbackQueueImpl (node_modules/react-dom/cjs/react-dom.development.js:11322:9)
      at flushSyncCallbackQueue (node_modules/react-dom/cjs/react-dom.development.js:11309:3)
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:22387:7)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
      at render (node_modules/@testing-library/react/dist/pure.js:97:26)
      at callback (test/utils/createClientRender.tsx:283:25)
      at traceSync (test/utils/createClientRender.tsx:27:10)
      at clientRender (test/utils/createClientRender.tsx:282:38)
      at render (test/utils/createClientRender.tsx:418:12)
      at callback (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:298:7)
      at Proxy.matcher (test/utils/initMatchers.ts:514:11)
      at Proxy.toErrorDev (node_modules/chai/lib/chai/utils/addMethod.js:57:25)
      at Context.test (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:303:8)
      at processImmediate (node:internal/timers:466:21)
      at Context.test (packages/material-ui/src/useAutocomplete/useAutocomplete.test.js:303:8)
      at processImmediate (node:internal/timers:466:21)



450:  } = useAutocomplete({ ...props, componentName: 'Autocomplete' });
451-
452-  const hasClearIcon = !disableClearable && !disabled && dirty;
  filterSelectedOptions?: boolean;
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   * @default false
   */
  freeSolo?: FreeSolo;
  /**
   * Used to determine the disabled state for a given option.
   *
   * @param {T} option The option to test.
   * @returns {boolean}
   */
  getOptionDisabled?: (option: T) => boolean;
  /**
   * Used to determine the string value for a given option.
   * It's used to fill the input (and the list box options if `renderOption` is not provided).
   *
   * @param {T} option
   * @returns {string}
   * @default (option) => option.label ?? option
   */
  getOptionLabel?: (option: T) => string;
  /**
   * Used to determine if the option represents the given value.
   * Uses strict equality by default.
   * ⚠️ Both arguments need to be handled, an option can only match with one value.
   *
   * @param {T} option The option to test.
   * @param {T} value The value to test against.
   * @returns {boolean}
   */
  isOptionEqualToValue?: (option: T, value: T) => boolean;
  /**
   * If provided, the options will be grouped under the returned string.
   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
   *
   * @param {T} options The options to group.
   * @returns {string}
   */
  groupBy?: (option: T) => string;
  /**
   * If `true`, the component handles the "Home" and "End" keys when the popup is open.
   * It should move focus to the first option and last option, respectively.
   * @default !props.freeSolo
   */
  handleHomeEndKeys?: boolean;
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide an id it will fall back to a randomly generated one.
   */
  id?: string;
  /**
   * If `true`, the highlight can move to the input.
   * @default false
   */
  includeInputInList?: boolean;
  /**
   * The input value.
   */
  inputValue?: string;
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   * @param {string} reason Can be: `"toggleInput"`, `"escape"`, `"selectOption"`, `"removeOption"`, `"blur"`.
   */
  onClose?: (event: React.SyntheticEvent, reason: AutocompleteCloseReason) => void;
  /**
   * Callback fired when the input value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {string} value The new value of the text input.
   * @param {string} reason Can be: `"input"` (user input), `"reset"` (programmatic change), `"clear"`.
   */
  onInputChange?: (
    event: React.SyntheticEvent,
    value: string,
    reason: AutocompleteInputChangeReason,
  ) => void;
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen?: (event: React.SyntheticEvent) => void;
  /**
   * Callback fired when the highlight option changes.
   *
   * @param {object} event The event source of the callback.
   * @param {T} option The highlighted option.
   * @param {string} reason Can be: `"keyboard"`, `"auto"`, `"mouse"`.
   */
  onHighlightChange?: (
    event: React.SyntheticEvent,

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The output is flooded by a Node-version message mismatch in the ErrorBoundary test, so I'll summarise the runs and use `--exit`. The failures I need are easier to read that way.
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit --reporter json packages/material-ui/src/Autocomplete/Autocomplete.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js > /tmp/before.json 2>/tmp/err; node -e '\nconst s=require(\"fs\").readFileSync(\"/tmp/before.json\",\"utf8\");const r=JSON.parse(s.slice(s.indexOf(\"{\\n  \\\"stats\\\"\")));console.log(r.stats.passes,r.stats.failures);r.failures.forEach(f=>console.log(\"-\",f.fullTitle,\"|\",f.err.message.slice(0,150)))'",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 12.3s
111 8
- <Autocomplete /> prop: disabled should close the popup when it becomes disabled | expected <ul class="MuiAutocomplete-listbox emotion-client-render-b7k0tb-MuiAutocomplete-listbox" role="listbox" id="mui-924912676-listbox" aria-label
- <Autocomplete /> prop: disabled should close the popup when the value of another Autocomplete it depends on is removed | expected <ul class="MuiAutocomplete-listbox emotion-client-render-b7k0tb-MuiAutocomplete-listbox" role="listbox" id="mui-282677763-listbox" aria-label
- <Autocomplete /> prop: disabled should close the "No options" popup when it becomes disabled | expected <div class="MuiAutocomplete-noOptions emotion-client-render-6wwd73-MuiAutocomplete-noOptions" role="presentation">No options</div> to equal n
- <Autocomplete /> prop: disabled should request to be closed but stay open when `open` is controlled | expected 0 to equal 1
- <Autocomplete /> prop: disabled should not change the value when it becomes disabled with autoSelect and freeSolo=false | expected <ul class="MuiAutocomplete-listbox emotion-client-render-b7k0tb-MuiAutocomplete-listbox" role="listbox" id="mui-402883472-listbox" aria-label
- <Autocomplete /> prop: disabled should not change the value when it becomes disabled with autoSelect and freeSolo=true | expected <ul class="MuiAutocomplete-listbox emotion-client-render-b7k0tb-MuiAutocomplete-listbox" role="listbox" id="mui-605090313-listbox" aria-label
- useAutocomplete should close the popup when disabled | expected div[role="combobox"][aria-expanded="true"][data-popup-open="true"][aria-owns="mui-610782418-listbox"] to have an attribute 'data-popup-open'
- useAutocomplete should warn if the input is not binded | Recorded unexpected console.error calls:

  - Expected #1 "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]" to be include

~~~

**Assistant**

~~~
All seven new tests fail for the issue's reason. The eighth failure was there before: Node words a TypeError differently from what the test expects. Now the fix.
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.js",
 "old": "    disableCloseOnSelect = false,\n    disabledItemsFocusable = false,",
 "new": "    disableCloseOnSelect = false,\n    disabled: disabledProp = false,\n    disabledItemsFocusable = false,"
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
 "old": "  const handleInputChange = (event) => {",
 "new": "  const handleDisabled = useEventCallback(() => {\n    if (focused) {\n      setFocused(false);\n      firstFocus.current = true;\n      ignoreFocus.current = false;\n\n      // Unlike a blur, don't apply `autoSelect`: it's not a user interaction, the value shouldn't change.\n      if (clearOnBlur) {\n        resetInputValue(null, value);\n      }\n    }\n\n    handleClose(null, 'blur');\n  });\n\n  // The blur event won't fire when the disabled state is set on a focused input.\n  // We need to leave the focused state and close the popup manually.\n  React.useEffect(() => {\n    if (disabledProp && (focused || open)) {\n      handleDisabled();\n    }\n  }, [disabledProp, focused, open, handleDisabled]);\n\n  const handleInputChange = (event) => {"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.js (1 replacement(s)).
~~~

#### 14. bash

~~~
cd /testbed/packages/material-ui; grep -n "disableCloseOnSelect\|disabledItemsFocusable" -B5 -A6 src/useAutocomplete/useAutocomplete.d.ts; sed -n 60,100p src/Autocomplete/Autocomplete.d.ts; cat package.json | grep '"typescript"'; grep -n '"docs:api\|"proptypes' ../../package.json
~~~

**Result 14**

~~~
exit code 0, 0.2s
92-  disableClearable?: DisableClearable;
93-  /**
94-   * If `true`, the popup won't close when a value is selected.
95-   * @default false
96-   */
97:  disableCloseOnSelect?: boolean;
98-  /**
99-   * If `true`, will allow focus on disabled items.
100-   * @default false
101-   */
102:  disabledItemsFocusable?: boolean;
103-  /**
104-   * If `true`, the list box in the popup will not wrap focus.
105-   * @default false
106-   */
107-  disableListWrap?: boolean;
108-  /**
export interface AutocompletePropsSizeOverrides {}

export interface AutocompleteProps<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
  ChipComponent extends React.ElementType = ChipTypeMap['defaultComponent'],
> extends UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>,
    StandardProps<React.HTMLAttributes<HTMLDivElement>, 'defaultValue' | 'onChange' | 'children'> {
  /**
   * Props applied to the [`Chip`](/api/chip/) element.
   */
  ChipProps?: ChipProps<ChipComponent>;
  /**
   * Override or extend the styles applied to the component.
   */
  classes?: Partial<AutocompleteClasses>;
  /**
   * The icon to display in place of the default clear icon.
   * @default <ClearIcon fontSize="small" />
   */
  clearIcon?: React.ReactNode;
  /**
   * Override the default text for the *clear* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default 'Clear'
   */
  clearText?: string;
  /**
   * Override the default text for the *close popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default 'Close'
   */
  closeText?: string;
  /**
   * The props used for each slot inside.
   * @default {}
   */
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
5:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
15:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
16:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src --apiPagesManifestPath ./docs/src/pagesApi.js",

~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts",
 "old": "  disableCloseOnSelect?: boolean;\n",
 "new": "  disableCloseOnSelect?: boolean;\n  /**\n   * If `true`, the component is disabled.\n   * @default false\n   */\n  disabled?: boolean;\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/useAutocomplete/useAutocomplete.d.ts (1 replacement(s)).
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; cat packages/material-ui/src/useAutocomplete/useAutocomplete.spec.ts | tail -30; NODE_ENV=test npx mocha --exit --reporter json packages/material-ui/src/Autocomplete/Autocomplete.test.js packages/material-ui/src/useAutocomplete/useAutocomplete.test.js > /tmp/after.json 2>/tmp/err; node -e '\nconst s=require(\"fs\").readFileSync(\"/tmp/after.json\",\"utf8\");const r=JSON.parse(s.slice(s.indexOf(\"{\\n  \\\"stats\\\"\")));console.log(r.stats.passes,r.stats.failures);r.failures.forEach(f=>console.log(\"-\",f.fullTitle,\"|\",f.err.message.slice(0,600)))'\nnpx eslint --ext .js,.ts packages/material-ui/src/useAutocomplete packages/material-ui/src/Autocomplete; npx prettier --check packages/material-ui/src/{useAutocomplete,Autocomplete}/*",
 "timeout_s": 300
}
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed/packages/material-ui; (while sleep 20; do echo .; done) & P=$!; timeout 800 npx tsc -p tsconfig.json --noEmit 2>&1 | tail -20; echo \"tsc ${PIPESTATUS[0]}\"; kill $P",
 "timeout_s": 900
}
~~~

**Result 16**

~~~
exit code 0, 23.6s
    },
  });

  // Free solo
  useAutocomplete({
    options: persons,
    onChange(event, value) {
      expectType<string | Person | null, typeof value>(value);
    },
    freeSolo: true,
  });

  useAutocomplete({
    options: persons,
    disableClearable: true,
    onChange(event, value) {
      expectType<string | Person, typeof value>(value);
    },
    freeSolo: true,
  });

  useAutocomplete({
    options: persons,
    multiple: true,
    onChange(event, value) {
      expectType<Array<string | Person>, typeof value>(value);
    },
    freeSolo: true,
  });
}
118 1
- useAutocomplete should warn if the input is not binded | Recorded unexpected console.error calls:

  - Expected #1 "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]" to be included in
"Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElement
Checking formatting...
All matched files use Prettier code style!

~~~

**Result 17**

~~~
exit code 0, 24.0s
.
../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/sinon/index.d.ts(1445,53): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
../../node_modules/@types/sinon/index.d.ts(1574,67): error TS2694: Namespace '"/testbed/node_modules/@sinonjs/fake-timers/types/fake-timers-src"' has no exported member 'FakeTimerInstallOpts'.
tsc 2

~~~

**Assistant**

~~~
An open Autocomplete now closes its popup as soon as it becomes disabled, and the popup stays closed when the component is re-enabled.

**Cause:** the popup normally closes on the input's `blur` event, but browsers don't fire `blur` when a focused input becomes disabled. `useAutocomplete`, which controls the popup, also ignored the `disabled` prop.

**Fix, in `useAutocomplete.js` and `useAutocomplete.d.ts`:**
- The `useAutocomplete` hook now accepts `disabled` (default `false`), and `Autocomplete` already passes it through.
- When `disabled` is set while the popup is open or the input is focused, the hook does what a blur would do. It drops the focused state, applies `clearOnBlur`, closes the popup and calls `onClose` with reason `'blur'`.

**Behaviour to know about:**
- **`autoSelect`:** the highlighted option is not selected when the component becomes disabled, because the user didn't choose it.
- **Controlled `open`:** `onClose` is called, but the popup stays open until the parent changes `open`.
- **`onClose` event argument:** it is `null` in this case, since no DOM event caused the close.
- **Using the hook directly:** `disabled` closes the popup, but you still need to set `disabled` on your own input.

**Tests:** I added seven, and all failed before the fix and pass now. They cover the issue's two-field scenario, the "No options" popup, controlled `open`, `autoSelect` with and without `freeSolo`, and the hook on its own.

In the two Autocomplete test files, 118 tests pass and 1 fails. That one, "should warn if the input is not binded", failed before the fix too, because this Node version words the expected error differently.

ESLint and Prettier are clean. Type-checking the package reports errors only in `node_modules` type definitions, none in the project's own files.
~~~

Session completed.
