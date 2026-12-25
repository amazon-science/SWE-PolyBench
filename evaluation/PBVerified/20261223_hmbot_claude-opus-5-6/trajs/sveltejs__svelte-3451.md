# sveltejs__svelte-3451

Local evaluation result: resolved.

Submitted patch SHA-256: `a72598ecd209ae2e1b58cda4c331b7f07bacb4b59c1d4f6cd0de56ffac600c33`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | head -50; head -30 CHANGELOG.md; grep -rn "hoistable\|is_reactive_static\|FunctionDeclaration\|\.reassigned\|\.mutated\|writable" src/compiler | head -100
~~~

**Result 1**

~~~
exit code 0, 0.4s
64c56edd lint
24136291 -> v3.9.1
143125ec Merge pull request #3443 from sveltejs/gh-2569
b567eb26 Merge pull request #3435 from sveltejs/gh-1834
38001cec Merge pull request #3438 from sveltejs/gh-2355
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.9.1",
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
# Svelte changelog

## 3.9.1

* Only update style properties if necessary ([#3433](https://github.com/sveltejs/svelte/issues/3433))
* Only update if/await blocks if necessary ([#2355](https://github.com/sveltejs/svelte/issues/2355))
* Set context correctly inside await blocks ([#2443](https://github.com/sveltejs/svelte/issues/2443))
* Handle `!important` inline styles ([#1834](https://github.com/sveltejs/svelte/issues/1834))
* Make index references reactive in event handlers inside keyed each blocks ([#2569](https://github.com/sveltejs/svelte/issues/2569))

## 3.9.0

* Support `is` attribute on elements, with a warning ([#3182](https://github.com/sveltejs/svelte/issues/3182))
* Handle missing slot prop ([#3322](https://github.com/sveltejs/svelte/issues/3322))
* Don't set undefined/null input values, unless previous value exists ([#1233](https://github.com/sveltejs/svelte/issues/1233))
* Fix style attribute optimisation bailout ([#1830](https://github.com/sveltejs/svelte/issues/1830))

## 3.8.1

* Set SVG namespace for slotted elements ([#3321](https://github.com/sveltejs/svelte/issues/3321))

## 3.8.0

* Add `self` event modifier ([#3372](https://github.com/sveltejs/svelte/issues/3372))
* Generate valid code when spreading literal ([#3185](https://github.com/sveltejs/svelte/issues/3185))
* Coerce tag values to string before checking equality ([#2290](https://github.com/sveltejs/svelte/issues/2290))

## 3.7.1

* Assume `let` variables are dynamic for slots ([#3354](https://github.com/sveltejs/svelte/issues/3354))
src/compiler/interfaces.ts:128:	writable?: boolean;
src/compiler/interfaces.ts:134:	hoistable?: boolean;
src/compiler/compile/utils/scope.ts:20:				if (node.type === 'FunctionDeclaration') {
src/compiler/compile/render_dom/index.ts:77:	const writable_props = props.filter(variable => variable.writable);
src/compiler/compile/render_dom/index.ts:80:	const set = (uses_props || writable_props.length > 0 || component.slots.size > 0)
src/compiler/compile/render_dom/index.ts:84:				${writable_props.map(prop =>
src/compiler/compile/render_dom/index.ts:102:		if (!variable.writable || component.component_options.accessors) {
src/compiler/compile/render_dom/index.ts:105:					return ${x.hoistable ? x.name : 'this.$$.ctx.' + x.name};
src/compiler/compile/render_dom/index.ts:117:			if (variable.writable && !renderer.readonly.has(x.name)) {
src/compiler/compile/render_dom/index.ts:207:							if (variable && (variable.hoistable || variable.global || variable.module)) return;
src/compiler/compile/render_dom/index.ts:209:							if (single && !(variable.subscribable && variable.reassigned)) {
src/compiler/compile/render_dom/index.ts:298:		.filter(v => ((v.referenced || v.export_name) && !v.hoistable))
src/compiler/compile/render_dom/index.ts:306:		if (variable.hoistable) return false;
src/compiler/compile/render_dom/index.ts:342:			return !variable || variable.hoistable;
src/compiler/compile/render_dom/index.ts:352:			return variable && variable.reassigned;
src/compiler/compile/render_dom/index.ts:368:						return variable && (variable.writable || variable.mutated);
src/compiler/compile/render_dom/index.ts:392:			if (store && store.reassigned) {
src/compiler/compile/render_dom/index.ts:400:		if (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {
src/compiler/compile/render_dom/index.ts:402:				const writable_props = [${writable_props.map(prop => `'${prop.export_name}'`).join(', ')}];
src/compiler/compile/render_dom/index.ts:404:					if (!writable_props.includes(key) && !key.startsWith('$$')) @_console.warn(\`<${component.tag}> was created with unknown prop '\${key}'\`);
src/compiler/compile/render_dom/wrappers/Slot.ts:81:							if (variable && !variable.hoistable) dependencies.add(name);
src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts:5:		if (variable.mutated || variable.reassigned) return true; // dynamic internal state
src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts:6:		if (!variable.module && variable.writable && variable.export_name) return true; // writable props
src/compiler/compile/render_dom/wrappers/DebugTag.ts:56:					return !(looked_up_var && looked_up_var.hoistable);
src/compiler/compile/render_ssr/index.ts:33:			if (store && store.hoistable) return;
src/compiler/compile/render_ssr/index.ts:126:				if (store && store.hoistable) {
src/compiler/compile/Component.ts:99:	hoistable_nodes: Set<Node> = new Set();
src/compiler/compile/Component.ts:209:				writable: true
src/compiler/compile/Component.ts:368:				mutated: v.mutated || false,
src/compiler/compile/Component.ts:369:				reassigned: v.reassigned || false,
src/compiler/compile/Component.ts:371:				writable: v.writable || false
src/compiler/compile/Component.ts:537:			if (this.hoistable_nodes.has(node)) return false;
src/compiler/compile/Component.ts:554:			if (this.hoistable_nodes.has(node) || this.reactive_declaration_nodes.has(node)) {
src/compiler/compile/Component.ts:604:				hoistable: true,
src/compiler/compile/Component.ts:605:				writable: node.kind === 'var' || node.kind === 'let'
src/compiler/compile/Component.ts:665:				hoistable: /^Import/.test(node.type),
src/compiler/compile/Component.ts:666:				writable: node.kind === 'var' || node.kind === 'let'
src/compiler/compile/Component.ts:679:					writable: true,
src/compiler/compile/Component.ts:700:					writable: true
src/compiler/compile/Component.ts:814:		if (variable && (variable.subscribable && variable.reassigned)) {
src/compiler/compile/Component.ts:920:								if (variable.writable && variable.name !== variable.export_name) {
src/compiler/compile/Component.ts:963:			const writable = group.kind === 'var' || group.kind === 'let';
src/compiler/compile/Component.ts:974:					if (writable) code.appendLeft(id.start, '{ ');
src/compiler/compile/Component.ts:986:				const suffix = `${writable ? ` } = $$props` : ``}${insert}` + (code.original[c] === ';' ? `` : `;`);
src/compiler/compile/Component.ts:996:		// hoistable functions. TODO others?
src/compiler/compile/Component.ts:998:		const { hoistable_nodes, var_lookup, injected_reactive_declaration_vars } = this;
src/compiler/compile/Component.ts:1004:				const all_hoistable = node.declarations.every(d => {
src/compiler/compile/Component.ts:1009:					if (v.reassigned) return false;
src/compiler/compile/Component.ts:1012:					if (this.var_lookup.get(d.id.name).reassigned) return false;
src/compiler/compile/Component.ts:1018:				if (all_hoistable) {
src/compiler/compile/Component.ts:1021:						variable.hoistable = true;
src/compiler/compile/Component.ts:1024:					hoistable_nodes.add(node);
src/compiler/compile/Component.ts:1029:			if (node.type === 'ExportNamedDeclaration' && node.declaration && node.declaration.type === 'FunctionDeclaration') {
src/compiler/compile/Component.ts:1033:			if (node.type === 'FunctionDeclaration') {
src/compiler/compile/Component.ts:1041:		const is_hoistable = fn_declaration => {
src/compiler/compile/Component.ts:1050:			let hoistable = true;
src/compiler/compile/Component.ts:1057:					if (!hoistable) return this.skip();
src/compiler/compile/Component.ts:1068:							hoistable = false;
src/compiler/compile/Component.ts:1070:							hoistable = false;
src/compiler/compile/Component.ts:1075:							if (variable.hoistable) return;
src/compiler/compile/Component.ts:1081:									hoistable = false;
src/compiler/compile/Component.ts:1083:									hoistable = false;
src/compiler/compile/Component.ts:1084:								} else if (!is_hoistable(other_declaration)) {
src/compiler/compile/Component.ts:1085:									hoistable = false;
src/compiler/compile/Component.ts:1090:								hoistable = false;
src/compiler/compile/Component.ts:1108:			return hoistable;
src/compiler/compile/Component.ts:1112:			if (is_hoistable(node)) {
src/compiler/compile/Component.ts:1114:				variable.hoistable = true;
src/compiler/compile/Component.ts:1115:				hoistable_nodes.add(node);
src/compiler/compile/Component.ts:1161:								const is_writable_or_mutated = variable && (variable.writable || variable.mutated);
src/compiler/compile/Component.ts:1164:									(name[0] === '$' || is_writable_or_mutated)
src/compiler/compile/Component.ts:1245:		if (variable.hoistable) return name;
src/compiler/compile/nodes/shared/Expression.ts:380:							hoistable: true,
src/compiler/compile/nodes/shared/Expression.ts:442:							if (variable && variable.hoistable) return;
src/compiler/compile/nodes/shared/Expression.ts:453:					if (variable && variable.hoistable) return;
src/compiler/compile/nodes/shared/Expression.ts:519:	// hoistables, module declarations, and imports are non-contextual
src/compiler/compile/nodes/shared/Expression.ts:520:	if (!variable || variable.hoistable) return false;

~~~

#### 2. bash

~~~
cd /testbed; ls test test/runtime/samples | grep -i "reactive\|function\|hoist\|^test\|reassign"; ls test/js/samples | head -100; cat src/compiler/compile/Component.ts
~~~

**Result 2**

~~~
exit code 0, 0.2s
test:
test.js
test/runtime/samples:
action-function
binding-input-text-contextual-reactive
binding-this-component-reactive
binding-this-element-reactive
binding-this-element-reactive-b
default-data-function
each-block-function
event-handler-hoisted
export-function-hoisting
function-expression-inline
function-hoisting
function-in-expression
props-reactive
props-reactive-b
reactive-function
reactive-function-inline
reactive-value-coerce
reactive-value-function-hoist
reactive-value-function-hoist-b
reactive-value-mutate
reactive-value-mutate-const
reactive-values
reactive-values-deconflicted
reactive-values-exported
reactive-values-fixed
reactive-values-function-dependency
reactive-values-implicit
reactive-values-implicit-destructured
reactive-values-implicit-self-dependency
reactive-values-no-dependencies
reactive-values-non-cyclical
reactive-values-overwrite
reactive-values-second-order
reactive-values-self-dependency
reactive-values-self-dependency-b
reactive-values-subscript-assignment
store-assignment-updates-reactive
store-auto-subscribe-in-reactive-declaration
store-increment-updates-reactive
action
action-custom-event-handler
bind-online
bind-open
bind-width-height
collapses-text-around-comments
component-static
component-static-array
component-static-immutable
component-static-immutable2
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
data-attribute
debug-empty
debug-foo
debug-foo-bar-baz-things
debug-hoisted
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
event-handler-no-passive
event-modifiers
head-no-whitespace
hoisted-const
hoisted-let
if-block-no-update
if-block-simple
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
inline-style-without-updates
input-files
input-no-initial-value
input-range
input-without-blowback-guard
instrumentation-script-if-no-block
instrumentation-script-x-equals-x
instrumentation-template-if-no-block
instrumentation-template-x-equals-x
legacy-input-type
media-bindings
non-imported-component
non-mutable-reference
reactive-values-non-topologically-ordered
reactive-values-non-writable-dependencies
select-dynamic-value
setup-method
ssr-no-oncreate-etc
ssr-preserve-comments
svg-title
title
transition-local
transition-repeated-outro
unreferenced-state-not-invalidated
use-elements-as-anchors
window-binding-scroll
import MagicString, { Bundle } from 'magic-string';
// @ts-ignore
import { walk, childKeys } from 'estree-walker';
import { getLocator } from 'locate-character';
import Stats from '../Stats';
import { globals, reserved } from '../utils/names';
import { namespaces, valid_namespaces } from '../utils/namespaces';
import create_module from './create_module';
import { create_scopes, extract_names, Scope, extract_identifiers } from './utils/scope';
import Stylesheet from './css/Stylesheet';
import { test } from '../config';
import Fragment from './nodes/Fragment';
import internal_exports from './internal_exports';
import { Node, Ast, CompileOptions, Var, Warning } from '../interfaces';
import error from '../utils/error';
import get_code_frame from '../utils/get_code_frame';
import flatten_reference from './utils/flatten_reference';
import is_reference from 'is-reference';
import TemplateScope from './nodes/shared/TemplateScope';
import fuzzymatch from '../utils/fuzzymatch';
import { remove_indentation, add_indentation } from '../utils/indentation';
import get_object from './utils/get_object';
import unwrap_parens from './utils/unwrap_parens';
import Slot from './nodes/Slot';
import { Node as ESTreeNode } from 'estree';
import add_to_set from './utils/add_to_set';

interface ComponentOptions {
	namespace?: string;
	tag?: string;
	immutable?: boolean;
	accessors?: boolean;
	preserveWhitespace?: boolean;
}

// We need to tell estree-walker that it should always
// look for an `else` block, otherwise it might get
// the wrong idea about the shape of each/if blocks
childKeys.EachBlock = childKeys.IfBlock = ['children', 'else'];
childKeys.Attribute = ['value'];
childKeys.ExportNamedDeclaration = ['declaration', 'specifiers'];

function remove_node(code: MagicString, start: number, end: number, body: Node, node: Node) {
	const i = body.indexOf(node);
	if (i === -1) throw new Error('node not in list');

	let a;
	let b;

	if (body.length === 1) {
		// remove everything, leave {}
		a = start;
		b = end;
	} else if (i === 0) {
		// remove everything before second node, including comments
		a = start;
		while (/\s/.test(code.original[a])) a += 1;

		b = body[i].end;
		while (/[\s,]/.test(code.original[b])) b += 1;
	} else {
		// remove the end of the previous node to the end of this one
		a = body[i - 1].end;
		b = node.end;
	}

	code.remove(a, b);
	return;
}

export default class Component {
	stats: Stats;
	warnings: Warning[];
	ignores: Set<string>;
	ignore_stack: Array<Set<string>> = [];

	ast: Ast;
	source: string;
	code: MagicString;
	name: string;
	compile_options: CompileOptions;
	fragment: Fragment;
	module_scope: Scope;
	instance_scope: Scope;
	instance_scope_map: WeakMap<Node, Scope>;

	component_options: ComponentOptions;
	namespace: string;
	tag: string;
	accessors: boolean;

	vars: Var[] = [];
	var_lookup: Map<string, Var> = new Map();

	imports: Node[] = [];
	module_javascript: string;
	javascript: string;

	hoistable_nodes: Set<Node> = new Set();
	node_for_declaration: Map<string, Node> = new Map();
	partly_hoisted: string[] = [];
	fully_hoisted: string[] = [];
	reactive_declarations: Array<{ assignees: Set<string>; dependencies: Set<string>; node: Node; declaration: Node }> = [];
	reactive_declaration_nodes: Set<Node> = new Set();
	has_reactive_assignments = false;
	injected_reactive_declaration_vars: Set<string> = new Set();
	helpers: Map<string, string> = new Map();
	globals: Map<string, string> = new Map();

	ind
...[23824 characters omitted]...
tion') {
				top_level_function_declarations.set(node.id.name, node);
			}
		});

		const checked = new Set();
		const walking = new Set();

		const is_hoistable = fn_declaration => {
			if (fn_declaration.type === 'ExportNamedDeclaration') {
				fn_declaration = fn_declaration.declaration;
			}

			const instance_scope = this.instance_scope;
			let scope = this.instance_scope;
			const map = this.instance_scope_map;

			let hoistable = true;

			// handle cycles
			walking.add(fn_declaration);

			walk(fn_declaration, {
				enter(node, parent) {
					if (!hoistable) return this.skip();

					if (map.has(node)) {
						scope = map.get(node);
					}

					if (is_reference(node as ESTreeNode, parent as ESTreeNode)) {
						const { name } = flatten_reference(node);
						const owner = scope.find_owner(name);

						if (injected_reactive_declaration_vars.has(name)) {
							hoistable = false;
						} else if (name[0] === '$' && !owner) {
							hoistable = false;
						} else if (owner === instance_scope) {
							if (name === fn_declaration.id.name) return;

							const variable = var_lookup.get(name);
							if (variable.hoistable) return;

							if (top_level_function_declarations.has(name)) {
								const other_declaration = top_level_function_declarations.get(name);

								if (walking.has(other_declaration)) {
									hoistable = false;
								} else if (other_declaration.type === 'ExportNamedDeclaration' && walking.has(other_declaration.declaration)) {
									hoistable = false;
								} else if (!is_hoistable(other_declaration)) {
									hoistable = false;
								}
							}

							else {
								hoistable = false;
							}
						}

						this.skip();
					}
				},

				leave(node) {
					if (map.has(node)) {
						scope = scope.parent;
					}
				}
			});

			checked.add(fn_declaration);
			walking.delete(fn_declaration);

			return hoistable;
		};

		for (const [name, node] of top_level_function_declarations) {
			if (is_hoistable(node)) {
				const variable = this.var_lookup.get(name);
				variable.hoistable = true;
				hoistable_nodes.add(node);

				remove_indentation(this.code, node);

				this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
			}
		}
	}

	extract_reactive_declarations() {
		const component = this;

		const unsorted_reactive_declarations = [];

		this.ast.instance.content.body.forEach(node => {
			if (node.type === 'LabeledStatement' && node.label.name === '$') {
				this.reactive_declaration_nodes.add(node);

				const assignees = new Set();
				const assignee_nodes = new Set();
				const dependencies = new Set();

				let scope = this.instance_scope;
				const map = this.instance_scope_map;

				walk(node.body, {
					enter(node, parent) {
						if (map.has(node)) {
							scope = map.get(node);
						}

						if (node.type === 'AssignmentExpression') {
							extract_identifiers(get_object(node.left)).forEach(node => {
								assignee_nodes.add(node);
								assignees.add(node.name);
							});
						} else if (node.type === 'UpdateExpression') {
							const identifier = get_object(node.argument);
							assignees.add(identifier.name);
						} else if (is_reference(node as ESTreeNode, parent as ESTreeNode)) {
							const identifier = get_object(node);
							if (!assignee_nodes.has(identifier)) {
								const { name } = identifier;
								const owner = scope.find_owner(name);
								const variable = component.var_lookup.get(name);
								if (variable) variable.is_reactive_dependency = true;
								const is_writable_or_mutated = variable && (variable.writable || variable.mutated);
								if (
									(!owner || owner === component.instance_scope) &&
									(name[0] === '$' || is_writable_or_mutated)
								) {
									dependencies.add(name);
								}
							}

							this.skip();
						}
					},

					leave(node) {
						if (map.has(node)) {
							scope = scope.parent;
						}
					}
				});

				add_indentation(this.code, node.body, 2);

				const expression = node.body.expression && unwrap_parens(node.body.expression);
				const declaration = expression && expression.left;

				unsorted_reactive_declarations.push({ assignees, dependencies, node, declaration });
			}
		});

		const lookup = new Map();
		let seen;

		unsorted_reactive_declarations.forEach(declaration => {
			declaration.assignees.forEach(name => {
				if (!lookup.has(name)) {
					lookup.set(name, []);
				}

				// TODO warn or error if a name is assigned to in
				// multiple reactive declarations?
				lookup.get(name).push(declaration);
			});
		});

		const add_declaration = declaration => {
			if (seen.has(declaration)) {
				this.error(declaration.node, {
					code: 'cyclical-reactive-declaration',
					message: 'Cyclical dependency detected'
				});
			}

			if (this.reactive_declarations.indexOf(declaration) !== -1) {
				return;
			}

			seen.add(declaration);

			declaration.dependencies.forEach(name => {
				if (declaration.assignees.has(name)) return;
				const earlier_declarations = lookup.get(name);
				if (earlier_declarations) earlier_declarations.forEach(declaration => {
					add_declaration(declaration);
				});
			});

			this.reactive_declarations.push(declaration);
		};

		unsorted_reactive_declarations.forEach(declaration => {
			seen = new Set();
			add_declaration(declaration);
		});
	}

	qualify(name) {
		if (name === `$$props`) return `ctx.$$props`;

		const variable = this.var_lookup.get(name);

		if (!variable) return name;

		this.add_reference(name); // TODO we can probably remove most other occurrences of this

		if (variable.hoistable) return name;

		return `ctx.${name}`;
	}

	warn_if_undefined(name: string, node, template_scope: TemplateScope) {
		if (name[0] === '$') {
			if (name === '$' || name[1] === '$' && name !== '$$props') {
				this.error(node, {
					code: 'illegal-global',
					message: `${name} is an illegal variable name`
				});
			}

			this.has_reactive_assignments = true; // TODO does this belong here?

			if (name === '$$props') return;

			name = name.slice(1);
		}

		if (this.var_lookup.has(name) && !this.var_lookup.get(name).global) return;
		if (template_scope && template_scope.names.has(name)) return;
		if (globals.has(name)) return;

		let message = `'${name}' is not defined`;
		if (!this.ast.instance) message += `. Consider adding a <script> block with 'export let ${name}' to declare a prop`;

		this.warn(node, {
			code: 'missing-declaration',
			message
		});
	}

	push_ignores(ignores) {
		this.ignores = new Set(this.ignores || []);
		add_to_set(this.ignores, ignores);
		this.ignore_stack.push(this.ignores);
	}

	pop_ignores() {
		this.ignore_stack.pop();
		this.ignores = this.ignore_stack[this.ignore_stack.length - 1];
	}
}

function process_component_options(component: Component, nodes) {
	const component_options: ComponentOptions = {
		immutable: component.compile_options.immutable || false,
		accessors: 'accessors' in component.compile_options
			? component.compile_options.accessors
			: !!component.compile_options.customElement,
		preserveWhitespace: !!component.compile_options.preserveWhitespace
	};

	const node = nodes.find(node => node.name === 'svelte:options');

	function get_value(attribute, code, message) {
		const { value } = attribute;
		const chunk = value[0];

		if (!chunk) return true;

		if (value.length > 1) {
			component.error(attribute, { code, message });
		}

		if (chunk.type === 'Text') return chunk.data;

		if (chunk.expression.type !== 'Literal') {
			component.error(attribute, { code, message });
		}

		return chunk.expression.value;
	}

	if (node) {
		node.attributes.forEach(attribute => {
			if (attribute.type === 'Attribute') {
				const { name } = attribute;

				switch (name) {
					case 'tag': {
						const code = 'invalid-tag-attribute';
						const message = `'tag' must be a string literal`;
						const tag = get_value(attribute, code, message);

						if (typeof tag !== 'string' && tag !== null) component.error(attribute, { code, message });

						if (tag && !/^[a-zA-Z][a-zA-Z0-9]*-[a-zA-Z0-9-]+$/.test(tag)) {
							component.error(attribute, {
								code: `invalid-tag-property`,
								message: `tag name must be two or more words joined by the '-' character`
							});
						}

						component_options.tag = tag;
						break;
					}

					case 'namespace': {
						const code = 'invalid-namespace-attribute';
						const message = `The 'namespace' attribute must be a string literal representing a valid namespace`;
						const ns = get_value(attribute, code, message);

						if (typeof ns !== 'string') component.error(attribute, { code, message });

						if (valid_namespaces.indexOf(ns) === -1) {
							const match = fuzzymatch(ns, valid_namespaces);
							if (match) {
								component.error(attribute, {
									code: `invalid-namespace-property`,
									message: `Invalid namespace '${ns}' (did you mean '${match}'?)`
								});
							} else {
								component.error(attribute, {
									code: `invalid-namespace-property`,
									message: `Invalid namespace '${ns}'`
								});
							}
						}

						component_options.namespace = ns;
						break;
					}

					case 'accessors':
					case 'immutable':
					case 'preserveWhitespace':
					{
						const code = `invalid-${name}-value`;
						const message = `${name} attribute must be true or false`;
						const value = get_value(attribute, code, message);

						if (typeof value !== 'boolean') component.error(attribute, { code, message });

						component_options[name] = value;
						break;
					}

					default:
						component.error(attribute, {
							code: `invalid-options-attribute`,
							message: `<svelte:options> unknown attribute`
						});
				}
			}

			else {
				component.error(attribute, {
					code: `invalid-options-attribute`,
					message: `<svelte:options> can only have static 'tag', 'namespace', 'accessors', 'immutable' and 'preserveWhitespace' attributes`
				});
			}
		});
	}

	return component_options;
}

~~~

#### 3. bash

~~~
cd /testbed; sed -n 340,385p src/compiler/compile/Component.ts; sed -n 565,860p src/compiler/compile/Component.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
				});
			});

			add_string(final_chunk);

			css = compile_options.customElement ?
				{ code: null, map: null } :
				this.stylesheet.render(compile_options.cssOutputFilename, true);

			js = {
				code: compiled.toString(),
				map: compiled.generateMap({
					includeContent: true,
					file: compile_options.outputFilename,
				})
			};
		}

		return {
			js,
			css,
			ast: this.ast,
			warnings: this.warnings,
			vars: this.vars.filter(v => !v.global && !v.internal).map(v => ({
				name: v.name,
				export_name: v.export_name || null,
				injected: v.injected || false,
				module: v.module || false,
				mutated: v.mutated || false,
				reassigned: v.reassigned || false,
				referenced: v.referenced || false,
				writable: v.writable || false
			})),
			stats: this.stats.render()
		};
	}

	get_unique_name(name: string) {
		if (test) name = `${name}$`;
		let alias = name;
		for (
			let i = 1;
			reserved.has(alias) ||
			this.var_lookup.has(alias) ||
			this.used_names.has(alias) ||
			this.globally_used_names.has(alias);
		while (/\s/.test(this.source[b - 1])) b -= 1;

		if (a < b) result += `[✂${a}-${b}✂]`;

		return result || null;
	}

	walk_module_js() {
		const component = this;
		const script = this.ast.module;
		if (!script) return;

		walk(script.content, {
			enter(node) {
				if (node.type === 'LabeledStatement' && node.label.name === '$') {
					component.warn(node, {
						code: 'module-script-reactive-declaration',
						message: '$: has no effect in a module script'
					});
				}
			}
		});

		this.add_sourcemap_locations(script.content);

		const { scope, globals } = create_scopes(script.content);
		this.module_scope = scope;

		scope.declarations.forEach((node, name) => {
			if (name[0] === '$') {
				this.error(node, {
					code: 'illegal-declaration',
					message: `The $ prefix is reserved, and cannot be used for variable and import names`
				});
			}

			this.add_var({
				name,
				module: true,
				hoistable: true,
				writable: node.kind === 'var' || node.kind === 'let'
			});
		});

		globals.forEach((node, name) => {
			if (name[0] === '$') {
				this.error(node, {
					code: 'illegal-subscription',
					message: `Cannot reference store value inside <script context="module">`
				});
			} else {
				this.add_var({
					name,
					global: true
				});
			}
		});

		this.extract_imports(script.content);
		this.extract_exports(script.content);
		remove_indentation(this.code, script.content);
		this.module_javascript = this.extract_javascript(script);
	}

	walk_instance_js_pre_template() {
		const script = this.ast.instance;
		if (!script) return;

		this.add_sourcemap_locations(script.content);

		// inject vars for reactive declarations
		script.content.body.forEach(node => {
			if (node.type !== 'LabeledStatement') return;
			if (node.body.type !== 'ExpressionStatement') return;

			const expression = unwrap_parens(node.body.expression);
			if (expression.type !== 'AssignmentExpression') return;

			extract_names(expression.left).forEach(name => {
				if (!this.var_lookup.has(name) && name[0] !== '$') {
					this.injected_reactive_declaration_vars.add(name);
				}
			});
		});

		const { scope: instance_scope, map, globals } = create_scopes(script.content);
		this.instance_scope = instance_scope;
		this.instance_scope_map = map;

		instance_scope.declarations.forEach((node, name) => {
			if (name[0] === '$') {
				this.error(node, {
					code: 'illegal-declaration',
					message: `The $ prefix is reserved, and cannot be used for variable and import names`
				});
			}

			this.add_var({
				name,
				initialised: instance_scope.initialised_declarations.has(name),
				hoistable: /^Import/.test(node.type),
				writable: node.kind === 'var' || node.kind === 'let'
			});

			this.node_for_declaration.set(name, node);
		});

		globals.forEach((node, name) => {
			if (this.var_lookup.has(name)) return;

			if (this.injected_reactive_declaration_vars.has(name)) {
				this.add_var({
					name,
					injected: true,
					writable: true,
					reassigned: true,
					initialised: true
				});
			} else if (name === '$$props') {
				this.add_var({
					name,
					injected: true
				});
			} else if (name[0] === '$') {
				if (name === '$' || name[1] === '$') {
					this.error(node, {
						code: 'illegal-global',
						message: `${name} is an illegal variable name`
					});
				}

				this.add_var({
					name,
					injected: true,
					mutated: true,
					writable: true
				});

				this.add_reference(name.slice(1));

				const variable = this.var_lookup.get(name.slice(1));
				if (variable) variable.subscribable = true;
			} else {
				this.add_var({
					name,
					global: true
				});
			}
		});

		this.extract_imports(script.content);
		this.extract_exports(script.content);
		this.track_mutations();
	}

	walk_instance_js_post_template() {
		const script = this.ast.instance;
		if (!script) return;

		this.hoist_instance_declarations();
		this.extract_reactive_declarations();
		this.extract_reactive_store_references();
		this.javascript = this.extract_javascript(script);
	}

	// TODO merge this with other walks that are independent
	track_mutations() {
		const component = this;
		const { instance_scope, instance_scope_map: map } = this;

		let scope = instance_scope;

		walk(this.ast.instance.content, {
			enter(node) {
				if (map.has(node)) {
					scope = map.get(node);
				}

				let names;
				let deep = false;

				if (node.type === 'AssignmentExpression') {
					deep = node.left.type === 'MemberExpression';

					names = deep
						? [get_object(node.left).name]
						: extract_names(node.left);
				} else if (node.type === 'UpdateExpression') {
					names = [get_object(node.argument).name];
				}

				if (names) {
					names.forEach(name => {
						if (scope.find_owner(name) === instance_scope) {
							const variable = component.var_lookup.get(name);
							variable[deep ? 'mutated' : 'reassigned'] = true;
						}
					});
				}
			},

			leave(node) {
				if (map.has(node)) {
					scope = scope.parent;
				}
			}
		});
	}

	extract_reactive_store_references() {
		// TODO this pattern happens a lot... can we abstract it
		// (or better still, do fewer AST walks)?
		const component = this;
		let { instance_scope: scope, instance_scope_map: map } = this;

		walk(this.ast.instance.content, {
			enter(node, parent) {
				if (map.has(node)) {
					scope = map.get(node);
				}

				if (node.type === 'LabeledStatement' && node.label.name === '$' && parent.type !== 'Program') {
					component.warn(node, {
						code: 'non-top-level-reactive-declaration',
						message: '$: has no effect outside of the top-level'
					});
				}

				if (is_reference(node as ESTreeNode, parent as ESTreeNode)) {
					const object = get_object(node);
					const { name } = object;

					if (name[0] === '$' && !scope.has(name)) {
						component.warn_if_undefined(name, object, null);
					}
				}
			},

			leave(node) {
				if (map.has(node)) {
					scope = scope.parent;
				}
			}
		});
	}

	invalidate(name, value?) {
		const variable = this.var_lookup.get(name);

		if (variable && (variable.subscribable && variable.reassigned)) {
			return `$$subscribe_${name}(), $$invalidate('${name}', ${value || name})`;
		}

		if (name[0] === '$' && name[1] !== '$') {
			return `${name.slice(1)}.set(${name})`;
		}

		if (variable && !variable.referenced && !variable.is_reactive_dependency && !variable.export_name && !name.startsWith('$$')) {
			return value || name;
		}

		if (value) {
			return `$$invalidate('${name}', ${value})`;
		}

		// if this is a reactive declaration, invalidate dependencies recursively
		const deps = new Set([name]);

		deps.forEach(name => {
			const reactive_declarations = this.reactive_declarations.filter(x => x.assignees.has(name));
			reactive_declarations.forEach(declaration => {
				declaration.dependencies.forEach(name => {
					deps.add(name);
				});
			});
		});

		return Array.from(deps).map(n => `$$invalidate('${n}', ${n})`).join(', ');
	}

	rewrite_props(get_insert: (variable: Var) => string) {
		const component = this;
		const { code, instance_scope, instance_scope_map: map } = this;
		let scope = instance_scope;

		const coalesced_declarations = [];
		let current_group;

		walk(this.ast.instance.content, {
			enter(node, parent) {
				if (/Function/.test(node.type)) {
					current_group = null;
					return this.skip();
				}

				if (map.has(node)) {

~~~

#### 4. bash

~~~
cd /testbed; sed -n 860,1040p src/compiler/compile/Component.ts; cat src/compiler/compile/utils/scope.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
				if (map.has(node)) {
					scope = map.get(node);
				}

				if (node.type === 'VariableDeclaration') {
					if (node.kind === 'var' || scope === instance_scope) {
						node.declarations.forEach((declarator, i) => {
							const next = node.declarations[i + 1];

							if (declarator.id.type !== 'Identifier') {
								const inserts = [];

								extract_names(declarator.id).forEach(name => {
									const variable = component.var_lookup.get(name);

									if (variable.export_name) {
										component.error(declarator, {
											code: 'destructured-prop',
											message: `Cannot declare props in destructured declaration`
										});
									}

									if (variable.subscribable) {
										inserts.push(get_insert(variable));
									}
								});

								if (inserts.length > 0) {
									if (next) {
										code.overwrite(declarator.end, next.start, `; ${inserts.join('; ')}; ${node.kind} `);
									} else {
										code.appendLeft(declarator.end, `; ${inserts.join('; ')}`);
									}
								}

								return;
							}

							const { name } = declarator.id;
							const variable = component.var_lookup.get(name);

							if (variable.export_name) {
								if (current_group && current_group.kind !== node.kind) {
									current_group = null;
								}

								const insert = variable.subscribable
									? get_insert(variable)
									: null;

								if (!current_group || (current_group.insert && insert)) {
									current_group = { kind: node.kind, declarators: [declarator], insert };
									coalesced_declarations.push(current_group);
								} else if (insert) {
									current_group.insert = insert;
									current_group.declarators.push(declarator);
								} else {
									current_group.declarators.push(declarator);
								}

								if (variable.writable && variable.name !== variable.export_name) {
									code.prependRight(declarator.id.start, `${variable.export_name}: `);
								}

								if (next) {
									const next_variable = component.var_lookup.get(next.id.name);
									const new_declaration = !next_variable.export_name
										|| (current_group.insert && next_variable.subscribable);

									if (new_declaration) {
										code.overwrite(declarator.end, next.start, ` ${node.kind} `);
									}
								}
							} else {
								current_group = null;

								if (variable.subscribable) {
									const insert = get_insert(variable);

									if (next) {
										code.overwrite(declarator.end, next.start, `; ${insert}; ${node.kind} `);
									} else {
										code.appendLeft(declarator.end, `; ${insert}`);
									}
								}
							}
						});
					}
				} else {
					if (node.type !== 'ExportNamedDeclaration') {
						if (!parent || parent.type === 'Program') current_group = null;
					}
				}
			},

			leave(node) {
				if (map.has(node)) {
					scope = scope.parent;
				}
			}
		});

		coalesced_declarations.forEach(group => {
			const writable = group.kind === 'var' || group.kind === 'let';

			let c = 0;
			let combining = false;

			group.declarators.forEach(declarator => {
				const { id } = declarator;

				if (combining) {
					code.overwrite(c, id.start, ', ');
				} else {
					if (writable) code.appendLeft(id.start, '{ ');
					combining = true;
				}

				c = declarator.end;
			});

			if (combining) {
				const insert = group.insert
					? `; ${group.insert}`
					: '';

				const suffix = `${writable ? ` } = $$props` : ``}${insert}` + (code.original[c] === ';' ? `` : `;`);
				code.appendLeft(c, suffix);
			}
		});
	}

	hoist_instance_declarations() {
		// we can safely hoist variable declarations that are
		// initialised to literals, and functions that don't
		// reference instance variables other than other
		// hoistable functions. TODO others?

		const { hoistable_nodes, var_lookup, injected_reactive_declaration_vars } = this;

		const top_level_function_declarations = new Map();

		this.ast.instance.content.body.forEach(node => {
			if (node.type === 'VariableDeclaration') {
				const all_hoistable = node.declarations.every(d => {
					if (!d.init) return false;
					if (d.init.type !== 'Literal') return false;

					const v = this.var_lookup.get(d.id.name);
					if (v.reassigned) return false;
					if (v.export_name) return false;

					if (this.var_lookup.get(d.id.name).reassigned) return false;
					if (this.vars.find(variable => variable.name === d.id.name && variable.module)) return false;

					return true;
				});

				if (all_hoistable) {
					node.declarations.forEach(d => {
						const variable = this.var_lookup.get(d.id.name);
						variable.hoistable = true;
					});

					hoistable_nodes.add(node);
					this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
				}
			}

			if (node.type === 'ExportNamedDeclaration' && node.declaration && node.declaration.type === 'FunctionDeclaration') {
				top_level_function_declarations.set(node.declaration.id.name, node);
			}

			if (node.type === 'FunctionDeclaration') {
				top_level_function_declarations.set(node.id.name, node);
			}
		});

		const checked = new Set();
		const walking = new Set();

import { walk } from 'estree-walker';
import is_reference from 'is-reference';
import { Node } from '../../interfaces';
import { Node as ESTreeNode } from 'estree';
import get_object from './get_object';

export function create_scopes(expression: Node) {
	const map = new WeakMap();

	const globals: Map<string, Node> = new Map();
	let scope = new Scope(null, false);

	walk(expression, {
		enter(node, parent) {
			if (node.type === 'ImportDeclaration') {
				node.specifiers.forEach(specifier => {
					scope.declarations.set(specifier.local.name, specifier);
				});
			} else if (/Function/.test(node.type)) {
				if (node.type === 'FunctionDeclaration') {
					scope.declarations.set(node.id.name, node);
					scope = new Scope(scope, false);
					map.set(node, scope);
				} else {
					scope = new Scope(scope, false);
					map.set(node, scope);
					if (node.id) scope.declarations.set(node.id.name, node);
				}

				node.params.forEach((param) => {
					extract_names(param).forEach(name => {
						scope.declarations.set(name, node);
					});
				});
			} else if (/For(?:In|Of)?Statement/.test(node.type)) {
				scope = new Scope(scope, true);
				map.set(node, scope);
			} else if (node.type === 'BlockStatement') {
				scope = new Scope(scope, true);
				map.set(node, scope);
			} else if (/(Class|Variable)Declaration/.test(node.type)) {
				scope.add_declaration(node);
			} else if (node.type === 'CatchClause') {
				scope = new Scope(scope, true);
				map.set(node, scope);

				extract_names(node.param).forEach(name => {
					scope.declarations.set(name, node.param);
				});
			} else if (node.type === 'Identifier' && is_reference(node as ESTreeNode, parent as ESTreeNode)) {
				if (!scope.has(node.name) && !globals.has(node.name)) {
					globals.set(node.name, node);
				}
			}
		},

		leave(node: Node) {
			if (map.has(node)) {
				scope = scope.parent;
			}
		}
	});

	scope.declarations.forEach((_node, name) => {
		globals.delete(name);
	});

	return { map, scope, globals };
}

export class Scope {
	parent: Scope;
	block: boolean;

	declarations: Map<string, Node> = new Map();
	initialised_declarations: Set<string> = new Set();

	constructor(parent: Scope, block: boolean) {
		this.parent = parent;
		this.block = block;
	}

	add_declaration(node: Node) {
		if (node.kind === 'var' && this.block && this.parent) {
			this.parent.add_declaration(node);
		} else if (node.type === 'VariableDeclaration') {
			node.declarations.forEach((declarator: Node) => {
				extract_names(declarator.id).forEach(name => {
					this.declarations.set(name, node);
					if (declarator.init) this.initialised_declarations.add(name);
				});
			});
		} else {
			this.declarations.set(node.id.name, node);
		}
	}

	find_owner(name: string): Scope {
		if (this.declarations.has(name)) return this;
		return this.parent && this.parent.find_owner(name);
	}

	has(name: string): boolean {
		return (
			this.declarations.has(name) || (this.parent && this.parent.has(name))
		);
	}
}

export function extract_names(param: Node) {
	return extract_identifiers(param).map(node => node.name);
}

export function extract_identifiers(param: Node) {
	const nodes: Node[] = [];
	extractors[param.type] && extractors[param.type](nodes, param);
	return nodes;
}

const extractors = {
	Identifier(nodes: Node[], param: Node) {
		nodes.push(param);
	},

	MemberExpression(nodes: Node[], param: Node) {
		nodes.push(get_object(param));
	},

	ObjectPattern(nodes: Node[], param: Node) {
		param.properties.forEach((prop: Node) => {
			if (prop.type === 'RestElement') {
				nodes.push(prop.argument);
			} else {
				extractors[prop.value.type](nodes, prop.value);
			}
		});
	},

	ArrayPattern(nodes: Node[], param: Node) {
		param.elements.forEach((element: Node) => {
			if (element) extractors[element.type](nodes, element);
		});
	},

	RestElement(nodes: Node[], param: Node) {
		extractors[param.argument.type](nodes, param.argument);
	},

	AssignmentPattern(nodes: Node[], param: Node) {
		extractors[param.left.type](nodes, param.left);
	}
};

~~~

#### 5. bash

~~~
cd /testbed; sed -n 65,480p src/compiler/compile/render_dom/index.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s

	// TODO injecting CSS this way is kinda dirty. Maybe it should be an
	// explicit opt-in, or something?
	const should_add_css = (
		!options.customElement &&
		component.stylesheet.has_styles &&
		options.css !== false
	);

	const uses_props = component.var_lookup.has('$$props');
	const $$props = uses_props ? `$$new_props` : `$$props`;
	const props = component.vars.filter(variable => !variable.module && variable.export_name);
	const writable_props = props.filter(variable => variable.writable);

	/* eslint-disable @typescript-eslint/indent,indent */
	const set = (uses_props || writable_props.length > 0 || component.slots.size > 0)
		? deindent`
			${$$props} => {
				${uses_props && component.invalidate('$$props', `$$props = @assign(@assign({}, $$props), $$new_props)`)}
				${writable_props.map(prop =>
					`if ('${prop.export_name}' in ${$$props}) ${component.invalidate(prop.name, `${prop.name} = ${$$props}.${prop.export_name}`)};`
				)}
				${component.slots.size > 0 &&
				`if ('$$scope' in ${$$props}) ${component.invalidate('$$scope', `$$scope = ${$$props}.$$scope`)};`}
			}
		`
		: null;
	/* eslint-enable @typescript-eslint/indent,indent */

	const body = [];

	const not_equal = component.component_options.immutable ? `@not_equal` : `@safe_not_equal`;
	let dev_props_check;

	props.forEach(x => {
		const variable = component.var_lookup.get(x.name);

		if (!variable.writable || component.component_options.accessors) {
			body.push(deindent`
				get ${x.export_name}() {
					return ${x.hoistable ? x.name : 'this.$$.ctx.' + x.name};
				}
			`);
		} else if (component.compile_options.dev) {
			body.push(deindent`
				get ${x.export_name}() {
					throw new @_Error("<${component.tag}>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
				}
			`);
		}

		if (component.component_options.accessors) {
			if (variable.writable && !renderer.readonly.has(x.name)) {
				body.push(deindent`
					set ${x.export_name}(${x.name}) {
						this.$set({ ${x.name === x.export_name ? x.name : `${x.export_name}: ${x.name}`} });
						@flush();
					}
				`);
			} else if (component.compile_options.dev) {
				body.push(deindent`
					set ${x.export_name}(value) {
						throw new @_Error("<${component.tag}>: Cannot set read-only property '${x.export_name}'");
					}
				`);
			}
		} else if (component.compile_options.dev) {
			body.push(deindent`
				set ${x.export_name}(value) {
					throw new @_Error("<${component.tag}>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
				}
			`);
		}
	});

	if (component.compile_options.dev) {
		// checking that expected ones were passed
		const expected = props.filter(prop => !prop.initialised);

		if (expected.length) {
			dev_props_check = deindent`
				const { ctx } = this.$$;
				const props = ${options.customElement ? `this.attributes` : `options.props || {}`};
				${expected.map(prop => deindent`
				if (ctx.${prop.name} === undefined && !('${prop.export_name}' in props)) {
					@_console.warn("<${component.tag}> was created without expected prop '${prop.export_name}'");
				}`)}
			`;
		}
	}

	// instrument assignments
	if (component.ast.instance) {
		let scope = component.instance_scope;
		const map = component.instance_scope_map;

		let pending_assignments = new Set();

		walk(component.ast.instance.content, {
			enter: (node) => {
				if (map.has(node)) {
					scope = map.get(node);
				}
			},

			leave(node, parent) {
				if (map.has(node)) {
					scope = scope.parent;
				}

				if (node.type === 'AssignmentExpression' || node.type === 'UpdateExpression') {
					const assignee = node.type === 'AssignmentExpression' ? node.left : node.argument;
					let names = [];

					if (assignee.type === 'MemberExpression') {
						const left_object_name = get_object(assignee).name;
						left_object_name && (names = [left_object_name]);
					} else {
						names = extract_names(assignee);
					}

					if (node.operator === '=' && nodes_match(node.left, node.right)) {
						const dirty = names.filter(name => {
							return name[0] === '$' || scope.find_owner(name) === component.instance_scope;
						});

						if (dirty.length) component.has_reactive_assignments = true;

						code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
					} else {
						const single = (
							node.type === 'AssignmentExpression' &&
							assignee.type === 'Identifier' &&
							parent.type === 'ExpressionStatement' &&
							assignee.name[0] !== '$'
						);

						names.forEach(name => {
							const owner = scope.find_owner(name);
							if (owner && owner !== component.instance_scope) return;

							const variable = component.var_lookup.get(name);
							if (variable && (variable.hoistable || variable.global || variable.module)) return;

							if (single && !(variable.subscribable && variable.reassigned)) {
								if (variable.referenced || variable.is_reactive_dependency || variable.export_name) {
									code.prependRight(node.start, `$$invalidate('${name}', `);
									code.appendLeft(node.end, `)`);
								}
							} else {
								pending_assignments.add(name);
							}

							component.has_reactive_assignments = true;
						});
					}
				}

				if (pending_assignments.size > 0) {
					if (node.type === 'ArrowFunctionExpression') {
						const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');
						pending_assignments = new Set();

						code.prependRight(node.body.start, `{ const $$result = `);
						code.appendLeft(node.body.end, `; ${insert}; return $$result; }`);

						pending_assignments = new Set();
					}

					else if (/Statement/.test(node.type)) {
						const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');

						if (/^(Break|Continue|Return)Statement/.test(node.type)) {
							if (node.argument) {
								code.overwrite(node.start, node.argument.start, `var $$result = `);
								code.appendLeft(node.argument.end, `; ${insert}; return $$result`);
							} else {
								code.prependRight(node.start, `${insert}; `);
							}
						} else if (parent && /(If|For(In|Of)?|While)Statement/.test(parent.type) && node.type !== 'BlockStatement') {
							code.prependRight(node.start, '{ ');
							code.appendLeft(node.end, `${code.original[node.end - 1] === ';' ? '' : ';'} ${insert}; }`);
						} else {
							code.appendLeft(node.end, `${code.original[node.end - 1] === ';' ? '' : ';'} ${insert};`);
						}

						pending_assignments = new Set();
					}
				}
			}
		});

		if (pending_assignments.size > 0) {
			throw new Error(`TODO this should not happen!`);
		}

		component.rewrite_props(({ name, reassigned }) => {
			const value = `$${name}`;

			const callback = `$value => { ${value} = $$value; $$invalidate('${value}', ${value}) }`;

			if (reassigned) {
				return `$$subscribe_${name}()`;
			}

			const component_subscribe = component.helper('component_subscribe');

			let insert = `${component_subscribe}($$self, ${name}, $${callback})`;
			if (component.compile_options.dev) {
				const validate_store = component.helper('validate_store');
				insert = `${validate_store}(${name}, '${name}'); ${insert}`;
			}

			return insert;
		});
	}

	const args = ['$$self'];
	if (props.length > 0 || component.has_reactive_assignments || component.slots.size > 0) {
		args.push('$$props', '$$invalidate');
	}

	builder.add_block(deindent`
		function create_fragment(ctx) {
			${block.get_contents()}
		}

		${component.module_javascript}

		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}
	`);

	const filtered_declarations = component.vars
		.filter(v => ((v.referenced || v.export_name) && !v.hoistable))
		.map(v => v.name);

	if (uses_props) filtered_declarations.push(`$$props: $$props = ${component.helper('exclude_internal_props')}($$props)`);

	const filtered_props = props.filter(prop => {
		const variable = component.var_lookup.get(prop.name);

		if (variable.hoistable) return false;
		if (prop.name[0] === '$') return false;
		return true;
	});

	const reactive_stores = component.vars.filter(variable => variable.name[0] === '$' && variable.name[1] !== '$');

	if (component.slots.size > 0) {
		filtered_declarations.push('$$slots', '$$scope');
	}

	if (renderer.binding_groups.length > 0) {
		filtered_declarations.push(`$$binding_groups`);
	}

	const has_definition = (
		component.javascript ||
		filtered_props.length > 0 ||
		uses_props ||
		component.partly_hoisted.length > 0 ||
		filtered_declarations.length > 0 ||
		component.reactive_declarations.length > 0
	);

	const definition = has_definition
		? component.alias('instance')
		: 'null';

	const all_reactive_dependencies = new Set();
	component.reactive_declarations.forEach(d => {
		add_to_set(all_reactive_dependencies, d.dependencies);
	});

	const reactive_store_subscriptions = reactive_stores
		.filter(store => {
			const variable = component.var_lookup.get(store.name.slice(1));
			return !variable || variable.hoistable;
		})
		.map(({ name }) => deindent`
			${component.compile_options.dev && `@validate_store(${name.slice(1)}, '${name.slice(1)}');`}
			@component_subscribe($$self, ${name.slice(1)}, $$value => { ${name} = $$value; $$invalidate('${name}', ${name}); });
		`);

	const resubscribable_reactive_store_unsubscribers = reactive_stores
		.filter(store => {
			const variable = component.var_lookup.get(store.name.slice(1));
			return variable && variable.reassigned;
		})
		.map(({ name }) => `$$self.$$.on_destroy.push(() => $$unsubscribe_${name.slice(1)}());`);

	if (has_definition) {
		const reactive_declarations = [];
		const fixed_reactive_declarations = []; // not really 'reactive' but whatever

		component.reactive_declarations
			.forEach(d => {
				const dependencies = Array.from(d.dependencies);
				const uses_props = !!dependencies.find(n => n === '$$props');

				const condition = !uses_props && dependencies
					.filter(n => {
						const variable = component.var_lookup.get(n);
						return variable && (variable.writable || variable.mutated);
					})
					.map(n => `$$dirty.${n}`).join(' || ');

				let snippet = `[✂${d.node.body.start}-${d.node.end}✂]`;
				if (condition) snippet = `if (${condition}) { ${snippet} }`;

				if (condition || uses_props) {
					reactive_declarations.push(snippet);
				} else {
					fixed_reactive_declarations.push(snippet);
				}
			});

		const injected = Array.from(component.injected_reactive_declaration_vars).filter(name => {
			const variable = component.var_lookup.get(name);
			return variable.injected && variable.name[0] !== '$';
		});

		const reactive_store_declarations = reactive_stores.map(variable => {
			const $name = variable.name;
			const name = $name.slice(1);

			const store = component.var_lookup.get(name);
			if (store && store.reassigned) {
				return `${$name}, $$unsubscribe_${name} = @noop, $$subscribe_${name} = () => { $$unsubscribe_${name}(); $$unsubscribe_${name} = @subscribe(${name}, $$value => { ${$name} = $$value; $$invalidate('${$name}', ${$name}); }) }`;
			}

			return $name;
		});

		let unknown_props_check;
		if (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {
			unknown_props_check = deindent`
				const writable_props = [${writable_props.map(prop => `'${prop.export_name}'`).join(', ')}];
				@_Object.keys($$props).forEach(key => {
					if (!writable_props.includes(key) && !key.startsWith('$$')) @_console.warn(\`<${component.tag}> was created with unknown prop '\${key}'\`);
				});
			`;
		}

		builder.add_block(deindent`
			function ${definition}(${args.join(', ')}) {
				${reactive_store_declarations.length > 0 && `let ${reactive_store_declarations.join(', ')};`}

				${reactive_store_subscriptions}

				${resubscribable_reactive_store_unsubscribers}

				${component.javascript}

				${unknown_props_check}

				${component.slots.size && `let { $$slots = {}, $$scope } = $$props;`}

				${renderer.binding_groups.length > 0 && `const $$binding_groups = [${renderer.binding_groups.map(_ => `[]`).join(', ')}];`}

				${component.partly_hoisted.length > 0 && component.partly_hoisted.join('\n\n')}

				${set && `$$self.$set = ${set};`}

				${injected.length && `let ${injected.join(', ')};`}

				${reactive_declarations.length > 0 && deindent`
				$$self.$$.update = ($$dirty = { ${Array.from(all_reactive_dependencies).map(n => `${n}: 1`).join(', ')} }) => {
					${reactive_declarations}
				};
				`}

				${fixed_reactive_declarations}

				return ${stringify_props(filtered_declarations)};
			}
		`);
	}

	const prop_names = `[${props.map(v => JSON.stringify(v.export_name)).join(', ')}]`;

	if (options.customElement) {
		builder.add_block(deindent`
			class ${name} extends @SvelteElement {
				constructor(options) {
					super();

					${css.code && `this.shadowRoot.innerHTML = \`<style>${escape(css.code, { only_escape_at_symbol: true }).replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${css.map.toUrl()} */` : ''}</style>\`;`}

					@init(this, { target: this.shadowRoot }, ${definition}, create_fragment, ${not_equal}, ${prop_names});

					${dev_props_check}

					if (options) {
						if (options.target) {
							@insert(options.target, this, options.anchor);
						}

						${(props.length > 0 || uses_props) && deindent`
						if (options.props) {
							this.$set(options.props);
							@flush();
						}`}
					}
				}

				${props.length > 0 && deindent`
				static get observedAttributes() {
					return ${JSON.stringify(props.map(x => x.export_name))};
				}`}

				${body.length > 0 && body.join('\n\n')}
			}
		`);

		if (component.tag != null) {

~~~

#### 6. bash

~~~
cd /testbed; git diff | head -60; ls test/vars/samples test/stats/samples 2>/dev/null; grep -rln "writable" test --include=*.js | head -40; for d in reactive-values-function-dependency reactive-value-function-hoist reactive-function function-hoisting export-function-hoisting reactive-values-subscript-assignment; do echo "=== $d"; tail -n +1 test/runtime/samples/$d/*; done; tail -n +1 test/js/samples/reactive-values-non-writable-dependencies/*; git log --oneline -S"is_writable_or_mutated" ; grep -n "writable" -r site/content/docs | head; grep -rn "function " site/content/docs/01* | head -40; cat src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts; cat mocha.opts
~~~

#### 7. bash

~~~
cd /testbed; cat test/vars/index.js 2>/dev/null | head -80; cat src/compiler/compile/render_ssr/index.ts; sed -n 60,215p src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 6**

~~~
exit code 0, 1.0s
diff --git a/package-lock.json b/package-lock.json
index c84f5146..954d895b 100644
--- a/package-lock.json
+++ b/package-lock.json
@@ -1,8 +1,4800 @@
 {
   "name": "svelte",
-  "version": "3.8.1",
-  "lockfileVersion": 1,
+  "version": "3.9.1",
+  "lockfileVersion": 2,
   "requires": true,
+  "packages": {
+    "": {
+      "name": "svelte",
+      "version": "3.9.1",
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
+        "eslint": "^6.1.0",
+        "eslint-plugin-import": "^2.18.2",
+        "eslint-plugin-svelte3": "^2.6.0",
+        "estree-walker": "^0.6.1",
+        "is-reference": "^1.1.3",
+        "jsdom": "^15.1.1",
+        "kleur": "^3.0.3",
+        "locate-character": "^2.0.5",
+        "magic-string": "^0.25.3",
+        "mocha": "^6.2.0",
+        "puppeteer": "^1.18.1",
+        "rollup": "^1.16.6",
+        "rollup-plugin-commonjs": "^10.0.1",
+        "rollup-plugin-json": "^4.0.0",
+        "rollup-plugin-node-resolve": "^5.2.0",
+        "rollup-plugin-replace": "^2.2.0",
+        "rollup-plugin-sucrase": "^2.1.0",
+        "rollup-plugin-typescript": "^1.0.1",
+        "rollup-plugin-virtual": "^1.0.1",
+        "source-map": "^0.6.1",
+        "source-map-support": "^0.5.12",
+        "tiny-glob": "^0.2.6",
+        "tslib": "^1.10.0",
+        "typescript": "^3.5.2"
+      },
+      "engines": {
+        "node": ">= 8"
+      }
+    },
+    "node_modules/@babel/code-frame": {
+      "version": "7.5.5",
+      "resolved": "https://registry.npmjs.org/@babel/code-frame/-/code-frame-7.5.5.tgz",
test/stats/samples:
basic

test/vars/samples:
$$props
$$props-logicless
actions
animations
assumed-global
component-namespaced
duplicate-globals
duplicate-non-hoistable
duplicate-vars
implicit-reactive
imports
mutated-vs-reassigned
mutated-vs-reassigned-bindings
props
store-referenced
store-unreferenced
template-references
transitions
undeclared
test/runtime/samples/store-prevent-user-declarations/_config.js
test/runtime/samples/prop-subscribable/_config.js
test/runtime/samples/store-assignment-updates/_config.js
test/runtime/samples/prop-exports/_config.js
test/runtime/samples/store-imported-module-b/foo.js
test/runtime/samples/store-auto-subscribe-in-reactive-declaration/_config.js
test/runtime/samples/store-auto-subscribe-in-each/_config.js
test/runtime/samples/store-assignment-updates-reactive/_config.js
test/runtime/samples/store-imported/foo.js
test/runtime/samples/store-auto-subscribe-implicit/_config.js
test/runtime/samples/store-auto-subscribe-in-script/_config.js
test/runtime/samples/store-imported-module/foo.js
test/runtime/samples/store-contextual/_config.js
test/runtime/samples/store-auto-subscribe/_config.js
test/js/samples/debug-foo-bar-baz-things/expected.js
test/js/samples/debug-foo/expected.js
test/js/samples/debug-empty/expected.js
test/js/samples/dev-warning-missing-data-computed/expected.js
test/store/index.js
test/vars/samples/mutated-vs-reassigned/_config.js
test/vars/samples/store-referenced/_config.js
test/vars/samples/actions/_config.js
test/vars/samples/animations/_config.js
test/vars/samples/mutated-vs-reassigned-bindings/_config.js
test/vars/samples/component-namespaced/_config.js
test/vars/samples/$$props-logicless/_config.js
test/vars/samples/duplicate-non-hoistable/_config.js
test/vars/samples/implicit-reactive/_config.js
test/vars/samples/store-unreferenced/_config.js
test/vars/samples/template-references/_config.js
test/vars/samples/duplicate-vars/_config.js
test/vars/samples/imports/_config.js
test/vars/samples/$$props/_config.js
test/vars/samples/props/_config.js
test/vars/samples/transitions/_config.js
=== reactive-values-function-dependency
==> test/runtime/samples/reactive-values-function-dependency/_config.js <==
export default {
	html: '<p>2</p>',

	test({ assert, component, target }) {
		component.y = 2;
		assert.equal(component.x, 4);
		assert.equal(target.innerHTML, '<p>4</p>');
	}
};

==> test/runtime/samples/reactive-values-function-dependency/main.svelte <==
<script>
	let _x;

	function getX () {
		return _x;
	}

	export let y = 1;

	let xGetter;
	export let x;

	$: {
		_x = y * 2;
		xGetter = getX;
	}

	$: x = xGetter();
</script>

<p>{x}</p>=== reactive-value-function-hoist
==> test/runtime/samples/reactive-value-function-hoist/_config.js <==
export default {
	html: `
		<button>Click me</button>
	`,

	async test({ assert, target, window }) {
		const event = new window.MouseEvent('click');
		const button = target.querySelector('button');

		await button.dispatchEvent(event);
		assert.htmlEqual(target.innerHTML, `
			<button>4</button>
		`);
	}
};

==> test/runtime/samples/reactive-value-function-hoist/main.svelte <==
<script>
	let num = 2;
	$: square = num * num;

	function onClick() {
		this.innerHTML = square;
	}
</script>

<button on:click={onClick}>Click me</button>
=== reactive-function
==> test/runtime/samples/reactive-function/_config.js <==
export default {
	html: '<p>50</p>',

	test({ assert, component, target }) {
		component.range = [50, 100];
		assert.htmlEqual(target.innerHTML, '<p>75</p>');

		component.range = [50, 60];
		assert.htmlEqual(target.innerHTML, '<p>55</p>');

		component.x = 8;
		assert.htmlEqual(target.innerHTML, '<p>58</p>');
	}
};

==> test/runtime/samples/reactive-function/main.svelte <==
<script>
	export let domain = [0, 10];
	export let range = [0, 100];
	export let x = 5;

	let scale;

	$: scale = num => {
		const t = domain[0] + (num - domain[0]) / (domain[1] - domain[0]);
		return range[0] + t * (range[1] - range[0]);
	};
</script>

<p>{scale(x)}</p>=== function-hoisting
==> test/runtime/samples/function-hoisting/_config.js <==
export default {
	props: {
		greeting: 'Good day'
	},

	html: '<h1>Good day, world</h1>'
};

==> test/runtime/samples/function-hoisting/main.svelte <==
<script>
	export let greeting = 'Hello'
	let name = 'world';

  // both functions, and `name` are hoistable, but hoistMe does not get hoisted
	function hoistMeMaybe () {
		return hoistMe(name) // comment out this line => hoistMe is hoisted
	}

	function hoistMe (name) {
		return name
	}
</script>

<h1>{greeting}, {hoistMeMaybe()}</h1>
=== export-function-hoisting
==> test/runtime/samples/export-function-hoisting/_config.js <==
export default {
	html: 'Compile plz'
};

==> test/runtime/samples/export-function-hoisting/main.svelte <==
<script>
	export function one () {
    two()
	}

	export function two () {
		return one()
	}
</script>

Compile plz
=== reactive-values-subscript-assignment
==> test/runtime/samples/reactive-values-subscript-assignment/_config.js <==
export default {
	test({ assert, component }) {
		assert.deepEqual(component.foo, {});
		component.bar = 'hello';
		assert.deepEqual(component.foo, { hello: true });
		component.bar = 'world';
		assert.deepEqual(component.foo, { hello: true, world: true });
		component.bar = false;
		assert.deepEqual(component.foo, { hello: true, world: true });
	}
};

==> test/runtime/samples/reactive-values-subscript-assignment/main.svelte <==
<script>
	export let foo = {};
	export let bar;
	$: if (bar) {
		foo[bar] = true;
	}
</script>
==> test/js/samples/reactive-values-non-writable-dependencies/expected.js <==
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	init,
	noop,
	safe_not_equal
} from "svelte/internal";

function create_fragment(ctx) {
	return {
		c: noop,
		m: noop,
		p: noop,
		i: noop,
		o: noop,
		d: noop
	};
}

function instance($$self, $$props, $$invalidate) {
	let { a = 1, b = 2 } = $$props;

	$$self.$set = $$props => {
		if ('a' in $$props) $$invalidate('a', a = $$props.a);
		if ('b' in $$props) $$invalidate('b', b = $$props.b);
	};

	$$self.$$.update = ($$dirty = { a: 1, b: 1 }) => {
		if ($$dirty.a || $$dirty.b) { console.log('max', Math.max(a, b)); }
	};

	return { a, b };
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, ["a", "b"]);
	}
}

export default Component;
==> test/js/samples/reactive-values-non-writable-dependencies/input.svelte <==
<script>
	export let a = 1;
	export let b = 2;

	$: console.log('max', Math.max(a, b));
</script>643aa41b Set mutated const variables as reactive dependencies
site/content/docs/01-component-format.md:156:A store may optionally contain a `.set` method, which must accept as its argument a new value for the store, and which synchronously calls all of the store's active subscription functions. Such a store is called a *writable store*.
site/content/docs/01-component-format.md:171:Assignments to `$`-prefixed variables require that the variable be a writable store, and will result in a call to the store's `.set` method.
site/content/docs/01-component-format.md:179:	import { writable } from 'svelte/store';
site/content/docs/01-component-format.md:181:	const count = writable(0);
site/content/docs/03-run-time.md:219:#### `writable`
site/content/docs/03-run-time.md:222:store = writable(value: any)
site/content/docs/03-run-time.md:225:store = writable(value: any, (set: (value: any) => void) => () => void)
site/content/docs/03-run-time.md:237:import { writable } from 'svelte/store';
site/content/docs/03-run-time.md:239:const count = writable(0);
site/content/docs/03-run-time.md:255:import { writable } from 'svelte/store';
65:	export function greet(name) {
102:	function handleClick () {
103:		// calling this function will trigger an
154:A store must contain a `.subscribe` method, which must accept as its argument a subscription function. This subscription function must be immediately and synchronously called with the store's current value upon calling `.subscribe`. All of a store's active subscription functions must later be synchronously called whenever the store's value changes. The `.subscribe` method must also return an unsubscription function. Calling an unsubscription function must stop its subscription, and its corresponding subscription function must not be called again by the store.
211:	export function alertTotal() {
import { Var } from '../../../../interfaces';

export default function is_dynamic(variable: Var) {
	if (variable) {
		if (variable.mutated || variable.reassigned) return true; // dynamic internal state
		if (!variable.module && variable.writable && variable.export_name) return true; // writable props
	}

	return false;
}test/test.js
~~~

**Result 7**

~~~
exit code 0, 0.1s
import * as fs from 'fs';
import * as assert from 'assert';
import { svelte, loadConfig, tryToLoadJson } from '../helpers.js';

describe('vars', () => {
	fs.readdirSync('test/vars/samples').forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		for (const generate of ['dom', 'ssr', false]) {
			(solo ? it.only : skip ? it.skip : it)(`${dir}, generate: ${generate}`, () => {
				const config = loadConfig(`./vars/samples/${dir}/_config.js`);
				const filename = `test/vars/samples/${dir}/input.svelte`;
				const input = fs.readFileSync(filename, 'utf-8').replace(/\s+$/, '');

				const expectedError = tryToLoadJson(
					`test/vars/samples/${dir}/error.json`
				);

				let result;
				let error;

				try {
					result = svelte.compile(input, { ...config.options, generate });
					config.test(assert, result.vars);
				} catch (e) {
					error = e;
				}

				if (error || expectedError) {
					if (error && !expectedError) {
						throw error;
					}

					if (expectedError && !error) {
						throw new Error(`Expected an error: ${expectedError.message}`);
					}

					assert.equal(error.message, expectedError.message);
					assert.deepEqual(error.start, expectedError.start);
					assert.deepEqual(error.end, expectedError.end);
					assert.equal(error.pos, expectedError.pos);
				}
			});
		}
	});
});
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
	AssignmentExpression: () => 3,
	YieldExpression: () => 2,
	SpreadElement: () => 1,
	SequenceExpression: () => 0
};

type Owner = Wrapper | INode;

export default class Expression {
	type: 'Expression' = 'Expression';
	component: Component;
	owner: Owner;
	node: any;
	snippet: string;
	references: Set<string>;
	dependencies: Set<string> = new Set();
	contextual_dependencies: Set<string> = new Set();

	template_scope: TemplateScope;
	scope: Scope;
	scope_map: WeakMap<Node, Scope>;

	is_synthetic: boolean;
	declarations: string[] = [];
	uses_context = false;

	rendered: string;

	// todo: owner type
	constructor(component: Component, owner: Owner, template_scope: TemplateScope, info, lazy?: boolean) {
		// TODO revert to direct property access in prod?
		Object.defineProperties(this, {
			component: {
				value: component
			}
		});

		this.node = info;
		this.template_scope = template_scope;
		this.owner = owner;
		// @ts-ignore
		this.is_synthetic = owner.is_synthetic;

		const { dependencies, contextual_dependencies } = this;

		let { map, scope } = create_scopes(info);
		this.scope = scope;
		this.scope_map = map;

		const expression = this;
		let function_expression;

		// discover dependencies, but don't change the code yet
		walk(info, {
			enter(node: any, parent: any, key: string) {
				// don't manipulate shorthand props twice
				if (key === 'value' && parent.shorthand) return;

				if (map.has(node)) {
					scope = map.get(node);
				}

				if (!function_expression && /FunctionExpression/.test(node.type)) {
					function_expression = node;
				}

				if (is_reference(node, parent)) {
					const { name, nodes } = flatten_reference(node);

					if (scope.has(name)) return;

					if (globals.has(name) && !component.var_lookup.has(name)) return;

					if (name[0] === '$' && template_scope.names.has(name.slice(1))) {
						component.error(node, {
							code: `contextual-store`,
							message: `Stores must be declared at the top level of the component (this may change in a future version of Svelte)`
						});
					}

					if (template_scope.is_let(name)) {
						if (!function_expression) { // TODO should this be `!lazy` ?
							contextual_dependencies.add(name);
							dependencies.add(name);
						}
					} else if (template_scope.names.has(name)) {
						expression.uses_context = true;

						contextual_dependencies.add(name);

						const owner = template_scope.get_owner(name);
						const is_index = owner.type === 'EachBlock' && owner.key && name === owner.index;

						if (!lazy || is_index) {
							template_scope.dependencies_for_name.get(name).forEach(name => dependencies.add(name));
						}
					} else {
						if (!lazy) {
							dependencies.add(name);
						}

						component.add_reference(name);
						component.warn_if_undefined(name, nodes[0], template_scope);
					}

					this.skip();
				}

				// track any assignments from template expressions as mutable
				let names;
				let deep = false;

				if (function_expression) {
					if (node.type === 'AssignmentExpression') {
						deep = node.left.type === 'MemberExpression';
						names = deep
							? [get_object(node.left).name]
							: extract_names(node.left);
					} else if (node.type === 'UpdateExpression') {
						const { name } = get_object(node.argument);
						names = [name];
					}
				}

				if (names) {
					names.forEach(name => {
						if (template_scope.names.has(name)) {
							template_scope.dependencies_for_name.get(name).forEach(name => {
								const variable = component.var_lookup.get(name);
								if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
							});
						} else {
							component.add_reference(name);

							const variable = component.var_lookup.get(name);
							if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
						}
					});
				}
			},

			leave(node) {
				if (map.has(node)) {
					scope = scope.parent;
				}

				if (node === function_expression) {
					function_expression = null;
				}
			}
		});
	}

	dynamic_dependencies() {
		return Array.from(this.dependencies).filter(name => {
			if (this.template_scope.is_let(name)) return true;

~~~

**Solver note**

~~~
Reactive dependencies are filtered on `writable || mutated`, which never matches a function declaration, and reassigned functions can still be hoisted to module scope. Writing the tests first.


~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; git log --stat -3 --format='%h %s' -- test/js/samples/reactive-values-non-writable-dependencies test/runtime/samples/reactive-value-mutate-const | cat; tail -n +1 test/runtime/samples/reactive-value-mutate-const/*; grep -n \"reassigned\\|mutated\" -r src/compiler/compile/nodes; sed -n 1,60p test/runtime/index.js; (npm run build 2>&1 | tail -15); git status --short; npx mocha --opts mocha.opts 2>&1 | tail -60",
 "timeout_s": 900
}
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned/main.svelte",
 "content": "<script>\n\tlet blah = '';\n\n\tfunction doSomething() {\n\t\tblah = 'foo';\n\t}\n\n\texport function reassign() {\n\t\tdoSomething = () => {\n\t\t\tblah = 'bar';\n\t\t}\n\t}\n\n\t$: doSomething()\n</script>\n\n<p>{blah}</p>\n"
}
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned/_config.js",
 "content": "export default {\n\thtml: '<p>foo</p>',\n\n\tasync test({ assert, component, target }) {\n\t\tawait component.reassign();\n\t\tassert.htmlEqual(target.innerHTML, '<p>bar</p>');\n\t}\n};\n"
}
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/main.svelte",
 "content": "<script>\n\timport Widget from './Widget.svelte';\n</script>\n\n<Widget/>\n<Widget/>\n"
}
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/Widget.svelte",
 "content": "<script>\n\t// references no instance state, so would be hoisted if it wasn't reassigned\n\tfunction get() {\n\t\treturn 'foo';\n\t}\n\n\t// likewise, but depends on a function that is reassigned\n\tfunction get_twice() {\n\t\treturn get() + get();\n\t}\n\n\t$: value = get();\n</script>\n\n<button on:click={() => get = () => 'bar'}>{value} {get()}</button>\n<button on:click={() => value = get_twice()}>twice</button>\n"
}
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<button>foo foo</button>\n\t\t<button>twice</button>\n\t\t<button>foo foo</button>\n\t\t<button>twice</button>\n\t`,\n\n\tasync test({ assert, target, window }) {\n\t\tconst buttons = target.querySelectorAll('button');\n\t\tconst click = i => buttons[i].dispatchEvent(new window.MouseEvent('click'));\n\n\t\t// only the first instance should be affected\n\t\tawait click(0);\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<button>bar bar</button>\n\t\t\t<button>twice</button>\n\t\t\t<button>foo foo</button>\n\t\t\t<button>twice</button>\n\t\t`);\n\n\t\tawait click(1);\n\t\tawait click(3);\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<button>barbar bar</button>\n\t\t\t<button>twice</button>\n\t\t\t<button>foofoo foo</button>\n\t\t\t<button>twice</button>\n\t\t`);\n\t}\n};\n"
}
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-mutated/main.svelte",
 "content": "<script>\n\tfunction fn() {}\n\n\texport function mutate() {\n\t\tfn.label = 'bar';\n\t}\n\n\t$: label = fn.label || 'foo';\n</script>\n\n<p>{label}</p>\n"
}
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-mutated/_config.js",
 "content": "export default {\n\thtml: '<p>foo</p>',\n\n\tasync test({ assert, component, target }) {\n\t\tawait component.mutate();\n\t\tassert.htmlEqual(target.innerHTML, '<p>bar</p>');\n\t}\n};\n"
}
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-class-declaration-reassigned/main.svelte",
 "content": "<script>\n\tclass Thing {\n\t\tname() { return 'foo'; }\n\t}\n\n\texport function reassign() {\n\t\tThing = class {\n\t\t\tname() { return 'bar'; }\n\t\t};\n\t}\n\n\t$: name = new Thing().name();\n</script>\n\n<p>{name}</p>\n"
}
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-class-declaration-reassigned/_config.js",
 "content": "export default {\n\thtml: '<p>foo</p>',\n\n\tasync test({ assert, component, target }) {\n\t\tawait component.reassign();\n\t\tassert.htmlEqual(target.innerHTML, '<p>bar</p>');\n\t}\n};\n"
}
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-exported-function-reassigned/main.svelte",
 "content": "<script>\n\texport function get() {\n\t\treturn 'foo';\n\t}\n\n\texport function reassign() {\n\t\tget = () => 'bar';\n\t}\n\n\t// depends on a function assigned in a later reactive declaration\n\t$: result = format(get());\n\n\tfunction format(x) {\n\t\treturn x;\n\t}\n\n\t$: format = x => `[${x}]`;\n</script>\n\n<p>{result}</p>\n"
}
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-exported-function-reassigned/_config.js",
 "content": "export default {\n\thtml: '<p>[foo]</p>',\n\n\tasync test({ assert, component, target }) {\n\t\tassert.equal(component.get(), 'foo');\n\n\t\tawait component.reassign();\n\t\tassert.equal(component.get(), 'bar');\n\t\tassert.htmlEqual(target.innerHTML, '<p>[bar]</p>');\n\t}\n};\n"
}
~~~

**Result 8**

~~~
exit code 0, 26.8s
db938a45 only invalidate referenced values

 .../expected.js                                         | 17 ++++++++---------
 .../input.svelte                                        |  7 +++----
 2 files changed, 11 insertions(+), 13 deletions(-)
643aa41b Set mutated const variables as reactive dependencies

 .../samples/reactive-value-mutate-const/_config.js      | 17 +++++++++++++++++
 .../samples/reactive-value-mutate-const/main.svelte     |  9 +++++++++
 2 files changed, 26 insertions(+)
b36d2403 optimise certain $$invalidate calls

 test/js/samples/reactive-values-non-writable-dependencies/expected.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
==> test/runtime/samples/reactive-value-mutate-const/_config.js <==
export default {
	html: `
		<button>Mutate a</button>
		<div>{}</div>
	`,

	async test({ assert, target }) {
		const button = target.querySelector('button');
		const click = new window.MouseEvent('click');

		await button.dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>Mutate a</button>
			<div>{"foo":42}</div>
		`);
	}
};

==> test/runtime/samples/reactive-value-mutate-const/main.svelte <==
<script>
	const a = {};
	const b = {};
	$: b.foo = a.foo;
</script>

<button on:click={() => a.foo = 42}>Mutate a</button>
<div>{JSON.stringify(b)}</div>

src/compiler/compile/nodes/shared/Expression.ts:189:								if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/shared/Expression.ts:195:							if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/Binding.ts:53:				variable[this.expression.node.type === 'MemberExpression' ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/Binding.ts:63:			variable[this.expression.node.type === 'MemberExpression' ? 'mutated' : 'reassigned'] = true;
import * as assert from "assert";
import * as path from "path";
import * as fs from "fs";
import { rollup } from 'rollup';
import * as virtual from 'rollup-plugin-virtual';
import { clear_loops, flush, set_now, set_raf } from "../../internal";

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual
} from "../helpers.js";

let svelte$;
let svelte;

let compileOptions = null;
let compile = null;

const sveltePath = process.cwd().split('\\').join('/');

let unhandled_rejection = false;
process.on('unhandledRejection', err => {
	unhandled_rejection = err;
});

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(false);
		svelte$ = loadSvelte(true);

		require.extensions[".svelte"] = function(module, filename) {
			const options = Object.assign({
				filename,
				format: 'cjs',
				sveltePath
			}, compileOptions);

			const { js: { code } } = compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, hydrate) {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (hydrate && config.skip_if_hydrate) return;

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}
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
created compiler.js in 1.4s

> svelte@3.9.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

 M package-lock.json
 M package.json
    ✓ implicit-reactive, generate: ssr
    ✓ implicit-reactive, generate: false
    ✓ imports, generate: dom
    ✓ imports, generate: ssr
    ✓ imports, generate: false
    ✓ mutated-vs-reassigned, generate: dom
    ✓ mutated-vs-reassigned, generate: ssr
    ✓ mutated-vs-reassigned, generate: false
    ✓ mutated-vs-reassigned-bindings, generate: dom
    ✓ mutated-vs-reassigned-bindings, generate: ssr
    ✓ mutated-vs-reassigned-bindings, generate: false
    ✓ props, generate: dom
    ✓ props, generate: ssr
    ✓ props, generate: false
    ✓ store-referenced, generate: dom
    ✓ store-referenced, generate: ssr
    ✓ store-referenced, generate: false
    ✓ store-unreferenced, generate: dom
    ✓ store-unreferenced, generate: ssr
    ✓ store-unreferenced, generate: false
    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  2338 passing (10s)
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




~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/Widget.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-mutated/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-mutated/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
Created /testbed/test/runtime/samples/reactive-class-declaration-reassigned/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
Created /testbed/test/runtime/samples/reactive-class-declaration-reassigned/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
Created /testbed/test/runtime/samples/reactive-exported-function-reassigned/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 19**

~~~
Created /testbed/test/runtime/samples/reactive-exported-function-reassigned/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
Baseline: 2,338 tests pass, and the 2 failures are Chrome missing a system library. I'll add the issue's snippet verbatim and confirm the new cases fail for the right reason.
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-timeout/main.svelte",
 "content": "<script>\n\tlet blah ='';\n\n\tfunction doSomething() {\n\t\tblah = 'foo';\n\t}\n\n\tsetTimeout( () => {\n\t\tdoSomething = () => {\n\t\t\tblah = 'bar';\n\t\t}\n\t}, 1000);\n\n\t$: doSomething() // This won't run when `doSomething` is reassigned\n</script>\n\n<p>{blah}</p>\n"
}
~~~

**Result 20**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned-timeout/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-timeout/_config.js",
 "content": "export default {\n\thtml: '<p>foo</p>',\n\n\tasync test({ assert, target }) {\n\t\tawait new Promise(fulfil => setTimeout(fulfil, 1100));\n\t\tassert.htmlEqual(target.innerHTML, '<p>bar</p>');\n\t}\n};\n"
}
~~~

**Result 21**

~~~
Created /testbed/test/runtime/samples/reactive-function-declaration-reassigned-timeout/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "reactive-(function-declaration|class|exported)" 2>&1 | grep -v "^ *at " | head -150
~~~

**Result 22**

~~~
exit code 0, 3.7s


  runtime

>> main.svelte
    1: /* main.svelte generated by Svelte v3.9.1 */
    2: import {
    3:     SvelteComponent as SvelteComponent$,
    4:     append as append$,
    5:     detach as detach$,
    6:     element as element$,
    7:     init as init$,
    8:     insert as insert$,
    9:     noop as noop$,
   10:     safe_not_equal as safe_not_equal$,
   11:     set_data as set_data$,
   12:     text as text$
   13: } from "/testbed/internal";
   14:
   15: function create_fragment(ctx) {
   16:     var p$, t$;
   17:
   18:     return {
   19:         c() {
   20:             p$ = element$("p");
   21:             t$ = text$(ctx.name);
   22:         },
   23:
   24:         m(target$, anchor) {
   25:             insert$(target$, p$, anchor);
   26:             append$(p$, t$);
   27:         },
   28:
   29:         p(changed, ctx) {
   30:             if (changed.name) {
   31:                 set_data$(t$, ctx.name);
   32:             }
   33:         },
   34:
   35:         i: noop$,
   36:         o: noop$,
   37:
   38:         d(detaching) {
   39:             if (detaching) {
   40:                 detach$(p$);
   41:             }
   42:         }
   43:     };
   44: }
   45:
   46: function instance$($$self, $$props, $$invalidate) {
   47:     class Thing {
   48:         name() { return 'foo'; }
   49:     }
   50:
   51:     function reassign() {
   52:         $$invalidate('Thing', Thing = class {
   53:             name() { return 'bar'; }
   54:         });
   55:     }
   56:
   57:     let name;
   58:
   59:     $$invalidate('name', name = new Thing().name());
   60:
   61:     return { reassign, name };
   62: }
   63:
   64: class Main$ extends SvelteComponent$ {
   65:     constructor(options) {
   66:         super();
   67:         init$(this, options, instance$, create_fragment, safe_not_equal$, ["reassign"]);
   68:     }
   69:
   70:     get reassign() {
   71:         return this.$$.ctx.reassign;
   72:     }
   73: }
   74:
   75: export default Main$;
<< main.svelte
    1) reactive-class-declaration-reassigned
    2) reactive-class-declaration-reassigned (with hydration)

>> main.svelte
    1: /* main.svelte generated by Svelte v3.9.1 */
    2: import {
    3:     SvelteComponent as SvelteComponent$,
    4:     append as append$,
    5:     detach as detach$,
    6:     element as element$,
    7:     init as init$,
    8:     insert as insert$,
    9:     noop as noop$,
   10:     safe_not_equal as safe_not_equal$,
   11:     set_data as set_data$,
   12:     text as text$
   13: } from "/testbed/internal";
   14:
   15: function create_fragment(ctx) {
   16:     var p$, t$;
   17:
   18:     return {
   19:         c() {
   20:             p$ = element$("p");
   21:             t$ = text$(ctx.result);
   22:         },
   23:
   24:         m(target$, anchor) {
   25:             insert$(target$, p$, anchor);
   26:             append$(p$, t$);
   27:         },
   28:
   29:         p(changed, ctx) {
   30:             if (changed.result) {
   31:                 set_data$(t$, ctx.result);
   32:             }
   33:         },
   34:
   35:         i: noop$,
   36:         o: noop$,
   37:
   38:         d(detaching) {
   39:             if (detaching) {
   40:                 detach$(p$);
   41:             }
   42:         }
   43:     };
   44: }
   45:
   46: function get() {
   47:     return 'foo';
   48: }
   49:
   50: function reassign() {
   51:     get = () => 'bar';
   52: }
   53:
   54: function instance$($$self, $$props, $$invalidate) {
   55:
   56:
   57:     function format(x) {
   58:         return x;
   59:     }
   60:
   61:     let result;
   62:
   63:     $$invalidate('result', result = format(get()));
   64:     $$invalidate('format', format = x => `[${x}]`);
   65:

~~~

**Assistant**

~~~
They fail as expected: the reactive statement is emitted as run-once, and `get`/`reassign` are hoisted to module scope with a plain assignment. Now the fix.
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/compiler/compile/Component.ts",
 "old": "\t\t\t\t\t\t\t\tconst is_writable_or_mutated = variable && (variable.writable || variable.mutated);\n\t\t\t\t\t\t\t\tif (\n\t\t\t\t\t\t\t\t\t(!owner || owner === component.instance_scope) &&\n\t\t\t\t\t\t\t\t\t(name[0] === '$' || is_writable_or_mutated)\n\t\t\t\t\t\t\t\t) {",
 "new": "\t\t\t\t\t\t\t\tif (\n\t\t\t\t\t\t\t\t\t(!owner || owner === component.instance_scope) &&\n\t\t\t\t\t\t\t\t\t(name[0] === '$' || can_change(variable))\n\t\t\t\t\t\t\t\t) {"
}
~~~

**Result 23**

~~~
Edited /testbed/src/compiler/compile/Component.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/compiler/compile/Component.ts",
 "old": "\t\t\t\tfn_declaration = fn_declaration.declaration;\n\t\t\t}\n\n\t\t\tconst instance_scope",
 "new": "\t\t\t\tfn_declaration = fn_declaration.declaration;\n\t\t\t}\n\n\t\t\t// a function that is reassigned or mutated is instance state\n\t\t\tconst { reassigned, mutated } = var_lookup.get(fn_declaration.id.name);\n\t\t\tif (reassigned || mutated) return false;\n\n\t\t\tconst instance_scope"
}
~~~

**Result 24**

~~~
Edited /testbed/src/compiler/compile/Component.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/compiler/compile/Component.ts",
 "old": "import add_to_set from './utils/add_to_set';\n",
 "new": "import add_to_set from './utils/add_to_set';\nimport can_change from './utils/can_change';\n"
}
~~~

**Result 25**

~~~
Edited /testbed/src/compiler/compile/Component.ts (1 replacement(s)).
~~~

#### 26. create

~~~
{
 "path": "/testbed/src/compiler/compile/utils/can_change.ts",
 "content": "import { Var } from '../../interfaces';\n\n// whether a reactive declaration needs to track this variable. `writable` only\n// covers `let` and `var`, but function and class declarations can be reassigned too\nexport default function can_change(variable: Var) {\n\treturn !!variable && !!(variable.writable || variable.mutated || variable.reassigned);\n}\n"
}
~~~

**Result 26**

~~~
Created /testbed/src/compiler/compile/utils/can_change.ts.
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/index.ts",
 "old": "\t\t\t\t\t.filter(n => {\n\t\t\t\t\t\tconst variable = component.var_lookup.get(n);\n\t\t\t\t\t\treturn variable && (variable.writable || variable.mutated);\n\t\t\t\t\t})",
 "new": "\t\t\t\t\t.filter(n => can_change(component.var_lookup.get(n)))"
}
~~~

**Result 27**

~~~
Edited /testbed/src/compiler/compile/render_dom/index.ts (1 replacement(s)).
~~~

#### 28. bash

~~~
cd /testbed; sed -n 1,20p src/compiler/compile/render_dom/index.ts
~~~

**Result 28**

~~~
exit code 0, 0.1s
import deindent from '../utils/deindent';
import { stringify, escape } from '../utils/stringify';
import CodeBuilder from '../utils/CodeBuilder';
import Component from '../Component';
import Renderer from './Renderer';
import { CompileOptions } from '../../interfaces';
import { walk } from 'estree-walker';
import { stringify_props } from '../utils/stringify_props';
import add_to_set from '../utils/add_to_set';
import get_object from '../utils/get_object';
import { extract_names } from '../utils/scope';
import { nodes_match } from '../../utils/nodes_match';

export default function dom(
	component: Component,
	options: CompileOptions
) {
	const { name, code } = component;

	const renderer = new Renderer(component, options);

~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/index.ts",
 "old": "import add_to_set from '../utils/add_to_set';\n",
 "new": "import add_to_set from '../utils/add_to_set';\nimport can_change from '../utils/can_change';\n"
}
~~~

**Result 29**

~~~
Edited /testbed/src/compiler/compile/render_dom/index.ts (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; (npm run build 2>&1 | grep -i \"error\\|created\"); npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -A60 \" passing\" /tmp/out.txt; grep -E \"(✓|[0-9]\\)).*reactive-(function-decl|class|exported)\" /tmp/out.txt; git status --short",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 28.2s
created index.mjs, index.js in 28ms
created animate/index.mjs, animate/index.js in 37ms
created easing/index.mjs, easing/index.js in 97ms
created internal/index.mjs, internal/index.js in 368ms
created motion/index.mjs, motion/index.js in 44ms
created store/index.mjs, store/index.js in 21ms
created transition/index.mjs, transition/index.js in 17ms
created compiler.js in 1.3s
  2354 passing (12s)
  39 pending
  4 failing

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

  3) runtime
       reactive-function-declaration-reassigned-hoistable :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<button>bar\n' +
  'bar</button><button>twice</button><button>foo\n' +
  'foo</button><button>twice</button>'

should loosely deep-equal

'<button>barbar\n' +
  'bar</button><button>twice</button><button>foofoo\n' +
  'foo</button><button>twice</button>'
      + expected - actual

      -<button>bar
      -bar</button><button>twice</button><button>foo
      +<button>barbar
      +bar</button><button>twice</button><button>foofoo
       foo</button><button>twice</button>

      at Function.assert.htmlEqual (test/helpers.js:142:10)
      at Object.test (test/runtime/samples/reactive-function-declaration-reassigned-hoistable/_config.js:24:10)

  4) runtime
       reactive-function-declaration-reassigned-hoistable (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)



    ✓ reactive-class-declaration-reassigned
    ✓ reactive-class-declaration-reassigned (with hydration)
    ✓ reactive-exported-function-reassigned
    ✓ reactive-exported-function-reassigned (with hydration)
    ✓ reactive-function-declaration-mutated
    ✓ reactive-function-declaration-mutated (with hydration)
    ✓ reactive-function-declaration-reassigned
    ✓ reactive-function-declaration-reassigned (with hydration)
    3) reactive-function-declaration-reassigned-hoistable
    4) reactive-function-declaration-reassigned-hoistable (with hydration)
    ✓ reactive-function-declaration-reassigned-timeout  (1109ms)
    ✓ reactive-function-declaration-reassigned-timeout (with hydration) (1105ms)
    ✓ reactive-class-declaration-reassigned
    ✓ reactive-exported-function-reassigned
    ✓ reactive-function-declaration-mutated
    ✓ reactive-function-declaration-reassigned
    ✓ reactive-function-declaration-reassigned-hoistable
    ✓ reactive-function-declaration-reassigned-timeout
 M package-lock.json
 M package.json
 M src/compiler/compile/Component.ts
 M src/compiler/compile/render_dom/index.ts
?? src/compiler/compile/utils/can_change.ts
?? test/runtime/samples/reactive-class-declaration-reassigned/
?? test/runtime/samples/reactive-exported-function-reassigned/
?? test/runtime/samples/reactive-function-declaration-mutated/
?? test/runtime/samples/reactive-function-declaration-reassigned-hoistable/
?? test/runtime/samples/reactive-function-declaration-reassigned-timeout/
?? test/runtime/samples/reactive-function-declaration-reassigned/

~~~

**Solver note**

~~~
The reassignment test passes; the last failure is my wrong expectation, since hand-assigning a `$:` value also invalidates it, so I'll switch to a separate variable and check `let` the same way.


~~~

#### 31. edit

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/Widget.svelte",
 "old": "\t$: value = get();\n</script>\n\n<button on:click={() => get = () => 'bar'}>{value} {get()}</button>\n<button on:click={() => value = get_twice()}>twice</button>",
 "new": "\tlet twice = 'twice';\n\n\t$: value = get();\n</script>\n\n<button on:click={() => get = () => 'bar'}>{value} {get()}</button>\n<button on:click={() => twice = get_twice()}>{twice}</button>"
}
~~~

**Result 31**

~~~
Edited /testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/Widget.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. edit

~~~
{
 "path": "/testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/_config.js",
 "old": "\t\t\t<button>barbar bar</button>\n\t\t\t<button>twice</button>\n\t\t\t<button>foofoo foo</button>\n\t\t\t<button>twice</button>",
 "new": "\t\t\t<button>bar bar</button>\n\t\t\t<button>barbar</button>\n\t\t\t<button>foo foo</button>\n\t\t\t<button>foofoo</button>"
}
~~~

**Result 32**

~~~
Edited /testbed/test/runtime/samples/reactive-function-declaration-reassigned-hoistable/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -A6 \" passing\" /tmp/out.txt; grep -E \"^ +[0-9]+\\) \" /tmp/out.txt\nnode -e \"\nconst {compile}=require('./compiler.js');\nconst gen=(d)=>{const c=compile('<script>'+d+'; \\$: value = get(); function set(){ value = 1 }</script><button on:click={set} on:blur={()=>get=()=>2}>{value}</button>').js.code;return c.slice(c.indexOf('function instance'),c.indexOf('class Component'))};\nconsole.log(gen('let get = () => 1'));console.log(gen('function get(){return 1}'));\nconsole.log(compile('<script>function get(){return 1} \\$: value = get();</script>{value}').js.code.split('function get')[1]);\n\"; npx eslint src/compiler --ext .ts 2>&1 | tail -8; git diff src",
 "timeout_s": 600
}
~~~

**Result 33**

~~~
exit code 0, 21.9s
  2356 passing (11s)
  39 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
    1) "before all" hook for "custom-method"
    2) "after all" hook for "props"
  1) custom-elements
  2) custom-elements
function instance($$self, $$props, $$invalidate) {
	let get = () => 1; function set(){ $$invalidate('value', value = 1) }

	function blur_handler() {
		const $$result = get=()=>2;
		$$invalidate('get', get);
		return $$result;
	}

	let value;

	$$self.$$.update = ($$dirty = { get: 1 }) => {
		if ($$dirty.get) { $$invalidate('value', value = get()); }
	};

	return { get, set, value, blur_handler };
}


function instance($$self, $$props, $$invalidate) {
	function get(){return 1}; function set(){ $$invalidate('value', value = 1) }

	function blur_handler() {
		const $$result = get=()=>2;
		$$invalidate('get', get);
		return $$result;
	}

	let value;

	$$self.$$.update = ($$dirty = { get: 1 }) => {
		if ($$dirty.get) { $$invalidate('value', value = get()); }
	};

	return { get, set, value, blur_handler };
}


(){return 1}

function instance($$self, $$props, $$invalidate) {
	let value;

	$$invalidate('value', value = get());

	return { value };
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, []);
	}
}

export default Component;
diff --git a/src/compiler/compile/Component.ts b/src/compiler/compile/Component.ts
index 355ad0c4..02be9a3d 100644
--- a/src/compiler/compile/Component.ts
+++ b/src/compiler/compile/Component.ts
@@ -24,6 +24,7 @@ import unwrap_parens from './utils/unwrap_parens';
 import Slot from './nodes/Slot';
 import { Node as ESTreeNode } from 'estree';
 import add_to_set from './utils/add_to_set';
+import can_change from './utils/can_change';

 interface ComponentOptions {
    namespace?: string;
@@ -1043,6 +1044,10 @@ export default class Component {
                fn_declaration = fn_declaration.declaration;
            }

+			// a function that is reassigned or mutated is instance state
+			const { reassigned, mutated } = var_lookup.get(fn_declaration.id.name);
+			if (reassigned || mutated) return false;
+
            const instance_scope = this.instance_scope;
            let scope = this.instance_scope;
            const map = this.instance_scope_map;
@@ -1158,10 +1163,9 @@ export default class Component {
                                const owner = scope.find_owner(name);
                                const variable = component.var_lookup.get(name);
                                if (variable) variable.is_reactive_dependency = true;
-								const is_writable_or_mutated = variable && (variable.writable || variable.mutated);
                                if (
                                    (!owner || owner === component.instance_scope) &&
-									(name[0] === '$' || is_writable_or_mutated)
+									(name[0] === '$' || can_change(variable))
                                ) {
                                    dependencies.add(name);
                                }
diff --git a/src/compiler/compile/render_dom/index.ts b/src/compiler/compile/render_dom/index.ts
index 52006e4d..d9a2ab67 100644
--- a/src/compiler/compile/render_dom/index.ts
+++ b/src/compiler/compile/render_dom/index.ts
@@ -7,6 +7,7 @@ import { CompileOptions } from '../../interfaces';
 import { walk } from 'estree-walker';
 import { stringify_props } from '../utils/stringify_props';
 import add_to_set from '../utils/add_to_set';
+import can_change from '../utils/can_change';
 import get_object from '../utils/get_object';
 import { extract_names } from '../utils/scope';
 import { nodes_match } from '../../utils/nodes_match';
@@ -363,10 +364,7 @@ export default function dom(
                const uses_props = !!dependencies.find(n => n === '$$props');

                const condition = !uses_props && dependencies
-					.filter(n => {
-						const variable = component.var_lookup.get(n);
-						return variable && (variable.writable || variable.mutated);
-					})
+					.filter(n => can_change(component.var_lookup.get(n)))
                    .map(n => `$$dirty.${n}`).join(' || ');

                let snippet = `[✂${d.node.body.start}-${d.node.end}✂]`;

~~~

**Assistant**

~~~
Reassigning a function declared with a `function` statement now re-runs any `$:` block that uses it. The issue's snippet goes from `foo` to `bar` when the timeout fires.

**Cause**
- **Not tracked:** `$:` blocks only tracked `let`/`var` variables and mutated ones. A function declaration was treated as constant, so its block ran once and never again.
- **Moved to module scope:** a function that used no instance state was hoisted out of the component even if it was reassigned. The reassignment then triggered no update and affected every instance of the component.

**Fix**
- A new helper, `src/compiler/compile/utils/can_change.ts`, decides whether a variable can change: it is writable, mutated or reassigned. `Component.ts` and `render_dom/index.ts` both use it now, replacing their duplicate checks.
- Functions that are reassigned or mutated are no longer hoisted. Neither are functions that call them.

The compiled output for a reassigned function now matches what the same code produces with `let`. Functions that are never reassigned or mutated are still hoisted and run once, as before.

The same rule also fixes two cases the issue doesn't mention: reassigned `class` declarations, and setting a property on a function (`fn.label = 'x'`).

**Tests**
- I added six runtime samples:
  - the issue's snippet as written
  - a version triggered by a function call instead of a timer
  - hoistable functions with two component instances
  - exported functions
  - mutated functions
  - classes
- After a rebuild, 2,356 tests pass, including all the new ones.
- The only two failures are the `custom-elements` setup and teardown hooks. They failed before my change too, because Chrome can't start in this container (`libXss.so.1` is missing), so the custom-element tests did not run.
~~~

Session completed.
