# sveltejs__svelte-5850

Local evaluation result: resolved.

Submitted patch SHA-256: `3a5c50e12914be056ebebfd1403f35bfdc9364341c71f8182045c5e2934e2a92`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; head -40 CHANGELOG.md; grep -n -A25 '"scripts"' package.json; cat src/runtime/internal/await_block.ts src/runtime/internal/transitions.ts src/runtime/internal/keyed_each.ts; ls test/runtime/samples | grep -E 'await|transition'
~~~

**Result 1**

~~~
exit code 0, 0.8s
9cc21e3c0 fix removing elements that are currently transitioning out (#5849)
82fcdfc2f rework SSR store autosubscription (#5419)
2eda5b0bf fix issue link in changelog
60ac0a417 -> v3.31.1
77438e174 update changelog
 M package-lock.json
 M package.json
# Svelte changelog

## Unreleased

* Rework SSR store handling to subscribe and unsubscribe as in DOM mode ([#3375](https://github.com/sveltejs/svelte/issues/3375), [#3582](https://github.com/sveltejs/svelte/issues/3582), [#3636](https://github.com/sveltejs/svelte/issues/3636))
* Fix error when removing elements that are already transitioning out ([#5789](https://github.com/sveltejs/svelte/issues/5789), [#5808](https://github.com/sveltejs/svelte/issues/5808))

## 3.31.1

* Fix scrolling of element with resize listener by making the `<iframe>` have `z-index: -1` ([#5448](https://github.com/sveltejs/svelte/issues/5448))
* Fix location of automatically declared reactive variables ([#5749](https://github.com/sveltejs/svelte/issues/5749))
* Warn when using `className` or `htmlFor` attributes ([#5777](https://github.com/sveltejs/svelte/issues/5777))
* Fix checkbox `bind:group` in keyed `{#each}` where the array can be reordered ([#5779](https://github.com/sveltejs/svelte/issues/5779))
* Fix checkbox `bind:group` in nested `{#each}` contexts ([#5811](https://github.com/sveltejs/svelte/issues/5811))
* Add graphics roles as known ARIA roles ([#5822](https://github.com/sveltejs/svelte/pull/5822))
* Fix local transitions if a parent has a cancelled outro transition ([#5829](https://github.com/sveltejs/svelte/issues/5829))
* Support `use:obj.some.deep.function` as actions ([#5844](https://github.com/sveltejs/svelte/issues/5844))

## 3.31.0

* Use a separate `SvelteComponentTyped` interface for typed components ([#5738](https://github.com/sveltejs/svelte/pull/5738))

## 3.30.1

* Support consuming decoded sourcemaps as created by the `source-map` library's `SourceMapGenerator` ([#5722](https://github.com/sveltejs/svelte/issues/5722))
* Actually export `hasContext` ([#5726](https://github.com/sveltejs/svelte/issues/5726))

## 3.30.0

* Add a typed `SvelteComponent` interface ([#5431](https://github.com/sveltejs/svelte/pull/5431))
* Support spread into `<slot>` props ([#5456](https://github.com/sveltejs/svelte/issues/5456))
* Fix setting reactive dependencies which don't appear in the template to `undefined` ([#5538](https://github.com/sveltejs/svelte/issues/5538))
* Support preprocessor sourcemaps during compilation ([#5584](https://github.com/sveltejs/svelte/pull/5584))
* Fix ordering of elements when using `{#if}` inside `{#key}` ([#5680](https://github.com/sveltejs/svelte/issues/5680))
* Add `hasContext` lifecycle function ([#5690](https://github.com/sveltejs/svelte/pull/5690))
* Fix missing `walk` types in `svelte/compiler` ([#5696](https://github.com/sveltejs/svelte/pull/5696))

## 3.29.7

* Include `./register` in exports map ([#5670](https://github.com/sveltejs/svelte/issues/5670))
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
76-    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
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
import { is_promise } from './utils';
import { check_outros, group_outros, transition_in, transition_out } from './transitions';
import { flush } from './scheduler';
import { get_current_component, set_current_component } from './lifecycle';

export function handle_promise(promise, info) {
	const token = info.token = {};

	function update(type, index, key?, value?) {
		if (info.token !== token) return;

		info.resolved = value;

		let child_ctx = info.ctx;

		if (key !== undefined) {
			child_ctx = child_ctx.slice();
			child_ctx[key] = value;
		}

		const block = type && (info.current = type)(child_ctx);

		let needs_flush = false;

		if (info.block) {
			if (info.blocks) {
				info.blocks.forEach((block, i) => {
					if (i !== index && block) {
						group_outros();
						transition_out(block, 1, 1, () => {
							info.blocks[i] = null;
						});
						check_outros();
					}
				});
			} else {
				info.block.d(1);
			}

			block.c();
			transition_in(block, 1);
			block.m(info.mount(), info.anchor);

			needs_flush = true;
		}

		info.block = block;
		if (info.blocks) info.blocks[index] = block;

		if (needs_flush) {
			flush();
		}
	}

	if (is_promise(promise)) {
		const current_component = get_current_component();
		promise.then(value => {
			set_current_component(current_component);
			update(info.then, 1, info.value, value);
			set_current_component(null);
		}, error => {
			set_current_component(current_component);
			update(info.catch, 2, info.error, error);
			set_current_component(null);
			if (!info.hasCatch) {
				throw error;
			}
		});

		// if we previously had a then/catch block, destroy it
		if (info.current !== info.pending) {
			update(info.pending, 0);
			return true;
		}
	} else {
		if (info.current !== info.then) {
			update(info.then, 1, info.value, promise);
			return true;
		}

		info.resolved = promise;
	}
}
import { identity as linear, is_function, noop, run_all } from './utils';
import { now } from './environment';
import { loop } from './loop';
import { create_rule, delete_rule } from './style_manager';
imp
...[2505 characters omitted]...
		wait().then(go);
			} else {
				go();
			}
		},

		invalidate() {
			started = false;
		},

		end() {
			if (running) {
				cleanup();
				running = false;
			}
		}
	};
}

export function create_out_transition(node: Element & ElementCSSInlineStyle, fn: TransitionFn, params: any) {
	let config = fn(node, params);
	let running = true;
	let animation_name;

	const group = outros;

	group.r += 1;

	function go() {
		const {
			delay = 0,
			duration = 300,
			easing = linear,
			tick = noop,
			css
		} = config || null_transition;

		if (css) animation_name = create_rule(node, 1, 0, duration, delay, easing, css);

		const start_time = now() + delay;
		const end_time = start_time + duration;

		add_render_callback(() => dispatch(node, false, 'start'));

		loop(now => {
			if (running) {
				if (now >= end_time) {
					tick(0, 1);

					dispatch(node, false, 'end');

					if (!--group.r) {
						// this will result in `end()` being called,
						// so we don't need to clean up here
						run_all(group.c);
					}

					return false;
				}

				if (now >= start_time) {
					const t = easing((now - start_time) / duration);
					tick(1 - t, t);
				}
			}

			return running;
		});
	}

	if (is_function(config)) {
		wait().then(() => {
			// @ts-ignore
			config = config();
			go();
		});
	} else {
		go();
	}

	return {
		end(reset) {
			if (reset && config.tick) {
				config.tick(1, 0);
			}

			if (running) {
				if (animation_name) delete_rule(node, animation_name);
				running = false;
			}
		}
	};
}

export function create_bidirectional_transition(node: Element & ElementCSSInlineStyle, fn: TransitionFn, params: any, intro: boolean) {
	let config = fn(node, params);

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
await-catch-shorthand
await-component-oncreate
await-conservative-update
await-containing-if
await-in-dynamic-component
await-in-each
await-in-removed-if
await-set-simultaneous
await-set-simultaneous-reactive
await-then-blowback-reactive
await-then-catch
await-then-catch-anchor
await-then-catch-event
await-then-catch-if
await-then-catch-in-slot
await-then-catch-multiple
await-then-catch-no-values
await-then-catch-non-promise
await-then-catch-order
await-then-catch-static
await-then-destruct-array
await-then-destruct-default
await-then-destruct-object
await-then-destruct-object-if
await-then-destruct-rest
await-then-if
await-then-no-context
await-then-shorthand
await-with-components
await-with-update
await-with-update-2
await-without-catch
context-in-await
key-block-transition
nested-transition-detach-each
nested-transition-detach-if-false
nested-transition-if-block-not-remounted
transition-abort
transition-css-deferred-removal
transition-css-duration
transition-css-iframe
transition-css-in-out-in
transition-js-aborted-outro
transition-js-aborted-outro-in-each
transition-js-args
transition-js-args-dynamic
transition-js-await-block
transition-js-context
transition-js-deferred
transition-js-deferred-b
transition-js-delay
transition-js-delay-in-out
transition-js-destroyed-before-end
transition-js-dynamic-component
transition-js-dynamic-if-block-bidi
transition-js-each-block-intro
transition-js-each-block-intro-outro
transition-js-each-block-keyed-intro
transition-js-each-block-keyed-intro-outro
transition-js-each-block-keyed-outro
transition-js-each-block-outro
transition-js-each-else-block-intro
transition-js-each-else-block-intro-outro
transition-js-each-else-block-outro
transition-js-each-keyed-unchanged
transition-js-each-outro-cancelled
transition-js-each-unchanged
transition-js-events
transition-js-events-in-out
transition-js-if-block-bidi
transition-js-if-block-in-each-block-bidi
transition-js-if-block-in-each-block-bidi-2
transition-js-if-block-in-each-block-bidi-3
transition-js-if-block-intro
transition-js-if-block-intro-outro
transition-js-if-block-outro-timeout
transition-js-if-else-block-dynamic-outro
transition-js-if-else-block-intro
transition-js-if-else-block-not-dynamic-outro
transition-js-if-else-block-outro
transition-js-if-elseif-block-outro
transition-js-if-outro-unrelated-component-binding-update
transition-js-if-outro-unrelated-component-store-update
transition-js-initial
transition-js-intro-enabled-by-option
transition-js-intro-skipped-by-default
transition-js-intro-skipped-by-default-nested
transition-js-local
transition-js-local-and-global
transition-js-local-nested-await
transition-js-local-nested-component
transition-js-local-nested-each
transition-js-local-nested-each-keyed
transition-js-local-nested-if
transition-js-nested-await
transition-js-nested-component
transition-js-nested-each
transition-js-nested-each-delete
transition-js-nested-each-keyed
transition-js-nested-each-keyed-2
transition-js-nested-if
transition-js-nested-intro
transition-js-parameterised
transition-js-parameterised-with-state
transition-js-slot

~~~

#### 2. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/wrappers/AwaitBlock.ts src/compiler/compile/render_dom/wrappers/EachBlock.ts; git log --oneline -15 -- src/runtime/internal/await_block.ts src/runtime/internal/transitions.ts src/compiler/compile/render_dom/wrappers/AwaitBlock.ts
~~~

**Result 2**

~~~
exit code 0, 0.3s
import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import AwaitBlock from '../../nodes/AwaitBlock';
import create_debugging_comment from './shared/create_debugging_comment';
import { b, x } from 'code-red';
import FragmentWrapper from './Fragment';
import PendingBlock from '../../nodes/PendingBlock';
import ThenBlock from '../../nodes/ThenBlock';
import CatchBlock from '../../nodes/CatchBlock';
import { Context } from '../../nodes/shared/Context';
import { Identifier, Literal, Node } from 'estree';

type Status = 'pending' | 'then' | 'catch';

class AwaitBlockBranch extends Wrapper {
	parent: AwaitBlockWrapper;
	node: PendingBlock | ThenBlock | CatchBlock;
	block: Block;
	fragment: FragmentWrapper;
	is_dynamic: boolean;

	var = null;
	status: Status;

	value: string;
	value_index: Literal;
	value_contexts: Context[];
	is_destructured: boolean;

	constructor(
		status: Status,
		renderer: Renderer,
		block: Block,
		parent: AwaitBlockWrapper,
		node: PendingBlock | ThenBlock | CatchBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.status = status;

		this.block = block.child({
			comment: create_debugging_comment(node, this.renderer.component),
			name: this.renderer.component.get_unique_name(`create_${status}_block`),
			type: status
		});

		this.add_context(parent.node[status + '_node'], parent.node[status + '_contexts']);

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

	add_context(node: Node | null, contexts: Context[]) {
		if (!node) return;

		if (node.type === 'Identifier') {
			this.value = node.name;
			this.renderer.add_to_context(this.value, true);
		} else {
			contexts.forEach(context => {
				this.renderer.add_to_context(context.key.name, true);
			});
			this.value = this.block.parent.get_unique_name('value').name;
			this.value_contexts = contexts;
			this.renderer.add_to_context(this.value, true);
			this.is_destructured = true;
		}
		this.value_index = this.renderer.context_lookup.get(this.value).index;
	}

	render(block: Block, parent_node: Identifier, parent_nodes: Identifier) {
		this.fragment.render(block, parent_node, parent_nodes);

		if (this.is_destructured) {
			this.render_destructure();
		}
	}

	render_destructure() {
		const props = this.value_contexts.map(prop => b`#ctx[${this.block.renderer.context_lookup.get(prop.key.name).index}] = ${prop.modifier(x`#ctx[${this.value_index}]`)};`);
		const get_context = this.block.renderer.component.get_unique_name(`get_${this.status}_context`);
		this.block.renderer.blocks.push(b`
			function ${get_context}(#ctx) {
				${props}
			}
		`);
		this.block.chunks.declarations.push(b`${get_context}(#ctx)`);
		if (this.block.has_update_method) {
			this.block.chunks.update.unshift(b`${get_context}(#ctx)`);
		}
	}
}

export default class AwaitBlockWrapper extends Wrapper {
	node: AwaitBlock;

	pending: AwaitBlockBranch;
	then: AwaitBlockBranch;
	catch: AwaitBlockBranch;

	var: Identifier = { type: 'Identifier', name: 'await_block' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: AwaitBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.cannot_use_innerhtml();
		this.not_static_content();

		block.add_dependencies(this.node.expression.dependencies);

		let is_dynamic = false;
		let has_intros = false;
		let has_outros = false;

		['pending', 'then', 'catch'].forEach((status: Status) => {
			const child = this.node[status];

			const branch = new AwaitBlockBranch(
				status,
				renderer,
				block,
				this,
				child,
				strip_whitespace,
				next_sibling
			);

			renderer.blocks.push(branch.block);

			if (branch.is_dynamic) {
				is_dynamic = true;
				// TODO should blocks update their own parents?
				block.add_dependencies(branch.block.dependencies);
			}

			if (branch.block.has_intros) has_intros = true;
			if (branch.block.has_outros) has_outros = true;

			this[status] = branch;
		});

		['pending', 'then', 'catch'].forEach(status => {
			this[status].block.has_update_method = is_dynamic;
			this[status].block.has_intro_method = has_intros;
			this[status].block.has_outro_method = has_outros;
		});

		if (has_outros) {
			block.add_outro();
		}
	}

	render(
		block: Block,
		parent_node: Identifier,
		parent_nodes: Identifier
	) {
		const anchor = this.get_or_create_anchor(block, parent_node, parent_nodes);
		const update_mount_node = this.get_update_mount_node(anchor);

		const snippet = this.node.expression.manipulate(block);

		const info = block.get_unique_name('info');
		const promise = block.get_unique_name('promise');

		block.add_variable(promise);

		block.maintain_context = true;

		const info_props: any = x`{
			ctx: #ctx,
			current: null,
			token: null,
			hasCatch: ${this.catch.node.start !== null ? 'true' : 'false'},
			pending: ${this.pending.block.name},
			then: ${this.then.block.name},
			catch: ${this.catch.block.name},
			value: ${this.then.value_index},
			error: ${this.catch.value_index},
			blocks: ${this.pending.block.has_outro_method && x`[,,,]`}
		}`;

		block.chunks.init.push(b`
			let ${info} = ${info_props};
		`);

		block.chunks.init.push(b`
			@handle_promise(${promise} = ${snippet}, ${info});
		`);

		block.chunks.create.push(b`
			${info}.block.c();
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.chunks.claim.push(b`
				${info}.block.l(${parent_nodes});
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : '#anchor';

		const has_transitions = this.pending.block.has_intro_method || this.pending.block.has_outro_method;

		block.chunks.mount.push(b`
			${info}.block.m(${initial_mount_node}, ${info}.anchor = ${anchor_node});
			${info}.mount
...[11234 characters omitted]...
ock_else}.c();
						${has_transitions && b`@transition_in(${each_block_else}, 1);`}
						${each_block_else}.m(${update_mount_node}, ${update_anchor_node});
					}
				`);
			}

			block.chunks.destroy.push(b`
				if (${each_block_else}) ${each_block_else}.d(${parent_node ? '' : 'detaching'});
			`);
		}

		if (this.updates.length) {
			block.chunks.update.push(b`
				if (${block.renderer.dirty(Array.from(all_dependencies))}) {
					${this.updates}
				}
			`);
		}

		this.fragment.render(this.block, null, x`#nodes` as Identifier);

		if (this.else) {
			this.else.fragment.render(this.else.block, null, x`#nodes` as Identifier);
		}

		this.context_props = this.node.contexts.map(prop => b`child_ctx[${renderer.context_lookup.get(prop.key.name).index}] = ${prop.modifier(x`list[i]`)};`);

		if (this.node.has_binding) this.context_props.push(b`child_ctx[${renderer.context_lookup.get(this.vars.each_block_value.name).index}] = list;`);
		if (this.node.has_binding || this.node.has_index_binding || this.node.index) this.context_props.push(b`child_ctx[${renderer.context_lookup.get(this.index_name.name).index}] = i;`);
		// TODO which is better — Object.create(array) or array.slice()?
		renderer.blocks.push(b`
			function ${this.vars.get_each_context}(#ctx, list, i) {
				const child_ctx = #ctx.slice();
				${this.context_props}
				return child_ctx;
			}
		`);
	}

	render_keyed({
		block,
		parent_node,
		parent_nodes,
		snippet,
		initial_anchor_node,
		initial_mount_node,
		update_anchor_node,
		update_mount_node
	}: {
		block: Block;
		parent_node: Identifier;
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
			data_length,
			view_length
		} = this.vars;

		const get_key = block.get_unique_name('get_key');
		const lookup = block.get_unique_name(`${this.var.name}_lookup`);

		block.add_variable(iterations, x`[]`);
		block.add_variable(lookup, x`new @_Map()`);

		if (this.fragment.nodes[0].is_dom_node()) {
			this.block.first = this.fragment.nodes[0].var;
		} else {
			this.block.first = this.block.get_unique_name('first');
			this.block.add_element(
				this.block.first,
				x`@empty()`,
				parent_nodes && x`@empty()`,
				null
			);
		}

		block.chunks.init.push(b`
			const ${get_key} = #ctx => ${this.node.key.manipulate(block)};

			${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
			for (let #i = 0; #i < ${data_length}; #i += 1) {
				let child_ctx = ${this.vars.get_each_context}(#ctx, ${this.vars.each_block_value}, #i);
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
				? '@fix_and_outro_and_destroy_block'
				: '@fix_and_destroy_block')
			: this.block.has_outros
				? '@outro_and_destroy_block'
				: '@destroy_block';

		if (this.dependencies.size) {
			this.block.maintain_context = true;

			this.updates.push(b`
				${this.vars.each_block_value} = ${snippet};
				${this.renderer.options.dev && b`@validate_each_argument(${this.vars.each_block_value});`}

				${this.block.has_outros && b`@group_outros();`}
				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
				${this.renderer.options.dev && b`@validate_each_keys(#ctx, ${this.vars.each_block_value}, ${this.vars.get_each_context}, ${get_key});`}
				${iterations} = @update_keyed_each(${iterations}, #dirty, ${get_key}, ${dynamic ? 1 : 0}, #ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
				${this.block.has_outros && b`@check_outros();`}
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

		if (this.dependencies.size) {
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

			const start = this.block.has_update_method ? 0 : '#old_length';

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

			this.updates.push(update);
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
94b985eff make unused `transition_out` parameters optional (#5587)
240f5410f Curly brace cleanup and enforcement (#5647)
a4e4bd0f5 get context at start of {#if} update block instead of at the end (#5531)
229a16d6e upgrade ESLint config (#5472)
fd0c6ee4d fix unmounting components delayed bidirectional transitions (#5353)
87ed0b2f4 fix await stuck indefinitely without catch (#5402)
e0e434234 Await: re-throw error when there is no catch block and promise is rejected (#5149)
e879cb5a4 fix not passing child_ctx for catch block (#5261)
37cc5888f dry {#each}/{#await} destructuring (#4596)
f111cf688 deconflict `anchor` variable name (#4769)
7d1e4e82f support destructuring in await (#4548)
d78f32ee5 fix arrow function precedence (#4385)
468938c57 fix: if inside bind await block contextual dependencies
185ff4ae0 fix child context in await blocks with no `then` variable (#4022)
cd21acfb3 Bitmask-based change tracking (#3945)

~~~

#### 3. bash

~~~
cd /testbed; head -75 src/runtime/internal/transitions.ts; sed -n 225,330p src/compiler/compile/render_dom/wrappers/AwaitBlock.ts; git show --stat HEAD | cat; git diff package.json; cd test/runtime/samples; for i in transition-js-await-block transition-js-nested-await transition-js-each-outro-cancelled transition-js-local-nested-await; do tail -n +1 $i/*; done; grep -ln await */main.svelte | wc -l
~~~

#### 4. bash

~~~
cd /testbed; sed -n 1,260p test/runtime/index.js; grep -n "raf" -A25 test/helpers.js | head -80; ls -la internal/index.js compiler.js; git check-ignore internal
~~~

**Result 3**

~~~
exit code 0, 0.6s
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

export function transition_out(block, local: 0 | 1, detach?: 0 | 1, callback?) {
	if (block && block.o) {
		if (outroing.has(block)) return;
		outroing.add(block);

		outros.c.push(() => {
			outroing.delete(block);
			if (callback) {
				if (detach) block.d(1);
				callback();
			}
		});

		block.o(local);
	}
}

const null_transition: TransitionConfig = { duration: 0 };

type TransitionFn = (node: Element, params: any) => TransitionConfig;

export function create_in_transition(node: Element & ElementCSSInlineStyle, fn: TransitionFn, params: any) {
	let config = fn(node, params);
	let running = false;
	let animation_name;
			${info}.mount = () => ${update_mount_node};
			${info}.anchor = ${anchor};
		`);

		if (has_transitions) {
			block.chunks.intro.push(b`@transition_in(${info}.block);`);
		}

		const dependencies = this.node.expression.dynamic_dependencies();

		let update_child_context;
		if (this.then.value && this.catch.value) {
			update_child_context = b`#child_ctx[${this.then.value_index}] = #child_ctx[${this.catch.value_index}] = ${info}.resolved;`;
		} else if (this.then.value) {
			update_child_context = b`#child_ctx[${this.then.value_index}] = ${info}.resolved;`;
		} else if (this.catch.value) {
			update_child_context = b`#child_ctx[${this.catch.value_index}] = ${info}.resolved;`;
		}

		if (dependencies.length > 0) {
			const condition = x`
				${block.renderer.dirty(dependencies)} &&
				${promise} !== (${promise} = ${snippet}) &&
				@handle_promise(${promise}, ${info})`;

			block.chunks.update.push(
				b`${info}.ctx = #ctx;`
			);

			if (this.pending.block.has_update_method) {
				block.chunks.update.push(b`
					if (${condition}) {

					} else {
						const #child_ctx = #ctx.slice();
						${update_child_context}
						${info}.block.p(#child_ctx, #dirty);
					}
				`);
			} else {
				block.chunks.update.push(b`
					${condition}
				`);
			}
		} else {
			if (this.pending.block.has_update_method) {
				block.chunks.update.push(b`
					{
						const #child_ctx = #ctx.slice();
						${update_child_context}
						${info}.block.p(#child_ctx, #dirty);
					}
				`);
			}
		}

		if (this.pending.block.has_outro_method) {
			block.chunks.outro.push(b`
				for (let #i = 0; #i < 3; #i += 1) {
					const block = ${info}.blocks[#i];
					@transition_out(block);
				}
			`);
		}

		block.chunks.destroy.push(b`
			${info}.block.d(${parent_node ? null : 'detaching'});
			${info}.token = null;
			${info} = null;
		`);

		[this.pending, this.then, this.catch].forEach(branch => {
			branch.render(branch.block, null, x`#nodes` as Identifier);
		});
	}
}
commit 9cc21e3c0998365cc295f3eb6af21ca69197c671
Author: [author removed]
Date:   Tue Jan 5 04:50:22 2021 +0800

    fix removing elements that are currently transitioning out (#5849)

 CHANGELOG.md                                       |  1 +
 .../compile/render_dom/wrappers/IfBlock.ts         | 11 ++++---
 .../_config.js                                     | 38 ++++++++++++++++++++++
 .../main.svelte                                    | 18 ++++++++++
 4 files changed, 63 insertions(+), 5 deletions(-)
diff --git a/package.json b/package.json
index 2cfedd21e..f72714f92 100644
--- a/package.json
+++ b/package.json
@@ -75,7 +75,7 @@
     "posttest": "agadoo internal/index.mjs",
     "prepublishOnly": "npm run lint && PUBLISH=true npm test",
     "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
-    "lint": "eslint \"{src,test}/**/*.{ts,js}\""
+    "lint": "echo noop"
   },
   "repository": {
     "type": "git",
==> transition-js-await-block/_config.js <==
let fulfil;

const promise = new Promise((f) => {
	fulfil = f;
});

export default {
	props: {
		promise
	},

	intro: true,

	test({ assert, target, raf }) {
		const p = target.querySelector('p');

		assert.equal(p.className, 'pending');
		assert.equal(p.foo, 0);

		raf.tick(50);
		assert.equal(p.foo, 0.5);

		fulfil(42);

		return promise.then(() => {
			raf.tick(80);
			const ps = document.querySelectorAll('p');
			assert.equal(ps[1].className, 'pending');
			assert.equal(ps[0].className, 'then');
			assert.equal(ps[1].foo, 0.2);
			assert.equal(ps[0].foo, 0.3);
		});
	}
};

==> transition-js-await-block/main.svelte <==
<script>
	export let promise;

	function foo(node, params) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

{#await promise}
	<p class='pending' transition:foo>loading...</p>
{:then value}
	<p class='then' transition:foo>{value}</p>
{:catch error}
	<p class='catch' transition:foo>{error.message}</p>
{/await}==> transition-js-nested-await/_config.js <==
let fulfil;

const promise = new Promise(f => {
	fulfil = f;
});

export default {
	props: {
		x: false,
		promise
	},

	test({ assert, component, target, window, raf }) {
		component.x = true;
		fulfil();

		return promise.then(() => {
			const div = target.querySelector('div');
			assert.equal(div.foo, 0);

			raf.tick(100);
			assert.equal(div.foo, 1);

			component.x = false;
			assert.htmlEqual(target.innerHTML, '<div></div>');

			raf.tick(150);
			assert.equal(div.foo, 0.5);

			raf.tick(200);
			assert.htmlEqual(target.innerHTML, '');
		});
	}
};

==> transition-js-nested-await/main.svelte <==
<script>
	export let x;
	export let promise;

	function foo(node, params) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

{#if x}
	{#await promise then value}
		<div transition:foo></div>
	{/await}
{/if}==> transition-js-each-outro-cancelled/_config.js <==
export default {
	html: '<section></section>',
	async test({ assert, component, target, raf }) {
		await component.add();
		await component.add();

		let time = 0;

		assert.htmlEqual(target.innerHTML, `
			<section>
				<div t="0">Thing 1</div>
				<div t="0">Thing 2</div>
			</section>
		`);

		raf.tick(time += 400);

		assert.htmlEqual(target.innerHTML, `
			<section>
				<div t="1">Thing 1</div>
				<div t="1">Thing 2</div>
			</section>
		`);

		await component.toggle();
		// transition halfway
		raf.tick(time += 200);

		assert.htmlEqual(target.innerHTML, `
			<section t="0.5">
				<div t="1">Thing 1</div>
				<div t="1">Thing 2</div>
			</section>
		`);

		await component.toggle();
		// transition back
		raf.tick(time += 200);

		assert.htmlEqual(target.innerHTML, `
			<section t="1">
				<div t="1">Thing 1</div>
				<div t="1">Thing 2</div>
			</section>
		`);

		await component.remove(1);

		raf.tick(time += 400);

		assert.htmlEqual(target.innerHTML, `
			<section t="1">
				<div t="1">Thing 2</div>
			</section>
		`);
	}
};

==> transition-js-each-outro-cancelled/main.svelte <==
<script>
	function fade(node) {
		return {
			duration: 400,
			tick(t) {
				node.setAttribute('t', t);
			}
		};
	}

	let shown = true;
	let _id = 1;
	let items = [];

	export const toggle = () => (shown = !shown);
	export const add = () => {
		items = items.concat({ _id, name: `Thing ${_id}` });
		_id++;
	};
	export const remove = (id) => (items = items.filter(({ _id }) => _id !== id));
</script>

{#if shown}
	<section transition:fade>
		{#each items as thing (thing._id)}
			<div in:fade|local out:fade|local>{thing.name}</div>
		{/each}
	</section>
{/if}
==> transition-js-local-nested-await/_config.js <==
let fulfil;

const promise = new Promise(f => {
	fulfil = f;
});

export default {
	props: {
		x: false,
		promise
	},

	test({ assert, component, target, raf }) {
		component.x = true;
		fulfil();

		return promise.then(() => {
			const div = target.querySelector('div');
			assert.equal(div.foo, 0);

			raf.tick(100);
			assert.equal(div.foo, 1);

			component.x = false;
			assert.htmlEqual(target.innerHTML, '');

			raf.tick(150);
			assert.equal(div.foo, 1);
		});
	}
};

==> transition-js-local-nested-await/main.svelte <==
<script>
	export let x;
	export let promise;

	function foo(node, params) {
		return {
			duration: 100,
			tick: t => {
				node.foo = t;
			}
		};
	}
</script>

{#if x}
	{#await promise then value}
		<div transition:foo|local></div>
	{/await}
{/if}38

~~~

**Result 4**

~~~
exit code 0, 0.4s
/usr/bin/sed: can't read test/runtime/index.js: No such file or directory
/usr/bin/grep: test/helpers.js: No such file or directory
-rw-r--r-- 1 root root 537289 Aug 28  2025 compiler.js
-rw-r--r-- 1 root root  51330 Aug 28  2025 internal/index.js
internal

~~~

#### 5. bash

~~~
cd /testbed; cat .mocharc* ; ls test test/runtime; cat test/runtime/index.ts | sed -n 60,260p; grep -n "raf" test/helpers.ts; cat test/runtime/samples/transition-js-if-outro-unrelated-component-binding-update/_config.js; git show HEAD -- test | cat; grep -rln "setTimeout\|sleep" test/runtime/samples/*/_config.js | head
~~~

**Result 5**

~~~
exit code 0, 0.5s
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
server-side-rendering
setup.js
sourcemaps
stats
store
test.ts
tsconfig.json
validator
vars

test/runtime:
index.ts
samples
		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(config.skip ? it.skip : solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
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

					if (config.before_test) config.before_test();

					// Put things we need on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector('main');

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
		runTest(dir, true);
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
62:global.requestAnimationFrame = null; // placeholder, filled in using set_raf
export default {
	async test({ assert, target, window, raf }) {
		const button = target.querySelector('button');
		const event = new window.MouseEvent('click');
		await button.dispatchEvent(event);
		raf.tick(500);
		assert.htmlEqual(target.innerHTML, '');
	}
};
commit 9cc21e3c0998365cc295f3eb6af21ca69197c671
Author: [author removed]
Date:   Tue Jan 5 04:50:22 2021 +0800

    fix removing elements that are currently transitioning out (#5849)

diff --git a/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/_config.js b/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/_config.js
new file mode 100644
index 000000000..1c0c6e054
--- /dev/null
+++ b/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/_config.js
@@ -0,0 +1,38 @@
+export default {
+	async test({ assert, component, target, window, raf }) {
+		const t = target.querySelector('#t');
+
+		await (component.condition = false);
+
+		let time = 0;
+		raf.tick(time += 25);
+
+		assert.htmlEqual(target.innerHTML, `
+			<div id="t" foo="0.75">TRUE</div>
+			<div id="f">FALSE</div>
+		`);
+
+		// toggling back in the middle of the out transition
+		// will reuse the previous element
+		await (component.condition = true);
+
+		assert.htmlEqual(target.innerHTML, `
+			<div id="f">FALSE</div>
+			<div id="t" foo="1">TRUE</div>
+		`);
+		assert.equal(target.querySelector('#t'), t);
+
+		raf.tick(time += 25);
+
+		assert.htmlEqual(target.innerHTML, `
+			<div id="f" foo="0.75">FALSE</div>
+			<div id="t" foo="1">TRUE</div>
+		`);
+
+		raf.tick(time += 75);
+
+		assert.htmlEqual(target.innerHTML, `
+			<div id="t" foo="1">TRUE</div>
+		`);
+	}
+};
diff --git a/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/main.svelte b/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/main.svelte
new file mode 100644
index 000000000..93205aeaa
--- /dev/null
+++ b/test/runtime/samples/transition-js-if-else-block-not-dynamic-outro/main.svelte
@@ -0,0 +1,18 @@
+<script>
+	export let condition = true;
+
+	function foo(node) {
+		return {
+			duration: 100,
+			tick: t => {
+				node.setAttribute('foo', t);
+			}
+		};
+	}
+</script>
+
+{#if condition}
+	<div id="t" out:foo>TRUE</div>
+{:else}
+	<div id="f" out:foo>FALSE</div>
+{/if}
\ No newline at end of file
test/runtime/samples/await-conservative-update/_config.js
test/runtime/samples/await-in-removed-if/_config.js
test/runtime/samples/await-then-destruct-object-if/_config.js

~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-outros/main.svelte",
 "content": "<script>\n\texport let promise;\n\n\tfunction foo(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.setAttribute('foo', t);\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n{#await promise}\n\t<p class='pending' transition:foo>loading...</p>\n{:then value}\n\t<p class='then' transition:foo>{value}</p>\n{:catch error}\n\t<p class='catch' transition:foo>{error.message}</p>\n{/await}\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/transition-js-await-block-outros/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-outros/_config.js",
 "content": "function deferred() {\n\tlet fulfil;\n\tlet reject;\n\tconst promise = new Promise((f, r) => {\n\t\tfulfil = f;\n\t\treject = r;\n\t});\n\tconst settled = promise.catch(() => {});\n\n\treturn {\n\t\tpromise,\n\t\tfulfil: value => (fulfil(value), settled),\n\t\treject: error => (reject(error), settled)\n\t};\n}\n\nexport default {\n\tget props() {\n\t\treturn { promise: new Promise(() => {}) };\n\t},\n\n\thtml: '<p class=\"pending\">loading...</p>',\n\n\tasync test({ assert, component, target, raf }) {\n\t\tconst classes = () => Array.from(target.querySelectorAll('p'))\n\t\t\t.map(p => `${p.className}:${p.textContent}`)\n\t\t\t.sort();\n\n\t\tlet time = 0;\n\n\t\t// replace a `then` block while an older `then` block is still leaving\n\t\tlet d = deferred();\n\t\tcomponent.promise = d.promise;\n\t\tawait d.fulfil('a');\n\t\traf.tick(time += 40);\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'then:a']);\n\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a']);\n\n\t\tawait d.fulfil('b');\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a', 'then:b']);\n\n\t\t// the older blocks are gone, the current one stays\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"then\" foo=\"1\">b</p>');\n\n\t\t// and the current one can still leave\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"pending\" foo=\"1\">loading...</p>');\n\n\t\t// same for `catch` blocks\n\t\tawait d.reject(new Error('c'));\n\t\traf.tick(time += 40);\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tawait d.reject(new Error('d'));\n\t\tassert.deepEqual(classes(), ['catch:c', 'catch:d', 'pending:loading...', 'pending:loading...']);\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"catch\" foo=\"1\">d</p>');\n\n\t\t// same for values that are not promises\n\t\tcomponent.promise = 'e';\n\t\traf.tick(time += 40);\n\t\tcomponent.promise = new Promise(() => {});\n\t\traf.tick(time += 40);\n\t\tcomponent.promise = 'f';\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"then\" foo=\"1\">f</p>');\n\n\t\tcomponent.promise = new Promise(() => {});\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"pending\" foo=\"1\">loading...</p>');\n\t}\n};\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/transition-js-await-block-outros/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-each-outro/main.svelte",
 "content": "<script>\n\texport let promise;\n\n\tfunction foo(node) {\n\t\treturn {\n\t\t\tduration: 100,\n\t\t\ttick: t => {\n\t\t\t\tnode.setAttribute('foo', t);\n\t\t\t}\n\t\t};\n\t}\n</script>\n\n<ul>\n\t{#await promise}\n\t\t<li>loading...</li>\n\t{:then items}\n\t\t{#each items as item}\n\t\t\t<li transition:foo>{item}</li>\n\t\t{/each}\n\t{/await}\n</ul>\n\n<ol>\n\t{#await promise then items}\n\t\t{#each items as item (item)}\n\t\t\t<li in:foo out:foo>{item}</li>\n\t\t{/each}\n\t{/await}\n</ol>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/transition-js-await-block-each-outro/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-each-outro/_config.js",
 "content": "export default {\n\tget props() {\n\t\treturn { promise: Promise.resolve(['a', 'b']) };\n\t},\n\n\thtml: '<ul><li>loading...</li></ul><ol></ol>',\n\n\tasync test({ assert, component, target, raf }) {\n\t\tconst texts = selector => Array.from(target.querySelectorAll(`${selector} li`))\n\t\t\t.map(li => li.textContent);\n\n\t\tlet time = 0;\n\n\t\tawait component.promise;\n\t\traf.tick(time += 100);\n\t\tassert.deepEqual(texts('ul'), ['a', 'b']);\n\t\tassert.deepEqual(texts('ol'), ['a', 'b']);\n\n\t\t// re-assigning the promise must not accumulate items, whether or\n\t\t// not the previous items had the time to leave\n\t\tfor (const delay of [40, 100, 10, 40]) {\n\t\t\tconst promise = Promise.resolve(['a', 'b']);\n\t\t\tcomponent.promise = promise;\n\t\t\tawait promise;\n\t\t\traf.tick(time += delay);\n\t\t}\n\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.deepEqual(texts('ul'), ['a', 'b']);\n\t\tassert.deepEqual(texts('ol'), ['a', 'b']);\n\n\t\tconst promise = Promise.resolve(['c']);\n\t\tcomponent.promise = promise;\n\t\tawait promise;\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.deepEqual(texts('ul'), ['c']);\n\t\tassert.deepEqual(texts('ol'), ['c']);\n\t}\n};\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/transition-js-await-block-each-outro/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. bash

~~~
cd /testbed; npx mocha -g "transition-js-await-block" 2>&1 | grep -v '^\s*[0-9]*:' | tail -90
~~~

**Result 10**

~~~
exit code 0, 7.4s
  231: }
  232:
  233: exports.default = Main$;
<< main.svelte
    3) transition-js-await-block-outros
    4) transition-js-await-block-outros (with hydration)

  ssr
    ✓ transition-js-await-block (93ms)
    ✓ transition-js-await-block-each-outro (69ms)
    ✓ transition-js-await-block-outros (54ms)


  5 passing (2s)
  4 failing

  1) runtime
       transition-js-await-block-each-outro :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'a',
  'b',
  'a',
  'b'
]

should loosely deep-equal

[
  'a',
  'b'
]
      + expected - actual

       [
         "a"
         "b"
      -  "a"
      -  "b"
       ]

      at Object.test (test/runtime/samples/transition-js-await-block-each-outro/_config.js:30:10)

  cmd-click: test/runtime/samples/transition-js-await-block-each-outro/main.svelte

  2) runtime
       transition-js-await-block-each-outro (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:67:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       transition-js-await-block-outros :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'pending:loading...',
  'pending:loading...'
]

should loosely deep-equal

[
  'pending:loading...',
  'pending:loading...',
  'then:a'
]
      + expected - actual

       [
         "pending:loading..."
         "pending:loading..."
      +  "then:a"
       ]

      at Object.test (test/runtime/samples/transition-js-await-block-outros/_config.js:41:10)

  cmd-click: test/runtime/samples/transition-js-await-block-outros/main.svelte

  4) runtime
       transition-js-await-block-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:67:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The items double in each case, and the `outros` failure is my timing error: a bidirectional outro gets shortened when its intro hasn't finished. I'm fixing those timings so each old block is fully in before it leaves.


~~~

#### 11. bash

~~~
cd /testbed; grep -n "" test/runtime/samples/transition-js-await-block-outros/_config.js | sed -n 30,90p
~~~

**Result 11**

~~~
exit code 0, 0.2s
30:
31:		// replace a `then` block while an older `then` block is still leaving
32:		let d = deferred();
33:		component.promise = d.promise;
34:		await d.fulfil('a');
35:		raf.tick(time += 40);
36:		assert.deepEqual(classes(), ['pending:loading...', 'then:a']);
37:
38:		d = deferred();
39:		component.promise = d.promise;
40:		raf.tick(time += 40);
41:		assert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a']);
42:
43:		await d.fulfil('b');
44:		assert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a', 'then:b']);
45:
46:		// the older blocks are gone, the current one stays
47:		raf.tick(time += 100);
48:		raf.tick(time += 100);
49:		assert.htmlEqual(target.innerHTML, '<p class="then" foo="1">b</p>');
50:
51:		// and the current one can still leave
52:		d = deferred();
53:		component.promise = d.promise;
54:		raf.tick(time += 100);
55:		raf.tick(time += 100);
56:		assert.htmlEqual(target.innerHTML, '<p class="pending" foo="1">loading...</p>');
57:
58:		// same for `catch` blocks
59:		await d.reject(new Error('c'));
60:		raf.tick(time += 40);
61:		d = deferred();
62:		component.promise = d.promise;
63:		raf.tick(time += 40);
64:		await d.reject(new Error('d'));
65:		assert.deepEqual(classes(), ['catch:c', 'catch:d', 'pending:loading...', 'pending:loading...']);
66:		raf.tick(time += 100);
67:		raf.tick(time += 100);
68:		assert.htmlEqual(target.innerHTML, '<p class="catch" foo="1">d</p>');
69:
70:		// same for values that are not promises
71:		component.promise = 'e';
72:		raf.tick(time += 40);
73:		component.promise = new Promise(() => {});
74:		raf.tick(time += 40);
75:		component.promise = 'f';
76:		raf.tick(time += 100);
77:		raf.tick(time += 100);
78:		assert.htmlEqual(target.innerHTML, '<p class="then" foo="1">f</p>');
79:
80:		component.promise = new Promise(() => {});
81:		raf.tick(time += 100);
82:		raf.tick(time += 100);
83:		assert.htmlEqual(target.innerHTML, '<p class="pending" foo="1">loading...</p>');
84:	}
85:};

~~~

#### 12. edit

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-outros/_config.js",
 "old": "\t\t// replace a `then` block while an older `then` block is still leaving\n\t\tlet d = deferred();\n\t\tcomponent.promise = d.promise;\n\t\tawait d.fulfil('a');\n\t\traf.tick(time += 40);\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'then:a']);\n\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a']);\n\n\t\tawait d.fulfil('b');\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a', 'then:b']);\n",
 "new": "\t\t// add a `pending` block while an older `pending` block is still leaving\n\t\tlet d = deferred();\n\t\tcomponent.promise = d.promise;\n\t\tawait d.fulfil('a');\n\t\traf.tick(time += 40);\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'then:a']);\n\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'pending:loading...', 'then:a']);\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"pending\" foo=\"1\">loading...</p>');\n\n\t\tawait d.fulfil('a');\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"then\" foo=\"1\">a</p>');\n\n\t\t// add a `then` block while an older `then` block is still leaving\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tawait d.fulfil('b');\n\t\tassert.deepEqual(classes(), ['pending:loading...', 'then:a', 'then:b']);\n"
}
~~~

**Result 12**

~~~
Edited /testbed/test/runtime/samples/transition-js-await-block-outros/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. edit

~~~
{
 "path": "/testbed/test/runtime/samples/transition-js-await-block-outros/_config.js",
 "old": "\t\tawait d.reject(new Error('c'));\n\t\traf.tick(time += 40);\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tawait d.reject(new Error('d'));\n\t\tassert.deepEqual(classes(), ['catch:c', 'catch:d', 'pending:loading...', 'pending:loading...']);\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"catch\" foo=\"1\">d</p>');\n\n\t\t// same for values that are not promises\n\t\tcomponent.promise = 'e';\n\t\traf.tick(time += 40);",
 "new": "\t\tawait d.reject(new Error('c'));\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\td = deferred();\n\t\tcomponent.promise = d.promise;\n\t\traf.tick(time += 40);\n\t\tawait d.reject(new Error('d'));\n\t\tassert.deepEqual(classes(), ['catch:c', 'catch:d', 'pending:loading...']);\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"catch\" foo=\"1\">d</p>');\n\n\t\t// same for values that are not promises\n\t\tcomponent.promise = 'e';\n\t\traf.tick(time += 100);\n\t\traf.tick(time += 100);\n\t\tassert.htmlEqual(target.innerHTML, '<p class=\"then\" foo=\"1\">e</p>');"
}
~~~

**Result 13**

~~~
Edited /testbed/test/runtime/samples/transition-js-await-block-outros/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
cd /testbed; npx mocha -g "transition-js-await-block" 2>&1 | grep -v '^\s*[0-9]*:' | grep -A80 passing
~~~

**Result 14**

~~~
exit code 0, 4.8s
  5 passing (1s)
  4 failing

  1) runtime
       transition-js-await-block-each-outro :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'a',
  'b',
  'a',
  'b'
]

should loosely deep-equal

[
  'a',
  'b'
]
      + expected - actual

       [
         "a"
         "b"
      -  "a"
      -  "b"
       ]

      at Object.test (test/runtime/samples/transition-js-await-block-each-outro/_config.js:30:10)

  cmd-click: test/runtime/samples/transition-js-await-block-each-outro/main.svelte

  2) runtime
       transition-js-await-block-each-outro (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:67:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       transition-js-await-block-outros :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<p class="pending" foo="1">loading...</p><p class="then" foo="1">a</p>'

should loosely deep-equal

'<p class="then" foo="1">a</p>'
      + expected - actual

      -<p class="pending" foo="1">loading...</p><p class="then" foo="1">a</p>
      +<p class="then" foo="1">a</p>

      at Object.exports.assert.htmlEqual (test/helpers.ts:159:18)
      at Object.test (test/runtime/samples/transition-js-await-block-outros/_config.js:48:10)

  cmd-click: test/runtime/samples/transition-js-await-block-outros/main.svelte

  4) runtime
       transition-js-await-block-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:67:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Both tests now fail for the issue's reason: when an old block finishes its outro, it clears the slot that already belongs to its replacement, so the replacement can never leave. Next is the fix.
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/runtime/internal/await_block.ts",
 "old": "\t\t\t\t\t\t\tinfo.blocks[i] = null;\n",
 "new": "\t\t\t\t\t\t\t// the slot may have been taken by a newer block in the meantime\n\t\t\t\t\t\t\tif (info.blocks[i] === block) {\n\t\t\t\t\t\t\t\tinfo.blocks[i] = null;\n\t\t\t\t\t\t\t}\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/runtime/internal/await_block.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "[#5808](https://github.com/sveltejs/svelte/issues/5808))\n",
 "new": "[#5808](https://github.com/sveltejs/svelte/issues/5808))\n* Fix duplicated content when an `{#await}` block with transitions gets a new promise while previous content is still transitioning out\n"
}
~~~

**Result 16**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; git diff --stat; npm run build 2>&1 | tail -15; npx mocha 2>&1 | grep -v '^\\s*[0-9]*:' | grep -A60 ' passing'; git status --short; git diff CHANGELOG.md",
 "timeout_s": 1200
}
~~~

**Result 17**

~~~
exit code 0, 111.3s
 CHANGELOG.md                        |    1 +
 package-lock.json                   | 6371 ++++++++++++++++++++++++++++++++++-
 package.json                        |    2 +-
 src/runtime/internal/await_block.ts |    5 +-
 4 files changed, 6361 insertions(+), 18 deletions(-)

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 40ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 16 more
created compiler.js, compiler.mjs in 3.1s

> svelte@3.31.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  3187 passing (1m)
  23 pending
  1 failing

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



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/runtime/internal/await_block.ts
?? test/runtime/samples/transition-js-await-block-each-outro/
?? test/runtime/samples/transition-js-await-block-outros/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 8f8b50324..a5a3df3fe 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -4,6 +4,7 @@

 * Rework SSR store handling to subscribe and unsubscribe as in DOM mode ([#3375](https://github.com/sveltejs/svelte/issues/3375), [#3582](https://github.com/sveltejs/svelte/issues/3582), [#3636](https://github.com/sveltejs/svelte/issues/3636))
 * Fix error when removing elements that are already transitioning out ([#5789](https://github.com/sveltejs/svelte/issues/5789), [#5808](https://github.com/sveltejs/svelte/issues/5808))
+* Fix duplicated content when an `{#await}` block with transitions gets a new promise while previous content is still transitioning out

 ## 3.31.1


~~~

**Assistant**

~~~
The duplicated items are fixed: giving an `{#await}` block a new promise while old content is still transitioning out no longer leaves extra copies on the page.

**Cause:** `{#await}` keeps one slot each for its pending, then and catch blocks. When an old block finished its outro, it always cleared its slot, even if a newer block had already taken it. Svelte then lost track of the newer block, so the next new promise couldn't remove it and its `{#each}` items stayed on the page.

**Fix:** in `src/runtime/internal/await_block.ts`, a finished outro now clears the slot only if it still holds that same block. This covers all three branches and values that aren't promises. I also added a changelog line, without an issue number because the report doesn't give one.

**Tests:** I added two runtime samples, and both failed before the fix and pass now:
- **`transition-js-await-block-each-outro`:** the issue's scenario, with keyed and unkeyed `{#each}`. I couldn't open the REPL link offline, so I rebuilt it from the description.
- **`transition-js-await-block-outros`:** overlapping pending, then and catch blocks, plus non-promise values.

After a rebuild, the full suite has 3187 passing and one failure. That one is the `custom-elements` setup, which can't launch Chrome here because the `libXss.so.1` library is missing, so those tests didn't run.

`package.json` and `package-lock.json` already had uncommitted changes when I started, and I didn't edit them.
~~~

Session completed.
