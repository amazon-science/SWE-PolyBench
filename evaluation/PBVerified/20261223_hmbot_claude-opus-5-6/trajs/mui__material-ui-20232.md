# mui__material-ui-20232

Local evaluation result: resolved.

Submitted patch SHA-256: `df4aaf8742060f969f3b08c042c1c7239b8a2ff4a497ebc6d6679d01b901b119`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls; ls packages/material-ui-lab/src/TreeView packages/material-ui-lab/src/TreeItem; cat packages/material-ui-lab/src/TreeView/TreeView.js packages/material-ui-lab/src/TreeItem/TreeItem.js; grep -n '"test\|"typescript\|mocha' package.json
~~~

**Result 1**

~~~
exit code 0, 0.7s
7e1da61f3 [core] Add debug values to various hooks (#19515)
bfe84432c Bump eslint from 5.16.0 to 6.8.0 (#20226)
1ee2a0df5 Bump babel-loader from 8.0.6 to 8.1.0 (#20220)
 M package.json
 M yarn.lock
?? custom-reporter.js
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
azure-pipelines.yml
babel.config.js
crowdin.yml
custom-reporter.js
dangerfile.js
docker-compose.yml
docs
examples
framer
lerna.json
modules
node_modules
package.json
packages
prettier.config.js
scripts
test
tsconfig.json
tslint.json
yarn.lock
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
    (id) => (Array.isArray(expanded) ? expanded.indexOf(id) !== -1 : false),
    [expanded],
  );

  const isSelected = React.useCallback(
    (id) => (Array.isArray(selected) ? selected.indexOf(id) !== -1 : selected === id),
    [selected],
  );

  const isTabbable = (id) => tabbable === id;
  const isFocused = (id) => focused === id;

  /*
   * Node Helpers
   */

  const getNextNode = (id) => {
    const nodeIndex = visibleNodes.current.indexOf(id);
    if (nodeIndex !== -1 && nodeIndex + 1 < visibleNodes.current.length) {
      return visibleNodes.current[nodeIndex + 1];
    }
    return null;
  };

  const getPreviousNode = (id) => {
    const nodeIndex = visibleNodes.current.indexOf(id);
    if (nodeIndex !== -1 && nodeIndex - 1 >= 0) {
      return visibleNodes.current[nodeIndex - 1];
    }
    return null;
  };

  const getLastNode = () => visibleNodes.current[visibleNodes.current.length - 1];
  const getFirstNode = () => visibleNodes.current[0];
  const getParent = (id) => nodeMap.current[id].parent;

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

  const focus = (id) => {
    if (id) {
      setTabbable(id);
      setFocused(id);
    }
  };

  const focusNextNode = (id) => focus(getNextNode(id));
  const focusPreviousNode = (id) => focus(getPreviousNode(id));
  const focusFirstNode = () => focus(getFirstNode());
  const focusLastNode = () => focus(getLastNode());

  const focusByFirstCharacter = (id, char) => {
    let start;
    let index;
    const lowercaseChar = char.toLowerCase();

    const firstCharIds = [];
    const firstChars = [];
    // This really only works since the ids are strings
    Object.keys(firstCharMap.current).forEach((nodeId) => {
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
      newExpanded = expanded.filter((id) => id !== value);
      setTabbable((oldTabbable) => {
        const map = nodeMap.current[oldTabbable];
        if (oldTabbable && (map && map.parent ? map.parent.id : null) === value) {
          return value;
        }
        return oldTabbable;
      });
    } else {
      newExpanded = [value, ...expanded];
    }

    if (onNodeToggle
...[14533 characters omitted]...
ontentRef = React.useRef(null);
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

  const handleClick = (event) => {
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

  const handleMouseDown = (event) => {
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

  const handleNextArrow = (event) => {
    if (expandable) {
      if (expanded) {
        focusNextNode(nodeId);
      } else {
        toggleExpansion(event);
      }
    }
    return true;
  };

  const handlePreviousArrow = (event) => {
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

  const handleKeyDown = (event) => {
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

  const handleFocus = (event) => {
    if (!focused && tabbable) {
      focus(nodeId);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  React.useEffect(() => {
    const childIds = React.Children.map(children, (child) => child.props.nodeId) || [];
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

  let ariaSelected;
  if (multiSelect) {
    ariaSelected = selected;
  } else if (selected) {
    // single-selection trees unset aria-selected
    ariaSelected = true;
  }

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
      aria-selected={ariaSelected}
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
69:    "@types/mocha": "^7.0.1",
105:    "eslint-plugin-mocha": "^6.1.1",
117:    "karma-mocha": "^1.3.0",
118:    "karma-mocha-reporter": "^2.2.5",
123:    "mocha": "^7.0.0",
147:    "typescript": "^3.8.2",
148:    "typescript-to-proptypes": "^1.4.0",

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/TreeView/TreeView.test.js; grep -n "describe(\|it(" packages/material-ui-lab/src/TreeItem/TreeItem.test.js; sed -n 1,60p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; git log --oneline -- packages/material-ui-lab/src/TreeView packages/material-ui-lab/src/TreeItem | head -20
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
      expect(consoleErrorMock.messages()[0]).to.include(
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
      expect(consoleErrorMock.messages()[0]).to.include(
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

    expect(getByTestId('one')).to.not.have.attribute('aria-selected');
    expect(getByTestId('two')).to.not.have.attribute('aria-selected');
    fireEvent.click(getByText('one'));
    expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
    expect(getByTestId('two')).to.not.have.attribute('aria-selected');
    fireEvent.click(getByText('two'));
    expect(getByTestId('one')).to.not.have.attribute('aria-selected');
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

  it('should support conditional rendered tree items', () => {
    function TestComponent() {
      const [hide, setState] = React.useState(false);

      return (
        <React.Fragment>
          <button type="button" onClick={() => setState(true)}>
            Hide
          </button>
          <TreeView>{!hide && <TreeItem nodeId="test" label="test" />}</TreeView>
        </React.Fragment>
      );
    }

    const { getByText, queryByText } = render(<TestComponent />);

    expect(getByText('test')).to.not.be.null;
    fireEvent.click(getByText('Hide'));
    expect(queryByText('test')).to.be.null;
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
10:describe('<TreeItem />', () => {
30:  it('should call onClick when clicked', () => {
44:  it('should display the right icons', () => {
80:  it('should treat an empty array equally to no children', () => {
94:  it('should not call onClick when children are clicked', () => {
110:  it('should call onFocus when focused', () => {
124:  it('should call onKeyDown when a key is pressed', () => {
142:  describe('Accessibility', () => {
143:    it('should have the role `treeitem`', () => {
153:    it('should add the role `group` to a component containing children', () => {
165:    describe('aria-expanded', () => {
166:      it('should have the attribute `aria-expanded=false` if collapsed', () => {
178:      it('should have the attribute `aria-expanded=true` if expanded', () => {
190:      it('should not have the attribute `aria-expanded` if no children are present', () => {
201:    describe('aria-selected', () => {
202:      describe('single-select', () => {
203:        it('should not have the attribute `aria-selected` if not selected', () => {
213:        it('should have the attribute `aria-selected=true` if selected', () => {
224:      describe('multi-select', () => {
225:        it('should have the attribute `aria-selected=false` if not selected', () => {
234:        it('should have the attribute `aria-selected=true` if selected', () => {
244:        it('should have the attribute `aria-selected` if disableSelection is true', () => {
256:    describe('when a tree receives focus', () => {
257:      it('should focus the first node if none of the nodes are selected before the tree receives focus', () => {
279:      it('should focus the selected node if a node is selected before the tree receives focus', () => {
305:    describe('Navigation', () => {
306:      describe('right arrow interaction', () => {
307:        it('should open the node and not move the focus if focus is on a closed node', () => {
323:        it('should move focus to the first child if focus is on an open node', () => {
338:        it('should do nothing if focus is on an end node', () => {
354:      describe('left arrow interaction', () => {
355:        it('should close the node if focus is on an open node', () => {
372:        it("should move focus to the node's parent node if focus is on a child node that is an end node", () => {
388:        it("should move focus to the node's parent node if focus is on a child node that is closed", () => {
410:        it('should do nothing if focus is on a root node that is closed', () => {
425:        it('should do nothing if focus is on a root node that is an end node', () => {
438:      describe('down arrow interaction', () => {
439:        it('moves focus to a sibling node', () => {
452:        it('moves focus to a child node', () => {
467:        it("moves focus to a parent's sibling", () => {
485:      describe('up arrow interaction', () => {
486:        it('moves focus to a sibling node', () => {
500:        it('moves focus to a parent', () => {
516:        it("moves focus to a sibling's child", () => {
534:      describe('home key interaction', () => {
535:        it('moves focus to the first node in the tree', () => {
552:      describe('end key interaction', () => {
553:        it('moves focus to the last node in the tree without expanded items', () => {
569:        it('moves focus to the last node in the tree with expanded items', () => {
590:      describe('type-ahead functionality', () => {
591:        it('moves focus to the next node with a name that starts with the typed character', () => {
613:        it('moves focus to the next node with the same starting character', () => {
636:      describe('asterisk key interaction', () => {
637:        it('expands all siblings that are at the same level as the current node', () => {
667:    describe('Expansion', () => {
668:      describe('enter key interaction', () => {
669:        it('expands a node with children', () => {
684:        it('collapses a node with children', () => {
701:    describe('Single Selection', () => {
702:      describe('keyboard', () => {
703:        it('selects a node', () => {
717:      describe('mouse', () => {
718:        it('selects a node', () => {
732:    describe('Multi Selection', () => {
733:      describe('range selection', () => {
908:      describe('multi selection', () => {
984:  it('should be able to type in an child input', () => {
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
46b454a76 [TreeItem] correct single-select aria-selected (#20102)
27471b456 Bump prettier to 2.0.0 (#20211)
f1831df82 [docs] Link to demos and API in IntelliSense (#20078)
026fea231 [test] Match against messages not args on console methods (#20046)
a0ab3dfe2 [TreeView] Fix conditional nodes support (#19849)
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
92c66df05 [Treeview] Add node selection support (#18357)
40da817cf [docs] Improve transition documentation (#19201)
2a872f81d [Autocomplete] Improve typings (#18854)
5757d97b4 [core] Warn when defaultValue changes (#19070)
04ca9bbc0 [core] Batch small changes (#19097)
c77c2e825 [TreeView] Support input in item child (#18894)
6cbf29701 [TreeView] Improve RTL support (#18855)
58f0d04c1 [core] Add displayName to contexts (#18468)
9eb38da92 [TreeView] Fix control state error (#18341)
575776f30 [Autocomplete] Add controllable input value API (#18285)
ba1f645a2 [TreeView] Add controlled API to TreeView (#18165)
80f481469 [TreeView] Support empty array (#18259)
0a8790ee3 [test] Misc cleanup (#18261)
3521f0bf1 [TreeView] Change when node map is built (#18154)

~~~

#### 3. view

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.js",
 "start": 170,
 "end": 560
}
~~~

**Result 3**

~~~
packages/material-ui-lab/src/TreeView/TreeView.js, lines 170-560 of 609
170	    if (index === -1) {
171	      index = findNextFirstChar(firstChars, 0, lowercaseChar);
172	    }
173
174	    // If match was found...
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
187	      newExpanded = expanded.filter((id) => id !== value);
188	      setTabbable((oldTabbable) => {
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
212	      diff = parent.children.filter((child) => !isExpanded(child));
213	    } else {
214	      const topLevelNodes = nodeMap.current[-1].children;
215	      diff = topLevelNodes.filter((node) => !isExpanded(node));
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
248	        base = base.filter((id) => id === start || id !== current);
249	        currentRangeSelection.current = currentRangeSelection.current.filter(
250	          (id) => id === start || id !== current,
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
273	      base = selected.filter((id) => currentRangeSelection.current.indexOf(id) === -1);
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
291	      newSelected = selected.filter((id) => id !== value);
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
382	  const selectAllNodes = (event) =>
383	    selectRange(event, { start: getFirstNode(), end: getLastNode() });
384
385	  /*
386	   * Mapping Helpers
387	   */
388
389	  const addNodeToNodeMap = (id, childrenIds) => {
390	    const currentMap = nodeMap.current[id];
391	    nodeMap.current[id] = { ...currentMap, children: childrenIds, id };
392
393	    childrenIds.forEach((childId) => {
394	      const currentChildMap = nodeMap.current[childId];
395	      nodeMap.current[childId] = { ...currentChildMap, parent: id, id: childId };
396	    });
397	  };
398
399	  const getNodesToRemove = React.useCallback((id) => {
400	    const map = nodeMap.current[id];
401	    const nodes = [];
402	    if (map) {
403	      nodes.push(id);
404	      if (map.children) {
405	        nodes.push(...map.children);
406	        map.children.forEach((node) => {
407	          nodes.push(...getNodesToRemove(node));
408	        });
409	      }
410	    }
411	    return nodes;
412	  }, []);
413
414	  const removeNodeFromNodeMap = React.useCallback(
415	    (id) => {
416	      const nodes = getNodesToRemove(id);
417	      const newMap = { ...nodeMap.current };
418
419	      nodes.forEach((node) => {
420	        const map = newMap[node];
421	        if (map) {
422	          if (map.parent) {
423	            const parentMap = newMap[map.parent];
424	            if (parentMap && parentMap.children) {
425	              const parentChildren = parentMap.children.filter((c) => c !== node);
426	              newMap[map.parent] = { ...parentMap, children: parentChildren };
427	            }
428	          }
429
430	          delete newMap[node];
431	        }
432	      });
433	      nodeMap.current = newMap;
434	    },
435	    [getNodesToRemove],
436	  );
437
438	  const mapFirstChar = (id, firstChar) => {
439	    firstCharMap.current[id] = firstChar;
440	  };
441
442	  const prevChildIds = React.useRef([]);
443	  const [childrenCalculated, setChildrenCalculated] = React.useState(false);
444	  React.useEffect(() => {
445	    const childIds = [];
446
447	    React.Children.forEach(children, (child) => {
448	      if (React.isValidElement(child) && child.props.nodeId) {
449	        childIds.push(child.props.nodeId);
450	      }
451	    });
452	    if (arrayDiff(prevChildIds.current, childIds)) {
453	      nodeMap.current[-1] = { parent: null, children: childIds };
454
455	      childIds.forEach((id, index) => {
456	        if (index === 0) {
457	          setTabbable(id);
458	        }
459	        nodeMap.current[id] = { parent: null };
460	      });
461	      visibleNodes.current = nodeMap.current[-1].children;
462	      prevChildIds.current = childIds;
463	      setChildrenCalculated(true);
464	    }
465	  }, [children]);
466
467	  React.useEffect(() => {
468	    const buildVisible = (nodes) => {
469	      let list = [];
470	      for (let i = 0; i < nodes.length; i += 1) {
471	        const item = nodes[i];
472	        list.push(item);
473	        const childs = nodeMap.current[item].children;
474	        if (isExpanded(item) && childs) {
475	          list = list.concat(buildVisible(childs));
476	        }
477	      }
478	      return list;
479	    };
480
481	    if (childrenCalculated) {
482	      visibleNodes.current = buildVisible(nodeMap.current[-1].children);
483	    }
484	  }, [expanded, childrenCalculated, isExpanded]);
485
486	  return (
487	    <TreeViewContext.Provider
488	      value={{
489	        icons: { defaultCollapseIcon, defaultExpandIcon, defaultParentIcon, defaultEndIcon },
490	        focus,
491	        focusFirstNode,
492	        focusLastNode,
493	        focusNextNode,
494	        focusPreviousNode,
495	        focusByFirstCharacter,
496	        expandAllSiblings,
497	        toggleExpansion,
498	        isExpanded,
499	        isFocused,
500	        isSelected,
501	        selectNode,
502	        selectRange,
503	        selectNextNode,
504	        selectPreviousNode,
505	        rangeSelectToFirst,
506	        rangeSelectToLast,
507	        selectAllNodes,
508	        isTabbable,
509	        multiSelect,
510	        selectionDisabled: disableSelection,
511	        getParent,
512	        mapFirstChar,
513	        addNodeToNodeMap,
514	        removeNodeFromNodeMap,
515	      }}
516	    >
517	      <ul
518	        role="tree"
519	        aria-multiselectable={multiSelect}
520	        className={clsx(classes.root, className)}
521	        ref={ref}
522	        {...other}
523	      >
524	        {children}
525	      </ul>
526	    </TreeViewContext.Provider>
527	  );
528	});
529
530	TreeView.propTypes = {
531	  // ----------------------------- Warning --------------------------------
532	  // | These PropTypes are generated from the TypeScript type definitions |
533	  // |     To update them edit the d.ts file and run "yarn proptypes"     |
534	  // ----------------------------------------------------------------------
535	  /**
536	   * The content of the component.
537	   */
538	  children: PropTypes.node,
539	  /**
540	   * Override or extend the styles applied to the component.
541	   * See [CSS API](#css) below for more details.
542	   */
543	  classes: PropTypes.object,
544	  /**
545	   * @ignore
546	   */
547	  className: PropTypes.string,
548	  /**
549	   * The default icon used to collapse the node.
550	   */
551	  defaultCollapseIcon: PropTypes.node,
552	  /**
553	   * The default icon displayed next to a end node. This is applied to all
554	   * tree nodes and can be overridden by the TreeItem `icon` prop.
555	   */
556	  defaultEndIcon: PropTypes.node,
557	  /**
558	   * Expanded node ids. (Uncontrolled)
559	   */
560	  defaultExpanded: PropTypes.arrayOf(PropTypes.string),
~~~

#### 4. bash

~~~
cd /testbed; sed -n 30,110p packages/material-ui-lab/src/TreeItem/TreeItem.js; sed -n 105,142p packages/material-ui-lab/src/TreeItem/TreeItem.test.js;  sed -n 256,352p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; sed -n 975,1020p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; cat test/utils/createClientRender.js | head -150; cat packages/material-ui-lab/src/TreeView/TreeView.d.ts .mocharc.js; grep -rn "TreeItem\|TreeView" --include=*.js --include=*.tsx -l docs/src packages | grep -v node_modules
~~~

**Result 4**

~~~
exit code 0, 0.3s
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
  },
});

const isPrintableCharacter = (str) => {
  return str && str.length === 1 && str.match(/\S/);
};

const TreeItem = React.forwardRef(function TreeItem(props, ref) {
  const {
    children,
    classes,
    className,
    collapseIcon,
    endIcon,
    expandIcon,
    icon: iconProp,
    label,
    nodeId,
    onClick,
    onFocus,
    onKeyDown,
    onMouseDown,
    TransitionComponent = Collapse,
    TransitionProps,
    ...other
  } = props;

  const {
    icons: contextIcons,
    focus,
    focusFirstNode,
    focusLastNode,
    focusNextNode,
    focusPreviousNode,
    focusByFirstCharacter,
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
    );

    getByTestId('test').focus();

    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    fireEvent.keyDown(document.activeElement, { key: 'A' });
    fireEvent.keyDown(document.activeElement, { key: ']' });

    expect(handleKeyDown.callCount).to.equal(3);
  });

  describe('Accessibility', () => {
    describe('when a tree receives focus', () => {
      it('should focus the first node if none of the nodes are selected before the tree receives focus', () => {
        const { getByTestId } = render(
          <React.Fragment>
            {/* eslint-disable-next-line jsx-a11y/no-noninteractive-tabindex */}
            <div data-testid="start" tabIndex={0} />
            <TreeView>
              <TreeItem nodeId="1" label="one" data-testid="one" />
              <TreeItem nodeId="2" label="two" />
              <TreeItem nodeId="3" label="three" />
            </TreeView>
          </React.Fragment>,
        );

        getByTestId('start').focus();
        expect(getByTestId('start')).to.have.focus;

        fireEvent.keyDown(document.activeElement, { key: 'Tab' });
        getByTestId('one').focus();

        expect(getByTestId('one')).to.have.focus;
      });

      it('should focus the selected node if a node is selected before the tree receives focus', () => {
        const { getByTestId, getByText } = render(
          <React.Fragment>
            {/* eslint-disable-next-line jsx-a11y/no-noninteractive-tabindex */}
            <div data-testid="start" tabIndex={0} />
            <TreeView>
              <TreeItem nodeId="1" label="one" data-testid="one" />
              <TreeItem nodeId="2" label="two" data-testid="two" />
              <TreeItem nodeId="3" label="three" />
            </TreeView>
          </React.Fragment>,
        );

        fireEvent.click(getByText('two'));
        expect(getByTestId('two')).to.have.focus;

        getByTestId('start').focus();
        expect(getByTestId('start')).to.have.focus;

        fireEvent.keyDown(document.activeElement, { key: 'Tab' });
        getByTestId('two').focus();

        expect(getByTestId('two')).to.have.focus;
      });
    });

    describe('Navigation', () => {
      describe('right arrow interaction', () => {
        it('should open the node and not move the focus if focus is on a closed node', () => {
          const { getByTestId } = render(
            <TreeView>
              <TreeItem nodeId="one" label="one" data-testid="one">
                <TreeItem nodeId="two" label="two" />
              </TreeItem>
            </TreeView>,
          );

          expect(getByTestId('one')).to.have.attribute('aria-expanded', 'false');
          getByTestId('one').focus();
          fireEvent.keyDown(document.activeElement, { key: 'ArrowRight' });
          expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
          expect(getByTestId('one')).to.have.focus;
        });

        it('should move focus to the first child if focus is on an open node', () => {
          const { getByTestId } = render(
            <TreeView defaultExpanded={['one']}>
              <TreeItem nodeId="one" label="one" data-testid="one">
                <TreeItem nodeId="two" label="two" data-testid="two" />
              </TreeItem>
            </TreeView>,
          );

          expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
          getByTestId('one').focus();
          fireEvent.keyDown(document.activeElement, { key: 'ArrowRight' });
          expect(getByTest
...[149 characters omitted]...
= render(
            <TreeView defaultExpanded={['one']}>
              <TreeItem nodeId="one" label="one" data-testid="one">
                <TreeItem nodeId="two" label="two" data-testid="two" />
              </TreeItem>
            </TreeView>,
          );

          fireEvent.click(getByText('two'));
          expect(getByTestId('two')).to.have.focus;
          fireEvent.keyDown(document.activeElement, { key: 'ArrowRight' });
          expect(getByTestId('two')).to.have.focus;
        });
      });
        );

        getByTestId('one').focus();
        fireEvent.keyDown(document.activeElement, { key: 'a', ctrlKey: true });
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
/* eslint-env mocha */
import React from 'react';
import PropTypes from 'prop-types';
import {
  act,
  buildQueries,
  cleanup,
  createEvent,
  fireEvent as rtlFireEvent,
  queries,
  render as testingLibraryRender,
} from '@testing-library/react/pure';

// holes are *All* selectors which aren't necessary for id selectors
const [queryDescriptionOf, , getDescriptionOf, , findDescriptionOf] = buildQueries(
  function queryAllDescriptionsOf(container, element) {
    return container.querySelectorAll(`#${element.getAttribute('aria-describedby')}`);
  },
  function getMultipleError() {
    return `Found multiple descriptions. An element should be described by a unique element.`;
  },
  function getMissingError() {
    return `Found no describing element.`;
  },
);

const customQueries = { queryDescriptionOf, getDescriptionOf, findDescriptionOf };

/**
 *
 * @param {React.ReactElement} element
 * @param {object} [options]
 * @param {boolean} [options.baseElement] - https://testing-library.com/docs/react-testing-library/api#baseelement-1
 * @param {boolean} [options.disableUnnmount] - if true does not cleanup before mount
 * @param {boolean} [options.strict] - wrap in React.StrictMode?
 * @returns {import('@testing-library/react').RenderResult<typeof queries & typeof customQueries> & { setProps(props: object): void}}
 * TODO: type return RenderResult in setProps
 */
function clientRender(element, options = {}) {
  const { baseElement, strict = true, wrapper: InnerWrapper = React.Fragment } = options;

  const Mode = strict ? React.StrictMode : React.Fragment;
  function Wrapper({ children }) {
    return (
      <Mode>
        <InnerWrapper>{children}</InnerWrapper>
      </Mode>
    );
  }
  Wrapper.propTypes = { children: PropTypes.node };

  const result = testingLibraryRender(element, {
    baseElement,
    queries: { ...queries, ...customQueries },
    wrapper: Wrapper,
  });

  /**
   * convenience helper. Better than repeating all props.
   */
  result.setProps = function setProps(props) {
    result.rerender(React.cloneElement(element, props));
    return result;
  };

  result.forceUpdate = function forceUpdate() {
    result.rerender(
      React.cloneElement(element, {
        'data-force-update': String(Math.random()),
      }),
    );
    return result;
  };

  return result;
}

export function createClientRender(globalOptions = {}) {
  const { strict: globalStrict } = globalOptions;

  afterEach(async () => {
    // If this issues an act() warning you probably didn't
    // wait for an async event in your test (or didn't wrap it in act() at all).
    // please wait for every update in your test and make appropriate assertions
    await cleanup();
  });

  return function configuredClientRender(element, options = {}) {
    const { strict = globalStrict, ...localOptions } = options;

    return clientRender(element, { ...localOptions, strict });
  };
}

const fireEvent = Object.assign(rtlFireEvent, {
  // polyfill event.key for chrome 49 (supported in Material-UI v4)
  // for user-interactions react does the polyfilling but manually created
  // events don't have this luxury
  keyDown(element, options = {}) {
    const event = createEvent.keyDown(element, options);
    Object.defineProperty(event, 'key', {
      get() {
        return options.key || '';
      },
    });

    rtlFireEvent(element, event);
  },
  keyUp(element, options = {}) {
    const event = createEvent.keyUp(element, options);
    Object.defineProperty(event, 'key', {
      get() {
        return options.key || '';
      },
    });

    rtlFireEvent(element, event);
  },
});

export * from '@testing-library/react/pure';
export { act, cleanup, fireEvent };

export function render() {
  throw new Error(
    "Don't use `render` directly. Instead use the return value from `createClientRender`",
  );
}
import * as React from 'react';
import { StandardProps } from '@material-ui/core';

export interface TreeViewPropsBase
  extends StandardProps<React.HTMLAttributes<HTMLUListElement>, TreeViewClassKey> {
  /**
   * The default icon used to collapse the node.
   */
  defaultCollapseIcon?: React.ReactNode;
  /**
   * The default icon displayed next to a end node. This is applied to all
   * tree nodes and can be overridden by the TreeItem `icon` prop.
   */
  defaultEndIcon?: React.ReactNode;
  /**
   * Expanded node ids. (Uncontrolled)
   */
  defaultExpanded?: string[];
  /**
   * The default icon used to expand the node.
   */
  defaultExpandIcon?: React.ReactNode;
  /**
   * The default icon displayed next to a parent node. This is applied to all
   * parent nodes and can be overridden by the TreeItem `icon` prop.
   */
  defaultParentIcon?: React.ReactNode;
  /**
   * If `true` selection is disabled.
   */
  disableSelection?: boolean;
  /**
   * Expanded node ids. (Controlled)
   */
  expanded?: string[];
  /**
   * Callback fired when tree items are expanded/collapsed.
   *
   * @param {object} event The event source of the callback.
   * @param {array} nodeIds The ids of the expanded nodes.
   */
  onNodeToggle?: (event: React.ChangeEvent<{}>, nodeIds: string[]) => void;
}

export interface MultiSelectTreeViewProps extends TreeViewPropsBase {
  /**
   * Selected node ids. (Uncontrolled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   */
  defaultSelected?: string[];
  /**
   * Selected node ids. (Controlled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   */
  selected?: string[];
  /**
   * If true `ctrl` and `shift` will trigger multiselect.
   */
  multiSelect?: true;
  /**
   * Callback fired when tree items are selected/unselected.
   *
   * @param {object} event The event source of the callback
   * @param {(array|string)} value of the selected nodes. When `multiSelect` is true
   * this is an array of strings; when false (default) a string.
   */
  onNodeSelect?: (event: React.ChangeEvent<{}>, nodeIds: string[]) => void;
}

export interface SingleSelectTreeViewProps extends TreeViewPropsBase {
  /**
   * Selected node ids. (Uncontrolled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   */
  defaultSelected?: string;
  /**
   * Selected node ids. (Controlled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   */
  selected?: string;
  /**
   * If true `ctrl` and `shift` will trigger multiselect.
   */
  multiSelect?: false;
  /**
   * Callback fired when tree items are selected/unselected.
   *
   * @param {object} event The event source of the callback
   * @param {(array|string)} value of the selected nodes. When `multiSelect` is true
   * this is an array of strings; when false (default) a string.
   */
  onNodeSelect?: (event: React.ChangeEvent<{}>, nodeIds: string) => void;
}

export type TreeViewProps = SingleSelectTreeViewProps | MultiSelectTreeViewProps;

export type TreeViewClassKey = 'root';

/**
 *
 * Demos:
 *
 * - [Tree View](https://material-ui.com/components/tree-view/)
 *
 * API:
 *
 * - [TreeView API](https://material-ui.com/api/tree-view/)
 */
export default function TreeView(props: TreeViewProps): JSX.Element;
module.exports = {
  recursive: true,
  reporter: 'dot',
  require: [require.resolve('@babel/register'), require.resolve('./test/utils/setup')],
};
docs/src/pages/components/tree-view/MultiSelectTreeView.js
docs/src/pages/components/tree-view/CustomizedTreeView.js
docs/src/pages/components/tree-view/GmailTreeView.tsx
docs/src/pages/components/tree-view/FileSystemNavigator.js
docs/src/pages/components/tree-view/GmailTreeView.js
docs/src/pages/components/tree-view/RecursiveTreeView.js
docs/src/pages/components/tree-view/CustomizedTreeView.tsx
docs/src/pages/components/tree-view/ControlledTreeView.js
docs/src/pages/components/tree-view/FileSystemNavigator.tsx
docs/src/pages/components/tree-view/RecursiveTreeView.tsx
docs/src/pages/components/tree-view/MultiSelectTreeView.tsx
docs/src/pages/components/tree-view/ControlledTreeView.tsx
docs/src/pages/customization/default-theme/DefaultTheme.js
packages/material-ui-lab/src/index.js
packages/material-ui-lab/src/TreeView/index.js
packages/material-ui-lab/src/TreeView/TreeViewContext.js
packages/material-ui-lab/src/TreeView/TreeView.js
packages/material-ui-lab/src/TreeView/TreeView.test.js
packages/material-ui-lab/src/TreeItem/index.js
packages/material-ui-lab/src/TreeItem/TreeItem.test.js
packages/material-ui-lab/src/TreeItem/TreeItem.js

~~~

**Assistant**

~~~
The cause: `focused` in TreeView stays set after DOM focus leaves the item, so an item that remounts focuses itself again. I'll write the tests first.
~~~

#### 5. bash

~~~
cd /testbed; grep -rn "focus" test/utils/*.js | head; cat packages/material-ui/src/utils/index.js; grep -rn "ownerDocument" packages/material-ui-lab/src --include=*.js | head -5; grep '"version"' node_modules/jsdom/package.json node_modules/react-dom/package.json; sed -n 100,140p packages/material-ui-lab/src/TreeItem/TreeItem.js; cat packages/material-ui-lab/src/TreeItem/TreeItem.d.ts; git log -3 --stat --format='%h %s' -- packages/material-ui-lab/src/TreeView; grep -n "TreeItem\|useDefault\|shouldInclude" -A4 scripts/generateProptypes.ts | head -60
~~~

**Result 5**

~~~
exit code 0, 0.3s
test/utils/initMatchers.js:10:  // use as `.to.have.focus` to match `toHaveFocus` from `jest-dom`
test/utils/initMatchers.js:11:  chai.Assertion.addProperty('focus', function elementIsFocused() {
test/utils/initMatchers.js:16:      'focus expected #{exp}, but #{act} was instead',
test/utils/initMatchers.js:17:      'unexpected focus on #{exp}',
export { default as capitalize } from './capitalize';
export { default as deprecatedPropType } from './deprecatedPropType';
export { default as isMuiElement } from './isMuiElement';
export { default as ownerDocument } from './ownerDocument';
export { default as ownerWindow } from './ownerWindow';
export { default as requirePropFactory } from './requirePropFactory';
export { default as setRef } from './setRef';
export { default as unsupportedProp } from './unsupportedProp';
export { default as useEventCallback } from './useEventCallback';
export { default as useForkRef } from './useForkRef';
export { default as useControlled } from './useControlled';
export { useIsFocusVisible } from './focusVisible';
node_modules/jsdom/package.json:  "version": "16.2.1",
node_modules/react-dom/package.json:  "version": "16.13.1",
    ...other
  } = props;

  const {
    icons: contextIcons,
    focus,
    focusFirstNode,
    focusLastNode,
    focusNextNode,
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
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   */
  TransitionComponent?: React.ComponentType<TransitionProps>;
  /**
   * Props applied to the [`Transition`](http://reactcommunity.org/react-transition-group/transition#Transition-props) element.
   */
  TransitionProps?: TransitionProps;
}

export type TreeItemClassKey =
  | 'root'
  | 'expanded'
  | 'selected'
  | 'group'
  | 'content'
  | 'iconContainer'
  | 'label';

/**
 *
 * Demos:
 *
 * - [Tree View](https://material-ui.com/components/tree-view/)
 *
 * API:
 *
 * - [TreeItem API](https://material-ui.com/api/tree-item/)
 */
export default function TreeItem(props: TreeItemProps): JSX.Element;
46b454a76 [TreeItem] correct single-select aria-selected (#20102)

 packages/material-ui-lab/src/TreeView/TreeView.test.js | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
27471b456 Bump prettier to 2.0.0 (#20211)

 packages/material-ui-lab/src/TreeView/TreeView.js | 57 ++++++++++++-----------
 1 file changed, 29 insertions(+), 28 deletions(-)
f1831df82 [docs] Link to demos and API in IntelliSense (#20078)

 packages/material-ui-lab/src/TreeView/TreeView.d.ts | 10 ++++++++++
 1 file changed, 10 insertions(+)
68:    shouldInclude: ({ prop }) => {
69-      if (prop.name === 'children') {
70-        return true;
71-      }
72-

~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "  describe('onNodeToggle', () => {",
 "new": "  describe('focus stealing', () => {\n    // https://codesandbox.io/s/bold-hill-rw9y5\n    const categories = [\n      { id: 'fruits', items: ['apples', 'bananas'] },\n      { id: 'vegetables', items: ['beans', 'carrots'] },\n    ];\n\n    function FilteredTree({ indexAsKey = false }) {\n      const [query, setQuery] = React.useState('');\n      const nodes = categories\n        .map(({ id, items }) => ({ id, items: items.filter((item) => item.includes(query)) }))\n        .filter(({ items }) => items.length > 0);\n\n      return (\n        <React.Fragment>\n          <input type=\"text\" value={query} onChange={(event) => setQuery(event.target.value)} />\n          <TreeView defaultExpanded={['fruits', 'vegetables']}>\n            {nodes.map(({ id, items }, index) => (\n              <TreeItem key={indexAsKey ? index : id} nodeId={id} label={id} data-testid={id}>\n                {items.map((item, itemIndex) => (\n                  <TreeItem\n                    key={indexAsKey ? itemIndex : item}\n                    nodeId={item}\n                    label={item}\n                    data-testid={item}\n                  />\n                ))}\n              </TreeItem>\n            ))}\n          </TreeView>\n        </React.Fragment>\n      );\n    }\n\n    [false, true].forEach((indexAsKey) => {\n      ['fruits', 'vegetables', 'apples', 'bananas', 'carrots'].forEach((nodeId) => {\n        it(`should keep the focus on an input that filters the tree after using \"${nodeId}\"${\n          indexAsKey ? ' with the index as key' : ''\n        }`, () => {\n          const { getByRole, getByText, getByTestId } = render(\n            <FilteredTree indexAsKey={indexAsKey} />,\n          );\n          const input = getByRole('textbox');\n\n          fireEvent.click(getByText(nodeId));\n          expect(getByTestId(nodeId)).to.have.focus;\n          fireEvent.click(getByText(nodeId));\n          expect(getByTestId(nodeId)).to.have.focus;\n\n          input.focus();\n          ['b', 'ba', 'bananas', 'ba', 'b', '', 'c', '', 'nothing', ''].forEach((value) => {\n            fireEvent.change(input, { target: { value } });\n            expect(input).to.have.focus;\n          });\n        });\n      });\n    });\n\n    it('should not focus a remounted item that had focus when it was removed', () => {\n      function Test({ hide }) {\n        return (\n          <React.Fragment>\n            <button type=\"button\">button</button>\n            <TreeView>\n              <TreeItem nodeId=\"1\" label=\"one\" />\n              {!hide && <TreeItem nodeId=\"2\" label=\"two\" data-testid=\"two\" />}\n            </TreeView>\n          </React.Fragment>\n        );\n      }\n      const { getByRole, getByText, getByTestId, setProps } = render(<Test />);\n\n      fireEvent.click(getByText('two'));\n      expect(getByTestId('two')).to.have.focus;\n\n      setProps({ hide: true });\n      getByRole('button').focus();\n      setProps({ hide: false });\n\n      expect(getByRole('button')).to.have.focus;\n    });\n\n    it('should focus an item again after the focus left the tree', () => {\n      const { getByRole, getByText, getByTestId } = render(<FilteredTree />);\n\n      fireEvent.click(getByText('fruits'));\n      getByRole('textbox').focus();\n      fireEvent.click(getByText('fruits'));\n      expect(getByTestId('fruits')).to.have.focus;\n\n      getByRole('textbox').focus();\n      getByTestId('fruits').focus();\n      fireEvent.keyDown(document.activeElement, { key: 'ArrowRight' });\n      expect(getByTestId('apples')).to.have.focus;\n    });\n  });\n\n  describe('onNodeToggle', () => {"
}
~~~

**Result 6**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "  it('should call onKeyDown when a key is pressed', () => {",
 "new": "  it('should call onBlur when blurred', () => {\n    const handleBlur = spy();\n\n    const { getByTestId } = render(\n      <TreeView>\n        <TreeItem nodeId=\"test\" label=\"test\" data-testid=\"test\" onBlur={handleBlur} />\n      </TreeView>,\n    );\n\n    getByTestId('test').focus();\n    expect(handleBlur.callCount).to.equal(0);\n    getByTestId('test').blur();\n\n    expect(handleBlur.callCount).to.equal(1);\n    expect(getByTestId('test')).to.not.have.focus;\n  });\n\n  it('should be focusable and blurable outside of a TreeView', () => {\n    const { getByTestId } = render(<TreeItem nodeId=\"test\" label=\"test\" data-testid=\"test\" />);\n\n    getByTestId('test').focus();\n    expect(getByTestId('test')).to.have.focus;\n    getByTestId('test').blur();\n    expect(getByTestId('test')).to.not.have.focus;\n  });\n\n  it('should call onKeyDown when a key is pressed', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "  it('should be able to type in an child input', () => {",
 "new": "  it('should not steal the focus from an input in its label', () => {\n    const { getByRole, getByTestId } = render(\n      <React.Fragment>\n        <button type=\"button\">button</button>\n        <TreeView defaultExpanded={['one']}>\n          <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\">\n            <TreeItem nodeId=\"two\" label={<input type=\"text\" />} data-testid=\"two\" />\n          </TreeItem>\n        </TreeView>\n      </React.Fragment>,\n    );\n    const input = getByRole('textbox');\n\n    // coming from outside of the tree, from the item itself and from its parent\n    [getByRole('button'), getByTestId('two'), getByTestId('one')].forEach((start) => {\n      start.focus();\n      expect(start).to.have.focus;\n      input.focus();\n      expect(input).to.have.focus;\n      fireEvent.click(input);\n      expect(input).to.have.focus;\n    });\n  });\n\n  it('should be able to type in an child input', () => {"
}
~~~

**Result 8**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
cd /testbed; NODE_ENV=test npx mocha packages/material-ui-lab/src/TreeView/TreeView.test.js packages/material-ui-lab/src/TreeItem/TreeItem.test.js 2>&1 | grep -v "^ *at " | head -150
~~~

**Result 9**

~~~
exit code 124 (went idle without ending and was stopped), 95.5s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․!!!!!!!!!!!!․․․․․․․․․․․․!․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  75 passing (3s)
  13 failing

  1) <TreeView />
       focus stealing
         should keep the focus on an input that filters the tree after using "fruits":

      AssertionError: focus expected '\u001b[36m<input\u001b[39m\n  \u001b[33mtype\u001b[39m=\u001b[32m"text"\u001b[39m\n  \u001b[33mvalue\u001b[39m=\u001b[32m""\u001b[39m\n\u001b[36m/>\u001b[39m', but '\u001b[36m<li\u001b[39m\n  \u001b[33maria-expanded\u001b[39m=\u001b[32m"true"\u001b[39m\n  \u001b[33maria-selected\u001b[39m=\u001b[32m"true"\u001b[39m\n  \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-root Mui-expanded Mui-selected"\u001b[39m\n  \u001b[33mdata-testid\u001b[39m=\u001b[32m"fruits"\u001b[39m\n  \u001b[33mrole\u001b[39m=\u001b[32m"treeitem"\u001b[39m\n  \u001b[33mtabindex\u001b[39m=\u001b[32m"0"\u001b[39m\n\u001b[36m>\u001b[39m\n  \u001b[36m<div\u001b[39m\n    \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-content"\u001b[39m\n  \u001b[36m>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-iconContainer"\u001b[39m\n    \u001b[36m/>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiTypography-root MuiTreeItem-label MuiTypography-body1"\u001b[39m\n    \u001b[36m>\u001b[39m\n      \u001b[0mfruits\u001b[0m\n    \u001b[36m</div>\u001b[39m\n  \u001b[36m</div>\u001b[39m\n  \u001b[36m<ul\u001b[39m\n    \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-container MuiTreeItem-group MuiCollapse-entered"\u001b[39m\n    \u001b[33mrole\u001b[39m=\u001b[32m"group"\u001b[39m\n    \u001b[33mstyle\u001b[39m=\u001b[32m"min-height: 0px;"\u001b[39m\n  \u001b[36m>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-wrapper"\u001b[39m\n    \u001b[36m>\u001b[39m\n      \u001b[36m<div\u001b[39m\n        \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-wrapperInner"\u001b[39m\n      \u001b[36m>\u001b[39m\n        \u001b[36m<li\u001b[39m\n          \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-root"\u001b[39m\n          \u001b[33mdata-testid\u001b[39m=\u001b[32m"apples"\u001b[39m\n          \u001b[33mrole\u001b[39m=\u001b[32m"treeitem"\u001b[39m\n          \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n        \u001b[36m>\u001b[39m\n          \u001b[36m<div\u001b[39m\n            \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-content"\u001b[39m\n          \u001b[36m>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-iconContainer"\u001b[39m\n            \u001b[36m/>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTypography-root MuiTreeItem-label MuiTypography-body1"\u001b[39m\n            \u001b[36m>\u001b[39m\n              \u001b[0mapples\u001b[0m\n            \u001b[36m</div>\u001b[39m\n          \u001b[36m</div>\u001b[39m\n        \u001b[36m</li>\u001b[39m\n        \u001b[36m<li\u001b[39m\n          \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-root"\u001b[39m\n          \u001b[33mdata-testid\u001b[39m=\u001b[32m"bananas"\u001b[39m\n          \u001b[33mrole\u001b[39m=\u001b[32m"treeitem"\u001b[39m\n          \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n        \u001b[36m>\u001b[39m\n          \u001b[36m<div\u001b[39m\n            \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-content"\u001b[39m\n          \u001b[36m>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-iconContainer"\u001b[39m\n            \u001b[36m/>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTypography-root MuiTreeItem-label MuiTypography-body1"\u001b[39m\n            \u001b[36m>\u001b[39m\n              \u001b[0mbananas\u001b[0m\n            \u001b[36m</div>\u001b[39m\n          \u001b[36m</div>\u001b[39m\n        \u001b[36m</li>\u001b[39m\n      \u001b[36m</div>\u001b[39m\n    \u001b[36m</div>\u001b[39m\n  \u001b[36m</ul>\u001b[39m\n\u001b[36m</li>\u001b[39m' was instead
      + expected - actual

      -<li
      -  aria-expanded="true"
      -  aria-selected="true"
      -  class="MuiTreeItem-root Mui-expanded Mui-selected"
      -  data-testid="fruits"
      -  role="treeitem"
      -  tabindex="0"
      ->
      -  <div
      -    class="MuiTreeItem-content"
      -  >
      -    <div
      -      class="MuiTreeItem-iconContainer"
      -    />
      -    <div
      -      class="MuiTypography-root MuiTreeItem-label MuiTypography-body1"
      -    >
      -      fruits
      -    </div>
      -  </div>
      -  <ul
      -    class="MuiCollapse-container MuiTreeItem-group MuiCollapse-entered"
      -    role="group"
      -    style="min-height: 0px;"
      -  >
      -    <div
      -      class="MuiCollapse-wrapper"
      -    >
      -      <div
      -        class="MuiCollapse-wrapperInner"
      -      >
      -        <li
      -          class="MuiTreeItem-root"
      -          data-testid="apples"
      -          role="treeitem"
      -          tabindex="-1"
      -        >
      -          <div
      -            class="MuiTreeItem-content"
      -          >
      -            <div
      -              class="MuiTreeItem-iconContainer"
      -            />
      -            <div
      -              class="MuiTypography-root MuiTreeItem-label MuiTypography-body1"
      -            >
      -              apples
      -            </div>
      -          </div>
      -        </li>
      -        <li
      -          class="MuiTreeItem-root"
      -          data-testid="bananas"
      -          role="treeitem"
      -          tabindex="-1"
      -        >
      -          <div
      -            class="MuiTreeItem-content"
      -          >
      -            <div
      -              class="MuiTreeItem-iconContainer"
      -            />
      -            <div
      -              class="MuiTypography-root MuiTreeItem-label MuiTypography-body1"
      -            >
      -              bananas
      -            </div>
      -          </div>
      -        </li>
      -      </div>
      -    </div>
      -  </ul>
      -</li>
      +<input
      +  type="text"
      +  value=""
      +/>


  2) <TreeView />
       focus stealing
         should keep the focus on an input that filters the tree after using "vegetables":

      AssertionError: focus expected '\u001b[36m<input\u001b[39m\n  \u001b[33mtype\u001b[39m=\u001b[32m"text"\u001b[39m\n  \u001b[33mvalue\u001b[39m=\u001b[32m"b"\u001b[39m\n\u001b[36m/>\u001b[39m', but '\u001b[36m<li\u001b[39m\n  \u001b[33maria-expanded\u001b[39m=\u001b[32m"true"\u001b[39m\n  \u001b[33maria-selected\u001b[39m=\u001b[32m"true"\u001b[39m\n  \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-root Mui-expanded Mui-selected"\u001b[39m\n  \u001b[33mdata-testid\u001b[39m=\u001b[32m"vegetables"\u001b[39m\n  \u001b[33mrole\u001b[39m=\u001b[32m"treeitem"\u001b[39m\n  \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n\u001b[36m>\u001b[39m\n  \u001b[36m<div\u001b[39m\n    \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-content"\u001b[39m\n  \u001b[36m>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-iconContainer"\u001b[39m\n    \u001b[36m/>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiTypography-root MuiTreeItem-label MuiTypography-body1"\u001b[39m\n    \u001b[36m>\u001b[39m\n      \u001b[0mvegetables\u001b[0m\n    \u001b[36m</div>\u001b[39m\n  \u001b[36m</div>\u001b[39m\n  \u001b[36m<ul\u001b[39m\n    \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-container MuiTreeItem-group MuiCollapse-entered"\u001b[39m\n    \u001b[33mrole\u001b[39m=\u001b[32m"group"\u001b[39m\n    \u001b[33mstyle\u001b[39m=\u001b[32m"min-height: 0px;"\u001b[39m\n  \u001b[36m>\u001b[39m\n    \u001b[36m<div\u001b[39m\n      \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-wrapper"\u001b[39m\n    \u001b[36m>\u001b[39m\n      \u001b[36m<div\u001b[39m\n        \u001b[33mclass\u001b[39m=\u001b[32m"MuiCollapse-wrapperInner"\u001b[39m\n      \u001b[36m>\u001b[39m\n        \u001b[36m<li\u001b[39m\n          \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-root"\u001b[39m\n          \u001b[33mdata-testid\u001b[39m=\u001b[32m"beans"\u001b[39m\n          \u001b[33mrole\u001b[39m=\u001b[32m"treeitem"\u001b[39m\n          \u001b[33mtabindex\u001b[39m=\u001b[32m"-1"\u001b[39m\n        \u001b[36m>\u001b[39m\n          \u001b[36m<div\u001b[39m\n            \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-content"\u001b[39m\n          \u001b[36m>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTreeItem-iconContainer"\u001b[39m\n            \u001b[36m/>\u001b[39m\n            \u001b[36m<div\u001b[39m\n              \u001b[33mclass\u001b[39m=\u001b[32m"MuiTypography-root MuiTreeItem-label MuiTypography-body1"\u001b[39m\n            \u001b[36m>\u001b[39m\n              \u001b[0mbeans\u001b[0m\n            \u001b[36m</div>\u001b[39m\n          \u001b[36m</div>\u001b[39m\n        \u001b[36m</li>\u001b[39m\n      \u001b[36m</div>\u001b[39m\n    \u001b[36m</div>\u001b[39m\n  \u001b[36m</ul>\u001b[39m\n\u001b[36m</li>\u001b[39m' was instead
      + expected - actual

      -<li
      -  aria-expanded="true"
      -  aria-selected="true"
      -  class="MuiTreeItem-root Mui-expanded Mui-selected"
      -  data-testid="vegetables"
      -  role="treeitem"
      -  tabindex="-1"
      ->
      -  <div
      -    class="MuiTreeItem-content"
      -  >
      -    <div
      -      class="MuiTreeItem-iconContainer"
      -    />
      -    <div
      -      class="MuiTypography-root MuiTreeItem-label MuiTypography-body1"
      -    >
      -      vegetables
      -    </div>
      -  </div>
      -  <ul
      -    class="MuiCollapse-container MuiTreeItem-group MuiCollapse-entered"
      -    role="group"
      -    style="min-height: 0px;"
      -  >
      -    <div
      -      class="MuiCollapse-wrapper"
      -    >
      -      <div
      -        class="MuiCollapse-wrapperInner"
      -      >
      -        <li
      -          class="MuiTreeItem-root"
      -          data-testid="beans"
      -          role="treeitem"
      -          tabindex="-1"
      -        >
      -          <div
      -            class="MuiTreeItem-content"
      -          >
      -            <div
      -              class="MuiTreeItem-iconContainer"
      -            />
      -            <div
      -              class="MuiTypography-root MuiTreeItem-label MuiTypography-body1"
      -            >
      -              beans

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The issue is reproduced: the TreeItem takes the focus while the query changes. Next, the fix: `focused` has to follow the real DOM focus.
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "  const focusNextNode = (id) => focus(getNextNode(id));",
 "new": "  // `focused` has to follow the DOM focus. Otherwise a node that lost it would\n  // steal it back the next time it's mounted.\n  const unfocus = React.useCallback((id) => {\n    setFocused((oldFocused) => (oldFocused === id ? null : oldFocused));\n  }, []);\n\n  const focusNextNode = (id) => focus(getNextNode(id));"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "      nodeMap.current = newMap;\n    },\n    [getNodesToRemove],\n  );",
 "new": "      nodeMap.current = newMap;\n\n      // Removing the active element doesn't trigger a blur event.\n      unfocus(id);\n    },\n    [getNodesToRemove, unfocus],\n  );"
}
~~~

**Transport notice**

~~~
Connection lost during response.
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.js",
 "old": "        focus,\n        focusFirstNode,",
 "new": "        focus,\n        unfocus,\n        focusFirstNode,"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    focus,\n    focusFirstNode,",
 "new": "    focus,\n    unfocus,\n    focusFirstNode,"
}
~~~

**Result 13**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    nodeId,\n    onClick,\n    onFocus,",
 "new": "    nodeId,\n    onBlur,\n    onClick,\n    onFocus,"
}
~~~

**Result 14**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    if (!focused && tabbable) {\n      focus(nodeId);\n    }\n\n    if (onFocus) {\n      onFocus(event);\n    }\n  };\n",
 "new": "    // Focus events of nested tree items bubble, they aren't about this node.\n    const isOwnEvent =\n      event.target === event.currentTarget || contentRef.current.contains(event.target);\n\n    if (focus && !focused && isOwnEvent) {\n      focus(nodeId);\n    }\n\n    if (onFocus) {\n      onFocus(event);\n    }\n  };\n\n  const handleBlur = (event) => {\n    if (unfocus) {\n      unfocus(nodeId);\n    }\n\n    if (onBlur) {\n      onBlur(event);\n    }\n  };\n"
}
~~~

**Result 15**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    if (focused) {\n      nodeRef.current.focus();\n    }",
 "new": "    // Don't take the focus away from an element inside the content, e.g. an input.\n    if (focused && !contentRef.current.contains(ownerDocument(nodeRef.current).activeElement)) {\n      nodeRef.current.focus();\n    }"
}
~~~

**Result 16**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "      onFocus={handleFocus}\n",
 "new": "      onFocus={handleFocus}\n      onBlur={handleBlur}\n"
}
~~~

**Result 17**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "  nodeId: PropTypes.string.isRequired,\n  /**\n   * @ignore\n   */\n  onClick",
 "new": "  nodeId: PropTypes.string.isRequired,\n  /**\n   * @ignore\n   */\n  onBlur: PropTypes.func,\n  /**\n   * @ignore\n   */\n  onClick"
}
~~~

**Result 18**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 19. bash

~~~
cd /testbed; sed -n 1,14p packages/material-ui-lab/src/TreeItem/TreeItem.js; cat packages/material-ui-lab/package.json | grep -n typescript; grep -n proptypes package.json
~~~

**Result 19**

~~~
exit code 0, 0.1s
/* eslint-disable jsx-a11y/click-events-have-key-events, jsx-a11y/no-static-element-interactions  */
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import Typography from '@material-ui/core/Typography';
import Collapse from '@material-ui/core/Collapse';
import { fade, withStyles, useTheme } from '@material-ui/core/styles';
import { useForkRef } from '@material-ui/core/utils';
import TreeViewContext from '../TreeView/TreeViewContext';

export const styles = (theme) => ({
  /* Styles applied to the root element. */
  root: {
    listStyle: 'none',
34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
5:    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
148:    "typescript-to-proptypes": "^1.4.0",

~~~

#### 20. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "import { useForkRef } from",
 "new": "import { ownerDocument, useForkRef } from"
}
~~~

**Result 20**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 21. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/TreeView/TreeView.test.js packages/material-ui-lab/src/TreeItem/TreeItem.test.js 2>&1 | grep -v "^ *at " | cut -c1-300 | head -80; npx eslint packages/material-ui-lab/src/Tree*; npx prettier --check packages/material-ui-lab/src/Tree*/*.js; git status --short
~~~

**Result 21**

~~~
exit code 0, 14.4s
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  88 passing (3s)


/testbed/packages/material-ui-lab/src/TreeView/TreeView.test.js
  205:29  error  'indexAsKey' is missing in props validation  react/prop-types
  257:23  error  'hide' is missing in props validation        react/prop-types

✖ 2 problems (2 errors, 0 warnings)

Checking formatting...
All matched files use Prettier code style!
 M package.json
 M packages/material-ui-lab/src/TreeItem/TreeItem.js
 M packages/material-ui-lab/src/TreeItem/TreeItem.test.js
 M packages/material-ui-lab/src/TreeView/TreeView.js
 M packages/material-ui-lab/src/TreeView/TreeView.test.js
 M yarn.lock
?? custom-reporter.js

~~~

#### 22. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "    function FilteredTree({ indexAsKey = false }) {",
 "new": "    // eslint-disable-next-line react/prop-types\n    function FilteredTree({ indexAsKey = false }) {"
}
~~~

**Result 22**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeView/TreeView.test.js",
 "old": "      function Test({ hide }) {",
 "new": "      // eslint-disable-next-line react/prop-types\n      function Test({ hide }) {"
}
~~~

**Result 23**

~~~
Edited packages/material-ui-lab/src/TreeView/TreeView.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; npx eslint packages/material-ui-lab/src/Tree* && echo lint ok; NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/**/*.test.js' 2>&1 | grep -v \"^ *at \" | cut -c1-300 | tail -30; npx tsc --noEmit -p packages/material-ui-lab/tsconfig.json | tail -5; git diff packages/*/src/Tree*/Tree{Item,View}.js",
 "timeout_s": 400
}
~~~

**Result 24**

~~~
exit code 0, 26.4s
lint ok
Browserslist: caniuse-lite is outdated. Please run the following command: `npx browserslist --update-db`
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  310 passing (7s)

node_modules/@types/react-dom/index.d.ts(44,36): error TS1005: ',' expected.
node_modules/@types/react-dom/index.d.ts(44,59): error TS1005: ',' expected.
node_modules/@types/react-dom/index.d.ts(49,10): error TS1005: ',' expected.
node_modules/@types/react-dom/index.d.ts(49,36): error TS1005: ',' expected.
node_modules/@types/react-dom/index.d.ts(49,75): error TS1005: ',' expected.
diff --git a/packages/material-ui-lab/src/TreeItem/TreeItem.js b/packages/material-ui-lab/src/TreeItem/TreeItem.js
index d6f8a835e..13d212c54 100644
--- a/packages/material-ui-lab/src/TreeItem/TreeItem.js
+++ b/packages/material-ui-lab/src/TreeItem/TreeItem.js
@@ -5,7 +5,7 @@ import PropTypes from 'prop-types';
 import Typography from '@material-ui/core/Typography';
 import Collapse from '@material-ui/core/Collapse';
 import { fade, withStyles, useTheme } from '@material-ui/core/styles';
-import { useForkRef } from '@material-ui/core/utils';
+import { ownerDocument, useForkRef } from '@material-ui/core/utils';
 import TreeViewContext from '../TreeView/TreeViewContext';

 export const styles = (theme) => ({
@@ -91,6 +91,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     icon: iconProp,
     label,
     nodeId,
+    onBlur,
     onClick,
     onFocus,
     onKeyDown,
@@ -103,6 +104,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
   const {
     icons: contextIcons,
     focus,
+    unfocus,
     focusFirstNode,
     focusLastNode,
     focusNextNode,
@@ -328,7 +330,11 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
   };

   const handleFocus = (event) => {
-    if (!focused && tabbable) {
+    // Focus events of nested tree items bubble, they aren't about this node.
+    const isOwnEvent =
+      event.target === event.currentTarget || contentRef.current.contains(event.target);
+
+    if (focus && !focused && isOwnEvent) {
       focus(nodeId);
     }

@@ -337,6 +343,16 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     }
   };

+  const handleBlur = (event) => {
+    if (unfocus) {
+      unfocus(nodeId);
+    }
+
+    if (onBlur) {
+      onBlur(event);
+    }
+  };
+
   React.useEffect(() => {
     const childIds = React.Children.map(children, (child) => child.props.nodeId) || [];
     if (addNodeToNodeMap) {
@@ -360,7 +376,8 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
   }, [mapFirstChar, nodeId, label]);

   React.useEffect(() => {
-    if (focused) {
+    // Don't take the focus away from an element inside the content, e.g. an input.
+    if (focused && !contentRef.current.contains(ownerDocument(nodeRef.current).activeElement)) {
       nodeRef.current.focus();
     }
   }, [focused]);
@@ -382,6 +399,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
       role="treeitem"
       onKeyDown={handleKeyDown}
       onFocus={handleFocus}
+      onBlur={handleBlur}
       aria-expanded={expandable ? expanded : null}
       aria-selected={ariaSelected}
       ref={handleRef}
@@ -457,6 +475,10 @@ TreeItem.propTypes = {
    * The id of the node.
    */
   nodeId: PropTypes.string.isRequired,
+  /**
+   * @ignore
+   */
+  onBlur: PropTypes.func,
   /**
    * @ignore
    */
diff --git a/packages/material-ui-lab/src/TreeView/TreeView.js b/packages/material-ui-lab/src/TreeView/TreeView.js
index b60bd1801..73a4da8d9 100644
--- a/packages/material-ui-lab/src/TreeView/TreeView.js
+++ b/packages/material-ui-lab/src/TreeView/TreeView.js
@@ -133,6 +133,12 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
     }
   };

+  // `focused` has to follow the DOM focus. Otherwise a node that lost it would
+  // steal it back the next time it's mounted.
+  const unfocus = React.useCallback((id) => {
+    setFocused((oldFocused) => (oldFocused === id ? null : oldFocused));
+  }, []);
+
   const focusNextNode = (id) => focus(getNextNode(id));
   const focusPreviousNode = (id) => focus(getPreviousNode(id));
   const focusFirstNode = () => focus(getFirstNode());
@@ -431,8 +437,11 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
         }
       });
       nodeMap.current = newMap;
+
+      // Removing the active element doesn't trigger a blur event.
+      unfocus(id);
     },
-    [getNodesToRemove],
+    [getNodesToRemove, unfocus],
   );

   const mapFirstChar = (id, firstChar) => {
@@ -488,6 +497,7 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
       value={{
         icons: { defaultCollapseIcon, defaultExpandIcon, defaultParentIcon, defaultEndIcon },
         focus,
+        unfocus,
         focusFirstNode,
         focusLastNode,
         focusNextNode,

~~~

**Assistant**

~~~
A `TreeItem` no longer takes focus back while you type in a text field that filters the tree. All 310 `material-ui-lab` tests pass, including the new ones, and lint is clean on both tree component folders.

**Cause:** `TreeView` remembered the last focused item even after focus had moved elsewhere. When filtering removed that item and later brought it back, the item saw it was still marked as focused and focused itself.

**Fix** (in `TreeView.js` and `TreeItem.js`):
- The remembered item is now cleared when it loses focus or is removed. This also covers lists that use the index as `key`, where items are reused rather than removed.
- A `TreeItem` now ignores focus events coming from items nested inside it.
- A `TreeItem` no longer pulls focus away from an element in its own label. Without this, clearing on blur would have made inputs inside labels harder to use.
- `onBlur` still works on `TreeItem`, and I added it to the prop types. The public types already include it, so no `.d.ts` file changed.

**Behaviour change:** clicking a focusable element inside a label, such as a button, now always leaves focus on that element. Before, the first click moved focus to the item.

**Tests:** I wrote them before the fix, and 13 failed on the old code. They cover:
- the issue's scenario with parent and child items, keyed by id and by index
- an item removed while it has focus
- an input inside a label
- returning focus to the tree
- `onBlur`
- a `TreeItem` used outside a `TreeView`

**Not checked:** type-checking the lab package stops on syntax errors in the installed `@types/react-dom`, so it tells us nothing about this change.

**Still open:** a nested `{condition && <TreeItem />}` inside a `TreeItem` looks like it would crash when the condition is false, because the code reads `child.props` without a check. I noticed this while reading the code, haven't tested it, and left it alone as a separate problem. It could affect people who filter trees that way.
~~~

Session completed.
