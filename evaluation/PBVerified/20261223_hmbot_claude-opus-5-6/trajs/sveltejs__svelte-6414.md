# sveltejs__svelte-6414

Local evaluation result: unresolved.

Submitted patch SHA-256: `36443bf7db87335cda460ac79ea78e3d6e0f895ca3da73ad92ec8a8cec65706f`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -8; git status --short; cat package.json | grep -n -A25 '"scripts"'; head -20 CHANGELOG.md; cat src/compiler/compile/render_dom/wrappers/Slot.ts; grep -n "slot" -r src/runtime/internal/*.ts; ls test/runtime/samples | grep -i "transition.*slot\|slot.*transition"
~~~

**Result 1**

~~~
exit code 0, 0.8s
17c5402e3 Cleanup logos on homepage (#6409)
3f990a96b Use SSR rendered as initial html for runtime hydration test (#4444)
8dd9c1b09 docs: make yaml frontmatter in blogs valid (#6206)
c441fb1ad Bump site-kit (#6407)
9051ee011 Fix ScreenToggle button styling so text is centered (#6394)
c5f588ee5 Fix generic props relationship in SvelteComponentTyped (#6400)
6e9ecd815 Bump glob-parent from 5.1.1 to 5.1.2 (#6390)
e6c2c8ed9 Bump ws from 6.2.1 to 6.2.2 (#6383)
 M package-lock.json
 M package.json
63:  "scripts": {
64-    "test": "mocha",
65-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
66-    "quicktest": "mocha",
67-    "precoverage": "c8 mocha",
68-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
69-    "codecov": "codecov",
70-    "precodecov": "npm run coverage",
71-    "build": "rollup -c && npm run tsd",
72-    "prepare": "npm run build",
73-    "dev": "rollup -cw",
74-    "pretest": "npm run build",
75-    "posttest": "agadoo internal/index.mjs",
76-    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
77-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
78-    "lint": "echo noop"
79-  },
80-  "repository": {
81-    "type": "git",
82-    "url": "https://github.com/sveltejs/svelte.git"
83-  },
84-  "keywords": [
85-    "UI",
86-    "framework",
87-    "templates",
88-    "templating"
# Svelte changelog

## Unreleased

* Fix type signatures of `writable` and `readable`. It's possible to invoke them without arguments ([#6291](https://github.com/sveltejs/svelte/issues/6291), [#6345](https://github.com/sveltejs/svelte/issues/6345))
* Fix generic props relationship in SvelteComponentTyped ([#6400](https://github.com/sveltejs/svelte/pull/6400))

## 3.38.2

* Revert hydration optimisation for the time being ([#6279](https://github.com/sveltejs/svelte/issues/6279))

## 3.38.1

* Fix hydration regression ([#6274](https://github.com/sveltejs/svelte/issues/6274))

## 3.38.0

* Avoid recreating DOM elements during hydration ([#1067](https://github.com/sveltejs/svelte/issues/1067))
* Support passing CSS custom properties to component ([#5628](https://github.com/sveltejs/svelte/issues/5628))
* Support `:global()` as part of compound CSS selectors ([#6222](https://github.com/sveltejs/svelte/issues/6222))
import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import Slot from '../../nodes/Slot';
import FragmentWrapper from './Fragment';
import { b, p, x } from 'code-red';
import { sanitize } from '../../../utils/names';
import add_to_set from '../../utils/add_to_set';
import get_slot_data from '../../utils/get_slot_data';
import { is_reserved_keyword } from '../../utils/reserved_keywords';
import is_dynamic from './shared/is_dynamic';
import { Identifier, ObjectExpression } from 'estree';
import create_debugging_comment from './shared/create_debugging_comment';

export default class SlotWrapper extends Wrapper {
	node: Slot;
	fragment: FragmentWrapper;
	fallback: Block | null = null;
	slot_block: Block;

	var: Identifier = { type: 'Identifier', name: 'slot' };
	dependencies: Set<string> = new Set(['$$scope']);

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: Slot,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();
		this.not_static_content();

		if (this.node.children.length) {
			this.fallback = block.child({
				comment: create_debugging_comment(this.node.children[0], this.renderer.component),
				name: this.renderer.component.get_unique_name('fallback_block'),
				type: 'fallback'
			});
			renderer.blocks.push(this.fallback);
		}

		this.fragment = new FragmentWrapper(
			renderer,
			this.fallback,
			node.children,
			this,
			strip_whitespace,
			next_sibling
		);

		this.node.values.forEach(attribute => {
			add_to_set(this.dependencies, attribute.dependencies);
		});

		block.add_dependencies(this.dependencies);

		// we have to do this, just in case
		block.add_intro();
		block.add_outro();
	}

	render(
		block: Block,
		parent_node: Identifier,
		parent_nodes: Identifier
	) {
		const { renderer } = this;

		const { slot_name } = this.node;

		if (this.slot_block) {
			block = this.slot_block;
		}

		let get_slot_changes_fn;
		let get_slot_spread_changes_fn;
		let get_slot_context_fn;

		if (this.node.values.size > 0) {
			get_slot_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_changes`);
			get_slot_context_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_context`);

			const changes = x`{}` as ObjectExpression;

			const spread_dynamic_dependencies = new Set<string>();

			this.node.values.forEach(attribute => {
				if (attribute.type === 'Spread') {
					add_to_set(spread_dynamic_dependencies, Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name)));
				} else {
					const dynamic_dependencies = Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name));

					if (dynamic_dependencies.length > 0) {
						changes.properties.push(p`${attribute.name}: ${renderer.dirty(dynamic_dependencies)}`);
					}
				}
			});

			renderer.blocks.push(b`
				const ${get_slot_changes_fn} = #dirty => ${changes};
				const ${get_slot_context_fn} = #ctx => ${get_slot_data(this.node.values, block)};
			`);

			if (spread_dynamic_dependencies.size) {
				get_slot_spread_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_spread_changes`);
				renderer.blocks.push(b`
					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))} > 0 ? -1 : 0;
				`);
			}
		} else {
			get_slot_changes_fn = 'null';
			get_slot_context_fn = 'null';
		}

		let has_fallback = !!this.fallback;
		if (this.fallback) {
			this.fragment.render(this.fallback, null, x`#nodes` as Identifier);
			has_fallback = this.fallback.has_content();
			if (!has_fallback) {
				renderer.remove_block(this.fallback);
			}
		}

		const slot = block.get_unique_name(`${sanitize(slot_name)}_slot`);
		const slot_definition = block.get_unique_name(`${sanitize(slot_name)}_slot_template`);
		const slot_or_fallback = has_fallback ? block.get_unique_name(`${sanitize(slot_name)}_slot_or_fallback`) : slot;

		block.chunks.init.push(b`
			const ${slot_definition} = ${renderer.reference('#slots')}.${slot_name};
			const ${slot} = @create_slot(${slot_definition}, #ctx, ${renderer.reference('$$scope')}, ${get_slot_context_fn});
			${has_fallback ? b`const ${slot_or_fallback} = ${slot} || ${this.fallback.name}(#ctx);` : null}
		`);

		block.chunks.create.push(
			b`if (${slot_or_fallback}) ${slot_or_fallback}.c();`
		);

		if (renderer.options.hydratable) {
			block.chunks.claim.push(
				b`if (${slot_or_fallback}) ${slot_or_fallback}.l(${parent_nodes});`
			);
		}

		block.chunks.mount.push(b`
			if (${slot_or_fallback}) {
				${slot_or_fallback}.m(${parent_node || '#target'}, ${parent_node ? 'null' : '#anchor'});
			}
		`);

		block.chunks.intro.push(
			b`@transition_in(${slot_or_fallback}, #local);`
		);

		block.chunks.outro.push(
			b`@transition_out(${slot_or_fallback}, #local);`
		);

		const dynamic_dependencies = Array.from(this.dependencies).filter((name) => this.is_dependency_dynamic(name));

		const fallback_dynamic_dependencies = has_fallback
			? Array.from(this.fallback.dependencies).filter((name) => this.is_dependency_dynamic(name))
			: [];

		let condition = renderer.dirty(dynamic_dependencies);
		if (block.has_outros) {
			condition = x`!#current || ${condition}`;
		}

		const slot_update = get_slot_spread_changes_fn ? b`
			if (${slot}.p && ${condition}) {
				@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_spread_changes_fn}, ${get_slot_context_fn});
			}
		` : b`
			if (${slot}.p && ${condition}) {
				@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
			}
		`;
		const fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`
			if (${slot_or_fallback} && ${slot_or_fallback}.p && ${renderer.dirty(fallback_dynamic_dependencies)}) {
				${slot_or_fallback}.p(#ctx, #dirty);
			}
		`;

		if (fallback_update) {
			block.chunks.update.push(b`
				if (${slot}) {
					${slot_update}
				} else {
					${fallback_update}
				}
			`);
		} else {
			block.chunks.update.push(b`
				if (${slot}) {
					${slot_update}
				}
			`);
		}

		block.chunks.destroy.push(
			b`if (${slot_or_fallback}) ${slot_or_fallback}.d(detaching);`
		);
	}

	is_dependency_dynamic(name: string) {
		if (name === '$$scope') return true;
		if (this.node.scope.is_let(name)) return true;
		if (is_reserved_keyword(name)) return true;
		const variable = this.renderer.component.var_lookup.get(name);
		return is_dynamic(variable);
	}
}
src/runtime/internal/Component.ts:185:			for (const key in this.$$.slotted) {
src/runtime/internal/Component.ts:187:				this.appendChild(this.$$.slotted[key]);
src/runtime/internal/dev.ts:92:export function validate_slots(name, slot, keys) {
src/runtime/internal/dev.ts:93:	for (const slot_key of Object.keys(slot)) {
src/runtime/internal/dev.ts:94:		if (!~keys.indexOf(slot_key)) {
src/runtime/internal/dev.ts:95:			console.warn(`<${name}> received an unexpected slot "${slot_key}".`);
src/runtime/internal/dev.ts:141:	$$slot_def: any;
src/runtime/internal/dev.ts:233:	$$slot_def: Slots;
src/runtime/internal/dom.ts:404:export function get_custom_elements_slots(element: HTMLElement) {
src/runtime/internal/dom.ts:407:		result[node.slot || 'default'] = true;
src/runtime/internal/ssr.ts:77:	function $$render(result, props, bindings, slots, context) {
src/runtime/internal/ssr.ts:93:		const html = fn(result, props, bindings, slots);
src/runtime/internal/ssr.ts:100:		render: (props = {}, { $$slots = {}, context = new Map() } = {}) => {
src/runtime/internal/ssr.ts:112:			const html = $$render(result, props, {}, $$slots, context);
src/runtime/internal/utils.ts:75:export function create_slot(definition, ctx, $$scope, fn) {
src/runtime/internal/utils.ts:77:		const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
src/runtime/internal/utils.ts:78:		return definition[0](slot_ctx);
src/runtime/internal/utils.ts:82:export function get_slot_context(definition, ctx, $$scope, fn) {
src/runtime/internal/utils.ts:88:export function get_slot_changes(definition, $$scope, dirty, fn) {
src/runtime/internal/utils.ts:112:export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
src/runtime/internal/utils.ts:113:	const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
src/runtime/internal/utils.ts:114:	if (slot_changes) {
src/runtime/internal/utils.ts:115:		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
src/runtime/internal/utils.ts:116:		slot.p(slot_context, slot_changes);
src/runtime/internal/utils.ts:120:export function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_spread_changes_fn, get_slot_context_fn) {
src/runtime/internal/utils.ts:121:	const slot_changes = get_slot_spread_changes_fn(dirty) | get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
src/runtime/internal/utils.ts:122:	if (slot_changes) {
src/runtime/internal/utils.ts:123:		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
src/runtime/internal/utils.ts:124:		slot.p(slot_context, slot_changes);
src/runtime/internal/utils.ts:141:export function compute_slots(slots) {
src/runtime/internal/utils.ts:143:	for (const key in slots) {
transition-js-slot
transition-js-slot-2

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -12 -- src/compiler/compile/render_dom/wrappers/Slot.ts; git log -3 --stat --format='%h %s' -S'update_slot_spread' -- src; cat src/runtime/internal/utils.ts | sed -n 60,150p; grep -rln "update_slot\|get_slot_changes" src test --include=*.ts --include=*.js
~~~

**Result 2**

~~~
exit code 0, 0.9s
ebd21ae6d fix updating of slot contents when aborting transition (#6042)
1d6e20f2a implement <svelte:fragment> (#4556)
37b1a20c1 Add spaces next to infix operators (#5902)
933139829 support spread into slot props (#5616)
229a16d6e upgrade ESLint config (#5472)
8056829a9 allow <slot> to be part of a slot (#4295)
0ac341d2c expose which slots are present in $$slots (#4602)
fc7e99e9f fix $$props reactive for slots (#5125)
7834ca3c5 fix slot with context overflow + without let (#4862)
f111cf688 deconflict `anchor` variable name (#4769)
51c6aaff0 fix parent in slot wrapper (#4705)
cc1f2c6c9 remove unneeded fragment block (#4568)
933139829 support spread into slot props (#5616)

 src/compiler/compile/render_dom/wrappers/Slot.ts | 39 +++++++++++++-----------
 src/runtime/internal/utils.ts                    |  8 +++++
 2 files changed, 29 insertions(+), 18 deletions(-)
	}
	const unsub = store.subscribe(...callbacks);
	return unsub.unsubscribe ? () => unsub.unsubscribe() : unsub;
}

export function get_store_value<T>(store: Readable<T>): T {
	let value;
	subscribe(store, _ => value = _)();
	return value;
}

export function component_subscribe(component, store, callback) {
	component.$$.on_destroy.push(subscribe(store, callback));
}

export function create_slot(definition, ctx, $$scope, fn) {
	if (definition) {
		const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
		return definition[0](slot_ctx);
	}
}

export function get_slot_context(definition, ctx, $$scope, fn) {
	return definition[1] && fn
		? assign($$scope.ctx.slice(), definition[1](fn(ctx)))
		: $$scope.ctx;
}

export function get_slot_changes(definition, $$scope, dirty, fn) {
	if (definition[2] && fn) {
		const lets = definition[2](fn(dirty));

		if ($$scope.dirty === undefined) {
			return lets;
		}

		if (typeof lets === 'object') {
			const merged = [];
			const len = Math.max($$scope.dirty.length, lets.length);
			for (let i = 0; i < len; i += 1) {
				merged[i] = $$scope.dirty[i] | lets[i];
			}

			return merged;
		}

		return $$scope.dirty | lets;
	}

	return $$scope.dirty;
}

export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
	const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
	if (slot_changes) {
		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
		slot.p(slot_context, slot_changes);
	}
}

export function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_spread_changes_fn, get_slot_context_fn) {
	const slot_changes = get_slot_spread_changes_fn(dirty) | get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
	if (slot_changes) {
		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
		slot.p(slot_context, slot_changes);
	}
}

export function exclude_internal_props(props) {
	const result = {};
	for (const k in props) if (k[0] !== '$') result[k] = props[k];
	return result;
}

export function compute_rest_props(props, keys) {
	const rest = {};
	keys = new Set(keys);
	for (const k in props) if (!keys.has(k) && k[0] !== '$') rest[k] = props[k];
	return rest;
}

export function compute_slots(slots) {
	const result = {};
	for (const key in slots) {
		result[key] = true;
	}
	return result;
}

export function once(fn) {
	let ran = false;
src/runtime/internal/utils.ts
src/compiler/compile/render_dom/wrappers/Slot.ts
src/compiler/compile/internal_exports.ts

~~~

#### 3. bash

~~~
cd /testbed; git show ebd21ae6d; for d in transition-js-slot transition-js-slot-2; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; git log --oneline -- test/runtime/samples/transition-js-slot*
~~~

**Result 3**

~~~
exit code 0, 0.6s
commit ebd21ae6d33102b9eabeffd1ad6b36e6deda6508
Author: [author removed]
Date:   Sat May 1 00:05:43 2021 +0800

    fix updating of slot contents when aborting transition (#6042)

diff --git a/src/compiler/compile/render_dom/wrappers/Slot.ts b/src/compiler/compile/render_dom/wrappers/Slot.ts
index ffc625c21..d4629550b 100644
--- a/src/compiler/compile/render_dom/wrappers/Slot.ts
+++ b/src/compiler/compile/render_dom/wrappers/Slot.ts
@@ -164,12 +164,17 @@ export default class SlotWrapper extends Wrapper {
            ? Array.from(this.fallback.dependencies).filter((name) => this.is_dependency_dynamic(name))
            : [];

+		let condition = renderer.dirty(dynamic_dependencies);
+		if (block.has_outros) {
+			condition = x`!#current || ${condition}`;
+		}
+
        const slot_update = get_slot_spread_changes_fn ? b`
-			if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
+			if (${slot}.p && ${condition}) {
                @update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_spread_changes_fn}, ${get_slot_context_fn});
            }
        ` : b`
-			if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
+			if (${slot}.p && ${condition}) {
                @update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
            }
        `;
diff --git a/test/runtime/samples/transition-js-slot-2/Nested.svelte b/test/runtime/samples/transition-js-slot-2/Nested.svelte
new file mode 100644
index 000000000..4cd6a9b37
--- /dev/null
+++ b/test/runtime/samples/transition-js-slot-2/Nested.svelte
@@ -0,0 +1,18 @@
+<script>
+	export let visible;
+
+	function fade(node) {
+		return {
+			duration: 100,
+			tick: t => {
+				node.foo = t;
+			}
+		};
+	}
+</script>
+
+{#if visible}
+	<div transition:fade>
+		<slot></slot>
+	</div>
+{/if}
\ No newline at end of file
diff --git a/test/runtime/samples/transition-js-slot-2/_config.js b/test/runtime/samples/transition-js-slot-2/_config.js
new file mode 100644
index 000000000..67cc0b46d
--- /dev/null
+++ b/test/runtime/samples/transition-js-slot-2/_config.js
@@ -0,0 +1,23 @@
+export default {
+	html: `
+		<div>Foo</div>
+	`,
+
+	async test({ assert, component, target, window, raf }) {
+		await component.hide();
+		const div = target.querySelector('div');
+
+		raf.tick(50);
+		assert.equal(div.foo, 0.5);
+
+		await component.show();
+
+		assert.htmlEqual(target.innerHTML, '<div>Bar</div>');
+
+		raf.tick(75);
+		assert.equal(div.foo, 0.75);
+
+		raf.tick(100);
+		assert.equal(div.foo, 1);
+	}
+};
diff --git a/test/runtime/samples/transition-js-slot-2/main.svelte b/test/runtime/samples/transition-js-slot-2/main.svelte
new file mode 100644
index 000000000..2d45b5ca3
--- /dev/null
+++ b/test/runtime/samples/transition-js-slot-2/main.svelte
@@ -0,0 +1,18 @@
+<script>
+	import Nested from './Nested.svelte';
+
+	let name = 'Foo';
+	let visible = true;
+
+	export function show() {
+		visible = true;
+	}
+	export function hide() {
+		visible = false;
+		name = 'Bar';
+	}
+</script>
+
+<Nested {visible}>
+	{name}
+</Nested>
== test/runtime/samples/transition-js-slot/Nested.svelte
<script>
	export let visible;
</script>

<div>
	{#if visible}
		<slot/>
	{/if}
</div>== test/runtime/samples/transition-js-slot/_config.js
export default {
	props: {
		visible: false
	},

	html: `
		<div></div>
	`,

	test({ assert, component, target, window, raf }) {
		component.visible = true;
		const p = target.querySelector('p');
		assert.equal(p.foo, 0);

		raf.tick(50);
		assert.equal(p.foo, 0.5);

		component.visible = false;

		raf.tick(75);
		assert.equal(p.foo, 0.25);

		raf.tick(100);
		assert.equal(p.foo, 0);
	}
};
== test/runtime/samples/transition-js-slot/main.svelte
<script>
	import Nested from './Nested.svelte';

	export let visible;

	function foo(node, params) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

<Nested {visible}>
	<p transition:foo>slotted</p>
</Nested>== test/runtime/samples/transition-js-slot-2/Nested.svelte
<script>
	export let visible;

	function fade(node) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

{#if visible}
	<div transition:fade>
		<slot></slot>
	</div>
{/if}== test/runtime/samples/transition-js-slot-2/_config.js
export default {
	html: `
		<div>Foo</div>
	`,

	async test({ assert, component, target, window, raf }) {
		await component.hide();
		const div = target.querySelector('div');

		raf.tick(50);
		assert.equal(div.foo, 0.5);

		await component.show();

		assert.htmlEqual(target.innerHTML, '<div>Bar</div>');

		raf.tick(75);
		assert.equal(div.foo, 0.75);

		raf.tick(100);
		assert.equal(div.foo, 1);
	}
};
== test/runtime/samples/transition-js-slot-2/main.svelte
<script>
	import Nested from './Nested.svelte';

	let name = 'Foo';
	let visible = true;

	export function show() {
		visible = true;
	}
	export function hide() {
		visible = false;
		name = 'Bar';
	}
</script>

<Nested {visible}>
	{name}
</Nested>
ebd21ae6d fix updating of slot contents when aborting transition (#6042)
ddf13211a Updated to ESLint config 5.4.0 (#5541)
dbf0f6a2f play transitions in slots - fixes #2303

~~~

#### 4. bash

~~~
cd /testbed; grep -rn "#current\|#dirty\|current ||" src/compiler --include=*.ts; cat src/runtime/internal/transitions.ts | head -75; sed -n 60,175p src/runtime/internal/Component.ts; cat src/runtime/internal/scheduler.ts; cat src/compiler/compile/render_dom/wrappers/IfBlock.ts | sed -n 230,560p
~~~

**Result 4**

~~~
exit code 0, 0.4s
src/compiler/compile/render_dom/Renderer.ts:180:			: x`#dirty`) as Identifier | MemberExpression;
src/compiler/compile/render_dom/Block.ts:229:			this.add_variable({ type: 'Identifier', name: '#current' });
src/compiler/compile/render_dom/Block.ts:232:				this.chunks.intro.push(b`#current = true;`);
src/compiler/compile/render_dom/Block.ts:233:				this.chunks.mount.push(b`#current = true;`);
src/compiler/compile/render_dom/Block.ts:237:				this.chunks.outro.push(b`#current = false;`);
src/compiler/compile/render_dom/Block.ts:308:				let dirty: Identifier | ArrayPattern = { type: 'Identifier', name: '#dirty' };
src/compiler/compile/render_dom/Block.ts:339:					${this.has_outros && b`if (#current) return;`}
src/compiler/compile/render_dom/wrappers/Slot.ts:103:				const ${get_slot_changes_fn} = #dirty => ${changes};
src/compiler/compile/render_dom/wrappers/Slot.ts:110:					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))} > 0 ? -1 : 0;
src/compiler/compile/render_dom/wrappers/Slot.ts:169:			condition = x`!#current || ${condition}`;
src/compiler/compile/render_dom/wrappers/Slot.ts:174:				@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_spread_changes_fn}, ${get_slot_context_fn});
src/compiler/compile/render_dom/wrappers/Slot.ts:178:				@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
src/compiler/compile/render_dom/wrappers/Slot.ts:183:				${slot_or_fallback}.p(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:305:						${each_block_else}.p(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:458:				${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
src/compiler/compile/render_dom/wrappers/EachBlock.ts:538:						${iterations}[#i].p(child_ctx, #dirty);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:268:				function ${select_block_type}(#ctx, #dirty) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:282:				function ${select_block_type}(#ctx, #dirty) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:323:					if (${current_block_type} === (${current_block_type} = ${select_block_type}(#ctx, #dirty)) && ${name}) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:324:						${name}.p(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:331:					if (${current_block_type} !== (${current_block_type} = ${select_block_type}(#ctx, #dirty))) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:338:				block.chunks.update.push(b`if (${if_exists_condition}) ${name}.p(#ctx, #dirty);`);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:340:				block.chunks.update.push(b`${name}.p(#ctx, #dirty);`);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:389:					function ${select_block_type}(#ctx, #dirty) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:403:					function ${select_block_type}(#ctx, #dirty) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:451:					${dynamic && b`${name}.p(#ctx, #dirty);`}
src/compiler/compile/render_dom/wrappers/IfBlock.ts:477:				${current_block_type_index} = ${select_block_type}(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:483:						${if_current_block_type_index(b`${if_blocks}[${current_block_type_index}].p(#ctx, #dirty);`)}
src/compiler/compile/render_dom/wrappers/IfBlock.ts:497:				block.chunks.update.push(b`if (${if_exists_condition}) ${name}.p(#ctx, #dirty);`);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:499:				block.chunks.update.push(b`${name}.p(#ctx, #dirty);`);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:536:					${dynamic && b`${name}.p(#ctx, #dirty);`}
src/compiler/compile/render_dom/wrappers/IfBlock.ts:581:				if (${branch.condition}) ${name}.p(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/Title.ts:81:					condition = x`!#current || ${condition}`;
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:301:					${name_changes}.$$scope = { dirty: #dirty, ctx: #ctx };
src/compiler/compile/render_dom/wrappers/KeyBlock.ts:118:					${this.var}.p(#ctx, #dirty);
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:235:		const update_await_block_branch = b`@update_await_block_branch(${info}, #ctx, #dirty)`;
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:45:				condition = x`!#current || ${condition}`;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:209:			condition = x`!#current || ${condition}`;
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:51:						condition = x`!#current || ${condition}`;
import { identity as linear, is_function, noop, run_all } from './utils';
import { now } from './environment';
import { loop } from './loop';
import { create_rule, delete_rule } from './style_manager';
import { custom_event } from './dom';
import { add_render_callback } from './scheduler';
import { TransitionConfig } from '../transition';

let promise: Promise<void>|null;

function wait() {
	if (!promise) {
		promise = Promise.resolve();
		promise.then(() => {
			promise = null;
		});
	}

	return promise;
}

function dispatch(node: Element, direction: boolean, kind: 'start' | 'end') {
	node.dispatchEvent(custom_event(`${direction ? 'intro' : 'outro'}${kind}`));
}

const outroing = new Set();
let outros;

export function group_outros() {
	outros = {
		r: 0,     // remaining outros
		c: [],    // callbacks
		p: outros // parent group
	};
}

export function check_outros() {
	if (!outros.r) {
		run_all(outros.c);
	}
	outros = outros.p;
}

export function transition_in(block, local?: 0 | 1) {
	if (block && block.i) {
		outroing.delete(block);
		block.i(local);
	}
}

export function transition_ou
...[5075 characters omitted]...
 (dirty_components.length);

	while (flush_callbacks.length) {
		flush_callbacks.pop()();
	}

	update_scheduled = false;
	flushing = false;
	seen_callbacks.clear();
}

function update($$) {
	if ($$.fragment !== null) {
		$$.update();
		run_all($$.before_update);
		const dirty = $$.dirty;
		$$.dirty = [-1];
		$$.fragment && $$.fragment.p($$.ctx, dirty);

		$$.after_update.forEach(add_render_callback);
	}
}
				);
			}
		}

		if (has_intros || has_outros) {
			block.chunks.intro.push(b`@transition_in(${name});`);
		}

		if (needs_anchor) {
			block.add_element(
				anchor as Identifier,
				x`@empty()`,
				parent_nodes && x`@empty()`,
				parent_node
			);
		}

		this.branches.forEach(branch => {
			branch.fragment.render(branch.block, null, x`#nodes` as unknown as Identifier);
		});
	}

	render_compound(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
		dynamic,
		{ name, anchor, has_else, if_exists_condition, has_transitions },
		detaching
	) {
		const select_block_type = this.renderer.component.get_unique_name('select_block_type');
		const current_block_type = block.get_unique_name('current_block_type');
		const get_block = has_else
			? x`${current_block_type}(#ctx)`
			: x`${current_block_type} && ${current_block_type}(#ctx)`;

		if (this.needs_update) {
			block.chunks.init.push(b`
				function ${select_block_type}(#ctx, #dirty) {
					${this.branches.map(({ dependencies, condition, snippet, block }) => condition
					? b`
					${snippet && (
						dependencies.length > 0
							? b`if (${condition} == null || ${block.renderer.dirty(dependencies)}) ${condition} = !!${snippet}`
							: b`if (${condition} == null) ${condition} = !!${snippet}`
					)}
					if (${condition}) return ${block.name};`
					: b`return ${block.name};`)}
				}
			`);
		} else {
			block.chunks.init.push(b`
				function ${select_block_type}(#ctx, #dirty) {
					${this.branches.map(({ condition, snippet, block }) => condition
					? b`if (${snippet || condition}) return ${block.name};`
					: b`return ${block.name};`)}
				}
			`);
		}

		block.chunks.init.push(b`
			let ${current_block_type} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()});
			let ${name} = ${get_block};
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : '#anchor';

		if (if_exists_condition) {
			block.chunks.mount.push(
				b`if (${if_exists_condition}) ${name}.m(${initial_mount_node}, ${anchor_node});`
			);
		} else {
			block.chunks.mount.push(
				b`${name}.m(${initial_mount_node}, ${anchor_node});`
			);
		}

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const change_block = b`
				${if_exists_condition ? b`if (${if_exists_condition}) ${name}.d(1)` : b`${name}.d(1)`};
				${name} = ${get_block};
				if (${name}) {
					${name}.c();
					${has_transitions && b`@transition_in(${name}, 1);`}
					${name}.m(${update_mount_node}, ${anchor});
				}
			`;

			if (dynamic) {
				block.chunks.update.push(b`
					if (${current_block_type} === (${current_block_type} = ${select_block_type}(#ctx, #dirty)) && ${name}) {
						${name}.p(#ctx, #dirty);
					} else {
						${change_block}
					}
				`);
			} else {
				block.chunks.update.push(b`
					if (${current_block_type} !== (${current_block_type} = ${select_block_type}(#ctx, #dirty))) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			if (if_exists_condition) {
				block.chunks.update.push(b`if (${if_exists_condition}) ${name}.p(#ctx, #dirty);`);
			} else {
				block.chunks.update.push(b`${name}.p(#ctx, #dirty);`);
			}
		}

		if (if_exists_condition) {
			block.chunks.destroy.push(b`
				if (${if_exists_condition}) {
					${name}.d(${detaching});
				}
			`);
		} else {
			block.chunks.destroy.push(b`
				${name}.d(${detaching});
			`);
		}
	}

	// if any of the siblings have outros, we need to keep references to the blocks
	// (TODO does this only apply to bidi transitions?)
	render_compound_with_outros(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
		dynamic,
		{ name, anchor, has_else, has_transitions, if_exists_condition },
		detaching
	) {
		const select_block_type = this.renderer.component.get_unique_name('select_block_type');
		const current_block_type_index = block.get_unique_name('current_block_type_index');
		const previous_block_index = block.get_unique_name('previous_block_index');
		const if_block_creators = block.get_unique_name('if_block_creators');
		const if_blocks = block.get_unique_name('if_blocks');

		const if_current_block_type_index = has_else
			? nodes => nodes
			: nodes => b`if (~${current_block_type_index}) { ${nodes} }`;

		block.add_variable(current_block_type_index);
		block.add_variable(name);

		block.chunks.init.push(b`
			const ${if_block_creators} = [
				${this.branches.map(branch => branch.block.name)}
			];

			const ${if_blocks} = [];

			${this.needs_update
				? b`
					function ${select_block_type}(#ctx, #dirty) {
						${this.branches.map(({ dependencies, condition, snippet }, i) => condition
						? b`
						${snippet && (
							dependencies.length > 0
								? b`if (${block.renderer.dirty(dependencies)}) ${condition} = !!${snippet}`
								: b`if (${condition} == null) ${condition} = !!${snippet}`
						)}
						if (${condition}) return ${i};`
						: b`return ${i};`)}
						${!has_else && b`return -1;`}
					}
				`
				: b`
					function ${select_block_type}(#ctx, #dirty) {
						${this.branches.map(({ condition, snippet }, i) => condition
						? b`if (${snippet || condition}) return ${i};`
						: b`return ${i};`)}
						${!has_else && b`return -1;`}
					}
				`}
		`);

		if (has_else) {
			block.chunks.init.push(b`
				${current_block_type_index} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()});
				${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
			`);
		} else {
			block.chunks.init.push(b`
				if (~(${current_block_type_index} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()}))) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
				}
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : '#anchor';

		block.chunks.mount.push(
			if_current_block_type_index(
				b`${if_blocks}[${current_block_type_index}].m(${initial_mount_node}, ${anchor_node});`
			)
		);

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const destroy_old_block = b`
				@group_outros();
				@transition_out(${if_blocks}[${previous_block_index}], 1, 1, () => {
					${if_blocks}[${previous_block_index}] = null;
				});
				@check_outros();
			`;

			const create_new_block = b`
				${name} = ${if_blocks}[${current_block_type_index}];
				if (!${name}) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
					${name}.c();
				} else {
					${dynamic && b`${name}.p(#ctx, #dirty);`}
				}
				${has_transitions && b`@transition_in(${name}, 1);`}
				${name}.m(${update_mount_node}, ${anchor});
			`;

			const change_block = has_else
				? b`
					${destroy_old_block}

					${create_new_block}
				`
				: b`
					if (${name}) {
						${destroy_old_block}
					}

					if (~${current_block_type_index}) {
						${create_new_block}
					} else {
						${name} = null;
					}
				`;

			block.chunks.update.push(b`
				let ${previous_block_index} = ${current_block_type_index};
				${current_block_type_index} = ${select_block_type}(#ctx, #dirty);
			`);

			if (dynamic) {
				block.chunks.update.push(b`
					if (${current_block_type_index} === ${previous_block_index}) {
						${if_current_block_type_index(b`${if_blocks}[${current_block_type_index}].p(#ctx, #dirty);`)}
					} else {
						${change_block}
					}
				`);
			} else {
				block.chunks.update.push(b`
					if (${current_block_type_index} !== ${previous_block_index}) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			if (if_exists_condition) {
				block.chunks.update.push(b`if (${if_exists_condition}) ${name}.p(#ctx, #dirty);`);
			} else {
				block.chunks.update.push(b`${name}.p(#ctx, #dirty);`);
			}
		}

		block.chunks.destroy.push(
			if_current_block_type_index(b`${if_blocks}[${current_block_type_index}].d(${detaching});`)
		);
	}

	render_simple(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
		dynamic,
		{ name, anchor, if_exists_condition, has_transitions },
		detaching
	) {
		const branch = this.branches[0];

		if (branch.snippet) block.add_variable(branch.condition, branch.snippet);

		block.chunks.init.push(b`
			let ${name} = ${branch.condition} && ${branch.block.name}(#ctx);
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : '#anchor';

		block.chunks.mount.push(
			b`if (${name}) ${name}.m(${initial_mount_node}, ${anchor_node});`
		);

		if (branch.dependencies.length > 0) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const enter = b`
				if (${name}) {
					${dynamic && b`${name}.p(#ctx, #dirty);`}
					${
						has_transitions &&
						b`if (${block.renderer.dirty(branch.dependencies)}) {
							@transition_in(${name}, 1);
						}`
					}
				} else {
					${name} = ${branch.block.name}(#ctx);
					${name}.c();
					${has_transitions && b`@transition_in(${name}, 1);`}
					${name}.m(${update_mount_node}, ${anchor});
				}
			`;

			if (branch.snippet) {
				block.chunks.update.push(b`if (${block.renderer.dirty(branch.dependencies)}) ${branch.condition} = ${branch.snippet}`);
			}

			// no `p()` here — we don't want to update outroing nodes,
			// as that will typically result in glitching
			if (branch.block.has_outro_method) {
				block.chunks.update.push(b`
					if (${branch.condition}) {
						${enter}

~~~

#### 5. bash

~~~
cd /testbed; grep -n "dirty" -r src/compiler/compile/render_dom/Renderer.ts; sed -n 195,300p src/compiler/compile/render_dom/Renderer.ts; cat src/compiler/compile/utils/get_slot_definition.ts; ls; ls -d test/runtime/samples/*slot* ; grep -rl "update_slot" test --include=expected.js; grep -rln "<slot" test/js/samples; cat .mocharc* ; ls compiler.js internal/index.js
~~~

**Result 5**

~~~
exit code 0, 0.5s
175:	dirty(names: string[], is_reactive_declaration = false): Expression {
178:		const dirty = (is_reactive_declaration
179:			? x`$$self.$$.dirty`
180:			: x`#dirty`) as Identifier | MemberExpression;
216:					return x`${dirty} & /*${names.join(', ')}*/ 0` as BinaryExpression;
223:						.map(({ b, i }) => x`${dirty}[${i}] & /*${b.names.join(', ')}*/ ${b.n}`)
227:				return x`${dirty} & /*${names.join(', ')}*/ ${bitmask[0].n}` as BinaryExpression;
				const n = 1 << (value % 31);

				if (!bitmask[i]) bitmask[i] = { n: 0, names: [] };

				bitmask[i].n |= n;
				bitmask[i].names.push(name);
			});
			return bitmask;
		};

		// TODO: context-overflow make it less gross
		return {
			// Using a ParenthesizedExpression allows us to create
			// the expression lazily. TODO would be better if
			// context was determined before rendering, so that
			// this indirection was unnecessary
			type: 'ParenthesizedExpression',
			get expression() {
				const bitmask = get_bitmask();

				if (!bitmask.length) {
					return x`${dirty} & /*${names.join(', ')}*/ 0` as BinaryExpression;
				}

				if (renderer.context_overflow) {
					return bitmask
						.map((b, i) => ({ b, i }))
						.filter(({ b }) => b)
						.map(({ b, i }) => x`${dirty}[${i}] & /*${b.names.join(', ')}*/ ${b.n}`)
						.reduce((lhs, rhs) => x`${lhs} | ${rhs}`);
				}

				return x`${dirty} & /*${names.join(', ')}*/ ${bitmask[0].n}` as BinaryExpression;
			}
		} as any;
	}

	reference(node: string | Identifier | MemberExpression) {
		if (typeof node === 'string') {
			node = { type: 'Identifier', name: node };
		}

		const { name, nodes } = flatten_reference(node);
		const member = this.context_lookup.get(name);

		// TODO is this correct?
		if (this.component.var_lookup.get(name)) {
			this.component.add_reference(name);
		}

		if (member !== undefined) {
			const replacement = x`/*${member.name}*/ #ctx[${member.index}]` as MemberExpression;

			if (nodes[0].loc) replacement.object.loc = nodes[0].loc;
			nodes[0] = replacement;

			return nodes.reduce((lhs, rhs) => x`${lhs}.${rhs}`);
		}

		return node;
	}

	remove_block(block: Block | Node | Node[]) {
		this.blocks.splice(this.blocks.indexOf(block), 1);
	}
}
/usr/bin/cat: src/compiler/compile/utils/get_slot_definition.ts: No such file or directory
CHANGELOG.md
CONTRIBUTING.md
LICENSE.md
README.md
animate
check_publish_env.js
compiler.d.ts
compiler.js
compiler.js.map
compiler.mjs
compiler.mjs.map
easing
index.js
index.mjs
internal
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
test/runtime/samples/$$slot
test/runtime/samples/await-then-catch-in-slot
test/runtime/samples/bitmask-overflow-slot
test/runtime/samples/bitmask-overflow-slot-2
test/runtime/samples/bitmask-overflow-slot-3
test/runtime/samples/bitmask-overflow-slot-4
test/runtime/samples/bitmask-overflow-slot-5
test/runtime/samples/bitmask-overflow-slot-6
test/runtime/samples/component-slot-attribute-order
test/runtime/samples/component-slot-binding-dimensions-destroys-cleanly
test/runtime/samples/component-slot-chained
test/runtime/samples/component-slot-component-named
test/runtime/samples/component-slot-component-named-b
test/runtime/samples/component-slot-component-named-c
test/runtime/samples/component-slot-context-props-each
test/runtime/samples/component-slot-context-props-each-nested
test/runtime/samples/component-slot-context-props-let
test/runtime/samples/component-slot-default
test/runtime/samples/component-slot-duplicate-error
test/runtime/samples/component-slot-duplicate-error-2
test/runtime/samples/component-slot-duplicate-error-3
test/runtime/samples/component-slot-duplicate-error-4
test/runtime/samples/component-slot-dynamic
test/runtime/samples/component-slot-each-block
test/runtime/samples/component-slot-empty
test/runtime/samples/component-slot-empty-b
test/runtime/samples/component-slot-fallback
test/runtime/samples/component-slot-fallback-2
test/runtime/samples/component-slot-fallback-3
test/runtime/samples/component-slot-fallback-4
test/runtime/samples/component-slot-fallback-5
test/runtime/samples/component-slot-fallback-6
test/runtime/samples/component-slot-fallback-empty
test/runtime/samples/component-slot-if-block
test/runtime/samples/component-slot-if-block-before-node
test/runtime/samples/component-slot-if-else-block-before-node
test/runtime/samples/component-slot-let
test/runtime/samples/component-slot-let-aliased
test/runtime/samples/component-slot-let-b
test/runtime/samples/component-slot-let-c
test/runtime/samples/component-slot-let-d
test/runtime/samples/component-slot-let-destructured
test/runtime/samples/component-slot-let-destructured-2
test/runtime/samples/component-slot-let-e
test/runtime/samples/component-slot-let-f
test/runtime/samples/component-slot-let-g
test/runtime/samples/component-slot-let-in-binding
test/runtime/samples/component-slot-let-in-slot
test/runtime/samples/component-slot-let-missing-prop
test/runtime/samples/component-slot-let-named
test/runtime/samples/component-slot-let-static
test/runtime/samples/component-slot-name-with-hyphen
test/runtime/samples/component-slot-named
test/runtime/samples/component-slot-named-b
test/runtime/samples/component-slot-named-c
test/runtime/samples/component-slot-named-inherits-default-lets
test/runtime/samples/component-slot-names-sanitized
test/runtime/samples/component-slot-nested
test/runtime/samples/component-slot-nested-component
test/runtime/samples/component-slot-nested-error
test/runtime/samples/component-slot-nested-error-2
test/runtime/samples/component-slot-nested-error-3
test/runtime/samples/component-slot-nested-if
test/runtime/samples/component-slot-nested-in-element
test/runtime/samples/component-slot-nested-in-slot
test/runtime/samples/component-slot-slot
test/runtime/samples/component-slot-spread
test/runtime/samples/component-slot-spread-props
test/runtime/samples/component-slot-static-and-dynamic
test/runtime/samples/component-slot-used-with-default-event
test/runtime/samples/component-slot-warning
test/runtime/samples/component-svelte-slot
test/runtime/samples/component-svelte-slot-2
test/runtime/samples/component-svelte-slot-let
test/runtime/samples/component-svelte-slot-let-aliased
test/runtime/samples/component-svelte-slot-let-b
test/runtime/samples/component-svelte-slot-let-c
test/runtime/samples/component-svelte-slot-let-d
test/runtime/samples/component-svelte-slot-let-destructured
test/runtime/samples/component-svelte-slot-let-destructured-2
test/runtime/samples/component-svelte-slot-let-e
test/runtime/samples/component-svelte-slot-let-f
test/runtime/samples/component-svelte-slot-let-in-binding
test/runtime/samples/component-svelte-slot-let-in-slot
test/runtime/samples/component-svelte-slot-let-named
test/runtime/samples/component-svelte-slot-let-static
test/runtime/samples/component-svelte-slot-nested
test/runtime/samples/dynamic-component-slot
test/runtime/samples/props-reactive-slot
test/runtime/samples/raw-mustache-inside-slot
test/runtime/samples/slot-if-block-update-no-anchor
test/runtime/samples/slot-in-custom-element
test/runtime/samples/svg-slot-namespace
test/runtime/samples/transition-js-slot
test/runtime/samples/transition-js-slot-2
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
compiler.js
internal/index.js

~~~

#### 6. bash

~~~
cd /testbed; grep -rn "get_slot_definition\|get_initial_dirty_bit" src/compiler | head -20; cat src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts; grep -n -A22 "get_initial_dirty_bit()" src/compiler/compile/render_dom/wrappers/IfBlock.ts | tail -25; grep -n "context_overflow" -r src/compiler; sed -n 215,250p src/compiler/compile/render_dom/Block.ts; sed -n 295,360p src/compiler/compile/render_dom/Block.ts
~~~

**Result 6**

~~~
exit code 0, 0.4s
src/compiler/compile/render_dom/wrappers/SlotTemplate.ts:6:import { get_slot_definition } from './shared/get_slot_definition';
src/compiler/compile/render_dom/wrappers/SlotTemplate.ts:62:			get_slot_definition(this.block, scope, lets)
src/compiler/compile/render_dom/wrappers/IfBlock.ts:291:			let ${current_block_type} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()});
src/compiler/compile/render_dom/wrappers/IfBlock.ts:414:				${current_block_type_index} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()});
src/compiler/compile/render_dom/wrappers/IfBlock.ts:419:				if (~(${current_block_type_index} = ${select_block_type}(#ctx, ${this.get_initial_dirty_bit()}))) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:596:	get_initial_dirty_bit() {
src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts:7:export function get_slot_definition(block: Block, scope: TemplateScope, lets: Let[]) {
import Let from '../../../nodes/Let';
import { x, p } from 'code-red';
import Block from '../../Block';
import TemplateScope from '../../../nodes/shared/TemplateScope';
import { BinaryExpression } from 'estree';

export function get_slot_definition(block: Block, scope: TemplateScope, lets: Let[]) {
	if (lets.length === 0) return { block, scope };

	const context_input = {
		type: 'ObjectPattern',
		properties: lets.map(l => ({
			type: 'Property',
			kind: 'init',
			key: l.name,
			value: l.value || l.name
		}))
	};

	const properties = [];
	const value_map = new Map();

	lets.forEach(l => {
		let value;
		if (l.names.length > 1) {
			// more than one, probably destructuring
			const unique_name = block.get_unique_name(l.names.join('_')).name;
			value_map.set(l.value, unique_name);
			value = { type: 'Identifier', name: unique_name };
		} else {
			value = l.value || l.name;
		}
		properties.push({
			type: 'Property',
			kind: 'init',
			key: l.name,
			value
		});
	});

	const changes_input = {
		type: 'ObjectPattern',
		properties
	};

	const names: Set<string> = new Set();
	const names_lookup: Map<string, string> = new Map();

	lets.forEach(l => {
		l.names.forEach(name => {
			names.add(name);
			if (value_map.has(l.value)) {
				names_lookup.set(name, value_map.get(l.value));
			}
		});
	});

	const context = {
		type: 'ObjectExpression',
		properties: Array.from(names).map(name => p`${block.renderer.context_lookup.get(name).index}: ${name}`)
	};

	const { context_lookup } = block.renderer;

	// i am well aware that this code is gross
	// TODO: context-overflow make it less gross
	const changes = {
		type: 'ParenthesizedExpression',
		get expression() {
			if (block.renderer.context_overflow) {
				const grouped = [];

				Array.from(names).forEach(name => {
					const i = context_lookup.get(name).index.value as number;
					const g = Math.floor(i / 31);

					const lookup_name = names_lookup.has(name) ? names_lookup.get(name) : name;

					if (!grouped[g]) grouped[g] = [];
					grouped[g].push({ name: lookup_name, n: i % 31 });
				});

				const elements = [];

				for (let g = 0; g < grouped.length; g += 1) {
					elements[g] = grouped[g]
						? grouped[g]
							.map(({ name, n }) => x`${name} ? ${1 << n} : 0`)
							.reduce((lhs, rhs) => x`${lhs} | ${rhs}`)
						: x`0`;
				}

				return {
					type: 'ArrayExpression',
					elements
				};
			}

			return Array.from(names)
				.map(name => {
					const lookup_name = names_lookup.has(name) ? names_lookup.get(name) : name;
					const i = context_lookup.get(name).index.value as number;
					return x`${lookup_name} ? ${1 << i} : 0`;
				})
				.reduce((lhs, rhs) => x`${lhs} | ${rhs}`) as BinaryExpression;
		}
	};

	return {
		block,
		scope,
		get_context: x`${context_input} => ${context}`,
		get_changes: x`${changes_input} => ${changes}`
	};
}
435-			const update_mount_node = this.get_update_mount_node(anchor);
436-
437-			const destroy_old_block = b`
438-				@group_outros();
439-				@transition_out(${if_blocks}[${previous_block_index}], 1, 1, () => {
440-					${if_blocks}[${previous_block_index}] = null;
441-				});
--
596:	get_initial_dirty_bit() {
597-		const _this = this;
598-		// TODO: context-overflow make it less gross
599-		const val: UnaryExpression = x`-1` as UnaryExpression;
600-		return {
601-			get type() {
602-				return _this.renderer.context_overflow ? 'ArrayExpression' : 'UnaryExpression';
603-			},
604-			// as [-1]
605-			elements: [val],
606-			// as -1
607-			operator: val.operator,
608-			prefix: val.prefix,
609-			argument: val.argument
610-		};
611-	}
612-}
src/compiler/compile/render_dom/Renderer.ts:32:	context_overflow: boolean;
src/compiler/compile/render_dom/Renderer.ts:105:		this.context_overflow = this.context.length > 31;
src/compiler/compile/render_dom/Renderer.ts:219:				if (renderer.context_overflow) {
src/compiler/compile/render_dom/Block.ts:309:				if (!this.renderer.context_overflow && !this.parent) {
src/compiler/compile/render_dom/index.ts:467:	if (renderer.context_overflow) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:602:				return _this.renderer.context_overflow ? 'ArrayExpression' : 'UnaryExpression';
src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts:70:			if (block.renderer.context_overflow) {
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

			}`;
		} else {
			properties.mount = x`function #mount(#target, #anchor) {
				${this.chunks.mount}
			}`;
		}

		if (this.has_update_method || this.maintain_context) {
			if (this.chunks.update.length === 0 && !this.maintain_context) {
				properties.update = noop;
			} else {
				const ctx = this.maintain_context ? x`#new_ctx` : x`#ctx`;

				let dirty: Identifier | ArrayPattern = { type: 'Identifier', name: '#dirty' };
				if (!this.renderer.context_overflow && !this.parent) {
					dirty = { type: 'ArrayPattern', elements: [dirty] };
				}

				properties.update = x`function #update(${ctx}, ${dirty}) {
					${this.maintain_context && b`#ctx = ${ctx};`}
					${this.chunks.update}
				}`;
			}
		}

		if (this.has_animation) {
			properties.measure = x`function #measure() {
				${this.chunks.measure}
			}`;

			properties.fix = x`function #fix() {
				${this.chunks.fix}
			}`;

			properties.animate = x`function #animate() {
				${this.chunks.animate}
			}`;
		}

		if (this.has_intro_method || this.has_outro_method) {
			if (this.chunks.intro.length === 0) {
				properties.intro = noop;
			} else {
				properties.intro = x`function #intro(#local) {
					${this.has_outros && b`if (#current) return;`}
					${this.chunks.intro}
				}`;
			}

			if (this.chunks.outro.length === 0) {
				properties.outro = noop;
			} else {
				properties.outro = x`function #outro(#local) {
					${this.chunks.outro}
				}`;
			}
		}

		if (this.chunks.destroy.length === 0) {
			properties.destroy = noop;
		} else {
			properties.destroy = x`function #destroy(detaching) {
				${this.chunks.destroy}
			}`;
		}


~~~

#### 7. bash

~~~
cd /testbed; sed -n 95,175p src/runtime/internal/Component.ts; sed -n 280,310p src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts; for d in bitmask-overflow-slot-6 component-slot-spread component-slot-fallback-6; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; cat src/compiler/compile/internal_exports.ts | tr ' ' '\n' | grep slot; sed -n 1,150p test/runtime/index.ts; head -c 300 src/compiler/compile/internal_exports.ts; git check-ignore src/compiler/compile/internal_exports.ts
~~~

**Result 7**

~~~
exit code 0, 0.4s
	if (component.$$.dirty[0] === -1) {
		dirty_components.push(component);
		schedule_update();
		component.$$.dirty.fill(0);
	}
	component.$$.dirty[(i / 31) | 0] |= (1 << (i % 31));
}

export function init(component, options, instance, create_fragment, not_equal, props, dirty = [-1]) {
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
		skip_bound: false
	};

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
					updates.push(b`
						const ${name_changes} = {};
					`);
				}
			} else {
				dynamic_attributes.forEach((attribute: Attribute) => {
					const dependencies = attribute.get_dependencies();
					if (dependencies.length > 0) {
						const condition = renderer.dirty(dependencies);

						updates.push(b`
							if (${condition}) ${name_changes}.${attribute.name} = ${attribute.get_value(block)};
						`);
					}
				});
			}
		}

		if (fragment_dependencies.size > 0) {
			updates.push(b`
				if (${renderer.dirty(Array.from(fragment_dependencies))}) {
					${name_changes}.$$scope = { dirty: #dirty, ctx: #ctx };
				}`);
		}

		const munged_bindings = this.node.bindings.map(binding => {
			component.has_reactive_assignments = true;

			if (binding.name === 'this') {
				return bind_this(component, block, new BindingWrapper(block, binding, this), this.var);
			}
== test/runtime/samples/bitmask-overflow-slot-6/Slotted.svelte
<script>
	let open = false;
	function toggle() {
		open = !open;
	}
</script>

<div on:click={toggle}>
 <slot name="target" {open}></slot>

	<!-- This actually isn't necessary to reproduce. -->
	{#if open}
      <slot name="content"></slot>
	{/if}
</div>
== test/runtime/samples/bitmask-overflow-slot-6/_config.js
// overflow bitmask + slot missing `let:`
export default {
	html: `
		<div>
			<button slot="target">Toggle inside 1</button>
		</div>
		<button>Toggle outside</button>
	`,

	async test({ assert, component, target, window }) {
		const button = target.querySelectorAll('button')[1];
		const div = target.querySelector('div');
		await div.dispatchEvent(new window.MouseEvent('click'));

		assert.htmlEqual(target.innerHTML, `
			<div>
				<button slot="target">Toggle inside 1</button>
				<div slot="content">Open</div>
			</div>
			<button>Toggle outside</button>
		`);

		await button.dispatchEvent(new window.MouseEvent('click'));
		assert.htmlEqual(target.innerHTML, `
			<div>
				<button slot="target">Toggle inside 2</button>
				<div slot="content">Open</div>
			</div>
			<button>Toggle outside</button>
		`);
	}
};
== test/runtime/samples/bitmask-overflow-slot-6/main.svelte
<script>
	import Slotted from './Slotted.svelte';
	let lotsOfNumbers = Array.from({length: 50}, () => 1);

	let [a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z, aa, ab, ac, ad, ae, af, ag, ah] = lotsOfNumbers;

	let last = 1;
	function toggle () {
		last = 2;
	}
</script>

<Slotted>
	<button slot="target">
		Toggle inside {last}
	</button>

	<div slot="content">
		Open
	</div>
</Slotted>

<button on:click={toggle}>Toggle outside</button>== test/runtime/samples/component-slot-spread/Nested.svelte
<script>
	export let obj;
	export let c;
	export let d;
</script>

<slot {c} {...obj} {d} />== test/runtime/samples/component-slot-spread/_config.js
export default {
	props: {
		obj: { a: 1, b: 42 },
		c: 5,
		d: 10
	},
	html: `
		<p>1</p>
		<p>42</p>
		<p>5</p>
		<p>10</p>
	`,

	test({ assert, target, component }) {
		component.obj = { a: 2, b: 50, c: 30 };
		assert.htmlEqual(target.innerHTML, `
			<p>2</p>
			<p>50</p>
			<p>30</p>
			<p>10</p>
		`);

		component.c = 22;
		assert.htmlEqual(target.innerHTML, `
			<p>2</p>
			<p>50</p>
			<p>30</p>
			<p>10</p>
		`);

		component.d = 44;
		assert.htmlEqual(target.innerHTML, `
			<p>2</p>
			<p>50</p>
			<p>30</p>
			<p>44</p>
		`);

		component.obj = { a: 9, b: 12 };
		assert.htmlEqual(target.innerHTML, `
			<p>9</p>
			<p>12</p>
			<p>22</p>
			<p>44</p>
		`);

		component.c = 88;
		assert.htmlEqual(target.innerHTML, `
			<p>9</p>
			<p>12</p>
			<p>88</p>
			<p>44</p>
		`);
	}
};
== test/runtime/samples/component-slot-spread/main.svelte
<script>
	import Nested from './Nested.svelte';

	export let obj;
	export let c;
	export let d;
</script>

<Nested {obj} {c} {d} let:a let:b let:c let:d>
	<p>{a}</p>
	<p>{b}</p>
	<p>{c}</p>
	<p>{d}</p>
</Nested>== test/runtime/samples/component-slot-fallback-6/Foo.svelte
<slot />== test/runtime/samples/component-slot-fallback-6/Inner.svelte
<script>
	import Foo from './Foo.svelte';
</script>

<Foo>
	<slot>
		{JSON.stringify($$props)}
	</slot>
</Foo>
== test/runtime/samples/component-slot-fallback-6/_config.js
// $$props reactivity in slot fallback
export default {
	html: `
		<input>
		{"value":""}
	`,

	async test({ assert, target, window }) {
		const input = target.querySelector('input');
		input.value = 'abc';
		await input.dispatchEvent(new window.Event('input'));

		assert.htmlEqual(target.innerHTML, `
			<input>
			{"value":"abc"}
		`);
	}
};
== test/runtime/samples/component-slot-fallback-6/main.svelte
<script>
	import Inner from "./Inner.svelte";
	let value = '';
</script>

<input bind:value />

<Inner {value} />
Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","attribute_to_object","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_html_tag","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_custom_elements_slots","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","hasContext","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_await_block_branch","update_keyed_each","update_slot","update_slot_spread","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);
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

// This file is automatically generated
export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afsrc/compiler/compile/internal_exports.ts

~~~

**Solver note**

~~~
The slot-update bug comes from #6042: an aborted outro re-enters `update_slot`, which still computes changes from the current `dirty` value, so changes made during the outro are lost. I'm writing the tests first.


~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-3/Nested.svelte",
 "content": "<script>\n\texport let visible;\n\texport let slotProps;\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {slotProps}></slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/transition-js-slot-3/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-3/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let visible = true;\n\texport let slotProps = 'Foo';\n\texport let outer = 'a';\n\texport let unrelated = 0;\n</script>\n\n<Nested {visible} {slotProps} let:slotProps={value}>\n\t{value} {outer} {unrelated}\n</Nested>\n"
}
~~~

**Result 9**

~~~
Created test/runtime/samples/transition-js-slot-3/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-3/_config.js",
 "content": "// slot props (and parent state) that change while the outro is running\nexport default {\n\thtml: '<div>Foo a 0</div>',\n\n\ttest({ assert, component, target, raf }) {\n\t\tcomponent.visible = false;\n\t\tconst div = target.querySelector('div');\n\n\t\traf.tick(50);\n\t\tassert.equal(div.foo, 0.5);\n\n\t\t// outroing content is left alone\n\t\tcomponent.slotProps = 'Bar';\n\t\tcomponent.outer = 'b';\n\t\tcomponent.unrelated = 1;\n\t\tassert.htmlEqual(target.innerHTML, '<div>Foo a 0</div>');\n\n\t\t// aborted: everything that changed in the meantime is applied\n\t\tcomponent.visible = true;\n\t\tassert.equal(target.querySelector('div'), div);\n\t\tassert.htmlEqual(target.innerHTML, '<div>Bar b 1</div>');\n\n\t\traf.tick(100);\n\t\tassert.equal(div.foo, 1);\n\n\t\t// changed together with `visible`\n\t\tcomponent.$set({ visible: false, slotProps: 'Baz' });\n\t\traf.tick(150);\n\t\tassert.htmlEqual(target.innerHTML, '<div>Bar b 1</div>');\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, '<div>Baz b 1</div>');\n\t\traf.tick(200);\n\n\t\t// outro runs to completion\n\t\tcomponent.$set({ visible: false, slotProps: 'Qux' });\n\t\traf.tick(300);\n\t\tassert.htmlEqual(target.innerHTML, '');\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, '<div>Qux b 1</div>');\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/transition-js-slot-3/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-4-overflow/Nested.svelte",
 "content": "<script>\n\texport let visible;\n\texport let slotProps;\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {slotProps}></slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/transition-js-slot-4-overflow/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-4-overflow/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let visible = true;\n\texport let slotProps = 'Foo';\n\texport let first = 'a';\n\texport let v0 = 0, v1 = 1, v2 = 2, v3 = 3, v4 = 4, v5 = 5, v6 = 6, v7 = 7, v8 = 8, v9 = 9;\n\texport let v10 = 0, v11 = 1, v12 = 2, v13 = 3, v14 = 4, v15 = 5, v16 = 6, v17 = 7, v18 = 8, v19 = 9;\n\texport let v20 = 0, v21 = 1, v22 = 2, v23 = 3, v24 = 4, v25 = 5, v26 = 6, v27 = 7, v28 = 8, v29 = 9;\n\texport let v30 = 0, v31 = 1, v32 = 2, v33 = 3, v34 = 4, v35 = 5, v36 = 6, v37 = 7, v38 = 8, v39 = 9;\n\texport let last = 'z';\n</script>\n\n<Nested {visible} {slotProps} let:slotProps={value}>\n\t{value} {first}\n\t{v0}{v1}{v2}{v3}{v4}{v5}{v6}{v7}{v8}{v9}\n\t{v10}{v11}{v12}{v13}{v14}{v15}{v16}{v17}{v18}{v19}\n\t{v20}{v21}{v22}{v23}{v24}{v25}{v26}{v27}{v28}{v29}\n\t{v30}{v31}{v32}{v33}{v34}{v35}{v36}{v37}{v38}{v39}\n\t{last}\n</Nested>\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/transition-js-slot-4-overflow/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-4-overflow/_config.js",
 "content": "// aborted outro, with more than 31 values in the parent's context\nconst digits = '0123456789 0123456789 0123456789 0123456789';\n\nexport default {\n\thtml: `<div>Foo a ${digits} z</div>`,\n\n\ttest({ assert, component, target, raf }) {\n\t\tcomponent.visible = false;\n\t\traf.tick(50);\n\n\t\tcomponent.slotProps = 'Bar';\n\t\tcomponent.first = 'b';\n\t\tcomponent.last = 'y';\n\t\tassert.htmlEqual(target.innerHTML, `<div>Foo a ${digits} z</div>`);\n\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, `<div>Bar b ${digits} y</div>`);\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/transition-js-slot-4-overflow/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-5-spread/Nested.svelte",
 "content": "<script>\n\texport let visible;\n\texport let c;\n\texport let obj;\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {c} {...obj}></slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/transition-js-slot-5-spread/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-5-spread/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let visible = true;\n\texport let c = 1;\n\texport let obj = { a: 2 };\n\texport let outer = 3;\n</script>\n\n<Nested {visible} {c} {obj} let:c={x} let:a={y}>\n\t{x} {y} {outer}\n</Nested>\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/transition-js-slot-5-spread/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-5-spread/_config.js",
 "content": "// aborted outro, with spread slot props\nexport default {\n\thtml: '<div>1 2 3</div>',\n\n\ttest({ assert, component, target, raf }) {\n\t\tcomponent.visible = false;\n\t\traf.tick(50);\n\n\t\tcomponent.c = 10;\n\t\tcomponent.obj = { a: 20 };\n\t\tcomponent.outer = 30;\n\t\tassert.htmlEqual(target.innerHTML, '<div>1 2 3</div>');\n\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, '<div>10 20 30</div>');\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/transition-js-slot-5-spread/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-6-spread-overflow/Nested.svelte",
 "content": "<script>\n\texport let visible;\n\texport let c;\n\texport let obj;\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {c} {...obj}></slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 17**

~~~
Created test/runtime/samples/transition-js-slot-6-spread-overflow/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-6-spread-overflow/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let visible = true;\n\texport let c = 1;\n\texport let obj = { a: 2 };\n\texport let outer = 3;\n\texport let v0 = 0, v1 = 1, v2 = 2, v3 = 3, v4 = 4, v5 = 5, v6 = 6, v7 = 7, v8 = 8, v9 = 9;\n\texport let v10 = 0, v11 = 1, v12 = 2, v13 = 3, v14 = 4, v15 = 5, v16 = 6, v17 = 7, v18 = 8, v19 = 9;\n\texport let v20 = 0, v21 = 1, v22 = 2, v23 = 3, v24 = 4, v25 = 5, v26 = 6, v27 = 7, v28 = 8, v29 = 9;\n\texport let last = 4;\n</script>\n\n<Nested {visible} {c} {obj} let:c={x} let:a={y}>\n\t{x} {y} {outer}\n\t{v0}{v1}{v2}{v3}{v4}{v5}{v6}{v7}{v8}{v9}\n\t{v10}{v11}{v12}{v13}{v14}{v15}{v16}{v17}{v18}{v19}\n\t{v20}{v21}{v22}{v23}{v24}{v25}{v26}{v27}{v28}{v29}\n\t{last}\n</Nested>\n"
}
~~~

**Result 18**

~~~
Created test/runtime/samples/transition-js-slot-6-spread-overflow/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-6-spread-overflow/_config.js",
 "content": "// spread slot props, with more than 31 values in the parent's context\nconst digits = '0123456789 0123456789 0123456789';\n\nexport default {\n\thtml: `<div>1 2 3 ${digits} 4</div>`,\n\n\ttest({ assert, component, target, raf }) {\n\t\t// no transition involved\n\t\tcomponent.obj = { a: 5 };\n\t\tassert.htmlEqual(target.innerHTML, `<div>1 5 3 ${digits} 4</div>`);\n\n\t\t// aborted outro\n\t\tcomponent.visible = false;\n\t\traf.tick(50);\n\n\t\tcomponent.c = 10;\n\t\tcomponent.obj = { a: 20 };\n\t\tcomponent.outer = 30;\n\t\tcomponent.last = 40;\n\t\tassert.htmlEqual(target.innerHTML, `<div>1 5 3 ${digits} 4</div>`);\n\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, `<div>10 20 30 ${digits} 40</div>`);\n\t}\n};\n"
}
~~~

**Result 19**

~~~
Created test/runtime/samples/transition-js-slot-6-spread-overflow/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-7-fallback/main.svelte",
 "content": "<script>\n\texport let visible = true;\n\texport let name = 'Foo';\n\texport let items = [1, 2];\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {name}>\n\t\t\t<p title={name}>{name}</p>\n\t\t\t{#each items as item}<i>{item}</i>{/each}\n\t\t</slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 20**

~~~
Created test/runtime/samples/transition-js-slot-7-fallback/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-7-fallback/_config.js",
 "content": "// aborted outro, with fallback content\nexport default {\n\thtml: '<div><p title=\"Foo\">Foo</p> <i>1</i><i>2</i></div>',\n\n\ttest({ assert, component, target, raf }) {\n\t\tcomponent.visible = false;\n\t\traf.tick(50);\n\n\t\tcomponent.name = 'Bar';\n\t\tcomponent.items = [3];\n\t\tassert.htmlEqual(target.innerHTML, '<div><p title=\"Foo\">Foo</p> <i>1</i><i>2</i></div>');\n\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, '<div><p title=\"Bar\">Bar</p> <i>3</i></div>');\n\t}\n};\n"
}
~~~

**Result 21**

~~~
Created test/runtime/samples/transition-js-slot-7-fallback/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-8-fallback-overflow/main.svelte",
 "content": "<script>\n\texport let visible = true;\n\texport let first = 'a';\n\texport let v0 = 0, v1 = 1, v2 = 2, v3 = 3, v4 = 4, v5 = 5, v6 = 6, v7 = 7, v8 = 8, v9 = 9;\n\texport let v10 = 0, v11 = 1, v12 = 2, v13 = 3, v14 = 4, v15 = 5, v16 = 6, v17 = 7, v18 = 8, v19 = 9;\n\texport let v20 = 0, v21 = 1, v22 = 2, v23 = 3, v24 = 4, v25 = 5, v26 = 6, v27 = 7, v28 = 8, v29 = 9;\n\texport let last = 'z';\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot>\n\t\t\t{first}\n\t\t\t{v0}{v1}{v2}{v3}{v4}{v5}{v6}{v7}{v8}{v9}\n\t\t\t{v10}{v11}{v12}{v13}{v14}{v15}{v16}{v17}{v18}{v19}\n\t\t\t{v20}{v21}{v22}{v23}{v24}{v25}{v26}{v27}{v28}{v29}\n\t\t\t{last}\n\t\t</slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 22**

~~~
Created test/runtime/samples/transition-js-slot-8-fallback-overflow/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-8-fallback-overflow/_config.js",
 "content": "// aborted outro, fallback content with more than 31 values in the context\nconst digits = '0123456789 0123456789 0123456789';\n\nexport default {\n\thtml: `<div>a ${digits} z</div>`,\n\n\ttest({ assert, component, target, raf }) {\n\t\tcomponent.visible = false;\n\t\traf.tick(50);\n\n\t\tcomponent.first = 'b';\n\t\tcomponent.last = 'y';\n\t\tassert.htmlEqual(target.innerHTML, `<div>a ${digits} z</div>`);\n\n\t\tcomponent.visible = true;\n\t\tassert.htmlEqual(target.innerHTML, `<div>b ${digits} y</div>`);\n\t}\n};\n"
}
~~~

**Result 23**

~~~
Created test/runtime/samples/transition-js-slot-8-fallback-overflow/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-9-own-state/Nested.svelte",
 "content": "<script>\n\tlet visible = true;\n\tlet count = 0;\n\n\texport function set(v, c) {\n\t\tvisible = v;\n\t\tcount = c;\n\t}\n\n\tfunction fade(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.foo = t;\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#if visible}\n\t<div transition:fade>\n\t\t<slot {count}></slot>\n\t\t<slot name=\"named\" {count}></slot>\n\t\t<slot name=\"static\"></slot>\n\t</div>\n{/if}\n"
}
~~~

**Result 24**

~~~
Created test/runtime/samples/transition-js-slot-9-own-state/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-9-own-state/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let nested = undefined;\n\tconst text = 'static';\n</script>\n\n<Nested bind:this={nested} let:count>\n\t{count}\n\t<p slot=\"named\" let:count={n}>{n}</p>\n\t<b slot=\"static\">{text}</b>\n</Nested>\n"
}
~~~

**Result 25**

~~~
Created test/runtime/samples/transition-js-slot-9-own-state/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. create

~~~
{
 "path": "test/runtime/samples/transition-js-slot-9-own-state/_config.js",
 "content": "// aborted outro, driven by the component that owns the slot (the parent never updates)\nexport default {\n\thtml: '<div>0 <p slot=\"named\">0</p> <b slot=\"static\">static</b></div>',\n\n\tasync test({ assert, component, target, raf }) {\n\t\tawait component.nested.set(false, 1);\n\t\traf.tick(50);\n\t\tassert.htmlEqual(target.innerHTML, '<div>0 <p slot=\"named\">0</p> <b slot=\"static\">static</b></div>');\n\n\t\tawait component.nested.set(true, 1);\n\t\tassert.htmlEqual(target.innerHTML, '<div>1 <p slot=\"named\">1</p> <b slot=\"static\">static</b></div>');\n\t}\n};\n"
}
~~~

**Result 26**

~~~
Created test/runtime/samples/transition-js-slot-9-own-state/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; npx mocha -g \"transition-js-slot\" 2>&1 | grep -v \"^\\s*at \" | grep -n \"✓\\|✔\\|passing\\|failing\\|^ *[0-9]*) \\|^ *[+-]\" | head -90; grep -rn \"\\[-1\\]\" test/js/samples --include=expected.js | head; git status --short",
 "timeout_s": 300
}
~~~

**Result 27**

~~~
exit code 0, 4.7s
4:    ✓ transition-js-slot  (205ms)
5:    ✓ transition-js-slot (with hydration) (80ms)
6:    ✓ transition-js-slot (with hydration from ssr rendered html) (94ms)
7:    ✓ transition-js-slot-2  (46ms)
8:    ✓ transition-js-slot-2 (with hydration) (57ms)
9:    ✓ transition-js-slot-2 (with hydration from ssr rendered html) (56ms)
344:    1) transition-js-slot-3
345:    2) transition-js-slot-3 (with hydration)
346:    3) transition-js-slot-3 (with hydration from ssr rendered html)
1435:    4) transition-js-slot-4-overflow
1436:    5) transition-js-slot-4-overflow (with hydration)
1437:    6) transition-js-slot-4-overflow (with hydration from ssr rendered html)
1438:    ✓ transition-js-slot-5-spread  (45ms)
1439:    ✓ transition-js-slot-5-spread (with hydration) (42ms)
1440:    ✓ transition-js-slot-5-spread (with hydration from ssr rendered html) (56ms)
2381:    7) transition-js-slot-6-spread-overflow
2382:    8) transition-js-slot-6-spread-overflow (with hydration)
2383:    9) transition-js-slot-6-spread-overflow (with hydration from ssr rendered html)
2386:    10) transition-js-slot-7-fallback
2387:    11) transition-js-slot-7-fallback (with hydration)
2388:    12) transition-js-slot-7-fallback (with hydration from ssr rendered html)
3174:    13) transition-js-slot-8-fallback-overflow
3175:    14) transition-js-slot-8-fallback-overflow (with hydration)
3176:    15) transition-js-slot-8-fallback-overflow (with hydration from ssr rendered html)
3549:    16) transition-js-slot-9-own-state
3550:    17) transition-js-slot-9-own-state (with hydration)
3551:    18) transition-js-slot-9-own-state (with hydration from ssr rendered html)
3554:    ✓ transition-js-slot (52ms)
3555:    ✓ transition-js-slot-2 (44ms)
3556:    ✓ transition-js-slot-3 (44ms)
3557:    ✓ transition-js-slot-4-overflow (46ms)
3558:    ✓ transition-js-slot-5-spread
3559:    ✓ transition-js-slot-6-spread-overflow
3561:    19) transition-js-slot-7-fallback
3562:    ✓ transition-js-slot-8-fallback-overflow
3563:    ✓ transition-js-slot-9-own-state
3566:  17 passing (2s)
3567:  19 failing
3569:  1) runtime
3579:      + expected - actual
3581:      -<div>Foo
3582:      -a
3583:      +<div>Bar
3584:      +b
3590:  2) runtime
3594:  3) runtime
3598:  4) runtime
3608:      + expected - actual
3610:      -<div>Foo
3611:      -a
3612:      +<div>Bar
3613:      +b
3622:  5) runtime
3626:  6) runtime
3630:  7) runtime
3640:      + expected - actual
3643:      -2
3644:      +5
3653:  8) runtime
3657:  9) runtime
3661:  10) runtime
3667:  11) runtime
3671:  12) runtime
3675:  13) runtime
3685:      + expected - actual
3687:      -<div>a
3688:      +<div>b
3692:      -z</div>
3693:      +y</div>
3698:  14) runtime
3702:  15) runtime
3706:  16) runtime
3716:      + expected - actual
3718:      -<div>0
3719:      -<p slot="named">0</p><b slot="static">static</b></div>
3720:      +<div>1
3721:      +<p slot="named">1</p><b slot="static">static</b></div>
3726:  17) runtime
3730:  18) runtime
3734:  19) ssr
 M package-lock.json
 M package.json
?? test/runtime/samples/transition-js-slot-3/
?? test/runtime/samples/transition-js-slot-4-overflow/
?? test/runtime/samples/transition-js-slot-5-spread/
?? test/runtime/samples/transition-js-slot-6-spread-overflow/
?? test/runtime/samples/transition-js-slot-7-fallback/
?? test/runtime/samples/transition-js-slot-8-fallback-overflow/
?? test/runtime/samples/transition-js-slot-9-own-state/

~~~

**Assistant**

~~~
The failures are for the issue's reason, except the 7-fallback SSR one, which I'll check. Now the fix.
~~~

#### 28. bash

~~~
cd /testbed; npx mocha -g "transition-js-slot-7" 2>&1 | grep -v "^\s*at .*node_modules" | tail -60; grep -n "^import\|from 'estree'" src/compiler/compile/render_dom/Renderer.ts src/compiler/compile/render_dom/wrappers/IfBlock.ts; grep -n "UnaryExpression" src/compiler/compile/render_dom/wrappers/IfBlock.ts
~~~

**Result 28**

~~~
exit code 0, 2.9s
      at Array.map (<anonymous>)
      at map_children (compiler.js:18013:18)
      at new Fragment (compiler.js:19841:19)
      at new Component (compiler.js:20048:19)
      at compile (compiler.js:21496:20)
      at Object.require.extensions..svelte (test/runtime/index.ts:42:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.ts:144:13

  cmd-click: test/runtime/samples/transition-js-slot-7-fallback/main.svelte

  2) runtime
       transition-js-slot-7-fallback (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       transition-js-slot-7-fallback (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  4) ssr
       transition-js-slot-7-fallback:
     ValidationError: <slot> name cannot be dynamic
      at error (compiler.js:6272:16)
      at Component.error (compiler.js:20287:3)
      at /testbed/compiler.js:17843:16
      at Array.forEach (<anonymous>)
      at new Slot$1 (compiler.js:17833:19)
      at /testbed/compiler.js:18019:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18013:18)
      at new Element$1 (compiler.js:16860:19)
      at /testbed/compiler.js:18019:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18013:18)
      at new IfBlock$1 (compiler.js:17602:19)
      at /testbed/compiler.js:18019:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18013:18)
      at new Fragment (compiler.js:19841:19)
      at new Component (compiler.js:20048:19)
      at compile (compiler.js:21496:20)
      at Object.require.extensions.<computed> [as .svelte] (register.js:39:28)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:200:24)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/transition-js-slot-7-fallback/main.svelte



src/compiler/compile/render_dom/Renderer.ts:1:import Block from './Block';
src/compiler/compile/render_dom/Renderer.ts:2:import { CompileOptions, Var } from '../../interfaces';
src/compiler/compile/render_dom/Renderer.ts:3:import Component from '../Component';
src/compiler/compile/render_dom/Renderer.ts:4:import FragmentWrapper from './wrappers/Fragment';
src/compiler/compile/render_dom/Renderer.ts:5:import { x } from 'code-red';
src/compiler/compile/render_dom/Renderer.ts:6:import { Node, Identifier, MemberExpression, Literal, Expression, BinaryExpression } from 'estree';
src/compiler/compile/render_dom/Renderer.ts:7:import flatten_reference from '../utils/flatten_reference';
src/compiler/compile/render_dom/Renderer.ts:8:import { reserved_keywords } from '../utils/reserved_keywords';
src/compiler/compile/render_dom/Renderer.ts:9:import { renderer_invalidate } from './invalidate';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:1:import Wrapper from './shared/Wrapper';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:2:import Renderer from '../Renderer';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:3:import Block from '../Block';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:4:import EachBlock from '../../nodes/EachBlock';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:5:import IfBlock from '../../nodes/IfBlock';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:6:import create_debugging_comment from './shared/create_debugging_comment';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:7:import ElseBlock from '../../nodes/ElseBlock';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:8:import FragmentWrapper from './Fragment';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:9:import { b, x } from 'code-red';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:10:import { walk } from 'estree-walker';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:11:import { is_head } from './shared/is_head';
src/compiler/compile/render_dom/wrappers/IfBlock.ts:12:import { Identifier, Node, UnaryExpression } from 'estree';
12:import { Identifier, Node, UnaryExpression } from 'estree';
599:		const val: UnaryExpression = x`-1` as UnaryExpression;
602:				return _this.renderer.context_overflow ? 'ArrayExpression' : 'UnaryExpression';

~~~

#### 29. edit

~~~
{
 "path": "src/runtime/internal/utils.ts",
 "old": "export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {\n\tconst slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);\n\tif (slot_changes) {\n\t\tconst slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);\n\t\tslot.p(slot_context, slot_changes);\n\t}\n}\n\nexport function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_spread_changes_fn, get_slot_context_fn) {\n\tconst slot_changes = get_slot_spread_changes_fn(dirty) | get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);\n\tif (slot_changes) {",
 "new": "// Marks everything the slotted content can depend on as dirty, using the same\n// representation (bitmask or array of bitmasks) as the component that defines the content\nfunction get_all_slot_changes(definition, $$scope) {\n\t// `definition[2]({})` contains no changes, but tells which representation is used\n\tconst lets = definition[2] ? definition[2]({}) : $$scope.dirty;\n\n\tif (typeof lets === 'object') {\n\t\tconst len = Math.max(\n\t\t\tlets.length,\n\t\t\t$$scope.dirty ? $$scope.dirty.length : 0,\n\t\t\tMath.ceil($$scope.ctx.length / 31)\n\t\t);\n\t\treturn Array.from({ length: len }, () => -1);\n\t}\n\n\t// without `let:` and without any update of the scope, there is nothing that can have changed\n\treturn lets === undefined ? lets : -1;\n}\n\nexport function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn, all_dirty) {\n\tconst slot_changes = all_dirty\n\t\t? get_all_slot_changes(slot_definition, $$scope)\n\t\t: get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);\n\tif (slot_changes) {"
}
~~~

**Result 29**

~~~
Edited src/runtime/internal/utils.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "\t\tlet condition = renderer.dirty(dynamic_dependencies);\n\t\tif (block.has_outros) {\n\t\t\tcondition = x`!#current || ${condition}`;\n\t\t}\n\n\t\tconst slot_update = get_slot_spread_changes_fn ? b`\n\t\t\tif (${slot}.p && ${condition}) {\n\t\t\t\t@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_spread_changes_fn}, ${get_slot_context_fn});\n\t\t\t}\n\t\t` : b`\n\t\t\tif (${slot}.p && ${condition}) {\n\t\t\t\t@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});\n\t\t\t}\n\t\t`;\n\t\tconst fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`\n\t\t\tif (${slot_or_fallback} && ${slot_or_fallback}.p && ${renderer.dirty(fallback_dynamic_dependencies)}) {\n\t\t\t\t${slot_or_fallback}.p(#ctx, #dirty);\n\t\t\t}\n\t\t`;",
 "new": "\t\tlet condition = renderer.dirty(dynamic_dependencies);\n\t\tlet fallback_condition = renderer.dirty(fallback_dynamic_dependencies);\n\t\tlet fallback_dirty = x`#dirty`;\n\t\tlet all_dirty = get_slot_spread_changes_fn ? x`${get_slot_spread_changes_fn}(#dirty)` : null;\n\n\t\t// Outroing blocks are not updated. When the outro is aborted, `#dirty` only has the most\n\t\t// recent changes, so everything has to be considered dirty to catch up with the missed ones\n\t\tif (block.has_outros) {\n\t\t\tcondition = x`!#current || ${condition}`;\n\t\t\tfallback_condition = x`!#current || ${fallback_condition}`;\n\t\t\tfallback_dirty = x`#current ? #dirty : ${renderer.get_all_dirty()}`;\n\t\t\tall_dirty = all_dirty ? x`!#current || ${all_dirty}` : x`!#current`;\n\t\t}\n\n\t\tconst slot_update = b`\n\t\t\tif (${slot}.p && ${condition}) {\n\t\t\t\t@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn}, ${all_dirty});\n\t\t\t}\n\t\t`;\n\t\tconst fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`\n\t\t\tif (${slot_or_fallback} && ${slot_or_fallback}.p && ${fallback_condition}) {\n\t\t\t\t${slot_or_fallback}.p(#ctx, ${fallback_dirty});\n\t\t\t}\n\t\t`;"
}
~~~

**Result 30**

~~~
Edited src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "\t\t\t\t\tconst ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))} > 0 ? -1 : 0;",
 "new": "\t\t\t\t\tconst ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))};"
}
~~~

**Result 31**

~~~
Edited src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/compiler/compile/render_dom/Renderer.ts",
 "old": "\treference(node: string | Identifier | MemberExpression) {",
 "new": "\t// the value of `#dirty` when everything in the context is dirty\n\tget_all_dirty(): Expression {\n\t\tconst renderer = this;\n\n\t\treturn {\n\t\t\t// evaluated lazily, see `dirty` above\n\t\t\ttype: 'ParenthesizedExpression',\n\t\t\tget expression() {\n\t\t\t\treturn renderer.context_overflow\n\t\t\t\t\t? x`[${Array.from({ length: Math.ceil(renderer.context.length / 31) }, () => x`-1`)}]`\n\t\t\t\t\t: x`-1`;\n\t\t\t}\n\t\t} as any;\n\t}\n\n\treference(node: string | Identifier | MemberExpression) {"
}
~~~

**Result 32**

~~~
Edited src/compiler/compile/render_dom/Renderer.ts (1 replacement(s)).
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; git diff src; sed -n 172,182p src/compiler/compile/render_dom/Renderer.ts; npm run build 2>&1 | tail -30; git status --short; npx mocha 2>&1 | grep -v \"✓\" > /tmp/out; grep -n \"passing\\|failing\" /tmp/out; sed -n '/failing/,$p' /tmp/out | head -80",
 "timeout_s": 900
}
~~~

**Result 33**

~~~
exit code 0, 163.3s
diff --git a/src/compiler/compile/render_dom/Renderer.ts b/src/compiler/compile/render_dom/Renderer.ts
index 2e76ac591..534b22329 100644
--- a/src/compiler/compile/render_dom/Renderer.ts
+++ b/src/compiler/compile/render_dom/Renderer.ts
@@ -229,6 +229,21 @@ export default class Renderer {
        } as any;
    }

+	// the value of `#dirty` when everything in the context is dirty
+	get_all_dirty(): Expression {
+		const renderer = this;
+
+		return {
+			// evaluated lazily, see `dirty` above
+			type: 'ParenthesizedExpression',
+			get expression() {
+				return renderer.context_overflow
+					? x`[${Array.from({ length: Math.ceil(renderer.context.length / 31) }, () => x`-1`)}]`
+					: x`-1`;
+			}
+		} as any;
+	}
+
    reference(node: string | Identifier | MemberExpression) {
        if (typeof node === 'string') {
            node = { type: 'Identifier', name: node };
diff --git a/src/compiler/compile/render_dom/wrappers/Slot.ts b/src/compiler/compile/render_dom/wrappers/Slot.ts
index d4629550b..adffd2559 100644
--- a/src/compiler/compile/render_dom/wrappers/Slot.ts
+++ b/src/compiler/compile/render_dom/wrappers/Slot.ts
@@ -107,7 +107,7 @@ export default class SlotWrapper extends Wrapper {
            if (spread_dynamic_dependencies.size) {
                get_slot_spread_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_spread_changes`);
                renderer.blocks.push(b`
-					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))} > 0 ? -1 : 0;
+					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))};
                `);
            }
        } else {
@@ -165,22 +165,27 @@ export default class SlotWrapper extends Wrapper {
            : [];

        let condition = renderer.dirty(dynamic_dependencies);
+		let fallback_condition = renderer.dirty(fallback_dynamic_dependencies);
+		let fallback_dirty = x`#dirty`;
+		let all_dirty = get_slot_spread_changes_fn ? x`${get_slot_spread_changes_fn}(#dirty)` : null;
+
+		// Outroing blocks are not updated. When the outro is aborted, `#dirty` only has the most
+		// recent changes, so everything has to be considered dirty to catch up with the missed ones
        if (block.has_outros) {
            condition = x`!#current || ${condition}`;
+			fallback_condition = x`!#current || ${fallback_condition}`;
+			fallback_dirty = x`#current ? #dirty : ${renderer.get_all_dirty()}`;
+			all_dirty = all_dirty ? x`!#current || ${all_dirty}` : x`!#current`;
        }

-		const slot_update = get_slot_spread_changes_fn ? b`
-			if (${slot}.p && ${condition}) {
-				@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_spread_changes_fn}, ${get_slot_context_fn});
-			}
-		` : b`
+		const slot_update = b`
            if (${slot}.p && ${condition}) {
-				@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
+				@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn}, ${all_dirty});
            }
        `;
        const fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`
-			if (${slot_or_fallback} && ${slot_or_fallback}.p && ${renderer.dirty(fallback_dynamic_dependencies)}) {
-				${slot_or_fallback}.p(#ctx, #dirty);
+			if (${slot_or_fallback} && ${slot_or_fallback}.p && ${fallback_condition}) {
+				${slot_or_fallback}.p(#ctx, ${fallback_dirty});
            }
        `;

diff --git a/src/runtime/internal/utils.ts b/src/runtime/internal/utils.ts
index 084019fb5..099d24590 100644
--- a/src/runtime/internal/utils.ts
+++ b/src/runtime/internal/utils.ts
@@ -109,16 +109,29 @@ export function get_slot_changes(definition, $$scope, dirty, fn) {
    return $$scope.dirty;
 }

-export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
-	const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
-	if (slot_changes) {
-		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
-		slot.p(slot_context, slot_changes);
+// Marks everything the slotted content can depend on as dirty, using the same
+// representation (bitmask or array of bitmasks) as the component that defines the content
+function get_all_slot_changes(definition, $$scope) {
+	// `definition[2]({})` contains no changes, but tells which representation is used
+	const lets = definition[2] ? definition[2]({}) : $$scope.dirty;
+
+	if (typeof lets === 'object') {
+		const len = Math.max(
+			lets.length,
+			$$scope.dirty ? $$scope.dirty.length : 0,
+			Math.ceil($$scope.ctx.length / 31)
+		);
+		return Array.from({ length: len }, () => -1);
    }
+
+	// without `let:` and without any update of the scope, there is nothing that can have changed
+	return lets === undefined ? lets : -1;
 }

-export function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_spread_changes_fn, get_slot_context_fn) {
-	const slot_changes = get_slot_spread_changes_fn(dirty) | get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
+export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn, all_dirty) {
+	const slot_changes = all_dirty
+		? get_all_slot_changes(slot_definition, $$scope)
+		: get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
    if (slot_changes) {
        const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
        slot.p(slot_context, slot_changes);
		return renderer_invalidate(this, name, value, main_execution_context);
	}

	dirty(names: string[], is_reactive_declaration = false): Expression {
		const renderer = this;

		const dirty = (is_reactive_declaration
			? x`$$self.$$.dirty`
			: x`#dirty`) as Identifier | MemberExpression;

		const get_bitmask = () => {

src/runtime/animate/index.ts → animate/index.mjs, animate/index.js...
created animate/index.mjs, animate/index.js in 63ms

src/runtime/easing/index.ts → easing/index.mjs, easing/index.js...
created easing/index.mjs, easing/index.js in 112ms

src/runtime/internal/index.ts → internal/index.mjs, internal/index.js...
created internal/index.mjs, internal/index.js in 592ms

src/runtime/motion/index.ts → motion/index.mjs, motion/index.js...
created motion/index.mjs, motion/index.js in 102ms

src/runtime/store/index.ts → store/index.mjs, store/index.js...
created store/index.mjs, store/index.js in 52ms

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 49ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 17 more
created compiler.js, compiler.mjs in 2.6s

> svelte@3.38.2 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/Renderer.ts
 M src/compiler/compile/render_dom/wrappers/Slot.ts
 M src/runtime/internal/utils.ts
?? test/runtime/samples/transition-js-slot-3/
?? test/runtime/samples/transition-js-slot-4-overflow/
?? test/runtime/samples/transition-js-slot-5-spread/
?? test/runtime/samples/transition-js-slot-6-spread-overflow/
?? test/runtime/samples/transition-js-slot-7-fallback/
?? test/runtime/samples/transition-js-slot-8-fallback-overflow/
?? test/runtime/samples/transition-js-slot-9-own-state/
1884:  4265 passing (2m)
1886:  9 failing
  9 failing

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

  2) runtime
       transition-js-slot-3 :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>Baz\nb\n1</div>'

should loosely deep-equal

''
      + expected - actual

      -<div>Baz
      -b
      -1</div>

      at Object.exports.assert.htmlEqual (test/helpers.ts:159:18)
      at Object.test (test/runtime/samples/transition-js-slot-3/_config.js:37:10)
      at /testbed/test/runtime/index.ts:204:37

  cmd-click: test/runtime/samples/transition-js-slot-3/main.svelte

  3) runtime
       transition-js-slot-3 (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       transition-js-slot-3 (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime
       transition-js-slot-7-fallback :
     ValidationError: <slot> name cannot be dynamic
      at error (compiler.js:6272:16)
      at Component.error (compiler.js:20307:3)
      at /testbed/compiler.js:17863:16
      at Array.forEach (<anonymous>)
      at new Slot$1 (compiler.js:17853:19)
      at /testbed/compiler.js:18039:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18033:18)
      at new Element$1 (compiler.js:16880:19)
      at /testbed/compiler.js:18039:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18033:18)
      at new IfBlock$1 (compiler.js:17622:19)
      at /testbed/compiler.js:18039:16
      at Array.map (<anonymous>)
      at map_children (compiler.js:18033:18)
      at new Fragment (compiler.js:19861:19)
      at new Component (compiler.js:20068:19)
      at compile (compiler.js:21516:20)
      at Object.require.extensions..svelte (test/runtime/index.ts:42:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)

~~~

**Solver note**

~~~
Both remaining failures seem to be in my own tests: slot-7 uses `name`, a reserved slot attribute, so I'm renaming that prop, and I'm checking whether slot-3's outro failure happens without my change.


~~~

#### 34. edit

~~~
{
 "path": "test/runtime/samples/transition-js-slot-7-fallback/main.svelte",
 "old": "\t\t<slot {name}>",
 "new": "\t\t<slot value={name}>"
}
~~~

**Result 34**

~~~
Edited test/runtime/samples/transition-js-slot-7-fallback/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. bash

~~~
cd /testbed; sed -n 230,370p src/runtime/internal/transitions.ts; cat src/runtime/internal/loop.ts; sed -n '/^  6)/,$p' /tmp/out | grep -v "^ *at "
~~~

**Result 35**

~~~
exit code 0, 0.3s

	let t = intro ? 0 : 1;

	let running_program = null;
	let pending_program = null;
	let animation_name = null;

	function clear_animation() {
		if (animation_name) delete_rule(node, animation_name);
	}

	function init(program, duration) {
		const d = program.b - t;
		duration *= Math.abs(d);

		return {
			a: t,
			b: program.b,
			d,
			duration,
			start: program.start,
			end: program.start + duration,
			group: program.group
		};
	}

	function go(b) {
		const {
			delay = 0,
			duration = 300,
			easing = linear,
			tick = noop,
			css
		} = config || null_transition;

		const program = {
			start: now() + delay,
			b
		};

		if (!b) {
			// @ts-ignore todo: improve typings
			program.group = outros;
			outros.r += 1;
		}

		if (running_program || pending_program) {
			pending_program = program;
		} else {
			// if this is an intro, and there's a delay, we need to do
			// an initial tick and/or apply CSS animation immediately
			if (css) {
				clear_animation();
				animation_name = create_rule(node, t, b, duration, delay, easing, css);
			}

			if (b) tick(0, 1);

			running_program = init(program, duration);
			add_render_callback(() => dispatch(node, b, 'start'));

			loop(now => {
				if (pending_program && now > pending_program.start) {
					running_program = init(pending_program, duration);
					pending_program = null;

					dispatch(node, running_program.b, 'start');

					if (css) {
						clear_animation();
						animation_name = create_rule(node, t, running_program.b, running_program.duration, 0, easing, config.css);
					}
				}

				if (running_program) {
					if (now >= running_program.end) {
						tick(t = running_program.b, 1 - t);
						dispatch(node, running_program.b, 'end');

						if (!pending_program) {
							// we're done
							if (running_program.b) {
								// intro — we can tidy up immediately
								clear_animation();
							} else {
								// outro — needs to be coordinated
								if (!--running_program.group.r) run_all(running_program.group.c);
							}
						}

						running_program = null;
					} else if (now >= running_program.start) {
						const p = now - running_program.start;
						t = running_program.a + running_program.d * easing(p / running_program.duration);
						tick(t, 1 - t);
					}
				}

				return !!(running_program || pending_program);
			});
		}
	}

	return {
		run(b) {
			if (is_function(config)) {
				wait().then(() => {
					// @ts-ignore
					config = config();
					go(b);
				});
			} else {
				go(b);
			}
		},

		end() {
			clear_animation();
			running_program = pending_program = null;
		}
	};
}
import { raf } from './environment';

export interface Task { abort(): void; promise: Promise<void> }

type TaskCallback = (now: number) => boolean | void;
type TaskEntry = { c: TaskCallback; f: () => void };

const tasks = new Set<TaskEntry>();

function run_tasks(now: number) {
	tasks.forEach(task => {
		if (!task.c(now)) {
			tasks.delete(task);
			task.f();
		}
	});

	if (tasks.size !== 0) raf(run_tasks);
}

/**
 * For testing purposes only!
 */
export function clear_loops() {
	tasks.clear();
}

/**
 * Creates a new task that runs on each raf frame
 * until it returns a falsy value or is aborted
 */
export function loop(callback: TaskCallback): Task {
	let task: TaskEntry;

	if (tasks.size === 0) raf(run_tasks);

	return {
		promise: new Promise(fulfill => {
			tasks.add(task = { c: callback, f: fulfill });
		}),
		abort() {
			tasks.delete(task);
		}
	};
}
  6) runtime
       transition-js-slot-7-fallback (with hydration):
     Error: skipping test, already failed

  7) runtime
       transition-js-slot-7-fallback (with hydration from ssr rendered html):
     Error: skipping test, already failed

  8) runtime (puppeteer)
       "before all" hook for "component-css-custom-properties ":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md


  9) ssr
       transition-js-slot-7-fallback:
     ValidationError: <slot> name cannot be dynamic

  cmd-click: test/runtime/samples/transition-js-slot-7-fallback/main.svelte




~~~

**Solver note**

~~~
The test missed the flush because `$set` only schedules it, so I'll await it like the sibling test does. I'm also switching the spread case to `immutable` and adding the changelog entry.


~~~

#### 36. edit

~~~
{
 "path": "test/runtime/samples/transition-js-slot-3/_config.js",
 "old": "\ttest({",
 "new": "\tasync test({"
}
~~~

**Result 36**

~~~
Edited test/runtime/samples/transition-js-slot-3/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. edit

~~~
{
 "path": "test/runtime/samples/transition-js-slot-3/_config.js",
 "old": "\t\tcomponent.$set(",
 "new": "\t\tawait component.$set(",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited test/runtime/samples/transition-js-slot-3/_config.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 38. edit

~~~
{
 "path": "test/runtime/samples/transition-js-slot-5-spread/_config.js",
 "old": "export default {\n",
 "new": "export default {\n\timmutable: true,\n\n"
}
~~~

**Result 38**

~~~
Edited test/runtime/samples/transition-js-slot-5-spread/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 39. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Fix generic props relationship in SvelteComponentTyped ([#6400](https://github.com/sveltejs/svelte/pull/6400))\n",
 "new": "* Fix generic props relationship in SvelteComponentTyped ([#6400](https://github.com/sveltejs/svelte/pull/6400))\n* Fix slot props, parent state and fallback content not updating inside `<slot>` when an outro transition is aborted\n* Fix updating of slot props passed with a spread when the parent component has more than 31 values in its context\n"
}
~~~

**Result 39**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 40. bash

~~~
{
 "command": "cd /testbed; npx mocha 2>&1 | grep -v \"✓\" > /tmp/out; grep -n \"passing\\|failing\" /tmp/out; sed -n '/failing/,$p' /tmp/out | grep -v \"^ *at \" | head -60; npm run test:unit 2>&1 | tail -8; npx agadoo internal/index.mjs; npx eslint src/compiler/compile/render_dom/Renderer.ts src/compiler/compile/render_dom/wrappers/Slot.ts src/runtime/internal/utils.ts; grep -n \"update_slot\\|\\.p(ctx\\|dirty\" test/runtime/samples/transition-js-slot-{6,8}*/_output/normal/{Nested,main}.js | cut -c1-260 | grep -v \"set_data\\|=> *$\" | tail -25; git stash -q -- src; npm run build >/dev/null 2>&1; npx mocha -g \"transition-js-slot-5\" 2>&1 | grep \"passing\\|failing\"; git stash pop; npm run build >/dev/null 2>&1; npx mocha -g \"transition-js-slot\" 2>&1 | grep \"passing\\|failing\"; git status --short",
 "timeout_s": 900
}
~~~

**Result 40**

~~~
exit code 0, 341.8s
1540:  4272 passing (2m)
1542:  2 failing
  2 failing

  1) custom-elements
       "before all" hook for "$$props":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md


  2) runtime (puppeteer)
       "before all" hook for "component-css-custom-properties ":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md




      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)





Success! internal/index.mjs is fully tree-shakeable
/usr/bin/grep: test/runtime/samples/transition-js-slot-8*/_output/normal/Nested.js: No such file or directory
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:5:const get_default_slot_spread_changes$ = dirty => dirty & /*obj*/ 4;
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:6:const get_default_slot_changes$ = dirty => ({ c: dirty & /*c*/ 2 });
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:31:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:33:				if (default_slot$.p && (!current || dirty & /*$$scope, c, obj*/ 14)) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:34:					update_slot$(default_slot$, default_slot_template$, ctx, /*$$scope*/ ctx[3], dirty, get_default_slot_changes$, get_default_slot_context$, !current || get_default_slot_sp
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:78:		p(ctx, [dirty]) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:81:					if_block$.p(ctx, dirty);
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/Nested.js:83:					if (dirty & /*visible*/ 1) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:136:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:245:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:247:			if (dirty[0] & /*visible*/ 1) nested$_changes$.visible = /*visible*/ ctx[0];
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:248:			if (dirty[0] & /*c*/ 2) nested$_changes$.c = /*c*/ ctx[1];
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:249:			if (dirty[0] & /*obj*/ 4) nested$_changes$.obj = /*obj*/ ctx[2];
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:251:			if (dirty[0] & /*v26, v25, v24, v23, v22, v21, v20, v19, v18, v17, v16, v15, v14, v13, v12, v11, v10, v9, v8, v7, v6, v5, v4, v3, v2, v1, v0, outer*/ 2147483640 | dirty[1]
test/runtime/samples/transition-js-slot-6-spread-overflow/_output/normal/main.js:252:				nested$_changes$.$$scope = { dirty, ctx };
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:4:const { SvelteComponent: SvelteComponent$, add_render_callback: add_render_callback$, check_outros: check_outros$, create_bidirectional_transition: create_bidirectional_transi
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:28:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:30:				if (default_slot$.p && (!current || dirty[1] & /*$$scope*/ 4)) {
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:31:					update_slot$(default_slot$, default_slot_template$, ctx, /*$$scope*/ ctx[33], dirty, null, null, !current);
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:34:				if (default_slot_or_fallback$ && default_slot_or_fallback$.p && (!current || dirty[0] & /*v28, v27, v26, v25, v24, v23, v22, v21, v20, v19, v18, v17, v16, v15, v14, v13,
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:35:					default_slot_or_fallback$.p(ctx, current ? dirty : [-1, -1]);
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:180:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:270:		p(ctx, dirty) {
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:273:					if_block$.p(ctx, dirty);
test/runtime/samples/transition-js-slot-8-fallback-overflow/_output/normal/main.js:275:					if (dirty[0] & /*visible*/ 1) {
  4 passing (1s)
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   CHANGELOG.md
	modified:   package-lock.json
	modified:   package.json
	modified:   src/compiler/compile/render_dom/Renderer.ts
	modified:   src/compiler/compile/render_dom/wrappers/Slot.ts
	modified:   src/runtime/internal/utils.ts

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	test/runtime/samples/transition-js-slot-3/
	test/runtime/samples/transition-js-slot-4-overflow/
	test/runtime/samples/transition-js-slot-5-spread/
	test/runtime/samples/transition-js-slot-6-spread-overflow/
	test/runtime/samples/transition-js-slot-7-fallback/
	test/runtime/samples/transition-js-slot-8-fallback-overflow/
	test/runtime/samples/transition-js-slot-9-own-state/

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (f268fc819fda2c97660812ee6b4bb65707ce1a81)
  36 passing (4s)
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/Renderer.ts
 M src/compiler/compile/render_dom/wrappers/Slot.ts
 M src/runtime/internal/utils.ts
?? test/runtime/samples/transition-js-slot-3/
?? test/runtime/samples/transition-js-slot-4-overflow/
?? test/runtime/samples/transition-js-slot-5-spread/
?? test/runtime/samples/transition-js-slot-6-spread-overflow/
?? test/runtime/samples/transition-js-slot-7-fallback/
?? test/runtime/samples/transition-js-slot-8-fallback-overflow/
?? test/runtime/samples/transition-js-slot-9-own-state/

~~~

**Assistant**

~~~
Slot props now update correctly when content is shown again while its outro is still running. All my new tests pass, and so does the existing suite. The two exceptions are the browser-based groups (`custom-elements` and `runtime (puppeteer)`), which can't start here because Chrome is missing a system library.

I couldn't open the REPL without network access, so I rebuilt the scenario from the issue's description.

**Cause:** content that is animating out isn't updated. #6042 made the slot update again when the outro is aborted, but only with the changes from that last update. Anything that changed earlier in the outro was lost.

**Fix:** when an outro is aborted, everything the slot depends on is now treated as changed, so it catches up in one go. The changes are in `Slot.ts`, `Renderer.ts` and `src/runtime/internal/utils.ts`. The same rule covers:
- slot props, including spread ones
- parent values used inside the slot
- fallback content
- components with more than 31 values in their context, which Svelte tracks differently

**Also changed:**
- **Spread slot props:** with more than 31 values in the parent component, these didn't update even without a transition. That is fixed too.
- **Internal helper removed:** `update_slot_spread` is gone, as `update_slot` now does both jobs. It was only used by compiled output, so components already compiled with an older version need recompiling.
- **Changelog:** I added two entries.

**Tests:** I added seven samples, `transition-js-slot-3` to `transition-js-slot-9-own-state`. They also check that content stays untouched while it animates out, and that it is correct after a finished outro. The plain spread sample (`-5-spread`) already passed before the fix, so it only guards against regressions.

**Not covered:** from reading the code, ordinary props passed to a child component inside an element whose outro is aborted seem to have a similar gap. I left that alone because it is outside this issue.
~~~

Session completed.
