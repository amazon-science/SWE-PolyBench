# sveltejs__svelte-6941

Local evaluation result: unresolved.

Submitted patch SHA-256: `c4a7903ad0b24db2a5842405378abbf1484f3031846c5502e72fb5f6fbee52a3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; head -12 CHANGELOG.md; grep -n '"scripts"' -A25 package.json; grep -rnE "set_input_value|'password'|\"password\"|'search'|'email'" src; grep -rlE "set_input_value|type=.?(password|search|email|url|tel)" test | head -40
~~~

**Result 1**

~~~
exit code 0, 0.7s
4018b548f [docs] fix link to Svelte Society community-maintained tools (#6957)
03ef0e46e -> v3.44.2
9e3032645 update changelog
 M package-lock.json
 M package.json
# Svelte changelog

## 3.44.2

* Fix overly restrictive preprocessor types ([#6904](https://github.com/sveltejs/svelte/pull/6904))
* More specific typing for crossfade function - returns a tuple, not an array ([#6926](https://github.com/sveltejs/svelte/issues/6926))
* Add `URLSearchParams` as a known global ([#6938](https://github.com/sveltejs/svelte/pull/6938))
* Add `types` field to `exports` map ([#6939](https://github.com/sveltejs/svelte/issues/6939))

## 3.44.1

* Fix code generation when a multi-line `return` statement contains comments ([code-red#36](https://github.com/Rich-Harris/code-red/issues/36))
85:  "scripts": {
86-    "test": "mocha",
87-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
88-    "quicktest": "mocha",
89-    "precoverage": "c8 mocha",
90-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
91-    "codecov": "codecov",
92-    "precodecov": "npm run coverage",
93-    "build": "rollup -c && npm run tsd",
94-    "prepare": "npm run build",
95-    "dev": "rollup -cw",
96-    "pretest": "npm run build",
97-    "posttest": "agadoo internal/index.mjs",
98-    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
99-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
100-    "lint": "echo noop"
101-  },
102-  "repository": {
103-    "type": "git",
104-    "url": "https://github.com/sveltejs/svelte.git"
105-  },
106-  "keywords": [
107-    "UI",
108-    "framework",
109-    "templates",
110-    "templating"
src/runtime/internal/dom.ts:520:export function set_input_value(input, value) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:681:			if (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:207:			if (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:98:				type === 'email' ||
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:99:				type === 'password'
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:250:		return b`@set_input_value(${element.var}, ${binding.snippet});`;
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","HtmlTagHydration","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","append_empty_stylesheet","append_hydration","append_hydration_dev","append_styles","assign","attr","attr_dev","attribute_to_object","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_html_tag","claim_space","claim_svg_element","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","end_hydrating","escape","escape_attribute_value","escape_object","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getAllContexts","getContext","get_all_dirty_from_scope","get_binding_group_value","get_current_component","get_custom_elements_slots","get_root_for_style","get_slot_changes","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","hasContext","has_prop","identity","init","insert","insert_dev","insert_hydration","insert_hydration_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","src_url_equal","start_hydrating","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","trusted","update_await_block_branch","update_keyed_each","update_slot","update_slot_base","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);
test/js/samples/input-range/expected.js
test/js/samples/component-static-var/expected.js
test/js/samples/input-no-initial-value/expected.js
test/js/samples/capture-inject-dev-only/expected.js
test/js/samples/legacy-input-type/input.svelte

~~~

#### 2. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/wrappers/Element/Attribute.ts | sed -n 60,260p; cat src/compiler/compile/render_dom/wrappers/Element/Binding.ts; git log --oneline -S"set_input_value" | cat; git log --oneline -S"'password'" -- src | cat
~~~

**Result 2**

~~~
exit code 0, 2.5s
							this.parent.renderer.component.indirect_dependencies.get(prop).add(dependency);
						});
					});
				}
			}

			if (node.name === 'value') {
				handle_select_value_binding(this, node.dependencies);
			}
		}

		if (this.parent.node.namespace == namespaces.foreign) {
			// leave attribute case alone for elements in the "foreign" namespace
			this.name = this.node.name;
			this.metadata = this.get_metadata();
			this.is_indirectly_bound_value = false;
			this.property_name = null;
			this.is_select_value_attribute = false;
			this.is_input_value = false;
		} else {
			this.name = fix_attribute_casing(this.node.name);
			this.metadata = this.get_metadata();
			this.is_indirectly_bound_value = is_indirectly_bound_value(this);
			this.property_name = this.is_indirectly_bound_value
				? '__value'
				: this.metadata && this.metadata.property_name;
			this.is_select_value_attribute = this.name === 'value' && this.parent.node.name === 'select';
			this.is_input_value = this.name === 'value' && this.parent.node.name === 'input';
		}

		// TODO retire this exception in favour of https://github.com/sveltejs/svelte/issues/3750
		this.is_src = this.name === 'src' && (!this.parent.node.namespace || this.parent.node.namespace === namespaces.html);
		this.should_cache = should_cache(this);
	}

	render(block: Block) {
		const element = this.parent;
		const { name, property_name, should_cache, is_indirectly_bound_value } = this;

		// xlink is a special case... we could maybe extend this to generic
		// namespaced attributes but I'm not sure that's applicable in
		// HTML5?
		const method = /-/.test(element.node.name)
			? '@set_custom_element_data'
			: name.slice(0, 6) === 'xlink:'
				? '@xlink_attr'
				: '@attr';

		const is_legacy_input_type = element.renderer.component.compile_options.legacy && name === 'type' && this.parent.node.name === 'input';

		const dependencies = this.get_dependencies();
		const value = this.get_value(block);

		let updater;
		const init = this.get_init(block, value);

		if (is_legacy_input_type) {
			block.chunks.hydrate.push(
				b`@set_input_type(${element.var}, ${init});`
			);
			updater = b`@set_input_type(${element.var}, ${should_cache ? this.last : value});`;
		} else if (this.is_select_value_attribute) {
			// annoying special case
			const is_multiple_select = element.node.get_static_attribute_value('multiple');

			if (is_multiple_select) {
				updater = b`@select_options(${element.var}, ${value});`;
			} else {
				updater = b`@select_option(${element.var}, ${value});`;
			}

			block.chunks.mount.push(b`
				${updater}
			`);
		} else if (this.is_src) {
			block.chunks.hydrate.push(
				b`if (!@src_url_equal(${element.var}.src, ${init})) ${method}(${element.var}, "${name}", ${this.last});`
			);
			updater = b`${method}(${element.var}, "${name}", ${should_cache ? this.last : value});`;
		} else if (property_name) {
			block.chunks.hydrate.push(
				b`${element.var}.${property_name} = ${init};`
			);
			updater = block.renderer.options.dev
				? b`@prop_dev(${element.var}, "${property_name}", ${should_cache ? this.last : value});`
				: b`${element.var}.${property_name} = ${should_cache ? this.last : value};`;
		} else {
			block.chunks.hydrate.push(
				b`${method}(${element.var}, "${name}", ${init});`
			);
			updater = b`${method}(${element.var}, "${name}", ${should_cache ? this.last : value});`;
		}

		if (is_indirectly_bound_value) {
			const update_value = b`${element.var}.value = ${element.var}.__value;`;
			block.chunks.hydrate.push(update_value);

			updater = b`
				${updater}
				${update_value};
			`;
		}

		if (dependencies.length > 0) {
			const condition = this.get_dom_update_conditions(block, block.renderer.dirty(dependencies));

			block.chunks.update.push(b`
				if (${condition}) {
					${updater}
				}`);
		}

		// special case – autofocus. has to be handled in a bit of a weird way
		if (name === 'autofocus') {
			block.autofocus = {
				element_var: element.var,
				condition_expression: this.node.is_true ? undefined : value
			};
		}
	}

	get_init(block: Block, value) {
		this.last = this.should_cache && block.get_unique_name(
			`${this.parent.var.name}_${this.name.replace(/[^a-zA-Z_$]/g, '_')}_value`
		);

		if (this.should_cache) block.add_variable(this.last);

		return this.should_cache ? x`${this.last} = ${value}` : value;
	}

	get_dom_update_conditions(block: Block, dependency_condition: Node) {
		const { property_name, should_cache, last } = this;
		const element = this.parent;
		const value = this.get_value(block);

		let condition = dependency_condition;

		if (should_cache) {
			condition = this.is_src
				? x`${condition} && (!@src_url_equal(${element.var}.src, (${last} = ${value})))`
				: x`${condition} && (${last} !== (${last} = ${value}))`;
		}

		if (this.is_input_value) {
			const type = element.node.get_static_attribute_value('type');

			if (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {
				condition = x`${condition} && ${element.var}.${property_name} !== ${should_cache ? last : value}`;
			}
		}

		if (block.has_outros) {
			condition = x`!#current || ${condition}`;
		}

		return condition;
	}

	get_dependencies() {
		const node_dependencies = this.node.get_dependencies();
		const dependencies = new Set(node_dependencies);

		node_dependencies.forEach((prop: string) => {
			const indirect_dependencies = this.parent.renderer.component.indirect_dependencies.get(prop);
			if (indirect_dependencies) {
				indirect_dependencies.forEach(indirect_dependency => {
					dependencies.add(indirect_dependency);
				});
			}
		});

		return Array.from(dependencies);
	}

	get_metadata() {
		if (this.parent.node.namespace) return null;
		const metadata = attribute_lookup[this.name];
		if (metadata && metadata.applies_to && !metadata.applies_to.includes(this.parent.node.name)) return null;
		return metadata;
	}

	get_value(block) {
		if (this.node.is_true) {
			if (this.metadata &&
...[2142 characters omitted]...
is, parent.renderer, block, this.object, this.node.raw_expression);

		this.snippet = this.node.expression.manipulate(block);

		this.is_readonly = this.node.is_readonly;

		this.needs_lock = this.node.name === 'currentTime';  // TODO others?
	}

	get_dependencies() {
		const dependencies = new Set(this.node.expression.dependencies);

		this.node.expression.dependencies.forEach((prop: string) => {
			const indirect_dependencies = this.parent.renderer.component.indirect_dependencies.get(prop);
			if (indirect_dependencies) {
				indirect_dependencies.forEach(indirect_dependency => {
					dependencies.add(indirect_dependency);
				});
			}
		});

		return dependencies;
	}

	is_readonly_media_attribute() {
		return this.node.is_readonly_media_attribute();
	}

	render(block: Block, lock: Identifier) {
		if (this.is_readonly) return;

		const { parent } = this;

		const update_conditions: any[] = this.needs_lock ? [x`!${lock}`] : [];
		const mount_conditions: any[] = [];

		const dependency_array = Array.from(this.get_dependencies());

		if (dependency_array.length > 0) {
			update_conditions.push(block.renderer.dirty(dependency_array));
		}

		if (parent.node.name === 'input') {
			const type = parent.node.get_static_attribute_value('type');

			if (
				type === null ||
				type === '' ||
				type === 'text' ||
				type === 'email' ||
				type === 'password'
			) {
				update_conditions.push(
					x`${parent.var}.${this.node.name} !== ${this.snippet}`
				);
			} else if (type === 'number') {
				update_conditions.push(
					x`@to_number(${parent.var}.${this.node.name}) !== ${this.snippet}`
				);
			}
		}

		// model to view
		let update_dom = get_dom_updater(parent, this);
		let mount_dom = update_dom;

		// special cases
		switch (this.node.name) {
			case 'group':
			{
				const { binding_group, is_context, contexts, index, keypath } = get_binding_group(parent.renderer, this.node, block);

				block.renderer.add_to_context('$$binding_groups');

				if (is_context && !block.binding_group_initialised.has(keypath)) {
					if (contexts.length > 1) {
						let binding_group = x`${block.renderer.reference('$$binding_groups')}[${index}]`;
						for (const name of contexts.slice(0, -1)) {
							binding_group = x`${binding_group}[${block.renderer.reference(name)}]`;
							block.chunks.init.push(
								b`${binding_group} = ${binding_group} || [];`
							);
						}
					}
					block.chunks.init.push(
						b`${binding_group(true)} = [];`
					);
					block.binding_group_initialised.add(keypath);
				}

				block.chunks.hydrate.push(
					b`${binding_group(true)}.push(${parent.var});`
				);

				block.chunks.destroy.push(
					b`${binding_group(true)}.splice(${binding_group(true)}.indexOf(${parent.var}), 1);`
				);
				break;
			}

			case 'textContent':
				update_conditions.push(x`${this.snippet} !== ${parent.var}.textContent`);
				mount_conditions.push(x`${this.snippet} !== void 0`);
				break;

			case 'innerHTML':
				update_conditions.push(x`${this.snippet} !== ${parent.var}.innerHTML`);
				mount_conditions.push(x`${this.snippet} !== void 0`);
				break;

			case 'currentTime':
				update_conditions.push(x`!@_isNaN(${this.snippet})`);
				mount_dom = null;
				break;

			case 'playbackRate':
			case 'volume':
				update_conditions.push(x`!@_isNaN(${this.snippet})`);
				mount_conditions.push(x`!@_isNaN(${this.snippet})`);
				break;

			case 'paused':
			{
				// this is necessary to prevent audio restarting by itself
				const last = block.get_unique_name(`${parent.var.name}_is_paused`);
				block.add_variable(last, x`true`);

				update_conditions.push(x`${last} !== (${last} = ${this.snippet})`);
				update_dom = b`${parent.var}[${last} ? "pause" : "play"]();`;
				mount_dom = null;
				break;
			}

			case 'value':
				if (parent.node.get_static_attribute_value('type') === 'file') {
					update_dom = null;
					mount_dom = null;
				}
		}

		if (update_dom) {
			if (update_conditions.length > 0) {
				const condition = update_conditions.reduce((lhs, rhs) => x`${lhs} && ${rhs}`);

				block.chunks.update.push(b`
					if (${condition}) {
						${update_dom}
					}
				`);
			} else {
				block.chunks.update.push(update_dom);
			}
		}

		if (mount_dom) {
			if (mount_conditions.length > 0) {
				const condition = mount_conditions.reduce((lhs, rhs) => x`${lhs} && ${rhs}`);

				block.chunks.mount.push(b`
					if (${condition}) {
						${mount_dom}
					}
				`);
			} else {
				block.chunks.mount.push(mount_dom);
			}
		}
	}
}

function get_dom_updater(
	element: ElementWrapper | InlineComponentWrapper,
	binding: BindingWrapper
) {
	const { node } = element;

	if (binding.is_readonly_media_attribute()) {
		return null;
	}

	if (binding.node.name === 'this') {
		return null;
	}

	if (node.name === 'select') {
		return node.get_static_attribute_value('multiple') === true ?
			b`@select_options(${element.var}, ${binding.snippet})` :
			b`@select_option(${element.var}, ${binding.snippet})`;
	}

	if (binding.node.name === 'group') {
		const type = node.get_static_attribute_value('type');

		const condition = type === 'checkbox'
			? x`~${binding.snippet}.indexOf(${element.var}.__value)`
			: x`${element.var}.__value === ${binding.snippet}`;

		return b`${element.var}.checked = ${condition};`;
	}

	if (binding.node.name === 'value') {
		return b`@set_input_value(${element.var}, ${binding.snippet});`;
	}

	return b`${element.var}.${binding.node.name} = ${binding.snippet};`;
}

function get_binding_group(renderer: Renderer, value: Binding, block: Block) {
	const { parts } = flatten_reference(value.raw_expression);
	let keypath = parts.join('.');

	const contexts = [];
	const contextual_dependencies = new Set<string>();
	const { template_scope } = value.expression;
	const add_contextual_dependency = (dep: string) => {
		contextual_dependencies.add(dep);
		const owner = template_scope.get_owner(dep);
		if (owner.type === 'EachBlock') {
			for (const dep of owner.expression.contextual_dependencies) {
				add_contextual_dependency(dep);
			}
		}
	};
	for (const dep of value.expression.contextual_dependencies) {
		add_contextual_dependency(dep);
	}

	for (const dep of contextual_dependencies) {
		const context = block.bindings.get(dep);
		let key;
		let name;
		if (context) {
			key = context.object.name;
			name = context.property.name;
		} else {
			key = dep;
			name = dep;
		}
		keypath = `${key}@${keypath}`;
		contexts.push(name);
	}

	if (!renderer.binding_groups.has(keypath)) {
		const index = renderer.binding_groups.size;

		contexts.forEach(context => {
			renderer.add_to_context(context, true);
		});

		renderer.binding_groups.set(keypath, {
			binding_group: (to_reference: boolean = false) => {
				let binding_group = '$$binding_groups';
				let _secondary_indexes = contexts;

				if (to_reference) {
					binding_group = block.renderer.reference(binding_group);
					_secondary_indexes = _secondary_indexes.map(name => block.renderer.reference(name));
				}

				if (_secondary_indexes.length > 0) {
					let obj = x`${binding_group}[${index}]`;
					_secondary_indexes.forEach(secondary_index => {
						obj = x`${obj}[${secondary_index}]`;
					});
					return obj;
				} else {
					return x`${binding_group}[${index}]`;
				}
			},
			is_context: contexts.length > 0,
			contexts,
			index,
			keypath
		});
	}

	return renderer.binding_groups.get(keypath);
}

function get_event_handler(
	binding: BindingWrapper,
	renderer: Renderer,
	block: Block,
	name: string,
	lhs: Node
): {
	uses_context: boolean;
	mutation: (Node | Node[]);
	contextual_dependencies: Set<string>;
	lhs?: Node;
} {
	const contextual_dependencies = new Set<string>(binding.node.expression.contextual_dependencies);

	const context = block.bindings.get(name);
	let set_store;

	if (context) {
		const { object, property, store, snippet } = context;
		lhs = replace_object(lhs, snippet);
		contextual_dependencies.add(object.name);
		contextual_dependencies.add(property.name);
		contextual_dependencies.delete(name);

		if (store) {
			set_store = b`${store}.set(${`$${store}`});`;
		}
	} else {
		const object = get_object(lhs);
		if (object.name[0] === '$') {
			const store = object.name.slice(1);
			set_store = b`${store}.set(${object.name});`;
		}
	}

	const value = get_value_from_dom(renderer, binding.parent, binding, block, contextual_dependencies);

	const mutation = b`
		${lhs} = ${value};
		${set_store}
	`;

	return {
		uses_context: binding.node.is_contextual || binding.node.expression.uses_context, // TODO this is messy
		mutation,
		contextual_dependencies,
		lhs
	};
}

function get_value_from_dom(
	renderer: Renderer,
	element: ElementWrapper | InlineComponentWrapper,
	binding: BindingWrapper,
	block: Block,
	contextual_dependencies: Set<string>
) {
	const { node } = element;
	const { name } = binding.node;

	if (name === 'this') {
		return x`$$value`;
	}

	// <select bind:value='selected>
	if (node.name === 'select') {
		return node.get_static_attribute_value('multiple') === true ?
			x`@select_multiple_value(this)` :
			x`@select_value(this)`;
	}

	const type = node.get_static_attribute_value('type');

	// <input type='checkbox' bind:group='foo'>
	if (name === 'group') {
		if (type === 'checkbox') {
			const { binding_group, contexts } = get_binding_group(renderer, binding.node, block);
			add_to_set(contextual_dependencies, contexts);
			return x`@get_binding_group_value(${binding_group()}, this.__value, this.checked)`;
		}

		return x`this.__value`;
	}

	// <input type='range|number' bind:value>
	if (type === 'range' || type === 'number') {
		return x`@to_number(this.${name})`;
	}

	if ((name === 'buffered' || name === 'seekable' || name === 'played')) {
		return x`@time_ranges_to_array(this.${name})`;
	}

	// everything else
	return x`this.${name}`;
}
670fadf26 update test
84ab1b1b8 only update attributes with dynamic dependencies - fixes #3526
dcd927630 dont set undefined input value - fixes #1233
229a16d6e upgrade ESLint config (#5472)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 640,740p src/compiler/compile/render_dom/wrappers/Element/index.ts; git log --oneline -S"'email'" -- src/compiler | cat; for c in $(git log --format=%h -S"'email'" -- src/compiler) $(git log --format=%h -S"'password'" -- src/compiler); do git show --stat $c | head -30; done; git log -i --oneline --grep="cursor\|caret" | cat; ls test/runtime/samples test/js/samples| grep -iE "input|cursor|spread.*val"; sed -n 505,540p src/runtime/internal/dom.ts; grep -n "set_attributes" -A28 src/runtime/internal/dom.ts
~~~

**Result 3**

~~~
exit code 0, 1.1s
				}
			});

		block.chunks.init.push(b`
			let ${levels} = [${initial_props}];

			let ${data} = {};
			for (let #i = 0; #i < ${levels}.length; #i += 1) {
				${data} = @assign(${data}, ${levels}[#i]);
			}
		`);

		const fn = this.node.namespace === namespaces.svg ? x`@set_svg_attributes` : x`@set_attributes`;

		block.chunks.hydrate.push(
			b`${fn}(${this.var}, ${data});`
		);

		block.chunks.update.push(b`
			${fn}(${this.var}, ${data} = @get_spread_update(${levels}, [
				${updates}
			]));
		`);

		// handle edge cases for elements
		if (this.node.name === 'select') {
			const dependencies = new Set<string>();
			for (const attr of this.attributes) {
				for (const dep of attr.node.dependencies) {
					dependencies.add(dep);
				}
			}

			block.chunks.mount.push(b`
				(${data}.multiple ? @select_options : @select_option)(${this.var}, ${data}.value);
			`);
			block.chunks.update.push(b`
				if (${block.renderer.dirty(Array.from(dependencies))} && 'value' in ${data}) (${data}.multiple ? @select_options : @select_option)(${this.var}, ${data}.value);;
			`);
		} else if (this.node.name === 'input' && this.attributes.find(attr => attr.node.name === 'value')) {
			const type = this.node.get_static_attribute_value('type');
			if (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {
				block.chunks.mount.push(b`
					${this.var}.value = ${data}.value;
				`);
				block.chunks.update.push(b`
					if ('value' in ${data}) {
						${this.var}.value = ${data}.value;
					}
				`);
			}
		}

		if (['button', 'input', 'keygen', 'select', 'textarea'].includes(this.node.name)) {
			block.chunks.mount.push(b`
				if (${this.var}.autofocus) ${this.var}.focus();
			`);
		}
	}

	add_transitions(
		block: Block
	) {
		const { intro, outro } = this.node;
		if (!intro && !outro) return;

		if (intro === outro) {
			// bidirectional transition
			const name = block.get_unique_name(`${this.var.name}_transition`);
			const snippet = intro.expression
				? intro.expression.manipulate(block)
				: x`{}`;

			block.add_variable(name);

			const fn = this.renderer.reference(intro.name);

			const intro_block = b`
				@add_render_callback(() => {
					if (!${name}) ${name} = @create_bidirectional_transition(${this.var}, ${fn}, ${snippet}, true);
					${name}.run(1);
				});
			`;

			const outro_block = b`
				if (!${name}) ${name} = @create_bidirectional_transition(${this.var}, ${fn}, ${snippet}, false);
				${name}.run(0);
			`;

			if (intro.is_local) {
				block.chunks.intro.push(b`
					if (#local) {
						${intro_block}
					}
				`);

				block.chunks.outro.push(b`
					if (#local) {
						${outro_block}
					}
				`);
229a16d6e upgrade ESLint config (#5472)
commit 229a16d6e78dd5a11c75cc439c1a88e1079d452b
Author: [author removed]
Date:   Tue Sep 29 17:19:43 2020 -0700

    upgrade ESLint config (#5472)

 package-lock.json                                  |   4 +-
 package.json                                       |   4 +-
 src/compiler/compile/Component.ts                  |  50 +++----
 src/compiler/compile/css/Selector.ts               |  10 +-
 src/compiler/compile/css/Stylesheet.ts             |   4 +-
 src/compiler/compile/index.ts                      |   6 +-
 src/compiler/compile/nodes/Animation.ts            |   8 +-
 src/compiler/compile/nodes/Binding.ts              |   2 +-
 src/compiler/compile/nodes/EachBlock.ts            |   4 +-
 src/compiler/compile/nodes/Element.ts              | 152 ++++++++++-----------
 src/compiler/compile/nodes/Head.ts                 |   4 +-
 src/compiler/compile/nodes/InlineComponent.ts      |  18 +--
 src/compiler/compile/nodes/KeyBlock.ts             |   8 +-
 src/compiler/compile/nodes/Let.ts                  |   2 +-
 src/compiler/compile/nodes/Slot.ts                 |  12 +-
 src/compiler/compile/nodes/Text.ts                 |   2 +-
 src/compiler/compile/nodes/Title.ts                |   6 +-
 src/compiler/compile/nodes/Transition.ts           |   4 +-
 src/compiler/compile/nodes/Window.ts               |   6 +-
 src/compiler/compile/nodes/shared/Expression.ts    |   4 +-
 src/compiler/compile/render_dom/Renderer.ts        |   2 +-
 src/compiler/compile/render_dom/index.ts           |   4 +-
 .../compile/render_dom/wrappers/AwaitBlock.ts      |   4 +-
 .../compile/render_dom/wrappers/EachBlock.ts       |  12 +-
commit 229a16d6e78dd5a11c75cc439c1a88e1079d452b
Author: [author removed]
Date:   Tue Sep 29 17:19:43 2020 -0700

    upgrade ESLint config (#5472)

 package-lock.json                                  |   4 +-
 package.json                                       |   4 +-
 src/compiler/compile/Component.ts                  |  50 +++----
 src/compiler/compile/css/Selector.ts               |  10 +-
 src/compiler/compile/css/Stylesheet.ts             |   4 +-
 src/compiler/compile/index.ts                      |   6 +-
 src/compiler/compile/nodes/Animation.ts            |   8 +-
 src/compiler/compile/nodes/Binding.ts              |   2 +-
 src/compiler/compile/nodes/EachBlock.ts            |   4 +-
 src/compiler/compile/nodes/Element.ts              | 152 ++++++++++-----------
 src/compiler/compile/nodes/Head.ts                 |   4 +-
 src/compiler/compile/nodes/InlineComponent.ts      |  18 +--
 src/compiler/compile/nodes/KeyBlock.ts             |   8 +-
 src/compiler/compile/nodes/Let.ts                  |   2 +-
 src/compiler/compile/nodes/Slot.ts                 |  12 +-
 src/compiler/compile/nodes/Text.ts                 |   2 +-
 src/compiler/compile/nodes/Title.ts                |   6 +-
 src/compiler/compile/nodes/Transition.ts           |   4 +-
 src/compiler/compile/nodes/Window.ts               |   6 +-
 src/compiler/compile/nodes/shared/Expression.ts    |   4 +-
 src/compiler/compile/render_dom/Renderer.ts        |   2 +-
 src/compiler/compile/render_dom/index.ts           |   4 +-
 .../compile/render_dom/wrappers/AwaitBlock.ts      |   4 +-
 .../compile/render_dom/wrappers/EachBlock.ts       |  12 +-
2cd66c044 Fix the cursor reset issue
48ebaac3e Merge pull request #2511 from atomAltera/fix/2506
791b12776 Fixing issue with cursor jumping in Safari #2506
input-files
input-no-initial-value
input-range
input-value
input-without-blowback-guard
legacy-input-type
binding-input-checkbox
binding-input-checkbox-deep-contextual
binding-input-checkbox-deep-contextual-b
binding-input-checkbox-group
binding-input-checkbox-group-outside-each
binding-input-checkbox-indeterminate
binding-input-checkbox-with-event-in-each
binding-input-group-duplicate-value
binding-input-group-each-1
binding-input-group-each-2
binding-input-group-each-3
binding-input-group-each-4
binding-input-group-each-5
binding-input-group-each-6
binding-input-group-each-7
binding-input-number
binding-input-number-2
binding-input-radio-group
binding-input-range
binding-input-range-change
binding-input-range-change-with-max
binding-input-text
binding-input-text-contextual
binding-input-text-contextual-deconflicted
binding-input-text-contextual-reactive
binding-input-text-deconflicted
binding-input-text-deep
binding-input-text-deep-computed
binding-input-text-deep-computed-dynamic
binding-input-text-deep-contextual
binding-input-text-deep-contextual-computed-dynamic
binding-input-text-undefined
binding-input-with-event
input-list
spread-element-input
spread-element-input-bind-group-with-value-attr
spread-element-input-select
spread-element-input-select-multiple
spread-element-input-value
spread-element-input-value-undefined
spread-element-removal
spread-element-select-value-undefined
	detach(html_tag_nodes[0]);
	detach(html_tag_nodes[html_tag_nodes.length - 1]);
	const claimed_nodes = html_tag_nodes.slice(1, html_tag_nodes.length - 1);
	for (const n of claimed_nodes) {
		n.claim_order = nodes.claim_info.total_claimed;
		nodes.claim_info.total_claimed += 1;
	}
	return new HtmlTagHydration(claimed_nodes);
}

export function set_data(text, data) {
	data = '' + data;
	if (text.wholeText !== data) text.data = data;
}

export function set_input_value(input, value) {
	input.value = value == null ? '' : value;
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
294:export function set_attributes(node: Element & ElementCSSInlineStyle, attributes: { [x: string]: string }) {
295-	// @ts-ignore
296-	const descriptors = Object.getOwnPropertyDescriptors(node.__proto__);
297-	for (const key in attributes) {
298-		if (attributes[key] == null) {
299-			node.removeAttribute(key);
300-		} else if (key === 'style') {
301-			node.style.cssText = attributes[key];
302-		} else if (key === '__value') {
303-			(node as any).value = node[key] = attributes[key];
304-		} else if (descriptors[key] && descriptors[key].set) {
305-			node[key] = attributes[key];
306-		} else {
307-			attr(node, key, attributes[key]);
308-		}
309-	}
310-}
311-
312-export function set_svg_attributes(node: Element & ElementCSSInlineStyle, attributes: { [x: string]: string }) {
313-	for (const key in attributes) {
314-		attr(node, key, attributes[key]);
315-	}
316-}
317-
318-export function set_custom_element_data(node, prop, value) {
319-	if (prop in node) {
320-		node[prop] = typeof node[prop] === 'boolean' && value === '' ? true : value;
321-	} else {
322-		attr(node, prop, value);

~~~

#### 4. bash

~~~
cd /testbed; cat test/js/samples/input-no-initial-value/*; cat test/js/index.ts test/js/index.js 2>/dev/null; grep -rln "cursor" test/*/samples | head; cat test/runtime/samples/*cursor*/* | head -80; grep -rn "email\|password" test/*/samples --include=*.svelte --include=_config.js| head -20; cat .mocharc*; git diff | head -40; ls compiler.js internal
~~~

**Result 4**

~~~
exit code 0, 0.5s
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	append,
	attr,
	detach,
	element,
	init,
	insert,
	listen,
	noop,
	run_all,
	safe_not_equal,
	set_input_value,
	space
} from "svelte/internal";

function create_fragment(ctx) {
	let form;
	let input;
	let t0;
	let button;
	let mounted;
	let dispose;

	return {
		c() {
			form = element("form");
			input = element("input");
			t0 = space();
			button = element("button");
			button.textContent = "Store";
			attr(input, "type", "text");
			input.required = true;
		},
		m(target, anchor) {
			insert(target, form, anchor);
			append(form, input);
			set_input_value(input, /*test*/ ctx[0]);
			append(form, t0);
			append(form, button);

			if (!mounted) {
				dispose = [
					listen(input, "input", /*input_input_handler*/ ctx[2]),
					listen(form, "submit", /*handleSubmit*/ ctx[1])
				];

				mounted = true;
			}
		},
		p(ctx, [dirty]) {
			if (dirty & /*test*/ 1 && input.value !== /*test*/ ctx[0]) {
				set_input_value(input, /*test*/ ctx[0]);
			}
		},
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(form);
			mounted = false;
			run_all(dispose);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let test = undefined;

	function handleSubmit(event) {
		event.preventDefault();
		console.log('value', test);
	}

	function input_input_handler() {
		test = this.value;
		$$invalidate(0, test);
	}

	return [test, handleSubmit, input_input_handler];
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, {});
	}
}

export default Component;<script>
	let test = undefined;

	function handleSubmit(event) {
		event.preventDefault();
		console.log('value', test);
	}
</script>

<form on:submit={handleSubmit}>
	<input bind:value={test} type=text required>
	<button>Store</button>
</form>import * as assert from 'assert';
import * as fs from 'fs';
import * as path from 'path';
import * as colors from 'kleur';
import { loadConfig, svelte, shouldUpdateExpected } from '../helpers';

describe('js', () => {
	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		const resolved = path.resolve(`${__dirname}/samples`, dir);

		if (!fs.existsSync(`${resolved}/input.svelte`)) {
			console.log(colors.red().bold(`Missing file ${dir}/input.svelte. If you recently switched branches you may need to delete this directory`));
			return;
		}

		(solo ? it.only : it)(dir, () => {
			const config = loadConfig(`${resolved}/_config.js`);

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
/usr/bin/cat: 'test/runtime/samples/*cursor*/*': No such file or directory
test/runtime/samples/attribute-static-at-symbol/main.svelte:1:<a href='mailto:[email removed]'>email</a>
test/runtime/samples/attribute-static-at-symbol/_config.js:2:	html: "<a href='mailto:[email removed]'>email</a>"
test/runtime/samples/store-auto-subscribe-event-callback/main.svelte:18:	let email = null;
test/runtime/samples/store-auto-subscribe-event-callback/main.svelte:23:	bind:value={email}
test/runtime/samples/store-auto-subscribe-event-callback/main.svelte:25:	use:validate={email}
test/runtime/samples/component-static-at-symbol/_config.js:2:	html: "<a href='mailto:[email removed]'>email</a>"
test/runtime/samples/component-static-at-symbol/Email.svelte:5:<a href='mailto:{address}'>email</a>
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
diff --git a/package-lock.json b/package-lock.json
index 0b63eca66..22b6dbcf3 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -987,13 +987,47 @@
       }
     },
     "node_modules/call-bind": {
+      "version": "1.0.8",
+      "resolved": "https://registry.npmjs.org/call-bind/-/call-bind-1.0.8.tgz",
+      "integrity": "sha512-oKlSFMcMwpUg2ednkhQ454wfWiU/ul3CkJe/PEHcTKuiX6RpbehUiFMXu13HalGZxfUwCQzZG747YXBn1im9ww==",
+      "dev": true,
+      "dependencies": {
+        "call-bind-apply-helpers": "^1.0.0",
+        "es-define-property": "^1.0.0",
+        "get-intrinsic": "^1.2.4",
+        "set-function-length": "^1.2.2"
+      },
+      "engines": {
+        "node": ">= 0.4"
+      },
+      "funding": {
+        "url": "https://github.com/sponsors/ljharb"
+      }
+    },
+    "node_modules/call-bind-apply-helpers": {
       "version": "1.0.2",
-      "resolved": "https://registry.npmjs.org/call-bind/-/call-bind-1.0.2.tgz",
-      "integrity": "sha512-7O+FbCihrB5WGbFYesctwmTKae6rOiIzmz1icreWJ+0aA7LJfuqhEso2T9ncpcFtzMQtzXf2QGGueWJGTYsqrA==",
+      "resolved": "https://registry.npmjs.org/call-bind-apply-helpers/-/call-bind-apply-helpers-1.0.2.tgz",
+      "integrity": "sha512-Sp1ablJ0ivDkSzjcaJdxEunN5/XvksFJ2sMBFfq6x0ryhQV/2b/KwFe21cMpmHtPOSij8K99/wSfoEuTObmuMQ==",
       "dev": true,
       "dependencies": {
-        "function-bind": "^1.1.1",
-        "get-intrinsic": "^1.0.2"
+        "es-errors": "^1.3.0",
+        "function-bind": "^1.1.2"
+      },
+      "engines": {
+        "node": ">= 0.4"
compiler.js

internal:
index.d.ts
index.js
index.mjs
package.json

~~~

#### 5. bash

~~~
cd /testbed; git log --oneline -S"'value' in" -- src/compiler | cat; git show 2cd66c044 791b12776 | head -150; for d in input-value input-without-blowback-guard; do echo "== $d"; cat test/js/samples/$d/*.svelte; sed -n '/p(ctx/,/^		},/p' test/js/samples/$d/expected.js; done; for d in spread-element-input-value spread-element-input-value-undefined binding-input-text; do echo "== $d"; tail -n +1 test/runtime/samples/$d/*.{svelte,js}; done; grep -n "get_static_attribute_value" -A18 src/compiler/compile/nodes/Element.ts | tail -25; sed -n 1,60p src/compiler/compile/render_dom/wrappers/Element/Attribute.ts; sed -n 1,30p src/compiler/compile/render_dom/wrappers/Element/Binding.ts; grep -n "get_static_value" -A10 src/compiler/compile/nodes/Attribute.ts; grep -rn "type=.\?\(url\|tel\|search\)" test site/content | head
~~~

#### 6. bash

~~~
cd /testbed; for c in $(git log --format=%h -S"'value' in" -- src/compiler); do git show $c -- src test CHANGELOG.md| head -150; done; ls src/compiler/compile/render_dom/wrappers/Element src/compiler/compile/render_dom/wrappers/shared; sed -n 1,60p src/compiler/compile/render_dom/wrappers/Element/index.ts
~~~

**Result 5**

~~~
exit code 0, 1.2s
fc9241fea [fix] handle undefined select value with spread (#6687)
c752ed352 handle undefined input value with spread (#5291)
commit 2cd66c0447cdcf7d1a0f42de513047d553467bcc
Author: [author removed]
Date:   Sat Apr 20 08:11:57 2019 +0200

    Fix the cursor reset issue

diff --git a/src/compiler/compile/render-dom/wrappers/Element/Binding.ts b/src/compiler/compile/render-dom/wrappers/Element/Binding.ts
index 8eb5ba809..74a7bd86a 100644
--- a/src/compiler/compile/render-dom/wrappers/Element/Binding.ts
+++ b/src/compiler/compile/render-dom/wrappers/Element/Binding.ts
@@ -196,11 +196,11 @@ function get_dom_updater(
    }

    if (binding.node.name === 'text') {
-		return `${element.var}.textContent = ${binding.snippet};`;
+		return `if (${binding.snippet} !== ${element.var}.textContent) ${element.var}.textContent = ${binding.snippet};`;
    }

    if (binding.node.name === 'html') {
-		return `${element.var}.innerHTML = ${binding.snippet};`;
+		return `if (${binding.snippet} !== ${element.var}.innerHTML) ${element.var}.innerHTML = ${binding.snippet};`;
    }

    return `${element.var}.${binding.node.name} = ${binding.snippet};`;

commit 791b12776e7da7f5a5cd5a034efe620324ea58e1
Author: [author removed]
Date:   Tue Apr 23 18:20:22 2019 +0400

    Fixing issue with cursor jumping in Safari #2506

diff --git a/src/compile/render-dom/wrappers/Element/Binding.ts b/src/compile/render-dom/wrappers/Element/Binding.ts
index 828d66400..a34a9466f 100644
--- a/src/compile/render-dom/wrappers/Element/Binding.ts
+++ b/src/compile/render-dom/wrappers/Element/Binding.ts
@@ -111,7 +111,7 @@ export default class BindingWrapper {

        let update_conditions: string[] = this.needs_lock ? [`!${lock}`] : [];

-		const dependency_array = [...this.node.expression.dependencies]
+		const dependency_array = [...this.node.expression.dependencies];

        if (dependency_array.length === 1) {
            update_conditions.push(`changed.${dependency_array[0]}`)
@@ -121,6 +121,14 @@ export default class BindingWrapper {
            )
        }

+		if (parent.node.name === 'input') {
+			const type = parent.node.get_static_attribute_value('type');
+
+			if (type === null || type === "" || type === "text") {
+				update_conditions.push(`(${parent.var}.${this.node.name} !== ${this.snippet})`)
+			}
+		}
+
        // model to view
        let update_dom = get_dom_updater(parent, this);

== input-value
<script>
	let name = 'change me';

	function onInput(event) {
		name = event.target.value
	}
</script>

<input value={name} on:input={onInput}>

<h1>{name}!</h1>		p(ctx, [dirty]) {
			if (dirty & /*name*/ 1 && input.value !== /*name*/ ctx[0]) {
				input.value = /*name*/ ctx[0];
			}

			if (dirty & /*name*/ 1) set_data(t1, /*name*/ ctx[0]);
		},
== input-without-blowback-guard
<script>
	export let foo;
</script>

<input type='checkbox' bind:checked={foo}>		p(ctx, [dirty]) {
			if (dirty & /*foo*/ 1) {
				input.checked = /*foo*/ ctx[0];
			}
		},
== spread-element-input-value
==> test/runtime/samples/spread-element-input-value/InputOne.svelte <==
<script>
  import { omit } from './utils.js';

  export let value;

	function onInput(e) {
    value = e.target.value;
  }

  $: props = omit($$props, 'value');
</script>

<input
	type="text"
	{...props}
	on:input={onInput}
	{value}
/>

==> test/runtime/samples/spread-element-input-value/InputTwo.svelte <==
<script>
  import { omit } from './utils.js';

  export let value;

	function onInput(e) {
    value = e.target.value;
  }

  $: props = omit($$props, 'value', 'minlength');
</script>

<input
	type="text"
	minlength="10"
	value={value}
  {...props}
	on:input={onInput}
/>

==> test/runtime/samples/spread-element-input-value/main.svelte <==
<script>
	import InputOne from './InputOne.svelte';
	import InputTwo from './InputTwo.svelte';
	export let val1 = '';
	export let val2 = '';
</script>

<InputOne bind:value={val1} required minlength="10" />
<InputTwo bind:value={val2} required minlength="10" />
==> test/runtime/samples/spread-element-input-value/_config.js <==
export default {
	async test({ assert, component, target, window }) {
		const [input1, input2] = target.querySelectorAll('input');

		// we are not able emulate user interaction in jsdom,
		// therefore, jsdom could not validate minlength / maxlength

		// we simulate user input with
		// setting input.value + dispathEvent

		// and we determine if svelte does not set the `input.value` again by
		// spying on the setter of `input.value`

		const spy1 = spyOnValueSetter(input1, input1.value);
		const spy2 = spyOnValueSetter(input2, input2.value);

		const event = new window.Event('input');

		input1.value = '12345';
		spy1.reset();
		await input1.dispatchEvent(event);

		assert.ok(!spy1.isSetCalled());

		input2.value = '12345';
		spy2.reset();
		await input2.dispatchEvent(event);

		assert.ok(!spy2.isSetCalled());

		spy1.reset();
		component.val1 = '56789';
		assert.ok(spy1.isSetCalled());

		spy2.reset();
		component.val2 = '56789';
		assert.ok(spy2.isSetCalled());
	}
};

function spyOnValueSetter(input, initialValue) {
	let value = initialValue;
	let isSet = false;
	Object.defineProperty(input, 'value', {
		get() {
			return value;
		},
		set(_value) {
			value = _value;
			isSet = true;
		}
	});

	return {
		isSetCalled() {
			return isSet;
		},
		reset() {
			isSet = false;
		}
	};
}

==> test/runtime/samples/spread-element-input-value/utils.js <==
export function omit(obj, ...keysToOmit) {
	return Object.keys(obj).reduce((acc, key) => {
		if (keysToOmit.indexOf(key) === -1) acc[key] = obj[key];
		return acc;
	}, {});
}
== spread-element-input-value-undefined
==> test/runtime/samples/spread-element-input-value-undefined/main.svelte <==
<script>
	export let value = '';
</script>

<input {value} {...{}} />
==> test/runtime/samples/spread-element-input-value-undefined/_config.js <==
export default {
	async test({ assert, component, target }) {
		const input = target.querySelector('input');
		component.value = undefined;

		assert.equal(input.value, 'undefined');

		component.value = 'foobar';

		assert.equal(input.value, 'foobar');
	}
};
== binding-input-text
==> test/runtime/samples/binding-input-text/main.svelte <==
<script>
	export let name;
</script>

<input bind:value={name}>
<p>hello {name}</p>
==> test/runtime/samples/binding-input-text/_config.js <==
export default {
	props: {
		name: 'world'
	},

	html: `
		<input>
		<p>hello world</p>
	`,

	ssrHtml: `
		<input value="world">
		<p>hello world</p>
	`,

	async test({ assert, component, target, window }) {
		const input = target.querySelector('input');
		assert.equal(input.value, 'world');

		const event = new window.Event('input');

		input.value = 'everybody';
		await input.dispatchEvent(event);

		assert.htmlEqual(target.innerHTML, `
			<input>
			<p>hello everybody</p>
		`);

		component.name = 'goodbye';
		assert.equal(input.value, 'goodbye');
		assert.htmlEqual(target.innerHTML, `
			<input>
			<p>hello goodbye</p>
		`);
	}
};
import Attribute from '../../../nodes/Attribute';
import Block from '../../Block';
import fix_attribute_casing from './fix_attribute_casing';
import ElementWrapper from './index';
import { string_literal } from '../../../utils/stringify';
import { b, x } from 'code-red';
import Expression from '../../../nodes/shared/Expression';
import Text from '../../../nodes/Text';
import handle_select_value_binding from './handle_select_value_binding';
import { Identifier, Node } from 'estree';
import { namespaces } from '../../../../utils/namespaces';

export class BaseAttributeWrapper {
	node: Attribute;
	parent: ElementWrapper;

	constructor(parent: ElementWrapper, block: Block, node: Attribute) {
		this.node = node;
		this.parent = parent;

		if (node.dependencies.size > 0) {
			parent.cannot_use_innerhtml();
			parent.not_static_content();

			block.add_dependencies(node.dependencies);
		}
	}

	render(_block: Block) {}
}

export default class AttributeWrapper extends BaseAttributeWrapper {
	node: Attribute;
	parent: ElementWrapper;
	metadata: any;
	name: string;
	property_name: string;
	is_indirectly_bound_value: boolean;
	is_src: boolean;
	is_select_value_attribute: boolean;
	is_input_value: boolean;
	should_cache: boolean;
	last: Identifier;

	constructor(parent: ElementWrapper, block: Block, node: Attribute) {
		super(parent, block, node);

		if (node.dependencies.size > 0) {
			// special case — <option value={foo}> — see below
			if (this.parent.node.name === 'option' && node.name === 'value') {
				let select: ElementWrapper = this.parent;
				while (select && (select.node.type !== 'Element' || select.node.name !== 'select')) {
					// @ts-ignore todo: doublecheck this, but looks to be correct
					select = select.parent;
				}

				if (select && select.select_binding_dependencies) {
					select.select_binding_dependencies.forEach(prop => {
						this.node.dependencies.forEach((dependency: string) => {
							this.parent.renderer.component.indirect_dependencies.get(prop).add(dependency);
import { b, x } from 'code-red';
import Binding from '../../../nodes/Binding';
import ElementWrapper from '../Element';
import InlineComponentWrapper from '../InlineComponent';
import get_object from '../../../utils/get_object';
import replace_object from '../../../utils/replace_object';
import Block from '../../Block';
import Renderer from '../../Renderer';
import flatten_reference from '../../../utils/flatten_reference';
import { Node, Identifier } from 'estree';
import add_to_set from '../../../utils/add_to_set';
import mark_each_block_bindings from '../shared/mark_each_block_bindings';
import handle_select_value_binding from './handle_select_value_binding';

export default class BindingWrapper {
	node: Binding;
	parent: ElementWrapper | InlineComponentWrapper;

	object: string;
	handler: {
		uses_context: boolean;
		mutation: (Node | Node[]);
		contextual_dependencies: Set<string>;
		lhs?: Node;
	};
	snippet: Node;
	is_readonly: boolean;
	needs_lock: boolean;

	constructor(block: Block, node: Binding, parent: ElementWrapper | InlineComponentWrapper) {
98:	get_static_value() {
99-		if (!this.is_static) return null;
100-
101-		return this.is_true
102-			? true
103-			: this.chunks[0]
104-				// method should be called only when `is_static = true`
105-				? (this.chunks[0] as Text).data
106-				: '';
107-	}
108-
test/js/samples/legacy-input-type/input.svelte:1:<input type='search'>

~~~

**Result 6**

~~~
exit code 0, 0.7s
commit fc9241fea9e43ff4158b8563f2ae9b1b7b341c85
Author: [author removed]
Date:   Sat Aug 28 03:53:18 2021 +0900

    [fix] handle undefined select value with spread (#6687)

diff --git a/src/compiler/compile/render_dom/wrappers/Element/index.ts b/src/compiler/compile/render_dom/wrappers/Element/index.ts
index 52e099b42..9ec36b12d 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/index.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/index.ts
@@ -674,7 +674,7 @@ export default class ElementWrapper extends Wrapper {
                (${data}.multiple ? @select_options : @select_option)(${this.var}, ${data}.value);
            `);
            block.chunks.update.push(b`
-				if (${block.renderer.dirty(Array.from(dependencies))}) (${data}.multiple ? @select_options : @select_option)(${this.var}, ${data}.value);;
+				if (${block.renderer.dirty(Array.from(dependencies))} && 'value' in ${data}) (${data}.multiple ? @select_options : @select_option)(${this.var}, ${data}.value);;
            `);
        } else if (this.node.name === 'input' && this.attributes.find(attr => attr.node.name === 'value')) {
            const type = this.node.get_static_attribute_value('type');
diff --git a/test/runtime/samples/spread-element-select-value-undefined/Select.svelte b/test/runtime/samples/spread-element-select-value-undefined/Select.svelte
new file mode 100644
index 000000000..6f5dadf00
--- /dev/null
+++ b/test/runtime/samples/spread-element-select-value-undefined/Select.svelte
@@ -0,0 +1,12 @@
+<script>
+	export let options = [];
+	export let value = "";
+	export let label = "";
+</script>
+
+<select bind:value {...$$restProps}>
+	{#each options as option}
+		<option>{option}</option>
+	{/each}
+</select>
+<p>{label}</p>
diff --git a/test/runtime/samples/spread-element-select-value-undefined/_config.js b/test/runtime/samples/spread-element-select-value-undefined/_config.js
new file mode 100644
index 000000000..59cf59d66
--- /dev/null
+++ b/test/runtime/samples/spread-element-select-value-undefined/_config.js
@@ -0,0 +1,11 @@
+export default {
+	async test({ assert, component, target, window }) {
+		const select = target.querySelector('select');
+
+		assert.equal(select.value, '1');
+
+		component.label = 'hoge';
+
+		assert.equal(select.value, '1');
+	}
+};
diff --git a/test/runtime/samples/spread-element-select-value-undefined/main.svelte b/test/runtime/samples/spread-element-select-value-undefined/main.svelte
new file mode 100644
index 000000000..57a2e3cf3
--- /dev/null
+++ b/test/runtime/samples/spread-element-select-value-undefined/main.svelte
@@ -0,0 +1,11 @@
+<script>
+	import Select from "./Select.svelte";
+	let value = {
+		a: "1",
+		b: "1",
+	};
+	const options = ["1", "2", "3"];
+	export let label = "test";
+</script>
+
+<Select bind:value={value.a} {options} label={label} />
commit c752ed3527a64a5705c3e005f9bc18862fa6ad3a
Author: [author removed]
Date:   Fri Aug 28 05:17:44 2020 +0800

    handle undefined input value with spread (#5291)

diff --git a/CHANGELOG.md b/CHANGELOG.md
index e5e886646..5c4ca12b5 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -9,6 +9,7 @@
 * Include selector in message of `unused-css-selector` warning ([#5252](https://github.com/sveltejs/svelte/issues/5252))
 * Fix using `<Namespaced.Component/>`s in child `{#await}`/`{#each}` contexts ([#5255](https://github.com/sveltejs/svelte/issues/5255))
 * Fix using `<svelte:component>` in `{:catch}` ([#5259](https://github.com/sveltejs/svelte/issues/5259))
+* Fix setting one-way bound `<input>` `value` to `undefined` when it has spread attributes ([#5270](https://github.com/sveltejs/svelte/issues/5270))

 ## 3.24.1

diff --git a/src/compiler/compile/render_dom/wrappers/Element/index.ts b/src/compiler/compile/render_dom/wrappers/Element/index.ts
index 8c2c0344e..b3533d2fa 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/index.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/index.ts
@@ -725,6 +725,18 @@ export default class ElementWrapper extends Wrapper {
            block.chunks.update.push(b`
                if (${block.renderer.dirty(Array.from(dependencies))} && ${data}.multiple) @select_options(${this.var}, ${data}.value);
            `);
+		} else if (this.node.name === 'input' && this.attributes.find(attr => attr.node.name === 'value')) {
+			const type = this.node.get_static_attribute_value('type');
+			if (type === null || type === "" || type === "text" || type === "email" || type === "password") {
+				block.chunks.mount.push(b`
+					${this.var}.value = ${data}.value;
+				`);
+				block.chunks.update.push(b`
+					if ('value' in ${data}) {
+						${this.var}.value = ${data}.value;
+					}
+				`);
+			}
        }
    }

diff --git a/test/runtime/samples/spread-element-input-value-undefined/_config.js b/test/runtime/samples/spread-element-input-value-undefined/_config.js
new file mode 100644
index 000000000..d66e215cd
--- /dev/null
+++ b/test/runtime/samples/spread-element-input-value-undefined/_config.js
@@ -0,0 +1,12 @@
+export default {
+	async test({ assert, component, target, window }) {
+		const input = target.querySelector("input");
+		component.value = undefined;
+
+		assert.equal(input.value, "undefined");
+
+		component.value = "foobar";
+
+		assert.equal(input.value, "foobar");
+	}
+};
diff --git a/test/runtime/samples/spread-element-input-value-undefined/main.svelte b/test/runtime/samples/spread-element-input-value-undefined/main.svelte
new file mode 100644
index 000000000..5c9121dc0
--- /dev/null
+++ b/test/runtime/samples/spread-element-input-value-undefined/main.svelte
@@ -0,0 +1,5 @@
+<script>
+	export let value = '';
+</script>
+
+<input {value} {...{}} />
\ No newline at end of file
src/compiler/compile/render_dom/wrappers/Element:
Attribute.ts
Binding.ts
EventHandler.ts
SpreadAttribute.ts
StyleAttribute.ts
fix_attribute_casing.ts
handle_select_value_binding.ts
index.ts

src/compiler/compile/render_dom/wrappers/shared:
Tag.ts
Wrapper.ts
add_actions.ts
add_event_handlers.ts
bind_this.ts
create_debugging_comment.ts
get_slot_definition.ts
is_dynamic.ts
is_head.ts
mark_each_block_bindings.ts
import Renderer from '../../Renderer';
import Element from '../../../nodes/Element';
import Wrapper from '../shared/Wrapper';
import Block from '../../Block';
import { is_void } from '../../../../utils/names';
import FragmentWrapper from '../Fragment';
import { escape_html, string_literal } from '../../../utils/stringify';
import TextWrapper from '../Text';
import fix_attribute_casing from './fix_attribute_casing';
import { b, x, p } from 'code-red';
import { namespaces } from '../../../../utils/namespaces';
import AttributeWrapper from './Attribute';
import StyleAttributeWrapper from './StyleAttribute';
import SpreadAttributeWrapper from './SpreadAttribute';
import { dimensions } from '../../../../utils/patterns';
import Binding from './Binding';
import add_to_set from '../../../utils/add_to_set';
import { add_event_handler } from '../shared/add_event_handlers';
import { add_action } from '../shared/add_actions';
import bind_this from '../shared/bind_this';
import { is_head } from '../shared/is_head';
import { Identifier, ExpressionStatement, CallExpression } from 'estree';
import EventHandler from './EventHandler';
import { extract_names } from 'periscopic';
import Action from '../../../nodes/Action';
import MustacheTagWrapper from '../MustacheTag';
import RawMustacheTagWrapper from '../RawMustacheTag';
import is_dynamic from '../shared/is_dynamic';

interface BindingGroup {
	events: string[];
	bindings: Binding[];
}

const events = [
	{
		event_names: ['input'],
		filter: (node: Element, _name: string) =>
			node.name === 'textarea' ||
			node.name === 'input' && !/radio|checkbox|range|file/.test(node.get_static_attribute_value('type') as string)
	},
	{
		event_names: ['input'],
		filter: (node: Element, name: string) =>
			(name === 'textContent' || name === 'innerHTML') &&
			node.attributes.some(attribute => attribute.name === 'contenteditable')
	},
	{
		event_names: ['change'],
		filter: (node: Element, _name: string) =>
			node.name === 'select' ||
			node.name === 'input' && /radio|checkbox|file/.test(node.get_static_attribute_value('type') as string)
	},
	{
		event_names: ['change', 'input'],
		filter: (node: Element, _name: string) =>
			node.name === 'input' && node.get_static_attribute_value('type') === 'range'
	},

	{

~~~

**Assistant**

~~~
The same type list is repeated for `bind:value` and one-way `value={...}`, and it also omits `url` and `tel`. I'll write the tests first.
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/js/samples/input-value-search/input.svelte",
 "content": "<script>\n\tlet foo = '';\n\tlet bar = '';\n</script>\n\n<input type=\"search\" bind:value={foo}>\n<input type=\"search\" value={bar} on:input={e => bar = e.target.value}>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/js/samples/input-value-search/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/js/samples/input-value-search/expected.js",
 "content": "/* generated by Svelte vX.Y.Z */\nimport {\n\tSvelteComponent,\n\tattr,\n\tdetach,\n\telement,\n\tinit,\n\tinsert,\n\tlisten,\n\tnoop,\n\trun_all,\n\tsafe_not_equal,\n\tset_input_value,\n\tspace\n} from \"svelte/internal\";\n\nfunction create_fragment(ctx) {\n\tlet input0;\n\tlet t;\n\tlet input1;\n\tlet mounted;\n\tlet dispose;\n\n\treturn {\n\t\tc() {\n\t\t\tinput0 = element(\"input\");\n\t\t\tt = space();\n\t\t\tinput1 = element(\"input\");\n\t\t\tattr(input0, \"type\", \"search\");\n\t\t\tattr(input1, \"type\", \"search\");\n\t\t\tinput1.value = /*bar*/ ctx[1];\n\t\t},\n\t\tm(target, anchor) {\n\t\t\tinsert(target, input0, anchor);\n\t\t\tset_input_value(input0, /*foo*/ ctx[0]);\n\t\t\tinsert(target, t, anchor);\n\t\t\tinsert(target, input1, anchor);\n\n\t\t\tif (!mounted) {\n\t\t\t\tdispose = [\n\t\t\t\t\tlisten(input0, \"input\", /*input0_input_handler*/ ctx[2]),\n\t\t\t\t\tlisten(input1, \"input\", /*input_handler*/ ctx[3])\n\t\t\t\t];\n\n\t\t\t\tmounted = true;\n\t\t\t}\n\t\t},\n\t\tp(ctx, [dirty]) {\n\t\t\tif (dirty & /*foo*/ 1 && input0.value !== /*foo*/ ctx[0]) {\n\t\t\t\tset_input_value(input0, /*foo*/ ctx[0]);\n\t\t\t}\n\n\t\t\tif (dirty & /*bar*/ 2 && input1.value !== /*bar*/ ctx[1]) {\n\t\t\t\tinput1.value = /*bar*/ ctx[1];\n\t\t\t}\n\t\t},\n\t\ti: noop,\n\t\to: noop,\n\t\td(detaching) {\n\t\t\tif (detaching) detach(input0);\n\t\t\tif (detaching) detach(t);\n\t\t\tif (detaching) detach(input1);\n\t\t\tmounted = false;\n\t\t\trun_all(dispose);\n\t\t}\n\t};\n}\n\nfunction instance($$self, $$props, $$invalidate) {\n\tlet foo = '';\n\tlet bar = '';\n\n\tfunction input0_input_handler() {\n\t\tfoo = this.value;\n\t\t$$invalidate(0, foo);\n\t}\n\n\tconst input_handler = e => $$invalidate(1, bar = e.target.value);\n\treturn [foo, bar, input0_input_handler, input_handler];\n}\n\nclass Component extends SvelteComponent {\n\tconstructor(options) {\n\t\tsuper();\n\t\tinit(this, options, instance, create_fragment, safe_not_equal, {});\n\t}\n}\n\nexport default Component;\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/js/samples/input-value-search/expected.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/input-value-no-reset-while-typing/main.svelte",
 "content": "<script>\n\texport let values = {};\n\n\tconst update = key => e => values[key] = e.target.value;\n</script>\n\n<input id=\"bind-default\" bind:value={values['bind-default']}>\n<input id=\"bind-empty\" type=\"\" bind:value={values['bind-empty']}>\n<input id=\"bind-text\" type=\"text\" bind:value={values['bind-text']}>\n<input id=\"bind-email\" type=\"email\" bind:value={values['bind-email']}>\n<input id=\"bind-password\" type=\"password\" bind:value={values['bind-password']}>\n<input id=\"bind-search\" type=\"search\" bind:value={values['bind-search']}>\n<input id=\"bind-tel\" type=\"tel\" bind:value={values['bind-tel']}>\n<input id=\"bind-url\" type=\"url\" bind:value={values['bind-url']}>\n<input id=\"bind-number\" type=\"number\" bind:value={values['bind-number']}>\n\n<input id=\"value-default\" value={values['value-default']} on:input={update('value-default')}>\n<input id=\"value-empty\" type=\"\" value={values['value-empty']} on:input={update('value-empty')}>\n<input id=\"value-text\" type=\"text\" value={values['value-text']} on:input={update('value-text')}>\n<input id=\"value-email\" type=\"email\" value={values['value-email']} on:input={update('value-email')}>\n<input id=\"value-password\" type=\"password\" value={values['value-password']} on:input={update('value-password')}>\n<input id=\"value-search\" type=\"search\" value={values['value-search']} on:input={update('value-search')}>\n<input id=\"value-tel\" type=\"tel\" value={values['value-tel']} on:input={update('value-tel')}>\n<input id=\"value-url\" type=\"url\" value={values['value-url']} on:input={update('value-url')}>\n<input id=\"value-number\" type=\"number\" value={values['value-number']} on:input={update('value-number')}>\n\n<input id=\"spread-search\" type=\"search\" {...{}} value={values['spread-search']} on:input={update('spread-search')}>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/input-value-no-reset-while-typing/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/input-value-no-reset-while-typing/_config.js",
 "content": "// Safari moves the cursor to the end whenever `input.value` is set, even if\n// the value is the same, so it must not be set in response to typing\nexport default {\n\tasync test({ assert, component, target, window }) {\n\t\tconst inputs = [...target.querySelectorAll('input')];\n\t\tassert.equal(inputs.length, 19);\n\n\t\tconst reset = [];\n\t\tconst not_updated = [];\n\n\t\tfor (const input of inputs) {\n\t\t\tconst is_number = input.type === 'number';\n\t\t\tinput.value = '12';\n\n\t\t\tconst spy = spy_on_value_setter(input);\n\t\t\tawait input.dispatchEvent(new window.Event('input'));\n\t\t\tif (spy.called) reset.push(input.id);\n\n\t\t\t// changes from the outside still have to arrive\n\t\t\tcomponent.values = { ...component.values, [input.id]: is_number ? 34 : '34' };\n\t\t\tif (String(input.value) !== '34') not_updated.push(input.id);\n\t\t}\n\n\t\tassert.deepEqual(reset, []);\n\t\tassert.deepEqual(not_updated, []);\n\t}\n};\n\nfunction spy_on_value_setter(input) {\n\tconst spy = { called: false };\n\tlet value = input.value;\n\n\tObject.defineProperty(input, 'value', {\n\t\tget() {\n\t\t\treturn value;\n\t\t},\n\t\tset(_value) {\n\t\t\tvalue = _value;\n\t\t\tspy.called = true;\n\t\t}\n\t});\n\n\treturn spy;\n}\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/input-value-no-reset-while-typing/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; git status --short; npx rollup -c 2>&1 | tail -5; npx mocha -g \"input-value\" 2>&1 | tail -90; git status --short",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 16.3s
 M package-lock.json
 M package.json
?? test/js/samples/input-value-search/
?? test/runtime/samples/input-value-no-reset-while-typing/
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 17 more
created compiler.js, compiler.mjs in 3.5s
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tlisten,\n' +
  '\tnoop,\n' +
  '\trun_all,\n' +
  '\tsafe_not_equal,\n' +
  '\tset_input_value,\n' +
  '\tspace\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tlet input0;\n' +
  '\tlet t;\n' +
  '\tlet input1;\n' +
  '\tlet mounted;\n' +
  '\tlet dispose;\n' +
  '\n' +
  '\treturn {\n' +...
      + expected - actual

                    mounted = true;
                }
            },
            p(ctx, [dirty]) {
      -			if (dirty & /*foo*/ 1) {
      +			if (dirty & /*foo*/ 1 && input0.value !== /*foo*/ ctx[0]) {
                    set_input_value(input0, /*foo*/ ctx[0]);
                }

      -			if (dirty & /*bar*/ 2) {
      +			if (dirty & /*bar*/ 2 && input1.value !== /*bar*/ ctx[1]) {
                    input1.value = /*bar*/ ctx[1];
                }
            },
            i: noop,

      at Context.<anonymous> (test/js/index.ts:58:12)
      at processImmediate (node:internal/timers:466:21)

  2) runtime
       input-value-no-reset-while-typing :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'bind-search',
  'bind-tel',
  'bind-url',
  'value-search',
  'value-tel',
  'value-url',
  'value-number',
  'spread-search'
]

should loosely deep-equal

[]
      + expected - actual

      -[
      -  "bind-search"
      -  "bind-tel"
      -  "bind-url"
      -  "value-search"
      -  "value-tel"
      -  "value-url"
      -  "value-number"
      -  "spread-search"
      -]
      +[]

      at Object.test (test/runtime/samples/input-value-no-reset-while-typing/_config.js:24:10)

  cmd-click: test/runtime/samples/input-value-no-reset-while-typing/main.svelte

  3) runtime
       input-value-no-reset-while-typing (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       input-value-no-reset-while-typing (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)



 M package-lock.json
 M package.json
?? test/js/samples/input-value-search/
?? test/runtime/samples/input-value-no-reset-while-typing/

~~~

**Assistant**

~~~
The failures are exactly the types missing from the list. `number` fails only for one-way values, because `bind:value` already guards it. Next I'll replace the duplicated lists with one shared rule.
~~~

#### 12. create

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/is_text_input_type.ts",
 "content": "const text_input_types = new Set(['', 'text', 'email', 'password', 'search', 'tel', 'url']);\n\n/**\n * Whether an `<input>` with this (static) `type` is a text field. `null` means that there is\n * no `type`, or that it is not known at compile time.\n *\n * Setting the `value` of such an input moves the cursor to the end in some browsers, even if\n * the value is the same, so it should only be set if it is different from the current one.\n */\nexport default function is_text_input_type(type: string | true | null) {\n\treturn type === null || text_input_types.has(type as string);\n}\n"
}
~~~

**Result 12**

~~~
Created /testbed/src/compiler/compile/render_dom/wrappers/Element/is_text_input_type.ts.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts",
 "old": "\t\t\tif (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {",
 "new": "\t\t\tif (is_text_input_type(type) || type === 'number') {"
}
~~~

**Result 13**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts",
 "old": "import handle_select_value_binding from './handle_select_value_binding';\n",
 "new": "import handle_select_value_binding from './handle_select_value_binding';\nimport is_text_input_type from './is_text_input_type';\n"
}
~~~

**Result 14**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/Binding.ts",
 "old": "\t\t\tif (\n\t\t\t\ttype === null ||\n\t\t\t\ttype === '' ||\n\t\t\t\ttype === 'text' ||\n\t\t\t\ttype === 'email' ||\n\t\t\t\ttype === 'password'\n\t\t\t) {",
 "new": "\t\t\tif (is_text_input_type(type)) {"
}
~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/Binding.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/Binding.ts",
 "old": "import handle_select_value_binding from './handle_select_value_binding';\n",
 "new": "import handle_select_value_binding from './handle_select_value_binding';\nimport is_text_input_type from './is_text_input_type';\n"
}
~~~

**Result 16**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/Binding.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "# Svelte changelog\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* Fix cursor jumping to the end in Safari when typing in `search`, `tel` and `url` `<input>`s, and in `number` `<input>`s with a one-way `value`\n"
}
~~~

**Result 17**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|created\"; npx mocha 2>&1 | tail -40; npx eslint \"src/compiler/compile/render_dom/**/*.ts\" 2>&1 | tail; git status --short; git diff src CHANGELOG.md",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 197.0s
created index.mjs, index.js in 48ms
created ssr.mjs, ssr.js in 40ms
created animate/index.mjs, animate/index.js in 86ms
created easing/index.mjs, easing/index.js in 226ms
created internal/index.mjs, internal/index.js in 797ms
created motion/index.mjs, motion/index.js in 71ms
created store/index.mjs, store/index.js in 42ms
created transition/index.mjs, transition/index.js in 38ms
created compiler.js, compiler.mjs in 3.6s
  4440 passing (2m)
  30 pending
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



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
 M src/compiler/compile/render_dom/wrappers/Element/Binding.ts
?? src/compiler/compile/render_dom/wrappers/Element/is_text_input_type.ts
?? test/js/samples/input-value-search/
?? test/runtime/samples/input-value-no-reset-while-typing/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 24eb14280..105f88452 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -1,5 +1,9 @@
 # Svelte changelog

+## Unreleased
+
+* Fix cursor jumping to the end in Safari when typing in `search`, `tel` and `url` `<input>`s, and in `number` `<input>`s with a one-way `value`
+
 ## 3.44.2

 * Fix overly restrictive preprocessor types ([#6904](https://github.com/sveltejs/svelte/pull/6904))
diff --git a/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts b/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
index 3f57d004b..c8d003d4d 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
@@ -7,6 +7,7 @@ import { b, x } from 'code-red';
 import Expression from '../../../nodes/shared/Expression';
 import Text from '../../../nodes/Text';
 import handle_select_value_binding from './handle_select_value_binding';
+import is_text_input_type from './is_text_input_type';
 import { Identifier, Node } from 'estree';
 import { namespaces } from '../../../../utils/namespaces';

@@ -204,7 +205,7 @@ export default class AttributeWrapper extends BaseAttributeWrapper {
        if (this.is_input_value) {
            const type = element.node.get_static_attribute_value('type');

-			if (type === null || type === '' || type === 'text' || type === 'email' || type === 'password') {
+			if (is_text_input_type(type) || type === 'number') {
                condition = x`${condition} && ${element.var}.${property_name} !== ${should_cache ? last : value}`;
            }
        }
diff --git a/src/compiler/compile/render_dom/wrappers/Element/Binding.ts b/src/compiler/compile/render_dom/wrappers/Element/Binding.ts
index 7c8a339d0..4696b0cc9 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/Binding.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/Binding.ts
@@ -11,6 +11,7 @@ import { Node, Identifier } from 'estree';
 import add_to_set from '../../../utils/add_to_set';
 import mark_each_block_bindings from '../shared/mark_each_block_bindings';
 import handle_select_value_binding from './handle_select_value_binding';
+import is_text_input_type from './is_text_input_type';

 export default class BindingWrapper {
    node: Binding;
@@ -91,13 +92,7 @@ export default class BindingWrapper {
        if (parent.node.name === 'input') {
            const type = parent.node.get_static_attribute_value('type');

-			if (
-				type === null ||
-				type === '' ||
-				type === 'text' ||
-				type === 'email' ||
-				type === 'password'
-			) {
+			if (is_text_input_type(type)) {
                update_conditions.push(
                    x`${parent.var}.${this.node.name} !== ${this.snippet}`
                );

~~~

**Assistant**

~~~
Typing in `<input type="search" bind:value={foo}>` no longer makes Svelte write the same value back to the input. That write is what moved the cursor to the end in Safari. I couldn't run Safari here, so I tested that the value isn't rewritten, not the cursor position itself.

**Cause:** the compiler only checks "is the value actually different?" for some input types. `search` wasn't on that list, and neither were `tel` and `url`.

**Fix:** there is now one shared list of text input types, in the new `is_text_input_type.ts`. Both `bind:value` (`Binding.ts`) and one-way `value={...}` (`Attribute.ts`, the line the issue points to) use it.
- `search`, `tel` and `url` now behave like `text`, `email` and `password`.
- One-way `value` on `number` inputs gets the check too, as `bind:value` already had its own. It only helps when the value is kept as a string; a numeric value is still written back every time.
- I added a changelog entry.

**Tests:** I added two samples:
- `input-value-search` checks the compiled output for the issue's example.
- `input-value-no-reset-while-typing` checks each text type and `number`, with both `bind:value` and one-way `value`, plus one `search` input with spread attributes. It also confirms that outside changes still reach the input.

Both failed before the fix for the expected types and pass now. In the full run, 4440 tests pass. The only two failures are the browser-based suites (`custom-elements` and `runtime (puppeteer)`), which didn't run because Chrome can't start in this container (`libXss.so.1` is missing).

**Left alone:**
- `Element/index.ts` has a similar type list, but it handles `undefined` values on inputs with spread attributes. Extending it would make those `search` inputs show the text "undefined".
- `<textarea bind:value>` has no such check either; the issue doesn't mention it.
~~~

Session completed.
