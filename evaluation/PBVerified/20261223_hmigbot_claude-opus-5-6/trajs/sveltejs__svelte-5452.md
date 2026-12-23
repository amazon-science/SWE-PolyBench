# sveltejs__svelte-5452

Local evaluation result: resolved.

Submitted patch SHA-256: `8d253cc3cee822598517a2466d5548d5dd83144c77737562ed7bd4bdcbe103c3`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; head -20 CHANGELOG.md; grep -n '"scripts"' -A25 package.json; cat src/compiler/compile/render_dom/invalidate.ts; ls test/runtime/samples | grep -iE "store|destruct"; grep -rn "invalidate(" src/compiler | head -40
~~~

**Result 1**

~~~
exit code 0, 0.7s
6e0cd9bcb fix missing-declaration warning for use:obj.method (#5454)
4c135b0b8 Update editor recommendations of old blog post (#5434)
e867a4de3 -> v3.26.0
6c8bd6e5a Include link to VS Code extension in tutorial (#5231)
b5b02f856 whitelist [open] attribute selector for <details> (#5425)
 M package-lock.json
 M package.json
# Svelte changelog

## Unreleased

* Fix erroneous `missing-declaration` warning with `use:obj.method` ([#5451](https://github.com/sveltejs/svelte/issues/5451))

## 3.26.0

* Support `use:obj.method` as actions ([#3935](https://github.com/sveltejs/svelte/issues/3935))
* Support `_` as numeric separator ([#5407](https://github.com/sveltejs/svelte/issues/5407))
* Fix assignments to properties on store values ([#5412](https://github.com/sveltejs/svelte/issues/5412))
* Add special style scoping handling of `[open]` selectors on `<details>` elements ([#5421](https://github.com/sveltejs/svelte/issues/5421))
* Support `import.meta` in template expressions ([#5422](https://github.com/sveltejs/svelte/issues/5422))

## 3.25.1

* Fix specificity of certain styles involving a child selector ([#4795](https://github.com/sveltejs/svelte/issues/4795))
* Fix transitions that are parameterised with stores ([#5244](https://github.com/sveltejs/svelte/issues/5244))
* Fix scoping of styles involving child selector and `*` ([#5370](https://github.com/sveltejs/svelte/issues/5370))
* Fix destructuring which reassigns stores ([#5388](https://github.com/sveltejs/svelte/issues/5388))
25:  "scripts": {
26-    "test": "mocha",
27-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
28-    "quicktest": "mocha",
29-    "precoverage": "c8 mocha",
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
import { nodes_match } from '../../utils/nodes_match';
import { Scope } from '../utils/scope';
import { x } from 'code-red';
import { Node, Expression } from 'estree';
import Renderer from './Renderer';
import { Var } from '../../interfaces';

export function invalidate(renderer: Renderer, scope: Scope, node: Node, names: Set<string>, main_execution_context: boolean = false) {
	const { component } = renderer;

	const [head, ...tail] = Array.from(names)
		.filter(name => {
			const owner = scope.find_owner(name);
			return !owner || owner === component.instance_scope;
		})
		.map(name => component.var_lookup.get(name))
		.filter(variable =>	{
			return variable && (
				!variable.hoistable &&
				!variable.global &&
				!variable.module &&
				(
					variable.referenced ||
					variable.subscribable ||
					variable.is_reactive_dependency ||
					variable.export_name ||
					variable.name[0] === '$'
				)
			);
		}) as Var[];

	function get_invalidated(variable: Var, node?: Expression) {
		if (main_execution_context && !variable.subscribable && variable.name[0] !== '$') {
			return node;
		}
		return renderer.invalidate(variable.name, undefined, main_execution_context);
	}

	if (head) {
		component.has_reactive_assignments = true;

		if (node.type === 'AssignmentExpression' && node.operator === '=' && nodes_match(node.left, node.right) && tail.length === 0) {
			return get_invalidated(head, node);
		} else {
			const is_store_value = head.name[0] === '$' && head.name[1] !== '$';
			const extra_args = tail.map(variable => get_invalidated(variable)).filter(Boolean);

			const pass_value = (
				!main_execution_context &&
				(
					extra_args.length > 0 ||
					(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||
					(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))
				)
			);

			if (pass_value) {
				extra_args.unshift({
					type: 'Identifier',
					name: head.name
				});
			}

			let invalidate = is_store_value
				? x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name})`
				: !main_execution_context
					? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`
					: extra_args.length
						? [node, ...extra_args]
						: node;

			if (head.subscribable && head.reassigned) {
				const subscribe = `$$subscribe_${head.name}`;
				invalidate = x`${subscribe}(${invalidate})`;
			}

			return invalidate;
		}
	}

	return node;
}action-custom-event-handler-in-each-destructured
await-then-destruct-array
await-then-destruct-default
await-then-destruct-object
await-then-destruct-rest
binding-store
binding-store-deep
binding-this-store
component-binding-store
component-slot-let-destructured
component-slot-let-destructured-2
destructuring
destructuring-assignment-array
destructuring-between-exports
each-block-destructured-array
each-block-destructured-array-sparse
each-block-destructured-default
each-block-destructured-object
each-block-destructured-object-binding
each-block-destructured-object-reserved-key
each-block-destructured-object-rest
event-handler-destructured
if-block-component-store-function-conditionals
instrumentation-script-destructuring
instrumentation-template-destructuring
reactive-assignment-in-complex-declaration-with-store
reactive-values-implicit-destructured
reactive-values-store-destructured-undefined
store-assignment-updates
store-assignment-updates-property
store-assignment-updates-reactive
store-auto-subscribe
store-auto-subscribe-event-callback
store-auto-subscribe-immediate
store-auto-subscribe-immediate-multiple-vars
store-auto-subscribe-implicit
store-auto-subscribe-in-each
store-auto-subscribe-in-reactive-declaration
store-auto-subscribe-in-script
store-auto-subscribe-missing-global-script
store-auto-subscribe-missing-global-template
store-auto-subscribe-nullish
store-contextual
store-dev-mode-error
store-each-binding
store-each-binding-deep
store-each-binding-destructuring
store-imported
store-imported-module
store-imported-module-b
store-imports-hoisted
store-increment-updates-reactive
store-invalidation-while-update-1
store-invalidation-while-update-2
store-prevent-user-declarations
store-resubscribe
store-resubscribe-b
store-resubscribe-c
store-resubscribe-export
store-resubscribe-observable
store-shadow-scope
store-template-expression-scope
store-unreferenced
transition-js-if-outro-unrelated-component-store-update
window-binding-scroll-store
src/compiler/compile/render_dom/Renderer.ts:169:	invalidate(name: string, value?, main_execution_context: boolean = false) {
src/compiler/compile/render_dom/Renderer.ts:176:			  : x`${`$$subscribe_${name}`}($$invalidate(${member.index}, ${value || name}))`;
src/compiler/compile/render_dom/Renderer.ts:197:			return x`$$invalidate(${member.index}, ${value})`;
src/compiler/compile/render_dom/Renderer.ts:219:			.map(n => x`$$invalidate(${this.context_lookup.get(n).index}, ${n})`)
src/compiler/compile/render_dom/invalidate.ts:8:export function invalidate(renderer: Renderer, scope: Scope, node: Node, names: Set<string>, main_execution_context: boolean = false) {
src/compiler/compile/render_dom/invalidate.ts:36:		return renderer.invalidate(variable.name, undefined, main_execution_context);
src/compiler/compile/render_dom/invalidate.ts:67:					? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`
src/compiler/compile/render_dom/index.ts:98:				${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), @exclude_internal_props($$new_props))`)}
src/compiler/compile/render_dom/index.ts:100:				${uses_rest && renderer.invalidate('$$restProps', x`$$restProps = ${compute_rest}`)}
src/compiler/compile/render_dom/index.ts:102:					b`if ('${prop.export_name}' in ${$$props}) ${renderer.invalidate(prop.name, x`${prop.name} = ${$$props}.${prop.export_name}`)};`
src/compiler/compile/render_dom/index.ts:105:				b`if ('$$scope' in ${$$props}) ${renderer.invalidate('$$scope', x`$$scope = ${$$props}.$$scope`)};`}
src/compiler/compile/render_dom/index.ts:200:					${uses_props && renderer.invalidate('$$props', x`$$props = @assign(@assign({}, $$props), $$new_props)`)}
src/compiler/compile/render_dom/index.ts:202:						v => b`if ('${v.name}' in $$props) ${renderer.invalidate(v.name, x`${v.name} = ${$$props}.${v.name}`)};`
src/compiler/compile/render_dom/index.ts:252:					this.replace(invalidate(renderer, scope, node, names, execution_context === null));
src/compiler/compile/render_dom/index.ts:263:				: b`@component_subscribe($$self, ${name}, #value => $$invalidate(${i}, ${value} = #value))`;
src/compiler/compile/render_dom/index.ts:335:			@component_subscribe($$self, ${name.slice(1)}, $$value => $$invalidate(${renderer.context_lookup.get(name).index}, ${name} = $$value));
src/compiler/compile/render_dom/index.ts:386:				return b`let ${$name}, ${unsubscribe} = @noop, ${subscribe} = () => (${unsubscribe}(), ${unsubscribe} = @subscribe(${name}, $$value => $$invalidate(${i}, ${$name} = $$value)), ${name})`;
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:382:					${renderer.invalidate(dependencies[0])};
src/compiler/compile/render_dom/wrappers/Window.ts:129:					${props.map(prop => renderer.invalidate(prop.name, x`${prop.name} = @_window.${prop.value}`))}
src/compiler/compile/render_dom/wrappers/Window.ts:167:					${renderer.invalidate(name, x`${name} = @_navigator.onLine`)}
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:22:			.map(dep => b`${block.renderer.invalidate(dep)};`)}
src/compiler/compile/render_dom/wrappers/Element/index.ts:576:					.map(dep => b`${this.renderer.invalidate(dep)};`)}
src/compiler/compile/render_dom/wrappers/Element/index.ts:815:					block.chunks.outro.push(b`if (${intro_name}) ${intro_name}.invalidate();`);
src/compiler/compile/nodes/shared/Expression.ts:358:					this.replace(invalidate(block.renderer, scope, node, traced));

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -8 -- src/compiler/compile/render_dom/invalidate.ts; git log -3 --stat --format='%h %s' -- src/compiler/compile/render_dom/invalidate.ts; cat src/runtime/internal/utils.ts | grep -n "set_store_value" -A5; grep -rn "set_store_value\|extract_names\|extract_identifiers" src | head -40; ls test/js/samples | head -100
~~~

**Result 2**

~~~
exit code 0, 0.5s
b3f54bd2c fix store direct property assignment (#5416)
1ce6ac5d4 fix destructuring to get multiple stores (#5390)
19f1c9cb7 don't treat $$-names as stores during invalidation (#4453)
0625fc218 fix invalidation in ++foo.bar (#4395)
d78f32ee5 fix arrow function precedence (#4385)
3cce56b5d remove instrumentation from main execution context
cd21acfb3 Bitmask-based change tracking (#3945)
b3f54bd2c fix store direct property assignment (#5416)

 src/compiler/compile/render_dom/invalidate.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
1ce6ac5d4 fix destructuring to get multiple stores (#5390)

 src/compiler/compile/render_dom/invalidate.ts | 20 ++++++++++++--------
 1 file changed, 12 insertions(+), 8 deletions(-)
19f1c9cb7 don't treat $$-names as stores during invalidation (#4453)

 src/compiler/compile/render_dom/invalidate.ts | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
152:export function set_store_value(store, ret, value = ret) {
153-	store.set(value);
154-	return ret;
155-}
156-
157-export const has_prop = (obj, prop) => Object.prototype.hasOwnProperty.call(obj, prop);
src/runtime/internal/utils.ts:152:export function set_store_value(store, ret, value = ret) {
src/compiler/compile/utils/scope.ts:2:import { analyze, Scope, extract_names, extract_identifiers } from 'periscopic';
src/compiler/compile/utils/scope.ts:8:export { Scope, extract_names, extract_identifiers };
src/compiler/compile/render_dom/invalidate.ts:65:				? x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name})`
src/compiler/compile/render_dom/index.ts:6:import { extract_names, Scope } from '../utils/scope';
src/compiler/compile/render_dom/index.ts:250:					const names = new Set(extract_names(assignee));
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:18:import { extract_names } from 'periscopic';
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:74:				extract_names(l.value || l.name).forEach(name => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:27:import { extract_names } from 'periscopic';
src/compiler/compile/render_dom/wrappers/Element/index.ts:172:				extract_names(l.value || l.name).forEach(name => {
src/compiler/compile/Component.ts:9:	extract_names,
src/compiler/compile/Component.ts:11:	extract_identifiers
src/compiler/compile/Component.ts:470:						extract_names(declarator.id).forEach(name => {
src/compiler/compile/Component.ts:609:			extract_names(expression.left).forEach(name => {
src/compiler/compile/Component.ts:805:					const names = extract_names(assignee);
src/compiler/compile/Component.ts:923:								extract_names(declarator.id).forEach(name => {
src/compiler/compile/Component.ts:1192:							extract_identifiers(left).forEach(node => {
src/compiler/compile/nodes/shared/Expression.ts:5:import { create_scopes, Scope, extract_names } from '../../utils/scope';
src/compiler/compile/nodes/shared/Expression.ts:129:						names = extract_names(deep ? get_object(node.left) : node.left);
src/compiler/compile/nodes/shared/Expression.ts:131:						names = extract_names(get_object(node.argument));
src/compiler/compile/nodes/shared/Expression.ts:329:					const names = new Set(extract_names(assignee));
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","update_slot","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);
action
action-custom-event-handler
bind-online
bind-open
bind-width-height
bindings-readonly-order
capture-inject-dev-only
capture-inject-state
collapses-text-around-comments
component-static
component-static-array
component-static-immutable
component-static-immutable2
component-static-var
component-store-access-invalidate
component-store-file-invalidate
component-store-reassign-invalidate
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
data-attribute
debug-empty
debug-foo
debug-foo-bar-baz-things
debug-hoisted
debug-no-dependencies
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
empty-dom
event-handler-dynamic
event-handler-no-passive
event-modifiers
head-no-whitespace
hoisted-const
hoisted-let
hydrated-void-element
if-block-complex
if-block-no-update
if-block-simple
import-meta
initial-context
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
inline-style-without-updates
input-files
input-no-initial-value
input-range
input-value
input-without-blowback-guard
instrumentation-script-if-no-block
instrumentation-script-main-block
instrumentation-script-x-equals-x
instrumentation-template-if-no-block
instrumentation-template-x-equals-x
legacy-input-type
loop-protect
media-bindings
non-imported-component
non-mutable-reference
optional-chaining
reactive-values-non-topologically-ordered
reactive-values-non-writable-dependencies
select-dynamic-value
setup-method
src-attribute-check
ssr-no-oncreate-etc
ssr-preserve-comments
svg-title
title
transition-local
transition-repeated-outro
unchanged-expression
unreferenced-state-not-invalidated
use-elements-as-anchors
valid-inner-html-for-static-element
video-bindings
window-binding-online
window-binding-scroll

~~~

#### 3. bash

~~~
cd /testbed; git show 1ce6ac5d4 b3f54bd2c; sed -n 160,235p src/compiler/compile/render_dom/Renderer.ts; sed -n 215,275p src/compiler/compile/render_dom/index.ts; sed -n 370,395p src/compiler/compile/render_dom/index.ts; cat src/compiler/compile/render_ssr/index.ts; sed -n 300,375p src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 3**

~~~
exit code 0, 0.4s
commit 1ce6ac5d483c12d42096370947ff7ae0bccb2c13
Author: [author removed]
Date:   Tue Sep 15 21:03:09 2020 +0800

    fix destructuring to get multiple stores (#5390)

diff --git a/CHANGELOG.md b/CHANGELOG.md
index b4ffb19d3..2c9922a08 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -5,6 +5,7 @@
 * Fix specificity of certain styles involving a child selector ([#4795](https://github.com/sveltejs/svelte/issues/4795))
 * Fix transitions that are parameterised with stores ([#5244](https://github.com/sveltejs/svelte/issues/5244))
 * Fix scoping of styles involving child selector and `*` ([#5370](https://github.com/sveltejs/svelte/issues/5370))
+* Fix destructuring which reassigns stores ([#5388](https://github.com/sveltejs/svelte/issues/5388))

 ## 3.25.0

diff --git a/src/compiler/compile/Component.ts b/src/compiler/compile/Component.ts
index ed2b10e40..078ecb886 100644
--- a/src/compiler/compile/Component.ts
+++ b/src/compiler/compile/Component.ts
@@ -947,12 +947,6 @@ export default class Component {
                            const variable = component.var_lookup.get(name);

                            if (variable.export_name && variable.writable) {
-								const insert = variable.subscribable
-									? get_insert(variable)
-									: null;
-
-								parent[key].splice(index + 1, 0, insert);
-
                                declarator.id = {
                                    type: 'ObjectPattern',
                                    properties: [{
@@ -973,7 +967,9 @@ export default class Component {
                                };

                                declarator.init = x`$$props`;
-							} else if (variable.subscribable) {
+							}
+
+							if (variable.subscribable && declarator.init) {
                                const insert = get_insert(variable);
                                parent[key].splice(index + 1, 0, ...insert);
                            }
diff --git a/src/compiler/compile/render_dom/Renderer.ts b/src/compiler/compile/render_dom/Renderer.ts
index 6fc026de2..0990281d9 100644
--- a/src/compiler/compile/render_dom/Renderer.ts
+++ b/src/compiler/compile/render_dom/Renderer.ts
@@ -166,12 +166,14 @@ export default class Renderer {
        return member;
    }

-	invalidate(name: string, value?) {
+	invalidate(name: string, value?, main_execution_context: boolean = false) {
        const variable = this.component.var_lookup.get(name);
        const member = this.context_lookup.get(name);

        if (variable && (variable.subscribable && (variable.reassigned || variable.export_name))) {
-			return x`${`$$subscribe_${name}`}($$invalidate(${member.index}, ${value || name}))`;
+			return main_execution_context
+			  ? x`${`$$subscribe_${name}`}(${value || name})`
+			  : x`${`$$subscribe_${name}`}($$invalidate(${member.index}, ${value || name}))`;
        }

        if (name[0] === '$' && name[1] !== '$') {
diff --git a/src/compiler/compile/render_dom/invalidate.ts b/src/compiler/compile/render_dom/invalidate.ts
index 28e4f37e3..c7d9759cc 100644
--- a/src/compiler/compile/render_dom/invalidate.ts
+++ b/src/compiler/compile/render_dom/invalidate.ts
@@ -31,10 +31,9 @@ export function invalidate(renderer: Renderer, scope: Scope, node: Node, names:

    function get_invalidated(variable: Var, node?: Expression) {
        if (main_execution_context && !variable.subscribable && variable.name[0] !== '$') {
-			return node || x`${variable.name}`;
+			return node;
        }
-
-		return renderer.invalidate(variable.name);
+		return renderer.invalidate(variable.name, undefined, main_execution_context);
    }

    if (head) {
@@ -44,12 +43,15 @@ export function invalidate(renderer: Renderer, scope: Scope, node: Node, names:
            return get_invalidated(head, node);
        } else {
            const is_store_value = head.name[0] === '$' && head.name[1] !== '$';
-			const extra_args = tail.map(variable => get_invalidated(variable));
+			const extra_args = tail.map(variable => get_invalidated(variable)).filter(Boolean);

            const pass_value = (
-				extra_args.length > 0 ||
-				(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||
-				(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))
+				!main_execution_context &&
+				(
+					extra_args.length > 0 ||
+					(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||
+					(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))
+				)
            );

            if (pass_value) {
@@ -63,7 +65,9 @@ export function invalidate(renderer: Renderer, scope: Scope, node: Node, names:
                ? x`@set_store_value(${head.name.slice(1)}, ${node}, ${extra_args})`
                : !main_execution_context
                    ? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`
-					: node;
+					: extra_args.length
+						? [node, ...extra_args]
+						: node;

            if (head.subscribable && head.reassigned) {
                const subscribe = `$$subscribe_${head.name}`;
diff --git a/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/_config.js b/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/_config.js
new file mode 100644
index 000000000..e74cea70f
--- /dev/null
+++ b/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/_config.js
@@ -0,0 +1,3 @@
+export default {
+	html: `<h1>2 2 xxx 5 6</h1>`
+};
\ No newline at end of file
diff --git a/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/main.svelte b/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/main.svelte
new file mode 100644
index 000000000..5ad442e1d
--- /dev/null
+++ b/test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/main.svelte
@@ -0,0 +1,16 @@
+<script>
+	import { writable } from 'svelte/store';
+
+	let eid = writable(1);
+	let foo;
+	let u;
+	let v;
+	let w;
+	[u, v, w] = [
+		{id: eid = writable(foo = 2), name: 'xxx'},
+		5,
+		writable(6)
+	];
+</script>
+
+<h1>{foo} {$eid} {u.name} {v} {$w}</h1>
diff --git a/test/runtime/samples/reactive-assignment-in-declaration/main.svelte b/test/runtime/samples/reactive-assignment-in-declaration/main.svelte
index 8aa0
...[7020 characters omitted]...
.context_lookup.get(name);

				if (!member) return;
	// instrument assignments
	if (component.ast.instance) {
		let scope = component.instance_scope;
		const map = component.instance_scope_map;
		let execution_context: Node | null = null;

		walk(component.ast.instance.content, {
			enter(node: Node) {
				if (map.has(node)) {
					scope = map.get(node) as Scope;

					if (!execution_context && !scope.block) {
						execution_context = node;
					}
				} else if (!execution_context && node.type === 'LabeledStatement' && node.label.name === '$') {
					execution_context = node;
				}
			},

			leave(node: Node) {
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
		if (component.compile_options.dev && !(uses_props || uses_rest)) {
			unknown_props_check = b`
				const writable_props = [${writable_props.map(prop => x`'${prop.export_name}'`)}];
import { b } from 'code-red';
import Component from '../Component';
import { CompileOptions, CssResult } from '../../interfaces';
import { string_literal } from '../utils/stringify';
import Renderer from './Renderer';
import { INode as TemplateNode } from '../nodes/interfaces'; // TODO
import Text from '../nodes/Text';
import { LabeledStatement, Statement, Node } from 'estree';

export default function ssr(
	component: Component,
	options: CompileOptions
): {js: Node[]; css: CssResult} {
	const renderer = new Renderer({
		name: component.name
	});

	const { name } = component;

	// create $$render function
	renderer.render(trim(component.fragment.children), Object.assign({
		locate: component.locate
	}, options));

	// TODO put this inside the Renderer class
	const literal = renderer.pop();

	// TODO concatenate CSS maps
	const css = options.customElement ?
		{ code: null, map: null } :
		component.stylesheet.render(options.filename, true);

	const uses_rest = component.var_lookup.has('$$restProps');
	const props = component.vars.filter(variable => !variable.module && variable.export_name);
	const rest = uses_rest ? b`let $$restProps = @compute_rest_props($$props, [${props.map(prop => `"${prop.export_name}"`).join(',')}]);` : null;

	const uses_slots = component.var_lookup.has('$$slots');
	const slots = uses_slots ? b`let $$slots = @compute_slots(#slots);` : null;

	const reactive_stores = component.vars.filter(variable => variable.name[0] === '$' && variable.name[1] !== '$');
	const reactive_store_values = reactive_stores
		.map(({ name }) => {
			const store_name = name.slice(1);
			const store = component.var_lookup.get(store_name);
			if (store && store.hoistable) return null;

			const assignment = b`${name} = @get_store_value(${store_name});`;

			return component.compile_options.dev
				? b`@validate_store(${store_name}, '${store_name}'); ${assignment}`
				: assignment;
		})
		.filter(Boolean);

	component.rewrite_props(({ name }) => {
		const value = `$${name}`;

		let insert = b`${value} = @get_store_value(${name})`;
		if (component.compile_options.dev) {
			insert = b`@validate_store(${name}, '${name}'); ${insert}`;
		}

		return insert;
	});

	const instance_javascript = component.extract_javascript(component.ast.instance);

	// TODO only do this for props with a default value
	const parent_bindings = instance_javascript
		? component.vars
			.filter(variable => !variable.module && variable.export_name)
			.map(prop => {
				return b`if ($$props.${prop.export_name} === void 0 && $$bindings.${prop.export_name} && ${prop.name} !== void 0) $$bindings.${prop.export_name}(${prop.name});`;
			})
		: [];

	const injected = Array.from(component.injected_reactive_declaration_vars).filter(name => {
		const variable = component.var_lookup.get(name);
		return variable.injected;
	});

	const reactive_declarations = component.reactive_declarations.map(d => {
		const body: Statement = (d.node as LabeledStatement).body;

		let statement = b`${body}`;

		if (!d.declaration) { // TODO do not add label if it's not referenced
			statement = b`$: { ${statement} }`;
		}

		return statement;
	});

	const main = renderer.has_bindings
		? b`
			let $$settled;
			let $$rendered;

			do {
				$$settled = true;

				${reactive_store_values}

				${injected.map(name => b`let ${name};`)}

				${reactive_declarations}

				$$rendered = ${literal};
			} while (!$$settled);

			return $$rendered;
		`
		: b`
			${reactive_store_values}

			${injected.map(name => b`let ${name};`)}

			${reactive_declarations}

			return ${literal};`;

	const blocks = [
		rest,
		slots,
		...reactive_stores.map(({ name }) => {
			const store_name = name.slice(1);
			const store = component.var_lookup.get(store_name);
			if (store && store.hoistable) {
				return b`let ${name} = @get_store_value(${store_name});`;
			}
			return b`let ${name};`;
		}),

		instance_javascript,
		...parent_bindings,
		css.code && b`$$result.css.add(#css);`,
		main
	].filter(Boolean);

	const js = b`
		${css.code ? b`
		const #css = {
			code: "${css.code}",
			map: ${css.map ? string_literal(css.map.toString()) : 'null'}
		};` : null}

		${component.extract_javascript(component.ast.module)}

		${component.fully_hoisted}

		const ${name} = @create_ssr_component(($$result, $$props, $$bindings, #slots) => {
			${blocks}
		});
	`;

	return {js, css};
}

function trim(nodes: TemplateNode[]) {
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
						} else {
							declarations.push(b`
								function ${id}() {
									return ${callee}(${context_args});
								}
							`);
						}
					}

					function_expression = null;
					dependencies = null;
					contextual_dependencies = null;

					if (parent && parent.type === 'Property') {
						parent.method = false;
					}
				}

				if (node.type === 'AssignmentExpression' || node.type === 'UpdateExpression') {
					const assignee = node.type === 'AssignmentExpression' ? node.left : node.argument;

					const object_name = get_object(assignee).name;

					if (scope.has(object_name)) return;

					// normally (`a = 1`, `b.c = 2`), there'll be a single name
					// (a or b). In destructuring cases (`[d, e] = [e, d]`) there
					// may be more, in which case we need to tack the extra ones
					// onto the initial function call
					const names = new Set(extract_names(assignee));

					const traced: Set<string> = new Set();
					names.forEach(name => {
						const dependencies = template_scope.dependencies_for_name.get(name);
						if (dependencies) {
							dependencies.forEach(name => traced.add(name));
						} else {
							traced.add(name);
						}
					});

					const context = block.bindings.get(object_name);

					if (context) {
						// for `{#each array as item}`
						// replace `item = 1` to `each_array[each_index] = 1`, this allow us to mutate the array
						// rather than mutating the local `item` variable
						const { snippet, object, property } = context;
						const replaced: any = replace_object(assignee, snippet);
						if (node.type === 'AssignmentExpression') {
							node.left = replaced;
						} else {
							node.argument = replaced;
						}
						contextual_dependencies.add(object.name);
						contextual_dependencies.add(property.name);
					}

					this.replace(invalidate(block.renderer, scope, node, traced));
				}
			}
		});

		if (declarations.length > 0) {
			block.maintain_context = true;
			declarations.forEach(declaration => {
				block.chunks.init.push(declaration);
			});
		}

		return (this.manipulated = node as Node);
	}
}

function get_function_name(_node, parent) {
	if (parent.type === 'EventHandler') {

~~~

#### 4. bash

~~~
cd /testbed; grep -rn "set_store_value" test --include=*.js --include=*.svelte | head -20; for d in store-assignment-updates-property store-resubscribe-c; do head -100 test/runtime/samples/$d/*; done; grep -rn "@\?set_store_value\|\$\$subscribe" src site/content | head; sed -n 1,60p test/runtime/index.ts; cat .mocharc*; for i in instrumentation-template-destructuring store-each-binding-destructuring reactive-assignment-in-complex-declaration-with-store; do head -60 test/runtime/samples/$i/*; done
~~~

**Result 4**

~~~
exit code 0, 0.5s
test/js/samples/component-store-file-invalidate/expected.js:7:	set_store_value
test/js/samples/component-store-file-invalidate/expected.js:17:		set_store_value(count, $count++, $count);
==> test/runtime/samples/store-assignment-updates-property/_config.js <==
export default {
	html: `
		<p>a: {"foo":3,"bar":2}</p>
		<p>b: {"foo":3}</p>
		<button></button>
		<button></button>
	`,
	skip_if_ssr: true,

	async test({ assert, component, target, window }) {
		const [btn1, btn2] = target.querySelectorAll('button');
		const click = new window.MouseEvent('click');

		await btn1.dispatchEvent(click);

		assert.htmlEqual(target.innerHTML, `
			<p>a: {"foo":4,"bar":2}</p>
			<p>b: {"foo":4,"baz":0}</p>
			<button></button>
			<button></button>
		`);

		await btn2.dispatchEvent(click);

		assert.htmlEqual(target.innerHTML, `
			<p>a: {"foo":5,"bar":2}</p>
			<p>b: {"foo":5,"qux":0}</p>
			<button></button>
			<button></button>
		`);
	}
};
==> test/runtime/samples/store-assignment-updates-property/main.svelte <==
<script>
	import { writable } from '../../../../store';

	const a = writable({ foo: 1, bar: 2 });
	$a.foo = 3;

	const b = writable({ foo: 1, bar: 2 });
	$b = { foo: 3 };

	function update() {
		$a.foo = $a.foo + 1;
		$b = { foo: $b.foo + 1, qux: 0 };
	}
</script>

<p>a: {JSON.stringify($a)}</p>
<p>b: {JSON.stringify($b)}</p>

<button on:click={() => {
	$a.foo = $a.foo + 1;
	$b = { foo: $b.foo + 1, baz: 0 };
}} />

<button on:click={update} />==> test/runtime/samples/store-resubscribe-c/_config.js <==
export default {
	html: `31 42`
};

==> test/runtime/samples/store-resubscribe-c/main.svelte <==
<script>
	import { writable } from 'svelte/store';
	const context = {
		store1: writable(31),
		store2: writable(42)
	};
	let store1;
	let store2;
	({
		store1,
		store2
	} = context);
</script>

{$store1}
{$store2}
src/runtime/internal/utils.ts:152:export function set_store_value(store, ret, value = ret) {
src/compiler/compile/render_dom/Renderer.ts:175:			  ? x`${`$$subscribe_${name}`}(${value || name})`
src/compiler/compile/render_dom/Renderer.ts:176:			  : x`${`$$subscribe_${name}`}($$invalidate(${member.index}, ${value || name}))`;
src/compiler/compile/render_dom/invalidate.ts:65:				? x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name})`
src/compiler/compile/render_dom/invalidate.ts:73:				const subscribe = `$$subscribe_${head.name}`;
src/compiler/compile/render_dom/index.ts:262:				? b`${`$$subscribe_${name}`}()`
src/compiler/compile/render_dom/index.ts:383:				const subscribe = `$$subscribe_${name}`;
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","update_slot","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);
/usr/bin/sed: can't read test/runtime/index.ts: No such file or directory
module.exports = {
	file: [
		'test/test.js'
	]
};

// add coverage options when running 'npx c8 mocha'
if (process.env.NODE_V8_COVERAGE) {
	Object.assign(module.exports, {
		fullTrace: true,
		require: [
			'source-map-support/register'
		]
	});
}
==> test/runtime/samples/instrumentation-template-destructuring/_config.js <==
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
};
==> test/runtime/samples/instrumentation-template-destructuring/main.svelte <==
<script>
	let x = 0;
</script>

<button on:click="{() => ({ x } = { x: 1 })}">foo</button>
<button on:click="{() => ([x] = [2])}">bar</button>

<p>x: {x}</p>==> test/runtime/samples/store-each-binding-destructuring/_config.js <==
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
};
==> test/runtime/samples/store-each-binding-destructuring/main.svelte <==
<script>
	import { writable } from 'svelte/store';

	const items = writable([
		 { id: 0, text: 'initial' }
	]);
</script>

{#each $items as { text }}
	<input bind:value={text}>
{/each}

<p>{$items[0].text}</p>==> test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/_config.js <==
export default {
	html: `<h1>2 2 xxx 5 6</h1>`
};
==> test/runtime/samples/reactive-assignment-in-complex-declaration-with-store/main.svelte <==
<script>
	import { writable } from 'svelte/store';

	let eid = writable(1);
	let foo;
	let u;
	let v;
	let w;
	[u, v, w] = [
		{id: eid = writable(foo = 2), name: 'xxx'},
		5,
		writable(6)
	];
</script>

<h1>{foo} {$eid} {u.name} {v} {$w}</h1>

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; sed -n 166,235p src/compiler/compile/render_dom/Renderer.ts; ls test test/runtime; sed -n 45,215p test/runtime/index.js; (npm run build 2>&1 | tail -15); git status --short",
 "timeout_s": 600
}
~~~

#### 6. bash

~~~
cd /testbed; cat test/runtime/samples/destructuring-assignment-array/*; cat test/runtime/samples/instrumentation-script-destructuring/*; cat test/js/samples/component-store-access-invalidate/expected.js; grep -rn "\$[a-z]* *[,\]}].*\] *=\|{ *\$" test/runtime/samples --include=*.svelte | grep -v "\${" | grep "=" | head -20
~~~

**Result 5**

~~~
exit code 0, 19.9s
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
			const reactive_declarations = this.component.reactive_declarations.filter(x =>
				x.assignees.has(name)
			);
			reactive_declarations.forEach(declaration => {
				declaration.dependencies.forEach(name => {
					deps.add(name);
				});
			});
		});

		// TODO ideally globals etc wouldn't be here in the first place
		const filtered = Array.from(deps).filter(n => this.context_lookup.has(n));
		if (!filtered.length) return null;

		return filtered
			.map(n => x`$$invalidate(${this.context_lookup.get(n).index}, ${n})`)
			.reduce((lhs, rhs) => x`${lhs}, ${rhs}`);
	}

	dirty(names, is_reactive_declaration = false): Expression {
		const renderer = this;

		const dirty = (is_reactive_declaration
			? x`$$self.$$.dirty`
			: x`#dirty`) as Identifier | MemberExpression;

		const get_bitmask = () => {
			const bitmask: BitMasks = [];
			names.forEach((name) => {
				const member = renderer.context_lookup.get(name);

				if (!member) return;
test:
css
custom-elements
helpers.js
hydration
js
motion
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

test/runtime:
index.js
samples
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, hydrate) {
		if (dir[0] === ".") return;

		const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);
		const solo = config.solo || /\.solo/.test(dir);

		if (hydrate && config.skip_if_hydrate) return;

		if (solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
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
						fs.readFileSync(`${cwd}/${file}`, 'utf-8').replace(/\r/g, ""),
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
							raf,
							compileOptions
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

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 60ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 14 more
created compiler.js, compiler.mjs in 2.3s

> svelte@3.26.0 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

 M package-lock.json
 M package.json

~~~

**Result 6**

~~~
exit code 0, 0.3s
export default {
	html: `
		<ul>
			<li>Gruyere</li>
			<li>Compté</li>
			<li>Beaufort</li>
			<li>Abondance</li>
		</ul>
	`,

	async test({ assert, component, target }) {
		await component.swap(0, 1);

		assert.htmlEqual(target.innerHTML, `
			<ul>
				<li>Compté</li>
				<li>Gruyere</li>
				<li>Beaufort</li>
				<li>Abondance</li>
			</ul>
		`);
	}
};<script>
	let cheese = [
		'Gruyere',
		'Compté',
		'Beaufort',
		'Abondance',
	];

	export function swap(a, b) {
		[cheese[a], cheese[b]] = [cheese[b], cheese[a]];
	}
</script>

<ul>
	{#each cheese as cheese}
		<li>{cheese}</li>
	{/each}
</ul>export default {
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
};<script>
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

<p>x: {x}</p>/* generated by Svelte vX.Y.Z */
import {
	SvelteComponent,
	append,
	component_subscribe,
	detach,
	element,
	init,
	insert,
	noop,
	safe_not_equal,
	set_data,
	text
} from "svelte/internal";

import { writable } from "svelte/store";

function create_fragment(ctx) {
	let h1;
	let t;

	return {
		c() {
			h1 = element("h1");
			t = text(/*$foo*/ ctx[0]);
		},
		m(target, anchor) {
			insert(target, h1, anchor);
			append(h1, t);
		},
		p(ctx, [dirty]) {
			if (dirty & /*$foo*/ 1) set_data(t, /*$foo*/ ctx[0]);
		},
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(h1);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let $foo;
	const foo = writable(0);
	component_subscribe($$self, foo, value => $$invalidate(0, $foo = value));
	return [$foo, foo];
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, {});
	}
}

export default Component;test/runtime/samples/transition-js-await-block/main.svelte:7:			tick: t => {
test/runtime/samples/before-render-chain/Item.svelte:7:	beforeUpdate(() => {
test/runtime/samples/transition-js-each-block-outro/main.svelte:7:			tick: t => {
test/runtime/samples/transition-js-each-else-block-intro/main.svelte:7:			tick: t => {
test/runtime/samples/await-conservative-update/main.svelte:6:	const get_promise = () => {
test/runtime/samples/await-conservative-update/main.svelte:7:		return sleep(10).then(() => {
test/runtime/samples/spread-component-side-effects/main.svelte:8:	const getProps = (foo) => {
test/runtime/samples/transition-css-duration/main.svelte:7:			css: t => {
test/runtime/samples/reactive-assignment-in-for-loop-head/main.svelte:4:	for (let bar = (foo1 = 0); bar < 5; bar += 1) {
test/runtime/samples/reactive-assignment-in-for-loop-head/main.svelte:8:		for (let bar = (foo1 = 0); bar < 5; bar += 1) {
test/runtime/samples/component-binding-blowback-f/main.svelte:4:	const obj = {
test/runtime/samples/component-binding-blowback-f/Two.svelte:7:	onMount(() => {
test/runtime/samples/component-binding-blowback-d/main.svelte:4:	const obj = {
test/runtime/samples/transition-js-if-block-intro-outro/main.svelte:7:			tick: t => {
test/runtime/samples/transition-js-if-block-intro-outro/main.svelte:16:			tick: t => {
test/runtime/samples/transition-js-nested-each/main.svelte:8:			tick: t => {
test/runtime/samples/transition-js-nested-each-keyed/main.svelte:8:			tick: t => {
test/runtime/samples/globals-shadowed-by-data/main.svelte:3:	export let Math = {
test/runtime/samples/each-block-scope-shadow-self/main.svelte:3:	export let data = {
test/runtime/samples/action-this/main.svelte:5:		const handler = () => {

~~~

**Assistant**

~~~
The bug is visible in the source: when the first target is a `$store`, the invalidations for the other targets are computed and then dropped. I'll write the tests before touching the source.
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure/main.svelte",
 "content": "<script>\n\timport { writable } from 'svelte/store';\n\n\tconst a = writable(0);\n\tconst b = writable(0);\n\tconst c = writable(0);\n\tconst d = writable({ x: 0 });\n\tlet plain = 0;\n\tlet returned;\n\n\t// top level\n\t[$a, $b, $c] = [1, 2, 3];\n\n\tfunction object() {\n\t\t({ a: $a, nested: { b: $b }, ...$c } = { a: 4, nested: { b: 5 }, z: 6 });\n\t}\n\n\tfunction swap() {\n\t\treturned = [$a, $b] = [$b, $a];\n\t}\n\n\tfunction store_first() {\n\t\t[$a, plain, $b] = [7, 8, 9];\n\t}\n\n\tfunction plain_first() {\n\t\t[plain, $a, $b] = [10, 11, 12];\n\t}\n\n\tfunction member() {\n\t\t[$d.x, $a] = [13, 14];\n\t}\n\n\tfunction defaults() {\n\t\t[$a = 15, $b = 16] = [];\n\t}\n\n\tfunction missing() {\n\t\t[$a, $b] = [];\n\t}\n\n\texport const actions = { object, swap, store_first, plain_first, member, defaults, missing };\n\texport const stores = { a, b, c, d };\n</script>\n\n<button on:click={() => ({ a: $a, b: $b } = { a: 17, b: 18 })}>template</button>\n<p>{$a} {$b} {JSON.stringify($c)} {$d.x} {plain} {JSON.stringify(returned)}</p>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/store-assignment-updates-destructure/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure/_config.js",
 "content": "import { get } from '../../../../store';\n\nexport default {\n\thtml: `\n\t\t<button>template</button>\n\t\t<p>1 2 3 0 0 undefined</p>\n\t`,\n\tskip_if_ssr: true,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst { actions, stores } = component;\n\t\tconst p = target.querySelector('p');\n\n\t\t// the stores themselves must be updated, not only the local `$` values\n\t\tconst check = (html, a, b) => {\n\t\t\tassert.htmlEqual(p.innerHTML, html);\n\t\t\tassert.equal(get(stores.a), a);\n\t\t\tassert.equal(get(stores.b), b);\n\t\t};\n\n\t\tcheck('1 2 3 0 0 undefined', 1, 2);\n\t\tassert.equal(get(stores.c), 3);\n\n\t\tawait actions.object();\n\t\tcheck('4 5 {\"z\":6} 0 0 undefined', 4, 5);\n\t\tassert.deepEqual(get(stores.c), { z: 6 });\n\n\t\tawait actions.swap();\n\t\tcheck('5 4 {\"z\":6} 0 0 [5,4]', 5, 4);\n\n\t\tawait actions.store_first();\n\t\tcheck('7 9 {\"z\":6} 0 8 [5,4]', 7, 9);\n\n\t\tawait actions.plain_first();\n\t\tcheck('11 12 {\"z\":6} 0 10 [5,4]', 11, 12);\n\n\t\tawait actions.member();\n\t\tcheck('14 12 {\"z\":6} 13 10 [5,4]', 14, 12);\n\t\tassert.deepEqual(get(stores.d), { x: 13 });\n\n\t\tawait actions.defaults();\n\t\tcheck('15 16 {\"z\":6} 13 10 [5,4]', 15, 16);\n\n\t\tawait actions.missing();\n\t\tcheck('undefined undefined {\"z\":6} 13 10 [5,4]', undefined, undefined);\n\n\t\tawait target.querySelector('button').dispatchEvent(new window.MouseEvent('click'));\n\t\tcheck('17 18 {\"z\":6} 13 10 [5,4]', 17, 18);\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/store-assignment-updates-destructure/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/main.svelte",
 "content": "<script>\n\timport { writable } from 'svelte/store';\n\n\texport let pair = [1, 2];\n\texport const a = writable(0);\n\texport const b = writable(0);\n\tconst c = writable(0);\n\tlet plain;\n\tlet store = writable(0);\n\n\t$: [$a, $b] = pair;\n\n\t// top level, mixed with a plain variable and a reassigned store\n\t[plain, $c] = [3, 4];\n\t[$c, store] = [5, writable(6)];\n</script>\n\n<p>{$a} {$b} {plain} {$c} {$store}</p>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js",
 "content": "import { get } from '../../../../store';\n\nexport default {\n\thtml: '<p>1 2 3 5 6</p>',\n\tskip_if_ssr: true,\n\n\tasync test({ assert, component, target }) {\n\t\tassert.equal(get(component.a), 1);\n\t\tassert.equal(get(component.b), 2);\n\n\t\tawait component.$set({ pair: [7, 8] });\n\n\t\tassert.htmlEqual(target.innerHTML, '<p>7 8 3 5 6</p>');\n\t\tassert.equal(get(component.a), 7);\n\t\tassert.equal(get(component.b), 8);\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; npx mocha -g \"store-assignment-updates-destructure\" 2>&1 | grep -v \"^ *at \" | head -150; grep -n \"rest\" src/runtime/internal/Component.ts",
 "timeout_s": 300
}
~~~

**Result 11**

~~~
exit code 0, 2.8s


  runtime

>> main.svelte
    1: /* main.svelte generated by Svelte v3.26.0 */
    2: "use strict";
    3:
    4: const { SvelteComponent: SvelteComponent$, append: append$, component_subscribe: component_subscribe$, detach: detach$, element: element$, init: init$, insert: insert$, listen: listen$, noop: noop$, safe_not_equal: safe_not_equal$, set_data: set_data$, set_store_value: set_store_value$, space: space$, text: text$ } = require("/testbed/internal");
    5: const { writable } = require("/testbed/store");
    6:
    7: function create_fragment(ctx) {
    8:     let button$;
    9:     let t1$;
   10:     let p$;
   11:     let t2$;
   12:     let t3$;
   13:     let t4$;
   14:     let t5$;
   15:     let t6$_value$ = JSON.stringify(/*$c*/ ctx[4]) + "";
   16:     let t6$;
   17:     let t7$;
   18:     let t8$_value$ = /*$d*/ ctx[5].x + "";
   19:     let t8$;
   20:     let t9$;
   21:     let t10$;
   22:     let t11$;
   23:     let t12$_value$ = JSON.stringify(/*returned*/ ctx[1]) + "";
   24:     let t12$;
   25:     let mounted;
   26:     let dispose;
   27:
   28:     return {
   29:         c() {
   30:             button$ = element$("button");
   31:             button$.textContent = "template";
   32:             t1$ = space$();
   33:             p$ = element$("p");
   34:             t2$ = text$(/*$a*/ ctx[2]);
   35:             t3$ = space$();
   36:             t4$ = text$(/*$b*/ ctx[3]);
   37:             t5$ = space$();
   38:             t6$ = text$(t6$_value$);
   39:             t7$ = space$();
   40:             t8$ = text$(t8$_value$);
   41:             t9$ = space$();
   42:             t10$ = text$(/*plain*/ ctx[0]);
   43:             t11$ = space$();
   44:             t12$ = text$(t12$_value$);
   45:         },
   46:         m(target, anchor) {
   47:             insert$(target, button$, anchor);
   48:             insert$(target, t1$, anchor);
   49:             insert$(target, p$, anchor);
   50:             append$(p$, t2$);
   51:             append$(p$, t3$);
   52:             append$(p$, t4$);
   53:             append$(p$, t5$);
   54:             append$(p$, t6$);
   55:             append$(p$, t7$);
   56:             append$(p$, t8$);
   57:             append$(p$, t9$);
   58:             append$(p$, t10$);
   59:             append$(p$, t11$);
   60:             append$(p$, t12$);
   61:
   62:             if (!mounted) {
   63:                 dispose = listen$(button$, "click", /*click_handler$*/ ctx[12]);
   64:                 mounted = true;
   65:             }
   66:         },
   67:         p(ctx, [dirty]) {
   68:             if (dirty & /*$a*/ 4) set_data$(t2$, /*$a*/ ctx[2]);
   69:             if (dirty & /*$b*/ 8) set_data$(t4$, /*$b*/ ctx[3]);
   70:             if (dirty & /*$c*/ 16 && t6$_value$ !== (t6$_value$ = JSON.stringify(/*$c*/ ctx[4]) + "")) set_data$(t6$, t6$_value$);
   71:             if (dirty & /*$d*/ 32 && t8$_value$ !== (t8$_value$ = /*$d*/ ctx[5].x + "")) set_data$(t8$, t8$_value$);
   72:             if (dirty & /*plain*/ 1) set_data$(t10$, /*plain*/ ctx[0]);
   73:             if (dirty & /*returned*/ 2 && t12$_value$ !== (t12$_value$ = JSON.stringify(/*returned*/ ctx[1]) + "")) set_data$(t12$, t12$_value$);
   74:         },
   75:         i: noop$,
   76:         o: noop$,
   77:         d(detaching) {
   78:             if (detaching) detach$(button$);
   79:             if (detaching) detach$(t1$);
   80:             if (detaching) detach$(p$);
   81:             mounted = false;
   82:             dispose();
   83:         }
   84:     };
   85: }
   86:
   87: function instance$($$self, $$props, $$invalidate) {
   88:     let $a;
   89:     let $b;
   90:     let $c;
   91:     let $d;
   92:     const a = writable(0);
   93:     component_subscribe$($$self, a, value => $$invalidate(2, $a = value));
   94:     const b = writable(0);
   95:     component_subscribe$($$self, b, value => $$invalidate(3, $b = value));
   96:     const c = writable(0);
   97:     component_subscribe$($$self, c, value => $$invalidate(4, $c = value));
   98:     const d = writable({ x: 0 });
   99:     component_subscribe$($$self, d, value => $$invalidate(5, $d = value));
  100:     let plain = 0;
  101:     let returned;
  102:
  103:     // top level
  104:     set_store_value$(a, [$a, $b, $c] = [1, 2, 3], $a);
  105:
  106:     function object() {
  107:         set_store_value$(a, { a: $a, nested: { b: $b }, ...$c } = { a: 4, nested: { b: 5 }, z: 6 }, $a);
  108:     }
  109:
  110:     function swap() {
  111:         $$invalidate(1, returned = set_store_value$(a, [$a, $b] = [$b, $a], $a));
  112:     }
  113:
  114:     function store_first() {
  115:         set_store_value$(a, [$a, plain, $b] = [7, 8, 9], $a);
  116:     }
  117:
  118:     function plain_first() {
  119:         $$invalidate(0, [plain, $a, $b] = [10, 11, 12], plain, a.set($a), b.set($b));
  120:     }
  121:
  122:     function member() {
  123:         set_store_value$(d, [$d.x, $a] = [13, 14], $d);
  124:     }
  125:
  126:     function defaults() {
  127:         set_store_value$(a, [$a = 15, $b = 16] = [], $a);
  128:     }
  129:
  130:     function missing() {
  131:         set_store_value$(a, [$a, $b] = [], $a);
  132:     }
  133:
  134:     const actions = {
  135:         object,
  136:         swap,
  137:         store_first,
  138:         plain_first,
  139:         member,
  140:         defaults,
  141:         missing
  142:     };
  143:
  144:     const stores = { a, b, c, d };
  145:     const click_handler$ = () => set_store_value$(a, { a: $a, b: $b } = { a: 17, b: 18 }, $a);
131:		? instance(component, prop_values, (i, ret, ...rest) => {
132:			const value = rest.length ? rest[0] : ret;

~~~

**Solver note**

~~~
The output shows that `set_store_value` never updates `b` or `c`. Since `$$invalidate` already guards against this with `rest.length`, I'll apply the same check in the helper.


~~~

#### 12. bash

~~~
cd /testbed; sed -n 40,85p src/compiler/compile/render_dom/invalidate.ts | cat -A | grep -n "M\-\|\^M" | head -3; sed -n 145,156p src/runtime/internal/utils.ts
~~~

**Result 12**

~~~
exit code 0, 0.2s
	};
}

export function null_to_empty(value) {
	return value == null ? '' : value;
}

export function set_store_value(store, ret, value = ret) {
	store.set(value);
	return ret;
}


~~~

#### 13. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "\t\t\t\t? x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name})`",
 "new": "\t\t\t\t? x`@set_store_value(${head.name.slice(1)}, ${node}, ${store_args})`"
}
~~~

**Result 13**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "\t\t\tconst pass_value = (\n\t\t\t\t!main_execution_context && \n\t\t\t\t(\n\t\t\t\t\textra_args.length > 0 ||",
 "new": "\t\t\t// `set_store_value` always needs the new value, as `node` may evaluate to\n\t\t\t// something else (`$a.b = 1`, `$a++`, `[$a, $b] = [1, 2]`), whereas\n\t\t\t// `$$invalidate` is skipped altogether in the main execution context\n\t\t\tconst pass_value = is_store_value || (\n\t\t\t\t!main_execution_context &&\n\t\t\t\t(\n\t\t\t\t\textra_args.length > 0 ||"
}
~~~

**Result 14**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "${node}, ${store_args})`",
 "new": "${node}, ${extra_args})`"
}
~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/runtime/internal/utils.ts",
 "old": "export function set_store_value(store, ret, value = ret) {\n\tstore.set(value);",
 "new": "export function set_store_value(store, ret, ...rest) {\n\t// the value may legitimately be `undefined`, so don't use a default parameter\n\tstore.set(rest.length ? rest[0] : ret);"
}
~~~

**Result 16**

~~~
Edited /testbed/src/runtime/internal/utils.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "## Unreleased\n\n",
 "new": "## Unreleased\n\n* Fix destructuring into multiple store values, and into store values whose new value is `undefined`\n"
}
~~~

**Result 17**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i error; npx mocha 2>&1 | grep -v \"^ *at \" > /tmp/o; grep -n \"passing\\|failing\\|pending\" /tmp/o; sed -n '/ failing/,$p' /tmp/o | head -60; cat test/runtime/samples/store-assignment-updates-destructure-reactive/_output/normal/main.js | sed -n '/function instance/,/^}/p'; git status --short; git diff src CHANGELOG.md",
 "timeout_s": 900
}
~~~

**Result 18**

~~~
exit code 0, 58.2s
3553:  3066 passing (45s)
3554:  23 pending
3555:  1 failing
  1 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md




function instance$($$self, $$props, $$invalidate) {
	let $a,
		$$unsubscribe_a = noop$,
		$$subscribe_a = () => ($$unsubscribe_a(), $$unsubscribe_a = subscribe$(a, $$value => $$invalidate(4, $a = $$value)), a);

	let $b,
		$$unsubscribe_b = noop$,
		$$subscribe_b = () => ($$unsubscribe_b(), $$unsubscribe_b = subscribe$(b, $$value => $$invalidate(5, $b = $$value)), b);

	let $c;

	let $store,
		$$unsubscribe_store = noop$,
		$$subscribe_store = () => ($$unsubscribe_store(), $$unsubscribe_store = subscribe$(store, $$value => $$invalidate(7, $store = $$value)), store);

	$$self.$$.on_destroy.push(() => $$unsubscribe_a());
	$$self.$$.on_destroy.push(() => $$unsubscribe_b());
	$$self.$$.on_destroy.push(() => $$unsubscribe_store());
	let { pair = [1, 2] } = $$props;
	const a = writable(0);
	$$subscribe_a();
	const b = writable(0);
	$$subscribe_b();
	const c = writable(0);
	component_subscribe$($$self, c, value => $$invalidate(6, $c = value));
	let plain;
	let store = writable(0);
	$$subscribe_store();

	// top level, mixed with a plain variable and a reassigned store
	[plain, $c] = [3, 4]

	c.set($c)
	set_store_value$(c, [$c, store] = [5, writable(6)], $c, $$subscribe_store(store));

	$$self.$$set = $$props => {
		if ("pair" in $$props) $$invalidate(9, pair = $$props.pair);
	};

	$$self.$$.update = () => {
		if ($$self.$$.dirty & /*pair*/ 512) {
			$: set_store_value$(a, [$a, $b] = pair, $a, b.set($b));
		}
	};

	return [a, b, plain, store, $a, $b, $c, $store, c, pair];
}
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/invalidate.ts
 M src/runtime/internal/utils.ts
?? test/runtime/samples/store-assignment-updates-destructure-reactive/
?? test/runtime/samples/store-assignment-updates-destructure/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 69edc48b0..d101333f8 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -2,6 +2,7 @@

 ## Unreleased

+* Fix destructuring into multiple store values, and into store values whose new value is `undefined`
 * Fix erroneous `missing-declaration` warning with `use:obj.method` ([#5451](https://github.com/sveltejs/svelte/issues/5451))

 ## 3.26.0
diff --git a/src/compiler/compile/render_dom/invalidate.ts b/src/compiler/compile/render_dom/invalidate.ts
index b045db079..ba5827226 100644
--- a/src/compiler/compile/render_dom/invalidate.ts
+++ b/src/compiler/compile/render_dom/invalidate.ts
@@ -45,8 +45,11 @@ export function invalidate(renderer: Renderer, scope: Scope, node: Node, names:
            const is_store_value = head.name[0] === '$' && head.name[1] !== '$';
            const extra_args = tail.map(variable => get_invalidated(variable)).filter(Boolean);

-			const pass_value = (
-				!main_execution_context &&
+			// `set_store_value` always needs the new value, as `node` may evaluate to
+			// something else (`$a.b = 1`, `$a++`, `[$a, $b] = [1, 2]`), whereas
+			// `$$invalidate` is skipped altogether in the main execution context
+			const pass_value = is_store_value || (
+				!main_execution_context &&
                (
                    extra_args.length > 0 ||
                    (node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||
@@ -62,7 +65,7 @@ export function invalidate(renderer: Renderer, scope: Scope, node: Node, names:
            }

            let invalidate = is_store_value
-				? x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name})`
+				? x`@set_store_value(${head.name.slice(1)}, ${node}, ${extra_args})`
                : !main_execution_context
                    ? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`
                    : extra_args.length
diff --git a/src/runtime/internal/utils.ts b/src/runtime/internal/utils.ts
index 633b6f054..6df29fa2a 100644
--- a/src/runtime/internal/utils.ts
+++ b/src/runtime/internal/utils.ts
@@ -149,8 +149,9 @@ export function null_to_empty(value) {
    return value == null ? '' : value;
 }

-export function set_store_value(store, ret, value = ret) {
-	store.set(value);
+export function set_store_value(store, ret, ...rest) {
+	// the value may legitimately be `undefined`, so don't use a default parameter
+	store.set(rest.length ? rest[0] : ret);
    return ret;
 }


~~~

**Solver note**

~~~
All tests pass except `custom-elements`, which needs a Chromium library missing from this container. The generated output also shows a top-level plain variable compiling to an array assignment that only works in statement position, so I'll check how far that goes.


~~~

#### 19. bash

~~~
cd /testbed; git stash list; cat > /tmp/p.js <<'E'
const s=require('/testbed/compiler.js');
for (const c of ['if (no) [plain, $a] = [3, 4];','const r = ([plain, $a] = [3, 4]);','returned = [plain, $a] = [3, 4];','[plain, $a] = [3, 4]; (() => {})();','[plain, w] = [3, writable(4)];','f([plain, w] = [3, writable(4)]);','[w, v] = [writable(1), writable(4)];']) {
 const src=`<script>import {writable} from 'svelte/store'; const a=writable(0); let no=false, plain, returned; let w=writable(0), v=writable(1);\n${c}\n</script>{$a}{plain}{returned}{$w}{$v}`;
 try { const o=s.compile(src).js.code; console.log('##',c,'\n'+o.slice(o.indexOf('$$subscribe_v();')+16,o.indexOf('return [plain')).trim()); let ok=true; try{new Function(o.replace(/import[^;]*;|export default[^;]*;/g,''))}catch(e){console.log('SYNTAX',e.message)} } catch(e){console.log('##',c,'ERR',e.message)}
}
E
node /tmp/p.js
~~~

**Result 19**

~~~
exit code 0, 1.3s
## if (no) [plain, $a] = [3, 4]; ERR Not implemented undefined
## const r = ([plain, $a] = [3, 4]); ERR Not implemented undefined
## returned = [plain, $a] = [3, 4]; ERR Not implemented undefined
## [plain, $a] = [3, 4]; (() => {})();
Svelte v3.26.0 */
import {
	SvelteComponent,
	component_subscribe,
	detach,
	init,
	insert,
	noop,
	safe_not_equal,
	set_data,
	text
} from "svelte/internal";

import { writable } from "svelte/store";

function create_fragment(ctx) {
	let t0;
	let t1;
	let t2;
	let t3;
	let t4;

	return {
		c() {
			t0 = text(/*$a*/ ctx[1]);
			t1 = text(/*plain*/ ctx[0]);
			t2 = text(/*returned*/ ctx[5]);
			t3 = text(/*$w*/ ctx[2]);
			t4 = text(/*$v*/ ctx[3]);
		},
		m(target, anchor) {
			insert(target, t0, anchor);
			insert(target, t1, anchor);
			insert(target, t2, anchor);
			insert(target, t3, anchor);
			insert(target, t4, anchor);
		},
		p(ctx, [dirty]) {
			if (dirty & /*$a*/ 2) set_data(t0, /*$a*/ ctx[1]);
			if (dirty & /*plain*/ 1) set_data(t1, /*plain*/ ctx[0]);
			if (dirty & /*$w*/ 4) set_data(t3, /*$w*/ ctx[2]);
			if (dirty & /*$v*/ 8) set_data(t4, /*$v*/ ctx[3]);
		},
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(t0);
			if (detaching) detach(t1);
			if (detaching) detach(t2);
			if (detaching) detach(t3);
			if (detaching) detach(t4);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let $a;
	let $w;
	let $v;
	const a = writable(0);
	component_subscribe($$self, a, value => $$invalidate(1, $a = value));
	let no = false, plain, returned;
	let w = writable(0), v = writable(1);
	component_subscribe($$self, v, value => $$invalidate(3, $v = value));
	component_subscribe($$self, w, value => $$invalidate(2, $w = value));
	[plain, $a] = [3, 4]
	a.set($a)

	(() => {

	})();
## [plain, w] = [3, writable(4)];
Svelte v3.26.0 */
import {
	SvelteComponent,
	component_subscribe,
	detach,
	init,
	insert,
	noop,
	safe_not_equal,
	set_data,
	subscribe,
	text
} from "svelte/internal";

import { writable } from "svelte/store";

function create_fragment(ctx) {
	let t0;
	let t1;
	let t2;
	let t3;
	let t4;

	return {
		c() {
			t0 = text(/*$a*/ ctx[2]);
			t1 = text(/*plain*/ ctx[0]);
			t2 = text(/*returned*/ ctx[6]);
			t3 = text(/*$w*/ ctx[3]);
			t4 = text(/*$v*/ ctx[4]);
		},
		m(target, anchor) {
			insert(target, t0, anchor);
			insert(target, t1, anchor);
			insert(target, t2, anchor);
			insert(target, t3, anchor);
			insert(target, t4, anchor);
		},
		p(ctx, [dirty]) {
			if (dirty & /*$a*/ 4) set_data(t0, /*$a*/ ctx[2]);
			if (dirty & /*plain*/ 1) set_data(t1, /*plain*/ ctx[0]);
			if (dirty & /*$w*/ 8) set_data(t3, /*$w*/ ctx[3]);
			if (dirty & /*$v*/ 16) set_data(t4, /*$v*/ ctx[4]);
		},
		i: noop,
		o: noop,
		d(detaching) {
			if (detaching) detach(t0);
			if (detaching) detach(t1);
			if (detaching) detach(t2);
			if (detaching) detach(t3);
			if (detaching) detach(t4);
		}
	};
}

function instance($$self, $$props, $$invalidate) {
	let $a;

	let $w,
		$$unsubscribe_w = noop,
		$$subscribe_w = () => ($$unsubscribe_w(), $$unsubscribe_w = subscribe(w, $$value => $$invalidate(3, $w = $$value)), w);

	let $v;
	$$self.$$.on_destroy.push(() => $$unsubscribe_w());
	const a = writable(0);
	component_subscribe($$self, a, value => $$invalidate(2, $a = value));
	let no = false, plain, returned;
	let w = writable(0), v = writable(1);
	component_subscribe($$self, v, value => $$invalidate(4, $v = value));
	$$subscribe_w();
	[plain, w] = [3, writable(4)]
	$$subscribe_w(w)
## f([plain, w] = [3, writable(4)]); ERR Not implemented undefined
## [w, v] = [writable(1), writable(4)];
$$subscribe_w();
	$$subscribe_w([w, v] = [writable(1), writable(4)], $$subscribe_v(v));
	return [w, v, $a, $w, $v, a, plain, returned];
}

class Component extends SvelteComponent {
	constructor(options) {
		super();
		init(this, options, instance, create_fragment, safe_not_equal, {});
	}
}

export default Component

~~~

**Solver note**

~~~
This bug also crashes the compiler with "Not implemented undefined" when `[plain, $a] = …` appears in an if-body, as a return value, or as an argument. I'll add those test cases first, then restructure the code.


~~~

#### 20. edit

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/main.svelte",
 "old": "\t[$c, store] = [5, writable(6)];\n</script>\n\n<p>{$a} {$b} {plain} {$c} {$store}</p>",
 "new": "\t[$c, store] = [5, writable(6)];\n\n\t// ...in places where only a single expression is allowed\n\tconst d = writable(0);\n\tconst e = writable(0);\n\tlet other;\n\tlet skipped = 0;\n\tif (!pair) [skipped, $d] = [1, 1];\n\tconst returned = [other, $e] = [9, 10];\n\t[other, store] = [11, writable(12)];\n\t(() => {})();\n</script>\n\n<p>{$a} {$b} {plain} {$c} {$store}</p>\n<p>{skipped} {$d} {$e} {other} {returned.join()}</p>"
}
~~~

**Result 20**

~~~
Edited /testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js",
 "old": "\thtml: '<p>1 2 3 5 6</p>',",
 "new": "\thtml: '<p>1 2 3 5 12</p><p>0 0 10 11 9,10</p>',"
}
~~~

**Result 21**

~~~
Edited /testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "/testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js",
 "old": "'<p>7 8 3 5 6</p>'",
 "new": "'<p>7 8 3 5 12</p><p>0 0 10 11 9,10</p>'"
}
~~~

**Result 22**

~~~
Edited /testbed/test/runtime/samples/store-assignment-updates-destructure-reactive/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
cd /testbed; npx mocha -g "store-assignment-updates-destructure" 2>&1 | grep -n "passing\|failing\|Error:\|Not impl"; cat -n src/compiler/compile/render_dom/invalidate.ts | sed -n 8,90p
~~~

**Result 23**

~~~
exit code 0, 6.0s
6:failed to generate output: Not implemented undefined
7:failed to generate output: Not implemented undefined
12:  2 passing (1s)
13:  2 failing
17:     Error: Not implemented undefined
51:     Error: skipping test, already failed
     8	export function invalidate(renderer: Renderer, scope: Scope, node: Node, names: Set<string>, main_execution_context: boolean = false) {
     9		const { component } = renderer;
    10
    11		const [head, ...tail] = Array.from(names)
    12			.filter(name => {
    13				const owner = scope.find_owner(name);
    14				return !owner || owner === component.instance_scope;
    15			})
    16			.map(name => component.var_lookup.get(name))
    17			.filter(variable =>	{
    18				return variable && (
    19					!variable.hoistable &&
    20					!variable.global &&
    21					!variable.module &&
    22					(
    23						variable.referenced ||
    24						variable.subscribable ||
    25						variable.is_reactive_dependency ||
    26						variable.export_name ||
    27						variable.name[0] === '$'
    28					)
    29				);
    30			}) as Var[];
    31
    32		function get_invalidated(variable: Var, node?: Expression) {
    33			if (main_execution_context && !variable.subscribable && variable.name[0] !== '$') {
    34				return node;
    35			}
    36			return renderer.invalidate(variable.name, undefined, main_execution_context);
    37		}
    38
    39		if (head) {
    40			component.has_reactive_assignments = true;
    41
    42			if (node.type === 'AssignmentExpression' && node.operator === '=' && nodes_match(node.left, node.right) && tail.length === 0) {
    43				return get_invalidated(head, node);
    44			} else {
    45				const is_store_value = head.name[0] === '$' && head.name[1] !== '$';
    46				const extra_args = tail.map(variable => get_invalidated(variable)).filter(Boolean);
    47
    48				// `set_store_value` always needs the new value, as `node` may evaluate to
    49				// something else (`$a.b = 1`, `$a++`, `[$a, $b] = [1, 2]`), whereas
    50				// `$$invalidate` is skipped altogether in the main execution context
    51				const pass_value = is_store_value || (
    52					!main_execution_context &&
    53					(
    54						extra_args.length > 0 ||
    55						(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||
    56						(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))
    57					)
    58				);
    59
    60				if (pass_value) {
    61					extra_args.unshift({
    62						type: 'Identifier',
    63						name: head.name
    64					});
    65				}
    66
    67				let invalidate = is_store_value
    68					? x`@set_store_value(${head.name.slice(1)}, ${node}, ${extra_args})`
    69					: !main_execution_context
    70						? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`
    71						: extra_args.length
    72							? [node, ...extra_args]
    73							: node;
    74
    75				if (head.subscribable && head.reassigned) {
    76					const subscribe = `$$subscribe_${head.name}`;
    77					invalidate = x`${subscribe}(${invalidate})`;
    78				}
    79
    80				return invalidate;
    81			}
    82		}
    83
    84		return node;
    85	}
~~~

#### 24. bash

~~~
cd /testbed; tail -c 50 src/compiler/compile/render_dom/invalidate.ts | od -c | tail -3; grep -n "reassigned\|subscribable" src/compiler/compile/Component.ts | head -20
~~~

**Result 24**

~~~
exit code 0, 0.3s
0000040   }  \n  \n  \t   r   e   t   u   r   n       n   o   d   e   ;
0000060  \n   }
0000062
204:			const subscribable_name = name.slice(1);
206:			const variable = this.var_lookup.get(subscribable_name);
209:				variable.subscribable = true;
342:					reassigned: v.reassigned || false,
473:							if (variable.writable && !(variable.referenced || variable.referenced_from_script || variable.subscribable)) {
496:						if (variable.writable && !(variable.referenced || variable.referenced_from_script || variable.subscribable)) {
649:					reassigned: true,
676:					variable.subscribable = true;
817:							variable[deep ? 'mutated' : 'reassigned'] = true;
934:									if (variable.subscribable) {
972:							if (variable.subscribable && declarator.init) {
1025:					if (v.reassigned) return false;
1028:					if (this.var_lookup.get(name).reassigned) return false;
1101:							if (variable.reassigned || variable.mutated) hoistable = false;
1160:				if (!variable.mutated || variable.subscribable) {

~~~

#### 25. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "\tconst [head, ...tail] = Array.from(names)",
 "new": "\tconst variables = Array.from(names)"
}
~~~

**Result 25**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "\tfunction get_invalidated(variable: Var, node?: Expression) {\n\t\tif (main_execution_context && !variable.subscribable && variable.name[0] !== '$') {\n\t\t\treturn node;\n\t\t}\n\t\treturn renderer.invalidate(variable.name, undefined, main_execution_context);\n\t}\n\n\tif (head) {\n\t\tcomponent.has_reactive_assignments = true;\n\n\t\tif (node.type === 'AssignmentExpression' && node.operator === '=' && nodes_match(node.left, node.right) && tail.length === 0) {\n\t\t\treturn get_invalidated(head, node);\n\t\t} else {\n\t\t\tconst is_store_value = head.name[0] === '$' && head.name[1] !== '$';\n\t\t\tconst extra_args = tail.map(variable => get_invalidated(variable)).filter(Boolean);\n\n\t\t\t// `set_store_value` always needs the new value, as `node` may evaluate to\n\t\t\t// something else (`$a.b = 1`, `$a++`, `[$a, $b] = [1, 2]`), whereas\n\t\t\t// `$$invalidate` is skipped altogether in the main execution context\n\t\t\tconst pass_value = is_store_value || (\n\t\t\t\t!main_execution_context &&\n\t\t\t\t(\n\t\t\t\t\textra_args.length > 0 ||\n\t\t\t\t\t(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||\n\t\t\t\t\t(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))\n\t\t\t\t)\n\t\t\t);\n\n\t\t\tif (pass_value) {\n\t\t\t\textra_args.unshift({\n\t\t\t\t\ttype: 'Identifier',\n\t\t\t\t\tname: head.name\n\t\t\t\t});\n\t\t\t}\n\n\t\t\tlet invalidate = is_store_value\n\t\t\t\t? x`@set_store_value(${head.name.slice(1)}, ${node}, ${extra_args})`\n\t\t\t\t: !main_execution_context\n\t\t\t\t\t? x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`\n\t\t\t\t\t: extra_args.length\n\t\t\t\t\t\t? [node, ...extra_args]\n\t\t\t\t\t\t: node;\n\n\t\t\tif (head.subscribable && head.reassigned) {\n\t\t\t\tconst subscribe = `$$subscribe_${head.name}`;\n\t\t\t\tinvalidate = x`${subscribe}(${invalidate})`;\n\t\t\t}\n\n\t\t\treturn invalidate;\n\t\t}\n\t}\n\n\treturn node;\n}",
 "new": "\tif (!variables.length) return node;\n\n\tcomponent.has_reactive_assignments = true;\n\n\tconst is_store_value = ({ name }: Var) => name[0] === '$' && name[1] !== '$';\n\tconst needs_resubscribe = (variable: Var) => variable.subscribable && variable.reassigned;\n\n\t// `$$invalidate` is skipped in the main execution context, so only\n\t// store values and reassigned stores need any instrumentation there\n\tconst [head, ...tail] = main_execution_context\n\t\t? variables.filter(variable => is_store_value(variable) || needs_resubscribe(variable))\n\t\t: variables;\n\n\tif (!head) return node;\n\n\tif (node.type === 'AssignmentExpression' && node.operator === '=' && nodes_match(node.left, node.right) && tail.length === 0) {\n\t\treturn renderer.invalidate(head.name, undefined, main_execution_context);\n\t}\n\n\tconst extra_args = tail\n\t\t.map(({ name }) => renderer.invalidate(name, undefined, main_execution_context))\n\t\t.filter(Boolean);\n\n\tif (is_store_value(head)) {\n\t\t// always pass the new value, as `node` may evaluate to something\n\t\t// else (`$a.b = 1`, `$a++`, `[$a, $b] = [1, 2]`)\n\t\treturn x`@set_store_value(${head.name.slice(1)}, ${node}, ${head.name}, ${extra_args})`;\n\t}\n\n\tif (main_execution_context) {\n\t\treturn x`${`$$subscribe_${head.name}`}(${node}, ${extra_args})`;\n\t}\n\n\tconst pass_value = (\n\t\textra_args.length > 0 ||\n\t\t(node.type === 'AssignmentExpression' && node.left.type !== 'Identifier') ||\n\t\t(node.type === 'UpdateExpression' && (!node.prefix || node.argument.type !== 'Identifier'))\n\t);\n\n\tif (pass_value) {\n\t\textra_args.unshift({\n\t\t\ttype: 'Identifier',\n\t\t\tname: head.name\n\t\t});\n\t}\n\n\tconst invalidate = x`$$invalidate(${renderer.context_lookup.get(head.name).index}, ${node}, ${extra_args})`;\n\n\treturn needs_resubscribe(head)\n\t\t? x`${`$$subscribe_${head.name}`}(${invalidate})`\n\t\t: invalidate;\n}"
}
~~~

**Result 26**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/invalidate.ts",
 "old": "import { Node, Expression } from 'estree';",
 "new": "import { Node } from 'estree';"
}
~~~

**Result 27**

~~~
Edited /testbed/src/compiler/compile/render_dom/invalidate.ts (1 replacement(s)).
~~~

#### 28. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\"; npx mocha 2>&1 | grep -v \"^ *at \" > /tmp/o; grep -n \"passing\\|failing\\|pending\" /tmp/o; sed -n '/ failing/,$p' /tmp/o | head -40; sed -n '/plain variable and/,/self.\\$\\$set/p' test/runtime/samples/store-assignment-updates-destructure-reactive/_output/normal/main.js; sed -n '/function instance/,/const actions/p' test/runtime/samples/store-assignment-updates-destructure/_output/normal/main.js; node /tmp/p.js | grep \"##\\|SYNTAX\\|subscribe_.(\\[\"; npx eslint src/compiler/compile/render_dom/invalidate.ts src/runtime/internal/utils.ts --ext .ts 2>&1 | tail -15; git status --short",
 "timeout_s": 900
}
~~~

**Result 28**

~~~
exit code 0, 71.5s
3553:  3066 passing (42s)
3554:  23 pending
3555:  1 failing
  1 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch the browser process!
/testbed/node_modules/puppeteer/.local-chromium/linux-722234/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory


TROUBLESHOOTING: https://github.com/puppeteer/puppeteer/blob/master/docs/troubleshooting.md




	// top level, mixed with a plain variable and a reassigned store
	set_store_value$(c, [plain, $c] = [3, 4], $c);

	set_store_value$(c, [$c, store] = [5, writable(6)], $c, $$subscribe_store(store));

	// ...in places where only a single expression is allowed
	const d = writable(0);

	component_subscribe$($$self, d, value => $$invalidate(9, $d = value));
	const e = writable(0);
	component_subscribe$($$self, e, value => $$invalidate(10, $e = value));
	let other;
	let skipped = 0;
	if (!pair) set_store_value$(d, [skipped, $d] = [1, 1], $d);
	const returned = set_store_value$(e, [other, $e] = [9, 10], $e);
	$$subscribe_store([other, store] = [11, writable(12)]);

	(() => {

	})();

	$$self.$$set = $$props => {
function instance$($$self, $$props, $$invalidate) {
	let $a;
	let $b;
	let $c;
	let $d;
	const a = writable(0);
	component_subscribe$($$self, a, value => $$invalidate(2, $a = value));
	const b = writable(0);
	component_subscribe$($$self, b, value => $$invalidate(3, $b = value));
	const c = writable(0);
	component_subscribe$($$self, c, value => $$invalidate(4, $c = value));
	const d = writable({ x: 0 });
	component_subscribe$($$self, d, value => $$invalidate(5, $d = value));
	let plain = 0;
	let returned;

	// top level
	set_store_value$(a, [$a, $b, $c] = [1, 2, 3], $a, b.set($b), c.set($c));

	function object() {
		set_store_value$(a, { a: $a, nested: { b: $b }, ...$c } = { a: 4, nested: { b: 5 }, z: 6 }, $a, b.set($b), c.set($c));
	}

	function swap() {
		$$invalidate(1, returned = set_store_value$(a, [$a, $b] = [$b, $a], $a, b.set($b)));
	}

	function store_first() {
		set_store_value$(a, [$a, plain, $b] = [7, 8, 9], $a, $$invalidate(0, plain), b.set($b));
	}

	function plain_first() {
		$$invalidate(0, [plain, $a, $b] = [10, 11, 12], plain, a.set($a), b.set($b));
	}

	function member() {
		set_store_value$(d, [$d.x, $a] = [13, 14], $d, a.set($a));
	}

	function defaults() {
		set_store_value$(a, [$a = 15, $b = 16] = [], $a, b.set($b));
	}

	function missing() {
		set_store_value$(a, [$a, $b] = [], $a, b.set($b));
	}

	const actions = {
## if (no) [plain, $a] = [3, 4];
## const r = ([plain, $a] = [3, 4]);
## returned = [plain, $a] = [3, 4];
## [plain, $a] = [3, 4]; (() => {})();
## [plain, w] = [3, writable(4)];
	$$subscribe_w([plain, w] = [3, writable(4)]);
## f([plain, w] = [3, writable(4)]);
	f($$subscribe_w([plain, w] = [3, writable(4)]));
## [w, v] = [writable(1), writable(4)];
	$$subscribe_w([w, v] = [writable(1), writable(4)], $$subscribe_v(v));
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/invalidate.ts
 M src/runtime/internal/utils.ts
?? test/runtime/samples/store-assignment-updates-destructure-reactive/
?? test/runtime/samples/store-assignment-updates-destructure/

~~~

**Assistant**

~~~
Destructuring into several stores now updates every store, whatever the order or nesting. The full test suite passes except for the `custom-elements` tests: they launch Chromium, which can't start in this container because `libXss.so.1` is missing.

**Cause:** when the first destructured target was a `$store` value, the compiler worked out the updates for the other targets and then dropped them. So `[$a, $b] = [1, 2]` only updated `a`. This came in with the 3.26.0 change to store property assignment (#5416).

**Fixes**
- **Compiler (`src/compiler/compile/render_dom/invalidate.ts`):** the other targets' updates are now included, giving `set_store_value(a, [$a, $b] = …, $a, b.set($b))`.
- **Top-level code with a plain variable first:** `returned = [plain, $a] = …` and `if (x) [plain, $a] = …` crashed the compiler with "Not implemented". They now compile and run correctly.
- **Missing values (`src/runtime/internal/utils.ts`):** with `[$a] = []`, the store was given the whole right-hand side. It now gets `undefined`. Components already compiled with older versions still work with the new helper.

I also added a changelog entry; it has no issue number because the report didn't include one.

**Tests:** I couldn't open the REPL link, so the tests are based on the issue's description. There are two new runtime samples, `store-assignment-updates-destructure` and `store-assignment-updates-destructure-reactive`. They cover:
- object, array, nested and rest patterns
- swaps, default values and missing values
- property targets such as `$d.x`
- stores mixed with plain variables and reassigned stores
- template handlers, `$:` statements and top-level code

`package.json` and `package-lock.json` were already modified when I started, and I left them alone.
~~~

Session completed.
