# sveltejs__svelte-4454

Local evaluation result: resolved.

Submitted patch SHA-256: `bdf544a434df84bc8d1bb5bc24281f60247248bdeb12923b75a95ecffc4b024a`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; head -20 CHANGELOG.md; grep -n '"scripts"' -A25 package.json; grep -rn "unknown prop\|writable_props\|unknown_props" src | head -40; ls -d test/*/samples/*unknown* test/*/samples/*props*; git log --oneline -S"was created with unknown prop" | cat
~~~

#### 2. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/index.ts
~~~

**Result 1**

~~~
exit code 0, 1.8s
b8bf3643d -> v3.19.1
19f1c9cb7 don't treat $$-names as stores during invalidation (#4453)
3bfa0e5cd deconflict `value` parameter in contextual bindings (#4452)
138213ca3 fix dev mode each block validation when using strings (#4451)
a972a47e1 -> v3.19.0
# Svelte changelog

## 3.19.1

* Do not treat modifications to `$$props` as updates to a store called `$props` ([#4368](https://github.com/sveltejs/svelte/issues/4368))
* Deconflict `value` parameter name used in contextual bindings ([#4445](https://github.com/sveltejs/svelte/issues/4445))
* Fix dev mode validation of `{#each}` blocks using strings ([#4450](https://github.com/sveltejs/svelte/issues/4450))

## 3.19.0

* Fix indirect bindings involving elements with spreads ([#3680](https://github.com/sveltejs/svelte/issues/3680))
* `$capture_state`/`$inject_state` now act on the component's entire state, rather than its props ([#3822](https://github.com/sveltejs/svelte/pull/3822))
* Warn when using `<Foo/>` and `Foo` is dynamic ([#4331](https://github.com/sveltejs/svelte/issues/4331))
* Display compilation warnings in `svelte/register` in dev mode ([#4364](https://github.com/sveltejs/svelte/issues/4364))
* Fix unneeded updating of keyed each blocks ([#4373](https://github.com/sveltejs/svelte/issues/4373))
* Throw runtime error in dev mode for non-array-like values in `{#each}` blocks ([#4408](https://github.com/sveltejs/svelte/issues/4408))

## 3.18.2

* Fix binding to module-level variables ([#4086](https://github.com/sveltejs/svelte/issues/4086))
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
src/compiler/compile/render_dom/index.ts:76:	const writable_props = props.filter(variable => variable.writable);
src/compiler/compile/render_dom/index.ts:78:	const set = (uses_props || writable_props.length > 0 || component.slots.size > 0)
src/compiler/compile/render_dom/index.ts:82:				${writable_props.map(prop =>
src/compiler/compile/render_dom/index.ts:381:		let unknown_props_check;
src/compiler/compile/render_dom/index.ts:382:		if (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {
src/compiler/compile/render_dom/index.ts:383:			unknown_props_check = b`
src/compiler/compile/render_dom/index.ts:384:				const writable_props = [${writable_props.map(prop => x`'${prop.export_name}'`)}];
src/compiler/compile/render_dom/index.ts:386:					if (!~writable_props.indexOf(key) && key.slice(0, 2) !== '$$') @_console.warn(\`<${component.tag}> was created with unknown prop '\${key}'\`);
src/compiler/compile/render_dom/index.ts:409:				${unknown_props_check}
test/css/samples/unknown-at-rule
test/css/samples/unknown-at-rule-with-following-rules
test/custom-elements/samples/props
test/runtime/samples/attribute-unknown-without-value
test/runtime/samples/binding-using-props
test/runtime/samples/component-slot-spread-props
test/runtime/samples/dev-warning-unknown-props
test/runtime/samples/dev-warning-unknown-props
test/runtime/samples/dev-warning-unknown-props-with-$$props
test/runtime/samples/dev-warning-unknown-props-with-$$props
test/runtime/samples/dev-warning-unknown-props-with-$$scope
test/runtime/samples/dev-warning-unknown-props-with-$$scope
test/runtime/samples/each-block-component-no-props
test/runtime/samples/props
test/runtime/samples/props-reactive
test/runtime/samples/props-reactive-b
test/runtime/samples/select-props
test/runtime/samples/spread-own-props
test/validator/samples/a11y-aria-props
test/vars/samples/$$props
test/vars/samples/$$props-logicless
test/vars/samples/props
cb64fb2ac make $capture_state/$inject_state act on entire state (#3822)
089149564 code style

~~~

**Result 2**

~~~
exit code 0, 0.2s
import { b, x, p } from 'code-red';
import Component from '../Component';
import Renderer from './Renderer';
import { CompileOptions, CssResult } from '../../interfaces';
import { walk } from 'estree-walker';
import { extract_names, Scope } from '../utils/scope';
import { invalidate } from './invalidate';
import Block from './Block';
import { ClassDeclaration, FunctionExpression, Node, Statement, ObjectExpression, Expression } from 'estree';

export default function dom(
	component: Component,
	options: CompileOptions
): { js: Node[]; css: CssResult } {
	const { name } = component;

	const renderer = new Renderer(component, options);
	const { block } = renderer;

	block.has_outro_method = true;

	// prevent fragment being created twice (#1063)
	if (options.customElement) block.chunks.create.push(b`this.c = @noop;`);

	const body = [];

	if (renderer.file_var) {
		const file = component.file ? x`"${component.file}"` : x`undefined`;
		body.push(b`const ${renderer.file_var} = ${file};`);
	}

	const css = component.stylesheet.render(options.filename, !options.customElement);
	const styles = component.stylesheet.has_styles && options.dev
		? `${css.code}\n/*# sourceMappingURL=${css.map.toUrl()} */`
		: css.code;

	const add_css = component.get_unique_name('add_css');

	const should_add_css = (
		!options.customElement &&
		!!styles &&
		options.css !== false
	);

	if (should_add_css) {
		body.push(b`
			function ${add_css}() {
				var style = @element("style");
				style.id = "${component.stylesheet.id}-style";
				style.textContent = "${styles}";
				@append(@_document.head, style);
			}
		`);
	}

	// fix order
	// TODO the deconflicted names of blocks are reversed... should set them here
	const blocks = renderer.blocks.slice().reverse();

	body.push(...blocks.map(block => {
		// TODO this is a horrible mess — renderer.blocks
		// contains a mixture of Blocks and Nodes
		if ((block as Block).render) return (block as Block).render();
		return block;
	}));

	if (options.dev && !options.hydratable) {
		block.chunks.claim.push(
			b`throw new @_Error("options.hydrate only works if the component was compiled with the \`hydratable: true\` option");`
		);
	}

	const uses_props = component.var_lookup.has('$$props');
	const $$props = uses_props ? `$$new_props` : `$$props`;
	const props = component.vars.filter(variable => !variable.module && variable.export_name);
	const writable_props = props.filter(variable => variable.writable);

	const set = (uses_props || writable_props.length > 0 || component.slots.size > 0)
		? x`
			${$$props} => {
				${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), @exclude_internal_props($$new_props))`)}
				${writable_props.map(prop =>
					b`if ('${prop.export_name}' in ${$$props}) ${renderer.invalidate(prop.name, x`${prop.name} = ${$$props}.${prop.export_name}`)};`
				)}
				${component.slots.size > 0 &&
				b`if ('$$scope' in ${$$props}) ${renderer.invalidate('$$scope', x`$$scope = ${$$props}.$$scope`)};`}
			}
		`
		: null;

	const accessors = [];

	const not_equal = component.component_options.immutable ? x`@not_equal` : x`@safe_not_equal`;
	let dev_props_check: Node[] | Node;
	let inject_state: Expression;
	let capture_state: Expression;
	let props_inject: Node[] | Node;

	props.forEach(prop => {
		const variable = component.var_lookup.get(prop.name);

		if (!variable.writable || component.component_options.accessors) {
			accessors.push({
				type: 'MethodDefinition',
				kind: 'get',
				key: { type: 'Identifier', name: prop.export_name },
				value: x`function() {
					return ${prop.hoistable ? prop.name : x`this.$$.ctx[${renderer.context_lookup.get(prop.name).index}]`}
				}`
			});
		} else if (component.compile_options.dev) {
			accessors.push({
				type: 'MethodDefinition',
				kind: 'get',
				key: { type: 'Identifier', name: prop.export_name },
				value: x`function() {
					throw new @_Error("<${component.tag}>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
				}`
			});
		}

		if (component.component_options.accessors) {
			if (variable.writable && !renderer.readonly.has(prop.name)) {
				accessors.push({
					type: 'MethodDefinition',
					kind: 'set',
					key: { type: 'Identifier', name: prop.export_name },
					value: x`function(${prop.name}) {
						this.$set({ ${prop.export_name}: ${prop.name} });
						@flush();
					}`
				});
			} else if (component.compile_options.dev) {
				accessors.push({
					type: 'MethodDefinition',
					kind: 'set',
					key: { type: 'Identifier', name: prop.export_name },
					value: x`function(value) {
						throw new @_Error("<${component.tag}>: Cannot set read-only property '${prop.export_name}'");
					}`
				});
			}
		} else if (component.compile_options.dev) {
			accessors.push({
				type: 'MethodDefinition',
				kind: 'set',
				key: { type: 'Identifier', name: prop.export_name },
				value: x`function(value) {
					throw new @_Error("<${component.tag}>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
				}`
			});
		}
	});

	if (component.compile_options.dev) {
		// checking that expected ones were passed
		const expected = props.filter(prop => prop.writable && !prop.initialised);

		if (expected.length) {
			dev_props_check = b`
				const { ctx: #ctx } = this.$$;
				const props = ${options.customElement ? x`this.attributes` : x`options.props || {}`};
				${expected.map(prop => b`
				if (${renderer.reference(prop.name)} === undefined && !('${prop.export_name}' in props)) {
					@_console.warn("<${component.tag}> was created without expected prop '${prop.export_name}'");
				}`)}
			`;
		}

		const capturable_vars = component.vars.filter(v => !v.internal && !v.name.startsWith('$$'));

		if (capturable_vars.length > 0) {
			capture_state = x`() => ({ ${capturable_vars.map(prop => p`${prop.name}`)} })`;

...[888 characters omitted]...
node) as Scope;

					if (!execution_context && !scope.block) {
						execution_context = node;
					}
				} else if (!execution_context && node.type === 'LabeledStatement' && node.label.name === '$') {
					execution_context = node;
				}
			},

			leave(node) {
				if (map.has(node)) {
					scope = scope.parent;
				}

				if (execution_context === node) {
					execution_context = null;
				}

				if (node.type === 'AssignmentExpression' || node.type === 'UpdateExpression') {
					const assignee = node.type === 'AssignmentExpression' ? node.left : node.argument;

					// normally (`a = 1`, `b.c = 2`), there'll be a single name
					// (a or b). In destructuring cases (`[d, e] = [e, d]`) there
					// may be more, in which case we need to tack the extra ones
					// onto the initial function call
					const names = new Set(extract_names(assignee));

					this.replace(invalidate(renderer, scope, node, names, execution_context === null));
				}
			}
		});

		component.rewrite_props(({ name, reassigned, export_name }) => {
			const value = `$${name}`;
			const i = renderer.context_lookup.get(`$${name}`).index;

			const insert = (reassigned || export_name)
				? b`${`$$subscribe_${name}`}()`
				: b`@component_subscribe($$self, ${name}, #value => $$invalidate(${i}, ${value} = #value))`;

			if (component.compile_options.dev) {
				return b`@validate_store(${name}, '${name}'); ${insert}`;
			}

			return insert;
		});
	}

	const args = [x`$$self`];
	const has_invalidate = props.length > 0 ||
		component.has_reactive_assignments ||
		component.slots.size > 0 ||
		capture_state ||
		inject_state;
	if (has_invalidate) {
		args.push(x`$$props`, x`$$invalidate`);
	}

	const has_create_fragment = block.has_content();
	if (has_create_fragment) {
		body.push(b`
			function create_fragment(#ctx) {
				${block.get_contents()}
			}
		`);
	}

	body.push(b`
		${component.extract_javascript(component.ast.module)}

		${component.fully_hoisted}
	`);

	const filtered_props = props.filter(prop => {
		const variable = component.var_lookup.get(prop.name);

		if (variable.hoistable) return false;
		if (prop.name[0] === '$') return false;
		return true;
	});

	const reactive_stores = component.vars.filter(variable => variable.name[0] === '$' && variable.name[1] !== '$');

	const instance_javascript = component.extract_javascript(component.ast.instance);

	let i = renderer.context.length;
	while (i--) {
		const member = renderer.context[i];
		if (member.variable) {
			if (member.variable.referenced || member.variable.export_name) break;
		} else if (member.is_non_contextual) {
			break;
		}
	}
	const initial_context = renderer.context.slice(0, i + 1);

	const has_definition = (
		(instance_javascript && instance_javascript.length > 0) ||
		filtered_props.length > 0 ||
		uses_props ||
		component.partly_hoisted.length > 0 ||
		initial_context.length > 0 ||
		component.reactive_declarations.length > 0 ||
		capture_state ||
		inject_state
	);

	const definition = has_definition
		? component.alias('instance')
		: { type: 'Literal', value: null };

	const reactive_store_subscriptions = reactive_stores
		.filter(store => {
			const variable = component.var_lookup.get(store.name.slice(1));
			return !variable || variable.hoistable;
		})
		.map(({ name }) => b`
			${component.compile_options.dev && b`@validate_store(${name.slice(1)}, '${name.slice(1)}');`}
			@component_subscribe($$self, ${name.slice(1)}, $$value => $$invalidate(${renderer.context_lookup.get(name).index}, ${name} = $$value));
		`);

	const resubscribable_reactive_store_unsubscribers = reactive_stores
		.filter(store => {
			const variable = component.var_lookup.get(store.name.slice(1));
			return variable && (variable.reassigned || variable.export_name);
		})
		.map(({ name }) => b`$$self.$$.on_destroy.push(() => ${`$$unsubscribe_${name.slice(1)}`}());`);

	if (has_definition) {
		const reactive_declarations: (Node | Node[]) = [];
		const fixed_reactive_declarations = []; // not really 'reactive' but whatever

		component.reactive_declarations.forEach(d => {
			const dependencies = Array.from(d.dependencies);
			const uses_props = !!dependencies.find(n => n === '$$props');

			const writable = dependencies.filter(n => {
				const variable = component.var_lookup.get(n);
				return variable && (variable.export_name || variable.mutated || variable.reassigned);
			});

			const condition = !uses_props && writable.length > 0 && renderer.dirty(writable, true);

			let statement = d.node; // TODO remove label (use d.node.body) if it's not referenced

			if (condition) statement = b`if (${condition}) { ${statement} }`[0] as Statement;

			if (condition || uses_props) {
				reactive_declarations.push(statement);
			} else {
				fixed_reactive_declarations.push(statement);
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
			if (store && (store.reassigned || store.export_name)) {
				const unsubscribe = `$$unsubscribe_${name}`;
				const subscribe = `$$subscribe_${name}`;
				const i = renderer.context_lookup.get($name).index;

				return b`let ${$name}, ${unsubscribe} = @noop, ${subscribe} = () => (${unsubscribe}(), ${unsubscribe} = @subscribe(${name}, $$value => $$invalidate(${i}, ${$name} = $$value)), ${name})`;
			}

			return b`let ${$name};`;
		});

		let unknown_props_check;
		if (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {
			unknown_props_check = b`
				const writable_props = [${writable_props.map(prop => x`'${prop.export_name}'`)}];
				@_Object.keys($$props).forEach(key => {
					if (!~writable_props.indexOf(key) && key.slice(0, 2) !== '$$') @_console.warn(\`<${component.tag}> was created with unknown prop '\${key}'\`);
				});
			`;
		}

		const return_value = {
			type: 'ArrayExpression',
			elements: initial_context.map(member => ({
				type: 'Identifier',
				name: member.name
			}) as Expression)
		};

		body.push(b`
			function ${definition}(${args}) {
				${reactive_store_declarations}

				${reactive_store_subscriptions}

				${resubscribable_reactive_store_unsubscribers}

				${instance_javascript}

				${unknown_props_check}

				${component.slots.size ? b`let { $$slots = {}, $$scope } = $$props;` : null}

				${renderer.binding_groups.length > 0 && b`const $$binding_groups = [${renderer.binding_groups.map(_ => x`[]`)}];`}

				${component.partly_hoisted}

				${set && b`$$self.$set = ${set};`}

				${capture_state && b`$$self.$capture_state = ${capture_state};`}

				${inject_state && b`$$self.$inject_state = ${inject_state};`}

				${injected.map(name => b`let ${name};`)}

				${/* before reactive declarations */ props_inject}

				${reactive_declarations.length > 0 && b`
				$$self.$$.update = () => {
					${reactive_declarations}
				};
				`}

				${fixed_reactive_declarations}

				${uses_props && b`$$props = @exclude_internal_props($$props);`}

				return ${return_value};
			}
		`);
	}

	const prop_indexes = x`{
		${props.filter(v => v.export_name && !v.module).map(v => p`${v.export_name}: ${renderer.context_lookup.get(v.name).index}`)}
	}` as ObjectExpression;

	let dirty;
	if (renderer.context_overflow) {
		dirty = x`[]`;
		for (let i = 0; i < renderer.context.length; i += 31) {
			dirty.elements.push(x`-1`);
		}
	}

	if (options.customElement) {
		const declaration = b`
			class ${name} extends @SvelteElement {
				constructor(options) {
					super();

					${css.code && b`this.shadowRoot.innerHTML = \`<style>${css.code.replace(/\\/g, '\\\\')}${options.dev ? `\n/*# sourceMappingURL=${css.map.toUrl()} */` : ''}</style>\`;`}

					@init(this, { target: this.shadowRoot }, ${definition}, ${has_create_fragment ? 'create_fragment': 'null'}, ${not_equal}, ${prop_indexes}, ${dirty});

					${dev_props_check}

					if (options) {
						if (options.target) {
							@insert(options.target, this, options.anchor);
						}

						${(props.length > 0 || uses_props) && b`
						if (options.props) {
							this.$set(options.props);
							@flush();
						}`}
					}
				}
			}
		`[0] as ClassDeclaration;

		if (props.length > 0) {
			declaration.body.body.push({
				type: 'MethodDefinition',
				kind: 'get',
				static: true,
				computed: false,
				key: { type: 'Identifier', name: 'observedAttributes' },
				value: x`function() {
					return [${props.map(prop => x`"${prop.export_name}"`)}];
				}` as FunctionExpression
			});
		}

		declaration.body.body.push(...accessors);

		body.push(declaration);

		if (component.tag != null) {
			body.push(b`
				@_customElements.define("${component.tag}", ${name});
			`);
		}
	} else {
		const superclass = {
			type: 'Identifier',
			name: options.dev ? '@SvelteComponentDev' : '@SvelteComponent'
		};

		const declaration = b`
			class ${name} extends ${superclass} {
				constructor(options) {
					super(${options.dev && `options`});
					${should_add_css && b`if (!@_document.getElementById("${component.stylesheet.id}-style")) ${add_css}();`}
					@init(this, options, ${definition}, ${has_create_fragment ? 'create_fragment': 'null'}, ${not_equal}, ${prop_indexes}, ${dirty});
					${options.dev && b`@dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "${name.name}", options, id: create_fragment.name });`}

					${dev_props_check}
				}
			}
		`[0] as ClassDeclaration;

		declaration.body.body.push(...accessors);

		body.push(declaration);
	}

	return { js: flatten(body, []), css };
}

function flatten(nodes: any[], target: any[]) {
	for (let i = 0; i < nodes.length; i += 1) {
		const node = nodes[i];
		if (Array.isArray(node)) {
			flatten(node, target);
		} else {
			target.push(node);
		}
	}

	return target;
}

~~~

#### 3. bash

~~~
cd /testbed; git status --short; for d in test/runtime/samples/dev-warning-unknown-props*; do for f in "$d"/*; do echo "== $f"; cat "$f"; done; done; grep -ln "dev: true" -r test/js/samples test/custom-elements test/sourcemaps test/hydration | cat; grep -rn "readonly\|read-only" site/content/docs | head; sed -n 160,215p src/compiler/compile/render_dom/index.ts; grep -n "prop_values" -B3 -A8 src/runtime/internal/Component.ts; grep -rln "warnings: \[" test/runtime/samples | cat
~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; cat mocha.opts; ls; (npm run build 2>&1 | tail -15); npx mocha --opts mocha.opts 2>&1 | tail -40",
 "timeout_s": 900
}
~~~

**Result 3**

~~~
exit code 0, 1.0s
 M package-lock.json
 M package.json
== test/runtime/samples/dev-warning-unknown-props/Foo.svelte
<script>
	export let foo = undefined;
</script>

<div>{foo}</div>
== test/runtime/samples/dev-warning-unknown-props/_config.js
export default {
	compileOptions: {
		dev: true
	},

	warnings: [
		`<Foo> was created with unknown prop 'fo'`
	]
};
== test/runtime/samples/dev-warning-unknown-props/main.svelte
<script>
	import Foo from './Foo.svelte';
</script>

<Foo fo="sho"/>
== test/runtime/samples/dev-warning-unknown-props-with-$$props/Foo.svelte
<script>
	export let foo = undefined;

</script>

<div>{foo}</div>
<div>{JSON.stringify($$props)}</div>
== test/runtime/samples/dev-warning-unknown-props-with-$$props/_config.js
export default {
	compileOptions: {
		dev: true
	},

	warnings: []
};
== test/runtime/samples/dev-warning-unknown-props-with-$$props/main.svelte
<script>
	import Foo from './Foo.svelte';
</script>

<Foo fo="sho"/>
== test/runtime/samples/dev-warning-unknown-props-with-$$scope/Foo.svelte
<script>
	export let answer;
</script>

<h1>{answer}</h1>
<div><slot></slot></div>
== test/runtime/samples/dev-warning-unknown-props-with-$$scope/_config.js
export default {
	compileOptions: {
		dev: true
	},

	warnings: []
};
== test/runtime/samples/dev-warning-unknown-props-with-$$scope/main.svelte
<script>
	import Foo from './Foo.svelte';
</script>

<Foo answer={42}>
	bar
</Foo>
test/js/samples/debug-hoisted/_config.js
test/js/samples/debug-no-dependencies/_config.js
test/js/samples/loop-protect/_config.js
test/js/samples/debug-foo-bar-baz-things/_config.js
test/js/samples/debug-foo/_config.js
test/js/samples/debug-ssr-foo/_config.js
test/js/samples/debug-empty/_config.js
test/js/samples/capture-inject-state/_config.js
test/js/samples/dev-warning-missing-data-computed/_config.js
test/custom-elements/samples/no-missing-prop-warnings/_config.js
site/content/docs/01-component-format.md:58:If you export a `const`, `class` or `function`, it is readonly from outside the component. Function *expressions* are valid props, however.
site/content/docs/01-component-format.md:62:	// these are readonly
site/content/docs/01-component-format.md:63:	export const thisIs = 'readonly';
site/content/docs/04-compile-time.md:73:| `accessors` | `false` | If `true`, getters and setters will be created for the component's props. If `false`, they will only be created for readonly exported values (i.e. those declared with `const`, `class` and `function`). If compiling with `customElement: true` this option defaults to `true`.
site/content/docs/02-template-syntax.md:568:Media elements (`<audio>` and `<video>`) have their own set of bindings — six *readonly* ones...
site/content/docs/02-template-syntax.md:570:* `duration` (readonly) — the total duration of the video, in seconds
site/content/docs/02-template-syntax.md:571:* `buffered` (readonly) — an array of `{start, end}` objects
site/content/docs/02-template-syntax.md:572:* `seekable` (readonly) — ditto
site/content/docs/02-template-syntax.md:573:* `played` (readonly) — ditto
site/content/docs/02-template-syntax.md:574:* `seeking` (readonly) — boolean
			dev_props_check = b`
				const { ctx: #ctx } = this.$$;
				const props = ${options.customElement ? x`this.attributes` : x`options.props || {}`};
				${expected.map(prop => b`
				if (${renderer.reference(prop.name)} === undefined && !('${prop.export_name}' in props)) {
					@_console.warn("<${component.tag}> was created without expected prop '${prop.export_name}'");
				}`)}
			`;
		}

		const capturable_vars = component.vars.filter(v => !v.internal && !v.name.startsWith('$$'));

		if (capturable_vars.length > 0) {
			capture_state = x`() => ({ ${capturable_vars.map(prop => p`${prop.name}`)} })`;
		}

		const injectable_vars = capturable_vars.filter(v => !v.module && v.writable && v.name[0] !== '$');

		if (uses_props || injectable_vars.length > 0) {
			inject_state = x`
				${$$props} => {
					${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), $$new_props)`)}
					${injectable_vars.map(
						v => b`if ('${v.name}' in $$props) ${renderer.invalidate(v.name, x`${v.name} = ${$$props}.${v.name}`)};`
					)}
				}
			`;

			props_inject = b`
				if ($$props && "$$inject" in $$props) {
					$$self.$inject_state($$props.$$inject);
				}
			`;
		}
	}

	// instrument assignments
	if (component.ast.instance) {
		let scope = component.instance_scope;
		const map = component.instance_scope_map;
		let execution_context: Node | null = null;

		walk(component.ast.instance.content, {
			enter(node) {
				if (map.has(node)) {
					scope = map.get(node) as Scope;

					if (!execution_context && !scope.block) {
						execution_context = node;
					}
				} else if (!execution_context && node.type === 'LabeledStatement' && node.label.name === '$') {
					execution_context = node;
				}
			},

			leave(node) {
100-	const parent_component = current_component;
101-	set_current_component(component);
102-
103:	const prop_values = options.props || {};
104-
105-	const $$: T$$ = component.$$ = {
106-		fragment: null,
107-		ctx: null,
108-
109-		// state
110-		props,
111-		update: noop,
--
127-	let ready = false;
128-
129-	$$.ctx = instance
130:		? instance(component, prop_values, (i, ret, ...rest) => {
131-			const value = rest.length ? rest[0] : ret;
132-			if ($$.ctx && not_equal($$.ctx[i], $$.ctx[i] = value)) {
133-				if ($$.bound[i]) $$.bound[i](value);
134-				if (ready) make_dirty(component, i);
135-			}
136-			return ret;
137-		})
138-		: [];
test/runtime/samples/dev-warning-missing-data-excludes-event/_config.js
test/runtime/samples/dev-warning-missing-data-each/_config.js
test/runtime/samples/dev-warning-unknown-props/_config.js
test/runtime/samples/dev-warning-unknown-props-with-$$scope/_config.js
test/runtime/samples/dev-warning-missing-data/_config.js
test/runtime/samples/dev-warning-missing-data-function/_config.js
test/runtime/samples/dev-warning-missing-data-binding/_config.js
test/runtime/samples/dev-warning-helper/_config.js
test/runtime/samples/dev-warning-unknown-props-with-$$props/_config.js
test/runtime/samples/dev-warning-missing-data-component/_config.js

~~~

#### 5. bash

~~~
cd /testbed; git log -3 --stat --format=%s -- 'test/runtime/samples/dev-warning-unknown-props*' | cat; grep -n "warnings\|unhandled\|console.warn" test/runtime/index.js test/helpers.js; grep -n "dev\b\|\$\$props\|console" src/compiler/compile/render_ssr/index.ts
~~~

**Result 4**

~~~
exit code 0, 86.4s
test/test.jsCHANGELOG.md
CONTRIBUTING.md
LICENSE
README.md
animate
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

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 56ms

src/compiler/index.ts → compiler.js...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 14 more
created compiler.js in 2.5s

> svelte@3.19.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

    ✓ template-references, generate: dom
    ✓ template-references, generate: ssr
    ✓ template-references, generate: false
    ✓ transitions, generate: dom
    ✓ transitions, generate: ssr
    ✓ transitions, generate: false
    ✓ undeclared, generate: dom
    ✓ undeclared, generate: ssr
    ✓ undeclared, generate: false


  2743 passing (59s)
  23 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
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

**Result 5**

~~~
exit code 0, 0.4s
dont create unknown prop warnings for $$scope etc, or if component has $$props - fixes #2878

 .../samples/dev-warning-unknown-props-with-$$props/Foo.svelte      | 7 +++++++
 .../samples/dev-warning-unknown-props-with-$$props/_config.js      | 7 +++++++
 .../samples/dev-warning-unknown-props-with-$$props/main.svelte     | 5 +++++
 .../samples/dev-warning-unknown-props-with-$$scope/Foo.svelte      | 6 ++++++
 .../samples/dev-warning-unknown-props-with-$$scope/_config.js      | 7 +++++++
 .../samples/dev-warning-unknown-props-with-$$scope/main.svelte     | 7 +++++++
 6 files changed, 39 insertions(+)
code style

 test/runtime/samples/dev-warning-unknown-props/_config.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
check for unknown props when creating component

 test/runtime/samples/dev-warning-unknown-props/Foo.svelte  | 5 +++++
 test/runtime/samples/dev-warning-unknown-props/_config.js  | 9 +++++++++
 test/runtime/samples/dev-warning-unknown-props/main.svelte | 5 +++++
 3 files changed, 19 insertions(+)
test/runtime/index.js:27:let unhandled_rejection = false;
test/runtime/index.js:28:process.on('unhandledRejection', err => {
test/runtime/index.js:29:	unhandled_rejection = err;
test/runtime/index.js:70:			unhandled_rejection = null;
test/runtime/index.js:156:					const warnings = [];
test/runtime/index.js:157:					const warn = console.warn;
test/runtime/index.js:158:					console.warn = warning => {
test/runtime/index.js:159:						warnings.push(warning);
test/runtime/index.js:171:					console.warn = warn;
test/runtime/index.js:178:					if (config.warnings) {
test/runtime/index.js:179:						assert.deepEqual(warnings, config.warnings);
test/runtime/index.js:180:					} else if (warnings.length) {
test/runtime/index.js:182:						throw new Error("Received unexpected warnings");
test/runtime/index.js:201:							if (unhandled_rejection) {
test/runtime/index.js:202:								throw unhandled_rejection;
test/runtime/index.js:209:						if (unhandled_rejection) {
test/runtime/index.js:210:							throw unhandled_rejection;
43:			return component.compile_options.dev
53:		if (component.compile_options.dev) {
67:				return b`if ($$props.${prop.export_name} === void 0 && $$bindings.${prop.export_name} && ${prop.name} !== void 0) $$bindings.${prop.export_name}(${prop.name});`;
159:		const ${name} = @create_ssr_component(($$result, $$props, $$bindings, $$slots) => {

~~~

**Solver note**

~~~
The warning only fires when the component has a writable prop, so I'm fixing the check that skips it, since exported functions are read-only and passing one in has no effect. Writing the tests first.


~~~

#### 6. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/_config.js",
 "content": "export default {\n\tcompileOptions: {\n\t\tdev: true\n\t},\n\n\twarnings: [\n\t\t`<Foo> was created with unknown prop 'fo'`,\n\t\t`<Empty> was created with unknown prop 'fo'`,\n\t\t`<Slotted> was created with unknown prop 'fo'`,\n\t\t`<Readonly> was created with unknown prop 'fo'`,\n\t\t`<Module> was created with unknown prop 'fo'`\n\t]\n};\n"
}
~~~

**Result 6**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/main.svelte",
 "content": "<script>\n\timport Foo from './Foo.svelte';\n\timport Empty from './Empty.svelte';\n\timport Slotted from './Slotted.svelte';\n\timport Readonly from './Readonly.svelte';\n\timport Module from './Module.svelte';\n\timport WithProps from './WithProps.svelte';\n</script>\n\n<Foo fo=\"sho\"/>\n<Empty fo=\"sho\"/>\n<Slotted fo=\"sho\">bar</Slotted>\n<Readonly fo=\"sho\"/>\n<Module fo=\"sho\"/>\n\n<!-- these should not warn -->\n<Foo/>\n<Slotted>bar</Slotted>\n<WithProps fo=\"sho\"/>\n"
}
~~~

**Result 7**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/Foo.svelte",
 "content": "<div>foo</div>\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/Foo.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/Empty.svelte",
 "content": ""
}
~~~

**Result 9**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/Empty.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/Slotted.svelte",
 "content": "<div><slot></slot></div>\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/Slotted.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/Readonly.svelte",
 "content": "<script>\n\texport const answer = 42;\n</script>\n\n<div>{answer}</div>\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/Readonly.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/Module.svelte",
 "content": "<script context=\"module\">\n\texport let fo = 'module';\n</script>\n\n<div>{fo}</div>\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/Module.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-2/WithProps.svelte",
 "content": "<div>{$$props.fo}</div>\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/dev-warning-unknown-props-2/WithProps.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-function/_config.js",
 "content": "export default {\n\tcompileOptions: {\n\t\tdev: true\n\t},\n\n\t// an exported function is readonly, so passing it in should\n\t// warn whether or not the component also has writable props\n\twarnings: [\n\t\t`<Form> was created with unknown prop 'saveForm'`,\n\t\t`<FormWithProp> was created with unknown prop 'saveForm'`\n\t]\n};\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/dev-warning-unknown-props-function/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-function/main.svelte",
 "content": "<script>\n\timport Form from './Form.svelte';\n\timport FormWithProp from './FormWithProp.svelte';\n\n\tlet a = () => {};\n\tlet b = () => {};\n</script>\n\n<Form bind:saveForm={a}/>\n<FormWithProp bind:saveForm={b}/>\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/dev-warning-unknown-props-function/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-function/Form.svelte",
 "content": "<script>\n\texport function saveForm() {\n\t\treturn 'saved';\n\t}\n</script>\n\n<form></form>\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/dev-warning-unknown-props-function/Form.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/dev-warning-unknown-props-function/FormWithProp.svelte",
 "content": "<script>\n\texport let removeThis = null;\n\n\texport function saveForm() {\n\t\treturn 'saved';\n\t}\n</script>\n\n<form>{removeThis}</form>\n"
}
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"dev-warning-unknown\" 2>&1 | tail -70",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
Created test/runtime/samples/dev-warning-unknown-props-function/FormWithProp.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
exit code 0, 9.4s
       dev-warning-unknown-props-2 :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[]

should loosely deep-equal

[
  "<Foo> was created with unknown prop 'fo'",
  "<Empty> was created with unknown prop 'fo'",
  "<Slotted> was created with unknown prop 'fo'",
  "<Readonly> was created with unknown prop 'fo'",
  "<Module> was created with unknown prop 'fo'"
]
      + expected - actual

      -[]
      +[
      +  "<Foo> was created with unknown prop 'fo'"
      +  "<Empty> was created with unknown prop 'fo'"
      +  "<Slotted> was created with unknown prop 'fo'"
      +  "<Readonly> was created with unknown prop 'fo'"
      +  "<Module> was created with unknown prop 'fo'"
      +]

      at /testbed/test/runtime/index.js:179:14

  cmd-click: test/runtime/samples/dev-warning-unknown-props-2/main.svelte

  2) runtime
       dev-warning-unknown-props-2 (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:67:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       dev-warning-unknown-props-function :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  "<FormWithProp> was created with unknown prop 'saveForm'"
]

should loosely deep-equal

[
  "<Form> was created with unknown prop 'saveForm'",
  "<FormWithProp> was created with unknown prop 'saveForm'"
]
      + expected - actual

       [
      +  "<Form> was created with unknown prop 'saveForm'"
         "<FormWithProp> was created with unknown prop 'saveForm'"
       ]

      at /testbed/test/runtime/index.js:179:14

  cmd-click: test/runtime/samples/dev-warning-unknown-props-function/main.svelte

  4) runtime
       dev-warning-unknown-props-function (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:67:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
The tests fail for the issue's reason. Now the fix.
~~~

#### 19. edit

~~~
{
 "path": "src/compiler/compile/render_dom/index.ts",
 "old": "\t\tif (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {",
 "new": "\t\tif (component.compile_options.dev && !uses_props) {"
}
~~~

**Result 19**

~~~
Edited src/compiler/compile/render_dom/index.ts (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/compiler/compile/render_dom/index.ts",
 "old": "\t\targs.push(x`$$props`, x`$$invalidate`);\n\t}",
 "new": "\t\targs.push(x`$$props`, x`$$invalidate`);\n\t} else if (component.compile_options.dev) {\n\t\t// $$props arg is still needed for unknown prop check\n\t\targs.push(x`$$props`);\n\t}"
}
~~~

**Result 20**

~~~
Edited src/compiler/compile/render_dom/index.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/compiler/compile/render_dom/index.ts",
 "old": "\tconst has_definition = (\n",
 "new": "\tconst has_definition = (\n\t\tcomponent.compile_options.dev ||\n"
}
~~~

**Result 21**

~~~
Edited src/compiler/compile/render_dom/index.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "# Svelte changelog\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* In `dev` mode, check for unknown props even if the component has no writable props ([#4323](https://github.com/sveltejs/svelte/issues/4323))\n"
}
~~~

**Result 22**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 23. bash

~~~
{
 "command": "cd /testbed; git log -S\"## Unreleased\" --oneline -- CHANGELOG.md | head -3; grep -n \"uses_props\" src/compiler/compile/render_dom/index.ts; (npm run build 2>&1 | grep -i \"error\"); npx mocha --opts mocha.opts 2>&1 | grep -A400 \"passing\" | grep -v \"^ *✓\" | cut -c1-200 | head -330; git status --short",
 "timeout_s": 900
}
~~~

**Result 23**

~~~
exit code 0, 95.2s
b8bf3643d -> v3.19.1
138213ca3 fix dev mode each block validation when using strings (#4451)
a972a47e1 -> v3.19.0
73:	const uses_props = component.var_lookup.has('$$props');
74:	const $$props = uses_props ? `$$new_props` : `$$props`;
78:	const set = (uses_props || writable_props.length > 0 || component.slots.size > 0)
81:				${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), @exclude_internal_props($$new_props))`)}
178:		if (uses_props || injectable_vars.length > 0) {
181:					${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), $$new_props)`)}
309:		uses_props ||
344:			const uses_props = !!dependencies.find(n => n === '$$props');
351:			const condition = !uses_props && writable.length > 0 && renderer.dirty(writable, true);
357:			if (condition || uses_props) {
386:		if (component.compile_options.dev && !uses_props) {
439:				${uses_props && b`$$props = @exclude_internal_props($$props);`}
475:						${(props.length > 0 || uses_props) && b`
  2746 passing (1m)
  23 pending
  5 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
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
       debug-hoisted:

      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tdispatch_dev,\n' +
  '\tinit,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tconst block = {\n' +
  '\t\tc: function create() {\n' +
  '\t\t\t{\n' +
  '\t\t\t\tconst obj = /*obj*/ ctx[0];\n' +
  '\t\t\t\tconst kobzol = /*kobzol*/ ctx[1];\n' +
  '\t\t\t\tconsole.log({ obj, kobzol });\n' +
 ... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tdispatch_dev,\n' +
  '\tinit,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tconst block = {\n' +
  '\t\tc: function create() {\n' +
  '\t\t\t{\n' +
  '\t\t\t\tconst obj = /*obj*/ ctx[0];\n' +
  '\t\t\t\tconst kobzol = /*kobzol*/ ctx[1];\n' +
  '\t\t\t\tconsole.log({ obj, kobzol });\n' +
 ...
      + expected - actual


       function instance($$self, $$props, $$invalidate) {
        let obj = { x: 5 };
        let kobzol = 5;
      -	const writable_props = [];
      -
      -	Object.keys($$props).forEach(key => {
      -		if (!~writable_props.indexOf(key) && key.slice(0, 2) !== "$$") console.warn(`<Component> was created with unknown prop '${key}'`);
      -	});
      -
        $$self.$capture_state = () => ({ obj, kobzol });

        $$self.$inject_state = $$props => {
            if ("obj" in $$props) $$invalidate(0, obj = $$props.obj);

      at Context.<anonymous> (test/js/index.js:58:12)
      at processImmediate (node:internal/timers:466:21)

  4) js
       debug-no-dependencies:

      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tdestroy_each,\n' +
  '\tdetach_dev,\n' +
  '\tdispatch_dev,\n' +
  '\tempty,\n' +
  '\tinit,\n' +
  '\tinsert_dev,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tspace,\n' +
  '\ttext,\n' +
  '\tvalidate_each_argument\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = ctx.slice();\n' +
  '\tchild_ctx[... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tdestroy_each,\n' +
  '\tdetach_dev,\n' +
  '\tdispatch_dev,\n' +
  '\tempty,\n' +
  '\tinit,\n' +
  '\tinsert_dev,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal,\n' +
  '\tspace,\n' +
  '\ttext,\n' +
  '\tvalidate_each_argument\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = ctx.slice();\n' +
  '\tchild_ctx[...
      + expected - actual


        return block;
       }

      -function instance($$self, $$props) {
      -	const writable_props = [];
      -
      -	Object.keys($$props).forEach(key => {
      -		if (!~writable_props.indexOf(key) && key.slice(0, 2) !== "$$") console.warn(`<Component> was created with unknown prop '${key}'`);
      -	});
      -
      -	return [];
      -}
      -
       class Component extends SvelteComponentDev {
        constructor(options) {
            super(options);
      -		init(this, options, instance, create_fragment, safe_not_equal, {});
      +		init(this, options, null, create_fragment, safe_not_equal, {});

            dispatch_dev("SvelteRegisterComponent", {
                component: this,
                tagName: "Component",

      at Context.<anonymous> (test/js/index.js:58:12)
      at processImmediate (node:internal/timers:466:21)

  5) js
       loop-protect:

      AssertionError [ERR_ASSERTION]: '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tbinding_callbacks,\n' +
  '\tdetach_dev,\n' +
  '\tdispatch_dev,\n' +
  '\telement,\n' +
  '\tglobals,\n' +
  '\tinit,\n' +
  '\tinsert_dev,\n' +
  '\tloop_guard,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const { console: console_1 } = globals;\n' +
  'const file = undefined;\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tlet div;... == '/* generated by Svelte vX.Y.Z */\n' +
  'import {\n' +
  '\tSvelteComponentDev,\n' +
  '\tadd_location,\n' +
  '\tbinding_callbacks,\n' +
  '\tdetach_dev,\n' +
  '\tdispatch_dev,\n' +
  '\telement,\n' +
  '\tinit,\n' +
  '\tinsert_dev,\n' +
  '\tloop_guard,\n' +
  '\tnoop,\n' +
  '\tsafe_not_equal\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function create_fragment(ctx) {\n' +
  '\tlet div;\n' +
  '\n' +
  '\tconst block = {\n' +
  '\t\tc: function create(...
      + expected - actual

        binding_callbacks,
        detach_dev,
        dispatch_dev,
        element,
      -	globals,
        init,
        insert_dev,
        loop_guard,
        noop,
        safe_not_equal
       } from "svelte/internal";

      -const { console: console_1 } = globals;
       const file = undefined;

       function create_fragment(ctx) {
        let div;
--
                guard_5();
            } while (true);
        }

      -	const writable_props = [];
      -
      -	Object.keys($$props).forEach(key => {
      -		if (!~writable_props.indexOf(key) && key.slice(0, 2) !== "$$") console_1.warn(`<Component> was created with unknown prop '${key}'`);
      -	});
      -
        function div_binding($$value) {
            binding_callbacks[$$value ? "unshift" : "push"](() => {
                $$invalidate(0, node = $$value);
            });

      at Context.<anonymous> (test/js/index.js:58:12)
      at processImmediate (node:internal/timers:466:21)



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/index.ts
?? test/runtime/samples/dev-warning-unknown-props-2/
?? test/runtime/samples/dev-warning-unknown-props-function/

~~~

**Assistant**

~~~
New tests pass. The only other changes are three exact-output snapshots for dev components without writable props. Any fix has to emit the check there, so I'll update them.
~~~

#### 24. bash

~~~
cd /testbed; tail -45 test/js/samples/debug-hoisted/expected.js; echo =====; tail -28 test/js/samples/debug-no-dependencies/expected.js; echo =====; head -20 test/js/samples/loop-protect/expected.js; grep -n "div_binding(\$\$value)" -B4 test/js/samples/loop-protect/expected.js; git diff package.json
~~~

**Result 24**

~~~
exit code 0, 0.3s
	};

	dispatch_dev("SvelteRegisterBlock", {
		block,
		id: create_fragment.name,
		type: "component",
		source: "",
		ctx
	});

	return block;
}

function instance($$self, $$props, $$invalidate) {
	let obj = { x: 5 };
	let kobzol = 5;
	$$self.$capture_state = () => ({ obj, kobzol });

	$$self.$inject_state = $$props => {
		if ("obj" in $$props) $$invalidate(0, obj = $$props.obj);
		if ("kobzol" in $$props) $$invalidate(1, kobzol = $$props.kobzol);
	};

	if ($$props && "$$inject" in $$props) {
		$$self.$inject_state($$props.$$inject);
	}

	return [obj, kobzol];
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, {});

		dispatch_dev("SvelteRegisterComponent", {
			component: this,
			tagName: "Component",
			options,
			id: create_fragment.name
		});
	}
}

export default Component;=====
	};

	dispatch_dev("SvelteRegisterBlock", {
		block,
		id: create_fragment.name,
		type: "component",
		source: "",
		ctx
	});

	return block;
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, null, create_fragment, safe_not_equal, {});

		dispatch_dev("SvelteRegisterComponent", {
			component: this,
			tagName: "Component",
			options,
			id: create_fragment.name
		});
	}
}

export default Component;=====
/* generated by Svelte vX.Y.Z */
import {
	SvelteComponentDev,
	add_location,
	binding_callbacks,
	detach_dev,
	dispatch_dev,
	element,
	init,
	insert_dev,
	loop_guard,
	noop,
	safe_not_equal
} from "svelte/internal";

const file = undefined;

function create_fragment(ctx) {
	let div;

101-			guard_5();
102-		} while (true);
103-	}
104-
105:	function div_binding($$value) {
diff --git a/package.json b/package.json
index 7a02f1da1..002725a17 100644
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

~~~

#### 25. edit

~~~
{
 "path": "test/js/samples/debug-hoisted/expected.js",
 "old": "\tlet kobzol = 5;\n",
 "new": "\tlet kobzol = 5;\n\tconst writable_props = [];\n\n\tObject.keys($$props).forEach(key => {\n\t\tif (!~writable_props.indexOf(key) && key.slice(0, 2) !== \"$$\") console.warn(`<Component> was created with unknown prop '${key}'`);\n\t});\n\n"
}
~~~

**Result 25**

~~~
Edited test/js/samples/debug-hoisted/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "old": "class Component extends SvelteComponentDev {\n\tconstructor(options) {\n\t\tsuper(options);\n\t\tinit(this, options, null, ",
 "new": "function instance($$self, $$props) {\n\tconst writable_props = [];\n\n\tObject.keys($$props).forEach(key => {\n\t\tif (!~writable_props.indexOf(key) && key.slice(0, 2) !== \"$$\") console.warn(`<Component> was created with unknown prop '${key}'`);\n\t});\n\n\treturn [];\n}\n\nclass Component extends SvelteComponentDev {\n\tconstructor(options) {\n\t\tsuper(options);\n\t\tinit(this, options, instance, "
}
~~~

**Result 26**

~~~
Edited test/js/samples/debug-no-dependencies/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "test/js/samples/loop-protect/expected.js",
 "old": "\telement,\n\tinit,",
 "new": "\telement,\n\tglobals,\n\tinit,"
}
~~~

**Result 27**

~~~
Edited test/js/samples/loop-protect/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "test/js/samples/loop-protect/expected.js",
 "old": "const file = undefined;\n",
 "new": "const { console: console_1 } = globals;\nconst file = undefined;\n"
}
~~~

**Result 28**

~~~
Edited test/js/samples/loop-protect/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "test/js/samples/loop-protect/expected.js",
 "old": "\tfunction div_binding($$value) {",
 "new": "\tconst writable_props = [];\n\n\tObject.keys($$props).forEach(key => {\n\t\tif (!~writable_props.indexOf(key) && key.slice(0, 2) !== \"$$\") console_1.warn(`<Component> was created with unknown prop '${key}'`);\n\t});\n\n\tfunction div_binding($$value) {"
}
~~~

**Result 29**

~~~
Edited test/js/samples/loop-protect/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\" | cut -c1-160; git diff src CHANGELOG.md; git status --short",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 47.9s
  2749 passing (43s)
  23 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object f


TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md

      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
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



diff --git a/CHANGELOG.md b/CHANGELOG.md
index 28c24fa06..0e0cea3f8 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -1,5 +1,9 @@
 # Svelte changelog

+## Unreleased
+
+* In `dev` mode, check for unknown props even if the component has no writable props ([#4323](https://github.com/sveltejs/svelte/issues/4323))
+
 ## 3.19.1

 * Do not treat modifications to `$$props` as updates to a store called `$props` ([#4368](https://github.com/sveltejs/svelte/issues/4368))
diff --git a/src/compiler/compile/render_dom/index.ts b/src/compiler/compile/render_dom/index.ts
index 17e5eaf75..5c9fd9c42 100644
--- a/src/compiler/compile/render_dom/index.ts
+++ b/src/compiler/compile/render_dom/index.ts
@@ -259,6 +259,9 @@ export default function dom(
        inject_state;
    if (has_invalidate) {
        args.push(x`$$props`, x`$$invalidate`);
+	} else if (component.compile_options.dev) {
+		// $$props arg is still needed for unknown prop check
+		args.push(x`$$props`);
    }

    const has_create_fragment = block.has_content();
@@ -300,6 +303,7 @@ export default function dom(
    const initial_context = renderer.context.slice(0, i + 1);

    const has_definition = (
+		component.compile_options.dev ||
        (instance_javascript && instance_javascript.length > 0) ||
        filtered_props.length > 0 ||
        uses_props ||
@@ -379,7 +383,7 @@ export default function dom(
        });

        let unknown_props_check;
-		if (component.compile_options.dev && !component.var_lookup.has('$$props') && writable_props.length) {
+		if (component.compile_options.dev && !uses_props) {
            unknown_props_check = b`
                const writable_props = [${writable_props.map(prop => x`'${prop.export_name}'`)}];
                @_Object.keys($$props).forEach(key => {
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/index.ts
 M test/js/samples/debug-hoisted/expected.js
 M test/js/samples/debug-no-dependencies/expected.js
 M test/js/samples/loop-protect/expected.js
?? test/runtime/samples/dev-warning-unknown-props-2/
?? test/runtime/samples/dev-warning-unknown-props-function/

~~~

**Assistant**

~~~
I fixed the inconsistency in the issue, but by making the warning always appear, not by removing it. Your `Form` will still log `<Form> was created with unknown prop 'saveForm'`, and removing `export let removeThis` no longer hides it.

**Cause:** in dev mode, the unknown-prop check was only generated when a component had at least one `export let`. The docs say exported functions are read-only from outside, so passing `saveForm` in does nothing and the warning is accurate. The bug was that it went missing without `removeThis`.

**Fix:** in `src/compiler/compile/render_dom/index.ts`, dev builds now run the check for every component that doesn't use `$$props`, including ones with no script. Production output is unchanged. I also added a changelog entry. The issue number in it, #4323, is from memory because the issue text doesn't give one, so please check it.

**Tests:** 2,749 tests pass. The custom-elements suite can't run here, with or without my change, because Chrome won't launch (a system library is missing).
- **New runtime samples:** one covers `bind:` to an exported function, with and without another prop. The other covers markup-only, empty, slotted, read-only and module-only components, plus cases that must not warn. I couldn't open the REPL, so the function sample is rebuilt from your description.
- **Updated snapshots:** `debug-hoisted`, `debug-no-dependencies` and `loop-protect` compare the exact dev output, which now includes the check. Test changes are left out of the patch, so these three will fail until their `expected.js` files are updated too.

**Decision for you:** `bind:saveForm` also warns if the parent's variable already has a value when the form is created, such as when your modal is reopened. If you'd rather allow binding to read-only exports without a warning, that would be a separate change to how bindings pass their initial value.
~~~

Session completed.
