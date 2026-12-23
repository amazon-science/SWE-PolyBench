# mui__material-ui-34610

Local evaluation result: resolved.

Submitted patch SHA-256: `b00fd6e55df2a07fea320ec53a09f14528890ba86c7503d91601e305b6b05c52`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "aria-labelledby" packages/*/src --include=*.js --include=*.ts --include=*.tsx | grep -i slider; find packages -path '*lider*' -not -path '*/node_modules/*' -not -path '*/build/*' -type f | head -60; cat packages/mui-material/src/Slider/Slider.js
~~~

#### 2. bash

~~~
cd /testbed; ls packages/mui-base/src/SliderUnstyled packages/mui-base/src/useSlider; cat packages/mui-base/src/SliderUnstyled/SliderUnstyled.tsx; grep -n "aria" -r packages/mui-base/src/SliderUnstyled packages/mui-base/src/useSlider packages/mui-joy/src/Slider packages/mui-material/src/Slider; grep -n '"test\|"typescript' package.json
~~~

**Result 1**

~~~
exit code 0, 1.3s
1e09429e18 [core] Fix markdown loader on Windows (#34623)
f235e8ee86 [docs] Fix codesandbox export with dayjs (#34619)
ac157e3a23 [TrapFocus] Restore the previously exported type from @mui/material (#34601)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js
packages/mui-base/src/SliderUnstyled/useSlider.ts
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts
packages/mui-base/src/SliderUnstyled/useSlider.types.ts
packages/mui-material/src/Slider/Slider.js
packages/mui-base/src/SliderUnstyled/index.d.ts
packages/mui-base/src/SliderUnstyled/sliderUnstyledClasses.ts
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js
packages/mui-base/src/SliderUnstyled/SliderUnstyled.spec.tsx
packages/mui-base/src/SliderUnstyled/SliderUnstyled.d.ts
packages/mui-base/src/SliderUnstyled/index.js
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js
packages/mui-base/src/SliderUnstyled/useSlider.ts
packages/mui-base/src/SliderUnstyled/SliderValueLabelUnstyled.js
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts
packages/mui-base/src/SliderUnstyled/SliderValueLabelUnstyled.d.ts
packages/mui-base/src/SliderUnstyled/useSlider.types.ts
packages/mui-base/test/typescript/moduleAugmentation/sliderComponentsProps.spec.tsx
packages/mui-base/test/typescript/moduleAugmentation/sliderComponentsProps.tsconfig.json
packages/mui-joy/src/Slider/SliderProps.ts
packages/mui-joy/src/Slider/index.ts
packages/mui-joy/src/Slider/Slider.spec.tsx
packages/mui-joy/src/Slider/sliderClasses.ts
packages/mui-joy/src/Slider/Slider.test.js
packages/mui-joy/src/Slider/Slider.tsx
packages/mui-material/src/Slider/index.d.ts
packages/mui-material/src/Slider/index.js
packages/mui-material/src/Slider/Slider.spec.tsx
packages/mui-material/src/Slider/Slider.d.ts
packages/mui-material/src/Slider/Slider.js
packages/mui-material/src/Slider/Slider.test.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { chainPropTypes } from '@mui/utils';
import { generateUtilityClasses } from '@mui/base';
import SliderUnstyled, {
  SliderValueLabelUnstyled,
  sliderUnstyledClasses,
  getSliderUtilityClass,
} from '@mui/base/SliderUnstyled';
import { alpha, lighten, darken } from '@mui/system';
import useThemeProps from '../styles/useThemeProps';
import styled, { slotShouldForwardProp } from '../styles/styled';
import useTheme from '../styles/useTheme';
import shouldSpreadAdditionalProps from '../utils/shouldSpreadAdditionalProps';
import capitalize from '../utils/capitalize';

export const sliderClasses = {
  ...sliderUnstyledClasses,
  ...generateUtilityClasses('MuiSlider', [
    'colorPrimary',
    'colorSecondary',
    'thumbColorPrimary',
    'thumbColorSecondary',
    'sizeSmall',
    'thumbSizeSmall',
  ]),
};

const SliderRoot = styled('span', {
  name: 'MuiSlider',
  slot: 'Root',
  overridesResolver: (props, styles) => {
    const { ownerState } = props;

    return [
      styles.root,
      styles[`color${capitalize(ownerState.color)}`],
      ownerState.size !== 'medium' && styles[`size${capitalize(ownerState.size)}`],
      ownerState.marked && styles.marked,
      ownerState.orientation === 'vertical' && styles.vertical,
      ownerState.track === 'inverted' && styles.trackInverted,
      ownerState.track === false && styles.trackFalse,
    ];
  },
})(({ theme, ownerState }) => ({
  borderRadius: 12,
  boxSizing: 'content-box',
  display: 'inline-block',
  position: 'relative',
  cursor: 'pointer',
  touchAction: 'none',
  color: (theme.vars || theme).palette[ownerState.color].main,
  WebkitTapHighlightColor: 'transparent',
  ...(ownerState.orientation === 'horizontal' && {
    height: 4,
    width: '100%',
    padding: '13px 0',
    // The primary input mechanism of the device includes a pointing device of limited accuracy.
    '@media (pointer: coarse)': {
      // Reach 42px touch target, about ~8mm on screen.
      padding: '20px 0',
    },
    ...(ownerState.size === 'small' && {
      height: 2,
    }),
    ...(ownerState.marked && {
      marginBottom: 20,
    }),
  }),
  ...(ownerState.orientation === 'vertical' && {
    height: '100%',
    width: 4,
    padding: '0 13px',
    // The primary input mechanism of the device includes a pointing device of limited accuracy.
    '@media (pointer: coarse)': {
      // Reach 42px touch target, about ~8mm on screen.
      padding: '0 20px',
    },
    ...(ownerState.size === 'small' && {
      width: 2,
    }),
    ...(ownerState.marked && {
      marginRight: 44,
    }),
  }),
  '@media print': {
    colorAdjust: 'exact',
  },
  [`&.${sliderClasses.disabled}`]: {
    pointerEvents: 'none',
    cursor: 'default',
    color: (theme.vars || theme).palette.grey[400],
  },
  [`&.${sliderClasses.dragging}`]: {
    [`& .${sliderClasses.thumb}, & .${sliderClasses.track}`]: {
      transition: 'none',
    },
  },
}));

SliderRoot.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * @ignore
   */
  children: PropTypes.node,
};

export { SliderRoot };

const SliderRail = styled('span', {
  name: 'MuiSlider',
  slot: 'Rail',
  overridesResolver: (props, styles) => styles.rail,
})(({ ownerState }) => ({
  display: 'block',
  position: 'absolute',
  borderRadius: 'inherit',
  backgroundColor: 'currentColor',
  opacity: 0.38,
  ...(ownerState.orientation === 'horizontal' && {
    width: '100%',
    height: 'inherit',
    top: '50%',
    transform: 'translateY(-50%)',
  }),
  ...(ownerState.orientation === 'vertical' && {
    height: '100%',
    width: 'inherit',
    left: '50%',
    transform: 'translateX(-50%)',
  }),
  ...(ownerState.track === 'inverted' && {
    opacity: 1,
  }),
}));

Sli
...[10505 characters omitted]...
<SliderUnstyled
      {...other}
      isRtl={isRtl}
      components={{
        Root: SliderRoot,
        Rail: SliderRail,
        Track: SliderTrack,
        Thumb: SliderThumb,
        ValueLabel: SliderValueLabel,
        Mark: SliderMark,
        MarkLabel: SliderMarkLabel,
        ...components,
      }}
      componentsProps={{
        ...componentsProps,
        root: {
          ...componentsProps.root,
          ...(shouldSpreadAdditionalProps(components.Root) && {
            as: component,
            ownerState: { ...componentsProps.root?.ownerState, color, size },
          }),
        },
        thumb: {
          ...componentsProps.thumb,
          ...(shouldSpreadAdditionalProps(components.Thumb) && {
            ownerState: { ...componentsProps.thumb?.ownerState, color, size },
          }),
        },
        track: {
          ...componentsProps.track,
          ...(shouldSpreadAdditionalProps(components.Track) && {
            ownerState: { ...componentsProps.track?.ownerState, color, size },
          }),
        },
        valueLabel: {
          ...componentsProps.valueLabel,
          ...(shouldSpreadAdditionalProps(components.ValueLabel) && {
            ownerState: { ...componentsProps.valueLabel?.ownerState, color, size },
          }),
        },
      }}
      classes={classes}
      ref={ref}
    />
  );
});

Slider.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The label of the slider.
   */
  'aria-label': chainPropTypes(PropTypes.string, (props) => {
    const range = Array.isArray(props.value || props.defaultValue);

    if (range && props['aria-label'] != null) {
      return new Error(
        'MUI: You need to use the `getAriaLabel` prop instead of `aria-label` when using a range slider.',
      );
    }

    return null;
  }),
  /**
   * The id of the element containing a label for the slider.
   */
  'aria-labelledby': PropTypes.string,
  /**
   * A string value that provides a user-friendly name for the current value of the slider.
   */
  'aria-valuetext': chainPropTypes(PropTypes.string, (props) => {
    const range = Array.isArray(props.value || props.defaultValue);

    if (range && props['aria-valuetext'] != null) {
      return new Error(
        'MUI: You need to use the `getAriaValueText` prop instead of `aria-valuetext` when using a range slider.',
      );
    }

    return null;
  }),
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * The color of the component.
   * It supports both default and custom theme colors, which can be added as shown in the
   * [palette customization guide](https://mui.com/material-ui/customization/palette/#adding-new-colors).
   * @default 'primary'
   */
  color: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['primary', 'secondary']),
    PropTypes.string,
  ]),
  /**
   * The components used for each slot inside the Slider.
   * Either a string to use a HTML element or a component.
   * @default {}
   */
  components: PropTypes.shape({
    Input: PropTypes.elementType,
    Mark: PropTypes.elementType,
    MarkLabel: PropTypes.elementType,
    Rail: PropTypes.elementType,
    Root: PropTypes.elementType,
    Thumb: PropTypes.elementType,
    Track: PropTypes.elementType,
    ValueLabel: PropTypes.elementType,
  }),
  /**
   * The props used for each slot inside the Slider.
   * @default {}
   */
  componentsProps: PropTypes.shape({
    input: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    mark: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    markLabel: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    rail: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    root: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    thumb: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    track: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
    valueLabel: PropTypes.oneOfType([
      PropTypes.func,
      PropTypes.shape({
        children: PropTypes.element,
        className: PropTypes.string,
        components: PropTypes.shape({
          Root: PropTypes.elementType,
        }),
        open: PropTypes.bool,
        style: PropTypes.object,
        value: PropTypes.number,
        valueLabelDisplay: PropTypes.oneOf(['auto', 'off', 'on']),
      }),
    ]),
  }),
  /**
   * The default value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.arrayOf(PropTypes.number), PropTypes.number]),
  /**
   * If `true`, the component is disabled.
   * @default false
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the active thumb doesn't swap when moving pointer over a thumb while dragging another thumb.
   * @default false
   */
  disableSwap: PropTypes.bool,
  /**
   * Accepts a function which returns a string value that provides a user-friendly name for the thumb labels of the slider.
   * This is important for screen reader users.
   * @param {number} index The thumb label's index to format.
   * @returns {string}
   */
  getAriaLabel: PropTypes.func,
  /**
   * Accepts a function which returns a string value that provides a user-friendly name for the current value of the slider.
   * This is important for screen reader users.
   * @param {number} value The thumb label's value to format.
   * @param {number} index The thumb label's index to format.
   * @returns {string}
   */
  getAriaValueText: PropTypes.func,
  /**
   * Indicates whether the theme context has rtl direction. It is set automatically.
   * @default false
   */
  isRtl: PropTypes.bool,
  /**
   * Marks indicate predetermined values to which the user can move the slider.
   * If `true` the marks are spaced according the value of the `step` prop.
   * If an array, it should contain objects with `value` and an optional `label` keys.
   * @default false
   */
  marks: PropTypes.oneOfType([
    PropTypes.arrayOf(
      PropTypes.shape({
        label: PropTypes.node,
        value: PropTypes.number.isRequired,
      }),
    ),
    PropTypes.bool,
  ]),
  /**
   * The maximum allowed value of the slider.
   * Should not be equal to min.
   * @default 100
   */
  max: PropTypes.number,
  /**
   * The minimum allowed value of the slider.
   * Should not be equal to max.
   * @default 0
   */
  min: PropTypes.number,
  /**
   * Name attribute of the hidden `input` element.
   */
  name: PropTypes.string,
  /**
   * Callback function that is fired when the slider's value changed.
   *
   * @param {Event} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (any).
   * **Warning**: This is a generic event not a change event.
   * @param {number | number[]} value The new value.
   * @param {number} activeThumb Index of the currently moved thumb.
   */
  onChange: PropTypes.func,
  /**
   * Callback function that is fired when the `mouseup` is triggered.
   *
   * @param {React.SyntheticEvent | Event} event The event source of the callback. **Warning**: This is a generic event not a change event.
   * @param {number | number[]} value The new value.
   */
  onChangeCommitted: PropTypes.func,
  /**
   * The component orientation.
   * @default 'horizontal'
   */
  orientation: PropTypes.oneOf(['horizontal', 'vertical']),
  /**
   * A transformation function, to change the scale of the slider.
   * @default (x) => x
   */
  scale: PropTypes.func,
  /**
   * The size of the slider.
   * @default 'medium'
   */
  size: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['small', 'medium']),
    PropTypes.string,
  ]),
  /**
   * The granularity with which the slider can step through values. (A "discrete" slider.)
   * The `min` prop serves as the origin for the valid values.
   * We recommend (max - min) to be evenly divisible by the step.
   *
   * When step is `null`, the thumb can only be slid onto marks provided with the `marks` prop.
   * @default 1
   */
  step: PropTypes.number,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.oneOfType([
    PropTypes.arrayOf(PropTypes.oneOfType([PropTypes.func, PropTypes.object, PropTypes.bool])),
    PropTypes.func,
    PropTypes.object,
  ]),
  /**
   * Tab index attribute of the hidden `input` element.
   */
  tabIndex: PropTypes.number,
  /**
   * The track presentation:
   *
   * - `normal` the track will render a bar representing the slider value.
   * - `inverted` the track will render a bar representing the remaining slider value.
   * - `false` the track will render without a bar.
   * @default 'normal'
   */
  track: PropTypes.oneOf(['inverted', 'normal', false]),
  /**
   * The value of the slider.
   * For ranged sliders, provide an array with two values.
   */
  value: PropTypes.oneOfType([PropTypes.arrayOf(PropTypes.number), PropTypes.number]),
  /**
   * Controls when the value label is displayed:
   *
   * - `auto` the value label will display when the thumb is hovered or focused.
   * - `on` will display persistently.
   * - `off` will never display.
   * @default 'off'
   */
  valueLabelDisplay: PropTypes.oneOf(['auto', 'off', 'on']),
  /**
   * The format function the value label's value.
   *
   * When a function is provided, it should have the following signature:
   *
   * - {number} value The value label's value to format
   * - {number} index The value label's index to format
   * @default (x) => x
   */
  valueLabelFormat: PropTypes.oneOfType([PropTypes.func, PropTypes.string]),
};

export default Slider;

~~~

**Result 2**

~~~
exit code 0, 0.2s
/usr/bin/ls: cannot access 'packages/mui-base/src/useSlider': No such file or directory
packages/mui-base/src/SliderUnstyled:
SliderUnstyled.d.ts
SliderUnstyled.js
SliderUnstyled.spec.tsx
SliderUnstyled.test.js
SliderUnstyled.types.ts
SliderValueLabelUnstyled.d.ts
SliderValueLabelUnstyled.js
index.d.ts
index.js
sliderUnstyledClasses.ts
useSlider.ts
useSlider.types.ts
/usr/bin/cat: packages/mui-base/src/SliderUnstyled/SliderUnstyled.tsx: No such file or directory
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:111:      expect(slider).to.have.attribute('aria-orientation', 'vertical');
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:135:      expect(screen.getByRole('slider')).to.have.attribute('aria-valuenow', '30');
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:200:      expect(thumb).to.have.attribute('aria-valuenow', '21');
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:212:      expect(thumb).to.have.attribute('aria-valuenow', '21');
packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:246:      expect(thumb).to.have.attribute('aria-valuenow', '21');
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:47:    'aria-label': ariaLabel,
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:48:    'aria-valuetext': ariaValuetext,
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:77:  // consider extracting to hook an reusing the lint rule for the variants
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:227:                  aria-hidden
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:283:                  aria-label={getAriaLabel ? getAriaLabel(index) : ariaLabel}
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:284:                  aria-valuenow={scale(value)}
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:285:                  aria-valuetext={
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:286:                    getAriaValueText ? getAriaValueText(scale(value), index) : ariaValuetext
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:308:  'aria-label': chainPropTypes(PropTypes.string, (props) => {
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:311:    if (range && props['aria-label'] != null) {
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:313:        'MUI: You need to use the `getAriaLabel` prop instead of `aria-label` when using a range slider.',
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:322:  'aria-labelledby': PropTypes.string,
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:326:  'aria-valuetext': chainPropTypes(PropTypes.string, (props) => {
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:329:    if (range && props['aria-valuetext'] != null) {
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js:331:        'MUI: You need to use the `getAriaValueText` prop instead of `aria-valuetext` when using a range slider.',
packages/mui-base/src/SliderUnstyled/useSlider.ts:183:    'aria-labelledby': ariaLabelledby,
packages/mui-base/src/SliderUnstyled/useSlider.ts:655:      'aria-labelledby': ariaLabelledby,
packages/mui-base/src/SliderUnstyled/useSlider.ts:656:      'aria-orientation': orientation,
packages/mui-base/src/SliderUnstyled/useSlider.ts:657:      'aria-valuemax': scale(max),
packages/mui-base/src/SliderUnstyled/useSlider.ts:658:      'aria-valuemin': scale(min),
packages/mui-base/src/SliderUnstyled/SliderValueLabelUnstyled.js:34:      <span className={clsx(classes.offset, className)} aria-hidden>
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:41:  'aria-label'?: string;
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:45:  'aria-labelledby'?: string;
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:49:  'aria-valuetext'?: string;
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:306:  'aria-hidden': boolean;
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:327:  'aria-label': React.AriaAttributes['aria-label'];
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:328:  'aria-valuenow': React.AriaAttributes['aria-valuenow'];
packages/mui-base/src/SliderUnstyled/SliderUnstyled.types.ts:329:  'aria-valuetext': React.AriaAttributes['aria-valuetext'];
packages/mui-base/src/SliderUnstyled/useSlider.types.ts:4:  'aria-labelledby'?: string;
packages/mui-base/src/SliderUnstyled/useSlider.types.ts:45:  'aria-labelledby'?: string;
packages/mui-base/src/SliderUnstyled/useSlider.types.ts:46:  'aria-orientation'?: React.AriaAttributes['aria-orientation'];
packages/mui-base/src/SliderUnstyled/useSlider.types.ts:47:  'aria-valuemax'?: React.AriaAttributes['aria-valuemax'];
packages/mui-base/src/SliderUnstyled/useSlider.types.ts:48:  'aria-valuemin'?: React.AriaAttributes['aria-valuemin'];
/usr/bin/grep: packages/mui-base/src/useSlider: No such file or directory
packages/mui-joy/src/Slider/Slider.test.js:16:    testVariantProps: { color: 'success' },
packages/mui-joy/src/Slider/Slider.tsx:51:const sliderColorVariables =
packages/mui-joy/src/Slider/Slider.tsx:69:  const getColorVariables = sliderColorVariables({ theme, ownerState });
packages/mui-joy/src/Slider/Slider.tsx:98:      ...getColorVariables(),
packages/mui-joy/src/Slider/Slider.tsx:100:        ...getColorVariables({ state: 'Hover' }),
packages/mui-joy/src/Slider/Slider.tsx:105:        ...getColorVariables({ state: 'Disabled' }),
packages/mui-joy/src/Slider/Slider.tsx:370:    'aria-label': ariaLabel,
packages/mui-joy/src/Slider/Slider.tsx:371:    'aria-valuetext': ariaValuetext,
packages/mui-joy/src/Slider/Slider.tsx:550:                  aria-hidden
packages/mui-joy/src/Slider/Slider.tsx:585:              aria-label={getAriaLabel ? getAriaLabel(index) : ariaLabel}
packages/mui-joy/src/Slider/Slider.tsx:586:              aria-valuenow={scale(value)}
packages/mui-joy/src/Slider/Slider.tsx:587:              aria-valuetext={
packages/mui-joy/src/Slider/Slider.tsx:588:                getAriaValueText ? getAriaValueText(scale(value), index) : ariaValuetext
packages/mui-joy/src/Slider/Slider.tsx:621:  'aria-label': PropTypes.string,
packages/mui-joy/src/Slider/Slider.tsx:625:  'aria-valuetext': PropTypes.string,
packages/mui-material/src/Slider/Slider.js:555:  'aria-label': chainPropTypes(PropTypes.string, (props) => {
packages/mui-material/src/Slider/Slider.js:558:    if (range && props['aria-label'] != null) {
packages/mui-material/src/Slider/Slider.js:560:        'MUI: You need to use the `getAriaLabel` prop instead of `aria-label` when using a range slider.',
packages/mui-material/src/Slider/Slider.js:569:  'aria-labelledby': PropTypes.string,
packages/mui-material/src/Slider/Slider.js:573:  'aria-valuetext': chainPropTypes(PropTypes.string, (props) => {
packages/mui-material/src/Slider/Slider.js:576:    if (range && props['aria-valuetext'] != null) {
packages/mui-material/src/Slider/Slider.js:578:        'MUI: You need to use the `getAriaValueText` prop instead of `aria-valuetext` when using a range slider.',
packages/mui-material/src/Slider/Slider.test.js:39:    testVariantProps: { color: 'primary', orientation: 'vertical', size: 'small' },
packages/mui-material/src/Slider/Slider.test.js:174:      expect(getByRole('slider')).to.have.attribute('aria-orientation', 'vertical');
packages/mui-material/src/Slider/Slider.test.js:214:      expect(slider1.getAttribute('aria-valuenow')).to.equal('21');
packages/mui-material/src/Slider/Slider.test.js:215:      expect(slider2.getAttribute('aria-valuenow')).to.equal('30');
packages/mui-material/src/Slider/Slider.test.js:222:      expect(slider1.getAttribute('aria-valuenow')).to.equal('21');
packages/mui-material/src/Slider/Slider.test.js:223:      expect(slider2.getAttribute('aria-valuenow')).to.equal('31');
packages/mui-material/src/Slider/Slider.test.js:230:      expect(slider1.getAttribute('aria-valuenow')).to.equal('31');
packages/mui-material/src/Slider/Slider.test.js:231:      expect(slider2.getAttribute('aria-valuenow')).to.equal('31');
packages/mui-material/src/Slider/Slider.test.js:239:      expect(slider1.getAttribute('aria-valuenow')).to.equal('31');
packages/mui-material/src/Slider/Slider.test.js:240:      expect(slider2.getAttribute('aria-valuenow')).to.equal('32');
packages/mui-material/src/Slider/Slider.test.js:359:      expect(slider).to.have.attribute('aria-valuenow', '20');
packages/mui-material/src/Slider/Slider.test.js:366:      expect(slider).to.have.attribute('aria-valuenow', '30');
packages/mui-material/src/Slider/Slider.test.js:373:      expect(slider).to.have.attribute('aria-valuenow', '20');
packages/mui-material/src/Slider/Slider.test.js:386:      expect(slider).to.have.attribute('aria-valuenow', '51.1');
packages/mui-material/src/Slider/Slider.test.js:389:      expect(slider).to.have.attribute('aria-valuenow', '5e-8');
packages/mui-material/src/Slider/Slider.test.js:392:      expect(slider).to.have.attribute('aria-valuenow', '1e-7');
packages/mui-material/src/Slider/Slider.test.js:416:      expect(slider).to.have.attribute('aria-valuenow', '0.2');
packages/mui-material/src/Slider/Slider.test.js:427:      expect(slider).to.have.attribute('aria-valuenow', '0.8');
packages/mui-material/src/Slider/Slider.test.js:433:      expect(slider).to.have.attribute('aria-valuenow', '0.4');
packages/mui-material/src/Slider/Slider.test.js:457:      expect(slider).to.have.attribute('aria-valuenow', '2e-8');
packages/mui-material/src/Slider/Slider.test.js:468:      expect(slider).to.have.attribute('aria-valuenow', '8e-8');
packages/mui-material/src/Slider/Slider.test.js:492:      expect(slider).to.have.attribute('aria-valuenow', '-2e-8');
packages/mui-material/src/Slider/Slider.test.js:503:      expect(slider).to.have.attribute('aria-valuenow', '-8e-8');
packages/mui-material/src/Slider/Slider.test.js:536:      expect(thumb).to.have.attribute('aria-valuenow', '21');
packages/mui-material/src/Slider/Slider.test.js:548:      expect(thumb).to.have.attribute('aria-valuenow', '21');
packages/mui-material/src/Slider/Slider.test.js:606:  describe('aria-valuenow', () => {
packages/mui-material/src/Slider/Slider.test.js:607:    it('should update the aria-valuenow', () => {
packages/mui-material/src/Slider/Slider.test.js:615:      expect(slider).to.have.attribute('aria-valuenow', '51');
packages/mui-material/src/Slider/Slider.test.js:618:      expect(slider).to.have.attribute('aria-valuenow', '52');
packages/mui-material/src/Slider/Slider.test.js:623:    it('should set the min and aria-valuemin on the input', () => {
packages/mui-material/src/Slider/Slider.test.js:628:      expect(slider).to.have.attribute('aria-valuemin', String(min));
packages/mui-material/src/Slider/Slider.test.js:640:      expect(slider).to.have.attribute('aria-valuenow', String(min));
packages/mui-material/src/Slider/Slider.test.js:652:      expect(slider).to.have.attribute('aria-valuenow', String(min));
packages/mui-material/src/Slider/Slider.test.js:656:    it('should set the max and aria-valuemax on the input', () => {
packages/mui-material/src/Slider/Slider.test.js:661:      expect(slider).to.have.attribute('aria-valuemax', String(max));
packages/mui-material/src/Slider/Slider.test.js:674:      expect(slider).to.have.attribute('aria-valuenow', String(max));
packages/mui-material/src/Slider/Slider.test.js:694:      expect(thumb).to.have.attribute('aria-valuenow', '90');
packages/mui-material/src/Slider/Slider.test.js:705:      expect(thumb).to.have.attribute('aria-valuenow', '106');
packages/mui-material/src/Slider/Slider.test.js:711:      expect(thumb).to.have.attribute('aria-valuenow', '108');
packages/mui-material/src/Slider/Slider.test.js:717:      expect(thumb).to.have.attribute('aria-valuenow', '56');
packages/mui-material/src/Slider/Slider.test.js:723:      expect(thumb).to.have.attribute('aria-valuenow', '6');
packages/mui-material/src/Slider/Slider.test.js:910:    it('should warn if aria-valuetext is provided', () => {
packages/mui-material/src/Slider/Slider.test.js:914:          { classes: {}, value: [20, 50], 'aria-valuetext': 'hot' },
packages/mui-material/src/Slider/Slider.test.js:921:    it('should warn if aria-label is provided', () => {
packages/mui-material/src/Slider/Slider.test.js:925:          { classes: {}, value: [20, 50], 'aria-label': 'hot' },
packages/mui-material/src/Slider/Slider.test.js:960:    expect(sliders[0]).to.have.attribute('aria-valuetext', '20°C');
packages/mui-material/src/Slider/Slider.test.js:961:    expect(sliders[1]).to.have.attribute('aria-valuetext', '50°C');
packages/mui-material/src/Slider/Slider.test.js:969:    expect(sliders[0]).to.have.attribute('aria-label', 'Label 0');
packages/mui-material/src/Slider/Slider.test.js:970:    expect(sliders[1]).to.have.attribute('aria-label', 'Label 1');
46:    "test": "yarn lint && yarn typescript && yarn test:coverage",
47:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
48:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
49:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
50:    "test:e2e": "cross-env NODE_ENV=production yarn test:e2e:build && concurrently --success first --kill-others \"yarn test:e2e:run\" \"yarn test:e2e:server\"",
51:    "test:e2e:build": "webpack --config test/e2e/webpack.config.js",
52:    "test:e2e:dev": "concurrently \"yarn test:e2e:build --watch\" \"yarn test:e2e:server\"",
53:    "test:e2e:run": "mocha --config test/e2e/.mocharc.js 'test/e2e/**/*.test.{js,ts,tsx}'",
54:    "test:e2e:server": "serve test/e2e",
55:    "test:e2e-website": "playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
56:    "test:e2e-website:dev": "cross-env PLAYWRIGHT_TEST_BASE_URL=http://localhost:3000 playwright test test/e2e-website --config test/e2e-website/playwright.config.ts",
57:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
58:    "test:karma:profile": "cross-env NODE_ENV=test karma start test/karma.conf.profile.js",
59:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
60:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
61:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
62:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
63:    "test:regressions:server": "serve test/regressions",
64:    "test:umd": "node packages/mui-material/test/umd/run.js",
65:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
66:    "test:argos": "node ./scripts/pushArgos.js",
67:    "typescript": "lerna run --no-bail --parallel typescript",
68:    "typescript:ci": "lerna run --concurrency 7 --no-bail --no-sort typescript",
193:    "typescript": "^4.8.4",
238:    "test"

~~~

#### 3. bash

~~~
cd /testbed; sed -n 25,306p packages/mui-base/src/SliderUnstyled/SliderUnstyled.js; cat packages/mui-base/src/utils/useSlotProps.ts packages/mui-base/src/utils/appendOwnerState.ts
~~~

**Result 3**

~~~
exit code 0, 0.1s
      track === false && 'trackFalse',
    ],
    rail: ['rail'],
    track: ['track'],
    mark: ['mark'],
    markActive: ['markActive'],
    markLabel: ['markLabel'],
    markLabelActive: ['markLabelActive'],
    valueLabel: ['valueLabel'],
    thumb: ['thumb', disabled && 'disabled'],
    active: ['active'],
    disabled: ['disabled'],
    focusVisible: ['focusVisible'],
  };

  return composeClasses(slots, getSliderUtilityClass, classes);
};

const Forward = ({ children }) => children;

const SliderUnstyled = React.forwardRef(function SliderUnstyled(props, ref) {
  const {
    'aria-label': ariaLabel,
    'aria-valuetext': ariaValuetext,
    className,
    component,
    classes: classesProp,
    disableSwap = false,
    disabled = false,
    getAriaLabel,
    getAriaValueText,
    marks: marksProp = false,
    max = 100,
    min = 0,
    name,
    onChange,
    onChangeCommitted,
    orientation = 'horizontal',
    scale = Identity,
    step = 1,
    tabIndex,
    track = 'normal',
    value: valueProp,
    valueLabelDisplay = 'off',
    valueLabelFormat = Identity,
    isRtl = false,
    components = {},
    componentsProps = {},
    ...other
  } = props;

  // all props with defaults
  // consider extracting to hook an reusing the lint rule for the variants
  const ownerState = {
    ...props,
    marks: marksProp,
    classes: classesProp,
    disabled,
    isRtl,
    max,
    min,
    orientation,
    scale,
    step,
    track,
    valueLabelDisplay,
    valueLabelFormat,
  };

  const {
    axisProps,
    getRootProps,
    getHiddenInputProps,
    getThumbProps,
    open,
    active,
    axis,
    range,
    focusedThumbIndex,
    dragging,
    marks,
    values,
    trackOffset,
    trackLeap,
  } = useSlider({ ...ownerState, ref });

  ownerState.marked = marks.length > 0 && marks.some((mark) => mark.label);
  ownerState.dragging = dragging;
  ownerState.focusedThumbIndex = focusedThumbIndex;

  const classes = useUtilityClasses(ownerState);

  const Root = component ?? components.Root ?? 'span';
  const rootProps = useSlotProps({
    elementType: Root,
    getSlotProps: getRootProps,
    externalSlotProps: componentsProps.root,
    externalForwardedProps: other,
    ownerState,
    className: [classes.root, className],
  });

  const Rail = components.Rail ?? 'span';
  const railProps = useSlotProps({
    elementType: Rail,
    externalSlotProps: componentsProps.rail,
    ownerState,
    className: classes.rail,
  });

  const Track = components.Track ?? 'span';
  const trackProps = useSlotProps({
    elementType: Track,
    externalSlotProps: componentsProps.track,
    additionalProps: {
      style: {
        ...axisProps[axis].offset(trackOffset),
        ...axisProps[axis].leap(trackLeap),
      },
    },
    ownerState,
    className: classes.track,
  });

  const Thumb = components.Thumb ?? 'span';
  const thumbProps = useSlotProps({
    elementType: Thumb,
    getSlotProps: getThumbProps,
    externalSlotProps: componentsProps.thumb,
    ownerState,
  });

  const ValueLabel = components.ValueLabel ?? SliderValueLabelUnstyled;
  const valueLabelProps = useSlotProps({
    elementType: ValueLabel,
    externalSlotProps: componentsProps.valueLabel,
    ownerState,
  });

  const Mark = components.Mark ?? 'span';
  const markProps = useSlotProps({
    elementType: Mark,
    externalSlotProps: componentsProps.mark,
    ownerState,
    className: classes.mark,
  });

  const MarkLabel = components.MarkLabel ?? 'span';
  const markLabelProps = useSlotProps({
    elementType: MarkLabel,
    externalSlotProps: componentsProps.markLabel,
    ownerState,
  });

  const Input = components.Input || 'input';
  const inputProps = useSlotProps({
    elementType: Input,
    getSlotProps: getHiddenInputProps,
    externalSlotProps: componentsProps.input,
    ownerState,
  });

  return (
    <Root {...rootProps}>
      <Rail {...railProps} />
      <Track {...trackProps} />
      {marks
        .filter((mark) => mark.value >= min && mark.value <= max)
        .map((mark, index) => {
          const percent = valueToPercent(mark.value, min, max);
          const style = axisProps[axis].offset(percent);

          let markActive;
          if (track === false) {
            markActive = values.indexOf(mark.value) !== -1;
          } else {
            markActive =
              (track === 'normal' &&
                (range
                  ? mark.value >= values[0] && mark.value <= values[values.length - 1]
                  : mark.value <= values[0])) ||
              (track === 'inverted' &&
                (range
                  ? mark.value <= values[0] || mark.value >= values[values.length - 1]
                  : mark.value >= values[0]));
          }

          return (
            <React.Fragment key={index}>
              <Mark
                data-index={index}
                {...markProps}
                {...(!isHostComponent(Mark) && {
                  markActive,
                })}
                style={{ ...style, ...markProps.style }}
                className={clsx(markProps.className, {
                  [classes.markActive]: markActive,
                })}
              />
              {mark.label != null ? (
                <MarkLabel
                  aria-hidden
                  data-index={index}
                  {...markLabelProps}
                  {...(!isHostComponent(MarkLabel) && {
                    markLabelActive: markActive,
                  })}
                  style={{ ...style, ...markLabelProps.style }}
                  className={clsx(classes.markLabel, markLabelProps.className, {
                    [classes.markLabelActive]: markActive,
                  })}
                >
                  {mark.label}
                </MarkLabel>
              ) : null}
            </React.Fragment>
          );
        })}
      {values.map((value, index) => {
        const percent = valueToPercent(value, min, max);
        const style = axisProps[axis].offset(percent);

        const ValueLabelComponent = valueLabelDisplay === 'off' ? Forward : ValueLabel;

        return (
          <React.Fragment key={index}>
            <ValueLabelComponent
              {...(!isHostComponent(ValueLabelComponent) && {
                valueLabelFormat,
                valueLabelDisplay,
                value:
                  typeof valueLabelFormat === 'function'
                    ? valueLabelFormat(scale(value), index)
                    : valueLabelFormat,
                index,
                open: open === index || active === index || valueLabelDisplay === 'on',
                disabled,
              })}
              {...valueLabelProps}
              className={clsx(classes.valueLabel, valueLabelProps.className)}
            >
              <Thumb
                data-index={index}
                data-focusvisible={focusedThumbIndex === index}
                {...thumbProps}
                className={clsx(classes.thumb, thumbProps.className, {
                  [classes.active]: active === index,
                  [classes.focusVisible]: focusedThumbIndex === index,
                })}
                style={{
                  ...style,
                  pointerEvents: disableSwap && active !== index ? 'none' : undefined,
                  ...thumbProps.style,
                }}
              >
                <Input
                  data-index={index}
                  aria-label={getAriaLabel ? getAriaLabel(index) : ariaLabel}
                  aria-valuenow={scale(value)}
                  aria-valuetext={
                    getAriaValueText ? getAriaValueText(scale(value), index) : ariaValuetext
                  }
                  value={values[index]}
                  {...inputProps}
                />
              </Thumb>
            </ValueLabelComponent>
          </React.Fragment>
        );
      })}
    </Root>
  );
});

SliderUnstyled.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The label of the slider.
import * as React from 'react';
import { unstable_useForkRef as useForkRef } from '@mui/utils';
import appendOwnerState, { AppendOwnerStateReturnType } from './appendOwnerState';
import mergeSlotProps, {
  MergeSlotPropsParameters,
  MergeSlotPropsResult,
  WithCommonProps,
} from './mergeSlotProps';
import resolveComponentProps from './resolveComponentProps';

export type UseSlotPropsParameters<
  ElementType extends React.ElementType,
  SlotProps,
  ExternalForwardedProps,
  ExternalSlotProps,
  AdditionalProps,
  OwnerState,
> = Omit<
  MergeSlotPropsParameters<SlotProps, ExternalForwardedProps, ExternalSlotProps, AdditionalProps>,
  'externalSlotProps'
> & {
  /**
   * The type of the component used in the slot.
   */
  elementType: ElementType;
  /**
   * The `componentsProps.*` of the unstyled component.
   */
  externalSlotProps:
    | ExternalSlotProps
    | ((ownerState: OwnerState) => ExternalSlotProps)
    | undefined;
  /**
   * The ownerState of the unstyled component.
   */
  ownerState: OwnerState;
};

export type UseSlotPropsResult<
  ElementType extends React.ElementType,
  SlotProps,
  AdditionalProps,
  OwnerState,
> = AppendOwnerStateReturnType<
  ElementType,
  MergeSlotPropsResult<SlotProps, object, object, AdditionalProps>['props'] & {
    ref: ((instance: any | null) => void) | null;
  },
  OwnerState
>;

/**
 * Builds the props to be passed into the slot of an unstyled component.
 * It merges the internal props of the component with the ones supplied by the user, allowing to customize the behavior.
 * If the slot component is not a host component, it also merges in the `ownerState`.
 *
 * @param parameters.getSlotProps - A function that returns the props to be passed to the slot component.
 */
export default function useSlotProps<
  ElementType extends React.ElementType,
  SlotProps,
  AdditionalProps,
  OwnerState,
>(
  parameters: UseSlotPropsParameters<
    ElementType,
    SlotProps,
    object,
    WithCommonProps<Record<string, any>>,
    AdditionalProps,
    OwnerState
  >,
) {
  const { elementType, externalSlotProps, ownerState, ...rest } = parameters;
  const resolvedComponentsProps = resolveComponentProps(externalSlotProps, ownerState);
  const { props: mergedProps, internalRef } = mergeSlotProps({
    ...rest,
    externalSlotProps: resolvedComponentsProps,
  });

  const ref = useForkRef(
    internalRef,
    useForkRef(resolvedComponentsProps?.ref, parameters.additionalProps?.ref),
  ) as ((instance: any | null) => void) | null;

  const props: UseSlotPropsResult<ElementType, SlotProps, AdditionalProps, OwnerState> =
    appendOwnerState(
      elementType,
      {
        ...mergedProps,
        ref,
      },
      ownerState,
    );

  return props;
}
import { Simplify } from '@mui/types';
import React from 'react';
import isHostComponent from './isHostComponent';

/**
 * Type of the ownerState based on the type of an element it applies to.
 * This resolves to the provided OwnerState for React components and `undefined` for host components.
 * Falls back to `OwnerState | undefined` when the exact type can't be determined in development time.
 */
type OwnerStateWhenApplicable<
  ElementType extends React.ElementType,
  OwnerState,
> = ElementType extends React.ComponentType<any>
  ? OwnerState
  : ElementType extends keyof JSX.IntrinsicElements
  ? undefined
  : OwnerState | undefined;

export type AppendOwnerStateReturnType<
  ElementType extends React.ElementType,
  OtherProps,
  OwnerState,
> = Simplify<
  OtherProps & {
    ownerState: OwnerStateWhenApplicable<ElementType, OwnerState>;
  }
>;

/**
 * Appends the ownerState object to the props, merging with the existing one if necessary.
 *
 * @param elementType Type of the element that owns the `existingProps`. If the element is a DOM node, `ownerState` is not applied.
 * @param otherProps Props of the element.
 * @param ownerState
 */
export default function appendOwnerState<
  ElementType extends React.ElementType,
  OtherProps extends Record<string, any>,
  OwnerState,
>(
  elementType: ElementType,
  otherProps: OtherProps = {} as OtherProps,
  ownerState: OwnerState,
): AppendOwnerStateReturnType<ElementType, OtherProps, OwnerState> {
  if (isHostComponent(elementType)) {
    return otherProps as AppendOwnerStateReturnType<ElementType, OtherProps, OwnerState>;
  }

  return {
    ...otherProps,
    ownerState: { ...otherProps.ownerState, ...ownerState },
  } as AppendOwnerStateReturnType<ElementType, OtherProps, OwnerState>;
}

~~~

#### 4. bash

~~~
cd /testbed; sed -n 340,625p packages/mui-joy/src/Slider/Slider.tsx; grep -n "aria" -r packages/mui-joy/src/Slider/*.ts; cat packages/mui-joy/src/Slider/Slider.test.js; sed -n 175,215p packages/mui-base/src/SliderUnstyled/useSlider.ts; sed -n 590,720p packages/mui-base/src/SliderUnstyled/useSlider.ts; cat packages/mui-base/src/SliderUnstyled/useSlider.types.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
  }),
  ...(ownerState.size === 'lg' && {
    fontSize: theme.vars.fontSize.md,
  }),
  color: theme.palette.text.tertiary,
  position: 'absolute',
  whiteSpace: 'nowrap',
  ...(ownerState.orientation === 'horizontal' && {
    top: 'calc(50% + 4px + (max(var(--Slider-track-size), var(--Slider-thumb-size)) / 2))',
    transform: 'translateX(-50%)',
  }),
  ...(ownerState.orientation === 'vertical' && {
    left: 'calc(50% + 8px + (max(var(--Slider-track-size), var(--Slider-thumb-size)) / 2))',
    transform: 'translateY(50%)',
  }),
}));

const SliderInput = styled('input', {
  name: 'JoySlider',
  slot: 'Input',
  overridesResolver: (props, styles) => styles.input,
})<{ ownerState?: SliderOwnerState }>({});

const Slider = React.forwardRef(function Slider(inProps, ref) {
  const props = useThemeProps<typeof inProps & { component?: React.ElementType }>({
    props: inProps,
    name: 'JoySlider',
  });

  const {
    'aria-label': ariaLabel,
    'aria-valuetext': ariaValuetext,
    component,
    componentsProps = {},
    classes: classesProp,
    disableSwap = false,
    disabled = false,
    defaultValue,
    getAriaLabel,
    getAriaValueText,
    marks: marksProp = false,
    max = 100,
    min = 0,
    name,
    onChange,
    onChangeCommitted,
    onMouseDown,
    orientation = 'horizontal',
    scale = Identity,
    step = 1,
    tabIndex,
    track = 'normal',
    value: valueProp,
    valueLabelDisplay = 'off',
    valueLabelFormat = Identity,
    isRtl = false,
    color = 'primary',
    size = 'md',
    ...other
  } = props;

  const ownerState = {
    ...props,
    marks: marksProp,
    classes: classesProp,
    disabled,
    defaultValue,
    isRtl,
    max,
    min,
    orientation,
    scale,
    step,
    track,
    valueLabelDisplay,
    valueLabelFormat,
    color,
    size,
  } as SliderOwnerState;

  const {
    axisProps,
    getRootProps,
    getHiddenInputProps,
    getThumbProps,
    open,
    active,
    axis,
    focusedThumbIndex,
    range,
    dragging,
    marks,
    values,
    trackOffset,
    trackLeap,
  } = useSlider({ ...ownerState, ref });

  ownerState.marked = marks.length > 0 && marks.some((mark) => mark.label);
  ownerState.dragging = dragging;

  const trackStyle = {
    ...axisProps[axis].offset(trackOffset),
    ...axisProps[axis].leap(trackLeap),
  };

  const classes = useUtilityClasses(ownerState);

  const rootProps = useSlotProps({
    elementType: SliderRoot,
    getSlotProps: getRootProps,
    externalSlotProps: componentsProps.root,
    externalForwardedProps: other,
    additionalProps: {
      as: component,
    },
    ownerState,
    className: classes.root,
  });

  const railProps = useSlotProps({
    elementType: SliderRail,
    externalSlotProps: componentsProps.rail,
    ownerState,
    className: classes.rail,
  });

  const trackProps = useSlotProps({
    elementType: SliderTrack,
    externalSlotProps: componentsProps.track,
    additionalProps: {
      style: trackStyle,
    },
    ownerState,
    className: classes.track,
  });

  const markProps = useSlotProps({
    elementType: SliderMark,
    externalSlotProps: componentsProps.mark,
    ownerState,
    className: classes.mark,
  });

  const markLabelProps = useSlotProps({
    elementType: SliderMarkLabel,
    externalSlotProps: componentsProps.markLabel,
    ownerState,
    className: classes.markLabel,
  });

  const thumbProps = useSlotProps({
    elementType: SliderThumb,
    getSlotProps: getThumbProps,
    externalSlotProps: componentsProps.thumb,
    ownerState,
    className: classes.thumb,
  });

  const inputProps = useSlotProps({
    elementType: SliderInput,
    getSlotProps: getHiddenInputProps,
    externalSlotProps: componentsProps.input,
    ownerState,
  });

  const valueLabelProps = useSlotProps({
    elementType: SliderValueLabel,
    externalSlotProps: componentsProps.valueLabel,
    ownerState,
    className: classes.valueLabel,
  });

  return (
    <SliderRoot {...rootProps}>
      <SliderRail {...railProps} />
      <SliderTrack {...trackProps} />
      {marks
        .filter((mark) => mark.value >= min && mark.value <= max)
        .map((mark, index) => {
          const percent = valueToPercent(mark.value, min, max);
          const style = axisProps[axis].offset(percent);

          let markActive;
          if (track === false) {
            markActive = values.indexOf(mark.value) !== -1;
          } else {
            markActive =
              (track === 'normal' &&
                (range
                  ? mark.value >= values[0] && mark.value <= values[values.length - 1]
                  : mark.value <= values[0])) ||
              (track === 'inverted' &&
                (range
                  ? mark.value <= values[0] || mark.value >= values[values.length - 1]
                  : mark.value >= values[0]));
          }

          return (
            <React.Fragment key={mark.value}>
              <SliderMark
                data-index={index}
                {...markProps}
                style={{ ...style, ...markProps.style }}
                ownerState={{ ...ownerState, percent }}
                className={clsx(markProps.className, {
                  [classes.markActive]: markActive,
                })}
              />
              {mark.label != null ? (
                <SliderMarkLabel
                  aria-hidden
                  data-index={index}
                  {...markLabelProps}
                  ownerState={ownerState}
                  style={{ ...style, ...markLabelProps.style }}
                  className={clsx(classes.markLabel, markLabelProps.className, {
                    [classes.markLabelActive]: markActive,
                  })}
                >
                  {mark.label}
                </SliderMarkLabel>
              ) : null}
            </React.Fragment>
          );
        })}
      {values.map((value, index) => {
        const percent = valueToPercent(value, min, max);
        const style = axisProps[axis].offset(percent);
        return (
          <SliderThumb
            key={index}
            data-index={index}
            {...thumbProps}
            className={clsx(thumbProps.className, {
              [classes.active]: active === index,
              [classes.focusVisible]: focusedThumbIndex === index,
            })}
            style={{
              ...style,
              pointerEvents: disableSwap && active !== index ? 'none' : undefined,
              ...thumbProps.style,
            }}
          >
            <SliderInput
              data-index={index}
              aria-label={getAriaLabel ? getAriaLabel(index) : ariaLabel}
              aria-valuenow={scale(value)}
              aria-valuetext={
                getAriaValueText ? getAriaValueText(scale(value), index) : ariaValuetext
              }
              value={values[index]}
              {...inputProps}
            />
            {valueLabelDisplay !== 'off' ? (
              <SliderValueLabel
                {...valueLabelProps}
                className={clsx(valueLabelProps.className, {
                  [classes.valueLabelOpen]:
                    open === index || active === index || valueLabelDisplay === 'on',
                })}
              >
                {typeof valueLabelFormat === 'function'
                  ? valueLabelFormat(scale(value), index)
                  : valueLabelFormat}
              </SliderValueLabel>
            ) : null}
          </SliderThumb>
        );
      })}
    </SliderRoot>
  );
}) as OverridableComponent<SliderTypeMap>;

Slider.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * The label of the slider.
   */
  'aria-label': PropTypes.string,
  /**
   * A string value that provides a user-friendly name for the current value of the slider.
   */
  'aria-valuetext': PropTypes.string,
import * as React from 'react';
import { expect } from 'chai';
import { describeConformance, createRenderer } from 'test/utils';
import Slider, { sliderClasses as classes } from '@mui/joy/Slider';
import { ThemeProvider } from '@mui/joy/styles';

describe('<Slider />', () => {
  const { render } = createRenderer();

  describeConformance(<Slider />, () => ({
    classes,
    render,
    ThemeProvider,
    muiName: 'JoySlider',
    refInstanceof: window.HTMLSpanElement,
    testVariantProps: { color: 'success' },
    skip: ['componentProp', 'componentsProp', 'classesRoot', 'propsSpread', 'themeDefaultProps'],
  }));

  it('should render the rail as the first child of the Slider', () => {
    const {
      container: { firstChild: root },
    } = render(<Slider />);

    expect(root.childNodes[0]).to.have.property('tagName', 'SPAN');
    expect(root.childNodes[0]).to.have.class(classes.rail);
  });

  it('should show formatted label', () => {
    const { getByText } = render(
      <Slider value={10} valueLabelDisplay="on" valueLabelFormat={(value) => `${value}px`} />,
    );

    expect(getByText('10px')).toBeVisible();
  });
});
      cachedSupportsTouchActionNone = true;
    }
  }
  return cachedSupportsTouchActionNone;
}

export default function useSlider(parameters: UseSliderParameters) {
  const {
    'aria-labelledby': ariaLabelledby,
    defaultValue,
    disabled = false,
    disableSwap = false,
    isRtl = false,
    marks: marksProp = false,
    max = 100,
    min = 0,
    name,
    onChange,
    onChangeCommitted,
    orientation = 'horizontal',
    ref,
    scale = Identity,
    step = 1,
    tabIndex,
    value: valueProp,
  } = parameters;

  const touchId = React.useRef<number>();
  // We can't use the :active browser pseudo-classes.
  // - The active state isn't triggered when clicking on the rail.
  // - The active state isn't transferred when inversing a range slider.
  const [active, setActive] = React.useState(-1);
  const [open, setOpen] = React.useState(-1);
  const [dragging, setDragging] = React.useState(false);
  const moveCount = React.useRef(0);

  const [valueDerived, setValueState] = useControlled({
    controlled: valueProp,
    default: defaultValue ?? min,
    name: 'Slider',
  });

  const getRootProps = <TOther extends EventHandlers = {}>(
    otherHandlers: TOther = {} as TOther,
  ): UseSliderRootSlotProps<TOther> => {
    const ownEventHandlers = {
      onMouseDown: createHandleMouseDown(otherHandlers || {}),
    };

    const mergedEventHandlers = {
      ...otherHandlers,
      ...ownEventHandlers,
    };
    return {
      ref: handleRef,
      ...mergedEventHandlers,
    };
  };

  const createHandleMouseOver =
    (otherHandlers: Record<string, React.EventHandler<any>>) =>
    (event: React.MouseEvent<HTMLSpanElement, MouseEvent>) => {
      otherHandlers.onMouseOver?.(event);

      const index = Number(event.currentTarget.getAttribute('data-index'));
      setOpen(index);
    };

  const createHandleMouseLeave =
    (otherHandlers: Record<string, React.EventHandler<any>>) =>
    (event: React.MouseEvent<HTMLSpanElement, MouseEvent>) => {
      otherHandlers.onMouseLeave?.(event);

      setOpen(-1);
    };

  const getThumbProps = <TOther extends EventHandlers = {}>(
    otherHandlers: TOther = {} as TOther,
  ): UseSliderThumbSlotProps<TOther> => {
    const ownEventHandlers = {
      onMouseOver: createHandleMouseOver(otherHandlers || {}),
      onMouseLeave: createHandleMouseLeave(otherHandlers || {}),
    };

    return {
      ...otherHandlers,
      ...ownEventHandlers,
    };
  };

  const getHiddenInputProps = <TOther extends EventHandlers = {}>(
    otherHandlers: TOther = {} as TOther,
  ): UseSliderHiddenInputProps<TOther> => {
    const ownEventHandlers = {
      onChange: createHandleHiddenInputChange(otherHandlers || {}),
      onFocus: createHandleHiddenInputFocus(otherHandlers || {}),
      onBlur: createHandleHiddenInputBlur(otherHandlers || {}),
    };

    const mergedEventHandlers = {
      ...otherHandlers,
      ...ownEventHandlers,
    };

    return {
      tabIndex,
      'aria-labelledby': ariaLabelledby,
      'aria-orientation': orientation,
      'aria-valuemax': scale(max),
      'aria-valuemin': scale(min),
      name,
      type: 'range',
      min: parameters.min,
      max: parameters.max,
      step: parameters.step ?? undefined,
      disabled,
      ...mergedEventHandlers,
      style: {
        ...visuallyHidden,
        direction: isRtl ? 'rtl' : 'ltr',
        // So that VoiceOver's focus indicator matches the thumb's dimensions
        width: '100%',
        height: '100%',
      },
    };
  };

  return {
    active,
    axis: axis as keyof typeof axisProps,
    axisProps,
    dragging,
    focusedThumbIndex,
    getHiddenInputProps,
    getRootProps,
    getThumbProps,
    marks: marks as Mark[],
    open,
    range,
    trackLeap,
    trackOffset,
    values,
  };
}
import React from 'react';

export interface UseSliderParameters {
  'aria-labelledby'?: string;
  defaultValue?: number | number[];
  disabled?: boolean;
  disableSwap?: boolean;
  isRtl?: boolean;
  marks?: boolean | Mark[];
  max?: number;
  min?: number;
  name?: string;
  onChange?: (event: Event, value: number | number[], activeThumb: number) => void;
  onChangeCommitted?: (event: React.SyntheticEvent | Event, value: number | number[]) => void;
  orientation?: 'horizontal' | 'vertical';
  ref: React.Ref<any>;
  scale?: (value: number) => number;
  step?: number | null;
  tabIndex?: number;
  value?: number | number[];
}

export interface Mark {
  value: number;
  label?: React.ReactNode;
}

export type UseSliderRootSlotOwnProps = {
  onMouseDown: React.MouseEventHandler;
  ref: React.Ref<any>;
};

export type UseSliderRootSlotProps<TOther = {}> = Omit<TOther, keyof UseSliderRootSlotOwnProps> &
  UseSliderRootSlotOwnProps;

export type UseSliderThumbSlotOwnProps = {
  onMouseLeave: React.MouseEventHandler;
  onMouseOver: React.MouseEventHandler;
};

export type UseSliderThumbSlotProps<TOther = {}> = Omit<TOther, keyof UseSliderThumbSlotOwnProps> &
  UseSliderThumbSlotOwnProps;

export type UseSliderHiddenInputOwnProps = {
  'aria-labelledby'?: string;
  'aria-orientation'?: React.AriaAttributes['aria-orientation'];
  'aria-valuemax'?: React.AriaAttributes['aria-valuemax'];
  'aria-valuemin'?: React.AriaAttributes['aria-valuemin'];
  disabled: boolean;
  name?: string;
  onBlur: React.FocusEventHandler;
  onChange: React.ChangeEventHandler;
  onFocus: React.FocusEventHandler;
  step?: number;
  style: React.CSSProperties;
  tabIndex?: number;
  type?: React.InputHTMLAttributes<HTMLInputElement>['type'];
};

export type UseSliderHiddenInputProps<TOther = {}> = Omit<
  TOther,
  keyof UseSliderHiddenInputOwnProps
> &
  UseSliderHiddenInputOwnProps;

~~~

#### 5. bash

~~~
cd /testbed; sed -n 1,190p packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js; sed -n 1,60p packages/mui-material/src/Slider/Slider.test.js; sed -n 900,1000p packages/mui-material/src/Slider/Slider.test.js; git log --oneline -12 -- packages/mui-base/src/SliderUnstyled; grep -rn "aria-labelledby" docs/data/*/components/slider* docs/data/*/components/*/slider* | head -20
~~~

**Result 5**

~~~
exit code 0, 0.2s
import SliderUnstyled, { sliderUnstyledClasses as classes } from '@mui/base/SliderUnstyled';
import { expect } from 'chai';
import * as React from 'react';
import { spy, stub } from 'sinon';
import {
  createRenderer,
  createMount,
  describeConformanceUnstyled,
  fireEvent,
  screen,
} from 'test/utils';

function createTouches(touches) {
  return {
    changedTouches: touches.map(
      (touch) =>
        new Touch({
          target: document.body,
          ...touch,
        }),
    ),
  };
}

describe('<SliderUnstyled />', () => {
  before(function beforeHook() {
    if (typeof Touch === 'undefined') {
      this.skip();
    }
  });

  const mount = createMount();
  const { render } = createRenderer();

  describeConformanceUnstyled(<SliderUnstyled value={0} />, () => ({
    classes,
    inheritComponent: 'span',
    render,
    mount,
    refInstanceof: window.HTMLSpanElement,
    testComponentPropWith: 'div',
    muiName: 'MuiSlider',
    slots: {
      root: {
        expectedClassName: classes.root,
      },
      thumb: {
        expectedClassName: classes.thumb,
      },
      track: {
        expectedClassName: classes.track,
      },
      rail: {
        expectedClassName: classes.rail,
      },
    },
  }));

  it('forwards style props on the Root component', () => {
    let ownerState = null;
    let theme = null;

    const Root = React.forwardRef(
      ({ ownerState: ownerStateProp, theme: themeProp, ...other }, ref) => {
        ownerState = ownerStateProp;
        theme = themeProp;
        return <span ref={ref} {...other} />;
      },
    );

    render(<SliderUnstyled components={{ Root }} />);

    expect(ownerState).not.to.equal(null);
    expect(theme).not.to.equal(null);
  });

  it('does not forward style props as DOM attributes if component slot is primitive', () => {
    const elementRef = React.createRef();
    render(
      <SliderUnstyled
        components={{
          Root: 'span',
        }}
        ref={elementRef}
      />,
    );

    const { current: element } = elementRef;
    expect(element.getAttribute('ownerState')).to.equal(null);
    expect(element.getAttribute('theme')).to.equal(null);
  });

  describe('prop: marks', () => {
    it('does not cause unknown-prop error', () => {
      const marks = [
        {
          value: 33,
        },
      ];
      expect(() => {
        render(<SliderUnstyled marks={marks} />);
      }).not.to.throw();
    });
  });

  describe('prop: orientation', () => {
    it('sets the orientation via ARIA', () => {
      render(<SliderUnstyled orientation="vertical" />);

      const slider = screen.getByRole('slider');
      expect(slider).to.have.attribute('aria-orientation', 'vertical');
    });

    it('does not set the orientation via appearance for WebKit browsers', function test() {
      if (/jsdom/.test(window.navigator.userAgent) || !/WebKit/.test(window.navigator.userAgent)) {
        this.skip();
      }

      render(<SliderUnstyled orientation="vertical" />);

      const slider = screen.getByRole('slider');

      expect(slider).to.have.property('tagName', 'INPUT');
      expect(slider).to.have.property('type', 'range');
      // Only relevant if we implement `[role="slider"]` with `input[type="range"]`
      // We're not setting this by default because it changes horizontal keyboard navigation in WebKit: https://bugs.chromium.org/p/chromium/issues/detail?id=1162640
      expect(slider).not.toHaveComputedStyle({ webkitAppearance: 'slider-vertical' });
    });
  });

  describe('prop: valueLabelDisplay', () => {
    it('renders a slider', () => {
      render(<SliderUnstyled value={30} valueLabelDisplay="auto" />);

      expect(screen.getByRole('slider')).to.have.attribute('aria-valuenow', '30');
    });
  });

  [
    ['readonly range', Object.freeze([2, 1])],
    ['range', [2, 1]],
  ].forEach(([valueLabel, value]) => {
    it(`calls onChange even if the ${valueLabel} did not change`, () => {
      const handleChange = spy();
      const { container } = render(
        <SliderUnstyled min={0} max={5} onChange={handleChange} value={value} />,
      );
      stub(container.firstChild, 'getBoundingClientRect').callsFake(() => ({
        width: 100,
        height: 10,
        bottom: 10,
        left: 0,
      }));

      // pixel:  0   20  40  60  80  100
      // slider: |---|---|---|---|---|
      // values: 0   1   2   3   4   5
      // value:      ↑   ↑
      // mouse:           ↑
      fireEvent.mouseDown(container.firstChild, {
        buttons: 1,
        clientX: 41,
      });

      expect(handleChange.callCount).to.equal(1);
      expect(handleChange.args[0][1]).not.to.equal(value);
      expect(handleChange.args[0][1]).to.deep.equal(value.slice().sort((a, b) => a - b));
    });
  });

  describe('prop: disabled', () => {
    it('should render the disabled classes', () => {
      const { container, getByRole } = render(<SliderUnstyled disabled value={0} />);
      expect(container.firstChild).to.have.class(classes.disabled);
      expect(getByRole('slider')).not.to.have.attribute('tabIndex');
    });

    it('should not respond to drag events after becoming disabled', function test() {
      // TODO: Don't skip once a fix for https://github.com/jsdom/jsdom/issues/3029 is released.
      if (/jsdom/.test(window.navigator.userAgent)) {
        this.skip();
      }

      const { getByRole, setProps, container } = render(<SliderUnstyled defaultValue={0} />);

      stub(container.firstChild, 'getBoundingClientRect').callsFake(() => ({
        width: 100,
        height: 10,
        bottom: 10,
        left: 0,
import * as React from 'react';
import PropTypes from 'prop-types';
import { spy, stub } from 'sinon';
import { expect } from 'chai';
import { describeConformance, act, createRenderer, fireEvent, screen } from 'test/utils';
import { ThemeProvider, createTheme } from '@mui/material/styles';
import { SliderUnstyled } from '@mui/base';
import Slider, { sliderClasses as classes } from '@mui/material/Slider';

function createTouches(touches) {
  return {
    changedTouches: touches.map(
      (touch) =>
        new Touch({
          target: document.body,
          ...touch,
        }),
    ),
  };
}

describe('<Slider />', () => {
  before(function beforeHook() {
    // only run in supported browsers
    if (typeof Touch === 'undefined') {
      this.skip();
    }
  });

  const { render } = createRenderer();

  describeConformance(<Slider value={0} />, () => ({
    classes,
    inheritComponent: SliderUnstyled,
    render,
    refInstanceof: window.HTMLSpanElement,
    muiName: 'MuiSlider',
    testDeepOverrides: { slotName: 'thumb', slotClassName: classes.thumb },
    testVariantProps: { color: 'primary', orientation: 'vertical', size: 'small' },
    testStateOverrides: { prop: 'color', value: 'secondary', styleKey: 'colorSecondary' },
  }));

  it('should call handlers', () => {
    const handleChange = spy();
    const handleChangeCommitted = spy();

    const { container, getByRole } = render(
      <Slider onChange={handleChange} onChangeCommitted={handleChangeCommitted} value={0} />,
    );
    stub(container.firstChild, 'getBoundingClientRect').callsFake(() => ({
      width: 100,
      left: 0,
    }));
    const slider = getByRole('slider');

    fireEvent.mouseDown(container.firstChild, {
      buttons: 1,
      clientX: 10,
    });
    fireEvent.mouseUp(container.firstChild, {
      expect(handleChange.args[0][1]).to.equal(80);
      expect(handleChange.args[1][1]).to.equal(78);
    });
  });

  describe('warnings', () => {
    beforeEach(() => {
      PropTypes.resetWarningCache();
    });

    it('should warn if aria-valuetext is provided', () => {
      expect(() => {
        PropTypes.checkPropTypes(
          Slider.propTypes,
          { classes: {}, value: [20, 50], 'aria-valuetext': 'hot' },
          'prop',
          'MockedSlider',
        );
      }).toErrorDev('MUI: You need to use the `getAriaValueText` prop instead of');
    });

    it('should warn if aria-label is provided', () => {
      expect(() => {
        PropTypes.checkPropTypes(
          Slider.propTypes,
          { classes: {}, value: [20, 50], 'aria-label': 'hot' },
          'prop',
          'MockedSlider',
        );
      }).toErrorDev('MUI: You need to use the `getAriaLabel` prop instead of');
    });

    it('should warn when switching from controlled to uncontrolled', () => {
      const { setProps } = render(<Slider value={[20, 50]} />);

      expect(() => {
        setProps({ value: undefined });
      }).toErrorDev(
        'MUI: A component is changing the controlled value state of Slider to be uncontrolled.',
      );
    });

    it('should warn when switching between uncontrolled to controlled', () => {
      const { setProps } = render(<Slider />);

      expect(() => {
        setProps({ value: [20, 50] });
      }).toErrorDev(
        'MUI: A component is changing the uncontrolled value state of Slider to be controlled.',
      );
    });
  });

  it('should support getAriaValueText', () => {
    const getAriaValueText = (value) => `${value}°C`;
    const { getAllByRole } = render(
      <Slider value={[20, 50]} getAriaValueText={getAriaValueText} />,
    );
    const sliders = getAllByRole('slider');

    expect(sliders[0]).to.have.attribute('aria-valuetext', '20°C');
    expect(sliders[1]).to.have.attribute('aria-valuetext', '50°C');
  });

  it('should support getAriaLabel', () => {
    const getAriaLabel = (index) => `Label ${index}`;
    const { getAllByRole } = render(<Slider value={[20, 50]} getAriaLabel={getAriaLabel} />);
    const sliders = getAllByRole('slider');

    expect(sliders[0]).to.have.attribute('aria-label', 'Label 0');
    expect(sliders[1]).to.have.attribute('aria-label', 'Label 1');
  });

  it('should allow customization of the marks', () => {
    const { container } = render(
      <Slider
        marks={[
          { value: 0, label: 0 },
          { value: 20, label: 20 },
          { value: 30, label: 30 },
        ]}
        defaultValue={0}
      />,
    );
    expect(container.querySelectorAll(`.${classes.markLabel}`).length).to.equal(3);
    expect(container.querySelectorAll(`.${classes.mark}`).length).to.equal(3);
    expect(container.querySelectorAll(`.${classes.markLabel}[data-index="2"]`).length).to.equal(1);
    expect(container.querySelectorAll(`.${classes.mark}[data-index="2"]`).length).to.equal(1);
  });

  it('should correctly display mark labels when ranges slider have the same start and end', () => {
    const getMarks = (value) => value.map((val) => ({ value: val, label: val }));

    const { container, setProps } = render(
      <Slider value={[100, 100]} marks={getMarks([100, 100])} />,
    );
    expect(container.querySelectorAll(`.${classes.markLabel}`).length).to.equal(2);

    setProps({ value: [40, 60], marks: getMarks([40, 60]) });
    expect(container.querySelectorAll(`.${classes.markLabel}`).length).to.equal(2);
  });
7b54770c99 [Slider] Fixed incorrect marks displayed due to duplicate keys in range (#33526)
986b861864 [Slider] Only call onChange if the value changed (#34448)
e0fa35d29e [Slider] Fix typo in the comments in the source (#34452)
ce84ba3386 [docs] Move 12 component names to Title Case (#34188)
398b3cefc0 Bump eslint-plugin-react to ^7.31.8 (#34266)
6fd17fc75a [docs] Move 5 component names to Title Case (#34118)
75b693b8b4 [Base] Ensure all components are OverridableComponent (#33506)
37f3909a18 [Base] Export types used by components' props (#33522)
e45d2dbc7e [TablePaginationUnstyled] Accept callbacks in componentsProps (#33309)
c016a75275 [SliderUnstyled] Use useSlotProps (#33132)
81608baf0a [Joy] Make slider displays Joy classname (#33051)
70edf7d0ad [Slider] Fix SliderValueLabelProps type (#32895)
docs/data/base/components/slider/slider-zh.md:179:- Each thumb has a user-friendly label (`aria-label`, `aria-labelledby` or `getAriaLabel` prop).
docs/data/base/components/slider/slider.md:188:- Each thumb has a user-friendly label (`aria-label`, `aria-labelledby` or `getAriaLabel` prop).
docs/data/base/components/slider/slider-pt.md:179:- Each thumb has a user-friendly label (`aria-label`, `aria-labelledby` or `getAriaLabel` prop).
docs/data/joy/components/slider/SliderColors.js:21:        aria-labelledby="color-primary-slider"
docs/data/joy/components/slider/SliderColors.js:27:        aria-labelledby="color-neutral-slider"
docs/data/joy/components/slider/SliderColors.js:33:        aria-labelledby="color-danger-slider"
docs/data/joy/components/slider/SliderColors.js:39:        aria-labelledby="color-info-slider"
docs/data/joy/components/slider/SliderColors.js:45:        aria-labelledby="color-success-slider"
docs/data/joy/components/slider/SliderColors.js:51:        aria-labelledby="color-warning-slider"
docs/data/joy/components/slider/SliderSizes.tsx:21:        aria-labelledby="color-primary-slider"
docs/data/joy/components/slider/SliderSizes.tsx:26:        aria-labelledby="color-neutral-slider"
docs/data/joy/components/slider/SliderSizes.tsx:32:        aria-labelledby="color-danger-slider"
docs/data/joy/components/slider/TrackFalseSlider.tsx:44:        aria-labelledby="track-false-slider"
docs/data/joy/components/slider/TrackFalseSlider.tsx:55:        aria-labelledby="track-false-range-slider"
docs/data/joy/components/slider/TrackFalseSlider.js:44:        aria-labelledby="track-false-slider"
docs/data/joy/components/slider/TrackFalseSlider.js:55:        aria-labelledby="track-false-range-slider"
docs/data/joy/components/slider/SliderSizes.js:21:        aria-labelledby="color-primary-slider"
docs/data/joy/components/slider/SliderSizes.js:26:        aria-labelledby="color-neutral-slider"
docs/data/joy/components/slider/SliderSizes.js:32:        aria-labelledby="color-danger-slider"
docs/data/joy/components/slider/TrackInvertedSlider.js:44:        aria-labelledby="track-inverted-slider"

~~~

#### 6. bash

~~~
cd /testbed; cat packages/mui-joy/src/Slider/SliderProps.ts packages/mui-joy/src/Slider/Slider.spec.tsx; sed -n 1,50p packages/mui-joy/src/Slider/Slider.tsx; sed -n 612,650p packages/mui-joy/src/Slider/Slider.tsx; ls docs/pages/joy-ui/api docs/pages/base/api | grep -i slider; grep -rn "aria-labelledby\|aria-label" docs/pages/*/api/*slider*.json docs/translations/api-docs*/slider*/*.json | head; grep -n -i "proptypes\|docs:api" package.json; tail -40 packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js
~~~

**Result 6**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { SlotComponentProps } from '@mui/base';
import { ExtendSliderUnstyledTypeMap } from '@mui/base/SliderUnstyled';
import { OverridableStringUnion, OverrideProps } from '@mui/types';
import { ColorPaletteProp, SxProps } from '../styles/types';

export type SliderSlot =
  | 'root'
  | 'mark'
  | 'markLabel'
  | 'rail'
  | 'track'
  | 'thumb'
  | 'valueLabel'
  | 'input';

export interface SliderPropsColorOverrides {}

export interface SliderPropsSizeOverrides {}

export interface SliderOwnProps {
  /**
   * The props used for each slot inside the Slider.
   * @default {}
   */
  componentsProps?: {
    root?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    track?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    rail?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    thumb?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    mark?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    markLabel?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    valueLabel?: SlotComponentProps<'span', { sx?: SxProps }, SliderOwnerState>;
    input?: SlotComponentProps<'input', { sx?: SxProps }, SliderOwnerState>;
  };
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   * @default 'primary'
   */
  color?: OverridableStringUnion<ColorPaletteProp, SliderPropsColorOverrides>;
  /**
   * The size of the component.
   * It accepts theme values between 'sm' and 'lg'.
   * @default 'md'
   */
  size?: OverridableStringUnion<'sm' | 'md' | 'lg', SliderPropsSizeOverrides>;
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx?: SxProps;
}

export type SliderTypeMap<
  D extends React.ElementType = 'span',
  P = {},
> = ExtendSliderUnstyledTypeMap<{
  props: P & SliderOwnProps;
  defaultComponent: D;
}>;

export type SliderProps<
  D extends React.ElementType = SliderTypeMap['defaultComponent'],
  P = { component?: React.ElementType },
> = OverrideProps<SliderTypeMap<D, P>, D>;

export interface SliderOwnerState extends SliderProps {
  /**
   * If `true`, the thumb is in dragging state.
   */
  dragging: boolean;
  /**
   * If `true`, some of the marks has `label` property.
   */
  marked: boolean;
}
import * as React from 'react';
import Slider from '@mui/joy/Slider';

<Slider />;

<Slider component="div" />;

<Slider data-testid="any" />;

// common HTML attributes
<Slider onDrop={() => {}} />;

<Slider defaultValue={30} />;

<Slider color="primary" />;
<Slider color="danger" />;
<Slider color="info" />;
<Slider color="success" />;
<Slider color="warning" />;
<Slider color="neutral" />;

<Slider size="sm" />;
<Slider size="md" />;
<Slider size="lg" />;

<Slider
  sx={{
    '--joy-Slider-track-radius': '8px',
    '--joy-Slider-track-width': '48px',
    '--joy-Slider-track-height': '24px',
    '--joy-Slider-thumb-size': '16px',
  }}
/>;
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import {
  unstable_composeClasses as composeClasses,
  unstable_capitalize as capitalize,
} from '@mui/utils';
import { OverridableComponent } from '@mui/types';
import { useSlider } from '@mui/base/SliderUnstyled';
import { useSlotProps } from '@mui/base/utils';
import { useThemeProps, styled, Theme } from '../styles';
import sliderClasses, { getSliderUtilityClass } from './sliderClasses';
import { SliderProps, SliderTypeMap, SliderOwnerState } from './SliderProps';

const valueToPercent = (value: number, min: number, max: number) =>
  ((value - min) * 100) / (max - min);

const Identity = (x: any) => x;

const useUtilityClasses = (ownerState: SliderOwnerState) => {
  const { disabled, dragging, marked, orientation, track, color, size } = ownerState;

  const slots = {
    root: [
      'root',
      disabled && 'disabled',
      dragging && 'dragging',
      marked && 'marked',
      orientation === 'vertical' && 'vertical',
      track === 'inverted' && 'trackInverted',
      track === false && 'trackFalse',
      color && `color${capitalize(color)}`,
      size && `size${capitalize(size)}`,
    ],
    rail: ['rail'],
    track: ['track'],
    mark: ['mark'],
    markActive: ['markActive'],
    markLabel: ['markLabel'],
    markLabelActive: ['markLabelActive'],
    valueLabel: ['valueLabel'],
    valueLabelOpen: ['valueLabelOpen'],
    thumb: ['thumb', disabled && 'disabled'],
    active: ['active'],
    focusVisible: ['focusVisible'],
  };

  return composeClasses(slots, getSliderUtilityClass, {});
};


Slider.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit TypeScript types and run "yarn proptypes"  |
  // ----------------------------------------------------------------------
  /**
   * The label of the slider.
   */
  'aria-label': PropTypes.string,
  /**
   * A string value that provides a user-friendly name for the current value of the slider.
   */
  'aria-valuetext': PropTypes.string,
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * The color of the component. It supports those theme colors that make sense for this component.
   * @default 'primary'
   */
  color: PropTypes /* @typescript-to-proptypes-ignore */.oneOfType([
    PropTypes.oneOf(['danger', 'info', 'neutral', 'primary', 'success', 'warning']),
    PropTypes.string,
  ]),
  /**
   * The component used for the root node.
   * Either a string to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * The props used for each slot inside the Slider.
   * @default {}
   */
/usr/bin/ls: cannot access 'docs/pages/joy-ui/api': No such file or directory
slider-unstyled.js
slider-unstyled.json
docs/pages/base/api/slider-unstyled.json:3:    "aria-label": { "type": { "name": "custom", "description": "string" } },
docs/pages/base/api/slider-unstyled.json:4:    "aria-labelledby": { "type": { "name": "string" } },
docs/pages/material-ui/api/slider.json:3:    "aria-label": { "type": { "name": "custom", "description": "string" } },
docs/pages/material-ui/api/slider.json:4:    "aria-labelledby": { "type": { "name": "string" } },
docs/translations/api-docs/slider-unstyled/slider-unstyled-pt.json:4:    "aria-label": "The label of the slider.",
docs/translations/api-docs/slider-unstyled/slider-unstyled-pt.json:5:    "aria-labelledby": "The id of the element containing a label for the slider.",
docs/translations/api-docs/slider-unstyled/slider-unstyled-zh.json:4:    "aria-label": "The label of the slider.",
docs/translations/api-docs/slider-unstyled/slider-unstyled-zh.json:5:    "aria-labelledby": "The id of the element containing a label for the slider.",
docs/translations/api-docs/slider-unstyled/slider-unstyled.json:4:    "aria-label": "The label of the slider.",
docs/translations/api-docs/slider-unstyled/slider-unstyled.json:5:    "aria-labelledby": "The id of the element containing a label for the slider.",
6:    "proptypes": "cross-env BABEL_ENV=development babel-node --extensions \".tsx,.ts,.js\" ./scripts/generateProptypes.ts",
16:    "docs:api": "rimraf ./docs/pages/**/api-docs ./docs/pages/**/api && yarn docs:api:build",
17:    "docs:api:build": "cross-env BABEL_ENV=development __NEXT_EXPORT_TRAILING_SLASH=true babel-node --extensions \".tsx,.ts,.js\" ./docs/scripts/buildApi.ts",
      expect(thumb).to.have.attribute('aria-valuenow', '21');
    });
  });

  describe('marks', () => {
    it('should not render marks that are out of min&max bounds', function test() {
      if (/jsdom/.test(window.navigator.userAgent)) {
        this.skip();
      }

      const { container } = render(
        <SliderUnstyled
          marks={[
            {
              value: -1,
              label: -1,
            },
            {
              value: 0,
              label: 0,
            },
            {
              value: 100,
              label: 100,
            },
            {
              value: 120,
              label: 120,
            },
          ]}
        />,
      );

      expect(container.querySelectorAll(`.${classes.markLabel}`).length).to.equal(2);
      expect(container.querySelectorAll(`.${classes.mark}`).length).to.equal(2);
      expect(container.querySelectorAll(`.${classes.markLabel}`)[0].textContent).to.equal('0');
      expect(container.querySelectorAll(`.${classes.markLabel}`)[1].textContent).to.equal('100');
    });
  });
});

~~~

**Assistant**

~~~
Both implementations leak it the same way: the `other` props reach the root. Base covers Material, and Joy has its own copy. I'll write the tests first.
~~~

#### 7. edit

~~~
{
 "path": "packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js",
 "old": "  describe('marks', () => {\n    it('should not render marks that are out",
 "new": "  describe('ARIA', () => {\n    it('should have the correct aria attributes', () => {\n      const { container } = render(\n        <SliderUnstyled\n          value={50}\n          valueLabelDisplay=\"auto\"\n          marks={[\n            { value: 0, label: 0 },\n            { value: 100, label: 100 },\n          ]}\n          aria-label=\"a slider\"\n          aria-labelledby=\"a slider label\"\n          aria-valuetext=\"fifty\"\n        />,\n      );\n\n      const root = container.firstChild;\n      const slider = screen.getByRole('slider');\n\n      expect(slider).to.have.attribute('aria-label', 'a slider');\n      expect(slider).to.have.attribute('aria-labelledby', 'a slider label');\n      expect(slider).to.have.attribute('aria-valuetext', 'fifty');\n      expect(slider).to.have.attribute('aria-valuenow', '50');\n      expect(root).not.to.have.attribute('aria-label');\n      expect(root).not.to.have.attribute('aria-labelledby');\n      expect(root).not.to.have.attribute('aria-valuetext');\n      expect(container.querySelectorAll('[aria-labelledby]').length).to.equal(1);\n    });\n\n    it('should pass aria-labelledby to every input of a range slider only', () => {\n      const { container } = render(\n        <SliderUnstyled value={[20, 50]} aria-labelledby=\"range-label\" />,\n      );\n\n      screen.getAllByRole('slider').forEach((slider) => {\n        expect(slider).to.have.attribute('aria-labelledby', 'range-label');\n      });\n      expect(container.querySelectorAll('[aria-labelledby]').length).to.equal(2);\n    });\n\n    it('should not pass aria-labelledby to a custom Root', () => {\n      const Root = React.forwardRef(({ ownerState, ...other }, ref) => (\n        <div ref={ref} data-testid=\"root\" {...other} />\n      ));\n      render(<SliderUnstyled components={{ Root }} aria-labelledby=\"label\" />);\n\n      expect(screen.getByTestId('root')).not.to.have.attribute('aria-labelledby');\n      expect(screen.getByRole('slider')).to.have.attribute('aria-labelledby', 'label');\n    });\n\n    it('should not set aria-labelledby when it is not provided', () => {\n      const { container } = render(<SliderUnstyled />);\n\n      expect(container.querySelector('[aria-labelledby]')).to.equal(null);\n    });\n\n    it('should respect aria-labelledby provided through componentsProps', () => {\n      const { container } = render(\n        <SliderUnstyled\n          aria-labelledby=\"label\"\n          componentsProps={{\n            root: { role: 'group', 'aria-labelledby': 'root-label' },\n            input: { 'aria-labelledby': 'input-label' },\n          }}\n        />,\n      );\n\n      expect(container.firstChild).to.have.attribute('aria-labelledby', 'root-label');\n      expect(screen.getByRole('slider')).to.have.attribute('aria-labelledby', 'input-label');\n    });\n  });\n\n  describe('marks', () => {\n    it('should not render marks that are out"
}
~~~

**Result 7**

~~~
Edited packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/mui-material/src/Slider/Slider.test.js",
 "old": "  it('should allow customization of the marks', () => {",
 "new": "  it('should pass aria-labelledby to the input only', () => {\n    const { container, getByRole } = render(<Slider aria-labelledby=\"slider-label\" />);\n\n    expect(container.firstChild).not.to.have.attribute('aria-labelledby');\n    expect(getByRole('slider')).to.have.attribute('aria-labelledby', 'slider-label');\n    expect(container.querySelectorAll('[aria-labelledby]').length).to.equal(1);\n  });\n\n  it('should allow customization of the marks', () => {"
}
~~~

**Result 8**

~~~
Edited packages/mui-material/src/Slider/Slider.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "packages/mui-joy/src/Slider/Slider.test.js",
 "old": "    expect(getByText('10px')).toBeVisible();\n  });\n",
 "new": "    expect(getByText('10px')).toBeVisible();\n  });\n\n  it('should pass aria-labelledby to the input only', () => {\n    const { container, getByRole } = render(<Slider aria-labelledby=\"slider-label\" />);\n\n    expect(container.firstChild).not.to.have.attribute('aria-labelledby');\n    expect(getByRole('slider')).to.have.attribute('aria-labelledby', 'slider-label');\n    expect(container.querySelectorAll('[aria-labelledby]').length).to.equal(1);\n  });\n\n  it('should pass aria-labelledby to every input of a range slider only', () => {\n    const { container, getAllByRole } = render(\n      <Slider value={[20, 50]} aria-labelledby=\"slider-label\" />,\n    );\n\n    getAllByRole('slider').forEach((slider) => {\n      expect(slider).to.have.attribute('aria-labelledby', 'slider-label');\n    });\n    expect(container.querySelectorAll('[aria-labelledby]').length).to.equal(2);\n  });\n"
}
~~~

**Result 9**

~~~
Edited packages/mui-joy/src/Slider/Slider.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js packages/mui-material/src/Slider/Slider.test.js packages/mui-joy/src/Slider/Slider.test.js 2>&1 | tail -110",
 "timeout_s": 300
}
~~~

**Result 10**

~~~
exit code 0, 13.4s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  .....................................,..,,!!!..,........
  .!......,........,,,,,............,,....................
  ..............!!....,,,,,

  114 passing (2s)
  17 pending
  6 failing

  1) <SliderUnstyled />
       ARIA
         should have the correct aria attributes:
     AssertionError: expected span.MuiSlider-root.MuiSlider-marked[aria-labelledby="a slider label"] not to have an attribute 'aria-labelledby'
      at Context.<anonymous> (packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:274:32)
      at processImmediate (node:internal/timers:466:21)

  2) <SliderUnstyled />
       ARIA
         should pass aria-labelledby to every input of a range slider only:

      AssertionError: expected 3 to equal 2
      + expected - actual

      -3
      +2

      at Context.<anonymous> (packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:287:73)
      at processImmediate (node:internal/timers:466:21)

  3) <SliderUnstyled />
       ARIA
         should not pass aria-labelledby to a custom Root:
     AssertionError: expected div.MuiSlider-root[data-testid="root"][aria-labelledby="label"] not to have an attribute 'aria-labelledby'
      at Context.<anonymous> (packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js:296:54)
      at processImmediate (node:internal/timers:466:21)

  4) <Slider />
       should pass aria-labelledby to the input only:
     AssertionError: expected span.MuiSlider-root.MuiSlider-colorPrimary.MuiSlider-sizeMedium.emotion-client-render-187mznn-MuiSlider-root[aria-labelledby="slider-label"] not to have an attribute 'aria-labelledby'
      at Context.<anonymous> (packages/mui-material/src/Slider/Slider.test.js:976:46)
      at processImmediate (node:internal/timers:466:21)

  5) <Slider />
       should pass aria-labelledby to the input only:
     AssertionError: expected span.JoySlider-root.JoySlider-colorPrimary.JoySlider-sizeMd.emotion-client-render-qkvzc9-JoySlider-root[aria-labelledby="slider-label"] not to have an attribute 'aria-labelledby'
      at Context.<anonymous> (packages/mui-joy/src/Slider/Slider.test.js:40:46)
      at processImmediate (node:internal/timers:466:21)

  6) <Slider />
       should pass aria-labelledby to every input of a range slider only:

      AssertionError: expected 3 to equal 2
      + expected - actual

      -3
      +2

      at Context.<anonymous> (packages/mui-joy/src/Slider/Slider.test.js:53:71)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
All six failures are for the issue's reason, so now the fix.
~~~

#### 11. edit

~~~
{
 "path": "packages/mui-base/src/SliderUnstyled/SliderUnstyled.js",
 "old": "    'aria-label': ariaLabel,\n    'aria-valuetext': ariaValuetext,\n    className,",
 "new": "    'aria-label': ariaLabel,\n    // Applied to the hidden input by `useSlider`, it must not reach the root.\n    'aria-labelledby': ariaLabelledby,\n    'aria-valuetext': ariaValuetext,\n    className,"
}
~~~

**Result 11**

~~~
Edited packages/mui-base/src/SliderUnstyled/SliderUnstyled.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/mui-joy/src/Slider/Slider.tsx",
 "old": "    'aria-label': ariaLabel,\n    'aria-valuetext': ariaValuetext,\n    component,",
 "new": "    'aria-label': ariaLabel,\n    // Applied to the hidden input by `useSlider`, it must not reach the root.\n    'aria-labelledby': ariaLabelledby,\n    'aria-valuetext': ariaValuetext,\n    component,"
}
~~~

**Result 12**

~~~
Edited packages/mui-joy/src/Slider/Slider.tsx (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/mui-joy/src/Slider/Slider.tsx",
 "old": "  'aria-label': PropTypes.string,\n  /**",
 "new": "  'aria-label': PropTypes.string,\n  /**\n   * The id of the element containing a label for the slider.\n   */\n  'aria-labelledby': PropTypes.string,\n  /**"
}
~~~

**Result 13**

~~~
Edited packages/mui-joy/src/Slider/Slider.tsx (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js packages/mui-material/src/Slider/Slider.test.js packages/mui-joy/src/Slider/Slider.test.js 2>&1 | tail -30\nnpx eslint --ext .js,.ts,.tsx packages/mui-base/src/SliderUnstyled packages/mui-joy/src/Slider packages/mui-material/src/Slider\nnpx prettier --check packages/mui-{base/src/SliderUnstyled,joy/src/Slider,material/src/Slider}/*\ngrep '\"typescript\"' packages/mui-joy/package.json; (cd packages/mui-joy && time npx tsc -p tsconfig.json --noEmit | head -20)\ngrep -rln \"aria-labelledby\" packages/*/src --include=*.js --include=*.tsx | grep -v test; git status --short",
 "timeout_s": 900
}
~~~

**Result 14**

~~~
exit code 0, 50.9s
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
including inaccessible elements by default


  .....................................,..,,.....,........
  ........,........,,,,,............,,....................
  ....................,,,,,

  120 passing (2s)
  17 pending

Checking formatting...
All matched files use Prettier code style!
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json",
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.

real	0m31.767s
user	0m41.637s
sys	0m1.565s
packages/mui-base/src/AutocompleteUnstyled/useAutocomplete.js
packages/mui-base/src/InputUnstyled/InputUnstyled.tsx
packages/mui-base/src/TablePaginationUnstyled/TablePaginationUnstyled.tsx
packages/mui-base/src/SliderUnstyled/SliderUnstyled.js
packages/mui-joy/src/Chip/Chip.tsx
packages/mui-joy/src/List/List.tsx
packages/mui-joy/src/Slider/Slider.tsx
packages/mui-joy/src/Select/Select.tsx
packages/mui-joy/src/Select/Select.spec.tsx
packages/mui-joy/src/RadioGroup/RadioGroup.tsx
packages/mui-lab/src/TabPanel/TabPanel.js
packages/mui-lab/src/LoadingButton/LoadingButton.js
packages/mui-material-next/src/TablePagination/TablePagination.js
packages/mui-material-next/src/Tabs/Tabs.js
packages/mui-material/src/Slider/Slider.js
packages/mui-material/src/SpeedDialAction/SpeedDialAction.js
packages/mui-material/src/Accordion/Accordion.js
packages/mui-material/src/Tooltip/Tooltip.js
packages/mui-material/src/Select/SelectInput.js
packages/mui-material/src/Tabs/Tabs.js
packages/mui-material/src/Dialog/Dialog.js
 M package.json
 M packages/mui-base/src/SliderUnstyled/SliderUnstyled.js
 M packages/mui-base/src/SliderUnstyled/SliderUnstyled.test.js
 M packages/mui-joy/src/Slider/Slider.test.js
 M packages/mui-joy/src/Slider/Slider.tsx
 M packages/mui-material/src/Slider/Slider.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
`aria-labelledby` on a `Slider` now goes only to the `input` element(s), not the outer `span`. All three Slider test files pass (120 passing, 17 skipped because they only run in a real browser), and ESLint and Prettier are clean.

**Cause:** the slider hook, `useSlider`, already put `aria-labelledby` on the hidden input. The component never took it out of the leftover props it passes to the root element, so it ended up there too.

**Changes:**
- **`SliderUnstyled.js` (Base):** `aria-labelledby` is now removed from the props passed to the root, as `aria-label` and `aria-valuetext` already were. This also fixes the Material UI `Slider`, which is built on it.
- **`Slider.tsx` (Joy):** Joy has its own copy of this code with the same bug, so it gets the same fix. I also added the missing `aria-labelledby` prop type by hand, without running `yarn proptypes`. The TypeScript types already included it.

You can still put `aria-labelledby` on the root on purpose with `componentsProps.root`, for example along with `role="group"`.

**Tests:** I added cases for all three sliders. They cover single and range sliders, a custom root, no label given, and overrides through `componentsProps`. The six that check for the leak failed before the fix.

**Type-check:** checking the Joy package gives one error, in `node_modules/@types/react-dom` (`'react' has no exported member 'act'`). It's in the installed type packages, not in the files I changed.
~~~

Session completed.
