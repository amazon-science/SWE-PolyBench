# sveltejs__svelte-3151

Local evaluation result: resolved.

Submitted patch SHA-256: `c07d28459973467720284ec87d9188a7e5d728f0e287dd8d00cad7f3f2f96803`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short; grep -n '"scripts"' -A25 package.json; cat src/compiler/compile/nodes/shared/Expression.ts; ls test/runtime/samples | grep -iE "func|method|shorthand|hoist|inline"
~~~

#### 2. bash

~~~
cd /testbed; grep -rnE "FunctionExpression|ArrowFunction" src --include=*.ts; head -30 CHANGELOG.md; cat src/compiler/compile/utils/scope.ts; ls; cat mocharc* .mocharc* 2>/dev/null
~~~

**Result 1**

~~~
exit code 0, 1.4s
f341befa lint
af0bfe4a -> v3.6.3
0a14009f Merge pull request #3149 from Conduitry/preprocess-attribute-parsing-fix
 M package-lock.json
 M package.json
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
import Component from '../../Component';
import { walk } from 'estree-walker';
import is_reference from 'is-reference';
import flatten_reference from '../../utils/flatten_reference';
import { create_scopes, Scope, extract_names } from '../../utils/scope';
import { Node } from '../../../interfaces';
import { globals , sanitize } from '../../../utils/names';
import deindent from '../../utils/deindent';
import Wrapper from '../../render_dom/wrappers/shared/Wrapper';

import TemplateScope from './TemplateScope';
import get_object from '../../utils/get_object';
import { nodes_match } from '../../../utils/nodes_match';
import Block from '../../render_dom/Block';
import { INode } from '../interfaces';
import is_dynamic from '../../render_dom/wrappers/shared/is_dynamic';

const binary_operators: Record<string, number> = {
	'**': 15,
	'*': 14,
	'/': 14,
	'%': 14,
	'+': 13,
	'-': 13,
	'<<': 12,
	'>>': 12,
	'>>>': 12,
	'<': 11,
	'<=': 11,
	'>': 11,
	'>=': 11,
	in: 11,
	instanceof: 11,
	'==': 10,
	'!=': 10,
	'===': 10,
	'!==': 10,
	'&': 9,
	'^': 8,
	'|': 7
};

const logical_operators: Record<string, number> = {
	'&&': 6,
	'||': 5
};

const precedence: Record<string, (node?: Node) => number> = {
	Literal: () => 21,
	Identifier: () => 21,
	ParenthesizedExpression: () => 20,
	MemberExpression: () => 19,
	NewExpression: () => 19, // can be 18 (if no args) but makes no practical difference
	CallExpression: () => 19,
	UpdateExpression: () => 17,
	UnaryExpression: () => 16,
	BinaryExpression: (node: Node) => binary_operators[node.operator],
	LogicalExpression: (node: Node) => logical_operators[node.operator],
	ConditionalExpression: () => 4,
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
						if (!function_expression) {
							dependencies.add(name);
						}
					} else if (template_scope.names.has(name)) {
						expression.uses_context = true;

						contextual_dependencies.add(name);

						if (!lazy) {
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
			if (name === '$$props') return true;

			const variable = this.component.var_lookup.get(name);
			return is_dynamic(variable);
		});
	}

	get_precedence() {
		return this.node.type in precedence ? precedence[this.node.type](this.node) : 0;
	}

	// TODO move this into a render-dom wrapper?
	render(block?: Block) {
		if (this.rendered) return this.rendered;

		const {
			component,
			declarations,
			scope_map: map,
			template_scope,
			owner,
			is_synthetic
		} = this;
		let scope = this.scope;

		const { code } = component;

		let function_expression;
		let pending_assignments = new Set();

		let dependencies: Set<string>;
		let contextual_dependencies: Set<string>;

		// rewrite code as appropriate
		walk(this.node, {
			enter(node: any, parent: any, key: string) {
				// don't manipulate shorthand props twice
				if (key === 'value' && parent.shorthand) return;

				code.addSourcemapLocation(node.start);
				code.addSourcemapLocation(node.end);

				if (map.has(node)) {
					scope = map.get(node);
				}

				if (is_reference(node, parent)) {
					const { name, nodes } = flatten_reference(node);

					if (scope.has(name)) return;
					if (globals.has(name) && !component.var_lookup.has(name)) return;

					if (function_expression) {
						if (template_scope.names.has(name)) {
							contextual_dependencies.add(name);

							template_scope.dependencies_for_name.get(name).forEach(dependency => {
								dependencies.add(dependency);
							});
						} else {
							dependencies.add(name);
							component.add_reference(name);
						}
					} else if (!is_synthetic && is_contextual(component, template_scope, name)) {
						code.prependRight(node.start, key === 'key' && parent.shorthand
							? `${name}: ctx.`
							: 'ctx.');
					}

					if (node.type === 'MemberExpression') {
						nodes.forEach(node => {
							code.addSourcemapLocation(node.start);
							code.addSourcemapLocation(node.end);
						});
					}

					this.skip();
				}

				if (function_expression) {
					if (node.type === 'AssignmentExpression') {
						const names = node.left.type === 'MemberExpression'
							? [get_object(node.left).name]
							: extract_names(node.left);

						if (node.operator === '=' && nodes_match(node.left, node.right)) {
							const dirty = names.filter(name => {
								return !scope.declarations.has(name);
							});

							if (dirty.length) component.has_reactive_assignments = true;

							code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
						} else {
							names.forEach(name => {
								if (scope.declarations.has(name)) return;

								const variable = component.var_lookup.get(name);
								if (variable && variable.hoistable) return;

								pending_assignments.add(name);
							});
						}
					} else if (node.type === 'UpdateExpression') {
						const { name } = get_object(node.argument);

						if (scope.declarations.has(name)) return;

						const variable = component.var_lookup.get(name);
						if (variable && variable.hoistable) return;

						pending_assignments.add(name);
					}
				} else {
					if (node.type === 'AssignmentExpression') {
						// TODO should this be a warning/error? `<p>{foo = 1}</p>`
					}

					if (node.type === 'FunctionExpression' || node.type === 'ArrowFunctionExpression') {
						function_expression = node;
						dependencies = new Set();
						contextual_dependencies = new Set();
					}
				}
			},

			leave(node: Node, parent: Node) {
				if (map.has(node)) scope = scope.parent;

				if (node === function_expression) {
					if (pending_assignments.size > 0) {
						if (node.type !== 'ArrowFunctionExpression') {
							// this should never happen!
							throw new Error(`Well that's odd`);
						}

						// TOOD optimisation — if this is an event handler,
						// the return value doesn't matter
					}

					const name = component.get_unique_name(
						sanitize(get_function_name(node, owner))
					);

					const args = contextual_dependencies.size > 0
						? [`{ ${Array.from(contextual_dependencies).join(', ')} }`]
						: [];

					let original_params;

					if (node.params.length > 0) {
						original_params = code.slice(node.params[0].start, node.params[node.params.length - 1].end);
						args.push(original_params);
					}

					let body = code.slice(node.body.start, node.body.end).trim();
					if (node.body.type !== 'BlockStatement') {
						if (pending_assignments.size > 0) {
							const dependencies = new Set();
							pending_assignments.forEach(name => {
								if (template_scope.names.has(name)) {
									template_scope.dependencies_for_name.get(name).forEach(dependency => {
										dependencies.add(dependency);
									});
								} else {
									dependencies.add(name);
								}
							});

							const insert = Array.from(dependencies).map(name => component.invalidate(name)).join('; ');
							pending_assignments = new Set();

							component.has_reactive_assignments = true;

							body = deindent`
								{
									const $$result = ${body};
									${insert};
									return $$result;
								}
							`;
						} else {
							body = `{\n\treturn ${body};\n}`;
						}
					}

					const fn = deindent`
						function ${name}(${args.join(', ')}) ${body}
					`;

					if (dependencies.size === 0 && contextual_dependencies.size === 0) {
						// we can hoist this out of the component completely
						component.fully_hoisted.push(fn);
						code.overwrite(node.start, node.end, name);

						component.add_var({
							name,
							internal: true,
							hoistable: true,
							referenced: true
						});
					}

					else if (contextual_dependencies.size === 0) {
						// function can be hoisted inside the component init
						component.partly_hoisted.push(fn);
						code.overwrite(node.start, node.end, `ctx.${name}`);

						component.add_var({
							name,
							internal: true,
							referenced: true
						});
					}

					else {
						// we need a combo block/init recipe
						component.partly_hoisted.push(fn);
						code.overwrite(node.start, node.end, name);

						component.add_var({
							name,
							internal: true,
							referenced: true
						});

						declarations.push(deindent`
							function ${name}(${original_params ? '...args' : ''}) {
								return ctx.${name}(ctx${original_params ? ', ...args' : ''});
							}
						`);
					}

					function_expression = null;
					dependencies = null;
					contextual_dependencies = null;
				}

				if (/Statement/.test(node.type)) {
					if (pending_assignments.size > 0) {
						const has_semi = code.original[node.end - 1] === ';';

						const insert = (
							(has_semi ? ' ' : '; ') +
							Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ')
						);

						if (/^(Break|Continue|Return)Statement/.test(node.type)) {
							if (node.argument) {
								code.overwrite(node.start, node.argument.start, `var $$result = `);
								code.appendLeft(node.argument.end, `${insert}; return $$result`);
							} else {
								code.prependRight(node.start, `${insert}; `);
							}
						} else if (parent && /(If|For(In|Of)?|While)Statement/.test(parent.type) && node.type !== 'BlockStatement') {
							code.prependRight(node.start, '{ ');
							code.appendLeft(node.end, `${insert}; }`);
						} else {
							code.appendLeft(node.end, `${insert};`);
						}

						component.has_reactive_assignments = true;
						pending_assignments = new Set();
					}
				}
			}
		});

		if (declarations.length > 0) {
			block.maintain_context = true;
			declarations.forEach(declaration => {
				block.builders.init.add_block(declaration);
			});
		}

		return this.rendered = `[✂${this.node.start}-${this.node.end}✂]`;
	}
}

function get_function_name(_node, parent) {
	if (parent.type === 'EventHandler') {
		return `${parent.name}_handler`;
	}

	if (parent.type === 'Action') {
		return `${parent.name}_function`;
	}

	return 'func';
}

function is_contextual(component: Component, scope: TemplateScope, name: string) {
	if (name === '$$props') return true;

	// if it's a name below root scope, it's contextual
	if (!scope.is_top_level(name)) return true;

	const variable = component.var_lookup.get(name);

	// hoistables, module declarations, and imports are non-contextual
	if (!variable || variable.hoistable) return false;

	// assume contextual
	return true;
}
action-function
attribute-dynamic-shorthand
await-then-shorthand
component-data-dynamic-shorthand
component-shorthand-import
component-template-inline-mutation
custom-method
default-data-function
each-block-function
event-handler-event-methods
event-handler-hoisted
event-handler-shorthand-component
event-handler-shorthand-dynamic-component
event-handler-shorthand-sanitized
event-handler-this-methods
export-function-hoisting
function-hoisting
function-in-expression
inline-expressions
reactive-function
reactive-function-inline
reactive-value-function-hoist
reactive-value-function-hoist-b
reactive-values-function-dependency
svg-child-component-declared-namespace-shorthand

~~~

**Result 2**

~~~
exit code 1, 0.5s
src/compiler/compile/render_dom/index.ts:224:					if (node.type === 'ArrowFunctionExpression') {
src/compiler/compile/nodes/EventHandler.ts:27:			if (/FunctionExpression/.test(info.expression.type) && info.expression.params.length === 0) {
src/compiler/compile/nodes/shared/Expression.ts:122:				if (!function_expression && /FunctionExpression/.test(node.type)) {
src/compiler/compile/nodes/shared/Expression.ts:330:					if (node.type === 'FunctionExpression' || node.type === 'ArrowFunctionExpression') {
src/compiler/compile/nodes/shared/Expression.ts:343:						if (node.type !== 'ArrowFunctionExpression') {
# Svelte changelog

## 3.6.3

* Fix await block mounting inside removed if block ([#1496](https://github.com/sveltejs/svelte/issues/1496))
* Update when element references are removed ([#2034](https://github.com/sveltejs/svelte/issues/2034))
* Don't attempt to serialize non-string values in server-rendered bindings ([#2135](https://github.com/sveltejs/svelte/issues/2135))
* Recognise dependencies in function expressions ([#2693](https://github.com/sveltejs/svelte/issues/2693))
* Scope pseudo-class selectors without class/type ([#1705](https://github.com/sveltejs/svelte/issues/1705))
* Allow nested at-rules ([#3135](https://github.com/sveltejs/svelte/issues/3135))
* Allow attributes to contain `=` characters ([#3149](https://github.com/sveltejs/svelte/pull/3149))

## 3.6.2

* Fix placement of each-else block ([#2917](https://github.com/sveltejs/svelte/issues/2917))
* Make context accessible to `bind:this` ([#2806](https://github.com/sveltejs/svelte/issues/2806))
* Pass hoisted values to slots ([#2586](https://github.com/sveltejs/svelte/issues/2586))

## 3.6.1

* Fix escaping of `@` in dev mode debug filename ([#3114](https://github.com/sveltejs/svelte/pull/3114))

## 3.6.0

* Add `innerHTML` and `textContent` bindings for `contenteditable` elements ([#2996](https://github.com/sveltejs/svelte/pull/2996))
* Fix destructuring assignments where targets are member expressions ([#3092](https://github.com/sveltejs/svelte/issues/3092))
* Deconflict with used globals ([#2963](https://github.com/sveltejs/svelte/pull/2963))
* Always run `onDestroy` functions, not just for detaching components ([#3058](https://github.com/sveltejs/svelte/issues/3058))
* Fix scope analysis around catch clauses ([#3064](https://github.com/sveltejs/svelte/issues/3064))
* Add error constructors to known globals ([#3064](https://github.com/sveltejs/svelte/issues/3064))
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
CHANGELOG.md
LICENSE
README.md
animate
appveyor.yml
banner.png
compiler.d.ts
compiler.js
compiler.js.map
easing
index.js
index.mjs
internal
mocha.coverage.opts
mocha.opts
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

~~~

#### 3. bash

~~~
cd /testbed; grep -rnE "\.\.\.args|fully_hoisted|partly_hoisted" src test --include=*.ts --include=*.js | grep -v "/_actual\|bundle" | head -30; ls test/js/samples | head -80; grep -rn "snip\b\|\.render(" src/compiler/compile/render_ssr src/compiler/compile/utils| head -40; cat src/compiler/compile/utils/snip.ts; cat node_modules/is-reference/dist/is-reference.js; for d in function-in-expression event-handler-shorthand-dynamic-component component-shorthand-import; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; cat mocha.opts
~~~

**Result 3**

~~~
exit code 0, 1.0s
src/runtime/internal/utils.ts:86:	return function(this: any, ...args) {
src/runtime/internal/utils.ts:89:		fn.call(this, ...args);
src/runtime/internal/ssr.ts:10:	const attributes = Object.assign({}, ...args);
src/compiler/preprocess/index.ts:47:	str.replace(re, (...args) => {
src/compiler/preprocess/index.ts:49:			func(...args).then(
src/compiler/compile/render_dom/index.ts:294:		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}
src/compiler/compile/render_dom/index.ts:325:		component.partly_hoisted.length > 0 ||
src/compiler/compile/render_dom/index.ts:429:				${component.partly_hoisted.length > 0 && component.partly_hoisted.join('\n\n')}
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:325:			component.partly_hoisted.push(body);
src/compiler/compile/render_dom/wrappers/Window.ts:127:			component.partly_hoisted.push(deindent`
src/compiler/compile/render_dom/wrappers/Window.ts:171:			component.partly_hoisted.push(deindent`
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:45:		component.partly_hoisted.push(deindent`
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:85:	component.partly_hoisted.push(deindent`
src/compiler/compile/render_dom/wrappers/Element/index.ts:481:			this.renderer.component.partly_hoisted.push(deindent`
src/compiler/compile/render_ssr/index.ts:148:		${component.fully_hoisted.length > 0 && component.fully_hoisted.join('\n\n')}
src/compiler/compile/Component.ts:98:	partly_hoisted: string[] = [];
src/compiler/compile/Component.ts:99:	fully_hoisted: string[] = [];
src/compiler/compile/Component.ts:1011:					this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
src/compiler/compile/Component.ts:1105:				this.fully_hoisted.push(`[✂${node.start}-${node.end}✂]`);
src/compiler/compile/nodes/EventHandler.ts:53:			component.partly_hoisted.push(deindent`
src/compiler/compile/nodes/shared/Expression.ts:404:						component.fully_hoisted.push(fn);
src/compiler/compile/nodes/shared/Expression.ts:417:						component.partly_hoisted.push(fn);
src/compiler/compile/nodes/shared/Expression.ts:429:						component.partly_hoisted.push(fn);
src/compiler/compile/nodes/shared/Expression.ts:439:							function ${name}(${original_params ? '...args' : ''}) {
src/compiler/compile/nodes/shared/Expression.ts:440:								return ctx.${name}(ctx${original_params ? ', ...args' : ''});
test/custom-elements/index.js:108:			page.on('console', (type, ...args) => {
test/custom-elements/index.js:109:				console[type](...args);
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
debug-empty
debug-foo
debug-foo-bar-baz-things
debug-hoisted
debug-ssr-foo
deconflict-builtins
deconflict-globals
dev-warning-missing-data-computed
do-use-dataset
dont-invalidate-this
dont-use-dataset-in-legacy
dont-use-dataset-in-svg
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
input-files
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
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:3:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:17:	return '${@escape(' + snip(chunk) + ')}';
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:30:		return snip(chunk);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:44:		const snippet = snip(binding.expression);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:59:						return snip(attribute.expression);
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:81:				? `((${snip(node.expression)}) || @missing_component)`
src/compiler/compile/render_ssr/handlers/InlineComponent.ts:98:		renderer.render(node.children, Object.assign({}, options, {
src/compiler/compile/render_ssr/handlers/Slot.ts:15:	renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/EachBlock.ts:1:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/EachBlock.ts:6:	const snippet = snip(node.expression);
src/compiler/compile/render_ssr/handlers/EachBlock.ts:17:	renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/EachBlock.ts:24:		renderer.render(node.else.children, options);
src/compiler/compile/render_ssr/handlers/IfBlock.ts:1:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/IfBlock.ts:5:	const snippet = snip(node.expression);
src/compiler/compile/render_ssr/handlers/IfBlock.ts:9:	renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/IfBlock.ts:14:		renderer.render(node.else.children, options);
src/compiler/compile/render_ssr/handlers/Title.ts:7:	renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/Tag.ts:1:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/Tag.ts:4:	const snippet = snip(node.expression);
src/compiler/compile/render_ssr/handlers/HtmlTag.ts:1:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/HtmlTag.ts:6:	renderer.append('${' + snip(node.expression) + '}');
src/compiler/compile/render_ssr/handlers/AwaitBlock.ts:2:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/AwaitBlock.ts:8:	renderer.render(node.pending.children, options);
src/compiler/compile/render_ssr/handlers/AwaitBlock.ts:12:	renderer.render(node.then.children, options);
src/compiler/compile/render_ssr/handlers/AwaitBlock.ts:14:	const snippet = snip(node.expression);
src/compiler/compile/render_ssr/handlers/Head.ts:7:	renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/Element.ts:4:import { snip } from '../../utils/snip';
src/compiler/compile/render_ssr/handlers/Element.ts:88:		const snippet = expression ? snip(expression) : `ctx${quote_prop_if_necessary(name)}`;
src/compiler/compile/render_ssr/handlers/Element.ts:99:				args.push(snip(attribute.expression));
src/compiler/compile/render_ssr/handlers/Element.ts:111:					args.push(`{ ${quote_name_if_necessary(attribute.name)}: ${snip(attribute.chunks[0])} }`);
src/compiler/compile/render_ssr/handlers/Element.ts:133:				opening_tag += '${' + snip(attribute.chunks[0]) + ' ? " ' + attribute.name + '" : "" }';
src/compiler/compile/render_ssr/handlers/Element.ts:139:				const snippet = snip(attribute.chunks[0]);
src/compiler/compile/render_ssr/handlers/Element.ts:158:			node_contents = snip(expression);
src/compiler/compile/render_ssr/handlers/Element.ts:161:			const snippet = snip(expression);
src/compiler/compile/render_ssr/handlers/Element.ts:164:			const snippet = snip(expression);
src/compiler/compile/render_ssr/handlers/Element.ts:180:			renderer.render(node.children, options);
src/compiler/compile/render_ssr/handlers/Element.ts:186:		renderer.render(node.children, options);
src/compiler/compile/render_ssr/index.ts:19:	renderer.render(trim(component.fragment.children), Object.assign({
src/compiler/compile/render_ssr/index.ts:26:		component.stylesheet.render(options.filename, true);
src/compiler/compile/utils/snip.ts:1:export function snip(expression) {
export function snip(expression) {
	return `[✂${expression.node.start}-${expression.node.end}✂]`;
}(function (global, factory) {
	typeof exports === 'object' && typeof module !== 'undefined' ? module.exports = factory() :
	typeof define === 'function' && define.amd ? define(factory) :
	(global = global || self, global.isReference = factory());
}(this, function () { 'use strict';

	function isReference(node, parent) {
	    if (node.type === 'MemberExpression') {
	        return !node.computed && isReference(node.object, node);
	    }
	    if (node.type === 'Identifier') {
	        // the only time we could have an identifier node without a parent is
	        // if it's the entire body of a function without a block statement –
	        // i.e. an arrow function expression like `a => a`
	        if (!parent)
	            return true;
	        if (parent.type === 'MemberExpression')
	            return parent.computed || node === parent.object;
	        if (parent.type === 'MethodDefinition')
	            return parent.computed;
	        // disregard the `bar` in `{ bar: foo }`, but keep it in `{ [bar]: foo }`
	        if (parent.type === 'Property')
	            return parent.computed || node === parent.value;
	        // disregard the `bar` in `export { foo as bar }`
	        if (parent.type === 'ExportSpecifier' && node !== parent.local)
	            return false;
	        // disregard the foo in `foo: bar`
	        if (parent.type === 'LabeledStatement')
	            return false;
	        return true;
	    }
	    return false;
	}

	return isReference;

}));
== test/runtime/samples/function-in-expression/_config.js
export default {
	props: {
		numbers: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
	},

	html: '1, 3, 5, 7, 9',

	test({ assert, component, target }) {
		component.numbers = [10, 11, 12, 13, 14, 15, 16];

		assert.htmlEqual(target.innerHTML, `11, 13, 15`);
	}
};== test/runtime/samples/function-in-expression/main.svelte
<script>
	export let numbers;
</script>

{numbers.filter(x => x % 2).join(', ')}== test/runtime/samples/event-handler-shorthand-dynamic-component/Widget.svelte
<script>
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();
</script>

<button on:click='{() => dispatch("foo", { answer: 42 })}'>click me</button>== test/runtime/samples/event-handler-shorthand-dynamic-component/_config.js
export default {
	html: `
		<button>click me</button>
	`,

	test({ assert, component, target, window }) {
		const button = target.querySelector('button');
		const event = new window.MouseEvent('click');

		let answer;
		component.$on('foo', event => {
			answer = event.detail.answer;
		});

		button.dispatchEvent(event);
		assert.equal(answer, 42);
	}
};
== test/runtime/samples/event-handler-shorthand-dynamic-component/main.svelte
<script>
	import Widget from './Widget.svelte';
</script>

<svelte:component this={Widget} on:foo/>
== test/runtime/samples/component-shorthand-import/Widget.svelte
<p>This is the widget.</p>== test/runtime/samples/component-shorthand-import/_config.js
export default {
	html: `<p>This is the widget.</p>`,
};
== test/runtime/samples/component-shorthand-import/main.svelte
<script>
	import Widget from './Widget.svelte';
</script>

<Widget/>test/test.js
~~~

#### 4. bash

~~~
cd /testbed; git status --short --ignored | head -20; sed -n 195,300p src/compiler/compile/render_dom/index.ts; git log --oneline -5 -- src/compiler/compile/nodes/shared/Expression.ts; git show --stat HEAD~1 | head; sed -n 1,200p test/runtime/index.js; cat src/compiler/compile/nodes/EventHandler.ts
~~~

**Result 4**

~~~
exit code 0, 0.8s
 M package-lock.json
 M package.json
!! animate/
!! compiler.d.ts
!! compiler.js
!! compiler.js.map
!! easing/
!! index.js
!! index.mjs
!! internal/
!! motion/
!! node_modules/
!! src/compiler/compile/internal_exports.ts
!! store/
!! transition/
!! types/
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

			const subscribe = component.helper('subscribe');

			let insert = `${subscribe}($$self, ${name}, $${callback})`;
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

7a11b753 on second thoughts
91aabf5f distinguish between lazy and non-lazy expressions - fixes #2693
b2d9da34 Pass hoisted values through to slots (#3124)
80ebdc17 rename kebab-case files - supercedes #2890
caebe0de Introduce ESLint to svelte sources (#2958)
commit af0bfe4a16f407188aabd7ba1276d64739464e81
Author: [author removed]
Date:   Mon Jul 1 21:23:16 2019 -0400

    -> v3.6.3

 CHANGELOG.md | 10 ++++++++++
 package.json |  2 +-
 2 files changed, 11 insertions(+), 1 deletion(-)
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

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} ${hydrate ? '(with hydration)' : ''}`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			unhandled_rejection = null;

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

			const cwd = path.resolve(`test/runtime/samples/${dir}`);

			compileOptions = config.compileOptions || {};
			compileOptions.sveltePath = sveltePath;
			compileOptions.hydratable = hydrate;
			compileOptions.immutable = config.immutable;
			compileOptions.accessors = 'accessors' in config ? config.accessors : true;

			Object.keys(require.cache)
				.filter(x => x.endsWith('.svelte'))
				.forEach(file => {
					delete require.cache[file];
				});

			let mod;
			let SvelteComponent;

			let unintendedError = null;

			const window = env();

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
							cb();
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

					const target = window.document.querySelector("main");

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
						throw new Error("Expected a runtime error");
					}

					if (config.warnings) {
						assert.deepEqual(warnings, config.warnings);
					} else if (warnings.length) {
						unintendedError = true;
						throw new Error("Received unexpected warnings");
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
							raf
						})).then(() => {
							component.$destroy();

							if (unhandled_rejection) {
								throw unhandled_rejection;
							}
						});
					} else {
						component.$destroy();
						assert.htmlEqual(target.innerHTML, "");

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
							assert.equal(config.error, err.message);
						}
					} else {
						failed.add(dir);
						showOutput(cwd, compileOptions, compile); // eslint-disable-line no-console
						throw err;
					}
				})
				.then(() => {
import Node from './shared/Node';
import Expression from './shared/Expression';
import Component from '../Component';
import deindent from '../utils/deindent';
import Block from '../render_dom/Block';
import { sanitize } from '../../utils/names';

export default class EventHandler extends Node {
	type: 'EventHandler';
	name: string;
	modifiers: Set<string>;
	expression: Expression;
	handler_name: string;
	uses_context = false;
	can_make_passive = false;

	constructor(component: Component, parent, template_scope, info) {
		super(component, parent, template_scope, info);

		this.name = info.name;
		this.modifiers = new Set(info.modifiers);

		if (info.expression) {
			this.expression = new Expression(component, this, template_scope, info.expression, true);
			this.uses_context = this.expression.uses_context;

			if (/FunctionExpression/.test(info.expression.type) && info.expression.params.length === 0) {
				// TODO make this detection more accurate — if `event.preventDefault` isn't called, and
				// `event` is passed to another function, we can make it passive
				this.can_make_passive = true;
			} else if (info.expression.type === 'Identifier') {
				let node = component.node_for_declaration.get(info.expression.name);

				if (node && node.type === 'VariableDeclaration') {
					// for `const handleClick = () => {...}`, we want the [arrow] function expression node
					const declarator = node.declarations.find(d => d.id.name === info.expression.name);
					node = declarator && declarator.init;
				}

				if (node && /Function/.test(node.type) && node.params.length === 0) {
					this.can_make_passive = true;
				}
			}
		} else {
			const name = component.get_unique_name(`${sanitize(this.name)}_handler`);

			component.add_var({
				name,
				internal: true,
				referenced: true
			});

			component.partly_hoisted.push(deindent`
				function ${name}(event) {
					@bubble($$self, event);
				}
			`);

			this.handler_name = name;
		}
	}

	// TODO move this? it is specific to render-dom
	render(block: Block) {
		if (this.expression) return this.expression.render(block);

		// this.component.add_reference(this.handler_name);
		return `ctx.${this.handler_name}`;
	}
}

~~~

**Assistant**

~~~
Before touching the source I'll add the test samples: the issue's two examples, then the sibling forms.
~~~

#### 5. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template/Greeter.svelte",
 "content": "<script>\n\texport let thing;\n</script>\n\n<p>{thing.getName()}</p>\n"
}
~~~

**Result 5**

~~~
Created test/runtime/samples/shorthand-method-in-template/Greeter.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template/main.svelte",
 "content": "<script>\n\timport Greeter from './Greeter.svelte';\n\texport let name = 'foo';\n\tconst object = {\n\t\tgetName() {\n\t\t\treturn 'foo';\n\t\t}\n\t};\n</script>\n\n<Greeter thing={object} />\n\n<Greeter thing={{\n\tgetName() {\n\t\treturn 'foo';\n\t}\n}} />\n\n<Greeter thing={{\n\tgetName() {\n\t\treturn name;\n\t}\n}} />\n"
}
~~~

**Result 6**

~~~
Created test/runtime/samples/shorthand-method-in-template/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>foo</p>\n\t\t<p>foo</p>\n\t\t<p>foo</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.name = 'bar';\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>foo</p>\n\t\t\t<p>foo</p>\n\t\t\t<p>bar</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 7**

~~~
Created test/runtime/samples/shorthand-method-in-template/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-context/Greeter.svelte",
 "content": "<script>\n\texport let thing;\n</script>\n\n<p>{thing.greet('hello', '!')} {thing.plain()} {thing.long('hey')}</p>\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/shorthand-method-in-template-context/Greeter.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-context/main.svelte",
 "content": "<script>\n\timport Greeter from './Greeter.svelte';\n\texport let names = ['foo', 'bar'];\n</script>\n\n{#each names as name}\n\t<Greeter thing={{\n\t\ttitle: 'dr',\n\t\tgreet(greeting, end) {\n\t\t\treturn `${greeting} ${this.title} ${name}${end}`;\n\t\t},\n\t\tplain() {\n\t\t\treturn name;\n\t\t},\n\t\tlong: function(greeting) {\n\t\t\treturn greeting + ' ' + this.title + ' ' + name;\n\t\t}\n\t}} />\n{/each}\n"
}
~~~

**Result 9**

~~~
Created test/runtime/samples/shorthand-method-in-template-context/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-context/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>hello dr foo! foo hey dr foo</p>\n\t\t<p>hello dr bar! bar hey dr bar</p>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.names = ['baz'];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>hello dr baz! baz hey dr baz</p>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/shorthand-method-in-template-context/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-kinds/Widget.svelte",
 "content": "<script>\n\texport let thing;\n\texport let get_thing = () => thing;\n</script>\n\n<p>{thing['quoted-key']()} {thing.computed()} {thing.dynamic()} {thing[1]()} {thing.async()} {thing.get()}</p>\n<p>{[...thing.items()].join(' ')} {[...thing.more()].join(' ')}</p>\n<p>{thing.accessor} {thing.hoisted} {thing.own}</p>\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/shorthand-method-in-template-kinds/Widget.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-kinds/main.svelte",
 "content": "<script>\n\timport Widget from './Widget.svelte';\n\texport let name = 'foo';\n\texport let key = 'dynamic';\n\texport let count = 0;\n\texport let widget = undefined;\n\texport let contextual = undefined;\n</script>\n\n<Widget bind:this={widget} thing={{\n\tbase: 'base',\n\t'quoted-key'() { return name; },\n\t['comp' + 'uted']() { return 'computed'; },\n\t[key]() { return name; },\n\t1() { return 1; },\n\tasync() { return 'async'; },\n\tget() { return 'get'; },\n\t*items() { yield 'a'; yield name; },\n\t*['more']() { yield 'b'; },\n\tasync load(suffix = '?') { return await name + suffix; },\n\tasync [key + '_load']() { return await 'loaded'; },\n\tasync function_load: 1,\n\tget accessor() { return name; },\n\tget hoisted() { return 'hoisted'; },\n\tget own() { return this.base; },\n\tset accessor(value) { name = value; },\n\tincrement() { count += 1; return count; }\n}}/>\n\n<p>{count}</p>\n\n{#each [name] as item}\n\t<Widget bind:this={contextual} thing={{\n\t\tbase: 'base',\n\t\t'quoted-key'() { return item; },\n\t\tcomputed() { return item; },\n\t\tdynamic() { return item; },\n\t\t1() { return item; },\n\t\tasync() { return item; },\n\t\tget() { return item; },\n\t\t*items() { yield item; },\n\t\t*more() { yield item; },\n\t\tasync load(suffix) { return await item + suffix; },\n\t\tget accessor() { return item; },\n\t\tget hoisted() { return item; },\n\t\tget own() { return this.base + item; }\n\t}}/>\n{/each}\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/shorthand-method-in-template-kinds/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-kinds/_config.js",
 "content": "const html = (name, count) => `\n\t<p>${name} computed ${name} 1 async get</p>\n\t<p>a ${name} b</p>\n\t<p>${name} hoisted base</p>\n\t<p>${count}</p>\n\t<p>${name} ${name} ${name} ${name} ${name} ${name}</p>\n\t<p>${name} ${name}</p>\n\t<p>${name} ${name} base${name}</p>\n`;\n\nexport default {\n\thtml: html('foo', 0),\n\n\tasync test({ assert, component, target }) {\n\t\tconst thing = component.widget.get_thing();\n\n\t\tassert.equal(await thing.load(), 'foo?');\n\t\tassert.equal(await thing.load('!'), 'foo!');\n\t\tassert.equal(await thing.dynamic_load(), 'loaded');\n\t\tassert.equal(await component.contextual.get_thing().load('!'), 'foo!');\n\n\t\tassert.equal(thing.increment(), 1);\n\t\tawait Promise.resolve();\n\t\tassert.htmlEqual(target.innerHTML, html('foo', 1));\n\n\t\tthing.accessor = 'bar';\n\t\tawait Promise.resolve();\n\t\tassert.htmlEqual(target.innerHTML, html('bar', 1));\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/shorthand-method-in-template-kinds/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Assistant**

~~~
I left an invalid line in that fixture, so I'll remove it and then run the samples.
~~~

#### 14. edit

~~~
{
 "path": "test/runtime/samples/shorthand-method-in-template-kinds/main.svelte",
 "old": "\tasync function_load: 1,\n",
 "new": ""
}
~~~

**Result 14**

~~~
Edited test/runtime/samples/shorthand-method-in-template-kinds/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed; cp package.json /tmp/p.json; npx mocha --opts mocha.opts -g \"shorthand-method\" 2>&1 | grep -vE \"^\\s+at \" | tail -80; npx mocha --opts mocha.opts 2>&1 | grep -E \"passing|failing|pending|^  +[0-9]+\\) \"",
 "timeout_s": 900
}
~~~

**Result 15**

~~~
exit code 0, 38.0s
  437:         this.$set({ key });
  438:         flush$();
  439:     }
  440:
  441:     get count() {
  442:         return this.$$.ctx.count;
  443:     }
  444:
  445:     set count(count) {
  446:         this.$set({ count });
  447:         flush$();
  448:     }
  449:
  450:     get widget() {
  451:         return this.$$.ctx.widget;
  452:     }
  453:
  454:     set widget(widget) {
  455:         this.$set({ widget });
  456:         flush$();
  457:     }
  458:
  459:     get contextual() {
  460:         return this.$$.ctx.contextual;
  461:     }
  462:
  463:     set contextual(contextual) {
  464:         this.$set({ contextual });
  465:         flush$();
  466:     }
  467: }
  468:
  469: export default Main$;
<< main.svelte
    5) shorthand-method-in-template-kinds
    6) shorthand-method-in-template-kinds (with hydration)

  ssr
    ✓ shorthand-method-in-template (43ms)
    ✓ shorthand-method-in-template-context (40ms)
    ✓ shorthand-method-in-template-kinds (57ms)


  3 passing (797ms)
  6 failing

  1) runtime
       shorthand-method-in-template :
     /testbed/test/runtime/samples/shorthand-method-in-template/main.svelte:29
	getNamectx.func$_1
	          ^

SyntaxError: Unexpected token '.'

  2) runtime
       shorthand-method-in-template (with hydration):
     Error: skipping test, already failed

  3) runtime
       shorthand-method-in-template-context :
     ReferenceError: greetfunc$ is not defined

  4) runtime
       shorthand-method-in-template-context (with hydration):
     Error: skipping test, already failed

  5) runtime
       shorthand-method-in-template-kinds :
     /testbed/test/runtime/samples/shorthand-method-in-template-kinds/main.svelte:91
		'quoted-key'func$_15,
		            ^^^^^^^^

SyntaxError: Unexpected identifier

  6) runtime
       shorthand-method-in-template-kinds (with hydration):
     Error: skipping test, already failed



    1) "before all" hook
    2) "after all" hook
    3) shorthand-method-in-template
    4) shorthand-method-in-template (with hydration)
    5) shorthand-method-in-template-context
    6) shorthand-method-in-template-context (with hydration)
    7) shorthand-method-in-template-kinds
    8) shorthand-method-in-template-kinds (with hydration)
  2197 passing (24s)
  39 pending
  8 failing
  1) custom-elements
  2) custom-elements
  3) runtime
  4) runtime
  5) runtime
  6) runtime
  7) runtime
  8) runtime

~~~

**Assistant**

~~~
All six DOM runs fail for the issue's reason, and the SSR runs already pass. The custom-elements hook failures were there before I changed anything. Next is the source fix.
~~~

#### 16. bash

~~~
cd /testbed; grep -n "const fn = deindent" -B2 -A62 src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 16**

~~~
exit code 0, 0.3s
396-					}
397-
398:					const fn = deindent`
399-						function ${name}(${args.join(', ')}) ${body}
400-					`;
401-
402-					if (dependencies.size === 0 && contextual_dependencies.size === 0) {
403-						// we can hoist this out of the component completely
404-						component.fully_hoisted.push(fn);
405-						code.overwrite(node.start, node.end, name);
406-
407-						component.add_var({
408-							name,
409-							internal: true,
410-							hoistable: true,
411-							referenced: true
412-						});
413-					}
414-
415-					else if (contextual_dependencies.size === 0) {
416-						// function can be hoisted inside the component init
417-						component.partly_hoisted.push(fn);
418-						code.overwrite(node.start, node.end, `ctx.${name}`);
419-
420-						component.add_var({
421-							name,
422-							internal: true,
423-							referenced: true
424-						});
425-					}
426-
427-					else {
428-						// we need a combo block/init recipe
429-						component.partly_hoisted.push(fn);
430-						code.overwrite(node.start, node.end, name);
431-
432-						component.add_var({
433-							name,
434-							internal: true,
435-							referenced: true
436-						});
437-
438-						declarations.push(deindent`
439-							function ${name}(${original_params ? '...args' : ''}) {
440-								return ctx.${name}(ctx${original_params ? ', ...args' : ''});
441-							}
442-						`);
443-					}
444-
445-					function_expression = null;
446-					dependencies = null;
447-					contextual_dependencies = null;
448-				}
449-
450-				if (/Statement/.test(node.type)) {
451-					if (pending_assignments.size > 0) {
452-						const has_semi = code.original[node.end - 1] === ';';
453-
454-						const insert = (
455-							(has_semi ? ' ' : '; ') +
456-							Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ')
457-						);
458-
459-						if (/^(Break|Continue|Return)Statement/.test(node.type)) {
460-							if (node.argument) {

~~~

#### 17. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tfunction ${name}(${args.join(', ')}) ${body}\n\t\t\t\t\t`;\n\n\t\t\t\t\tif (dependencies.size === 0 && contextual_dependencies.size === 0) {\n\t\t\t\t\t\t// we can hoist this out of the component completely\n\t\t\t\t\t\tcomponent.fully_hoisted.push(fn);\n\t\t\t\t\t\tcode.overwrite(node.start, node.end, name);\n",
 "new": "\t\t\t\t\t\t${node.async && 'async '}function${node.generator && '*'} ${name}(${args.join(', ')}) ${body}\n\t\t\t\t\t`;\n\n\t\t\t\t\tif (dependencies.size === 0 && contextual_dependencies.size === 0) {\n\t\t\t\t\t\t// we can hoist this out of the component completely\n\t\t\t\t\t\tcomponent.fully_hoisted.push(fn);\n\t\t\t\t\t\treplace_function(code, node, parent, name);\n"
}
~~~

**Result 17**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tcode.overwrite(node.start, node.end, `ctx.${name}`);",
 "new": "\t\t\t\t\t\treplace_function(code, node, parent, `ctx.${name}`);"
}
~~~

**Result 18**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tcode.overwrite(node.start, node.end, name);\n\n\t\t\t\t\t\tcomponent.add_var({\n\t\t\t\t\t\t\tname,\n\t\t\t\t\t\t\tinternal: true,\n\t\t\t\t\t\t\treferenced: true\n\t\t\t\t\t\t});\n\n\t\t\t\t\t\tdeclarations.push(deindent`\n\t\t\t\t\t\t\tfunction ${name}(${original_params ? '...args' : ''}) {\n\t\t\t\t\t\t\t\treturn ctx.${name}(ctx${original_params ? ', ...args' : ''});\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t`);",
 "new": "\t\t\t\t\t\treplace_function(code, node, parent, name);\n\n\t\t\t\t\t\tcomponent.add_var({\n\t\t\t\t\t\t\tname,\n\t\t\t\t\t\t\tinternal: true,\n\t\t\t\t\t\t\treferenced: true\n\t\t\t\t\t\t});\n\n\t\t\t\t\t\t// methods and function expressions have their own `this`\n\t\t\t\t\t\tconst callee = node.type === 'ArrowFunctionExpression'\n\t\t\t\t\t\t\t? `ctx.${name}(ctx`\n\t\t\t\t\t\t\t: `ctx.${name}.call(this, ctx`;\n\n\t\t\t\t\t\tdeclarations.push(deindent`\n\t\t\t\t\t\t\tfunction ${name}(${original_params ? '...args' : ''}) {\n\t\t\t\t\t\t\t\treturn ${callee}${original_params ? ', ...args' : ''});\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t`);"
}
~~~

**Result 19**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "function get_function_name(_node, parent) {",
 "new": "// replace a function that has been hoisted with a reference to it\nfunction replace_function(code: MagicString, node: Node, parent: Node, reference: string) {\n\tif (parent && parent.type === 'Property') {\n\t\tif (parent.kind === 'get') {\n\t\t\t// `get foo() {...}` -> `get foo() { return func.call(this); }`\n\t\t\tcode.overwrite(node.start, node.end, `() { return ${reference}.call(this); }`);\n\t\t\treturn;\n\t\t}\n\n\t\tif (parent.kind === 'set') {\n\t\t\tcode.overwrite(node.start, node.end, `($$value) { ${reference}.call(this, $$value); }`);\n\t\t\treturn;\n\t\t}\n\n\t\tif (parent.method) {\n\t\t\t// `foo() {...}` -> `foo: func`, dropping any `async` or `*` before the key\n\t\t\tconst key_start = parent.computed\n\t\t\t\t? code.original.lastIndexOf('[', parent.key.start - 1)\n\t\t\t\t: parent.key.start;\n\n\t\t\tif (key_start > parent.start) code.remove(parent.start, key_start);\n\t\t\tcode.overwrite(node.start, node.end, `: ${reference}`);\n\t\t\treturn;\n\t\t}\n\t}\n\n\tcode.overwrite(node.start, node.end, reference);\n}\n\nfunction get_function_name(_node, parent) {"
}
~~~

**Result 20**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "import { walk } from 'estree-walker';\n",
 "new": "import MagicString from 'magic-string';\nimport { walk } from 'estree-walker';\n"
}
~~~

**Result 21**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; cat src/compiler/compile/utils/deindent.ts; grep -rn \"from 'magic-string'\" src; (npm run build 2>&1 | tail -30); npx mocha --opts mocha.opts 2>&1 | grep -vE \"^\\s+at \" | grep -E \"passing|failing|pending|^  +[0-9]+\\) |Error|shorthand-method\"; git status --short\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler.js');\nconsole.log(s.compile(require('fs').readFileSync('/testbed/test/runtime/samples/shorthand-method-in-template-kinds/main.svelte','utf8')).js.code)\nE\nnode /tmp/t.js | head -190",
 "timeout_s": 900
}
~~~

**Result 22**

~~~
exit code 0, 54.2s
const start = /\n(\t+)/;

export default function deindent(
	strings: TemplateStringsArray,
	...values: any[]
) {
	const indentation = start.exec(strings[0])[1];
	const pattern = new RegExp(`^${indentation}`, 'gm');

	let result = strings[0].replace(start, '').replace(pattern, '');

	let current_indentation = get_current_indentation(result);

	for (let i = 1; i < strings.length; i += 1) {
		let expression = values[i - 1];
		const string = strings[i].replace(pattern, '');

		if (Array.isArray(expression)) {
			expression = expression.length ? expression.join('\n') : null;
		}

		// discard empty codebuilders
		if (expression && expression.is_empty && expression.is_empty()) {
			expression = null;
		}

		if (expression || expression === '') {
			const value = String(expression).replace(
				/\n/g,
				`\n${current_indentation}`
			);
			result += value + string;
		} else {
			let c = result.length;
			while (/\s/.test(result[c - 1])) c -= 1;
			result = result.slice(0, c) + string;
		}

		current_indentation = get_current_indentation(result);
	}

	return result.trim().replace(/\t+$/gm, '').replace(/{\n\n/gm, '{\n');
}

function get_current_indentation(str: string) {
	let a = str.length;
	while (a > 0 && str[a - 1] !== '\n') a -= 1;

	let b = a;
	while (b < str.length && /\s/.test(str[b])) b += 1;

	return str.slice(a, b);
}
src/compiler/utils/indentation.ts:1:import MagicString from 'magic-string';
src/compiler/preprocess/index.ts:1:import { SourceMap } from 'magic-string';
src/compiler/compile/css/Selector.ts:1:import MagicString from 'magic-string';
src/compiler/compile/css/Stylesheet.ts:1:import MagicString from 'magic-string';
src/compiler/compile/Component.ts:1:import MagicString, { Bundle } from 'magic-string';
src/compiler/compile/nodes/shared/Expression.ts:2:import MagicString from 'magic-string';

src/runtime/store/index.ts → store/index.mjs, store/index.js...
created store/index.mjs, store/index.js in 43ms

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 61ms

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
created compiler.js in 3.2s

> svelte@3.6.3 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

    1) "before all" hook
    2) "after all" hook
    ✓ shorthand-method-in-template
    ✓ shorthand-method-in-template (with hydration)
    ✓ shorthand-method-in-template-context
    ✓ shorthand-method-in-template-context (with hydration)
    ✓ shorthand-method-in-template-kinds
    ✓ shorthand-method-in-template-kinds (with hydration)
    ✓ shorthand-method-in-template
    ✓ shorthand-method-in-template-context
    ✓ shorthand-method-in-template-kinds
  2203 passing (18s)
  39 pending
  2 failing
  1) custom-elements
     Error: Failed to launch chrome!
  2) custom-elements
     TypeError: Cannot read properties of undefined (reading 'close')
 M package-lock.json
 M package.json
 M src/compiler/compile/nodes/shared/Expression.ts
?? test/runtime/samples/shorthand-method-in-template-context/
?? test/runtime/samples/shorthand-method-in-template-kinds/
?? test/runtime/samples/shorthand-method-in-template/
/* generated by Svelte v3.6.3 */
import {
	SvelteComponent,
	append,
	binding_callbacks,
	check_outros,
	destroy_component,
	destroy_each,
	detach,
	element,
	empty,
	group_outros,
	init,
	insert,
	mount_component,
	safe_not_equal,
	set_data,
	space,
	text,
	transition_in,
	transition_out
} from "svelte/internal";
import Widget from "./Widget.svelte";

function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.item = list[i];
	return child_ctx;
}

// (31:0) {#each [name] as item}
function create_each_block(ctx) {
	var current;

	function func_15() {
		return ctx.func_15.call(this, ctx);
	}

	function func_16() {
		return ctx.func_16.call(this, ctx);
	}

	function func_17() {
		return ctx.func_17.call(this, ctx);
	}

	function func_18() {
		return ctx.func_18.call(this, ctx);
	}

	function func_19() {
		return ctx.func_19.call(this, ctx);
	}

	function func_20() {
		return ctx.func_20.call(this, ctx);
	}

	function func_21() {
		return ctx.func_21.call(this, ctx);
	}

	function func_22() {
		return ctx.func_22.call(this, ctx);
	}

	function func_23(...args) {
		return ctx.func_23.call(this, ctx, ...args);
	}

	function func_24() {
		return ctx.func_24.call(this, ctx);
	}

	function func_25() {
		return ctx.func_25.call(this, ctx);
	}

	function func_26() {
		return ctx.func_26.call(this, ctx);
	}

	let widget_1_props = { thing: {
		base: 'base',
		'quoted-key': func_15,
		computed: func_16,
		dynamic: func_17,
		1: func_18,
		async: func_19,
		get: func_20,
		items: func_21,
		more: func_22,
		load: func_23,
		get accessor() { return func_24.call(this); },
		get hoisted() { return func_25.call(this); },
		get own() { return func_26.call(this); }
	} };
	var widget_1 = new Widget({ props: widget_1_props });

	ctx.widget_1_binding_1(widget_1);

	return {
		c() {
			widget_1.$$.fragment.c();
		},

		m(target, anchor) {
			mount_component(widget_1, target, anchor);
			current = true;
		},

		p(changed, new_ctx) {
			ctx = new_ctx;
			var widget_1_changes = {};
			if (changed.name) widget_1_changes.thing = {
		base: 'base',
		'quoted-key': func_15,
		computed: func_16,
		dynamic: func_17,
		1: func_18,
		async: func_19,
		get: func_20,
		items: func_21,
		more: func_22,
		load: func_23,
		get accessor() { return func_24.call(this); },
		get hoisted() { return func_25.call(this); },
		get own() { return func_26.call(this); }
	};
			widget_1.$set(widget_1_changes);
		},

		i(local) {
			if (current) return;
			transition_in(widget_1.$$.fragment, local);

			current = true;
		},

		o(local) {
			transition_out(widget_1.$$.fragment, local);
			current = false;
		},

		d(detaching) {
			ctx.widget_1_binding_1(null);

			destroy_component(widget_1, detaching);
		}
	};
}

function create_fragment(ctx) {
	var t0, p, t1, t2, each_1_anchor, current;

	let widget_1_props = { thing: {
	base: 'base',
	'quoted-key': ctx.func,
	['comp' + 'uted']: func_1,
	[ctx.key]: ctx.func_2,
	1: func_3,
	async: func_4,
	get: func_5,
	items: ctx.func_6,
	['more']: func_7,
	load: ctx.func_8,
	[ctx.key + '_load']: func_9,
	get accessor() { return ctx.func_10.call(this); },
	get hoisted() { return func_11.call(this); },
	get own() { return func_12.call(this); },
	set accessor($$value) { ctx.func_13.call(this, $$value); },
	increment: ctx.func_14
} };
	var widget_1 = new Widget({ props: widget_1_props });

	ctx.widget_1_binding(widget_1);

	var each_value = [ctx.name];

	var each_blocks = [];

	for (var i = 0; i < 1; i += 1) {
		each_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));
	}

	const out = i => transition_out(each_blocks[i], 1, () => {
		each_blocks[i] = null;
	});

	return {

~~~

**Assistant**

~~~
Object literal shorthand methods now work inside template expressions, and both examples from the issue compile and run correctly. After a rebuild, the runtime, hydration and SSR tests all pass. The only two failures are the `custom-elements` setup hooks, which need a Chrome that can't launch here and failed before the change too.

**Cause:** the compiler pulls functions out of template expressions and leaves a reference to them. For `getName() {…}` it replaced only the part after the key, which gave `getNamefunc_1` or `getNamectx.func_1`.

**Fix** (all in `src/compiler/compile/nodes/shared/Expression.ts`):
- **Methods:** `getName() {…}` now becomes `getName: func`. This also works for quoted, numeric and computed keys, and for `async` and `*generator` methods.
- **Getters and setters:** these broke the same way. They stay as accessors and call the extracted function with the right `this`.
- **`async` and generator functions:** extracted functions now keep `async` and `*`, which were being dropped. That applies to ordinary functions and arrows in templates too.
- **`this` inside `{#each}` and similar blocks:** methods and `function` expressions that use block variables now get the object they were called on as `this`. Before, they got the internal context.

**Not covered:** `super` inside a template method, and methods in class expressions written in a template, still don't work.

I added three runtime samples: `shorthand-method-in-template` (the issue's examples), `shorthand-method-in-template-context` and `shorthand-method-in-template-kinds`. They are test files, so they won't be part of the patch.
~~~

Session completed.
