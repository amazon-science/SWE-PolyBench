# sveltejs__svelte-5616

Local evaluation result: resolved.

Submitted patch SHA-256: `94b00faf9ab5b78ff065455afa6c1df1399d6991192ac4768d29db2d55558307`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -60; head -30 CHANGELOG.md; cat src/compiler/compile/nodes/Slot.ts src/compiler/compile/render_dom/wrappers/Slot.ts src/compiler/compile/render_ssr/handlers/Slot.ts src/compiler/compile/render_ssr/handlers/SlotTemplate.ts; grep -rn "get_slot_data\|get_slot_changes\|update_slot\|get_slot_context" src | grep -v "^src/compiler/compile/render_dom/wrappers/Slot.ts"
~~~

**Result 1**

~~~
exit code 0, 0.4s
99000ef42 typed SvelteComponent(Dev) interface (#5431)
201b057ec make TypeScript ignore global typings (#5704)
666b7aefa update changelog
1cc5bdb9c reactive dependency not referenced can't set to undefined initially (#5600)
24c44b917 fix order of html tags with {#if} in {#key} block (#5685)
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.29.7",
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
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "import": "./index.mjs",
      "require": "./index.js"
    },
    "./compiler": {
      "import": "./compiler.mjs",
      "require": "./compiler.js"
    },
    "./animate": {
      "import": "./animate/index.mjs",
      "require": "./animate/index.js"
    },
    "./easing": {
      "import": "./easing/index.mjs",
      "require": "./easing/index.js"
    },
    "./internal": {
      "import": "./internal/index.mjs",
      "require": "./internal/index.js"
    },
    "./motion": {
      "import": "./motion/index.mjs",
      "require": "./motion/index.js"
    },
    "./register": {
      "require": "./register.js"
    },
    "./store": {
      "import": "./store/index.mjs",
      "require": "./store/index.js"
    },
    "./transition": {
      "import": "./transition/index.mjs",
      "require": "./transition/index.js"
    }
  },
  "engines": {
    "node": ">= 8"
# Svelte changelog

## Unreleased

* Add a typed `SvelteComponent` interface ([#5431](https://github.com/sveltejs/svelte/pull/5431))
* Fix setting reactive dependencies which don't appear in the template to `undefined` ([#5538](https://github.com/sveltejs/svelte/issues/5538))
* Support preprocessor sourcemaps during compilation ([#5584](https://github.com/sveltejs/svelte/pull/5584))
* Fix ordering of elements when using `{#if}` inside `{#key}` ([#5680](https://github.com/sveltejs/svelte/issues/5680))
* Add `hasContext` lifecycle function ([#5690](https://github.com/sveltejs/svelte/pull/5690))
* Fix missing `walk` types in `svelte/compiler` ([#5696](https://github.com/sveltejs/svelte/pull/5696))

## 3.29.7

* Include `./register` in exports map ([#5670](https://github.com/sveltejs/svelte/issues/5670))

## 3.29.6

* Include `./package.json` in export map ([#5659](https://github.com/sveltejs/svelte/issues/5659))

## 3.29.5

* Fix `$$props` and `$$restProps` when compiling to a custom element ([#5482](https://github.com/sveltejs/svelte/issues/5482))
* Include an export map in `package.json` ([#5556](https://github.com/sveltejs/svelte/issues/5556))
* Fix function calls in `<slot>` props that use contextual values ([#5565](https://github.com/sveltejs/svelte/issues/5565))
* Fix handling aborted transitions in `{:else}` blocks ([#5573](https://github.com/sveltejs/svelte/issues/5573))
* Add `Element` and `Node` to known globals ([#5586](https://github.com/sveltejs/svelte/issues/5586))
* Fix `$$slots` when compiling to custom elements ([#5594](https://github.com/sveltejs/svelte/issues/5594))
* Fix internal `import`s so that we're exposing a valid ES module ([#5617](https://github.com/sveltejs/svelte/issues/5617))

## 3.29.4
import Element from './Element';
import Attribute from './Attribute';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import { INode } from './interfaces';

export default class Slot extends Element {
	type: 'Element';
	name: string;
	children: INode[];
	slot_name: string;
	values: Map<string, Attribute> = new Map();

	constructor(component: Component, parent: INode, scope: TemplateScope, info: any) {
		super(component, parent, scope, info);

		info.attributes.forEach(attr => {
			if (attr.type !== 'Attribute') {
				component.error(attr, {
					code: 'invalid-slot-directive',
					message: '<slot> cannot have directives'
				});
			}

			if (attr.name === 'name') {
				if (attr.value.length !== 1 || attr.value[0].type !== 'Text') {
					component.error(attr, {
						code: 'dynamic-slot-name',
						message: '<slot> name cannot be dynamic'
					});
				}

				this.slot_name = attr.value[0].data;
				if (this.slot_name === 'default') {
					component.error(attr, {
						code: 'invalid-slot-name',
						message: 'default is a reserved word — it cannot be used as a slot name'
					});
				}
			}

			this.values.set(attr.name, new Attribute(component, this, scope, attr));
		});

		if (!this.slot_name) this.slot_name = 'default';

		if (this.slot_name === 'default') {
			// if this is the default slot, add our dependencies to any
			// other slots (which inherit our slot values) that were
			// previously encountered
			component.slots.forEach((slot) => {
				this.values.forEach((attribute, name) => {
					if (!slot.values.has(name)) {
						slot.values.set(name, attribute);
					}
				});
			});
		} else if (component.slots.has('default')) {
			// otherwise, go the other way — inherit values from
			// a previously encountered default slot
			const default_slot = component.slots.get('default');
			default_slot.values.forEach((attribute, name) => {
				if (!this.values.has(name)) {
					this.values.set(name, attribute);
				}
			});
		}

		component.slots.set(this.slot_name, this);
	}
}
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
import Expression from '../../nodes/shared/Expression';
import is_dynamic from './shared/is_dynamic';
import { Identifier, ObjectExpress
...[620 characters omitted]...
l();
		this.not_static_content();

		if (this.node.children.length) {
			this.fallback = block.child({
				comment: create_debugging_comment(this.node.children[0], this.renderer.component),
				name: this.renderer.component.get_unique_name('fallback_block'),
				type: 'fallback'
			});
			renderer.blocks.push(this.fallback);
		}

		if (this.node.values.has('slot')) {
			block = create_slot_block(this.node.values.get('slot'), this, block);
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
		let get_slot_context_fn;

		if (this.node.values.size > 0) {
			get_slot_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_changes`);
			get_slot_context_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_context`);

			const changes = x`{}` as ObjectExpression;

			const dependencies = new Set();

			this.node.values.forEach(attribute => {
				attribute.chunks.forEach(chunk => {
					if ((chunk as Expression).dependencies) {
						add_to_set(dependencies, (chunk as Expression).contextual_dependencies);

						// add_to_set(dependencies, (chunk as Expression).dependencies);
						(chunk as Expression).dependencies.forEach(name => {
							const variable = renderer.component.var_lookup.get(name);
							if (variable && !variable.hoistable) dependencies.add(name);
						});
					}
				});

				const dynamic_dependencies = Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name));

				if (dynamic_dependencies.length > 0) {
					changes.properties.push(p`${attribute.name}: ${renderer.dirty(dynamic_dependencies)}`);
				}
			});

			renderer.blocks.push(b`
				const ${get_slot_changes_fn} = #dirty => ${changes};
				const ${get_slot_context_fn} = #ctx => ${get_slot_data(this.node.values, block)};
			`);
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

		const slot_update = b`
			if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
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
import Renderer, { RenderOptions } from '../Renderer';
import Slot from '../../nodes/Slot';
import { x } from 'code-red';
import get_slot_data from '../../utils/get_slot_data';
import { get_slot_scope } from './shared/get_slot_scope';

export default function(node: Slot, renderer: Renderer, options: RenderOptions & {
	slot_scopes: Map<any, any>;
}) {
	const slot_data = get_slot_data(node.values);
	const slot = node.get_static_attribute_value('slot');
	const nearest_inline_component = node.find_nearest(/InlineComponent/);

	if (slot && nearest_inline_component) {
		renderer.push();
	}

	renderer.push();
	renderer.render(node.children, options);
	const result = renderer.pop();

	renderer.add_expression(x`
		#slots.${node.slot_name}
			? #slots.${node.slot_name}(${slot_data})
			: ${result}
	`);

	if (slot && nearest_inline_component) {
		const lets = node.lets;
		const seen = new Set(lets.map(l => l.name.name));

		nearest_inline_component.lets.forEach(l => {
			if (!seen.has(l.name.name)) lets.push(l);
		});
		options.slot_scopes.set(slot, {
			input: get_slot_scope(node.lets),
			output: renderer.pop()
		});
	}
}
/usr/bin/cat: src/compiler/compile/render_ssr/handlers/SlotTemplate.ts: No such file or directory
src/runtime/internal/utils.ts:77:		const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
src/runtime/internal/utils.ts:82:export function get_slot_context(definition, ctx, $$scope, fn) {
src/runtime/internal/utils.ts:88:export function get_slot_changes(definition, $$scope, dirty, fn) {
src/runtime/internal/utils.ts:112:export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
src/runtime/internal/utils.ts:113:	const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
src/runtime/internal/utils.ts:115:		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
src/compiler/compile/utils/get_slot_data.ts:6:export default function get_slot_data(values: Map<string, Attribute>, block: Block = null) {
src/compiler/compile/render_ssr/handlers/Slot.ts:4:import get_slot_data from '../../utils/get_slot_data';
src/compiler/compile/render_ssr/handlers/Slot.ts:10:	const slot_data = get_slot_data(node.values);
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","attribute_to_object","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_custom_elements_slots","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","hasContext","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","update_slot","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);

~~~

#### 2. bash

~~~
cat src/runtime/internal/utils.ts; cat src/compiler/compile/utils/get_slot_data.ts src/runtime/internal/spread.ts; ls test test/runtime/samples | grep -i "slot\|spread\|^[a-z_]*$"; grep -rn "slot" site/content/docs/*.md | head -60; grep -rn "cannot have directives" src test
~~~

**Result 2**

~~~
exit code 0, 0.2s
import { Readable } from 'svelte/store';

export function noop() {}

export const identity = x => x;

export function assign<T, S>(tar: T, src: S): T & S {
	// @ts-ignore
	for (const k in src) tar[k] = src[k];
	return tar as T & S;
}

export function is_promise<T = any>(value: any): value is PromiseLike<T> {
	return value && typeof value === 'object' && typeof value.then === 'function';
}

export function add_location(element, file, line, column, char) {
	element.__svelte_meta = {
		loc: { file, line, column, char }
	};
}

export function run(fn) {
	return fn();
}

export function blank_object() {
	return Object.create(null);
}

export function run_all(fns) {
	fns.forEach(run);
}

export function is_function(thing: any): thing is Function {
	return typeof thing === 'function';
}

export function safe_not_equal(a, b) {
	return a != a ? b == b : a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

export function not_equal(a, b) {
	return a != a ? b == b : a !== b;
}

export function is_empty(obj) {
	return Object.keys(obj).length === 0;
}

export function validate_store(store, name) {
	if (store != null && typeof store.subscribe !== 'function') {
		throw new Error(`'${name}' is not a store with a 'subscribe' method`);
	}
}

export function subscribe(store, ...callbacks) {
	if (store == null) {
		return noop;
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
	return function(this: any, ...args) {
		if (ran) return;
		ran = true;
		fn.call(this, ...args);
	};
}

export function null_to_empty(value) {
	return value == null ? '' : value;
}

export function set_store_value(store, ret, value = ret) {
	store.set(value);
	return ret;
}

export const has_prop = (obj, prop) => Object.prototype.hasOwnProperty.call(obj, prop);

export function action_destroyer(action_result) {
	return action_result && is_function(action_result.destroy) ? action_result.destroy : noop;
}
import Attribute from '../nodes/Attribute';
import { p, x } from 'code-red';
import { string_literal } from './stringify';
import Block from '../render_dom/Block';

export default function get_slot_data(values: Map<string, Attribute>, block: Block = null) {
	return {
		type: 'ObjectExpression',
		properties: Array.from(values.values())
			.filter(attribute => attribute.name !== 'name')
			.map(attribute => {
				const value = get_value(block, attribute);
				return p`${attribute.name}: ${value}`;
			})
	};
}

function get_value(block: Block, attribute: Attribute) {
	if (attribute.is_true) return x`true`;
	if (attribute.chunks.length === 0) return x`""`;

	let value = attribute.chunks
		.map(chunk => chunk.type === 'Text' ? string_literal(chunk.data) : (block ? chunk.manipulate(block) : chunk.node))
		.reduce((lhs, rhs) => x`${lhs} + ${rhs}`);

	if (attribute.chunks.length > 1 && attribute.chunks[0].type !== 'Text') {
		value = x`"" + ${value}`;
	}

	return value;
}
export function get_spread_update(levels, updates) {
	const update = {};

	const to_null_out = {};
	const accounted_for = { $$scope: 1 };

	let i = levels.length;
	while (i--) {
		const o = levels[i];
		const n = updates[i];

		if (n) {
			for (const key in o) {
				if (!(key in n)) to_null_out[key] = 1;
			}

			for (const key in n) {
				if (!accounted_for[key]) {
					update[key] = n[key];
					accounted_for[key] = 1;
				}
			}

			levels[i] = n;
		} else {
			for (const key in o) {
				accounted_for[key] = 1;
			}
		}
	}

	for (const key in to_null_out) {
		if (!(key in update)) update[key] = undefined;
	}

	return update;
}

export function get_spread_object(spread_props) {
	return typeof spread_props === 'object' && spread_props !== null ? spread_props : {};
}
css
hydration
js
motion
parser
preprocess
runtime
sourcemaps
stats
store
validator
vars

$$slot
action
array-literal-spread-deopt
attribute-boolean-with-spread
autofocus
await-then-catch-in-slot
binding-indirect-spread
binding-this-each-object-spread
bitmask-overflow-slot
bitmask-overflow-slot-2
bitmask-overflow-slot-3
bitmask-overflow-slot-4
bitmask-overflow-slot-5
bitmask-overflow-slot-6
class-with-dynamic-attribute-and-spread
class-with-spread
class-with-spread-and-bind
component
component-slot-binding-dimensions-destroys-cleanly
component-slot-chained
component-slot-context-props-each
component-slot-context-props-each-nested
component-slot-context-props-let
component-slot-default
component-slot-dynamic
component-slot-each-block
component-slot-empty
component-slot-empty-b
component-slot-fallback
component-slot-fallback-2
component-slot-fallback-3
component-slot-fallback-4
component-slot-fallback-5
component-slot-fallback-6
component-slot-fallback-empty
component-slot-if-block
component-slot-if-block-before-node
component-slot-if-else-block-before-node
component-slot-let
component-slot-let-aliased
component-slot-let-b
component-slot-let-c
component-slot-let-d
component-slot-let-destructured
component-slot-let-destructured-2
component-slot-let-e
component-slot-let-f
component-slot-let-g
component-slot-let-in-binding
component-slot-let-in-slot
component-slot-let-missing-prop
component-slot-let-named
component-slot-let-static
component-slot-name-with-hyphen
component-slot-named
component-slot-named-b
component-slot-named-c
component-slot-named-inherits-default-lets
component-slot-names-sanitized
component-slot-nested
component-slot-nested-component
component-slot-nested-error
component-slot-nested-error-2
component-slot-nested-error-3
component-slot-nested-if
component-slot-nested-in-element
component-slot-nested-in-slot
component-slot-slot
component-slot-spread-props
component-slot-static-and-dynamic
component-slot-used-with-default-event
component-slot-warning
css
deconflict-spread-i
destructuring
dynamic-component-slot
helpers
nbsp
preload
props
props-reactive-slot
raw-mustache-inside-slot
select
slot-if-block-update-no-anchor
slot-in-custom-element
spread-component
spread-component-2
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
spread-element-input-bind-group-with-value-attr
spread-element-input-select-multiple
spread-element-input-value
spread-element-input-value-undefined
spread-element-multiple
spread-element-multiple-dependencies
spread-element-readonly
spread-element-removal
spread-element-scope
spread-own-props
spread-reuse-levels
spring
svg
svg-slot-namespace
svg-spread
template
transition-js-slot
site/content/docs/02-template-syntax.md:1278:### `<slot>`
site/content/docs/02-template-syntax.md:1281:<slot><!-- optional fallback --></slot>
site/content/docs/02-template-syntax.md:1284:<slot name="x"><!-- optional fallback --></slot>
site/content/docs/02-template-syntax.md:1287:<slot prop={value}></slot>
site/content/docs/02-template-syntax.md:1294:The content is exposed in the child component using the `<slot>` element, which can contain fallback content that is rendered if no children are provided.
site/content/docs/02-template-syntax.md:1301:	<p>this is some child content that will overwrite the default slot content</p>
site/content/docs/02-template-syntax.md:1306:	<slot>
site/content/docs/02-template-syntax.md:1308:	</slot>
site/content/docs/02-template-syntax.md:1312:#### [`<slot name="`*name*`">`](slot_name)
site/content/docs/02-template-syntax.md:1316:Named slots allow consumers to target specific areas. They can also have fallback content.
site/content/docs/02-template-syntax.md:1321:	<h1 slot="header">Hello</h1>
site/content/docs/02-template-syntax.md:1322:	<p slot="footer">Copyright (c) 2019 Svelte Industries</p>
site/content/docs/02-template-syntax.md:1327:	<slot name="header">No header was provided</slot>
site/content/docs/02-template-syntax.md:1329:	<slot name="footer"></slot>
site/content/docs/02-template-syntax.md:1333:#### [`$$slots`](slots_object)
site/content/docs/02-template-syntax.md:1337:`$$slots` is an object whose keys are the names of the slots passed into the component by the parent. If the parent does not pass in a slot with a particular name, that name will not be a present in `$$slots`. This allows components to render a slot (and other elements, like wrappers for styling) only if the parent provides it.
site/content/docs/02-template-syntax.md:1339:Note that explicitly passing in an empty named slot will add that slot's name to `$$slots`. For example, if a parent passes `<div slot="title" />` to a child component, `$$slots.title` will be truthy within the child.
site/content/docs/02-template-syntax.md:1344:	<h1 slot="title">Blog Post Title</h1>
site/content/docs/02-template-syntax.md:1349:	<slot name="title"></slot>
site/content/docs/02-template-syntax.md:1350:	{#if $$slots.description}
site/content/docs/02-template-syntax.md:1351:		<!-- This slot and the <hr> before it will not render. -->
site/content/docs/02-template-syntax.md:1353:		<slot name="description"></slot>
site/content/docs/02-template-syntax.md:1358:#### [`<slot let:`*name*`={`*value*`}>`](slot_let)
site/content/docs/02-template-syntax.md:1362:Slots can be rendered zero or more times, and can pass values *back* to the parent using props. The parent exposes the values to the slot template using the `let:` directive.
site/content/docs/02-template-syntax.md:1364:The usual shorthand rules apply — `let:item` is equivalent to `let:item={item}`, and `<slot {item}>` is equivalent to `<slot item={item}>`.
site/content/docs/02-template-syntax.md:1376:			<slot prop={item}></slot>
site/content/docs/02-template-syntax.md:1384:Named slots can also expose values. The `let:` directive goes on the element with the `slot` attribute.
site/content/docs/02-template-syntax.md:1389:	<div slot="item" let:item>{item.text}</div>
site/content/docs/02-template-syntax.md:1390:	<p slot="footer">Copyright (c) 2019 Svelte Industries</p>
site/content/docs/02-template-syntax.md:1397:			<slot name="item" {item}></slot>
site/content/docs/02-template-syntax.md:1402:<slot name="footer"></slot>
site/content/docs/03-run-time.md:149:Associates an arbitrary `context` object with the current component and the specified `key`. The context is then available to children of the component (including slotted content) with `getContext`.
site/content/docs/03-run-time.md:1009:<slot></slot>
site/content/docs/03-run-time.md:1029:		<p>This is some slotted content</p>
site/content/docs/03-run-time.md:1055:* In Svelte, slotted content renders *lazily*. In the DOM, it renders *eagerly*. In other words, it will always be created even if the component's `<slot>` element is inside an `{#if ...}` block. Similarly, including a `<slot>` in an `{#each ...}` block will not cause the slotted content to be rendered multiple times
src/compiler/compile/nodes/Slot.ts:21:					message: '<slot> cannot have directives'

~~~

#### 3. bash

~~~
cat src/compiler/compile/nodes/Attribute.ts src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts src/compiler/compile/utils/reserved_keywords.ts; sed -n 100,520p src/compiler/compile/nodes/Element.ts; sed -n 1,50p src/compiler/compile/render_dom/wrappers/Slot.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
import { string_literal } from '../utils/stringify';
import add_to_set from '../utils/add_to_set';
import Component from '../Component';
import Node from './shared/Node';
import Element from './Element';
import Text from './Text';
import Expression from './shared/Expression';
import TemplateScope from './shared/TemplateScope';
import { x } from 'code-red';

export default class Attribute extends Node {
	type: 'Attribute' | 'Spread';
	start: number;
	end: number;
	scope: TemplateScope;

	component: Component;
	parent: Element;
	name: string;
	is_spread: boolean;
	is_true: boolean;
	is_static: boolean;
	expression?: Expression;
	chunks: Array<Text | Expression>;
	dependencies: Set<string>;

	constructor(component, parent, scope, info) {
		super(component, parent, scope, info);
		this.scope = scope;

		if (info.type === 'Spread') {
			this.name = null;
			this.is_spread = true;
			this.is_true = false;

			this.expression = new Expression(component, this, scope, info.expression);
			this.dependencies = this.expression.dependencies;
			this.chunks = null;

			this.is_static = false;
		} else {
			this.name = info.name;
			this.is_true = info.value === true;
			this.is_static = true;

			this.dependencies = new Set();

			this.chunks = this.is_true
				? []
				: info.value.map(node => {
					if (node.type === 'Text') return node;

					this.is_static = false;

					const expression = new Expression(component, this, scope, node.expression);

					add_to_set(this.dependencies, expression.dependencies);
					return expression;
				});
		}
	}

	get_dependencies() {
		if (this.is_spread) return this.expression.dynamic_dependencies();

		const dependencies: Set<string> = new Set();
		this.chunks.forEach(chunk => {
			if (chunk.type === 'Expression') {
				add_to_set(dependencies, chunk.dynamic_dependencies());
			}
		});

		return Array.from(dependencies);
	}

	get_value(block) {
		if (this.is_true) return x`true`;
		if (this.chunks.length === 0) return x`""`;

		if (this.chunks.length === 1) {
			return this.chunks[0].type === 'Text'
				? string_literal((this.chunks[0] as Text).data)
				: (this.chunks[0] as Expression).manipulate(block);
		}

		let expression = this.chunks
			.map(chunk => chunk.type === 'Text' ? string_literal(chunk.data) : chunk.manipulate(block))
			.reduce((lhs, rhs) => x`${lhs} + ${rhs}`);

		if (this.chunks[0].type !== 'Text') {
			expression = x`"" + ${expression}`;
		}

		return expression;
	}

	get_static_value() {
		if (this.is_spread || this.dependencies.size > 0) return null;

		return this.is_true
			? true
			: this.chunks[0]
				// method should be called only when `is_static = true`
				? (this.chunks[0] as Text).data
				: '';
	}

	should_cache() {
		return this.is_static
			? false
			: this.chunks.length === 1
				// @ts-ignore todo: probably error
				? this.chunks[0].node.type !== 'Identifier' || this.scope.names.has(this.chunks[0].node.name)
				: true;
	}
}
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
import { Var } from '../../../../interfaces';
import { is_reserved_keyword } from '../../../utils/reserved_keywords';

export default function is_dynamic(variable: Var) {
	if (variable) {
		if (varia
...[4081 characters omitted]...
ion = new Transition(component, this, scope, node);
					if (node.intro) this.intro = transition;
					if (node.outro) this.outro = transition;
					break;
				}

				case 'Animation':
					this.animation = new Animation(component, this, scope, node);
					break;

				default:
					throw new Error(`Not implemented: ${node.type}`);
			}
		});

		this.scope = scope;
		this.children = map_children(component, this, this.scope, info.children);

		this.validate();

		component.apply_stylesheet(this);
	}

	validate() {
		if (this.component.var_lookup.has(this.name) && this.component.var_lookup.get(this.name).imported) {
			this.component.warn(this, {
				code: 'component-name-lowercase',
				message: `<${this.name}> will be treated as an HTML element unless it begins with a capital letter`
			});
		}

		if (a11y_distracting_elements.has(this.name)) {
			// no-distracting-elements
			this.component.warn(this, {
				code: 'a11y-distracting-elements',
				message: `A11y: Avoid <${this.name}> elements`
			});
		}

		if (this.name === 'figcaption') {
			let { parent } = this;
			let is_figure_parent = false;

			while (parent) {
				if ((parent as Element).name === 'figure') {
					is_figure_parent = true;
					break;
				}
				if (parent.type === 'Element') {
					break;
				}
				parent = parent.parent;
			}

			if (!is_figure_parent) {
				this.component.warn(this, {
					code: 'a11y-structure',
					message: 'A11y: <figcaption> must be an immediate child of <figure>'
				});
			}
		}

		if (this.name === 'figure') {
			const children = this.children.filter(node => {
				if (node.type === 'Comment') return false;
				if (node.type === 'Text') return /\S/.test(node.data);
				return true;
			});

			const index = children.findIndex(child => (child as Element).name === 'figcaption');

			if (index !== -1 && (index !== 0 && index !== children.length - 1)) {
				this.component.warn(children[index], {
					code: 'a11y-structure',
					message: 'A11y: <figcaption> must be first or last child of <figure>'
				});
			}
		}

		this.validate_attributes();
		this.validate_special_cases();
		this.validate_bindings();
		this.validate_content();
		this.validate_event_handlers();
	}

	validate_attributes() {
		const { component, parent } = this;

		const attribute_map = new Map();

		this.attributes.forEach(attribute => {
			if (attribute.is_spread) return;

			const name = attribute.name.toLowerCase();

			// aria-props
			if (name.startsWith('aria-')) {
				if (invisible_elements.has(this.name)) {
					// aria-unsupported-elements
					component.warn(attribute, {
						code: 'a11y-aria-attributes',
						message: `A11y: <${this.name}> should not have aria-* attributes`
					});
				}

				const type = name.slice(5);
				if (!aria_attribute_set.has(type)) {
					const match = fuzzymatch(type, aria_attributes);
					let message = `A11y: Unknown aria attribute 'aria-${type}'`;
					if (match) message += ` (did you mean '${match}'?)`;

					component.warn(attribute, {
						code: 'a11y-unknown-aria-attribute',
						message
					});
				}

				if (name === 'aria-hidden' && /^h[1-6]$/.test(this.name)) {
					component.warn(attribute, {
						code: 'a11y-hidden',
						message: `A11y: <${this.name}> element should not be hidden`
					});
				}
			}

			// aria-role
			if (name === 'role') {
				if (invisible_elements.has(this.name)) {
					// aria-unsupported-elements
					component.warn(attribute, {
						code: 'a11y-misplaced-role',
						message: `A11y: <${this.name}> should not have role attribute`
					});
				}

				const value = attribute.get_static_value();
				// @ts-ignore
				if (value && !aria_role_set.has(value)) {
					// @ts-ignore
					const match = fuzzymatch(value, aria_roles);
					let message = `A11y: Unknown role '${value}'`;
					if (match) message += ` (did you mean '${match}'?)`;

					component.warn(attribute, {
						code: 'a11y-unknown-role',
						message
					});
				}
			}

			// no-access-key
			if (name === 'accesskey') {
				component.warn(attribute, {
					code: 'a11y-accesskey',
					message: 'A11y: Avoid using accesskey'
				});
			}

			// no-autofocus
			if (name === 'autofocus') {
				component.warn(attribute, {
					code: 'a11y-autofocus',
					message: 'A11y: Avoid using autofocus'
				});
			}

			// scope
			if (name === 'scope' && this.name !== 'th') {
				component.warn(attribute, {
					code: 'a11y-misplaced-scope',
					message: 'A11y: The scope attribute should only be used with <th> elements'
				});
			}

			// tabindex-no-positive
			if (name === 'tabindex') {
				const value = attribute.get_static_value();
				// @ts-ignore todo is tabindex=true correct case?
				if (!isNaN(value) && +value > 0) {
					component.warn(attribute, {
						code: 'a11y-positive-tabindex',
						message: 'A11y: avoid tabindex values above zero'
					});
				}
			}


			if (/(^[0-9-.])|[\^$@%&#?!|()[\]{}^*+~;]/.test(name)) {
				component.error(attribute, {
					code: 'illegal-attribute',
					message: `'${name}' is not a valid attribute name`
				});
			}

			if (name === 'slot') {
				if (!attribute.is_static) {
					component.error(attribute, {
						code: 'invalid-slot-attribute',
						message: 'slot attribute cannot have a dynamic value'
					});
				}

				if (component.slot_outlets.has(name)) {
					component.error(attribute, {
						code: 'duplicate-slot-attribute',
						message: `Duplicate '${name}' slot`
					});

					component.slot_outlets.add(name);
				}

				if (!(parent.type === 'InlineComponent' || within_custom_element(parent))) {
					component.error(attribute, {
						code: 'invalid-slotted-content',
						message: 'Element with a slot=\'...\' attribute must be a child of a component or a descendant of a custom element'
					});
				}
			}

			if (name === 'is') {
				component.warn(attribute, {
					code: 'avoid-is',
					message: 'The \'is\' attribute is not supported cross-browser and should be avoided'
				});
			}

			attribute_map.set(attribute.name, attribute);
		});
	}

	validate_special_cases() {
		const { component, attributes, handlers } = this;
		const attribute_map = new Map();
		const handlers_map = new Map();

		attributes.forEach(attribute => (
			attribute_map.set(attribute.name, attribute)
		));

		handlers.forEach(handler => (
			handlers_map.set(handler.name, handler)
		));

		if (this.name === 'a') {
			const href_attribute = attribute_map.get('href') || attribute_map.get('xlink:href');
			const id_attribute = attribute_map.get('id');
			const name_attribute = attribute_map.get('name');

			if (href_attribute) {
				const href_value = href_attribute.get_static_value();

				if (href_value === '' || href_value === '#' || /^\W*javascript:/i.test(href_value)) {
					component.warn(href_attribute, {
						code: 'a11y-invalid-attribute',
						message: `A11y: '${href_value}' is not a valid ${href_attribute.name} attribute`
					});
				}
			} else {
				const id_attribute_valid = id_attribute && id_attribute.get_static_value() !== '';
				const name_attribute_valid = name_attribute && name_attribute.get_static_value() !== '';

				if (!id_attribute_valid && !name_attribute_valid) {
					component.warn(this, {
						code: 'a11y-missing-attribute',
						message: 'A11y: <a> element should have an href attribute'
					});
				}
			}
		} else {
			const required_attributes = a11y_required_attributes[this.name];
			if (required_attributes) {
				const has_attribute = required_attributes.some(name => attribute_map.has(name));

				if (!has_attribute) {
					should_have_attribute(this, required_attributes);
				}
			}
		}

		if (this.name === 'input') {
			const type = attribute_map.get('type');
			if (type && type.get_static_value() === 'image') {
				const required_attributes = ['alt', 'aria-label', 'aria-labelledby'];
				const has_attribute = required_attributes.some(name => attribute_map.has(name));

				if (!has_attribute) {
					should_have_attribute(this, required_attributes, 'input type="image"');
				}
			}
		}

		if (this.name === 'img') {
			const alt_attribute = attribute_map.get('alt');
			const aria_hidden_attribute = attribute_map.get('aria-hidden');

			const aria_hidden_exist = aria_hidden_attribute && aria_hidden_attribute.get_static_value();

			if (alt_attribute && !aria_hidden_exist) {
				const alt_value = alt_attribute.get_static_value();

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
import Expression from '../../nodes/shared/Expression';
import is_dynamic from './shared/is_dynamic';
import { Identifier, ObjectExpression } from 'estree';
import create_debugging_comment from './shared/create_debugging_comment';
import create_slot_block from './Element/create_slot_block';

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

		if (this.node.values.has('slot')) {
			block = create_slot_block(this.node.values.get('slot'), this, block);
		}


~~~

#### 4. bash

~~~
sed -n 1,420p src/compiler/compile/render_dom/Renderer.ts; grep -n '"scripts"' -A25 package.json; sed -n 330,480p src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts; cat src/compiler/compile/render_ssr/handlers/InlineComponent.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
import Block from './Block';
import { CompileOptions, Var } from '../../interfaces';
import Component from '../Component';
import FragmentWrapper from './wrappers/Fragment';
import { x } from 'code-red';
import { Node, Identifier, MemberExpression, Literal, Expression, BinaryExpression } from 'estree';
import flatten_reference from '../utils/flatten_reference';
import { reserved_keywords } from '../utils/reserved_keywords';

interface ContextMember {
	name: string;
	index: Literal;
	is_contextual: boolean;
	is_non_contextual: boolean;
	variable: Var;
	priority: number;
}

type BitMasks = Array<{
	n: number;
	names: string[];
}>;

export default class Renderer {
	component: Component; // TODO Maybe Renderer shouldn't know about Component?
	options: CompileOptions;

	context: ContextMember[] = [];
	initial_context: ContextMember[] = [];
	context_lookup: Map<string, ContextMember> = new Map();
	context_overflow: boolean;
	blocks: Array<Block | Node | Node[]> = [];
	readonly: Set<string> = new Set();
	meta_bindings: Array<Node | Node[]> = []; // initial values for e.g. window.innerWidth, if there's a <svelte:window> meta tag
	binding_groups: Map<string, { binding_group: (to_reference?: boolean) => Node; is_context: boolean; contexts: string[]; index: number }> = new Map();

	block: Block;
	fragment: FragmentWrapper;

	file_var: Identifier;
	locate: (c: number) => { line: number; column: number };

	constructor(component: Component, options: CompileOptions) {
		this.component = component;
		this.options = options;
		this.locate = component.locate; // TODO messy

		this.file_var = options.dev && this.component.get_unique_name('file');

		component.vars.filter(v => !v.hoistable || (v.export_name && !v.module)).forEach(v => this.add_to_context(v.name));

		// ensure store values are included in context
		component.vars.filter(v => v.subscribable).forEach(v => this.add_to_context(`$${v.name}`));

		reserved_keywords.forEach(keyword => {
			if (component.var_lookup.has(keyword)) {
				this.add_to_context(keyword);
			}
		});

		if (component.slots.size > 0) {
			this.add_to_context('$$scope');
			this.add_to_context('#slots');
		}

		if (this.binding_groups.size > 0) {
			this.add_to_context('$$binding_groups');
		}

		// main block
		this.block = new Block({
			renderer: this,
			name: null,
			type: 'component',
			key: null,

			bindings: new Map(),

			dependencies: new Set()
		});

		this.block.has_update_method = true;

		this.fragment = new FragmentWrapper(
			this,
			this.block,
			component.fragment.children,
			null,
			true,
			null
		);

		// TODO messy
		this.blocks.forEach(block => {
			if (block instanceof Block) {
				block.assign_variable_names();
			}
		});

		this.block.assign_variable_names();

		this.fragment.render(this.block, null, x`#nodes` as Identifier);

		this.context_overflow = this.context.length > 31;

		this.context.forEach(member => {
			const { variable } = member;
			if (variable) {
				member.priority += 2;
				if (variable.mutated || variable.reassigned) member.priority += 4;

				// these determine whether variable is included in initial context
				// array, so must have the highest priority
				if (variable.is_reactive_dependency && (variable.mutated || variable.reassigned)) member.priority += 16;
				if (variable.export_name) member.priority += 32;
				if (variable.referenced) member.priority += 64;
			} else if (member.is_non_contextual) {
				// determine whether variable is included in initial context
				// array, so must have the highest priority
				member.priority += 8;
			}

			if (!member.is_contextual) {
				member.priority += 1;
			}
		});

		this.context.sort((a, b) => (b.priority - a.priority) || ((a.index.value as number) - (b.index.value as number)));
		this.context.forEach((member, i) => member.index.value = i);

		let i = this.context.length;
		while (i--) {
			const member = this.context[i];
			if (member.variable) {
				if (member.variable.referenced || member.variable.export_name || (member.variable.is_reactive_dependency && (member.variable.mutated || member.variable.reassigned))) break;
			} else if (member.is_non_contextual) {
				break;
			}
		}
		this.initial_context = this.context.slice(0, i + 1);
	}

	add_to_context(name: string, contextual = false) {
		if (!this.context_lookup.has(name)) {
			const member: ContextMember = {
				name,
				index: { type: 'Literal', value: this.context.length }, // index is updated later, but set here to preserve order within groups
				is_contextual: false,
				is_non_contextual: false, // shadowed vars could be contextual and non-contextual
				variable: null,
				priority: 0
			};

			this.context_lookup.set(name, member);
			this.context.push(member);
		}

		const member = this.context_lookup.get(name);

		if (contextual) {
			member.is_contextual = true;
		} else {
			member.is_non_contextual = true;
			member.variable = this.component.var_lookup.get(name);
		}

		return member;
	}

	invalidate(name: string, value?, main_execution_context: boolean = false) {
		const variable = this.component.var_lookup.get(name);
		const member = this.context_lookup.get(name);

		if (variable && (variable.subscribable && (variable.reassigned || variable.export_name))) {
			return main_execution_context
			  ? x`${`$$subscribe_${name}`}(${value || name})`
			  : x`${`$$subscribe_${name}`}($$invalidate(${member.index}, ${value || name}))`;
		}

		if (name[0] === '$' && name[1] !== '$') {
			return x`${name.slice(1)}.set(${value || name})`;
		}

		if (
			variable && (
				variable.module || (
					!variable.referenced &&
					!variable.is_reactive_dependency &&
					!variable.export_name &&
					!name.startsWith('$$')
				)
			)
		) {
			return value || name;
		}

		if (value) {
			return x`$$invalidate(${member.index}, ${value})`;
		}

		// if this is a reactive declaration, invalidate dependencies recursively
		const deps = new Set([name]);

		deps.forEach(name => {
			const reactive_declarations = this.compon
...[795 characters omitted]...
;
			names.forEach((name) => {
				const member = renderer.context_lookup.get(name);

				if (!member) return;

				if (member.index.value === -1) {
					throw new Error('unset index');
				}

				const value = member.index.value as number;
				const i = (value / 31) | 0;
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
					${name_changes}.${binding.name} = ${snippet};
					@add_flush_callback(() => ${updating} = false);
				}
			`);

			const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
			const dependencies = Array.from(binding.expression.dependencies);

			let lhs = binding.raw_expression;

			if (binding.is_contextual && binding.expression.node.type === 'Identifier') {
				// bind:x={y} — we can't just do `y = x`, we need to
				// to `array[index] = x;
				const { name } = binding.expression.node;
				const { object, property, snippet } = block.bindings.get(name);
				lhs = snippet;
				contextual_dependencies.push(object.name, property.name);
			}

			const params = [x`#value`];
			if (contextual_dependencies.length > 0) {
				const args = [];

				contextual_dependencies.forEach(name => {
					params.push({
						type: 'Identifier',
						name
					});

					renderer.add_to_context(name, true);
					args.push(renderer.reference(name));
				});


				block.chunks.init.push(b`
					function ${id}(#value) {
						${callee}.call(null, #value, ${args});
					}
				`);

				block.maintain_context = true; // TODO put this somewhere more logical
			} else {
				block.chunks.init.push(b`
					function ${id}(#value) {
						${callee}.call(null, #value);
					}
				`);
			}

			const body = b`
				function ${id}(${params}) {
					${lhs} = #value;
					${renderer.invalidate(dependencies[0])};
				}
			`;

			component.partly_hoisted.push(body);

			return b`@binding_callbacks.push(() => @bind(${this.var}, '${binding.name}', ${id}));`;
		});

		const munged_handlers = this.node.handlers.map(handler => {
			const event_handler = new EventHandler(handler, this);
			let snippet = event_handler.get_snippet(block);
			if (handler.modifiers.has('once')) snippet = x`@once(${snippet})`;

			return b`${name}.$on("${handler.name}", ${snippet});`;
		});

		if (this.node.name === 'svelte:component') {
			const switch_value = block.get_unique_name('switch_value');
			const switch_props = block.get_unique_name('switch_props');

			const snippet = this.node.expression.manipulate(block);

			block.chunks.init.push(b`
				var ${switch_value} = ${snippet};

				function ${switch_props}(#ctx) {
					${(this.node.attributes.length > 0 || this.node.bindings.length > 0) && b`
					${props && b`let ${props} = ${attribute_object};`}`}
					${statements}
					return ${component_opts};
				}

				if (${switch_value}) {
					${name} = new ${switch_value}(${switch_props}(#ctx));

					${munged_bindings}
					${munged_handlers}
				}
			`);

			block.chunks.create.push(
				b`if (${name}) @create_component(${name}.$$.fragment);`
			);

			if (parent_nodes && this.renderer.options.hydratable) {
				block.chunks.claim.push(
					b`if (${name}) @claim_component(${name}.$$.fragment, ${parent_nodes});`
				);
			}

			block.chunks.mount.push(b`
				if (${name}) {
					@mount_component(${name}, ${parent_node || '#target'}, ${parent_node ? 'null' : '#anchor'});
				}
			`);

			const anchor = this.get_or_create_anchor(block, parent_node, parent_nodes);
			const update_mount_node = this.get_update_mount_node(anchor);

			if (updates.length) {
				block.chunks.update.push(b`
					${updates}
				`);
			}

			block.chunks.update.push(b`
				if (${switch_value} !== (${switch_value} = ${snippet})) {
					if (${name}) {
						@group_outros();
						const old_component = ${name};
						@transition_out(old_component.$$.fragment, 1, 0, () => {
							@destroy_component(old_component, 1);
						});
						@check_outros();
					}

					if (${switch_value}) {
						${name} = new ${switch_value}(${switch_props}(#ctx));

						${munged_bindings}
						${munged_handlers}

						@create_component(${name}.$$.fragment);
						@transition_in(${name}.$$.fragment, 1);
						@mount_component(${name}, ${update_mount_node}, ${anchor});
					} else {
						${name} = null;
					}
				} else if (${switch_value}) {
					${updates.length > 0 && b`${name}.$set(${name_changes});`}
				}
			`);

			block.chunks.intro.push(b`
				if (${name}) @transition_in(${name}.$$.fragment, #local);
			`);

			block.chunks.outro.push(
import { string_literal } from '../../utils/stringify';
import Renderer, { RenderOptions } from '../Renderer';
import { get_slot_scope } from './shared/get_slot_scope';
import InlineComponent from '../../nodes/InlineComponent';
import remove_whitespace_children from './utils/remove_whitespace_children';
import { p, x } from 'code-red';

function get_prop_value(attribute) {
	if (attribute.is_true) return x`true`;
	if (attribute.chunks.length === 0) return x`''`;

	return attribute.chunks
		.map(chunk => {
			if (chunk.type === 'Text') return string_literal(chunk.data);
			return chunk.node;
		})
		.reduce((lhs, rhs) => x`${lhs} + ${rhs}`);
}

export default function(node: InlineComponent, renderer: Renderer, options: RenderOptions) {
	const binding_props = [];
	const binding_fns = [];

	node.bindings.forEach(binding => {
		renderer.has_bindings = true;

		// TODO this probably won't work for contextual bindings
		const snippet = binding.expression.node;

		binding_props.push(p`${binding.name}: ${snippet}`);
		binding_fns.push(p`${binding.name}: $$value => { ${snippet} = $$value; $$settled = false }`);
	});

	const uses_spread = node.attributes.find(attr => attr.is_spread);

	let props;

	if (uses_spread) {
		props = x`@_Object.assign(${
			node.attributes
				.map(attribute => {
					if (attribute.is_spread) {
						return attribute.expression.node;
					} else {
						return x`{ ${attribute.name}: ${get_prop_value(attribute)} }`;
					}
				})
				.concat(binding_props.map(p => x`{ ${p} }`))
		})`;
	} else {
		props = x`{
			${node.attributes.map(attribute => p`${attribute.name}: ${get_prop_value(attribute)}`)},
			${binding_props}
		}`;
	}

	const bindings = x`{
		${binding_fns}
	}`;

	const expression = (
		node.name === 'svelte:self'
			? renderer.name
			: node.name === 'svelte:component'
				? x`(${node.expression.node}) || @missing_component`
				: node.name.split('.').reduce(((lhs, rhs) => x`${lhs}.${rhs}`) as any)
	);

	const slot_fns = [];

	const children = remove_whitespace_children(node.children, node.next);

	if (children.length) {
		const slot_scopes = new Map();

		renderer.push();

		renderer.render(children, Object.assign({}, options, {
			slot_scopes
		}));

		slot_scopes.set('default', {
			input: get_slot_scope(node.lets),
			output: renderer.pop()
		});

		slot_scopes.forEach(({ input, output }, name) => {
			if (!is_empty_template_literal(output)) {
				slot_fns.push(
					p`${name}: (${input}) => ${output}`
				);
			}
		});
	}

	const slots = x`{
		${slot_fns}
	}`;

	renderer.add_expression(x`@validate_component(${expression}, "${node.name}").$$render($$result, ${props}, ${bindings}, ${slots})`);
}

function is_empty_template_literal(template_literal) {
	return (
		template_literal.expressions.length === 0 &&
		template_literal.quasis.length === 1 &&
		template_literal.quasis[0].value.raw === ''
	);
}

~~~

#### 5. bash

~~~
cd test/runtime/samples; for d in component-slot-spread-props component-slot-let component-slot-named-inherits-default-lets bitmask-overflow-slot-6 spread-own-props; do for f in $d/*; do echo "=== $f"; cat $f; done; done; ls -d *slot*; cd ../../..; ls test/validator/samples | grep -i slot; cat test/validator/samples/*slot*direct*/* ; ls test/js/samples | grep slot; ls test/server-side-rendering/samples; git log --oneline -15 -- src/compiler/compile/render_dom/wrappers/Slot.ts; sed -n 1,160p test/runtime/index.ts; ls test/runtime test/helpers*; cat .mocharc* mocharc* 2>/dev/null
~~~

**Result 5**

~~~
exit code 1, 0.6s
=== component-slot-spread-props/Nested.svelte
<div>
  <slot />
  <div {...$$props}></div>
</div>
=== component-slot-spread-props/_config.js
export default {
	html: `
		<div>
			<input />
			<div class="foo"></div>
		</div>
	`,

	async test({ assert, component, target }) {
		component.value = 'foo';

		assert.htmlEqual(target.innerHTML, `
			<div>
				<input />
				<div class="foo"></div>
			</div>
		`);
	}
};
=== component-slot-spread-props/main.svelte
<script>
	import Nested from './Nested.svelte';
	export let value = '';
</script>

<Nested class="foo">
	<input bind:value />
</Nested>
=== component-slot-let/Nested.svelte
<script>
	export let things;
</script>

<div>
	{#each things as thing}
		<slot {thing}/>
	{/each}
</div>=== component-slot-let/_config.js
export default {
	props: {
		things: [1, 2, 3]
	},

	html: `
		<div>
			<span>1</span>
			<span>2</span>
			<span>3</span>
		</div>`,

	test({ assert, component, target }) {
		component.things = [1, 2, 3, 4];
		assert.htmlEqual(target.innerHTML, `
			<div>
				<span>1</span>
				<span>2</span>
				<span>3</span>
				<span>4</span>
			</div>
		`);
	}
};
=== component-slot-let/main.svelte
<script>
	import Nested from './Nested.svelte';

	export let things;
</script>

<Nested {things} let:thing>
	<span>{thing}</span>
</Nested>=== component-slot-named-inherits-default-lets/Nested.svelte
<script>
	import { onDestroy } from 'svelte';

	let count = 0;

	function increment() {
		count += 1;
	}
</script>

<div>
	<slot {count}></slot>
	<slot name="foo" {count}></slot>
	<slot name="bar"></slot>

	<button on:click={increment}>+1</button>
</div>=== component-slot-named-inherits-default-lets/_config.js
export default {
	html: `
		<div>
			<p>count in default slot: 0</p>
			<p slot="foo">count in foo slot: 0</p>
			<p slot="bar">count in bar slot: 0</p>
			<button>+1</button>
		</div>
	`,

	async test({ assert, target, window }) {
		const button = target.querySelector('button');

		await button.dispatchEvent(new window.MouseEvent('click'));

		assert.htmlEqual(target.innerHTML, `
			<div>
				<p>count in default slot: 1</p>
				<p slot="foo">count in foo slot: 1</p>
				<p slot="bar">count in bar slot: 1</p>
				<button>+1</button>
			</div>
		`);
	}
};
=== component-slot-named-inherits-default-lets/main.svelte
<script>
	import Nested from './Nested.svelte';
</script>

<Nested let:count>
	<p>
		count in default slot: {count}
	</p>

	<p slot="foo" let:count>
		count in foo slot: {count}
	</p>

	<p slot="bar">
		count in bar slot: {count}
	</p>
</Nested>=== bitmask-overflow-slot-6/Slotted.svelte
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
=== bitmask-overflow-slot-6/_config.js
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
=== bitmask-overflow-slot-6/main.svelte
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

<button on:click={toggle}>Toggle outside</button>=== spread-own-props/Widget.svelte
<script>
	export let foo;
	export let baz;
	export let qux;
	export let quux;
</script>

<p>foo: {foo}</p>
<p>baz: {baz} ({typeof baz})</p>
<p>qux: {qux}</p>
<p>quux: {quux}</p>
=== spread-own-props/_config.js
export default {
	props: {
		foo: 'lol',
		baz: 40 + 2,
		qux: `this is a ${'piece of'} string`,
		quux: 'core'
	},

	html: `
		<div><p>foo: lol</p>
		<p>baz: 42 (number)</p>
		<p>qux: named</p>
		<p>quux: core</p></div>
	`,

	async test({ assert, component, target }) {
		await component.$set({
			foo: 'wut',
			baz: 40 + 3,
			qux: `this is a ${'rather boring'} string`,
			quux: 'heart'
		});

		assert.htmlEqual(target.innerHTML, `
			<div><p>foo: wut</p>
			<p>baz: 43 (number)</p>
			<p>qux: named</p>
			<p>quux: heart</p></div>
		`);
	}
};
=== spread-own-props/main.svelte
<script>
	import Widget from './Widget.svelte';
</script>

<div>
	<Widget {...$$props} qux="named"/>
</div>
$$slot
await-then-catch-in-slot
bitmask-overflow-slot
bitmask-overflow-slot-2
bitmask-overflow-slot-3
bitmask-overflow-slot-4
bitmask-overflow-slot-5
bitmask-overflow-slot-6
component-slot-binding-dimensions-destroys-cleanly
component-slot-chained
component-slot-context-props-each
component-slot-context-props-each-nested
component-slot-context-props-let
component-slot-default
component-slot-dynamic
component-slot-each-block
component-slot-empty
component-slot-empty-b
component-slot-fallback
component-slot-fallback-2
component-slot-fallback-3
component-slot-fallback-4
component-slot-fallback-5
component-slot-fallback-6
component-slot-fallback-empty
component-slot-if-block
component-slot-if-block-before-node
component-slot-if-else-block-before-node
component-slot-let
component-slot-let-aliased
component-slot-let-b
component-slot-let-c
component-slot-let-d
component-slot-let-destructured
component-slot-let-destructured-2
component-slot-let-e
component-slot-let-f
component-slot-let-g
component-slot-let-in-binding
component-slot-let-in-slot
component-slot-let-missing-prop
component-slot-let-named
component-slot-let-static
component-slot-name-with-hyphen
component-slot-named
component-slot-named-b
component-slot-named-c
component-slot-named-inherits-default-lets
component-slot-names-sanitized
component-slot-nested
component-slot-nested-component
component-slot-nested-error
component-slot-nested-error-2
component-slot-nested-error-3
component-slot-nested-if
component-slot-nested-in-element
component-slot-nested-in-slot
component-slot-slot
component-slot-spread-props
component-slot-static-and-dynamic
component-slot-used-with-default-event
component-slot-warning
dynamic-component-slot
props-reactive-slot
raw-mustache-inside-slot
slot-if-block-update-no-anchor
slot-in-custom-element
svg-slot-namespace
transition-js-slot
component-slot-default-duplicate.skip
component-slot-default-reserved
component-slot-dynamic
component-slot-dynamic-attribute
component-slot-named-duplicate.skip
component-slotted-custom-element
component-slotted-custom-element-2
component-slotted-each-block
component-slotted-if-block
prop-slot
slot-attribute-invalid
/usr/bin/cat: 'test/validator/samples/*slot*direct*/*': No such file or directory
attribute-boolean
attribute-dynamic
attribute-escaped-quotes
attribute-escaped-quotes-spread
attribute-static
bindings
bindings-readonly
comment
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
229a16d6e upgrade ESLint config (#5472)
8056829a9 allow <slot> to be part of a slot (#4295)
0ac341d2c expose which slots are present in $$slots (#4602)
fc7e99e9f fix $$props reactive for slots (#5125)
7834ca3c5 fix slot with context overflow + without let (#4862)
f111cf688 deconflict `anchor` variable name (#4769)
51c6aaff0 fix parent in slot wrapper (#4705)
cc1f2c6c9 remove unneeded fragment block (#4568)
cdc0270ef fix deconflicting variable name for slot fallback (#4564)
82dce0c8f do not initialise slot fallback fragment unless necessary (#4514)
2b0762f93 Tidy up (#4005)
cd21acfb3 Bitmask-based change tracking (#3945)
2b2f40d32 use textContent instead of innerHtml, preventing XSS
8ef32d766 produce better code for <slot/> (#3631)
b9f14846b Structured code generation (#3539)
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

	function runTest(dir, hydrate) {
		if (dir[0] === '.') return;

		const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);
		const solo = config.solo || /\.solo/.test(dir);

		if (hydrate && config.skip_if_hydrate) return;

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
test/helpers.ts

test/runtime:
index.ts
samples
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

#### 6. bash

~~~
grep -rn "_Object" src rollup.config.js | head; cat .gitignore; git ls-files src/compiler/compile/internal_exports.ts; grep -n "case 'Spread'" -B3 -A12 src/compiler/compile/nodes/Element.ts; sed -n 1370,1412p site/content/docs/02-template-syntax.md; grep -n '{\.\.\.' site/content/docs/*.md; cat src/compiler/compile/nodes/Let.ts; grep -n "get_static_attribute_value" -A12 src/compiler/compile/nodes/Element.ts; for d in component-slot-dynamic component-slot-default-reserved; do cat test/validator/samples/$d/*; done; cat test/runtime/samples/component-slot-let-destructured-2/* test/runtime/samples/component-slot-slot/*; cat src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts; ls site/content/examples/* | grep -i slot; ls site/content/tutorial | head -30
~~~

**Result 6**

~~~
exit code 0, 0.6s
src/compiler/compile/render_dom/index.ts:401:				@_Object.keys($$props).forEach(key => {
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:39:		props = x`@_Object.assign(${
.idea
.DS_Store
.nyc_output
.vscode
node_modules
*.map
/src/compiler/compile/internal_exports.ts
/compiler.d.ts
/compiler.*js
/index.*js
/internal
/store
/easing
/motion
/transition
/animate
/scratch/
/coverage/
/coverage.lcov
/test/*/samples/_
/yarn-error.log
_actual*.*
_output
/types

/site/cypress/screenshots/
/site/__sapper__/
/site/.env
/site/.sessions
/site/static/svelte-app.json
/site/static/contributors.jpg
/site/static/workers
/site/static/organisations
/site/scripts/svelte-app
/site/scripts/community
/site/src/routes/_contributors.js
/site/src/routes/_components/WhosUsingSvelte.svelte
185-					break;
186-
187-				case 'Attribute':
188:				case 'Spread':
189-					// special case
190-					if (node.name === 'xmlns') this.namespace = node.value[0].data;
191-
192-					this.attributes.push(new Attribute(component, this, scope, node));
193-					break;
194-
195-				case 'Binding':
196-					this.bindings.push(new Binding(component, this, scope, node));
197-					break;
198-
199-				case 'Class':
200-					this.classes.push(new Class(component, this, scope, node));
</FancyList>

<!-- FancyList.svelte -->
<ul>
	{#each items as item}
		<li class="fancy">
			<slot prop={item}></slot>
		</li>
	{/each}
</ul>
```

---

Named slots can also expose values. The `let:` directive goes on the element with the `slot` attribute.

```sv
<!-- App.svelte -->
<FancyList {items}>
	<div slot="item" let:item>{item.text}</div>
	<p slot="footer">Copyright (c) 2019 Svelte Industries</p>
</FancyList>

<!-- FancyList.svelte -->
<ul>
	{#each items as item}
		<li class="fancy">
			<slot name="item" {item}></slot>
		</li>
	{/each}
</ul>

<slot name="footer"></slot>
```


### `<svelte:self>`

---

The `<svelte:self>` element allows a component to include itself, recursively.

It cannot appear at the top level of your markup; it must be inside an if or each block to prevent an infinite loop.
site/content/docs/01-component-format.md:265:	@keyframes -global-my-animation-name {...}
site/content/docs/02-template-syntax.md:105:<Widget {...things}/>
site/content/docs/02-template-syntax.md:113:<Widget {...$$props}/>
site/content/docs/02-template-syntax.md:121:<input {...$$restProps}>
site/content/docs/02-template-syntax.md:271:	<li><span>{id}</span><MyComponent {...rest}/></li>
site/content/docs/02-template-syntax.md:519:Modifiers can be chained together, e.g. `on:click|once|capture={...}`.
site/content/docs/04-compile-time.md:25:} = svelte.compile(source: string, options?: {...})
site/content/docs/04-compile-time.md:127:	js: { code: string, map: {...} },
site/content/docs/04-compile-time.md:128:	css: { code: string, map: {...} },
site/content/docs/04-compile-time.md:129:	ast: {...}, // ESTree-like syntax tree for the component, including HTML, CSS and JS
site/content/docs/04-compile-time.md:154:} = svelte.compile(source: string, options?: {...})
import Node from './shared/Node';
import Component from '../Component';
import { walk } from 'estree-walker';
import { BasePattern, Identifier } from 'estree';

const applicable = new Set(['Identifier', 'ObjectExpression', 'ArrayExpression', 'Property']);

export default class Let extends Node {
	type: 'Let';
	name: Identifier;
	value: Identifier;
	names: string[] = [];

	constructor(component: Component, parent, scope, info) {
		super(component, parent, scope, info);

		this.name = { type: 'Identifier', name: info.name };

		const { names } = this;

		if (info.expression) {
			this.value = info.expression;

			walk(info.expression, {
				enter(node: Identifier|BasePattern) {
					if (!applicable.has(node.type)) {
						component.error(node as any, {
							code: 'invalid-let',
							message: 'let directive value must be an identifier or an object/array pattern'
						});
					}

					if (node.type === 'Identifier') {
						names.push((node as Identifier).name);
					}

					// slightly unfortunate hack
					if (node.type === 'ArrayExpression') {
						node.type = 'ArrayPattern';
					}

					if (node.type === 'ObjectExpression') {
						node.type = 'ObjectPattern';
					}
				}
			});
		} else {
			names.push(this.name.name);
		}
	}
}
[{
	"code": "dynamic-slot-name",
	"message": "<slot> name cannot be dynamic",
	"start": {
		"line": 1,
		"column": 6,
		"character": 6
	},
	"end": {
		"line": 1,
		"column": 18,
		"character": 18
	},
	"pos": 6
}]<slot name='{foo}'></slot>[{
	"code": "invalid-slot-name",
	"message": "default is a reserved word — it cannot be used as a slot name",
	"start": {
		"line": 1,
		"column": 6,
		"character": 6
	},
	"end": {
		"line": 1,
		"column": 20,
		"character": 20
	},
	"pos": 6
}]<slot name='default'></slot><script>
	export let props;
</script>

<slot value={props} data={Array.isArray(props) ? props[0] : props.a} />
export default {
	html: `
		<div>
			hello world 0 hello
			<button>Increment</button>
		</div>
		<div>
			hello world 0 hello
			<button>Increment</button>
		</div>
		<div>
			hello world 0 hello
			<button>Increment</button>
		</div>
	`,
	async test({ assert, component, target, window }) {
		const [button1, button2, button3] = target.querySelectorAll('button');
		const event = new window.MouseEvent('click');

		await button1.dispatchEvent(event);
		assert.htmlEqual(target.innerHTML, `
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 0 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 0 hello
				<button>Increment</button>
			</div>
		`);

		await button2.dispatchEvent(event);
		assert.htmlEqual(target.innerHTML, `
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 0 hello
				<button>Increment</button>
			</div>
		`);

		await button3.dispatchEvent(event);
		assert.htmlEqual(target.innerHTML, `
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
			<div>
				hello world 1 hello
				<button>Increment</button>
			</div>
		`);
	}
};
<script>
	import Nested from "./Nested.svelte";
	let c = 0, d = 0, e = 0;
</script>

<div>
	<Nested props={['hello', 'world']} let:value={pair} let:data={foo}>
		{pair[0]} {pair[1]} {c} {foo}
	</Nested>

	<button on:click={() => { c += 1; }}>Increment</button>
</div>

<div>
	<Nested props={['hello', 'world']} let:value={[a, b]} let:data={foo}>
		{a} {b} {d} {foo}
	</Nested>

	<button on:click={() => { d += 1; }}>Increment</button>
</div>

<div>
	<Nested props={{ a: 'hello', b: 'world' }} let:value={{ a, b }} let:data={foo}>
		{a} {b} {e} {foo}
	</Nested>

	<button on:click={() => { e += 1; }}>Increment</button>
</div><div>
	<slot name="test" />
</div>
<script>
	import Component from './Component.svelte';
</script>

<Component>
	<slot slot="test" />
</Component>
export default {
	html: '<div><span>lol</span></div>'
};
<script>
	import Forward from './Forward.svelte';
</script>

<Forward>
	<span>
		lol
	</span>
</Forward>
import { Var } from '../../../../interfaces';
import { is_reserved_keyword } from '../../../utils/reserved_keywords';

export default function is_dynamic(variable: Var) {
	if (variable) {
		if (variable.mutated || variable.reassigned) return true; // dynamic internal state
		if (!variable.module && variable.writable && variable.export_name) return true; // writable props
		if (is_reserved_keyword(variable.name)) return true;
	}

	return false;
}
import Let from '../../../nodes/Let';
import { ObjectPattern } from 'estree';

export function get_slot_scope(lets: Let[]): ObjectPattern {
	if (lets.length === 0) return null;

	return {
		type: 'ObjectPattern',
		properties: lets.map(l => {
			return {
				type: 'Property',
				kind: 'init',
				method: false,
				shorthand: false,
				computed: false,
				key: l.name,
				value: l.value || l.name
			};
		})
	};
}
00-slots
01-slot-fallbacks
02-named-slots
03-slot-props
04-conditional-slots
01-introduction
02-reactivity
03-props
04-logic
05-events
06-bindings
07-lifecycle
08-stores
09-motion
10-transitions
11-animations
12-actions
13-classes
14-composition
15-context
16-special-elements
17-module-context
18-debugging
19-next-steps

~~~

#### 7. bash

~~~
{
 "command": "git show --stat 8056829a9 0ac341d2c fc7e99e9f 7834ca3c5 | cat; (npx rollup -c 2>&1 | tail -15; git status --short; npx mocha 2>&1 | tail -40)",
 "timeout_s": 900
}
~~~

**Result 7**

~~~
exit code 0, 94.5s
commit 8056829a9163a09930a453aff42dacf711943549
Author: [author removed]
Date:   Tue Sep 29 23:55:44 2020 +0800

    allow <slot> to be part of a slot (#4295)

 CHANGELOG.md                                       |  1 +
 .../wrappers/Element/create_slot_block.ts          | 61 ++++++++++++++++++++++
 .../compile/render_dom/wrappers/Element/index.ts   | 48 ++---------------
 src/compiler/compile/render_dom/wrappers/Slot.ts   | 10 ++++
 src/compiler/compile/render_ssr/handlers/Slot.ts   | 24 ++++++++-
 .../component-slot-nested-in-slot/One.svelte       |  8 +++
 .../component-slot-nested-in-slot/Two.svelte       |  4 ++
 .../component-slot-nested-in-slot/_config.js       | 18 +++++++
 .../component-slot-nested-in-slot/main.svelte      |  9 ++++
 9 files changed, 137 insertions(+), 46 deletions(-)

commit 0ac341d2c6823114786788fb2d49bb324b372e4b
Author: [author removed]
Date:   Thu Aug 13 22:20:55 2020 +0800

    expose which slots are present in $$slots (#4602)

 CHANGELOG.md                                       |  1 +
 src/compiler/compile/render_dom/Renderer.ts        |  2 +-
 src/compiler/compile/render_dom/index.ts           | 16 ++++++++---
 src/compiler/compile/render_dom/wrappers/Slot.ts   |  2 +-
 src/compiler/compile/render_ssr/handlers/Slot.ts   |  4 +--
 src/compiler/compile/render_ssr/index.ts           |  6 ++++-
 src/compiler/compile/utils/reserved_keywords.ts    |  2 +-
 src/runtime/internal/utils.ts                      |  8 ++++++
 test/js/samples/capture-inject-state/expected.js   |  5 ++--
 test/js/samples/debug-empty/expected.js            |  5 ++--
 .../samples/debug-foo-bar-baz-things/expected.js   |  5 ++--
 test/js/samples/debug-foo/expected.js              |  5 ++--
 test/js/samples/debug-hoisted/expected.js          |  4 +--
 test/js/samples/debug-no-dependencies/expected.js  |  4 +--
 test/js/samples/debug-ssr-foo/expected.js          |  2 +-
 .../dev-warning-missing-data-computed/expected.js  |  5 ++--
 test/js/samples/loop-protect/expected.js           |  5 ++--
 test/js/samples/ssr-no-oncreate-etc/expected.js    |  2 +-
 test/js/samples/ssr-preserve-comments/expected.js  |  2 +-
 test/runtime/samples/$$slot/A.svelte               | 31 ++++++++++++++++++++++
 test/runtime/samples/$$slot/_config.js             | 18 +++++++++++++
 test/runtime/samples/$$slot/main.svelte            | 23 ++++++++++++++++
 22 files changed, 123 insertions(+), 34 deletions(-)

commit fc7e99e9f0239075279aceea2409310a72526543
Author: [author removed]
Date:   Tue Jul 14 00:03:12 2020 +0800

    fix $$props reactive for slots (#5125)

 CHANGELOG.md                                       |  4 ++++
 src/compiler/compile/render_dom/wrappers/Slot.ts   | 26 ++++++++++------------
 .../samples/props-reactive-slot/Comp.svelte        |  1 +
 .../runtime/samples/props-reactive-slot/_config.js | 21 +++++++++++++++++
 .../samples/props-reactive-slot/main.svelte        | 13 +++++++++++
 5 files changed, 51 insertions(+), 14 deletions(-)

commit 7834ca3c5badb8f4833bdcf59623cbc27195b3ff
Author: [author removed]
Date:   Wed May 20 09:52:27 2020 +0800

    fix slot with context overflow + without let (#4862)

 src/compiler/compile/render_dom/wrappers/Slot.ts   |  5 +---
 src/runtime/internal/utils.ts                      |  8 ++++++
 .../samples/bitmask-overflow-slot-6/Slotted.svelte | 15 ++++++++++
 .../samples/bitmask-overflow-slot-6/_config.js     | 32 ++++++++++++++++++++++
 .../samples/bitmask-overflow-slot-6/main.svelte    | 23 ++++++++++++++++
 5 files changed, 79 insertions(+), 4 deletions(-)
created motion/index.mjs, motion/index.js in 99ms

src/runtime/store/index.ts → store/index.mjs, store/index.js...
created store/index.mjs, store/index.js in 48ms

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 95ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 16 more
created compiler.js, compiler.mjs in 3.1s
 M package-lock.json
 M package.json
    ✓ store-referenced, generate: dom
    ✓ store-referenced, generate: ssr
    ✓ store-referenced, generate: false
    ✓ store-unreferenced, generate: dom
    ✓ store-unreferenced, generate: ssr
    ✓ store-unreferenced, generate: false
    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom (42ms)
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  3140 passing (1m)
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




~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/Wrapper.svelte",
 "content": "<slot {...$$props} />\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/component-slot-spread-own-props/Wrapper.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/Rest.svelte",
 "content": "<script>\n\texport let href;\n</script>\n\n<a {href}><slot {...$$restProps}>fallback {$$restProps.title}</slot></a>\n"
}
~~~

**Result 9**

~~~
Created test/runtime/samples/component-slot-spread-own-props/Rest.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/main.svelte",
 "content": "<script>\n\timport Wrapper from './Wrapper.svelte';\n\timport Rest from './Rest.svelte';\n\n\texport let href;\n\texport let title;\n\texport let extra;\n</script>\n\n<Wrapper {href} {title} {...extra} let:href let:title={text} let:size>\n\t<p>{href} {text} {size}</p>\n</Wrapper>\n\n<Rest {href} {title} {...extra} let:href let:title let:size>\n\t<p>{href} {title} {size}</p>\n</Rest>\n\n<Rest {href} {title} />\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/component-slot-spread-own-props/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/_config.js",
 "content": "// $$props and $$restProps can be passed through to a slot\nexport default {\n\tprops: {\n\t\thref: '/a',\n\t\ttitle: 'A',\n\t\textra: { size: 1 }\n\t},\n\n\thtml: `\n\t\t<p>/a A 1</p>\n\t\t<a href=\"/a\"><p>undefined A 1</p></a>\n\t\t<a href=\"/a\">fallback A</a>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.title = 'B';\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>/a B 1</p>\n\t\t\t<a href=\"/a\"><p>undefined B 1</p></a>\n\t\t\t<a href=\"/a\">fallback B</a>\n\t\t`);\n\n\t\tcomponent.$set({ href: '/c', extra: { size: 2 } });\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>/c B 2</p>\n\t\t\t<a href=\"/c\"><p>undefined B 2</p></a>\n\t\t\t<a href=\"/c\">fallback B</a>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/component-slot-spread-own-props/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread/Nested.svelte",
 "content": "<script>\n\texport let obj;\n\texport let other;\n\texport let c;\n\texport let d;\n</script>\n\n<slot {c} {...obj} {d} {...other} e=\"static\" />\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/component-slot-spread/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let obj;\n\texport let other;\n\texport let c = 0;\n\texport let d = 0;\n</script>\n\n<Nested {obj} {other} {c} {d} let:a let:b let:c let:d let:e>\n\t{a} {b} {c} {d} {e}\n</Nested>\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/component-slot-spread/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread/_config.js",
 "content": "// attributes and spreads are applied in order, as they are for components\nexport default {\n\tprops: {\n\t\tobj: { a: 1, b: 42 },\n\t\tc: 5,\n\t\td: 10\n\t},\n\n\thtml: '1 42 5 10 static',\n\n\ttest({ assert, target, component }) {\n\t\tcomponent.obj = { a: 2, b: 50, c: 30 };\n\t\tassert.htmlEqual(target.innerHTML, '2 50 30 10 static');\n\n\t\tcomponent.c = 22;\n\t\tassert.htmlEqual(target.innerHTML, '2 50 30 10 static');\n\n\t\tcomponent.d = 44;\n\t\tassert.htmlEqual(target.innerHTML, '2 50 30 44 static');\n\n\t\t// keys which are no longer present are unset\n\t\tcomponent.obj = { a: 9, b: 12 };\n\t\tassert.htmlEqual(target.innerHTML, '9 12 22 44 static');\n\n\t\tcomponent.obj = { b: 12 };\n\t\tassert.htmlEqual(target.innerHTML, 'undefined 12 22 44 static');\n\n\t\tcomponent.other = { a: 'x', d: 'y', e: 'z' };\n\t\tassert.htmlEqual(target.innerHTML, 'x 12 22 y static');\n\n\t\tcomponent.other = null;\n\t\tassert.htmlEqual(target.innerHTML, 'undefined 12 22 44 static');\n\n\t\tcomponent.obj = undefined;\n\t\tassert.htmlEqual(target.innerHTML, 'undefined undefined 22 44 static');\n\t}\n};\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/component-slot-spread/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-named/Nested.svelte",
 "content": "<script>\n\texport let base;\n\texport let own;\n</script>\n\n<slot name=\"before\" {...own} />\n<slot {...base} />\n<slot name=\"after\" {...own} />\n<slot name=\"attribute\" a=\"attribute\" />\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/component-slot-spread-named/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-named/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\n\texport let base;\n\texport let own;\n</script>\n\n<Nested {base} {own} let:a let:b>\n\t<p slot=\"before\" let:a let:b>{a} {b}</p>\n\t<p>{a} {b}</p>\n\t<p slot=\"after\" let:a let:b>{a} {b}</p>\n\t<p slot=\"attribute\" let:a let:b>{a} {b}</p>\n</Nested>\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/component-slot-spread-named/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-named/_config.js",
 "content": "// named slots inherit the values of the default slot, but their own values win\nexport default {\n\tprops: {\n\t\tbase: { a: 1, b: 2 },\n\t\town: { a: 3 }\n\t},\n\n\thtml: `\n\t\t<p slot=\"before\">3 2</p>\n\t\t<p>1 2</p>\n\t\t<p slot=\"after\">3 2</p>\n\t\t<p slot=\"attribute\">attribute 2</p>\n\t`,\n\n\ttest({ assert, target, component }) {\n\t\tcomponent.base = { a: 4, b: 5 };\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p slot=\"before\">3 5</p>\n\t\t\t<p>4 5</p>\n\t\t\t<p slot=\"after\">3 5</p>\n\t\t\t<p slot=\"attribute\">attribute 5</p>\n\t\t`);\n\n\t\tcomponent.own = { b: 6 };\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p slot=\"before\">4 6</p>\n\t\t\t<p>4 5</p>\n\t\t\t<p slot=\"after\">4 6</p>\n\t\t\t<p slot=\"attribute\">attribute 5</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 17**

~~~
Created test/runtime/samples/component-slot-spread-named/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-context/List.svelte",
 "content": "<script>\n\texport let items;\n\n\tconst decorate = item => ({ label: `#${item.id}` });\n</script>\n\n{#each items as item}\n\t<slot {...item} {...decorate(item)} />\n{/each}\n"
}
~~~

**Result 18**

~~~
Created test/runtime/samples/component-slot-spread-context/List.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-context/Forward.svelte",
 "content": "<script>\n\timport List from './List.svelte';\n\n\texport let items;\n</script>\n\n<List {items} let:id let:label let:data>\n\t<slot {...{ id, label }} {data} />\n</List>\n"
}
~~~

**Result 19**

~~~
Created test/runtime/samples/component-slot-spread-context/Forward.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-context/main.svelte",
 "content": "<script>\n\timport Forward from './Forward.svelte';\n\timport List from './List.svelte';\n\n\texport let items;\n</script>\n\n<Forward {items} let:id let:label let:data={{ text }}>\n\t<p>{id} {label} {text}</p>\n</Forward>\n\n<List {items} let:data={{ text }}>\n\t<b>{text}</b>\n</List>\n"
}
~~~

**Result 20**

~~~
Created test/runtime/samples/component-slot-spread-context/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "test/runtime/samples/component-slot-spread-context/_config.js",
 "content": "// spreading each block contexts and `let:` values, and destructuring the result\nexport default {\n\tprops: {\n\t\titems: [\n\t\t\t{ id: 1, data: { text: 'one' } },\n\t\t\t{ id: 2, data: { text: 'two' } }\n\t\t]\n\t},\n\n\thtml: `\n\t\t<p>1 #1 one</p>\n\t\t<p>2 #2 two</p>\n\t\t<b>one</b>\n\t\t<b>two</b>\n\t`,\n\n\ttest({ assert, target, component }) {\n\t\tcomponent.items = [\n\t\t\t{ id: 1, data: { text: 'uno' } },\n\t\t\t{ id: 3, data: { text: 'tres' } },\n\t\t\t{ id: 4, data: { text: 'cuatro' } }\n\t\t];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>1 #1 uno</p>\n\t\t\t<p>3 #3 tres</p>\n\t\t\t<p>4 #4 cuatro</p>\n\t\t\t<b>uno</b>\n\t\t\t<b>tres</b>\n\t\t\t<b>cuatro</b>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 21**

~~~
Created test/runtime/samples/component-slot-spread-context/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/Nested.svelte",
 "content": "<script>\n\texport let obj;\n\texport let plain;\n</script>\n\n<slot {...obj} {plain} />\n"
}
~~~

**Result 22**

~~~
Created test/runtime/samples/bitmask-overflow-slot-spread/Nested.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. create

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/Overflow.svelte",
 "content": "<script>\n\tlet [_0, _1, _2, _3, _4, _5, _6, _7, _8, _9, _10, _11, _12, _13, _14, _15, _16, _17, _18, _19, _20, _21, _22, _23, _24, _25, _26, _27, _28, _29, _30, _31, _32] = Array(33).fill('');\n\n\texport let obj;\n\texport let plain;\n\n\texport function touch() {\n\t\t_0 = _32 = '!';\n\t}\n</script>\n\n<slot {...obj} {plain} />\n{_0}{_1}{_2}{_3}{_4}{_5}{_6}{_7}{_8}{_9}{_10}{_11}{_12}{_13}{_14}{_15}{_16}{_17}{_18}{_19}{_20}{_21}{_22}{_23}{_24}{_25}{_26}{_27}{_28}{_29}{_30}{_31}{_32}\n"
}
~~~

**Result 23**

~~~
Created test/runtime/samples/bitmask-overflow-slot-spread/Overflow.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. create

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/main.svelte",
 "content": "<script>\n\timport Nested from './Nested.svelte';\n\timport Overflow from './Overflow.svelte';\n\timport Small from './Small.svelte';\n\n\tlet [_0, _1, _2, _3, _4, _5, _6, _7, _8, _9, _10, _11, _12, _13, _14, _15, _16, _17, _18, _19, _20, _21, _22, _23, _24, _25, _26, _27, _28, _29, _30, _31, _32] = Array(33).fill('');\n\n\texport let obj;\n\texport let plain;\n\texport let last = 'last';\n\n\texport function touch() {\n\t\t_0 = _32 = '!';\n\t}\n</script>\n\n<Nested {obj} {plain} let:a let:b let:plain>\n\t<p>{a} {b} {plain} {last}</p>\n</Nested>\n<Overflow {obj} {plain} let:a let:b let:plain>\n\t<p>{a} {b} {plain} {last}</p>\n</Overflow>\n<Small {obj} {plain} {last} />\n{_0}{_1}{_2}{_3}{_4}{_5}{_6}{_7}{_8}{_9}{_10}{_11}{_12}{_13}{_14}{_15}{_16}{_17}{_18}{_19}{_20}{_21}{_22}{_23}{_24}{_25}{_26}{_27}{_28}{_29}{_30}{_31}{_32}\n"
}
~~~

**Result 24**

~~~
Created test/runtime/samples/bitmask-overflow-slot-spread/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. create

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/Small.svelte",
 "content": "<script>\n\timport Overflow from './Overflow.svelte';\n\n\texport let obj;\n\texport let plain;\n\texport let last;\n</script>\n\n<Overflow {obj} {plain} let:a let:b let:plain>\n\t<p>{a} {b} {plain} {last}</p>\n</Overflow>\n"
}
~~~

**Result 25**

~~~
Created test/runtime/samples/bitmask-overflow-slot-spread/Small.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. create

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/_config.js",
 "content": "// overflow bitmask (in the parent, the child, both) + slot with spread\nconst p = text => `<p>${text}</p>`.repeat(3);\n\nexport default {\n\tprops: {\n\t\tobj: { a: 1, b: 2 },\n\t\tplain: 3\n\t},\n\n\thtml: p('1 2 3 last'),\n\n\ttest({ assert, target, component }) {\n\t\tcomponent.obj = { a: 4, b: 5 };\n\t\tassert.htmlEqual(target.innerHTML, p('4 5 3 last'));\n\n\t\tcomponent.obj = { b: 6 };\n\t\tassert.htmlEqual(target.innerHTML, p('undefined 6 3 last'));\n\n\t\tcomponent.plain = 7;\n\t\tassert.htmlEqual(target.innerHTML, p('undefined 6 7 last'));\n\n\t\tcomponent.last = 'end';\n\t\tassert.htmlEqual(target.innerHTML, p('undefined 6 7 end'));\n\n\t\tcomponent.$set({ obj: { a: 8, b: 9 }, last: 'fin' });\n\t\tassert.htmlEqual(target.innerHTML, p('8 9 7 fin'));\n\t}\n};\n"
}
~~~

**Result 26**

~~~
Created test/runtime/samples/bitmask-overflow-slot-spread/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. create

~~~
{
 "path": "test/validator/samples/component-slot-directive/input.svelte",
 "content": "<slot {...$$props} on:click></slot>\n"
}
~~~

**Result 27**

~~~
Created test/validator/samples/component-slot-directive/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. create

~~~
{
 "path": "test/validator/samples/component-slot-directive/errors.json",
 "content": "[{\n\t\"code\": \"invalid-slot-directive\",\n\t\"message\": \"<slot> cannot have directives\",\n\t\"start\": {\n\t\t\"line\": 1,\n\t\t\"column\": 19,\n\t\t\"character\": 19\n\t},\n\t\"end\": {\n\t\t\"line\": 1,\n\t\t\"column\": 27,\n\t\t\"character\": 27\n\t},\n\t\"pos\": 19\n}]\n"
}
~~~

**Result 28**

~~~
Created test/validator/samples/component-slot-directive/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. bash

~~~
{
 "command": "npx mocha -g \"slot-spread|component-slot-directive\" 2>&1 | grep -v \"^\\s*at \" | grep -n \"✓\\|passing\\|failing\\|cannot have\\|[0-9])\" | head -60",
 "timeout_s": 300
}
~~~

**Result 29**

~~~
exit code 0, 9.5s
4:failed to generate output: <slot> cannot have directives
5:failed to generate output: <slot> cannot have directives
52:   45:             if (dirty & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
72:   65:                         ({ a, b, plain }) => (a ? 8 : 0) | (b ? 16 : 0) | (plain ? 4 : 0)
89:   82:             if (dirty & /*obj*/ 1) overflow$_changes$.obj = /*obj*/ ctx[0];
90:   83:             if (dirty & /*plain*/ 4) overflow$_changes$.plain = /*plain*/ ctx[2];
92:   85:             if (dirty & /*$$scope, last, plain, b, a*/ 62) {
211:   47:             if (dirty[0] & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
219:   55: // (20:0) <Overflow {obj} {plain} let:a let:b let:plain>
258:   94:             if (dirty[0] & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
316:  152:                         ({ a, b, plain }) => [plain ? 4 : 0, (a ? 64 : 0) | (b ? 128 : 0)]
331:  167:                         ({ a, b, plain }) => [plain ? 4 : 0, (a ? 64 : 0) | (b ? 128 : 0)]
432:  268:             if (dirty[0] & /*obj*/ 1) nested$_changes$.obj = /*obj*/ ctx[0];
433:  269:             if (dirty[0] & /*plain*/ 4) nested$_changes$.plain = /*plain*/ ctx[2];
435:  271:             if (dirty[0] & /*last, plain*/ 6 | dirty[1] & /*$$scope, b, a*/ 448) {
441:  277:             if (dirty[0] & /*obj*/ 1) overflow$_changes$.obj = /*obj*/ ctx[0];
442:  278:             if (dirty[0] & /*plain*/ 4) overflow$_changes$.plain = /*plain*/ ctx[2];
444:  280:             if (dirty[0] & /*last, plain*/ 6 | dirty[1] & /*$$scope, b, a*/ 448) {
450:  286:             if (dirty[0] & /*obj*/ 1) small$_changes$.obj = /*obj*/ ctx[0];
451:  287:             if (dirty[0] & /*plain*/ 4) small$_changes$.plain = /*plain*/ ctx[2];
452:  288:             if (dirty[0] & /*last*/ 2) small$_changes$.last = /*last*/ ctx[1];
454:  290:             if (!current || dirty[0] & /*_0*/ 8) set_data$(t3$, /*_0*/ ctx[3]);
455:  291:             if (!current || dirty[0] & /*_32*/ 16) set_data$(t35$, /*_32*/ ctx[4]);
549:  385:     ] = Array(33).fill("");
646:failed to generate output: <slot> cannot have directives
647:failed to generate output: <slot> cannot have directives
694:   45:             if (dirty & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
714:   65:                         ({ a, b, plain }) => (a ? 8 : 0) | (b ? 16 : 0) | (plain ? 4 : 0)
731:   82:             if (dirty & /*obj*/ 1) overflow$_changes$.obj = /*obj*/ ctx[0];
732:   83:             if (dirty & /*plain*/ 4) overflow$_changes$.plain = /*plain*/ ctx[2];
734:   85:             if (dirty & /*$$scope, last, plain, b, a*/ 62) {
853:   47:             if (dirty[0] & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
861:   55: // (20:0) <Overflow {obj} {plain} let:a let:b let:plain>
900:   94:             if (dirty[0] & /*last*/ 2) set_data$(t6$, /*last*/ ctx[1]);
958:  152:                         ({ a, b, plain }) => [plain ? 4 : 0, (a ? 64 : 0) | (b ? 128 : 0)]
973:  167:                         ({ a, b, plain }) => [plain ? 4 : 0, (a ? 64 : 0) | (b ? 128 : 0)]
1074:  268:             if (dirty[0] & /*obj*/ 1) nested$_changes$.obj = /*obj*/ ctx[0];
1075:  269:             if (dirty[0] & /*plain*/ 4) nested$_changes$.plain = /*plain*/ ctx[2];
1077:  271:             if (dirty[0] & /*last, plain*/ 6 | dirty[1] & /*$$scope, b, a*/ 448) {
1083:  277:             if (dirty[0] & /*obj*/ 1) overflow$_changes$.obj = /*obj*/ ctx[0];
1084:  278:             if (dirty[0] & /*plain*/ 4) overflow$_changes$.plain = /*plain*/ ctx[2];
1086:  280:             if (dirty[0] & /*last, plain*/ 6 | dirty[1] & /*$$scope, b, a*/ 448) {
1092:  286:             if (dirty[0] & /*obj*/ 1) small$_changes$.obj = /*obj*/ ctx[0];
1093:  287:             if (dirty[0] & /*plain*/ 4) small$_changes$.plain = /*plain*/ ctx[2];
1094:  288:             if (dirty[0] & /*last*/ 2) small$_changes$.last = /*last*/ ctx[1];
1096:  290:             if (!current || dirty[0] & /*_0*/ 8) set_data$(t3$, /*_0*/ ctx[3]);
1097:  291:             if (!current || dirty[0] & /*_32*/ 16) set_data$(t35$, /*_32*/ ctx[4]);
1191:  385:     ] = Array(33).fill("");
1288:    1) bitmask-overflow-slot-spread
1289:    2) bitmask-overflow-slot-spread (with hydration)
1290:failed to generate output: <slot> cannot have directives
1373:   81:                         ({ a, b, c, d, e }) => (a ? 16 : 0) | (b ? 32 : 0) | (c ? 4 : 0) | (d ? 8 : 0) | (e ? 64 : 0)
1390:   98:             if (dirty & /*obj*/ 1) nested$_changes$.obj = /*obj*/ ctx[0];
1391:   99:             if (dirty & /*other*/ 2) nested$_changes$.other = /*other*/ ctx[1];
1392:  100:             if (dirty & /*c*/ 4) nested$_changes$.c = /*c*/ ctx[2];
1393:  101:             if (dirty & /*d*/ 8) nested$_changes$.d = /*d*/ ctx[3];
1395:  103:             if (dirty & /*$$scope, e, d, c, b, a*/ 252) {
1477:failed to generate output: <slot> cannot have directives
1560:   81:                         ({ a, b, c, d, e }) => (a ? 16 : 0) | (b ? 32 : 0) | (c ? 4 : 0) | (d ? 8 : 0) | (e ? 64 : 0)
1577:   98:             if (dirty & /*obj*/ 1) nested$_changes$.obj = /*obj*/ ctx[0];

~~~

#### 30. edit

~~~
{
 "path": "src/compiler/compile/nodes/Slot.ts",
 "old": "\tvalues: Map<string, Attribute> = new Map();",
 "new": "\tvalues: Map<string, Attribute> = new Map(); // in order of precedence, later values win"
}
~~~

**Result 30**

~~~
Edited src/compiler/compile/nodes/Slot.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "src/compiler/compile/nodes/Slot.ts",
 "old": "\t\t\tif (attr.type !== 'Attribute') {",
 "new": "\t\t\tif (attr.type === 'Spread') {\n\t\t\t\t// spreads have no name, so key them by position. this can't\n\t\t\t\t// clash, as attribute names are not allowed to start with a dot\n\t\t\t\tthis.values.set(`...${attr.start}`, new Attribute(component, this, scope, attr));\n\t\t\t\treturn;\n\t\t\t}\n\n\t\t\tif (attr.type !== 'Attribute') {"
}
~~~

**Result 31**

~~~
Edited src/compiler/compile/nodes/Slot.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "src/compiler/compile/nodes/Slot.ts",
 "old": "\t\t\tcomponent.slots.forEach((slot) => {\n\t\t\t\tthis.values.forEach((attribute, name) => {\n\t\t\t\t\tif (!slot.values.has(name)) {\n\t\t\t\t\t\tslot.values.set(name, attribute);\n\t\t\t\t\t}\n\t\t\t\t});\n\t\t\t});\n\t\t} else if (component.slots.has('default')) {\n\t\t\t// otherwise, go the other way — inherit values from\n\t\t\t// a previously encountered default slot\n\t\t\tconst default_slot = component.slots.get('default');\n\t\t\tdefault_slot.values.forEach((attribute, name) => {\n\t\t\t\tif (!this.values.has(name)) {\n\t\t\t\t\tthis.values.set(name, attribute);\n\t\t\t\t}\n\t\t\t});\n\t\t}\n\n\t\tcomponent.slots.set(this.slot_name, this);\n\t}",
 "new": "\t\t\tcomponent.slots.forEach((slot) => slot.inherit_values(this));\n\t\t} else if (component.slots.has('default')) {\n\t\t\t// otherwise, go the other way — inherit values from\n\t\t\t// a previously encountered default slot\n\t\t\tthis.inherit_values(component.slots.get('default'));\n\t\t}\n\n\t\tcomponent.slots.set(this.slot_name, this);\n\t}\n\n\tinherit_values(slot: Slot) {\n\t\tconst values: Map<string, Attribute> = new Map();\n\n\t\t// inherited values go first, so that they never override our own\n\t\tslot.values.forEach((attribute, name) => {\n\t\t\tif (!this.values.has(name)) values.set(name, attribute);\n\t\t});\n\t\tthis.values.forEach((attribute, name) => values.set(name, attribute));\n\n\t\tthis.values = values;\n\t}"
}
~~~

**Result 32**

~~~
Edited src/compiler/compile/nodes/Slot.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "src/compiler/compile/utils/get_slot_data.ts",
 "old": "\treturn {\n\t\ttype: 'ObjectExpression',\n\t\tproperties: Array.from(values.values())\n\t\t\t.filter(attribute => attribute.name !== 'name')\n\t\t\t.map(attribute => {\n\t\t\t\tconst value = get_value(block, attribute);\n\t\t\t\treturn p`${attribute.name}: ${value}`;\n\t\t\t})\n\t};\n}",
 "new": "\tconst object = () => ({ type: 'ObjectExpression', properties: [] } as ObjectExpression);\n\n\t// consecutive attributes share an object, which gets merged with any spread values\n\tlet properties = object();\n\tconst levels: Expression[] = [properties];\n\n\tvalues.forEach(attribute => {\n\t\tif (attribute.name === 'name') return;\n\n\t\tif (attribute.is_spread) {\n\t\t\tconst { expression } = attribute;\n\t\t\tlevels.push((block ? expression.manipulate(block) : expression.node) as Expression);\n\t\t\tproperties = null;\n\t\t} else {\n\t\t\tif (!properties) levels.push(properties = object());\n\t\t\tproperties.properties.push(p`${attribute.name}: ${get_value(block, attribute)}` as Property);\n\t\t}\n\t});\n\n\treturn levels.reduce((lhs, rhs) => x`@assign(${lhs}, ${rhs})` as Expression);\n}"
}
~~~

**Result 33**

~~~
Edited src/compiler/compile/utils/get_slot_data.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "src/compiler/compile/utils/get_slot_data.ts",
 "old": "import Block from '../render_dom/Block';\n",
 "new": "import Block from '../render_dom/Block';\nimport { Expression, ObjectExpression, Property } from 'estree';\n"
}
~~~

**Result 34**

~~~
Edited src/compiler/compile/utils/get_slot_data.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "\t\tlet get_slot_context_fn;\n\n\t\tif",
 "new": "\t\tlet get_slot_context_fn;\n\t\tconst spread_dependencies: Set<string> = new Set();\n\n\t\tif"
}
~~~

**Result 35**

~~~
Edited src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "\t\t\tthis.node.values.forEach(attribute => {\n\t\t\t\tattribute.chunks.forEach(",
 "new": "\t\t\tthis.node.values.forEach(attribute => {\n\t\t\t\tif (attribute.is_spread) {\n\t\t\t\t\tattribute.dependencies.forEach((name) => {\n\t\t\t\t\t\tif (this.is_dependency_dynamic(name)) spread_dependencies.add(name);\n\t\t\t\t\t});\n\t\t\t\t\treturn;\n\t\t\t\t}\n\n\t\t\t\tattribute.chunks.forEach("
}
~~~

**Result 36**

~~~
Edited src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "\t\tconst slot_update = b`\n\t\t\tif (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {\n\t\t\t\t@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});\n\t\t\t}\n\t\t`;",
 "new": "\t\tconst slot_update = spread_dependencies.size > 0\n\t\t\t? b`\n\t\t\t\tif (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {\n\t\t\t\t\t@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn}, ${renderer.dirty(Array.from(spread_dependencies))});\n\t\t\t\t}\n\t\t\t`\n\t\t\t: b`\n\t\t\t\tif (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {\n\t\t\t\t\t@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});\n\t\t\t\t}\n\t\t\t`;"
}
~~~

**Result 37**

~~~
Edited src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 38. view

~~~
{
 "path": "src/runtime/internal/utils.ts",
 "start": 74,
 "end": 120
}
~~~

**Result 38**

~~~
src/runtime/internal/utils.ts, lines 74-120 of 163
74
75	export function create_slot(definition, ctx, $$scope, fn) {
76		if (definition) {
77			const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
78			return definition[0](slot_ctx);
79		}
80	}
81
82	export function get_slot_context(definition, ctx, $$scope, fn) {
83		return definition[1] && fn
84			? assign($$scope.ctx.slice(), definition[1](fn(ctx)))
85			: $$scope.ctx;
86	}
87
88	export function get_slot_changes(definition, $$scope, dirty, fn) {
89		if (definition[2] && fn) {
90			const lets = definition[2](fn(dirty));
91
92			if ($$scope.dirty === undefined) {
93				return lets;
94			}
95
96			if (typeof lets === 'object') {
97				const merged = [];
98				const len = Math.max($$scope.dirty.length, lets.length);
99				for (let i = 0; i < len; i += 1) {
100					merged[i] = $$scope.dirty[i] | lets[i];
101				}
102
103				return merged;
104			}
105
106			return $$scope.dirty | lets;
107		}
108
109		return $$scope.dirty;
110	}
111
112	export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
113		const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
114		if (slot_changes) {
115			const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
116			slot.p(slot_context, slot_changes);
117		}
118	}
119
120	export function exclude_internal_props(props) {
~~~

#### 39. edit

~~~
{
 "path": "src/runtime/internal/utils.ts",
 "old": "export function exclude_internal_props(props) {",
 "new": "export function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn, spread_changed) {\n\tif (!spread_changed || !slot_definition[1]) {\n\t\treturn update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn);\n\t}\n\n\t// we can't know which keys were added to, changed in or removed from the\n\t// spread value, so all of the `let:` values have to be considered dirty\n\tconst lets = slot_definition[1](get_slot_context_fn(ctx));\n\tlet slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);\n\n\tfor (const key in lets) {\n\t\tconst i = +key;\n\t\tif (typeof slot_changes === 'object') {\n\t\t\tslot_changes[(i / 31) | 0] |= 1 << (i % 31);\n\t\t} else {\n\t\t\tslot_changes |= 1 << i;\n\t\t}\n\t}\n\n\tslot.p(assign($$scope.ctx.slice(), lets), slot_changes);\n}\n\nexport function exclude_internal_props(props) {"
}
~~~

**Result 39**

~~~
Edited src/runtime/internal/utils.ts (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts",
 "old": "\t\tif (l.names.length > 1) {\n\t\t\t// more than one, probably destructuring",
 "new": "\t\tif (l.value && l.value.type !== 'Identifier') {\n\t\t\t// destructuring — the names are dirty if the value as a whole is"
}
~~~

**Result 40**

~~~
Edited src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts (1 replacement(s)).
~~~

#### 41. bash

~~~
{
 "command": "npx rollup -c 2>&1 | grep -i \"error\\|TS[0-9]\" ; npx mocha -g \"slot|validat|js \" 2>&1 | grep -v \"^\\s*at \" | tail -60; npm run tsd 2>&1 | tail; grep -rn \"Slot\" test/js/samples -l | head",
 "timeout_s": 600
}
~~~

**Result 41**

~~~
exit code 0, 52.3s
      -6
      +fin</p><p>8
      +9
       7
      -end</p><p>undefined
      -6
      +fin</p><p>8
      +9
       7
      -end</p>
      +fin</p>


  cmd-click: test/runtime/samples/bitmask-overflow-slot-spread/main.svelte

  3) runtime
       bitmask-overflow-slot-spread (with hydration):
     Error: skipping test, already failed

  4) runtime
       component-slot-spread-own-props :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<p>/a\n' +
  'B\n' +
  '1</p><a href="/a"><p>undefined\n' +
  'B\n' +
  '1</p></a><a href="/a">fallback\n' +
  'B</a>'

should loosely deep-equal

'<p>/c\n' +
  'B\n' +
  '2</p><a href="/c"><p>undefined\n' +
  'B\n' +
  '2</p></a><a href="/c">fallback\n' +
  'B</a>'
      + expected - actual

      -<p>/a
      +<p>/c
       B
      -1</p><a href="/a"><p>undefined
      +2</p><a href="/c"><p>undefined
       B
      -1</p></a><a href="/a">fallback
      +2</p></a><a href="/c">fallback
       B</a>


  cmd-click: test/runtime/samples/component-slot-spread-own-props/main.svelte

  5) runtime
       component-slot-spread-own-props (with hydration):
     Error: skipping test, already failed




> svelte@3.29.7 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly


~~~

#### 42. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts",
 "old": "block.get_unique_name(l.names.join('_')).name;",
 "new": "block.get_unique_name(l.names.join('_') || 'value').name;"
}
~~~

**Result 42**

~~~
Edited src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/_config.js",
 "old": "\ttest({ assert, target, component }) {",
 "new": "\tasync test({ assert, target, component }) {"
}
~~~

**Result 43**

~~~
Edited test/runtime/samples/bitmask-overflow-slot-spread/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 44. edit

~~~
{
 "path": "test/runtime/samples/bitmask-overflow-slot-spread/_config.js",
 "old": "\t\tcomponent.$set(",
 "new": "\t\tawait component.$set("
}
~~~

**Result 44**

~~~
Edited test/runtime/samples/bitmask-overflow-slot-spread/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 45. edit

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/_config.js",
 "old": "\ttest({ assert, component, target }) {",
 "new": "\tasync test({ assert, component, target }) {"
}
~~~

**Result 45**

~~~
Edited test/runtime/samples/component-slot-spread-own-props/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 46. edit

~~~
{
 "path": "test/runtime/samples/component-slot-spread-own-props/_config.js",
 "old": "\t\tcomponent.$set(",
 "new": "\t\tawait component.$set("
}
~~~

**Result 46**

~~~
Edited test/runtime/samples/component-slot-spread-own-props/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 47. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Fix setting reactive dependencies which don't",
 "new": "* Support spreading props into a slot with `<slot {...props}>` ([#5456](https://github.com/sveltejs/svelte/issues/5456))\n* Fix setting reactive dependencies which don't"
}
~~~

**Result 47**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "site/content/docs/02-template-syntax.md",
 "old": "and `<slot {item}>` is equivalent to `<slot item={item}>`.\n",
 "new": "and `<slot {item}>` is equivalent to `<slot item={item}>`. Values can also be [spread](docs#Attributes_and_props) — `<slot {...$$props}>` passes on all the props that were passed to the component.\n"
}
~~~

**Result 48**

~~~
Edited site/content/docs/02-template-syntax.md (1 replacement(s)).
~~~

#### 49. bash

~~~
{
 "command": "grep -rno \"docs#[A-Za-z_]*\" site/content/docs | sort -u -t: -k3 | head -40\nnpx rollup -c 2>&1 | grep -i \"error\\|TS[0-9]\" ; npx mocha 2>&1 | grep -v \"^\\s*at \" | sed -n '/passing/,$p' | head -60; git status --short; cat test/runtime/samples/component-slot-spread-named/_output/normal/Nested.js | sed -n '/create_fragment/,/^}/p' | head -150; git log --all --oneline -S'#5456' | head -3\ncat > /tmp/s.js <<'E'\nconst {compile}=require('/testbed/compiler.js');\nconsole.log(compile('<slot {...$$props} a=\"1\"/>',{generate:'ssr'}).js.code);\nconsole.log(compile('<slot {...{a:1}}/>').js.code);\nE\nnode /tmp/s.js; npx eslint src --ext .ts 2>&1 | tail",
 "timeout_s": 900
}
~~~

**Result 49**

~~~
exit code 0, 112.2s
site/content/docs/03-run-time.md:241:docs#
site/content/docs/01-component-format.md:31:docs#Attributes_and_props
site/content/docs/02-template-syntax.md:901:docs#Client
site/content/docs/02-template-syntax.md:1120:docs#Custom_animation_functions
site/content/docs/03-run-time.md:23:docs#Server
site/content/docs/03-run-time.md:243:docs#Store_contract
site/content/docs/03-run-time.md:786:docs#animate_fn
site/content/docs/02-template-syntax.md:1227:docs#createEventDispatcher
site/content/docs/03-run-time.md:239:docs#derived
site/content/docs/02-template-syntax.md:1118:docs#each
site/content/docs/03-run-time.md:209:docs#on_component_event
site/content/docs/03-run-time.md:239:docs#readable
site/content/docs/02-template-syntax.md:1120:docs#svelte_animate
site/content/docs/01-component-format.md:47:docs#svelte_compile
site/content/docs/03-run-time.md:429:docs#svelte_easing
site/content/docs/03-run-time.md:999:docs#svelte_options
site/content/docs/03-run-time.md:1073:docs#svelte_register
site/content/docs/01-component-format.md:150:docs#svelte_store
site/content/docs/03-run-time.md:548:docs#transition_fn
site/content/docs/03-run-time.md:520:docs#tweened
site/content/docs/03-run-time.md:239:docs#writable
  3156 passing (1m)
  23 pending
  1 failing

  1) custom-elements
       "before all" hook for "$$props":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md




 M CHANGELOG.md
 M package-lock.json
 M package.json
 M site/content/docs/02-template-syntax.md
 M src/compiler/compile/nodes/Slot.ts
 M src/compiler/compile/render_dom/wrappers/Slot.ts
 M src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts
 M src/compiler/compile/utils/get_slot_data.ts
 M src/runtime/internal/utils.ts
?? test/runtime/samples/bitmask-overflow-slot-spread/
?? test/runtime/samples/component-slot-spread-context/
?? test/runtime/samples/component-slot-spread-named/
?? test/runtime/samples/component-slot-spread-own-props/
?? test/runtime/samples/component-slot-spread/
?? test/validator/samples/component-slot-directive/
function create_fragment(ctx) {
	let t0$;
	let t1$;
	let t2$;
	let current;
	const before_slot_template$ = /*#slots*/ ctx[3].before;
	const before_slot$ = create_slot$(before_slot_template$, ctx, /*$$scope*/ ctx[2], get_before_slot_context$);
	const default_slot_template$ = /*#slots*/ ctx[3].default;
	const default_slot$ = create_slot$(default_slot_template$, ctx, /*$$scope*/ ctx[2], get_default_slot_context$);
	const after_slot_template$ = /*#slots*/ ctx[3].after;
	const after_slot$ = create_slot$(after_slot_template$, ctx, /*$$scope*/ ctx[2], get_after_slot_context$);
	const attribute_slot_template$ = /*#slots*/ ctx[3].attribute;
	const attribute_slot$ = create_slot$(attribute_slot_template$, ctx, /*$$scope*/ ctx[2], get_attribute_slot_context$);

	return {
		c() {
			if (before_slot$) before_slot$.c();
			t0$ = space$();
			if (default_slot$) default_slot$.c();
			t1$ = space$();
			if (after_slot$) after_slot$.c();
			t2$ = space$();
			if (attribute_slot$) attribute_slot$.c();
		},
		m(target, anchor) {
			if (before_slot$) {
				before_slot$.m(target, anchor);
			}

			insert$(target, t0$, anchor);

			if (default_slot$) {
				default_slot$.m(target, anchor);
			}

			insert$(target, t1$, anchor);

			if (after_slot$) {
				after_slot$.m(target, anchor);
			}

			insert$(target, t2$, anchor);

			if (attribute_slot$) {
				attribute_slot$.m(target, anchor);
			}

			current = true;
		},
		p(ctx, [dirty]) {
			if (before_slot$) {
				if (before_slot$.p && dirty & /*$$scope, base, own*/ 7) {
					update_slot_spread$(before_slot$, before_slot_template$, ctx, /*$$scope*/ ctx[2], dirty, get_before_slot_changes$, get_before_slot_context$, dirty & /*base, own*/ 3);
				}
			}

			if (default_slot$) {
				if (default_slot$.p && dirty & /*$$scope, base*/ 5) {
					update_slot_spread$(default_slot$, default_slot_template$, ctx, /*$$scope*/ ctx[2], dirty, get_default_slot_changes$, get_default_slot_context$, dirty & /*base*/ 1);
				}
			}

			if (after_slot$) {
				if (after_slot$.p && dirty & /*$$scope, base, own*/ 7) {
					update_slot_spread$(after_slot$, after_slot_template$, ctx, /*$$scope*/ ctx[2], dirty, get_after_slot_changes$, get_after_slot_context$, dirty & /*base, own*/ 3);
				}
			}

			if (attribute_slot$) {
				if (attribute_slot$.p && dirty & /*$$scope, base*/ 5) {
					update_slot_spread$(attribute_slot$, attribute_slot_template$, ctx, /*$$scope*/ ctx[2], dirty, get_attribute_slot_changes$, get_attribute_slot_context$, dirty & /*base*/ 1);
				}
			}
		},
		i(local) {
			if (current) return;
			transition_in$(before_slot$, local);
			transition_in$(default_slot$, local);
			transition_in$(after_slot$, local);
			transition_in$(attribute_slot$, local);
			current = true;
		},
		o(local) {
			transition_out$(before_slot$, local);
			transition_out$(default_slot$, local);
			transition_out$(after_slot$, local);
			transition_out$(attribute_slot$, local);
			current = false;
		},
		d(detaching) {
			if (before_slot$) before_slot$.d(detaching);
			if (detaching) detach$(t0$);
			if (default_slot$) default_slot$.d(detaching);
			if (detaching) detach$(t1$);
			if (after_slot$) after_slot$.d(detaching);
			if (detaching) detach$(t2$);
			if (attribute_slot$) attribute_slot$.d(detaching);
		}
	};
}
		init$(this, options, instance$, create_fragment, safe_not_equal$, { base: 0, own: 1 });
	}

	get base() {
		return this.$$.ctx[0];
	}

	set base(base) {
		this.$set({ base });
		flush$();
	}

	get own() {
		return this.$$.ctx[1];
	}

	set own(own) {
		this.$set({ own });
		flush$();
	}
}
/* generated by Svelte v3.29.7 */
import { assign, create_ssr_component } from "svelte/internal";

const Component = create_ssr_component(($$result, $$props, $$bindings, slots) => {
	return `${slots.default
	? slots.default(assign(assign({}, $$props), { a: "1" }))
	: ``}`;
});

export default Component;
/* generated by Svelte v3.29.7 */
import {
	SvelteComponent,
	assign,
	create_slot,
	init,
	safe_not_equal,
	transition_in,
	transition_out,
	update_slot
} from "svelte/internal";

const get_default_slot_changes = dirty => ({});
const get_default_slot_context = ctx => assign({}, { a: 1 });

function create_fragment(ctx) {
	let current;
	const default_slot_template = /*#slots*/ ctx[1].default;
	const default_slot = create_slot(default_slot_template, ctx, /*$$scope*/ ctx[0], get_default_slot_context);

	return {
		c() {
			if (default_slot) default_slot.c();
		},
		m(target, anchor) {
			if (default_slot) {
				default_slot.m(target, anchor);
			}

			current = true;
		},
		p(ctx, [dirty]) {
			if (default_slot) {
				if (default_slot.p && dirty & /*$$scope*/ 1) {
					update_slot(default_slot, default_slot_template, ctx, /*$$scope*/ ctx[0], dirty, get_default_slot_changes, get_default_slot_context);
				}
			}
		},
		i(local) {
			if (current) return;
			transition_in(default_slot, local);
			current = true;
		},
		o(local) {
			transition_out(default_slot, local);
			current = false;
		},
		d(detaching) {
			if (default_slot) default_slot.d(detaching);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let { $$slots: slots = {}, $$scope } = $$props;

	$$self.$$set = $$props => {
		if ("$$scope" in $$props) $$invalidate(0, $$scope = $$props.$$scope);
	};

	return [$$scope, slots];
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, {});
	}
}

export default Component;

~~~

#### 50. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": " with `<slot {...props}>` ([#5456](https://github.com/sveltejs/svelte/issues/5456))",
 "new": " with `<slot {...props}>`"
}
~~~

#### 51. bash

~~~
git diff -- src CHANGELOG.md site
~~~

**Result 50**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

**Result 51**

~~~
exit code 0, 0.3s
diff --git a/CHANGELOG.md b/CHANGELOG.md
index f1fc6249c..a398ca61f 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -3,6 +3,7 @@
 ## Unreleased

 * Add a typed `SvelteComponent` interface ([#5431](https://github.com/sveltejs/svelte/pull/5431))
+* Support spreading props into a slot with `<slot {...props}>`
 * Fix setting reactive dependencies which don't appear in the template to `undefined` ([#5538](https://github.com/sveltejs/svelte/issues/5538))
 * Support preprocessor sourcemaps during compilation ([#5584](https://github.com/sveltejs/svelte/pull/5584))
 * Fix ordering of elements when using `{#if}` inside `{#key}` ([#5680](https://github.com/sveltejs/svelte/issues/5680))
diff --git a/site/content/docs/02-template-syntax.md b/site/content/docs/02-template-syntax.md
index ac7ca7abf..6986f830f 100644
--- a/site/content/docs/02-template-syntax.md
+++ b/site/content/docs/02-template-syntax.md
@@ -1361,7 +1361,7 @@ Note that explicitly passing in an empty named slot will add that slot's name to

 Slots can be rendered zero or more times, and can pass values *back* to the parent using props. The parent exposes the values to the slot template using the `let:` directive.

-The usual shorthand rules apply — `let:item` is equivalent to `let:item={item}`, and `<slot {item}>` is equivalent to `<slot item={item}>`.
+The usual shorthand rules apply — `let:item` is equivalent to `let:item={item}`, and `<slot {item}>` is equivalent to `<slot item={item}>`. Values can also be [spread](docs#Attributes_and_props) — `<slot {...$$props}>` passes on all the props that were passed to the component.

 ```sv
 <!-- App.svelte -->
diff --git a/src/compiler/compile/nodes/Slot.ts b/src/compiler/compile/nodes/Slot.ts
index 87b6c1ea9..e7fd58d86 100644
--- a/src/compiler/compile/nodes/Slot.ts
+++ b/src/compiler/compile/nodes/Slot.ts
@@ -9,12 +9,19 @@ export default class Slot extends Element {
    name: string;
    children: INode[];
    slot_name: string;
-	values: Map<string, Attribute> = new Map();
+	values: Map<string, Attribute> = new Map(); // in order of precedence, later values win

    constructor(component: Component, parent: INode, scope: TemplateScope, info: any) {
        super(component, parent, scope, info);

        info.attributes.forEach(attr => {
+			if (attr.type === 'Spread') {
+				// spreads have no name, so key them by position. this can't
+				// clash, as attribute names are not allowed to start with a dot
+				this.values.set(`...${attr.start}`, new Attribute(component, this, scope, attr));
+				return;
+			}
+
            if (attr.type !== 'Attribute') {
                component.error(attr, {
                    code: 'invalid-slot-directive',
@@ -48,24 +55,25 @@ export default class Slot extends Element {
            // if this is the default slot, add our dependencies to any
            // other slots (which inherit our slot values) that were
            // previously encountered
-			component.slots.forEach((slot) => {
-				this.values.forEach((attribute, name) => {
-					if (!slot.values.has(name)) {
-						slot.values.set(name, attribute);
-					}
-				});
-			});
+			component.slots.forEach((slot) => slot.inherit_values(this));
        } else if (component.slots.has('default')) {
            // otherwise, go the other way — inherit values from
            // a previously encountered default slot
-			const default_slot = component.slots.get('default');
-			default_slot.values.forEach((attribute, name) => {
-				if (!this.values.has(name)) {
-					this.values.set(name, attribute);
-				}
-			});
+			this.inherit_values(component.slots.get('default'));
        }

        component.slots.set(this.slot_name, this);
    }
+
+	inherit_values(slot: Slot) {
+		const values: Map<string, Attribute> = new Map();
+
+		// inherited values go first, so that they never override our own
+		slot.values.forEach((attribute, name) => {
+			if (!this.values.has(name)) values.set(name, attribute);
+		});
+		this.values.forEach((attribute, name) => values.set(name, attribute));
+
+		this.values = values;
+	}
 }
diff --git a/src/compiler/compile/render_dom/wrappers/Slot.ts b/src/compiler/compile/render_dom/wrappers/Slot.ts
index 0746de323..7bb582b2c 100644
--- a/src/compiler/compile/render_dom/wrappers/Slot.ts
+++ b/src/compiler/compile/render_dom/wrappers/Slot.ts
@@ -83,6 +83,7 @@ export default class SlotWrapper extends Wrapper {

        let get_slot_changes_fn;
        let get_slot_context_fn;
+		const spread_dependencies: Set<string> = new Set();

        if (this.node.values.size > 0) {
            get_slot_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_changes`);
@@ -93,6 +94,13 @@ export default class SlotWrapper extends Wrapper {
            const dependencies = new Set();

            this.node.values.forEach(attribute => {
+				if (attribute.is_spread) {
+					attribute.dependencies.forEach((name) => {
+						if (this.is_dependency_dynamic(name)) spread_dependencies.add(name);
+					});
+					return;
+				}
+
                attribute.chunks.forEach(chunk => {
                    if ((chunk as Expression).dependencies) {
                        add_to_set(dependencies, (chunk as Expression).contextual_dependencies);
@@ -170,11 +178,17 @@ export default class SlotWrapper extends Wrapper {
            ? Array.from(this.fallback.dependencies).filter((name) => this.is_dependency_dynamic(name))
            : [];

-		const slot_update = b`
-			if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
-				@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
-			}
-		`;
+		const slot_update = spread_dependencies.size > 0
+			? b`
+				if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
+					@update_slot_spread(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn}, ${renderer.dirty(Array.from(spread_dependencies))});
+				}
+			`
+			: b`
+				if (${slot}.p && ${renderer.dirty(dynamic_dependencies)}) {
+					@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
+				}
+			`;
        const fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`
            if (${slot_or_fallback} && ${slot_or_fallback}.p && ${renderer.dirty(fallback_dynamic_dependencies)}) {
                ${slot_or_fallback}.p(#ctx, #dirty);
diff --git a/src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts b/src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts
index 2279c7c84..6de35ecba 100644
--- a/src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts
+++ b/src/compiler/compile/render_dom/wrappers/shared/get_slot_definition.ts
@@ -22,9 +22,9 @@ export function get_slot_definition(block: Block, scope: TemplateScope, lets: Le

    lets.forEach(l => {
        let value;
-		if (l.names.length > 1) {
-			// more than one, probably destructuring
-			const unique_name = block.get_unique_name(l.names.join('_')).name;
+		if (l.value && l.value.type !== 'Identifier') {
+			// destructuring — the names are dirty if the value as a whole is
+			const unique_name = block.get_unique_name(l.names.join('_') || 'value').name;
            value_map.set(l.value, unique_name);
            value = { type: 'Identifier', name: unique_name };
        } else {
diff --git a/src/compiler/compile/utils/get_slot_data.ts b/src/compiler/compile/utils/get_slot_data.ts
index c7f70aa48..bbbd0c3f9 100644
--- a/src/compiler/compile/utils/get_slot_data.ts
+++ b/src/compiler/compile/utils/get_slot_data.ts
@@ -2,17 +2,29 @@ import Attribute from '../nodes/Attribute';
 import { p, x } from 'code-red';
 import { string_literal } from './stringify';
 import Block from '../render_dom/Block';
+import { Expression, ObjectExpression, Property } from 'estree';

 export default function get_slot_data(values: Map<string, Attribute>, block: Block = null) {
-	return {
-		type: 'ObjectExpression',
-		properties: Array.from(values.values())
-			.filter(attribute => attribute.name !== 'name')
-			.map(attribute => {
-				const value = get_value(block, attribute);
-				return p`${attribute.name}: ${value}`;
-			})
-	};
+	const object = () => ({ type: 'ObjectExpression', properties: [] } as ObjectExpression);
+
+	// consecutive attributes share an object, which gets merged with any spread values
+	let properties = object();
+	const levels: Expression[] = [properties];
+
+	values.forEach(attribute => {
+		if (attribute.name === 'name') return;
+
+		if (attribute.is_spread) {
+			const { expression } = attribute;
+			levels.push((block ? expression.manipulate(block) : expression.node) as Expression);
+			properties = null;
+		} else {
+			if (!properties) levels.push(properties = object());
+			properties.properties.push(p`${attribute.name}: ${get_value(block, attribute)}` as Property);
+		}
+	});
+
+	return levels.reduce((lhs, rhs) => x`@assign(${lhs}, ${rhs})` as Expression);
 }

 function get_value(block: Block, attribute: Attribute) {
diff --git a/src/runtime/internal/utils.ts b/src/runtime/internal/utils.ts
index 3b8815cb1..8d8941d65 100644
--- a/src/runtime/internal/utils.ts
+++ b/src/runtime/internal/utils.ts
@@ -117,6 +117,28 @@ export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot
    }
 }

+export function update_slot_spread(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn, spread_changed) {
+	if (!spread_changed || !slot_definition[1]) {
+		return update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn);
+	}
+
+	// we can't know which keys were added to, changed in or removed from the
+	// spread value, so all of the `let:` values have to be considered dirty
+	const lets = slot_definition[1](get_slot_context_fn(ctx));
+	let slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
+
+	for (const key in lets) {
+		const i = +key;
+		if (typeof slot_changes === 'object') {
+			slot_changes[(i / 31) | 0] |= 1 << (i % 31);
+		} else {
+			slot_changes |= 1 << i;
+		}
+	}
+
+	slot.p(assign($$scope.ctx.slice(), lets), slot_changes);
+}
+
 export function exclude_internal_props(props) {
    const result = {};
    for (const k in props) if (k[0] !== '$') result[k] = props[k];

~~~

**Assistant**

~~~
`<slot {...$$props} />` now compiles and works, in both DOM and SSR output. The full test suite passes except the `custom-elements` tests. Those can't launch Chrome in this container because `libXss.so.1` is missing, and they failed the same way before my change.

**How it behaves**
- **What you can spread:** any expression works, including `$$props`, `$$restProps`, `{#each}` items and `let:` values. A `null` or `undefined` value is ignored.
- **Order:** attributes and spreads apply left to right and later ones win, as they do for components.
- **Named slots:** they still inherit the default slot's values, now including its spreads, and their own values take precedence.
- **Updates:** when a spread value changes, every `let:` value the parent reads from that slot is refreshed. Keys that disappear become `undefined`. This also works in components with more than 31 tracked variables.
- **Directives:** anything like `on:click` on a slot still gives `<slot> cannot have directives`.

**Where the changes are**
- The compiler changes are in `nodes/Slot.ts`, `get_slot_data.ts` and the DOM `Slot.ts` wrapper.
- There is a new runtime helper, `update_slot_spread`. Slots without a changing spread still use `update_slot`.

**Related fix:** destructuring a single name, such as `let:data={{ text }}`, looked up the name in the wrong place when checking for changes. With a spread it could have thrown an error. I fixed this in `get_slot_definition.ts`, so it also applies to slots without a spread.

I updated the docs and changelog. The changelog entry has no issue link because the issue number wasn't in what I was given, so you may want to add it.

I also added five runtime tests and one validator test covering these cases.
~~~

Session completed.
