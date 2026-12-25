# mui__material-ui-23701

Local evaluation result: resolved.

Submitted patch SHA-256: `1e07a362eb1ac788740aaa27ca6af6cec408806dd7986fe411061019c9d6c19a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; grep -rln "allowSameDateSelection\|validateDateRange\|DateRangeValidationError" --include=* packages docs --exclude-dir=node_modules --exclude-dir=build; cat packages/material-ui-lab/src/internal/pickers/date-utils.ts
~~~

**Result 1**

~~~
exit code 0, 0.8s
dfc94e03d [Box] Fix TypeScript issue when component prop is used (#23686)
bd774c50f [core] Remove unused classes (#23473)
75f7981b7 Bump stylelint from 13.7.2 to 13.8.0 (#23654)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-lab/src/DesktopDateRangePicker/DesktopDateRangePicker.tsx
packages/material-ui-lab/src/MobileDateRangePicker/MobileDateRangePicker.tsx
packages/material-ui-lab/src/DesktopDateTimePicker/DesktopDateTimePicker.tsx
packages/material-ui-lab/src/DayPicker/PickersCalendar.tsx
packages/material-ui-lab/src/internal/pickers/date-utils.ts
packages/material-ui-lab/src/DateRangePickerDay/DateRangePickerDay.tsx
packages/material-ui-lab/src/DatePicker/DatePicker.spec.tsx
packages/material-ui-lab/src/MobileDateTimePicker/MobileDateTimePicker.tsx
packages/material-ui-lab/src/PickersDay/PickersDay.tsx
packages/material-ui-lab/src/DateRangePicker/DateRangePicker.tsx
packages/material-ui-lab/src/DateRangePicker/DateRangePickerInput.tsx
packages/material-ui-lab/src/DateRangePicker/makeDateRangePicker.tsx
packages/material-ui-lab/src/StaticDateRangePicker/StaticDateRangePicker.tsx
packages/material-ui-lab/src/StaticDateTimePicker/StaticDateTimePicker.tsx
packages/material-ui-lab/src/DateTimePicker/DateTimePicker.tsx
import { RangeInput, NonEmptyDateRange, DateRange } from '../../DateRangePicker/RangeTypes';
import { arrayIncludes } from './utils';
import { ParsableDate } from './constants/prop-types';
import { BasePickerProps } from './typings/BasePicker';
import { DatePickerView } from './typings/Views';
import { MuiPickersAdapter } from './hooks/useUtils';

interface FindClosestDateParams<TDate> {
  date: TDate;
  utils: MuiPickersAdapter<TDate>;
  minDate: TDate;
  maxDate: TDate;
  disableFuture: boolean;
  disablePast: boolean;
  shouldDisableDate: (date: TDate) => boolean;
}

export const findClosestEnabledDate = <TDate>({
  date,
  utils,
  minDate,
  maxDate,
  disableFuture,
  disablePast,
  shouldDisableDate,
}: FindClosestDateParams<TDate>) => {
  const today = utils.startOfDay(utils.date()!);

  if (disablePast && utils.isBefore(minDate!, today)) {
    minDate = today;
  }

  if (disableFuture && utils.isAfter(maxDate, today)) {
    maxDate = today;
  }

  let forward: TDate | null = date;
  let backward: TDate | null = date;
  if (utils.isBefore(date, minDate)) {
    forward = utils.date(minDate);
    backward = null;
  }

  if (utils.isAfter(date, maxDate)) {
    if (backward) {
      backward = utils.date(maxDate);
    }

    forward = null;
  }

  while (forward || backward) {
    if (forward && utils.isAfter(forward, maxDate)) {
      forward = null;
    }
    if (backward && utils.isBefore(backward, minDate)) {
      backward = null;
    }

    if (forward) {
      if (!shouldDisableDate(forward)) {
        return forward;
      }
      forward = utils.addDays(forward, 1);
    }

    if (backward) {
      if (!shouldDisableDate(backward)) {
        return backward;
      }
      backward = utils.addDays(backward, -1);
    }
  }

  // fallback to today if no enabled days
  return utils.date();
};

export const isYearOnlyView = (views: readonly DatePickerView[]) =>
  views.length === 1 && views[0] === 'year';

export const isYearAndMonthViews = (views: readonly DatePickerView[]) =>
  views.length === 2 && arrayIncludes(views, 'month') && arrayIncludes(views, 'year');

export const getFormatAndMaskByViews = (
  views: readonly DatePickerView[],
  utils: MuiPickersAdapter,
) => {
  if (isYearOnlyView(views)) {
    return {
      mask: '____',
      inputFormat: utils.formats.year,
    };
  }

  if (isYearAndMonthViews(views)) {
    return {
      disableMaskedInput: true,
      inputFormat: utils.formats.monthAndYear,
    };
  }

  return {
    mask: '__/__/____',
    inputFormat: utils.formats.keyboardDate,
  };
};

export function parsePickerInputValue(
  utils: MuiPickersAdapter,
  { value }: BasePickerProps,
): unknown | null {
  const parsedValue = utils.date(value);

  return utils.isValid(parsedValue) ? parsedValue : null;
}

export function parseRangeInputValue<TDate>(
  utils: MuiPickersAdapter,
  { value = [null, null] }: BasePickerProps<RangeInput<TDate>, DateRange<TDate>>,
) {
  return value.map((date) =>
    !utils.isValid(date) || date === null ? null : utils.startOfDay(utils.date(date)),
  ) as DateRange<TDate>;
}

export const isRangeValid = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  range: DateRange<TDate> | null,
): range is NonEmptyDateRange<TDate> => {
  return Boolean(range && range[0] && range[1] && utils.isBefore(range[0], range[1]));
};

export const isWithinRange = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  day: TDate,
  range: DateRange<TDate> | null,
) => {
  return isRangeValid(utils, range) && utils.isWithinRange(day, range);
};

export const isStartOfRange = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  day: TDate,
  range: DateRange<TDate> | null,
) => {
  return isRangeValid(utils, range) && utils.isSameDay(day, range[0]!);
};

export const isEndOfRange = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  day: TDate,
  range: DateRange<TDate> | null,
) => {
  return isRangeValid(utils, range) && utils.isSameDay(day, range[1]!);
};

export interface DateValidationProps<TDate> {
  /**
   * Min selectable date. @DateIOType
   * @default Date(1900-01-01)
   */
  minDate?: TDate;
  /**
   * Max selectable date. @DateIOType
   * @default Date(2099-31-12)
   */
  maxDate?: TDate;
  /**
   * Disable specific date. @DateIOType
   */
  shouldDisableDate?: (day: TDate) => boolean;
  /**
   * Disable past dates.
   * @default false
   */
  disablePast?: boolean;
  /**
   * Disable future dates.
   * @default false
   */
  disableFuture?: boolean;
}

export const validateDate = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  value: TDate | ParsableDate,
  { minDate, maxDate, disableFuture, shouldDisableDate, disablePast }: DateValidationProps<TDate>,
) => {
  const now = utils.date()!;
  const date = utils.date(value);

  if (date === null) {
    return null;
  }

  switch (true) {
    case !utils.isValid(value):
      return 'invalidDate';

    case Boolean(shouldDisableDate && shouldDisableDate(date)):
      return 'shouldDisableDate';

    case Boolean(disableFuture && utils.isAfterDay(date, now)):
      return 'disableFuture';

    case Boolean(disablePast && utils.isBeforeDay(date, now)):
      return 'disablePast';

    case Boolean(minDate && utils.isBeforeDay(date, minDate)):
      return 'minDate';

    case Boolean(maxDate && utils.isAfterDay(date, maxDate)):
      return 'maxDate';

    default:
      return null;
  }
};

export type DateValidationError = ReturnType<typeof validateDate>;

type DateRangeValidationErrorValue = DateValidationError | 'invalidRange' | null;

export const validateDateRange = <TDate>(
  utils: MuiPickersAdapter<TDate>,
  value: RangeInput<TDate>,
  dateValidationProps: DateValidationProps<TDate>,
): [DateRangeValidationErrorValue, DateRangeValidationErrorValue] => {
  const [start, end] = value;

  // for partial input
  if (start === null || end === null) {
    return [null, null];
  }

  const dateValidations = [
    validateDate(utils, start, dateValidationProps),
    validateDate(utils, end, dateValidationProps),
  ] as [DateRangeValidationErrorValue, DateRangeValidationErrorValue];

  if (dateValidations[0] || dateValidations[1]) {
    return dateValidations;
  }

  if (!isRangeValid(utils, [utils.date(start), utils.date(end)])) {
    return ['invalidRange', 'invalidRange'];
  }

  return [null, null];
};

export type DateRangeValidationError = ReturnType<typeof validateDateRange>;

~~~

#### 2. bash

~~~
cd packages/material-ui-lab/src; ls DateRangePicker DateRangePickerDay internal/pickers; cat DateRangePicker/DateRangePicker.tsx DateRangePicker/makeDateRangePicker.tsx DateRangePicker/date-range-manager.ts 2>/dev/null; cat DateRangePicker/DateRangePicker.test.*; cat ../../../package.json | grep -n '"t\|"typescript\|"lint\|"docs:api\|"proptypes'
~~~

**Result 2**

~~~
exit code 0, 0.2s
DateRangePicker:
DateRangePicker.test.tsx
DateRangePicker.tsx
DateRangePickerInput.tsx
DateRangePickerToolbar.tsx
DateRangePickerView.tsx
DateRangePickerViewDesktop.tsx
DateRangePickerViewMobile.tsx
RangeTypes.ts
date-range-manager.test.ts
date-range-manager.ts
index.ts
makeDateRangePicker.tsx

DateRangePickerDay:
DateRangePickerDay.test.tsx
DateRangePickerDay.tsx
index.ts

internal/pickers:
KeyboardDateInput.tsx
Picker
PickersArrowSwitcher.tsx
PickersModalDialog.tsx
PickersPopper.tsx
PickersToolbar.tsx
PickersToolbarButton.tsx
PickersToolbarText.tsx
PureDateInput.tsx
ToolbarText.tsx
constants
date-utils.test.ts
date-utils.ts
hooks
test-utils.tsx
text-field-helper.test.ts
text-field-helper.ts
time-utils.ts
typings
utils.ts
withDateAdapterProp.tsx
withDefaultProps.tsx
wrappers
import PropTypes from 'prop-types';
import { ResponsiveTooltipWrapper } from '../internal/pickers/wrappers/ResponsiveWrapper';
import { makeDateRangePicker } from './makeDateRangePicker';

/**
 * @ignore - do not document.
 */
/* @GeneratePropTypes */
const DateRangePicker = makeDateRangePicker('MuiPickersDateRangePicker', ResponsiveTooltipWrapper);

(DateRangePicker as any).propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * Regular expression to detect "accepted" symbols.
   * @default /\dap/gi
   */
  acceptRegex: PropTypes.instanceOf(RegExp),
  /**
   * Enables keyboard listener for moving between days in calendar.
   * @default currentWrapper !== 'static'
   */
  allowKeyboardControl: PropTypes.bool,
  /**
   * If `true`, `onChange` is fired on click even if the same date is selected.
   * @default false
   */
  allowSameDateSelection: PropTypes.bool,
  /**
   * The number of calendars that render on **desktop**.
   * @default 2
   */
  calendars: PropTypes.oneOf([1, 2, 3]),
  /**
   * "CANCEL" Text message
   * @default "CANCEL"
   */
  cancelText: PropTypes.node,
  /**
   * className applied to the root component.
   */
  className: PropTypes.string,
  /**
   * If `true`, it shows the clear action in the picker dialog.
   * @default false
   */
  clearable: PropTypes.bool,
  /**
   * "CLEAR" Text message
   * @default "CLEAR"
   */
  clearText: PropTypes.node,
  /**
   * Allows to pass configured date-io adapter directly. More info [here](https://next.material-ui-pickers.dev/guides/date-adapter-passing)
   * ```jsx
   * dateAdapter={new AdapterDateFns({ locale: ruLocale })}
   * ```
   */
  dateAdapter: PropTypes.object,
  /**
   * Default calendar month displayed when `value={null}`.
   * @default `new Date()`
   */
  defaultCalendarMonth: PropTypes.any,
  /**
   * CSS media query when `Mobile` mode will be changed to `Desktop`.
   * @default "@media (pointer: fine)"
   * @example "@media (min-width: 720px)" or theme.breakpoints.up("sm")
   */
  desktopModeMediaQuery: PropTypes.string,
  /**
   * Props to be passed directly to material-ui [Dialog](https://material-ui.com/components/dialogs)
   */
  DialogProps: PropTypes.object,
  /**
   * if `true` after selecting `start` date  calendar will not automatically switch to the month of `end` date
   * @default false
   */
  disableAutoMonthSwitching: PropTypes.bool,
  /**
   * If `true` the popup or dialog will immediately close after submitting full date.
   * @default `true` for Desktop, `false` for Mobile (based on the chosen wrapper and `desktopModeMediaQuery` prop).
   */
  disableCloseOnSelect: PropTypes.bool,
  /**
   * If `true`, the picker and text field are disabled.
   */
  disabled: PropTypes.bool,
  /**
   * Disable future dates.
   * @default false
   */
  disableFuture: PropTypes.bool,
  /**
   * If `true`, todays date is rendering without highlighting with circle.
   * @default false
   */
  disableHighlightToday: PropTypes.bool,
  /**
   * Disable mask on the keyboard, this should be used rarely. Consider passing proper mask for your format.
   * @default false
   */
  disableMaskedInput: PropTypes.bool,
  /**
   * Do not render open picker button (renders only text field with validation).
   * @default false
   */
  disableOpenPicker: PropTypes.bool,
  /**
   * Disable past dates.
   * @default false
   */
  disablePast: PropTypes.bool,
  /**
   * Text for end input label and toolbar placeholder.
   * @default "end"
   */
  endText: PropTypes.node,
  /**
   * Get aria-label text for control that opens picker dialog. Aria-label text must include selected date. @DateIOType
   * @default (value, utils) => `Choose date, selected date is ${utils.format(utils.date(value), 'fullDate')}`
   */
  getOpenDialogAriaText: PropTypes.func,
  /**
   * Get aria-label text for switching between views button.
   */
  getViewSwitchingButtonText: PropTypes.func,
  /**
   * @ignore
   */
  ignoreInvalidInputs: PropTypes.bool,
  /**
   * Props to pass to keyboard input adornment.
   */
  InputAdornmentProps: PropTypes.object,
  /**
   * Format string.
   */
  inputFormat: PropTypes.string,
  /**
   * @ignore
   */
  InputProps: PropTypes.object,
  /**
   * @ignore
   */
  key: PropTypes.oneOfType([PropTypes.number, PropTypes.string]),
  /**
   * @ignore
   */
  label: PropTypes.node,
  /**
   * Props to pass to left arrow button.
   */
  leftArrowButtonProps: PropTypes.object,
  /**
   * Left arrow icon aria-label text.
   */
  leftArrowButtonText: PropTypes.string,
  /**
   * Left arrow icon.
   */
  leftArrowIcon: PropTypes.node,
  /**
   * If `true` renders `LoadingComponent` in calendar instead of calendar view.
   * Can be used to preload information and show it in calendar.
   * @default false
   */
  loading: PropTypes.bool,
  /**
   * Custom mask. Can be used to override generate from format. (e.g. __/__/____ __:__ or __/__/____ __:__ _M)
   */
  mask: PropTypes.string,
  /**
   * Max
...[14023 characters omitted]...
('DateRangeHighlight')).to.have.length(24);
  });

  it('highlights the selected range of dates', () => {
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        onChange={() => {}}
        value={[
          adapterToUse.date(adapterToUse.date('2018-01-01T00:00:00.000')),
          adapterToUse.date(adapterToUse.date('2018-01-31T00:00:00.000')),
        ]}
      />,
    );

    expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(31);
  });

  it('selects the range from the next month', () => {
    const onChangeMock = spy();
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        onChange={onChangeMock}
        value={[adapterToUse.date('2019-01-01T00:00:00.000'), null]}
      />,
    );

    fireEvent.click(screen.getByLabelText('Jan 1, 2019'));
    fireEvent.click(
      screen.getByLabelText('next month', { selector: ':not([aria-hidden="true"])' }),
    );
    fireEvent.click(screen.getByLabelText('Mar 19, 2019'));

    expect(onChangeMock.callCount).to.equal(2);
    const [changedRange] = onChangeMock.lastCall.args;
    expect(changedRange[0]).to.toEqualDateTime(adapterToUse.date('2019-01-01T00:00:00.000'));
    expect(changedRange[1]).to.toEqualDateTime(adapterToUse.date('2019-03-19T00:00:00.000'));
  });

  it('continues start selection if selected "end" date is before start', () => {
    const onChangeMock = spy();
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        onChange={onChangeMock}
        defaultCalendarMonth={adapterToUse.date('2019-01-01T00:00:00.000')}
        value={[null, null]}
      />,
    );

    fireEvent.click(screen.getByLabelText('Jan 30, 2019'));
    fireEvent.click(screen.getByLabelText('Jan 19, 2019'));

    expect(queryByMuiTest(document.body, 'DateRangeHighlight')).to.equal(null);

    fireEvent.click(screen.getByLabelText('Jan 30, 2019'));

    expect(onChangeMock.callCount).to.equal(3);
    const [changedRange] = onChangeMock.lastCall.args;
    expect(changedRange[0]).to.toEqualDateTime(adapterToUse.date('2019-01-19T00:00:00.000'));
    expect(changedRange[1]).to.toEqualDateTime(adapterToUse.date('2019-01-30T00:00:00.000'));
  });

  it('starts selection from end if end text field was focused', function test() {
    const onChangeMock = spy();
    render(
      <DesktopDateRangePicker
        renderInput={defaultRangeRenderInput}
        onChange={onChangeMock}
        defaultCalendarMonth={adapterToUse.date('2019-01-01T00:00:00.000')}
        value={[null, null]}
      />,
    );

    fireEvent.focus(screen.getAllByRole('textbox')[1]);

    fireEvent.click(screen.getByLabelText('Jan 30, 2019'));
    fireEvent.click(screen.getByLabelText('Jan 19, 2019'));

    expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(12);
    expect(onChangeMock.callCount).to.equal(2);
    const [changedRange] = onChangeMock.lastCall.args;
    expect(changedRange[0]).toEqualDateTime(adapterToUse.date('2019-01-19T00:00:00.000'));
    expect(changedRange[1]).toEqualDateTime(adapterToUse.date('2019-01-30T00:00:00.000'));
  });

  it('closes on focus out of fields', () => {
    render(
      <React.Fragment>
        <DesktopDateRangePicker
          value={[null, null]}
          renderInput={defaultRangeRenderInput}
          onChange={() => {}}
          TransitionComponent={FakeTransitionComponent}
        />
        <button type="button"> focus me </button>
      </React.Fragment>,
    );

    fireEvent.focus(screen.getAllByRole('textbox')[0]);
    expect(screen.getByRole('tooltip')).toBeVisible();

    fireEvent.focus(screen.getByText('focus me'));
    expect(screen.getByRole('tooltip')).not.toBeVisible();
  });

  // TODO
  // eslint-disable-next-line mocha/no-skipped-tests
  it.skip('allows pure keyboard selection of range', () => {
    const onChangeMock = spy();
    render(
      <DesktopDateRangePicker
        reduceAnimations
        value={[null, null]}
        renderInput={defaultRangeRenderInput}
        onChange={onChangeMock}
        TransitionComponent={FakeTransitionComponent}
      />,
    );

    fireEvent.focus(screen.getAllByRole('textbox')[0]);
    fireEvent.change(screen.getAllByRole('textbox')[0], {
      target: {
        value: '06/06/2019',
      },
    });

    fireEvent.change(screen.getAllByRole('textbox')[1], {
      target: {
        value: '08/08/2019',
      },
    });

    expect(
      onChangeMock.calledWith([
        adapterToUse.date('2019-06-06T00:00:00.000'),
        adapterToUse.date('2019-06-06T00:00:00.000'),
      ]),
    ).to.equal(true);
  });

  it('scrolls current month to the active selection on focusing appropriate field', () => {
    render(
      <DesktopDateRangePicker
        reduceAnimations
        value={[
          adapterToUse.date('2019-05-19T00:00:00.000'),
          adapterToUse.date('2019-10-30T00:00:00.000'),
        ]}
        renderInput={defaultRangeRenderInput}
        onChange={() => {}}
        TransitionComponent={FakeTransitionComponent}
      />,
    );

    fireEvent.focus(screen.getAllByRole('textbox')[0]);
    expect(screen.getByText('May 2019')).toBeVisible();

    fireEvent.focus(screen.getAllByRole('textbox')[1]);
    expect(screen.getByText('October 2019')).toBeVisible();

    // scroll back
    fireEvent.focus(screen.getAllByRole('textbox')[0]);
    expect(screen.getByText('May 2019')).toBeVisible();
  });

  it('allows disabling dates', () => {
    render(
      <StaticDateRangePicker
        renderInput={defaultRangeRenderInput}
        minDate={adapterToUse.date('2005-01-01T00:00:00.000')}
        shouldDisableDate={isWeekend}
        onChange={() => {}}
        value={[
          adapterToUse.date('2018-01-01T00:00:00.000'),
          adapterToUse.date('2018-01-31T00:00:00.000'),
        ]}
      />,
    );

    expect(
      getAllByMuiTest('DateRangeDay').filter((day) => day.getAttribute('disabled') !== undefined),
    ).to.have.length(31);
  });

  it(`doesn't crash if opening picker with invalid date input`, async () => {
    render(
      <DesktopDateRangePicker
        renderInput={defaultRangeRenderInput}
        calendars={3}
        onChange={() => {}}
        TransitionComponent={FakeTransitionComponent}
        value={[
          adapterToUse.date(adapterToUse.date(NaN)),
          adapterToUse.date('2018-01-31T00:00:00.000'),
        ]}
      />,
    );

    fireEvent.focus(screen.getAllByRole('textbox')[0]);
    expect(screen.getByRole('tooltip')).toBeVisible();
  });

  it('prop – `renderDay` should be called and render days', async () => {
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        onChange={() => {}}
        renderDay={(day) => <div key={String(day)} data-testid="renderDayCalled" />}
        value={[null, null]}
      />,
    );

    expect(screen.getAllByTestId('renderDayCalled')).not.to.have.length(0);
  });

  it('prop – `calendars` renders provided amount of calendars', () => {
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        calendars={3}
        onChange={() => {}}
        value={[
          adapterToUse.date('2018-01-01T00:00:00.000'),
          adapterToUse.date('2018-01-31T00:00:00.000'),
        ]}
      />,
    );

    expect(getAllByMuiTest('pickers-calendar')).to.have.length(3);
  });
});
5:    "proptypes": "cross-env BABEL_ENV=test babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
10:    "docs:api": "rimraf ./docs/pages/api-docs && yarn docs:api:build",
11:    "docs:api:build": "cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts  ./docs/pages/api-docs ./packages/material-ui-unstyled/src ./packages/material-ui/src ./packages/material-ui-lab/src",
29:    "lint": "eslint . --cache --report-unused-disable-directives --ext .js,.ts,.tsx",
30:    "lint:ci": "eslint . --report-unused-disable-directives --ext .js,.ts,.tsx",
38:    "t": "node test/cli.js",
39:    "test": "yarn lint && yarn typescript && yarn test:coverage",
40:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
41:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
42:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
43:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
44:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
45:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
46:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
47:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
48:    "test:regressions:server": "serve test/regressions",
49:    "test:umd": "node packages/material-ui/test/umd/run.js",
50:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
51:    "test:watch": "yarn test:unit --watch",
52:    "typescript": "lerna run --no-bail --parallel typescript"
165:    "terser-webpack-plugin": "^4.2.2",
166:    "tslint": "5.14.0",
167:    "typescript": "^4.0.2",

~~~

#### 3. bash

~~~
cd packages/material-ui-lab/src; cat DateRangePicker/makeDateRangePicker.tsx DateRangePicker/date-range-manager.ts DateRangePicker/DateRangePickerInput.tsx
~~~

**Result 3**

~~~
exit code 0, 0.1s
import * as React from 'react';
import { useUtils } from '../internal/pickers/hooks/useUtils';
import { withDefaultProps } from '../internal/pickers/withDefaultProps';
import { useParsedDate } from '../internal/pickers/hooks/date-helpers-hooks';
import { withDateAdapterProp } from '../internal/pickers/withDateAdapterProp';
import { makeWrapperComponent } from '../internal/pickers/wrappers/makeWrapperComponent';
import { defaultMinDate, defaultMaxDate } from '../internal/pickers/constants/prop-types';
import { SomeWrapper, ExtendWrapper } from '../internal/pickers/wrappers/Wrapper';
import { RangeInput, AllSharedDateRangePickerProps, DateRange } from './RangeTypes';
import { makeValidationHook, ValidationProps } from '../internal/pickers/hooks/useValidation';
import { usePickerState, PickerStateValueManager } from '../internal/pickers/hooks/usePickerState';
import { DateRangePickerView, ExportedDateRangePickerViewProps } from './DateRangePickerView';
import DateRangePickerInput, { ExportedDateRangePickerInputProps } from './DateRangePickerInput';
import {
  parseRangeInputValue,
  validateDateRange,
  DateRangeValidationError,
} from '../internal/pickers/date-utils';
import { DateInputPropsLike } from '../internal/pickers/wrappers/WrapperProps';

export interface BaseDateRangePickerProps<TDate>
  extends ExportedDateRangePickerViewProps<TDate>,
    ValidationProps<DateRangeValidationError, RangeInput<TDate>>,
    ExportedDateRangePickerInputProps {
  /**
   * Text for start input label and toolbar placeholder.
   * @default "Start"
   */
  startText?: React.ReactNode;
  /**
   * Text for end input label and toolbar placeholder.
   * @default "end"
   */
  endText?: React.ReactNode;
}

export type DateRangePickerComponent<TWrapper extends SomeWrapper> = <TDate>(
  props: BaseDateRangePickerProps<TDate> &
    ExtendWrapper<TWrapper> &
    AllSharedDateRangePickerProps<TDate> &
    React.RefAttributes<HTMLDivElement>,
) => JSX.Element;

export const useDateRangeValidation = makeValidationHook<
  DateRangeValidationError,
  RangeInput<unknown>,
  BaseDateRangePickerProps<any>
>(validateDateRange, {
  defaultValidationError: [null, null],
  isSameError: (a, b) => a[1] === b[1] && a[0] === b[0],
});

export function makeDateRangePicker<TWrapper extends SomeWrapper>(
  name: string,
  Wrapper: TWrapper,
): DateRangePickerComponent<TWrapper> {
  const WrapperComponent = makeWrapperComponent(Wrapper, {
    KeyboardDateInputComponent: DateRangePickerInput as React.FC<DateInputPropsLike>,
    PureDateInputComponent: DateRangePickerInput as React.FC<DateInputPropsLike>,
  });

  const rangePickerValueManager: PickerStateValueManager<any, any> = {
    emptyValue: [null, null],
    parseInput: parseRangeInputValue,
    areValuesEqual: (utils, a, b) => utils.isEqual(a[0], b[0]) && utils.isEqual(a[1], b[1]),
  };

  function RangePickerWithStateAndWrapper<TDate>({
    calendars,
    value,
    onChange,
    mask = '__/__/____',
    startText = 'Start',
    endText = 'End',
    inputFormat: passedInputFormat,
    minDate: __minDate = defaultMinDate as TDate,
    maxDate: __maxDate = defaultMaxDate as TDate,
    ...other
  }: BaseDateRangePickerProps<TDate> &
    AllSharedDateRangePickerProps<TDate> &
    ExtendWrapper<TWrapper>) {
    const utils = useUtils();
    const minDate = useParsedDate(__minDate);
    const maxDate = useParsedDate(__maxDate);
    const [currentlySelectingRangeEnd, setCurrentlySelectingRangeEnd] = React.useState<
      'start' | 'end'
    >('start');

    const pickerStateProps = {
      ...other,
      value,
      onChange,
      inputFormat: passedInputFormat || utils.formats.keyboardDate,
    };

    const restProps = {
      ...other,
      minDate,
      maxDate,
    };

    const { pickerProps, inputProps, wrapperProps } = usePickerState<
      RangeInput<TDate>,
      DateRange<TDate>
    >(pickerStateProps, rangePickerValueManager);

    const validationError = useDateRangeValidation(value, restProps);

    const DateInputProps = {
      ...inputProps,
      ...restProps,
      currentlySelectingRangeEnd,
      setCurrentlySelectingRangeEnd,
      startText,
      endText,
      mask,
      validationError,
    };

    return (
      <WrapperComponent wrapperProps={wrapperProps} DateInputProps={DateInputProps} {...restProps}>
        <DateRangePickerView<any>
          open={wrapperProps.open}
          DateInputProps={DateInputProps}
          calendars={calendars}
          currentlySelectingRangeEnd={currentlySelectingRangeEnd}
          setCurrentlySelectingRangeEnd={setCurrentlySelectingRangeEnd}
          startText={startText}
          endText={endText}
          {...pickerProps}
          {...restProps}
        />
      </WrapperComponent>
    );
  }

  const FinalPickerComponent = withDefaultProps(
    { name },
    withDateAdapterProp(RangePickerWithStateAndWrapper),
  );

  // @ts-expect-error Impossible to save component generics when wrapping with HOC
  return React.forwardRef<
    HTMLDivElement,
    React.ComponentProps<typeof RangePickerWithStateAndWrapper>
  >((props, ref) => <FinalPickerComponent {...(props as any)} forwardedRef={ref} />);
}
import { DateRange } from './RangeTypes';
import { MuiPickersAdapter } from '../internal/pickers/hooks/useUtils';

interface CalculateRangeChangeOptions<TDate> {
  utils: MuiPickersAdapter<TDate>;
  range: DateRange<TDate>;
  newDate: TDate;
  currentlySelectingRangeEnd: 'start' | 'end';
}

export function calculateRangeChange<TDate>({
  utils,
  range,
  newDate: selectedDate,
  currentlySelectingRangeEnd,
}: CalculateRangeChangeOptions<TDate>): {
  nextSelection: 'start' | 'end';
  newRange: DateRange<TDate>;
} {
  const [start, end] = range;

  if (currentlySelectingRangeEnd === 'start') {
    return Boolean(end) && utils.isAfter(selectedDate, end!)
      ? { nextSelection: 'end', newRange: [selectedDate, null] }
      : { nextSelection: 'end', newRange: [selectedDate, end] };
  }

  return Boolean(start) && utils.isBefore(selectedDate, start!)
    ? { nextSelection: 'end', newRange: [selectedDate, null] }
    : { nextSelection: 'start', newRange: [start, selectedDate] };
}

export function calculateRangePreview<TDate>(
  options: CalculateRangeChangeOptions<TDate>,
): DateRange<TDate> {
  if (!options.newDate) {
    return [null, null];
  }

  const [start, end] = options.range;
  const { newRange } = calculateRangeChange(options);

  if (!start || !end) {
    return newRange;
  }

  const [previewStart, previewEnd] = newRange;
  return options.currentlySelectingRangeEnd === 'end' ? [end, previewEnd] : [previewStart, start];
}
import * as React from 'react';
import { withStyles, WithStyles, createStyles, Theme } from '@material-ui/core/styles';
import { useUtils } from '../internal/pickers/hooks/useUtils';
import { RangeInput, DateRange, CurrentlySelectingRangeEndProps } from './RangeTypes';
import { useMaskedInput } from '../internal/pickers/hooks/useMaskedInput';
import { DateRangeValidationError } from '../internal/pickers/date-utils';
import { WrapperVariantContext } from '../internal/pickers/wrappers/WrapperVariantContext';
import { mergeRefs, executeInTheNextEventLoopTick } from '../internal/pickers/utils';
import { DateInputProps, MuiTextFieldProps } from '../internal/pickers/PureDateInput';

export const styles = (theme: Theme) =>
  createStyles({
    root: {
      display: 'flex',
      alignItems: 'baseline',
      [theme.breakpoints.down('xs')]: {
        flexDirection: 'column',
        alignItems: 'center',
      },
    },
    toLabelDelimiter: {
      margin: '8px 0',
      [theme.breakpoints.up('sm')]: {
        margin: '0 16px',
      },
    },
  });

export interface ExportedDateRangePickerInputProps {
  /**
   * The `renderInput` prop allows you to customize the rendered input.
   * The `startProps` and `endProps` arguments of this render prop contains props of [TextField](https://material-ui.com/api/text-field/#textfield-api),
   * that you need to forward to the range start/end inputs respectively.
   * Pay specific attention to the `ref` and `inputProps` keys.
   * @example
   * ```jsx
   * <DateRangePicker
   *  renderInput={(startProps, endProps) => (
   *   <React.Fragment>
   *     <TextField {...startProps} />
   *     <DateRangeDelimiter> to <DateRangeDelimiter>
   *     <TextField {...endProps} />
   *   </React.Fragment>;
   *  )}
   * />
   * ````
   */
  renderInput: (startProps: MuiTextFieldProps, endProps: MuiTextFieldProps) => React.ReactElement;
}

export interface DateRangeInputProps
  extends ExportedDateRangePickerInputProps,
    CurrentlySelectingRangeEndProps,
    Omit<
      DateInputProps<RangeInput<any>, DateRange<any>>,
      'validationError' | 'renderInput' | 'forwardedRef'
    > {
  startText: React.ReactNode;
  endText: React.ReactNode;
  forwardedRef?: React.Ref<HTMLDivElement>;
  containerRef?: React.Ref<HTMLDivElement>;
  validationError: DateRangeValidationError;
}

/**
 * @ignore - internal component.
 */
const DateRangePickerInput: React.FC<DateRangeInputProps & WithStyles<typeof styles>> = ({
  classes,
  containerRef,
  currentlySelectingRangeEnd,
  disableOpenPicker,
  endText,
  forwardedRef,
  onBlur,
  onChange,
  open,
  openPicker,
  rawValue,
  rawValue: [start, end],
  readOnly,
  renderInput,
  setCurrentlySelectingRangeEnd,
  startText,
  TextFieldProps,
  validationError: [startValidationError, endValidationError],
  ...other
}) => {
  const utils = useUtils();
  const startRef = React.useRef<HTMLInputElement>(null);
  const endRef = React.useRef<HTMLInputElement>(null);
  const wrapperVariant = React.useContext(WrapperVariantContext);

  React.useEffect(() => {
    if (!open) {
      return;
    }

    if (currentlySelectingRangeEnd === 'start') {
      startRef.current?.focus();
    } else if (currentlySelectingRangeEnd === 'end') {
      endRef.current?.focus();
    }
  }, [currentlySelectingRangeEnd, open]);

  // TODO: rethink this approach. We do not need to wait for calendar to be updated to rerender input (looks like freezing)
  // TODO: so simply break 1 react's commit phase in 2 (first for input and second for calendars) by executing onChange in the next tick
  const lazyHandleChangeCallback = React.useCallback(
    (...args: Parameters<typeof onChange>) =>
      executeInTheNextEventLoopTick(() => onChange(...args)),
    [onChange],
  );

  const handleStartChange = (date: unknown, inputString?: string) => {
    lazyHandleChangeCallback([date, utils.date(end)], inputString);
  };

  const handleEndChange = (date: unknown, inputString?: string) => {
    lazyHandleChangeCallback([utils.date(start), date], inputString);
  };

  const openRangeStartSelection = () => {
    if (setCurrentlySelectingRangeEnd) {
      setCurrentlySelectingRangeEnd('start');
    }
    if (!disableOpenPicker) {
      openPicker();
    }
  };

  const openRangeEndSelection = () => {
    if (setCurrentlySelectingRangeEnd) {
      setCurrentlySelectingRangeEnd('end');
    }
    if (!disableOpenPicker) {
      openPicker();
    }
  };

  const openOnFocus = wrapperVariant === 'desktop';
  const startInputProps = useMaskedInput({
    ...other,
    readOnly,
    rawValue: start,
    onChange: handleStartChange,
    label: startText,
    validationError: startValidationError !== null,
    TextFieldProps: {
      ...TextFieldProps,
      ref: startRef,
      variant: 'outlined',
      focused: open && currentlySelectingRangeEnd === 'start',
    },
    inputProps: {
      onClick: !openOnFocus ? openRangeStartSelection : undefined,
      onFocus: openOnFocus ? openRangeStartSelection : undefined,
    },
  });

  const endInputProps = useMaskedInput({
    ...other,
    readOnly,
    label: endText,
    rawValue: end,
    onChange: handleEndChange,
    validationError: endValidationError !== null,
    TextFieldProps: {
      ...TextFieldProps,
      ref: endRef,
      variant: 'outlined',
      focused: open && currentlySelectingRangeEnd === 'end',
    },
    inputProps: {
      onClick: !openOnFocus ? openRangeEndSelection : undefined,
      onFocus: openOnFocus ? openRangeEndSelection : undefined,
    },
  });

  return (
    <div onBlur={onBlur} className={classes.root} ref={mergeRefs([containerRef, forwardedRef])}>
      {renderInput(startInputProps, endInputProps)}
    </div>
  );
};

export default withStyles(styles, { name: 'MuiPickersDateRangePickerInput' })(DateRangePickerInput);

~~~

#### 4. bash

~~~
cd packages/material-ui-lab/src; cat DateRangePicker/DateRangePickerView.tsx; grep -rn "isRangeValid\|isWithinRange\|isStartOfRange\|isEndOfRange\|allowSameDateSelection" . ; cat DateRangePicker/date-range-manager.test.ts; head -75 DateRangePicker/DateRangePicker.test.tsx
~~~

**Result 4**

~~~
exit code 0, 0.4s
import * as React from 'react';
import PropTypes from 'prop-types';
import { isRangeValid } from '../internal/pickers/date-utils';
import { BasePickerProps } from '../internal/pickers/typings/BasePicker';
import { calculateRangeChange } from './date-range-manager';
import { useUtils } from '../internal/pickers/hooks/useUtils';
import { SharedPickerProps } from '../internal/pickers/Picker/SharedPickerProps';
import DateRangePickerToolbar from './DateRangePickerToolbar';
import { useCalendarState } from '../DayPicker/useCalendarState';
import { DateRangePickerViewMobile } from './DateRangePickerViewMobile';
import { WrapperVariantContext } from '../internal/pickers/wrappers/WrapperVariantContext';
import { MobileKeyboardInputView } from '../internal/pickers/Picker/Picker';
import DateRangePickerInput, { DateRangeInputProps } from './DateRangePickerInput';
import { RangeInput, DateRange, CurrentlySelectingRangeEndProps } from './RangeTypes';
import { ExportedDayPickerProps, defaultReduceAnimations } from '../DayPicker/DayPicker';
import DateRangePickerViewDesktop, {
  ExportedDesktopDateRangeCalendarProps,
} from './DateRangePickerViewDesktop';

type BaseCalendarPropsToReuse<TDate> = Omit<
  ExportedDayPickerProps<TDate>,
  'onYearChange' | 'renderDay'
>;

export interface ExportedDateRangePickerViewProps<TDate>
  extends BaseCalendarPropsToReuse<TDate>,
    ExportedDesktopDateRangeCalendarProps<TDate>,
    Omit<BasePickerProps, 'value' | 'onChange'> {
  /**
   * if `true` after selecting `start` date  calendar will not automatically switch to the month of `end` date
   * @default false
   */
  disableAutoMonthSwitching?: boolean;
}

interface DateRangePickerViewProps<TDate>
  extends CurrentlySelectingRangeEndProps,
    ExportedDateRangePickerViewProps<TDate>,
    SharedPickerProps<RangeInput<TDate>, DateRange<TDate>, DateRangeInputProps> {
  open: boolean;
  startText: React.ReactNode;
  endText: React.ReactNode;
}

/**
 * @ignore - internal component.
 */
export function DateRangePickerView<TDate>(props: DateRangePickerViewProps<TDate>) {
  const {
    calendars = 2,
    className,
    currentlySelectingRangeEnd,
    date,
    DateInputProps,
    defaultCalendarMonth,
    disableAutoMonthSwitching = false,
    disableFuture,
    disableHighlightToday,
    disablePast,
    endText,
    isMobileKeyboardViewOpen,
    maxDate,
    minDate,
    onDateChange,
    onMonthChange,
    open,
    reduceAnimations = defaultReduceAnimations,
    setCurrentlySelectingRangeEnd,
    shouldDisableDate,
    showToolbar,
    startText,
    toggleMobileKeyboardView,
    toolbarFormat,
    toolbarTitle,
    ...other
  } = props;

  const utils = useUtils<TDate>();
  const wrapperVariant = React.useContext(WrapperVariantContext);

  const [start, end] = date;
  const {
    changeMonth,
    calendarState,
    isDateDisabled,
    onMonthSwitchingAnimationEnd,
    changeFocusedDay,
  } = useCalendarState({
    date: start || end,
    defaultCalendarMonth,
    disableFuture,
    disablePast,
    disableSwitchToMonthOnDayFocus: true,
    maxDate,
    minDate,
    onMonthChange,
    reduceAnimations,
    shouldDisableDate,
  });

  const toShowToolbar = showToolbar ?? wrapperVariant !== 'desktop';

  const scrollToDayIfNeeded = (day: TDate | null) => {
    if (!day || !utils.isValid(day) || isDateDisabled(day)) {
      return;
    }

    const currentlySelectedDate = currentlySelectingRangeEnd === 'start' ? start : end;
    if (currentlySelectedDate === null) {
      // do not scroll if one of ages is not selected
      return;
    }

    const displayingMonthRange = wrapperVariant === 'mobile' ? 0 : calendars - 1;
    const currentMonthNumber = utils.getMonth(calendarState.currentMonth);
    const requestedMonthNumber = utils.getMonth(day);

    if (
      !utils.isSameYear(calendarState.currentMonth, day) ||
      requestedMonthNumber < currentMonthNumber ||
      requestedMonthNumber > currentMonthNumber + displayingMonthRange
    ) {
      const newMonth =
        currentlySelectingRangeEnd === 'start'
          ? currentlySelectedDate
          : // If need to focus end, scroll to the state when "end" is displaying in the last calendar
            utils.addMonths(currentlySelectedDate, -displayingMonthRange);

      changeMonth(newMonth);
    }
  };

  React.useEffect(() => {
    if (disableAutoMonthSwitching || !open) {
      return;
    }

    scrollToDayIfNeeded(currentlySelectingRangeEnd === 'start' ? start : end);
  }, [currentlySelectingRangeEnd, date]); // eslint-disable-line

  const handleChange = React.useCallback(
    (newDate: TDate | null) => {
      const { nextSelection, newRange } = calculateRangeChange({
        newDate,
        utils,
        range: date,
        currentlySelectingRangeEnd,
      });

      setCurrentlySelectingRangeEnd(nextSelection);

      const isFullRangeSelected =
        currentlySelectingRangeEnd === 'end' && isRangeValid(utils, newRange);

      onDateChange(
        newRange as DateRange<TDate>,
        wrapperVariant,
        isFullRangeSelected ? 'finish' : 'partial',
      );
    },
    [
      currentlySelectingRangeEnd,
      date,
      onDateChange,
      setCurrentlySelectingRangeEnd,
      utils,
      wrapperVariant,
    ],
  );

  const renderView = () => {
    const sharedCalendarProps = {
      date,
      isDateDisabled,
      changeFocusedDay,
      onChange: handleChange,
      reduceAnimations,
      disableHighlightToday,
      onMonthSwitchingAnimationEnd,
      changeMonth,
      currentlySelectingRangeEnd,
      disableFuture,
      disablePast,
      minDate,
      maxDate,
      ...calendarState,
      ...other,
    };

    switch (wrapperVariant) {
      case 'desktop': {
        return <DateRangePickerViewDesktop calendars={calendars} {...sharedCalendarProps} />;
      }

      default: {
        return <DateRangePickerViewMobile {...sharedCalendarProps} />;
      }
    }
  };

  return (
    <div className={className}>
      {toShowToolbar
...[1791 characters omitted]...
urn isRangeValid(utils, range) && utils.isSameDay(day, range[0]!);
./internal/pickers/date-utils.ts:150:export const isEndOfRange = <TDate>(
./internal/pickers/date-utils.ts:155:  return isRangeValid(utils, range) && utils.isSameDay(day, range[1]!);
./internal/pickers/date-utils.ts:246:  if (!isRangeValid(utils, [utils.date(start), utils.date(end)])) {
./DateRangePickerDay/DateRangePickerDay.tsx:147:          allowSameDateSelection
./DatePicker/DatePicker.spec.tsx:78:  allowSameDateSelection
./MobileDateTimePicker/MobileDateTimePicker.tsx:41:  allowSameDateSelection: PropTypes.bool,
./PickersDay/PickersDay.tsx:125:  allowSameDateSelection?: boolean;
./PickersDay/PickersDay.tsx:140:    allowSameDateSelection = false,
./PickersDay/PickersDay.tsx:193:    if (!allowSameDateSelection && selected) return;
./PickersDay/PickersDay.tsx:279:  allowSameDateSelection: PropTypes.bool,
./DateRangePicker/DateRangePickerView.tsx:3:import { isRangeValid } from '../internal/pickers/date-utils';
./DateRangePicker/DateRangePickerView.tsx:153:        currentlySelectingRangeEnd === 'end' && isRangeValid(utils, newRange);
./DateRangePicker/DateRangePicker.tsx:30:  allowSameDateSelection: PropTypes.bool,
./DateRangePicker/DateRangePickerViewMobile.tsx:12:  isWithinRange,
./DateRangePicker/DateRangePickerViewMobile.tsx:13:  isStartOfRange,
./DateRangePicker/DateRangePickerViewMobile.tsx:14:  isEndOfRange,
./DateRangePicker/DateRangePickerViewMobile.tsx:85:            isHighlighting: isWithinRange(utils, day, date),
./DateRangePicker/DateRangePickerViewMobile.tsx:86:            isStartOfHighlighting: isStartOfRange(utils, day, date),
./DateRangePicker/DateRangePickerViewMobile.tsx:87:            isEndOfHighlighting: isEndOfRange(utils, day, date),
./DateRangePicker/DateRangePickerViewDesktop.tsx:17:  isWithinRange,
./DateRangePicker/DateRangePickerViewDesktop.tsx:18:  isStartOfRange,
./DateRangePicker/DateRangePickerViewDesktop.tsx:19:  isEndOfRange,
./DateRangePicker/DateRangePickerViewDesktop.tsx:139:    if (!isWithinRange(utils, newPreviewRequest, date)) {
./DateRangePicker/DateRangePickerViewDesktop.tsx:195:                  isPreviewing: isWithinRange(utils, day, previewingRange),
./DateRangePicker/DateRangePickerViewDesktop.tsx:196:                  isStartOfPreviewing: isStartOfRange(utils, day, previewingRange),
./DateRangePicker/DateRangePickerViewDesktop.tsx:197:                  isEndOfPreviewing: isEndOfRange(utils, day, previewingRange),
./DateRangePicker/DateRangePickerViewDesktop.tsx:198:                  isHighlighting: isWithinRange(utils, day, date),
./DateRangePicker/DateRangePickerViewDesktop.tsx:199:                  isStartOfHighlighting: isStartOfRange(utils, day, date),
./DateRangePicker/DateRangePickerViewDesktop.tsx:200:                  isEndOfHighlighting: isEndOfRange(utils, day, date),
./StaticDateRangePicker/StaticDateRangePicker.tsx:30:  allowSameDateSelection: PropTypes.bool,
./StaticDateTimePicker/StaticDateTimePicker.tsx:41:  allowSameDateSelection: PropTypes.bool,
./DateTimePicker/DateTimePicker.tsx:98:    allowSameDateSelection: true,
./DateTimePicker/DateTimePicker.tsx:163:  allowSameDateSelection: PropTypes.bool,
import { expect } from 'chai';
import { calculateRangeChange, calculateRangePreview } from './date-range-manager';
import { adapterToUse } from '../internal/pickers/test-utils';
import { DateRange } from './RangeTypes';

const start2018 = adapterToUse.date('2018-01-01T00:00:00.000');
const mid2018 = adapterToUse.date('2018-06-01T00:00:00.000');
const end2019 = adapterToUse.date('2019-01-01T00:00:00.000');

describe('date-range-manager', () => {
  [
    {
      range: [null, null],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRange: [start2018, null],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [start2018, null],
      selectingEnd: 'start' as const,
      newDate: end2019,
      expectedRange: [end2019, null],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [null, end2019],
      selectingEnd: 'start' as const,
      newDate: mid2018,
      expectedRange: [mid2018, end2019],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [null, end2019],
      selectingEnd: 'end' as const,
      newDate: mid2018,
      expectedRange: [null, mid2018],
      expectedNextSelection: 'start' as const,
    },
    {
      range: [mid2018, null],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRange: [start2018, null],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [start2018, end2019],
      selectingEnd: 'start' as const,
      newDate: mid2018,
      expectedRange: [mid2018, end2019],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [start2018, end2019],
      selectingEnd: 'end' as const,
      newDate: mid2018,
      expectedRange: [start2018, mid2018],
      expectedNextSelection: 'start' as const,
    },
    {
      range: [mid2018, end2019],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRange: [start2018, end2019],
      expectedNextSelection: 'end' as const,
    },
    {
      range: [start2018, mid2018],
      selectingEnd: 'end' as const,
      newDate: mid2018,
      expectedRange: [start2018, mid2018],
      expectedNextSelection: 'start' as const,
    },
  ].forEach(({ range, selectingEnd, newDate, expectedRange, expectedNextSelection }) => {
    it(`calculateRangeChange should return ${expectedRange} when selecting ${selectingEnd} of ${range} with user input ${newDate}`, () => {
      expect(
        calculateRangeChange({
          utils: adapterToUse,
          range: range as DateRange<Date>,
          newDate,
          currentlySelectingRangeEnd: selectingEnd,
        }),
      ).to.deep.equal({
        nextSelection: expectedNextSelection,
        newRange: expectedRange,
      });
    });
  });

  [
    {
      range: [start2018, end2019],
      selectingEnd: 'start' as const,
      newDate: null,
      expectedRangePreview: [null, null],
    },
    {
      range: [null, null],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRangePreview: [start2018, null],
    },
    {
      range: [start2018, null],
      selectingEnd: 'start' as const,
      newDate: end2019,
      expectedRangePreview: [end2019, null],
    },
    {
      range: [null, end2019],
      selectingEnd: 'start' as const,
      newDate: mid2018,
      expectedRangePreview: [mid2018, end2019],
    },
    {
      range: [null, end2019],
      selectingEnd: 'end' as const,
      newDate: mid2018,
      expectedRangePreview: [null, mid2018],
    },
    {
      range: [mid2018, null],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRangePreview: [start2018, null],
    },
    {
      range: [mid2018, end2019],
      selectingEnd: 'start' as const,
      newDate: start2018,
      expectedRangePreview: [start2018, mid2018],
    },
    {
      range: [start2018, mid2018],
      selectingEnd: 'end' as const,
      newDate: end2019,
      expectedRangePreview: [mid2018, end2019],
    },
  ].forEach(({ range, selectingEnd, newDate, expectedRangePreview }) => {
    it(`calculateRangePreview should return ${expectedRangePreview} when selecting ${selectingEnd} of $range when user hover ${newDate}`, () => {
      expect(
        calculateRangePreview({
          utils: adapterToUse,
          range: range as DateRange<Date>,
          newDate,
          currentlySelectingRangeEnd: selectingEnd,
        }),
      ).to.deep.equal(expectedRangePreview);
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { isWeekend } from 'date-fns';
import { screen, fireEvent } from 'test/utils';
import TextField, { TextFieldProps } from '@material-ui/core/TextField';
import { DateRange } from '@material-ui/lab/DateRangePicker';
import DesktopDateRangePicker from '@material-ui/lab/DesktopDateRangePicker';
import StaticDateRangePicker from '@material-ui/lab/StaticDateRangePicker';
import {
  createPickerRender,
  FakeTransitionComponent,
  adapterToUse,
  getAllByMuiTest,
  queryByMuiTest,
} from '../internal/pickers/test-utils';

const defaultRangeRenderInput = (startProps: TextFieldProps, endProps: TextFieldProps) => (
  <React.Fragment>
    <TextField {...startProps} />
    <TextField {...endProps} />
  </React.Fragment>
);

describe('<DateRangePicker />', () => {
  const render = createPickerRender({ strict: false });

  before(function beforeHook() {
    if (!/jsdom/.test(window.navigator.userAgent)) {
      // FIXME This test suite is extremely flaky in test:karma
      this.skip();
    }
  });

  it('allows to select date range end-to-end', () => {
    function RangePickerTest() {
      const [range, changeRange] = React.useState<DateRange<Date>>([
        adapterToUse.date('2019-01-01T00:00:00.000'),
        adapterToUse.date('2019-01-01T00:00:00.000'),
      ]);

      return (
        <DesktopDateRangePicker
          open
          reduceAnimations
          renderInput={defaultRangeRenderInput}
          onChange={(date) => changeRange(date)}
          value={range}
          TransitionComponent={FakeTransitionComponent}
        />
      );
    }

    render(<RangePickerTest />);

    fireEvent.click(screen.getByLabelText('Jan 1, 2019'));
    fireEvent.click(screen.getByLabelText('Jan 24, 2019'));

    expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(24);
  });

  it('highlights the selected range of dates', () => {
    render(
      <DesktopDateRangePicker
        open
        renderInput={defaultRangeRenderInput}
        onChange={() => {}}
        value={[
          adapterToUse.date(adapterToUse.date('2018-01-01T00:00:00.000')),
          adapterToUse.date(adapterToUse.date('2018-01-31T00:00:00.000')),
        ]}
      />,
    );

    expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(31);

~~~

#### 5. bash

~~~
cd packages/material-ui-lab/src; cat DateRangePickerDay/DateRangePickerDay.tsx | head -330; cat DateRangePicker/DateRangePickerViewDesktop.tsx DateRangePicker/DateRangePickerViewMobile.tsx | grep -n "Range\|allow\|other" ; cat DayPicker/PickersCalendar.tsx | head -230; cat internal/pickers/hooks/useValidation.ts; cat internal/pickers/date-utils.test.ts | head -40; cat internal/pickers/test-utils.tsx
~~~

**Result 5**

~~~
exit code 0, 0.2s
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { withStyles, WithStyles, alpha, createStyles, Theme } from '@material-ui/core/styles';
import { DAY_MARGIN } from '../internal/pickers/constants/dimensions';
import { useUtils } from '../internal/pickers/hooks/useUtils';
import PickersDay, { PickersDayProps, areDayPropsEqual } from '../PickersDay/PickersDay';

export interface DateRangePickerDayProps<TDate> extends PickersDayProps<TDate> {
  isHighlighting: boolean;
  isEndOfHighlighting: boolean;
  isStartOfHighlighting: boolean;
  isPreviewing: boolean;
  isEndOfPreviewing: boolean;
  isStartOfPreviewing: boolean;
}

const endBorderStyle = {
  borderTopRightRadius: '50%',
  borderBottomRightRadius: '50%',
};

const startBorderStyle = {
  borderTopLeftRadius: '50%',
  borderBottomLeftRadius: '50%',
};

const styles = (theme: Theme) =>
  createStyles({
    root: {
      '&:first-child $rangeIntervalDayPreview': {
        ...startBorderStyle,
        borderLeftColor: theme.palette.divider,
      },
      '&:last-child $rangeIntervalDayPreview': {
        ...endBorderStyle,
        borderRightColor: theme.palette.divider,
      },
    },
    rangeIntervalDayHighlight: {
      borderRadius: 0,
      color: theme.palette.primary.contrastText,
      backgroundColor: alpha(theme.palette.primary.light, 0.6),
      '&:first-child': startBorderStyle,
      '&:last-child': endBorderStyle,
    },
    rangeIntervalDayHighlightStart: {
      ...startBorderStyle,
      paddingLeft: 0,
      marginLeft: DAY_MARGIN / 2,
    },
    rangeIntervalDayHighlightEnd: {
      ...endBorderStyle,
      paddingRight: 0,
      marginRight: DAY_MARGIN / 2,
    },
    day: {
      // Required to overlap preview border
      transform: 'scale(1.1)',
      '& > *': {
        transform: 'scale(0.9)',
      },
    },
    dayOutsideRangeInterval: {
      '&:hover': {
        border: `1px solid ${theme.palette.grey[500]}`,
      },
    },
    dayInsideRangeInterval: {
      color: theme.palette.getContrastText(alpha(theme.palette.primary.light, 0.6)),
    },
    notSelectedDate: {
      backgroundColor: 'transparent',
    },
    rangeIntervalPreview: {
      // replace default day component margin with transparent border to avoid jumping on preview
      border: '2px solid transparent',
    },
    rangeIntervalDayPreview: {
      borderRadius: 0,
      border: `2px dashed ${theme.palette.divider}`,
      borderLeftColor: 'transparent',
      borderRightColor: 'transparent',
      '&$rangeIntervalDayPreviewStart': {
        borderLeftColor: theme.palette.divider,
        ...startBorderStyle,
      },
      '&$rangeIntervalDayPreviewEnd': {
        borderRightColor: theme.palette.divider,
        ...endBorderStyle,
      },
    },
    rangeIntervalDayPreviewStart: {},
    rangeIntervalDayPreviewEnd: {},
  });

/**
 * @ignore - do not document.
 */
const DateRangePickerDay = React.forwardRef(function DateRangePickerDay<TDate>(
  props: DateRangePickerDayProps<TDate> & WithStyles<typeof styles>,
  ref: React.Ref<HTMLButtonElement>,
) {
  const {
    classes,
    className,
    day,
    outsideCurrentMonth,
    isEndOfHighlighting,
    isEndOfPreviewing,
    isHighlighting,
    isPreviewing,
    isStartOfHighlighting,
    isStartOfPreviewing,
    selected,
    ...other
  } = props;
  const utils = useUtils<TDate>();

  const isEndOfMonth = utils.isSameDay(day, utils.endOfMonth(day));
  const isStartOfMonth = utils.isSameDay(day, utils.startOfMonth(day));

  const shouldRenderHighlight = isHighlighting && !outsideCurrentMonth;
  const shouldRenderPreview = isPreviewing && !outsideCurrentMonth;

  return (
    <div
      data-mui-test={shouldRenderHighlight ? 'DateRangeHighlight' : undefined}
      className={clsx(classes.root, className, {
        [classes.rangeIntervalDayHighlight]: shouldRenderHighlight,
        [classes.rangeIntervalDayHighlightEnd]: isEndOfHighlighting || isEndOfMonth,
        [classes.rangeIntervalDayHighlightStart]: isStartOfHighlighting || isStartOfMonth,
      })}
    >
      <div
        data-mui-test={shouldRenderPreview ? 'DateRangePreview' : undefined}
        className={clsx(classes.rangeIntervalPreview, {
          [classes.rangeIntervalDayPreview]: shouldRenderPreview,
          [classes.rangeIntervalDayPreviewEnd]: isEndOfPreviewing || isEndOfMonth,
          [classes.rangeIntervalDayPreviewStart]: isStartOfPreviewing || isStartOfMonth,
        })}
      >
        <PickersDay<TDate>
          {...other}
          ref={ref}
          disableMargin
          allowSameDateSelection
          allowKeyboardControl={false}
          day={day}
          selected={selected}
          outsideCurrentMonth={outsideCurrentMonth}
          data-mui-test="DateRangeDay"
          className={clsx(classes.day, {
            [classes.notSelectedDate]: !selected,
            [classes.dayOutsideRangeInterval]: !isHighlighting,
            [classes.dayInsideRangeInterval]: !selected && isHighlighting,
          })}
        />
      </div>
    </div>
  );
});

(DateRangePickerDay as any).propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * @ignore
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The date to show.
   */
  day: PropTypes.any.isRequired,
  /**
   * @ignore
   */
  isEndOfHighlighting: PropTypes.bool.isRequired,
  /**
   * @ignore
   */
  isEndOfPreviewing: PropTypes.bool.isRequired,
  /**
   * @ignore
   */
  isHighlighting: PropTypes.bool.isRequired,
  /**
   * @ignore
   */
  isPreviewing: PropTypes.bool.isRequired,
  /**
   * @ignore
   */
  isS
...[8809 characters omitted]...
sArray(date) ? day : utils.mergeDateAndTime(day, date || now);

      onChange(finalDate, isFinish);
    },
    [date, now, onChange, utils],
  );

  const initialDate = Array.isArray(date) ? date[0] : date;

  const nowFocusedDay = focusedDay || initialDate || now;
  useGlobalKeyDown(Boolean(allowKeyboardControl), {
    [keycode.ArrowUp]: () => changeFocusedDay(utils.addDays(nowFocusedDay, -7)),
    [keycode.ArrowDown]: () => changeFocusedDay(utils.addDays(nowFocusedDay, 7)),
    [keycode.ArrowLeft]: () =>
      changeFocusedDay(utils.addDays(nowFocusedDay, theme.direction === 'ltr' ? -1 : 1)),
    [keycode.ArrowRight]: () =>
      changeFocusedDay(utils.addDays(nowFocusedDay, theme.direction === 'ltr' ? 1 : -1)),
    [keycode.Home]: () => changeFocusedDay(utils.startOfWeek(nowFocusedDay)),
    [keycode.End]: () => changeFocusedDay(utils.endOfWeek(nowFocusedDay)),
    [keycode.PageUp]: () => changeFocusedDay(utils.getNextMonth(nowFocusedDay)),
    [keycode.PageDown]: () => changeFocusedDay(utils.getPreviousMonth(nowFocusedDay)),
  });

  const currentMonthNumber = utils.getMonth(currentMonth);
  const selectedDates = (Array.isArray(date) ? date : [date])
    .filter(Boolean)
    .map((selectedDateItem) => selectedDateItem && utils.startOfDay(selectedDateItem));

  return (
    <React.Fragment>
      <div className={classes.daysHeader}>
        {utils.getWeekdays().map((day, i) => (
          <Typography
            aria-hidden
            key={day + i.toString()}
            variant="caption"
            className={classes.weekDayLabel}
          >
            {day.charAt(0).toUpperCase()}
          </Typography>
        ))}
      </div>

      {loading ? (
        <div className={classes.loadingContainer}>{renderLoading()}</div>
      ) : (
        <SlideTransition
          transKey={currentMonthNumber}
          onExited={onMonthSwitchingAnimationEnd}
          reduceAnimations={reduceAnimations}
          slideDirection={slideDirection}
          className={clsx(classes.root, className)}
          {...TransitionProps}
        >
          <div data-mui-test="pickers-calendar" role="grid" className={classes.weekContainer}>
            {utils.getWeekArray(currentMonth).map((week) => (
              <div role="row" key={`week-${week[0]}`} className={classes.week}>
                {week.map((day) => {
                  const dayProps: PickersDayProps<TDate> = {
                    key: (day as any)?.toString(),
                    day,
                    role: 'cell',
                    isAnimating: isMonthSwitchingAnimating,
                    disabled: isDateDisabled(day),
                    allowKeyboardControl,
                    allowSameDateSelection,
                    focused:
                      allowKeyboardControl &&
                      Boolean(focusedDay) &&
                      utils.isSameDay(day, nowFocusedDay),
                    today: utils.isSameDay(day, now),
                    outsideCurrentMonth: utils.getMonth(day) !== currentMonthNumber,
                    selected: selectedDates.some(
                      (selectedDate) => selectedDate && utils.isSameDay(selectedDate, day),
                    ),
                    disableHighlightToday,
                    showDaysOutsideCurrentMonth,
                    focusable:
                      allowKeyboardControl &&
                      Boolean(nowFocusedDay) &&
                      utils.toJsDate(nowFocusedDay).getDate() === utils.toJsDate(day).getDate(),
                    onDayFocus: changeFocusedDay,
                    onDaySelect: handleDaySelect,
                  };

                  return renderDay ? (
                    renderDay(day, selectedDates, dayProps)
                  ) : (
                    <PickersDay {...dayProps} />
import * as React from 'react';
import { useUtils, MuiPickersAdapter } from './useUtils';

export interface ValidationProps<TError, TDateValue> {
  /**
   * Callback that fired when input value or new `value` prop validation returns **new** validation error (or value is valid after error).
   * In case of validation error detected `reason` prop return non-null value and `TextField` must be displayed in `error` state.
   * This can be used to render appropriate form error.
   *
   * [Read the guide](https://next.material-ui-pickers.dev/guides/forms) about form integration and error displaying.
   * @DateIOType
   */
  onError?: (reason: TError, value: TDateValue) => void;
}

export interface ValidationHookOptions<TError> {
  defaultValidationError?: TError;
  isSameError?: (a: TError, b: TError) => boolean;
}

const defaultIsSameError = (a: unknown, b: unknown) => a === b;

export function makeValidationHook<
  TError,
  TDateValue,
  TProps extends ValidationProps<TError, TDateValue>
>(
  validateFn: (utils: MuiPickersAdapter, value: TDateValue, props: TProps) => TError,
  { defaultValidationError, isSameError = defaultIsSameError }: ValidationHookOptions<TError> = {},
) {
  return (value: TDateValue, props: TProps) => {
    const utils = useUtils();
    const previousValidationErrorRef = React.useRef<TError>(
      defaultValidationError || null,
    ) as React.MutableRefObject<TError>;

    const validationError = validateFn(utils, value, props);

    React.useEffect(() => {
      if (props.onError && !isSameError(validationError, previousValidationErrorRef.current)) {
        props.onError(validationError, value);
      }

      previousValidationErrorRef.current = validationError;
    }, [previousValidationErrorRef, props, validationError, value]);

    return validationError;
  };
}
import { expect } from 'chai';
import { adapterToUse } from './test-utils';
import { findClosestEnabledDate } from './date-utils';

describe('findClosestEnabledDate', () => {
  const day18thText = adapterToUse.format(
    adapterToUse.date('2018-08-18T00:00:00.000'),
    'dayOfMonth',
  );
  const only18th = (date: any) => adapterToUse.format(date, 'dayOfMonth') !== day18thText;

  // TODO
  // eslint-disable-next-line mocha/no-skipped-tests
  it.skip('should fallback to today if all dates are disabled', () => {
    const result = findClosestEnabledDate({
      date: adapterToUse.date('2000-01-01T00:00:00.000'),
      minDate: adapterToUse.date('1999-01-01T00:00:00.000'), // Use close-by min/max dates to reduce the test runtime.
      maxDate: adapterToUse.date('2001-01-01T00:00:00.000'),
      utils: adapterToUse,
      shouldDisableDate: () => true,
      disableFuture: false,
      disablePast: false,
    });

    expect(adapterToUse.isEqual(result, adapterToUse.date())).to.be.equal(true);
  });

  it('should return given date if it is enabled', () => {
    const result = findClosestEnabledDate({
      date: adapterToUse.date('2000-01-01T00:00:00.000'),
      minDate: adapterToUse.date('1900-01-01T00:00:00.000'),
      maxDate: adapterToUse.date('2100-01-01T00:00:00.000'),
      utils: adapterToUse,
      shouldDisableDate: () => false,
      disableFuture: false,
      disablePast: false,
    })!;

    expect(adapterToUse.isSameDay(result, adapterToUse.date('2000-01-01T00:00:00.000'))).to.equal(
      true,
import * as React from 'react';
import { parseISO } from 'date-fns';
import { createClientRender, fireEvent, screen } from 'test/utils';
import { queryHelpers, Matcher, MatcherOptions } from '@testing-library/react/pure';
import { TransitionProps } from '@material-ui/core/transitions';
import AdapterDateFns from '../../AdapterDateFns';
import LocalizationProvider from '../../LocalizationProvider';

// TODO make possible to pass here any utils using cli
/**
 * Wrapper around `@date-io/date-fns` that resolves https://github.com/dmtrKovalenko/date-io/issues/479.
 * We're not using `adapter.date` in the implementation which means the implementation is safe.
 * But we do use it in tests where usage of ISO dates without timezone is problematic
 */
export class AdapterClassToUse extends AdapterDateFns {
  date(value?: any): Date {
    if (typeof value === 'string') {
      return parseISO(value);
    }
    return super.date(value);
  }
}
export const adapterToUse = new AdapterClassToUse();

export const FakeTransitionComponent = React.forwardRef<HTMLDivElement, TransitionProps>(
  function FakeTransitionComponent({ children }, ref) {
    // set tabIndex in case it is used as a child of <TrapFocus />
    return (
      <div ref={ref} tabIndex={-1}>
        {children}
      </div>
    );
  },
);

interface PickerRenderOptions {
  // object for date-fns, string for other adapters
  locale?: string | object;
}

export function createPickerRender({
  locale,
  ...renderOptions
}: PickerRenderOptions & import('test/utils').RenderOptions) {
  const clientRender = createClientRender(renderOptions);

  return (node: React.ReactNode) =>
    clientRender(
      <LocalizationProvider locale={locale} dateAdapter={AdapterClassToUse}>
        {node}
      </LocalizationProvider>,
    );
}

export const queryByMuiTest = queryHelpers.queryByAttribute.bind(null, 'data-mui-test');
export const queryAllByMuiTest = queryHelpers.queryAllByAttribute.bind(null, 'data-mui-test');

export function getAllByMuiTest(
  id: Matcher,
  container: HTMLElement = document.body,
  options?: MatcherOptions,
): Element[] {
  const els = queryAllByMuiTest(container, id, options);
  if (!els.length) {
    throw queryHelpers.getElementError(
      `Unable to find an element by: [data-mui-test="${id}"]`,
      container,
    );
  }
  return els;
}

export function getByMuiTest(...args: Parameters<typeof getAllByMuiTest>): Element {
  const result = getAllByMuiTest(...args);
  if (result.length > 0) {
    return result[0];
  }

  throw queryHelpers.getElementError(
    `Unable to find an element by: [data-mui-test="${args[0]}"]`,
    document.body,
  );
}

export function openDesktopPicker() {
  fireEvent.click(screen.getByLabelText(/choose date/i));
}

export function openMobilePicker() {
  fireEvent.click(screen.getByRole('textbox'));
}

~~~

#### 6. bash

~~~
cd packages/material-ui-lab/src; sed -n 60,420p PickersDay/PickersDay.tsx; cat DateRangePickerDay/DateRangePickerDay.test.tsx; grep -n "allowSame" -B5 -A5 DatePicker/DatePicker.spec.tsx; git log --oneline -8 -- DateRangePicker internal/pickers/date-utils.ts DateRangePickerDay; git log --oneline -S"allowSameDateSelection" | head
~~~

**Result 6**

~~~
exit code 0, 4.1s
    today: {
      '&:not($selected)': {
        border: `1px solid ${theme.palette.text.secondary}`,
      },
    },
    dayLabel: {
      // need for overrides
    },
    selected: {},
    disabled: {},
  });

export type PickersDayClassKey = keyof WithStyles<typeof styles>['classes'];

export interface PickersDayProps<TDate> extends ExtendMui<ButtonBaseProps> {
  /**
   * The date to show.
   */
  day: TDate;
  /**
   * If `true`, the day element will be focused during the first mount.
   */
  focused?: boolean;
  /**
   * If `true`, allows to focus by tabbing.
   */
  focusable?: boolean;
  /**
   * If `true`, day is outside of month and will be hidden.
   */
  outsideCurrentMonth: boolean;
  /**
   * If `true`, renders as today date.
   */
  today?: boolean;
  /**
   * If `true`, renders as disabled.
   */
  disabled?: boolean;
  /**
   * If `true`, renders as selected.
   */
  selected?: boolean;
  /**
   * If `true`, keyboard control and focus management is enabled.
   */
  allowKeyboardControl?: boolean;
  /**
   * If `true`, days are rendering without margin. Useful for displaying linked range of days.
   */
  disableMargin?: boolean;
  /**
   * If `true`, days that have `outsideCurrentMonth={true}` are displayed.
   * @default false
   */
  showDaysOutsideCurrentMonth?: boolean;
  /**
   * If `true`, todays date is rendering without highlighting with circle.
   * @default false
   */
  disableHighlightToday?: boolean;
  /**
   * If `true`, `onChange` is fired on click even if the same date is selected.
   * @default false
   */
  allowSameDateSelection?: boolean;
  isAnimating?: boolean;
  onDayFocus?: (day: TDate) => void;
  onDaySelect: (day: TDate, isFinish: PickerSelectionState) => void;
}

/**
 * @ignore - do not document.
 */
const PickersDay = React.forwardRef(function PickersDay<TDate>(
  props: PickersDayProps<TDate> & WithStyles<typeof styles>,
  forwardedRef: React.Ref<HTMLButtonElement>,
) {
  const {
    allowKeyboardControl,
    allowSameDateSelection = false,
    classes,
    className,
    day,
    disabled = false,
    disableHighlightToday = false,
    disableMargin = false,
    focusable = false,
    focused = false,
    hidden,
    isAnimating,
    onClick,
    onDayFocus,
    onDaySelect,
    onFocus,
    onKeyDown,
    outsideCurrentMonth,
    selected = false,
    showDaysOutsideCurrentMonth = false,
    today: isToday = false,
    ...other
  } = props;

  const utils = useUtils();
  const canAutoFocus = useCanAutoFocus();
  const ref = React.useRef<HTMLButtonElement>(null);
  const handleRef = useForkRef(ref, forwardedRef);

  React.useEffect(() => {
    if (
      focused &&
      !disabled &&
      !isAnimating &&
      !outsideCurrentMonth &&
      ref.current &&
      allowKeyboardControl &&
      canAutoFocus
    ) {
      ref.current.focus();
    }
  }, [allowKeyboardControl, canAutoFocus, disabled, focused, isAnimating, outsideCurrentMonth]);

  const handleFocus = (event: React.FocusEvent<HTMLButtonElement>) => {
    if (!focused && onDayFocus) {
      onDayFocus(day);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    if (!allowSameDateSelection && selected) return;

    if (!disabled) {
      onDaySelect(day, 'finish');
    }

    if (onClick) {
      onClick(event);
    }
  };

  const handleKeyDown = onSpaceOrEnter(() => {
    if (!disabled) {
      onDaySelect(day, 'finish');
    }
  }, onKeyDown);

  const dayClassName = clsx(
    classes.root,
    {
      [classes.selected]: selected,
      [classes.dayWithMargin]: !disableMargin,
      [classes.today]: !disableHighlightToday && isToday,
      [classes.dayOutsideMonth]: outsideCurrentMonth && showDaysOutsideCurrentMonth,
    },
    className,
  );

  if (outsideCurrentMonth && !showDaysOutsideCurrentMonth) {
    return <div aria-hidden className={clsx(dayClassName, classes.hiddenDaySpacingFiller)} />;
  }

  return (
    <ButtonBase
      ref={handleRef}
      centerRipple
      data-mui-test="day"
      disabled={disabled}
      aria-label={utils.format(day, 'fullDate')}
      tabIndex={focused || focusable ? 0 : -1}
      className={dayClassName}
      onFocus={handleFocus}
      onKeyDown={handleKeyDown}
      onClick={handleClick}
      {...other}
    >
      <span className={classes.dayLabel}>{utils.format(day, 'dayOfMonth')}</span>
    </ButtonBase>
  );
});

export const areDayPropsEqual = (
  prevProps: PickersDayProps<any>,
  nextProps: PickersDayProps<any>,
) => {
  return (
    prevProps.focused === nextProps.focused &&
    prevProps.focusable === nextProps.focusable &&
    prevProps.isAnimating === nextProps.isAnimating &&
    prevProps.today === nextProps.today &&
    prevProps.disabled === nextProps.disabled &&
    prevProps.selected === nextProps.selected &&
    prevProps.allowKeyboardControl === nextProps.allowKeyboardControl &&
    prevProps.disableMargin === nextProps.disableMargin &&
    prevProps.showDaysOutsideCurrentMonth === nextProps.showDaysOutsideCurrentMonth &&
    prevProps.disableHighlightToday === nextProps.disableHighlightToday &&
    prevProps.className === nextProps.className &&
    prevProps.outsideCurrentMonth === nextProps.outsideCurrentMonth &&
    prevProps.onDayFocus === nextProps.onDayFocus &&
    prevProps.onDaySelect === nextProps.onDaySelect
  );
};

(PickersDay as any).propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * If `true`, keyboard control and focus management is enabled.
   */
  allowKeyboardControl: PropTypes.bool,
  /**
   * If `true`, `onChange` is fired on click even if the same date is selected.
   * @default false
   */
  allowSameDateSelection: PropTypes.bool,
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * @ignore
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The date to show.
   */
  day: PropTypes.any.isRequired,
  /**
   * If `true`, renders as disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, todays date is rendering without highlighting with circle.
   * @default false
   */
  disableHighlightToday: PropTypes.bool,
  /**
   * If `true`, days are rendering without margin. Useful for displaying linked range of days.
   */
  disableMargin: PropTypes.bool,
  /**
   * If `true`, allows to focus by tabbing.
   */
  focusable: PropTypes.bool,
  /**
   * If `true`, the day element will be focused during the first mount.
   */
  focused: PropTypes.bool,
  /**
   * @ignore
   */
  hidden: PropTypes.bool,
  /**
   * @ignore
   */
  isAnimating: PropTypes.bool,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
  /**
   * @ignore
   */
  onDayFocus: PropTypes.func,
  /**
   * @ignore
   */
  onDaySelect: PropTypes.func.isRequired,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * If `true`, day is outside of month and will be hidden.
   */
  outsideCurrentMonth: PropTypes.bool.isRequired,
  /**
   * If `true`, renders as selected.
   */
  selected: PropTypes.bool,
  /**
   * If `true`, days that have `outsideCurrentMonth={true}` are displayed.
   * @default false
   */
  showDaysOutsideCurrentMonth: PropTypes.bool,
  /**
   * If `true`, renders as today date.
   */
  today: PropTypes.bool,
};

export default withStyles(styles, { name: 'MuiPickersDay' })(
  React.memo(PickersDay, areDayPropsEqual),
) as <TDate>(props: PickersDayProps<TDate> & React.RefAttributes<HTMLButtonElement>) => JSX.Element;
import * as React from 'react';
import { getClasses, createMount, describeConformance } from 'test/utils';
import LocalizationProvider from '@material-ui/lab/LocalizationProvider';
import DateRangePickerDay from '@material-ui/lab/DateRangePickerDay';
import { adapterToUse, AdapterClassToUse } from '../internal/pickers/test-utils';

describe('<DateRangePickeryarDay />', () => {
  const mount = createMount();
  let classes: Record<string, string>;

  const localizedMount = (node: React.ReactNode) => {
    return mount(
      <LocalizationProvider dateAdapter={AdapterClassToUse}>{node}</LocalizationProvider>,
    );
  };

  before(() => {
    classes = getClasses(
      <DateRangePickerDay
        day={adapterToUse.date()}
        outsideCurrentMonth={false}
        selected
        focused
        onDaySelect={() => {}}
        isHighlighting
        isPreviewing
        isStartOfPreviewing
        isEndOfPreviewing
        isStartOfHighlighting
        isEndOfHighlighting
      />,
    );
  });

  describeConformance(
    <DateRangePickerDay
      day={adapterToUse.date()}
      outsideCurrentMonth={false}
      selected
      focused
      onDaySelect={() => {}}
      isHighlighting
      isPreviewing
      isStartOfPreviewing
      isEndOfPreviewing
      isStartOfHighlighting
      isEndOfHighlighting
    />,
    () => ({
      classes,
      inheritComponent: 'button',
      mount: localizedMount,
      refInstanceof: window.HTMLButtonElement,
      // cannot test reactTestRenderer because of required context
      skip: ['componentProp', 'reactTestRenderer', 'propsSpread', 'refForwarding'],
    }),
  );
});
73-  onChange={(date) => date?.format()}
74-/>;
75-
76-<PickersDay<Date>
77-  day={new Date()}
78:  allowSameDateSelection
79-  outsideCurrentMonth
80-  onDaySelect={(date) => date?.getDay()}
81-/>;
82-
83-// Edge case and known issue. When the passed `value` is not a date type
d76aadf75 [DatePicker] Add missing exports (#23621)
35e674311 [lab] Export adapters as sub-packages (#23568)
b750c3200 [test] Remove data-mui-test from tests (#23498)
96118a224 [test] Use adapter instead of native Date (#23475)
0b069d97f [DatePicker] Squash compat commits
0b069d97f [DatePicker] Squash compat commits
6d9b428cb [typescript] Make all components generic for date type (#2045)
f71706aec [docs] Migrate demos to TypeScript (#2030)
32b7483c3 [DateTimePicker] Allow same date selection (#2016)
6b0d30bba [DatePicker] Don't run onChange if same date selected (#1967)

~~~

**Solver note**

~~~
The bug is in `isRangeValid`, which requires start to be strictly before end and is shared by validation, highlighting, preview and the "finish" state. I'm checking how its callers pass ranges and how the adapters handle zero-length ones.


~~~

#### 7. bash

~~~
cd packages/material-ui-lab/src; cat internal/pickers/hooks/usePickerState.ts; sed -n 95,215p DateRangePicker/DateRangePickerViewDesktop.tsx; sed -n 60,110p DateRangePicker/DateRangePickerViewMobile.tsx; cat DateRangePicker/RangeTypes.ts
~~~

**Result 7**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { useOpenState } from './useOpenState';
import { WrapperVariant } from '../wrappers/Wrapper';
import { BasePickerProps } from '../typings/BasePicker';
import { useUtils, useNow, MuiPickersAdapter } from './useUtils';

export interface PickerStateValueManager<TInput, TDateValue> {
  parseInput: (utils: MuiPickersAdapter, props: BasePickerProps<TInput, TDateValue>) => TDateValue;
  emptyValue: TDateValue;
  areValuesEqual: (
    utils: MuiPickersAdapter,
    valueLeft: TDateValue,
    valueRight: TDateValue,
  ) => boolean;
}

export type PickerSelectionState = 'partial' | 'shallow' | 'finish';

export function usePickerState<TInput, TDateValue>(
  props: BasePickerProps<TInput, TDateValue>,
  valueManager: PickerStateValueManager<TInput, TDateValue>,
) {
  const {
    inputFormat,
    disabled,
    readOnly,
    onAccept,
    onChange,
    disableCloseOnSelect,
    value,
  } = props;

  if (!inputFormat) {
    throw new Error('inputFormat prop is required');
  }

  const now = useNow();
  const utils = useUtils();
  const { isOpen, setIsOpen } = useOpenState(props);
  const [pickerDate, setPickerDate] = React.useState(valueManager.parseInput(utils, props));

  // Mobile keyboard view is a special case.
  // When it's open picker should work like closed, cause we are just showing text field
  const [isMobileKeyboardViewOpen, setMobileKeyboardViewOpen] = React.useState(false);

  React.useEffect(() => {
    const parsedDateValue = valueManager.parseInput(utils, props);
    setPickerDate((currentPickerDate) => {
      if (!valueManager.areValuesEqual(utils, currentPickerDate, parsedDateValue)) {
        return parsedDateValue;
      }

      return currentPickerDate;
    });
    // We need to react only on value change, because `date` could potentially return new Date() on each render
  }, [value, utils]); // eslint-disable-line

  const acceptDate = React.useCallback(
    (acceptedDate: TDateValue, needClosePicker: boolean) => {
      onChange(acceptedDate);

      if (needClosePicker) {
        setIsOpen(false);

        if (onAccept) {
          onAccept(acceptedDate);
        }
      }
    },
    [onAccept, onChange, setIsOpen],
  );

  const wrapperProps = React.useMemo(
    () => ({
      open: isOpen,
      onClear: () => acceptDate(valueManager.emptyValue, true),
      onAccept: () => acceptDate(pickerDate, true),
      onDismiss: () => setIsOpen(false),
      onSetToday: () => {
        // TODO FIX ME
        setPickerDate(now as any);
        acceptDate(now as any, !disableCloseOnSelect);
      },
    }),
    [acceptDate, disableCloseOnSelect, isOpen, now, pickerDate, setIsOpen, valueManager.emptyValue],
  );

  const pickerProps = React.useMemo(
    () => ({
      date: pickerDate,
      isMobileKeyboardViewOpen,
      toggleMobileKeyboardView: () => setMobileKeyboardViewOpen(!isMobileKeyboardViewOpen),
      onDateChange: (
        newDate: TDateValue,
        wrapperVariant: WrapperVariant,
        selectionState: PickerSelectionState = 'partial',
      ) => {
        setPickerDate(newDate);
        if (selectionState === 'partial') {
          acceptDate(newDate, false);
        }

        if (selectionState === 'finish') {
          const shouldCloseOnSelect = !(disableCloseOnSelect ?? wrapperVariant === 'mobile');
          acceptDate(newDate, shouldCloseOnSelect);
        }

        // if selectionState === "shallow" do nothing (we already update picker state)
      },
    }),
    [acceptDate, disableCloseOnSelect, isMobileKeyboardViewOpen, pickerDate],
  );

  const inputProps = React.useMemo(
    () => ({
      onChange,
      inputFormat,
      open: isOpen,
      rawValue: value,
      openPicker: () => !readOnly && !disabled && setIsOpen(true),
    }),
    [onChange, inputFormat, isOpen, value, readOnly, disabled, setIsOpen],
  );

  const pickerState = { pickerProps, inputProps, wrapperProps };
  React.useDebugValue(pickerState, () => ({
    MuiPickerState: {
      pickerDate,
      other: pickerState,
    },
  }));

  return pickerState;
}
    leftArrowButtonProps,
    leftArrowButtonText = 'previous month',
    leftArrowIcon,
    rightArrowButtonProps,
    rightArrowButtonText = 'next month',
    rightArrowIcon,
    onChange,
    disableFuture,
    disablePast,
    // eslint-disable-next-line @typescript-eslint/naming-convention
    minDate: __minDate,
    // eslint-disable-next-line @typescript-eslint/naming-convention
    maxDate: __maxDate,
    currentlySelectingRangeEnd,
    currentMonth,
    renderDay = (_, dateRangeProps) => <DateRangeDay {...dateRangeProps} />,
    ...other
  } = props;

  const utils = useUtils<TDate>();
  const minDate = __minDate || utils.date(defaultMinDate);
  const maxDate = __maxDate || utils.date(defaultMaxDate);

  const [rangePreviewDay, setRangePreviewDay] = React.useState<TDate | null>(null);

  const isNextMonthDisabled = useNextMonthDisabled(currentMonth, { disableFuture, maxDate });
  const isPreviousMonthDisabled = usePreviousMonthDisabled(currentMonth, { disablePast, minDate });

  const previewingRange = calculateRangePreview({
    utils,
    range: date,
    newDate: rangePreviewDay,
    currentlySelectingRangeEnd,
  });

  const handleDayChange = React.useCallback(
    (day: TDate | null) => {
      setRangePreviewDay(null);
      onChange(day);
    },
    [onChange],
  );

  const handlePreviewDayChange = (newPreviewRequest: TDate) => {
    if (!isWithinRange(utils, newPreviewRequest, date)) {
      setRangePreviewDay(newPreviewRequest);
    } else {
      setRangePreviewDay(null);
    }
  };

  const CalendarTransitionProps = React.useMemo(
    () => ({
      onMouseLeave: () => setRangePreviewDay(null),
    }),
    [],
  );

  const selectNextMonth = React.useCallback(() => {
    changeMonth(utils.getNextMonth(currentMonth));
  }, [changeMonth, currentMonth, utils]);

  const selectPreviousMonth = React.useCallback(() => {
    changeMonth(utils.getPreviousMonth(currentMonth));
  }, [changeMonth, currentMonth, utils]);

  return (
    <div className={classes.root}>
      {getCalendarsArray(calendars).map((_, index) => {
        const monthOnIteration = utils.setMonth(currentMonth, utils.getMonth(currentMonth) + index);

        return (
          <div key={index} className={classes.rangeCalendarContainer}>
            <ArrowSwitcher
              className={classes.arrowSwitcher}
              onLeftClick={selectPreviousMonth}
              onRightClick={selectNextMonth}
              isLeftHidden={index !== 0}
              isRightHidden={index !== calendars - 1}
              isLeftDisabled={isPreviousMonthDisabled}
              isRightDisabled={isNextMonthDisabled}
              leftArrowButtonProps={leftArrowButtonProps}
              leftArrowButtonText={leftArrowButtonText}
              leftArrowIcon={leftArrowIcon}
              rightArrowButtonProps={rightArrowButtonProps}
              rightArrowButtonText={rightArrowButtonText}
              rightArrowIcon={rightArrowIcon}
              text={utils.format(monthOnIteration, 'monthAndYear')}
            />
            <PickersCalendar<TDate>
              {...other}
              key={index}
              date={date}
              onFocusedDayChange={doNothing}
              className={classes.calendar}
              onChange={handleDayChange}
              currentMonth={monthOnIteration}
              TransitionProps={CalendarTransitionProps}
              renderDay={(day, __, DayProps) =>
                renderDay(day, {
                  isPreviewing: isWithinRange(utils, day, previewingRange),
                  isStartOfPreviewing: isStartOfRange(utils, day, previewingRange),
                  isEndOfPreviewing: isEndOfRange(utils, day, previewingRange),
                  isHighlighting: isWithinRange(utils, day, date),
                  isStartOfHighlighting: isStartOfRange(utils, day, date),
                  isEndOfHighlighting: isEndOfRange(utils, day, date),
                  onMouseEnter: () => handlePreviewDayChange(day),
                  ...DayProps,
                })
              }
            />
          </div>
        );
      })}
    </div>
  );
}

export default withStyles(styles, { name: 'MuiPickersDesktopDateRangeCalendar' })(
  DateRangePickerViewDesktop,
) as <TDate>(props: DesktopDateRangeCalendarProps<TDate>) => JSX.Element;
    <React.Fragment>
      <PickersCalendarHeader
        openView="date"
        views={onlyDateView}
        onMonthChange={changeMonth as any}
        leftArrowButtonText={leftArrowButtonText}
        leftArrowButtonProps={leftArrowButtonProps}
        leftArrowIcon={leftArrowIcon}
        rightArrowButtonProps={rightArrowButtonProps}
        rightArrowButtonText={rightArrowButtonText}
        rightArrowIcon={rightArrowIcon}
        minDate={minDate}
        maxDate={maxDate}
        {...other}
      />
      <PickersCalendar<TDate>
        {...other}
        date={date}
        onChange={onChange}
        onFocusedDayChange={doNothing}
        renderDay={(day, _, DayProps) =>
          renderDay(day, {
            isPreviewing: false,
            isStartOfPreviewing: false,
            isEndOfPreviewing: false,
            isHighlighting: isWithinRange(utils, day, date),
            isStartOfHighlighting: isStartOfRange(utils, day, date),
            isEndOfHighlighting: isEndOfRange(utils, day, date),
            ...DayProps,
          })
        }
      />
    </React.Fragment>
  );
}
import { ParsableDate } from '../internal/pickers/constants/prop-types';
import { AllSharedPickerProps } from '../internal/pickers/Picker/SharedPickerProps';

export type RangeInput<TDate> = [ParsableDate<TDate>, ParsableDate<TDate>];
export type DateRange<TDate> = [TDate | null, TDate | null];
export type NonEmptyDateRange<TDate> = [TDate, TDate];

export type AllSharedDateRangePickerProps<TDate> = Omit<
  AllSharedPickerProps<RangeInput<TDate>, DateRange<TDate>>,
  'renderInput' | 'orientation'
> &
  import('./DateRangePickerInput').ExportedDateRangePickerInputProps;

export interface CurrentlySelectingRangeEndProps {
  currentlySelectingRangeEnd: 'start' | 'end';
  setCurrentlySelectingRangeEnd: (newSelectingEnd: 'start' | 'end') => void;
}

~~~

#### 8. bash

~~~
for a in date-fns dayjs luxon moment; do echo "== $a"; grep -n -A8 "this.isWithinRange = \|this.isSameDay = \|isWithinRange(\|isSameDay(" node_modules/@date-io/$a/build/index.js; done; grep -n "\"typescript\"" packages/material-ui-lab/package.json; ls packages/material-ui-lab/src/*DateRangePicker; grep -rn "invalidRange\|aria-invalid" packages/material-ui-lab/src | head; cat packages/material-ui-lab/src/DatePicker/DatePicker.test.tsx | grep -n "onError" -A25 | head -60
~~~

**Result 8**

~~~
exit code 0, 0.4s
== date-fns
== dayjs
== luxon
== moment
36:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json"
packages/material-ui-lab/src/DateRangePicker:
DateRangePicker.test.tsx
DateRangePicker.tsx
DateRangePickerInput.tsx
DateRangePickerToolbar.tsx
DateRangePickerView.tsx
DateRangePickerViewDesktop.tsx
DateRangePickerViewMobile.tsx
RangeTypes.ts
date-range-manager.test.ts
date-range-manager.ts
index.ts
makeDateRangePicker.tsx

packages/material-ui-lab/src/DesktopDateRangePicker:
DesktopDateRangePicker.tsx
index.ts

packages/material-ui-lab/src/MobileDateRangePicker:
MobileDateRangePicker.tsx
index.ts

packages/material-ui-lab/src/StaticDateRangePicker:
StaticDateRangePicker.tsx
index.ts
packages/material-ui-lab/src/internal/pickers/date-utils.ts:223:type DateRangeValidationErrorValue = DateValidationError | 'invalidRange' | null;
packages/material-ui-lab/src/internal/pickers/date-utils.ts:247:    return ['invalidRange', 'invalidRange'];
packages/material-ui-lab/src/DatePicker/DatePickerLocalization.test.tsx:110:        expect(input).to.have.attribute('aria-invalid', 'true');
packages/material-ui-lab/src/DatePicker/DatePickerLocalization.test.tsx:122:        expect(input).to.have.attribute('aria-invalid', 'false');
packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx:51:      expect(screen.getByRole('textbox')).to.have.attr('aria-invalid', 'true');
packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx:60:      expect(screen.getByRole('textbox')).to.have.attr('aria-invalid', 'true');
packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx:64:      expect(screen.getByRole('textbox')).to.have.attr('aria-invalid', 'false');
packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx:106:      expect(input).to.have.attr('aria-invalid', 'true');
packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx:119:      expect(input).to.have.attribute('aria-invalid', 'false');

~~~

#### 9. bash

~~~
ls node_modules/@date-io node_modules/@date-io/*/build; grep -rn -A6 "isWithinRange = \|isSameDay = " node_modules/@date-io/*/build/index.js | head -90
~~~

**Result 9**

~~~
exit code 0, 0.2s
node_modules/@date-io:
core
date-fns
dayjs
luxon
moment

node_modules/@date-io/date-fns/build:
date-fns-utils.d.ts
index.d.ts
index.esm.js
index.js

node_modules/@date-io/dayjs/build:
dayjs-utils.d.ts
index.d.ts
index.esm.js
index.js

node_modules/@date-io/luxon/build:
index.d.ts
index.esm.js
index.js
luxon-utils.d.ts

node_modules/@date-io/moment/build:
index.d.ts
index.esm.js
index.js
moment-utils.d.ts
node_modules/@date-io/date-fns/build/index.js:30:var isSameDay = require('date-fns/isSameDay');
node_modules/@date-io/date-fns/build/index.js-31-var isSameYear = require('date-fns/isSameYear');
node_modules/@date-io/date-fns/build/index.js-32-var isSameMonth = require('date-fns/isSameMonth');
node_modules/@date-io/date-fns/build/index.js-33-var isSameHour = require('date-fns/isSameHour');
node_modules/@date-io/date-fns/build/index.js-34-var isValid = require('date-fns/isValid');
node_modules/@date-io/date-fns/build/index.js-35-var dateFnsParse = require('date-fns/parse');
node_modules/@date-io/date-fns/build/index.js-36-var setHours = require('date-fns/setHours');
--
node_modules/@date-io/date-fns/build/index.js:239:    DateFnsUtils.prototype.isSameDay = function (value, comparing) {
node_modules/@date-io/date-fns/build/index.js-240-        return isSameDay__default['default'](value, comparing);
node_modules/@date-io/date-fns/build/index.js-241-    };
node_modules/@date-io/date-fns/build/index.js-242-    DateFnsUtils.prototype.isSameMonth = function (value, comparing) {
node_modules/@date-io/date-fns/build/index.js-243-        return isSameMonth__default['default'](value, comparing);
node_modules/@date-io/date-fns/build/index.js-244-    };
node_modules/@date-io/date-fns/build/index.js-245-    DateFnsUtils.prototype.isSameYear = function (value, comparing) {
--
node_modules/@date-io/date-fns/build/index.js:314:    DateFnsUtils.prototype.isWithinRange = function (date, _a) {
node_modules/@date-io/date-fns/build/index.js-315-        var start = _a[0], end = _a[1];
node_modules/@date-io/date-fns/build/index.js-316-        return isWithinInterval__default['default'](date, { start: start, end: end });
node_modules/@date-io/date-fns/build/index.js-317-    };
node_modules/@date-io/date-fns/build/index.js-318-    DateFnsUtils.prototype.formatNumber = function (numberToFormat) {
node_modules/@date-io/date-fns/build/index.js-319-        return numberToFormat;
node_modules/@date-io/date-fns/build/index.js-320-    };
--
node_modules/@date-io/dayjs/build/index.js:198:    DayjsUtils.prototype.isSameDay = function (date, comparing) {
node_modules/@date-io/dayjs/build/index.js-199-        return date.isSame(comparing, "day");
node_modules/@date-io/dayjs/build/index.js-200-    };
node_modules/@date-io/dayjs/build/index.js-201-    DayjsUtils.prototype.isSameMonth = function (date, comparing) {
node_modules/@date-io/dayjs/build/index.js-202-        return date.isSame(comparing, "month");
node_modules/@date-io/dayjs/build/index.js-203-    };
node_modules/@date-io/dayjs/build/index.js-204-    DayjsUtils.prototype.isSameYear = function (date, comparing) {
--
node_modules/@date-io/dayjs/build/index.js:288:    DayjsUtils.prototype.isWithinRange = function (date, _a) {
node_modules/@date-io/dayjs/build/index.js-289-        var start = _a[0], end = _a[1];
node_modules/@date-io/dayjs/build/index.js-290-        return date.isBetween(start, end, null, "[]");
node_modules/@date-io/dayjs/build/index.js-291-    };
node_modules/@date-io/dayjs/build/index.js-292-    return DayjsUtils;
node_modules/@date-io/dayjs/build/index.js-293-}());
node_modules/@date-io/dayjs/build/index.js-294-
--
node_modules/@date-io/luxon/build/index.js:128:    LuxonUtils.prototype.isSameDay = function (date, comparing) {
node_modules/@date-io/luxon/build/index.js-129-        return date.hasSame(comparing, "day");
node_modules/@date-io/luxon/build/index.js-130-    };
node_modules/@date-io/luxon/build/index.js-131-    LuxonUtils.prototype.isSameMonth = function (date, comparing) {
node_modules/@date-io/luxon/build/index.js-132-        return date.hasSame(comparing, "month");
node_modules/@date-io/luxon/build/index.js-133-    };
node_modules/@date-io/luxon/build/index.js-134-    LuxonUtils.prototype.isSameYear = function (date, comparing) {
--
node_modules/@date-io/luxon/build/index.js:294:    LuxonUtils.prototype.isWithinRange = function (date, _a) {
node_modules/@date-io/luxon/build/index.js-295-        var start = _a[0], end = _a[1];
node_modules/@date-io/luxon/build/index.js-296-        return (date.equals(start) ||
node_modules/@date-io/luxon/build/index.js-297-            date.equals(end) ||
node_modules/@date-io/luxon/build/index.js-298-            (this.isAfter(date, start) && this.isBefore(date, end)));
node_modules/@date-io/luxon/build/index.js-299-    };
node_modules/@date-io/luxon/build/index.js-300-    return LuxonUtils;
--
node_modules/@date-io/moment/build/index.js:187:    MomentUtils.prototype.isSameDay = function (date, comparing) {
node_modules/@date-io/moment/build/index.js-188-        return date.isSame(comparing, "day");
node_modules/@date-io/moment/build/index.js-189-    };
node_modules/@date-io/moment/build/index.js-190-    MomentUtils.prototype.isSameMonth = function (date, comparing) {
node_modules/@date-io/moment/build/index.js-191-        return date.isSame(comparing, "month");
node_modules/@date-io/moment/build/index.js-192-    };
node_modules/@date-io/moment/build/index.js-193-    MomentUtils.prototype.isSameYear = function (date, comparing) {
--
node_modules/@date-io/moment/build/index.js:276:    MomentUtils.prototype.isWithinRange = function (date, _a) {
node_modules/@date-io/moment/build/index.js-277-        var start = _a[0], end = _a[1];
node_modules/@date-io/moment/build/index.js-278-        return date.isBetween(start, end, null, "[]");
node_modules/@date-io/moment/build/index.js-279-    };
node_modules/@date-io/moment/build/index.js-280-    return MomentUtils;
node_modules/@date-io/moment/build/index.js-281-}());
node_modules/@date-io/moment/build/index.js-282-

~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx",
 "old": "  it('selects the range from the next month', () => {",
 "new": "  [DateRangePicker, DesktopDateRangePicker, MobileDateRangePicker].forEach((Picker, index) => {\n    const name = ['DateRangePicker', 'DesktopDateRangePicker', 'MobileDateRangePicker'][index];\n\n    [undefined, true].forEach((allowSameDateSelection) => {\n      it(`${name} allows a single day range when allowSameDateSelection=${allowSameDateSelection}`, () => {\n        const onErrorMock = spy();\n        render(\n          <Picker\n            allowSameDateSelection={allowSameDateSelection}\n            renderInput={defaultRangeRenderInput}\n            onChange={() => {}}\n            onError={onErrorMock}\n            value={[\n              adapterToUse.date('2018-01-01T00:00:00.000'),\n              adapterToUse.date('2018-01-01T00:00:00.000'),\n            ]}\n          />,\n        );\n\n        const textboxes = screen.getAllByRole('textbox');\n        expect(textboxes[0]).to.have.attribute('aria-invalid', 'false');\n        expect(textboxes[1]).to.have.attribute('aria-invalid', 'false');\n        expect(onErrorMock.callCount).to.equal(0);\n      });\n    });\n  });\n\n  it('is invalid if the end is before the start even with `allowSameDateSelection`', () => {\n    const onErrorMock = spy();\n    render(\n      <DesktopDateRangePicker\n        allowSameDateSelection\n        renderInput={defaultRangeRenderInput}\n        onChange={() => {}}\n        onError={onErrorMock}\n        value={[\n          adapterToUse.date('2018-01-02T00:00:00.000'),\n          adapterToUse.date('2018-01-01T00:00:00.000'),\n        ]}\n      />,\n    );\n\n    const textboxes = screen.getAllByRole('textbox');\n    expect(textboxes[0]).to.have.attribute('aria-invalid', 'true');\n    expect(textboxes[1]).to.have.attribute('aria-invalid', 'true');\n    expect(onErrorMock.callCount).to.equal(1);\n    expect(onErrorMock.args[0][0]).to.deep.equal(['invalidRange', 'invalidRange']);\n  });\n\n  [\n    { name: 'DesktopDateRangePicker', Picker: DesktopDateRangePicker },\n    { name: 'StaticDateRangePicker', Picker: StaticDateRangePicker },\n  ].forEach(({ name, Picker }) => {\n    it(`${name} highlights a single day range`, () => {\n      render(\n        <Picker\n          open\n          renderInput={defaultRangeRenderInput}\n          onChange={() => {}}\n          value={[\n            adapterToUse.date('2018-01-01T00:00:00.000'),\n            adapterToUse.date('2018-01-01T00:00:00.000'),\n          ]}\n        />,\n      );\n\n      expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(1);\n    });\n  });\n\n  it('accepts the range when the same day is selected as start and end', () => {\n    const onChangeMock = spy();\n    const onAcceptMock = spy();\n    render(\n      <DesktopDateRangePicker\n        renderInput={defaultRangeRenderInput}\n        onChange={onChangeMock}\n        onAccept={onAcceptMock}\n        TransitionComponent={FakeTransitionComponent}\n        defaultCalendarMonth={adapterToUse.date('2019-01-01T00:00:00.000')}\n        value={[null, null]}\n      />,\n    );\n\n    fireEvent.focus(screen.getAllByRole('textbox')[0]);\n    fireEvent.click(screen.getByLabelText('Jan 1, 2019'));\n    expect(onAcceptMock.callCount).to.equal(0);\n    fireEvent.click(screen.getByLabelText('Jan 1, 2019'));\n\n    expect(onChangeMock.callCount).to.equal(2);\n    expect(onAcceptMock.callCount).to.equal(1);\n    const [acceptedRange] = onAcceptMock.lastCall.args;\n    expect(acceptedRange[0]).toEqualDateTime(adapterToUse.date('2019-01-01T00:00:00.000'));\n    expect(acceptedRange[1]).toEqualDateTime(adapterToUse.date('2019-01-01T00:00:00.000'));\n  });\n\n  it('selects the range from the next month', () => {"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx",
 "old": "import { DateRange } from '@material-ui/lab/DateRangePicker';\nimport DesktopDateRangePicker from '@material-ui/lab/DesktopDateRangePicker';",
 "new": "import DateRangePicker, { DateRange } from '@material-ui/lab/DateRangePicker';\nimport DesktopDateRangePicker from '@material-ui/lab/DesktopDateRangePicker';\nimport MobileDateRangePicker from '@material-ui/lab/MobileDateRangePicker';"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/internal/pickers/date-utils.test.ts",
 "old": "import { findClosestEnabledDate } from './date-utils';\n",
 "new": "import { findClosestEnabledDate, validateDateRange } from './date-utils';\n\ndescribe('validateDateRange', () => {\n  const invalidRange = ['invalidRange', 'invalidRange'];\n  const morning = adapterToUse.date('2018-08-18T08:00:00.000');\n  const evening = adapterToUse.date('2018-08-18T20:00:00.000');\n  const nextDay = adapterToUse.date('2018-08-19T00:00:00.000');\n\n  it('accepts a range within a single day regardless of the time', () => {\n    expect(validateDateRange(adapterToUse, [morning, morning], {})).to.deep.equal([null, null]);\n    expect(validateDateRange(adapterToUse, [morning, evening], {})).to.deep.equal([null, null]);\n    expect(validateDateRange(adapterToUse, [evening, morning], {})).to.deep.equal([null, null]);\n  });\n\n  it('rejects a range that ends on a day before the start', () => {\n    expect(validateDateRange(adapterToUse, [morning, nextDay], {})).to.deep.equal([null, null]);\n    expect(validateDateRange(adapterToUse, [nextDay, evening], {})).to.deep.equal(invalidRange);\n  });\n\n  it('still applies the date validation to a single day range', () => {\n    expect(\n      validateDateRange(adapterToUse, [morning, morning], { minDate: nextDay }),\n    ).to.deep.equal(['minDate', 'minDate']);\n  });\n\n  it('accepts partial ranges', () => {\n    expect(validateDateRange(adapterToUse, [null, null], {})).to.deep.equal([null, null]);\n    expect(validateDateRange(adapterToUse, [morning, null], {})).to.deep.equal([null, null]);\n    expect(validateDateRange(adapterToUse, [null, morning], {})).to.deep.equal([null, null]);\n  });\n});\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/internal/pickers/date-utils.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "NODE_ENV=test npx mocha packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx packages/material-ui-lab/src/internal/pickers/date-utils.test.ts 2>&1 | grep -v \"^\\s*at \" | head -170",
 "timeout_s": 400
}
~~~

**Result 13**

~~~
exit code 124 (went idle without ending and was stopped), 95.7s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․!!!!!!․!!!․․․․,․․․․․!․․․,․․․․․․․․․․,

  25 passing (4s)
  3 pending
  10 failing

  1) <DateRangePicker />
       DateRangePicker allows a single day range when allowSameDateSelection=undefined:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  2) <DateRangePicker />
       DateRangePicker allows a single day range when allowSameDateSelection=true:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  3) <DateRangePicker />
       DesktopDateRangePicker allows a single day range when allowSameDateSelection=undefined:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  4) <DateRangePicker />
       DesktopDateRangePicker allows a single day range when allowSameDateSelection=true:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  5) <DateRangePicker />
       MobileDateRangePicker allows a single day range when allowSameDateSelection=undefined:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  6) <DateRangePicker />
       MobileDateRangePicker allows a single day range when allowSameDateSelection=true:

      AssertionError: expected input.MuiInputBase-input.MuiOutlinedInput-input[aria-invalid="true"][placeholder="mm/dd/yyyy"][type="tel"][value="01/01/2018"] to have an attribute 'aria-invalid' with the value 'false', but the value was 'true'
      + expected - actual

      -true
      +false


  7) <DateRangePicker />
       DesktopDateRangePicker highlights a single day range:
     TestingLibraryElementError: Unable to find an element by: [data-mui-test="DateRangeHighlight"]

<body>
  <div>
    <div
      class="MuiPickersDateRangePickerInput-root"
    >
      <div
        class="MuiFormControl-root MuiTextField-root"
      >
        <label
          class="MuiFormLabel-root MuiInputLabel-root MuiInputLabel-formControl MuiInputLabel-animated MuiInputLabel-shrink MuiInputLabel-outlined Mui-error Mui-error MuiFormLabel-filled Mui-focused Mui-focused"
          data-shrink="true"
        >
          Start
        </label>
        <div
          class="MuiInputBase-root MuiOutlinedInput-root Mui-error Mui-error Mui-focused Mui-focused MuiInputBase-formControl"
        >
          <input
            aria-invalid="true"
            class="MuiInputBase-input MuiOutlinedInput-input"
            placeholder="mm/dd/yyyy"
            type="tel"
            value="01/01/2018"
          />
          <fieldset
            aria-hidden="true"
            class="PrivateNotchedOutline-root-37 MuiOutlinedInput-notchedOutline"
          >
            <legend
              class="PrivateNotchedOutline-legendLabelled-39 PrivateNotchedOutline-legendNotched-40"
            >
              <span>
                Start
              </span>
            </legend>
          </fieldset>
        </div>
        <p
          class="MuiFormHelperText-root MuiFormHelperText-contained Mui-error MuiFormHelperText-filled Mui-focused"
        >
          mm/dd/yyyy
        </p>
      </div>
      <div
        class="MuiFormControl-root MuiTextField-root"
      >
        <label
          class="MuiFormLabel-root MuiInputLabel-root MuiInputLabel-formControl MuiInputLabel-animated MuiInputLabel-shrink MuiInputLabel-outlined Mui-error Mui-error MuiFormLabel-filled"
          data-shrink="true"
        >
          End
        </label>
        <div
          class="MuiInputBase-root MuiOutlinedInput-root Mui-error Mui-error MuiInputBase-formControl"
        >
          <input
            aria-invalid="true"
            class="MuiInputBase-input MuiOutlinedInput-input"
            placeholder="mm/dd/yyyy"
            type="tel"
            value="01/01/2018"
          />
          <fieldset
            aria-hidden="true"
            class="PrivateNotchedOutline-root-37 MuiOutlinedInput-notchedOutline"
          >
            <legend
              class="PrivateNotchedOutline-legendLabelled-39 PrivateNotchedOutline-legendNotched-40"
            >
              <span>
                End
              </span>
            </legend>
          </fieldset>
        </div>
        <p
          class="MuiFormHelperText-root MuiFormHelperText-contained Mui-error MuiFormHelperText-filled"
        >
          mm/dd/yyyy
        </p>
      </div>
    </div>
  </div>
  <div
    class="MuiPickersPopper-root"
    data-popper-escaped=""
    data-popper-placement="bottom"
    data-popper-reference-hidden=""
    role="tooltip"
    style="position: absolute; top: 0px; left: 0px; margin: 0px; transform: translate(0px, 0px);"
  >
    <div

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The ten failures all come from the issue's cause. Now I'll fix the shared rule.
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui-lab/src/internal/pickers/date-utils.ts",
 "old": "  return Boolean(range && range[0] && range[1] && utils.isBefore(range[0], range[1]));\n};",
 "new": "  // The range has day precision: a range that starts and ends on the same day is valid.\n  return Boolean(\n    range &&\n      range[0] &&\n      range[1] &&\n      (utils.isSameDay(range[0], range[1]) || utils.isBefore(range[0], range[1])),\n  );\n};"
}
~~~

**Result 14**

~~~
Edited packages/material-ui-lab/src/internal/pickers/date-utils.ts (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/**/*.test.{ts,tsx}' 2>&1 | grep -v \"^\\s*at \" | tail -n +8 | head -60\nnpx prettier --check packages/material-ui-lab/src/internal/pickers/date-utils*.ts packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx\nnpx eslint --ext .ts,.tsx packages/material-ui-lab/src/internal/pickers/date-utils.ts packages/material-ui-lab/src/internal/pickers/date-utils.test.ts packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx\ncd packages/material-ui-lab && npx tsc -p tsconfig.json --noEmit | head -20; git status --short",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 34.8s

  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,․․․․․․․!!!!!!!!!
  !!!․,․․․․․․․․,․․․․․․․․․․,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․

  171 passing (9s)
  5 pending
  12 failing

  1) <DateTimePicker />
       opens dialog on textField click for Mobile mode:
     TypeError: performance.mark is not a function

  2) <DateTimePicker />
       opens dialog on calendar button click for Mobile mode:
     TypeError: performance.mark is not a function

  3) <DateTimePicker />
       allows to select full date end-to-end:
     TypeError: performance.mark is not a function

  4) <DateTimePicker />
       prop: open – overrides open state:
     TypeError: performance.mark is not a function

  5) <DateTimePicker />
       prop: onCloseMock – dispatches on close request:
     TypeError: performance.mark is not a function

  6) <DateTimePicker />
       prop: dateAdapter – allows to override date adapter with prop:
     TypeError: performance.mark is not a function

  7) <DateTimePicker />
       prop: mask – should take the mask prop into account:
     TypeError: performance.mark is not a function

  8) <DateTimePicker />
       prop: maxDateTime – minutes is disabled by date part:
     TypeError: performance.mark is not a function

  9) <DateTimePicker />
       prop: minDateTime – hours is disabled by date part:
     TypeError: performance.mark is not a function

  10) <DateTimePicker />
       shows ArrowSwitcher on ClockView disabled and not allows to return back to the date:
     TypeError: performance.mark is not a function

  11) <DateTimePicker />
       allows to switch using ArrowSwitcher on ClockView:
     TypeError: performance.mark is not a function

  12) <DateTimePicker />
       allows to select the same day and move to the next view:
     TypeError: performance.mark is not a function



Checking formatting...
All matched files use Prettier code style!
(node:446) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/eslint-config-airbnb-typescript/package.json' of 'dist/eslint-config-airbnb-typescript.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)

/testbed/packages/material-ui-lab/src/internal/pickers/date-utils.test.ts
  35:1  error  The number of top-level suites is more than 1  mocha/max-top-level-suites

✖ 1 problem (1 error, 0 warnings)

src/ClockPicker/ClockPickerStandalone.test.tsx(12,29): error TS2322: Type 'typeof AdapterClassToUse' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
src/DatePicker/DatePickerToolbar.tsx(47,20): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DatePicker/DatePickerToolbar.tsx(61,28): error TS2339: Property 'getCurrentLocaleCode' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DateRangePicker/DateRangePicker.test.tsx(134,10): error TS2604: JSX element type 'Picker' does not have any construct or call signatures.
src/DateRangePicker/DateRangePickerToolbar.tsx(52,13): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DateRangePicker/DateRangePickerToolbar.tsx(52,58): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateRangePicker/DateRangePickerToolbar.tsx(56,13): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DateRangePicker/DateRangePickerToolbar.tsx(56,56): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateRangePicker/DateRangePickerView.tsx(127,19): error TS2339: Property 'addMonths' does not exist on type 'MuiPickersAdapter<TDate>'.
src/DateRangePicker/date-range-manager.test.ts(79,11): error TS2740: Type 'AdapterClassToUse' is missing the following properties from type 'IUtils<Date>': yearFormat, yearMonthFormat, dateTime12hFormat, dateTime24hFormat, and 12 more.
src/DateRangePicker/date-range-manager.test.ts(144,11): error TS2740: Type 'AdapterClassToUse' is missing the following properties from type 'IUtils<Date | null>': yearFormat, yearMonthFormat, dateTime12hFormat, dateTime24hFormat, and 12 more.
src/DateRangePicker/makeDateRangePicker.tsx(93,47): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateRangePickerDay/DateRangePickerDay.test.tsx(13,29): error TS2322: Type 'typeof AdapterClassToUse' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
src/DateTimePicker/DateTimePicker.test.tsx(151,9): error TS2740: Type 'DayjsUtils' is missing the following properties from type 'MuiPickersAdapter<Dayjs | null>': yearFormat, yearMonthFormat, dateTime12hFormat, dateTime24hFormat, and 12 more.
src/DateTimePicker/DateTimePicker.tsx(84,37): error TS2339: Property 'is12HourCycleInCurrentLocale' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DateTimePicker/DateTimePicker.tsx(108,24): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateTimePicker/DateTimePicker.tsx(109,20): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateTimePicker/DateTimePicker.tsx(110,20): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/DateTimePicker/DateTimePickerToolbar.tsx(79,20): error TS2339: Property 'formatByString' does not exist on type 'MuiPickersAdapter<unknown>'.
src/DayPicker/DayPicker.test.tsx(15,40): error TS2322: Type 'typeof DateFnsUtils' is not assignable to type 'new (...args: any) => MuiPickersAdapter<unknown>'.
 M ../../package.json
 M src/DateRangePicker/DateRangePicker.test.tsx
 M src/internal/pickers/date-utils.test.ts
 M src/internal/pickers/date-utils.ts
 M ../../yarn.lock
?? ../../custom-reporter.js

~~~

**Solver note**

~~~
All range tests pass; the two remaining problems are lint and type errors in my own tests, which I'll fix before checking whether the DateTimePicker failures predate my changes on a clean checkout.


~~~

#### 16. bash

~~~
cd packages/material-ui-lab/src; sed -n 1,45p internal/pickers/date-utils.test.ts; tail -25 internal/pickers/date-utils.test.ts; sed -n 76,150p DateRangePicker/DateRangePicker.test.tsx
~~~

**Result 16**

~~~
exit code 0, 0.2s
import { expect } from 'chai';
import { adapterToUse } from './test-utils';
import { findClosestEnabledDate, validateDateRange } from './date-utils';

describe('validateDateRange', () => {
  const invalidRange = ['invalidRange', 'invalidRange'];
  const morning = adapterToUse.date('2018-08-18T08:00:00.000');
  const evening = adapterToUse.date('2018-08-18T20:00:00.000');
  const nextDay = adapterToUse.date('2018-08-19T00:00:00.000');

  it('accepts a range within a single day regardless of the time', () => {
    expect(validateDateRange(adapterToUse, [morning, morning], {})).to.deep.equal([null, null]);
    expect(validateDateRange(adapterToUse, [morning, evening], {})).to.deep.equal([null, null]);
    expect(validateDateRange(adapterToUse, [evening, morning], {})).to.deep.equal([null, null]);
  });

  it('rejects a range that ends on a day before the start', () => {
    expect(validateDateRange(adapterToUse, [morning, nextDay], {})).to.deep.equal([null, null]);
    expect(validateDateRange(adapterToUse, [nextDay, evening], {})).to.deep.equal(invalidRange);
  });

  it('still applies the date validation to a single day range', () => {
    expect(
      validateDateRange(adapterToUse, [morning, morning], { minDate: nextDay }),
    ).to.deep.equal(['minDate', 'minDate']);
  });

  it('accepts partial ranges', () => {
    expect(validateDateRange(adapterToUse, [null, null], {})).to.deep.equal([null, null]);
    expect(validateDateRange(adapterToUse, [morning, null], {})).to.deep.equal([null, null]);
    expect(validateDateRange(adapterToUse, [null, morning], {})).to.deep.equal([null, null]);
  });
});

describe('findClosestEnabledDate', () => {
  const day18thText = adapterToUse.format(
    adapterToUse.date('2018-08-18T00:00:00.000'),
    'dayOfMonth',
  );
  const only18th = (date: any) => adapterToUse.format(date, 'dayOfMonth') !== day18thText;

  // TODO
  // eslint-disable-next-line mocha/no-skipped-tests
  it.skip('should fallback to today if all dates are disabled', () => {
    const result = findClosestEnabledDate({
      disableFuture: false,
      disablePast: false,
    })!;

    expect(adapterToUse.isSameDay(result, adapterToUse.date('2018-07-18T00:00:00.000'))).to.equal(
      true,
    );
  });

  // TODO
  // eslint-disable-next-line mocha/no-skipped-tests
  it.skip('should fallback to today if minDate is after maxDate', () => {
    const result = findClosestEnabledDate({
      date: adapterToUse.date('2000-01-01T00:00:00.000'),
      minDate: adapterToUse.date('2000-01-01T00:00:00.000'),
      maxDate: adapterToUse.date('1999-01-01T00:00:00.000'),
      utils: adapterToUse,
      shouldDisableDate: () => false,
      disableFuture: false,
      disablePast: false,
    })!;

    expect(adapterToUse.isEqual(result, adapterToUse.date())).to.be.equal(true);
  });
});
    expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(31);
  });

  [DateRangePicker, DesktopDateRangePicker, MobileDateRangePicker].forEach((Picker, index) => {
    const name = ['DateRangePicker', 'DesktopDateRangePicker', 'MobileDateRangePicker'][index];

    [undefined, true].forEach((allowSameDateSelection) => {
      it(`${name} allows a single day range when allowSameDateSelection=${allowSameDateSelection}`, () => {
        const onErrorMock = spy();
        render(
          <Picker
            allowSameDateSelection={allowSameDateSelection}
            renderInput={defaultRangeRenderInput}
            onChange={() => {}}
            onError={onErrorMock}
            value={[
              adapterToUse.date('2018-01-01T00:00:00.000'),
              adapterToUse.date('2018-01-01T00:00:00.000'),
            ]}
          />,
        );

        const textboxes = screen.getAllByRole('textbox');
        expect(textboxes[0]).to.have.attribute('aria-invalid', 'false');
        expect(textboxes[1]).to.have.attribute('aria-invalid', 'false');
        expect(onErrorMock.callCount).to.equal(0);
      });
    });
  });

  it('is invalid if the end is before the start even with `allowSameDateSelection`', () => {
    const onErrorMock = spy();
    render(
      <DesktopDateRangePicker
        allowSameDateSelection
        renderInput={defaultRangeRenderInput}
        onChange={() => {}}
        onError={onErrorMock}
        value={[
          adapterToUse.date('2018-01-02T00:00:00.000'),
          adapterToUse.date('2018-01-01T00:00:00.000'),
        ]}
      />,
    );

    const textboxes = screen.getAllByRole('textbox');
    expect(textboxes[0]).to.have.attribute('aria-invalid', 'true');
    expect(textboxes[1]).to.have.attribute('aria-invalid', 'true');
    expect(onErrorMock.callCount).to.equal(1);
    expect(onErrorMock.args[0][0]).to.deep.equal(['invalidRange', 'invalidRange']);
  });

  [
    { name: 'DesktopDateRangePicker', Picker: DesktopDateRangePicker },
    { name: 'StaticDateRangePicker', Picker: StaticDateRangePicker },
  ].forEach(({ name, Picker }) => {
    it(`${name} highlights a single day range`, () => {
      render(
        <Picker
          open
          renderInput={defaultRangeRenderInput}
          onChange={() => {}}
          value={[
            adapterToUse.date('2018-01-01T00:00:00.000'),
            adapterToUse.date('2018-01-01T00:00:00.000'),
          ]}
        />,
      );

      expect(getAllByMuiTest('DateRangeHighlight')).to.have.length(1);
    });
  });

  it('accepts the range when the same day is selected as start and end', () => {
    const onChangeMock = spy();

~~~

#### 17. bash

~~~
{
 "command": "rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && for p in packages/*/node_modules; do [ -e /tmp/base/$p ] || ln -s /testbed/$p /tmp/base/$p; done\ncd /tmp/base && NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/DateTimePicker/DateTimePicker.test.tsx 2>&1 | grep -E \"passing|failing|performance.mark\" | sort | uniq -c\ncd packages/material-ui-lab && npx tsc -p tsconfig.json --noEmit | grep \"^src\" | sed 's/([0-9,]*)//' | sort > /tmp/base.txt\ncd /testbed/packages/material-ui-lab && npx tsc -p tsconfig.json --noEmit | grep \"^src\" | sed 's/([0-9,]*)//' | sort > /tmp/new.txt; wc -l /tmp/base.txt /tmp/new.txt; diff /tmp/base.txt /tmp/new.txt",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
exit code 1, 33.6s
     12      TypeError: performance.mark is not a function
      1   0 passing (168ms)
      1   12 failing
   54 /tmp/base.txt
   64 /tmp/new.txt
  118 total
3a4
> src/DateRangePicker/DateRangePicker.test.tsx: error TS2604: JSX element type 'Picker' does not have any construct or call signatures.
43a45,53
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date | null>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date | null>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<Date>'.
> src/internal/pickers/date-utils.test.ts: error TS2345: Argument of type 'AdapterClassToUse' is not assignable to parameter of type 'MuiPickersAdapter<null>'.

~~~

**Solver note**

~~~
The 12 DateTimePicker failures and the adapter type mismatches also occur on the clean checkout, so my change isn't the cause. I'll just tidy up the tests next.


~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx",
 "old": "    { name: 'StaticDateRangePicker', Picker: StaticDateRangePicker },\n  ].forEach(({ name, Picker }) => {",
 "new": "    {\n      name: 'StaticDateRangePicker',\n      Picker: (StaticDateRangePicker as unknown) as typeof DesktopDateRangePicker,\n    },\n  ].forEach(({ name, Picker }) => {"
}
~~~

**Result 18**

~~~
Edited packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "packages/material-ui-lab/src/internal/pickers/date-utils.test.ts",
 "old": "describe('validateDateRange', () => {",
 "new": "// eslint-disable-next-line mocha/max-top-level-suites\ndescribe('validateDateRange', () => {"
}
~~~

**Result 19**

~~~
Edited packages/material-ui-lab/src/internal/pickers/date-utils.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "F=\"packages/material-ui-lab/src/internal/pickers/date-utils.ts packages/material-ui-lab/src/internal/pickers/date-utils.test.ts packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx\"\nnpx eslint --report-unused-disable-directives $F 2>&1 | grep -v Deprec; npx prettier --check $F\nNODE_ENV=test npx mocha --exit packages/material-ui-lab/src/DateRangePicker/*.test.* packages/material-ui-lab/src/internal/pickers/date-utils.test.ts 2>&1 | grep -E \"passing|failing|pending\"\ncd packages/material-ui-lab && npx tsc -p tsconfig.json --noEmit | grep \"DateRangePicker.test\\|date-utils.ts\"; rm -rf /tmp/base /tmp/base.txt /tmp/new.txt; git diff src/internal/pickers/date-utils.ts",
 "timeout_s": 300
}
~~~

**Result 20**

~~~
exit code 0, 31.1s
(Use `node --trace-deprecation ...` to show where the warning was created)

/testbed/packages/material-ui-lab/src/internal/pickers/date-utils.test.ts
   5:1  error  Unused eslint-disable directive (no problems were reported from 'mocha/max-top-level-suites')
  36:1  error  The number of top-level suites is more than 1                                                  mocha/max-top-level-suites

✖ 2 problems (2 errors, 0 warnings)

Checking formatting...
All matched files use Prettier code style!
  52 passing (4s)
  3 pending
src/internal/pickers/date-utils.ts(92,26): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/internal/pickers/date-utils.ts(99,26): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/internal/pickers/date-utils.ts(105,24): error TS2551: Property 'formats' does not exist on type 'MuiPickersAdapter<unknown>'. Did you mean 'format'?
src/internal/pickers/date-utils.ts(145,46): error TS2339: Property 'isWithinRange' does not exist on type 'MuiPickersAdapter<TDate>'.
diff --git a/packages/material-ui-lab/src/internal/pickers/date-utils.ts b/packages/material-ui-lab/src/internal/pickers/date-utils.ts
index c3d17b570..f0b9b1594 100644
--- a/packages/material-ui-lab/src/internal/pickers/date-utils.ts
+++ b/packages/material-ui-lab/src/internal/pickers/date-utils.ts
@@ -128,7 +128,13 @@ export const isRangeValid = <TDate>(
   utils: MuiPickersAdapter<TDate>,
   range: DateRange<TDate> | null,
 ): range is NonEmptyDateRange<TDate> => {
-  return Boolean(range && range[0] && range[1] && utils.isBefore(range[0], range[1]));
+  // The range has day precision: a range that starts and ends on the same day is valid.
+  return Boolean(
+    range &&
+      range[0] &&
+      range[1] &&
+      (utils.isSameDay(range[0], range[1]) || utils.isBefore(range[0], range[1])),
+  );
 };

 export const isWithinRange = <TDate>(

~~~

#### 21. edit

~~~
{
 "path": "packages/material-ui-lab/src/internal/pickers/date-utils.test.ts",
 "old": "// eslint-disable-next-line mocha/max-top-level-suites\ndescribe('validateDateRange', () => {",
 "new": "describe('validateDateRange', () => {"
}
~~~

**Result 21**

~~~
Edited packages/material-ui-lab/src/internal/pickers/date-utils.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui-lab/src/internal/pickers/date-utils.test.ts",
 "old": "describe('findClosestEnabledDate', () => {",
 "new": "// eslint-disable-next-line mocha/max-top-level-suites\ndescribe('findClosestEnabledDate', () => {"
}
~~~

**Result 22**

~~~
Edited packages/material-ui-lab/src/internal/pickers/date-utils.test.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "npx eslint --report-unused-disable-directives packages/material-ui-lab/src/internal/pickers/date-utils.test.ts 2>&1 | grep -v -i deprec; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/internal/pickers/date-utils.test.ts 2>&1 | grep -E \"passing|failing\"",
 "timeout_s": 200
}
~~~

**Result 23**

~~~
exit code 0, 7.1s
  14 passing (25ms)

~~~

**Assistant**

~~~
`DateRangePicker` now accepts a range that starts and ends on the same day, in the desktop, mobile, static and responsive versions.

**Cause:** as the issue suspected, validation required the start to be strictly before the end. That check is `isRangeValid` in `packages/material-ui-lab/src/internal/pickers/date-utils.ts`. The calendar highlight, hover preview and "range finished" logic use it too.

**Fix:** a range is now valid if both dates fall on the same day, or the start is before the end. With that one change:
- Same-day ranges no longer show the inputs in an error state or call `onError` with `invalidRange`.
- The single day is highlighted in the calendar.
- Clicking the same day for start and end completes the selection, so `onAccept` fires and the desktop picker closes.
- The time of day is ignored, so 20:00 to 08:00 on the same date is valid. An end on an earlier day is still `invalidRange`.

**No prop needed:** this works whether or not `allowSameDateSelection` is set. That prop is documented as controlling whether `onChange` fires when you click an already selected date, not whether a range is valid. No public types changed.

**Tests:** I added cases to `DateRangePicker.test.tsx` and `date-utils.test.ts` covering the points above, plus partial ranges and `minDate`. They pass, along with the existing range picker tests.

In the full lab package run, 12 `DateTimePicker` tests fail with `performance.mark is not a function`. The same 12 fail on a clean checkout, so they aren't caused by this change. The package's type-check also reports errors on a clean checkout, and the source change adds none. My new `date-utils` tests do trigger the same adapter type mismatch that other test files already have.
~~~

Session completed.
