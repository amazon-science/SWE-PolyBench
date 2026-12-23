# sveltejs__svelte-6759

Local evaluation result: resolved.

Submitted patch SHA-256: `abd010c772c37afd3c5d992a7b525fc70b0b75e04b4ef6f2d27f9b70381d8ec9`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; cat package.json | grep -n -A25 '"scripts"'; grep -rn "context" src/runtime src/compiler/compile/render_ssr | head -60; ls test test/runtime/samples | grep -i -E "context|^test|runtime"; head -20 CHANGELOG.md
~~~

**Result 1**

~~~
exit code 0, 0.7s
cfc880bb3 Bump prismjs from 1.24.0 to 1.25.0 in /site (#6749)
58c13db4b update changelog
d9b0752d0 [feat] export ./ssr as . in Node (#6743)
 M package-lock.json
 M package.json
72:  "scripts": {
73-    "test": "mocha",
74-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
75-    "quicktest": "mocha",
76-    "precoverage": "c8 mocha",
77-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
78-    "codecov": "codecov",
79-    "precodecov": "npm run coverage",
80-    "build": "rollup -c && npm run tsd",
81-    "prepare": "npm run build",
82-    "dev": "rollup -cw",
83-    "pretest": "npm run build",
84-    "posttest": "agadoo internal/index.mjs",
85-    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
86-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
87-    "lint": "echo noop"
88-  },
89-  "repository": {
90-    "type": "git",
91-    "url": "https://github.com/sveltejs/svelte.git"
92-  },
93-  "keywords": [
94-    "UI",
95-    "framework",
96-    "templates",
97-    "templating"
src/runtime/internal/utils.ts:87:		const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
src/runtime/internal/utils.ts:92:function get_slot_context(definition, ctx, $$scope, fn) {
src/runtime/internal/utils.ts:122:export function update_slot_base(slot, slot_definition, ctx, $$scope, slot_changes, get_slot_context_fn) {
src/runtime/internal/utils.ts:124:		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
src/runtime/internal/utils.ts:125:		slot.p(slot_context, slot_changes);
src/runtime/internal/utils.ts:129:export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
src/runtime/internal/utils.ts:131:	update_slot_base(slot, slot_definition, ctx, $$scope, slot_changes, get_slot_context_fn);
src/runtime/internal/lifecycle.ts:49:export function setContext<T>(key, context: T) {
src/runtime/internal/lifecycle.ts:50:	get_current_component().$$.context.set(key, context);
src/runtime/internal/lifecycle.ts:54:	return get_current_component().$$.context.get(key);
src/runtime/internal/lifecycle.ts:58:	return get_current_component().$$.context;
src/runtime/internal/lifecycle.ts:62:	return get_current_component().$$.context.has(key);
src/runtime/internal/dev.ts:121:	context?: Map<any, any>;
src/runtime/internal/keyed_each.ts:24:export function update_keyed_each(old_blocks, dirty, get_key, dynamic, ctx, list, lookup, node, destroy, create_each_block, next, get_context) {
src/runtime/internal/keyed_each.ts:38:		const child_ctx = get_context(ctx, list, i);
src/runtime/internal/keyed_each.ts:105:export function validate_each_keys(ctx, list, get_context, get_key) {
src/runtime/internal/keyed_each.ts:108:		const key = get_key(get_context(ctx, list, i));
src/runtime/internal/ssr.ts:89:	function $$render(result, props, bindings, slots, context) {
src/runtime/internal/ssr.ts:94:			context: new Map(parent_component ? parent_component.$$.context : context || []),
src/runtime/internal/ssr.ts:112:		render: (props = {}, { $$slots = {}, context = new Map() } = {}) => {
src/runtime/internal/ssr.ts:124:			const html = $$render(result, props, {}, $$slots, context);
src/runtime/internal/Component.ts:36:	context: Map<any, any>;
src/runtime/internal/Component.ts:127:		context: new Map(parent_component ? parent_component.$$.context : options.context || []),
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:26:		// TODO this probably won't work for contextual bindings
src/compiler/compile/render_ssr/handlers/EachBlock.ts:6:	const args = [node.context_node];
test:
runtime
runtime-puppeteer
test.ts
test/runtime/samples:
action-custom-event-handler-node-context
action-custom-event-handler-with-context
await-then-no-context
binding-input-checkbox-deep-contextual
binding-input-checkbox-deep-contextual-b
binding-input-text-contextual
binding-input-text-contextual-deconflicted
binding-input-text-contextual-reactive
binding-input-text-deep-contextual
binding-input-text-deep-contextual-computed-dynamic
binding-this-with-context
component-slot-context-props-each
component-slot-context-props-each-nested
component-slot-context-props-let
constructor-pass-context
context-api
context-api-b
context-api-c
context-api-d
context-in-await
contextual-callback
contextual-callback-b
deconflict-contexts
deconflict-contextual-action
deconflict-contextual-bind
each-block-deconflict-name-context
event-handler-each-context
event-handler-each-context-invalidation
module-context
module-context-bind
module-context-export
module-context-with-instance-script
store-contextual
transition-js-context
window-event-context
# Svelte changelog

## Unreleased

* Use export map to expose no-op versions of lifecycle functions for SSR ([#6743](https://github.com/sveltejs/svelte/pull/6743))
* Handle preprocessors that return empty sourcemaps ([#6757](https://github.com/sveltejs/svelte/pull/6757))

## 3.42.6

* Hide private preprocess typings ([#6622](https://github.com/sveltejs/svelte/issues/6622))
* Fix reactive function in `{:else if}` expression not being properly re-run ([#6727](https://github.com/sveltejs/svelte/pull/6727))

## 3.42.5

* In `draw` transition, account for `stroke-linecap` in determining length ([#4540](https://github.com/sveltejs/svelte/issues/4540))
* Fix regression with destructuring assignments with default values ([#6699](https://github.com/sveltejs/svelte/issues/6699))

## 3.42.4

* Only apply optimized `src` attribute handling when in an `html` namespace ([#6575](https://github.com/sveltejs/svelte/issues/6575))

~~~

#### 2. bash

~~~
cat src/runtime/internal/Component.ts src/runtime/internal/ssr.ts src/runtime/internal/lifecycle.ts; grep -rn -i "getAllContexts\|context" site/content/docs/*.md | head -40; for d in test/runtime/samples/*context-api*; do echo "== $d"; tail -n +1 $d/*; done; git log --oneline -S"context_map" ; git log --oneline -S"getAllContexts" --stat | head -60
~~~

**Result 2**

~~~
exit code 0, 4.2s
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
 * Base class for Svelte components. U
...[7124 characters omitted]...
content/docs/02-template-syntax.md:774:		const ctx = canvasElement.getContext('2d');
site/content/docs/03-run-time.md:8:The `svelte` package exposes [lifecycle functions](tutorial/onmount) and the [context API](tutorial/context-api).
site/content/docs/03-run-time.md:143:#### `setContext`
site/content/docs/03-run-time.md:146:setContext(key: any, context: any)
site/content/docs/03-run-time.md:151:Associates an arbitrary `context` object with the current component and the specified `key`. The context is then available to children of the component (including slotted content) with `getContext`.
site/content/docs/03-run-time.md:157:	import { setContext } from 'svelte';
site/content/docs/03-run-time.md:159:	setContext('answer', 42);
site/content/docs/03-run-time.md:163:> Context is not inherently reactive. If you need reactive values in context then you can pass a store into context, which *will* be reactive.
site/content/docs/03-run-time.md:165:#### `getContext`
site/content/docs/03-run-time.md:168:context: any = getContext(key: any)
site/content/docs/03-run-time.md:173:Retrieves the context that belongs to the closest parent component with the specified `key`. Must be called during component initialisation.
site/content/docs/03-run-time.md:177:	import { getContext } from 'svelte';
site/content/docs/03-run-time.md:179:	const answer = getContext('answer');
site/content/docs/03-run-time.md:183:#### `hasContext`
site/content/docs/03-run-time.md:186:hasContext: boolean = hasContext(key: any)
site/content/docs/03-run-time.md:191:Checks whether a given `key` has been set in the context of a parent component. Must be called during component initialisation.
site/content/docs/03-run-time.md:195:	import { hasContext } from 'svelte';
site/content/docs/03-run-time.md:197:	if (hasContext('answer')) {
site/content/docs/03-run-time.md:203:#### `getAllContexts`
site/content/docs/03-run-time.md:206:contexts: Map<any, any> = getAllContexts()
site/content/docs/03-run-time.md:211:Retrieves the whole context map that belongs to the closest parent component. Must be called during component initialisation. Useful, for example, if you programmatically create a component and want to pass the existing context to it.
site/content/docs/03-run-time.md:215:	import { getAllContexts } from 'svelte';
site/content/docs/03-run-time.md:217:	const contexts = getAllContexts();
site/content/docs/03-run-time.md:955:| `context` | `new Map()` | A `Map` of root-level context key-value pairs to supply to the component
site/content/docs/03-run-time.md:1147:| `context` | `new Map()` | A `Map` of root-level context key-value pairs to supply to the component
site/content/docs/03-run-time.md:1155:		context: new Map([['context-key', 'context-value']])
site/content/docs/04-compile-time.md:118:	* `module` is `true` if the value is declared in a `context="module"` script
== test/runtime/samples/context-api
==> test/runtime/samples/context-api/Tab.svelte <==
<script>
	import { getContext, onDestroy } from 'svelte';
	import { TABS } from './Tabs.svelte';

	const tab = {};
	const { registerTab, unregisterTab, selectTab, selectedTab } = getContext(TABS);

	registerTab(tab);

	onDestroy(() => {
		unregisterTab(tab);
	});
</script>

<button class:selected="{$selectedTab === tab}" on:click="{() => selectTab(tab)}">
	<slot></slot>
</button>
==> test/runtime/samples/context-api/TabList.svelte <==
<div class="tab-list">
	<slot></slot>
</div>
==> test/runtime/samples/context-api/TabPanel.svelte <==
<script>
	import { getContext, onDestroy } from 'svelte';
	import { TABS } from './Tabs.svelte';

	const panel = {};
	const { registerPanel, unregisterPanel, selectedPanel } = getContext(TABS);
	registerPanel(panel);

	onDestroy(() => {
		unregisterPanel(panel);
	});
</script>

{#if $selectedPanel === panel}
	<slot></slot>
{/if}
==> test/runtime/samples/context-api/Tabs.svelte <==


<script context="module">
	export const TABS = {};
</script>

<script>
	import { setContext } from 'svelte';
	import { writable } from 'svelte/store';

	const tabs = [];
	const panels = [];
	const selectedTab = writable(null);
	const selectedPanel = writable(null);

	setContext(TABS, {
		registerTab: tab => {
			tabs.push(tab);
			selectedTab.update(current => current || tab);
		},

		unregisterTab: tab => {
			const i = tabs.indexOf(tab);
			tabs.splice(i, 1);
			selectedTab.update(current => current === tab ? (tabs[i] || tabs[tabs.length - 1]) : current);
		},

		registerPanel: panel => {
			panels.push(panel);
			selectedPanel.update(current => current || panel);
		},

		unregisterPanel: panel => {
			const i = panels.indexOf(panel);
			panels.splice(i, 1);
			selectedPanel.update(current => current === panel ? (panels[i] || panels[panels.length - 1]) : current);
		},

		selectTab: tab => {
			const i = tabs.indexOf(tab);
			selectedTab.set(tab);
			selectedPanel.set(panels[i]);
		},

		selectedTab,
		selectedPanel
	});
</script>

<div class="tabs">
	<slot></slot>
</div>
==> test/runtime/samples/context-api/_config.js <==
export default {
	html: `
		<div class="tabs">
			<div class="tab-list">
				<button class="selected">small</button>
				<button>large</button>
			</div>

			<h2>Small panel</h2>
		</div>
	`,

	async test({ assert, component, target, window }) {
		const click = new window.MouseEvent('click');
		let buttons = target.querySelectorAll('button');

		await buttons[1].dispatchEvent(click);

		assert.htmlEqual(target.innerHTML, `
			<div class="tabs">
				<div class="tab-list">
					<button class="">small</button>
					<button class="selected">large</button>
				</div>

				<h2>Large panel</h2>
			</div>
		`);

		component.show_medium = true;

		assert.htmlEqual(target.innerHTML, `
			<div class="tabs">
				<div class="tab-list">
					<button class="">small</button>
					<button>medium</button>
					<button class="selected">large</button>
				</div>

				<h2>Large panel</h2>
			</div>
		`);

		buttons = target.querySelectorAll('button');

		await buttons[1].dispatchEvent(click);

		assert.htmlEqual(target.innerHTML, `
			<div class="tabs">
				<div class="tab-list">
					<button class="">small</button>
					<button class="selected">medium</button>
					<button class="">large</button>
				</div>

				<h2>Medium panel</h2>
			</div>
		`);

		component.show_medium = false;

		assert.htmlEqual(target.innerHTML, `
			<div class="tabs">
				<div class="tab-list">
					<button class="">small</button>
					<button class="selected">large</button>
				</div>

				<h2>Large panel</h2>
			</div>
		`);
	}
};

==> test/runtime/samples/context-api/main.svelte <==
<script>
	import Tabs from './Tabs.svelte';
	import TabList from './TabList.svelte';
	import Tab from './Tab.svelte';
	import TabPanel from './TabPanel.svelte';

	export let show_medium = false;
</script>

<Tabs>
	<TabList>
		<Tab>small</Tab>
		{#if show_medium}<Tab>medium</Tab>{/if}
		<Tab>large</Tab>
	</TabList>

	<TabPanel>
		<h2>Small panel</h2>
	</TabPanel>

	{#if show_medium}
		<TabPanel>
			<h2>Medium panel</h2>
		</TabPanel>
	{/if}

	<TabPanel>
		<h2>Large panel</h2>
	</TabPanel>
</Tabs>== test/runtime/samples/context-api-b
==> test/runtime/samples/context-api-b/Leaf.svelte <==
<script>
	import { getContext } from 'svelte';
	import { ID } from './Nested.svelte';

	const name = getContext('test');
</script>

<div>{name}</div>
==> test/runtime/samples/context-api-b/Nested.svelte <==
<script>
	import { getContext, setContext } from 'svelte';

	export let name = '';

	const parentName = getContext('test');
	setContext('test', parentName ? parentName + '/' + name : name);
</script>

<slot></slot>
==> test/runtime/samples/context-api-b/_config.js <==
export default {
	html: `
		<div>foo/bar</div>
		<div>foo/baz</div>
	`
};

==> test/runtime/samples/context-api-b/main.svelte <==
<script>
	import Nested from './Nested.svelte';
	import Leaf from './Leaf.svelte';
</script>

<Nested name='foo'>
	<Nested name='bar'>
		<Leaf/>
	</Nested>
	<Nested name='baz'>
		<Leaf/>
	</Nested>
</Nested>== test/runtime/samples/context-api-c
==> test/runtime/samples/context-api-c/Leaf.svelte <==
<script>
	import { hasContext } from 'svelte';

	const has = hasContext('test');
</script>

<div>{has}</div>
==> test/runtime/samples/context-api-c/Nested.svelte <==
<script>
	import { setContext } from 'svelte';

	export let value = '';

	if (value) {
		setContext('test', value);
	}
</script>

<slot></slot>
==> test/runtime/samples/context-api-c/_config.js <==
export default {
	html: `
		<div>true</div>
		<div>false</div>
	`
};

==> test/runtime/samples/context-api-c/main.svelte <==
<script>
  import Nested from "./Nested.svelte";
  import Leaf from "./Leaf.svelte";
</script>

<Nested value="bar">
  <Leaf />
</Nested>

<Nested>
  <Leaf />
</Nested>
== test/runtime/samples/context-api-d
==> test/runtime/samples/context-api-d/Leaf.svelte <==
<script>
	import { getAllContexts } from 'svelte';

	const context = getAllContexts();
</script>

{#each [...context.keys()] as key}
	<div>{key}: {context.get(key)}</div>
{/each}

==> test/runtime/samples/context-api-d/Nested.svelte <==
<script>
	import { setContext } from 'svelte';
  setContext('a', 1);
  setContext('b', 2);
  setContext('c', 3);
</script>

<slot></slot>
==> test/runtime/samples/context-api-d/_config.js <==
export default {
	html: `
		<div>a: 1</div>
		<div>b: 2</div>
		<div>c: 3</div>
	`
};

==> test/runtime/samples/context-api-d/main.svelte <==
<script>
  import Nested from './Nested.svelte';
  import Leaf from './Leaf.svelte';
</script>

<Nested>
  <Leaf />
</Nested>
c78a3af01 Update CHANGELOG.md
 CHANGELOG.md | 1 +
 1 file changed, 1 insertion(+)
222a9dd2c [feat] get all contexts (#6528)
 site/content/docs/03-run-time.md               | 18 ++++++++++++++++++
 src/runtime/index.ts                           |  1 +
 src/runtime/internal/lifecycle.ts              |  4 ++++
 src/runtime/ssr.ts                             |  1 +
 test/runtime/samples/context-api-d/Leaf.svelte |  9 +++++++++
 5 files changed, 33 insertions(+)

~~~

#### 3. bash

~~~
sed -n 60,150p src/runtime/internal/ssr.ts; tail -n +1 test/runtime/samples/constructor-pass-context/*; git log --oneline --stat -- test/runtime/samples/constructor-pass-context | head -30; ls test/server-side-rendering test/server-side-rendering/samples | head -80; cat test/server-side-rendering/index.ts; grep -rln "context" test/server-side-rendering/samples test/custom-elements; grep -n "context" test/runtime/index.ts; sed -n 940,960p site/content/docs/03-run-time.md; sed -n 1125,1165p site/content/docs/03-run-time.md; ls internal/index.js compiler.js; cat .mocharc*
~~~

**Result 3**

~~~
exit code 0, 0.6s
	let str = '';
	for (let i = 0; i < items.length; i += 1) {
		str += fn(items[i], i);
	}
	return str;
}

export const missing_component = {
	$$render: () => ''
};

export function validate_component(component, name) {
	if (!component || !component.$$render) {
		if (name === 'svelte:component') name += ' this={...}';
		throw new Error(`<${name}> is not a valid SSR component. You may need to review your build config to ensure that dependencies are compiled, rather than imported as pre-compiled modules`);
	}

	return component;
}

export function debug(file, line, column, values) {
	console.log(`{@debug} ${file ? file + ' ' : ''}(${line}:${column})`); // eslint-disable-line no-console
	console.log(values); // eslint-disable-line no-console
	return '';
}

let on_destroy;

export function create_ssr_component(fn) {
	function $$render(result, props, bindings, slots, context) {
		const parent_component = current_component;

		const $$ = {
			on_destroy,
			context: new Map(parent_component ? parent_component.$$.context : context || []),

			// these will be immediately discarded
			on_mount: [],
			before_update: [],
			after_update: [],
			callbacks: blank_object()
		};

		set_current_component({ $$ });

		const html = fn(result, props, bindings, slots);

		set_current_component(parent_component);
		return html;
	}

	return {
		render: (props = {}, { $$slots = {}, context = new Map() } = {}) => {
			on_destroy = [];

			const result: {
				title: string;
				head: string;
				css: Set<{
					map: null;
					code: string;
				}>;
			} = { title: '', head: '', css: new Set() };

			const html = $$render(result, props, {}, $$slots, context);

			run_all(on_destroy);

			return {
				html,
				css: {
					code: Array.from(result.css).map(css => css.code).join('\n'),
					map: null // TODO
				},
				head: result.title + result.head
			};
		},

		$$render
	};
}

export function add_attribute(name, value, boolean) {
	if (value == null || (boolean && !value)) return '';
	return ` ${name}${value === true ? '' : `=${typeof value === 'string' ? JSON.stringify(escape(value)) : `"${value}"`}`}`;
}

export function add_classes(classes) {
	return classes ? ` class="${classes}"` : '';
}
==> test/runtime/samples/constructor-pass-context/Component.svelte <==
<script>
	import { getContext } from 'svelte';

	const value = getContext('key');
	const fn = getContext('fn');
</script>

<div>{value}</div>
<button on:click={() => fn('hello world')} />
==> test/runtime/samples/constructor-pass-context/_config.js <==
export default {
	async test({ assert, target, window }) {
		const Component = require('./Component.svelte').default;

		const called = [];
		const component = new Component({
			target,
			context: new Map([
				['key', 'svelte'],
				['fn', (value) => called.push(value)]
			])
		});
		assert.htmlEqual(target.innerHTML, '<div>svelte</div><button></button>');

		const button = target.querySelector('button');
		await button.dispatchEvent(new window.MouseEvent('click'));

		assert.deepEqual(called, ['hello world']);

		component.$destroy();
	},
	test_ssr({ assert }) {
		const Component = require('./Component.svelte').default;

		const called = [];
		const { html } = Component.render(undefined, { context: new Map([
			['key', 'svelte'],
			['fn', (value) => called.push(value)]
		]) });
		assert.htmlEqual(html, '<div>svelte</div><button></button>');
	}
};

==> test/runtime/samples/constructor-pass-context/main.svelte <==
6c5257beb allow passing in context in constructor (#6032)
 .../constructor-pass-context/Component.svelte      |  9 ++++++
 .../samples/constructor-pass-context/_config.js    | 32 ++++++++++++++++++++++
 .../samples/constructor-pass-context/main.svelte   |  0
 3 files changed, 41 insertions(+)
test/server-side-rendering:
index.ts
samples

test/server-side-rendering/samples:
attribute-boolean
attribute-dynamic
attribute-escape-quotes-spread-2
attribute-escaped-quotes
attribute-escaped-quotes-spread
attribute-spread-with-null
attribute-static
bindings
bindings-empty-string
bindings-group
bindings-readonly
bindings-zero
comment
comment-preserve
component
component-binding
component-binding-renamed
component-data-dynamic
component-data-empty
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
head-meta-hydrate-duplicate
head-multiple-title
head-title
helpers
if-block-false
if-block-true
import-non-component
raw-mustaches
sanitize-name
spread-attributes
spread-attributes-boolean
spread-attributes-white-space
static-div
static-text
styles
styles-nested
text-area-bind
textarea-children
textarea-value
triple
import * as fs from 'fs';
import * as path from 'path';
import glob from 'tiny-glob/sync.js';

import {
	assert,
	showOutput,
	loadConfig,
	loadSvelte,
	setupHtmlEqual,
	tryToLoadJson,
	cleanRequireCache,
	shouldUpdateExpected,
	mkdirp
} from '../helpers';
import { set_current_component } from '../../internal';

function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, 'utf-8');
	} catch (err) {
		if (err.code !== 'ENOENT') throw err;
		return null;
	}
}

const sveltePath = process.cwd().split('\\').join('/');
let compile = null;

describe('ssr', () => {
	before(() => {
		compile = loadSvelte(true).compile;

		return setupHtmlEqual();
	});

	let saved_window;
	before(() => saved_window = global.window);
	after(() => global.window = saved_window);

	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);

		// add .solo to a sample directory name to only run that test, or
		// .show to always show the output. or both
		const solo = config.solo || /\.solo/.test(dir);
		const show = /\.show/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve(`${__dirname}/samples`, dir);

			cleanRequireCache();

			const compileOptions = {
				sveltePath,
				...config.compileOptions,
				generate: 'ssr',
				format: 'cjs'
			};

			require('../../register')(compileOptions);

			try {
				const Component = require(`${dir}/main.svelte`).default;

				const expectedHtml = tryToReadFile(`${dir}/_expected.html`);
				const expectedCss = tryToReadFile(`${dir}/_expected.css`) || '';

				const props = tryToLoadJson(`${dir}/data.json`) || undefined;

				const rendered = Component.render(props);
				const { html, css, head } = rendered;

				fs.writeFileSync(`${dir}/_actual.html`, html);
				if (css.code) fs.writeFileSync(`${dir}/_actual.css`, css.code);

				try {
					(compileOptions.preserveComments
						? assert.htmlEqualWithComments
						: assert.htmlEqual)(html, expectedHtml);
				} catch (error) {
					if (shouldUpdateExpected()) {
						fs.writeFileSync(`${dir}/_expected.html`, html);
						console.log(`Updated ${dir}/_expected.html.`);
					} else {
						throw error;
					}
				}

				try {
					assert.equal(
						css.code.replace(/^\s+/gm, '').replace(/[\r\n]/g, ''),
						expectedCss.replace(/^\s+/gm, '').replace(/[\r\n]/g, '')
					);
				} catch (error) {
					if (shouldUpdateExpected()) {
						fs.writeFileSync(`${dir}/_expected.css`, css.code);
						console.log(`Updated ${dir}/_expected.css.`);
					} else {
						throw error;
					}
				}

				if (fs.existsSync(`${dir}/_expected-head.html`)) {
					fs.writeFileSync(`${dir}/_actual-head.html`, head);

					try {
						assert.htmlEqual(
							head,
							fs.readFileSync(`${dir}/_expected-head.html`, 'utf-8')
						);
					} catch (error) {
						if (shouldUpdateExpected()) {
							fs.writeFileSync(`${dir}/_expected-head.html`, head);
							console.log(`Updated ${dir}/_expected-head.html.`);
						} else {
							throw error;
						}
					}
				}

				if (show) showOutput(dir, { generate: 'ssr', format: 'cjs' });
			} catch (err) {
				showOutput(dir, { generate: 'ssr', format: 'cjs' });
				err.stack += `\n\ncmd-click: ${path.relative(process.cwd(), dir)}/main.svelte`;
				throw err;
			} finally {
				set_current_component(null);
			}
		});
	});

	// duplicate client-side tests, as far as possible
	runRuntimeSamples('runtime');
	runRuntimeSamples('runtime-puppeteer');

	function runRuntimeSamples(suite) {
		fs.readdirSync(`test/${suite}/samples`).forEach(dir => {
			if (dir[0] === '.') return;

			const config = loadConfig(`./${suite}/samples/${dir}/_config.js`);
			const solo = config.solo || /\.solo/.test(dir);

			if (solo && process.env.CI) {
				throw new Error('Forgot to remove `solo: true` from test');
			}

			if (config.skip_if_ssr) return;

			(config.skip ? it.skip : solo ? it.only : it)(dir, () => {
				const cwd = path.resolve(`test/${suite}/samples`, dir);

				cleanRequireCache();

				delete global.window;

				const compileOptions = {
					sveltePath,
					...config.compileOptions,
					generate: 'ssr',
					format: 'cjs'
				};

				require('../../register')(compileOptions);

				glob('**/*.svelte', { cwd }).forEach(file => {
					if (file[0] === '_') return;

					const dir  = `${cwd}/_output/ssr`;
					const out = `${dir}/${file.replace(/\.svelte$/, '.js')}`;

					if (fs.existsSync(out)) {
						fs.unlinkSync(out);
					}

					mkdirp(dir);

					try {
						const { js } = compile(
							fs.readFileSync(`${cwd}/${file}`, 'utf-8'),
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

				try {
					if (config.before_test) config.before_test();

					const Component = require(`../${suite}/samples/${dir}/main.svelte`).default;
					const { html } = Component.render(config.props, {
						store: (config.store !== true) && config.store
					});

					if (config.ssrHtml) {
						assert.htmlEqual(html, config.ssrHtml);
					} else if (config.html) {
						assert.htmlEqual(html, config.html);
					}

					if (config.test_ssr) {
						config.test_ssr({ assert });
					}

					if (config.after_test) config.after_test();

					if (config.show) {
						showOutput(cwd, compileOptions);
					}
				} catch (err) {
					err.stack += `\n\ncmd-click: ${path.relative(process.cwd(), cwd)}/main.svelte`;

					if (config.error) {
						if (typeof config.error === 'function') {
							config.error(assert, err);
						} else {
							assert.equal(err.message, config.error);
						}
					} else {
						showOutput(cwd, compileOptions);
						throw err;
					}
				} finally {
					set_current_component(null);
				}
			});
		});
	}
});
	props: {
		// assuming App.svelte contains something like
		// `export let answer`:
		answer: 42
	}
});
```

The following initialisation options can be provided:

| option | default | description |
| --- | --- | --- |
| `target` | **none** | An `HTMLElement` or `ShadowRoot` to render to. This option is required
| `anchor` | `null` | A child of `target` to render the component immediately before
| `props` | `{}` | An object of properties to supply to the component
| `context` | `new Map()` | A `Map` of root-level context key-value pairs to supply to the component
| `hydrate` | `false` | See below
| `intro` | `false` | If `true`, will play transitions on initial render, rather than waiting for subsequent state changes

Existing children of `target` are left where they are.

require('svelte/register');

const App = require('./App.svelte').default;

const { head, html, css } = App.render({
	answer: 42
});
```

---

The `.render()` method accepts the following parameters:

| parameter | default | description |
| --- | --- | --- |
| `props` | `{}` | An object of properties to supply to the component
| `options` | `{}` | An object of options

The `options` object takes in the following options:

| option | default | description |
| --- | --- | --- |
| `context` | `new Map()` | A `Map` of root-level context key-value pairs to supply to the component

```js
const { head, html, css } = App.render(
	// props
	{ answer: 42 },
	// options
	{
		context: new Map([['context-key', 'context-value']])
	}
);
```
compiler.js
internal/index.js
module.exports = {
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

~~~

#### 4. bash

~~~
sed -n 25,280p test/runtime/index.ts; grep -rln "new [A-Z][A-Za-z]*({" test/runtime/samples --include=*.svelte | head -20; git log -3 --format='%h %s' -- src/runtime/internal/ssr.ts
~~~

**Result 4**

~~~
exit code 0, 0.4s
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
							if (raf.callback) raf.callback();
						}
					};
					set_now(() => raf.time);
					set_raf(cb => {
						raf.callback = () => {
							raf.callback = null;
							cb(raf.time);
							flush();
						};
					});

					try {
						mod = require(`./samples/${dir}/main.svelte`);
						SvelteComponent = mod.default;
					} catch (err) {
						showOutput(cwd, compileOptions, compile); // eslint-disable-line no-console
						throw err;
					}

					// Put things we need on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector('main');

					if (hydrate && from_ssr_html) {
						// ssr into target
						compileOptions.generate = 'ssr';
						cleanRequireCache();
						const SsrSvelteComponent = require(`./samples/${dir}/main.svelte`).default;
						const { html } = SsrSvelteComponent.render(config.props);
						target.innerHTML = html;
						delete compileOptions.generate;
					} else {
						target.innerHTML = '';
					}

					if (config.before_test) config.before_test();

					const warnings = [];
					const warn = console.warn;
					console.warn = warning => {
						warnings.push(warning);
					};

					const options = Object.assign({}, {
						target,
						hydrate,
						props: config.props,
						intro: config.intro
					}, config.options || {});

					const component = new SvelteComponent(options);

					console.warn = warn;

					if (config.error) {
						unintendedError = true;
						throw new Error('Expected a runtime error');
					}

					if (config.warnings) {
						assert.deepEqual(warnings, config.warnings);
					} else if (warnings.length) {
						unintendedError = true;
						throw new Error('Received unexpected warnings');
					}

					if (config.html) {
						assert.htmlEqual(target.innerHTML, config.html);
					}

					if (config.test) {
						return Promise.resolve(config.test({
							assert,
							component,
							mod,
							target,
							window,
							raf,
							compileOptions
						})).then(() => {
							component.$destroy();

							if (unhandled_rejection) {
								throw unhandled_rejection;
							}
						});
					} else {
						component.$destroy();
						assert.htmlEqual(target.innerHTML, '');

						if (unhandled_rejection) {
							throw unhandled_rejection;
						}
					}
				})
				.catch(err => {
					if (config.error && !unintendedError) {
						if (typeof config.error === 'function') {
							config.error(assert, err);
						} else {
							assert.equal(err.message, config.error);
						}
					} else {
						throw err;
					}
				}).catch(err => {
					failed.add(dir);
					showOutput(cwd, compileOptions, compile); // eslint-disable-line no-console
					throw err;
				})
				.catch(err => {
					// print a clickable link to open the directory
					err.stack += `\n\ncmd-click: ${path.relative(process.cwd(), cwd)}/main.svelte`;
					throw err;
				})
				.then(() => {
					if (config.show) {
						showOutput(cwd, compileOptions, compile);
					}

					flush();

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
test/runtime/samples/target-dom/main.svelte
test/runtime/samples/target-shadow-dom/main.svelte
test/runtime/samples/lifecycle-onmount-infinite-loop/main.svelte
test/runtime/samples/target-dom-detached/main.svelte
bce3641e9 fix escaping attributes in spread in SSR (#6429)
6c5257beb allow passing in context in constructor (#6032)
ddf13211a Updated to ESLint config 5.4.0 (#5541)

~~~

**Assistant**

~~~
The cause is that both the DOM `init` and the SSR `$$render` ignore a passed `context` whenever another component is initialising. I'll write the tests first, covering both paths.
~~~

#### 5. create

~~~
{
 "path": "test/runtime/samples/constructor-prefer-passed-context/Leaf.svelte",
 "content": "<script>\n\timport { getAllContexts } from 'svelte';\n\n\tconst context = getAllContexts();\n</script>\n\n{#each [...context] as [key, value]}<i>{key}: {value}</i>{/each}\n"
}
~~~

**Result 5**

~~~
Created test/runtime/samples/constructor-prefer-passed-context/Leaf.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "test/runtime/samples/constructor-prefer-passed-context/Child.svelte",
 "content": "<script>\n\timport { setContext } from 'svelte';\n\timport Leaf from './Leaf.svelte';\n\n\tsetContext('child', 'yes');\n</script>\n\n<Leaf/>\n"
}
~~~

**Result 6**

~~~
Created test/runtime/samples/constructor-prefer-passed-context/Child.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/constructor-prefer-passed-context/main.svelte",
 "content": "<script>\n\timport { getAllContexts, setContext } from 'svelte';\n\timport Child from './Child.svelte';\n\n\tsetContext('parent', 'yes');\n\n\t// programmatically create a component while this one is initialising\n\tfunction create(options) {\n\t\tif (Child.render) return Child.render({}, options).html;\n\n\t\tconst target = document.createElement('div');\n\t\tnew Child({ target, ...options });\n\t\treturn target.innerHTML;\n\t}\n\n\tconst extended = create({ context: new Map([...getAllContexts(), ['extra', 'yes']]) });\n\tconst overridden = create({ context: new Map([['parent', 'overridden']]) });\n\tconst unrelated = create({ context: new Map([['extra', 'yes']]) });\n\tconst empty = create({ context: new Map() });\n\tconst same = create({ context: getAllContexts() });\n\tconst omitted = create();\n\tconst is_undefined = create({ context: undefined });\n\n\tconst own = [...getAllContexts().keys()].join();\n</script>\n\n<div>{@html extended}</div>\n<div>{@html overridden}</div>\n<div>{@html unrelated}</div>\n<div>{@html empty}</div>\n<div>{@html same}</div>\n<div>{@html omitted}</div>\n<div>{@html is_undefined}</div>\n<p>{own}</p>\n"
}
~~~

**Result 7**

~~~
Created test/runtime/samples/constructor-prefer-passed-context/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/constructor-prefer-passed-context/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<div><i>parent: yes</i><i>extra: yes</i><i>child: yes</i></div>\n\t\t<div><i>parent: overridden</i><i>child: yes</i></div>\n\t\t<div><i>extra: yes</i><i>child: yes</i></div>\n\t\t<div><i>child: yes</i></div>\n\t\t<div><i>parent: yes</i><i>child: yes</i></div>\n\t\t<div><i>parent: yes</i><i>child: yes</i></div>\n\t\t<div><i>parent: yes</i><i>child: yes</i></div>\n\t\t<p>parent</p>\n\t`\n};\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/constructor-prefer-passed-context/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "npm run build 2>&1 | tail -5; npx mocha -g \"constructor-p\" 2>&1 | grep -v \"^\\s*[0-9]*:\" | head -90",
 "timeout_s": 600
}
~~~

**Result 9**

~~~
exit code 0, 36.5s
created compiler.js, compiler.mjs in 3.3s

> svelte@3.42.6 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly



  runtime
    ✓ constructor-pass-context  (254ms)
    ✓ constructor-pass-context (with hydration) (81ms)
    ✓ constructor-pass-context (with hydration from ssr rendered html) (105ms)

>> Child.svelte
    1: /* Child.svelte generated by Svelte v3.42.6 */
    2: "use strict";
    3:
    4: const { SvelteComponent: SvelteComponent$, create_component: create_component$, destroy_component: destroy_component$, init: init$, mount_component: mount_component$, noop: noop$, safe_not_equal: safe_not_equal$, transition_in: transition_in$, transition_out: transition_out$ } = require("/testbed/internal");
    5: const { setContext } = require("/testbed");
    6: const { default: Leaf } = require("./Leaf.svelte");
    7:
    8: function create_fragment(ctx) {
    9:     let leaf$;
   10:     let current;
   11:     leaf$ = new Leaf({});
   12:
   13:     return {
   14:         c() {
   15:             create_component$(leaf$.$$.fragment);
   16:         },
   17:         m(target, anchor) {
   18:             mount_component$(leaf$, target, anchor);
   19:             current = true;
   20:         },
   21:         p: noop$,
   22:         i(local) {
   23:             if (current) return;
   24:             transition_in$(leaf$.$$.fragment, local);
   25:             current = true;
   26:         },
   27:         o(local) {
   28:             transition_out$(leaf$.$$.fragment, local);
   29:             current = false;
   30:         },
   31:         d(detaching) {
   32:             destroy_component$(leaf$, detaching);
   33:         }
   34:     };
   35: }
   36:
   37: function instance$($$self) {
   38:     setContext('child', 'yes');
   39:     return [];
   40: }
   41:
   42: class Child$ extends SvelteComponent$ {
   43:     constructor(options) {
   44:         super();
   45:         init$(this, options, instance$, create_fragment, safe_not_equal$, {});
   46:     }
   47: }
   48:
   49: exports.default = Child$;
<< Child.svelte

>> Leaf.svelte
    1: /* Leaf.svelte generated by Svelte v3.42.6 */
    2: "use strict";
    3:
    4: const { SvelteComponent: SvelteComponent$, append: append$, destroy_each: destroy_each$, detach: detach$, element: element$, empty: empty$, init: init$, insert: insert$, noop: noop$, safe_not_equal: safe_not_equal$, text: text$ } = require("/testbed/internal");
    5: const { getAllContexts } = require("/testbed");
    6:
    7: function get_each_context$(ctx, list, i) {
    8:     const child_ctx = ctx.slice();
    9:     child_ctx[1] = list[i][0];
   10:     child_ctx[2] = list[i][1];
   11:     return child_ctx;
   12: }
   13:
   14: // (7:0) {#each [...context] as [key, value]}
   15: function create_each_block$(ctx) {
   16:     let i$;
   17:     let t0$_value$ = /*key*/ ctx[1] + "";
   18:     let t0$;
   19:     let t1$;
   20:     let t2$_value$ = /*value*/ ctx[2] + "";
   21:     let t2$;
   22:
   23:     return {
   24:         c() {
   25:             i$ = element$("i");
   26:             t0$ = text$(t0$_value$);
   27:             t1$ = text$(": ");
   28:             t2$ = text$(t2$_value$);
   29:         },
   30:         m(target, anchor) {

~~~

#### 10. bash

~~~
npx mocha -g "constructor-prefer" 2>&1 | grep -A40 "failing"
~~~

#### 11. edit

~~~
{
 "path": "src/runtime/internal/Component.ts",
 "old": "new Map(parent_component ? parent_component.$$.context : options.context || []),",
 "new": "new Map(options.context || (parent_component ? parent_component.$$.context : [])),"
}
~~~

#### 12. edit

~~~
{
 "path": "src/runtime/internal/ssr.ts",
 "old": "new Map(parent_component ? parent_component.$$.context : context || []),",
 "new": "new Map(context || (parent_component ? parent_component.$$.context : [])),"
}
~~~

#### 13. edit

~~~
{
 "path": "src/runtime/internal/ssr.ts",
 "old": "\t\trender: (props = {}, { $$slots = {}, context = new Map() } = {}) => {",
 "new": "\t\trender: (props = {}, { $$slots = {}, context }: { $$slots?: any; context?: Map<any, any> } = {}) => {"
}
~~~

#### 14. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Handle preprocessors that return empty sourcemaps ([#6757](https://github.com/sveltejs/svelte/pull/6757))\n",
 "new": "* Prefer `context` passed into component constructor over the context of the component being initialised ([#6753](https://github.com/sveltejs/svelte/issues/6753))\n* Handle preprocessors that return empty sourcemaps ([#6757](https://github.com/sveltejs/svelte/pull/6757))\n"
}
~~~

**Result 10**

~~~
exit code 0, 6.4s
  4 failing

  1) runtime
       constructor-prefer-passed-context :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><p>parent</p>'

should loosely deep-equal

'<div><i>parent:\n' +
  'yes</i><i>extra:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'overridden</i><i>child:\n' +
  'yes</i></div><div><i>extra:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><div><i>parent:\n' +
  'yes</i><i>child:\n' +
  'yes</i></div><p>parent</p>'
      + expected - actual

~~~

**Result 11**

~~~
Edited src/runtime/internal/Component.ts (1 replacement(s)).
~~~

**Result 12**

~~~
Edited src/runtime/internal/ssr.ts (1 replacement(s)).
~~~

**Result 13**

~~~
Edited src/runtime/internal/ssr.ts (1 replacement(s)).
~~~

**Result 14**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

**Assistant**

~~~
It fails for the reason in the issue: the passed keys are dropped. Next I'll rebuild with the fix and run the full suite.
~~~

#### 15. bash

~~~
{
 "command": "npm run build 2>&1 | grep -i -E \"error|warn|TS[0-9]\"; npx mocha 2>&1 > /tmp/out.txt; grep -E \"constructor-p|[0-9]+ (passing|failing|pending)\" /tmp/out.txt; grep -A60 -E \"[0-9]+ failing\" /tmp/out.txt | head -80; npx mocha --require sucrase/register --recursive 'src/**/__test__.ts' 2>&1 | tail -5; npx eslint src/runtime/internal/*.ts 2>&1 | tail; git status --short; git diff src CHANGELOG.md",
 "timeout_s": 1500
}
~~~

**Result 15**

~~~
exit code 0, 280.3s
    ✓ constructor-pass-context
    ✓ constructor-pass-context (with hydration)
    ✓ constructor-pass-context (with hydration from ssr rendered html)
    ✓ constructor-prefer-passed-context  (97ms)
    ✓ constructor-prefer-passed-context (with hydration) (74ms)
    ✓ constructor-prefer-passed-context (with hydration from ssr rendered html) (87ms)
    ✓ constructor-pass-context
    ✓ constructor-prefer-passed-context (41ms)
  4429 passing (2m)
  30 pending
  2 failing
  2 failing

  1) custom-elements
       "before all" hook for "$$props":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:750:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:739:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)

  2) runtime (puppeteer)
       "before all" hook for "component-css-custom-properties ":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:750:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:739:50)
      at Interface.emit (node:events:525:35)
      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)



      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/runtime/internal/Component.ts
 M src/runtime/internal/ssr.ts
?? test/runtime/samples/constructor-prefer-passed-context/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index cca780846..02c2750df 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -3,6 +3,7 @@
 ## Unreleased

 * Use export map to expose no-op versions of lifecycle functions for SSR ([#6743](https://github.com/sveltejs/svelte/pull/6743))
+* Prefer `context` passed into component constructor over the context of the component being initialised ([#6753](https://github.com/sveltejs/svelte/issues/6753))
 * Handle preprocessors that return empty sourcemaps ([#6757](https://github.com/sveltejs/svelte/pull/6757))

 ## 3.42.6
diff --git a/src/runtime/internal/Component.ts b/src/runtime/internal/Component.ts
index e706928af..93ba42e37 100644
--- a/src/runtime/internal/Component.ts
+++ b/src/runtime/internal/Component.ts
@@ -124,7 +124,7 @@ export function init(component, options, instance, create_fragment, not_equal, p
        on_disconnect: [],
        before_update: [],
        after_update: [],
-		context: new Map(parent_component ? parent_component.$$.context : options.context || []),
+		context: new Map(options.context || (parent_component ? parent_component.$$.context : [])),

        // everything else
        callbacks: blank_object(),
diff --git a/src/runtime/internal/ssr.ts b/src/runtime/internal/ssr.ts
index c64d88fa7..eb3817fa9 100644
--- a/src/runtime/internal/ssr.ts
+++ b/src/runtime/internal/ssr.ts
@@ -91,7 +91,7 @@ export function create_ssr_component(fn) {

        const $$ = {
            on_destroy,
-			context: new Map(parent_component ? parent_component.$$.context : context || []),
+			context: new Map(context || (parent_component ? parent_component.$$.context : [])),

            // these will be immediately discarded
            on_mount: [],
@@ -109,7 +109,7 @@ export function create_ssr_component(fn) {
    }

    return {
-		render: (props = {}, { $$slots = {}, context = new Map() } = {}) => {
+		render: (props = {}, { $$slots = {}, context }: { $$slots?: any; context?: Map<any, any> } = {}) => {
            on_destroy = [];

            const result: {

~~~

**Assistant**

~~~
A `context` passed to `new Component({ context })` is now used even when the component is created while another one is still initialising. The repo's tests pass (4429), except two browser suites, `custom-elements` and `runtime (puppeteer)`. They can't launch Chrome here because `libXss.so.1` is missing, so neither ran.

**Cause:** if a parent component was initialising, the new component always copied the parent's context and ignored the one you passed. Calling `new Component({ context: new Map([...getAllContexts(), ['extra', …]]) })` in a `<script>` therefore lost `extra`.

**Fix:**
- **In the browser** (`src/runtime/internal/Component.ts`): a passed `context` now wins. Without one, the component inherits the parent's context as before.
- **Server rendering** (`src/runtime/internal/ssr.ts`): `Component.render(props, { context })` had the same bug and follows the same rule. I also removed its default empty `Map`, which would otherwise have stopped nested `render()` calls from inheriting the parent's context.

**Behaviour change:** the passed map replaces the parent's context rather than merging with it. Passing an empty `Map` gives the component no inherited context; to extend the parent's, spread `getAllContexts()` as above.

I added a test sample, `test/runtime/samples/constructor-prefer-passed-context`, which failed before the fix and passes now in the browser runtime, hydration and server rendering. It covers extended, overridden, unrelated, empty, unchanged, omitted and `undefined` contexts, and checks that nested children get the right context and the parent's own isn't modified. I also added a changelog entry.
~~~

Session completed.
