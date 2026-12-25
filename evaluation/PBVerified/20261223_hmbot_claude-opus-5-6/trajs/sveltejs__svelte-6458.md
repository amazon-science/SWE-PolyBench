# sveltejs__svelte-6458

Local evaluation result: unresolved.

Submitted patch SHA-256: `5abf34d0b5afdbaf5cb2a659d94ce737c982c2fae53814eea3facbbe095809ea`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat package.json | grep -A25 '"scripts"'; head -20 CHANGELOG.md; cat src/compiler/compile/render_ssr/handlers/Element.ts src/compiler/compile/render_ssr/handlers/shared/get_attribute_value.ts; grep -n "add_attribute\|boolean_attributes" -r src; cat src/runtime/internal/ssr.ts
~~~

#### 2. bash

~~~
cd /testbed; ls test/server-side-rendering/samples | head -120; grep -rln 'v ? (\|add_attribute' test --include=*.js --include=*.html | head -30; grep -rl "bind:" test/server-side-rendering/samples; cat test/server-side-rendering/index.js; git log --oneline -8 -- src/compiler/compile/render_ssr/handlers/Element.ts
~~~

**Result 1**

~~~
exit code 0, 0.8s
b662c7fd4 [chore] move compiler warnings/errors to dedicate files (#6503)
f2ca8bc64 [docs] Fixed typo 'site-repl' -> 'svelte-repl', with minor change to a sentence's structure (#6498)
8457a73ce [docs] adjust function name (#6495)
 M package-lock.json
 M package.json
  "scripts": {
    "test": "mocha",
    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
    "quicktest": "mocha",
    "precoverage": "c8 mocha",
    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "build": "rollup -c && npm run tsd",
    "prepare": "npm run build",
    "dev": "rollup -cw",
    "pretest": "npm run build",
    "posttest": "agadoo internal/index.mjs",
    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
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
# Svelte changelog

## Unreleased

* Expose `svelte/ssr` which exported lifecycle methods as noop ([#6416](https://github.com/sveltejs/svelte/pull/6416))
* Add `trusted` event modifier ([#6137](https://github.com/sveltejs/svelte/issues/6137))
* Add `varsReport` compiler option ([#6192](https://github.com/sveltejs/svelte/pull/6192))
* Throw compiler error when passing empty directive names ([#6299](https://github.com/sveltejs/svelte/issues/6299))
* Update `periscopic` to allow for export of anonymous function or class ([#3275](https://github.com/sveltejs/svelte/issues/3275))
* Fix `preserveComments` in SSR mode ([#4730](https://github.com/sveltejs/svelte/issues/4730))
* Fix compiler error when using `:where()` inside `:global()` ([#6434](https://github.com/sveltejs/svelte/issues/6434))
* Fix erroneous `unknown prop` warning when using slot on a component ([#6065](https://github.com/sveltejs/svelte/pull/6065))
* Fix :global() with pseudo element should be considered as global ([#6470](https://github.com/sveltejs/svelte/pull/6470))
* New a11y warning `a11y-mouse-events-have-key-events` which checks that `mouseover`/`mouseout` are accompanied by `focus`/`blur` event handlers ([#5938](https://github.com/sveltejs/svelte/pull/5938))
* Remove deprecated `a11y-no-onchange warning` ([#6457](https://github.com/sveltejs/svelte/issues/6457))
* Remove `a11y-media-has-caption` from `audio` elements ([#6054](https://github.com/sveltejs/svelte/issues/6054))

## 3.38.3

* Speed up hydration by reducing amount of element reorderings ([#4308](https://github.com/sveltejs/svelte/issues/4308))
import { is_void } from '../../../utils/names';
import { get_attribute_value, get_class_attribute_value } from './shared/get_attribute_value';
import { boolean_attributes } from './shared/boolean_attributes';
import Renderer, { RenderOptions } from '../Renderer';
import Element from '../../nodes/Element';
import { x } from 'code-red';
import Expression from '../../nodes/shared/Expression';
import remove_whitespace_children from './utils/remove_whitespace_children';
import fix_attribute_casing from '../../render_dom/wrappers/Element/fix_attribute_casing';
import { namespaces } from '../../../utils/namespaces';

export default function(node: Element, renderer: Renderer, options: RenderOptions) {

	const children = remove_whitespace_children(node.children, node.next);

	// awkward special case
	let node_contents;

	const contenteditable = (
		node.name !== 'textarea' &&
		node.name !== 'input' &&
		node.attributes.some((attribute) => attribute.name === 'contenteditable')
	);

	renderer.add_string(`<${node.name}`);

	const class_expression_list = node.classes.map(class_directive => {
		const { expression, name } = class_directive;
		const snippet = expression ? expression.node : x`#ctx.${name}`; // TODO is this right?
		return x`${snippet} ? "${name}" : ""`;
	});
	if (node.needs_manual_style_scoping) {
		class_expression_list.push(x`"${node.component.stylesheet.id}"`);
	}
	const class_expression =
		class_expression_list.length > 0 &&
		class_expression_list.reduce((lhs, rhs) => x`${lhs} + ' ' + ${rhs}`);

	if (node.attributes.some(attr => attr.is_spread)) {
		// TODO dry this out
		const args = [];
		node.attributes.forEach(attribute => {
			if (attribute.is_spread) {
				args.push(x`@escape_object(${attribute.expression.node})`);
			} else {
				const attr_name = node.namespace === namespaces.foreign ? attribute.name : fix_attribute_casing(attribute.name);
				const name = attribute.name.toLowerCase();
				if (name === 'value' && node.name.toLowerCase() === 'textarea') {
					node_contents = get_attribute_value(attribute);
				} else if (attribute.is_true) {
					args.push(x`{ ${attr_name}: true }`);
				} else if (
					boolean_attributes.has(name) &&
					attribute.chunks.length === 1 &&
					attribute.chunks[0].type !== 'Text'
				) {
					// a boolean attribute with one non-Text chunk
					args.push(x`{ ${attr_name}: ${(attribute.chunks[0] as Expression).node} || null }`);
				} else if (attribute.chunks.length === 1 && attribute.chunks[0].type !== 'Text') {
					const snippet = (attribute.chunks[0] as Expression).node;
					args.push(x`{ ${attr_name}: @escape_attribute_value(${snippet}) }`);
				} else {
					args.push(x`{ ${attr_name}: ${get_attribute_value(attribute)} }`);
				}
			}
		});

		renderer.add_expression(x`@spread([${args}], ${class_expression})`);
	} else {
		let add_class_attribute = !!class_expression;
		node.attributes.forEach(attribute => {
			const name = attribute.name.toLowerCase();
			const attr_name = node.namespace === namespaces.foreign ? attribute.name : fix_attribute_casing(attribute.name);
			if (name === 'value' && node.name.toLowerCase() === 'textarea') {
				node_contents = get_attribute_value(attribute);
			} else if (attribute.is_true) {
				renderer
...[1582 characters omitted]...
Content' ? x`@escape($$value)` : x`$$value`;
		} else if (binding.name === 'value' && node.name === 'textarea') {
			const snippet = expression.node;
			node_contents = x`${snippet} || ""`;
		} else {
			const snippet = expression.node;
			renderer.add_expression(x`@add_attribute("${name}", ${snippet}, 1)`);
		}
	});

	if (options.hydratable && options.head_id) {
		renderer.add_string(` data-svelte="${options.head_id}"`);
	}

	renderer.add_string('>');

	if (node_contents !== undefined) {
		if (contenteditable) {
			renderer.push();
			renderer.render(children, options);
			const result = renderer.pop();

			renderer.add_expression(x`($$value => $$value === void 0 ? ${result} : $$value)(${node_contents})`);
		} else {
			renderer.add_expression(node_contents);
		}

		if (!is_void(node.name)) {
			renderer.add_string(`</${node.name}>`);
		}
	} else {
		renderer.render(children, options);

		if (!is_void(node.name)) {
			renderer.add_string(`</${node.name}>`);
		}
	}
}

import Attribute from '../../../nodes/Attribute';
import { string_literal } from '../../../utils/stringify';
import Text from '../../../nodes/Text';
import { x } from 'code-red';
import Expression from '../../../nodes/shared/Expression';
import { Expression as ESTreeExpression } from 'estree';

export function get_class_attribute_value(attribute: Attribute): ESTreeExpression {
	// handle special case — `class={possiblyUndefined}` with scoped CSS
	if (attribute.chunks.length === 2 && (attribute.chunks[1] as Text).synthetic) {
		const value = (attribute.chunks[0] as Expression).node;
		return x`@escape(@null_to_empty(${value})) + "${(attribute.chunks[1] as Text).data}"`;
	}

	return get_attribute_value(attribute);
}

export function get_attribute_value(attribute: Attribute): ESTreeExpression {
	if (attribute.chunks.length === 0) return x`""`;

	return attribute.chunks
		.map((chunk) => {
			return chunk.type === 'Text'
				? string_literal(chunk.data.replace(/"/g, '&quot;')) as ESTreeExpression
				: x`@escape(${chunk.node})`;
		})
		.reduce((lhs, rhs) => x`${lhs} + ${rhs}`);
}
src/runtime/internal/ssr.ts:3:import { boolean_attributes } from '../../compiler/compile/render_ssr/handlers/shared/boolean_attributes';
src/runtime/internal/ssr.ts:25:		else if (boolean_attributes.has(name.toLowerCase())) {
src/runtime/internal/ssr.ts:142:export function add_attribute(name, value, boolean) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:330:		this.add_attributes(block);
src/compiler/compile/render_dom/wrappers/Element/index.ts:584:	add_attributes(block: Block) {
src/compiler/compile/render_ssr/handlers/shared/boolean_attributes.ts:2:export const boolean_attributes = new Set([
src/compiler/compile/render_ssr/handlers/Element.ts:3:import { boolean_attributes } from './shared/boolean_attributes';
src/compiler/compile/render_ssr/handlers/Element.ts:53:					boolean_attributes.has(name) &&
src/compiler/compile/render_ssr/handlers/Element.ts:79:				boolean_attributes.has(name) &&
src/compiler/compile/render_ssr/handlers/Element.ts:93:				renderer.add_expression(x`@add_attribute("${attr_name}", ${snippet}, ${boolean_attributes.has(name) ? 1 : 0})`);
src/compiler/compile/render_ssr/handlers/Element.ts:124:			renderer.add_expression(x`@add_attribute("${name}", ${snippet}, 1)`);
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","attribute_to_object","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_html_tag","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","end_hydrating","escape","escape_attribute_value","escape_object","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_custom_elements_slots","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","hasContext","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","start_hydrating","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","trusted","update_await_block_branch","update_keyed_each","update_slot","update_slot_spread","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);
import { set_current_component, current_component } from './lifecycle';
import { run_all, blank_object } from './utils';
import { boolean_attributes } from '../../compiler/compile/render_ssr/handlers/shared/boolean_attributes';

export const invalid_attribute_name_character = /[\s'">/=\u{FDD0}-\u{FDEF}\u{FFFE}\u{FFFF}\u{1FFFE}\u{1FFFF}\u{2FFFE}\u{2FFFF}\u{3FFFE}\u{3FFFF}\u{4FFFE}\u{4FFFF}\u{5FFFE}\u{5FFFF}\u{6FFFE}\u{6FFFF}\u{7FFFE}\u{7FFFF}\u{8FFFE}\u{8FFFF}\u{9FFFE}\u{9FFFF}\u{AFFFE}\u{AFFFF}\u{BFFFE}\u{BFFFF}\u{CFFFE}\u{CFFFF}\u{DFFFE}\u{DFFFF}\u{EFFFE}\u{EFFFF}\u{FFFFE}\u{FFFFF}\u{10FFFE}\u{10FFFF}]/u;
// https://html.spec.whatwg.org/multipage/syntax.html#attributes-2
// https://infra.spec.whatwg.org/#noncharacter

export function spread(args, classes_to_add) {
	const attributes = Object.assign({}, ...args);
	if (classes_to_add) {
		if (attributes.class == null) {
			attributes.class = classes_to_add;
		} else {
			attributes.class += ' ' + classes_to_add;
		}
	}
	let str = '';

	Object.keys(attributes).forEach(name => {
		if (invalid_attribute_name_character.test(name)) return;

		const value = attributes[name];
		if (value === true) str += ' ' + name;
		else if (boolean_attributes.has(name.toLowerCase())) {
			if (value) str += ' ' + name;
		} else if (value != null) {
			str += ` ${name}="${value}"`;
		}
	});

	return str;
}

export const escaped = {
	'"': '&quot;',
	"'": '&#39;',
	'&': '&amp;',
	'<': '&lt;',
	'>': '&gt;'
};

export function escape(html) {
	return String(html).replace(/["'&<>]/g, match => escaped[match]);
}

export function escape_attribute_value(value) {
	return typeof value === 'string' ? escape(value) : value;
}

export function escape_object(obj) {
	const result = {};
	for (const key in obj) {
		result[key] = escape_attribute_value(obj[key]);
	}
	return result;
}

export function each(items, fn) {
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

~~~

**Result 2**

~~~
exit code 0, 0.5s
attribute-boolean
attribute-dynamic
attribute-escape-quotes-spread-2
attribute-escaped-quotes
attribute-escaped-quotes-spread
attribute-spread-with-null
attribute-static
bindings
bindings-readonly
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
test/server-side-rendering/samples/bindings/main.svelte
test/server-side-rendering/samples/component-binding/main.svelte
test/server-side-rendering/samples/component-refs/main.svelte
test/server-side-rendering/samples/component-refs-and-attributes/main.svelte
test/server-side-rendering/samples/bindings-readonly/main.svelte
test/server-side-rendering/samples/text-area-bind/main.svelte
test/server-side-rendering/samples/component-binding-renamed/main.svelte
/usr/bin/cat: test/server-side-rendering/index.js: No such file or directory
bce3641e9 fix escaping attributes in spread in SSR (#6429)
3f990a96b Use SSR rendered as initial html for runtime hydration test (#4444)
1d6e20f2a implement <svelte:fragment> (#4556)
229a16d6e upgrade ESLint config (#5472)
926a2aebd fix render fallback slot content due to whitespace (#4500)
d78f32ee5 fix arrow function precedence (#4385)
7494509df only attach SSR <head> markers when hydratable: true (#4260)
b3582c7fb fix hydrating <head> (#4082)

~~~

#### 3. bash

~~~
cd /testbed; sed -n 72,128p src/compiler/compile/render_ssr/handlers/Element.ts; for d in bindings text-area-bind textarea-value bindings-readonly component-refs-and-attributes; do head -50 test/server-side-rendering/samples/$d/*; done; ls test test/server-side-rendering; cat test/server-side-rendering/index.ts; cat src/compiler/compile/render_ssr/handlers/shared/boolean_attributes.ts; grep -n "set_input_value" -A4 src/runtime/internal/dom.ts
~~~

**Result 3**

~~~
exit code 0, 0.5s
			const name = attribute.name.toLowerCase();
			const attr_name = node.namespace === namespaces.foreign ? attribute.name : fix_attribute_casing(attribute.name);
			if (name === 'value' && node.name.toLowerCase() === 'textarea') {
				node_contents = get_attribute_value(attribute);
			} else if (attribute.is_true) {
				renderer.add_string(` ${attr_name}`);
			} else if (
				boolean_attributes.has(name) &&
				attribute.chunks.length === 1 &&
				attribute.chunks[0].type !== 'Text'
			) {
				// a boolean attribute with one non-Text chunk
				renderer.add_string(' ');
				renderer.add_expression(x`${(attribute.chunks[0] as Expression).node} ? "${attr_name}" : ""`);
			} else if (name === 'class' && class_expression) {
				add_class_attribute = false;
				renderer.add_string(` ${attr_name}="`);
				renderer.add_expression(x`[${get_class_attribute_value(attribute)}, ${class_expression}].join(' ').trim()`);
				renderer.add_string('"');
			} else if (attribute.chunks.length === 1 && attribute.chunks[0].type !== 'Text') {
				const snippet = (attribute.chunks[0] as Expression).node;
				renderer.add_expression(x`@add_attribute("${attr_name}", ${snippet}, ${boolean_attributes.has(name) ? 1 : 0})`);
			} else {
				renderer.add_string(` ${attr_name}="`);
				renderer.add_expression((name === 'class' ? get_class_attribute_value : get_attribute_value)(attribute));
				renderer.add_string('"');
			}
		});
		if (add_class_attribute) {
			renderer.add_expression(x`@add_classes([${class_expression}].join(' ').trim())`);
		}
	}

	node.bindings.forEach(binding => {
		const { name, expression } = binding;

		if (binding.is_readonly) {
			return;
		}

		if (name === 'group') {
			// TODO server-render group bindings
		} else if (contenteditable && (name === 'textContent' || name === 'innerHTML')) {
			node_contents = expression.node;

			// TODO where was this used?
			// value = name === 'textContent' ? x`@escape($$value)` : x`$$value`;
		} else if (binding.name === 'value' && node.name === 'textarea') {
			const snippet = expression.node;
			node_contents = x`${snippet} || ""`;
		} else {
			const snippet = expression.node;
			renderer.add_expression(x`@add_attribute("${name}", ${snippet}, 1)`);
		}
	});

	if (options.hydratable && options.head_id) {
==> test/server-side-rendering/samples/bindings/_expected.html <==
<input value='bar'>
==> test/server-side-rendering/samples/bindings/main.svelte <==
<script>
	export let foo = 'bar';
</script>

<input bind:value={foo} >==> test/server-side-rendering/samples/text-area-bind/_expected.html <==
<textarea>hello</textarea>
==> test/server-side-rendering/samples/text-area-bind/main.svelte <==
<script>
	  let value = 'hello';
</script>

<textarea bind:value></textarea>==> test/server-side-rendering/samples/textarea-value/_expected.html <==
<textarea>42</textarea>
==> test/server-side-rendering/samples/textarea-value/main.svelte <==
<script>
	export let foo = 42;
</script>

<textarea value='{foo}'/>==> test/server-side-rendering/samples/bindings-readonly/_expected.html <==
<div></div>
<audio></audio>
<video></video>
<input type="file">

==> test/server-side-rendering/samples/bindings-readonly/main.svelte <==
<script>
	export let clientWidth = 1;
	export let clientHeight = 2;
	export let offsetHeight = 3;
	export let offsetWidth = 4;

	export let audioDuration = 5;
	export let audioBuffered = 6;
	export let audioSeekable = 7;
	export let audioPlayed = 8;

	export let videoDuration = 9;
	export let videoBuffered = 10;
	export let videoSeekable = 11;
	export let videoPlayed = 12;

	export let value = '/some/file';
</script>

<div
	bind:clientWidth
	bind:clientHeight
	bind:offsetWidth
	bind:offsetHeight
></div>

<audio
	bind:duration="{audioDuration}"
	bind:buffered="{audioBuffered}"
	bind:seekable="{audioSeekable}"
	bind:played="{audioPlayed}"
></audio>

<video
	bind:duration="{videoDuration}"
	bind:buffered="{videoBuffered}"
	bind:seekable="{videoSeekable}"
	bind:played="{videoPlayed}"
></video>

<input
  type="file"
	bind:value
/>
==> test/server-side-rendering/samples/component-refs-and-attributes/Widget.svelte <==
<script>
	export let foo;
</script>

<p>{foo}</p>

==> test/server-side-rendering/samples/component-refs-and-attributes/_expected.html <==
<div><p>42</p></div>

==> test/server-side-rendering/samples/component-refs-and-attributes/main.svelte <==
<script>
	export let widget;

	import Widget from './Widget.svelte';

	export let foo = 42;
</script>

<div><Widget bind:this={widget} foo='{foo}'/></div>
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

test/server-side-rendering:
index.ts
samples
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
// source: https://html.spec.whatwg.org/multipage/indices.html
export const boolean_attributes = new Set([
	'allowfullscreen',
	'allowpaymentrequest',
	'async',
	'autofocus',
	'autoplay',
	'checked',
	'controls',
	'default',
	'defer',
	'disabled',
	'formnovalidate',
	'hidden',
	'ismap',
	'loop',
	'multiple',
	'muted',
	'nomodule',
	'novalidate',
	'open',
	'playsinline',
	'readonly',
	'required',
	'reversed',
	'selected'
]);
420:export function set_input_value(input, value) {
421-	input.value = value == null ? '' : value;
422-}
423-
424-export function set_input_type(input, type) {

~~~

#### 4. bash

~~~
cd /testbed; cat src/compiler/compile/nodes/Binding.ts; grep -n "ssrHtml" -r test/runtime/index.ts; grep -rl ssrHtml test/runtime/samples | wc -l; ls test/runtime/samples | grep binding; grep -n "value" src/compiler/compile/render_dom/wrappers/Element/Binding.ts | head -60; grep -n "is_readonly\|bind:" -r src/compiler/compile/nodes/Element.ts; git log --oneline -8 -S'add_attribute' -- src test
~~~

**Result 4**

~~~
exit code 0, 1.5s
import Node from './shared/Node';
import get_object from '../utils/get_object';
import Expression from './shared/Expression';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import {dimensions} from '../../utils/patterns';
import { Node as ESTreeNode } from 'estree';
import { TemplateNode } from '../../interfaces';
import Element from './Element';
import InlineComponent from './InlineComponent';
import Window from './Window';
import { clone } from '../../utils/clone';
import compiler_errors from '../compiler_errors';

// TODO this should live in a specific binding
const read_only_media_attributes = new Set([
	'duration',
	'buffered',
	'seekable',
	'played',
	'seeking',
	'ended',
	'videoHeight',
	'videoWidth'
]);

export default class Binding extends Node {
	type: 'Binding';
	name: string;
	expression: Expression;
	raw_expression: ESTreeNode; // TODO exists only for bind:this — is there a more elegant solution?
	is_contextual: boolean;
	is_readonly: boolean;

	constructor(component: Component, parent: Element | InlineComponent | Window, scope: TemplateScope, info: TemplateNode) {
		super(component, parent, scope, info);

		if (info.expression.type !== 'Identifier' && info.expression.type !== 'MemberExpression') {
			component.error(info, compiler_errors.invalid_directive_value);
		}

		this.name = info.name;
		this.expression = new Expression(component, this, scope, info.expression);
		this.raw_expression = clone(info.expression);

		const { name } = get_object(this.expression.node);

		this.is_contextual = Array.from(this.expression.references).some(name => scope.names.has(name));

		// make sure we track this as a mutable ref
		if (scope.is_let(name)) {
			component.error(this, compiler_errors.invalid_binding_let);
		} else if (scope.names.has(name)) {
			if (scope.is_await(name)) {
				component.error(this, compiler_errors.invalid_binding_await);
			}

			scope.dependencies_for_name.get(name).forEach(name => {
				const variable = component.var_lookup.get(name);
				if (variable) {
					variable.mutated = true;
				}
			});
		} else {
			const variable = component.var_lookup.get(name);

			if (!variable || variable.global) {
				component.error(this.expression.node as any, compiler_errors.binding_undeclared(name));
			}

			variable[this.expression.node.type === 'MemberExpression' ? 'mutated' : 'reassigned'] = true;

			if (info.expression.type === 'Identifier' && !variable.writable) {
				component.error(this.expression.node as any, compiler_errors.invalid_binding_writibale);
			}
		}

		const type = parent.get_static_attribute_value('type');

		this.is_readonly =
			dimensions.test(this.name) ||
			(isElement(parent) &&
				((parent.is_media_node() && read_only_media_attributes.has(this.name)) ||
					(parent.name === 'input' && type === 'file')) /* TODO others? */);
	}

	is_readonly_media_attribute() {
		return read_only_media_attributes.has(this.name);
	}
}

function isElement(node: Node): node is Element {
	return !!(node as any).is_media_node;
}
58
binding-audio-currenttime-duration-volume
binding-circular
binding-contenteditable-html
binding-contenteditable-html-initial
binding-contenteditable-text
binding-contenteditable-text-initial
binding-details-open
binding-indirect
binding-indirect-computed
binding-indirect-spread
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
binding-select
binding-select-implicit-option-value
binding-select-in-each-block
binding-select-in-yield
binding-select-initial-value
binding-select-initial-value-undefined
binding-select-late
binding-select-late-2
binding-select-late-3
binding-select-multiple
binding-select-optgroup
binding-store
binding-store-deep
binding-textarea
binding-this
binding-this-and-value
binding-this-component-computed-key
binding-this-component-each-block
binding-this-component-each-block-value
binding-this-component-reactive
binding-this-each-block-property
binding-this-each-block-property-2
binding-this-each-block-property-component
binding-this-each-object-props
binding-this-each-object-spread
binding-this-element-reactive
binding-this-element-reactive-b
binding-this-no-innerhtml
binding-this-store
binding-this-unset
binding-this-with-context
binding-using-props
binding-width-height-a11y
binding-width-height-z-index
bindings-before-onmount
bindings-coalesced
bindings-global-dependency
component-binding
component-binding-aliased
component-binding-blowback
component-binding-blowback-b
component-binding-blowback-c
component-binding-blowback-d
component-binding-blowback-e
component-binding-blowback-f
component-binding-computed
component-binding-conditional
component-binding-conditional-b
component-binding-deep
component-binding-deep-b
component-binding-each
component-binding-each-nested
component-binding-each-object
component-binding-infinite-loop
component-binding-nested
component-binding-non-leaky
component-binding-parent-supercedes-child
component-binding-parent-supercedes-child-b
component-binding-parent-supercedes-child-c
component-binding-private-state
component-binding-reactive-property-no-extra-call
component-binding-reactive-statement
component-binding-self-destroying
component-binding-store
component-slot-binding-dimensions-destroys-cleanly
component-slot-let-in-binding
component-svelte-slot-let-in-binding
dev-warning-missing-data-binding
dev-warning-readonly-window-binding
dynamic-component-bindings
dynamic-component-bindings-recreated
dynamic-component-bindings-recreated-b
each-block-destructured-default-binding
each-block-destructured-object-binding
flush-before-bindings
globals-not-overwritten-by-bindings
globals-shadowed-by-each-binding
store-each-binding
store-each-binding-deep
store-each-binding-destructuring
transition-js-if-outro-unrelated-component-binding-update
window-binding-multiple-handlers
window-binding-resize
window-binding-scroll-store
13:import handle_select_value_binding from './handle_select_value_binding';
40:		handle_select_value_binding(this, dependencies);
92:			const type = parent.node.get_static_attribute_value('type');
182:			case 'value':
183:				if (parent.node.get_static_attribute_value('type') === 'file') {
234:		return node.get_static_attribute_value('multiple') === true ?
240:		const type = node.get_static_attribute_value('type');
243:			? x`~${binding.snippet}.indexOf(${element.var}.__value)`
244:			: x`${element.var}.__value === ${binding.snippet}`;
249:	if (binding.node.name === 'value') {
250:		return b`@set_input_value(${element.var}, ${binding.snippet});`;
256:function get_binding_group(renderer: Renderer, value: Binding, block: Block) {
257:	const { parts } = flatten_reference(value.raw_expression);
262:	const { template_scope } = value.expression;
272:	for (const dep of value.expression.contextual_dependencies) {
363:	const value = get_value_from_dom(renderer, binding.parent, binding, block, contextual_dependencies);
366:		${lhs} = ${value};
378:function get_value_from_dom(
389:		return x`$$value`;
392:	// <select bind:value='selected>
394:		return node.get_static_attribute_value('multiple') === true ?
395:			x`@select_multiple_value(this)` :
396:			x`@select_value(this)`;
399:	const type = node.get_static_attribute_value('type');
406:			return x`@get_binding_group_value(${binding_group()}, this.__value, this.checked)`;
409:		return x`this.__value`;
412:	// <input type='range|number' bind:value>
c53563b20 failing SSR test, plus some adjacent changes
b589289b5 use helpers
21d56c9ee Tidy up (#2252)

~~~

**Solver note**

~~~
The SSR handler passes every binding to `add_attribute` as a boolean attribute, and `<textarea bind:value>` drops `0` through `|| ""`. I'm writing the tests first.


~~~

#### 5. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/main.svelte",
 "content": "<script>\n\texport let foo = 0;\n\tlet attributes = { class: 'x' };\n</script>\n\n<input type=\"range\" min=\"0\" max=\"6\" step=\"0.01\" bind:value={foo}>\n<input type=\"number\" bind:value={foo}>\n<input bind:value={foo}>\n<input {...attributes} type=\"number\" bind:value={foo}>\n<textarea bind:value={foo}></textarea>\n"
}
~~~

**Result 5**

~~~
Created /testbed/test/server-side-rendering/samples/bindings-zero/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/_expected.html",
 "content": "<input type=\"range\" min=\"0\" max=\"6\" step=\"0.01\" value=\"0\">\n<input type=\"number\" value=\"0\">\n<input value=\"0\">\n<input class=\"x\" type=\"number\" value=\"0\">\n<textarea>0</textarea>\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/server-side-rendering/samples/bindings-zero/_expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/main.svelte",
 "content": "<script>\n\tlet missing;\n\tlet empty = null;\n\tlet off = false;\n\tlet on = true;\n</script>\n\n<input bind:value={missing}>\n<input bind:value={empty}>\n<textarea bind:value={missing}></textarea>\n<textarea bind:value={empty}></textarea>\n<input type=\"checkbox\" bind:checked={off} bind:indeterminate={off}>\n<input type=\"checkbox\" bind:checked={on} bind:indeterminate={on}>\n<details bind:open={off}></details>\n<audio bind:paused={off} bind:muted={off}></audio>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/server-side-rendering/samples/bindings-empty/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/_expected.html",
 "content": "<input>\n<input>\n<textarea></textarea>\n<textarea></textarea>\n<input type=\"checkbox\">\n<input type=\"checkbox\" checked indeterminate>\n<details></details>\n<audio></audio>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/server-side-rendering/samples/bindings-empty/_expected.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; cat .mocharc* ; (npm run build 2>&1 | tail -5); npx mocha 2>&1 | tee /tmp/before.txt | grep -A80 \"passing\" | head -120; git status --short",
 "timeout_s": 1200
}
~~~

**Result 9**

~~~
exit code 0, 136.0s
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
created compiler.js, compiler.mjs in 3s

> svelte@3.38.3 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  4291 passing (2m)
  30 pending
  3 failing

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

  3) ssr
       bindings-zero:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<input max="6" min="0" step="0.01" type="range"><input type="number"><input><input class="x" type="number"><textarea></textarea>'

should loosely deep-equal

'<input max="6" min="0" step="0.01" type="range" value="0"><input type="number" value="0"><input value="0"><input class="x" type="number" value="0"><textarea>0</textarea>'
      + expected - actual

      -<input max="6" min="0" step="0.01" type="range"><input type="number"><input><input class="x" type="number"><textarea></textarea>
      +<input max="6" min="0" step="0.01" type="range" value="0"><input type="number" value="0"><input value="0"><input class="x" type="number" value="0"><textarea>0</textarea>

      at exports.assert.htmlEqual (test/helpers.ts:162:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:86:35)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/server-side-rendering/samples/bindings-zero/main.svelte



 M package-lock.json
 M package.json
?? test/server-side-rendering/samples/bindings-empty/
?? test/server-side-rendering/samples/bindings-zero/

~~~

**Assistant**

~~~
`bindings-zero` fails for the issue's reason, and the empty/boolean guard cases already pass. The two other failures are Puppeteer failing to launch Chrome because `libXss` is missing. Now the fix.
~~~

#### 10. bash

~~~
cd /testbed; grep -n "null_to_empty" -A3 src/runtime/internal/utils.ts; grep -rn "|| \"\"\|1)}" test/js/samples/*/expected.js | grep ssr | head
~~~

**Result 10**

~~~
exit code 0, 0.3s
158:export function null_to_empty(value) {
159-	return value == null ? '' : value;
160-}
161-

~~~

#### 11. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/Element.ts",
 "old": "\t\t\tnode_contents = x`${snippet} || \"\"`;\n\t\t} else {\n\t\t\tconst snippet = expression.node;\n\t\t\trenderer.add_expression(x`@add_attribute(\"${name}\", ${snippet}, 1)`);",
 "new": "\t\t\tnode_contents = x`@null_to_empty(${snippet})`;\n\t\t} else {\n\t\t\tconst snippet = expression.node;\n\t\t\tconst is_boolean = boolean_attributes.has(name) || boolean_bindings.has(name);\n\t\t\trenderer.add_expression(x`@add_attribute(\"${name}\", ${snippet}, ${is_boolean ? 1 : 0})`);"
}
~~~

**Result 11**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/Element.ts (1 replacement(s)).
~~~

#### 12. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/Element.ts",
 "old": "export default function(",
 "new": "// bindable boolean properties that have no corresponding HTML attribute\nconst boolean_bindings = new Set(['indeterminate', 'paused']);\n\nexport default function("
}
~~~

**Result 12**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/Element.ts (1 replacement(s)).
~~~

#### 13. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "* Fix `preserveComments` in SSR mode ",
 "new": "* Fix `bind:value` being omitted in SSR mode when the value is `0`\n* Fix `preserveComments` in SSR mode "
}
~~~

**Result 13**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 14. bash

~~~
{
 "command": "cd /testbed; (npm run build 2>&1 | tail -3); npx mocha 2>&1 | tee /tmp/after.txt | grep -A150 \"passing\" | grep -v \"^      at\" ; cat test/server-side-rendering/samples/bindings-{zero,empty}/_actual.html; npx eslint src/compiler/compile/render_ssr/handlers/Element.ts; git status --short; git diff src CHANGELOG.md",
 "timeout_s": 1200
}
~~~

**Result 14**

~~~
exit code 0, 144.4s
> svelte@3.38.3 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  4282 passing (2m)
  30 pending
  12 failing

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


  3) ssr
       apply-directives-in-order:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<input value=""><p></p>'

should loosely deep-equal

'<input><p></p>'
      + expected - actual

      -<input value=""><p></p>
      +<input><p></p>


  cmd-click: test/runtime/samples/apply-directives-in-order/main.svelte

  4) ssr
       binding-indirect-computed:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<select value=""><option value="A">A</option><option value="B">B</option><option value="C">C</option></select>'

should loosely deep-equal

'<select><option value="A">A</option><option value="B">B</option><option value="C">C</option></select>'
      + expected - actual

      -<select value=""><option value="A">A</option><option value="B">B</option><option value="C">C</option></select>
      +<select><option value="A">A</option><option value="B">B</option><option value="C">C</option></select>


  cmd-click: test/runtime/samples/binding-indirect-computed/main.svelte

  5) ssr
       bindings-global-dependency:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<input type="text" value="">'

should loosely deep-equal

'<input type="text">'
      + expected - actual

      -<input type="text" value="">
      +<input type="text">


  cmd-click: test/runtime/samples/bindings-global-dependency/main.svelte

  6) ssr
       component-binding-computed:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<label>firstname\n' +
  '<input value=""></label><label>lastname\n' +
  '<input value=""></label>'

should loosely deep-equal

'<label>firstname\n<input></label><label>lastname\n<input></label>'
      + expected - actual

       <label>firstname
      -<input value=""></label><label>lastname
      -<input value=""></label>
      +<input></label><label>lastname
      +<input></label>


  cmd-click: test/runtime/samples/component-binding-computed/main.svelte

  7) ssr
       component-binding-store:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<input value=""><input value=""><div></div>'

should loosely deep-equal

'<input><input><div></div>'
      + expected - actual

      -<input value=""><input value=""><div></div>
      +<input><input><div></div>


  cmd-click: test/runtime/samples/component-binding-store/main.svelte

  8) ssr
       component-slot-fallback-6:

<input type="range" min="0" max="6" step="0.01" value="0">
<input type="number" value="0">
<input value="0">
<input class="x" type="number" value="0">
<textarea>0</textarea><input>
<input>
<textarea></textarea>
<textarea></textarea>
<input type="checkbox">
<input type="checkbox" checked indeterminate>
<details></details>
<audio></audio> M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_ssr/handlers/Element.ts
?? test/server-side-rendering/samples/bindings-empty/
?? test/server-side-rendering/samples/bindings-zero/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index dbb9a15fe..0e4747bbc 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -7,6 +7,7 @@
 * Add `varsReport` compiler option ([#6192](https://github.com/sveltejs/svelte/pull/6192))
 * Throw compiler error when passing empty directive names ([#6299](https://github.com/sveltejs/svelte/issues/6299))
 * Update `periscopic` to allow for export of anonymous function or class ([#3275](https://github.com/sveltejs/svelte/issues/3275))
+* Fix `bind:value` being omitted in SSR mode when the value is `0`
 * Fix `preserveComments` in SSR mode ([#4730](https://github.com/sveltejs/svelte/issues/4730))
 * Fix compiler error when using `:where()` inside `:global()` ([#6434](https://github.com/sveltejs/svelte/issues/6434))
 * Fix erroneous `unknown prop` warning when using slot on a component ([#6065](https://github.com/sveltejs/svelte/pull/6065))
diff --git a/src/compiler/compile/render_ssr/handlers/Element.ts b/src/compiler/compile/render_ssr/handlers/Element.ts
index 03838039a..0c745728d 100644
--- a/src/compiler/compile/render_ssr/handlers/Element.ts
+++ b/src/compiler/compile/render_ssr/handlers/Element.ts
@@ -9,6 +9,9 @@ import remove_whitespace_children from './utils/remove_whitespace_children';
 import fix_attribute_casing from '../../render_dom/wrappers/Element/fix_attribute_casing';
 import { namespaces } from '../../../utils/namespaces';

+// bindable boolean properties that have no corresponding HTML attribute
+const boolean_bindings = new Set(['indeterminate', 'paused']);
+
 export default function(node: Element, renderer: Renderer, options: RenderOptions) {

    const children = remove_whitespace_children(node.children, node.next);
@@ -118,10 +121,11 @@ export default function(node: Element, renderer: Renderer, options: RenderOption
            // value = name === 'textContent' ? x`@escape($$value)` : x`$$value`;
        } else if (binding.name === 'value' && node.name === 'textarea') {
            const snippet = expression.node;
-			node_contents = x`${snippet} || ""`;
+			node_contents = x`@null_to_empty(${snippet})`;
        } else {
            const snippet = expression.node;
-			renderer.add_expression(x`@add_attribute("${name}", ${snippet}, 1)`);
+			const is_boolean = boolean_attributes.has(name) || boolean_bindings.has(name);
+			renderer.add_expression(x`@add_attribute("${name}", ${snippet}, ${is_boolean ? 1 : 0})`);
        }
    });


~~~

**Solver note**

~~~
The zero cases pass now, but 9 existing tests fail because they expect empty-string bindings to be left out of SSR output, and that behaviour stays. I'm changing the rule so that null, undefined and '' are omitted, falsy values are omitted for boolean properties, and everything else renders.


~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/Element.ts",
 "old": "\t\t\tconst is_boolean = boolean_attributes.has(name) || boolean_bindings.has(name);\n\t\t\trenderer.add_expression(x`@add_attribute(\"${name}\", ${snippet}, ${is_boolean ? 1 : 0})`);",
 "new": "\t\t\tconst is_boolean = boolean_attributes.has(name) || boolean_bindings.has(name);\n\t\t\t// boolean bindings are omitted when falsy, others only when nullish or empty — `0` is a meaningful value\n\t\t\tconst omit_if_falsy = is_boolean ? x`1` : x`${snippet} === \"\"`;\n\t\t\trenderer.add_expression(x`@add_attribute(\"${name}\", ${snippet}, ${omit_if_falsy})`);"
}
~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/Element.ts (1 replacement(s)).
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/main.svelte",
 "content": "<script>\n\tlet missing;\n\tlet empty = null;\n\tlet blank = '';\n\tlet off = false;\n\tlet on = true;\n</script>\n\n<input bind:value={missing}>\n<input bind:value={empty}>\n<input bind:value={blank}>\n<textarea bind:value={missing}></textarea>\n<textarea bind:value={empty}></textarea>\n<textarea bind:value={blank}></textarea>\n<input type=\"checkbox\" bind:checked={off} bind:indeterminate={off}>\n<input type=\"checkbox\" bind:checked={on} bind:indeterminate={on}>\n<details bind:open={off}></details>\n<audio bind:paused={off} bind:muted={off}></audio>\n"
}
~~~

**Result 16**

~~~
/testbed/test/server-side-rendering/samples/bindings-empty/main.svelte already exists. Use edit.
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/_expected.html",
 "content": "<input>\n<input>\n<input>\n<textarea></textarea>\n<textarea></textarea>\n<textarea></textarea>\n<input type=\"checkbox\">\n<input type=\"checkbox\" checked indeterminate>\n<details></details>\n<audio></audio>\n"
}
~~~

**Result 17**

~~~
/testbed/test/server-side-rendering/samples/bindings-empty/_expected.html already exists. Use edit.
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/main.svelte",
 "content": "<script>\n\timport { writable } from 'svelte/store';\n\n\texport let foo = 0;\n\tlet attributes = { class: 'x' };\n\tlet items = [{ n: 0 }, { n: 1 }];\n\tconst store = writable(0);\n</script>\n\n<input type=\"range\" min=\"0\" max=\"6\" step=\"0.01\" bind:value={foo}>\n<input type=\"number\" bind:value={foo}>\n<input bind:value={foo}>\n<input {...attributes} type=\"number\" bind:value={foo}>\n<input type=\"number\" bind:value={$store}>\n{#each items as item}\n\t<input type=\"number\" bind:value={item.n}>\n{/each}\n<textarea bind:value={foo}></textarea>\n"
}
~~~

**Result 18**

~~~
/testbed/test/server-side-rendering/samples/bindings-zero/main.svelte already exists. Use edit.
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/_expected.html",
 "content": "<input type=\"range\" min=\"0\" max=\"6\" step=\"0.01\" value=\"0\">\n<input type=\"number\" value=\"0\">\n<input value=\"0\">\n<input class=\"x\" type=\"number\" value=\"0\">\n<input type=\"number\" value=\"0\">\n<input type=\"number\" value=\"0\">\n<input type=\"number\" value=\"1\">\n<textarea>0</textarea>\n"
}
~~~

**Result 19**

~~~
/testbed/test/server-side-rendering/samples/bindings-zero/_expected.html already exists. Use edit.
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; (npm run build 2>&1 | tail -3); npx mocha 2>&1 | tee /tmp/after.txt | grep -A150 \"passing\" | grep -v \"^      at\" ; cat test/server-side-rendering/samples/bindings-{zero,empty}/_actual.html; npx eslint src/compiler/compile/render_ssr/handlers/Element.ts; npm run test:unit 2>&1 | tail -5; node -e \"console.log(require('./compiler').compile('<script>import {s} from \\\"./s\\\";let v=0</script><input bind:value={\\$s}><input bind:value={v}><textarea bind:value={v}/>',{generate:'ssr'}).js.code)\"; git status --short",
 "timeout_s": 1200
}
~~~

**Result 20**

~~~
exit code 0, 248.2s
> svelte@3.38.3 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  4292 passing (2m)
  30 pending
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




<input type="range" min="0" max="6" step="0.01" value="0">
<input type="number" value="0">
<input value="0">
<input class="x" type="number" value="0">
<textarea>0</textarea><input>
<input>
<textarea></textarea>
<textarea></textarea>
<input type="checkbox">
<input type="checkbox" checked indeterminate>
<details></details>
<audio></audio>      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)



/* generated by Svelte v3.38.3 */
import {
	add_attribute,
	create_ssr_component,
	null_to_empty,
	subscribe
} from "svelte/internal";

import { s } from "./s";

const Component = create_ssr_component(($$result, $$props, $$bindings, slots) => {
	let $s, $$unsubscribe_s;
	$$unsubscribe_s = subscribe(s, value => $s = value);
	let v = 0;
	$$unsubscribe_s();
	return `<input${add_attribute("value", $s, $s === "")}><input${add_attribute("value", v, v === "")}><textarea>${null_to_empty(v)}</textarea>`;
});

export default Component;
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_ssr/handlers/Element.ts
?? test/server-side-rendering/samples/bindings-empty/
?? test/server-side-rendering/samples/bindings-zero/

~~~

**Assistant**

~~~
All existing tests pass again. The extra test cases weren't written because `create` won't overwrite a file, so I'll add them with `edit`.
~~~

#### 21. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/main.svelte",
 "old": "<input bind:value={empty}>\n",
 "new": "<input bind:value={empty}>\n<input bind:value={blank}>\n<textarea bind:value={blank}></textarea>\n"
}
~~~

**Result 21**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-empty/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/main.svelte",
 "old": "\tlet empty = null;\n",
 "new": "\tlet empty = null;\n\tlet blank = '';\n"
}
~~~

**Result 22**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-empty/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-empty/_expected.html",
 "old": "<input>\n<input>\n",
 "new": "<input>\n<input>\n<input>\n<textarea></textarea>\n"
}
~~~

**Result 23**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-empty/_expected.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/main.svelte",
 "old": "\tlet attributes = { class: 'x' };\n",
 "new": "\timport { writable } from 'svelte/store';\n\n\tlet attributes = { class: 'x' };\n\tlet items = [{ n: 0 }, { n: 1 }];\n\tconst store = writable(0);\n"
}
~~~

**Result 24**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-zero/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/main.svelte",
 "old": "<textarea",
 "new": "<input type=\"number\" bind:value={$store}>\n{#each items as item}\n\t<input type=\"number\" bind:value={item.n}>\n{/each}\n<textarea"
}
~~~

**Result 25**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-zero/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "/testbed/test/server-side-rendering/samples/bindings-zero/_expected.html",
 "old": "<textarea",
 "new": "<input type=\"number\" value=\"0\">\n<input type=\"number\" value=\"0\">\n<input type=\"number\" value=\"1\">\n<textarea"
}
~~~

**Result 26**

~~~
Edited /testbed/test/server-side-rendering/samples/bindings-zero/_expected.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed; npx mocha -g \"^ssr bindings-\" 2>&1 | tail -40",
 "timeout_s": 300
}
~~~

**Result 27**

~~~
exit code 0, 6.2s


  ssr
    ✓ bindings-empty (251ms)
    ✓ bindings-readonly (60ms)
    ✓ bindings-zero (53ms)
    ✓ bindings-before-onmount (111ms)
    ✓ bindings-coalesced (67ms)
    ✓ bindings-global-dependency


  6 passing (661ms)


~~~

**Assistant**

~~~
A bound value of `0` now shows up in server-rendered HTML, so the range input from the issue renders with `value="0"` and no longer jumps when the client takes over.

**Cause:** the SSR code treated every element binding like a boolean attribute and dropped any falsy value. `<textarea bind:value>` lost `0` separately, through `|| ""`.

**Fix** (in `src/compiler/compile/render_ssr/handlers/Element.ts`, plus a changelog line):
- **Boolean bindings** (`checked`, `open`, `muted`, `indeterminate`, `paused` and so on) are still left out when falsy.
- **All other bindings** are left out only when they are `null`, `undefined` or an empty string. My first version also printed `value=""` for empty strings, but nine existing tests expect it to be omitted, so I kept that.
- **Textareas** now render `0`, and only `null` or `undefined` becomes empty.

As a side effect, a non-boolean binding set to `false` or `NaN` is now rendered as text (e.g. `value="false"`), as the client does.

**Tests:** I added two SSR samples. `bindings-zero` covers range, number and plain inputs, spread attributes, stores, `each` blocks and textareas. `bindings-empty` covers the values that must still be omitted.

Both samples and the existing tests that can run here pass. The custom-elements and Puppeteer runtime suites couldn't run, before or after the change, because Chrome won't start in this container (`libXss.so.1` is missing).

**Separate problem, not changed:** `<textarea bind:value>` doesn't HTML-escape its content in SSR, while `<textarea value={...}>` does. That is a possible injection risk and probably deserves its own issue.
~~~

Session completed.
