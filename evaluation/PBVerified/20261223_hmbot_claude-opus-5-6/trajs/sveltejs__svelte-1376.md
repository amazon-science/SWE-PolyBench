# sveltejs__svelte-1376

Local evaluation result: resolved.

Submitted patch SHA-256: `27c413bc917bd92a0ed4b059ae5844596fd9ef2b9667f753b6371cdae377eb0f`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; grep -n '"scripts"' -A25 package.json; cat src/generators/nodes/Element.ts src/generators/nodes/EventHandler.ts; ls src/generators src/generators/nodes; ls -d test/runtime/samples/*event* test/js/samples/*event*; grep -rn "ThisExpression\|usesThis\|isEventHandler" src
~~~

**Result 1**

~~~
exit code 0, 0.4s
ed605bfa Merge pull request #1370 from 1wheel/patch-1
890da3b0 -> v2.2.0
2616ab15 Merge pull request #1367 from sveltejs/gh-1316
01c35589 move some more ssr files
2ca0050f fix gitignore, move ssr files
 M package.json
 M yarn.lock
14:  "scripts": {
15-    "test": "mocha --opts mocha.opts",
16-    "quicktest": "mocha --opts mocha.opts",
17-    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
18-    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
19-    "codecov": "codecov",
20-    "precodecov": "npm run coverage",
21-    "lint": "echo noop",
22-    "build": "node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js",
23-    "prepare": "npm run build",
24-    "dev": "node src/shared/_build.js && rollup -c -w",
25-    "pretest": "npm run build",
26-    "prepublishOnly": "npm run lint && npm test",
27-    "prettier": "prettier --write \"src/**/*.ts\""
28-  },
29-  "repository": {
30-    "type": "git",
31-    "url": "https://github.com/sveltejs/svelte.git"
32-  },
33-  "keywords": [
34-    "UI",
35-    "framework",
36-    "templates",
37-    "templating"
38-  ],
39-  "author": "Rich Harris",
/usr/bin/cat: src/generators/nodes/Element.ts: No such file or directory
/usr/bin/cat: src/generators/nodes/EventHandler.ts: No such file or directory
/usr/bin/ls: cannot access 'src/generators': No such file or directory
/usr/bin/ls: cannot access 'src/generators/nodes': No such file or directory
test/js/samples/event-handlers-custom
test/runtime/samples/await-then-catch-event
test/runtime/samples/binding-input-with-event
test/runtime/samples/component-event-not-stale
test/runtime/samples/component-events
test/runtime/samples/component-events-console
test/runtime/samples/component-events-data
test/runtime/samples/component-events-each
test/runtime/samples/dev-warning-missing-data-excludes-event
test/runtime/samples/dynamic-component-events
test/runtime/samples/event-handler
test/runtime/samples/event-handler-console-log
test/runtime/samples/event-handler-custom
test/runtime/samples/event-handler-custom-context
test/runtime/samples/event-handler-custom-each
test/runtime/samples/event-handler-custom-each-destructured
test/runtime/samples/event-handler-custom-node-context
test/runtime/samples/event-handler-destroy
test/runtime/samples/event-handler-each
test/runtime/samples/event-handler-each-deconflicted
test/runtime/samples/event-handler-event-methods
test/runtime/samples/event-handler-hoisted
test/runtime/samples/event-handler-removal
test/runtime/samples/event-handler-sanitize
test/runtime/samples/event-handler-shorthand
test/runtime/samples/event-handler-shorthand-component
test/runtime/samples/event-handler-this-methods
test/runtime/samples/events-custom
test/runtime/samples/events-lifecycle
test/runtime/samples/lifecycle-events
test/runtime/samples/observe-prevents-loop
test/runtime/samples/onstate-event
test/runtime/samples/set-prevents-loop
test/runtime/samples/store-event
test/runtime/samples/transition-js-events
test/runtime/samples/window-event
test/runtime/samples/window-event-context
test/runtime/samples/window-event-custom
src/utils/flattenReference.ts:18:		: node.type === 'ThisExpression' ? 'this' : null;
src/utils/isThisGetCallExpression.ts:6:				node.callee.object.type === 'ThisExpression' &&
src/validate/js/utils/usesThisOrArguments.ts:5:export default function usesThisOrArguments(node: Node) {
src/validate/js/utils/usesThisOrArguments.ts:18:			if (node.type === 'ThisExpression') {
src/validate/js/propValidators/helpers.ts:33:			if (node.type === 'ThisExpression') {
src/validate/js/propValidators/ondestroy.ts:1:import usesThisOrArguments from '../utils/usesThisOrArguments';
src/validate/js/propValidators/ondestroy.ts:7:		if (usesThisOrArguments(prop.value.body)) {
src/validate/js/propValidators/oncreate.ts:1:import usesThisOrArguments from '../utils/usesThisOrArguments';
src/validate/js/propValidators/oncreate.ts:7:		if (usesThisOrArguments(prop.value.body)) {
src/validate/js/propValidators/methods.ts:4:import usesThisOrArguments from '../utils/usesThisOrArguments';
src/validate/js/propValidators/methods.ts:34:			if (usesThisOrArguments(prop.value.body)) {
src/validate/js/propValidators/computed.ts:63:			if (node.type === 'ThisExpression') {
src/validate/js/propValidators/onstate.ts:1:import usesThisOrArguments from '../utils/usesThisOrArguments';
src/validate/js/propValidators/onstate.ts:7:		if (usesThisOrArguments(prop.value.body)) {
src/validate/js/propValidators/onupdate.ts:1:import usesThisOrArguments from '../utils/usesThisOrArguments';
src/validate/js/propValidators/onupdate.ts:7:		if (usesThisOrArguments(prop.value.body)) {
src/compile/nodes/shared/Expression.ts:88:		const isEventHandler = parent.type === 'EventHandler';
src/compile/nodes/shared/Expression.ts:105:				if (node.type === 'ThisExpression') {
src/compile/nodes/shared/Expression.ts:112:					if (currentScope.has(name) || (name === 'event' && isEventHandler)) return;
src/compile/nodes/Component.ts:13:import usesThisOrArguments from '../../validate/js/utils/usesThisOrArguments';

~~~

#### 2. bash

~~~
cd /testbed; grep -rlE "on:[a-zA-Z]+=.*this" test --include=*.html; cat test/runtime/index.js; for d in test/runtime/samples/event-handler-custom*; do echo "== $d"; cat $d/*; done; git log --oneline -8 -- src/generators/nodes/Element.ts src/generators/dom/visitors/Element
~~~

**Result 2**

~~~
exit code 0, 0.3s
test/runtime/samples/event-handler-custom-each/main.html
test/runtime/samples/store-event/NameInput.html
test/runtime/samples/event-handler-this-methods/main.html
test/runtime/samples/window-event/main.html
import assert from "assert";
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

let svelte$;
let svelte;

let compileOptions = null;
let compile = null;

function getName(filename) {
	const base = path.basename(filename).replace(".html", "");
	return base[0].toUpperCase() + base.slice(1);
}

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(false);
		svelte$ = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), format: 'cjs' },
				compileOptions
			);

			const { js } = compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(js.code, filename);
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

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} (${shared ? 'shared' : 'inline'} helpers${hydrate ? ', hydration' : ''})`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

			const cwd = path.resolve(`test/runtime/samples/${dir}`);
			global.document.title = '';

			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.hydratable = hydrate;
			compileOptions.dev = config.dev;
			compileOptions.store = !!config.store;
			compileOptions.immutable = config.immutable;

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
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile); // eslint-disable-line no-console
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
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile); // eslint-disable-line no-console
						throw err;
					}
				})
				.then(() => {
					if (config.show) showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, compile);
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
		const { js } = svelte$.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${js.code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent();
		}, /'target' is a required option/);
	});

	it("fails if options.hydrate is true but the component is non-hydratable", () => {
		const { js } = svelte$.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${js.code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent({
				target: {},
				hydrate: true
			});
		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);
	});
});
== test/runtime/samples/event-handler-custom
export default {
	html: '<button>0, 0</button>',
	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click', {
			clientX: 42,
			clientY: 42
		});

		const button = target.querySelector( 'button' );

		button.dispatchEvent( event );

		assert.equal( target.innerHTML, '<button>42, 42</button>' );
	}
};
<button on:tap='set({ x: event.x, y: event.y })'>{x}, {y}</button>

<script>
	export default {
		data: () => ({
			x: 0,
			y: 0
		}),

		events: {
			tap ( node, callback ) {
				function clickHandler ( event ) {
					callback({
						x: event.clientX,
						y: event.clientY
					});
				}

				node.addEventListener( 'click', clickHandler, false );

				return {
					destroy () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
== test/runtime/samples/event-handler-custom-context
export default {
	html: '<button>???</button>',

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click', {
			clientX: 42,
			clientY: 42
		});

		const button = target.querySelector( 'button' );

		button.dispatchEvent( event );

		assert.equal( target.innerHTML, '<button>42</button>' );
	}
};
<button on:tap='set({ z: event.answer })'>{z}</button>

<script>
	export default {
		data: () => ({
			z: '???',
			answer: '42'
		}),

		events: {
			tap ( node, callback ) {
				const clickHandler = event => {
					callback({
						answer: this.get().answer
					});
				};

				node.addEventListener( 'click', clickHandler, false );

				return {
					destroy () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
== test/runtime/samples/event-handler-custom-each
export default {
	html: `
		<button>foo</button>
		<button>bar</button>
		<button>baz</button>

		<p>fromDom: </p>
		<p>fromState: </p>
	`,

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click' );

		const buttons = target.querySelectorAll( 'button' );

		buttons[1].dispatchEvent( event );

		assert.htmlEqual( target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<button>baz</button>

			<p>fromDom: bar</p>
			<p>fromState: bar</p>
		` );

		assert.equal( component.get().fromDom, 'bar' );
		assert.equal( component.get().fromState, 'bar' );

		component.destroy();
	}
};
{#each items as item}
	<button on:tap='set({ fromDom: this.textContent, fromState: item })'>{item}</button>
{/each}

<p>fromDom: {fromDom}</p>
<p>fromState: {fromState}</p>

<script>
	export default {
		data: () => ({
			x: 0,
			y: 0,
			fromDom: '',
			fromState: '',
			items: [ 'foo', 'bar', 'baz' ]
		}),

		events: {
			tap ( node, callback ) {
				function clickHandler ( event ) {
					callback();
				}

				node.addEventListener( 'click', clickHandler, false );

				return {
					destroy () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
== test/runtime/samples/event-handler-custom-each-destructured
export default {
	html: `
		<button>0: foo</button>
		<button>1: bar</button>
		<button>2: baz</button>

		<p>first: </p>
		<p>second: </p>
	`,

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click' );

		const buttons = target.querySelectorAll( 'button' );

		buttons[1].dispatchEvent( event );

		assert.htmlEqual( target.innerHTML, `
			<button>0: foo</button>
			<button>1: bar</button>
			<button>2: baz</button>

			<p>first: 1</p>
			<p>second: bar</p>
		` );

		assert.equal( component.get().first, '1' );
		assert.equal( component.get().second, 'bar' );

		component.destroy();
	}
};
{#each items as [item0, item1]}
	<button on:tap='set({ first: item0, second: item1 })'>
		{item0}: {item1}
	</button>
{/each}

<p>first: {first}</p>
<p>second: {second}</p>

<script>
	export default {
		data: () => ({
			x: 0,
			y: 0,
			first: '',
			second: '',
			items: [ [0, 'foo'], [1, 'bar'], [2, 'baz'] ]
		}),

		events: {
			tap ( node, callback ) {
				function clickHandler ( event ) {
					callback();
				}

				node.addEventListener( 'click', clickHandler, false );

				return {
					destroy () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
== test/runtime/samples/event-handler-custom-node-context
export default {
	'skip-ssr': true,

	html: '<button>10</button>',

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click' );

		const button = target.querySelector( 'button' );

		button.dispatchEvent( event );

		assert.equal( target.innerHTML, '<button>11</button>' );
	}
};
<button on:tap='set({ z: z + 1 })'>{z}</button>

<script>
	export default {
		data: () => ({
			z: 10
		}),

		events: {
			tap ( node, callback ) {
				const clickHandler = event => {
					callback(event);
				};

				node.addEventListener( 'click', clickHandler, false );

				return {
					destroy () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
9b705235 rename Generator -> Compiler
dd0f0935 move ssr/dom-specific logic into new Target classes, instead of subclassing Generator
8759ccdd simplify ssr
ebf1fe32 use same shared helpers mechanism for SSR compiler
b2b3bda8 move SSR logic into nodes
11d396f7 more tidying up
11fdb086 more tidying up
7224ef4e all tests passing

~~~

#### 3. bash

~~~
cd /testbed; ls -R src/compile | head -120; cat src/compile/nodes/EventHandler.ts src/compile/nodes/shared/Expression.ts src/compile/nodes/Window.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
src/compile:
Compiler.ts
dom
nodes
shared.ts
ssr
wrapModule.ts

src/compile/dom:
Block.ts
index.ts

src/compile/nodes:
Action.ts
Attribute.ts
AwaitBlock.ts
Binding.ts
CatchBlock.ts
Comment.ts
Component.ts
EachBlock.ts
Element.ts
ElseBlock.ts
EventHandler.ts
Fragment.ts
Head.ts
IfBlock.ts
MustacheTag.ts
PendingBlock.ts
RawMustacheTag.ts
Slot.ts
Text.ts
ThenBlock.ts
Title.ts
Transition.ts
Window.ts
shared

src/compile/nodes/shared:
Expression.ts
Node.ts
Tag.ts
TemplateScope.ts
mapChildren.ts

src/compile/ssr:
index.ts
import Node from './shared/Node';
import Expression from './shared/Expression';
import addToSet from '../../utils/addToSet';
import flattenReference from '../../utils/flattenReference';
import validCalleeObjects from '../../utils/validCalleeObjects';

export default class EventHandler extends Node {
	name: string;
	dependencies: Set<string>;
	expression: Node;
	callee: any; // TODO

	usesComponent: boolean;
	usesContext: boolean;
	isCustomEvent: boolean;
	shouldHoist: boolean;

	insertionPoint: number;
	args: Expression[];
	snippet: string;

	constructor(compiler, parent, scope, info) {
		super(compiler, parent, scope, info);

		this.name = info.name;
		this.dependencies = new Set();

		if (info.expression) {
			this.callee = flattenReference(info.expression.callee);
			this.insertionPoint = info.expression.start;

			this.usesComponent = !validCalleeObjects.has(this.callee.name);
			this.usesContext = false;

			this.args = info.expression.arguments.map(param => {
				const expression = new Expression(compiler, this, scope, param);
				addToSet(this.dependencies, expression.dependencies);
				if (expression.usesContext) this.usesContext = true;
				return expression;
			});

			this.snippet = `[✂${info.expression.start}-${info.expression.end}✂];`;
		} else {
			this.callee = null;
			this.insertionPoint = null;

			this.args = null;
			this.usesComponent = true;
			this.usesContext = false;

			this.snippet = null; // TODO handle shorthand events here?
		}

		this.isCustomEvent = compiler.events.has(this.name);
		this.shouldHoist = !this.isCustomEvent && parent.hasAncestor('EachBlock');
	}

	render(compiler, block, hoisted) { // TODO hoist more event handlers
		if (this.insertionPoint === null) return; // TODO handle shorthand events here?

		if (!validCalleeObjects.has(this.callee.name)) {
			const component = hoisted ? `component` : block.alias(`component`);

			// allow event.stopPropagation(), this.select() etc
			// TODO verify that it's a valid callee (i.e. built-in or declared method)
			if (this.callee.name[0] === '$' && !compiler.methods.has(this.callee.name)) {
				compiler.code.overwrite(
					this.insertionPoint,
					this.insertionPoint + 1,
					`${component}.store.`
				);
			} else {
				compiler.code.prependRight(
					this.insertionPoint,
					`${component}.`
				);
			}
		}

		this.args.forEach(arg => {
			arg.overwriteThis(this.parent.var);
		});
	}
}import Compiler from '../../Compiler';
import { walk } from 'estree-walker';
import isReference from 'is-reference';
import flattenReference from '../../../utils/flattenReference';
import { createScopes } from '../../../utils/annotateWithScopes';
import { Node } from '../../../interfaces';

const binaryOperators: Record<string, number> = {
	'**': 15,
	'*': 14,
	'/': 14,
	'%': 14,
	'+': 13,
	'-': 13,
	'<<': 12,
	'>>': 12,
	'>>>': 12,
	'<': 11,
	'<=': 11,
	'>': 11,
	'>=': 11,
	'in': 11,
	'instanceof': 11,
	'==': 10,
	'!=': 10,
	'===': 10,
	'!==': 10,
	'&': 9,
	'^': 8,
	'|': 7
};

const logicalOperators: Record<string, number> = {
	'&&': 6,
	'||': 5
};

const precedence: Record<string, (node?: Node) => number> = {
	Literal: () => 21,
	Identifier: () => 21,
	ParenthesizedExpression: () => 20,
	MemberExpression: () => 19,
	NewExpression: () => 19, // can be 18 (if no args) but makes no practical difference
	CallExpression: () => 19,
	UpdateExpression: () => 17,
	UnaryExpression: () => 16,
	BinaryExpression: (node: Node) => binaryOperators[node.operator],
	LogicalExpression: (node: Node) => logicalOperators[node.operator],
	ConditionalExpression: () => 4,
	AssignmentExpression: () => 3,
	YieldExpression: () => 2,
	SpreadElement: () => 1,
	SequenceExpression: () => 0
};

export default class Expression {
	compiler: Compiler;
	node: any;
	snippet: string;

	usesContext: boolean;
	references: Set<string>;
	dependencies: Set<string>;

	thisReferences: Array<{ start: number, end: number }>;

	constructor(compiler, parent, scope, info) {
		// TODO revert to direct property access in prod?
		Object.defineProperties(this, {
			compiler: {
				value: compiler
			}
		});

		this.node = info;
		this.thisReferences = [];

		this.snippet = `[✂${info.start}-${info.end}✂]`;

		this.usesContext = false;

		const dependencies = new Set();

		const { code, helpers } = compiler;

		let { map, scope: currentScope } = createScopes(info);

		const isEventHandler = parent.type === 'EventHandler';
		const expression = this;
		const isSynthetic = parent.isSynthetic;

		walk(info, {
			enter(node: any, parent: any, key: string) {
				// don't manipulate shorthand props twice
				if (key === 'value' && parent.shorthand) return;

				code.addSourcemapLocation(node.start);
				code.addSourcemapLocation(node.end);

				if (map.has(node)) {
					currentScope = map.get(node);
					return;
				}

				if (node.type === 'ThisExpression') {
					expression.thisReferences.push(node);
				}

				if (isReference(node, parent)) {
					const { name } = flattenReference(node);

					if (currentScope.has(name) || (name === 'event' && isEventHandler)) return;

					if (compiler.helpers.has(name)) {
						let object = node;
						while (object.type === 'MemberExpression') object = object.object;

						const alias = compiler.templateVars.get(`helpers-${name}`);
						if (alias !== name) code.overwrite(object.start, object.end, alias);
						return;
					}

					expression.usesContext = true;

					if (!isSynthetic) {
						// <option> value attribute could be synthetic — avoid double editing
						code.prependRight(node.start, key === 'key' && parent.shorthand
							? `${name}: ctx.`
							: 'ctx.');
					}

					if (scope.names.has(name)) {
						scope.dependenciesForName.get(name).forEach(dependency => {
							dependencies.add(dependency);
						});
					} else {
						dependencies.add(name);
						compiler.expectedProperties.add(name);
					}

					if (node.type === 'MemberExpression') {
						walk(node, {
							enter(node) {
								code.addSourcemapLocation(node.start);
								code.addSourcemapLocation(node.end);
							}
						});
					}

					this.skip();
				}
			},

			leave(node: Node, parent: Node) {
				if (map.has(node)) currentScope = currentScope.parent;
			}
		});

		this.dependencies = dependencies;
	}

	getPrecedence() {
		return this.node.type in precedence ? precedence[this.node.type](this.node) : 0;
	}

	overwriteThis(name) {
		this.thisReferences.forEach(ref => {
			this.compiler.code.overwrite(ref.start, ref.end, name, {
				storeName: true
			});
		});
	}
}import CodeBuilder from '../../utils/CodeBuilder';
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import flattenReference from '../../utils/flattenReference';
import isVoidElementName from '../../utils/isVoidElementName';
import validCalleeObjects from '../../utils/validCalleeObjects';
import reservedNames from '../../utils/reservedNames';
import Node from './shared/Node';
import Block from '../dom/Block';
import Binding from './Binding';
import EventHandler from './EventHandler';

const associatedEvents = {
	innerWidth: 'resize',
	innerHeight: 'resize',
	outerWidth: 'resize',
	outerHeight: 'resize',

	scrollX: 'scroll',
	scrollY: 'scroll',
};

const properties = {
	scrollX: 'pageXOffset',
	scrollY: 'pageYOffset'
};

const readonly = new Set([
	'innerWidth',
	'innerHeight',
	'outerWidth',
	'outerHeight',
	'online',
]);

export default class Window extends Node {
	type: 'Window';
	handlers: EventHandler[];
	bindings: Binding[];

	constructor(compiler, parent, scope, info) {
		super(compiler, parent, scope, info);

		this.handlers = [];
		this.bindings = [];

		info.attributes.forEach(node => {
			if (node.type === 'EventHandler') {
				this.handlers.push(new EventHandler(compiler, this, scope, node));
			} else if (node.type === 'Binding') {
				this.bindings.push(new Binding(compiler, this, scope, node));
			}
		});
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { compiler } = this;

		const events = {};
		const bindings: Record<string, string> = {};

		this.handlers.forEach(handler => {
			// TODO verify that it's a valid callee (i.e. built-in or declared method)
			compiler.addSourcemapLocations(handler.expression);

			const isCustomEvent = compiler.events.has(handler.name);

			let usesState = handler.dependencies.size > 0;

			handler.render(compiler, block, false); // TODO hoist?

			const handlerName = block.getUniqueName(`onwindow${handler.name}`);
			const handlerBody = deindent`
				${usesState && `var ctx = #component.get();`}
				${handler.snippet};
			`;

			if (isCustomEvent) {
				// TODO dry this out
				block.addVariable(handlerName);

				block.builders.hydrate.addBlock(deindent`
					${handlerName} = %events-${handler.name}.call(#component, window, function(event) {
						${handlerBody}
					});
				`);

				block.builders.destroy.addLine(deindent`
					${handlerName}.destroy();
				`);
			} else {
				block.builders.init.addBlock(deindent`
					function ${handlerName}(event) {
						${handlerBody}
					}
					window.addEventListener("${handler.name}", ${handlerName});
				`);

				block.builders.destroy.addBlock(deindent`
					window.removeEventListener("${handler.name}", ${handlerName});
				`);
			}
		});

		this.bindings.forEach(binding => {
			// in dev mode, throw if read-only values are written to
			if (readonly.has(binding.name)) {
				compiler.target.readonly.add(binding.value.node.name);
			}

			bindings[binding.name] = binding.value.node.name;

			// bind:online is a special case, we need to listen for two separate events
			if (binding.name === 'online') return;

			const associatedEvent = associatedEvents[binding.name];
			const property = properties[binding.name] || binding.name;

			if (!events[associatedEvent]) events[associatedEvent] = [];
			events[associatedEvent].push(
				`${binding.value.node.name}: this.${property}`
			);

			// add initial value
			compiler.target.metaBindings.push(
				`this._state.${binding.value.node.name} = window.${property};`
			);
		});

		const lock = block.getUniqueName(`window_updating`);
		const clear = block.getUniqueName(`clear_window_updating`);
		const timeout = block.getUniqueName(`window_updating_timeout`);

		Object.keys(events).forEach(event => {
			const handlerName = block.getUniqueName(`onwindow${event}`);
			const props = events[event].join(',\n');

			if (event === 'scroll') {
				// TODO other bidirectional bindings...
				block.addVariable(lock, 'false');
				block.addVariable(clear, `function() { ${lock} = false; }`);
				block.addVariable(timeout);
			}

			const handlerBody = deindent`
				${event === 'scroll' && deindent`
					if (${lock}) return;
					${lock} = true;
				`}
				${compiler.options.dev && `component._updatingReadonlyProperty = true;`}

				#component.set({
					${props}
				});

				${compiler.options.dev && `component._updatingReadonlyProperty = false;`}
				${event === 'scroll' && `${lock} = false;`}
			`;

			block.builders.init.addBlock(deindent`
				function ${handlerName}(event) {
					${handlerBody}
				}
				window.addEventListener("${event}", ${handlerName});
			`);

			block.builders.destroy.addBlock(deindent`
				window.removeEventListener("${event}", ${handlerName});
			`);
		});

		// special case... might need to abstract this out if we add more special cases
		if (bindings.scrollX || bindings.scrollY) {
			block.builders.init.addBlock(deindent`
				#component.on("state", ({ changed, current }) => {
					if (${
						[bindings.scrollX, bindings.scrollY].map(
							binding => binding && `changed["${binding}"]`
						).filter(Boolean).join(' || ')
					}) {
						${lock} = true;
						clearTimeout(${timeout});
						window.scrollTo(${
							bindings.scrollX ? `current["${bindings.scrollX}"]` : `window.pageXOffset`
						}, ${
							bindings.scrollY ? `current["${bindings.scrollY}"]` : `window.pageYOffset`
						});
						${timeout} = setTimeout(${clear}, 100);
					}
				});
			`);
		}

		// another special case. (I'm starting to think these are all special cases.)
		if (bindings.online) {
			const handlerName = block.getUniqueName(`onlinestatuschanged`);
			block.builders.init.addBlock(deindent`
				function ${handlerName}(event) {
					#component.set({ ${bindings.online}: navigator.onLine });
				}
				window.addEventListener("online", ${handlerName});
				window.addEventListener("offline", ${handlerName});
			`);

			// add initial value
			compiler.target.metaBindings.push(
				`this._state.${bindings.online} = navigator.onLine;`
			);

			block.builders.destroy.addBlock(deindent`
				window.removeEventListener("online", ${handlerName});
				window.removeEventListener("offline", ${handlerName});
			`);
		}
	}

	ssr() {
		// noop
	}
}

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; cat src/compile/nodes/Element.ts",
 "timeout_s": 60
}
~~~

**Result 4**

~~~
exit code 0, 0.2s
import deindent from '../../utils/deindent';
import { stringify, escapeHTML } from '../../utils/stringify';
import flattenReference from '../../utils/flattenReference';
import isVoidElementName from '../../utils/isVoidElementName';
import validCalleeObjects from '../../utils/validCalleeObjects';
import reservedNames from '../../utils/reservedNames';
import fixAttributeCasing from '../../utils/fixAttributeCasing';
import quoteIfNecessary from '../../utils/quoteIfNecessary';
import Compiler from '../Compiler';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Transition from './Transition';
import Action from './Action';
import Text from './Text';
import * as namespaces from '../../utils/namespaces';
import mapChildren from './shared/mapChildren';

// source: https://gist.github.com/ArjanSchouten/0b8574a6ad7f5065a5e7
const booleanAttributes = new Set('async autocomplete autofocus autoplay border challenge checked compact contenteditable controls default defer disabled formnovalidate frameborder hidden indeterminate ismap loop multiple muted nohref noresize noshade novalidate nowrap open readonly required reversed scoped scrolling seamless selected sortable spellcheck translate'.split(' '));

export default class Element extends Node {
	type: 'Element';
	name: string;
	scope: any; // TODO
	attributes: Attribute[];
	actions: Action[];
	bindings: Binding[];
	handlers: EventHandler[];
	intro: Transition;
	outro: Transition;
	children: Node[];

	ref: string;
	namespace: string;

	constructor(compiler, parent, scope, info: any) {
		super(compiler, parent, scope, info);
		this.name = info.name;
		this.scope = scope;

		const parentElement = parent.findNearest(/^Element/);
		this.namespace = this.name === 'svg' ?
			namespaces.svg :
			parentElement ? parentElement.namespace : this.compiler.namespace;

		this.attributes = [];
		this.actions = [];
		this.bindings = [];
		this.handlers = [];

		this.intro = null;
		this.outro = null;

		if (this.name === 'textarea') {
			// this is an egregious hack, but it's the easiest way to get <textarea>
			// children treated the same way as a value attribute
			if (info.children.length > 0) {
				info.attributes.push({
					type: 'Attribute',
					name: 'value',
					value: info.children
				});

				info.children = [];
			}
		}

		if (this.name === 'option') {
			// Special case — treat these the same way:
			//   <option>{foo}</option>
			//   <option value={foo}>{foo}</option>
			const valueAttribute = info.attributes.find((attribute: Node) => attribute.name === 'value');

			if (!valueAttribute) {
				info.attributes.push({
					type: 'Attribute',
					name: 'value',
					value: info.children,
					synthetic: true
				});
			}
		}

		info.attributes.forEach(node => {
			switch (node.type) {
				case 'Action':
					this.actions.push(new Action(compiler, this, scope, node));
					break;

				case 'Attribute':
				case 'Spread':
					// special case
					if (node.name === 'xmlns') this.namespace = node.value[0].data;

					this.attributes.push(new Attribute(compiler, this, scope, node));
					break;

				case 'Binding':
					this.bindings.push(new Binding(compiler, this, scope, node));
					break;

				case 'EventHandler':
					this.handlers.push(new EventHandler(compiler, this, scope, node));
					break;

				case 'Transition':
					const transition = new Transition(compiler, this, scope, node);
					if (node.intro) this.intro = transition;
					if (node.outro) this.outro = transition;
					break;

				case 'Ref':
					// TODO catch this in validation
					if (this.ref) throw new Error(`Duplicate refs`);

					compiler.usesRefs = true
					this.ref = node.name;
					break;

				default:
					throw new Error(`Not implemented: ${node.type}`);
			}
		});

		// TODO break out attributes and directives here

		this.children = mapChildren(compiler, this, scope, info.children);

		compiler.stylesheet.apply(this);
	}

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		if (this.name === 'slot' || this.name === 'option') {
			this.cannotUseInnerHTML();
		}

		this.attributes.forEach(attr => {
			if (attr.dependencies.size) {
				this.parent.cannotUseInnerHTML();
				block.addDependencies(attr.dependencies);

				// special case — <option value={foo}> — see below
				if (this.name === 'option' && attr.name === 'value') {
					let select = this.parent;
					while (select && (select.type !== 'Element' || select.name !== 'select')) select = select.parent;

					if (select && select.selectBindingDependencies) {
						select.selectBindingDependencies.forEach(prop => {
							attr.dependencies.forEach((dependency: string) => {
								this.compiler.indirectDependencies.get(prop).add(dependency);
							});
						});
					}
				}
			}
		});

		this.actions.forEach(action => {
			this.parent.cannotUseInnerHTML();
			if (action.expression) {
				block.addDependencies(action.expression.dependencies);
			}
		});

		this.bindings.forEach(binding => {
			this.parent.cannotUseInnerHTML();
			block.addDependencies(binding.value.dependencies);
		});

		this.handlers.forEach(handler => {
			this.parent.cannotUseInnerHTML();
			block.addDependencies(handler.dependencies);
		});

		if (this.intro) {
			this.parent.cannotUseInnerHTML();
			this.compiler.target.hasIntroTransitions = block.hasIntroMethod = true;
		}

		if (this.outro) {
			this.parent.cannotUseInnerHTML();
			this.compiler.target.hasOutroTransitions = block.hasOutroMethod = true;
			block.outros += 1;
		}

		const valueAttribute = this.attributes.find((attribute: Attribute) => attribute.name === 'value');

		// special case — in a case like this...
		//
		//   <select bind:value='foo'>
		//     <option value='{bar}'>bar</option>
		//     <option value='{baz}'>baz</option>
		//   </option>
		//
		// ...we need to know that `foo` depends on `bar` and `baz`,
		//
...[13444 characters omitted]...
lock.builders.destroy.addLine(
			`if (${ref} === ${this.var}) ${ref} = null;`
		);
	}

	addTransitions(
		block: Block
	) {
		const { intro, outro } = this;

		if (!intro && !outro) return;

		if (intro === outro) {
			const name = block.getUniqueName(`${this.var}_transition`);
			const snippet = intro.expression
				? intro.expression.snippet
				: '{}';

			block.addVariable(name);

			const fn = `%transitions-${intro.name}`;

			block.builders.intro.addBlock(deindent`
				#component.root._aftercreate.push(function() {
					if (!${name}) ${name} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
					${name}.run(true, function() {
						#component.fire("intro.end", { node: ${this.var} });
					});
				});
			`);

			block.builders.outro.addBlock(deindent`
				${name}.run(false, function() {
					#component.fire("outro.end", { node: ${this.var} });
					if (--#outros === 0) #outrocallback();
					${name} = null;
				});
			`);
		} else {
			const introName = intro && block.getUniqueName(`${this.var}_intro`);
			const outroName = outro && block.getUniqueName(`${this.var}_outro`);

			if (intro) {
				block.addVariable(introName);
				const snippet = intro.expression
					? intro.expression.snippet
					: '{}';

				const fn = `%transitions-${intro.name}`; // TODO add built-in transitions?

				if (outro) {
					block.builders.intro.addBlock(deindent`
						if (${introName}) ${introName}.abort();
						if (${outroName}) ${outroName}.abort();
					`);
				}

				block.builders.intro.addBlock(deindent`
					#component.root._aftercreate.push(function() {
						${introName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
						${introName}.run(true, function() {
							#component.fire("intro.end", { node: ${this.var} });
						});
					});
				`);
			}

			if (outro) {
				block.addVariable(outroName);
				const snippet = outro.expression
					? outro.expression.snippet
					: '{}';

				const fn = `%transitions-${outro.name}`;

				// TODO hide elements that have outro'd (unless they belong to a still-outroing
				// group) prior to their removal from the DOM
				block.builders.outro.addBlock(deindent`
					${outroName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, false, null);
					${outroName}.run(false, function() {
						#component.fire("outro.end", { node: ${this.var} });
						if (--#outros === 0) #outrocallback();
					});
				`);
			}
		}
	}

	addActions(block: Block) {
		this.actions.forEach(action => {
			const { expression } = action;
			let snippet, dependencies;
			if (expression) {
				snippet = action.expression.snippet;
				dependencies = action.expression.dependencies;
			}

			const name = block.getUniqueName(
				`${action.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_action`
			);

			block.addVariable(name);
			const fn = `%actions-${action.name}`;

			block.builders.hydrate.addLine(
				`${name} = ${fn}.call(#component, ${this.var}${snippet ? `, ${snippet}` : ''}) || {};`
			);

			if (dependencies && dependencies.size > 0) {
				let conditional = `typeof ${name}.update === 'function' && `;
				const deps = [...dependencies].map(dependency => `changed.${dependency}`).join(' || ');
				conditional += dependencies.size > 1 ? `(${deps})` : deps;

				block.builders.update.addConditional(
					conditional,
					`${name}.update.call(#component, ${snippet});`
				);
			}

			block.builders.destroy.addLine(
				`if (typeof ${name}.destroy === 'function') ${name}.destroy.call(#component);`
			);
		});
	}

	getStaticAttributeValue(name: string) {
		const attribute = this.attributes.find(
			(attr: Attribute) => attr.type === 'Attribute' && attr.name.toLowerCase() === name
		);

		if (!attribute) return null;

		if (attribute.isTrue) return true;
		if (attribute.chunks.length === 0) return '';

		if (attribute.chunks.length === 1 && attribute.chunks[0].type === 'Text') {
			return attribute.chunks[0].data;
		}

		return null;
	}

	isMediaNode() {
		return this.name === 'audio' || this.name === 'video';
	}

	remount(name: string) {
		const slot = this.attributes.find(attribute => attribute.name === 'slot');
		if (slot) {
			return `@appendNode(${this.var}, ${name}._slotted.${this.getStaticAttributeValue('slot')});`;
		}

		return `@appendNode(${this.var}, ${name}._slotted.default);`;
	}

	addCssClass() {
		const classAttribute = this.attributes.find(a => a.name === 'class');
		if (classAttribute && !classAttribute.isTrue) {
			if (classAttribute.chunks.length === 1 && classAttribute.chunks[0].type === 'Text') {
				(<Text>classAttribute.chunks[0]).data += ` ${this.compiler.stylesheet.id}`;
			} else {
				(<Node[]>classAttribute.chunks).push(
					new Text(this.compiler, this, this.scope, {
						type: 'Text',
						data: ` ${this.compiler.stylesheet.id}`
					})

					// new Text({ type: 'Text', data: ` ${this.compiler.stylesheet.id}` })
				);
			}
		} else {
			this.attributes.push(
				new Attribute(this.compiler, this, this.scope, {
					type: 'Attribute',
					name: 'class',
					value: [{ type: 'Text', data: `${this.compiler.stylesheet.id}` }]
				})
			);
		}
	}

	ssr() {
		const { compiler } = this;

		let openingTag = `<${this.name}`;
		let textareaContents; // awkward special case

		const slot = this.getStaticAttributeValue('slot');
		if (slot && this.hasAncestor('Component')) {
			const slot = this.attributes.find((attribute: Node) => attribute.name === 'slot');
			const slotName = slot.chunks[0].data;
			const appendTarget = compiler.target.appendTargets[compiler.target.appendTargets.length - 1];
			appendTarget.slotStack.push(slotName);
			appendTarget.slots[slotName] = '';
		}

		if (this.attributes.find(attr => attr.isSpread)) {
			// TODO dry this out
			const args = [];
			this.attributes.forEach(attribute => {
				if (attribute.isSpread) {
					args.push(attribute.expression.snippet);
				} else {
					if (attribute.name === 'value' && this.name === 'textarea') {
						textareaContents = attribute.stringifyForSsr();
					} else if (attribute.isTrue) {
						args.push(`{ ${quoteIfNecessary(attribute.name)}: true }`);
					} else if (
						booleanAttributes.has(attribute.name) &&
						attribute.chunks.length === 1 &&
						attribute.chunks[0].type !== 'Text'
					) {
						// a boolean attribute with one non-Text chunk
						args.push(`{ ${quoteIfNecessary(attribute.name)}: ${attribute.chunks[0].snippet} }`);
					} else {
						args.push(`{ ${quoteIfNecessary(attribute.name)}: \`${attribute.stringifyForSsr()}\` }`);
					}
				}
			});

			openingTag += "${@spread([" + args.join(', ') + "])}";
		} else {
			this.attributes.forEach((attribute: Node) => {
				if (attribute.type !== 'Attribute') return;

				if (attribute.name === 'value' && this.name === 'textarea') {
					textareaContents = attribute.stringifyForSsr();
				} else if (attribute.isTrue) {
					openingTag += ` ${attribute.name}`;
				} else if (
					booleanAttributes.has(attribute.name) &&
					attribute.chunks.length === 1 &&
					attribute.chunks[0].type !== 'Text'
				) {
					// a boolean attribute with one non-Text chunk
					openingTag += '${' + attribute.chunks[0].snippet + ' ? " ' + attribute.name + '" : "" }';
				} else {
					openingTag += ` ${attribute.name}="${attribute.stringifyForSsr()}"`;
				}
			});
		}

		if (this._cssRefAttribute) {
			openingTag += ` svelte-ref-${this._cssRefAttribute}`;
		}

		openingTag += '>';

		compiler.target.append(openingTag);

		if (this.name === 'textarea' && textareaContents !== undefined) {
			compiler.target.append(textareaContents);
		} else {
			this.children.forEach((child: Node) => {
				child.ssr();
			});
		}

		if (!isVoidElementName(this.name)) {
			compiler.target.append(`</${this.name}>`);
		}
	}
}

function getRenderStatement(
	compiler: Compiler,
	namespace: string,
	name: string
) {
	if (namespace === 'http://www.w3.org/2000/svg') {
		return `@createSvgElement("${name}")`;
	}

	if (namespace) {
		return `document.createElementNS("${namespace}", "${name}")`;
	}

	return `@createElement("${name}")`;
}

function getClaimStatement(
	compiler: Compiler,
	namespace: string,
	nodes: string,
	node: Node
) {
	const attributes = node.attributes
		.filter((attr: Node) => attr.type === 'Attribute')
		.map((attr: Node) => `${quoteIfNecessary(attr.name)}: true`)
		.join(', ');

	const name = namespace ? node.name : node.name.toUpperCase();

	return `@claimElement(${nodes}, "${name}", ${attributes
		? `{ ${attributes} }`
		: `{}`}, ${namespace === namespaces.svg ? true : false})`;
}

function stringifyAttributeValue(value: Node[] | true) {
	if (value === true) return '';
	if (value.length === 0) return `=""`;

	const data = value[0].data;
	return `=${JSON.stringify(data)}`;
}

const events = [
	{
		eventNames: ['input'],
		filter: (node: Element, name: string) =>
			node.name === 'textarea' ||
			node.name === 'input' && !/radio|checkbox/.test(node.getStaticAttributeValue('type'))
	},
	{
		eventNames: ['change'],
		filter: (node: Element, name: string) =>
			node.name === 'select' ||
			node.name === 'input' && /radio|checkbox|range/.test(node.getStaticAttributeValue('type'))
	},

	// media events
	{
		eventNames: ['timeupdate'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'currentTime' || name === 'played')
	},
	{
		eventNames: ['durationchange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'duration'
	},
	{
		eventNames: ['play', 'pause'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'paused'
	},
	{
		eventNames: ['progress'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'buffered'
	},
	{
		eventNames: ['loadedmetadata'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'buffered' || name === 'seekable')
	},
	{
		eventNames: ['volumechange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'volume'
	}
];

~~~

#### 5. bash

~~~
cd /testbed; cat src/compile/nodes/Component.ts; cat test/js/samples/event-handlers-custom/*; cat test/runtime/samples/{window-event-custom,event-handler-this-methods,window-event,store-event}/*; cat mocha.opts; ls compiler shared.js; git log --format='%h %ad %s' -5 -- test/js/samples/event-handlers-custom
~~~

**Result 5**

~~~
exit code 0, 0.3s
import deindent from '../../utils/deindent';
import flattenReference from '../../utils/flattenReference';
import validCalleeObjects from '../../utils/validCalleeObjects';
import stringifyProps from '../../utils/stringifyProps';
import CodeBuilder from '../../utils/CodeBuilder';
import getTailSnippet from '../../utils/getTailSnippet';
import getObject from '../../utils/getObject';
import quoteIfNecessary from '../../utils/quoteIfNecessary';
import { escape, escapeTemplate, stringify } from '../../utils/stringify';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';
import usesThisOrArguments from '../../validate/js/utils/usesThisOrArguments';
import mapChildren from './shared/mapChildren';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Expression from './shared/Expression';
import { AppendTarget } from '../../interfaces';

export default class Component extends Node {
	type: 'Component';
	name: string;
	expression: Expression;
	attributes: Attribute[];
	bindings: Binding[];
	handlers: EventHandler[];
	children: Node[];
	ref: string;

	constructor(compiler, parent, scope, info) {
		super(compiler, parent, scope, info);

		compiler.hasComponents = true;

		this.name = info.name;

		this.expression = this.name === 'svelte:component'
			? new Expression(compiler, this, scope, info.expression)
			: null;

		this.attributes = [];
		this.bindings = [];
		this.handlers = [];

		info.attributes.forEach(node => {
			switch (node.type) {
				case 'Attribute':
				case 'Spread':
					this.attributes.push(new Attribute(compiler, this, scope, node));
					break;

				case 'Binding':
					this.bindings.push(new Binding(compiler, this, scope, node));
					break;

				case 'EventHandler':
					this.handlers.push(new EventHandler(compiler, this, scope, node));
					break;

				case 'Ref':
					// TODO catch this in validation
					if (this.ref) throw new Error(`Duplicate refs`);

					compiler.usesRefs = true
					this.ref = node.name;
					break;

				default:
					throw new Error(`Not implemented: ${node.type}`);
			}
		});

		this.children = mapChildren(compiler, this, scope, info.children);
	}

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.attributes.forEach(attr => {
			block.addDependencies(attr.dependencies);
		});

		this.bindings.forEach(binding => {
			block.addDependencies(binding.value.dependencies);
		});

		this.handlers.forEach(handler => {
			block.addDependencies(handler.dependencies);
		});

		this.var = block.getUniqueName(
			(
				this.name === 'svelte:self' ? this.compiler.name :
				this.name === 'svelte:component' ? 'switch_instance' :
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
		const { compiler } = this;

		const name = this.var;

		const componentInitProperties = [`root: #component.root`];

		if (this.children.length > 0) {
			const slots = Array.from(this._slots).map(name => `${quoteIfNecessary(name)}: @createFragment()`);
			componentInitProperties.push(`slots: { ${slots.join(', ')} }`);

			this.children.forEach((child: Node) => {
				child.build(block, `${this.var}._slotted.default`, 'nodes');
			});
		}

		const statements: string[] = [];

		const name_initial_data = block.getUniqueName(`${name}_initial_data`);
		const name_changes = block.getUniqueName(`${name}_changes`);
		let name_updating: string;
		let beforecreate: string = null;

		const updates: string[] = [];

		const usesSpread = !!this.attributes.find(a => a.isSpread);

		const attributeObject = usesSpread
			? '{}'
			: stringifyProps(
				this.attributes.map(attr => `${attr.name}: ${attr.getValue()}`)
			);

		if (this.attributes.length || this.bindings.length) {
			componentInitProperties.push(`data: ${name_initial_data}`);
		}

		if ((!usesSpread && this.attributes.filter(a => a.isDynamic).length) || this.bindings.length) {
			updates.push(`var ${name_changes} = {};`);
		}

		if (this.attributes.length) {
			if (usesSpread) {
				const levels = block.getUniqueName(`${this.var}_spread_levels`);

				const initialProps = [];
				const changes = [];

				this.attributes.forEach(attr => {
					const { name, dependencies } = attr;

					const condition = dependencies.size > 0
						? [...dependencies].map(d => `changed.${d}`).join(' || ')
						: null;

					if (attr.isSpread) {
						const value = attr.expression.snippet;
						initialProps.push(value);

						changes.push(condition ? `${condition} && ${value}` : value);
					} else {
						const obj = `{ ${quoteIfNecessary(name)}: ${attr.getValue()} }`;
						initialProps.push(obj);

						changes.push(condition ? `${condition} && ${obj}` : obj);
					}
				});

				block.addVariable(levels);

				statements.push(deindent`
					${levels} = [
						${initialProps.join(',\n')}
					];

					for (var #i = 0; #i < ${levels}.length; #i += 1) {
						${name_initial_data} = @assign(${name_initial_data}, ${levels}[#i]);
					}
				`);

				updates.push(deindent`
					var ${name_changes} = @getSpreadUpdate(${levels}, [
						${changes.join(',\n')}
					]);
				`);
			} else {
				this.attributes
					.filter((attribute: Attribute) => attribute.isDynamic)
					.forEach((attribute: Attribute) => {
						if (attribute.dependencies.size > 0) {
							updates.push(deindent`
								if (${[...attribute.dependencies]
									.map(dependency => `changed.${dependency}`)
									.join(' || ')}) ${name_changes}.${attribute.name} = ${attribute.getValue()};
							`);
						}

						else {
							// TODO this is an odd situation to encounter – I *think* it should only happen with
							// each block indices, in which case it may be possible to optimise this
							updates.push(`${name_chang
...[9856 characters omitted]...
conditions.reverse().join('&&')}) {
					tmp = ${expression}.data();
					if ('${name}' in tmp) {
						ctx.${binding.name} = tmp.${name};
						settled = false;
					}
				}
			`);
		});

		let open = `\${${expression}._render(__result, ${props}`;

		const options = [];
		options.push(`store: options.store`);

		if (this.children.length) {
			const appendTarget: AppendTarget = {
				slots: { default: '' },
				slotStack: ['default']
			};

			this.compiler.target.appendTargets.push(appendTarget);

			this.children.forEach((child: Node) => {
				child.ssr();
			});

			const slotted = Object.keys(appendTarget.slots)
				.map(name => `${name}: () => \`${appendTarget.slots[name]}\``)
				.join(', ');

			options.push(`slotted: { ${slotted} }`);

			this.compiler.target.appendTargets.pop();
		}

		if (options.length) {
			open += `, { ${options.join(', ')} }`;
		}

		this.compiler.target.append(open);
		this.compiler.target.append(')}');
	}
}

function isComputed(node: Node) {
	while (node.type === 'MemberExpression') {
		if (node.computed) return true;
		node = node.object;
	}

	return false;
}
function noop() {}

function assign(tar, src) {
	for (var k in src) tar[k] = src[k];
	return tar;
}

function insertNode(node, target, anchor) {
	target.insertBefore(node, anchor);
}

function detachNode(node) {
	node.parentNode.removeChild(node);
}

function createElement(name) {
	return document.createElement(name);
}

function blankObject() {
	return Object.create(null);
}

function destroy(detach) {
	this.destroy = noop;
	this.fire('destroy');
	this.set = noop;

	if (detach !== false) this._fragment.u();
	this._fragment.d();
	this._fragment = null;
	this._state = {};
}

function _differs(a, b) {
	return a != a ? b == b : a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

function fire(eventName, data) {
	var handlers =
		eventName in this._handlers && this._handlers[eventName].slice();
	if (!handlers) return;

	for (var i = 0; i < handlers.length; i += 1) {
		var handler = handlers[i];

		if (!handler.__calling) {
			handler.__calling = true;
			handler.call(this, data);
			handler.__calling = false;
		}
	}
}

function get() {
	return this._state;
}

function init(component, options) {
	component._handlers = blankObject();
	component._bind = options._bind;

	component.options = options;
	component.root = options.root || component;
	component.store = component.root.store || options.store;
}

function on(eventName, handler) {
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
		if (this._differs(newState[key], oldState[key])) changed[key] = dirty = true;
	}
	if (!dirty) return;

	this._state = assign(assign({}, oldState), newState);
	this._recompute(changed, this._state);
	if (this._bind) this._bind(changed, this._state);

	if (this._fragment) {
		this.fire("state", { changed: changed, current: this._state, previous: oldState });
		this._fragment.p(changed, this._state);
		this.fire("update", { changed: changed, current: this._state, previous: oldState });
	}
}

function callAll(fns) {
	while (fns && fns.length) fns.shift()();
}

function _mount(target, anchor) {
	this._fragment[this._fragment.i ? 'i' : 'm'](target, anchor || null);
}

function _unmount() {
	if (this._fragment) this._fragment.u();
}

var proto = {
	destroy,
	get,
	fire,
	on,
	set,
	_recompute: noop,
	_set,
	_mount,
	_unmount,
	_differs
};

/* generated by Svelte vX.Y.Z */

function foo( node, callback ) {
	// code goes here
}
var methods = {
	foo ( bar ) {
		console.log( bar );
	}
};

function create_main_fragment(component, ctx) {
	var button, foo_handler;

	return {
		c: function create() {
			button = createElement("button");
			button.textContent = "foo";
			this.h();
		},

		h: function hydrate() {
			foo_handler = foo.call(component, button, function(event) {
				component.foo( ctx.bar );
			});
		},

		m: function mount(target, anchor) {
			insertNode(button, target, anchor);
		},

		p: function update(changed, _ctx) {
			ctx = _ctx;

		},

		u: function unmount() {
			detachNode(button);
		},

		d: function destroy$$1() {
			foo_handler.destroy();
		}
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this, this._state);

	if (options.target) {
		this._fragment.c();
		this._mount(options.target, options.anchor);
	}
}

assign(SvelteComponent.prototype, proto);
assign(SvelteComponent.prototype, methods);

export default SvelteComponent;
/* generated by Svelte vX.Y.Z */
import { assign, createElement, detachNode, init, insertNode, proto } from "svelte/shared.js";

function foo( node, callback ) {
	// code goes here
};

var methods = {
	foo ( bar ) {
		console.log( bar );
	}
};

function create_main_fragment(component, ctx) {
	var button, foo_handler;

	return {
		c: function create() {
			button = createElement("button");
			button.textContent = "foo";
			this.h();
		},

		h: function hydrate() {
			foo_handler = foo.call(component, button, function(event) {
				component.foo( ctx.bar );
			});
		},

		m: function mount(target, anchor) {
			insertNode(button, target, anchor);
		},

		p: function update(changed, _ctx) {
			ctx = _ctx;

		},

		u: function unmount() {
			detachNode(button);
		},

		d: function destroy() {
			foo_handler.destroy();
		}
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this, this._state);

	if (options.target) {
		this._fragment.c();
		this._mount(options.target, options.anchor);
	}
}

assign(SvelteComponent.prototype, proto);
assign(SvelteComponent.prototype, methods);
export default SvelteComponent;<button on:foo='foo( bar )'>foo</button>

<script>
	export default {
		methods: {
			foo ( bar ) {
				console.log( bar );
			}
		},
		events: {
			foo ( node, callback ) {
				// code goes here
			}
		}
	};
</script>export default {
	html: `<p>escaped: false</p>`,

	test(assert, component, target, window) {
		const event = new window.KeyboardEvent('keydown', {
			which: 27
		});

		window.dispatchEvent(event);

		assert.htmlEqual(target.innerHTML, `
			<p>escaped: true</p>
		`);
	},
};
<svelte:window on:esc="set({ escaped: true })" />

<p>escaped: {escaped}</p>

<script>
	export default {
		data() {
			return { escaped: false };
		},

		events: {
			esc(node, callback) {
				function onKeyDown(event) {
					if (event.which === 27) callback(event);
				}
				node.addEventListener('keydown', onKeyDown);
				return {
					destroy() {
						node.removeEventListener('keydown', onKeyDown);
					}
				};
			}
		}
	};
</script>export default {
	test ( assert, component, target, window ) {
		// Click events don't focus elements in JSDOM – obviously they would
		// in real browsers. More realistically, you'd use this for e.g.
		// this.select(), but that's harder to test than this.focus()

		const wont = target.querySelector( '.wont-focus' );
		const will = target.querySelector( '.will-focus' );

		wont.dispatchEvent( new window.MouseEvent( 'click' ) );
		assert.equal( window.document.activeElement, window.document.body );

		will.dispatchEvent( new window.MouseEvent( 'click' ) );
		assert.equal( window.document.activeElement, will );
	}
};
<input class='wont-focus'>
<input class='will-focus' on:click='this.focus()'>
export default {
	html: `<div>undefinedxundefined</div>`,

	skip: true, // some weird stuff happening with JSDOM 11
	// skip: /^v4/.test( process.version ), // node 4 apparently does some dumb stuff
	'skip-ssr': true, // there's some kind of weird bug with this test... it compiles with the wrong require.extensions hook for some bizarre reason

	test ( assert, component, target, window ) {
		const event = new window.Event( 'resize' );

		// JSDOM executes window event listeners with `global` rather than
		// `window` (bug?) so we need to do this
		Object.defineProperties( global, {
			innerWidth: {
				value: 567,
				configurable: true
			},
			innerHeight: {
				value: 456,
				configurable: true
			}
		});

		window.dispatchEvent( event );

		assert.htmlEqual( target.innerHTML, `
			<div>567x456</div>
		`);
	}
};<svelte:window on:resize='set({ width: this.innerWidth, height: this.innerHeight })'/>

<div>{width}x{height}</div><input on:input='$setName(this.value)'>import { Store } from '../../../../store.js';

class MyStore extends Store {
	setName(name) {
		this.set({ name });
	}
}

const store = new MyStore({
	name: 'world'
});

export default {
	store,

	html: `
		<h1>Hello world!</h1>
		<input>
	`,

	test(assert, component, target, window) {
		const input = target.querySelector('input');
		const event = new window.Event('input');

		input.value = 'everybody';
		input.dispatchEvent(event);

		assert.equal(store.get().name, 'everybody');
		assert.htmlEqual(target.innerHTML, `
			<h1>Hello everybody!</h1>
			<input>
		`);
	}
};<h1>Hello {$name}!</h1>
<NameInput/>

<script>
	import NameInput from './NameInput.html';

	export default {
		components: { NameInput }
	};
</script>test/test.jsshared.js

compiler:
svelte.js
svelte.js.map
c3c7970d Sat Apr 28 14:13:59 2018 -0400 minor fixes
86d3476b Sat Apr 28 13:41:30 2018 -0400 minor fixes, update various tests
f8b076b2 Sun Apr 22 10:58:53 2018 -0400 set state to blank object on destroy, not null - fixes #1354
df4e3678 Sun Apr 15 19:17:11 2018 -0400 update snapshot tests
daa2635c Sun Apr 15 18:27:38 2018 -0400 update snapshot tests

~~~

#### 6. bash

~~~
cd /testbed; grep -n "addEventHandlers\|handler" src/compile/nodes/Element.ts src/compile/nodes/Component.ts; sed -n 640,735p src/compile/nodes/Element.ts; grep -n "this.handlers.forEach" -A35 src/compile/nodes/Component.ts; cat src/utils/validCalleeObjects.ts src/utils/flattenReference.ts src/validate/html/validateEventHandler.ts; cat src/compile/nodes/shared/Node.ts; grep -rn "overwriteThis\|thisReferences" src
~~~

**Result 6**

~~~
exit code 0, 0.3s
src/compile/nodes/Element.ts:31:	handlers: EventHandler[];
src/compile/nodes/Element.ts:52:		this.handlers = [];
src/compile/nodes/Element.ts:106:					this.handlers.push(new EventHandler(compiler, this, scope, node));
src/compile/nodes/Element.ts:177:		this.handlers.forEach(handler => {
src/compile/nodes/Element.ts:179:			block.addDependencies(handler.dependencies);
src/compile/nodes/Element.ts:325:			this.handlers.some(handler => handler.shouldHoist)
src/compile/nodes/Element.ts:329:			this.handlers.some(handler => handler.usesComponent)
src/compile/nodes/Element.ts:334:			this.handlers.some(handler => handler.usesContext)
src/compile/nodes/Element.ts:363:		this.addEventHandlers(block);
src/compile/nodes/Element.ts:434:			const handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);
src/compile/nodes/Element.ts:449:			const usesContext = group.bindings.some(binding => binding.handler.usesContext);
src/compile/nodes/Element.ts:450:			const usesState = group.bindings.some(binding => binding.handler.usesState);
src/compile/nodes/Element.ts:451:			const usesStore = group.bindings.some(binding => binding.handler.usesStore);
src/compile/nodes/Element.ts:452:			const mutations = group.bindings.map(binding => binding.handler.mutation).filter(Boolean).join('\n');
src/compile/nodes/Element.ts:457:				binding.handler.props.forEach(prop => {
src/compile/nodes/Element.ts:461:				binding.handler.storeProps.forEach(prop => {
src/compile/nodes/Element.ts:476:				function ${handler}() {
src/compile/nodes/Element.ts:480:							if (!${this.var}.paused) ${animation_frame} = requestAnimationFrame(${handler});`
src/compile/nodes/Element.ts:493:					`@addListener(${this.var}, "${name}", ${handler});`
src/compile/nodes/Element.ts:497:					`@removeListener(${this.var}, "${name}", ${handler});`
src/compile/nodes/Element.ts:509:					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`
src/compile/nodes/Element.ts:578:	addEventHandlers(block: Block) {
src/compile/nodes/Element.ts:581:		this.handlers.forEach(handler => {
src/compile/nodes/Element.ts:582:			const isCustomEvent = compiler.events.has(handler.name);
src/compile/nodes/Element.ts:584:			if (handler.callee) {
src/compile/nodes/Element.ts:585:				handler.render(this.compiler, block, handler.shouldHoist);
src/compile/nodes/Element.ts:588:			const target = handler.shouldHoist ? 'this' : this.var;
src/compile/nodes/Element.ts:590:			// get a name for the event handler that is globally unique
src/compile/nodes/Element.ts:592:			const handlerName = (handler.shouldHoist ? compiler : block).getUniqueName(
src/compile/nodes/Element.ts:593:				`${handler.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_handler`
src/compile/nodes/Element.ts:598:			// create the handler body
src/compile/nodes/Element.ts:599:			const handlerBody = deindent`
src/compile/nodes/Element.ts:600:				${handler.shouldHoist && (
src/compile/nodes/Element.ts:601:					handler.usesComponent || handler.usesContext
src/compile/nodes/Element.ts:602:						? `const { ${[handler.usesComponent && 'component', handler.usesContext && 'ctx'].filter(Boolean).join(', ')} } = ${target}._svelte;`
src/compile/nodes/Element.ts:606:				${handler.snippet ?
src/compile/nodes/Element.ts:607:					handler.snippet :
src/compile/nodes/Element.ts:608:					`${component}.fire("${handler.name}", event);`}
src/compile/nodes/Element.ts:612:				block.addVariable(handlerName);
src/compile/nodes/Element.ts:615:					${handlerName} = %events-${handler.name}.call(${component}, ${this.var}, function(event) {
src/compile/nodes/Element.ts:616:						${handlerBody}
src/compile/nodes/Element.ts:621:					${handlerName}.destroy();
src/compile/nodes/Element.ts:624:				const handlerFunction = deindent`
src/compile/nodes/Element.ts:625:					function ${handlerName}(event) {
src/compile/nodes/Element.ts:626:						${handlerBody}
src/compile/nodes/Element.ts:630:				if (handler.shouldHoist) {
src/compile/nodes/Element.ts:631:					compiler.target.blocks.push(handlerFunction);
src/compile/nodes/Element.ts:633:					block.builders.init.addBlock(handlerFunction);
src/compile/nodes/Element.ts:637:					`@addListener(${this.var}, "${handler.name}", ${handlerName});`
src/compile/nodes/Element.ts:641:					`@removeListener(${this.var}, "${handler.name}", ${handlerName});`
src/compile/nodes/Component.ts:26:	handlers: EventHandler[];
src/compile/nodes/Component.ts:43:		this.handlers = [];
src/compile/nodes/Component.ts:57:					this.handlers.push(new EventHandler(compiler, this, scope, node));
src/compile/nodes/Component.ts:91:		this.handlers.forEach(handler => {
src/compile/nodes/Component.ts:92:			block.addDependencies(handler.dependencies);
src/compile/nodes/Component.ts:331:		this.handlers.forEach(handler => {
src/compile/nodes/Component.ts:332:			handler.var = block.getUniqueName(`${this.var}_${handler.name}`); // TODO this is hacky
src/compile/nodes/Component.ts:333:			handler.render(compiler, block, false); // TODO hoist when possible
src/compile/nodes/Component.ts:334:			if (handler.usesContext) block.maintainContext = true; // TODO is there a better place to put this?
src/compile/nodes/Component.ts:363:				${this.handlers.map(handler => deindent`
src/compile/nodes/Component.ts:364:					function ${handler.var}(event) {
src/compile/nodes/Component.ts:365:						${handler.snippet}
src/compile/nodes/Component.ts:368:					if (${name}) ${name}.on("${handler.name}", ${handler.var});
src/compile/nodes/Component.ts:402:						${this.handlers.map(handler => deindent`
src/compile/nodes/Component.ts:403:							${name}.on("${handler.name}", ${handler.var});
src/compile/nodes/Component.ts:444:				${this.handlers.map(handler => deindent`
src/compile/nodes/Component.ts:445:					${name}.on("${handler.name}", function(event) {
src/compile/nodes/Component.ts:446:						${handler.snippet || `#component.fire("${handler.name}", event);`}
				block.builders.destroy.addLine(
					`@removeListener(${this.var}, "${handler.name}", ${ha
...[1977 characters omitted]...
	});
					});
				`);
			}

			if (outro) {
				block.addVariable(outroName);
				const snippet = outro.expression
					? outro.expression.snippet
					: '{}';

				const fn = `%transitions-${outro.name}`;

				// TODO hide elements that have outro'd (unless they belong to a still-outroing
				// group) prior to their removal from the DOM
				block.builders.outro.addBlock(deindent`
					${outroName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, false, null);
					${outroName}.run(false, function() {
						#component.fire("outro.end", { node: ${this.var} });
						if (--#outros === 0) #outrocallback();
91:		this.handlers.forEach(handler => {
92-			block.addDependencies(handler.dependencies);
93-		});
94-
95-		this.var = block.getUniqueName(
96-			(
97-				this.name === 'svelte:self' ? this.compiler.name :
98-				this.name === 'svelte:component' ? 'switch_instance' :
99-				this.name
100-			).toLowerCase()
101-		);
102-
103-		if (this.children.length) {
104-			this._slots = new Set(['default']);
105-
106-			this.children.forEach(child => {
107-				child.init(block, stripWhitespace, nextSibling);
108-			});
109-		}
110-	}
111-
112-	build(
113-		block: Block,
114-		parentNode: string,
115-		parentNodes: string
116-	) {
117-		const { compiler } = this;
118-
119-		const name = this.var;
120-
121-		const componentInitProperties = [`root: #component.root`];
122-
123-		if (this.children.length > 0) {
124-			const slots = Array.from(this._slots).map(name => `${quoteIfNecessary(name)}: @createFragment()`);
125-			componentInitProperties.push(`slots: { ${slots.join(', ')} }`);
126-
--
331:		this.handlers.forEach(handler => {
332-			handler.var = block.getUniqueName(`${this.var}_${handler.name}`); // TODO this is hacky
333-			handler.render(compiler, block, false); // TODO hoist when possible
334-			if (handler.usesContext) block.maintainContext = true; // TODO is there a better place to put this?
335-		});
336-
337-		if (this.name === 'svelte:component') {
338-			const switch_value = block.getUniqueName('switch_value');
339-			const switch_props = block.getUniqueName('switch_props');
340-
341-			const { dependencies, snippet } = this.expression;
342-
343-			const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);
344-
345-			block.builders.init.addBlock(deindent`
346-				var ${switch_value} = ${snippet};
347-
348-				function ${switch_props}(ctx) {
349-					${(this.attributes.length || this.bindings.length) && deindent`
350-					var ${name_initial_data} = ${attributeObject};`}
351-					${statements}
352-					return {
353-						${componentInitProperties.join(',\n')}
354-					};
355-				}
356-
357-				if (${switch_value}) {
358-					var ${name} = new ${switch_value}(${switch_props}(ctx));
359-
360-					${beforecreate}
361-				}
362-
363-				${this.handlers.map(handler => deindent`
364-					function ${handler.var}(event) {
365-						${handler.snippet}
366-					}
const validCalleeObjects = new Set(['this', 'event', 'console']);

export default validCalleeObjects;import { Node } from '../interfaces';

export default function flattenReference(node: Node) {
	if (node.type === 'Expression') throw new Error('bad');
	const parts = [];
	const propEnd = node.end;

	while (node.type === 'MemberExpression') {
		if (node.computed) return null;
		parts.unshift(node.property.name);

		node = node.object;
	}

	const propStart = node.end;
	const name = node.type === 'Identifier'
		? node.name
		: node.type === 'ThisExpression' ? 'this' : null;

	if (!name) return null;

	parts.unshift(name);
	return { name, parts, keypath: `${name}[✂${propStart}-${propEnd}✂]` };
}
import flattenReference from '../../utils/flattenReference';
import list from '../../utils/list';
import validate, { Validator } from '../index';
import validCalleeObjects from '../../utils/validCalleeObjects';
import { Node } from '../../interfaces';

const validBuiltins = new Set(['set', 'fire', 'destroy']);

export default function validateEventHandlerCallee(
	validator: Validator,
	attribute: Node,
	refCallees: Node[]
) {
	if (!attribute.expression) return;

	const { callee, type } = attribute.expression;

	if (type !== 'CallExpression') {
		validator.error(attribute.expression, {
			code: `invalid-event-handler`,
			message: `Expected a call expression`
		});
	}

	const { name } = flattenReference(callee);

	if (validCalleeObjects.has(name) || name === 'options') return;

	if (name === 'refs') {
		refCallees.push(callee);
		return;
	}

	if (
		(callee.type === 'Identifier' && validBuiltins.has(callee.name)) ||
		validator.methods.has(callee.name)
	) {
		return;
	}

	if (name[0] === '$') {
		// assume it's a store method
		return;
	}

	const validCallees = ['this.*', 'event.*', 'options.*', 'console.*'].concat(
		Array.from(validBuiltins),
		Array.from(validator.methods.keys())
	);

	let message = `'${validator.source.slice(callee.start, callee.end)}' is an invalid callee ` ;

	if (name === 'store') {
		message += `(did you mean '$${validator.source.slice(callee.start + 6, callee.end)}(...)'?)`;
	} else {
		message += `(should be one of ${list(validCallees)})`;

		if (callee.type === 'Identifier' && validator.helpers.has(callee.name)) {
			message += `. '${callee.name}' exists on 'helpers', did you put it in the wrong place?`;
		}
	}

	validator.warn(attribute.expression, {
		code: `invalid-callee`,
		message
	});
}
import Compiler from './../../Compiler';
import Block from '../../dom/Block';
import { trimStart, trimEnd } from '../../../utils/trim';

export default class Node {
	readonly start: number;
	readonly end: number;
	readonly compiler: Compiler;
	readonly parent: Node;
	readonly type: string;

	prev?: Node;
	next?: Node;

	canUseInnerHTML: boolean;
	var: string;

	constructor(compiler: Compiler, parent, scope, info: any) {
		this.start = info.start;
		this.end = info.end;
		this.type = info.type;

		// this makes properties non-enumerable, which makes logging
		// bearable. might have a performance cost. TODO remove in prod?
		Object.defineProperties(this, {
			compiler: {
				value: compiler
			},
			parent: {
				value: parent
			}
		});
	}

	cannotUseInnerHTML() {
		if (this.canUseInnerHTML !== false) {
			this.canUseInnerHTML = false;
			if (this.parent) this.parent.cannotUseInnerHTML();
		}
	}

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		// implemented by subclasses
	}

	initChildren(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		// glue text nodes together
		const cleaned: Node[] = [];
		let lastChild: Node;

		let windowComponent;

		this.children.forEach((child: Node) => {
			if (child.type === 'Comment') return;

			// special case — this is an easy way to remove whitespace surrounding
			// <svelte:window/>. lil hacky but it works
			if (child.type === 'Window') {
				windowComponent = child;
				return;
			}

			if (child.type === 'Text' && lastChild && lastChild.type === 'Text') {
				lastChild.data += child.data;
				lastChild.end = child.end;
			} else {
				if (child.type === 'Text' && stripWhitespace && cleaned.length === 0) {
					child.data = trimStart(child.data);
					if (child.data) cleaned.push(child);
				} else {
					cleaned.push(child);
				}
			}

			lastChild = child;
		});

		lastChild = null;

		cleaned.forEach((child: Node, i: number) => {
			child.canUseInnerHTML = !this.compiler.options.hydratable;

			child.init(block, stripWhitespace, cleaned[i + 1] || nextSibling);

			if (child.shouldSkip) return;

			if (lastChild) lastChild.next = child;
			child.prev = lastChild;

			lastChild = child;
		});

		// We want to remove trailing whitespace inside an element/component/block,
		// *unless* there is no whitespace between this node and its next sibling
		if (stripWhitespace && lastChild && lastChild.type === 'Text') {
			const shouldTrim = (
				nextSibling ?  (nextSibling.type === 'Text' && /^\s/.test(nextSibling.data)) : !this.hasAncestor('EachBlock')
			);

			if (shouldTrim) {
				lastChild.data = trimEnd(lastChild.data);
				if (!lastChild.data) {
					cleaned.pop();
					lastChild = cleaned[cleaned.length - 1];
					lastChild.next = null;
				}
			}
		}

		this.children = cleaned;
		if (windowComponent) cleaned.unshift(windowComponent);
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		// implemented by subclasses
	}

	isDomNode() {
		return this.type === 'Element' || this.type === 'Text' || this.type === 'MustacheTag';
	}

	hasAncestor(type: string) {
		return this.parent ?
			this.parent.type === type || this.parent.hasAncestor(type) :
			false;
	}

	findNearest(selector: RegExp) {
		if (selector.test(this.type)) return this;
		if (this.parent) return this.parent.findNearest(selector);
	}

	getOrCreateAnchor(block: Block, parentNode: string, parentNodes: string) {
		// TODO use this in EachBlock and IfBlock — tricky because
		// children need to be created first
		const needsAnchor = this.next ? !this.next.isDomNode() : !parentNode || !this.parent.isDomNode();
		const anchor = needsAnchor
			? block.getUniqueName(`${this.var}_anchor`)
			: (this.next && this.next.var) || 'null';

		if (needsAnchor) {
			block.addElement(
				anchor,
				`@createComment()`,
				parentNodes && `@createComment()`,
				parentNode
			);
		}

		return anchor;
	}

	getUpdateMountNode(anchor: string) {
		return this.parent.isDomNode() ? this.parent.var : `${anchor}.parentNode`;
	}

	remount(name: string) {
		return `${this.var}.m(${name}._slotted.default, null);`;
	}
}src/compile/nodes/EventHandler.ts:81:			arg.overwriteThis(this.parent.var);
src/compile/nodes/shared/Expression.ts:65:	thisReferences: Array<{ start: number, end: number }>;
src/compile/nodes/shared/Expression.ts:76:		this.thisReferences = [];
src/compile/nodes/shared/Expression.ts:106:					expression.thisReferences.push(node);
src/compile/nodes/shared/Expression.ts:166:	overwriteThis(name) {
src/compile/nodes/shared/Expression.ts:167:		this.thisReferences.forEach(ref => {

~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; cat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconst ev=`<script>export default {components:{W:'./W.html'},events:{enter(node,cb){}},methods:{foo(){}}}</script>`;\nfor (const t of [`<input on:enter='this.blur()'>`,`<input on:enter='this.a.blur(this.value, x)'>`,`{#each xs as x}<input on:enter='this.blur()'>{/each}`,`{#each xs as x}<input on:click='foo(this.value, x)'>{/each}`,`{#each xs as x}<input on:click='foo(this.value)'>{/each}`,`<svelte:window on:enter='this.scrollTo(0,0)'/>`,`<svelte:window on:enter='foo(this.innerWidth)'/>`,`<svelte:window on:resize='foo(this.innerWidth)'/>`,`<svelte:window on:resize='this.scrollTo(this.x,0)'/>`,`<W on:bar='foo(this.x)'/>`,`<W on:bar='this.destroy()'/>`,`<svelte:component this={W} on:bar='this.destroy(this.x)'/>`,`<input on:click='foo(function(){return this.x})'>`,`<input on:click='this.foo(() => this.x)'>`]) {\n console.log('=====',t);\n try{const c=s.compile(t+ev,{shared:true,format:'es'}).js.code; console.log(c.slice(c.indexOf('function create_main'),c.indexOf('function SvelteComponent')).split('\\n').filter((l,i,a)=>/this\\.|undefined|null|event|foo|blur|scroll|handler/.test(l)&&!/this.h\\(/.test(l)).join('\\n'))}catch(e){console.log(e.message)}\n}\nE\nnpm run build 2>&1 | tail -5; node /tmp/t.js",
 "timeout_s": 200
}
~~~

**Result 7**

~~~
exit code 0, 9.3s
src/shared/index.js → shared.js...
created shared.js in 31ms

store.js → store.umd.js...
created store.umd.js in 192ms
===== <input on:enter='this.blur()'>
(1:66) – The 'W' component is unused
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				this.blur();
			enter_handler.destroy();
===== <input on:enter='this.a.blur(this.value, x)'>
(1:81) – The 'W' component is unused
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				this.a.blur(input.value, ctx.x);
			enter_handler.destroy();
===== {#each xs as x}<input on:enter='this.blur()'>{/each}
(1:88) – The 'W' component is unused
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				this.blur();
			enter_handler.destroy();
===== {#each xs as x}<input on:click='foo(this.value, x)'>{/each}
(1:95) – The 'W' component is unused
(1:117) – The 'enter' event definition is unused
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
function click_handler(event) {
	const { component, ctx } = this._svelte;
	component.foo(input.value, ctx.x);
===== {#each xs as x}<input on:click='foo(this.value)'>{/each}
(1:92) – The 'W' component is unused
(1:114) – The 'enter' event definition is unused
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
function click_handler(event) {
	const { component } = this._svelte;
	component.foo(input.value);
===== <svelte:window on:enter='this.scrollTo(0,0)'/>
(1:82) – The 'W' component is unused
			onwindowenter = enter.call(component, window, function(event) {
				this.scrollTo(0,0);;
===== <svelte:window on:enter='foo(this.innerWidth)'/>
(1:84) – The 'W' component is unused
replacement content must be a string
===== <svelte:window on:resize='foo(this.innerWidth)'/>
(1:85) – The 'W' component is unused
(1:107) – The 'enter' event definition is unused
replacement content must be a string
===== <svelte:window on:resize='this.scrollTo(this.x,0)'/>
(1:88) – The 'W' component is unused
(1:110) – The 'enter' event definition is unused
replacement content must be a string
===== <W on:bar='foo(this.x)'/>
(1:83) – The 'enter' event definition is unused
	w.on("bar", function(event) {
		component.foo(w.x);
===== <W on:bar='this.destroy()'/>
(1:86) – The 'enter' event definition is unused
	w.on("bar", function(event) {
		this.destroy();
===== <svelte:component this={W} on:bar='this.destroy(this.x)'/>
(1:94) – The 'W' component is unused
(1:116) – The 'enter' event definition is unused
	function switch_instance_bar(event) {
		this.destroy(switch_instance.x);
===== <input on:click='foo(function(){return this.x})'>
(1:85) – The 'W' component is unused
(1:107) – The 'enter' event definition is unused
	function click_handler(event) {
		component.foo(function(){return input.x});
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
===== <input on:click='this.foo(() => this.x)'>
(1:77) – The 'W' component is unused
(1:99) – The 'enter' event definition is unused
	function click_handler(event) {
		this.foo(() => input.x);
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);

~~~

**Solver note**

~~~
The callee's `this` is never rewritten, which breaks the issue's case, and the existing `this` rewriting in arguments also fails for siblings. I'm writing the tests first.


~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-custom-this/_config.js",
 "content": "export default {\n\thtml: `<input>`,\n\n\ttest(assert, component, target, window) {\n\t\tconst input = target.querySelector('input');\n\n\t\tinput.focus();\n\t\tassert.equal(window.document.activeElement, input);\n\n\t\tinput.dispatchEvent(new window.KeyboardEvent('keydown', {\n\t\t\twhich: 13\n\t\t}));\n\n\t\tassert.equal(window.document.activeElement, window.document.body);\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/event-handler-custom-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-custom-this/main.html",
 "content": "<input on:enter='this.blur()'>\n\n<script>\n\texport default {\n\t\tevents: {\n\t\t\tenter(node, callback) {\n\t\t\t\tfunction handleKeydown(event) {\n\t\t\t\t\tif (event.which === 13) callback();\n\t\t\t\t}\n\n\t\t\t\tnode.addEventListener('keydown', handleKeydown);\n\n\t\t\t\treturn {\n\t\t\t\t\tdestroy() {\n\t\t\t\t\t\tnode.removeEventListener('keydown', handleKeydown);\n\t\t\t\t\t}\n\t\t\t\t};\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/event-handler-custom-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-custom-each-this/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<button>foo</button>\n\t\t<button>bar</button>\n\t\t<button>baz</button>\n\t`,\n\n\ttest(assert, component, target, window) {\n\t\tconst buttons = target.querySelectorAll('button');\n\n\t\tbuttons[1].dispatchEvent(new window.MouseEvent('click'));\n\n\t\t// nested member callee, with both `this` and context in the arguments\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<button>foo</button>\n\t\t\t<button class=\"BUTTON-bar\">bar</button>\n\t\t\t<button>baz</button>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/event-handler-custom-each-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-custom-each-this/main.html",
 "content": "{#each items as item}\n\t<button on:tap='this.classList.add(this.nodeName + \"-\" + item)'>{item}</button>\n{/each}\n\n<script>\n\texport default {\n\t\tdata: () => ({\n\t\t\titems: ['foo', 'bar', 'baz']\n\t\t}),\n\n\t\tevents: {\n\t\t\ttap(node, callback) {\n\t\t\t\tfunction clickHandler() {\n\t\t\t\t\tcallback();\n\t\t\t\t}\n\n\t\t\t\tnode.addEventListener('click', clickHandler, false);\n\n\t\t\t\treturn {\n\t\t\t\t\tdestroy() {\n\t\t\t\t\t\tnode.removeEventListener('click', clickHandler, false);\n\t\t\t\t\t}\n\t\t\t\t};\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/event-handler-custom-each-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-each-this/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<button>foo</button>\n\t\t<button>bar</button>\n\t\t<button>baz</button>\n\t\t<p>clicked: </p>\n\t`,\n\n\ttest(assert, component, target, window) {\n\t\tconst buttons = target.querySelectorAll('button');\n\n\t\tbuttons[1].dispatchEvent(new window.MouseEvent('click'));\n\n\t\tassert.equal(component.get().clicked, 'bar');\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<button>foo</button>\n\t\t\t<button>bar</button>\n\t\t\t<button>baz</button>\n\t\t\t<p>clicked: bar</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/event-handler-each-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/event-handler-each-this/main.html",
 "content": "{#each items as item}\n\t<button on:click='set({ clicked: this.textContent })'>{item}</button>\n{/each}\n\n<p>clicked: {clicked}</p>\n\n<script>\n\texport default {\n\t\tdata: () => ({\n\t\t\tclicked: '',\n\t\t\titems: ['foo', 'bar', 'baz']\n\t\t})\n\t};\n</script>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/event-handler-each-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/window-event-custom-this/_config.js",
 "content": "export default {\n\thtml: `<p>name: </p>`,\n\n\ttest(assert, component, target, window) {\n\t\tconst calls = [];\n\t\twindow.name = 'the window';\n\t\twindow.record = name => calls.push(name);\n\n\t\twindow.dispatchEvent(new window.KeyboardEvent('keydown', { which: 27 }));\n\t\tassert.htmlEqual(target.innerHTML, `<p>name: the window</p>`);\n\n\t\twindow.dispatchEvent(new window.KeyboardEvent('keydown', { which: 13 }));\n\t\tassert.deepEqual(calls, ['the window']);\n\t}\n};\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/window-event-custom-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/window-event-custom-this/main.html",
 "content": "<svelte:window on:esc='set({ name: this.name })' on:enter='this.record(this.name)'/>\n\n<p>name: {name}</p>\n\n<script>\n\tfunction key(which) {\n\t\treturn function(node, callback) {\n\t\t\tfunction onKeyDown(event) {\n\t\t\t\tif (event.which === which) callback();\n\t\t\t}\n\n\t\t\tnode.addEventListener('keydown', onKeyDown);\n\n\t\t\treturn {\n\t\t\t\tdestroy() {\n\t\t\t\t\tnode.removeEventListener('keydown', onKeyDown);\n\t\t\t\t}\n\t\t\t};\n\t\t};\n\t}\n\n\texport default {\n\t\tdata: () => ({ name: '' }),\n\n\t\tevents: {\n\t\t\tesc: key(27),\n\t\t\tenter: key(13)\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/window-event-custom-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/runtime/samples/window-event-this/_config.js",
 "content": "export default {\n\thtml: `<p>false</p>`,\n\n\ttest(assert, component, target, window) {\n\t\t// JSDOM may execute window event listeners with `global`\n\t\t// rather than `window`, so mark both\n\t\twindow.isTheWindow = global.isTheWindow = true;\n\n\t\twindow.dispatchEvent(new window.Event('resize'));\n\t\tdelete global.isTheWindow;\n\n\t\tassert.htmlEqual(target.innerHTML, `<p>true</p>`);\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/runtime/samples/window-event-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/runtime/samples/window-event-this/main.html",
 "content": "<svelte:window on:resize='set({ matches: this.isTheWindow })'/>\n\n<p>{matches}</p>\n\n<script>\n\texport default {\n\t\tdata: () => ({ matches: false })\n\t};\n</script>\n"
}
~~~

**Result 17**

~~~
Created /testbed/test/runtime/samples/window-event-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-events-this/_config.js",
 "content": "export default {\n\thtml: `<p>0</p><p></p>`,\n\n\ttest(assert, component, target) {\n\t\tconst { widget } = component.refs;\n\n\t\t// `this` is the child component, in the callee and in the arguments\n\t\twidget.fire('foo');\n\t\tassert.htmlEqual(target.innerHTML, `<p>1</p><p></p>`);\n\n\t\twidget.fire('bar');\n\t\tassert.htmlEqual(target.innerHTML, `<p>1</p><p>widget</p>`);\n\t}\n};\n"
}
~~~

**Result 18**

~~~
Created /testbed/test/runtime/samples/component-events-this/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-events-this/main.html",
 "content": "<Widget ref:widget on:foo='this.increment()' on:bar='set({ name: this.get().name })'/>\n<p>{name}</p>\n\n<script>\n\timport Widget from './Widget.html';\n\n\texport default {\n\t\tdata: () => ({ name: '' }),\n\t\tcomponents: { Widget }\n\t};\n</script>\n"
}
~~~

**Result 19**

~~~
Created /testbed/test/runtime/samples/component-events-this/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-events-this/Widget.html",
 "content": "<p>{count}</p>\n\n<script>\n\texport default {\n\t\tdata: () => ({ count: 0, name: 'widget' }),\n\n\t\tmethods: {\n\t\t\tincrement() {\n\t\t\t\tthis.set({ count: this.get().count + 1 });\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 20**

~~~
Created /testbed/test/runtime/samples/component-events-this/Widget.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"this\" 2>&1 | grep -vE \"^\\s+at \" | grep -E \"✓|passing|failing|pending|[0-9]+\\) |Error|- \" | head -80; cat mocha.opts; git status --short",
 "timeout_s": 200
}
~~~

**Result 21**

~~~
exit code 0, 4.8s
    ✓ action-this (shared helpers) (77ms)
    ✓ action-this (shared helpers, hydration)
    ✓ action-this (inline helpers) (59ms)
    ✓ component-events-this (shared helpers)
    ✓ component-events-this (shared helpers, hydration)
    ✓ component-events-this (inline helpers)
   33:     for (var i$ = 0; i$ < each_value$.length; i$ += 1) {
   43:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
   51:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
   62:                 for (var i$ = 0; i$ < each_value$.length; i$ += 1) {
   78:                 for (; i$ < each$_blocks$.length; i$ += 1) {
   87:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
  100: // (1:0) {#each items as item}
    1) event-handler-custom-each-this (shared helpers)
    2) event-handler-custom-each-this (shared helpers, hydration)
    3) event-handler-custom-each-this (inline helpers)
    8:         if (event.which === 13) callback();
    4) event-handler-custom-this (shared helpers)
    5) event-handler-custom-this (shared helpers, hydration)
    6) event-handler-custom-this (inline helpers)
   20:     for (var i$ = 0; i$ < each_value$.length; i$ += 1) {
   30:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
   41:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
   55:                 for (var i$ = 0; i$ < each_value$.length; i$ += 1) {
   71:                 for (; i$ < each$_blocks$.length; i$ += 1) {
   84:             for (var i$ = 0; i$ < each$_blocks$.length; i$ += 1) {
   98: // (1:0) {#each items as item}
    7) event-handler-each-this (shared helpers)
    8) event-handler-each-this (shared helpers, hydration)
    9) event-handler-each-this (inline helpers)
    ✓ event-handler-this-methods (shared helpers)
    ✓ event-handler-this-methods (shared helpers, hydration)
    ✓ event-handler-this-methods (inline helpers) (42ms)
    10) window-event-custom-this (shared helpers)
    11) window-event-custom-this (shared helpers, hydration)
    12) window-event-custom-this (inline helpers)
    13) window-event-this (shared helpers)
    14) window-event-this (shared helpers, hydration)
    15) window-event-this (inline helpers)
    ✓ action-this
    ✓ component-events-this
    ✓ event-handler-custom-each-this
    ✓ event-handler-custom-this
    ✓ event-handler-each-this
    ✓ event-handler-this-methods
    ✓ window-event-custom-this
    ✓ window-event-this
    ✓ computed-purity-check-no-this
    ✓ computed-purity-check-this-get
    ✓ helper-purity-check-no-this
    ✓ helper-purity-check-this-get
    ✓ method-arrow-no-this
    ✓ method-arrow-this
    ✓ oncreate-arrow-no-this
    ✓ oncreate-arrow-this
    ✓ ondestroy-arrow-no-this
    ✓ ondestroy-arrow-this
    ✓ onstate-arrow-no-this
    ✓ onstate-arrow-this
    ✓ onupdate-arrow-no-this
    ✓ onupdate-arrow-this
  31 passing (891ms)
  15 failing
  1) runtime event-handler-custom-each-this (shared helpers):
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
      + expected - actual
  2) runtime event-handler-custom-each-this (shared helpers, hydration):
     Error: skipping test, already failed
  3) runtime event-handler-custom-each-this (inline helpers):
     Error: skipping test, already failed
  4) runtime event-handler-custom-this (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: HTMLInputElement {} == HTMLBodyElement {}
  5) runtime event-handler-custom-this (shared helpers, hydration):
     Error: skipping test, already failed
  6) runtime event-handler-custom-this (inline helpers):
     Error: skipping test, already failed
  7) runtime event-handler-each-this (shared helpers):
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '' == 'bar'
      + expected - actual
  8) runtime event-handler-each-this (shared helpers, hydration):
test/test.js M package.json
 M yarn.lock
?? test/runtime/samples/component-events-this/
?? test/runtime/samples/event-handler-custom-each-this/
?? test/runtime/samples/event-handler-custom-this/
?? test/runtime/samples/event-handler-each-this/
?? test/runtime/samples/window-event-custom-this/
?? test/runtime/samples/window-event-this/

~~~

**Solver note**

~~~
The siblings fail as expected while the component case already passes, so I'm leaving native and component handlers alone and rewriting `this` only for custom event callbacks.


~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/compile/nodes/EventHandler.ts",
 "old": "\t\tthis.args.forEach(arg => {\n\t\t\targ.overwriteThis(this.parent.var);\n\t\t});\n\t}",
 "new": "\t\t// native listeners and component handlers are already called with the\n\t\t// correct `this`, but custom events can invoke their callback with any\n\t\t// context, so `this` has to be replaced with a reference to the target\n\t\tif (this.isCustomEvent) {\n\t\t\tconst target = this.parent.type === 'Window' ? 'window' : this.parent.var;\n\n\t\t\tif (this.callee.name === 'this') {\n\t\t\t\t// the callee is a (possibly nested) member of `this`,\n\t\t\t\t// so `this` is always the first thing in the expression\n\t\t\t\tcompiler.code.overwrite(\n\t\t\t\t\tthis.insertionPoint,\n\t\t\t\t\tthis.insertionPoint + 'this'.length,\n\t\t\t\t\ttarget,\n\t\t\t\t\t{ storeName: true }\n\t\t\t\t);\n\t\t\t}\n\n\t\t\tthis.args.forEach(arg => {\n\t\t\t\targ.overwriteThis(target);\n\t\t\t});\n\t\t}\n\t}"
}
~~~

**Result 22**

~~~
Edited /testbed/src/compile/nodes/EventHandler.ts (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; grep -n \"type\" src/compile/nodes/shared/mapChildren.ts | head; npm run build 2>&1 | tail -8; node /tmp/t.js | grep -v unused; npx mocha --opts mocha.opts 2>&1 | grep -E \"passing|failing|pending|^  +[0-9]+\\) \"; git stash list; git status --short",
 "timeout_s": 400
}
~~~

**Result 23**

~~~
exit code 0, 95.9s
16:function getConstructor(type): typeof Node {
17:	switch (type) {
31:		default: throw new Error(`Not implemented: ${type}`);
38:		const constructor = getConstructor(child.type);
src/ssr/register.js → ssr/register.js...
created ssr/register.js in 45ms

src/shared/index.js → shared.js...
created shared.js in 19ms

store.js → store.umd.js...
created store.umd.js in 129ms
(1:66) – The 'W' component is unused
(1:81) – The 'W' component is unused
(1:88) – The 'W' component is unused
(1:95) – The 'W' component is unused
(1:117) – The 'enter' event definition is unused
(1:92) – The 'W' component is unused
(1:114) – The 'enter' event definition is unused
(1:82) – The 'W' component is unused
(1:84) – The 'W' component is unused
(1:85) – The 'W' component is unused
(1:107) – The 'enter' event definition is unused
(1:88) – The 'W' component is unused
(1:110) – The 'enter' event definition is unused
(1:83) – The 'enter' event definition is unused
(1:86) – The 'enter' event definition is unused
(1:94) – The 'W' component is unused
(1:116) – The 'enter' event definition is unused
(1:85) – The 'W' component is unused
(1:107) – The 'enter' event definition is unused
(1:77) – The 'W' component is unused
(1:99) – The 'enter' event definition is unused
===== <input on:enter='this.blur()'>
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				input.blur();
			enter_handler.destroy();
===== <input on:enter='this.a.blur(this.value, x)'>
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				input.a.blur(input.value, ctx.x);
			enter_handler.destroy();
===== {#each xs as x}<input on:enter='this.blur()'>{/each}
	var input, enter_handler;
			enter_handler = enter.call(component, input, function(event) {
				input.blur();
			enter_handler.destroy();
===== {#each xs as x}<input on:click='foo(this.value, x)'>{/each}
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
function click_handler(event) {
	const { component, ctx } = this._svelte;
	component.foo(this.value, ctx.x);
===== {#each xs as x}<input on:click='foo(this.value)'>{/each}
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
function click_handler(event) {
	const { component } = this._svelte;
	component.foo(this.value);
===== <svelte:window on:enter='this.scrollTo(0,0)'/>
			onwindowenter = enter.call(component, window, function(event) {
				window.scrollTo(0,0);;
===== <svelte:window on:enter='foo(this.innerWidth)'/>
			onwindowenter = enter.call(component, window, function(event) {
				component.foo(window.innerWidth);;
===== <svelte:window on:resize='foo(this.innerWidth)'/>
	function onwindowresize(event) {
		component.foo(this.innerWidth);;
===== <svelte:window on:resize='this.scrollTo(this.x,0)'/>
	function onwindowresize(event) {
		this.scrollTo(this.x,0);;
===== <W on:bar='foo(this.x)'/>
	w.on("bar", function(event) {
		component.foo(this.x);
===== <W on:bar='this.destroy()'/>
	w.on("bar", function(event) {
		this.destroy();
===== <svelte:component this={W} on:bar='this.destroy(this.x)'/>
	function switch_instance_bar(event) {
		this.destroy(this.x);
===== <input on:click='foo(function(){return this.x})'>
	function click_handler(event) {
		component.foo(function(){return this.x});
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
===== <input on:click='this.foo(() => this.x)'>
	function click_handler(event) {
		this.foo(() => this.x);
			addListener(input, "click", click_handler);
			removeListener(input, "click", click_handler);
    1) escaped-css
    2) html
    3) html-slots
    4) nested
    5) new
    6) new-styled
    7) no-missing-prop-warnings
    8) oncreate
    9) binding-select (shared helpers)
    10) binding-select (shared helpers, hydration)
    11) binding-select (inline helpers)
    12) window-event-this (shared helpers)
    13) window-event-this (shared helpers, hydration)
    14) window-event-this (inline helpers)
  1812 passing (1m)
  56 pending
  14 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements nested:
  5) custom-elements new:
  6) custom-elements new-styled:
  7) custom-elements no-missing-prop-warnings:
  8) custom-elements oncreate:
  9) runtime binding-select (shared helpers):
  10) runtime binding-select (shared helpers, hydration):
  11) runtime binding-select (inline helpers):
  12) runtime window-event-this (shared helpers):
  13) runtime window-event-this (shared helpers, hydration):
  14) runtime window-event-this (inline helpers):
 M package.json
 M src/compile/nodes/EventHandler.ts
 M yarn.lock
?? test/runtime/samples/component-events-this/
?? test/runtime/samples/event-handler-custom-each-this/
?? test/runtime/samples/event-handler-custom-this/
?? test/runtime/samples/event-handler-each-this/
?? test/runtime/samples/window-event-custom-this/
?? test/runtime/samples/window-event-this/

~~~

**Assistant**

~~~
The generated code is right in every case. I need to look at the remaining failures: my `window-event-this` sample, plus `binding-select` and the custom elements.
~~~

#### 24. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"window-event-this|binding-select |custom-elements\" 2>&1 | grep -E \"Error|not function\" -A4 | head -90; \n# baseline comparison in a copy\nrm -rf /tmp/base && mkdir /tmp/base && cp -r . /tmp/base/ && cd /tmp/base && git checkout -q src && npm run build >/dev/null 2>&1; npx mocha --opts mocha.opts -g \"binding-select |custom-elements\" 2>&1 | grep -E \"passing|failing|^    +[0-9]+\\) \"",
 "timeout_s": 400
}
~~~

**Result 24**

~~~
exit code 0, 172.1s
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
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

  7) custom-elements no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
--
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)

  11) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)

  12) runtime window-event-this (shared helpers):
--
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<p>false</p>'

should loosely deep-equal
--
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)

  14) runtime window-event-this (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:61:11)
      at processImmediate (node:internal/timers:466:21)


    1) escaped-css
    2) html
    3) html-slots
    4) nested
    5) new
    6) new-styled
    7) no-missing-prop-warnings
    8) oncreate
    9) binding-select (shared helpers)
    10) binding-select (shared helpers, hydration)
    11) binding-select (inline helpers)
  0 passing (1m)
  11 failing

~~~

**Assistant**

~~~
The 11 custom-element and `binding-select` failures also happen without my change. Next I'll check what JSDOM passes as `this` to native window listeners.
~~~

#### 25. bash

~~~
cd /testbed; rm -rf /tmp/base; node -e "
const {JSDOM}=require('jsdom');const w=new JSDOM('').window;
w.addEventListener('resize',function(){console.log('win===',this===w,'global',this===global,this&&this.constructor&&this.constructor.name, Object.getOwnPropertySymbols(this).length)});
w.dispatchEvent(new w.Event('resize'));"; grep -n "callback.call\|invokeEventListeners\|idlUtils.wrapperForImpl" node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js
~~~

**Result 25**

~~~
exit code 0, 1.5s
win=== false global true Object 1
111:      invokeEventListeners(eventListeners, object, eventImpl);
119:        invokeEventListeners(eventListeners, eventImpl.target, eventImpl);
133:        invokeEventListeners(eventListeners, object, eventImpl);
150:function invokeEventListeners(listeners, target, eventImpl) {
151:  const wrapper = idlUtils.wrapperForImpl(target);
190:          listener.callback.handleEvent(idlUtils.wrapperForImpl(eventImpl));
193:        listener.callback.call(idlUtils.wrapperForImpl(eventImpl.currentTarget), idlUtils.wrapperForImpl(eventImpl));

~~~

**Solver note**

~~~
JSDOM passes native window listeners a null context, which turns into `undefined` in strict mode, so I'm skipping my sample the same way the sibling `window-event` sample is already skipped.


~~~

#### 26. edit

~~~
{
 "path": "/testbed/test/runtime/samples/window-event-this/_config.js",
 "old": "\thtml: `<p>false</p>`,\n\n\ttest(assert, component, target, window) {\n\t\t// JSDOM may execute window event listeners with `global`\n\t\t// rather than `window`, so mark both\n\t\twindow.isTheWindow = global.isTheWindow = true;\n\n\t\twindow.dispatchEvent(new window.Event('resize'));\n\t\tdelete global.isTheWindow;\n",
 "new": "\t// JSDOM calls listeners on `window` without a context, so this can't\n\t// be verified here (see also the `window-event` sample)\n\tskip: true,\n\n\thtml: `<p>false</p>`,\n\n\ttest(assert, component, target, window) {\n\t\twindow.isTheWindow = true;\n\t\twindow.dispatchEvent(new window.Event('resize'));\n"
}
~~~

**Result 26**

~~~
Edited /testbed/test/runtime/samples/window-event-this/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"event|this\" 2>&1 | grep -E \"passing|failing|pending|^    +[0-9]+\\) \"; git diff src",
 "timeout_s": 200
}
~~~

**Result 27**

~~~
exit code 0, 4.2s
  191 passing (2s)
  7 pending
diff --git a/src/compile/nodes/EventHandler.ts b/src/compile/nodes/EventHandler.ts
index a733b655..59c45a3d 100644
--- a/src/compile/nodes/EventHandler.ts
+++ b/src/compile/nodes/EventHandler.ts
@@ -77,8 +77,26 @@ export default class EventHandler extends Node {
            }
        }

-		this.args.forEach(arg => {
-			arg.overwriteThis(this.parent.var);
-		});
+		// native listeners and component handlers are already called with the
+		// correct `this`, but custom events can invoke their callback with any
+		// context, so `this` has to be replaced with a reference to the target
+		if (this.isCustomEvent) {
+			const target = this.parent.type === 'Window' ? 'window' : this.parent.var;
+
+			if (this.callee.name === 'this') {
+				// the callee is a (possibly nested) member of `this`,
+				// so `this` is always the first thing in the expression
+				compiler.code.overwrite(
+					this.insertionPoint,
+					this.insertionPoint + 'this'.length,
+					target,
+					{ storeName: true }
+				);
+			}
+
+			this.args.forEach(arg => {
+				arg.overwriteThis(target);
+			});
+		}
    }
 }
\ No newline at end of file

~~~

**Assistant**

~~~
`this` in a custom event handler now refers to the element, so the issue's example compiles to `input.blur()` and no longer needs the workaround. The change is in `src/compile/nodes/EventHandler.ts`.

**Cause:** `this` was only replaced inside a handler's arguments, never when the call itself was on `this`, as in `this.blur()`.

**The rule now:**
- **Custom events:** every `this` becomes the target, in both the call and its arguments. The target is the element, or `window` for `<svelte:window>`.
- **Native and component events:** `this` stays as written, because those handlers already run with the right one.

**Also fixed:**
- `{#each}` with a native event, such as `on:click='set({ x: this.value })'`, generated code that used a variable outside its scope, so the handler failed.
- Using `this` in a `<svelte:window>` handler's arguments crashed the compiler.

**Behaviour change:** in native and component handlers, a `this` inside a nested `function () {}` used to be replaced with the element or component. It now follows normal JavaScript rules; arrow functions still work as before.

**Tests:** I added runtime samples for the issue's example, `{#each}` with custom and native events, custom and native window events, and component events. All of them pass except the native window one. I skipped that because the installed JSDOM doesn't pass `window` as `this`; the existing `window-event` sample is skipped too. I only checked that case by reading the generated code.

In the full run, 11 existing tests fail: 8 custom-element tests, which time out, and `binding-select` in its 3 variants. The same 11 fail without my change.
~~~

Session completed.
