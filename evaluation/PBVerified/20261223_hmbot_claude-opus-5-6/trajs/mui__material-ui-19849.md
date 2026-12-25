# mui__material-ui-19849

Local evaluation result: resolved.

Submitted patch SHA-256: `6b8c6347d6b03df8f19c79ad209831efc11bab77c0e893c8f0b765fdb4a39e5b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -3; git status --short | head; ls packages/material-ui-lab/src/TreeItem packages/material-ui-lab/src/TreeView; cat packages/material-ui-lab/src/TreeView/TreeView.js packages/material-ui-lab/src/TreeItem/TreeItem.js; grep -n '"test' package.json
~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui-lab/src/TreeView/TreeView.test.js; sed -n 1,140p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; grep -rn "isValidElement" packages/*/src --include=*.js | head -50; grep -rn "React.Children" packages/material-ui-lab/src --include=*.js
~~~

**Result 1**

~~~
exit code 0, 0.9s
436e461df [doc] Add explicit types for slider callbacks (#19867)
49e1adf94 [test] Test against typescript nightlies (#19857)
9532f266c [l10n] Add Hebrew (he-IL) locale (#19850)
 M package.json
 M yarn.lock
?? custom-reporter.js
packages/material-ui-lab/src/TreeItem:
TreeItem.d.ts
TreeItem.js
TreeItem.test.js
index.d.ts
index.js

packages/material-ui-lab/src/TreeView:
TreeView.d.ts
TreeView.js
TreeView.test.js
TreeViewContext.js
index.d.ts
index.js
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import TreeViewContext from './TreeViewContext';
import { withStyles } from '@material-ui/core/styles';
import { useControlled } from '@material-ui/core/utils';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    padding: 0,
    margin: 0,
    listStyle: 'none',
  },
};

function arrayDiff(arr1, arr2) {
  if (arr1.length !== arr2.length) return true;

  for (let i = 0; i < arr1.length; i += 1) {
    if (arr1[i] !== arr2[i]) return true;
  }

  return false;
}

const findNextFirstChar = (firstChars, startIndex, char) => {
  for (let i = startIndex; i < firstChars.length; i += 1) {
    if (char === firstChars[i]) {
      return i;
    }
  }
  return -1;
};

const defaultExpandedDefault = [];
const defaultSelectedDefault = [];

const TreeView = React.forwardRef(function TreeView(props, ref) {
  const {
    children,
    classes,
    className,
    defaultCollapseIcon,
    defaultEndIcon,
    defaultExpanded = defaultExpandedDefault,
    defaultExpandIcon,
    defaultParentIcon,
    defaultSelected = defaultSelectedDefault,
    disableSelection = false,
    multiSelect = false,
    expanded: expandedProp,
    onNodeSelect,
    onNodeToggle,
    selected: selectedProp,
    ...other
  } = props;
  const [tabbable, setTabbable] = React.useState(null);
  const [focused, setFocused] = React.useState(null);

  const nodeMap = React.useRef({});
  const firstCharMap = React.useRef({});
  const visibleNodes = React.useRef([]);

  const [expanded, setExpandedState] = useControlled({
    controlled: expandedProp,
    default: defaultExpanded,
    name: 'TreeView',
  });

  const [selected, setSelectedState] = useControlled({
    controlled: selectedProp,
    default: defaultSelected,
    name: 'TreeView',
  });

  /*
   * Status Helpers
   */
  const isExpanded = React.useCallback(
    id => (Array.isArray(expanded) ? expanded.indexOf(id) !== -1 : false),
    [expanded],
  );

  const isSelected = React.useCallback(
    id => (Array.isArray(selected) ? selected.indexOf(id) !== -1 : selected === id),
    [selected],
  );

  const isTabbable = id => tabbable === id;
  const isFocused = id => focused === id;

  /*
   * Node Helpers
   */

  const getNextNode = id => {
    const nodeIndex = visibleNodes.current.indexOf(id);
    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.current.length) {
      return visibleNodes.current[nodeIndex + 1];
    }
    return null;
  };

  const getPreviousNode = id => {
    const nodeIndex = visibleNodes.current.indexOf(id);
    if (nodeIndex !== -1 && nodeIndex - 1 >= 0) {
      return visibleNodes.current[nodeIndex - 1];
    }
    return null;
  };

  const getLastNode = () => visibleNodes.current[visibleNodes.current.length - 1];
  const getFirstNode = () => visibleNodes.current[0];
  const getParent = id => nodeMap.current[id].parent;

  const getNodesInRange = (a, b) => {
    const aIndex = visibleNodes.current.indexOf(a);
    const bIndex = visibleNodes.current.indexOf(b);
    const start = Math.min(aIndex, bIndex);
    const end = Math.max(aIndex, bIndex);
    return visibleNodes.current.slice(start, end + 1);
  };

  /*
   * Focus Helpers
   */

  const focus = id => {
    if (id) {
      setTabbable(id);
      setFocused(id);
    }
  };

  const focusNextNode = id => focus(getNextNode(id));
  const focusPreviousNode = id => focus(getPreviousNode(id));
  const focusFirstNode = () => focus(getFirstNode());
  const focusLastNode = () => focus(getLastNode());

  const focusByFirstCharacter = (id, char) => {
    let start;
    let index;
    const lowercaseChar = char.toLowerCase();

    const firstCharIds = [];
    const firstChars = [];
    // This really only works since the ids are strings
    Object.keys(firstCharMap.current).forEach(nodeId => {
      const firstChar = firstCharMap.current[nodeId];
      const map = nodeMap.current[nodeId];
      const visible = map.parent ? isExpanded(map.parent) : true;

      if (visible) {
        firstCharIds.push(nodeId);
        firstChars.push(firstChar);
      }
    });

    // Get start index for search based on position of currentItem
    start = firstCharIds.indexOf(id) + 1;
    if (start === nodeMap.current.length) {
      start = 0;
    }

    // Check remaining slots in the menu
    index = findNextFirstChar(firstChars, start, lowercaseChar);

    // If not found in remaining slots, check from beginning
    if (index === -1) {
      index = findNextFirstChar(firstChars, 0, lowercaseChar);
    }

    // If match was found...
    if (index > -1) {
      focus(firstCharIds[index]);
    }
  };

  /*
   * Expansion Helpers
   */

  const toggleExpansion = (event, value = focused) => {
    let newExpanded;
    if (expanded.indexOf(value) !== -1) {
      newExpanded = expanded.filter(id => id !== value);
      setTabbable(oldTabbable => {
        const map = nodeMap.current[oldTabbable];
        if (oldTabbable && (map && map.parent ? map.parent.id : null) === value) {
          return value;
        }
        return oldTabbable;
      });
    } else {
      newExpanded = [value, ...expanded];
    }

    if (onNodeToggle) {
      onNodeToggle(event, newExpanded);
    }

    setExpandedState(newExpanded);
  };

  const expandAllSiblings = (event, id) => {
    const map = nodeMap.current[id];
    const parent = nodeMap.current[map.parent];

    let diff;
    if (parent) {
      diff = parent.children.filter(child => !isExpanded(child));
    } else {

...[12955 characters omitted]...
focusPreviousNode,
    focusByFirstCharacter,
    selectNode,
    selectRange,
    selectNextNode,
    selectPreviousNode,
    rangeSelectToFirst,
    rangeSelectToLast,
    selectAllNodes,
    expandAllSiblings,
    toggleExpansion,
    isExpanded,
    isFocused,
    isSelected,
    isTabbable,
    multiSelect,
    selectionDisabled,
    getParent,
    mapFirstChar,
    addNodeToNodeMap,
    removeNodeFromNodeMap,
  } = React.useContext(TreeViewContext);

  const nodeRef = React.useRef(null);
  const contentRef = React.useRef(null);
  const handleRef = useForkRef(nodeRef, ref);

  let icon = iconProp;

  const expandable = Boolean(Array.isArray(children) ? children.length : children);
  const expanded = isExpanded ? isExpanded(nodeId) : false;
  const focused = isFocused ? isFocused(nodeId) : false;
  const tabbable = isTabbable ? isTabbable(nodeId) : false;
  const selected = isSelected ? isSelected(nodeId) : false;
  const icons = contextIcons || {};
  const theme = useTheme();

  if (!icon) {
    if (expandable) {
      if (!expanded) {
        icon = expandIcon || icons.defaultExpandIcon;
      } else {
        icon = collapseIcon || icons.defaultCollapseIcon;
      }

      if (!icon) {
        icon = icons.defaultParentIcon;
      }
    } else {
      icon = endIcon || icons.defaultEndIcon;
    }
  }

  const handleClick = event => {
    if (!focused) {
      focus(nodeId);
    }

    const multiple = multiSelect && (event.shiftKey || event.ctrlKey || event.metaKey);

    // If already expanded and trying to toggle selection don't close
    if (expandable && !(multiple && isExpanded(nodeId))) {
      toggleExpansion(event, nodeId);
    }

    if (!selectionDisabled) {
      if (multiple) {
        if (event.shiftKey) {
          selectRange(event, { end: nodeId });
        } else {
          selectNode(event, nodeId, true);
        }
      } else {
        selectNode(event, nodeId);
      }
    }

    if (onClick) {
      onClick(event);
    }
  };

  const handleMouseDown = event => {
    if (event.shiftKey || event.ctrlKey || event.metaKey) {
      event.preventDefault();
    }

    if (onMouseDown) {
      onMouseDown(event);
    }
  };

  const printableCharacter = (event, key) => {
    if (isPrintableCharacter(key)) {
      focusByFirstCharacter(nodeId, key);
      return true;
    }
    return false;
  };

  const handleNextArrow = event => {
    if (expandable) {
      if (expanded) {
        focusNextNode(nodeId);
      } else {
        toggleExpansion(event);
      }
    }
    return true;
  };

  const handlePreviousArrow = event => {
    if (expanded) {
      toggleExpansion(event, nodeId);
      return true;
    }

    const parent = getParent(nodeId);
    if (parent) {
      focus(parent);
      return true;
    }
    return false;
  };

  const handleKeyDown = event => {
    let flag = false;
    const key = event.key;

    if (event.altKey || event.currentTarget !== event.target) {
      return;
    }

    const ctrlPressed = event.ctrlKey || event.metaKey;

    switch (key) {
      case ' ':
        if (nodeRef.current === event.currentTarget) {
          if (multiSelect && event.shiftKey) {
            selectRange(event, { end: nodeId });
          } else if (multiSelect) {
            selectNode(event, nodeId, true);
          } else {
            selectNode(event, nodeId);
          }

          flag = true;
        }
        event.stopPropagation();
        break;
      case 'Enter':
        if (nodeRef.current === event.currentTarget && expandable) {
          toggleExpansion(event);
          flag = true;
        }
        event.stopPropagation();
        break;
      case 'ArrowDown':
        if (multiSelect && event.shiftKey) {
          selectNextNode(event, nodeId);
        }
        focusNextNode(nodeId);
        flag = true;
        break;
      case 'ArrowUp':
        if (multiSelect && event.shiftKey) {
          selectPreviousNode(event, nodeId);
        }
        focusPreviousNode(nodeId);
        flag = true;
        break;
      case 'ArrowRight':
        if (theme.direction === 'rtl') {
          flag = handlePreviousArrow(event);
        } else {
          flag = handleNextArrow(event);
        }
        break;
      case 'ArrowLeft':
        if (theme.direction === 'rtl') {
          flag = handleNextArrow(event);
        } else {
          flag = handlePreviousArrow(event);
        }
        break;
      case 'Home':
        if (multiSelect && ctrlPressed && event.shiftKey) {
          rangeSelectToFirst(event, nodeId);
        }
        focusFirstNode();
        flag = true;
        break;
      case 'End':
        if (multiSelect && ctrlPressed && event.shiftKey) {
          rangeSelectToLast(event, nodeId);
        }
        focusLastNode();
        flag = true;
        break;
      default:
        if (key === '*') {
          expandAllSiblings(event, nodeId);
          flag = true;
        } else if (multiSelect && ctrlPressed && key.toLowerCase() === 'a') {
          selectAllNodes(event);
          flag = true;
        } else if (isPrintableCharacter(key)) {
          flag = printableCharacter(event, key);
        }
    }

    if (flag) {
      event.preventDefault();
      event.stopPropagation();
    }

    if (onKeyDown) {
      onKeyDown(event);
    }
  };

  const handleFocus = event => {
    if (!focused && tabbable) {
      focus(nodeId);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  React.useEffect(() => {
    const childIds = React.Children.map(children, child => child.props.nodeId) || [];
    if (addNodeToNodeMap) {
      addNodeToNodeMap(nodeId, childIds);
    }
  }, [children, nodeId, addNodeToNodeMap]);

  React.useEffect(() => {
    if (removeNodeFromNodeMap) {
      return () => {
        removeNodeFromNodeMap(nodeId);
      };
    }
    return undefined;
  }, [nodeId, removeNodeFromNodeMap]);

  React.useEffect(() => {
    if (mapFirstChar && label) {
      mapFirstChar(nodeId, contentRef.current.textContent.substring(0, 1).toLowerCase());
    }
  }, [mapFirstChar, nodeId, label]);

  React.useEffect(() => {
    if (focused) {
      nodeRef.current.focus();
    }
  }, [focused]);

  return (
    <li
      className={clsx(classes.root, className, {
        [classes.expanded]: expanded,
        [classes.selected]: selected,
      })}
      role="treeitem"
      onKeyDown={handleKeyDown}
      onFocus={handleFocus}
      aria-expanded={expandable ? expanded : null}
      aria-selected={!selectionDisabled && isSelected ? isSelected(nodeId) : undefined}
      ref={handleRef}
      tabIndex={tabbable ? 0 : -1}
      {...other}
    >
      <div
        className={classes.content}
        onClick={handleClick}
        onMouseDown={handleMouseDown}
        ref={contentRef}
      >
        <div className={classes.iconContainer}>{icon}</div>
        <Typography component="div" className={classes.label}>
          {label}
        </Typography>
      </div>
      {children && (
        <TransitionComponent
          unmountOnExit
          className={classes.group}
          in={expanded}
          component="ul"
          role="group"
          {...TransitionProps}
        >
          {children}
        </TransitionComponent>
      )}
    </li>
  );
});

TreeItem.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * The content of the component.
   */
  children: PropTypes.node,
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
   * The icon used to collapse the node.
   */
  collapseIcon: PropTypes.node,
  /**
   * The icon displayed next to a end node.
   */
  endIcon: PropTypes.node,
  /**
   * The icon used to expand the node.
   */
  expandIcon: PropTypes.node,
  /**
   * The icon to display next to the tree node's label.
   */
  icon: PropTypes.node,
  /**
   * The tree node label.
   */
  label: PropTypes.node,
  /**
   * The id of the node.
   */
  nodeId: PropTypes.string.isRequired,
  /**
   * @ignore
   */
  onClick: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * @ignore
   */
  onMouseDown: PropTypes.func,
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Props applied to the [`Transition`](http://reactcommunity.org/react-transition-group/transition#Transition-props) element.
   */
  TransitionProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiTreeItem' })(TreeItem);
33:    "test": "yarn lint && yarn typescript && yarn test:coverage",
34:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
35:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
36:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
37:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
38:    "test:umd": "node packages/material-ui/test/umd/run.js",
39:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
40:    "test:watch": "yarn test:unit --watch",

~~~

**Result 2**

~~~
exit code 0, 0.4s
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createClientRender, fireEvent } from 'test/utils/createClientRender';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import TreeView from './TreeView';
import TreeItem from '../TreeItem';

describe('<TreeView />', () => {
  let classes;
  let mount;
  // StrictModeViolation: test uses TreeItem
  const render = createClientRender({ strict: false });

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses(<TreeView />);
  });

  describeConformance(<TreeView />, () => ({
    classes,
    inheritComponent: 'ul',
    mount,
    refInstanceof: window.HTMLUListElement,
    skip: ['componentProp'],
    after: () => mount.cleanUp(),
  }));

  describe('warnings', () => {
    beforeEach(() => {
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
    });

    it('should warn when switching from controlled to uncontrolled of the expanded prop', () => {
      const { setProps } = render(
        <TreeView expanded={[]}>
          <TreeItem nodeId="1" label="one" />
        </TreeView>,
      );

      setProps({ expanded: undefined });
      expect(consoleErrorMock.args()[0][0]).to.include(
        'A component is changing a controlled TreeView to be uncontrolled',
      );
    });

    it('should warn when switching from controlled to uncontrolled of the selected prop', () => {
      const { setProps } = render(
        <TreeView selected={[]}>
          <TreeItem nodeId="1" label="one" />
        </TreeView>,
      );

      setProps({ selected: undefined });
      expect(consoleErrorMock.args()[0][0]).to.include(
        'A component is changing a controlled TreeView to be uncontrolled',
      );
    });
  });

  it('should be able to be controlled with the expanded prop', () => {
    function MyComponent() {
      const [expandedState, setExpandedState] = React.useState([]);
      const handleNodeToggle = (event, nodes) => {
        setExpandedState(nodes);
      };
      return (
        <TreeView expanded={expandedState} onNodeToggle={handleNodeToggle}>
          <TreeItem nodeId="1" label="one" data-testid="one">
            <TreeItem nodeId="2" label="two" />
          </TreeItem>
        </TreeView>
      );
    }

    const { getByTestId, getByText } = render(<MyComponent />);

    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'false');
    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'false');
    fireEvent.keyDown(document.activeElement, { key: '*' });
    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
  });

  it('should be able to be controlled with the selected prop and singleSelect', () => {
    function MyComponent() {
      const [selectedState, setSelectedState] = React.useState(null);
      const handleNodeSelect = (event, nodes) => {
        setSelectedState(nodes);
      };
      return (
        <TreeView selected={selectedState} onNodeSelect={handleNodeSelect}>
          <TreeItem nodeId="1" label="one" data-testid="one" />
          <TreeItem nodeId="2" label="two" data-testid="two" />
        </TreeView>
      );
    }

    const { getByTestId, getByText } = render(<MyComponent />);

    expect(getByTestId('one')).to.have.attribute('aria-selected', 'false');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
    fireEvent.click(getByText('two'));
    expect(getByTestId('one')).to.have.attribute('aria-selected', 'false');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'true');
  });

  it('should be able to be controlled with the selected prop and multiSelect', () => {
    function MyComponent() {
      const [selectedState, setSelectedState] = React.useState([]);
      const handleNodeSelect = (event, nodes) => {
        setSelectedState(nodes);
      };
      return (
        <TreeView selected={selectedState} onNodeSelect={handleNodeSelect} multiSelect>
          <TreeItem nodeId="1" label="one" data-testid="one" />
          <TreeItem nodeId="2" label="two" data-testid="two" />
        </TreeView>
      );
    }

    const { getByTestId, getByText } = render(<MyComponent />);

    expect(getByTestId('one')).to.have.attribute('aria-selected', 'false');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
    fireEvent.click(getByText('two'), { ctrlKey: true });
    expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
    expect(getByTestId('two')).to.have.attribute('aria-selected', 'true');
  });

  it('should not error when component state changes', () => {
    function MyComponent() {
      const [, setState] = React.useState(1);

      return (
        <TreeView>
          <TreeItem
            nodeId="one"
            label="one"
            data-testid="one"
            onFocus={() => {
              setState(Math.random);
            }}
          >
            <TreeItem nodeId="two" label="two" data-testid="two" />
          </TreeItem>
        </TreeView>
      );
    }

    const { getByText, getByTestId } = render(<MyComponent />);

    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.focus;
    fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
    expect(getByTestId('two')).to.have.focus;
    fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });
    expect(getByTestId('one')).to.have.focus;
    fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });
    expect(getByTestId('two')).to.have.focus;
  });

  describe('onNodeToggle', () => {
    it('should be called when a parent node is clicked', () => {
      const handleNodeToggle = spy();

      const { getByText } = render(
        <TreeView onNodeToggle={handleNodeToggle}>
          <TreeItem nodeId="1" label="outer">
            <TreeItem nodeId="2" label="inner" />
          </TreeItem>
        </TreeView>,
      );

      fireEvent.click(getByText('outer'));

      expect(handleNodeToggle.callCount).to.equal(1);
      expect(handleNodeToggle.args[0][1]).to.deep.equal(['1']);
    });
  });

  describe('Accessibility', () => {
    it('(TreeView) should have the role `tree`', () => {
      const { getByRole } = render(<TreeView />);

      expect(getByRole('tree')).to.be.ok;
    });

    it('(TreeView) should have the attribute `aria-multiselectable=false if using single select`', () => {
      const { getByRole } = render(<TreeView />);

      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'false');
    });

    it('(TreeView) should have the attribute `aria-multiselectable=true if using multi select`', () => {
      const { getByRole } = render(<TreeView multiSelect />);

      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'true');
    });
  });
});
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { createEvent, createClientRender, fireEvent } from 'test/utils/createClientRender';
import TreeItem from './TreeItem';
import TreeView from '../TreeView';

describe('<TreeItem />', () => {
  let classes;
  let mount;
  const render = createClientRender({ strict: false });

  before(() => {
    // StrictModeViolation: uses Collapse
    mount = createMount({ strict: false });
    classes = getClasses(<TreeItem nodeId="one" label="one" />);
  });

  describeConformance(<TreeItem nodeId="one" label="one" />, () => ({
    classes,
    inheritComponent: 'li',
    mount,
    refInstanceof: window.HTMLLIElement,
    skip: ['componentProp'],
    after: () => mount.cleanUp(),
  }));

  it('should call onClick when clicked', () => {
    const handleClick = spy();

    const { getByText } = render(
      <TreeView>
        <TreeItem nodeId="test" label="test" onClick={handleClick} />
      </TreeView>,
    );

    fireEvent.click(getByText('test'));

    expect(handleClick.callCount).to.equal(1);
  });

  it('should display the right icons', () => {
    const defaultEndIcon = <div data-test="defaultEndIcon" />;
    const defaultExpandIcon = <div data-test="defaultExpandIcon" />;
    const defaultCollapseIcon = <div data-test="defaultCollapseIcon" />;
    const defaultParentIcon = <div data-test="defaultParentIcon" />;
    const icon = <div data-test="icon" />;
    const endIcon = <div data-test="endIcon" />;

    const { getByTestId } = render(
      <TreeView
        defaultEndIcon={defaultEndIcon}
        defaultExpandIcon={defaultExpandIcon}
        defaultCollapseIcon={defaultCollapseIcon}
        defaultParentIcon={defaultParentIcon}
        defaultExpanded={['1']}
      >
        <TreeItem nodeId="1" label="1" data-testid="1">
          <TreeItem nodeId="2" label="2" data-testid="2" />
          <TreeItem nodeId="5" label="5" data-testid="5" icon={icon} />
          <TreeItem nodeId="6" label="6" data-testid="6" endIcon={endIcon} />
        </TreeItem>
        <TreeItem nodeId="3" label="3" data-testid="3">
          <TreeItem nodeId="4" label="4" data-testid="4" />
        </TreeItem>
      </TreeView>,
    );

    const getIcon = testId => getByTestId(testId).querySelector(`.${classes.iconContainer} div`);

    expect(getIcon('1'))
      .attribute('data-test')
      .to.equal('defaultCollapseIcon');
    expect(getIcon('2'))
      .attribute('data-test')
      .to.equal('defaultEndIcon');
    expect(getIcon('3'))
      .attribute('data-test')
      .to.equal('defaultExpandIcon');
    expect(getIcon('5'))
      .attribute('data-test')
      .to.equal('icon');
    expect(getIcon('6'))
      .attribute('data-test')
      .to.equal('endIcon');
  });

  it('should treat an empty array equally to no children', () => {
    const { getByTestId } = render(
      <TreeView defaultExpanded={['1']}>
        <TreeItem nodeId="1" label="1" data-testid="1">
          <TreeItem nodeId="2" label="2" data-testid="2">
            {[]}
          </TreeItem>
        </TreeItem>
      </TreeView>,
    );

    expect(getByTestId('2')).to.not.have.attribute('aria-expanded');
  });

  it('should not call onClick when children are clicked', () => {
    const handleClick = spy();

    const { getByText } = render(
      <TreeView defaultExpanded={['one']}>
        <TreeItem nodeId="one" label="one" onClick={handleClick}>
          <TreeItem nodeId="two" label="two" />
        </TreeItem>
      </TreeView>,
    );

    fireEvent.click(getByText('two'));

    expect(handleClick.callCount).to.equal(0);
  });

  it('should call onFocus when focused', () => {
    const handleFocus = spy();

    const { getByTestId } = render(
      <TreeView>
        <TreeItem nodeId="test" label="test" data-testid="test" onFocus={handleFocus} />
      </TreeView>,
    );

    getByTestId('test').focus();

    expect(handleFocus.callCount).to.equal(1);
  });

  it('should call onKeyDown when a key is pressed', () => {
    const handleKeyDown = spy();

    const { getByTestId } = render(
      <TreeView>
        <TreeItem nodeId="test" label="test" data-testid="test" onKeyDown={handleKeyDown} />
      </TreeView>,
packages/material-ui-lab/src/SpeedDialIcon/SpeedDialIcon.js:53:    if (React.isValidElement(icon)) {
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:294:    return React.isValidElement(child);
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:340:          {React.isValidElement(icon) && isMuiElement(icon, ['SpeedDialIcon'])
packages/material-ui-lab/src/AvatarGroup/AvatarGroup.js:39:    return React.isValidElement(child);
packages/material-ui-lab/src/ToggleButtonGroup/ToggleButtonGroup.js:81:        if (!React.isValidElement(child)) {
packages/material-ui/src/utils/isMuiElement.js:4:  return React.isValidElement(element) && muiNames.indexOf(element.type.muiName) !== -1;
packages/material-ui/src/Step/Step.js:69:        if (!React.isValidElement(child)) {
packages/material-ui/src/GridList/GridList.js:40:        if (!React.isValidElement(child)) {
packages/material-ui/src/GridListTile/GridListTile.js:104:          if (!React.isValidElement(child)) {
packages/material-ui/src/Portal/Portal.js:23:  const handleRef = useForkRef(React.isValidElement(children) ? children.ref : null, ref);
packages/material-ui/src/Portal/Portal.js:49:    if (React.isValidElement(children)) {
packages/material-ui/src/Chip/Chip.js:332:      deleteIconProp && React.isValidElement(deleteIconProp) ? (
packages/material-ui/src/Chip/Chip.js:346:  if (avatarProp && React.isValidElement(avatarProp)) {
packages/material-ui/src/Chip/Chip.js:356:  if (iconProp && React.isValidElement(iconProp)) {
packages/material-ui/src/ButtonGroup/ButtonGroup.js:203:        if (!React.isValidElement(child)) {
packages/material-ui/src/BottomNavigation/BottomNavigation.js:32:        if (!React.isValidElement(child)) {
packages/material-ui/src/Stepper/Stepper.js:44:  const connector = React.isValidElement(connectorProp)
packages/material-ui/src/Menu/Menu.js:94:    if (!React.isValidElement(child)) {
packages/material-ui/src/IconButton/IconButton.js:138:      child => React.isValidElement(child) && child.props.onClick,
packages/material-ui/src/Breadcrumbs/Breadcrumbs.js:104:      return React.isValidElement(child);
packages/material-ui/src/Select/Select.test.js:228:      expect(React.isValidElement(selected)).to.equal(true);
packages/material-ui/src/Select/SelectInput.js:200:    if (!React.isValidElement(child)) {
packages/material-ui/src/MenuList/MenuList.js:205:    if (!React.isValidElement(child)) {
packages/material-ui/src/ExpansionPanel/ExpansionPanel.js:162:    if (!React.isValidElement(summary)) {
packages/material-ui/src/Tabs/Tabs.js:382:    if (!React.isValidElement(child)) {
packages/material-ui-lab/src/SpeedDial/SpeedDial.js:282:  const allItems = React.Children.toArray(childrenProp).filter(child => {
packages/material-ui-lab/src/AvatarGroup/AvatarGroup.js:27:  const children = React.Children.toArray(childrenProp).filter(child => {
packages/material-ui-lab/src/TreeView/TreeView.js:420:    const childIds = React.Children.map(children, child => child.props.nodeId) || [];
packages/material-ui-lab/src/ToggleButtonGroup/ToggleButtonGroup.js:80:      {React.Children.map(children, child => {
packages/material-ui-lab/src/TreeItem/TreeItem.js:341:    const childIds = React.Children.map(children, child => child.props.nodeId) || [];

~~~

#### 3. view

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.js",
 "start": 175,
 "end": 520
}
~~~

**Result 3**

~~~
/testbed/packages/material-ui-lab/src/TreeView/TreeView.js, lines 175-520 of 578
175	    if (index > -1) {
176	      focus(firstCharIds[index]);
177	    }
178	  };
179
180	  /*
181	   * Expansion Helpers
182	   */
183
184	  const toggleExpansion = (event, value = focused) => {
185	    let newExpanded;
186	    if (expanded.indexOf(value) !== -1) {
187	      newExpanded = expanded.filter(id => id !== value);
188	      setTabbable(oldTabbable => {
189	        const map = nodeMap.current[oldTabbable];
190	        if (oldTabbable && (map && map.parent ? map.parent.id : null) === value) {
191	          return value;
192	        }
193	        return oldTabbable;
194	      });
195	    } else {
196	      newExpanded = [value, ...expanded];
197	    }
198
199	    if (onNodeToggle) {
200	      onNodeToggle(event, newExpanded);
201	    }
202
203	    setExpandedState(newExpanded);
204	  };
205
206	  const expandAllSiblings = (event, id) => {
207	    const map = nodeMap.current[id];
208	    const parent = nodeMap.current[map.parent];
209
210	    let diff;
211	    if (parent) {
212	      diff = parent.children.filter(child => !isExpanded(child));
213	    } else {
214	      const topLevelNodes = nodeMap.current[-1].children;
215	      diff = topLevelNodes.filter(node => !isExpanded(node));
216	    }
217	    const newExpanded = [...expanded, ...diff];
218
219	    setExpandedState(newExpanded);
220
221	    if (onNodeToggle) {
222	      onNodeToggle(event, newExpanded);
223	    }
224	  };
225
226	  /*
227	   * Selection Helpers
228	   */
229
230	  const lastSelectedNode = React.useRef(null);
231	  const lastSelectionWasRange = React.useRef(false);
232	  const currentRangeSelection = React.useRef([]);
233
234	  const handleRangeArrowSelect = (event, nodes) => {
235	    let base = selected;
236	    const { start, next, current } = nodes;
237
238	    if (!next || !current) {
239	      return;
240	    }
241
242	    if (currentRangeSelection.current.indexOf(current) === -1) {
243	      currentRangeSelection.current = [];
244	    }
245
246	    if (lastSelectionWasRange.current) {
247	      if (currentRangeSelection.current.indexOf(next) !== -1) {
248	        base = base.filter(id => id === start || id !== current);
249	        currentRangeSelection.current = currentRangeSelection.current.filter(
250	          id => id === start || id !== current,
251	        );
252	      } else {
253	        base.push(next);
254	        currentRangeSelection.current.push(next);
255	      }
256	    } else {
257	      base.push(next);
258	      currentRangeSelection.current.push(current, next);
259	    }
260
261	    if (onNodeSelect) {
262	      onNodeSelect(event, base);
263	    }
264
265	    setSelectedState(base);
266	  };
267
268	  const handleRangeSelect = (event, nodes) => {
269	    let base = selected;
270	    const { start, end } = nodes;
271	    // If last selection was a range selection ignore nodes that were selected.
272	    if (lastSelectionWasRange.current) {
273	      base = selected.filter(id => currentRangeSelection.current.indexOf(id) === -1);
274	    }
275
276	    const range = getNodesInRange(start, end);
277	    currentRangeSelection.current = range;
278	    let newSelected = base.concat(range);
279	    newSelected = newSelected.filter((id, i) => newSelected.indexOf(id) === i);
280
281	    if (onNodeSelect) {
282	      onNodeSelect(event, newSelected);
283	    }
284
285	    setSelectedState(newSelected);
286	  };
287
288	  const handleMultipleSelect = (event, value) => {
289	    let newSelected = [];
290	    if (selected.indexOf(value) !== -1) {
291	      newSelected = selected.filter(id => id !== value);
292	    } else {
293	      newSelected = [value, ...selected];
294	    }
295
296	    if (onNodeSelect) {
297	      onNodeSelect(event, newSelected);
298	    }
299
300	    setSelectedState(newSelected);
301	  };
302
303	  const handleSingleSelect = (event, value) => {
304	    const newSelected = multiSelect ? [value] : value;
305
306	    if (onNodeSelect) {
307	      onNodeSelect(event, newSelected);
308	    }
309
310	    setSelectedState(newSelected);
311	  };
312
313	  const selectNode = (event, id, multiple = false) => {
314	    if (id) {
315	      if (multiple) {
316	        handleMultipleSelect(event, id);
317	      } else {
318	        handleSingleSelect(event, id);
319	      }
320	      lastSelectedNode.current = id;
321	      lastSelectionWasRange.current = false;
322	      currentRangeSelection.current = [];
323	    }
324	  };
325
326	  const selectRange = (event, nodes, stacked = false) => {
327	    const { start = lastSelectedNode.current, end, current } = nodes;
328	    if (stacked) {
329	      handleRangeArrowSelect(event, { start, next: end, current });
330	    } else {
331	      handleRangeSelect(event, { start, end });
332	    }
333	    lastSelectionWasRange.current = true;
334	  };
335
336	  const rangeSelectToFirst = (event, id) => {
337	    if (!lastSelectedNode.current) {
338	      lastSelectedNode.current = id;
339	    }
340
341	    const start = lastSelectionWasRange.current ? lastSelectedNode.current : id;
342
343	    selectRange(event, {
344	      start,
345	      end: getFirstNode(),
346	    });
347	  };
348
349	  const rangeSelectToLast = (event, id) => {
350	    if (!lastSelectedNode.current) {
351	      lastSelectedNode.current = id;
352	    }
353
354	    const start = lastSelectionWasRange.current ? lastSelectedNode.current : id;
355
356	    selectRange(event, {
357	      start,
358	      end: getLastNode(),
359	    });
360	  };
361
362	  const selectNextNode = (event, id) =>
363	    selectRange(
364	      event,
365	      {
366	        end: getNextNode(id),
367	        current: id,
368	      },
369	      true,
370	    );
371
372	  const selectPreviousNode = (event, id) =>
373	    selectRange(
374	      event,
375	      {
376	        end: getPreviousNode(id),
377	        current: id,
378	      },
379	      true,
380	    );
381
382	  const selectAllNodes = event => selectRange(event, { start: getFirstNode(), end: getLastNode() });
383
384	  /*
385	   * Mapping Helpers
386	   */
387
388	  const addNodeToNodeMap = (id, childrenIds) => {
389	    const currentMap = nodeMap.current[id];
390	    nodeMap.current[id] = { ...currentMap, children: childrenIds, id };
391
392	    childrenIds.forEach(childId => {
393	      const currentChildMap = nodeMap.current[childId];
394	      nodeMap.current[childId] = { ...currentChildMap, parent: id, id: childId };
395	    });
396	  };
397
398	  const removeNodeFromNodeMap = id => {
399	    const map = nodeMap.current[id];
400	    if (map) {
401	      if (map.parent) {
402	        const parentMap = nodeMap.current[map.parent];
403	        if (parentMap && parentMap.children) {
404	          const parentChildren = parentMap.children.filter(c => c !== id);
405	          nodeMap.current[map.parent] = { ...parentMap, children: parentChildren };
406	        }
407	      }
408
409	      delete nodeMap.current[id];
410	    }
411	  };
412
413	  const mapFirstChar = (id, firstChar) => {
414	    firstCharMap.current[id] = firstChar;
415	  };
416
417	  const prevChildIds = React.useRef([]);
418	  const [childrenCalculated, setChildrenCalculated] = React.useState(false);
419	  React.useEffect(() => {
420	    const childIds = React.Children.map(children, child => child.props.nodeId) || [];
421	    if (arrayDiff(prevChildIds.current, childIds)) {
422	      nodeMap.current[-1] = { parent: null, children: childIds };
423
424	      childIds.forEach((id, index) => {
425	        if (index === 0) {
426	          setTabbable(id);
427	        }
428	        nodeMap.current[id] = { parent: null };
429	      });
430	      visibleNodes.current = nodeMap.current[-1].children;
431	      prevChildIds.current = childIds;
432	      setChildrenCalculated(true);
433	    }
434	  }, [children]);
435
436	  React.useEffect(() => {
437	    const buildVisible = nodes => {
438	      let list = [];
439	      for (let i = 0; i < nodes.length; i += 1) {
440	        const item = nodes[i];
441	        list.push(item);
442	        const childs = nodeMap.current[item].children;
443	        if (isExpanded(item) && childs) {
444	          list = list.concat(buildVisible(childs));
445	        }
446	      }
447	      return list;
448	    };
449
450	    if (childrenCalculated) {
451	      visibleNodes.current = buildVisible(nodeMap.current[-1].children);
452	    }
453	  }, [expanded, childrenCalculated, isExpanded]);
454
455	  return (
456	    <TreeViewContext.Provider
457	      value={{
458	        icons: { defaultCollapseIcon, defaultExpandIcon, defaultParentIcon, defaultEndIcon },
459	        focus,
460	        focusFirstNode,
461	        focusLastNode,
462	        focusNextNode,
463	        focusPreviousNode,
464	        focusByFirstCharacter,
465	        expandAllSiblings,
466	        toggleExpansion,
467	        isExpanded,
468	        isFocused,
469	        isSelected,
470	        selectNode,
471	        selectRange,
472	        selectNextNode,
473	        selectPreviousNode,
474	        rangeSelectToFirst,
475	        rangeSelectToLast,
476	        selectAllNodes,
477	        isTabbable,
478	        multiSelect,
479	        selectionDisabled: disableSelection,
480	        getParent,
481	        mapFirstChar,
482	        addNodeToNodeMap,
483	        removeNodeFromNodeMap,
484	      }}
485	    >
486	      <ul
487	        role="tree"
488	        aria-multiselectable={multiSelect}
489	        className={clsx(classes.root, className)}
490	        ref={ref}
491	        {...other}
492	      >
493	        {children}
494	      </ul>
495	    </TreeViewContext.Provider>
496	  );
497	});
498
499	TreeView.propTypes = {
500	  // ----------------------------- Warning --------------------------------
501	  // | These PropTypes are generated from the TypeScript type definitions |
502	  // |     To update them edit the d.ts file and run "yarn proptypes"     |
503	  // ----------------------------------------------------------------------
504	  /**
505	   * The content of the component.
506	   */
507	  children: PropTypes.node,
508	  /**
509	   * Override or extend the styles applied to the component.
510	   * See [CSS API](#css) below for more details.
511	   */
512	  classes: PropTypes.object,
513	  /**
514	   * @ignore
515	   */
516	  className: PropTypes.string,
517	  /**
518	   * The default icon used to collapse the node.
519	   */
520	  defaultCollapseIcon: PropTypes.node,
~~~

#### 4. bash

~~~
cd /testbed && sed -n 1,75p packages/material-ui-lab/src/TreeItem/TreeItem.js; grep -n "  it(\|describe(" packages/material-ui-lab/src/TreeItem/TreeItem.test.js; cat packages/material-ui-lab/src/TreeItem/TreeItem.d.ts | head -30; git log --oneline -8 -- packages/material-ui-lab/src/TreeView; sed -n 25,60p packages/material-ui-lab/src/AvatarGroup/AvatarGroup.js; cat .mocharc.js; tail -30 packages/material-ui-lab/src/TreeItem/TreeItem.test.js; sed -n 275,300p packages/material-ui-lab/src/SpeedDial/SpeedDial.js; cat test/utils/consoleErrorMock.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
/* eslint-disable jsx-a11y/click-events-have-key-events, jsx-a11y/no-static-element-interactions  */
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import Typography from '@material-ui/core/Typography';
import Collapse from '@material-ui/core/Collapse';
import { fade, withStyles, useTheme } from '@material-ui/core/styles';
import { useForkRef } from '@material-ui/core/utils';
import TreeViewContext from '../TreeView/TreeViewContext';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    listStyle: 'none',
    margin: 0,
    padding: 0,
    outline: 0,
    WebkitTapHighlightColor: 'transparent',
    '&:focus > $content $label': {
      backgroundColor: theme.palette.action.hover,
    },
    '&$selected > $content $label': {
      backgroundColor: fade(theme.palette.primary.main, theme.palette.action.selectedOpacity),
    },
    '&$selected > $content $label:hover, &$selected:focus > $content $label': {
      backgroundColor: fade(
        theme.palette.primary.main,
        theme.palette.action.selectedOpacity + theme.palette.action.hoverOpacity,
      ),
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
  },
  /* Pseudo-class applied to the root element when expanded. */
  expanded: {},
  /* Pseudo-class applied to the root element when selected. */
  selected: {},
  /* Styles applied to the `role="group"` element. */
  group: {
    margin: 0,
    padding: 0,
    marginLeft: 17,
  },
  /* Styles applied to the tree node content. */
  content: {
    width: '100%',
    display: 'flex',
    alignItems: 'center',
    cursor: 'pointer',
  },
  /* Styles applied to the tree node icon and collapse/expand icon. */
  iconContainer: {
    marginRight: 4,
    width: 15,
    display: 'flex',
    flexShrink: 0,
    justifyContent: 'center',
    '& svg': {
      fontSize: 18,
    },
  },
  /* Styles applied to the label element. */
  label: {
    width: '100%',
    paddingLeft: 4,
    position: 'relative',
    '&:hover': {
      backgroundColor: theme.palette.action.hover,
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
10:describe('<TreeItem />', () => {
30:  it('should call onClick when clicked', () => {
44:  it('should display the right icons', () => {
90:  it('should treat an empty array equally to no children', () => {
104:  it('should not call onClick when children are clicked', () => {
120:  it('should call onFocus when focused', () => {
134:  it('should call onKeyDown when a key is pressed', () => {
152:  describe('Accessibility', () => {
153:    it('should have the role `treeitem`', () => {
163:    it('should add the role `group` to a component containing children', () => {
175:    describe('aria-expanded', () => {
176:      it('should have the attribute `aria-expanded=false` if collapsed', () => {
188:      it('should have the attribute `aria-expanded=true` if expanded', () => {
200:      it('should not have the attribute `aria-expanded` if no children are present', () => {
211:    describe('aria-selected', () => {
212:      it('should have the attribute `aria-selected=false` if not selected', () => {
222:      it('should have the attribute `aria-selected=true` if selected', () => {
232:      it('should not have the attribute `aria-selected` if disableSelection is true', () => {
243:    describe('when a tree receives focus', () => {
244:      it('should focus the first node if none of the nodes are selected before the tree receives focus', () => {
266:      it('should focus the selected node if a node is selected before the tree receives focus', () => {
292:    describe('Navigation', () => {
293:      describe('right arrow interaction', () => {
294:        it('should open the node and not move the focus if focus is on a closed node', () => {
310:        it('should move focus to the first child if focus is on an open node', () => {
325:        it('should do nothing if focus is on an end node', () => {
341:      describe('left arrow interaction', () => {
342:        it('should close the node if focus is on an open node', () => {
359:        it("should move focus to the node's parent node if focus is on a child node that is an end node", () => {
375:        it("should move focus to the node's parent node if focus is on a child node that is closed", () => {
397:        it('should do nothing if focus is on a root node that is closed', () => {
412:        it('should do nothing if focus is on a root node that is an end node', () => {
425:      describe('down arrow interaction', () => {
426:        it('moves focus to a sibling node', () => {
439:        it('moves focus to a child node', () => {
454:        it("moves focus to a parent's sibling", () => {
472:      describe('up arrow interaction', () => {
473:        it('moves focus to a sibling node', () => {
487:        it('moves focus to a parent', () => {
503:        it("moves focus to a sibling's child", () => {
521:      describe('home key interaction', () => {
522:        it('moves focus to the first node in the tree', () => {
539:      describe('end key interaction', () => {
540:        it('moves focus to the last node in the tree without expanded items', () => {
556:        it('moves focus to the last node in the tree with expanded items', () => {
577:      describe('type-ahead functionality', () => {
578:        it('moves focus to the next node with a name that starts with the typed character', () => {
600:        it('moves focus to the next node with the same starting character', () => {
623:      describe('asterisk key interaction', () => {
624:        it('expands all siblings that are at the same level as the current node', () => {
654:    describe('Expansion', () => {
655:      describe('enter key interaction', () => {
656:        it('expands a node with children', () => {
671:        it('collapses a node with children', () => {
688:    describe('Single Selection', () => {
689:      describe('keyboard', () => {
690:        it('selects a node', () => {
704:      describe('mouse', () => {
705:        it('selects a node', () => {
719:    describe('Multi Selection', () => {
720:      describe('range selection', () => {
895:      describe('multi selection', () => {
971:  it('should be able to type in an child input', () => {
import * as React from 'react';
import { StandardProps } from '@material-ui/core';
import { TransitionProps } from '@material-ui/core/transitions';

export interface TreeItemProps
  extends StandardProps<React.HTMLAttributes<HTMLLIElement>, TreeItemClassKey> {
  /**
   * The icon used to collapse the node.
   */
  collapseIcon?: React.ReactNode;
  /**
   * The icon displayed next to a end node.
   */
  endIcon?: React.ReactNode;
  /**
   * The icon used to expand the node.
   */
  expandIcon?: React.ReactNode;
  /**
   * The icon to display next to the tree node's label.
   */
  icon?: React.ReactNode;
  /**
   * The tree node label.
   */
  label?: React.ReactNode;
  /**
   * The id of the node.
   */
  nodeId: string;
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
92c66df05 [Treeview] Add node selection support (#18357)
2a872f81d [Autocomplete] Improve typings (#18854)
5757d97b4 [core] Warn when defaultValue changes (#19070)
04ca9bbc0 [core] Batch small changes (#19097)
58f0d04c1 [core] Add displayName to contexts (#18468)
9eb38da92 [TreeView] Fix control state error (#18341)
575776f30 [Autocomplete] Add controllable input value API (#18285)
  const { children: childrenProp, classes, className, spacing = 'medium', ...other } = props;

  const children = React.Children.toArray(childrenProp).filter(child => {
    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: the AvatarGroup component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    return React.isValidElement(child);
  });

  return (
    <div className={clsx(classes.root, className)} ref={ref} {...other}>
      {children.map((child, index) => {
        return React.cloneElement(child, {
          className: clsx(child.props.className, classes.avatar),
          style: {
            zIndex: children.length - index,
            marginLeft: spacing && SPACINGS[spacing] !== undefined ? SPACINGS[spacing] : -spacing,
            ...child.props.style,
          },
        });
      })}
    </div>
  );
});

AvatarGroup.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
module.exports = {
  recursive: true,
  reporter: 'dot',
  require: [require.resolve('@babel/register'), require.resolve('./test/utils/setup')],
};
        expect(container.querySelectorAll('[aria-selected=true]').length).to.equal(5);
      });
    });
  });

  it('should be able to type in an child input', () => {
    const { getByRole } = render(
      <TreeView defaultExpanded={['one']}>
        <TreeItem nodeId="one" label="one" data-testid="one">
          <TreeItem
            nodeId="two"
            label={
              <div>
                <input type="text" />
              </div>
            }
            data-testid="two"
          />
        </TreeItem>
      </TreeView>,
    );
    const input = getByRole('textbox');
    const keydownEvent = createEvent.keyDown(input, {
      key: 'a',
    });
    keydownEvent.preventDefault = spy();
    fireEvent(input, keydownEvent);
    expect(keydownEvent.preventDefault.callCount).to.equal(0);
  });
});
      });
    }
  };

  // Filter the label for valid id characters.
  const id = ariaLabel.replace(/^[^a-z]+|[^\w:.-]+/gi, '');

  const allItems = React.Children.toArray(childrenProp).filter(child => {
    if (process.env.NODE_ENV !== 'production') {
      if (isFragment(child)) {
        console.error(
          [
            "Material-UI: the SpeedDial component doesn't accept a Fragment as a child.",
            'Consider providing an array instead.',
          ].join('\n'),
        );
      }
    }

    return React.isValidElement(child);
  });

  const children = allItems.map((child, index) => {
    const { FabProps: { ref: origButtonRef, ...ChildFabProps } = {} } = child.props;

    return React.cloneElement(child, {
import { spy } from 'sinon';

/**
 * One alternative to this module is to use something like:
 *
 * let warning;
 *
 * beforeEach(() => {
 *   warning = mock(console).expects('error');
 * });
 *
 * afterEach(() => {
 *   warning.restore();
 * });
 */
class ConsoleErrorMock {
  consoleErrorContainer;

  spy = () => {
    this.consoleErrorContainer = console.error;
    console.error = spy();
  };

  reset = () => {
    console.error = this.consoleErrorContainer;
    delete this.consoleErrorContainer;
  };

  callCount = () => {
    if (this.consoleErrorContainer) {
      return console.error.callCount;
    }

    throw new Error('Requested call count before spy() was called');
  };

  args = () => {
    if (this.consoleErrorContainer) {
      return console.error.args;
    }

    throw new Error('Requested call count before spy() was called');
  };
}

export default new ConsoleErrorMock();

~~~

**Assistant**

~~~
I'll write the tests before touching the source. Beyond the crash, I also want to check that a hidden item really leaves the tree: arrow keys, type-ahead, icons/`aria-expanded` and focus.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "  describe('onNodeToggle', () => {",
 "new": "  describe('conditional rendering', () => {\n    it('should support conditional rendered tree items', () => {\n      function TestComponent() {\n        const [hide, setState] = React.useState(false);\n\n        return (\n          <React.Fragment>\n            <button type=\"button\" onClick={() => setState(value => !value)}>\n              Toggle\n            </button>\n            <TreeView>{!hide && <TreeItem nodeId=\"test\" label=\"test\" />}</TreeView>\n          </React.Fragment>\n        );\n      }\n\n      const { getByText, queryByText } = render(<TestComponent />);\n\n      expect(getByText('test')).to.be.ok;\n      fireEvent.click(getByText('Toggle'));\n      expect(queryByText('test')).to.be.null;\n      fireEvent.click(getByText('Toggle'));\n      expect(getByText('test')).to.be.ok;\n    });\n\n    [null, undefined, false, true, '', 0].forEach(empty => {\n      it(`should ignore a ${JSON.stringify(empty)} child`, () => {\n        const { getByTestId } = render(\n          <TreeView>\n            {empty}\n            <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" />\n            {empty}\n            <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\" />\n          </TreeView>,\n        );\n\n        fireEvent.click(getByTestId('one').firstChild);\n        fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n        expect(document.activeElement).to.equal(getByTestId('two'));\n      });\n    });\n\n    it('should remove a hidden root item from the tree structure', () => {\n      const getChildren = hide => [\n        <TreeItem key=\"one\" nodeId=\"one\" label=\"one\" data-testid=\"one\">\n          <TreeItem nodeId=\"nested\" label=\"nested\" data-testid=\"nested\" />\n        </TreeItem>,\n        hide ? null : <TreeItem key=\"two\" nodeId=\"two\" label=\"two\" data-testid=\"two\" />,\n        <TreeItem key=\"three\" nodeId=\"three\" label=\"three\" data-testid=\"three\" />,\n      ];\n      const { getByTestId, getByText, setProps } = render(\n        <TreeView defaultExpanded={['one']}>{getChildren(false)}</TreeView>,\n      );\n      setProps({ children: getChildren(true) });\n\n      fireEvent.click(getByText('nested'));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      expect(document.activeElement).to.equal(getByTestId('three'));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });\n      expect(document.activeElement).to.equal(getByTestId('nested'));\n      fireEvent.keyDown(document.activeElement, { key: 't' });\n      expect(document.activeElement).to.equal(getByTestId('three'));\n\n      setProps({ children: getChildren(false) });\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });\n      expect(document.activeElement).to.equal(getByTestId('two'));\n    });\n\n    it('should not steal the focus when a hidden item is shown again', () => {\n      const item = <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" />;\n      const { getByText, getByTestId, setProps } = render(<TreeView>{item}</TreeView>);\n\n      fireEvent.click(getByText('one'));\n      expect(document.activeElement).to.equal(getByTestId('one'));\n      setProps({ children: null });\n      setProps({ children: item });\n      expect(document.activeElement).to.equal(document.body);\n      expect(getByTestId('one').tabIndex).to.equal(0);\n    });\n  });\n\n  describe('onNodeToggle', () => {"
}
~~~

**Result 5**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "  it('should not call onClick when children are clicked', () => {",
 "new": "  describe('conditional rendering', () => {\n    [\n      ['null', null],\n      ['undefined', undefined],\n      ['false', false],\n      ['true', true],\n      ['an empty string', ''],\n      ['0', 0],\n      ['multiple falsy values', [null, false, undefined]],\n      ['multiple empty arrays', [[], []]],\n    ].forEach(([name, children]) => {\n      it(`should treat ${name} equally to no children`, () => {\n        const { getByTestId } = render(\n          <TreeView\n            defaultExpanded={['1']}\n            defaultEndIcon={<div data-test=\"defaultEndIcon\" />}\n            defaultCollapseIcon={<div data-test=\"defaultCollapseIcon\" />}\n          >\n            <TreeItem nodeId=\"1\" label=\"1\" data-testid=\"1\">\n              {children}\n            </TreeItem>\n          </TreeView>,\n        );\n\n        expect(getByTestId('1')).to.not.have.attribute('aria-expanded');\n        expect(getByTestId('1').querySelector('[role=\"group\"]')).to.equal(null);\n        expect(getByTestId('1').querySelector(`.${classes.iconContainer} div`))\n          .attribute('data-test')\n          .to.equal('defaultEndIcon');\n      });\n    });\n\n    it('should remove a hidden nested item from the tree structure', () => {\n      let setHide;\n      function Parent(props) {\n        const [hide, setState] = React.useState(false);\n        setHide = setState;\n        return (\n          <TreeItem label=\"parent\" data-testid=\"parent\" {...props}>\n            {!hide && <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\" />}\n            <TreeItem nodeId=\"three\" label=\"three\" data-testid=\"three\" />\n          </TreeItem>\n        );\n      }\n\n      const { getByTestId, getByText, queryByTestId } = render(\n        <TreeView defaultExpanded={['parent']}>\n          <Parent nodeId=\"parent\" />\n        </TreeView>,\n      );\n\n      fireEvent.click(getByText('two'));\n      expect(getByTestId('two').tabIndex).to.equal(0);\n\n      act(() => setHide(true));\n      expect(queryByTestId('two')).to.equal(null);\n      // the tree is still reachable with the keyboard\n      expect(getByTestId('parent').tabIndex).to.equal(0);\n\n      getByTestId('parent').focus();\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      expect(document.activeElement).to.equal(getByTestId('three'));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });\n      expect(document.activeElement).to.equal(getByTestId('parent'));\n      fireEvent.keyDown(document.activeElement, { key: 't' });\n      expect(document.activeElement).to.equal(getByTestId('three'));\n    });\n\n    it('should move to the parent on left arrow once the last child is hidden', () => {\n      const getChildren = hide => (\n        <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\">\n          <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\">\n            {!hide && <TreeItem nodeId=\"three\" label=\"three\" />}\n          </TreeItem>\n        </TreeItem>\n      );\n      const { getByTestId, setProps } = render(\n        <TreeView defaultExpanded={['one', 'two']}>{getChildren(false)}</TreeView>,\n      );\n      expect(getByTestId('two')).to.have.attribute('aria-expanded', 'true');\n\n      setProps({ children: getChildren(true) });\n      expect(getByTestId('two')).to.not.have.attribute('aria-expanded');\n\n      getByTestId('one').focus();\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      expect(document.activeElement).to.equal(getByTestId('two'));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowLeft' });\n      expect(document.activeElement).to.equal(getByTestId('one'));\n    });\n  });\n\n  it('should not call onClick when children are clicked', () => {"
}
~~~

**Result 6**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
cd /testbed && grep -n "act\b" test/utils/createClientRender.js; grep -rn "import.*\bact\b" packages/material-ui*/src --include=*.test.js | head -5; grep '"version"' node_modules/react-dom/package.json
~~~

**Result 7**

~~~
exit code 0, 0.2s
2:import React from 'react';
5:  act,
12:} from '@testing-library/react/pure';
31: * @param {React.ReactElement} element
33: * @param {boolean} [options.baseElement] - https://testing-library.com/docs/react-testing-library/api#baseelement-1
35: * @param {boolean} [options.strict] - wrap in React.StrictMode?
36: * @returns {import('@testing-library/react').RenderResult<typeof queries & typeof customQueries> & { setProps(props: object): void}}
40:  const { baseElement, strict = true, wrapper: InnerWrapper = React.Fragment } = options;
42:  const Mode = strict ? React.StrictMode : React.Fragment;
62:    result.rerender(React.cloneElement(element, props));
68:      React.cloneElement(element, {
82:    act(() => {
96:  // for user-interactions react does the polyfilling but manually created
120:export * from '@testing-library/react/pure';
121:export { act, cleanup, fireEvent };
packages/material-ui-styles/src/makeStyles/makeStyles.test.js:5:import { act } from 'react-dom/test-utils';
packages/material-ui/src/Button/Button.test.js:5:import { act, createClientRender, fireEvent } from 'test/utils/createClientRender';
packages/material-ui/src/InputBase/InputBase.test.js:7:import { act, createClientRender, fireEvent } from 'test/utils/createClientRender';
packages/material-ui/src/useMediaQuery/useMediaQuery.test.js:5:import { act, createClientRender } from 'test/utils/createClientRender';
packages/material-ui/src/ListItem/ListItem.test.js:7:import { act, createClientRender, fireEvent, queries } from 'test/utils/createClientRender';
  "version": "16.12.0",

~~~

#### 8. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "import { createEvent, createClientRender,",
 "new": "import { act, createEvent, createClientRender,"
}
~~~

**Result 8**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed && NODE_ENV=test npx mocha 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | grep -v "^    at\|^      at" | grep -n "passing\|failing\|^  [0-9]*)\|Error:" -A5 | cut -c1-160 | head -230
~~~

**Result 9**

~~~
exit code 124 (went idle without ending and was stopped), 95.6s
5:  ․․․․․․․․․․․․․․Error: Uncaught [TypeError: Cannot read properties of null (reading 'props')]
6-!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
7-  !!!!!!!!!!!!!!!!!․!!!!!!!!!!!!!!!!
8-
9:  15 passing (858ms)
10:  75 failing
11-
12:  1) <TreeItem />
13-       conditional rendering
14-         should treat false equally to no children:
15:     Error: Uncaught [TypeError: Cannot read properties of null (reading 'props')]
16:  Error: Error: Uncaught [TypeError: Cannot read properties of null (reading 'props')]
17-
18:  2) <TreeItem />
19-       "after each" hook in "<TreeItem />":
20:     Uncaught Error: Should not already be working. (and Mocha's done() called multiple times)
21-
22:  3) <TreeItem />
23-       conditional rendering
24-         should treat true equally to no children:
25:     Error: Unable to find an element by: [data-testid="1"]
26-
27-<body>
28-  <div />
29-</body>
30-
31:  4) <TreeItem />
32-       conditional rendering
33-         should treat an empty string equally to no children:
34:     Error: Unable to find an element by: [data-testid="1"]
35-
36-<body>
37-  <div />
38-</body>
39-
40:  5) <TreeItem />
41-       conditional rendering
42-         should treat 0 equally to no children:
43:     Error: Unable to find an element by: [data-testid="1"]
44-
45-<body>
46-  <div />
47-</body>
48-
49:  6) <TreeItem />
50-       conditional rendering
51-         should treat multiple falsy values equally to no children:
52:     Error: Unable to find an element by: [data-testid="1"]
53-
54-<body>
55-  <div />
56-</body>
57-
58:  7) <TreeItem />
59-       conditional rendering
60-         should treat multiple empty arrays equally to no children:
61:     Error: Unable to find an element by: [data-testid="1"]
62-
63-<body>
64-  <div />
65-</body>
66-
67:  8) <TreeItem />
68-       conditional rendering
69-         should remove a hidden nested item from the tree structure:
70:     Error: Unable to find an element with the text: two. This could be because the text is broken up by multiple elements. In this case, you can provide a f
71-
72-<body>
73-  <div />
74-</body>
75-
76:  9) <TreeItem />
77-       conditional rendering
78-         should move to the parent on left arrow once the last child is hidden:
79:     Error: Unable to find an element by: [data-testid="two"]
80-
81-<body>
82-  <div />
83-</body>
84-
85:  10) <TreeItem />
86-       Accessibility
87-         should have the role `treeitem`:
88:     Error: Unable to find an element by: [data-testid="test"]
89-
90-<body>
91-  <div />
92-</body>
93-
94:  11) <TreeItem />
95-       Accessibility
96-         should add the role `group` to a component containing children:
97:     Error: Unable to find an element with the role "group"
98-
99-There are no available roles.
100-
101-<body>
102-  <div />
--
105:  12) <TreeItem />
106-       Accessibility
107-         aria-expanded
108-           should have the attribute `aria-expanded=false` if collapsed:
109:     Error: Unable to find an element by: [data-testid="test"]
110-
111-<body>
112-  <div />
113-</body>
114-
115:  13) <TreeItem />
116-       Accessibility
117-         aria-expanded
118-           should have the attribute `aria-expanded=true` if expanded:
119:     Error: Unable to find an element by: [data-testid="test"]
120-
121-<body>
122-  <div />
123-</body>
124-
125:  14) <TreeItem />
126-       Accessibility
127-         aria-expanded
128-           should not have the attribute `aria-expanded` if no children are present:
129:     Error: Unable to find an element by: [data-testid="test"]
130-
131-<body>
132-  <div />
133-</body>
134-
135:  15) <TreeItem />
136-       Accessibility
137-         aria-selected
138-           should have the attribute `aria-selected=false` if not selected:
139:     Error: Unable to find an element by: [data-testid="test"]
140-
141-<body>
142-  <div />
143-</body>
144-
145:  16) <TreeItem />
146-       Accessibility
147-         aria-selected
148-           should have the attribute `aria-selected=true` if selected:
149:     Error: Unable to find an element by: [data-testid="test"]
150-
151-<body>
152-  <div />
153-</body>
154-
155:  17) <TreeItem />
156-       Accessibility
157-         aria-selected
158-           should not have the attribute `aria-selected` if disableSelection is true:
159:     Error: Unable to find an element by: [data-testid="test"]
160-
161-<body>
162-  <div />
163-</body>
164-
165:  18) <TreeItem />
166-       Accessibility
167-         when a tree receives focus
168-           should focus the first node if none of the nodes are selected before the tree receives focus:
169:     Error: Unable to find an element by: [data-testid="start"]
170-
171-<body>
172-  <div />
173-</body>
174-
175:  19) <TreeItem />
176-       Accessibility
177-         when a tree receives focus
178-           should focus the selected node if a node is selected before the tree receives focus:
179:     Error: Unable to find an element with the text: two. This could be because the text is broken up by multiple elements. In this case, you can provide a
180-
181-<body>
182-  <div />
183-</body>
184-
185:  20) <TreeItem />
186-       Accessibility
187-         Navigation
188-           right arrow interaction
189-             should open the node and not move the focus if focus is on a closed node:
190:     Error: Unable to find an element by: [data-testid="one"]
191-
192-<body>
193-  <div />
194-</body>
195-
196:  21) <TreeItem />
197-       Accessibility
198-         Navigation
199-           right arrow interaction
200-             should move focus to the first child if focus is on an open node:
201:     Error: Unable to find an element by: [data-testid="one"]
202-
203-<body>
204-  <div />
205-</body>
206-
207:  22) <TreeItem />
208-       Accessibility
209-         Navigation
210-           right arrow interaction
211-             should do nothing if focus is on an end node:
212:     Error: Unable to find an element with the text: two. This could be because the text is broken up by multiple elements. In this case, you can provide a
213-
214-<body>
215-  <div />
216-</body>
217-
218:  23) <TreeItem />
219-       Accessibility
220-         Navigation
221-           left arrow interaction
222-             should close the node if focus is on an open node:
223:     Error: Unable to find an element with the text: one. This could be because the text is broken up by multiple elements. In this case, you can provide a
224-
225-<body>
226-  <div />
227-</body>
228-
229:  24) <TreeItem />
230-       Accessibility
231-         Navigation
232-           left arrow interaction
233-             should move focus to the node's parent node if focus is on a child node that is an end node:
234:     Error: Unable to find an element by: [data-testid="one"]
235-

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
This reproduces the issue's exact error, and the other failures cascade from that first uncaught crash. Next, the fix.
~~~

#### 10. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "  const nodeMap = React.useRef({});\n  const firstCharMap = React.useRef({});\n  const visibleNodes = React.useRef([]);\n",
 "new": "  // The `-1` entry is the root of the tree.\n  const nodeMap = React.useRef({ [-1]: { parent: null, children: [] } });\n  const firstCharMap = React.useRef({});\n"
}
~~~

**Result 10**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "  const getNextNode = id => {\n    const nodeIndex = visibleNodes.current.indexOf(id);\n    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.current.length) {\n      return visibleNodes.current[nodeIndex + 1];\n    }\n    return null;\n  };\n\n  const getPreviousNode = id => {\n    const nodeIndex = visibleNodes.current.indexOf(id);\n    if (nodeIndex !== -1 && nodeIndex - 1 >= 0) {\n      return visibleNodes.current[nodeIndex - 1];\n    }\n    return null;\n  };\n\n  const getLastNode = () => visibleNodes.current[visibleNodes.current.length - 1];\n  const getFirstNode = () => visibleNodes.current[0];\n  const getParent = id => nodeMap.current[id].parent;\n\n  const getNodesInRange = (a, b) => {\n    const aIndex = visibleNodes.current.indexOf(a);\n    const bIndex = visibleNodes.current.indexOf(b);\n    const start = Math.min(aIndex, bIndex);\n    const end = Math.max(aIndex, bIndex);\n    return visibleNodes.current.slice(start, end + 1);\n  };",
 "new": "  // Computed on demand as nodes can be added and removed without the TreeView rendering.\n  const getVisibleNodes = (nodes = nodeMap.current[-1].children) => {\n    let list = [];\n    nodes.forEach(id => {\n      const node = nodeMap.current[id];\n      if (!node) {\n        return;\n      }\n      list.push(id);\n      if (isExpanded(id) && node.children) {\n        list = list.concat(getVisibleNodes(node.children));\n      }\n    });\n    return list;\n  };\n\n  const getNextNode = id => {\n    const visibleNodes = getVisibleNodes();\n    const nodeIndex = visibleNodes.indexOf(id);\n    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.length) {\n      return visibleNodes[nodeIndex + 1];\n    }\n    return null;\n  };\n\n  const getPreviousNode = id => {\n    const visibleNodes = getVisibleNodes();\n    const nodeIndex = visibleNodes.indexOf(id);\n    if (nodeIndex !== -1 && nodeIndex - 1 >= 0) {\n      return visibleNodes[nodeIndex - 1];\n    }\n    return null;\n  };\n\n  const getLastNode = () => {\n    const visibleNodes = getVisibleNodes();\n    return visibleNodes[visibleNodes.length - 1];\n  };\n  const getFirstNode = () => getVisibleNodes()[0];\n  const getParent = id => nodeMap.current[id].parent;\n\n  const getNodesInRange = (a, b) => {\n    const visibleNodes = getVisibleNodes();\n    const aIndex = visibleNodes.indexOf(a);\n    const bIndex = visibleNodes.indexOf(b);\n    const start = Math.min(aIndex, bIndex);\n    const end = Math.max(aIndex, bIndex);\n    return visibleNodes.slice(start, end + 1);\n  };"
}
~~~

**Result 11**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "    const firstCharIds = [];\n    const firstChars = [];\n    // This really only works since the ids are strings\n    Object.keys(firstCharMap.current).forEach(nodeId => {\n      const firstChar = firstCharMap.current[nodeId];\n      const map = nodeMap.current[nodeId];\n      const visible = map.parent ? isExpanded(map.parent) : true;\n\n      if (visible) {\n        firstCharIds.push(nodeId);\n        firstChars.push(firstChar);\n      }\n    });\n\n    // Get start index for search based on position of currentItem\n    start = firstCharIds.indexOf(id) + 1;\n    if (start === nodeMap.current.length) {",
 "new": "    const firstCharIds = getVisibleNodes();\n    const firstChars = firstCharIds.map(nodeId => firstCharMap.current[nodeId]);\n\n    // Get start index for search based on position of currentItem\n    start = firstCharIds.indexOf(id) + 1;\n    if (start === firstCharIds.length) {"
}
~~~

**Transport notice**

~~~
Connection lost during response.
~~~

**Result 12**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "  const removeNodeFromNodeMap = id => {\n    const map = nodeMap.current[id];\n    if (map) {\n      if (map.parent) {\n        const parentMap = nodeMap.current[map.parent];\n        if (parentMap && parentMap.children) {\n          const parentChildren = parentMap.children.filter(c => c !== id);\n          nodeMap.current[map.parent] = { ...parentMap, children: parentChildren };\n        }\n      }\n\n      delete nodeMap.current[id];\n    }\n  };\n\n  const mapFirstChar = (id, firstChar) => {\n    firstCharMap.current[id] = firstChar;\n  };\n\n  const prevChildIds = React.useRef([]);\n  const [childrenCalculated, setChildrenCalculated] = React.useState(false);\n  React.useEffect(() => {\n    const childIds = React.Children.map(children, child => child.props.nodeId) || [];\n    if (arrayDiff(prevChildIds.current, childIds)) {\n      nodeMap.current[-1] = { parent: null, children: childIds };\n\n      childIds.forEach((id, index) => {\n        if (index === 0) {\n          setTabbable(id);\n        }\n        nodeMap.current[id] = { parent: null };\n      });\n      visibleNodes.current = nodeMap.current[-1].children;\n      prevChildIds.current = childIds;\n      setChildrenCalculated(true);\n    }\n  }, [children]);\n\n  React.useEffect(() => {\n    const buildVisible = nodes => {\n      let list = [];\n      for (let i = 0; i < nodes.length; i += 1) {\n        const item = nodes[i];\n        list.push(item);\n        const childs = nodeMap.current[item].children;\n        if (isExpanded(item) && childs) {\n          list = list.concat(buildVisible(childs));\n        }\n      }\n      return list;\n    };\n\n    if (childrenCalculated) {\n      visibleNodes.current = buildVisible(nodeMap.current[-1].children);\n    }\n  }, [expanded, childrenCalculated, isExpanded]);\n",
 "new": "  // Needs a stable identity: TreeItem calls it when this function changes, not only on unmount.\n  const removeNodeFromNodeMap = React.useCallback(id => {\n    const map = nodeMap.current[id];\n    if (map) {\n      const parentMap = map.parent ? nodeMap.current[map.parent] : null;\n      if (parentMap && parentMap.children) {\n        const parentChildren = parentMap.children.filter(c => c !== id);\n        nodeMap.current[map.parent] = { ...parentMap, children: parentChildren };\n      }\n\n      delete nodeMap.current[id];\n      delete firstCharMap.current[id];\n\n      // Keep the tree reachable with the keyboard.\n      const nextTabbable = parentMap\n        ? map.parent\n        : nodeMap.current[-1].children.filter(c => nodeMap.current[c])[0] || null;\n      setTabbable(oldTabbable => (oldTabbable === id ? nextTabbable : oldTabbable));\n      setFocused(oldFocused => (oldFocused === id ? null : oldFocused));\n    }\n  }, []);\n\n  const mapFirstChar = (id, firstChar) => {\n    firstCharMap.current[id] = firstChar;\n  };\n\n  const prevChildIds = React.useRef([]);\n  React.useEffect(() => {\n    // Ignore the children that can't be a node, e.g. `null` with conditional rendering.\n    const childIds =\n      React.Children.map(children, child =>\n        React.isValidElement(child) ? child.props.nodeId : null,\n      ) || [];\n    if (arrayDiff(prevChildIds.current, childIds)) {\n      nodeMap.current[-1] = { parent: null, children: childIds };\n\n      childIds.forEach((id, index) => {\n        if (index === 0) {\n          setTabbable(id);\n        }\n        nodeMap.current[id] = { ...nodeMap.current[id], parent: null };\n      });\n      prevChildIds.current = childIds;\n    }\n  }, [children]);\n"
}
~~~

**Result 13**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "  const expandable = Boolean(Array.isArray(children) ? children.length : children);",
 "new": "  // Ignore the children that can't be a node, e.g. `null` with conditional rendering.\n  const expandable = React.Children.toArray(children).some(child => React.isValidElement(child));"
}
~~~

**Result 14**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    const childIds = React.Children.map(children, child => child.props.nodeId) || [];\n",
 "new": "    const childIds =\n      React.Children.map(children, child =>\n        React.isValidElement(child) ? child.props.nodeId : null,\n      ) || [];\n"
}
~~~

**Result 15**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "      {children && (",
 "new": "      {expandable && ("
}
~~~

**Result 16**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    if (expanded) {\n      toggleExpansion(event, nodeId);",
 "new": "    if (expandable && expanded) {\n      toggleExpansion(event, nodeId);"
}
~~~

**Result 17**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | cut -c1-200 | head -120; npx eslint packages/material-ui-lab/src/Tree*; npx prettier --check packages/material-ui-lab/src/Tree*/*.js",
 "timeout_s": 200
}
~~~

**Result 18**

~~~
exit code 0, 12.5s
Browserslist: caniuse-lite is outdated. Please run the following command: `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․Warning: Failed prop type: Invalid prop `children` supplied to `ForwardRef(TreeItem)`, expected a ReactNode.
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
The above error occurred in the <WithStyles(ForwardRef(TreeItem))> component:
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․Warning: Failed prop type: Invalid prop `children` supplied to `ForwardRef(TreeView)`, expected a ReactNode.
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
The above error occurred in the <WithStyles(ForwardRef(TreeView))> component:
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!․․․․․․․․

  87 passing (2s)
  2 failing

  1) <TreeItem />
       conditional rendering
         should treat true equally to no children:
     Error: Warning: Failed prop type: Invalid prop `children` supplied to `ForwardRef(TreeItem)`, expected a ReactNode.
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
      at _construct (node_modules/@babel/runtime/helpers/construct.js:30:21)
      at console.error (test/utils/consoleError.js:7:5)
      at printWarning (node_modules/prop-types/checkPropTypes.js:20:15)
      at checkPropTypes (node_modules/prop-types/checkPropTypes.js:82:11)
      at validatePropTypes (node_modules/react/cjs/react.development.js:1875:5)
      at Object.createElementWithValidation [as createElement] (node_modules/react/cjs/react.development.js:2059:5)
      at WithStyles (packages/material-ui-styles/src/withStyles/withStyles.js:69:12)
      at renderWithHooks (node_modules/react-dom/cjs/react-dom.development.js:16260:18)
      at updateForwardRef (node_modules/react-dom/cjs/react-dom.development.js:18143:20)
      at beginWork$1 (node_modules/react-dom/cjs/react-dom.development.js:20211:16)
      at beginWork$$1 (node_modules/react-dom/cjs/react-dom.development.js:25756:14)
      at performUnitOfWork (node_modules/react-dom/cjs/react-dom.development.js:24698:12)
      at workLoopSync (node_modules/react-dom/cjs/react-dom.development.js:24671:22)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24270:11)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23698:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27103:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27528:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24433:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27527:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:27608:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24386:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1092:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:90:12)
      at Context.<anonymous> (packages/material-ui-lab/src/TreeItem/TreeItem.test.js:116:33)
      at processImmediate (node:internal/timers:466:21)

  2) <TreeView />
       conditional rendering
         should ignore a true child:
     Error: Warning: Failed prop type: Invalid prop `children` supplied to `ForwardRef(TreeView)`, expected a ReactNode.
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
      at _construct (node_modules/@babel/runtime/helpers/construct.js:30:21)
      at console.error (test/utils/consoleError.js:7:5)
      at printWarning (node_modules/prop-types/checkPropTypes.js:20:15)
      at checkPropTypes (node_modules/prop-types/checkPropTypes.js:82:11)
      at validatePropTypes (node_modules/react/cjs/react.development.js:1875:5)
      at Object.createElementWithValidation [as createElement] (node_modules/react/cjs/react.development.js:2059:5)
      at WithStyles (packages/material-ui-styles/src/withStyles/withStyles.js:69:12)
      at renderWithHooks (node_modules/react-dom/cjs/react-dom.development.js:16260:18)
      at updateForwardRef (node_modules/react-dom/cjs/react-dom.development.js:18143:20)
      at beginWork$1 (node_modules/react-dom/cjs/react-dom.development.js:20211:16)
      at beginWork$$1 (node_modules/react-dom/cjs/react-dom.development.js:25756:14)
      at performUnitOfWork (node_modules/react-dom/cjs/react-dom.development.js:24698:12)
      at workLoopSync (node_modules/react-dom/cjs/react-dom.development.js:24671:22)
      at performSyncWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:24270:11)
      at scheduleUpdateOnFiber (node_modules/react-dom/cjs/react-dom.development.js:23698:7)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:27103:3)
      at /testbed/node_modules/react-dom/cjs/react-dom.development.js:27528:7
      at unbatchedUpdates (node_modules/react-dom/cjs/react-dom.development.js:24433:12)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:27527:5)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:27608:10)
      at /testbed/node_modules/@testing-library/react/dist/pure.js:86:25
      at batchedUpdates$1 (node_modules/react-dom/cjs/react-dom.development.js:24386:12)
      at act (node_modules/react-dom/cjs/react-dom-test-utils.development.js:1092:14)
      at render (node_modules/@testing-library/react/dist/pure.js:82:26)
      at clientRender (test/utils/createClientRender.js:52:18)
      at render (test/utils/createClientRender.js:90:12)
      at Context.<anonymous> (packages/material-ui-lab/src/TreeView/TreeView.test.js:203:33)
      at processImmediate (node:internal/timers:466:21)



Checking formatting...
All matched files use Prettier code style!

~~~

**Solver note**

~~~
Only the two `true` cases still fail, since PropTypes.node rejects `true` as a child everywhere, so I'm dropping them. I'm also adding the issue's `ConditionalWrapper` workaround, which needs to keep working.


~~~

#### 19. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "    [null, undefined, false, true, '', 0]",
 "new": "    it('should support a wrapper that hides the item', () => {\n      let setShow;\n      function ConditionalWrapper({ children }) {\n        const [show, setState] = React.useState(true);\n        setShow = setState;\n        return show ? children : null;\n      }\n      const { getByTestId, getByText } = render(\n        <TreeView>\n          <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" />\n          <ConditionalWrapper nodeId=\"two\">\n            <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\" />\n          </ConditionalWrapper>\n          <TreeItem nodeId=\"three\" label=\"three\" data-testid=\"three\" />\n        </TreeView>,\n      );\n\n      fireEvent.click(getByText('one'));\n      act(() => setShow(false));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowDown' });\n      expect(document.activeElement).to.equal(getByTestId('three'));\n      act(() => setShow(true));\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowUp' });\n      expect(document.activeElement).to.equal(getByTestId('two'));\n    });\n\n    [null, undefined, false, '', 0]"
}
~~~

**Result 19**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "import { createClientRender,",
 "new": "import { act, createClientRender,"
}
~~~

**Result 20**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "      ['true', true],\n",
 "new": ""
}
~~~

**Result 21**

~~~
Edited /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed && NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | cut -c1-200 | head -60; npx eslint packages/material-ui-lab/src/TreeView packages/material-ui-lab/src/TreeItem; cd packages/material-ui-lab && grep '\"typescript\"' package.json && yarn -s typescript 2>&1 | tail; cd ../.. && git status --short && git diff -- '*Tree*' ':!*.test.js' | head -300",
 "timeout_s": 400
}
~~~

**Result 22**

~~~
exit code 0, 15.7s
Browserslist: caniuse-lite is outdated. Please run the following command: `yarn upgrade`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  88 passing (2s)

    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
warning You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries.
 M package.json
 M packages/material-ui-lab/src/TreeItem/TreeItem.js
 M packages/material-ui-lab/src/TreeItem/TreeItem.test.js
 M packages/material-ui-lab/src/TreeView/TreeView.js
 M packages/material-ui-lab/src/TreeView/TreeView.test.js
 M yarn.lock
?? custom-reporter.js
diff --git a/packages/material-ui-lab/src/TreeItem/TreeItem.js b/packages/material-ui-lab/src/TreeItem/TreeItem.js
index 1b3c568b7..be9d03add 100644
--- a/packages/material-ui-lab/src/TreeItem/TreeItem.js
+++ b/packages/material-ui-lab/src/TreeItem/TreeItem.js
@@ -135,7 +135,8 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {

   let icon = iconProp;

-  const expandable = Boolean(Array.isArray(children) ? children.length : children);
+  // Ignore the children that can't be a node, e.g. `null` with conditional rendering.
+  const expandable = React.Children.toArray(children).some(child => React.isValidElement(child));
   const expanded = isExpanded ? isExpanded(nodeId) : false;
   const focused = isFocused ? isFocused(nodeId) : false;
   const tabbable = isTabbable ? isTabbable(nodeId) : false;
@@ -218,7 +219,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
   };

   const handlePreviousArrow = event => {
-    if (expanded) {
+    if (expandable && expanded) {
       toggleExpansion(event, nodeId);
       return true;
     }
@@ -338,7 +339,10 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
   };

   React.useEffect(() => {
-    const childIds = React.Children.map(children, child => child.props.nodeId) || [];
+    const childIds =
+      React.Children.map(children, child =>
+        React.isValidElement(child) ? child.props.nodeId : null,
+      ) || [];
     if (addNodeToNodeMap) {
       addNodeToNodeMap(nodeId, childIds);
     }
@@ -391,7 +395,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
           {label}
         </Typography>
       </div>
-      {children && (
+      {expandable && (
         <TransitionComponent
           unmountOnExit
           className={classes.group}
diff --git a/packages/material-ui-lab/src/TreeView/TreeView.js b/packages/material-ui-lab/src/TreeView/TreeView.js
index ef214967d..6c31fdef8 100644
--- a/packages/material-ui-lab/src/TreeView/TreeView.js
+++ b/packages/material-ui-lab/src/TreeView/TreeView.js
@@ -58,9 +58,9 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
   const [tabbable, setTabbable] = React.useState(null);
   const [focused, setFocused] = React.useState(null);

-  const nodeMap = React.useRef({});
+  // The `-1` entry is the root of the tree.
+  const nodeMap = React.useRef({ [-1]: { parent: null, children: [] } });
   const firstCharMap = React.useRef({});
-  const visibleNodes = React.useRef([]);

   const [expanded, setExpandedState] = useControlled({
     controlled: expandedProp,
@@ -94,32 +94,54 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
    * Node Helpers
    */

+  // Computed on demand as nodes can be added and removed without the TreeView rendering.
+  const getVisibleNodes = (nodes = nodeMap.current[-1].children) => {
+    let list = [];
+    nodes.forEach(id => {
+      const node = nodeMap.current[id];
+      if (!node) {
+        return;
+      }
+      list.push(id);
+      if (isExpanded(id) && node.children) {
+        list = list.concat(getVisibleNodes(node.children));
+      }
+    });
+    return list;
+  };
+
   const getNextNode = id => {
-    const nodeIndex = visibleNodes.current.indexOf(id);
-    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.current.length) {
-      return visibleNodes.current[nodeIndex + 1];
+    const visibleNodes = getVisibleNodes();
+    const nodeIndex = visibleNodes.indexOf(id);
+    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.length) {
+      return visibleNodes[nodeIndex + 1];
     }
     return null;
   };

   const getPreviousNode = id => {
-    const nodeIndex = visibleNodes.current.indexOf(id);
+    const visibleNodes = getVisibleNodes();
+    const nodeIndex = visibleNodes.indexOf(id);
     if (nodeIndex !== -1 && nodeIndex - 1 >= 0) {
-      return visibleNodes.current[nodeIndex - 1];
+      return visibleNodes[nodeIndex - 1];
     }
     return null;
   };

-  const getLastNode = () => visibleNodes.current[visibleNodes.current.length - 1];
-  const getFirstNode = () => visibleNodes.current[0];
+  const getLastNode = () => {
+    const visibleNodes = getVisibleNodes();
+    return visibleNodes[visibleNodes.length - 1];
+  };
+  const getFirstNode = () => getVisibleNodes()[0];
   const getParent = id => nodeMap.current[id].parent;

   const getNodesInRange = (a, b) => {
-    const aIndex = visibleNodes.current.indexOf(a);
-    const bIndex = visibleNodes.current.indexOf(b);
+    const visibleNodes = getVisibleNodes();
+    const aIndex = visibleNodes.indexOf(a);
+    const bIndex = visibleNodes.indexOf(b);
     const start = Math.min(aIndex, bIndex);
     const end = Math.max(aIndex, bIndex);
-    return visibleNodes.current.slice(start, end + 1);
+    return visibleNodes.slice(start, end + 1);
   };

   /*
@@ -143,23 +165,12 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
     let index;
     const lowercaseChar = char.toLowerCase();

-    const firstCharIds = [];
-    const firstChars = [];
-    // This really only works since the ids are strings
-    Object.keys(firstCharMap.current).forEach(nodeId => {
-      const firstChar = firstCharMap.current[nodeId];
-      const map = nodeMap.current[nodeId];
-      const visible = map.parent ? isExpanded(map.parent) : true;
-
-      if (visible) {
-        firstCharIds.push(nodeId);
-        firstChars.push(firstChar);
-      }
-    });
+    const firstCharIds = getVisibleNodes();
+    const firstChars = firstCharIds.map(nodeId => firstCharMap.current[nodeId]);

     // Get start index for search based on position of currentItem
     start = firstCharIds.indexOf(id) + 1;
-    if (start === nodeMap.current.length) {
+    if (start === firstCharIds.length) {
       start = 0;
     }

@@ -395,29 +406,39 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
     });
   };

-  const removeNodeFromNodeMap = id => {
+  // Needs a stable identity: TreeItem calls it when this function changes, not only on unmount.
+  const removeNodeFromNodeMap = React.useCallback(id => {
     const map = nodeMap.current[id];
     if (map) {
-      if (map.parent) {
-        const parentMap = nodeMap.current[map.parent];
-        if (parentMap && parentMap.children) {
-          const parentChildren = parentMap.children.filter(c => c !== id);
-          nodeMap.current[map.parent] = { ...parentMap, children: parentChildren };
-        }
+      const parentMap = map.parent ? nodeMap.current[map.parent] : null;
+      if (parentMap && parentMap.children) {
+        const parentChildren = parentMap.children.filter(c => c !== id);
+        nodeMap.current[map.parent] = { ...parentMap, children: parentChildren };
       }

       delete nodeMap.current[id];
+      delete firstCharMap.current[id];
+
+      // Keep the tree reachable with the keyboard.
+      const nextTabbable = parentMap
+        ? map.parent
+        : nodeMap.current[-1].children.filter(c => nodeMap.current[c])[0] || null;
+      setTabbable(oldTabbable => (oldTabbable === id ? nextTabbable : oldTabbable));
+      setFocused(oldFocused => (oldFocused === id ? null : oldFocused));
     }
-  };
+  }, []);

   const mapFirstChar = (id, firstChar) => {
     firstCharMap.current[id] = firstChar;
   };

   const prevChildIds = React.useRef([]);
-  const [childrenCalculated, setChildrenCalculated] = React.useState(false);
   React.useEffect(() => {
-    const childIds = React.Children.map(children, child => child.props.nodeId) || [];
+    // Ignore the children that can't be a node, e.g. `null` with conditional rendering.
+    const childIds =
+      React.Children.map(children, child =>
+        React.isValidElement(child) ? child.props.nodeId : null,
+      ) || [];
     if (arrayDiff(prevChildIds.current, childIds)) {
       nodeMap.current[-1] = { parent: null, children: childIds };

@@ -425,33 +446,12 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
         if (index === 0) {
           setTabbable(id);
         }
-        nodeMap.current[id] = { parent: null };
+        nodeMap.current[id] = { ...nodeMap.current[id], parent: null };
       });
-      visibleNodes.current = nodeMap.current[-1].children;
       prevChildIds.current = childIds;
-      setChildrenCalculated(true);
     }
   }, [children]);

-  React.useEffect(() => {
-    const buildVisible = nodes => {
-      let list = [];
-      for (let i = 0; i < nodes.length; i += 1) {
-        const item = nodes[i];
-        list.push(item);
-        const childs = nodeMap.current[item].children;
-        if (isExpanded(item) && childs) {
-          list = list.concat(buildVisible(childs));
-        }
-      }
-      return list;
-    };
-
-    if (childrenCalculated) {
-      visibleNodes.current = buildVisible(nodeMap.current[-1].children);
-    }
-  }, [expanded, childrenCalculated, isExpanded]);
-
   return (
     <TreeViewContext.Provider
       value={{

~~~

**Assistant**

~~~
`TreeView` and `TreeItem` now support conditionally rendered children. Hiding an item no longer throws, and the item is properly removed from the tree. All 88 TreeView and TreeItem tests pass, and lint is clean. No `.d.ts` change was needed because `children` already accepts these values.

**The crash:** both components read `child.props.nodeId` on every child, including `null`. They now skip anything that isn't a React element (`null`, `undefined`, `false`, `''`, `0`), as other components such as `SpeedDial` and `AvatarGroup` already do.

**Removing the item from the tree:** ignoring `null` alone would have left traces of the hidden item, so I fixed these too:
- **Keyboard navigation:** arrow keys, Home/End, range selection and type-ahead now work from the items currently in the tree, instead of a cached list that could still include hidden ones.
- **Items with nothing left inside:** a `TreeItem` whose children are all hidden now behaves as an end node. It shows the end icon, has no `aria-expanded` and no empty group, and the left arrow moves to its parent.
- **Focus:** hiding the focused item clears its focus, so it doesn't grab focus when shown again. If it was the item you reach with Tab, that role moves to its parent or the first item.

**Behaviour changes to know about:**
- Type-ahead now goes through items in the order they appear on screen. Before, the order depended on when items mounted or on numeric ids.
- Plain text placed directly inside a `TreeItem` used to crash and is now ignored.

I added tests for the issue's example, each kind of empty value, hiding and re-showing root and nested items, and a version of the issue's `ConditionalWrapper` workaround, which still works. As the issue says, that wrapper still needs its own `nodeId`; I left that alone.

The source changes are in `TreeView.js` and `TreeItem.js`, under `packages/material-ui-lab/src`.
~~~

Session completed.
