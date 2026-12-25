# mui__material-ui-20356

Local evaluation result: resolved.

Submitted patch SHA-256: `3de4a74584c994458a477a9de68fa4bded5225058cd5ad22b391949b2cd41e3f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; cat packages/material-ui/src/Select/SelectInput.js packages/material-ui/src/TablePagination/TablePagination.js; grep -rn "labelId\|SelectDisplayProps" packages docs/src docs/pages --include=*.js --include=*.ts --include=*.tsx --include=*.md -l | grep -v node_modules | grep -v build/
~~~

**Result 1**

~~~
exit code 0, 0.4s
67468679f [ExpansionPanel] Use theme.spacing in summary (#20344)
07c94a9dc [Select] onChange fired with current value (#20361)
4e015162f [TextFIeld] Fix line-height and height that cut text (#20363)
import * as React from 'react';
import { isFragment } from 'react-is';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import capitalize from '../utils/capitalize';
import { refType } from '@material-ui/utils';
import Menu from '../Menu/Menu';
import { isFilled } from '../InputBase/utils';
import useForkRef from '../utils/useForkRef';
import useControlled from '../utils/useControlled';

function areEqualValues(a, b) {
  if (typeof b === 'object' && b !== null) {
    return a === b;
  }

  return String(a) === String(b);
}

function isEmpty(display) {
  return display == null || (typeof display === 'string' && !display.trim());
}

/**
 * @ignore - internal component.
 */
const SelectInput = React.forwardRef(function SelectInput(props, ref) {
  const {
    autoFocus,
    autoWidth,
    children,
    classes,
    className,
    defaultValue,
    disabled,
    displayEmpty,
    IconComponent,
    inputRef: inputRefProp,
    labelId,
    MenuProps = {},
    multiple,
    name,
    onBlur,
    onChange,
    onClose,
    onFocus,
    onOpen,
    open: openProp,
    readOnly,
    renderValue,
    required,
    SelectDisplayProps = {},
    tabIndex: tabIndexProp,
    // catching `type` from Input which makes no sense for SelectInput
    type,
    value: valueProp,
    variant = 'standard',
    ...other
  } = props;

  const [value, setValue] = useControlled({
    controlled: valueProp,
    default: defaultValue,
    name: 'SelectInput',
  });

  const inputRef = React.useRef(null);
  const [displayNode, setDisplayNode] = React.useState(null);
  const { current: isOpenControlled } = React.useRef(openProp != null);
  const [menuMinWidthState, setMenuMinWidthState] = React.useState();
  const [openState, setOpenState] = React.useState(false);
  const handleRef = useForkRef(ref, inputRefProp);

  React.useImperativeHandle(
    handleRef,
    () => ({
      focus: () => {
        displayNode.focus();
      },
      node: inputRef.current,
      value,
    }),
    [displayNode, value],
  );

  React.useEffect(() => {
    if (autoFocus && displayNode) {
      displayNode.focus();
    }
  }, [autoFocus, displayNode]);

  const update = (open, event) => {
    if (open) {
      if (onOpen) {
        onOpen(event);
      }
    } else if (onClose) {
      onClose(event);
    }

    if (!isOpenControlled) {
      setMenuMinWidthState(autoWidth ? null : displayNode.clientWidth);
      setOpenState(open);
    }
  };

  const handleMouseDown = (event) => {
    // Ignore everything but left-click
    if (event.button !== 0) {
      return;
    }
    // Hijack the default focus behavior.
    event.preventDefault();
    displayNode.focus();

    update(true, event);
  };

  const handleClose = (event) => {
    update(false, event);
  };

  const handleItemClick = (child) => (event) => {
    if (!multiple) {
      update(false, event);
    }

    let newValue;

    if (multiple) {
      newValue = Array.isArray(value) ? [...value] : [];
      const itemIndex = value.indexOf(child.props.value);
      if (itemIndex === -1) {
        newValue.push(child.props.value);
      } else {
        newValue.splice(itemIndex, 1);
      }
    } else {
      newValue = child.props.value;
    }

    if (value === newValue) {
      return;
    }

    setValue(newValue);

    if (onChange) {
      event.persist();
      // Preact support, target is read only property on a native event.
      Object.defineProperty(event, 'target', { writable: true, value: { value: newValue, name } });
      onChange(event, child);
    }
  };

  const handleKeyDown = (event) => {
    if (!readOnly) {
      const validKeys = [
        ' ',
        'ArrowUp',
        'ArrowDown',
        // The native select doesn't respond to enter on MacOS, but it's recommended by
        // https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html
        'Enter',
      ];

      if (validKeys.indexOf(event.key) !== -1) {
        event.preventDefault();
        update(true, event);
      }
    }
  };

  const open = displayNode !== null && (isOpenControlled ? openProp : openState);

  const handleBlur = (event) => {
    // if open event.stopImmediatePropagation
    if (!open && onBlur) {
      event.persist();
      // Preact support, target is read only property on a native event.
      Object.defineProperty(event, 'target', { writable: true, value: { value, name } });
      onBlur(event);
    }
  };

  delete other['aria-invalid'];

  let display;
  let displaySingle;
  const displayMultiple = [];
  let computeDisplay = false;
  let foundMatch = false;

  // No need to display any value if the field is empty.
  if (isFilled({ value }) || displayEmpty) {
    if (renderValue) {
      display = renderValue(value);
    } else {
      computeDisplay = true;
    }
  }

  const items = React.Children.map(children, (child) => {
    if (!React.isValidElement(child)) {
      return null;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: the Select component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    let selected;

    if (multiple) {
      if (!Array.isArray(value)) {
        throw new Error(
          'Material-UI: the `value` prop must be an array ' +
            'when using the `Select` component with `multiple`.',
        );
      }

      selected = value.some((v) => areEqualValues(v, child.props.value));
      if (selected && computeDisplay) {
        displayMultiple.push(child.props.children);
      }
    } else {
      selected = areEqualValues(value, child.props.value);
      if (selected && computeDisplay) {
        displaySingle = chil
...[8163 characters omitted]...
y from '../Typography';
import TablePaginationActions from './TablePaginationActions';

export const styles = (theme) => ({
  /* Styles applied to the root element. */
  root: {
    color: theme.palette.text.primary,
    fontSize: theme.typography.pxToRem(14),
    overflow: 'auto',
    // Increase the specificity to override TableCell.
    '&:last-child': {
      padding: 0,
    },
  },
  /* Styles applied to the Toolbar component. */
  toolbar: {
    minHeight: 52,
    paddingRight: 2,
  },
  /* Styles applied to the spacer element. */
  spacer: {
    flex: '1 1 100%',
  },
  /* Styles applied to the caption Typography components if `variant="caption"`. */
  caption: {
    flexShrink: 0,
  },
  /* Styles applied to the Select component root element. */
  selectRoot: {
    // `.selectRoot` should be merged with `.input` in v5.
    marginRight: 32,
    marginLeft: 8,
  },
  /* Styles applied to the Select component `select` class. */
  select: {
    paddingLeft: 8,
    paddingRight: 24,
    textAlign: 'right',
    textAlignLast: 'right', // Align <select> on Chrome.
  },
  // TODO v5: remove
  /* Styles applied to the Select component `icon` class. */
  selectIcon: {},
  /* Styles applied to the `InputBase` component. */
  input: {
    color: 'inherit',
    fontSize: 'inherit',
    flexShrink: 0,
  },
  /* Styles applied to the MenuItem component. */
  menuItem: {},
  /* Styles applied to the internal `TablePaginationActions` component. */
  actions: {
    flexShrink: 0,
    marginLeft: 20,
  },
});

const defaultLabelDisplayedRows = ({ from, to, count }) =>
  `${from}-${to === -1 ? count : to} of ${count !== -1 ? count : `more than ${to}`}`;
const defaultRowsPerPageOptions = [10, 25, 50, 100];

/**
 * A `TableCell` based component for placing inside `TableFooter` for pagination.
 */
const TablePagination = React.forwardRef(function TablePagination(props, ref) {
  const {
    ActionsComponent = TablePaginationActions,
    backIconButtonProps,
    backIconButtonText = 'Previous page',
    classes,
    className,
    colSpan: colSpanProp,
    component: Component = TableCell,
    count,
    labelDisplayedRows = defaultLabelDisplayedRows,
    labelRowsPerPage = 'Rows per page:',
    nextIconButtonProps,
    nextIconButtonText = 'Next page',
    onChangePage,
    onChangeRowsPerPage,
    page,
    rowsPerPage,
    rowsPerPageOptions = defaultRowsPerPageOptions,
    SelectProps = {},
    ...other
  } = props;

  let colSpan;

  if (Component === TableCell || Component === 'td') {
    colSpan = colSpanProp || 1000; // col-span over everything
  }

  const MenuItemComponent = SelectProps.native ? 'option' : MenuItem;

  return (
    <Component className={clsx(classes.root, className)} colSpan={colSpan} ref={ref} {...other}>
      <Toolbar className={classes.toolbar}>
        <div className={classes.spacer} />
        {rowsPerPageOptions.length > 1 && (
          <Typography color="inherit" variant="body2" className={classes.caption}>
            {labelRowsPerPage}
          </Typography>
        )}
        {rowsPerPageOptions.length > 1 && (
          <Select
            classes={{
              select: classes.select,
              icon: classes.selectIcon,
            }}
            input={<InputBase className={clsx(classes.input, classes.selectRoot)} />}
            value={rowsPerPage}
            onChange={onChangeRowsPerPage}
            {...SelectProps}
          >
            {rowsPerPageOptions.map((rowsPerPageOption) => (
              <MenuItemComponent
                className={classes.menuItem}
                key={rowsPerPageOption.value ? rowsPerPageOption.value : rowsPerPageOption}
                value={rowsPerPageOption.value ? rowsPerPageOption.value : rowsPerPageOption}
              >
                {rowsPerPageOption.label ? rowsPerPageOption.label : rowsPerPageOption}
              </MenuItemComponent>
            ))}
          </Select>
        )}
        <Typography color="inherit" variant="body2" className={classes.caption}>
          {labelDisplayedRows({
            from: count === 0 ? 0 : page * rowsPerPage + 1,
            to: count !== -1 ? Math.min(count, (page + 1) * rowsPerPage) : (page + 1) * rowsPerPage,
            count,
            page,
          })}
        </Typography>
        <ActionsComponent
          className={classes.actions}
          backIconButtonProps={{
            title: backIconButtonText,
            'aria-label': backIconButtonText,
            ...backIconButtonProps,
          }}
          count={count}
          nextIconButtonProps={{
            title: nextIconButtonText,
            'aria-label': nextIconButtonText,
            ...nextIconButtonProps,
          }}
          onChangePage={onChangePage}
          page={page}
          rowsPerPage={rowsPerPage}
        />
      </Toolbar>
    </Component>
  );
});

TablePagination.propTypes = {
  /**
   * The component used for displaying the actions.
   * Either a string to use a DOM element or a component.
   */
  ActionsComponent: PropTypes.elementType,
  /**
   * Props applied to the back arrow [`IconButton`](/api/icon-button/) component.
   */
  backIconButtonProps: PropTypes.object,
  /**
   * Text label for the back arrow icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  backIconButtonText: PropTypes.string,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * @ignore
   */
  colSpan: PropTypes.number,
  /**
   * The component used for the root node.
   * Either a string to use a DOM element or a component.
   */
  component: PropTypes.elementType,
  /**
   * The total number of rows.
   *
   * To enable server side pagination for an unknown number of items, provide -1.
   */
  count: PropTypes.number.isRequired,
  /**
   * Customize the displayed rows label. Invoked with a `{ from, to, count, page }`
   * object.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  labelDisplayedRows: PropTypes.func,
  /**
   * Customize the rows per page label.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  labelRowsPerPage: PropTypes.node,
  /**
   * Props applied to the next arrow [`IconButton`](/api/icon-button/) element.
   */
  nextIconButtonProps: PropTypes.object,
  /**
   * Text label for the next arrow icon button.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   */
  nextIconButtonText: PropTypes.string,
  /**
   * Callback fired when the page is changed.
   *
   * @param {object} event The event source of the callback.
   * @param {number} page The page selected.
   */
  onChangePage: PropTypes.func.isRequired,
  /**
   * Callback fired when the number of rows per page is changed.
   *
   * @param {object} event The event source of the callback.
   */
  onChangeRowsPerPage: PropTypes.func,
  /**
   * The zero-based index of the current page.
   */
  page: chainPropTypes(PropTypes.number.isRequired, (props) => {
    const { count, page, rowsPerPage } = props;

    if (count === -1) {
      return null;
    }

    const newLastPage = Math.max(0, Math.ceil(count / rowsPerPage) - 1);
    if (page < 0 || page > newLastPage) {
      return new Error(
        'Material-UI: the page prop of a TablePagination is out of range ' +
          `(0 to ${newLastPage}, but page is ${page}).`,
      );
    }
    return null;
  }),
  /**
   * The number of rows per page.
   */
  rowsPerPage: PropTypes.number.isRequired,
  /**
   * Customizes the options of the rows per page select field. If less than two options are
   * available, no select field will be displayed.
   */
  rowsPerPageOptions: PropTypes.array,
  /**
   * Props applied to the rows per page [`Select`](/api/select/) element.
   */
  SelectProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiTablePagination' })(TablePagination);
packages/material-ui/src/Select/SelectInput.d.ts
packages/material-ui/src/Select/Select.test.js
packages/material-ui/src/Select/Select.js
packages/material-ui/src/Select/Select.d.ts
packages/material-ui/src/Select/SelectInput.js
packages/material-ui/src/TextField/TextField.js
packages/material-ui/test/integration/Select.test.js
docs/src/pages/components/tables/EnhancedTable.tsx
docs/src/pages/components/tables/EnhancedTable.js
docs/src/pages/components/lists/CheckboxListSecondary.js
docs/src/pages/components/lists/CheckboxList.js
docs/src/pages/components/lists/CheckboxList.tsx
docs/src/pages/components/lists/CheckboxListSecondary.tsx
docs/src/pages/components/selects/MultipleSelect.tsx
docs/src/pages/components/selects/DialogSelect.js
docs/src/pages/components/selects/CustomizedSelects.tsx
docs/src/pages/components/selects/SimpleSelect.js
docs/src/pages/components/selects/selects-es.md
docs/src/pages/components/selects/selects-de.md
docs/src/pages/components/selects/selects-pt.md
docs/src/pages/components/selects/ControlledOpenSelect.js
docs/src/pages/components/selects/selects.md
docs/src/pages/components/selects/selects-ru.md
docs/src/pages/components/selects/selects-zh.md
docs/src/pages/components/selects/DialogSelect.tsx
docs/src/pages/components/selects/selects-fr.md
docs/src/pages/components/selects/selects-ja.md
docs/src/pages/components/selects/ControlledOpenSelect.tsx
docs/src/pages/components/selects/CustomizedSelects.js
docs/src/pages/components/selects/MultipleSelect.js
docs/src/pages/components/selects/SimpleSelect.tsx
docs/src/pages/components/transfer-list/TransferList.js
docs/src/pages/components/transfer-list/SelectAllTransferList.tsx
docs/src/pages/components/transfer-list/TransferList.tsx
docs/src/pages/components/transfer-list/SelectAllTransferList.js
docs/pages/api-docs/select.md

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/Select/Select.js packages/material-ui/src/TextField/TextField.js; cat packages/material-ui/src/TablePagination/TablePagination.test.js; grep -n "aria\|labelId\|describe(" -A12 packages/material-ui/src/Select/Select.test.js | head -400
~~~

**Result 2**

~~~
exit code 0, 0.2s
import * as React from 'react';
import PropTypes from 'prop-types';
import { mergeClasses } from '@material-ui/styles';
import SelectInput from './SelectInput';
import formControlState from '../FormControl/formControlState';
import useFormControl from '../FormControl/useFormControl';
import withStyles from '../styles/withStyles';
import ArrowDropDownIcon from '../internal/svg-icons/ArrowDropDown';
import Input from '../Input';
import { styles as nativeSelectStyles } from '../NativeSelect/NativeSelect';
import NativeSelectInput from '../NativeSelect/NativeSelectInput';
import FilledInput from '../FilledInput';
import OutlinedInput from '../OutlinedInput';

export const styles = nativeSelectStyles;

const Select = React.forwardRef(function Select(props, ref) {
  const {
    autoWidth = false,
    children,
    classes,
    displayEmpty = false,
    IconComponent = ArrowDropDownIcon,
    id,
    input,
    inputProps,
    label,
    labelId,
    labelWidth = 0,
    MenuProps,
    multiple = false,
    native = false,
    onClose,
    onOpen,
    open,
    renderValue,
    SelectDisplayProps,
    variant: variantProps = 'standard',
    ...other
  } = props;

  const inputComponent = native ? NativeSelectInput : SelectInput;

  const muiFormControl = useFormControl();
  const fcs = formControlState({
    props,
    muiFormControl,
    states: ['variant'],
  });

  const variant = fcs.variant || variantProps;

  const InputComponent =
    input ||
    {
      standard: <Input />,
      outlined: <OutlinedInput label={label} labelWidth={labelWidth} />,
      filled: <FilledInput />,
    }[variant];

  return React.cloneElement(InputComponent, {
    // Most of the logic is implemented in `SelectInput`.
    // The `Select` component is a simple API wrapper to expose something better to play with.
    inputComponent,
    inputProps: {
      children,
      IconComponent,
      variant,
      type: undefined, // We render a select. We can ignore the type provided by the `Input`.
      multiple,
      ...(native
        ? { id }
        : {
            autoWidth,
            displayEmpty,
            labelId,
            MenuProps,
            onClose,
            onOpen,
            open,
            renderValue,
            SelectDisplayProps: { id, ...SelectDisplayProps },
          }),
      ...inputProps,
      classes: inputProps
        ? mergeClasses({
            baseClasses: classes,
            newClasses: inputProps.classes,
            Component: Select,
          })
        : classes,
      ...(input ? input.props.inputProps : {}),
    },
    ref,
    ...other,
  });
});

Select.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * If `true`, the width of the popover will automatically be set according to the items inside the
   * menu, otherwise it will be at least the width of the select input.
   */
  autoWidth: PropTypes.bool,
  /**
   * The option elements to populate the select with.
   * Can be some `MenuItem` when `native` is false and `option` when `native` is true.
   *
   * ⚠️The `MenuItem` elements **must** be direct descendants when `native` is false.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * The default element value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, a value is displayed even if no items are selected.
   *
   * In order to display a meaningful value, a function should be passed to the `renderValue` prop which returns the value to be displayed when no items are selected.
   * You can only use it when the `native` prop is `false` (default).
   */
  displayEmpty: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType,
  /**
   * @ignore
   */
  id: PropTypes.string,
  /**
   * An `Input` element; does not have to be a material-ui specific `Input`.
   */
  input: PropTypes.element,
  /**
   * [Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#Attributes) applied to the `input` element.
   * When `native` is `true`, the attributes are applied on the `select` element.
   */
  inputProps: PropTypes.object,
  /**
   * See [OutlinedInput#label](/api/outlined-input/#props)
   */
  label: PropTypes.node,
  /**
   * The ID of an element that acts as an additional label. The Select will
   * be labelled by the additional label and the selected value.
   */
  labelId: PropTypes.string,
  /**
   * See [OutlinedInput#label](/api/outlined-input/#props)
   */
  labelWidth: PropTypes.number,
  /**
   * Props applied to the [`Menu`](/api/menu/) element.
   */
  MenuProps: PropTypes.object,
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * If `true`, the component will be using a native `select` element.
   */
  native: PropTypes.bool,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (any).
   * @param {object} [child] The react element that was selected when `native` is `false` (default).
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callba
...[24612 characters omitted]...
9-      const { getByRole } = render(<Select value="" />);
360-
361:      expect(getByRole('button')).not.to.have.attribute('aria-expanded');
362-    });
363-
364-    it('indicates that activating the button displays a listbox', () => {
365-      const { getByRole } = render(<Select value="" />);
366-
367:      expect(getByRole('button')).to.have.attribute('aria-haspopup', 'listbox');
368-    });
369-
370-    it('renders an element with listbox behavior', () => {
371-      const { getByRole } = render(<Select open value="" />);
372-
373-      expect(getByRole('listbox')).to.be.visible;
374-    });
375-
376-    specify('the listbox is focusable', () => {
377-      const { getByRole } = render(<Select open value="" />);
378-
379-      getByRole('listbox').focus();
--
405:      expect(getAllByRole('option')[1]).to.have.attribute('aria-selected', 'true');
406-    });
407-
408-    it('it will fallback to its content for the accessible name when it has no name', () => {
409-      const { getByRole } = render(<Select value="" />);
410-
411-      // TODO what is the accessible name actually?
412:      expect(getByRole('button')).to.have.attribute('aria-labelledby', ' ');
413-    });
414-
415-    it('is labelled by itself when it has a name', () => {
416-      const { getByRole } = render(<Select name="select" value="" />);
417-
418-      expect(getByRole('button')).to.have.attribute(
419:        'aria-labelledby',
420-        ` ${getByRole('button').getAttribute('id')}`,
421-      );
422-    });
423-
424-    it('is labelled by itself when it has an id which is preferred over name', () => {
425-      const { getAllByRole } = render(
426-        <React.Fragment>
427-          <span id="select-1-label">Chose first option:</span>
428:          <Select id="select-1" labelId="select-1-label" name="select" value="" />
429-          <span id="select-2-label">Chose second option:</span>
430:          <Select id="select-2" labelId="select-2-label" name="select" value="" />
431-        </React.Fragment>,
432-      );
433-
434-      const triggers = getAllByRole('button');
435-
436-      expect(triggers[0]).to.have.attribute(
437:        'aria-labelledby',
438-        `select-1-label ${triggers[0].getAttribute('id')}`,
439-      );
440-      expect(triggers[1]).to.have.attribute(
441:        'aria-labelledby',
442-        `select-2-label ${triggers[1].getAttribute('id')}`,
443-      );
444-    });
445-
446:    it('can be labelled by an additional element if its id is provided in `labelId`', () => {
447-      const { getByRole } = render(
448-        <React.Fragment>
449-          <span id="select-label">Choose one:</span>
450:          <Select labelId="select-label" name="select" value="" />
451-        </React.Fragment>,
452-      );
453-
454-      expect(getByRole('button')).to.have.attribute(
455:        'aria-labelledby',
456-        `select-label ${getByRole('button').getAttribute('id')}`,
457-      );
458-    });
459-
460-    specify('the list of options is not labelled by default', () => {
461-      const { getByRole } = render(<Select open value="" />);
462-
463:      expect(getByRole('listbox')).not.to.have.attribute('aria-labelledby');
464-    });
465-
466:    specify('the list of options can be labelled by providing `labelId`', () => {
467-      const { getByRole } = render(
468-        <React.Fragment>
469-          <span id="select-label">Choose one:</span>
470:          <Select labelId="select-label" open value="" />
471-        </React.Fragment>,
472-      );
473-
474:      expect(getByRole('listbox')).to.have.attribute('aria-labelledby', 'select-label');
475-    });
476-  });
477-
478:  describe('prop: readOnly', () => {
479-    it('should not trigger any event with readOnly', () => {
480-      const { getByRole, queryByRole } = render(
481-        <Select readOnly value="10">
482-          <MenuItem value={10}>Ten</MenuItem>
483-          <MenuItem value={20}>Twenty</MenuItem>
484-        </Select>,
485-        { baseElement: document.body },
486-      );
487-      getByRole('button').focus();
488-
489-      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
490-      expect(queryByRole('listbox')).not.to.be.ok;
--
497:  describe('prop: MenuProps', () => {
498-    let clock;
499-
500-    beforeEach(() => {
501-      clock = useFakeTimers();
502-    });
503-
504-    afterEach(() => {
505-      clock.restore();
506-    });
507-
508-    it('should apply additional props to the Menu component', () => {
509-      const onEntered = spy();
--
545:  describe('prop: SelectDisplayProps', () => {
546-    it('should apply additional props to trigger element', () => {
547-      const { getByRole } = render(
548-        <Select SelectDisplayProps={{ 'data-test': 'SelectDisplay' }} value="10">
549-          <MenuItem value="10">Ten</MenuItem>
550-        </Select>,
551-      );
552-
553-      expect(getByRole('button')).to.have.attribute('data-test', 'SelectDisplay');
554-    });
555-  });
556-
557:  describe('prop: displayEmpty', () => {
558-    it('should display the selected item even if its value is empty', () => {
559-      const { getByRole } = render(
560-        <Select value="" displayEmpty>
561-          <MenuItem value="">Ten</MenuItem>
562-          <MenuItem value={20}>Twenty</MenuItem>
563-          <MenuItem value={30}>Thirty</MenuItem>
564-        </Select>,
565-      );
566-
567-      expect(getByRole('button')).to.have.text('Ten');
568-    });
569-  });
--
571:  describe('prop: renderValue', () => {
572-    it('should use the prop to render the value', () => {
573-      const renderValue = (x) => `0b${x.toString(2)}`;
574-      const { getByRole } = render(
575-        <Select renderValue={renderValue} value={4}>
576-          <MenuItem value={2}>2</MenuItem>
577-          <MenuItem value={4}>4</MenuItem>
578-        </Select>,
579-      );
580-
581-      expect(getByRole('button')).to.have.text('0b100');
582-    });
583-  });
--
585:  describe('prop: open (controlled)', () => {
586-    let clock;
587-
588-    before(() => {
589-      clock = useFakeTimers();
590-    });
591-
592-    after(() => {
593-      clock.restore();
594-    });
595-
596-    it('should not focus on close controlled select', () => {
597-      function ControlledWrapper() {
--
700:  describe('prop: autoWidth', () => {
701-    it('should take the trigger width into account by default', () => {
702-      const { getByRole, getByTestId } = render(
703-        <Select MenuProps={{ PaperProps: { 'data-testid': 'paper' } }} value="">
704-          <MenuItem>Only</MenuItem>
705-        </Select>,
706-      );
707-      const button = getByRole('button');
708-      stub(button, 'clientWidth').get(() => 14);
709-
710-      fireEvent.mouseDown(button);
711-      expect(getByTestId('paper').style).to.have.property('minWidth', '14px');
712-    });
--
728:  describe('prop: multiple', () => {
729-    it('should serialize multiple select value', () => {
730-      const { container, getAllByRole } = render(
731-        <Select multiple open value={[10, 30]}>
732-          <MenuItem value={10}>Ten</MenuItem>
733-          <MenuItem value={20}>Twenty</MenuItem>
734-          <MenuItem value={30}>Thirty</MenuItem>
735-        </Select>,
736-      );
737-      const options = getAllByRole('option');
738-
739-      expect(container.querySelector('input')).to.have.property('value', '10,30');
740:      expect(options[0]).to.have.attribute('aria-selected', 'true');
741:      expect(options[1]).not.to.have.attribute('aria-selected', 'true');
742:      expect(options[2]).to.have.attribute('aria-selected', 'true');
743-    });
744-
745-    it('selects value based on their stringified equality when theyre not objects', () => {
746-      const { getAllByRole } = render(
747-        <Select multiple open value={['10', '20']}>
748-          <MenuItem value={10}>Ten</MenuItem>
749-          <MenuItem value={20}>Twenty</MenuItem>
750-          <MenuItem value={30}>Thirty</MenuItem>
751-        </Select>,
752-      );
753-      const options = getAllByRole('option');
754-
755:      expect(options[0]).to.have.attribute('aria-selected', 'true');
756:      expect(options[1]).to.have.attribute('aria-selected', 'true');
757:      expect(options[2]).not.to.have.attribute('aria-selected', 'true');
758-    });
759-
760-    it('selects values based on strict equlity if theyre objects', () => {
761-      const obj1 = { id: 1 };
762-      const obj2 = { id: 2 };
763-      const obj3 = { id: 3 };
764-      const { getAllByRole } = render(
765-        <Select multiple open value={[obj1, obj3]}>
766-          <MenuItem value={obj1}>ID: 1</MenuItem>
767-          <MenuItem value={obj2}>ID: 2</MenuItem>
768-          <MenuItem value={obj3}>ID: 3</MenuItem>
769-        </Select>,
--
773:      expect(options[0]).to.have.attribute('aria-selected', 'true');
774:      expect(options[1]).not.to.have.attribute('aria-selected', 'true');
775:      expect(options[2]).to.have.attribute('aria-selected', 'true');
776-    });
777-
778:    describe('errors', () => {
779-      beforeEach(() => {
780-        consoleErrorMock.spy();
781-      });
782-
783-      afterEach(() => {
784-        consoleErrorMock.reset();
785-      });
786-
787-      it('should throw if non array', function test() {
788-        if (!/jsdom/.test(window.navigator.userAgent)) {
789-          // can't catch render errors in the browser for unknown reason
790-          // tried try-catch + error boundary + window onError preventDefault
--
806:    describe('prop: onChange', () => {
807-      it('should call onChange when clicking an item', () => {
808-        function ControlledSelectInput(props) {
809-          // eslint-disable-next-line react/prop-types
810-          const { onChange } = props;
811-          const [values, clickedValue] = React.useReducer((currentValues, valueClicked) => {
812-            if (currentValues.indexOf(valueClicked) === -1) {
813-              return currentValues.concat(valueClicked);

~~~

#### 3. bash

~~~
cd /testbed; git log --oneline -S"aria-labelledby" -- packages/material-ui/src/Select packages/material-ui/src/TextField packages/material-ui/src/TablePagination; cat packages/material-ui/src/TextField/TextField.test.js; grep -n '"test\|"typescript\|"docs:api\|"lint\|"prettier' package.json
~~~

**Result 3**

~~~
exit code 0, 0.4s
ac5c1c1d0 [test] Assert accessible name (#18609)
fdafbc588 [Select] Add labelId to implement proper labelling (#17892)
import * as React from 'react';
import { expect } from 'chai';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '../test-utils/describeConformance';
import { createClientRender } from 'test/utils/createClientRender';
import FormControl from '../FormControl';
import Input from '../Input';
import OutlinedInput from '../OutlinedInput';
import TextField from './TextField';
import MenuItem from '../MenuItem';

describe('<TextField />', () => {
  let classes;
  let mount;
  const render = createClientRender();

  before(() => {
    classes = getClasses(<TextField />);
    mount = createMount({ strict: true });
  });

  describeConformance(<TextField />, () => ({
    classes,
    inheritComponent: FormControl,
    mount,
    refInstanceof: window.HTMLDivElement,
    skip: ['componentProp'],
    after: () => mount.cleanUp(),
  }));

  describe('structure', () => {
    it('should have an input as the only child', () => {
      const { getAllByRole } = render(<TextField />);

      expect(getAllByRole('textbox')).to.have.lengthOf(1);
    });

    it('should forward the multiline prop to Input', () => {
      const wrapper = mount(<TextField multiline />);

      expect(wrapper.find(Input).props()).to.have.property('multiline', true);
    });

    it('should forward the fullWidth prop to Input', () => {
      const wrapper = mount(<TextField fullWidth />);

      expect(wrapper.find(Input).props()).to.have.property('fullWidth', true);
    });
  });

  describe('with a label', () => {
    it('label the input', () => {
      const { getByLabelText } = render(<TextField id="labelled" label="Foo bar" />);

      expect(getByLabelText('Foo bar')).to.be.ok;
    });

    it('should apply the className to the label', () => {
      const { container } = render(
        <TextField id="labelled" label="Foo bar" InputLabelProps={{ className: 'foo' }} />,
      );

      expect(container.querySelector('label')).to.have.class('foo');
    });

    ['', undefined].forEach((label) => {
      it(`should not render empty (${label}) label element`, () => {
        const { container } = render(<TextField id="labelled" label={label} />);

        expect(container.querySelector('label')).to.be.null;
      });
    });
  });

  describe('with a helper text', () => {
    it('should apply the className to the FormHelperText', () => {
      const { getDescriptionOf, getByRole } = render(
        <TextField
          id="aria-test"
          helperText="Foo bar"
          FormHelperTextProps={{ className: 'foo' }}
        />,
      );

      expect(getDescriptionOf(getByRole('textbox'))).to.have.class('foo');
    });

    it('should add accessibility labels to the input', () => {
      const { getDescriptionOf, getByRole } = render(
        <TextField
          id="aria-test"
          helperText="Foo bar"
          FormHelperTextProps={{ className: 'foo' }}
        />,
      );

      expect(getDescriptionOf(getByRole('textbox'))).to.have.text('Foo bar');
    });
  });

  describe('with an outline', () => {
    it('should set outline props', () => {
      const { container, getAllByTestId } = render(
        <TextField
          InputProps={{ classes: { notchedOutline: 'notch' } }}
          label={<div data-testid="label">label</div>}
          required
          variant="outlined"
        />,
      );

      const [, fakeLabel] = getAllByTestId('label');
      const notch = container.querySelector('.notch legend');
      expect(notch).to.contain(fakeLabel);
      expect(notch).to.have.text('label\u00a0*');
    });

    it('should set shrink prop on outline from label', () => {
      const wrapper = mount(
        <TextField variant="outlined" InputLabelProps={{ shrink: true }} classes={{}} />,
      );

      expect(wrapper.find(OutlinedInput).props()).to.have.property('notched', true);
    });
  });

  describe('prop: InputProps', () => {
    it('should apply additional props to the Input component', () => {
      const { getByTestId } = render(
        <TextField InputProps={{ 'data-testid': 'InputComponent' }} />,
      );

      expect(getByTestId('InputComponent')).to.be.ok;
    });
  });

  describe('prop: select', () => {
    it('can render a <select /> when `native`', () => {
      const currencies = [
        { value: 'USD', label: '$' },
        { value: 'BTC', label: '฿' },
      ];

      const { container } = render(
        <TextField select SelectProps={{ native: true }}>
          {currencies.map((option) => (
            <option key={option.value} value={option.value}>
              {option.label}
            </option>
          ))}
        </TextField>,
      );

      const select = container.querySelector('select');
      expect(select).to.be.ok;
      expect(select.options).to.have.lengthOf(2);
    });

    it('associates the label with the <select /> when `native={true}` and `id`', () => {
      const { getByLabelText } = render(
        <TextField
          label="Currency:"
          id="labelled-select"
          select
          SelectProps={{ native: true }}
          value="$"
        >
          <option value="dollar">$</option>
        </TextField>,
      );

      expect(getByLabelText('Currency:')).to.have.property('value', 'dollar');
    });

    it('renders a combobox with the appropriate accessible name', () => {
      const { getByRole } = render(
        <TextField select id="my-select" label="Release: " value="stable">
          <MenuItem value="alpha">Alpha</MenuItem>
          <MenuItem value="beta">Beta</MenuItem>
          <MenuItem value="stable">Stable</MenuItem>
        </TextField>,
      );

      expect(getByRole('button')).to.have.accessibleName('Release: Stable');
    });

    it('creates an input[hidden] that has no accessible properties', () => {
      const { container } = render(
        <TextField select id="my-select" label="Release: " value="stable">
          <MenuItem value="stable">Stable</MenuItem>
        </TextField>,
      );

      const input = container.querySelector('input[type="hidden"]');
      expect(input).not.to.have.attribute('id');
      expect(input).not.to.have.attribute('aria-describedby');
    });
  });
});
9:    "docs:api": "rimraf ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api-docs",
26:    "lint": "eslint . --cache --report-unused-disable-directives",
27:    "lint:ci": "eslint . --report-unused-disable-directives",
28:    "lint:fix": "eslint . --cache --fix",
29:    "prettier": "node ./scripts/prettier.js",
30:    "prettier:all": "node ./scripts/prettier.js write",
34:    "test": "yarn lint && yarn typescript && yarn test:coverage",
35:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
36:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
37:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
38:    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
39:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
40:    "test:umd": "node packages/material-ui/test/umd/run.js",
41:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
42:    "test:watch": "yarn test:unit --watch",
43:    "typescript": "lerna run typescript --parallel"
126:    "prettier": "^2.0.1",
147:    "typescript": "^3.8.2",
148:    "typescript-to-proptypes": "^1.4.2",

~~~

#### 4. bash

~~~
cd /testbed; sed -n 225,480p packages/material-ui/src/Select/SelectInput.js; sed -n 50,215p packages/material-ui/src/TextField/TextField.js; cat packages/material-ui/src/Select/SelectInput.d.ts packages/material-ui/src/NativeSelect/NativeSelectInput.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
            'when using the `Select` component with `multiple`.',
        );
      }

      selected = value.some((v) => areEqualValues(v, child.props.value));
      if (selected && computeDisplay) {
        displayMultiple.push(child.props.children);
      }
    } else {
      selected = areEqualValues(value, child.props.value);
      if (selected && computeDisplay) {
        displaySingle = child.props.children;
      }
    }

    if (selected) {
      foundMatch = true;
    }

    return React.cloneElement(child, {
      'aria-selected': selected ? 'true' : undefined,
      onClick: handleItemClick(child),
      onKeyUp: (event) => {
        if (event.key === ' ') {
          // otherwise our MenuItems dispatches a click event
          // it's not behavior of the native <option> and causes
          // the select to close immediately since we open on space keydown
          event.preventDefault();
        }
        const { onKeyUp } = child.props;
        if (typeof onKeyUp === 'function') {
          onKeyUp(event);
        }
      },
      role: 'option',
      selected,
      value: undefined, // The value is most likely not a valid HTML attribute.
      'data-value': child.props.value, // Instead, we provide it as a data attribute.
    });
  });

  if (process.env.NODE_ENV !== 'production') {
    // eslint-disable-next-line react-hooks/rules-of-hooks
    React.useEffect(() => {
      if (!foundMatch && !multiple && value !== '') {
        const values = React.Children.toArray(children).map((child) => child.props.value);
        console.warn(
          [
            `Material-UI: you have provided an out-of-range value \`${value}\` for the select ${
              name ? `(name="${name}") ` : ''
            }component.`,
            "Consider providing a value that matches one of the available options or ''.",
            `The available values are ${
              values
                .filter((x) => x != null)
                .map((x) => `\`${x}\``)
                .join(', ') || '""'
            }.`,
          ].join('\n'),
        );
      }
    }, [foundMatch, children, multiple, name, value]);
  }

  if (computeDisplay) {
    display = multiple ? displayMultiple.join(', ') : displaySingle;
  }

  // Avoid performing a layout computation in the render method.
  let menuMinWidth = menuMinWidthState;

  if (!autoWidth && isOpenControlled && displayNode) {
    menuMinWidth = displayNode.clientWidth;
  }

  let tabIndex;
  if (typeof tabIndexProp !== 'undefined') {
    tabIndex = tabIndexProp;
  } else {
    tabIndex = disabled ? null : 0;
  }

  const buttonId = SelectDisplayProps.id || (name ? `mui-component-select-${name}` : undefined);

  return (
    <React.Fragment>
      <div
        className={clsx(
          classes.root, // TODO v5: merge root and select
          classes.select,
          classes.selectMenu,
          classes[variant],
          {
            [classes.disabled]: disabled,
          },
          className,
        )}
        ref={setDisplayNode}
        data-mui-test="SelectDisplay"
        tabIndex={tabIndex}
        role="button"
        aria-expanded={open ? 'true' : undefined}
        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
        aria-haspopup="listbox"
        onKeyDown={handleKeyDown}
        onMouseDown={disabled || readOnly ? null : handleMouseDown}
        onBlur={handleBlur}
        onFocus={onFocus}
        {...SelectDisplayProps}
        // The id is required for proper a11y
        id={buttonId}
      >
        {/* So the vertical align positioning algorithm kicks in. */}
        {isEmpty(display) ? (
          // eslint-disable-next-line react/no-danger
          <span dangerouslySetInnerHTML={{ __html: '&#8203;' }} />
        ) : (
          display
        )}
      </div>
      <input
        value={Array.isArray(value) ? value.join(',') : value}
        name={name}
        ref={inputRef}
        type="hidden"
        autoFocus={autoFocus}
        {...other}
      />
      <IconComponent
        className={clsx(classes.icon, classes[`icon${capitalize(variant)}`], {
          [classes.iconOpen]: open,
          [classes.disabled]: disabled,
        })}
      />
      <Menu
        id={`menu-${name || ''}`}
        anchorEl={displayNode}
        open={open}
        onClose={handleClose}
        {...MenuProps}
        MenuListProps={{
          'aria-labelledby': labelId,
          role: 'listbox',
          disableListWrap: true,
          ...MenuProps.MenuListProps,
        }}
        PaperProps={{
          ...MenuProps.PaperProps,
          style: {
            minWidth: menuMinWidth,
            ...(MenuProps.PaperProps != null ? MenuProps.PaperProps.style : null),
          },
        }}
      >
        {items}
      </Menu>
    </React.Fragment>
  );
});

SelectInput.propTypes = {
  /**
   * @ignore
   */
  autoFocus: PropTypes.bool,
  /**
   * If `true`, the width of the popover will automatically be set according to the items inside the
   * menu, otherwise it will be at least the width of the select input.
   */
  autoWidth: PropTypes.bool,
  /**
   * The option elements to populate the select with.
   * Can be some `<MenuItem>` elements.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the select element.
   */
  className: PropTypes.string,
  /**
   * The default element value. Use when the component is not controlled.
   */
  defaultValue: PropTypes.any,
  /**
   * If `true`, the select will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * If `true`, the selected item is displayed even if its value is empty.
   */
  displayEmpty: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType.isRequired,
  /**
   * Imperative handle implementing `{ value: T, node: HTMLElement, focus(): void }`
   * Equivalent to `ref`
   */
  inputRef: refType,
  /**
   * The ID of an element that acts as an additional label. The Select will
   * be labelled by the additional label and the selected value.
   */
  labelId: PropTypes.string,
  /**
   * Props applied to the [`Menu`](/api/menu/) element.
   */
  MenuProps: PropTypes.object,
  /**
   * If `true`, `value` must be an array and the menu will support multiple selections.
   */
  multiple: PropTypes.bool,
  /**
   * Name attribute of the `select` or hidden `input` element.
   */
  name: PropTypes.string,
  /**
   * @ignore
   */
  onBlur: PropTypes.func,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (any).
   * @param {object} [child] The react element that was selected.
   */
  onChange: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onClose: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * Callback fired when the component requests to be opened.
   * Use in controlled mode (see open).
   *
   * @param {object} event The event source of the callback.
   */
  onOpen: PropTypes.func,
  /**
   * Control `select` open state.
   */
  open: PropTypes.bool,
 *
 * For advanced cases, please look at the source of TextField by clicking on the
 * "Edit this page" button above. Consider either:
 *
 * - using the upper case props for passing values directly to the components
 * - using the underlying components directly as shown in the demos
 */
const TextField = React.forwardRef(function TextField(props, ref) {
  const {
    autoComplete,
    autoFocus = false,
    children,
    classes,
    className,
    color = 'primary',
    defaultValue,
    disabled = false,
    error = false,
    FormHelperTextProps,
    fullWidth = false,
    helperText,
    hiddenLabel,
    id,
    InputLabelProps,
    inputProps,
    InputProps,
    inputRef,
    label,
    multiline = false,
    name,
    onBlur,
    onChange,
    onFocus,
    placeholder,
    required = false,
    rows,
    rowsMax,
    select = false,
    SelectProps,
    type,
    value,
    variant = 'standard',
    ...other
  } = props;

  if (process.env.NODE_ENV !== 'production') {
    if (select && !children) {
      console.error(
        'Material-UI: `children` must be passed when using the `TextField` component with `select`.',
      );
    }
  }

  const InputMore = {};

  if (variant === 'outlined') {
    if (InputLabelProps && typeof InputLabelProps.shrink !== 'undefined') {
      InputMore.notched = InputLabelProps.shrink;
    }
    if (label) {
      InputMore.label = (
        <React.Fragment>
          {label}
          {required && '\u00a0*'}
        </React.Fragment>
      );
    }
  }
  if (select) {
    // unset defaults from textbox inputs
    if (!SelectProps || !SelectProps.native) {
      InputMore.id = undefined;
    }
    InputMore['aria-describedby'] = undefined;
  }

  const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
  const inputLabelId = label && id ? `${id}-label` : undefined;
  const InputComponent = variantComponent[variant];
  const InputElement = (
    <InputComponent
      aria-describedby={helperTextId}
      autoComplete={autoComplete}
      autoFocus={autoFocus}
      defaultValue={defaultValue}
      fullWidth={fullWidth}
      multiline={multiline}
      name={name}
      rows={rows}
      rowsMax={rowsMax}
      type={type}
      value={value}
      id={id}
      inputRef={inputRef}
      onBlur={onBlur}
      onChange={onChange}
      onFocus={onFocus}
      placeholder={placeholder}
      inputProps={inputProps}
      {...InputMore}
      {...InputProps}
    />
  );

  return (
    <FormControl
      className={clsx(classes.root, className)}
      disabled={disabled}
      error={error}
      fullWidth={fullWidth}
      hiddenLabel={hiddenLabel}
      ref={ref}
      required={required}
      color={color}
      variant={variant}
      {...other}
    >
      {label && (
        <InputLabel htmlFor={id} id={inputLabelId} {...InputLabelProps}>
          {label}
        </InputLabel>
      )}
      {select ? (
        <Select
          aria-describedby={helperTextId}
          id={id}
          labelId={inputLabelId}
          value={value}
          input={InputElement}
          {...SelectProps}
        >
          {children}
        </Select>
      ) : (
        InputElement
      )}
      {helperText && (
        <FormHelperText id={helperTextId} {...FormHelperTextProps}>
          {helperText}
        </FormHelperText>
      )}
    </FormControl>
  );
});

TextField.propTypes = {
  /**
   * This prop helps users to fill forms faster, especially on mobile devices.
   * The name can be confusing, as it's more like an autofill.
   * You can learn more about it [following the specification](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill).
   */
  autoComplete: PropTypes.string,
  /**
   * If `true`, the `input` element will be focused during the first mount.
   */
  autoFocus: PropTypes.bool,
  /**
   * @ignore
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
import * as React from 'react';
import { MenuProps } from '../Menu';

export interface SelectInputProps {
  autoFocus?: boolean;
  autoWidth: boolean;
  disabled?: boolean;
  IconComponent?: React.ElementType;
  inputRef?: (
    ref: HTMLSelectElement | { node: HTMLInputElement; value: SelectInputProps['value'] },
  ) => void;
  MenuProps?: Partial<MenuProps>;
  multiple: boolean;
  name?: string;
  native: boolean;
  onBlur?: React.FocusEventHandler<any>;
  onChange?: (
    event: React.ChangeEvent<{ name?: string; value: unknown }>,
    child: React.ReactNode,
  ) => void;
  onClose?: (event: React.ChangeEvent<{}>) => void;
  onFocus?: React.FocusEventHandler<any>;
  onOpen?: (event: React.ChangeEvent<{}>) => void;
  open?: boolean;
  readOnly?: boolean;
  renderValue?: (value: SelectInputProps['value']) => React.ReactNode;
  SelectDisplayProps?: React.HTMLAttributes<HTMLDivElement>;
  tabIndex?: number;
  value?: unknown;
  variant?: 'standard' | 'outlined' | 'filled';
}

declare const SelectInput: React.ComponentType<SelectInputProps>;

export default SelectInput;
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@material-ui/utils';
import capitalize from '../utils/capitalize';

/**
 * @ignore - internal component.
 */
const NativeSelectInput = React.forwardRef(function NativeSelectInput(props, ref) {
  const {
    classes,
    className,
    disabled,
    IconComponent,
    inputRef,
    variant = 'standard',
    ...other
  } = props;

  return (
    <React.Fragment>
      <select
        className={clsx(
          classes.root, // TODO v5: merge root and select
          classes.select,
          classes[variant],
          {
            [classes.disabled]: disabled,
          },
          className,
        )}
        disabled={disabled}
        ref={inputRef || ref}
        {...other}
      />
      {props.multiple ? null : (
        <IconComponent
          className={clsx(classes.icon, classes[`icon${capitalize(variant)}`], {
            [classes.disabled]: disabled,
          })}
        />
      )}
    </React.Fragment>
  );
});

NativeSelectInput.propTypes = {
  /**
   * The option elements to populate the select with.
   * Can be some `<option>` elements.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * The CSS class name of the select element.
   */
  className: PropTypes.string,
  /**
   * If `true`, the select will be disabled.
   */
  disabled: PropTypes.bool,
  /**
   * The icon that displays the arrow.
   */
  IconComponent: PropTypes.elementType.isRequired,
  /**
   * Use that prop to pass a ref to the native select element.
   * @deprecated
   */
  inputRef: refType,
  /**
   * @ignore
   */
  multiple: PropTypes.bool,
  /**
   * Name attribute of the `select` or hidden `input` element.
   */
  name: PropTypes.string,
  /**
   * Callback function fired when a menu item is selected.
   *
   * @param {object} event The event source of the callback.
   * You can pull out the new value by accessing `event.target.value` (string).
   */
  onChange: PropTypes.func,
  /**
   * The input value.
   */
  value: PropTypes.any,
  /**
   * The variant to use.
   */
  variant: PropTypes.oneOf(['standard', 'outlined', 'filled']),
};

export default NativeSelectInput;

~~~

#### 5. bash

~~~
cd /testbed; cat packages/material-ui/src/TablePagination/TablePagination.test.js packages/material-ui/test/integration/Select.test.js; ls packages/material-ui/test/integration; grep -rn "TablePagination" packages docs/src docs/pages/api-docs -l --include=*.js --include=*.ts* --include=*.md | grep -v node_modules|grep -v build/; grep -rn "useId\|unstable_useId" packages/*/src docs/src -l; cat packages/material-ui/src/utils/unstable_useId.js; ls packages/material-ui/src/utils; cat packages/material-ui/src/TablePagination/TablePagination.d.ts
~~~

**Result 5**

~~~
exit code 0, 0.4s
import * as React from 'react';
import { expect, assert } from 'chai';
import PropTypes from 'prop-types';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import { fireEvent, createClientRender } from 'test/utils/createClientRender';
import describeConformance from '../test-utils/describeConformance';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import Select from '../Select';
import IconButton from '../IconButton';
import TableFooter from '../TableFooter';
import TableCell from '../TableCell';
import Typography from '../Typography';
import TableRow from '../TableRow';
import TablePagination from './TablePagination';

describe('<TablePagination />', () => {
  const noop = () => {};
  let classes;
  let mount;
  const render = createClientRender();

  function mountInTable(node) {
    const wrapper = mount(
      <table>
        <tbody>
          <tr>{node}</tr>
        </tbody>
      </table>,
    );
    return wrapper.find('tr').childAt(0);
  }

  before(() => {
    classes = getClasses(
      <TablePagination count={1} onChangePage={() => {}} page={0} rowsPerPage={10} />,
    );
  });

  beforeEach(() => {
    // StrictModeViolation: test uses #html()()
    mount = createMount({ strict: false });
  });

  afterEach(() => {
    mount.cleanUp();
  });

  describeConformance(
    <TablePagination count={1} onChangePage={() => {}} page={0} rowsPerPage={10} />,
    () => ({
      classes,
      inheritComponent: TableCell,
      mount: mountInTable,
      refInstanceof: window.HTMLTableCellElement,
      // can only use `td` in a tr so we just fake a different component
      testComponentPropWith: (props) => <td {...props} />,
    }),
  );

  describe('mount', () => {
    it('should use the labelDisplayedRows callback', () => {
      let labelDisplayedRowsCalled = false;
      function labelDisplayedRows({ from, to, count, page }) {
        labelDisplayedRowsCalled = true;
        assert.strictEqual(from, 11);
        assert.strictEqual(to, 20);
        assert.strictEqual(count, 42);
        assert.strictEqual(page, 1);
        return `Page ${page}`;
      }

      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={42}
                page={1}
                onChangePage={noop}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
                labelDisplayedRows={labelDisplayedRows}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );
      assert.strictEqual(labelDisplayedRowsCalled, true);
      assert.strictEqual(wrapper.html().includes('Page 1'), true);
    });

    it('should use labelRowsPerPage', () => {
      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={1}
                page={0}
                onChangePage={noop}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
                labelRowsPerPage="Zeilen pro Seite:"
              />
            </TableRow>
          </TableFooter>
        </table>,
      );
      assert.strictEqual(wrapper.html().includes('Zeilen pro Seite:'), true);
    });

    it('should disable the back button on the first page', () => {
      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={11}
                page={0}
                onChangePage={noop}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const backButton = wrapper.find(IconButton).at(0);
      const nextButton = wrapper.find(IconButton).at(1);
      assert.strictEqual(backButton.props().disabled, true);
      assert.strictEqual(nextButton.props().disabled, false);
    });

    it('should disable the next button on the last page', () => {
      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={11}
                page={1}
                onChangePage={noop}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const backButton = wrapper.find(IconButton).at(0);
      const nextButton = wrapper.find(IconButton).at(1);
      assert.strictEqual(backButton.props().disabled, false);
      assert.strictEqual(nextButton.props().disabled, true);
    });

    it('should handle next button clicks properly', () => {
      let page = 1;
      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={30}
                page={page}
                onChangePage={(event, nextPage) => {
                  page = nextPage;
                }}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const nextButton = wrapper.find(IconButton).at(1);
      nextButton.simulate('click');
      assert.strictEqual(page, 2);
    });

    it('should handle back button clicks properly', () => {
      let page = 1;
      const wrapper = mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={30}
                page={page}
                onChangePage={(event, nextPage) => {
                  page = nextPage;
                }}
                onChangeRowsPerPage={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const nextButton = wrapper.find(IconButton).at(0);
      nextButton.simulate('click');
      assert.strictEqual(page, 0);
    });


...[4143 characters omitted]...
              <em>None</em>
            </MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
            <MenuItem value={20}>Twenty</MenuItem>
            <MenuItem value={30}>Thirty</MenuItem>
          </Select>
        </Dialog>
      );
    }

    /**
     * @type {ReturnType<typeof useFakeTimers>}
     */
    let clock;
    beforeEach(() => {
      clock = useFakeTimers();
    });

    afterEach(() => {
      clock.restore();
    });

    it('should focus the selected item', () => {
      const { getByTestId, getAllByRole, getByRole, queryByRole } = render(<SelectAndDialog />);

      const trigger = getByRole('button');
      // Let's open the select component
      // in the browser user click also focuses
      fireEvent.mouseDown(trigger);

      const options = getAllByRole('option');
      expect(options[1]).to.have.focus;

      // Now, let's close the select component
      getByTestId('select-backdrop').click();
      clock.tick(0);

      expect(queryByRole('listbox')).to.be.null;
      expect(trigger).to.have.focus;
    });

    it('should be able to change the selected item', () => {
      const { getAllByRole, getByRole, queryByRole } = render(<SelectAndDialog />);

      const trigger = getByRole('button');
      expect(trigger).to.have.accessibleName('Ten');
      // Let's open the select component
      // in the browser user click also focuses
      fireEvent.mouseDown(trigger);

      const options = getAllByRole('option');
      expect(options[1]).to.have.focus;

      // Now, let's close the select component
      options[2].click();
      clock.tick(0);

      expect(queryByRole('listbox')).to.be.null;
      expect(trigger).to.have.focus;
      expect(trigger).to.have.text('Twenty');
    });
  });

  describe('with label', () => {
    it('requires `id` and `labelId` for a proper accessible name', () => {
      const { getByRole } = render(
        <FormControl>
          <InputLabel id="label">Age</InputLabel>
          <Select id="input" labelId="label" value="10">
            <MenuItem value="">none</MenuItem>
            <MenuItem value="10">Ten</MenuItem>
          </Select>
        </FormControl>,
      );

      expect(getByRole('button')).to.have.accessibleName('Age Ten');
    });

    // we're somewhat abusing "focus" here. What we're actually interested in is
    // displaying it as "active". WAI-ARIA authoring practices do not consider the
    // the trigger part of the widget while a native <select /> will outline the trigger
    // as well
    it('is displayed as focused while open', () => {
      const { getByTestId, getByRole } = render(
        <FormControl>
          <InputLabel classes={{ focused: 'focused-label' }} data-testid="label">
            Age
          </InputLabel>
          <Select value="">
            <MenuItem value="">none</MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
          </Select>
        </FormControl>,
      );

      const trigger = getByRole('button');
      trigger.focus();
      fireEvent.keyDown(document.activeElement, { key: 'Enter' });

      expect(getByTestId('label')).to.have.class('focused-label');
    });

    it('does not stays in an active state if an open action did not actually open', () => {
      // test for https://github.com/mui-org/material-ui/issues/17294
      // we used to set a flag to stop blur propagation when we wanted to open the
      // select but never considered what happened if the select never opened
      const { container, getByRole } = render(
        <FormControl>
          <InputLabel classes={{ focused: 'focused-label' }} htmlFor="age-simple">
            Age
          </InputLabel>
          <Select inputProps={{ id: 'age' }} open={false} value="">
            <MenuItem value="">none</MenuItem>
            <MenuItem value={10}>Ten</MenuItem>
          </Select>
        </FormControl>,
      );

      getByRole('button').focus();

      expect(container.querySelector('[for="age-simple"]')).to.have.class('focused-label');

      fireEvent.keyDown(document.activeElement, { key: 'Enter' });

      expect(container.querySelector('[for="age-simple"]')).to.have.class('focused-label');

      getByRole('button').blur();

      expect(container.querySelector('[for="age-simple"]')).not.to.have.class('focused-label');
    });
  });
});
Menu.test.js
MenuList.test.js
NestedMenu.test.js
Select.test.js
TableCell.test.js
TableRow.test.js
packages/material-ui-codemod/src/v1.0.0/import-path.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/expected.js
packages/material-ui-codemod/src/v1.0.0/import-path.test/actual.js
packages/material-ui-codemod/src/v4.0.0/optimal-imports.test/expected.js
packages/material-ui-codemod/src/v4.0.0/optimal-imports.test/actual.js
packages/material-ui-codemod/src/v4.0.0/top-level-imports.test/expected.js
packages/material-ui-codemod/src/v4.0.0/top-level-imports.test/actual.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/locale/index.js
packages/material-ui/src/index.js
packages/material-ui/src/styles/props.d.ts
packages/material-ui/src/styles/overrides.d.ts
packages/material-ui/src/TablePagination/index.d.ts
packages/material-ui/src/TablePagination/index.js
packages/material-ui/src/TablePagination/TablePaginationActions.js
packages/material-ui/src/TablePagination/TablePagination.d.ts
packages/material-ui/src/TablePagination/TablePaginationActions.d.ts
packages/material-ui/src/TablePagination/TablePagination.spec.tsx
packages/material-ui/src/TablePagination/TablePagination.test.js
packages/material-ui/src/TablePagination/TablePagination.js
packages/material-ui/test/typescript/components.spec.tsx
docs/src/pages/guides/migration-v3/migration-v3-fr.md
docs/src/pages/guides/migration-v3/migration-v3-de.md
docs/src/pages/guides/migration-v3/migration-v3-aa.md
docs/src/pages/guides/migration-v3/migration-v3-ja.md
docs/src/pages/guides/migration-v3/migration-v3-zh.md
docs/src/pages/guides/migration-v3/migration-v3-es.md
docs/src/pages/guides/migration-v3/migration-v3-ru.md
docs/src/pages/guides/migration-v3/migration-v3-pt.md
docs/src/pages/guides/migration-v3/migration-v3.md
docs/src/pages/guides/localization/Locales.js
docs/src/pages/guides/localization/Locales.tsx
docs/src/pages/components/tables/tables-fr.md
docs/src/pages/components/tables/tables.md
docs/src/pages/components/tables/tables-ja.md
docs/src/pages/components/tables/tables-ru.md
docs/src/pages/components/tables/CustomPaginationActionsTable.js
docs/src/pages/components/tables/tables-zh.md
docs/src/pages/components/tables/tables-de.md
docs/src/pages/components/tables/EnhancedTable.tsx
docs/src/pages/components/tables/StickyHeadTable.tsx
docs/src/pages/components/tables/EnhancedTable.js
docs/src/pages/components/tables/tables-es.md
docs/src/pages/components/tables/CustomPaginationActionsTable.tsx
docs/src/pages/components/tables/StickyHeadTable.js
docs/src/pages/components/tables/tables-pt.md
docs/pages/api-docs/table-pagination.md
/usr/bin/cat: packages/material-ui/src/utils/unstable_useId.js: No such file or directory
capitalize.d.ts
capitalize.js
capitalize.test.js
createChainedFunction.d.ts
createChainedFunction.js
createSvgIcon.d.ts
createSvgIcon.js
debounce.js
debounce.test.js
deprecatedPropType.js
deprecatedPropType.test.js
focusVisible.js
focusVisible.test.js
getScrollbarSize.js
index.d.ts
index.js
index.test.js
isMuiElement.d.ts
isMuiElement.js
ownerDocument.js
ownerWindow.d.ts
ownerWindow.js
requirePropFactory.d.ts
requirePropFactory.js
requirePropFactory.test.js
scrollLeft.js
setRef.d.ts
setRef.js
unsupportedProp.js
unsupportedProp.test.js
useControlled.d.ts
useControlled.js
useControlled.test.js
useEventCallback.js
useForkRef.d.ts
useForkRef.js
import * as React from 'react';
import { OverridableComponent, OverrideProps } from '../OverridableComponent';
import { Omit } from '@material-ui/types';
import { TablePaginationActionsProps } from './TablePaginationActions';
import { TableCellProps } from '../TableCell';
import { IconButtonProps } from '../IconButton';
import { SelectProps } from '../Select';

export interface LabelDisplayedRowsArgs {
  from: number;
  to: number;
  count: number;
  page: number;
}

export interface TablePaginationTypeMap<P, D extends React.ElementType> {
  props: P &
    TablePaginationBaseProps & {
      ActionsComponent?: React.ElementType<TablePaginationActionsProps>;
      backIconButtonProps?: Partial<IconButtonProps>;
      count: number;
      labelDisplayedRows?: (paginationInfo: LabelDisplayedRowsArgs) => React.ReactNode;
      labelRowsPerPage?: React.ReactNode;
      nextIconButtonProps?: Partial<IconButtonProps>;
      onChangePage: (event: React.MouseEvent<HTMLButtonElement> | null, page: number) => void;
      onChangeRowsPerPage?: React.ChangeEventHandler<HTMLTextAreaElement | HTMLInputElement>;
      page: number;
      rowsPerPage: number;
      rowsPerPageOptions?: Array<number | { value: number; label: string }>;
      SelectProps?: Partial<SelectProps>;
    };
  defaultComponent: D;
  classKey: TablePaginationClassKey;
}

/**
 * A `TableCell` based component for placing inside `TableFooter` for pagination.
 * Demos:
 *
 * - [Tables](https://material-ui.com/components/tables/)
 *
 * API:
 *
 * - [TablePagination API](https://material-ui.com/api/table-pagination/)
 * - inherits [TableCell API](https://material-ui.com/api/table-cell/)
 */
declare const TablePagination: OverridableComponent<TablePaginationTypeMap<
  {},
  React.ComponentType<TablePaginationBaseProps>
>>;

export type TablePaginationClassKey =
  | 'root'
  | 'toolbar'
  | 'spacer'
  | 'menuItem'
  | 'caption'
  | 'input'
  | 'selectRoot'
  | 'select'
  | 'selectIcon'
  | 'actions';

export type TablePaginationBaseProps = Omit<TableCellProps, 'classes' | 'component'>;

export type TablePaginationProps<
  D extends React.ElementType = React.ComponentType<TablePaginationBaseProps>,
  P = {}
> = OverrideProps<TablePaginationTypeMap<P, D>, D>;

export default TablePagination;

~~~

#### 6. bash

~~~
cd /testbed; git show ac5c1c1d0 fdafbc588 --stat | cat; git show fdafbc588 -- packages | head -300; sed -n 335,412p packages/material-ui/src/Select/Select.test.js; grep -rn "aria-labelledby" packages/*/src --include=*.js | grep -v test.js; grep -n "ccessib" -A25 docs/src/pages/components/selects/selects.md
~~~

**Result 6**

~~~
exit code 0, 0.3s
commit ac5c1c1d05987f020e2f31ec73eed8bbd35b6032
Author: [author removed]
Date:   Fri Nov 29 11:35:10 2019 +0100

    [test] Assert accessible name (#18609)

 package.json                                       |  1 +
 .../src/Autocomplete/Autocomplete.test.js          |  8 +--
 packages/material-ui/src/Chip/Chip.test.js         |  3 +-
 packages/material-ui/src/Select/Select.test.js     |  1 +
 .../material-ui/src/TextField/TextField.test.js    |  9 +--
 .../material-ui/test/integration/Select.test.js    | 26 +++++---
 test/utils/createDOM.js                            |  9 ++-
 test/utils/init.d.ts                               |  7 +++
 test/utils/initMatchers.js                         | 73 ++++++++++++++++++++++
 yarn.lock                                          |  5 ++
 10 files changed, 120 insertions(+), 22 deletions(-)

commit fdafbc588a53723f17d7985bf1ee31c7d0392c43
Author: [author removed]
Date:   Thu Oct 24 12:55:52 2019 +0200

    [Select] Add labelId to implement proper labelling (#17892)

 docs/pages/api/select.md                           |   1 +
 .../components/selects/ControlledOpenSelect.js     |   8 +-
 .../components/selects/ControlledOpenSelect.tsx    |   8 +-
 .../pages/components/selects/CustomizedSelects.js  |  15 ++-
 .../pages/components/selects/CustomizedSelects.tsx |  15 ++-
 docs/src/pages/components/selects/DialogSelect.js  |  34 ++---
 docs/src/pages/components/selects/DialogSelect.tsx |  36 +++--
 .../src/pages/components/selects/MultipleSelect.js |  18 ++-
 .../pages/components/selects/MultipleSelect.tsx    |  18 ++-
 docs/src/pages/components/selects/SimpleSelect.js  | 147 ++++++++------------
 docs/src/pages/components/selects/SimpleSelect.tsx | 149 ++++++++-------------
 docs/src/pages/components/selects/selects.md       |  23 ++++
 packages/material-ui/src/Select/Select.d.ts        |   1 +
 packages/material-ui/src/Select/Select.js          |  14 +-
 packages/material-ui/src/Select/Select.test.js     |  70 +++++++++-
 packages/material-ui/src/Select/SelectInput.js     |  17 ++-
 packages/material-ui/src/TextField/TextField.js    |  17 ++-
 .../material-ui/src/TextField/TextField.test.js    |  32 +++++
 18 files changed, 358 insertions(+), 265 deletions(-)
commit fdafbc588a53723f17d7985bf1ee31c7d0392c43
Author: [author removed]
Date:   Thu Oct 24 12:55:52 2019 +0200

    [Select] Add labelId to implement proper labelling (#17892)

diff --git a/packages/material-ui/src/Select/Select.d.ts b/packages/material-ui/src/Select/Select.d.ts
index d5f7ddf81..a3157bec4 100644
--- a/packages/material-ui/src/Select/Select.d.ts
+++ b/packages/material-ui/src/Select/Select.d.ts
@@ -11,6 +11,7 @@ export interface SelectProps
   displayEmpty?: boolean;
   IconComponent?: React.ElementType;
   input?: React.ReactNode;
+  labelId?: string;
   labelWidth?: number;
   MenuProps?: Partial<MenuProps>;
   multiple?: boolean;
diff --git a/packages/material-ui/src/Select/Select.js b/packages/material-ui/src/Select/Select.js
index 14d8cadb3..1300862d6 100644
--- a/packages/material-ui/src/Select/Select.js
+++ b/packages/material-ui/src/Select/Select.js
@@ -21,8 +21,10 @@ const Select = React.forwardRef(function Select(props, ref) {
     classes,
     displayEmpty = false,
     IconComponent = ArrowDropDownIcon,
+    id,
     input,
     inputProps,
+    labelId,
     MenuProps,
     multiple = false,
     native = false,
@@ -71,12 +73,13 @@ const Select = React.forwardRef(function Select(props, ref) {
         : {
             autoWidth,
             displayEmpty,
+            labelId,
             MenuProps,
             onClose,
             onOpen,
             open,
             renderValue,
-            SelectDisplayProps,
+            SelectDisplayProps: { id, ...SelectDisplayProps },
           }),
       ...inputProps,
       classes: inputProps
@@ -122,6 +125,10 @@ Select.propTypes = {
    * The icon that displays the arrow.
    */
   IconComponent: PropTypes.elementType,
+  /**
+   * @ignore
+   */
+  id: PropTypes.string,
   /**
    * An `Input` element; does not have to be a material-ui specific `Input`.
    */
@@ -131,6 +138,11 @@ Select.propTypes = {
    * When `native` is `true`, the attributes are applied on the `select` element.
    */
   inputProps: PropTypes.object,
+  /**
+   * The idea of an element that acts as an additional label. The Select will
+   * be labelled by the additional label and the selected value.
+   */
+  labelId: PropTypes.string,
   /**
    * The label width to be used on OutlinedInput.
    * This prop is required when the `variant` prop is `outlined`.
diff --git a/packages/material-ui/src/Select/Select.test.js b/packages/material-ui/src/Select/Select.test.js
index 44c74091a..4a4784638 100644
--- a/packages/material-ui/src/Select/Select.test.js
+++ b/packages/material-ui/src/Select/Select.test.js
@@ -408,6 +408,74 @@ describe('<Select />', () => {

       expect(getAllByRole('option')[1]).to.have.attribute('aria-selected', 'true');
     });
+
+    it('it will fallback to its content for the accessible name when it has no name', () => {
+      const { getByRole } = render(<Select value="" />);
+
+      expect(getByRole('button')).to.have.attribute('aria-labelledby', ' ');
+    });
+
+    it('is labelled by itself when it has a name', () => {
+      const { getByRole } = render(<Select name="select" value="" />);
+
+      expect(getByRole('button')).to.have.attribute(
+        'aria-labelledby',
+        ` ${getByRole('button').getAttribute('id')}`,
+      );
+    });
+
+    it('is labelled by itself when it has an id which is preferred over name', () => {
+      const { getAllByRole } = render(
+        <React.Fragment>
+          <span id="select-1-label">Chose first option:</span>
+          <Select id="select-1" labelId="select-1-label" name="select" value="" />
+          <span id="select-2-label">Chose second option:</span>

...[1754 characters omitted]...
{
       const { getByRole } = render(<Select name="foo" value="" />);

-      expect(getByRole('button')).to.have.attribute('id', 'select-foo');
+      expect(getByRole('button')).to.have.attribute('id', 'mui-component-select-foo');
     });
   });
 });
diff --git a/packages/material-ui/src/Select/SelectInput.js b/packages/material-ui/src/Select/SelectInput.js
index 9b42a632c..8e3f63172 100644
--- a/packages/material-ui/src/Select/SelectInput.js
+++ b/packages/material-ui/src/Select/SelectInput.js
@@ -31,6 +31,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     className,
     disabled,
     displayEmpty,
+    labelId,
     IconComponent,
     inputRef: inputRefProp,
     MenuProps = {},
@@ -45,7 +46,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     readOnly,
     renderValue,
     required,
-    SelectDisplayProps,
+    SelectDisplayProps = {},
     tabIndex: tabIndexProp,
     // catching `type` from Input which makes no sense for SelectInput
     type,
@@ -264,6 +265,8 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
     tabIndex = disabled ? null : 0;
   }

+  const buttonId = SelectDisplayProps.id || (name ? `mui-component-select-${name}` : undefined);
+
   return (
     <React.Fragment>
       <div
@@ -282,15 +285,15 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
         tabIndex={tabIndex}
         role="button"
         aria-expanded={open ? 'true' : undefined}
+        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
         aria-haspopup="listbox"
-        aria-owns={open ? `menu-${name || ''}` : undefined}
         onKeyDown={handleKeyDown}
         onClick={disabled || readOnly ? null : handleClick}
         onBlur={handleBlur}
         onFocus={onFocus}
-        // The id can help with end-to-end testing automation.
-        id={name ? `select-${name}` : undefined}
         {...SelectDisplayProps}
+        // The id is required for proper a11y
+        id={buttonId}
       >
         {/* So the vertical align positioning algorithm kicks in. */}
         {isEmpty(display) ? (
@@ -316,6 +319,7 @@ const SelectInput = React.forwardRef(function SelectInput(props, ref) {
         onClose={handleClose}
         {...MenuProps}
         MenuListProps={{
+          'aria-labelledby': labelId,
           role: 'listbox',
           disableListWrap: true,
           ...MenuProps.MenuListProps,
@@ -375,6 +379,11 @@ SelectInput.propTypes = {
    * Equivalent to `ref`
    */
   inputRef: refType,
+  /**
+   * The idea of an element that acts as an additional label. The Select will
+   * be labelled by the additional label and the selected value.
+   */
+  labelId: PropTypes.string,
   /**
    * Props applied to the [`Menu`](/api/menu/) element.
    */
diff --git a/packages/material-ui/src/TextField/TextField.js b/packages/material-ui/src/TextField/TextField.js
index b739e8dab..0f89f9678 100644
--- a/packages/material-ui/src/TextField/TextField.js
+++ b/packages/material-ui/src/TextField/TextField.js
@@ -118,8 +118,14 @@ const TextField = React.forwardRef(function TextField(props, ref) {

     InputMore.labelWidth = labelWidth;
   }
+  if (select) {
+    // unset defaults from textbox inputs
+    InputMore.id = undefined;
+    InputMore['aria-describedby'] = undefined;
+  }

   const helperTextId = helperText && id ? `${id}-helper-text` : undefined;
+  const inputLabelId = label && id ? `${id}-label` : undefined;
   const InputComponent = variantComponent[variant];
   const InputElement = (
     <InputComponent
@@ -158,12 +164,19 @@ const TextField = React.forwardRef(function TextField(props, ref) {
       {...other}
     >
       {label && (
-        <InputLabel htmlFor={id} ref={labelRef} {...InputLabelProps}>
+        <InputLabel htmlFor={id} ref={labelRef} id={inputLabelId} {...InputLabelProps}>
           {label}
         </InputLabel>
       )}
       {select ? (
-        <Select aria-describedby={helperTextId} value={value} input={InputElement} {...SelectProps}>
+        <Select
+          aria-describedby={helperTextId}
+          id={id}
+          labelId={inputLabelId}
+          value={value}
+          input={InputElement}
+          {...SelectProps}
+        >
           {children}
         </Select>
       ) : (
diff --git a/packages/material-ui/src/TextField/TextField.test.js b/packages/material-ui/src/TextField/TextField.test.js
index 1d27f6501..238d350f5 100644
--- a/packages/material-ui/src/TextField/TextField.test.js
+++ b/packages/material-ui/src/TextField/TextField.test.js
@@ -7,6 +7,7 @@ import FormControl from '../FormControl';
 import Input from '../Input';
 import OutlinedInput from '../OutlinedInput';
 import TextField from './TextField';
+import MenuItem from '../MenuItem';

 describe('<TextField />', () => {
   let classes;
@@ -134,5 +135,36 @@ describe('<TextField />', () => {
       expect(select).to.be.ok;
       expect(select.querySelectorAll('option')).to.have.lengthOf(2);
     });
+
+    it('renders a combobox with the appropriate accessible name', () => {
+      const { getByRole } = render(
+        <TextField select id="my-select" label="Release: " value="stable">
+          <MenuItem value="alpha">Alpha</MenuItem>
+          <MenuItem value="beta">Beta</MenuItem>
+          <MenuItem value="stable">Stable</MenuItem>
+        </TextField>,
+      );
+
+      const label = getByRole('button')
+        .getAttribute('aria-labelledby')
+        .split(' ')
+        .map(idref => document.getElementById(idref))
+        .reduce((partial, element) => `${partial} ${element.textContent}`, '');
    });

    it('should present an SVG icon', () => {
      const { container } = render(
        <Select native value={1}>
          <option value={0}>Zero</option>
          <option value={1}>One</option>
          <option value={2}>Two</option>
        </Select>,
      );
      expect(container.querySelector('svg')).to.be.visible;
    });
  });

  describe('accessibility', () => {
    it('sets aria-expanded="true" when the listbox is displayed', () => {
      // since we make the rest of the UI inaccessible when open this doesn't
      // technically matter. This is only here in case we keep the rest accessible
      const { getByRole } = render(<Select open value="" />);

      expect(getByRole('button', { hidden: true })).to.have.attribute('aria-expanded', 'true');
    });

    specify('aria-expanded is not present if the listbox isnt displayed', () => {
      const { getByRole } = render(<Select value="" />);

      expect(getByRole('button')).not.to.have.attribute('aria-expanded');
    });

    it('indicates that activating the button displays a listbox', () => {
      const { getByRole } = render(<Select value="" />);

      expect(getByRole('button')).to.have.attribute('aria-haspopup', 'listbox');
    });

    it('renders an element with listbox behavior', () => {
      const { getByRole } = render(<Select open value="" />);

      expect(getByRole('listbox')).to.be.visible;
    });

    specify('the listbox is focusable', () => {
      const { getByRole } = render(<Select open value="" />);

      getByRole('listbox').focus();

      expect(getByRole('listbox')).to.have.focus;
    });

    it('identifies each selectable element containing an option', () => {
      const { getAllByRole } = render(
        <Select open value="">
          <MenuItem value="1">First</MenuItem>
          <MenuItem value="2">Second</MenuItem>
        </Select>,
      );

      const options = getAllByRole('option');
      expect(options[0]).to.have.text('First');
      expect(options[1]).to.have.text('Second');
    });

    it('indicates the selected option', () => {
      const { getAllByRole } = render(
        <Select open value="2">
          <MenuItem value="1">First</MenuItem>
          <MenuItem value="2">Second</MenuItem>
        </Select>,
      );

      expect(getAllByRole('option')[1]).to.have.attribute('aria-selected', 'true');
    });

    it('it will fallback to its content for the accessible name when it has no name', () => {
      const { getByRole } = render(<Select value="" />);

      // TODO what is the accessible name actually?
      expect(getByRole('button')).to.have.attribute('aria-labelledby', ' ');
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js:948:      'aria-labelledby': `${id}-label`,
packages/material-ui/src/Slider/Slider.js:339:    'aria-labelledby': ariaLabelledby,
packages/material-ui/src/Slider/Slider.js:760:              aria-labelledby={ariaLabelledby}
packages/material-ui/src/Slider/Slider.js:799:  'aria-labelledby': PropTypes.string,
packages/material-ui/src/Select/SelectInput.js:327:        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}
packages/material-ui/src/Select/SelectInput.js:366:          'aria-labelledby': labelId,
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:141:        <div aria-labelledby={summary.props.id} id={summary.props['aria-controls']} role="region">
packages/material-ui/src/Dialog/Dialog.js:171:    'aria-labelledby': ariaLabelledby,
packages/material-ui/src/Dialog/Dialog.js:245:            aria-labelledby={ariaLabelledby}
packages/material-ui/src/Dialog/Dialog.js:278:  'aria-labelledby': PropTypes.string,
70:## Accessibility
71-
72-To properly label your `Select` input you need an extra element with an `id` that contains a label.
73-That `id` needs to match the `labelId` of the `Select` e.g.
74-
75-```jsx
76-<InputLabel id="label">Age</InputLabel>
77-<Select labelId="label" id="select" value="20">
78-  <MenuItem value="10">Ten</MenuItem>
79-  <MenuItem value="20">Twenty</MenuItem>
80-</Select>
81-```
82-
83-Alternatively a `TextField` with an `id` and `label` creates the proper markup and
84-ids for you:
85-
86-```jsx
87-<TextField id="select" label="Age" value="20" select>
88-  <MenuItem value="10">Ten</MenuItem>
89-  <MenuItem value="20">Twenty</MenuItem>
90-</TextField>
91-```

~~~

**Solver note**

~~~
The flagged error traces to two gaps: SelectInput emits an empty aria-labelledby when it has no label or id, and TablePagination doesn't link its label to the select. I'm checking how ids are generated before writing the tests.


~~~

#### 7. bash (JSON string)

~~~
"cd /testbed; grep -rn \"Math.random\" packages/material-ui/src packages/material-ui-lab/src --include=*.js -B8 -A6; tail -75 packages/material-ui/src/TablePagination/TablePagination.test.js; cat test/utils/initMatchers.js packages/material-ui/src/utils/index.js packages/material-ui/src/utils/index.test.js packages/material-ui/src/utils/useForkRef.d.ts; cat docs/src/pages/components/tables/CustomPaginationActionsTable.js | grep -n SelectProps -A5; ls packages/material-ui/src/internal; cat packages/material-ui/package.json | grep -n '\"typescript' "
~~~

**Result 7**

~~~
exit code 0, 0.3s
packages/material-ui/src/Tooltip/Tooltip.js-249-  React.useEffect(() => {
packages/material-ui/src/Tooltip/Tooltip.js-250-    if (!open || defaultId) {
packages/material-ui/src/Tooltip/Tooltip.js-251-      return;
packages/material-ui/src/Tooltip/Tooltip.js-252-    }
packages/material-ui/src/Tooltip/Tooltip.js-253-
packages/material-ui/src/Tooltip/Tooltip.js-254-    // Fallback to this default id when possible.
packages/material-ui/src/Tooltip/Tooltip.js-255-    // Use the random value for client-side rendering only.
packages/material-ui/src/Tooltip/Tooltip.js-256-    // We can't use it server-side.
packages/material-ui/src/Tooltip/Tooltip.js:257:    setDefaultId(`mui-tooltip-${Math.round(Math.random() * 1e5)}`);
packages/material-ui/src/Tooltip/Tooltip.js-258-  }, [open, defaultId]);
packages/material-ui/src/Tooltip/Tooltip.js-259-
packages/material-ui/src/Tooltip/Tooltip.js-260-  React.useEffect(() => {
packages/material-ui/src/Tooltip/Tooltip.js-261-    return () => {
packages/material-ui/src/Tooltip/Tooltip.js-262-      clearTimeout(closeTimer.current);
packages/material-ui/src/Tooltip/Tooltip.js-263-      clearTimeout(enterTimer.current);
--
packages/material-ui/src/test-utils/describeConformance.js-25-  const outermostHostElement = findOutermostIntrinsic(wrapper).getElement();
packages/material-ui/src/test-utils/describeConformance.js-26-
packages/material-ui/src/test-utils/describeConformance.js-27-  return wrapper.find(component).filterWhere((componentWrapper) => {
packages/material-ui/src/test-utils/describeConformance.js-28-    return componentWrapper.contains(outermostHostElement);
packages/material-ui/src/test-utils/describeConformance.js-29-  });
packages/material-ui/src/test-utils/describeConformance.js-30-}
packages/material-ui/src/test-utils/describeConformance.js-31-
packages/material-ui/src/test-utils/describeConformance.js-32-function randomStringValue() {
packages/material-ui/src/test-utils/describeConformance.js:33:  return Math.random().toString(36).slice(2);
packages/material-ui/src/test-utils/describeConformance.js-34-}
packages/material-ui/src/test-utils/describeConformance.js-35-
packages/material-ui/src/test-utils/describeConformance.js-36-/**
packages/material-ui/src/test-utils/describeConformance.js-37- * Material-UI components have a `className` prop. The `className` is applied to
packages/material-ui/src/test-utils/describeConformance.js-38- * the root component.
packages/material-ui/src/test-utils/describeConformance.js-39- *
--
packages/material-ui/src/RadioGroup/RadioGroup.js-53-  };
packages/material-ui/src/RadioGroup/RadioGroup.js-54-
packages/material-ui/src/RadioGroup/RadioGroup.js-55-  const [defaultName, setDefaultName] = React.useState();
packages/material-ui/src/RadioGroup/RadioGroup.js-56-  const name = nameProp || defaultName;
packages/material-ui/src/RadioGroup/RadioGroup.js-57-  React.useEffect(() => {
packages/material-ui/src/RadioGroup/RadioGroup.js-58-    // Fallback to this default name when possible.
packages/material-ui/src/RadioGroup/RadioGroup.js-59-    // Use the random value for client-side rendering only.
packages/material-ui/src/RadioGroup/RadioGroup.js-60-    // We can't use it server-side.
packages/material-ui/src/RadioGroup/RadioGroup.js:61:    setDefaultName(`mui-radiogroup-${Math.round(Math.random() * 1e5)}`);
packages/material-ui/src/RadioGroup/RadioGroup.js-62-  }, []);
packages/material-ui/src/RadioGroup/RadioGroup.js-63-
packages/material-ui/src/RadioGroup/RadioGroup.js-64-  return (
packages/material-ui/src/RadioGroup/RadioGroup.js-65-    <RadioGroupContext.Provider value={{ name, onChange: handleChange, value }}>
packages/material-ui/src/RadioGroup/RadioGroup.js-66-      <FormGroup role="radiogroup" ref={handleRef} {...other}>
packages/material-ui/src/RadioGroup/RadioGroup.js-67-        {children}
--
packages/material-ui-lab/src/Rating/Rating.js-161-  } = props;
packages/material-ui-lab/src/Rating/Rating.js-162-
packages/material-ui-lab/src/Rating/Rating.js-163-  const [defaultName, setDefaultName] = React.useState();
packages/material-ui-lab/src/Rating/Rating.js-164-  const name = nameProp || defaultName;
packages/material-ui-lab/src/Rating/Rating.js-165-  React.useEffect(() => {
packages/material-ui-lab/src/Rating/Rating.js-166-    // Fallback to this default id when possible.
packages/material-ui-lab/src/Rating/Rating.js-167-    // Use the random value for client-side rendering only.
packages/material-ui-lab/src/Rating/Rating.js-168-    // We can't use it server-side.
packages/material-ui-lab/src/Rating/Rating.js:169:    setDefaultName(`mui-rating-${Math.round(Math.random() * 1e5)}`);
packages/material-ui-lab/src/Rating/Rating.js-170-  }, []);
packages/material-ui-lab/src/Rating/Rating.js-171-
packages/material-ui-lab/src/Rating/Rating.js-172-  const { current: isControlled } = React.useRef(valueProp !== undefined);
packages/material-ui-lab/src/Rating/Rating.js-173-  const [valueState, setValueState] = React.useState(defaultValue);
packages/material-ui-lab/src/Rating/Rating.js-174-  const valueDerived = isControlled ? valueProp : valueState;
packages/material-ui-lab/src/Rating/Rating.js-175-
--
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-104-  } = props;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-105-
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-106-  const [defaultId, setDefaultId] = React.useState();
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-107-  const id = idProp || defaultId;
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-108-  React.useEffect(() => {
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-109-    // Fallback to this default id when possible.
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-110-    // Use the random value for client-side rendering only.
packages/material-ui-lab/src/useAutocomplete/useAutocomplete.js-111-    // We can't use it server-side.
packages/material-ui
...[5826 characters omitted]...
.assert(
      ariaHidden === true,
      `expected ${utils.elToString(element)} to be aria-hidden\n${prettyDOM(previousNode)}`,
      `expected ${utils.elToString(element)} to not be aria-hidden, but ${utils.elToString(
        previousNode,
      )} had aria-hidden="true" instead\n${prettyDOM(previousNode)}`,
    );
  });

  chai.Assertion.addProperty('inaccessible', function elementIsAccessible() {
    const element = utils.flag(this, 'object');

    const inaccessible = isInaccessible(element);

    this.assert(
      inaccessible === true,
      `expected ${utils.elToString(element)} to be inaccessible but it was accessible`,
      `expected ${utils.elToString(element)} to be accessible but it was inaccessible`,
    );
  });

  chai.Assertion.addMethod('accessibleName', function hasAccessibleName(expectedName) {
    const root = utils.flag(this, 'object');
    // make sure it's an Element
    new chai.Assertion(root.nodeType, `Expected an Element but got '${String(root)}'`).to.equal(1);

    const blockElements = new Set(
      'html',
      'address',
      'blockquote',
      'body',
      'dd',
      'div',
      'dl',
      'dt',
      'fieldset',
      'form',
      'frame',
      'frameset',
      'h1',
      'h2',
      'h3',
      'h4',
      'h5',
      'h6',
      'noframes',
      'ol',
      'p',
      'ul',
      'center',
      'dir',
      'hr',
      'menu',
      'pre',
    );
    /**
     *
     * @param {Element} element
     * @returns {CSSStyleDeclaration}
     */
    function pretendVisibleGetComputedStyle(element) {
      // `CSSStyleDeclaration` is not constructable
      // https://stackoverflow.com/a/52732909/3406963
      // this is not equivalent to the declaration from `getComputedStyle`
      // e.g `getComputedStyle` would return a readonly declaration
      // let's hope this doesn't get passed around until it's no longer clear where it comes from
      const declaration = document.createElement('span').style;

      // initial values
      declaration.content = '';
      // technically it's `inline`. We partially apply the default user agent sheet (chrome) here
      // we're only interested in elements that use block
      declaration.display = blockElements.has(element.tagName) ? 'block' : 'inline';
      declaration.visibility = 'visible';

      return declaration;
    }

    const actualName = computeAccessibleName(root, {
      // in local development we pretend to be visible. full getComputedStyle is
      // expensive and reserved for CI
      getComputedStyle: process.env.CI ? undefined : pretendVisibleGetComputedStyle,
    });

    this.assert(
      actualName === expectedName,
      `expected ${utils.elToString(
        root,
      )} to have accessible name '${expectedName}' but got '${actualName}' instead.`,
      `expected ${utils.elToString(root)} not to have accessible name '${expectedName}'.`,
    );
  });
});
export { default as capitalize } from './capitalize';
export { default as deprecatedPropType } from './deprecatedPropType';
export { default as isMuiElement } from './isMuiElement';
export { default as createSvgIcon } from './createSvgIcon';
export { default as ownerDocument } from './ownerDocument';
export { default as ownerWindow } from './ownerWindow';
export { default as requirePropFactory } from './requirePropFactory';
export { default as setRef } from './setRef';
export { default as unsupportedProp } from './unsupportedProp';
export { default as useControlled } from './useControlled';
export { default as useEventCallback } from './useEventCallback';
export { default as useForkRef } from './useForkRef';
export { useIsFocusVisible } from './focusVisible';
import * as React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import PropTypes from 'prop-types';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { mount } from 'enzyme';
import { isMuiElement, setRef, useForkRef } from '.';
import { Input, ListItemSecondaryAction, SvgIcon } from '..';

describe('utils/index.js', () => {
  describe('isMuiElement', () => {
    it('should match static muiName property', () => {
      const Component = () => null;
      Component.muiName = 'Component';

      assert.strictEqual(isMuiElement(<Component />, ['Component']), true);
      assert.strictEqual(isMuiElement(<div />, ['Input']), false);
      assert.strictEqual(isMuiElement(null, ['SvgIcon']), false);
      assert.strictEqual(isMuiElement('TextNode', ['SvgIcon']), false);
    });

    it('should be truthy for matching components', () => {
      [
        [Input, 'Input'],
        [ListItemSecondaryAction, 'ListItemSecondaryAction'],
        [SvgIcon, 'SvgIcon'],
      ].forEach(([Component, muiName]) => {
        assert.strictEqual(isMuiElement(<Component />, [muiName]), true);
      });
    });
  });

  describe('setRef', () => {
    it('can handle callback refs', () => {
      const ref = spy();
      const instance = 'proxy';

      setRef(ref, instance);

      assert.strictEqual(ref.called, true);
      assert.strictEqual(ref.firstCall.args[0], instance);
    });

    it('can handle ref objects', () => {
      const ref = React.createRef();
      const instance = 'proxy';

      setRef(ref, instance);

      assert.strictEqual(ref.current, instance);
    });

    it('ignores falsy refs without errors', () => {
      const instance = 'proxy';

      // all no-ops
      setRef(undefined, instance);
      setRef(null, instance);
    });

    it('throws on legacy string refs', () => {
      assert.throws(() => setRef('stringRef1', 'proxy'));
    });
  });

  describe('useForkRef', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('returns a single ref-setter function that forks the ref to its inputs', () => {
      function Component(props) {
        const { innerRef } = props;
        const ownRef = React.useRef(null);
        const [, forceUpdate] = React.useState(0);
        React.useEffect(() => forceUpdate((n) => !n), []);

        const handleRef = useForkRef(innerRef, ownRef);

        return <div ref={handleRef}>{ownRef.current ? 'has a ref' : 'has no ref'}</div>;
      }

      Component.propTypes = {
        innerRef: PropTypes.any,
      };

      const outerRef = React.createRef();
      mount(<Component innerRef={outerRef} />);

      assert.strictEqual(outerRef.current.textContent, 'has a ref');
      assert.strictEqual(consoleErrorMock.callCount(), 0);
    });

    it('forks if only one of the branches requires a ref', () => {
      const Component = React.forwardRef(function Component(props, ref) {
        const [hasRef, setHasRef] = React.useState(false);
        const handleOwnRef = React.useCallback(() => setHasRef(true), []);
        const handleRef = useForkRef(handleOwnRef, ref);

        return <div ref={handleRef}>{String(hasRef)}</div>;
      });

      const wrapper = mount(<Component />);

      assert.strictEqual(wrapper.containsMatchingElement(<div>true</div>), true);
      assert.strictEqual(consoleErrorMock.callCount(), 0);
    });

    it('does nothing if none of the forked branches requires a ref', () => {
      const Outer = React.forwardRef(function Outer(props, ref) {
        const { children } = props;
        const handleRef = useForkRef(children.ref, ref);

        return React.cloneElement(children, { ref: handleRef });
      });

      Outer.propTypes = { children: PropTypes.element.isRequired };

      function Inner() {
        return <div />;
      }

      mount(
        <Outer>
          <Inner />
        </Outer>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 0);
    });

    describe('changing refs', () => {
      // use named props rather than ref attribute because enzyme ignores
      // ref attributes on the root component
      function Div(props) {
        const { leftRef, rightRef, ...other } = props;
        const handleRef = useForkRef(leftRef, rightRef);

        return <div {...other} ref={handleRef} />;
      }

      Div.propTypes = {
        leftRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
        rightRef: PropTypes.oneOfType([PropTypes.func, PropTypes.object]),
      };

      it('handles changing from no ref to some ref', () => {
        const wrapper = mount(<Div id="test" />);

        assert.strictEqual(consoleErrorMock.callCount(), 0);

        const ref = React.createRef();
        wrapper.setProps({ leftRef: ref });

        assert.strictEqual(ref.current.id, 'test');
        assert.strictEqual(consoleErrorMock.callCount(), 0);
      });

      it('cleans up detached refs', () => {
        const firstLeftRef = React.createRef();
        const firstRightRef = React.createRef();
        const secondRightRef = React.createRef();

        const wrapper = mount(<Div leftRef={firstLeftRef} rightRef={firstRightRef} id="test" />);

        assert.strictEqual(consoleErrorMock.callCount(), 0);
        assert.strictEqual(firstLeftRef.current.id, 'test');
        assert.strictEqual(firstRightRef.current.id, 'test');
        assert.strictEqual(secondRightRef.current, null);

        wrapper.setProps({ rightRef: secondRightRef });

        assert.strictEqual(firstLeftRef.current.id, 'test');
        assert.strictEqual(firstRightRef.current, null);
        assert.strictEqual(secondRightRef.current.id, 'test');
      });
    });
  });
});
export default function useForkRef<T>(refA: React.Ref<T>, refB: React.Ref<T>): React.Ref<T>;
156:              SelectProps={{
157-                inputProps: { 'aria-label': 'rows per page' },
158-                native: true,
159-              }}
160-              onChangePage={handleChangePage}
161-              onChangeRowsPerPage={handleChangeRowsPerPage}
SwitchBase.d.ts
SwitchBase.js
SwitchBase.test.js
animate.js
animate.test.js
svg-icons
37:    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{ts,tsx}\" && tsc -p tsconfig.test.json"

~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Select/Select.test.js",
 "old": "      // TODO what is the accessible name actually?\n      expect(getByRole('button')).to.have.attribute('aria-labelledby', ' ');\n    });",
 "new": "      expect(getByRole('button')).not.to.have.attribute('aria-labelledby');\n    });\n\n    it('is only labelled by `labelId` when it has neither id nor name', () => {\n      const { getByRole } = render(\n        <React.Fragment>\n          <span id=\"select-label\">Choose one:</span>\n          <Select labelId=\"select-label\" value=\"\" />\n        </React.Fragment>,\n      );\n\n      expect(getByRole('button')).to.have.attribute('aria-labelledby', 'select-label');\n    });"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui/src/Select/Select.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Select/Select.test.js",
 "old": "        ` ${getByRole('button').getAttribute('id')}`,",
 "new": "        getByRole('button').getAttribute('id'),"
}
~~~

**Result 9**

~~~
Edited /testbed/packages/material-ui/src/Select/Select.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; tail -75 packages/material-ui/src/TablePagination/TablePagination.test.js
~~~

**Result 10**

~~~
exit code 0, 0.1s
            </TableRow>
          </TableFooter>
        </table>,
      );

      assert.strictEqual(wrapper.text().indexOf('Rows per page'), -1);
      assert.strictEqual(wrapper.find(Select).length, 0);
    });
  });

  describe('prop: count=-1', () => {
    it('should display the "of more than" text and keep the nextButton enabled', () => {
      const Test = () => {
        const [page, setPage] = React.useState(0);
        return (
          <table>
            <TableFooter>
              <TableRow>
                <TablePagination
                  page={page}
                  rowsPerPage={10}
                  count={-1}
                  onChangePage={(_, newPage) => {
                    setPage(newPage);
                  }}
                />
              </TableRow>
            </TableFooter>
          </table>
        );
      };

      const { container, getByLabelText } = render(<Test />);

      expect(container).to.have.text('Rows per page:101-10 of more than 10');
      fireEvent.click(getByLabelText('Next page'));
      expect(container).to.have.text('Rows per page:1011-20 of more than 20');
    });
  });

  describe('warnings', () => {
    before(() => {
      consoleErrorMock.spy();
    });

    after(() => {
      consoleErrorMock.reset();
      PropTypes.resetWarningCache();
    });

    it('should raise a warning if the page prop is out of range', () => {
      assert.strictEqual(consoleErrorMock.callCount(), 0);
      mount(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                page={2}
                count={20}
                rowsPerPage={10}
                onChangePage={noop}
                onChangeRowsPerPage={noop}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 1);
      assert.include(
        consoleErrorMock.messages()[0],
        'Material-UI: the page prop of a TablePagination is out of range (0 to 1, but page is 2).',
      );
    });
  });
});

~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TablePagination/TablePagination.test.js",
 "old": "  describe('warnings', () => {\n    before(",
 "new": "  describe('label', () => {\n    function renderPaginations(...propsList) {\n      return render(\n        <table>\n          <TableFooter>\n            {propsList.map((props, index) => (\n              <TableRow key={index}>\n                <TablePagination\n                  count={1}\n                  page={0}\n                  onChangePage={noop}\n                  onChangeRowsPerPage={noop}\n                  rowsPerPage={10}\n                  {...props}\n                />\n              </TableRow>\n            ))}\n          </TableFooter>\n        </table>,\n      );\n    }\n\n    // every id referenced by the select has to exist\n    function expectValidReferences(element) {\n      const ids = element.getAttribute('aria-labelledby').split(' ');\n      ids.forEach((id) => {\n        expect(document.querySelectorAll(`[id=\"${id}\"]`)).to.have.lengthOf(1);\n      });\n    }\n\n    it('labels the select by default', () => {\n      const { getAllByRole } = renderPaginations({});\n\n      const [select] = getAllByRole('button');\n      expect(select).to.have.accessibleName('Rows per page: 10');\n      expectValidReferences(select);\n    });\n\n    it('labels the select with labelRowsPerPage', () => {\n      const { getAllByRole } = renderPaginations({ labelRowsPerPage: 'lines per page:' });\n\n      expect(getAllByRole('button')[0]).to.have.accessibleName('lines per page: 10');\n    });\n\n    it('uses different ids for each instance', () => {\n      const { container } = renderPaginations(\n        { labelRowsPerPage: 'first:' },\n        { labelRowsPerPage: 'second:' },\n      );\n\n      const [first, second] = container.querySelectorAll('[aria-haspopup=\"listbox\"]');\n      expect(first).to.have.accessibleName('first: 10');\n      expect(second).to.have.accessibleName('second: 10');\n      expectValidReferences(first);\n      expectValidReferences(second);\n    });\n\n    it('accepts custom ids with SelectProps', () => {\n      const { getAllByRole } = renderPaginations({ SelectProps: { id: 'foo', labelId: 'bar' } });\n\n      const [select] = getAllByRole('button');\n      expect(select).to.have.attribute('id', 'foo');\n      expect(select).to.have.attribute('aria-labelledby', 'bar foo');\n      expect(select).to.have.accessibleName('Rows per page: 10');\n      expectValidReferences(select);\n    });\n\n    it('keeps the id derived from the name of the select', () => {\n      const { getAllByRole } = renderPaginations({ SelectProps: { name: 'rows' } });\n\n      const [select] = getAllByRole('button');\n      expect(select).to.have.attribute('id', 'mui-component-select-rows');\n      expect(select).to.have.accessibleName('Rows per page: 10');\n      expectValidReferences(select);\n    });\n\n    it('keeps the aria-label of a native select', () => {\n      const { getByLabelText } = renderPaginations({\n        SelectProps: { native: true, inputProps: { 'aria-label': 'rows' } },\n      });\n\n      expect(getByLabelText('rows')).to.have.property('value', '10');\n    });\n  });\n\n  describe('warnings', () => {\n    before("
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui/src/TablePagination/TablePagination.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/{Select/Select,TablePagination/TablePagination}.test.js 2>&1 | tail -150",
 "timeout_s": 300
}
~~~

**Result 12**

~~~
exit code 124 (went idle without ending and was stopped), 95.6s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․․․․․․․!!!!!․․

  37 passing (3s)
  7 failing

  1) <Select />
       prop: onChange
         should get selected element from arguments:
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24758:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24757:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:24840:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:21856:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:929:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:216:43)
      at processImmediate (node:internal/timers:466:21)

  2) <Select />
       "after each" hook for "should get selected element from arguments":
     TypeError: performance.mark is not a function
      at beginMark (node_modules/react-dom/cjs/react-dom.development.js:10238:15)
      at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:10493:5)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:21752:5)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:21188:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:24373:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:24774:5)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:24884:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:21903:12)
      at Object.unmountComponentAtNode (node_modules/react-dom/cjs/react-dom.development.js:24883:5)
      at cleanupAtContainer (node_modules/@testing-library/react/dist/pure.js:125:21)
      at Set.forEach (<anonymous>)
      at cleanup (node_modules/@testing-library/react/dist/pure.js:119:21)

  3) <TablePagination />
       label
         labels the select by default:
     AssertionError: expected div.MuiSelect-root.MuiSelect-select.MuiTablePagination-select.MuiSelect-selectMenu.MuiInputBase-input[data-mui-test="SelectDisplay"][tabindex="0"][role="button"][aria-labelledby=" "][aria-haspopup="listbox"] to have accessible name 'Rows per page: 10' but got '10' instead.
      at Context.<anonymous> (packages/material-ui/src/TablePagination/TablePagination.test.js:314:30)
      at processImmediate (node:internal/timers:466:21)

  4) <TablePagination />
       label
         labels the select with labelRowsPerPage:
     AssertionError: expected div.MuiSelect-root.MuiSelect-select.MuiTablePagination-select.MuiSelect-selectMenu.MuiInputBase-input[data-mui-test="SelectDisplay"][tabindex="0"][role="button"][aria-labelledby=" "][aria-haspopup="listbox"] to have accessible name 'lines per page: 10' but got '10' instead.
      at Context.<anonymous> (packages/material-ui/src/TablePagination/TablePagination.test.js:321:49)
      at processImmediate (node:internal/timers:466:21)

  5) <TablePagination />
       label
         uses different ids for each instance:
     AssertionError: expected div.MuiSelect-root.MuiSelect-select.MuiTablePagination-select.MuiSelect-selectMenu.MuiInputBase-input[data-mui-test="SelectDisplay"][tabindex="0"][role="button"][aria-labelledby=" "][aria-haspopup="listbox"] to have accessible name 'first: 10' but got '10' instead.
      at Context.<anonymous> (packages/material-ui/src/TablePagination/TablePagination.test.js:331:29)
      at processImmediate (node:internal/timers:466:21)

  6) <TablePagination />
       label
         accepts custom ids with SelectProps:
     AssertionError: expected div#foo.MuiSelect-root.MuiSelect-select.MuiTablePagination-select.MuiSelect-selectMenu.MuiInputBase-input[data-mui-test="SelectDisplay"][tabindex="0"][role="button"][aria-labelledby="bar foo"][aria-haspopup="listbox"] to have accessible name 'Rows per page: 10' but got '10' instead.
      at Context.<anonymous> (packages/material-ui/src/TablePagination/TablePagination.test.js:343:30)
      at processImmediate (node:internal/timers:466:21)

  7) <TablePagination />
       label
         keeps the id derived from the name of the select:
     AssertionError: expected div#mui-component-select-rows.MuiSelect-root.MuiSelect-select.MuiTablePagination-select.MuiSelect-selectMenu.MuiInputBase-input[data-mui-test="SelectDisplay"][tabindex="0"][role="button"][aria-labelledby=" mui-component-select-rows"][aria-haspopup="listbox"] to have accessible name 'Rows per page: 10' but got '10' instead.
      at Context.<anonymous> (packages/material-ui/src/TablePagination/TablePagination.test.js:352:30)
      at processImmediate (node:internal/timers:466:21)




[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Solver note**

~~~
The TablePagination failures stem from the select lacking a label link, while the two performance.mark errors come from this Node version with fake timers and cut the Select suite short, so I'm searching around them before applying the fix.


~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/Select/SelectInput.js",
 "old": "        aria-labelledby={`${labelId || ''} ${buttonId || ''}`}",
 "new": "        aria-labelledby={[labelId, buttonId].filter(Boolean).join(' ') || undefined}"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui/src/Select/SelectInput.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TablePagination/TablePagination.js",
 "old": "  const MenuItemComponent = SelectProps.native ? 'option' : MenuItem;\n",
 "new": "  const [defaultId, setDefaultId] = React.useState();\n  React.useEffect(() => {\n    // Fallback to this default id when possible.\n    // Use the random value for client-side rendering only.\n    // We can't use it server-side.\n    setDefaultId(`mui-table-pagination-${Math.round(Math.random() * 1e5)}`);\n  }, []);\n\n  const labelId = SelectProps.labelId || (defaultId && `${defaultId}-label`);\n  let selectId = SelectProps.id;\n  // The Select derives its id from the name if there is one.\n  if (!selectId && !SelectProps.name && defaultId) {\n    selectId = `${defaultId}-select`;\n  }\n\n  const MenuItemComponent = SelectProps.native ? 'option' : MenuItem;\n"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TablePagination/TablePagination.js",
 "old": "          <Typography color=\"inherit\" variant=\"body2\" className={classes.caption}>\n            {labelRowsPerPage}",
 "new": "          <Typography color=\"inherit\" variant=\"body2\" className={classes.caption} id={labelId}>\n            {labelRowsPerPage}"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui/src/TablePagination/TablePagination.js",
 "old": "            {...SelectProps}\n          >",
 "new": "            {...SelectProps}\n            id={selectId}\n            labelId={labelId}\n          >"
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui/src/TablePagination/TablePagination.js (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; export NODE_ENV=test\ntimeout 90 npx mocha --exit packages/material-ui/src/TablePagination/TablePagination.test.js packages/material-ui/src/TextField/TextField.test.js 2>&1 | tail -40\ntimeout 90 npx mocha --exit packages/material-ui/src/Select/Select.test.js --grep \"should get selected element from arguments\" --invert 2>&1 | grep -A200 passing | cut -c1-200 | grep -v node_modules\ntimeout 90 npx mocha --exit packages/material-ui/test/integration/Select.test.js --grep \"with label\" 2>&1 | tail -20\nnpx eslint packages/material-ui/src/{Select,TablePagination} --ext .js; npx prettier --check packages/material-ui/src/{Select,TablePagination}/*.js; git status --short",
 "timeout_s": 400
}
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed/packages/material-ui; timeout 500 npx tsc -p tsconfig.json --noEmit 2>&1 | tail -10; echo done",
 "timeout_s": 520
}
~~~

**Result 17**

~~~
exit code 0, 22.1s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  43 passing (1s)

  45 passing (1s)
  4 failing

  1) <Select />
       prop: MenuProps
         should apply additional props to the Menu component:
     TypeError: performance.mark is not a function
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:520:29)
      at processImmediate (node:internal/timers:466:21)

  2) <Select />
       prop: MenuProps
         should be able to override PaperProps minWidth:
     TypeError: performance.mark is not a function
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:541:31)
      at processImmediate (node:internal/timers:466:21)

  3) <Select />
       prop: open (controlled)
         should not focus on close controlled select:
     TypeError: performance.mark is not a function
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:91:12)
      at Context.<anonymous> (packages/material-ui/src/Select/Select.test.js:626:40)
      at processImmediate (node:internal/timers:466:21)

  4) <Select />
       "after each" hook for "should not focus on close controlled select":
     TypeError: performance.mark is not a function
      at Set.forEach (<anonymous>)



Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․

  3 passing (564ms)

Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui/src/Select/Select.test.js
 M packages/material-ui/src/Select/SelectInput.js
 M packages/material-ui/src/TablePagination/TablePagination.js
 M packages/material-ui/src/TablePagination/TablePagination.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Result 18**

~~~
exit code 0, 4.8s
../../node_modules/@types/react-dom/index.d.ts(44,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,59): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,75): error TS1005: ',' expected.
done

~~~

**Assistant**

~~~
The rows-per-page select in `TablePagination` no longer has a broken ARIA reference, and it is now labelled by its visible text. I haven't run WAVE itself; I checked this with tests on the rendered attributes and accessible names.

**The two causes**
- **`Select`:** with no `labelId`, `id` or `name`, it rendered `aria-labelledby=" "`, which is what WAVE flags. It now lists only the ids that exist and leaves the attribute out when there are none.
- **`TablePagination`:** its "Rows per page:" text was never connected to the select. Both now get generated ids, so a screen reader announces "Rows per page: 10".

**Custom ids:** `SelectProps.id` and `SelectProps.labelId` still work, and a select with a `name` keeps its `mui-component-select-<name>` id. No type definitions needed changing.

**What to know before merging**
- **Two existing `Select` tests need updating:** they expected the old whitespace (`' '` and `' <id>'`), so they fail against the fix unless changed. I updated them in my checkout, but test files aren't part of the patch.
- **`SelectProps.labelId` changes slightly:** that id is now also put on the pagination's own label. If someone already uses it to point to their own element, the id will appear twice on the page.
- **Native selects are not labelled automatically:** with `SelectProps={{ native: true }}` you still need to pass an `aria-label`, as the docs demo does.

**Tests:** I added cases for default and custom labels, several paginations on one page, custom ids, named selects and native selects. The `TablePagination` and `TextField` tests pass, as do the "with label" `Select` integration tests.

In the `Select` unit tests, the accessibility cases pass. Tests that use fake timers crash here with `performance.mark is not a function`, which also happened before the fix, so those tests and any skipped after a crash are unconfirmed. ESLint and Prettier are clean. The type-check errors I saw were all in `node_modules/@types/react-dom`, though I only looked at the end of that output.
~~~

Session completed.
