# sveltejs__svelte-4288

Local evaluation result: resolved.

Submitted patch SHA-256: `be3e686190fffeac10abe62d81826cd70cd83db437fdf06ff8ac37b2160f8535`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -60; ls . src src/shared test test/hydration test/hydration/samples; grep -rn "claimElement\|\.attributes\|removeAttribute" src | head -40; cat test/hydration/index.js
~~~

**Result 1**

~~~
exit code 0, 0.6s
e4460e38 fix '~=' and class selectors with arbitrary whitespace (#4286)
2f81365e fix awaited expressions that need parentheses (#4283)
b39282a9 apply event modifiers to <svelte:body> events (#4279)
bda254e2 update changelog
527ddea2 disallow binding variables declared in await and catch
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.17.1",
  "description": "Cybernetically enhanced web apps",
  "module": "index.mjs",
  "main": "index",
  "files": [
    "types",
    "compiler.*",
    "register.js",
    "index.*",
    "internal",
    "store",
    "animate",
    "transition",
    "easing",
    "motion",
    "svelte",
    "README.md"
  ],
  "engines": {
    "node": ">= 8"
  },
  "types": "types/runtime/index.d.ts",
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "c8 mocha --opts mocha.coverage.opts",
    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "build": "rollup -c && npm run tsd",
    "prepare": "npm run build",
    "dev": "rollup -cw",
    "pretest": "npm run build",
    "posttest": "agadoo internal/index.mjs",
    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
    "lint": "echo noop"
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
    "@rollup/plugin-commonjs": "^11.0.0",
    "@rollup/plugin-json": "^4.0.1",
/usr/bin/ls: cannot access 'src/shared': No such file or directory
.:
CHANGELOG.md
CONTRIBUTING.md
LICENSE
README.md
animate
banner.png
compiler.d.ts
compiler.js
compiler.js.map
easing
index.js
index.mjs
internal
mocha.coverage.opts
mocha.opts
motion
node_modules
package-lock.json
package.json
register.js
rollup.config.js
site
src
store
test
transition
tsconfig.json
types

src:
compiler
runtime

test:
css
custom-elements
helpers.js
hydration
js
motion
parser
preprocess
runtime
server-side-rendering
setup.js
sourcemaps
stats
store
test.js
tsconfig.json
validator
vars

test/hydration:
index.js
samples

test/hydration/samples:
basic
binding-input
component
component-in-element
dynamic-text
dynamic-text-changed
dynamic-text-nil
each-block
each-block-arg-clash
each-else
element-attribute-added
element-attribute-changed
element-attribute-removed
element-attribute-unchanged
element-nested
element-ref
event-handler
head-meta-hydrate-duplicate
if-block
if-block-anchor
if-block-false
if-block-update
raw
text-fallback
top-level-text
src/runtime/internal/dom.ts:89:	if (value == null) node.removeAttribute(attribute);
src/runtime/internal/dom.ts:98:			node.removeAttribute(key);
src/runtime/internal/dom.ts:155:			for (let j = 0; j < node.attributes.length; j += 1) {
src/runtime/internal/dom.ts:156:				const attribute = node.attributes[j];
src/runtime/internal/dom.ts:157:				if (!attributes[attribute.name]) node.removeAttribute(attribute.name);
src/compiler/compile/render_dom/index.ts:159:				const props = ${options.customElement ? x`this.attributes` : x`options.props || {}`};
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:44:		this.node.attributes.forEach(attr => {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:127:		const uses_spread = !!this.node.attributes.find(a => a.is_spread);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:145:				${this.node.attributes.map(attr => p`${attr.name}: ${attr.get_value(block)}`)},
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:149:		if (this.node.attributes.length || this.node.bindings.length || initial_props.length) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:185:		const dynamic_attributes = this.node.attributes.filter(a => a.get_dependencies().length > 0);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:191:		if (this.node.attributes.length) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:200:				this.node.attributes.forEach(attr => {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:204:				this.node.attributes.forEach((attr, i) => {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:379:					${(this.node.attributes.length > 0 || this.node.bindings.length > 0) && b`
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:461:				${(this.node.attributes.length > 0 || this.node.bindings.length > 0) && b`
src/compiler/compile/render_dom/wrappers/Element/index.ts:41:			node.attributes.some(attribute => attribute.name === 'contenteditable')
src/compiler/compile/render_dom/wrappers/Element/index.ts:171:		this.attributes = this.node.attributes.map(attribute => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:416:		const is = this.attributes.find(attr => attr.node.name === 'is');
src/compiler/compile/render_dom/wrappers/Element/index.ts:425:		const attributes = this.node.attributes
src/compiler/compile/render_dom/wrappers/Element/index.ts:644:		this.attributes.forEach((attribute) => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:651:		if (this.node.attributes.some(attr => attr.is_spread)) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:656:		this.attributes.forEach((attribute) => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:668:		this.attributes
src/compiler/compile/render_dom/wrappers/Element/index.ts:876:		const has_spread = this.node.attributes.some(attr => attr.is_spread);
src/compiler/compile/render_dom/wrappers/Element/index.ts:951:			(wrapper as ElementWrapper).attributes.forEach((attr: AttributeWrapper) => {
src/compiler/compile/css/Selector.ts:269:	const spread = node.attributes.find(attr => attr.type === 'Spread');
src/compiler/compile/css/Selector.ts:274:	const attr = node.attributes.find((attr: CssNode) => attr.name === name);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:33:	const uses_spread = node.attributes.find(attr => attr.is_spread);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:39:			node.attributes
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:51:			${node.attributes.map(attribute => p`${attribute.name}: ${get_prop_value(attribute)}`)},
src/compiler/compile/render_ssr/handlers/Element.ts:19:		node.attributes.some((attribute) => attribute.name === 'contenteditable')
src/compiler/compile/render_ssr/handlers/Element.ts:43:	if (node.attributes.some(attr => attr.is_spread)) {
src/compiler/compile/render_ssr/handlers/Element.ts:46:		node.attributes.forEach(attribute => {
src/compiler/compile/render_ssr/handlers/Element.ts:71:		node.attributes.forEach(attribute => {
src/compiler/compile/Component.ts:1346:		node.attributes.forEach(attribute => {
src/compiler/compile/nodes/InlineComponent.ts:38:		info.attributes.forEach(node => {
src/compiler/compile/nodes/InlineComponent.ts:56:					this.attributes.push(new Attribute(component, this, scope, node));
src/compiler/compile/nodes/Slot.ts:17:		info.attributes.forEach(attr => {
src/compiler/compile/nodes/Title.ts:14:		if (info.attributes.length > 0) {
import * as assert from 'assert';
import * as path from 'path';
import * as fs from 'fs';

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual,
	shouldUpdateExpected
} from '../helpers.js';

let compileOptions = null;

const sveltePath = process.cwd();

describe('hydration', () => {
	before(() => {
		const svelte = loadSvelte();

		require.extensions['.svelte'] = function(module, filename) {
			const options = Object.assign(
				{
					filename,
					hydratable: true,
					format: 'cjs',
					sveltePath
				},
				compileOptions
			);

			const { js } = svelte.compile(fs.readFileSync(filename, 'utf-8'), options);

			return module._compile(js.code, filename);
		};

		return setupHtmlEqual();
	});

	function runTest(dir) {
		if (dir[0] === '.') return;

		const config = loadConfig(`./hydration/samples/${dir}/_config.js`);
		const solo = config.solo || /\.solo/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(config.skip ? it.skip : solo ? it.only : it)(dir, () => {
			const cwd = path.resolve(`${__dirname}/samples/${dir}`);

			compileOptions = config.compileOptions || {};

			const window = env();

			try {
				global.window = window;

				let SvelteComponent;

				try {
					SvelteComponent = require(`${cwd}/main.svelte`).default;
				} catch (err) {
					throw err;
				}

				const target = window.document.body;
				const head = window.document.head;

				target.innerHTML = fs.readFileSync(`${cwd}/_before.html`, 'utf-8');

				let before_head;
				try {
					before_head = fs.readFileSync(`${cwd}/_before_head.html`, 'utf-8');
					head.innerHTML = before_head;
				} catch (err) {}

				const snapshot = config.snapshot ? config.snapshot(target) : {};

				const component = new SvelteComponent({
					target,
					hydrate: true,
					props: config.props
				});

				try {
					assert.htmlEqual(target.innerHTML, fs.readFileSync(`${cwd}/_after.html`, 'utf-8'));
				} catch (error) {
					if (shouldUpdateExpected()) {
						fs.writeFileSync(`${cwd}/_after.html`, target.innerHTML);
						console.log(`Updated ${cwd}/_after.html.`);
					} else {
						throw error;
					}
				}

				if (before_head) {
					try {
						assert.htmlEqual(head.innerHTML, fs.readFileSync(`${cwd}/_after_head.html`, 'utf-8'));
					} catch (error) {
						if (shouldUpdateExpected()) {
							fs.writeFileSync(`${cwd}/_after_head.html`, head.innerHTML);
							console.log(`Updated ${cwd}/_after_head.html.`);
						} else {
							throw error;
						}
					}
				}

				if (config.test) {
					config.test(assert, target, snapshot, component, window);
				} else {
					component.$destroy();
					assert.equal(target.innerHTML, '');
				}
			} catch (err) {
				showOutput(cwd, {
					hydratable: true
				});
				throw err;
			}

			if (config.show) showOutput(cwd, {
				hydratable: true
			});
		});
	}

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		runTest(dir, null);
	});
});

~~~

#### 2. bash

~~~
cat src/shared/dom.js; cd test/hydration/samples; for d in element-attribute*; do echo "== $d"; for f in $d/*; do echo "-- $f"; cat $f; done; done; git log --oneline -- . | head -20
~~~

**Result 2**

~~~
exit code 0, 0.5s
/usr/bin/cat: src/shared/dom.js: No such file or directory
== element-attribute-added
-- element-attribute-added/_after.html
<div class='bar'></div>-- element-attribute-added/_before.html
<div class='foo'></div>-- element-attribute-added/_config.js
export default {
	props: {
		className: 'bar'
	},

	snapshot(target) {
		const div = target.querySelector('div');

		return {
			div
		};
	},

	test(assert, target, snapshot) {
		const div = target.querySelector('div');

		assert.equal(div, snapshot.div);
	}
};-- element-attribute-added/main.svelte
<script>
	export let className;
</script>

<div class={className}></div>== element-attribute-changed
-- element-attribute-changed/_after.html
<div class='foo'></div>-- element-attribute-changed/_before.html
<div></div>-- element-attribute-changed/_config.js
export default {
	props: {
		class: 'bar'
	},

	snapshot(target) {
		const div = target.querySelector('div');

		return {
			div
		};
	},

	test(assert, target, snapshot) {
		const div = target.querySelector('div');

		assert.equal(div, snapshot.div);
	}
};-- element-attribute-changed/main.svelte
<div class='foo'></div>== element-attribute-removed
-- element-attribute-removed/_after.html
<div></div>-- element-attribute-removed/_before.html
<div class='foo'></div>-- element-attribute-removed/_config.js
export default {
	props: {
		class: 'bar'
	},

	snapshot(target) {
		const div = target.querySelector('div');

		return {
			div
		};
	},

	test(assert, target, snapshot) {
		const div = target.querySelector('div');

		assert.equal(div, snapshot.div);
	}
};-- element-attribute-removed/main.svelte
<div></div>== element-attribute-unchanged
-- element-attribute-unchanged/_after.html
<div class='foo'></div>-- element-attribute-unchanged/_before.html
<div class='foo'></div>-- element-attribute-unchanged/_config.js
export default {
	snapshot(target) {
		const div = target.querySelector('div');

		return {
			div
		};
	},

	test(assert, target, snapshot) {
		const div = target.querySelector('div');

		assert.equal(div, snapshot.div);
	}
};-- element-attribute-unchanged/main.svelte
<div class='foo'></div>b3582c7f fix hydrating <head> (#4082)
7c3e34c0 fix hydrating each else (#4253)
3f33d355 handle special null case when hydrating
12c667f8 Add failing test for null hydration
aa653558 only create fallback content if no slot is provided - fixes #2354
83a9b6af default to accessors: false (#2144)
be0a3aaf update hydration tests
206a3d01 update tests
687e3522 rename .html files to .svelte
48f1f6b4 implement `bind:this`
f45e2b70 Implement reactive assignments (#1839)
39d0b862 update hydration tests
2f86bd33 update tests to account for removal of observe
9218f203 Use a block scoped unique name for the context
97b70bcc events, bindings, if block fixes
dc29b2d4 fix component hydration
0bbd9174 more hydration
14fe89ea hydration working with elements, text nodes, tags and if blocks
dceb2b53 first, very incorrect stab at hydration
f361d428 add hydration tests

~~~

#### 3. bash

~~~
sed -n 80,215p src/runtime/internal/dom.ts; sed -n 395,460p src/compiler/compile/render_dom/wrappers/Element/index.ts; head -30 CHANGELOG.md; git log --oneline -5 -- CHANGELOG.md; git check-ignore internal compiler.js; grep -rn "claim_element(" test/js/samples | head; grep -rn "claim_" src --include=*.ts | grep -v "^src/runtime/internal/dom" | head -40; cat mocha.opts; git diff package.json
~~~

**Result 3**

~~~
exit code 0, 0.5s

export function self(fn) {
	return function(event) {
		// @ts-ignore
		if (event.target === this) fn.call(this, event);
	};
}

export function attr(node: Element, attribute: string, value?: string) {
	if (value == null) node.removeAttribute(attribute);
	else if (node.getAttribute(attribute) !== value) node.setAttribute(attribute, value);
}

export function set_attributes(node: Element & ElementCSSInlineStyle, attributes: { [x: string]: string }) {
	// @ts-ignore
	const descriptors = Object.getOwnPropertyDescriptors(node.__proto__);
	for (const key in attributes) {
		if (attributes[key] == null) {
			node.removeAttribute(key);
		} else if (key === 'style') {
			node.style.cssText = attributes[key];
		} else if (descriptors[key] && descriptors[key].set) {
			node[key] = attributes[key];
		} else {
			attr(node, key, attributes[key]);
		}
	}
}

export function set_svg_attributes(node: Element & ElementCSSInlineStyle, attributes: { [x: string]: string }) {
	for (const key in attributes) {
		attr(node, key, attributes[key]);
	}
}

export function set_custom_element_data(node, prop, value) {
	if (prop in node) {
		node[prop] = value;
	} else {
		attr(node, prop, value);
	}
}

export function xlink_attr(node, attribute, value) {
	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);
}

export function get_binding_group_value(group) {
	const value = [];
	for (let i = 0; i < group.length; i += 1) {
		if (group[i].checked) value.push(group[i].__value);
	}
	return value;
}

export function to_number(value) {
	return value === '' ? undefined : +value;
}

export function time_ranges_to_array(ranges) {
	const array = [];
	for (let i = 0; i < ranges.length; i += 1) {
		array.push({ start: ranges.start(i), end: ranges.end(i) });
	}
	return array;
}

export function children(element) {
	return Array.from(element.childNodes);
}

export function claim_element(nodes, name, attributes, svg) {
	for (let i = 0; i < nodes.length; i += 1) {
		const node = nodes[i];
		if (node.nodeName === name) {
			for (let j = 0; j < node.attributes.length; j += 1) {
				const attribute = node.attributes[j];
				if (!attributes[attribute.name]) node.removeAttribute(attribute.name);
			}
			return nodes.splice(i, 1)[0]; // TODO strip unwanted attributes
		}
	}

	return svg ? svg_element(name) : element(name);
}

export function claim_text(nodes, data) {
	for (let i = 0; i < nodes.length; i += 1) {
		const node = nodes[i];
		if (node.nodeType === 3) {
			node.data = '' + data;
			return nodes.splice(i, 1)[0];
		}
	}

	return text(data);
}

export function claim_space(nodes) {
	return claim_text(nodes, ' ');
}

export function set_data(text, data) {
	data = '' + data;
	if (text.data !== data) text.data = data;
}

export function set_input_value(input, value) {
	if (value != null || input.value) {
		input.value = value;
	}
}

export function set_input_type(input, type) {
	try {
		input.type = type;
	} catch (e) {
		// do nothing
	}
}

export function set_style(node, key, value, important) {
	node.style.setProperty(key, value, important ? 'important' : '');
}

export function select_option(select, value) {
	for (let i = 0; i < select.options.length; i += 1) {
		const option = select.options[i];

		if (option.__value === value) {
			option.selected = true;
			return;
		}
	}
}

			block.chunks.hydrate.push(
				b`@add_location(${this.var}, ${renderer.file_var}, ${loc.line - 1}, ${loc.column}, ${this.node.start});`
			);
		}
	}

	can_use_textcontent() {
		return this.is_static_content && this.fragment.nodes.every(node => node.node.type === 'Text' || node.node.type === 'MustacheTag');
	}

	get_render_statement(block: Block) {
		const { name, namespace } = this.node;

		if (namespace === 'http://www.w3.org/2000/svg') {
			return x`@svg_element("${name}")`;
		}

		if (namespace) {
			return x`@_document.createElementNS("${namespace}", "${name}")`;
		}

		const is = this.attributes.find(attr => attr.node.name === 'is');
		if (is) {
			return x`@element_is("${name}", ${is.render_chunks(block).reduce((lhs, rhs) => x`${lhs} + ${rhs}`)});`;
		}

		return x`@element("${name}")`;
	}

	get_claim_statement(nodes: Identifier) {
		const attributes = this.node.attributes
			.filter((attr) => attr.type === 'Attribute')
			.map((attr) => p`${attr.name}: true`);

		const name = this.node.namespace
			? this.node.name
			: this.node.name.toUpperCase();

		const svg = this.node.namespace === namespaces.svg ? 1 : null;

		return x`@claim_element(${nodes}, "${name}", { ${attributes} }, ${svg})`;
	}

	add_directives_in_order (block: Block) {
		interface BindingGroup {
			events: string[];
			bindings: Binding[];
		}

		type OrderedAttribute = EventHandler | BindingGroup | Binding | Action;

		const bindingGroups = events
			.map(event => ({
				events: event.event_names,
				bindings: this.bindings
					.filter(binding => binding.node.name !== 'this')
					.filter(binding => event.filter(this.node, binding.node.name))
			}))
			.filter(group => group.bindings.length);

		const this_binding = this.bindings.find(b => b.node.name === 'this');

		function getOrder (item: OrderedAttribute) {
			if (item instanceof EventHandler) {
				return item.node.start;
			} else if (item instanceof Binding) {
# Svelte changelog

## Unreleased

* Disallow two-way binding to a variable declared by an `{#await}` block ([#4012](https://github.com/sveltejs/svelte/issues/4012))
* Allow access to `let:` variables in sibling attributes on slot root ([#4173](https://github.com/sveltejs/svelte/issues/4173))
* Fix `~=` and class selector matching against values separated by any whitespace characters ([#4242](https://github.com/sveltejs/svelte/issues/4242))
* Fix code generation for `await`ed expressions that need parentheses ([#4267](https://github.com/sveltejs/svelte/issues/4267))
* Add some more known globals ([#4276](https://github.com/sveltejs/svelte/pull/4276))
* Correctly apply event modifiers to `<svelte:body>` events ([#4278](https://github.com/sveltejs/svelte/issues/4278))

## 3.17.1

* Only attach SSR mode markers to a component's `<head>` elements when compiling with `hydratable: true` ([#4258](https://github.com/sveltejs/svelte/issues/4258))

## 3.17.0

* Remove old `<head>` elements during hydration so they aren't duplicated ([#1607](https://github.com/sveltejs/svelte/issues/1607))
* Prevent text input cursor jumping in Safari with one-way binding ([#3449](https://github.com/sveltejs/svelte/issues/3449))
* Expose compiler version in dev events ([#4047](https://github.com/sveltejs/svelte/issues/4047))
* Don't run actions before their element is in the document ([#4166](https://github.com/sveltejs/svelte/issues/4166))
* Fix reactive assignments with destructuring and stores where the destructured value should be undefined ([#4170](https://github.com/sveltejs/svelte/issues/4170))
* Fix hydrating `{:else}` in `{#each}` ([#4202](https://github.com/sveltejs/svelte/issues/4202))
* Do not automatically declare variables in reactive declarations when assigning to a member expression ([#4212](https://github.com/sveltejs/svelte/issues/4212))
* Fix stringifying of attributes in SSR mode when there are spread attributes ([#4240](https://github.com/sveltejs/svelte/issues/4240))
* Only render one `<title>` in SSR mode when multiple components provide one ([#4250](https://github.com/sveltejs/svelte/pull/4250))

## 3.16.7

* Also apply actions in the order they're given along with other directives ([#2446](https://github.com/sveltejs/svelte/issues/2446), [#4156](https://github.com/sveltejs/svelte/pull/4156))
e4460e38 fix '~=' and class selectors with arbitrary whitespace (#4286)
2f81365e fix awaited expressions that need parentheses (#4283)
b39282a9 apply event modifiers to <svelte:body> events (#4279)
bda254e2 update changelog
1438994b update changelog
internal
compiler.js
test/js/samples/src-attribute-check/expected.js:31:			img0 = claim_element(nodes, "IMG", { alt: true, src: true });
test/js/samples/src-attribute-check/expected.js:33:			img1 = claim_element(nodes, "IMG", { alt: true, src: true });
test/js/samples/hydrated-void-element/expected.js:31:			img = claim_element(nodes, "IMG", { src: true, alt: true });
test/js/samples/hydrated-void-element/expected.js:33:			div = claim_element(nodes, "DIV", {});
src/runtime/internal/Component.ts:51:export function claim_component(block, parent_nodes) {
src/compiler/compile/render_dom/Block.ts:168:		claim_statement: Node,
src/compiler/compile/render_dom/Block.ts:176:			this.chunks.claim.push(b`${id} = ${claim_statement || render_statement};`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:399:					b`if (${name}) @claim_component(${name}.$$.fragment, ${parent_nodes});`
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:474:					b`@claim_component(${name}.$$.fragment, ${parent_nodes});`
src/compiler/compile/render_dom/wrappers/MustacheTag.ts:26:			parent_nodes && x`@claim_text(${parent_nodes}, ${init})`,
src/compiler/compile/render_dom/wrappers/Text.ts:80:			parent_nodes && (use_space ? x`@claim_space(${parent_nodes})` : x`@claim_text(${parent_nodes}, "${this.data}")`),
src/compiler/compile/render_dom/wrappers/Element/index.ts:299:					${node} = ${this.get_claim_statement(parent_nodes)};
src/compiler/compile/render_dom/wrappers/Element/index.ts:424:	get_claim_statement(nodes: Identifier) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:435:		return x`@claim_element(${nodes}, "${name}", { ${attributes} }, ${svg})`;
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_function","is_promise","listen","listen_dev","loop","loop_guard","measure","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","validate_component","validate_store","xlink_attr"]);
test/test.jsdiff --git a/package.json b/package.json
index 671a7e50..83fd607b 100644
--- a/package.json
+++ b/package.json
@@ -37,7 +37,7 @@
     "posttest": "agadoo internal/index.mjs",
     "prepublishOnly": "npm run lint && PUBLISH=true npm test",
     "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
-    "lint": "eslint \"{src,test}/**/*.{ts,js}\""
+    "lint": "echo noop"
   },
   "repository": {
     "type": "git",

~~~

#### 4. bash

~~~
cat test/helpers.js | sed -n 60,190p; cat test/hydration/samples/event-handler/*; cat test/hydration/samples/head-meta-hydrate-duplicate/*; ls test/runtime/samples | grep -i -E "hydrat|spread|svg" ; grep -n "hydrat" test/runtime/index.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
global.getComputedStyle = window.getComputedStyle;
global.requestAnimationFrame = null; // placeholder, filled in using set_raf
global.window = window;

// add missing ecmascript globals to window
for (const key of Object.getOwnPropertyNames(global)) {
	window[key] = window[key] || global[key];
}

// implement mock scroll
window.scrollTo = function(pageXOffset, pageYOffset) {
	window.pageXOffset = pageXOffset;
	window.pageYOffset = pageYOffset;
};

export function env() {
	window.document.title = '';
	window.document.head.innerHTML = '';
	window.document.body.innerHTML = '<main></main>';

	return window;
}

function cleanChildren(node) {
	let previous = null;

	// sort attributes
	const attributes = Array.from(node.attributes).sort((a, b) => {
		return a.name < b.name ? -1 : 1;
	});

	attributes.forEach(attr => {
		node.removeAttribute(attr.name);
	});

	attributes.forEach(attr => {
		node.setAttribute(attr.name, attr.value);
	});

	// recurse
	[...node.childNodes].forEach(child => {
		if (child.nodeType === 3) {
			// text
			if (
				node.namespaceURI === 'http://www.w3.org/2000/svg' &&
				node.tagName !== 'text' &&
				node.tagName !== 'tspan'
			) {
				node.removeChild(child);
			}

			child.data = child.data.replace(/\s+/g, '\n');

			if (previous && previous.nodeType === 3) {
				previous.data += child.data;
				previous.data = previous.data.replace(/\s+/g, '\n');

				node.removeChild(child);
				child = previous;
			}
		} else {
			cleanChildren(child);
		}

		previous = child;
	});

	// collapse whitespace
	if (node.firstChild && node.firstChild.nodeType === 3) {
		node.firstChild.data = node.firstChild.data.replace(/^\s+/, '');
		if (!node.firstChild.data) node.removeChild(node.firstChild);
	}

	if (node.lastChild && node.lastChild.nodeType === 3) {
		node.lastChild.data = node.lastChild.data.replace(/\s+$/, '');
		if (!node.lastChild.data) node.removeChild(node.lastChild);
	}
}

export function normalizeHtml(window, html) {
	try {
		const node = window.document.createElement('div');
		node.innerHTML = html
			.replace(/<!--.*?-->/g, '')
			.replace(/>[\s\r\n]+</g, '><')
			.trim();
		cleanChildren(node);
		return node.innerHTML.replace(/<\/?noscript\/?>/g, '');
	} catch (err) {
		throw new Error(`Failed to normalize HTML:\n${html}`);
	}
}

export function setupHtmlEqual() {
	const window = env();

	assert.htmlEqual = (actual, expected, message) => {
		assert.deepEqual(
			normalizeHtml(window, actual),
			normalizeHtml(window, expected),
			message
		);
	};
}

export function loadConfig(file) {
	try {
		const resolved = require.resolve(file);
		delete require.cache[resolved];

		const config = require(resolved);
		return config.default || config;
	} catch (err) {
		if (err.code === 'MODULE_NOT_FOUND') {
			return {};
		}

		throw err;
	}
}

export function addLineNumbers(code) {
	return code
		.split('\n')
		.map((line, i) => {
			i = String(i + 1);
			while (i.length < 3) i = ` ${i}`;

			return (
				colors.gray(`  ${i}: `) +
				line.replace(/^\t+/, match => match.split('\t').join('    '))
<button>click me</button><button>click me</button>export default {
	props: {
		clicked: false
	},

	snapshot(target) {
		const button = target.querySelector('button');

		return {
			button
		};
	},

	async test(assert, target, snapshot, component, window) {
		const button = target.querySelector('button');
		assert.equal(button, snapshot.button);

		await button.dispatchEvent(new window.MouseEvent('click'));

		assert.ok(component.clicked);
		assert.htmlEqual(target.innerHTML, `
			<button>click me</button>
			<p>clicked!</p>
		`);
	}
};<script>
	let clicked;
</script>

<button on:click='{() => clicked = true}'>click me</button>

{#if clicked}
	<p>clicked!</p>
{/if}<div>Just a dummy page.</div><title>Some Title</title>
<link href="/" rel="canonical">
<meta content="some description" name="description">
<meta content="some keywords" name="keywords"><div>Just a dummy page.</div><title data-svelte="svelte-1s8aodm">Some Title</title>
<link rel="canonical" href="/" data-svelte="svelte-1s8aodm">
<meta name="description" content="some description" data-svelte="svelte-1s8aodm">
<meta name="keywords" content="some keywords" data-svelte="svelte-1s8aodm">export default {
	test(assert, target, snapshot, component, window) {
		assert.equal(window.document.querySelectorAll('meta').length, 2);
	}
};
<svelte:head>
  <title>Some Title</title>
  <link rel="canonical" href="/">
  <meta name="description" content="some description">
  <meta name="keywords" content="some keywords">
</svelte:head>

<div>Just a dummy page.</div>array-literal-spread-deopt
attribute-boolean-with-spread
attribute-empty-svg
class-with-dynamic-attribute-and-spread
class-with-spread
class-with-spread-and-bind
component-slot-spread-props
deconflict-spread-i
spread-component
spread-component-dynamic
spread-component-dynamic-non-object
spread-component-dynamic-non-object-multiple-dependencies
spread-component-dynamic-undefined
spread-component-literal
spread-component-multiple-dependencies
spread-component-side-effects
spread-component-with-bind
spread-each-component
spread-each-element
spread-element
spread-element-boolean
spread-element-class
spread-element-input
spread-element-multiple
spread-element-multiple-dependencies
spread-element-readonly
spread-element-removal
spread-element-scope
spread-own-props
spread-reuse-levels
svg
svg-attributes
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-class
svg-each-block-anchor
svg-each-block-namespace
svg-foreignobject-namespace
svg-multiple
svg-no-whitespace
svg-slot-namespace
svg-spread
svg-tspan-preserve-space
svg-with-style
svg-xlink
svg-xmlns
52:	function runTest(dir, hydrate) {
58:		if (hydrate && config.skip_if_hydrate) return;
64:		(config.skip ? it.skip : solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
79:			compileOptions.hydratable = hydrate;
95:				const dir  = `${cwd}/_output/${hydrate ? 'hydratable' : 'normal'}`;
164:						hydrate,
293:	it("fails if options.hydrate is true but the component is non-hydratable", async () => {
299:				hydrate: true
301:		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);

~~~

**Solver note**

~~~
The skipping loop is the bug, since it walks `node.attributes` while that list is live; I'm writing failing tests first, in line with the existing stripping behaviour.


~~~

#### 5. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-multiple/_before.html",
 "content": "<button data-track-id=\"123\" class=\"button button--small\" id=\"button\" role=\"button\" disabled>content</button>\n<button class=\"button button--small\" data-track-id=\"123\" role=\"button\" id=\"button\" disabled>content</button>\n"
}
~~~

**Result 5**

~~~
Created test/hydration/samples/element-attribute-removed-multiple/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-multiple/_after.html",
 "content": "<button>rehydrated 0</button>\n<button>rehydrated 0</button>\n"
}
~~~

**Result 6**

~~~
Created test/hydration/samples/element-attribute-removed-multiple/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-multiple/main.svelte",
 "content": "<script>\n\texport let text;\n\tlet count = 0;\n</script>\n\n<button on:click='{() => count += 1}'>{text} {count}</button>\n<button on:click='{() => count += 1}'>{text} {count}</button>\n"
}
~~~

**Result 7**

~~~
Created test/hydration/samples/element-attribute-removed-multiple/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-multiple/_config.js",
 "content": "export default {\n\tprops: {\n\t\ttext: 'rehydrated'\n\t},\n\n\tsnapshot(target) {\n\t\treturn {\n\t\t\tbuttons: [...target.querySelectorAll('button')]\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot) {\n\t\tconst buttons = target.querySelectorAll('button');\n\n\t\tassert.equal(buttons.length, 2);\n\t\tassert.equal(buttons[0], snapshot.buttons[0]);\n\t\tassert.equal(buttons[1], snapshot.buttons[1]);\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created test/hydration/samples/element-attribute-removed-multiple/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-mixed/_before.html",
 "content": "<div data-a=\"1\" data-b=\"2\" class=\"foo\" data-c=\"3\" data-d=\"4\" id=\"old\" title=\"gone\" data-e=\"5\"><p data-a=\"1\" data-b=\"2\" lang=\"en\">nested</p></div>\n<svg data-a=\"1\" data-b=\"2\" viewBox=\"0 0 10 10\" data-c=\"3\" data-d=\"4\"><g data-a=\"1\" data-b=\"2\"></g></svg>\n<p data-a=\"1\" data-b=\"2\" id=\"spread\" data-c=\"3\" data-d=\"4\">spread</p>\n"
}
~~~

**Result 9**

~~~
Created test/hydration/samples/element-attribute-removed-mixed/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-mixed/_after.html",
 "content": "<div class=\"foo\" id=\"new\"><p lang=\"en\">nested</p></div>\n<svg viewBox=\"0 0 10 10\"><g></g></svg>\n<p id=\"spread\" data-c=\"3\">spread</p>\n"
}
~~~

**Result 10**

~~~
Created test/hydration/samples/element-attribute-removed-mixed/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-mixed/main.svelte",
 "content": "<script>\n\texport let id;\n\texport let title = undefined;\n\texport let spread;\n</script>\n\n<div class='foo' {id} {title}><p lang='en'>nested</p></div>\n<svg viewBox='0 0 10 10'><g></g></svg>\n<p {...spread}>spread</p>\n"
}
~~~

**Result 11**

~~~
Created test/hydration/samples/element-attribute-removed-mixed/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/hydration/samples/element-attribute-removed-mixed/_config.js",
 "content": "export default {\n\tprops: {\n\t\tid: 'new',\n\t\tspread: { id: 'spread', 'data-c': '3' }\n\t},\n\n\tsnapshot(target) {\n\t\treturn {\n\t\t\tdiv: target.querySelector('div'),\n\t\t\tsvg: target.querySelector('svg')\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot) {\n\t\tassert.equal(target.querySelector('div'), snapshot.div);\n\t\tassert.equal(target.querySelector('svg'), snapshot.svg);\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created test/hydration/samples/element-attribute-removed-mixed/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/hydration/samples/element-attribute-unchanged-multiple/_before.html",
 "content": "<button data-track-id=\"123\" class=\"button button--small\" id=\"button\" role=\"button\" disabled>content</button>\n"
}
~~~

**Result 13**

~~~
Created test/hydration/samples/element-attribute-unchanged-multiple/_before.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/hydration/samples/element-attribute-unchanged-multiple/_after.html",
 "content": "<button data-track-id=\"123\" class=\"button button--small\" id=\"button\" role=\"button\" disabled>content</button>\n"
}
~~~

**Result 14**

~~~
Created test/hydration/samples/element-attribute-unchanged-multiple/_after.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/hydration/samples/element-attribute-unchanged-multiple/main.svelte",
 "content": "<button data-track-id='123' class='button button--small' id='button' role='button' disabled>content</button>\n"
}
~~~

**Result 15**

~~~
Created test/hydration/samples/element-attribute-unchanged-multiple/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/hydration/samples/element-attribute-unchanged-multiple/_config.js",
 "content": "export default {\n\tsnapshot(target) {\n\t\treturn {\n\t\t\tbutton: target.querySelector('button')\n\t\t};\n\t},\n\n\ttest(assert, target, snapshot) {\n\t\tassert.equal(target.querySelector('button'), snapshot.button);\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created test/hydration/samples/element-attribute-unchanged-multiple/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "npx mocha --opts mocha.opts 2>&1 | tail -90",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 61.4s
    ✓ referenced-from-script, generate: false
    ✓ store-referenced, generate: dom
    ✓ store-referenced, generate: ssr
    ✓ store-referenced, generate: false
    ✓ store-unreferenced, generate: dom
    ✓ store-unreferenced, generate: ssr
    ✓ store-unreferenced, generate: false
    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  2690 passing (58s)
  23 pending
  4 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)

  3) hydration
       element-attribute-removed-mixed:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div class="foo" data-b="2" data-d="4" id="new"><p data-b="2" lang="en">nested</p></div><svg data-b="2" data-d="4" viewBox="0 0 10 10"><g data-b="2"></g></svg><p data-b="2" data-c="3" id="spread">spread</p>'

should loosely deep-equal

'<div class="foo" id="new"><p lang="en">nested</p></div><svg viewBox="0 0 10 10"><g></g></svg><p data-c="3" id="spread">spread</p>'
      + expected - actual

      -<div class="foo" data-b="2" data-d="4" id="new"><p data-b="2" lang="en">nested</p></div><svg data-b="2" data-d="4" viewBox="0 0 10 10"><g data-b="2"></g></svg><p data-b="2" data-c="3" id="spread">spread</p>
      +<div class="foo" id="new"><p lang="en">nested</p></div><svg viewBox="0 0 10 10"><g></g></svg><p data-c="3" id="spread">spread</p>

      at Function.assert.htmlEqual (test/helpers.js:157:10)
      at Context.<anonymous> (test/hydration/index.js:89:13)
      at processImmediate (node:internal/timers:466:21)

  4) hydration
       element-attribute-removed-multiple:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<button class="button button--small" role="button">rehydrated\n' +
  '0</button><button data-track-id="123" id="button">rehydrated\n' +
  '0</button>'

should loosely deep-equal

'<button>rehydrated\n0</button><button>rehydrated\n0</button>'
      + expected - actual

      -<button class="button button--small" role="button">rehydrated
      -0</button><button data-track-id="123" id="button">rehydrated
      +<button>rehydrated
      +0</button><button>rehydrated
       0</button>

      at Function.assert.htmlEqual (test/helpers.js:157:10)
      at Context.<anonymous> (test/hydration/index.js:89:13)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Both new cases fail exactly as the issue describes, with every other attribute left behind. The custom-elements failures come from the environment: Chrome can't launch. Next is the fix.
~~~

#### 18. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\t\t\tfor (let j = 0; j < node.attributes.length; j += 1) {\n\t\t\t\tconst attribute = node.attributes[j];\n\t\t\t\tif (!attributes[attribute.name]) node.removeAttribute(attribute.name);\n\t\t\t}\n\t\t\treturn nodes.splice(i, 1)[0]; // TODO strip unwanted attributes",
 "new": "\t\t\t// `node.attributes` is live, so only advance past attributes that are kept\n\t\t\tlet j = 0;\n\t\t\twhile (j < node.attributes.length) {\n\t\t\t\tconst attribute = node.attributes[j];\n\t\t\t\tif (attributes[attribute.name]) {\n\t\t\t\t\tj += 1;\n\t\t\t\t} else {\n\t\t\t\t\tnode.removeAttributeNode(attribute);\n\t\t\t\t}\n\t\t\t}\n\t\t\treturn nodes.splice(i, 1)[0];"
}
~~~

**Result 18**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "## Unreleased\n\n",
 "new": "## Unreleased\n\n* Fix removing attributes during hydration ([#1733](https://github.com/sveltejs/svelte/issues/1733))\n"
}
~~~

**Result 19**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\"; git status --short",
 "timeout_s": 1200
}
~~~

**Result 20**

~~~
exit code 0, 75.6s

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 43ms

src/compiler/index.ts → compiler.js...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 14 more
created compiler.js in 2.6s

> svelte@3.17.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  2692 passing (48s)
  23 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
      at processImmediate (node:internal/timers:466:21)



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/runtime/internal/dom.ts
?? test/hydration/samples/element-attribute-removed-mixed/
?? test/hydration/samples/element-attribute-removed-multiple/
?? test/hydration/samples/element-attribute-unchanged-multiple/

~~~

**Assistant**

~~~
Hydration now removes every attribute the component doesn't declare, instead of every other one. All the hydration tests pass, including three I added. The only two failures in the full suite are the custom-elements setup and teardown hooks, because Chrome can't launch here (missing `libXss.so.1`). They failed the same way before the fix, so the custom-elements tests haven't been run.

**Cause:** `claim_element` in `src/runtime/internal/dom.ts` looped over `node.attributes` by index while removing entries. That list is live, so each removal moved the next attribute into the current position and the loop skipped it. That's why the result depended on attribute order.

**Fix:** the loop now only moves forward when it keeps an attribute.

**What this means for the issue's example:** both versions of the button now end up as `<button>rehydrated 0</button>`. The reporter may have hoped the attributes would be kept, but the existing `element-attribute-removed` test expects undeclared attributes to be stripped. To keep `class`, `id` and so on, declare them in the component.

**Tests added** in `test/hydration/samples` (the first two failed before the fix):
- `element-attribute-removed-multiple`: both attribute orders from the issue.
- `element-attribute-removed-mixed`: declared and undeclared attributes together, on nested, SVG and spread elements, plus an undefined value.
- `element-attribute-unchanged-multiple`: declared attributes are all kept.

I also added a changelog entry. It links to issue #1733, a number I recalled from memory because the issue text doesn't give one, so please check it before merging.
~~~

Session completed.
