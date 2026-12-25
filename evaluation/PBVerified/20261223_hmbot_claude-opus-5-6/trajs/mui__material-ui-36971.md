# mui__material-ui-36971

Local evaluation result: resolved.

Submitted patch SHA-256: `a8bda7fc539816d50c23eac7c14b3663bc63c3da8706ab389ffad2dd92808083`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "renderOption" packages docs --include=*.ts --include=*.tsx --include=*.js --include=*.json --include=*.md --exclude-dir=node_modules --exclude-dir=build | grep -v translations/.*-; grep -rn "ownerState\|renderOption\|getOptionLabel" packages/mui-material/src/Autocomplete/Autocomplete.js packages/mui-joy/src/Autocomplete/Autocomplete.tsx
~~~

#### 2. bash

~~~
cd /testbed; cat packages/mui-material/src/Autocomplete/Autocomplete.d.ts; cat packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx; grep -n "renderOption\|renderTags\|ownerState" -A25 packages/mui-material/src/Autocomplete/Autocomplete.test.js | head -300
~~~

**Result 1**

~~~
exit code 0, 1.6s
be6b6e2bc4 [core] Fix imports to React (#37863)
181d40648c Bump stylelint from 15.9.0 to 15.10.1 (#37864)
af088e2584 [docs][base] Fix Nested modal demo positioning  (#37506)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/mui-base/src/useAutocomplete/useAutocomplete.d.ts
packages/mui-base/src/Select/Select.test.tsx
packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
packages/mui-joy/src/Autocomplete/Autocomplete.tsx
packages/mui-material/src/Autocomplete/Autocomplete.js
packages/mui-material/src/Autocomplete/Autocomplete.d.ts
docs/src/modules/components/JoyThemeBuilder.tsx
docs/data/material/migration/migration-v4/v5-component-changes-pt.md
docs/data/material/migration/migration-v4/v5-component-changes.md
docs/data/material/migration/migration-v4/v5-component-changes-zh.md
docs/data/material/components/autocomplete/GitHubLabel.js
docs/data/material/components/autocomplete/Virtualize.tsx
docs/data/material/components/autocomplete/GoogleMaps.tsx
docs/data/material/components/autocomplete/GitHubLabel.tsx
docs/data/material/components/autocomplete/CheckboxesTags.tsx
docs/data/material/components/autocomplete/CountrySelect.js
docs/data/material/components/autocomplete/Highlights.js
docs/data/material/components/autocomplete/FreeSoloCreateOption.js
docs/data/material/components/autocomplete/FreeSoloCreateOption.tsx
docs/data/material/components/autocomplete/Virtualize.js
docs/data/material/components/autocomplete/CheckboxesTags.js
docs/data/material/components/autocomplete/GoogleMaps.js
docs/data/material/components/autocomplete/Highlights.tsx
docs/data/material/components/autocomplete/FreeSoloCreateOptionDialog.tsx
docs/data/material/components/autocomplete/FreeSoloCreateOptionDialog.js
docs/data/material/components/autocomplete/CountrySelect.tsx
docs/data/joy/getting-started/templates/rental-dashboard/components/CountrySelector.tsx
docs/data/joy/getting-started/templates/profile-dashboard/components/CountrySelector.tsx
docs/data/joy/components/autocomplete/GitHubLabel.js
docs/data/joy/components/autocomplete/Virtualize.tsx
docs/data/joy/components/autocomplete/GitHubLabel.tsx
docs/data/joy/components/autocomplete/CountrySelect.js
docs/data/joy/components/autocomplete/Highlights.js
docs/data/joy/components/autocomplete/FreeSoloCreateOption.js
docs/data/joy/components/autocomplete/FreeSoloCreateOption.tsx
docs/data/joy/components/autocomplete/autocomplete.md
docs/data/joy/components/autocomplete/Virtualize.js
docs/data/joy/components/autocomplete/Highlights.tsx
docs/data/joy/components/autocomplete/FreeSoloCreateOptionDialog.tsx
docs/data/joy/components/autocomplete/FreeSoloCreateOptionDialog.js
docs/data/joy/components/autocomplete/CountrySelect.tsx
docs/pages/joy-ui/api/autocomplete.json
docs/pages/material-ui/api/autocomplete.json
packages/mui-material/src/Autocomplete/Autocomplete.js:28:const useUtilityClasses = (ownerState) => {
packages/mui-material/src/Autocomplete/Autocomplete.js:40:  } = ownerState;
packages/mui-material/src/Autocomplete/Autocomplete.js:74:    const { ownerState } = props;
packages/mui-material/src/Autocomplete/Autocomplete.js:75:    const { fullWidth, hasClearIcon, hasPopupIcon, inputFocused, size } = ownerState;
packages/mui-material/src/Autocomplete/Autocomplete.js:89:})(({ ownerState }) => ({
packages/mui-material/src/Autocomplete/Autocomplete.js:99:  ...(ownerState.fullWidth && {
packages/mui-material/src/Autocomplete/Autocomplete.js:105:    ...(ownerState.size === 'small' && {
packages/mui-material/src/Autocomplete/Autocomplete.js:202:    ...(ownerState.inputFocused && {
packages/mui-material/src/Autocomplete/Autocomplete.js:232:  overridesResolver: ({ ownerState }, styles) => ({
packages/mui-material/src/Autocomplete/Autocomplete.js:234:    ...(ownerState.popupOpen && styles.popupIndicatorOpen),
packages/mui-material/src/Autocomplete/Autocomplete.js:236:})(({ ownerState }) => ({
packages/mui-material/src/Autocomplete/Autocomplete.js:239:  ...(ownerState.popupOpen && {
packages/mui-material/src/Autocomplete/Autocomplete.js:248:    const { ownerState } = props;
packages/mui-material/src/Autocomplete/Autocomplete.js:253:      ownerState.disablePortal && styles.popperDisablePortal,
packages/mui-material/src/Autocomplete/Autocomplete.js:256:})(({ theme, ownerState }) => ({
packages/mui-material/src/Autocomplete/Autocomplete.js:258:  ...(ownerState.disablePortal && {
packages/mui-material/src/Autocomplete/Autocomplete.js:412:    getOptionLabel = (option) => option.label ?? option,
packages/mui-material/src/Autocomplete/Autocomplete.js:441:    renderOption: renderOptionProp,
packages/mui-material/src/Autocomplete/Autocomplete.js:483:  const ownerState = {
packages/mui-material/src/Autocomplete/Autocomplete.js:496:  const classes = useUtilityClasses(ownerState);
packages/mui-material/src/Autocomplete/Autocomplete.js:508:      startAdornment = renderTags(value, getCustomizedTagProps, ownerState);
packages/mui-material/src/Autocomplete/Autocomplete.js:512:          label={getOptionLabel(option)}
packages/mui-material/src/Autocomplete/Autocomplete.js:537:        ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:542:      <AutocompleteGroupUl className={classes.groupUl} ownerState={ownerState}>
packages/mui-material/src/Autocomplete/Autocomplete.js:549:  const defaultRenderOption = (props2, option) => <li {...props2}>{getOptionLabel(option)}</li>;
packages/mui-material/src/Autocomplete/Autocomplete.js:550:  const renderOption = renderOptionProp || defaultRenderOption;
packages/mui-material/src/Autocomplete/Autocomplete.js:555:    return renderOption({ ...optionProps, className: classes.option }, option, {
packages/mui-material/src/Autocomplete/Autocomplete.js:572:        ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:592:                <AutocompleteEndAdornment className={classes.endAdornment} ownerState={ownerState}>
packages/mui-material/src/Autocomplete/Autocomplete.js:598:                      ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:612:                      ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:638:          ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:646:            ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:652:              <AutocompleteLoading className={classes.loading} ownerState={ownerState}>
packages/mui-material/src/Autocomplete/Autocomplete.js:659:                ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:673:                ownerState={ownerState}
packages/mui-material/src/Autocomplete/Autocomplete.js:881:   * It's used to fill the input (and the list box options if `renderOption` is not provided).
packages/mui-material/src/Autocomplete/Autocomplete.js:889:  getOptionLabel: PropTypes.func,
packages/mui-material/src/Autocomplete/Autocomplete.js:1063:   * Render the option, use `getOptionLabel` by default.
packages/mui-material/src/Autocomplete/Autocomplete.js:1070:  renderOption: PropTypes.func,
packages/mui-material/src/Autocomplete/Autocomplete.js:1076:   * @param {object} ownerState The state of the Autocomplete component.
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:69:const useUtilityClasses = (ownerState: OwnerState) => {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:80:  } = ownerState;
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:112:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:114:  ...(ownerState.size === 'lg' && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:123:  ...(ownerState.multiple &&
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:124:    !ownerState.startDecorator && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:137:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:146:    ...(ownerState.startDecorator &&
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:147:      Array.isArray(ownerState.value) &&
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:148:      (ownerState.value as Array<unknown>).length > 0 && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:168:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:171:  ...(ownerState.multiple && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:173:    ...(!ownerState.startDecorator && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:183:})<{ ownerState: OwnerState }>({});
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:189:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:191:  ...((ownerState.hasClearIcon || ownerState.hasPopupIcon) && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:202:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:204:  ...(!ownerState.hasPopupIcon && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:208:  visibility: ownerState.focused ? 'visible' : 'hidden',
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:215:})<{ ownerState: OwnerState }>(({ ownerState }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:219:  ...(ownerState.popupOpen && {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:228:})<{ ownerState: OwnerState }>(({ theme }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:237:})<{ ownerState: OwnerState }>({});
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:243:})<{ ownerState: OwnerState }>(({ theme }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:251:})<{ ownerState: OwnerState }>(({ theme }) => ({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:259:})<{ ownerState: OwnerState }>({
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:320:    getOptionLabel = defaultGetOptionLabel,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:343:    renderOption: renderOptionProp,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:396:  const ownerState = {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:411:  const classes = useUtilityClasses(ownerState);
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:428:      selectedOptions = renderTags(value as Array<unknown>, getCustomizedTagProps, ownerState);
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:439:            {getOptionLabel(option)}
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:460:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:478:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:507:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:527:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:534:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:542:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:559:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:578:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:600:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:607:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:621:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:640:    ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:652:    <SlotOption {...optionProps}>{getOptionLabel(option)}</SlotOption>
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:655:  const renderOption = renderOptionProp || defaultRenderOption;
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:660:    return renderOption({ ...baseOptionProps, ...optionProps }, option, {
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:664:      ownerState,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:690:            listboxProps.ownerState?.color === 'context' && autocompleteClasses.colorContext,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:883:   * It's used to fill the input (and the list box options if `renderOption` is not provided).
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:891:  getOptionLabel: PropTypes.func,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:1035:   * Render the option, use `getOptionLabel` by default.
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:1042:  renderOption: PropTypes.func,
packages/mui-joy/src/Autocomplete/Autocomplete.tsx:1048:   * @param {object} ownerState The state of the Autocomplete component.

~~~

#### 3. bash

~~~
cd /testbed; cat packages/mui-joy/src/Autocomplete/AutocompleteProps.ts; grep -n "renderOption\|renderTags\|ownerState" -A20 packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx | head -200; cat packages/mui-joy/src/Autocomplete/*.spec.tsx; grep -n '"test\|"typescript\|"proptypes\|"docs:api' package.json packages/mui-material/package.json packages/mui-joy/package.json
~~~

**Result 2**

~~~
exit code 0, 0.1s
import * as React from 'react';
import { IconButtonProps, InternalStandardProps as StandardProps, Theme } from '@mui/material';
import { ChipProps, ChipTypeMap } from '@mui/material/Chip';
import { PaperProps } from '@mui/material/Paper';
import { PopperProps } from '@mui/material/Popper';
import { SxProps } from '@mui/system';
import { OverridableStringUnion } from '@mui/types';
import {
  useAutocomplete,
  AutocompleteChangeDetails,
  AutocompleteChangeReason,
  AutocompleteCloseReason,
  AutocompleteInputChangeReason,
  createFilterOptions,
  UseAutocompleteProps,
} from '@mui/base';
import { AutocompleteClasses } from './autocompleteClasses';

export {
  AutocompleteChangeDetails,
  AutocompleteChangeReason,
  AutocompleteCloseReason,
  AutocompleteInputChangeReason,
  createFilterOptions,
};

export type AutocompleteOwnerState<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
  ChipComponent extends React.ElementType = ChipTypeMap['defaultComponent'],
> = AutocompleteProps<T, Multiple, DisableClearable, FreeSolo, ChipComponent> & {
  disablePortal: boolean;
  expanded: boolean;
  focused: boolean;
  fullWidth: boolean;
  hasClearIcon: boolean;
  hasPopupIcon: boolean;
  inputFocused: boolean;
  popupOpen: boolean;
  size: OverridableStringUnion<'small' | 'medium', AutocompletePropsSizeOverrides>;
};

export type AutocompleteRenderGetTagProps = ({ index }: { index: number }) => {
  key: number;
  className: string;
  disabled: boolean;
  'data-tag-index': number;
  tabIndex: -1;
  onDelete: (event: any) => void;
};

export interface AutocompleteRenderOptionState {
  inputValue: string;
  index: number;
  selected: boolean;
}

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
   * Props applied to the [`Chip`](/material-ui/api/chip/) element.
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
   * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
   * @default 'Clear'
   */
  clearText?: string;
  /**
   * Override the default text for the *close popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
   * @default 'Close'
   */
  closeText?: string;
  /**
   * The props used for each slot inside.
   * @default {}
   */
  componentsProps?: {
    clearIndicator?: Partial<IconButtonProps>;
    paper?: PaperProps;
    popper?: Partial<PopperProps>;
    popupIndicator?: Partial<IconButtonProps>;
  };
  /**
   * If `true`, the component is disabled.
   * @default false
   */
  disabled?: boolean;
  /**
   * If `true`, the `Popper` content will be under the DOM hierarchy of the parent component.
   * @default false
   */
  disablePortal?: boolean;
  /**
   * Force the visibility display of the popup icon.
   * @default 'auto'
   */
  forcePopupIcon?: true | false | 'auto';
  /**
   * If `true`, the input will take up the full width of its container.
   * @default false
   */
  fullWidth?: boolean;
  /**
   * The label to display when the tags are truncated (`limitTags`).
   *
   * @param {number} more The number of truncated tags.
   * @returns {ReactNode}
   * @default (more) => `+${more}`
   */
  getLimitTagsText?: (more: number) => React.ReactNode;
  /**
   * The component used to render the listbox.
   * @default 'ul'
   */
  ListboxComponent?: React.JSXElementConstructor<React.HTMLAttributes<HTMLElement>>;
  /**
   * Props applied to the Listbox element.
   */
  ListboxProps?: ReturnType<ReturnType<typeof useAutocomplete>['getListboxProps']> & {
    sx?: SxProps<Theme>;
    ref?: React.Ref<Element>;
  };
  /**
   * If `true`, the component is in a loading state.
   * This shows the `loadingText` in place of suggestions (only if there are no suggestions to show, e.g. `options` are empty).
   * @default false
   */
  loading?: boolean;
  /**
   * Text to display when in a loading state.
   *
   * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
   * @default 'Loading…'
   */
  loadingText?: React.ReactNode;
  /**
   * The maximum number of tags that will be visible when not focused.
   * Set `-1` to disable the limit.
   * @default -1
   */
  limitTags?: number;
  /**
   * Text to display when there are no options.
   *
   * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
   * @default 'No options'
   */
  noOptionsText?: React.ReactNode;
  /**
   * Override the default text for the *open popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
   * @default 'Open'
   */
  openText?: string;
  /**
   * The component used to render the body of the popup.
   * @default Paper
   */
  PaperComponent?: React.JSXElementConstructor<React.HTMLAttributes<HTMLElement>>;
  /**
   * The component used to position the popup.
   * @default Popper
   */
  PopperComponent?: React.JSXElementConstructor<PopperProps>;
  /**
   * The icon to display in place of the default popup icon.
   * @default <ArrowDropDownIcon />
   */
  popupIcon?: React.ReactNode;
  /**
   * If `true`, the component becomes readonly. It is also supported for multiple tags where the tag cannot be deleted.
   * @default false
   */
  readOnly?: boolean;
  /**
   * Render the group.
   *
   * @param {AutocompleteRenderGroupParams} params The group to render.
   * @returns {ReactNode}
   */
  renderGroup?: (params: AutocompleteRenderGroupParams) => React.ReactNode;
  /**
   * Render the input.
   *
   * @param {object} params
   * @returns {ReactNode}
   */
  renderInput: (params: AutocompleteRenderInputParams) => React.ReactNode;
  /**
   * Render the option, use `getOptionLabel` by default.
   *
   * @param {object} props The props to apply on the li element.
   * @param {T} option The option to render.
   * @param {object} state The state of the component.
   * @returns {ReactNode}
   */
  renderOption?: (
    props: React.HTMLAttributes<HTMLLIElement>,
    option: T,
    state: AutocompleteRenderOptionState,
  ) => React.ReactNode;
  /**
   * Render the selected value.
   *
   * @param {T[]} value The `value` provided to the component.
   * @param {function} getTagProps A tag props getter.
   * @param {object} ownerState The state of the Autocomplete component.
   * @returns {ReactNode}
   */
  renderTags?: (
    value: T[],
    getTagProps: AutocompleteRenderGetTagProps,
    ownerState: AutocompleteOwnerState<T, Multiple, DisableClearable, FreeSolo, ChipComponent>,
  ) => React.ReactNode;
  /**
   * The size of the component.
   * @default 'medium'
   */
  size?: OverridableStringUnion<'small' | 'medium', AutocompletePropsSizeOverrides>;
  /**
   * The props used for each slot inside.
   * @default {}
   */
  slotProps?: {
    clearIndicator?: Partial<IconButtonProps>;
    paper?: PaperProps;
    popper?: Partial<PopperProps>;
    popupIndicator?: Partial<IconButtonProps>;
  };
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps<Theme>;
}

/**
 *
 * Demos:
 *
 * - [Autocomplete](https://mui.com/material-ui/react-autocomplete/)
 *
 * API:
 *
 * - [Autocomplete API](https://mui.com/material-ui/api/autocomplete/)
 */
export default function Autocomplete<
  T,
  Multiple extends boolean | undefined = false,
  DisableClearable extends boolean | undefined = false,
  FreeSolo extends boolean | undefined = false,
  ChipComponent extends React.ElementType = ChipTypeMap['defaultComponent'],
>(props: AutocompleteProps<T, Multiple, DisableClearable, FreeSolo, ChipComponent>): JSX.Element;
import * as React from 'react';
import Autocomplete, {
  AutocompleteOwnerState,
  AutocompleteProps,
  AutocompleteRenderGetTagProps,
} from '@mui/material/Autocomplete';
import TextField from '@mui/material/TextField';
import { expectType } from '@mui/types';
import { ChipTypeMap } from '@mui/material/Chip';

interface MyAutocompleteProps<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
  ChipComponent extends React.ElementType = ChipTypeMap['defaultComponent'],
> extends AutocompleteProps<T, Multiple, DisableClearable, FreeSolo, ChipComponent> {
  myProp?: string;
}

function MyAutocomplete<
  T,
  Multiple extends boolean | undefined = false,
  DisableClearable extends boolean | undefined = false,
  FreeSolo extends boolean | undefined = false,
  ChipComponent extends React.ElementType = ChipTypeMap['defaultComponent'],
>(props: MyAutocompleteProps<T, Multiple, DisableClearable, FreeSolo, ChipComponent>) {
  return <Autocomplete {...props} />;
}

// Test for ChipComponent generic type
<MyAutocomplete<string, false, false, false, 'span'>
  options={['1', '2', '3']}
  renderTags={(value, getTagProps, ownerState) => {
    expectType<AutocompleteOwnerState<string, false, false, false, 'span'>, typeof ownerState>(
      ownerState,
    );

    return '';
  }}
  renderInput={() => null}
/>;

// multiple prop can be assigned for components that extend AutocompleteProps
<MyAutocomplete
  options={['1', '2', '3']}
  onChange={(event, value) => {
    expectType<string[], typeof value>(value);
  }}
  renderInput={() => null}
  multiple
/>;

<MyAutocomplete
  options={['1', '2', '3']}
  onChange={(event, value) => {
    expectType<string | null, typeof value>(value);
  }}
  renderInput={() => null}
/>;

// Tests presence of sx prop in ListboxProps
<Autocomplete
  options={['1', '2', '3']}
  ListboxProps={{ sx: { height: '10px' } }}
  renderInput={() => null}
/>;

<MyAutocomplete
  options={['1', '2', '3']}
  onChange={(event, value) => {
    expectType<string, typeof value>(value);
  }}
  renderInput={() => null}
  disableClearable
/>;

<MyAutocomplete
  options={[{ label: '1' }, { label: '2' }]}
  onChange={(event, value) => {
    expectType<string | { label: string } | null, typeof value>(value);
  }}
  renderInput={() => null}
  freeSolo
/>;

// Test for getInputProps return type
<MyAutocomplete
  options={[{ label: '1' }, { label: '2' }]}
  renderInput={(params) => <TextField {...params} value={params.inputProps.value} />}
/>;

// Test for focusVisible class
<Autocomplete
  classes={{ focusVisible: 'test' }}
  options={[{ label: '1' }, { label: '2' }]}
  renderInput={(params) => <TextField {...params} />}
/>;

interface Option {
  label: string;
  value: string;
}
const options: Option[] = [
  { label: '1', value: '1' },
  { label: '2', value: '2' },
];
const defaultOptions = [options[0], options[1]];
<MyAutocomplete
  multiple
  options={options}
  defaultValue={defaultOptions}
  isOptionEqualToValue={(o, v) => o.label === v.label}
  getOptionLabel={(o) => o.label}
  renderInput={() => null}
/>;

interface Tag {
  color: string;
  label: string;
}
type TagComponentProps = Tag & React.HTMLAttributes<HTMLDivElement>;
function TagComponent({ color, label, ...other }: TagComponentProps) {
  return <div {...other}>{label}</div>;
}

function renderTags(value: Tag[], getTagProps: AutocompleteRenderGetTagProps) {
  return value.map((tag: Tag, index) => {
    const { onDelete, ...tagProps } = getTagProps({ index });

    return <TagComponent {...tagProps} {...tag} />;
  });
}

function AutocompleteComponentsProps() {
  return (
    <Autocomplete
      options={['one', 'two', 'three']}
      renderInput={(params) => <TextField {...params} />}
      componentsProps={{
        clearIndicator: { size: 'large' },
        paper: { elevation: 2 },
        popper: { placement: 'bottom-end' },
        popupIndicator: { size: 'large' },
      }}
    />
  );
}

function CustomListboxRef() {
  const ref = React.useRef(null);
  return (
    <Autocomplete
      renderInput={(params) => <TextField {...params} />}
      options={['one', 'two', 'three']}
      ListboxProps={{ ref }}
    />
  );
}
619:          renderTags={(value, getTagProps) =>
620-            value
621-              .filter((x, index) => index === 1)
622-              .map((option, index) => <Chip label={option.title} {...getTagProps({ index })} />)
623-          }
624-          onChange={handleChange}
625-          renderInput={(params) => <TextField {...params} autoFocus />}
626-          multiple
627-        />,
628-      );
629-      const textbox = screen.getByRole('combobox');
630-      const [firstSelectedValue] = screen.getAllByRole('button');
631-
632-      fireEvent.keyDown(textbox, { key: 'ArrowLeft' });
633-      // skip value "two"
634-      expect(firstSelectedValue).toHaveFocus();
635-
636-      fireEvent.keyDown(firstSelectedValue, { key: 'ArrowRight' });
637-      expect(textbox).toHaveFocus();
638-    });
639-
640-    it('should not call onChange function for duplicate values', () => {
641-      const handleChange = spy();
642-      const options = ['one', 'two'];
643-      render(
644-        <Autocomplete

~~~

**Result 3**

~~~
exit code 0, 0.1s
import * as React from 'react';
import {
  AutocompleteChangeDetails,
  AutocompleteChangeReason,
  AutocompleteCloseReason,
  AutocompleteInputChangeReason,
  AutocompleteValue,
  UseAutocompleteProps,
} from '@mui/base/useAutocomplete';
import { PopperOwnProps } from '@mui/base/Popper';
import { OverridableStringUnion } from '@mui/types';
import { ColorPaletteProp, SxProps, VariantProp, ApplyColorInversion } from '../styles/types';
import { CreateSlotsAndSlotProps, SlotProps } from '../utils/types';

export type AutocompleteSlot =
  | 'root'
  | 'wrapper'
  | 'input'
  | 'startDecorator'
  | 'endDecorator'
  | 'clearIndicator'
  | 'popupIndicator'
  | 'listbox'
  | 'option'
  | 'loading'
  | 'noOptions'
  | 'limitTag';

export interface AutocompleteSlots {
  /**
   * The component that renders the root.
   * @default 'div'
   */
  root?: React.ElementType;
  /**
   * The component that renders the wrapper.
   * @default 'div'
   */
  wrapper?: React.ElementType;
  /**
   * The component that renders the input.
   * @default 'input'
   */
  input?: React.ElementType;
  /**
   * The component that renders the start decorator.
   * @default 'div'
   */
  startDecorator?: React.ElementType;
  /**
   * The component that renders the end decorator.
   * @default 'div'
   */
  endDecorator?: React.ElementType;
  /**
   * The component that renders the clear indicator.
   * @default 'button'
   */
  clearIndicator?: React.ElementType;
  /**
   * The component that renders the popup indicator.
   * @default 'button'
   */
  popupIndicator?: React.ElementType;
  /**
   * The component that renders the listbox.
   * @default 'ul'
   */
  listbox?: React.ElementType;
  /**
   * The component that renders the option.
   * @default 'li'
   */
  option?: React.ElementType;
  /**
   * The component that renders the loading.
   * @default 'li'
   */
  loading?: React.ElementType;
  /**
   * The component that renders the no-options.
   * @default 'li'
   */
  noOptions?: React.ElementType;
  /**
   * The component that renders the limit tag.
   * @default 'div'
   */
  limitTag?: React.ElementType;
}

export interface AutocompletePropsVariantOverrides {}

export interface AutocompletePropsColorOverrides {}

export interface AutocompletePropsSizeOverrides {}

export type {
  AutocompleteChangeDetails,
  AutocompleteChangeReason,
  AutocompleteCloseReason,
  AutocompleteInputChangeReason,
};

export type AutocompleteRenderGetTagProps = ({ index }: { index: number }) => {
  key: number;
  disabled: boolean;
  'data-tag-index': number;
  tabIndex: -1;
  onClick: React.MouseEventHandler<HTMLButtonElement>;
};

export interface AutocompleteRenderOptionState {
  inputValue: string;
  selected: boolean;
  ownerState: AutocompleteOwnerState<any, any, any, any>;
}

export interface AutocompleteRenderGroupParams {
  key: string;
  group: string;
  children?: React.ReactNode;
}

export type AutocompleteSlotsAndSlotProps = CreateSlotsAndSlotProps<
  AutocompleteSlots,
  {
    root: SlotProps<'div', {}, AutocompleteOwnerState<any, any, any, any>>;
    wrapper: SlotProps<'div', {}, AutocompleteOwnerState<any, any, any, any>>;
    input: SlotProps<'input', {}, AutocompleteOwnerState<any, any, any, any>>;
    startDecorator: SlotProps<'span', {}, AutocompleteOwnerState<any, any, any, any>>;
    endDecorator: SlotProps<'span', {}, AutocompleteOwnerState<any, any, any, any>>;
    clearIndicator: SlotProps<
      'button',
      {
        color?: OverridableStringUnion<ColorPaletteProp, AutocompletePropsColorOverrides>;
        variant?: OverridableStringUnion<VariantProp, AutocompletePropsVariantOverrides>;
        size?: OverridableStringUnion<'sm' | 'md' | 'lg', AutocompletePropsSizeOverrides>;
      },
      AutocompleteOwnerState<any, any, any, any>
    >;
    popupIndicator: SlotProps<
      'button',
      {
        color?: OverridableStringUnion<ColorPaletteProp, AutocompletePropsColorOverrides>;
        variant?: OverridableStringUnion<VariantProp, AutocompletePropsVariantOverrides>;
        size?: OverridableStringUnion<'sm' | 'md' | 'lg', AutocompletePropsSizeOverrides>;
      },
      AutocompleteOwnerState<any, any, any, any>
    >;
    listbox: SlotProps<
      'ul',
      {
        color?: OverridableStringUnion<ColorPaletteProp, AutocompletePropsColorOverrides>;
        variant?: OverridableStringUnion<VariantProp, AutocompletePropsVariantOverrides>;
        size?: OverridableStringUnion<'sm' | 'md' | 'lg', AutocompletePropsSizeOverrides>;
      } & Omit<PopperOwnProps, 'slots' | 'slotProps' | 'open'>,
      AutocompleteOwnerState<any, any, any, any>
    >;
    option: SlotProps<
      'li',
      {
        color?: OverridableStringUnion<ColorPaletteProp, AutocompletePropsColorOverrides>;
        variant?: OverridableStringUnion<VariantProp, AutocompletePropsVariantOverrides>;
      },
      AutocompleteOwnerState<any, any, any, any>
    >;
    loading: SlotProps<'li', {}, AutocompleteOwnerState<any, any, any, any>>;
    noOptions: SlotProps<'li', {}, AutocompleteOwnerState<any, any, any, any>>;
    limitTag: SlotProps<'span', {}, AutocompleteOwnerState<any, any, any, any>>;
  }
>;

type AutocompleteOwnProps<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
> = UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo> &
  AutocompleteSlotsAndSlotProps & {
    /**
     * If `true`, the `input` element is focused during the first mount.
     */
    autoFocus?: boolean;
    /**
     * The icon to display in place of the default clear icon.
     * @default <ClearIcon fontSize="md" />
     */
    clearIcon?: React.ReactNode;
    /**
     * Override the default text for the *clear* icon button.
     *
     * For localization purposes, you can use the provided [translations](/material-ui/guides/localization/).
     * @default 'Clear'
     */
    clearText?: string;
    /**
     * Override the default text for the *close popup*
...[6242 characters omitted]...
terface AutocompleteOwnerState<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
> extends ApplyColorInversion<AutocompleteOwnProps<T, Multiple, DisableClearable, FreeSolo>> {
  focused?: boolean;
  hasClearIcon?: boolean;
  hasPopupIcon?: boolean;
  hasOptions?: boolean;
  inputFocused?: boolean;
  popupOpen?: boolean;
}
487:          renderTags={(value, getTagProps) =>
488-            value
489-              .filter((x, index) => index === 1)
490-              .map((option, index) => (
491-                <Chip key={index} endDecorator={<ChipDelete {...getTagProps({ index })} />}>
492-                  {option.title}
493-                </Chip>
494-              ))
495-          }
496-          onChange={handleChange}
497-          autoFocus
498-          multiple
499-        />,
500-      );
501-      const textbox = screen.getByRole('combobox');
502-      const [firstSelectedValue] = screen.getAllByRole('button');
503-
504-      fireEvent.keyDown(textbox, { key: 'ArrowLeft' });
505-      // skip value "two"
506-      expect(firstSelectedValue).toHaveFocus();
507-
import * as React from 'react';
import Autocomplete, { AutocompleteOwnerState } from '@mui/joy/Autocomplete';
import { expectType } from '@mui/types';

const top100Films = [{ title: 'The Shawshank Redemption', year: 1994 }];

<Autocomplete options={[]} slotProps={{ listbox: { disablePortal: true } }} />;

<Autocomplete multiple placeholder="Favorites" options={[]} defaultValue={['a', 'b']} />;

<Autocomplete
  placeholder="Favorites"
  limitTags={2}
  options={top100Films}
  getOptionLabel={(option) => option.title}
  defaultValue={[top100Films[13], top100Films[12], top100Films[11]]}
  multiple
  sx={{ width: '500px' }}
/>;

<Autocomplete
  options={top100Films}
  slotProps={{
    clearIndicator: {
      color: 'danger',
      variant: 'outlined',
      size: 'sm',
    },
    popupIndicator: (ownerState) => ({
      color: ownerState.inputFocused ? 'danger' : 'neutral',
      variant: 'outlined',
      size: 'sm',
    }),
    listbox: {
      color: 'danger',
      variant: 'outlined',
      size: 'sm',
    },
    option: {
      color: 'danger',
      variant: 'outlined',
    },
  }}
/>;

<Autocomplete
  options={top100Films}
  slots={{
    root: 'div',
    wrapper: 'div',
    input: 'div',
    clearIndicator: 'div',
    popupIndicator: 'div',
    listbox: 'div',
    option: 'div',
    loading: 'div',
    noOptions: 'div',
    limitTag: 'div',
    startDecorator: 'div',
    endDecorator: 'div',
  }}
/>;

<Autocomplete
  options={top100Films}
  slotProps={{
    root: {
      component: 'div',
      'data-testid': 'test',
    },
    wrapper: {
      component: 'div',
      'data-testid': 'test',
    },
    input: {
      component: 'div',
      'data-testid': 'test',
    },
    clearIndicator: {
      component: 'div',
      'data-testid': 'test',
    },
    popupIndicator: {
      component: 'div',
      'data-testid': 'test',
    },
    listbox: {
      component: 'div',
      'data-testid': 'test',
    },
    option: {
      component: 'div',
      'data-testid': 'test',
    },
    loading: {
      component: 'div',
      'data-testid': 'test',
    },
    noOptions: {
      component: 'div',
      'data-testid': 'test',
    },
    limitTag: {
      component: 'div',
      'data-testid': 'test',
    },
    startDecorator: {
      component: 'div',
      'data-testid': 'test',
    },
    endDecorator: {
      component: 'div',
      'data-testid': 'test',
    },
  }}
/>;

<Autocomplete
  options={top100Films}
  slotProps={{
    root: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    wrapper: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    input: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    clearIndicator: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    popupIndicator: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    listbox: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    option: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    loading: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    noOptions: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    limitTag: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    startDecorator: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
    endDecorator: (ownerState) => {
      expectType<AutocompleteOwnerState<any, any, any, any>, typeof ownerState>(ownerState);
      return {
        'data-testid': 'test',
      };
    },
  }}
/>;
package.json:6:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
package.json:16:    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
package.json:17:    "docs:api:build": "ts-node ./packages/api-docs-builder/buildApi.ts",
package.json:48:    "test": "yarn eslint && yarn typescript && yarn test:coverage",
package.json:49:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:50:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:51:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:52:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
package.json:53:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
package.json:54:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
package.json:55:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
package.json:56:    "test:e2e:server": "serve test/e2e -p 5001",
package.json:57:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:58:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
package.json:59:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:60:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
package.json:61:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
package.json:62:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
package.json:63:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
package.json:64:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
package.json:65:    "test:regressions:server": "serve test/regressions -p 5001",
package.json:66:    "test:umd": "node packages/mui-material/test/umd/run.js",
package.json:67:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
package.json:68:    "test:argos": "node ./scripts/pushArgos.mjs",
package.json:69:    "typescript": "lerna run --no-bail --parallel typescript",
package.json:70:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
package.json:207:    "typescript": "^4.9.5",
package.json:251:    "test"
packages/mui-material/package.json:40:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-material/**/*.test.{js,ts,tsx}'",
packages/mui-material/package.json:41:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
packages/mui-material/package.json:42:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"
packages/mui-joy/package.json:36:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/mui-joy/**/*.test.{js,ts,tsx}'",
packages/mui-joy/package.json:37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
packages/mui-joy/package.json:38:    "typescript:module-augmentation": "node scripts/testModuleAugmentation.js"

~~~

#### 4. bash

~~~
cd /testbed; sed -n 375,570p packages/mui-material/src/Autocomplete/Autocomplete.js; sed -n 1055,1085p packages/mui-material/src/Autocomplete/Autocomplete.js; echo =====JOY; sed -n 265,440p packages/mui-joy/src/Autocomplete/Autocomplete.tsx; sed -n 625,675p packages/mui-joy/src/Autocomplete/Autocomplete.tsx; sed -n 1030,1060p packages/mui-joy/src/Autocomplete/Autocomplete.tsx
~~~

**Result 4**

~~~
exit code 0, 0.2s
  [`& .${autocompleteClasses.option}`]: {
    paddingLeft: 24,
  },
});

export { createFilterOptions };

const Autocomplete = React.forwardRef(function Autocomplete(inProps, ref) {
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
    PopperComponent = Popper,
    popupIcon = <ArrowDropDownIcon />,
    readOnly = false,
    renderGroup: renderGroupProp,
    renderInput,
    renderOption: renderOptionProp,
    renderTags,
    selectOnFocus = !props.freeSolo,
    size = 'medium',
    slotProps = {},
    value: valueProp,
    ...other
  } = props;
  /* eslint-enable @typescript-eslint/no-unused-vars */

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
    expanded,
    id,
    popupOpen,
    focused,
    focusedTag,
    anchorEl,
    setAnchorEl,
    inputValue,
    groupedOptions,
  } = useAutocomplete({ ...props, componentName: 'Autocomplete' });

  const hasClearIcon = !disableClearable && !disabled && dirty && !readOnly;
  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;

  const { onMouseDown: handleInputMouseDown } = getInputProps();
  const { ref: externalListboxRef } = ListboxProps ?? {};
  const { ref: listboxRef, ...otherListboxProps } = getListboxProps();

  const combinedListboxRef = useForkRef(listboxRef, externalListboxRef);

  // If you modify this, make sure to keep the `AutocompleteOwnerState` type in sync.
  const ownerState = {
    ...props,
    disablePortal,
    expanded,
    focused,
    fullWidth,
    hasClearIcon,
    hasPopupIcon,
    inputFocused: focusedTag === -1,
    popupOpen,
    size,
  };

  const classes = useUtilityClasses(ownerState);

  let startAdornment;

  if (multiple && value.length > 0) {
    const getCustomizedTagProps = (params) => ({
      className: classes.tag,
      disabled,
      ...getTagProps(params),
    });

    if (renderTags) {
      startAdornment = renderTags(value, getCustomizedTagProps, ownerState);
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
      <AutocompleteGroupLabel
        className={classes.groupLabel}
        ownerState={ownerState}
        component="div"
      >
        {params.group}
      </AutocompleteGroupLabel>
      <AutocompleteGroupUl className={classes.groupUl} ownerState={ownerState}>
        {params.children}
      </AutocompleteGroupUl>
    </li>
  );

  const renderGroup = renderGroupProp || defaultRenderGroup;
  const defaultRenderOption = (props2, option) => <li {...props2}>{getOptionLabel(option)}</li>;
  const renderOption = renderOptionProp || defaultRenderOption;

  const renderListOption = (option, index) => {
    const optionProps = getOptionProps({ option, index });

    return renderOption({ ...optionProps, className: classes.option }, option, {
      selected: optionProps['aria-selected'],
      index,
      inputValue,
    });
  };

  const clearIndicatorSlotProps = slotProps.clearIndicator ?? componentsProps.clearIndicator;
  const paperSlotProps = slotProps.paper ?? componentsProps.paper;
  const popperSlotProps = slotProps.popper ?? componentsProps.popper;
  const popupIndicatorSlotProps = slotProps.popupIndicator ?? componentsProps.popupIndicator;

  return (
    <React.Fragment>
      <AutocompleteRoot
        ref={ref}
  /**
   * Render the input.
   *
   * @param {object} params
   * @returns {ReactNode}
   */
  renderInput: PropTypes.func.isRequired,
  /**
   * Render the option, use `getOptionLabel` by default.
   *
   * @param {object} props The props to apply on the li element.
   * @param {T} option The option to render.
   * @param {object} state The state of the component.
   * @returns {ReactNode}
   */
  renderOption: PropTypes.func,
  /**
   * Render the selected value.
   *
   * @param {T[]} value The `value` provided to the component.
   * @param {function} getTagProps A tag props getter.
   * @param {object} ownerState The state of the Autocomplete component.
   * @returns {ReactNode}
   */
  renderTags: PropTypes.func,
  /**
   * If `true`, the input's text is selected on focus.
   * It helps the user clear the selected value.
   * @default !props.freeSolo
   */
  selectOnFocus: PropTypes.bool,
=====JOY
  T extends Partial<UseAutocompleteProps<any, undefined, undefined, undefined>>,
>({
  autoComplete,
  autoHighlight,
  autoSelect,
  blurOnSelect,
  clearOnBlur,
  clearOnEscape,
  defaultValue,
  disableCloseOnSelect,
  disabledItemsFocusable,
  disableListWrap,
  filterSelectedOptions,
  handleHomeEndKeys,
  includeInputInList,
  openOnFocus,
  selectOnFocus,
  ...other
}: T) => other as T;
/**
 *
 * Demos:
 *
 * - [Autocomplete](https://mui.com/joy-ui/react-autocomplete/)
 *
 * API:
 *
 * - [Autocomplete API](https://mui.com/joy-ui/api/autocomplete/)
 */
const Autocomplete = React.forwardRef(function Autocomplete(
  inProps,
  ref: React.ForwardedRef<HTMLDivElement>,
) {
  const props = useThemeProps<typeof inProps & { component?: React.ElementType }>({
    props: inProps,
    name: 'JoyAutocomplete',
  });

  const {
    'aria-describedby': ariaDescribedby,
    'aria-label': ariaLabel,
    'aria-labelledby': ariaLabelledby,
    autoFocus,
    clearIcon = <ClearIcon fontSize="md" />,
    clearText = 'Clear',
    closeText = 'Close',
    disableClearable = false,
    disabled: disabledProp,
    endDecorator,
    error: errorProp = false,
    filterOptions,
    forcePopupIcon = 'auto',
    freeSolo = false,
    getLimitTagsText = defaultLimitTagsText,
    getOptionDisabled,
    getOptionLabel = defaultGetOptionLabel,
    isOptionEqualToValue,
    groupBy,
    id,
    inputValue: inputValueProp,
    limitTags = -1,
    loading = false,
    loadingText = 'Loading…',
    multiple = false,
    name,
    noOptionsText = 'No options',
    onChange,
    onClose,
    onHighlightChange,
    onInputChange,
    onOpen,
    open,
    openText = 'Open',
    options,
    placeholder,
    popupIcon = <ArrowDropDownIcon />,
    readOnly = false,
    renderGroup = defaultRenderGroup,
    renderOption: renderOptionProp,
    renderTags,
    required,
    type,
    startDecorator,
    size: sizeProp = 'md',
    color: colorProp = 'neutral',
    variant = 'outlined',
    value: valueProp,
    component,
    slots = {},
    slotProps = {},
    ...otherProps
  } = props;
  const other = excludeUseAutocompleteParams(otherProps);

  const { getColor } = useColorInversion(variant);
  const formControl = React.useContext(FormControlContext);
  const error = inProps.error ?? formControl?.error ?? errorProp;
  const size = inProps.size ?? formControl?.size ?? sizeProp;
  const color = getColor(inProps.color, error ? 'danger' : formControl?.color ?? colorProp);
  const disabled = disabledProp ?? formControl?.disabled ?? false;

  const {
    getRootProps,
    getInputProps,
    getPopupIndicatorProps,
    getClearProps,
    getTagProps,
    getListboxProps,
    getOptionProps,
    value,
    dirty,
    popupOpen,
    focused,
    focusedTag,
    anchorEl,
    setAnchorEl,
    inputValue,
    groupedOptions,
  } = useAutocomplete({
    ...props,
    id: id ?? formControl?.htmlFor,
    componentName: 'Autocomplete',
    unstable_classNamePrefix: 'Joy',
    unstable_isActiveElementInListbox: defaultIsActiveElementInListbox,
  });

  const { onMouseDown: handleInputMouseDown } = getInputProps();
  const { onClick: handleRootOnClick } = getRootProps();
  const hasClearIcon = !disableClearable && !disabled && dirty && !readOnly;
  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;

  const ownerState = {
    ...props,
    value,
    disabled,
    focused,
    hasOptions: !!groupedOptions.length,
    hasClearIcon,
    hasPopupIcon,
    inputFocused: focusedTag === -1,
    popupOpen,
    size,
    color,
    variant,
  };

  const classes = useUtilityClasses(ownerState);
  const externalForwardedProps = { ...other, component, slots, slotProps };

  let selectedOptions;

  if (multiple && (value as Array<unknown>).length > 0) {
    const getCustomizedTagProps: AutocompleteRenderGetTagProps = (params) => {
      const { onDelete, ...tagProps } = getTagProps(params);
      return {
        disabled,
        size,
        onClick: onDelete,
        ...tagProps,
      };
    };

    if (renderTags) {
      selectedOptions = renderTags(value as Array<unknown>, getCustomizedTagProps, ownerState);
    } else {
      selectedOptions = (value as Array<unknown>).map((option, index) => {
        return (
          <Chip
            key={index}
            size={size}
            variant="soft"
            color={color === 'context' ? undefined : 'neutral'}
            endDecorator={<ChipDelete {...getCustomizedTagProps({ index })} />}
          >
            {getOptionLabel(option)}
          </Chip>
    const more = selectedOptions.length - limitTags;
    if (!focused && more > 0) {
      selectedOptions = selectedOptions.splice(0, limitTags);
      selectedOptions.push(
        <SlotLimitTag key={selectedOptions.length} {...limitTagProps}>
          {getLimitTagsText(more)}
        </SlotLimitTag>,
      );
    }
  }

  const [SlotOption, baseOptionProps] = useSlot('option', {
    className: classes.option,
    elementType: AutocompleteOption,
    externalForwardedProps,
    ownerState,
    getSlotOwnerState: (mergedProps) => ({
      variant: mergedProps.variant || 'plain',
      color: mergedProps.color || 'neutral',
      disableColorInversion: !listboxProps.disablePortal,
    }),
    additionalProps: {
      as: 'li',
    },
  });

  const defaultRenderOption = (optionProps: any, option: unknown) => (
    <SlotOption {...optionProps}>{getOptionLabel(option)}</SlotOption>
  );

  const renderOption = renderOptionProp || defaultRenderOption;

  const renderListOption = (option: unknown, index: number) => {
    const optionProps = getOptionProps({ option, index });

    return renderOption({ ...baseOptionProps, ...optionProps }, option, {
      // `aria-selected` prop will always by boolean, see useAutocomplete hook.
      selected: !!optionProps['aria-selected'],
      inputValue,
      ownerState,
    });
  };

  // Wait for `listboxProps` because `slotProps.listbox` could be a function.
  const modifiers = React.useMemo(
    () => [
      {
        name: 'offset',
        options: {
          offset: [0, 4],
        },
   * @param {AutocompleteRenderGroupParams} params The group to render.
   * @returns {ReactNode}
   */
  renderGroup: PropTypes.func,
  /**
   * Render the option, use `getOptionLabel` by default.
   *
   * @param {object} props The props to apply on the li element.
   * @param {T} option The option to render.
   * @param {object} state The state of the component.
   * @returns {ReactNode}
   */
  renderOption: PropTypes.func,
  /**
   * Render the selected value.
   *
   * @param {T[]} value The `value` provided to the component.
   * @param {function} getTagProps A tag props getter.
   * @param {object} ownerState The state of the Autocomplete component.
   * @returns {ReactNode}
   */
  renderTags: PropTypes.func,
  /**
   * If `true`, the `input` element is required.
   * The prop defaults to the value (`false`) inherited from the parent FormControl component.
   */
  required: PropTypes.bool,
  /**
   * The size of the component.
   * @default 'md'
   */

~~~

#### 5. bash

~~~
cd /testbed; grep -n "renderOption\|renderTags" -A14 docs/pages/material-ui/api/autocomplete.json docs/pages/joy-ui/api/autocomplete.json; grep -rn '"renderOption"\|"renderTags"' -A12 docs/translations/api-docs*/autocomplete/autocomplete.json | cut -c1-500; grep -n "renderOption\|RenderOptionState" -B2 -A8 packages/mui-joy/src/Autocomplete/AutocompleteProps.ts; git log --oneline -8 -- packages/mui-material/src/Autocomplete/Autocomplete.d.ts; git log --oneline -S"ownerState: AutocompleteOwnerState" --stat -- packages docs | head -40; sed -n 1,30p packages/mui-material/src/Autocomplete/Autocomplete.test.js; tail -40 packages/mui-material/src/Autocomplete/Autocomplete.test.js; sed -n 1,35p packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx; tail -40 packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx; grep -n "getOptionLabel\|renderOption" docs/data/material/components/autocomplete/autocomplete.md docs/data/joy/components/autocomplete/autocomplete.md
~~~

**Result 5**

~~~
exit code 0, 4.9s
docs/pages/material-ui/api/autocomplete.json:79:    "renderOption": { "type": { "name": "func" } },
docs/pages/material-ui/api/autocomplete.json:80:    "renderTags": { "type": { "name": "func" } },
docs/pages/material-ui/api/autocomplete.json-81-    "selectOnFocus": { "type": { "name": "bool" }, "default": "!props.freeSolo" },
docs/pages/material-ui/api/autocomplete.json-82-    "size": {
docs/pages/material-ui/api/autocomplete.json-83-      "type": {
docs/pages/material-ui/api/autocomplete.json-84-        "name": "union",
docs/pages/material-ui/api/autocomplete.json-85-        "description": "'small'<br>&#124;&nbsp;'medium'<br>&#124;&nbsp;string"
docs/pages/material-ui/api/autocomplete.json-86-      },
docs/pages/material-ui/api/autocomplete.json-87-      "default": "'medium'"
docs/pages/material-ui/api/autocomplete.json-88-    },
docs/pages/material-ui/api/autocomplete.json-89-    "slotProps": {
docs/pages/material-ui/api/autocomplete.json-90-      "type": {
docs/pages/material-ui/api/autocomplete.json-91-        "name": "shape",
docs/pages/material-ui/api/autocomplete.json-92-        "description": "{ clearIndicator?: object, paper?: object, popper?: object, popupIndicator?: object }"
docs/pages/material-ui/api/autocomplete.json-93-      },
docs/pages/material-ui/api/autocomplete.json-94-      "default": "{}"
--
docs/pages/joy-ui/api/autocomplete.json:62:    "renderOption": { "type": { "name": "func" } },
docs/pages/joy-ui/api/autocomplete.json:63:    "renderTags": { "type": { "name": "func" } },
docs/pages/joy-ui/api/autocomplete.json-64-    "required": { "type": { "name": "bool" } },
docs/pages/joy-ui/api/autocomplete.json-65-    "size": {
docs/pages/joy-ui/api/autocomplete.json-66-      "type": {
docs/pages/joy-ui/api/autocomplete.json-67-        "name": "union",
docs/pages/joy-ui/api/autocomplete.json-68-        "description": "'sm'<br>&#124;&nbsp;'md'<br>&#124;&nbsp;'lg'<br>&#124;&nbsp;string"
docs/pages/joy-ui/api/autocomplete.json-69-      },
docs/pages/joy-ui/api/autocomplete.json-70-      "default": "'md'"
docs/pages/joy-ui/api/autocomplete.json-71-    },
docs/pages/joy-ui/api/autocomplete.json-72-    "slotProps": {
docs/pages/joy-ui/api/autocomplete.json-73-      "type": {
docs/pages/joy-ui/api/autocomplete.json-74-        "name": "shape",
docs/pages/joy-ui/api/autocomplete.json-75-        "description": "{ clearIndicator?: func<br>&#124;&nbsp;object, endDecorator?: func<br>&#124;&nbsp;object, input?: func<br>&#124;&nbsp;object, limitTag?: func<br>&#124;&nbsp;object, listbox?: func<br>&#124;&nbsp;object, loading?: func<br>&#124;&nbsp;object, noOptions?: func<br>&#124;&nbsp;object, option?: func<br>&#124;&nbsp;object, popupIndicator?: func<br>&#124;&nbsp;object, root?: func<br>&#124;&nbsp;object, startDecorator?: func<br>&#124;&nbsp;object, wrapper?: func<br>&#124;&nbsp;object }"
docs/pages/joy-ui/api/autocomplete.json-76-      },
docs/pages/joy-ui/api/autocomplete.json-77-      "default": "{}"
docs/translations/api-docs-joy/autocomplete/autocomplete.json:45:    "renderOption": "Render the option, use <code>getOptionLabel</code> by default.<br><br><strong>Signature:</strong><br><code>function(props: object, option: T, state: object) =&gt; ReactNode</code><br><em>props:</em> The props to apply on the li element.<br><em>option:</em> The option to render.<br><em>state:</em> The state of the component.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json:46:    "renderTags": "Render the selected value.<br><br><strong>Signature:</strong><br><code>function(value: Array&lt;T&gt;, getTagProps: function, ownerState: object) =&gt; ReactNode</code><br><em>value:</em> The <code>value</code> provided to the component.<br><em>getTagProps:</em> A tag props getter.<br><em>ownerState:</em> The state of the Autocomplete component.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-47-    "required": "If <code>true</code>, the <code>input</code> element is required. The prop defaults to the value (<code>false</code>) inherited from the parent FormControl component.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-48-    "size": "The size of the component. To learn how to add custom sizes to the component, check out <a href=\"/joy-ui/customization/themed-components/#extend-sizes\">Themed components—Extend sizes</a>.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-49-    "slotProps": "The props used for each slot inside.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-50-    "slots": "The components used for each slot inside. See <a href=\"#slots\">Slots API</a> below for more details.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-51-    "startDecorator": "Leading adornment for this input.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-52-    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/getting-started/the-sx-prop/\">`sx` page</a> for more details.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-53-    "type": "Type of the <code>input</code> element. It should be <a href=\"https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types\">a valid HTML5 input type</a>.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-54-    "value": "The value of the autocomplete.<br>The value must have reference equality with the option in order to be selected. You can customize the equality behavior with the <code>isOptionEqualToValue</code> prop.",
docs/translations/api-docs-joy/autocomplete/autocomplete.json-55-    "variant": "The <a href=\"https://mui.com/joy-ui/main-features/global-variants/\">global variant</a> to use. To learn how to add your own variants, check out <a href=\"/joy-ui/customization/themed-components/#extend-variants\">Themed components—Extend variants</a>."
docs/translations/api-docs-joy/autocomplete/autocomplete.json-56-  },
docs/translations/api-docs-joy/autocomplete/autocomplete.json-57-  "classDescriptions": {
docs/translations/api-docs-joy/autocomplete/autocomplete.json-58-    "root": { "description": "Class name applied to the root element." },
--
docs/translations/api-docs/autocomplete/autocomplete.json:59:    "renderOption": "Render the option, use <code>getOptionLabel</code> by default.<br><br><strong>Signature:</strong><br><code>function(props: object, option: T, state: object) =&gt; ReactNode</code><br><em>props:</em> The props to apply on the li element.<br><em>option:</em> The option to render.<br><em>state:</em> The state of the component.",
docs/translations/api-docs/autocomplete/autocomplete.json:60:    "renderTags": "Render the selected value.<br><br><strong>Signature:</strong><br><code>function(value: Array&lt;T&gt;, getTagProps: function, ownerState: object) =&gt; ReactNode</code><br><em>value:</em> The <code>value</code> provided to the component.<br><em>getTagProps:</em> A tag props getter.<br><em>ownerState:</em> The state of the Autocomplete component.",
docs/translations/api-docs/autocomplete/autocomplete.json-61-    "selectOnFocus": "If <code>true</code>, the input&#39;s text is selected on focus. It helps the user clear the selected value.",
docs/translations/api-docs/autocomplete/autocomplete.json-62-    "size": "The size of the component.",
docs/translations/api-docs/autocomplete/autocomplete.json-63-    "slotProps": "The props used for each slot inside.",
docs/translations/api-docs/autocomplete/autocomplete.json-64-    "sx": "The system prop that allows defining system overrides as well as additional CSS styles. See the <a href=\"/system/getting-started/the-sx-prop/\">`sx` page</a> for more details.",
docs/translations/api-docs/autocomplete/autocomplete.json-65-    "value": "The value of the autocomplete.<br>The value must have reference equality with the option in order to be selected. You can customize the equality behavior with the <code>isOptionEqualToValue</code> prop."
docs/translations/api-docs/autocomplete/autocomplete.json-66-  },
docs/translations/api-docs/autocomplete/autocomplete.json-67-  "classDescriptions": {
docs/translations/api-docs/autocomplete/autocomplete.json-68-    "root": { "description": "Styles applied to the root element." },
docs/translations/api-docs/autocomplete/autocomplete.json-69-    "fullWidth": {
docs/translations/api-docs/autocomplete/autocomplete.json-70-      "description": "Styles applied to {{nodeName}} if {{conditions}}.",
docs/translations/api-docs/autocomplete/autocomplete.json-71-      "nodeName": "the root element",
docs/translations/api-docs/autocomplete/autocomplete.json-72-      "conditions": "<code>fullWidth={true}</code>"
111-};
112-
113:export interface AutocompleteRenderOptionState {
114-  inputValue: string;
115-  selected: boolean;
116-  ownerState: AutocompleteOwnerState<any, any, any, any>;
117-}
118-
119-export interface AutocompleteRenderGroupParams {
120-  key: string;
121-  group: string;
--
306-     * @returns {ReactNode}
307-     */
308:    renderOption?: (
309-      props: Omit<React.HTMLAttributes<HTMLLIElement>, 'color'>,
310-      option: T,
311:      state: AutocompleteRenderOptionState,
312-    ) => React.ReactNode;
313-    /**
314-     * Render the selected value.
315-     *
316-     * @param {T[]} value The `value` provided to the component.
317-     * @param {function} getTagProps A tag props getter.
318-     * @param {object} ownerState The state of the Autocomplete component.
319-     * @returns {ReactNode}
d5e8321d19 [Autocomplete] Accept external Listbox ref (#37325)
46cc4d2f04 [Autocomplete] Support `ChipComponent` type (#37112)
3ca7a1b042 [Autocomplete] Add `Mui-expanded` class (#33312)
a6d4d95dfc [Autocomplete] Adds `sx` prop to `ListboxProps` type (#36243)
315e74b325 [Autocomplete] Fix value type when `strictNullChecks` is `false` (#35367)
a276eb2c9f [Autocomplete] Add index to renderOption's AutocompleteRenderOptionState (#35578)
547b76032b [material-ui] Introduce the slots API (#34873)
931facf268 [Autocomplete] Extend `componentsProps` to include `popper` and `popupIndicator` slots (#33283)
warning: exhaustive rename detection was skipped due to too many files.
warning: you may want to set your diff.renameLimit variable to at least 8891 and retry the command.
00a0d5863e [Joy] Add `Autocomplete` component (#34315)
 .../mui-joy/src/Autocomplete/AutocompleteProps.ts  | 367 +++++++++++++++++++++
 1 file changed, 367 insertions(+)
6ad56c2cb3 [Autocomplete] Forward props to renderTags() (#32637)
 .../src/Autocomplete/Autocomplete.d.ts             | 24 +++++++++++++++++++++-
 1 file changed, 23 insertions(+), 1 deletion(-)
import * as React from 'react';
import PropTypes from 'prop-types';
import { expect } from 'chai';
import {
  describeConformance,
  act,
  createRenderer,
  fireEvent,
  screen,
  strictModeDoubleLoggingSuppressed,
} from 'test/utils';
import { spy } from 'sinon';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import TextField from '@mui/material/TextField';
import Chip, { chipClasses } from '@mui/material/Chip';
import Autocomplete, {
  autocompleteClasses as classes,
  createFilterOptions,
} from '@mui/material/Autocomplete';
import { paperClasses } from '@mui/material/Paper';
import { iconButtonClasses } from '@mui/material/IconButton';
import InputAdornment from '@mui/material/InputAdornment';
import Tooltip from '@mui/material/Tooltip';
import Box from '@mui/system/Box';

function checkHighlightIs(listbox, expected) {
  const focused = listbox.querySelector(`.${classes.focused}`);

  if (expected) {
    if (focused) {
      const textbox = screen.getByRole('combobox');
      fireEvent.keyDown(textbox, { key: 'ArrowDown' }); // open listbox

      expect(root).to.have.class(classes.expanded);
    });
  });

  // https://github.com/mui/material-ui/issues/36212
  it('should preserve scrollTop position of the listbox when adding new options on mobile', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) {
      this.skip();
    }
    function getOptions(count) {
      return Array(count)
        .fill('item')
        .map((value, i) => value + i);
    }

    const { getByRole, getAllByRole, setProps } = render(
      <Autocomplete
        open
        options={getOptions(5)}
        renderInput={(params) => <TextField {...params} />}
        ListboxProps={{ style: { maxHeight: '100px' } }}
      />,
    );
    const listbox = getByRole('listbox');

    expect(listbox).to.have.property('scrollTop', 0);

    const options = getAllByRole('option');
    act(() => {
      fireEvent.touchStart(options[1]);
      listbox.scrollBy(0, 60);
      setProps({ options: getOptions(10) });
    });

    expect(listbox).to.have.property('scrollTop', 60);
  });
});
import * as React from 'react';
import PropTypes from 'prop-types';
import { expect } from 'chai';
import { spy } from 'sinon';
import {
  describeConformance,
  createRenderer,
  screen,
  act,
  fireEvent,
  strictModeDoubleLoggingSuppressed,
  describeJoyColorInversion,
} from 'test/utils';
import Autocomplete, {
  autocompleteClasses as classes,
  createFilterOptions,
} from '@mui/joy/Autocomplete';
import AutocompleteListbox from '@mui/joy/AutocompleteListbox';
import Chip, { chipClasses } from '@mui/joy/Chip';
import ChipDelete from '@mui/joy/ChipDelete';
import Select from '@mui/joy/Select';
import Option from '@mui/joy/Option';
import { ThemeProvider, styled } from '@mui/joy/styles';

function checkHighlightIs(listbox: HTMLElement, expected: string | null) {
  const focused = listbox.querySelector(`.${classes.focused}`);

  if (expected) {
    if (focused) {
      expect(focused).to.have.text(expected);
    } else {
      // No options selected
      expect(null).to.equal(expected);
    }
  } else {

      const textbox = screen.getByRole('combobox');
      fireEvent.click(textbox);
      expect(textbox).toHaveFocus();

      act(() => {
        textbox.blur();
      });
      fireEvent.click(screen.queryByTitle('Open')!);

      expect(textbox).toHaveFocus();
    });

    it('should not open the popup', () => {
      render(<Autocomplete readOnly options={['one', 'two', 'three']} />);
      const textbox = screen.getByRole('combobox');
      fireEvent.mouseDown(textbox);
      expect(screen.queryByRole('listbox')).to.equal(null);
    });

    it('should not be able to delete the tag when multiple=true', () => {
      const { container } = render(
        <Autocomplete
          readOnly
          multiple
          defaultValue={['one', 'two']}
          options={['one', 'two', 'three']}
        />,
      );

      const textbox = screen.getByRole('combobox');
      act(() => {
        textbox.focus();
      });
      expect(container.querySelectorAll(`.${chipClasses.root}`)).to.have.length(2);
      fireEvent.keyDown(textbox, { key: 'Backspace' });
      expect(container.querySelectorAll(`.${chipClasses.root}`)).to.have.length(2);
    });
  });
});
docs/data/material/components/autocomplete/autocomplete.md:51:However, you can use different structures by providing a `getOptionLabel` prop.
docs/data/joy/components/autocomplete/autocomplete.md:55:However, you can use different structures by providing a `getOptionLabel` prop:
docs/data/joy/components/autocomplete/autocomplete.md:63:<Autocomplete getOptionLabel={option => option.title}>
docs/data/joy/components/autocomplete/autocomplete.md:68:To customize the appearance of the options, use `renderOption` prop in combination with the `AutocompleteOption` component as an option container.

~~~

**Solver note**

~~~
The renderTags precedent (#32637) guides the plan: Material will pass ownerState as a fourth argument, and I'm writing the tests first, since Joy's state.ownerState leaves out the default getOptionLabel.


~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.test.js",
 "old": "    expect(listbox).to.have.property('scrollTop', 60);\n  });\n});",
 "new": "    expect(listbox).to.have.property('scrollTop', 60);\n  });\n\n  describe('prop: renderOption', () => {\n    it('should pass getOptionLabel through ownerState in renderOption callback', () => {\n      render(\n        <Autocomplete\n          open\n          options={[{ name: 'test' }]}\n          getOptionLabel={(option) => option.name}\n          renderOption={(props, option, state, ownerState) => (\n            <li key={option.name} data-testid=\"optionLi\">\n              {ownerState.getOptionLabel(option)}\n            </li>\n          )}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n\n      expect(screen.getByTestId('optionLi')).to.have.text('test');\n    });\n\n    it('should pass the default getOptionLabel when the prop is not provided', () => {\n      render(\n        <Autocomplete\n          open\n          options={['one', { label: 'two' }]}\n          renderOption={(props, option, state, ownerState) => (\n            <li {...props}>{ownerState.getOptionLabel(option)}</li>\n          )}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n\n      expect(screen.getAllByRole('option').map((option) => option.textContent)).to.deep.equal([\n        'one',\n        'two',\n      ]);\n    });\n\n    it('should support a renderOption defined in the theme with getOptionLabel set per instance', () => {\n      const theme = createTheme({\n        components: {\n          MuiAutocomplete: {\n            defaultProps: {\n              renderOption: (props, option, state, ownerState) => (\n                <li {...props}>{`themed ${ownerState.getOptionLabel(option)}`}</li>\n              ),\n            },\n          },\n        },\n      });\n      render(\n        <ThemeProvider theme={theme}>\n          <Autocomplete\n            open\n            options={[{ name: 'one' }]}\n            getOptionLabel={(option) => option.name}\n            renderInput={(params) => <TextField {...params} />}\n          />\n        </ThemeProvider>,\n      );\n\n      expect(screen.getByRole('option')).to.have.text('themed one');\n    });\n\n    it('should keep the state argument and pass the component state as ownerState', () => {\n      const renderOption = spy((props, option) => <li {...props}>{option}</li>);\n      render(\n        <Autocomplete\n          open\n          value=\"one\"\n          options={['one']}\n          renderOption={renderOption}\n          renderInput={(params) => <TextField {...params} />}\n        />,\n      );\n\n      const [, option, state, ownerState] = renderOption.lastCall.args;\n      expect(option).to.equal('one');\n      expect(state).to.deep.equal({ selected: true, index: 0, inputValue: 'one' });\n      expect(ownerState).to.include({ size: 'medium', fullWidth: false, popupOpen: true });\n    });\n  });\n\n  it('should pass the default getOptionLabel through ownerState in renderTags callback', () => {\n    render(\n      <Autocomplete\n        multiple\n        value={[{ label: 'one' }]}\n        options={[{ label: 'one' }]}\n        isOptionEqualToValue={(option, value) => option.label === value.label}\n        renderTags={(value, getTagProps, ownerState) => (\n          <span data-testid=\"tags\">{value.map(ownerState.getOptionLabel).join()}</span>\n        )}\n        renderInput={(params) => <TextField {...params} />}\n      />,\n    );\n\n    expect(screen.getByTestId('tags')).to.have.text('one');\n  });\n});"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx",
 "old": "      fireEvent.keyDown(textbox, { key: 'Backspace' });\n      expect(container.querySelectorAll(`.${chipClasses.root}`)).to.have.length(2);\n    });\n  });\n});",
 "new": "      fireEvent.keyDown(textbox, { key: 'Backspace' });\n      expect(container.querySelectorAll(`.${chipClasses.root}`)).to.have.length(2);\n    });\n  });\n\n  describe('prop: renderOption', () => {\n    it('should pass getOptionLabel through ownerState in renderOption callback', () => {\n      render(\n        <Autocomplete\n          open\n          options={[{ name: 'test' }]}\n          getOptionLabel={(option) => option.name}\n          renderOption={(props, option, { ownerState }) => (\n            <li key={option.name} data-testid=\"optionLi\">\n              {ownerState.getOptionLabel(option)}\n            </li>\n          )}\n        />,\n      );\n\n      expect(screen.getByTestId('optionLi')).to.have.text('test');\n    });\n\n    it('should pass the default getOptionLabel when the prop is not provided', () => {\n      render(\n        <Autocomplete\n          open\n          options={['one', { label: 'two' }]}\n          renderOption={(props, option, { ownerState }) => (\n            <li {...props}>{ownerState.getOptionLabel(option)}</li>\n          )}\n        />,\n      );\n\n      expect(screen.getAllByRole('option').map((option) => option.textContent)).to.deep.equal([\n        'one',\n        'two',\n      ]);\n    });\n  });\n});"
}
~~~

**Result 7**

~~~
Edited /testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx",
 "old": "function AutocompleteComponentsProps() {",
 "new": "// Test for the ownerState argument of renderOption\n<MyAutocomplete\n  options={options}\n  renderOption={(props, option, state, ownerState) => {\n    expectType<AutocompleteOwnerState<Option, false, false, false, 'div'>, typeof ownerState>(\n      ownerState,\n    );\n    expectType<string, ReturnType<typeof ownerState.getOptionLabel>>(\n      ownerState.getOptionLabel(option),\n    );\n\n    return <li {...props}>{ownerState.getOptionLabel(option)}</li>;\n  }}\n  renderInput={() => null}\n/>;\n\nfunction AutocompleteComponentsProps() {"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/mui-material/src/Autocomplete/Autocomplete.test.js packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx 2>&1 | tail -90; grep -n \"getOptionLabel\\|FreeSoloValueMapping\" -B1 -A2 packages/mui-base/src/useAutocomplete/useAutocomplete.d.ts; cat packages/mui-base/src/useAutocomplete/index.d.ts; grep -n \"defaultGetOptionLabel =\" -A3 packages/mui-joy/src/Autocomplete/Autocomplete.tsx; sed -n 285,370p packages/mui-joy/src/Autocomplete/AutocompleteProps.ts",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 31.8s
    at callback (/testbed/test/utils/createRenderer.tsx:290:25)
    at traceSync (/testbed/test/utils/createRenderer.tsx:29:10)
    at render (/testbed/test/utils/createRenderer.tsx:289:38)
    at render (/testbed/test/utils/createRenderer.tsx:582:14)
    at Context.<anonymous> (/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx:2409:7)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:366:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:354:5)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:666:10)
    at /testbed/node_modules/mocha/lib/runner.js:789:12
    at next (/testbed/node_modules/mocha/lib/runner.js:581:14)
    at /testbed/node_modules/mocha/lib/runner.js:591:7
    at next (/testbed/node_modules/mocha/lib/runner.js:474:14)
    at Immediate._onImmediate (/testbed/node_modules/mocha/lib/runner.js:559:5)
    at processImmediate (node:internal/timers:466:21)

Stack:
    at VirtualConsole.<anonymous> (/testbed/node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
    at VirtualConsole.emit (node:events:513:28)
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:70:28)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:353:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:286:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:233:9)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:104:17)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:241:34)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4213:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:4277:31)
    at beginWork$1 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:27451:7)
    at performUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26557:12)
    at workLoopSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26466:5)
    at renderRootSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26434:7)
    at recoverFromConcurrentError (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25850:20)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26096:20)
    at flushSyncCallbacks (/testbed/node_modules/react-dom/cjs/react-dom.development.js:12042:22)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26959:3)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26682:5)
    at finishConcurrentRender (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25981:9)
    at performConcurrentWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25809:7)
    at flushActQueue (/testbed/node_modules/react/cjs/react.development.js:2667:24)
    at act (/testbed/node_modules/react/cjs/react.development.js:2582:11)
    at /testbed/node_modules/@testing-library/react/dist/act-compat.js:46:25
    at renderRoot (/testbed/node_modules/@testing-library/react/dist/pure.js:161:26)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:247:10)
    at callback (/testbed/test/utils/createRenderer.tsx:290:25)
    at traceSync (/testbed/test/utils/createRenderer.tsx:29:10)
    at render (/testbed/test/utils/createRenderer.tsx:289:38)
    at render (/testbed/test/utils/createRenderer.tsx:582:14)
    at Context.<anonymous> (/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx:2409:7)
    at processImmediate (node:internal/timers:466:21)

console.error message #3:
  The above error occurred in the <ForwardRef(Autocomplete)> component:

    at Autocomplete (/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.tsx:262:43)
    at Wrapper (/testbed/test/utils/createRenderer.tsx:399:7)

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://reactjs.org/link/error-boundaries to learn more about error boundaries.

Stack:
    at logCapturedError (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18687:23)
    at update.callback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18720:5)
    at callCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:13923:12)
    at commitUpdateQueue (/testbed/node_modules/react-dom/cjs/react-dom.development.js:13944:9)
    at commitLayoutEffectOnFiber (/testbed/node_modules/react-dom/cjs/react-dom.development.js:23391:13)
    at commitLayoutMountEffects_complete (/testbed/node_modules/react-dom/cjs/react-dom.development.js:24688:9)
    at commitLayoutEffects_begin (/testbed/node_modules/react-dom/cjs/react-dom.development.js:24674:7)
    at commitLayoutEffects (/testbed/node_modules/react-dom/cjs/react-dom.development.js:24612:3)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26823:5)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26682:5)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26117:3)
    at flushSyncCallbacks (/testbed/node_modules/react-dom/cjs/react-dom.development.js:12042:22)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26959:3)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26682:5)
    at finishConcurrentRender (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25981:9)
    at performConcurrentWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25809:7)
    at flushActQueue (/testbed/node_modules/react/cjs/react.development.js:2667:24)
    at act (/testbed/node_modules/react/cjs/react.development.js:2582:11)
    at /testbed/node_modules/@testing-library/react/dist/act-compat.js:46:25
    at renderRoot (/testbed/node_modules/@testing-library/react/dist/pure.js:161:26)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:247:10)
    at callback (/testbed/test/utils/createRenderer.tsx:290:25)
    at traceSync (/testbed/test/utils/createRenderer.tsx:29:10)
    at render (/testbed/test/utils/createRenderer.tsx:289:38)
    at render (/testbed/test/utils/createRenderer.tsx:582:14)
    at Context.<anonymous> (/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx:2409:7)
    at processImmediate (node:internal/timers:466:21)




13-  inputValue: string;
14:  getOptionLabel: (option: T) => string;
15-}
16-
--
27-
28:export type AutocompleteFreeSoloValueMapping<FreeSolo> = FreeSolo extends true ? string : never;
29-
30-export type AutocompleteValue<T, Multiple, DisableClearable, FreeSolo> = Multiple extends true
31:  ? Array<T | AutocompleteFreeSoloValueMapping<FreeSolo>>
32-  : DisableClearable extends true
33:  ? NonNullable<T | AutocompleteFreeSoloValueMapping<FreeSolo>>
34:  : T | null | AutocompleteFreeSoloValueMapping<FreeSolo>;
35-
36-export interface UseAutocompleteProps<
--
167-   */
168:  getOptionLabel?: (option: T | AutocompleteFreeSoloValueMapping<FreeSolo>) => string;
169-  /**
170-   * If provided, the options will be grouped under the returned string.
export { default } from './useAutocomplete';
export * from './useAutocomplete';
53:const defaultGetOptionLabel = (option) => option.label ?? option;
54-const defaultLimitTagsText = (more: string | number) => `+${more}`;
55-const defaultRenderGroup = (params: AutocompleteRenderGroupParams) => (
56-  <ListItem key={params.key} nested>
     * @default <ArrowDropDownIcon />
     */
    popupIcon?: React.ReactNode;
    /**
     * If `true`, the component becomes read-only. It is also supported in multiple tags where the tag cannot be deleted.
     * @default false
     */
    readOnly?: boolean;
    /**
     * Render the group.
     *
     * @param {AutocompleteRenderGroupParams} params The group to render.
     * @returns {ReactNode}
     */
    renderGroup?: (params: AutocompleteRenderGroupParams) => React.ReactNode;
    /**
     * Render the option, use `getOptionLabel` by default.
     *
     * @param {object} props The props to apply on the li element.
     * @param {T} option The option to render.
     * @param {object} state The state of the component.
     * @returns {ReactNode}
     */
    renderOption?: (
      props: Omit<React.HTMLAttributes<HTMLLIElement>, 'color'>,
      option: T,
      state: AutocompleteRenderOptionState,
    ) => React.ReactNode;
    /**
     * Render the selected value.
     *
     * @param {T[]} value The `value` provided to the component.
     * @param {function} getTagProps A tag props getter.
     * @param {object} ownerState The state of the Autocomplete component.
     * @returns {ReactNode}
     */
    renderTags?: (
      value: T[],
      getTagProps: AutocompleteRenderGetTagProps,
      ownerState: AutocompleteOwnerState<T, Multiple, DisableClearable, FreeSolo>,
    ) => React.ReactNode;
    /**
     * If `true`, the `input` element is required.
     * The prop defaults to the value (`false`) inherited from the parent FormControl component.
     */
    required?: boolean;
    /**
     * The size of the component.
     * @default 'md'
     */
    size?: OverridableStringUnion<'sm' | 'md' | 'lg', AutocompletePropsSizeOverrides>;
    /**
     * Leading adornment for this input.
     */
    startDecorator?: React.ReactNode;
    /**
     * The system prop that allows defining system overrides as well as additional CSS styles.
     */
    sx?: SxProps;
    /**
     * The [global variant](https://mui.com/joy-ui/main-features/global-variants/) to use.
     * @default 'outlined'
     */
    variant?: OverridableStringUnion<VariantProp, AutocompletePropsVariantOverrides>;
  };

/**
 * AutocompleteProps signature:
 * @template T
 * @param {string | object} T The option structure, must be a string or an object (by default, only accepts objects with { label: string } )
 * @param {boolean | undefined} Multiple If your component is set with property multiple as true
 * @param {boolean | undefined} DisableClearable If your component is set with property disableClearable as true
 * @param {boolean | undefined} FreeSolo If your component is set with property freeSolo as true
 */
export interface AutocompleteProps<
  T,
  Multiple extends boolean | undefined,
  DisableClearable extends boolean | undefined,
  FreeSolo extends boolean | undefined,
> extends AutocompleteOwnProps<T, Multiple, DisableClearable, FreeSolo>,
    Omit<React.HTMLAttributes<HTMLDivElement>, 'defaultValue' | 'onChange' | 'children' | 'color'> {
  /**
   * Type of the `input` element. It should be [a valid HTML5 input type](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Form_%3Cinput%3E_types).
   */
  type?: string;
  onKeyDown?: (

~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.js",
 "old": "    fullWidth,\n    hasClearIcon,\n    hasPopupIcon,\n    inputFocused: focusedTag === -1,",
 "new": "    fullWidth,\n    getOptionLabel,\n    hasClearIcon,\n    hasPopupIcon,\n    inputFocused: focusedTag === -1,"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.js",
 "old": "    return renderOption({ ...optionProps, className: classes.option }, option, {\n      selected: optionProps['aria-selected'],\n      index,\n      inputValue,\n    });",
 "new": "    return renderOption(\n      { ...optionProps, className: classes.option },\n      option,\n      {\n        selected: optionProps['aria-selected'],\n        index,\n        inputValue,\n      },\n      ownerState,\n    );"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.js",
 "old": "   * @param {object} state The state of the component.\n",
 "new": "   * @param {object} state The state of each option.\n   * @param {object} ownerState The state of the Autocomplete component.\n"
}
~~~

**Result 12**

~~~
`old` matches 2 places. Add surrounding lines, or set replace_all.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.d.ts",
 "old": "   * @param {object} state The state of the component.\n   * @returns {ReactNode}\n   */\n  renderOption?: (\n    props: React.HTMLAttributes<HTMLLIElement>,\n    option: T,\n    state: AutocompleteRenderOptionState,\n  ) => React.ReactNode;",
 "new": "   * @param {object} state The state of each option.\n   * @param {object} ownerState The state of the Autocomplete component.\n   * @returns {ReactNode}\n   */\n  renderOption?: (\n    props: React.HTMLAttributes<HTMLLIElement>,\n    option: T,\n    state: AutocompleteRenderOptionState,\n    ownerState: AutocompleteOwnerState<T, Multiple, DisableClearable, FreeSolo, ChipComponent>,\n  ) => React.ReactNode;"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.d.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.d.ts",
 "old": "  fullWidth: boolean;\n  hasClearIcon: boolean;",
 "new": "  fullWidth: boolean;\n  getOptionLabel: NonNullable<\n    UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>['getOptionLabel']\n  >;\n  hasClearIcon: boolean;"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.d.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.tsx",
 "old": "    focused,\n    hasOptions: !!groupedOptions.length,",
 "new": "    focused,\n    getOptionLabel,\n    hasOptions: !!groupedOptions.length,"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/mui-joy/src/Autocomplete/Autocomplete.tsx (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts",
 "old": "  focused?: boolean;\n  hasClearIcon?: boolean;",
 "new": "  focused?: boolean;\n  getOptionLabel: NonNullable<\n    UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>['getOptionLabel']\n  >;\n  hasClearIcon?: boolean;"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/docs/translations/api-docs/autocomplete/autocomplete.json",
 "old": "option: T, state: object) =&gt; ReactNode</code><br><em>props:</em> The props to apply on the li element.<br><em>option:</em> The option to render.<br><em>state:</em> The state of the component.\",",
 "new": "option: T, state: object, ownerState: object) =&gt; ReactNode</code><br><em>props:</em> The props to apply on the li element.<br><em>option:</em> The option to render.<br><em>state:</em> The state of each option.<br><em>ownerState:</em> The state of the Autocomplete component.\","
}
~~~

**Result 17**

~~~
Edited /testbed/docs/translations/api-docs/autocomplete/autocomplete.json (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/mui-material/src/Autocomplete/Autocomplete.test.js packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx 2>&1 | tail -30; npx prettier --check $(git diff --name-only | grep Autocomplete) ; npx eslint --ext .js,.ts,.tsx packages/mui-material/src/Autocomplete packages/mui-joy/src/Autocomplete; git diff --stat",
 "timeout_s": 900
}
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; for p in mui-material mui-joy; do echo == $p; (cd packages/$p && time npx tsc -p tsconfig.json --noEmit 2>&1 | head -30); done",
 "timeout_s": 1800
}
~~~

**Result 18**

~~~
exit code 0, 36.6s
    at validateProperties$2 (/testbed/node_modules/react-dom/cjs/react-dom.development.js:3827:3)
    at validatePropertiesInDevelopment (/testbed/node_modules/react-dom/cjs/react-dom.development.js:9541:5)
    at setInitialProperties (/testbed/node_modules/react-dom/cjs/react-dom.development.js:9830:5)
    at finalizeInitialChildren (/testbed/node_modules/react-dom/cjs/react-dom.development.js:10950:3)
    at completeWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:22193:17)
    at completeUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26596:16)
    at performUnitOfWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26568:5)
    at workLoopSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26466:5)
    at renderRootSync (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26434:7)
    at performSyncWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26085:20)
    at flushSyncCallbacks (/testbed/node_modules/react-dom/cjs/react-dom.development.js:12042:22)
    at commitRootImpl (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26959:3)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:26682:5)
    at finishConcurrentRender (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25981:9)
    at performConcurrentWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:25809:7)
    at flushActQueue (/testbed/node_modules/react/cjs/react.development.js:2667:24)
    at act (/testbed/node_modules/react/cjs/react.development.js:2582:11)
    at /testbed/node_modules/@testing-library/react/dist/act-compat.js:46:25
    at renderRoot (/testbed/node_modules/@testing-library/react/dist/pure.js:161:26)
    at render (/testbed/node_modules/@testing-library/react/dist/pure.js:247:10)
    at callback (/testbed/test/utils/createRenderer.tsx:290:25)
    at traceSync (/testbed/test/utils/createRenderer.tsx:29:10)
    at render (/testbed/test/utils/createRenderer.tsx:289:38)
    at render (/testbed/test/utils/createRenderer.tsx:582:14)
    at Context.<anonymous> (/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx:2409:7)
    at processImmediate (node:internal/timers:466:21)




Checking formatting...
All matched files use Prettier code style!
 .../api-docs/autocomplete/autocomplete.json        |     2 +-
 package.json                                       |    11 +-
 .../mui-joy/src/Autocomplete/Autocomplete.test.tsx |    36 +
 packages/mui-joy/src/Autocomplete/Autocomplete.tsx |     1 +
 .../mui-joy/src/Autocomplete/AutocompleteProps.ts  |     3 +
 .../src/Autocomplete/Autocomplete.d.ts             |     7 +-
 .../mui-material/src/Autocomplete/Autocomplete.js  |    16 +-
 .../src/Autocomplete/Autocomplete.spec.tsx         |    16 +
 .../src/Autocomplete/Autocomplete.test.js          |    99 +
 yarn.lock                                          | 29991 ++++++++++---------
 10 files changed, 15914 insertions(+), 14268 deletions(-)

~~~

**Result 19**

~~~
exit code 0, 85.7s
== mui-material
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3186,14): error TS2300: Duplicate identifier 'LibraryManagedAttributes'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3200,13): error TS2717: Subsequent property declarations must have the same type.  Property 'a' must be of type 'DetailedHTMLProps<AnchorHTMLAttributes<HTMLAnchorElement>, HTMLAnchorElement>', but here has type 'DetailedHTMLProps<AnchorHTMLAttributes<HTMLAnchorElement>, HTMLAnchorElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3201,13): error TS2717: Subsequent property declarations must have the same type.  Property 'abbr' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3202,13): error TS2717: Subsequent property declarations must have the same type.  Property 'address' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3203,13): error TS2717: Subsequent property declarations must have the same type.  Property 'area' must be of type 'DetailedHTMLProps<AreaHTMLAttributes<HTMLAreaElement>, HTMLAreaElement>', but here has type 'DetailedHTMLProps<AreaHTMLAttributes<HTMLAreaElement>, HTMLAreaElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3204,13): error TS2717: Subsequent property declarations must have the same type.  Property 'article' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3205,13): error TS2717: Subsequent property declarations must have the same type.  Property 'aside' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3206,13): error TS2717: Subsequent property declarations must have the same type.  Property 'audio' must be of type 'DetailedHTMLProps<AudioHTMLAttributes<HTMLAudioElement>, HTMLAudioElement>', but here has type 'DetailedHTMLProps<AudioHTMLAttributes<HTMLAudioElement>, HTMLAudioElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3207,13): error TS2717: Subsequent property declarations must have the same type.  Property 'b' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3208,13): error TS2717: Subsequent property declarations must have the same type.  Property 'base' must be of type 'DetailedHTMLProps<BaseHTMLAttributes<HTMLBaseElement>, HTMLBaseElement>', but here has type 'DetailedHTMLProps<BaseHTMLAttributes<HTMLBaseElement>, HTMLBaseElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3209,13): error TS2717: Subsequent property declarations must have the same type.  Property 'bdi' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3210,13): error TS2717: Subsequent property declarations must have the same type.  Property 'bdo' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3211,13): error TS2717: Subsequent property declarations must have the same type.  Property 'big' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3212,13): error TS2717: Subsequent property declarations must have the same type.  Property 'blockquote' must be of type 'DetailedHTMLProps<BlockquoteHTMLAttributes<HTMLQuoteElement>, HTMLQuoteElement>', but here has type 'DetailedHTMLProps<BlockquoteHTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3213,13): error TS2717: Subsequent property declarations must have the same type.  Property 'body' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLBodyElement>, HTMLBodyElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLBodyElement>, HTMLBodyElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3214,13): error TS2717: Subsequent property declarations must have the same type.  Property 'br' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLBRElement>, HTMLBRElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLBRElement>, HTMLBRElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3215,13): error TS2717: Subsequent property declarations must have the same type.  Property 'button' must be of type 'DetailedHTMLProps<ButtonHTMLAttributes<HTMLButtonElement>, HTMLButtonElement>', but here has type 'DetailedHTMLProps<ButtonHTMLAttributes<HTMLButtonElement>, HTMLButtonElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3216,13): error TS2717: Subsequent property declarations must have the same type.  Property 'canvas' must be of type 'DetailedHTMLProps<CanvasHTMLAttributes<HTMLCanvasElement>, HTMLCanvasElement>', but here has type 'DetailedHTMLProps<CanvasHTMLAttributes<HTMLCanvasElement>, HTMLCanvasElement>'.
.
...[4435 characters omitted]...
dex.d.ts(3200,13): error TS2717: Subsequent property declarations must have the same type.  Property 'a' must be of type 'DetailedHTMLProps<AnchorHTMLAttributes<HTMLAnchorElement>, HTMLAnchorElement>', but here has type 'DetailedHTMLProps<AnchorHTMLAttributes<HTMLAnchorElement>, HTMLAnchorElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3201,13): error TS2717: Subsequent property declarations must have the same type.  Property 'abbr' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3202,13): error TS2717: Subsequent property declarations must have the same type.  Property 'address' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3203,13): error TS2717: Subsequent property declarations must have the same type.  Property 'area' must be of type 'DetailedHTMLProps<AreaHTMLAttributes<HTMLAreaElement>, HTMLAreaElement>', but here has type 'DetailedHTMLProps<AreaHTMLAttributes<HTMLAreaElement>, HTMLAreaElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3204,13): error TS2717: Subsequent property declarations must have the same type.  Property 'article' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3205,13): error TS2717: Subsequent property declarations must have the same type.  Property 'aside' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3206,13): error TS2717: Subsequent property declarations must have the same type.  Property 'audio' must be of type 'DetailedHTMLProps<AudioHTMLAttributes<HTMLAudioElement>, HTMLAudioElement>', but here has type 'DetailedHTMLProps<AudioHTMLAttributes<HTMLAudioElement>, HTMLAudioElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3207,13): error TS2717: Subsequent property declarations must have the same type.  Property 'b' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3208,13): error TS2717: Subsequent property declarations must have the same type.  Property 'base' must be of type 'DetailedHTMLProps<BaseHTMLAttributes<HTMLBaseElement>, HTMLBaseElement>', but here has type 'DetailedHTMLProps<BaseHTMLAttributes<HTMLBaseElement>, HTMLBaseElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3209,13): error TS2717: Subsequent property declarations must have the same type.  Property 'bdi' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3210,13): error TS2717: Subsequent property declarations must have the same type.  Property 'bdo' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3211,13): error TS2717: Subsequent property declarations must have the same type.  Property 'big' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3212,13): error TS2717: Subsequent property declarations must have the same type.  Property 'blockquote' must be of type 'DetailedHTMLProps<BlockquoteHTMLAttributes<HTMLQuoteElement>, HTMLQuoteElement>', but here has type 'DetailedHTMLProps<BlockquoteHTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3213,13): error TS2717: Subsequent property declarations must have the same type.  Property 'body' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLBodyElement>, HTMLBodyElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLBodyElement>, HTMLBodyElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3214,13): error TS2717: Subsequent property declarations must have the same type.  Property 'br' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLBRElement>, HTMLBRElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLBRElement>, HTMLBRElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3215,13): error TS2717: Subsequent property declarations must have the same type.  Property 'button' must be of type 'DetailedHTMLProps<ButtonHTMLAttributes<HTMLButtonElement>, HTMLButtonElement>', but here has type 'DetailedHTMLProps<ButtonHTMLAttributes<HTMLButtonElement>, HTMLButtonElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3216,13): error TS2717: Subsequent property declarations must have the same type.  Property 'canvas' must be of type 'DetailedHTMLProps<CanvasHTMLAttributes<HTMLCanvasElement>, HTMLCanvasElement>', but here has type 'DetailedHTMLProps<CanvasHTMLAttributes<HTMLCanvasElement>, HTMLCanvasElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3217,13): error TS2717: Subsequent property declarations must have the same type.  Property 'caption' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3218,13): error TS2717: Subsequent property declarations must have the same type.  Property 'cite' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3219,13): error TS2717: Subsequent property declarations must have the same type.  Property 'code' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3220,13): error TS2717: Subsequent property declarations must have the same type.  Property 'col' must be of type 'DetailedHTMLProps<ColHTMLAttributes<HTMLTableColElement>, HTMLTableColElement>', but here has type 'DetailedHTMLProps<ColHTMLAttributes<HTMLTableColElement>, HTMLTableColElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3221,13): error TS2717: Subsequent property declarations must have the same type.  Property 'colgroup' must be of type 'DetailedHTMLProps<ColgroupHTMLAttributes<HTMLTableColElement>, HTMLTableColElement>', but here has type 'DetailedHTMLProps<ColgroupHTMLAttributes<HTMLTableColElement>, HTMLTableColElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3222,13): error TS2717: Subsequent property declarations must have the same type.  Property 'data' must be of type 'DetailedHTMLProps<DataHTMLAttributes<HTMLDataElement>, HTMLDataElement>', but here has type 'DetailedHTMLProps<DataHTMLAttributes<HTMLDataElement>, HTMLDataElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3223,13): error TS2717: Subsequent property declarations must have the same type.  Property 'datalist' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLDataListElement>, HTMLDataListElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLDataListElement>, HTMLDataListElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3224,13): error TS2717: Subsequent property declarations must have the same type.  Property 'dd' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3225,13): error TS2717: Subsequent property declarations must have the same type.  Property 'del' must be of type 'DetailedHTMLProps<DelHTMLAttributes<HTMLModElement>, HTMLModElement>', but here has type 'DetailedHTMLProps<DelHTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3226,13): error TS2717: Subsequent property declarations must have the same type.  Property 'details' must be of type 'DetailedHTMLProps<DetailsHTMLAttributes<HTMLDetailsElement>, HTMLDetailsElement>', but here has type 'DetailedHTMLProps<DetailsHTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3227,13): error TS2717: Subsequent property declarations must have the same type.  Property 'dfn' must be of type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>', but here has type 'DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>'.
../../node_modules/@types/enzyme/node_modules/@types/react/index.d.ts(3228,13): error TS2717: Subsequent property declarations must have the same type.  Property 'dialog' must be of type 'DetailedHTMLProps<DialogHTMLAttributes<HTMLDialogElement>, HTMLDialogElement>', but here has type 'DetailedHTMLProps<DialogHTMLAttributes<HTMLDialogElement>, HTMLDialogElement>'.

real	0m40.334s
user	0m50.906s
sys	0m2.245s

~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/mui-material/src/Autocomplete/Autocomplete.js",
 "old": "   * @param {object} state The state of the component.\n   * @returns {ReactNode}\n   */\n  renderOption: PropTypes.func,",
 "new": "   * @param {object} state The state of each option.\n   * @param {object} ownerState The state of the Autocomplete component.\n   * @returns {ReactNode}\n   */\n  renderOption: PropTypes.func,"
}
~~~

**Result 20**

~~~
Edited /testbed/packages/mui-material/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; grep -n \"state The state of the component\" -B3 -A3 packages/mui-material/src/Autocomplete/Autocomplete.js; for p in mui-material mui-joy; do echo == $p; (cd packages/$p && npx tsc -p tsconfig.json --noEmit 2>&1 | grep -v \"@types/enzyme\" | cut -c1-600 | grep -v '^ ' | head -40); done",
 "timeout_s": 1800
}
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; for f in packages/mui-material/src/Autocomplete/Autocomplete.test.js packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx; do NODE_ENV=test npx mocha --reporter dot $f > /tmp/o.txt 2>&1; echo \"$f exit $?\"; NODE_ENV=test npx mocha --reporter json $f 2>/dev/null > /tmp/o.json; node -e '\nconst s=require(\"fs\").readFileSync(\"/tmp/o.json\",\"utf8\");const j=JSON.parse(s.slice(s.indexOf(\"{\\n  \\\"stats\\\"\")));console.log(j.stats.passes,j.stats.failures);j.failures.forEach(t=>console.log(t.fullTitle,\"|\",(t.err.message||\"\").slice(0,300)));j.passes.filter(t=>/getOptionLabel|renderOption/.test(t.fullTitle)).forEach(t=>console.log(\"PASS\",t.fullTitle))'; done",
 "timeout_s": 900
}
~~~

**Result 21**

~~~
exit code 0, 68.7s
843-   *
844-   * @default createFilterOptions()
845-   * @param {T[]} options The options to render.
846:   * @param {object} state The state of the component.
847-   * @returns {T[]}
848-   */
849-  filterOptions: PropTypes.func,
== mui-material
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/react/ts5.0/index.d.ts(3190,19): error TS2320: Interface 'Element' cannot simultaneously extend types 'ReactElement<any, any>' and 'ReactElement<any, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3199,14): error TS2300: Duplicate identifier 'LibraryManagedAttributes'.
../../test/utils/createMount.tsx(88,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(106,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(112,7): error TS2769: No overload matches this call.
== mui-joy
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
../../node_modules/@types/react/ts5.0/index.d.ts(3190,19): error TS2320: Interface 'Element' cannot simultaneously extend types 'ReactElement<any, any>' and 'ReactElement<any, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3191,19): error TS2320: Interface 'ElementClass' cannot simultaneously extend types 'Component<any, {}, any>' and 'Component<any, {}, any>'.
../../node_modules/@types/react/ts5.0/index.d.ts(3199,14): error TS2300: Duplicate identifier 'LibraryManagedAttributes'.
../../test/utils/createMount.tsx(88,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(106,16): error TS2339: Property 'unmountComponentAtNode' does not exist on type 'typeof import("/testbed/node_modules/@types/react-dom/index")'.
../../test/utils/createMount.tsx(112,7): error TS2769: No overload matches this call.

~~~

**Result 22**

~~~
exit code 0, 54.5s
packages/mui-material/src/Autocomplete/Autocomplete.test.js exit 0
160 0
PASS <Autocomplete /> should pass the default getOptionLabel through ownerState in renderTags callback
PASS <Autocomplete /> warnings warn if getOptionLabel do not return a string
PASS <Autocomplete /> prop: getOptionLabel is considered for falsy values when filtering the list of options
PASS <Autocomplete /> prop: getOptionLabel is not considered for nullish values when filtering the list of options
PASS <Autocomplete /> prop: getOptionLabel should update the input value when getOptionLabel changes
PASS <Autocomplete /> prop: getOptionLabel should not update the input value when users is focusing
PASS <Autocomplete /> prop: getOptionLabel should not throw error when nested options are provided
PASS <Autocomplete /> prop: renderOption should pass getOptionLabel through ownerState in renderOption callback
PASS <Autocomplete /> prop: renderOption should pass the default getOptionLabel when the prop is not provided
PASS <Autocomplete /> prop: renderOption should support a renderOption defined in the theme with getOptionLabel set per instance
PASS <Autocomplete /> prop: renderOption should keep the state argument and pass the component state as ownerState
packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx exit 1
150 1
Joy <Autocomplete /> prop: renderOption should pass the default getOptionLabel when the prop is not provided | Expected test not to call console.error() but instead received 1 calls.

If the warning is expected, test for it explicitly by using the toErrorDev() matcher.
Test location:
  /testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx

console.error message #1:
  Warning: React does not recog
PASS Joy <Autocomplete /> warnings warn if getOptionLabel do not return a string
PASS Joy <Autocomplete /> prop: getOptionLabel is considered for falsy values when filtering the list of options
PASS Joy <Autocomplete /> prop: getOptionLabel is not considered for nullish values when filtering the list of options
PASS Joy <Autocomplete /> prop: getOptionLabel should update the input value when getOptionLabel changes
PASS Joy <Autocomplete /> prop: getOptionLabel should not update the input value when users is focusing
PASS Joy <Autocomplete /> prop: getOptionLabel should not throw error when nested options are provided
PASS Joy <Autocomplete /> prop: renderOption should pass getOptionLabel through ownerState in renderOption callback
PASS Joy <Autocomplete /> prop: renderOption should pass the default getOptionLabel when the prop is not provided

~~~

**Assistant**

~~~
The one remaining Joy failure comes from my test. Joy's option props are meant for `AutocompleteOption`, as its docs say, not a raw `<li>`. I'll correct the test.
~~~

#### 23. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx",
 "old": "            <li {...props}>{ownerState.getOptionLabel(option)}</li>",
 "new": "            <AutocompleteOption {...props}>{ownerState.getOptionLabel(option)}</AutocompleteOption>"
}
~~~

**Result 23**

~~~
Edited /testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx",
 "old": "import AutocompleteListbox from '@mui/joy/AutocompleteListbox';\n",
 "new": "import AutocompleteListbox from '@mui/joy/AutocompleteListbox';\nimport AutocompleteOption from '@mui/joy/AutocompleteOption';\n"
}
~~~

**Result 24**

~~~
Edited /testbed/packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --reporter dot packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx 2>&1 | tail -15; (cd packages/mui-joy && npx tsc -p tsconfig.json --noEmit | grep -i autocomplete); F=$(git diff --name-only | grep -i autocomplete); npx prettier --check $F; npx eslint --ext .js,.ts,.tsx packages/mui-material/src/Autocomplete packages/mui-joy/src/Autocomplete; grep -rln \"AutocompleteOwnerState\" docs packages --include=*.ts --include=*.tsx --exclude-dir=node_modules --exclude-dir=build; git diff -- packages/*/src/Autocomplete/Autocomplete.js packages/*/src/Autocomplete/*.d.ts packages/mui-joy/src/Autocomplete/Autocomplete.tsx packages/mui-joy/src/Autocomplete/AutocompleteProps.ts; git status --short",
 "timeout_s": 900
}
~~~

**Result 25**

~~~
exit code 0, 63.2s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  .......................,,,,,............................
  .,,.........................................,...........
  ..............................................

  150 passing (9s)
  8 pending

Checking formatting...
All matched files use Prettier code style!
packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
packages/mui-joy/src/Autocomplete/Autocomplete.spec.tsx
packages/mui-joy/src/Autocomplete/Autocomplete.tsx
packages/mui-joy/src/styles/extendTheme.spec.ts
packages/mui-joy/src/styles/components.d.ts
packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx
packages/mui-material/src/Autocomplete/Autocomplete.d.ts
diff --git a/packages/mui-joy/src/Autocomplete/Autocomplete.tsx b/packages/mui-joy/src/Autocomplete/Autocomplete.tsx
index ec666b5cf4..2ebb4ff06a 100644
--- a/packages/mui-joy/src/Autocomplete/Autocomplete.tsx
+++ b/packages/mui-joy/src/Autocomplete/Autocomplete.tsx
@@ -398,6 +398,7 @@ const Autocomplete = React.forwardRef(function Autocomplete(
     value,
     disabled,
     focused,
+    getOptionLabel,
     hasOptions: !!groupedOptions.length,
     hasClearIcon,
     hasPopupIcon,
diff --git a/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts b/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
index d38bef1d23..1b031284f8 100644
--- a/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
+++ b/packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
@@ -379,6 +379,9 @@ export interface AutocompleteOwnerState<
   FreeSolo extends boolean | undefined,
 > extends ApplyColorInversion<AutocompleteOwnProps<T, Multiple, DisableClearable, FreeSolo>> {
   focused?: boolean;
+  getOptionLabel: NonNullable<
+    UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>['getOptionLabel']
+  >;
   hasClearIcon?: boolean;
   hasPopupIcon?: boolean;
   hasOptions?: boolean;
diff --git a/packages/mui-material/src/Autocomplete/Autocomplete.d.ts b/packages/mui-material/src/Autocomplete/Autocomplete.d.ts
index a453c649cc..7bacf25378 100644
--- a/packages/mui-material/src/Autocomplete/Autocomplete.d.ts
+++ b/packages/mui-material/src/Autocomplete/Autocomplete.d.ts
@@ -35,6 +35,9 @@ export type AutocompleteOwnerState<
   expanded: boolean;
   focused: boolean;
   fullWidth: boolean;
+  getOptionLabel: NonNullable<
+    UseAutocompleteProps<T, Multiple, DisableClearable, FreeSolo>['getOptionLabel']
+  >;
   hasClearIcon: boolean;
   hasPopupIcon: boolean;
   inputFocused: boolean;
@@ -237,13 +240,15 @@ export interface AutocompleteProps<
    *
    * @param {object} props The props to apply on the li element.
    * @param {T} option The option to render.
-   * @param {object} state The state of the component.
+   * @param {object} state The state of each option.
+   * @param {object} ownerState The state of the Autocomplete component.
    * @returns {ReactNode}
    */
   renderOption?: (
     props: React.HTMLAttributes<HTMLLIElement>,
     option: T,
     state: AutocompleteRenderOptionState,
+    ownerState: AutocompleteOwnerState<T, Multiple, DisableClearable, FreeSolo, ChipComponent>,
   ) => React.ReactNode;
   /**
    * Render the selected value.
diff --git a/packages/mui-material/src/Autocomplete/Autocomplete.js b/packages/mui-material/src/Autocomplete/Autocomplete.js
index 853f3be7e2..7bd2ce7954 100644
--- a/packages/mui-material/src/Autocomplete/Autocomplete.js
+++ b/packages/mui-material/src/Autocomplete/Autocomplete.js
@@ -486,6 +486,7 @@ const Autocomplete = React.forwardRef(function Autocomplete(inProps, ref) {
     expanded,
     focused,
     fullWidth,
+    getOptionLabel,
     hasClearIcon,
     hasPopupIcon,
     inputFocused: focusedTag === -1,
@@ -552,11 +553,16 @@ const Autocomplete = React.forwardRef(function Autocomplete(inProps, ref) {
   const renderListOption = (option, index) => {
     const optionProps = getOptionProps({ option, index });

-    return renderOption({ ...optionProps, className: classes.option }, option, {
-      selected: optionProps['aria-selected'],
-      index,
-      inputValue,
-    });
+    return renderOption(
+      { ...optionProps, className: classes.option },
+      option,
+      {
+        selected: optionProps['aria-selected'],
+        index,
+        inputValue,
+      },
+      ownerState,
+    );
   };

   const clearIndicatorSlotProps = slotProps.clearIndicator ?? componentsProps.clearIndicator;
@@ -1064,7 +1070,8 @@ Autocomplete.propTypes /* remove-proptypes */ = {
    *
    * @param {object} props The props to apply on the li element.
    * @param {T} option The option to render.
-   * @param {object} state The state of the component.
+   * @param {object} state The state of each option.
+   * @param {object} ownerState The state of the Autocomplete component.
    * @returns {ReactNode}
    */
   renderOption: PropTypes.func,
 M docs/translations/api-docs/autocomplete/autocomplete.json
 M package.json
 M packages/mui-joy/src/Autocomplete/Autocomplete.test.tsx
 M packages/mui-joy/src/Autocomplete/Autocomplete.tsx
 M packages/mui-joy/src/Autocomplete/AutocompleteProps.ts
 M packages/mui-material/src/Autocomplete/Autocomplete.d.ts
 M packages/mui-material/src/Autocomplete/Autocomplete.js
 M packages/mui-material/src/Autocomplete/Autocomplete.spec.tsx
 M packages/mui-material/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
In Material UI's `Autocomplete`, `renderOption` now receives the component's whole `ownerState` as a fourth argument, the same object `renderTags` already gets. It always includes a usable `getOptionLabel`, so the issue's theme case works like this:

```tsx
renderOption: (props, option, state, ownerState) => (
  <li {...props}>{ownerState.getOptionLabel(option)}</li>
)
```

I passed the full state (the issue's second suggestion) rather than `getOptionLabel` alone, to match `renderTags`. The issue's literal example, which calls the fourth argument directly as `getOptionLabel(option)`, therefore becomes `ownerState.getOptionLabel(option)`.

**What changed**
- **Material UI:** `ownerState.getOptionLabel` is filled in even when the prop isn't set, falling back to the default label function. `renderTags` benefits from this too. The first three `renderOption` arguments are unchanged.
- **Joy UI:** `renderOption` already received `ownerState` inside its third argument, so I kept that signature. I only added the missing default `getOptionLabel`.
- **Types and docs:** `getOptionLabel` is now a required field on `AutocompleteOwnerState` in both packages, so TypeScript users don't need an undefined check. The prop descriptions and Material's API docs text are updated; I edited that JSON by hand rather than running the docs generator.

**Checks**
- The Autocomplete test files pass in both packages, including new tests for a custom label, the default label and a theme-level `renderOption`.
- ESLint and Prettier are clean.
- Type-checking either package still reports errors, but they are all in the installed React/enzyme type packages and `test/utils/createMount.tsx`. None are in the Autocomplete files.

`package.json`, `yarn.lock` and `custom-reporter.js` already showed as modified or untracked when I started, and I left them alone.
~~~

Session completed.
