# mui__material-ui-26061

Local evaluation result: resolved.

Submitted patch SHA-256: `a63a20149e004ed96388c76c982a9b9e29a1f987b89601aa76f242fc9c83ab63`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -rln "previousElementSibling\|nextElementSibling" packages/*/src docs/src | head -30; grep -n '"test\|"typescript\|"t"' package.json; cat packages/material-ui/src/MenuList/MenuList.js; ls -d packages/*/src/Tab*
~~~

**Result 1**

~~~
exit code 0, 1.1s
5a983eadb8 [theme] Fix transition duration default value customization (#26054)
77e4e292e3 Bump @types/sinon from 9.0.11 to 10.0.0 (#26049)
77c74308fc Bump theme-ui from 0.7.3 to 0.7.5 (#26047)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui/src/MenuList/MenuList.js
packages/material-ui/src/Tabs/Tabs.js
43:    "t": "node test/cli.js",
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
178:    "typescript": "^4.1.2",
226:    "test"
import * as React from 'react';
import { isFragment } from 'react-is';
import PropTypes from 'prop-types';
import ownerDocument from '../utils/ownerDocument';
import List from '../List';
import getScrollbarSize from '../utils/getScrollbarSize';
import useForkRef from '../utils/useForkRef';
import useEnhancedEffect from '../utils/useEnhancedEffect';

function nextItem(list, item, disableListWrap) {
  if (list === item) {
    return list.firstChild;
  }
  if (item && item.nextElementSibling) {
    return item.nextElementSibling;
  }
  return disableListWrap ? null : list.firstChild;
}

function previousItem(list, item, disableListWrap) {
  if (list === item) {
    return disableListWrap ? list.firstChild : list.lastChild;
  }
  if (item && item.previousElementSibling) {
    return item.previousElementSibling;
  }
  return disableListWrap ? null : list.lastChild;
}

function textCriteriaMatches(nextFocus, textCriteria) {
  if (textCriteria === undefined) {
    return true;
  }
  let text = nextFocus.innerText;
  if (text === undefined) {
    // jsdom doesn't support innerText
    text = nextFocus.textContent;
  }
  text = text.trim().toLowerCase();
  if (text.length === 0) {
    return false;
  }
  if (textCriteria.repeating) {
    return text[0] === textCriteria.keys[0];
  }
  return text.indexOf(textCriteria.keys.join('')) === 0;
}

function moveFocus(
  list,
  currentFocus,
  disableListWrap,
  disabledItemsFocusable,
  traversalFunction,
  textCriteria,
) {
  let wrappedOnce = false;
  let nextFocus = traversalFunction(list, currentFocus, currentFocus ? disableListWrap : false);

  while (nextFocus) {
    // Prevent infinite loop.
    if (nextFocus === list.firstChild) {
      if (wrappedOnce) {
        return;
      }
      wrappedOnce = true;
    }

    // Same logic as useAutocomplete.js
    const nextFocusDisabled = disabledItemsFocusable
      ? false
      : nextFocus.disabled || nextFocus.getAttribute('aria-disabled') === 'true';

    if (
      !nextFocus.hasAttribute('tabindex') ||
      !textCriteriaMatches(nextFocus, textCriteria) ||
      nextFocusDisabled
    ) {
      // Move to the next element.
      nextFocus = traversalFunction(list, nextFocus, disableListWrap);
    } else {
      nextFocus.focus();
      return;
    }
  }
}

/**
 * A permanently displayed menu following https://www.w3.org/TR/wai-aria-practices/#menubutton.
 * It's exposed to help customization of the [`Menu`](/api/menu/) component if you
 * use it separately you need to move focus into the component manually. Once
 * the focus is placed inside the component it is fully keyboard accessible.
 */
const MenuList = React.forwardRef(function MenuList(props, ref) {
  const {
    // private
    // eslint-disable-next-line react/prop-types
    actions,
    autoFocus = false,
    autoFocusItem = false,
    children,
    className,
    disabledItemsFocusable = false,
    disableListWrap = false,
    onKeyDown,
    variant = 'selectedMenu',
    ...other
  } = props;
  const listRef = React.useRef(null);
  const textCriteriaRef = React.useRef({
    keys: [],
    repeating: true,
    previousKeyMatched: true,
    lastTime: null,
  });

  useEnhancedEffect(() => {
    if (autoFocus) {
      listRef.current.focus();
    }
  }, [autoFocus]);

  React.useImperativeHandle(
    actions,
    () => ({
      adjustStyleForScrollbar: (containerElement, theme) => {
        // Let's ignore that piece of logic if users are already overriding the width
        // of the menu.
        const noExplicitWidth = !listRef.current.style.width;
        if (containerElement.clientHeight < listRef.current.clientHeight && noExplicitWidth) {
          const scrollbarSize = `${getScrollbarSize(ownerDocument(containerElement))}px`;
          listRef.current.style[
            theme.direction === 'rtl' ? 'paddingLeft' : 'paddingRight'
          ] = scrollbarSize;
          listRef.current.style.width = `calc(100% + ${scrollbarSize})`;
        }
        return listRef.current;
      },
    }),
    [],
  );

  const handleKeyDown = (event) => {
    const list = listRef.current;
    const key = event.key;
    /**
     * @type {Element} - will always be defined since we are in a keydown handler
     * attached to an element. A keydown event is either dispatched to the activeElement
     * or document.body or document.documentElement. Only the first case will
     * trigger this specific handler.
     */
    const currentFocus = ownerDocument(list).activeElement;

    if (key === 'ArrowDown') {
      // Prevent scroll of the page
      event.preventDefault();
      moveFocus(list, currentFocus, disableListWrap, disabledItemsFocusable, nextItem);
    } else if (key === 'ArrowUp') {
      event.preventDefault();
      moveFocus(list, currentFocus, disableListWrap, disabledItemsFocusable, previousItem);
    } else if (key === 'Home') {
      event.preventDefault();
      moveFocus(list, null, disableListWrap, disabledItemsFocusable, nextItem);
    } else if (key === 'End') {
      event.preventDefault();
      moveFocus(list, null, disableListWrap, disabledItemsFocusable, previousItem);
    } else if (key.length === 1) {
      const criteria = textCriteriaRef.current;
      const lowerKey = key.toLowerCase();
      const currTime = performance.now();
      if (criteria.keys.length > 0) {
        // Reset
        if (currTime - criteria.lastTime > 500) {
          criteria.keys = [];
          criteria.repeating = true;
          criteria.previousKeyMatched = true;
        } else if (criteria.repeating && lowerKey !== criteria.keys[0]) {
          criteria.repeating = false;
        }
      }
      criteria.lastTime = currTime;
      criteria.keys.push(lowerKey);
      const keepFocusOnCurrent =
        currentFocus && !criteria.repeating && textCriteriaMatches(currentFocus, criteria);
      if (
        criteria.previousKeyMatched &&
        (keepFocusOnCurrent ||
          moveFocus(list, currentFocus, false, disabledItemsFocusable, nextItem, criteria))
      ) {
        event.preventDefault();
      } else {
        criteria.previousKeyMatched = false;
      }
    }

    if (onKeyDown) {
      onKeyDown(event);
    }
  };

  const handleRef = useForkRef(listRef, ref);

  /**
   * the index of the item should receive focus
   * in a `variant="selectedMenu"` it's the first `selected` item
   * otherwise it's the very first item.
   */
  let activeItemIndex = -1;
  // since we inject focus related props into children we have to do a lookahead
  // to check if there is a `selected` item. We're looking for the last `selected`
  // item and use the first valid item as a fallback
  React.Children.forEach(children, (child, index) => {
    if (!React.isValidElement(child)) {
      return;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: The Menu component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    if (!child.props.disabled) {
      if (variant === 'selectedMenu' && child.props.selected) {
        activeItemIndex = index;
      } else if (activeItemIndex === -1) {
        activeItemIndex = index;
      }
    }
  });

  const items = React.Children.map(children, (child, index) => {
    if (index === activeItemIndex) {
      const newChildProps = {};
      if (autoFocusItem) {
        newChildProps.autoFocus = true;
      }
      if (child.props.tabIndex === undefined && variant === 'selectedMenu') {
        newChildProps.tabIndex = 0;
      }

      return React.cloneElement(child, newChildProps);
    }

    return child;
  });

  return (
    <List
      role="menu"
      ref={handleRef}
      className={className}
      onKeyDown={handleKeyDown}
      tabIndex={autoFocus ? 0 : -1}
      {...other}
    >
      {items}
    </List>
  );
});

MenuList.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * If `true`, will focus the `[role="menu"]` container and move into tab order.
   * @default false
   */
  autoFocus: PropTypes.bool,
  /**
   * If `true`, will focus the first menuitem if `variant="menu"` or selected item
   * if `variant="selectedMenu"`.
   * @default false
   */
  autoFocusItem: PropTypes.bool,
  /**
   * MenuList contents, normally `MenuItem`s.
   */
  children: PropTypes.node,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * If `true`, will allow focus on disabled items.
   * @default false
   */
  disabledItemsFocusable: PropTypes.bool,
  /**
   * If `true`, the menu items will not wrap focus.
   * @default false
   */
  disableListWrap: PropTypes.bool,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * The variant to use. Use `menu` to prevent selected items from impacting the initial focus
   * and the vertical alignment relative to the anchor element.
   * @default 'selectedMenu'
   */
  variant: PropTypes.oneOf(['menu', 'selectedMenu']),
};

export default MenuList;
packages/material-ui-icons/src/Tab.js
packages/material-ui-icons/src/TabOutlined.js
packages/material-ui-icons/src/TabRounded.js
packages/material-ui-icons/src/TabSharp.js
packages/material-ui-icons/src/TabTwoTone.js
packages/material-ui-icons/src/TabUnselected.js
packages/material-ui-icons/src/TabUnselectedOutlined.js
packages/material-ui-icons/src/TabUnselectedRounded.js
packages/material-ui-icons/src/TabUnselectedSharp.js
packages/material-ui-icons/src/TabUnselectedTwoTone.js
packages/material-ui-icons/src/TableChart.js
packages/material-ui-icons/src/TableChartOutlined.js
packages/material-ui-icons/src/TableChartRounded.js
packages/material-ui-icons/src/TableChartSharp.js
packages/material-ui-icons/src/TableChartTwoTone.js
packages/material-ui-icons/src/TableRows.js
packages/material-ui-icons/src/TableRowsOutlined.js
packages/material-ui-icons/src/TableRowsRounded.js
packages/material-ui-icons/src/TableRowsSharp.js
packages/material-ui-icons/src/TableRowsTwoTone.js
packages/material-ui-icons/src/TableView.js
packages/material-ui-icons/src/TableViewOutlined.js
packages/material-ui-icons/src/TableViewRounded.js
packages/material-ui-icons/src/TableViewSharp.js
packages/material-ui-icons/src/TableViewTwoTone.js
packages/material-ui-icons/src/Tablet.js
packages/material-ui-icons/src/TabletAndroid.js
packages/material-ui-icons/src/TabletAndroidOutlined.js
packages/material-ui-icons/src/TabletAndroidRounded.js
packages/material-ui-icons/src/TabletAndroidSharp.js
packages/material-ui-icons/src/TabletAndroidTwoTone.js
packages/material-ui-icons/src/TabletMac.js
packages/material-ui-icons/src/TabletMacOutlined.js
packages/material-ui-icons/src/TabletMacRounded.js
packages/material-ui-icons/src/TabletMacSharp.js
packages/material-ui-icons/src/TabletMacTwoTone.js
packages/material-ui-icons/src/TabletOutlined.js
packages/material-ui-icons/src/TabletRounded.js
packages/material-ui-icons/src/TabletSharp.js
packages/material-ui-icons/src/TabletTwoTone.js
packages/material-ui-lab/src/TabContext
packages/material-ui-lab/src/TabList
packages/material-ui-lab/src/TabPanel
packages/material-ui/src/Tab
packages/material-ui/src/TabScrollButton
packages/material-ui/src/Table
packages/material-ui/src/TableBody
packages/material-ui/src/TableCell
packages/material-ui/src/TableContainer
packages/material-ui/src/TableFooter
packages/material-ui/src/TableHead
packages/material-ui/src/TablePagination
packages/material-ui/src/TableRow
packages/material-ui/src/TableSortLabel
packages/material-ui/src/Tabs

~~~

#### 2. bash

~~~
cd /testbed; grep -rn "handleKeyDown" packages/*/src/Tabs* packages/*/src/TabsList* packages/*/src/TabList*; grep -n "keyboard" -A330 packages/material-ui/src/Tabs/Tabs.test.js; sed -n 480,720p packages/material-ui/src/Tabs/Tabs.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
packages/material-ui/src/Tabs/Tabs.test.js:786:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:790:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:809:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:810:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:815:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:819:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:840:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:841:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:846:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:850:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:869:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:870:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:875:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:879:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:900:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:901:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:908:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:912:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:931:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:932:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:937:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:941:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:962:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:963:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:968:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:972:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:991:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:992:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:997:            const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:1001:                onKeyDown={handleKeyDown}
packages/material-ui/src/Tabs/Tabs.test.js:1022:            expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:1023:            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:1033:          const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:1035:            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} value={1}>
packages/material-ui/src/Tabs/Tabs.test.js:1050:          expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:1051:          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:1056:          const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:1058:            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} selectionFollowsFocus value={2}>
packages/material-ui/src/Tabs/Tabs.test.js:1074:          expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:1075:          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:1082:          const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:1084:            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} value={1}>
packages/material-ui/src/Tabs/Tabs.test.js:1099:          expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:1100:          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.test.js:1105:          const handleKeyDown = spy();
packages/material-ui/src/Tabs/Tabs.test.js:1107:            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} selectionFollowsFocus value={0}>
packages/material-ui/src/Tabs/Tabs.test.js:1123:          expect(handleKeyDown.callCount).to.equal(1);
packages/material-ui/src/Tabs/Tabs.test.js:1124:          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
packages/material-ui/src/Tabs/Tabs.js:590:  const handleKeyDown = (event) => {
packages/material-ui/src/Tabs/Tabs.js:663:          onKeyDown={handleKeyDown}
/usr/bin/grep: packages/*/src/TabsList*: No such file or directory
768:  describe('keyboard navigation when focus is on a tab', () => {
769-    [
770-      ['horizontal', 'ltr', 'ArrowLeft', 'ArrowRight'],
771-      ['horizontal', 'rtl', 'ArrowRight', 'ArrowLeft'],
772-      ['vertical', undefined, 'ArrowUp', 'ArrowDown'],
773-    ].forEach((entry) => {
774-      const [orientation, direction, previousItemKey, nextItemKey] = entry;
775-
776-      let wrapper;
777-      before(() => {
778-        const theme = createTheme({ direction });
779-        wrapper = ({
...[9935 characters omitted]...
be('when focus is on a tab regardless of orientation', () => {
1030-      describe('Home', () => {
1031-        it('moves focus to the first tab without activating it', () => {
1032-          const handleChange = spy();
1033-          const handleKeyDown = spy();
1034-          const { getAllByRole } = render(
1035-            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} value={1}>
1036-              <Tab />
1037-              <Tab />
1038-              <Tab />
1039-            </Tabs>,
1040-          );
1041-          const [firstTab, , lastTab] = getAllByRole('tab');
1042-          act(() => {
1043-            lastTab.focus();
1044-          });
1045-
1046-          fireEvent.keyDown(lastTab, { key: 'Home' });
1047-
1048-          expect(firstTab).toHaveFocus();
1049-          expect(handleChange.callCount).to.equal(0);
1050-          expect(handleKeyDown.callCount).to.equal(1);
1051-          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
1052-        });
1053-
1054-        it('when `selectionFollowsFocus` moves focus to the first tab without activating it', () => {
1055-          const handleChange = spy();
1056-          const handleKeyDown = spy();
1057-          const { getAllByRole } = render(
1058-            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} selectionFollowsFocus value={2}>
1059-              <Tab />
1060-              <Tab />
1061-              <Tab />
1062-            </Tabs>,
1063-          );
1064-          const [firstTab, , lastTab] = getAllByRole('tab');
1065-          act(() => {
1066-            lastTab.focus();
1067-          });
1068-
1069-          fireEvent.keyDown(lastTab, { key: 'Home' });
1070-
1071-          expect(firstTab).toHaveFocus();
1072-          expect(handleChange.callCount).to.equal(1);
1073-          expect(handleChange.firstCall.args[1]).to.equal(0);
1074-          expect(handleKeyDown.callCount).to.equal(1);
1075-          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
1076-        });
1077-      });
1078-
1079-      describe('End', () => {
1080-        it('moves focus to the last tab without activating it', () => {
1081-          const handleChange = spy();
1082-          const handleKeyDown = spy();
1083-          const { getAllByRole } = render(
1084-            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} value={1}>
1085-              <Tab />
1086-              <Tab />
1087-              <Tab />
1088-            </Tabs>,
1089-          );
1090-          const [firstTab, , lastTab] = getAllByRole('tab');
1091-          act(() => {
1092-            firstTab.focus();
1093-          });
1094-
1095-          fireEvent.keyDown(firstTab, { key: 'End' });
1096-
1097-          expect(lastTab).toHaveFocus();
1098-          expect(handleChange.callCount).to.equal(0);
      } else {
        const scrollLeft = getNormalizedScrollLeft(tabsRef.current, theme.direction);
        // use 1 for the potential rounding error with browser zooms.
        showStartScroll = isRtl ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
        showEndScroll = !isRtl ? scrollLeft < scrollWidth - clientWidth - 1 : scrollLeft > 1;
      }

      if (showStartScroll !== displayScroll.start || showEndScroll !== displayScroll.end) {
        setDisplayScroll({ start: showStartScroll, end: showEndScroll });
      }
    }
  });

  React.useEffect(() => {
    const handleResize = debounce(() => {
      updateIndicatorState();
      updateScrollButtonState();
    });

    const win = ownerWindow(tabsRef.current);
    win.addEventListener('resize', handleResize);
    return () => {
      handleResize.clear();
      win.removeEventListener('resize', handleResize);
    };
  }, [updateIndicatorState, updateScrollButtonState]);

  const handleTabsScroll = React.useMemo(
    () =>
      debounce(() => {
        updateScrollButtonState();
      }),
    [updateScrollButtonState],
  );

  React.useEffect(() => {
    return () => {
      handleTabsScroll.clear();
    };
  }, [handleTabsScroll]);

  React.useEffect(() => {
    setMounted(true);
  }, []);

  React.useEffect(() => {
    updateIndicatorState();
    updateScrollButtonState();
  });

  React.useEffect(() => {
    // Don't animate on the first render.
    scrollSelectedIntoView(defaultIndicatorStyle !== indicatorStyle);
  }, [scrollSelectedIntoView, indicatorStyle]);

  React.useImperativeHandle(
    action,
    () => ({
      updateIndicator: updateIndicatorState,
      updateScrollButtons: updateScrollButtonState,
    }),
    [updateIndicatorState, updateScrollButtonState],
  );

  const indicator = (
    <TabsIndicator
      {...TabIndicatorProps}
      className={clsx(classes.indicator, TabIndicatorProps.className)}
      styleProps={styleProps}
      style={{
        ...indicatorStyle,
        ...TabIndicatorProps.style,
      }}
    />
  );

  let childIndex = 0;
  const children = React.Children.map(childrenProp, (child) => {
    if (!React.isValidElement(child)) {
      return null;
    }

    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: The Tabs component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    const childValue = child.props.value === undefined ? childIndex : child.props.value;
    valueToIndex.set(childValue, childIndex);
    const selected = childValue === value;

    childIndex += 1;
    return React.cloneElement(child, {
      fullWidth: variant === 'fullWidth',
      indicator: selected && !mounted && indicator,
      selected,
      selectionFollowsFocus,
      onChange,
      textColor,
      value: childValue,
      ...(childIndex === 1 && value === false && !child.props.tabIndex ? { tabIndex: 0 } : {}),
    });
  });

  const handleKeyDown = (event) => {
    const { target } = event;
    // Keyboard navigation assumes that [role="tab"] are siblings
    // though we might warn in the future about nested, interactive elements
    // as a a11y violation
    const role = target.getAttribute('role');
    if (role !== 'tab') {
      return;
    }

    let newFocusTarget = null;
    let previousItemKey = orientation === 'horizontal' ? 'ArrowLeft' : 'ArrowUp';
    let nextItemKey = orientation === 'horizontal' ? 'ArrowRight' : 'ArrowDown';
    if (orientation === 'horizontal' && isRtl) {
      // swap previousItemKey with nextItemKey
      previousItemKey = 'ArrowRight';
      nextItemKey = 'ArrowLeft';
    }

    switch (event.key) {
      case previousItemKey:
        newFocusTarget = target.previousElementSibling || tabListRef.current.lastChild;
        break;
      case nextItemKey:
        newFocusTarget = target.nextElementSibling || tabListRef.current.firstChild;
        break;
      case 'Home':
        newFocusTarget = tabListRef.current.firstChild;
        break;
      case 'End':
        newFocusTarget = tabListRef.current.lastChild;
        break;
      default:
        break;
    }

    if (newFocusTarget !== null) {
      newFocusTarget.focus();
      event.preventDefault();
    }
  };

  const conditionalElements = getConditionalElements();

  return (
    <TabsRoot
      className={clsx(classes.root, className)}
      styleProps={styleProps}
      ref={ref}
      as={component}
      {...other}
    >
      {conditionalElements.scrollButtonStart}
      {conditionalElements.scrollbarSizeListener}
      <TabsScroller
        className={classes.scroller}
        styleProps={styleProps}
        style={{
          overflow: scrollerStyle.overflow,
          [vertical ? `margin${isRtl ? 'Left' : 'Right'}` : 'marginBottom']: visibleScrollbar
            ? undefined
            : -scrollerStyle.scrollbarWidth,
        }}
        ref={tabsRef}
        onScroll={handleTabsScroll}
      >
        {/* The tablist isn't interactive but the tabs are */}
        <FlexContainer
          aria-label={ariaLabel}
          aria-labelledby={ariaLabelledBy}
          aria-orientation={orientation === 'vertical' ? 'vertical' : null}
          className={classes.flexContainer}
          styleProps={styleProps}
          onKeyDown={handleKeyDown}
          ref={tabListRef}
          role="tablist"
        >
          {children}
        </FlexContainer>
        {mounted && indicator}
      </TabsScroller>
      {conditionalElements.scrollButtonEnd}
    </TabsRoot>
  );
});

Tabs.propTypes /* remove-proptypes */ = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Callback fired when the component mounts.
   * This is useful when you want to trigger an action programmatically.
   * It supports two actions: `updateIndicator()` and `updateScrollButtons()`
   *
   * @param {object} actions This object contains all possible actions
   * that can be triggered programmatically.
   */
  action: refType,
  /**
   * If `true`, the scroll buttons aren't forced hidden on mobile.
   * By default the scroll buttons are hidden on mobile and takes precedence over `scrollButtons`.
   * @default false
   */
  allowScrollButtonsMobile: PropTypes.bool,
  /**
   * The label for the Tabs as a string.
   */
  'aria-label': PropTypes.string,
  /**
   * An id or list of ids separated by a space that label the Tabs.
   */
  'aria-labelledby': PropTypes.string,
  /**
   * If `true`, the tabs are centered.
   * This prop is intended for large views.
   * @default false
   */
  centered: PropTypes.bool,
  /**
   * The content of the component.
   */
  children: PropTypes.node,
  /**
   * Override or extend the styles applied to the component.
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */

~~~

#### 3. bash

~~~
cd /testbed; sed -n 1,30p packages/material-ui/src/Tabs/Tabs.test.js; sed -n 768,1132p packages/material-ui/src/Tabs/Tabs.test.js | sed -n '1,45p;105,265p;308,365p'; sed -n 1,30p packages/material-ui/src/Tabs/Tabs.js; grep -n "disabled" packages/material-ui/src/MenuList/*.test.js packages/material-ui/src/Tab/Tab.js packages/material-ui/src/ButtonBase/ButtonBase.js test/integration/MenuList.test.js packages/material-ui/test/integration/MenuList.test.js; grep -n -i "keyboard" -A25 docs/src/pages/components/tabs/tabs.md
~~~

**Result 3**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { spy, useFakeTimers } from 'sinon';
import {
  createMount,
  describeConformanceV5,
  act,
  createClientRender,
  fireEvent,
  screen,
  createServerRender,
} from 'test/utils';
import Tab from '@material-ui/core/Tab';
import Tabs, { tabsClasses as classes } from '@material-ui/core/Tabs';
import { createTheme, ThemeProvider } from '@material-ui/core/styles';
import capitalize from '../utils/capitalize';

function findScrollButton(container, direction) {
  return container.querySelector(`svg[data-testid="KeyboardArrow${capitalize(direction)}Icon"]`);
}

function hasLeftScrollButton(container) {
  const scrollButton = findScrollButton(container, 'left');

  if (!scrollButton) {
    return false;
  }

  return !scrollButton.parentElement.classList.contains('Mui-disabled');
}
  describe('keyboard navigation when focus is on a tab', () => {
    [
      ['horizontal', 'ltr', 'ArrowLeft', 'ArrowRight'],
      ['horizontal', 'rtl', 'ArrowRight', 'ArrowLeft'],
      ['vertical', undefined, 'ArrowUp', 'ArrowDown'],
    ].forEach((entry) => {
      const [orientation, direction, previousItemKey, nextItemKey] = entry;

      let wrapper;
      before(() => {
        const theme = createTheme({ direction });
        wrapper = ({ children }) => <ThemeProvider theme={theme}>{children}</ThemeProvider>;
      });

      describe(`when focus is on a tab element in a ${orientation} ${direction} tablist`, () => {
        describe(previousItemKey, () => {
          it('moves focus to the last tab without activating it if focus is on the first tab', () => {
            const handleChange = spy();
            const handleKeyDown = spy();
            const { getAllByRole } = render(
              <Tabs
                onChange={handleChange}
                onKeyDown={handleKeyDown}
                orientation={orientation}
                value={1}
              >
                <Tab />
                <Tab />
                <Tab />
              </Tabs>,
              { wrapper },
            );
            const [firstTab, , lastTab] = getAllByRole('tab');
            act(() => {
              firstTab.focus();
            });

            fireEvent.keyDown(firstTab, { key: previousItemKey });

            expect(lastTab).toHaveFocus();
            expect(handleChange.callCount).to.equal(0);
            expect(handleKeyDown.callCount).to.equal(1);
            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
          });


          it('when `selectionFollowsFocus` moves focus to the previous tab while activating it', () => {
            const handleChange = spy();
            const handleKeyDown = spy();
            const { getAllByRole } = render(
              <Tabs
                onChange={handleChange}
                onKeyDown={handleKeyDown}
                orientation={orientation}
                selectionFollowsFocus
                value={1}
              >
                <Tab />
                <Tab />
                <Tab />
              </Tabs>,
              { wrapper },
            );
            const [firstTab, secondTab] = getAllByRole('tab');
            act(() => {
              secondTab.focus();
            });

            fireEvent.keyDown(secondTab, { key: previousItemKey });

            expect(firstTab).toHaveFocus();
            expect(handleChange.callCount).to.equal(1);
            expect(handleChange.firstCall.args[1]).to.equal(0);
            expect(handleKeyDown.callCount).to.equal(1);
            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
          });
        });

        describe(nextItemKey, () => {
          it('moves focus to the first tab without activating it if focus is on the last tab', () => {
            const handleChange = spy();
            const handleKeyDown = spy();
            const { getAllByRole } = render(
              <Tabs
                onChange={handleChange}
                onKeyDown={handleKeyDown}
                orientation={orientation}
                value={1}
              >
                <Tab />
                <Tab />
                <Tab />
              </Tabs>,
              { wrapper },
            );
            const [firstTab, , lastTab] = getAllByRole('tab');
            act(() => {
              lastTab.focus();
            });

            fireEvent.keyDown(lastTab, { key: nextItemKey });

            expect(firstTab).toHaveFocus();
            expect(handleChange.callCount).to.equal(0);
            expect(handleKeyDown.callCount).to.equal(1);
            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
          });

          it('when `selectionFollowsFocus` moves focus to the first tab while activating it if focus is on the last tab', () => {
            const handleChange = spy();
            const handleKeyDown = spy();
            const { getAllByRole } = render(
              <Tabs
                onChange={handleChange}
                onKeyDown={handleKeyDown}
                orientation={orientation}
                selectionFollowsFocus
                value={2}
              >
                <Tab />
                <Tab />
                <Tab />
              </Tabs>,
              { wrapper },
            );
            const [firstTab, , lastTab] = getAllByRole('tab');
            act(() => {
              lastTab.focus();
            });

            fireEvent.keyDown(lastTab, { key: nextItemKey });

            expect(firstTab).toHaveFocus();
            expect(handleChange.callCount).to.equal(1);
            expect(handleChange.firstCall.args[1]).to.equal(0);
            expect(handleKeyDown.callCount).to.equal(1);
            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
          });

          it('moves focus to the next tab without activating it it', () => {
            const hand
...[1002 characters omitted]...
           const handleChange = spy();
            const handleKeyDown = spy();
            const { getAllByRole } = render(
              <Tabs
                onChange={handleChange}
                onKeyDown={handleKeyDown}
                orientation={orientation}
                selectionFollowsFocus
                value={1}
              >
                <Tab />
                <Tab />
                <Tab />
              </Tabs>,
              { wrapper },
            );
            const [, secondTab, lastTab] = getAllByRole('tab');
            act(() => {
              secondTab.focus();
            });

            fireEvent.keyDown(secondTab, { key: nextItemKey });

            expect(lastTab).toHaveFocus();
            expect(handleChange.callCount).to.equal(1);
            expect(handleChange.firstCall.args[1]).to.equal(2);
            expect(handleKeyDown.callCount).to.equal(1);
            expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
          });
        });
      });
    });

    describe('when focus is on a tab regardless of orientation', () => {
      describe('Home', () => {
        it('moves focus to the first tab without activating it', () => {
          const handleChange = spy();
          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
        });
      });

      describe('End', () => {
        it('moves focus to the last tab without activating it', () => {
          const handleChange = spy();
          const handleKeyDown = spy();
          const { getAllByRole } = render(
            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} value={1}>
              <Tab />
              <Tab />
              <Tab />
            </Tabs>,
          );
          const [firstTab, , lastTab] = getAllByRole('tab');
          act(() => {
            firstTab.focus();
          });

          fireEvent.keyDown(firstTab, { key: 'End' });

          expect(lastTab).toHaveFocus();
          expect(handleChange.callCount).to.equal(0);
          expect(handleKeyDown.callCount).to.equal(1);
          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
        });

        it('when `selectionFollowsFocus` moves focus to the last tab without activating it', () => {
          const handleChange = spy();
          const handleKeyDown = spy();
          const { getAllByRole } = render(
            <Tabs onChange={handleChange} onKeyDown={handleKeyDown} selectionFollowsFocus value={0}>
              <Tab />
              <Tab />
              <Tab />
            </Tabs>,
          );
          const [firstTab, , lastTab] = getAllByRole('tab');
          act(() => {
            firstTab.focus();
          });

          fireEvent.keyDown(firstTab, { key: 'End' });

          expect(lastTab).toHaveFocus();
          expect(handleChange.callCount).to.equal(1);
          expect(handleChange.firstCall.args[1]).to.equal(2);
          expect(handleKeyDown.callCount).to.equal(1);
          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);
        });
      });
    });

    it('should allow to focus first tab when there are no active tabs', () => {
      const { getAllByRole } = render(
        <Tabs value={false}>
          <Tab />
import * as React from 'react';
import { isFragment } from 'react-is';
import PropTypes from 'prop-types';
import clsx from 'clsx';
import { refType } from '@material-ui/utils';
import { unstable_composeClasses as composeClasses } from '@material-ui/unstyled';
import experimentalStyled from '../styles/experimentalStyled';
import useThemeProps from '../styles/useThemeProps';
import useTheme from '../styles/useTheme';
import debounce from '../utils/debounce';
import ownerWindow from '../utils/ownerWindow';
import { getNormalizedScrollLeft, detectScrollType } from '../utils/scrollLeft';
import animate from '../internal/animate';
import ScrollbarSize from './ScrollbarSize';
import TabScrollButton from '../TabScrollButton';
import useEventCallback from '../utils/useEventCallback';
import tabsClasses, { getTabsUtilityClass } from './tabsClasses';

const useUtilityClasses = (styleProps) => {
  const {
    vertical,
    fixed,
    hideScrollbar,
    scrollableX,
    scrollableY,
    centered,
    scrollButtonsHideMobile,
    classes,
  } = styleProps;

packages/material-ui/src/Tab/Tab.js:13:  const { classes, textColor, fullWidth, wrapped, icon, label, selected, disabled } = styleProps;
packages/material-ui/src/Tab/Tab.js:23:      disabled && 'disabled',
packages/material-ui/src/Tab/Tab.js:80:    [`&.${tabClasses.disabled}`]: {
packages/material-ui/src/Tab/Tab.js:81:      opacity: theme.palette.action.disabledOpacity,
packages/material-ui/src/Tab/Tab.js:90:    [`&.${tabClasses.disabled}`]: {
packages/material-ui/src/Tab/Tab.js:91:      color: theme.palette.text.disabled,
packages/material-ui/src/Tab/Tab.js:100:    [`&.${tabClasses.disabled}`]: {
packages/material-ui/src/Tab/Tab.js:101:      color: theme.palette.text.disabled,
packages/material-ui/src/Tab/Tab.js:139:    disabled = false,
packages/material-ui/src/Tab/Tab.js:163:    disabled,
packages/material-ui/src/Tab/Tab.js:202:      disabled={disabled}
packages/material-ui/src/Tab/Tab.js:237:   * If `true`, the component is disabled.
packages/material-ui/src/Tab/Tab.js:240:  disabled: PropTypes.bool,
packages/material-ui/src/Tab/Tab.js:242:   * If `true`, the  keyboard focus ripple is disabled.
packages/material-ui/src/Tab/Tab.js:247:   * If `true`, the ripple effect is disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:15:  const { disabled, focusVisible, focusVisibleClassName, classes } = styleProps;
packages/material-ui/src/ButtonBase/ButtonBase.js:18:    root: ['root', disabled && 'disabled', focusVisible && 'focusVisible'],
packages/material-ui/src/ButtonBase/ButtonBase.js:59:  [`&.${buttonBaseClasses.disabled}`]: {
packages/material-ui/src/ButtonBase/ButtonBase.js:81:    disabled = false,
packages/material-ui/src/ButtonBase/ButtonBase.js:118:  if (disabled && focusVisible) {
packages/material-ui/src/ButtonBase/ButtonBase.js:244:      !disabled
packages/material-ui/src/ButtonBase/ButtonBase.js:293:    buttonProps.disabled = disabled;
packages/material-ui/src/ButtonBase/ButtonBase.js:298:    buttonProps['aria-disabled'] = disabled;
packages/material-ui/src/ButtonBase/ButtonBase.js:310:  const enableTouchRipple = mountedState && !disableRipple && !disabled;
packages/material-ui/src/ButtonBase/ButtonBase.js:330:    disabled,
packages/material-ui/src/ButtonBase/ButtonBase.js:359:      tabIndex={disabled ? -1 : tabIndex}
packages/material-ui/src/ButtonBase/ButtonBase.js:407:   * If `true`, the component is disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:410:  disabled: PropTypes.bool,
packages/material-ui/src/ButtonBase/ButtonBase.js:412:   * If `true`, the ripple effect is disabled.
packages/material-ui/src/ButtonBase/ButtonBase.js:420:   * If `true`, the touch ripple effect is disabled.
/usr/bin/grep: test/integration/MenuList.test.js: No such file or directory
packages/material-ui/test/integration/MenuList.test.js:318:  it('should skip divider and disabled menu item', () => {
packages/material-ui/test/integration/MenuList.test.js:324:        <MenuItem disabled>Menu Item 3</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:353:        <MenuItem disabled>Menu Item 1</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:355:        <MenuItem disabled>Menu Item 3</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:356:        <MenuItem disabled>Menu Item 4</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:373:  it('should keep focus on the menu if all items are disabled', () => {
packages/material-ui/test/integration/MenuList.test.js:376:        <MenuItem disabled>Menu Item 1</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:377:        <MenuItem disabled>Menu Item 2</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:378:        <MenuItem disabled>Menu Item 3</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:379:        <MenuItem disabled>Menu Item 4</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:396:  it('should allow focus on disabled items when disabledItemsFocusable=true', () => {
packages/material-ui/test/integration/MenuList.test.js:398:      <MenuList autoFocus disabledItemsFocusable>
packages/material-ui/test/integration/MenuList.test.js:399:        <MenuItem disabled>Menu Item 1</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:400:        <MenuItem disabled>Menu Item 2</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:401:        <MenuItem disabled>Menu Item 3</MenuItem>
packages/material-ui/test/integration/MenuList.test.js:402:        <MenuItem disabled>Menu Item 4</MenuItem>
146:### Keyboard navigation
147-
148:The components implement keyboard navigation using the "manual activation" behavior. If you want to switch to the
149-"selection automatically follows focus" behavior you have pass `selectionFollowsFocus` to the `Tabs` component. The WAI-ARIA authoring practices have a detailed guide on [how to decide when to make selection automatically follow focus](https://www.w3.org/TR/wai-aria-practices/#kbd_selection_follows_focus).
150-
151-#### Demo
152-
153:The following two demos only differ in their keyboard navigation behavior.
154-Focus a tab and navigate with arrow keys to notice the difference, e.g. <kbd class="key">Arrow Left</kbd>.
155-
156-```jsx
157-/* Tabs where selection follows focus */
158-<Tabs selectionFollowsFocus />
159-```
160-
161-{{"demo": "pages/components/tabs/AccessibleTabs1.js", "defaultCodeOpen": false}}
162-
163-```jsx
164-/* Tabs where each tab needs to be selected manually */
165-<Tabs />
166-```
167-
168-{{"demo": "pages/components/tabs/AccessibleTabs2.js", "defaultCodeOpen": false}}

~~~

**Assistant**

~~~
Tests first, covering both arrow keys in every orientation, wrapping past disabled ends, Home/End, `aria-disabled` tabs and the only-enabled-tab case.
~~~

#### 4. edit

~~~
{
 "path": "packages/material-ui/src/Tabs/Tabs.test.js",
 "old": "      });\n    });\n\n    describe('when focus is on a tab regardless of orientation', () => {\n",
 "new": "\n        describe('with disabled tabs', () => {\n          // [description, disabled flags, focused index, key, expected index]\n          [\n            ['skips a disabled tab', [false, true, false], 2, previousItemKey, 0],\n            ['skips a disabled tab', [false, true, false], 0, nextItemKey, 2],\n            ['skips consecutive disabled tabs', [false, true, true, false], 3, previousItemKey, 0],\n            ['skips consecutive disabled tabs', [false, true, true, false], 0, nextItemKey, 3],\n            ['wraps past a disabled last tab', [false, false, true], 0, previousItemKey, 1],\n            ['wraps past a disabled last tab', [false, false, true], 1, nextItemKey, 0],\n            ['wraps past a disabled first tab', [true, false, false], 1, previousItemKey, 2],\n            ['wraps past a disabled first tab', [true, false, false], 2, nextItemKey, 1],\n            ['keeps focus on the only enabled tab', [true, false, true], 1, previousItemKey, 1],\n            ['keeps focus on the only enabled tab', [true, false, true], 1, nextItemKey, 1],\n          ].forEach(([description, disabledTabs, focusedIndex, key, expectedIndex]) => {\n            ['button', 'div'].forEach((component) => {\n              it(`${key} ${description} (${component})`, () => {\n                const handleChange = spy();\n                const handleKeyDown = spy();\n                const { getAllByRole } = render(\n                  <Tabs\n                    onChange={handleChange}\n                    onKeyDown={handleKeyDown}\n                    orientation={orientation}\n                    selectionFollowsFocus\n                    value={focusedIndex}\n                  >\n                    {disabledTabs.map((disabled, index) => (\n                      <Tab key={index} component={component} disabled={disabled} />\n                    ))}\n                  </Tabs>,\n                  { wrapper },\n                );\n                const tabs = getAllByRole('tab');\n                act(() => {\n                  tabs[focusedIndex].focus();\n                });\n\n                fireEvent.keyDown(tabs[focusedIndex], { key });\n\n                expect(tabs[expectedIndex]).toHaveFocus();\n                expect(handleChange.args.map((args) => args[1])).to.deep.equal(\n                  expectedIndex === focusedIndex ? [] : [expectedIndex],\n                );\n                expect(handleKeyDown.callCount).to.equal(1);\n                expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);\n              });\n            });\n          });\n        });\n      });\n    });\n\n    describe('when focus is on a tab regardless of orientation', () => {\n      [\n        ['Home', 'first', 3, 1],\n        ['End', 'last', 0, 2],\n      ].forEach(([key, position, focusedIndex, expectedIndex]) => {\n        it(`${key} moves focus to the ${position} non-disabled tab`, () => {\n          const handleKeyDown = spy();\n          const { getAllByRole } = render(\n            <Tabs onKeyDown={handleKeyDown} value={focusedIndex}>\n              <Tab disabled={key === 'Home'} />\n              <Tab />\n              <Tab />\n              <Tab disabled={key === 'End'} />\n            </Tabs>,\n          );\n          const tabs = getAllByRole('tab');\n          act(() => {\n            tabs[focusedIndex].focus();\n          });\n\n          fireEvent.keyDown(tabs[focusedIndex], { key });\n\n          expect(tabs[expectedIndex]).toHaveFocus();\n          expect(handleKeyDown.callCount).to.equal(1);\n          expect(handleKeyDown.firstCall.args[0]).to.have.property('defaultPrevented', true);\n        });\n      });\n\n"
}
~~~

**Result 4**

~~~
Edited packages/material-ui/src/Tabs/Tabs.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha packages/material-ui/src/Tabs/Tabs.test.js 2>&1 | grep -v \"✓\" | head -90",
 "timeout_s": 300
}
~~~

**Result 5**

~~~
exit code 124 (went idle without ending and was stopped), 85.7s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․,,․․․․․․․․․․,․․․․․․,․․․․․,․․․․․,․,․․․․․․․․․․․․!
  !!!!!!!!!!!!!!!!!!!․․․․․․․․!!!!!!!!!!!!!!!!!!!!․․․․․․․․!
  !!!!!!!!!!!!!!!!!!!!!․․․․

  68 passing (3s)
  7 pending
  62 failing

  1) <Tabs />
       keyboard navigation when focus is on a tab
         when focus is on a tab element in a horizontal ltr tablist
           with disabled tabs
             ArrowLeft skips a disabled tab (button):

      AssertionError: expected element to have focus
      + expected - actual

       <button
         aria-selected="false"
      -  class="MuiButtonBase-root Mui-disabled MuiTab-root MuiTab-textColorPrimary Mui-disabled emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
      -  disabled=""
      +  class="MuiButtonBase-root MuiTab-root MuiTab-textColorPrimary emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
         role="tab"
         tabindex="-1"
         type="button"
       >
         <span … />
      +  <span … />
       </button>

      at Context.<anonymous> (packages/material-ui/src/Tabs/Tabs.test.js:1066:45)
      at processImmediate (node:internal/timers:466:21)

  2) <Tabs />
       keyboard navigation when focus is on a tab
         when focus is on a tab element in a horizontal ltr tablist
           with disabled tabs
             ArrowLeft skips a disabled tab (div):

      AssertionError: expected element to have focus
      + expected - actual

       <div
      -  aria-disabled="true"
      +  aria-disabled="false"
         aria-selected="false"
      -  class="MuiButtonBase-root Mui-disabled MuiTab-root MuiTab-textColorPrimary Mui-disabled emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
      +  class="MuiButtonBase-root MuiTab-root MuiTab-textColorPrimary emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
         role="tab"
         tabindex="-1"
       >
         <span … />
      +  <span … />
       </div>

      at Context.<anonymous> (packages/material-ui/src/Tabs/Tabs.test.js:1066:45)
      at processImmediate (node:internal/timers:466:21)

  3) <Tabs />
       keyboard navigation when focus is on a tab
         when focus is on a tab element in a horizontal ltr tablist
           with disabled tabs
             ArrowRight skips a disabled tab (button):

      AssertionError: expected element to have focus
      + expected - actual

       <button
         aria-selected="false"
      -  class="MuiButtonBase-root Mui-disabled MuiTab-root MuiTab-textColorPrimary Mui-disabled emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
      -  disabled=""
      +  class="MuiButtonBase-root MuiTab-root MuiTab-textColorPrimary emotion-client-render-1f3wfo0-MuiButtonBase-root-MuiTab-root"
         role="tab"
         tabindex="-1"
         type="button"
       >
         <span … />
      +  <span … />
       </button>

      at Context.<anonymous> (packages/material-ui/src/Tabs/Tabs.test.js:1066:45)
      at processImmediate (node:internal/timers:466:21)

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The new cases fail for the issue's reason: focus lands on the disabled tab. Now the fix, using the same traversal as `MenuList`.
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Tabs/Tabs.js",
 "old": "const useUtilityClasses = (styleProps) => {",
 "new": "function nextItem(list, item) {\n  return (item && item.nextElementSibling) || list.firstChild;\n}\n\nfunction previousItem(list, item) {\n  return (item && item.previousElementSibling) || list.lastChild;\n}\n\n/**\n * Focuses the closest focusable tab, starting from (and excluding) `currentFocus`.\n * Without `currentFocus` it starts from the edge of the list.\n */\nfunction moveFocus(list, currentFocus, traversalFunction) {\n  let wrappedOnce = false;\n  let nextFocus = traversalFunction(list, currentFocus);\n\n  while (nextFocus) {\n    // Prevent infinite loop.\n    if (nextFocus === list.firstChild) {\n      if (wrappedOnce) {\n        return;\n      }\n      wrappedOnce = true;\n    }\n\n    // Same logic as MenuList.js\n    const nextFocusDisabled =\n      nextFocus.disabled || nextFocus.getAttribute('aria-disabled') === 'true';\n\n    if (!nextFocus.hasAttribute('tabindex') || nextFocusDisabled) {\n      // Move to the next element.\n      nextFocus = traversalFunction(list, nextFocus);\n    } else {\n      nextFocus.focus();\n      return;\n    }\n  }\n}\n\nconst useUtilityClasses = (styleProps) => {"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Tabs/Tabs.js (1 replacement(s)).
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Tabs/Tabs.js",
 "old": "    let newFocusTarget = null;\n    let previousItemKey",
 "new": "    const list = tabListRef.current;\n    let previousItemKey"
}
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Tabs/Tabs.js (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui/src/Tabs/Tabs.js",
 "old": "        newFocusTarget = target.previousElementSibling || tabListRef.current.lastChild;\n        break;\n      case nextItemKey:\n        newFocusTarget = target.nextElementSibling || tabListRef.current.firstChild;\n        break;\n      case 'Home':\n        newFocusTarget = tabListRef.current.firstChild;\n        break;\n      case 'End':\n        newFocusTarget = tabListRef.current.lastChild;\n        break;\n      default:\n        break;\n    }\n\n    if (newFocusTarget !== null) {\n      newFocusTarget.focus();\n      event.preventDefault();\n    }\n  };",
 "new": "        event.preventDefault();\n        moveFocus(list, target, previousItem);\n        break;\n      case nextItemKey:\n        event.preventDefault();\n        moveFocus(list, target, nextItem);\n        break;\n      case 'Home':\n        event.preventDefault();\n        moveFocus(list, null, nextItem);\n        break;\n      case 'End':\n        event.preventDefault();\n        moveFocus(list, null, previousItem);\n        break;\n      default:\n        break;\n    }\n  };"
}
~~~

**Result 8**

~~~
Edited packages/material-ui/src/Tabs/Tabs.js (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Tabs/Tabs.test.js packages/material-ui/src/Tab/Tab.test.js packages/material-ui-lab/src/TabList/TabList.test.js 2>&1 | tail -40; npx eslint packages/material-ui/src/Tabs; npx prettier --check packages/material-ui/src/Tabs/*.js; git diff --stat",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 13.7s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․,,․․․․․․․․․․,․․․․․․,․․․․․,․․․․․,․,․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,,,․․․․․․․․․․․․․․․

  155 passing (3s)
  10 pending

Checking formatting...
All matched files use Prettier code style!
 package.json                               |     9 +-
 packages/material-ui/src/Tabs/Tabs.js      |    58 +-
 packages/material-ui/src/Tabs/Tabs.test.js |    77 +
 yarn.lock                                  | 31090 ++++++++++++++-------------
 4 files changed, 16480 insertions(+), 14754 deletions(-)

~~~

**Assistant**

~~~
Arrow-key navigation in `Tabs` now skips disabled tabs instead of getting stuck on them. The `Tabs`, `Tab` and lab `TabList` tests pass, and ESLint and Prettier are clean. I didn't run a type check, since no public types or props changed.

**The fix** (`packages/material-ui/src/Tabs/Tabs.js`): the key handler used to focus the next or previous element even if it was disabled. It now keeps moving until it reaches a tab that can take focus, using the same rule as `MenuList`, as the issue suggested:
- **Skipping:** it passes over native `disabled` tabs, `aria-disabled` ones (such as `<Tab component="div" disabled>`) and elements without a `tabindex`, such as dividers.
- **Wrapping:** it still goes from last to first and back, and stops safely if no tab can take focus.
- **Keys covered:** Left/Right (including right-to-left layouts), Up/Down, and Home/End, which now go to the first or last enabled tab.

**Tests** (`Tabs.test.js`): I added cases for single and consecutive disabled tabs, disabled first or last tabs, only one enabled tab, and Home/End. The arrow-key cases run in all three orientation/direction setups with both `button` and `div` tabs. They failed before the fix.

**Not changed:** with `value={false}` (no tab selected), `Tabs` makes only the first tab reachable with the Tab key. If that first tab is disabled, keyboard users can't get into the group at all. It's a separate problem from this issue, but may deserve a follow-up.
~~~

Session completed.
