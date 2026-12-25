# sveltejs__svelte-1137

Local evaluation result: unresolved.

Submitted patch SHA-256: `d6e7969564372e1d4c70f75498991e279c2f6dfb525cd7b0b78d269f17f8b933`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json; ls . test test/js test/js/samples; grep -rn "_renderHooks\|oncreate\|_oncreate\|callAll" src --include=* | grep -v node_modules
~~~

**Result 1**

~~~
exit code 0, 0.3s
86a07652 Merge pull request #1124 from nolanlawson/patch-1
53217bd9 Merge pull request #1128 from sveltejs/gh-1127
0a6ffb76 update jsdom; update `window.performance.now` test shim
0a0b8bf7 Add "feed" aria role
c35eb67a Merge pull request #1123 from sveltejs/gh-1109
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.53.0",
  "description": "The magical disappearing UI framework",
  "main": "compiler/svelte.js",
  "files": [
    "compiler",
    "ssr",
    "shared.js",
    "store.js",
    "store.umd.js",
    "README.md"
  ],
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "echo noop",
    "build": "node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js",
    "prepare": "npm run build",
    "dev": "node src/shared/_build.js && rollup -c -w",
    "pretest": "npm run build",
    "prepublishOnly": "npm run lint && npm test",
    "prettier": "prettier --write \"src/**/*.ts\""
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/sveltejs/svelte.git"
  },
  "keywords": [
    "UI",
    "framework",
    "templates",
    "templating"
  ],
  "author": "Rich Harris",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/sveltejs/svelte/issues"
  },
  "homepage": "https://github.com/sveltejs/svelte#README",
  "devDependencies": {
    "@types/mocha": "^2.2.41",
    "@types/node": "^8.0.17",
    "acorn": "^5.1.1",
    "acorn-dynamic-import": "^2.0.2",
    "chalk": "^2.0.1",
    "codecov": "^2.2.0",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha22",
    "eslint": "^4.3.0",
    "eslint-plugin-html": "^3.0.0",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.5.1",
    "glob": "^7.1.1",
    "is-reference": "^1.1.0",
    "jsdom": "^11.6.1",
    "locate-character": "^2.0.0",
    "magic-string": "^0.22.3",
    "mocha": "^3.2.0",
    "nightmare": "^2.10.0",
    "node-resolve": "^1.3.3",
    "nyc": "^11.1.0",
    "prettier": "^1.7.0",
    "reify": "^0.12.3",
    "rollup": "^0.48.2",
    "rollup-plugin-buble": "^0.15.0",
    "rollup-plugin-commonjs": "^8.0.2",
    "rollup-plugin-json": "^2.1.0",
    "rollup-plugin-node-resolve": "^3.0.0",
    "rollup-plugin-replace": "^2.0.0",
    "rollup-plugin-typescript": "^0.8.1",
    "rollup-plugin-virtual": "^1.0.1",
    "rollup-watch": "^4.3.1",
    "source-map": "^0.5.6",
    "source-map-support": "^0.4.8",
    "ts-node": "^3.3.0",
    "tslib": "^1.8.0",
    "typescript": "^2.6.1"
  },
  "nyc": {
    "include": [
      "compiler/svelte.js",
      "shared.js"
    ],
    "sourceMap": true,
    "instrument": true
  }
}
.:
CHANGELOG.md
LICENSE
README.md
appveyor.yml
compiler
mocha.coverage.opts
mocha.opts
node_modules
package-lock.json
package.json
rollup.config.js
rollup.store.config.js
shared.js
src
ssr
store.js
store.umd.js
test
tsconfig.json
yarn.lock

test:
create
css
custom-elements
formats
helpers.js
hydration
js
parser
preprocess
runtime
server-side-rendering
setup.js
sourcemaps
store
test.js
validator

test/js:
README.md
index.js
samples
update.js

test/js/samples:
collapses-text-around-comments
component-static
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
deconflict-globals
do-use-dataset
dont-use-dataset-in-legacy
dont-use-dataset-in-svg
each-block-changed-check
event-handlers-custom
head-no-whitespace
if-block-no-update
if-block-simple
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
input-without-blowback-guard
legacy-input-type
legacy-quote-class
media-bindings
non-imported-component
onrender-onteardown-rewritten
setup-method
ssr-no-oncreate-etc
svg-title
title
use-elements-as-anchors
window-binding-scroll
src/validate/js/index.ts:37:			if (props.has('oncreate') && props.has('onrender')) {
src/validate/js/index.ts:39:					'Cannot have both oncreate and onrender',
src/validate/js/propValidators/index.ts:3:import oncreate from './oncreate';
src/validate/js/propValidators/index.ts:22:	oncreate,
src/validate/js/propValidators/oncreate.ts:5:export default function oncreate(validator: Validator, prop: Node) {
src/validate/js/propValidators/oncreate.ts:9:				`'oncreate' should be a function expression, not an arrow function expression`,
src/validate/js/propValidators/onrender.ts:1:import oncreate from './oncreate';
src/validate/js/propValidators/onrender.ts:7:		`'onrender' has been deprecated in favour of 'oncreate', and will cause an error in Svelte 2.x`,
src/validate/js/propValidators/onrender.ts:10:	oncreate(validator, prop);
src/shared/index.js:141:	callAll(this.root._beforecreate);
src/shared/index.js:142:	callAll(this.root._oncreate);
src/shared/index.js:143:	callAll(this.root._aftercreate);
src/shared/index.js:179:export function callAll(fns) {
src/generators/Generator.ts:596:				if (templateProperties.onrender) templateProperties.oncreate = templateProperties.onrender; // remove after v2
src/generators/Generator.ts:597:				if (templateProperties.oncreate && dom) {
src/generators/Generator.ts:598:					addDeclaration('oncreate', templateProperties.oncreate.value);
src/generators/dom/index.ts:244:		${templateProperties.oncreate && `var _oncreate = %oncreate.bind(this);`}
src/generators/dom/index.ts:246:		${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
src/generators/dom/index.ts:248:				this._oncreate = [${templateProperties.oncreate && `_oncreate`}];
src/generators/dom/index.ts:251:			} ${templateProperties.oncreate && deindent`
src/generators/dom/index.ts:253:					this.root._oncreate.push(_oncreate);
src/generators/dom/index.ts:281:				${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
src/generators/dom/index.ts:283:					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
src/generators/dom/index.ts:284:					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
src/generators/dom/index.ts:285:					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
src/generators/dom/shared.ts:47:	"set": "function set(newState) {\n\tthis._set(assign({}, newState));\n\tif (this.root._lock) return;\n\tthis.root._lock = true;\n\tcallAll(this.root._beforecreate);\n\tcallAll(this.root._oncreate);\n\tcallAll(this.root._aftercreate);\n\tthis.root._lock = false;\n}",
src/generators/dom/shared.ts:50:	"callAll": "function callAll(fns) {\n\twhile (fns && fns.length) fns.pop()();\n}",
src/generators/nodes/AwaitBlock.ts:105:		// any oncreate handlers. We could have a dedicated `flush()` method

~~~

#### 2. bash

~~~
ls test/runtime/samples | grep -i "create\|hook\|render\|order\|lifecycle"; git log --oneline -S_renderHooks | head -20; cat src/shared/index.js; cat src/generators/dom/index.*
~~~

**Result 2**

~~~
exit code 0, 0.4s
await-component-oncreate
bindings-before-oncreate
dynamic-component-bindings-recreated
events-lifecycle
lifecycle-events
oncreate-async
oncreate-async-arrow
oncreate-async-arrow-block
onrender-chain
onrender-fires-when-ready
onrender-fires-when-ready-nested
set-in-observe-dedupes-renders
set-in-oncreate
d89d70e7 rename _renderHooks to _oncreate, since thats all its used for
739a832c remove some files from repo
bf78dcc8 remove generated shared.ts file from repo
34170a5e compare bundled output with expectations
1c5e6e74 rename all (almost) .js files
7db27152 increase test coverage
45a9ce05 handle bidirectional transitions differently
2a5b0ee1 support very basic outro transitions
8ccad1f1 first working intro transition, woooo
e56f09df clone before set — fixes #479
f43e71b9 remove #433 test for now
803d1d27 move test/generator to test/runtime, and have separate input -> output tests for codegen. add test for #433
6de2ee1b update gitignore, remove some files from repo
60ed068a move tests around to facilitate registering babel based on environment
3235b2c3 always flush render hooks, even if initiator is a nested component (#263)
37edc196 remove built compiler files from repo
7684afb2 move files into src in preparation for SSR integration
0f464d79 only fire onrender hooks once component is in the DOM – fixes #18
import { assign } from './utils.js';
import { noop } from './utils.js';
export * from './dom.js';
export * from './transitions.js';
export * from './utils.js';

export function blankObject() {
	return Object.create(null);
}

export function destroy(detach) {
	this.destroy = noop;
	this.fire('destroy');
	this.set = this.get = noop;

	if (detach !== false) this._fragment.u();
	this._fragment.d();
	this._fragment = this._state = null;
}

export function destroyDev(detach) {
	destroy.call(this, detach);
	this.destroy = function() {
		console.warn('Component was already destroyed');
	};
}

export function differs(a, b) {
	return a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

export function dispatchObservers(component, group, changed, newState, oldState) {
	for (var key in group) {
		if (!changed[key]) continue;

		var newValue = newState[key];
		var oldValue = oldState[key];

		var callbacks = group[key];
		if (!callbacks) continue;

		for (var i = 0; i < callbacks.length; i += 1) {
			var callback = callbacks[i];
			if (callback.__calling) continue;

			callback.__calling = true;
			callback.call(component, newValue, oldValue);
			callback.__calling = false;
		}
	}
}

export function fire(eventName, data) {
	var handlers =
		eventName in this._handlers && this._handlers[eventName].slice();
	if (!handlers) return;

	for (var i = 0; i < handlers.length; i += 1) {
		handlers[i].call(this, data);
	}
}

export function get(key) {
	return key ? this._state[key] : this._state;
}

export function init(component, options) {
	component._observers = { pre: blankObject(), post: blankObject() };
	component._handlers = blankObject();
	component._bind = options._bind;

	component.options = options;
	component.root = options.root || component;
	component.store = component.root.store || options.store;
}

export function observe(key, callback, options) {
	var group = options && options.defer
		? this._observers.post
		: this._observers.pre;

	(group[key] || (group[key] = [])).push(callback);

	if (!options || options.init !== false) {
		callback.__calling = true;
		callback.call(this, this._state[key]);
		callback.__calling = false;
	}

	return {
		cancel: function() {
			var index = group[key].indexOf(callback);
			if (~index) group[key].splice(index, 1);
		}
	};
}

export function observeDev(key, callback, options) {
	var c = (key = '' + key).search(/[^\w]/);
	if (c > -1) {
		var message =
			'The first argument to component.observe(...) must be the name of a top-level property';
		if (c > 0)
			message += ", i.e. '" + key.slice(0, c) + "' rather than '" + key + "'";

		throw new Error(message);
	}

	return observe.call(this, key, callback, options);
}

export function on(eventName, handler) {
	if (eventName === 'teardown') return this.on('destroy', handler);

	var handlers = this._handlers[eventName] || (this._handlers[eventName] = []);
	handlers.push(handler);

	return {
		cancel: function() {
			var index = handlers.indexOf(handler);
			if (~index) handlers.splice(index, 1);
		}
	};
}

export function onDev(eventName, handler) {
	if (eventName === 'teardown') {
		console.warn(
			"Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2"
		);
		return this.on('destroy', handler);
	}

	return on.call(this, eventName, handler);
}

export function set(newState) {
	this._set(assign({}, newState));
	if (this.root._lock) return;
	this.root._lock = true;
	callAll(this.root._beforecreate);
	callAll(this.root._oncreate);
	callAll(this.root._aftercreate);
	this.root._lock = false;
}

export function _set(newState) {
	var oldState = this._state,
		changed = {},
		dirty = false;

	for (var key in newState) {
		if (differs(newState[key], oldState[key])) changed[key] = dirty = true;
	}
	if (!dirty) return;

	this._state = assign({}, oldState, newState);
	this._recompute(changed, this._state);
	if (this._bind) this._bind(changed, this._state);

	if (this._fragment) {
		dispatchObservers(this, this._observers.pre, changed, this._state, oldState);
		this._fragment.p(changed, this._state);
		dispatchObservers(this, this._observers.post, changed, this._state, oldState);
	}
}

export function setDev(newState) {
	if (typeof newState !== 'object') {
		throw new Error(
			this._debugName + '.set was called without an object of data key-values to update.'
		);
	}

	this._checkReadOnly(newState);
	set.call(this, newState);
}

export function callAll(fns) {
	while (fns && fns.length) fns.pop()();
}

export function _mount(target, anchor) {
	this._fragment.m(target, anchor);
}

export function _unmount() {
	if (this._fragment
...[4724 characters omitted]...
deindent`
			function @add_css() {
				var style = @createElement("style");
				style.id = '${generator.stylesheet.id}-style';
				style.textContent = ${styles};
				@appendNode(style, document.head);
			}
		`);
	}

	generator.blocks.forEach(block => {
		builder.addBlock(block.toString());
	});

	const sharedPath: string = options.shared === true
		? 'svelte/shared.js'
		: options.shared || '';

	const prototypeBase =
		`${name}.prototype` +
		(templateProperties.methods ? `, %methods` : '');
	const proto = sharedPath
		? `@proto`
		: deindent`
		{
			${['destroy', 'get', 'fire', 'observe', 'on', 'set', 'teardown', '_set', '_mount', '_unmount']
				.map(n => `${n}: @${n === 'teardown' ? 'destroy' : n}`)
				.join(',\n')}
		}`;

	const debugName = `<${generator.customElement ? generator.tag : name}>`;

	// generate initial state object
	const expectedProperties = Array.from(generator.expectedProperties);
	const globals = expectedProperties.filter(prop => globalWhitelist.has(prop));
	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];
	const initialState = [];

	if (globals.length > 0) {
		initialState.push(`{ ${globals.map(prop => `${prop} : ${prop}`).join(', ')} }`);
	}

	if (storeProps.length > 0) {
		initialState.push(`this.store._init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`);
	}

	if (templateProperties.data) {
		initialState.push(`%data()`);
	} else if (globals.length === 0 && storeProps.length === 0) {
		initialState.push('{}');
	}

	initialState.push(`options.data`);

	const constructorBody = deindent`
		${options.dev && `this._debugName = '${debugName}';`}
		${options.dev && !generator.customElement &&
			`if (!options || (!options.target && !options.root)) throw new Error("'target' is a required option");`}
		@init(this, options);
		${templateProperties.store && `this.store = %store();`}
		${generator.usesRefs && `this.refs = {};`}
		this._state = @assign(${initialState.join(', ')});
		${storeProps.length > 0 && `this.store._add(this, [${storeProps.map(prop => `"${prop.slice(1)}"`)}]);`}
		${generator.metaBindings}
		${computations.length && `this._recompute({ ${Array.from(computationDeps).map(dep => `${dep}: 1`).join(', ')} }, this._state);`}
		${options.dev &&
			Array.from(generator.expectedProperties).map(prop => {
				const message = generator.components.has(prop) ?
					`${debugName} expected to find '${prop}' in \`data\`, but found it in \`components\` instead` :
					`${debugName} was created without expected data property '${prop}'`;
				return `if (!('${prop}' in this._state)) console.warn("${message}");`
			})}
		${generator.bindingGroups.length &&
			`this._bindingGroups = [${Array(generator.bindingGroups.length).fill('[]').join(', ')}];`}

		${(templateProperties.ondestroy || storeProps.length) && (
			`this._handlers.destroy = [${
				[templateProperties.ondestroy && `%ondestroy`, storeProps.length && `@removeFromStore`].filter(Boolean).join(', ')
			}];`
		)}

		${generator.slots.size && `this._slotted = options.slots || {};`}

		${generator.customElement ?
			deindent`
				this.attachShadow({ mode: 'open' });
				${css && `this.shadowRoot.innerHTML = \`<style>${escape(css, { onlyEscapeAtSymbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${cssMap.toUrl()} */` : ''}</style>\`;`}
			` :
			(generator.stylesheet.hasStyles && options.css !== false &&
			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
		}

		${templateProperties.oncreate && `var _oncreate = %oncreate.bind(this);`}

		${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
			if (!options.root) {
				this._oncreate = [${templateProperties.oncreate && `_oncreate`}];
				${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
				${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
			} ${templateProperties.oncreate && deindent`
				else {
					this.root._oncreate.push(_oncreate);
				}
			`}
		`}

		${generator.slots.size && `this.slots = {};`}

		this._fragment = @create_main_fragment(this._state, this);

		${generator.customElement ? deindent`
			this._fragment.c();
			this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(this.shadowRoot, null);

			if (options.target) this._mount(options.target, options.anchor || null);
		` : deindent`
			if (options.target) {
				${generator.hydratable
					? deindent`
						var nodes = @children(options.target);
						options.hydrate ? this._fragment.l(nodes) : this._fragment.c();
						nodes.forEach(@detachNode);
					` :
					deindent`
						${options.dev && `if (options.hydrate) throw new Error("options.hydrate only works if the component was compiled with the \`hydratable: true\` option");`}
						this._fragment.c();
					`}
				this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(options.target, options.anchor || null);

				${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
					${generator.hasComponents && `this._lock = true;`}
					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
					${generator.hasComponents && `this._lock = false;`}
				`}
			}
		`}
	`;

	if (generator.customElement) {
		const props = generator.props || Array.from(generator.expectedProperties);

		builder.addBlock(deindent`
			class ${name} extends HTMLElement {
				constructor(options = {}) {
					super();
					${constructorBody}
				}

				static get observedAttributes() {
					return ${JSON.stringify(props)};
				}

				${props.map(prop => deindent`
					get ${prop}() {
						return this.get('${prop}');
					}

					set ${prop}(value) {
						this.set({ ${prop}: value });
					}
				`).join('\n\n')}

				${generator.slots.size && deindent`
					connectedCallback() {
						Object.keys(this._slotted).forEach(key => {
							this.appendChild(this._slotted[key]);
						});
					}`}

				attributeChangedCallback(attr, oldValue, newValue) {
					this.set({ [attr]: newValue });
				}
			}

			customElements.define("${generator.tag}", ${name});
			@assign(${prototypeBase}, ${proto}, {
				_mount(target, anchor) {
					target.insertBefore(this, anchor);
				},

				_unmount() {
					this.parentNode.removeChild(this);
				}
			});
		`);
	} else {
		builder.addBlock(deindent`
			function ${name}(options) {
				${constructorBody}
			}

			@assign(${prototypeBase}, ${proto});
		`);
	}

	builder.addBlock(deindent`
		${options.dev && deindent`
			${name}.prototype._checkReadOnly = function _checkReadOnly(newState) {
				${Array.from(generator.readonly).map(
					prop =>
						`if ('${prop}' in newState && !this._updatingReadonlyProperty) throw new Error("${debugName}: Cannot set read-only property '${prop}'");`
				)}
			};
		`}

		${computations.length ? deindent`
			${name}.prototype._recompute = function _recompute(changed, state) {
				${computationBuilder}
			}
		` : (!sharedPath && `${name}.prototype._recompute = @noop;`)}

		${templateProperties.setup && `%setup(${name});`}

		${templateProperties.preload && `${name}.preload = %preload;`}
	`);

	const usedHelpers = new Set();

	let result = builder
		.toString()
		.replace(/(%+|@+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
			if (sigil === '@') {
				if (name in shared) {
					if (options.dev && `${name}Dev` in shared) name = `${name}Dev`;
					usedHelpers.add(name);
				}

				return generator.alias(name);
			}

			if (sigil === '%') {
				return generator.templateVars.get(name);
			}

			return sigil.slice(1) + name;
		});

	let helpers;

	if (sharedPath) {
		if (format !== 'es' && format !== 'cjs') {
			throw new Error(`Components with shared helpers must be compiled with \`format: 'es'\` or \`format: 'cjs'\``);
		}
		const used = Array.from(usedHelpers).sort();
		helpers = used.map(name => {
			const alias = generator.alias(name);
			return { name, alias };
		});
	} else {
		let inlineHelpers = '';

		usedHelpers.forEach(key => {
			const str = shared[key];
			const code = new MagicString(str);
			const expression = parseExpressionAt(str, 0);

			let { scope } = annotateWithScopes(expression);

			walk(expression, {
				enter(node: Node, parent: Node) {
					if (node._scope) scope = node._scope;

					if (
						node.type === 'Identifier' &&
						isReference(node, parent) &&
						!scope.has(node.name)
					) {
						if (node.name in shared) {
							// this helper function depends on another one
							const dependency = node.name;
							usedHelpers.add(dependency);

							const alias = generator.alias(dependency);
							if (alias !== node.name)
								code.overwrite(node.start, node.end, alias);
						}
					}
				},

				leave(node: Node) {
					if (node._scope) scope = scope.parent;
				},
			});

			if (key === 'transitionManager') {
				// special case
				const global = `_svelteTransitionManager`;

				inlineHelpers += `\n\nvar ${generator.alias('transitionManager')} = window.${global} || (window.${global} = ${code});\n\n`;
			} else {
				const alias = generator.alias(expression.id.name);
				if (alias !== expression.id.name)
					code.overwrite(expression.id.start, expression.id.end, alias);

				inlineHelpers += `\n\n${code}`;
			}
		});

		result += inlineHelpers;
	}

	const filename = options.filename && (
		typeof process !== 'undefined' ? options.filename.replace(process.cwd(), '').replace(/^[\/\\]/, '') : options.filename
	);

	return generator.generate(result, options, {
		banner: `/* ${filename ? `${filename} ` : ``}generated by Svelte v${"__VERSION__"} */`,
		sharedPath,
		helpers,
		name,
		format,
	});
}

~~~

#### 3. bash

~~~
cat test/js/index.js mocha.opts; grep -rln "_oncreate\|callAll" test --include=*.js | grep -v node_modules; cat test/js/samples/onrender-onteardown-rewritten/*; grep -rn "_beforecreate\|_aftercreate\|_oncreate\|_lock" src/ --include=*.ts --include=*.js | grep -v "dom/shared.ts"
~~~

**Result 3**

~~~
exit code 0, 0.2s
import assert from "assert";
import * as fs from "fs";
import * as path from "path";
import { rollup } from "rollup";
import { loadConfig, svelte } from "../helpers.js";

describe("js", () => {
	fs.readdirSync("test/js/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve("test/js/samples", dir);
			const config = loadConfig(`${dir}/_config.js`);

			const input = fs
				.readFileSync(`${dir}/input.html`, "utf-8")
				.replace(/\s+$/, "");

			let actual;

			try {
				const options = Object.assign(config.options || {}, {
					shared: true
				});

				actual = svelte.compile(input, options).code.replace(/generated by Svelte v\d+\.\d+\.\d+/, 'generated by Svelte vX.Y.Z');
			} catch (err) {
				console.log(err.frame);
				throw err;
			}

			fs.writeFileSync(`${dir}/_actual.js`, actual);

			return rollup({
				input: `${dir}/_actual.js`,
				plugins: [
					{
						resolveId(importee, importer) {
							if (!importer) return importee;
							if (importee === "svelte/shared.js")
								return path.resolve("shared.js");
							return null;
						}
					}
				]
			}).then(bundle => {
				return bundle.generate({ format: "es" });
			}).then(({ code }) => {
				fs.writeFileSync(`${dir}/_actual-bundle.js`, code);

				const expected = fs.readFileSync(`${dir}/expected.js`, "utf-8");
				const expectedBundle = fs.readFileSync(
					`${dir}/expected-bundle.js`,
					"utf-8"
				);

				assert.equal(
					actual.trim().replace(/^[ \t]+$/gm, ""),
					expected.trim().replace(/^[ \t]+$/gm, "")
				);

				assert.equal(
					code.trim().replace(/^[ \t]+$/gm, ""),
					expectedBundle.trim().replace(/^[ \t]+$/gm, "")
				);
			}).catch(err => {
				if (err.loc) console.error(err.loc);
				throw err;
			});
		});
	});
});
test/test.jstest/js/samples/non-imported-component/expected-bundle.js
test/js/samples/non-imported-component/expected.js
test/js/samples/each-block-changed-check/expected-bundle.js
test/js/samples/inline-style-optimized-multiple/expected-bundle.js
test/js/samples/window-binding-scroll/expected-bundle.js
test/js/samples/if-block-simple/expected-bundle.js
test/js/samples/media-bindings/expected-bundle.js
test/js/samples/media-bindings/expected.js
test/js/samples/svg-title/expected-bundle.js
test/js/samples/css-media-query/expected-bundle.js
test/js/samples/use-elements-as-anchors/expected-bundle.js
test/js/samples/event-handlers-custom/expected-bundle.js
test/js/samples/legacy-quote-class/expected-bundle.js
test/js/samples/onrender-onteardown-rewritten/expected-bundle.js
test/js/samples/onrender-onteardown-rewritten/expected.js
test/js/samples/do-use-dataset/expected-bundle.js
test/js/samples/inline-style-optimized-url/expected-bundle.js
test/js/samples/input-without-blowback-guard/expected-bundle.js
test/js/samples/computed-collapsed-if/expected-bundle.js
test/js/samples/setup-method/expected-bundle.js
test/js/samples/head-no-whitespace/expected-bundle.js
test/js/samples/inline-style-optimized/expected-bundle.js
test/js/samples/collapses-text-around-comments/expected-bundle.js
test/js/samples/title/expected-bundle.js
test/js/samples/inline-style-unoptimized/expected-bundle.js
test/js/samples/deconflict-globals/expected-bundle.js
test/js/samples/deconflict-globals/expected.js
test/js/samples/if-block-no-update/expected-bundle.js
test/js/samples/component-static/expected-bundle.js
test/js/samples/component-static/expected.js
test/js/samples/legacy-input-type/expected-bundle.js
test/js/samples/dont-use-dataset-in-legacy/expected-bundle.js
test/js/samples/css-shadow-dom-keyframes/expected-bundle.js
test/js/samples/dont-use-dataset-in-svg/expected-bundle.js
function noop() {}

function assign(target) {
	var k,
		source,
		i = 1,
		len = arguments.length;
	for (; i < len; i++) {
		source = arguments[i];
		for (k in source) target[k] = source[k];
	}

	return target;
}

function blankObject() {
	return Object.create(null);
}

function destroy(detach) {
	this.destroy = noop;
	this.fire('destroy');
	this.set = this.get = noop;

	if (detach !== false) this._fragment.u();
	this._fragment.d();
	this._fragment = this._state = null;
}

function differs(a, b) {
	return a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

function dispatchObservers(component, group, changed, newState, oldState) {
	for (var key in group) {
		if (!changed[key]) continue;

		var newValue = newState[key];
		var oldValue = oldState[key];

		var callbacks = group[key];
		if (!callbacks) continue;

		for (var i = 0; i < callbacks.length; i += 1) {
			var callback = callbacks[i];
			if (callback.__calling) continue;

			callback.__calling = true;
			callback.call(component, newValue, oldValue);
			callback.__calling = false;
		}
	}
}

function fire(eventName, data) {
	var handlers =
		eventName in this._handlers && this._handlers[eventName].slice();
	if (!handlers) return;

	for (var i = 0; i < handlers.length; i += 1) {
		handlers[i].call(this, data);
	}
}

function get(key) {
	return key ? this._state[key] : this._state;
}

function init(component, options) {
	component._observers = { pre: blankObject(), post: blankObject() };
	component._handlers = blankObject();
	component._bind = options._bind;

	component.options = options;
	component.root = options.root || component;
	component.store = component.root.store || options.store;
}

function observe(key, callback, options) {
	var group = options && options.defer
		? this._observers.post
		: this._observers.pre;

	(group[key] || (group[key] = [])).push(callback);

	if (!options || options.init !== false) {
		callback.__calling = true;
		callback.call(this, this._state[key]);
		callback.__calling = false;
	}

	return {
		cancel: function() {
			var index = group[key].indexOf(callback);
			if (~index) group[key].splice(index, 1);
		}
	};
}

function on(eventName, handler) {
	if (eventName === 'teardown') return this.on('destroy', handler);

	var handlers = this._handlers[eventName] || (this._handlers[eventName] = []);
	handlers.push(handler);

	return {
		cancel: function() {
			var index = handlers.indexOf(handler);
			if (~index) handlers.splice(index, 1);
		}
	};
}

function set(newState) {
	this._set(assign({}, newState));
	if (this.root._lock) return;
	this.root._lock = true;
	callAll(this.root._beforecreate);
	callAll(this.root._oncreate);
	callAll(this.root._aftercreate);
	this.root._lock = false;
}

function _set(newState) {
	var oldState = this._state,
		changed = {},
		dirty = false;

	for (var key in newState) {
		if (differs(newState[key], oldState[key])) changed[key] = dirty = true;
	}
	if (!dirty) return;

	this._state = assign({}, oldState, newState);
	this._recompute(changed, this._state);
	if (this._bind) this._bind(changed, this._state);

	if (this._fragment) {
		dispatchObservers(this, this._observers.pre, changed, this._state, oldState);
		this._fragment.p(changed, this._state);
		dispatchObservers(this, this._observers.post, changed, this._state, oldState);
	}
}

function callAll(fns) {
	while (fns && fns.length) fns.pop()();
}

function _mount(target, anchor) {
	this._fragment.m(target, anchor);
}

function _unmount() {
	if (this._fragment) this._fragment.u();
}

var proto = {
	destroy: destroy,
	get: get,
	fire: fire,
	observe: observe,
	on: on,
	set: set,
	teardown: destroy,
	_recompute: noop,
	_set: _set,
	_mount: _mount,
	_unmount: _unmount
};

/* generated by Svelte vX.Y.Z */
function oncreate() {}

function ondestroy() {}

function create_main_fragment(state, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._handlers.destroy = [ondestroy];

	var _oncreate = oncreate.bind(this);

	if (!options.root) {
		this._oncreate = [_oncreate];
	} else {
        this.root._oncreate.push(_oncreate);
	 }

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

		callAll(this._oncreate);
	}
}

assign(SvelteComponent.prototype, proto);

export default SvelteComponent;
/* generated by Svelte vX.Y.Z */
import { assign, callAll, init, noop, proto } from "svelte/shared.js";

function oncreate() {};

function ondestroy() {};

function create_main_fragment(state, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._handlers.destroy = [ondestroy];

	var _oncreate = oncreate.bind(this);

	if (!options.root) {
		this._oncreate = [_oncreate];
	} else {
        this.root._oncreate.push(_oncreate);
	 }

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

		callAll(this._oncreate);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;<script>
	export default {
		// this test should be removed in v2
		onrender () {},
		onteardown () {}
	};
</script>src/shared/index.js:139:	if (this.root._lock) return;
src/shared/index.js:140:	this.root._lock = true;
src/shared/index.js:141:	callAll(this.root._beforecreate);
src/shared/index.js:142:	callAll(this.root._oncreate);
src/shared/index.js:143:	callAll(this.root._aftercreate);
src/shared/index.js:144:	this.root._lock = false;
src/generators/dom/index.ts:244:		${templateProperties.oncreate && `var _oncreate = %oncreate.bind(this);`}
src/generators/dom/index.ts:248:				this._oncreate = [${templateProperties.oncreate && `_oncreate`}];
src/generators/dom/index.ts:249:				${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
src/generators/dom/index.ts:250:				${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
src/generators/dom/index.ts:253:					this.root._oncreate.push(_oncreate);
src/generators/dom/index.ts:282:					${generator.hasComponents && `this._lock = true;`}
src/generators/dom/index.ts:283:					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
src/generators/dom/index.ts:284:					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
src/generators/dom/index.ts:285:					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
src/generators/dom/index.ts:286:					${generator.hasComponents && `this._lock = false;`}
src/generators/nodes/Component.ts:220:					#component.root._beforecreate.push(function() {
src/generators/nodes/Element.ts:549:					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`
src/generators/nodes/Element.ts:578:				#component.root._aftercreate.push(function() {
src/generators/nodes/Element.ts:615:					#component.root._aftercreate.push(function() {

~~~

#### 4. bash

~~~
for d in onrender-chain onrender-fires-when-ready-nested bindings-before-oncreate await-component-oncreate; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; cat test/runtime/index.js; git check-ignore src/generators/dom/shared.ts shared.js compiler; head -20 CHANGELOG.md; git log --format='%h %ad %s' -5 -- test/js/samples/onrender-onteardown-rewritten
~~~

**Result 4**

~~~
exit code 0, 0.5s
== test/runtime/samples/onrender-chain/Item.html
<span>{{foo}}</span>

<script>
	export default {
		data () {
			return {
				foo: 'XX'
			};
		},
		oncreate () {
			this.observe( 'item', item => {
				this.set({ foo: item });
			});
		}
	};
</script>
== test/runtime/samples/onrender-chain/List.html
{{#each items as item}}
	<Item item={{item}} />
{{/each}}

<script>
	import Item from './Item.html';

	export default {
		data () {
			return {
				items: [ 3, 2, 1 ]
			};
		},
		methods: {
			update () {
				this.set({
					items: [ 1, 2, 3, 4, 5 ]
				});
			}
		},
		components: {
			Item
		}
	};
</script>
== test/runtime/samples/onrender-chain/_config.js
export default {
	'skip-ssr': true,

	html: `
		<span>3</span><span>2</span><span>1</span>
	`,

	test ( assert, component, target ) {
		component.refs.list.update();

		assert.htmlEqual( target.innerHTML, `
			<span>1</span><span>2</span><span>3</span><span>4</span><span>5</span>
		` );

		component.destroy();
	}
};
== test/runtime/samples/onrender-chain/main.html
<List ref:list/>

<script>
	import List from './List.html';

	export default {
		components: {
			List
		}
	};
</script>
== test/runtime/samples/onrender-fires-when-ready-nested/ParentWidget.html
<Widget/>{{#if foo}}<Widget/>{{/if}}

<script>
	import Widget from './Widget.html';

	export default {
		components: {
			Widget
		}
	};
</script>
== test/runtime/samples/onrender-fires-when-ready-nested/Widget.html
<p ref:x>{{inDocument}}</p>

<script>
	export default {
		oncreate () {
			this.set({ inDocument: document.contains( this.refs.x ) })
		}
	};
</script>
== test/runtime/samples/onrender-fires-when-ready-nested/_config.js
export default {
	'skip-ssr': true, // uses oncreate

	html: `<div><p>true</p>\n<p>true</p></div>`
};
== test/runtime/samples/onrender-fires-when-ready-nested/main.html
<div>
	<Widget/>
	<ParentWidget />
</div>

<script>
	import Widget from './Widget.html';
	import ParentWidget from './ParentWidget.html';

	export default {
		components: {
			Widget,
			ParentWidget
		}
	};
</script>
== test/runtime/samples/bindings-before-oncreate/One.html
<Two bind:foo/>

<script>
	import Two from './Two.html';

	export default {
		components: {
			Two
		},

		oncreate() {
			this.snapshot = this.get('foo');
		}
	};
</script>== test/runtime/samples/bindings-before-oncreate/Two.html
<script>
	export default {
		data() {
			return {
				bar: 1
			};
		},

		computed: {
			foo(bar) {
				return bar * 2;
			}
		}
	};
</script>== test/runtime/samples/bindings-before-oncreate/_config.js
export default {
	test(assert, component) {
		assert.equal(component.refs.one.snapshot, 2);
	}
};== test/runtime/samples/bindings-before-oncreate/main.html
<One ref:one/>

<script>
	import One from './One.html';

	export default {
		components: { One }
	};
</script>== test/runtime/samples/await-component-oncreate/Foo.html
<p>{{value}}</p>
<p>{{called}}</p>

<script>
	export default {
		data() {
			return { called: false };
		},

		oncreate() {
			this.set({ called: true });
		}
	};
</script>== test/runtime/samples/await-component-oncreate/_config.js
const promise = Promise.resolve(42);

export default {
	data: {
		promise
	},

	test(assert, component, target) {
		return promise.then(() => {
			assert.htmlEqual(target.innerHTML, `
				<p>42</p>
				<p>true</p>
			`);
		});
	}
};== test/runtime/samples/await-component-oncreate/main.html
{{#await promise then value}}
	<Foo :value />
{{/await}}

<script>
	import Foo from './Foo.html';

	export default {
		components: {
			Foo
		}
	};
</script>import assert from "assert";
import chalk from 'chalk';
import * as path from "path";
import * as fs from "fs";
import * as acorn from "acorn";
import { transitionManager } from "../../shared.js";

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual,
	spaces
} from "../helpers.js";

let svelte;

let compileOptions = null;

function getName(filename) {
	const base = path.basename(filename).replace(".html", "");
	return base[0].toUpperCase() + base.slice(1);
}

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), format: 'cjs' },
				compileOptions
			);

			const { code } = svelte.compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, shared, hydrate) {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} (${shared ? 'shared' : 'inline'} helpers${hydrate ? ' , hydration' : ''})`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			const cwd = path.resolve(`test/runtime/samples/${dir}`);
			global.document.title = '';

			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.hydratable = hydrate;
			compileOptions.dev = config.dev;
			compileOptions.store = !!config.store;

			// check that no ES2015+ syntax slipped in
			if (!config.allowES2015) {
				try {
					const source = fs.readFileSync(
						`test/runtime/samples/${dir}/main.html`,
						"utf-8"
					);
					const { code } = svelte.compile(source, compileOptions);
					const startIndex = code.indexOf("function create_main_fragment"); // may change!
					if (startIndex === -1) throw new Error("missing create_main_fragment");
					const endIndex = code.lastIndexOf("export default");
					const es5 =
						code.slice(0, startIndex).split('\n').map(x => spaces(x.length)).join('\n') +
						code.slice(startIndex, endIndex);

					acorn.parse(es5, { ecmaVersion: 5 });

					if (/Object\.assign/.test(es5)) {
						throw new Error(
							"cannot use Object.assign in generated code, as it is not supported everywhere"
						);
					}
				} catch (err) {
					failed.add(dir);
					if (err.frame) {
						console.error(chalk.red(err.frame)); // eslint-disable-line no-console
					}
					showOutput(cwd, { shared, format: 'cjs', store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
					throw err;
				}
			}

			Object.keys(require.cache)
				.filter(x => x.endsWith(".html"))
				.forEach(file => {
					delete require.cache[file];
				});

			let SvelteComponent;

			let unintendedError = null;

			const window = env();

			return Promise.resolve()
				.then(() => {
					// set of hacks to support transition tests
					transitionManager.running = false;
					transitionManager.transitions = [];

					const raf = {
						time: 0,
						callback: null,
						tick: now => {
							raf.time = now;
							if (raf.callback) raf.callback();
						}
					};
					window.performance.now = () => raf.time;
					global.requestAnimationFrame = cb => {
						let called = false;
						raf.callback = () => {
							if (!called) {
								called = true;
								cb();
							}
						};
					};

					try {
						SvelteComponent = require(`./samples/${dir}/main.html`);
					} catch (err) {
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
						throw err;
					}

					global.window = window;

					// Put the constructor on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector("main");

					const warnings = [];
					const warn = console.warn;
					console.warn = warning => {
						warnings.push(warning);
					};

					const options = Object.assign({}, {
						target,
						hydrate,
						data: config.data,
						store: (config.store !== true && config.store)
					}, config.options || {});

					const component = new SvelteComponent(options);

					console.warn = warn;

					if (config.error) {
						unintendedError = true;
						throw new Error("Expected a runtime error");
					}

					if (config.warnings) {
						assert.deepEqual(warnings, config.warnings);
					} else if (warnings.length) {
						unintendedError = true;
						throw new Error("Received unexpected warnings");
					}

					if (config.html) {
						assert.htmlEqual(target.innerHTML, config.html);
					}

					if (config.test) {
						return Promise.resolve(config.test(assert, component, target, window, raf)).then(() => {
							component.destroy();
						});
					} else {
						component.destroy();
						assert.equal(target.innerHTML, "");
					}
				})
				.catch(err => {
					if (config.error && !unintendedError) {
						config.error(assert, err);
					} else {
						failed.add(dir);
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
						throw err;
					}
				})
				.then(() => {
					if (config.show) showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte);
				});
		});
	}

	const shared = path.resolve("shared.js");
	fs.readdirSync("test/runtime/samples").forEach(dir => {
		runTest(dir, shared, false);
		runTest(dir, shared, true);
		runTest(dir, null, false);
	});

	it("fails if options.target is missing in dev mode", () => {
		const { code } = svelte.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent();
		}, /'target' is a required option/);
	});

	it("fails if options.hydrate is true but the component is non-hydratable", () => {
		const { code } = svelte.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent({
				target: {},
				hydrate: true
			});
		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);
	});
});
src/generators/dom/shared.ts
shared.js
compiler
# Svelte changelog

## 1.53.0

* Base scoping selectors on `<style>` contents alone ([#1091](https://github.com/sveltejs/svelte/issues/1091))

## 1.52.0

* Deconflict referenced globals ([#1079](https://github.com/sveltejs/svelte/issues/1079))
* Validate contents of `await` blocks ([#1061](https://github.com/sveltejs/svelte/issues/1061))
* Fire `oncreate` for components in `await` blocks ([#1061](https://github.com/sveltejs/svelte/issues/1061))
* Automatically fix attribute casing ([#1062](https://github.com/sveltejs/svelte/issues/1062))
* Fix escaping in `<script>` and `<style>` ([#1082](https://github.com/sveltejs/svelte/issues/1082))
* Error if invalid characters are used in computed properties, and allow any valid identifier in props ([#1083](https://github.com/sveltejs/svelte/issues/1083))
* Don't run a11y tests on components ([#1110](https://github.com/sveltejs/svelte/issues/1110))
* Respect `store` option in SSR mode ([#1107](https://github.com/sveltejs/svelte/issues/1107))

## 1.51.1

* Only escape <, > and & characters ([#1082](https://github.com/sveltejs/svelte/issues/1082))
ca7e9008 Fri Dec 15 19:55:48 2017 -0500 can just use options here
d398b34a Fri Dec 15 01:47:42 2017 +0100 Add state() method handling for components
394dec9f Wed Dec 13 21:20:03 2017 -0500 Merge pull request #1024 from sveltejs/gh-1013
8a3898c6 Wed Dec 13 21:05:59 2017 -0500 fix unrelated bug that was causing tests to fail
fadeeaf1 Wed Dec 13 10:50:19 2017 +0100 Expose root as a public property

~~~

#### 5. bash

~~~
sed -n 150,420p src/generators/nodes/Component.ts; grep -n "_beforecreate\|_aftercreate" -B12 -A12 src/generators/nodes/Element.ts; sed -n 80,150p src/generators/nodes/AwaitBlock.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
					const { name: key } = getObject(binding.value);

					if (block.contexts.has(key)) {
						const prop = binding.dependencies[0];
						const computed = isComputed(binding.value);
						const tail = binding.value.type === 'MemberExpression' ? getTailSnippet(binding.value) : '';

						setParentFromChild = deindent`
							var list = ${name_context}.${block.listNames.get(key)};
							var index = ${name_context}.${block.indexNames.get(key)};
							list[index]${tail} = childState.${binding.name};

							${binding.dependencies
								.map((prop: string) => `newState.${prop} = state.${prop};`)
								.join('\n')}
						`;
					}

					else if (binding.value.type === 'MemberExpression') {
						setParentFromChild = deindent`
							${binding.snippet} = childState.${binding.name};
							${binding.dependencies.map((prop: string) => `newState.${prop} = state.${prop};`).join('\n')}
						`;
					}

					else {
						setParentFromChild = `newState.${binding.value.name} = childState.${binding.name};`;
					}

					statements.push(deindent`
						if (${binding.prop} in ${binding.obj}) {
							${name_initial_data}.${binding.name} = ${binding.snippet};
							${name_updating}.${binding.name} = true;
						}`
					);

					setParentFromChildOnChange.addConditional(
						`!${name_updating}.${binding.name} && changed.${binding.name}`,
						setParentFromChild
					);

					setParentFromChildOnInit.addConditional(
						`!${name_updating}.${binding.name}`,
						setParentFromChild
					);

					// TODO could binding.dependencies.length ever be 0?
					if (binding.dependencies.length) {
						updates.push(deindent`
							if (!${name_updating}.${binding.name} && ${binding.dependencies.map((dependency: string) => `changed.${dependency}`).join(' || ')}) {
								${name}_changes.${binding.name} = ${binding.snippet};
								${name_updating}.${binding.name} = true;
							}
						`);
					}
				});

				componentInitProperties.push(`data: ${name_initial_data}`);

				componentInitProperties.push(deindent`
					_bind: function(changed, childState) {
						var state = #component.get(), newState = {};
						${setParentFromChildOnChange}
						${name_updating} = @assign({}, changed);
						#component._set(newState);
						${name_updating} = {};
					}
				`);

				beforecreate = deindent`
					#component.root._beforecreate.push(function() {
						var state = #component.get(), childState = ${name}.get(), newState = {};
						if (!childState) return;
						${setParentFromChildOnInit}
						${name_updating} = { ${bindings.map((binding: Binding) => `${binding.name}: true`).join(', ')} };
						#component._set(newState);
						${name_updating} = {};
					});
				`;
			} else if (initialProps.length) {
				componentInitProperties.push(`data: ${initialPropString}`);
			}
		}

		const isDynamicComponent = this.name === ':Component';

		const switch_vars = isDynamicComponent && {
			value: block.getUniqueName('switch_value'),
			props: block.getUniqueName('switch_props')
		};

		const expression = (
			this.name === ':Self' ? generator.name :
			isDynamicComponent ? switch_vars.value :
			`%components-${this.name}`
		);

		if (isDynamicComponent) {
			block.contextualise(this.expression);
			const { dependencies, snippet } = this.metadata;

			const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);

			const params = block.params.join(', ');

			block.builders.init.addBlock(deindent`
				var ${switch_vars.value} = ${snippet};

				function ${switch_vars.props}(${params}) {
					${statements.length > 0 && statements.join('\n')}
					return {
						${componentInitProperties.join(',\n')}
					};
				}

				if (${switch_vars.value}) {
					var ${name} = new ${expression}(${switch_vars.props}(${params}));

					${beforecreate}
				}

				${eventHandlers.map(handler => deindent`
					function ${handler.var}(event) {
						${handler.body}
					}

					if (${name}) ${name}.on("${handler.name}", ${handler.var});
				`)}
			`);

			block.builders.create.addLine(
				`if (${name}) ${name}._fragment.c();`
			);

			if (parentNodes) {
				block.builders.claim.addLine(
					`if (${name}) ${name}._fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addLine(
				`if (${name}) ${name}._mount(${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});`
			);

			const updateMountNode = this.getUpdateMountNode(anchor);

			block.builders.update.addBlock(deindent`
				if (${switch_vars.value} !== (${switch_vars.value} = ${snippet})) {
					if (${name}) ${name}.destroy();

					if (${switch_vars.value}) {
						${name} = new ${switch_vars.value}(${switch_vars.props}(${params}));
						${name}._fragment.c();

						${this.children.map(child => remount(generator, child, name))}
						${name}._mount(${updateMountNode}, ${anchor});

						${eventHandlers.map(handler => deindent`
							${name}.on("${handler.name}", ${handler.var});
						`)}

						${ref && `#component.refs.${ref.name} = ${name};`}
					}

					${ref && deindent`
						else if (#component.refs.${ref.name} === ${name}) {
							#component.refs.${ref.name} = null;
						}`}
				}
			`);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					else {
						var ${name}_changes = {};
						${updates.join('\n')}
						${name}._set(${name}_changes);
						${bindings.length && `${name_updating} = {};`}
					}
				`);
			}

			if (!parentNode) block.builders.unmount.addLine(`if (${name}) ${name}._unmount();`);

			block.builders.destroy.addLine(`if (${name}) ${name}.destroy(false);`);
		} else {
			block.builders.init.addBlock(deindent`
				${statements.join('\n')}
				var ${name} = new ${expression}({
					${componentInitProperties.join(',\n')}
				});

				${beforecreate}

				${eventHandlers.map(handler => deindent`
					${name}.on("${handler.name}", function(event) {
						${handler.body}
					});
				`)}

				${ref && `#component.refs.${ref.name} = ${name};`}
			`);

			block.builders.create.addLine(`${name}._fragment.c();`);

			if (parentNodes) {
				block.builders.claim.addLine(
					`${name}._fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addLine(
				`${name}._mount(${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});`
			);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					var ${name}_changes = {};
					${updates.join('\n')}
					${name}._set(${name}_changes);
					${bindings.length && `${name_updating} = {};`}
				`);
			}

			if (!parentNode) block.builders.unmount.addLine(`${name}._unmount();`);

			block.builders.destroy.addLine(deindent`
				${name}.destroy(false);
				${ref && `if (#component.refs.${ref.name} === ${name}) #component.refs.${ref.name} = null;`}
			`);
		}

		// maintain component context
		if (allContexts.size) {
			const contexts = Array.from(allContexts);

			const initialProps = contexts
				.map(contextName => {
					if (contextName === 'state') return `state: state`;

					const listName = block.listNames.get(contextName);
					const indexName = block.indexNames.get(contextName);

					return `${listName}: ${listName},\n${indexName}: ${indexName}`;
				})
				.join(',\n');

			const updates = contexts
				.map(contextName => {
					if (contextName === 'state') return `${name_context}.state = state;`;

					const listName = block.listNames.get(contextName);
					const indexName = block.indexNames.get(contextName);

					return `${name_context}.${listName} = ${listName};\n${name_context}.${indexName} = ${indexName};`;
				})
				.join('\n');

			block.builders.init.addBlock(deindent`
				var ${name_context} = {
					${initialProps}
				};
			`);

			block.builders.update.addBlock(updates);
		}
	}
}

function mungeAttribute(attribute: Node, block: Block): Attribute {
	if (attribute.value === true) {
537-					`@removeListener(${this.var}, "${name}", ${handler});`
538-				);
539-			});
540-
541-			const allInitialStateIsDefined = group.bindings
542-				.map(binding => `'${binding.object}' in state`)
543-				.join(' && ');
544-
545-			if (this.name === 'select' || group.bindings.find(binding => binding.name === 'indeterminate' || binding.isReadOnlyMediaAttribute)) {
546-				this.generator.hasComplexBindings = true;
547-
548-				block.builders.hydrate.addLine(
549:					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`
550-				);
551-			}
552-		});
553-
554-		this.initialUpdate = mungedBindings.map(binding => binding.initialUpdate).filter(Boolean).join('\n');
555-	}
556-
557-	addTransitions(
558-		block: Block
559-	) {
560-		const intro = this.attributes.find((a: Transition) => a.type === 'Transition' && a.intro);
561-		const outro = this.attributes.find((a: Transition) => a.type === 'Transition' && a.outro);
--
566-			block.contextualise(intro.expression); // TODO remove all these
567-
568-			const name = block.getUniqueName(`${this.var}_transition`);
569-			const snippet = intro.expression
570-				? intro.metadata.snippet
571-				: '{}';
572-
573-			block.addVariable(name);
574-
575-			const fn = `%transitions-${intro.name}`;
576-
577-			block.builders.intro.addBlock(deindent`
578:				#component.root._aftercreate.push(function() {
579-					if (!${name}) ${name} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
580-					${name}.run(true, function() {
581-						#component.fire("intro.end", { node: ${this.var} });
582-					});
583-				});
584-			`);
585-
586-			block.builders.outro.addBlock(deindent`
587-				${name}.run(false, function() {
588-					#component.fire("outro.end", { node: ${this.var} });
589-					if (--#outros === 0) #outrocallback();
590-					${name} = null;
--
603-					: '{}';
604-
605-				const fn = `%transitions-${intro.name}`; // TODO add built-in transitions?
606-
607-				if (outro) {
608-					block.builders.intro.addBlock(deindent`
609-						if (${introName}) ${introName}.abort();
610-						if (${outroName}) ${outroName}.abort();
611-					`);
612-				}
613-
614-				block.builders.intro.addBlock(deindent`
615:					#component.root._aftercreate.push(function() {
616-						${introName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
617-						${introName}.run(true, function() {
618-							#component.fire("intro.end", { node: ${this.var} });
619-						});
620-					});
621-				`);
622-			}
623-
624-			if (outro) {
625-				block.contextualise(outro.expression);
626-
627-				block.addVariable(outroName);
		block.contextualise(this.expression);
		const { snippet } = this.metadata;

		const promise = block.getUniqueName(`promise`);
		const resolved = block.getUniqueName(`resolved`);
		const await_block = block.getUniqueName(`await_block`);
		const await_block_type = block.getUniqueName(`await_block_type`);
		const token = block.getUniqueName(`token`);
		const await_token = block.getUniqueName(`await_token`);
		const handle_promise = block.getUniqueName(`handle_promise`);
		const replace_await_block = block.getUniqueName(`replace_await_block`);
		const old_block = block.getUniqueName(`old_block`);
		const value = block.getUniqueName(`value`);
		const error = block.getUniqueName(`error`);
		const create_pending_block = this.pending.block.name;
		const create_then_block = this.then.block.name;
		const create_catch_block = this.catch.block.name;

		block.addVariable(await_block);
		block.addVariable(await_block_type);
		block.addVariable(await_token);
		block.addVariable(promise);
		block.addVariable(resolved);

		// the `#component.root.set({})` below is just a cheap way to flush
		// any oncreate handlers. We could have a dedicated `flush()` method
		// but it's probably not worth it

		block.builders.init.addBlock(deindent`
			function ${replace_await_block}(${token}, type, ${value}, ${params}) {
				if (${token} !== ${await_token}) return;

				var ${old_block} = ${await_block};
				${await_block} = (${await_block_type} = type)(${params}, ${resolved} = ${value}, #component);

				if (${old_block}) {
					${old_block}.u();
					${old_block}.d();
					${await_block}.c();
					${await_block}.m(${updateMountNode}, ${anchor});

					#component.root.set({});
				}
			}

			function ${handle_promise}(${promise}, ${params}) {
				var ${token} = ${await_token} = {};

				if (@isPromise(${promise})) {
					${promise}.then(function(${value}) {
						${replace_await_block}(${token}, ${create_then_block}, ${value}, ${params});
					}, function (${error}) {
						${replace_await_block}(${token}, ${create_catch_block}, ${error}, ${params});
					});

					// if we previously had a then/catch block, destroy it
					if (${await_block_type} !== ${create_pending_block}) {
						${replace_await_block}(${token}, ${create_pending_block}, null, ${params});
						return true;
					}
				} else {
					${resolved} = ${promise};
					if (${await_block_type} !== ${create_then_block}) {
						${replace_await_block}(${token}, ${create_then_block}, ${resolved}, ${params});
						return true;
					}
				}
			}

			${handle_promise}(${promise} = ${snippet}, ${params});
		`);

~~~

#### 6. bash

~~~
{
 "command": "(npm run build && npx mocha --opts mocha.opts) 2>&1 | tail -60; git status --short",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 96.9s
      at processTimers (node:internal/timers:502:7)

  2) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) custom-elements html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) custom-elements nested:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    __value: 'two'
  },
  HTMLOptionElement {
    __value: 'three'
  }
]

should loosely deep-equal

HTMLOptionsCollection {}
      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
      at test/runtime/index.js:187:37

  8) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  9) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)



 M package.json
 M yarn.lock

~~~

#### 7. bash

~~~
sed -n 1,150p src/generators/nodes/Component.ts; sed -n 200,290p src/generators/dom/index.ts; cat test/js/update.js test/runtime/samples/oncreate-async/_config.js; cat test/runtime/samples/lifecycle-events/_config.js; grep -rn "skip-ssr" test/server-side-rendering/index.js; for k in key; do grep -n "for (\|while" src/generators/nodes/EachBlock.ts; done
~~~

**Result 7**

~~~
exit code 0, 0.3s
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import stringifyProps from '../../utils/stringifyProps';
import CodeBuilder from '../../utils/CodeBuilder';
import getTailSnippet from '../../utils/getTailSnippet';
import getObject from '../../utils/getObject';
import getExpressionPrecedence from '../../utils/getExpressionPrecedence';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';

export default class Component extends Node {
	type: 'Component';
	name: string;
	attributes: Attribute[];
	children: Node[];

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.attributes.forEach((attribute: Node) => {
			if (attribute.type === 'Attribute' && attribute.value !== true) {
				attribute.value.forEach((chunk: Node) => {
					if (chunk.type !== 'Text') {
						const dependencies = chunk.metadata.dependencies;
						block.addDependencies(dependencies);
					}
				});
			} else {
				if (attribute.type === 'EventHandler' && attribute.expression) {
					attribute.expression.arguments.forEach((arg: Node) => {
						block.addDependencies(arg.metadata.dependencies);
					});
				} else if (attribute.type === 'Binding') {
					block.addDependencies(attribute.metadata.dependencies);
				}
			}
		});

		this.var = block.getUniqueName(
			(
				this.name === ':Self' ? this.generator.name :
				this.name === ':Component' ? 'switch_instance' :
				this.name
			).toLowerCase()
		);

		if (this.children.length) {
			this._slots = new Set(['default']);

			this.children.forEach(child => {
				child.init(block, stripWhitespace, nextSibling);
			});
		}
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;
		generator.hasComponents = true;

		const name = this.var;

		const componentInitProperties = [`root: #component.root`];

		if (this.children.length > 0) {
			const slots = Array.from(this._slots).map(name => `${name}: @createFragment()`);
			componentInitProperties.push(`slots: { ${slots.join(', ')} }`);

			this.children.forEach((child: Node) => {
				child.build(block, `${this.var}._slotted.default`, 'nodes');
			});
		}

		const allContexts = new Set();
		const statements: string[] = [];
		const name_context = block.getUniqueName(`${name}_context`);

		let name_updating: string;
		let name_initial_data: string;
		let beforecreate: string = null;

		const attributes = this.attributes
			.filter(a => a.type === 'Attribute')
			.map(a => mungeAttribute(a, block));

		const bindings = this.attributes
			.filter(a => a.type === 'Binding')
			.map(a => mungeBinding(a, block));

		const eventHandlers = this.attributes
			.filter((a: Node) => a.type === 'EventHandler')
			.map(a => mungeEventHandler(generator, this, a, block, name_context, allContexts));

		const ref = this.attributes.find((a: Node) => a.type === 'Ref');
		if (ref) generator.usesRefs = true;

		const updates: string[] = [];

		if (attributes.length || bindings.length) {
			const initialProps = attributes
				.map((attribute: Attribute) => `${attribute.name}: ${attribute.value}`);

			const initialPropString = stringifyProps(initialProps);

			attributes
				.filter((attribute: Attribute) => attribute.dynamic)
				.forEach((attribute: Attribute) => {
					if (attribute.dependencies.length) {
						updates.push(deindent`
							if (${attribute.dependencies
								.map(dependency => `changed.${dependency}`)
								.join(' || ')}) ${name}_changes.${attribute.name} = ${attribute.value};
						`);
					}

					else {
						// TODO this is an odd situation to encounter – I *think* it should only happen with
						// each block indices, in which case it may be possible to optimise this
						updates.push(`${name}_changes.${attribute.name} = ${attribute.value};`);
					}
				});

			if (bindings.length) {
				generator.hasComplexBindings = true;

				name_updating = block.alias(`${name}_updating`);
				name_initial_data = block.getUniqueName(`${name}_initial_data`);

				block.addVariable(name_updating, '{}');
				statements.push(`var ${name_initial_data} = ${initialPropString};`);

				const setParentFromChildOnChange = new CodeBuilder();
				const setParentFromChildOnInit = new CodeBuilder();

				bindings.forEach((binding: Binding) => {
					let setParentFromChild;

					binding.contexts.forEach(context => {
						allContexts.add(context);
					});

					const { name: key } = getObject(binding.value);
	} else if (globals.length === 0 && storeProps.length === 0) {
		initialState.push('{}');
	}

	initialState.push(`options.data`);

	const constructorBody = deindent`
		${options.dev && `this._debugName = '${debugName}';`}
		${options.dev && !generator.customElement &&
			`if (!options || (!options.target && !options.root)) throw new Error("'target' is a required option");`}
		@init(this, options);
		${templateProperties.store && `this.store = %store();`}
		${generator.usesRefs && `this.refs = {};`}
		this._state = @assign(${initialState.join(', ')});
		${storeProps.length > 0 && `this.store._add(this, [${storeProps.map(prop => `"${prop.slice(1)}"`)}]);`}
		${generator.metaBindings}
		${computations.length && `this._recompute({ ${Array.from(computationDeps).map(dep => `${dep}: 1`).join(', ')} }, this._state);`}
		${options.dev &&
			Array.from(generator.expectedProperties).map(prop => {
				const message = generator.components.has(prop) ?
					`${debugName} expected to find '${prop}' in \`data\`, but found it in \`components\` instead` :
					`${debugName} was created without expected data property '${prop}'`;
				return `if (!('${prop}' in this._state)) console.warn("${message}");`
			})}
		${generator.bindingGroups.length &&
			`this._bindingGroups = [${Array(generator.bindingGroups.length).fill('[]').join(', ')}];`}

		${(templateProperties.ondestroy || storeProps.length) && (
			`this._handlers.destroy = [${
				[templateProperties.ondestroy && `%ondestroy`, storeProps.length && `@removeFromStore`].filter(Boolean).join(', ')
			}];`
		)}

		${generator.slots.size && `this._slotted = options.slots || {};`}

		${generator.customElement ?
			deindent`
				this.attachShadow({ mode: 'open' });
				${css && `this.shadowRoot.innerHTML = \`<style>${escape(css, { onlyEscapeAtSymbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${cssMap.toUrl()} */` : ''}</style>\`;`}
			` :
			(generator.stylesheet.hasStyles && options.css !== false &&
			`if (!document.getElementById("${generator.stylesheet.id}-style")) @add_css();`)
		}

		${templateProperties.oncreate && `var _oncreate = %oncreate.bind(this);`}

		${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
			if (!options.root) {
				this._oncreate = [${templateProperties.oncreate && `_oncreate`}];
				${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
				${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
			} ${templateProperties.oncreate && deindent`
				else {
					this.root._oncreate.push(_oncreate);
				}
			`}
		`}

		${generator.slots.size && `this.slots = {};`}

		this._fragment = @create_main_fragment(this._state, this);

		${generator.customElement ? deindent`
			this._fragment.c();
			this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(this.shadowRoot, null);

			if (options.target) this._mount(options.target, options.anchor || null);
		` : deindent`
			if (options.target) {
				${generator.hydratable
					? deindent`
						var nodes = @children(options.target);
						options.hydrate ? this._fragment.l(nodes) : this._fragment.c();
						nodes.forEach(@detachNode);
					` :
					deindent`
						${options.dev && `if (options.hydrate) throw new Error("options.hydrate only works if the component was compiled with the \`hydratable: true\` option");`}
						this._fragment.c();
					`}
				this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(options.target, options.anchor || null);

				${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
					${generator.hasComponents && `this._lock = true;`}
					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
					${generator.hasComponents && `this._lock = false;`}
				`}
			}
		`}
	`;
// this file will replace all the expected.js and expected-bundle.js files with
// their _actual equivalents. Only use it when you're sure that you haven't
// broken anything!
const fs = require("fs");
const glob = require("glob");

glob.sync("samples/*/_actual*", { cwd: __dirname }).forEach(file => {
	const actual = fs.readFileSync(`${__dirname}/${file}`, "utf-8");
	fs.writeFileSync(
		`${__dirname}/${file.replace("_actual", "expected")}`,
		actual
	);
});
export default {
	skip: +(/^v(\d)/.exec(process.version)[1]) < 8
};
export default {
	test(assert, component) {
		assert.deepEqual(component.events, ['create']);
		component.destroy();
		assert.deepEqual(component.events, ['create', 'destroy']);
	}
};
103:		if (config["skip-ssr"]) return;
63:			for (let i = 0; i < this.destructuredContexts.length; i += 1) {
130:		while (generator.source[c] !== 'e') c += 1;
276:			for (var #i = 0; #i < ${each_block_value}.${length}; #i += 1) {
294:			while (${iteration}) {
303:				while (${iteration}) {
312:			while (${iteration}) {
334:				while (${expected}) {
339:				for (#i = 0; #i < discard_pile.length; #i += 1) {
356:				while (${expected}) {
361:				for (#i = 0; #i < discard_pile.length; #i += 1) {
378:			for (#i = 0; #i < ${each_block_value}.${length}; #i += 1) {
391:							while (${expected} && ${expected}.key !== ${key}) {
441:				while (${iteration}) {
450:			while (${iteration}) {
475:			for (var #i = 0; #i < ${each_block_value}.${length}; #i += 1) {
485:			for (var #i = 0; #i < ${iterations}.length; #i += 1) {
492:				for (var #i = 0; #i < ${iterations}.length; #i += 1) {
499:			for (var #i = 0; #i < ${iterations}.length; #i += 1) {
557:					for (; #i < ${iterations}.length; #i += 1) ${outro}(#i);
560:					for (; #i < ${iterations}.length; #i += 1) {
571:					for (var #i = ${start}; #i < ${each_block_value}.${length}; #i += 1) {
581:			for (var #i = 0; #i < ${iterations}.length; #i += 1) {

~~~

#### 8. bash

~~~
grep -rln "fns.pop()()" test/js/samples --include=expected-bundle.js; grep -rn "_oncreate = \[_\|_oncreate.push" test/js/samples --include=expected*.js; ls test/runtime/samples/component-slot* -d; sed -n 1,60p test/helpers.js; grep -rn "import .*\.js'" test/runtime/samples --include=*.html --include=*.js | head -5
~~~

**Result 8**

~~~
exit code 0, 0.4s
test/js/samples/non-imported-component/expected-bundle.js
test/js/samples/each-block-changed-check/expected-bundle.js
test/js/samples/inline-style-optimized-multiple/expected-bundle.js
test/js/samples/window-binding-scroll/expected-bundle.js
test/js/samples/if-block-simple/expected-bundle.js
test/js/samples/media-bindings/expected-bundle.js
test/js/samples/svg-title/expected-bundle.js
test/js/samples/css-media-query/expected-bundle.js
test/js/samples/use-elements-as-anchors/expected-bundle.js
test/js/samples/event-handlers-custom/expected-bundle.js
test/js/samples/legacy-quote-class/expected-bundle.js
test/js/samples/onrender-onteardown-rewritten/expected-bundle.js
test/js/samples/do-use-dataset/expected-bundle.js
test/js/samples/inline-style-optimized-url/expected-bundle.js
test/js/samples/input-without-blowback-guard/expected-bundle.js
test/js/samples/computed-collapsed-if/expected-bundle.js
test/js/samples/setup-method/expected-bundle.js
test/js/samples/head-no-whitespace/expected-bundle.js
test/js/samples/inline-style-optimized/expected-bundle.js
test/js/samples/collapses-text-around-comments/expected-bundle.js
test/js/samples/title/expected-bundle.js
test/js/samples/inline-style-unoptimized/expected-bundle.js
test/js/samples/deconflict-globals/expected-bundle.js
test/js/samples/if-block-no-update/expected-bundle.js
test/js/samples/component-static/expected-bundle.js
test/js/samples/legacy-input-type/expected-bundle.js
test/js/samples/dont-use-dataset-in-legacy/expected-bundle.js
test/js/samples/css-shadow-dom-keyframes/expected-bundle.js
test/js/samples/dont-use-dataset-in-svg/expected-bundle.js
test/js/samples/onrender-onteardown-rewritten/expected-bundle.js:200:		this._oncreate = [_oncreate];
test/js/samples/onrender-onteardown-rewritten/expected-bundle.js:202:	 	this.root._oncreate.push(_oncreate);
test/js/samples/onrender-onteardown-rewritten/expected.js:32:		this._oncreate = [_oncreate];
test/js/samples/onrender-onteardown-rewritten/expected.js:34:	 	this.root._oncreate.push(_oncreate);
test/js/samples/deconflict-globals/expected-bundle.js:204:		this._oncreate = [_oncreate];
test/js/samples/deconflict-globals/expected-bundle.js:206:	 	this.root._oncreate.push(_oncreate);
test/js/samples/deconflict-globals/expected.js:36:		this._oncreate = [_oncreate];
test/js/samples/deconflict-globals/expected.js:38:	 	this.root._oncreate.push(_oncreate);
test/runtime/samples/component-slot-default
test/runtime/samples/component-slot-each-block
test/runtime/samples/component-slot-empty
test/runtime/samples/component-slot-fallback
test/runtime/samples/component-slot-if-block
test/runtime/samples/component-slot-if-block-before-node
test/runtime/samples/component-slot-if-else-block-before-node
test/runtime/samples/component-slot-named
test/runtime/samples/component-slot-nested
test/runtime/samples/component-slot-nested-component
import { JSDOM } from 'jsdom';
import assert from 'assert';
import glob from 'glob';
import fs from 'fs';
import path from 'path';
import chalk from 'chalk';

// for coverage purposes, we need to test source files,
// but for sanity purposes, we need to test dist files
export function loadSvelte(test) {
	process.env.TEST = test ? 'true' : '';

	const resolved = require.resolve('../compiler/svelte.js');

	delete require.cache[resolved];
	return require(resolved);
}

export const svelte = loadSvelte();

export function exists(path) {
	try {
		fs.statSync(path);
		return true;
	} catch (err) {
		return false;
	}
}

export function tryToLoadJson(file) {
	try {
		return JSON.parse(fs.readFileSync(file));
	} catch (err) {
		if (err.code !== 'ENOENT') throw err;
		return null;
	}
}

export function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, 'utf-8');
	} catch (err) {
		if (err.code !== 'ENOENT') throw err;
		return null;
	}
}

const { window } = new JSDOM('<main></main>');
global.document = window.document;

export function env() {
	window._svelteTransitionManager = null;
	window.document.body.innerHTML = '<main></main>';

	return window;
}

function cleanChildren(node) {
	let previous = null;

test/runtime/samples/store-event/_config.js:1:import { Store } from '../../../../store.js';
test/runtime/samples/store-computed/_config.js:1:import { Store } from '../../../../store.js';
test/runtime/samples/ignore-unchanged-attribute/_config.js:1:import counter from './counter.js';
test/runtime/samples/ignore-unchanged-attribute/main.html:5:	import counter from './counter.js';
test/runtime/samples/store-root/main.html:5:	import { Store } from '../../../../store.js';

~~~

**Assistant**

~~~
Baseline: 9 failures that predate my work (custom-elements timeouts and `binding-select`). I'm writing the tests first: the issue's example, then the other ways of creating components.
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/oncreate-sibling-order/order.js",
 "content": "export default [];\n"
}
~~~

**Result 9**

~~~
Created test/runtime/samples/oncreate-sibling-order/order.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/oncreate-sibling-order/Nested.html",
 "content": "<p>{{name}}</p>\n\n<script>\n\timport order from './order.js';\n\n\texport default {\n\t\toncreate() {\n\t\t\torder.push(`oncreate ${this.get('name')}`);\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/oncreate-sibling-order/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/oncreate-sibling-order/main.html",
 "content": "<Nested name='foo'/>\n<Nested name='bar'/>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tcomponents: {\n\t\t\tNested\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/oncreate-sibling-order/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/oncreate-sibling-order/_config.js",
 "content": "import order from './order.js';\n\nexport default {\n\t'skip-ssr': true, // uses oncreate\n\n\thtml: `\n\t\t<p>foo</p>\n\t\t<p>bar</p>\n\t`,\n\n\ttest(assert) {\n\t\tassert.deepEqual(order.splice(0), ['oncreate foo', 'oncreate bar']);\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/oncreate-sibling-order/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/oncreate-nested-order/order.js",
 "content": "export default [];\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/oncreate-nested-order/order.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/oncreate-nested-order/Leaf.html",
 "content": "<i>{{name}}</i>\n\n<script>\n\timport order from './order.js';\n\n\texport default {\n\t\toncreate() {\n\t\t\torder.push(this.get('name'));\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/oncreate-nested-order/Leaf.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/oncreate-nested-order/Parent.html",
 "content": "<Leaf name='{{name}}.1'/>\n<Leaf name='{{name}}.2'/>\n<slot></slot>\n\n<script>\n\timport order from './order.js';\n\timport Leaf from './Leaf.html';\n\n\texport default {\n\t\tcomponents: {\n\t\t\tLeaf\n\t\t},\n\n\t\toncreate() {\n\t\t\torder.push(this.get('name'));\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/oncreate-nested-order/Parent.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/oncreate-nested-order/main.html",
 "content": "<Parent name='a'/>\n<Parent name='b'><Leaf name='b.slotted'/></Parent>\n\n{{#each items as item}}\n\t<Leaf name='{{item}}'/>\n{{/each}}\n\n{{#each keyed as item @id}}\n\t<Leaf name='{{item.id}}'/>\n{{/each}}\n\n{{#if visible}}\n\t<Leaf name='if.1'/>\n\t<Leaf name='if.2'/>\n{{/if}}\n\n<:Component {dynamic} name='dynamic'/>\n<Leaf name='last'/>\n\n<script>\n\timport order from './order.js';\n\timport Leaf from './Leaf.html';\n\timport Parent from './Parent.html';\n\n\texport default {\n\t\tdata() {\n\t\t\treturn {\n\t\t\t\titems: ['each.1', 'each.2'],\n\t\t\t\tkeyed: [{ id: 'keyed.1' }, { id: 'keyed.2' }],\n\t\t\t\tvisible: false,\n\t\t\t\tdynamic: Leaf\n\t\t\t};\n\t\t},\n\n\t\tcomponents: {\n\t\t\tLeaf,\n\t\t\tParent\n\t\t},\n\n\t\tmethods: {\n\t\t\tuseParent() {\n\t\t\t\tthis.set({ dynamic: Parent });\n\t\t\t}\n\t\t},\n\n\t\toncreate() {\n\t\t\torder.push('main');\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/oncreate-nested-order/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/oncreate-nested-order/_config.js",
 "content": "import order from './order.js';\n\nexport default {\n\t'skip-ssr': true, // uses oncreate\n\n\ttest(assert, component) {\n\t\t// siblings in document order, children before their parents\n\t\tassert.deepEqual(order.splice(0), [\n\t\t\t'a.1', 'a.2', 'a',\n\t\t\t'b.slotted', 'b.1', 'b.2', 'b',\n\t\t\t'each.1', 'each.2',\n\t\t\t'keyed.1', 'keyed.2',\n\t\t\t'dynamic',\n\t\t\t'last',\n\t\t\t'main'\n\t\t]);\n\n\t\t// the same goes for components that are created by an update\n\t\tcomponent.set({ visible: true });\n\t\tassert.deepEqual(order.splice(0), ['if.1', 'if.2']);\n\n\t\tcomponent.set({ items: ['each.1', 'each.2', 'each.3', 'each.4'] });\n\t\tassert.deepEqual(order.splice(0), ['each.3', 'each.4']);\n\n\t\tcomponent.set({\n\t\t\tkeyed: ['keyed.1', 'keyed.2', 'keyed.3', 'keyed.4'].map(id => ({ id }))\n\t\t});\n\t\tassert.deepEqual(order.splice(0), ['keyed.3', 'keyed.4']);\n\n\t\tcomponent.useParent();\n\t\tassert.deepEqual(order.splice(0), ['dynamic.1', 'dynamic.2', 'dynamic']);\n\t}\n};\n"
}
~~~

**Result 17**

~~~
Created test/runtime/samples/oncreate-nested-order/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. bash

~~~
{
 "command": "npx mocha --opts mocha.opts -g \"oncreate-(sibling|nested)-order\" 2>&1 | grep -A40 \"passing\"; sed -n 25,45p test/js/samples/deconflict-globals/expected.js",
 "timeout_s": 200
}
~~~

**Result 18**

~~~
exit code 0, 2.9s
  0 passing (327ms)
  6 failing

  1) runtime oncreate-nested-order (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'last',
  'dynamic',
  'keyed.2',
  'keyed.1',
  'each.2',
  'each.1',
  'b.2',
  'b.1',
  'b',
  'b.slotted',
  'a.2',
  'a.1',
  'a',
  'main'
]

should loosely deep-equal

[
  'a.1',
  'a.2',
  'a',
  'b.slotted',
  'b.1',
  'b.2',
  'b',
  'each.1',
  'each.2',
  'keyed.1',
  'keyed.2',
  'dynamic',
  'last',
  'main'
		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign(data_1(), options.data);

	var _oncreate = oncreate.bind(this);

	if (!options.root) {
		this._oncreate = [_oncreate];
	} else {
        this.root._oncreate.push(_oncreate);
	 }

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

~~~

**Solver note**

~~~
The failing tests come from siblings running in reverse, while parents must still run after their children. I'll make the queue first-in, first-out and have each component queue its hook after its fragment is created.


~~~

#### 19. edit

~~~
{
 "path": "src/shared/index.js",
 "old": "fns.pop()();",
 "new": "fns.shift()();"
}
~~~

**Result 19**

~~~
Edited src/shared/index.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "\t\t\t\tthis._oncreate = [${templateProperties.oncreate && `_oncreate`}];\n\t\t\t\t${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}\n\t\t\t\t${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}\n\t\t\t} ${templateProperties.oncreate && deindent`\n\t\t\t\telse {\n\t\t\t\t\tthis.root._oncreate.push(_oncreate);\n\t\t\t\t}\n\t\t\t`}\n\t\t`}\n\n\t\t${generator.slots.size && `this.slots = {};`}\n\n\t\tthis._fragment = @create_main_fragment(this._state, this);\n",
 "new": "\t\t\t\tthis._oncreate = [];\n\t\t\t\t${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}\n\t\t\t\t${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}\n\t\t\t}\n\t\t`}\n\n\t\t${generator.slots.size && `this.slots = {};`}\n\n\t\tthis._fragment = @create_main_fragment(this._state, this);\n\n\t\t${templateProperties.oncreate && `this.root._oncreate.push(_oncreate);`}\n"
}
~~~

**Result 20**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 21. bash

~~~
{
 "command": "(npm run build && npx mocha --opts mocha.opts) > /tmp/o.txt 2>&1; grep -nE \"passing|failing|^  +[0-9]+\\) \" /tmp/o.txt | tail -60\nfor d in test/js/samples/*/; do for k in \"\" -bundle; do diff -bB $d/expected$k.js $d/_actual$k.js; done; done | sort | uniq -c; git status --short\ncat test/js/samples/onrender-onteardown-rewritten/_actual.js | sed -n 22,55p",
 "timeout_s": 600
}
~~~

**Result 21**

~~~
exit code 0, 91.9s
140:    25) input-without-blowback-guard
141:    26) legacy-input-type
142:    27) legacy-quote-class
143:    28) media-bindings
145:    29) non-imported-component
148:    30) onrender-onteardown-rewritten
149:    31) setup-method
152:    32) svg-title
153:    33) title
154:    34) use-elements-as-anchors
155:    35) window-binding-scroll
544:    36) binding-select (shared helpers)
545:    37) binding-select (shared helpers , hydration)
546:    38) binding-select (inline helpers)
1081:    39) component-binding-conditional (shared helpers)
1082:    40) component-binding-conditional (shared helpers , hydration)
1083:    41) component-binding-conditional (inline helpers)
2405:  1548 passing (1m)
2407:  41 failing
2409:  1) custom-elements escaped-css:
2414:  2) custom-elements html:
2419:  3) custom-elements html-slots:
2424:  4) custom-elements nested:
2429:  5) custom-elements new:
2434:  6) custom-elements new-styled:
2439:  7) js collapses-text-around-comments:
2497:  8) js component-static:
2557:  9) js computed-collapsed-if:
2617:  10) js css-media-query:
2675:  11) js css-shadow-dom-keyframes:
2733:  12) js deconflict-globals:
2804:  13) js do-use-dataset:
2862:  14) js dont-use-dataset-in-legacy:
2920:  15) js dont-use-dataset-in-svg:
2978:  16) js each-block-changed-check:
3036:  17) js event-handlers-custom:
3094:  18) js head-no-whitespace:
3152:  19) js if-block-no-update:
3210:  20) js if-block-simple:
3268:  21) js inline-style-optimized:
3326:  22) js inline-style-optimized-multiple:
3384:  23) js inline-style-optimized-url:
3442:  24) js inline-style-unoptimized:
3500:  25) js input-without-blowback-guard:
3558:  26) js legacy-input-type:
3616:  27) js legacy-quote-class:
3674:  28) js media-bindings:
3732:  29) js non-imported-component:
3790:  30) js onrender-onteardown-rewritten:
3862:  31) js setup-method:
3922:  32) js svg-title:
3980:  33) js title:
4040:  34) js use-elements-as-anchors:
4098:  35) js window-binding-scroll:
4156:  36) runtime binding-select (shared helpers):
4177:  37) runtime binding-select (shared helpers , hydration):
4182:  38) runtime binding-select (inline helpers):
4187:  39) runtime component-binding-conditional (shared helpers):
4204:  40) runtime component-binding-conditional (shared helpers , hydration):
4209:  41) runtime component-binding-conditional (inline helpers):
     33 ---
      6 146c146
      3 158c158
      1 160c160
      7 162c162
      1 164c164
      6 166c166
      2 170c170
      1 174c174
      1 178c178
      1 181c181
      1 200,202c200
      1 204,206c204
      1 205a204,205
      1 209a208,209
      1 32,34c32
      1 36,38c36
      1 37a36,37
      1 41a40,41
      4 < 		this._oncreate = [_oncreate];
      4 < 	 	this.root._oncreate.push(_oncreate);
     29 < 	while (fns && fns.length) fns.pop()();
      4 < 	} else {
      4 >
      4 > 		this._oncreate = [];
      4 > 	this.root._oncreate.push(_oncreate);
     29 > 	while (fns && fns.length) fns.shift()();
 M package.json
 M src/generators/dom/index.ts
 M src/shared/index.js
 M yarn.lock
?? test/runtime/samples/oncreate-nested-order/
?? test/runtime/samples/oncreate-sibling-order/

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._handlers.destroy = [ondestroy];

	var _oncreate = oncreate.bind(this);

	if (!options.root) {
		this._oncreate = [];
	}

	this._fragment = create_main_fragment(this._state, this);

	this.root._oncreate.push(_oncreate);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

		callAll(this._oncreate);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;
~~~

**Solver note**

~~~
The ordering tests pass, but switching the shared `callAll` to first-in, first-out breaks `component-binding-conditional`, because its `_beforecreate` queue needs last-in, first-out order. I'm checking that before changing anything else.


~~~

#### 22. bash

~~~
for f in test/runtime/samples/component-binding-conditional/*; do echo "== $f"; cat $f; done; git log --format='%h %ad %s' -- test/runtime/samples/component-binding-conditional; sed -n 4187,4210p /tmp/o.txt; git log --oneline -S'fns.pop()()' -- src/shared | cat; git log --oneline -S'_beforecreate' -- src | cat
~~~

**Result 22**

~~~
exit code 0, 0.6s
== test/runtime/samples/component-binding-conditional/Bar.html
<p>y: {{y}}</p>

<script>
	export default {
		data: () => ({
			y: 'bar'
		})
	};
</script>
== test/runtime/samples/component-binding-conditional/Baz.html
<script>
	export default {
		data: () => ({
			x: true
		})
	};
</script>
== test/runtime/samples/component-binding-conditional/Foo.html
<p>y: {{y}}</p>

<script>
	export default {
		data: () => ({
			y: 'foo'
		})
	};
</script>
== test/runtime/samples/component-binding-conditional/_config.js
export default {
	'skip-ssr': true, // TODO delete this line, once binding works

	html: `
		<p>y: foo</p>
		<p>y: foo</p>
	`,

	test ( assert, component, target ) {
		component.set({ x: false });

		assert.htmlEqual( target.innerHTML, `
			<p>y: foo</p>
			<p>y: foo</p>
		` );
	}
};
== test/runtime/samples/component-binding-conditional/main.html
<p>y: {{y}}</p>

{{#if x}}
	<Foo bind:y/>
{{else}}
	<Bar bind:y/>
{{/if}}

<Baz bind:x/>

<script>
	import Foo from './Foo.html';
	import Bar from './Bar.html';
	import Baz from './Baz.html';

	export default {
		components: {
			Foo,
			Bar,
			Baz
		}
	};
</script>
803d1d27 Tue Apr 4 12:05:54 2017 -0400 move test/generator to test/runtime, and have separate input -> output tests for codegen. add test for #433
  39) runtime component-binding-conditional (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<p>y: bar</p><p>y: bar</p>'

should loosely deep-equal

'<p>y: foo</p><p>y: foo</p>'
      + expected - actual

      -<p>y: bar</p><p>y: bar</p>
      +<p>y: foo</p><p>y: foo</p>

      at Function.assert.htmlEqual (test/helpers.js:132:10)
      at test/runtime/index.js:183:14

  40) runtime component-binding-conditional (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  41) runtime component-binding-conditional (inline helpers):
     Error: skipping test, already failed
e9f17f34 fire intro.start and outro.start events (#702)
a8eaa7e9 refactor
77586678 combine multiple bindings in single handler, implement bind:indeterminate — fixes #910
507d6a40 move event handlers and refs inside Component.ts
ee5a4b3d tidy up a bit
8818357f tidy up
6366a4f5 update component bindings together. WIP
2d2c68c2 NAILED IT

~~~

**Solver note**

~~~
Bindings flush last-first and `callAll` serves all three queues, so I'm leaving `callAll` alone and changing only `_oncreate` to push each hook to the front so `pop()` runs them in component order.


~~~

#### 23. edit

~~~
{
 "path": "src/shared/index.js",
 "old": "fns.shift()();",
 "new": "fns.pop()();"
}
~~~

**Result 23**

~~~
Edited src/shared/index.js (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "this.root._oncreate.push(_oncreate);",
 "new": "this.root._oncreate.unshift(_oncreate);"
}
~~~

**Result 24**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/generators/dom/index.ts",
 "old": "\tconst constructorBody = deindent`",
 "new": "\t// `callAll` runs hooks from the end of the queue, so each `oncreate` hook is\n\t// added to the front, once the fragment (and therefore any child component)\n\t// has been created. That way siblings run in order, and children run before\n\t// their parents\n\tconst constructorBody = deindent`"
}
~~~

**Result 25**

~~~
Edited src/generators/dom/index.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "test/js/samples/onrender-onteardown-rewritten/expected.js",
 "old": "\t\tthis._oncreate = [_oncreate];\n\t} else {\n\t \tthis.root._oncreate.push(_oncreate);\n\t }\n\n\tthis._fragment = create_main_fragment(this._state, this);\n",
 "new": "\t\tthis._oncreate = [];\n\t}\n\n\tthis._fragment = create_main_fragment(this._state, this);\n\n\tthis.root._oncreate.unshift(_oncreate);\n"
}
~~~

**Result 26**

~~~
Edited test/js/samples/onrender-onteardown-rewritten/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "test/js/samples/onrender-onteardown-rewritten/expected-bundle.js",
 "old": "\t\tthis._oncreate = [_oncreate];\n\t} else {\n\t \tthis.root._oncreate.push(_oncreate);\n\t }\n\n\tthis._fragment = create_main_fragment(this._state, this);\n",
 "new": "\t\tthis._oncreate = [];\n\t}\n\n\tthis._fragment = create_main_fragment(this._state, this);\n\n\tthis.root._oncreate.unshift(_oncreate);\n"
}
~~~

**Result 27**

~~~
Edited test/js/samples/onrender-onteardown-rewritten/expected-bundle.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "test/js/samples/deconflict-globals/expected.js",
 "old": "\t\tthis._oncreate = [_oncreate];\n\t} else {\n\t \tthis.root._oncreate.push(_oncreate);\n\t }\n\n\tthis._fragment = create_main_fragment(this._state, this);\n",
 "new": "\t\tthis._oncreate = [];\n\t}\n\n\tthis._fragment = create_main_fragment(this._state, this);\n\n\tthis.root._oncreate.unshift(_oncreate);\n"
}
~~~

**Result 28**

~~~
Edited test/js/samples/deconflict-globals/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "test/js/samples/deconflict-globals/expected-bundle.js",
 "old": "\t\tthis._oncreate = [_oncreate];\n\t} else {\n\t \tthis.root._oncreate.push(_oncreate);\n\t }\n\n\tthis._fragment = create_main_fragment(this._state, this);\n",
 "new": "\t\tthis._oncreate = [];\n\t}\n\n\tthis._fragment = create_main_fragment(this._state, this);\n\n\tthis.root._oncreate.unshift(_oncreate);\n"
}
~~~

**Result 29**

~~~
Edited test/js/samples/deconflict-globals/expected-bundle.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "(npm run build && npx mocha --opts mocha.opts) > /tmp/o.txt 2>&1; grep -nE \"passing|failing|^  +[0-9]+\\) |create-(sib|nest)\" /tmp/o.txt; git status --short; git diff src",
 "timeout_s": 600
}
~~~

**Result 30**

~~~
exit code 0, 84.2s
73:    1) escaped-css
74:    2) html
75:    3) html-slots
76:    4) nested
77:    5) new
78:    6) new-styled
544:    7) binding-select (shared helpers)
545:    8) binding-select (shared helpers , hydration)
546:    9) binding-select (inline helpers)
1165:    ✓ oncreate-nested-order (shared helpers)
1166:    ✓ oncreate-nested-order (shared helpers , hydration)
1167:    ✓ oncreate-nested-order (inline helpers)
1168:    ✓ oncreate-sibling-order (shared helpers)
1169:    ✓ oncreate-sibling-order (shared helpers , hydration)
1170:    ✓ oncreate-sibling-order (inline helpers)
1922:  1580 passing (1m)
1924:  9 failing
1926:  1) custom-elements escaped-css:
1931:  2) custom-elements html:
1936:  3) custom-elements html-slots:
1941:  4) custom-elements nested:
1946:  5) custom-elements new:
1951:  6) custom-elements new-styled:
1956:  7) runtime binding-select (shared helpers):
1977:  8) runtime binding-select (shared helpers , hydration):
1982:  9) runtime binding-select (inline helpers):
 M package.json
 M src/generators/dom/index.ts
 M test/js/samples/deconflict-globals/expected-bundle.js
 M test/js/samples/deconflict-globals/expected.js
 M test/js/samples/onrender-onteardown-rewritten/expected-bundle.js
 M test/js/samples/onrender-onteardown-rewritten/expected.js
 M yarn.lock
?? test/runtime/samples/oncreate-nested-order/
?? test/runtime/samples/oncreate-sibling-order/
diff --git a/src/generators/dom/index.ts b/src/generators/dom/index.ts
index c124f05b..30af68a7 100644
--- a/src/generators/dom/index.ts
+++ b/src/generators/dom/index.ts
@@ -203,6 +203,10 @@ export default function dom(

    initialState.push(`options.data`);

+	// `callAll` runs hooks from the end of the queue, so each `oncreate` hook is
+	// added to the front, once the fragment (and therefore any child component)
+	// has been created. That way siblings run in order, and children run before
+	// their parents
    const constructorBody = deindent`
        ${options.dev && `this._debugName = '${debugName}';`}
        ${options.dev && !generator.customElement &&
@@ -245,20 +249,18 @@ export default function dom(

        ${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
            if (!options.root) {
-				this._oncreate = [${templateProperties.oncreate && `_oncreate`}];
+				this._oncreate = [];
                ${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
                ${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
-			} ${templateProperties.oncreate && deindent`
-				else {
-					this.root._oncreate.push(_oncreate);
-				}
-			`}
+			}
        `}

        ${generator.slots.size && `this.slots = {};`}

        this._fragment = @create_main_fragment(this._state, this);

+		${templateProperties.oncreate && `this.root._oncreate.unshift(_oncreate);`}
+
        ${generator.customElement ? deindent`
            this._fragment.c();
            this._fragment.${block.hasIntroMethod ? 'i' : 'm'}(this.shadowRoot, null);

~~~

**Assistant**

~~~
`oncreate` hooks now run in component order, so the issue's example logs `oncreate foo`, then `oncreate bar`. Two existing snapshot tests check the constructor code I changed, so they fail until their expected files are updated.

**Cause:** each component added its hook to the end of a shared queue before creating its children, and the queue is run from the end. That put parents after their children, as intended, but also reversed siblings.

**Fix (`src/generators/dom/index.ts`):** a component now adds its hook to the front of the queue, after its children have been created. Siblings run in document order, and children still run before their parents.

I first tried making the shared `callAll` helper run first in, first out. That broke `component-binding-conditional`, because component bindings use the same helper and rely on its current order, so I left `callAll` alone.

**Tests**
- **New:** `oncreate-sibling-order` is the issue's example. `oncreate-nested-order` covers nested and slotted components, `each` (plain and keyed), `if` and dynamic components, including ones created by a later `set`. Both pass.
- **Snapshots to update:** `onrender-onteardown-rewritten` and `deconflict-globals` contain the old constructor code. I updated `expected.js` and `expected-bundle.js` for both here, but test files are left out of the patch, so those edits need to be applied with it.
- **Full suite:** 1580 pass and 9 fail. The same 9 failed before I changed anything: six `custom-elements` timeouts and three `binding-select` failures. The custom-elements tests therefore couldn't confirm this change.
~~~

Session completed.
