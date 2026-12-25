# sveltejs__svelte-5875

Local evaluation result: resolved.

Submitted patch SHA-256: `fc6620c2304797a6ebc522873fbe48f50fb0280c5df597691d1515a49e0dbc4c`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short | head; head -20 CHANGELOG.md; cat src/compiler/parse/state/tag.ts; grep -rn "unique_names\|duplicate-attribute" src test | grep -v "tag.ts"; ls test/parser/samples test/validator/samples | grep -i "dupl\|action\|uniq\|attribute"; grep -n '"scripts"' -A25 package.json
~~~

**Result 1**

~~~
exit code 0, 0.7s
8180c5dd6 fix issue link in changelog
c758028cd -> v3.31.2
734257001 deconflict conextual action variable (#5839)
 M package-lock.json
 M package.json
# Svelte changelog

## 3.31.2

* Rework SSR store handling to subscribe and unsubscribe as in DOM mode ([#3375](https://github.com/sveltejs/svelte/issues/3375), [#3582](https://github.com/sveltejs/svelte/issues/3582), [#3636](https://github.com/sveltejs/svelte/issues/3636))
* Fix error when removing elements that are already transitioning out ([#5789](https://github.com/sveltejs/svelte/issues/5789), [#5808](https://github.com/sveltejs/svelte/issues/5808))
* Fix duplicate content race condition with `{#await}` blocks and out transitions ([#5815](https://github.com/sveltejs/svelte/issues/5815))
* Deconflict variable names used for contextual actions ([#5834](https://github.com/sveltejs/svelte/issues/5834))

## 3.31.1

* Fix scrolling of element with resize listener by making the `<iframe>` have `z-index: -1` ([#5448](https://github.com/sveltejs/svelte/issues/5448))
* Fix location of automatically declared reactive variables ([#5749](https://github.com/sveltejs/svelte/issues/5749))
* Warn when using `className` or `htmlFor` attributes ([#5777](https://github.com/sveltejs/svelte/issues/5777))
* Fix checkbox `bind:group` in keyed `{#each}` where the array can be reordered ([#5779](https://github.com/sveltejs/svelte/issues/5779))
* Fix checkbox `bind:group` in nested `{#each}` contexts ([#5811](https://github.com/sveltejs/svelte/issues/5811))
* Add graphics roles as known ARIA roles ([#5822](https://github.com/sveltejs/svelte/pull/5822))
* Fix local transitions if a parent has a cancelled outro transition ([#5829](https://github.com/sveltejs/svelte/issues/5829))
* Support `use:obj.some.deep.function` as actions ([#5844](https://github.com/sveltejs/svelte/issues/5844))

import read_expression from '../read/expression';
import read_script from '../read/script';
import read_style from '../read/style';
import { decode_character_references, closing_tag_omitted } from '../utils/html';
import { is_void } from '../../utils/names';
import { Parser } from '../index';
import { Directive, DirectiveType, TemplateNode, Text } from '../../interfaces';
import fuzzymatch from '../../utils/fuzzymatch';
import list from '../../utils/list';

// eslint-disable-next-line no-useless-escape
const valid_tag_name = /^\!?[a-zA-Z]{1,}:?[a-zA-Z0-9\-]*/;

const meta_tags = new Map([
	['svelte:head', 'Head'],
	['svelte:options', 'Options'],
	['svelte:window', 'Window'],
	['svelte:body', 'Body']
]);

const valid_meta_tags = Array.from(meta_tags.keys()).concat('svelte:self', 'svelte:component');

const specials = new Map([
	[
		'script',
		{
			read: read_script,
			property: 'js'
		}
	],
	[
		'style',
		{
			read: read_style,
			property: 'css'
		}
	]
]);

const SELF = /^svelte:self(?=[\s/>])/;
const COMPONENT = /^svelte:component(?=[\s/>])/;

function parent_is_head(stack) {
	let i = stack.length;
	while (i--) {
		const { type } = stack[i];
		if (type === 'Head') return true;
		if (type === 'Element' || type === 'InlineComponent') return false;
	}
	return false;
}

export default function tag(parser: Parser) {
	const start = parser.index++;

	let parent = parser.current();

	if (parser.eat('!--')) {
		const data = parser.read_until(/-->/);
		parser.eat('-->', true, 'comment was left open, expected -->');

		parser.current().children.push({
			start,
			end: parser.index,
			type: 'Comment',
			data
		});

		return;
	}

	const is_closing_tag = parser.eat('/');

	const name = read_tag_name(parser);

	if (meta_tags.has(name)) {
		const slug = meta_tags.get(name).toLowerCase();
		if (is_closing_tag) {
			if (
				(name === 'svelte:window' || name === 'svelte:body') &&
				parser.current().children.length
			) {
				parser.error({
					code: `invalid-${slug}-content`,
					message: `<${name}> cannot have children`
				}, parser.current().children[0].start);
			}
		} else {
			if (name in parser.meta_tags) {
				parser.error({
					code: `duplicate-${slug}`,
					message: `A component can only have one <${name}> tag`
				}, start);
			}

			if (parser.stack.length > 1) {
				parser.error({
					code: `invalid-${slug}-placement`,
					message: `<${name}> tags cannot be inside elements or blocks`
				}, start);
			}

			parser.meta_tags[name] = true;
		}
	}

	const type = meta_tags.has(name)
		? meta_tags.get(name)
		: (/[A-Z]/.test(name[0]) || name === 'svelte:self' || name === 'svelte:component') ? 'InlineComponent'
			: name === 'title' && parent_is_head(parser.stack) ? 'Title'
				: name === 'slot' && !parser.customElement ? 'Slot' : 'Element';

	const element: TemplateNode = {
		start,
		end: null, // filled in later
		type,
		name,
		attributes: [],
		children: []
	};

	parser.allow_whitespace();

	if (is_closing_tag) {
		if (is_void(name)) {
			parser.error({
				code: 'invalid-void-content',
				message: `<${name}> is a void element and cannot have children, or a closing tag`
			}, start);
		}

		parser.eat('>', true);

		// close any elements that don't have their own closing tags, e.g. <div><p></div>
		while (parent.name !== name) {
			if (parent.type !== 'Element') {
				const message = parser.last_auto_closed_tag && parser.last_auto_closed_tag.tag === name
					? `</${name}> attempted to close <${name}> that was already automatically closed by <${parser.last_auto_closed_tag.reason}>`
					: `</${name}> attempted to close an element that was not open`;
				parser.error({
					code: 'invalid-closing-tag',
					message
				}, start);
			}

			parent.end = start;
			parser.stack.pop();

			parent = parser.current();
		}

		parent.end = parser.index;
		parser.stack.pop();

		if (parser.last_auto_closed_tag && parser.stack.length < parser.last_auto_closed_tag.depth) {
			parser.last_auto_closed_tag = null;
		}

		return;
	} else if (closing_tag_omitted(parent.name, name)) {
		parent.end = start;
		parser.stack.pop();
		parser.last_auto_closed_tag = {
			tag: parent.name,
			rea
...[572 characters omitted]...
nt.attributes.splice(index, 1)[0];
		if (definition.value === true || definition.value.length !== 1 || definition.value[0].type === 'Text') {
			parser.error({
				code: 'invalid-component-definition',
				message: 'invalid component definition'
			}, definition.start);
		}

		element.expression = definition.value[0].expression;
	}

	// special cases – top-level <script> and <style>
	if (specials.has(name) && parser.stack.length === 1) {
		const special = specials.get(name);

		parser.eat('>', true);
		const content = special.read(parser, start, element.attributes);
		if (content) parser[special.property].push(content);
		return;
	}

	parser.current().children.push(element);

	const self_closing = parser.eat('/') || is_void(name);

	parser.eat('>', true);

	if (self_closing) {
		// don't push self-closing elements onto the stack
		element.end = parser.index;
	} else if (name === 'textarea') {
		// special case
		element.children = read_sequence(
			parser,
			() =>
				parser.template.slice(parser.index, parser.index + 11) === '</textarea>'
		);
		parser.read(/<\/textarea>/);
		element.end = parser.index;
	} else if (name === 'script' || name === 'style') {
		// special case
		const start = parser.index;
		const data = parser.read_until(new RegExp(`</${name}>`));
		const end = parser.index;
		element.children.push({ start, end, type: 'Text', data });
		parser.eat(`</${name}>`, true);
		element.end = parser.index;
	} else {
		parser.stack.push(element);
	}
}

function read_tag_name(parser: Parser) {
	const start = parser.index;

	if (parser.read(SELF)) {
		// check we're inside a block, otherwise this
		// will cause infinite recursion
		let i = parser.stack.length;
		let legal = false;

		while (i--) {
			const fragment = parser.stack[i];
			if (fragment.type === 'IfBlock' || fragment.type === 'EachBlock' || fragment.type === 'InlineComponent') {
				legal = true;
				break;
			}
		}

		if (!legal) {
			parser.error({
				code: 'invalid-self-placement',
				message: '<svelte:self> components can only exist inside {#if} blocks, {#each} blocks, or slots passed to components'
			}, start);
		}

		return 'svelte:self';
	}

	if (parser.read(COMPONENT)) return 'svelte:component';

	const name = parser.read_until(/(\s|\/|>)/);

	if (meta_tags.has(name)) return name;

	if (name.startsWith('svelte:')) {
		const match = fuzzymatch(name.slice(7), valid_meta_tags);

		let message = `Valid <svelte:...> tag names are ${list(valid_meta_tags)}`;
		if (match) message += ` (did you mean '${match}'?)`;

		parser.error({
			code: 'invalid-tag-name',
			message
		}, start);
	}

	if (!valid_tag_name.test(name)) {
		parser.error({
			code: 'invalid-tag-name',
			message: 'Expected valid tag name'
		}, start);
	}

	return name;
}

function read_attribute(parser: Parser, unique_names: Set<string>) {
	const start = parser.index;

	function check_unique(name: string) {
		if (unique_names.has(name)) {
			parser.error({
				code: 'duplicate-attribute',
				message: 'Attributes need to be unique'
			}, start);
		}
		unique_names.add(name);
	}

	if (parser.eat('{')) {
		parser.allow_whitespace();

		if (parser.eat('...')) {
			const expression = read_expression(parser);

			parser.allow_whitespace();
			parser.eat('}', true);

			return {
				start,
				end: parser.index,
				type: 'Spread',
				expression
			};
		} else {
			const value_start = parser.index;

			const name = parser.read_identifier();
			parser.allow_whitespace();
			parser.eat('}', true);

			check_unique(name);

			return {
				start,
				end: parser.index,
				type: 'Attribute',
				name,
				value: [{
					start: value_start,
					end: value_start + name.length,
					type: 'AttributeShorthand',
					expression: {
						start: value_start,
						end: value_start + name.length,
						type: 'Identifier',
						name
					}
				}]
			};
		}
	}

	// eslint-disable-next-line no-useless-escape
	const name = parser.read_until(/[\s=\/>"']/);
	if (!name) return null;

	let end = parser.index;

	parser.allow_whitespace();

	const colon_index = name.indexOf(':');
	const type = colon_index !== -1 && get_directive_type(name.slice(0, colon_index));

	let value: any[] | true = true;
	if (parser.eat('=')) {
		parser.allow_whitespace();
		value = read_attribute_value(parser);
		end = parser.index;
	} else if (parser.match_regex(/["']/)) {
		parser.error({
			code: 'unexpected-token',
			message: 'Expected ='
		}, parser.index);
	}

	if (type) {
		const [directive_name, ...modifiers] = name.slice(colon_index + 1).split('|');

		if (type === 'Binding' && directive_name !== 'this') {
			check_unique(directive_name);
		} else if (type !== 'EventHandler') {
			check_unique(name);
		}

		if (type === 'Ref') {
			parser.error({
				code: 'invalid-ref-directive',
				message: `The ref directive is no longer supported — use \`bind:this={${directive_name}}\` instead`
			}, start);
		}

		if (value[0]) {
			if ((value as any[]).length > 1 || value[0].type === 'Text') {
				parser.error({
					code: 'invalid-directive-value',
					message: 'Directive value must be a JavaScript expression enclosed in curly braces'
				}, value[0].start);
			}
		}

		const directive: Directive = {
			start,
			end,
			type,
			name: directive_name,
			modifiers,
			expression: (value[0] && value[0].expression) || null
		};

		if (type === 'Transition') {
			const direction = name.slice(0, colon_index);
			directive.intro = direction === 'in' || direction === 'transition';
			directive.outro = direction === 'out' || direction === 'transition';
		}

		if (!directive.expression && (type === 'Binding' || type === 'Class')) {
			directive.expression = {
				start: directive.start + colon_index + 1,
				end: directive.end,
				type: 'Identifier',
				name: directive.name
			} as any;
		}

		return directive;
	}

	check_unique(name);

	return {
		start,
		end,
		type: 'Attribute',
		name,
		value
	};
}

function get_directive_type(name: string): DirectiveType {
	if (name === 'use') return 'Action';
	if (name === 'animate') return 'Animation';
	if (name === 'bind') return 'Binding';
	if (name === 'class') return 'Class';
	if (name === 'on') return 'EventHandler';
	if (name === 'let') return 'Let';
	if (name === 'ref') return 'Ref';
	if (name === 'in' || name === 'out' || name === 'transition') return 'Transition';
}

function read_attribute_value(parser: Parser) {
	const quote_mark = parser.eat("'") ? "'" : parser.eat('"') ? '"' : null;

	const regex = (
		quote_mark === "'" ? /'/ :
			quote_mark === '"' ? /"/ :
				/(\/>|[\s"'=<>`])/
	);

	const value = read_sequence(parser, () => !!parser.match_regex(regex));

	if (quote_mark) parser.index += 1;
	return value;
}

function read_sequence(parser: Parser, done: () => boolean): TemplateNode[] {
	let current_chunk: Text = {
		start: parser.index,
		end: null,
		type: 'Text',
		raw: '',
		data: null
	};

	function flush() {
		if (current_chunk.raw) {
			current_chunk.data = decode_character_references(current_chunk.raw);
			current_chunk.end = parser.index;
			chunks.push(current_chunk);
		}
	}

	const chunks: TemplateNode[] = [];

	while (parser.index < parser.template.length) {
		const index = parser.index;

		if (done()) {
			flush();
			return chunks;
		} else if (parser.eat('{')) {
			flush();

			parser.allow_whitespace();
			const expression = read_expression(parser);
			parser.allow_whitespace();
			parser.eat('}', true);

			chunks.push({
				start: index,
				end: parser.index,
				type: 'MustacheTag',
				expression
			});

			current_chunk = {
				start: parser.index,
				end: null,
				type: 'Text',
				raw: '',
				data: null
			};
		} else {
			current_chunk.raw += parser.template[parser.index++];
		}
	}

	parser.error({
		code: 'unexpected-eof',
		message: 'Unexpected end of input'
	});
}
test/parser/samples/attribute-unique-error/error.json:2:	"code": "duplicate-attribute",
test/parser/samples/attribute-unique-binding-error/error.json:2:	"code": "duplicate-attribute",
test/parser/samples/attribute-unique-shorthand-error/error.json:2:	"code": "duplicate-attribute",
action
action-with-call
action-with-identifier
action-with-literal
attribute-containing-solidus
attribute-dynamic
attribute-dynamic-boolean
attribute-escaped
attribute-multiple
attribute-shorthand
attribute-static
attribute-static-boolean
attribute-unique-binding-error
attribute-unique-error
attribute-unique-shorthand-error
attribute-unquoted
attribute-with-whitespace
error-window-duplicate
action-invalid
action-object
action-on-component
animation-duplicate
attribute-expected-equals
attribute-invalid-name
attribute-invalid-name-2
attribute-invalid-name-3
attribute-invalid-name-4
attribute-invalid-name-5
component-slot-default-duplicate.skip
component-slot-dynamic-attribute
component-slot-named-duplicate.skip
slot-attribute-invalid
title-no-attributes
transition-duplicate-in
transition-duplicate-in-transition
transition-duplicate-out
transition-duplicate-out-transition
transition-duplicate-transition
transition-duplicate-transition-in
transition-duplicate-transition-out
63:  "scripts": {
64-    "test": "mocha",
65-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
66-    "quicktest": "mocha",
67-    "precoverage": "c8 mocha",
68-    "coverage": "c8 report --reporter=text-lcov > coverage.lcov && c8 report --reporter=html",
69-    "codecov": "codecov",
70-    "precodecov": "npm run coverage",
71-    "build": "rollup -c && npm run tsd",
72-    "prepare": "npm run build",
73-    "dev": "rollup -cw",
74-    "pretest": "npm run build",
75-    "posttest": "agadoo internal/index.mjs",
76-    "prepublishOnly": "npm run lint && PUBLISH=true npm test",
77-    "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
78-    "lint": "echo noop"
79-  },
80-  "repository": {
81-    "type": "git",
82-    "url": "https://github.com/sveltejs/svelte.git"
83-  },
84-  "keywords": [
85-    "UI",
86-    "framework",
87-    "templates",
88-    "templating"

~~~

#### 2. bash

~~~
ls test/runtime/samples | grep -i "action\|event-handler-mult\|transition-js-\(if\|dup\)\|class-"; git log --oneline -S"unique_names" -- src | cat; cat test/parser/index.ts; for d in test/parser/samples/error-*attr* test/parser/samples/attribute-unique* ; do echo "== $d"; head -50 $d/*; done; grep -rn "action" src/compiler --include=*.ts | head -60
~~~

**Result 2**

~~~
exit code 0, 0.9s
action
action-custom-event-handler
action-custom-event-handler-in-each
action-custom-event-handler-in-each-destructured
action-custom-event-handler-node-context
action-custom-event-handler-this
action-custom-event-handler-with-context
action-function
action-object
action-object-deep
action-receives-element-mounted
action-ternary-template
action-this
action-update
class-boolean
class-helper
class-in-each
class-shortcut
class-shortcut-with-class
class-with-attribute
class-with-dynamic-attribute
class-with-dynamic-attribute-and-spread
class-with-spread
class-with-spread-and-bind
deconflict-contextual-action
each-block-keyed-component-action
event-handler-multiple
prop-not-action
transition-js-if-block-bidi
transition-js-if-block-in-each-block-bidi
transition-js-if-block-in-each-block-bidi-2
transition-js-if-block-in-each-block-bidi-3
transition-js-if-block-intro
transition-js-if-block-intro-outro
transition-js-if-block-outro-timeout
transition-js-if-else-block-dynamic-outro
transition-js-if-else-block-intro
transition-js-if-else-block-not-dynamic-outro
transition-js-if-else-block-outro
transition-js-if-elseif-block-outro
transition-js-if-outro-unrelated-component-binding-update
transition-js-if-outro-unrelated-component-store-update
21d56c9ee Tidy up (#2252)
import * as assert from 'assert';
import * as fs from 'fs';
import { svelte, tryToLoadJson } from '../helpers';

describe('parse', () => {
	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo$/.test(dir);

		if (solo && process.env.CI) {
			throw new Error(
				`Forgot to remove '.solo' from test parser/samples/${dir}`
			);
		}

		const skip = !fs.existsSync(`${__dirname}/samples/${dir}/input.svelte`);

		(skip ? it.skip : solo ? it.only : it)(dir, () => {
			const options = tryToLoadJson(`${__dirname}/samples/${dir}/options.json`) || {};

			const input = fs.readFileSync(`${__dirname}/samples/${dir}/input.svelte`, 'utf-8').replace(/\s+$/, '').replace(/\r/g, '');
			const expectedOutput = tryToLoadJson(`${__dirname}/samples/${dir}/output.json`);
			const expectedError = tryToLoadJson(`${__dirname}/samples/${dir}/error.json`);

			try {
				const { ast } = svelte.compile(input, Object.assign(options, {
					generate: false
				}));

				fs.writeFileSync(`${__dirname}/samples/${dir}/_actual.json`, JSON.stringify(ast, null, '\t'));

				assert.deepEqual(ast.html, expectedOutput.html);
				assert.deepEqual(ast.css, expectedOutput.css);
				assert.deepEqual(ast.instance, expectedOutput.instance);
				assert.deepEqual(ast.module, expectedOutput.module);
			} catch (err) {
				if (err.name !== 'ParseError') throw err;
				if (!expectedError) throw err;
				const { code, message, pos, start } = err;
				try {
					assert.deepEqual({ code, message, pos, start }, expectedError);
				} catch (err2) {
					const e = err2.code === 'MODULE_NOT_FOUND' ? err : err2;
					throw e;
				}
			}
		});
	});
});
== test/parser/samples/error-*attr*
/usr/bin/head: cannot open 'test/parser/samples/error-*attr*/*' for reading: No such file or directory
== test/parser/samples/attribute-unique-binding-error
==> test/parser/samples/attribute-unique-binding-error/error.json <==
{
	"code": "duplicate-attribute",
	"message": "Attributes need to be unique",
	"start": {
		"line": 1,
		"column": 17,
		"character": 17
	},
	"pos": 17
}

==> test/parser/samples/attribute-unique-binding-error/input.svelte <==
<Widget foo={42} bind:foo/>== test/parser/samples/attribute-unique-error
==> test/parser/samples/attribute-unique-error/error.json <==
{
	"code": "duplicate-attribute",
	"message": "Attributes need to be unique",
	"start": {
		"line": 1,
		"column": 17,
		"character": 17
	},
	"pos": 17
}

==> test/parser/samples/attribute-unique-error/input.svelte <==
<div class='foo' class='bar'></div>== test/parser/samples/attribute-unique-shorthand-error
==> test/parser/samples/attribute-unique-shorthand-error/error.json <==
{
	"code": "duplicate-attribute",
	"message": "Attributes need to be unique",
	"start": {
		"line": 1,
		"column": 17,
		"character": 17
	},
	"pos": 17
}

==> test/parser/samples/attribute-unique-shorthand-error/input.svelte <==
<div title='foo' {title}></div>src/compiler/compile/render_dom/wrappers/Window.ts:7:import add_actions from './shared/add_actions';
src/compiler/compile/render_dom/wrappers/Window.ts:51:		add_actions(block, '@_window', this.node.actions);
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:6:export default function add_actions(
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:9:	actions: Action[]
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:11:	actions.forEach(action => add_action(block, target, action));
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:14:export function add_action(block: Block, target: string, action: Action) {
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:15:	const { expression, template_scope } = action;
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:25:		`${action.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_action`
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:30:	const [obj, ...properties] = action.name.split('.');
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:32:	const fn = is_contextual(action.component, template_scope, obj)
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:39:			x`@action_destroyer(${id} = ${member_expression}(${target}, ${snippet}))`
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:43:			x`@action_destroyer(${id} = ${fn}.call(null, ${target}, ${snippet}))`
src/compiler/compile/render_dom/wrappers/Element/index.ts:19:import { add_action } from '../shared/add_actions';
src/compiler/compile/render_dom/wrappers/Element/index.ts:206:		[node.animation, node.outro, ...node.actions, ...node.classes].forEach(directive => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:219:			if (node.actions.length > 0 ||
src/compiler/compile/render_dom/wrappers/Element/index.ts:340:			this.node.actions.some(action => action.uses_context)
src/compiler/compile/render_dom/wrappers/Element/index.ts:435:			...this.node.actions
src/compiler/compile/render_dom/wrappers/Element/index.ts:445:					add_action(block, this.var, item);
src/compiler/compile/nodes/InlineComponent.ts:44:						code: 'invalid-action',
src/compiler/compile/nodes/Window.ts:26:	actions: Action[] = [];
src/compiler/compile/nodes/Window.ts:69:				this.actions.push(new Action(component, this, scope, node));
src/compiler/compile/nodes/Element.ts:121:	actions: Action[] = [];
src/compiler/compile/nodes/Element.ts:189:					this.actions.push(new Action(component, this, scope, node));
src/compiler/compile/internal_exports.ts:2:export default new Set(["HtmlTag","SvelteComponent","SvelteComponentDev","SvelteComponentTyped","SvelteElement","action_destroyer","add_attribute","add_classes","add_flush_callback","add_location","add_render_callback","add_resize_listener","add_transform","afterUpdate","append","append_dev","assign","attr","attr_dev","attribute_to_object","beforeUpdate","bind","binding_callbacks","blank_object","bubble","check_outros","children","claim_component","claim_element","claim_space","claim_text","clear_loops","component_subscribe","compute_rest_props","compute_slots","createEventDispatcher","create_animation","create_bidirectional_transition","create_component","create_in_transition","create_out_transition","create_slot","create_ssr_component","current_component","custom_event","dataset_dev","debug","destroy_block","destroy_component","destroy_each","detach","detach_after_dev","detach_before_dev","detach_between_dev","detach_dev","dirty_components","dispatch_dev","each","element","element_is","empty","escape","escaped","exclude_internal_props","fix_and_destroy_block","fix_and_outro_and_destroy_block","fix_position","flush","getContext","get_binding_group_value","get_current_component","get_custom_elements_slots","get_slot_changes","get_slot_context","get_spread_object","get_spread_update","get_store_value","globals","group_outros","handle_promise","hasContext","has_prop","identity","init","insert","insert_dev","intros","invalid_attribute_name_character","is_client","is_crossorigin","is_empty","is_function","is_promise","listen","listen_dev","loop","loop_guard","missing_component","mount_component","noop","not_equal","now","null_to_empty","object_without_properties","onDestroy","onMount","once","outro_and_destroy_block","prevent_default","prop_dev","query_selector_all","raf","run","run_all","safe_not_equal","schedule_update","select_multiple_value","select_option","select_options","select_value","self","setContext","set_attributes","set_current_component","set_custom_element_data","set_data","set_data_dev","set_input_type","set_input_value","set_now","set_raf","set_store_value","set_style","set_svg_attributes","space","spread","stop_propagation","subscribe","svg_element","text","tick","time_ranges_to_array","to_number","toggle_class","transition_in","transition_out","update_keyed_each","update_slot","update_slot_spread","validate_component","validate_each_argument","validate_each_keys","validate_slots","validate_store","xlink_attr"]);

~~~

#### 3. bash

~~~
cat src/compiler/compile/render_dom/wrappers/shared/add_actions.ts src/compiler/compile/nodes/Action.ts; for d in test/validator/samples/animation-duplicate test/validator/samples/transition-duplicate-in test/runtime/samples/action-update test/runtime/samples/deconflict-contextual-action test/parser/samples/action-with-identifier test/parser/samples/action; do echo "== $d"; tail -n +1 $d/*; done; grep -n "use:" -B3 -A12 site/content/docs/03-template-syntax.md | head -90; ls compiler.js test/js/samples | grep -i "action\|compiler.js"; git log --stat -3 --format=%s -- src/compiler/compile/render_dom/wrappers/shared/add_actions.ts
~~~

**Result 3**

~~~
exit code 0, 0.6s
import { b, x } from 'code-red';
import Block from '../../Block';
import Action from '../../../nodes/Action';
import is_contextual from '../../../nodes/shared/is_contextual';

export default function add_actions(
	block: Block,
	target: string,
	actions: Action[]
) {
	actions.forEach(action => add_action(block, target, action));
}

export function add_action(block: Block, target: string, action: Action) {
	const { expression, template_scope } = action;
	let snippet;
	let dependencies;

	if (expression) {
		snippet = expression.manipulate(block);
		dependencies = expression.dynamic_dependencies();
	}

	const id = block.get_unique_name(
		`${action.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_action`
	);

	block.add_variable(id);

	const [obj, ...properties] = action.name.split('.');

	const fn = is_contextual(action.component, template_scope, obj)
		? block.renderer.reference(obj)
		: obj;

	if (properties.length) {
		const member_expression = properties.reduce((lhs, rhs) => x`${lhs}.${rhs}`, fn);
		block.event_listeners.push(
			x`@action_destroyer(${id} = ${member_expression}(${target}, ${snippet}))`
		);
	} else {
		block.event_listeners.push(
			x`@action_destroyer(${id} = ${fn}.call(null, ${target}, ${snippet}))`
		);
	}

	if (dependencies && dependencies.length > 0) {
		let condition = x`${id} && @is_function(${id}.update)`;

		if (dependencies.length > 0) {
			condition = x`${condition} && ${block.renderer.dirty(dependencies)}`;
		}

		block.chunks.update.push(
			b`if (${condition}) ${id}.update.call(null, ${snippet});`
		);
	}
}
import Node from './shared/Node';
import Expression from './shared/Expression';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import { Directive } from '../../interfaces';

export default class Action extends Node {
	type: 'Action';
	name: string;
	expression: Expression;
	uses_context: boolean;
	template_scope: TemplateScope;

	constructor(component: Component, parent: Node, scope: TemplateScope, info: Directive) {
		super(component, parent, scope, info);

		const object = info.name.split('.')[0];
		component.warn_if_undefined(object, info, scope);

		this.name = info.name;
		component.add_reference(object);

		this.expression = info.expression
			? new Expression(component, this, scope, info.expression)
			: null;

		this.template_scope = scope;

		this.uses_context = this.expression && this.expression.uses_context;
	}
}
== test/validator/samples/animation-duplicate
==> test/validator/samples/animation-duplicate/errors.json <==
[{
	"code": "duplicate-animation",
	"message": "An element can only have one 'animate' directive",
	"start": {
		"line": 7,
		"column": 18,
		"character": 108
	},
	"end": {
		"line": 7,
		"column": 29,
		"character": 119
	},
	"pos": 108
}]
==> test/validator/samples/animation-duplicate/input.svelte <==
<script>
	function foo() {}
	function bar() {}
</script>

{#each things as thing (thing)}
	<div animate:foo animate:bar></div>
{/each}== test/validator/samples/transition-duplicate-in
==> test/validator/samples/transition-duplicate-in/errors.json <==
[{
	"code": "duplicate-transition",
	"message": "An element can only have one 'in' directive",
	"start": {
		"line": 6,
		"column": 12,
		"character": 70
	},
	"end": {
		"line": 6,
		"column": 18,
		"character": 76
	},
	"pos": 70
}]
==> test/validator/samples/transition-duplicate-in/input.svelte <==
<script>
	function foo() {}
	function bar() {}
</script>

<div in:foo in:bar>...</div>== test/runtime/samples/action-update
==> test/runtime/samples/action-update/_config.js <==
export default {
	html: `
		<button>action</button>
	`,

	async test({ assert, target, window }) {
		const button = target.querySelector('button');
		const enter = new window.MouseEvent('mouseenter');
		const leave = new window.MouseEvent('mouseleave');
		const ctrlPress = new window.KeyboardEvent('keydown', { ctrlKey: true });

		await button.dispatchEvent(enter);
		assert.htmlEqual(target.innerHTML, `
			<button>action</button>
			<div class="tooltip">Perform an Action</div>
		`);

		await window.dispatchEvent(ctrlPress);
		assert.htmlEqual(target.innerHTML, `
			<button>action</button>
			<div class="tooltip">Perform an augmented Action</div>
		`);

		await button.dispatchEvent(leave);
		assert.htmlEqual(target.innerHTML, `
			<button>action</button>
		`);
	}
};

==> test/runtime/samples/action-update/main.svelte <==
<script>
	export let text = 'Perform an Action';

	function checkForCtrl(event) {
		if (event.ctrlKey) {
			text = 'Perform an augmented Action';
		} else {
			text = 'Perform an Action';
		}
	}

	function tooltip(node, text) {
		let tooltip = null;

		function onMouseEnter() {
			tooltip = document.createElement('div');
			tooltip.classList.add('tooltip');
			tooltip.textContent = text;
			node.parentNode.appendChild(tooltip);
		}

		function onMouseLeave() {
			if (!tooltip) return;
			tooltip.remove();
			tooltip = null;
		}

		node.addEventListener('mouseenter', onMouseEnter);
		node.addEventListener('mouseleave', onMouseLeave);

		return {
			update(text) {
				if (tooltip) tooltip.textContent = text;
			},
			destroy() {
				node.removeEventListener('mouseenter', onMouseEnter);
				node.removeEventListener('mouseleave', onMouseLeave);
			}
		}
	}
</script>

<button use:tooltip="{text}">action</button>
<svelte:window on:keydown="{checkForCtrl}" on:keyup="{checkForCtrl}"/>== test/runtime/samples/deconflict-contextual-action
==> test/runtime/samples/deconflict-contextual-action/_config.js <==
let result;

export default {
	before_test() {
		result = [];
	},
	props: {
		collect: (str) => result.push(str)
	},
	test({ assert }) {
		assert.deepEqual(result, ['each_action', 'import_action']);
	}
};

==> test/runtime/samples/deconflict-contextual-action/main.svelte <==
<script>
	import action from './util.js';
	export let collect;

	function each_action(_, fn) {
		fn('each_action');
	}
	const array = [each_action];
</script>

<div use:action={collect} />

<ul>
	{#each array as action}
		<div use:action={collect} />
	{/each}
</ul>

==> test/runtime/samples/deconflict-contextual-action/util.js <==
export default function (_, fn) {
	fn('import_action');
}
== test/parser/samples/action-with-identifier
==> test/parser/samples/action-with-identifier/input.svelte <==
<input use:tooltip={message}>

==> test/parser/samples/action-with-identifier/output.json <==
{
	"html": {
		"start": 0,
		"end": 29,
		"type": "Fragment",
		"children": [
			{
				"start": 0,
				"end": 29,
				"type": "Element",
				"name": "input",
				"attributes": [
					{
						"start": 7,
						"end": 28,
						"type": "Action",
						"name": "tooltip",
						"modifiers": [],
						"expression": {
							"type": "Identifier",
							"start": 20,
							"end": 27,
							"loc": {
								"start": {
									"line": 1,
									"column": 20
								},
								"end": {
									"line": 1,
									"column": 27
								}
							},
							"name": "message"
						}
					}
				],
				"children": []
			}
		]
	}
}== test/parser/samples/action
==> test/parser/samples/action/input.svelte <==
<input use:autofocus>

==> test/parser/samples/action/output.json <==
{
	"html": {
		"start": 0,
		"end": 21,
		"type": "Fragment",
		"children": [
			{
				"start": 0,
				"end": 21,
				"type": "Element",
				"name": "input",
				"attributes": [
					{
						"start": 7,
						"end": 20,
						"type": "Action",
						"name": "autofocus",
						"modifiers": [],
						"expression": null
					}
				],
				"children": []
			}
		]
	}
}/usr/bin/grep: site/content/docs/03-template-syntax.md: No such file or directory
compiler.js
action
action-custom-event-handler
deconflict conextual action variable (#5839)

 src/compiler/compile/render_dom/wrappers/shared/add_actions.ts | 7 +++++--
 1 file changed, 5 insertions(+), 2 deletions(-)
fix deep object property as action (#5845)

 src/compiler/compile/render_dom/wrappers/shared/add_actions.ts | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
support methods as actions (#5398)

 .../compile/render_dom/wrappers/shared/add_actions.ts    | 16 ++++++++++++----
 1 file changed, 12 insertions(+), 4 deletions(-)

~~~

#### 4. create

~~~
{
 "path": "test/parser/samples/action-duplicate/input.svelte",
 "content": "<input use:autofocus use:autofocus>\n"
}
~~~

**Result 4**

~~~
Created test/parser/samples/action-duplicate/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "test/parser/samples/action-duplicate/output.json",
 "content": "{\n\t\"html\": {\n\t\t\"start\": 0,\n\t\t\"end\": 34,\n\t\t\"type\": \"Fragment\",\n\t\t\"children\": [\n\t\t\t{\n\t\t\t\t\"start\": 0,\n\t\t\t\t\"end\": 34,\n\t\t\t\t\"type\": \"Element\",\n\t\t\t\t\"name\": \"input\",\n\t\t\t\t\"attributes\": [\n\t\t\t\t\t{\n\t\t\t\t\t\t\"start\": 7,\n\t\t\t\t\t\t\"end\": 20,\n\t\t\t\t\t\t\"type\": \"Action\",\n\t\t\t\t\t\t\"name\": \"autofocus\",\n\t\t\t\t\t\t\"modifiers\": [],\n\t\t\t\t\t\t\"expression\": null\n\t\t\t\t\t},\n\t\t\t\t\t{\n\t\t\t\t\t\t\"start\": 21,\n\t\t\t\t\t\t\"end\": 33,\n\t\t\t\t\t\t\"type\": \"Action\",\n\t\t\t\t\t\t\"name\": \"autofocus\",\n\t\t\t\t\t\t\"modifiers\": [],\n\t\t\t\t\t\t\"expression\": null\n\t\t\t\t\t}\n\t\t\t\t],\n\t\t\t\t\"children\": []\n\t\t\t}\n\t\t]\n\t}\n}\n"
}
~~~

**Result 5**

~~~
Created test/parser/samples/action-duplicate/output.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "test/parser/samples/attribute-unique-class-directive-error/input.svelte",
 "content": "<div class:foo={a} class:foo={b}></div>\n"
}
~~~

**Result 6**

~~~
Created test/parser/samples/attribute-unique-class-directive-error/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/parser/samples/attribute-unique-class-directive-error/error.json",
 "content": "{\n\t\"code\": \"duplicate-attribute\",\n\t\"message\": \"Attributes need to be unique\",\n\t\"start\": {\n\t\t\"line\": 1,\n\t\t\"column\": 19,\n\t\t\"character\": 19\n\t},\n\t\"pos\": 19\n}\n"
}
~~~

**Result 7**

~~~
Created test/parser/samples/attribute-unique-class-directive-error/error.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/validator/samples/action-duplicate/input.svelte",
 "content": "<script>\n\tfunction action(){}\n</script>\n\n<div use:action use:action />\n"
}
~~~

**Result 8**

~~~
Created test/validator/samples/action-duplicate/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/validator/samples/action-duplicate/errors.json",
 "content": "[]\n"
}
~~~

**Result 9**

~~~
Created test/validator/samples/action-duplicate/errors.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/action-duplicate/main.svelte",
 "content": "<script>\n\texport let log;\n\texport let a = 1;\n\texport let b = 2;\n\texport let visible = true;\n\n\tfunction action(node, value) {\n\t\tlog.push(`create ${value}`);\n\t\treturn {\n\t\t\tupdate(next) {\n\t\t\t\tlog.push(`update ${value} -> ${next}`);\n\t\t\t\tvalue = next;\n\t\t\t},\n\t\t\tdestroy() {\n\t\t\t\tlog.push(`destroy ${value}`);\n\t\t\t}\n\t\t};\n\t}\n\n\tconst obj = { action };\n</script>\n\n{#if visible}\n\t<div use:action use:action={a} use:action={b} use:obj.action={'x'} use:obj.action={'y'} />\n{/if}\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/action-duplicate/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/action-duplicate/_config.js",
 "content": "let log;\n\nexport default {\n\tbefore_test() {\n\t\tlog = [];\n\t},\n\n\tget props() {\n\t\treturn { log, a: 1, b: 2, visible: true };\n\t},\n\n\thtml: '<div></div>',\n\n\ttest({ assert, component, target }) {\n\t\tassert.deepEqual(log, ['create undefined', 'create 1', 'create 2', 'create x', 'create y']);\n\n\t\tlog.length = 0;\n\t\tcomponent.b = 3;\n\t\tassert.deepEqual(log, ['update 2 -> 3']);\n\n\t\tlog.length = 0;\n\t\tcomponent.a = 4;\n\t\tassert.deepEqual(log, ['update 1 -> 4']);\n\n\t\tlog.length = 0;\n\t\tcomponent.visible = false;\n\t\tassert.htmlEqual(target.innerHTML, '');\n\t\tassert.deepEqual(log, ['destroy undefined', 'destroy 4', 'destroy 3', 'destroy x', 'destroy y']);\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/action-duplicate/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. bash

~~~
cat .mocharc* ; npx mocha -g "duplicate|unique" 2>&1 | tail -80; grep -rln "use:action" site/content/docs; sed -n 1,80p test/validator/index.ts; grep -n "before_test\|props" test/runtime/index.ts
~~~

**Result 12**

~~~
exit code 0, 8.0s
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
  2 pending
  5 failing

  1) parse
       action-duplicate:
     ParseError: Attributes need to be unique
      at error (compiler.js:6258:16)
      at Parser.error (compiler.js:6358:3)
      at check_unique (compiler.js:5367:11)
      at read_attribute (compiler.js:5448:4)
      at tag (compiler.js:5241:22)
      at new Parser (compiler.js:6310:12)
      at parse$2 (compiler.js:6474:17)
      at Object.compile (compiler.js:21052:14)
      at Context.<anonymous> (test/parser/index.ts:28:37)
      at processImmediate (node:internal/timers:466:21)

  2) runtime
       action-duplicate :
     ParseError: Attributes need to be unique
      at error (compiler.js:6258:16)
      at Parser.error (compiler.js:6358:3)
      at check_unique (compiler.js:5367:11)
      at read_attribute (compiler.js:5448:4)
      at tag (compiler.js:5241:22)
      at new Parser (compiler.js:6310:12)
      at parse$2 (compiler.js:6474:17)
      at compile (compiler.js:21052:14)
      at Object.require.extensions..svelte (test/runtime/index.ts:42:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.ts:142:13

  cmd-click: test/runtime/samples/action-duplicate/main.svelte

  3) runtime
       action-duplicate (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:67:11)
      at processImmediate (node:internal/timers:466:21)

  4) ssr
       action-duplicate:
     ParseError: Attributes need to be unique
      at error (compiler.js:6258:16)
      at Parser.error (compiler.js:6358:3)
      at check_unique (compiler.js:5367:11)
      at read_attribute (compiler.js:5448:4)
      at tag (compiler.js:5241:22)
      at new Parser (compiler.js:6310:12)
      at parse$2 (compiler.js:6474:17)
      at compile (compiler.js:21052:14)
      at Object.require.extensions.<computed> [as .svelte] (register.js:39:28)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:189:23)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/action-duplicate/main.svelte

  5) validate
       action-duplicate:
     ParseError: Attributes need to be unique
      at error (compiler.js:6258:16)
      at Parser.error (compiler.js:6358:3)
      at check_unique (compiler.js:5367:11)
      at read_attribute (compiler.js:5448:4)
      at tag (compiler.js:5241:22)
      at new Parser (compiler.js:6310:12)
      at parse$2 (compiler.js:6474:17)
      at Object.compile (compiler.js:21052:14)
      at Context.<anonymous> (test/validator/index.ts:28:42)
      at processImmediate (node:internal/timers:466:21)



site/content/docs/02-template-syntax.md
import * as fs from 'fs';
import * as assert from 'assert';
import { svelte, loadConfig, tryToLoadJson } from '../helpers';

describe('validate', () => {
	fs.readdirSync(`${__dirname}/samples`).forEach(dir => {
		if (dir[0] === '.') return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test(dir);
		const skip = /\.skip/.test(dir);

		if (solo && process.env.CI) {
			throw new Error('Forgot to remove `solo: true` from test');
		}

		(solo ? it.only : skip ? it.skip : it)(dir, () => {
			const config = loadConfig(`${__dirname}/samples/${dir}/_config.js`);

			const input = fs.readFileSync(`${__dirname}/samples/${dir}/input.svelte`, 'utf-8').replace(/\s+$/, '').replace(/\r/g, '');
			const expected_warnings = tryToLoadJson(`${__dirname}/samples/${dir}/warnings.json`) || [];
			const expected_errors = tryToLoadJson(`${__dirname}/samples/${dir}/errors.json`);
			const options = tryToLoadJson(`${__dirname}/samples/${dir}/options.json`);

			let error;

			try {
				const { warnings } = svelte.compile(input, {
					dev: config.dev,
					legacy: config.legacy,
					generate: false,
					customElement: config.customElement,
					...options
				});

				assert.deepEqual(warnings.map(w => ({
					code: w.code,
					message: w.message,
					pos: w.pos,
					start: w.start,
					end: w.end
				})), expected_warnings);
			} catch (e) {
				error = e;
			}

			const expected = expected_errors && expected_errors[0];

			if (error || expected) {
				if (error && !expected) {
					throw error;
				}

				if (expected && !error) {
					throw new Error(`Expected an error: ${expected.message}`);
				}

				try {
					assert.equal(error.code, expected.code);
					assert.equal(error.message, expected.message);
					assert.deepEqual(error.start, expected.start);
					assert.deepEqual(error.end, expected.end);
					assert.equal(error.pos, expected.pos);
				} catch (e) {
					console.error(error); // eslint-disable-line no-console
					throw e;
				}
			}
		});
	});

	it('errors if options.name is illegal', () => {
		assert.throws(() => {
			svelte.compile('<div></div>', {
				name: 'not.valid',
				generate: false
			});
		}, /options\.name must be a valid identifier/);
	});

149:					if (config.before_test) config.before_test();
165:						props: config.props,

~~~

**Solver note**

~~~
The failures all share the issue's cause, and the class: guard already passes. My expected offset was off, though: use:autofocus is 13 characters, so the element lands at 35, not 34; I'm correcting that and applying the fix.


~~~

#### 13. edit

~~~
{
 "path": "test/parser/samples/action-duplicate/output.json",
 "old": "\"end\": 34,",
 "new": "\"end\": 35,",
 "replace_all": true
}
~~~

**Result 13**

~~~
Edited test/parser/samples/action-duplicate/output.json (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. edit

~~~
{
 "path": "test/parser/samples/action-duplicate/output.json",
 "old": "\"end\": 33,",
 "new": "\"end\": 34,"
}
~~~

**Result 14**

~~~
Edited test/parser/samples/action-duplicate/output.json (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. edit

~~~
{
 "path": "src/compiler/parse/state/tag.ts",
 "old": "\t\t} else if (type !== 'EventHandler') {",
 "new": "\t\t} else if (type !== 'EventHandler' && type !== 'Action') {"
}
~~~

**Result 15**

~~~
Edited src/compiler/parse/state/tag.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "# Svelte changelog\n\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* Allow using the same action multiple times on an element\n\n"
}
~~~

**Result 16**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "npm run build 2>&1 | tail -15; npx mocha 2>&1 | tail -50; git status --short; grep -n \"Unreleased\" $(git log --format=%h -20 -- CHANGELOG.md | head -0) CHANGELOG.md; git log --oneline -S\"## Unreleased\" -- CHANGELOG.md | head -3",
 "timeout_s": 900
}
~~~

**Result 17**

~~~
exit code 0, 112.2s

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 53ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/EachBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/Element/index.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
...and 16 more
created compiler.js, compiler.mjs in 3.1s

> svelte@3.31.2 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

    ✓ mutated-vs-reassigned, generate: false
    ✓ mutated-vs-reassigned-bindings, generate: dom
    ✓ mutated-vs-reassigned-bindings, generate: ssr
    ✓ mutated-vs-reassigned-bindings, generate: false
    ✓ props, generate: dom
    ✓ props, generate: ssr
    ✓ props, generate: false
    ✓ referenced-from-script, generate: dom
    ✓ referenced-from-script, generate: ssr
    ✓ referenced-from-script, generate: false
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


  3193 passing (1m)
  23 pending
  1 failing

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



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/parse/state/tag.ts
?? test/parser/samples/action-duplicate/
?? test/parser/samples/attribute-unique-class-directive-error/
?? test/runtime/samples/action-duplicate/
?? test/validator/samples/action-duplicate/
3:## Unreleased
c758028cd -> v3.31.2
82fcdfc2f rework SSR store autosubscription (#5419)
60ac0a417 -> v3.31.1

~~~

**Assistant**

~~~
You can now use the same action more than once on an element, so `<div use:action use:action />` from the issue compiles.

**Cause:** the parser's uniqueness check applied to every directive except event handlers (`on:`), so a second `use:action` was treated as a duplicate attribute.

**Fix:** in `src/compiler/parse/state/tag.ts`, actions are now exempt from that check, just like event handlers. The code generator already gave each action its own variable, so nothing else had to change. I also added a line to `CHANGELOG.md` under "Unreleased".

**Unchanged:** repeated attributes, bindings, `class:`, `let:`, transitions and animations still give an error.

**Tests:** I added these cases, and they all pass on the rebuilt compiler:
- **Issue example:** the exact snippet from the issue compiles.
- **Parser output:** a repeated action produces two separate action entries.
- **Runtime:** repeated actions with no parameter, with different parameters, and as `use:obj.action` are each created, updated and destroyed independently.
- **Still an error:** a repeated `class:foo` is rejected as before.

In the full suite, 3193 tests pass. The one failure is the `custom-elements` group, which couldn't run because its Chromium browser needs a system library (`libXss.so.1`) that this container doesn't have.
~~~

Session completed.
