# mui__material-ui-28190

Local evaluation result: resolved.

Submitted patch SHA-256: `a610edd1feb4a05c209dc8c880bca8f169eb700c4ba64d9a87ef9f30e1a65f73`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; F=$(git ls-files | grep -i useautocomplete); echo "$F"; git log --oneline -8 -- $F; grep -n "clearOnBlur\|freeSolo\|resetInputValue" -r packages/*/src docs/src/pages/components/autocomplete docs/pages/api-docs/autocomplete.json docs/translations/api-docs/autocomplete/autocomplete.json | grep -v "\.js:.*test" | head -120
~~~

**Result 1**

~~~
exit code 0, 0.3s
575b9535c6 [core] Prepare for v5 stable release (#28240)
c494c7f8a4 [core] Mark lines that needs to be changed with a major release (#28238)
a2fed75ecb [docs] Fix DataGrid demo console warning in Table docs (#28235)
docs/src/pages/components/autocomplete/UseAutocomplete.js
docs/src/pages/components/autocomplete/UseAutocomplete.tsx
docs/src/pages/components/autocomplete/UseAutocomplete.tsx.preview
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.spec.ts
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js
packages/mui-lab/src/useAutocomplete/index.d.ts
packages/mui-lab/src/useAutocomplete/index.js
packages/mui-material/src/useAutocomplete/index.d.ts
packages/mui-material/src/useAutocomplete/index.js
packages/mui-material/src/useAutocomplete/useAutocomplete.d.ts
packages/mui-material/src/useAutocomplete/useAutocomplete.js
4d3d56fb8f [core] Ensure code preview is valid JavaScript (#28215)
49b3469442 [core] Rename directories to match the new package names (#28185)
0979e6a54b [core] Rename packages (#28049)
3c4d70eacd [core] Remove file-wide disables of `no-use-before-define` (#27984)
35ab090c2d [Autocomplete] Move useAutocomplete to the Unstyled package (#27485)
97ca47a112 [core] Rename `experimentalStyled` to `styled` (#26558)
48c53d1b65 [docs] Migrate Autocomplete demos  (#26127)
14a4289c34 [core] Remove `createStyles` from `@material-ui/core` (#26018)
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.spec.ts:146:    freeSolo: true,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.spec.ts:155:    freeSolo: true,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.spec.ts:164:    freeSolo: true,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:76:    clearOnBlur = !props.freeSolo,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:86:    freeSolo = false,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:91:    handleHomeEndKeys = !props.freeSolo,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:104:    selectOnFocus = !props.freeSolo,
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:153:  const resetInputValue = React.useCallback(
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:188:    resetInputValue(null, value);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:189:  }, [value, resetInputValue, focused, prevValue]);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:230:    if (value !== null && !freeSolo && options.length > 0) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:599:      } else if (origin !== 'freeSolo') {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:605:    resetInputValue(event, newValue);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:787:          } else if (freeSolo && inputValue !== '' && inputValueIsSelectedValue === false) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:792:            selectNewValue(event, inputValue, 'createOption', 'freeSolo');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:849:    } else if (autoSelect && freeSolo && inputValue !== '') {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:850:      selectNewValue(event, inputValue, 'blur', 'freeSolo');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:851:    } else if (clearOnBlur) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:852:      resetInputValue(event, value);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:942:  let dirty = freeSolo && inputValue.length > 0;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts:78:   * @default !props.freeSolo
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts:80:  clearOnBlur?: boolean;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts:127:  freeSolo?: FreeSolo;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts:165:   * @default !props.freeSolo
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts:237:   * @default !props.freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.js:358:    clearOnBlur = !props.freeSolo,
packages/mui-material/src/Autocomplete/Autocomplete.js:373:    freeSolo = false,
packages/mui-material/src/Autocomplete/Autocomplete.js:380:    handleHomeEndKeys = !props.freeSolo,
packages/mui-material/src/Autocomplete/Autocomplete.js:407:    selectOnFocus = !props.freeSolo,
packages/mui-material/src/Autocomplete/Autocomplete.js:436:  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;
packages/mui-material/src/Autocomplete/Autocomplete.js:592:            {groupedOptions.length === 0 && !freeSolo && !loading ? (
packages/mui-material/src/Autocomplete/Autocomplete.js:690:   * @default !props.freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.js:692:  clearOnBlur: PropTypes.bool,
packages/mui-material/src/Autocomplete/Autocomplete.js:784:  freeSolo: PropTypes.bool,
packages/mui-material/src/Autocomplete/Autocomplete.js:825:   * @default !props.freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.js:1001:   * @default !props.freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:116:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:131:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:344:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:390:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
packages/mui-material/src/Autocomplete/Autocomplete.test.js:395:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1227:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1726:  describe('prop: freeSolo', () => {
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1732:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1761:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1783:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.test.js:1810:          freeSolo
packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx:59:  freeSolo
docs/src/pages/components/autocomplete/Tags.js:45:        freeSolo
docs/src/pages/components/autocomplete/Tags.js:55:            label="freeSolo"
docs/src/pages/components/autocomplete/autocomplete-pt.md:77:Coloque `freeSolo` como true para que o campo de texto contenha qualquer valor aleatório.
docs/src/pages/components/autocomplete/autocomplete-pt.md:90:- `clearOnBlur` para ajudar o usuário a digitar um novo valor.
docs/src/pages/components/autocomplete/Playground.js:138:        clearOnBlur
docs/src/pages/components/autocomplete/Playground.js:140:          <TextField {...params} label="clearOnBlur" variant="standard" />
docs/src/pages/components/autocomplete/autocomplete-ja.md:78:`freeSolo`をtureにすることで、テキストボックスに任意の値を含むことができます。
docs/src/pages/components/autocomplete/autocomplete-ja.md:91:- `clearOnBlur` でユーザーが新しい値を入力できるようにする。
docs/src/pages/components/autocomplete/autocomplete-fr.md:78:Définissez `freeSolo` à true pour que le textbox puisse contenir n'importe quelle valeur arbitraire.
docs/src/pages/components/autocomplete/autocomplete-fr.md:91:- `clearOnBlur` pour aider l'utilisateur à entrer une nouvelle valeur.
docs/src/pages/components/autocomplete/FreeSoloCreateOption.js:43:      clearOnBlur
docs/src/pages/components/autocomplete/FreeSoloCreateOption.js:61:      freeSolo
docs/src/pages/components/autocomplete/FreeSoloCreateOption.tsx:43:      clearOnBlur
docs/src/pages/components/autocomplete/FreeSoloCreateOption.tsx:61:      freeSolo
docs/src/pages/components/autocomplete/autocomplete.md:77:Set `freeSolo` to true so the textbox can contain any arbitrary value.
docs/src/pages/components/autocomplete/autocomplete.md:90:- `clearOnBlur` to helps the user to enter a new value.
docs/src/pages/components/autocomplete/autocomplete-de.md:78:Set `freeSolo` to true so the textbox can contain any arbitrary value.
docs/src/pages/components/autocomplete/autocomplete-de.md:91:- `clearOnBlur` to helps the user to enter a new value.
docs/src/pages/components/autocomplete/autocomplete-es.md:78:Setear `freeSolo` a true, para que el cuadro de texto pueda contener cualquier valor arbitrario.
docs/src/pages/components/autocomplete/autocomplete-es.md:91:- `clearOnBlur` que ayuda a que el usuario introduzca un nuevo valor.
docs/src/pages/components/autocomplete/autocomplete-zh.md:77:当将 `freeSolo` 设置为 true 时，用户可以文本框中输入任意值。
docs/src/pages/components/autocomplete/autocomplete-zh.md:90:- `clearOnBlur` 帮助用户输入一个新的值。
docs/src/pages/components/autocomplete/Playground.tsx:136:        clearOnBlur
docs/src/pages/components/autocomplete/Playground.tsx:138:          <TextField {...params} label="clearOnBlur" variant="standard" />
docs/src/pages/components/autocomplete/FreeSoloCreateOptionDialog.tsx:88:        clearOnBlur
docs/src/pages/components/autocomplete/FreeSoloCreateOptionDialog.tsx:92:        freeSolo
docs/src/pages/components/autocomplete/autocomplete-ru.md:78:Установите для `freeSolo` значение true, чтобы текстовое поле могло содержать любое произвольное значение.
docs/src/pages/components/autocomplete/autocomplete-ru.md:91:- `clearOnBlur` to helps the user to enter a new value.
docs/src/pages/components/autocomplete/Tags.tsx:45:        freeSolo
docs/src/pages/components/autocomplete/Tags.tsx:55:            label="freeSolo"
docs/src/pages/components/autocomplete/FreeSolo.tsx:11:        freeSolo
docs/src/pages/components/autocomplete/FreeSolo.tsx:13:        renderInput={(params) => <TextField {...params} label="freeSolo" />}
docs/src/pages/components/autocomplete/FreeSolo.tsx:16:        freeSolo
docs/src/pages/components/autocomplete/FreeSoloCreateOptionDialog.js:90:        clearOnBlur
docs/src/pages/components/autocomplete/FreeSoloCreateOptionDialog.js:94:        freeSolo
docs/src/pages/components/autocomplete/FreeSolo.js:11:        freeSolo
docs/src/pages/components/autocomplete/FreeSolo.js:13:        renderInput={(params) => <TextField {...params} label="freeSolo" />}
docs/src/pages/components/autocomplete/FreeSolo.js:16:        freeSolo
docs/pages/api-docs/autocomplete.json:18:    "clearOnBlur": { "type": { "name": "bool" }, "default": "!props.freeSolo" },
docs/pages/api-docs/autocomplete.json:39:    "freeSolo": { "type": { "name": "bool" } },
docs/pages/api-docs/autocomplete.json:48:    "handleHomeEndKeys": { "type": { "name": "bool" }, "default": "!props.freeSolo" },
docs/pages/api-docs/autocomplete.json:74:    "selectOnFocus": { "type": { "name": "bool" }, "default": "!props.freeSolo" },
docs/translations/api-docs/autocomplete/autocomplete.json:11:    "clearOnBlur": "If <code>true</code>, the input&#39;s text is cleared on blur if no value is selected.<br>Set to <code>true</code> if you want to help the user enter a new value. Set to <code>false</code> if you want to help the user resume his search.",
docs/translations/api-docs/autocomplete/autocomplete.json:26:    "freeSolo": "If <code>true</code>, the Autocomplete is free solo, meaning that the user input is not bound to provided options.",

~~~

#### 2. bash

~~~
cd /testbed; f=$(git ls-files | grep -i "useautocomplete.js$"); sed -n 60,330p $f; grep -n "handleBlur = " -A35 $f
~~~

**Result 2**

~~~
exit code 0, 0.2s
            <li {...getOptionProps({ option, index })}>{option.title}</li>
          ))}
        </Listbox>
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
    title: 'Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb',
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
/* eslint-disable no-constant-condition */
import * as React from 'react';
import {
  unstable_setRef as setRef,
  unstable_useEventCallback as useEventCallback,
  unstable_useControlled as useControlled,
  unstable_useId as useId,
} from '@mui/utils';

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
    disabled: disabledProp,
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
    isOptionEqualToValue = (option, value) => option === value,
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
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:833:  const handleBlur = (event) => {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-834-    // Ignore the event when using the scrollbar with IE11
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-835-    if (
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-836-      listboxRef.current !== null &&
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-837-      listboxRef.current.parentElement.contains(document.activeElement)
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-838-    ) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-839-      inputRef.current.focus();
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-840-      return;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-841-    }
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-842-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-843-    setFocused(false);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-844-    firstFocus.current = true;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-845-    ignoreFocus.current = false;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-846-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-847-    if (autoSelect && highlightedIndexRef.current !== -1 && popupOpen) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-848-      selectNewValue(event, filteredOptions[highlightedIndexRef.current], 'blur');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-849-    } else if (autoSelect && freeSolo && inputValue !== '') {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-850-      selectNewValue(event, inputValue, 'blur', 'freeSolo');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-851-    } else if (clearOnBlur) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-852-      resetInputValue(event, value);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-853-    }
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-854-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-855-    handleClose(event, 'blur');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-856-  };
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-857-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-858-  const handleInputChange = (event) => {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-859-    const newValue = event.target.value;
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-860-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-861-    if (inputValue !== newValue) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-862-      setInputValueState(newValue);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-863-      setInputPristine(false);
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-864-
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-865-      if (onInputChange) {
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-866-        onInputChange(event, newValue, 'input');
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-867-      }
packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js-868-    }

~~~

#### 3. bash

~~~
cd /testbed; sed -n 120,232p packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js; sed -n 535,625p packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js; git log --oneline -S'[value, resetInputValue, focused' | cat; git log -S'[value, resetInputValue, focused' -p --stat --format='%h %s' -- '*seAutocomplete.js' '*Autocomplete.test.js' | grep -v "^ " | head -150
~~~

#### 4. bash

~~~
cd /testbed; cat packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js | tail -90; grep -n "describe(\|  it(" packages/mui-material/src/Autocomplete/Autocomplete.test.js; sed -n 1,110p packages/mui-material/src/Autocomplete/Autocomplete.test.js; sed -n 1720,1840p packages/mui-material/src/Autocomplete/Autocomplete.test.js; grep -n '"test\|"typescript' package.json
~~~

#### 5. bash

~~~
cd /testbed; grep -n "clearOnBlur\|onInputChange\|'reset'\|prop: inputValue\|controlled input" -A28 packages/mui-material/src/Autocomplete/Autocomplete.test.js | sed -n 1,330p; cat docs/src/pages/components/autocomplete/FreeSolo.tsx | head -35
~~~

**Result 3**

~~~
exit code 0, 5.8s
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

  const resetInputValue = React.useCallback(
    (event, newValue) => {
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
    },
    [getOptionLabel, inputValue, multiple, onInputChange, setInputValueState],
  );

  const prevValue = React.useRef();

  React.useEffect(() => {
    const valueChange = value !== prevValue.current;
    prevValue.current = value;

    if (focused && !valueChange) {
      return;
    }

    resetInputValue(null, value);
  }, [value, resetInputValue, focused, prevValue]);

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
              (value2) => value2 !== null && isOptionEqualToValue(option, value2),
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

  const listboxAvailable = open && filteredOptions.length > 0;

  if (process.env.NODE_ENV !== 'production') {
    if (value !== null && !freeSolo && options.length > 0) {
      const missingValue = (multiple ? value : [value]).filter(
        (value2) => !options.some((option) => isOptionEqualToValue(option, value2)),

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

  const selectNewValue = (event, option, reasonProp = 'selectOption', origin = 'options') => {
    let reason = reasonProp;
    let newValue = option;

    if (multiple) {
      newValue = Array.isArray(value) ? value.slice() : [];

      if (process.env.NODE_ENV !== 'production') {
        const matches = newValue.filter((val) => isOptionEqualToValue(option, val));

        if (matches.length > 1) {
          console.error(
            [
              `Material-UI: The \`isOptionEqualToValue\` method of ${componentName} do not handle the arguments correctly.`,
              `The component expects a single value to match a given option but found ${matches.length} matches.`,
            ].join('\n'),
          );
        }
      }

      const itemIndex = findIndex(newValue, (valueItem) => isOptionEqualToValue(option, valueItem));

      if (itemIndex === -1) {
        newValue.push(option);
      } else if (origin !== 'freeSolo') {
        newValue.splice(itemIndex, 1);
        reason = 'removeOption';
      }
    }

    resetInputValue(event, newValue);

    handleValue(event, newValue, reason, { option });
    if (!disableCloseOnSelect && !event.ctrlKey && !event.metaKey) {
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

37e8bac07c [Autocomplete] Update input value when the input changes (#27313)
warning: exhaustive rename detection was skipped due to too many files.
warning: you may want to set your diff.renameLimit variable to at least 8891 and retry the command.
37e8bac07c [Autocomplete] Update input value when the input changes (#27313)
---

diff --git a/packages/material-ui/src/useAutocomplete/useAutocomplete.js b/packages/material-ui/src/useAutocomplete/useAutocomplete.js
index 5872492447..e007568ff8 100644
--- a/packages/material-ui/src/useAutocomplete/useAutocomplete.js
+++ b/packages/material-ui/src/useAutocomplete/useAutocomplete.js
@@ -145,31 +145,43 @@ export default function useAutocomplete(props) {
-  const resetInputValue = useEventCallback((event, newValue) => {
-    let newInputValue;
-    if (multiple) {
-      newInputValue = '';
-    } else if (newValue == null) {
-      newInputValue = '';
-    } else {
-      const optionLabel = getOptionLabel(newValue);
-      newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
-    }
+  const resetInputValue = React.useCallback(
+    (event, newValue) => {
+      let newInputValue;
+      if (multiple) {
+        newInputValue = '';
+      } else if (newValue == null) {
+        newInputValue = '';
+      } else {
+        const optionLabel = getOptionLabel(newValue);
+        newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
+      }
-    if (inputValue === newInputValue) {
-      return;
-    }
+      if (inputValue === newInputValue) {
+        return;
+      }
-    setInputValueState(newInputValue);
+      setInputValueState(newInputValue);
-    if (onInputChange) {
-      onInputChange(event, newInputValue, 'reset');
-    }
-  });
+      if (onInputChange) {
+        onInputChange(event, newInputValue, 'reset');
+      }
+    },
+    [getOptionLabel, inputValue, multiple, onInputChange, setInputValueState],
+  );
+
+  const prevValue = React.useRef();
+    const valueChange = value !== prevValue.current;
+    prevValue.current = value;
+
+    if (focused && !valueChange) {
+      return;
+    }
+
-  }, [value, resetInputValue]);
+  }, [value, resetInputValue, focused, prevValue]);

~~~

**Result 4**

~~~
exit code 0, 0.2s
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

  it('should warn if the input is not binded', function test() {
    // TODO is this fixed?
    if (!/jsdom/.test(window.navigator.userAgent)) {
      // can't catch render errors in the browser for unknown reason
      // tried try-catch + error boundary + window onError preventDefault
      this.skip();
    }

    const Test = (props) => {
      const { options } = props;
      const {
        groupedOptions,
        getRootProps,
        getInputLabelProps,
        // getInputProps,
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

    const devErrorMessages = [
      "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
      'Material-UI: Unable to find the input element.',
      "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
      // strict effects runs effects twice
      React.version.startsWith('18') && 'Material-UI: Unable to find the input element.',
      React.version.startsWith('18') &&
        "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
      'The above error occurred in the <ul> component',
      React.version.startsWith('16') && 'The above error occurred in the <ul> component',
      'The above error occurred in the <Test> component',
      // strict effects runs effects twice
      React.version.startsWith('18') && 'The above error occurred in the <Test> component',
      React.version.startsWith('16') && 'The above error occurred in the <Test> component',
    ];

    expect(() => {
      render(
        <ErrorBoundary>
          <Test options={['foo', 'bar']} />
        </ErrorBoundary>,
      );
    }).toErrorDev(devErrorMessages);
  });
});
36:describe('<Autocomplete />', () => {
55:  it('should be customizable in the theme', () => {
78:  describe('combobox', () => {
79:    it('should clear the input when blur', () => {
98:    it('should apply the icon classes', () => {
111:  describe('prop: loading', () => {
112:    it('should show a loading message when open', () => {
126:  describe('prop: autoHighlight', () => {
127:    it('should set the focus on the first item', () => {
145:    it('should keep the highlight on the first item', () => {
162:    it('should set the focus on the first item when possible', () => {
183:    it('should set the highlight on selected item when dropdown is expanded', () => {
198:    it('should keep the current highlight if possible', () => {
218:    it('should work with filterSelectedOptions too', () => {
242:  describe('highlight synchronisation', () => {
243:    it('should not update the highlight when multiple open and value change', () => {
262:  describe('prop: limitTags', () => {
263:    it('show all items on focus', () => {
288:    it('show 0 item on close when set 0 to limitTags', () => {
314:  describe('prop: filterSelectedOptions', () => {
315:    it('when the last item is selected, highlights the new last item', () => {
338:  describe('prop: autoSelect', () => {
339:    it('should not clear on blur when value does not match any option', () => {
364:    it('should add new value when autoSelect & multiple on blur', () => {
390:    it('should add new value when autoSelect & multiple & freeSolo on blur', () => {
413:  describe('prop: multiple', () => {
414:    it('should not crash', () => {
432:    it('should remove the last option', () => {
449:    it('navigates between different tags', () => {
476:    it('should not crash if a tag is missing', () => {
505:    it('has no textbox value', () => {
518:    it('should fail validation if a required field has no value', function test() {
542:    it('should fail validation if a required field has a value', function test() {
569:  it('should trigger a form expectedly', () => {
618:  describe('prop: getOptionDisabled', () => {
619:    it('should prevent the disabled option to trigger actions but allow focus with disabledItemsFocusable', () => {
664:  describe('WAI-ARIA conforming markup', () => {
734:    it('should add and remove aria-activedescendant', () => {
757:  describe('when popup closed', () => {
758:    it('opens when the textbox is focused when `openOnFocus`', () => {
772:    it('does not open on clear', () => {
794:      it(`opens on ${key} when focus is on the textbox and \`openOnFocus\` without moving focus`, () => {
815:    it('does not clear the textbox on Escape', () => {
833:  describe('prop: clearOnEscape', () => {
834:    it('should clear on escape', () => {
853:  describe('when popup open', () => {
854:    it('closes the popup if Escape is pressed ', () => {
869:    it('does not close the popup when option selected if Control is pressed', () => {
885:    it('does not close the popup when option selected if Meta is pressed', () => {
901:    it('moves focus to the first option on ArrowDown', () => {
917:    it('moves focus to the last option on ArrowUp', () => {
934:    it('should ignore keydown event until the IME is confirmed', function test() {
957:  describe('prop: o
...[5104 characters omitted]...
() => {
2177:    it('should support mouse event', () => {
2204:    it('should pass to onHighlightChange the correct value after filtering', () => {
2226:    it('should reset the highlight when the options change', () => {
2247:  it('should filter options when new input value matches option', () => {
2278:  it('should prevent the default event handlers', () => {
import * as React from 'react';
import PropTypes from 'prop-types';
import { expect } from 'chai';
import {
  describeConformance,
  act,
  createClientRender,
  fireEvent,
  screen,
  strictModeDoubleLoggingSupressed,
} from 'test/utils';
import { spy } from 'sinon';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import TextField from '@mui/material/TextField';
import Chip from '@mui/material/Chip';
import Autocomplete, {
  autocompleteClasses as classes,
  createFilterOptions,
} from '@mui/material/Autocomplete';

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

  describeConformance(
    <Autocomplete options={[]} renderInput={(params) => <TextField {...params} />} />,
    () => ({
      classes,
      inheritComponent: 'div',
      render,
      muiName: 'MuiAutocomplete',
      testVariantProps: { variant: 'foo' },
      testDeepOverrides: { slotName: 'endAdornment', slotClassName: classes.endAdornment },
      testStateOverrides: { prop: 'fullWidth', value: true, styleKey: 'fullWidth' },
      refInstanceof: window.HTMLDivElement,
      testComponentPropWith: 'div',
      skip: ['componentProp', 'componentsProp'],
    }),
  );

  it('should be customizable in the theme', () => {
    const theme = createTheme({
      components: {
        MuiAutocomplete: {
          styleOverrides: {
            paper: {
              mixBlendMode: 'darken',
            },
          },
        },
      },
    });

    render(
      <ThemeProvider theme={theme}>
        <Autocomplete options={[]} open renderInput={(params) => <TextField {...params} />} />
      </ThemeProvider>,
    );
    expect(document.querySelector(`.${classes.paper}`)).to.toHaveComputedStyle({
      mixBlendMode: 'darken',
    });
  });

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
    });

    it('should apply the icon classes', () => {
      const { container } = render(
        <Autocomplete
          value="one"
          options={['one', 'two', 'three']}
          renderInput={(params) => <TextField {...params} />}
        />,
      );
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasClearIcon);
      expect(container.querySelector(`.${classes.root}`)).to.have.class(classes.hasPopupIcon);
    });
  });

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
          freeSolo
          onChange={handleChange}
          open
          options={options}
          getOptionLabel={(option) => option.name}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal(options[0]);

      fireEvent.keyDown(textbox, { key: 'Enter' });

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
          renderInput={(params) => <TextField {...params} autoFocus />}
          multiple
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.change(textbox, { target: { value: 'three' } });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(container.querySelectorAll('[class*="MuiChip-root"]')).to.have.length(3);

      fireEvent.change(textbox, { target: { value: 'three' } });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(container.querySelectorAll('[class*="MuiChip-root"]')).to.have.length(3);
    });

    it('should not fire change event until the IME is confirmed', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          freeSolo
          onChange={handleChange}
          options={[]}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      // Actual behavior when "あ" (Japanese) is entered on macOS/Safari with IME
      fireEvent.change(textbox, { target: { value: 'あ' } });
      fireEvent.keyDown(textbox, { key: 'Enter', keyCode: 229 });

      expect(handleChange.callCount).to.equal(0);

      fireEvent.keyDown(textbox, { key: 'Enter', keyCode: 13 });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal('あ');
    });
  });

  describe('prop: onChange', () => {
    it('provides a reason and details on option creation', () => {
      const handleChange = spy();
      const options = ['one', 'two', 'three'];
      render(
        <Autocomplete
          freeSolo
          onChange={handleChange}
          options={options}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.change(textbox, { target: { value: options[2] } });
      fireEvent.keyDown(textbox, { key: 'Enter' });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.equal(options[2]);
      expect(handleChange.args[0][2]).to.equal('createOption');
      expect(handleChange.args[0][3]).to.deep.equal({ option: options[2] });
    });

    it('provides a reason and details on option selection', () => {
      const handleChange = spy();
      const options = ['one', 'two', 'three'];
      render(
        <Autocomplete
          onChange={handleChange}
          options={options}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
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
60:    "test:umd": "node packages/mui-material/test/umd/run.js",
61:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
62:    "test:watch": "yarn test:unit --watch",
63:    "test:argos": "node ./scripts/pushArgos.js",
64:    "typescript": "lerna run --no-bail --parallel typescript",
65:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript"
178:    "typescript": "^4.4.2",
223:    "test"

~~~

**Result 5**

~~~
exit code 0, 0.1s
1631:            onInputChange={handleInputChange}
1632-            renderInput={(params) => <TextField {...params} autoFocus />}
1633-          />
1634-        );
1635-      }
1636-
1637-      render(<MyComponent />);
1638-
1639-      expect(handleChange.callCount).to.equal(0);
1640-      fireEvent.change(document.activeElement, { target: { value: 'a' } });
1641-      expect(handleChange.callCount).to.equal(1);
1642-      expect(handleChange.args[0][0]).to.equal('a');
1643-      expect(document.activeElement.value).to.equal('');
1644-    });
1645-
1646-    it('should fire the input change event before the change event', () => {
1647-      const handleChange = spy();
1648-      const handleInputChange = spy();
1649-      render(
1650-        <Autocomplete
1651-          onChange={handleChange}
1652:          onInputChange={handleInputChange}
1653-          open
1654-          options={['foo']}
1655-          renderInput={(params) => <TextField {...params} autoFocus />}
1656-        />,
1657-      );
1658-      const textbox = screen.getByRole('textbox');
1659-
1660-      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
1661-      fireEvent.keyDown(textbox, { key: 'Enter' });
1662-
1663-      expect(handleInputChange.calledBefore(handleChange)).to.equal(true);
1664-    });
1665-  });
1666-
1667-  describe('prop: filterOptions', () => {
1668-    it('should ignore object keys by default', () => {
1669-      const { queryAllByRole } = render(
1670-        <Autocomplete
1671-          open
1672-          options={[
1673-            {
1674-              value: 'one',
1675-              label: 'One',
1676-            },
1677-            {
1678-              value: 'two',
1679-              label: 'Two',
1680-            },
--
1918:  describe('prop: onInputChange', () => {
1919-    it('provides a reason on input change', () => {
1920-      const handleInputChange = spy();
1921-      const options = [{ name: 'foo' }];
1922-      render(
1923-        <Autocomplete
1924:          onInputChange={handleInputChange}
1925-          options={options}
1926-          getOptionLabel={(option) => option.name}
1927-          renderInput={(params) => <TextField {...params} autoFocus />}
1928-        />,
1929-      );
1930-      fireEvent.change(document.activeElement, { target: { value: 'a' } });
1931-      expect(handleInputChange.callCount).to.equal(1);
1932-      expect(handleInputChange.args[0][1]).to.equal('a');
1933-      expect(handleInputChange.args[0][2]).to.equal('input');
1934-    });
1935-
1936-    it('provides a reason on select reset', () => {
1937-      const handleInputChange = spy();
1938-      const options = [{ name: 'foo' }];
1939-      render(
1940-        <Autocomplete
1941:          onInputChange={handleInputChange}
1942-          openOnFocus
1943-          options={options}
1944-          getOptionLabel={(option) => option.name}
1945-          renderInput={(params) => <TextField {...params} autoFocus />}
1946-        />,
1947-      );
1948-      const textbox = screen.getByRole('textbox');
1949-
1950-      fireEvent.keyDown(textbox, { key: 'ArrowDown' });
1951-      fireEvent.keyDown(textbox, { key: 'Enter' });
1952-
1953-      expect(handleInputChange.callCount).to.equal(1);
1954-      expect(handleInputChange.args[0][1]).to.equal(options[0].name);
1955:      expect(handleInputChange.args[0][2]).to.equal('reset');
1956-    });
1957-  });
1958-
1959-  describe('prop: blurOnSelect', () => {
1960-    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
1961-      const options = [{ name: 'foo' }];
1962-      const { getByRole, queryByTitle } = render(
1963-        <Autocomplete
1964-          openOnFocus
1965-          options={options}
1966-          getOptionLabel={(option) => option.name}
1967-          renderInput={(params) => <TextField {...params} autoFocus />}
1968-          blurOnSelect
1969-        />,
1970-      );
1971-      const textbox = getByRole('textbox');
1972-      let firstOption = getByRole('option');
1973-      expect(textbox).toHaveFocus();
1974-      fireEvent.click(firstOption);
1975-      expect(textbox).not.toHaveFocus();
1976-
1977-      fireEvent.click(queryByTitle('Open'));
1978-      expect(textbox).toHaveFocus();
1979-      firstOption = getByRole('option');
1980-      fireEvent.touchStart(firstOption);
1981-      fireEvent.click(firstOption);
1982-      expect(textbox).not.toHaveFocus();
1983-    });
import * as React from 'react';
import TextField from '@mui/material/TextField';
import Stack from '@mui/material/Stack';
import Autocomplete from '@mui/material/Autocomplete';

export default function FreeSolo() {
  return (
    <Stack spacing={2} sx={{ width: 300 }}>
      <Autocomplete
        id="free-solo-demo"
        freeSolo
        options={top100Films.map((option) => option.title)}
        renderInput={(params) => <TextField {...params} label="freeSolo" />}
      />
      <Autocomplete
        freeSolo
        id="free-solo-2-demo"
        disableClearable
        options={top100Films.map((option) => option.title)}
        renderInput={(params) => (
          <TextField
            {...params}
            label="Search input"
            InputProps={{
              ...params.InputProps,
              type: 'search',
            }}
          />
        )}
      />
    </Stack>
  );
}

// Top 100 films as rated by IMDb users. http://www.imdb.com/chart/top

~~~

#### 6. bash

~~~
cd /testbed; git show 37e8bac07c -- '*Autocomplete.test.js' '*.md'; sed -n 335,412p packages/mui-material/src/Autocomplete/Autocomplete.test.js; sed -n 825,856p packages/mui-material/src/Autocomplete/Autocomplete.test.js; sed -n 65,130p packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.d.ts; cat docs/src/pages/components/autocomplete/Playground.tsx | sed -n 125,145p
~~~

**Result 6**

~~~
exit code 0, 0.2s
commit 37e8bac07cd8341c00c5ed1d2aecd0519126da3f
Author: [author removed]
Date:   Sat Jul 24 02:19:05 2021 -0700

    [Autocomplete] Update input value when the input changes (#27313)

diff --git a/packages/material-ui/src/Autocomplete/Autocomplete.test.js b/packages/material-ui/src/Autocomplete/Autocomplete.test.js
index ab837fd31b..94e9b9e832 100644
--- a/packages/material-ui/src/Autocomplete/Autocomplete.test.js
+++ b/packages/material-ui/src/Autocomplete/Autocomplete.test.js
@@ -2036,6 +2036,43 @@ describe('<Autocomplete />', () => {
       const options = getAllByRole('option');
       expect(options).to.have.length(3);
     });
+
+    it('should update the input value when getOptionLabel changes', () => {
+      const { setProps } = render(
+        <Autocomplete
+          value="one"
+          open
+          options={['one', 'two', 'three']}
+          getOptionLabel={(option) => option}
+          renderInput={(params) => <TextField {...params} />}
+        />,
+      );
+      const textbox = screen.getByRole('textbox');
+      expect(textbox).to.have.property('value', 'one');
+      setProps({
+        getOptionLabel: (option) => option.toUpperCase(),
+      });
+      expect(textbox).to.have.property('value', 'ONE');
+    });
+
+    it('should not update the input value when users is focusing', () => {
+      const { setProps } = render(
+        <Autocomplete
+          value="one"
+          open
+          options={['one', 'two', 'three']}
+          getOptionLabel={(option) => option}
+          renderInput={(params) => <TextField {...params} autoFocus />}
+        />,
+      );
+      const textbox = screen.getByRole('textbox');
+      expect(textbox).to.have.property('value', 'one');
+      fireEvent.change(textbox, { target: { value: 'a' } });
+      setProps({
+        getOptionLabel: (option) => option.toUpperCase(),
+      });
+      expect(textbox).to.have.property('value', 'a');
+    });
   });

   describe('prop: fullWidth', () => {
    });
  });

  describe('prop: autoSelect', () => {
    it('should not clear on blur when value does not match any option', () => {
      const handleChange = spy();
      const options = ['one', 'two'];
      render(
        <Autocomplete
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
          autoSelect
          multiple
          value={[options[0]]}
          openOnFocus
          options={options}
          onChange={handleChange}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );
      const textbox = screen.getByRole('textbox');

      act(() => {
        fireEvent.change(textbox, { target: { value: 't' } });
        fireEvent.keyDown(textbox, { key: 'ArrowDown' });
        textbox.blur();
      });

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
          options={[]}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      fireEvent.change(document.activeElement, { target: { value: 'a' } });
      act(() => {
        document.activeElement.blur();
      });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal(['a']);
    });
  });

      );

      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'Escape' });

      expect(handleChange.callCount).to.equal(0);
    });
  });

  describe('prop: clearOnEscape', () => {
    it('should clear on escape', () => {
      const handleChange = spy();
      render(
        <Autocomplete
          onChange={handleChange}
          clearOnEscape
          multiple
          value={['one']}
          options={['one', 'two']}
          renderInput={(params) => <TextField {...params} autoFocus />}
        />,
      );

      fireEvent.keyDown(screen.getByRole('textbox'), { key: 'Escape' });
      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).to.deep.equal([]);
    });
  });

  describe('when popup open', () => {
    it('closes the popup if Escape is pressed ', () => {
      const handleClose = spy();
      render(
   *
   * - `false` the input is not blurred.
   * - `true` the input is always blurred.
   * - `touch` the input is blurred after a touch event.
   * - `mouse` the input is blurred after a mouse event.
   * @default false
   */
  blurOnSelect?: 'touch' | 'mouse' | true | false;
  /**
   * If `true`, the input's text is cleared on blur if no value is selected.
   *
   * Set to `true` if you want to help the user enter a new value.
   * Set to `false` if you want to help the user resume his search.
   * @default !props.freeSolo
   */
  clearOnBlur?: boolean;
  /**
   * If `true`, clear all values when the user presses escape and the popup is closed.
   * @default false
   */
  clearOnEscape?: boolean;
  /**
   * The component name that is using this hook. Used for warnings.
   */
  componentName?: string;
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
      <Autocomplete
        {...defaultProps}
        id="blur-on-select"
        blurOnSelect
        renderInput={(params) => (
          <TextField {...params} label="blurOnSelect" variant="standard" />
        )}
      />
      <Autocomplete
        {...defaultProps}
        id="clear-on-blur"
        clearOnBlur
        renderInput={(params) => (
          <TextField {...params} label="clearOnBlur" variant="standard" />
        )}
      />
      <Autocomplete
        {...defaultProps}
        id="select-on-focus"
        selectOnFocus
        renderInput={(params) => (

~~~

**Solver note**

~~~
The sync effect added in #27313 resets the text on every blur, not just for `freeSolo`, so `clearOnBlur={false}` is affected too. I'm writing the tests first.


~~~

#### 7. edit

~~~
{
 "path": "packages/mui-material/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('prop: clearOnEscape', () => {",
 "new": "  describe('prop: clearOnBlur', () => {\n    function typeAndBlur(value) {\n      const textbox = screen.getByRole('textbox');\n      fireEvent.change(textbox, { target: { value } });\n      expect(textbox).to.have.property('value', value);\n      act(() => {\n        textbox.blur();\n      });\n      return textbox;\n    }\n\n    [\n      ['freeSolo', { freeSolo: true }, 'a'],\n      ['freeSolo with a selected value', { freeSolo: true, defaultValue: 'one' }, 'a'],\n      ['freeSolo and multiple', { freeSolo: true, multiple: true }, 'a'],\n      ['freeSolo and disableClearable', { freeSolo: true, disableClearable: true }, 'a'],\n      ['clearOnBlur={false}', { clearOnBlur: false }, 'a'],\n      ['clearOnBlur={false} and multiple', { clearOnBlur: false, multiple: true }, 'a'],\n      ['freeSolo and emptied text', { freeSolo: true, defaultValue: 'one' }, ''],\n      ['freeSolo and clearOnBlur', { freeSolo: true, clearOnBlur: true }, ''],\n      ['the default props', {}, ''],\n      ['the default props and a selected value', { defaultValue: 'one' }, 'one'],\n    ].forEach(([name, props, expected]) => {\n      it(`should have the text \"${expected}\" after blur with ${name}`, () => {\n        render(\n          <Autocomplete\n            options={['one', 'two']}\n            renderInput={(params) => <TextField {...params} autoFocus />}\n            {...props}\n          />,\n        );\n        const textbox = typeAndBlur(name.includes('emptied') ? '' : 'a');\n        expect(textbox).to.have.property('value', expected);\n      });\n    });\n\n    it('should not call onInputChange on blur with freeSolo', () => {\n      const handleInputChange = spy();\n      render(\n        <Autocomplete\n          freeSolo\n          onInputChange={handleInputChange}\n          options={[]}\n          renderInput={(params) => <TextField {...params} autoFocus />}\n        />,\n      );\n      typeAndBlur('a');\n      expect(handleInputChange.callCount).to.equal(1);\n      expect(handleInputChange.args[0][2]).to.equal('input');\n    });\n\n    it('should keep the text on re-render and update it when the value changes with freeSolo', () => {\n      const { setProps } = render(\n        <Autocomplete\n          freeSolo\n          value={null}\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} autoFocus />}\n        />,\n      );\n      const textbox = typeAndBlur('a');\n      setProps({ getOptionLabel: (option) => option.toUpperCase() });\n      expect(textbox).to.have.property('value', 'a');\n      setProps({ value: 'two' });\n      expect(textbox).to.have.property('value', 'TWO');\n      setProps({ value: null });\n      expect(textbox).to.have.property('value', '');\n    });\n\n    it('should update the input value when getOptionLabel changes with freeSolo', () => {\n      const { setProps } = render(\n        <Autocomplete\n          freeSolo\n          value=\"one\"\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      const textbox = screen.getByRole('textbox');\n      expect(textbox).to.have.property('value', 'one');\n      setProps({ getOptionLabel: (option) => option.toUpperCase() });\n      expect(textbox).to.have.property('value', 'ONE');\n    });\n  });\n\n  describe('prop: clearOnEscape', () => {"
}
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/mui-material/src/Autocomplete/Autocomplete.test.js 2>&1 | grep -A200 \"passing\" | head -120",
 "timeout_s": 400
}
~~~

**Result 7**

~~~
Edited packages/mui-material/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 125.9s
  112 passing (10s)
  6 pending
  8 failing

  1) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with freeSolo:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-569679104"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with freeSolo with a selected value:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="one" id="mui-678476416"> to have property 'value' of 'a', but got 'one'
      + expected - actual

      -one
      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with freeSolo and multiple:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-24540809"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with freeSolo and disableClearable:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-738284360"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with clearOnBlur={false}:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-105599836"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       prop: clearOnBlur
         should have the text "a" after blur with clearOnBlur={false} and multiple:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-775865261"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:865:33)
      at processImmediate (node:internal/timers:466:21)

  7) <Autocomplete />
       prop: clearOnBlur
         should not call onInputChange on blur with freeSolo:

      AssertionError: expected 2 to equal 1
      + expected - actual

      -2
      +1

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:880:46)
      at processImmediate (node:internal/timers:466:21)

  8) <Autocomplete />
       prop: clearOnBlur
         should keep the text on re-render and update it when the value changes with freeSolo:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="" id="mui-307464516"> to have property 'value' of 'a', but got ''
      + expected - actual

      +a

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:895:31)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The eight failures are all the issue's bug. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js",
 "old": "        newInputValue = typeof optionLabel === 'string' ? optionLabel : '';\n      }\n\n      if (inputValue",
 "new": "        newInputValue = typeof optionLabel === 'string' ? optionLabel : '';\n      }\n\n      lastResetInputValue.current = newInputValue;\n\n      if (inputValue"
}
~~~

**Result 9**

~~~
Edited packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js",
 "old": "  const resetInputValue = React.useCallback(",
 "new": "  // The text that the input was last given to represent `value`.\n  const lastResetInputValue = React.useRef('');\n\n  const resetInputValue = React.useCallback("
}
~~~

**Result 10**

~~~
Edited packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js",
 "old": "    if (focused && !valueChange) {\n      return;\n    }\n\n    resetInputValue(null, value);\n  }, [value, resetInputValue, focused, prevValue]);",
 "new": "    // Without `clearOnBlur`, a text that doesn't come from `value` has to remain after a blur.\n    const keepInputValue = !clearOnBlur && inputValue !== lastResetInputValue.current;\n\n    if (!valueChange && (focused || keepInputValue)) {\n      return;\n    }\n\n    resetInputValue(null, value);\n  }, [value, resetInputValue, focused, prevValue, clearOnBlur, inputValue]);"
}
~~~

**Result 11**

~~~
Edited packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js (1 replacement(s)).
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/mui-material/src/Autocomplete/Autocomplete.test.js packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js 2>&1 | grep -A80 \"passing\"; npx eslint packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js packages/mui-material/src/Autocomplete/Autocomplete.test.js; npx prettier --check packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js packages/mui-material/src/Autocomplete/Autocomplete.test.js; git status --short; git diff packages/mui-core",
 "timeout_s": 400
}
~~~

**Result 12**

~~~
exit code 0, 20.2s
  127 passing (8s)
  6 pending
  2 failing

  1) <Autocomplete />
       prop: clearOnBlur
         should keep the text on re-render and update it when the value changes with freeSolo:

      AssertionError: expected <input aria-invalid="false" autocomplete="off" type="text" class="MuiOutlinedInput-input MuiInputBase-input MuiInputBase-inputAdornedEnd MuiAutocomplete-input MuiAutocomplete-inputFocused MuiAutocomplete-input MuiAutocomplete-inputFocused emotion-client-render-nxo287-MuiInputBase-input-MuiOutlinedInput-input" aria-autocomplete="list" autocapitalize="none" spellcheck="false" value="two" id="mui-764343318"> to have property 'value' of 'TWO', but got 'two'
      + expected - actual

      -two
      +TWO

      at Context.<anonymous> (packages/mui-material/src/Autocomplete/Autocomplete.test.js:897:31)
      at processImmediate (node:internal/timers:466:21)

  2) useAutocomplete
       should warn if the input is not binded:
     Recorded unexpected console.error calls:

  - Expected #1 "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]" to be included in
"Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeAttribute')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:341:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:221:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:94:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:231:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3994:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4056:31)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23151:9)
    at unstable_runWithPriority (/testbed/node_modules/scheduler/cjs/scheduler.development.js:468:12)
    at runWithPriority$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:11276:10)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22990:3)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22329:3)
    at scheduleUpdateOnFiber (/testbed/node_modules/react-dom/cjs/react-dom.development.js:21881:7)
    at updateContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25482:3)
    at /testbed/node_modules/react-dom/cjs/react-dom.development.js:26021:7
    at unbatchedUpdates (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22431:12)
    at legacyRenderSubtreeIntoContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26020:5)
    at Object.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26103:10)
    at /testbed/node_modules/@testing-library/react/dist/pure.js:101:25
    at batchedUpdates$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22380:12)
    at act (/testbed/node_modules/react-dom/cjs/react-dom-test-utils.development.js:1042:14)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:97:26)
    at callback (/testbed/test/utils/createClientRender.tsx:283:25)
    at traceSync (/testbed/test/utils/createClientRender.tsx:27:10)
    at clientRender (/testbed/test/utils/createClientRender.tsx:282:38)
    at render (/testbed/test/utils/createClientRender.tsx:418:12)
    at callback (/testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js:274:7)
    at Proxy.matcher (/testbed/test/utils/initMatchers.ts:514:11)
    at Proxy.toErrorDev (/testbed/node_modules/chai/lib/chai/utils/addMethod.js:57:25)
    at Context.test (/testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js:279:8)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:366:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:680:10)
    at /testbed/node_modules/mocha/lib/runner.js:803:12
    at next (/testbed/node_modules/mocha/lib/runner.js:595:14)
    at /testbed/node_modules/mocha/lib/runner.js:605:7
    at next (/testbed/node_modules/mocha/lib/runner.js:488:14)
    at cbHookRun (/testbed/node_modules/mocha/lib/runner.js:553:7)
    at done (/testbed/node_modules/mocha/lib/runnable.js:310:5)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:389:7)
    at Hook.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at next (/testbed/node_modules/mocha/lib/runner.js:512:10)
    at Immediate._onImmediate (/testbed/node_modules/mocha/lib/runner.js:573:5)
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'removeAttribute')
    at /testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:312:24
    at setHighlightedIndex (/testbed/packages/mui-utils/src/useEventCallback.ts:18:23)
    at /testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:426:7
    at changeHighlightedIndex (/testbed/packages/mui-utils/src/useEventCallback.ts:18:23)
    at syncHighlightedIndex (/testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:456:7)
    at /testbed/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js:519:5
    at /testbed/packages/mui-utils/src/useEventCallback.ts:18:23
    at commitAttachRef (/testbed/node_modules/react-dom/cjs/react-dom.development.js:20875:7)
    at commitLayoutEffects (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23431:9)
    at HTMLUnknownElement.callCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3945:14)
    at HTMLUnknownElement.callTheUserObjectsOperation (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventListener.js:26:30)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:338:25)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:274:3)
Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js
 M packages/mui-material/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js b/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js
index 1d34b6b507..cdbd58e3dc 100644
--- a/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js
+++ b/packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js
@@ -150,6 +150,9 @@ export default function useAutocomplete(props) {

   const [focused, setFocused] = React.useState(false);

+  // The text that the input was last given to represent `value`.
+  const lastResetInputValue = React.useRef('');
+
   const resetInputValue = React.useCallback(
     (event, newValue) => {
       let newInputValue;
@@ -162,6 +165,8 @@ export default function useAutocomplete(props) {
         newInputValue = typeof optionLabel === 'string' ? optionLabel : '';
       }

+      lastResetInputValue.current = newInputValue;
+
       if (inputValue === newInputValue) {
         return;
       }
@@ -181,12 +186,15 @@ export default function useAutocomplete(props) {
     const valueChange = value !== prevValue.current;
     prevValue.current = value;

-    if (focused && !valueChange) {
+    // Without `clearOnBlur`, a text that doesn't come from `value` has to remain after a blur.
+    const keepInputValue = !clearOnBlur && inputValue !== lastResetInputValue.current;
+
+    if (!valueChange && (focused || keepInputValue)) {
       return;
     }

     resetInputValue(null, value);
-  }, [value, resetInputValue, focused, prevValue]);
+  }, [value, resetInputValue, focused, prevValue, clearOnBlur, inputValue]);

   const [open, setOpenState] = useControlled({
     controlled: openProp,

~~~

**Solver note**

~~~
Two test failures: my `setProps` usage was wrong, since it clones the element so props don't accumulate, and an existing test expects the older Node error wording. I'm fixing my test and adding a controlled `inputValue` case.


~~~

#### 13. edit

~~~
{
 "path": "packages/mui-material/src/Autocomplete/Autocomplete.test.js",
 "old": "      expect(textbox).to.have.property('value', 'TWO');\n      setProps({ value: null });\n      expect(textbox).to.have.property('value', '');\n    });\n",
 "new": "      expect(textbox).to.have.property('value', 'two');\n      setProps({ value: null });\n      expect(textbox).to.have.property('value', '');\n    });\n\n    it('should not reset a controlled inputValue set while not focused with freeSolo', () => {\n      const handleInputChange = spy();\n      const { setProps } = render(\n        <Autocomplete\n          freeSolo\n          inputValue=\"\"\n          onInputChange={handleInputChange}\n          options={['one', 'two']}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n      setProps({ inputValue: 'a' });\n      expect(screen.getByRole('textbox')).to.have.property('value', 'a');\n      expect(handleInputChange.callCount).to.equal(0);\n    });\n"
}
~~~

**Result 13**

~~~
Edited packages/mui-material/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/mui-material/src/Autocomplete/Autocomplete.test.js 2>&1 | grep -A30 \"passing\"; NODE_ENV=test npx mocha --exit packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js 2>&1 | grep -A6 \"passing\"; mkdir -p /tmp/o; git show HEAD:packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.test.js | grep -n \"Cannot read\"; node -v; npx eslint packages/mui-material/src/Autocomplete/Autocomplete.test.js packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js",
 "timeout_s": 400
}
~~~

**Result 14**

~~~
exit code 0, 23.1s
  121 passing (10s)
  6 pending

  8 passing (151ms)
  1 failing

  1) useAutocomplete
       should warn if the input is not binded:
     Recorded unexpected console.error calls:

258:      "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
260:      "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
264:        "Error: Uncaught [TypeError: Cannot read property 'removeAttribute' of null]",
v16.20.2

~~~

**Assistant**

~~~
The text you type into a `freeSolo` Autocomplete now stays when you leave the field.

**Cause:** the blur handler already respected `clearOnBlur`, which is off by default for `freeSolo`. A separate effect, changed in #27313, put the input back to the selected value's label whenever the field wasn't focused. So the text was wiped on every blur, and also with an explicit `clearOnBlur={false}` when `freeSolo` wasn't set.

**Fix** (in `packages/mui-core/src/AutocompleteUnstyled/useAutocomplete.js`): the hook now remembers the last text it set from the selected value. When `clearOnBlur` is off and the input holds something else, that text is left alone unless the value changes. There are no public type or `.d.ts` changes, so I didn't run a type-check.

**What stays the same:**
- The default Autocomplete, and `freeSolo` with `clearOnBlur`, still clear on blur.
- The input still updates when `value` changes.
- The #27313 behaviour is kept: the label still refreshes when `getOptionLabel` changes, including with `freeSolo`.

**Tests:** I added cases to `Autocomplete.test.js` for `freeSolo` alone and combined with a selected value, `multiple` and `disableClearable`. They also cover `clearOnBlur` on and off, `onInputChange` calls, and a controlled `inputValue`. That file passes in full, and lint is clean.

One existing test in `useAutocomplete.test.js` fails: "should warn if the input is not binded". It expects the error text "Cannot read property…", but the container's Node 16 says "Cannot read properties of null…". That mismatch isn't related to this change, though I didn't re-run the test without the fix to confirm.
~~~

Session completed.
