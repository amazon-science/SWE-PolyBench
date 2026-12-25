# mui__material-ui-19257

Local evaluation result: resolved.

Submitted patch SHA-256: `1effa0aed5b9543c30a620971ba5d7f48545c8d66d795b208fd5080baa7dc5b7`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.js; ls packages/material-ui-lab/src/Autocomplete; grep -n '"test\|"docs:api\|"typescript' package.json packages/material-ui-lab/package.json
~~~

**Result 1**

~~~
exit code 0, 0.3s
05c90044e [core] Fix TypographyStyle not allowing media queries and allowing unsafe undefined access (#19269)
020b7469d [docs] Improve EnhancedTable.tsx demo  (#19266)
985cc8b5c [docs] Fix link in switches.md (#19256)
import React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { withStyles } from '@material-ui/core/styles';
import Popper from '@material-ui/core/Popper';
import ListSubheader from '@material-ui/core/ListSubheader';
import Paper from '@material-ui/core/Paper';
import IconButton from '@material-ui/core/IconButton';
import Chip from '@material-ui/core/Chip';
import CloseIcon from '../internal/svg-icons/Close';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
import useAutocomplete, { createFilterOptions } from '../useAutocomplete';

export { createFilterOptions };

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    '&:hover $clearIndicatorDirty, &$focused $clearIndicatorDirty': {
      visibility: 'visible',
    },
  },
  /* Pseudo-class applied to the root element if focused. */
  focused: {},
  /* Styles applied to the tag elements, e.g. the chips. */
  tag: {
    margin: 3,
    maxWidth: 'calc(100% - 6px)',
  },
  /* Styles applied to the tag elements, e.g. the chips if `size="small"`. */
  tagSizeSmall: {
    margin: 2,
    maxWidth: 'calc(100% - 4px)',
  },
  /* Styles applied to the Input element. */
  inputRoot: {
    flexWrap: 'wrap',
    paddingRight: 62,
    '& $input': {
      width: 0,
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
        padding: '4px 4px 5px',
      },
      '& $input:first-child': {
        padding: '3px 0 6px',
      },
    },
    '&[class*="MuiOutlinedInput-root"]': {
      padding: 9,
      paddingRight: 62,
      '& $input': {
        padding: '9.5px 4px',
      },
      '& $input:first-child': {
        paddingLeft: 6,
      },
      '& $endAdornment': {
        right: 7,
      },
    },
    '&[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]': {
      padding: 6,
      paddingRight: 62,
      '& $input': {
        padding: '4.5px 4px',
      },
    },
    '&[class*="MuiFilledInput-root"]': {
      paddingTop: 19,
      paddingLeft: 8,
      '& $input': {
        padding: '9px 4px',
      },
      '& $endAdornment': {
        right: 7,
      },
    },
    '&[class*="MuiFilledInput-root"][class*="MuiFilledInput-marginDense"]': {
      paddingBottom: 1,
      '& $input': {
        padding: '4.5px 4px',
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
  /* Styles applied to the clear indictator. */
  clearIndicator: {
    marginRight: -2,
    padding: 4,
    color: theme.palette.action.active,
    visibility: 'hidden',
  },
  /* Styles applied to the clear indictator if the input is dirty. */
  clearIndicatorDirty: {},
  /* Styles applied to the popup indictator. */
  popupIndicator: {
    padding: 2,
    marginRight: -2,
    color: theme.palette.action.active,
  },
  /* Styles applied to the popup indictator if the popup is open. */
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
    '& > ul': {
      maxHeight: '40vh',
      overflow: 'auto',
    },
  },
  /* Styles applied to the `listbox` component. */
  listbox: {
    listStyle: 'none',
    margin: 0,
    padding: '8px 0px',
    position: 'relative',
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
    '&[aria-disabled="true"]': {
      opacity: 0.5,
      pointerEvents: 'none',
    },
    '&:active': {
      backgroundColor: theme.palette.action.selected,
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
    autoSelect
...[7031 characters omitted]...
in the textbox.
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
   * a different option or changes the character string in the input.
   */
  autoSelect: PropTypes.bool,
  /**
   * Control if the input should be blurred when an option is selected:
   *
   * - `false` the input is not blurred.
   * - `true` the input is always blurred.
   * - `touch` the input is blurred after a touch event.
   * - `mouse` the input is blurred after a mouse event.
   */
  blurOnSelect: PropTypes.oneOfType([PropTypes.oneOf(['mouse', 'touch']), PropTypes.bool]),
  /**
   * Props applied to the [`Chip`](/api/chip/) element.
   */
  ChipProps: PropTypes.object,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * If `true`, clear all values when the user presses escape and the popup is closed.
   */
  clearOnEscape: PropTypes.bool,
  /**
   * Override the default text for the *clear* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  clearText: PropTypes.string,
  /**
   * The icon to display in place of the default close icon.
   */
  closeIcon: PropTypes.node,
  /**
   * Override the default text for the *close popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  closeText: PropTypes.string,
  /**
   * If `true`, the popup will ignore the blur event if the input if filled.
   * You can inspect the popup markup with your browser tools.
   * Consider this option when you need to customize the component.
   */
  debug: PropTypes.bool,
  /**
   * The default input value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.oneOfType([PropTypes.any, PropTypes.array]),
  /**
   * If `true`, the input can't be cleared.
   */
  disableClearable: PropTypes.bool,
  /**
   * If `true`, the popup won't close when a value is selected.
   */
  disableCloseOnSelect: PropTypes.bool,
  /**
   * If `true`, the input will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the list box in the popup will not wrap focus.
   */
  disableListWrap: PropTypes.bool,
  /**
   * If `true`, the popup won't open on input focus.
   */
  disableOpenOnFocus: PropTypes.bool,
  /**
   * Disable the portal behavior.
   * The children stay within it's parent DOM hierarchy.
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
   */
  filterSelectedOptions: PropTypes.bool,
  /**
   * Force the visibility display of the popup icon.
   */
  forcePopupIcon: PropTypes.oneOfType([PropTypes.oneOf(['auto']), PropTypes.bool]),
  /**
   * If `true`, the Autocomplete is free solo, meaning that the user input is not bound to provided options.
   */
  freeSolo: PropTypes.bool,
  /**
   * Used to determine the disabled state for a given option.
   */
  getOptionDisabled: PropTypes.func,
  /**
   * Used to determine the string value for a given option.
   * It's used to fill the input (and the list box options if `renderOption` is not provided).
   */
  getOptionLabel: PropTypes.func,
  /**
   * Used to determine if an option is selected.
   * Uses strict equality by default.
   */
  getOptionSelected: PropTypes.func,
  /**
   * If provided, the options will be grouped under the returned string.
   * The groupBy value is also used as the text for group headings when `renderGroup` is not provided.
   *
   * @param {T} options The option to group.
   * @returns {string}
   */
  groupBy: PropTypes.func,
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * If `true`, the highlight can move to the input.
   */
  includeInputInList: PropTypes.bool,
  /**
   * The input value.
   */
  inputValue: PropTypes.string,
  /**
   * The component used to render the listbox.
   */
  ListboxComponent: PropTypes.elementType,
  /**
   * Props applied to the Listbox element.
   */
  ListboxProps: PropTypes.object,
  /**
   * If `true`, the component is in a loading state.
   */
  loading: PropTypes.bool,
  /**
   * Text to display when in a loading state.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  loadingText: PropTypes.node,
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * Text to display when there are no options.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  noOptionsText: PropTypes.node,
  /**
   * Callback fired when the value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {T} value
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the popup requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the input value changes.
   *
   * @param {object} event The event source of the callback.
   * @param {string} value The new value of the text input.
   * @param {string} reason Can be: "input" (user input), "reset" (programmatic change), `"clear"`.
   */
  onInputChange: PropTypes.func,
  /**
   * Callback fired when the popup requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control the popup` open state.
   */
  open: PropTypes.bool,
  /**
   * Override the default text for the *open popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  openText: PropTypes.string,
  /**
   * Array of options.
   */
  options: PropTypes.array,
  /**
   * The component used to render the body of the popup.
   */
  PaperComponent: PropTypes.elementType,
  /**
   * The component used to position the popup.
   */
  PopperComponent: PropTypes.elementType,
  /**
   * The icon to display in place of the default popup icon.
   */
  popupIcon: PropTypes.node,
  /**
   * Render the group.
   *
   * @param {any} option The group to render.
   * @returns {ReactNode}
   */
  renderGroup: PropTypes.func,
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
   * @returns {ReactNode}
   */
  renderTags: PropTypes.func,
  /**
   * The size of the autocomplete.
   */
  size: PropTypes.oneOf(['medium', 'small']),
  /**
   * The value of the autocomplete.
   *
   * The value must have reference equality with the option in order to be selected.
   * You can customize the equality behavior with the `getOptionSelected` prop.
   */
  value: PropTypes.oneOfType([PropTypes.any, PropTypes.array]),
};

export default withStyles(styles, { name: 'MuiAutocomplete' })(Autocomplete);
Autocomplete.d.ts
Autocomplete.js
Autocomplete.test.js
index.d.ts
index.js
package.json:9:    "docs:api": "rimraf ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api && cross-env BABEL_ENV=test babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api",
package.json:34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
package.json:35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
package.json:36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
package.json:37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
package.json:38:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
package.json:39:    "test:umd": "node packages/material-ui/test/umd/run.js",
package.json:40:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
package.json:41:    "test:watch": "yarn test:unit --watch",
package.json:42:    "typescript": "lerna run typescript --parallel"
package.json:137:    "typescript": "3.2.4",
package.json:138:    "typescript-to-proptypes": "^1.4.0",
packages/material-ui-lab/package.json:33:    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-lab/**/*.test.js' --exclude '**/node_modules/**'",
packages/material-ui-lab/package.json:34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; sed -n '/## CSS/,$p' docs/pages/api/autocomplete.md; grep -rn "hasPopupIcon\|hasClearIcon\|MuiAutocomplete" --include=*.js --include=*.ts --include=*.tsx --include=*.md packages docs -l | grep -v node_modules
~~~

**Result 2**

~~~
exit code 0, 0.4s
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

  it('should trigger a form expectedly', () => {
    const handleSubmit = spy();
    const { setProps } = render(
      <Autocomplete
        options={['one', 'two']}
        onKeyDown={event => {
          if (!event.defaultPrevented && event.key === 'Enter') {
            handleSubmit();
          }
        }}
        renderInput={props2 => <TextField {...props2} autoFocus />}
      />,
    );
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(1);

    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(1);
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(2);

    setProps({ key: 'test-2', multiple: true, freeSolo: true });
    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(2);
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(3);

    setProps({ key: 'test-3', freeSolo: true });
    fireEvent.change(document.activeElement, { target: { value: 'o' } });
    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    expect(handleSubmit.callCount).to.equal(4);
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
      expect(buttons[0]).to.
...[23508 characters omitted]...
hip-root"]')).to.have.length(3);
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

  describe('prop: groupBy', () => {
    it('correctly groups options and preserves option order in each group', () => {
      const data = [
        { group: 1, value: 'A' },
        { group: 2, value: 'D' },
        { group: 2, value: 'E' },
        { group: 1, value: 'B' },
        { group: 3, value: 'G' },
        { group: 2, value: 'F' },
        { group: 1, value: 'C' },
      ];
      const { getAllByRole } = render(
        <Autocomplete
          options={data}
          getOptionLabel={option => option.value}
          renderInput={params => <TextField {...params} autoFocus />}
          open
          groupBy={option => option.group}
        />,
      );

      const options = getAllByRole('option').map(el => el.textContent);
      expect(options).to.have.length(7);
      expect(options).to.deep.equal(['A', 'B', 'C', 'D', 'E', 'F', 'G']);
    });
  });
});
## CSS

- Style sheet name: `MuiAutocomplete`.
- Style sheet details:

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiAutocomplete-root</span> | Styles applied to the root element.
| <span class="prop-name">focused</span> | <span class="prop-name">.Mui-focused</span> | Pseudo-class applied to the root element if focused.
| <span class="prop-name">tag</span> | <span class="prop-name">.MuiAutocomplete-tag</span> | Styles applied to the tag elements, e.g. the chips.
| <span class="prop-name">tagSizeSmall</span> | <span class="prop-name">.MuiAutocomplete-tagSizeSmall</span> | Styles applied to the tag elements, e.g. the chips if `size="small"`.
| <span class="prop-name">inputRoot</span> | <span class="prop-name">.MuiAutocomplete-inputRoot</span> | Styles applied to the Input element.
| <span class="prop-name">input</span> | <span class="prop-name">.MuiAutocomplete-input</span> | Styles applied to the input element.
| <span class="prop-name">inputFocused</span> | <span class="prop-name">.MuiAutocomplete-inputFocused</span> | Styles applied to the input element if tag focused.
| <span class="prop-name">endAdornment</span> | <span class="prop-name">.MuiAutocomplete-endAdornment</span> | Styles applied to the endAdornment element.
| <span class="prop-name">clearIndicator</span> | <span class="prop-name">.MuiAutocomplete-clearIndicator</span> | Styles applied to the clear indictator.
| <span class="prop-name">clearIndicatorDirty</span> | <span class="prop-name">.MuiAutocomplete-clearIndicatorDirty</span> | Styles applied to the clear indictator if the input is dirty.
| <span class="prop-name">popupIndicator</span> | <span class="prop-name">.MuiAutocomplete-popupIndicator</span> | Styles applied to the popup indictator.
| <span class="prop-name">popupIndicatorOpen</span> | <span class="prop-name">.MuiAutocomplete-popupIndicatorOpen</span> | Styles applied to the popup indictator if the popup is open.
| <span class="prop-name">popper</span> | <span class="prop-name">.MuiAutocomplete-popper</span> | Styles applied to the popper element.
| <span class="prop-name">popperDisablePortal</span> | <span class="prop-name">.MuiAutocomplete-popperDisablePortal</span> | Styles applied to the popper element if `disablePortal={true}`.
| <span class="prop-name">paper</span> | <span class="prop-name">.MuiAutocomplete-paper</span> | Styles applied to the `Paper` component.
| <span class="prop-name">listbox</span> | <span class="prop-name">.MuiAutocomplete-listbox</span> | Styles applied to the `listbox` component.
| <span class="prop-name">loading</span> | <span class="prop-name">.MuiAutocomplete-loading</span> | Styles applied to the loading wrapper.
| <span class="prop-name">noOptions</span> | <span class="prop-name">.MuiAutocomplete-noOptions</span> | Styles applied to the no option wrapper.
| <span class="prop-name">option</span> | <span class="prop-name">.MuiAutocomplete-option</span> | Styles applied to the option elements.
| <span class="prop-name">groupLabel</span> | <span class="prop-name">.MuiAutocomplete-groupLabel</span> | Styles applied to the group's label elements.
| <span class="prop-name">groupUl</span> | <span class="prop-name">.MuiAutocomplete-groupUl</span> | Styles applied to the group's ul elements.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui-lab/src/Autocomplete/Autocomplete.js) for more detail.

## Demos

- [Autocomplete](/components/autocomplete/)

packages/material-ui-lab/src/Autocomplete/Autocomplete.js
packages/material-ui/src/locale/index.js
docs/pages/api/autocomplete.md

~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -15 -- packages/material-ui-lab/src/Autocomplete; cat packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts | head -80; grep -n "padding" packages/material-ui/src/{InputBase/InputBase,FilledInput/FilledInput,OutlinedInput/OutlinedInput,Input/Input}.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
e4f33b7c1 [Autocomplete] Don't delete tag if exists (in freesolo mode) (#19215)
2a872f81d [Autocomplete] Improve typings (#18854)
5757d97b4 [core] Warn when defaultValue changes (#19070)
1974edd6b [Autocomplete] Fix option grouping (#19121)
baab8d577 [Autocomplete] Fix form submit with freeSolo and multiple (#19072)
a07f18029 [Autocomplete] Fix disabled + multiple combination support (#19041)
c76876cf0 [core] Batch small changes (#19016)
f3218f20e [Autocomplete] Fix option height border-box (#19000)
6ad77f048 [Autocomplete] Zero (0) integer key display throws (#18994)
f57707d1c [core] Batch small changes (#18961)
bf4234047 [Autocomplete] Support `ChipProps` prop (#18917)
e40082e6f [Autocomplete] Pass ListboxProps (#18916)
c5f1b4887 [Autocomplete] Call onInputChange before onChange (#18897)
6ced01417 [Autocomplete] Add ListboxProps prop (#18887)
162515b50 [Autocomplete] Add forcePopupIcon prop (#18886)
import * as React from 'react';
import { StandardProps } from '@material-ui/core';
import { PopperProps } from '@material-ui/core/Popper';
import {
  UseAutocompleteCommonProps,
  createFilterOptions,
  UseAutocompleteProps,
} from '../useAutocomplete';

export { createFilterOptions };

export interface RenderOptionState {
  inputValue: string;
  selected: boolean;
}

export type GetTagProps = ({ index }: { index: number }) => {};

export interface RenderGroupParams {
  key: string;
  children: React.ReactNode;
}

export interface RenderInputParams {
  id: string;
  disabled: boolean;
  InputLabelProps: object;
  InputProps: {
    ref: React.Ref<any>;
    className: string;
    startAdornment: React.ReactNode;
    endAdornment: React.ReactNode;
  };
  inputProps: object;
}

export interface AutocompleteProps<T>
  extends UseAutocompleteCommonProps<T>,
    StandardProps<
      React.HTMLAttributes<HTMLDivElement>,
      AutocompleteClassKey,
      'defaultValue' | 'onChange' | 'children'
    > {
  /**
   * Props applied to the [`Chip`](/api/chip/) element.
   */
  ChipProps?: object;
  /**
   * The icon to display in place of the default close icon.
   */
  closeIcon?: React.ReactNode;
  /**
   * Override the default text for the *clear* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  clearText?: string;
  /**
   * Override the default text for the *close popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  closeText?: string;
  /**
   * If `true`, the input will be disabled.
   */
  disabled?: boolean;
  /**
   * Disable the portal behavior.
   * The children stay within it's parent DOM hierarchy.
   */
  disablePortal?: boolean;
  /**
   * Force the visibility display of the popup icon.
   */
  forcePopupIcon?: true | false | 'auto';
  /**
   * The component used to render the listbox.
   */
  ListboxComponent?: React.ComponentType<React.HTMLAttributes<HTMLElement>>;
packages/material-ui/src/InputBase/InputBase.js:38:      boxSizing: 'border-box', // Prevent padding issue with fullWidth.
packages/material-ui/src/InputBase/InputBase.js:64:      padding: `${8 - 2}px 0 ${8 - 1}px`,
packages/material-ui/src/InputBase/InputBase.js:66:        paddingTop: 4 - 1,
packages/material-ui/src/InputBase/InputBase.js:79:      padding: `${8 - 2}px 0 ${8 - 1}px`,
packages/material-ui/src/InputBase/InputBase.js:103:        // Remove the padding when type=search.
packages/material-ui/src/InputBase/InputBase.js:133:      paddingTop: 4 - 1,
packages/material-ui/src/InputBase/InputBase.js:139:      padding: 0,
packages/material-ui/src/FilledInput/FilledInput.js:94:      paddingLeft: 12,
packages/material-ui/src/FilledInput/FilledInput.js:98:      paddingRight: 12,
packages/material-ui/src/FilledInput/FilledInput.js:106:      padding: '27px 12px 10px',
packages/material-ui/src/FilledInput/FilledInput.js:108:        paddingTop: 23,
packages/material-ui/src/FilledInput/FilledInput.js:109:        paddingBottom: 6,
packages/material-ui/src/FilledInput/FilledInput.js:114:      padding: '27px 12px 10px',
packages/material-ui/src/FilledInput/FilledInput.js:124:      paddingTop: 23,
packages/material-ui/src/FilledInput/FilledInput.js:125:      paddingBottom: 6,
packages/material-ui/src/FilledInput/FilledInput.js:129:      paddingTop: 18,
packages/material-ui/src/FilledInput/FilledInput.js:130:      paddingBottom: 19,
packages/material-ui/src/FilledInput/FilledInput.js:132:        paddingTop: 10,
packages/material-ui/src/FilledInput/FilledInput.js:133:        paddingBottom: 11,
packages/material-ui/src/FilledInput/FilledInput.js:138:      padding: 0,
packages/material-ui/src/FilledInput/FilledInput.js:142:      paddingLeft: 0,
packages/material-ui/src/FilledInput/FilledInput.js:146:      paddingRight: 0,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:50:      paddingLeft: 14,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:54:      paddingRight: 14,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:62:      padding: '18.5px 14px',
packages/material-ui/src/OutlinedInput/OutlinedInput.js:64:        paddingTop: 10.5,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:65:        paddingBottom: 10.5,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:74:      padding: '18.5px 14px',
packages/material-ui/src/OutlinedInput/OutlinedInput.js:83:      paddingTop: 10.5,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:84:      paddingBottom: 10.5,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:88:      padding: 0,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:92:      paddingLeft: 0,
packages/material-ui/src/OutlinedInput/OutlinedInput.js:96:      paddingRight: 0,

~~~

#### 4. bash

~~~
cd /testbed; F=packages/material-ui-lab/src/Autocomplete/Autocomplete.js; S=$(grep -n "^const Autocomplete = " $F | cut -d: -f1); E=$(grep -n "^Autocomplete.propTypes" $F | cut -d: -f1); sed -n "${S},${E}p" $F
~~~

**Result 4**

~~~
exit code 0, 0.2s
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
    clearOnEscape = false,
    clearText = 'Clear',
    closeIcon = <CloseIcon fontSize="small" />,
    closeText = 'Close',
    debug = false,
    defaultValue,
    disableClearable = false,
    disableCloseOnSelect = false,
    disabled = false,
    disableListWrap = false,
    disableOpenOnFocus = false,
    disablePortal = false,
    filterOptions,
    filterSelectedOptions = false,
    forcePopupIcon = 'auto',
    freeSolo = false,
    getOptionDisabled,
    getOptionLabel = x => x,
    getOptionSelected,
    groupBy,
    id: idProp,
    includeInputInList = false,
    inputValue: inputValueProp,
    ListboxComponent = 'ul',
    ListboxProps,
    loading = false,
    loadingText = 'Loading…',
    multiple = false,
    noOptionsText = 'No options',
    onChange,
    onClose,
    onInputChange,
    onOpen,
    open,
    openText = 'Open',
    options = [],
    PaperComponent = Paper,
    PopperComponent: PopperComponentProp = Popper,
    popupIcon = <ArrowDropDownIcon />,
    renderGroup: renderGroupProp,
    renderInput,
    renderOption: renderOptionProp,
    renderTags,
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
    const getCustomizedTagProps = params => ({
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

  const defaultRenderGroup = params => (
    <li key={params.key}>
      <ListSubheader className={classes.groupLabel} component="div">
        {params.key}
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

  return (
    <React.Fragment>
      <div
        ref={ref}
        className={clsx(
          classes.root,
          {
            [classes.focused]: focused,
          },
          className,
        )}
        {...getRootProps(other)}
      >
        {renderInput({
          id,
          disabled,
          size: size === 'small' ? 'small' : undefined,
          InputLabelProps: getInputLabelProps(),
          InputProps: {
            ref: setAnchorEl,
            className: classes.inputRoot,
            startAdornment,
            endAdornment: (
              <div className={classes.endAdornment}>
                {disableClearable || disabled ? null : (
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
                )}

                {(!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false ? (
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

~~~

#### 5. bash

~~~
cd /testbed; sed -n '80,$p' packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts; grep -n "describe(\|  it(\|specify(" packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js; grep -n "dirty" packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js
~~~

**Result 5**

~~~
exit code 0, 0.2s
  ListboxComponent?: React.ComponentType<React.HTMLAttributes<HTMLElement>>;
  /**
   * Props applied to the Listbox element.
   */
  ListboxProps?: object;
  /**
   * If `true`, the component is in a loading state.
   */
  loading?: boolean;
  /**
   * Text to display when in a loading state.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  loadingText?: React.ReactNode;
  /**
   * Text to display when there are no options.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  noOptionsText?: React.ReactNode;
  /**
   * Override the default text for the *open popup* icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  openText?: string;
  /**
   * The component used to render the body of the popup.
   */
  PaperComponent?: React.ComponentType<React.HTMLAttributes<HTMLElement>>;
  /**
   * The component used to position the popup.
   */
  PopperComponent?: React.ComponentType<PopperProps>;
  /**
   * The icon to display in place of the default popup icon.
   */
  popupIcon?: React.ReactNode;
  /**
   * Render the group.
   *
   * @param {any} option The group to render.
   * @returns {ReactNode}
   */
  renderGroup?: (params: RenderGroupParams) => React.ReactNode;
  /**
   * Render the input.
   *
   * @param {object} params
   * @returns {ReactNode}
   */
  renderInput: (params: RenderInputParams) => React.ReactNode;
  /**
   * Render the option, use `getOptionLabel` by default.
   *
   * @param {T} option The option to render.
   * @param {object} state The state of the component.
   * @returns {ReactNode}
   */
  renderOption?: (option: T, state: RenderOptionState) => React.ReactNode;
  /**
   * Render the selected value.
   *
   * @param {T[]} value The `value` provided to the component.
   * @param {function} getTagProps A tag props getter.
   * @returns {ReactNode}
   */
  renderTags?: (value: T[], getTagProps: GetTagProps) => React.ReactNode;
  /**
   * The size of the autocomplete.
   */
  size?: 'small' | 'medium';
}

export type AutocompleteClassKey =
  | 'root'
  | 'focused'
  | 'tag'
  | 'tagSizeSmall'
  | 'inputRoot'
  | 'input'
  | 'inputFocused'
  | 'endAdornment'
  | 'clearIndicator'
  | 'clearIndicatorDirty'
  | 'popupIndicator'
  | 'popupIndicatorOpen'
  | 'popper'
  | 'popperDisablePortal'
  | 'paper'
  | 'listbox'
  | 'loading'
  | 'noOptions'
  | 'option'
  | 'groupLabel'
  | 'groupUl';

export default function Autocomplete<T>(
  props: AutocompleteProps<T> & UseAutocompleteProps<T>,
): JSX.Element;
11:describe('<Autocomplete />', () => {
30:  describe('combobox', () => {
31:    it('should clear the input when blur', () => {
44:  describe('multiple', () => {
45:    it('should not crash', () => {
55:    it('should remove the last option', () => {
72:    it('navigates between different tags', () => {
95:  it('should trigger a form expectedly', () => {
131:  describe('WAI-ARIA conforming markup', () => {
132:    specify('when closed', () => {
167:    specify('when open', () => {
208:    it('should add and remove aria-activedescendant', () => {
231:  describe('when popup closed', () => {
232:    it('opens when the textbox is focused', () => {
244:    it('does not open on clear', () => {
266:      it(`opens on ${key} when focus is on the textbox without moving focus`, () => {
284:    it('does not clear the textbox on Escape', () => {
302:  describe('when popup open', () => {
303:    it('closes the popup if Escape is pressed ', () => {
319:    it('moves focus to the first option on ArrowDown', () => {
335:    it('moves focus to the last option on ArrowUp', () => {
353:  describe('prop: disableOpenOnFocus', () => {
354:    it('disables open on input focus', () => {
387:  describe('wrapping behavior', () => {
388:    it('wraps around when navigating the list by default', () => {
406:    it('selects the first item if on the last item and pressing up by default', () => {
424:    describe('prop: inlcudeInputInList', () => {
425:      it('considers the textbox the predessor of the first option when pressing Up', () => {
440:      it('considers the textbox the successor of the last option when pressing Down', () => {
456:    describe('prop: disableListWrap', () => {
457:      it('keeps focus on the first item if focus is on the first item and pressing Up', () => {
475:      it('focuses the last item when pressing Up when no option is active', () => {
495:      it('keeps focus on the last item if focus is on the last item and pressing Down', () => {
517:    describe('prop: disabled', () => {
518:      it('should disable the input', () => {
529:      it('should disable the popup button', () => {
540:      it('should not render the clear button', () => {
553:  describe('warnings', () => {
562:    it('warn if getOptionLabel do not return a string', () => {
584:  describe('prop: options', () => {
585:    it('should keep focus on selected option and not reset to top option when options updated', () => {
611:    it('should not select undefined ', () => {
631:  describe('enter', () => {
632:    it('select a single value when enter is pressed', () => {
649:    it('select multiple value when enter is pressed', () => {
670:  describe('prop: autoComplete', () => {
671:    it('add a completion string', () => {
692:  describe('click input', () => {
693:    it('toggles if empty', () => {
706:    it('selects all the first time', () => {
721:  describe('controlled', () => {
722:    it('controls the input value', () => {
748:    it('should fire the input change event before the change event', () => {
765:  describe('prop: filterOptions', () => {
766:    it('should ignore object keys by default', () => {
797:  describe('prop: freeSolo', () => {
798:    it('pressing twice enter should not call onChange listener twice', () => {
818:    it('should not delete exiting tag when try to add it twice', () => {
840:  describe('prop: onInputChange', () => {
841:    it('provides a reason on input change', () => {
858:    it('provides a reason on select reset', () => {
877:  describe('prop: blurOnSelect', () => {
878:    it('[blurOnSelect=true] should blur the input when clicking or touching options', () => {
903:    it('[blurOnSelect="touch"] should only blur the input when an option is touched', () => {
926:    it('[blurOnSelect="mouse"] should only blur the input when an option is clicked', () => {
950:  describe('prop: getOptionLabel', () => {
951:    it('is considered for falsy values when filtering the the list of options', () => {
965:    it('is not considered for nullish values when filtering the list of options', () => {
980:  describe('prop: groupBy', () => {
981:    it('correctly groups options and preserves option order in each group', () => {
761:  let dirty = freeSolo && inputValue.length > 0;
762:  dirty = dirty || (multiple ? value.length > 0 : value !== null);
874:    dirty,

~~~

#### 6. bash

~~~
cd /testbed; grep -rn "getComputedStyle\|toHaveInlineStyle\|jsdom/.test" packages/material-ui*/src --include=*.test.js | head -15; grep -rln "inputRoot\|paddingRight: 62\|forcePopupIcon" docs/src packages/*/src; sed -n 25,75p packages/material-ui/src/FilledInput/FilledInput.js; git log -3 --format=%h -S"62" -- packages/material-ui-lab/src/Autocomplete/Autocomplete.js; sed -n 15,55p packages/material-ui/src/IconButton/IconButton.js
~~~

**Result 6**

~~~
exit code 0, 0.4s
packages/material-ui-lab/src/ToggleButton/ToggleButton.test.js:120:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui-styles/src/StylesProvider/StylesProvider.test.js:67:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassNameHash.test.js:235:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui-styles/src/createGenerateClassName/createGenerateClassName.test.js:112:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:35:    if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:39:    const getComputedStyleStub = {};
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:41:    function setLayout(wrapper, { getComputedStyle, scrollHeight, lineHeight }) {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:51:      getComputedStyleStub[input] = getComputedStyle;
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:61:      stub(window, 'getComputedStyle').value(node => getComputedStyleStub[node] || {});
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:86:          getComputedStyle: {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:107:        getComputedStyle: {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:127:        getComputedStyle: {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:143:        getComputedStyle: {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:160:        getComputedStyle: {
packages/material-ui/src/TextareaAutosize/TextareaAutosize.test.js:176:        getComputedStyle: {
docs/src/modules/components/AppSearch.js
docs/src/pages/components/app-bar/PrimarySearchAppBar.tsx
docs/src/pages/components/app-bar/PrimarySearchAppBar.js
docs/src/pages/components/app-bar/SearchAppBar.js
docs/src/pages/components/app-bar/SearchAppBar.tsx
packages/material-ui-lab/src/Autocomplete/Autocomplete.js
packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
        backgroundColor: light ? 'rgba(0, 0, 0, 0.13)' : 'rgba(255, 255, 255, 0.13)',
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor,
        },
      },
      '&$focused': {
        backgroundColor: light ? 'rgba(0, 0, 0, 0.09)' : 'rgba(255, 255, 255, 0.09)',
      },
      '&$disabled': {
        backgroundColor: light ? 'rgba(0, 0, 0, 0.12)' : 'rgba(255, 255, 255, 0.12)',
      },
    },
    /* Styles applied to the root element if color secondary. */
    colorSecondary: {
      '&$underline:after': {
        borderBottomColor: theme.palette.secondary.main,
      },
    },
    /* Styles applied to the root element if `disableUnderline={false}`. */
    underline: {
      '&:after': {
        borderBottom: `2px solid ${theme.palette.primary.main}`,
        left: 0,
        bottom: 0,
        // Doing the other way around crash on IE 11 "''" https://github.com/cssinjs/jss/issues/242
        content: '""',
        position: 'absolute',
        right: 0,
        transform: 'scaleX(0)',
        transition: theme.transitions.create('transform', {
          duration: theme.transitions.duration.shorter,
          easing: theme.transitions.easing.easeOut,
        }),
        pointerEvents: 'none', // Transparent to the hover style.
      },
      '&$focused:after': {
        transform: 'scaleX(1)',
      },
      '&$error:after': {
        borderBottomColor: theme.palette.error.main,
        transform: 'scaleX(1)', // error is always underlined in red
      },
      '&:before': {
        borderBottom: `1px solid ${bottomLineColor}`,
        left: 0,
        bottom: 0,
        // Doing the other way around crash on IE 11 "''" https://github.com/cssinjs/jss/issues/242
        content: '"\\00a0"',
        position: 'absolute',
        right: 0,
78a042432
f6a9ea17d
    fontSize: theme.typography.pxToRem(24),
    padding: 12,
    borderRadius: '50%',
    overflow: 'visible', // Explicitly set the default value to solve a bug on IE 11.
    color: theme.palette.action.active,
    transition: theme.transitions.create('background-color', {
      duration: theme.transitions.duration.shortest,
    }),
    '&:hover': {
      backgroundColor: fade(theme.palette.action.active, theme.palette.action.hoverOpacity),
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
    '&$disabled': {
      backgroundColor: 'transparent',
      color: theme.palette.action.disabled,
    },
  },
  /* Styles applied to the root element if `edge="start"`. */
  edgeStart: {
    marginLeft: -12,
    '$sizeSmall&': {
      marginLeft: -3,
    },
  },
  /* Styles applied to the root element if `edge="end"`. */
  edgeEnd: {
    marginRight: -12,
    '$sizeSmall&': {
      marginRight: -3,
    },
  },
  /* Styles applied to the root element if `color="inherit"`. */
  colorInherit: {
    color: 'inherit',
  },
  /* Styles applied to the root element if `color="primary"`. */
  colorPrimary: {
    color: theme.palette.primary.main,

~~~

**Assistant**

~~~
Both icons take 26px each, but the 62px padding is applied unconditionally. I'm writing the tests before changing the source.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "  describe('multiple', () => {\n    it('should not crash', () => {",
 "new": "  describe('icons', () => {\n    // [description, props, has clear icon, has popup icon]\n    [\n      ['by default', {}, true, true],\n      ['with multiple', { multiple: true }, true, true],\n      ['with disableClearable', { disableClearable: true }, false, true],\n      ['with disabled', { disabled: true }, false, true],\n      ['with freeSolo', { freeSolo: true }, true, false],\n      ['with forcePopupIcon={false}', { forcePopupIcon: false }, true, false],\n      ['with freeSolo and forcePopupIcon', { freeSolo: true, forcePopupIcon: true }, true, true],\n      ['with freeSolo and disableClearable', { freeSolo: true, disableClearable: true }, false, false],\n    ].forEach(([description, props, hasClearIcon, hasPopupIcon]) => {\n      it(`should apply the icon classes matching the rendered icons ${description}`, () => {\n        const { container, queryByTitle } = render(\n          <Autocomplete {...props} renderInput={params => <TextField {...params} />} />,\n        );\n        const root = container.querySelector(`.${classes.root}`);\n        expect(queryByTitle('Clear') !== null).to.equal(hasClearIcon);\n        expect(queryByTitle('Open') !== null).to.equal(hasPopupIcon);\n        expect(root.classList.contains(classes.hasClearIcon)).to.equal(hasClearIcon);\n        expect(root.classList.contains(classes.hasPopupIcon)).to.equal(hasPopupIcon);\n      });\n\n      ['standard', 'outlined', 'filled'].forEach(variant => {\n        ['medium', 'small'].forEach(size => {\n          it(`should reserve space for the rendered icons ${description} (${variant}, ${size})`, () => {\n            const { container } = render(\n              <Autocomplete\n                {...props}\n                size={size}\n                renderInput={params => <TextField {...params} variant={variant} />}\n              />,\n            );\n            const inputRoot = container.querySelector(`.${classes.inputRoot}`);\n            const paddingRight = parseFloat(window.getComputedStyle(inputRoot).paddingRight) || 0;\n            const iconCount = Number(hasClearIcon) + Number(hasPopupIcon);\n\n            if (iconCount === 0) {\n              expect(paddingRight).to.be.below(32);\n            } else {\n              expect(paddingRight).to.equal(iconCount === 2 ? 62 : 32);\n            }\n          });\n        });\n      });\n    });\n  });\n\n  describe('multiple', () => {\n    it('should not crash', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js 2>&1 | head -150",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 124 (went idle without ending and was stopped), 85.6s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․!․․!!!!!․․!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!․․!!!
  !․!!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  65 passing (8s)
  45 failing

  1) <Autocomplete />
       icons
         should apply the icon classes matching the rendered icons by default:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:63:66)
      at processImmediate (node:internal/timers:466:21)

  2) <Autocomplete />
       icons
         should reserve space for the rendered icons by default (outlined, medium):

      AssertionError: expected 14 to equal 62
      + expected - actual

      -14
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  3) <Autocomplete />
       icons
         should reserve space for the rendered icons by default (outlined, small):

      AssertionError: expected 14 to equal 62
      + expected - actual

      -14
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  4) <Autocomplete />
       icons
         should reserve space for the rendered icons by default (filled, medium):

      AssertionError: expected 12 to equal 62
      + expected - actual

      -12
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  5) <Autocomplete />
       icons
         should reserve space for the rendered icons by default (filled, small):

      AssertionError: expected 12 to equal 62
      + expected - actual

      -12
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  6) <Autocomplete />
       icons
         should apply the icon classes matching the rendered icons with multiple:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:63:66)
      at processImmediate (node:internal/timers:466:21)

  7) <Autocomplete />
       icons
         should reserve space for the rendered icons with multiple (outlined, medium):

      AssertionError: expected 14 to equal 62
      + expected - actual

      -14
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  8) <Autocomplete />
       icons
         should reserve space for the rendered icons with multiple (outlined, small):

      AssertionError: expected 14 to equal 62
      + expected - actual

      -14
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  9) <Autocomplete />
       icons
         should reserve space for the rendered icons with multiple (filled, medium):

      AssertionError: expected 12 to equal 62
      + expected - actual

      -12
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  10) <Autocomplete />
       icons
         should reserve space for the rendered icons with multiple (filled, small):

      AssertionError: expected 12 to equal 62
      + expected - actual

      -12
      +62

      at Context.<anonymous> (packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:84:39)
      at processImmediate (node:internal/timers:466:21)

  11) <Autocomplete />
       icons
         should apply the icon classes matching the rendered icons with disableClearable:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true


[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The class cases fail for the right reason, but the padding cases fail for a different reason: jsdom's `getComputedStyle` ignores specificity and reports 14px where a browser shows 62px. I'm fixing the source, limiting the padding cases to real browsers, and checking padding separately with a proper cascade calculation.


~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "  /* Styles applied to the Input element. */\n  inputRoot: {\n    flexWrap: 'wrap',\n    paddingRight: 62,\n    '& $input': {",
 "new": "  /* Styles applied to the root element if the popup icon is rendered. */\n  hasPopupIcon: {},\n  /* Styles applied to the root element if the clear icon is rendered. */\n  hasClearIcon: {},\n  /* Styles applied to the Input element. */\n  inputRoot: {\n    flexWrap: 'wrap',\n    ...iconsPadding,\n    '& $input': {"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "export const styles = theme => ({",
 "new": "// Reserve the space needed by the icons of the endAdornment, it's absolutely positioned.\n// To be repeated in the nested rules that set `padding`, they would take precedence otherwise.\nconst iconsPadding = {\n  '$hasPopupIcon &, $hasClearIcon &': {\n    paddingRight: 32,\n  },\n  '$hasPopupIcon$hasClearIcon &': {\n    paddingRight: 62,\n  },\n};\n\nexport const styles = theme => ({"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "      padding: 9,\n      paddingRight: 62,",
 "new": "      padding: 9,\n      ...iconsPadding,"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "      padding: 6,\n      paddingRight: 62,",
 "new": "      padding: 6,\n      ...iconsPadding,"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "  return (\n    <React.Fragment>\n      <div\n        ref={ref}",
 "new": "  const hasClearIcon = !disableClearable && !disabled;\n  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;\n\n  return (\n    <React.Fragment>\n      <div\n        ref={ref}"
}
~~~

**Result 13**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "            [classes.focused]: focused,\n",
 "new": "            [classes.focused]: focused,\n            [classes.hasClearIcon]: hasClearIcon,\n            [classes.hasPopupIcon]: hasPopupIcon,\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.js",
 "old": "                {disableClearable || disabled ? null : (\n                  <IconButton\n                    {...getClearProps()}\n                    aria-label={clearText}\n                    title={clearText}\n                    className={clsx(classes.clearIndicator, {\n                      [classes.clearIndicatorDirty]: dirty,\n                    })}\n                  >\n                    {closeIcon}\n                  </IconButton>\n                )}\n\n                {(!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false ? (",
 "new": "                {hasClearIcon ? (\n                  <IconButton\n                    {...getClearProps()}\n                    aria-label={clearText}\n                    title={clearText}\n                    className={clsx(classes.clearIndicator, {\n                      [classes.clearIndicatorDirty]: dirty,\n                    })}\n                  >\n                    {closeIcon}\n                  </IconButton>\n                ) : null}\n\n                {hasPopupIcon ? ("
}
~~~

**Result 15**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts",
 "old": "  | 'tagSizeSmall'\n",
 "new": "  | 'tagSizeSmall'\n  | 'hasPopupIcon'\n  | 'hasClearIcon'\n"
}
~~~

**Result 16**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "docs/pages/api/autocomplete.md",
 "old": "| <span class=\"prop-name\">inputRoot</span> |",
 "new": "| <span class=\"prop-name\">hasPopupIcon</span> | <span class=\"prop-name\">.MuiAutocomplete-hasPopupIcon</span> | Styles applied to the root element if the popup icon is rendered.\n| <span class=\"prop-name\">hasClearIcon</span> | <span class=\"prop-name\">.MuiAutocomplete-hasClearIcon</span> | Styles applied to the root element if the clear icon is rendered.\n| <span class=\"prop-name\">inputRoot</span> |"
}
~~~

**Result 17**

~~~
Edited docs/pages/api/autocomplete.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "          it(`should reserve space for the rendered icons ${description} (${variant}, ${size})`, () => {\n",
 "new": "          it(`should reserve space for the rendered icons ${description} (${variant}, ${size})`, function test() {\n            if (/jsdom/.test(window.navigator.userAgent)) {\n              // jsdom doesn't take the specificity of the selectors into account\n              this.skip();\n            }\n\n"
}
~~~

**Result 18**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/scratch.test.js",
 "content": "/* eslint-disable */\nimport React from 'react';\nimport { createClientRender } from 'test/utils/createClientRender';\nimport Autocomplete from './Autocomplete';\nimport TextField from '@material-ui/core/TextField';\n\nconst spec = s => (s.match(/\\.[\\w-]+|\\[[^\\]]+\\]|:(?!:)[\\w-]+/g) || []).length;\nfunction paddingRight(el) {\n  let best = { spec: -1, value: null };\n  Array.from(document.styleSheets).forEach(sheet =>\n    Array.from(sheet.cssRules).forEach(rule => {\n      if (!rule.selectorText || !rule.style.getPropertyValue('padding-right')) return;\n      rule.selectorText.split(',').forEach(sel => {\n        let ok = false;\n        try {\n          ok = el.matches(sel.trim());\n        } catch (e) {}\n        if (ok && spec(sel) >= best.spec) {\n          best = { spec: spec(sel), value: rule.style.getPropertyValue('padding-right'), sel };\n        }\n      });\n    }),\n  );\n  return best;\n}\n\ndescribe('scratch', () => {\n  const render = createClientRender();\n  it('prints', () => {\n    [{}, { disableClearable: true }, { freeSolo: true }, { disabled: true }, { freeSolo: true, disableClearable: true }].forEach(props =>\n      ['standard', 'outlined', 'filled'].forEach(variant =>\n        ['medium', 'small'].forEach(size => {\n          const { container, unmount } = render(\n            <Autocomplete {...props} size={size} renderInput={p => <TextField {...p} variant={variant} />} />,\n          );\n          const r = paddingRight(container.querySelector('[class*=\"MuiAutocomplete-inputRoot\"]'));\n          console.log(JSON.stringify(props), variant, size, r.value, r.sel);\n          unmount();\n        }),\n      ),\n    );\n  });\n});\n"
}
~~~

**Result 19**

~~~
Created packages/material-ui-lab/src/Autocomplete/scratch.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; D=packages/material-ui-lab/src/Autocomplete\nNODE_ENV=test npx mocha --exit $D/scratch.test.js 2>&1 | tail -50\nNODE_ENV=test npx mocha --exit $D/Autocomplete.test.js 2>&1 | tail -40\nrm $D/scratch.test.js\nnpx prettier --check $D/Autocomplete.js $D/Autocomplete.d.ts $D/Autocomplete.test.js; npx eslint $D/*.js\n(cd packages/material-ui-lab && timeout 250 npx tslint -p tsconfig.json \"src/Autocomplete/*.ts\"; timeout 250 npx tsc --noEmit -p tsconfig.json | head)\ngit status --short; ls node_modules/puppeteer*/.local-chromium; which chromium google-chrome",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 1, 40.2s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default

{} standard medium 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{} standard small 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{} outlined medium 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"]
{} outlined small 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]
{} filled medium 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{} filled small 62px .MuiAutocomplete-hasPopupIcon.MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{"disableClearable":true} standard medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disableClearable":true} standard small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disableClearable":true} outlined medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"]
{"disableClearable":true} outlined small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]
{"disableClearable":true} filled medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disableClearable":true} filled small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"freeSolo":true} standard medium 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{"freeSolo":true} standard small 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{"freeSolo":true} outlined medium 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"]
{"freeSolo":true} outlined small 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]
{"freeSolo":true} filled medium 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{"freeSolo":true} filled small 32px  .MuiAutocomplete-hasClearIcon .MuiAutocomplete-inputRoot
{"disabled":true} standard medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disabled":true} standard small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disabled":true} outlined medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"]
{"disabled":true} outlined small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]
{"disabled":true} filled medium 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"disabled":true} filled small 32px .MuiAutocomplete-hasPopupIcon .MuiAutocomplete-inputRoot
{"freeSolo":true,"disableClearable":true} standard medium null undefined
{"freeSolo":true,"disableClearable":true} standard small null undefined
{"freeSolo":true,"disableClearable":true} outlined medium 14px .MuiOutlinedInput-adornedEnd
{"freeSolo":true,"disableClearable":true} outlined small 14px .MuiOutlinedInput-adornedEnd
{"freeSolo":true,"disableClearable":true} filled medium 12px .MuiFilledInput-adornedEnd
{"freeSolo":true,"disableClearable":true} filled small 12px .MuiFilledInput-adornedEnd

  ․

  1 passing (941ms)

Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,
  ,․,,,,,,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  62 passing (8s)
  48 pending

Checking formatting...
packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
Code style issues found in the above file(s). Forgot to run Prettier?
../../node_modules/@types/chai/index.d.ts(363,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(363,36): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,29): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,32): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(372,35): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,28): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(389,31): error TS1005: ',' expected.
../../node_modules/@types/chai/index.d.ts(405,58): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(433,61): error TS1005: ';' expected.
../../node_modules/@types/chai/index.d.ts(441,59): error TS1005: ';' expected.
 M docs/pages/api/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.js
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js
linux-706915
/usr/bin/google-chrome

~~~

**Solver note**

~~~
The cascade check returns 62px with two icons and 32px with one, across all variants and sizes. I'm running the browser-only cases in the Chrome container, fixing the test formatting, and checking whether the package.json changes predate my work.


~~~

#### 21. bash

~~~
cd /testbed; git diff package.json | head -30; ls -la --time-sort=yes package.json yarn.lock custom-reporter.js 2>/dev/null || ls -la package.json yarn.lock custom-reporter.js; date; cat test/karma.conf.js test/karma.tests.js; npx prettier packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js | diff packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js -; git diff packages/material-ui-lab/src/Autocomplete/Autocomplete.js
~~~

**Result 21**

~~~
exit code 0, 2.6s
diff --git a/package.json b/package.json
index bec5a1b80..8c3d0956c 100644
--- a/package.json
+++ b/package.json
@@ -54,17 +54,20 @@
     "@babel/register": "^7.7.4",
     "@testing-library/dom": "^6.8.1",
     "@testing-library/react": "^9.3.2",
-    "@types/chai": "^4.2.3",
-    "@types/chai-dom": "^0.0.8",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.3",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^8.0.0",
     "@types/glob": "^7.1.1",
     "@types/jsdom": "^12.2.4",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^5.2.7",
     "@types/prettier": "^1.18.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.9.3",
-    "@types/sinon": "^7.0.13",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "argos-cli": "^0.1.2",
     "babel-core": "^7.0.0-bridge.0",
     "babel-eslint": "^10.0.3",
-rwxr-xr-x 1 root root   1149 Aug 28  2025 custom-reporter.js
-rw-r--r-- 1 root root   7431 Aug 28  2025 package.json
-rw-rw-r-- 1 root root 673896 Aug 28  2025 yarn.lock
Wed Dec 23 04:31:30 UTC 2026
const webpack = require('webpack');

const browserStack = {
  username: process.env.BROWSERSTACK_USERNAME,
  accessKey: process.env.BROWSERSTACK_ACCESS_KEY,
  build: `material-ui-${new Date().toISOString()}`,
};

process.env.CHROME_BIN = require('puppeteer').executablePath();

// Karma configuration
module.exports = function setKarmaConfig(config) {
  const baseConfig = {
    basePath: '../',
    browsers: ['ChromeHeadlessNoSandbox'],
    browserDisconnectTimeout: 120000, // default 2000
    browserDisconnectTolerance: 1, // default 0
    browserNoActivityTimeout: 300000, // default 10000
    colors: true,
    frameworks: ['mocha'],
    files: [
      {
        pattern: 'test/karma.tests.js',
        watched: true,
        served: true,
        included: true,
      },
    ],
    plugins: [
      'karma-mocha',
      'karma-chrome-launcher',
      'karma-sourcemap-loader',
      'karma-webpack',
      'karma-mocha-reporter',
    ],
    /**
     * possible values:
     * - config.LOG_DISABLE
     * - config.LOG_ERROR
     * - config.LOG_WARN
     * - config.LOG_INFO
     * - config.LOG_DEBUG
     */
    logLevel: config.LOG_INFO,
    port: 9876,
    preprocessors: {
      'test/karma.tests.js': ['webpack', 'sourcemap'],
    },
    reporters: ['dots'],
    webpack: {
      mode: 'development',
      devtool: 'inline-source-map',
      plugins: [
        new webpack.DefinePlugin({
          'process.env': {
            NODE_ENV: JSON.stringify('test'),
          },
        }),
      ],
      module: {
        rules: [
          {
            test: /\.js$/,
            loader: 'babel-loader',
            exclude: /node_modules/,
          },
        ],
      },
      node: {
        // Some tests import fs
        fs: 'empty',
      },
      resolve: {
        alias: {
          // https://github.com/sinonjs/sinon/issues/1951
          // use the cdn main field. Neither module nor main are supported for browserbuilds
          sinon: 'sinon/pkg/sinon.js',
          // https://github.com/testing-library/react-testing-library/issues/486
          // "default" bundles are not browser compatible
          '@testing-library/react/pure':
            '@testing-library/react/dist/@testing-library/react.pure.esm',
        },
      },
    },
    webpackServer: {
      noInfo: true,
    },
    customLaunchers: {
      ChromeHeadlessNoSandbox: {
        base: 'ChromeHeadless',
        flags: ['--no-sandbox'],
      },
    },
    singleRun: Boolean(process.env.CI),
  };

  let newConfig = baseConfig;

  if (browserStack.accessKey) {
    newConfig = Object.assign({}, baseConfig, {
      browserStack,
      browsers: baseConfig.browsers.concat([
        'BrowserStack_Chrome',
        'BrowserStack_Firefox',
        'BrowserStack_Safari',
        'BrowserStack_Edge',
      ]),
      plugins: baseConfig.plugins.concat(['karma-browserstack-launcher']),
      customLaunchers: Object.assign({}, baseConfig.customLaunchers, {
        BrowserStack_Chrome: {
          base: 'BrowserStack',
          os: 'OS X',
          os_version: 'Sierra',
          browser: 'Chrome',
          browser_version: '49.0',
        },
        BrowserStack_Firefox: {
          base: 'BrowserStack',
          os: 'Windows',
          os_version: '10',
          browser: 'Firefox',
          browser_version: '52.0',
        },
        BrowserStack_Safari: {
          base: 'BrowserStack',
          os: 'OS X',
          os_version: 'Sierra',
          browser: 'Safari',
          browser_version: '10.1',
        },
        BrowserStack_Edge: {
          base: 'BrowserStack',
          os: 'Windows',
          os_version: '10',
          browser: 'Edge',
          browser_version: '14.0',
        },
      }),
    });
  }

  config.set(newConfig);
};
// https://github.com/airbnb/enzyme/issues/1792
import 'core-js/modules/es6.array.from';

import './utils/init';

const integrationContext = require.context(
  '../packages/material-ui/test/integration',
  true,
  /\.test\.js$/,
);
integrationContext.keys().forEach(integrationContext);

const unitContext = require.context('../packages/material-ui/src/', true, /\.test\.js$/);
unitContext.keys().forEach(unitContext);
54c54,59
<       ['with freeSolo and disableClearable', { freeSolo: true, disableClearable: true }, false, false],
---
>       [
>         'with freeSolo and disableClearable',
>         { freeSolo: true, disableClearable: true },
>         false,
>         false,
>       ],
diff --git a/packages/material-ui-lab/src/Autocomplete/Autocomplete.js b/packages/material-ui-lab/src/Autocomplete/Autocomplete.js
index eebefc730..4b787e03f 100644
--- a/packages/material-ui-lab/src/Autocomplete/Autocomplete.js
+++ b/packages/material-ui-lab/src/Autocomplete/Autocomplete.js
@@ -13,6 +13,17 @@ import useAutocomplete, { createFilterOptions } from '../useAutocomplete';

 export { createFilterOptions };

+// Reserve the space needed by the icons of the endAdornment, it's absolutely positioned.
+// To be repeated in the nested rules that set `padding`, they would take precedence otherwise.
+const iconsPadding = {
+  '$hasPopupIcon &, $hasClearIcon &': {
+    paddingRight: 32,
+  },
+  '$hasPopupIcon$hasClearIcon &': {
+    paddingRight: 62,
+  },
+};
+
 export const styles = theme => ({
   /* Styles applied to the root element. */
   root: {
@@ -32,10 +43,14 @@ export const styles = theme => ({
     margin: 2,
     maxWidth: 'calc(100% - 4px)',
   },
+  /* Styles applied to the root element if the popup icon is rendered. */
+  hasPopupIcon: {},
+  /* Styles applied to the root element if the clear icon is rendered. */
+  hasClearIcon: {},
   /* Styles applied to the Input element. */
   inputRoot: {
     flexWrap: 'wrap',
-    paddingRight: 62,
+    ...iconsPadding,
     '& $input': {
       width: 0,
       minWidth: 30,
@@ -59,7 +74,7 @@ export const styles = theme => ({
     },
     '&[class*="MuiOutlinedInput-root"]': {
       padding: 9,
-      paddingRight: 62,
+      ...iconsPadding,
       '& $input': {
         padding: '9.5px 4px',
       },
@@ -72,7 +87,7 @@ export const styles = theme => ({
     },
     '&[class*="MuiOutlinedInput-root"][class*="MuiOutlinedInput-marginDense"]': {
       padding: 6,
-      paddingRight: 62,
+      ...iconsPadding,
       '& $input': {
         padding: '4.5px 4px',
       },
@@ -345,6 +360,9 @@ const Autocomplete = React.forwardRef(function Autocomplete(props, ref) {
     );
   };

+  const hasClearIcon = !disableClearable && !disabled;
+  const hasPopupIcon = (!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false;
+
   return (
     <React.Fragment>
       <div
@@ -353,6 +371,8 @@ const Autocomplete = React.forwardRef(function Autocomplete(props, ref) {
           classes.root,
           {
             [classes.focused]: focused,
+            [classes.hasClearIcon]: hasClearIcon,
+            [classes.hasPopupIcon]: hasPopupIcon,
           },
           className,
         )}
@@ -369,7 +389,7 @@ const Autocomplete = React.forwardRef(function Autocomplete(props, ref) {
             startAdornment,
             endAdornment: (
               <div className={classes.endAdornment}>
-                {disableClearable || disabled ? null : (
+                {hasClearIcon ? (
                   <IconButton
                     {...getClearProps()}
                     aria-label={clearText}
@@ -380,9 +400,9 @@ const Autocomplete = React.forwardRef(function Autocomplete(props, ref) {
                   >
                     {closeIcon}
                   </IconButton>
-                )}
+                ) : null}

-                {(!freeSolo || forcePopupIcon === true) && forcePopupIcon !== false ? (
+                {hasPopupIcon ? (
                   <IconButton
                     {...getPopupIndicatorProps()}
                     disabled={disabled}

~~~

**Solver note**

~~~
The package.json, yarn.lock and custom-reporter.js came with the environment setup, not from my changes. I'm using a temporary karma entry to run the padding cases once in Chrome, since the project's entry skips the lab package.


~~~

#### 22. create

~~~
{
 "path": "test/scratch.karma.tests.js",
 "content": "import 'core-js/modules/es6.array.from';\nimport './utils/init';\nimport '../packages/material-ui-lab/src/Autocomplete/Autocomplete.test';\n"
}
~~~

**Result 22**

~~~
Created test/scratch.karma.tests.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "test/scratch.karma.conf.js",
 "content": "const base = require('./karma.conf.js');\n\nmodule.exports = config => {\n  base(config);\n  process.env.CHROME_BIN = '/usr/bin/google-chrome';\n  config.set({\n    files: ['test/scratch.karma.tests.js'],\n    preprocessors: { 'test/scratch.karma.tests.js': ['webpack', 'sourcemap'] },\n    singleRun: true,\n  });\n};\n"
}
~~~

**Result 23**

~~~
Created test/scratch.karma.conf.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; export NODE_ENV=test NODE_OPTIONS=--openssl-legacy-provider; timeout 280 npx karma start test/scratch.karma.conf.js 2>&1 | cut -c1-300 | tail -60; rm test/scratch.karma.conf.js test/scratch.karma.tests.js; git status --short",
 "timeout_s": 300
}
~~~

**Result 24**

~~~
exit code 0, 0.3s
/usr/local/nvm/versions/node/v16.20.2/bin/node: --openssl-legacy-provider is not allowed in NODE_OPTIONS
 M docs/pages/api/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.js
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Node 16 doesn't need that flag, so I'll run it again without it.
~~~

#### 25. create

~~~
{
 "path": "test/scratch.karma.tests.js",
 "content": "import 'core-js/modules/es6.array.from';\nimport './utils/init';\nimport '../packages/material-ui-lab/src/Autocomplete/Autocomplete.test';\n"
}
~~~

**Result 25**

~~~
Created test/scratch.karma.tests.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. create

~~~
{
 "path": "test/scratch.karma.conf.js",
 "content": "const base = require('./karma.conf.js');\n\nmodule.exports = config => {\n  base(config);\n  process.env.CHROME_BIN = '/usr/bin/google-chrome';\n  config.set({\n    files: ['test/scratch.karma.tests.js'],\n    preprocessors: { 'test/scratch.karma.tests.js': ['webpack', 'sourcemap'] },\n    singleRun: true,\n  });\n};\n"
}
~~~

**Result 26**

~~~
Created test/scratch.karma.conf.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; export NODE_ENV=test; timeout 280 npx karma start test/scratch.karma.conf.js 2>&1 | cut -c1-300 | tail -60; rm test/scratch.karma.conf.js test/scratch.karma.tests.js; git status --short",
 "timeout_s": 300
}
~~~

**Result 27**

~~~
exit code 0, 44.7s
	              type="button"
	            >
	              <span
	                class="MuiIconButton-label"
	              >
	                <svg
	                  aria-hidden="true"
	                  class="MuiSvgIcon-root MuiSvgIcon-fontSizeSmall"
	                  data-mui-test="CloseIcon"
	                  focusable="false"
	                  role="presentation"
	                  viewBox="0 0 24 24"
	                >
	                  <path
	                    d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"
	                  />
	                </svg>
	              </span>
	              <span
	                class="MuiTouchRipple-root"
	              />
	            </button>
	            <button
	              aria-label="Open"
	              class="MuiButtonBase-root MuiIconButton-root MuiAutocomplete-popupIndicator"
	              tabindex="-1"
	              title="Open"
	              type="button"
	            >
	              <span
	                class="MuiIconButton-label"
	              >
	                <svg
	                  aria-hidden="true"
	                  class="MuiSvgIcon-root"
	                  data-mui-test="ArrowDropDownIcon"
	                  focusable="false"
	                  role="presentation"
	                  viewBox="0 0 24 24"
	                >
	                  <path
	                    d="M7 10l5 5 5-5z"
	                  />
	                </svg>
	              </span>
	              <span
	                class="MuiTouchRipple-root"
	              />
	            </button>
	          </div>
	        </div>
	      </div>
	    </div>
	  </div>
	</body>
	    at getElementError (webpack:///node_modules/@testing-library/dom/dist/@testing-library/dom.esm.js:321:1 <- test/scratch.karma.tests.js:1315:10)
	    at webpack:///node_modules/@testing-library/dom/dist/@testing-library/dom.esm.js:391:1 <- test/scratch.karma.tests.js:1385:13
	    at Context.<anonymous> (webpack:///packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js:1028:23 <- test/scratch.karma.tests.js:168999:21)
.
HeadlessChrome 139.0.0 (Linux 0.0.0): Executed 110 of 110 (25 FAILED) (5.551 secs / 3.994 secs)
 M docs/pages/api/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.js
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Chrome runs. I need the names of the 25 failures and whether they also fail without my change.
~~~

#### 28. create

~~~
{
 "path": "test/scratch.karma.tests.js",
 "content": "import 'core-js/modules/es6.array.from';\nimport './utils/init';\nimport '../packages/material-ui-lab/src/Autocomplete/Autocomplete.test';\n"
}
~~~

**Result 28**

~~~
Created test/scratch.karma.tests.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. create

~~~
{
 "path": "test/scratch.karma.conf.js",
 "content": "const path = require('path');\nconst base = require('./karma.conf.js');\n\nmodule.exports = config => {\n  base(config);\n  process.env.CHROME_BIN = '/usr/bin/google-chrome';\n  if (process.env.OLD_SOURCE) {\n    // Compile the original component in place of the changed one.\n    config.webpack.resolve.alias[\n      path.resolve(__dirname, '../packages/material-ui-lab/src/Autocomplete/Autocomplete.js')\n    ] = path.resolve(__dirname, '../packages/material-ui-lab/src/Autocomplete/scratchOld.js');\n    config.webpack.plugins.push(\n      new (require('webpack').NormalModuleReplacementPlugin)(/^\\.\\/Autocomplete$/, './scratchOld'),\n    );\n  }\n  config.set({\n    files: ['test/scratch.karma.tests.js'],\n    preprocessors: { 'test/scratch.karma.tests.js': ['webpack', 'sourcemap'] },\n    singleRun: true,\n  });\n};\n"
}
~~~

**Result 29**

~~~
Created test/scratch.karma.conf.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; export NODE_ENV=test; D=packages/material-ui-lab/src/Autocomplete\ntimeout 140 npx karma start test/scratch.karma.conf.js > /tmp/new.log 2>&1\ngit show HEAD:$D/Autocomplete.js > $D/scratchOld.js\nOLD_SOURCE=1 timeout 140 npx karma start test/scratch.karma.conf.js > /tmp/old.log 2>&1\nrm test/scratch.karma.conf.js test/scratch.karma.tests.js $D/scratchOld.js\nfor f in new old; do echo \"== $f\"; grep -a \"FAILED\" /tmp/$f.log | cut -c1-170; done; git status --short",
 "timeout_s": 300
}
~~~

**Result 30**

~~~
exit code 0, 73.1s
== new
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens when the textbox is focused FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens on ArrowDown when focus is on the textbox without moving focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens on ArrowUp when focus is on the textbox without moving focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup open moves focus to the first option on ArrowDown FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup open moves focus to the last option on ArrowUp FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: disableOpenOnFocus disables open on input focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: inlcudeInputInList considers the textbox the predessor of the first option when pressing Up
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: inlcudeInputInList considers the textbox the successor of the last option when pressing Down
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap keeps focus on the first item if focus is on the first item and pressing Up
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap focuses the last item when pressing Up when no option is active FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap keeps focus on the last item if focus is on the last item and pressing Down
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: options should keep focus on selected option and not reset to top option when options updated FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: options should not select undefined  FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> enter select a single value when enter is pressed FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> enter select multiple value when enter is pressed FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> controlled should fire the input change event before the change event FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: filterOptions should ignore object keys by default FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: freeSolo pressing twice enter should not call onChange listener twice FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: onInputChange provides a reason on select reset FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect=true] should blur the input when clicking or touching options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect="touch"] should only blur the input when an option is touched FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect="mouse"] should only blur the input when an option is clicked FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: getOptionLabel is considered for falsy values when filtering the the list of options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: getOptionLabel is not considered for nullish values when filtering the list of options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0): Executed 110 of 110 (24 FAILED) (3.149 secs / 2.486 secs)
== old
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons by default FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons by default (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons by default (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with multiple FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with multiple (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with multiple (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with disableClearable FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (standard, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (standard, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (outlined, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (outlined, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disableClearable (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with disabled FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (standard, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (standard, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (outlined, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (outlined, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with disabled (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with freeSolo FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (standard, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (standard, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (outlined, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (outlined, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with forcePopupIcon={false} FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (standard, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (standard, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (outlined, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (outlined, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with forcePopupIcon={false} (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should apply the icon classes matching the rendered icons with freeSolo and forcePopupIcon FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and forcePopupIcon (filled, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and forcePopupIcon (filled, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and disableClearable (standard, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and disableClearable (standard, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and disableClearable (outlined, medium) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> icons should reserve space for the rendered icons with freeSolo and disableClearable (outlined, small) FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens when the textbox is focused FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens on ArrowDown when focus is on the textbox without moving focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup closed opens on ArrowUp when focus is on the textbox without moving focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup open moves focus to the first option on ArrowDown FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> when popup open moves focus to the last option on ArrowUp FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: disableOpenOnFocus disables open on input focus FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: inlcudeInputInList considers the textbox the predessor of the first option when pressing Up
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: inlcudeInputInList considers the textbox the successor of the last option when pressing Down
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap keeps focus on the first item if focus is on the first item and pressing Up
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap focuses the last item when pressing Up when no option is active FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> wrapping behavior prop: disableListWrap keeps focus on the last item if focus is on the last item and pressing Down
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: options should keep focus on selected option and not reset to top option when options updated FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: options should not select undefined  FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> enter select a single value when enter is pressed FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> enter select multiple value when enter is pressed FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> controlled should fire the input change event before the change event FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: filterOptions should ignore object keys by default FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: freeSolo pressing twice enter should not call onChange listener twice FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: onInputChange provides a reason on select reset FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect=true] should blur the input when clicking or touching options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect="touch"] should only blur the input when an option is touched FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: blurOnSelect [blurOnSelect="mouse"] should only blur the input when an option is clicked FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: getOptionLabel is considered for falsy values when filtering the the list of options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0) <Autocomplete /> prop: getOptionLabel is not considered for nullish values when filtering the list of options FAILED
HeadlessChrome 139.0.0 (Linux 0.0.0): Executed 110 of 110 (65 FAILED) (3.131 secs / 2.598 secs)
 M docs/pages/api/autocomplete.md
 M package.json
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.d.ts
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.js
 M packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
In Chrome, every new case passes with the change. The other 24 failures are identical without it: older focus tests in headless Chrome. Last step is the test file's formatting and a final run.
~~~

#### 31. edit

~~~
{
 "path": "packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js",
 "old": "      ['with freeSolo and disableClearable', { freeSolo: true, disableClearable: true }, false, false],\n",
 "new": "      [\n        'with freeSolo and disableClearable',\n        { freeSolo: true, disableClearable: true },\n        false,\n        false,\n      ],\n"
}
~~~

**Result 31**

~~~
Edited packages/material-ui-lab/src/Autocomplete/Autocomplete.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; D=packages/material-ui-lab/src/Autocomplete\nnpx prettier --check $D/*; npx eslint $D/*.js && echo lint ok\n(cd packages/material-ui-lab; npx tsc --noEmit -p tsconfig.json | grep -v node_modules | head; echo tsc done)\nNODE_ENV=test npx mocha --exit $D/Autocomplete.test.js 2>&1 | tail -8",
 "timeout_s": 300
}
~~~

**Result 32**

~~~
exit code 0, 31.1s
Checking formatting...
All matched files use Prettier code style!
lint ok
tsc done


  ․․․․․․․․․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,,․,,,,,
  ,․,,,,,,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  62 passing (5s)
  48 pending


~~~

**Assistant**

~~~
The right padding on `Autocomplete` now depends on which icons are actually shown, so `disableClearable` and `freeSolo` each drop it from 62px to 32px.

| Icons shown | When | Right padding |
|---|---|---|
| Clear and popup | default, or `freeSolo` with `forcePopupIcon` | 62px, as before |
| One only | `disableClearable`, `freeSolo`, `disabled`, or `forcePopupIcon={false}` | 32px |
| None | `freeSolo` with `disableClearable` | the input's own normal padding |

- **How it works:** the root element gets two new classes, `hasClearIcon` and `hasPopupIcon`. They use the same conditions that decide whether each icon is rendered. The padding rules cover the standard, outlined and filled variants, in both sizes.
- **Files changed:** `Autocomplete.js`, the class names in `Autocomplete.d.ts`, and the CSS table in `docs/pages/api/autocomplete.md`, which I edited by hand rather than regenerating.
- **Possible side effect:** the padding rules are now more specific. If someone overrides `paddingRight` through `classes.inputRoot` or the theme, they may need a more specific selector.

**Testing:** the existing `Autocomplete` tests pass, as do lint and formatting. The type check shows no errors in the package itself, only in `node_modules` type definitions.

I added tests for the classes and for the padding. The padding ones are skipped in the normal test run because jsdom ignores CSS specificity. The project's browser tests don't include the lab package either, so I ran them once in headless Chrome through a temporary setup, since removed. All the new tests passed there. 24 older tests in the same file fail in that Chrome run with or without this change.
~~~

Session completed.
