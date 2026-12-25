# sveltejs__svelte-3949

Local evaluation result: resolved.

Submitted patch SHA-256: `b22fa259c8cfd72ea42496be74395d54205b6559555dc606bbdd310d084d1cc8`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; grep -n '"scripts"' -A25 package.json; head -20 CHANGELOG.md; grep -rn "add_resize_listener\|createElement('object')\|element('object')" src test --include=* | head -40; grep -n "add_resize_listener" -B3 -A40 src/runtime/internal/dom.ts
~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -S'add_resize_listener' -- src test | cat; git log --oneline -S"<object" -- src test | cat; grep -rln "offsetWidth\|offsetHeight\|clientWidth\|clientHeight\|<object" test src | head -40
~~~

**Result 1**

~~~
exit code 0, 0.8s
39bbac43 neater test output
a7c0fc8c update svelte-repl
6dad6ea7 Merge pull request #3942 from sveltejs/gh-3939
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
# Svelte changelog

## 3.14.1

* Deconflict block method names with other variables ([#3900](https://github.com/sveltejs/svelte/issues/3900))
* Fix entity encoding issue in text nodes with constant expressions ([#3911](https://github.com/sveltejs/svelte/issues/3911))
* Make code for unknown prop warnings compatible with older js engines ([#3914](https://github.com/sveltejs/svelte/issues/3914))

## 3.14.0

* Add `loopGuardTimeout` option that augments `for`/`while` loops to prevent infinite loops, primarily for use in the REPL ([#3887](https://github.com/sveltejs/svelte/pull/3887))
* Keep component bindings in sync when changed in reactive statements ([#3382](https://github.com/sveltejs/svelte/issues/3382))
* Update attributes before bindings ([#3857](https://github.com/sveltejs/svelte/issues/3857))
* Prevent variable naming conflict ([#3899](https://github.com/sveltejs/svelte/issues/3899))


## 3.13.0

* New structured code generation, which eliminates a number of edge cases and obscure bugs ([#3539](https://github.com/sveltejs/svelte/pull/3539))

src/runtime/internal/dom.ts:233:export function add_resize_listener(element, fn) {
src/runtime/internal/dom.ts:238:	const object = document.createElement('object');
src/compiler/compile/render_dom/wrappers/Element/index.ts:551:						b`${resize_listener} = @add_resize_listener(${this.var}, ${callee}.bind(${this.var}));`
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteElement","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_function","is_promise","listen","listen_dev","loop","loop_guard","measure","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","validate_component","validate_store","xlink_attr"]);
test/js/samples/bind-width-height/expected.js:5:	add_resize_listener,
test/js/samples/bind-width-height/expected.js:26:			div_resize_listener = add_resize_listener(div, ctx.div_elementresize_handler.bind(div));
test/js/samples/video-bindings/expected.js:5:	add_resize_listener,
test/js/samples/video-bindings/expected.js:48:			video_resize_listener = add_resize_listener(video, ctx.video_elementresize_handler.bind(video));
230-	return [].map.call(select.querySelectorAll(':checked'), option => option.__value);
231-}
232-
233:export function add_resize_listener(element, fn) {
234-	if (getComputedStyle(element).position === 'static') {
235-		element.style.position = 'relative';
236-	}
237-
238-	const object = document.createElement('object');
239-	object.setAttribute('style', 'display: block; position: absolute; top: 0; left: 0; height: 100%; width: 100%; overflow: hidden; pointer-events: none; z-index: -1;');
240-	object.type = 'text/html';
241-	object.tabIndex = -1;
242-
243-	let win;
244-
245-	object.onload = () => {
246-		win = object.contentDocument.defaultView;
247-		win.addEventListener('resize', fn);
248-	};
249-
250-	if (/Trident/.test(navigator.userAgent)) {
251-		element.appendChild(object);
252-		object.data = 'about:blank';
253-	} else {
254-		object.data = 'about:blank';
255-		element.appendChild(object);
256-	}
257-
258-	return {
259-		cancel: () => {
260-			win && win.removeEventListener && win.removeEventListener('resize', fn);
261-			element.removeChild(object);
262-		}
263-	};
264-}
265-
266-export function toggle_class(element, name, toggle) {
267-	element.classList[toggle ? 'add' : 'remove'](name);
268-}
269-
270-export function custom_event<T=any>(type: string, detail?: T) {
271-	const e: CustomEvent<T> = document.createEvent('CustomEvent');
272-	e.initCustomEvent(type, false, false, detail);
273-	return e;

~~~

**Result 2**

~~~
exit code 0, 1.7s
51c1adec Test whether dimension bindings still work for video elements
76b02623 update gitignore
5161dfb9 update folder structure - #2790
21d56c9e Tidy up (#2252)
073cbc04 update some tests
test/runtime/samples/component-slot-binding-dimensions-destroys-cleanly/Nested.svelte
test/js/samples/bind-width-height/input.svelte
test/js/samples/bind-width-height/expected.js
test/js/samples/video-bindings/input.svelte
test/js/samples/video-bindings/expected.js
test/server-side-rendering/samples/bindings-readonly/main.svelte
test/validator/samples/a11y-alt-text/input.svelte
test/validator/samples/a11y-alt-text/warnings.json
test/validator/samples/binding-dimensions-void/input.svelte
test/validator/samples/binding-dimensions-void/errors.json
test/validator/samples/binding-dimensions-svg-child/input.svelte
test/validator/samples/binding-dimensions-svg-child/errors.json
test/validator/samples/binding-dimensions-svg/input.svelte
test/validator/samples/binding-dimensions-svg/errors.json
src/runtime/animate/index.ts
src/compiler/compile/nodes/Element.ts

~~~

#### 3. bash

~~~
cd /testbed; cd test/runtime/samples; for f in component-slot-binding-dimensions-destroys-cleanly/*; do echo "== $f"; cat $f; done; ls | grep -i "^binding-\(w\|this\|c\)"; cd /testbed; cat mocha.opts; grep -n "getComputedStyle\|navigator\|contentDocument" -r test/runtime/index.js test/helpers.js; git log --oneline -3 -- test/runtime/samples/component-slot-binding-dimensions-destroys-cleanly; grep -rn "resize\|offsetWidth" site/content/docs | head; sed -n 535,575p src/compiler/compile/render_dom/wrappers/Element/index.ts; ls internal/ ; git check-ignore internal
~~~

**Result 3**

~~~
exit code 0, 0.8s
== component-slot-binding-dimensions-destroys-cleanly/Nested.svelte
<script>
	let clientHeight;
</script>

<p bind:clientHeight>
	<slot/>
</p>
== component-slot-binding-dimensions-destroys-cleanly/_config.js
export default {
};
== component-slot-binding-dimensions-destroys-cleanly/main.svelte
<script>
	import Nested from './Nested.svelte';
</script>

<Nested>
	Hello
</Nested>
binding-circular
binding-contenteditable-html
binding-contenteditable-html-initial
binding-contenteditable-text
binding-contenteditable-text-initial
binding-this
binding-this-and-value
binding-this-component-computed-key
binding-this-component-each-block
binding-this-component-each-block-value
binding-this-component-reactive
binding-this-each-block-property
binding-this-each-block-property-component
binding-this-element-reactive
binding-this-element-reactive-b
binding-this-no-innerhtml
binding-this-store
binding-this-unset
binding-this-with-context
test/test.jstest/helpers.js:52:global.navigator = window.navigator;
test/helpers.js:53:global.getComputedStyle = window.getComputedStyle;
a3ab409b update #1844 test for v3
a9ea4ce0 Failing test for #1844
site/content/docs/02-template-syntax.md:597:Block-level elements have 4 readonly bindings, measured using a technique similar to [this one](http://www.backalleycoder.com/2013/03/18/cross-browser-event-based-element-resize-detection/):
site/content/docs/02-template-syntax.md:601:* `offsetWidth`
site/content/docs/02-template-syntax.md:606:	bind:offsetWidth={width}
				function ${handler}(${arg}) {
					${group.bindings.map(b => b.handler.mutation)}
					${Array.from(dependencies)
						.filter(dep => dep[0] !== '$')
						.filter(dep => !contextual_dependencies.has(dep))
						.map(dep => b`${this.renderer.component.invalidate(dep)};`)}
				}
			`);

			group.events.forEach(name => {
				if (name === 'elementresize') {
					// special case
					const resize_listener = block.get_unique_name(`${this.var.name}_resize_listener`);
					block.add_variable(resize_listener);

					block.chunks.mount.push(
						b`${resize_listener} = @add_resize_listener(${this.var}, ${callee}.bind(${this.var}));`
					);

					block.chunks.destroy.push(
						b`${resize_listener}.cancel();`
					);
				} else {
					block.event_listeners.push(
						x`@listen(${this.var}, "${name}", ${callee})`
					);
				}
			});

			const some_initial_state_is_undefined = group.bindings
				.map(binding => x`${binding.snippet} === void 0`)
				.reduce((lhs, rhs) => x`${lhs} || ${rhs}`);

			const should_initialise = (
				this.node.name === 'select' ||
				group.bindings.find(binding => {
					return (
						binding.node.name === 'indeterminate' ||
						binding.node.name === 'textContent' ||
						binding.node.name === 'innerHTML' ||
						binding.is_readonly_media_attribute()
index.d.ts
index.js
index.mjs
package.json
internal

~~~

#### 4. create

~~~
{
 "path": "test/runtime/samples/binding-dimensions-a11y/main.svelte",
 "content": "<script>\n\tlet a, b, c, d;\n</script>\n\n<div bind:offsetWidth={a}>offsetWidth</div>\n<div bind:offsetHeight={b}>offsetHeight</div>\n<div bind:clientWidth={c}>clientWidth</div>\n<div bind:clientHeight={d}>clientHeight</div>\n<object title=\"user content\">not a resize listener</object>\n"
}
~~~

**Result 4**

~~~
Created test/runtime/samples/binding-dimensions-a11y/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "test/runtime/samples/binding-dimensions-a11y/_config.js",
 "content": "export default {\n\ttest({ assert, target }) {\n\t\tconst objects = target.querySelectorAll('div > object');\n\t\tassert.equal(objects.length, 4);\n\n\t\tobjects.forEach(object => {\n\t\t\tassert.equal(object.getAttribute('role'), 'none');\n\t\t\tassert.equal(object.getAttribute('aria-hidden'), 'true');\n\t\t\tassert.equal(object.getAttribute('tabindex'), '-1');\n\t\t});\n\n\t\t// an <object> written by the user is left alone\n\t\tconst user_object = target.querySelector('[title]');\n\t\tassert.equal(user_object.hasAttribute('role'), false);\n\t\tassert.equal(user_object.hasAttribute('aria-hidden'), false);\n\t}\n};\n"
}
~~~

**Result 5**

~~~
Created test/runtime/samples/binding-dimensions-a11y/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"binding-dimensions-a11y\" 2>&1 | tail -40",
 "timeout_s": 300
}
~~~

**Result 6**

~~~
exit code 0, 4.1s
  111:     };
  112: }
  113:
  114: class Main$ extends SvelteComponent$ {
  115:     constructor(options) {
  116:         super();
  117:         init$(this, options, instance$, create_fragment, safe_not_equal$, {});
  118:     }
  119: }
  120:
  121: exports.default = Main$;
<< main.svelte
    1) binding-dimensions-a11y
    2) binding-dimensions-a11y (with hydration)

  ssr
    ✓ binding-dimensions-a11y


  1 passing (427ms)
  2 failing

  1) runtime
       binding-dimensions-a11y :
     AssertionError [ERR_ASSERTION]: null == 'none'
      at /testbed/test/runtime/samples/binding-dimensions-a11y/_config.js:7:11
      at Proxy.forEach (<anonymous>)
      at Object.test (test/runtime/samples/binding-dimensions-a11y/_config.js:6:11)
      at /testbed/test/runtime/index.js:164:37

  cmd-click: test/runtime/samples/binding-dimensions-a11y/main.svelte

  2) runtime
       binding-dimensions-a11y (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
Fails for the issue's reason. Now the fix.
~~~

#### 7. edit

~~~
{
 "path": "src/runtime/internal/dom.ts",
 "old": "\tobject.type = 'text/html';\n\tobject.tabIndex = -1;\n",
 "new": "\t// this element only exists to measure its parent, so hide it from assistive technology.\n\t// `role=\"none\"` alone is not enough, as browsers ignore it on focusable elements\n\tobject.setAttribute('role', 'none');\n\tobject.setAttribute('aria-hidden', 'true');\n\tobject.type = 'text/html';\n\tobject.tabIndex = -1;\n"
}
~~~

**Result 7**

~~~
Edited src/runtime/internal/dom.ts (1 replacement(s)).
~~~

#### 8. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "# Svelte changelog\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* Hide the `<object>` elements added by dimension bindings (e.g. `bind:offsetWidth`) from assistive technology\n"
}
~~~

**Result 8**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts > /tmp/o 2>&1; grep -n \"passing\\|failing\\|pending\" -A40 /tmp/o | head -80; grep \"binding-dimensions-a11y\" /tmp/o; git status --short",
 "timeout_s": 900
}
~~~

**Result 9**

~~~
exit code 0, 64.0s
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
created compiler.js in 2.2s

> svelte@3.14.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

2674:  2569 passing (37s)
2675:  23 pending
2676:  2 failing
2677-
2678-  1) custom-elements
2679-       "before all" hook for "custom-method":
2680-     Error: Failed to launch chrome!
2681-/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
2682-
2683-
2684-TROUBLESHOOTING: https://github.com/GoogleChrome/puppeteer/blob/master/docs/troubleshooting.md
2685-
2686-      at onClose (node_modules/puppeteer/lib/Launcher.js:349:14)
2687-      at Interface.<anonymous> (node_modules/puppeteer/lib/Launcher.js:338:50)
2688-      at Interface.emit (node:events:525:35)
2689-      at Interface.close (node:readline:590:8)
2690-      at Socket.onend (node:readline:280:10)
2691-      at Socket.emit (node:events:525:35)
2692-      at endReadableNT (node:internal/streams/readable:1358:12)
2693-      at processTicksAndRejections (node:internal/process/task_queues:83:21)
2694-
2695-  2) custom-elements
2696-       "after all" hook for "props":
2697-     TypeError: Cannot read properties of undefined (reading 'close')
2698-      at Context.<anonymous> (test/custom-elements/index.js:53:17)
2699-      at processImmediate (node:internal/timers:466:21)
2700-
2701-
2702-
    ✓ binding-dimensions-a11y  (77ms)
    ✓ binding-dimensions-a11y (with hydration) (53ms)
    ✓ binding-dimensions-a11y
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/runtime/internal/dom.ts
?? test/runtime/samples/binding-dimensions-a11y/

~~~

**Assistant**

~~~
The `<object>` that Svelte adds for `bind:offsetWidth` is now hidden from screen readers, which should clear the failure in the issue. I couldn't run the reporter's accessibility checker here.

**Fix:** in `src/runtime/internal/dom.ts`, `add_resize_listener` now sets two attributes on the element:
- **`role="none"`** is what the issue asks for.
- **`aria-hidden="true"`** is there because browsers can ignore `role="none"` on focusable elements, and this one has `tabindex="-1"`. It also hides the blank document inside the `<object>`.

`offsetHeight`, `clientWidth` and `clientHeight` use the same function, so they are fixed too. `<object>` elements you write yourself are not changed. I also added a changelog entry under "Unreleased".

**Tests:** I added a runtime sample, `binding-dimensions-a11y`, covering all four bindings and a user-written `<object>`. It failed before the fix and passes after a rebuild, including with hydration.

In the full run, 2569 tests pass. The only two failures are in the `custom-elements` suite, which didn't run because Chrome can't start in this container (`libXss.so.1` is missing).
~~~

Session completed.
