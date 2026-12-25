# sveltejs__svelte-3305

Local evaluation result: resolved.

Submitted patch SHA-256: `5150b2646843d32289e5d11d3813f5a727489ae52d3cd0b66d6589449a041d29`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && cat package.json | head -60 && grep -rn "files" src/compiler --include=*.ts | head -40 && ls test test/js/samples | grep -i -E "input|bind|media|^test" ; grep -rln "files" test --include=*.svelte --include=*.js --include=*.html | grep -v node_modules | head -20; head -20 CHANGELOG.md
~~~

**Result 1**

~~~
exit code 0, 0.9s
b99ee7d5 site: remove unused files
f65ce857 site: fix animate directive section heading
fcfad5ae Document that context is not reactive. (#3296)
e82d5d44 site: deploy with --platform managed
efcd2947 Site: Document svelte/easing (#3292)
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.6.9",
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
    "@types/mocha": "^5.2.7",
    "@types/node": "=8",
src/compiler/compile/nodes/Element.ts:553:			} else if (name === 'files') {
src/compiler/compile/nodes/Element.ts:557:						message: `'files' is not a valid binding on <${this.name}> elements`
src/compiler/compile/nodes/Element.ts:566:						message: `'files' binding can only be used with <input type="file">`
test:
test.js
test/js/samples:
bind-online
bind-open
bind-width-height
css-media-query
input-files
input-range
input-without-blowback-guard
legacy-input-type
media-bindings
window-binding-scroll
test/parser/update.js
test/helpers.js
test/js/samples/input-files/input.svelte
test/js/samples/input-files/expected.js
test/js/update.js
# Svelte changelog

## 3.6.9

* Always update derived stores with a derived input whose value does not change ([#3191](https://github.com/sveltejs/svelte/issues/3191))

## 3.6.8

* Preserve global keyframes that don't match local elements ([#3228](https://github.com/sveltejs/svelte/issues/3228))
* Fix spread/`class:` combination ([#3242](https://github.com/sveltejs/svelte/pull/3242))
* Never scope `:root` selector ([#3250](https://github.com/sveltejs/svelte/pull/3250))
* Prevent trailing commas in function arguments ([#3255](https://github.com/sveltejs/svelte/pull/3260))

## 3.6.7

* Prevent corruption of outro callbacks with nested keyed each blocks ([#3209](https://github.com/sveltejs/svelte/pull/3209))
* Prevent cursor jumping in bound input in Safari ([#3199](https://github.com/sveltejs/svelte/issues/3199))
* Make resize listener object unfocusable ([#3206](https://github.com/sveltejs/svelte/issues/3206))

## 3.6.6

~~~

#### 2. bash

~~~
cd /testbed && cat src/compiler/compile/render_dom/wrappers/Element/Binding.ts && grep -n "events\b\|event_names\|filter" -A6 src/compiler/compile/render_dom/wrappers/Element/index.ts | head -150
~~~

**Result 2**

~~~
exit code 0, 0.2s
import Binding from '../../../nodes/Binding';
import ElementWrapper from '../Element';
import get_object from '../../../utils/get_object';
import Block from '../../Block';
import Node from '../../../nodes/shared/Node';
import Renderer from '../../Renderer';
import flatten_reference from '../../../utils/flatten_reference';
import EachBlock from '../../../nodes/EachBlock';
import { Node as INode } from '../../../../interfaces';

function get_tail(node: INode) {
	const end = node.end;
	while (node.type === 'MemberExpression') node = node.object;
	return { start: node.end, end };
}

export default class BindingWrapper {
	node: Binding;
	parent: ElementWrapper;

	object: string;
	handler: {
		uses_context: boolean;
		mutation: string;
		contextual_dependencies: Set<string>;
		snippet?: string;
	};
	snippet: string;
	is_readonly: boolean;
	needs_lock: boolean;

	constructor(block: Block, node: Binding, parent: ElementWrapper) {
		this.node = node;
		this.parent = parent;

		const { dependencies } = this.node.expression;

		block.add_dependencies(dependencies);

		// TODO does this also apply to e.g. `<input type='checkbox' bind:group='foo'>`?
		if (parent.node.name === 'select') {
			parent.select_binding_dependencies = dependencies;
			dependencies.forEach((prop: string) => {
				parent.renderer.component.indirect_dependencies.set(prop, new Set());
			});
		}

		if (node.is_contextual) {
			// we need to ensure that the each block creates a context including
			// the list and the index, if they're not otherwise referenced
			const { name } = get_object(this.node.expression.node);
			const each_block = this.parent.node.scope.get_owner(name);

			(each_block as EachBlock).has_binding = true;
		}

		this.object = get_object(this.node.expression.node).name;

		// TODO unfortunate code is necessary because we need to use `ctx`
		// inside the fragment, but not inside the <script>
		const contextless_snippet = this.parent.renderer.component.source.slice(this.node.expression.node.start, this.node.expression.node.end);

		// view to model
		this.handler = get_event_handler(this, parent.renderer, block, this.object, contextless_snippet);

		this.snippet = this.node.expression.render(block);

		this.is_readonly = this.node.is_readonly;

		this.needs_lock = this.node.name === 'currentTime'; // TODO others?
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

	render(block: Block, lock: string) {
		if (this.is_readonly) return;

		const { parent } = this;

		const update_conditions: string[] = this.needs_lock ? [`!${lock}`] : [];

		const dependency_array = [...this.node.expression.dependencies];

		if (dependency_array.length === 1) {
			update_conditions.push(`changed.${dependency_array[0]}`);
		} else if (dependency_array.length > 1) {
			update_conditions.push(
				`(${dependency_array.map(prop => `changed.${prop}`).join(' || ')})`
			);
		}

		if (parent.node.name === 'input') {
			const type = parent.node.get_static_attribute_value('type');

			if (type === null || type === "" || type === "text" || type === "email" || type === "password") {
				update_conditions.push(`(${parent.var}.${this.node.name} !== ${this.snippet})`);
			}
		}

		// model to view
		let update_dom = get_dom_updater(parent, this);

		// special cases
		switch (this.node.name) {
			case 'group':
			{
				const binding_group = get_binding_group(parent.renderer, this.node.expression.node);

				block.builders.hydrate.add_line(
					`ctx.$$binding_groups[${binding_group}].push(${parent.var});`
				);

				block.builders.destroy.add_line(
					`ctx.$$binding_groups[${binding_group}].splice(ctx.$$binding_groups[${binding_group}].indexOf(${parent.var}), 1);`
				);
				break;
			}

			case 'textContent':
				update_conditions.push(`${this.snippet} !== ${parent.var}.textContent`);
				break;

			case 'innerHTML':
				update_conditions.push(`${this.snippet} !== ${parent.var}.innerHTML`);
				break;

			case 'currentTime':
			case 'playbackRate':
			case 'volume':
				update_conditions.push(`!@_isNaN(${this.snippet})`);
				break;

			case 'paused':
			{
				// this is necessary to prevent audio restarting by itself
				const last = block.get_unique_name(`${parent.var}_is_paused`);
				block.add_variable(last, 'true');

				update_conditions.push(`${last} !== (${last} = ${this.snippet})`);
				update_dom = `${parent.var}[${last} ? "pause" : "play"]();`;
				break;
			}

			case 'value':
				if (parent.node.get_static_attribute_value('type') === 'file') {
					update_dom = null;
				}
		}

		if (update_dom) {
			block.builders.update.add_line(
				update_conditions.length ? `if (${update_conditions.join(' && ')}) ${update_dom}` : update_dom
			);
		}

		if (this.node.name === 'innerHTML' || this.node.name === 'textContent') {
			block.builders.mount.add_block(`if (${this.snippet} !== void 0) ${update_dom}`);
		} else if (!/(currentTime|paused)/.test(this.node.name)) {
			block.builders.mount.add_block(update_dom);
		}
	}
}

function get_dom_updater(
	element: ElementWrapper,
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
			`@select_options(${element.var}, ${binding.snippet})` :
			`@select_option(${element.var}, ${binding.snippet})`;
	}

	if (binding.node.name === 'group') {
		const type = node.get_static_attribute_value('type');

		const condition = type === 'checkbox'
			? `~${binding.snippet}.indexOf(${element.var}.__value)`
			: `${element.var}.__value === ${binding.snippet}`;

		return `${element.var}.checked = ${condition};`;
	}

	return `${element.var}.${binding.node.name} = ${binding.snippet};`;
}

function get_binding_group(renderer: Renderer, value: Node) {
	const { parts } = flatten_reference(value); // TODO handle cases involving computed member expressions
	const keypath = parts.join('.');

	// TODO handle contextual bindings — `keypath` should include unique ID of
	// each block that provides context
	let index = renderer.binding_groups.indexOf(keypath);
	if (index === -1) {
		index = renderer.binding_groups.length;
		renderer.binding_groups.push(keypath);
	}

	return index;
}

function mutate_store(store, value, tail) {
	return tail
		? `${store}.update($$value => ($$value${tail} = ${value}, $$value));`
		: `${store}.set(${value});`;
}

function get_event_handler(
	binding: BindingWrapper,
	renderer: Renderer,
	block: Block,
	name: string,
	snippet: string
): {
		uses_context: boolean;
		mutation: string;
		contextual_dependencies: Set<string>;
		snippet?: string;
	} {
	const value = get_value_from_dom(renderer, binding.parent, binding);
	const store = binding.object[0] === '$' ? binding.object.slice(1) : null;

	let tail = '';
	if (binding.node.expression.node.type === 'MemberExpression') {
		const { start, end } = get_tail(binding.node.expression.node);
		tail = renderer.component.source.slice(start, end);
	}

	if (binding.node.is_contextual) {
		const { object, property, snippet } = block.bindings.get(name);

		return {
			uses_context: true,
			mutation: store
				? mutate_store(store, value, tail)
				: `${snippet}${tail} = ${value};`,
			contextual_dependencies: new Set([object, property])
		};
	}

	const mutation = store
		? mutate_store(store, value, tail)
		: `${snippet} = ${value};`;

	if (binding.node.expression.node.type === 'MemberExpression') {
		return {
			uses_context: binding.node.expression.uses_context,
			mutation,
			contextual_dependencies: binding.node.expression.contextual_dependencies,
			snippet
		};
	}

	return {
		uses_context: false,
		mutation,
		contextual_dependencies: new Set()
	};
}

function get_value_from_dom(
	renderer: Renderer,
	element: ElementWrapper,
	binding: BindingWrapper
) {
	const { node } = element;
	const { name } = binding.node;

	if (name === 'this') {
		return `$$node`;
	}

	// <select bind:value='selected>
	if (node.name === 'select') {
		return node.get_static_attribute_value('multiple') === true ?
			`@select_multiple_value(this)` :
			`@select_value(this)`;
	}

	const type = node.get_static_attribute_value('type');

	// <input type='checkbox' bind:group='foo'>
	if (name === 'group') {
		const binding_group = get_binding_group(renderer, binding.node.expression.node);
		if (type === 'checkbox') {
			return `@get_binding_group_value($$binding_groups[${binding_group}])`;
		}

		return `this.__value`;
	}

	// <input type='range|number' bind:value>
	if (type === 'range' || type === 'number') {
		return `@to_number(this.${name})`;
	}

	if ((name === 'buffered' || name === 'seekable' || name === 'played')) {
		return `@time_ranges_to_array(this.${name})`;
	}

	// everything else
	return `this.${name}`;
}
24:const events = [
25-	{
26:		event_names: ['input'],
27:		filter: (node: Element, _name: string) =>
28-			node.name === 'textarea' ||
29-			node.name === 'input' && !/radio|checkbox|range/.test(node.get_static_attribute_value('type') as string)
30-	},
31-	{
32:		event_names: ['input'],
33:		filter: (node: Element, name: string) =>
34-			(name === 'textContent' || name === 'innerHTML') &&
35-			node.attributes.some(attribute => attribute.name === 'contenteditable')
36-	},
37-	{
38:		event_names: ['change'],
39:		filter: (node: Element, _name: string) =>
40-			node.name === 'select' ||
41-			node.name === 'input' && /radio|checkbox/.test(node.get_static_attribute_value('type') as string)
42-	},
43-	{
44:		event_names: ['change', 'input'],
45:		filter: (node: Element, _name: string) =>
46-			node.name === 'input' && node.get_static_attribute_value('type') === 'range'
47-	},
48-
49-	{
50:		event_names: ['resize'],
51:		filter: (_node: Element, name: string) =>
52-			dimensions.test(name)
53-	},
54-
55:	// media events
56-	{
57:		event_names: ['timeupdate'],
58:		filter: (node: Element, name: string) =>
59-			node.is_media_node() &&
60-			(name === 'currentTime' || name === 'played')
61-	},
62-	{
63:		event_names: ['durationchange'],
64:		filter: (node: Element, name: string) =>
65-			node.is_media_node() &&
66-			name === 'duration'
67-	},
68-	{
69:		event_names: ['play', 'pause'],
70:		filter: (node: Element, name: string) =>
71-			node.is_media_node() &&
72-			name === 'paused'
73-	},
74-	{
75:		event_names: ['progress'],
76:		filter: (node: Element, name: string) =>
77-			node.is_media_node() &&
78-			name === 'buffered'
79-	},
80-	{
81:		event_names: ['loadedmetadata'],
82:		filter: (node: Element, name: string) =>
83-			node.is_media_node() &&
84-			(name === 'buffered' || name === 'seekable')
85-	},
86-	{
87:		event_names: ['volumechange'],
88:		filter: (node: Element, name: string) =>
89-			node.is_media_node() &&
90-			name === 'volume'
91-	},
92-	{
93:		event_names: ['ratechange'],
94:		filter: (node: Element, name: string) =>
95-			node.is_media_node() &&
96-			name === 'playbackRate'
97-	},
98-
99-	// details event
100-	{
101:		event_names: ['toggle'],
102:		filter: (node: Element, _name: string) =>
103-			node.name === 'details'
104-	},
105-];
106-
107-export default class ElementWrapper extends Wrapper {
108-	node: Element;
--
391:			.filter((attr) => attr.type === 'Attribute')
392-			.map((attr) => `${quote_name_if_necessary(attr.name)}: true`)
393-			.join(', ');
394-
395-		const name = this.node.namespace
396-			? this.node.name
397-			: this.node.name.toUpperCase();
--
417:		const groups = events
418-			.map(event => ({
419:				events: event.event_names,
420-				bindings: this.bindings
421:					.filter(binding => binding.node.name !== 'this')
422:					.filter(binding => event.filter(this.node, binding.node.name))
423-			}))
424:			.filter(group => group.bindings.length);
425-
426-		groups.forEach(group => {
427:			const handler = renderer.component.get_unique_name(`${this.var}_${group.events.join('_')}_handler`);
428-
429-			renderer.component.add_var({
430-				name: handler,
431-				internal: true,
432-				referenced: true
433-			});
--
450:			// media bindings — awkward special case. The native timeupdate events
451-			// fire too infrequently, so we need to take matters into our
452-			// own hands
453-			let animation_frame;
454:			if (group.events[0] === 'timeupdate') {
455-				animation_frame = block.get_unique_name(`${this.var}_animationframe`);
456-				block.add_variable(animation_frame);
457-			}
458-
459-			const has_local_function = contextual_dependencies.size > 0 || needs_lock || animation_frame;
460-
--
484:					${Array.from(dependencies).filter(dep => dep[0] !== '$').map(dep => `${this.renderer.component.invalidate(dep)};`)}
485-				}
486-			`);
487-
488:			group.events.forEach(name => {
489-				if (name === 'resize') {
490-					// special case
491-					const resize_listener = block.get_unique_name(`${this.var}_resize_listener`);
492-					block.add_variable(resize_listener);
493-
494-					block.builders.mount.add_line(
--
531:			if (group.events[0] === 'resize') {
532-				block.builders.hydrate.add_line(
533-					`@add_render_callback(() => ${callee}.call(${this.var}));`
534-				);
535-			}
536-		});
537-
--
577:			.filter(attr => attr.type === 'Attribute' || attr.type === 'Spread')
578-			.forEach(attr => {
579-				const condition = attr.dependencies.size > 0
580-					? `(${[...attr.dependencies].map(d => `changed.${d}`).join(' || ')})`
581-					: null;
582-

~~~

#### 3. bash

~~~
cd /testbed && cat test/js/samples/input-files/*; sed -n 480,580p src/compiler/compile/nodes/Element.ts; grep -rnE "type=[\"']?file" test site/content --include=*.svelte --include=*.md --include=*.js | grep -v node_modules; grep -rnE "bind:files|input.*change|change.*input" site/content src | head -20; git log --oneline -5 -- test/js/samples/input-files; git diff package.json; ls test/runtime/samples | grep -E "binding-input|spread-input"; cat test/js/index.js mocha.opts
~~~

**Result 3**

~~~
exit code 0, 0.8s
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	attr,
	detach,
	element,
	init,
	insert,
	listen,
	noop,
	safe_not_equal
} from "svelte/internal";

function create_fragment(ctx) {
	var input, dispose;

	return {
		c() {
			input = element("input");
			attr(input, "type", "file");
			input.multiple = true;
			dispose = listen(input, "input", ctx.input_input_handler);
		},

		m(target, anchor) {
			insert(target, input, anchor);
		},

		p: noop,
		i: noop,
		o: noop,

		d(detaching) {
			if (detaching) {
				detach(input);
			}

			dispose();
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let { files } = $$props;

	function input_input_handler() {
		files = this.files;
		$$invalidate('files', files);
	}

	$$self.$set = $$props => {
		if ('files' in $$props) $$invalidate('files', files = $$props.files);
	};

	return { files, input_input_handler };
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, ["files"]);
	}
}

export default Component;<script>
	export let files;
</script>

<input type="file" multiple bind:files>
			const value = attribute.get_static_value();

			if (value === true) {
				component.error(attribute, {
					code: `missing-type`,
					message: `'type' attribute must be specified`
				});
			}

			return value;
		};

		this.bindings.forEach(binding => {
			const { name } = binding;

			if (name === 'value') {
				if (
					this.name !== 'input' &&
					this.name !== 'textarea' &&
					this.name !== 'select'
				) {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'value' is not a valid binding on <${this.name}> elements`
					});
				}

				if (this.name === 'select') {
					const attribute = this.attributes.find(
						(attribute: Attribute) => attribute.name === 'multiple'
					);

					if (attribute && !attribute.is_static) {
						component.error(attribute, {
							code: `dynamic-multiple-attribute`,
							message: `'multiple' attribute cannot be dynamic if select uses two-way binding`
						});
					}
				} else {
					check_type_attribute();
				}
			} else if (name === 'checked' || name === 'indeterminate') {
				if (this.name !== 'input') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'${name}' is not a valid binding on <${this.name}> elements`
					});
				}

				const type = check_type_attribute();

				if (type !== 'checkbox') {
					let message = `'${name}' binding can only be used with <input type="checkbox">`;
					if (type === 'radio') message += ` — for <input type="radio">, use 'group' binding`;
					component.error(binding, { code: `invalid-binding`, message });
				}
			} else if (name === 'group') {
				if (this.name !== 'input') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'group' is not a valid binding on <${this.name}> elements`
					});
				}

				const type = check_type_attribute();

				if (type !== 'checkbox' && type !== 'radio') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'group' binding can only be used with <input type="checkbox"> or <input type="radio">`
					});
				}
			} else if (name === 'files') {
				if (this.name !== 'input') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'files' is not a valid binding on <${this.name}> elements`
					});
				}

				const type = check_type_attribute();

				if (type !== 'file') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'files' binding can only be used with <input type="file">`
					});
				}

			} else if (name === 'open') {
				if (this.name !== 'details') {
					component.error(binding, {
						code: `invalid-binding`,
						message: `'${name}' binding can only be used with <details>`
					});
				}
			} else if (
				name === 'currentTime' ||
				name === 'duration' ||
				name === 'paused' ||
test/js/samples/input-files/input.svelte:5:<input type="file" multiple bind:files>
test/server-side-rendering/samples/bindings-readonly/main.svelte:42:  type="file"
site/content/blog/2018-04-18-version-2.md:62:...then Svelte would first look at the function arguments to see which values `d` depended on, and then it would write code that updated `d` whenever those values changed, by injecting them into the function. That's cool, because it allows you to derive complex values from your component's inputs without worrying about when they need to recomputed, but it's also... *weird*. JavaScript doesn't work that way!
site/content/tutorial/10-transitions/08-deferred-transitions/app-b/App.svelte:69:				<input type=checkbox on:change={() => mark(todo, true)}>
site/content/tutorial/10-transitions/08-deferred-transitions/app-b/App.svelte:84:				<input type=checkbox checked on:change={() => mark(todo, false)}>
site/content/tutorial/10-transitions/08-deferred-transitions/app-a/App.svelte:66:				<input type=checkbox on:change={() => mark(todo, true)}>
site/content/tutorial/10-transitions/08-deferred-transitions/app-a/App.svelte:77:				<input type=checkbox checked on:change={() => mark(todo, false)}>
site/content/tutorial/11-animations/01-animate/app-b/App.svelte:71:				<input type=checkbox on:change={() => mark(todo, true)}>
site/content/tutorial/11-animations/01-animate/app-b/App.svelte:87:				<input type=checkbox checked on:change={() => mark(todo, false)}>
site/content/tutorial/11-animations/01-animate/app-a/App.svelte:69:				<input type=checkbox on:change={() => mark(todo, true)}>
site/content/tutorial/11-animations/01-animate/app-a/App.svelte:84:				<input type=checkbox checked on:change={() => mark(todo, false)}>
site/content/tutorial/06-bindings/01-text-inputs/text.md:15:This means that not only will changes to the value of `name` update the input value, but changes to the input value will update `name`.
site/content/tutorial/18-debugging/01-debug/text.md:15:If you now open your devtools and start interacting with the `<input>` elements, you'll trigger the debugger as the value of `user` changes.
src/compiler/compile/render_dom/wrappers/Element/index.ts:44:		event_names: ['change', 'input'],
src/compiler/compile/internal_exports.ts:2:export default new Set(["SvelteComponent","SvelteComponentDev","SvelteElement","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","assign","attr","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_element","claim_text","clear_loops","createEventDispatcher","create_animation","create_bidirectional_transition","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","debug","destroy_block","destroy_component","destroy_each","detach","detach_after","detach_before","detach_between","dirty_components","each","element","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_slot_changes","get_slot_context","get_spread_update","get_store_value","globals","group_outros","handle_promise","identity","init","insert","intros","invalid_attribute_name_character","is_client","is_function","is_promise","listen","loop","measure","missing_component","mount_component","noop","not_equal","now","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_input_type","set_now","set_raf","set_style","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","validate_component","validate_store","xlink_attr"]);
a07eac43 update API reference docs (#2206)
21d56c9e Tidy up (#2252)
83a9b6af default to accessors: false (#2144)
b162de80 update JS tests
ca0e5df0 update parser and js tests
diff --git a/package.json b/package.json
index 1f40d178..63f9a62f 100644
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
@@ -99,6 +99,5 @@
     ],
     "sourceMap": true,
     "instrument": true
-  },
-  "dependencies": {}
+  }
 }
binding-input-checkbox
binding-input-checkbox-deep-contextual
binding-input-checkbox-deep-contextual-b
binding-input-checkbox-group
binding-input-checkbox-group-outside-each
binding-input-checkbox-indeterminate
binding-input-checkbox-with-event-in-each
binding-input-number
binding-input-radio-group
binding-input-range
binding-input-range-change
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
binding-input-with-event
import * as assert from "assert";
import * as fs from "fs";
import * as path from "path";
import { loadConfig, svelte } from "../helpers.js";

describe("js", () => {
	fs.readdirSync("test/js/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve("test/js/samples", dir);
			const config = loadConfig(`${dir}/_config.js`);

			const input = fs.readFileSync(`${dir}/input.svelte`, "utf-8").replace(/\s+$/, "");

			let actual;

			try {
				const options = Object.assign(config.options || {});

				actual = svelte.compile(input, options).js.code.replace(/generated by Svelte v\d+\.\d+\.\d+(-\w+\.\d+)?/, 'generated by Svelte vX.Y.Z');
			} catch (err) {
				console.log(err.frame);
				throw err;
			}

			const output = `${dir}/_actual.js`;
			fs.writeFileSync(output, actual);

			const expected = fs.readFileSync(`${dir}/expected.js`, "utf-8");

			assert.equal(
				actual.trim().replace(/^[ \t]+$/gm, ""),
				expected.trim().replace(/^[ \t]+$/gm, "")
			);
		});
	});
});
test/test.js
~~~

#### 4. bash

~~~
cd /testbed && cat test/runtime/samples/binding-input-checkbox/*; ls -la compiler.js internal; sed -n 430,490p src/compiler/compile/render_dom/wrappers/Element/index.ts; ls test/validator/samples | grep -i -E "bind.*(input|file|value|type)"
~~~

**Result 4**

~~~
exit code 0, 0.4s
export default {
	props: {
		foo: true
	},

	html: `
		<input type="checkbox">
		<p>true</p>
	`,

	ssrHtml: `
		<input type="checkbox" checked>
		<p>true</p>
	`,

	async test({ assert, component, target, window }) {
		const input = target.querySelector('input');
		assert.equal(input.checked, true);

		const event = new window.Event('change');

		input.checked = false;
		await input.dispatchEvent(event);

		assert.htmlEqual(target.innerHTML, `
			<input type="checkbox">
			<p>false</p>
		`);

		component.foo = true;
		assert.equal(input.checked, true);
		assert.htmlEqual(target.innerHTML, `
			<input type="checkbox">
			<p>true</p>
		`);
	}
};
<script>
	export let foo;
</script>

<input type='checkbox' bind:checked={foo}>
<p>{foo}</p>-rw-r--r-- 1 root root 391725 Aug 28  2025 compiler.js

internal:
total 96
drwxr-xr-x 2 root root  4096 Aug 28  2025 .
drwxr-xr-x 1 root root  4096 Dec 22 03:15 ..
-rw-r--r-- 1 root root    48 Aug 28  2025 index.d.ts
-rw-r--r-- 1 root root 38129 Aug 28  2025 index.js
-rw-r--r-- 1 root root 35357 Aug 28  2025 index.mjs
-rw-r--r-- 1 root root    77 Aug 28  2025 package.json
				name: handler,
				internal: true,
				referenced: true
			});

			// TODO figure out how to handle locks
			const needs_lock = group.bindings.some(binding => binding.needs_lock);

			const dependencies = new Set();
			const contextual_dependencies = new Set();

			group.bindings.forEach(binding => {
				// TODO this is a mess
				add_to_set(dependencies, binding.get_dependencies());
				add_to_set(contextual_dependencies, binding.node.expression.contextual_dependencies);
				add_to_set(contextual_dependencies, binding.handler.contextual_dependencies);

				binding.render(block, lock);
			});

			// media bindings — awkward special case. The native timeupdate events
			// fire too infrequently, so we need to take matters into our
			// own hands
			let animation_frame;
			if (group.events[0] === 'timeupdate') {
				animation_frame = block.get_unique_name(`${this.var}_animationframe`);
				block.add_variable(animation_frame);
			}

			const has_local_function = contextual_dependencies.size > 0 || needs_lock || animation_frame;

			let callee;

			// TODO dry this out — similar code for event handlers and component bindings
			if (has_local_function) {
				// need to create a block-local function that calls an instance-level function
				block.builders.init.add_block(deindent`
					function ${handler}() {
						${animation_frame && deindent`
						@_cancelAnimationFrame(${animation_frame});
						if (!${this.var}.paused) ${animation_frame} = @raf(${handler});`}
						${needs_lock && `${lock} = true;`}
						ctx.${handler}.call(${this.var}${contextual_dependencies.size > 0 ? ', ctx' : ''});
					}
				`);

				callee = handler;
			} else {
				callee = `ctx.${handler}`;
			}

			this.renderer.component.partly_hoisted.push(deindent`
				function ${handler}(${contextual_dependencies.size > 0 ? `{ ${Array.from(contextual_dependencies).join(', ')} }` : ``}) {
					${group.bindings.map(b => b.handler.mutation)}
					${Array.from(dependencies).filter(dep => dep[0] !== '$').map(dep => `${this.renderer.component.invalidate(dep)};`)}
				}
			`);

			group.events.forEach(name => {
				if (name === 'resize') {
					// special case
binding-input-checked
binding-input-type-boolean
binding-input-type-dynamic
binding-invalid-value
binding-invalid-value-global
window-binding-invalid-value

~~~

**Assistant**

~~~
Every `<input type="file">` binding listens for `input`, which Safari doesn't fire here. Checkbox, radio and select bindings already use `change`. I'll write the tests first.
~~~

#### 5. edit

~~~
{
 "path": "/testbed/test/js/samples/input-files/expected.js",
 "old": "listen(input, \"input\", ctx.input_input_handler)",
 "new": "listen(input, \"change\", ctx.input_change_handler)"
}
~~~

**Result 5**

~~~
Edited /testbed/test/js/samples/input-files/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. edit

~~~
{
 "path": "/testbed/test/js/samples/input-files/expected.js",
 "old": "\tfunction input_input_handler() {",
 "new": "\tfunction input_change_handler() {"
}
~~~

**Result 6**

~~~
Edited /testbed/test/js/samples/input-files/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. edit

~~~
{
 "path": "/testbed/test/js/samples/input-files/expected.js",
 "old": "\treturn { files, input_input_handler };",
 "new": "\treturn { files, input_change_handler };"
}
~~~

**Result 7**

~~~
Edited /testbed/test/js/samples/input-files/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-files/main.svelte",
 "content": "<script>\n\texport let files = [];\n\texport let logs = [];\n\n\t$: logs.push(files);\n</script>\n\n<input\n\t\ttype=\"file\"\n\t\taccept=\"image/*\"\n\t\tclass=\"w-full h-full cursor-pointer\"\n\t\tbind:files />\n<p>{files.length}</p>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/binding-input-files/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-files/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<input type=\"file\" accept=\"image/*\" class=\"w-full h-full cursor-pointer\">\n\t\t<p>0</p>\n\t`,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst input = target.querySelector('input');\n\t\tconst files = [new window.File([''], 'a.png')];\n\n\t\t// a FileList can't be constructed by hand\n\t\tObject.defineProperty(input, 'files', { value: files });\n\n\t\t// Safari only fires `change` for file inputs\n\t\tawait input.dispatchEvent(new window.Event('change'));\n\n\t\tassert.equal(component.files, files);\n\t\tassert.equal(component.logs.length, 2);\n\t\tassert.equal(component.logs[1], files);\n\t\tassert.equal(target.querySelector('p').textContent, '1');\n\t}\n};\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/binding-input-files/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-file-value/main.svelte",
 "content": "<script>\n\texport let items = [{ path: '' }, { path: '' }];\n</script>\n\n{#each items as item}\n\t<input type=file bind:value={item.path}>\n\t<p>{item.path}</p>\n{/each}\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/binding-input-file-value/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-file-value/_config.js",
 "content": "export default {\n\tskip_if_ssr: true,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst input = target.querySelectorAll('input')[1];\n\n\t\tObject.defineProperty(input, 'value', { value: 'C:\\\\fakepath\\\\a.png' });\n\t\tawait input.dispatchEvent(new window.Event('change'));\n\n\t\tassert.equal(component.items[0].path, '');\n\t\tassert.equal(component.items[1].path, 'C:\\\\fakepath\\\\a.png');\n\t\tassert.equal(target.querySelectorAll('p')[1].textContent, 'C:\\\\fakepath\\\\a.png');\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/binding-input-file-value/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cd /testbed && grep -n "skip_if_ssr\|config.skip\|accessors" test/runtime/index.js test/server-side-rendering/index.js; npx mocha --opts mocha.opts -g "input-file" 2>&1 | tail -90
~~~

**Result 12**

~~~
exit code 0, 9.2s
test/runtime/index.js:56:		if (hydrate && config.skip_if_hydrate) return;
test/runtime/index.js:62:		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
test/runtime/index.js:78:			compileOptions.accessors = 'accessors' in config ? config.accessors : true;
test/server-side-rendering/index.js:93:		if (config.skip_if_ssr) return;
test/server-side-rendering/index.js:95:		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {
  '\tlisten,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tvar input, dispose;\n' +
  '\n' +
  '\treturn {\n' +
  '\t\tc() {\n' +
  '\t\t\tinput = element("input");\n' +
  '\t\t\tattr(input, "type", "file");\n' +
  '\t\t\tinput.multiple = true;\n' +
 ...
      + expected - actual

            c() {
                input = element("input");
                attr(input, "type", "file");
                input.multiple = true;
      -			dispose = listen(input, "input", ctx.input_input_handler);
      +			dispose = listen(input, "change", ctx.input_change_handler);
            },

            m(target, anchor) {
                insert(target, input, anchor);
--

       function instance($$self, $$props, $$invalidate) {
        let { files } = $$props;

      -	function input_input_handler() {
      +	function input_change_handler() {
            files = this.files;
            $$invalidate('files', files);
        }

        $$self.$set = $$props => {
            if ('files' in $$props) $$invalidate('files', files = $$props.files);
        };

      -	return { files, input_input_handler };
      +	return { files, input_change_handler };
       }

       class Component extends SvelteComponent {
        constructor(options) {

      at Context.<anonymous> (test/js/index.js:39:11)
      at processImmediate (node:internal/timers:466:21)

  2) runtime
       binding-input-file-value :

      AssertionError [ERR_ASSERTION]: '' == 'C:\\fakepath\\a.png'
      + expected - actual

      +C:\fakepath\a.png

      at Object.test (test/runtime/samples/binding-input-file-value/_config.js:11:10)

  3) runtime
       binding-input-file-value (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       binding-input-files :

      AssertionError [ERR_ASSERTION]: [] == [
  File {}
]
      + expected - actual

      -[]
      +[
      +  "[object File]"
      +]

      at Object.test (test/runtime/samples/binding-input-files/_config.js:17:10)

  5) runtime
       binding-input-files (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

**Assistant**

~~~
The new tests fail for the issue's reason, so now the fix.
~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/index.ts",
 "old": "!/radio|checkbox|range/.test(",
 "new": "!/radio|checkbox|range|file/.test("
}
~~~

**Result 13**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/index.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Element/index.ts",
 "old": "&& /radio|checkbox/.test(",
 "new": "&& /radio|checkbox|file/.test("
}
~~~

**Result 14**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Element/index.ts (1 replacement(s)).
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed && (npm run build 2>&1 | tail -25) && npx mocha --opts mocha.opts 2>&1 | grep -A80 \"passing\"; git diff src; git status --short",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 19.0s
created transition/index.mjs, transition/index.js in 18ms

src/compiler/index.ts → compiler.js...
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Head.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/IfBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Slot.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/PendingBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/ThenBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/CatchBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/ElseBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/EachBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Element.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Head.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/IfBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/InlineComponent.ts -> src/compiler/compile/nodes/shared/map_children.ts
(!) Circular dependency: src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/Title.ts -> src/compiler/compile/nodes/shared/map_children.ts
created compiler.js in 924ms

> svelte@3.6.9 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  2228 passing (7s)
  39 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-672088/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:340:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:329:50)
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



diff --git a/src/compiler/compile/render_dom/wrappers/Element/index.ts b/src/compiler/compile/render_dom/wrappers/Element/index.ts
index 9d3f60ac..7c0fd628 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/index.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/index.ts
@@ -26,7 +26,7 @@ const events = [
        event_names: ['input'],
        filter: (node: Element, _name: string) =>
            node.name === 'textarea' ||
-			node.name === 'input' && !/radio|checkbox|range/.test(node.get_static_attribute_value('type') as string)
+			node.name === 'input' && !/radio|checkbox|range|file/.test(node.get_static_attribute_value('type') as string)
    },
    {
        event_names: ['input'],
@@ -38,7 +38,7 @@ const events = [
        event_names: ['change'],
        filter: (node: Element, _name: string) =>
            node.name === 'select' ||
-			node.name === 'input' && /radio|checkbox/.test(node.get_static_attribute_value('type') as string)
+			node.name === 'input' && /radio|checkbox|file/.test(node.get_static_attribute_value('type') as string)
    },
    {
        event_names: ['change', 'input'],
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/Element/index.ts
 M test/js/samples/input-files/expected.js
?? test/runtime/samples/binding-input-file-value/
?? test/runtime/samples/binding-input-files/

~~~

**Assistant**

~~~
`bind:files` should now work in Safari: `<input type="file">` bindings listen for the `change` event instead of `input`. I couldn't try it in Safari itself. The tests simulate it by firing only `change`, which is the event Safari should send when a file is picked.

**Cause:** the compiler treated file inputs like text inputs and listened only for `input`. Checkboxes, radios and selects already used `change`.

**Fix:** I moved `file` from the `input` group to the `change` group in `src/compiler/compile/render_dom/wrappers/Element/index.ts`. This also covers `bind:value` on file inputs, which had the same problem.

**Tests:**
- I updated the expected output in `test/js/samples/input-files`, because the generated handler is now `input_change_handler`. The old version of that file expects the `input` listener, so it will fail against this fix.
- I added two runtime tests: `binding-input-files`, using the issue's input, and `binding-input-file-value`, for `bind:value` inside an `{#each}` block. Both failed before the fix and pass now.

After a rebuild, the full suite has 2228 passing and 2 failing. Both failures are in the `custom-elements` tests, which can't launch Chrome in this container because the `libXss.so.1` library is missing. Those tests therefore didn't run.
~~~

Session completed.
