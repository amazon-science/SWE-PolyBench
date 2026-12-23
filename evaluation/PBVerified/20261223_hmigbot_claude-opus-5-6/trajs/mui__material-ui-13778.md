# mui__material-ui-13778

Local evaluation result: resolved.

Submitted patch SHA-256: `09624c9535350d436586e3585ff1faae23e5c54052e197d78f33cc006dff0f5a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5; git status --short | head; ls packages/material-ui/src/Modal; cat packages/material-ui/src/Modal/ModalManager.js; cat packages/material-ui/src/Modal/ModalManager.test.js; git log --oneline -- packages/material-ui/src/Modal/ModalManager.js | head; grep -n '"test\|"lint\|"typescript\|"prettier' package.json
~~~

#### 2. bash

~~~
cd /testbed && cat packages/material-ui/src/Modal/Modal.js; cat packages/material-ui/src/Modal/ModalManager.d.ts; grep -rn "ModalManager\|data\.style\|removeStyle" packages/*/src docs/src --include=*.js --include=*.ts --include=*.tsx -l
~~~

**Result 1**

~~~
exit code 0, 1.4s
550e949ba [docs] Add virtualized table demo (#13786)
f31f65d1d [TextField] Fix textfield label position when empty (#13791)
f99fbe501 [Dialog] Warn if className in PaperProps is set (#13797)
120eef020 [docs] Missing text in docs (#13798)
353c0aedc [docs] Link tags HTML vs JSX (#13775)
 M package.json
 M yarn.lock
?? custom-reporter.js
Modal.d.ts
Modal.js
Modal.test.js
ModalManager.d.ts
ModalManager.js
ModalManager.test.js
index.d.ts
index.js
isOverflowing.js
isOverflowing.test.js
manageAriaHidden.d.ts
manageAriaHidden.js
import css from 'dom-helpers/style';
import getScrollbarSize from 'dom-helpers/util/scrollbarSize';
import ownerDocument from '../utils/ownerDocument';
import isOverflowing from './isOverflowing';
import { ariaHidden, ariaHiddenSiblings } from './manageAriaHidden';

function findIndexOf(data, callback) {
  let idx = -1;
  data.some((item, index) => {
    if (callback(item)) {
      idx = index;
      return true;
    }
    return false;
  });
  return idx;
}

function getPaddingRight(node) {
  return parseInt(css(node, 'paddingRight') || 0, 10);
}

function setContainerStyle(data) {
  const style = { overflow: 'hidden' };

  // We are only interested in the actual `style` here because we will override it.
  data.style = {
    overflow: data.container.style.overflow,
    paddingRight: data.container.style.paddingRight,
  };

  if (data.overflowing) {
    const scrollbarSize = getScrollbarSize();

    // Use computed style, here to get the real padding to add our scrollbar width.
    style.paddingRight = `${getPaddingRight(data.container) + scrollbarSize}px`;

    // .mui-fixed is a global helper.
    const fixedNodes = ownerDocument(data.container).querySelectorAll('.mui-fixed');
    for (let i = 0; i < fixedNodes.length; i += 1) {
      const paddingRight = getPaddingRight(fixedNodes[i]);
      data.prevPaddings.push(paddingRight);
      fixedNodes[i].style.paddingRight = `${paddingRight + scrollbarSize}px`;
    }
  }

  Object.keys(style).forEach(key => {
    data.container.style[key] = style[key];
  });
}

function removeContainerStyle(data) {
  Object.keys(data.style).forEach(key => {
    data.container.style[key] = data.style[key];
  });

  const fixedNodes = ownerDocument(data.container).querySelectorAll('.mui-fixed');
  for (let i = 0; i < fixedNodes.length; i += 1) {
    fixedNodes[i].style.paddingRight = `${data.prevPaddings[i]}px`;
  }
}

/**
 * @ignore - do not document.
 *
 * Proper state managment for containers and the modals in those containers.
 * Simplified, but inspired by react-overlay's ModalManager class.
 * Used by the Modal to ensure proper styling of containers.
 */
class ModalManager {
  constructor(options = {}) {
    const { hideSiblingNodes = true, handleContainerOverflow = true } = options;

    this.hideSiblingNodes = hideSiblingNodes;
    this.handleContainerOverflow = handleContainerOverflow;

    // this.modals[modalIdx] = modal
    this.modals = [];
    // this.data[containerIdx] = {
    //   modals: [],
    //   container,
    //   overflowing,
    //   prevPaddings,
    // }
    this.data = [];
  }

  add(modal, container) {
    let modalIdx = this.modals.indexOf(modal);
    if (modalIdx !== -1) {
      return modalIdx;
    }

    modalIdx = this.modals.length;
    this.modals.push(modal);

    // If the modal we are adding is already in the DOM.
    if (modal.modalRef) {
      ariaHidden(modal.modalRef, false);
    }
    if (this.hideSiblingNodes) {
      ariaHiddenSiblings(container, modal.mountNode, modal.modalRef, true);
    }

    const containerIdx = findIndexOf(this.data, item => item.container === container);
    if (containerIdx !== -1) {
      this.data[containerIdx].modals.push(modal);
      return modalIdx;
    }

    const data = {
      modals: [modal],
      container,
      overflowing: isOverflowing(container),
      prevPaddings: [],
    };

    this.data.push(data);

    return modalIdx;
  }

  mount(modal) {
    const containerIdx = findIndexOf(this.data, item => item.modals.indexOf(modal) !== -1);
    const data = this.data[containerIdx];

    if (!data.style && this.handleContainerOverflow) {
      setContainerStyle(data);
    }
  }

  remove(modal) {
    const modalIdx = this.modals.indexOf(modal);

    if (modalIdx === -1) {
      return modalIdx;
    }

    const containerIdx = findIndexOf(this.data, item => item.modals.indexOf(modal) !== -1);
    const data = this.data[containerIdx];

    data.modals.splice(data.modals.indexOf(modal), 1);
    this.modals.splice(modalIdx, 1);

    // If that was the last modal in a container, clean up the container.
    if (data.modals.length === 0) {
      if (this.handleContainerOverflow) {
        removeContainerStyle(data);
      }

      // In case the modal wasn't in the DOM yet.
      if (modal.modalRef) {
        ariaHidden(modal.modalRef, true);
      }
      if (this.hideSiblingNodes) {
        ariaHiddenSiblings(data.container, modal.mountNode, modal.modalRef, false);
      }
      this.data.splice(containerIdx, 1);
    } else if (this.hideSiblingNodes) {
      // Otherwise make sure the next top modal is visible to a screan reader.
      const nextTop = data.modals[data.modals.length - 1];
      // as soon as a modal is adding its modalRef is undefined. it can't set
      // aria-hidden because the dom element doesn't exist either
      // when modal was unmounted before modalRef gets null
      if (nextTop.modalRef) {
        ariaHidden(nextTop.modalRef, false);
      }
    }

    return modalIdx;
  }

  isTopModal(modal) {
    return !!this.modals.length && this.modals[this.modals.length - 1] === modal;
  }
}

export default ModalManager;
import { assert } from 'chai';
import getScrollbarSize from 'dom-helpers/util/scrollbarSize';
import ModalManager from './ModalManager';

describe('ModalManager', () => {
  let modalManager;
  let container1;

  before(() => {
    modalManager = new ModalManager();
    container1 = document.createElement('div');
    document.body.appendChild(container1);
  });

  after(() => {
    document.body.removeChild(container1);
  });

  it('should add a modal only once', () => {
    const modal = {};
    const modalManager2 = new ModalManager();
    const idx = modalManager2.add(modal, container1);
    modalManager2.mount(modal);
    assert.strictEqual(modalManager2.add(modal, container1), idx);
    modalManager2.remove(modal);
  });

  describe('managing modals', () => {
    let modal1;
    let modal2;
    let modal3;

    before(() => {
      modal1 = { modalRef: document.createElement('div') };
      modal2 = { modalRef: document.createElement('div') };
      modal3 = { modalRef: document.createElement('div') };
    });

    it('should add modal1', () => {
      const idx = modalManager.add(modal1, container1);
      modalManager.mount(modal1);
      assert.strictEqual(idx, 0, 'should be the first modal');
      assert.strictEqual(modalManager.isTopModal(modal1), true);
    });

    it('should add modal2', () => {
      const idx = modalManager.add(modal2, container1);
      assert.strictEqual(idx, 1, 'should be the second modal');
      assert.strictEqual(modalManager.isTopModal(modal2), true);
    });

    it('should add modal3', () => {
      const idx = modalManager.add(modal3, container1);
      assert.strictEqual(idx, 2, 'should be the third modal');
      assert.strictEqual(modalManager.isTopModal(modal3), true);
    });

    it('should remove modal2', () => {
      const idx = modalManager.remove(modal2);
      assert.strictEqual(idx, 1, 'should be the second modal');
    });

    it('should add modal2', () => {
      const idx = modalManager.add(modal2, container1);
      modalManager.mount(modal2);
      assert.strictEqual(idx, 2, 'should be the "third" modal');
      assert.strictEqual(modalManager.isTopModal(modal2), true);
      assert.strictEqual(
        modalManager.isTopModal(modal3),
        false,
        'modal3 should not be the top modal',
      );
    });

    it('should remove modal3', () => {
      const idx = modalManager.remove(modal3);
      assert.strictEqual(idx, 1);
    });

    it('should remove modal2', () => {
      const idx = modalManager.remove(modal2);
      assert.strictEqual(idx, 1);
      assert.strictEqual(modalManager.isTopModal(modal1), true);
    });

    it('should remove modal1', () => {
      const idx = modalManager.remove(modal1);
      assert.strictEqual(idx, 0);
    });

    it('should not do anything', () => {
      const idx = modalManager.remove({ nonExisting: true });
      assert.strictEqual(idx, -1);
    });
  });

  describe('overflow', () => {
    let fixedNode;

    beforeEach(() => {
      fixedNode = document.createElement('div');
      fixedNode.classList.add('mui-fixed');
      fixedNode.style.padding = '14px';
      document.body.appendChild(fixedNode);
      window.innerWidth += 1; // simulate a scrollbar
    });

    afterEach(() => {
      document.body.removeChild(fixedNode);
      window.innerWidth -= 1;
    });

    it('should handle the scroll', () => {
      const modal = {};
      const paddingRightBefore = container1.style.paddingRight;
      modalManager.add(modal, container1);
      modalManager.mount(modal);
      assert.strictEqual(container1.style.overflow, 'hidden');
      assert.strictEqual(container1.style.paddingRight, `${getScrollbarSize()}px`);
      assert.strictEqual(fixedNode.style.paddingRight, `${14 + getScrollbarSize()}px`);
      modalManager.remove(modal);
      assert.strictEqual(container1.style.overflow, '');
      assert.strictEqual(container1.style.paddingRight, paddingRightBefore);
      assert.strictEqual(fixedNode.style.paddingRight, '14px');
    });
  });

  describe('multi container', () => {
    let container3;
    let container4;

    beforeEach(() => {
      container3 = document.createElement('div');
      document.body.appendChild(container3);
      container3.appendChild(document.createElement('div'));

      container4 = document.createElement('div');
      document.body.appendChild(container4);
      container4.appendChild(document.createElement('div'));
    });

    it('should work will multiple containers', () => {
      modalManager = new ModalManager();
      const modal1 = {};
      const modal2 = {};
      modalManager.add(modal1, container3);
      modalManager.mount(modal1);
      assert.strictEqual(container3.children[0].getAttribute('aria-hidden'), 'true');

      modalManager.add(modal2, container4);
      modalManager.mount(modal2);
      assert.strictEqual(container4.children[0].getAttribute('aria-hidden'), 'true');

      modalManager.remove(modal2);
      assert.strictEqual(container4.children[0].getAttribute('aria-hidden'), null);

      modalManager.remove(modal1);
      assert.strictEqual(container3.children[0].getAttribute('aria-hidden'), null);
    });

    afterEach(() => {
      document.body.removeChild(container3);
      document.body.removeChild(container4);
    });
  });

  describe('container aria-hidden', () => {
    let modalRef1;
    let container2;

    beforeEach(() => {
      container2 = document.createElement('div');
      document.body.appendChild(container2);

      modalRef1 = document.createElement('div');
      container2.appendChild(modalRef1);

      modalManager = new ModalManager();
    });

    afterEach(() => {
      document.body.removeChild(container2);
    });

    it('should not contain aria-hidden on modal', () => {
      const modal2 = document.createElement('div');
      modal2.setAttribute('aria-hidden', 'true');

      assert.strictEqual(modal2.getAttribute('aria-hidden'), 'true');
      modalManager.add({ modalRef: modal2 }, container2);
      assert.strictEqual(modal2.getAttribute('aria-hidden'), null);
    });

    it('should add aria-hidden to container siblings', () => {
      modalManager.add({}, container2);
      assert.strictEqual(container2.children[0].getAttribute('aria-hidden'), 'true');
    });

    it('should add aria-hidden to previous modals', () => {
      const modal2 = document.createElement('div');
      const modal3 = document.createElement('div');

      container2.appendChild(modal2);
      container2.appendChild(modal3);

      modalManager.add({ modalRef: modal2 }, container2);
      // Simulate the main React DOM true.
      assert.strictEqual(container2.children[0].getAttribute('aria-hidden'), 'true');
      assert.strictEqual(container2.children[1].getAttribute('aria-hidden'), null);

      modalManager.add({ modalRef: modal3 }, container2);
      assert.strictEqual(container2.children[0].getAttribute('aria-hidden'), 'true');
      assert.strictEqual(container2.children[1].getAttribute('aria-hidden'), 'true');
      assert.strictEqual(container2.children[2].getAttribute('aria-hidden'), null);
    });

    it('should remove aria-hidden on siblings', () => {
      const modal = { modalRef: container2.children[0] };

      modalManager.add(modal, container2);
      modalManager.mount(modal);
      assert.strictEqual(container2.children[0].getAttribute('aria-hidden'), null);
      modalManager.remove(modal, container2);
      assert.strictEqual(container2.children[0].getAttribute('aria-hidden'), 'true');
    });
  });
});
cd9c7309d [Modal] Fix concurrency regression (#13743)
61d858e20 [Modal] Fix the close jump on Windows (#13674)
926e76dc2 [Modal] Fix arial and focus logic (#13389)
06967ec3b [docs] Set the infrastructure for a full page demo (#13314)
f1c6f9867 [ModalManager] Fix aria hidden of modal current node (#13082)
5eee984cb [docs] Fix some broken links (#12107)
a1c5eafcb [ClickAwayListener] Handle null child (#11955)
a423d45bb [ModalManager] Small refactor for #8741
3e4854b39 [core] Move to the packages structure (#11033)
37:    "lint": "eslint . --cache --report-unused-disable-directives && echo \"eslint: no lint errors\"",
38:    "lint:fix": "eslint . --cache --fix && echo \"eslint: no lint errors\"",
39:    "prettier": "yarn babel-node ./scripts/prettier.js",
40:    "prettier:all": "yarn babel-node ./scripts/prettier.js write",
44:    "test": "yarn lint && yarn typescript && yarn test:coverage",
45:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js'",
46:    "test:watch": "yarn test:unit --watch",
47:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' && nyc report -r lcovonly",
48:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' && nyc report --reporter=html",
49:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
50:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
51:    "typescript": "tslint -p tsconfig.json \"packages/*/{src,test}/**/*.{ts,tsx}\"",
137:    "prettier": "^1.8.2",
172:    "typescript": "^3.0.0",

~~~

**Result 2**

~~~
exit code 0, 0.4s
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import warning from 'warning';
import keycode from 'keycode';
import ownerDocument from '../utils/ownerDocument';
import RootRef from '../RootRef';
import Portal from '../Portal';
import { createChainedFunction } from '../utils/helpers';
import withStyles from '../styles/withStyles';
import ModalManager from './ModalManager';
import Backdrop from '../Backdrop';
import { ariaHidden } from './manageAriaHidden';

function getContainer(container, defaultContainer) {
  container = typeof container === 'function' ? container() : container;
  return ReactDOM.findDOMNode(container) || defaultContainer;
}

function getHasTransition(props) {
  return props.children ? props.children.props.hasOwnProperty('in') : false;
}

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {
    position: 'fixed',
    zIndex: theme.zIndex.modal,
    right: 0,
    bottom: 0,
    top: 0,
    left: 0,
  },
  /* Styles applied to the root element if the `Modal` has exited. */
  hidden: {
    visibility: 'hidden',
  },
});

/* istanbul ignore if */
if (process.env.NODE_ENV !== 'production' && !React.createContext) {
  throw new Error('Material-UI: react@16.3.0 or greater is required.');
}

/**
 * This component shares many concepts with [react-overlays](https://react-bootstrap.github.io/react-overlays/#modals).
 */
class Modal extends React.Component {
  mounted = false;

  constructor(props) {
    super();
    this.state = {
      exited: !props.open,
    };
  }

  componentDidMount() {
    this.mounted = true;
    if (this.props.open) {
      this.handleOpen();
    }
  }

  componentDidUpdate(prevProps) {
    if (prevProps.open && !this.props.open) {
      this.handleClose();
    } else if (!prevProps.open && this.props.open) {
      this.lastFocus = ownerDocument(this.mountNode).activeElement;
      this.handleOpen();
    }
  }

  componentWillUnmount() {
    this.mounted = false;

    if (this.props.open || (getHasTransition(this.props) && !this.state.exited)) {
      this.handleClose();
    }
  }

  static getDerivedStateFromProps(nextProps) {
    if (nextProps.open) {
      return {
        exited: false,
      };
    }

    if (!getHasTransition(nextProps)) {
      // Otherwise let handleExited take care of marking exited.
      return {
        exited: true,
      };
    }

    return null;
  }

  handleOpen = () => {
    const doc = ownerDocument(this.mountNode);
    const container = getContainer(this.props.container, doc.body);

    this.props.manager.add(this, container);
    doc.addEventListener('keydown', this.handleDocumentKeyDown);
    doc.addEventListener('focus', this.enforceFocus, true);

    if (this.dialogRef) {
      this.handleOpened();
    }
  };

  handleRendered = () => {
    if (this.props.onRendered) {
      this.props.onRendered();
    }

    if (this.props.open) {
      this.handleOpened();
    } else {
      ariaHidden(this.modalRef, true);
    }
  };

  handleOpened = () => {
    this.autoFocus();
    this.props.manager.mount(this);

    // Fix a bug on Chrome where the scroll isn't initially 0.
    this.modalRef.scrollTop = 0;
  };

  handleClose = () => {
    this.props.manager.remove(this);

    const doc = ownerDocument(this.mountNode);
    doc.removeEventListener('keydown', this.handleDocumentKeyDown);
    doc.removeEventListener('focus', this.enforceFocus, true);

    this.restoreLastFocus();
  };

  handleExited = () => {
    this.setState({ exited: true });
  };

  handleBackdropClick = event => {
    if (event.target !== event.currentTarget) {
      return;
    }

    if (this.props.onBackdropClick) {
      this.props.onBackdropClick(event);
    }

    if (!this.props.disableBackdropClick && this.props.onClose) {
      this.props.onClose(event, 'backdropClick');
    }
  };

  handleDocumentKeyDown = event => {
    // Ignore events that have been `event.preventDefault()` marked.
    if (keycode(event) !== 'esc' || !this.isTopModal() || event.defaultPrevented) {
      return;
    }

    if (this.props.onEscapeKeyDown) {
      this.props.onEscapeKeyDown(event);
    }

    if (!this.props.disableEscapeKeyDown && this.props.onClose) {
      this.props.onClose(event, 'escapeKeyDown');
    }
  };

  enforceFocus = () => {
    // The Modal might not already be mounted.
    if (!this.isTopModal() || this.props.disableEnforceFocus || !this.mounted || !this.dialogRef) {
      return;
    }

    const currentActiveElement = ownerDocument(this.mountNode).activeElement;

    if (!this.dialogRef.contains(currentActiveElement)) {
      this.dialogRef.focus();
    }
  };

  handlePortalRef = ref => {
    this.mountNode = ref ? ref.getMountNode() : ref;
  };

  handleModalRef = ref => {
    this.modalRef = ref;
  };

  onRootRef = ref => {
    this.dialogRef = ref;
  };

  autoFocus() {
    // We might render an empty child.
    if (this.props.disableAutoFocus || !this.dialogRef) {
      return;
    }

    const currentActiveElement = ownerDocument(this.mountNode).activeElement;

    if (!this.dialogRef.contains(currentActiveElement)) {
      if (!this.dialogRef.hasAttribute('tabIndex')) {
        warning(
          false,
          [
            'Material-UI: the modal content node does not accept focus.',
            'For the benefit of assistive technologies, ' +
              'the tabIndex of the node is being set to "-1".',
          ].join('\n'),
        );
        this.dialogRef.setAttribute('tabIndex', -1);
      }

      this.lastFocus = currentActiveElement;
      this.dialogRef.focus();
    }
  }

  restoreLastFocus() {
    if (this.props.disableRestoreFocus || !this.lastFocus) {
      return;
    }

    // Not all elements in IE 11 have a focus method.
    // Because IE 11 market share is low, we accept the restore focus being broken
    // and we silent the issue.
    if (this.lastFocus.focus) {
      this.lastFocus.focus();
    }

    this.lastFocus = null;
  }

  isTopModal() {
    return this.props.manager.isTopModal(this);
  }

  render() {
    const {
      BackdropComponent,
      BackdropProps,
      children,
      classes,
      className,
      container,
      disableAutoFocus,
      disableBackdropClick,
      disableEnforceFocus,
      disableEscapeKeyDown,
      disablePortal,
      disableRestoreFocus,
      hideBackdrop,
      keepMounted,
      manager,
      onBackdropClick,
      onClose,
      onEscapeKeyDown,
      onRendered,
      open,
      ...other
    } = this.props;
    const { exited } = this.state;
    const hasTransition = getHasTransition(this.props);

    if (!keepMounted && !open && (!hasTransition || exited)) {
      return null;
    }

    const childProps = {};

    // It's a Transition like component
    if (hasTransition) {
      childProps.onExited = createChainedFunction(this.handleExited, children.props.onExited);
    }

    if (children.props.role === undefined) {
      childProps.role = children.props.role || 'document';
    }

    if (children.props.tabIndex === undefined) {
      childProps.tabIndex = children.props.tabIndex || '-1';
    }

    return (
      <Portal
        ref={this.handlePortalRef}
        container={container}
        disablePortal={disablePortal}
        onRendered={this.handleRendered}
      >
        <div
          data-mui-test="Modal"
          ref={this.handleModalRef}
          className={classNames('mui-fixed', classes.root, className, {
            [classes.hidden]: exited,
          })}
          {...other}
        >
          {hideBackdrop ? null : (
            <BackdropComponent open={open} onClick={this.handleBackdropClick} {...BackdropProps} />
          )}
          <RootRef rootRef={this.onRootRef}>{React.cloneElement(children, childProps)}</RootRef>
        </div>
      </Portal>
    );
  }
}

Modal.propTypes = {
  /**
   * A backdrop component. This property enables custom backdrop rendering.
   */
  BackdropComponent: PropTypes.oneOfType([PropTypes.string, PropTypes.func, PropTypes.object]),
  /**
   * Properties applied to the [`Backdrop`](/api/backdrop/) element.
   */
  BackdropProps: PropTypes.object,
  /**
   * A single child content element.
   */
  children: PropTypes.element,
  /**
   * Override or extend the styles applied to the component.
   * See [CSS API](#css-api) below for more details.
   */
  classes: PropTypes.object.isRequired,
  /**
   * @ignore
   */
  className: PropTypes.string,
  /**
   * A node, component instance, or function that returns either.
   * The `container` will have the portal children appended to it.
   */
  container: PropTypes.oneOfType([PropTypes.object, PropTypes.func]),
  /**
   * If `true`, the modal will not automatically shift focus to itself when it opens, and
   * replace it to the last focused element when it closes.
   * This also works correctly with any modal children that have the `disableAutoFocus` prop.
   *
   * Generally this should never be set to `true` as it makes the modal less
   * accessible to assistive technologies, like screen readers.
   */
  disableAutoFocus: PropTypes.bool,
  /**
   * If `true`, clicking the backdrop will not fire any callback.
   */
  disableBackdropClick: PropTypes.bool,
  /**
   * If `true`, the modal will not prevent focus from leaving the modal while open.
   *
   * Generally this should never be set to `true` as it makes the modal less
   * accessible to assistive technologies, like screen readers.
   */
  disableEnforceFocus: PropTypes.bool,
  /**
   * If `true`, hitting escape will not fire any callback.
   */
  disableEscapeKeyDown: PropTypes.bool,
  /**
   * Disable the portal behavior.
   * The children stay within it's parent DOM hierarchy.
   */
  disablePortal: PropTypes.bool,
  /**
   * If `true`, the modal will not restore focus to previously focused element once
   * modal is hidden.
   */
  disableRestoreFocus: PropTypes.bool,
  /**
   * If `true`, the backdrop is not rendered.
   */
  hideBackdrop: PropTypes.bool,
  /**
   * Always keep the children in the DOM.
   * This property can be useful in SEO situation or
   * when you want to maximize the responsiveness of the Modal.
   */
  keepMounted: PropTypes.bool,
  /**
   * A modal manager used to track and manage the state of open
   * Modals. This enables customizing how modals interact within a container.
   */
  manager: PropTypes.object,
  /**
   * Callback fired when the backdrop is clicked.
   */
  onBackdropClick: PropTypes.func,
  /**
   * Callback fired when the component requests to be closed.
   * The `reason` parameter can optionally be used to control the response to `onClose`.
   *
   * @param {object} event The event source of the callback
   * @param {string} reason Can be:`"escapeKeyDown"`, `"backdropClick"`
   */
  onClose: PropTypes.func,
  /**
   * Callback fired when the escape key is pressed,
   * `disableEscapeKeyDown` is false and the modal is in focus.
   */
  onEscapeKeyDown: PropTypes.func,
  /**
   * Callback fired once the children has been mounted into the `container`.
   * It signals that the `open={true}` property took effect.
   */
  onRendered: PropTypes.func,
  /**
   * If `true`, the modal is open.
   */
  open: PropTypes.bool.isRequired,
};

Modal.defaultProps = {
  BackdropComponent: Backdrop,
  disableAutoFocus: false,
  disableBackdropClick: false,
  disableEnforceFocus: false,
  disableEscapeKeyDown: false,
  disablePortal: false,
  disableRestoreFocus: false,
  hideBackdrop: false,
  keepMounted: false,
  // Modals don't open on the server so this won't conflict with concurrent requests.
  manager: new ModalManager(),
};

export default withStyles(styles, { flip: false, name: 'MuiModal' })(Modal);
declare class ModalManager {
  constructor(opts?: { hideSiblingNodes?: boolean; handleContainerOverflow?: boolean });
  add(modal: any, container: any): number;
  remove(modal: any): void;
  isTopModal(modal: any): boolean;
}

export default ModalManager;
packages/material-ui-styles/src/withStyles.js
packages/material-ui/src/index.d.ts
packages/material-ui/src/index.js
packages/material-ui/src/styles/withStyles.js
packages/material-ui/src/Modal/index.d.ts
packages/material-ui/src/Modal/Modal.d.ts
packages/material-ui/src/Modal/index.js
packages/material-ui/src/Modal/ModalManager.js
packages/material-ui/src/Modal/ModalManager.test.js
packages/material-ui/src/Modal/ModalManager.d.ts
packages/material-ui/src/Modal/Modal.js

~~~

#### 3. bash

~~~
cd /testbed && sed -n 1,60p packages/material-ui/src/Modal/Modal.test.js; echo -----; sed -n '/keepMounted/,$p' packages/material-ui/src/Modal/Modal.test.js; cat packages/material-ui/src/Portal/Portal.js packages/material-ui/src/Modal/manageAriaHidden.js; git show cd9c7309d --stat -p | head -300
~~~

#### 4. bash

~~~
cd /testbed && cat test/mocha.opts; NODE_ENV=test npx mocha 'packages/material-ui/src/{Modal,Portal,Popover,Menu,Dialog,Drawer}/*.test.js' 2>&1 | tail -30
~~~

**Result 3**

~~~
exit code 0, 0.8s
import React from 'react';
import { assert } from 'chai';
import { spy, stub } from 'sinon';
import PropTypes from 'prop-types';
import keycode from 'keycode';
import consoleErrorMock from 'test/utils/consoleErrorMock';
import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
import Fade from '../Fade';
import Portal from '../Portal';
import Backdrop from '../Backdrop';
import Modal from './Modal';

describe('<Modal />', () => {
  let shallow;
  let mount;
  let classes;
  const ModalNaked = unwrap(Modal);

  before(() => {
    shallow = createShallow({ dive: true, disableLifecycleMethods: true });
    classes = getClasses(<Modal open={false} />);
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render null by default', () => {
    const wrapper = shallow(
      <Modal open={false}>
        <p>Hello World</p>
      </Modal>,
    );
    assert.strictEqual(wrapper.type(), null, 'should be null');
  });

  describe('prop: open', () => {
    it('should render the modal div inside the portal', () => {
      const wrapper = mount(
        <ModalNaked classes={classes} open data-my-prop="woofModal">
          <p>Hello World</p>
        </ModalNaked>,
      );
      assert.strictEqual(wrapper.childAt(0).name(), 'Portal');
      const modal = wrapper
        .childAt(0)
        .childAt(0)
        .childAt(0);
      assert.strictEqual(modal.type(), 'div');
      assert.strictEqual(modal.hasClass(classes.root), true);
    });
  });

  describe('backdrop', () => {
    let wrapper;

    beforeEach(() => {
      wrapper = shallow(
        <Modal open id="modal">
-----
  describe('prop: keepMounted', () => {
    it('should keep the children in the DOM', () => {
      const children = <p>Hello World</p>;
      const wrapper = shallow(
        <Modal keepMounted open={false}>
          <div>{children}</div>
        </Modal>,
      );
      assert.strictEqual(wrapper.contains(children), true);
    });

    it('should not keep the children in the DOM', () => {
      const children = <p>Hello World</p>;
      const wrapper = shallow(
        <Modal open={false}>
          <div>{children}</div>
        </Modal>,
      );
      assert.strictEqual(wrapper.contains(children), false);
    });

    it('should mount', () => {
      mount(
        <Modal keepMounted open={false}>
          <div />
        </Modal>,
      );
      const modalNode = document.querySelector('[data-mui-test="Modal"]');
      assert.strictEqual(modalNode.getAttribute('aria-hidden'), 'true');
    });
  });

  describe('prop: onExited', () => {
    it('should avoid concurrency issue by chaining internal with the public API', () => {
      const handleExited = spy();
      const wrapper = mount(
        <ModalNaked classes={{}} open>
          <Fade in onExited={handleExited}>
            <div />
          </Fade>
        </ModalNaked>,
      );
      wrapper.setProps({
        open: false,
      });
      wrapper
        .find('Transition')
        .at(1)
        .props()
        .onExited();
      assert.strictEqual(handleExited.callCount, 1);
      assert.strictEqual(wrapper.state().exited, true);
    });

    it('should not rely on the internal backdrop events', () => {
      const wrapper = shallow(
        <Modal open>
          <div />
        </Modal>,
      );
      assert.strictEqual(wrapper.state().exited, false);
      wrapper.setProps({
        open: false,
      });
      assert.strictEqual(wrapper.state().exited, true);
    });
  });

  describe('focus', () => {
    let focusContainer = null;
    let wrapper;

    beforeEach(() => {
      focusContainer = document.createElement('div');
      focusContainer.tabIndex = 0;
      focusContainer.className = 'focus-container';
      document.body.appendChild(focusContainer);
      focusContainer.focus();
      assert.strictEqual(document.activeElement, focusContainer);
      consoleErrorMock.spy();
    });

    afterEach(() => {
      consoleErrorMock.reset();
      wrapper.unmount();
      document.body.removeChild(focusContainer);
    });

    it('should focus on the modal when it is opened', () => {
      wrapper = mount(
        <Modal open>
          <div className="modal">Foo</div>
        </Modal>,
      );
      assert.strictEqual(document.activeElement.className, 'modal');
      wrapper.setProps({ open: false });
      assert.strictEqual(document.activeElement, focusContainer);
    });

    it('should keep focus on the modal when it is closed', () => {
      wrapper = mount(
        <Modal open disableRestoreFocus>
          <div className="modal">Foo</div>
        </Modal>,
      );
      assert.strictEqual(document.activeElement.className, 'modal');
      wrapper.setProps({ open: false });
      assert.strictEqual(document.activeElement.tagName, 'BODY');
    });

    it('should not focus on the modal when disableAutoFocus is true', () => {
      wrapper = mount(
        <Modal open disableAutoFocus>
          <div>Foo</div>
        </Modal>,
      );
      assert.strictEqual(document.activeElement, focusContainer);
    });

    it('should not focus modal when child has focus', () => {
      wrapper = mount(
        <Modal open>
          <div>
            <input autoFocus />
          </div>
        </Modal>,
      );
      assert.strictEqual(document.activeElement, document.querySelector('input'));
    });

    it('should return focus to the modal', () => {
      wrapper = mount(
        <Modal open>
          <div className="modal">
            <input autoFocus />
          </div>
        </Modal>,
      );

      assert.strictEqual(document.activeElement, document.querySelector('input'));
      focusContainer.focus();
      assert.strictEqual(document.activeElement.className, 'modal');
    });

    it('should not return focus to the modal when disableEnforceFocus is true', () => {
      wrapper = mount(
        <Modal open disableEnforceFocus>
          <div className="modal">
            <input autoFocus />
          </div>
        </Modal>,
      );

      assert.strictEqual(document.activeElement, document.querySelector('input'));
      focusContainer.focus();
      assert.strictEqual(document.activeElement.className, 'focus-container');
    });

    it('should warn if the modal content is not focusable', () => {
      const Dialog = () => <div />;

      wrapper = mount(
        <Modal open>
          <Dialog />
        </Modal>,
      );
      assert.strictEqual(consoleErrorMock.callCount(), 1);
      assert.match(consoleErrorMock.args()[0][0], /the modal content node does not accept focus/);
    });

    it('should not attempt to focus nonexistent children', () => {
      const Dialog = () => null;

      wrapper = mount(
        <Modal open>
          <Dialog />
        </Modal>,
      );
    });
  });

  describe('prop: onRendered', () => {
    it('should fire', () => {
      const handleRendered = spy();
      mount(
        <Modal open onRendered={handleRendered}>
          <div />
        </Modal>,
      );
      assert.strictEqual(handleRendered.callCount, 1);
    });
  });

  describe('two modal at the same time', () => {
    it('should open and close', () => {
      const TestCase = props => (
        <React.Fragment>
          <Modal open={props.open}>
            <div>Hello</div>
          </Modal>
          <Modal open={props.open}>
            <div>World</div>
          </Modal>
        </React.Fragment>
      );

      TestCase.propTypes = {
        open: PropTypes.bool,
      };

      const wrapper = mount(<TestCase open={false} />);
      assert.strictEqual(document.body.style.overflow, '');
      wrapper.setProps({ open: true });
      assert.strictEqual(document.body.style.overflow, 'hidden');
      wrapper.setProps({ open: false });
      assert.strictEqual(document.body.style.overflow, '');
    });
  });
});
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import ownerDocument from '../utils/ownerDocument';
import { exactProp } from '@material-ui/utils';

function getContainer(container, defaultContainer) {
  container = typeof container === 'function' ? container() : container;
  return ReactDOM.findDOMNode(container) || defaultContainer;
}

function getOwnerDocument(element) {
  return ownerDocument(ReactDOM.findDOMNode(element));
}

/**
 * Portals provide a first-class way to render children into a DOM node
 * that exists outside the DOM hierarchy of the parent component.
 */
class Portal extends React.Component {
  componentDidMount() {
    this.setMountNode(this.props.container);

    // Only rerender if needed
    if (!this.props.disablePortal) {
      this.forceUpdate(this.props.onRendered);
    }
  }

  componentDidUpdate(prevProps) {
    if (
      prevProps.container !== this.props.container ||
      prevProps.disablePortal !== this.props.disablePortal
    ) {
      this.setMountNode(this.props.container);

      // Only rerender if needed
      if (!this.props.disablePortal) {
        this.forceUpdate(this.props.onRendered);
      }
    }
  }

  componentWillUnmount() {
    this.mountNode = null;
  }

  setMountNode(container) {
    if (this.props.disablePortal) {
      this.mountNode = ReactDOM.findDOMNode(this).parentElement;
      return;
    }

    this.mountNode = getContainer(container, getOwnerDocument(this).body);
  }

  /**
   * @public
   */
  getMountNode = () => {
    return this.mountNode;
  };

  render() {
    const { children, disablePortal } = this.props;

    if (disablePortal) {
      return children;
    }

    return this.mountNode ? ReactDOM.createPortal(children, this.mountNode) : null;
  }
}

Portal.propTypes = {
  /**
   * The children to render into the `container`.
   */
  children: PropTypes.node.isRequired,
  /**
   * A node, component instance, or function that returns either.
   * The `container` will have the portal children appended to it.
   * By default, it uses the body of the top-level document object,
   * so it's simply `document.body` most of the time.
   */
  container: PropTypes.oneOfType([PropTypes.object, PropTypes.func]),
  /**
   * Disable the portal behavior.
   * The children stay within it's parent DOM hierarchy.
   */
  disablePortal: PropTypes.bool,
  /**
   * Callback fired once the children has been mounted into the `container`.
   */
  onRendered: PropTypes.func,
};

Portal.defaultProps = {
  disablePortal: false,
};

Portal.propTypes = exactProp(Portal.propTypes);

export default Portal;
const BLACKLIST = ['template', 'script', 'style'];

function isHidable(node) {
  return node.nodeType === 1 && BLACKLIST.indexOf(node.tagName.toLowerCase()) === -1;
}

function siblings(container, mount, currentNode, callback) {
  const blacklist = [mount, currentNode];

  [].forEach.call(container.children, node => {
    if (blacklist.indexOf(node) === -1 && isHidable(node)) {
      callback(node);
    }
  });
}

export function ariaHidden(node, show) {
  if (show) {
    node.setAttribute('aria-hidden', 'true');
  } else {
    node.removeAttribute('aria-hidden');
  }
}

export function ariaHiddenSiblings(container, mountNode, currentNode, show) {
  siblings(container, mountNode, currentNode, node => ariaHidden(node, show));
}
commit cd9c7309d4c4e09a9f9321ebf2d16fe2c1a08653
Author: [author removed]
Date:   Fri Nov 30 00:53:16 2018 +0100

    [Modal] Fix concurrency regression (#13743)
---
 packages/material-ui/src/Modal/Modal.test.js   | 27 ++++++++++++++++++++++++++
 packages/material-ui/src/Modal/ModalManager.js |  2 +-
 2 files changed, 28 insertions(+), 1 deletion(-)

diff --git a/packages/material-ui/src/Modal/Modal.test.js b/packages/material-ui/src/Modal/Modal.test.js
index 296d42631..5816e288c 100644
--- a/packages/material-ui/src/Modal/Modal.test.js
+++ b/packages/material-ui/src/Modal/Modal.test.js
@@ -1,6 +1,7 @@
 import React from 'react';
 import { assert } from 'chai';
 import { spy, stub } from 'sinon';
+import PropTypes from 'prop-types';
 import keycode from 'keycode';
 import consoleErrorMock from 'test/utils/consoleErrorMock';
 import { createShallow, createMount, getClasses, unwrap } from '@material-ui/core/test-utils';
@@ -514,4 +515,30 @@ describe('<Modal />', () => {
       assert.strictEqual(handleRendered.callCount, 1);
     });
   });
+
+  describe('two modal at the same time', () => {
+    it('should open and close', () => {
+      const TestCase = props => (
+        <React.Fragment>
+          <Modal open={props.open}>
+            <div>Hello</div>
+          </Modal>
+          <Modal open={props.open}>
+            <div>World</div>
+          </Modal>
+        </React.Fragment>
+      );
+
+      TestCase.propTypes = {
+        open: PropTypes.bool,
+      };
+
+      const wrapper = mount(<TestCase open={false} />);
+      assert.strictEqual(document.body.style.overflow, '');
+      wrapper.setProps({ open: true });
+      assert.strictEqual(document.body.style.overflow, 'hidden');
+      wrapper.setProps({ open: false });
+      assert.strictEqual(document.body.style.overflow, '');
+    });
+  });
 });
diff --git a/packages/material-ui/src/Modal/ModalManager.js b/packages/material-ui/src/Modal/ModalManager.js
index 3ac37777d..eac18c250 100644
--- a/packages/material-ui/src/Modal/ModalManager.js
+++ b/packages/material-ui/src/Modal/ModalManager.js
@@ -124,7 +124,7 @@ class ModalManager {
     const containerIdx = findIndexOf(this.data, item => item.modals.indexOf(modal) !== -1);
     const data = this.data[containerIdx];

-    if (data.modals.length === 1 && this.handleContainerOverflow) {
+    if (!data.style && this.handleContainerOverflow) {
       setContainerStyle(data);
     }
   }

~~~

**Result 4**

~~~
exit code 0, 24.9s
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Portal/Portal.test.js:185:14)
      at processImmediate (node:internal/timers:466:21)

  10) <Portal />
       mount
         should change container on prop change:
     TypeError: Cannot read properties of null (reading 'parentNode')
      at Context.<anonymous> (packages/material-ui/src/Portal/Portal.test.js:212:26)
      at processImmediate (node:internal/timers:466:21)

  11) <Portal />
       mount
         should call onRendered:

      AssertionError: expected 0 to equal 1
      + expected - actual

      -0
      +1

      at Context.strictEqual (packages/material-ui/src/Portal/Portal.test.js:224:14)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 5. bash

~~~
cd /testbed && for d in Modal/Modal Modal/ModalManager Portal/Portal; do echo "== $d"; NODE_ENV=test npx mocha packages/material-ui/src/$d.test.js 2>&1 | grep -A40 "passing"|head -60; done; git diff | head -40; ls packages/material-ui/build 2>&1 | head -3
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Modal/ModalManager.test.js",
 "old": "  describe('managing modals', () => {",
 "new": "  describe('closed before being mounted', () => {\n    let container;\n\n    beforeEach(() => {\n      container = document.createElement('div');\n      container.style.overflow = 'scroll';\n      container.style.paddingRight = '20px';\n      container.appendChild(document.createElement('div'));\n      document.body.appendChild(container);\n    });\n\n    afterEach(() => {\n      document.body.removeChild(container);\n    });\n\n    it('should remove a modal that was never mounted', () => {\n      const modal = {};\n      const manager = new ModalManager();\n      assert.strictEqual(manager.add(modal, container), 0);\n      assert.strictEqual(container.children[0].getAttribute('aria-hidden'), 'true');\n      assert.strictEqual(manager.remove(modal), 0);\n      assert.strictEqual(container.style.overflow, 'scroll');\n      assert.strictEqual(container.style.paddingRight, '20px');\n      assert.strictEqual(container.children[0].getAttribute('aria-hidden'), null);\n      assert.strictEqual(manager.isTopModal(modal), false);\n    });\n\n    it('should remove several modals that were never mounted', () => {\n      const modal1 = {};\n      const modal2 = {};\n      const manager = new ModalManager();\n      manager.add(modal1, container);\n      manager.add(modal2, container);\n      assert.strictEqual(manager.remove(modal1), 0);\n      assert.strictEqual(manager.remove(modal2), 0);\n      assert.strictEqual(container.style.overflow, 'scroll');\n    });\n\n    it('should still handle the container style when the modal is opened again', () => {\n      const modal = {};\n      const manager = new ModalManager();\n      manager.add(modal, container);\n      manager.remove(modal);\n      manager.add(modal, container);\n      manager.mount(modal);\n      assert.strictEqual(container.style.overflow, 'hidden');\n      manager.remove(modal);\n      assert.strictEqual(container.style.overflow, 'scroll');\n      assert.strictEqual(container.style.paddingRight, '20px');\n    });\n\n    it('should not touch the fixed nodes', () => {\n      const fixedNode = document.createElement('div');\n      fixedNode.classList.add('mui-fixed');\n      fixedNode.style.paddingRight = '14px';\n      container.appendChild(fixedNode);\n      const modal = {};\n      const manager = new ModalManager();\n      manager.add(modal, container);\n      manager.remove(modal);\n      assert.strictEqual(fixedNode.style.paddingRight, '14px');\n    });\n  });\n\n  describe('managing modals', () => {"
}
~~~

#### 7. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.test.js",
 "old": "  describe('two modal at the same time', () => {",
 "new": "  describe('closed before being rendered', () => {\n    // Closes (or unmounts) the modal in the same batch as the one opening it.\n    class TestCase extends React.Component {\n      state = { open: true, mounted: true };\n\n      componentDidMount() {\n        this.setState(this.props.nextState);\n      }\n\n      render() {\n        const { nextState, transition, ...other } = this.props;\n        const { mounted, open } = this.state;\n\n        return mounted ? (\n          <Modal open={open} {...other}>\n            {transition ? (\n              <Fade in={open}>\n                <div>Hello</div>\n              </Fade>\n            ) : (\n              <div>Hello</div>\n            )}\n          </Modal>\n        ) : null;\n      }\n    }\n\n    TestCase.propTypes = {\n      nextState: PropTypes.object.isRequired,\n      transition: PropTypes.bool,\n    };\n\n    [\n      ['close', { nextState: { open: false } }],\n      ['close with a transition', { nextState: { open: false }, transition: true }],\n      ['close with keepMounted', { nextState: { open: false }, keepMounted: true }],\n      ['close with disablePortal', { nextState: { open: false }, disablePortal: true }],\n      ['unmount', { nextState: { mounted: false } }],\n      ['unmount with a transition', { nextState: { mounted: false }, transition: true }],\n    ].forEach(([name, props]) => {\n      it(`should ${name}`, () => {\n        const wrapper = mount(<TestCase {...props} />);\n        assert.strictEqual(document.body.style.overflow, '');\n        wrapper.setState({ open: true, mounted: true });\n        assert.strictEqual(document.body.style.overflow, 'hidden');\n        wrapper.setState({ open: false });\n        assert.strictEqual(document.body.style.overflow, '');\n        wrapper.unmount();\n      });\n    });\n  });\n\n  describe('prop: container', () => {\n    it('should be able to change the container', () => {\n      class TestCase extends React.Component {\n        state = { anchorEl: null };\n\n        componentDidMount() {\n          this.setState({ anchorEl: document.body }, () => {\n            this.setState({ anchorEl: null }, () => {\n              this.setState({ anchorEl: document.body });\n            });\n          });\n        }\n\n        render() {\n          const { anchorEl } = this.state;\n          return (\n            <Modal open={Boolean(anchorEl)} container={anchorEl}>\n              <Fade in={Boolean(anchorEl)}>\n                <div>Hello</div>\n              </Fade>\n            </Modal>\n          );\n        }\n      }\n\n      const wrapper = mount(<TestCase />);\n      assert.strictEqual(document.body.style.overflow, 'hidden');\n      wrapper.setState({ anchorEl: null });\n      assert.strictEqual(document.body.style.overflow, '');\n      wrapper.unmount();\n    });\n  });\n\n  describe('two modal at the same time', () => {"
}
~~~

**Result 5**

~~~
exit code 0, 19.5s
== Modal/Modal
  34 passing (970ms)

== Modal/ModalManager
  16 passing (370ms)

== Portal/Portal
  11 passing (1s)

diff --git a/package.json b/package.json
index 3c3e3be14..2356e1b05 100644
--- a/package.json
+++ b/package.json
@@ -66,8 +66,14 @@
     "@babel/preset-env": "7.1.0",
     "@babel/preset-react": "7.0.0",
     "@babel/register": "7.0.0",
+    "@types/chai": "^5.2.2",
+    "@types/chai-dom": "^1.11.3",
     "@types/enzyme": "^3.1.4",
+    "@types/format-util": "^1.0.4",
+    "@types/prop-types": "^15.7.15",
     "@types/react": "^16.7.10",
+    "@types/react-dom": "^19.1.8",
+    "@types/sinon": "^17.0.4",
     "@weco/next-plugin-transpile-modules": "0.0.2",
     "accept-language": "^3.0.18",
     "argos-cli": "^0.0.9",
diff --git a/yarn.lock b/yarn.lock
index 446d713b5..d3c88888d 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -1508,11 +1508,30 @@
   resolved "https://registry.yarnpkg.com/@sinonjs/samsam/-/samsam-2.1.2.tgz#16947fce5f57258d01f1688fdc32723093c55d3f"
   integrity sha512-ZwTHAlC9akprWDinwEPD4kOuwaYZlyMwVJIANsKNC3QVp0AHB04m7RnB4eqeWfgmxw8MGTzS9uMaw93Z3QcZbw==

+"@types/chai-dom@^1.11.3":
+  version "1.11.3"
+  resolved "https://registry.yarnpkg.com/@types/chai-dom/-/chai-dom-1.11.3.tgz#1659ace2698cdcd9ed8b2c007876f53e37d9cc89"
+  integrity sha512-EUEZI7uID4ewzxnU7DJXtyvykhQuwe+etJ1wwOiJyQRTH/ifMWKX+ghiXkxCUvNJ6IQDodf0JXhuP6zZcy2qXQ==
+  dependencies:
+    "@types/chai" "*"
+
+"@types/chai@*", "@types/chai@^5.2.2":
+  version "5.2.2"
+  resolved "https://registry.yarnpkg.com/@types/chai/-/chai-5.2.2.tgz#6f14cea18180ffc4416bc0fd12be05fdd73bdd6b"
+  integrity sha512-8kB30R7Hwqf40JPiKhVzodJs2Qc1ZJ5zuT3uzw5Hq/dhNCl3G3l83jfpdI1e20BP348+fV7VIL/+FxaXkqBmWg==
+  dependencies:
+    "@types/deep-eql" "*"
/usr/bin/ls: cannot access 'packages/material-ui/build': No such file or directory

~~~

**Result 6**

~~~
Edited packages/material-ui/src/Modal/ModalManager.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
Edited packages/material-ui/src/Modal/Modal.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. bash

~~~
cd /testbed && for d in Modal/Modal Modal/ModalManager; do echo "== $d"; NODE_ENV=test npx mocha packages/material-ui/src/$d.test.js 2>&1 | grep -A130 "passing"; done
~~~

**Result 8**

~~~
exit code 0, 17.1s
== Modal/Modal
  33 passing (1s)
  8 failing

  1) <Modal />
       closed before being rendered
         should close:
     Error: Uncaught [TypeError: Cannot convert undefined or null to object]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at innerInvokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:316:9)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:251:3)
    at HTMLUnknownElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:205:11)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:87:17)
    at HTMLUnknownElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
    at HTMLUnknownElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:144:23)
    at Object.invokeGuardedCallbackDev (/testbed/node_modules/react-dom/cjs/react-dom.development.js:199:16)
    at invokeGuardedCallback (/testbed/node_modules/react-dom/cjs/react-dom.development.js:256:31)
    at commitRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:17579:7)
    at completeRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19033:3)
    at performWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18962:9)
    at performWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18870:7)
    at performSyncWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18844:3)
    at requestWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18713:5)
    at scheduleWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18522:5)
    at scheduleRootUpdate (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19190:3)
    at updateContainerAtExpirationTime (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19218:10)
    at updateContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19275:10)
    at ReactRoot.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19537:3)
    at legacyRenderSubtreeIntoContainer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19692:12)
    at Object.render (/testbed/node_modules/react-dom/cjs/react-dom.development.js:19734:12)
    at Object.render (/testbed/node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:352:114)
    at new ReactWrapper (/testbed/node_modules/enzyme/build/ReactWrapper.js:130:16)
    at mount (/testbed/node_modules/enzyme/build/mount.js:21:10)
    at mount (/testbed/packages/material-ui/src/test-utils/createMount.js:14:12)
    at Context.mount (/testbed/packages/material-ui/src/Modal/Modal.test.js:560:25)
    at callFn (/testbed/node_modules/mocha/lib/runnable.js:372:21)
    at Test.Runnable.run (/testbed/node_modules/mocha/lib/runnable.js:364:7)
    at Runner.runTest (/testbed/node_modules/mocha/lib/runner.js:455:10)
    at /testbed/node_modules/mocha/lib/runner.js:573:12
    at next (/testbed/node_modules/mocha/lib/runner.js:369:14)
    at /testbed/node_modules/mocha/lib/runner.js:379:7
    at next (/testbed/node_modules/mocha/lib/runner.js:303:14)
    at Immediate._onImmediate (/testbed/node_modules/mocha/lib/runner.js:347:5)
    at processImmediate (node:internal/timers:466:21)
  Error: Error: Uncaught [TypeError: Cannot convert undefined or null to object]
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:316:9)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:251:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:205:11)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:87:17)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:144:23)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:199:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:256:31)
      at commitRoot (node_modules/react-dom/cjs/react-dom.development.js:17579:7)
      at completeRoot (node_modules/react-dom/cjs/react-dom.development.js:19033:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:18962:9)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:18870:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:18844:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:18713:5)
      at scheduleWork (node_modules/react-dom/cjs/react-dom.development.js:18522:5)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:19190:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:19218:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:19275:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:19537:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:19692:12)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:19734:12)
      at Object.render (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:352:114)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:130:16)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Modal/Modal.test.js:560:25)
      at processImmediate (node:internal/timers:466:21)
      at _construct (node_modules/@babel/runtime/helpers/construct.js:30:21)
      at console.error (test/utils/consoleError.js:8:5)
      at VirtualConsole.<anonymous> (node_modules/jsdom/lib/jsdom/virtual-console.js:29:45)
      at VirtualConsole.emit (node:events:513:28)
      at reportException (node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:70:28)
      at innerInvokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:316:9)
      at invokeEventListeners (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:251:3)
      at HTMLUnknownElementImpl._dispatch (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:205:11)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:87:17)
      at HTMLUnknownElementImpl.dispatchEvent (node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
      at HTMLUnknownElement.dispatchEvent (node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:144:23)
      at Object.invokeGuardedCallbackDev (node_modules/react-dom/cjs/react-dom.development.js:199:16)
      at invokeGuardedCallback (node_modules/react-dom/cjs/react-dom.development.js:256:31)
      at commitRoot (node_modules/react-dom/cjs/react-dom.development.js:17579:7)
      at completeRoot (node_modules/react-dom/cjs/react-dom.development.js:19033:3)
      at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:18962:9)
      at performWork (node_modules/react-dom/cjs/react-dom.development.js:18870:7)
      at performSyncWork (node_modules/react-dom/cjs/react-dom.development.js:18844:3)
      at requestWork (node_modules/react-dom/cjs/react-dom.development.js:18713:5)
      at scheduleWork (node_modules/react-dom/cjs/react-dom.development.js:18522:5)
      at scheduleRootUpdate (node_modules/react-dom/cjs/react-dom.development.js:19190:3)
      at updateContainerAtExpirationTime (node_modules/react-dom/cjs/react-dom.development.js:19218:10)
      at updateContainer (node_modules/react-dom/cjs/react-dom.development.js:19275:10)
      at ReactRoot.render (node_modules/react-dom/cjs/react-dom.development.js:19537:3)
      at legacyRenderSubtreeIntoContainer (node_modules/react-dom/cjs/react-dom.development.js:19692:12)
      at Object.render (node_modules/react-dom/cjs/react-dom.development.js:19734:12)
      at Object.render (node_modules/enzyme-adapter-react-16/build/ReactSixteenAdapter.js:352:114)
      at new ReactWrapper (node_modules/enzyme/build/ReactWrapper.js:130:16)
      at mount (node_modules/enzyme/build/mount.js:21:10)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Modal/Modal.test.js:560:25)
      at processImmediate (node:internal/timers:466:21)

  2) <Modal />
       closed before being rendered
         should close with a transition:

      AssertionError: expected '' to equal 'hidden'
      + expected - actual

      +hidden

      at Context.strictEqual (packages/material-ui/src/Modal/Modal.test.js:563:16)
      at processImmediate (node:internal/timers:466:21)

  3) <Modal />
       closed before being rendered
         should close with keepMounted:

      AssertionError: expected '' to equal 'hidden'
      + expected - actual

      +hidden

      at Context.strictEqual (packages/material-ui/src/Modal/Modal.test.js:563:16)
      at processImmediate (node:internal/timers:466:21)

  4) <Modal />
       closed before being rendered
== Modal/ModalManager
  16 passing (425ms)
  4 failing

  1) ModalManager
       closed before being mounted
         should remove a modal that was never mounted:
     TypeError: Cannot convert undefined or null to object
      at Function.keys (<anonymous>)
      at keys (packages/material-ui/src/Modal/ModalManager.js:53:10)
      at ModalManager.removeContainerStyle [as remove] (packages/material-ui/src/Modal/ModalManager.js:148:9)
      at Context.remove (packages/material-ui/src/Modal/ModalManager.test.js:48:34)
      at processImmediate (node:internal/timers:466:21)

  2) ModalManager
       closed before being mounted
         should remove several modals that were never mounted:
     TypeError: Cannot convert undefined or null to object
      at Function.keys (<anonymous>)
      at keys (packages/material-ui/src/Modal/ModalManager.js:53:10)
      at ModalManager.removeContainerStyle [as remove] (packages/material-ui/src/Modal/ModalManager.js:148:9)
      at Context.remove (packages/material-ui/src/Modal/ModalManager.test.js:62:34)
      at processImmediate (node:internal/timers:466:21)

  3) ModalManager
       closed before being mounted
         should still handle the container style when the modal is opened again:
     TypeError: Cannot convert undefined or null to object
      at Function.keys (<anonymous>)
      at keys (packages/material-ui/src/Modal/ModalManager.js:53:10)
      at ModalManager.removeContainerStyle [as remove] (packages/material-ui/src/Modal/ModalManager.js:148:9)
      at Context.remove (packages/material-ui/src/Modal/ModalManager.test.js:70:15)
      at processImmediate (node:internal/timers:466:21)

  4) ModalManager
       closed before being mounted
         should not touch the fixed nodes:
     TypeError: Cannot convert undefined or null to object
      at Function.keys (<anonymous>)
      at keys (packages/material-ui/src/Modal/ModalManager.js:53:10)
      at ModalManager.removeContainerStyle [as remove] (packages/material-ui/src/Modal/ModalManager.js:148:9)
      at Context.remove (packages/material-ui/src/Modal/ModalManager.test.js:87:15)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The issue's exact error reproduces, both in the manager on its own and through `<Modal>`. Now the fix.
~~~

#### 9. edit

~~~
{
 "path": "packages/material-ui/src/Modal/ModalManager.js",
 "old": "function removeContainerStyle(data) {\n",
 "new": "function removeContainerStyle(data) {\n  // The modal might be closed before it had the chance to be mounted in the DOM.\n  // In this case, the container style was never changed, there is nothing to restore.\n  if (!data.style) {\n    return;\n  }\n\n"
}
~~~

**Result 9**

~~~
Edited packages/material-ui/src/Modal/ModalManager.js (1 replacement(s)).
~~~

#### 10. bash

~~~
cd /testbed && for d in Modal/Modal Modal/ModalManager; do echo "== $d"; NODE_ENV=test npx mocha packages/material-ui/src/$d.test.js 2>&1 | grep -A130 "passing" | grep -v node_modules; done
~~~

**Result 10**

~~~
exit code 0, 13.4s
== Modal/Modal
  39 passing (1s)
  2 failing

  1) <Modal />
       prop: container
         should be able to change the container:
     Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'style')]
    at mount (/testbed/packages/material-ui/src/test-utils/createMount.js:14:12)
    at Context.mount (/testbed/packages/material-ui/src/Modal/Modal.test.js:596:23)
    at processImmediate (node:internal/timers:466:21)
  Error: Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'style')]
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Modal/Modal.test.js:596:23)
      at processImmediate (node:internal/timers:466:21)
      at console.error (test/utils/consoleError.js:8:5)
      at VirtualConsole.emit (node:events:513:28)
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Modal/Modal.test.js:596:23)
      at processImmediate (node:internal/timers:466:21)

  2) <Modal />
       two modal at the same time
         should open and close:

      AssertionError: expected '' to equal 'hidden'
      + expected - actual

      +hidden

      at Context.strictEqual (packages/material-ui/src/Modal/Modal.test.js:624:14)
      at processImmediate (node:internal/timers:466:21)



== Modal/ModalManager
  20 passing (380ms)


~~~

**Solver note**

~~~
The crash fix is done, but the container test exposed a related race where Portal's onRendered runs before Modal is registered. I'm making handleRendered wait for registration and checking that focus restores correctly.


~~~

#### 11. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.js",
 "old": "  mounted = false;\n\n  constructor",
 "new": "  mounted = false;\n\n  // `true` between `handleOpen()` and `handleClose()`, when the manager knows about the modal.\n  managed = false;\n\n  constructor"
}
~~~

**Result 11**

~~~
Edited packages/material-ui/src/Modal/Modal.js (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.js",
 "old": "    this.props.manager.add(this, container);\n",
 "new": "    this.props.manager.add(this, container);\n    this.managed = true;\n"
}
~~~

**Result 12**

~~~
Edited packages/material-ui/src/Modal/Modal.js (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.js",
 "old": "    if (this.props.open) {\n      this.handleOpened();\n    } else {",
 "new": "    if (this.props.open) {\n      // The Portal might be rendered before our componentDidUpdate() had the chance to run.\n      // In this case, handleOpen() takes care of calling handleOpened().\n      if (this.managed) {\n        this.handleOpened();\n      }\n    } else {"
}
~~~

**Result 13**

~~~
Edited packages/material-ui/src/Modal/Modal.js (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.js",
 "old": "    this.props.manager.remove(this);\n",
 "new": "    this.props.manager.remove(this);\n    this.managed = false;\n"
}
~~~

**Result 14**

~~~
Edited packages/material-ui/src/Modal/Modal.js (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.test.js",
 "old": "      const wrapper = mount(<TestCase />);\n      assert.strictEqual(document.body.style.overflow, 'hidden');\n      wrapper.setState({ anchorEl: null });\n      assert.strictEqual(document.body.style.overflow, '');\n      wrapper.unmount();",
 "new": "      const button = document.createElement('button');\n      document.body.appendChild(button);\n      button.focus();\n\n      const wrapper = mount(<TestCase />);\n      assert.strictEqual(document.body.style.overflow, 'hidden');\n      assert.strictEqual(document.activeElement.textContent, 'Hello');\n      wrapper.setState({ anchorEl: null });\n      assert.strictEqual(document.body.style.overflow, '');\n      assert.strictEqual(document.activeElement, button);\n      wrapper.unmount();\n      document.body.removeChild(button);"
}
~~~

**Result 15**

~~~
Edited packages/material-ui/src/Modal/Modal.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed && for d in Modal/Modal Modal/ModalManager Portal/Portal Dialog/Dialog Drawer/Drawer Popover/Popover Menu/Menu; do echo \"== $d\"; NODE_ENV=test npx mocha packages/material-ui/src/$d.test.js 2>&1 | grep -A130 \"passing\" | grep -v node_modules; done; npx eslint packages/material-ui/src/Modal && npx prettier --list-different --config prettier.config.js packages/material-ui/src/Modal/*.js; git diff packages/material-ui/src/Modal/Modal.js packages/material-ui/src/Modal/ModalManager.js",
 "timeout_s": 300
}
~~~

**Result 16**

~~~
exit code 0, 51.6s
== Modal/Modal
  41 passing (1s)

== Modal/ModalManager
  20 passing (421ms)

== Portal/Portal
  11 passing (1s)

== Dialog/Dialog
  20 passing (575ms)

== Drawer/Drawer
  20 passing (340ms)

== Popover/Popover
  80 passing (1s)
  2 failing

  1) <Popover />
       on window resize
         should not recalculate position if the popover is closed:
     TypeError: performance.mark is not a function
      at mount (packages/material-ui/src/test-utils/createMount.js:14:12)
      at Context.mount (packages/material-ui/src/Popover/Popover.test.js:610:23)
      at processImmediate (node:internal/timers:466:21)

  2) <Popover />
       prop: action
         should be able to access updatePosition function:

      Should be a function.
      + expected - actual

      -false
      +true

      at Context.strictEqual (packages/material-ui/src/Popover/Popover.test.js:819:14)
      at processImmediate (node:internal/timers:466:21)



== Menu/Menu
  19 passing (400ms)


/testbed/packages/material-ui/src/Modal/Modal.test.js
  573:7  error  Declare only one React component per file  react/no-multi-comp

✖ 1 problem (1 error, 0 warnings)

diff --git a/packages/material-ui/src/Modal/Modal.js b/packages/material-ui/src/Modal/Modal.js
index ff1f78c21..07a62f29e 100644
--- a/packages/material-ui/src/Modal/Modal.js
+++ b/packages/material-ui/src/Modal/Modal.js
@@ -49,6 +49,9 @@ if (process.env.NODE_ENV !== 'production' && !React.createContext) {
 class Modal extends React.Component {
   mounted = false;

+  // `true` between `handleOpen()` and `handleClose()`, when the manager knows about the modal.
+  managed = false;
+
   constructor(props) {
     super();
     this.state = {
@@ -102,6 +105,7 @@ class Modal extends React.Component {
     const container = getContainer(this.props.container, doc.body);

     this.props.manager.add(this, container);
+    this.managed = true;
     doc.addEventListener('keydown', this.handleDocumentKeyDown);
     doc.addEventListener('focus', this.enforceFocus, true);

@@ -116,7 +120,11 @@ class Modal extends React.Component {
     }

     if (this.props.open) {
-      this.handleOpened();
+      // The Portal might be rendered before our componentDidUpdate() had the chance to run.
+      // In this case, handleOpen() takes care of calling handleOpened().
+      if (this.managed) {
+        this.handleOpened();
+      }
     } else {
       ariaHidden(this.modalRef, true);
     }
@@ -132,6 +140,7 @@ class Modal extends React.Component {

   handleClose = () => {
     this.props.manager.remove(this);
+    this.managed = false;

     const doc = ownerDocument(this.mountNode);
     doc.removeEventListener('keydown', this.handleDocumentKeyDown);
diff --git a/packages/material-ui/src/Modal/ModalManager.js b/packages/material-ui/src/Modal/ModalManager.js
index eac18c250..982d7727e 100644
--- a/packages/material-ui/src/Modal/ModalManager.js
+++ b/packages/material-ui/src/Modal/ModalManager.js
@@ -50,6 +50,12 @@ function setContainerStyle(data) {
 }

 function removeContainerStyle(data) {
+  // The modal might be closed before it had the chance to be mounted in the DOM.
+  // In this case, the container style was never changed, there is nothing to restore.
+  if (!data.style) {
+    return;
+  }
+
   Object.keys(data.style).forEach(key => {
     data.container.style[key] = data.style[key];
   });

~~~

**Assistant**

~~~
Modal, Portal, Dialog, Drawer and Menu all pass. Next I'll check whether the two Popover failures (`performance.mark`) also happen on the original code, and fix the lint error in my test.
~~~

#### 17. edit

~~~
{
 "path": "packages/material-ui/src/Modal/Modal.test.js",
 "old": "      class TestCase extends React.Component {\n        state = { anchorEl: null };",
 "new": "      // eslint-disable-next-line react/no-multi-comp\n      class TestCase extends React.Component {\n        state = { anchorEl: null };"
}
~~~

**Result 17**

~~~
Edited packages/material-ui/src/Modal/Modal.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed && rm -rf /tmp/base && mkdir /tmp/base && git archive HEAD | tar -x -C /tmp/base && ln -s /testbed/node_modules /tmp/base/node_modules && (cd /tmp/base && NODE_ENV=test npx mocha packages/material-ui/src/Popover/Popover.test.js 2>&1 | grep -A12 passing); rm -rf /tmp/base\nnpx eslint --report-unused-disable-directives packages/material-ui/src/Modal && npx prettier --list-different --config prettier.config.js packages/material-ui/src/Modal/*.js; NODE_ENV=test npx mocha packages/material-ui/src/Modal/Modal.test.js | tail -5; git status --short",
 "timeout_s": 200
}
~~~

**Result 18**

~~~
exit code 0, 23.8s
  80 passing (791ms)
  2 failing

  1) <Popover />
       on window resize
         should not recalculate position if the popover is closed:
     TypeError: performance.mark is not a function
      at beginMark (/testbed/node_modules/react-dom/cjs/react-dom.development.js:9021:15)
      at startWorkLoopTimer (/testbed/node_modules/react-dom/cjs/react-dom.development.js:9279:5)
      at renderRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18063:3)
      at performWorkOnRoot (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18958:7)
      at performWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18870:7)
      at performSyncWork (/testbed/node_modules/react-dom/cjs/react-dom.development.js:18844:3)
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`

  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․

  41 passing (758ms)

 M package.json
 M packages/material-ui/src/Modal/Modal.js
 M packages/material-ui/src/Modal/Modal.test.js
 M packages/material-ui/src/Modal/ModalManager.js
 M packages/material-ui/src/Modal/ModalManager.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
Opening a `Modal` no longer throws "Cannot convert undefined or null to object" when it is closed or unmounted before its content reaches the DOM.

**Cause:** since 3.6, a modal is registered when it opens, but the page's scroll and padding styles are only saved once its content is rendered. If it closed in between, the clean-up tried to restore styles that had never been saved, so `data.style` was undefined, as you suspected.

**Fix:**
- **`ModalManager.js`**: if no styles were saved, there is nothing to restore, so that step is skipped. The `aria-hidden` clean-up still runs.
- **`Modal.js`**: my tests turned up a second crash from the same timing problem. If a modal with a transition is quickly closed and reopened while its `container` changes, its content can render before the modal is registered again (`Cannot read properties of undefined (reading 'style')`). It now waits until it is registered, and focus still returns to the right element on close.

**Tests:** I added cases for closing or unmounting before render (with and without a transition, `keepMounted` and `disablePortal`), reopening afterwards, fixed elements, and changing the container. They failed before the fix and pass now.

The Modal, Portal, Dialog, Drawer and Menu test files pass, and lint is clean on the Modal folder. Two Popover tests fail, but the same two-test failure (`performance.mark is not a function`) happens on the original code too. I didn't run the full suite or a type-check. No public types changed, so the `.d.ts` files are untouched.
~~~

Session completed.
