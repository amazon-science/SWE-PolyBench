# mui__material-ui-24105

Local evaluation result: resolved.

Submitted patch SHA-256: `957d3159320b850942573d0be4a4dcefd4535f3be8d1d67b5e484e4d0edffabd`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls; ls packages/material-ui-lab/src/TreeView packages/material-ui-lab/src/TreeItem; cat packages/material-ui-lab/src/TreeView/TreeView.js
~~~

**Result 1**

~~~
exit code 0, 1.0s
16c648dfd [styles] Fix for supporting non string props (#24101)
7be010a15 [system] Replace grid gap properties (#24094)
34b35422c [docs] Add examples for adding and removing Typography variants (#24088)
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
benchmark
crowdin.yml
custom-reporter.js
dangerfile.js
docs
examples
framer
lerna.json
modules
netlify.toml
node_modules
package-lock.json
package.json
packages
prettier.config.js
scripts
test
tsconfig.json
tslint.json
vercel.json
webpackBaseConfig.js
yarn.lock
packages/material-ui-lab/src/TreeItem:
TreeItem.d.ts
TreeItem.js
TreeItem.test.js
TreeItemContent.d.ts
TreeItemContent.js
index.d.ts
index.js
useTreeItem.d.ts
useTreeItem.js

packages/material-ui-lab/src/TreeView:
TreeView.d.ts
TreeView.js
TreeView.test.js
TreeViewContext.js
descendants.js
index.d.ts
index.js
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import { useTheme, withStyles } from '@material-ui/core/styles';
import {
  useControlled,
  useForkRef,
  ownerDocument,
  unstable_useId as useId,
} from '@material-ui/core/utils';
import TreeViewContext from './TreeViewContext';
import { DescendantProvider } from './descendants';

export const styles = {
  /* Styles applied to the root element. */
  root: {
    padding: 0,
    margin: 0,
    listStyle: 'none',
    outline: 'none',
  },
};

function isPrintableCharacter(string) {
  return string && string.length === 1 && string.match(/\S/);
}

function findNextFirstChar(firstChars, startIndex, char) {
  for (let i = startIndex; i < firstChars.length; i += 1) {
    if (char === firstChars[i]) {
      return i;
    }
  }
  return -1;
}

function noopSelection() {
  return false;
}

const defaultDefaultExpanded = [];
const defaultDefaultSelected = [];

const TreeView = React.forwardRef(function TreeView(props, ref) {
  const {
    children,
    classes,
    className,
    defaultCollapseIcon,
    defaultEndIcon,
    defaultExpanded = defaultDefaultExpanded,
    defaultExpandIcon,
    defaultParentIcon,
    defaultSelected = defaultDefaultSelected,
    disabledItemsFocusable = false,
    disableSelection = false,
    expanded: expandedProp,
    id: idProp,
    multiSelect = false,
    onBlur,
    onFocus,
    onKeyDown,
    onNodeFocus,
    onNodeSelect,
    onNodeToggle,
    selected: selectedProp,
    ...other
  } = props;

  const treeId = useId(idProp);

  const treeRef = React.useRef(null);
  const handleRef = useForkRef(treeRef, ref);

  const [focusedNodeId, setFocusedNodeId] = React.useState(null);

  const theme = useTheme();

  const nodeMap = React.useRef({});

  const firstCharMap = React.useRef({});

  const [expanded, setExpandedState] = useControlled({
    controlled: expandedProp,
    default: defaultExpanded,
    name: 'TreeView',
    state: 'expanded',
  });

  const [selected, setSelectedState] = useControlled({
    controlled: selectedProp,
    default: defaultSelected,
    name: 'TreeView',
    state: 'selected',
  });

  /*
   * Status Helpers
   */
  const isExpanded = React.useCallback(
    (id) => (Array.isArray(expanded) ? expanded.indexOf(id) !== -1 : false),
    [expanded],
  );

  const isExpandable = React.useCallback(
    (id) => nodeMap.current[id] && nodeMap.current[id].expandable,
    [],
  );

  const isSelected = React.useCallback(
    (id) => (Array.isArray(selected) ? selected.indexOf(id) !== -1 : selected === id),
    [selected],
  );

  const isDisabled = React.useCallback((id) => {
    let node = nodeMap.current[id];

    // This can be called before the node has been added to the node map.
    if (!node) {
      return false;
    }

    if (node.disabled) {
      return true;
    }

    while (node.parentId != null) {
      node = nodeMap.current[node.parentId];
      if (node.disabled) {
        return true;
      }
    }

    return false;
  }, []);

  const isFocused = (id) => focusedNodeId === id;

  /*
   * Child Helpers
   */

  // Using Object.keys -> .map to mimic Object.values we should replace with Object.values() once we stop IE11 support.
  const getChildrenIds = (id) =>
    Object.keys(nodeMap.current)
      .map((key) => {
        return nodeMap.current[key];
      })
      .filter((node) => node.parentId === id)
      .sort((a, b) => a.index - b.index)
      .map((child) => child.id);

  const getNavigableChildrenIds = (id) => {
    let childrenIds = getChildrenIds(id);

    if (!disabledItemsFocusable) {
      childrenIds = childrenIds.filter((node) => !isDisabled(node));
    }
    return childrenIds;
  };

  /*
   * Node Helpers
   */

  const getNextNode = (id) => {
    // If expanded get first child
    if (isExpanded(id) && getNavigableChildrenIds(id).length > 0) {
      return getNavigableChildrenIds(id)[0];
    }

    // Try to get next sibling
    const node = nodeMap.current[id];
    const siblings = getNavigableChildrenIds(node.parentId);

    const nextSibling = siblings[siblings.indexOf(id) + 1];

    if (nextSibling) {
      return nextSibling;
    }

    // try to get parent's next sibling
    const parent = nodeMap.current[node.parentId];
    if (parent) {
      const parentSiblings = getNavigableChildrenIds(parent.parentId);
      return parentSiblings[parentSiblings.indexOf(parent.id) + 1];
    }
    return null;
  };

  const getPreviousNode = (id) => {
    const node = nodeMap.current[id];
    const siblings = getNavigableChildrenIds(node.parentId);
    const nodeIndex = siblings.indexOf(id);

    if (nodeIndex === 0) {
      return node.parentId;
    }

    let currentNode = siblings[nodeIndex - 1];
    while (isExpanded(currentNode) && getNavigableChildrenIds(currentNode).length > 0) {
      currentNode = getNavigableChildrenIds(currentNode).pop();
    }

    return currentNode;
  };

  const getLastNode = () => {
    let lastNode = getNavigableChildrenIds(null).pop();

    while (isExpanded(lastNod
...[9555 characters omitted]...
 true,
      );
    }
  };

  const selectAllNodes = (event) => {
    selectRange(event, { start: getFirstNode(), end: getLastNode() });
  };

  /*
   * Mapping Helpers
   */
  const registerNode = React.useCallback((node) => {
    const { id, index, parentId, expandable, idAttribute, disabled } = node;

    nodeMap.current[id] = { id, index, parentId, expandable, idAttribute, disabled };
  }, []);

  const unregisterNode = React.useCallback((id) => {
    const newMap = { ...nodeMap.current };
    delete newMap[id];
    nodeMap.current = newMap;

    setFocusedNodeId((oldFocusedNodeId) => {
      if (
        oldFocusedNodeId === id &&
        treeRef.current === ownerDocument(treeRef.current).activeElement
      ) {
        return getChildrenIds(null)[0];
      }
      return oldFocusedNodeId;
    });
  }, []);

  const mapFirstChar = React.useCallback((id, firstChar) => {
    firstCharMap.current[id] = firstChar;
  }, []);

  const unMapFirstChar = React.useCallback((id) => {
    const newMap = { ...firstCharMap.current };
    delete newMap[id];
    firstCharMap.current = newMap;
  }, []);

  /**
   * Event handlers and Navigation
   */

  const handleNextArrow = (event) => {
    if (isExpandable(focusedNodeId)) {
      if (isExpanded(focusedNodeId)) {
        focusNextNode(event, focusedNodeId);
      } else if (!isDisabled(focusedNodeId)) {
        toggleExpansion(event);
      }
    }
    return true;
  };

  const handlePreviousArrow = (event) => {
    if (isExpanded(focusedNodeId) && !isDisabled(focusedNodeId)) {
      toggleExpansion(event, focusedNodeId);
      return true;
    }

    const parent = getParent(focusedNodeId);
    if (parent) {
      focus(event, parent);
      return true;
    }
    return false;
  };

  const handleKeyDown = (event) => {
    let flag = false;
    const key = event.key;

    // If the tree is empty there will be no focused node
    if (event.altKey || event.currentTarget !== event.target || !focusedNodeId) {
      return;
    }

    const ctrlPressed = event.ctrlKey || event.metaKey;
    switch (key) {
      case ' ':
        if (!disableSelection && !isDisabled(focusedNodeId)) {
          if (multiSelect && event.shiftKey) {
            selectRange(event, { end: focusedNodeId });
            flag = true;
          } else if (multiSelect) {
            flag = selectNode(event, focusedNodeId, true);
          } else {
            flag = selectNode(event, focusedNodeId);
          }
        }
        event.stopPropagation();
        break;
      case 'Enter':
        if (!isDisabled(focusedNodeId)) {
          if (isExpandable(focusedNodeId)) {
            toggleExpansion(event);
            flag = true;
          }
        }
        event.stopPropagation();
        break;
      case 'ArrowDown':
        if (multiSelect && event.shiftKey && !disableSelection) {
          selectNextNode(event, focusedNodeId);
        }
        focusNextNode(event, focusedNodeId);
        flag = true;
        break;
      case 'ArrowUp':
        if (multiSelect && event.shiftKey && !disableSelection) {
          selectPreviousNode(event, focusedNodeId);
        }
        focusPreviousNode(event, focusedNodeId);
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
        if (
          multiSelect &&
          ctrlPressed &&
          event.shiftKey &&
          !disableSelection &&
          !isDisabled(focusedNodeId)
        ) {
          rangeSelectToFirst(event, focusedNodeId);
        }
        focusFirstNode(event);
        flag = true;
        break;
      case 'End':
        if (
          multiSelect &&
          ctrlPressed &&
          event.shiftKey &&
          !disableSelection &&
          !isDisabled(focusedNodeId)
        ) {
          rangeSelectToLast(event, focusedNodeId);
        }
        focusLastNode(event);
        flag = true;
        break;
      default:
        if (key === '*') {
          expandAllSiblings(event, focusedNodeId);
          flag = true;
        } else if (multiSelect && ctrlPressed && key.toLowerCase() === 'a' && !disableSelection) {
          selectAllNodes(event);
          flag = true;
        } else if (!ctrlPressed && !event.shiftKey && isPrintableCharacter(key)) {
          focusByFirstCharacter(event, focusedNodeId, key);
          flag = true;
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
    // if the event bubbled (which is React specific) we don't want to steal focus
    if (event.target === event.currentTarget) {
      const firstSelected = Array.isArray(selected) ? selected[0] : selected;
      focus(event, firstSelected || getNavigableChildrenIds(null)[0]);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  const handleBlur = (event) => {
    setFocusedNodeId(null);

    if (onBlur) {
      onBlur(event);
    }
  };

  const activeDescendant = nodeMap.current[focusedNodeId]
    ? nodeMap.current[focusedNodeId].idAttribute
    : null;

  return (
    <TreeViewContext.Provider
      value={{
        icons: { defaultCollapseIcon, defaultExpandIcon, defaultParentIcon, defaultEndIcon },
        focus,
        toggleExpansion,
        isExpanded,
        isExpandable,
        isFocused,
        isSelected,
        isDisabled,
        selectNode: disableSelection ? noopSelection : selectNode,
        selectRange: disableSelection ? noopSelection : selectRange,
        multiSelect,
        disabledItemsFocusable,
        mapFirstChar,
        unMapFirstChar,
        registerNode,
        unregisterNode,
        treeId,
      }}
    >
      <DescendantProvider>
        <ul
          role="tree"
          id={treeId}
          aria-activedescendant={activeDescendant}
          aria-multiselectable={multiSelect}
          className={clsx(classes.root, className)}
          ref={handleRef}
          tabIndex={0}
          onKeyDown={handleKeyDown}
          onFocus={handleFocus}
          onBlur={handleBlur}
          {...other}
        >
          {children}
        </ul>
      </DescendantProvider>
    </TreeViewContext.Provider>
  );
});

TreeView.propTypes = {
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
   */
  classes: PropTypes.object,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * The default icon used to collapse the node.
   */
  defaultCollapseIcon: PropTypes.node,
  /**
   * The default icon displayed next to a end node. This is applied to all
   * tree nodes and can be overridden by the TreeItem `icon` prop.
   */
  defaultEndIcon: PropTypes.node,
  /**
   * Expanded node ids. (Uncontrolled)
   * @default []
   */
  defaultExpanded: PropTypes.arrayOf(PropTypes.string),
  /**
   * The default icon used to expand the node.
   */
  defaultExpandIcon: PropTypes.node,
  /**
   * The default icon displayed next to a parent node. This is applied to all
   * parent nodes and can be overridden by the TreeItem `icon` prop.
   */
  defaultParentIcon: PropTypes.node,
  /**
   * Selected node ids. (Uncontrolled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   * @default []
   */
  defaultSelected: PropTypes.oneOfType([PropTypes.arrayOf(PropTypes.string), PropTypes.string]),
  /**
   * If `true`, will allow focus on disabled items.
   * @default false
   */
  disabledItemsFocusable: PropTypes.bool,
  /**
   * If `true` selection is disabled.
   * @default false
   */
  disableSelection: PropTypes.bool,
  /**
   * Expanded node ids. (Controlled)
   */
  expanded: PropTypes.arrayOf(PropTypes.string),
  /**
   * This prop is used to help implement the accessibility logic.
   * If you don't provide this prop. It falls back to a randomly generated id.
   */
  id: PropTypes.string,
  /**
   * If true `ctrl` and `shift` will trigger multiselect.
   * @default false
   */
  multiSelect: PropTypes.bool,
  /**
   * @ignore
   */
  onBlur: PropTypes.func,
  /**
   * @ignore
   */
  onFocus: PropTypes.func,
  /**
   * @ignore
   */
  onKeyDown: PropTypes.func,
  /**
   * Callback fired when tree items are focused.
   *
   * @param {object} event The event source of the callback **Warning**: This is a generic event not a focus event.
   * @param {string} value of the focused node.
   */
  onNodeFocus: PropTypes.func,
  /**
   * Callback fired when tree items are selected/unselected.
   *
   * @param {object} event The event source of the callback
   * @param {(array|string)} value of the selected nodes. When `multiSelect` is true
   * this is an array of strings; when false (default) a string.
   */
  onNodeSelect: PropTypes.func,
  /**
   * Callback fired when tree items are expanded/collapsed.
   *
   * @param {object} event The event source of the callback.
   * @param {array} nodeIds The ids of the expanded nodes.
   */
  onNodeToggle: PropTypes.func,
  /**
   * Selected node ids. (Controlled)
   * When `multiSelect` is true this takes an array of strings; when false (default) a string.
   */
  selected: PropTypes.oneOfType([PropTypes.arrayOf(PropTypes.string), PropTypes.string]),
};

export default withStyles(styles, { name: 'MuiTreeView' })(TreeView);

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/TreeItem/TreeItem.js packages/material-ui-lab/src/TreeItem/TreeItemContent.js packages/material-ui-lab/src/TreeItem/useTreeItem.js; grep -rn "scrollIntoView\|preventScroll\|\.focus()" packages/*/src --include=*.js --include=*.tsx --include=*.ts | grep -v "test\." | head -40; git log --oneline -- packages/material-ui-lab/src/TreeView packages/material-ui-lab/src/TreeItem | head -20
~~~

**Result 2**

~~~
exit code 0, 0.4s
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import { elementTypeAcceptingRef } from '@material-ui/utils';
import Collapse from '@material-ui/core/Collapse';
import { alpha, withStyles } from '@material-ui/core/styles';
import { ownerDocument, useForkRef, unsupportedProp } from '@material-ui/core/utils';
import TreeViewContext from '../TreeView/TreeViewContext';
import { DescendantProvider, useDescendant } from '../TreeView/descendants';
import TreeItemContent from './TreeItemContent';

export const styles = (theme) => ({
  /* Styles applied to the root element. */
  root: {
    listStyle: 'none',
    margin: 0,
    padding: 0,
    outline: 0,
  },
  /* Styles applied to the `role="group"` element. */
  group: {
    margin: 0,
    padding: 0,
    marginLeft: 17,
  },
  /* Styles applied to the content element. */
  content: {
    padding: '0 8px',
    width: '100%',
    display: 'flex',
    alignItems: 'center',
    cursor: 'pointer',
    WebkitTapHighlightColor: 'transparent',
    '&:hover': {
      backgroundColor: theme.palette.action.hover,
      // Reset on touch devices, it doesn't add specificity
      '@media (hover: none)': {
        backgroundColor: 'transparent',
      },
    },
    '&$disabled': {
      opacity: theme.palette.action.disabledOpacity,
      backgroundColor: 'transparent',
    },
    '&$focused': {
      backgroundColor: theme.palette.action.focus,
    },
    '&$selected': {
      backgroundColor: alpha(theme.palette.primary.main, theme.palette.action.selectedOpacity),
      '&:hover': {
        backgroundColor: alpha(
          theme.palette.primary.main,
          theme.palette.action.selectedOpacity + theme.palette.action.hoverOpacity,
        ),
        // Reset on touch devices, it doesn't add specificity
        '@media (hover: none)': {
          backgroundColor: alpha(theme.palette.primary.main, theme.palette.action.selectedOpacity),
        },
      },
      '&$focused': {
        backgroundColor: alpha(
          theme.palette.primary.main,
          theme.palette.action.selectedOpacity + theme.palette.action.focusOpacity,
        ),
      },
    },
  },
  /* Pseudo-class applied to the content element when expanded. */
  expanded: {},
  /* Pseudo-class applied to the content element when selected. */
  selected: {},
  /* Pseudo-class applied to the content element when focused. */
  focused: {},
  /* Pseudo-class applied to the element when disabled. */
  disabled: {},
  /* Styles applied to the tree node icon. */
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
    ...theme.typography.body1,
  },
});

const TreeItem = React.forwardRef(function TreeItem(props, ref) {
  const {
    children,
    classes,
    className,
    collapseIcon,
    ContentComponent = TreeItemContent,
    ContentProps,
    endIcon,
    expandIcon,
    disabled: disabledProp,
    icon,
    id: idProp,
    label,
    nodeId,
    onClick,
    onMouseDown,
    TransitionComponent = Collapse,
    TransitionProps,
    ...other
  } = props;

  const {
    icons: contextIcons = {},
    focus,
    isExpanded,
    isFocused,
    isSelected,
    isDisabled,
    multiSelect,
    disabledItemsFocusable,
    mapFirstChar,
    unMapFirstChar,
    registerNode,
    unregisterNode,
    treeId,
  } = React.useContext(TreeViewContext);

  let id = null;

  if (idProp != null) {
    id = idProp;
  } else if (treeId && nodeId) {
    id = `${treeId}-${nodeId}`;
  }

  const [treeitemElement, setTreeitemElement] = React.useState(null);
  const contentRef = React.useRef(null);
  const handleRef = useForkRef(setTreeitemElement, ref);

  const descendant = React.useMemo(
    () => ({
      element: treeitemElement,
      id: nodeId,
    }),
    [nodeId, treeitemElement],
  );

  const { index, parentId } = useDescendant(descendant);

  const expandable = Boolean(Array.isArray(children) ? children.length : children);
  const expanded = isExpanded ? isExpanded(nodeId) : false;
  const focused = isFocused ? isFocused(nodeId) : false;
  const selected = isSelected ? isSelected(nodeId) : false;
  const disabled = isDisabled ? isDisabled(nodeId) : false;

  let displayIcon;
  let expansionIcon;

  if (expandable) {
    if (!expanded) {
      expansionIcon = expandIcon || contextIcons.defaultExpandIcon;
    } else {
      expansionIcon = collapseIcon || contextIcons.defaultCollapseIcon;
    }
  }

  if (expandable) {
    displayIcon = contextIcons.defaultParentIcon;
  } else {
    displayIcon = endIcon || contextIcons.defaultEndIcon;
  }

  React.useEffect(() => {
    // On the first render a node's index will be -1. We want to wait for the real index.
    if (registerNode && unregisterNode && index !== -1) {
      registerNode({
        id: nodeId,
        idAttribute: id,
        index,
        parentId,
        expandable,
        disabled: disabledProp,
      });

      return () => {
        unregisterNode(nodeId);
      };
    }

    return undefined;
  }, [registerNode, unregisterNode, parentId, index, nodeId, expandable, disabledProp, id]);

  React.useEffect(() => {
    if (mapFirstChar && unMapFirstChar && label) {
      mapFirstChar(nodeId, contentRef.current.textContent.substring(0, 1).toLowerCase());

      return () => {
        unMapFirstChar(nodeId);
      };
    }
    return undefined;
  }, [mapFirstChar, unMapFirstChar, nodeId, label]);

  let ariaSelected;
  if (multiSelect) {
    ariaSelected = selected;
  } else if (selected) {
    /* single-selection trees unset aria-selected on un-selected items.
     *
     * If the tree does not support multiple selection, aria-selected
     * is set to true for the selected node and it is not present on any other node in the tree.
     * Source: https://www.w3.org/T
...[2752 characters omitted]...
end node.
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
   * @ignore
   */
  id: PropTypes.string,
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
   * This prop isn't supported.
   * Use the `onNodeFocus` callback on the tree if you need to monitor a node's focus.
   */
  onFocus: unsupportedProp,
  /**
   * @ignore
   */
  onMouseDown: PropTypes.func,
  /**
   * The component used for the transition.
   * [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component.
   * @default Collapse
   */
  TransitionComponent: PropTypes.elementType,
  /**
   * Props applied to the transition element.
   * By default, the element is based on this [`Transition`](http://reactcommunity.org/react-transition-group/transition) component.
   */
  TransitionProps: PropTypes.object,
};

export default withStyles(styles, { name: 'MuiTreeItem' })(TreeItem);
import * as React from 'react';
import clsx from 'clsx';
import PropTypes from 'prop-types';
import useTreeItem from './useTreeItem';

/**
 * @ignore - internal component.
 */
const TreeItemContent = React.forwardRef(function TreeItemContent(props, ref) {
  const {
    classes,
    displayIcon,
    expansionIcon,
    icon: iconProp,
    label,
    nodeId,
    onClick,
    onMouseDown,
    ...other
  } = props;

  const {
    disabled,
    expanded,
    selected,
    focused,
    handleExpansion,
    handleSelection,
    preventSelection,
  } = useTreeItem(nodeId);

  const icon = iconProp || expansionIcon || displayIcon;

  const handleMouseDown = (event) => {
    preventSelection(event);

    if (onMouseDown) {
      onMouseDown(event);
    }
  };

  const handleClick = (event) => {
    handleExpansion(event);
    handleSelection(event);

    if (onClick) {
      onClick(event);
    }
  };

  return (
    /* eslint-disable-next-line jsx-a11y/click-events-have-key-events,jsx-a11y/no-static-element-interactions -- Key event is handled by the TreeView */
    <div
      className={clsx(classes.root, {
        [classes.expanded]: expanded,
        [classes.selected]: selected,
        [classes.focused]: focused,
        [classes.disabled]: disabled,
      })}
      onClick={handleClick}
      onMouseDown={handleMouseDown}
      ref={ref}
      {...other}
    >
      <div className={classes.iconContainer}>{icon}</div>
      <div className={classes.label}>{label}</div>
    </div>
  );
});

TreeItemContent.propTypes = {
  // ----------------------------- Warning --------------------------------
  // | These PropTypes are generated from the TypeScript type definitions |
  // |     To update them edit the d.ts file and run "yarn proptypes"     |
  // ----------------------------------------------------------------------
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css) below for more details.
   */
  classes: PropTypes.object,
  /**
   * The icon to display next to the tree node's label. Either a parent or end icon.
   */
  displayIcon: PropTypes.node,
  /**
   * The icon to display next to the tree node's label. Either an expansion or collapse icon.
   */
  expansionIcon: PropTypes.node,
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
  onMouseDown: PropTypes.func,
};

export default TreeItemContent;
import * as React from 'react';
import TreeViewContext from '../TreeView/TreeViewContext';

export default function useTreeItem(nodeId) {
  const {
    focus,
    isExpanded,
    isExpandable,
    isFocused,
    isDisabled,
    isSelected,
    multiSelect,
    selectNode,
    selectRange,
    toggleExpansion,
  } = React.useContext(TreeViewContext);

  const expandable = isExpandable ? isExpandable(nodeId) : false;
  const expanded = isExpanded ? isExpanded(nodeId) : false;
  const focused = isFocused ? isFocused(nodeId) : false;
  const disabled = isDisabled ? isDisabled(nodeId) : false;
  const selected = isSelected ? isSelected(nodeId) : false;

  const handleExpansion = (event) => {
    if (!disabled) {
      if (!focused) {
        focus(event, nodeId);
      }

      const multiple = multiSelect && (event.shiftKey || event.ctrlKey || event.metaKey);

      // If already expanded and trying to toggle selection don't close
      if (expandable && !(multiple && isExpanded(nodeId))) {
        toggleExpansion(event, nodeId);
      }
    }
  };

  const handleSelection = (event) => {
    if (!disabled) {
      if (!focused) {
        focus(event, nodeId);
      }

      const multiple = multiSelect && (event.shiftKey || event.ctrlKey || event.metaKey);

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
  };

  const preventSelection = (event) => {
    if (event.shiftKey || event.ctrlKey || event.metaKey || disabled) {
      // Prevent text selection
      event.preventDefault();
    }
  };

  return {
    disabled,
    expanded,
    selected,
    focused,
    handleExpansion,
    handleSelection,
    preventSelection,
  };
}
packages/material-ui-lab/src/ClockPicker/ClockNumber.tsx:113:      ref.current.focus();
packages/material-ui-lab/src/internal/pickers/PickersPopper.tsx:98:      lastFocusedElementRef.current.focus();
packages/material-ui-lab/src/PickersDay/PickersDay.tsx:178:      ref.current.focus();
packages/material-ui-lab/src/DateRangePicker/DateRangePickerInput.tsx:100:      startRef.current?.focus();
packages/material-ui-lab/src/DateRangePicker/DateRangePickerInput.tsx:102:      endRef.current?.focus();
packages/material-ui-lab/src/YearPicker/PickersYear.tsx:84:        ref.current.focus();
packages/material-ui-lab/src/TreeItem/TreeItem.js:226:      ownerDocument(event.target).getElementById(treeId).focus();
packages/material-ui-unstyled/src/SliderUnstyled/SliderUnstyled.js:105:    sliderRef.current.querySelector(`[role="slider"][data-index="${activeIndex}"]`).focus();
packages/material-ui/src/InputBase/InputBase.js:353:      inputRef.current.focus();
packages/material-ui/src/SpeedDial/SpeedDial.js:194:        actions.current[0].focus();
packages/material-ui/src/SpeedDial/SpeedDial.js:210:      actions.current[nextAction].focus();
packages/material-ui/src/ListItem/ListItem.js:137:        listItemRef.current.focus();
packages/material-ui/src/Unstable_TrapFocus/Unstable_TrapFocus.js:82:        rootRef.current.focus();
packages/material-ui/src/Unstable_TrapFocus/Unstable_TrapFocus.js:95:          nodeToRestore.current.focus();
packages/material-ui/src/Unstable_TrapFocus/Unstable_TrapFocus.js:147:        rootElement.focus();
packages/material-ui/src/Unstable_TrapFocus/Unstable_TrapFocus.js:164:          sentinelEnd.current.focus();
packages/material-ui/src/Unstable_TrapFocus/Unstable_TrapFocus.js:166:          sentinelStart.current.focus();
packages/material-ui/src/ButtonBase/ButtonBase.js:112:        buttonRef.current.focus();
packages/material-ui/src/useAutocomplete/useAutocomplete.js:235:      inputRef.current.focus();
packages/material-ui/src/useAutocomplete/useAutocomplete.js:237:      anchorEl.querySelector(`[data-tag-index="${tagToFocus}"]`).focus();
packages/material-ui/src/useAutocomplete/useAutocomplete.js:332:    // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
packages/material-ui/src/useAutocomplete/useAutocomplete.js:803:      inputRef.current.focus();
packages/material-ui/src/useAutocomplete/useAutocomplete.js:887:    inputRef.current.focus();
packages/material-ui/src/Breadcrumbs/Breadcrumbs.js:76:        focusable.focus();
packages/material-ui/src/Select/SelectInput.js:90:        displayRef.current.focus();
packages/material-ui/src/Select/SelectInput.js:100:      displayRef.current.focus();
packages/material-ui/src/Select/SelectInput.js:109:          displayRef.current.focus();
packages/material-ui/src/Select/SelectInput.js:142:    displayRef.current.focus();
packages/material-ui/src/MenuList/MenuList.js:82:      nextFocus.focus();
packages/material-ui/src/MenuList/MenuList.js:119:      listRef.current.focus();
packages/material-ui/src/Tabs/Tabs.js:492:      newFocusTarget.focus();
packages/material-ui/src/RadioGroup/RadioGroup.js:39:          input.focus();
8763de163 [core] Batch small changes (#23853)
15fe79153 [core] Batch small changes (#23327)
86c7577e9 [docs] Use present tense for bool prop descriptions (#23274)
ed7f9db95 [core] Batch small changes (#23116)
85c926817 [TreeView] Fix bundle size link and refactor array spreads (#22992)
661adf79d [CHANGELOG] Prepare v5.0.0-alpha.12 (#22977)
3d949c161 [TreeView] Improve customization of tree item (#22846)
b3cd80d65 [theme] Rename fade to alpha (#22834)
4f21dfc2d [core] Replace ChangeEvent<{}> with SyntheticEvent (#22716)
d9ca53dcd [docs] Include default values in IntelliSense (#22447)
afac5cd04 [docs] Add IntelliSense for each class in the `classes` prop (#22312)
49949e692 [core] Add useEnhancedEffect module (#22317)
8ba0e5142 [core] Batch small changes (#22183)
d551e6eba [TreeView] Simplify focus logic (#22098)
1f29eb254 [test] Update react next patch (#22093)
4723cf33a [TreeView] Test selection behavior (#21901)
08d7334ea [TreeView] Add disabled prop (#20133)
41e81f229 [docs] Improve transition props API descriptions  (#21952)
512686403 [TreeView] Test current behavior of active item removal (#21720)
f716030ca [core] Batch small changes (#21928)

~~~

#### 3. bash

~~~
cd /testbed; grep -n "\"test\|\"typescript" package.json; grep -n "describe(\|it(\|focus()" packages/material-ui-lab/src/TreeView/TreeView.test.js packages/material-ui-lab/src/TreeItem/TreeItem.test.js; sed -n 1,140p packages/material-ui-lab/src/TreeView/TreeView.test.js; sed -n 1,60p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; ls test test/e2e test/regressions 2>/dev/null; grep -rln "TreeView" test docs/src/pages --include=*.js --include=*.tsx --include=*.md
~~~

**Result 3**

~~~
exit code 0, 0.4s
41:    "test": "yarn lint && yarn typescript && yarn test:coverage",
42:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=text mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
43:    "test:coverage:ci": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=lcov mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
44:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc --reporter=html mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
45:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
46:    "test:regressions": "cross-env NODE_ENV=production yarn test:regressions:build && concurrently --success first --kill-others \"yarn test:regressions:run\" \"yarn test:regressions:server\"",
47:    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
48:    "test:regressions:dev": "concurrently \"yarn test:regressions:build --watch\" \"yarn test:regressions:server\"",
49:    "test:regressions:run": "mocha --config test/regressions/.mocharc.js --delay 'test/regressions/**/*.test.js'",
50:    "test:regressions:server": "serve test/regressions",
51:    "test:umd": "node packages/material-ui/test/umd/run.js",
52:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.{js,ts,tsx}' 'docs/**/*.test.{js,ts,tsx}' 'scripts/**/*.test.{js,ts,tsx}' 'test/utils/**/*.test.{js,ts,tsx}'",
53:    "test:watch": "yarn test:unit --watch",
54:    "test:argos": "node ./scripts/pushArgos.js",
55:    "typescript": "lerna run --no-bail --parallel typescript"
165:    "typescript": "^4.1.2",
packages/material-ui-lab/src/TreeView/TreeView.test.js:18:describe('<TreeView />', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:35:  describe('warnings', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:36:    it('should warn when switching from controlled to uncontrolled of the expanded prop', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:50:    it('should warn when switching from controlled to uncontrolled of the selected prop', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:64:    it('should not crash when shift clicking a clean tree', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:75:    it('should not crash on keydown on an empty tree', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:79:        screen.getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:85:    it('should not crash when unmounting with duplicate ids', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:120:  it('should call onKeyDown when a key is pressed', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:129:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:139:  it('should call onFocus when tree is focused', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:148:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:154:  it('should call onBlur when tree is blurred', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:163:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:170:  it('should be able to be controlled with the expanded prop', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:191:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:205:  it('should be able to be controlled with the selected prop and singleSelect', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:235:  it('should be able to be controlled with the selected prop and multiSelect', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:265:  it('should not error when component state changes', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:288:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:306:  it('should support conditional rendered tree items', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:327:  it('should work in a portal', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:340:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:355:  describe('onNodeFocus', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:356:    it('should be called when node is focused', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:366:        getByRole('tree').focus();
packages/material-ui-lab/src/TreeView/TreeView.test.js:374:  describe('onNodeToggle', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:375:    it('should be called when a parent node label is clicked', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:392:    it('should be called when a parent node icon is clicked', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:410:  describe('Accessibility', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:411:    it('(TreeView) should have the role `tree`', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:417:    it('(TreeView) should have the attribute `aria-multiselectable=false if using single select`', () => {
packages/material-ui-lab/src/TreeView/TreeView.test.js:423:    it('(TreeView) should have the attribute `aria-multiselectable=true if using multi select`', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:18:describe('<TreeItem />', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:35:  describe('warnings', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:40:    it('should warn if an onFocus callback is supplied', () => {
packages/ma
...[19409 characters omitted]...
t.js:2054:            getByTestId('one').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2059:        it('should prevent focus by type-ahead', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2068:            getByRole('tree').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2075:        it('should be skipped on navigation with arrow keys', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2085:            getByRole('tree').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2094:        it('should not be focused on tree focus', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2103:            getByRole('tree').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2111:    describe('expansion', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2112:      describe('`disabledItemsFocusable=true`', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2113:        it('should prevent expansion on enter', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2124:            getByTestId('two').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2132:        it('should prevent expansion on right arrow', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2143:            getByTestId('two').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2151:        it('should prevent collapse on left arrow', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2162:            getByTestId('two').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2171:      it('should prevent expansion on click', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2185:    describe('event bindings', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2186:      it('should not prevent onClick being fired', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2201:    it('should disable child items when parent item is disabled', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2217:  describe('content customisation', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2218:    it('should allow a custom ContentComponent', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2226:    it('should allow props to be passed to a custom ContentComponent', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2239:  it('should be able to type in an child input', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2264:  it('should not focus steal', () => {
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2288:      getByRole('tree').focus();
packages/material-ui-lab/src/TreeItem/TreeItem.test.js:2294:      getByRole('button').focus();
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import {
  act,
  createClientRender,
  ErrorBoundary,
  fireEvent,
  screen,
  describeConformance,
  getClasses,
  createMount,
} from 'test/utils';
import Portal from '@material-ui/core/Portal';
import TreeView from './TreeView';
import TreeItem from '../TreeItem';

describe('<TreeView />', () => {
  let classes;
  const mount = createMount({ strict: true });
  const render = createClientRender();

  before(() => {
    classes = getClasses(<TreeView />);
  });

  describeConformance(<TreeView />, () => ({
    classes,
    inheritComponent: 'ul',
    mount,
    refInstanceof: window.HTMLUListElement,
    skip: ['componentProp'],
  }));

  describe('warnings', () => {
    it('should warn when switching from controlled to uncontrolled of the expanded prop', () => {
      const { setProps } = render(
        <TreeView expanded={[]}>
          <TreeItem nodeId="1" label="one" />
        </TreeView>,
      );

      expect(() => {
        setProps({ expanded: undefined });
      }).toErrorDev(
        'Material-UI: A component is changing the controlled expanded state of TreeView to be uncontrolled.',
      );
    });

    it('should warn when switching from controlled to uncontrolled of the selected prop', () => {
      const { setProps } = render(
        <TreeView selected={[]}>
          <TreeItem nodeId="1" label="one" />
        </TreeView>,
      );

      expect(() => {
        setProps({ selected: undefined });
      }).toErrorDev(
        'Material-UI: A component is changing the controlled selected state of TreeView to be uncontrolled.',
      );
    });

    it('should not crash when shift clicking a clean tree', () => {
      render(
        <TreeView multiSelect>
          <TreeItem nodeId="one" label="one" />
          <TreeItem nodeId="two" label="two" />
        </TreeView>,
      );

      fireEvent.click(screen.getByText('one'), { shiftKey: true });
    });

    it('should not crash on keydown on an empty tree', () => {
      render(<TreeView />);

      act(() => {
        screen.getByRole('tree').focus();
      });

      fireEvent.keyDown(screen.getByRole('tree'), { key: ' ' });
    });

    it('should not crash when unmounting with duplicate ids', () => {
      const CustomTreeItem = () => {
        return <TreeItem nodeId="iojerogj" />;
      };
      function App() {
        const [isVisible, hideTreeView] = React.useReducer(() => false, true);

        return (
          <React.Fragment>
            <button onClick={hideTreeView} type="button">
              Toggle
            </button>
            {isVisible && (
              <TreeView>
                <TreeItem nodeId="a" label="b">
                  <CustomTreeItem nodeId="a" />
                </TreeItem>
              </TreeView>
            )}
          </React.Fragment>
        );
      }
      const errorRef = React.createRef();
      render(
        <ErrorBoundary ref={errorRef}>
          <App />
        </ErrorBoundary>,
      );

      expect(() => {
        screen.getByRole('button').click();
      }).not.toErrorDev();
    });
  });

  it('should call onKeyDown when a key is pressed', () => {
    const handleKeyDown = spy();

    const { getByRole } = render(
      <TreeView onKeyDown={handleKeyDown}>
        <TreeItem nodeId="test" label="test" data-testid="test" />
      </TreeView>,
    );
    act(() => {
      getByRole('tree').focus();
    });

    fireEvent.keyDown(getByRole('tree'), { key: 'Enter' });
    fireEvent.keyDown(getByRole('tree'), { key: 'A' });
    fireEvent.keyDown(getByRole('tree'), { key: ']' });

    expect(handleKeyDown.callCount).to.equal(3);
  });

  it('should call onFocus when tree is focused', () => {
    const handleFocus = spy();
import * as React from 'react';
import { expect } from 'chai';
import PropTypes from 'prop-types';
import { spy } from 'sinon';
import {
  getClasses,
  createMount,
  describeConformance,
  act,
  createEvent,
  createClientRender,
  fireEvent,
  screen,
} from 'test/utils';
import TreeItem from './TreeItem';
import TreeView from '../TreeView';

describe('<TreeItem />', () => {
  let classes;
  const mount = createMount({ strict: true });
  const render = createClientRender();

  before(() => {
    classes = getClasses(<TreeItem nodeId="one" label="one" />);
  });

  describeConformance(<TreeItem nodeId="one" label="one" />, () => ({
    classes,
    inheritComponent: 'li',
    mount,
    refInstanceof: window.HTMLLIElement,
    skip: ['componentProp'],
  }));

  describe('warnings', () => {
    beforeEach(() => {
      PropTypes.resetWarningCache();
    });

    it('should warn if an onFocus callback is supplied', () => {
      expect(() => {
        PropTypes.checkPropTypes(
          TreeItem.Naked.propTypes,
          { nodeId: 'one', onFocus: () => {} },
          'prop',
          'TreeItem',
        );
      }).toErrorDev('Failed prop type: The prop `onFocus` is not supported.');
    });

    it('should warn if an `ContentComponent` that does not hold a ref is used', () => {
      expect(() => {
        PropTypes.checkPropTypes(
          TreeItem.Naked.propTypes,
          { nodeId: 'one', ContentComponent: () => {} },
          'prop',
          'TreeItem',
        );
      }).toErrorDev('Expected an element type that can hold a ref.');
    });
test:
README.md
assets
cli.js
docs-regressions-before.png
docs-regressions-diff.png
karma.conf.js
karma.tests.js
regressions
tsconfig.json
utils
vrtest.config.js

test/regressions:
TestViewer.js
index.js
index.test.js
serve.json
template.html
tests
webpack.config.js
test/regressions/index.js
docs/src/pages/components/tree-view/RichObjectTreeView.js
docs/src/pages/components/tree-view/RichObjectTreeView.tsx
docs/src/pages/components/tree-view/MultiSelectTreeView.js
docs/src/pages/components/tree-view/DisabledTreeItems.tsx
docs/src/pages/components/tree-view/CustomizedTreeView.js
docs/src/pages/components/tree-view/BarTreeView.tsx
docs/src/pages/components/tree-view/tree-view-pt.md
docs/src/pages/components/tree-view/IconExpansionTreeView.tsx
docs/src/pages/components/tree-view/tree-view-es.md
docs/src/pages/components/tree-view/GmailTreeView.tsx
docs/src/pages/components/tree-view/FileSystemNavigator.js
docs/src/pages/components/tree-view/tree-view.md
docs/src/pages/components/tree-view/GmailTreeView.js
docs/src/pages/components/tree-view/CustomizedTreeView.tsx
docs/src/pages/components/tree-view/DisabledTreeItems.js
docs/src/pages/components/tree-view/tree-view-de.md
docs/src/pages/components/tree-view/ControlledTreeView.js
docs/src/pages/components/tree-view/FileSystemNavigator.tsx
docs/src/pages/components/tree-view/BarTreeView.js
docs/src/pages/components/tree-view/tree-view-zh.md
docs/src/pages/components/tree-view/MultiSelectTreeView.tsx
docs/src/pages/components/tree-view/tree-view-fr.md
docs/src/pages/components/tree-view/IconExpansionTreeView.js
docs/src/pages/components/tree-view/tree-view-ru.md
docs/src/pages/components/tree-view/ControlledTreeView.tsx
docs/src/pages/components/tree-view/tree-view-ja.md
docs/src/pages/customization/default-theme/DefaultTheme.js

~~~

#### 4. bash

~~~
cd /testbed; sed -n 195,295p packages/material-ui-lab/src/TreeItem/TreeItem.js; grep -n "const focus\b\|const focus =" -A22 packages/material-ui-lab/src/TreeView/TreeView.js; git show d551e6eba --stat; git show d551e6eba -- packages/material-ui-lab/src/TreeItem/TreeItem.js packages/material-ui-lab/src/TreeView/TreeView.js | head -400
~~~

**Result 4**

~~~
exit code 0, 0.3s

    return undefined;
  }, [registerNode, unregisterNode, parentId, index, nodeId, expandable, disabledProp, id]);

  React.useEffect(() => {
    if (mapFirstChar && unMapFirstChar && label) {
      mapFirstChar(nodeId, contentRef.current.textContent.substring(0, 1).toLowerCase());

      return () => {
        unMapFirstChar(nodeId);
      };
    }
    return undefined;
  }, [mapFirstChar, unMapFirstChar, nodeId, label]);

  let ariaSelected;
  if (multiSelect) {
    ariaSelected = selected;
  } else if (selected) {
    /* single-selection trees unset aria-selected on un-selected items.
     *
     * If the tree does not support multiple selection, aria-selected
     * is set to true for the selected node and it is not present on any other node in the tree.
     * Source: https://www.w3.org/TR/wai-aria-practices/#TreeView
     */
    ariaSelected = true;
  }

  function handleFocus(event) {
    // DOM focus stays on the tree which manages focus with aria-activedescendant
    if (event.target === event.currentTarget) {
      ownerDocument(event.target).getElementById(treeId).focus();
    }

    const unfocusable = !disabledItemsFocusable && disabled;
    if (!focused && event.currentTarget === event.target && !unfocusable) {
      focus(event, nodeId);
    }
  }

  return (
    <li
      className={clsx(classes.root, className)}
      role="treeitem"
      aria-expanded={expandable ? expanded : null}
      aria-selected={ariaSelected}
      aria-disabled={disabled || null}
      ref={handleRef}
      id={id}
      tabIndex={-1}
      {...other}
      onFocus={handleFocus}
    >
      <ContentComponent
        ref={contentRef}
        classes={{
          root: classes.content,
          expanded: classes.expanded,
          selected: classes.selected,
          focused: classes.focused,
          disabled: classes.disabled,
          iconContainer: classes.iconContainer,
          label: classes.label,
        }}
        label={label}
        nodeId={nodeId}
        onClick={onClick}
        onMouseDown={onMouseDown}
        icon={icon}
        expansionIcon={expansionIcon}
        displayIcon={displayIcon}
        {...ContentProps}
      />
      {children && (
        <DescendantProvider id={nodeId}>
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
        </DescendantProvider>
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
306:  const focus = (event, id) => {
307-    if (id) {
308-      setFocusedNodeId(id);
309-
310-      if (onNodeFocus) {
311-        onNodeFocus(event, id);
312-      }
313-    }
314-  };
315-
316-  const focusNextNode = (event, id) => focus(event, getNextNode(id));
317-  const focusPreviousNode = (event, id) => focus(event, getPreviousNode(id));
318-  const focusFirstNode = (event) => focus(event, getFirstNode());
319-  const focusLastNode = (event) => focus(event, getLastNode());
320-
321-  const focusByFirstCharacter = (event, id, char) => {
322-    let start;
323-    let index;
324-    const lowercaseChar = char.toLowerCase();
325-
326-    const firstCharIds = [];
327-    const firstChars = [];
328-    // This really only works since the ids are strings
commit d551e6eba030de2566a4c0b9969bf4f2c7eccccb
Author: [author removed]
Date:   Fri Aug 7 20:13:44 2020 +0200

    [TreeView] Simplify focus logic (#22098)

 packages/material-ui-lab/src/TreeItem/TreeItem.js | 43 ++++++++---------------
 packages/material-ui-lab/src/TreeView/TreeView.js |  7 ++--
 2 files changed, 19 insertions(+), 31 deletions(-)
commit d551e6eba030de2566a4c0b9969bf4f2c7eccccb
Author: [author removed]
Date:   Fri Aug 7 20:13:44 2020 +0200

    [TreeView] Simplify focus logic (#22098)

diff --git a/packages/material-ui-lab/src/TreeItem/TreeItem.js b/packages/material-ui-lab/src/TreeItem/TreeItem.js
index e769f41c6..848ab0e32 100644
--- a/packages/material-ui-lab/src/TreeItem/TreeItem.js
+++ b/packages/material-ui-lab/src/TreeItem/TreeItem.js
@@ -140,16 +140,16 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     id = `${treeId}-${nodeId}`;
   }

-  const [nodeRef, setNodeRef] = React.useState(null);
+  const [treeitemElement, setTreeitemElement] = React.useState(null);
   const contentRef = React.useRef(null);
-  const handleRef = useForkRef(setNodeRef, ref);
+  const handleRef = useForkRef(setTreeitemElement, ref);

   const descendant = React.useMemo(
     () => ({
-      element: nodeRef,
+      element: treeitemElement,
       id: nodeId,
     }),
-    [nodeId, nodeRef],
+    [nodeId, treeitemElement],
   );

   const { index, parentId } = useDescendant(descendant);
@@ -263,33 +263,17 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     ariaSelected = true;
   }

-  React.useEffect(() => {
-    if (nodeRef && treeId) {
-      const handleFocusIn = (event) => {
-        event.preventDefault();
-        const tree = ownerDocument(nodeRef).getElementById(treeId);
-
-        // Some browsers don't focus the tree when using active-descendant.
-        // Probably can remove when we drop IE11 support.
-        if (ownerDocument(nodeRef).activeElement !== tree) {
-          tree.focus();
-        }
-
-        const unfocusable = !disabledItemsFocusable && disabled;
-        if (!focused && event.currentTarget === event.target && !unfocusable) {
-          focus(event, nodeId);
-        }
-      };
-
-      // Using focusin to avoid blurring the tree.
-      nodeRef.addEventListener('focusin', handleFocusIn);
+  function handleFocus(event) {
+    // DOM focus stays on the tree which manages focus with aria-activedescendant
+    if (event.target === event.currentTarget) {
+      ownerDocument(event.target).getElementById(treeId).focus();
+    }

-      return () => {
-        nodeRef.removeEventListener('focusin', handleFocusIn);
-      };
+    const unfocusable = !disabledItemsFocusable && disabled;
+    if (!focused && event.currentTarget === event.target && !unfocusable) {
+      focus(event, nodeId);
     }
-    return undefined;
-  }, [focus, focused, nodeId, nodeRef, treeId, disabledItemsFocusable, disabled]);
+  }

   return (
     <li
@@ -302,6 +286,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
       id={id}
       tabIndex={-1}
       {...other}
+      onFocus={handleFocus}
     >
       {/* Key event is handled by the TreeView */}
       {/* eslint-disable-next-line jsx-a11y/click-events-have-key-events,jsx-a11y/no-static-element-interactions */}
diff --git a/packages/material-ui-lab/src/TreeView/TreeView.js b/packages/material-ui-lab/src/TreeView/TreeView.js
index 4ff4a3bc9..e9b1841fe 100644
--- a/packages/material-ui-lab/src/TreeView/TreeView.js
+++ b/packages/material-ui-lab/src/TreeView/TreeView.js
@@ -737,8 +737,11 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
   };

   const handleFocus = (event) => {
-    const firstSelected = Array.isArray(selected) ? selected[0] : selected;
-    focus(event, firstSelected || getNavigableChildrenIds(null)[0]);
+    // if the event bubbled (which is React specific) we don't want to steal focus
+    if (event.target === event.currentTarget) {
+      const firstSelected = Array.isArray(selected) ? selected[0] : selected;
+      focus(event, firstSelected || getNavigableChildrenIds(null)[0]);
+    }

     if (onFocus) {
       onFocus(event);

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "preventScroll\|scrollIntoView" packages/*/src docs/src test --include=*.js --include=*.ts --include=*.tsx --include=*.md| head -20; grep -n "focus" packages/material-ui-lab/src/TreeItem/TreeItem.test.js | head -60; sed -n 2235,2310p packages/material-ui-lab/src/TreeItem/TreeItem.test.js; cat test/karma.tests.js; git log --oneline -5 -S"isJSDOM" ; grep -rn "jsdom" packages/material-ui/src/*/*.test.js | head -8; which chromium chrome google-chrome firefox; ls ~/.cache 2>/dev/null
~~~

#### 6. bash

~~~
cd /testbed; grep -rn "focus" docs/src/pages/components/tree-view/tree-view.md packages/material-ui-lab/src/TreeItem/*.d.ts docs/src/pages/components/tree-view/*.tsx; git diff package.json; cat .mocharc.js; NODE_ENV=test npx mocha 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | tail -30
~~~

**Result 5**

~~~
exit code 0, 5.9s
packages/material-ui/src/useAutocomplete/useAutocomplete.js:332:    // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
docs/src/modules/components/AppSearch.js:224:        // .scrollIntoView({ scrollMode: 'if-needed', block: 'nearest' });
docs/src/modules/components/AppNavDrawer.js:27:    if (!parent || !activeElement || !activeElement.scrollIntoView) {
docs/src/modules/components/AppNavDrawer.js:35:      activeElement.scrollIntoView();
docs/src/modules/components/AppNavDrawer.js:37:      document.body.scrollIntoView();
docs/src/pages/components/app-bar/BackToTop.tsx:51:      anchor.scrollIntoView({
docs/src/pages/components/app-bar/BackToTop.js:41:      anchor.scrollIntoView({
177:      getByRole('tree').focus();
319:    describe('when a tree receives focus', () => {
320:      it('should focus the first node if none of the nodes are selected before the tree receives focus', () => {
332:          getByRole('tree').focus();
338:      it('should focus the selected node if a node is selected before the tree receives focus', () => {
350:          getByRole('tree').focus();
356:      it('should work with programmatic focus', () => {
365:          getByRole('tree').focus();
371:          getByTestId('two').focus();
376:      it('should work when focused node is removed', () => {
400:          tree.focus();
421:        it('should open the node and not move the focus if focus is on a closed node', () => {
433:            getByRole('tree').focus();
441:        it('should move focus to the first child if focus is on an open node', () => {
453:            getByRole('tree').focus();
460:        it('should do nothing if focus is on an end node', () => {
471:            getByRole('tree').focus();
482:        it('should close the node if focus is on an open node', () => {
498:            screen.getByRole('tree').focus();
506:        it("should move focus to the node's parent node if focus is on a child node that is an end node", () => {
521:            screen.getByRole('tree').focus();
531:        it("should move focus to the node's parent node if focus is on a child node that is closed", () => {
547:            screen.getByTestId('two').focus();
558:        it('should do nothing if focus is on a root node that is closed', () => {
568:            getByRole('tree').focus();
576:        it('should do nothing if focus is on a root node that is an end node', () => {
584:            getByRole('tree').focus();
593:        it('moves focus to a sibling node', () => {
602:            getByRole('tree').focus();
609:        it('moves focus to a child node', () => {
621:            getByRole('tree').focus();
628:        it('moves focus to a child node works with a dynamic tree', () => {
662:            getByRole('tree').focus();
669:        it("moves focus to a parent's sibling", () => {
683:            getByRole('tree').focus();
695:        it('moves focus to a sibling node', () => {
705:            getByRole('tree').focus();
715:        it('moves focus to a parent', () => {
728:            getByRole('tree').focus();
738:        it("moves focus to a sibling's child", () => {
752:            getByRole('tree').focus();
764:        it('moves focus to the first node in the tree', () => {
776:            getByRole('tree').focus();
788:        it('moves focus to the last node in the tree without expanded items', () => {
799:            getByRole('tree').focus();
809:        it('moves focus to the last node in the tree with expanded items', () => {
824:            getByRole('tree').focus();
836:        it('moves focus to the next node with a name that starts with the typed character', () => {
847:            getByRole('tree').focus();
865:        it('moves focus to the next node with the same starting character', () => {
876:            getByRole('tree').focus();
894:        it('should not move focus when pressing a modifier key + letter', () => {
905:            getByRole('tree').focus();
946:              getByRole('tree').focus();
979:            getByRole('tree').focus();
1011:            getByRole('tree').focus();
1032:            getByRole('tree').focus();
1054:            getByRole('tree').focus();
1072:            getByRole('tree').focus();
1091:            getByRole('tree').focus();
      expect(container.textContent).to.equal('ABCDEF');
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

  it('should not focus steal', () => {
    let setActiveItemMounted;
    // a TreeItem whose mounted state we can control with `setActiveItemMounted`
    function ControlledTreeItem(props) {
      const [mounted, setMounted] = React.useState(true);
      setActiveItemMounted = setMounted;

      if (!mounted) {
        return null;
      }
      return <TreeItem {...props} />;
    }
    const { getByText, getByTestId, getByRole } = render(
      <React.Fragment>
        <button type="button">Some focusable element</button>
        <TreeView id="tree">
          <TreeItem nodeId="one" label="one" data-testid="one" />
          <ControlledTreeItem nodeId="two" label="two" data-testid="two" />
        </TreeView>
      </React.Fragment>,
    );

    fireEvent.click(getByText('two'));
    act(() => {
      getByRole('tree').focus();
    });

    expect(getByTestId('two')).toHaveVirtualFocus();

    act(() => {
      getByRole('button').focus();
    });

    expect(getByRole('button')).toHaveFocus();

    act(() => {
      setActiveItemMounted(false);
    });
    act(() => {
      setActiveItemMounted(true);
    });

    expect(getByRole('button')).toHaveFocus();
  });
});
import './utils/init';
import './utils/setupKarma';

const integrationContext = require.context(
  '../packages/material-ui/test/integration',
  true,
  /\.test\.(js|ts|tsx)$/,
);
integrationContext.keys().forEach(integrationContext);

const coreUnitContext = require.context(
  '../packages/material-ui/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
coreUnitContext.keys().forEach(coreUnitContext);

const labUnitContext = require.context(
  '../packages/material-ui-lab/src/',
  true,
  /\.test\.(js|ts|tsx)$/,
);
labUnitContext.keys().forEach(labUnitContext);
f076a4726 [test] Make sure system properties are in the same order when generating CSS (#23388)
a21fede39 Bump jsdom from 16.0.1 to 16.1.0 (#19533)
packages/material-ui/src/Autocomplete/Autocomplete.test.js:248:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:273:      if (!/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:484:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:485:        // Enable once https://github.com/jsdom/jsdom/issues/2898 is resolved
packages/material-ui/src/Autocomplete/Autocomplete.test.js:509:      if (/jsdom/.test(window.navigator.userAgent)) {
packages/material-ui/src/Autocomplete/Autocomplete.test.js:510:        // Enable once https://github.com/jsdom/jsdom/issues/2898 is resolved
packages/material-ui/src/Box/Box.test.js:33:    const isJSDOM = /jsdom/.test(window.navigator.userAgent);
packages/material-ui/src/Box/Box.test.js:84:    const isJSDOM = /jsdom/.test(window.navigator.userAgent);
/usr/bin/google-chrome
/usr/bin/firefox
ms-playwright
pip
pypoetry
rosetta
uv
yarn

~~~

**Result 6**

~~~
exit code 124 (went idle without ending and was stopped), 100.9s
docs/src/pages/components/tree-view/tree-view.md:85:- Arrow keys will not focus disabled items and, the next non-disabled item will be focused.
docs/src/pages/components/tree-view/tree-view.md:86:- Typing the first character of a disabled item's label will not focus the item.
docs/src/pages/components/tree-view/tree-view.md:90:- Programmatic focus will not focus disabled items.
docs/src/pages/components/tree-view/tree-view.md:94:- Arrow keys will focus disabled items.
docs/src/pages/components/tree-view/tree-view.md:95:- Typing the first character of a disabled item's label will focus the item.
docs/src/pages/components/tree-view/tree-view.md:99:- Programmatic focus will focus disabled items.
packages/material-ui-lab/src/TreeItem/TreeItem.d.ts:26:    /** Pseudo-class applied to the content element when focused. */
packages/material-ui-lab/src/TreeItem/TreeItem.d.ts:27:    focused?: string;
packages/material-ui-lab/src/TreeItem/TreeItem.d.ts:66:   * Use the `onNodeFocus` callback on the tree if you need to monitor a node's focus.
packages/material-ui-lab/src/TreeItem/TreeItemContent.d.ts:15:    /** Pseudo-class applied to the content element when focused. */
packages/material-ui-lab/src/TreeItem/TreeItemContent.d.ts:16:    focused: string;
packages/material-ui-lab/src/TreeItem/useTreeItem.d.ts:9:  focused: boolean;
docs/src/pages/components/tree-view/BarTreeView.tsx:27:      '&:hover, &$disabled, &$focused, &$selected, &$selected$focused, &$selected:hover': {
docs/src/pages/components/tree-view/BarTreeView.tsx:52:      '$root$focused &': {
docs/src/pages/components/tree-view/BarTreeView.tsx:53:        backgroundColor: theme.palette.action.focus,
docs/src/pages/components/tree-view/BarTreeView.tsx:74:      '$root$selected$focused &': {
docs/src/pages/components/tree-view/BarTreeView.tsx:77:          theme.palette.action.selectedOpacity + theme.palette.action.focusOpacity,
docs/src/pages/components/tree-view/BarTreeView.tsx:83:    focused: {},
docs/src/pages/components/tree-view/BarTreeView.tsx:107:    focused,
docs/src/pages/components/tree-view/BarTreeView.tsx:130:        [contentClasses.focused]: focused,
docs/src/pages/components/tree-view/DisabledTreeItems.tsx:25:  const [focusDisabledItems, setFocusDisabledItems] = React.useState(false);
docs/src/pages/components/tree-view/DisabledTreeItems.tsx:36:              checked={focusDisabledItems}
docs/src/pages/components/tree-view/DisabledTreeItems.tsx:38:              name="focusDisabledItems"
docs/src/pages/components/tree-view/DisabledTreeItems.tsx:48:        disabledItemsFocusable={focusDisabledItems}
docs/src/pages/components/tree-view/GmailTreeView.tsx:49:      '&$focused, &$selected, &$selected$focused': {
docs/src/pages/components/tree-view/GmailTreeView.tsx:62:    focused: {},
docs/src/pages/components/tree-view/GmailTreeView.tsx:115:        focused: classes.focused,
docs/src/pages/components/tree-view/IconExpansionTreeView.tsx:39:    focused,
docs/src/pages/components/tree-view/IconExpansionTreeView.tsx:69:        [classes.focused]: focused,
diff --git a/package.json b/package.json
index 231b67360..f9d634cf9 100644
--- a/package.json
+++ b/package.json
@@ -72,17 +72,20 @@
     "@testing-library/dom": "^7.22.1",
     "@testing-library/react": "^11.0.2",
     "@testing-library/react-hooks": "3.7.0",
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
     "@types/react": "^17.0.0",
-    "@types/sinon": "^9.0.0",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^9.0.11",
+    "@types/testing-library__react": "^10.2.0",
     "@types/webpack": "^4.41.22",
     "@types/yargs": "^15.0.5",
     "@typescript-eslint/eslint-plugin": "^3.9.1",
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
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․

  137 passing (3s)


[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

**Assistant**

~~~
I've found the cause: focusing an item hands DOM focus to the tree root with a plain `.focus()`, and the browser then scrolls the oversized root. I'll write the tests before changing the source.
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "      it('should work when focused node is removed', () => {",
 "new": "      it('should focus the tree with scroll prevented when an item receives focus', () => {\n        const { getByRole, getByTestId } = render(\n          <TreeView>\n            <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" />\n            <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\" />\n          </TreeView>,\n        );\n        const focus = spy(getByRole('tree'), 'focus');\n\n        act(() => {\n          getByTestId('two').focus();\n        });\n\n        expect(focus.calledOnceWithExactly({ preventScroll: true })).to.equal(true);\n        expect(getByRole('tree')).toHaveFocus();\n        expect(getByTestId('two')).toHaveVirtualFocus();\n      });\n\n      it('should focus the tree with scroll prevented when a nested item receives focus', () => {\n        const { getByRole, getByTestId } = render(\n          <TreeView defaultExpanded={['one']}>\n            <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\">\n              <TreeItem nodeId=\"two\" label=\"two\" data-testid=\"two\" />\n            </TreeItem>\n          </TreeView>,\n        );\n        const focus = spy(getByRole('tree'), 'focus');\n\n        act(() => {\n          getByTestId('two').focus();\n        });\n\n        expect(focus.calledOnceWithExactly({ preventScroll: true })).to.equal(true);\n        expect(getByTestId('two')).toHaveVirtualFocus();\n      });\n\n      it('should focus the tree with scroll prevented when a disabled item receives focus', () => {\n        const { getByRole, getByTestId } = render(\n          <TreeView>\n            <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" />\n            <TreeItem nodeId=\"two\" label=\"two\" disabled data-testid=\"two\" />\n          </TreeView>,\n        );\n        const focus = spy(getByRole('tree'), 'focus');\n\n        act(() => {\n          getByTestId('two').focus();\n        });\n\n        expect(focus.calledOnceWithExactly({ preventScroll: true })).to.equal(true);\n        expect(getByTestId('one')).toHaveVirtualFocus();\n      });\n\n      it('should not scroll when clicking an item of a tree larger than the window', function test() {\n        if (/jsdom/.test(window.navigator.userAgent)) {\n          // Needs layout\n          this.skip();\n        }\n        const { getByTestId } = render(\n          <TreeView style={{ height: window.innerHeight * 3 }}>\n            <TreeItem nodeId=\"one\" label=\"one\" data-testid=\"one\" style={{ marginTop: 200 }} />\n          </TreeView>,\n        );\n        window.scrollTo(0, 100);\n        const scrollTop = window.pageYOffset;\n        expect(scrollTop).to.be.greaterThan(0);\n\n        act(() => {\n          getByTestId('one').focus({ preventScroll: true });\n        });\n\n        expect(window.pageYOffset).to.equal(scrollTop);\n      });\n\n      it('should work when focused node is removed', () => {"
}
~~~

**Result 7**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui-lab/src/TreeItem/TreeItem.test.js 2>&1 | tail -60; find ~/.cache/ms-playwright -maxdepth 1; cat test/karma.conf.js | head -60
~~~

**Result 8**

~~~
exit code 0, 12.3s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db

Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․!!!,․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․

  112 passing (3s)
  1 pending
  3 failing

  1) <TreeItem />
       Accessibility
         when a tree receives focus
           should focus the tree with scroll prevented when an item receives focus:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/TreeItem/TreeItem.test.js:389:73)
      at processImmediate (node:internal/timers:466:21)

  2) <TreeItem />
       Accessibility
         when a tree receives focus
           should focus the tree with scroll prevented when a nested item receives focus:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/TreeItem/TreeItem.test.js:408:73)
      at processImmediate (node:internal/timers:466:21)

  3) <TreeItem />
       Accessibility
         when a tree receives focus
           should focus the tree with scroll prevented when a disabled item receives focus:

      AssertionError: expected false to equal true
      + expected - actual

      -false
      +true

      at Context.<anonymous> (packages/material-ui-lab/src/TreeItem/TreeItem.test.js:425:73)
      at processImmediate (node:internal/timers:466:21)



/root/.cache/ms-playwright
/root/.cache/ms-playwright/chromium-827102
/root/.cache/ms-playwright/webkit-1383
/root/.cache/ms-playwright/.links
/root/.cache/ms-playwright/firefox-1205
const playwright = require('playwright');
const webpack = require('webpack');

const browserStack = {
  username: process.env.BROWSERSTACK_USERNAME,
  accessKey: process.env.BROWSERSTACK_ACCESS_KEY,
  build: `material-ui-${new Date().toISOString()}`,
};

process.env.CHROME_BIN = playwright.chromium.executablePath();

// Karma configuration
module.exports = function setKarmaConfig(config) {
  const baseConfig = {
    basePath: '../',
    browsers: ['chromeHeadless'],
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
      {
        pattern: 'test/assets/*.png',
        watched: false,
        included: false,
        served: true,
      },
    ],
    plugins: ['karma-mocha', 'karma-chrome-launcher', 'karma-sourcemap-loader', 'karma-webpack'],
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
    proxies: {
      '/fake.png': '/base/test/assets/fake.png',
      '/fake2.png': '/base/test/assets/fake2.png',
    },
    reporters: ['dots'],
    webpack: {
      mode: 'development',
      devtool: 'inline-source-map',
      plugins: [
        new webpack.DefinePlugin({
          'process.env.NODE_ENV': JSON.stringify('test'),

~~~

**Assistant**

~~~
The three `preventScroll` tests fail for the issue's reason. The fourth needs real layout, so I'll run it in Chromium through karma before and after the fix.
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test timeout 280 npx karma start test/karma.conf.js --single-run -- --grep \"when a tree receives focus\" 2>&1 | tail -50 | cut -c1-400; git status --short",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 120.1s
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
................................................................................
...............
Chrome Headless 88.0.4324.0 (Linux x86_64) <TreeItem /> Accessibility when a tree receives focus should focus the tree with scroll prevented when an item receives focus FAILED
	AssertionError: expected false to equal true
	    at Context.<anonymous> (webpack:///packages/material-ui-lab/src/TreeItem/TreeItem.test.js:389:73 <- test/karma.tests.js:228827:16)
Chrome Headless 88.0.4324.0 (Linux x86_64) <TreeItem /> Accessibility when a tree receives focus should focus the tree with scroll prevented when a nested item receives focus FAILED
	AssertionError: expected false to equal true
	    at Context.<anonymous> (webpack:///packages/material-ui-lab/src/TreeItem/TreeItem.test.js:408:73 <- test/karma.tests.js:228852:16)
Chrome Headless 88.0.4324.0 (Linux x86_64) <TreeItem /> Accessibility when a tree receives focus should focus the tree with scroll prevented when a disabled item receives focus FAILED
	AssertionError: expected false to equal true
	    at Context.<anonymous> (webpack:///packages/material-ui-lab/src/TreeItem/TreeItem.test.js:425:73 <- test/karma.tests.js:228875:16)
Chrome Headless 88.0.4324.0 (Linux x86_64) <TreeItem /> Accessibility when a tree receives focus should not scroll when clicking an item of a tree larger than the window FAILED
	AssertionError: expected 200 to equal 100
	    at Context.test (webpack:///packages/material-ui-lab/src/TreeItem/TreeItem.test.js:447:39 <- test/karma.tests.js:228905:84)
................................................................................
......................................................
Chrome Headless 88.0.4324.0 (Linux x86_64): Executed 3033 of 3093 (4 FAILED) (skipped 60) (59.436 secs / 34.827 secs)
 M package.json
 M packages/material-ui-lab/src/TreeItem/TreeItem.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The bug reproduces in Chromium: the scroll position moves from 100 to 200 when an item takes focus. Now the fix.
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "      ownerDocument(event.target).getElementById(treeId).focus();",
 "new": "      // The tree can be larger than the viewport, focusing it must not scroll the item away.\n      ownerDocument(event.target).getElementById(treeId).focus({ preventScroll: true });"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; NODE_ENV=test npx mocha --exit 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | tail -12; npx eslint packages/material-ui-lab/src/TreeItem; npx prettier --check packages/material-ui-lab/src/TreeItem/*.js; NODE_ENV=test timeout 280 npx karma start test/karma.conf.js --single-run 2>&1 | grep -v '^\\.*$' | tail -20 | cut -c1-400; git status --short",
 "timeout_s": 340
}
~~~

**Result 11**

~~~
exit code 0, 202.9s
Why you should do it regularly:
https://github.com/browserslist/browserslist#browsers-data-updating
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․,․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  140 passing (5s)
  1 pending

(node:534) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/eslint-config-airbnb-typescript/package.json' of 'dist/eslint-config-airbnb-typescript.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
Checking formatting...
All matched files use Prettier code style!
[./packages/material-ui-lab/src/DatePicker/DatePickerKeyboard.test.tsx] 11.3 KiB {test/karma.tests} [optional] [built]
[./packages/material-ui-lab/src/DatePicker/DatePickerLocalization.test.tsx] 4.27 KiB {test/karma.tests} [optional] [built]
[./packages/material-ui-lab/src/DateRangePicker/DateRangePicker.test.tsx] 9.45 KiB {test/karma.tests} [optional] [built]
[./packages/material-ui/src sync recursive \.test\.(js|ts|tsx)$] ./packages/material-ui/src sync \.test\.(js|ts|tsx)$ 5.81 KiB {test/karma.tests} [built]
[./packages/material-ui/test/integration sync recursive \.test\.(js|ts|tsx)$] ./packages/material-ui/test/integration sync \.test\.(js|ts|tsx)$ 295 bytes {test/karma.tests} [built]
[./test/karma.tests.js] 529 bytes {test/karma.tests} [built]
[./test/utils/init.js] 691 bytes {test/karma.tests} [built]
[./test/utils/setupKarma.js] 1.25 KiB {test/karma.tests} [built]
    + 2398 hidden modules
WARNING in ./packages/material-ui/src/internal/svg-icons/index.test.js 25:27-62
Critical dependency: the request of a dependency is an expression
 @ ./packages/material-ui/src sync \.test\.(js|ts|tsx)$
 @ ./test/karma.tests.js
ℹ ｢wdm｣: Compiled with warnings.
23 12 2026 06:05:10.656:INFO [karma-server]: Karma v5.2.3 server started at http://localhost:9876/
23 12 2026 06:05:10.663:INFO [launcher]: Launching browsers chromeHeadless with concurrency unlimited
23 12 2026 06:05:10.680:INFO [launcher]: Starting browser ChromeHeadless
23 12 2026 06:05:14.841:INFO [Chrome Headless 88.0.4324.0 (Linux x86_64)]: Connected on socket ZcW6z-zZ60TCfs9GAAAA with id 15448208
Chrome Headless 88.0.4324.0 (Linux x86_64) WARN: 'including inaccessible elements by default'
Chrome Headless 88.0.4324.0 (Linux x86_64): Executed 3033 of 3093 (skipped 60) SUCCESS (50.897 secs / 29.023 secs)
 M package.json
 M packages/material-ui-lab/src/TreeItem/TreeItem.js
 M packages/material-ui-lab/src/TreeItem/TreeItem.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
I fixed the scroll jump: focusing a tree item no longer moves the page, so the first click should now toggle the item.

**Cause:** when an item gets focus on mouse down, `TreeItem` immediately passes focus to the tree's root element. If the tree is taller than the window, the browser then scrolls to bring the tree into view. The item moves out from under the pointer, so the click misses it. Items near the top and bottom are affected most, as the issue describes.

**Fix:** in `packages/material-ui-lab/src/TreeItem/TreeItem.js`, focus is now passed with `focus({ preventScroll: true })`. No props or types changed, so the `.d.ts` files stay as they were.

**Tests:** I added these to `TreeItem.test.js`:
- Top-level, nested and disabled items each hand focus to the tree without scrolling.
- A tree taller than the window keeps its scroll position when an item gets focus. This one only runs in a real browser.

All four failed before the fix; in Chromium the page jumped from 100px to 200px. They now pass, along with the existing TreeView and TreeItem tests and the full Chromium suite. The browser test focuses the item from code rather than with a real mouse click, so I haven't replayed the exact steps in the video.

**Limits:**
- IE 11 ignores `preventScroll`, so the jump will still happen there.
- Tabbing to the tree, or calling `focus()` on it directly, still scrolls as before.
~~~

Session completed.
