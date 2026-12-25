# mui__material-ui-20657

Local evaluation result: resolved.

Submitted patch SHA-256: `11f4bc83bf0d0b3c4136ed7232be51405157cd6764c83b5b9abcba2bf3cf56b5`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; ls packages/material-ui-lab/src/TreeItem packages/material-ui-lab/src/TreeView; cat packages/material-ui-lab/src/TreeItem/TreeItem.js packages/material-ui-lab/src/TreeItem/TreeItem.d.ts; grep -rln "TreeItem" docs packages --include=* --exclude-dir=node_modules --exclude-dir=build | head -50
~~~

**Result 1**

~~~
exit code 0, 0.6s
72a477f3c Skip locales in dev
74c6155f2 [docs] Parse markdown on mount (#20601)
65c18e1cf [core] Avoid test with instanceof HTMLElement (#20646)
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

    if (multiple) {
      if (event.shiftKey) {
        selectRange(event, { end: nodeId });
      } else {
        selectNode(event, nodeId, true);
      }
    } else {
      selectNode(event, nodeId);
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
            flag = selectRange(event, { end: nodeId });
          } else if (multiSelect) {
            flag = selectNode(event, nodeId, true);
          } else {
            flag = selectNode(event, nodeId);
          }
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
          flag = selectAllNodes(event);
        } else if (!ctrlPressed && !event.shiftKey && isPrintableCharacter(key)) {
          focusByFirstCharacter(nodeId, key);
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
    if (!focused && event.currentTarget === event.target) {
      focus(nodeId);
    }

    if (onFocus) {
      onFocus(event);
    }
  };

  React.useEffect(() => {
    if (addNodeToNodeMap) {
      const childIds = [];
      React.Children.forEach(children, (child) => {
        if (React.isValidElement(child) && child.props.nodeId) {
          childIds.push(child.props.nodeId);
        }
      });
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
docs/src/pages/components/tree-view/MultiSelectTreeView.js
docs/src/pages/components/tree-view/CustomizedTreeView.js
docs/src/pages/components/tree-view/tree-view-pt.md
docs/src/pages/components/tree-view/tree-view-es.md
docs/src/pages/components/tree-view/GmailTreeView.tsx
docs/src/pages/components/tree-view/FileSystemNavigator.js
docs/src/pages/components/tree-view/tree-view.md
docs/src/pages/components/tree-view/GmailTreeView.js
docs/src/pages/components/tree-view/RecursiveTreeView.js
docs/src/pages/components/tree-view/CustomizedTreeView.tsx
docs/src/pages/components/tree-view/tree-view-de.md
docs/src/pages/components/tree-view/ControlledTreeView.js
docs/src/pages/components/tree-view/FileSystemNavigator.tsx
docs/src/pages/components/tree-view/RecursiveTreeView.tsx
docs/src/pages/components/tree-view/tree-view-zh.md
docs/src/pages/components/tree-view/MultiSelectTreeView.tsx
docs/src/pages/components/tree-view/tree-view-fr.md
docs/src/pages/components/tree-view/tree-view-ru.md
docs/src/pages/components/tree-view/ControlledTreeView.tsx
docs/src/pages/components/tree-view/tree-view-ja.md
docs/src/pages/customization/default-theme/DefaultTheme.js
docs/pages/api-docs/tree-item.md
docs/pages/api-docs/tree-view.md
packages/material-ui-lab/src/index.d.ts
packages/material-ui-lab/src/index.js
packages/material-ui-lab/src/TreeView/TreeView.d.ts
packages/material-ui-lab/src/TreeView/TreeView.js
packages/material-ui-lab/src/TreeView/TreeView.test.js
packages/material-ui-lab/src/TreeItem/index.d.ts
packages/material-ui-lab/src/TreeItem/index.js
packages/material-ui-lab/src/TreeItem/TreeItem.test.js
packages/material-ui-lab/src/TreeItem/TreeItem.js
packages/material-ui-lab/src/TreeItem/TreeItem.d.ts

~~~

#### 2. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/TreeItem/TreeItem.test.js; git log --oneline -15 -- packages/material-ui-lab/src/TreeItem packages/material-ui-lab/src/TreeView; grep -n '"' package.json | sed -n 1,70p
~~~

**Result 2**

~~~
exit code 0, 0.2s
import * as React from 'react';
import { expect } from 'chai';
import { spy } from 'sinon';
import { createMount, getClasses } from '@material-ui/core/test-utils';
import describeConformance from '@material-ui/core/test-utils/describeConformance';
import { act, createEvent, createClientRender, fireEvent } from 'test/utils/createClientRender';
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

    const getIcon = (testId) => getByTestId(testId).querySelector(`.${classes.iconContainer} div`);

    expect(getIcon('1')).attribute('data-test').to.equal('defaultCollapseIcon');
    expect(getIcon('2')).attribute('data-test').to.equal('defaultEndIcon');
    expect(getIcon('3')).attribute('data-test').to.equal('defaultExpandIcon');
    expect(getIcon('5')).attribute('data-test').to.equal('icon');
    expect(getIcon('6')).attribute('data-test').to.equal('endIcon');
  });

  it('should allow conditional child', () => {
    function TestComponent() {
      const [hide, setState] = React.useState(false);

      return (
        <React.Fragment>
          <button data-testid="button" type="button" onClick={() => setState(true)}>
            Hide
          </button>
          <TreeView defaultExpanded={['1']}>
            <TreeItem nodeId="1" data-testid="1">
              {!hide && <TreeItem nodeId="2" data-testid="2" />}
            </TreeItem>
          </TreeView>
        </React.Fragment>
      );
    }
    const { getByTestId, queryByTestId } = render(<TestComponent />);

    expect(getByTestId('1')).to.have.attribute('aria-expanded', 'true');
    expect(getByTestId('2')).not.to.equal(null);
    fireEvent.click(getByTestId('button'));
    expect(getByTestId('1')).to.not.have.attribute('aria-expanded');
    expect(queryByTestId('2')).to.equal(null);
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
    );

    getByTestId('test').focus();

    fireEvent.keyDown(document.activeElement, { key: 'Enter' });
    fireEvent.keyDown(document.activeElement, { key: 'A' });
    fireEvent.keyDown(document.activeElement, { key: ']' });

    expect(handleKeyDown.callCount).to.equal(3);
  });

  describe('Accessibility', () => {
    it('should have the role `treeitem`', () => {
      const { getByTestId } = render(
        <TreeView>
          <TreeItem nodeId="test" label="test" data-testid="test" />
        </TreeView>,
      );

      expect(getByTestId('test')).to.have.attribute('role', 'treeitem');
    });

    it('should add the role `group` to a component containing children', () => {
      const { getByRole, getByText } = render(
        <TreeView defaultExp
...[43935 characters omitted]...
te('aria-selected', 'true');
          expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
          fireEvent.click(getByText('two'), { ctrlKey: true });
          expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
          expect(getByTestId('two')).to.have.attribute('aria-selected', 'true');
        });

        specify('mouse using meta', () => {
          const { getByTestId, getByText } = render(
            <TreeView multiSelect>
              <TreeItem nodeId="one" label="one" data-testid="one" />
              <TreeItem nodeId="two" label="two" data-testid="two" />
            </TreeView>,
          );

          expect(getByTestId('one')).to.have.attribute('aria-selected', 'false');
          expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
          fireEvent.click(getByText('one'));
          expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
          expect(getByTestId('two')).to.have.attribute('aria-selected', 'false');
          fireEvent.click(getByText('two'), { metaKey: true });
          expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
          expect(getByTestId('two')).to.have.attribute('aria-selected', 'true');
        });
      });

      specify('ctrl + a selects all', () => {
        const { getByTestId, container } = render(
          <TreeView multiSelect>
            <TreeItem nodeId="one" label="one" data-testid="one" />
            <TreeItem nodeId="two" label="two" data-testid="two" />
            <TreeItem nodeId="three" label="three" data-testid="three" />
            <TreeItem nodeId="four" label="four" data-testid="four" />
            <TreeItem nodeId="five" label="five" data-testid="five" />
          </TreeView>,
        );

        getByTestId('one').focus();
        fireEvent.keyDown(document.activeElement, { key: 'a', ctrlKey: true });
        expect(container.querySelectorAll('[aria-selected=true]').length).to.equal(5);
      });

      specify('ctrl + a does not select all when disableSelection', () => {
        const { getByTestId, container } = render(
          <TreeView disableSelection multiSelect>
            <TreeItem nodeId="one" label="one" data-testid="one" />
            <TreeItem nodeId="two" label="two" data-testid="two" />
            <TreeItem nodeId="three" label="three" data-testid="three" />
            <TreeItem nodeId="four" label="four" data-testid="four" />
            <TreeItem nodeId="five" label="five" data-testid="five" />
          </TreeView>,
        );

        getByTestId('one').focus();
        fireEvent.keyDown(document.activeElement, { key: 'a', ctrlKey: true });
        expect(container.querySelectorAll('[aria-selected=true]').length).to.equal(0);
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
        <TreeView>
          <TreeItem nodeId="one" label="one" data-testid="one" />
          <ControlledTreeItem nodeId="two" label="two" data-testid="two" />
        </TreeView>
      </React.Fragment>,
    );

    fireEvent.click(getByText('two'));

    expect(getByTestId('two')).toHaveFocus();

    getByRole('button').focus();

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
a4fb7b4b0 [test] Use method calls over property access expressions (#20545)
cab2eee6c yarn prettier:all
1e8b29315 [Autocomplete] Warn when mixing controlled/uncontrolled inputValue states (#20403)
8b795b2ac [TreeView] Allow TreeItem to have conditional child (#20238)
1edf5a7bb [TreeView] Correct visibleNodes on re-render (#20157)
403a6dfab [TreeView] Don't move focus when pressing a modifier key + letter (#20309)
51f16aea9 [TreeView] Fix focus steal (#20232)
b64e05ca0 [TreeView] fix inconsistent focus for programmatically focused treeitem (#20237)
4092ff4e2 [TreeView] disable all selection when disableSelection (#20146)
46b454a76 [TreeItem] correct single-select aria-selected (#20102)
27471b456 Bump prettier to 2.0.0 (#20211)
f1831df82 [docs] Link to demos and API in IntelliSense (#20078)
026fea231 [test] Match against messages not args on console methods (#20046)
a0ab3dfe2 [TreeView] Fix conditional nodes support (#19849)
4fba0dafd [core] Migrate to import * as React from 'react' (#19802)
2:  "version": "4.9.11",
3:  "private": true,
4:  "scripts": {
5:    "proptypes": "ts-node --skip-project ./scripts/generateProptypes.ts",
6:    "deduplicate": "node scripts/deduplicate.js",
7:    "argos": "argos upload test/regressions/screenshots/chrome --token $ARGOS_TOKEN",
8:    "build:codesandbox": "lerna run --parallel --scope \"@material-ui/*\" build",
9:    "docs:api": "rimraf ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui/src ./docs/pages/api-docs && cross-env BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src ./docs/pages/api-docs",
10:    "docs:build": "yarn workspace docs build",
11:    "docs:build-sw": "yarn workspace docs build-sw",
12:    "docs:build-color-preview": "babel-node scripts/buildColorTypes",
13:    "docs:deploy": "yarn workspace docs deploy",
14:    "docs:dev": "yarn workspace docs dev",
15:    "docs:export": "yarn workspace docs export",
16:    "docs:icons": "yarn workspace docs icons",
17:    "docs:size-why": "cross-env DOCS_STATS_ENABLED=true yarn docs:build",
18:    "docs:start": "yarn workspace docs start",
19:    "docs:i18n": "cross-env BABEL_ENV=test babel-node ./docs/scripts/i18n.js",
20:    "docs:typescript": "yarn workspace docs typescript:transpile:dev",
21:    "docs:typescript:check": "yarn workspace docs typescript",
22:    "docs:typescript:formatted": "yarn workspace docs typescript:transpile",
23:    "docs:mdicons:synonyms": "babel-node --config-file ./babel.config.js ./docs/scripts/updateIconSynonyms",
24:    "framer:build": "yarn workspace framer build",
25:    "jsonlint": "node scripts/jsonlint.js",
26:    "lint": "eslint . --cache --report-unused-disable-directives",
27:    "lint:ci": "eslint . --report-unused-disable-directives",
28:    "lint:fix": "eslint . --cache --fix",
29:    "prettier": "node ./scripts/prettier.js",
30:    "prettier:all": "node ./scripts/prettier.js write",
31:    "size:snapshot": "node scripts/sizeSnapshot/create",
32:    "size:why": "size-limit --why packages/material-ui/build/index.js",
33:    "start": "yarn docs:dev",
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
45:  "devDependencies": {
46:    "@babel/cli": "^7.8.4",
47:    "@babel/core": "^7.9.0",
48:    "@babel/node": "^7.8.7",
49:    "@babel/plugin-proposal-class-properties": "^7.8.3",
50:    "@babel/plugin-proposal-object-rest-spread": "^7.9.0",
51:    "@babel/plugin-transform-object-assign": "^7.8.3",
52:    "@babel/plugin-transform-react-constant-elements": "^7.9.0",
53:    "@babel/plugin-transform-runtime": "^7.9.0",
54:    "@babel/preset-env": "^7.9.0",
55:    "@babel/preset-react": "^7.9.1",
56:    "@babel/register": "^7.9.0",
57:    "@rollup/plugin-replace": "^2.3.1",
58:    "@testing-library/dom": "^7.0.3",
59:    "@testing-library/react": "^10.0.1",
60:    "@testing-library/react-hooks": "3.2.1",
61:    "@types/chai": "^5.2.2",
62:    "@types/chai-dom": "^1.11.3",
63:    "@types/enzyme": "^3.10.3",
64:    "@types/format-util": "^1.0.4",
65:    "@types/fs-extra": "^8.0.0",
66:    "@types/glob": "^7.1.1",
67:    "@types/jsdom": "^16.1.0",
68:    "@types/lodash": "^4.14.138",
69:    "@types/mocha": "^7.0.1",
70:    "@types/prettier": "^2.0.0",
71:    "@types/prop-types": "^15.7.15",
72:    "@types/react": "^16.9.3",

~~~

#### 3. bash

~~~
cd /testbed; cat packages/material-ui-lab/src/TreeView/TreeView.js; cat docs/src/pages/components/tree-view/tree-view.md docs/pages/api-docs/tree-item.md
~~~

**Result 3**

~~~
exit code 0, 0.1s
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
  const [focusedNodeId, setFocusedNodeId] = React.useState(null);

  const nodeMap = React.useRef({});

  const firstCharMap = React.useRef({});
  const visibleNodes = React.useRef([]);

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

  const isSelected = React.useCallback(
    (id) => (Array.isArray(selected) ? selected.indexOf(id) !== -1 : selected === id),
    [selected],
  );

  const isTabbable = (id) => tabbable === id;
  const isFocused = (id) => focusedNodeId === id;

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
      setFocusedNodeId(id);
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

  const toggleExpansion = (event, value = focusedNodeId) => {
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

  const lastSelectedNode = R
...[6771 characters omitted]...

    if (childrenCalculated) {
      visibleNodes.current = buildVisible(nodeMap.current[-1].children);
    }
  }, [expanded, childrenCalculated, isExpanded, children]);

  const noopSelection = () => {
    return false;
  };

  return (
    <TreeViewContext.Provider
      value={{
        icons: { defaultCollapseIcon, defaultExpandIcon, defaultParentIcon, defaultEndIcon },
        focus,
        focusFirstNode,
        focusLastNode,
        focusNextNode,
        focusPreviousNode,
        focusByFirstCharacter,
        expandAllSiblings,
        toggleExpansion,
        isExpanded,
        isFocused,
        isSelected,
        selectNode: disableSelection ? noopSelection : selectNode,
        selectRange: disableSelection ? noopSelection : selectRange,
        selectNextNode: disableSelection ? noopSelection : selectNextNode,
        selectPreviousNode: disableSelection ? noopSelection : selectPreviousNode,
        rangeSelectToFirst: disableSelection ? noopSelection : rangeSelectToFirst,
        rangeSelectToLast: disableSelection ? noopSelection : rangeSelectToLast,
        selectAllNodes: disableSelection ? noopSelection : selectAllNodes,
        isTabbable,
        multiSelect,
        getParent,
        mapFirstChar,
        addNodeToNodeMap,
        removeNodeFromNodeMap,
      }}
    >
      <ul
        role="tree"
        aria-multiselectable={multiSelect}
        className={clsx(classes.root, className)}
        ref={ref}
        {...other}
      >
        {children}
      </ul>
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
---
title: Tree View React component
components: TreeView, TreeItem
---

# Tree View

<p class="description">A tree view widget presents a hierarchical list.</p>

Tree views can be used to represent a file system navigator displaying folders and files, an item representing a folder can be expanded to reveal the contents of the folder, which may be files, folders, or both.

## Basic tree view

{{"demo": "pages/components/tree-view/FileSystemNavigator.js"}}

## Multi selection

Tree views also support multi selection.

{{"demo": "pages/components/tree-view/MultiSelectTreeView.js"}}

### Controlled tree view

The tree view also offers a controlled API.

{{"demo": "pages/components/tree-view/ControlledTreeView.js"}}

## Rich object

While the `TreeView`/`TreeItem` component API maximizes flexibility, an extra step is needed to handle a rich object.

Let's consider a data variable with the following shape, recursion can be used to handle it.

```js
const data = {
  id: 'root',
  name: 'Parent',
  children: [
    {
      id: '1',
      name: 'Child - 1',
    },
    // …
  ],
};
```

{{"demo": "pages/components/tree-view/RecursiveTreeView.js", "defaultCodeOpen": false}}

## Customized tree view

### Custom icons, border and animation

{{"demo": "pages/components/tree-view/CustomizedTreeView.js"}}

### Gmail clone

{{"demo": "pages/components/tree-view/GmailTreeView.js"}}

## Accessibility

(WAI-ARIA: https://www.w3.org/TR/wai-aria-practices/#TreeView)

The component follows the WAI-ARIA authoring practices.
---
filename: /packages/material-ui-lab/src/TreeItem/TreeItem.js
---

<!--- This documentation is automatically generated, do not try to edit it. -->

# TreeItem API

<p class="description">The API documentation of the TreeItem React component. Learn more about the props and the CSS customization points.</p>

## Import

```js
import TreeItem from '@material-ui/lab/TreeItem';
// or
import { TreeItem } from '@material-ui/lab';
```

You can learn more about the difference by [reading this guide](/guides/minimizing-bundle-size/).



## Component name

The `MuiTreeItem` name can be used for providing [default props](/customization/globals/#default-props) or [style overrides](/customization/globals/#css) at the theme level.

## Props

| Name | Type | Default | Description |
|:-----|:-----|:--------|:------------|
| <span class="prop-name">children</span> | <span class="prop-type">node</span> |  | The content of the component. |
| <span class="prop-name">classes</span> | <span class="prop-type">object</span> |  | Override or extend the styles applied to the component. See [CSS API](#css) below for more details. |
| <span class="prop-name">collapseIcon</span> | <span class="prop-type">node</span> |  | The icon used to collapse the node. |
| <span class="prop-name">endIcon</span> | <span class="prop-type">node</span> |  | The icon displayed next to a end node. |
| <span class="prop-name">expandIcon</span> | <span class="prop-type">node</span> |  | The icon used to expand the node. |
| <span class="prop-name">icon</span> | <span class="prop-type">node</span> |  | The icon to display next to the tree node's label. |
| <span class="prop-name">label</span> | <span class="prop-type">node</span> |  | The tree node label. |
| <span class="prop-name required">nodeId&nbsp;*</span> | <span class="prop-type">string</span> |  | The id of the node. |
| <span class="prop-name">TransitionComponent</span> | <span class="prop-type">elementType</span> | <span class="prop-default">Collapse</span> | The component used for the transition. [Follow this guide](/components/transitions/#transitioncomponent-prop) to learn more about the requirements for this component. |
| <span class="prop-name">TransitionProps</span> | <span class="prop-type">object</span> |  | Props applied to the [`Transition`](http://reactcommunity.org/react-transition-group/transition#Transition-props) element. |

The `ref` is forwarded to the root element.

Any other props supplied will be provided to the root element (native element).

## CSS

| Rule name | Global class | Description |
|:-----|:-------------|:------------|
| <span class="prop-name">root</span> | <span class="prop-name">.MuiTreeItem-root</span> | Styles applied to the root element.
| <span class="prop-name">expanded</span> | <span class="prop-name">.Mui-expanded</span> | Pseudo-class applied to the root element when expanded.
| <span class="prop-name">selected</span> | <span class="prop-name">.Mui-selected</span> | Pseudo-class applied to the root element when selected.
| <span class="prop-name">group</span> | <span class="prop-name">.MuiTreeItem-group</span> | Styles applied to the `role="group"` element.
| <span class="prop-name">content</span> | <span class="prop-name">.MuiTreeItem-content</span> | Styles applied to the tree node content.
| <span class="prop-name">iconContainer</span> | <span class="prop-name">.MuiTreeItem-iconContainer</span> | Styles applied to the tree node icon and collapse/expand icon.
| <span class="prop-name">label</span> | <span class="prop-name">.MuiTreeItem-label</span> | Styles applied to the label element.

You can override the style of the component thanks to one of these customization points:

- With a rule name of the [`classes` object prop](/customization/components/#overriding-styles-with-classes).
- With a [global class name](/customization/components/#overriding-styles-with-global-class-names).
- With a theme and an [`overrides` property](/customization/globals/#css).

If that's not sufficient, you can check the [implementation of the component](https://github.com/mui-org/material-ui/blob/master/packages/material-ui-lab/src/TreeItem/TreeItem.js) for more detail.

## Demos

- [Tree View](/components/tree-view/)


~~~

**Solver note**

~~~
All clicks route through one handleClick on the content element, so icon and label can't be told apart yet. I'm checking the sibling tests and handler props, then writing failing tests first.


~~~

#### 4. bash

~~~
cd /testbed; grep -n "describe(\|it(\|specify(" packages/material-ui-lab/src/TreeView/TreeView.test.js; grep -n "describe(\|  it(\|specify(" packages/material-ui-lab/src/TreeItem/TreeItem.test.js | head -80; grep -n -A45 "onNodeToggle" packages/material-ui-lab/src/TreeView/TreeView.test.js | head -90; cat .mocharc.js
~~~

**Result 4**

~~~
exit code 0, 0.2s
11:describe('<TreeView />', () => {
31:  describe('warnings', () => {
40:    it('should warn when switching from controlled to uncontrolled of the expanded prop', () => {
53:    it('should warn when switching from controlled to uncontrolled of the selected prop', () => {
67:  it('should be able to be controlled with the expanded prop', () => {
93:  it('should be able to be controlled with the selected prop and singleSelect', () => {
119:  it('should be able to be controlled with the selected prop and multiSelect', () => {
145:  it('should not error when component state changes', () => {
177:  it('should support conditional rendered tree items', () => {
198:  describe('onNodeToggle', () => {
199:    it('should be called when a parent node is clicked', () => {
217:  describe('Accessibility', () => {
218:    it('(TreeView) should have the role `tree`', () => {
224:    it('(TreeView) should have the attribute `aria-multiselectable=false if using single select`', () => {
230:    it('(TreeView) should have the attribute `aria-multiselectable=true if using multi select`', () => {
10:describe('<TreeItem />', () => {
30:  it('should call onClick when clicked', () => {
44:  it('should display the right icons', () => {
80:  it('should allow conditional child', () => {
106:  it('should treat an empty array equally to no children', () => {
120:  it('should not call onClick when children are clicked', () => {
136:  it('should call onFocus when focused', () => {
150:  it('should call onKeyDown when a key is pressed', () => {
168:  describe('Accessibility', () => {
169:    it('should have the role `treeitem`', () => {
179:    it('should add the role `group` to a component containing children', () => {
191:    describe('aria-expanded', () => {
192:      it('should have the attribute `aria-expanded=false` if collapsed', () => {
204:      it('should have the attribute `aria-expanded=true` if expanded', () => {
216:      it('should not have the attribute `aria-expanded` if no children are present', () => {
227:    describe('aria-selected', () => {
228:      describe('single-select', () => {
229:        it('should not have the attribute `aria-selected` if not selected', () => {
239:        it('should have the attribute `aria-selected=true` if selected', () => {
250:      describe('multi-select', () => {
251:        it('should have the attribute `aria-selected=false` if not selected', () => {
260:        it('should have the attribute `aria-selected=true` if selected', () => {
270:        it('should have the attribute `aria-selected` if disableSelection is true', () => {
282:    describe('when a tree receives focus', () => {
283:      it('should focus the first node if none of the nodes are selected before the tree receives focus', () => {
305:      it('should focus the selected node if a node is selected before the tree receives focus', () => {
330:      it('should work with programmatic focus', () => {
351:    describe('Navigation', () => {
352:      describe('right arrow interaction', () => {
353:        it('should open the node and not move the focus if focus is on a closed node', () => {
369:        it('should move focus to the first child if focus is on an open node', () => {
384:        it('should do nothing if focus is on an end node', () => {
400:      describe('left arrow interaction', () => {
401:        it('should close the node if focus is on an open node', () => {
418:        it("should move focus to the node's parent node if focus is on a child node that is an end node", () => {
434:        it("should move focus to the node's parent node if focus is on a child node that is closed", () => {
456:        it('should do nothing if focus is on a root node that is closed', () => {
471:        it('should do nothing if focus is on a root node that is an end node', () => {
484:      describe('down arrow interaction', () => {
485:        it('moves focus to a sibling node', () => {
498:        it('moves focus to a child node', () => {
513:        it('moves focus to a child node works with a dynamic tree', () => {
552:        it("moves focus to a parent's sibling", () => {
570:      describe('up arrow interaction', () => {
571:        it('moves focus to a sibling node', () => {
585:        it('moves focus to a parent', () => {
601:        it("moves focus to a sibling's child", () => {
619:      describe('home key interaction', () => {
620:        it('moves focus to the first node in the tree', () => {
637:      describe('end key interaction', () => {
638:        it('moves focus to the last node in the tree without expanded items', () => {
654:        it('moves focus to the last node in the tree with expanded items', () => {
675:      describe('type-ahead functionality', () => {
676:        it('moves focus to the next node with a name that starts with the typed character', () => {
698:        it('moves focus to the next node with the same starting character', () => {
720:        it('should not move focus when pressing a modifier key + letter', () => {
743:      describe('asterisk key interaction', () => {
744:        it('expands all siblings that are at the same level as the current node', () => {
774:    describe('Expansion', () => {
775:      describe('enter key interaction', () => {
776:        it('expands a node with children', () => {
791:        it('collapses a node with children', () => {
808:    describe('Single Selection', () => {
809:      describe('keyboard', () => {
810:        it('should select a node when space is pressed', () => {
824:        it('should not select a node when space is pressed and disableSelection', () => {
837:      describe('mouse', () => {
838:        it('should select a node when click', () => {
850:        it('should not select a node when click and disableSelection', () => {
863:    describe('Multi Selection', () => {
864:      describe('range selection', () => {
865:        specify('keyboard arrow', () => {
902:        specify('keyboard arrow does not select when selectionDisabled', () => {
921:        specify('keyboard arrow merge', () => {
947:        specify('keyboard space', () => {
989:        specify('keyboard home and end', () => {
1025:        specify('keyboard home and end do not select when selectionDisabled', () => {
1049:        specify('mouse', () => {
1081:        specify('mouse does not range select when selectionDisabled', () => {
1104:      describe('multi selection', () => {
74:        <TreeView expanded={expandedState} onNodeToggle={handleNodeToggle}>
75-          <TreeItem nodeId="1" label="one" data-testid="one">
76-            <TreeItem nodeId="2" label="two" />
77-          </TreeItem>
78-        </TreeView>
79-      );
80-    }
81-
82-    const { getByTestId, getByText } = render(<MyComponent />);
83-
84-    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'false');
85-    fireEvent.click(getByText('one'));
86-    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
87-    fireEvent.click(getByText('one'));
88-    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'false');
89-    fireEvent.keyDown(document.activeElement, { key: '*' });
90-    expect(getByTestId('one')).to.have.attribute('aria-expanded', 'true');
91-  });
92-
93-  it('should be able to be controlled with the selected prop and singleSelect', () => {
94-    function MyComponent() {
95-      const [selectedState, setSelectedState] = React.useState(null);
96-      const handleNodeSelect = (event, nodes) => {
97-        setSelectedState(nodes);
98-      };
99-      return (
100-        <TreeView selected={selectedState} onNodeSelect={handleNodeSelect}>
101-          <TreeItem nodeId="1" label="one" data-testid="one" />
102-          <TreeItem nodeId="2" label="two" data-testid="two" />
103-        </TreeView>
104-      );
105-    }
106-
107-    const { getByTestId, getByText } = render(<MyComponent />);
108-
109-    expect(getByTestId('one')).to.not.have.attribute('aria-selected');
110-    expect(getByTestId('two')).to.not.have.attribute('aria-selected');
111-    fireEvent.click(getByText('one'));
112-    expect(getByTestId('one')).to.have.attribute('aria-selected', 'true');
113-    expect(getByTestId('two')).to.not.have.attribute('aria-selected');
114-    fireEvent.click(getByText('two'));
115-    expect(getByTestId('one')).to.not.have.attribute('aria-selected');
116-    expect(getByTestId('two')).to.have.attribute('aria-selected', 'true');
117-  });
118-
119-  it('should be able to be controlled with the selected prop and multiSelect', () => {
--
198:  describe('onNodeToggle', () => {
199-    it('should be called when a parent node is clicked', () => {
200-      const handleNodeToggle = spy();
201-
202-      const { getByText } = render(
203:        <TreeView onNodeToggle={handleNodeToggle}>
204-          <TreeItem nodeId="1" label="outer">
205-            <TreeItem nodeId="2" label="inner" />
206-          </TreeItem>
207-        </TreeView>,
208-      );
209-
210-      fireEvent.click(getByText('outer'));
211-
212-      expect(handleNodeToggle.callCount).to.equal(1);
213-      expect(handleNodeToggle.args[0][1]).to.deep.equal(['1']);
214-    });
215-  });
216-
217-  describe('Accessibility', () => {
218-    it('(TreeView) should have the role `tree`', () => {
219-      const { getByRole } = render(<TreeView />);
220-
221-      expect(getByRole('tree')).not.to.equal(null);
222-    });
223-
224-    it('(TreeView) should have the attribute `aria-multiselectable=false if using single select`', () => {
225-      const { getByRole } = render(<TreeView />);
226-
227-      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'false');
228-    });
229-
230-    it('(TreeView) should have the attribute `aria-multiselectable=true if using multi select`', () => {
231-      const { getByRole } = render(<TreeView multiSelect />);
232-
233-      expect(getByRole('tree')).to.have.attribute('aria-multiselectable', 'true');
234-    });
235-  });
236-});
module.exports = {
  recursive: true,
  reporter: 'dot',
  require: [require.resolve('@babel/register'), require.resolve('./test/utils/setup')],
};

~~~

#### 5. bash

~~~
cd /testbed; grep -rn "defaultPrevented\|defaultMuiPrevented\|preventDefault()\`" packages/*/src docs/src --include=*.js --include=*.ts --include=*.tsx --include=*.md | grep -v test.js | head -30; grep -rn "Click?:" packages/*/src --include=*.d.ts | head; cat packages/material-ui-lab/src/TreeView/TreeView.d.ts | head -90; cat scripts/generateProptypes.ts | head -120; cat packages/material-ui-lab/package.json | grep -n typescript; git diff package.json; cat docs/src/pages/components/tree-view/ControlledTreeView.tsx
~~~

**Result 5**

~~~
exit code 0, 0.4s
packages/material-ui/src/ClickAwayListener/ClickAwayListener.js:51:  // The handler doesn't take event.defaultPrevented into account:
packages/material-ui/src/SwipeableDrawer/SwipeableDrawer.js:409:    if (event.defaultPrevented) {
packages/material-ui/src/ButtonBase/ButtonBase.js:235:      !event.defaultPrevented
packages/material-ui/src/ButtonBase/ButtonBase.js:253:      !event.defaultPrevented
packages/material-ui/src/Modal/Modal.js:186:    // The handler doesn't take event.defaultPrevented into account:
docs/src/modules/components/AppTableOfContents.js:161:      event.defaultPrevented ||
docs/src/modules/components/MarkdownLinks.js:8:    event.defaultPrevented ||
docs/src/pages/guides/migration-v3/migration-v3-fr.md:272:- [Modal] event.defaultPrevented is now ignored. The new logic closes the Modal even if `event.preventDefault()` is called on the key down escape event. `event.preventDefault()` is meant to stop default behaviors like clicking a checkbox to check it, hitting a button to submit a form, and hitting left arrow to move the cursor in a text input etc. Only special HTML elements have these default behaviors. You should use `event.stopPropagation()` if you don't want to trigger an `onClose` event on the modal.
docs/src/pages/guides/migration-v3/migration-v3-de.md:272:- [Modal] event.defaultPrevented is now ignored. Die neue Logik schließt das Modal, auch wenn `event.preventDefault()` beim Ereignis "key down escape" aufgerufen wird. `event.preventDefault()` soll Standardverhalten stoppen, z. B. das Aktivieren eines Kontrollkästchens, das Klicken auf eine Schaltfläche zum Senden eines Formulars und das Drücken des linken Pfeils, um den Cursor in einer Texteingabe zu bewegen usw. Nur spezielle HTML-Elemente weisen dieses Standardverhalten auf. You should use `event.stopPropagation()` if you don't want to trigger an `onClose` event on the modal.
docs/src/pages/guides/migration-v3/migration-v3-ja.md:272:- [Modal] event.defaultPrevented is now ignored. The new logic closes the Modal even if `event.preventDefault()` is called on the key down escape event. `event.preventDefault()` is meant to stop default behaviors like clicking a checkbox to check it, hitting a button to submit a form, and hitting left arrow to move the cursor in a text input etc. Only special HTML elements have these default behaviors. You should use `event.stopPropagation()` if you don't want to trigger an `onClose` event on the modal.
docs/src/pages/guides/migration-v3/migration-v3-zh.md:257:- [Modal] 现在忽略了 event.defaultPrevented。 即使当向下离开事件调用了 `event.preventDefault()`，新的逻辑也会关闭模态框。 `event.preventDefault()` 旨在禁用一些默认的行为，如单击一个复选框来选中它；点击按钮来提交表单；以及点击左键来移除文本输入框的光标等等。 只有一些特殊的HTML元素才具有这些默认的行为。 若您不想触发模态框的 `onClose` 事件，您需要使用 `event.stopPropagation()`。
docs/src/pages/guides/migration-v3/migration-v3-es.md:272:- [Modal] event.defaultPrevented is now ignored. The new logic closes the Modal even if `event.preventDefault()` is called on the key down escape event. `event.preventDefault()` is meant to stop default behaviors like clicking a checkbox to check it, hitting a button to submit a form, and hitting left arrow to move the cursor in a text input etc. Only special HTML elements have these default behaviors. You should use `event.stopPropagation()` if you don't want to trigger an `onClose` event on the modal.
docs/src/pages/guides/migration-v3/migration-v3-ru.md:272:- [Modal] event.defaultPrevented is now ignored. The new logic closes the Modal even if `event.preventDefault()` is called on the key down escape event. `event.preventDefault()` is meant to stop default behaviors like clicking a checkbox to check it, hitting a button to submit a form, and hitting left arrow to move the cursor in a text input etc. Only special HTML elements have these default behaviors. You should use `event.stopPropagation()` if you don't want to trigger an `onClose` event on the modal.
docs/src/pages/guides/migration-v3/migration-v3-pt.md:272:- [Modal] event.defaultPrevented é agora ignorado. A nova lógica fecha o Modal mesmo se `event.preventDefault()` é chamado no evento down da tecla escape (Esc). `event.preventDefault()` destina-se a impedir comportamentos padrão, como clicar em uma caixa de seleção para verificá-lo, apertar um botão para enviar um formulário e pressionar a seta para a esquerda para mover o cursor em uma entrada de texto, etc. Apenas elementos HTML especiais possuem esses comportamentos padrão. Você deve usar `event.stopPropagation()` se você não quer acionar o evento `onClose` no modal.
docs/src/pages/guides/migration-v3/migration-v3.md:287:- [Modal] event.defaultPrevented is now ignored.
docs/src/pages/guides/migration-v3/migration-v3.md:288:  The new logic closes the Modal even if `event.preventDefault()` is called on the key down escape event.
docs/src/pages/guides/migration-v3/migration-v3.md:289:  `event.preventDefault()` is meant to stop default behaviors like clicking a checkbox to check it, hitting a button to submit a form, and hitting left arrow to move the cursor in a text input etc.
packages/material-ui/src/BottomNavigationAction/BottomNavigationAction.d.ts:13:    onClick?: React.ReactEventHandler<any>;
packages/material-ui/src/Modal/Modal.d.ts:14:  disableBackdropClick?: boolean;
packages/material-ui/src/Modal/Modal.d.ts:23:  onBackdropClick?: React.ReactEventHandler<{}>;
packages/material-ui/src/Dialog/Dialog.d.ts:24:  disableBackdropClick?: boolean;
packages/material-ui/src/Dialog/Dialog.d.ts:48:  onBackdropClick?: ModalProps['onBackdropClick'];
packages/material-ui/src/Tab/Tab.d.ts:12:    onClick?: React.EventHandler<any>;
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
import * as path from 'path';
import * as fse from 'fs-extra';
import * as ttp from 'typescript-to-proptypes';
import * as prettier from 'prettier';
import * as globCallback from 'glob';
import { promisify } from 'util';
import * as _ from 'lodash';
import * as yargs from 'yargs';
import { fixBabelGeneratorIssues, fixLineEndings } from '../docs/scripts/helpers';

const glob = promisify(globCallback);

enum GenerateResult {
  Success,
  Skipped,
  NoComponent,
  Failed,
}

const useExternalPropsFromInputBase = [
  'autoComplete',
  'autoFocus',
  'color',
  'defaultValue',
  'disabled',
  'endAdornment',
  'error',
  'id',
  'inputProps',
  'inputRef',
  'margin',
  'name',
  'onChange',
  'placeholder',
  'readOnly',
  'required',
  'rows',
  'rowsMax',
  // TODO: why no rowsMin?
  'startAdornment',
  'value',
];

/**
 * TODO: RESOLVE_BEFORE_MERGE
 * Stop special casing `children`. They have to be implemented by each
 * component individually and need a sensible description. There's no such thing
 * as a default implementation for `children`.
 */

/**
 * A map of components and their props that should be documented
 * but are not used directly in their implementation.
 *
 * TODO: In the future we want to remove them from the API docs in favor
 * of dynamically loading them. At that point this list should be removed.
 * TODO: typecheck values
 */
const useExternalDocumentation: Record<string, string[]> = {
  FilledInput: useExternalPropsFromInputBase,
  Input: useExternalPropsFromInputBase,
  OutlinedInput: useExternalPropsFromInputBase,
  Radio: ['disableRipple', 'id', 'inputProps', 'inputRef', 'required'],
  Switch: [
    'checked',
    'defaultChecked',
    'disabled',
    'disableRipple',
    'edge',
    'id',
    'inputProps',
    'inputRef',
    'onChange',
    'required',
    'value',
  ],
};
/**
 * These are components that use props implemented by external components.
 * Those props have their own JSDOC which we don't want to emit in our docs
 * but do want them to have JSDOC in IntelliSense
 * TODO: In the future we want to ignore external docs on the initial load anyway
 * since they will be fetched dynamically.
 */
const ignoreExternalDocumentation: Record<string, string[]> = {
  Collapse: ['onEnter', 'onEntered', 'onEntering', 'onExit', 'onExiting'],
  Fade: ['onEnter', 'onExit'],
  Grow: ['onEnter', 'onExit'],
  InputBase: ['aria-describedby'],
  Menu: ['PaperProps'],
  Slide: ['onEnter', 'onEntering', 'onExit', 'onExited'],
  Zoom: ['onEnter', 'onExit'],
};

const tsconfig = ttp.loadConfig(path.resolve(__dirname, '../tsconfig.json'));

const prettierConfig = prettier.resolveConfig.sync(process.cwd(), {
  config: path.join(__dirname, '../prettier.config.js'),
});

function isExternalProp(prop: ttp.PropTypeNode, component: ttp.ComponentNode): boolean {
  return Array.from(prop.filenames).some((filename) => filename !== component.propsFilename);
}

async function generateProptypes(
  tsFile: string,
  jsFile: string,
  program: ttp.ts.Program,
): Promise<GenerateResult> {
  const proptypes = ttp.parseFromProgram(tsFile, program, {
    shouldResolveObject: ({ name }) => {
      if (name.toLowerCase().endsWith('classes') || name === 'theme' || name.endsWith('Props')) {
        return false;
      }
      return undefined;
    },
  });

  if (proptypes.body.length === 0) {
    return GenerateResult.NoComponent;
34:    "typescript": "tslint -p tsconfig.json \"src/**/*.{ts,tsx}\""
diff --git a/package.json b/package.json
index b8075a2b6..05d47bec3 100644
--- a/package.json
+++ b/package.json
@@ -58,17 +58,20 @@
     "@testing-library/dom": "^7.0.3",
     "@testing-library/react": "^10.0.1",
     "@testing-library/react-hooks": "3.2.1",
-    "@types/chai": "^4.2.3",
-    "@types/chai-dom": "^0.0.9",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.10.3",
+    "@types/format-util": "^1.0.4",
     "@types/fs-extra": "^8.0.0",
     "@types/glob": "^7.1.1",
     "@types/jsdom": "^16.1.0",
     "@types/lodash": "^4.14.138",
     "@types/mocha": "^7.0.1",
     "@types/prettier": "^2.0.0",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.9.3",
-    "@types/sinon": "^9.0.0",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "argos-cli": "^0.1.2",
     "babel-core": "^7.0.0-bridge.0",
     "babel-eslint": "^10.0.3",
@@ -144,7 +147,6 @@
     "typescript": "^3.8.2",
     "typescript-to-proptypes": "^1.5.0",
     "unist-util-visit": "^2.0.2",
-    "vrtest-mui": "^0.3.3",
     "webpack": "^4.41.0",
     "webpack-cli": "^3.3.9",
     "yargs": "^15.2.0",
import React from 'react';
import { makeStyles } from '@material-ui/core/styles';
import TreeView from '@material-ui/lab/TreeView';
import ExpandMoreIcon from '@material-ui/icons/ExpandMore';
import ChevronRightIcon from '@material-ui/icons/ChevronRight';
import TreeItem from '@material-ui/lab/TreeItem';

const useStyles = makeStyles({
  root: {
    height: 216,
    flexGrow: 1,
    maxWidth: 400,
  },
});

export default function ControlledTreeView() {
  const classes = useStyles();
  const [expanded, setExpanded] = React.useState<string[]>([]);
  const [selected, setSelected] = React.useState<string[]>([]);

  const handleToggle = (event: React.ChangeEvent<{}>, nodeIds: string[]) => {
    setExpanded(nodeIds);
  };

  const handleSelect = (event: React.ChangeEvent<{}>, nodeIds: string[]) => {
    setSelected(nodeIds);
  };

  return (
    <TreeView
      className={classes.root}
      defaultCollapseIcon={<ExpandMoreIcon />}
      defaultExpandIcon={<ChevronRightIcon />}
      expanded={expanded}
      selected={selected}
      onNodeToggle={handleToggle}
      onNodeSelect={handleSelect}
    >
      <TreeItem nodeId="1" label="Applications">
        <TreeItem nodeId="2" label="Calendar" />
        <TreeItem nodeId="3" label="Chrome" />
        <TreeItem nodeId="4" label="Webstorm" />
      </TreeItem>
      <TreeItem nodeId="5" label="Documents">
        <TreeItem nodeId="6" label="Material-UI">
          <TreeItem nodeId="7" label="src">
            <TreeItem nodeId="8" label="index.js" />
            <TreeItem nodeId="9" label="tree-view.js" />
          </TreeItem>
        </TreeItem>
      </TreeItem>
    </TreeView>
  );
}

~~~

**Solver note**

~~~
I'm adding onIconClick and onLabelClick to TreeItem, where preventDefault skips the toggle but keeps focus, selection and onClick, and writing tests first.


~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.test.js",
 "old": "  it('should call onFocus when focused', () => {",
 "new": "  [\n    { prop: 'onLabelClick', target: 'label', otherTarget: 'icon' },\n    { prop: 'onIconClick', target: 'icon', otherTarget: 'label' },\n  ].forEach(({ prop, target, otherTarget }) => {\n    describe(`prop: ${prop}`, () => {\n      function renderTree(itemProps, treeProps) {\n        return render(\n          <TreeView {...treeProps}>\n            <TreeItem\n              nodeId=\"outer\"\n              label={<span data-testid=\"label\">outer</span>}\n              icon={<span data-testid=\"icon\" />}\n              data-testid=\"outer\"\n              {...itemProps}\n            >\n              <TreeItem nodeId=\"inner\" label=\"inner\" data-testid=\"inner\" />\n            </TreeItem>\n          </TreeView>,\n        );\n      }\n\n      it(`should be called only when the ${target} is clicked`, () => {\n        const handler = spy();\n        const { getByTestId, getByText } = renderTree(\n          { [prop]: handler },\n          { defaultExpanded: ['outer'] },\n        );\n\n        fireEvent.click(getByTestId(otherTarget));\n        fireEvent.click(getByTestId(otherTarget));\n        fireEvent.click(getByText('inner'));\n        expect(handler.callCount).to.equal(0);\n\n        fireEvent.click(getByTestId(target));\n        expect(handler.callCount).to.equal(1);\n      });\n\n      it('should still toggle the node when the default is not prevented', () => {\n        const { getByTestId } = renderTree({ [prop]: () => {} });\n\n        fireEvent.click(getByTestId(target));\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'true');\n        fireEvent.click(getByTestId(target));\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'false');\n      });\n\n      it('should not expand nor collapse the node when the default is prevented', () => {\n        const handleNodeToggle = spy();\n        const { getByTestId } = renderTree(\n          { [prop]: (event) => event.preventDefault() },\n          { onNodeToggle: handleNodeToggle },\n        );\n\n        fireEvent.click(getByTestId(target));\n        expect(handleNodeToggle.callCount).to.equal(0);\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'false');\n\n        fireEvent.click(getByTestId(otherTarget));\n        expect(handleNodeToggle.callCount).to.equal(1);\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'true');\n\n        fireEvent.click(getByTestId(target));\n        expect(handleNodeToggle.callCount).to.equal(1);\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'true');\n      });\n\n      it('should still focus, select and call onClick when the default is prevented', () => {\n        const handleClick = spy();\n        const { getByTestId } = renderTree({\n          [prop]: (event) => event.preventDefault(),\n          onClick: handleClick,\n        });\n\n        fireEvent.click(getByTestId(target));\n        expect(handleClick.callCount).to.equal(1);\n        expect(getByTestId('outer')).toHaveFocus();\n        expect(getByTestId('outer')).to.have.attribute('aria-selected', 'true');\n      });\n\n      it('should still toggle with the keyboard when the default is prevented', () => {\n        const { getByTestId } = renderTree({ [prop]: (event) => event.preventDefault() });\n\n        getByTestId('outer').focus();\n        fireEvent.keyDown(document.activeElement, { key: 'Enter' });\n        expect(getByTestId('outer')).to.have.attribute('aria-expanded', 'true');\n      });\n    });\n  });\n\n  it('should call onFocus when focused', () => {"
}
~~~

#### 7. bash

~~~
cd /testbed; NODE_ENV=test npx mocha 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | grep -v "^ *at " | head -70
~~~

**Result 6**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
exit code 0, 6.8s
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
including inaccessible elements by default


  ․․․․․․․․․․․․․․Warning: Unknown event handler property `onLabelClick`. It will be ignored.
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
The above error occurred in the <li> component:
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: Unknown event handler property `onLabelClick`. It will be ignored.
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
The above error occurred in the <li> component:
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: Unknown event handler property `onLabelClick`. It will be ignored.
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper
The above error occurred in the <li> component:
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

Consider adding an error boundary to your tree to customize error handling behavior.
Visit https://fb.me/react-error-boundaries to learn more about error boundaries.
!Warning: Unknown event handler property `onLabelClick`. It will be ignored.
    in li (created by ForwardRef(TreeItem))
    in ForwardRef(TreeItem) (created by WithStyles(ForwardRef(TreeItem)))
    in WithStyles(ForwardRef(TreeItem))
    in ul (created by ForwardRef(TreeView))
    in ForwardRef(TreeView) (created by WithStyles(ForwardRef(TreeView)))
    in WithStyles(ForwardRef(TreeView))
    in Wrapper

~~~

**Assistant**

~~~
The tests fail because the props don't exist yet, as expected. Now the source, types and docs.
~~~

#### 8. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    onFocus,\n    onKeyDown,\n    onMouseDown,\n    TransitionComponent",
 "new": "    onFocus,\n    onIconClick,\n    onKeyDown,\n    onLabelClick,\n    onMouseDown,\n    TransitionComponent"
}
~~~

**Result 8**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "    if (expandable && !(multiple && isExpanded(nodeId))) {",
 "new": "    if (expandable && !event.defaultPrevented && !(multiple && isExpanded(nodeId))) {"
}
~~~

**Result 9**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "        <div className={classes.iconContainer}>{icon}</div>\n        <Typography component=\"div\" className={classes.label}>",
 "new": "        <div onClick={onIconClick} className={classes.iconContainer}>\n          {icon}\n        </div>\n        <Typography onClick={onLabelClick} component=\"div\" className={classes.label}>"
}
~~~

**Result 10**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.js",
 "old": "  onFocus: PropTypes.func,\n  /**\n   * @ignore\n   */\n  onKeyDown: PropTypes.func,\n",
 "new": "  onFocus: PropTypes.func,\n  /**\n   * `onClick` handler for the icon container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.\n   */\n  onIconClick: PropTypes.func,\n  /**\n   * @ignore\n   */\n  onKeyDown: PropTypes.func,\n  /**\n   * `onClick` handler for the label container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.\n   */\n  onLabelClick: PropTypes.func,\n"
}
~~~

**Result 11**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui-lab/src/TreeItem/TreeItem.d.ts",
 "old": "  nodeId: string;\n",
 "new": "  nodeId: string;\n  /**\n   * `onClick` handler for the icon container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.\n   */\n  onIconClick?: React.MouseEventHandler;\n  /**\n   * `onClick` handler for the label container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.\n   */\n  onLabelClick?: React.MouseEventHandler;\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui-lab/src/TreeItem/TreeItem.d.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "docs/pages/api-docs/tree-item.md",
 "old": "| <span class=\"prop-name\">TransitionComponent</span>",
 "new": "| <span class=\"prop-name\">onIconClick</span> | <span class=\"prop-type\">func</span> |  | `onClick` handler for the icon container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called. |\n| <span class=\"prop-name\">onLabelClick</span> | <span class=\"prop-type\">func</span> |  | `onClick` handler for the label container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called. |\n| <span class=\"prop-name\">TransitionComponent</span>"
}
~~~

**Result 13**

~~~
Edited docs/pages/api-docs/tree-item.md (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "docs/src/pages/components/tree-view/tree-view.md",
 "old": "## Rich object\n",
 "new": "### Limit expansion to the icon\n\nBy default, clicking anywhere on a tree item with children expands or collapses it.\nPrevent the default behavior of the label click to only toggle the item when its icon is clicked.\nThe item is still focused and selected.\n\n```jsx\n<TreeItem nodeId=\"1\" label=\"Documents\" onLabelClick={(event) => event.preventDefault()}>\n  <TreeItem nodeId=\"2\" label=\"index.js\" />\n</TreeItem>\n```\n\n## Rich object\n"
}
~~~

**Result 14**

~~~
Edited docs/src/pages/components/tree-view/tree-view.md (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; grep -n \"onBackdropClick\\|onEnter<\" docs/pages/api-docs/{modal,dialog}.md\nNODE_ENV=test npx mocha 'packages/material-ui-lab/src/Tree*/*.test.js' 2>&1 | tail -15\nnpx prettier --check $(git diff --name-only | grep -i tree)\nnpx eslint packages/material-ui-lab/src/TreeItem\n(cd packages/material-ui-lab && time yarn -s typescript 2>&1 | tail -20; npx tsc -p tsconfig.json --noEmit 2>&1 | grep -i \"tree\\|error\" | head)",
 "timeout_s": 600
}
~~~

#### 16. bash

~~~
{
 "command": "rm -rf /tmp/gen; mkdir /tmp/gen; cd /testbed; tar cf - --exclude=node_modules --exclude=.git --exclude=build . | tar xf - -C /tmp/gen; cd /tmp/gen; ln -s /testbed/node_modules node_modules; timeout 400 npx ts-node --skip-project ./scripts/generateProptypes.ts --pattern TreeItem 2>&1 | tail -8; diff packages/material-ui-lab/src/TreeItem/TreeItem.js /testbed/packages/material-ui-lab/src/TreeItem/TreeItem.js && echo same\nmkdir /tmp/gen/out; BABEL_ENV=test __NEXT_EXPORT_TRAILING_SLASH=true timeout 300 npx babel-node ./docs/scripts/buildApi.js ./packages/material-ui-lab/src/TreeItem ./out 2>&1 | tail -5; diff out/tree-item.md /testbed/docs/pages/api-docs/tree-item.md && echo same; cd /testbed; git status --short",
 "timeout_s": 800
}
~~~

**Result 15**

~~~
exit code 124 (went idle without ending and was stopped), 113.2s
docs/pages/api-docs/modal.md:53:| <span class="prop-name">onBackdropClick</span> | <span class="prop-type">func</span> |  | Callback fired when the backdrop is clicked. |
docs/pages/api-docs/dialog.md:40:| <span class="prop-name">onBackdropClick</span> | <span class="prop-type">func</span> |  | Callback fired when the backdrop is clicked. |
docs/pages/api-docs/dialog.md:42:| <span class="prop-name">onEnter</span> | <span class="prop-type">func</span> |  | Callback fired before the dialog enters. |
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
including inaccessible elements by default


  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  94 passing (2s)

Checking formatting...
docs/pages/api-docs/tree-item.md
Code style issues found in the above file(s). Forgot to run Prettier?
warning You don't appear to have an internet connection. Try the --offline flag to use the cache for registry queries.

real	0m7.634s
user	0m10.379s
sys	0m0.896s
../../node_modules/@types/react-dom/index.d.ts(44,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(44,59): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,10): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,36): error TS1005: ',' expected.
../../node_modules/@types/react-dom/index.d.ts(49,75): error TS1005: ',' expected.

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Result 16**

~~~
exit code 0, 16.3s
Only considering declaration files matching /TreeItem/
--- Summary ---
Success: 1
Total: 1
same
Browserslist: caniuse-lite is outdated. Please run:
npx browserslist@latest --update-db
Built markdown docs for TreeItem
same
 M docs/pages/api-docs/tree-item.md
 M docs/src/pages/components/tree-view/tree-view.md
 M package.json
 M packages/material-ui-lab/src/TreeItem/TreeItem.d.ts
 M packages/material-ui-lab/src/TreeItem/TreeItem.js
 M packages/material-ui-lab/src/TreeItem/TreeItem.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Solver note**

~~~
The prop types and API page match the project's generators, but the type-check died on syntax errors in the installed @types/react-dom before reaching our types. I'm checking those separately in the scratch copy.


~~~

#### 17. bash

~~~
{
 "command": "cd /tmp/gen/packages/material-ui-lab; cat > src/TreeItem/check.tsx <<'E'\nimport * as React from 'react';\nimport TreeItem from '@material-ui/lab/TreeItem';\nconst a = <TreeItem nodeId=\"1\" label=\"a\" onLabelClick={(event) => event.preventDefault()} onIconClick={(event: React.MouseEvent) => event.preventDefault()} />;\n// next line must error\nconst b = <TreeItem nodeId=\"1\" onLabelClick=\"x\" />;\nE\ncat > check.json <<'E'\n{\"extends\":\"../../tsconfig.json\",\"compilerOptions\":{\"noEmit\":true,\"types\":[],\"skipLibCheck\":true},\"files\":[\"src/TreeItem/check.tsx\"],\"include\":[]}\nE\ncat > check.js <<'E'\nconst ts=require('typescript');const c=ts.parseJsonConfigFileContent(ts.readConfigFile('check.json',ts.sys.readFile).config,ts.sys,process.cwd());\nconst p=ts.createProgram(c.fileNames,c.options);\nfor(const f of p.getSourceFiles().filter(f=>/TreeItem/.test(f.fileName)))for(const d of p.getSemanticDiagnostics(f))console.log(f.fileName,f.getLineAndCharacterOfPosition(d.start).line+1,ts.flattenDiagnosticMessageText(d.messageText,'\\n'));\nconsole.log(p.getSourceFiles().filter(f=>/TreeItem/.test(f.fileName)).map(f=>f.fileName));\nE\ntimeout 100 node check.js\ncd /testbed/packages/material-ui-lab; timeout 50 ../../node_modules/.bin/tslint -p tsconfig.json \"src/TreeItem/*.ts\" </dev/null; echo tslint $?\ncd /testbed; timeout 50 node_modules/.bin/eslint packages/material-ui-lab/src/TreeItem </dev/null; echo eslint $?; rm -rf /tmp/gen; git diff packages/material-ui-lab/src/TreeItem/TreeItem.js | head -60",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
exit code 0, 12.0s
/tmp/gen/packages/material-ui-lab/src/TreeItem/check.tsx 5 Type 'string' is not assignable to type '((event: MouseEvent<Element, MouseEvent>) => void) | undefined'.
[
  '/tmp/gen/packages/material-ui-lab/src/TreeItem/TreeItem.d.ts',
  '/tmp/gen/packages/material-ui-lab/src/TreeItem/index.d.ts',
  '/tmp/gen/packages/material-ui-lab/src/TreeItem/check.tsx'
]
tslint 0
eslint 0
diff --git a/packages/material-ui-lab/src/TreeItem/TreeItem.js b/packages/material-ui-lab/src/TreeItem/TreeItem.js
index 6b29a4c90..98d6d0971 100644
--- a/packages/material-ui-lab/src/TreeItem/TreeItem.js
+++ b/packages/material-ui-lab/src/TreeItem/TreeItem.js
@@ -93,7 +93,9 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     nodeId,
     onClick,
     onFocus,
+    onIconClick,
     onKeyDown,
+    onLabelClick,
     onMouseDown,
     TransitionComponent = Collapse,
     TransitionProps,
@@ -166,7 +168,7 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
     const multiple = multiSelect && (event.shiftKey || event.ctrlKey || event.metaKey);

     // If already expanded and trying to toggle selection don't close
-    if (expandable && !(multiple && isExpanded(nodeId))) {
+    if (expandable && !event.defaultPrevented && !(multiple && isExpanded(nodeId))) {
       toggleExpansion(event, nodeId);
     }

@@ -386,8 +388,10 @@ const TreeItem = React.forwardRef(function TreeItem(props, ref) {
         onMouseDown={handleMouseDown}
         ref={contentRef}
       >
-        <div className={classes.iconContainer}>{icon}</div>
-        <Typography component="div" className={classes.label}>
+        <div onClick={onIconClick} className={classes.iconContainer}>
+          {icon}
+        </div>
+        <Typography onClick={onLabelClick} component="div" className={classes.label}>
           {label}
         </Typography>
       </div>
@@ -457,10 +461,18 @@ TreeItem.propTypes = {
    * @ignore
    */
   onFocus: PropTypes.func,
+  /**
+   * `onClick` handler for the icon container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.
+   */
+  onIconClick: PropTypes.func,
   /**
    * @ignore
    */
   onKeyDown: PropTypes.func,
+  /**
+   * `onClick` handler for the label container. Call `event.preventDefault()` to prevent `onNodeToggle` from being called.
+   */
+  onLabelClick: PropTypes.func,
   /**
    * @ignore
    */

~~~

**Assistant**

~~~
You can now make a `TreeItem` expand or collapse only when its icon is clicked, by preventing the default on label clicks:

```jsx
<TreeItem nodeId="1" label="Documents" onLabelClick={(event) => event.preventDefault()}>
```

**What changed**
- `TreeItem` has two new props, `onIconClick` and `onLabelClick`. Calling `event.preventDefault()` in either one stops that click from toggling the node or calling `onNodeToggle`.
- The click still focuses and selects the node and calls `onClick`, so you can show the info panel from `onLabelClick` or `onNodeSelect`. Keyboard expansion works as before.
- If you don't use the new props, clicking anywhere on the line still toggles the node.
- I updated the runtime code, prop types, `.d.ts` file and API docs together, and added a short section to the Tree View docs page.

**Worth knowing**
- **Custom content:** if something inside a label or icon, such as a link, already calls `preventDefault()` on click, that click no longer toggles the node.
- **Small gap:** the 4px margin between the icon and the label belongs to neither, so clicking there still toggles the node.

**Checks**
- All 94 TreeItem and TreeView tests pass, including new ones for both props. Lint is clean.
- The prop types and API page match what the project's generators produce.
- A full `tsc` run on the lab package stops at syntax errors in the installed `@types/react-dom`, which this change doesn't touch. I type-checked the `TreeItem` types separately and they are correct.
~~~

Session completed.
