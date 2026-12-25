# sveltejs__svelte-3394

Local evaluation result: resolved.

Submitted patch SHA-256: `bd520ed6c0158a02a703a3d5507b5d36d2781ec779eccb05d10cdac8119d2121`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -50; grep -rn "\$\$invalidate\|getObject\|get_object\|flattenReference\|flatten_reference" src | head -80
~~~

**Result 1**

~~~
exit code 0, 0.4s
bb9a9efe Merge branch 'master' of github.com:sveltejs/svelte
d9206fb3 simplify self function, use this instead of el
a3e7ba79 Merge branch 'master' of https://github.com/samuelgozi/svelte into samuelgozi-master
f26a15fd Merge pull request #3380 from Conduitry/gh-3185
804db104 Merge pull request #3387 from Vages/patch-1
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.7.1",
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
src/compiler/compile/utils/get_object.ts:4:export default function get_object(node: Node) {
src/compiler/compile/utils/scope.ts:5:import get_object from './get_object';
src/compiler/compile/utils/scope.ts:126:		nodes.push(get_object(param));
src/compiler/compile/utils/flatten_reference.ts:3:export default function flatten_reference(node: Node) {
src/compiler/compile/render_dom/index.ts:10:import get_object from '../utils/get_object';
src/compiler/compile/render_dom/index.ts:180:						const left_object_name = get_object(assignee).name;
src/compiler/compile/render_dom/index.ts:211:									code.prependRight(node.start, `$$invalidate('${name}', `);
src/compiler/compile/render_dom/index.ts:264:			const callback = `$value => { ${value} = $$value; $$invalidate('${value}', ${value}) }`;
src/compiler/compile/render_dom/index.ts:284:		args.push('$$props', '$$invalidate');
src/compiler/compile/render_dom/index.ts:346:			@component_subscribe($$self, ${name.slice(1)}, $$value => { ${name} = $$value; $$invalidate('${name}', ${name}); });
src/compiler/compile/render_dom/index.ts:393:				return `${$name}, $$unsubscribe_${name} = @noop, $$subscribe_${name} = () => { $$unsubscribe_${name}(); $$unsubscribe_${name} = @subscribe(${name}, $$value => { ${$name} = $$value; $$invalidate('${$name}', ${$name}); }) }`;
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:11:import get_object from '../../../utils/get_object';
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:49:				const { name } = get_object(binding.expression.node);
src/compiler/compile/render_dom/wrappers/Window.ts:129:					${props.map(prop => `${prop.name} = @_window.${prop.value}; $$invalidate('${prop.name}', ${prop.name});`)}
src/compiler/compile/render_dom/wrappers/Window.ts:173:					${name} = @_navigator.onLine; $$invalidate('${name}', ${name});
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:1:import flatten_reference from '../../../utils/flatten_reference';
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:29:		object = flatten_reference(binding.expression.node).name;
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:3:import get_object from '../../../utils/get_object';
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:7:import flatten_reference from '../../../utils/flatten_reference';
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:51:			const { name } = get_object(this.node.expression.node);
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:57:		this.object = get_object(this.node.expression.node).name;
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:215:	const { parts } = flatten_reference(value); // TODO handle cases involving computed member expressions
src/compiler/compile/Component.ts:17:import flatten_reference from './utils/flatten_reference';
src/compiler/compile/Component.ts:22:import get_object from './utils/get_object';
src/compiler/compile/Component.ts:750:						? [get_object(node.left).name]
src/compiler/compile/Component.ts:753:					names = [get_object(node.argument).name];
src/compiler/compile/Component.ts:794:					const object = get_object(node);
src/compiler/compile/Component.ts:815:			return `$$subscribe_${name}(), $$invalidate('${name}', ${value || name})`;
src/compiler/compile/Component.ts:827:			return `$$invalidate('${name}', ${value})`;
src/compiler/compile/Component.ts:842:		return Array.from(deps).map(n => `$$invalidate('${n}', ${n})`).join(', ');
src/compiler/compile/Component.ts:1064:						const { name } = flatten_reference(node);
src/compiler/compile/Component.ts:1147:							extract_identifiers(get_object(node.left)).forEach(node => {
src/compiler/compile/Component.ts:1152:							const identifier = get_object(node.argument);
src/compiler/compile/Component.ts:1155:							const identifier = get_object(node);
src/compiler/compile/nodes/Window.ts:4:import flatten_reference from '../utils/flatten_reference';
src/compiler/compile/nodes/Window.ts:35:					const { parts } = flatten_reference(node.expression);
src/compiler/compile/nodes/shared/Expression.ts:4:import flatten_reference from '../../utils/flatten_reference';
src/compiler/compile/nodes/shared/Expression.ts:12:import get_object from '../../utils/get_object';
src/compiler/compile/nodes/shared/Expression.ts:127:					const { name, nodes } = flatten_reference(node);
src/compiler/compile/nodes/shared/Expression.ts:173:							? [get_object(node.left).name]
src/compiler/compile/nodes/shared/Expression.ts:176:						const { name } = get_object(node.argument);
src/compiler/compile/nodes/shared/Expression.ts:260:					const { name, nodes } = flatten_reference(node);
src/compiler/compile/nodes/shared/Expression.ts:423:						? [get_object(node.left).name]
src/compiler/compile/nodes/shared/Expression.ts:445:					const { name } = get_object(node.argument);
src/compiler/compile/nodes/Binding.ts:2:import get_object from '../utils/get_object';
src/compiler/compile/nodes/Binding.ts:41:		const { name } = get_object(this.expression.node);

~~~

#### 2. bash

~~~
ls test test/js/samples | head -150; ls test/runtime/samples | grep -i "assign\|invalid\|mutat\|updat\|instrument\|binding-input\|deep\|computed\|member"
~~~

**Result 2**

~~~
exit code 0, 0.1s
test:
css
custom-elements
helpers.js
hydration
js
parser
preprocess
runtime
server-side-rendering
setup.js
sourcemaps
stats
store
test.js
tsconfig.json
validator
vars

test/js/samples:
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
action-update
after-render-triggers-update
assignment-in-init
assignment-to-computed-property
binding-indirect-computed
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
binding-store-deep
binding-this-component-computed-key
component-binding-computed
component-binding-deep
component-binding-deep-b
component-nested-deep
component-nested-deeper
component-template-inline-mutation
destructuring-assignment-array
dev-warning-readonly-computed
dynamic-component-update-existing-instance
element-invalid-name
event-handler-each-context-invalidation
initial-state-assign
instrumentation-auto-subscription-self-assignment
instrumentation-script-destructuring
instrumentation-script-loop-scope
instrumentation-script-multiple-assignments
instrumentation-script-update
instrumentation-template-destructuring
instrumentation-template-loop-scope
instrumentation-template-multiple-assignments
instrumentation-template-update
mutation-tracking-across-sibling-scopes
ondestroy-deep
reactive-value-mutate
reactive-value-mutate-const
reactive-values-subscript-assignment
store-assignment-updates
store-assignment-updates-reactive
store-increment-updates-reactive
window-bind-scroll-update

~~~

#### 3. bash

~~~
cat src/compiler/compile/utils/get_object.ts src/compiler/compile/utils/flatten_reference.ts src/compiler/compile/utils/scope.ts; sed -n 60,340p src/compiler/compile/render_dom/index.ts
~~~

**Result 3**

~~~
exit code 0, 0.1s
import { Node } from '../../interfaces';
import unwrap_parens from './unwrap_parens';

export default function get_object(node: Node) {
	node = unwrap_parens(node);
	while (node.type === 'MemberExpression') node = node.object;
	return node;
}
import { Node } from '../../interfaces';

export default function flatten_reference(node: Node) {
	if (node.type === 'Expression') throw new Error('bad');
	const nodes = [];
	const parts = [];
	const prop_end = node.end;

	while (node.type === 'MemberExpression') {
		nodes.unshift(node.property);

		if (!node.computed) {
			parts.unshift(node.property.name);
		}

		node = node.object;
	}

	const prop_start = node.end;
	const name = node.type === 'Identifier'
		? node.name
		: node.type === 'ThisExpression' ? 'this' : null;

	nodes.unshift(node);

	if (!node.computed) {
		parts.unshift(name);
	}

	return { name, nodes, parts, keypath: `${name}[✂${prop_start}-${prop_end}✂]` };
}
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
	if (options.dev && !options.hydratable) {
		block.builders.claim.add_line(
			'throw new @_Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");'
		);
	}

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

~~~

#### 4. bash

~~~
sed -n 690,960p src/compiler/compile/Component.ts; sed -n 1040,1200p src/compiler/compile/Component.ts
~~~

#### 5. bash

~~~
sed -n 75,480p src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s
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

~~~

**Result 5**

~~~
exit code 0, 0.1s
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
		let pending_assignments: Set<string> = new Set();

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
							component.add_reference(name); // TODO is this redundant/misplaced?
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

				if (!function_expression) {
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
						${node.async && 'async '}function${node.generator && '*'} ${name}(${args.join(', ')}) ${body}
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

					if (parent && parent.method) {
						code.prependRight(node.start, ': ');
					}

					function_expression = null;
					dependencies = null;
					contextual_dependencies = null;
				}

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
								code.appendLeft(node.end, `${insert}; return $$result`);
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

~~~

#### 6. bash

~~~
cd test/runtime/samples; for d in instrumentation-* reactive-values-subscript-assignment assignment-to-computed-property; do echo "== $d"; tail -n +1 $d/*.svelte $d/_config.js; done; cd ../../..; cat src/runtime/internal/Component.ts src/runtime/internal/utils.ts; cat test/js/samples/instrumentation-script-x-equals-x/expected.js; head -30 CHANGELOG.md; git log --format='%h %s' -15 -- src/compiler/compile/render_dom/index.ts
~~~

**Result 6**

~~~
exit code 0, 0.3s
== instrumentation-auto-subscription-self-assignment
==> instrumentation-auto-subscription-self-assignment/main.svelte <==
<script>
	import { writable } from 'svelte/store';
	const foo = writable([]);
	$: bar = $foo;
	export function go() {
		$foo.push(42);
		$foo = $foo;
	}
</script>

{JSON.stringify(bar)}

==> instrumentation-auto-subscription-self-assignment/_config.js <==
export default {
	html: `[]`,

	async test({ assert, component, target }) {
		await component.go();
		assert.htmlEqual(target.innerHTML, `[42]`);
	}
};== instrumentation-script-destructuring
==> instrumentation-script-destructuring/main.svelte <==
<script>
	let x = 0;

	function foo() {
		({ x } = { x: 1 });
	}

	function bar() {
		([x] = [2]);
	}
</script>

<button on:click={foo}>foo</button>
<button on:click={bar}>bar</button>

<p>x: {x}</p>
==> instrumentation-script-destructuring/_config.js <==
export default {
	html: `
		<button>foo</button>
		<button>bar</button>

		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>

			<p>x: 1</p>
		`);

		await buttons[1].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>

			<p>x: 2</p>
		`);
	}
};== instrumentation-script-loop-scope
==> instrumentation-script-loop-scope/main.svelte <==
<script>
	let x = 0;

	function foo() {
		(() => {
			for (let x = 0; x < 10; x++) {}
			x = 42;
		})();
	}
</script>

<button on:click={foo}>foo</button>

<p>x: {x}</p>
==> instrumentation-script-loop-scope/_config.js <==
export default {
	html: `
		<button>foo</button>
		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<p>x: 42</p>
		`);
	}
};== instrumentation-script-multiple-assignments
==> instrumentation-script-multiple-assignments/main.svelte <==
<script>
	export let foo, bar;

	function click() {
		foo = 4; bar = 2;
	}
</script>

<button on:click={click}>click me</button>

<p>foo: {foo}</p>
<p>bar: {bar}</p>
==> instrumentation-script-multiple-assignments/_config.js <==
export default {
	props: {
		foo: 0,
		bar: 0
	},

	html: `
		<button>click me</button>
		<p>foo: 0</p>
		<p>bar: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const button = target.querySelector('button');
		const click = new window.MouseEvent('click');

		await button.dispatchEvent(click);

		assert.equal(component.foo, 4);
		assert.equal(component.bar, 2);

		assert.htmlEqual(target.innerHTML, `
			<button>click me</button>
			<p>foo: 4</p>
			<p>bar: 2</p>
		`);
	}
};== instrumentation-script-update
==> instrumentation-script-update/main.svelte <==
<script>
	let x = 0;

	function foo() {
		x++;
	}
</script>

<button on:click={foo}>foo</button>

<p>x: {x}</p>
==> instrumentation-script-update/_config.js <==
export default {
	html: `
		<button>foo</button>
		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<p>x: 1</p>
		`);
	}
};== instrumentation-template-destructuring
==> instrumentation-template-destructuring/main.svelte <==
<script>
	let x = 0;
</script>

<button on:click="{() => ({ x } = { x: 1 })}">foo</button>
<button on:click="{() => ([x] = [2])}">bar</button>

<p>x: {x}</p>
==> instrumentation-template-destructuring/_config.js <==
export default {
	html: `
		<button>foo</button>
		<button>bar</button>

		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>

			<p>x: 1</p>
		`);

		await buttons[1].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>

			<p>x: 2</p>
		`);
	}
};== instrumentation-template-loop-scope
==> instrumentation-template-loop-scope/main.svelte <==
<script>
	let x = 0;
</script>

<button on:click="{() => {
	(() => {
		for (let x = 0; x < 10; x++) {}
		x = 42;
	})();
}}">foo</button>

<p>x: {x}</p>
==> instrumentation-template-loop-scope/_config.js <==
export default {
	html: `
		<button>foo</button>
		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<p>x: 42</p>
		`);
	}
};== instrumentation-template-multiple-assignments
==> instrumentation-template-multiple-assignments/main.svelte <==
<script>
	export let foo, bar;
</script>

<button on:click="{() => { foo = 4; bar = 2; }}">click me</button>

<p>foo: {foo}</p>
<p>bar: {bar}</p>
==> instrumentation-template-multiple-assignments/_config.js <==
export default {
	props: {
		foo: 0,
		bar: 0
	},

	html: `
		<button>click me</button>
		<p>foo: 0</p>
		<p>bar: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const button = target.querySelector('button');
		const click = new window.MouseEvent('click');

		await button.dispatchEvent(click);

		assert.equal(component.foo, 4);
		assert.equal(component.bar, 2);

		assert.htmlEqual(target.innerHTML, `
			<button>click me</button>
			<p>foo: 4</p>
			<p>bar: 2</p>
		`);
	}
};== instrumentation-template-update
==> instrumentation-template-update/main.svelte <==
<script>
	let x = 0;
</scrip
...[2415 characters omitted]...
pdate
	add_render_callback(() => {
		const new_on_destroy = on_mount.map(run).filter(is_function);
		if (on_destroy) {
			on_destroy.push(...new_on_destroy);
		} else {
			// Edge case - component was destroyed immediately,
			// most likely as a result of a binding initialising
			run_all(new_on_destroy);
		}
		component.$$.on_mount = [];
	});

	after_update.forEach(add_render_callback);
}

export function destroy_component(component, detaching) {
	if (component.$$.fragment) {
		run_all(component.$$.on_destroy);

		component.$$.fragment.d(detaching);

		// TODO null out other refs, including component.$$ (but need to
		// preserve final state?)
		component.$$.on_destroy = component.$$.fragment = null;
		component.$$.ctx = {};
	}
}

function make_dirty(component, key) {
	if (!component.$$.dirty) {
		dirty_components.push(component);
		schedule_update();
		component.$$.dirty = blank_object();
	}
	component.$$.dirty[key] = true;
}

export function init(component, options, instance, create_fragment, not_equal, prop_names) {
	const parent_component = current_component;
	set_current_component(component);

	const props = options.props || {};

	const $$: T$$ = component.$$ = {
		fragment: null,
		ctx: null,

		// state
		props: prop_names,
		update: noop,
		not_equal,
		bound: blank_object(),

		// lifecycle
		on_mount: [],
		on_destroy: [],
		before_update: [],
		after_update: [],
		context: new Map(parent_component ? parent_component.$$.context : []),

		// everything else
		callbacks: blank_object(),
		dirty: null
	};

	let ready = false;

	$$.ctx = instance
		? instance(component, props, (key, value) => {
			if ($$.ctx && not_equal($$.ctx[key], $$.ctx[key] = value)) {
				if ($$.bound[key]) $$.bound[key](value);
				if (ready) make_dirty(component, key);
			}
		})
		: props;

	$$.update();
	ready = true;
	run_all($$.before_update);
	$$.fragment = create_fragment($$.ctx);

	if (options.target) {
		if (options.hydrate) {
			// eslint-disable-next-line @typescript-eslint/no-non-null-assertion
			$$.fragment!.l(children(options.target));
		} else {
			// eslint-disable-next-line @typescript-eslint/no-non-null-assertion
			$$.fragment!.c();
		}

		if (options.intro) transition_in(component.$$.fragment);
		mount_component(component, options.target, options.anchor);
		flush();
	}

	set_current_component(parent_component);
}

export let SvelteElement;
if (typeof HTMLElement !== 'undefined') {
	SvelteElement = class extends HTMLElement {
		$$: T$$;
		constructor() {
			super();
			this.attachShadow({ mode: 'open' });
		}

		connectedCallback() {
			// @ts-ignore todo: improve typings
			for (const key in this.$$.slotted) {
				// @ts-ignore todo: improve typings
				this.appendChild(this.$$.slotted[key]);
			}
		}

		attributeChangedCallback(attr, _oldValue, newValue) {
			this[attr] = newValue;
		}

		$destroy() {
			destroy_component(this, 1);
			this.$destroy = noop;
		}

		$on(type, callback) {
			// TODO should this delegate to addEventListener?
			const callbacks = (this.$$.callbacks[type] || (this.$$.callbacks[type] = []));
			callbacks.push(callback);

			return () => {
				const index = callbacks.indexOf(callback);
				if (index !== -1) callbacks.splice(index, 1);
			};
		}

		$set() {
			// overridden by instance, if it has props
		}
	};
}

export class SvelteComponent {
	$$: T$$;

	$destroy() {
		destroy_component(this, 1);
		this.$destroy = noop;
	}

	$on(type, callback) {
		const callbacks = (this.$$.callbacks[type] || (this.$$.callbacks[type] = []));
		callbacks.push(callback);

		return () => {
			const index = callbacks.indexOf(callback);
			if (index !== -1) callbacks.splice(index, 1);
		};
	}

	$set() {
		// overridden by instance, if it has props
	}
}

export class SvelteComponentDev extends SvelteComponent {
	constructor(options) {
		if (!options || (!options.target && !options.$$inline)) {
			throw new Error(`'target' is a required option`);
		}

		super();
	}

	$destroy() {
		super.$destroy();
		this.$destroy = () => {
			console.warn(`Component was already destroyed`); // eslint-disable-line no-console
		};
	}
}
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

export function validate_store(store, name) {
	if (!store || typeof store.subscribe !== 'function') {
		throw new Error(`'${name}' is not a store with a 'subscribe' method`);
	}
}

export function subscribe(store, callback) {
	const unsub = store.subscribe(callback);
	return unsub.unsubscribe ? () => unsub.unsubscribe() : unsub;
}

export function get_store_value(store) {
	let value;
	subscribe(store, _ => value = _)();
	return value;
}

export function component_subscribe(component, store, callback) {
	component.$$.on_destroy.push(subscribe(store, callback));
}

export function create_slot(definition, ctx, fn) {
	if (definition) {
		const slot_ctx = get_slot_context(definition, ctx, fn);
		return definition[0](slot_ctx);
	}
}

export function get_slot_context(definition, ctx, fn) {
	return definition[1]
		? assign({}, assign(ctx.$$scope.ctx, definition[1](fn ? fn(ctx) : {})))
		: ctx.$$scope.ctx;
}

export function get_slot_changes(definition, ctx, changed, fn) {
	return definition[1]
		? assign({}, assign(ctx.$$scope.changed || {}, definition[1](fn ? fn(changed) : {})))
		: ctx.$$scope.changed || {};
}

export function exclude_internal_props(props) {
	const result = {};
	for (const k in props) if (k[0] !== '$') result[k] = props[k];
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
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	append,
	detach,
	element,
	init,
	insert,
	listen,
	noop,
	safe_not_equal,
	set_data,
	space,
	text
} from "svelte/internal";

function create_fragment(ctx) {
	var button, t1, p, t2, t3_value = ctx.things.length, t3, dispose;

	return {
		c() {
			button = element("button");
			button.textContent = "foo";
			t1 = space();
			p = element("p");
			t2 = text("number of things: ");
			t3 = text(t3_value);
			dispose = listen(button, "click", ctx.foo);
		},

		m(target, anchor) {
			insert(target, button, anchor);
			insert(target, t1, anchor);
			insert(target, p, anchor);
			append(p, t2);
			append(p, t3);
		},

		p(changed, ctx) {
			if ((changed.things) && t3_value !== (t3_value = ctx.things.length)) {
				set_data(t3, t3_value);
			}
		},

		i: noop,
		o: noop,

		d(detaching) {
			if (detaching) {
				detach(button);
				detach(t1);
				detach(p);
			}

			dispose();
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let things = [];

	function foo() {
		things.push(1);
		$$invalidate('things', things);
	}

	return { things, foo };
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, []);
	}
}

export default Component;# Svelte changelog

## 3.7.1

* Assume `let` variables are dynamic for slots ([#3354](https://github.com/sveltejs/svelte/issues/3354))
* Allow transition functions to return nothing ([#2246](https://github.com/sveltejs/svelte/pull/2246))

## 3.7.0

* Disable warnings via `svelte-ignore` comments ([#3351](https://github.com/sveltejs/svelte/pull/3351))
* Throw if `$` or `$$...` is referenced as global ([#3272](https://github.com/sveltejs/svelte/issues/3272))
* Remount HTML tags correctly ([#3329](https://github.com/sveltejs/svelte/pull/3329))
* Treat data attributes like other attributes ([#3337](https://github.com/sveltejs/svelte/issues/3337))

## 3.6.11

* Handle reassigned RxJS observables ([#3304](https://github.com/sveltejs/svelte/issues/3304))
* Remove commas from HTMLified attributes with multiple chunks ([#3341](https://github.com/sveltejs/svelte/issues/3341))
* Prevent `class` on element with scoped styles from rendering as `undefined` ([#3283](https://github.com/sveltejs/svelte/issues/3283))
* Allow references to index in key expression ([#3274](https://github.com/sveltejs/svelte/issues/3274))
* Mark attribute selectors as used if corresponding binding exists ([#3281](https://github.com/sveltejs/svelte/issues/3281))
* Preserve `async`/`*` when hoisting functions ([#3179](https://github.com/sveltejs/svelte/issues/3179))
* Make `raf` a noop on server ([#3324](https://github.com/sveltejs/svelte/issues/3324))
* Prevent erroneous a11y warning for image input with alt attribute ([#3331](https://github.com/sveltejs/svelte/issues/3331))
* Add several well-known globals ([#3316](https://github.com/sveltejs/svelte/pull/3316))

## 3.6.10

* Use `change` event for file inputs ([#3226](https://github.com/sveltejs/svelte/issues/3226))
* Always fire reactive declarations with `$$props` ([#3286](https://github.com/sveltejs/svelte/issues/3286))
cf5dd8ff support RxJS Observables in reassigned stores (#3304)
b3ef4e64 always update reactive declarations with $$props - fixes #3286
d6af8a79 escape `@` sigils in debug filename
324be53a merge master -> snake_case
80ebdc17 rename kebab-case files - supercedes #2890

~~~

#### 7. bash

~~~
grep -rn "mutated\|reassigned" src --include=*.ts; cat src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts src/compiler/compile/utils/unwrap_parens.ts src/compiler/utils/nodes_match.ts; ls test/vars/samples; git diff --stat; cat mocha.opts; ls; ls -la compiler.js internal
grep -rlE "\[[^]]*\]\s*(\+\+|--|[+*-]?= )" test/*/samples --include=*.svelte
cd test/runtime/samples; tail -n +1 reactive-value-mutate-const/* reactive-values-subscript-assignment/* reactive-value-mutate/* instrumentation-template-update/*
~~~

**Result 7**

~~~
exit code 0, 0.3s
src/compiler/interfaces.ts:125:	mutated?: boolean;
src/compiler/interfaces.ts:126:	reassigned?: boolean;
src/compiler/compile/render_dom/index.ts:209:							if (single && !(variable.subscribable && variable.reassigned)) {
src/compiler/compile/render_dom/index.ts:261:		component.rewrite_props(({ name, reassigned }) => {
src/compiler/compile/render_dom/index.ts:266:			if (reassigned) {
src/compiler/compile/render_dom/index.ts:352:			return variable && variable.reassigned;
src/compiler/compile/render_dom/index.ts:368:						return variable && (variable.writable || variable.mutated);
src/compiler/compile/render_dom/index.ts:392:			if (store && store.reassigned) {
src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts:5:		if (variable.mutated || variable.reassigned) return true; // dynamic internal state
src/compiler/compile/Component.ts:208:				mutated: true,
src/compiler/compile/Component.ts:368:				mutated: v.mutated || false,
src/compiler/compile/Component.ts:369:				reassigned: v.reassigned || false,
src/compiler/compile/Component.ts:680:					reassigned: true,
src/compiler/compile/Component.ts:699:					mutated: true,
src/compiler/compile/Component.ts:760:							variable[deep ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/Component.ts:814:		if (variable && (variable.subscribable && variable.reassigned)) {
src/compiler/compile/Component.ts:1009:					if (v.reassigned) return false;
src/compiler/compile/Component.ts:1012:					if (this.var_lookup.get(d.id.name).reassigned) return false;
src/compiler/compile/Component.ts:1161:								const is_writable_or_mutated = variable && (variable.writable || variable.mutated);
src/compiler/compile/Component.ts:1164:									(name[0] === '$' || is_writable_or_mutated)
src/compiler/compile/nodes/shared/Expression.ts:186:								if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/shared/Expression.ts:192:							if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/Binding.ts:53:				variable[this.expression.node.type === 'MemberExpression' ? 'mutated' : 'reassigned'] = true;
src/compiler/compile/nodes/Binding.ts:63:			variable[this.expression.node.type === 'MemberExpression' ? 'mutated' : 'reassigned'] = true;
import { Var } from '../../../../interfaces';

export default function is_dynamic(variable: Var) {
	if (variable) {
		if (variable.mutated || variable.reassigned) return true; // dynamic internal state
		if (!variable.module && variable.writable && variable.export_name) return true; // writable props
	}

	return false;
}import { Node } from '../../interfaces';

export default function unwrap_parens(node: Node) {
	while (node.type === 'ParenthesizedExpression') node = node.expression;
	return node;
}export function nodes_match(a, b) {
	if (!!a !== !!b) return false;
	if (Array.isArray(a) !== Array.isArray(b)) return false;

	if (a && typeof a === 'object') {
		if (Array.isArray(a)) {
			if (a.length !== b.length) return false;
			return a.every((child, i) => nodes_match(child, b[i]));
		}

		const a_keys = Object.keys(a).sort();
		const b_keys = Object.keys(b).sort();

		if (a_keys.length !== b_keys.length) return false;

		let i = a_keys.length;
		while (i--) {
			const key = a_keys[i];
			if (b_keys[i] !== key) return false;

			if (key === 'start' || key === 'end') continue;

			if (!nodes_match(a[key], b[key])) {
				return false;
			}
		}

		return true;
	}

	return a === b;
}$$props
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
 package-lock.json | 4825 ++++++++++++++++++++++++++++++++++++++++++++++++++++-
 package.json      |    5 +-
 2 files changed, 4812 insertions(+), 18 deletions(-)
test/test.jsCHANGELOG.md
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
-rw-r--r-- 1 root root 391864 Aug 28  2025 compiler.js

internal:
total 96
drwxr-xr-x 2 root root  4096 Aug 28  2025 .
drwxr-xr-x 1 root root  4096 Dec 22 05:53 ..
-rw-r--r-- 1 root root    48 Aug 28  2025 index.d.ts
-rw-r--r-- 1 root root 38427 Aug 28  2025 index.js
-rw-r--r-- 1 root root 35640 Aug 28  2025 index.mjs
-rw-r--r-- 1 root root    77 Aug 28  2025 package.json
test/runtime/samples/reactive-values-implicit-destructured/main.svelte
test/runtime/samples/instrumentation-script-destructuring/main.svelte
test/runtime/samples/instrumentation-template-destructuring/main.svelte
test/runtime/samples/assignment-to-computed-property/main.svelte
test/runtime/samples/reactive-values-subscript-assignment/main.svelte
==> reactive-value-mutate-const/_config.js <==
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

==> reactive-value-mutate-const/main.svelte <==
<script>
	const a = {};
	const b = {};
	$: b.foo = a.foo;
</script>

<button on:click={() => a.foo = 42}>Mutate a</button>
<div>{JSON.stringify(b)}</div>


==> reactive-values-subscript-assignment/_config.js <==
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

==> reactive-values-subscript-assignment/main.svelte <==
<script>
	export let foo = {};
	export let bar;
	$: if (bar) {
		foo[bar] = true;
	}
</script>

==> reactive-value-mutate/_config.js <==
export default {
	html: `{"bar":42}`
};

==> reactive-value-mutate/main.svelte <==
<script>
	let foo = {};
	let bar = 42;
	$: foo.bar = bar;
</script>

{JSON.stringify(foo)}

==> instrumentation-template-update/_config.js <==
export default {
	html: `
		<button>foo</button>
		<p>x: 0</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(click);
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<p>x: 1</p>
		`);
	}
};
==> instrumentation-template-update/main.svelte <==
<script>
	let x = 0;
</script>

<button on:click="{() => x++}">foo</button>

<p>x: {x}</p>
~~~

#### 8. bash

~~~
{
 "command": "(npm run build 2>&1 | tail -15); npx mocha --opts mocha.opts 2>&1 | tail -60",
 "timeout_s": 900
}
~~~

**Result 8**

~~~
exit code 0, 20.9s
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
created compiler.js in 1s

> svelte@3.7.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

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


  2306 passing (9s)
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

**Assistant**

~~~
The baseline is green apart from the 2 failures from the missing Chrome. Next I'll check what the issue's statements actually do across declaration kinds, places and read forms.
~~~

#### 9. bash

~~~
sed -n 1,140p test/runtime/index.js; cat test/vars/samples/mutated-vs-reassigned/*; cat test/vars/index.js
cat > /tmp/m.js <<'E'
const path='/testbed/';
process.chdir(path);
const {JSDOM}=require(path+'node_modules/jsdom');
const dom=new JSDOM('<main></main>');global.window=dom.window;global.document=dom.window.document;
const c=require(path+'compiler.js');const internal=require(path+'internal');const store=require(path+'store');
const stm=['obj.arr = obj.arr.sort()','obj.arr[0]++','--obj.arr[0]','obj.arr[0] += 1','obj.arr[0] = 2','obj.arr2[0][0]++','obj.arr2[0][0] = 3','(obj.arr[0])++','(obj.arr[0]) = 7','obj.arr = obj.arr','obj.arr[0] = obj.arr[0]','[obj.arr[0]] = [9]','({a:obj.arr[0]} = {a:9})','[obj.arr[0], ...obj.arr2[0]] = [9,8]','({a:obj.arr[0]=4} = {})','({a:obj.arr[0], ...obj.rest} = {a:9,b:1})','obj["arr"][0]++','obj.n++'];
const init='{arr:[5,3,1],arr2:[[1,2],[3]],n:1}';
const views={json:'{JSON.stringify(obj)}',each:'{#each obj.arr as x}{x},{/each}{#each obj.arr2 as r}{#each r as x}{x},{/each}{/each}{obj.n}{JSON.stringify(obj.rest)}',member:'{obj.arr[0]} {obj.arr} {obj.arr2[0][0]} {obj.arr2} {obj.n} {JSON.stringify(obj.rest)}',reactive:'{r}',reactiveconst:'{r}'};
(async()=>{for(const s of stm)for(const kind of ['let','const','export let','store'])for(const place of ['script','template','template-block'])for(const v in views){
 const o=kind=='store'?'$obj':'obj';const S=s.replace(/\bobj\b/g,o);
 let decl=kind=='store'?`import {writable} from 'svelte/store'; const obj=writable(${init});`:`${kind} obj=${init};`;
 if(v.startsWith('reactive'))decl+=`\n$: r=JSON.stringify(${o});`;
 const h=place=='script'?'{go}':place=='template'?`{() => ${S}}`:`{() => { ${S}; }}`;
 const src=`<script>${decl}\n${place=='script'?`function go(){ ${S.match(/^[\[(]/)?';':''}${S}; }`:''}</script><button on:click=${h}></button><p>${views[v].replace(/\bobj\b/g,o)}</p>`;
 let r;try{const {js}=c.compile(src,{format:'cjs'});const m={exports:{}};
 new Function('require','exports','module',js.code)(n=>n=='svelte/store'?store:internal,m.exports,m);
 const t=document.createElement('main');const C=m.exports.default||m.exports;
 const comp=new C({target:t});const before=t.querySelector('p').innerHTML;
 let err;const f=e=>err=e.error;window.addEventListener('error',f);
 document.body.appendChild(t);t.querySelector('button').click();await Promise.resolve();window.removeEventListener('error',f);
 // expected: fresh evaluation
 const obj=eval('('+init+')');new Function('obj',';'+s)(obj);
 const src2=`<script>export let obj; ${v.startsWith('reactive')?'$: r=JSON.stringify(obj);':''}</script><p>${views[v]}</p>`;
 const m2={exports:{}};new Function('require','exports','module',c.compile(src2,{format:'cjs'}).js.code)(n=>internal,m2.exports,m2);
 const t2=document.createElement('main');new (m2.exports.default||m2.exports)({target:t2,props:{obj}});
 const exp=t2.querySelector('p').innerHTML;const got=t.querySelector('p').innerHTML;
 r=err?'ERR '+err.message:got===exp?'ok':`STALE ${got} != ${exp}`;t.remove();
 }catch(e){r='THROW '+e.message.slice(0,90)}
 if(r!='ok')console.log(kind,'|',place,'|',v,'|',s,'|',r);
}})();
E
node /tmp/m.js 2>/dev/null > /tmp/before.txt; wc -l /tmp/before.txt; cut -c1-170 /tmp/before.txt | head -230
~~~

**Result 9**

~~~
exit code 0, 4.3s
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
export default {
	test(assert, vars) {
		assert.deepEqual(vars, [
			{
				name: 'count',
				export_name: null,
				injected: false,
				module: false,
				mutated: false,
				reassigned: true,
				referenced: true,
				writable: true
			},
			{
				name: 'user',
				export_name: null,
				injected: false,
				module: false,
				mutated: true,
				reassigned: false,
				referenced: true,
				writable: false
			}
		]);
	}
};<script>
	let count;
	const user = { name: 'world' };
</script>

<input on:input="{e => user.name = e.value}">
<input type=number on:input="{e => count = +e.value}">import * as fs from 'fs';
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
350 /tmp/before.txt
let | script | member | obj.arr = obj.arr.sort() | STALE 1 5,3,1 1 1,2,3 1 undefined != 1 1,3,5 1 1,2,3 1 undefined
let | template | member | obj.arr = obj.arr.sort() | STALE 1 5,3,1 1 1,2,3 1 undefined != 1 1,3,5 1 1,2,3 1 undefined
let | template-block | member | obj.arr = obj.arr.sort() | STALE 1 5,3,1 1 1,2,3 1 undefined != 1 1,3,5 1 1,2,3 1 undefined
const | script | member | obj.arr = obj.arr.sort() | STALE 1 5,3,1 1 1,2,3 1 undefined != 1 1,3,5 1 1,2,3 1
...[17962 characters omitted]...
:1}
const | script | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
const | template | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
const | template | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
const | template-block | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
const | template-block | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
export let | script | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
export let | script | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
export let | template | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
export let | template | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template-block | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template-block | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
export let | template-block | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
export let | template-block | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
export let | template-block | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
store | script | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
store | script | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
store | template | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
store | template | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template-block | json | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template-block | each | (obj.arr[0]) = 7 | STALE 5,3,1,1,2,3,1undefined != 7,3,1,1,2,3,1undefined
store | template-block | member | (obj.arr[0]) = 7 | STALE 5 5,3,1 1 1,2,3 1 undefined != 7 7,3,1 1 1,2,3 1 undefined
store | template-block | reactive | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
store | template-block | reactiveconst | (obj.arr[0]) = 7 | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[7,3,1],"arr2":[[1,2],[3]],"n":1}
let | script | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
let | template | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
let | template-block | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | script | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | script | reactive | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactiveconst | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | template | reactive | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | template-block | reactive | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | [obj.arr[0]] = [9] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
export let | template | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
export let | template-block | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | script | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | template | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | template-block | member | [obj.arr[0]] = [9] | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
let | script | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
let | template | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
let | template-block | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | script | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | script | reactive | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactiveconst | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | template | reactive | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
const | template-block | reactive | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | ({a:obj.arr[0]} = {a:9}) | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
export let | template | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
export let | template-block | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | script | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | template | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined
store | template-block | member | ({a:obj.arr[0]} = {a:9}) | STALE 9 5,3,1 1 1,2,3 1 undefined != 9 9,3,1 1 1,2,3 1 undefined

~~~

**Solver note**

~~~
Text tags cache `{obj.arr}` by reference, so in-place changes never reach the DOM, and update expressions like `obj.arr[0]++` mark `obj` as reassigned instead of mutated, which hides it from `$:`. I'm looking at the text and attribute code next.


~~~

#### 10. bash

~~~
grep -v "obj.arr\[0\]) =\|member\|\] = \[9\]\|{a:" /tmp/before.txt | cut -c1-150
cd src/compiler/compile/render_dom/wrappers; cat shared/Tag.ts MustacheTag.ts RawMustacheTag.ts Element/Attribute.ts; cat ../../nodes/shared/Tag.ts; grep -n "set_data" -A8 /testbed/src/runtime/internal/dom.ts; sed -n 20,72p ../../nodes/shared/Expression.ts
~~~

**Result 10**

~~~
exit code 0, 0.2s
const | script | reactive | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactiveconst | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactive | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactive | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | obj.arr[0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactive | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactiveconst | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactive | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactive | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | --obj.arr[0] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[4,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactive | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
const | script | reactiveconst | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
const | template | reactive | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
const | template | reactiveconst | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
const | template-block | reactive | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
const | template-block | reactiveconst | obj.arr2[0][0]++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[5,3,1],"arr2":[[2,2],[3]],"n":1}
let | script | json | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
let | script | each | (obj.arr[0])++ | STALE 5,3,1,1,2,3,1undefined != 6,3,1,1,2,3,1undefined
let | script | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
let | script | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | json | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | each | (obj.arr[0])++ | STALE 5,3,1,1,2,3,1undefined != 6,3,1,1,2,3,1undefined
const | script | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | template-block | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | json | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | each | (obj.arr[0])++ | STALE 5,3,1,1,2,3,1undefined != 6,3,1,1,2,3,1undefined
export let | script | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
export let | script | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | json | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | each | (obj.arr[0])++ | STALE 5,3,1,1,2,3,1undefined != 6,3,1,1,2,3,1undefined
store | script | reactive | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
store | script | reactiveconst | (obj.arr[0])++ | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[6,3,1],"arr2":[[1,2],[3]],"n":1}
const | script | reactive | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[8],[3]],"
const | script | reactiveconst | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[8],[
const | template | reactive | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[8],[3]]
const | template | reactiveconst | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[8]
const | template-block | reactive | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,1],"arr2":[[1,2],[3]],"n":1} != {"arr":[9,3,1],"arr2":[[8
const | template-block | reactiveconst | [obj.arr[0], ...obj.arr2[0]] = [9,8] | STALE {"arr":[5,3,
...[6762 characters omitted]...
lement' || select.node.name !== 'select'))
					// @ts-ignore todo: doublecheck this, but looks to be correct
					select = select.parent;

				if (select && select.select_binding_dependencies) {
					select.select_binding_dependencies.forEach(prop => {
						this.node.dependencies.forEach((dependency: string) => {
							this.parent.renderer.component.indirect_dependencies.get(prop).add(dependency);
						});
					});
				}
			}
		}
	}

	render(block: Block) {
		const element = this.parent;
		const name = fix_attribute_casing(this.node.name);

		let metadata = element.node.namespace ? null : attribute_lookup[name];
		if (metadata && metadata.applies_to && !~metadata.applies_to.indexOf(element.node.name))
			metadata = null;

		const is_indirectly_bound_value =
			name === 'value' &&
			(element.node.name === 'option' || // TODO check it's actually bound
				(element.node.name === 'input' &&
					element.node.bindings.find(
						(binding) =>
							/checked|group/.test(binding.name)
					)));

		const property_name = is_indirectly_bound_value
			? '__value'
			: metadata && metadata.property_name;

		// xlink is a special case... we could maybe extend this to generic
		// namespaced attributes but I'm not sure that's applicable in
		// HTML5?
		const method = /-/.test(element.node.name)
			? '@set_custom_element_data'
			: name.slice(0, 6) === 'xlink:'
				? '@xlink_attr'
				: '@attr';

		const is_legacy_input_type = element.renderer.component.compile_options.legacy && name === 'type' && this.parent.node.name === 'input';

		if (this.node.is_dynamic) {
			let value;

			// TODO some of this code is repeated in Tag.ts — would be good to
			// DRY it out if that's possible without introducing crazy indirection
			if (this.node.chunks.length === 1) {
				// single {tag} — may be a non-string
				value = (this.node.chunks[0] as Expression).render(block);
			} else {
				// '{foo} {bar}' — treat as string concatenation
				const prefix = this.node.chunks[0].type === 'Text' ? '' : `"" + `;

				const text = this.node.name === 'class'
					? this.get_class_name_text()
					: this.render_chunks().join(' + ');

				value = `${prefix}${text}`;
			}

			const is_select_value_attribute =
				name === 'value' && element.node.name === 'select';

			const should_cache = (this.node.should_cache || is_select_value_attribute);

			const last = should_cache && block.get_unique_name(
				`${element.var}_${name.replace(/[^a-zA-Z_$]/g, '_')}_value`
			);

			if (should_cache) block.add_variable(last);

			let updater;
			const init = should_cache ? `${last} = ${value}` : value;

			if (is_legacy_input_type) {
				block.builders.hydrate.add_line(
					`@set_input_type(${element.var}, ${init});`
				);
				updater = `@set_input_type(${element.var}, ${should_cache ? last : value});`;
			} else if (is_select_value_attribute) {
				// annoying special case
				const is_multiple_select = element.node.get_static_attribute_value('multiple');
				const i = block.get_unique_name('i');
				const option = block.get_unique_name('option');

				const if_statement = is_multiple_select
					? deindent`
						${option}.selected = ~${last}.indexOf(${option}.__value);`
					: deindent`
						if (${option}.__value === ${last}) {
							${option}.selected = true;
							break;
						}`;

				updater = deindent`
					for (var ${i} = 0; ${i} < ${element.var}.options.length; ${i} += 1) {
						var ${option} = ${element.var}.options[${i}];

						${if_statement}
					}
				`;

				block.builders.mount.add_block(deindent`
					${last} = ${value};
					${updater}
				`);
			} else if (property_name) {
				block.builders.hydrate.add_line(
					`${element.var}.${property_name} = ${init};`
				);
				updater = `${element.var}.${property_name} = ${should_cache ? last : value};`;
			} else {
				block.builders.hydrate.add_line(
					`${method}(${element.var}, "${name}", ${init});`
				);
				updater = `${method}(${element.var}, "${name}", ${should_cache ? last : value});`;
			}

			// only add an update if mutations are involved (or it's a select?)
			const dependencies = this.node.get_dependencies();
			if (dependencies.length > 0 || is_select_value_attribute) {
				const changed_check = (
					(block.has_outros ? `!#current || ` : '') +
					dependencies.map(dependency => `changed.${dependency}`).join(' || ')
				);

				const update_cached_value = `${last} !== (${last} = ${value})`;

				const condition = should_cache
					? (dependencies.length ? `(${changed_check}) && ${update_cached_value}` : update_cached_value)
					: changed_check;

				block.builders.update.add_conditional(
					condition,
					updater
				);
			}
		} else {
			const value = this.node.get_value(block);

			const statement = (
				is_legacy_input_type
					? `@set_input_type(${element.var}, ${value});`
					: property_name
						? `${element.var}.${property_name} = ${value};`
						: `${method}(${element.var}, "${name}", ${value === true ? '""' : value});`
			);

			block.builders.hydrate.add_line(statement);

			// special case – autofocus. has to be handled in a bit of a weird way
			if (this.node.is_true && name === 'autofocus') {
				block.autofocus = element.var;
			}
		}

		if (is_indirectly_bound_value) {
			const update_value = `${element.var}.value = ${element.var}.__value;`;

			block.builders.hydrate.add_line(update_value);
			if (this.node.is_dynamic) block.builders.update.add_line(update_value);
		}
	}

	get_class_name_text() {
		const scoped_css = this.node.chunks.some((chunk: Text) => chunk.synthetic);
		const rendered = this.render_chunks();

		if (scoped_css && rendered.length === 2) {
			// we have a situation like class={possiblyUndefined}
			rendered[0] = `@null_to_empty(${rendered[0]})`;
		}

		return rendered.join(' + ');
	}

	render_chunks() {
		return this.node.chunks.map((chunk) => {
			if (chunk.type === 'Text') {
				return stringify(chunk.data);
			}

			const rendered = chunk.render();
			return chunk.get_precedence() <= 13
				? `(${rendered})`
				: rendered;
		});
	}

	stringify() {
		if (this.node.is_true) return '';

		const value = this.node.chunks;
		if (value.length === 0) return `=""`;

		return `="${value.map(chunk => {
			return chunk.type === 'Text'
				? chunk.data.replace(/"/g, '\\"')
				: `\${${chunk.render()}}`;
		}).join('')}"`;
	}
}

// source: https://html.spec.whatwg.org/multipage/indices.html
const attribute_lookup = {
	allowfullscreen: { property_name: 'allowFullscreen', applies_to: ['iframe'] },
	allowpaymentrequest: { property_name: 'allowPaymentRequest', applies_to: ['iframe'] },
	async: { applies_to: ['script'] },
	autofocus: { applies_to: ['button', 'input', 'keygen', 'select', 'textarea'] },
	autoplay: { applies_to: ['audio', 'video'] },
	checked: { applies_to: ['input'] },
	controls: { applies_to: ['audio', 'video'] },
	default: { applies_to: ['track'] },
	defer: { applies_to: ['script'] },
	disabled: {
		applies_to: [
			'button',
			'fieldset',
			'input',
			'keygen',
			'optgroup',
			'option',
			'select',
			'textarea',
		],
	},
	formnovalidate: { property_name: 'formNoValidate', applies_to: ['button', 'input'] },
	hidden: {},
	indeterminate: { applies_to: ['input'] },
	ismap: { property_name: 'isMap', applies_to: ['img'] },
	loop: { applies_to: ['audio', 'bgsound', 'video'] },
	multiple: { applies_to: ['input', 'select'] },
	muted: { applies_to: ['audio', 'video'] },
	nomodule: { property_name: 'noModule', applies_to: ['script'] },
	novalidate: { property_name: 'noValidate', applies_to: ['form'] },
	open: { applies_to: ['details', 'dialog'] },
	playsinline: { property_name: 'playsInline', applies_to: ['video'] },
	readonly: { property_name: 'readOnly', applies_to: ['input', 'textarea'] },
	required: { applies_to: ['input', 'select', 'textarea'] },
	reversed: { applies_to: ['ol'] },
	selected: { applies_to: ['option'] },
	value: {
		applies_to: [
			'button',
			'option',
			'input',
			'li',
			'meter',
			'progress',
			'param',
			'select',
			'textarea',
		],
	},
};

Object.keys(attribute_lookup).forEach(name => {
	const metadata = attribute_lookup[name];
	if (!metadata.property_name) metadata.property_name = name;
});
import Node from './Node';
import Expression from './Expression';

export default class Tag extends Node {
	type: 'MustacheTag' | 'RawMustacheTag';
	expression: Expression;
	should_cache: boolean;

	constructor(component, parent, scope, info) {
		super(component, parent, scope, info);
		this.expression = new Expression(component, this, scope, info.expression);

		this.should_cache = (
			info.expression.type !== 'Identifier' ||
			(this.expression.dependencies.size && scope.names.has(info.expression.name))
		);
	}
}
163:export function set_data(text, data) {
164-	data = '' + data;
165-	if (text.data !== data) text.data = data;
166-}
167-
168-export function set_input_type(input, type) {
169-	try {
170-		input.type = type;
171-	} catch (e) {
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

~~~

#### 11. bash

~~~
grep -rnE "_value = |raw.*_value" test/js/samples | grep -v "+ \"\"" | cut -c1-200; grep -rn "should_cache" src --include=*.ts; cat src/compiler/compile/nodes/Attribute.ts | tail -50; ls test/runtime/samples | grep -iE "text|html|raw|mustache"; git log --oneline -S'should_cache' | tail -5
~~~

**Result 11**

~~~
exit code 0, 0.8s
test/js/samples/each-block-changed-check/expected.js:28:	var div, strong, t0, t1, span, t2_value = ctx.comment.author, t2, t3, t4_value = ctx.elapsed(ctx.comment.time, ctx.time), t4, t5, t6, html_tag,
test/js/samples/each-block-changed-check/expected.js:43:			html_tag = new HtmlTag(raw_value, null);
test/js/samples/each-block-changed-check/expected.js:62:			if ((changed.comments) && t2_value !== (t2_value = ctx.comment.author)) {
test/js/samples/each-block-changed-check/expected.js:66:			if ((changed.elapsed || changed.comments || changed.time) && t4_value !== (t4_value = ctx.elapsed(ctx.comment.time, ctx.time))) {
test/js/samples/each-block-changed-check/expected.js:70:			if ((changed.comments) && raw_value !== (raw_value = ctx.comment.html)) {
test/js/samples/each-block-changed-check/expected.js:71:				html_tag.p(raw_value);
test/js/samples/each-block-changed-check/expected.js:86:	var each_value = ctx.comments;
test/js/samples/each-block-changed-check/expected.js:117:				each_value = ctx.comments;
test/js/samples/each-block-changed-check/_actual.js:28:	var div, strong, t0, t1, span, t2_value = ctx.comment.author, t2, t3, t4_value = ctx.elapsed(ctx.comment.time, ctx.time), t4, t5, t6, html_tag,
test/js/samples/each-block-changed-check/_actual.js:43:			html_tag = new HtmlTag(raw_value, null);
test/js/samples/each-block-changed-check/_actual.js:62:			if ((changed.comments) && t2_value !== (t2_value = ctx.comment.author)) {
test/js/samples/each-block-changed-check/_actual.js:66:			if ((changed.elapsed || changed.comments || changed.time) && t4_value !== (t4_value = ctx.elapsed(ctx.comment.time, ctx.time))) {
test/js/samples/each-block-changed-check/_actual.js:70:			if ((changed.comments) && raw_value !== (raw_value = ctx.comment.html)) {
test/js/samples/each-block-changed-check/_actual.js:71:				html_tag.p(raw_value);
test/js/samples/each-block-changed-check/_actual.js:86:	var each_value = ctx.comments;
test/js/samples/each-block-changed-check/_actual.js:117:				each_value = ctx.comments;
test/js/samples/instrumentation-script-x-equals-x/expected.js:18:	var button, t1, p, t2, t3_value = ctx.things.length, t3, dispose;
test/js/samples/instrumentation-script-x-equals-x/expected.js:40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length)) {
test/js/samples/instrumentation-script-x-equals-x/_actual.js:18:	var button, t1, p, t2, t3_value = ctx.things.length, t3, dispose;
test/js/samples/instrumentation-script-x-equals-x/_actual.js:40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length)) {
test/js/samples/hoisted-let/expected.js:15:	var b, t_value = get_answer(), t;
test/js/samples/hoisted-let/_actual.js:15:	var b, t_value = get_answer(), t;
test/js/samples/instrumentation-template-x-equals-x/expected.js:18:	var button, t1, p, t2, t3_value = ctx.things.length, t3, dispose;
test/js/samples/instrumentation-template-x-equals-x/expected.js:40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length)) {
test/js/samples/instrumentation-template-x-equals-x/_actual.js:18:	var button, t1, p, t2, t3_value = ctx.things.length, t3, dispose;
test/js/samples/instrumentation-template-x-equals-x/_actual.js:40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length)) {
test/js/samples/each-block-array-literal/expected.js:25:	var span, t_value = ctx.num, t;
test/js/samples/each-block-array-literal/expected.js:39:			if ((changed.a || changed.b || changed.c || changed.d || changed.e) && t_value !== (t_value = ctx.num)) {
test/js/samples/each-block-array-literal/expected.js:55:	var each_value = [ctx.a, ctx.b, ctx.c, ctx.d, ctx.e];
test/js/samples/each-block-array-literal/expected.js:82:				each_value = [ctx.a, ctx.b, ctx.c, ctx.d, ctx.e];
test/js/samples/each-block-array-literal/_actual.js:25:	var span, t_value = ctx.num, t;
test/js/samples/each-block-array-literal/_actual.js:39:			if ((changed.a || changed.b || changed.c || changed.d || changed.e) && t_value !== (t_value = ctx.num)) {
test/js/samples/each-block-array-literal/_actual.js:55:	var each_value = [ctx.a, ctx.b, ctx.c, ctx.d, ctx.e];
test/js/samples/each-block-array-literal/_actual.js:82:				each_value = [ctx.a, ctx.b, ctx.c, ctx.d, ctx.e];
test/js/samples/debug-foo-bar-baz-things/expected.js:28:	var span, t0_value = ctx.thing.name, t0, t1;
test/js/samples/debug-foo-bar-baz-things/expected.js:51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
test/js/samples/debug-foo-bar-baz-things/expected.js:74:	var each_value = ctx.things;
test/js/samples/debug-foo-bar-baz-things/expected.js:112:				each_value = ctx.things;
test/js/samples/debug-foo-bar-baz-things/_actual.js:28:	var span, t0_value = ctx.thing.name, t0, t1;
test/js/samples/debug-foo-bar-baz-things/_actual.js:51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
test/js/samples/debug-foo-bar-baz-things/_actual.js:74:	var each_value = ctx.things;
test/js/samples/debug-foo-bar-baz-things/_actual.js:112:				each_value = ctx.things;
test/js/samples/debug-foo/expected.js:28:	var span, t0_value = ctx.thing.name, t0, t1;
test/js/samples/debug-foo/expected.js:51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
test/js/samples/debug-foo/expected.js:74:	var each_value = ctx.things;
test/js/samples/debug-foo/expected.js:112:				each_value = ctx.things;
test/js/samples/debug-foo/_actual.js:28:	var span, t0_value = ctx.thing.name, t0, t1;
test/js/samples/debug-foo/_actual.js:51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
test/js/samples/debug-foo/_actual.js:74:	var each_value = ctx.things;
test/js/samples/debug-foo/_actual.js:112:				each_value = ctx.things;
test/js/samples/each-block-keyed-animated/expected.js:28:	var div, t_value = ctx.thing.name, t, rect, stop_animation = noop;
test/js/samples/each-block-keyed-animated/expected.js:47:			if ((changed.things) && t_value !== (t_value = ctx.thing.name)) {
test/js/samples/each-block-keyed-animated/expected.js:77:	var
...[72 characters omitted]...
cted.js:101:			const each_value = ctx.things;
test/js/samples/each-block-keyed-animated/_actual.js:28:	var div, t_value = ctx.thing.name, t, rect, stop_animation = noop;
test/js/samples/each-block-keyed-animated/_actual.js:47:			if ((changed.things) && t_value !== (t_value = ctx.thing.name)) {
test/js/samples/each-block-keyed-animated/_actual.js:77:	var each_value = ctx.things;
test/js/samples/each-block-keyed-animated/_actual.js:101:			const each_value = ctx.things;
test/js/samples/each-block-keyed/expected.js:26:	var div, t_value = ctx.thing.name, t;
test/js/samples/each-block-keyed/expected.js:45:			if ((changed.things) && t_value !== (t_value = ctx.thing.name)) {
test/js/samples/each-block-keyed/expected.js:61:	var each_value = ctx.things;
test/js/samples/each-block-keyed/expected.js:85:			const each_value = ctx.things;
test/js/samples/each-block-keyed/_actual.js:26:	var div, t_value = ctx.thing.name, t;
test/js/samples/each-block-keyed/_actual.js:45:			if ((changed.things) && t_value !== (t_value = ctx.thing.name)) {
test/js/samples/each-block-keyed/_actual.js:61:	var each_value = ctx.things;
test/js/samples/each-block-keyed/_actual.js:85:			const each_value = ctx.things;
test/js/samples/hoisted-const/expected.js:15:	var b, t_value = get_answer(), t;
test/js/samples/hoisted-const/_actual.js:15:	var b, t_value = get_answer(), t;
test/js/samples/title/expected.js:12:	document.title = title_value = "a " + ctx.custom + " title";
test/js/samples/title/expected.js:19:			if ((changed.custom) && title_value !== (title_value = "a " + ctx.custom + " title")) {
test/js/samples/title/_actual.js:12:	document.title = title_value = "a " + ctx.custom + " title";
test/js/samples/title/_actual.js:19:			if ((changed.custom) && title_value !== (title_value = "a " + ctx.custom + " title")) {
test/js/samples/inline-style-unoptimized/expected.js:23:			attr(div1, "style", div1_style_value = "" + ctx.key + ": " + ctx.value);
test/js/samples/inline-style-unoptimized/expected.js:37:			if ((changed.key || changed.value) && div1_style_value !== (div1_style_value = "" + ctx.key + ": " + ctx.value)) {
test/js/samples/inline-style-unoptimized/_actual.js:23:			attr(div1, "style", div1_style_value = "" + ctx.key + ": " + ctx.value);
test/js/samples/inline-style-unoptimized/_actual.js:37:			if ((changed.key || changed.value) && div1_style_value !== (div1_style_value = "" + ctx.key + ": " + ctx.value)) {
test/js/samples/select-dynamic-value/expected.js:23:			option0.__value = "1";
test/js/samples/select-dynamic-value/expected.js:25:			option1.__value = "2";
test/js/samples/select-dynamic-value/expected.js:34:			select_value_value = ctx.current;
test/js/samples/select-dynamic-value/expected.js:46:			if ((changed.current) && select_value_value !== (select_value_value = ctx.current)) {
test/js/samples/select-dynamic-value/_actual.js:23:			option0.__value = "1";
test/js/samples/select-dynamic-value/_actual.js:25:			option1.__value = "2";
test/js/samples/select-dynamic-value/_actual.js:34:			select_value_value = ctx.current;
test/js/samples/select-dynamic-value/_actual.js:46:			if ((changed.current) && select_value_value !== (select_value_value = ctx.current)) {
test/js/samples/dev-warning-missing-data-computed/expected.js:20:	var p, t0_value = Math.max(0, ctx.foo), t0, t1, t2;
test/js/samples/dev-warning-missing-data-computed/expected.js:43:			if ((changed.foo) && t0_value !== (t0_value = Math.max(0, ctx.foo))) {
test/js/samples/dev-warning-missing-data-computed/_actual.js:20:	var p, t0_value = Math.max(0, ctx.foo), t0, t1, t2;
test/js/samples/dev-warning-missing-data-computed/_actual.js:43:			if ((changed.foo) && t0_value !== (t0_value = Math.max(0, ctx.foo))) {
test/js/samples/deconflict-builtins/expected.js:25:	var span, t_value = ctx.node, t;
test/js/samples/deconflict-builtins/expected.js:39:			if ((changed.createElement) && t_value !== (t_value = ctx.node)) {
test/js/samples/deconflict-builtins/expected.js:55:	var each_value = ctx.createElement;
test/js/samples/deconflict-builtins/expected.js:82:				each_value = ctx.createElement;
test/js/samples/deconflict-builtins/_actual.js:25:	var span, t_value = ctx.node, t;
test/js/samples/deconflict-builtins/_actual.js:39:			if ((changed.createElement) && t_value !== (t_value = ctx.node)) {
test/js/samples/deconflict-builtins/_actual.js:55:	var each_value = ctx.createElement;
test/js/samples/deconflict-builtins/_actual.js:82:				each_value = ctx.createElement;
src/compiler/compile/render_dom/wrappers/Title.ts:62:			const last = this.node.should_cache && block.get_unique_name(
src/compiler/compile/render_dom/wrappers/Title.ts:66:			if (this.node.should_cache) block.add_variable(last);
src/compiler/compile/render_dom/wrappers/Title.ts:68:			const init = this.node.should_cache ? `${last} = ${value}` : value;
src/compiler/compile/render_dom/wrappers/Title.ts:73:			const updater = `@_document.title = ${this.node.should_cache ? last : value};`;
src/compiler/compile/render_dom/wrappers/Title.ts:84:				const condition = this.node.should_cache ?
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:24:		const value = this.node.should_cache && block.get_unique_name(`${this.var}_value`);
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:25:		const content = this.node.should_cache ? value : snippet;
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:27:		if (this.node.should_cache) block.add_variable(value, snippet);
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:37:			const condition = this.node.should_cache
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:95:			const should_cache = (this.node.should_cache || is_select_value_attribute);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:97:			const last = should_cache && block.get_unique_name(
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:101:			if (should_cache) block.add_variable(last);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:104:			const init = should_cache ? `${last} = ${value}` : value;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:110:				updater = `@set_input_type(${element.var}, ${should_cache ? last : value});`;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:142:				updater = `${element.var}.${property_name} = ${should_cache ? last : value};`;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:147:				updater = `${method}(${element.var}, "${name}", ${should_cache ? last : value});`;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:160:				const condition = should_cache
src/compiler/compile/nodes/Title.ts:8:	should_cache: boolean;
src/compiler/compile/nodes/Title.ts:30:		this.should_cache = info.children.length === 1
src/compiler/compile/nodes/Attribute.ts:22:	should_cache: boolean;
src/compiler/compile/nodes/Attribute.ts:42:			this.should_cache = false; // TODO does this mean anything here?
src/compiler/compile/nodes/Attribute.ts:68:			this.should_cache = this.is_dynamic
src/compiler/compile/nodes/shared/Tag.ts:7:	should_cache: boolean;
src/compiler/compile/nodes/shared/Tag.ts:13:		this.should_cache = (

	get_dependencies() {
		if (this.is_spread) return this.expression.dynamic_dependencies();

		const dependencies = new Set();
		this.chunks.forEach(chunk => {
			if (chunk.type === 'Expression') {
				add_to_set(dependencies, chunk.dynamic_dependencies());
			}
		});

		return Array.from(dependencies);
	}

	get_value(block) {
		if (this.is_true) return true;
		if (this.chunks.length === 0) return `""`;

		if (this.chunks.length === 1) {

			return this.chunks[0].type === 'Text'
				? stringify((this.chunks[0] as Text).data)
				// @ts-ignore todo: probably error
				: this.chunks[0].render(block);
		}

		return (this.chunks[0].type === 'Text' ? '' : `"" + `) +
			this.chunks
				.map(chunk => {
					if (chunk.type === 'Text') {
						return stringify(chunk.data);
					} else {
						// @ts-ignore todo: probably error
						return chunk.get_precedence() <= 13 ? `(${chunk.render()})` : chunk.render();
					}
				})
				.join(' + ');
	}

	get_static_value() {
		if (this.is_spread || this.is_dynamic) return null;

		return this.is_true
			? true
			: this.chunks[0]
				// method should be called only when `is_static = true`
				? (this.chunks[0] as Text).data
				: '';
	}
}
action-custom-event-handler-node-context
action-custom-event-handler-with-context
binding-contenteditable-html
binding-contenteditable-html-initial
binding-contenteditable-text
binding-contenteditable-text-initial
binding-input-checkbox-deep-contextual
binding-input-checkbox-deep-contextual-b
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
binding-textarea
binding-this-no-innerhtml
binding-this-with-context
context-api
context-api-b
contextual-callback
contextual-callback-b
deconflict-contexts
each-block-deconflict-name-context
each-block-keyed-html
each-block-keyed-html-b
each-block-text-node
escaped-text
event-handler-each-context
event-handler-each-context-invalidation
head-if-else-raw-dynamic
head-raw-dynamic
html-entities
html-entities-inside-elements
html-non-entities-inside-elements
if-block-elseif-text
ignore-unchanged-raw
innerhtml-interpolated-literal
isolated-text
module-context
module-context-with-instance-script
raw-anchor-first-child
raw-anchor-first-last-child
raw-anchor-last-child
raw-anchor-next-previous-sibling
raw-anchor-next-sibling
raw-anchor-previous-sibling
raw-mustache-before-element
raw-mustaches
raw-mustaches-preserved
set-null-text-node
single-text-node
store-contextual
textarea-children
textarea-value
transition-js-context
window-event-context
64094f63 set data- attributes like regular attributes (#3337)
21d56c9e Tidy up (#2252)

~~~

**Solver note**

~~~
The `{expr}` cache in the shared Tag.ts is also used by `{@html}`, and `<title>` and attributes make the same comparison. I'm checking how null behaves and whether anything else caches by identity before writing tests.


~~~

#### 12. bash

~~~
cat src/compiler/compile/render_dom/wrappers/shared/Tag.ts src/compiler/compile/render_dom/wrappers/MustacheTag.ts src/compiler/compile/render_dom/wrappers/RawMustacheTag.ts; sed -n 20,110p src/compiler/compile/render_dom/wrappers/Title.ts; sed -n 55,80p src/compiler/compile/nodes/Attribute.ts; grep -rn "!== (" src/compiler/compile/render_dom; grep -n "class HtmlTag" -A45 src/runtime/internal/dom.ts; cat src/compiler/compile/render_ssr/handlers/{RawMustacheTag,Tag,HtmlTag}.ts; grep -n "function attr\b\|function attr(" -A5 src/runtime/internal/dom.ts
~~~

**Result 12**

~~~
exit code 0, 0.3s
import Wrapper from './Wrapper';
import Renderer from '../../Renderer';
import Block from '../../Block';
import MustacheTag from '../../../nodes/MustacheTag';
import RawMustacheTag from '../../../nodes/RawMustacheTag';

export default class Tag extends Wrapper {
	node: MustacheTag | RawMustacheTag;

	constructor(renderer: Renderer, block: Block, parent: Wrapper, node: MustacheTag | RawMustacheTag) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();

		block.add_dependencies(node.expression.dependencies);
	}

	rename_this_method(
		block: Block,
		update: ((value: string) => string)
	) {
		const dependencies = this.node.expression.dynamic_dependencies();
		const snippet = this.node.expression.render(block);

		const value = this.node.should_cache && block.get_unique_name(`${this.var}_value`);
		const content = this.node.should_cache ? value : snippet;

		if (this.node.should_cache) block.add_variable(value, snippet);

		if (dependencies.length > 0) {
			const changed_check = (
				(block.has_outros ? `!#current || ` : '') +
				dependencies.map((dependency: string) => `changed.${dependency}`).join(' || ')
			);

			const update_cached_value = `${value} !== (${value} = ${snippet})`;

			const condition = this.node.should_cache
				? `(${changed_check}) && ${update_cached_value}`
				: changed_check;

			block.builders.update.add_conditional(
				condition,
				update(content)
			);
		}

		return { init: content };
	}
}import Renderer from '../Renderer';
import Block from '../Block';
import Tag from './shared/Tag';
import Wrapper from './shared/Wrapper';
import MustacheTag from '../../nodes/MustacheTag';
import RawMustacheTag from '../../nodes/RawMustacheTag';

export default class MustacheTagWrapper extends Tag {
	var = 't';

	constructor(renderer: Renderer, block: Block, parent: Wrapper, node: MustacheTag | RawMustacheTag) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();
	}

	render(block: Block, parent_node: string, parent_nodes: string) {
		const { init } = this.rename_this_method(
			block,
			value => `@set_data(${this.var}, ${value});`
		);

		block.add_element(
			this.var,
			`@text(${init})`,
			parent_nodes && `@claim_text(${parent_nodes}, ${init})`,
			parent_node
		);
	}
}
import Renderer from '../Renderer';
import Block from '../Block';
import Tag from './shared/Tag';
import Wrapper from './shared/Wrapper';
import MustacheTag from '../../nodes/MustacheTag';
import RawMustacheTag from '../../nodes/RawMustacheTag';

export default class RawMustacheTagWrapper extends Tag {
	var = 'raw';

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: MustacheTag | RawMustacheTag
	) {
		super(renderer, block, parent, node);
		this.cannot_use_innerhtml();
	}

	render(block: Block, parent_node: string, _parent_nodes: string) {
		const in_head = parent_node === '@_document.head';

		const can_use_innerhtml = !in_head && parent_node && !this.prev && !this.next;

		if (can_use_innerhtml) {
			const insert = content => `${parent_node}.innerHTML = ${content};`;

			const { init } = this.rename_this_method(
				block,
				content => insert(content)
			);

			block.builders.mount.add_line(insert(init));
		}

		else {
			const needs_anchor = in_head || (this.next && !this.next.is_dom_node());

			const html_tag = block.get_unique_name('html_tag');
			const html_anchor = needs_anchor && block.get_unique_name('html_anchor');

			block.add_variable(html_tag);

			const { init } = this.rename_this_method(
				block,
				content => `${html_tag}.p(${content});`
			);

			const update_anchor = in_head ? 'null' : needs_anchor ? html_anchor : this.next ? this.next.var : 'null';

			block.builders.hydrate.add_line(`${html_tag} = new @HtmlTag(${init}, ${update_anchor});`);
			block.builders.mount.add_line(`${html_tag}.m(${parent_node || '#target'}${parent_node ? '' : ', anchor'});`);

			if (needs_anchor) {
				block.add_element(html_anchor, '@empty()', '@empty()', parent_node);
			}

			if (!parent_node || in_head) {
				block.builders.destroy.add_conditional('detaching', `${html_tag}.d();`);
			}
		}
	}
}
		super(renderer, block, parent, node);
	}

	render(block: Block, _parent_node: string, _parent_nodes: string) {
		const is_dynamic = !!this.node.children.find(node => node.type !== 'Text');

		if (is_dynamic) {
			let value;

			const all_dependencies = new Set();

			// TODO some of this code is repeated in Tag.ts — would be good to
			// DRY it out if that's possible without introducing crazy indirection
			if (this.node.children.length === 1) {
				// single {tag} — may be a non-string
				// @ts-ignore todo: check this
				const { expression } = this.node.children[0];
				value = expression.render(block);
				add_to_set(all_dependencies, expression.dependencies);
			} else {
				// '{foo} {bar}' — treat as string concatenation
				value =
					(this.node.children[0].type === 'Text' ? '' : `"" + `) +
					this.node.children
						.map((chunk) => {
							if (chunk.type === 'Text') {
								return stringify(chunk.data);
							} else {
								// @ts-ignore todo: check this
								const snippet = chunk.expression.render(block);
								// @ts-ignore todo: check this
								chunk.expression.dependencies.forEach(d => {
									all_dependencies.add(d);
								});

								// @ts-ignore todo: check this
								return chunk.expression.get_precedence() <= 13 ? `(${snippet})` : snippet;
							}
						})
						.join(' + ');
			}

			const last = this.node.should_cache && block.get_unique_name(
				`title_value`
			);

			if (this.node.should_cache) block.add_variable(last);

			const init = this.node.should_cache ? `${last} = ${value}` : value;

			block.builders.init.add_line(
				`@_document.title = ${init};`
			);
			const updater = `@_document.title = ${this.node.should_cache ? last : value};`;

			if (all_dependencies.size) {
				const dependencies = Array.from(all_dependencies);
				const changed_check = (
					(block.has_outros ? `!#current || ` : '') +
					dependencies.map(dependency => `changed.${dependency}`).join(' || ')
				);

				const update_cached_value = `${last} !== (${last} = ${value})`;

				const condition = this.node.should_cache ?
					(dependencies.length ? `(${changed_check}) && ${update_cached_value}` : update_cached_value) :
					changed_check;

				block.builders.update.add_conditional(
					condition,
					updater
				);
			}
		} else {
			const value = this.node.children.length > 0
				? stringify((this.node.children[0] as Text).data)
				: '""';

			block.builders.hydrate.add_line(`@_document.title = ${value};`);
		}
	}
}
				: info.value.map(node => {
					if (node.type === 'Text') return node;

					this.is_static = false;

					const expression = new Expression(component, this, scope, node.expression);

					add_to_set(this.dependencies, expression.dependencies);
					return expression;
				});

			this.is_dynamic = this.dependencies.size > 0;

			this.should_cache = this.is_dynamic
				? this.chunks.length === 1
					// @ts-ignore todo: probably error
					? this.chunks[0].node.type !== 'Identifier' || scope.names.has(this.chunks[0].node.name)
					: true
				: false;
		}
	}

	get_dependencies() {
		if (this.is_spread) return this.expression.dynamic_dependencies();

		const dependencies = new Set();
src/compiler/compile/render_dom/wrappers/IfBlock.ts:256:				if (${current_block_type} !== (${current_block_type} = ${select_block_type}(ctx))) {
src/compiler/compile/render_dom/wrappers/Title.ts:82:				const update_cached_value = `${last} !== (${last} = ${value})`;
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:387:				if (${switch_value} !== (${switch_value} = ${snippet})) {
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:194:			`${promise} !== (${promise} = ${snippet})`,
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:35:			const update_cached_value = `${value} !== (${value} = ${snippet})`;
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:158:				const update_cached_value = `${last} !== (${last} = ${value})`;
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:156:				update_conditions.push(`${last} !== (${last} = ${this.snippet})`);
250:export class HtmlTag {
251-	e: HTMLElement;
252-	n: ChildNode[];
253-	t: HTMLElement;
254-	a: HTMLElement;
255-
256-	constructor(html: string, anchor: HTMLElement = null) {
257-		this.e = element('div');
258-		this.a = anchor;
259-		this.u(html);
260-	}
261-
262-	m(target: HTMLElement, anchor: HTMLElement = null) {
263-		for (let i = 0; i < this.n.length; i += 1) {
264-			insert(target, this.n[i], anchor);
265-		}
266-
267-		this.t = target;
268-	}
269-
270-	u(html: string) {
271-		this.e.innerHTML = html;
272-		this.n = Array.from(this.e.childNodes);
273-	}
274-
275-	p(html: string) {
276-		this.d();
277-		this.u(html);
278-		this.m(this.t, this.a);
279-	}
280-
281-	d() {
282-		this.n.forEach(detach);
283-	}
284-}
/usr/bin/cat: src/compiler/compile/render_ssr/handlers/RawMustacheTag.ts: No such file or directory
import { snip } from '../../utils/snip';
import Renderer, { RenderOptions } from '../Renderer';
export default function(node, renderer: Renderer, _options: RenderOptions) {
	const snippet = snip(node.expression);

	renderer.append(
		node.parent &&
		node.parent.type === 'Element' &&
		node.parent.name === 'style'
			? '${' + snippet + '}'
			: '${@escape(' + snippet + ')}'
	);
}
import { snip } from '../../utils/snip';
import Renderer, { RenderOptions } from '../Renderer';
import RawMustacheTag from '../../nodes/RawMustacheTag';

export default function(node: RawMustacheTag, renderer: Renderer, _options: RenderOptions) {
	renderer.append('${' + snip(node.expression) + '}');
}
83:export function attr(node: Element, attribute: string, value?: string) {
84-	if (value == null) node.removeAttribute(attribute);
85-	else node.setAttribute(attribute, value);
86-}
87-
88-export function set_attributes(node: Element & ElementCSSInlineStyle, attributes: { [x: string]: string }) {

~~~

#### 13. bash

~~~
cat > /tmp/n.js <<'E'
process.chdir('/testbed');const {JSDOM}=require('/testbed/node_modules/jsdom');const dom=new JSDOM('');global.window=dom.window;global.document=window.document;
const c=require('/testbed/compiler.js'),I=require('/testbed/internal');
for(const e of ['{o.x}','{@html o.x}','<i title={o.x}></i>','{x}','{@html x}'])for(const v of [null,undefined]){const s=`<script>export let o,x;</script>${e}`;const run=g=>{const m={exports:{}};new Function('require','exports','module',c.compile(s,{format:'cjs',generate:g}).js.code)(()=>I,m.exports,m);return m.exports.default||m.exports};
const t=document.createElement('main');new (run('dom'))({target:t,props:{o:{x:v},x:v}});console.log(e,v,'dom:',t.innerHTML,'ssr:',run('ssr').render({o:{x:v},x:v}).html)}
E
node /tmp/n.js; cat test/js/index.js; cat test/runtime/samples/set-null-text-node/*; cat .gitignore; git log --stat -3 --format='%h %s' -- test/js/samples/each-block-changed-check/expected.js
~~~

**Result 13**

~~~
exit code 0, 1.0s
{o.x} null dom: null ssr: null
{o.x} undefined dom: undefined ssr: undefined
{@html o.x} null dom:  ssr: null
{@html o.x} undefined dom: undefined ssr: undefined
<i title={o.x}></i> null dom: <i></i> ssr: <i></i>
<i title={o.x}></i> undefined dom: <i></i> ssr: <i></i>
{x} null dom: null ssr: null
{x} undefined dom: undefined ssr: undefined
{@html x} null dom:  ssr: null
{@html x} undefined dom: undefined ssr: undefined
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
export default {
	props: { foo: null },

	html: 'foo is null',

	test({ assert, component, target }) {
		component.foo = 42;
		assert.htmlEqual(target.innerHTML, 'foo is 42');

		component.foo = null;
		assert.htmlEqual(target.innerHTML, 'foo is null');
	}
};<script>
	export let foo;
</script>

foo is {foo}.idea
.DS_Store
.nyc_output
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
/test/sourcemaps/samples/*/output.js
/test/sourcemaps/samples/*/output.js.map
/test/sourcemaps/samples/*/output.css
/test/sourcemaps/samples/*/output.css.map
/yarn-error.log
_actual*.*
/types

/site/cypress/screenshots/
/site/__sapper__/
/site/.env
/site/.sessions
/site/static/svelte-app.json
/site/static/contributors.jpg
/site/static/workers
/site/scripts/svelte-app
/site/src/routes/_contributors.js
0c9ed461 correctly set mount anchor for HTML tags - fixes #2711

 test/js/samples/each-block-changed-check/expected.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
016158b6 more robust handling of html tags - fixes #3285

 test/js/samples/each-block-changed-check/expected.js | 12 +++++-------
 1 file changed, 5 insertions(+), 7 deletions(-)
a332b648 update tests (#1434) (#2935)

 test/js/samples/each-block-changed-check/expected.js | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)

~~~

**Solver note**

~~~
Plain JS string conversion and the sibling forms' behavior settle the expected values, so I'm writing the tests first.


~~~

#### 14. bash

~~~
cat test/runtime/samples/component-template-inline-mutation/* ; cat test/runtime/samples/instrumentation-script-update/_config.js | head -5; grep -rln "document.title" test/runtime/samples | head; grep -rn "select multiple" test/runtime/samples | head -4
~~~

**Result 14**

~~~
exit code 0, 0.4s
<script>
  let count = 0;
</script>

<button on:click="{() => count += 1}">{count}</button>export default {
	async test({ assert, target }) {
		const btns = target.querySelectorAll('button');
		const event = new window.MouseEvent('click');

		await btns[0].dispatchEvent(event);
		await btns[0].dispatchEvent(event);
		await btns[1].dispatchEvent(event);
		await btns[1].dispatchEvent(event);
		await btns[1].dispatchEvent(event);

		assert.equal(btns[1].innerHTML, '3');
	}
};
<script>
	import Widget from './Widget.svelte';
</script>

<Widget />
<Widget />export default {
	html: `
		<button>foo</button>
		<p>x: 0</p>
	`,
test/runtime/samples/head-title-dynamic-simple/_config.js
test/runtime/samples/head-title-dynamic/_config.js
test/runtime/samples/head-raw-dynamic/_config.js
test/runtime/samples/head-title-static/_config.js
test/runtime/samples/head-if-block/_config.js
test/runtime/samples/head-title-empty/_config.js
test/runtime/samples/head-if-else-block/_config.js
test/runtime/samples/binding-select-multiple/main.svelte:5:<select multiple bind:value={selected}>
test/runtime/samples/binding-select-multiple/_config.js:9:		<select multiple>
test/runtime/samples/binding-select-multiple/_config.js:29:			<select multiple>
test/runtime/samples/binding-select-multiple/_config.js:43:			<select multiple>

~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/mutation-array-inside-object/main.svelte",
 "content": "<script>\n\texport let obj;\n\n\texport const actions = {\n\t\tsort() { obj.arr = obj.arr.sort(); },\n\t\tincrement() { obj.arr[0]++; },\n\t\tadd() { obj.arr[0] += 1; },\n\t\tassign() { obj.arr[0] = 2; },\n\t\tincrement_nested() { obj.arr2[0][0]++; },\n\t\tassign_nested() { obj.arr2[0][0] = 3; },\n\t\tself_assign() { obj.arr.push(7); obj = obj; }\n\t};\n</script>\n\n<p>{obj.arr}</p>\n<p>{obj.arr2}</p>\n<p>{obj.arr2[0]}</p>\n<p>{obj.missing || obj.arr}</p>\n<p>{@html obj.arr}</p>\n<p>a {@html obj.arr} b</p>\n<p title={obj.arr}></p>\n<p class={obj.arr2[0]}></p>\n{#each [obj.arr] as item}<p>{item}</p>{/each}\n<p>{obj.empty} {obj.nothing}</p>\n<p title={obj.empty}></p>\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/mutation-array-inside-object/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/mutation-array-inside-object/_config.js",
 "content": "const html = (arr, arr2, first) => `\n\t<p>${arr}</p>\n\t<p>${arr2}</p>\n\t<p>${first}</p>\n\t<p>${arr}</p>\n\t<p>${arr}</p>\n\t<p>a ${arr} b</p>\n\t<p title=\"${arr}\"></p>\n\t<p class=\"${first}\"></p>\n\t<p>${arr}</p>\n\t<p>null undefined</p>\n\t<p></p>\n`;\n\nexport default {\n\tget props() {\n\t\treturn { obj: { arr: [5, 3, 1], arr2: [[1, 2], [3]], empty: null } };\n\t},\n\n\thtml: html('5,3,1', '1,2,3', '1,2'),\n\n\tasync test({ assert, component, target }) {\n\t\tconst { actions } = component;\n\n\t\tconst check = async (name, ...expected) => {\n\t\t\tawait actions[name]();\n\t\t\tassert.htmlEqual(target.innerHTML, html(...expected), name);\n\t\t};\n\n\t\tawait check('sort', '1,3,5', '1,2,3', '1,2');\n\t\tawait check('increment', '2,3,5', '1,2,3', '1,2');\n\t\tawait check('add', '3,3,5', '1,2,3', '1,2');\n\t\tawait check('assign', '2,3,5', '1,2,3', '1,2');\n\t\tawait check('increment_nested', '2,3,5', '2,2,3', '2,2');\n\t\tawait check('assign_nested', '2,3,5', '3,2,3', '3,2');\n\t\tawait check('self_assign', '2,3,5,7', '3,2,3', '3,2');\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/mutation-array-inside-object/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/mutation-array-inside-object-template/main.svelte",
 "content": "<script>\n\tconst obj = { arr: [5, 3, 1], arr2: [[1, 2], [3]] };\n\t$: json = JSON.stringify(obj);\n</script>\n\n<svelte:head>\n\t<title>{obj.arr}</title>\n</svelte:head>\n\n<button on:click={() => obj.arr = obj.arr.sort()}></button>\n<button on:click={() => obj.arr[0]++}></button>\n<button on:click={() => obj.arr[0] += 1}></button>\n<button on:click={() => obj.arr[0] = 2}></button>\n<button on:click={() => obj.arr2[0][0]++}></button>\n<button on:click={() => obj.arr2[0][0] = 3}></button>\n\n<p>{obj.arr}</p>\n<p>{obj.arr2}</p>\n<p>{json}</p>\n\n<select multiple value={obj.arr}>\n\t<option value={1}>1</option>\n\t<option value={2}>2</option>\n</select>\n"
}
~~~

**Result 17**

~~~
Created test/runtime/samples/mutation-array-inside-object-template/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/runtime/samples/mutation-array-inside-object-template/_config.js",
 "content": "export default {\n\tasync test({ assert, target, window }) {\n\t\tconst buttons = target.querySelectorAll('button');\n\t\tconst paragraphs = target.querySelectorAll('p');\n\t\tconst options = target.querySelectorAll('option');\n\n\t\tconst check = (arr, arr2) => {\n\t\t\tassert.equal(paragraphs[0].textContent, String(arr));\n\t\t\tassert.equal(paragraphs[1].textContent, String(arr2));\n\t\t\tassert.equal(paragraphs[2].textContent, JSON.stringify({ arr, arr2 }));\n\t\t\tassert.equal(window.document.title, String(arr));\n\t\t\tassert.deepEqual(\n\t\t\t\tArray.from(options).map(o => o.selected),\n\t\t\t\t[arr.includes(1), arr.includes(2)]\n\t\t\t);\n\t\t};\n\n\t\tconst click = i => buttons[i].dispatchEvent(new window.MouseEvent('click'));\n\n\t\tcheck([5, 3, 1], [[1, 2], [3]]);\n\n\t\tawait click(0);\n\t\tcheck([1, 3, 5], [[1, 2], [3]]);\n\n\t\tawait click(1);\n\t\tcheck([2, 3, 5], [[1, 2], [3]]);\n\n\t\tawait click(2);\n\t\tcheck([3, 3, 5], [[1, 2], [3]]);\n\n\t\tawait click(3);\n\t\tcheck([2, 3, 5], [[1, 2], [3]]);\n\n\t\tawait click(4);\n\t\tcheck([2, 3, 5], [[2, 2], [3]]);\n\n\t\tawait click(5);\n\t\tcheck([2, 3, 5], [[3, 2], [3]]);\n\t}\n};\n"
}
~~~

**Result 18**

~~~
Created test/runtime/samples/mutation-array-inside-object-template/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. create

~~~
{
 "path": "test/runtime/samples/reactive-value-mutate-const-update/main.svelte",
 "content": "<script>\n\tconst obj = { arr: [1], arr2: [[1]] };\n\t$: json = JSON.stringify(obj);\n\n\tfunction increment() {\n\t\tobj.arr[0]++;\n\t}\n\n\tfunction decrement() {\n\t\t--obj.arr2[0][0];\n\t}\n</script>\n\n<button on:click={increment}>increment</button>\n<button on:click={decrement}>decrement</button>\n<p>{json}</p>\n"
}
~~~

**Result 19**

~~~
Created test/runtime/samples/reactive-value-mutate-const-update/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. create

~~~
{
 "path": "test/runtime/samples/reactive-value-mutate-const-update/_config.js",
 "content": "export default {\n\tasync test({ assert, target, window }) {\n\t\tconst [increment, decrement] = target.querySelectorAll('button');\n\t\tconst p = target.querySelector('p');\n\n\t\tassert.equal(p.textContent, '{\"arr\":[1],\"arr2\":[[1]]}');\n\n\t\tawait increment.dispatchEvent(new window.MouseEvent('click'));\n\t\tassert.equal(p.textContent, '{\"arr\":[2],\"arr2\":[[1]]}');\n\n\t\tawait decrement.dispatchEvent(new window.MouseEvent('click'));\n\t\tassert.equal(p.textContent, '{\"arr\":[2],\"arr2\":[[0]]}');\n\t}\n};\n"
}
~~~

**Result 20**

~~~
Created test/runtime/samples/reactive-value-mutate-const-update/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. create

~~~
{
 "path": "test/vars/samples/mutated-vs-reassigned-update/input.svelte",
 "content": "<script>\n\tlet count = 0;\n\tconst a = { n: [0] };\n\tconst b = { n: [0] };\n\n\tfunction increment() {\n\t\tcount++;\n\t\ta.n[0]++;\n\t}\n</script>\n\n<button on:click={increment}>{count} {a.n}</button>\n<button on:click={() => b.n[0]++}>{b.n}</button>\n"
}
~~~

**Result 21**

~~~
Created test/vars/samples/mutated-vs-reassigned-update/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. create

~~~
{
 "path": "test/vars/samples/mutated-vs-reassigned-update/_config.js",
 "content": "export default {\n\ttest(assert, vars) {\n\t\tconst flags = {};\n\t\tvars.forEach(({ name, mutated, reassigned }) => {\n\t\t\tflags[name] = { mutated, reassigned };\n\t\t});\n\n\t\tassert.deepEqual(flags, {\n\t\t\tcount: { mutated: false, reassigned: true },\n\t\t\ta: { mutated: true, reassigned: false },\n\t\t\tb: { mutated: true, reassigned: false },\n\t\t\tincrement: { mutated: false, reassigned: false }\n\t\t});\n\t}\n};\n"
}
~~~

**Result 22**

~~~
Created test/vars/samples/mutated-vs-reassigned-update/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
npx mocha --opts mocha.opts -g "mutat" 2>&1 | grep -E "✓|[0-9]+\)|passing|failing|^\s+[+-]|Error" | head -80
~~~

**Result 23**

~~~
exit code 0, 2.6s
    ✓ component-template-inline-mutation  (51ms)
    ✓ component-template-inline-mutation (with hydration)
   28: // (23:0) {#each [obj.arr] as item}
   64:     for (var i$ = 0; i$ < 1; i$ += 1) {
   93:             for (var i$ = 0; i$ < 1; i$ += 1) {
  136:             for (var i$ = 0; i$ < 1; i$ += 1) {
  154:             if ((changed.obj) && t2$_value$ !== (t2$_value$ = ctx.obj.arr2)) {
  185:                 for (var i$ = 0; i$ < each_value$.length; i$ += 1) {
  197:                 for (; i$ < 1; i$ += 1) {
  198:                     each_blocks$[i$].d(1);
  260:         self_assign() { obj.arr.push(7); $$invalidate('obj', obj); }
    1) mutation-array-inside-object
    2) mutation-array-inside-object (with hydration)
   62:                 listen$(button1$, "click", ctx.click_handler$_1),
   63:                 listen$(button2$, "click", ctx.click_handler$_2),
   64:                 listen$(button3$, "click", ctx.click_handler$_3),
   65:                 listen$(button4$, "click", ctx.click_handler$_4),
   66:                 listen$(button5$, "click", ctx.click_handler$_5)
   98:             for (var i$ = 0; i$ < select$.options.length; i$ += 1) {
  114:             if ((changed.obj) && t9$_value$ !== (t9$_value$ = ctx.obj.arr2)) {
  123:                 for (var i$ = 0; i$ < select$.options.length; i$ += 1) {
    3) mutation-array-inside-object-template
    4) mutation-array-inside-object-template (with hydration)
    ✓ mutation-tracking-across-sibling-scopes
    ✓ mutation-tracking-across-sibling-scopes (with hydration)
    ✓ reactive-value-mutate
    ✓ reactive-value-mutate (with hydration)
    ✓ reactive-value-mutate-const
    ✓ reactive-value-mutate-const (with hydration)
    5) reactive-value-mutate-const-update
    6) reactive-value-mutate-const-update (with hydration)
    ✓ component-template-inline-mutation
    ✓ mutation-array-inside-object
    ✓ mutation-array-inside-object-template
    ✓ mutation-tracking-across-sibling-scopes
    ✓ reactive-value-mutate
    ✓ reactive-value-mutate-const
    ✓ reactive-value-mutate-const-update
    ✓ mutated-vs-reassigned, generate: dom
    ✓ mutated-vs-reassigned, generate: ssr
    ✓ mutated-vs-reassigned, generate: false
    ✓ mutated-vs-reassigned-bindings, generate: dom
    ✓ mutated-vs-reassigned-bindings, generate: ssr
    ✓ mutated-vs-reassigned-bindings, generate: false
    7) mutated-vs-reassigned-update, generate: dom
    8) mutated-vs-reassigned-update, generate: ssr
    9) mutated-vs-reassigned-update, generate: false
  21 passing (441ms)
  9 failing
  1) runtime
      AssertionError [ERR_ASSERTION]: sort
      + expected - actual
      -<p>5,3,1</p><p>1,2,3</p><p>1,2</p><p>5,3,1</p><p>5,3,1</p><p>a
      -5,3,1
      -b</p><p title="5,3,1"></p><p class="1,2"></p><p>5,3,1</p><p>null
      +<p>1,3,5</p><p>1,2,3</p><p>1,2</p><p>1,3,5</p><p>1,3,5</p><p>a
      +1,3,5
      +b</p><p title="1,3,5"></p><p class="1,2"></p><p>1,3,5</p><p>null
      at Function.assert.htmlEqual (test/helpers.js:142:10)
      at check (test/runtime/samples/mutation-array-inside-object/_config.js:27:11)
      at Object.test (test/runtime/samples/mutation-array-inside-object/_config.js:30:3)
  2) runtime
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)
  3) runtime
      AssertionError [ERR_ASSERTION]: '5,3,1' == '1,3,5'
      + expected - actual
      -5,3,1
      +1,3,5
      at check (test/runtime/samples/mutation-array-inside-object-template/_config.js:8:11)
      at Object.test (test/runtime/samples/mutation-array-inside-object-template/_config.js:23:3)
  4) runtime
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)
  5) runtime
      AssertionError [ERR_ASSERTION]: '{"arr":[1],"arr2":[[1]]}' == '{"arr":[2],"arr2":[[1]]}'
      + expected - actual
      -{"arr":[1],"arr2":[[1]]}

~~~

**Assistant**

~~~
The new tests fail for the expected reasons. Now the source fix.
~~~

#### 24. edit

~~~
{
 "path": "src/compiler/compile/Component.ts",
 "old": "\t\t\t\t\tnames = [get_object(node.argument).name];\n\t\t\t\t}",
 "new": "\t\t\t\t\tdeep = node.argument.type === 'MemberExpression';\n\t\t\t\t\tnames = [get_object(node.argument).name];\n\t\t\t\t}"
}
~~~

**Result 24**

~~~
Edited src/compiler/compile/Component.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tconst { name } = get_object(node.argument);\n\t\t\t\t\t\tnames = [name];",
 "new": "\t\t\t\t\t\tdeep = node.argument.type === 'MemberExpression';\n\t\t\t\t\t\tnames = [get_object(node.argument).name];"
}
~~~

**Result 25**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "src/compiler/compile/nodes/shared/Expression.ts",
 "old": "\t// TODO move this into a render-dom wrapper?\n\trender(",
 "new": "\t// Cached values are compared with `!==`, which can't detect that an object\n\t// or array was mutated in place. Comparing what is actually displayed can\n\trender_as_string(block?: Block) {\n\t\tconst snippet = this.render(block);\n\t\treturn `${this.get_precedence() < 13 ? `(${snippet})` : snippet} + \"\"`;\n\t}\n\n\t// TODO move this into a render-dom wrapper?\n\trender("
}
~~~

**Result 26**

~~~
Edited src/compiler/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/shared/Tag.ts",
 "old": "\t\tconst snippet = this.node.expression.render(block);\n",
 "new": "\t\tconst snippet = this.node.should_cache\n\t\t\t? this.node.expression.render_as_string(block)\n\t\t\t: this.node.expression.render(block);\n"
}
~~~

**Result 27**

~~~
Edited src/compiler/compile/render_dom/wrappers/shared/Tag.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Title.ts",
 "old": "\t\t\t\tvalue = expression.render(block);",
 "new": "\t\t\t\tvalue = this.node.should_cache ? expression.render_as_string(block) : expression.render(block);"
}
~~~

**Result 28**

~~~
Edited src/compiler/compile/render_dom/wrappers/Title.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/Element/Attribute.ts",
 "old": "\t\t\t\tconst update_cached_value = `${last} !== (${last} = ${value})`;\n",
 "new": "\t\t\t\t// a single {tag} may be an object or array that was mutated in place, in\n\t\t\t\t// which case it has to be reapplied. (The value of a single <select>\n\t\t\t\t// is matched against its options by identity, so `!==` is enough)\n\t\t\t\tconst may_be_mutated = (\n\t\t\t\t\tthis.node.chunks.length === 1 &&\n\t\t\t\t\t!element.renderer.component.component_options.immutable &&\n\t\t\t\t\t(!is_select_value_attribute || element.node.get_static_attribute_value('multiple'))\n\t\t\t\t);\n\n\t\t\t\tconst update_cached_value = may_be_mutated\n\t\t\t\t\t? `@safe_not_equal(${last}, (${last} = ${value}))`\n\t\t\t\t\t: `${last} !== (${last} = ${value})`;\n"
}
~~~

**Result 29**

~~~
Edited src/compiler/compile/render_dom/wrappers/Element/Attribute.ts (1 replacement(s)).
~~~

#### 30. bash

~~~
{
 "command": "npm run build 2>&1 | grep -v Circular | tail -8; npx mocha --opts mocha.opts 2>&1 | sed -n '/ passing/,$p' | grep -vE \"node_modules|^\\s*$\" | cut -c1-160 | head -150; grep -n \"is_select_value\\|multiple\" src/compiler/compile/render_dom/wrappers/Element/Attribute.ts src/compiler/compile/nodes/Element.ts",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 19.1s
created transition/index.mjs, transition/index.js in 22ms

src/compiler/index.ts → compiler.js...
created compiler.js in 1s

> svelte@3.7.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  2306 passing (7s)
  39 pending
  14 failing
  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md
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
  3) js
       debug-foo:
      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tappend,\n' +
  '\tdestroy_each,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tset_data,\n' +
  '\tspace,\n' +
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tappend,\n' +
  '\tdestroy_each,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tset_data,\n' +
  '\tspace,\n' +
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild...
      + expected - actual
       }
       // (6:0) {#each things as thing}
       function create_each_block(ctx) {
      -	var span, t0_value = ctx.thing.name + "", t0, t1;
      +	var span, t0_value = ctx.thing.name, t0, t1;
        return {
            c: function create() {
                span = element("span");
--
                insert(target, t1, anchor);
            },
            p: function update(changed, ctx) {
      -			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name + "")) {
      +			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
                    set_data(t0, t0_value);
                }
                if (changed.foo) {
      at Context.<anonymous> (test/js/index.js:39:11)
      at processImmediate (node:internal/timers:466:21)
  4) js
       debug-foo-bar-baz-things:
      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tappend,\n' +
  '\tdestroy_each,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tset_data,\n' +
  '\tspace,\n' +
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tappend,\n' +
  '\tdestroy_each,\n' +
  '\tdetach,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tset_data,\n' +
  '\tspace,\n' +
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild...
      + expected - actual
       }
       // (8:0) {#each things as thing}
       function create_each_block(ctx) {
      -	var span, t0_value = ctx.thing.name + "", t0, t1;
      +	var span, t0_value = ctx.thing.name, t0, t1;
        return {
            c: function create() {
                span = element("span");
--
                insert(target, t1, anchor);
            },
            p: function update(changed, ctx) {
      -			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name + "")) {
      +			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name)) {
                    set_data(t0, t0_value);
                }
                if (changed.foo || changed.bar || changed.baz || changed.things) {
      at Context.<anonymous> (test/js/index.js:39:11)
      at processImmediate (node:internal/timers:466:21)
  5) js
       deconflict-builtins:
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:92:			const is_select_value_attribute =
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:95:			const should_cache = (this.node.should_cache || is_select_value_attribute);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:111:			} else if (is_select_value_attribute) {
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:113:				const is_multiple_select = element.node.get_static_attribute_value('multiple');
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:117:				const if_statement = is_multiple_select
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:152:			if (dependencies.length > 0 || is_select_value_attribute) {
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:164:					(!is_select_value_attribute || element.node.get_static_attribute_value('multiple'))
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:274:	multiple: { applies_to: ['input', 'select'] },
src/compiler/compile/nodes/Element.ts:512:						(attribute: Attribute) => attribute.name === 'multiple'
src/compiler/compile/nodes/Element.ts:517:							code: `dynamic-multiple-attribute`,
src/compiler/compile/nodes/Element.ts:518:							message: `'multiple' attribute cannot be dynamic if select uses two-way binding`

~~~

**Solver note**

~~~
The fix passes everything except the Chrome tests, and the remaining failures are generated-code snapshots that contain the buggy comparison, so they need updating. I'm confirming that the only difference is the added ` + ""` before I regenerate them.


~~~

#### 31. bash

~~~
for d in test/js/samples/*/; do if ! diff -q <(sed 's/[ \t]*$//' $d/expected.js) <(sed 's/[ \t]*$//' $d/_actual.js) >/dev/null; then n=$(diff -B <(sed 's/[ \t]*$//' $d/expected.js) <(sed 's/ + ""//g;s/[ \t]*$//' $d/_actual.js) | wc -l); echo "$d residual=$n"; grep -n '+ ""' $d/_actual.js | cut -c1-230; fi; done; node /tmp/m.js 2>/dev/null >/tmp/after.txt; wc -l /tmp/after.txt; cut -d'|' -f1,4 /tmp/after.txt | sort | uniq -c; grep -c '`+ ""`' /dev/null
~~~

#### 32. bash

~~~
cat > /tmp/p.js <<'E'
const c=require('/testbed/compiler.js');
for(const e of ['{a?b:o.x}','{a||b}','{o.a+o.b}','{a-o.b}','{typeof o}','{`x${o.a}`}','{[o.a]}','{(o.a,o.b)}','<i title={o.x}></i>','<select value={o.x}><option>1</option></select>','<svelte:options immutable/><i title={o.x}></i>','<input value={o.x}>'])
console.log(e,'=>',c.compile(`<script>export let a,b,o;</script>${e}`,{}).js.code.split('\n').filter(l=>/_value = |safe_not_equal\(/.test(l)&&!/for|init/.test(l)).map(s=>s.trim()).join('\n     '));
E
node /tmp/p.js; node /tmp/n.js; git diff src
~~~

**Result 31**

~~~
exit code 1, 8.3s
test/js/samples/debug-foo-bar-baz-things/ residual=0
28:	var span, t0_value = ctx.thing.name + "", t0, t1;
51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name + "")) {
test/js/samples/debug-foo/ residual=0
28:	var span, t0_value = ctx.thing.name + "", t0, t1;
51:			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name + "")) {
test/js/samples/deconflict-builtins/ residual=0
25:	var span, t_value = ctx.node + "", t;
39:			if ((changed.createElement) && t_value !== (t_value = ctx.node + "")) {
test/js/samples/dev-warning-missing-data-computed/ residual=0
20:	var p, t0_value = Math.max(0, ctx.foo) + "", t0, t1, t2;
43:			if ((changed.foo) && t0_value !== (t0_value = Math.max(0, ctx.foo) + "")) {
test/js/samples/each-block-array-literal/ residual=0
25:	var span, t_value = ctx.num + "", t;
39:			if ((changed.a || changed.b || changed.c || changed.d || changed.e) && t_value !== (t_value = ctx.num + "")) {
test/js/samples/each-block-changed-check/ residual=0
28:	var div, strong, t0, t1, span, t2_value = ctx.comment.author + "", t2, t3, t4_value = ctx.elapsed(ctx.comment.time, ctx.time) + "", t4, t5, t6, html_tag, raw_value = ctx.comment.html + "";
62:			if ((changed.comments) && t2_value !== (t2_value = ctx.comment.author + "")) {
66:			if ((changed.elapsed || changed.comments || changed.time) && t4_value !== (t4_value = ctx.elapsed(ctx.comment.time, ctx.time) + "")) {
70:			if ((changed.comments) && raw_value !== (raw_value = ctx.comment.html + "")) {
test/js/samples/each-block-keyed-animated/ residual=0
28:	var div, t_value = ctx.thing.name + "", t, rect, stop_animation = noop;
47:			if ((changed.things) && t_value !== (t_value = ctx.thing.name + "")) {
test/js/samples/each-block-keyed/ residual=0
26:	var div, t_value = ctx.thing.name + "", t;
45:			if ((changed.things) && t_value !== (t_value = ctx.thing.name + "")) {
test/js/samples/hoisted-const/ residual=0
15:	var b, t_value = get_answer() + "", t;
test/js/samples/hoisted-let/ residual=0
15:	var b, t_value = get_answer() + "", t;
test/js/samples/instrumentation-script-x-equals-x/ residual=0
18:	var button, t1, p, t2, t3_value = ctx.things.length + "", t3, dispose;
40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length + "")) {
test/js/samples/instrumentation-template-x-equals-x/ residual=0
18:	var button, t1, p, t2, t3_value = ctx.things.length + "", t3, dispose;
40:			if ((changed.things) && t3_value !== (t3_value = ctx.things.length + "")) {
168 /tmp/after.txt
     15 const | (obj.arr[0]) = 7
      9 const | (obj.arr[0])++
     15 const | ({a:obj.arr[0], ...obj.rest} = {a:9,b:1})
      6 const | ({a:obj.arr[0]=4} = {})
      6 const | ({a:obj.arr[0]} = {a:9})
      6 const | [obj.arr[0], ...obj.arr2[0]] = [9,8]
      6 const | [obj.arr[0]] = [9]
     15 export let | (obj.arr[0]) = 7
      5 export let | (obj.arr[0])++
     15 export let | ({a:obj.arr[0], ...obj.rest} = {a:9,b:1})
     15 let | (obj.arr[0]) = 7
      5 let | (obj.arr[0])++
     15 let | ({a:obj.arr[0], ...obj.rest} = {a:9,b:1})
     15 store | (obj.arr[0]) = 7
      5 store | (obj.arr[0])++
     15 store | ({a:obj.arr[0], ...obj.rest} = {a:9,b:1})
0

~~~

**Result 32**

~~~
exit code 0, 1.7s
{a?b:o.x} => var t_value = (ctx.a?ctx.b:ctx.o.x) + "", t;
     if ((changed.a || changed.b || changed.o) && t_value !== (t_value = (ctx.a?ctx.b:ctx.o.x) + "")) {
{a||b} => var t_value = (ctx.a||ctx.b) + "", t;
     if ((changed.a || changed.b) && t_value !== (t_value = (ctx.a||ctx.b) + "")) {
{o.a+o.b} => var t_value = ctx.o.a+ctx.o.b + "", t;
     if ((changed.o) && t_value !== (t_value = ctx.o.a+ctx.o.b + "")) {
{a-o.b} => var t_value = ctx.a-ctx.o.b + "", t;
     if ((changed.a || changed.o) && t_value !== (t_value = ctx.a-ctx.o.b + "")) {
{typeof o} => var t_value = typeof ctx.o + "", t;
     if ((changed.o) && t_value !== (t_value = typeof ctx.o + "")) {
{`x${o.a}`} => var t_value = (`x${ctx.o.a}`) + "", t;
     if ((changed.o) && t_value !== (t_value = (`x${ctx.o.a}`) + "")) {
{[o.a]} => var t_value = ([ctx.o.a]) + "", t;
     if ((changed.o) && t_value !== (t_value = ([ctx.o.a]) + "")) {
{(o.a,o.b)} => var t_value = (ctx.o.a,ctx.o.b) + "", t;
     if ((changed.o) && t_value !== (t_value = (ctx.o.a,ctx.o.b) + "")) {
<i title={o.x}></i> => attr(i, "title", i_title_value = ctx.o.x);
     if ((changed.o) && safe_not_equal(i_title_value, (i_title_value = ctx.o.x))) {
<select value={o.x}><option>1</option></select> => option.__value = "1";
     select_value_value = ctx.o.x;
     if ((changed.o) && select_value_value !== (select_value_value = ctx.o.x)) {
<svelte:options immutable/><i title={o.x}></i> => attr(i, "title", i_title_value = ctx.o.x);
     if ((changed.o) && i_title_value !== (i_title_value = ctx.o.x)) {
<input value={o.x}> => input.value = input_value_value = ctx.o.x;
     if ((changed.o) && safe_not_equal(input_value_value, (input_value_value = ctx.o.x))) {
{o.x} null dom: null ssr: null
{o.x} undefined dom: undefined ssr: undefined
{@html o.x} null dom: null ssr: null
{@html o.x} undefined dom: undefined ssr: undefined
<i title={o.x}></i> null dom: <i></i> ssr: <i></i>
<i title={o.x}></i> undefined dom: <i></i> ssr: <i></i>
{x} null dom: null ssr: null
{x} undefined dom: undefined ssr: undefined
{@html x} null dom:  ssr: null
{@html x} undefined dom: undefined ssr: undefined
diff --git a/src/compiler/compile/Component.ts b/src/compiler/compile/Component.ts
index 355ad0c4..c7b81fb2 100644
--- a/src/compiler/compile/Component.ts
+++ b/src/compiler/compile/Component.ts
@@ -750,6 +750,7 @@ export default class Component {
                        ? [get_object(node.left).name]
                        : extract_names(node.left);
                } else if (node.type === 'UpdateExpression') {
+					deep = node.argument.type === 'MemberExpression';
                    names = [get_object(node.argument).name];
                }

diff --git a/src/compiler/compile/nodes/shared/Expression.ts b/src/compiler/compile/nodes/shared/Expression.ts
index 938cd843..8fc9264a 100644
--- a/src/compiler/compile/nodes/shared/Expression.ts
+++ b/src/compiler/compile/nodes/shared/Expression.ts
@@ -173,8 +173,8 @@ export default class Expression {
                            ? [get_object(node.left).name]
                            : extract_names(node.left);
                    } else if (node.type === 'UpdateExpression') {
-						const { name } = get_object(node.argument);
-						names = [name];
+						deep = node.argument.type === 'MemberExpression';
+						names = [get_object(node.argument).name];
                    }
                }

@@ -221,6 +221,13 @@ export default class Expression {
        return this.node.type in precedence ? precedence[this.node.type](this.node) : 0;
    }

+	// Cached values are compared with `!==`, which can't detect that an object
+	// or array was mutated in place. Comparing what is actually displayed can
+	render_as_string(block?: Block) {
+		const snippet = this.render(block);
+		return `${this.get_precedence() < 13 ? `(${snippet})` : snippet} + ""`;
+	}
+
    // TODO move this into a render-dom wrapper?
    render(block?: Block) {
        if (this.rendered) return this.rendered;
diff --git a/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts b/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
index 3ced97dc..6459c57a 100644
--- a/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
+++ b/src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
@@ -155,7 +155,18 @@ export default class AttributeWrapper {
                    dependencies.map(dependency => `changed.${dependency}`).join(' || ')
                );

-				const update_cached_value = `${last} !== (${last} = ${value})`;
+				// a single {tag} may be an object or array that was mutated in place, in
+				// which case it has to be reapplied. (The value of a single <select>
+				// is matched against its options by identity, so `!==` is enough)
+				const may_be_mutated = (
+					this.node.chunks.length === 1 &&
+					!element.renderer.component.component_options.immutable &&
+					(!is_select_value_attribute || element.node.get_static_attribute_value('multiple'))
+				);
+
+				const update_cached_value = may_be_mutated
+					? `@safe_not_equal(${last}, (${last} = ${value}))`
+					: `${last} !== (${last} = ${value})`;

                const condition = should_cache
                    ? (dependencies.length ? `(${changed_check}) && ${update_cached_value}` : update_cached_value)
diff --git a/src/compiler/compile/render_dom/wrappers/Title.ts b/src/compiler/compile/render_dom/wrappers/Title.ts
index 302c9f1a..c831aa24 100644
--- a/src/compiler/compile/render_dom/wrappers/Title.ts
+++ b/src/compiler/compile/render_dom/wrappers/Title.ts
@@ -34,7 +34,7 @@ export default class TitleWrapper extends Wrapper {
                // single {tag} — may be a non-string
                // @ts-ignore todo: check this
                const { expression } = this.node.children[0];
-				value = expression.render(block);
+				value = this.node.should_cache ? expression.render_as_string(block) : expression.render(block);
                add_to_set(all_dependencies, expression.dependencies);
            } else {
                // '{foo} {bar}' — treat as string concatenation
diff --git a/src/compiler/compile/render_dom/wrappers/shared/Tag.ts b/src/compiler/compile/render_dom/wrappers/shared/Tag.ts
index 89567cbc..3193da47 100644
--- a/src/compiler/compile/render_dom/wrappers/shared/Tag.ts
+++ b/src/compiler/compile/render_dom/wrappers/shared/Tag.ts
@@ -19,7 +19,9 @@ export default class Tag extends Wrapper {
        update: ((value: string) => string)
    ) {
        const dependencies = this.node.expression.dynamic_dependencies();
-		const snippet = this.node.expression.render(block);
+		const snippet = this.node.should_cache
+			? this.node.expression.render_as_string(block)
+			: this.node.expression.render(block);

        const value = this.node.should_cache && block.get_unique_name(`${this.var}_value`);
        const content = this.node.should_cache ? value : snippet;

~~~

**Assistant**

~~~
The only snapshot difference is ` + ""`, and every statement from the issue now updates in every combination I tried. Updating the snapshots.
~~~

#### 33. edit

~~~
{
 "path": "test/js/samples/debug-foo-bar-baz-things/expected.js",
 "old": "t0_value = ctx.thing.name",
 "new": "t0_value = ctx.thing.name + \"\"",
 "replace_all": true
}
~~~

**Result 33**

~~~
Edited test/js/samples/debug-foo-bar-baz-things/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 34. edit

~~~
{
 "path": "test/js/samples/debug-foo/expected.js",
 "old": "t0_value = ctx.thing.name",
 "new": "t0_value = ctx.thing.name + \"\"",
 "replace_all": true
}
~~~

**Result 34**

~~~
Edited test/js/samples/debug-foo/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 35. edit

~~~
{
 "path": "test/js/samples/deconflict-builtins/expected.js",
 "old": "t_value = ctx.node",
 "new": "t_value = ctx.node + \"\"",
 "replace_all": true
}
~~~

**Result 35**

~~~
Edited test/js/samples/deconflict-builtins/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 36. edit

~~~
{
 "path": "test/js/samples/dev-warning-missing-data-computed/expected.js",
 "old": "t0_value = Math.max(0, ctx.foo)",
 "new": "t0_value = Math.max(0, ctx.foo) + \"\"",
 "replace_all": true
}
~~~

**Result 36**

~~~
Edited test/js/samples/dev-warning-missing-data-computed/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 37. edit

~~~
{
 "path": "test/js/samples/each-block-array-literal/expected.js",
 "old": "t_value = ctx.num",
 "new": "t_value = ctx.num + \"\"",
 "replace_all": true
}
~~~

**Result 37**

~~~
Edited test/js/samples/each-block-array-literal/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 38. edit

~~~
{
 "path": "test/js/samples/each-block-changed-check/expected.js",
 "old": "t2_value = ctx.comment.author",
 "new": "t2_value = ctx.comment.author + \"\"",
 "replace_all": true
}
~~~

**Result 38**

~~~
Edited test/js/samples/each-block-changed-check/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 39. edit

~~~
{
 "path": "test/js/samples/each-block-changed-check/expected.js",
 "old": "t4_value = ctx.elapsed(ctx.comment.time, ctx.time)",
 "new": "t4_value = ctx.elapsed(ctx.comment.time, ctx.time) + \"\"",
 "replace_all": true
}
~~~

**Result 39**

~~~
Edited test/js/samples/each-block-changed-check/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 40. edit

~~~
{
 "path": "test/js/samples/each-block-changed-check/expected.js",
 "old": "raw_value = ctx.comment.html",
 "new": "raw_value = ctx.comment.html + \"\"",
 "replace_all": true
}
~~~

**Result 40**

~~~
Edited test/js/samples/each-block-changed-check/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 41. edit

~~~
{
 "path": "test/js/samples/each-block-keyed-animated/expected.js",
 "old": "t_value = ctx.thing.name",
 "new": "t_value = ctx.thing.name + \"\"",
 "replace_all": true
}
~~~

**Result 41**

~~~
Edited test/js/samples/each-block-keyed-animated/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 42. edit

~~~
{
 "path": "test/js/samples/each-block-keyed/expected.js",
 "old": "t_value = ctx.thing.name",
 "new": "t_value = ctx.thing.name + \"\"",
 "replace_all": true
}
~~~

**Result 42**

~~~
Edited test/js/samples/each-block-keyed/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 43. edit

~~~
{
 "path": "test/js/samples/hoisted-const/expected.js",
 "old": "t_value = get_answer()",
 "new": "t_value = get_answer() + \"\""
}
~~~

**Result 43**

~~~
Edited test/js/samples/hoisted-const/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 44. edit

~~~
{
 "path": "test/js/samples/hoisted-let/expected.js",
 "old": "t_value = get_answer()",
 "new": "t_value = get_answer() + \"\""
}
~~~

**Result 44**

~~~
Edited test/js/samples/hoisted-let/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 45. edit

~~~
{
 "path": "test/js/samples/instrumentation-script-x-equals-x/expected.js",
 "old": "t3_value = ctx.things.length",
 "new": "t3_value = ctx.things.length + \"\"",
 "replace_all": true
}
~~~

**Result 45**

~~~
Edited test/js/samples/instrumentation-script-x-equals-x/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 46. edit

~~~
{
 "path": "test/js/samples/instrumentation-template-x-equals-x/expected.js",
 "old": "t3_value = ctx.things.length",
 "new": "t3_value = ctx.things.length + \"\"",
 "replace_all": true
}
~~~

**Result 46**

~~~
Edited test/js/samples/instrumentation-template-x-equals-x/expected.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 47. bash

~~~
{
 "command": "npx mocha --opts mocha.opts 2>&1 | sed -n '/ passing/,$p' | grep -vE \"node_modules|^\\s*$\" | cut -c1-140 | head -40; git status --short",
 "timeout_s": 600
}
~~~

**Result 47**

~~~
exit code 0, 11.7s
  2318 passing (9s)
  39 pending
  2 failing
  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md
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
 M package-lock.json
 M package.json
 M src/compiler/compile/Component.ts
 M src/compiler/compile/nodes/shared/Expression.ts
 M src/compiler/compile/render_dom/wrappers/Element/Attribute.ts
 M src/compiler/compile/render_dom/wrappers/Title.ts
 M src/compiler/compile/render_dom/wrappers/shared/Tag.ts
 M test/js/samples/debug-foo-bar-baz-things/expected.js
 M test/js/samples/debug-foo/expected.js
 M test/js/samples/deconflict-builtins/expected.js
 M test/js/samples/dev-warning-missing-data-computed/expected.js
 M test/js/samples/each-block-array-literal/expected.js
 M test/js/samples/each-block-changed-check/expected.js
 M test/js/samples/each-block-keyed-animated/expected.js
 M test/js/samples/each-block-keyed/expected.js
 M test/js/samples/hoisted-const/expected.js
 M test/js/samples/hoisted-let/expected.js
 M test/js/samples/instrumentation-script-x-equals-x/expected.js
 M test/js/samples/instrumentation-template-x-equals-x/expected.js
?? test/runtime/samples/mutation-array-inside-object-template/
?? test/runtime/samples/mutation-array-inside-object/
?? test/runtime/samples/reactive-value-mutate-const-update/
?? test/vars/samples/mutated-vs-reassigned-update/

~~~

**Assistant**

~~~
All six statements from the issue now update the view, both from `<script>` and from inline handlers. The full suite passes, except for two `custom-elements` failures that were there before my change because Chrome can't launch in this container.

**You need to update 12 existing snapshots.** The `expected.js` files under `test/js/samples` contained the faulty comparison word for word, so any fix changes them. The only difference is the added ` + ""`. I updated them here, but test files are left out of the patch, so those 12 tests will fail until the snapshots are updated on your side.

## Causes
- **Stale text:** `{obj.arr}` was only redrawn if `obj.arr` was a different array than before. Sorting or editing it in place keeps the same array, so nothing changed on screen.
- **Missed `$:` updates:** `obj.arr[0]++` was recorded as reassigning `obj` rather than changing its contents. With `const obj`, `$:` statements that used it never re-ran.

## Fix
- **Text, `{@html}` and `<title>`:** these now compare the displayed string instead of the array itself (`shared/Tag.ts`, `Title.ts`, `Expression.ts`).
- **Attributes:** ones like `title={obj.arr}`, and the value of `<select multiple>`, are re-applied when they hold an object or array. Components marked `immutable` behave as before.
- **`++` and `--` on a nested value:** these now count as changing the object, as `obj.arr[0] = 2` already did (`Component.ts`, `Expression.ts`).

I added three runtime tests and one `vars` test covering the issue's examples and these related cases.

## Worth knowing
- **`{@html obj.x}` with a `null` value now shows "null" in the browser.** It used to show nothing. This matches server rendering and plain `{obj.x}`, but anyone relying on the blank will need `{@html obj.x || ''}`.
- **Not fixed:** a few rarer forms can still leave the view stale. These are parenthesised targets like `(obj.arr[0])++`, a rest target like `...obj.rest`, and destructuring into a `const` object that `$:` reads.
~~~

Session completed.
