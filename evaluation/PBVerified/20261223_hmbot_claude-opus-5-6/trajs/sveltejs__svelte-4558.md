# sveltejs__svelte-4558

Local evaluation result: resolved.

Submitted patch SHA-256: `16fc0b999ebdd213ab5053a16f983be39ba8c9c44ec2896e2cd2e9b754bfac97`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; head -30 CHANGELOG.md; grep -n '"scripts"' -A25 package.json; cat src/compiler/compile/render_dom/wrappers/EachBlock.ts; ls test/runtime/samples | grep -i each
~~~

**Result 1**

~~~
exit code 0, 0.5s
ec3589e31 fix hydration of top-level content (#4550)
a66437b3c allow <svelte:self> to be part of a slot (#4532)
91d758e35 introduce $$restProps (#4489)
48721520b docs: fix self-closing <svelte:options> tag (#4524)
fd378f2d3 -> v3.19.2
 M package-lock.json
 M package.json
# Svelte changelog

## Unreleased

* Allow `<svelte:self>` to be used in a slot ([#2798](https://github.com/sveltejs/svelte/issues/2798))
* Expose object of unknown props in `$$restProps` ([#2930](https://github.com/sveltejs/svelte/issues/2930))
* Fix hydration of top-level content ([#4542](https://github.com/sveltejs/svelte/issues/4542))

## 3.19.2

* In `dev` mode, display a runtime warning when a component is passed an unexpected slot ([#1020](https://github.com/sveltejs/svelte/issues/1020), [#1447](https://github.com/sveltejs/svelte/issues/1447))
* In `vars` array, correctly indicate whether `module` variables are `mutated` or `reassigned` ([#3215](https://github.com/sveltejs/svelte/issues/3215))
* Fix spread props not updating in certain situations ([#3521](https://github.com/sveltejs/svelte/issues/3521), [#4480](https://github.com/sveltejs/svelte/issues/4480))
* Use the fallback content for slots if they are passed only whitespace ([#4092](https://github.com/sveltejs/svelte/issues/4092))
* Fix bitmask overflow for `{#if}` blocks ([#4263](https://github.com/sveltejs/svelte/issues/4263))
* In `dev` mode, check for unknown props even if the component has no writable props ([#4323](https://github.com/sveltejs/svelte/issues/4323))
* Exclude global variables from `$capture_state` ([#4463](https://github.com/sveltejs/svelte/issues/4463))
* Fix bitmask overflow for slots ([#4481](https://github.com/sveltejs/svelte/issues/4481))

## 3.19.1

* Do not treat modifications to `$$props` as updates to a store called `$props` ([#4368](https://github.com/sveltejs/svelte/issues/4368))
* Deconflict `value` parameter name used in contextual bindings ([#4445](https://github.com/sveltejs/svelte/issues/4445))
* Fix dev mode validation of `{#each}` blocks using strings ([#4450](https://github.com/sveltejs/svelte/issues/4450))

## 3.19.0

* Fix indirect bindings involving elements with spreads ([#3680](https://github.com/sveltejs/svelte/issues/3680))
* `$capture_state`/`$inject_state` now act on the component's entire state, rather than its props ([#3822](https://github.com/sveltejs/svelte/pull/3822))
* Warn when using `<Foo/>` and `Foo` is dynamic ([#4331](https://github.com/sveltejs/svelte/issues/4331))
25:  "scripts": {
26-    "test": "mocha --opts mocha.opts",
27-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
28-    "quicktest": "mocha --opts mocha.opts",
29-    "precoverage": "c8 mocha --opts mocha.coverage.opts",
30-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
31-    "codecov": "codecov",
32-    "precodecov": "npm run coverage",
33-    "build": "rollup -c && npm run tsd",
34-    "prepare": "npm run build",
35-    "dev": "rollup -cw",
36-    "pretest": "npm run build",
37-    "posttest": "agadoo internal/index.mjs",
38-    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
39-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
40-    "lint": "echo noop"
41-  },
42-  "repository": {
43-    "type": "git",
44-    "url": "https://github.com/sveltejs/svelte.git"
45-  },
46-  "keywords": [
47-    "UI",
48-    "framework",
49-    "templates",
50-    "templating"
import Renderer from '../Renderer';
import Block from '../Block';
import Wrapper from './shared/Wrapper';
import create_debugging_comment from './shared/create_debugging_comment';
import EachBlock from '../../nodes/EachBlock';
import FragmentWrapper from './Fragment';
import { b, x } from 'code-red';
import ElseBlock from '../../nodes/ElseBlock';
import { Identifier, Node } from 'estree';

export class ElseBlockWrapper extends Wrapper {
	node: ElseBlock;
	block: Block;
	fragment: FragmentWrapper;
	is_dynamic: boolean;

	var = null;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: ElseBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.block = block.child({
			comment: create_debugging_comment(node, this.renderer.component),
			name: this.renderer.component.get_unique_name(`create_else_block`),
			type: 'else'
		});

		this.fragment = new FragmentWrapper(
			renderer,
			this.block,
			this.node.children,
			parent,
			strip_whitespace,
			next_sibling
		);

		this.is_dynamic = this.block.dependencies.size > 0;
	}
}

export default class EachBlockWrapper extends Wrapper {
	block: Block;
	node: EachBlock;
	fragment: FragmentWrapper;
	else?: ElseBlockWrapper;
	vars: {
		create_each_block: Identifier;
		each_block_value: Identifier;
		get_each_context: Identifier;
		iterations: Identifier;
		fixed_length: number;
		data_length: string;
		view_length: string;
	}

	context_props: Array<Node | Node[]>;
	index_name: Identifier;

	var: Identifier = { type: 'Identifier', name: 'each' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: EachBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();
		this.not_static_content();

		const { dependencies } = node.expression;
		block.add_dependencies(dependencies);

		this.node.contexts.forEach(context => {
			renderer.add_to_context(context.key.name, true);
		});

		this.block = block.child({
			comment: create_debugging_comment(this.node, this.renderer.component),
			name: renderer.component.get_unique_name('create_each_block'),
			type: 'each',
			// @ts-ignore todo: probably error
			key: node.key as string,

			bindings: new Map(block.bindings)
		});

		// TODO this seems messy
		this.block.has_animation = this.node.has_animation;

		this.index_name = this.node.index
			? { type: 'Identifier', name: this.node
...[8346 characters omitted]...
e}, #i);
				let key = ${get_key}(child_ctx);
				${lookup}.set(key, ${iterations}[#i] = ${create_each_block}(key, child_ctx));
			}
		`);

		block.chunks.create.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].c();
			}
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.chunks.claim.push(b`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					${iterations}[#i].l(${parent_nodes});
				}
			`);
		}

		block.chunks.mount.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
			}
		`);

		const dynamic = this.block.has_update_method;

		const destroy = this.node.has_animation
			? (this.block.has_outros
				? `@fix_and_outro_and_destroy_block`
				: `@fix_and_destroy_block`)
			: this.block.has_outros
				? `@outro_and_destroy_block`
				: `@destroy_block`;

		const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
			all_dependencies.add(dependency);
		});

		if (all_dependencies.size) {
			block.chunks.update.push(b`
				if (${block.renderer.dirty(Array.from(all_dependencies))}) {
					const ${this.vars.each_block_value} = ${snippet};
					${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}

					${this.block.has_outros && b`@group_outros();`}
					${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
					${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
					${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
					${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
					${this.block.has_outros && b`@check_outros();`}
				}
			`);
		}

		if (this.block.has_outros) {
			block.chunks.outro.push(b`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					@transition_out(${iterations}[#i]);
				}
			`);
		}

		block.chunks.destroy.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].d(${parent_node ? null : 'detaching'});
			}
		`);
	}

	render_unkeyed({
		block,
		parent_nodes,
		snippet,
		initial_anchor_node,
		initial_mount_node,
		update_anchor_node,
		update_mount_node
	}: {
		block: Block;
		parent_nodes: Identifier;
		snippet: Node;
		initial_anchor_node: Identifier;
		initial_mount_node: Identifier;
		update_anchor_node: Identifier;
		update_mount_node: Identifier;
	}) {
		const {
			create_each_block,
			iterations,
			fixed_length,
			data_length,
			view_length
		} = this.vars;

		block.chunks.init.push(b`
			let ${iterations} = [];

			for (let #i = 0; #i < ${data_length}; #i += 1) {
				${iterations}[#i] = ${create_each_block}(${this.vars.get_each_context}(#ctx, ${this.vars.each_block_value}, #i));
			}
		`);

		block.chunks.create.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].c();
			}
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.chunks.claim.push(b`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					${iterations}[#i].l(${parent_nodes});
				}
			`);
		}

		block.chunks.mount.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
			}
		`);

		const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
			all_dependencies.add(dependency);
		});

		if (all_dependencies.size) {
			const has_transitions = !!(this.block.has_intro_method || this.block.has_outro_method);

			const for_loop_body = this.block.has_update_method
				? b`
					if (${iterations}[#i]) {
						${iterations}[#i].p(child_ctx, #dirty);
						${has_transitions && b`@transition_in(${this.vars.iterations}[#i], 1);`}
					} else {
						${iterations}[#i] = ${create_each_block}(child_ctx);
						${iterations}[#i].c();
						${has_transitions && b`@transition_in(${this.vars.iterations}[#i], 1);`}
						${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
					}
				`
				: has_transitions
					? b`
						if (${iterations}[#i]) {
							@transition_in(${this.vars.iterations}[#i], 1);
						} else {
							${iterations}[#i] = ${create_each_block}(child_ctx);
							${iterations}[#i].c();
							@transition_in(${this.vars.iterations}[#i], 1);
							${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
						}
					`
					: b`
						if (!${iterations}[#i]) {
							${iterations}[#i] = ${create_each_block}(child_ctx);
							${iterations}[#i].c();
							${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
						}
					`;

			const start = this.block.has_update_method ? 0 : `#old_length`;

			let remove_old_blocks;

			if (this.block.has_outros) {
				const out = block.get_unique_name('out');

				block.chunks.init.push(b`
					const ${out} = i => @transition_out(${iterations}[i], 1, 1, () => {
						${iterations}[i] = null;
					});
				`);
				remove_old_blocks = b`
					@group_outros();
					for (#i = ${data_length}; #i < ${view_length}; #i += 1) {
						${out}(#i);
					}
					@check_outros();
				`;
			} else {
				remove_old_blocks = b`
					for (${this.block.has_update_method ? null : x`#i = ${data_length}`}; #i < ${this.block.has_update_method ? view_length : '#old_length'}; #i += 1) {
						${iterations}[#i].d(1);
					}
					${!fixed_length && b`${view_length} = ${data_length};`}
				`;
			}

			// We declare `i` as block scoped here, as the `remove_old_blocks` code
			// may rely on continuing where this iteration stopped.
			const update = b`
				${!this.block.has_update_method && b`const #old_length = ${this.vars.each_block_value}.length;`}
				${this.vars.each_block_value} = ${snippet};
				${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}

				let #i;
				for (#i = ${start}; #i < ${data_length}; #i += 1) {
					const child_ctx = ${this.vars.get_each_context}(#ctx, ${this.vars.each_block_value}, #i);

					${for_loop_body}
				}

				${remove_old_blocks}
			`;

			block.chunks.update.push(b`
				if (${block.renderer.dirty(Array.from(all_dependencies))}) {
					${update}
				}
			`);
		}

		if (this.block.has_outros) {
			block.chunks.outro.push(b`
				${iterations} = ${iterations}.filter(@_Boolean);
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					@transition_out(${iterations}[#i]);
				}
			`);
		}

		block.chunks.destroy.push(b`@destroy_each(${iterations}, detaching);`);
	}
}
action-custom-event-handler-in-each
action-custom-event-handler-in-each-destructured
await-in-each
binding-input-checkbox-group-outside-each
binding-input-checkbox-with-event-in-each
binding-select-in-each-block
binding-this-component-each-block
binding-this-component-each-block-value
binding-this-each-block-property
binding-this-each-block-property-component
class-in-each
component-binding-each
component-binding-each-nested
component-binding-each-object
component-events-each
component-slot-each-block
component-yield-multiple-in-each
dev-warning-each-block-no-sets-maps
dev-warning-each-block-require-arraylike
dev-warning-missing-data-each
each-block
each-block-after-let
each-block-array-literal
each-block-component-no-props
each-block-containing-component-in-if
each-block-containing-if
each-block-deconflict-name-context
each-block-destructured-array
each-block-destructured-array-sparse
each-block-destructured-object
each-block-destructured-object-binding
each-block-destructured-object-reserved-key
each-block-destructured-object-rest
each-block-dynamic-else-static
each-block-else
each-block-else-in-if
each-block-else-mount-or-intro
each-block-else-starts-empty
each-block-empty-outro
each-block-function
each-block-in-if-block
each-block-index-only
each-block-indexed
each-block-keyed
each-block-keyed-dynamic
each-block-keyed-dynamic-2
each-block-keyed-empty
each-block-keyed-html
each-block-keyed-html-b
each-block-keyed-iife
each-block-keyed-index-in-event-handler
each-block-keyed-nested
each-block-keyed-non-prop
each-block-keyed-object-identity
each-block-keyed-random-permute
each-block-keyed-recursive
each-block-keyed-shift
each-block-keyed-siblings
each-block-keyed-static
each-block-keyed-unshift
each-block-random-permute
each-block-recursive-with-function-condition
each-block-scope-shadow
each-block-scope-shadow-self
each-block-static
each-block-string
each-block-text-node
each-blocks-expression
each-blocks-nested
each-blocks-nested-b
event-handler-each
event-handler-each-context
event-handler-each-context-invalidation
event-handler-each-deconflicted
event-handler-each-this
globals-shadowed-by-each-binding
if-block-else-in-each
if-in-keyed-each
keyed-each-dev-unique
nested-transition-detach-each
spread-each-component
spread-each-element
store-auto-subscribe-in-each
store-each-binding
store-each-binding-destructuring
svg-each-block-anchor
svg-each-block-namespace
transition-js-aborted-outro-in-each
transition-js-each-block-intro
transition-js-each-block-intro-outro
transition-js-each-block-keyed-intro
transition-js-each-block-keyed-intro-outro
transition-js-each-block-keyed-outro
transition-js-each-block-outro
transition-js-each-keyed-unchanged
transition-js-each-unchanged
transition-js-if-block-in-each-block-bidi
transition-js-if-block-in-each-block-bidi-2
transition-js-if-block-in-each-block-bidi-3
transition-js-local-nested-each
transition-js-local-nested-each-keyed
transition-js-nested-each
transition-js-nested-each-delete
transition-js-nested-each-keyed
transition-js-nested-each-keyed-2
whitespace-each-block

~~~

#### 2. bash

~~~
cd /testbed; cat src/runtime/internal/keyed_each.ts; for d in test/runtime/samples/each-block-else*; do echo "== $d"; tail -n +1 $d/*; done; git log --oneline -8 -- src/compiler/compile/render_dom/wrappers/EachBlock.ts; grep -rln "each_1_else\|else_block" test/js/samples
~~~

**Result 2**

~~~
exit code 0, 0.4s
import { transition_in, transition_out } from './transitions';

export function destroy_block(block, lookup) {
	block.d(1);
	lookup.delete(block.key);
}

export function outro_and_destroy_block(block, lookup) {
	transition_out(block, 1, 1, () => {
		lookup.delete(block.key);
	});
}

export function fix_and_destroy_block(block, lookup) {
	block.f();
	destroy_block(block, lookup);
}

export function fix_and_outro_and_destroy_block(block, lookup) {
	block.f();
	outro_and_destroy_block(block, lookup);
}

export function update_keyed_each(old_blocks, dirty, get_key, dynamic, ctx, list, lookup, node, destroy, create_each_block, next, get_context) {
	let o = old_blocks.length;
	let n = list.length;

	let i = o;
	const old_indexes = {};
	while (i--) old_indexes[old_blocks[i].key] = i;

	const new_blocks = [];
	const new_lookup = new Map();
	const deltas = new Map();

	i = n;
	while (i--) {
		const child_ctx = get_context(ctx, list, i);
		const key = get_key(child_ctx);
		let block = lookup.get(key);

		if (!block) {
			block = create_each_block(key, child_ctx);
			block.c();
		} else if (dynamic) {
			block.p(child_ctx, dirty);
		}

		new_lookup.set(key, new_blocks[i] = block);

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
		}

		else if (!new_lookup.has(old_key)) {
			// remove old block
			destroy(old_block, lookup);
			o--;
		}

		else if (!lookup.has(new_key) || will_move.has(new_key)) {
			insert(new_block);
		}

		else if (did_move.has(old_key)) {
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
			throw new Error(`Cannot have duplicate keys in a keyed each`);
		}
		keys.add(key);
	}
}
== test/runtime/samples/each-block-else
==> test/runtime/samples/each-block-else/_config.js <==
export default {
	props: {
		animals: ['alpaca', 'baboon', 'capybara'],
		foo: 'something else'
	},

	html: `
		before
		<p>alpaca</p>
		<p>baboon</p>
		<p>capybara</p>
		after
	`,

	test({ assert, component, target }) {
		component.animals = [];
		assert.htmlEqual(target.innerHTML, `
			before
			<p>no animals, but rather something else</p>
			after
		`);

		component.foo = 'something other';
		assert.htmlEqual(target.innerHTML, `
			before
			<p>no animals, but rather something other</p>
			after
		`);

		component.animals = ['wombat'];
		assert.htmlEqual(target.innerHTML, `
			before
			<p>wombat</p>
			after
		`);
	}
};

==> test/runtime/samples/each-block-else/main.svelte <==
<script>
	export let animals;
	export let foo;
</script>

before
{#each animals as animal}
	<p>{animal}</p>
{:else}
	<p>no animals, but rather {foo}</p>
{/each}
after
== test/runtime/samples/each-block-else-in-if
==> test/runtime/samples/each-block-else-in-if/_config.js <==
export default {
	html: `
		<p>nothing</p>
		<p>after</p>
	`,

	test({ assert, component, target }) {
		component.visible = false;
		assert.htmlEqual(target.innerHTML, ``);

		component.visible = true;
		assert.htmlEqual(target.innerHTML, `
			<p>nothing</p>
			<p>after</p>
		`);
	}
};

==> test/runtime/samples/each-block-else-in-if/main.svelte <==
<script>
	export let visible = true;
	const empty = [];
</script>

{#if visible}
	{#each empty as item}
		<p>{item}</p>
	{:else}
		<p>nothing</p>
	{/each}

	<p>after</p>
{/if}== test/runtime/samples/each-block-else-mount-or-intro
==> test/runtime/samples/each-block-else-mount-or-intro/Widget.svelte <==
Foo

==> test/runtime/samples/each-block-else-mount-or-intro/_config.js <==
export default {
	props: { items: [] },
	html: `No items.`,
};

==> test/runtime/samples/each-block-else-mount-or-intro/main.svelte <==
<script>
	export let items;

	import Widget from './Widget.svelte';
</script>

{#each items as item}
	<Widget {item}/>
{:else}
	No items.
{/each}
== test/runtime/samples/each-block-else-starts-empty
==> test/runtime/samples/each-block-else-starts-empty/_config.js <==
export default {
	props: {
		animals: [],
		foo: 'something else'
	},

	html: `
		before
		<p>no animals, but rather something else</p>
		after
	`,

	test({ assert, component, target }) {
		component.animals = ['wombat'];
		assert.htmlEqual(target.innerHTML, `
			before
			<p>wombat</p>
			after
		`);
	}
};

==> test/runtime/samples/each-block-else-starts-empty/main.svelte <==
<script>
	export let animals;
	export let foo;
</script>

before
{#each animals as animal}
	<p>{animal}</p>
{:else}
	<p>no animals, but rather {foo}</p>
{/each}
after
3fbafe33c implement Dev mode validation of {#each} block argument (#4419)
6250046c0 perform dirty check before updating keyed each blocks (#4413)
1a343b165 disallow duplicate each keys in dev mode (#4303)
7c3e34c00 fix hydrating each else (#4253)
cd21acfb3 Bitmask-based change tracking (#3945)
2b2f40d32 use textContent instead of innerHtml, preventing XSS
e14197d94 remove component locator
b9f14846b Structured code generation (#3539)
test/js/samples/if-block-no-update/expected.js

~~~

#### 3. view

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "start": 84,
 "end": 460
}
~~~

**Result 3**

~~~
/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts, lines 84-460 of 609
84				renderer.add_to_context(context.key.name, true);
85			});
86
87			this.block = block.child({
88				comment: create_debugging_comment(this.node, this.renderer.component),
89				name: renderer.component.get_unique_name('create_each_block'),
90				type: 'each',
91				// @ts-ignore todo: probably error
92				key: node.key as string,
93
94				bindings: new Map(block.bindings)
95			});
96
97			// TODO this seems messy
98			this.block.has_animation = this.node.has_animation;
99
100			this.index_name = this.node.index
101				? { type: 'Identifier', name: this.node.index }
102				: renderer.component.get_unique_name(`${this.node.context}_index`);
103
104			const fixed_length =
105				node.expression.node.type === 'ArrayExpression' &&
106				node.expression.node.elements.every(element => element.type !== 'SpreadElement')
107					? node.expression.node.elements.length
108					: null;
109
110			// hack the sourcemap, so that if data is missing the bug
111			// is easy to find
112			let c = this.node.start + 2;
113			while (renderer.component.source[c] !== 'e') c += 1;
114			const start = renderer.component.locate(c);
115			const end = { line: start.line, column: start.column + 4 };
116			const length = {
117				type: 'Identifier',
118				name: 'length',
119				loc: { start, end }
120			};
121
122			const each_block_value = renderer.component.get_unique_name(`${this.var.name}_value`);
123			const iterations = block.get_unique_name(`${this.var.name}_blocks`);
124
125			renderer.add_to_context(each_block_value.name, true);
126			renderer.add_to_context(this.index_name.name, true);
127
128			this.vars = {
129				create_each_block: this.block.name,
130				each_block_value,
131				get_each_context: renderer.component.get_unique_name(`get_${this.var.name}_context`),
132				iterations,
133
134				// optimisation for array literal
135				fixed_length,
136				data_length: fixed_length === null ? x`${each_block_value}.${length}` : fixed_length,
137				view_length: fixed_length === null ? x`${iterations}.length` : fixed_length
138			};
139
140			const store =
141				node.expression.node.type === 'Identifier' &&
142				node.expression.node.name[0] === '$'
143					? node.expression.node.name.slice(1)
144					: null;
145
146			node.contexts.forEach(prop => {
147				this.block.bindings.set(prop.key.name, {
148					object: this.vars.each_block_value,
149					property: this.index_name,
150					modifier: prop.modifier,
151					snippet: prop.modifier(x`${this.vars.each_block_value}[${this.index_name}]` as Node),
152					store,
153					tail: prop.modifier(x`[${this.index_name}]` as Node)
154				});
155			});
156
157			if (this.node.index) {
158				this.block.get_unique_name(this.node.index); // this prevents name collisions (#1254)
159			}
160
161			renderer.blocks.push(this.block);
162
163			this.fragment = new FragmentWrapper(renderer, this.block, node.children, this, strip_whitespace, next_sibling);
164
165			if (this.node.else) {
166				this.else = new ElseBlockWrapper(
167					renderer,
168					block,
169					this,
170					this.node.else,
171					strip_whitespace,
172					next_sibling
173				);
174
175				renderer.blocks.push(this.else.block);
176
177				if (this.else.is_dynamic) {
178					this.block.add_dependencies(this.else.block.dependencies);
179				}
180			}
181
182			block.add_dependencies(this.block.dependencies);
183
184			if (this.block.has_outros || (this.else && this.else.block.has_outros)) {
185				block.add_outro();
186			}
187		}
188
189		render(block: Block, parent_node: Identifier, parent_nodes: Identifier) {
190			if (this.fragment.nodes.length === 0) return;
191
192			const { renderer } = this;
193			const { component } = renderer;
194
195			const needs_anchor = this.next
196				? !this.next.is_dom_node() :
197				!parent_node || !this.parent.is_dom_node();
198
199			this.context_props = this.node.contexts.map(prop => b`child_ctx[${renderer.context_lookup.get(prop.key.name).index}] = ${prop.modifier(x`list[i]`)};`);
200
201			if (this.node.has_binding) this.context_props.push(b`child_ctx[${renderer.context_lookup.get(this.vars.each_block_value.name).index}] = list;`);
202			if (this.node.has_binding || this.node.index) this.context_props.push(b`child_ctx[${renderer.context_lookup.get(this.index_name.name).index}] = i;`);
203
204			const snippet = this.node.expression.manipulate(block);
205
206			block.chunks.init.push(b`let ${this.vars.each_block_value} = ${snippet};`);
207			if (this.renderer.options.dev) {
208				block.chunks.init.push(b`@validate_each_argument(${this.vars.each_block_value});`);
209			}
210
211			// TODO which is better — Object.create(array) or array.slice()?
212			renderer.blocks.push(b`
213				function ${this.vars.get_each_context}(#ctx, list, i) {
214					const child_ctx = #ctx.slice();
215					${this.context_props}
216					return child_ctx;
217				}
218			`);
219
220			const initial_anchor_node: Identifier = { type: 'Identifier', name: parent_node ? 'null' : 'anchor' };
221			const initial_mount_node: Identifier = parent_node || { type: 'Identifier', name: '#target' };
222			const update_anchor_node = needs_anchor
223				? block.get_unique_name(`${this.var.name}_anchor`)
224				: (this.next && this.next.var) || { type: 'Identifier', name: 'null' };
225			const update_mount_node: Identifier = this.get_update_mount_node((update_anchor_node as Identifier));
226
227			const args = {
228				block,
229				parent_node,
230				parent_nodes,
231				snippet,
232				initial_anchor_node,
233				initial_mount_node,
234				update_anchor_node,
235				update_mount_node
236			};
237
238			if (this.node.key) {
239				this.render_keyed(args);
240			} else {
241				this.render_unkeyed(args);
242			}
243
244			if (this.block.has_intro_method || this.block.has_outro_method) {
245				block.chunks.intro.push(b`
246					for (let #i = 0; #i < ${this.vars.data_length}; #i += 1) {
247						@transition_in(${this.vars.iterations}[#i]);
248					}
249				`);
250			}
251
252			if (needs_anchor) {
253				block.add_element(
254					update_anchor_node as Identifier,
255					x`@empty()`,
256					parent_nodes && x`@empty()`,
257					parent_node
258				);
259			}
260
261			if (this.else) {
262				const each_block_else = component.get_unique_name(`${this.var.name}_else`);
263
264				block.chunks.init.push(b`let ${each_block_else} = null;`);
265
266				// TODO neaten this up... will end up with an empty line in the block
267				block.chunks.init.push(b`
268					if (!${this.vars.data_length}) {
269						${each_block_else} = ${this.else.block.name}(#ctx);
270					}
271				`);
272
273				block.chunks.create.push(b`
274					if (${each_block_else}) {
275						${each_block_else}.c();
276					}
277				`);
278
279				if (this.renderer.options.hydratable) {
280					block.chunks.claim.push(b`
281						if (${each_block_else}) {
282							${each_block_else}.l(${parent_nodes});
283						}
284					`);
285				}
286
287				block.chunks.mount.push(b`
288					if (${each_block_else}) {
289						${each_block_else}.m(${initial_mount_node}, ${initial_anchor_node});
290					}
291				`);
292
293				if (this.else.block.has_update_method) {
294					block.chunks.update.push(b`
295						if (!${this.vars.data_length} && ${each_block_else}) {
296							${each_block_else}.p(#ctx, #dirty);
297						} else if (!${this.vars.data_length}) {
298							${each_block_else} = ${this.else.block.name}(#ctx);
299							${each_block_else}.c();
300							${each_block_else}.m(${update_mount_node}, ${update_anchor_node});
301						} else if (${each_block_else}) {
302							${each_block_else}.d(1);
303							${each_block_else} = null;
304						}
305					`);
306				} else {
307					block.chunks.update.push(b`
308						if (${this.vars.data_length}) {
309							if (${each_block_else}) {
310								${each_block_else}.d(1);
311								${each_block_else} = null;
312							}
313						} else if (!${each_block_else}) {
314							${each_block_else} = ${this.else.block.name}(#ctx);
315							${each_block_else}.c();
316							${each_block_else}.m(${update_mount_node}, ${update_anchor_node});
317						}
318					`);
319				}
320
321				block.chunks.destroy.push(b`
322					if (${each_block_else}) ${each_block_else}.d(${parent_node ? '' : 'detaching'});
323				`);
324			}
325
326			this.fragment.render(this.block, null, x`#nodes` as Identifier);
327
328			if (this.else) {
329				this.else.fragment.render(this.else.block, null, x`#nodes` as Identifier);
330			}
331		}
332
333		render_keyed({
334			block,
335			parent_node,
336			parent_nodes,
337			snippet,
338			initial_anchor_node,
339			initial_mount_node,
340			update_anchor_node,
341			update_mount_node
342		}: {
343			block: Block;
344			parent_node: Identifier;
345			parent_nodes: Identifier;
346			snippet: Node;
347			initial_anchor_node: Identifier;
348			initial_mount_node: Identifier;
349			update_anchor_node: Identifier;
350			update_mount_node: Identifier;
351		}) {
352			const {
353				create_each_block,
354				iterations,
355				data_length,
356				view_length
357			} = this.vars;
358
359			const get_key = block.get_unique_name('get_key');
360			const lookup = block.get_unique_name(`${this.var.name}_lookup`);
361
362			block.add_variable(iterations, x`[]`);
363			block.add_variable(lookup, x`new @_Map()`);
364
365			if (this.fragment.nodes[0].is_dom_node()) {
366				this.block.first = this.fragment.nodes[0].var;
367			} else {
368				this.block.first = this.block.get_unique_name('first');
369				this.block.add_element(
370					this.block.first,
371					x`@empty()`,
372					parent_nodes && x`@empty()`,
373					null
374				);
375			}
376
377			block.chunks.init.push(b`
378				const ${get_key} = #ctx => ${this.node.key.manipulate(block)};
379
380				${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
381				for (let #i = 0; #i < ${data_length}; #i += 1) {
382					let child_ctx = ${this.vars.get_each_context}(#ctx, ${this.vars.each_block_value}, #i);
383					let key = ${get_key}(child_ctx);
384					${lookup}.set(key, ${iterations}[#i] = ${create_each_block}(key, child_ctx));
385				}
386			`);
387
388			block.chunks.create.push(b`
389				for (let #i = 0; #i < ${view_length}; #i += 1) {
390					${iterations}[#i].c();
391				}
392			`);
393
394			if (parent_nodes && this.renderer.options.hydratable) {
395				block.chunks.claim.push(b`
396					for (let #i = 0; #i < ${view_length}; #i += 1) {
397						${iterations}[#i].l(${parent_nodes});
398					}
399				`);
400			}
401
402			block.chunks.mount.push(b`
403				for (let #i = 0; #i < ${view_length}; #i += 1) {
404					${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
405				}
406			`);
407
408			const dynamic = this.block.has_update_method;
409
410			const destroy = this.node.has_animation
411				? (this.block.has_outros
412					? `@fix_and_outro_and_destroy_block`
413					: `@fix_and_destroy_block`)
414				: this.block.has_outros
415					? `@outro_and_destroy_block`
416					: `@destroy_block`;
417
418			const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
419			this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
420				all_dependencies.add(dependency);
421			});
422
423			if (all_dependencies.size) {
424				block.chunks.update.push(b`
425					if (${block.renderer.dirty(Array.from(all_dependencies))}) {
426						const ${this.vars.each_block_value} = ${snippet};
427						${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}
428
429						${this.block.has_outros && b`@group_outros();`}
430						${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
431						${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
432						${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
433						${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
434						${this.block.has_outros && b`@check_outros();`}
435					}
436				`);
437			}
438
439			if (this.block.has_outros) {
440				block.chunks.outro.push(b`
441					for (let #i = 0; #i < ${view_length}; #i += 1) {
442						@transition_out(${iterations}[#i]);
443					}
444				`);
445			}
446
447			block.chunks.destroy.push(b`
448				for (let #i = 0; #i < ${view_length}; #i += 1) {
449					${iterations}[#i].d(${parent_node ? null : 'detaching'});
450				}
451			`);
452		}
453
454		render_unkeyed({
455			block,
456			parent_nodes,
457			snippet,
458			initial_anchor_node,
459			initial_mount_node,
460			update_anchor_node,
~~~

#### 4. bash

~~~
cd /testbed; git diff | head -40; git log --stat -3 -- src/compiler/compile/render_dom/wrappers/EachBlock.ts | head -80; ls test/js/samples | grep -i each; cat mocha.opts; grep -n "skip_if_ssr\|hydrat\|dev" test/runtime/index.js | head -40; ls test/hydration/samples | grep each; cat test/runtime/samples/each-block-empty-outro/* test/runtime/samples/transition-js-each-block-keyed-outro/*
~~~

**Result 4**

~~~
exit code 0, 0.5s
diff --git a/package-lock.json b/package-lock.json
index 014348f37..46701c980 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -1,8 +1,5048 @@
 {
   "name": "svelte",
   "version": "3.19.2",
-  "lockfileVersion": 1,
+  "lockfileVersion": 2,
   "requires": true,
+  "packages": {
+    "": {
+      "name": "svelte",
+      "version": "3.19.2",
+      "license": "MIT",
+      "devDependencies": {
+        "@rollup/plugin-commonjs": "^11.0.0",
+        "@rollup/plugin-json": "^4.0.1",
+        "@rollup/plugin-node-resolve": "^6.0.0",
+        "@rollup/plugin-replace": "^2.3.0",
+        "@rollup/plugin-sucrase": "^3.0.0",
+        "@rollup/plugin-typescript": "^2.0.1",
+        "@rollup/plugin-virtual": "^2.0.0",
+        "@types/mocha": "^5.2.7",
+        "@types/node": "^8.10.53",
+        "@typescript-eslint/eslint-plugin": "^1.13.0",
+        "@typescript-eslint/parser": "^2.1.0",
+        "acorn": "^7.1.0",
+        "agadoo": "^1.1.0",
+        "c8": "^5.0.1",
+        "code-red": "0.1.1",
+        "codecov": "^3.5.0",
+        "css-tree": "1.0.0-alpha22",
+        "eslint": "^6.3.0",
+        "eslint-plugin-import": "^2.18.2",
+        "eslint-plugin-svelte3": "^2.7.3",
+        "estree-walker": "^1.0.0",
+        "is-reference": "^1.1.4",
+        "jsdom": "^15.1.1",
commit 3fbafe33c21184d090710d35a44aabf84744dc50
Author: [author removed]
Date:   Tue Feb 18 01:49:40 2020 -0800

    implement Dev mode validation of {#each} block argument (#4419)

 src/compiler/compile/render_dom/wrappers/EachBlock.ts | 5 +++++
 1 file changed, 5 insertions(+)

commit 6250046c052eb360e51b272c55870cff71f41a70
Author: [author removed]
Date:   Sun Feb 16 00:57:34 2020 +0800

    perform dirty check before updating keyed each blocks (#4413)

 .../compile/render_dom/wrappers/EachBlock.ts       | 27 ++++++++++++++--------
 1 file changed, 18 insertions(+), 9 deletions(-)

commit 1a343b165c577429e968cea48607cccabf714b9b
Author: [author removed]
Date:   Wed Jan 22 11:05:31 2020 -0500

    disallow duplicate each keys in dev mode (#4303)

 src/compiler/compile/render_dom/wrappers/EachBlock.ts | 2 ++
 1 file changed, 2 insertions(+)
each-block-array-literal
each-block-changed-check
each-block-keyed
each-block-keyed-animated
test/test.js52:	function runTest(dir, hydrate) {
58:		if (hydrate && config.skip_if_hydrate) return;
64:		(config.skip ? it.skip : solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
79:			compileOptions.hydratable = hydrate;
95:				const dir  = `${cwd}/_output/${hydrate ? 'hydratable' : 'normal'}`;
164:						hydrate,
255:			dev: true
285:	it("fails if options.target is missing in dev mode", async () => {
293:	it("fails if options.hydrate is true but the component is non-hydratable", async () => {
299:				hydrate: true
301:		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);
each-block
each-block-arg-clash
each-else
<script>
	export let thing;
</script>

<p>{thing}</p>export default {
	props: {
		visible: true,
		empty: []
	},

	html: `
		<div>
			<p>text</p>
		</div>
	`,

	test({ assert, component, target }) {
		component.visible = false;

		assert.htmlEqual(target.innerHTML, ``);
	}
};<script>
	export let visible;
	export let empty;

	import Thing from './Thing.svelte';
</script>

{#if visible}
	<div>
		{#each empty as thing}
			<Thing {thing}/>
		{/each}

		<p>text</p>
	</div>
{/if}export default {
	props: {
		things: [
			{ name: 'a' },
			{ name: 'b' },
			{ name: 'c' }
		]
	},

	test({ assert, component, target, window, raf }) {
		const divs = target.querySelectorAll( 'div' );

		component.things = [
			{ name: 'a' },
			{ name: 'c' }
		];

		const divs2 = target.querySelectorAll( 'div' );
		assert.strictEqual( divs[0], divs2[0] );
		assert.strictEqual( divs[1], divs2[1] );
		assert.strictEqual( divs[2], divs2[2] );

		raf.tick( 50 );
		assert.equal( divs[0].foo, undefined );
		assert.equal( divs[1].foo, 0.5 );
		assert.equal( divs[2].foo, undefined );
	}
};<script>
	export let things;

	function foo(node, params) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

{#each things as thing (thing.name)}
	<div out:foo>{thing.name}</div>
{/each}
~~~

**Solver note**

~~~
The keyed update's `const each_value` inside `if (dirty)` shadows the outer variable, so the `{:else}` branch always sees the initial array. I'm writing the tests first.


~~~

#### 5. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else/main.svelte",
 "content": "<script>\n\texport let animals;\n\texport let foo;\n</script>\n\nbefore\n{#each animals as animal (animal)}\n\t<p>{animal}</p>\n{:else}\n\t<p>no animals, but rather {foo}</p>\n{/each}\nafter\n"
}
~~~

**Result 5**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else/_config.js",
 "content": "export default {\n\tprops: {\n\t\tanimals: ['alpaca', 'baboon', 'capybara'],\n\t\tfoo: 'something else'\n\t},\n\n\thtml: `\n\t\tbefore\n\t\t<p>alpaca</p>\n\t\t<p>baboon</p>\n\t\t<p>capybara</p>\n\t\tafter\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.animals = [];\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>no animals, but rather something else</p>\n\t\t\tafter\n\t\t`);\n\n\t\tcomponent.foo = 'something other';\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>no animals, but rather something other</p>\n\t\t\tafter\n\t\t`);\n\n\t\tcomponent.animals = ['wombat'];\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>wombat</p>\n\t\t\tafter\n\t\t`);\n\n\t\tcomponent.foo = 'something else again';\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>wombat</p>\n\t\t\tafter\n\t\t`);\n\n\t\tcomponent.animals = [];\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>no animals, but rather something else again</p>\n\t\t\tafter\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else-starts-empty/main.svelte",
 "content": "<script>\n\texport let animals;\n\texport let foo;\n</script>\n\nbefore\n{#each animals as animal (animal)}\n\t<p>{animal}</p>\n{:else}\n\t<p>no animals, but rather {foo}</p>\n{/each}\nafter\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else-starts-empty/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else-starts-empty/_config.js",
 "content": "export default {\n\tprops: {\n\t\tanimals: [],\n\t\tfoo: 'something else'\n\t},\n\n\thtml: `\n\t\tbefore\n\t\t<p>no animals, but rather something else</p>\n\t\tafter\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.animals = ['wombat'];\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>wombat</p>\n\t\t\tafter\n\t\t`);\n\n\t\tcomponent.animals = [];\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>no animals, but rather something else</p>\n\t\t\tafter\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else-starts-empty/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else-static/Widget.svelte",
 "content": "<script>\n\texport let name;\n</script>\n\n<i>{name}</i>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else-static/Widget.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else-static/main.svelte",
 "content": "<script>\n\timport Widget from './Widget.svelte';\n\n\texport let a;\n\texport let b;\n\texport let groups;\n</script>\n\n<button on:click=\"{() => a = a.length ? [] : [{ id: 1 }]}\">a</button>\n<button on:click=\"{() => b = b.length ? [] : [{ id: 1 }]}\">b</button>\n\n<div>\n\t{#each a as item (item.id)}\n\t\t<p>{item.id}</p>\n\t{:else}\n\t\t<p>a is empty</p>\n\t{/each}\n</div>\n\n{#each b as item (item.id)}\n\t<Widget name={item.id}/>\n{:else}\n\t<p>b is empty</p>\n{/each}\n\n{#each groups as group (group.id)}\n\t{#each group.items as item (item)}\n\t\t<p>{item}</p>\n\t{:else}\n\t\t<p>{group.id} is empty</p>\n\t{/each}\n{:else}\n\t<p>no groups</p>\n{/each}\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else-static/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else-static/_config.js",
 "content": "const buttons = '<button>a</button><button>b</button>';\n\nexport default {\n\tprops: {\n\t\ta: [],\n\t\tb: [{ id: 1 }],\n\t\tgroups: [{ id: 'x', items: [] }, { id: 'y', items: ['y1'] }]\n\t},\n\n\thtml: `\n\t\t${buttons}\n\t\t<div><p>a is empty</p></div>\n\t\t<i>1</i>\n\t\t<p>x is empty</p>\n\t\t<p>y1</p>\n\t`,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst [toggle_a, toggle_b] = target.querySelectorAll('button');\n\n\t\tawait toggle_a.dispatchEvent(new window.MouseEvent('click'));\n\t\tawait toggle_b.dispatchEvent(new window.MouseEvent('click'));\n\t\tcomponent.groups = [{ id: 'x', items: ['x1'] }, { id: 'y', items: [] }];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t${buttons}\n\t\t\t<div><p>1</p></div>\n\t\t\t<p>b is empty</p>\n\t\t\t<p>x1</p>\n\t\t\t<p>y is empty</p>\n\t\t`);\n\n\t\tawait toggle_a.dispatchEvent(new window.MouseEvent('click'));\n\t\tawait toggle_b.dispatchEvent(new window.MouseEvent('click'));\n\t\tcomponent.groups = [];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t${buttons}\n\t\t\t<div><p>a is empty</p></div>\n\t\t\t<i>1</i>\n\t\t\t<p>no groups</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else-static/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; ls *.js *.mjs compiler* internal 2>/dev/null | head -20; (npx rollup -c 2>&1 | tail -5); npx mocha --opts mocha.opts 2>&1 | grep -A150 \"passing\" | head -150",
 "timeout_s": 900
}
~~~

**Result 12**

~~~
exit code 0, 65.6s
compiler.d.ts
compiler.js
compiler.js
compiler.js.map
index.js
index.mjs
register.js
rollup.config.js

internal:
index.d.ts
index.js
index.mjs
package.json
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 14 more
created compiler.js in 2.7s
  2787 passing (53s)
  23 pending
  8 failing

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

  3) runtime
       each-block-keyed-else :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'before\nafter'

should loosely deep-equal

'before\n<p>no\nanimals,\nbut\nrather\nsomething\nelse</p>\nafter'
      + expected - actual

       before
      +<p>no
      +animals,
      +but
      +rather
      +something
      +else</p>
       after

      at Function.assert.htmlEqual (test/helpers.js:157:10)
      at Object.test (test/runtime/samples/each-block-keyed-else/_config.js:17:10)
      at /testbed/test/runtime/index.js:190:37

  cmd-click: test/runtime/samples/each-block-keyed-else/main.svelte

  4) runtime
       each-block-keyed-else (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:67:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime
       each-block-keyed-else-starts-empty :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'before\n<p>no\nanimals,\nbut\nrather\nsomething\nelse</p><p>wombat</p>\nafter'

should loosely deep-equal

'before\n<p>wombat</p>\nafter'
      + expected - actual

       before
      -<p>no
      -animals,
      -but
      -rather
      -something
      -else</p><p>wombat</p>
      +<p>wombat</p>
       after

      at Function.assert.htmlEqual (test/helpers.js:157:10)
      at Object.test (test/runtime/samples/each-block-keyed-else-starts-empty/_config.js:15:10)
      at /testbed/test/runtime/index.js:190:37

  cmd-click: test/runtime/samples/each-block-keyed-else-starts-empty/main.svelte

  6) runtime
       each-block-keyed-else-starts-empty (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:67:11)
      at processImmediate (node:internal/timers:466:21)

  7) runtime
       each-block-keyed-else-static :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<button>a</button><button>b</button><div><p>a\n' +
  'is\n' +
  'empty</p><p>1</p></div><p>x1</p><p>x\n' +
  'is\n' +
  'empty</p>'

should loosely deep-equal

'<button>a</button><button>b</button><div><p>1</p></div><p>b\n' +
  'is\n' +
  'empty</p><p>x1</p><p>y\n' +
  'is\n' +
  'empty</p>'
      + expected - actual

      -<button>a</button><button>b</button><div><p>a
      +<button>a</button><button>b</button><div><p>1</p></div><p>b
       is
      -empty</p><p>1</p></div><p>x1</p><p>x
      +empty</p><p>x1</p><p>y
       is
       empty</p>

      at Function.assert.htmlEqual (test/helpers.js:157:10)
      at Object.test (test/runtime/samples/each-block-keyed-else-static/_config.js:25:10)

  cmd-click: test/runtime/samples/each-block-keyed-else-static/main.svelte

  8) runtime
       each-block-keyed-else-static (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:67:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
Both symptoms from the issue reproduce, and the other failures come from Chrome not launching here. I'm emitting the list update and the `{:else}` update in one dirty-checked block, since the existing snapshots expect `const each_value` in keyed output.


~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\tcontext_props: Array<Node | Node[]>;\n\tindex_name: Identifier;\n",
 "new": "\tcontext_props: Array<Node | Node[]>;\n\tindex_name: Identifier;\n\tupdates: Array<Node | Node[]> = [];\n\tdependencies: Set<string>;\n"
}
~~~

**Result 13**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\tif (this.node.key) {\n\t\t\tthis.render_keyed(args);",
 "new": "\t\tconst all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only\n\t\tthis.node.expression.dynamic_dependencies().forEach((dependency: string) => {\n\t\t\tall_dependencies.add(dependency);\n\t\t});\n\t\tthis.dependencies = all_dependencies;\n\n\t\tif (this.node.key) {\n\t\t\tthis.render_keyed(args);"
}
~~~

**Result 14**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\t\t\tblock.chunks.update.push(b`\n\t\t\t\t\tif (!${this.vars.data_length} && ${each_block_else}) {",
 "new": "\t\t\t\tthis.updates.push(b`\n\t\t\t\t\tif (!${this.vars.data_length} && ${each_block_else}) {"
}
~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\t\t\tblock.chunks.update.push(b`\n\t\t\t\t\tif (${this.vars.data_length}) {",
 "new": "\t\t\t\tthis.updates.push(b`\n\t\t\t\t\tif (${this.vars.data_length}) {"
}
~~~

**Result 16**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\t\t`);\n\t\t}\n\n\t\tthis.fragment.render(this.block, null, x`#nodes` as Identifier);\n",
 "new": "\t\t\t`);\n\t\t}\n\n\t\t// the list and its `{:else}` are updated in the same scope, so that\n\t\t// both see the current value of the each expression\n\t\tif (this.dependencies.size) {\n\t\t\tblock.chunks.update.push(b`\n\t\t\t\tif (${block.renderer.dirty(Array.from(this.dependencies))}) {\n\t\t\t\t\t${this.updates}\n\t\t\t\t}\n\t\t\t`);\n\t\t}\n\n\t\tthis.fragment.render(this.block, null, x`#nodes` as Identifier);\n"
}
~~~

**Result 17**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\tconst all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only\n\t\tthis.node.expression.dynamic_dependencies().forEach((dependency: string) => {\n\t\t\tall_dependencies.add(dependency);\n\t\t});\n\n\t\tif (all_dependencies.size) {\n\t\t\tblock.chunks.update.push(b`\n\t\t\t\tif (${block.renderer.dirty(Array.from(all_dependencies))}) {\n\t\t\t\t\tconst ${this.vars.each_block_value} = ${snippet};\n\t\t\t\t\t${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}\n\n\t\t\t\t\t${this.block.has_outros && b`@group_outros();`}\n\t\t\t\t\t${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}\n\t\t\t\t\t${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}\n\t\t\t\t\t${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});\n\t\t\t\t\t${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}\n\t\t\t\t\t${this.block.has_outros && b`@check_outros();`}\n\t\t\t\t}\n\t\t\t`);\n\t\t}",
 "new": "\t\tif (this.dependencies.size) {\n\t\t\tthis.updates.push(b`\n\t\t\t\tconst ${this.vars.each_block_value} = ${snippet};\n\t\t\t\t${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}\n\n\t\t\t\t${this.block.has_outros && b`@group_outros();`}\n\t\t\t\t${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}\n\t\t\t\t${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}\n\t\t\t\t${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});\n\t\t\t\t${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}\n\t\t\t\t${this.block.has_outros && b`@check_outros();`}\n\t\t\t`);\n\t\t}"
}
~~~

**Result 18**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\tconst all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only\n\t\tthis.node.expression.dynamic_dependencies().forEach((dependency: string) => {\n\t\t\tall_dependencies.add(dependency);\n\t\t});\n\n\t\tif (all_dependencies.size) {\n\t\t\tconst has_transitions",
 "new": "\t\tif (this.dependencies.size) {\n\t\t\tconst has_transitions"
}
~~~

**Result 19**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts",
 "old": "\t\t\tblock.chunks.update.push(b`\n\t\t\t\tif (${block.renderer.dirty(Array.from(all_dependencies))}) {\n\t\t\t\t\t${update}\n\t\t\t\t}\n\t\t\t`);\n\t\t}",
 "new": "\t\t\tthis.updates.push(update);\n\t\t}"
}
~~~

**Result 20**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/EachBlock.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "* Fix hydration of top-level content ([#4542](https://github.com/sveltejs/svelte/issues/4542))\n",
 "new": "* Fix updating keyed `{#each}` blocks with `{:else}` ([#4536](https://github.com/sveltejs/svelte/issues/4536))\n* Fix hydration of top-level content ([#4542](https://github.com/sveltejs/svelte/issues/4542))\n"
}
~~~

**Result 21**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; (npx rollup -c 2>&1 | grep -i \"error\\|TS[0-9]\"); npx tsc -p src/compiler --noEmit | head; npx mocha --opts mocha.opts 2>&1 | grep -A150 \"passing\" | head -80; echo '{#each a as x (x)}<p>{x}</p>{:else}none{/each}<script>export let a</script>' | node -e 'console.log(require(\"./compiler\").compile(require(\"fs\").readFileSync(0,\"utf8\")).js.code)' | sed -n '/p(ctx/,/},/p'; git status --short",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 63.1s
  2793 passing (49s)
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



		p(ctx, dirty) {
			if (dirty & /*a*/ 1 && t_value !== (t_value = /*x*/ ctx[1] + "")) set_data(t, t_value);
		},
		p(ctx, [dirty]) {
			if (dirty & /*a*/ 1) {
				const each_value = /*a*/ ctx[0];
				each_blocks = update_keyed_each(each_blocks, dirty, get_key, 1, ctx, each_value, each_1_lookup, each_1_anchor.parentNode, destroy_block, create_each_block, each_1_anchor, get_each_context);

				if (each_value.length) {
					if (each_1_else) {
						each_1_else.d(1);
						each_1_else = null;
					}
				} else if (!each_1_else) {
					each_1_else = create_else_block(ctx);
					each_1_else.c();
					each_1_else.m(each_1_anchor.parentNode, each_1_anchor);
				}
			}
		},
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/EachBlock.ts
?? test/runtime/samples/each-block-keyed-else-starts-empty/
?? test/runtime/samples/each-block-keyed-else-static/
?? test/runtime/samples/each-block-keyed-else/

~~~

**Assistant**

~~~
The changelog needs one correction: the issue text doesn't give its number, so I shouldn't cite one there.
~~~

#### 23. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "with `{:else}` ([#4536](https://github.com/sveltejs/svelte/issues/4536))",
 "new": "with `{:else}`"
}
~~~

#### 24. bash

~~~
cd /testbed; git diff CHANGELOG.md src
~~~

**Result 23**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

**Result 24**

~~~
exit code 0, 0.2s
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 084a90029..4c0b14f21 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -4,6 +4,7 @@

 * Allow `<svelte:self>` to be used in a slot ([#2798](https://github.com/sveltejs/svelte/issues/2798))
 * Expose object of unknown props in `$$restProps` ([#2930](https://github.com/sveltejs/svelte/issues/2930))
+* Fix updating keyed `{#each}` blocks with `{:else}`
 * Fix hydration of top-level content ([#4542](https://github.com/sveltejs/svelte/issues/4542))

 ## 3.19.2
diff --git a/src/compiler/compile/render_dom/wrappers/EachBlock.ts b/src/compiler/compile/render_dom/wrappers/EachBlock.ts
index f0dfa5fbc..38504fb4a 100644
--- a/src/compiler/compile/render_dom/wrappers/EachBlock.ts
+++ b/src/compiler/compile/render_dom/wrappers/EachBlock.ts
@@ -62,6 +62,8 @@ export default class EachBlockWrapper extends Wrapper {

    context_props: Array<Node | Node[]>;
    index_name: Identifier;
+	updates: Array<Node | Node[]> = [];
+	dependencies: Set<string>;

    var: Identifier = { type: 'Identifier', name: 'each' };

@@ -235,6 +237,12 @@ export default class EachBlockWrapper extends Wrapper {
            update_mount_node
        };

+		const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
+		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
+			all_dependencies.add(dependency);
+		});
+		this.dependencies = all_dependencies;
+
        if (this.node.key) {
            this.render_keyed(args);
        } else {
@@ -291,7 +299,7 @@ export default class EachBlockWrapper extends Wrapper {
            `);

            if (this.else.block.has_update_method) {
-				block.chunks.update.push(b`
+				this.updates.push(b`
                    if (!${this.vars.data_length} && ${each_block_else}) {
                        ${each_block_else}.p(#ctx, #dirty);
                    } else if (!${this.vars.data_length}) {
@@ -304,7 +312,7 @@ export default class EachBlockWrapper extends Wrapper {
                    }
                `);
            } else {
-				block.chunks.update.push(b`
+				this.updates.push(b`
                    if (${this.vars.data_length}) {
                        if (${each_block_else}) {
                            ${each_block_else}.d(1);
@@ -323,6 +331,16 @@ export default class EachBlockWrapper extends Wrapper {
            `);
        }

+		// the list and its `{:else}` are updated in the same scope, so that
+		// both see the current value of the each expression
+		if (this.dependencies.size) {
+			block.chunks.update.push(b`
+				if (${block.renderer.dirty(Array.from(this.dependencies))}) {
+					${this.updates}
+				}
+			`);
+		}
+
        this.fragment.render(this.block, null, x`#nodes` as Identifier);

        if (this.else) {
@@ -415,24 +433,17 @@ export default class EachBlockWrapper extends Wrapper {
                ? `@outro_and_destroy_block`
                : `@destroy_block`;

-		const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
-		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
-			all_dependencies.add(dependency);
-		});
+		if (this.dependencies.size) {
+			this.updates.push(b`
+				const ${this.vars.each_block_value} = ${snippet};
+				${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}

-		if (all_dependencies.size) {
-			block.chunks.update.push(b`
-				if (${block.renderer.dirty(Array.from(all_dependencies))}) {
-					const ${this.vars.each_block_value} = ${snippet};
-					${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}
-
-					${this.block.has_outros && b`@group_outros();`}
-					${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
-					${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
-					${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
-					${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
-					${this.block.has_outros && b`@check_outros();`}
-				}
+				${this.block.has_outros && b`@group_outros();`}
+				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
+				${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
+				${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
+				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
+				${this.block.has_outros && b`@check_outros();`}
            `);
        }

@@ -504,12 +515,7 @@ export default class EachBlockWrapper extends Wrapper {
            }
        `);

-		const all_dependencies = new Set(this.block.dependencies); // TODO should be dynamic deps only
-		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
-			all_dependencies.add(dependency);
-		});
-
-		if (all_dependencies.size) {
+		if (this.dependencies.size) {
            const has_transitions = !!(this.block.has_intro_method || this.block.has_outro_method);

            const for_loop_body = this.block.has_update_method
@@ -588,11 +594,7 @@ export default class EachBlockWrapper extends Wrapper {
                ${remove_old_blocks}
            `;

-			block.chunks.update.push(b`
-				if (${block.renderer.dirty(Array.from(all_dependencies))}) {
-					${update}
-				}
-			`);
+			this.updates.push(update);
        }

        if (this.block.has_outros) {

~~~

**Assistant**

~~~
Keyed `{#each}` blocks now show and hide their `{:else}` content correctly, whether the array starts empty or starts with values.

**Cause:** when a keyed list updated, the compiled code put the new array in a fresh `const each_value` inside the `if (dirty)` block. The `{:else}` check sat outside that block, so it kept looking at the array from the first render. Unkeyed blocks reassign the outer variable, which is why removing the key made the bug go away.

**Fix:** in `src/compiler/compile/render_dom/wrappers/EachBlock.ts`, the list update and the `{:else}` update now go into the same dirty-checked block, for both keyed and unkeyed lists. Compiled output for blocks without `{:else}` is unchanged, and the existing output snapshots still pass.

**Tests:** I added three runtime samples, and all three failed before the fix:
- `each-block-keyed-else`: the array starts with values, and the `{:else}` text also changes.
- `each-block-keyed-else-starts-empty`: the array starts empty.
- `each-block-keyed-else-static`: the issue's two toggles, plus fixed `{:else}` text, a component in the list, a list inside an element, and nested lists.

After a rebuild, the full suite passes (2,793 tests, each sample with and without hydration). The exception is the `custom-elements` suite, which couldn't run before or after the fix because Chrome won't start in this container (`libXss.so.1` is missing).

**Changelog:** I added an entry to `CHANGELOG.md` without an issue link, because the report didn't include its number. You'll want to add that before merging.
~~~

Session completed.
