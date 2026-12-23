# sveltejs__svelte-2185

Local evaluation result: resolved.

Submitted patch SHA-256: `1ece2bde94042de4f623cc820f524c748f39fafa06133554ff048293f5f72b9e`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | head -50; ls . test test/js; grep -rn "invalidate\|flatten_reference\|get_object\|getObject" src --include=*.ts | grep -v "^src/internal"
~~~

**Result 1**

~~~
exit code 0, 0.8s
ea88317f bump beta version
7ca4c408 site: deps
d0c7cce7 Merge pull request #2153 from bsssshhhhhhh/patch-2
4090925a Merge pull request #2172 from jches/gh/2165
c0191501 Merge pull request #2161 from sveltejs/gh-2129
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.0.0-beta.11",
  "description": "The magical disappearing UI framework",
  "module": "index.mjs",
  "main": "index",
  "files": [
    "compiler.js",
    "register.js",
    "index.*",
    "internal.*",
    "store.*",
    "transition.*",
    "easing.*",
    "motion.*",
    "svelte",
    "README.md"
  ],
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "test:unit": "mocha --require sucrase/register --recursive ./**/__test__.ts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "c8 mocha --opts mocha.coverage.opts",
    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "echo noop",
    "build": "rollup -c",
    "prepare": "npm run build",
    "dev": "rollup -cw",
    "pretest": "npm run build",
    "posttest": "agadoo src/internal/index.js",
    "prepublishOnly": "export PUBLISH=true && npm run lint && npm test"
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
.:
CHANGELOG.md
LICENSE
README.md
appveyor.yml
compiler.js
compiler.js.map
easing.js
easing.mjs
index.js
index.mjs
internal.js
internal.mjs
mocha.coverage.opts
mocha.opts
motion.js
motion.mjs
node_modules
package-lock.json
package.json
register.js
rollup.config.js
site
src
store.js
store.mjs
svelte
test
transition.js
transition.mjs
tsconfig.json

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
validator
vars

test/js:
README.md
index.js
samples
update.js
src/utils/getObject.ts:3:export default function getObject(node: Node) {
src/compile/render-dom/index.ts:10:import getObject from '../../utils/getObject';
src/compile/render-dom/index.ts:82:				${component.invalidate(component.componentOptions.props_object)};
src/compile/render-dom/index.ts:85:				`if ('${prop.export_name}' in $$props) ${component.invalidate(prop.name, `${prop.name} = $$props.${prop.export_name}`)};`
src/compile/render-dom/index.ts:88:				`if ('$$scope' in $$props) ${component.invalidate('$$scope', `$$scope = $$props.$$scope`)};`}
src/compile/render-dom/index.ts:169:						? [getObject(node.left).name]
src/compile/render-dom/index.ts:179:						code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
src/compile/render-dom/index.ts:195:					const { name } = getObject(node.argument);
src/compile/render-dom/index.ts:208:						const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');
src/compile/render-dom/index.ts:218:						const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');
src/compile/render-dom/index.ts:247:			const callback = `$value => { ${value} = $$value; $$invalidate('${value}', ${value}) }`;
src/compile/render-dom/index.ts:267:		args.push('$$props', '$$invalidate');
src/compile/render-dom/index.ts:339:				statements.push(`@subscribe($$self, ${name.slice(1)}, $$value => { ${name} = $$value; $$invalidate('${name}', ${name}); });`);
src/compile/render-dom/index.ts:353:			@subscribe($$self, ${name.slice(1)}, $$value => { ${name} = $$value; $$invalidate('${name}', ${name}); });
src/compile/render-dom/index.ts:394:				return `${$name}, $$unsubscribe_${name} = @noop, $$subscribe_${name} = () => { $$unsubscribe_${name}(); $$unsubscribe_${name} = ${name}.subscribe($$value => { ${$name} = $$value; $$invalidate('${$name}', ${$name}); }) }`
src/compile/render-dom/wrappers/InlineComponent/index.ts:12:import getObject from '../../../../utils/getObject';
src/compile/render-dom/wrappers/InlineComponent/index.ts:50:				const { name } = getObject(binding.expression.node);
src/compile/render-dom/wrappers/InlineComponent/index.ts:260:					// TODO we need to invalidate... something
src/compile/render-dom/wrappers/InlineComponent/index.ts:269:						${object && component.invalidate(object)}
src/compile/render-dom/wrappers/InlineComponent/index.ts:344:					return ${component.invalidate(dependencies[0])}
src/compile/render-dom/wrappers/Window.ts:129:					${props.map(prop => `${prop.name} = window.${prop.value}; $$invalidate('${prop.name}', ${prop.name});`)}
src/compile/render-dom/wrappers/Element/index.ts:469:					${Array.from(dependencies).filter(dep => dep[0] !== '$').map(dep => `${this.renderer.component.invalidate(dep)};`)}
src/compile/render-dom/wrappers/Element/index.ts:536:					${renderer.component.invalidate(object)};
src/compile/render-dom/wrappers/Element/index.ts:694:					block.builders.outro.addLine(`if (${introName}) ${introName}.invalidate();`);
src/compile/render-dom/wrappers/Element/Binding.ts:4:import getObject from '../../../../utils/getObject';
src/compile/render-dom/wrappers/Element/Binding.ts:55:			const { name } = getObject(this.node.expression.node);
src/compile/render-dom/wrappers/Element/Binding.ts:61:		this.object = getObject(this.node.expression.node).name;
src/compile/Component.ts:22:import getObject from '../utils/getObject';
src/compile/Component.ts:681:						? [getObject(node.left).name]
src/compile/Component.ts:684:					names = [getObject(node.argument).name];
src/compile/Component.ts:718:					const object = getObject(node);
src/compile/Component.ts:735:	invalidate(name, value = name) {
src/compile/Component.ts:738:			return `$$subscribe_${name}(), $$invalidate('${name}', ${value})`;
src/compile/Component.ts:740:		return `$$invalidate('${name}', ${value})`;
src/compile/Component.ts:1052:							const { name } = getObject(node.left)
src/compile/Component.ts:1056:							const { name } = getObject(node.argument);
src/compile/Component.ts:1060:							const { name } = getObject(node);
src/compile/nodes/shared/Expression.ts:12:import getObject from '../../../utils/getObject';
src/compile/nodes/shared/Expression.ts:167:							? [getObject(node.left).name]
src/compile/nodes/shared/Expression.ts:170:						const { name } = getObject(node.argument);
src/compile/nodes/shared/Expression.ts:291:							? [getObject(node.left).name]
src/compile/nodes/shared/Expression.ts:301:							code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
src/compile/nodes/shared/Expression.ts:313:						const { name } = getObject(node.argument);
src/compile/nodes/shared/Expression.ts:367:							const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');
src/compile/nodes/shared/Expression.ts:442:							Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ')
src/compile/nodes/Binding.ts:2:import getObject from '../../utils/getObject';
src/compile/nodes/Binding.ts:30:		const { name } = getObject(this.expression.node);

~~~

#### 2. bash

~~~
cd /testbed; ls src/compile/utils src/utils; cat src/utils/get_object.ts src/utils/flatten_reference.ts src/compile/utils/invalidate.ts 2>/dev/null; ls test/js/samples | head -100; ls test/runtime/samples | grep -i "this\|invalid\|assign"
~~~

**Result 2**

~~~
exit code 0, 0.4s
/usr/bin/ls: cannot access 'src/compile/utils': No such file or directory
src/utils:
CodeBuilder.ts
__test__.ts
addToSet.ts
annotateWithScopes.ts
createDebuggingComment.ts
deindent.ts
error.ts
fixAttributeCasing.ts
flattenReference.ts
fullCharCodeAt.ts
fuzzymatch.ts
getCodeFrame.ts
getObject.ts
get_slot_data.ts
get_tail_snippet.ts
globalWhitelist.ts
hash.ts
indentation.ts
isValidIdentifier.ts
isVoidElementName.ts
list.ts
namespaces.ts
nodes_match.ts
patterns.ts
quoteIfNecessary.ts
removeCSSPrefix.ts
removeNode.ts
repeat.ts
replaceAsync.ts
reservedNames.ts
sanitize.ts
snip.ts
stringify.ts
stringifyProps.ts
stringify_attribute.ts
trim.ts
unpackDestructuring.ts
action
action-custom-event-handler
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
debug-ssr-foo
deconflict-builtins
deconflict-globals
dev-warning-missing-data-computed
do-use-dataset
dont-use-dataset-in-legacy
dont-use-dataset-in-svg
dynamic-import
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
use-elements-as-anchors
window-binding-scroll
action-custom-event-handler-this
action-this
assignment-in-init
assignment-to-computed-property
binding-this
binding-this-and-value
binding-this-component-reactive
binding-this-element-reactive
binding-this-no-innerhtml
binding-this-unset
binding-this-with-context
element-invalid-name
event-handler-each-this
event-handler-this-methods
initial-state-assign
instrumentation-script-multiple-assignments
instrumentation-template-multiple-assignments
reactive-values-subscript-assignment

~~~

#### 3. bash

~~~
cd /testbed; cat src/utils/getObject.ts src/utils/annotateWithScopes.ts src/utils/flattenReference.ts; sed -n 60,260p src/compile/render-dom/index.ts; git diff package.json; cat mocha.opts
~~~

#### 4. bash

~~~
cd /testbed; sed -n 110,470p src/compile/nodes/shared/Expression.ts
~~~

**Result 3**

~~~
exit code 0, 0.6s
import { Node } from '../interfaces';

export default function getObject(node: Node) {
	while (node.type === 'ParenthesizedExpression') node = node.expression;
	while (node.type === 'MemberExpression') node = node.object;
	return node;
}
import { walk } from 'estree-walker';
import isReference from 'is-reference';
import { Node } from '../interfaces';

export function createScopes(expression: Node) {
	const map = new WeakMap();

	const globals: Map<string, Node> = new Map();
	let scope = new Scope(null, false);

	walk(expression, {
		enter(node: Node, parent: Node) {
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

				node.params.forEach((param: Node) => {
					extractNames(param).forEach(name => {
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
				scope.addDeclaration(node);
			} else if (node.type === 'Identifier' && isReference(node, parent)) {
				if (!scope.has(node.name) && !globals.has(node.name)) {
					globals.set(node.name, node);
				}
			}
		},

		leave(node: Node) {
			if (map.has(node)) {
				scope = scope.parent;
			}
		},
	});

	scope.declarations.forEach((node, name) => {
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

	addDeclaration(node: Node) {
		if (node.kind === 'var' && this.block && this.parent) {
			this.parent.addDeclaration(node);
		} else if (node.type === 'VariableDeclaration') {
			const initialised = !!node.init;

			node.declarations.forEach((declarator: Node) => {
				extractNames(declarator.id).forEach(name => {
					this.declarations.set(name, node);
					if (initialised) this.initialised_declarations.add(name);
				});
			});
		} else {
			this.declarations.set(node.id.name, node);
		}
	}

	findOwner(name: string): Scope {
		if (this.declarations.has(name)) return this;
		return this.parent && this.parent.findOwner(name);
	}

	has(name: string): boolean {
		return (
			this.declarations.has(name) || (this.parent && this.parent.has(name))
		);
	}
}

export function extractNames(param: Node) {
	const names: string[] = [];
	extractors[param.type](names, param);
	return names;
}

const extractors = {
	Identifier(names: string[], param: Node) {
		names.push(param.name);
	},

	ObjectPattern(names: string[], param: Node) {
		param.properties.forEach((prop: Node) => {
			if (prop.type === 'RestElement') {
				names.push(prop.argument.name);
			} else {
				extractors[prop.value.type](names, prop.value);
			}
		});
	},

	ArrayPattern(names: string[], param: Node) {
		param.elements.forEach((element: Node) => {
			if (element) extractors[element.type](names, element);
		});
	},

	RestElement(names: string[], param: Node) {
		extractors[param.argument.type](names, param.argument);
	},

	AssignmentPattern(names: string[], param: Node) {
		extractors[param.left.type](names, param.left);
	},
};
import { Node } from '../interfaces';

export default function flattenReference(node: Node) {
	if (node.type === 'Expression') throw new Error('bad');
	const nodes = [];
	const parts = [];
	const propEnd = node.end;

	while (node.type === 'MemberExpression') {
		if (node.computed) return null;

		nodes.unshift(node.property);
		parts.unshift(node.property.name);

		node = node.object;
	}

	const propStart = node.end;
	const name = node.type === 'Identifier'
		? node.name
		: node.type === 'ThisExpression' ? 'this' : null;

	if (!name) return null;

	parts.unshift(name);
	nodes.unshift(node);

	return { name, nodes, parts, keypath: `${name}[✂${propStart}-${propEnd}✂]` };
}
		block.builders.claim.addLine(
			'throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");'
		);
	}

	// TODO injecting CSS this way is kinda dirty. Maybe it should be an
	// explicit opt-in, or something?
	const should_add_css = (
		!options.customElement &&
		component.stylesheet.hasStyles &&
		options.css !== false
	);

	const props = component.vars.filter(variable => !variable.module && variable.export_name);
	const writable_props = props.filter(variable => variable.writable);

	const set = (component.componentOptions.props || writable_props.length > 0 || renderer.slots.size > 0)
		? deindent`
			$$props => {
				${component.componentOptions.props && deindent`
				if (!${component.componentOptions.props}) ${component.componentOptions.props} = {};
				@assign(${component.componentOptions.props}, $$props);
				${component.invalidate(component.componentOptions.props_object)};
				`}
				${writable_props.map(prop =>
				`if ('${prop.export_name}' in $$props) ${component.invalidate(prop.name, `${prop.name} = $$props.${prop.export_name}`)};`
				)}
				${renderer.slots.size > 0 &&
				`if ('$$scope' in $$props) ${component.invalidate('$$scope', `$$scope = $$props.$$scope`)};`}
			}
		`
		: null;

	const body = [];

	const not_equal = component.componentOptions.immutable ? `@not_equal` : `@safe_not_equal`;
	let dev_props_check;

	props.forEach(x => {
		const variable = component.var_lookup.get(x.name);

		if (variable.hoistable) {
			body.push(deindent`
				get ${x.export_name}() {
					return ${x.name};
				}
			`);
		} else {
			body.push(deindent`
				get ${x.export_name}() {
					return this.$$.ctx.${x.name};
				}
			`);
		}

		if (variable.writable && !renderer.readonly.has(x.export_name)) {
			body.push(deindent`
				set ${x.export_name}(${x.name}) {
					this.$set({ ${x.name} });
					@flush();
				}
			`);
		} else if (component.compileOptions.dev) {
			body.push(deindent`
				set ${x.export_name}(value) {
					throw new Error("<${component.tag}>: Cannot set read-only property '${x.export_name}'");
				}
			`);
		}
	});

	if (component.compileOptions.dev) {
		// TODO check no uunexpected props were passed, as well as
		// checking that expected ones were passed
		const expected = props.filter(prop => !prop.initialised);

		if (expected.length) {
			dev_props_check = deindent`
				const { ctx } = this.$$;
				const props = ${options.customElement ? `this.attributes` : `options.props || {}`};
				${expected.map(prop => deindent`
				if (ctx.${prop.name} === undefined && !('${prop.export_name}' in props)) {
					console.warn("<${component.tag}> was created without expected prop '${prop.export_name}'");
				}`)}
			`;
		}
	}

	// instrument assignments
	if (component.ast.instance) {
		let scope = component.instance_scope;
		let map = component.instance_scope_map;

		let pending_assignments = new Set();

		walk(component.ast.instance.content, {
			enter: (node, parent) => {
				if (map.has(node)) {
					scope = map.get(node);
				}
			},

			leave(node, parent) {
				if (map.has(node)) {
					scope = scope.parent;
				}

				if (node.type === 'AssignmentExpression') {
					const names = node.left.type === 'MemberExpression'
						? [getObject(node.left).name]
						: extractNames(node.left);

					if (node.operator === '=' && nodes_match(node.left, node.right)) {
						const dirty = names.filter(name => {
							return scope.findOwner(name) === component.instance_scope;
						});

						if (dirty.length) component.has_reactive_assignments = true;

						code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
					} else {
						names.forEach(name => {
							const owner = scope.findOwner(name);
							if (owner && owner !== component.instance_scope) return;

							const variable = component.var_lookup.get(name);
							if (variable && (variable.hoistable || variable.global || variable.module)) return;

							pending_assignments.add(name);
							component.has_reactive_assignments = true;
						});
					}
				}

				else if (node.type === 'UpdateExpression') {
					const { name } = getObject(node.argument);

					if (scope.findOwner(name) !== component.instance_scope) return;

					const variable = component.var_lookup.get(name);
					if (variable && variable.hoistable) return;

					pending_assignments.add(name);
					component.has_reactive_assignments = true;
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
			if (component.compileOptions.dev) {
				const validate_store = component.helper('validate_store');
				insert = `${validate_store}(${name}, '${name}'); ${insert}`;
			}

diff --git a/package.json b/package.json
index d202d271..ec245a9f 100644
--- a/package.json
+++ b/package.json
@@ -24,7 +24,7 @@
     "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "rollup -c",
     "prepare": "npm run build",
     "dev": "rollup -cw",
test/test.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
				// don't manipulate shorthand props twice
				if (key === 'value' && parent.shorthand) return;

				if (map.has(node)) {
					scope = map.get(node);
				}

				if (!function_expression && /FunctionExpression/.test(node.type)) {
					function_expression = node;
				}

				if (isReference(node, parent)) {
					const { name, nodes } = flattenReference(node);

					if (scope.has(name)) return;

					if (globalWhitelist.has(name) && !component.var_lookup.has(name)) return;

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
						expression.usesContext = true;

						contextual_dependencies.add(name);

						if (!function_expression) {
							template_scope.dependenciesForName.get(name).forEach(name => dependencies.add(name));
						}
					} else {
						if (!function_expression) {
							dependencies.add(name);
						}

						component.add_reference(name);
						component.warn_if_undefined(nodes[0], template_scope, true);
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
							? [getObject(node.left).name]
							: extractNames(node.left);
					} else if (node.type === 'UpdateExpression') {
						const { name } = getObject(node.argument);
						names = [name];
					}
				}

				if (names) {
					names.forEach(name => {
						if (template_scope.names.has(name)) {
							template_scope.dependenciesForName.get(name).forEach(name => {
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

			const variable = this.component.var_lookup.get(name);
			if (!variable) return false;

			if (variable.mutated || variable.reassigned) return true; // dynamic internal state
			if (!variable.module && variable.writable && variable.export_name) return true; // writable props
		});
	}

	getPrecedence() {
		return this.node.type in precedence ? precedence[this.node.type](this.node) : 0;
	}

	// TODO move this into a render-dom wrapper?
	render(block: Block) {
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

				if (isReference(node, parent)) {
					const { name, nodes } = flattenReference(node);

					if (scope.has(name)) return;
					if (globalWhitelist.has(name) && !component.var_lookup.has(name)) return;

					if (function_expression) {
						if (template_scope.names.has(name)) {
							contextual_dependencies.add(name);

							template_scope.dependenciesForName.get(name).forEach(dependency => {
								dependencies.add(dependency);
							});
						} else {
							dependencies.add(name);
							component.add_reference(name);
						}
					} else if (!is_synthetic && isContextual(component, template_scope, name)) {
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
							? [getObject(node.left).name]
							: extractNames(node.left);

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
						const { name } = getObject(node.argument);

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

					const name = component.getUniqueName(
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
							const insert = Array.from(pending_assignments).map(name => component.invalidate(name)).join('; ');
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
			block.maintainContext = true;
			declarations.forEach(declaration => {
				block.builders.init.addBlock(declaration);
			});

~~~

#### 5. bash

~~~
cd /testbed; sed -n 655,745p src/compile/Component.ts; sed -n 1000,1230p src/compile/Component.ts
~~~

**Result 5**

~~~
exit code 0, 0.3s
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
			enter(node, parent) {
				if (map.has(node)) {
					scope = map.get(node);
				}

				let names;
				let deep = false;

				if (node.type === 'AssignmentExpression') {
					deep = node.left.type === 'MemberExpression';

					names = deep
						? [getObject(node.left).name]
						: extractNames(node.left);
				} else if (node.type === 'UpdateExpression') {
					names = [getObject(node.argument).name];
				}

				if (names) {
					names.forEach(name => {
						if (scope.findOwner(name) === instance_scope) {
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
		})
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

				if (isReference(node, parent)) {
					const object = getObject(node);
					const { name } = object;

					if (name[0] === '$' && !scope.has(name)) {
						component.warn_if_undefined(object, null);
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

	invalidate(name, value = name) {
		const variable = this.var_lookup.get(name);
		if (variable && (variable.subscribable && variable.reassigned)) {
			return `$$subscribe_${name}(), $$invalidate('${name}', ${value})`;
		}
		return `$$invalidate('${name}', ${value})`;
	}

	rewrite_props(get_insert: (variable: Var) => string) {
		const component = this;
		const { code, instance_scope, instance_scope_map: map, componentOptions } = this;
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
			if (!checked.has(node) && is_hoistable(node)) {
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
				const dependencies = new Set();

				let scope = this.instance_scope;
				let map = this.instance_scope_map;

				walk(node.body, {
					enter(node, parent) {
						if (map.has(node)) {
							scope = map.get(node);
						}

						if (node.type === 'AssignmentExpression') {
							const { name } = getObject(node.left)
							assignees.add(name);
							dependencies.delete(name);
						} else if (node.type === 'UpdateExpression') {
							const { name } = getObject(node.argument);
							assignees.add(name);
							dependencies.delete(name);
						} else if (isReference(node, parent)) {
							const { name } = getObject(node);
							const owner = scope.findOwner(name);
							if ((!owner || owner === component.instance_scope) && (name[0] === '$' || component.var_lookup.has(name)) && !assignees.has(name)) {
								dependencies.add(name);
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

				unsorted_reactive_declarations.push({
					assignees,
					dependencies,
					node,
					injected: (
						node.body.type === 'ExpressionStatement' &&
						node.body.expression.type === 'AssignmentExpression' &&
						node.body.expression.left.type === 'Identifier' &&
						this.var_lookup.get(node.body.expression.left.name).injected
					)
				});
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

			if (declaration.dependencies.size === 0) {
				this.error(declaration.node, {
					code: 'invalid-reactive-declaration',
					message: 'Invalid reactive declaration — must depend on local state'
				});
			}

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
		const variable = this.var_lookup.get(name);

		if (!variable) return name;
		if (variable && variable.hoistable) return name;

		this.add_reference(name); // TODO we can probably remove most other occurrences of this
		return `ctx.${name}`;
	}

	warn_if_undefined(node, template_scope: TemplateScope, allow_implicit?: boolean) {
		let { name } = node;

		if (name[0] === '$') {
			name = name.slice(1);
			this.has_reactive_assignments = true;
		}

		if (allow_implicit && !this.ast.instance && !this.ast.module) return;
		if (this.var_lookup.has(name)) return;
		if (template_scope && template_scope.names.has(name)) return;
		if (globalWhitelist.has(name)) return;

		this.warn(node, {
			code: 'missing-declaration',
			message: `'${name}' is not defined`
		});
	}
}

function process_component_options(component: Component, nodes) {
	const componentOptions: ComponentOptions = {
		immutable: component.compileOptions.immutable || false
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

						if (typeof tag !== 'string') component.error(attribute, { code, message });

						if (!/^[a-zA-Z][a-zA-Z0-9]*-[a-zA-Z0-9-]+$/.test(tag)) {
							component.error(attribute, {
								code: `invalid-tag-property`,
								message: `tag name must be two or more words joined by the '-' character`
							});
						}

						componentOptions.tag = tag;
						break;
					}

					case 'namespace': {
						const code = 'invalid-namespace-attribute';
						const message = `The 'namespace' attribute must be a string literal representing a valid namespace`;
						const ns = get_value(attribute, code, message);


~~~

#### 6. bash

~~~
cd /testbed; for d in instrumentation-script-x-equals-x instrumentation-template-x-equals-x; do ls test/js/samples/$d; cat test/js/samples/$d/*; done; cat test/js/index.js; cat test/runtime/samples/event-handler-each-this/*; cat test/vars/index.js | head -60; ls test/vars/samples; git log --oneline -8 -- src/utils/getObject.ts src/compile/render-dom/index.ts
~~~

**Result 6**

~~~
exit code 0, 0.9s
expected.js
input.svelte
/* generated by Svelte vX.Y.Z */
import { SvelteComponent as SvelteComponent_1, addListener, append, createElement, createText, detachNode, init, insert, noop, safe_not_equal, setData } from "svelte/internal";

function create_fragment(ctx) {
	var button, text1, p, text2, text3_value = ctx.things.length, text3, dispose;

	return {
		c() {
			button = createElement("button");
			button.textContent = "foo";
			text1 = createText("\n\n");
			p = createElement("p");
			text2 = createText("number of things: ");
			text3 = createText(text3_value);
			dispose = addListener(button, "click", ctx.foo);
		},

		m(target, anchor) {
			insert(target, button, anchor);
			insert(target, text1, anchor);
			insert(target, p, anchor);
			append(p, text2);
			append(p, text3);
		},

		p(changed, ctx) {
			if ((changed.things) && text3_value !== (text3_value = ctx.things.length)) {
				setData(text3, text3_value);
			}
		},

		i: noop,
		o: noop,

		d(detach) {
			if (detach) {
				detachNode(button);
				detachNode(text1);
				detachNode(p);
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

class SvelteComponent extends SvelteComponent_1 {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal);
	}
}

export default SvelteComponent;<script>
	let things = [];

	function foo() {
		things.push(1);
		things = things;
	}
</script>

<button on:click={foo}>foo</button>

<p>number of things: {things.length}</p>expected.js
input.svelte
/* generated by Svelte vX.Y.Z */
import { SvelteComponent as SvelteComponent_1, addListener, append, createElement, createText, detachNode, init, insert, noop, safe_not_equal, setData } from "svelte/internal";

function create_fragment(ctx) {
	var button, text1, p, text2, text3_value = ctx.things.length, text3, dispose;

	return {
		c() {
			button = createElement("button");
			button.textContent = "foo";
			text1 = createText("\n\n");
			p = createElement("p");
			text2 = createText("number of things: ");
			text3 = createText(text3_value);
			dispose = addListener(button, "click", ctx.click_handler);
		},

		m(target, anchor) {
			insert(target, button, anchor);
			insert(target, text1, anchor);
			insert(target, p, anchor);
			append(p, text2);
			append(p, text3);
		},

		p(changed, ctx) {
			if ((changed.things) && text3_value !== (text3_value = ctx.things.length)) {
				setData(text3, text3_value);
			}
		},

		i: noop,
		o: noop,

		d(detach) {
			if (detach) {
				detachNode(button);
				detachNode(text1);
				detachNode(p);
			}

			dispose();
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let things = [];

	function click_handler() { things.push(1); $$invalidate('things', things) }

	return { things, click_handler };
}

class SvelteComponent extends SvelteComponent_1 {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal);
	}
}

export default SvelteComponent;<script>
	let things = [];
</script>

<button on:click="{() => { things.push(1); things = things }}">foo</button>

<p>number of things: {things.length}</p>import * as assert from "assert";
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
	props: {
		items: ['foo', 'bar', 'baz'],
	},

	html: `
		<button>foo</button>
		<button>bar</button>
		<button>baz</button>
	`,

	test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const event = new window.MouseEvent('click');

		const clicked = [];

		component.$on('clicked', event => {
			clicked.push(event.detail.node);
		});

		buttons[1].dispatchEvent(event);

		assert.equal(clicked.length, 1);
		assert.equal(clicked[0].nodeName, 'BUTTON');
		assert.equal(clicked[0].textContent, 'bar');
	}
};
<script>
	import { createEventDispatcher } from 'svelte';

	export let items;

	const dispatch = createEventDispatcher();
</script>

{#each items as item}
	<button on:click='{e => dispatch("clicked", { node: e.target })}'>{item}</button>
{/each}import * as fs from 'fs';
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
actions
animations
duplicate-globals
duplicate-non-hoistable
duplicate-vars
implicit
implicit-action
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
f124f3c0 unsubscribe and resubscribe when stores are reassigned - fixes #2014
534f6e54 init store values in situ - fixes #2015
9757fbfd move store subscriptions into a helper. broke a bunch of stuff, bear with me
70ddabde declare $vars up top
19f6727c handle implicit and explicit-but-undefined props — fixes #2024
a8fcc72d fix #2076
bf16bb89 only do dirty check for writable values - fixes #2052
539fbbd8 inject lets for reactive declarations where necessary - fixes #2059

~~~

#### 7. bash

~~~
cd /testbed; cat src/parse/acorn.ts; grep -rn "preserveParens\|ParenthesizedExpression" src; sed -n 925,1012p src/compile/Component.ts; grep -n "add_reference(name" -A12 src/compile/Component.ts | head -30; grep -rn "assignees" src | grep -v Component.ts; cat node_modules/is-reference/dist/is-reference.js; git log --stat -3 --format='%h %s' -- test/js/samples | head -60; git log --oneline -5 --diff-filter=A -- 'test/js/samples/*/input.svelte'
~~~

**Result 7**

~~~
exit code 0, 1.2s
import * as acorn from 'acorn';
import dynamicImport from 'acorn-dynamic-import';

const Parser = acorn.Parser.extend(dynamicImport);

export const parse = (source: string) => Parser.parse(source, {
	sourceType: 'module',
	ecmaVersion: 9,
	preserveParens: true
});

export const parseExpressionAt = (source: string, index: number) => Parser.parseExpressionAt(source, index, {
	ecmaVersion: 9,
	preserveParens: true
});src/utils/getObject.ts:4:	while (node.type === 'ParenthesizedExpression') node = node.expression;
src/compile/nodes/shared/Expression.ts:49:	ParenthesizedExpression: () => 20,
src/parse/acorn.ts:9:	preserveParens: true
src/parse/acorn.ts:14:	preserveParens: true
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
		let walking = new Set();

		const is_hoistable = fn_declaration => {
			if (fn_declaration.type === 'ExportNamedDeclaration') {
				fn_declaration = fn_declaration.declaration;
			}

			const instance_scope = this.instance_scope;
			let scope = this.instance_scope;
			let map = this.instance_scope_map;

			let hoistable = true;

			// handle cycles
			walking.add(fn_declaration);

			walk(fn_declaration, {
				enter(node, parent) {
					if (map.has(node)) {
						scope = map.get(node);
					}

					if (isReference(node, parent)) {
						const { name } = flattenReference(node);
						const owner = scope.findOwner(name);

						if (name[0] === '$' && !owner) {
							hoistable = false;
						}

						else if (owner === instance_scope) {
							if (name === fn_declaration.id.name) return;

							const variable = var_lookup.get(name);
							if (variable.hoistable) return;

							if (top_level_function_declarations.has(name)) {
								const other_declaration = top_level_function_declarations.get(name);

								if (walking.has(other_declaration)) {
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
175:	add_reference(name: string) {
176-		const variable = this.var_lookup.get(name);
177-
178-		if (variable) {
179-			variable.referenced = true;
180-		} else if (name[0] === '$') {
181-			this.add_var({
182-				name,
183-				injected: true,
184-				referenced: true,
185-				mutated: true,
186-				writable: true
187-			});
--
634:				this.add_reference(name.slice(1));
635-
636-				const variable = this.var_lookup.get(name.slice(1));
637-				variable.subscribable = true;
638-			} else {
639-				this.add_var({
640-					name,
641-					global: true
642-				});
643-			}
644-		});
645-
646-		this.extract_imports(script.content);
--
1152:		this.add_reference(name); // TODO we can probably remove most other occurrences of this
1153-		return `ctx.${name}`;
(function (global, factory) {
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
957093e8 update tests

 test/js/samples/dev-warning-missing-data-computed/expected.js       | 4 ++--
 .../samples/reactive-values-non-topologically-ordered/expected.js   | 6 +++---
 .../samples/reactive-values-non-writable-dependencies/expected.js   | 6 +++---
 3 files changed, 8 insertions(+), 8 deletions(-)
206a3d01 update tests

 test/js/samples/dynamic-import/expected.js         | 4 ++--
 test/js/samples/non-imported-component/expected.js | 2 +-
 2 files changed, 3 insertions(+), 3 deletions(-)
687e3522 rename .html files to .svelte

 .../action-custom-event-handler/{input.html => input.svelte}        | 0
 test/js/samples/action/{input.html => input.svelte}                 | 0
 test/js/samples/bind-width-height/{input.html => input.svelte}      | 0
 .../collapses-text-around-comments/{input.html => input.svelte}     | 0
 test/js/samples/component-static-array/{input.html => input.svelte} | 0
 .../samples/component-static-immutable/{input.html => input.svelte} | 0
 .../component-static-immutable2/{input.html => input.svelte}        | 0
 test/js/samples/component-static/{input.html => input.svelte}       | 0
 test/js/samples/computed-collapsed-if/{input.html => input.svelte}  | 0
 test/js/samples/css-media-query/{input.html => input.svelte}        | 0
 .../samples/css-shadow-dom-keyframes/{input.html => input.svelte}   | 0
 test/js/samples/debug-empty/{input.html => input.svelte}            | 0
 .../samples/debug-foo-bar-baz-things/{input.html => input.svelte}   | 0
 test/js/samples/debug-foo/{input.html => input.svelte}              | 0
 test/js/samples/debug-ssr-foo/{input.html => input.svelte}          | 0
 test/js/samples/deconflict-builtins/{input.html => input.svelte}    | 0
 test/js/samples/deconflict-globals/{input.html => input.svelte}     | 0
 .../dev-warning-missing-data-computed/{input.html => input.svelte}  | 0
 test/js/samples/do-use-dataset/{input.html => input.svelte}         | 0
 .../samples/dont-use-dataset-in-legacy/{input.html => input.svelte} | 0
 .../js/samples/dont-use-dataset-in-svg/{input.html => input.svelte} | 0
 test/js/samples/dynamic-import/input.html                           | 5 -----
 test/js/samples/dynamic-import/input.svelte                         | 5 +++++
 .../samples/each-block-changed-check/{input.html => input.svelte}   | 0
 .../samples/each-block-keyed-animated/{input.html => input.svelte}  | 0
 test/js/samples/each-block-keyed/{input.html => input.svelte}       | 0
 .../samples/event-handler-no-passive/{input.html => input.svelte}   | 0
 test/js/samples/event-modifiers/{input.html => input.svelte}        | 0
 test/js/samples/head-no-whitespace/{input.html => input.svelte}     | 0
 test/js/samples/hoisted-const/{input.html => input.svelte}          | 0
 test/js/samples/hoisted-let/{input.html => input.svelte}            | 0
 test/js/samples/if-block-no-update/{input.html => input.svelte}     | 0
 test/js/samples/if-block-simple/{input.html => input.svelte}        | 0
 .../inline-style-optimized-multiple/{input.html => input.svelte}    | 0
 .../samples/inline-style-optimized-url/{input.html => input.svelte} | 0
 test/js/samples/inline-style-optimized/{input.html => input.svelte} | 0
 .../samples/inline-style-unoptimized/{input.html => input.svelte}   | 0
 test/js/samples/input-files/{input.html => input.svelte}            | 0
 test/js/samples/input-range/{input.html => input.svelte}            | 0
 .../input-without-blowback-guard/{input.html => input.svelte}       | 0
 .../instrumentation-script-if-no-block/{input.html => input.svelte} | 0
 .../instrumentation-script-x-equals-x/{input.html => input.svelte}  | 0
 .../{input.html => input.svelte}                                    | 0
 .../{input.html => input.svelte}                                    | 0
 test/js/samples/legacy-input-type/{input.html => input.svelte}      | 0
 test/js/samples/media-bindings/{input.html => input.svelte}         | 0
 test/js/samples/non-imported-component/input.html                   | 6 ------
687e3522 rename .html files to .svelte

~~~

#### 8. bash

~~~
{
 "command": "cd /testbed; mkdir -p /tmp/t; cat > /tmp/t/try.js <<'EOF'\nconst svelte = require('/testbed/compiler.js');\nconst S = (s, m='') => `<script>\\nlet foo = {};\\n${s}\\n</script>\\n${m}`;\nconst cases = {\n issue: \"<script>\\n\\tfunction make_uppercase() {\\n\\t\\tthis.value = this.value.toUpperCase();\\n\\t}\\n</script>\\n<input on:input={make_uppercase}>\",\n script_update: S('function f(){ this.n++; --this.a.b; this.n += 1; }','<b on:click={f}/>'),\n script_mixed: S('function f(){ this.n = foo.x = 1; }','<b on:click={f}/>{foo.x}'),\n script_self: S('function f(){ this.value = this.value; }','<b on:click={f}/>'),\n script_call: S('function g(){return foo} function f(){ g().x = 1; g().y++; (foo||{}).z = 1 }','<b on:click={f}/>'),\n script_arrow: S('const f = () => this.x = 1; class A { constructor(){ this.a = 1; } }','<b on:click={f}/>'),\n script_paren: S('function f(){ (foo).x = 1; (foo.a).b = 2; (foo.a).c++; }','<b on:click={f}/>'),\n script_return: S('function f(){ return this.x = 1; }','<b on:click={f}/>'),\n script_destr: S('function f(){ [this.x] = [1]; }','<b on:click={f}/>'),\n script_local_self: S('function f(){ let a = 1; a = a; }','<b on:click={f}/>'),\n tpl_fn: S('','<b on:click={function(){ this.x = 1; }}/>'),\n tpl_noscript: '<b on:click={function(){ this.x = 1; }}/>',\n tpl_update: S('','<b on:click={function(){ this.x++; }}/>'),\n tpl_arrow: S('','<b on:click={() => this.x = 1}/>'),\n tpl_arrow_upd: S('','<b on:click={() => this.x++}/>'),\n tpl_mixed: S('','<b on:click={function(){ this.x = foo.x = 1; }}/>{foo.x}'),\n tpl_self: S('','<b on:click={function(){ this.x = this.x; }}/>'),\n tpl_self_arrow: S('','<b on:click={() => this.x = this.x}/>'),\n tpl_call: S('','<b on:click={() => foo.g().x = 1}/>'),\n tpl_call2: S('function g(){return foo}','<b on:click={() => g().x = 1}/>'),\n tpl_paren: S('','<b on:click={() => { (foo).x = 1; (foo.a).b = 2; }}/>'),\n tpl_each: S('let a=[1]','{#each a as i}<b on:click={function(){ this.x = i; }}/>{/each}'),\n undefined_name: S('function f(){ undefined_thing.x = 1; }','<b on:click={f}/>'),\n};\nfor (const k in cases) {\n  console.log('=== '+k);\n  try { const r = svelte.compile(cases[k],{dev:false}); const c = r.js.code;\n   const a=c.indexOf('from \"svelte/internal\";')+24, b=c.indexOf('function create_fragment'), d=c.indexOf('function instance'), e=c.indexOf('class SvelteComponent');\n   console.log(c.slice(a,b).trim()); console.log(d<0?'(no instance)':c.slice(d,e).trim()); console.log(c.match(/init\\(this.*/)[0], (c.match(/addListener.*/g)||[]).slice(1).join());\n  } catch(e){ console.log('ERR',e.message.slice(0,200)); }\n}\nEOF\nnpm run build 2>&1 | tail -5; node /tmp/t/try.js",
 "timeout_s": 300
}
~~~

**Result 8**

~~~
exit code 0, 7.5s
easing.mjs → easing.js...
created easing.js in 43ms

transition.mjs → transition.js...
created transition.js in 53ms
=== issue

(no instance)
init(this, options, null, create_fragment, safe_not_equal); addListener(input, "input", make_uppercase);
=== script_update

function instance($$self, $$props, $$invalidate) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_mixed

function instance($$self, $$props, $$invalidate) {
	let foo = {};
function f(){ this.n = foo.x = 1; $$invalidate('foo', foo); $$invalidate('undefined', undefined); }

	return { foo, f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_self

function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_call

function instance($$self, $$props, $$invalidate) {
	let foo = {};
function g(){return foo} function f(){ g().x = 1; $$invalidate('undefined', undefined); g().y++; (foo||{}).z = 1; $$invalidate('undefined', undefined); }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_arrow

function instance($$self, $$props, $$invalidate) {
	let foo = {};
const f = () => { const $$result = this.x = 1; $$invalidate('undefined', undefined); return $$result; }; class A { constructor(){ this.a = 1; $$invalidate('undefined', undefined); } }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_paren

function instance($$self, $$props, $$invalidate) {
	let foo = {};
function f(){ (foo).x = 1; $$invalidate('undefined', undefined); (foo.a).b = 2; $$invalidate('undefined', undefined); (foo.a).c++; }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_return

function instance($$self, $$props, $$invalidate) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_destr
ERR extractors[element.type] is not a function
=== script_local_self

function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== tpl_fn
ERR Cannot read properties of undefined (reading '0')
=== tpl_noscript
ERR Cannot read properties of undefined (reading '0')
=== tpl_update
ERR Cannot read properties of undefined (reading '0')
=== tpl_arrow
ERR Cannot read properties of undefined (reading '0')
=== tpl_arrow_upd
ERR Cannot read properties of undefined (reading '0')
=== tpl_mixed
ERR Cannot read properties of undefined (reading '0')
=== tpl_self
ERR Cannot read properties of undefined (reading '0')
=== tpl_self_arrow
ERR Cannot read properties of undefined (reading '0')
=== tpl_call
ERR Cannot read properties of undefined (reading '0')
=== tpl_call2
ERR Cannot read properties of undefined (reading '0')
=== tpl_paren
ERR Cannot read properties of undefined (reading '0')
=== tpl_each
ERR Cannot read properties of undefined (reading '0')
=== undefined_name

function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);

~~~

#### 9. bash

~~~
cd /testbed; cat test/js/samples/hoisted-let/*; cat test/js/samples/setup-method/*; cat test/runtime/samples/instrumentation-template-multiple-assignments/*; cat src/utils/nodes_match.ts; grep -n "\.component\.ctx\|function init\|\$\$invalidate\|safe_not_equal" -A8 src/internal/Component.js | sed -n 1,80p
~~~

**Result 9**

~~~
exit code 0, 0.4s
/* generated by Svelte vX.Y.Z */
import { SvelteComponent as SvelteComponent_1, append, createElement, createText, detachNode, init, insert, noop, safe_not_equal } from "svelte/internal";

function create_fragment(ctx) {
	var b, text_value = get_answer(), text;

	return {
		c() {
			b = createElement("b");
			text = createText(text_value);
		},

		m(target, anchor) {
			insert(target, b, anchor);
			append(b, text);
		},

		p: noop,
		i: noop,
		o: noop,

		d(detach) {
			if (detach) {
				detachNode(b);
			}
		}
	};
}

let ANSWER = 42;

function get_answer() { return ANSWER; }

class SvelteComponent extends SvelteComponent_1 {
	constructor(options) {
		super();
		init(this, options, null, create_fragment, safe_not_equal);
	}
}

export default SvelteComponent;<script>
	let ANSWER = 42;
	function get_answer() { return ANSWER; }
</script>

<b>{get_answer()}</b>/* generated by Svelte vX.Y.Z */
import { SvelteComponent as SvelteComponent_1, init, noop, safe_not_equal } from "svelte/internal";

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

const SOME_CONSTANT = 42;

function foo(bar) {
	console.log(bar);
}

class SvelteComponent extends SvelteComponent_1 {
	constructor(options) {
		super();
		init(this, options, null, create_fragment, safe_not_equal);
	}

	get foo() {
		return foo;
	}
}

export default SvelteComponent;
export { SOME_CONSTANT };<script context="module">
	export const SOME_CONSTANT = 42;
</script>

<script>
	export function foo(bar) {
		console.log(bar);
	}
</script>export default {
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
};<script>
	export let foo, bar;
</script>

<button on:click="{() => { foo = 4; bar = 2; }}">click me</button>

<p>foo: {foo}</p>
<p>bar: {bar}</p>export function nodes_match(a, b) {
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
}56:export function init(component, options, instance, create_fragment, not_equal) {
57-	const parent_component = current_component;
58-	set_current_component(component);
59-
60-	const props = options.props || {};
61-
62-	const $$ = component.$$ = {
63-		fragment: null,
64-		ctx: null,

~~~

**Assistant**

~~~
Tests first: the issue's example, then script and template siblings, and then what must keep invalidating.
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/js/samples/dont-invalidate-this/input.svelte",
 "content": "<script>\n\tfunction make_uppercase() {\n\t\tthis.value = this.value.toUpperCase();\n\t}\n</script>\n<input on:input={make_uppercase}>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/js/samples/dont-invalidate-this/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/js/samples/dont-invalidate-this/expected.js",
 "content": "/* generated by Svelte vX.Y.Z */\nimport { SvelteComponent as SvelteComponent_1, addListener, createElement, detachNode, init, insert, noop, safe_not_equal } from \"svelte/internal\";\n\nfunction create_fragment(ctx) {\n\tvar input, dispose;\n\n\treturn {\n\t\tc() {\n\t\t\tinput = createElement(\"input\");\n\t\t\tdispose = addListener(input, \"input\", make_uppercase);\n\t\t},\n\n\t\tm(target, anchor) {\n\t\t\tinsert(target, input, anchor);\n\t\t},\n\n\t\tp: noop,\n\t\ti: noop,\n\t\to: noop,\n\n\t\td(detach) {\n\t\t\tif (detach) {\n\t\t\t\tdetachNode(input);\n\t\t\t}\n\n\t\t\tdispose();\n\t\t}\n\t};\n}\n\nfunction make_uppercase() {\n\tthis.value = this.value.toUpperCase();\n}\n\nclass SvelteComponent extends SvelteComponent_1 {\n\tconstructor(options) {\n\t\tsuper();\n\t\tinit(this, options, null, create_fragment, safe_not_equal);\n\t}\n}\n\nexport default SvelteComponent;\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/js/samples/dont-invalidate-this/expected.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/js/samples/dont-invalidate-this-template/input.svelte",
 "content": "<input on:input=\"{function() { this.value = this.value.toUpperCase(); }}\">\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/js/samples/dont-invalidate-this-template/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/js/samples/dont-invalidate-this-template/expected.js",
 "content": "/* generated by Svelte vX.Y.Z */\nimport { SvelteComponent as SvelteComponent_1, addListener, createElement, detachNode, init, insert, noop, safe_not_equal } from \"svelte/internal\";\n\nfunction create_fragment(ctx) {\n\tvar input, dispose;\n\n\treturn {\n\t\tc() {\n\t\t\tinput = createElement(\"input\");\n\t\t\tdispose = addListener(input, \"input\", input_handler);\n\t\t},\n\n\t\tm(target, anchor) {\n\t\t\tinsert(target, input, anchor);\n\t\t},\n\n\t\tp: noop,\n\t\ti: noop,\n\t\to: noop,\n\n\t\td(detach) {\n\t\t\tif (detach) {\n\t\t\t\tdetachNode(input);\n\t\t\t}\n\n\t\t\tdispose();\n\t\t}\n\t};\n}\n\nfunction input_handler() { this.value = this.value.toUpperCase(); }\n\nclass SvelteComponent extends SvelteComponent_1 {\n\tconstructor(options) {\n\t\tsuper();\n\t\tinit(this, options, null, create_fragment, safe_not_equal);\n\t}\n}\n\nexport default SvelteComponent;\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/js/samples/dont-invalidate-this-template/expected.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/instrumentation-this-assignment/main.svelte",
 "content": "<script>\n\texport let state = { a: 0, b: 0 };\n\n\tfunction get_state() {\n\t\treturn state;\n\t}\n\n\tfunction script_handler() {\n\t\tthis.count = 1;\n\t\tthis.count++;\n\t\tthis.self = this.self;\n\t\tget_state().ignored = 1;\n\t}\n\n\tfunction script_mixed() {\n\t\tthis.value = state.a = 1;\n\t}\n\n\tfunction script_parens() {\n\t\t(state).a = 2;\n\t}\n</script>\n\n<button on:click={script_handler}>1</button>\n<button on:click=\"{function() { this.count = 1; this.count++; this.self = this.self; get_state().ignored = 2; }}\">2</button>\n<button on:click={script_mixed}>3</button>\n<button on:click=\"{function() { this.value = state.b = 1; }}\">4</button>\n<button on:click={script_parens}>5</button>\n<button on:click=\"{() => (state).b = 2}\">6</button>\n<button on:click=\"{() => get_state().ignored = 3}\">7</button>\n\n<p>{state.a} {state.b}</p>\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/instrumentation-this-assignment/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/instrumentation-this-assignment/_config.js",
 "content": "export default {\n\tasync test({ assert, component, target, window }) {\n\t\tconst buttons = target.querySelectorAll('button');\n\t\tconst p = target.querySelector('p');\n\t\tconst click = i => buttons[i].dispatchEvent(new window.MouseEvent('click'));\n\n\t\t// assigning to `this` works, including setters\n\t\tfor (const i of [0, 1]) {\n\t\t\tlet self = 0;\n\t\t\tObject.defineProperty(buttons[i], 'self', {\n\t\t\t\tget: () => self,\n\t\t\t\tset: value => { self = value + 1; }\n\t\t\t});\n\n\t\t\tawait click(i);\n\t\t\tassert.equal(buttons[i].count, 2);\n\t\t\tassert.equal(self, 1);\n\t\t}\n\n\t\t// assignments to component state still invalidate\n\t\tawait click(2);\n\t\tassert.equal(buttons[2].value, '1');\n\t\tassert.equal(p.textContent, '1 0');\n\n\t\tawait click(3);\n\t\tassert.equal(buttons[3].value, '1');\n\t\tassert.equal(p.textContent, '1 1');\n\n\t\tawait click(4);\n\t\tassert.equal(p.textContent, '2 1');\n\n\t\tawait click(5);\n\t\tassert.equal(p.textContent, '2 2');\n\n\t\tawait click(6);\n\t\tassert.equal(component.state.ignored, 3);\n\n\t\t// nothing without a name was invalidated\n\t\tassert.ok(!('undefined' in component.$$.ctx));\n\t}\n};\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/instrumentation-this-assignment/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts 2>&1 | grep -A150 \"passing\" | head -90; git status --short",
 "timeout_s": 600
}
~~~

**Result 16**

~~~
exit code 0, 98.6s
  1886 passing (2m)
  40 pending
  16 failing

  1) custom-elements
       custom-method:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) custom-elements
       escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) custom-elements
       html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) custom-elements
       html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) custom-elements
       new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) custom-elements
       new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  7) custom-elements
       no-missing-prop-warnings:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  8) custom-elements
       oncreate:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  9) custom-elements
       props:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves. (/testbed/test/test.js)
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  10) js
       dont-invalidate-this:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import { SvelteComponent as SvelteComponent_1, addListener, createElement, detachNode, init, insert, noop, safe_not_equal } from "svelte/internal";\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tvar input, dispose;\n' +
  '\n' +
  '\treturn {\n' +
  '\t\tc() {\n' +
  '\t\t\tinput = createElement("input");\n' +
  '\t\t\tdispose = addListener(input, "input", make_uppercase);\n' +
  '\t\t},\n' +
  '\n' +
  '\t\tm(target, anchor) {\n' +
  '\t\t\tinsert(ta... == '/* generated by Svelte vX.Y.Z */\n' +
  'import { SvelteComponent as SvelteComponent_1, addListener, createElement, detachNode, init, insert, noop, safe_not_equal } from "svelte/internal";\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tvar input, dispose;\n' +
  '\n' +
  '\treturn {\n' +
  '\t\tc() {\n' +
  '\t\t\tinput = createElement("input");\n' +
  '\t\t\tdispose = addListener(input, "input", make_uppercase);\n' +
  '\t\t},\n' +
  '\n' +
  '\t\tm(target, anchor) {\n' +
  '\t\t\tinsert(ta...
      + expected - actual

 M package-lock.json
 M package.json
?? test/js/samples/dont-invalidate-this-template/
?? test/js/samples/dont-invalidate-this/
?? test/runtime/samples/instrumentation-this-assignment/

~~~

**Solver note**

~~~
The new cases fail for the expected reason, and the custom-elements timeouts come from the environment since those tests need a browser. I'm now writing one helper that returns only existing names and using it wherever assignments are tracked.


~~~

#### 17. create

~~~
{
 "path": "/testbed/src/utils/getAssignees.ts",
 "content": "import { Node } from '../interfaces';\nimport { extractNames } from './annotateWithScopes';\nimport getObject from './getObject';\n\n// Returns the names of the variables that are reassigned or mutated by an\n// AssignmentExpression or UpdateExpression. If the target is a property of\n// something that isn't a variable (`this.x = 1`, `foo().x = 1`), there are none\nexport default function getAssignees(node: Node): string[] {\n\tconst target = node.type === 'UpdateExpression' ? node.argument : node.left;\n\n\tif (/Pattern$/.test(target.type)) return extractNames(target);\n\n\tconst object = getObject(target);\n\treturn object.type === 'Identifier' ? [object.name] : [];\n}\n"
}
~~~

**Result 17**

~~~
Created /testbed/src/utils/getAssignees.ts.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/utils/getObject.ts",
 "old": "\twhile (node.type === 'ParenthesizedExpression') node = node.expression;\n\twhile (node.type === 'MemberExpression') node = node.object;\n\treturn node;",
 "new": "\twhile (node.type === 'ParenthesizedExpression' || node.type === 'MemberExpression') {\n\t\tnode = node.type === 'MemberExpression' ? node.object : node.expression;\n\t}\n\n\treturn node;"
}
~~~

**Result 18**

~~~
Edited /testbed/src/utils/getObject.ts (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/compile/render-dom/index.ts",
 "old": "\t\t\t\t\tconst names = node.left.type === 'MemberExpression'\n\t\t\t\t\t\t? [getObject(node.left).name]\n\t\t\t\t\t\t: extractNames(node.left);\n\n\t\t\t\t\tif (node.operator === '=' && nodes_match(node.left, node.right)) {\n\t\t\t\t\t\tconst dirty = names.filter(name => {\n\t\t\t\t\t\t\treturn scope.findOwner(name) === component.instance_scope;\n\t\t\t\t\t\t});\n\n\t\t\t\t\t\tif (dirty.length) component.has_reactive_assignments = true;\n\n\t\t\t\t\t\tcode.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));\n\t\t\t\t\t} else {",
 "new": "\t\t\t\t\tconst names = getAssignees(node);\n\n\t\t\t\t\tif (node.operator === '=' && nodes_match(node.left, node.right)) {\n\t\t\t\t\t\tconst dirty = names.filter(name => {\n\t\t\t\t\t\t\treturn scope.findOwner(name) === component.instance_scope;\n\t\t\t\t\t\t});\n\n\t\t\t\t\t\tif (dirty.length) {\n\t\t\t\t\t\t\tcomponent.has_reactive_assignments = true;\n\t\t\t\t\t\t\tcode.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));\n\t\t\t\t\t\t}\n\t\t\t\t\t} else {"
}
~~~

**Result 19**

~~~
Edited /testbed/src/compile/render-dom/index.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "/testbed/src/compile/render-dom/index.ts",
 "old": "\t\t\t\t\tconst { name } = getObject(node.argument);\n\n\t\t\t\t\tif (scope.findOwner(name) !== component.instance_scope) return;\n\n\t\t\t\t\tconst variable = component.var_lookup.get(name);\n\t\t\t\t\tif (variable && variable.hoistable) return;\n\n\t\t\t\t\tpending_assignments.add(name);\n\t\t\t\t\tcomponent.has_reactive_assignments = true;\n\t\t\t\t}",
 "new": "\t\t\t\t\tgetAssignees(node).forEach(name => {\n\t\t\t\t\t\tif (scope.findOwner(name) !== component.instance_scope) return;\n\n\t\t\t\t\t\tconst variable = component.var_lookup.get(name);\n\t\t\t\t\t\tif (variable && variable.hoistable) return;\n\n\t\t\t\t\t\tpending_assignments.add(name);\n\t\t\t\t\t\tcomponent.has_reactive_assignments = true;\n\t\t\t\t\t});\n\t\t\t\t}"
}
~~~

**Result 20**

~~~
Edited /testbed/src/compile/render-dom/index.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "/testbed/src/compile/render-dom/index.ts",
 "old": "import getObject from '../../utils/getObject';",
 "new": "import getAssignees from '../../utils/getAssignees';"
}
~~~

**Result 21**

~~~
Edited /testbed/src/compile/render-dom/index.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "\t\t\t\tif (node.type === 'AssignmentExpression') {\n\t\t\t\t\tdeep = node.left.type === 'MemberExpression';\n\n\t\t\t\t\tnames = deep\n\t\t\t\t\t\t? [getObject(node.left).name]\n\t\t\t\t\t\t: extractNames(node.left);\n\t\t\t\t} else if (node.type === 'UpdateExpression') {\n\t\t\t\t\tnames = [getObject(node.argument).name];\n\t\t\t\t}",
 "new": "\t\t\t\tif (node.type === 'AssignmentExpression') {\n\t\t\t\t\tdeep = node.left.type === 'MemberExpression';\n\t\t\t\t\tnames = getAssignees(node);\n\t\t\t\t} else if (node.type === 'UpdateExpression') {\n\t\t\t\t\tnames = getAssignees(node);\n\t\t\t\t}"
}
~~~

**Result 22**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/compile/Component.ts",
 "old": "import getObject from '../utils/getObject';",
 "new": "import getAssignees from '../utils/getAssignees';\nimport getObject from '../utils/getObject';"
}
~~~

**Result 23**

~~~
Edited /testbed/src/compile/Component.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tdeep = node.left.type === 'MemberExpression';\n\t\t\t\t\t\tnames = deep\n\t\t\t\t\t\t\t? [getObject(node.left).name]\n\t\t\t\t\t\t\t: extractNames(node.left);\n\t\t\t\t\t} else if (node.type === 'UpdateExpression') {\n\t\t\t\t\t\tconst { name } = getObject(node.argument);\n\t\t\t\t\t\tnames = [name];\n\t\t\t\t\t}",
 "new": "\t\t\t\t\t\tdeep = node.left.type === 'MemberExpression';\n\t\t\t\t\t\tnames = getAssignees(node);\n\t\t\t\t\t} else if (node.type === 'UpdateExpression') {\n\t\t\t\t\t\tnames = getAssignees(node);\n\t\t\t\t\t}"
}
~~~

**Result 24**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tconst names = node.left.type === 'MemberExpression'\n\t\t\t\t\t\t\t? [getObject(node.left).name]\n\t\t\t\t\t\t\t: extractNames(node.left);\n",
 "new": "\t\t\t\t\t\tconst names = getAssignees(node);\n"
}
~~~

**Result 25**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\t\tif (dirty.length) component.has_reactive_assignments = true;\n\n\t\t\t\t\t\t\tcode.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));\n\t\t\t\t\t\t} else {",
 "new": "\t\t\t\t\t\t\tif (dirty.length) {\n\t\t\t\t\t\t\t\tcomponent.has_reactive_assignments = true;\n\t\t\t\t\t\t\t\tcode.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t} else {"
}
~~~

**Result 26**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "\t\t\t\t\t\tconst { name } = getObject(node.argument);\n\n\t\t\t\t\t\tif (scope.declarations.has(name)) return;\n\n\t\t\t\t\t\tconst variable = component.var_lookup.get(name);\n\t\t\t\t\t\tif (variable && variable.hoistable) return;\n\n\t\t\t\t\t\tpending_assignments.add(name);\n\t\t\t\t\t}",
 "new": "\t\t\t\t\t\tgetAssignees(node).forEach(name => {\n\t\t\t\t\t\t\tif (scope.declarations.has(name)) return;\n\n\t\t\t\t\t\t\tconst variable = component.var_lookup.get(name);\n\t\t\t\t\t\t\tif (variable && variable.hoistable) return;\n\n\t\t\t\t\t\t\tpending_assignments.add(name);\n\t\t\t\t\t\t});\n\t\t\t\t\t}"
}
~~~

**Result 27**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "import getObject from '../../../utils/getObject';",
 "new": "import getAssignees from '../../../utils/getAssignees';"
}
~~~

**Result 28**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 29. bash

~~~
cd /testbed; grep -n "extractNames\|getObject" src/compile/render-dom/index.ts src/compile/Component.ts src/compile/nodes/shared/Expression.ts; grep -n "return;" -B3 -A3 src/compile/render-dom/index.ts | sed -n 1,60p
~~~

**Result 29**

~~~
exit code 0, 0.2s
src/compile/render-dom/index.ts:11:import { extractNames } from '../../utils/annotateWithScopes';
src/compile/Component.ts:9:import { createScopes, extractNames, Scope } from '../utils/annotateWithScopes';
src/compile/Component.ts:23:import getObject from '../utils/getObject';
src/compile/Component.ts:464:							extractNames(declarator.id).forEach(name => {
src/compile/Component.ts:716:					const object = getObject(node);
src/compile/Component.ts:768:								extractNames(declarator.id).forEach(name => {
src/compile/Component.ts:1050:							const { name } = getObject(node.left)
src/compile/Component.ts:1054:							const { name } = getObject(node.argument);
src/compile/Component.ts:1058:							const { name } = getObject(node);
src/compile/nodes/shared/Expression.ts:5:import { createScopes, Scope, extractNames } from '../../../utils/annotateWithScopes';
179-					} else {
180-						names.forEach(name => {
181-							const owner = scope.findOwner(name);
182:							if (owner && owner !== component.instance_scope) return;
183-
184-							const variable = component.var_lookup.get(name);
185:							if (variable && (variable.hoistable || variable.global || variable.module)) return;
186-
187-							pending_assignments.add(name);
188-							component.has_reactive_assignments = true;
--
192-
193-				else if (node.type === 'UpdateExpression') {
194-					getAssignees(node).forEach(name => {
195:						if (scope.findOwner(name) !== component.instance_scope) return;
196-
197-						const variable = component.var_lookup.get(name);
198:						if (variable && variable.hoistable) return;
199-
200-						pending_assignments.add(name);
201-						component.has_reactive_assignments = true;

~~~

#### 30. edit

~~~
{
 "path": "/testbed/src/compile/render-dom/index.ts",
 "old": "import { extractNames } from '../../utils/annotateWithScopes';\n",
 "new": ""
}
~~~

**Result 30**

~~~
Edited /testbed/src/compile/render-dom/index.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/src/compile/nodes/shared/Expression.ts",
 "old": "import { createScopes, Scope, extractNames } from",
 "new": "import { createScopes, Scope } from"
}
~~~

**Result 31**

~~~
Edited /testbed/src/compile/nodes/shared/Expression.ts (1 replacement(s)).
~~~

#### 32. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\\|warn\\|TS[0-9]\"; sed -i 's/console.log(c.slice(a,b).trim());/console.log(c.slice(a,b).trim(), \"|H|\", c.slice(c.indexOf(\"\\\\n}\\\\n\",b)+2, d<0?e:d).trim());/' /tmp/t/try.js; node /tmp/t/try.js; npx mocha --opts mocha.opts 2>&1 | grep -A150 \"passing\" | grep -v \"^ *at \\|Timeout\" | head -90; git status --short",
 "timeout_s": 600
}
~~~

**Result 32**

~~~
exit code 0, 101.3s
=== issue
 |H| function make_uppercase() {
	this.value = this.value.toUpperCase();
}
(no instance)
init(this, options, null, create_fragment, safe_not_equal); addListener(input, "input", make_uppercase);
=== script_update
 |H| function f(){ this.n++; --this.a.b; this.n += 1; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_mixed
 |H|
function instance($$self, $$props, $$invalidate) {
	let foo = {};
function f(){ this.n = foo.x = 1; $$invalidate('foo', foo); }

	return { foo, f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_self
 |H| function f(){ this.value = this.value; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_call
 |H|
function instance($$self) {
	let foo = {};
function g(){return foo} function f(){ g().x = 1; g().y++; (foo||{}).z = 1 }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_arrow
 |H|
function instance($$self) {
	let foo = {};
const f = () => this.x = 1; class A { constructor(){ this.a = 1; } }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_paren
 |H|
function instance($$self, $$props, $$invalidate) {
	let foo = {};
function f(){ (foo).x = 1; $$invalidate('foo', foo); (foo.a).b = 2; $$invalidate('foo', foo); (foo.a).c++; $$invalidate('foo', foo); }

	return { f };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.f);
=== script_return
 |H| function f(){ return this.x = 1; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== script_destr
ERR extractors[element.type] is not a function
=== script_local_self
 |H| function f(){ let a = 1; a = a; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
=== tpl_fn
 |H| function click_handler() { this.x = 1; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_noscript
 |H| function click_handler() { this.x = 1; }
(no instance)
init(this, options, null, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_update
 |H| function click_handler() { this.x++; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_arrow
 |H| function click_handler() {
	return this.x = 1;
}
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_arrow_upd
 |H| function click_handler() {
	return this.x++;
}
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_mixed
 |H|
function instance($$self, $$props, $$invalidate) {
	let foo = {};

	function click_handler() { this.x = foo.x = 1; $$invalidate('foo', foo); }

	return { foo, click_handler };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.click_handler);
=== tpl_self
 |H| function click_handler() { this.x = this.x; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_self_arrow
 |H| function click_handler() {
	return this.x = this.x;
}
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== tpl_call
 |H|
function instance($$self) {
	let foo = {};

	function click_handler() {
		return foo.g().x = 1;
	}

	return { foo, click_handler };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.click_handler);
=== tpl_call2
 |H|
function instance($$self) {
	let foo = {};
function g(){return foo}

	function click_handler() {
		return g().x = 1;
	}

	return { g, click_handler };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.click_handler);
=== tpl_paren
 |H|
function instance($$self, $$props, $$invalidate) {
	let foo = {};

	function click_handler() { (foo).x = 1; $$invalidate('foo', foo); (foo.a).b = 2; $$invalidate('foo', foo); }

	return { foo, click_handler };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", ctx.click_handler);
=== tpl_each
function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.i = list[i];
	return child_ctx;
}

// (5:0) {#each a as i}
function create_each_block(ctx) {
	var b, dispose;

	function click_handler() {
		return ctx.click_handler(ctx);
	}

	return {
		c() {
			b = createElement("b");
			dispose = addListener(b, "click", click_handler);
		},

		m(target, anchor) {
			insert(target, b, anchor);
		},

		p(changed, new_ctx) {
			ctx = new_ctx;
		},

		d(detach) {
			if (detach) {
				detachNode(b);
			}

			dispose();
		}
	};
} |H|
function instance($$self) {
	let foo = {};
let a=[1]

	function click_handler({ i }) { this.x = i; }

	return { a, click_handler };
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", click_handler);
=== undefined_name
 |H| function f(){ undefined_thing.x = 1; }
function instance($$self) {
	let foo = {};

	return {};
}
init(this, options, instance, create_fragment, safe_not_equal); addListener(b, "click", f);
  1891 passing (2m)
  40 pending
  11 failing

  1) custom-elements
       custom-method:

  2) custom-elements
       escaped-css:

  3) custom-elements
       html:

  4) custom-elements
       html-slots:

  5) custom-elements
       new:

  6) custom-elements
       new-styled:

  7) custom-elements
       no-missing-prop-warnings:

  8) custom-elements
       oncreate:

  9) custom-elements
       props:

  10) runtime
       binding-select :
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    __value: 'two'
  },
  HTMLOptionElement {
    __value: 'three'
  }
]

should loosely deep-equal

HTMLOptionsCollection {}

  11) runtime
       binding-select (with hydration):
     Error: skipping test, already failed



 M package-lock.json
 M package.json
 M src/compile/Component.ts
 M src/compile/nodes/shared/Expression.ts
 M src/compile/render-dom/index.ts
 M src/utils/getObject.ts
?? src/utils/getAssignees.ts
?? test/js/samples/dont-invalidate-this-template/
?? test/js/samples/dont-invalidate-this/
?? test/runtime/samples/instrumentation-this-assignment/

~~~

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

Transport retry by Claude Code.

**Transport notice**

~~~
Usage limit reached.
~~~

Session interrupted (HTTP 429).

### Resume after usage limit

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

**Assistant**

~~~
The 9 custom-elements timeouts were there before the fix, but my earlier output was cut off before any `binding-select` entry. I'll check that one against the original source in a separate copy.
~~~

#### 33. bash

~~~
{
 "command": "rm -rf /tmp/base && mkdir /tmp/base && cd /testbed && git archive HEAD | tar x -C /tmp/base && cp package.json /tmp/base/ && ln -s /testbed/node_modules /tmp/base/node_modules && cd /tmp/base && npm run build 2>&1 | grep -ic error; ls -la compiler.js; echo BASE; npx mocha --opts mocha.opts -g \"binding-select\" 2>&1 | grep -A12 \"passing\"; cd /testbed; echo FIXED; npx mocha --opts mocha.opts -g \"binding-select\" 2>&1 | grep -A12 passing; npx mocha --opts mocha.opts -g \"dont-invalidate-this|instrumentation-\" 2>&1 | tail -40; git diff src",
 "timeout_s": 600
}
~~~

**Result 33**

~~~
exit code 0, 25.7s
6
/usr/bin/ls: cannot access 'compiler.js': No such file or directory
BASE
FIXED
  16 passing (1s)
  9 pending
  2 failing

  1) runtime
       binding-select :
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    ✓ dont-invalidate-this-template
    ✓ instrumentation-script-if-no-block (47ms)
    ✓ instrumentation-script-x-equals-x
    ✓ instrumentation-template-if-no-block
    ✓ instrumentation-template-x-equals-x

  runtime
    ✓ instrumentation-script-destructuring  (240ms)
    ✓ instrumentation-script-destructuring (with hydration) (103ms)
    ✓ instrumentation-script-loop-scope  (61ms)
    ✓ instrumentation-script-loop-scope (with hydration)
    ✓ instrumentation-script-multiple-assignments
    ✓ instrumentation-script-multiple-assignments (with hydration)
    ✓ instrumentation-script-update
    ✓ instrumentation-script-update (with hydration)
    ✓ instrumentation-template-destructuring  (52ms)
    ✓ instrumentation-template-destructuring (with hydration)
    ✓ instrumentation-template-loop-scope
    ✓ instrumentation-template-loop-scope (with hydration)
    ✓ instrumentation-template-multiple-assignments
    ✓ instrumentation-template-multiple-assignments (with hydration) (41ms)
    ✓ instrumentation-template-update
    ✓ instrumentation-template-update (with hydration)
    ✓ instrumentation-this-assignment  (58ms)
    ✓ instrumentation-this-assignment (with hydration) (50ms)

  ssr
    ✓ instrumentation-script-destructuring
    ✓ instrumentation-script-loop-scope
    ✓ instrumentation-script-multiple-assignments
    ✓ instrumentation-script-update
    ✓ instrumentation-template-destructuring
    ✓ instrumentation-template-loop-scope
    ✓ instrumentation-template-multiple-assignments
    ✓ instrumentation-template-update
    ✓ instrumentation-this-assignment


  33 passing (1s)

diff --git a/src/compile/Component.ts b/src/compile/Component.ts
index c4695abc..d63aa198 100644
--- a/src/compile/Component.ts
+++ b/src/compile/Component.ts
@@ -19,6 +19,7 @@ import isReference from 'is-reference';
 import TemplateScope from './nodes/shared/TemplateScope';
 import fuzzymatch from '../utils/fuzzymatch';
 import { remove_indentation, add_indentation } from '../utils/indentation';
+import getAssignees from '../utils/getAssignees';
 import getObject from '../utils/getObject';
 import globalWhitelist from '../utils/globalWhitelist';

@@ -676,12 +677,9 @@ export default class Component {

                if (node.type === 'AssignmentExpression') {
                    deep = node.left.type === 'MemberExpression';
-
-					names = deep
-						? [getObject(node.left).name]
-						: extractNames(node.left);
+					names = getAssignees(node);
                } else if (node.type === 'UpdateExpression') {
-					names = [getObject(node.argument).name];
+					names = getAssignees(node);
                }

                if (names) {
diff --git a/src/compile/nodes/shared/Expression.ts b/src/compile/nodes/shared/Expression.ts
index 22a32fa3..094ed3c3 100644
--- a/src/compile/nodes/shared/Expression.ts
+++ b/src/compile/nodes/shared/Expression.ts
@@ -2,14 +2,14 @@ import Component from '../../Component';
 import { walk } from 'estree-walker';
 import isReference from 'is-reference';
 import flattenReference from '../../../utils/flattenReference';
-import { createScopes, Scope, extractNames } from '../../../utils/annotateWithScopes';
+import { createScopes, Scope } from '../../../utils/annotateWithScopes';
 import { Node } from '../../../interfaces';
 import globalWhitelist from '../../../utils/globalWhitelist';
 import deindent from '../../../utils/deindent';
 import Wrapper from '../../render-dom/wrappers/shared/Wrapper';
 import sanitize from '../../../utils/sanitize';
 import TemplateScope from './TemplateScope';
-import getObject from '../../../utils/getObject';
+import getAssignees from '../../../utils/getAssignees';
 import { nodes_match } from '../../../utils/nodes_match';
 import Block from '../../render-dom/Block';

@@ -163,12 +163,9 @@ export default class Expression {
                if (function_expression) {
                    if (node.type === 'AssignmentExpression') {
                        deep = node.left.type === 'MemberExpression';
-						names = deep
-							? [getObject(node.left).name]
-							: extractNames(node.left);
+						names = getAssignees(node);
                    } else if (node.type === 'UpdateExpression') {
-						const { name } = getObject(node.argument);
-						names = [name];
+						names = getAssignees(node);
                    }
                }

@@ -287,18 +284,17 @@ export default class Expression {

                if (function_expression) {
                    if (node.type === 'AssignmentExpression') {
-						const names = node.left.type === 'MemberExpression'
-							? [getObject(node.left).name]
-							: extractNames(node.left);
+						const names = getAssignees(node);

                        if (node.operator === '=' && nodes_match(node.left, node.right)) {
                            const dirty = names.filter(name => {
                                return !scope.declarations.has(name);
                            });

-							if (dirty.length) component.has_reactive_assignments = true;
-
-							code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
+							if (dirty.length) {
+								component.has_reactive_assignments = true;
+								code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
+							}
                        } else {
                            names.forEach(name => {
                                if (scope.declarations.has(name)) return;
@@ -310,14 +306,14 @@ export default class Expression {
                            });
                        }
                    } else if (node.type === 'UpdateExpression') {
-						const { name } = getObject(node.argument);
-
-						if (scope.declarations.has(name)) return;
+						getAssignees(node).forEach(name => {
+							if (scope.declarations.has(name)) return;

-						const variable = component.var_lookup.get(name);
-						if (variable && variable.hoistable) return;
+							const variable = component.var_lookup.get(name);
+							if (variable && variable.hoistable) return;

-						pending_assignments.add(name);
+							pending_assignments.add(name);
+						});
                    }
                } else {
                    if (node.type === 'AssignmentExpression') {
diff --git a/src/compile/render-dom/index.ts b/src/compile/render-dom/index.ts
index 067288c0..bdef86bc 100644
--- a/src/compile/render-dom/index.ts
+++ b/src/compile/render-dom/index.ts
@@ -7,8 +7,7 @@ import { CompileOptions } from '../../interfaces';
 import { walk } from 'estree-walker';
 import stringifyProps from '../../utils/stringifyProps';
 import addToSet from '../../utils/addToSet';
-import getObject from '../../utils/getObject';
-import { extractNames } from '../../utils/annotateWithScopes';
+import getAssignees from '../../utils/getAssignees';
 import { nodes_match } from '../../utils/nodes_match';
 import sanitize from '../../utils/sanitize';

@@ -165,18 +164,17 @@ export default function dom(
                }

                if (node.type === 'AssignmentExpression') {
-					const names = node.left.type === 'MemberExpression'
-						? [getObject(node.left).name]
-						: extractNames(node.left);
+					const names = getAssignees(node);

                    if (node.operator === '=' && nodes_match(node.left, node.right)) {
                        const dirty = names.filter(name => {
                            return scope.findOwner(name) === component.instance_scope;
                        });

-						if (dirty.length) component.has_reactive_assignments = true;
-
-						code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
+						if (dirty.length) {
+							component.has_reactive_assignments = true;
+							code.overwrite(node.start, node.end, dirty.map(n => component.invalidate(n)).join('; '));
+						}
                    } else {
                        names.forEach(name => {
                            const owner = scope.findOwner(name);
@@ -192,15 +190,15 @@ export default function dom(
                }

                else if (node.type === 'UpdateExpression') {
-					const { name } = getObject(node.argument);
-
-					if (scope.findOwner(name) !== component.instance_scope) return;
+					getAssignees(node).forEach(name => {
+						if (scope.findOwner(name) !== component.instance_scope) return;

-					const variable = component.var_lookup.get(name);
-					if (variable && variable.hoistable) return;
+						const variable = component.var_lookup.get(name);
+						if (variable && variable.hoistable) return;

-					pending_assignments.add(name);
-					component.has_reactive_assignments = true;
+						pending_assignments.add(name);
+						component.has_reactive_assignments = true;
+					});
                }

                if (pending_assignments.size > 0) {
diff --git a/src/utils/getObject.ts b/src/utils/getObject.ts
index 4393d5ff..f9853534 100644
--- a/src/utils/getObject.ts
+++ b/src/utils/getObject.ts
@@ -1,7 +1,9 @@
 import { Node } from '../interfaces';

 export default function getObject(node: Node) {
-	while (node.type === 'ParenthesizedExpression') node = node.expression;
-	while (node.type === 'MemberExpression') node = node.object;
+	while (node.type === 'ParenthesizedExpression' || node.type === 'MemberExpression') {
+		node = node.type === 'MemberExpression' ? node.object : node.expression;
+	}
+
    return node;
 }

~~~

**Assistant**

~~~
The baseline copy didn't build, so that comparison tells me nothing yet. I'll find out why.
~~~

#### 34. bash

~~~
{
 "command": "cd /tmp/base && rm node_modules && cp -r /testbed/node_modules . && npm run build 2>&1 | grep -i -A8 error | head -30; ls compiler.js internal.js; npx mocha --opts mocha.opts -g \"binding-select\" 2>&1 | tail -60 | head -50",
 "timeout_s": 600
}
~~~

**Result 34**

~~~
exit code 0, 23.8s
compiler.js
internal.js
    ✓ binding-select-in-yield (with hydration) (118ms)
    ✓ binding-select-initial-value  (45ms)
    ✓ binding-select-initial-value (with hydration) (53ms)
    ✓ binding-select-initial-value-undefined  (55ms)
    ✓ binding-select-initial-value-undefined (with hydration) (44ms)
    ✓ binding-select-late
    ✓ binding-select-late (with hydration)
    - binding-select-multiple
    - binding-select-multiple (with hydration)
    - binding-select-optgroup
    - binding-select-optgroup (with hydration)

  ssr
    ✓ binding-select
    ✓ binding-select-implicit-option-value (46ms)
    - binding-select-in-each-block
    ✓ binding-select-in-yield
    ✓ binding-select-initial-value (73ms)
    ✓ binding-select-late (58ms)
    - binding-select-multiple
    - binding-select-optgroup

  validate
    ✓ binding-select-multiple-dynamic


  16 passing (2s)
  9 pending
  2 failing

  1) runtime
       binding-select :
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    __value: 'one'
  },
  HTMLOptionElement {
    __value: 'two'
  },
  HTMLOptionElement {
    __value: 'three'
  }
]

should loosely deep-equal

HTMLOptionsCollection {}
      at Object.test (test/runtime/samples/binding-select/_config.js:34:10)

~~~

**Assistant**

~~~
Assigning to a property of `this` no longer generates `$$invalidate('undefined', undefined)`. The issue's example now compiles to just `this.value = this.value.toUpperCase();`.

**Cause:** the compiler took the name of whatever was being assigned to, even when it had none, as with `this.x` or `foo().x`. In a script this produced the bogus invalidation. In an inline template handler such as `on:click={() => this.x = 1}`, it crashed the compiler.

**Fix:** a new helper, `src/utils/getAssignees.ts`, returns only the names of real variables. It is used in the script and template code (`Component.ts`, `render-dom/index.ts` and `Expression.ts`), for assignments as well as `++`/`--`.

Two related problems are fixed as well:
- **Self-assignment:** `this.value = this.value` was being deleted from the output, which would skip any setter. It is now kept, as is any self-assignment that doesn't touch component state.
- **Parentheses:** `(foo).x = 1` also invalidated "undefined"; it now correctly invalidates `foo`. This is a small change in `getObject.ts`.

**Tests:** I added two compiled-output tests (the issue's example and a template version) and one runtime test, and all of them pass. The full suite has 11 failures:
- **`binding-select` (2):** these fail the same way on the original source.
- **`custom-elements` (9):** these time out, and did so before the fix too. They need a browser, so they tell us nothing about this change.

**Not changed:** destructuring into a property, such as `[this.x] = [1]`, still crashes the compiler with "extractors[...] is not a function". That is an existing, separate bug.
~~~

Session completed.
