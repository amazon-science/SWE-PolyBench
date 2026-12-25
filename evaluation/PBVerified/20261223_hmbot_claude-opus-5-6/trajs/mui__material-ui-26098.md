# mui__material-ui-26098

Local evaluation result: unresolved.

Submitted patch SHA-256: `e03b6d0b114055dc527ed86237ff00cfb78aa36cb33bcecfcffe11a77376e226`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat packages/material-ui/src/TablePagination/TablePagination.js; cat packages/material-ui/src/styles/experimentalStyled.js; ls packages/material-ui-styled-engine-sc/src packages/material-ui-styled-engine/src; cat packages/material-ui-styled-engine-sc/src/index.js packages/material-ui-styled-engine/src/index.js
~~~

**Result 1**

~~~
exit code 0, 0.7s
36c1e08520 Bump stylelint from 13.12.0 to 13.13.1 (#26084)
af21780480 [core] Batch small changes (#26083)
6b748ca554 [core] ComponentType -> JSXElementConstructor (#26081)
 M package.json
 M yarn.lock
?? custom-reporter.js
import * as React from 'react';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { chainPropTypes, integerPropType } from '@material-ui/utils';
import { unstable_composeClasses as composeClasses, isHostComponent } from '@material-ui/unstyled';
import experimentalStyled from '../styles/experimentalStyled';
import useThemeProps from '../styles/useThemeProps';
import InputBase from '../InputBase';
import MenuItem from '../MenuItem';
import Select from '../Select';
import TableCell from '../TableCell';
import Toolbar from '../Toolbar';
import TablePaginationActions from './TablePaginationActions';
import useId from '../utils/useId';
import tablePaginationClasses, { getTablePaginationUtilityClass } from './tablePaginationClasses';

const TablePaginationRoot = experimentalStyled(
  TableCell,
  {},
  {
    name: 'MuiTablePagination',
    slot: 'Root',
    overridesResolver: (props, styles) => styles.root,
  },
)(({ theme }) => ({
  overflow: 'auto',
  color: theme.palette.text.primary,
  fontSize: theme.typography.pxToRem(14),
  // Increase the specificity to override TableCell.
  '&:last-child': {
    padding: 0,
  },
}));

const TablePaginationToolbar = experimentalStyled(
  Toolbar,
  {},
  {
    name: 'MuiTablePagination',
    slot: 'Toolbar',
    overridesResolver: (props, styles) => ({
      [`& .${tablePaginationClasses.actions}`]: styles.actions,
      ...styles.toolbar,
    }),
  },
)(({ theme }) => ({
  minHeight: 52,
  paddingRight: 2,
  [`${theme.breakpoints.up('xs')} and (orientation: landscape)`]: {
    minHeight: 52,
  },
  [theme.breakpoints.up('sm')]: {
    minHeight: 52,
    paddingRight: 2,
  },
  [`& .${tablePaginationClasses.actions}`]: {
    flexShrink: 0,
    marginLeft: 20,
  },
}));

const TablePaginationSpacer = experimentalStyled(
  'div',
  {},
  {
    name: 'MuiTablePagination',
    slot: 'Spacer',
    overridesResolver: (props, styles) => styles.spacer,
  },
)({
  flex: '1 1 100%',
});

const TablePaginationSelectLabel = experimentalStyled(
  'p',
  {},
  {
    name: 'MuiTablePagination',
    slot: 'SelectLabel',
    overridesResolver: (props, styles) => styles.selectLabel,
  },
)(({ theme }) => ({
  ...theme.typography.body2,
  flexShrink: 0,
}));

const TablePaginationSelect = experimentalStyled(
  Select,
  {},
  {
    name: 'MuiTablePagination',
    slot: 'Select',
    overridesResolver: (props, styles) => ({
      [`& .${tablePaginationClasses.selectIcon}`]: styles.selectIcon,
      [`& .${tablePaginationClasses.select}`]: styles.select,
      ...styles.input,
      ...styles.selectRoot,
    }),
  },
)({
  color: 'inherit',
  fontSize: 'inherit',
  flexShrink: 0,
  marginRight: 32,
  marginLeft: 8,
  [`& .${tablePaginationClasses.input}`]: {
    paddingLeft: 8,
    paddingRight: 24,
    textAlign: 'right',
    textAlignLast: 'right', // Align <select> on Chrome.
  },
});

const TablePaginationMenuItem = experimentalStyled(
  MenuItem,
  {},
  {
    name: 'MuiTablePagination',
    slot: 'MenuItem',
    overridesResolver: (props, styles) => styles.menuItem,
  },
)();

const TablePaginationDisplayedRows = experimentalStyled(
  'p',
  {},
  {
    name: 'MuiTablePagination',
    slot: 'DisplayedRows',
    overridesResolver: (props, styles) => styles.displayedRows,
  },
)(({ theme }) => ({
  ...theme.typography.body2,
  flexShrink: 0,
}));

function defaultLabelDisplayedRows({ from, to, count }) {
  return `${from}-${to} of ${count !== -1 ? count : `more than ${to}`}`;
}

function defaultGetAriaLabel(type) {
  return `Go to ${type} page`;
}

const useUtilityClasses = (styleProps) => {
  const { classes } = styleProps;
  const slots = {
    root: ['root'],
    toolbar: ['toolbar'],
    spacer: ['spacer'],
    selectLabel: ['selectLabel'],
    select: ['select'],
    input: ['input'],
    selectIcon: ['selectIcon'],
    menuItem: ['menuItem'],
    displayedRows: ['displayedRows'],
    actions: ['actions'],
  };

  return composeClasses(slots, getTablePaginationUtilityClass, classes);
};

/**
 * A `TableCell` based component for placing inside `TableFooter` for pagination.
 */
const TablePagination = React.forwardRef(function TablePagination(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiTablePagination' });
  const {
    ActionsComponent = TablePaginationActions,
    backIconButtonProps,
    className,
    colSpan: colSpanProp,
    component = TableCell,
    count,
    getItemAriaLabel = defaultGetAriaLabel,
    labelDisplayedRows = defaultLabelDisplayedRows,
    labelRowsPerPage = 'Rows per page:',
    nextIconButtonProps,
    onPageChange,
    onRowsPerPageChange,
    page,
    rowsPerPage,
    rowsPerPageOptions = [10, 25, 50, 100],
    SelectProps = {},
    showFirstButton = false,
    showLastButton = false,
    ...other
  } = props;

  // TODO: convert to simple assignment after the type error in defaultPropsHandler.js:60:6 is fixed
  const styleProps = { ...props };

  const classes = useUtilityClasses(styleProps);

  const MenuItemComponent = SelectProps.native ? 'option' : TablePaginationMenuItem;

  let colSpan;
  if (component === TableCell || component === 'td') {
    colSpan = colSpanProp || 1000; // col-span over everything
  }

  const selectId = useId(SelectProps.id);
  const labelId = useId(SelectProps.labelId);

  const getLabelDisplayedRowsTo = () => {
    if (count === -1) return (page + 1) * rowsPerPage;
    return rowsPerPage === -1 ? count : Math.min(count, (page + 1) * rowsPerPage);
  };

  return (
    <TablePaginationRoot
      colSpan={colSpan}
      ref={ref}
      as={component}
      styleProps={styleProps}
      className={clsx(classes.root, className)}
      {...other}
    >
      <TablePaginationToolbar className={classes.toolbar}>
        <TablePaginationSpacer classNam
...[3407 characters omitted]...
tring to use a HTML element or a component.
   */
  component: PropTypes.elementType,
  /**
   * The total number of rows.
   *
   * To enable server side pagination for an unknown number of items, provide -1.
   */
  count: integerPropType.isRequired,
  /**
   * Accepts a function which returns a string value that provides a user-friendly name for the current page.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   *
   * @param {string} type The link or button type to format ('first' | 'last' | 'next' | 'previous').
   * @returns {string}
   * @default function defaultGetAriaLabel(type) {
   *   return `Go to ${type} page`;
   * }
   */
  getItemAriaLabel: PropTypes.func,
  /**
   * Customize the displayed rows label. Invoked with a `{ from, to, count, page }`
   * object.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default function defaultLabelDisplayedRows({ from, to, count }) {
   *   return `${from}-${to} of ${count !== -1 ? count : `more than ${to}`}`;
   * }
   */
  labelDisplayedRows: PropTypes.func,
  /**
   * Customize the rows per page label.
   *
   * For localization purposes, you can use the provided [translations](/guides/localization/).
   * @default 'Rows per page:'
   */
  labelRowsPerPage: PropTypes.node,
  /**
   * Props applied to the next arrow [`IconButton`](/api/icon-button/) element.
   */
  nextIconButtonProps: PropTypes.object,
  /**
   * Callback fired when the page is changed.
   *
   * @param {object} event The event source of the callback.
   * @param {number} page The page selected.
   */
  onPageChange: PropTypes.func.isRequired,
  /**
   * Callback fired when the number of rows per page is changed.
   *
   * @param {object} event The event source of the callback.
   */
  onRowsPerPageChange: PropTypes.func,
  /**
   * The zero-based index of the current page.
   */
  page: chainPropTypes(integerPropType.isRequired, (props) => {
    const { count, page, rowsPerPage } = props;

    if (count === -1) {
      return null;
    }

    const newLastPage = Math.max(0, Math.ceil(count / rowsPerPage) - 1);
    if (page < 0 || page > newLastPage) {
      return new Error(
        'Material-UI: The page prop of a TablePagination is out of range ' +
          `(0 to ${newLastPage}, but page is ${page}).`,
      );
    }
    return null;
  }),
  /**
   * The number of rows per page.
   *
   * Set -1 to display all the rows.
   */
  rowsPerPage: integerPropType.isRequired,
  /**
   * Customizes the options of the rows per page select field. If less than two options are
   * available, no select field will be displayed.
   * Use -1 for the value with a custom label to show all the rows.
   * @default [10, 25, 50, 100]
   */
  rowsPerPageOptions: PropTypes.arrayOf(
    PropTypes.oneOfType([
      PropTypes.number,
      PropTypes.shape({
        label: PropTypes.string.isRequired,
        value: PropTypes.number.isRequired,
      }),
    ]).isRequired,
  ),
  /**
   * Props applied to the rows per page [`Select`](/api/select/) element.
   * @default {}
   */
  SelectProps: PropTypes.object,
  /**
   * If `true`, show the first-page button.
   * @default false
   */
  showFirstButton: PropTypes.bool,
  /**
   * If `true`, show the last-page button.
   * @default false
   */
  showLastButton: PropTypes.bool,
  /**
   * The system prop that allows defining system overrides as well as additional CSS styles.
   */
  sx: PropTypes.object,
};

export default TablePagination;
import styled from '@material-ui/styled-engine';
import { unstable_styleFunctionSx as styleFunctionSx } from '@material-ui/system';
import propsToClassKey from './propsToClassKey';
import defaultTheme from './defaultTheme';

function isEmpty(obj) {
  return Object.keys(obj).length === 0;
}

const getStyleOverrides = (name, theme) => {
  if (theme.components && theme.components[name] && theme.components[name].styleOverrides) {
    return theme.components[name].styleOverrides;
  }

  return null;
};

const getVariantStyles = (name, theme) => {
  let variants = [];
  if (theme && theme.components && theme.components[name] && theme.components[name].variants) {
    variants = theme.components[name].variants;
  }

  const variantsStyles = {};

  variants.forEach((definition) => {
    const key = propsToClassKey(definition.props);
    variantsStyles[key] = definition.style;
  });

  return variantsStyles;
};

const variantsResolver = (props, styles, theme, name) => {
  const { styleProps = {} } = props;
  let variantsStyles = {};
  const themeVariants = theme?.components?.[name]?.variants;
  if (themeVariants) {
    themeVariants.forEach((themeVariant) => {
      let isMatch = true;
      Object.keys(themeVariant.props).forEach((key) => {
        if (styleProps[key] !== themeVariant.props[key] && props[key] !== themeVariant.props[key]) {
          isMatch = false;
        }
      });
      if (isMatch) {
        variantsStyles = { ...variantsStyles, ...styles[propsToClassKey(themeVariant.props)] };
      }
    });
  }

  return variantsStyles;
};

export const rootShouldForwardProp = (prop) =>
  prop !== 'styleProps' &&
  prop !== 'theme' &&
  prop !== 'isRtl' &&
  prop !== 'sx' &&
  prop !== 'as' &&
  prop !== 'classes';

export const slotShouldForwardProp = (prop) =>
  prop !== 'styleProps' && prop !== 'theme' && prop !== 'isRtl' && prop !== 'sx' && prop !== 'as';

const lowercaseFirstLetter = (string) => {
  return string.charAt(0).toLowerCase() + string.slice(1);
};

const experimentalStyled = (tag, options, muiOptions = {}) => {
  const componentName = muiOptions.name;
  const componentSlot = muiOptions.slot;

  const overridesResolver = muiOptions.overridesResolver;
  // if skipVariantsResolver option is defined, take the value, otherwise, true for root and false for other slots
  const skipVariantsResolver =
    muiOptions.skipVariantsResolver !== undefined
      ? muiOptions.skipVariantsResolver
      : (componentSlot && componentSlot !== 'Root') || false;

  const skipSx = muiOptions.skipSx || false;

  let displayName;
  let className;

  if (componentName) {
    displayName = `${componentName}${componentSlot || ''}`;
    className = `${componentName}-${lowercaseFirstLetter(componentSlot || 'Root')}`;
  }

  const defaultStyledResolver = styled(tag, {
    ...(!componentSlot || componentSlot === 'Root'
      ? { shouldForwardProp: rootShouldForwardProp }
      : { shouldForwardProp: slotShouldForwardProp }),
    label: className || componentName || '',
    ...options,
  });
  const muiStyledResolver = (styleArg, ...expressions) => {
    const expressionsWithDefaultTheme = expressions
      ? expressions.map((stylesArg) => {
          return typeof stylesArg === 'function'
            ? ({ theme: themeInput, ...other }) => {
                return stylesArg({
                  theme: isEmpty(themeInput) ? defaultTheme : themeInput,
                  ...other,
                });
              }
            : stylesArg;
        })
      : [];

    let transformedStyleArg = styleArg;

    if (componentName && overridesResolver) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        const styleOverrides = getStyleOverrides(componentName, theme);

        if (styleOverrides) {
          return overridesResolver(props, styleOverrides);
        }

        return null;
      });
    }

    if (componentName && overridesResolver && !skipVariantsResolver) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        return variantsResolver(
          props,
          getVariantStyles(componentName, theme),
          theme,
          componentName,
        );
      });
    }

    if (!skipSx) {
      expressionsWithDefaultTheme.push((props) => {
        const theme = isEmpty(props.theme) ? defaultTheme : props.theme;
        return styleFunctionSx({ ...props, theme });
      });
    }

    const numOfCustomFnsApplied = expressionsWithDefaultTheme.length - expressions.length;

    if (Array.isArray(styleArg) && numOfCustomFnsApplied > 0) {
      const placeholders = new Array(numOfCustomFnsApplied).fill('');
      // If the type is array, than we need to add placeholders in the template for the overrides, variants and the sx styles
      transformedStyleArg = [...styleArg, ...placeholders];
      transformedStyleArg.raw = [...styleArg.raw, ...placeholders];
    } else if (typeof styleArg === 'function') {
      // If the type is function, we need to define the default theme
      transformedStyleArg = ({ theme: themeInput, ...other }) =>
        styleArg({ theme: isEmpty(themeInput) ? defaultTheme : themeInput, ...other });
    }

    const Component = defaultStyledResolver(transformedStyleArg, ...expressionsWithDefaultTheme);

    if (displayName) {
      Component.displayName = displayName;
    }

    return Component;
  };
  return muiStyledResolver;
};

export default experimentalStyled;
packages/material-ui-styled-engine-sc/src:
GlobalStyles
StyledEngineProvider
index.d.ts
index.js

packages/material-ui-styled-engine/src:
GlobalStyles
StyledEngineProvider
index.d.ts
index.js
import scStyled from 'styled-components';

export default function styled(tag, options) {
  if (options) {
    return scStyled(tag).withConfig({
      displayName: options.label,
      shouldForwardProp: options.shouldForwardProp,
    });
  }

  return scStyled(tag);
}

export { ThemeContext, keyframes, css } from 'styled-components';
export { default as StyledEngineProvider } from './StyledEngineProvider';
export { default as GlobalStyles } from './GlobalStyles';
export { default } from '@emotion/styled';
export { ThemeContext, keyframes, css } from '@emotion/react';
export { default as StyledEngineProvider } from './StyledEngineProvider';
export { default as GlobalStyles } from './GlobalStyles';

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui/src/TablePagination/TablePagination.test.js packages/material-ui/src/styles/experimentalStyled.test.js; grep -rnE "experimentalStyled\($" -A2 packages/*/src --include=*.js --include=*.tsx | grep -vE "experimentalStyled\($|\{$|^--|'[a-z0-9]+',$" | head -80; grep -n '"test\|"typescript' package.json
~~~

**Result 2**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import PropTypes from 'prop-types';
import { createMount, describeConformanceV5, fireEvent, createClientRender } from 'test/utils';
import TableFooter from '@material-ui/core/TableFooter';
import TableCell from '@material-ui/core/TableCell';
import TableRow from '@material-ui/core/TableRow';
import TablePagination, {
  tablePaginationClasses as classes,
} from '@material-ui/core/TablePagination';

describe('<TablePagination />', () => {
  const noop = () => {};
  const mount = createMount();
  const render = createClientRender();

  describeConformanceV5(
    <TablePagination count={1} onPageChange={noop} page={0} rowsPerPage={10} />,
    () => ({
      classes,
      inheritComponent: TableCell,
      render: (node) => {
        const { container, ...other } = render(
          <table>
            <tbody>
              <tr>{node}</tr>
            </tbody>
          </table>,
        );
        return { container: container.firstChild.firstChild.firstChild, ...other };
      },
      mount: (node) => {
        const wrapper = mount(
          <table>
            <tbody>
              <tr>{node}</tr>
            </tbody>
          </table>,
        );
        return wrapper.find('tr').childAt(0);
      },
      muiName: 'MuiTablePagination',
      refInstanceof: window.HTMLTableCellElement,
      testComponentPropWith: 'td',
      testComponentsRootPropWith: 'td',
      testDeepOverrides: { slotName: 'toolbar', slotClassName: classes.toolbar },
      skip: ['themeVariants', 'componentsProps'],
    }),
  );

  describe('prop: labelDisplayedRows', () => {
    it('should use the labelDisplayedRows callback', () => {
      let labelDisplayedRowsCalled = false;
      function labelDisplayedRows({ from, to, count, page }) {
        labelDisplayedRowsCalled = true;
        expect(from).to.equal(11);
        expect(to).to.equal(20);
        expect(count).to.equal(42);
        expect(page).to.equal(1);
        return `Page ${page}`;
      }

      const { container } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={42}
                page={1}
                onPageChange={noop}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
                labelDisplayedRows={labelDisplayedRows}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );
      expect(labelDisplayedRowsCalled).to.equal(true);
      expect(container.innerHTML.includes('Page 1')).to.equal(true);
    });
  });

  describe('prop: labelRowsPerPage', () => {
    it('labels the select for the current page', () => {
      const { getAllByRole } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={1}
                page={0}
                onPageChange={noop}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
                labelRowsPerPage="lines per page:"
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      // will be `getByRole('combobox')` in aria 1.2
      const [combobox] = getAllByRole('button');
      expect(combobox).toHaveAccessibleName('lines per page: 10');
    });

    it('accepts React nodes', () => {
      const { getAllByRole } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={1}
                page={0}
                onPageChange={noop}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
                labelRowsPerPage={
                  <React.Fragment>
                    <em>lines</em> per page:
                  </React.Fragment>
                }
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      // will be `getByRole('combobox')` in aria 1.2
      const [combobox] = getAllByRole('button');
      expect(combobox).toHaveAccessibleName('lines per page: 10');
    });
  });

  describe('prop: page', () => {
    it('should disable the back button on the first page', () => {
      const { getAllByRole } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={11}
                page={0}
                onPageChange={noop}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const [, backButton, nextButton] = getAllByRole('button');
      expect(backButton).to.have.property('disabled', true);
      expect(nextButton).to.have.property('disabled', false);
    });

    it('should disable the next button on the last page', () => {
      const { getAllByRole } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={11}
                page={1}
                onPageChange={noop}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
              />
            </TableRow>
          </TableFooter>
        </table>,
      );

      const [, backButton, nextButton] = getAllByRole('button');
      expect(backButton).to.have.property('disabled', false);
      expect(nextButton).to.have.property('disabled', true);
    });
  });

  describe('prop: onPageChange', () => {
    it('should handle next button clicks properly', () => {
      let page = 1;
      const { getByRole } = render(
        <table>
          <TableFooter>
            <TableRow>
              <TablePagination
                count={30}
                page={page}
                onPageChange={(event, nextPage) => {
                  page = nextPage;
                }}
                onRowsPerPageChange={noop}
                rowsPerPage={10}
              />

...[22817 characters omitted]...
a-with-classes={classes !== undefined} {...other} />;
        },
        {},
        { name: 'MuiComponent', slot: 'Slot' },
      )`
        width: 200px;
        height: 300px;
      `;

      const { getByTestId } = render(
        <React.Fragment>
          <Component data-testid="with-classes" classes={{ root: 'foo' }}>
            Test
          </Component>
          <Component data-testid="without-classes">Test</Component>
        </React.Fragment>,
      );

      expect(getByTestId('with-classes').getAttribute('data-with-classes')).to.equal('true');
      expect(getByTestId('without-classes').getAttribute('data-with-classes')).to.equal('false');
    });

    it('classes props should be correctly applied to root and slot elements', () => {
      const Child = (props) => {
        const { classes = {}, className, ...other } = props;

        return (
          <div
            data-testid="child"
            className={`${classes.root} ${className} MuiChild-root`}
            {...other}
          />
        );
      };

      const ParentRoot = styled('div', {}, { name: 'MuiParent', slot: 'Root' })``;
      const ParentSlot = styled(Child, {}, { name: 'MuiChild', slot: 'Slot' })``;

      const Parent = (props) => {
        const { classes = {}, className, ...other } = props;

        return (
          <ParentRoot
            data-testid="parent"
            className={`${classes.root} ${className} MuiParent-root`}
            {...other}
          >
            {/* The classes prop here should not be blocked by the styled() utility */}
            <ParentSlot classes={{ root: classes.slot }} />
          </ParentRoot>
        );
      };

      const { container } = render(<Parent classes={{ root: 'root', slot: 'slot' }} />);

      expect(
        container.getElementsByClassName('MuiParent-root')[0]?.classList.contains('root'),
      ).to.equal(true);

      // child has the correct class
      expect(
        container.getElementsByClassName('MuiChild-root')[0]?.classList.contains('slot'),
      ).to.equal(true);

      // none of the elements should have the classes attribute
      expect(container.querySelectorAll('[classes]').length).to.equal(0);
    });
  });
});
packages/material-ui-lab/src/TimelineSeparator/TimelineSeparator.js-23-  {},
packages/material-ui-lab/src/TimelineDot/TimelineDot.js-24-  {},
packages/material-ui-lab/src/TimelineContent/TimelineContent.js-25-  Typography,
packages/material-ui-lab/src/TimelineContent/TimelineContent.js-26-  {},
packages/material-ui-lab/src/Timeline/Timeline.tsx-66-  'ul' as const,
packages/material-ui-lab/src/Timeline/Timeline.tsx-67-  {},
packages/material-ui-lab/src/TimelineItem/TimelineItem.js-31-  {},
packages/material-ui-lab/src/TabPanel/TabPanel.js-24-  {},
packages/material-ui-lab/src/YearPicker/YearPicker.tsx-42-  {},
packages/material-ui-lab/src/TreeView/TreeView.js-32-  {},
packages/material-ui-lab/src/TimelineConnector/TimelineConnector.js-23-  {},
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.js-25-  Typography,
packages/material-ui-lab/src/TimelineOppositeContent/TimelineOppositeContent.js-26-  {},
packages/material-ui-lab/src/TreeItem/TreeItem.js-38-  {},
packages/material-ui-lab/src/TreeItem/TreeItem.js-52-  TreeItemContent,
packages/material-ui-lab/src/TreeItem/TreeItem.js-53-  {},
packages/material-ui-lab/src/TreeItem/TreeItem.js-128-  Collapse,
packages/material-ui-lab/src/TreeItem/TreeItem.js-129-  {},
packages/material-ui/src/TabScrollButton/TabScrollButton.js-24-  ButtonBase,
packages/material-ui/src/TabScrollButton/TabScrollButton.js-25-  {},
packages/material-ui/src/ListItemSecondaryAction/ListItemSecondaryAction.js-22-  {},
packages/material-ui/src/SpeedDialIcon/SpeedDialIcon.js-24-  {},
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js-30-  {},
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js-72-  {},
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js-114-  {},
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js-133-  {},
packages/material-ui/src/ImageListItemBar/ImageListItemBar.js-152-  {},
packages/material-ui/src/Collapse/Collapse.js-31-  {},
packages/material-ui/src/Collapse/Collapse.js-78-  {},
packages/material-ui/src/Collapse/Collapse.js-97-  {},
packages/material-ui/src/Button/Button.js-58-  ButtonBase,
packages/material-ui/src/Button/Button.js-59-  { shouldForwardProp: (prop) => rootShouldForwardProp(prop) || prop === 'classes' },
packages/material-ui/src/Button/Button.js-249-  {},
packages/material-ui/src/Button/Button.js-264-  {},
packages/material-ui/src/Button/Button.js-289-  {},
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-26-  ButtonBase,
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-27-  {},
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-62-  {},
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.js-79-  {},
packages/material-ui/src/Step/Step.js-24-  {},
packages/material-ui/src/Icon/Icon.js-26-  {},
packages/material-ui/src/Avatar/Avatar.js-24-  {},
packages/material-ui/src/Avatar/Avatar.js-67-  {},
packages/material-ui/src/Avatar/Avatar.js-86-  Person,
packages/material-ui/src/Avatar/Avatar.js-87-  {},
packages/material-ui/src/InputBase/InputBase.js-98-  {},
packages/material-ui/src/InputBase/InputBase.js-130-  {},
packages/material-ui/src/Switch/Switch.js-40-  {},
packages/material-ui/src/Switch/Switch.js-95-  SwitchBase,
packages/material-ui/src/Switch/Switch.js-96-  {},
packages/material-ui/src/Switch/Switch.js-169-  {},
packages/material-ui/src/Switch/Switch.js-191-  {},
packages/material-ui/src/Grid/Grid.js-113-  {},
packages/material-ui/src/InputLabel/InputLabel.js-33-  FormLabel,
packages/material-ui/src/InputLabel/InputLabel.js-34-  { shouldForwardProp: (prop) => rootShouldForwardProp(prop) || prop === 'classes' },
packages/material-ui/src/ToggleButton/ToggleButton.js-32-  ButtonBase,
packages/material-ui/src/ToggleButton/ToggleButton.js-33-  {},
packages/material-ui/src/ToggleButton/ToggleButton.js-123-  {},
packages/material-ui/src/FormControl/FormControl.js-24-  {},
packages/material-ui/src/Alert/Alert.js-32-  Paper,
packages/material-ui/src/Alert/Alert.js-33-  {},
packages/material-ui/src/Alert/Alert.js-90-  {},
packages/material-ui/src/Alert/Alert.js-107-  {},
packages/material-ui/src/Alert/Alert.js-120-  {},
packages/material-ui/src/Radio/Radio.js-29-  SwitchBase,
packages/material-ui/src/Radio/Radio.js-30-  { shouldForwardProp: (prop) => rootShouldForwardProp(prop) || prop === 'classes' },
packages/material-ui/src/Chip/Chip.js-47-  {},
packages/material-ui/src/Chip/Chip.js-296-  {},
packages/material-ui/src/Paper/Paper.js-40-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-62-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-194-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-209-  IconButton,
packages/material-ui/src/Autocomplete/Autocomplete.js-210-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-224-  IconButton,
packages/material-ui/src/Autocomplete/Autocomplete.js-225-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-245-  Popper,
packages/material-ui/src/Autocomplete/Autocomplete.js-246-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-270-  Paper,
packages/material-ui/src/Autocomplete/Autocomplete.js-271-  {},
packages/material-ui/src/Autocomplete/Autocomplete.js-282-  {},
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
177:    "typescript": "^4.1.2",
225:    "test"

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "^\s*\)\(\);|styled\(.*\)\(\)|Styled\(.*\)\(\)" packages/*/src docs/src docs/pages --include=*.js --include=*.tsx --include=*.ts | grep -v node_modules | head -30
echo ---; find packages/material-ui-styled-engine* -name "*.test.*" -o -name "*.spec.*" | grep -v node_modules; cat packages/material-ui-styled-engine-sc/src/index.d.ts packages/material-ui-styled-engine-sc/package.json; cat .mocharc.js babel.config.js
git log --oneline -8 -- packages/material-ui-styled-engine-sc/src packages/material-ui/src/styles/experimentalStyled.js; git diff package.json; ls node_modules/styled-components/dist packages/material-ui-styled-engine-sc/node_modules
~~~

**Result 3**

~~~
exit code 2, 0.5s
packages/material-ui/src/NativeSelect/NativeSelect.test.js:97:    const StyledSelect = experimentalStyled(NativeSelect)();
packages/material-ui/src/TablePagination/TablePagination.js:122:)();
packages/material-ui/src/StepContent/StepContent.js:58:)();
---
packages/material-ui-styled-engine/src/GlobalStyles/GlobalStyles.test.js
packages/material-ui-styled-engine-sc/src/GlobalStyles/GlobalStyles.test.js
export * from 'styled-components';
export { default } from 'styled-components';

export { default as StyledEngineProvider } from './StyledEngineProvider';

export { ThemeContext, keyframes, css } from 'styled-components';

export { default as GlobalStyles } from './GlobalStyles';
export * from './GlobalStyles';
{
  "name": "@material-ui/styled-engine-sc",
  "version": "5.0.0-alpha.26",
  "private": false,
  "author": "Material-UI Team",
  "description": "styled() API wrapper package for styled-components.",
  "main": "./src/index.js",
  "keywords": [
    "react",
    "react-component",
    "material-ui",
    "styled-components"
  ],
  "repository": {
    "type": "git",
    "url": "https://github.com/mui-org/material-ui.git",
    "directory": "packages/material-ui-styled"
  },
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/mui-org/material-ui/issues"
  },
  "homepage": "https://material-ui.com/styled/basics/",
  "funding": {
    "type": "opencollective",
    "url": "https://opencollective.com/material-ui"
  },
  "scripts": {
    "build": "yarn build:legacy && yarn build:modern && yarn build:node && yarn build:stable && yarn build:copy-files",
    "build:legacy": "node ../../scripts/build legacy",
    "build:modern": "node ../../scripts/build modern",
    "build:node": "node ../../scripts/build node",
    "build:stable": "node ../../scripts/build stable",
    "build:copy-files": "node ../../scripts/copy-files.js",
    "prebuild": "rimraf build",
    "release": "yarn build && npm publish build --tag next",
    "test": "cd ../../ && cross-env NODE_ENV=test mocha 'packages/material-ui-styles/**/*.test.{js,ts,tsx}'",
    "typescript": "tslint -p tsconfig.json \"{src,test}/**/*.{spec,d}.{ts,tsx}\" && tsc -p tsconfig.json"
  },
  "dependencies": {
    "prop-types": "^15.7.2"
  },
  "peerDependencies": {
    "@types/styled-components": "^5.1.3",
    "styled-components": "^5.0.0"
  },
  "peerDependenciesMeta": {
    "@types/styled-components": {
      "optional": true
    }
  },
  "sideEffects": false,
  "publishConfig": {
    "access": "public"
  },
  "engines": {
    "node": ">=12.0.0"
  }
}
module.exports = {
  extension: ['js', 'ts', 'tsx'],
  ignore: [
    '**/build/**',
    '**/node_modules/**',
    // Mocha seems to ignore .next anyway (maybe because dotfiles?).
    // We're leaving this to make sure.
    'docs/.next/**',
  ],
  recursive: true,
  timeout: (process.env.CIRCLECI === 'true' ? 5 : 2) * 1000, // Circle CI has low-performance CPUs.
  reporter: 'dot',
  require: [require.resolve('./test/utils/setupBabel'), require.resolve('./test/utils/setupJSDOM')],
  'watch-ignore': [
    // default
    '.git',
    // node_modules can be nested with workspaces
    '**/node_modules/**',
    // Unrelated directories with a large number of files
    '**/build/**',
    'docs/.next/**',
  ],
};
const path = require('path');

const errorCodesPath = path.resolve(__dirname, './docs/public/static/error-codes.json');
const missingError = process.env.MUI_EXTRACT_ERROR_CODES === 'true' ? 'write' : 'annotate';

function resolveAliasPath(relativeToBabelConf) {
  const resolvedPath = path.relative(process.cwd(), path.resolve(__dirname, relativeToBabelConf));
  return `./${resolvedPath.replace('\\', '/')}`;
}

const defaultAlias = {
  '@material-ui/core': resolveAliasPath('./packages/material-ui/src'),
  '@material-ui/docs': resolveAliasPath('./packages/material-ui-docs/src'),
  '@material-ui/icons': resolveAliasPath('./packages/material-ui-icons/src'),
  '@material-ui/lab': resolveAliasPath('./packages/material-ui-lab/src'),
  '@material-ui/styled-engine': resolveAliasPath('./packages/material-ui-styled-engine/src'),
  '@material-ui/styled-engine-sc': resolveAliasPath('./packages/material-ui-styled-engine-sc/src'),
  '@material-ui/styles': resolveAliasPath('./packages/material-ui-styles/src'),
  '@material-ui/system': resolveAliasPath('./packages/material-ui-system/src'),
  '@material-ui/private-theming': resolveAliasPath('./packages/material-ui-private-theming/src'),
  '@material-ui/unstyled': resolveAliasPath('./packages/material-ui-unstyled/src'),
  '@material-ui/utils': resolveAliasPath('./packages/material-ui-utils/src'),
};

const productionPlugins = [
  ['babel-plugin-react-remove-properties', { properties: ['data-mui-test'] }],
];

module.exports = function getBabelConfig(api) {
  const useESModules = api.env(['legacy', 'modern', 'stable', 'rollup']);

  const presets = [
    [
      '@babel/preset-env',
      {
        bugfixes: true,
        browserslistEnv: process.env.BABEL_ENV || process.env.NODE_ENV,
        debug: process.env.MUI_BUILD_VERBOSE === 'true',
        modules: useESModules ? false : 'commonjs',
        shippedProposals: api.env('modern'),
      },
    ],
    [
      '@babel/preset-react',
      {
        runtime: 'automatic',
      },
    ],
    '@babel/preset-typescript',
  ];

  const plugins = [
    [
      'babel-plugin-macros',
      {
        muiError: {
          errorCodesPath,
          missingError,
        },
      },
    ],
    'babel-plugin-optimize-clsx',
    // Need the following 3 proposals for all targets in .browserslistrc.
    // With our usage the transpiled loose mode is equivalent to spec mode.
    ['@babel/plugin-proposal-class-properties', { loose: true }],
    ['@babel/plugin-proposal-private-methods', { loose: true }],
    ['@babel/plugin-proposal-object-rest-spread', { loose: true }],
    [
      '@babel/plugin-transform-runtime',
      {
        useESModules,
        // any package needs to declare 7.4.4 as a runtime dependency. default is ^7.0.0
        version: '^7.4.4',
      },
    ],
    '@babel/plugin-transform-react-constant-elements',
    [
      'babel-plugin-transform-react-remove-prop-types',
      {
        mode: 'unsafe-wrap',
      },
    ],
  ];

  if (process.env.NODE_ENV === 'production') {
    plugins.push(...productionPlugins);
  }
  if (process.env.NODE_ENV === 'test') {
    plugins.push([
      'babel-plugin-module-resolver',
      {
        alias: defaultAlias,
        root: ['./'],
      },
    ]);
  }

  return {
    presets,
    plugins,
    ignore: [/@babel[\\|/]runtime/], // Fix a Windows issue.
    env: {
      coverage: {
        plugins: [
          'babel-plugin-istanbul',
          [
            'babel-plugin-module-resolver',
            {
              root: ['./'],
              alias: defaultAlias,
            },
          ],
        ],
      },
      development: {
        plugins: [
          [
            'babel-plugin-module-resolver',
            {
              alias: {
                ...defaultAlias,
                modules: './modules',
                'typescript-to-proptypes': './packages/typescript-to-proptypes/src',
              },
              root: ['./'],
            },
          ],
        ],
      },
      legacy: {
        plugins: [
          // IE11 support
          '@babel/plugin-transform-object-assign',
        ],
      },
      test: {
        sourceMaps: 'both',
        plugins: [
          [
            'babel-plugin-module-resolver',
            {
              root: ['./'],
              alias: defaultAlias,
            },
          ],
        ],
      },
      benchmark: {
        plugins: [
          ...productionPlugins,
          [
            'babel-plugin-module-resolver',
            {
              alias: defaultAlias,
            },
          ],
        ],
      },
    },
  };
};
d7c0ae5958 [core] Create new @material-ui/private-theming package (#25986)
2ea9dfddfa [Drawer] Fix classes forwarded to DOM node for docked drawer (#25870)
dec603b271 [styled-engine] Skip variants resolver for non root slots by default (#25865)
c1ef0efa06 [styled-engine] Fix shouldForwardProp on slots (#25780)
23bfe374df [styled] Fix override logic to support component without root (#25143)
5aba9087c2 [Skeleton] Migrate to emotion (#24652)
2c42921936 [styled-engine] Fix GlobalStyles not to throw when no theme is available (#24671)
d396490e62 [core] Do not forward classes prop by default in experimentalStyled (#24451)
diff --git a/package.json b/package.json
index 30d3698464..8da6046798 100644
--- a/package.json
+++ b/package.json
@@ -83,17 +83,20 @@
     "@rollup/plugin-replace": "^2.3.1",
     "@testing-library/dom": "^7.22.1",
     "@testing-library/react": "^11.0.2",
-    "@types/chai": "^4.2.3",
+    "@types/chai": "^4.3.20",
     "@types/chai-dom": "^0.0.10",
     "@types/enzyme": "^3.10.3",
-    "@types/format-util": "^1.0.1",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^9.0.0",
     "@types/jsdom": "^16.1.0",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^8.0.0",
     "@types/prettier": "^2.0.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^17.0.3",
-    "@types/sinon": "^10.0.0",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^10.0.20",
+    "@types/testing-library__react": "^10.2.0",
     "@types/webpack": "^4.41.22",
     "@types/yargs": "^16.0.0",
     "@typescript-eslint/eslint-plugin": "^4.11.1",
/usr/bin/ls: cannot access 'packages/material-ui-styled-engine-sc/node_modules': No such file or directory
node_modules/styled-components/dist:
styled-components-macro.cjs.js
styled-components-macro.cjs.js.map
styled-components-macro.esm.js
styled-components-macro.esm.js.map
styled-components.browser.cjs.js
styled-components.browser.cjs.js.map
styled-components.browser.esm.js
styled-components.browser.esm.js.map
styled-components.cjs.js
styled-components.cjs.js.map
styled-components.esm.js
styled-components.esm.js.map
styled-components.js
styled-components.js.map
styled-components.min.js
styled-components.min.js.map

~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,140p packages/material-ui/src/styles/experimentalStyled.test.js; cat packages/material-ui/src/styles/experimentalStyled.d.ts; cat packages/material-ui-styled-engine/src/GlobalStyles/GlobalStyles.test.js; cat packages/material-ui-styled-engine-sc/src/GlobalStyles/GlobalStyles.test.js; grep -n "version" node_modules/styled-components/package.json; grep -n "function css(" -A25 node_modules/styled-components/dist/styled-components.cjs.js; grep -n "function constructWithOptions" -A35 node_modules/styled-components/dist/styled-components.cjs.js
~~~

**Result 4**

~~~
exit code 1, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender, screen } from 'test/utils';
import createTheme from './createTheme';
import styled from './experimentalStyled';
import ThemeProvider from './ThemeProvider';

describe('experimentalStyled', () => {
  const render = createClientRender();

  it('should work', () => {
    const Div = styled('div')`
      width: 200px;
    `;

    const { container } = render(<Div>Test</Div>);

    expect(container.firstChild).toHaveComputedStyle({
      width: '200px',
    });
  });

  it('should work when styles are object', () => {
    const Div = styled('div')({
      width: '200px',
    });

    const { container } = render(<Div>Test</Div>);

    expect(container.firstChild).toHaveComputedStyle({
      width: '200px',
    });
  });

  it('should use defaultTheme if no theme is provided', () => {
    const Div = styled('div')`
      width: ${(props) => props.theme.spacing(1)};
    `;

    const { container } = render(<Div>Test</Div>);

    expect(container.firstChild).toHaveComputedStyle({
      width: '8px',
    });
  });

  it('should use defaultTheme if no theme is provided when styles are object', () => {
    const Div = styled('div')((props) => ({
      width: props.theme.spacing(1),
    }));

    const { container } = render(<Div>Test</Div>);

    expect(container.firstChild).toHaveComputedStyle({
      width: '8px',
    });
  });

  it('should use theme from context if available', () => {
    const Div = styled('div')`
      width: ${(props) => props.theme.spacing(1)};
    `;

    const theme = createTheme({
      spacing: 10,
    });

    const { container } = render(
      <ThemeProvider theme={theme}>
        <Div>Test</Div>
      </ThemeProvider>,
    );

    expect(container.firstChild).toHaveComputedStyle({
      width: '10px',
    });
  });

  it('should use theme from context if available when styles are object', () => {
    const Div = styled('div')((props) => ({
      width: props.theme.spacing(1),
    }));

    const theme = createTheme({
      spacing: 10,
    });

    const { container } = render(
      <ThemeProvider theme={theme}>
        <Div>Test</Div>
      </ThemeProvider>,
    );

    expect(container.firstChild).toHaveComputedStyle({
      width: '10px',
    });
  });

  describe('dynamic styles', () => {
    it('can adapt styles to props', () => {
      const Div = styled('div')`
        font-size: ${(props) => props.scale * 8}px;
        padding-left: ${(props) => props.scale * 2}px;
      `;
      render(<Div scale={4} data-testid="target" />);

      expect(screen.getByTestId('target')).toHaveComputedStyle({
        fontSize: '32px',
        paddingLeft: '8px',
      });
    });

    it('can adapt styles to props when styles are object', () => {
      const DivObj = styled('div')((props) => ({
        fontSize: `${props.scale * 8}px`,
        paddingLeft: `${props.scale * 2}px`,
      }));
      render(<DivObj scale={4} data-testid="target" />);

      expect(screen.getByTestId('target')).toHaveComputedStyle({
        fontSize: '32px',
        paddingLeft: '8px',
      });
    });
  });

  describe('muiOptions', () => {
    /**
     * @type {ReturnType<typeof createTheme>}
     */
    let theme;
    /**
     * @type {ReturnType<typeof styled>}
     */
    let Test;
    /**
     * @type {ReturnType<typeof styled>}
     */
    let TestObj;

import * as React from 'react';
import * as CSS from 'csstype';
import { SxProps } from '@material-ui/system';
import { Theme as DefaultTheme } from './createTheme';

export interface SerializedStyles {
  name: string;
  styles: string;
  map?: string;
  next?: SerializedStyles;
}

export type CSSProperties = CSS.PropertiesFallback<number | string>;
export type CSSPropertiesWithMultiValues = {
  [K in keyof CSSProperties]: CSSProperties[K] | Array<Extract<CSSProperties[K], string>>;
};
export type CSSPseudos = { [K in CSS.Pseudos]?: CSSObject };

export interface CSSOthersObject {
  [propertiesName: string]: CSSInterpolation;
}
export type CSSPseudosForCSSObject = { [K in CSS.Pseudos]?: CSSObject };

export interface ArrayCSSInterpolation extends Array<CSSInterpolation> {}

export interface CSSOthersObjectForCSSObject {
  [propertiesName: string]: CSSInterpolation;
}

export interface CSSObject extends CSSPropertiesWithMultiValues, CSSPseudos, CSSOthersObject {}

export interface ComponentSelector {
  __emotion_styles: any;
}

export type Keyframes = {
  name: string;
  styles: string;
  anim: number;
  toString: () => string;
} & string;

export type Equal<A, B, T, F> = A extends B ? (B extends A ? T : F) : F;

export type InterpolationPrimitive =
  | null
  | undefined
  | boolean
  | number
  | string
  | ComponentSelector
  | Keyframes
  | SerializedStyles
  | CSSObject;

export type CSSInterpolation = InterpolationPrimitive | ArrayCSSInterpolation;

export interface FunctionInterpolation<Props> {
  (props: Props): Interpolation<Props>;
}

export interface ArrayInterpolation<Props> extends Array<Interpolation<Props>> {}

export type Interpolation<Props> =
  | InterpolationPrimitive
  | ArrayInterpolation<Props>
  | FunctionInterpolation<Props>;

/**
 * @desc Utility type for getting props type of React component.
 * It takes `defaultProps` into an account - making props with defaults optional.
 */
export type PropsOf<
  C extends keyof JSX.IntrinsicElements | React.JSXElementConstructor<any>
> = JSX.LibraryManagedAttributes<C, React.ComponentProps<C>>;

export type Overwrapped<T, U> = Pick<T, Extract<keyof T, keyof U>>;

type JSXInEl = JSX.IntrinsicElements;

export interface StyledComponent<InnerProps, StyleProps, Theme extends object>
  extends React.FunctionComponent<InnerProps & StyleProps & { theme?: Theme }>,
    ComponentSelector {
  /**
   * @desc this method is type-unsafe
   */
  withComponent<NewTag extends keyof JSXInEl>(
    tag: NewTag,
  ): StyledComponent<JSXInEl[NewTag], StyleProps, Theme>;
  withComponent<Tag extends React.JSXE
...[925 characters omitted]...
rface CreateStyledComponent<
  ComponentProps extends {},
  SpecificComponentProps extends {} = {},
  JSXProps extends {} = {}
> {
  /**
   * @typeparam AdditionalProps  Additional props to add to your styled component
   */
  <AdditionalProps extends {} = {}>(
    ...styles: Array<
      Interpolation<
        ComponentProps & SpecificComponentProps & AdditionalProps & { theme: DefaultTheme }
      >
    >
  ): StyledComponent<ComponentProps & AdditionalProps, SpecificComponentProps, JSXProps>;

  (
    template: TemplateStringsArray,
    ...styles: Array<
      Interpolation<ComponentProps & SpecificComponentProps & { theme: DefaultTheme }>
    >
  ): StyledComponent<ComponentProps, SpecificComponentProps, JSXProps>;

  /**
   * @typeparam AdditionalProps  Additional props to add to your styled component
   */
  <AdditionalProps extends {}>(
    template: TemplateStringsArray,
    ...styles: Array<
      Interpolation<
        ComponentProps & SpecificComponentProps & AdditionalProps & { theme: DefaultTheme }
      >
    >
  ): StyledComponent<ComponentProps & AdditionalProps, SpecificComponentProps, JSXProps>;
}

export interface CreateMUIStyled<Theme extends object = DefaultTheme> {
  <
    C extends React.ComponentClass<React.ComponentProps<C>>,
    ForwardedProps extends keyof React.ComponentProps<C> = keyof React.ComponentProps<C>
  >(
    component: C,
    options: FilteringStyledOptions<React.ComponentProps<C>, ForwardedProps>,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    Pick<PropsOf<C>, ForwardedProps> & {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    },
    {},
    {
      ref?: React.Ref<InstanceType<C>>;
    }
  >;

  <C extends React.ComponentClass<React.ComponentProps<C>>>(
    component: C,
    options?: StyledOptions,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    PropsOf<C> & {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    },
    {},
    {
      ref?: React.Ref<InstanceType<C>>;
    }
  >;

  <
    C extends React.JSXElementConstructor<React.ComponentProps<C>>,
    ForwardedProps extends keyof React.ComponentProps<C> = keyof React.ComponentProps<C>
  >(
    component: C,
    options: FilteringStyledOptions<React.ComponentProps<C>, ForwardedProps>,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    Pick<PropsOf<C>, ForwardedProps> & {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    }
  >;

  <C extends React.JSXElementConstructor<React.ComponentProps<C>>>(
    component: C,
    options?: StyledOptions,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    PropsOf<C> & {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    }
  >;

  <
    Tag extends keyof JSX.IntrinsicElements,
    ForwardedProps extends keyof JSX.IntrinsicElements[Tag] = keyof JSX.IntrinsicElements[Tag]
  >(
    tag: Tag,
    options: FilteringStyledOptions<JSX.IntrinsicElements[Tag], ForwardedProps>,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    },
    Pick<JSX.IntrinsicElements[Tag], ForwardedProps>
  >;

  <Tag extends keyof JSX.IntrinsicElements>(
    tag: Tag,
    options?: StyledOptions,
    muiOptions?: MuiStyledOptions,
  ): CreateStyledComponent<
    {
      theme?: Theme;
      as?: React.ElementType;
      sx?: SxProps<Theme>;
      styleProps?: Record<string, unknown>;
    },
    JSX.IntrinsicElements[Tag]
  >;
}

/**
 * Custom styled utility that has a default MUI theme.
 *
 * @param tag HTML tag or component that should serve as base.
 * @param options Styled options for the created component.
 * @param muiOptions Material-UI specific style options.
 * @returns React component that has styles attached to it.
 */
declare const experimentalStyled: CreateMUIStyled;

export default experimentalStyled;
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender } from 'test/utils';
import { ThemeProvider } from '@emotion/react';
import styled from '..';
import GlobalStyles from './GlobalStyles';

describe('GlobalStyles', () => {
  const render = createClientRender();

  it('should add global styles', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <div>
        <GlobalStyles styles={`span { color: rgb(0, 0, 255); }`} />
        <span>Blue text</span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should add global styles using JS syntax', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <div>
        <GlobalStyles styles={{ span: { color: 'rgb(0, 0, 255)' } }} />
        <span>Blue text</span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should add global styles using function', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <ThemeProvider theme={{ color: 'rgb(0, 0, 255)' }}>
        <GlobalStyles styles={(theme) => ({ span: { color: theme.color } })} />
        <span>Blue text</span>
      </ThemeProvider>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should not throw if no theme is available', () => {
    expect(() =>
      render(
        <GlobalStyles
          defaultTheme={{ color: 'rgb(0, 0, 255)' }}
          styles={(theme) => ({ span: { color: theme.color } })}
        />,
      ),
    ).not.to.throw();
  });

  it('should give presedence to styled()', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const Span = styled('span')`
      color: rgb(255, 0, 0);
    `;

    const { container } = render(
      <div>
        <GlobalStyles styles={`span { color: rgb(0, 0, 255); }`} />
        <Span>Red text</Span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(255, 0, 0)',
    });
  });

  it('should give presedence to styled() using JS syntax', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const Span = styled('span')({
      color: 'rgb(255, 0, 0)',
    });

    const { container } = render(
      <div>
        <GlobalStyles styles={{ span: { color: 'rgb(0, 0, 255)' } }} />
        <Span>Red text</Span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(255, 0, 0)',
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { createClientRender } from 'test/utils';
import { ThemeProvider } from 'styled-components';
import styled from '..';
import GlobalStyles from './GlobalStyles';

describe('GlobalStyles', () => {
  const render = createClientRender();

  it('should add global styles', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <div>
        <GlobalStyles styles={`span { color: rgb(0, 0, 255); }`} />
        <span>Blue text</span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should add global styles using JS syntax', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <div>
        <GlobalStyles styles={{ span: { color: 'rgb(0, 0, 255)' } }} />
        <span>Blue text</span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should add global styles using function', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const { container } = render(
      <ThemeProvider theme={{ color: 'rgb(0, 0, 255)' }}>
        <GlobalStyles styles={(theme) => ({ span: { color: theme.color } })} />
        <span>Blue text</span>
      </ThemeProvider>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(0, 0, 255)',
    });
  });

  it('should not throw if no theme is available', () => {
    expect(() =>
      render(
        <GlobalStyles
          defaultTheme={{ color: 'rgb(0, 0, 255)' }}
          styles={(theme) => ({ span: { color: theme.color } })}
        />,
      ),
    ).not.to.throw();
  });

  it('should give presedence to styled()', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const Span = styled('span')`
      color: rgb(255, 0, 0);
    `;

    const { container } = render(
      <div>
        <GlobalStyles styles={`span { color: rgb(0, 0, 255); }`} />
        <Span>Red text</Span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(255, 0, 0)',
    });
  });

  it('should give presedence to styled() using JS syntax', function test() {
    if (/jsdom/.test(window.navigator.userAgent)) this.skip();

    const Span = styled('span')({
      color: 'rgb(255, 0, 0)',
    });

    const { container } = render(
      <div>
        <GlobalStyles styles={{ span: { color: 'rgb(0, 0, 255)' } }} />
        <Span>Red text</Span>
      </div>,
    );

    expect(container.getElementsByTagName('span')[0]).toHaveComputedStyle({
      color: 'rgb(255, 0, 0)',
    });
  });
});
3:  "version": "5.2.3",

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/h; cat > /tmp/h/sc.js <<'E'\nconst M=require('module');const o=M._resolveFilename;\nM._resolveFilename=function(r,...a){const p=o.call(this,r,...a);return p.replace('/packages/material-ui-styled-engine/src/','/packages/material-ui-styled-engine-sc/src/')};\nE\nfor f in TablePagination/TablePagination StepContent/StepContent NativeSelect/NativeSelect styles/experimentalStyled; do echo \"=== $f\"; NODE_ENV=test npx mocha --require /tmp/h/sc.js packages/material-ui/src/$f.test.js 2>&1 | tail -60 | cut -c1-300; done\nsed -n 40,62p packages/material-ui/src/StepContent/StepContent.js; sed -n 85,115p packages/material-ui/src/NativeSelect/NativeSelect.test.js",
 "timeout_s": 280
}
~~~

#### 6. bash

~~~
cd /testbed; node -e '
const s=require("fs").readFileSync("node_modules/styled-components/dist/styled-components.cjs.js.map");const m=JSON.parse(s);m.sources.forEach((f,i)=>{if(/constructors\/(css|constructWithOptions)|interleave/.test(f))console.log(f,m.sourcesContent[i])})'; grep -rn "styled-engine-sc" docs/src/pages --include=*.md | head; grep -n "interface ThemedStyledFunctionBase" -A45 node_modules/@types/styled-components/index.d.ts; grep -n "createStyled\b\|args\[0\]" -A6 node_modules/@emotion/styled/base/dist/emotion-styled-base.cjs.dev.js | head -50
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 178.3s
=== TablePagination/TablePagination
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default

TypeError: Cannot read properties of undefined (reading '0')
    at id (/testbed/node_modules/styled-components/dist/styled-components.cjs.js:1:604)
    at options (/testbed/node_modules/styled-components/src/models/Keyframes.js:20:51)
    at defaultStyledResolver (/testbed/node_modules/styled-components/src/models/StyledComponent.js:265:68)
    at muiStyledResolver (/testbed/packages/material-ui/src/styles/experimentalStyled.js:159:23)
    at Object.<anonymous> (/testbed/packages/material-ui/src/TablePagination/TablePagination.js:122:2)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/testbed/packages/material-ui/src/TablePagination/index.js:1:1)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/testbed/packages/material-ui/src/TablePagination/TablePagination.test.js:9:1)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:42:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:55:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:473:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/build/index.cjs:443:71
=== StepContent/StepContent
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default

TypeError: Cannot read properties of undefined (reading '0')
    at id (/testbed/node_modules/styled-components/dist/styled-components.cjs.js:1:604)
    at options (/testbed/node_modules/styled-components/src/models/Keyframes.js:20:51)
    at defaultStyledResolver (/testbed/node_modules/styled-components/src/models/StyledComponent.js:265:68)
    at muiStyledResolver (/testbed/packages/material-ui/src/styles/experimentalStyled.js:159:23)
    at Object.<anonymous> (/testbed/packages/material-ui/src/StepContent/StepContent.js:58:2)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/testbed/packages/material-ui/src/StepContent/index.js:1:1)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.<anonymous> (/testbed/packages/material-ui/src/StepContent/StepContent.test.js:7:1)
    at Module._compile (node:internal/modules/cjs/loader:1198:14)
    at Module._compile (/testbed/node_modules/pirates/lib/index.js:99:24)
    at Module._extensions..js (node:internal/modules/cjs/loader:1252:10)
    at Object.newLoader [as .js] (/testbed/node_modules/pirates/lib/index.js:104:7)
    at Module.load (node:internal/modules/cjs/loader:1076:32)
    at Function.Module._load (node:internal/modules/cjs/loader:911:12)
    at Module.require (node:internal/modules/cjs/loader:1100:19)
    at require (node:internal/modules/cjs/helpers:119:18)
    at Object.exports.requireOrImport (/testbed/node_modules/mocha/lib/esm-utils.js:42:12)
    at Object.exports.loadFilesAsync (/testbed/node_modules/mocha/lib/esm-utils.js:55:34)
    at Mocha.loadFilesAsync (/testbed/node_modules/mocha/lib/mocha.js:473:19)
    at singleRun (/testbed/node_modules/mocha/lib/cli/run-helpers.js:125:15)
    at exports.runMocha (/testbed/node_modules/mocha/lib/cli/run-helpers.js:190:10)
    at Object.exports.handler (/testbed/node_modules/mocha/lib/cli/run.js:362:11)
    at /testbed/node_modules/yargs/build/index.cjs:443:71
=== NativeSelect/NativeSelect
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․,!․․․․․

  8 passing (363ms)
  1 pending
  1 failing

  1) <NativeSelect />
       styled NativeSelect with custom input should not overwritten className:
     TypeError: Cannot read properties of undefined (reading '0')
      at id (node_modules/styled-components/dist/styled-components.cjs.js:1:604)
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at defaultStyledResolver (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at muiStyledResolver (packages/material-ui/src/styles/experimentalStyled.js:159:23)
      at Context.<anonymous> (packages/material-ui/src/NativeSelect/NativeSelect.test.js:97:58)
      at processImmediate (node:internal/timers:466:21)



=== styles/experimentalStyled
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․!!․․․

  29 passing (335ms)
  2 failing

  1) experimentalStyled
       muiOptions
         should set the className when generating the classes:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/styles/experimentalStyled.test.js:529:37)
      at processImmediate (node:internal/timers:466:21)

  2) experimentalStyled
       muiOptions
         should set the className as root if no slot is specified:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/styles/experimentalStyled.test.js:554:37)
      at processImmediate (node:internal/timers:466:21)



  borderLeft: `1px solid ${
    theme.palette.mode === 'light' ? theme.palette.grey[400] : theme.palette.grey[600]
  }`,
  /* Styles applied to the root element if `last={true}` (controlled by `Step`). */
  ...(styleProps.last && {
    borderLeft: 'none',
  }),
}));

/* Styles applied to the Transition component. */
const StepContentTransition = experimentalStyled(
  Collapse,
  {},
  {
    name: 'MuiStepContent',
    slot: 'Transition',
    overridesResolver: (props, styles) => styles.transition,
  },
)();

const StepContent = React.forwardRef(function StepContent(inProps, ref) {
  const props = useThemeProps({ props: inProps, name: 'MuiStepContent' });
  const {
    });

    const { container } = render(
      <ThemeProvider theme={theme}>
        <NativeSelect {...defaultProps} />
      </ThemeProvider>,
    );

    expect(container.getElementsByClassName(classes.icon)[0]).to.toHaveComputedStyle(iconStyle);
  });

  it('styled NativeSelect with custom input should not overwritten className', () => {
    const StyledSelect = experimentalStyled(NativeSelect)();
    const { getByTestId } = render(
      <StyledSelect
        className="foo"
        input={<Input data-testid="root" className="bar" />}
        value=""
      />,
    );
    expect(getByTestId('root')).to.have.class('foo');
    expect(getByTestId('root')).to.have.class('bar');
  });
});

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Result 6**

~~~
exit code 0, 0.4s
docs/src/pages/getting-started/installation/installation.md:27:npm install @material-ui/core@next @material-ui/styled-engine-sc@next styled-components
docs/src/pages/getting-started/installation/installation.md:30:yarn add @material-ui/core@next @material-ui/styled-engine-sc@next styled-components
docs/src/pages/guides/interoperability/interoperability-es.md:94:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability-es.md:250:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability-es.md:496:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability.md:90:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability.md:243:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability.md:492:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability-ja.md:94:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
docs/src/pages/guides/interoperability/interoperability-ja.md:250:**Note:** If you are using styled-components and have `StyleSheetManager` with a custom `target`, make sure that the target is the first element in the HTML `<head>`. If you are curious to see how it can be done, you can take a look on the `StylesProvider` implementation in the `@material-ui/styled-engine-sc` package.
192:export interface ThemedStyledFunctionBase<
193-    C extends keyof JSX.IntrinsicElements | React.ComponentType<any>,
194-    T extends object,
195-    O extends object = {},
196-    A extends keyof any = never
197-> {
198-    (first: TemplateStringsArray): StyledComponent<C, T, O, A>;
199-    (
200-        first:
201-            | TemplateStringsArray
202-            | CSSObject
203-            | InterpolationFunction<ThemedStyledProps<StyledComponentPropsWithRef<C> & O, T>>,
204-        ...rest: Array<Interpolation<ThemedStyledProps<StyledComponentPropsWithRef<C> & O, T>>>
205-    ): StyledComponent<C, T, O, A>;
206-    <U extends object>(
207-        first:
208-            | TemplateStringsArray
209-            | CSSObject
210-            | InterpolationFunction<ThemedStyledProps<StyledComponentPropsWithRef<C> & O & U, T>>,
211-        ...rest: Array<Interpolation<ThemedStyledProps<StyledComponentPropsWithRef<C> & O & U, T>>>
212-    ): StyledComponent<C, T, O & U, A>;
213-}
214-
215-export interface ThemedStyledFunction<
216-    C extends keyof JSX.IntrinsicElements | React.ComponentType<any>,
217-    T extends object,
218-    O extends object = {},
219-    A extends keyof any = never
220-> extends ThemedStyledFunctionBase<C, T, O, A> {
221-    // Fun thing: 'attrs' can also provide a polymorphic 'as' prop
222-    // My head already hurts enough so maybe later...
223-    attrs<
224-        U,
225-        NewA extends Partial<StyledComponentPropsWithRef<C> & U> & {
226-            [others: string]: any;
227-        } = {}
228-    >(
229-        attrs: Attrs<StyledComponentPropsWithRef<C> & U, NewA, T>,
230-    ): ThemedStyledFunction<C, T, O & NewA, A | keyof NewA>;
231-
232-    withConfig: <Props extends O = O>(
233-        config: StyledConfig<StyledComponentPropsWithRef<C> & Props>,
234-    ) => ThemedStyledFunction<C, T, Props, A>;
235-}
236-
237-export type StyledFunction<C extends keyof JSX.IntrinsicElements | React.ComponentType<any>> = ThemedStyledFunction<
49:var createStyled = function createStyled(tag, options) {
50-  if (process.env.NODE_ENV !== 'production') {
51-    if (tag === undefined) {
52-      throw new Error('You are trying to create a styled element with an undefined component.\nYou may have forgotten to import it.');
53-    }
54-  }
55-
--
77:    if (args[0] == null || args[0].raw === undefined) {
78-      styles.push.apply(styles, args);
79-    } else {
80:      if (process.env.NODE_ENV !== 'production' && args[0][0] === undefined) {
81-        console.error(ILLEGAL_ESCAPE_SEQUENCE_ERROR);
82-      }
83-
84:      styles.push(args[0][0]);
85-      var len = args.length;
86-      var i = 1;
87-
88-      for (; i < len; i++) {
89:        if (process.env.NODE_ENV !== 'production' && args[0][i] === undefined) {
90-          console.error(ILLEGAL_ESCAPE_SEQUENCE_ERROR);
91-        }
92-
93:        styles.push(args[i], args[0][i]);
94-      }
95-    } // $FlowFixMe: we need to cast StatelessFunctionalComponent to our PrivateStyledComponent class
96-
97-
98-    var Styled = react.withEmotionCache(function (props, cache, ref) {
99-      var finalTag = shouldUseAs && props.as || baseTag;
--
180:      return createStyled(nextTag, _extends__default['default']({}, options, nextOptions, {
181-        shouldForwardProp: composeShouldForwardProps(Styled, nextOptions, true)
182-      })).apply(void 0, styles);
183-    };
184-
185-    return Styled;
186-  };
--
189:exports.default = createStyled;

~~~

#### 7. create

~~~
{
 "path": "packages/material-ui-styled-engine-sc/src/styled.test.js",
 "content": "import * as React from 'react';\nimport { expect } from 'chai';\nimport { createClientRender } from 'test/utils';\nimport styled from '@material-ui/styled-engine-sc';\n\ndescribe('styled', () => {\n  const render = createClientRender();\n\n  [\n    ['without options', undefined],\n    ['with options', { label: 'Test', shouldForwardProp: (prop) => prop !== 'color' }],\n  ].forEach(([description, options]) => {\n    describe(description, () => {\n      it('should work without a style argument', () => {\n        const Span = styled('span', options)();\n        const { container } = render(<Span className=\"foo\">Test</Span>);\n\n        expect(container.firstChild).to.have.tagName('span');\n        expect(container.firstChild).to.have.class('foo');\n        expect(container.firstChild).to.have.text('Test');\n      });\n\n      it('should work with a component and without a style argument', () => {\n        const Child = (props) => <span {...props} />;\n        const StyledChild = styled(Child, options)();\n        const { container } = render(<StyledChild className=\"foo\" />);\n\n        expect(container.firstChild).to.have.class('foo');\n      });\n\n      [undefined, null].forEach((firstArg) => {\n        it(`should apply the other styles if the first one is ${firstArg}`, () => {\n          const Span = styled('span', options)(firstArg, { width: '200px' }, (props) => ({\n            height: props.title,\n          }));\n          const { container } = render(<Span title=\"300px\" />);\n\n          expect(container.firstChild).toHaveComputedStyle({ width: '200px', height: '300px' });\n        });\n      });\n\n      it('should support objects, functions and template literals', () => {\n        const ObjectSpan = styled('span', options)({ width: '200px' });\n        const FunctionSpan = styled('span', options)((props) => ({ width: props.title }));\n        const TemplateSpan = styled('span', options)`\n          width: ${(props) => props.title};\n        `;\n\n        [ObjectSpan, FunctionSpan, TemplateSpan].forEach((Span) => {\n          const { container } = render(<Span title=\"200px\" />);\n          expect(container.firstChild).toHaveComputedStyle({ width: '200px' });\n        });\n      });\n\n      it('should keep the styled-components helpers', () => {\n        const Span = styled('span', options).attrs({ title: 'foo' })({ width: '200px' });\n        const { container } = render(<Span />);\n\n        expect(container.firstChild).to.have.attribute('title', 'foo');\n        expect(container.firstChild).toHaveComputedStyle({ width: '200px' });\n        expect(styled('span', options).withConfig).to.be.a('function');\n      });\n    });\n  });\n\n  it('should apply the options', () => {\n    const Span = styled('span', {\n      label: 'Test',\n      shouldForwardProp: (prop) => prop !== 'title',\n    })();\n    const { container } = render(<Span title=\"foo\" lang=\"en\" />);\n\n    expect(Span.displayName).to.equal('Test');\n    expect(container.firstChild).not.to.have.attribute('title');\n    expect(container.firstChild).to.have.attribute('lang', 'en');\n  });\n});\n"
}
~~~

**Result 7**

~~~
Created packages/material-ui-styled-engine-sc/src/styled.test.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/styles/experimentalStyled.test.js",
 "old": "  it('should use defaultTheme if no theme is provided', () => {",
 "new": "  it('should work without a style argument', () => {\n    const Div = styled(\n      'div',\n      {},\n      { name: 'MuiTest', slot: 'Root', overridesResolver: (props, styles) => styles.root },\n    )();\n    const theme = createTheme({\n      components: { MuiTest: { styleOverrides: { root: { width: '200px' } } } },\n    });\n\n    const { container } = render(\n      <ThemeProvider theme={theme}>\n        <Div sx={{ height: '300px' }}>Test</Div>\n      </ThemeProvider>,\n    );\n\n    expect(container.firstChild).toHaveComputedStyle({\n      width: '200px',\n      height: '300px',\n    });\n  });\n\n  it('should use defaultTheme if no theme is provided', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/styles/experimentalStyled.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; NODE_ENV=test timeout 100 npx mocha --exit packages/material-ui-styled-engine-sc/src/styled.test.js packages/material-ui/src/styles/experimentalStyled.test.js 2>&1 | grep -vi browserslist | cut -c1-200 | head -120
~~~

**Result 9**

~~~
exit code 0, 3.7s

Why you should do it regularly:
including inaccessible elements by default


  !!!!!․․!!!!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  36 passing (334ms)
  9 failing

  1) styled
       should apply the options:
     TypeError: Cannot read properties of undefined (reading 'length')
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:70:7)
      at processImmediate (node:internal/timers:466:21)

  2) styled
       without options
         should work without a style argument:
     TypeError: Cannot read properties of undefined (reading 'length')
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:15:45)
      at processImmediate (node:internal/timers:466:21)

  3) styled
       without options
         should work with a component and without a style argument:
     TypeError: Cannot read properties of undefined (reading 'length')
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:25:51)
      at processImmediate (node:internal/timers:466:21)

  4) styled
       without options
         should apply the other styles if the first one is undefined:
     TypeError: Cannot read properties of undefined (reading '0')
      at id (node_modules/styled-components/dist/styled-components.cjs.js:1:604)
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:33:47)
      at processImmediate (node:internal/timers:466:21)

  5) styled
       without options
         should apply the other styles if the first one is null:
     TypeError: Cannot read properties of null (reading '0')
      at id (node_modules/styled-components/dist/styled-components.cjs.js:1:604)
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:33:47)
      at processImmediate (node:internal/timers:466:21)

  6) styled
       with options
         should work without a style argument:
     TypeError: Cannot read properties of undefined (reading 'length')
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:15:45)
      at processImmediate (node:internal/timers:466:21)

  7) styled
       with options
         should work with a component and without a style argument:
     TypeError: Cannot read properties of undefined (reading 'length')
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:25:51)
      at processImmediate (node:internal/timers:466:21)

  8) styled
       with options
         should apply the other styles if the first one is undefined:
     TypeError: Cannot read properties of undefined (reading '0')
      at id (node_modules/styled-components/dist/styled-components.cjs.js:1:604)
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:33:47)
      at processImmediate (node:internal/timers:466:21)

  9) styled
       with options
         should apply the other styles if the first one is null:
     TypeError: Cannot read properties of null (reading '0')
      at id (node_modules/styled-components/dist/styled-components.cjs.js:1:604)
      at options (node_modules/styled-components/src/models/Keyframes.js:20:51)
      at s (node_modules/styled-components/src/models/StyledComponent.js:265:68)
      at Context.<anonymous> (packages/material-ui-styled-engine-sc/src/styled.test.js:33:47)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
All nine failures trace to styled-components rejecting a missing first argument, which emotion accepts, and StepContent has the same bug. I'm fixing it in the engine adapter so every caller is covered.


~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-styled-engine-sc/src/index.js",
 "old": "  if (options) {\n    return scStyled(tag).withConfig({\n      displayName: options.label,\n      shouldForwardProp: options.shouldForwardProp,\n    });\n  }\n\n  return scStyled(tag);\n}",
 "new": "  let createComponent = scStyled(tag);\n\n  if (options) {\n    createComponent = createComponent.withConfig({\n      displayName: options.label,\n      shouldForwardProp: options.shouldForwardProp,\n    });\n  }\n\n  // Unlike emotion, styled-components throws if the first style argument is missing,\n  // e.g. `styled('div')()`. Fallback to empty styles so that both engines behave the same.\n  const createComponentWithDefaultStyles = (styles, ...interpolations) =>\n    createComponent(styles == null ? {} : styles, ...interpolations);\n\n  // Keep the helpers of styled-components: `.attrs()` and `.withConfig()`.\n  return Object.assign(createComponentWithDefaultStyles, createComponent);\n}"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-styled-engine-sc/src/index.js (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; P=packages/material-ui/src\nNODE_ENV=test timeout 100 npx mocha --exit 'packages/material-ui-styled-engine-sc/src/**/*.test.js' $P/styles/experimentalStyled.test.js $P/{TablePagination/TablePagination,StepContent/StepContent,NativeSelect/NativeSelect}.test.js 2>&1 | tail -30 | cut -c1-200\necho \"=== SC engine\"; NODE_ENV=test timeout 100 npx mocha --exit --require /tmp/h/sc.js $P/styles/experimentalStyled.test.js $P/{TablePagination/TablePagination,StepContent/StepContent,NativeSelect/NativeSelect}.test.js 2>&1 | tail -70 | cut -c1-200\nnpx eslint packages/material-ui-styled-engine-sc/src $P/styles/experimentalStyled.test.js; npx prettier --check packages/material-ui-styled-engine-sc/src/*.js\ncd packages/material-ui-styled-engine-sc && timeout 200 npx tsc -p tsconfig.json | tail -8; cd ../..; git status --short",
 "timeout_s": 280
}
~~~

**Result 11**

~~~
exit code 0, 30.8s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ,,,․,,․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․,,․․․․․․․․․․․․․․․․․․․․․․,,․․․․․,․․․․․․

  87 passing (2s)
  10 pending

=== SC engine
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․!!․․․․․․․․․․․,,․․․․․․․․․․․․․․
  ․․․․․․․․,,․․․․․,․․․․․․

  71 passing (2s)
  5 pending
  2 failing

  1) experimentalStyled
       muiOptions
         should set the className when generating the classes:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/styles/experimentalStyled.test.js:551:37)
      at processImmediate (node:internal/timers:466:21)

  2) experimentalStyled
       muiOptions
         should set the className as root if no slot is specified:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui/src/styles/experimentalStyled.test.js:576:37)
      at processImmediate (node:internal/timers:466:21)



Checking formatting...
All matched files use Prettier code style!
../../node_modules/@testing-library/react/types/index.d.ts(9,9): error TS2305: Module '"react-dom"' has no exported member 'Renderer'.
../../node_modules/@types/react-dom/index.d.ts(41,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(42,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(44,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(46,21): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(47,19): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/index.d.ts(49,12): error TS2304: Cannot find name 'Awaited'.
../../node_modules/@types/react-dom/test-utils/index.d.ts(6,9): error TS2305: Module '"react"' has no exported member 'act'.
 M package.json
 M packages/material-ui-styled-engine-sc/src/index.js
 M packages/material-ui/src/styles/experimentalStyled.test.js
 M yarn.lock
?? custom-reporter.js
?? packages/material-ui-styled-engine-sc/src/styled.test.js

~~~

**Assistant**

~~~
`TablePagination` now loads and renders with `@material-ui/styled-engine-sc`, and the emotion setup behaves as before.

**Cause:** `TablePagination` creates its menu item with `experimentalStyled(MenuItem, …)()`, passing no styles. Emotion accepts that, but styled-components reads the first style argument straight away and throws `Cannot read property '0' of undefined`. `StepContent` does the same thing and crashed the same way.

**Fix:** in `packages/material-ui-styled-engine-sc/src/index.js`, a missing (`undefined` or `null`) first style argument now counts as empty styles, as it does in emotion. This covers `TablePagination`, `StepContent` and any user code that calls `styled(X)()`. The styled-components helpers `.attrs()` and `.withConfig()` still work. No public types changed.

**Tests:**
- **New tests:** I added `styled.test.js` for the styled-components engine and one case in `experimentalStyled.test.js`. Nine of the new engine tests failed before the fix, and all pass now.
- **Default setup:** the `TablePagination`, `StepContent`, `NativeSelect` and `experimentalStyled` test files pass.
- **With styled-components swapped in:** I ran those same four files using a temporary hook outside the repo. The first three all pass; before the fix, two of them couldn't load and one had a failing test.
- **Remaining failures:** two `experimentalStyled` tests that check generated class names still fail in that swapped setup. They failed before the fix too, and I left them alone.

Type-checking the engine package reports errors. The ones I looked at (the end of the output) all come from third-party type packages in `node_modules`, not from this code.
~~~

Session completed.
