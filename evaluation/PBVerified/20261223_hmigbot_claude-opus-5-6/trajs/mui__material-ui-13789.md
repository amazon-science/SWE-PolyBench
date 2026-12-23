# mui__material-ui-13789

Local evaluation result: resolved.

Submitted patch SHA-256: `c0ff9b894e31f86b6ac9395d344a362efb925f9b04f98d6d5fe594dc144692ad`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; cat packages/material-ui/src/Dialog/Dialog.js packages/material-ui/src/Dialog/Dialog.d.ts; cat packages/material-ui/src/Dialog/Dialog.test.js; grep -n '"test\|"typescript\|mocha' package.json
~~~

**Result 1**

~~~
exit code 0, 0.7s
42c60e984 New Crowdin translations (#14254)
820842eb8 [core] Remove keycode (#14248)
64714e6b3 [docs] Improve the performance (#14250)
 M package.json
 M yarn.lock
?? custom-reporter.js
/* eslint-disable jsx-a11y/click-events-have-key-events */
/* eslint-disable jsx-a11y/no-noninteractive-element-interactions */
// @inheritedComponent Modal

import React from 'react';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import { componentPropType } from '@material-ui/utils';
import withStyles from '../styles/withStyles';
import { capitalize } from '../utils/helpers';
import Modal from '../Modal';
import Fade from '../Fade';
import { duration } from '../styles/transitions';
import Paper from '../Paper';

export const styles = theme => ({
  /* Styles applied to the root element. */
  root: {},
  /* Styles applied to the root element if `scroll="paper"`. */
  scrollPaper: {
    display: 'flex',
    justifyContent: 'center',
    alignItems: 'center',
  },
  /* Styles applied to the root element if `scroll="body"`. */
  scrollBody: {
    overflowY: 'auto',
    overflowX: 'hidden',
  },
  /* Styles applied to the container element. */
  container: {
    height: '100%',
    // We disable the focus ring for mouse, touch and keyboard users.
    outline: 'none',
  },
  /* Styles applied to the `Paper` component. */
  paper: {
    display: 'flex',
    flexDirection: 'column',
    margin: 48,
    position: 'relative',
    overflowY: 'auto', // Fix IE 11 issue, to remove at some point.
  },
  /* Styles applied to the `Paper` component if `scroll="paper"`. */
  paperScrollPaper: {
    flex: '0 1 auto',
    maxHeight: 'calc(100% - 96px)',
  },
  /* Styles applied to the `Paper` component if `scroll="body"`. */
  paperScrollBody: {
    margin: '48px auto',
  },
  /* Styles applied to the `Paper` component if `maxWidth="xs"`. */
  paperWidthXs: {
    maxWidth: Math.max(theme.breakpoints.values.xs, 360),
    '&$paperScrollBody': {
      [theme.breakpoints.down(Math.max(theme.breakpoints.values.xs, 360) + 48 * 2)]: {
        margin: 48,
      },
    },
  },
  /* Styles applied to the `Paper` component if `maxWidth="sm"`. */
  paperWidthSm: {
    maxWidth: theme.breakpoints.values.sm,
    '&$paperScrollBody': {
      [theme.breakpoints.down(theme.breakpoints.values.sm + 48 * 2)]: {
        margin: 48,
      },
    },
  },
  /* Styles applied to the `Paper` component if `maxWidth="md"`. */
  paperWidthMd: {
    maxWidth: theme.breakpoints.values.md,
    '&$paperScrollBody': {
      [theme.breakpoints.down(theme.breakpoints.values.md + 48 * 2)]: {
        margin: 48,
      },
    },
  },
  /* Styles applied to the `Paper` component if `maxWidth="lg"`. */
  paperWidthLg: {
    maxWidth: theme.breakpoints.values.lg,
    '&$paperScrollBody': {
      [theme.breakpoints.down(theme.breakpoints.values.lg + 48 * 2)]: {
        margin: 48,
      },
    },
  },
  /* Styles applied to the `Paper` component if `maxWidth="xl"`. */
  paperWidthXl: {
    maxWidth: theme.breakpoints.values.xl,
    '&$paperScrollBody': {
      [theme.breakpoints.down(theme.breakpoints.values.xl + 48 * 2)]: {
        margin: 48,
      },
    },
  },
  /* Styles applied to the `Paper` component if `fullWidth={true}`. */
  paperFullWidth: {
    width: '100%',
  },
  /* Styles applied to the `Paper` component if `fullScreen={true}`. */
  paperFullScreen: {
    margin: 0,
    width: '100%',
    maxWidth: '100%',
    height: '100%',
    maxHeight: 'none',
    borderRadius: 0,
    '&$paperScrollBody': {
      margin: 0,
    },
  },
});

/**
 * Dialogs are overlaid modal paper based components with a backdrop.
 */
class Dialog extends React.Component {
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

  render() {
    const {
      BackdropProps,
      children,
      classes,
      className,
      disableBackdropClick,
      disableEscapeKeyDown,
      fullScreen,
      fullWidth,
      maxWidth,
      onBackdropClick,
      onClose,
      onEnter,
      onEntered,
      onEntering,
      onEscapeKeyDown,
      onExit,
      onExited,
      onExiting,
      open,
      PaperComponent,
      PaperProps = {},
      scroll,
      TransitionComponent,
      transitionDuration,
      TransitionProps,
      ...other
    } = this.props;

    return (
      <Modal
        className={classNames(classes.root, className)}
        BackdropProps={{
          transitionDuration,
          ...BackdropProps,
        }}
        disableBackdropClick={disableBackdropClick}
        disableEscapeKeyDown={disableEscapeKeyDown}
        onBackdropClick={onBackdropClick}
        onEscapeKeyDown={onEscapeKeyDown}
        onClose={onClose}
        open={open}
        role="dialog"
        {...other}
      >
        <TransitionComponent
          appear
          in={open}
          timeout={transitionDuration}
          onEnter={onEnter}
          onEntering={onEntering}
          onEntered={onEntered}
          onExit={onExit}
          onExiting={onExiting}
          onExited={onExited}
          {...TransitionProps}
        >
          <div
            className={classNames(classes.container, classes[`scroll${capitalize(scroll)}`])}
            onClick={this.handleBackdropClick}
            role="document"
          >
            <PaperComponent
              elevation={24}
              {...PaperProps}
              className={classNames(
                classes.paper,
                classes[`paperScroll${capitalize(scroll)}`],
                {
                  [classes[`paperWidth${maxWidth ? capitalize(maxWidth) : ''}`]]: maxWidth,
                  [classes.paperFullScreen]: fullScreen,
                  [classes.paperFullWidth]: fullWidth,
                },
                PaperPr
...[4090 characters omitted]...
boolean;
  fullWidth?: boolean;
  maxWidth?: 'xs' | 'sm' | 'md' | 'lg' | 'xl' | false;
  PaperComponent?: React.ComponentType<PaperProps>;
  PaperProps?: Partial<PaperProps>;
  scroll?: 'body' | 'paper';
  TransitionComponent?: React.ComponentType<TransitionProps>;
  transitionDuration?: TransitionProps['timeout'];
  TransitionProps?: TransitionProps;
}

export type DialogClassKey =
  | 'root'
  | 'scrollPaper'
  | 'scrollBody'
  | 'container'
  | 'paper'
  | 'paperScrollPaper'
  | 'paperScrollBody'
  | 'paperWidthXs'
  | 'paperWidthSm'
  | 'paperWidthMd'
  | 'paperWidthLg'
  | 'paperWidthXl'
  | 'paperFullWidth'
  | 'paperFullScreen';

declare const Dialog: React.ComponentType<DialogProps>;

export default Dialog;
import React from 'react';
import { assert } from 'chai';
import { spy } from 'sinon';
import { createMount, createShallow, getClasses } from '@material-ui/core/test-utils';
import Paper from '../Paper';
import Fade from '../Fade';
import Modal from '../Modal';
import Dialog from './Dialog';

describe('<Dialog />', () => {
  let mount;
  let shallow;
  let classes;
  const defaultProps = {
    open: false,
  };

  before(() => {
    mount = createMount();
    shallow = createShallow({ dive: true });
    classes = getClasses(<Dialog {...defaultProps}>foo</Dialog>);
  });

  after(() => {
    mount.cleanUp();
  });

  it('should render a Modal', () => {
    const wrapper = shallow(<Dialog {...defaultProps}>foo</Dialog>);
    assert.strictEqual(wrapper.type(), Modal);
  });

  it('should render a Modal with TransitionComponent', () => {
    const Transition = props => <div className="cloned-element-class" {...props} />;
    const wrapper = shallow(
      <Dialog {...defaultProps} TransitionComponent={Transition}>
        foo
      </Dialog>,
    );
    assert.strictEqual(wrapper.find(Transition).length, 1);
  });

  it('should put Modal specific props on the root Modal node', () => {
    const onBackdropClick = () => {};
    const onEscapeKeyDown = () => {};
    const onClose = () => {};
    const wrapper = shallow(
      <Dialog
        open
        transitionDuration={100}
        onBackdropClick={onBackdropClick}
        onEscapeKeyDown={onEscapeKeyDown}
        onClose={onClose}
        hideOnBackdropClick={false}
        hideOnEscapeKeyUp={false}
      >
        foo
      </Dialog>,
    );
    assert.strictEqual(wrapper.props().open, true);
    assert.strictEqual(wrapper.props().BackdropProps.transitionDuration, 100);
    assert.strictEqual(wrapper.props().onBackdropClick, onBackdropClick);
    assert.strictEqual(wrapper.props().onEscapeKeyDown, onEscapeKeyDown);
    assert.strictEqual(wrapper.props().onClose, onClose);
    assert.strictEqual(wrapper.props().hideOnBackdropClick, false);
    assert.strictEqual(wrapper.props().hideOnEscapeKeyUp, false);
  });

  it('should spread custom props on the paper (dialog "root") node', () => {
    const wrapper = shallow(
      <Dialog {...defaultProps} data-my-prop="woofDialog">
        foo
      </Dialog>,
    );
    assert.strictEqual(wrapper.props()['data-my-prop'], 'woofDialog');
  });

  it('should render with the user classes on the root node', () => {
    const wrapper = shallow(
      <Dialog {...defaultProps} className="woofDialog">
        foo
      </Dialog>,
    );
    assert.strictEqual(wrapper.hasClass('woofDialog'), true);
  });

  it('should render Fade > div > Paper > children inside the Modal', () => {
    const children = <p>Hello</p>;
    const wrapper = shallow(<Dialog {...defaultProps}>{children}</Dialog>);

    const fade = wrapper.childAt(0);
    assert.strictEqual(fade.type(), Fade);

    const div = fade.childAt(0);
    assert.strictEqual(div.type(), 'div');

    const paper = div.childAt(0);
    assert.strictEqual(paper.length === 1 && paper.type(), Paper);

    assert.strictEqual(paper.hasClass(classes.paper), true);
  });

  it('should not be open by default', () => {
    const wrapper = shallow(<Dialog {...defaultProps}>foo</Dialog>);
    assert.strictEqual(wrapper.props().open, false);
    assert.strictEqual(wrapper.find(Fade).props().in, false);
  });

  it('should be open by default', () => {
    const wrapper = shallow(<Dialog open>foo</Dialog>);
    assert.strictEqual(wrapper.props().open, true);
    assert.strictEqual(wrapper.find(Fade).props().in, true);
  });

  it('should fade down and make the transition appear on first mount', () => {
    const wrapper = shallow(<Dialog {...defaultProps}>foo</Dialog>);
    assert.strictEqual(wrapper.find(Fade).props().appear, true);
  });

  describe('backdrop', () => {
    let wrapper;

    beforeEach(() => {
      wrapper = shallow(<Dialog open>foo</Dialog>);
    });

    it('should attach a handler to the backdrop that fires onClose', () => {
      const onClose = spy();
      wrapper.setProps({ onClose });

      const handler = wrapper.instance().handleBackdropClick;
      const backdrop = wrapper.find('div');
      assert.strictEqual(
        backdrop.props().onClick,
        handler,
        'should attach the handleBackdropClick handler',
      );

      handler({});
      assert.strictEqual(onClose.callCount, 1, 'should fire the onClose callback');
    });

    it('should let the user disable backdrop click triggering onClose', () => {
      const onClose = spy();
      wrapper.setProps({ onClose, disableBackdropClick: true });

      const handler = wrapper.instance().handleBackdropClick;

      handler({});
      assert.strictEqual(onClose.callCount, 0, 'should not fire the onClose callback');
    });

    it('should call through to the user specified onBackdropClick callback', () => {
      const onBackdropClick = spy();
      wrapper.setProps({ onBackdropClick });

      const handler = wrapper.instance().handleBackdropClick;

      handler({});
      assert.strictEqual(onBackdropClick.callCount, 1, 'should fire the onBackdropClick callback');
    });

    it('should ignore the backdrop click if the event did not come from the backdrop', () => {
      const onBackdropClick = spy();
      wrapper.setProps({ onBackdropClick });

      const handler = wrapper.instance().handleBackdropClick;

      handler({
        target: {
          /* a dom node */
        },
        currentTarget: {
          /* another dom node */
        },
      });
      assert.strictEqual(
        onBackdropClick.callCount,
        0,
        'should not fire the onBackdropClick callback',
      );
    });
  });

  describe('prop: classes', () => {
    it('should add the class on the Paper element', () => {
      const className = 'foo';
      const wrapper = shallow(
        <Dialog {...defaultProps} classes={{ paper: className }}>
          foo
        </Dialog>,
      );
      assert.strictEqual(wrapper.find(Paper).hasClass(className), true);
    });
  });

  describe('prop: maxWidth', () => {
    it('should use the right className', () => {
      const wrapper = shallow(
        <Dialog {...defaultProps} maxWidth="xs">
          foo
        </Dialog>,
      );
      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperWidthXs), true);
    });
  });

  describe('prop: fullWidth', () => {
    it('should set `fullWidth` class if specified', () => {
      const wrapper = shallow(
        <Dialog {...defaultProps} fullWidth>
          foo
        </Dialog>,
      );
      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullWidth), true);
    });

    it('should not set `fullWidth` class if not specified', () => {
      const wrapper = shallow(<Dialog {...defaultProps}>foo</Dialog>);
      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullWidth), false);
    });
  });

  describe('prop: fullScreen', () => {
    it('true should render fullScreen', () => {
      const wrapper = shallow(
        <Dialog {...defaultProps} fullScreen>
          foo
        </Dialog>,
      );
      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullScreen), true);
    });

    it('false should not render fullScreen', () => {
      const wrapper = shallow(
        <Dialog {...defaultProps} fullScreen={false}>
          foo
        </Dialog>,
      );
      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paperFullScreen), false);
    });
  });

  describe('prop: PaperProps.className', () => {
    it('should merge the className', () => {
      const wrapper = mount(
        <Dialog open PaperProps={{ className: 'custom-paper-class' }}>
          foo
        </Dialog>,
      );

      assert.strictEqual(wrapper.find(Paper).hasClass(classes.paper), true);
      assert.strictEqual(wrapper.find(Paper).hasClass('custom-paper-class'), true);
    });
  });
});
45:    "test": "yarn lint && yarn typescript && yarn test:coverage",
46:    "test:coverage": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**' && nyc report -r lcovonly",
47:    "test:coverage:html": "cross-env NODE_ENV=test BABEL_ENV=coverage nyc mocha 'packages/material-ui/**/*.test.js' 'packages/material-ui-utils/**/*.test.js' 'packages/material-ui-styles/**/*.test.js' --exclude '**/node_modules/**' && nyc report --reporter=html",
48:    "test:karma": "cross-env NODE_ENV=test karma start test/karma.conf.js --single-run",
49:    "test:regressions": "webpack --config test/regressions/webpack.config.js && rimraf test/regressions/screenshots/chrome/* && vrtest run --config test/vrtest.config.js --record",
50:    "test:umd": "yarn babel-node packages/material-ui/test/umd/run.js",
51:    "test:unit": "cross-env NODE_ENV=test mocha 'packages/**/*.test.js' 'docs/**/*.test.js' --exclude '**/node_modules/**'",
52:    "test:watch": "yarn test:unit --watch",
53:    "typescript": "lerna run typescript"
116:    "eslint-plugin-mocha": "^5.0.0",
134:    "karma-mocha": "^1.3.0",
135:    "karma-mocha-reporter": "^2.2.5",
143:    "mocha": "^5.0.0",
185:    "typescript": "3.1.6",

~~~

#### 2. bash

~~~
grep -rln "onBackdropClick\|handleBackdropClick" packages docs/src pages --include=*.js --include=*.ts --include=*.tsx --include=*.md --exclude-dir=node_modules --exclude-dir=build; cat packages/material-ui/src/Modal/Modal.js; grep -n -i "backdrop" packages/material-ui/src/Modal/Modal.test.js; git log --oneline -8 -- packages/material-ui/src/Dialog/Dialog.js
~~~

**Result 2**

~~~
exit code 0, 0.4s
packages/material-ui/src/Modal/Modal.d.ts
packages/material-ui/src/Modal/Modal.test.js
packages/material-ui/src/Modal/Modal.js
packages/material-ui/src/Dialog/Dialog.js
packages/material-ui/src/Dialog/Dialog.test.js
pages/api/modal.md
pages/api/dialog.md
import React from 'react';
import ReactDOM from 'react-dom';
import PropTypes from 'prop-types';
import classNames from 'classnames';
import warning from 'warning';
import { componentPropType } from '@material-ui/utils';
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
 * Modal is a lower-level construct that is leveraged by the following components:
 *
 * - [Dialog](/api/dialog/)
 * - [Drawer](/api/drawer/)
 * - [Menu](/api/menu/)
 * - [Popover](/api/popover/)
 *
 * If you are creating a modal dialog, you probably want to use the [Dialog](/api/dialog/) component
 * rather than directly using Modal.
 *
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

  handleKeyDown = event => {
    // event.defaultPrevented:
    //
    // Ignore events that have been `event.preventDefault()` marked.
    // preventDefault() is meant to stop default behaviours like
    // clicking a checkbox to check it, hitting a button to submit a form,
    // and hitting left arrow to move the cursor in a text input etc.
    // Only special HTML elements have these default bahaviours.
    //
    // To remove in v4.
    if (event.key !== 'Escape' || !this.isTopModal() || event.defaultPrevented) {
      return;
    }

    // Swallow the event, in case someone is listening for the escape key on the body.
    event.stopPropagation();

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
        {/*
          Marking an element with the role presentation indicates to assistive technology
          that this element should be ignored; it exists to support the web application and
          is not meant for humans to interact with directly.
          https://github.com/evcohen/eslint-plugin-jsx-a11y/blob/master/docs/rules/no-static-element-interactions.md
        */}
        <div
          data-mui-test="Modal"
          ref={this.handleModalRef}
          onKeyDown={this.handleKeyDown}
          role="presentation"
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
  BackdropComponent: componentPropType,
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
9:import Backdrop from '../Backdrop';
54:  describe('backdrop', () => {
67:    it('should render a backdrop wrapped in a fade transition', () => {
69:      assert.strictEqual(transition.type(), Backdrop);
74:      wrapper.setProps({ BackdropProps: { transitionDuration: 200 } });
79:    it('should attach a handler to the backdrop that fires onClose', () => {
83:      const handler = wrapper.instance().handleBackdropClick;
84:      const backdrop = wrapper.find(Backdrop);
85:      assert.strictEqual(backdrop.props().onClick, handler);
91:    it('should let the user disable backdrop click triggering onClose', () => {
93:      wrapper.setProps({ onClose, disableBackdropClick: true });
95:      const handler = wrapper.instance().handleBackdropClick;
101:    it('should call through to the user specified onBackdropClick callback', () => {
102:      const onBackdropClick = spy();
103:      wrapper.setProps({ onBackdropClick });
105:      const handler = wrapper.instance().handleBackdropClick;
108:      assert.strictEqual(onBackdropClick.callCount, 1);
111:    it('should ignore the backdrop click if the event did not come from the backdrop', () => {
112:      const onBackdropClick = spy();
113:      wrapper.setProps({ onBackdropClick });
115:      const handler = wrapper.instance().handleBackdropClick;
125:      assert.strictEqual(onBackdropClick.callCount, 0);
192:  describe('backdrop 2', () => {
193:    it('should render a backdrop component into the portal before the modal content', () => {
215:  describe('hide backdrop', () => {
216:    it('should not render a backdrop component into the portal before the modal content', () => {
218:        <Modal open hideBackdrop id="modal">
379:    it('should not rely on the internal backdrop events', () => {
1e47af84a [Dialog] Allow use of custom className under PaperProps (#13935)
f5482f4e5 [core] Prefix the errors with Material-UI (#13892)
fb2122b34 [Dialog] Add a `PaperComponent ` property & draggable demo (#13879)
04a698ab4 [Menu] Add reason value and update documentation for on close reason (#13877)
f99fbe501 [Dialog] Warn if className in PaperProps is set (#13797)
072959c1e [Dialog] Add xl maxWidth and demo component (#13694)
a96b63d26 [Dialog] Fix unable to drag scrollbar when scroll="body" (#13409)
f1c6f9867 [ModalManager] Fix aria hidden of modal current node (#13082)

~~~

**Solver note**

~~~
A press on the dialog's paper that releases outside it lands a click on the shared container, which is the root cause; the modal backdrop is unaffected. I'm writing the tests first.


~~~

#### 3. edit

~~~
{
 "path": "packages/material-ui/src/Dialog/Dialog.test.js",
 "old": "        'should not fire the onBackdropClick callback',\n      );\n    });\n  });\n",
 "new": "        'should not fire the onBackdropClick callback',\n      );\n    });\n\n    describe('drag and drop', () => {\n      let mounted;\n      let onBackdropClick;\n      let onClose;\n      const getContainer = () => mounted.find(`div.${classes.container}`);\n\n      beforeEach(() => {\n        onBackdropClick = spy();\n        onClose = spy();\n        mounted = mount(\n          <Dialog open onBackdropClick={onBackdropClick} onClose={onClose}>\n            <span id=\"draggable\">foo</span>\n          </Dialog>,\n        );\n      });\n\n      it('should fire the callbacks when the click starts and ends on the backdrop', () => {\n        getContainer().simulate('mousedown');\n        getContainer().simulate('click');\n        assert.strictEqual(onBackdropClick.callCount, 1);\n        assert.strictEqual(onClose.callCount, 1);\n        assert.strictEqual(onClose.args[0][1], 'backdropClick');\n      });\n\n      it('should not fire the callbacks when a dragged child is released on the backdrop', () => {\n        mounted.find('#draggable').simulate('mousedown');\n        // The browser dispatches the click on the closest common ancestor.\n        getContainer().simulate('click');\n        assert.strictEqual(onBackdropClick.callCount, 0);\n        assert.strictEqual(onClose.callCount, 0);\n      });\n\n      it('should not fire the callbacks when the drag starts on the paper', () => {\n        mounted.find(`div.${classes.paper}`).simulate('mousedown');\n        getContainer().simulate('click');\n        assert.strictEqual(onBackdropClick.callCount, 0);\n        assert.strictEqual(onClose.callCount, 0);\n      });\n\n      it('should fire the callbacks for a backdrop click following a drag', () => {\n        mounted.find('#draggable').simulate('mousedown');\n        getContainer().simulate('click');\n        getContainer().simulate('mousedown');\n        getContainer().simulate('click');\n        assert.strictEqual(onBackdropClick.callCount, 1);\n        assert.strictEqual(onClose.callCount, 1);\n      });\n\n      it('should not reuse the mousedown of a previous backdrop click', () => {\n        getContainer().simulate('mousedown');\n        getContainer().simulate('click');\n        getContainer().simulate('click');\n        assert.strictEqual(onBackdropClick.callCount, 1);\n        assert.strictEqual(onClose.callCount, 1);\n      });\n    });\n  });\n"
}
~~~

**Result 3**

~~~
Edited packages/material-ui/src/Dialog/Dialog.test.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. bash

~~~
NODE_ENV=test npx mocha packages/material-ui/src/Dialog/Dialog.test.js 2>&1 | tail -80; cat test/mocha.opts; git diff package.json; grep -rn "Dialog" --include=*.test.js -l packages docs test --exclude-dir=node_modules
~~~

**Result 4**

~~~
exit code 124 (went idle without ending and was stopped), 106.1s
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․!!!!․․․․․․․

  21 passing (866ms)
  4 failing

  1) <Dialog />
       backdrop
         drag and drop
           should not fire the callbacks when a dragged child is released on the backdrop:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/Dialog/Dialog.test.js:212:16)
      at processImmediate (node:internal/timers:466:21)

  2) <Dialog />
       backdrop
         drag and drop
           should not fire the callbacks when the drag starts on the paper:

      AssertionError: expected 1 to equal 0
      + expected - actual

      -1
      +0

      at Context.strictEqual (packages/material-ui/src/Dialog/Dialog.test.js:219:16)
      at processImmediate (node:internal/timers:466:21)

  3) <Dialog />
       backdrop
         drag and drop
           should fire the callbacks for a backdrop click following a drag:

      AssertionError: expected 2 to equal 1
      + expected - actual

      -2
      +1

      at Context.strictEqual (packages/material-ui/src/Dialog/Dialog.test.js:228:16)
      at processImmediate (node:internal/timers:466:21)

  4) <Dialog />
       backdrop
         drag and drop
           should not reuse the mousedown of a previous backdrop click:

      AssertionError: expected 2 to equal 1
      + expected - actual

      -2
      +1

      at Context.strictEqual (packages/material-ui/src/Dialog/Dialog.test.js:236:16)
      at processImmediate (node:internal/timers:466:21)



Terminated
--require @babel/register
--reporter dot
--recursive
test/utils/setup.js
diff --git a/package.json b/package.json
index eb5e84b77..0f0bfb9e1 100644
--- a/package.json
+++ b/package.json
@@ -70,8 +70,14 @@
     "@date-io/date-fns": "^1.0.0",
     "@emotion/core": "^10.0.0",
     "@emotion/styled": "^10.0.0",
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
packages/material-ui/src/DialogActions/DialogActions.test.js
packages/material-ui/src/DialogContentText/DialogContentText.test.js
packages/material-ui/src/DialogContent/DialogContent.test.js
packages/material-ui/src/DialogTitle/DialogTitle.test.js
packages/material-ui/src/AppBar/AppBar.test.js
packages/material-ui/src/styles/createMuiTheme.test.js
packages/material-ui/src/Modal/Modal.test.js
packages/material-ui/src/Dialog/Dialog.test.js
packages/material-ui/src/withMobileDialog/withMobileDialog.test.js
packages/material-ui/test/integration/Select.test.js

[harness] Stopped a program that had gone idle: for 60 s it neither ended nor used the processor. If the output above looks complete, the work was done and something kept the process open: make it exit by itself (mocha: --exit, jest: --forceExit) and run it again.

~~~

**Assistant**

~~~
The drag cases fail for the reason given in the issue. Now the fix.
~~~

#### 5. edit

~~~
{
 "path": "packages/material-ui/src/Dialog/Dialog.js",
 "old": "  handleBackdropClick = event => {\n    if (event.target !== event.currentTarget) {\n      return;\n    }\n",
 "new": "  handleMouseDown = event => {\n    this.mouseDownTarget = event.target;\n  };\n\n  handleBackdropClick = event => {\n    // Ignore the events not coming from the \"backdrop\".\n    // We don't want to close the dialog when clicking the dialog content.\n    if (event.target !== event.currentTarget) {\n      return;\n    }\n\n    // Make sure the click starts and ends on the same DOM element.\n    // Releasing an item dragged from the dialog content over the \"backdrop\" also fires\n    // a click event on the container, their closest common ancestor.\n    if (event.target !== this.mouseDownTarget) {\n      return;\n    }\n\n    this.mouseDownTarget = null;\n"
}
~~~

**Result 5**

~~~
Edited packages/material-ui/src/Dialog/Dialog.js (1 replacement(s)).
~~~

#### 6. edit

~~~
{
 "path": "packages/material-ui/src/Dialog/Dialog.js",
 "old": "            onClick={this.handleBackdropClick}\n",
 "new": "            onClick={this.handleBackdropClick}\n            onMouseDown={this.handleMouseDown}\n"
}
~~~

**Result 6**

~~~
Edited packages/material-ui/src/Dialog/Dialog.js (1 replacement(s)).
~~~

#### 7. bash

~~~
NODE_ENV=test npx mocha --exit packages/material-ui/src/{Dialog,Modal,Popover,Drawer,withMobileDialog}/*.test.js packages/material-ui/test/integration/*.test.js 2>&1 | tail -40; npx eslint packages/material-ui/src/Dialog && echo lint ok; npx prettier -l packages/material-ui/src/Dialog/*.js; git status --short
~~~

**Result 7**

~~~
exit code 0, 20.2s
      at childAt (packages/material-ui/test/integration/TableCell.test.js:19:31)
      at Context.mountInTable (packages/material-ui/test/integration/TableCell.test.js:64:21)
      at processImmediate (node:internal/timers:466:21)

  44) <TableRow> integration
       should render without footer class when variant is body, overriding context:
     Error: Method “childAt” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.childAt (node_modules/enzyme/build/ReactWrapper.js:1103:21)
      at childAt (packages/material-ui/test/integration/TableCell.test.js:19:31)
      at Context.mountInTable (packages/material-ui/test/integration/TableCell.test.js:69:21)
      at processImmediate (node:internal/timers:466:21)

  45) <TableRow> integration
       should render with the footer class when variant is footer, overriding context:
     Error: Method “childAt” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.childAt (node_modules/enzyme/build/ReactWrapper.js:1103:21)
      at childAt (packages/material-ui/test/integration/TableCell.test.js:19:31)
      at Context.mountInTable (packages/material-ui/test/integration/TableCell.test.js:74:21)
      at processImmediate (node:internal/timers:466:21)

  46) <TableRow> integration
       should render with the head class when in the context of a table head:
     Error: Method “hasClass” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.hasClass (node_modules/enzyme/build/ReactWrapper.js:1313:21)
      at Context.hasClass (packages/material-ui/test/integration/TableRow.test.js:29:43)
      at processImmediate (node:internal/timers:466:21)

  47) <TableRow> integration
       should render with the footer class when in the context of a table footer:
     Error: Method “hasClass” is meant to be run on 1 node. 0 found instead.
      at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
      at ReactWrapper.hasClass (node_modules/enzyme/build/ReactWrapper.js:1313:21)
      at Context.hasClass (packages/material-ui/test/integration/TableRow.test.js:41:43)
      at processImmediate (node:internal/timers:466:21)



lint ok
 M package.json
 M packages/material-ui/src/Dialog/Dialog.js
 M packages/material-ui/src/Dialog/Dialog.test.js
 M yarn.lock
?? custom-reporter.js

~~~

**Assistant**

~~~
The 47 failures are in unrelated Table and Row code. I'll check whether they come from my change by comparing against a copy of the unmodified tree.
~~~

#### 8. bash

~~~
{
 "command": "T=\"packages/material-ui/src/Dialog/*.test.js packages/material-ui/src/Modal/*.test.js packages/material-ui/src/Popover/*.test.js packages/material-ui/src/Drawer/*.test.js packages/material-ui/src/withMobileDialog/*.test.js packages/material-ui/test/integration/*.test.js\"\ntitles(){ python3 -c \"\nimport json,sys\ns=sys.stdin.read(); d=json.loads(s[s.index('{\\n'):])\nprint(d['stats']['passes'],d['stats']['failures'],file=sys.stderr)\nprint('\\n'.join(sorted(t['fullTitle'] for t in d['failures'])))\"; }\nNODE_ENV=test npx mocha --exit --reporter json $T 2>/dev/null > /tmp/a.json; titles </tmp/a.json >/tmp/a.txt\nrm -rf /tmp/base; mkdir /tmp/base; git archive HEAD | tar x -C /tmp/base; ln -s /testbed/node_modules /tmp/base/node_modules\ncd /tmp/base && NODE_ENV=test npx mocha --exit --reporter json $T 2>/dev/null >/tmp/b.json; titles </tmp/b.json >/tmp/b.txt\ndiff /tmp/a.txt /tmp/b.txt && echo same; cut -c1-40 /tmp/a.txt | sort | uniq -c | sort -rn | head -30\nrm -rf /tmp/base\ncd /testbed; NODE_ENV=test npx mocha --exit packages/material-ui/src/Dialog/Dialog.test.js 2>&1 | tail -20",
 "timeout_s": 200
}
~~~

**Result 8**

~~~
exit code 0, 20.4s
206 47
201 47
same
     14 <MenuList> integration keyboard controls
      7 <TableRow> integration should render wit
      5 <Menu> integration mounted open should s
      4 <NestedMenu> integration mounted open sh
      3 <Menu> integration mounted open should c
      2 <TableRow> integration should render a t
      2 <Select> integration with Dialog should
      2 <MenuList> integration should not crash
      1 <TableRow> integration should render spe
      1 <Popover /> prop: action should be able
      1 <Popover /> on window resize should not
      1 <Menu> integration opening with a select
      1 <Menu> integration mounted open should n
      1 <Menu> integration mounted open should k
      1 <Menu> integration mounted open should f
      1 <Menu> integration closing "before each"
Browserslist: caniuse-lite is outdated. Please run next command `yarn upgrade caniuse-lite browserslist`


  ․․․․․․․․․․․․․․․․․․․․․․․․․

  25 passing (664ms)


~~~

**Assistant**

~~~
Same 47 failures on both. Two of them mention Dialog, and the baseline copy symlinks `node_modules`, so I'll confirm what causes those two.
~~~

#### 9. bash

~~~
python3 -c "
import json
s=open('/tmp/a.json').read(); d=json.loads(s[s.index('{\n'):])
for t in d['failures']:
  if 'Select' in t['fullTitle'] or 'Popover' in t['fullTitle']: print(t['fullTitle'],'\n ',t['err'].get('stack','')[:500])"
cat packages/material-ui/test/integration/Select.test.js | sed -n 1,110p; grep -n "material-ui/core" babel.config.js; ls -la node_modules/@material-ui; git diff packages/material-ui/src/Dialog/Dialog.js
~~~

**Result 9**

~~~
exit code 0, 0.3s
<Popover /> on window resize should not recalculate position if the popover is closed
  TypeError: performance.mark is not a function
    at beginMark (node_modules/react-dom/cjs/react-dom.development.js:9019:15)
    at startWorkLoopTimer (node_modules/react-dom/cjs/react-dom.development.js:9277:5)
    at renderRoot (node_modules/react-dom/cjs/react-dom.development.js:18254:3)
    at performWorkOnRoot (node_modules/react-dom/cjs/react-dom.development.js:19147:7)
    at performWork (node_modules/react-dom/cjs/react-dom.development.js:19059:7)
    at performSyncWork (node_modules/rea
<Popover /> prop: action should be able to access updatePosition function
  AssertionError: Should be a function.: expected false to equal true
    at Context.strictEqual (packages/material-ui/src/Popover/Popover.test.js:810:14)
    at processImmediate (node:internal/timers:466:21)
<Select> integration with Dialog should focus the selected item
  Error: Method “instance” is meant to be run on 1 node. 0 found instead.
    at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
    at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:321:21)
    at Context.instance (packages/material-ui/test/integration/Select.test.js:23:10)
    at processImmediate (node:internal/timers:466:21)
<Select> integration with Dialog should be able to change the selected item
  Error: Method “instance” is meant to be run on 1 node. 0 found instead.
    at ReactWrapper.single (node_modules/enzyme/build/ReactWrapper.js:1700:17)
    at ReactWrapper.instance (node_modules/enzyme/build/ReactWrapper.js:321:21)
    at Context.instance (packages/material-ui/test/integration/Select.test.js:61:10)
    at processImmediate (node:internal/timers:466:21)
import React from 'react';
import { assert } from 'chai';
import { createMount } from 'packages/material-ui/src/test-utils';
import Portal from 'packages/material-ui/src/Portal';
import SelectAndDialog from './fixtures/select/SelectAndDialog';

describe('<Select> integration', () => {
  let mount;

  before(() => {
    mount = createMount();
  });

  after(() => {
    mount.cleanUp();
  });

  describe('with Dialog', () => {
    it('should focus the selected item', done => {
      const wrapper = mount(<SelectAndDialog />);
      const portalLayer = wrapper
        .find(Portal)
        .instance()
        .getMountNode();
      const selectDisplay = portalLayer.querySelector('[data-mui-test="SelectDisplay"]');

      wrapper.setProps({
        MenuProps: {
          onExited: () => {
            assert.strictEqual(
              document.activeElement,
              selectDisplay,
              'should focus back the select input',
            );
            done();
          },
        },
      });

      // Let's open the select component
      selectDisplay.focus();
      selectDisplay.click();

      const dialogPortalLayer = document.querySelectorAll('[data-mui-test="Modal"]')[1];

      assert.strictEqual(
        document.activeElement,
        dialogPortalLayer.querySelectorAll('li')[1],
        'should focus the selected menu item',
      );

      // Now, let's close the select component
      const backdrop = dialogPortalLayer.querySelector('[data-mui-test="Backdrop"]');
      backdrop.click();
    });

    it('should be able to change the selected item', done => {
      const wrapper = mount(<SelectAndDialog />);
      const portalLayer = wrapper
        .find(Portal)
        .instance()
        .getMountNode();
      const selectDisplay = portalLayer.querySelector('[data-mui-test="SelectDisplay"]');

      wrapper.setProps({
        MenuProps: {
          onExited: () => {
            assert.strictEqual(
              document.activeElement,
              selectDisplay,
              'should focus back the select input',
            );
            done();
          },
        },
      });

      // Let's open the select component
      selectDisplay.focus();
      selectDisplay.click();

      const dialogPortalLayer = document.querySelectorAll('[data-mui-test="Modal"]')[1];

      assert.strictEqual(
        document.activeElement,
        dialogPortalLayer.querySelectorAll('li')[1],
        'should focus the selected menu item',
      );

      // Now, let's close the select component
      dialogPortalLayer.querySelectorAll('li')[2].click();
    });
  });
});
31:  '@material-ui/core': './packages/material-ui/src',
total 8
drwxr-xr-x 2 root root 4096 Aug 27  2025 .
drwxr-xr-x 1 root root 4096 Dec 23 03:51 ..
lrwxrwxrwx 1 root root   36 Aug 27  2025 benchmark -> ../../packages/material-ui-benchmark
lrwxrwxrwx 1 root root   34 Aug 27  2025 codemod -> ../../packages/material-ui-codemod
lrwxrwxrwx 1 root root   26 Aug 27  2025 core -> ../../packages/material-ui
lrwxrwxrwx 1 root root   31 Aug 27  2025 docs -> ../../packages/material-ui-docs
lrwxrwxrwx 1 root root   32 Aug 27  2025 icons -> ../../packages/material-ui-icons
lrwxrwxrwx 1 root root   30 Aug 27  2025 lab -> ../../packages/material-ui-lab
lrwxrwxrwx 1 root root   33 Aug 27  2025 styles -> ../../packages/material-ui-styles
lrwxrwxrwx 1 root root   33 Aug 27  2025 system -> ../../packages/material-ui-system
lrwxrwxrwx 1 root root   32 Aug 27  2025 utils -> ../../packages/material-ui-utils
diff --git a/packages/material-ui/src/Dialog/Dialog.js b/packages/material-ui/src/Dialog/Dialog.js
index 669a80c29..a8e6ff477 100644
--- a/packages/material-ui/src/Dialog/Dialog.js
+++ b/packages/material-ui/src/Dialog/Dialog.js
@@ -117,11 +117,26 @@ export const styles = theme => ({
  * Dialogs are overlaid modal paper based components with a backdrop.
  */
 class Dialog extends React.Component {
+  handleMouseDown = event => {
+    this.mouseDownTarget = event.target;
+  };
+
   handleBackdropClick = event => {
+    // Ignore the events not coming from the "backdrop".
+    // We don't want to close the dialog when clicking the dialog content.
     if (event.target !== event.currentTarget) {
       return;
     }

+    // Make sure the click starts and ends on the same DOM element.
+    // Releasing an item dragged from the dialog content over the "backdrop" also fires
+    // a click event on the container, their closest common ancestor.
+    if (event.target !== this.mouseDownTarget) {
+      return;
+    }
+
+    this.mouseDownTarget = null;
+
     if (this.props.onBackdropClick) {
       this.props.onBackdropClick(event);
     }
@@ -192,6 +207,7 @@ class Dialog extends React.Component {
           <div
             className={classNames(classes.container, classes[`scroll${capitalize(scroll)}`])}
             onClick={this.handleBackdropClick}
+            onMouseDown={this.handleMouseDown}
             role="document"
           >
             <PaperComponent

~~~

**Assistant**

~~~
Dragging something out of a `Dialog` and releasing it over the backdrop no longer fires `onBackdropClick` or `onClose`. All 25 Dialog tests pass, including the new drag cases that failed before the fix. I haven't tried the linked sandbox in a real browser.

**Cause:** the Dialog's paper sits inside the container that listens for backdrop clicks. When you press inside the paper and release outside it, the browser fires the `click` on that container, so it looked like a backdrop click.

**Fix (`packages/material-ui/src/Dialog/Dialog.js`):** the container now remembers which element the mouse was pressed on. It ignores a click unless the press and the click happened on that same element. The remembered element is cleared after each backdrop click.

- **Other components:** `Modal`, and so `Popover` and `Drawer`, needed no change. Their backdrop sits beside the content rather than around it, so a drag never triggers its click handler.
- **Types:** there are no prop changes, so the `.d.ts` files are unchanged and I didn't run a type-check.

**Tests:** I added cases for dragging from a child, dragging from the paper, a normal backdrop click, a backdrop click after a drag, and a click with no new press. Lint passes on the Dialog folder.

I also ran the Modal, Popover, Drawer, `withMobileDialog` and integration tests. They show 47 failures, and the same 47 occur on an unmodified copy of the repository. The ones I looked at were missing-element lookups in the Table and Select tests, plus two Popover errors, one of them `performance.mark is not a function`.

**Behaviour change:** a scripted `.click()` on the dialog container with no `mousedown` before it no longer closes the dialog. Tests that simulate backdrop clicks that way will need to send a `mousedown` first.
~~~

Session completed.
