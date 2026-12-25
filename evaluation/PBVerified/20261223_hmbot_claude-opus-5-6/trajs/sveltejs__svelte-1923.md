# sveltejs__svelte-1923

Local evaluation result: resolved.

Submitted patch SHA-256: `acace733e1c0c37b32eb1d600e75c1e97c28837804b6e932f0748dc08f5f6aeb`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -3; git status --short | head; cat package.json | head -60; grep -rn "_handler\|event_handler" src/compiler --include=*.ts; ls test; ls test/runtime/samples | grep -i "binding\|deconflict"
~~~

**Result 1**

~~~
exit code 0, 0.4s
ff2a21e6 Merge branch 'master' into embedded-repl-hide-compiler-options
519d91a8 fix REPL tab key behaviour
bd5ac197 use Emotion instead of Aphrodite
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.0.0-alpha12",
  "description": "The magical disappearing UI framework",
  "module": "index.mjs",
  "main": "index.js",
  "bin": {
    "svelte": "svelte"
  },
  "files": [
    "cli",
    "compiler.js",
    "register.js",
    "index.*",
    "internal.*",
    "store.*",
    "transition.*",
    "easing.*",
    "svelte",
    "README.md"
  ],
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "echo noop",
    "build": "rollup -c",
    "prepare": "npm run build",
    "dev": "rollup -c -w",
    "pretest": "npm run build",
    "posttest": "agadoo src/internal/index.js",
    "prepublishOnly": "npm run lint && npm test",
    "prettier": "prettier --write \"src/**/*.ts\""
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
    "@types/mocha": "^5.2.0",
    "@types/node": "^10.5.5",
    "acorn": "^5.4.1",
    "acorn-dynamic-import": "^3.0.0",
    "agadoo": "^1.0.1",
    "codecov": "^3.0.0",
/usr/bin/grep: src/compiler: No such file or directory
cli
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
binding-audio-currenttime-duration-volume
binding-indirect
binding-indirect-computed
binding-input-checkbox
binding-input-checkbox-deep-contextual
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
binding-input-text-deconflicted
binding-input-text-deep
binding-input-text-deep-computed
binding-input-text-deep-computed-dynamic
binding-input-text-deep-contextual
binding-input-text-deep-contextual-computed-dynamic
binding-input-with-event
binding-select
binding-select-implicit-option-value
binding-select-in-each-block
binding-select-in-yield
binding-select-initial-value
binding-select-initial-value-undefined
binding-select-late
binding-select-multiple
binding-select-optgroup
binding-textarea
binding-this
binding-this-and-value
binding-this-component-reactive
binding-this-element-reactive
binding-this-no-innerhtml
binding-this-unset
bindings-before-onmount
bindings-coalesced
component-binding
component-binding-blowback
component-binding-blowback-b
component-binding-blowback-c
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
component-binding-parent-supercedes-child
component-binding-self-destroying
component-name-deconflicted
deconflict-builtins
deconflict-component-refs
deconflict-contexts
deconflict-elements-indexes
deconflict-non-helpers
deconflict-self
deconflict-template-1
deconflict-template-2
deconflict-vars
dev-warning-missing-data-binding
dev-warning-readonly-window-binding
dynamic-component-bindings
dynamic-component-bindings-recreated
dynamic-component-bindings-recreated-b
each-block-deconflict-name-context
each-block-destructured-object-binding
event-handler-each-deconflicted
flush-before-bindings
globals-not-overwritten-by-bindings
names-deconflicted
names-deconflicted-nested
reactive-values-deconflicted
state-deconflicted
window-binding-resize

~~~

#### 2. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/wrappers/Element/index.ts src/compiler/compile/render_dom/Block.ts src/compiler/compile/render_dom/Renderer.ts
~~~

**Result 2**

~~~
exit code 1, 0.1s
/usr/bin/cat: src/compiler/compile/render_dom/wrappers/Element/index.ts: No such file or directory
/usr/bin/cat: src/compiler/compile/render_dom/Block.ts: No such file or directory
/usr/bin/cat: src/compiler/compile/render_dom/Renderer.ts: No such file or directory

~~~

#### 3. bash

~~~
cd /testbed; cat src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts src/compiler/compile/render_dom/wrappers/Window.ts; cat src/compiler/compile/render_dom/wrappers/shared/bind_this.ts; grep -n "get_unique_name" -A25 src/compiler/compile/Component.ts
~~~

**Result 3**

~~~
exit code 2, 0.2s
/usr/bin/cat: src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts: No such file or directory
/usr/bin/cat: src/compiler/compile/render_dom/wrappers/Window.ts: No such file or directory
/usr/bin/cat: src/compiler/compile/render_dom/wrappers/shared/bind_this.ts: No such file or directory
/usr/bin/grep: src/compiler/compile/Component.ts: No such file or directory

~~~

#### 4. bash

~~~
cd /testbed; ls src src/compile src/compile/render-dom src/compile/render-dom/wrappers src/compile/render-dom/wrappers/*/; grep -rnE "_handler|getUniqueName|getName\(|_binding|partly_hoisted|_value\b" src/compile --include=*.ts; cat mocha.opts
~~~

**Result 4**

~~~
exit code 0, 0.2s
src:
Stats.ts
cli
compile
config.ts
index.ts
interfaces.ts
internal
parse
preprocess
utils

src/compile:
Component.ts
css
index.ts
nodes
render-dom
render-ssr
wrapModule.ts

src/compile/render-dom:
Block.ts
Renderer.ts
index.ts
wrappers

src/compile/render-dom/wrappers:
AwaitBlock.ts
DebugTag.ts
Document.ts
EachBlock.ts
Element
Fragment.ts
Head.ts
IfBlock.ts
InlineComponent
MustacheTag.ts
RawMustacheTag.ts
Slot.ts
Text.ts
Title.ts
Window.ts
shared

src/compile/render-dom/wrappers/Element/:
Attribute.ts
Binding.ts
StyleAttribute.ts
index.ts

src/compile/render-dom/wrappers/InlineComponent/:
index.ts

src/compile/render-dom/wrappers/shared/:
Tag.ts
Wrapper.ts
addActions.ts
addEventHandlers.ts
src/compile/render-ssr/Renderer.ts:42:	has_bindings = false;
src/compile/render-ssr/handlers/InlineComponent.ts:47:		renderer.has_bindings = true;
src/compile/render-ssr/handlers/AwaitBlock.ts:6:	renderer.append('${(function(__value) { if(@isPromise(__value)) return `');
src/compile/render-ssr/handlers/AwaitBlock.ts:15:	renderer.append(`\`;}(__value);}(${snippet})) }`);
src/compile/render-ssr/index.ts:41:		const assignment = `const ${name} = @get_store_value(${name.slice(1)});`;
src/compile/render-ssr/index.ts:49:	const parent_bindings = component.javascript
src/compile/render-ssr/index.ts:55:	const main = renderer.has_bindings
src/compile/render-ssr/index.ts:81:		parent_bindings.join('\n'),
src/compile/render-dom/Renderer.ts:33:		this.fileVar = options.dev && this.component.getUniqueName('file');
src/compile/render-dom/Block.ts:62:	getUniqueName: (name: string) => string;
src/compile/render-dom/Block.ts:104:		this.getUniqueName = this.renderer.component.getUniqueNameMaker();
src/compile/render-dom/Block.ts:108:			.set('component', this.getUniqueName('component'))
src/compile/render-dom/Block.ts:109:			.set('ctx', this.getUniqueName('ctx'));
src/compile/render-dom/Block.ts:110:		if (this.key) this.aliases.set('key', this.getUniqueName('key'));
src/compile/render-dom/Block.ts:145:				wrapper.var = this.getUniqueName(wrapper.var + i);
src/compile/render-dom/Block.ts:147:				wrapper.var = this.getUniqueName(wrapper.var);
src/compile/render-dom/Block.ts:210:			this.aliases.set(name, this.getUniqueName(name));
src/compile/render-dom/Block.ts:409:		const localKey = this.key && this.getUniqueName('key');
src/compile/render-dom/index.ts:266:		component.partly_hoisted.length > 0 ||
src/compile/render-dom/index.ts:300:				${component.partly_hoisted.length > 0 && component.partly_hoisted.join('\n\n')}
src/compile/render-dom/wrappers/Slot.ts:47:		const content_name = block.getUniqueName(`slot_content_${sanitize(slotName)}`);
src/compile/render-dom/wrappers/Slot.ts:56:			? block.getUniqueName(`${content_name}_before`)
src/compile/render-dom/wrappers/Slot.ts:60:			? block.getUniqueName(`${content_name}_after`)
src/compile/render-dom/wrappers/EachBlock.ts:31:			name: this.renderer.component.getUniqueName(`create_else_block`)
src/compile/render-dom/wrappers/EachBlock.ts:59:		each_block_value: string;
src/compile/render-dom/wrappers/EachBlock.ts:88:			name: renderer.component.getUniqueName('create_each_block'),
src/compile/render-dom/wrappers/EachBlock.ts:98:		this.indexName = this.node.index || renderer.component.getUniqueName(`${this.node.context}_index`);
src/compile/render-dom/wrappers/EachBlock.ts:105:				object: this.vars.each_block_value,
src/compile/render-dom/wrappers/EachBlock.ts:107:				snippet: `${this.vars.each_block_value}[${this.indexName}]${prop.tail}`
src/compile/render-dom/wrappers/EachBlock.ts:112:			this.block.getUniqueName(this.node.index); // this prevents name collisions (#1254)
src/compile/render-dom/wrappers/EachBlock.ts:163:				? block.getUniqueName(`${this.var}_anchor`)
src/compile/render-dom/wrappers/EachBlock.ts:166:			each_block_value: renderer.component.getUniqueName(`${this.var}_value`),
src/compile/render-dom/wrappers/EachBlock.ts:167:			get_each_context: renderer.component.getUniqueName(`get_${this.var}_context`),
src/compile/render-dom/wrappers/EachBlock.ts:168:			iterations: block.getUniqueName(`${this.var}_blocks`),
src/compile/render-dom/wrappers/EachBlock.ts:177:		if (this.hasBinding) this.contextProps.push(`child_ctx.${this.vars.each_block_value} = list;`);
src/compile/render-dom/wrappers/EachBlock.ts:182:		block.builders.init.addLine(`var ${this.vars.each_block_value} = ${snippet};`);
src/compile/render-dom/wrappers/EachBlock.ts:208:			const each_block_else = component.getUniqueName(`${this.var}_else`);
src/compile/render-dom/wrappers/EachBlock.ts:215:				if (!${this.vars.each_block_value}.${length}) {
src/compile/render-dom/wrappers/EachBlock.ts:231:					if (!${this.vars.each_block_value}.${length} && ${each_block_else}) {
src/compile/render-dom/wrappers/EachBlock.ts:233:					} else if (!${this.vars.each_block_value}.${length}) {
src/compile/render-dom/wrappers/EachBlock.ts:244:					if (${this.vars.each_block_value}.${length}) {
src/compile/render-dom/wrappers/EachBlock.ts:282:		const get_key = block.getUniqueName('get_key');
src/compile/render-dom/wrappers/EachBlock.ts:283:		const blocks = block.getUniqueName(`${this.var}_blocks`);
src/compile/render-dom/wrappers/EachBlock.ts:284:		const lookup = block.getUniqueName(`${this.var}_lookup`);
src/compile/render-dom/wrappers/EachBlock.ts:292:			this.block.first = this.block.getUniqueName('first');
src/compile/render-dom/wrappers/EachBlock.ts:304:			for (var #i = 0; #i < ${this.vars.each_block_value}.${length}; #i += 1) {
src/compile/render-dom/wrappers/EachBlock.ts:305:				let child_ctx = ${this.vars.get_each_context}(ctx, ${this.vars.each_block_value}, #i);
src/compile/render-dom/wrappers/EachBlock.ts:331:		const rects = block.getUniqueName('rects');
src/compile/render-dom/wrappers/EachBlock.ts:339:			const ${this.vars.each_block_value} = ${snippet};
src/compile/render-dom/wrappers/EachBlock.ts:343:			${blocks} = @updateKeyedEach(${blocks}, #component, changed, ${get_key}, ${dynamic ? '1' : '0'}, ctx, ${this.vars.each_block_value
...[2436 characters omitted]...
:		const if_blocks = block.getUniqueName(`if_blocks`);
src/compile/render-dom/wrappers/Title.ts:59:			const last = this.node.shouldCache && block.getUniqueName(
src/compile/render-dom/wrappers/Title.ts:60:				`title_value`
src/compile/render-dom/wrappers/InlineComponent/index.ts:101:		const name_changes = block.getUniqueName(`${name}_changes`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:115:				props = block.getUniqueName(`${name}_props`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:134:				const levels = block.getUniqueName(`${this.var}_spread_levels`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:199:		const munged_bindings = this.node.bindings.map(binding => {
src/compile/render-dom/wrappers/InlineComponent/index.ts:203:				const fn = component.getUniqueName(`${this.var}_binding`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:223:				component.partly_hoisted.push(deindent`
src/compile/render-dom/wrappers/InlineComponent/index.ts:231:				return `@add_binding_callback(() => ctx.${fn}(${this.var}));`;
src/compile/render-dom/wrappers/InlineComponent/index.ts:234:			const name = component.getUniqueName(`${this.var}_${binding.name}_binding`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:238:			const updating = block.getUniqueName(`updating_${binding.name}`);
src/compile/render-dom/wrappers/InlineComponent/index.ts:301:			component.partly_hoisted.push(body);
src/compile/render-dom/wrappers/InlineComponent/index.ts:303:			return `@add_binding_callback(() => @bind(${this.var}, '${binding.name}', ${name}));`;
src/compile/render-dom/wrappers/InlineComponent/index.ts:306:		const munged_handlers = this.node.handlers.map(handler => {
src/compile/render-dom/wrappers/InlineComponent/index.ts:320:			const switch_value = block.getUniqueName('switch_value');
src/compile/render-dom/wrappers/InlineComponent/index.ts:321:			const switch_props = block.getUniqueName('switch_props');
src/compile/render-dom/wrappers/InlineComponent/index.ts:326:				var ${switch_value} = ${snippet};
src/compile/render-dom/wrappers/InlineComponent/index.ts:335:				if (${switch_value}) {
src/compile/render-dom/wrappers/InlineComponent/index.ts:336:					var ${name} = new ${switch_value}(${switch_props}(ctx));
src/compile/render-dom/wrappers/InlineComponent/index.ts:338:					${munged_bindings}
src/compile/render-dom/wrappers/InlineComponent/index.ts:339:					${munged_handlers}
src/compile/render-dom/wrappers/InlineComponent/index.ts:369:				if (${switch_value} !== (${switch_value} = ${snippet})) {
src/compile/render-dom/wrappers/InlineComponent/index.ts:378:					if (${switch_value}) {
src/compile/render-dom/wrappers/InlineComponent/index.ts:379:						${name} = new ${switch_value}(${switch_props}(ctx));
src/compile/render-dom/wrappers/InlineComponent/index.ts:381:						${munged_bindings}
src/compile/render-dom/wrappers/InlineComponent/index.ts:382:						${munged_handlers}
src/compile/render-dom/wrappers/InlineComponent/index.ts:399:					else if (${switch_value}) {
src/compile/render-dom/wrappers/InlineComponent/index.ts:419:				${munged_bindings}
src/compile/render-dom/wrappers/InlineComponent/index.ts:420:				${munged_handlers}
src/compile/render-dom/wrappers/Window.ts:71:		const scrolling = block.getUniqueName(`scrolling`);
src/compile/render-dom/wrappers/Window.ts:72:		const clear_scrolling = block.getUniqueName(`clear_scrolling`);
src/compile/render-dom/wrappers/Window.ts:73:		const scrolling_timeout = block.getUniqueName(`scrolling_timeout`);
src/compile/render-dom/wrappers/Window.ts:76:			const handler_name = block.getUniqueName(`onwindow${event}`);
src/compile/render-dom/wrappers/Window.ts:123:			component.partly_hoisted.push(deindent`
src/compile/render-dom/wrappers/Window.ts:160:			const handler_name = block.getUniqueName(`onlinestatuschanged`);
src/compile/render-dom/wrappers/AwaitBlock.ts:33:			name: this.renderer.component.getUniqueName(`create_${status}_block`)
src/compile/render-dom/wrappers/AwaitBlock.ts:130:		const info = block.getUniqueName(`info`);
src/compile/render-dom/wrappers/AwaitBlock.ts:131:		const promise = block.getUniqueName(`promise`);
src/compile/render-dom/wrappers/AwaitBlock.ts:211:			const countdown = block.getUniqueName('countdown');
src/compile/render-dom/wrappers/shared/Wrapper.ts:56:			? block.getUniqueName(`${this.var}_anchor`)
src/compile/render-dom/wrappers/shared/Tag.ts:24:		const value = this.node.shouldCache && block.getUniqueName(`${this.var}_value`);
src/compile/render-dom/wrappers/shared/addActions.ts:24:		const name = block.getUniqueName(
src/compile/render-dom/wrappers/RawMustacheTag.ts:29:			? block.getUniqueName(`${name}_before`)
src/compile/render-dom/wrappers/RawMustacheTag.ts:33:			? block.getUniqueName(`${name}_after`)
src/compile/render-dom/wrappers/Element/index.ts:140:		let has_bindings;
src/compile/render-dom/wrappers/Element/index.ts:144:			has_bindings = true;
src/compile/render-dom/wrappers/Element/index.ts:155:		if (has_bindings && !this.bindings.length) {
src/compile/render-dom/wrappers/Element/index.ts:210:		const nodes = parentNodes && block.getUniqueName(`${this.var}_nodes`) // if we're in unclaimable territory, i.e. <head>, parentNodes is null
src/compile/render-dom/wrappers/Element/index.ts:398:			block.getUniqueName(`${this.var}_updating`) :
src/compile/render-dom/wrappers/Element/index.ts:413:			const handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);
src/compile/render-dom/wrappers/Element/index.ts:445:				animation_frame = block.getUniqueName(`${this.var}_animationframe`);
src/compile/render-dom/wrappers/Element/index.ts:463:				this.renderer.component.partly_hoisted.push(deindent`
src/compile/render-dom/wrappers/Element/index.ts:477:				this.renderer.component.partly_hoisted.push(deindent`
src/compile/render-dom/wrappers/Element/index.ts:495:					const resize_listener = block.getUniqueName(`${this.var}_resize_listener`);
src/compile/render-dom/wrappers/Element/index.ts:531:		const this_binding = this.bindings.find(b => b.node.name === 'this');
src/compile/render-dom/wrappers/Element/index.ts:532:		if (this_binding) {
src/compile/render-dom/wrappers/Element/index.ts:533:			const name = renderer.component.getUniqueName(`${this.var}_binding`);
src/compile/render-dom/wrappers/Element/index.ts:537:			const { handler, object } = this_binding.munge(block);
src/compile/render-dom/wrappers/Element/index.ts:539:			renderer.component.partly_hoisted.push(deindent`
src/compile/render-dom/wrappers/Element/index.ts:546:			block.builders.mount.addLine(`@add_binding_callback(() => ctx.${name}(${this.var}));`);
src/compile/render-dom/wrappers/Element/index.ts:566:		const levels = block.getUniqueName(`${this.var}_levels`);
src/compile/render-dom/wrappers/Element/index.ts:567:		const data = block.getUniqueName(`${this.var}_data`);
src/compile/render-dom/wrappers/Element/index.ts:628:			const name = block.getUniqueName(`${this.var}_transition`);
src/compile/render-dom/wrappers/Element/index.ts:656:			const introName = intro && block.getUniqueName(`${this.var}_intro`);
src/compile/render-dom/wrappers/Element/index.ts:657:			const outroName = outro && block.getUniqueName(`${this.var}_outro`);
src/compile/render-dom/wrappers/Element/index.ts:711:		const rect = block.getUniqueName('rect');
src/compile/render-dom/wrappers/Element/index.ts:712:		const animation = block.getUniqueName('animation');
src/compile/render-dom/wrappers/Element/Attribute.ts:55:			? '__value'
src/compile/render-dom/wrappers/Element/Attribute.ts:104:			const last = shouldCache && block.getUniqueName(
src/compile/render-dom/wrappers/Element/Attribute.ts:105:				`${element.var}_${name.replace(/[^a-zA-Z_$]/g, '_')}_value`
src/compile/render-dom/wrappers/Element/Attribute.ts:121:				const i = block.getUniqueName('i');
src/compile/render-dom/wrappers/Element/Attribute.ts:122:				const option = block.getUniqueName('option');
src/compile/render-dom/wrappers/Element/Attribute.ts:126:						${option}.selected = ~${last}.indexOf(${option}.__value);`
src/compile/render-dom/wrappers/Element/Attribute.ts:128:						if (${option}.__value === ${last}) {
src/compile/render-dom/wrappers/Element/Attribute.ts:202:			const updateValue = `${element.var}.value = ${element.var}.__value;`;
src/compile/render-dom/wrappers/Element/Binding.ts:129:			const last = block.getUniqueName(`${parent.var}_is_paused`);
src/compile/render-dom/wrappers/Element/Binding.ts:195:			? `~${snippet}.indexOf(${element.var}.__value)`
src/compile/render-dom/wrappers/Element/Binding.ts:196:			: `${element.var}.__value === ${snippet}`;
src/compile/render-dom/wrappers/Element/Binding.ts:286:		return `this.__value`;
src/compile/Component.ts:75:	partly_hoisted: string[] = [];
src/compile/Component.ts:106:		this.name = this.getUniqueName(name);
src/compile/Component.ts:192:			this.aliases.set(name, this.getUniqueName(name));
src/compile/Component.ts:300:	getUniqueName(name: string) {
src/compile/Component.ts:314:	getUniqueNameMaker() {
src/compile/Component.ts:965:	function get_value(attribute, message) {
src/compile/Component.ts:985:						const tag = get_value(attribute, `'tag' must be a string literal`);
src/compile/Component.ts:998:						const ns = get_value(attribute, `The 'namespace' attribute must be a string literal representing a valid namespace`);
src/compile/Component.ts:1019:						meta.immutable = get_value(attribute, `immutable attribute must be true or false`) !== 'false';
src/compile/nodes/EventHandler.ts:23:			const name = component.getUniqueName(`${this.name}_handler`);
src/compile/nodes/EventHandler.ts:26:			component.partly_hoisted.push(deindent`
src/compile/nodes/shared/Expression.ts:306:					const name = component.getUniqueName(
src/compile/nodes/shared/Expression.ts:353:						component.partly_hoisted.push(fn);
src/compile/nodes/shared/Expression.ts:361:						component.partly_hoisted.push(fn);
src/compile/nodes/shared/Expression.ts:414:		return `${parent.name}_handler`;
test/test.js
~~~

#### 5. bash

~~~
cd /testbed; cat src/compile/render-dom/wrappers/Element/index.ts src/compile/render-dom/wrappers/Element/Binding.ts src/compile/render-dom/wrappers/InlineComponent/index.ts
~~~

**Result 5**

~~~
exit code 0, 0.1s
import Renderer from '../../Renderer';
import Element from '../../../nodes/Element';
import Wrapper from '../shared/Wrapper';
import Block from '../../Block';
import Node from '../../../nodes/shared/Node';
import { quotePropIfNecessary, quoteNameIfNecessary } from '../../../../utils/quoteIfNecessary';
import isVoidElementName from '../../../../utils/isVoidElementName';
import FragmentWrapper from '../Fragment';
import { stringify, escapeHTML, escape } from '../../../../utils/stringify';
import TextWrapper from '../Text';
import fixAttributeCasing from '../../../../utils/fixAttributeCasing';
import deindent from '../../../../utils/deindent';
import { namespaces } from '../../../../utils/namespaces';
import AttributeWrapper from './Attribute';
import StyleAttributeWrapper from './StyleAttribute';
import { dimensions } from '../../../../utils/patterns';
import Binding from './Binding';
import InlineComponentWrapper from '../InlineComponent';
import addToSet from '../../../../utils/addToSet';
import addEventHandlers from '../shared/addEventHandlers';
import addActions from '../shared/addActions';

const events = [
	{
		eventNames: ['input'],
		filter: (node: Element, name: string) =>
			node.name === 'textarea' ||
			node.name === 'input' && !/radio|checkbox|range/.test(node.getStaticAttributeValue('type'))
	},
	{
		eventNames: ['change'],
		filter: (node: Element, name: string) =>
			node.name === 'select' ||
			node.name === 'input' && /radio|checkbox/.test(node.getStaticAttributeValue('type'))
	},
	{
		eventNames: ['change', 'input'],
		filter: (node: Element, name: string) =>
			node.name === 'input' && node.getStaticAttributeValue('type') === 'range'
	},

	{
		eventNames: ['resize'],
		filter: (node: Element, name: string) =>
			dimensions.test(name)
	},

	// media events
	{
		eventNames: ['timeupdate'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'currentTime' || name === 'played')
	},
	{
		eventNames: ['durationchange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'duration'
	},
	{
		eventNames: ['play', 'pause'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'paused'
	},
	{
		eventNames: ['progress'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'buffered'
	},
	{
		eventNames: ['loadedmetadata'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			(name === 'buffered' || name === 'seekable')
	},
	{
		eventNames: ['volumechange'],
		filter: (node: Element, name: string) =>
			node.isMediaNode() &&
			name === 'volume'
	}
];

export default class ElementWrapper extends Wrapper {
	node: Element;
	fragment: FragmentWrapper;
	attributes: AttributeWrapper[];
	bindings: Binding[];
	classDependencies: string[];
	initialUpdate: string;

	slotOwner?: InlineComponentWrapper;
	selectBindingDependencies?: Set<string>;

	var: string;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: Element,
		stripWhitespace: boolean,
		nextSibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.var = node.name.replace(/[^a-zA-Z0-9_$]/g, '_')

		this.classDependencies = [];

		this.attributes = this.node.attributes.map(attribute => {
			if (attribute.name === 'slot') {
				// TODO make separate subclass for this?
				let owner = this.parent;
				while (owner) {
					if (owner.node.type === 'InlineComponent') {
						break;
					}

					if (owner.node.type === 'Element' && /-/.test(owner.node.name)) {
						break;
					}

					owner = owner.parent;
				}

				if (owner && owner.node.type === 'InlineComponent') {
					this.slotOwner = <InlineComponentWrapper>owner;
					owner._slots.add(attribute.getStaticValue());
				}
			}
			if (attribute.name === 'style') {
				return new StyleAttributeWrapper(this, block, attribute);
			}
			return new AttributeWrapper(this, block, attribute);
		});

		let has_bindings;
		const binding_lookup = {};
		this.node.bindings.forEach(binding => {
			binding_lookup[binding.name] = binding;
			has_bindings = true;
		});

		const type = this.node.getStaticAttributeValue('type');

		// ordinarily, there'll only be one... but we need to handle
		// the rare case where an element can have multiple bindings,
		// e.g. <audio bind:paused bind:currentTime>
		this.bindings = this.node.bindings.map(binding => new Binding(block, binding, this));

		// TODO remove this, it's just useful during refactoring
		if (has_bindings && !this.bindings.length) {
			throw new Error(`no binding was created`);
		}

		if (node.intro || node.outro) {
			if (node.intro) block.addIntro();
			if (node.outro) block.addOutro();
		}

		if (node.animation) {
			block.addAnimation();
		}

		// add directive and handler dependencies
		[node.animation, node.outro, ...node.actions, ...node.classes].forEach(directive => {
			if (directive && directive.expression) {
				block.addDependencies(directive.expression.dynamic_dependencies);
			}
		});

		node.handlers.forEach(handler => {
			if (handler.expression) {
				block.addDependencies(handler.expression.dynamic_dependencies);
			}
		});

		if (this.parent) {
			if (node.actions.length > 0) this.parent.cannotUseInnerHTML();
			if (node.animation) this.parent.cannotUseInnerHTML();
			if (node.bindings.length > 0) this.parent.cannotUseInnerHTML();
			if (node.classes.length > 0) this.parent.cannotUseInnerHTML();
			if (node.intro || node.outro) this.parent.cannotUseInnerHTML();
			if (node.handlers.length > 0) this.parent.cannotUseInnerHTML();

			if (this.node.name === 'option') this.parent.cannotUseInnerHTML();

			if (renderer.options.dev) {
				this.parent.cannotUseInnerHTML(); // need to use addLoc
			}
		}

		this.fragment = new FragmentWrapper(renderer, block, node.children, this, stripWhitespace, nextSibling);
	}

	render(block: Block, parentNode: string, parentNodes: string) {
		const { renderer } = this;

		if (this.node.name === 'slot') {
			const slotName = this.
...[30545 characters omitted]...
ons.target is missing. This would
			// work better if components had separate public and private
			// APIs
			component_opts.push(`$$inline: true`);
		}

		if (!usesSpread && (this.node.attributes.filter(a => a.isDynamic).length || this.node.bindings.length)) {
			updates.push(`var ${name_changes} = {};`);
		}

		if (this.node.attributes.length) {
			if (usesSpread) {
				const levels = block.getUniqueName(`${this.var}_spread_levels`);

				const initialProps = [];
				const changes = [];

				const allDependencies = new Set();

				this.node.attributes.forEach(attr => {
					addToSet(allDependencies, attr.dependencies);
				});

				this.node.attributes.forEach(attr => {
					const { name, dependencies } = attr;

					const condition = dependencies.size > 0 && (dependencies.size !== allDependencies.size)
						? `(${[...dependencies].map(d => `changed.${d}`).join(' || ')})`
						: null;

					if (attr.isSpread) {
						const value = attr.expression.render();
						initialProps.push(value);

						changes.push(condition ? `${condition} && ${value}` : value);
					} else {
						const obj = `{ ${quoteNameIfNecessary(name)}: ${attr.getValue()} }`;
						initialProps.push(obj);

						changes.push(condition ? `${condition} && ${obj}` : obj);
					}
				});

				block.builders.init.addBlock(deindent`
					var ${levels} = [
						${initialProps.join(',\n')}
					];
				`);

				statements.push(deindent`
					for (var #i = 0; #i < ${levels}.length; #i += 1) {
						${props} = @assign(${props}, ${levels}[#i]);
					}
				`);

				const conditions = [...allDependencies].map(dep => `changed.${dep}`).join(' || ');

				updates.push(deindent`
					var ${name_changes} = ${allDependencies.size === 1 ? `${conditions}` : `(${conditions})`} ? @getSpreadUpdate(${levels}, [
						${changes.join(',\n')}
					]) : {};
				`);
			} else {
				this.node.attributes
					.filter((attribute: Attribute) => attribute.isDynamic)
					.forEach((attribute: Attribute) => {
						if (attribute.dependencies.size > 0) {
							updates.push(deindent`
								if (${[...attribute.dependencies]
									.map(dependency => `changed.${dependency}`)
									.join(' || ')}) ${name_changes}${quotePropIfNecessary(attribute.name)} = ${attribute.getValue()};
							`);
						}
					});
				}
		}

		const munged_bindings = this.node.bindings.map(binding => {
			component.has_reactive_assignments = true;

			if (binding.name === 'this') {
				const fn = component.getUniqueName(`${this.var}_binding`);
				component.declarations.push(fn);
				component.template_references.add(fn);

				let lhs;
				let object;

				if (binding.isContextual && binding.expression.node.type === 'Identifier') {
					// bind:x={y} — we can't just do `y = x`, we need to
					// to `array[index] = x;
					const { name } = binding.expression.node;
					const { object, property, snippet } = block.bindings.get(name)();
					lhs = snippet;

					// TODO we need to invalidate... something
				} else {
					object = flattenReference(binding.expression.node).name;
					lhs = component.source.slice(binding.expression.node.start, binding.expression.node.end).trim();
				}

				component.partly_hoisted.push(deindent`
					function ${fn}($$component) {
						${lhs} = $$component;
						${object && `$$invalidate('${object}', ${object});`}
					}
				`);

				block.builders.destroy.addLine(`ctx.${fn}(null);`);
				return `@add_binding_callback(() => ctx.${fn}(${this.var}));`;
			}

			const name = component.getUniqueName(`${this.var}_${binding.name}_binding`);
			component.declarations.push(name);
			component.template_references.add(name);

			const updating = block.getUniqueName(`updating_${binding.name}`);
			block.addVariable(updating);

			const snippet = binding.expression.render();

			statements.push(deindent`
				if (${snippet} !== void 0) {
					${props}${quotePropIfNecessary(binding.name)} = ${snippet};
				}`
			);

			updates.push(deindent`
				if (!${updating} && ${[...binding.expression.dynamic_dependencies].map((dependency: string) => `changed.${dependency}`).join(' || ')}) {
					${name_changes}${quotePropIfNecessary(binding.name)} = ${snippet};
				}
			`);

			postupdates.push(updating);

			const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
			const dependencies = Array.from(binding.expression.dependencies);

			let lhs = component.source.slice(binding.expression.node.start, binding.expression.node.end).trim();

			if (binding.isContextual && binding.expression.node.type === 'Identifier') {
				// bind:x={y} — we can't just do `y = x`, we need to
				// to `array[index] = x;
				const { name } = binding.expression.node;
				const { object, property, snippet } = block.bindings.get(name)();
				lhs = snippet;
				contextual_dependencies.push(object, property);
			}

			const args = ['value'];
			if (contextual_dependencies.length > 0) {
				args.push(`{ ${contextual_dependencies.join(', ')} }`);

				block.builders.init.addBlock(deindent`
					function ${name}(value) {
						if (ctx.${name}.call(null, value, ctx)) {
							${updating} = true;
						}
					}
				`);

				block.maintainContext = true; // TODO put this somewhere more logical
			} else {
				block.builders.init.addBlock(deindent`
					function ${name}(value) {
						if (ctx.${name}.call(null, value)) {
							${updating} = true;
						}
					}
				`);
			}

			const body = deindent`
				function ${name}(${args.join(', ')}) {
					${lhs} = value;
					return $$invalidate('${dependencies[0]}', ${dependencies[0]});
				}
			`;

			component.partly_hoisted.push(body);

			return `@add_binding_callback(() => @bind(${this.var}, '${binding.name}', ${name}));`;
		});

		const munged_handlers = this.node.handlers.map(handler => {
			// TODO return declarations from handler.render()?
			const snippet = handler.render();

			if (handler.expression) {
				handler.expression.declarations.forEach(declaration => {
					block.builders.init.addBlock(declaration);
				});
			}

			return `${name}.$on("${handler.name}", ${snippet});`;
		});

		if (this.node.name === 'svelte:component') {
			const switch_value = block.getUniqueName('switch_value');
			const switch_props = block.getUniqueName('switch_props');

			const snippet = this.node.expression.render();

			block.builders.init.addBlock(deindent`
				var ${switch_value} = ${snippet};

				function ${switch_props}(ctx) {
					${(this.node.attributes.length || this.node.bindings.length) && deindent`
					${props && `let ${props} = ${attributeObject};`}`}
					${statements}
					return ${stringifyProps(component_opts)};
				}

				if (${switch_value}) {
					var ${name} = new ${switch_value}(${switch_props}(ctx));

					${munged_bindings}
					${munged_handlers}
				}
			`);

			block.builders.create.addLine(
				`if (${name}) ${name}.$$.fragment.c();`
			);

			if (parentNodes && this.renderer.options.hydratable) {
				block.builders.claim.addLine(
					`if (${name}) ${name}.$$.fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addBlock(deindent`
				if (${name}) {
					@mount_component(${name}, ${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});
				}
			`);

			const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);
			const updateMountNode = this.getUpdateMountNode(anchor);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					${updates}
				`);
			}

			block.builders.update.addBlock(deindent`
				if (${switch_value} !== (${switch_value} = ${snippet})) {
					if (${name}) {
						@groupOutros();
						const old_component = ${name};
						old_component.$$.fragment.o(() => {
							old_component.$destroy();
						});
					}

					if (${switch_value}) {
						${name} = new ${switch_value}(${switch_props}(ctx));

						${munged_bindings}
						${munged_handlers}

						${this.fragment && this.fragment.nodes.map(child => child.remount(name))}
						${name}.$$.fragment.c();
						@mount_component(${name}, ${updateMountNode}, ${anchor});

						${this.node.handlers.map(handler => deindent`
							${name}.$on("${handler.name}", ${handler.var});
						`)}
					} else {
						${name} = null;
					}
				}
			`);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					else if (${switch_value}) {
						${name}.$set(${name_changes});
					}

					${postupdates.length > 0 && `${postupdates.join(' = ')} = false;`}
				`);
			}

			block.builders.destroy.addLine(`if (${name}) ${name}.$destroy(${parentNode ? '' : 'detach'});`);
		} else {
			const expression = this.node.name === 'svelte:self'
				? component.name
				: component.qualify(this.node.name);

			block.builders.init.addBlock(deindent`
				${(this.node.attributes.length || this.node.bindings.length) && deindent`
				${props && `let ${props} = ${attributeObject};`}`}
				${statements}
				var ${name} = new ${expression}(${stringifyProps(component_opts)});

				${munged_bindings}
				${munged_handlers}
			`);

			block.builders.create.addLine(`${name}.$$.fragment.c();`);

			if (parentNodes && this.renderer.options.hydratable) {
				block.builders.claim.addLine(
					`${name}.$$.fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addLine(
				`@mount_component(${name}, ${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});`
			);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					${updates}
					${name}.$set(${name_changes});
					${postupdates.length > 0 && `${postupdates.join(' = ')} = false;`}
				`);
			}

			block.builders.destroy.addBlock(deindent`
				${name}.$destroy(${parentNode ? '' : 'detach'});
			`);
		}

		block.builders.outro.addLine(
			`if (${name}) ${name}.$$.fragment.o(#outrocallback);`
		);
	}

	remount(name: string) {
		return `${this.var}.$$.fragment.m(${name}.$$.slotted.default, null);`;
	}
}

function isComputed(node: Node) {
	while (node.type === 'MemberExpression') {
		if (node.computed) return true;
		node = node.object;
	}

	return false;
}
~~~

#### 6. bash

~~~
cd /testbed; cat src/compile/render-dom/wrappers/Window.ts src/compile/nodes/EventHandler.ts src/compile/render-dom/wrappers/Element/addActions.ts src/compile/render-dom/wrappers/shared/addEventHandlers.ts src/compile/render-dom/Renderer.ts src/compile/render-dom/Block.ts; grep -n "getUniqueName" -B2 -A25 src/compile/Component.ts
~~~

**Result 6**

~~~
exit code 0, 0.2s
import Renderer from '../Renderer';
import Block from '../Block';
import Node from '../../nodes/shared/Node';
import Wrapper from './shared/Wrapper';
import deindent from '../../../utils/deindent';
import addEventHandlers from './shared/addEventHandlers';
import Window from '../../nodes/Window';
import addActions from './shared/addActions';

const associatedEvents = {
	innerWidth: 'resize',
	innerHeight: 'resize',
	outerWidth: 'resize',
	outerHeight: 'resize',

	scrollX: 'scroll',
	scrollY: 'scroll',
};

const properties = {
	scrollX: 'pageXOffset',
	scrollY: 'pageYOffset'
};

const readonly = new Set([
	'innerWidth',
	'innerHeight',
	'outerWidth',
	'outerHeight',
	'online',
]);

export default class WindowWrapper extends Wrapper {
	node: Window;

	constructor(renderer: Renderer, block: Block, parent: Wrapper, node: Node) {
		super(renderer, block, parent, node);
	}

	render(block: Block, parentNode: string, parentNodes: string) {
		const { renderer } = this;
		const { component } = renderer;

		const events = {};
		const bindings: Record<string, string> = {};

		addActions(component, block, 'window', this.node.actions);
		addEventHandlers(block, 'window', this.node.handlers);

		this.node.bindings.forEach(binding => {
			// in dev mode, throw if read-only values are written to
			if (readonly.has(binding.name)) {
				renderer.readonly.add(binding.expression.node.name);
			}

			bindings[binding.name] = binding.expression.node.name;

			// bind:online is a special case, we need to listen for two separate events
			if (binding.name === 'online') return;

			const associatedEvent = associatedEvents[binding.name];
			const property = properties[binding.name] || binding.name;

			if (!events[associatedEvent]) events[associatedEvent] = [];
			events[associatedEvent].push({
				name: binding.expression.node.name,
				value: property
			});
		});

		const scrolling = block.getUniqueName(`scrolling`);
		const clear_scrolling = block.getUniqueName(`clear_scrolling`);
		const scrolling_timeout = block.getUniqueName(`scrolling_timeout`);

		Object.keys(events).forEach(event => {
			const handler_name = block.getUniqueName(`onwindow${event}`);
			const props = events[event];

			if (event === 'scroll') {
				// TODO other bidirectional bindings...
				block.addVariable(scrolling, 'false');
				block.addVariable(clear_scrolling, `() => { ${scrolling} = false }`);
				block.addVariable(scrolling_timeout);

				const condition = [
					bindings.scrollX && `"${bindings.scrollX}" in this._state`,
					bindings.scrollY && `"${bindings.scrollY}" in this._state`
				].filter(Boolean).join(' || ');

                const x = bindings.scrollX && `this._state.${bindings.scrollX}`;
				const y = bindings.scrollY && `this._state.${bindings.scrollY}`;

				renderer.metaBindings.addBlock(deindent`
					if (${condition}) {
						window.scrollTo(${x || 'window.pageXOffset'}, ${y || 'window.pageYOffset'});
					}
					${x && `${x} = window.pageXOffset;`}
					${y && `${y} = window.pageYOffset;`}
				`);

				block.event_listeners.push(deindent`
					@addListener(window, "${event}", () => {
						${scrolling} = true;
						clearTimeout(${scrolling_timeout});
						${scrolling_timeout} = setTimeout(${clear_scrolling}, 100);
						ctx.${handler_name}();
					})
				`);
			} else {
				props.forEach(prop => {
					renderer.metaBindings.addLine(
						`this._state.${prop.name} = window.${prop.value};`
					);
				});

				block.event_listeners.push(deindent`
					@addListener(window, "${event}", ctx.${handler_name});
				`);
			}

			component.declarations.push(handler_name);
			component.template_references.add(handler_name);
			component.partly_hoisted.push(deindent`
				function ${handler_name}() {
					${props.map(prop => `${prop.name} = window.${prop.value}; $$invalidate('${prop.name}', ${prop.name});`)}
				}
			`);



			block.builders.init.addBlock(deindent`
				@add_render_callback(ctx.${handler_name});
			`);

			component.has_reactive_assignments = true;
		});

		// special case... might need to abstract this out if we add more special cases
		if (bindings.scrollX || bindings.scrollY) {
			block.builders.update.addBlock(deindent`
				if (${
					[bindings.scrollX, bindings.scrollY].filter(Boolean).map(
						b => `changed.${b}`
					).join(' || ')
				} && !${scrolling}) {
					${scrolling} = true;
					clearTimeout(${scrolling_timeout});
					window.scrollTo(${
						bindings.scrollX ? `current["${bindings.scrollX}"]` : `window.pageXOffset`
					}, ${
						bindings.scrollY ? `current["${bindings.scrollY}"]` : `window.pageYOffset`
					});
					${scrolling_timeout} = setTimeout(${clear_scrolling}, 100);
				}
			`);
		}

		// another special case. (I'm starting to think these are all special cases.)
		if (bindings.online) {
			const handler_name = block.getUniqueName(`onlinestatuschanged`);
			block.builders.init.addBlock(deindent`
				function ${handler_name}(event) {
					${component.options.dev && `component._updatingReadonlyProperty = true;`}
					#component.set({ ${bindings.online}: navigator.onLine });
					${component.options.dev && `component._updatingReadonlyProperty = false;`}
				}
				window.addEventListener("online", ${handler_name});
				window.addEventListener("offline", ${handler_name});
			`);

			// add initial value
			renderer.metaBindings.addLine(
				`this._state.${bindings.online} = navigator.onLine;`
			);

			block.builders.destroy.addBlock(deindent`
				window.removeEventListener("online", ${handler_name});
				window.removeEventListener("offline", ${handler_name});
			`);
		}
	}
}import Node from './shared/Node';
import Expression from './shared/Expression';
import Component from '../Component';
import deindent from '../../utils/deindent';

export default class EventHandler extends Node {
	name: string;
	modifiers: Set<string>;
	expression: Expression;
	handler_name: string;
	usesContext: boolean;

	constructor(component: Component, parent, template_scope, info) {
		super(component, parent, tem
...[6559 characters omitted]...
HTML) continue;

			if (seen.has(wrapper.var)) {
				dupes.add(wrapper.var);
			}

			seen.add(wrapper.var);
		}

		const counts = new Map();
		i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;

			if (dupes.has(wrapper.var)) {
				const i = counts.get(wrapper.var) || 0;
				counts.set(wrapper.var, i + 1);
				wrapper.var = this.getUniqueName(wrapper.var + i);
			} else {
				wrapper.var = this.getUniqueName(wrapper.var);
			}
		}
	}

	addDependencies(dependencies: Set<string>) {
		dependencies.forEach(dependency => {
			this.dependencies.add(dependency);
		});
	}

	addElement(
		name: string,
		renderStatement: string,
		claimStatement: string,
		parentNode: string,
		noDetach?: boolean
	) {
		this.addVariable(name);
		this.builders.create.addLine(`${name} = ${renderStatement};`);

		if (this.renderer.options.hydratable) {
			this.builders.claim.addLine(`${name} = ${claimStatement || renderStatement};`);
		}

		if (parentNode) {
			this.builders.mount.addLine(`@append(${parentNode}, ${name});`);
			if (parentNode === 'document.head') this.builders.destroy.addLine(`@detachNode(${name});`);
		} else {
			this.builders.mount.addLine(`@insert(#target, ${name}, anchor);`);
			if (!noDetach) this.builders.destroy.addConditional('detach', `@detachNode(${name});`);
		}
	}

	addIntro() {
		this.hasIntros = this.hasIntroMethod = this.renderer.hasIntroTransitions = true;
	}

	addOutro() {
		this.hasOutros = this.hasOutroMethod = this.renderer.hasOutroTransitions = true;
		this.outros += 1;
	}

	addAnimation() {
		this.hasAnimation = true;
	}

	addVariable(name: string, init?: string) {
		if (name[0] === '#') {
			name = this.alias(name.slice(1));
		}

		if (this.variables.has(name) && this.variables.get(name) !== init) {
			throw new Error(
				`Variable '${name}' already initialised with a different value`
			);
		}

		this.variables.set(name, init);
	}

	alias(name: string) {
		if (!this.aliases.has(name)) {
			this.aliases.set(name, this.getUniqueName(name));
		}

		return this.aliases.get(name);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, { key: null }, options, { parent: this }));
	}

	getContents(localKey?: string) {
		const { dev } = this.renderer.options;

		if (this.hasIntroMethod || this.hasOutroMethod) {
			this.addVariable('#current');

			if (!this.builders.mount.isEmpty()) {
				this.builders.mount.addLine(`#current = true;`);
			}

			if (!this.builders.outro.isEmpty()) {
				this.builders.outro.addLine(`#current = false;`);
			}
		}

		if (this.autofocus) {
			this.builders.mount.addLine(`${this.autofocus}.focus();`);
		}

		if (this.event_listeners.length > 0) {
			this.addVariable('#dispose');

			if (this.event_listeners.length === 1) {
				this.builders.hydrate.addLine(
					`#dispose = ${this.event_listeners[0]};`
				);

				this.builders.destroy.addLine(
					`#dispose();`
				)
			} else {
				this.builders.hydrate.addBlock(deindent`
					#dispose = [
						${this.event_listeners.join(',\n')}
					];
				`);

				this.builders.destroy.addLine(
					`@run_all(#dispose);`
				);
			}
		}

		const properties = new CodeBuilder();

		if (localKey) {
			properties.addBlock(`key: ${localKey},`);
		}

		if (this.first) {
			properties.addBlock(`first: null,`);
			this.builders.hydrate.addLine(`this.first = ${this.first};`);
		}

		if (this.builders.create.isEmpty() && this.builders.hydrate.isEmpty()) {
			properties.addLine(`c: @noop,`);
		} else {
			const hydrate = !this.builders.hydrate.isEmpty() && (
				this.renderer.options.hydratable
					? `this.h()`
					: this.builders.hydrate
			);

			properties.addBlock(deindent`
				${dev ? 'c: function create' : 'c'}() {
					${this.builders.create}
					${hydrate}
				},
			`);
		}

		if (this.renderer.options.hydratable || !this.builders.claim.isEmpty()) {
			if (this.builders.claim.isEmpty() && this.builders.hydrate.isEmpty()) {
				properties.addLine(`l: @noop,`);
			} else {
				properties.addBlock(deindent`
					${dev ? 'l: function claim' : 'l'}(nodes) {
						${this.builders.claim}
						${this.renderer.options.hydratable && !this.builders.hydrate.isEmpty() && `this.h();`}
					},
				`);
			}
		}

		if (this.renderer.options.hydratable && !this.builders.hydrate.isEmpty()) {
			properties.addBlock(deindent`
				${dev ? 'h: function hydrate' : 'h'}() {
					${this.builders.hydrate}
				},
			`);
		}

		if (this.builders.mount.isEmpty()) {
			properties.addLine(`m: @noop,`);
		} else {
			properties.addBlock(deindent`
				${dev ? 'm: function mount' : 'm'}(#target, anchor) {
					${this.builders.mount}
				},
			`);
		}

		if (this.hasUpdateMethod || this.maintainContext) {
			if (this.builders.update.isEmpty() && !this.maintainContext) {
				properties.addLine(`p: @noop,`);
			} else {
				properties.addBlock(deindent`
					${dev ? 'p: function update' : 'p'}(changed, ${this.maintainContext ? 'new_ctx' : 'ctx'}) {
						${this.maintainContext && `ctx = new_ctx;`}
						${this.builders.update}
					},
				`);
			}
		}

		if (this.hasAnimation) {
			properties.addBlock(deindent`
				${dev ? `r: function measure` : `r`}() {
					${this.builders.measure}
				},

				${dev ? `f: function fix` : `f`}() {
					${this.builders.fix}
				},

				${dev ? `a: function animate` : `a`}() {
					${this.builders.animate}
				},
			`);
		}

		if (this.hasIntroMethod || this.hasOutroMethod) {
			if (this.builders.mount.isEmpty()) {
				properties.addLine(`i: @noop,`);
			} else {
				properties.addBlock(deindent`
					${dev ? 'i: function intro' : 'i'}(#target, anchor) {
						if (#current) return;
						${this.builders.intro}
						this.m(#target, anchor);
					},
				`);
			}

			if (this.builders.outro.isEmpty()) {
				properties.addLine(`o: @run,`);
			} else {
				properties.addBlock(deindent`
					${dev ? 'o: function outro' : 'o'}(#outrocallback) {
						if (!#current) return;

						${this.outros > 1 && `#outrocallback = @callAfter(#outrocallback, ${this.outros});`}

						${this.builders.outro}
					},
				`);
			}
		}

		if (this.builders.destroy.isEmpty()) {
			properties.addLine(`d: @noop`);
		} else {
			properties.addBlock(deindent`
				${dev ? 'd: function destroy' : 'd'}(detach) {
					${this.builders.destroy}
				}
			`);
		}

		return deindent`
			${this.variables.size > 0 &&
				`var ${Array.from(this.variables.keys())
					.map(key => {
						const init = this.variables.get(key);
						return init !== undefined ? `${key} = ${init}` : key;
					})
					.join(', ')};`}

			${!this.builders.init.isEmpty() && this.builders.init}

			return {
				${properties}
			};
		`.replace(/(#+)(\w*)/g, (match: string, sigil: string, name: string) => {
			return sigil === '#' ? this.alias(name) : sigil.slice(1) + name;
		});
	}

	toString() {
		const localKey = this.key && this.getUniqueName('key');

		return deindent`
			${this.comment && `// ${this.comment}`}
			function ${this.name}(${this.alias('component')}, ${this.key ? `${localKey}, ` : ''}ctx) {
				${this.getContents(localKey)}
			}
		`;
	}
}
/usr/bin/cat: src/compile/render-dom/wrappers/Element/addActions.ts: No such file or directory
104-		stats: Stats
105-	) {
106:		this.name = this.getUniqueName(name);
107-
108-		this.stats = stats;
109-		this.ast = ast;
110-		this.source = source;
111-		this.options = options;
112-
113-		this.file = options.filename && (
114-			typeof process !== 'undefined' ? options.filename.replace(process.cwd(), '').replace(/^[\/\\]/, '') : options.filename
115-		);
116-		this.locate = getLocator(this.source);
117-
118-		this.code = new MagicString(source);
119-
120-		// styles
121-		this.stylesheet = new Stylesheet(source, ast, options.filename, options.dev);
122-		this.stylesheet.validate(this);
123-
124-		const module_scripts = ast.js.filter(script => this.get_context(script) === 'module');
125-		const instance_scripts = ast.js.filter(script => this.get_context(script) === 'default');
126-
127-		if (module_scripts.length > 1) {
128-			this.error(module_scripts[1], {
129-				code: `invalid-script`,
130-				message: `A component can only have one <script context="module"> element`
131-			});
--
190-	alias(name: string) {
191-		if (!this.aliases.has(name)) {
192:			this.aliases.set(name, this.getUniqueName(name));
193-		}
194-
195-		return this.aliases.get(name);
196-	}
197-
198-	generate(result: string) {
199-		const { options, name } = this;
200-		const { format = 'esm' } = options;
201-
202-		const banner = `/* ${this.file ? `${this.file} ` : ``}generated by Svelte v${"__VERSION__"} */`;
203-
204-		const helpers = new Set();
205-
206-		// TODO use same regex for both
207-		result = result.replace(options.generate === 'ssr' ? /(@+|#+)(\w*(?:-\w*)?)/g : /(@+)(\w*(?:-\w*)?)/g, (match: string, sigil: string, name: string) => {
208-			if (sigil === '@') {
209-				if (name in internal) {
210-					if (options.dev && `${name}Dev` in internal) name = `${name}Dev`;
211-					helpers.add(name);
212-				}
213-
214-				return this.alias(name);
215-			}
216-
217-			return sigil.slice(1) + name;
--
298-	}
299-
300:	getUniqueName(name: string) {
301-		if (test) name = `${name}$`;
302-		let alias = name;
303-		for (
304-			let i = 1;
305-			reservedNames.has(alias) ||
306-			this.userVars.has(alias) ||
307-			this.usedNames.has(alias);
308-			alias = `${name}_${i++}`
309-		);
310-		this.usedNames.add(alias);
311-		return alias;
312-	}
313-
314:	getUniqueNameMaker() {
315-		const localUsedNames = new Set();
316-
317-		function add(name: string) {
318-			localUsedNames.add(name);
319-		}
320-
321-		reservedNames.forEach(add);
322-		this.userVars.forEach(add);
323-
324-		return (name: string) => {
325-			if (test) name = `${name}$`;
326-			let alias = name;
327-			for (
328-				let i = 1;
329-				this.usedNames.has(alias) ||
330-				localUsedNames.has(alias);
331-				alias = `${name}_${i++}`
332-			);
333-			localUsedNames.add(alias);
334-			return alias;
335-		};
336-	}
337-
338-	error(
339-		pos: {

~~~

#### 7. bash

~~~
cd /testbed; for t in event-handler-each-deconflicted binding-input-text-deconflicted binding-input-checkbox-with-event-in-each names-deconflicted-nested; do for f in test/runtime/samples/$t/*; do echo "== $f"; cat $f; done; git log --oneline -3 -- test/runtime/samples/$t; done; sed -n 1,200p test/runtime/index.js
~~~

**Result 7**

~~~
exit code 0, 0.6s
== test/runtime/samples/event-handler-each-deconflicted/_config.js
export default {
	props: {
		foo: [1],
		bar: [2],
		clicked: 'neither'
	},

	html: `
		<button>foo</button>
		<button>bar</button>
		<p>clicked: neither</p>
	`,

	async test({ assert, component, target, window }) {
		const buttons = target.querySelectorAll('button');
		const event = new window.MouseEvent('click');

		await buttons[0].dispatchEvent(event);
		assert.equal(component.clicked, 'foo');
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<p>clicked: foo</p>
		`);

		await buttons[1].dispatchEvent(event);
		assert.equal(component.clicked, 'bar');
		assert.htmlEqual(target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<p>clicked: bar</p>
		`);
	}
};
== test/runtime/samples/event-handler-each-deconflicted/main.html
{#each foo as f}
	<button on:click='{() => clicked = "foo"}'>foo</button>
{/each}

{#each bar as b}
	<button on:click='{() => clicked = "bar"}'>bar</button>
{/each}

<p>clicked: {clicked}</p>f45e2b70 Implement reactive assignments (#1839)
4b3da754 remove v1 runtime tests
2f86bd33 update tests to account for removal of observe
== test/runtime/samples/binding-input-text-deconflicted/_config.js
export default {
	props: {
		component: {
			name: 'world',
		},
	},

	html: `
		<h1>Hello world!</h1>
		<input>
	`,

	ssrHtml: `
		<h1>Hello world!</h1>
		<input value=world>
	`,

	async test({ assert, component, target, window }) {
		const input = target.querySelector('input');
		assert.equal(input.value, 'world');

		const event = new window.Event('input');

		input.value = 'everybody';
		await input.dispatchEvent(event);

		assert.equal(input.value, 'everybody');
		assert.htmlEqual(target.innerHTML, `
			<h1>Hello everybody!</h1>
			<input>
		`);

		component.component = { name: 'goodbye' };
		assert.equal(input.value, 'goodbye');
		assert.htmlEqual(target.innerHTML, `
			<h1>Hello goodbye!</h1>
			<input>
		`);
	},
};
== test/runtime/samples/binding-input-text-deconflicted/main.html
<h1>Hello {component.name}!</h1>
<input bind:value={component.name}/>f45e2b70 Implement reactive assignments (#1839)
837d2482 render server bindings
4b3da754 remove v1 runtime tests
== test/runtime/samples/binding-input-checkbox-with-event-in-each/_config.js
export default {
	props: {
		cats: [
			{
				name: "cat 0",
				checked: false,
			},
			{
				name: "cat 1",
				checked: false,
			},
		],
	},

	html: `
		<input type="checkbox">
		<input type="checkbox">
	`,

	test({ assert, component, target, window }) {
		const { cats } = component;
		const newCats = cats.slice();
		newCats.push({
			name: "cat " + cats.length,
			checked: false,
		});
		component.cats = newCats;

		let inputs = target.querySelectorAll('input');
		assert.equal(inputs.length, 3);

		const event = new window.Event('change');
		inputs[0].checked = true;
		inputs[0].dispatchEvent(event);

		inputs = target.querySelectorAll('input');
		assert.equal(inputs.length, 3);
	}
};
== test/runtime/samples/binding-input-checkbox-with-event-in-each/main.html
<script>
	export let cats;

	function someCheck() {
		console.log('Check');
	}
</script>

{#each cats as cat (cat.name)}
	<input type="checkbox" bind:checked={cat.checked} on:change="{someCheck}">
{/each}f45e2b70 Implement reactive assignments (#1839)
d7bd924b Fix binding input with event in each and add test case.
== test/runtime/samples/names-deconflicted-nested/_config.js
export default {
	props: {
		array: [ [0,0,0], [0,0,0], [0,0,0] ]
	},

	html: `
		<div>
			<span>[ 0, 0 ]</span><span>[ 0, 1 ]</span><span>[ 0, 2 ]</span>
		</div><div>
			<span>[ 1, 0 ]</span><span>[ 1, 1 ]</span><span>[ 1, 2 ]</span>
		</div><div>
			<span>[ 2, 0 ]</span><span>[ 2, 1 ]</span><span>[ 2, 2 ]</span>
		</div>
	`
};
== test/runtime/samples/names-deconflicted-nested/main.html
{#each array as row, i}
	<div>
		{#each row as cell, j}
			<span>[ {i}, {j} ]</span>
		{/each}
	</div>
{/each}
f45e2b70 Implement reactive assignments (#1839)
4b3da754 remove v1 runtime tests
803d1d27 move test/generator to test/runtime, and have separate input -> output tests for codegen. add test for #433
import * as assert from "assert";
import * as path from "path";
import * as fs from "fs";
import { rollup } from 'rollup';
import * as virtual from 'rollup-plugin-virtual';
import { transitionManager } from "../../internal.js";

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual
} from "../helpers.js";

const main = path.resolve('index.js');
let svelte$;
let svelte;

let compileOptions = null;
let compile = null;

function getName(filename) {
	const base = path.basename(filename).replace(".html", "");
	return base[0].toUpperCase() + base.slice(1);
}

const sveltePath = process.cwd().split('\\').join('/');
const internal = `${sveltePath}/internal.js`;

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(false);
		svelte$ = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), format: 'cjs', sveltePath },
				compileOptions
			);

			const { js: { code } } = compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, hydrate) {
		if (dir[0] === ".") return;

		const { flush } = require(internal);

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

			compile = (config.preserveIdentifiers ? svelte : svelte$).compile;

			const cwd = path.resolve(`test/runtime/samples/${dir}`);
			global.document.title = '';

			compileOptions = config.compileOptions || {};
			compileOptions.sveltePath = sveltePath;
			compileOptions.hydratable = hydrate;
			compileOptions.immutable = config.immutable;

			Object.keys(require.cache)
				.filter(x => x.endsWith(".html"))
				.forEach(file => {
					delete require.cache[file];
				});

			let mod;
			let SvelteComponent;

			let unintendedError = null;

			const window = env();

			return Promise.resolve()
				.then(() => {
					// set of hacks to support transition tests
					transitionManager.running = false;
					transitionManager.transitions = [];

					const raf = {
						time: 0,
						callback: null,
						tick: now => {
							raf.time = now;
							if (raf.callback) raf.callback();
						}
					};
					window.performance.now = () => raf.time;
					global.requestAnimationFrame = cb => {
						let called = false;
						raf.callback = () => {
							if (!called) {
								called = true;
								cb();
							}
						};
					};

					try {
						mod = require(`./samples/${dir}/main.html`);
						SvelteComponent = mod.default;
					} catch (err) {
						showOutput(cwd, { internal, hydratable: hydrate, format: 'cjs' }, svelte.compile); // eslint-disable-line no-console
						throw err;
					}

					global.window = window;

					// Put the constructor on window for testing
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
						});
					} else {
						component.$destroy();
						assert.htmlEqual(target.innerHTML, "");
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
						showOutput(cwd, {
							internal,
							hydratable: hydrate,
							dev: compileOptions.dev,
							format: 'cjs'
						}, svelte.compile); // eslint-disable-line no-console
						throw err;
					}
				})

~~~

#### 8. bash

~~~
cd /testbed; sed -n 375,560p src/compile/render-dom/wrappers/Element/index.ts; cat src/compile/render-dom/wrappers/Element/Binding.ts
~~~

**Result 8**

~~~
exit code 0, 0.2s

		const name = this.node.namespace
			? this.node.name
			: this.node.name.toUpperCase();

		return `@claimElement(${nodes}, "${name}", ${attributes
			? `{ ${attributes} }`
			: `{}`}, ${this.node.namespace === namespaces.svg ? true : false})`;
	}

	addBindings(block: Block) {
		const { renderer } = this;

		if (this.bindings.length === 0) return;

		renderer.component.has_reactive_assignments = true;

		const needsLock = this.node.name !== 'input' || !/radio|checkbox|range|color/.test(this.getStaticAttributeValue('type'));

		// TODO munge in constructor
		const mungedBindings = this.bindings.map(binding => binding.munge(block));

		const lock = mungedBindings.some(binding => binding.needsLock) ?
			block.getUniqueName(`${this.var}_updating`) :
			null;

		if (lock) block.addVariable(lock, 'false');

		const groups = events
			.map(event => ({
				events: event.eventNames,
				bindings: mungedBindings
					.filter(binding => binding.name !== 'this')
					.filter(binding => event.filter(this.node, binding.name))
			}))
			.filter(group => group.bindings.length);

		groups.forEach(group => {
			const handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);
			renderer.component.declarations.push(handler);
			renderer.component.template_references.add(handler);

			const needsLock = group.bindings.some(binding => binding.needsLock);

			const dependencies = new Set();
			const contextual_dependencies = new Set();

			group.bindings.forEach(binding => {
				// TODO this is a mess
				addToSet(dependencies, binding.dependencies);
				addToSet(contextual_dependencies, binding.contextual_dependencies);
				addToSet(contextual_dependencies, binding.handler.contextual_dependencies);

				if (!binding.updateDom) return;

				const updateConditions = needsLock ? [`!${lock}`] : [];
				if (binding.updateCondition) updateConditions.push(binding.updateCondition);

				block.builders.update.addLine(
					updateConditions.length ? `if (${updateConditions.join(' && ')}) ${binding.updateDom}` : binding.updateDom
				);
			});

			const mutations = group.bindings.map(binding => binding.handler.mutation).filter(Boolean).join('\n');

			// media bindings — awkward special case. The native timeupdate events
			// fire too infrequently, so we need to take matters into our
			// own hands
			let animation_frame;
			if (group.events[0] === 'timeupdate') {
				animation_frame = block.getUniqueName(`${this.var}_animationframe`);
				block.addVariable(animation_frame);
			}

			// TODO figure out how to handle locks

			let callee;

			// TODO dry this out — similar code for event handlers and component bindings
			if (contextual_dependencies.size > 0) {
				const deps = Array.from(contextual_dependencies);

				block.builders.init.addBlock(deindent`
					function ${handler}() {
						ctx.${handler}.call(this, ctx);
					}
				`);

				this.renderer.component.partly_hoisted.push(deindent`
					function ${handler}({ ${deps.join(', ')} }) {
						${
							animation_frame && deindent`
								cancelAnimationFrame(${animation_frame});
								if (!${this.var}.paused) ${animation_frame} = requestAnimationFrame(${handler});`
						}
						${mutations.length > 0 && mutations}
						${Array.from(dependencies).map(dep => `$$invalidate('${dep}', ${dep});`)}
					}
				`);

				callee = handler;
			} else {
				this.renderer.component.partly_hoisted.push(deindent`
					function ${handler}() {
						${
							animation_frame && deindent`
								cancelAnimationFrame(${animation_frame});
								if (!${this.var}.paused) ${animation_frame} = requestAnimationFrame(${handler});`
						}
						${mutations.length > 0 && mutations}
						${Array.from(dependencies).map(dep => `$$invalidate('${dep}', ${dep});`)}
					}
				`);

				callee = `ctx.${handler}`;
			}

			group.events.forEach(name => {
				if (name === 'resize') {
					// special case
					const resize_listener = block.getUniqueName(`${this.var}_resize_listener`);
					block.addVariable(resize_listener);

					block.builders.mount.addLine(
						`${resize_listener} = @addResizeListener(${this.var}, ${callee}.bind(${this.var}));`
					);

					block.builders.destroy.addLine(
						`${resize_listener}.cancel();`
					);
				} else {
					block.event_listeners.push(
						`@addListener(${this.var}, "${name}", ${callee})`
					);
				}
			});

			const someInitialStateIsUndefined = group.bindings
				.map(binding => `${binding.snippet} === void 0`)
				.join(' || ');

			if (this.node.name === 'select' || group.bindings.find(binding => binding.name === 'indeterminate' || binding.isReadOnlyMediaAttribute)) {
				block.builders.hydrate.addLine(
					`if (${someInitialStateIsUndefined}) @add_render_callback(() => ${callee}.call(${this.var}));`
				);
			}

			if (group.events[0] === 'resize') {
				block.builders.hydrate.addLine(
					`@add_render_callback(() => ${callee}.call(${this.var}));`
				);
			}
		});

		this.initialUpdate = mungedBindings.map(binding => binding.initialUpdate).filter(Boolean).join('\n');

		const this_binding = this.bindings.find(b => b.node.name === 'this');
		if (this_binding) {
			const name = renderer.component.getUniqueName(`${this.var}_binding`);
			renderer.component.declarations.push(name);
			renderer.component.template_references.add(name);

			const { handler, object } = this_binding.munge(block);

			renderer.component.partly_hoisted.push(deindent`
				function ${name}($$node) {
					${handler.mutation}
					$$invalidate('${object}', ${object});
				}
			`);

			block.builders.mount.addLine(`@add_binding_callback(() => ctx.${name}(${this.var}));`);
			block.builders.destroy.addLine(`ctx.${name}(null);`);
		}
	}

	addAttributes(block: Block) {
		if (this.node.attributes.find(attr => attr.type === 'Spread')) {
			this.addSpreadAttributes(block);
			return;
		}

		this.attributes.forEach((attribute: Attribute) => {
			if (attribute.node.name === 'class' && attribute.node.isDynamic) {
				this.classDependencies.push(...attribute.node.dependencies);
			}
import Binding from '../../../nodes/Binding';
import ElementWrapper from '.';
import { dimensions } from '../../../../utils/patterns';
import getObject from '../../../../utils/getObject';
import Block from '../../Block';
import Node from '../../../nodes/shared/Node';
import Renderer from '../../Renderer';
import flattenReference from '../../../../utils/flattenReference';
import { get_tail } from '../../../../utils/get_tail_snippet';

// TODO this should live in a specific binding
const readOnlyMediaAttributes = new Set([
	'duration',
	'buffered',
	'seekable',
	'played'
]);

export default class BindingWrapper {
	node: Binding;
	parent: ElementWrapper;

	object: string;
	handler: any; // TODO
	updateDom: string;
	initialUpdate: string;
	needsLock: boolean;
	updateCondition: string;

	constructor(block: Block, node: Binding, parent: ElementWrapper) {
		this.node = node;
		this.parent = parent;

		const { dynamic_dependencies } = this.node.expression;

		block.addDependencies(dynamic_dependencies);

		// TODO does this also apply to e.g. `<input type='checkbox' bind:group='foo'>`?
		if (parent.node.name === 'select') {
			parent.selectBindingDependencies = dynamic_dependencies;
			dynamic_dependencies.forEach((prop: string) => {
				parent.renderer.component.indirectDependencies.set(prop, new Set());
			});
		}

		if (node.isContextual) {
			// we need to ensure that the each block creates a context including
			// the list and the index, if they're not otherwise referenced
			const { name } = getObject(this.node.expression.node);
			const eachBlock = block.contextOwners.get(name);

			eachBlock.hasBinding = true;
		}
	}

	isReadOnlyMediaAttribute() {
		return readOnlyMediaAttributes.has(this.node.name);
	}

	munge(block: Block) {
		const { parent } = this;
		const { renderer } = parent;

		const needsLock = (
			parent.node.name !== 'input' ||
			!/radio|checkbox|range|color/.test(parent.node.getStaticAttributeValue('type'))
		);

		const isReadOnly = (
			(parent.node.isMediaNode() && readOnlyMediaAttributes.has(this.node.name)) ||
			dimensions.test(this.node.name)
		);

		let updateConditions: string[] = [];

		const { name } = getObject(this.node.expression.node);

		const snippet = this.node.expression.render();

		// TODO unfortunate code is necessary because we need to use `ctx`
		// inside the fragment, but not inside the <script>
		const contextless_snippet = this.parent.renderer.component.source.slice(this.node.expression.node.start, this.node.expression.node.end);

		// special case: if you have e.g. `<input type=checkbox bind:checked=selected.done>`
		// and `selected` is an object chosen with a <select>, then when `checked` changes,
		// we need to tell the component to update all the values `selected` might be
		// pointing to
		// TODO should this happen in preprocess?
		const dependencies = new Set(this.node.expression.dependencies);

		this.node.expression.dependencies.forEach((prop: string) => {
			const indirectDependencies = renderer.component.indirectDependencies.get(prop);
			if (indirectDependencies) {
				indirectDependencies.forEach(indirectDependency => {
					dependencies.add(indirectDependency);
				});
			}
		});

		// view to model
		const valueFromDom = getValueFromDom(renderer, this.parent, this);
		const handler = getEventHandler(this, renderer, block, name, contextless_snippet, valueFromDom);

		// model to view
		let updateDom = getDomUpdater(parent, this, snippet);
		let initialUpdate = updateDom;

		// special cases
		if (this.node.name === 'group') {
			const bindingGroup = getBindingGroup(renderer, this.node.expression.node);

			block.builders.hydrate.addLine(
				`(#component.$$.binding_groups[${bindingGroup}] || (#component.$$.binding_groups[${bindingGroup}] = [])).push(${parent.var});`
			);

			block.builders.destroy.addLine(
				`#component.$$.binding_groups[${bindingGroup}].splice(#component.$$.binding_groups[${bindingGroup}].indexOf(${parent.var}), 1);`
			);
		}

		if (this.node.name === 'currentTime' || this.node.name === 'volume') {
			updateConditions.push(`!isNaN(${snippet})`);

			if (this.node.name === 'currentTime') initialUpdate = null;
		}

		if (this.node.name === 'paused') {
			// this is necessary to prevent audio restarting by itself
			const last = block.getUniqueName(`${parent.var}_is_paused`);
			block.addVariable(last, 'true');

			updateConditions.push(`${last} !== (${last} = ${snippet})`);
			updateDom = `${parent.var}[${last} ? "pause" : "play"]();`;
			initialUpdate = null;
		}

		// bind:offsetWidth and bind:offsetHeight
		if (dimensions.test(this.node.name)) {
			initialUpdate = null;
			updateDom = null;
		}

		const dependencyArray = [...this.node.expression.dynamic_dependencies]

		if (dependencyArray.length === 1) {
			updateConditions.push(`changed.${dependencyArray[0]}`)
		} else if (dependencyArray.length > 1) {
			updateConditions.push(
				`(${dependencyArray.map(prop => `changed.${prop}`).join(' || ')})`
			)
		}

		return {
			name: this.node.name,
			object: name,
			handler,
			snippet,
			usesContext: handler.usesContext,
			updateDom: updateDom,
			initialUpdate: initialUpdate,
			needsLock: !isReadOnly && needsLock,
			updateCondition: updateConditions.length ? updateConditions.join(' && ') : undefined,
			isReadOnlyMediaAttribute: this.isReadOnlyMediaAttribute(),
			dependencies,
			contextual_dependencies: this.node.expression.contextual_dependencies
		};
	}
}

function getDomUpdater(
	element: ElementWrapper,
	binding: BindingWrapper,
	snippet: string
) {
	const { node } = element;

	if (binding.isReadOnlyMediaAttribute()) {
		return null;
	}

	if (binding.node.name === 'this') {
		return null;
	}

	if (node.name === 'select') {
		return node.getStaticAttributeValue('multiple') === true ?
			`@selectOptions(${element.var}, ${snippet})` :
			`@selectOption(${element.var}, ${snippet})`;
	}

	if (binding.node.name === 'group') {
		const type = node.getStaticAttributeValue('type');

		const condition = type === 'checkbox'
			? `~${snippet}.indexOf(${element.var}.__value)`
			: `${element.var}.__value === ${snippet}`;

		return `${element.var}.checked = ${condition};`
	}

	return `${element.var}.${binding.node.name} = ${snippet};`;
}

function getBindingGroup(renderer: Renderer, value: Node) {
	const { parts } = flattenReference(value); // TODO handle cases involving computed member expressions
	const keypath = parts.join('.');

	// TODO handle contextual bindings — `keypath` should include unique ID of
	// each block that provides context
	let index = renderer.bindingGroups.indexOf(keypath);
	if (index === -1) {
		index = renderer.bindingGroups.length;
		renderer.bindingGroups.push(keypath);
	}

	return index;
}

function getEventHandler(
	binding: BindingWrapper,
	renderer: Renderer,
	block: Block,
	name: string,
	snippet: string,
	value: string
) {
	if (binding.node.isContextual) {
		let tail = '';
		if (binding.node.expression.node.type === 'MemberExpression') {
			const { start, end } = get_tail(binding.node.expression.node);
			tail = renderer.component.source.slice(start, end);
		}

		const { object, property, snippet } = block.bindings.get(name)();

		return {
			usesContext: true,
			mutation: `${snippet}${tail} = ${value};`,
			contextual_dependencies: new Set([object, property])
		};
	}

	if (binding.node.expression.node.type === 'MemberExpression') {
		return {
			usesContext: false,
			mutation: `${snippet} = ${value};`,
			contextual_dependencies: new Set()
		};
	}

	return {
		usesContext: false,
		mutation: `${snippet} = ${value};`,
		contextual_dependencies: new Set()
	};
}

function getValueFromDom(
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
		return node.getStaticAttributeValue('multiple') === true ?
			`@selectMultipleValue(this)` :
			`@selectValue(this)`;
	}

	const type = node.getStaticAttributeValue('type');

	// <input type='checkbox' bind:group='foo'>
	if (name === 'group') {
		const bindingGroup = getBindingGroup(renderer, binding.node.expression.node);
		if (type === 'checkbox') {
			return `@getBindingGroupValue($$self.$$.binding_groups[${bindingGroup}])`;
		}

		return `this.__value`;
	}

	// <input type='range|number' bind:value>
	if (type === 'range' || type === 'number') {
		return `@toNumber(this.${name})`;
	}

	if ((name === 'buffered' || name === 'seekable' || name === 'played')) {
		return `@timeRangesToArray(this.${name})`
	}

	// everything else
	return `this.${name}`;
}
~~~

#### 9. bash

~~~
cd /testbed; cat src/compile/render-dom/wrappers/shared/addActions.ts src/compile/render-dom/wrappers/shared/addEventHandlers.ts src/compile/nodes/EventHandler.ts; sed -n 285,420p src/compile/nodes/shared/Expression.ts; sed -n 20,125p src/compile/render-dom/wrappers/EachBlock.ts
~~~

**Result 9**

~~~
exit code 0, 0.2s
import Renderer from '../../Renderer';
import Block from '../../Block';
import Action from '../../../nodes/Action';
import Component from '../../../Component';

export default function addActions(
	component: Component,
	block: Block,
	target: string,
	actions: Action[]
) {
	actions.forEach(action => {
		const { expression } = action;
		let snippet, dependencies;
		if (expression) {
			snippet = expression.render();
			dependencies = expression.dynamic_dependencies;

			expression.declarations.forEach(declaration => {
				block.builders.init.addBlock(declaration);
			});
		}

		const name = block.getUniqueName(
			`${action.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_action`
		);

		block.addVariable(name);
		const fn = component.imported_declarations.has(action.name) || component.hoistable_names.has(action.name)
			? action.name
			: `ctx.${action.name}`;

		component.template_references.add(action.name);

		block.builders.mount.addLine(
			`${name} = ${fn}.call(null, ${target}${snippet ? `, ${snippet}` : ''}) || {};`
		);

		if (dependencies && dependencies.size > 0) {
			let conditional = `typeof ${name}.update === 'function' && `;
			const deps = [...dependencies].map(dependency => `changed.${dependency}`).join(' || ');
			conditional += dependencies.size > 1 ? `(${deps})` : deps;

			block.builders.update.addConditional(
				conditional,
				`${name}.update.call(null, ${snippet});`
			);
		}

		block.builders.destroy.addLine(
			`if (${name} && typeof ${name}.destroy === 'function') ${name}.destroy();`
		);
	});
}import Block from '../../Block';
import EventHandler from '../../../nodes/EventHandler';

export default function addEventHandlers(
	block: Block,
	target: string,
	handlers: EventHandler[]
) {
	handlers.forEach(handler => {
		let snippet = handler.render();
		if (handler.modifiers.has('preventDefault')) snippet = `@preventDefault(${snippet})`;
		if (handler.modifiers.has('stopPropagation')) snippet = `@stopPropagation(${snippet})`;

		const opts = ['passive', 'once', 'capture'].filter(mod => handler.modifiers.has(mod));

		if (opts.length) {
			const optString = (opts.length === 1 && opts[0] === 'capture')
				? 'true'
				: `{ ${opts.map(opt => `${opt}: true`).join(', ')} }`;

			block.event_listeners.push(
				`@addListener(${target}, "${handler.name}", ${snippet}, ${optString})`
			);
		} else {
			block.event_listeners.push(
				`@addListener(${target}, "${handler.name}", ${snippet})`
			);
		}

		if (handler.expression) {
			handler.expression.declarations.forEach(declaration => {
				block.builders.init.addBlock(declaration);
			});
		}
	});
}import Node from './shared/Node';
import Expression from './shared/Expression';
import Component from '../Component';
import deindent from '../../utils/deindent';

export default class EventHandler extends Node {
	name: string;
	modifiers: Set<string>;
	expression: Expression;
	handler_name: string;
	usesContext: boolean;

	constructor(component: Component, parent, template_scope, info) {
		super(component, parent, template_scope, info);

		this.name = info.name;
		this.modifiers = new Set(info.modifiers);

		if (info.expression) {
			this.expression = new Expression(component, this, template_scope, info.expression);
			this.usesContext = this.expression.usesContext;
		} else {
			const name = component.getUniqueName(`${this.name}_handler`);
			component.declarations.push(name);

			component.partly_hoisted.push(deindent`
				function ${name}(event) {
					@bubble($$self, event);
				}
			`);

			this.handler_name = name;
		}
	}

	render() {
		if (this.expression) return this.expression.render();

		this.component.template_references.add(this.handler_name);
		return `ctx.${this.handler_name}`;
	}
}						function_expression = node;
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
						? [`{ ${[...contextual_dependencies].join(', ')} }`]
						: [];

					let original_params;

					if (node.params.length > 0) {
						original_params = code.slice(node.params[0].start, node.params[node.params.length - 1].end);
						args.push(original_params);
					}

					let body = code.slice(node.body.start, node.body.end).trim();
					if (node.body.type !== 'BlockStatement') {
						if (pending_assignments.size > 0) {
							const insert = [...pending_assignments].map(name => `$$invalidate('${name}', ${name})`).join('; ');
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
					}

					else if (contextual_dependencies.size === 0) {
						// function can be hoisted inside the component init
						component.partly_hoisted.push(fn);
						component.declarations.push(name);
						component.template_references.add(name);
						code.overwrite(node.start, node.end, `ctx.${name}`);
					}

					else {
						// we need a combo block/init recipe
						component.partly_hoisted.push(fn);
						component.declarations.push(name);
						component.template_references.add(name);
						code.overwrite(node.start, node.end, name);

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
							[...pending_assignments].map(name => `$$invalidate('${name}', ${name})`).join('; ')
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

		return this.rendered = `[✂${this.node.start}-${this.node.end}✂]`;
	}
}

function get_function_name(node, parent) {
	if (parent.type === 'EventHandler') {
		return `${parent.name}_handler`;
	}

	if (parent.type === 'Action') {
		return `${parent.name}_function`;
	}

		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: ElseBlock,
		stripWhitespace: boolean,
		nextSibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.block = block.child({
			comment: createDebuggingComment(node, this.renderer.component),
			name: this.renderer.component.getUniqueName(`create_else_block`)
		});

		this.fragment = new FragmentWrapper(
			renderer,
			this.block,
			this.node.children,
			parent,
			stripWhitespace,
			nextSibling
		);

		this.isDynamic = this.block.dependencies.size > 0;
		if (this.isDynamic) {
			// TODO this can't be right
			this.block.hasUpdateMethod = true;
		}
	}
}

export default class EachBlockWrapper extends Wrapper {
	block: Block;
	node: EachBlock;
	fragment: FragmentWrapper;
	else?: ElseBlockWrapper;
	vars: {
		anchor: string;
		create_each_block: string;
		each_block_value: string;
		get_each_context: string;
		iterations: string;
		length: string;
		mountOrIntro: string;
	}

	contextProps: string[];
	indexName: string;

	var = 'each';
	hasBinding = false;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: EachBlock,
		stripWhitespace: boolean,
		nextSibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.cannotUseInnerHTML();

		const { dynamic_dependencies } = node.expression;
		block.addDependencies(dynamic_dependencies);

		this.block = block.child({
			comment: createDebuggingComment(this.node, this.renderer.component),
			name: renderer.component.getUniqueName('create_each_block'),
			key: <string>node.key, // TODO...

			bindings: new Map(block.bindings),
			contextOwners: new Map(block.contextOwners)
		});

		// TODO this seems messy
		this.block.hasAnimation = this.node.hasAnimation;

		this.indexName = this.node.index || renderer.component.getUniqueName(`${this.node.context}_index`);

		node.contexts.forEach(prop => {
			this.block.contextOwners.set(prop.key.name, this);

			// TODO this doesn't feel great
			this.block.bindings.set(prop.key.name, () => ({
				object: this.vars.each_block_value,
				property: this.indexName,
				snippet: `${this.vars.each_block_value}[${this.indexName}]${prop.tail}`
			}));
		});

		if (this.node.index) {
			this.block.getUniqueName(this.node.index); // this prevents name collisions (#1254)
		}

		renderer.blocks.push(this.block);

		this.fragment = new FragmentWrapper(renderer, this.block, node.children, this, stripWhitespace, nextSibling);

		if (this.node.else) {
			this.else = new ElseBlockWrapper(
				renderer,
				block,
				this,
				this.node.else,
				stripWhitespace,

~~~

#### 10. bash

~~~
{
 "command": "cd /testbed; (npm run build && npx mocha --opts mocha.opts) > /tmp/base.log 2>&1; grep -nE \"passing|failing|pending\" /tmp/base.log; grep -nE \"^  +[0-9]+\\) \" /tmp/base.log | head -60; git status --short; grep -rlE \"_handler|onwindow|onlinestatus\" test/js/samples test/cli; cat test/runtime/samples/binding-input-text-contextual/*",
 "timeout_s": 600
}
~~~

**Result 10**

~~~
exit code 0, 109.3s
1934:  1622 passing (2m)
1935:  51 pending
1936:  11 failing
141:    1) custom-method
142:    2) escaped-css
143:    3) html
144:    4) html-slots
146:    5) new
147:    6) new-styled
148:    7) no-missing-prop-warnings
149:    8) oncreate
150:    9) props
604:    10) binding-select
605:    11) binding-select (with hydration)
1938:  1) custom-elements
1944:  2) custom-elements
1950:  3) custom-elements
1956:  4) custom-elements
1962:  5) custom-elements
1968:  6) custom-elements
1974:  7) custom-elements
1980:  8) custom-elements
1986:  9) custom-elements
1992:  10) runtime
2014:  11) runtime
 M package-lock.json
 M package.json
test/js/samples/input-range/expected.js
test/js/samples/input-range/_actual.js
test/js/samples/window-binding-scroll/expected.js
test/js/samples/window-binding-scroll/_actual.js
test/js/samples/media-bindings/expected.js
test/js/samples/media-bindings/_actual.js
test/js/samples/instrumentation-template-x-equals-x/expected.js
test/js/samples/instrumentation-template-x-equals-x/_actual.js
test/js/samples/bind-width-height/expected.js
test/js/samples/bind-width-height/_actual.js
test/js/samples/instrumentation-template-if-no-block/expected.js
test/js/samples/instrumentation-template-if-no-block/_actual.js
test/js/samples/input-without-blowback-guard/expected.js
test/js/samples/input-without-blowback-guard/_actual.js
test/js/samples/input-files/expected.js
test/js/samples/input-files/_actual.js
test/cli/samples/dir/expected/Main.js
test/cli/samples/dir/expected/Widget.js
test/cli/samples/custom-element/expected/Main.js
test/cli/samples/basic/expected/Main.js
test/cli/samples/globals/expected/Main.js
test/cli/samples/sourcemap-inline/expected/Main.js
test/cli/samples/dev/expected/Main.js
test/cli/samples/dir-subdir/expected/Main.js
test/cli/samples/dir-subdir/expected/widget/Widget.js
test/cli/samples/sourcemap/expected/Main.js
test/cli/samples/dir-sourcemap/expected/Main.js
test/cli/samples/dir-sourcemap/expected/Widget.js
test/cli/samples/store/expected/Main.js
export default {
	props: {
		items: ['one', 'two', 'three'],
	},

	html: `
		<div>
			<input><p>one</p>
		</div>
		<div>
			<input><p>two</p>
		</div>
		<div>
			<input><p>three</p>
		</div>
	`,

	ssrHtml: `
		<div>
			<input value=one><p>one</p>
		</div>
		<div>
			<input value=two><p>two</p>
		</div>
		<div>
			<input value=three><p>three</p>
		</div>
	`,

	async test({ assert, component, target, window }) {
		const inputs = [...target.querySelectorAll('input')];
		const items = component.items;
		const event = new window.Event('input');

		assert.equal(inputs[0].value, 'one');

		inputs[1].value = 'four';
		await inputs[1].dispatchEvent(event);

		assert.equal(items[1], 'four');
		assert.htmlEqual(target.innerHTML, `
			<div>
				<input><p>one</p>
			</div>
			<div>
				<input><p>four</p>
			</div>
			<div>
				<input><p>three</p>
			</div>
		`);

		items[2] = 'five';

		component.items = items;
		assert.equal(inputs[2].value, 'five');
		assert.htmlEqual(target.innerHTML, `
			<div>
				<input><p>one</p>
			</div>
			<div>
				<input><p>four</p>
			</div>
			<div>
				<input><p>five</p>
			</div>
		`);
	},
};
{#each items as item}
	<div><input bind:value={item}><p>{item}</p></div>
{/each}
~~~

**Solver note**

~~~
The binding handler's name comes from `block.getUniqueName`, which is only unique within one block, so any two blocks can collide. I'm writing the tests first.


~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-text-contextual-deconflicted/main.html",
 "content": "<input bind:value={foo}>\n\n{#each bars as bar}\n\t<input bind:value={bar}>\n{/each}\n\n<p>{foo} {bars.join(' ')}</p>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/binding-input-text-contextual-deconflicted/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-text-contextual-deconflicted/_config.js",
 "content": "export default {\n\tprops: {\n\t\tfoo: 'a',\n\t\tbars: ['b', 'c']\n\t},\n\n\thtml: `\n\t\t<input><input><input>\n\t\t<p>a b c</p>\n\t`,\n\n\tssrHtml: `\n\t\t<input value=a><input value=b><input value=c>\n\t\t<p>a b c</p>\n\t`,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst inputs = target.querySelectorAll('input');\n\t\tconst p = target.querySelector('p');\n\t\tconst event = new window.Event('input');\n\n\t\tinputs[0].value = 'x';\n\t\tawait inputs[0].dispatchEvent(event);\n\t\tassert.equal(component.foo, 'x');\n\t\tassert.deepEqual(component.bars, ['b', 'c']);\n\t\tassert.equal(p.innerHTML, 'x b c');\n\n\t\tinputs[2].value = 'z';\n\t\tawait inputs[2].dispatchEvent(event);\n\t\tassert.equal(component.foo, 'x');\n\t\tassert.deepEqual(component.bars, ['b', 'z']);\n\t\tassert.equal(p.innerHTML, 'x b z');\n\n\t\tinputs[1].value = 'y';\n\t\tawait inputs[1].dispatchEvent(event);\n\t\tassert.equal(component.foo, 'x');\n\t\tassert.deepEqual(component.bars, ['y', 'z']);\n\t\tassert.equal(p.innerHTML, 'x y z');\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/binding-input-text-contextual-deconflicted/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-text-each-empty-deconflicted/main.html",
 "content": "<input bind:value={foo}>\n\n{#each [] as bar}\n\t<input bind:value={bar}>\n{/each}\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/binding-input-text-each-empty-deconflicted/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-input-text-each-empty-deconflicted/_config.js",
 "content": "export default {\n\tprops: {\n\t\tfoo: 'a'\n\t},\n\n\thtml: `<input>`,\n\n\tssrHtml: `<input value=a>`,\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst input = target.querySelector('input');\n\t\tassert.equal(input.value, 'a');\n\n\t\tinput.value = 'b';\n\t\tawait input.dispatchEvent(new window.Event('input'));\n\t\tassert.equal(component.foo, 'b');\n\t}\n};\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/binding-input-text-each-empty-deconflicted/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-handlers-deconflicted-across-blocks/main.html",
 "content": "{#if visible}\n\t<input bind:value={a}>\n\t<input type=\"checkbox\" bind:checked={b}>\n\t<input type=\"range\" bind:value={c}>\n\t<textarea bind:value={d}></textarea>\n{/if}\n\n{#if visible}\n\t<input bind:value={e}>\n\t<input type=\"checkbox\" bind:checked={f}>\n\t<input type=\"range\" bind:value={g}>\n\t<textarea bind:value={h}></textarea>\n{/if}\n\n{#each xs as x}\n\t<input class=\"x\" bind:value={x.v}>\n{/each}\n\n{#each ys as y}\n\t<input class=\"y\" bind:value={y.v}>\n{/each}\n"
}
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/binding-handlers-deconflicted-across-blocks/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/runtime/samples/binding-handlers-deconflicted-across-blocks/_config.js",
 "content": "export default {\n\t'skip-ssr': true,\n\n\tprops: {\n\t\tvisible: true,\n\t\ta: 'a',\n\t\tb: false,\n\t\tc: 1,\n\t\td: 'd',\n\t\te: 'e',\n\t\tf: false,\n\t\tg: 2,\n\t\th: 'h',\n\t\txs: [{ v: 'x' }],\n\t\tys: [{ v: 'y' }]\n\t},\n\n\tasync test({ assert, component, target, window }) {\n\t\tconst state = () => {\n\t\t\tconst { a, b, c, d, e, f, g, h, xs, ys } = component;\n\t\t\treturn [a, b, c, d, e, f, g, h, xs[0].v, ys[0].v];\n\t\t};\n\n\t\tconst expected = ['a', false, 1, 'd', 'e', false, 2, 'h', 'x', 'y'];\n\t\tassert.deepEqual(state(), expected);\n\n\t\tconst fields = target.querySelectorAll('input, textarea');\n\t\tassert.equal(fields.length, expected.length);\n\n\t\t// each control must update its own value, and nothing else\n\t\tfor (let i = 0; i < fields.length; i += 1) {\n\t\t\tconst field = fields[i];\n\n\t\t\tif (field.type === 'checkbox') {\n\t\t\t\tfield.checked = true;\n\t\t\t\texpected[i] = true;\n\t\t\t\tawait field.dispatchEvent(new window.Event('change'));\n\t\t\t} else {\n\t\t\t\tfield.value = String(10 + i);\n\t\t\t\texpected[i] = field.type === 'range' ? 10 + i : String(10 + i);\n\t\t\t\tawait field.dispatchEvent(new window.Event('input'));\n\t\t\t}\n\n\t\t\tassert.deepEqual(state(), expected);\n\t\t}\n\t}\n};\n"
}
~~~

**Result 16**

~~~
Created /testbed/test/runtime/samples/binding-handlers-deconflicted-across-blocks/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; grep -rn \"skip-ssr\" test/*/index.js; npx mocha --opts mocha.opts -g \"deconflicted\" 2>&1 | grep -vE \"^\\s+at \" | grep -E \"✓|[0-9]+\\)|passing|failing|Error\" ; git status --short",
 "timeout_s": 300
}
~~~

**Result 17**

~~~
exit code 0, 4.9s
(node:443) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/globrex/package.json' of 'src/index.js'. Please either fix that or report it to the module author
(node:443) Warning: Accessing non-existent property 'cat' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'cd' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'chmod' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'cp' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'dirs' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'pushd' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'popd' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'echo' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'tempdir' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'pwd' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'exec' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'ls' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'find' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'grep' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'head' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'ln' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'mkdir' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'rm' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'mv' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'sed' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'set' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'sort' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'tail' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'test' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'to' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'toEnd' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'touch' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'uniq' of module exports inside circular dependency
(node:443) Warning: Accessing non-existent property 'which' of module exports inside circular dependency
   22: // (1:0) {#if visible}
   77:                 detachNode(input0);
   78:                 detachNode(text0);
   79:                 detachNode(input1);
   80:                 detachNode(text1);
   81:                 detachNode(input2);
   82:                 detachNode(text2);
   91: // (8:0) {#if visible}
  146:                 detachNode(input0);
  147:                 detachNode(text0);
  148:                 detachNode(input1);
  149:                 detachNode(text1);
  150:                 detachNode(input2);
  151:                 detachNode(text2);
  160: // (15:0) {#each xs as x}
  196: // (19:0) {#each ys as y}
  243:     for (var i = 0; i < each0_value.length; i += 1) {
  251:     for (var i = 0; i < each1_value.length; i += 1) {
  257:             if (if_block0) if_block0.c();
  259:             if (if_block1) if_block1.c();
  262:             for (var i = 0; i < each0_blocks.length; i += 1) {
  268:             for (var i = 0; i < each1_blocks.length; i += 1) {
  276:             if (if_block0) if_block0.m(target, anchor);
  278:             if (if_block1) if_block1.m(target, anchor);
  281:             for (var i = 0; i < each0_blocks.length; i += 1) {
  287:             for (var i = 0; i < each1_blocks.length; i += 1) {
  297:                 if (if_block0) {
  302:                     if_block0.m(text0.parentNode, text0);
  304:             } else if (if_block0) {
  305:                 if_block0.d(1);
  310:                 if (if_block1) {
  315:                     if_block1.m(text1.parentNode, text1);
  317:             } else if (if_block1) {
  318:                 if_block1.d(1);
  325:                 for (var i = 0; i < each0_value.length; i += 1) {
  333:                         each0_blocks[i].m(text2.parentNode, text2);
  337:                 for (; i < each0_blocks.length; i += 1) {
  338:                     each0_blocks[i].d(1);
  346:                 for (var i = 0; i < each1_value.length; i += 1) {
  358:                 for (; i < each1_blocks.length; i += 1) {
  359:                     each1_blocks[i].d(1);
  373:             if (if_block0) if_block0.d(detach);
  375:                 detachNode(text0);
  378:             if (if_block1) if_block1.d(detach);
  380:                 detachNode(text1);
  386:                 detachNode(text2);
    1) binding-handlers-deconflicted-across-blocks
    2) binding-handlers-deconflicted-across-blocks (with hydration)
   14: // (3:0) {#each bars as bar}
   56:     for (var i = 0; i < each_value.length; i += 1) {
   65:             for (var i = 0; i < each_blocks.length; i += 1) {
   84:             for (var i = 0; i < each_blocks.length; i += 1) {
   90:             append(p, text2);
   91:             append(p, text3);
   92:             append(p, text4);
  102:                 for (var i = 0; i < each_value.length; i += 1) {
  110:                         each_blocks[i].m(text1.parentNode, text1);
  114:                 for (; i < each_blocks.length; i += 1) {
  115:                     each_blocks[i].d(1);
  139:                 detachNode(text0);
  145:                 detachNode(text1);
    3) binding-input-text-contextual-deconflicted
    4) binding-input-text-contextual-deconflicted (with hydration)
    ✓ binding-input-text-deconflicted  (43ms)
    ✓ binding-input-text-deconflicted (with hydration)
   14: // (3:0) {#each [] as bar}
   56:     for (var i = 0; i < each_value.length; i += 1) {
   65:             for (var i = 0; i < each_blocks.length; i += 1) {
   80:             for (var i = 0; i < each_blocks.length; i += 1) {
    5) binding-input-text-each-empty-deconflicted
    6) binding-input-text-each-empty-deconflicted (with hydration)
    ✓ component-name-deconflicted
    ✓ component-name-deconflicted (with hydration)
    ✓ event-handler-each-deconflicted  (41ms)
    ✓ event-handler-each-deconflicted (with hydration)
    ✓ names-deconflicted
    ✓ names-deconflicted (with hydration)
    ✓ names-deconflicted-nested
    ✓ names-deconflicted-nested (with hydration)
    ✓ reactive-values-deconflicted
    ✓ reactive-values-deconflicted (with hydration)
    ✓ state-deconflicted
    ✓ state-deconflicted (with hydration)
    ✓ binding-handlers-deconflicted-across-blocks
    ✓ binding-input-text-contextual-deconflicted
    ✓ binding-input-text-deconflicted
    ✓ binding-input-text-each-empty-deconflicted
    ✓ component-name-deconflicted
    ✓ event-handler-each-deconflicted
    ✓ names-deconflicted
    ✓ names-deconflicted-nested
    ✓ reactive-values-deconflicted
    ✓ state-deconflicted
  24 passing (773ms)
  6 failing
  1) runtime
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
  2) runtime
     Error: skipping test, already failed
  3) runtime
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'a' == 'x'
  4) runtime
     Error: skipping test, already failed
  5) runtime
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'a' == 'b'
  6) runtime
     Error: skipping test, already failed
 M package-lock.json
 M package.json
?? test/runtime/samples/binding-handlers-deconflicted-across-blocks/
?? test/runtime/samples/binding-input-text-contextual-deconflicted/
?? test/runtime/samples/binding-input-text-each-empty-deconflicted/

~~~

**Assistant**

~~~
All three fail for the reason in the issue. Next, the fix: take the name from the component, as `bind:this` and component bindings already do.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/compile/render-dom/wrappers/Element/index.ts",
 "old": "\t\t\tconst handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);",
 "new": "\t\t\t// the handler is declared in the component's instance scope, which is shared\n\t\t\t// between blocks, so its name must be unique within the component\n\t\t\tconst handler = renderer.component.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);"
}
~~~

**Result 18**

~~~
Edited /testbed/src/compile/render-dom/wrappers/Element/index.ts (1 replacement(s)).
~~~

#### 19. bash

~~~
{
 "command": "cd /testbed; (npm run build && npx mocha --opts mocha.opts) > /tmp/new.log 2>&1; grep -nE \"passing|failing|pending\" /tmp/new.log; grep -E \"^  +[0-9]+\\) \" /tmp/new.log | head -60; grep -E \"deconflicted\" /tmp/new.log | grep ✓; git status --short\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler.js');\nconsole.log(s.compile('<input bind:value={foo}>\\n\\n{#each [] as bar}\\n\\t<input bind:value={bar}>\\n{/each}').js.code)\nE\nnode /tmp/t.js | grep -n \"_handler\"",
 "timeout_s": 600
}
~~~

**Result 19**

~~~
exit code 0, 118.0s
1943:  1631 passing (2m)
1944:  51 pending
1945:  11 failing
    1) custom-method
    2) escaped-css
    3) html
    4) html-slots
    5) new
    6) new-styled
    7) no-missing-prop-warnings
    8) oncreate
    9) props
    10) binding-select
    11) binding-select (with hydration)
  1) custom-elements
  2) custom-elements
  3) custom-elements
  4) custom-elements
  5) custom-elements
  6) custom-elements
  7) custom-elements
  8) custom-elements
  9) custom-elements
  10) runtime
  11) runtime
    ✓ binding-handlers-deconflicted-across-blocks  (39ms)
    ✓ binding-handlers-deconflicted-across-blocks (with hydration)
    ✓ binding-input-text-contextual-deconflicted
    ✓ binding-input-text-contextual-deconflicted (with hydration)
    ✓ binding-input-text-deconflicted
    ✓ binding-input-text-deconflicted (with hydration)
    ✓ binding-input-text-each-empty-deconflicted
    ✓ binding-input-text-each-empty-deconflicted (with hydration)
    ✓ component-name-deconflicted
    ✓ component-name-deconflicted (with hydration)
    ✓ event-handler-each-deconflicted
    ✓ event-handler-each-deconflicted (with hydration)
    ✓ names-deconflicted
    ✓ names-deconflicted (with hydration)
    ✓ names-deconflicted-nested
    ✓ names-deconflicted-nested (with hydration)
    ✓ reactive-values-deconflicted
    ✓ reactive-values-deconflicted (with hydration)
    ✓ state-deconflicted
    ✓ state-deconflicted (with hydration)
    ✓ binding-handlers-deconflicted-across-blocks
    ✓ binding-input-text-contextual-deconflicted
    ✓ binding-input-text-deconflicted
    ✓ binding-input-text-each-empty-deconflicted
    ✓ component-name-deconflicted
    ✓ event-handler-each-deconflicted
    ✓ names-deconflicted
    ✓ names-deconflicted-nested
    ✓ reactive-values-deconflicted
    ✓ state-deconflicted
 M package-lock.json
 M package.json
 M src/compile/render-dom/wrappers/Element/index.ts
?? test/runtime/samples/binding-handlers-deconflicted-across-blocks/
?? test/runtime/samples/binding-input-text-contextual-deconflicted/
?? test/runtime/samples/binding-input-text-each-empty-deconflicted/
16:	function input_input_handler_1() {
17:		ctx.input_input_handler_1.call(this, ctx);
23:			dispose = addListener(input, "input", input_input_handler_1);
68:			dispose = addListener(input, "input", ctx.input_input_handler);
117:	function input_input_handler() {
122:	function input_input_handler_1({ bar, each_value, bar_index }) {
132:		input_input_handler,
133:		input_input_handler_1

~~~

**Assistant**

~~~
The issue is fixed: every `bind:` handler on an element now gets a name that is unique across the whole component. The issue's example now compiles to `input_input_handler` for the outer input and `input_input_handler_1` for the one in the each block.

**Cause:** these handlers are all declared together in the component's instance function. Their names, though, were only checked for uniqueness within the block they came from. Any two blocks could clash, including two `{#if}` or two `{#each}` blocks side by side, and the later declaration silently replaced the earlier one.

**Fix:** one line in `src/compile/render-dom/wrappers/Element/index.ts` now takes the name from the component instead of the block. `bind:this` and component bindings already worked this way.

**Tests:** I added three runtime samples, which all failed before the fix and pass now, with and without hydration:
- **`binding-input-text-each-empty-deconflicted`**: the issue's exact markup.
- **`binding-input-text-contextual-deconflicted`**: the same markup with a filled list, checking that each input updates only its own value.
- **`binding-handlers-deconflicted-across-blocks`**: text, checkbox, range and textarea bindings in sibling `{#if}` blocks, plus text inputs in sibling `{#each}` blocks.

In the full suite, 1631 tests pass and 11 fail. The same 11 failed before my change: nine `custom-elements` tests and `binding-select` (with and without hydration).

**Separate problem, not changed:** the handler generated for `bind:currentTime` and `bind:played` on media elements refers to variables that only exist inside its block (the element itself and its animation frame). It looks broken for a different reason, so it probably deserves its own issue.
~~~

Session completed.
