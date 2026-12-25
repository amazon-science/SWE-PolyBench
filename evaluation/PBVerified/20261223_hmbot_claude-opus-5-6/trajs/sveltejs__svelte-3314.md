# sveltejs__svelte-3314

Local evaluation result: resolved.

Submitted patch SHA-256: `7a2b00d721ee263deee60de6b986476a9fb7b66bcfeb2fc7a10b794af98042fe`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | grep -A25 '"scripts"'; head -20 CHANGELOG.md; grep -rn "quote_name_if_necessary\|quote_prop_if_necessary" src; cat src/compiler/compile/render_ssr/handlers/InlineComponent.ts; cat src/compiler/utils/quote_if_necessary.ts src/compiler/utils/names.ts
~~~

**Result 1**

~~~
exit code 1, 0.4s
dbf503b9 Merge pull request #3305 from Conduitry/gh-3226
620d26ca Merge pull request #3295 from sveltejs/gh-3286
df331871 Merge pull request #3294 from sveltejs/gh-3289
ea7f6154 site: update deps
b99ee7d5 site: remove unused files
 M package-lock.json
 M package.json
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
src/compiler/utils/names.ts:116:export function quote_name_if_necessary(name: string) {
src/compiler/utils/names.ts:121:export function quote_prop_if_necessary(name: string) {
src/compiler/compile/render_dom/wrappers/Slot.ts:7:import { sanitize, quote_prop_if_necessary } from '../../../utils/names';
src/compiler/compile/render_dom/wrappers/Slot.ts:111:			const ${slot_definition} = ctx.$$slots${quote_prop_if_necessary(slot_name)};
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:6:import { quote_name_if_necessary, quote_prop_if_necessary, sanitize } from '../../../../utils/names';
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:122:		const slot_props = Array.from(this.slots).map(([name, slot]) => `${quote_name_if_necessary(name)}: [${slot.block.name}${slot.fn ? `, ${slot.fn}` : ''}]`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:131:				this.node.attributes.map(attr => `${quote_name_if_necessary(attr.name)}: ${attr.get_value(block)}`).concat(initial_props)
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:201:						const obj = `{ ${quote_name_if_necessary(name)}: ${attr.get_value(block)} }`;
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:236:									.join(' || ')}) ${name_changes}${quote_prop_if_necessary(attribute.name)} = ${attribute.get_value(block)};
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:270:					${props}${quote_prop_if_necessary(binding.name)} = ${snippet};
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:276:					${name_changes}${quote_prop_if_necessary(binding.name)} = ${snippet};
src/compiler/compile/render_dom/wrappers/Element/index.ts:5:import { is_void, quote_prop_if_necessary, quote_name_if_necessary, sanitize } from '../../../../utils/names';
src/compiler/compile/render_dom/wrappers/Element/index.ts:392:			.map((attr) => `${quote_name_if_necessary(attr.name)}: true`)
src/compiler/compile/render_dom/wrappers/Element/index.ts:590:					const snippet = `{ ${quote_name_if_necessary(attr.name)}: ${attr.get_value(block)} }`;
src/compiler/compile/render_dom/wrappers/Element/index.ts:800:				snippet = `${quote_prop_if_necessary(name)}`;
src/compiler/compile/render_dom/wrappers/Element/index.ts:809:				const deps = all_dependencies.map(dependency => `changed${quote_prop_if_necessary(dependency)}`).join(' || ');
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:2:import { quote_name_if_necessary } from '../../../utils/names';
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:106:				`${quote_name_if_necessary(name)}: (${slot_scope}) => \`${target.slots[name]}\``
src/compiler/compile/render_ssr/handlers/Slot.ts:1:import { quote_prop_if_necessary } from '../../../utils/names';
src/compiler/compile/render_ssr/handlers/Slot.ts:7:	const prop = quote_prop_if_necessary(node.slot_name);
src/compiler/compile/render_ssr/handlers/Element.ts:1:import { is_void, quote_prop_if_necessary, quote_name_if_necessary } from '../../../utils/names';
src/compiler/compile/render_ssr/handlers/Element.ts:88:		const snippet = expression ? snip(expression) : `ctx${quote_prop_if_necessary(name)}`;
src/compiler/compile/render_ssr/handlers/Element.ts:104:					args.push(`{ ${quote_name_if_necessary(attribute.name)}: true }`);
src/compiler/compile/render_ssr/handlers/Element.ts:111:					args.push(`{ ${quote_name_if_necessary(attribute.name)}: ${snip(attribute.chunks[0])} }`);
src/compiler/compile/render_ssr/handlers/Element.ts:114:					args.push(`{ ${quote_name_if_necessary(attribute.name)}: [\`${stringify_attribute(attribute, true)}\`, \`\${${class_expression}}\`].join(' ').trim() }`);
src/compiler/compile/render_ssr/handlers/Element.ts:116:					args.push(`{ ${quote_name_if_necessary(attribute.name)}: \`${stringify_attribute(attribute, true)}\` }`);
import { escape, escape_template, stringify } from '../../utils/stringify';
import { quote_name_if_necessary } from '../../../utils/names';
import { snip } from '../../utils/snip';
import Renderer, { RenderOptions } from '../Renderer';
import { stringify_props } from '../../utils/stringify_props';
import { get_slot_scope } from './shared/get_slot_scope';
import { AppendTarget } from '../../../interfaces';
import InlineComponent from '../../nodes/InlineComponent';
import { INode } from '../../nodes/interfaces';
import Text from '../../nodes/Text';

function stringify_attribute(chunk: INode) {
	if (chunk.type === 'Text') {
		return escape_template(escape((chunk as Text).data));
	}

	return '${@escape(' + snip(chunk) + ')}';
}

function get_attribute_value(attribute) {
	if (attribute.is_true) return `true`;
	if (attribute.chunks.length === 0) return `''`;

	if (attribute.chunks.length === 1) {
		const chunk = attribute.chunks[0];
		if (chunk.type === 'Text') {
			return stringify(chunk.data);
		}

		return snip(chunk);
	}

	return '`' + attribute.chunks.map(stringify_attribute).join('') + '`';
}

export default function(node: InlineComponent, renderer: Renderer, options: RenderOptions) {
	const binding_props = [];
	const binding_fns = [];

	node.bindings.forEach(binding => {
		renderer.has_bindings = true;

		// TODO this probably won't work for contextual bindings
		const snippet = snip(binding.expression);

		binding_props.push(`${binding.name}: ${snippet}`);
		binding_fns.push(`${binding.name}: $$value => { ${snippet} = $$value; $$settled = false }`);
	});

	const uses_spread = node.attributes.find(attr => attr.is_spread);

	let props;

	if (uses_spread) {
		props = `@_Object.assign(${
			node.attributes
				.map(attribute => {
					if (attribute.is_spread) {
						return snip(attribute.expression);
					} else {
						return `{ ${attribute.name}: ${get_attribute_value(attribute)} }`;
					}
				})
				.concat(binding_props.map(p => `{ ${p} }`))
				.join(', ')
		})`;
	} else {
		props = stringify_props(
			node.attributes
				.map(attribute => `${attribute.name}: ${get_attribute_value(attribute)}`)
				.concat(binding_props)
		);
	}

	const bindings = stringify_props(binding_fns);

	const expression = (
		node.name === 'svelte:self'
			? '__svelte:self__' // TODO conflict-proof this
			: node.name === 'svelte:component'
				? `((${snip(node.expression)}) || @missing_component)`
				: node.name
	);

	const slot_fns = [];

	if (node.children.length) {
		const target: AppendTarget = {
			slots: { default: '' },
			slot_stack: ['default']
		};

		renderer.targets.push(target);

		const slot_scopes = new Map();
		slot_scopes.set('default', get_slot_scope(node.lets));

		renderer.render(node.children, Object.assign({}, options, {
			slot_scopes
		}));

		Object.keys(target.slots).forEach(name => {
			const slot_scope = slot_scopes.get(name);

			slot_fns.push(
				`${quote_name_if_necessary(name)}: (${slot_scope}) => \`${target.slots[name]}\``
			);
		});

		renderer.targets.pop();
	}

	const slots = stringify_props(slot_fns);

	renderer.append(`\${@validate_component(${expression}, '${node.name}').$$render($$result, ${props}, ${bindings}, ${slots})}`);
}
/usr/bin/cat: src/compiler/utils/quote_if_necessary.ts: No such file or directory
import { isIdentifierStart, isIdentifierChar } from 'acorn';
import full_char_code_at from './full_char_code_at';

export const globals = new Set([
	'alert',
	'Array',
	'Boolean',
	'confirm',
	'console',
	'Date',
	'decodeURI',
	'decodeURIComponent',
	'document',
	'encodeURI',
	'encodeURIComponent',
	'Error',
	'EvalError',
	'Infinity',
	'InternalError',
	'Intl',
	'isFinite',
	'isNaN',
	'JSON',
	'Map',
	'Math',
	'NaN',
	'Number',
	'Object',
	'parseFloat',
	'parseInt',
	'process',
	'Promise',
	'prompt',
	'RangeError',
	'ReferenceError',
	'RegExp',
	'Set',
	'String',
	'SyntaxError',
	'TypeError',
	'undefined',
	'URIError',
	'window'
]);

export const reserved = new Set([
	'arguments',
	'await',
	'break',
	'case',
	'catch',
	'class',
	'const',
	'continue',
	'debugger',
	'default',
	'delete',
	'do',
	'else',
	'enum',
	'eval',
	'export',
	'extends',
	'false',
	'finally',
	'for',
	'function',
	'if',
	'implements',
	'import',
	'in',
	'instanceof',
	'interface',
	'let',
	'new',
	'null',
	'package',
	'private',
	'protected',
	'public',
	'return',
	'static',
	'super',
	'switch',
	'this',
	'throw',
	'true',
	'try',
	'typeof',
	'var',
	'void',
	'while',
	'with',
	'yield',
]);

const void_element_names = /^(?:area|base|br|col|command|embed|hr|img|input|keygen|link|meta|param|source|track|wbr)$/;

export function is_void(name: string) {
	return void_element_names.test(name) || name.toLowerCase() === '!doctype';
}

function is_valid(str: string): boolean {
	let i = 0;

	while (i < str.length) {
		const code = full_char_code_at(str, i);
		if (!(i === 0 ? isIdentifierStart : isIdentifierChar)(code, true)) return false;

		i += code <= 0xffff ? 1 : 2;
	}

	return true;
}

export function quote_name_if_necessary(name: string) {
	if (!is_valid(name)) return `"${name}"`;
	return name;
}

export function quote_prop_if_necessary(name: string) {
	if (!is_valid(name)) return `["${name}"]`;
	return `.${name}`;
}

export function sanitize(name: string) {
	return name
		.replace(/[^a-zA-Z0-9_]+/g, '_')
		.replace(/^_/, '')
		.replace(/_$/, '')
		.replace(/^[0-9]/, '_$&');
}

~~~

#### 2. bash

~~~
cd /testbed; ls src/compiler/compile/render_ssr/handlers src/compiler/compile/render_ssr/handlers/*/ ; cat src/compiler/compile/render_ssr/handlers/Element.ts src/compiler/compile/render_ssr/handlers/Slot.ts src/compiler/compile/render_ssr/index.ts src/compiler/compile/render_ssr/handlers/utils/*; ls test/runtime/samples | grep -i "quot\|props\|dash\|hyph\|dynamic-component\|spread"
~~~

**Result 2**

~~~
exit code 0, 0.2s
src/compiler/compile/render_ssr/handlers:
AwaitBlock.ts
Comment.ts
DebugTag.ts
EachBlock.ts
Element.ts
Head.ts
HtmlTag.ts
IfBlock.ts
InlineComponent.ts
Slot.ts
Tag.ts
Text.ts
Title.ts
shared

src/compiler/compile/render_ssr/handlers/shared/:
get_slot_scope.ts
import { is_void, quote_prop_if_necessary, quote_name_if_necessary } from '../../../utils/names';
import Attribute from '../../nodes/Attribute';
import Class from '../../nodes/Class';
import { snip } from '../../utils/snip';
import { stringify_attribute } from '../../utils/stringify_attribute';
import { get_slot_scope } from './shared/get_slot_scope';
import Renderer, { RenderOptions } from '../Renderer';
import Element from '../../nodes/Element';
import Text from '../../nodes/Text';

// source: https://gist.github.com/ArjanSchouten/0b8574a6ad7f5065a5e7
const boolean_attributes = new Set([
	'async',
	'autocomplete',
	'autofocus',
	'autoplay',
	'border',
	'challenge',
	'checked',
	'compact',
	'contenteditable',
	'controls',
	'default',
	'defer',
	'disabled',
	'formnovalidate',
	'frameborder',
	'hidden',
	'indeterminate',
	'ismap',
	'loop',
	'multiple',
	'muted',
	'nohref',
	'noresize',
	'noshade',
	'novalidate',
	'nowrap',
	'open',
	'readonly',
	'required',
	'reversed',
	'scoped',
	'scrolling',
	'seamless',
	'selected',
	'sortable',
	'spellcheck',
	'translate'
]);

export default function(node: Element, renderer: Renderer, options: RenderOptions & {
	slot_scopes: Map<any, any>;
}) {
	let opening_tag = `<${node.name}`;

	// awkward special case
	let node_contents;
	let value;

	const contenteditable = (
		node.name !== 'textarea' &&
		node.name !== 'input' &&
		node.attributes.some((attribute) => attribute.name === 'contenteditable')
	);

	const slot = node.get_static_attribute_value('slot');
	const component = node.find_nearest(/InlineComponent/);
	if (slot && component) {
		const slot = node.attributes.find((attribute) => attribute.name === 'slot');
		const slot_name = (slot.chunks[0] as Text).data;
		const target = renderer.targets[renderer.targets.length - 1];
		target.slot_stack.push(slot_name);
		target.slots[slot_name] = '';

		const lets = node.lets;
		const seen = new Set(lets.map(l => l.name));

		component.lets.forEach(l => {
			if (!seen.has(l.name)) lets.push(l);
		});

		options.slot_scopes.set(slot_name, get_slot_scope(node.lets));
	}

	const class_expression = node.classes.map((class_directive: Class) => {
		const { expression, name } = class_directive;
		const snippet = expression ? snip(expression) : `ctx${quote_prop_if_necessary(name)}`;
		return `${snippet} ? "${name}" : ""`;
	}).join(', ');

	let add_class_attribute = class_expression ? true : false;

	if (node.attributes.find(attr => attr.is_spread)) {
		// TODO dry this out
		const args = [];
		node.attributes.forEach(attribute => {
			if (attribute.is_spread) {
				args.push(snip(attribute.expression));
			} else {
				if (attribute.name === 'value' && node.name === 'textarea') {
					node_contents = stringify_attribute(attribute, true);
				} else if (attribute.is_true) {
					args.push(`{ ${quote_name_if_necessary(attribute.name)}: true }`);
				} else if (
					boolean_attributes.has(attribute.name) &&
					attribute.chunks.length === 1 &&
					attribute.chunks[0].type !== 'Text'
				) {
					// a boolean attribute with one non-Text chunk
					args.push(`{ ${quote_name_if_necessary(attribute.name)}: ${snip(attribute.chunks[0])} }`);
				} else if (attribute.name === 'class' && class_expression) {
					// Add class expression
					args.push(`{ ${quote_name_if_necessary(attribute.name)}: [\`${stringify_attribute(attribute, true)}\`, \`\${${class_expression}}\`].join(' ').trim() }`);
				} else {
					args.push(`{ ${quote_name_if_necessary(attribute.name)}: \`${stringify_attribute(attribute, true)}\` }`);
				}
			}
		});

		opening_tag += "${@spread([" + args.join(', ') + "])}";
	} else {
		node.attributes.forEach((attribute: Attribute) => {
			if (attribute.type !== 'Attribute') return;

			if (attribute.name === 'value' && node.name === 'textarea') {
				node_contents = stringify_attribute(attribute, true);
			} else if (attribute.is_true) {
				opening_tag += ` ${attribute.name}`;
			} else if (
				boolean_attributes.has(attribute.name) &&
				attribute.chunks.length === 1 &&
				attribute.chunks[0].type !== 'Text'
			) {
				// a boolean attribute with one non-Text chunk
				opening_tag += '${' + snip(attribute.chunks[0]) + ' ? " ' + attribute.name + '" : "" }';
			} else if (attribute.name === 'class' && class_expression) {
				add_class_attribute = false;
				opening_tag += ` class="\${[\`${stringify_attribute(attribute, true)}\`, ${class_expression}].join(' ').trim() }"`;
			} else if (attribute.chunks.length === 1 && attribute.chunks[0].type !== 'Text') {
				const { name } = attribute;
				const snippet = snip(attribute.chunks[0]);

				opening_tag += '${(v => v == null ? "" : ` ' + name + '="${@escape(' + snippet + ')}"`)(' + snippet + ')}';
			} else {
				opening_tag += ` ${attribute.name}="${stringify_attribute(attribute, true)}"`;
			}
		});
	}

	node.bindings.forEach(binding => {
		const { name, expression } = binding;

		if (binding.is_readonly) {
			return;
		}

		if (name === 'group') {
			// TODO server-render group bindings
		} else if (contenteditable && (name === 'textContent' || name === 'innerHTML')) {
			node_contents = snip(expression);
			value = name === 'textContent' ? '@escape($$value)' : '$$value';
		} else if (binding.name === 'value' && node.name === 'textarea') {
			const snippet = snip(expression);
			node_contents = '${(' + snippet + ') || ""}';
		} else {
			const snippet = snip(expression);
			opening_tag += '${@add_attribute("' + name + '", ' + snippet + ')}';
		}
	});

	if (add_class_attribute) {
		opening_tag += `\${@add_classes([${class_expression}].join(' ').trim())}`;
	}

	opening_tag += '>';

	renderer.append(opening_tag);

	if (node_contents !== undefined) {
		if (contenteditable) {
			renderer.append('${($$value => $$value === void 0 ? `');
			renderer.render(node.children, options);
			renderer.append('` : ' + value + ')(' + node_contents + ')}');
		} else {
			renderer.append(node_contents);
		}
	} else {
		renderer.render(node.children, options);
	}

	if (!is_void(node.name)) {
		renderer.append(`</${node.name}>`);
	}
}
import { quote_prop_if_necessary } from '../../../utils/names';
import get_slot_data from '../../utils/get_slot_data';
import Renderer, { RenderOptions } from '../Renderer';
import Slot from '../../nodes/Slot';

export default function(node: Slot, renderer: Renderer, options: RenderOptions) {
	const prop = quote_prop_if_necessary(node.slot_name);

	const slot_data = get_slot_data(node.values, true);

	const arg = slot_data.length > 0 ? `{ ${slot_data.join(', ')} }` : '';

	renderer.append(`\${$$slots${prop} ? $$slots${prop}(${arg}) : \``);

	renderer.render(node.children, options);

	renderer.append(`\`}`);
}
import deindent from '../utils/deindent';
import Component from '../Component';
import { CompileOptions } from '../../interfaces';
import { stringify } from '../utils/stringify';
import Renderer from './Renderer';
import { extract_names } from '../utils/scope';
import { INode } from '../nodes/interfaces';
import Text from '../nodes/Text';

export default function ssr(
	component: Component,
	options: CompileOptions
) {
	const renderer = new Renderer();

	const { name } = component;

	// create $$render function
	renderer.render(trim(component.fragment.children), Object.assign({
		locate: component.locate
	}, options));

	// TODO concatenate CSS maps
	const css = options.customElement ?
		{ code: null, map: null } :
		component.stylesheet.render(options.filename, true);

	const reactive_stores = component.vars.filter(variable => variable.name[0] === '$' && variable.name[1] !== '$');
	const reactive_store_values = reactive_stores
		.map(({ name }) => {
			const store_name = name.slice(1);
			const store = component.var_lookup.get(store_name);
			if (store && store.hoistable) return;

			const assignment = `${name} = @get_store_value(${store_name});`;

			return component.compile_options.dev
				? `@validate_store(${store_name}, '${store_name}'); ${assignment}`
				: assignment;
		});

	// TODO remove this, just use component.vars everywhere
	const props = component.vars.filter(variable => !variable.module && variable.export_name);

	if (component.javascript) {
		component.rewrite_props(({ name }) => {
			const value = `$${name}`;

			const get_store_value = component.helper('get_store_value');

			let insert = `${value} = ${get_store_value}(${name})`;
			if (component.compile_options.dev) {
				const validate_store = component.helper('validate_store');
				insert = `${validate_store}(${name}, '${name}'); ${insert}`;
			}

			return insert;
		});
	}

	// TODO only do this for props with a default value
	const parent_bindings = component.javascript
		? props.map(prop => {
			return `if ($$props.${prop.export_name} === void 0 && $$bindings.${prop.export_name} && ${prop.name} !== void 0) $$bindings.${prop.export_name}(${prop.name});`;
		})
		: [];

	const reactive_declarations = component.reactive_declarations.map(d => {
		let snippet = `[✂${d.node.body.start}-${d.node.end}✂]`;

		if (d.declaration) {
			const declared = extract_names(d.declaration);
			const injected = declared.filter(name => {
				return name[0] !== '$' && component.var_lookup.get(name).injected;
			});

			const self_dependencies = injected.filter(name => d.dependencies.has(name));

			if (injected.length) {
				// in some cases we need to do `let foo; [expression]`, in
				// others we can do `let [expression]`
				const separate = (
					self_dependencies.length > 0 ||
					declared.length > injected.length ||
					d.node.body.expression.type === 'ParenthesizedExpression'
				);

				snippet = separate
					? `let ${injected.join(', ')}; ${snippet}`
					: `let ${snippet}`;
			}
		}

		return snippet;
	});

	const main = renderer.has_bindings
		? deindent`
			let $$settled;
			let $$rendered;

			do {
				$$settled = true;

				${reactive_store_values}

				${reactive_declarations}

				$$rendered = \`${renderer.code}\`;
			} while (!$$settled);

			return $$rendered;
		`
		: deindent`
			${reactive_store_values}

			${reactive_declarations}

			return \`${renderer.code}\`;`;

	const blocks = [
		reactive_stores.length > 0 && `let ${reactive_stores
			.map(({ name }) => {
				const store_name = name.slice(1);
				const store = component.var_lookup.get(store_name);
				if (store && store.hoistable) {
					const get_store_value = component.helper('get_store_value');
					return `${name} = ${get_store_value}(${store_name})`;
				}
				return name;
			})
			.join(', ')};`,
		component.javascript,
		parent_bindings.join('\n'),
		css.code && `$$result.css.add(#css);`,
		main
	].filter(Boolean);

	return (deindent`
		${css.code && deindent`
		const #css = {
			code: ${css.code ? stringify(css.code) : `''`},
			map: ${css.map ? stringify(css.map.toString()) : 'null'}
		};`}

		${component.module_javascript}

		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}

		const ${name} = @create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
			${blocks.join('\n\n')}
		});
	`).trim();
}

function trim(nodes: INode[]) {
	let start = 0;
	for (; start < nodes.length; start += 1) {
		const node = nodes[start] as Text;
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/^\s+/, '');
		if (node.data) break;
	}

	let end = nodes.length;
	for (; end > start; end -= 1) {
		const node = nodes[end - 1] as Text;
		if (node.type !== 'Text') break;

		node.data = node.data.replace(/\s+$/, '');
		if (node.data) break;
	}

	return nodes.slice(start, end);
}
/usr/bin/cat: 'src/compiler/compile/render_ssr/handlers/utils/*': No such file or directory
array-literal-spread-deopt
attribute-dynamic-quotemarks
attribute-static-quotemarks
await-in-dynamic-component
binding-using-props
class-with-dynamic-attribute-and-spread
class-with-spread
component-slot-name-with-hyphen
component-slot-spread-props
dev-warning-unknown-props
dev-warning-unknown-props-with-$$props
dev-warning-unknown-props-with-$$scope
dynamic-component
dynamic-component-bindings
dynamic-component-bindings-recreated
dynamic-component-bindings-recreated-b
dynamic-component-destroy-null
dynamic-component-events
dynamic-component-in-if
dynamic-component-inside-element
dynamic-component-nulled-out
dynamic-component-nulled-out-intro
dynamic-component-ref
dynamic-component-slot
dynamic-component-update-existing-instance
each-block-component-no-props
event-handler-shorthand-dynamic-component
head-detached-in-dynamic-component
props
props-reactive
props-reactive-b
select-props
spread-component
spread-component-dynamic
spread-component-dynamic-undefined
spread-component-multiple-dependencies
spread-component-with-bind
spread-each-component
spread-each-element
spread-element
spread-element-boolean
spread-element-input
spread-element-multiple
spread-element-multiple-dependencies
spread-own-props
spread-reuse-levels
transition-js-dynamic-component

~~~

#### 3. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts src/compiler/compile/render_dom/wrappers/Slot.ts; cat src/compiler/utils/stringify_props.ts; grep -rn "stringify_props\|get_slot_data" src; cat test/server-side-rendering/index.js; cat mocharc* .mocharc* test/mocha.opts 2>/dev/null
~~~

**Result 3**

~~~
exit code 1, 0.2s
import Wrapper from '../shared/Wrapper';
import Renderer from '../../Renderer';
import Block from '../../Block';
import InlineComponent from '../../../nodes/InlineComponent';
import FragmentWrapper from '../Fragment';
import { quote_name_if_necessary, quote_prop_if_necessary, sanitize } from '../../../../utils/names';
import { stringify_props } from '../../../utils/stringify_props';
import add_to_set from '../../../utils/add_to_set';
import deindent from '../../../utils/deindent';
import Attribute from '../../../nodes/Attribute';
import get_object from '../../../utils/get_object';
import create_debugging_comment from '../shared/create_debugging_comment';
import { get_context_merger } from '../shared/get_context_merger';
import EachBlock from '../../../nodes/EachBlock';
import TemplateScope from '../../../nodes/shared/TemplateScope';
import is_dynamic from '../shared/is_dynamic';
import bind_this from '../shared/bind_this';

export default class InlineComponentWrapper extends Wrapper {
	var: string;
	slots: Map<string, { block: Block; scope: TemplateScope; fn?: string }> = new Map();
	node: InlineComponent;
	fragment: FragmentWrapper;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: InlineComponent,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.cannot_use_innerhtml();

		if (this.node.expression) {
			block.add_dependencies(this.node.expression.dependencies);
		}

		this.node.attributes.forEach(attr => {
			block.add_dependencies(attr.dependencies);
		});

		this.node.bindings.forEach(binding => {
			if (binding.is_contextual) {
				// we need to ensure that the each block creates a context including
				// the list and the index, if they're not otherwise referenced
				const { name } = get_object(binding.expression.node);
				const each_block = this.node.scope.get_owner(name);

				(each_block as EachBlock).has_binding = true;
			}

			block.add_dependencies(binding.expression.dependencies);
		});

		this.node.handlers.forEach(handler => {
			if (handler.expression) {
				block.add_dependencies(handler.expression.dependencies);
			}
		});

		this.var = (
			this.node.name === 'svelte:self' ? renderer.component.name :
				this.node.name === 'svelte:component' ? 'switch_instance' :
					sanitize(this.node.name)
		).toLowerCase();

		if (this.node.children.length) {
			const default_slot = block.child({
				comment: create_debugging_comment(node, renderer.component),
				name: renderer.component.get_unique_name(`create_default_slot`)
			});

			this.renderer.blocks.push(default_slot);

			const fn = get_context_merger(this.node.lets);

			this.slots.set('default', {
				block: default_slot,
				scope: this.node.scope,
				fn
			});
			this.fragment = new FragmentWrapper(renderer, default_slot, node.children, this, strip_whitespace, next_sibling);

			const dependencies: Set<string> = new Set();

			// TODO is this filtering necessary? (I *think* so)
			default_slot.dependencies.forEach(name => {
				if (!this.node.scope.is_let(name)) {
					dependencies.add(name);
				}
			});

			block.add_dependencies(dependencies);
		}

		block.add_outro();
	}

	render(
		block: Block,
		parent_node: string,
		parent_nodes: string
	) {
		const { renderer } = this;
		const { component } = renderer;

		const name = this.var;

		const component_opts = [];

		const statements: string[] = [];
		const updates: string[] = [];

		let props;
		const name_changes = block.get_unique_name(`${name}_changes`);

		const uses_spread = !!this.node.attributes.find(a => a.is_spread);

		const slot_props = Array.from(this.slots).map(([name, slot]) => `${quote_name_if_necessary(name)}: [${slot.block.name}${slot.fn ? `, ${slot.fn}` : ''}]`);

		const initial_props = slot_props.length > 0
			? [`$$slots: ${stringify_props(slot_props)}`, `$$scope: { ctx }`]
			: [];

		const attribute_object = uses_spread
			? stringify_props(initial_props)
			: stringify_props(
				this.node.attributes.map(attr => `${quote_name_if_necessary(attr.name)}: ${attr.get_value(block)}`).concat(initial_props)
			);

		if (this.node.attributes.length || this.node.bindings.length || initial_props.length) {
			if (!uses_spread && this.node.bindings.length === 0) {
				component_opts.push(`props: ${attribute_object}`);
			} else {
				props = block.get_unique_name(`${name}_props`);
				component_opts.push(`props: ${props}`);
			}
		}

		if (this.fragment) {
			const default_slot = this.slots.get('default');

			this.fragment.nodes.forEach((child) => {
				child.render(default_slot.block, null, 'nodes');
			});
		}

		if (component.compile_options.dev) {
			// TODO this is a terrible hack, but without it the component
			// will complain that options.target is missing. This would
			// work better if components had separate public and private
			// APIs
			component_opts.push(`$$inline: true`);
		}

		const fragment_dependencies = new Set(this.fragment ? ['$$scope'] : []);
		this.slots.forEach(slot => {
			slot.block.dependencies.forEach(name => {
				const is_let = slot.scope.is_let(name);
				const variable = renderer.component.var_lookup.get(name);

				if (is_let || is_dynamic(variable)) fragment_dependencies.add(name);
			});
		});

		const non_let_dependencies = Array.from(fragment_dependencies).filter(name => !this.node.scope.is_let(name));

		if (!uses_spread && (this.node.attributes.filter(a => a.is_dynamic).length || this.node.bindings.length || non_let_dependencies.length > 0)) {
			updates.push(`var ${name_changes} = {};`);
		}

		if (this.node.attributes.length) {
			if (uses_spread) {
				const levels = block.get_unique_name(`${this.var}_spread_levels`);

				const initial_props = [];
				const changes = [];

				const all_dependencies = new Set();

				this.node.attributes.forEach(attr => {
					add_to_set(all_dependencies, attr.dependencies);
				});

				this.node.attributes.forEach((attr, i) => {
					const { name, dependencies } = attr;

					const
...[11058 characters omitted]...
nent.var_lookup.get(name);
					return is_dynamic(variable);
				});

				if (dynamic_dependencies.length > 0) {
					changes_props.push(`${attribute.name}: ${dynamic_dependencies.join(' || ')}`);
				}
			});

			const arg = dependencies.size > 0 ? `{ ${Array.from(dependencies).join(', ')} }` : '';

			renderer.blocks.push(deindent`
				const ${get_slot_changes} = (${arg}) => (${stringify_props(changes_props)});
				const ${get_slot_context} = (${arg}) => (${stringify_props(context_props)});
			`);
		} else {
			get_slot_changes = 'null';
			get_slot_context = 'null';
		}

		const slot = block.get_unique_name(`${sanitize(slot_name)}_slot`);
		const slot_definition = block.get_unique_name(`${sanitize(slot_name)}_slot`);

		block.builders.init.add_block(deindent`
			const ${slot_definition} = ctx.$$slots${quote_prop_if_necessary(slot_name)};
			const ${slot} = @create_slot(${slot_definition}, ctx, ${get_slot_context});
		`);

		const mount_before = block.builders.mount.toString();

		block.builders.create.push_condition(`!${slot}`);
		block.builders.claim.push_condition(`!${slot}`);
		block.builders.hydrate.push_condition(`!${slot}`);
		block.builders.mount.push_condition(`!${slot}`);
		block.builders.update.push_condition(`!${slot}`);
		block.builders.destroy.push_condition(`!${slot}`);

		const listeners = block.event_listeners;
		block.event_listeners = [];
		this.fragment.render(block, parent_node, parent_nodes);
		block.render_listeners(`_${slot}`);
		block.event_listeners = listeners;

		block.builders.create.pop_condition();
		block.builders.claim.pop_condition();
		block.builders.hydrate.pop_condition();
		block.builders.mount.pop_condition();
		block.builders.update.pop_condition();
		block.builders.destroy.pop_condition();

		block.builders.create.add_line(
			`if (${slot}) ${slot}.c();`
		);

		block.builders.claim.add_line(
			`if (${slot}) ${slot}.l(${parent_nodes});`
		);

		const mount_leadin = block.builders.mount.toString() !== mount_before
			? `else`
			: `if (${slot})`;

		block.builders.mount.add_block(deindent`
			${mount_leadin} {
				${slot}.m(${parent_node || '#target'}, ${parent_node ? 'null' : 'anchor'});
			}
		`);

		block.builders.intro.add_line(
			`@transition_in(${slot}, #local);`
		);

		block.builders.outro.add_line(
			`@transition_out(${slot}, #local);`
		);

		const dynamic_dependencies = Array.from(this.dependencies).filter(name => {
			if (name === '$$scope') return true;
			const variable = renderer.component.var_lookup.get(name);
			return is_dynamic(variable);
		});

		let update_conditions = dynamic_dependencies.map(name => `changed.${name}`).join(' || ');
		if (dynamic_dependencies.length > 1) update_conditions = `(${update_conditions})`;

		block.builders.update.add_block(deindent`
			if (${slot} && ${slot}.p && ${update_conditions}) {
				${slot}.p(@get_slot_changes(${slot_definition}, ctx, changed, ${get_slot_changes}), @get_slot_context(${slot_definition}, ctx, ${get_slot_context}));
			}
		`);

		block.builders.destroy.add_line(
			`if (${slot}) ${slot}.d(detaching);`
		);
	}
}
/usr/bin/cat: src/compiler/utils/stringify_props.ts: No such file or directory
src/compiler/compile/utils/get_slot_data.ts:5:export default function get_slot_data(values: Map<string, Attribute>, is_ssr: boolean) {
src/compiler/compile/utils/stringify_props.ts:1:export function stringify_props(props: string[]) {
src/compiler/compile/render_dom/index.ts:8:import { stringify_props } from '../utils/stringify_props';
src/compiler/compile/render_dom/index.ts:439:				return ${stringify_props(filtered_declarations)};
src/compiler/compile/render_dom/wrappers/Slot.ts:9:import get_slot_data from '../../utils/get_slot_data';
src/compiler/compile/render_dom/wrappers/Slot.ts:10:import { stringify_props } from '../../utils/stringify_props';
src/compiler/compile/render_dom/wrappers/Slot.ts:68:			const context_props = get_slot_data(this.node.values, false);
src/compiler/compile/render_dom/wrappers/Slot.ts:99:				const ${get_slot_changes} = (${arg}) => (${stringify_props(changes_props)});
src/compiler/compile/render_dom/wrappers/Slot.ts:100:				const ${get_slot_context} = (${arg}) => (${stringify_props(context_props)});
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:7:import { stringify_props } from '../../../utils/stringify_props';
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:125:			? [`$$slots: ${stringify_props(slot_props)}`, `$$scope: { ctx }`]
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:129:			? stringify_props(initial_props)
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:130:			: stringify_props(
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:350:					return ${stringify_props(component_opts)};
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:438:				var ${name} = new ${expression}(${stringify_props(component_opts)});
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:5:import { stringify_props } from '../../utils/stringify_props';
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:68:		props = stringify_props(
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:75:	const bindings = stringify_props(binding_fns);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:113:	const slots = stringify_props(slot_fns);
src/compiler/compile/render_ssr/handlers/Slot.ts:2:import get_slot_data from '../../utils/get_slot_data';
src/compiler/compile/render_ssr/handlers/Slot.ts:9:	const slot_data = get_slot_data(node.values, true);
src/compiler/compile/create_module.ts:4:import { stringify_props } from './utils/stringify_props';
src/compiler/compile/create_module.ts:55:		`import ${stringify_props(helpers.map(h => h.name === h.alias ? h.name : `${h.name} as ${h.alias}`).sort())} from ${JSON.stringify(internal_path)};`
src/compiler/compile/create_module.ts:58:		`const ${stringify_props(globals.map(g => `${g.name}: ${g.alias}`).sort())} = ${helpers.find(({ name }) => name === 'globals').alias};`
src/compiler/compile/create_module.ts:101:		`const ${stringify_props(declarations)} = require(${JSON.stringify(internal_path)});\n`
src/compiler/compile/create_module.ts:104:		`const ${stringify_props(globals.map(g => `${g.name}: ${g.alias}`).sort())} = ${helpers.find(({ name }) => name === 'globals').alias};`
import * as assert from "assert";
import * as fs from "fs";
import * as path from "path";

import {
	showOutput,
	loadConfig,
	setupHtmlEqual,
	tryToLoadJson
} from "../helpers.js";

function tryToReadFile(file) {
	try {
		return fs.readFileSync(file, "utf-8");
	} catch (err) {
		if (err.code !== "ENOENT") throw err;
		return null;
	}
}

const sveltePath = process.cwd().split('\\').join('/');

describe("ssr", () => {
	before(() => {
		require("../../register")({
			extensions: ['.svelte', '.html'],
			sveltePath
		});

		return setupHtmlEqual();
	});

	fs.readdirSync("test/server-side-rendering/samples").forEach(dir => {
		if (dir[0] === ".") return;

		// add .solo to a sample directory name to only run that test, or
		// .show to always show the output. or both
		const solo = /\.solo/.test(dir);
		const show = /\.show/.test(dir);

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(solo ? it.only : it)(dir, () => {
			dir = path.resolve("test/server-side-rendering/samples", dir);
			try {
				const Component = require(`${dir}/main.svelte`).default;

				const expectedHtml = tryToReadFile(`${dir}/_expected.html`);
				const expectedCss = tryToReadFile(`${dir}/_expected.css`) || "";

				const props = tryToLoadJson(`${dir}/data.json`) || undefined;

				const rendered = Component.render(props);
				const { html, css, head } = rendered;

				fs.writeFileSync(`${dir}/_actual.html`, html);
				if (css.code) fs.writeFileSync(`${dir}/_actual.css`, css.code);

				assert.htmlEqual(html, expectedHtml);
				assert.equal(
					css.code.replace(/^\s+/gm, ""),
					expectedCss.replace(/^\s+/gm, "")
				);

				if (fs.existsSync(`${dir}/_expected-head.html`)) {
					fs.writeFileSync(`${dir}/_actual-head.html`, head);
					assert.htmlEqual(
						head,
						fs.readFileSync(`${dir}/_expected-head.html`, 'utf-8')
					);
				}

				if (show) showOutput(dir, { generate: 'ssr' });
			} catch (err) {
				showOutput(dir, { generate: 'ssr' });
				throw err;
			}
		});
	});

	// duplicate client-side tests, as far as possible
	fs.readdirSync("test/runtime/samples").forEach(dir => {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		if (config.skip_if_ssr) return;

		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {
			const cwd = path.resolve("test/runtime/samples", dir);

			Object.keys(require.cache)
				.filter(x => x.endsWith('.svelte'))
				.forEach(file => {
					delete require.cache[file];
				});

			delete global.window;

			const compileOptions = Object.assign({ sveltePath }, config.compileOptions, {
				generate: 'ssr'
			});

			require("../../register")(compileOptions);

			try {
				if (config.before_test) config.before_test();

				const Component = require(`../runtime/samples/${dir}/main.svelte`).default;
				const { html } = Component.render(config.props, {
					store: (config.store !== true) && config.store
				});

				if (config.ssrHtml) {
					assert.htmlEqual(html, config.ssrHtml);
				} else if (config.html) {
					assert.htmlEqual(html, config.html);
				}

				if (config.after_test) config.after_test();

				if (config.show) {
					showOutput(cwd, compileOptions);
				}
			} catch (err) {
				if (config.error) {
					if (typeof config.error === 'function') {
						config.error(assert, err);
					} else {
						assert.equal(config.error, err.message);
					}
				} else {
					showOutput(cwd, compileOptions);
					throw err;
				}
			}
		});
	});
});

~~~

#### 4. bash

~~~
cd /testbed; cat src/compiler/compile/utils/get_slot_data.ts src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts src/compiler/compile/nodes/Let.ts src/compiler/compile/utils/stringify_props.ts; sed -n 1,105p src/compiler/compile/render_dom/wrappers/Slot.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
import { snip } from './snip';
import { stringify_attribute } from './stringify_attribute';
import Attribute from '../nodes/Attribute';

export default function get_slot_data(values: Map<string, Attribute>, is_ssr: boolean) {
	return Array.from(values.values())
		.filter(attribute => attribute.name !== 'name')
		.map(attribute => {
			const value = attribute.is_true
				? 'true'
				: attribute.chunks.length === 0
					? '""'
					: attribute.chunks.length === 1 && attribute.chunks[0].type !== 'Text'
						? snip(attribute.chunks[0])
						: '`' + stringify_attribute(attribute, is_ssr) + '`';

			return `${attribute.name}: ${value}`;
		});
}import Let from '../../../nodes/Let';

export function get_slot_scope(lets: Let[]) {
	if (lets.length === 0) return '';
	return `{ ${lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ')} }`;
}import Let from '../../../nodes/Let';

export function get_context_merger(lets: Let[]) {
	if (lets.length === 0) return null;

	const input = lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ');

	const names = new Set();
	lets.forEach(l => {
		l.names.forEach(name => {
			names.add(name);
		});
	});

	const output = Array.from(names).join(', ');

	return `({ ${input} }) => ({ ${output} })`;
}import Node from './shared/Node';
import Component from '../Component';
import { walk } from 'estree-walker';

const applicable = new Set(['Identifier', 'ObjectExpression', 'ArrayExpression', 'Property']);

export default class Let extends Node {
	type: 'Let';
	name: string;
	value: string;
	names: string[] = [];

	constructor(component: Component, parent, scope, info) {
		super(component, parent, scope, info);

		this.name = info.name;
		this.value = info.expression && `[✂${info.expression.start}-${info.expression.end}✂]`;

		if (info.expression) {
			walk(info.expression, {
				enter: node => {
					if (!applicable.has(node.type)) {
						component.error(node, {
							code: 'invalid-let',
							message: `let directive value must be an identifier or an object/array pattern`
						});
					}

					if (node.type === 'Identifier') {
						this.names.push(node.name);
					}
				}
			});
		} else {
			this.names.push(this.name);
		}
	}
}export function stringify_props(props: string[]) {
	if (!props.length) return '{}';

	const joined = props.join(', ');
	if (joined.length > 40) {
		// make larger data objects readable
		return `{\n\t${props.join(',\n\t')}\n}`;
	}

	return `{ ${joined} }`;
}import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import Slot from '../../nodes/Slot';
import FragmentWrapper from './Fragment';
import deindent from '../../utils/deindent';
import { sanitize, quote_prop_if_necessary } from '../../../utils/names';
import add_to_set from '../../utils/add_to_set';
import get_slot_data from '../../utils/get_slot_data';
import { stringify_props } from '../../utils/stringify_props';
import Expression from '../../nodes/shared/Expression';
import is_dynamic from './shared/is_dynamic';

export default class SlotWrapper extends Wrapper {
	node: Slot;
	fragment: FragmentWrapper;

	var = 'slot';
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

		this.fragment = new FragmentWrapper(
			renderer,
			block,
			node.children,
			parent,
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
		parent_node: string,
		parent_nodes: string
	) {
		const { renderer } = this;

		const { slot_name } = this.node;

		let get_slot_changes;
		let get_slot_context;

		if (this.node.values.size > 0) {
			get_slot_changes = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_changes`);
			get_slot_context = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_context`);

			const context_props = get_slot_data(this.node.values, false);
			const changes_props = [];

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

				const dynamic_dependencies = Array.from(attribute.dependencies).filter(name => {
					const variable = renderer.component.var_lookup.get(name);
					return is_dynamic(variable);
				});

				if (dynamic_dependencies.length > 0) {
					changes_props.push(`${attribute.name}: ${dynamic_dependencies.join(' || ')}`);
				}
			});

			const arg = dependencies.size > 0 ? `{ ${Array.from(dependencies).join(', ')} }` : '';

			renderer.blocks.push(deindent`
				const ${get_slot_changes} = (${arg}) => (${stringify_props(changes_props)});
				const ${get_slot_context} = (${arg}) => (${stringify_props(context_props)});
			`);
		} else {
			get_slot_changes = 'null';
			get_slot_context = 'null';
		}

~~~

#### 5. bash

~~~
cd /testbed; sed -n 170,460p src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s

		if (!uses_spread && (this.node.attributes.filter(a => a.is_dynamic).length || this.node.bindings.length || non_let_dependencies.length > 0)) {
			updates.push(`var ${name_changes} = {};`);
		}

		if (this.node.attributes.length) {
			if (uses_spread) {
				const levels = block.get_unique_name(`${this.var}_spread_levels`);

				const initial_props = [];
				const changes = [];

				const all_dependencies = new Set();

				this.node.attributes.forEach(attr => {
					add_to_set(all_dependencies, attr.dependencies);
				});

				this.node.attributes.forEach((attr, i) => {
					const { name, dependencies } = attr;

					const condition = dependencies.size > 0 && (dependencies.size !== all_dependencies.size)
						? `(${Array.from(dependencies).map(d => `changed.${d}`).join(' || ')})`
						: null;

					if (attr.is_spread) {
						const value = attr.expression.render(block);
						initial_props.push(value);

						changes.push(condition ? `${condition} && ${value}` : value);
					} else {
						const obj = `{ ${quote_name_if_necessary(name)}: ${attr.get_value(block)} }`;
						initial_props.push(obj);

						changes.push(condition ? `${condition} && ${obj}` : `${levels}[${i}]`);
					}
				});

				block.builders.init.add_block(deindent`
					var ${levels} = [
						${initial_props.join(',\n')}
					];
				`);

				statements.push(deindent`
					for (var #i = 0; #i < ${levels}.length; #i += 1) {
						${props} = @assign(${props}, ${levels}[#i]);
					}
				`);

				const conditions = Array.from(all_dependencies).map(dep => `changed.${dep}`).join(' || ');

				updates.push(deindent`
					var ${name_changes} = ${all_dependencies.size === 1 ? `${conditions}` : `(${conditions})`} ? @get_spread_update(${levels}, [
						${changes.join(',\n')}
					]) : {};
				`);
			} else {
				this.node.attributes
					.filter((attribute: Attribute) => attribute.is_dynamic)
					.forEach((attribute: Attribute) => {
						if (attribute.dependencies.size > 0) {
							/* eslint-disable @typescript-eslint/indent,indent */
							updates.push(deindent`
								if (${[...attribute.dependencies]
									.map(dependency => `changed.${dependency}`)
									.join(' || ')}) ${name_changes}${quote_prop_if_necessary(attribute.name)} = ${attribute.get_value(block)};
							`);
							/* eslint-enable @typescript-eslint/indent,indent */
						}
					});
			}
		}

		if (non_let_dependencies.length > 0) {
			updates.push(`if (${non_let_dependencies.map(n => `changed.${n}`).join(' || ')}) ${name_changes}.$$scope = { changed, ctx };`);
		}

		const munged_bindings = this.node.bindings.map(binding => {
			component.has_reactive_assignments = true;

			if (binding.name === 'this') {
				return bind_this(component, block, binding, this.var);
			}

			const name = component.get_unique_name(`${this.var}_${binding.name}_binding`);

			component.add_var({
				name,
				internal: true,
				referenced: true
			});

			const updating = block.get_unique_name(`updating_${binding.name}`);
			block.add_variable(updating);

			const snippet = binding.expression.render(block);

			statements.push(deindent`
				if (${snippet} !== void 0) {
					${props}${quote_prop_if_necessary(binding.name)} = ${snippet};
				}`
			);

			updates.push(deindent`
				if (!${updating} && ${[...binding.expression.dependencies].map((dependency: string) => `changed.${dependency}`).join(' || ')}) {
					${name_changes}${quote_prop_if_necessary(binding.name)} = ${snippet};
				}
			`);

			const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
			const dependencies = Array.from(binding.expression.dependencies);

			let lhs = component.source.slice(binding.expression.node.start, binding.expression.node.end).trim();

			if (binding.is_contextual && binding.expression.node.type === 'Identifier') {
				// bind:x={y} — we can't just do `y = x`, we need to
				// to `array[index] = x;
				const { name } = binding.expression.node;
				const { object, property, snippet } = block.bindings.get(name);
				lhs = snippet;
				contextual_dependencies.push(object, property);
			}

			const value = block.get_unique_name('value');
			const args = [value];
			if (contextual_dependencies.length > 0) {
				args.push(`{ ${contextual_dependencies.join(', ')} }`);

				block.builders.init.add_block(deindent`
					function ${name}(${value}) {
						ctx.${name}.call(null, ${value}, ctx);
						${updating} = true;
						@add_flush_callback(() => ${updating} = false);
					}
				`);

				block.maintain_context = true; // TODO put this somewhere more logical
			} else {
				block.builders.init.add_block(deindent`
					function ${name}(${value}) {
						ctx.${name}.call(null, ${value});
						${updating} = true;
						@add_flush_callback(() => ${updating} = false);
					}
				`);
			}

			const body = deindent`
				function ${name}(${args.join(', ')}) {
					${lhs} = ${value};
					${component.invalidate(dependencies[0])};
				}
			`;

			component.partly_hoisted.push(body);

			return `@binding_callbacks.push(() => @bind(${this.var}, '${binding.name}', ${name}));`;
		});

		const munged_handlers = this.node.handlers.map(handler => {
			let snippet = handler.render(block);
			if (handler.modifiers.has('once')) snippet = `@once(${snippet})`;

			return `${name}.$on("${handler.name}", ${snippet});`;
		});

		if (this.node.name === 'svelte:component') {
			const switch_value = block.get_unique_name('switch_value');
			const switch_props = block.get_unique_name('switch_props');

			const snippet = this.node.expression.render(block);

			block.builders.init.add_block(deindent`
				var ${switch_value} = ${snippet};

				function ${switch_props}(ctx) {
					${(this.node.attributes.length || this.node.bindings.length) && deindent`
					${props && `let ${props} = ${attribute_object};`}`}
					${statements}
					return ${stringify_props(component_opts)};
				}

				if (${switch_value}) {
					var ${name} = new ${switch_value}(${switch_props}(ctx));

					${munged_bindings}
					${munged_handlers}
				}
			`);

			block.builders.create.add_line(
				`if (${name}) ${name}.$$.fragment.c();`
			);

			if (parent_nodes && this.renderer.options.hydratable) {
				block.builders.claim.add_line(
					`if (${name}) ${name}.$$.fragment.l(${parent_nodes});`
				);
			}

			block.builders.mount.add_block(deindent`
				if (${name}) {
					@mount_component(${name}, ${parent_node || '#target'}, ${parent_node ? 'null' : 'anchor'});
				}
			`);

			const anchor = this.get_or_create_anchor(block, parent_node, parent_nodes);
			const update_mount_node = this.get_update_mount_node(anchor);

			if (updates.length) {
				block.builders.update.add_block(deindent`
					${updates}
				`);
			}

			block.builders.update.add_block(deindent`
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
						${name} = new ${switch_value}(${switch_props}(ctx));

						${munged_bindings}
						${munged_handlers}

						${name}.$$.fragment.c();
						@transition_in(${name}.$$.fragment, 1);
						@mount_component(${name}, ${update_mount_node}, ${anchor});
					} else {
						${name} = null;
					}
				}
			`);

			block.builders.intro.add_block(deindent`
				if (${name}) @transition_in(${name}.$$.fragment, #local);
			`);

			if (updates.length) {
				block.builders.update.add_block(deindent`
					else if (${switch_value}) {
						${name}.$set(${name_changes});
					}
				`);
			}

			block.builders.outro.add_line(
				`if (${name}) @transition_out(${name}.$$.fragment, #local);`
			);

			block.builders.destroy.add_line(`if (${name}) @destroy_component(${name}${parent_node ? '' : ', detaching'});`);
		} else {
			const expression = this.node.name === 'svelte:self'
				? '__svelte:self__' // TODO conflict-proof this
				: component.qualify(this.node.name);

			block.builders.init.add_block(deindent`
				${(this.node.attributes.length || this.node.bindings.length) && deindent`
				${props && `let ${props} = ${attribute_object};`}`}
				${statements}
				var ${name} = new ${expression}(${stringify_props(component_opts)});

				${munged_bindings}
				${munged_handlers}
			`);

			block.builders.create.add_line(`${name}.$$.fragment.c();`);

			if (parent_nodes && this.renderer.options.hydratable) {
				block.builders.claim.add_line(
					`${name}.$$.fragment.l(${parent_nodes});`
				);
			}

			block.builders.mount.add_line(
				`@mount_component(${name}, ${parent_node || '#target'}, ${parent_node ? 'null' : 'anchor'});`
			);

			block.builders.intro.add_block(deindent`
				@transition_in(${name}.$$.fragment, #local);
			`);

			if (updates.length) {

~~~

#### 6. bash

~~~
cd /testbed; for d in component-slot-name-with-hyphen spread-component spread-component-with-bind binding-using-props component-slot-spread-props; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; git log --oneline -S"quote_name_if_necessary" -- src | cat; ls test/js/samples | grep -i "ssr\|slot\|comp"; git log --stat -5 --oneline -S"quote_prop_if_necessary" -- src | cat; cat mocha.opts; git diff | head -40; ls -la compiler.js internal | head
~~~

**Result 6**

~~~
exit code 0, 0.6s
== test/runtime/samples/component-slot-name-with-hyphen/Nested.svelte
<div>
	<slot name="foo-bar"/>
</div>== test/runtime/samples/component-slot-name-with-hyphen/_config.js
export default {
	html: '<div><p slot="foo-bar">Hello</p></div>'
};
== test/runtime/samples/component-slot-name-with-hyphen/main.svelte
<script>
	import Nested from './Nested.svelte';
</script>

<Nested>
	<p slot="foo-bar">Hello</p>
</Nested>== test/runtime/samples/spread-component/Widget.svelte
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
== test/runtime/samples/spread-component/_config.js
export default {
	props: {
		props: {
			foo: 'lol',
			baz: 40 + 2,
			qux: `this is a ${'piece of'} string`,
			quux: 'core'
		}
	},

	html: `
		<div><p>foo: lol</p>
		<p>baz: 42 (number)</p>
		<p>qux: named</p>
		<p>quux: core</p></div>
	`,

	test({ assert, component, target }) {
		component.props = {
			foo: 'wut',
			baz: 40 + 3,
			qux: `this is a ${'rather boring'} string`,
			quux: 'heart'
		};

		assert.htmlEqual(target.innerHTML, `
			<div><p>foo: wut</p>
			<p>baz: 43 (number)</p>
			<p>qux: named</p>
			<p>quux: heart</p></div>
		`);
	}
};
== test/runtime/samples/spread-component/main.svelte
<script>
	import Widget from './Widget.svelte';

	export let props;
</script>

<div>
	<Widget {...props} qux="named"/>
</div>
== test/runtime/samples/spread-component-with-bind/Widget.svelte
<script>
	export let value;
</script>

<p>{value}</p>
<input bind:value/>== test/runtime/samples/spread-component-with-bind/_config.js
export default {
	html: `
		<p>foo</p>
		<input>
	`,

	ssrHtml: `
		<p>foo</p>
		<input value=foo>
	`,

	async test({ assert, component, target, window }) {
		const input = target.querySelector('input');

		input.value = 'bar';
		await input.dispatchEvent(new window.Event('input'));

		assert.htmlEqual(target.innerHTML, `
			<p>bar</p>
			<input>
		`);
	}
};
== test/runtime/samples/spread-component-with-bind/main.svelte
<script>
	import Widget from './Widget.svelte';

	export let props = {};
	export let x = 'foo';
</script>

<svelte:component this={Widget} {...props} bind:value={x} />== test/runtime/samples/binding-using-props/TextInput.svelte
<script>
    export let actualValue;
    let x = $$props;
</script>

<input bind:value={actualValue}>== test/runtime/samples/binding-using-props/_config.js
export default {
	async test({ assert, target, window }) {
		const input = target.querySelector('input');

		const event = new window.Event('input');
		input.value = 'changed';
		await input.dispatchEvent(event);

		assert.htmlEqual(target.innerHTML, `
			<input>
			<p>changed</p>
		`);
	}
};== test/runtime/samples/binding-using-props/main.svelte
<script>
	import Input from './TextInput.svelte';
	export let actualValue = '';
</script>

<Input bind:actualValue />
<p>{actualValue}</p>== test/runtime/samples/component-slot-spread-props/Nested.svelte
<div>
  <slot />
  <div {...$$props}></div>
</div>
== test/runtime/samples/component-slot-spread-props/_config.js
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
== test/runtime/samples/component-slot-spread-props/main.svelte
<script>
	import Nested from './Nested.svelte';
	export let value = '';
</script>

<Nested class="foo">
	<input bind:value />
</Nested>
f369d8f0 [Element][SSR] Set class expression if spread is used
52c42d32 remove unused import
5ae5bb4b handle arbitrary slot names
21d56c9e Tidy up (#2252)
component-static
component-static-array
component-static-immutable
component-static-immutable2
computed-collapsed-if
debug-ssr-foo
dev-warning-missing-data-computed
non-imported-component
ssr-no-oncreate-etc
ssr-preserve-comments
52c42d32 remove unused import
 src/compile/render-dom/index.ts | 1 -
 1 file changed, 1 deletion(-)
5ae5bb4b handle arbitrary slot names
 src/compile/render-dom/index.ts         | 7 +++----
 src/compile/render-dom/wrappers/Slot.ts | 4 ++--
 2 files changed, 5 insertions(+), 6 deletions(-)
21d56c9e Tidy up (#2252)
 src/compile/render-dom/wrappers/Element/index.ts   | 424 ++++++++++-----------
 .../render-dom/wrappers/InlineComponent/index.ts   | 199 +++++-----
 src/compile/render-ssr/handlers/Element.ts         |  81 ++--
 src/compile/render-ssr/handlers/Slot.ts            |   6 +-
 src/utils/names.ts                                 | 115 ++++++
 5 files changed, 468 insertions(+), 357 deletions(-)
test/test.jsdiff --git a/package-lock.json b/package-lock.json
index bcde04de..a2671440 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -1,8 +1,4841 @@
 {
   "name": "svelte",
-  "version": "3.6.7",
-  "lockfileVersion": 1,
+  "version": "3.6.9",
+  "lockfileVersion": 2,
   "requires": true,
+  "packages": {
+    "": {
+      "name": "svelte",
+      "version": "3.6.9",
+      "license": "MIT",
+      "devDependencies": {
+        "@types/mocha": "^5.2.7",
+        "@types/node": "=8",
+        "@typescript-eslint/eslint-plugin": "^1.11.0",
+        "@typescript-eslint/parser": "^1.11.0",
+        "acorn": "^6.2.0",
+        "acorn-dynamic-import": "^4.0.0",
+        "agadoo": "^1.0.1",
+        "c8": "^5.0.1",
+        "codecov": "^3.5.0",
+        "css-tree": "1.0.0-alpha22",
+        "eslint": "^6.0.1",
+        "eslint-plugin-import": "^2.18.0",
+        "eslint-plugin-svelte3": "^2.6.0",
+        "estree-walker": "^0.6.1",
+        "is-reference": "^1.1.3",
+        "jsdom": "^15.1.1",
+        "kleur": "^3.0.3",
+        "locate-character": "^2.0.5",
+        "magic-string": "^0.25.3",
+        "mocha": "^6.1.4",
+        "puppeteer": "^1.18.1",
+        "rollup": "^1.16.6",
-rw-r--r-- 1 root root 391769 Aug 28  2025 compiler.js

internal:
total 96
drwxr-xr-x 2 root root  4096 Aug 28  2025 .
drwxr-xr-x 1 root root  4096 Dec 22 05:51 ..
-rw-r--r-- 1 root root    48 Aug 28  2025 index.d.ts
-rw-r--r-- 1 root root 38129 Aug 28  2025 index.js
-rw-r--r-- 1 root root 35357 Aug 28  2025 index.mjs
-rw-r--r-- 1 root root    77 Aug 28  2025 package.json

~~~

**Assistant**

~~~
Components, bindings, slot props and `let:` all build object keys from raw names. I'll write tests for each of them first.
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-prop-name-illegal/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>42</p>\n\t\t<p>static</p>\n\t\t<p>a 1 b</p>\n\t\t<p>true</p>\n\t\t<p>\"\"</p>\n\t\t<p>1</p>\n\t\t<p>legal</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.n = 2;\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>42</p>\n\t\t\t<p>static</p>\n\t\t\t<p>a 2 b</p>\n\t\t\t<p>true</p>\n\t\t\t<p>\"\"</p>\n\t\t\t<p>2</p>\n\t\t\t<p>legal</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/component-prop-name-illegal/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-prop-name-illegal/Foo.svelte",
 "content": "<p>{$$props['x-y-z']}</p>\n<p>{$$props['data-static']}</p>\n<p>{$$props['data-mixed']}</p>\n<p>{$$props['is-true']}</p>\n<p>{JSON.stringify($$props['is-empty'])}</p>\n<p>{$$props['1st']}</p>\n<p>{$$props.legal}</p>\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/component-prop-name-illegal/Foo.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-prop-name-illegal/main.svelte",
 "content": "<script>\n\timport Foo from './Foo.svelte';\n\n\texport let n = 1;\n</script>\n\n<Foo x-y-z={42} data-static=\"static\" data-mixed=\"a {n} b\" is-true is-empty=\"\" 1st={n} legal=\"legal\"/>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/component-prop-name-illegal/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/spread-component-prop-name-illegal/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>42</p>\n\t\t<p>b</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.n = 43;\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>43</p>\n\t\t\t<p>b</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/spread-component-prop-name-illegal/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/spread-component-prop-name-illegal/Foo.svelte",
 "content": "<p>{$$props['x-y-z']}</p>\n<p>{$$props['a-b']}</p>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/spread-component-prop-name-illegal/Foo.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/spread-component-prop-name-illegal/main.svelte",
 "content": "<script>\n\timport Foo from './Foo.svelte';\n\n\texport let n = 42;\n\texport let props = { 'x-y-z': 1, 'a-b': 'b' };\n</script>\n\n<svelte:component this={Foo} {...props} x-y-z={n}/>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/spread-component-prop-name-illegal/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-name-illegal/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>42</p>\n\t\t<p>42</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.n = 43;\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>43</p>\n\t\t\t<p>43</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/component-binding-name-illegal/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-name-illegal/Foo.svelte",
 "content": "<p>{$$props['x-y-z']}</p>\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/component-binding-name-illegal/Foo.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-name-illegal/main.svelte",
 "content": "<script>\n\timport Foo from './Foo.svelte';\n\n\texport let n = 42;\n\texport let props = {};\n</script>\n\n<Foo bind:x-y-z={n}/>\n<Foo {...props} bind:x-y-z={n}/>\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/component-binding-name-illegal/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-slot-let-name-illegal/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>42 static</p>\n\t\t<p slot=\"named\">42</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.n = 43;\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>43 static</p>\n\t\t\t<p slot=\"named\">43</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/runtime/samples/component-slot-let-name-illegal/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-slot-let-name-illegal/Foo.svelte",
 "content": "<script>\n\texport let n;\n</script>\n\n<slot x-y-z={n} data-static=\"static\"/>\n<slot name=\"named\" x-y-z={n}/>\n"
}
~~~

**Result 17**

~~~
Created /testbed/test/runtime/samples/component-slot-let-name-illegal/Foo.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-slot-let-name-illegal/main.svelte",
 "content": "<script>\n\timport Foo from './Foo.svelte';\n\n\texport let n = 42;\n</script>\n\n<Foo {n} let:x-y-z={value} let:data-static={text}>\n\t<p>{value} {text}</p>\n</Foo>\n\n<Foo {n}>\n\t<p slot=\"named\" let:x-y-z={value}>{value}</p>\n</Foo>\n"
}
~~~

**Result 18**

~~~
Created /testbed/test/runtime/samples/component-slot-let-name-illegal/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"illegal\" 2>&1 | grep -v \"^\\s*at \" | tail -150; git status --short",
 "timeout_s": 300
}
~~~

**Result 19**

~~~
exit code 0, 3.2s
<< main.svelte
    6) component-prop-name-illegal

>> Foo.svelte
    1: /* Foo.svelte generated by Svelte v3.6.9 */
    2: import { create_ssr_component } from "/testbed/internal";
    3:
    4: const Foo = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
    5:     let { n } = $$props;
    6:
    7:     if ($$props.n === void 0 && $$bindings.n && n !== void 0) $$bindings.n(n);
    8:
    9:     return `${$$slots.default ? $$slots.default({ x-y-z: n, data-static: `static` }) : ``}
   10:     ${$$slots.named ? $$slots.named({ x-y-z: n, data-static: `static` }) : ``}`;
   11: });
   12:
   13: export default Foo;
<< Foo.svelte

>> main.svelte
    1: /* main.svelte generated by Svelte v3.6.9 */
    2: import {
    3:     create_ssr_component,
    4:     escape,
    5:     validate_component
    6: } from "/testbed/internal";
    7: import Foo from "./Foo.svelte";
    8:
    9: const Main = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
   10:     let { n = 42 } = $$props;
   11:
   12:     if ($$props.n === void 0 && $$bindings.n && n !== void 0) $$bindings.n(n);
   13:
   14:     return `${validate_component(Foo, 'Foo').$$render($$result, { n: n }, {}, {
   15:         default: ({ x-y-z: value, data-static: text }) => `
   16:         <p>${escape(value)} ${escape(text)}</p>
   17:     `
   18:     })}
   19:
   20:     ${validate_component(Foo, 'Foo').$$render($$result, { n: n }, {}, {
   21:         default: () => `
   22:         `,
   23:         named: ({ x-y-z: value }) => `<p slot="named">${escape(value)}</p>
   24:     `
   25:     })}`;
   26: });
   27:
   28: export default Main;
<< main.svelte
    7) component-slot-let-name-illegal

>> Foo.svelte
    1: /* Foo.svelte generated by Svelte v3.6.9 */
    2: import { create_ssr_component, escape } from "/testbed/internal";
    3:
    4: const Foo = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
    5:     return `<p>${escape($$props['x-y-z'])}</p>
    6:     <p>${escape($$props['a-b'])}</p>`;
    7: });
    8:
    9: export default Foo;
<< Foo.svelte

>> main.svelte
    1: /* main.svelte generated by Svelte v3.6.9 */
    2: import {
    3:     create_ssr_component,
    4:     missing_component,
    5:     validate_component
    6: } from "/testbed/internal";
    7: import Foo from "./Foo.svelte";
    8:
    9: const Main = create_ssr_component(($$result, $$props, $$bindings, $$slots) => {
   10:     let { n = 42, props = { 'x-y-z': 1, 'a-b': 'b' } } = $$props;
   11:
   12:     if ($$props.n === void 0 && $$bindings.n && n !== void 0) $$bindings.n(n);
   13:     if ($$props.props === void 0 && $$bindings.props && props !== void 0) $$bindings.props(props);
   14:
   15:     return `${validate_component(((Foo) || missing_component), 'svelte:component').$$render($$result, Object.assign(props, { x-y-z: n }), {}, {})}`;
   16: });
   17:
   18: export default Main;
<< main.svelte
    8) spread-component-prop-name-illegal

  validate
    ✓ errors if options.name is illegal


  6 passing (317ms)
  8 failing

  1) runtime
       component-binding-name-illegal :
     /testbed/test/runtime/samples/component-binding-name-illegal/main.svelte:25
	var updating_x-y-z$, t$, updating_x-y-z$_1, current$;
	              ^

SyntaxError: Unexpected token '-'

  2) runtime
       component-binding-name-illegal (with hydration):
     Error: skipping test, already failed

  3) runtime
       component-slot-let-name-illegal :
     /testbed/test/runtime/samples/component-slot-let-name-illegal/main.svelte:109
		default: [create_default_slot$_1, ({ x-y-z: value, data-static: text }) => ({ value, text })]
		                                      ^

SyntaxError: Unexpected token '-'

  4) runtime
       component-slot-let-name-illegal (with hydration):
     Error: skipping test, already failed

  5) ssr
       component-binding-name-illegal:
     /testbed/test/runtime/samples/component-binding-name-illegal/main.svelte:25
		$$rendered = `${validate_component$(Foo, 'Foo').$$render($$result, { x-y-z: n }, {
		                                                                      ^

SyntaxError: Unexpected token '-'

  6) ssr
       component-prop-name-illegal:
     /testbed/test/runtime/samples/component-prop-name-illegal/main.svelte:17
		x-y-z: 42,
		 ^

SyntaxError: Unexpected token '-'

  7) ssr
       component-slot-let-name-illegal:
     /testbed/test/runtime/samples/component-slot-let-name-illegal/main.svelte:17
		default: ({ x-y-z: value, data-static: text }) => `
		             ^

SyntaxError: Unexpected token '-'

  8) ssr
       spread-component-prop-name-illegal:
     /testbed/test/runtime/samples/spread-component-prop-name-illegal/main.svelte:20
	return `${validate_component$(((Foo) || missing_component$), 'svelte:component').$$render($$result, Object$.assign(props, { x-y-z: n }), {}, {})}`;
	                                                                                                                             ^

SyntaxError: Unexpected token '-'



 M package-lock.json
 M package.json
?? test/runtime/samples/component-binding-name-illegal/
?? test/runtime/samples/component-prop-name-illegal/
?? test/runtime/samples/component-slot-let-name-illegal/
?? test/runtime/samples/spread-component-prop-name-illegal/

~~~

**Assistant**

~~~
The failures match the issue. One oddity is that the named slot also received `data-static`, so I'll check that while fixing the names.
~~~

#### 20. bash

~~~
cd /testbed; cat src/compiler/compile/nodes/Slot.ts; grep -rn "binding.name}\|\.name}: \|attr.name}\b\|{name}: " src/compiler/compile | grep -v quote_; sed -n 1,40p src/compiler/compile/render_dom/wrappers/shared/bind_this.ts; grep -n "get_unique_name" -A22 src/compiler/compile/Component.ts | head -60
~~~

**Result 20**

~~~
exit code 0, 0.2s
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
					code: `invalid-slot-directive`,
					message: `<slot> cannot have directives`
				});
			}

			if (attr.name === 'name') {
				if (attr.value.length !== 1 || attr.value[0].type !== 'Text') {
					component.error(attr, {
						code: `dynamic-slot-name`,
						message: `<slot> name cannot be dynamic`
					});
				}

				this.slot_name = attr.value[0].data;
				if (this.slot_name === 'default') {
					component.error(attr, {
						code: `invalid-slot-name`,
						message: `default is a reserved word — it cannot be used as a slot name`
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
src/compiler/compile/utils/get_slot_data.ts:17:			return `${attribute.name}: ${value}`;
src/compiler/compile/render_dom/wrappers/Slot.ts:92:					changes_props.push(`${attribute.name}: ${dynamic_dependencies.join(' || ')}`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:255:			const name = component.get_unique_name(`${this.var}_${binding.name}_binding`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:263:			const updating = block.get_unique_name(`updating_${binding.name}`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:327:			return `@binding_callbacks.push(() => @bind(${this.var}, '${binding.name}', ${name}));`;
src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts:6:	const input = lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ');
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:46:		binding_props.push(`${binding.name}: ${snippet}`);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:47:		binding_fns.push(`${binding.name}: $$value => { ${snippet} = $$value; $$settled = false }`);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:61:						return `{ ${attribute.name}: ${get_attribute_value(attribute)} }`;
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:70:				.map(attribute => `${attribute.name}: ${get_attribute_value(attribute)}`)
src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts:5:	return `{ ${lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ')} }`;
src/compiler/compile/create_module.ts:58:		`const ${stringify_props(globals.map(g => `${g.name}: ${g.alias}`).sort())} = ${helpers.find(({ name }) => name === 'globals').alias};`
src/compiler/compile/create_module.ts:98:	const declarations = helpers.map(h => `${h.alias === h.name ? h.name : `${h.name}: ${h.alias}`}`).sort();
src/compiler/compile/create_module.ts:104:		`const ${stringify_props(globals.map(g => `${g.name}: ${g.alias}`).sort())} = ${helpers.find(({ name }) => name === 'globals').alias};`
src/compiler/compile/create_module.ts:120:					: `${s.imported.name}: ${s.local.name}`;
src/compiler/compile/nodes/shared/Expression.ts:278:							? `${name}: ctx.`
src/compiler/compile/nodes/Element.ts:597:						message: `'${binding.name}' is not a valid binding on <svg>. Use '${name.replace('offset', 'client')}' instead`
src/compiler/compile/nodes/Element.ts:602:						message: `'${binding.name}' is not a valid binding on SVG elements`
src/compiler/compile/nodes/Element.ts:607:						message: `'${binding.name}' is not a valid binding on void elements like <${this.name}>. Use a wrapper element instead`
src/compiler/compile/nodes/Element.ts:632:					message: `'${binding.name}' is not a valid binding`
import flatten_reference from '../../../utils/flatten_reference';
import deindent from '../../../utils/deindent';
import Component from '../../../Component';
import Block from '../../Block';
import Binding from '../../../nodes/Binding';

export default function bind_this(component: Component, block: Block, binding: Binding, variable: string) {
	const fn = component.get_unique_name(`${variable}_binding`);

	component.add_var({
		name: fn,
		internal: true,
		referenced: true
	});

	let lhs;
	let object;
	let body;

	if (binding.is_contextual && binding.expression.node.type === 'Identifier') {
		// bind:x={y} — we can't just do `y = x`, we need to
		// to `array[index] = x;
		const { name } = binding.expression.node;
		const { snippet } = block.bindings.get(name);
		lhs = snippet;

		body = `${lhs} = $$value`; // TODO we need to invalidate... something
	} else {
		object = flatten_reference(binding.expression.node).name;
		lhs = component.source.slice(binding.expression.node.start, binding.expression.node.end).trim();

		body = binding.expression.node.type === 'Identifier'
			? deindent`
				${component.invalidate(object, `${lhs} = $$value`)};
			`
			: deindent`
				${lhs} = $$value;
				${component.invalidate(object)};
			`;
	}
175:		this.name = this.get_unique_name(name);
176-
177-		this.walk_instance_js_post_template();
178-
179-		if (!compile_options.customElement) this.stylesheet.reify();
180-
181-		this.stylesheet.warn_on_unused_selectors(this);
182-	}
183-
184-	add_var(variable: Var) {
185-		this.vars.push(variable);
186-		this.var_lookup.set(variable.name, variable);
187-	}
188-
189-	add_reference(name: string) {
190-		const variable = this.var_lookup.get(name);
191-
192-		if (variable) {
193-			variable.referenced = true;
194-		} else if (name === '$$props') {
195-			this.add_var({
196-				name,
197-				injected: true,
--
230:			this.aliases.set(name, this.get_unique_name(name));
231-		}
232-
233-		return this.aliases.get(name);
234-	}
235-
236-	helper(name: string) {
237-		const alias = this.alias(name);
238-		this.helpers.set(name, alias);
239-		return alias;
240-	}
241-
242-	global(name: string) {
243-		const alias = this.alias(name);
244-		this.globals.set(name, alias);
245-		return alias;
246-	}
247-
248-	generate(result: string) {
249-		let js = null;
250-		let css = null;
251-
252-		if (result) {
--
374:	get_unique_name(name: string) {
375-		if (test) name = `${name}$`;
376-		let alias = name;
377-		for (
378-			let i = 1;
379-			reserved.has(alias) ||
380-			this.var_lookup.has(alias) ||
381-			this.used_names.has(alias) ||
382-			this.globally_used_names.has(alias);
383-			alias = `${name}_${i++}`
384-		);
385-		this.used_names.add(alias);

~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts",
 "old": "\t\tbinding_props.push(`${binding.name}: ${snippet}`);\n\t\tbinding_fns.push(`${binding.name}: $$value => { ${snippet} = $$value; $$settled = false }`);",
 "new": "\t\tconst name = quote_name_if_necessary(binding.name);\n\n\t\tbinding_props.push(`${name}: ${snippet}`);\n\t\tbinding_fns.push(`${name}: $$value => { ${snippet} = $$value; $$settled = false }`);"
}
~~~

**Result 21**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts",
 "old": "\t\t\t\t\t\treturn `{ ${attribute.name}: ",
 "new": "\t\t\t\t\t\treturn `{ ${quote_name_if_necessary(attribute.name)}: "
}
~~~

**Result 22**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts",
 "old": "\t\t\t\t.map(attribute => `${attribute.name}: ",
 "new": "\t\t\t\t.map(attribute => `${quote_name_if_necessary(attribute.name)}: "
}
~~~

**Result 23**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/InlineComponent.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/compiler/compile/utils/get_slot_data.ts",
 "old": "\t\t\treturn `${attribute.name}: ${value}`;",
 "new": "\t\t\treturn `${quote_name_if_necessary(attribute.name)}: ${value}`;"
}
~~~

**Result 24**

~~~
Edited /testbed/src/compiler/compile/utils/get_slot_data.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/compiler/compile/utils/get_slot_data.ts",
 "old": "import Attribute from '../nodes/Attribute';",
 "new": "import Attribute from '../nodes/Attribute';\nimport { quote_name_if_necessary } from '../../utils/names';"
}
~~~

**Result 25**

~~~
Edited /testbed/src/compiler/compile/utils/get_slot_data.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts",
 "old": "`${l.name}: ${l.value}`",
 "new": "`${quote_name_if_necessary(l.name)}: ${l.value}`"
}
~~~

**Result 26**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts",
 "old": "import Let from '../../../nodes/Let';",
 "new": "import Let from '../../../nodes/Let';\nimport { quote_name_if_necessary } from '../../../../utils/names';"
}
~~~

**Result 27**

~~~
Edited /testbed/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts",
 "old": "`${l.name}: ${l.value}`",
 "new": "`${quote_name_if_necessary(l.name)}: ${l.value}`"
}
~~~

**Result 28**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts",
 "old": "import Let from '../../../nodes/Let';",
 "new": "import Let from '../../../nodes/Let';\nimport { quote_name_if_necessary } from '../../../../utils/names';"
}
~~~

**Result 29**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "`${attribute.name}: ${dynamic",
 "new": "`${quote_name_if_necessary(attribute.name)}: ${dynamic"
}
~~~

**Result 30**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/Slot.ts",
 "old": "import { sanitize, quote_prop_if_necessary }",
 "new": "import { sanitize, quote_name_if_necessary, quote_prop_if_necessary }"
}
~~~

**Result 31**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/Slot.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts",
 "old": "`${this.var}_${binding.name}_binding`",
 "new": "`${this.var}_${sanitize(binding.name)}_binding`"
}
~~~

#### 33. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts",
 "old": "`updating_${binding.name}`",
 "new": "`updating_${sanitize(binding.name)}`"
}
~~~

**Result 32**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts (1 replacement(s)).
~~~

**Result 33**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts (1 replacement(s)).
~~~

**Assistant**

~~~
The named slot inheriting the default slot's values turns out to be intentional. Next I'll rebuild and run the full suite.
~~~

#### 34. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -30; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -n \"illegal\" /tmp/out.txt; grep -nE \"^  [0-9]+ (passing|failing|pending)\" -A60 /tmp/out.txt | head -120; npm run test:unit 2>&1 | tail -8; git status --short; git diff src",
 "timeout_s": 900
}
~~~

**Result 34**

~~~
exit code 0, 23.3s

src/runtime/store/index.ts → store/index.mjs, store/index.js...
created store/index.mjs, store/index.js in 26ms

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 28ms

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
created compiler.js in 1.1s

> svelte@3.6.9 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

189:    ✓ error-illegal-expression
542:    ✓ component-binding-name-illegal
543:    ✓ component-binding-name-illegal (with hydration)
598:    ✓ component-prop-name-illegal
599:    ✓ component-prop-name-illegal (with hydration)
640:    ✓ component-slot-let-name-illegal
641:    ✓ component-slot-let-name-illegal (with hydration)
1449:    ✓ spread-component-prop-name-illegal
1450:    ✓ spread-component-prop-name-illegal (with hydration)
1851:    ✓ component-binding-name-illegal
1878:    ✓ component-prop-name-illegal
1899:    ✓ component-slot-let-name-illegal
2210:    ✓ spread-component-prop-name-illegal
2464:    ✓ errors if options.name is illegal
2528:  2241 passing (8s)
2529:  39 pending
2530:  2 failing
2531-
2532-  1) custom-elements
2533-       "before all" hook for "custom-method":
2534-     Error: Failed to launch chrome!
2535-/testbed/node_modules/puppeteer/.local-chromium/linux-672088/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
2536-
2537-
2538-TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md
2539-
2540-      at onClose (node_modules/puppeteer/lib/Launcher.js:340:14)
2541-      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:329:50)
2542-      at Interface.emit (node:events:525:35)
2543-      at Interface.close (node:readline:590:8)
2544-      at Socket.onend (node:readline:280:10)
2545-      at Socket.emit (node:events:525:35)
2546-      at endReadableNT (node:internal/streams/readable:1358:12)
2547-      at processTicksAndRejections (node:internal/process/task_queues:83:21)
2548-
2549-  2) custom-elements
2550-       "after all" hook for "props":
2551-     TypeError: Cannot read properties of undefined (reading 'close')
2552-      at Context.<anonymous> (test/custom-elements/index.js:53:17)
2553-      at processImmediate (node:internal/timers:466:21)
2554-
2555-
2556-
  get_name_from_filename
    ✓ uses the basename
    ✓ uses the directory name, if basename is index
    ✓ handles unusual filenames


  14 passing (60ms)

 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
 M src/compiler/compile/render_dom/wrappers/Slot.ts
 M src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts
 M src/compiler/compile/render_ssr/handlers/InlineComponent.ts
 M src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts
 M src/compiler/compile/utils/get_slot_data.ts
?? test/runtime/samples/component-binding-name-illegal/
?? test/runtime/samples/component-prop-name-illegal/
?? test/runtime/samples/component-slot-let-name-illegal/
?? test/runtime/samples/spread-component-prop-name-illegal/
diff --git a/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts b/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
index c63879c0..81ce8fca 100644
--- a/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
+++ b/src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
@@ -252,7 +252,7 @@ export default class InlineComponentWrapper extends Wrapper {
                return bind_this(component, block, binding, this.var);
            }

-			const name = component.get_unique_name(`${this.var}_${binding.name}_binding`);
+			const name = component.get_unique_name(`${this.var}_${sanitize(binding.name)}_binding`);

            component.add_var({
                name,
@@ -260,7 +260,7 @@ export default class InlineComponentWrapper extends Wrapper {
                referenced: true
            });

-			const updating = block.get_unique_name(`updating_${binding.name}`);
+			const updating = block.get_unique_name(`updating_${sanitize(binding.name)}`);
            block.add_variable(updating);

            const snippet = binding.expression.render(block);
diff --git a/src/compiler/compile/render_dom/wrappers/Slot.ts b/src/compiler/compile/render_dom/wrappers/Slot.ts
index 4dd23277..01b366fd 100644
--- a/src/compiler/compile/render_dom/wrappers/Slot.ts
+++ b/src/compiler/compile/render_dom/wrappers/Slot.ts
@@ -4,7 +4,7 @@ import Block from '../Block';
 import Slot from '../../nodes/Slot';
 import FragmentWrapper from './Fragment';
 import deindent from '../../utils/deindent';
-import { sanitize, quote_prop_if_necessary } from '../../../utils/names';
+import { sanitize, quote_name_if_necessary, quote_prop_if_necessary } from '../../../utils/names';
 import add_to_set from '../../utils/add_to_set';
 import get_slot_data from '../../utils/get_slot_data';
 import { stringify_props } from '../../utils/stringify_props';
@@ -89,7 +89,7 @@ export default class SlotWrapper extends Wrapper {
                });

                if (dynamic_dependencies.length > 0) {
-					changes_props.push(`${attribute.name}: ${dynamic_dependencies.join(' || ')}`);
+					changes_props.push(`${quote_name_if_necessary(attribute.name)}: ${dynamic_dependencies.join(' || ')}`);
                }
            });

diff --git a/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts b/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts
index fafdd289..910419d1 100644
--- a/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts
+++ b/src/compiler/compile/render_dom/wrappers/shared/get_context_merger.ts
@@ -1,9 +1,10 @@
 import Let from '../../../nodes/Let';
+import { quote_name_if_necessary } from '../../../../utils/names';

 export function get_context_merger(lets: Let[]) {
    if (lets.length === 0) return null;

-	const input = lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ');
+	const input = lets.map(l => l.value ? `${quote_name_if_necessary(l.name)}: ${l.value}` : l.name).join(', ');

    const names = new Set();
    lets.forEach(l => {
diff --git a/src/compiler/compile/render_ssr/handlers/InlineComponent.ts b/src/compiler/compile/render_ssr/handlers/InlineComponent.ts
index 320bf5e6..b976092d 100644
--- a/src/compiler/compile/render_ssr/handlers/InlineComponent.ts
+++ b/src/compiler/compile/render_ssr/handlers/InlineComponent.ts
@@ -43,8 +43,10 @@ export default function(node: InlineComponent, renderer: Renderer, options: Rend
        // TODO this probably won't work for contextual bindings
        const snippet = snip(binding.expression);

-		binding_props.push(`${binding.name}: ${snippet}`);
-		binding_fns.push(`${binding.name}: $$value => { ${snippet} = $$value; $$settled = false }`);
+		const name = quote_name_if_necessary(binding.name);
+
+		binding_props.push(`${name}: ${snippet}`);
+		binding_fns.push(`${name}: $$value => { ${snippet} = $$value; $$settled = false }`);
    });

    const uses_spread = node.attributes.find(attr => attr.is_spread);
@@ -58,7 +60,7 @@ export default function(node: InlineComponent, renderer: Renderer, options: Rend
                    if (attribute.is_spread) {
                        return snip(attribute.expression);
                    } else {
-						return `{ ${attribute.name}: ${get_attribute_value(attribute)} }`;
+						return `{ ${quote_name_if_necessary(attribute.name)}: ${get_attribute_value(attribute)} }`;
                    }
                })
                .concat(binding_props.map(p => `{ ${p} }`))
@@ -67,7 +69,7 @@ export default function(node: InlineComponent, renderer: Renderer, options: Rend
    } else {
        props = stringify_props(
            node.attributes
-				.map(attribute => `${attribute.name}: ${get_attribute_value(attribute)}`)
+				.map(attribute => `${quote_name_if_necessary(attribute.name)}: ${get_attribute_value(attribute)}`)
                .concat(binding_props)
        );
    }
diff --git a/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts b/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts
index 52aa70f0..ac34b38e 100644
--- a/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts
+++ b/src/compiler/compile/render_ssr/handlers/shared/get_slot_scope.ts
@@ -1,6 +1,7 @@
 import Let from '../../../nodes/Let';
+import { quote_name_if_necessary } from '../../../../utils/names';

 export function get_slot_scope(lets: Let[]) {
    if (lets.length === 0) return '';
-	return `{ ${lets.map(l => l.value ? `${l.name}: ${l.value}` : l.name).join(', ')} }`;
+	return `{ ${lets.map(l => l.value ? `${quote_name_if_necessary(l.name)}: ${l.value}` : l.name).join(', ')} }`;
 }
\ No newline at end of file
diff --git a/src/compiler/compile/utils/get_slot_data.ts b/src/compiler/compile/utils/get_slot_data.ts
index ee64d8f1..097f172b 100644
--- a/src/compiler/compile/utils/get_slot_data.ts
+++ b/src/compiler/compile/utils/get_slot_data.ts
@@ -1,6 +1,7 @@
 import { snip } from './snip';
 import { stringify_attribute } from './stringify_attribute';
 import Attribute from '../nodes/Attribute';
+import { quote_name_if_necessary } from '../../utils/names';

 export default function get_slot_data(values: Map<string, Attribute>, is_ssr: boolean) {
    return Array.from(values.values())
@@ -14,6 +15,6 @@ export default function get_slot_data(values: Map<string, Attribute>, is_ssr: bo
                        ? snip(attribute.chunks[0])
                        : '`' + stringify_attribute(attribute, is_ssr) + '`';

-			return `${attribute.name}: ${value}`;
+			return `${quote_name_if_necessary(attribute.name)}: ${value}`;
        });
 }
\ No newline at end of file

~~~

**Assistant**

~~~
In SSR mode, `<Foo x-y-z={42}/>` now compiles to `{ "x-y-z": 42 }`, the same quoting the DOM compiler already used.

After a rebuild, all 2241 tests that ran in the main suite pass, as do the 14 unit tests. The `custom-elements` tests couldn't run because Chrome won't launch in this container (`libXss.so.1` is missing), so those are unchecked.

**SSR component props:** names are now quoted for plain attributes, attributes next to a `{...spread}`, and `bind:` props. The change is in `render_ssr/handlers/InlineComponent.ts`.

**The same bug elsewhere:** I found three related cases that also produced invalid code, in both DOM and SSR output, and fixed them with the same quoting helper:
- **Slot props:** `<slot x-y-z={n}/>`
- **`let:` directives:** `let:x-y-z={value}`
- **`bind:x-y-z={n}` in DOM mode:** the name was also used inside generated variable names, such as `updating_x-y-z`, so it is now cleaned up there too.

Output for ordinary property names is unchanged in the existing snapshot tests.

**Still not supported:** `let:x-y-z` with no value still generates invalid code. It would need a variable called `x-y-z`, which JavaScript doesn't allow, so you have to write `let:x-y-z={something}`.

I added four test samples in `test/runtime/samples`, covering props, spread, bindings and slot/`let:` names. Each runs in DOM, hydration and SSR modes. I didn't add a changelog entry.
~~~

Session completed.
