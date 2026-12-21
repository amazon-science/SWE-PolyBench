# SWE-material-ui-20232 Trajectory

---

**Exported:** 2026-12-10T05:11:22.876Z

---

## SWE Benchmark Metadata

- **instanceId:** mui__material-ui-20232
- **repo:** mui/material-ui
- **baseCommit:** 7e1da61f3a9c0bb2874ad3a12a7e70358b54e98e
- **taskIndex:** 27
- **status:** completed

---

## Execution Metrics
| Metric | Value |
|---|---:|
| Prompt tokens | 0 |
| Completion tokens | 0 |
| Total tokens | 405263 |
| Credits consumed | 0.233522 |
| Total execution time | 2m 32s |

---

## Complete Raw Conversation

# Chat Session Export

**Exported:** 2026-12-10T05:11:22.873Z

## 👤 **User**

The current working directory is already provisioned by the benchmark host at exactly the task base commit, with one reachable commit and no Git remotes. Work only in this isolated local source tree.

Do not add Git remotes, clone, fetch, or pull. Do not access GitHub, GitHub APIs, upstream pull requests, commits, patches, or issue solutions. Do not use curl/wget or web-search tools. The benchmark runtime blocks outbound tools and commands.

Do not read or update agent memory or consult Git commit history. Use git status and git diff only for the current working tree.

Fix the issue using only the problem statement and the isolated local source tree. Generate mui__material-ui-20232.patch from the git diff,verify that git diff mui__material-ui-20232.patch contains only implementation or production files and no test files or test artifacts and then place it at this exact path: /Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch.

Repository: mui/material-ui
Base Commit: 7e1da61f3a9c0bb2874ad3a12a7e70358b54e98e
Problem: [TreeItem] TreeItem hijacks focus when typing on an input box that updates it.
I am using a  to change the contents of a TreeView and a matching TreeItem is being focused when I backspace.

CodeSandbox: https://codesandbox.io/s/bold-hill-rw9y5

- [X] The issue is present in the latest release.
- [X] I have searched the [issues](https://github.com/mui-org/material-ui/issues) of this repository and believe that this is not a duplicate.

## Current Behavior 😯

The focus is lost from the text field and hijacked by the TreeItem

## Expected Behavior 🤔

The focus should remain on the TextField since the user never selected or focused on the TreeItem.

1. Go to the sandbox: https://codesandbox.io/s/bold-hill-rw9y5
2. Collapse and expand a category.
3. Click the TextField search box and type "bananas"
4. Start deleting and you'll notice you loose focus mid way before you clear the query.

## Context 🔦
I want to be able to filter out items from a tree view.

---

## 🤖 **Slingshot**

*10/12/2026, 10:38:52*

## Agent Execution Steps

1. **Tool call: register_tools**
Input:
```json
{
  "tool_names": [
    "get_workspace_files_list",
    "grep",
    "read_file",
    "edit_file",
    "run_terminal_command"
  ],
  "toolPurpose": "- I want to inspect the isolated task checkout, locate the TreeItem focus logic, implement the production-only fix, run relevant verification, and generate the requested patch."
}
```
Output:
```
Tools [get_workspace_files_list, grep, read_file, edit_file, run_terminal_command] are now registered and immediately available for usage.
```

2. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "pwd; /Users/mandixit5/.slingshot/bin/rtk ls -la",
      "cwd": "/",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to confirm the exact isolated task checkout path and inspect only its top-level files before locating the TreeItem implementation."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'pwd; /Users/mandixit5/.slingshot/bin/rtk ls -la'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
/Users/mandixit5/Documents/running-swe-polybench4
755  .agent/
755  .slingshot/
755  .vscode/
755  mui__material-ui-19794/
755  mui__material-ui-19849/
755  mui__material-ui-20232/
755  run1/
755  swe-results/
755  trajs/
644  .env  2.7K
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

3. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk ls -la",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    },
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect only the isolated mui__material-ui-20232 checkout and confirm its working tree is clean before making changes."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 2
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk ls -la'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
755  .circleci/
755  .codesandbox/
755  .dependabot/
755  .git/
755  .github/
755  docs/
755  examples/
755  framer/
755  modules/
755  packages/
755  scripts/
755  test/
644  .browserslistrc  66B
644  .codecov.yml  121B
644  .editorconfig  356B
644  .eslintignore  524B
644  .eslintrc.js  5.1K
644  .gitattributes  85B
644  .gitignore  472B
644  .mocharc.js  148B
644  .tidelift.yml  346B
644  .yarnrc  23B
644  CHANGELOG.md  523.6K
644  CODE_OF_CONDUCT.md  3.3K
644  CONTRIBUTING.md  12.0K
644  LICENSE  1.1K
644  README.md  6.9K
644  SECURITY.md  416B
644  azure-pipelines.yml  3.4K
644  babel.config.js  3.1K
644  crowdin.yml  593B
644  dangerfile.js  8.2K
644  docker-compose.yml  125B
644  lerna.json  127B
644  package.json  7.7K
644  prettier.config.js  86B
644  tsconfig.json  993B
644  tslint.json  418B
644  yarn.lock  718.1K
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

4. **Tool call: grep**
Input:
```json
{
  "pattern": "function TreeItem|const TreeItem|class TreeItem",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages",
  "glob": [
    "*.js",
    "*.ts",
    "*.tsx"
  ],
  "outputMode": "files",
  "headLimit": 100,
  "toolPurpose": "- I need to locate TreeItem implementation files strictly within the isolated mui__material-ui-20232 checkout."
}
```
Output:
```
{"success":true,"mode":"files","files":[{"file":"material-ui-lab/src/TreeItem/TreeItem.d.ts","size":1524,"mtime":1796879330424},{"file":"material-ui-lab/src/TreeItem/TreeItem.js","size":12080,"mtime":1796879330424}],"numFiles":2,"pagination":{"offset":0,"limit":100,"returned":2,"total":2,"hasMore":false}}
```

5. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeItem/TreeItem.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the TreeItem production implementation to identify why an unfocused item imperatively steals focus during updates."
}
```
Output:
```

File successfully read, file name TreeItem.js with file path: enc_file_88jgkl/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeItem/TreeItem.js

**File Read Information:**
- Lines read: 1 to 488 (488 lines)
- Total lines in file: 488
- Remaining lines: 0

Content:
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
    - 
      
        {icon}
        
          {label}

      {children && (
        
          {children}
        
      )}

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

```

6. **Tool call: grep**
Input:
```json
{
  "pattern": "focusedNodeId|focus =|const focus|setFocused",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView",
  "glob": [
    "*.js"
  ],
  "context": 4,
  "outputMode": "grouped",
  "headLimit": 300,
  "toolPurpose": "- I need to inspect TreeView's focus state management within the isolated checkout to determine the correct condition for imperative TreeItem focusing."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":8,"pagination":{"offset":0,"limit":300,"returned":8,"total":8,"hasMore":false},"matchesByFile":{"TreeView.js":[{"file":"TreeView.js","line":59,"content":"const [focused, setFocused] = React.useState(null);","contextBefore":[{"line":55,"content":"selected: selectedProp,"},{"line":56,"content":"...other"},{"line":57,"content":"} = props;"},{"line":58,"content":"const [tabbable, setTabbable] = React.useState(null);"}],"contextAfter":[{"line":60,"content":""},{"line":61,"content":"const nodeMap = React.useRef({});"},{"line":62,"content":"const firstCharMap = React.useRef({});"},{"line":63,"content":"const visibleNodes = React.useRef([]);"}],"matches":["setFocused"]},{"file":"TreeView.js","line":129,"content":"const focus = (id) => {","contextBefore":[{"line":125,"content":"/*"},{"line":126,"content":"* Focus Helpers"},{"line":127,"content":"*/"},{"line":128,"content":""}],"contextAfter":[{"line":130,"content":"if (id) {"},{"line":131,"content":"setTabbable(id);"}],"matches":["const focus"]},{"file":"TreeView.js","line":132,"content":"setFocused(id);","contextBefore":[{"line":130,"content":"if (id) {"},{"line":131,"content":"setTabbable(id);"}],"contextAfter":[{"line":133,"content":"}"},{"line":134,"content":"};"},{"line":135,"content":""}],"matches":["setFocused"]},{"file":"TreeView.js","line":136,"content":"const focusNextNode = (id) => focus(getNextNode(id));","contextBefore":[{"line":133,"content":"}"},{"line":134,"content":"};"},{"line":135,"content":""}],"matches":["const focus"]},{"file":"TreeView.js","line":137,"content":"const focusPreviousNode = (id) => focus(getPreviousNode(id));","matches":["const focus"]},{"file":"TreeView.js","line":138,"content":"const focusFirstNode = () => focus(getFirstNode());","matches":["const focus"]},{"file":"TreeView.js","line":139,"content":"const focusLastNode = () => focus(getLastNode());","contextAfter":[{"line":140,"content":""}],"matches":["const focus"]},{"file":"TreeView.js","line":141,"content":"const focusByFirstCharacter = (id, char) => {","contextBefore":[{"line":140,"content":""}],"contextAfter":[{"line":142,"content":"let start;"},{"line":143,"content":"let index;"},{"line":144,"content":"const lowercaseChar = char.toLowerCase();"},{"line":145,"content":""}],"matches":["const focus"]}]}}
```

7. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to read the complete TreeView focus implementation to understand lifecycle behavior and design a minimal production fix."
}
```
Output:
```

File successfully read, file name TreeView.js with file path: enc_file_88jgkl/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js

**File Read Information:**
- Lines read: 1 to 610 (610 lines)
- Total lines in file: 610
- Remaining lines: 0

Content:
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

  for (let i = 0; i  {
  for (let i = startIndex; i  (Array.isArray(expanded) ? expanded.indexOf(id) !== -1 : false),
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
    if (nodeIndex !== -1 && nodeIndex + 1  {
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
      diff = parent.children.filter((child) => !isExpanded(child));
    } else {
      const topLevelNodes = nodeMap.current[-1].children;
      diff = topLevelNodes.filter((node) => !isExpanded(node));
    }
    const newExpanded = [...expanded, ...diff];

    setExpandedState(newExpanded);

    if (onNodeToggle) {
      onNodeToggle(event, newExpanded);
    }
  };

  /*
   * Selection Helpers
   */

  const lastSelectedNode = React.useRef(null);
  const lastSelectionWasRange = React.useRef(false);
  const currentRangeSelection = React.useRef([]);

  const handleRangeArrowSelect = (event, nodes) => {
    let base = selected;
    const { start, next, current } = nodes;

    if (!next || !current) {
      return;
    }

    if (currentRangeSelection.current.indexOf(current) === -1) {
      currentRangeSelection.current = [];
    }

    if (lastSelectionWasRange.current) {
      if (currentRangeSelection.current.indexOf(next) !== -1) {
        base = base.filter((id) => id === start || id !== current);
        currentRangeSelection.current = currentRangeSelection.current.filter(
          (id) => id === start || id !== current,
        );
      } else {
        base.push(next);
        currentRangeSelection.current.push(next);
      }
    } else {
      base.push(next);
      currentRangeSelection.current.push(current, next);
    }

    if (onNodeSelect) {
      onNodeSelect(event, base);
    }

    setSelectedState(base);
  };

  const handleRangeSelect = (event, nodes) => {
    let base = selected;
    const { start, end } = nodes;
    // If last selection was a range selection ignore nodes that were selected.
    if (lastSelectionWasRange.current) {
      base = selected.filter((id) => currentRangeSelection.current.indexOf(id) === -1);
    }

    const range = getNodesInRange(start, end);
    currentRangeSelection.current = range;
    let newSelected = base.concat(range);
    newSelected = newSelected.filter((id, i) => newSelected.indexOf(id) === i);

    if (onNodeSelect) {
      onNodeSelect(event, newSelected);
    }

    setSelectedState(newSelected);
  };

  const handleMultipleSelect = (event, value) => {
    let newSelected = [];
    if (selected.indexOf(value) !== -1) {
      newSelected = selected.filter((id) => id !== value);
    } else {
      newSelected = [value, ...selected];
    }

    if (onNodeSelect) {
      onNodeSelect(event, newSelected);
    }

    setSelectedState(newSelected);
  };

  const handleSingleSelect = (event, value) => {
    const newSelected = multiSelect ? [value] : value;

    if (onNodeSelect) {
      onNodeSelect(event, newSelected);
    }

    setSelectedState(newSelected);
  };

  const selectNode = (event, id, multiple = false) => {
    if (id) {
      if (multiple) {
        handleMultipleSelect(event, id);
      } else {
        handleSingleSelect(event, id);
      }
      lastSelectedNode.current = id;
      lastSelectionWasRange.current = false;
      currentRangeSelection.current = [];
    }
  };

  const selectRange = (event, nodes, stacked = false) => {
    const { start = lastSelectedNode.current, end, current } = nodes;
    if (stacked) {
      handleRangeArrowSelect(event, { start, next: end, current });
    } else {
      handleRangeSelect(event, { start, end });
    }
    lastSelectionWasRange.current = true;
  };

  const rangeSelectToFirst = (event, id) => {
    if (!lastSelectedNode.current) {
      lastSelectedNode.current = id;
    }

    const start = lastSelectionWasRange.current ? lastSelectedNode.current : id;

    selectRange(event, {
      start,
      end: getFirstNode(),
    });
  };

  const rangeSelectToLast = (event, id) => {
    if (!lastSelectedNode.current) {
      lastSelectedNode.current = id;
    }

    const start = lastSelectionWasRange.current ? lastSelectedNode.current : id;

    selectRange(event, {
      start,
      end: getLastNode(),
    });
  };

  const selectNextNode = (event, id) =>
    selectRange(
      event,
      {
        end: getNextNode(id),
        current: id,
      },
      true,
    );

  const selectPreviousNode = (event, id) =>
    selectRange(
      event,
      {
        end: getPreviousNode(id),
        current: id,
      },
      true,
    );

  const selectAllNodes = (event) =>
    selectRange(event, { start: getFirstNode(), end: getLastNode() });

  /*
   * Mapping Helpers
   */

  const addNodeToNodeMap = (id, childrenIds) => {
    const currentMap = nodeMap.current[id];
    nodeMap.current[id] = { ...currentMap, children: childrenIds, id };

    childrenIds.forEach((childId) => {
      const currentChildMap = nodeMap.current[childId];
      nodeMap.current[childId] = { ...currentChildMap, parent: id, id: childId };
    });
  };

  const getNodesToRemove = React.useCallback((id) => {
    const map = nodeMap.current[id];
    const nodes = [];
    if (map) {
      nodes.push(id);
      if (map.children) {
        nodes.push(...map.children);
        map.children.forEach((node) => {
          nodes.push(...getNodesToRemove(node));
        });
      }
    }
    return nodes;
  }, []);

  const removeNodeFromNodeMap = React.useCallback(
    (id) => {
      const nodes = getNodesToRemove(id);
      const newMap = { ...nodeMap.current };

      nodes.forEach((node) => {
        const map = newMap[node];
        if (map) {
          if (map.parent) {
            const parentMap = newMap[map.parent];
            if (parentMap && parentMap.children) {
              const parentChildren = parentMap.children.filter((c) => c !== node);
              newMap[map.parent] = { ...parentMap, children: parentChildren };
            }
          }

          delete newMap[node];
        }
      });
      nodeMap.current = newMap;
    },
    [getNodesToRemove],
  );

  const mapFirstChar = (id, firstChar) => {
    firstCharMap.current[id] = firstChar;
  };

  const prevChildIds = React.useRef([]);
  const [childrenCalculated, setChildrenCalculated] = React.useState(false);
  React.useEffect(() => {
    const childIds = [];

    React.Children.forEach(children, (child) => {
      if (React.isValidElement(child) && child.props.nodeId) {
        childIds.push(child.props.nodeId);
      }
    });
    if (arrayDiff(prevChildIds.current, childIds)) {
      nodeMap.current[-1] = { parent: null, children: childIds };

      childIds.forEach((id, index) => {
        if (index === 0) {
          setTabbable(id);
        }
        nodeMap.current[id] = { parent: null };
      });
      visibleNodes.current = nodeMap.current[-1].children;
      prevChildIds.current = childIds;
      setChildrenCalculated(true);
    }
  }, [children]);

  React.useEffect(() => {
    const buildVisible = (nodes) => {
      let list = [];
      for (let i = 0; i 
      
        {children}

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
   * See [CSS API](#css) below for more details.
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
   */
  defaultSelected: PropTypes.oneOfType([PropTypes.arrayOf(PropTypes.string), PropTypes.string]),
  /**
   * If `true` selection is disabled.
   */
  disableSelection: PropTypes.bool,
  /**
   * Expanded node ids. (Controlled)
   */
  expanded: PropTypes.arrayOf(PropTypes.string),
  /**
   * If true `ctrl` and `shift` will trigger multiselect.
   */
  multiSelect: PropTypes.bool,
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

```

8. **Tool call: grep**
Input:
```json
{
  "pattern": "nodeRef.current.focus()",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
  "glob": [
    "*.js",
    "*.tsx"
  ],
  "context": 5,
  "outputMode": "grouped",
  "headLimit": 200,
  "toolPurpose": "- I need to compare existing focus-effect patterns in production code within the isolated checkout, without consulting history or external sources."
}
```
Output:
```
{"success":true,"mode":"content","numFiles":1,"numLines":1,"pagination":{"offset":0,"limit":200,"returned":1,"total":1,"hasMore":false},"matchesByFile":{"packages/material-ui-lab/src/TreeItem/TreeItem.js":[{"file":"packages/material-ui-lab/src/TreeItem/TreeItem.js","line":364,"content":"nodeRef.current.focus();","contextBefore":[{"line":359,"content":"}"},{"line":360,"content":"}, [mapFirstChar, nodeId, label]);"},{"line":361,"content":""},{"line":362,"content":"React.useEffect(() => {"},{"line":363,"content":"if (focused) {"}],"contextAfter":[{"line":365,"content":"}"},{"line":366,"content":"}, [focused]);"},{"line":367,"content":""},{"line":368,"content":"let ariaSelected;"},{"line":369,"content":"if (multiSelect) {"}],"matches":["nodeRef.current.focus"]}]}}
```

9. **Tool call: grep**
Input:
```json
{
  "pattern": "describe.*Tree|focus|blur",
  "searchPath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView",
  "glob": [
    "*.test.js",
    "*.spec.js"
  ],
  "outputMode": "files",
  "headLimit": 50,
  "toolPurpose": "- I need to locate existing TreeView tests in the isolated checkout to understand expected focus semantics and identify a suitable verification command, without modifying tests."
}
```
Output:
```
{"success":true,"mode":"files","files":[{"file":"TreeView.test.js","size":8166,"mtime":1796879330425}],"numFiles":1,"pagination":{"offset":0,"limit":50,"returned":1,"total":1,"hasMore":false}}
```

10. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.test.js",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to review the existing TreeView tests only for behavioral expectations and available test patterns before implementing the production-only fix."
}
```
Output:
```

File successfully read, file name TreeView.test.js with file path: enc_file_88jgkl/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.test.js

**File Read Information:**
- Lines read: 1 to 237 (237 lines)
- Total lines in file: 237
- Remaining lines: 0

Content:
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createClientRender, fireEvent } from 'test/utils/createClientRender';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import TreeView from './TreeView';
import TreeItem from '../TreeItem';

describe('', () => {
  let classes;
  let mount;
  // StrictModeViolation: test uses TreeItem
  const render = createClientRender({ strict: false });

  before(() => {
    mount = createMount({ strict: true });
    classes = getClasses();
  });

  describeConformance(, () => ({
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

        ,
      );

      setProps({ expanded: undefined });
      expect(consoleErrorMock.messages()[0]).to.include(
        'A component is changing a controlled TreeView to be uncontrolled',
      );
    });

    it('should warn when switching from controlled to uncontrolled of the selected prop', () => {
      const { setProps } = render(

        ,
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

      );
    }

    const { getByTestId, getByText } = render();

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

      );
    }

    const { getByTestId, getByText } = render();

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

      );
    }

    const { getByTestId, getByText } = render();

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
        
           {
              setState(Math.random);
            }}
          >

      );
    }

    const { getByText, getByTestId } = render();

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
        
           setState(true)}>
            Hide
          
          {!hide && }
        
      );
    }

    const { getByText, queryByText } = render();

    expect(getByText('test')).to.not.be.null;
    fireEvent.click(getByText('Hide'));
    expect(queryByText('test')).to.be.null;
  });

  describe('onNodeToggle', () => {
    it('should be called when a parent node is clicked', () => {
      const handleNodeToggle = spy();

      const { getByText } = render(

        ,
      );

      fireEvent.click(getByText('outer'));

      expect(handleNodeToggle.callCount).to.equal(1);
      expect(handleNodeToggle.args[0][1]).to.deep.equal(['1']);
    });
  });

  describe('Accessibility', () => {
    it('(TreeView) should have the role `tree`', () => {
      const { getByRole } = render();

      expect(getByRole('tree')).to.be.ok;
    });

    it('(TreeView) should have the attribute `aria-multiselectable=false if using single select`', () => {
      const { getByRole } = render();

      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'false');
    });

    it('(TreeView) should have the attribute `aria-multiselectable=true if using multi select`', () => {
      const { getByRole } = render();

      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'true');
    });
  });
});

```

11. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js",
      "originalContent": "const TreeView = React.forwardRef(function TreeView(props, ref) {\n  const {\n    children,\n    classes,\n    className,\n    defaultCollapseIcon,\n    defaultEndIcon,\n    defaultExpanded = defaultExpandedDefault,\n    defaultExpandIcon,\n    defaultParentIcon,\n    defaultSelected = defaultSelectedDefault,\n    disableSelection = false,\n    multiSelect = false,\n    expanded: expandedProp,\n    onNodeSelect,\n    onNodeToggle,\n    selected: selectedProp,\n    ...other\n  } = props;\n  const [tabbable, setTabbable] = React.useState(null);\n  const [focused, setFocused] = React.useState(null);\n\n  const nodeMap = React.useRef({});\n  const firstCharMap = React.useRef({});\n  const visibleNodes = React.useRef([]);",
      "newContent": "const TreeView = React.forwardRef(function TreeView(props, ref) {\n  const {\n    children,\n    classes,\n    className,\n    defaultCollapseIcon,\n    defaultEndIcon,\n    defaultExpanded = defaultExpandedDefault,\n    defaultExpandIcon,\n    defaultParentIcon,\n    defaultSelected = defaultSelectedDefault,\n    disableSelection = false,\n    multiSelect = false,\n    expanded: expandedProp,\n    onBlur,\n    onNodeSelect,\n    onNodeToggle,\n    selected: selectedProp,\n    ...other\n  } = props;\n  const [tabbable, setTabbable] = React.useState(null);\n  const [focused, setFocused] = React.useState(null);\n\n  const nodeMap = React.useRef({});\n  const firstCharMap = React.useRef({});\n  const visibleNodes = React.useRef([]);"
    },
    {
      "filePath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js",
      "originalContent": "  React.useEffect(() => {\n    const buildVisible = (nodes) => {\n      let list = [];\n      for (let i = 0; i  {\n    const buildVisible = (nodes) => {\n      let list = [];\n      for (let i = 0; i  {\n    if (!event.currentTarget.contains(event.relatedTarget)) {\n      setFocused(null);\n    }\n\n    if (onBlur) {\n      onBlur(event);\n    }\n  };\n\n  return (\n    \n      \n        {children}\n      
\n    \n  );\n});",
      "newContent": "      }}\n    >\n      \n        {children}\n      
\n    \n  );\n});"
    }
  ],
  "toolPurpose": "- I want to update TreeView so leaving the tree clears its logical focused item while preserving internal focus movement and forwarding the consumer's onBlur handler, preventing remounted TreeItems from stealing focus.",
  "references": {
    "hasJiraContext": false,
    "hasFigmaContext": false
  }
}
```
Output:
```
{"results":[{"status":"success","message":"Successfully replaced content in file Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","filePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js"},{"status":"success","message":"Successfully replaced content in file Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","filePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js"},{"status":"success","message":"Successfully replaced content in file Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","updatedFilePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js","filePath":"/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/packages/material-ui-lab/src/TreeView/TreeView.js"}]}
```

12. **Tool call: read_file**
Input:
```json
{
  "fileNames": [
    {
      "fileName": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/package.json",
      "startLine": 1
    }
  ],
  "toolPurpose": "- I want to inspect the repository's available scripts within the isolated checkout so I can run the narrowest relevant tests and lint checks."
}
```
Output:
```

File successfully read, file name package.json with file path: enc_file_88jgkl/Documents/running-swe-polybench4/mui__material-ui-20232/package.json

**File Read Information:**
- Lines read: 1 to 186 (186 lines)
- Total lines in file: 186
- Remaining lines: 0

Content:
{
  "version": "4.9.6",
  "private": true,
  "scripts": {
    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
    "deduplicate": "node scripts/deduplicate.js",
    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN",
    "build:codesandbox": "lerna run --parallel --scope \"@material-ui/*\" build",
    "docs:api": "rimraf ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api-docs",
    "docs:build": "yarn workspace docs build",
    "docs:build-sw": "yarn workspace docs build-sw",
    "docs:build-color-preview": "babel-node scripts/buildColorTypes",
    "docs:deploy": "yarn workspace docs deploy",
    "docs:dev": "yarn workspace docs dev",
    "docs:export": "yarn workspace docs export",
    "docs:icons": "yarn workspace docs icons",
    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
    "docs:start": "yarn workspace docs start",
    "docs:i18n": "cross-env BABEL_ENV=test babel-node ./docs/scripts/i18n.js",
    "docs:typescript": "yarn workspace docs typescript:transpile:dev",
    "docs:typescript:check": "yarn workspace docs typescript",
    "docs:typescript:formatted": "yarn workspace docs typescript:transpile",
    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
    "framer:build": "yarn workspace framer build",
    "jsonlint": "node scripts/jsonlint.js",
    "lint": "eslint . --cache --report-unused-disable-directives",
    "lint:ci": "eslint . --report-unused-disable-directives",
    "lint:fix": "eslint . --cache --fix",
    "prettier": "node ./scripts/prettier.js",
    "prettier:all": "node ./scripts/prettier.js write",
    "size:snapshot": "node scripts/sizeSnapshot/create",
    "size:why": "size-limit --why packages/material-ui/build/index.js",
    "start": "yarn docs:dev",
    "test": "yarn lint && yarn typescript && yarn test:coverage",
    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/**/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js",
    "test:regressions": "yarn test:regressions:build && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
    "test:regressions:build": "webpack --config test/regressions/webpack.config.js",
    "test:umd": "node packages/material-ui/test/umd/run.js",
    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' 'scripts/**/*.test.js' --exclude '**/node_modules/**'",
    "test:watch": "yarn test:unit --watch",
    "typescript": "lerna run typescript --parallel"
  },
  "devDependencies": {
    "@babel/cli": "^7.8.4",
    "@babel/core": "^7.9.0",
    "@babel/node": "^7.8.7",
    "@babel/plugin-proposal-class-properties": "^7.8.3",
    "@babel/plugin-proposal-object-rest-spread": "^7.9.0",
    "@babel/plugin-transform-object-assign": "^7.8.3",
    "@babel/plugin-transform-react-constant-elements": "^7.9.0",
    "@babel/plugin-transform-runtime": "^7.9.0",
    "@babel/preset-env": "^7.9.0",
    "@babel/preset-react": "^7.9.1",
    "@babel/register": "^7.9.0",
    "@rollup/plugin-replace": "^2.3.1",
    "@testing-library/dom": "^7.0.3",
    "@testing-library/react": "^10.0.1",
    "@testing-library/react-hooks": "3.2.1",
    "@types/chai": "^4.2.3",
    "@types/chai-dom": "^0.0.8",
    "@types/enzyme": "^3.10.3",
    "@types/fs-extra": "^8.0.0",
    "@types/glob": "^7.1.1",
    "@types/jsdom": "^16.1.0",
    "@types/lodash": "^4.14.138",
    "@types/mocha": "^7.0.1",
    "@types/prettier": "^1.18.0",
    "@types/react": "^16.9.3",
    "@types/sinon": "^7.0.13",
    "argos-cli": "^0.1.2",
    "babel-core": "^7.0.0-bridge.0",
    "babel-eslint": "^10.0.3",
    "babel-loader": "^8.0.0",
    "babel-plugin-istanbul": "^6.0.0",
    "babel-plugin-module-resolver": "^4.0.0",
    "babel-plugin-optimize-clsx": "^2.3.0",
    "babel-plugin-react-remove-properties": "^0.3.0",
    "babel-plugin-tester": "^8.0.0",
    "babel-plugin-transform-dev-warning": "^0.1.0",
    "babel-plugin-transform-react-remove-prop-types": "^0.4.21",
    "chai": "^4.1.2",
    "chai-dom": "^1.8.1",
    "chalk": "^3.0.0",
    "compression-webpack-plugin": "^3.0.0",
    "confusing-browser-globals": "^1.0.9",
    "core-js": "^2.6.11",
    "cross-env": "^7.0.0",
    "danger": "^10.0.0",
    "dom-accessibility-api": "^0.3.0",
    "dtslint": "^3.2.0",
    "enzyme": "^3.9.0",
    "enzyme-adapter-react-16": "^1.14.0",
    "eslint": "^6.8.0",
    "eslint-config-airbnb": "^18.1.0",
    "eslint-config-prettier": "^6.2.0",
    "eslint-import-resolver-webpack": "^0.12.0",
    "eslint-plugin-babel": "^5.3.0",
    "eslint-plugin-import": "^2.18.2",
    "eslint-plugin-jsx-a11y": "^6.2.3",
    "eslint-plugin-mocha": "^6.1.1",
    "eslint-plugin-react": "^7.14.3",
    "eslint-plugin-react-hooks": "^2.1.1",
    "expect-puppeteer": "^4.3.0",
    "format-util": "^1.0.5",
    "fs-extra": "^9.0.0",
    "glob": "^7.1.2",
    "glob-gitignore": "^1.0.11",
    "jsdom": "^16.0.0",
    "karma": "^4.3.0",
    "karma-browserstack-launcher": "~1.4.0",
    "karma-chrome-launcher": "^3.0.0",
    "karma-mocha": "^1.3.0",
    "karma-mocha-reporter": "^2.2.5",
    "karma-sourcemap-loader": "^0.3.7",
    "karma-webpack": "^4.0.2",
    "lerna": "^3.16.4",
    "lodash": "^4.17.15",
    "mocha": "^7.0.0",
    "node-fetch": "^ 2.6.0",
    "nyc": "^15.0.0",
    "prettier": "^2.0.1",
    "pretty-bytes": "^5.3.0",
    "pretty-format-v24": "npm:pretty-format@24",
    "prop-types": "^15.7.2",
    "puppeteer": "^2.0.0",
    "react": "^16.13.0",
    "react-dom": "^16.13.0",
    "react-test-renderer": "^16.13.0",
    "remark": "^11.0.2",
    "rimraf": "^3.0.0",
    "rollup": "^1.21.4",
    "rollup-plugin-babel": "^4.3.3",
    "rollup-plugin-commonjs": "^10.1.0",
    "rollup-plugin-node-globals": "^1.4.0",
    "rollup-plugin-node-resolve": "^5.2.0",
    "rollup-plugin-size-snapshot": "^0.11.0",
    "rollup-plugin-terser": "^5.1.1",
    "sinon": "^9.0.0",
    "size-limit": "^0.21.0",
    "ts-node": "^8.3.0",
    "tslint": "5.14.0",
    "typescript": "^3.8.2",
    "typescript-to-proptypes": "^1.4.0",
    "unist-util-visit": "^2.0.2",
    "vrtest-mui": "^0.3.3",
    "webpack": "^4.41.0",
    "webpack-cli": "^3.3.9",
    "yargs": "^15.2.0",
    "yarn-deduplicate": "^2.0.0"
  },
  "resolutions": {
    "**/@babel/core": "^7.9.0",
    "**/@babel/plugin-proposal-class-properties": "^7.8.3",
    "**/@babel/plugin-proposal-object-rest-spread": "^7.9.0",
    "**/@babel/plugin-proposal-nullish-coalescing-operator": "^7.8.3",
    "**/@babel/plugin-proposal-optional-chaining": "^7.8.3",
    "**/@babel/plugin-transform-destructuring": "npm:@minh.nguyen/plugin-transform-destructuring@^7.5.2",
    "**/@babel/plugin-transform-runtime": "^7.9.0",
    "**/@babel/preset-env": "^7.9.0",
    "**/@babel/preset-react": "^7.9.0",
    "**/@babel/runtime": "^7.8.4",
    "**/@babel/types": "^7.8.6",
    "**/hoist-non-react-statics": "^3.3.2",
    "**/next/terser": "^4.1.2"
  },
  "nyc": {
    "include": [
      "packages/material-ui/src/**/*.js",
      "packages/material-ui-utils/src/**/*.js",
      "packages/material-ui-styles/src/**/*.js"
    ],
    "exclude": [
      "**/*.test.js"
    ],
    "sourceMap": false,
    "instrument": false
  },
  "workspaces": [
    "packages/*",
    "docs",
    "framer"
  ]
}

```

13. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk yarn eslint packages/material-ui-lab/src/TreeView/TreeView.js --report-unused-disable-directives",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    },
    {
      "command": "NODE_ENV=test BABEL_ENV=test /Users/mandixit5/.slingshot/bin/rtk yarn mocha packages/material-ui-lab/src/TreeView/TreeView.test.js",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 120000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to lint the modified production file and run the existing focused TreeView unit suite in the isolated checkout to verify the behavior remains valid."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 2
Number of Successful Commands: 0
Number of Failed Commands: 2
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk yarn eslint packages/material-ui-lab/src/TreeView/TreeView.js --report-unused-disable-directives'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
! The local project doesn't define a 'packageManager' field. Corepack will now add one referencing yarn@1.22.22+sha512.a6b2f7906b721bba3d67d4aff083df04dad64c399707841b7acf00f6b133b7ac24255f2652fa22ae3534329dc6180534e98d17432037ff6fd140556e2bb3137e.
! For more details about this field, consult the documentation at https://nodejs.org/api/packages.html#packagemanager

yarn run v1.22.22
error Command "eslint" not found.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 2 of 2                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'NODE_ENV=test BABEL_ENV=test /Users/mandixit5/.slingshot/bin/rtk yarn mocha packages/material-ui-lab/src/TreeView/TreeView.test.js'
Status: ERROR
─────────────────────────────────────────────────────────────────────────
Output:
Command failed with exit code 1.

--- Full Output ---
! The local project doesn't define a 'packageManager' field. Corepack will now add one referencing yarn@1.22.22+sha512.a6b2f7906b721bba3d67d4aff083df04dad64c399707841b7acf00f6b133b7ac24255f2652fa22ae3534329dc6180534e98d17432037ff6fd140556e2bb3137e.
! For more details about this field, consult the documentation at https://nodejs.org/api/packages.html#packagemanager

yarn run v1.22.22
error Command "mocha" not found.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
__CMD_FINISHED__ 1
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

14. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- package.json packages/material-ui-lab/src/TreeView/TreeView.js; /Users/mandixit5/.slingshot/bin/rtk git status --short",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to inspect the current working-tree diff and status after the unavailable-dependency checks, ensuring any Corepack artifact is identified and only the intended production change remains."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff -- package.json packages/material-ui-lab/src/TreeView/TreeView.js; /Users/mandixit5/.slingshot/bin/rtk git status --short'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
package.json                                      |  3 ++-
 packages/material-ui-lab/src/TreeView/TreeView.js | 12 ++++++++++++
 2 files changed, 14 insertions(+), 1 deletion(-)

Changes:

package.json
@@ -181,5 +181,6 @@
     "packages/*",
     "docs",
     "framer"
-  ]
+  ],
+  "packageManager": "yarn@1.22.22+sha512.a6b2f7906b721bba3d67d4aff083df04dad64c399707841b7acf00f6b133b7ac24255f2652fa22ae3534329dc6180534e98d17432037ff6fd140556e2bb3137e"
 }
  +2 -1

packages/material-ui-lab/src/TreeView/TreeView.js
@@ -50,6 +50,7 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
     disableSelection = false,
     multiSelect = false,
     expanded: expandedProp,
+    onBlur,
     onNodeSelect,
     onNodeToggle,
     selected: selectedProp,
@@ -483,6 +484,16 @@ const TreeView = React.forwardRef(function TreeView(props, ref) {
     }
   }, [expanded, childrenCalculated, isExpanded]);
 
+  const handleBlur = (event) => {
+    if (!event.currentTarget.contains(event.relatedTarget)) {
+      setFocused(null);
+    }
+
+    if (onBlur) {
+      onBlur(event);
+    }
+  };
+
   return (
     
  +12 -0
 M package.json
 M packages/material-ui-lab/src/TreeView/TreeView.js__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

15. **Tool call: edit_file**
Input:
```json
{
  "operations": [
    {
      "filePath": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232/package.json",
      "originalContent": "  \"workspaces\": [\n    \"packages/*\",\n    \"docs\",\n    \"framer\"\n  ],\n  \"packageManager\": \"yarn@1.22.22+sha512.a6b2f7906b721bba3d67d4aff083df04dad64c399707841b7acf00f6b133b7ac24255f2652fa22ae3534329dc6180534e98d17432037ff6fd140556e2bb3137e\"\n}\n",
      "newContent": "  \"workspaces\": [\n    \"packages/*\",\n    \"docs\",\n    \"framer\"\n  ]\n}\n"
    }
  ],
  "toolPurpose": "- I want to remove the unintended Corepack packageManager artifact so the working tree contains only the requested production implementation change.",
  "references": {
    "hasJiraContext": false,
    "hasFigmaContext": false
  }
}
```
Output:
```
Successfully replaced content in file Documents/running-swe-polybench4/mui__material-ui-20232/package.json
```

16. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check; /Users/mandixit5/.slingshot/bin/rtk git status --short; /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": true,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to validate patch whitespace, working-tree status, and changed file names before generating the requested patch, confirming only the intended production implementation file is included."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc '/Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --check; /Users/mandixit5/.slingshot/bin/rtk git status --short; /Users/mandixit5/.slingshot/bin/rtk git --no-pager diff --name-only'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Full Output ---
M packages/material-ui-lab/src/TreeView/TreeView.jspackages/material-ui-lab/src/TreeView/TreeView.js

Changes:

__CMD_FINISHED__ 0
--- End of Full Output ---
═════════════════════════════════════════════════════════════════════════

```

17. **Tool call: run_terminal_command**
Input:
```json
{
  "commands": [
    {
      "command": "git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch; test -s /Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch",
      "cwd": "/Users/mandixit5/Documents/running-swe-polybench4/mui__material-ui-20232",
      "profileName": "bash",
      "readTerminalFullOutput": false,
      "timeoutMs": 30000,
      "isInteractive": false
    }
  ],
  "toolPurpose": "- I want to write the validated current working-tree diff to the exact benchmark output path and confirm the requested patch file was created with content."
}
```
Output:
```
I ran all provided commands and below are the outcomes for each command with their status. Please analyze each output carefully and run the commands again for which you see errors to get their output by correcting the command and other parameters.

=== EXECUTION SUMMARY ===
Total Commands: 1
Number of Successful Commands: 1
Number of Failed Commands: 0
Number of Timed Out Commands: 0
Number of Aborted Commands: 0
========================

╔══════════════════════════════════════════════════════════════════════╗
║ COMMAND 1 of 1                                                        ║
╚══════════════════════════════════════════════════════════════════════╝
Command: /usr/bin/sandbox-exec -p '(version 1) (allow default) (deny network*)' /bin/zsh -lc 'git --no-pager diff > /Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch; test -s /Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch'
Status: SUCCESS
─────────────────────────────────────────────────────────────────────────
Output:
Command success.

--- Output (last 1 lines, 18 chars) ---
__CMD_FINISHED__ 0
--- End of Output ---
═════════════════════════════════════════════════════════════════════════

```

## Final Response

Implemented the TreeView focus fix.

### Changes
- Clear TreeView’s internal focused-node state when focus leaves the tree.
- Preserve focus state when moving between items inside the tree.
- Continue forwarding consumer-provided `onBlur` callbacks.
- Prevent remounted filtered `TreeItem`s from stealing focus from inputs.

### Verification
- `git diff --check` passed.
- Diff contains only:
  - `packages/material-ui-lab/src/TreeView/TreeView.js`
- No tests or test artifacts are included.
- Unit tests and ESLint could not run because dependencies are not installed in the isolated checkout.

Patch created at:

`/Users/mandixit5/Documents/running-swe-polybench4/swe-results/mui__material-ui-20232.patch`

---
