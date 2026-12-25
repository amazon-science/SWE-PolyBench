# sveltejs__svelte-6525

Local evaluation result: resolved.

Submitted patch SHA-256: `4a227587a20904cf4fc44b4beb5c0fc7b5e6f0ddb78165c6a57403f5f7067846`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; head -20 CHANGELOG.md; grep -n '"scripts"' -A25 package.json; cat src/runtime/internal/dom.ts | head -420; ls test test/js test/js/samples | head -150
~~~

**Result 1**

~~~
exit code 0, 0.7s
33307a54c update changelog
d9da22ac0 fix AST .end index for expressions in attributes (#6542)
8b09e6181 update changelog
5cfefeb6e support rendering components in a shadow dom (#5870)
a6448185d update changelog
 M package-lock.json
 M package.json
# Svelte changelog

## Unreleased

* Support rendering a component in a shadow DOM ([#5869](https://github.com/sveltejs/svelte/issues/5869))
* Fix `.end` in AST for expressions inside attributes ([#6258](https://github.com/sveltejs/svelte/issues/6258))
* Various hydration improvements and fixes ([#6449](https://github.com/sveltejs/svelte/pull/6449))

## 3.39.0

* Support `bind:group` in SSR ([#4621](https://github.com/sveltejs/svelte/pull/4621))
* Add a11y warning `a11y-mouse-events-have-key-events` which checks that `mouseover`/`mouseout` are accompanied by `focus`/`blur` event handlers ([#5938](https://github.com/sveltejs/svelte/pull/5938))
* Make it possible to silence more warnings ([#5954](https://github.com/sveltejs/svelte/issues/5954))
* Add `|trusted` event modifier ([#6137](https://github.com/sveltejs/svelte/issues/6137))
* Add `varsReport` compiler option to include all variables reference in the component in the `variables` report ([#6192](https://github.com/sveltejs/svelte/pull/6192))
* Add `errorMode` compiler option to try to continue compiling when an error is detected ([#6194](https://github.com/sveltejs/svelte/pull/6194))
* Expose `svelte/ssr` which exports lifecycle methods as no-ops ([#6416](https://github.com/sveltejs/svelte/pull/6416))
* Add `getAllContexts` ([#6447](https://github.com/sveltejs/svelte/issues/6447))
* Throw proper error for `export default function() {}` and `export default class {}` rather than crashing the compiler ([#3275](https://github.com/sveltejs/svelte/issues/3275))
* Fix SSR rendering of falsy `input` values ([#4551](https://github.com/sveltejs/svelte/issues/4551))
68:  "scripts": {
69-    "test": "mocha",
70-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
71-    "quicktest": "mocha",
72-    "precoverage": "c8 mocha",
73-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
74-    "codecov": "codecov",
75-    "precodecov": "npm run coverage",
76-    "build": "rollup -c && npm run tsd",
77-    "prepare": "npm run build",
78-    "dev": "rollup -cw",
79-    "pretest": "npm run build",
80-    "posttest": "agadoo internal/index.mjs",
81-    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
82-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
83-    "lint": "echo noop"
84-  },
85-  "repository": {
86-    "type": "git",
87-    "url": "https://github.com/sveltejs/svelte.git"
88-  },
89-  "keywords": [
90-    "UI",
91-    "framework",
92-    "templates",
93-    "templating"
import { has_prop } from './utils';

// Track which nodes are claimed during hydration. Unclaimed nodes can then be removed from the DOM
// at the end of hydration without touching the remaining nodes.
let is_hydrating = false;

export function start_hydrating() {
	is_hydrating = true;
}
export function end_hydrating() {
	is_hydrating = false;
}

type NodeEx = Node & {
	claim_order?: number,
	hydrate_init? : true,
	actual_end_child?: NodeEx,
	childNodes: NodeListOf<NodeEx>,
};

function upper_bound(low: number, high: number, key: (index: number) => number, value: number) {
	// Return first index of value larger than input value in the range [low, high)
	while (low < high) {
		const mid = low + ((high - low) >> 1);
		if (key(mid) <= value) {
			low = mid + 1;
		} else {
			high = mid;
		}
	}
	return low;
}

function init_hydrate(target: NodeEx) {
	if (target.hydrate_init) return;
	target.hydrate_init = true;

	type NodeEx2 = NodeEx & {claim_order: number};

	// We know that all children have claim_order values since the unclaimed have been detached if target is not <head>
	let children: ArrayLike<NodeEx2> = target.childNodes as NodeListOf<NodeEx2>;

	// If target is <head>, there may be children without claim_order
	if (target.nodeName === 'HEAD') {
		const myChildren = [];
		for (let i = 0; i < children.length; i++) {
			const node = children[i];
			if (node.claim_order !== undefined) {
				myChildren.push(node);
			}
		}
		children = myChildren;
	}

	/*
	* Reorder claimed children optimally.
	* We can reorder claimed children optimally by finding the longest subsequence of
	* nodes that are already claimed in order and only moving the rest. The longest
	* subsequence subsequence of nodes that are claimed in order can be found by
	* computing the longest increasing subsequence of .claim_order values.
	*
	* This algorithm is optimal in generating the least amount of reorder operations
	* possible.
	*
	* Proof:
	* We know that, given a set of reordering operations, the nodes that do not move
	* always form an increasing subsequence, since they do not move among each other
	* meaning that they must be already ordered among each other. Thus, the maximal
	* set of nodes that do not move form a longest increasing subsequence.
	*/

	// Compute longest increasing subsequence
	// m: subsequence length j => index k of smallest value that ends an increasing subsequence of length j
	const m = new Int32Array(children.length + 1);
	// Predecessor indices + 1
	const p = new Int32Array(children.length);

	m[0] = -1;
	let longest = 0;
	for (let i = 0; i < children.length; i++) {
		const current = children[i].claim_order;
		// Find the largest subsequence length such that it ends in a value less than our current value

		// upper_bound returns first greater value, so we subtract one
		// with fast path for when we are on the current longest subsequence
		const seqLen = ((longest > 0 && children[m[longest]].claim_order <= current) ? longest + 1 : upper_bound(1, longest, idx => children[m[idx]].claim_order, current)) - 1;

		p[i] = m[seqLen] + 1;

		const newLen = seqLen + 1;

		// We can guarantee that curre
...[1317 characters omitted]...
tyles;
		append_stylesheet(append_styles_to, style);
	}
}

export function get_root_for_node(node: Node) {
	if (!node) return document;

	return (node.getRootNode ? node.getRootNode() : node.ownerDocument); // check for getRootNode because IE is still supported
}

function get_root_for_styles(node: Node) {
	const root = get_root_for_node(node);
	return (root as ShadowRoot).host ? root as ShadowRoot : root as Document;
}

export function append_empty_stylesheet(node: Node) {
	const style_element = element('style') as HTMLStyleElement;
	append_stylesheet(get_root_for_styles(node), style_element);
	return style_element;
}

function append_stylesheet(node: ShadowRoot | Document, style: HTMLStyleElement) {
	append((node as Document).head || node, style);
}

export function append(target: NodeEx, node: NodeEx) {
	if (is_hydrating) {
		init_hydrate(target);

		if ((target.actual_end_child === undefined) || ((target.actual_end_child !== null) && (target.actual_end_child.parentElement !== target))) {
			target.actual_end_child = target.firstChild;
		}

		// Skip nodes of undefined ordering
		while ((target.actual_end_child !== null) && (target.actual_end_child.claim_order === undefined)) {
			target.actual_end_child = target.actual_end_child.nextSibling;
		}

		if (node !== target.actual_end_child) {
			// We only insert if the ordering of this node should be modified or the parent node is not target
			if (node.claim_order !== undefined || node.parentNode !== target) {
				target.insertBefore(node, target.actual_end_child);
			}
		} else {
			target.actual_end_child = node.nextSibling;
		}
	} else if (node.parentNode !== target) {
		target.appendChild(node);
	}
}

export function insert(target: NodeEx, node: NodeEx, anchor?: NodeEx) {
	if (is_hydrating && !anchor) {
		append(target, node);
	} else if (node.parentNode !== target || node.nextSibling != anchor) {
		target.insertBefore(node, anchor || null);
	}
}

export function detach(node: Node) {
	node.parentNode.removeChild(node);
}

export function destroy_each(iterations, detaching) {
	for (let i = 0; i < iterations.length; i += 1) {
		if (iterations[i]) iterations[i].d(detaching);
	}
}

export function element<K extends keyof HTMLElementTagNameMap>(name: K) {
	return document.createElement<K>(name);
}

export function element_is<K extends keyof HTMLElementTagNameMap>(name: K, is: string) {
	return document.createElement<K>(name, { is });
}

export function object_without_properties<T, K extends keyof T>(obj: T, exclude: K[]) {
	const target = {} as Pick<T, Exclude<keyof T, K>>;
	for (const k in obj) {
		if (
			has_prop(obj, k)
			// @ts-ignore
			&& exclude.indexOf(k) === -1
		) {
			// @ts-ignore
			target[k] = obj[k];
		}
	}
	return target;
}

export function svg_element<K extends keyof SVGElementTagNameMap>(name: K): SVGElement {
	return document.createElementNS<K>('http://www.w3.org/2000/svg', name);
}

export function text(data: string) {
	return document.createTextNode(data);
}

export function space() {
	return text(' ');
}

export function empty() {
	return text('');
}

export function listen(node: EventTarget, event: string, handler: EventListenerOrEventListenerObject, options?: boolean | AddEventListenerOptions | EventListenerOptions) {
	node.addEventListener(event, handler, options);
	return () => node.removeEventListener(event, handler, options);
}

export function prevent_default(fn) {
	return function(event) {
		event.preventDefault();
		// @ts-ignore
		return fn.call(this, event);
	};
}

export function stop_propagation(fn) {
	return function(event) {
		event.stopPropagation();
		// @ts-ignore
		return fn.call(this, event);
	};
}

export function self(fn) {
	return function(event) {
		// @ts-ignore
		if (event.target === this) fn.call(this, event);
	};
}

export function trusted(fn) {
	return function(event) {
		// @ts-ignore
		if (event.isTrusted) fn.call(this, event);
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
		} else if (key === '__value') {
			(node as any).value = node[key] = attributes[key];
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
		node[prop] = typeof node[prop] === 'boolean' && value === '' ? true : value;
	} else {
		attr(node, prop, value);
	}
}

export function xlink_attr(node, attribute, value) {
	node.setAttributeNS('http://www.w3.org/1999/xlink', attribute, value);
}

export function get_binding_group_value(group, __value, checked) {
	const value = new Set();
	for (let i = 0; i < group.length; i += 1) {
		if (group[i].checked) value.add(group[i].__value);
	}
	if (!checked) {
		value.delete(__value);
	}
	return Array.from(value);
}

export function to_number(value) {
	return value === '' ? null : +value;
}

export function time_ranges_to_array(ranges) {
	const array = [];
	for (let i = 0; i < ranges.length; i += 1) {
		array.push({ start: ranges.start(i), end: ranges.end(i) });
	}
	return array;
}

type ChildNodeEx = ChildNode & NodeEx;

type ChildNodeArray = ChildNodeEx[] & {
	claim_info?: {
		/**
		 * The index of the last claimed element
		 */
		last_index: number;
		/**
		 * The total number of elements claimed
		 */
		total_claimed: number;
	}
};

export function children(element: Element) {
	return Array.from(element.childNodes);
}

function init_claim_info(nodes: ChildNodeArray) {
	if (nodes.claim_info === undefined) {
		nodes.claim_info = {last_index: 0, total_claimed: 0};
	}
}

function claim_node<R extends ChildNodeEx>(nodes: ChildNodeArray, predicate: (node: ChildNodeEx) => node is R, processNode: (node: ChildNodeEx) => ChildNodeEx | undefined, createNode: () => R, dontUpdateLastIndex: boolean = false) {
	// Try to find nodes in an order such that we lengthen the longest increasing subsequence
	init_claim_info(nodes);

	const resultNode = (() => {
		// We first try to find an element after the previous one
		for (let i = nodes.claim_info.last_index; i < nodes.length; i++) {
			const node = nodes[i];

			if (predicate(node)) {
				const replacement = processNode(node);

				if (replacement === undefined) {
					nodes.splice(i, 1);
				} else {
					nodes[i] = replacement;
				}
				if (!dontUpdateLastIndex) {
					nodes.claim_info.last_index = i;
				}
				return node;
			}
		}


		// Otherwise, we try to find one before
		// We iterate in reverse so that we don't go too far back
		for (let i = nodes.claim_info.last_index - 1; i >= 0; i--) {
			const node = nodes[i];

			if (predicate(node)) {
				const replacement = processNode(node);

				if (replacement === undefined) {
					nodes.splice(i, 1);
				} else {
					nodes[i] = replacement;
				}
				if (!dontUpdateLastIndex) {
					nodes.claim_info.last_index = i;
				} else if (replacement === undefined) {
					// Since we spliced before the last_index, we decrease it
					nodes.claim_info.last_index--;
				}
				return node;
			}
		}

		// If we can't find any matching node, we create a new one
		return createNode();
test:
css
custom-elements
helpers.ts
hydration
js
motion
parser
preprocess
runtime
runtime-puppeteer
server-side-rendering
setup.js
sourcemaps
stats
store
test.ts
tsconfig.json
validator
vars

test/js:
README.md
index.ts
samples
update.js

test/js/samples:
action
action-custom-event-handler
bind-online
bind-open
bind-width-height
bindings-readonly-order
capture-inject-dev-only
capture-inject-state
collapses-text-around-comments
component-static
component-static-array
component-static-immutable
component-static-immutable2
component-static-var
component-store-access-invalidate
component-store-file-invalidate
component-store-reassign-invalidate
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
data-attribute
debug-empty
debug-foo
debug-foo-bar-baz-things
debug-hoisted
debug-no-dependencies
debug-ssr-foo
deconflict-builtins
deconflict-globals
dev-warning-missing-data-computed
dont-invalidate-this
dynamic-import
each-block-array-literal
each-block-changed-check
each-block-keyed
each-block-keyed-animated
empty-dom
event-handler-dynamic
event-handler-no-passive
event-modifiers
head-no-whitespace
hoisted-const
hoisted-let
hydrated-void-element
if-block-complex
if-block-no-update
if-block-simple
import-meta
initial-context
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
inline-style-without-updates
input-files
input-no-initial-value
input-range
input-value
input-without-blowback-guard
instrumentation-script-if-no-block
instrumentation-script-main-block
instrumentation-script-x-equals-x
instrumentation-template-if-no-block
instrumentation-template-x-equals-x
legacy-input-type
loop-protect
media-bindings
non-imported-component
non-mutable-reference
optional-chaining
reactive-class-optimized
reactive-values-non-topologically-ordered
reactive-values-non-writable-dependencies
select-dynamic-value
setup-method
src-attribute-check
ssr-no-oncreate-etc
ssr-preserve-comments
svg-title
title
transition-local
transition-repeated-outro
unchanged-expression
unreferenced-state-not-invalidated
use-elements-as-anchors
valid-inner-html-for-static-element
video-bindings
window-binding-online
window-binding-scroll

~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "hydrat|@append|@insert|'append'|'insert'|\binsert\b|\bappend\b|@detach" src --include=*.ts | grep -v "internal/dom.ts"; cat test/js/index.ts; cat src/runtime/internal/Component.ts src/runtime/internal/dev.ts | head -330
~~~

**Result 2**

~~~
exit code 0, 0.3s
src/runtime/internal/dev.ts:1:import { custom_event, append, insert, detach, listen, attr } from './dom';
src/runtime/internal/dev.ts:10:	append(target, node);
src/runtime/internal/dev.ts:15:	insert(target, node, anchor);
src/runtime/internal/dev.ts:112:	hydrate?: boolean;
src/runtime/internal/keyed_each.ts:57:	function insert(block) {
src/runtime/internal/keyed_each.ts:81:			insert(new_block);
src/runtime/internal/keyed_each.ts:87:			insert(new_block);
src/runtime/internal/keyed_each.ts:100:	while (n) insert(new_blocks[n - 1]);
src/runtime/internal/Component.ts:4:import { children, detach, start_hydrating, end_hydrating } from './dom';
src/runtime/internal/Component.ts:15:	/* hydrate */ h: () => void;
src/runtime/internal/Component.ts:159:		if (options.hydrate) {
src/runtime/internal/Component.ts:160:			start_hydrating();
src/runtime/internal/Component.ts:172:		end_hydrating();
src/compiler/utils/mapped_code.ts:164:		// append other lines
src/compiler/interfaces.ts:137:	hydratable?: boolean;
src/compiler/compile/index.ts:25:	'hydratable',
src/compiler/compile/render_dom/Block.ts:48:		hydrate: Array<Node | Node[]>;
src/compiler/compile/render_dom/Block.ts:96:			hydrate: [],
src/compiler/compile/render_dom/Block.ts:175:		if (this.renderer.options.hydratable) {
src/compiler/compile/render_dom/Block.ts:180:			this.chunks.mount.push(b`@append(${parent_node}, ${id});`);
src/compiler/compile/render_dom/Block.ts:181:			if (is_head(parent_node) && !no_detach) this.chunks.destroy.push(b`@detach(${id});`);
src/compiler/compile/render_dom/Block.ts:183:			this.chunks.mount.push(b`@insert(#target, ${id}, #anchor);`);
src/compiler/compile/render_dom/Block.ts:184:			if (!no_detach) this.chunks.destroy.push(b`if (detaching) @detach(${id});`);
src/compiler/compile/render_dom/Block.ts:255:			this.chunks.hydrate.push(b`this.first = ${this.first};`);
src/compiler/compile/render_dom/Block.ts:258:		if (this.chunks.create.length === 0 && this.chunks.hydrate.length === 0) {
src/compiler/compile/render_dom/Block.ts:261:			const hydrate = this.chunks.hydrate.length > 0 && (
src/compiler/compile/render_dom/Block.ts:262:				this.renderer.options.hydratable
src/compiler/compile/render_dom/Block.ts:264:					: this.chunks.hydrate
src/compiler/compile/render_dom/Block.ts:269:				${hydrate}
src/compiler/compile/render_dom/Block.ts:273:		if (this.renderer.options.hydratable || this.chunks.claim.length > 0) {
src/compiler/compile/render_dom/Block.ts:274:			if (this.chunks.claim.length === 0 && this.chunks.hydrate.length === 0) {
src/compiler/compile/render_dom/Block.ts:279:					${this.renderer.options.hydratable && this.chunks.hydrate.length > 0 && b`this.h();`}
src/compiler/compile/render_dom/Block.ts:284:		if (this.renderer.options.hydratable && this.chunks.hydrate.length > 0) {
src/compiler/compile/render_dom/Block.ts:285:			properties.hydrate = x`function #hydrate() {
src/compiler/compile/render_dom/Block.ts:286:				${this.chunks.hydrate}
src/compiler/compile/render_dom/Block.ts:374:			h: ${properties.hydrate},
src/compiler/compile/render_dom/Block.ts:423:			this.chunks.hydrate.length > 0 ||
src/compiler/compile/render_dom/index.ts:54:				@append_styles(target, "${component.stylesheet.id}", "${styles}");
src/compiler/compile/render_dom/index.ts:70:	if (options.dev && !options.hydratable) {
src/compiler/compile/render_dom/index.ts:72:			b`throw new @_Error("options.hydrate only works if the component was compiled with the \`hydratable: true\` option");`
src/compiler/compile/render_dom/index.ts:264:			const insert = (reassigned || export_name)
src/compiler/compile/render_dom/index.ts:269:				return b`@validate_store(${name}, '${name}'); ${insert}`;
src/compiler/compile/render_dom/index.ts:272:			return insert;
src/compiler/compile/render_dom/index.ts:492:							@insert(options.target, this, options.anchor);
src/compiler/compile/render_dom/wrappers/Slot.ts:141:		if (renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:275:			if (this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:424:		if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:518:		if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:222:		if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/Title.ts:98:			block.chunks.hydrate.push(b`@_document.title = ${value};`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:430:			if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:505:				block.chunks.hydrate.push(b`@set_style(${css_custom_properties_wrapper}, "display", "contents");`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:514:					block.chunks.hydrate.push(b`@set_style(${css_custom_properties_wrapper}, "${attr.name}", ${init});`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:529:			if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:545:					block.chunks.mount.push(b`@append(${parent_node}, ${css_custom_properties_wrapper})`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:547:						block.chunks.destroy.push(b`@detach(${css_custom_properties_wrapper});`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:550:					block.chunks.mount.push(b`@insert(#target, ${css_custom_properties_wrapper}, #anchor);`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:553:					block.chunks.destroy.push(b`if (detaching) @detach(${css_custom_properties_wrapper});`);
src/compiler/compile/render_dom/wrappers/KeyBlock.ts:88:		if (this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:212:		if (parent_nodes && this.renderer.options.hydratable) {
src/compiler/compile/render_dom/wrap
...[8140 characters omitted]...
olved}/_config.js`);

			const input = fs.readFileSync(`${resolved}/input.svelte`, 'utf-8').replace(/\s+$/, '').replace(/\r/g, '');

			let actual;

			try {
				const options = Object.assign(config.options || {});

				actual = svelte.compile(input, options).js.code.replace(/generated by Svelte v\d+\.\d+\.\d+(-\w+\.\d+)?/, 'generated by Svelte vX.Y.Z');
			} catch (err) {
				console.log(err.frame);
				throw err;
			}

			const output = `${resolved}/_actual.js`;
			fs.writeFileSync(output, actual);

			const expectedPath = `${resolved}/expected.js`;

			let expected = '';
			try {
				expected = fs.readFileSync(expectedPath, 'utf-8');
			} catch (error) {
				console.log(error);
				if (error.code === 'ENOENT') {
					// missing expected.js
					fs.writeFileSync(expectedPath, actual);
				}
			}

			try {
				assert.equal(
					actual.trim().replace(/^[ \t]+$/gm, '').replace(/\r/g, ''),
					expected.trim().replace(/^[ \t]+$/gm, '').replace(/\r/g, '')
				);
			} catch (error) {
				if (shouldUpdateExpected()) {
					fs.writeFileSync(expectedPath, actual);
					console.log(`Updated ${expectedPath}.`);
				} else {
					throw error;
				}
			}
		});
	});
});
import { add_render_callback, flush, schedule_update, dirty_components } from './scheduler';
import { current_component, set_current_component } from './lifecycle';
import { blank_object, is_empty, is_function, run, run_all, noop } from './utils';
import { children, detach, start_hydrating, end_hydrating } from './dom';
import { transition_in } from './transitions';

/**
 * INTERNAL, DO NOT USE. Code may change at any time.
 */
export interface Fragment {
	key: string|null;
	first: null;
	/* create  */ c: () => void;
	/* claim   */ l: (nodes: any) => void;
	/* hydrate */ h: () => void;
	/* mount   */ m: (target: HTMLElement, anchor: any) => void;
	/* update  */ p: (ctx: any, dirty: any) => void;
	/* measure */ r: () => void;
	/* fix     */ f: () => void;
	/* animate */ a: () => void;
	/* intro   */ i: (local: any) => void;
	/* outro   */ o: (local: any) => void;
	/* destroy */ d: (detaching: 0|1) => void;
}
interface T$$ {
	dirty: number[];
	ctx: null|any;
	bound: any;
	update: () => void;
	callbacks: any;
	after_update: any[];
	props: Record<string, 0 | string>;
	fragment: null|false|Fragment;
	not_equal: any;
	before_update: any[];
	context: Map<any, any>;
	on_mount: any[];
	on_destroy: any[];
	skip_bound: boolean;
	on_disconnect: any[];
	root:Element|ShadowRoot
}

export function bind(component, name, callback) {
	const index = component.$$.props[name];
	if (index !== undefined) {
		component.$$.bound[index] = callback;
		callback(component.$$.ctx[index]);
	}
}

export function create_component(block) {
	block && block.c();
}

export function claim_component(block, parent_nodes) {
	block && block.l(parent_nodes);
}

export function mount_component(component, target, anchor, customElement) {
	const { fragment, on_mount, on_destroy, after_update } = component.$$;

	fragment && fragment.m(target, anchor);

	if (!customElement) {
		// onMount happens before the initial afterUpdate
		add_render_callback(() => {

			const new_on_destroy = on_mount.map(run).filter(is_function);
			if (on_destroy) {
				on_destroy.push(...new_on_destroy);
			} else {
				// Edge case - component was destroyed immediately,
				// most likely as a result of a binding initialising
				run_all(new_on_destroy);
			}
			component.$$.on_mount = [];
		});
	}

	after_update.forEach(add_render_callback);
}

export function destroy_component(component, detaching) {
	const $$ = component.$$;
	if ($$.fragment !== null) {
		run_all($$.on_destroy);

		$$.fragment && $$.fragment.d(detaching);

		// TODO null out other refs, including component.$$ (but need to
		// preserve final state?)
		$$.on_destroy = $$.fragment = null;
		$$.ctx = [];
	}
}

function make_dirty(component, i) {
	if (component.$$.dirty[0] === -1) {
		dirty_components.push(component);
		schedule_update();
		component.$$.dirty.fill(0);
	}
	component.$$.dirty[(i / 31) | 0] |= (1 << (i % 31));
}

export function init(component, options, instance, create_fragment, not_equal, props, append_styles, dirty = [-1]) {
	const parent_component = current_component;
	set_current_component(component);

	const $$: T$$ = component.$$ = {
		fragment: null,
		ctx: null,

		// state
		props,
		update: noop,
		not_equal,
		bound: blank_object(),

		// lifecycle
		on_mount: [],
		on_destroy: [],
		on_disconnect: [],
		before_update: [],
		after_update: [],
		context: new Map(parent_component ? parent_component.$$.context : options.context || []),

		// everything else
		callbacks: blank_object(),
		dirty,
		skip_bound: false,
		root: options.target || parent_component.$$.root
	};

	append_styles && append_styles($$.root);

	let ready = false;

	$$.ctx = instance
		? instance(component, options.props || {}, (i, ret, ...rest) => {
			const value = rest.length ? rest[0] : ret;
			if ($$.ctx && not_equal($$.ctx[i], $$.ctx[i] = value)) {
				if (!$$.skip_bound && $$.bound[i]) $$.bound[i](value);
				if (ready) make_dirty(component, i);
			}
			return ret;
		})
		: [];

	$$.update();
	ready = true;
	run_all($$.before_update);

	// `false` as a special case of no DOM component
	$$.fragment = create_fragment ? create_fragment($$.ctx) : false;

	if (options.target) {
		if (options.hydrate) {
			start_hydrating();
			const nodes = children(options.target);
			// eslint-disable-next-line @typescript-eslint/no-non-null-assertion
			$$.fragment && $$.fragment!.l(nodes);
			nodes.forEach(detach);
		} else {
			// eslint-disable-next-line @typescript-eslint/no-non-null-assertion
			$$.fragment && $$.fragment!.c();
		}

		if (options.intro) transition_in(component.$$.fragment);
		mount_component(component, options.target, options.anchor, options.customElement);
		end_hydrating();
		flush();
	}

	set_current_component(parent_component);
}

export let SvelteElement;
if (typeof HTMLElement === 'function') {
	SvelteElement = class extends HTMLElement {
		$$: T$$;
		$$set?: ($$props: any) => void;
		constructor() {
			super();
			this.attachShadow({ mode: 'open' });
		}

		connectedCallback() {
			const { on_mount } = this.$$;
			this.$$.on_disconnect = on_mount.map(run).filter(is_function);

			// @ts-ignore todo: improve typings
			for (const key in this.$$.slotted) {
				// @ts-ignore todo: improve typings
				this.appendChild(this.$$.slotted[key]);
			}
		}

		attributeChangedCallback(attr, _oldValue, newValue) {
			this[attr] = newValue;
		}

		disconnectedCallback() {
			run_all(this.$$.on_disconnect);
		}

		$destroy() {
			destroy_component(this, 1);
			this.$destroy = noop;
		}

		$on(type, callback) {
			// TODO should this delegate to addEventListener?
			const callbacks = (this.$$.callbacks[type] || (this.$$.callbacks[type] = []));
			callbacks.push(callback);

			return () => {
				const index = callbacks.indexOf(callback);
				if (index !== -1) callbacks.splice(index, 1);
			};
		}

		$set($$props) {
			if (this.$$set && !is_empty($$props)) {
				this.$$.skip_bound = true;
				this.$$set($$props);
				this.$$.skip_bound = false;
			}
		}
	};
}

/**
 * Base class for Svelte components. Used when dev=false.
 */
export class SvelteComponent {
	$$: T$$;
	$$set?: ($$props: any) => void;

	$destroy() {
		destroy_component(this, 1);
		this.$destroy = noop;
	}

	$on(type, callback) {
		const callbacks = (this.$$.callbacks[type] || (this.$$.callbacks[type] = []));
		callbacks.push(callback);

		return () => {
			const index = callbacks.indexOf(callback);
			if (index !== -1) callbacks.splice(index, 1);
		};
	}

	$set($$props) {
		if (this.$$set && !is_empty($$props)) {
			this.$$.skip_bound = true;
			this.$$set($$props);
			this.$$.skip_bound = false;
		}
	}
}
import { custom_event, append, insert, detach, listen, attr } from './dom';
import { SvelteComponent } from './Component';

export function dispatch_dev<T=any>(type: string, detail?: T) {
	document.dispatchEvent(custom_event(type, { version: '__VERSION__', ...detail }, true));
}

export function append_dev(target: Node, node: Node) {
	dispatch_dev('SvelteDOMInsert', { target, node });
	append(target, node);
}

export function insert_dev(target: Node, node: Node, anchor?: Node) {
	dispatch_dev('SvelteDOMInsert', { target, node, anchor });
	insert(target, node, anchor);
}

export function detach_dev(node: Node) {
	dispatch_dev('SvelteDOMRemove', { node });
	detach(node);
}

export function detach_between_dev(before: Node, after: Node) {
	while (before.nextSibling && before.nextSibling !== after) {
		detach_dev(before.nextSibling);
	}
}

export function detach_before_dev(after: Node) {
	while (after.previousSibling) {
		detach_dev(after.previousSibling);
	}
}

export function detach_after_dev(before: Node) {
	while (before.nextSibling) {
		detach_dev(before.nextSibling);
	}
}

export function listen_dev(node: Node, event: string, handler: EventListenerOrEventListenerObject, options?: boolean | AddEventListenerOptions | EventListenerOptions, has_prevent_default?: boolean, has_stop_propagation?: boolean) {
	const modifiers = options === true ? [ 'capture' ] : options ? Array.from(Object.keys(options)) : [];
	if (has_prevent_default) modifiers.push('preventDefault');
	if (has_stop_propagation) modifiers.push('stopPropagation');

	dispatch_dev('SvelteDOMAddEventListener', { node, event, handler, modifiers });

	const dispose = listen(node, event, handler, options);
	return () => {
		dispatch_dev('SvelteDOMRemoveEventListener', { node, event, handler, modifiers });
		dispose();
	};
}

export function attr_dev(node: Element, attribute: string, value?: string) {
	attr(node, attribute, value);

	if (value == null) dispatch_dev('SvelteDOMRemoveAttribute', { node, attribute });
	else dispatch_dev('SvelteDOMSetAttribute', { node, attribute, value });
}

export function prop_dev(node: Element, property: string, value?: any) {
	node[property] = value;

	dispatch_dev('SvelteDOMSetProperty', { node, property, value });
}


~~~

#### 3. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/Block.ts; cat src/compiler/compile/Component.ts | sed -n 200,420p; cat test/js/samples/hydrated-void-element/*; ls test/js/samples | grep -i hydr; grep -rln "hydratable" test --include=*.js --include=*.ts; cat test/hydration/index.ts
~~~

**Result 3**

~~~
exit code 0, 0.5s
import Renderer from './Renderer';
import Wrapper from './wrappers/shared/Wrapper';
import { b, x } from 'code-red';
import { Node, Identifier, ArrayPattern } from 'estree';
import { is_head } from './wrappers/shared/is_head';

export interface Bindings {
	object: Identifier;
	property: Identifier;
	snippet: Node;
	store: string;
	modifier: (node: Node) => Node;
}

export interface BlockOptions {
	parent?: Block;
	name: Identifier;
	type: string;
	renderer?: Renderer;
	comment?: string;
	key?: Identifier;
	bindings?: Map<string, Bindings>;
	dependencies?: Set<string>;
}

export default class Block {
	parent?: Block;
	renderer: Renderer;
	name: Identifier;
	type: string;
	comment?: string;

	wrappers: Wrapper[];

	key: Identifier;
	first: Identifier;

	dependencies: Set<string> = new Set();

	bindings: Map<string, Bindings>;
	binding_group_initialised: Set<string> = new Set();

	chunks: {
		declarations: Array<Node | Node[]>;
		init: Array<Node | Node[]>;
		create: Array<Node | Node[]>;
		claim: Array<Node | Node[]>;
		hydrate: Array<Node | Node[]>;
		mount: Array<Node | Node[]>;
		measure: Array<Node | Node[]>;
		fix: Array<Node | Node[]>;
		animate: Array<Node | Node[]>;
		intro: Array<Node | Node[]>;
		update: Array<Node | Node[]>;
		outro: Array<Node | Node[]>;
		destroy: Array<Node | Node[]>;
	};

	event_listeners: Node[] = [];

	maintain_context: boolean;
	has_animation: boolean;
	has_intros: boolean;
	has_outros: boolean;
	has_intro_method: boolean; // could have the method without the transition, due to siblings
	has_outro_method: boolean;
	outros: number;

	aliases: Map<string, Identifier>;
	variables: Map<string, { id: Identifier; init?: Node }> = new Map();
	get_unique_name: (name: string) => Identifier;

	has_update_method = false;
	autofocus: string;

	constructor(options: BlockOptions) {
		this.parent = options.parent;
		this.renderer = options.renderer;
		this.name = options.name;
		this.type = options.type;
		this.comment = options.comment;

		this.wrappers = [];

		// for keyed each blocks
		this.key = options.key;
		this.first = null;

		this.bindings = options.bindings;

		this.chunks = {
			declarations: [],
			init: [],
			create: [],
			claim: [],
			hydrate: [],
			mount: [],
			measure: [],
			fix: [],
			animate: [],
			intro: [],
			update: [],
			outro: [],
			destroy: []
		};

		this.has_animation = false;
		this.has_intro_method = false; // a block could have an intro method but not intro transitions, e.g. if a sibling block has intros
		this.has_outro_method = false;
		this.outros = 0;

		this.get_unique_name = this.renderer.component.get_unique_name_maker();

		this.aliases = new Map();
		if (this.key) this.aliases.set('key', this.get_unique_name('key'));
	}

	assign_variable_names() {
		const seen: Set<string> = new Set();
		const dupes: Set<string> = new Set();

		let i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;

			if (seen.has(wrapper.var.name)) {
				dupes.add(wrapper.var.name);
			}

			seen.add(wrapper.var.name);
		}

		const counts = new Map();
		i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;

			let suffix = '';
			if (dupes.has(wrapper.var.name)) {
				const i = counts.get(wrapper.var.name) || 0;
				counts.set(wrapper.var.name, i + 1);
				suffix = i;
			}
			wrapper.var.name = this.get_unique_name(wrapper.var.name + suffix).name;
		}
	}

	add_dependencies(dependencies: Set<string>) {
		dependencies.forEach(dependency => {
			this.dependencies.add(dependency);
		});

		this.has_update_method = true;
		if (this.parent) {
			this.parent.add_dependencies(dependencies);
		}
	}

	add_element(
		id: Identifier,
		render_statement: Node,
		claim_statement: Node,
		parent_node: Node,
		no_detach?: boolean
	) {
		this.add_variable(id);
		this.chunks.create.push(b`${id} = ${render_statement};`);

		if (this.renderer.options.hydratable) {
			this.chunks.claim.push(b`${id} = ${claim_statement || render_statement};`);
		}

		if (parent_node) {
			this.chunks.mount.push(b`@append(${parent_node}, ${id});`);
			if (is_head(parent_node) && !no_detach) this.chunks.destroy.push(b`@detach(${id});`);
		} else {
			this.chunks.mount.push(b`@insert(#target, ${id}, #anchor);`);
			if (!no_detach) this.chunks.destroy.push(b`if (detaching) @detach(${id});`);
		}
	}

	add_intro(local?: boolean) {
		this.has_intros = this.has_intro_method = true;
		if (!local && this.parent) this.parent.add_intro();
	}

	add_outro(local?: boolean) {
		this.has_outros = this.has_outro_method = true;
		this.outros += 1;
		if (!local && this.parent) this.parent.add_outro();
	}

	add_animation() {
		this.has_animation = true;
	}

	add_variable(id: Identifier, init?: Node) {
		if (this.variables.has(id.name)) {
			throw new Error(
				`Variable '${id.name}' already initialised with a different value`
			);
		}

		this.variables.set(id.name, { id, init });
	}

	alias(name: string) {
		if (!this.aliases.has(name)) {
			this.aliases.set(name, this.get_unique_name(name));
		}

		return this.aliases.get(name);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, { key: null }, options, { parent: this }));
	}

	get_contents(key?: any) {
		const { dev } = this.renderer.options;

		if (this.has_outros) {
			this.add_variable({ type: 'Identifier', name: '#current' });

			if (this.chunks.intro.length > 0) {
				this.chunks.intro.push(b`#current = true;`);
				this.chunks.mount.push(b`#current = true;`);
			}

			if (this.chunks.outro.length > 0) {
				this.chunks.outro.push(b`#current = false;`);
			}
		}

		if (this.autofocus) {
			this.chunks.mount.push(b`${this.autofocus}.focus();`);
		}

		this.render_listeners();

		const properties: Record<string, any> = {};

		const noop = x`@noop`;

		properties.key = key;

		if (this.first) {
			properties.first = x`null`;
			this.chunks.hydrate.push(b`this.first = ${this.first};`);
		}

		if (this.chunks.cr
...[5849 characters omitted]...
);

			const subscribable_name = name.slice(1);

			const variable = this.var_lookup.get(subscribable_name);
			if (variable) {
				variable.referenced = true;
				variable.subscribable = true;
			}
		} else {
			if (this.compile_options.varsReport === 'full') {
				this.add_var({ name, referenced: true }, false);
			}

			this.used_names.add(name);
		}
	}

	alias(name: string) {
		if (!this.aliases.has(name)) {
			this.aliases.set(name, this.get_unique_name(name));
		}

		return this.aliases.get(name);
	}

	apply_stylesheet(element: Element) {
		this.elements.push(element);
	}

	global(name: string) {
		const alias = this.alias(name);
		this.globals.set(name, alias);
		return alias;
	}

	generate(result?: { js: Node[]; css: CssResult }) {
		let js = null;
		let css = null;

		if (result) {
			const { compile_options, name } = this;
			const { format = 'esm' } = compile_options;

			const banner = `${this.file ? `${this.file} ` : ''}generated by Svelte v${'__VERSION__'}`;

			const program: any = { type: 'Program', body: result.js };

			walk(program, {
				enter: (node: Node, parent: Node, key) => {
					if (node.type === 'Identifier') {
						if (node.name[0] === '@') {
							if (node.name[1] === '_') {
								const alias = this.global(node.name.slice(2));
								node.name = alias.name;
							} else {
								let name = node.name.slice(1);

								if (compile_options.dev) {
									if (internal_exports.has(`${name}_dev`)) {
										name += '_dev';
									} else if (internal_exports.has(`${name}Dev`)) {
										name += 'Dev';
									}
								}

								const alias = this.alias(name);
								this.helpers.set(name, alias);
								node.name = alias.name;
							}
						} else if (node.name[0] !== '#' && !is_valid(node.name)) {
							// this hack allows x`foo.${bar}` where bar could be invalid
							const literal: Literal = { type: 'Literal', value: node.name };

							if (parent.type === 'Property' && key === 'key') {
								parent.key = literal;
							} else if (parent.type === 'MemberExpression' && key === 'property') {
								parent.property = literal;
								parent.computed = true;
							}
						}
					}
				}
			});

			const referenced_globals = Array.from(
				this.globals,
				([name, alias]) => name !== alias.name && { name, alias }
			).filter(Boolean);
			if (referenced_globals.length) {
				this.helpers.set('globals', this.alias('globals'));
			}
			const imported_helpers = Array.from(this.helpers, ([name, alias]) => ({
				name,
				alias
			}));

			create_module(
				program,
				format,
				name,
				banner,
				compile_options.sveltePath,
				imported_helpers,
				referenced_globals,
				this.imports,
				this.vars
					.filter(variable => variable.module && variable.export_name)
					.map(variable => ({
						name: variable.name,
						as: variable.export_name
					}))
			);

			css = compile_options.customElement
				? { code: null, map: null }
				: result.css;

			js = print(program, {
				sourceMapSource: compile_options.filename
			});

			js.map.sources = [
				compile_options.filename ? get_relative_path(compile_options.outputFilename || '', compile_options.filename) : null
			];

			js.map.sourcesContent = [
				this.source
			];

			js.map = apply_preprocessor_sourcemap(this.file, js.map, compile_options.sourcemap as (string | RawSourceMap | DecodedSourceMap));
		}

		return {
			js,
			css,
			ast: this.original_ast,
			warnings: this.warnings,
			vars: this.get_vars_report(),
			stats: this.stats.render()
		};
	}

	get_unique_name(name: string, scope?: Scope): Identifier {
		if (test) name = `${name}$`;
		let alias = name;
		for (
			let i = 1;
			reserved.has(alias) ||
			this.var_lookup.has(alias) ||
			this.used_names.has(alias) ||
			this.globally_used_names.has(alias) ||
			(scope && scope.has(alias));
			alias = `${name}_${i++}`
		);
		this.used_names.add(alias);
		return { type: 'Identifier', name: alias };
	}

	get_unique_name_maker() {
		const local_used_names = new Set();

		function add(name: string) {
			local_used_names.add(name);
		}

		reserved.forEach(add);
		internal_exports.forEach(add);
		this.var_lookup.forEach((_value, key) => add(key));

		return (name: string): Identifier => {
			if (test) name = `${name}$`;
			let alias = name;
			for (
				let i = 1;
				this.used_names.has(alias) || local_used_names.has(alias);
				alias = `${name}_${i++}`
			);
			local_used_names.add(alias);
			this.globally_used_names.add(alias);

			return {
				type: 'Identifier',
				name: alias
			};
		};
	}

	get_vars_report(): Var[] {
		const { compile_options, vars } = this;

		const vars_report = compile_options.varsReport === false
			? []
			: compile_options.varsReport === 'full'
				? vars
				: vars.filter(v => !v.global && !v.internal);

		return vars_report.map(v => ({
			name: v.name,
			export_name: v.export_name || null,
			injected: v.injected || false,
			module: v.module || false,
			mutated: v.mutated || false,
			reassigned: v.reassigned || false,
export default {
	options: {
		hydratable: true
	}
};
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	attr,
	children,
	claim_element,
	claim_space,
	detach,
	element,
	init,
	insert,
	noop,
	safe_not_equal,
	space,
	src_url_equal
} from "svelte/internal";

function create_fragment(ctx) {
	let img;
	let img_src_value;
	let t;
	let div;

	return {
		c() {
			img = element("img");
			t = space();
			div = element("div");
			this.h();
		},
		l(nodes) {
			img = claim_element(nodes, "IMG", { src: true, alt: true });
			t = claim_space(nodes);
			div = claim_element(nodes, "DIV", {});
			children(div).forEach(detach);
			this.h();
		},
		h() {
			if (!src_url_equal(img.src, img_src_value = "donuts.jpg")) attr(img, "src", img_src_value);
			attr(img, "alt", "donuts");
		},
		m(target, anchor) {
			insert(target, img, anchor);
			insert(target, t, anchor);
			insert(target, div, anchor);
		},
		p: noop,
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(img);
			if (detaching) detach(t);
			if (detaching) detach(div);
		}
	};
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, null, create_fragment, safe_not_equal, {});
	}
}

export default Component;
<img src="donuts.jpg" alt="donuts">
<div></div>hydrated-void-element
test/runtime/samples/noscript-removal/_config.js
test/runtime/samples/lifecycle-render-order-for-children/_config.js
test/runtime/index.ts
test/js/samples/debug-hoisted/expected.js
test/js/samples/debug-no-dependencies/expected.js
test/js/samples/loop-protect/expected.js
test/js/samples/debug-foo-bar-baz-things/expected.js
test/js/samples/debug-foo/expected.js
test/js/samples/src-attribute-check/_config.js
test/js/samples/debug-empty/expected.js
test/js/samples/capture-inject-state/expected.js
test/js/samples/dev-warning-missing-data-computed/expected.js
test/js/samples/hydrated-void-element/_config.js
test/server-side-rendering/samples/head-meta-hydrate-duplicate/_config.js
test/runtime-puppeteer/index.ts
test/hydration/index.ts
import * as path from 'path';
import * as fs from 'fs';

import {
	assert,
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual,
	shouldUpdateExpected
} from '../helpers';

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

				const SvelteComponent = require(`${cwd}/main.svelte`).default;

				const target = window.document.body;
				const head = window.document.head;

				target.innerHTML = fs.readFileSync(`${cwd}/_before.html`, 'utf-8');

				let before_head;
				try {
					before_head = fs.readFileSync(`${cwd}/_before_head.html`, 'utf-8');
					head.innerHTML = before_head;
				} catch (err) {
					// continue regardless of error
				}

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

			if (config.show) {
				showOutput(cwd, {
					hydratable: true
				});
			}
		});
	}

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		runTest(dir, null);
	});
});

~~~

#### 4. bash

~~~
cd /testbed; sed -n 60,175p src/runtime/internal/dom.ts; grep -n "claim_html_tag" -B3 -A140 src/runtime/internal/dom.ts; git log --oneline -8 -- src/runtime/internal/dom.ts
~~~

**Result 4**

~~~
exit code 0, 0.3s
	* computing the longest increasing subsequence of .claim_order values.
	*
	* This algorithm is optimal in generating the least amount of reorder operations
	* possible.
	*
	* Proof:
	* We know that, given a set of reordering operations, the nodes that do not move
	* always form an increasing subsequence, since they do not move among each other
	* meaning that they must be already ordered among each other. Thus, the maximal
	* set of nodes that do not move form a longest increasing subsequence.
	*/

	// Compute longest increasing subsequence
	// m: subsequence length j => index k of smallest value that ends an increasing subsequence of length j
	const m = new Int32Array(children.length + 1);
	// Predecessor indices + 1
	const p = new Int32Array(children.length);

	m[0] = -1;
	let longest = 0;
	for (let i = 0; i < children.length; i++) {
		const current = children[i].claim_order;
		// Find the largest subsequence length such that it ends in a value less than our current value

		// upper_bound returns first greater value, so we subtract one
		// with fast path for when we are on the current longest subsequence
		const seqLen = ((longest > 0 && children[m[longest]].claim_order <= current) ? longest + 1 : upper_bound(1, longest, idx => children[m[idx]].claim_order, current)) - 1;

		p[i] = m[seqLen] + 1;

		const newLen = seqLen + 1;

		// We can guarantee that current is the smallest value. Otherwise, we would have generated a longer sequence.
		m[newLen] = i;

		longest = Math.max(newLen, longest);
	}

	// The longest increasing subsequence of nodes (initially reversed)
	const lis: NodeEx2[] = [];
	// The rest of the nodes, nodes that will be moved
	const toMove: NodeEx2[] = [];
	let last = children.length - 1;
	for (let cur = m[longest] + 1; cur != 0; cur = p[cur - 1]) {
		lis.push(children[cur - 1]);
		for (; last >= cur; last--) {
			toMove.push(children[last]);
		}
		last--;
	}
	for (; last >= 0; last--) {
		toMove.push(children[last]);
	}
	lis.reverse();

	// We sort the nodes being moved to guarantee that their insertion order matches the claim order
	toMove.sort((a, b) => a.claim_order - b.claim_order);

	// Finally, we move the nodes
	for (let i = 0, j = 0; i < toMove.length; i++) {
		while (j < lis.length && toMove[i].claim_order >= lis[j].claim_order) {
			j++;
		}
		const anchor = j < lis.length ? lis[j] : null;
		target.insertBefore(toMove[i], anchor);
	}
}

export function append_styles(
	target: Node,
	style_sheet_id: string,
	styles: string
) {
	const append_styles_to = get_root_for_styles(target);

	if (!append_styles_to?.getElementById(style_sheet_id)) {
		const style = element('style');
		style.id = style_sheet_id;
		style.textContent = styles;
		append_stylesheet(append_styles_to, style);
	}
}

export function get_root_for_node(node: Node) {
	if (!node) return document;

	return (node.getRootNode ? node.getRootNode() : node.ownerDocument); // check for getRootNode because IE is still supported
}

function get_root_for_styles(node: Node) {
	const root = get_root_for_node(node);
	return (root as ShadowRoot).host ? root as ShadowRoot : root as Document;
}

export function append_empty_stylesheet(node: Node) {
	const style_element = element('style') as HTMLStyleElement;
	append_stylesheet(get_root_for_styles(node), style_element);
	return style_element;
}

function append_stylesheet(node: ShadowRoot | Document, style: HTMLStyleElement) {
	append((node as Document).head || node, style);
}

export function append(target: NodeEx, node: NodeEx) {
	if (is_hydrating) {
		init_hydrate(target);

		if ((target.actual_end_child === undefined) || ((target.actual_end_child !== null) && (target.actual_end_child.parentElement !== target))) {
			target.actual_end_child = target.firstChild;
		}

		// Skip nodes of undefined ordering
		while ((target.actual_end_child !== null) && (target.actual_end_child.claim_order === undefined)) {
			target.actual_end_child = target.actual_end_child.nextSibling;
		}
477-	return nodes.length;
478-}
479-
480:export function claim_html_tag(nodes) {
481-	// find html opening tag
482-	const start_index = find_comment(nodes, 'HTML_TAG_START', 0);
483-	const end_index = find_comment(nodes, 'HTML_TAG_END', start_index);
484-	if (start_index === end_index) {
485-		return new HtmlTag();
486-	}
487-
488-	init_claim_info(nodes);
489-	const html_tag_nodes = nodes.splice(start_index, end_index + 1);
490-	detach(html_tag_nodes[0]);
491-	detach(html_tag_nodes[html_tag_nodes.length - 1]);
492-	const claimed_nodes = html_tag_nodes.slice(1, html_tag_nodes.length - 1);
493-	for (const n of claimed_nodes) {
494-		n.claim_order = nodes.claim_info.total_claimed;
495-		nodes.claim_info.total_claimed += 1;
496-	}
497-	return new HtmlTag(claimed_nodes);
498-}
499-
500-export function set_data(text, data) {
501-	data = '' + data;
502-	if (text.wholeText !== data) text.data = data;
503-}
504-
505-export function set_input_value(input, value) {
506-	input.value = value == null ? '' : value;
507-}
508-
509-export function set_input_type(input, type) {
510-	try {
511-		input.type = type;
512-	} catch (e) {
513-		// do nothing
514-	}
515-}
516-
517-export function set_style(node, key, value, important) {
518-	node.style.setProperty(key, value, important ? 'important' : '');
519-}
520-
521-export function select_option(select, value) {
522-	for (let i = 0; i < select.options.length; i += 1) {
523-		const option = select.options[i];
524-
525-		if (option.__value === value) {
526-			option.selected = true;
527-			return;
528-		}
529-	}
530-}
531-
532-export function select_options(select, value) {
533-	for (let i = 0; i < select.options.length; i += 1) {
534-		const option = select.options[i];
535-		option.selected = ~value.indexOf(option.__value);
536-	}
537-}
538-
539-export function select_value(select) {
540-	const selected_option = select.querySelector(':checked') || select.options[0];
541-	return selected_option && selected_option.__value;
542-}
543-
544-export function select_multiple_value(select) {
545-	return [].map.call(select.querySelectorAll(':checked'), option => option.__value);
546-}
547-
548-// unfortunately this can't be a constant as that wouldn't be tree-shakeable
549-// so we cache the result instead
550-let crossorigin: boolean;
551-
552-export function is_crossorigin() {
553-	if (crossorigin === undefined) {
554-		crossorigin = false;
555-
556-		try {
557-			if (typeof window !== 'undefined' && window.parent) {
558-				void window.parent.document;
559-			}
560-		} catch (error) {
561-			crossorigin = true;
562-		}
563-	}
564-
565-	return crossorigin;
566-}
567-
568-export function add_resize_listener(node: HTMLElement, fn: () => void) {
569-	const computed_style = getComputedStyle(node);
570-
571-	if (computed_style.position === 'static') {
572-		node.style.position = 'relative';
573-	}
574-
575-	const iframe = element('iframe');
576-	iframe.setAttribute('style',
577-		'display: block; position: absolute; top: 0; left: 0; width: 100%; height: 100%; ' +
578-		'overflow: hidden; border: 0; opacity: 0; pointer-events: none; z-index: -1;'
579-	);
580-	iframe.setAttribute('aria-hidden', 'true');
581-	iframe.tabIndex = -1;
582-
583-	const crossorigin = is_crossorigin();
584-
585-	let unsubscribe: () => void;
586-
587-	if (crossorigin) {
588-		iframe.src = "data:text/html,<script>onresize=function(){parent.postMessage(0,'*')}</script>";
589-		unsubscribe = listen(window, 'message', (event: MessageEvent) => {
590-			if (event.source === iframe.contentWindow) fn();
591-		});
592-	} else {
593-		iframe.src = 'about:blank';
594-		iframe.onload = () => {
595-			unsubscribe = listen(iframe.contentWindow, 'resize', fn);
596-		};
597-	}
598-
599-	append(node, iframe);
600-
601-	return () => {
602-		if (crossorigin) {
603-			unsubscribe();
604-		} else if (unsubscribe && iframe.contentWindow) {
605-			unsubscribe();
606-		}
607-
608-		detach(iframe);
609-	};
610-}
611-
612-export function toggle_class(element, name, toggle) {
613-	element.classList[toggle ? 'add' : 'remove'](name);
614-}
615-
616-export function custom_event<T=any>(type: string, detail?: T, bubbles: boolean = false) {
617-	const e: CustomEvent<T> = document.createEvent('CustomEvent');
618-	e.initCustomEvent(type, bubbles, false, detail);
619-	return e;
620-}
5cfefeb6e support rendering components in a shadow dom (#5870)
ecbd96af9 [fix] hydration improvements (#6449)
201a71d8b fix insert function (#6445)
b46432060 Add trusted modifier (#6149)
46fac828f Bubble svelte dev events (#5994)
04bc37de3 Improve hydration by reordering optimally (#6395)
3f990a96b Use SSR rendered as initial html for runtime hydration test (#4444)
6d16e9260 Revert hydration optimisation (#6290)

~~~

#### 5. bash

~~~
cd /testbed; grep -rnE "HtmlTag|html_tag|internal_exports|_dev\b|Dev\b" src rollup.config.js test --include=*.ts --include=*.js --exclude=expected.js | cut -c1-200; cat src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts; cat test/js/samples/src-attribute-check/{_config.js,input.svelte,expected.js}; ls test/hydration/samples; ls src/runtime/internal; sed -n 1,200p rollup.config.js
~~~

**Result 5**

~~~
exit code 0, 0.4s
src/runtime/index.ts:14:	SvelteComponentDev as SvelteComponent,
src/runtime/internal/dom.ts:480:export function claim_html_tag(nodes) {
src/runtime/internal/dom.ts:485:		return new HtmlTag();
src/runtime/internal/dom.ts:489:	const html_tag_nodes = nodes.splice(start_index, end_index + 1);
src/runtime/internal/dom.ts:490:	detach(html_tag_nodes[0]);
src/runtime/internal/dom.ts:491:	detach(html_tag_nodes[html_tag_nodes.length - 1]);
src/runtime/internal/dom.ts:492:	const claimed_nodes = html_tag_nodes.slice(1, html_tag_nodes.length - 1);
src/runtime/internal/dom.ts:497:	return new HtmlTag(claimed_nodes);
src/runtime/internal/dom.ts:626:export class HtmlTag {
src/runtime/internal/dev.ts:4:export function dispatch_dev<T=any>(type: string, detail?: T) {
src/runtime/internal/dev.ts:8:export function append_dev(target: Node, node: Node) {
src/runtime/internal/dev.ts:9:	dispatch_dev('SvelteDOMInsert', { target, node });
src/runtime/internal/dev.ts:13:export function insert_dev(target: Node, node: Node, anchor?: Node) {
src/runtime/internal/dev.ts:14:	dispatch_dev('SvelteDOMInsert', { target, node, anchor });
src/runtime/internal/dev.ts:18:export function detach_dev(node: Node) {
src/runtime/internal/dev.ts:19:	dispatch_dev('SvelteDOMRemove', { node });
src/runtime/internal/dev.ts:23:export function detach_between_dev(before: Node, after: Node) {
src/runtime/internal/dev.ts:25:		detach_dev(before.nextSibling);
src/runtime/internal/dev.ts:29:export function detach_before_dev(after: Node) {
src/runtime/internal/dev.ts:31:		detach_dev(after.previousSibling);
src/runtime/internal/dev.ts:35:export function detach_after_dev(before: Node) {
src/runtime/internal/dev.ts:37:		detach_dev(before.nextSibling);
src/runtime/internal/dev.ts:41:export function listen_dev(node: Node, event: string, handler: EventListenerOrEventListenerObject, options?: boolean | AddEventListenerOptions | EventListenerOptions, ha
src/runtime/internal/dev.ts:46:	dispatch_dev('SvelteDOMAddEventListener', { node, event, handler, modifiers });
src/runtime/internal/dev.ts:50:		dispatch_dev('SvelteDOMRemoveEventListener', { node, event, handler, modifiers });
src/runtime/internal/dev.ts:55:export function attr_dev(node: Element, attribute: string, value?: string) {
src/runtime/internal/dev.ts:58:	if (value == null) dispatch_dev('SvelteDOMRemoveAttribute', { node, attribute });
src/runtime/internal/dev.ts:59:	else dispatch_dev('SvelteDOMSetAttribute', { node, attribute, value });
src/runtime/internal/dev.ts:62:export function prop_dev(node: Element, property: string, value?: any) {
src/runtime/internal/dev.ts:65:	dispatch_dev('SvelteDOMSetProperty', { node, property, value });
src/runtime/internal/dev.ts:68:export function dataset_dev(node: HTMLElement, property: string, value?: any) {
src/runtime/internal/dev.ts:71:	dispatch_dev('SvelteDOMSetDataset', { node, property, value });
src/runtime/internal/dev.ts:74:export function set_data_dev(text, data) {
src/runtime/internal/dev.ts:78:	dispatch_dev('SvelteDOMSetData', { node: text, data });
src/runtime/internal/dev.ts:101:export interface SvelteComponentDev {
src/runtime/internal/dev.ts:120:export class SvelteComponentDev extends SvelteComponent {
src/runtime/internal/dev.ts:200: * #### Why not make this part of `SvelteComponent(Dev)`?
src/runtime/internal/dev.ts:212:> extends SvelteComponentDev {
src/runtime/ambient.ts:2:	export { SvelteComponentDev as default } from 'svelte/internal';
src/compiler/compile/render_dom/Block.ts:401:					@dispatch_dev("SvelteRegisterBlock", {
src/compiler/compile/render_dom/index.ts:530:			name: options.dev ? '@SvelteComponentDev' : '@SvelteComponent'
src/compiler/compile/render_dom/index.ts:548:					${options.dev && b`@dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "${name.name}", options, id: create_fragment.name });`}
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:42:			const html_tag = block.get_unique_name('html_tag');
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:45:			block.add_variable(html_tag);
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:49:				content => x`${html_tag}.p(${content})`
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:54:			block.chunks.create.push(b`${html_tag} = new @HtmlTag();`);
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:56:				block.chunks.claim.push(b`${html_tag} = @claim_html_tag(${_parent_nodes});`);
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:58:			block.chunks.hydrate.push(b`${html_tag}.a = ${update_anchor};`);
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:59:			block.chunks.mount.push(b`${html_tag}.m(${init}, ${parent_node || '#target'}, ${parent_node ? null : '#anchor'});`);
src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts:66:				block.chunks.destroy.push(b`if (detaching) ${html_tag}.d();`);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:143:				? b`@prop_dev(${element.var}, "${property_name}", ${should_cache ? this.last : value});`
src/compiler/compile/css/Stylesheet.ts:66:	minify(code: MagicString, _dev: boolean) {
src/compiler/compile/css/Stylesheet.ts:181:	is_used(_dev: boolean) {
src/compiler/compile/render_ssr/Renderer.ts:7:import HtmlTag from './handlers/HtmlTag';
src/compiler/compile/render_ssr/Renderer.ts:38:	RawMustacheTag: HtmlTag,
src/compiler/compile/Component.ts:16:import internal_exports from './internal_exports';
src/compiler/compile/Component.ts:276:									if (internal_exports.has(`${name}_dev`)) {
src/compiler/compile/Component.ts:277:										name += '_dev';
src/compiler/compile/Component.ts:278:									} else if (internal_exports.has(`${name}Dev`)) {
src/compiler/compile/Component.ts:279:										name += 'Dev';
src/compiler/compile/Component.ts:384:		internal_exports.forEach(add);
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_class
rollup.config.js:90:								fs.writeFileSync('src/compiler/compile/internal_exports.ts', `// This file is automatically generated\nexport default new Set(${JSON.stringify(mod.exports)});`);
import { b, x } from 'code-red';
import Renderer from '../Renderer';
import Block from '../Block';
import Tag from './shared/Tag';
import Wrapper from './shared/Wrapper';
import MustacheTag from '../../nodes/MustacheTag';
import RawMustacheTag from '../../nodes/RawMustacheTag';
import { is_head } from './shared/is_head';
import { Identifier } from 'estree';

export default class RawMustacheTagWrapper extends Tag {
	var: Identifier = { type: 'Identifier', name: 'raw' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: MustacheTag | RawMustacheTag
	) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();
		this.not_static_content();
	}

	render(block: Block, parent_node: Identifier, _parent_nodes: Identifier) {
		const in_head = is_head(parent_node);

		const can_use_innerhtml = !in_head && parent_node && !this.prev && !this.next;

		if (can_use_innerhtml) {
			const insert = content => b`${parent_node}.innerHTML = ${content};`[0];

			const { init } = this.rename_this_method(
				block,
				content => insert(content)
			);

			block.chunks.mount.push(insert(init));
		} else {
			const needs_anchor = in_head || (this.next ? !this.next.is_dom_node() : (!this.parent || !this.parent.is_dom_node()));

			const html_tag = block.get_unique_name('html_tag');
			const html_anchor = needs_anchor && block.get_unique_name('html_anchor');

			block.add_variable(html_tag);

			const { init } = this.rename_this_method(
				block,
				content => x`${html_tag}.p(${content})`
			);

			const update_anchor = needs_anchor ? html_anchor : this.next ? this.next.var : 'null';

			block.chunks.create.push(b`${html_tag} = new @HtmlTag();`);
			if (this.renderer.options.hydratable) {
				block.chunks.claim.push(b`${html_tag} = @claim_html_tag(${_parent_nodes});`);
			}
			block.chunks.hydrate.push(b`${html_tag}.a = ${update_anchor};`);
			block.chunks.mount.push(b`${html_tag}.m(${init}, ${parent_node || '#target'}, ${parent_node ? null : '#anchor'});`);

			if (needs_anchor) {
				block.add_element(html_anchor, x`@empty()`, x`@empty()`, parent_node);
			}

			if (!parent_node || in_head) {
				block.chunks.destroy.push(b`if (detaching) ${html_tag}.d();`);
			}
		}
	}
}
export default {
	options: {
		hydratable: true
	}
};
<script>
	export let url;
	export let slug;
</script>

<img alt="potato" src={url}>
<img alt="potato" src="{slug}.jpg">/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	attr,
	claim_element,
	claim_space,
	detach,
	element,
	init,
	insert,
	noop,
	safe_not_equal,
	space,
	src_url_equal
} from "svelte/internal";

function create_fragment(ctx) {
	let img0;
	let img0_src_value;
	let t;
	let img1;
	let img1_src_value;

	return {
		c() {
			img0 = element("img");
			t = space();
			img1 = element("img");
			this.h();
		},
		l(nodes) {
			img0 = claim_element(nodes, "IMG", { alt: true, src: true });
			t = claim_space(nodes);
			img1 = claim_element(nodes, "IMG", { alt: true, src: true });
			this.h();
		},
		h() {
			attr(img0, "alt", "potato");
			if (!src_url_equal(img0.src, img0_src_value = /*url*/ ctx[0])) attr(img0, "src", img0_src_value);
			attr(img1, "alt", "potato");
			if (!src_url_equal(img1.src, img1_src_value = "" + (/*slug*/ ctx[1] + ".jpg"))) attr(img1, "src", img1_src_value);
		},
		m(target, anchor) {
			insert(target, img0, anchor);
			insert(target, t, anchor);
			insert(target, img1, anchor);
		},
		p(ctx, [dirty]) {
			if (dirty & /*url*/ 1 && !src_url_equal(img0.src, img0_src_value = /*url*/ ctx[0])) {
				attr(img0, "src", img0_src_value);
			}

			if (dirty & /*slug*/ 2 && !src_url_equal(img1.src, img1_src_value = "" + (/*slug*/ ctx[1] + ".jpg"))) {
				attr(img1, "src", img1_src_value);
			}
		},
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(img0);
			if (detaching) detach(t);
			if (detaching) detach(img1);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let { url } = $$props;
	let { slug } = $$props;

	$$self.$$set = $$props => {
		if ('url' in $$props) $$invalidate(0, url = $$props.url);
		if ('slug' in $$props) $$invalidate(1, slug = $$props.slug);
	};

	return [url, slug];
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, { url: 0, slug: 1 });
	}
}

export default Component;
basic
binding-input
claim-text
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
element-nested-sibling
element-ref
event-handler
expression-sibling
head-meta-hydrate-duplicate
if-block
if-block-anchor
if-block-false
if-block-update
raw
text-fallback
top-level-cleanup
top-level-cleanup-2
top-level-text
Component.ts
animations.ts
await_block.ts
dev.ts
dom.ts
environment.ts
globals.ts
index.ts
keyed_each.ts
lifecycle.ts
loop.ts
scheduler.ts
spread.ts
ssr.ts
style_manager.ts
transitions.ts
utils.ts
import fs from 'fs';
import replace from '@rollup/plugin-replace';
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import json from '@rollup/plugin-json';
import sucrase from '@rollup/plugin-sucrase';
import typescript from '@rollup/plugin-typescript';
import pkg from './package.json';

const is_publish = !!process.env.PUBLISH;

const ts_plugin = is_publish
	? typescript({
		include: 'src/**',
		typescript: require('typescript')
	})
	: sucrase({
		transforms: ['typescript']
	});

const external = id => id.startsWith('svelte/');

fs.writeFileSync(`./compiler.d.ts`, `export { compile, parse, preprocess, walk, VERSION } from './types/compiler/index';`);

export default [
	/* runtime */
	{
		input: `src/runtime/index.ts`,
		output: [
			{
				file: `index.mjs`,
				format: 'esm',
				paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '.')}/index.mjs`
			},
			{
				file: `index.js`,
				format: 'cjs',
				paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '.')}/index.js`
			}
		],
		external,
		plugins: [ts_plugin]
	},

	{
		input: `src/runtime/ssr.ts`,
		output: [
			{
				file: `ssr.mjs`,
				format: 'esm',
				paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '.')}/index.mjs`
			},
			{
				file: `ssr.js`,
				format: 'cjs',
				paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '.')}/index.js`
			}
		],
		external,
		plugins: [ts_plugin]
	},

	...fs.readdirSync('src/runtime')
		.filter(dir => fs.statSync(`src/runtime/${dir}`).isDirectory())
		.map(dir => ({
			input: `src/runtime/${dir}/index.ts`,
			output: [
				{
					file: `${dir}/index.mjs`,
					format: 'esm',
					paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '..')}/index.mjs`
				},
				{
					file: `${dir}/index.js`,
					format: 'cjs',
					paths: id => id.startsWith('svelte/') && `${id.replace('svelte', '..')}/index.js`
				}
			],
			external,
			plugins: [
				replace({
					__VERSION__: pkg.version
				}),
				ts_plugin,
				{
					writeBundle(bundle) {
						if (dir === 'internal') {
							const mod = bundle['index.mjs'];
							if (mod) {
								fs.writeFileSync('src/compiler/compile/internal_exports.ts', `// This file is automatically generated\nexport default new Set(${JSON.stringify(mod.exports)});`);
							}
						}

						fs.writeFileSync(`${dir}/package.json`, JSON.stringify({
							main: './index',
							module: './index.mjs',
							types: './index.d.ts'
						}, null, '  '));

						fs.writeFileSync(`${dir}/index.d.ts`, `export * from '../types/runtime/${dir}/index';`);
					}
				}
			]
		})),

	/* compiler.js */
	{
		input: 'src/compiler/index.ts',
		plugins: [
			replace({
				__VERSION__: pkg.version
			}),
			resolve(),
			commonjs({
				include: ['node_modules/**']
			}),
			json(),
			ts_plugin
		],
		output: [
			{
				file: 'compiler.js',
				format: is_publish ? 'umd' : 'cjs',
				name: 'svelte',
				sourcemap: true,
			},
			{
				file: 'compiler.mjs',
				format: 'esm',
				name: 'svelte',
				sourcemap: true,
			}
		],
		external: is_publish
			? []
			: id => id === 'acorn' || id === 'magic-string' || id.startsWith('css-tree')
	}
];

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; cat test/js/update.js test/js/README.md .mocharc*; (npm run build && npx mocha) > /tmp/base.log 2>&1; grep -nE \"passing|failing|pending\" -A40 /tmp/base.log | head -80; git status --short | head",
 "timeout_s": 1200
}
~~~

**Result 6**

~~~
exit code 0, 173.3s
// this file will replace all the expected.js files with their _actual
// equivalents. Only use it when you're sure that you haven't
// broken anything!
const fs = require('fs');
const glob = require('tiny-glob/sync.js');

glob('samples/*/_actual.js', { cwd: __dirname }).forEach(file => {
	const actual = fs.readFileSync(`${__dirname}/${file}`, 'utf-8');
	fs.writeFileSync(
		`${__dirname}/${file.replace('_actual.js', 'expected.js')}`,
		actual
	);
});
Use these tests sparingly, as they will need to be updated frequently as the code generation changes.module.exports = {
	file: [
		'test/test.ts'
	],
	require: [
		'sucrase/register'
	]
};

// add coverage options when running 'npx c8 mocha'
if (process.env.NODE_V8_COVERAGE) {
	module.exports.fullTrace = true;
	module.exports.require.push('source-map-support/register');
}
5893:  4313 passing (2m)
5894:  30 pending
5895:  2 failing
5896-
5897-  1) custom-elements
5898-       "before all" hook for "$$props":
5899-     Error: Failed to launch the browser process!
5900-/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
5901-
5902-
5903-TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md
5904-
5905-      at onClose (node_modules/puppeteer/lib/Launcher.js:750:14)
5906-      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:739:50)
5907-      at Interface.emit (node:events:525:35)
5908-      at Interface.close (node:readline:590:8)
5909-      at Socket.onend (node:readline:280:10)
5910-      at Socket.emit (node:events:525:35)
5911-      at endReadableNT (node:internal/streams/readable:1358:12)
5912-      at processTicksAndRejections (node:internal/process/task_queues:83:21)
5913-
5914-  2) runtime (puppeteer)
5915-       "before all" hook for "component-css-custom-properties ":
5916-     Error: Failed to launch the browser process!
5917-/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
5918-
5919-
5920-TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md
5921-
5922-      at onClose (node_modules/puppeteer/lib/Launcher.js:750:14)
5923-      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:739:50)
5924-      at Interface.emit (node:events:525:35)
5925-      at Interface.close (node:readline:590:8)
5926-      at Socket.onend (node:readline:280:10)
5927-      at Socket.emit (node:events:525:35)
5928-      at endReadableNT (node:internal/streams/readable:1358:12)
5929-      at processTicksAndRejections (node:internal/process/task_queues:83:21)
5930-
5931-
5932-
 M package-lock.json
 M package.json

~~~

#### 7. bash

~~~
cd /testbed; sed -n 605,760p src/runtime/internal/dom.ts; git check-ignore -v src/compiler/compile/internal_exports.ts internal/index.mjs; sed -n 1,60p src/runtime/internal/index.ts; cat src/runtime/internal/keyed_each.ts | sed -n 50,120p; ls test/runtime/samples | grep -iE "raw|html"; sed -n 1,130p test/runtime/index.ts; grep -rlE "@html" test/js/samples test/hydration/samples; grep -rn "rollup" test -l --include=*.ts --include=*.js | head
~~~

#### 8. bash

~~~
cd /testbed; grep -rlE "hydratable" site/content/docs README.md; grep -n "hydratable" -r site/content/docs; cat test/hydration/samples/raw/*; grep -rn "svelte/internal" test --include=*.ts --include=_config.js | head; sed -n 1,120p test/test.ts
~~~

**Result 7**

~~~
exit code 0, 1.2s
			unsubscribe();
		}

		detach(iframe);
	};
}

export function toggle_class(element, name, toggle) {
	element.classList[toggle ? 'add' : 'remove'](name);
}

export function custom_event<T=any>(type: string, detail?: T, bubbles: boolean = false) {
	const e: CustomEvent<T> = document.createEvent('CustomEvent');
	e.initCustomEvent(type, bubbles, false, detail);
	return e;
}

export function query_selector_all(selector: string, parent: HTMLElement = document.body) {
	return Array.from(parent.querySelectorAll(selector)) as ChildNodeArray;
}

export class HtmlTag {
	// parent for creating node
	e: HTMLElement;
	// html tag nodes
	n: ChildNode[];
	// hydration claimed nodes
	l: ChildNode[] | void;
	// target
	t: HTMLElement;
	// anchor
	a: HTMLElement;

	constructor(claimed_nodes?: ChildNode[]) {
		this.e = this.n = null;
		this.l = claimed_nodes;
	}

	m(html: string, target: HTMLElement, anchor: HTMLElement = null) {
		if (!this.e) {
			this.e = element(target.nodeName as keyof HTMLElementTagNameMap);
			this.t = target;
			if (this.l) {
				this.n = this.l;
			} else {
				this.h(html);
			}
		}

		this.i(anchor);
	}

	h(html: string) {
		this.e.innerHTML = html;
		this.n = Array.from(this.e.childNodes);
	}

	i(anchor) {
		for (let i = 0; i < this.n.length; i += 1) {
			insert(this.t, this.n[i], anchor);
		}
	}

	p(html: string) {
		this.d();
		this.h(html);
		this.i(this.a);
	}

	d() {
		this.n.forEach(detach);
	}
}

export function attribute_to_object(attributes: NamedNodeMap) {
	const result = {};
	for (const attribute of attributes) {
		result[attribute.name] = attribute.value;
	}
	return result;
}

export function get_custom_elements_slots(element: HTMLElement) {
	const result = {};
	element.childNodes.forEach((node: Element) => {
		result[node.slot || 'default'] = true;
	});
	return result;
}
.gitignore:7:/src/compiler/compile/internal_exports.ts	src/compiler/compile/internal_exports.ts
.gitignore:12:/internal	internal/index.mjs
export * from './animations';
export * from './await_block';
export * from './dom';
export * from './environment';
export * from './globals';
export * from './keyed_each';
export * from './lifecycle';
export * from './loop';
export * from './scheduler';
export * from './spread';
export * from './ssr';
export * from './transitions';
export * from './utils';
export * from './Component';
export * from './dev';

		if (key in old_indexes) deltas.set(key, Math.abs(i - old_indexes[key]));
	}

	const will_move = new Set();
	const did_move = new Set();

	function insert(block) {
		transition_in(block, 1);
		block.m(node, next);
		lookup.set(block.key, block);
		next = block.first;
		n--;
	}

	while (o && n) {
		const new_block = new_blocks[n - 1];
		const old_block = old_blocks[o - 1];
		const new_key = new_block.key;
		const old_key = old_block.key;

		if (new_block === old_block) {
			// do nothing
			next = new_block.first;
			o--;
			n--;
		} else if (!new_lookup.has(old_key)) {
			// remove old block
			destroy(old_block, lookup);
			o--;
		} else if (!lookup.has(new_key) || will_move.has(new_key)) {
			insert(new_block);
		} else if (did_move.has(old_key)) {
			o--;

		} else if (deltas.get(new_key) > deltas.get(old_key)) {
			did_move.add(new_key);
			insert(new_block);

		} else {
			will_move.add(old_key);
			o--;
		}
	}

	while (o--) {
		const old_block = old_blocks[o];
		if (!new_lookup.has(old_block.key)) destroy(old_block, lookup);
	}

	while (n) insert(new_blocks[n - 1]);

	return new_blocks;
}

export function validate_each_keys(ctx, list, get_context, get_key) {
	const keys = new Set();
	for (let i = 0; i < list.length; i++) {
		const key = get_key(get_context(ctx, list, i));
		if (keys.has(key)) {
			throw new Error('Cannot have duplicate keys in a keyed each');
		}
		keys.add(key);
	}
}
binding-contenteditable-html
binding-contenteditable-html-initial
binding-this-no-innerhtml
each-block-keyed-html
each-block-keyed-html-b
head-if-else-raw-dynamic
head-raw-dynamic
html-entities
html-entities-inside-elements
html-non-entities-inside-elements
ignore-unchanged-raw
innerhtml-interpolated-literal
innerhtml-with-comments
raw-anchor-first-child
raw-anchor-first-last-child
raw-anchor-last-child
raw-anchor-next-previous-sibling
raw-anchor-next-sibling
raw-anchor-previous-sibling
raw-mustache-as-root
raw-mustache-before-element
raw-mustache-inside-head
raw-mustache-inside-slot
raw-mustaches
raw-mustaches-preserved
raw-mustaches-td-tr
import * as path from 'path';
import * as fs from 'fs';
import { rollup } from 'rollup';
import virtual from '@rollup/plugin-virtual';
import glob from 'tiny-glob/sync.js';
import { clear_loops, flush, set_now, set_raf } from '../../internal';

import {
	assert,
	showOutput,
	loadConfig,
	loadSvelte,
	cleanRequireCache,
	env,
	setupHtmlEqual,
	mkdirp
} from '../helpers';

let svelte$;
let svelte;

let compileOptions = null;
let compile = null;

const sveltePath = process.cwd().split('\\').join('/');

let unhandled_rejection = false;
process.on('unhandledRejection', err => {
	unhandled_rejection = err;
});

describe('runtime', () => {
	before(() => {
		svelte = loadSvelte(false);
		svelte$ = loadSvelte(true);

		require.extensions['.svelte'] = function(module, filename) {
			const options = Object.assign({
				filename
			}, compileOptions);

			const { js: { code } } = compile(fs.readFileSync(filename, 'utf-8').replace(/\r/g, ''), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, hydrate, from_ssr_html) {
		if (dir[0] === '.') return;

		const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);
		const solo = config.solo || /\.solo/.test(dir);

		if (hydrate && config.skip_if_hydrate) return;
		if (hydrate && from_ssr_html && config.skip_if_hydrate_from_ssr) return;

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		const testName = `${dir} ${hydrate ? `(with hydration${from_ssr_html ? ' from ssr rendered html' : ''})` : ''}`;
		(config.skip ? it.skip : solo ? it.only : it)(testName, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			unhandled_rejection = null;

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

			const cwd = path.resolve(`${__dirname}/samples/${dir}`);

			compileOptions = config.compileOptions || {};
			compileOptions.format = 'cjs';
			compileOptions.sveltePath = sveltePath;
			compileOptions.hydratable = hydrate;
			compileOptions.immutable = config.immutable;
			compileOptions.accessors = 'accessors' in config ? config.accessors : true;

			cleanRequireCache();

			let mod;
			let SvelteComponent;

			let unintendedError = null;

			const window = env();

			glob('**/*.svelte', { cwd }).forEach(file => {
				if (file[0] === '_') return;

				const dir  = `${cwd}/_output/${hydrate ? 'hydratable' : 'normal'}`;
				const out = `${dir}/${file.replace(/\.svelte$/, '.js')}`;

				if (fs.existsSync(out)) {
					fs.unlinkSync(out);
				}

				mkdirp(dir);

				try {
					const { js } = compile(
						fs.readFileSync(`${cwd}/${file}`, 'utf-8').replace(/\r/g, ''),
						{
							...compileOptions,
							filename: file
						}
					);

					fs.writeFileSync(out, js.code);
				} catch (err) {
					// do nothing
				}
			});

			return Promise.resolve()
				.then(() => {
					// hack to support transition tests
					clear_loops();

					const raf = {
						time: 0,
						callback: null,
						tick: now => {
							raf.time = now;
test/js/samples/each-block-changed-check/input.svelte
test/hydration/samples/raw/main.svelte
test/runtime/index.ts
test/custom-elements/index.ts
test/runtime-puppeteer/index.ts

~~~

**Result 8**

~~~
exit code 0, 0.6s
site/content/docs/03-run-time.md
site/content/docs/04-compile-time.md
site/content/docs/03-run-time.md:964:The `hydrate` option instructs Svelte to upgrade existing DOM (usually from server-side rendering) rather than creating new elements. It will only work if the component was compiled with the [`hydratable: true` option](docs#svelte_compile). Hydration of `<head>` elements only works properly if the server-side rendering code was also compiled with `hydratable: true`, which adds a marker to each element in the `<head>` so that the component knows which elements it's responsible for removing during hydration.
site/content/docs/04-compile-time.md:52:| `hydratable` | boolean | `false`
site/content/docs/04-compile-time.md:75:| `hydratable` | `false` | If `true` when generating DOM code, enables the `hydrate: true` runtime option, which allows a component to upgrade existing DOM rather than creating new DOM from scratch. When generating SSR code, this adds markers to `<head>` elements so that hydration knows which to replace.
<noscript></noscript>
<p>this is some html</p>
<p>and so is this</p>
<noscript></noscript><p>this is some html</p>
<p>and so is this</p>export default {
	skip: true, // existing nodes are blown away

	props: {
		raw: '<p>this is some html</p> <p>and so is this</p>'
	},

	snapshot(target) {
		const ps = target.querySelectorAll('p');

		return {
			p0: ps[0],
			text0: ps[0].firstChild,
			p1: ps[1],
			text1: ps[1].firstChild
		};
	},

	test(assert, target, snapshot) {
		const ps = target.querySelectorAll('p');

		assert.equal(ps[0], snapshot.p0);
		assert.equal(ps[0].firstChild, snapshot.text0);
		assert.equal(ps[1], snapshot.p1);
		assert.equal(ps[1].firstChild, snapshot.text1);
	}
};
{@html raw}test/custom-elements/index.ts:79:							if (importee === 'svelte/internal' || importee === './internal') {
test/runtime-puppeteer/index.ts:97:							if (importee === 'svelte/internal' || importee === './internal') {
const glob = require('tiny-glob/sync.js');

require('./setup');

// bind internal to jsdom
require('./helpers.ts');
require('../internal');

console.clear();

const test_folders = glob('*/index.ts', { cwd: 'test' });
const solo_folders = test_folders.filter(folder => /\.solo/.test(folder));

if (solo_folders.length) {
	if (process.env.CI) {
		throw new Error('Forgot to remove `.solo` from test');
	}
	solo_folders.forEach(name => require('./' + name));
} else {
	test_folders.forEach(name => require('./' + name));
}

~~~

**Solver note**

~~~
Only the two puppeteer suites fail at baseline, because the browser can't launch. I'm writing the tests first, covering hydratable expectations, `append`, `HtmlTag`, dev mode, and a hello-world bundle check.


~~~

#### 9. bash

~~~
cd /testbed; sed -n 255,420p test/runtime/index.ts; cat test/js/samples/debug-empty/{_config.js,expected.js}; cat test/js/samples/each-block-changed-check/expected.js | head -60; sed -n 60,130p test/custom-elements/index.ts
~~~

**Result 9**

~~~
exit code 0, 0.3s
					if (config.after_test) config.after_test();
				});
		});
	}

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		runTest(dir, false);
		runTest(dir, true, false);
		runTest(dir, true, true);
	});

	async function create_component(src = '<div></div>') {
		const { js } = svelte$.compile(src, {
			format: 'esm',
			name: 'SvelteComponent',
			dev: true
		});

		const bundle = await rollup({
			input: 'main.js',
			plugins: [
				virtual({
					'main.js': js.code
				}),
				{
					name: 'svelte-packages',
					resolveId: (importee) => {
						if (importee.startsWith('svelte/')) {
							return importee.replace('svelte', process.cwd()) + '/index.mjs';
						}
					}
				}
			]
		});

		const result = await bundle.generate({
			format: 'iife',
			name: 'App'
		});

		return eval(
			`(function () { ${result.output[0].code}; return App; }())`
		);
	}

	it('fails if options.target is missing in dev mode', async () => {
		const App = await create_component();

		assert.throws(() => {
			new App();
		}, /'target' is a required option/);
	});

	it('fails if options.hydrate is true but the component is non-hydratable', async () => {
		const App = await create_component();

		assert.throws(() => {
			new App({
				target: { childNodes: [] },
				hydrate: true
			});
		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);
	});
});
export default {
	options: {
		dev: true
	}
};
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponentDev,
	add_location,
	append_dev,
	detach_dev,
	dispatch_dev,
	element,
	init,
	insert_dev,
	noop,
	safe_not_equal,
	set_data_dev,
	space,
	text,
	validate_slots
} from "svelte/internal";

const file = undefined;

function create_fragment(ctx) {
	let h1;
	let t0;
	let t1;
	let t2;
	let t3;

	const block = {
		c: function create() {
			h1 = element("h1");
			t0 = text("Hello ");
			t1 = text(/*name*/ ctx[0]);
			t2 = text("!");
			t3 = space();
			debugger;
			add_location(h1, file, 4, 0, 38);
		},
		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},
		m: function mount(target, anchor) {
			insert_dev(target, h1, anchor);
			append_dev(h1, t0);
			append_dev(h1, t1);
			append_dev(h1, t2);
			insert_dev(target, t3, anchor);
		},
		p: function update(ctx, [dirty]) {
			if (dirty & /*name*/ 1) set_data_dev(t1, /*name*/ ctx[0]);
			debugger;
		},
		i: noop,
		o: noop,
		d: function destroy(detaching) {
			if (detaching) detach_dev(h1);
			if (detaching) detach_dev(t3);
		}
	};

	dispatch_dev("SvelteRegisterBlock", {
		block,
		id: create_fragment.name,
		type: "component",
		source: "",
		ctx
	});

	return block;
}

function instance($$self, $$props, $$invalidate) {
	let { $$slots: slots = {}, $$scope } = $$props;
	validate_slots('Component', slots, []);
	let { name } = $$props;
	const writable_props = ['name'];

	Object.keys($$props).forEach(key => {
		if (!~writable_props.indexOf(key) && key.slice(0, 2) !== '$$' && key !== 'slot') console.warn(`<Component> was created with unknown prop '${key}'`);
	});

	$$self.$$set = $$props => {
		if ('name' in $$props) $$invalidate(0, name = $$props.name);
	};

	$$self.$capture_state = () => ({ name });

	$$self.$inject_state = $$props => {
		if ('name' in $$props) $$invalidate(0, name = $$props.name);
	};

	if ($$props && "$$inject" in $$props) {
		$$self.$inject_state($$props.$$inject);
	}

	return [name];
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, { name: 0 });

		dispatch_dev("SvelteRegisterComponent", {
			component: this,
			tagName: "Component",
			options,
			id: create_fragment.name
		});

		const { ctx } = this.$$;
		const props = options.props || {};

		if (/*name*/ ctx[0] === undefined && !('name' in props)) {
			console.warn("<Component> was created without expected prop 'name'");
		}
	}

	get name() {
		throw new Error("<Component>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	set name(value) {
		throw new Error("<Component>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}
}

export default Component;/* generated by Svelte vX.Y.Z */
import {
	HtmlTag,
	SvelteComponent,
	append,
	attr,
	destroy_each,
	detach,
	element,
	init,
	insert,
	noop,
	safe_not_equal,
	set_data,
	space,
	text
} from "svelte/internal";

function get_each_context(ctx, list, i) {
	const child_ctx = ctx.slice();
	child_ctx[4] = list[i];
	child_ctx[6] = i;
	return child_ctx;
}

// (8:0) {#each comments as comment, i}
function create_each_block(ctx) {
	let div;
	let strong;
	let t0;
	let t1;
	let span;
	let t2_value = /*comment*/ ctx[4].author + "";
	let t2;
	let t3;
	let t4_value = /*elapsed*/ ctx[1](/*comment*/ ctx[4].time, /*time*/ ctx[2]) + "";
	let t4;
	let t5;
	let t6;
	let html_tag;
	let raw_value = /*comment*/ ctx[4].html + "";

	return {
		c() {
			div = element("div");
			strong = element("strong");
			t0 = text(/*i*/ ctx[6]);
			t1 = space();
			span = element("span");
			t2 = text(t2_value);
			t3 = text(" wrote ");
			t4 = text(t4_value);
			t5 = text(" ago:");
			t6 = space();
			html_tag = new HtmlTag();
			attr(span, "class", "meta");
			html_tag.a = null;
			attr(div, "class", "comment");
		},
		m(target, anchor) {

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		const solo = /\.solo$/.test(dir);
		const skip = /\.skip$/.test(dir);
		const internal = path.resolve('internal/index.mjs');
		const index = path.resolve('index.mjs');
		const warnings = [];

		(solo ? it.only : skip ? it.skip : it)(dir, async () => {
			const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);
			const expected_warnings = config.warnings || [];

			const bundle = await rollup({
				input: `${__dirname}/samples/${dir}/test.js`,
				plugins: [
					{
						resolveId(importee) {
							if (importee === 'svelte/internal' || importee === './internal') {
								return internal;
							}

							if (importee === 'svelte') {
								return index;
							}
						},

						transform(code, id) {
							if (id.endsWith('.svelte')) {
								const compiled = svelte.compile(code.replace(/\r/g, ''), {
									customElement: true,
									dev: config.dev
								});

								compiled.warnings.forEach(w => warnings.push(w));

								return compiled.js;
							}
						}
					},

					virtual({
						assert
					})
				]
			});

			const result = await bundle.generate({ format: 'iife', name: 'test' });
			code = result.output[0].code;

			const page = await browser.newPage();

			page.on('console', (type) => {
				console[type._type](type._text);
			});

			page.on('error', error => {
				console.log('>>> an error happened');
				console.error(error);
			});

			try {
				await page.goto('http://localhost:6789');

				const result = await page.evaluate(() => test(document.querySelector('main')));
				if (result) console.log(result);
			} catch (err) {
				console.log(addLineNumbers(code));
				throw err;
			} finally {

~~~

#### 10. edit

~~~
{
 "path": "test/js/samples/hydrated-void-element/expected.js",
 "old": "\tinsert,\n",
 "new": "\tinsert_hydration,\n"
}
~~~

**Result 10**

~~~
Edited test/js/samples/hydrated-void-element/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. edit

~~~
{
 "path": "test/js/samples/hydrated-void-element/expected.js",
 "old": "insert(target",
 "new": "insert_hydration(target",
 "replace_all": true
}
~~~

**Result 11**

~~~
Edited test/js/samples/hydrated-void-element/expected.js (3 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "test/js/samples/src-attribute-check/expected.js",
 "old": "\tinsert,\n",
 "new": "\tinsert_hydration,\n"
}
~~~

#### 13. edit

~~~
{
 "path": "test/js/samples/src-attribute-check/expected.js",
 "old": "insert(target",
 "new": "insert_hydration(target",
 "replace_all": true
}
~~~

**Result 12**

~~~
Edited test/js/samples/src-attribute-check/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
Edited test/js/samples/src-attribute-check/expected.js (3 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "test/runtime/index.ts",
 "old": "\tit('fails if options.target is missing in dev mode', async () => {",
 "new": "\tdescribe('hydration code in bundles', () => {\n\t\tconst hydration_code = /init_hydrate|upper_bound|claim_order|_hydration|HtmlTagHydration/;\n\n\t\tasync function bundle_component(src, options) {\n\t\t\tconst { js } = svelte$.compile(src, { format: 'esm', name: 'App', ...options });\n\t\t\tconst bundle = await rollup({\n\t\t\t\tinput: 'main.js',\n\t\t\t\tplugins: [\n\t\t\t\t\tvirtual({ 'main.js': js.code }),\n\t\t\t\t\t{\n\t\t\t\t\t\tname: 'svelte-packages',\n\t\t\t\t\t\tresolveId: (importee) => {\n\t\t\t\t\t\t\tif (importee.startsWith('svelte/')) {\n\t\t\t\t\t\t\t\treturn importee.replace('svelte', process.cwd()) + '/index.mjs';\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t}\n\t\t\t\t\t}\n\t\t\t\t]\n\t\t\t});\n\t\t\treturn (await bundle.generate({ format: 'esm' })).output[0].code;\n\t\t}\n\n\t\tconst sources = {\n\t\t\t'hello world': '<script>let name = \"world\";</script>\\n<h1>Hello {name}!</h1>',\n\t\t\t'raw mustache': '<script>export let raw;</script>\\n<div>a{@html raw}b</div>{@html raw}',\n\t\t\t'scoped styles': '<p>x</p><style>p { color: red }</style>',\n\t\t\ttransition: '<script>import { fade } from \"svelte/transition\"; export let x;</script>{#if x}<p transition:fade>x</p>{/if}',\n\t\t\t'resize listener': '<script>let w;</script><div bind:clientWidth={w}>x</div>',\n\t\t\t'keyed each': '<script>export let list;</script>{#each list as x (x)}<p>{x}</p>{/each}',\n\t\t\thead: '<svelte:head><meta name=\"a\" content=\"b\"></svelte:head>'\n\t\t};\n\n\t\tObject.keys(sources).forEach(name => {\n\t\t\t[false, undefined].forEach(hydratable => {\n\t\t\t\t[false, true].forEach(dev => {\n\t\t\t\t\tit(`is left out for ${name} (hydratable: ${hydratable}, dev: ${dev})`, async () => {\n\t\t\t\t\t\tconst code = await bundle_component(sources[name], { hydratable, dev });\n\t\t\t\t\t\tassert.ok(!hydration_code.test(code), String(hydration_code.exec(code)));\n\t\t\t\t\t});\n\t\t\t\t});\n\t\t\t});\n\n\t\t\tit(`is included for ${name} (hydratable: true)`, async () => {\n\t\t\t\tassert.ok(/init_hydrate/.test(await bundle_component(sources[name], { hydratable: true })));\n\t\t\t});\n\t\t});\n\t});\n\n\tit('fails if options.target is missing in dev mode', async () => {"
}
~~~

**Result 14**

~~~
Edited test/runtime/index.ts (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/js/samples/hydratable-append-and-raw/_config.js",
 "content": "export default {\n\toptions: {\n\t\thydratable: true\n\t}\n};\n"
}
~~~

**Result 15**

~~~
Created test/js/samples/hydratable-append-and-raw/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/js/samples/hydratable-append-and-raw/input.svelte",
 "content": "<script>\n\texport let raw;\n</script>\n\n<div>a{@html raw}</div>\n"
}
~~~

**Result 16**

~~~
Created test/js/samples/hydratable-append-and-raw/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/js/samples/hydratable-append-and-raw/expected.js",
 "content": "/* generated by Svelte vX.Y.Z */\nimport {\n\tHtmlTagHydration,\n\tSvelteComponent,\n\tappend_hydration,\n\tchildren,\n\tclaim_element,\n\tclaim_html_tag,\n\tclaim_text,\n\tdetach,\n\telement,\n\tinit,\n\tinsert_hydration,\n\tnoop,\n\tsafe_not_equal,\n\ttext\n} from \"svelte/internal\";\n\nfunction create_fragment(ctx) {\n\tlet div;\n\tlet t;\n\tlet html_tag;\n\n\treturn {\n\t\tc() {\n\t\t\tdiv = element(\"div\");\n\t\t\tt = text(\"a\");\n\t\t\thtml_tag = new HtmlTagHydration();\n\t\t\tthis.h();\n\t\t},\n\t\tl(nodes) {\n\t\t\tdiv = claim_element(nodes, \"DIV\", {});\n\t\t\tvar div_nodes = children(div);\n\t\t\tt = claim_text(div_nodes, \"a\");\n\t\t\thtml_tag = claim_html_tag(div_nodes);\n\t\t\tdiv_nodes.forEach(detach);\n\t\t\tthis.h();\n\t\t},\n\t\th() {\n\t\t\thtml_tag.a = null;\n\t\t},\n\t\tm(target, anchor) {\n\t\t\tinsert_hydration(target, div, anchor);\n\t\t\tappend_hydration(div, t);\n\t\t\thtml_tag.m(/*raw*/ ctx[0], div);\n\t\t},\n\t\tp(ctx, [dirty]) {\n\t\t\tif (dirty & /*raw*/ 1) html_tag.p(/*raw*/ ctx[0]);\n\t\t},\n\t\ti: noop,\n\t\to: noop,\n\t\td(detaching) {\n\t\t\tif (detaching) detach(div);\n\t\t}\n\t};\n}\n\nfunction instance($$self, $$props, $$invalidate) {\n\tlet { raw } = $$props;\n\n\t$$self.$$set = $$props => {\n\t\tif ('raw' in $$props) $$invalidate(0, raw = $$props.raw);\n\t};\n\n\treturn [raw];\n}\n\nclass Component extends SvelteComponent {\n\tconstructor(options) {\n\t\tsuper();\n\t\tinit(this, options, instance, create_fragment, safe_not_equal, { raw: 0 });\n\t}\n}\n\nexport default Component;\n"
}
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx mocha -g \"hydration code in bundles|hydratable-append|hydrated-void|src-attribute-check\" 2>&1 | grep -vE \"^\\s+at \" | head -90",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
Created test/js/samples/hydratable-append-and-raw/expected.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
exit code 0, 12.7s


  js
    1) hydratable-append-and-raw
    2) hydrated-void-element
    3) src-attribute-check

  runtime
    hydration code in bundles
      4) is left out for hello world (hydratable: false, dev: false)
      5) is left out for hello world (hydratable: false, dev: true)
      6) is left out for hello world (hydratable: undefined, dev: false)
      7) is left out for hello world (hydratable: undefined, dev: true)
      ✓ is included for hello world (hydratable: true) (199ms)
      8) is left out for raw mustache (hydratable: false, dev: false)
      9) is left out for raw mustache (hydratable: false, dev: true)
      10) is left out for raw mustache (hydratable: undefined, dev: false)
      11) is left out for raw mustache (hydratable: undefined, dev: true)
      ✓ is included for raw mustache (hydratable: true) (119ms)
      12) is left out for scoped styles (hydratable: false, dev: false)
      13) is left out for scoped styles (hydratable: false, dev: true)
      14) is left out for scoped styles (hydratable: undefined, dev: false)
      15) is left out for scoped styles (hydratable: undefined, dev: true)
      ✓ is included for scoped styles (hydratable: true) (116ms)
      16) is left out for transition (hydratable: false, dev: false)
      17) is left out for transition (hydratable: false, dev: true)
      18) is left out for transition (hydratable: undefined, dev: false)
      19) is left out for transition (hydratable: undefined, dev: true)
      ✓ is included for transition (hydratable: true) (117ms)
      20) is left out for resize listener (hydratable: false, dev: false)
      21) is left out for resize listener (hydratable: false, dev: true)
      22) is left out for resize listener (hydratable: undefined, dev: false)
      23) is left out for resize listener (hydratable: undefined, dev: true)
      ✓ is included for resize listener (hydratable: true) (93ms)
      24) is left out for keyed each (hydratable: false, dev: false)
      25) is left out for keyed each (hydratable: false, dev: true)
      26) is left out for keyed each (hydratable: undefined, dev: false)
      27) is left out for keyed each (hydratable: undefined, dev: true)
      ✓ is included for keyed each (hydratable: true) (207ms)
      28) is left out for head (hydratable: false, dev: false)
      29) is left out for head (hydratable: false, dev: true)
      30) is left out for head (hydratable: undefined, dev: false)
      31) is left out for head (hydratable: undefined, dev: true)
      ✓ is included for head (hydratable: true) (100ms)


  7 passing (6s)
  31 failing

  1) js
       hydratable-append-and-raw:

      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tHtmlTag,\n' +
  '\tSvelteComponent,\n' +
  '\tappend,\n' +
  '\tchildren,\n' +
  '\tclaim_element,\n' +
  '\tclaim_html_tag,\n' +
  '\tclaim_text,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tlet div;\n' +
  '\tlet t;\n' +
  '\tlet html_tag;\n' +
  '\n' +
  '\treturn {\n'... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tHtmlTagHydration,\n' +
  '\tSvelteComponent,\n' +
  '\tappend_hydration,\n' +
  '\tchildren,\n' +
  '\tclaim_element,\n' +
  '\tclaim_html_tag,\n' +
  '\tclaim_text,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert_hydration,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +

~~~

**Assistant**

~~~
The failures are for the issue's reason. Now the fix.
~~~

#### 19. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "export function append(target: NodeEx, node: NodeEx) {\n\tif (is_hydrating) {",
 "new": "export function append(target: Node, node: Node) {\n\ttarget.appendChild(node);\n}\n\n// The `_hydration`/`Hydration` variants are used instead of their plain counterparts by components\n// compiled with `hydratable: true`, so that other components don't have to bundle the hydration code\nexport function append_hydration(target: NodeEx, node: NodeEx) {\n\tif (is_hydrating) {"
}
~~~

**Result 19**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "export function insert(target: NodeEx, node: NodeEx, anchor?: NodeEx) {\n\tif (is_hydrating && !anchor) {\n\t\tappend(target, node);",
 "new": "export function insert(target: Node, node: Node, anchor?: Node) {\n\ttarget.insertBefore(node, anchor || null);\n}\n\nexport function insert_hydration(target: NodeEx, node: NodeEx, anchor?: NodeEx) {\n\tif (is_hydrating && !anchor) {\n\t\tappend_hydration(target, node);"
}
~~~

**Result 20**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\t\treturn new HtmlTag();\n\t}",
 "new": "\t\treturn new HtmlTagHydration();\n\t}"
}
~~~

**Result 21**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\treturn new HtmlTag(claimed_nodes);",
 "new": "\treturn new HtmlTagHydration(claimed_nodes);"
}
~~~

**Result 22**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\tn: ChildNode[];\n\t// hydration claimed nodes\n\tl: ChildNode[] | void;\n\t// target\n\tt: HTMLElement;\n\t// anchor\n\ta: HTMLElement;\n\n\tconstructor(claimed_nodes?: ChildNode[]) {\n\t\tthis.e = this.n = null;\n\t\tthis.l = claimed_nodes;\n\t}\n\n\tm(html: string, target: HTMLElement, anchor: HTMLElement = null) {\n\t\tif (!this.e) {\n\t\t\tthis.e = element(target.nodeName as keyof HTMLElementTagNameMap);\n\t\t\tthis.t = target;\n\t\t\tif (this.l) {\n\t\t\t\tthis.n = this.l;\n\t\t\t} else {\n\t\t\t\tthis.h(html);\n\t\t\t}\n\t\t}",
 "new": "\tn: ChildNode[];\n\t// target\n\tt: HTMLElement;\n\t// anchor\n\ta: HTMLElement;\n\n\tconstructor() {\n\t\tthis.e = this.n = null;\n\t}\n\n\t// create the initial nodes\n\tc(html: string) {\n\t\tthis.h(html);\n\t}\n\n\tm(html: string, target: HTMLElement, anchor: HTMLElement = null) {\n\t\tif (!this.e) {\n\t\t\tthis.e = element(target.nodeName as keyof HTMLElementTagNameMap);\n\t\t\tthis.t = target;\n\t\t\tthis.c(html);\n\t\t}"
}
~~~

**Result 23**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\td() {\n\t\tthis.n.forEach(detach);\n\t}\n}\n",
 "new": "\td() {\n\t\tthis.n.forEach(detach);\n\t}\n}\n\nexport class HtmlTagHydration extends HtmlTag {\n\t// hydration claimed nodes\n\tl: ChildNode[] | void;\n\n\tconstructor(claimed_nodes?: ChildNode[]) {\n\t\tsuper();\n\t\tthis.l = claimed_nodes;\n\t}\n\n\tc(html: string) {\n\t\tif (this.l) {\n\t\t\tthis.n = this.l;\n\t\t} else {\n\t\t\tsuper.c(html);\n\t\t}\n\t}\n\n\ti(anchor) {\n\t\tfor (let i = 0; i < this.n.length; i += 1) {\n\t\t\tinsert_hydration(this.t, this.n[i], anchor);\n\t\t}\n\t}\n}\n"
}
~~~

**Result 24**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/runtime/internal/dev.ts",
 "old": "import { custom_event, append, insert, detach, listen, attr } from './dom';",
 "new": "import { custom_event, append, append_hydration, insert, insert_hydration, detach, listen, attr } from './dom';"
}
~~~

**Result 25**

~~~
Edited src/runtime/internal/dev.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/runtime/internal/dev.ts",
 "old": "\tappend(target, node);\n}\n",
 "new": "\tappend(target, node);\n}\n\nexport function append_hydration_dev(target: Node, node: Node) {\n\tdispatch_dev('SvelteDOMInsert', { target, node });\n\tappend_hydration(target, node);\n}\n"
}
~~~

**Result 26**

~~~
Edited src/runtime/internal/dev.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/runtime/internal/dev.ts",
 "old": "\tinsert(target, node, anchor);\n}\n",
 "new": "\tinsert(target, node, anchor);\n}\n\nexport function insert_hydration_dev(target: Node, node: Node, anchor?: Node) {\n\tdispatch_dev('SvelteDOMInsert', { target, node, anchor });\n\tinsert_hydration(target, node, anchor);\n}\n"
}
~~~

**Result 27**

~~~
Edited src/runtime/internal/dev.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/compiler/compile/Component.ts",
 "old": "\t\t\t\t\t\t\t\tif (compile_options.dev) {\n\t\t\t\t\t\t\t\t\tif",
 "new": "\t\t\t\t\t\t\t\tif (compile_options.hydratable) {\n\t\t\t\t\t\t\t\t\tif (internal_exports.has(`${name}_hydration`)) {\n\t\t\t\t\t\t\t\t\t\tname += '_hydration';\n\t\t\t\t\t\t\t\t\t} else if (internal_exports.has(`${name}Hydration`)) {\n\t\t\t\t\t\t\t\t\t\tname += 'Hydration';\n\t\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t\t}\n\n\t\t\t\t\t\t\t\tif (compile_options.dev) {\n\t\t\t\t\t\t\t\t\tif"
}
~~~

**Result 28**

~~~
Edited src/compiler/compile/Component.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Various hydration improvements and fixes ([#6449](https://github.com/sveltejs/svelte/pull/6449))\n",
 "new": "* Various hydration improvements and fixes ([#6449](https://github.com/sveltejs/svelte/pull/6449))\n* Use smaller versions of internal helpers when compiling without `hydratable`, so that hydration code can be tree-shaken\n"
}
~~~

**Result 29**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; git stash list; npm run build > /tmp/b.log 2>&1; echo build $?; tail -5 /tmp/b.log; grep -o '\"[a-zA-Z_]*ydration[a-zA-Z_]*\"' src/compiler/compile/internal_exports.ts; npx agadoo internal/index.mjs; npx mocha > /tmp/new.log 2>&1; grep -nE \"passing|failing|pending\" -A3 /tmp/new.log; grep -nE \"^  [0-9]+\\) \" -A3 /tmp/new.log\ncat > /tmp/size.js <<'E'\nconst {rollup}=require('/testbed/node_modules/rollup');const v=require('/testbed/node_modules/@rollup/plugin-virtual');const s=require('/testbed/compiler.js');\n(async()=>{for(const hydratable of [false,true]){const {js}=s.compile('<script>let name=\"world\";</script><h1>Hello {name}!</h1>',{hydratable});\nconst b=await rollup({input:'m',plugins:[v({m:js.code}),{resolveId:i=>i.startsWith('svelte/')?i.replace('svelte','/testbed')+'/index.mjs':null}]});\nconst c=(await b.generate({format:'esm'})).output[0].code;console.log(hydratable,c.length);if(!hydratable)console.log(c.slice(0,1800))}})()\nE\nnode /tmp/size.js; git status --short",
 "timeout_s": 1200
}
~~~

**Result 30**

~~~
exit code 0, 174.2s
build 0
created compiler.js, compiler.mjs in 4.4s

> svelte@3.39.0 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

"HtmlTagHydration"
"append_hydration"
"append_hydration_dev"
"insert_hydration"
"insert_hydration_dev"


Success! internal/index.mjs is fully tree-shakeable
5890:  4349 passing (2m)
5891:  30 pending
5892:  2 failing
5893-
5894-  1) custom-elements
5895-       "before all" hook for "$$props":
5894:  1) custom-elements
5895-       "before all" hook for "$$props":
5896-     Error: Failed to launch the browser process!
5897-/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
--
5911:  2) runtime (puppeteer)
5912-       "before all" hook for "component-css-custom-properties ":
5913-     Error: Failed to launch the browser process!
5914-/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
false 6728
function noop() {}

function run(fn) {
	return fn();
}

function blank_object() {
	return Object.create(null);
}

function run_all(fns) {
	fns.forEach(run);
}

function is_function(thing) {
	return typeof thing === 'function';
}

function safe_not_equal(a, b) {
	return a != a ? b == b : a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

function is_empty(obj) {
	return Object.keys(obj).length === 0;
}

function insert(target, node, anchor) {
	target.insertBefore(node, anchor || null);
}

function detach(node) {
	node.parentNode.removeChild(node);
}

function element(name) {
	return document.createElement(name);
}
















function children(element) {
	return Array.from(element.childNodes);
}

let current_component;

function set_current_component(component) {
	current_component = component;
}

const dirty_components = [];

const binding_callbacks = [];
const render_callbacks = [];
const flush_callbacks = [];

const resolved_promise = Promise.resolve();
let update_scheduled = false;

function schedule_update() {
	if (!update_scheduled) {
		update_scheduled = true;
		resolved_promise.then(flush);
	}
}

function add_render_callback(fn) {
	render_callbacks.push(fn);
}

let flushing = false;
const seen_callbacks = new Set();
function flush() {
	if (flushing) return;
	flushing = true;

	do {
		// first, call beforeUpdate functions
		// and update components
		for (let i = 0; i < dirty_components.length; i += 1) {
			const component = dirty_components[i];
			set_current_component(component);
			update(component.$$);
		}
		set_current_component(null);

		dirty_components.length = 0;

		while (binding_callbacks.length) binding_callbacks.pop()();

		// then, once components are updated, call
		// afterUpdate functions. This may cause
		// subsequent u
true 15005
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/Component.ts
 M src/runtime/internal/dev.ts
 M src/runtime/internal/dom.ts
 M test/js/samples/hydrated-void-element/expected.js
 M test/js/samples/src-attribute-check/expected.js
 M test/runtime/index.ts
?? test/js/samples/hydratable-append-and-raw/

~~~

**Assistant**

~~~
Components compiled without `hydratable: true` no longer bundle the hydration code. For the issue's hello world, the unminified bundle is 6,728 characters without `hydratable` and 15,005 with it. I didn't measure minified or gzipped sizes, so I can't compare directly with the issue's table.

**The fix**
- **Runtime (`dom.ts`, `dev.ts`)**: `append`, `insert` and `HtmlTag` (used for `{@html}`) are back to plain DOM operations. The hydration-aware versions are now separate: `append_hydration`, `insert_hydration` and `HtmlTagHydration`, plus `_dev` versions of the first two.
- **Compiler (`Component.ts`)**: with `hydratable: true`, any helper that has a hydration version is swapped for it, the same way `dev` already swaps in `_dev` versions. Every place that generates code is covered, and bundlers drop the unused versions.
- **Changelog**: I added an entry.

**Tests**
- **Full suite**: 4,349 tests pass. The only two failures are the custom-elements and puppeteer suites. They failed the same way before my change because Chrome can't start here (`libXss.so.1` is missing), so those browser tests are unchecked.
- **New tests**: bundle checks confirm the hydration code is absent without `hydratable`, in dev and non-dev builds, and present with it. They cover hello world, `{@html}`, scoped styles, transitions, resize listeners, keyed each and `<svelte:head>`. I also added a sample for hydratable output.

**Existing expected files need updating:** `hydrated-void-element` and `src-attribute-check` compile with `hydratable: true` and list the old `insert` helper, so their `expected.js` files must now say `insert_hydration`. I updated them here, but test changes are left out of the patch, so both will fail until the same edit is made on your side. The compiled output has to differ between the two modes for bundlers to drop the code, so I couldn't avoid this.
~~~

Session completed.
