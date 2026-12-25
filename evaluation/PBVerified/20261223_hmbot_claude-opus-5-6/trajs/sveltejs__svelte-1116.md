# sveltejs__svelte-1116

Local evaluation result: resolved.

Submitted patch SHA-256: `68d8facc47fc063c6f1efe72ec3a6a1579ab78ef4b8f7d817af02e0de2f2b9a5`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; cat package.json | head -50; ls . src src/generators src/server-side-rendering test; cat src/generators/server-side-rendering/index.ts; grep -rn "store" src shared.js store.js --include=* -i | grep -v "^src/shared/_build" | head -80
~~~

**Result 1**

~~~
exit code 0, 0.5s
8057884c Merge pull request #1097 from sveltejs/gh-1082-b
49bc092d Merge pull request #1094 from sveltejs/gh-1061-b
7ee44af6 fix escaping of sigils in SSR non-top-level <script> and <style>
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.51.1",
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

src:
config.ts
css
generators
index.ts
interfaces.ts
parse
server-side-rendering
shared
utils
validate

src/generators:
Generator.ts
dom
nodes
server-side-rendering
wrapModule.ts

src/server-side-rendering:
register.js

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
import deindent from '../../utils/deindent';
import Generator from '../Generator';
import Stylesheet from '../../css/Stylesheet';
import Block from './Block';
import visit from './visit';
import { removeNode, removeObjectKey } from '../../utils/removeNode';
import getName from '../../utils/getName';
import globalWhitelist from '../../utils/globalWhitelist';
import { Parsed, Node, CompileOptions } from '../../interfaces';
import { AppendTarget } from './interfaces';
import { stringify } from '../../utils/stringify';

export class SsrGenerator extends Generator {
	bindings: string[];
	renderCode: string;
	appendTargets: AppendTarget[];

	constructor(
		parsed: Parsed,
		source: string,
		name: string,
		stylesheet: Stylesheet,
		options: CompileOptions
	) {
		super(parsed, source, name, stylesheet, options, false);
		this.bindings = [];
		this.renderCode = '';
		this.appendTargets = [];

		this.stylesheet.warnOnUnusedSelectors(options.onwarn);
	}

	append(code: string) {
		if (this.appendTargets.length) {
			const appendTarget = this.appendTargets[this.appendTargets.length - 1];
			const slotName = appendTarget.slotStack[appendTarget.slotStack.length - 1];
			appendTarget.slots[slotName] += code;
		} else {
			this.renderCode += code;
		}
	}
}

export default function ssr(
	parsed: Parsed,
	source: string,
	stylesheet: Stylesheet,
	options: CompileOptions
) {
	const format = options.format || 'cjs';

	const generator = new SsrGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);

	const { computations, name, templateProperties } = generator;

	// create main render() function
	const mainBlock = new Block({
		generator,
		contexts: new Map(),
		indexes: new Map(),
		conditions: [],
	});

	trim(parsed.html.children).forEach((node: Node) => {
		visit(generator, mainBlock, node);
	});

	const { css, cssMap } = generator.customElement ?
		{ css: null, cssMap: null } :
		generator.stylesheet.render(options.filename, true);

	// generate initial state object
	const expectedProperties = Array.from(generator.expectedProperties);
	const globals = expectedProperties.filter(prop => globalWhitelist.has(prop));
	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];

	const initialState = [];
	if (globals.length > 0) {
		initialState.push(`{ ${globals.map(prop => `${prop} : ${prop}`).join(', ')} }`);
	}

	if (storeProps.length > 0) {
		const initialize = `_init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`
		if (options.store || templateProperties.store) {
			initialState.push(`options.store.${initialize}`);
		}
	}

	if (templateProperties.data) {
		initialState.push(`%data()`);
	} else if (globals.length === 0 && storeProps.length === 0) {
		initialState.push('{}');
	}

	initialState.push('state');

	// TODO concatenate CSS maps
	const result = deindent`
		${generator.javascript}

		var ${name} = {};

		${options.filename && `${name}.filename = ${stringify(options.filename)}`};

		${name}.data = function() {
			return ${templateProperties.data ? `%data()` : `{}`};
		};

		${name}.render = function(state, options = {}) {
			var components = new Set();

			function addComponent(component) {
				components.add(component);
			}

			var result = { head: '', addComponent };
			${templateProperties.store && `options.store = %store();`}
			var html = ${name}._render(result, state, options);

			var cssCode = Array.from(components).map(c => c.css && c.css.code).filter(Boolean).join('\\n');

			return {
				html,
				head: result.head,
				css: { code: cssCode, map: null },
				toString() {
					return html;
				}
			};
		}

		${name}._render = function(__result, state, options) {
			__result.addComponent(${name});

			state = Object.assign(${initialState.join(', ')});

			${computations.map(
				({ key, deps }) =>
					`state.${key} = %computed-${key}(${deps.map(dep => `state.${dep}`).join(', ')});`
			)}

			${generator.bindings.length &&
				deindent`
				var settled = false;
				var tmp;

				while (!settled) {
					settled = true;

					${generator.bindings.join('\n\n')}
				}
			`}

			return \`${generator.renderCode}\`;
		};

		${name}.css = {
			code: ${css ? stringify(css) : `''`},
			map: ${cssMap ? stringify(cssMap.toString()) : 'null'}
		};

		var warned = false;
		${name}.renderCss = function() {
			if (!warned) {
				console.error('Component.renderCss(...) is deprecated and will be removed in v2 — use Component.render(...).css instead');
				warned = true;
			}

			var components = [];

			${generator.stylesheet.hasStyles &&
				deindent`
				components.push({
					filename: ${name}.filename,
					css: ${name}.css && ${name}.css.code,
					map: ${name}.css && ${name}.css.map
				});
			`}

			${templateProperties.components &&
				deindent`
				var seen = {};

				function addComponent(component) {
					var result = component.renderCss();
					result.components.forEach(x => {
						if (seen[x.filename]) return;
						seen[x.filename] = true;
						components.push(x);
					});
				}

				${templateProperties.components.value.properties.map((prop: Node) => {
					return `addComponent(%components-${getName(prop.key)});`;
				})}
			`}

			return {
				css: components.map(x => x.css).join('\\n'),
				map: null,
				components
			};
		};

		${templateProperties.preload && `${name}.preload = %preload;`}

		${
			// TODO this is a bit hacky
			/__escape/.test(generator.renderCode) && deindent`
				var escaped = {
					'"': '&quot;',
					"'": '&##39;',
					'&': '&amp;',
					'<': '&lt;',
					'>': '&gt;'
				};

				function __escape(html) {
					return String(html).replace(/["'&<>]/g, match => escaped[match]);
				}
			`
		}

		${
			/__isPromise/.test(generator.renderCode) && deindent`
				function __isPromise(value) {
					return value && typeof value.then === 'function';
				}
			`
		}

		${
			/__missingComponent/.test(generator.renderCode) && deindent`
				var __missingComponent = {
					_render: () => ''
				};
			`
		}
	`.replace(/(@+|#+|%+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
		if (sigil === '@') return generator.alias(name);
		if (sigil === '%') return generator.templateVars.get(name);
		return sigil.slice(1) + name;
	});

	return generator.generate(result, options, { name, format });
}

function trim(nodes) {
	let start = 0;
	for (; start < nodes.length; start += 1) {
		const node = nodes[start];
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/^\s+/, '');
		if (node.data) break;
	}

	let end = nodes.length;
	for (; end > start; end -= 1) {
		const node = nodes[end - 1];
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/\s+$/, '');
		if (node.data) break;
	}

	return nodes.slice(start, end);
}
src/validate/index.ts:96:	const { onwarn, onerror, name, filename, store } = options;
src/validate/index.ts:117:			store
src/validate/html/validateEventHandler.ts:31:	if (name === 'store' && attribute.expression.callee.type === 'MemberExpression') {
src/validate/html/validateEventHandler.ts:32:		if (!validator.options.store) {
src/validate/html/validateEventHandler.ts:33:			validator.warn('compile with `store: true` in order to call store methods', attribute.expression.start);
src/validate/html/validateEventHandler.ts:45:		validator.options.store ? 'store.*' : [],
src/validate/js/propValidators/index.ts:17:import store from './store';
src/validate/js/propValidators/index.ts:36:	store,
src/validate/js/propValidators/store.ts:4:export default function store(validator: Validator, prop: Node) {
src/interfaces.ts:61:	store?: boolean;
src/css/Selector.ts:78:						storeName: false
src/server-side-rendering/register.js:20:	if ('store' in options) compileOptions.store = options.store;
src/shared/index.js:74:	component.store = component.root.store || options.store;
src/shared/index.js:199:export function removeFromStore() {
src/shared/index.js:200:	this.store._remove(this);
src/generators/Generator.ts:235:							storeName: true,
src/generators/Generator.ts:252:								{ storeName: true, contentOnly: false }
src/generators/Generator.ts:618:				if (templateProperties.store) {
src/generators/Generator.ts:619:					addDeclaration('store', templateProperties.store.value);
src/generators/server-side-rendering/index.ts:75:	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];
src/generators/server-side-rendering/index.ts:82:	if (storeProps.length > 0) {
src/generators/server-side-rendering/index.ts:83:		const initialize = `_init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`
src/generators/server-side-rendering/index.ts:84:		if (options.store || templateProperties.store) {
src/generators/server-side-rendering/index.ts:85:			initialState.push(`options.store.${initialize}`);
src/generators/server-side-rendering/index.ts:91:	} else if (globals.length === 0 && storeProps.length === 0) {
src/generators/server-side-rendering/index.ts:117:			${templateProperties.store && `options.store = %store();`}
src/generators/server-side-rendering/visitors/Component.ts:90:	if (generator.options.store) {
src/generators/server-side-rendering/visitors/Component.ts:91:		options.push(`store: options.store`);
src/generators/dom/index.ts:187:	const storeProps = options.store || templateProperties.store ? expectedProperties.filter(prop => prop[0] === '$') : [];
src/generators/dom/index.ts:194:	if (storeProps.length > 0) {
src/generators/dom/index.ts:195:		initialState.push(`this.store._init([${storeProps.map(prop => `"${prop.slice(1)}"`)}])`);
src/generators/dom/index.ts:200:	} else if (globals.length === 0 && storeProps.length === 0) {
src/generators/dom/index.ts:211:		${templateProperties.store && `this.store = %store();`}
src/generators/dom/index.ts:214:		${storeProps.length > 0 && `this.store._add(this, [${storeProps.map(prop => `"${prop.slice(1)}"`)}]);`}
src/generators/dom/index.ts:227:		${(templateProperties.ondestroy || storeProps.length) && (
src/generators/dom/index.ts:229:				[templateProperties.ondestroy && `%ondestroy`, storeProps.length && `@removeFromStore`].filter(Boolean).join(', ')
src/generators/dom/shared.ts:42:	"init": "function init(component, options) {\n\tcomponent._observers = { pre: blankObject(), post: blankObject() };\n\tcomponent._handlers = blankObject();\n\tcomponent._bind = options._bind;\n\n\tcomponent.options = options;\n\tcomponent.root = options.root || component;\n\tcomponent.store = component.root.store || options.store;\n}",
src/generators/dom/shared.ts:57:	"removeFromStore": "function removeFromStore() {\n\tthis.store._remove(this);\n}",
src/generators/nodes/Binding.ts:160:	let storeDependencies = [];
src/generators/nodes/Binding.ts:162:	if (generator.options.store) {
src/generators/nodes/Binding.ts:163:		storeDependencies = dependencies.filter(prop => prop[0] === '$').map(prop => prop.slice(1));
src/generators/nodes/Binding.ts:178:			usesStore: storeDependencies.length > 0,
src/generators/nodes/Binding.ts:181:			storeProps: storeDependencies.map(prop => `${prop}: $.${prop}`)
src/generators/nodes/Binding.ts:198:			usesStore: storeDependencies.length > 0,
src/generators/nodes/Binding.ts:201:			storeProps: storeDependencies.map(prop => `${prop}: $.${prop}`)
src/generators/nodes/Binding.ts:206:	let storeProps;
src/generators/nodes/Binding.ts:208:	if (generator.options.store && name[0] === '$') {
src/generators/nodes/Binding.ts:210:		storeProps = [`${name.slice(1)}: ${value}`];
src/generators/nodes/Binding.ts:213:		storeProps = [];
src/generators/nodes/Binding.ts:219:		usesStore: false,
src/generators/nodes/Binding.ts:222:		storeProps
src/generators/nodes/Element.ts:489:			const usesStore = group.bindings.some(binding => binding.handler.usesStore);
src/generators/nodes/Element.ts:493:			const storeProps = new Set();
src/generators/nodes/Element.ts:499:				binding.handler.storeProps.forEach(prop => {
src/generators/nodes/Element.ts:500:					storeProps.add(prop);
src/generators/nodes/Element.ts:522:					${usesStore && `var $ = #component.store.get();`}
src/generators/nodes/Element.ts:526:					${storeProps.size > 0 && `#component.store.set({ ${Array.from(storeProps).join(', ')} });`}
shared.js:469:	component.store = component.root.store || options.store;
shared.js:594:function removeFromStore() {
shared.js:595:	this.store._remove(this);
shared.js:626:export { blankObject, destroy, destroyDev, differs, dispatchObservers, fire, get, init, observe, observeDev, on, onDev, set, _set, setDev, callAll, _mount, _unmount, isPromise, PENDING, SUCCESS, FAILURE, removeFromStore, proto, protoDev, appendNode, insertNode, detachNode, detachBetween, detachBefore, detachAfter, reinsertBetween, reinsertChildren, reinsertAfter, reinsertBefore, destroyEach, createFragment, createElement, createSvgElement, createText, createComment, addListener, removeListener, setAttribute, setXlinkAttribute, getBindingGroupValue, toNumber, timeRangesToArray, children, claimElement, claimText, setInputType, setStyle, selectOption, selectOptions, selectValue, selectMultipleValue, linear, generateRule, hash, wrapTransition, transitionManager, noop, assign };
store.js:10:function Store(state) {
store.js:21:assign(Store.prototype, {
store.js:78:		var store = this;
store.js:164:export { Store };

~~~

#### 2. bash

~~~
cd /testbed; ls -d test/*/samples/*store*; git log --oneline -S'options.store' -- src | cat; for d in test/runtime/samples/store* test/server-side-rendering/samples/store*; do echo "== $d"; tail -n +1 $d/*; done; cat test/server-side-rendering/index.js test/runtime/index.js
~~~

**Result 2**

~~~
exit code 0, 0.6s
test/runtime/samples/store
test/runtime/samples/store-binding
test/runtime/samples/store-computed
test/runtime/samples/store-event
test/runtime/samples/store-root
test/validator/samples/store-unexpected
f7c540b4 get store() to work with nested components in SSR compiler
d398b34a Add state() method handling for components
a8eaa7e9 refactor
a87d30e0 allow event handlers to call store methods
945d8ce5 store bindings
be68cd9d use store in SSR mode
f80ace5f client-side store subscriptions
== test/runtime/samples/store
==> test/runtime/samples/store/_config.js <==
import { Store } from '../../../../store.js';

const store = new Store({
	name: 'world'
});

export default {
	store,

	html: `<h1>Hello world!</h1>`,

	test(assert, component, target) {
		store.set({ name: 'everybody' });

		assert.htmlEqual(target.innerHTML, `<h1>Hello everybody!</h1>`);
	}
};
==> test/runtime/samples/store/main.html <==
<h1>Hello {{$name}}!</h1>== test/runtime/samples/store-binding
==> test/runtime/samples/store-binding/NameInput.html <==
<input bind:value=$name>
==> test/runtime/samples/store-binding/_config.js <==
import { Store } from '../../../../store.js';

const store = new Store({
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

		assert.equal(store.get('name'), 'everybody');
		assert.htmlEqual(target.innerHTML, `
			<h1>Hello everybody!</h1>
			<input>
		`);
	}
};
==> test/runtime/samples/store-binding/main.html <==
<h1>Hello {{$name}}!</h1>
<NameInput/>

<script>
	import NameInput from './NameInput.html';

	export default {
		components: { NameInput }
	};
</script>== test/runtime/samples/store-computed
==> test/runtime/samples/store-computed/Todo.html <==
{{#if isVisible}}
	<div class='{{todo.done ? "done": "pending"}}'>{{todo.description}}</div>
{{/if}}

<script>
	export default {
		computed: {
			isVisible: ($filter, todo) => {
				if ($filter === 'all') return true;
				if ($filter === 'done') return todo.done;
				if ($filter === 'pending') return !todo.done;
			}
		}
	};
</script>
==> test/runtime/samples/store-computed/_config.js <==
import { Store } from '../../../../store.js';

class MyStore extends Store {
	setFilter(filter) {
		this.set({ filter });
	}

	toggleTodo(todo) {
		todo.done = !todo.done;
		this.set({ todos: this.get('todos') });
	}
}

const todos = [
	{
		description: 'Buy some milk',
		done: true,
	},
	{
		description: 'Do the laundry',
		done: true,
	},
	{
		description: "Find life's true purpose",
		done: false,
	}
];

const store = new MyStore({
	filter: 'all',
	todos
});

export default {
	store,

	html: `
		<div class='done'>Buy some milk</div>
		<div class='done'>Do the laundry</div>
		<div class='pending'>Find life's true purpose</div>
	`,

	test(assert, component, target) {
		store.setFilter('pending');

		assert.htmlEqual(target.innerHTML, `
			<div class='pending'>Find life's true purpose</div>
		`);

		store.toggleTodo(todos[1]);

		assert.htmlEqual(target.innerHTML, `
			<div class='pending'>Do the laundry</div>
			<div class='pending'>Find life's true purpose</div>
		`);

		store.setFilter('done');

		assert.htmlEqual(target.innerHTML, `
			<div class='done'>Buy some milk</div>
		`);
	}
};
==> test/runtime/samples/store-computed/main.html <==
{{#each $todos as todo}}
	<Todo :todo/>
{{/each}}

<script>
	import Todo from './Todo.html';

	export default {
		components: { Todo }
	};
</script>== test/runtime/samples/store-event
==> test/runtime/samples/store-event/NameInput.html <==
<input on:input='store.setName(this.value)'>
==> test/runtime/samples/store-event/_config.js <==
import { Store } from '../../../../store.js';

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

		assert.equal(store.get('name'), 'everybody');
		assert.htmlEqual(target.innerHTML, `
			<h1>Hello everybody!</h1>
			<input>
		`);
	}
};
==> test/runtime/samples/store-event/main.html <==
<h1>Hello {{$name}}!</h1>
<NameInput/>

<script>
	import NameInput from './NameInput.html';

	export default {
		components: { NameInput }
	};
</script>== test/runtime/samples/store-root
==> test/runtime/samples/store-root/Nested.html <==
<p>It's nice to see you, {{$name}}.</p>
==> test/runtime/samples/store-root/_config.js <==
export default {
	store: true, // TODO remove this in v2

	html: `
		<h1>Hello world!</h1>
		<p>It's nice to see you, world.</p>
	`,

	test(assert, component, target) {
		component.store.set({ name: 'everybody' });

		assert.htmlEqual(target.innerHTML, `
			<h1>Hello everybody!</h1>
			<p>It's nice to see you, everybody.</p>
		`);
	}
};

==> test/runtime/samples/store-root/main.html <==
<h1>Hello {{$name}}!</h1>
<Nested/>

<script>
	import { Store } from '../../../../store.js';
	import Nested from './Nested.html';

	export default {
		store () {
			return new Store({
				name: 'world'
			});
		},

		components: {
			Nested
		}
	};
</script>
== test/server-side-rendering/samples/store*
/usr/bin/tail: cannot open 'test/server-side-rendering/samples/store*/*' for reading: No such file or directory
import assert from "assert";
import * as fs from "fs";
import * as path from "path";
import glob from 'glob';

import {
	showOutput,
	loadConfig,
	setupHtmlEqual,
	tryToLoadJson
} from "../helpers.js";

function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, "utf-8");
	} catch (err) {
		if (err.code !== "ENOENT") throw err;
		return null;
	}
}

describe("ssr", () => {
	before(() => {
		require("../../ssr/register")({
			extensions: ['.svelte', '.html'],
			store: true
		});

		return setupHtmlEqual();
	});

	fs.readdirSync("test/server-side-rendering/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test, or
		// .show to always show the output. or both
		const solo = /\.solo/.test(dir);
		const show = /\.show/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve("test/server-side-rendering/samples", dir);
			try {
				let component;

				const mainHtmlFile = `${dir}/main.html`;
				const mainSvelteFile = `${dir}/main.svelte`;
				if (fs.existsSync(mainHtmlFile)) {
					component = require(mainHtmlFile);
				} else if (fs.existsSync(mainSvelteFile)) {
					component = require(mainSvelteFile);
				}

				const expectedHtml = tryToReadFile(`${dir}/_expected.html`);
				const expectedCss = tryToReadFile(`${dir}/_expected.css`) || "";

				const data = tryToLoadJson(`${dir}/data.json`);

				const rendered = component.render(data);
				const { html, css, head } = rendered;

				// rendered.toString() === rendered.html
				assert.equal(rendered, html);

				fs.writeFileSync(`${dir}/_actual.html`, html);
				if (css.code) fs.writeFileSync(`${dir}/_actual.css`, css.code);

				assert.htmlEqual(html, expectedHtml);
				assert.equal(
					css.code.replace(/^\s+/gm, ""),
					expectedCss.replace(/^\s+/gm, "")
				);

				if (fs.existsSync(`${dir}/_expected-head.html`)) {
					fs.writeFileSync(`${dir}/_actual-head.html`, head);
					assert.htmlEqual(
						head,
						fs.readFileSync(`${dir}/_expected-head.html`, 'utf-8')
					);
				}

				if (show) showOutput(dir, { generate: 'ssr' });
			} catch (err) {
				showOutput(dir, { generate: 'ssr' });
				throw err;
			}
		});
	});

	// duplicate client-side tests, as far as possible
	fs.readdirSync("test/runtime/samples").forEach(dir => {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		if (config["skip-ssr"]) return;

		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {
			const cwd = path.resolve("test/runtime/samples", dir);

			glob.sync('**/*.html', { cwd: `test/runtime/samples/${dir}` }).forEach(file => {
				const resolved = require.resolve(`../runtime/samples/${dir}/${file}`);
				delete require.cache[resolved];
			});

			require("../../ssr/register")({
				store: !!config.store
			});

			try {
				const component = require(`../runtime/samples/${dir}/main.html`);
				const { html } = component.render(config.data, {
					store: (config.store !== true) && config.store
				});

				if (config.html) {
					assert.htmlEqual(html, config.html);
				}
			} catch (err) {
				showOutput(cwd, { generate: "ssr" });
				throw err;
			}
		});
	});
});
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
					window.performance = { now: () => raf.time };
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

~~~

#### 3. bash

~~~
cd /testbed; cat src/generators/server-side-rendering/visitors/Component.ts src/server-side-rendering/register.js; cat src/validate/js/propValidators/store.ts; sed -n 175,260p src/generators/dom/index.ts; sed -n 60,80p src/shared/index.js; git show f7c540b4 --stat | cat; git diff | head -40; cat mocha.opts test/test.js; git check-ignore compiler ssr shared.js; ls test/server-side-rendering/samples; grep -n "store" -r src/generators/nodes/Component.ts; head -20 CHANGELOG.md; grep -rln "_render" src test --include=*.ts --include=*.js| head -30
~~~

**Result 3**

~~~
exit code 0, 0.5s
import flattenReference from '../../../utils/flattenReference';
import visit from '../visit';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { AppendTarget } from '../interfaces';
import { Node } from '../../../interfaces';
import getObject from '../../../utils/getObject';
import getTailSnippet from '../../../utils/getTailSnippet';
import { stringify } from '../../../utils/stringify';

export default function visitComponent(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	function stringifyAttribute(chunk: Node) {
		if (chunk.type === 'Text') return chunk.data;
		if (chunk.type === 'MustacheTag') {
			block.contextualise(chunk.expression);
			const { snippet } = chunk.metadata;
			return '${__escape( ' + snippet + ')}';
		}
	}

	const attributes: Node[] = [];
	const bindings: Node[] = [];

	node.attributes.forEach((attribute: Node) => {
		if (attribute.type === 'Attribute') {
			attributes.push(attribute);
		} else if (attribute.type === 'Binding') {
			bindings.push(attribute);
		}
	});

	const props = attributes
		.map(attribute => {
			let value;

			if (attribute.value === true) {
				value = `true`;
			} else if (attribute.value.length === 0) {
				value = `''`;
			} else if (attribute.value.length === 1) {
				const chunk = attribute.value[0];
				if (chunk.type === 'Text') {
					value = isNaN(chunk.data) ? stringify(chunk.data) : chunk.data;
				} else {
					block.contextualise(chunk.expression);
					const { snippet } = chunk.metadata;
					value = snippet;
				}
			} else {
				value = '`' + attribute.value.map(stringifyAttribute).join('') + '`';
			}

			return `${attribute.name}: ${value}`;
		})
		.concat(
			bindings.map(binding => {
				const { name } = getObject(binding.value);
				const tail = binding.value.type === 'MemberExpression'
					? getTailSnippet(binding.value)
					: '';

				const keypath = block.contexts.has(name)
					? `${name}${tail}`
					: `state.${name}${tail}`;
				return `${binding.name}: ${keypath}`;
			})
		)
		.join(', ');

	const isDynamicComponent = node.name === ':Component';
	if (isDynamicComponent) block.contextualise(node.expression);

	const expression = (
		node.name === ':Self' ? generator.name :
		isDynamicComponent ? `((${node.metadata.snippet}) || __missingComponent)` :
		`%components-${node.name}`
	);

	bindings.forEach(binding => {
		block.addBinding(binding, expression);
	});

	let open = `\${${expression}._render(__result, {${props}}`;

	const options = [];
	if (generator.options.store) {
		options.push(`store: options.store`);
	}

	if (node.children.length) {
		const appendTarget: AppendTarget = {
			slots: { default: '' },
			slotStack: ['default']
		};

		generator.appendTargets.push(appendTarget);

		node.children.forEach((child: Node) => {
			visit(generator, block, child);
		});

		const slotted = Object.keys(appendTarget.slots)
			.map(name => `${name}: () => \`${appendTarget.slots[name]}\``)
			.join(', ');

		options.push(`slotted: { ${slotted} }`);

		generator.appendTargets.pop();
	}

	if (options.length) {
		open += `, { ${options.join(', ')} }`;
	}

	generator.append(open);
	generator.append(')}');
}
import * as fs from 'fs';
import * as path from 'path';
import { compile } from '../index.ts';

const compileOptions = {};

function capitalise(name) {
	return name[0].toUpperCase() + name.slice(1);
}

export default function register(options) {
	const { extensions } = options;

	if (extensions) {
		_deregister('.html');
		extensions.forEach(_register);
	}

	// TODO make this the default and remove in v2
	if ('store' in options) compileOptions.store = options.store;
}

function _deregister(extension) {
	delete require.extensions[extension];
}

function _register(extension) {
	require.extensions[extension] = function(module, filename) {
		const name = path.basename(filename)
			.slice(0, -path.extname(filename).length)
			.replace(/^\d/, '_$&')
			.replace(/[^a-zA-Z0-9_$]/g, '');

		const options = Object.assign({}, compileOptions, {
			filename,
			name: capitalise(name),
			generate: 'ssr'
		});

		const {code} = compile(fs.readFileSync(filename, 'utf-8'), options);

		return module._compile(code, filename);
	};
}

_register('.html');
import { Validator } from '../../';
import { Node } from '../../../interfaces';

export default function store(validator: Validator, prop: Node) {
	// not sure there's anything we need to check here...
}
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
commit f7c540b4ed1d9483811cd1d1837b6ec21c043573
Author: [author removed]
Date:   Fri Dec 15 20:58:06 2017 -0500

    get store() to work with nested components in SSR compiler

 src/generators/server-side-rendering/index.ts |  5 ++---
 test/runtime/index.js                         |  2 +-
 test/runtime/samples/store-root/Nested.html   |  1 +
 test/runtime/samples/store-root/_config.js    | 12 ++++++++++--
 test/runtime/samples/store-root/main.html     | 24 ++++++++++++++++--------
 test/server-side-rendering/index.js           |  2 +-
 6 files changed, 31 insertions(+), 15 deletions(-)
diff --git a/package.json b/package.json
index eec5d34b..ad57502a 100644
--- a/package.json
+++ b/package.json
@@ -18,7 +18,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js",
     "prepare": "npm run build",
     "dev": "node src/shared/_build.js && rollup -c -w",
diff --git a/yarn.lock b/yarn.lock
index 1ea0b19b..13861885 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -3,3515 +3,3857 @@


 "@types/estree@0.0.38":
-  version "0.0.38"
-  resolved "https://registry.yarnpkg.com/@types/estree/-/estree-0.0.38.tgz#c1be40aa933723c608820a99a373a16d215a1ca2"
+  "integrity" "sha512-F/v7t1LwS4vnXuPooJQGBRKRGIoxWUTmA4VHfqjOccFsNDThD5bfUNpITive6s352O7o384wcpEaDV8rHCehDA=="
+  "resolved" "https://registry.npmjs.org/@types/estree/-/estree-0.0.38.tgz"
+  "version" "0.0.38"

 "@types/mocha@^2.2.41":
-  version "2.2.44"
-  resolved "https://registry.yarnpkg.com/@types/mocha/-/mocha-2.2.44.tgz#1d4a798e53f35212fd5ad4d04050620171cd5b5e"
+  "integrity" "sha512-k2tWTQU8G4+iSMvqKi0Q9IIsWAp/n8xzdZS4Q4YVIltApoMA00wFBFdlJnmoaK1/z7B0Cy0yPe6GgXteSmdUNw=="
+  "resolved" "https://registry.npmjs.org/@types/mocha/-/mocha-2.2.44.tgz"
+  "version" "2.2.44"

 "@types/node@*", "@types/node@^8.0.17":
-  version "8.0.53"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-8.0.53.tgz#396b35af826fa66aad472c8cb7b8d5e277f4e6d8"
+  "integrity" "sha512-54Dm6NwYeiSQmRB1BLXKr5GELi0wFapR1npi8bnZhEcu84d/yQKqnwwXQ56hZ0RUbTG6L5nqDZaN3dgByQXQRQ=="
+  "resolved" "https://registry.npmjs.org/@types/node/-/node-8.0.53.tgz"
+  "version" "8.0.53"
test/test.jsconst glob = require("glob");

require("./setup");

glob.sync("**/__test__.js", { cwd: "src" }).forEach(function(file) {
	require("../src/" + file);
});

glob.sync("*/index.js", { cwd: "test" }).forEach(function(file) {
	require("./" + file);
});
compiler
ssr
shared.js
attribute-boolean
attribute-dynamic
attribute-static
comment
component
component-binding
component-binding-renamed
component-data-dynamic
component-data-empty
component-data-static
component-refs
component-refs-and-attributes
component-with-different-extension
component-yield
computed
default-data
default-data-override
directives
dynamic-text
dynamic-text-escaped
each-block
empty-elements-closed
entities
head-title
helpers
if-block-false
if-block-true
import-non-component
raw-mustaches
sanitize-name
static-div
static-text
styles
styles-nested
textarea-children
textarea-value
triple
# Svelte changelog

## 1.51.1

* Only escape <, > and & characters ([#1082](https://github.com/sveltejs/svelte/issues/1082))

## 1.51.0

* Lock `scroll` bindings ([#1071](https://github.com/sveltejs/svelte/issues/1071))
* Escape HTML entities when compiling to static HTML ([#1066](https://github.com/sveltejs/svelte/issues/1066))
* Apply a11y warnings to SVG `<a>` attributes with `xlink:href` ([#1008](https://github.com/sveltejs/svelte/issues/1008))

## 1.50.1

* Prevent main fragment being created twice in custom elements ([#1064](https://github.com/sveltejs/svelte/pull/1064))

## 1.50.0

* Detect unused/misplaced components ([#1039](https://github.com/sveltejs/svelte/issues/1039))
* Warn on unused event definitions/transitions ([#1051](https://github.com/sveltejs/svelte/issues/1051))
src/generators/server-side-rendering/index.ts
src/generators/server-side-rendering/visitors/Component.ts
test/js/samples/ssr-no-oncreate-etc/expected-bundle.js
test/js/samples/ssr-no-oncreate-etc/expected.js

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; (npm run build && npx mocha --opts mocha.opts) 2>&1 | tail -40; git status --short",
 "timeout_s": 900
}
~~~

**Result 4**

~~~
exit code 0, 92.6s

[
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'one'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'two'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    ...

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

**Solver note**

~~~
Nine failures in the baseline predate my work, so I'm writing the tests first, and the client's behaviour will set the expected result for both suites.


~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; cat src/generators/server-side-rendering/visitors/Slot.ts src/generators/server-side-rendering/Block.ts; tail -45 test/js/samples/ssr-no-oncreate-etc/expected.js; ls -d test/runtime/samples/*dynamic*comp* test/runtime/samples/*slot*; npx mocha --opts mocha.opts 2>&1 | grep -E \"passing|failing|^  [0-9]+\\)\"",
 "timeout_s": 600
}
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested/TwoFactorAuth.html",
 "content": "{{#if $hasTwoFactor}}\n<div>yay its enabled</div>\n{{else}}\n<div>oh no its not enabled</div>\n{{/if}}\n\n<script>\n\timport { Store } from '../../../../store.js';\n\n\tconst connect = fn => () => new Store(fn({ user: { hasTwoFactor: true } }));\n\n\texport default {\n\t\tstore: connect(state => ({\n\t\t\thasTwoFactor: state.user && state.user.hasTwoFactor,\n\t\t})),\n\t}\n</script>\n"
}
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested/main.html",
 "content": "<div class=\"page\">\n\t<h1>Manage Account</h1>\n\n\t<div>\n\t\t<h3>Two Factor Auth</h3>\n\t\t<TwoFactorAuth />\n\t</div>\n</div>\n\n<script>\n\timport TwoFactorAuth from './TwoFactorAuth.html';\n\n\texport default {\n\t\tcomponents: {\n\t\t\tTwoFactorAuth,\n\t\t},\n\t}\n</script>\n"
}
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested/_config.js",
 "content": "export default {\n\tstore: true, // TODO remove this in v2\n\n\thtml: `\n\t\t<div class=\"page\">\n\t\t\t<h1>Manage Account</h1>\n\t\t\t<div>\n\t\t\t\t<h3>Two Factor Auth</h3>\n\t\t\t\t<div>yay its enabled</div>\n\t\t\t</div>\n\t\t</div>\n\t`\n};\n"
}
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-without-option/Nested.html",
 "content": "<p>Hello {{$name}}!</p>\n\n<script>\n\timport { Store } from '../../../../store.js';\n\n\texport default {\n\t\tstore () {\n\t\t\treturn new Store({ name: 'nested' });\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-without-option/main.html",
 "content": "<Nested/>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tcomponents: { Nested }\n\t};\n</script>\n"
}
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-without-option/_config.js",
 "content": "export default {\n\t// the `store` compiler option is not set\n\thtml: `<p>Hello nested!</p>`\n};\n"
}
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-override/Nested.html",
 "content": "<p>{{greeting}} {{$name}}! <slot></slot></p>\n\n<script>\n\timport { Store } from '../../../../store.js';\n\n\texport default {\n\t\tdata () {\n\t\t\treturn { greeting: 'Hello' };\n\t\t},\n\n\t\tstore () {\n\t\t\treturn new Store({ name: 'nested' });\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-override/Sibling.html",
 "content": "<p>Sibling of {{$name}}</p>\n"
}
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-override/main.html",
 "content": "<h1>Hello {{$name}}!</h1>\n<Nested/>\n<Nested greeting='Goodbye'><b>{{$name}}</b></Nested>\n<:Component {Nested}/>\n<Sibling/>\n\n<script>\n\timport Nested from './Nested.html';\n\timport Sibling from './Sibling.html';\n\n\texport default {\n\t\tdata () {\n\t\t\treturn { Nested };\n\t\t},\n\n\t\tcomponents: { Nested, Sibling }\n\t};\n</script>\n"
}
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-nested-override/_config.js",
 "content": "import { Store } from '../../../../store.js';\n\nconst store = new Store({\n\tname: 'world'\n});\n\nexport default {\n\tstore,\n\n\thtml: `\n\t\t<h1>Hello world!</h1>\n\t\t<p>Hello nested! </p>\n\t\t<p>Goodbye nested! <b>world</b></p>\n\t\t<p>Hello nested! </p>\n\t\t<p>Sibling of world</p>\n\t`,\n\n\ttest(assert, component) {\n\t\tassert.equal(component.store, store);\n\t}\n};\n"
}
~~~

**Result 5**

~~~
exit code 0, 82.3s
import visit from '../visit';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';

export default function visitSlot(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	const name = node.attributes.find((attribute: Node) => attribute.name);
	const slotName = name && name.value[0].data || 'default';

	generator.append(`\${options && options.slotted && options.slotted.${slotName} ? options.slotted.${slotName}() : \``);

	node.children.forEach((child: Node) => {
		visit(generator, block, child);
	});

	generator.append(`\`}`);
}
import deindent from '../../utils/deindent';
import flattenReference from '../../utils/flattenReference';
import { SsrGenerator } from './index';
import { Node } from '../../interfaces';
import getObject from '../../utils/getObject';

interface BlockOptions {
	// TODO
}

export default class Block {
	generator: SsrGenerator;
	conditions: string[];

	contexts: Map<string, string>;
	indexes: Map<string, string>;
	contextDependencies: Map<string, string[]>;

	constructor(options: BlockOptions) {
		Object.assign(this, options);
	}

	addBinding(binding: Node, name: string) {
		const conditions = [`!('${binding.name}' in state)`].concat(
			// TODO handle contextual bindings...
			this.conditions.map(c => `(${c})`)
		);

		const { name: prop } = getObject(binding.value);

		this.generator.bindings.push(deindent`
			if (${conditions.join('&&')}) {
				tmp = ${name}.data();
				if ('${prop}' in tmp) {
					state.${binding.name} = tmp.${prop};
					settled = false;
				}
			}
		`);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, options, { parent: this }));
	}

	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
	}
}

	var cssCode = Array.from(components).map(c => c.css && c.css.code).filter(Boolean).join('\n');

	return {
		html,
		head: result.head,
		css: { code: cssCode, map: null },
		toString() {
			return html;
		}
	};
}

SvelteComponent._render = function(__result, state, options) {
	__result.addComponent(SvelteComponent);

	state = Object.assign({}, state);

	return ``;
};

SvelteComponent.css = {
	code: '',
	map: null
};

var warned = false;
SvelteComponent.renderCss = function() {
	if (!warned) {
		console.error('Component.renderCss(...) is deprecated and will be removed in v2 — use Component.render(...).css instead');
		warned = true;
	}

	var components = [];

	return {
		css: components.map(x => x.css).join('\n'),
		map: null,
		components
	};
};

SvelteComponent.preload = preload;

module.exports = SvelteComponent;test/runtime/samples/await-then-catch-in-slot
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
test/runtime/samples/dev-warning-dynamic-components-misplaced
test/runtime/samples/dynamic-component
test/runtime/samples/dynamic-component-bindings
test/runtime/samples/dynamic-component-bindings-recreated
test/runtime/samples/dynamic-component-events
test/runtime/samples/dynamic-component-inside-element
test/runtime/samples/dynamic-component-slot
test/runtime/samples/dynamic-component-slot
test/runtime/samples/dynamic-component-update-existing-instance
test/runtime/samples/slot-in-custom-element
  1558 passing (1m)
  9 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements nested:
  5) custom-elements new:
  6) custom-elements new-styled:
  7) runtime binding-select (shared helpers):
  8) runtime binding-select (shared helpers , hydration):
  9) runtime binding-select (inline helpers):

~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/store-nested/TwoFactorAuth.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/store-nested/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/store-nested/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/store-nested-without-option/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/store-nested-without-option/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/store-nested-without-option/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/store-nested-override/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/store-nested-override/Sibling.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/store-nested-override/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/store-nested-override/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"store\" 2>&1 | grep -vE \"^\\s*$\" | grep -E \"✓|✔|passing|failing|^ +[0-9]+\\)|Error|^\\s+[-+]\" | head -60; git status --short",
 "timeout_s": 300
}
~~~

**Result 16**

~~~
exit code 0, 4.7s
    ✓ store (shared helpers) (123ms)
    ✓ store (shared helpers , hydration) (58ms)
    ✓ store (inline helpers) (142ms)
    ✓ store-binding (shared helpers) (46ms)
    ✓ store-binding (shared helpers , hydration)
    ✓ store-binding (inline helpers) (70ms)
    ✓ store-computed (shared helpers) (120ms)
    ✓ store-computed (shared helpers , hydration) (63ms)
    ✓ store-computed (inline helpers) (104ms)
    ✓ store-event (shared helpers)
    ✓ store-event (shared helpers , hydration)
    ✓ store-event (inline helpers) (43ms)
    ✓ store-nested (shared helpers)
    ✓ store-nested (shared helpers , hydration)
    ✓ store-nested (inline helpers)
    ✓ store-nested-override (shared helpers)
    ✓ store-nested-override (shared helpers , hydration) (41ms)
    ✓ store-nested-override (inline helpers) (66ms)
    ✓ store-nested-without-option (shared helpers)
    ✓ store-nested-without-option (shared helpers , hydration)
    ✓ store-nested-without-option (inline helpers) (38ms)
    ✓ store-root (shared helpers)
    ✓ store-root (shared helpers , hydration)
    ✓ store-root (inline helpers) (50ms)
    ✓ store
    ✓ store-binding
    ✓ store-computed
    ✓ store-event
    1) store-nested
    2) store-nested-override
    3) store-nested-without-option
    ✓ store-root
    ✓ is written in ES5
      ✓ gets a specific key
      ✓ gets the entire state object
      ✓ sets state
      ✓ observes state
      ✓ fires a callback when state changes
      ✓ computes a property based on data
      ✓ computes a property based on another computed property
      ✓ prevents computed properties from being set
      ✓ allows multiple dependents to depend on the same computed property
      ✓ prevents cyclical dependencies
    ✓ store-unexpected (66ms)
  41 passing (2s)
  3 failing
  1) ssr store-nested:
     TypeError: options.store._init is not a function
  2) ssr store-nested-override:
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
      + expected - actual
      -<h1>Hello world!</h1><p>Hello world!</p><p>Goodbye world! <b>world</b></p><p>Hello world!</p><p>Sibling of world</p>
      +<h1>Hello world!</h1><p>Hello nested!</p><p>Goodbye nested! <b>world</b></p><p>Hello nested!</p><p>Sibling of world</p>
  3) ssr store-nested-without-option:
     TypeError: Cannot read properties of undefined (reading 'store')
 M package.json
 M yarn.lock
?? test/runtime/samples/store-nested-override/
?? test/runtime/samples/store-nested-without-option/
?? test/runtime/samples/store-nested/

~~~

**Solver note**

~~~
The client passes all three new samples, but SSR fails them for the issue's reason. I'm moving store creation from `render` into `_render` so every component goes through it, not just the root.


~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/index.ts",
 "old": "\t\t\t${templateProperties.store && `options.store = %store();`}\n\t\t\tvar html",
 "new": "\t\t\tvar html"
}
~~~

**Result 17**

~~~
Edited /testbed/src/generators/server-side-rendering/index.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/index.ts",
 "old": "\t\t\t__result.addComponent(${name});\n\n",
 "new": "\t\t\t__result.addComponent(${name});\n\n\t\t\t${templateProperties.store && deindent`\n\t\t\t\toptions = options || {};\n\t\t\t\toptions.store = %store();\n\t\t\t`}\n\n"
}
~~~

**Result 18**

~~~
Edited /testbed/src/generators/server-side-rendering/index.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/visitors/Component.ts",
 "old": "\tif (generator.options.store) {",
 "new": "\tif (generator.options.store || generator.templateProperties.store) {"
}
~~~

**Result 19**

~~~
Edited /testbed/src/generators/server-side-rendering/visitors/Component.ts (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|warn\"; npx mocha --opts mocha.opts 2>&1 | grep -E \"passing|failing|^  [0-9]+\\)\"\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconst {Store}=require('/testbed/store.umd.js');\nconst src=(b,comps,name)=>`${b}<script>export default { ${name?`store(){return new Store({name:'${name}'})},`:''} components:{${comps}} }</script>`;\nconst mk=(html,opts,scope)=>{const {code}=s.compile(html,Object.assign({format:'cjs',name:'X',generate:'ssr'},opts));const m={exports:{}};new Function('module','Store',...Object.keys(scope),code)(m,Store,...Object.values(scope));return {c:m.exports,code}};\nconst child=mk('<i>{{$name}}</i>',{store:true},{});\nconst mid=mk(src('<Child/>','Child','mid'),{}, {Child:child.c});\nconsole.log('own store, no option ->', mid.c.render({}).html);\nconst top=mk(src('<Mid/>','Mid'),{}, {Mid:mid.c});\nconsole.log('grandchild ->', top.c.render({}).html);\nconsole.log(mid.code.match(/X\\._render = [\\s\\S]*?\\n};/)[0]);\nE\nnode /tmp/t.js; git status --short; git diff src",
 "timeout_s": 900
}
~~~

**Result 20**

~~~
exit code 0, 93.9s
  1570 passing (1m)
  9 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements nested:
  5) custom-elements new:
  6) custom-elements new-styled:
  7) runtime binding-select (shared helpers):
  8) runtime binding-select (shared helpers , hydration):
  9) runtime binding-select (inline helpers):
own store, no option -> <i>mid</i>
grandchild -> <i>mid</i>
X._render = function(__result, state, options) {
	__result.addComponent(X);

	options = options || {};
	options.store = store();

	state = Object.assign({}, state);

	return `${Child._render(__result, {}, { store: options.store })}`;
};
 M package.json
 M src/generators/server-side-rendering/index.ts
 M src/generators/server-side-rendering/visitors/Component.ts
 M yarn.lock
?? test/runtime/samples/store-nested-override/
?? test/runtime/samples/store-nested-without-option/
?? test/runtime/samples/store-nested/
diff --git a/src/generators/server-side-rendering/index.ts b/src/generators/server-side-rendering/index.ts
index 37bf859d..9138732d 100644
--- a/src/generators/server-side-rendering/index.ts
+++ b/src/generators/server-side-rendering/index.ts
@@ -114,7 +114,6 @@ export default function ssr(
            }

            var result = { head: '', addComponent };
-			${templateProperties.store && `options.store = %store();`}
            var html = ${name}._render(result, state, options);

            var cssCode = Array.from(components).map(c => c.css && c.css.code).filter(Boolean).join('\\n');
@@ -132,6 +131,11 @@ export default function ssr(
        ${name}._render = function(__result, state, options) {
            __result.addComponent(${name});

+			${templateProperties.store && deindent`
+				options = options || {};
+				options.store = %store();
+			`}
+
            state = Object.assign(${initialState.join(', ')});

            ${computations.map(
diff --git a/src/generators/server-side-rendering/visitors/Component.ts b/src/generators/server-side-rendering/visitors/Component.ts
index 4843010f..4f4ca13b 100644
--- a/src/generators/server-side-rendering/visitors/Component.ts
+++ b/src/generators/server-side-rendering/visitors/Component.ts
@@ -87,7 +87,7 @@ export default function visitComponent(
    let open = `\${${expression}._render(__result, {${props}}`;

    const options = [];
-	if (generator.options.store) {
+	if (generator.options.store || generator.templateProperties.store) {
        options.push(`store: options.store`);
    }


~~~

**Assistant**

~~~
A nested component that declares its own `store` now gets that store when rendered on the server, so the issue's example renders instead of throwing.

**Cause:** the server-side compiler only called a component's `store()` in `render`, which runs for the top-level component only. Nested components go through `_render`, so they got the parent's store, or `undefined` if there wasn't one.

**Fix:**
- **`src/generators/server-side-rendering/index.ts`**: the store is now created in `_render`, which every component goes through. This also works when the parent passes no options at all, as happens when compiling without `store: true`.
- **`src/generators/server-side-rendering/visitors/Component.ts`**: a component that declares its own store now passes it to its children even when compiled without `store: true`. Before, it only did so with that option on.

**Tests:** I added three samples in `test/runtime/samples`, which run on both the client and the server:
- `store-nested` is the issue's example, with a small stand-in for svelte-redux's `connect`.
- `store-nested-without-option` is the same situation compiled without `store: true`.
- `store-nested-override` has a nested store that differs from the parent's. It covers dynamic components, slot content and a sibling that should keep the parent's store.

All three passed on the client but failed on the server before the fix, and now pass on both. The full suite has the same 9 failures as before my change (6 `custom-elements`, 3 `binding-select`).

**Remaining client/server difference:** this affects children of a nested component that has its own store. On the server they now get that nearest store, but the client code (`component.root.store || options.store` in `src/shared/index.js`) always uses the top-level component's store. If the two stores differ, the server and client output for those children can differ too. I left the client alone because the issue is only about server rendering, but it may be worth a follow-up.
~~~

Session completed.
