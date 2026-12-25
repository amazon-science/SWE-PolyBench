# sveltejs__svelte-6564

Local evaluation result: resolved.

Submitted patch SHA-256: `1214d648b1c213329c09994592a06298b86d4d85be7a7ce8ce4300e134bf4047`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cat package.json | head -60; git log --oneline | head -5; cat src/compiler/parse/state/mustache.ts; ls test/parser/samples | grep -i await; ls test/runtime/samples | grep -i await; ls test/validator/samples | grep -i await; head -30 CHANGELOG.md
~~~

**Result 1**

~~~
exit code 0, 0.6s
{
  "name": "svelte",
  "version": "3.40.2",
  "description": "Cybernetically enhanced web apps",
  "module": "index.mjs",
  "main": "index",
  "files": [
    "types",
    "compiler.*",
    "register.js",
    "index.*",
    "ssr.*",
    "internal",
    "store",
    "animate",
    "transition",
    "easing",
    "motion",
    "svelte",
    "README.md"
  ],
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "import": "./index.mjs",
      "require": "./index.js"
    },
    "./compiler": {
      "import": "./compiler.mjs",
      "require": "./compiler.js"
    },
    "./animate": {
      "import": "./animate/index.mjs",
      "require": "./animate/index.js"
    },
    "./easing": {
      "import": "./easing/index.mjs",
      "require": "./easing/index.js"
    },
    "./internal": {
      "import": "./internal/index.mjs",
      "require": "./internal/index.js"
    },
    "./motion": {
      "import": "./motion/index.mjs",
      "require": "./motion/index.js"
    },
    "./register": {
      "require": "./register.js"
    },
    "./store": {
      "import": "./store/index.mjs",
      "require": "./store/index.js"
    },
    "./transition": {
      "import": "./transition/index.mjs",
      "require": "./transition/index.js"
    },
    "./ssr": {
      "import": "./ssr.mjs",
63f592e71 [docs] Add clarification about reactivity and arrays (#6547)
3b97329b8 -> v3.40.2
7eeb4dfa6 update changelog
fd8c5885c [fix] create AST node of empty string for empty attribute values (#6539)
923088f5f update changelog
import read_context from '../read/context';
import read_expression from '../read/expression';
import { closing_tag_omitted } from '../utils/html';
import { whitespace } from '../../utils/patterns';
import { trim_start, trim_end } from '../../utils/trim';
import { to_string } from '../utils/node';
import { Parser } from '../index';
import { TemplateNode } from '../../interfaces';
import parser_errors from '../errors';

function trim_whitespace(block: TemplateNode, trim_before: boolean, trim_after: boolean) {
	if (!block.children || block.children.length === 0) return; // AwaitBlock

	const first_child = block.children[0];
	const last_child = block.children[block.children.length - 1];

	if (first_child.type === 'Text' && trim_before) {
		first_child.data = trim_start(first_child.data);
		if (!first_child.data) block.children.shift();
	}

	if (last_child.type === 'Text' && trim_after) {
		last_child.data = trim_end(last_child.data);
		if (!last_child.data) block.children.pop();
	}

	if (block.else) {
		trim_whitespace(block.else, trim_before, trim_after);
	}

	if (first_child.elseif) {
		trim_whitespace(first_child, trim_before, trim_after);
	}
}

export default function mustache(parser: Parser) {
	const start = parser.index;
	parser.index += 1;

	parser.allow_whitespace();

	// {/if}, {/each}, {/await} or {/key}
	if (parser.eat('/')) {
		let block = parser.current();
		let expected;

		if (closing_tag_omitted(block.name)) {
			block.end = start;
			parser.stack.pop();
			block = parser.current();
		}

		if (block.type === 'ElseBlock' || block.type === 'PendingBlock' || block.type === 'ThenBlock' || block.type === 'CatchBlock') {
			block.end = start;
			parser.stack.pop();
			block = parser.current();

			expected = 'await';
		}

		if (block.type === 'IfBlock') {
			expected = 'if';
		} else if (block.type === 'EachBlock') {
			expected = 'each';
		} else if (block.type === 'AwaitBlock') {
			expected = 'await';
		} else if (block.type === 'KeyBlock') {
			expected = 'key';
		} else {
			parser.error(parser_errors.unexpected_block_close);
		}

		parser.eat(expected, true);
		parser.allow_whitespace();
		parser.eat('}', true);

		while (block.elseif) {
			block.end = parser.index;
			parser.stack.pop();
			block = parser.current();

			if (block.else) {
				block.else.end = start;
			}
		}

		// strip leading/trailing whitespace as necessary
		const char_before = parser.template[block.start - 1];
		const char_after = parser.template[parser.index];
		const trim_before = !char_before || whitespace.test(char_before);
		const trim_after = !char_after || whitespace.test(char_after);

		trim_whitespace(block, trim_before, trim_after);

		block.end = parser.index;
		parser.stack.pop();
	} else if (parser.eat(':else')) {
		if (parser.eat('if')) {
			parser.error(parser_errors.invalid_elseif);
		}

		parser.allow_whitespace();

		// :else if
		if (parser.eat('if')) {
			const block = parser.current();
			if (block.type !== 'IfBlock') {
				parser.error(
					parser.stack.some(block => block.type === 'IfBlock')
						? parser_errors.invalid_elseif_placement_unclosed_block(to_string(block))
						: parser_errors.invalid_elseif_placement_outside_if
				);
			}

			parser.require_whitespace();

			const expression = read_expression(parser);

			parser.allow_whitespace();
			parser.eat('}', true);

			block.else = {
				start: parser.index,
				end: null,
				type: 'ElseBlock',
				children: [
					{
						start: parser.index,
						end: null,
						type: 'IfBlock',
						elseif: true,
						expression,
						children: []
					}
				]
			};

			parser.stack.push(block.else.children[0]);
		} else {
			// :else
			const block = parser.current();
			if (block.type !== 'IfBlock' && block.type !== 'EachBlock') {
				parser.error(
					parser.stack.some(block => block.type === 'IfBlock' || block.type === 'EachBlock')
						? parser_errors.invalid_else_placement_unclosed_block(to_string(block))
						: parser_errors.invalid_else_placement_outside_if
				);
			}

			parser.allow_whitespace();
			parser.eat('}', true);

			block.else = {
				start: parser.index,
				end: null,
				type: 'ElseBlock',
				children: []
			};

			parser.stack.push(block.else);
		}
	} else if (parser.match(':then') || parser.match(':catch')) {
		const block = parser.current();
		const is_then = parser.eat(':then') || !parser.eat(':catch');

		if (is_then) {
			if (block.type !== 'PendingBlock') {
				parser.error(
					parser.stack.some(block => block.type === 'PendingBlock')
						? parser_errors.invalid_then_placement_unclosed_block(to_string(block))
						: parser_errors.invalid_then_placement_without_await
				);
			}
		} else {
			if (block.type !== 'ThenBlock' && block.type !== 'PendingBlock') {
				parser.error(parser.stack.some(block => block.type === 'ThenBlock' || block.type === 'PendingBlock')
						? parser_errors.invalid_catch_placement_unclosed_block(to_string(block))
						: parser_errors.invalid_catch_placement_without_await
				);
			}
		}

		block.end = start;
		parser.stack.pop();
		const await_block = parser.current();

		if (!parser.eat('}')) {
			parser.require_whitespace();
			await_block[is_then ? 'value' : 'error'] = read_context(parser);
			parser.allow_whitespace();
			parser.eat('}', true);
		}

		const new_block: TemplateNode = {
			start,
			end: null,
			type: is_then ? 'ThenBlock' : 'CatchBlock',
			children: [],
			skip: false
		};

		await_block[is_then ? 'then' : 'catch'] = new_block;
		parser.stack.push(new_block);
	} else if (parser.eat('#')) {
		// {#if foo}, {#each foo} or {#await foo}
		let type;

		if (parser.eat('if')) {
			type = 'IfBlock';
		} else if (parser.eat('each')) {
			type = 'EachBlock';
		} else if (parser.eat('await')) {
			type = 'AwaitBlock';
		} else if (parser.eat('key')) {
			type = 'KeyBlock';
		} else {
			parser.error(parser_errors.expected_block_type);
		}

		parser.require_whitespace();

		const expression = read_expression(parser);

		const block: TemplateNode = type === 'AwaitBlock' ?
			{
				start,
				end: null,
				type,
				expression,
				value: null,
				error: null,
				pending: {
					start: null,
					end: null,
					type: 'PendingBlock',
					children: [],
					skip: true
				},
				then: {
					start: null,
					end: null,
					type: 'ThenBlock',
					children: [],
					skip: true
				},
				catch: {
					start: null,
					end: null,
					type: 'CatchBlock',
					children: [],
					skip: true
				}
			} :
			{
				start,
				end: null,
				type,
				expression,
				children: []
			};

		parser.allow_whitespace();

		// {#each} blocks must declare a context – {#each list as item}
		if (type === 'EachBlock') {
			parser.eat('as', true);
			parser.require_whitespace();

			block.context = read_context(parser);

			parser.allow_whitespace();

			if (parser.eat(',')) {
				parser.allow_whitespace();
				block.index = parser.read_identifier();
				if (!block.index) parser.error(parser_errors.expected_name);

				parser.allow_whitespace();
			}

			if (parser.eat('(')) {
				parser.allow_whitespace();

				block.key = read_expression(parser);
				parser.allow_whitespace();
				parser.eat(')', true);
				parser.allow_whitespace();
			}
		}

		const await_block_shorthand = type === 'AwaitBlock' && parser.eat('then');
		if (await_block_shorthand) {
			parser.require_whitespace();
			block.value = read_context(parser);
			parser.allow_whitespace();
		}

		const await_block_catch_shorthand = !await_block_shorthand && type === 'AwaitBlock' && parser.eat('catch');
		if (await_block_catch_shorthand) {
			parser.require_whitespace();
			block.error = read_context(parser);
			parser.allow_whitespace();
		}

		parser.eat('}', true);

		parser.current().children.push(block);
		parser.stack.push(block);

		if (type === 'AwaitBlock') {
			let child_block;
			if (await_block_shorthand) {
				block.then.skip = false;
				child_block = block.then;
			} else if (await_block_catch_shorthand) {
				block.catch.skip = false;
				child_block = block.catch;
			} else {
				block.pending.skip = false;
				child_block = block.pending;
			}

			child_block.start = parser.index;
			parser.stack.push(child_block);
		}
	} else if (parser.eat('@html')) {
		// {@html content} tag
		parser.require_whitespace();

		const expression = read_expression(parser);

		parser.allow_whitespace();
		parser.eat('}', true);

		parser.current().children.push({
			start,
			end: parser.index,
			type: 'RawMustacheTag',
			expression
		});
	} else if (parser.eat('@debug')) {
		let identifiers;

		// Implies {@debug} which indicates "debug all"
		if (parser.read(/\s*}/)) {
			identifiers = [];
		} else {
			const expression = read_expression(parser);

			identifiers = expression.type === 'SequenceExpression'
				? expression.expressions
				: [expression];

			identifiers.forEach(node => {
				if (node.type !== 'Identifier') {
					parser.error(parser_errors.invalid_debug_args, node.start);
				}
			});

			parser.allow_whitespace();
			parser.eat('}', true);
		}

		parser.current().children.push({
			start,
			end: parser.index,
			type: 'DebugTag',
			identifiers
		});
	} else {
		const expression = read_expression(parser);

		parser.allow_whitespace();
		parser.eat('}', true);

		parser.current().children.push({
			start,
			end: parser.index,
			type: 'MustacheTag',
			expression
		});
	}
}
await-catch
await-then-catch
error-catch-without-await
error-then-without-await
await-catch-shorthand
await-component-oncreate
await-conservative-update
await-containing-if
await-in-dynamic-component
await-in-each
await-in-removed-if
await-set-simultaneous
await-set-simultaneous-reactive
await-then-blowback-reactive
await-then-catch
await-then-catch-anchor
await-then-catch-event
await-then-catch-if
await-then-catch-in-slot
await-then-catch-multiple
await-then-catch-no-values
await-then-catch-non-promise
await-then-catch-order
await-then-catch-static
await-then-destruct-array
await-then-destruct-default
await-then-destruct-object
await-then-destruct-object-if
await-then-destruct-rest
await-then-if
await-then-no-context
await-then-shorthand
await-with-components
await-with-update
await-with-update-2
await-with-update-catch-scope
await-without-catch
context-in-await
transition-js-await-block
transition-js-await-block-outros
transition-js-local-nested-await
transition-js-nested-await
await-component-is-used
await-no-catch
await-shorthand-no-catch
await-shorthand-no-then
binding-await-catch
binding-await-then
binding-await-then-2
# Svelte changelog

## 3.40.2

* Fix dynamic `autofocus={...}` attribute handling ([#4995](https://github.com/sveltejs/svelte/issues/4995))
* Add filename to combined source map if needed ([#6089](https://github.com/sveltejs/svelte/pull/6089))
* In AST, parse empty attribute values as an empty string ([#6286](https://github.com/sveltejs/svelte/issues/6286))
* Fix tracking whether transition has started ([#6399](https://github.com/sveltejs/svelte/pull/6399))
* Fix incorrect scoping of `:global()` selectors ([#6550](https://github.com/sveltejs/svelte/issues/6550))

## 3.40.1

* Fix store reactivity regression when using reactive statements ([#6557](https://github.com/sveltejs/svelte/issues/6557))

## 3.40.0

* Support rendering a component in a shadow DOM ([#5869](https://github.com/sveltejs/svelte/issues/5869))
* Fix `:root` selector being erroneously scoped to component ([#4767](https://github.com/sveltejs/svelte/issues/4767))
* Fix `.end` in AST for expressions inside attributes ([#6258](https://github.com/sveltejs/svelte/issues/6258))
* Fix one-way `<select>` binding when it has a spread attribute ([#6433](https://github.com/sveltejs/svelte/issues/6433))
* Various hydration improvements and fixes ([#6449](https://github.com/sveltejs/svelte/pull/6449))
* Use smaller versions of internal helpers when compiling without hydration support ([#6462](https://github.com/sveltejs/svelte/issues/6462))
* Fix two-way binding of values when updating through synchronous component accessors ([#6502](https://github.com/sveltejs/svelte/issues/6502))

## 3.39.0

* Support `bind:group` in SSR ([#4621](https://github.com/sveltejs/svelte/pull/4621))
* Add a11y warning `a11y-mouse-events-have-key-events` which checks that `mouseover`/`mouseout` are accompanied by `focus`/`blur` event handlers ([#5938](https://github.com/sveltejs/svelte/pull/5938))
* Make it possible to silence more warnings ([#5954](https://github.com/sveltejs/svelte/issues/5954))
* Add `|trusted` event modifier ([#6137](https://github.com/sveltejs/svelte/issues/6137))

~~~

#### 2. bash

~~~
grep -rn "#await" site/content/docs site/content/tutorial | head -30; cat src/compiler/compile/nodes/AwaitBlock.ts src/compiler/compile/nodes/ThenBlock.ts src/compiler/compile/nodes/CatchBlock.ts src/compiler/compile/render_dom/wrappers/AwaitBlock.ts src/compiler/compile/render_ssr/handlers/AwaitBlock.ts; git log --oneline -8 -- src/compiler/compile/nodes/AwaitBlock.ts
~~~

**Result 2**

~~~
exit code 0, 0.5s
site/content/docs/02-template-syntax.md:295:### {#await ...}
site/content/docs/02-template-syntax.md:298:{#await expression}...{:then name}...{:catch name}...{/await}
site/content/docs/02-template-syntax.md:301:{#await expression}...{:then name}...{/await}
site/content/docs/02-template-syntax.md:304:{#await expression then name}...{/await}
site/content/docs/02-template-syntax.md:307:{#await expression catch name}...{/await}
site/content/docs/02-template-syntax.md:315:{#await promise}
site/content/docs/02-template-syntax.md:332:{#await promise}
site/content/docs/02-template-syntax.md:346:{#await promise then value}
site/content/docs/02-template-syntax.md:356:{#await promise catch error}
site/content/tutorial/04-logic/06-await-blocks/app-b/App.svelte:24:{#await promise}
site/content/tutorial/04-logic/06-await-blocks/text.md:8:{#await promise}
site/content/tutorial/04-logic/06-await-blocks/text.md:22:{#await promise then value}
import Node from './shared/Node';
import PendingBlock from './PendingBlock';
import ThenBlock from './ThenBlock';
import CatchBlock from './CatchBlock';
import Expression from './shared/Expression';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import { TemplateNode } from '../../interfaces';
import { Context, unpack_destructuring } from './shared/Context';
import { Node as ESTreeNode } from 'estree';

export default class AwaitBlock extends Node {
	type: 'AwaitBlock';
	expression: Expression;

	then_contexts: Context[];
	catch_contexts: Context[];

	then_node: ESTreeNode | null;
	catch_node: ESTreeNode | null;

	pending: PendingBlock;
	then: ThenBlock;
	catch: CatchBlock;

	constructor(component: Component, parent: Node, scope: TemplateScope, info: TemplateNode) {
		super(component, parent, scope, info);

		this.expression = new Expression(component, this, scope, info.expression);

		this.then_node = info.value;
		this.catch_node = info.error;

		if (this.then_node) {
			this.then_contexts = [];
			unpack_destructuring(this.then_contexts, info.value);
		}

		if (this.catch_node) {
			this.catch_contexts = [];
			unpack_destructuring(this.catch_contexts, info.error);
		}

		this.pending = new PendingBlock(component, this, scope, info.pending);
		this.then = new ThenBlock(component, this, scope, info.then);
		this.catch = new CatchBlock(component, this, scope, info.catch);
	}
}
import map_children from './shared/map_children';
import TemplateScope from './shared/TemplateScope';
import AbstractBlock from './shared/AbstractBlock';
import AwaitBlock from './AwaitBlock';
import Component from '../Component';
import { TemplateNode } from '../../interfaces';

export default class ThenBlock extends AbstractBlock {
	type: 'ThenBlock';
	scope: TemplateScope;

	constructor(component: Component, parent: AwaitBlock, scope: TemplateScope, info: TemplateNode) {
		super(component, parent, scope, info);

		this.scope = scope.child();
		if (parent.then_node) {
			parent.then_contexts.forEach(context => {
				this.scope.add(context.key.name, parent.expression.dependencies, this);
			});
		}
		this.children = map_children(component, parent, this.scope, info.children);

		if (!info.skip) {
			this.warn_if_empty_block();
		}
	}
}
import map_children from './shared/map_children';
import TemplateScope from './shared/TemplateScope';
import AbstractBlock from './shared/AbstractBlock';
import AwaitBlock from './AwaitBlock';
import Component from '../Component';
import { TemplateNode } from '../../interfaces';

export default class CatchBlock extends AbstractBlock {
	type: 'CatchBlock';
	scope: TemplateScope;

	constructor(component: Component, parent: AwaitBlock, scope: TemplateScope, info: TemplateNode) {
		super(component, parent, scope, info);

		this.scope = scope.child();
		if (parent.catch_node) {
			parent.catch_contexts.forEach(context => {
				this.scope.add(context.key.name, parent.expression.dependencies, this);
			});
		}
		this.children = map_children(component, parent, this.scope, info.children);

		if (!info.skip) {
			this.warn_if_empty_block();
		}
	}
}
import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import AwaitBlock from '../../nodes/AwaitBlock';
import create_debugging_comment from './shared/create_debugging_comment';
import { b, x } from 'code-red';
import FragmentWrapper from './Fragment';
import PendingBlock from '../../nodes/PendingBlock';
import ThenBlock from '../../nodes/ThenBlock';
import CatchBlock from '../../nodes/CatchBlock';
import { Context } from '../../nodes/shared/Context';
import { Identifier, Literal, Node } from 'estree';

type Status = 'pending' | 'then' | 'catch';

class AwaitBlockBranch extends Wrapper {
	parent: AwaitBlockWrapper;
	node: PendingBlock | ThenBlock | CatchBlock;
	block: Block;
	fragment: FragmentWrapper;
	is_dynamic: boolean;

	var = null;
	status: Status;

	value: string;
	value_index: Literal;
	value_contexts: Context[];
	is_destructured: boolean;

	constructor(
		status: Status,
		renderer: Renderer,
		block: Block,
		parent: AwaitBlockWrapper,
		node: PendingBlock | ThenBlock | CatchBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);
		this.status = status;

		this.block = block.child({
			comment: create_debugging_comment(node, this.renderer.component),
			name: this.renderer.component.get_unique_name(`create_${status}_block`),
			type: status
		});

		this.add_context(parent.node[status + '_node'], parent.node[status + '_contexts']);

		this.fragment = new FragmentWrapper(
			renderer,
			this.block,
			this.node.children,
			parent,
			strip_whitespace,
			next_sibling
		);

		this.is_dynamic = this.block.dependencies.size > 0;
	}

	add_context(node: Node | null, contexts: Context[]) {
		if (!node) return;

		if (node.type === 'Identifier') {
			this.value = node.name;
			this.renderer.add_to_context(this.value, true);
		} else {
			contexts.forEach(context => {
				this.renderer.add_to_context(context.key.name, true);
			});
			this.value = this.block.parent.get_unique_name('value').name;
			this.value_contexts = contexts;
			this.renderer.add_to_context(this.value, true);
			this.is_destructured = true;
		}
		this.value_index = this.renderer.context_lookup.get(this.value).index;
	}

	render(block: Block, parent_node: Identifier, parent_nodes: Identifier) {
		this.fragment.render(block, parent_node, parent_nodes);

		if (this.is_destructured) {
			this.render_destructure();
		}
	}

	render_destructure() {
		const props = this.value_contexts.map(prop => b`#ctx[${this.block.renderer.context_lookup.get(prop.key.name).index}] = ${prop.default_modifier(prop.modifier(x`#ctx[${this.value_index}]`), name => this.renderer.reference(name))};`);
		const get_context = this.block.renderer.component.get_unique_name(`get_${this.status}_context`);
		this.block.renderer.blocks.push(b`
			function ${get_context}(#ctx) {
				${props}
			}
		`);
		this.block.chunks.declarations.push(b`${get_context}(#ctx)`);
		if (this.block.has_update_method) {
			this.block.chunks.update.unshift(b`${get_context}(#ctx)`);
		}
	}
}

export default class AwaitBlockWrapper extends Wrapper {
	node: AwaitBlock;

	pending: AwaitBlockBranch;
	then: AwaitBlockBranch;
	catch: AwaitBlockBranch;

	var: Identifier = { type: 'Identifier', name: 'await_block' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: AwaitBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.cannot_use_innerhtml();
		this.not_static_content();

		block.add_dependencies(this.node.expression.dependencies);

		let is_dynamic = false;
		let has_intros = false;
		let has_outros = false;

		['pending', 'then', 'catch'].forEach((status: Status) => {
			const child = this.node[status];

			const branch = new AwaitBlockBranch(
				status,
				renderer,
				block,
				this,
				child,
				strip_whitespace,
				next_sibling
			);

			renderer.blocks.push(branch.block);

			if (branch.is_dynamic) {
				is_dynamic = true;
				// TODO should blocks update their own parents?
				block.add_dependencies(branch.block.dependencies);
			}

			if (branch.block.has_intros) has_intros = true;
			if (branch.block.has_outros) has_outros = true;

			this[status] = branch;
		});

		['pending', 'then', 'catch'].forEach(status => {
			this[status].block.has_update_method = is_dynamic;
			this[status].block.has_intro_method = has_intros;
			this[status].block.has_outro_method = has_outros;
		});

		if (has_outros) {
			block.add_outro();
		}
	}

	render(
		block: Block,
		parent_node: Identifier,
		parent_nodes: Identifier
	) {
		const anchor = this.get_or_create_anchor(block, parent_node, parent_nodes);
		const update_mount_node = this.get_update_mount_node(anchor);

		const snippet = this.node.expression.manipulate(block);

		const info = block.get_unique_name('info');
		const promise = block.get_unique_name('promise');

		block.add_variable(promise);

		block.maintain_context = true;

		const info_props: any = x`{
			ctx: #ctx,
			current: null,
			token: null,
			hasCatch: ${this.catch.node.start !== null ? 'true' : 'false'},
			pending: ${this.pending.block.name},
			then: ${this.then.block.name},
			catch: ${this.catch.block.name},
			value: ${this.then.value_index},
			error: ${this.catch.value_index},
			blocks: ${this.pending.block.has_outro_method && x`[,,,]`}
		}`;

		block.chunks.init.push(b`
			let ${info} = ${info_props};
		`);

		block.chunks.init.push(b`
			@handle_promise(${promise} = ${snippet}, ${info});
		`);

		block.chunks.create.push(b`
			${info}.block.c();
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.chunks.claim.push(b`
				${info}.block.l(${parent_nodes});
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : '#anchor';

		const has_transitions = this.pending.block.has_intro_method || this.pending.block.has_outro_method;

		block.chunks.mount.push(b`
			${info}.block.m(${initial_mount_node}, ${info}.anchor = ${anchor_node});
			${info}.mount = () => ${update_mount_node};
			${info}.anchor = ${anchor};
		`);

		if (has_transitions) {
			block.chunks.intro.push(b`@transition_in(${info}.block);`);
		}

		const dependencies = this.node.expression.dynamic_dependencies();

		const update_await_block_branch = b`@update_await_block_branch(${info}, #ctx, #dirty)`;

		if (dependencies.length > 0) {
			const condition = x`
				${block.renderer.dirty(dependencies)} &&
				${promise} !== (${promise} = ${snippet}) &&
				@handle_promise(${promise}, ${info})`;

			block.chunks.update.push(
				b`${info}.ctx = #ctx;`
			);

			if (this.pending.block.has_update_method) {
				block.chunks.update.push(b`
					if (${condition}) {

					} else {
						${update_await_block_branch}
					}
				`);
			} else {
				block.chunks.update.push(b`
					${condition}
				`);
			}
		} else {
			if (this.pending.block.has_update_method) {
				block.chunks.update.push(b`
					${update_await_block_branch}
				`);
			}
		}

		if (this.pending.block.has_outro_method) {
			block.chunks.outro.push(b`
				for (let #i = 0; #i < 3; #i += 1) {
					const block = ${info}.blocks[#i];
					@transition_out(block);
				}
			`);
		}

		block.chunks.destroy.push(b`
			${info}.block.d(${parent_node ? null : 'detaching'});
			${info}.token = null;
			${info} = null;
		`);

		[this.pending, this.then, this.catch].forEach(branch => {
			branch.render(branch.block, null, x`#nodes` as Identifier);
		});
	}
}
import Renderer, { RenderOptions } from '../Renderer';
import AwaitBlock from '../../nodes/AwaitBlock';
import { x } from 'code-red';

export default function(node: AwaitBlock, renderer: Renderer, options: RenderOptions) {
	renderer.push();
	renderer.render(node.pending.children, options);
	const pending = renderer.pop();

	renderer.push();
	renderer.render(node.then.children, options);
	const then = renderer.pop();

	renderer.add_expression(x`
		function(__value) {
			if (@is_promise(__value)) return ${pending};
			return (function(${node.then_node ? node.then_node : ''}) { return ${then}; }(__value));
		}(${node.expression.node})
	`);
}
d17a90cc4 allow destructured defaults to refer to variables (#5986)
9d9d7bc35 Added types to Node subclasses (#5755)
37cc5888f dry {#each}/{#await} destructuring (#4596)
7d1e4e82f support destructuring in await (#4548)
5161dfb95 update folder structure - #2790

~~~

#### 3. bash

~~~
cd test/runtime/samples; for d in await-then-shorthand await-catch-shorthand await-then-no-context await-then-catch-no-values; do for f in $d/*; do echo "== $f"; cat $f; done; done; cd ../..; for d in validator/samples/await-shorthand* parser/samples/await-catch; do ls $d; cat $d/input.svelte; cat $d/warnings.json; done; cat parser/samples/await-catch/output.json; cd ..; sed -n 290,365p site/content/docs/02-template-syntax.md; cat site/content/tutorial/04-logic/06-await-blocks/text.md; grep -n '"test\|"build\|"lint\|"posttest\|"pretest\|"prep' package.json; cat src/compiler/parse/read/context.ts; grep -n "match_regex\|allow_whitespace\|require_whitespace" -A12 src/compiler/parse/index.ts; ls test/parser/samples/error-then-without-await compiler.js
~~~

**Result 3**

~~~
exit code 0, 0.9s
== await-then-shorthand/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	props: {
		thePromise
	},

	html: '',

	test({ assert, component, target }) {
		fulfil(42);

		return thePromise
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>the value is 42</p>
				`);

				let reject;

				thePromise = new Promise((f, r) => {
					reject = r;
				});

				component.thePromise = thePromise;

				assert.htmlEqual(target.innerHTML, '');

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>oh no! something broke</p>
				`);
			});
	}
};
== await-then-shorthand/main.svelte
<script>
	export let thePromise;
</script>

{#await thePromise then theValue}
	<p>the value is {theValue}</p>
{:catch theError}
	<p>oh no! {theError.message}</p>
{/await}== await-catch-shorthand/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	props: {
		thePromise
	},

	html: '',

	test({ assert, component, target }) {
		fulfil(42);

		return thePromise
			.then(() => {
				assert.htmlEqual(target.innerHTML, '');

				let reject;

				thePromise = new Promise((f, r) => {
					reject = r;
				});

				component.thePromise = thePromise;

				assert.htmlEqual(target.innerHTML, '');

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>oh no! something broke</p>
				`);
			});
	}
};
== await-catch-shorthand/main.svelte
<script>
	export let thePromise;
</script>

{#await thePromise catch theError}
	<p>oh no! {theError.message}</p>
{/await}== await-then-no-context/main.svelte
<script>
	const promise = new Promise(() => {});
	const test = [1, 2, 3];
</script>

{#await promise}
	<div>waiting</div>
{:then}
	{#each test as t}
		<div>t</div>
	{/each}
{/await}
== await-then-catch-no-values/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	props: {
		thePromise
	},

	html: 'waiting',

	test({ assert, component, target }) {
		fulfil(9000);

		return thePromise
			.then(() => {
				assert.htmlEqual(target.innerHTML, 'resolved');

				let reject;

				thePromise = new Promise((f, r) => {
					reject = r;
				});

				component.thePromise = thePromise;

				assert.htmlEqual(target.innerHTML, 'waiting');

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, 'rejected');
			});
	}
};
== await-then-catch-no-values/main.svelte
<script>
	export let thePromise;
</script>

{#await thePromise}
	waiting
{:then}
	resolved
{:catch}
	rejected
{/await}input.svelte
warnings.json
<script>
	let promise;
</script>

{#await promise then data}
	<p>Data: {data}</p>
{/await}
[]
input.svelte
warnings.json
<script>
	let promise;
</script>

{#await promise catch error}
	<p>Error: {error}</p>
{/await}
[]
input.svelte
output.json
{#await thePromise}
	<p>loading...</p>
{:catch theError}
	<p>oh no! {theError.message}</p>
{/await}/usr/bin/cat: parser/samples/await-catch/warnings.json: No such file or directory
{
	"html": {
		"start": 0,
		"end": 99,
		"type": "Fragment",
		"children": [
			{
				"start": 0,
				"end": 99,
				"type": "AwaitBlock",
				"expression": {
					"type": "Identifier",
					"start": 8,
					"end": 18,
					"loc": {
						"start": {
							"line": 1,
							"column": 8
						},
						"end": {
							"line": 1,
							"column": 18
						}
					},
					"name": "thePromise"
				},
				"value": null,
				"error": {
					"type": "Identifier",
					"name": "theError",
					"start": 47,
					"end": 55
				},
				"pending": {
					"start": 19,
					"end": 39,
					"type": "PendingBlock",
					"children": [
						{
							"start": 19,
							"end": 21,
							"type": "Text",
							"raw": "\n\t",
							"data": "\n\t"
						},
						{
							"start": 21,
							"end": 38,
							"type": "Element",
							"name": "p",
							"attributes": [],
							"children": [
								{
									"start": 24,
									"end": 34,
									"type": "Text",
									"raw": "loading...",
									"data": "loading..."
								}
							]
						},
						{
							"start": 38,
							"end": 39,
							"type": "Text",
							"raw": "\n",
							"data": "\n"
						}
					],
					"skip": false
				},
				"then": {
					"start": null,
					"end": null,
					"type": "ThenBlock",
					"children": [],
					"skip": true
				},
				"catch": {
					"start": 39,
					"end": 91,
					"type": "CatchBlock",
					"children": [
						{
							"start": 56,
							"end": 58,
							"type": "Text",
							"raw": "\n\t",
							"data": "\n\t"
						},
						{
							"start": 58,
							"end": 90,
							"type": "Element",
							"name": "p",
							"attributes": [],
							"children": [
								{
									"start": 61,
									"end": 68,
									"type": "Text",
									"raw": "oh no! ",
									"data": "oh no! "
								},
								{
									"start": 68,
									"end": 86,
									"type": "MustacheTag",
									"expression": {
										"type": "MemberExpression",
										"start": 69,
										"end": 85,
										"loc": {
											"start": {
												"line": 4,
												"column": 12
											},
											"end": {
												"line": 4,
												"column": 28
											}
										},
										"object": {
											"type": "Identifier",
											"start": 69,
											"end": 77,
											"loc": {
												"start": {
													"line": 4,
													"column": 12
												},
												"end": {
													"line": 4,
													"column": 20
												}
											},
											"name": "theError"
										},
										"property": {
											"type": "Identifier",
											"start": 78,
											"end": 85,
											"loc": {
												"start": {
													"line": 4,
													"column": 21
												},
												"end": {
													"line": 4,
													"column": 28
												}
											},
											"name": "message"
										},
										"computed": false,
										"optional": false
									}
								}
							]
						},
						{
							"start": 90,
							"end": 91,
							"type": "Text",
							"raw": "\n",
							"data": "\n"
						}
					],
					"skip": false
				}
			}
		]
	}
}	<p>No tasks today!</p>
{/each}
```


### {#await ...}

```sv
{#await expression}...{:then name}...{:catch name}...{/await}
```
```sv
{#await expression}...{:then name}...{/await}
```
```sv
{#await expression then name}...{/await}
```
```sv
{#await expression catch name}...{/await}
```

---

Await blocks allow you to branch on the three possible states of a Promise — pending, fulfilled or rejected.

```sv
{#await promise}
	<!-- promise is pending -->
	<p>waiting for the promise to resolve...</p>
{:then value}
	<!-- promise was fulfilled -->
	<p>The value is {value}</p>
{:catch error}
	<!-- promise was rejected -->
	<p>Something went wrong: {error.message}</p>
{/await}
```

---

The `catch` block can be omitted if you don't need to render anything when the promise rejects (or no error is possible).

```sv
{#await promise}
	<!-- promise is pending -->
	<p>waiting for the promise to resolve...</p>
{:then value}
	<!-- promise was fulfilled -->
	<p>The value is {value}</p>
{/await}
```

---

If you don't care about the pending state, you can also omit the initial block.

```sv
{#await promise then value}
	<p>The value is {value}</p>
{/await}
```

---

If conversely you only want to show the error state, you can omit the `then` block.

```sv
{#await promise catch error}
	<p>The error is {error}</p>
{/await}
```

### {#key ...}

```sv
{#key expression}...{/key}
```
---
title: Await blocks
---

Most web applications have to deal with asynchronous data at some point. Svelte makes it easy to *await* the value of [promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) directly in your markup:

```html
{#await promise}
	<p>...waiting</p>
{:then number}
	<p>The number is {number}</p>
{:catch error}
	<p style="color: red">{error.message}</p>
{/await}
```

> Only the most recent `promise` is considered, meaning you don't need to worry about race conditions.

If you know that your promise can't reject, you can omit the `catch` block. You can also omit the first block if you don't want to show anything until the promise resolves:

```html
{#await promise then value}
	<p>the value is {value}</p>
{/await}
```69:    "test": "mocha",
70:    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts",
76:    "build": "rollup -c && npm run tsd",
77:    "prepare": "npm run build",
79:    "pretest": "npm run build",
80:    "posttest": "agadoo internal/index.mjs",
81:    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
83:    "lint": "echo noop"
import { Parser } from '../index';
import { isIdentifierStart } from 'acorn';
import full_char_code_at from '../../utils/full_char_code_at';
import {
	is_bracket_open,
	is_bracket_close,
	is_bracket_pair,
	get_bracket_close
} from '../utils/bracket';
import { parse_expression_at } from '../acorn';
import { Pattern } from 'estree';
import parser_errors from '../errors';

export default function read_context(
	parser: Parser
): Pattern & { start: number; end: number } {
	const start = parser.index;
	let i = parser.index;

	const code = full_char_code_at(parser.template, i);
	if (isIdentifierStart(code, true)) {
		return {
			type: 'Identifier',
			name: parser.read_identifier(),
			start,
			end: parser.index
		};
	}

	if (!is_bracket_open(code)) {
		parser.error(parser_errors.unexpected_token_destructure);
	}

	const bracket_stack = [code];
	i += code <= 0xffff ? 1 : 2;

	while (i < parser.template.length) {
		const code = full_char_code_at(parser.template, i);
		if (is_bracket_open(code)) {
			bracket_stack.push(code);
		} else if (is_bracket_close(code)) {
			if (!is_bracket_pair(bracket_stack[bracket_stack.length - 1], code)) {
				parser.error(
					parser_errors.unexpected_token(
						String.fromCharCode(get_bracket_close(bracket_stack[bracket_stack.length - 1]))
					)
				);
			}
			bracket_stack.pop();
			if (bracket_stack.length === 0) {
				i += code <= 0xffff ? 1 : 2;
				break;
			}
		}
		i += code <= 0xffff ? 1 : 2;
	}

	parser.index = i;

	const pattern_string = parser.template.slice(start, i);
	try {
		// the length of the `space_with_newline` has to be start - 1
		// because we added a `(` in front of the pattern_string,
		// which shifted the entire string to right by 1
		// so we offset it by removing 1 character in the `space_with_newline`
		// to achieve that, we remove the 1st space encountered,
		// so it will not affect the `column` of the node
		let space_with_newline = parser.template.slice(0, start).replace(/[^\n]/g, ' ');
		const first_space = space_with_newline.indexOf(' ');
		space_with_newline = space_with_newline.slice(0, first_space) + space_with_newline.slice(first_space + 1);

		return (parse_expression_at(
			`${space_with_newline}(${pattern_string} = 1)`,
			start - 1
		) as any).left;
	} catch (error) {
		parser.acorn_error(error);
	}
}
131:	match_regex(pattern: RegExp) {
132-		const match = pattern.exec(this.template.slice(this.index));
133-		if (!match || match.index !== 0) return null;
134-
135-		return match[0];
136-	}
137-
138:	allow_whitespace() {
139-		while (
140-			this.index < this.template.length &&
141-			whitespace.test(this.template[this.index])
142-		) {
143-			this.index++;
144-		}
145-	}
146-
147-	read(pattern: RegExp) {
148:		const result = this.match_regex(pattern);
149-		if (result) this.index += result.length;
150-		return result;
151-	}
152-
153-	read_identifier(allow_reserved = false) {
154-		const start = this.index;
155-
156-		let i = this.index;
157-
158-		const code = full_char_code_at(this.template, i);
159-		if (!isIdentifierStart(code, true)) return null;
160-
--
202:	require_whitespace() {
203-		if (!whitespace.test(this.template[this.index])) {
204-			this.error({
205-				code: 'missing-whitespace',
206-				message: 'Expected whitespace'
207-			});
208-		}
209-
210:		this.allow_whitespace();
211-	}
212-}
213-
214-export default function parse(
215-	template: string,
216-	options: ParserOptions = {}
217-): Ast {
218-	const parser = new Parser(template, options);
219-
220-	// TODO we may want to allow multiple <style> tags —
221-	// one scoped, one global. for now, only allow one
222-	if (parser.css.length > 1) {
compiler.js

test/parser/samples/error-then-without-await:
error.json
input.svelte

~~~

#### 4. bash

~~~
git log --stat --oneline -4 -- 'test/runtime/samples/await-*' 'test/parser/samples/await*' | head -80; git log -S"await_block_catch_shorthand" --stat --oneline -- src | head -30; grep -rn "value_index\|info.value\|info.error" src/runtime/internal/await_block.ts src/compiler | head -20; cat src/runtime/internal/await_block.ts
~~~

**Result 4**

~~~
exit code 0, 1.0s
00e58e7bc Fix {#await} block scope when updating (#6219)
 .../await-with-update-catch-scope/_config.js       | 51 ++++++++++++++++++++++
 .../await-with-update-catch-scope/main.svelte      | 13 ++++++
 2 files changed, 64 insertions(+)
a4e4bd0f5 get context at start of {#if} update block instead of at the end (#5531)
 .../await-then-destruct-object-if/_config.js       | 29 ++++++++++++++++++++++
 .../await-then-destruct-object-if/main.svelte      | 19 ++++++++++++++
 2 files changed, 48 insertions(+)
ddf13211a Updated to ESLint config 5.4.0 (#5541)
 test/runtime/samples/await-catch-shorthand/_config.js           | 2 +-
 test/runtime/samples/await-component-oncreate/_config.js        | 2 +-
 test/runtime/samples/await-conservative-update/_config.js       | 2 +-
 test/runtime/samples/await-conservative-update/sleep.js         | 2 +-
 test/runtime/samples/await-containing-if/_config.js             | 2 +-
 test/runtime/samples/await-in-dynamic-component/_config.js      | 2 +-
 test/runtime/samples/await-in-each/_config.js                   | 2 +-
 test/runtime/samples/await-in-removed-if/_config.js             | 2 +-
 test/runtime/samples/await-set-simultaneous-reactive/_config.js | 2 +-
 test/runtime/samples/await-set-simultaneous/_config.js          | 2 +-
 test/runtime/samples/await-then-catch-event/_config.js          | 2 +-
 test/runtime/samples/await-then-catch-in-slot/_config.js        | 2 +-
 test/runtime/samples/await-then-catch-multiple/_config.js       | 2 +-
 test/runtime/samples/await-then-catch-non-promise/_config.js    | 2 +-
 test/runtime/samples/await-then-catch-static/_config.js         | 2 +-
 test/runtime/samples/await-then-catch/_config.js                | 2 +-
 test/runtime/samples/await-then-if/_config.js                   | 2 +-
 test/runtime/samples/await-then-shorthand/_config.js            | 2 +-
 test/runtime/samples/await-without-catch/_config.js             | 2 +-
 19 files changed, 19 insertions(+), 19 deletions(-)
229a16d6e upgrade ESLint config (#5472)
 test/runtime/samples/await-catch-shorthand/_config.js           | 6 +++---
 test/runtime/samples/await-containing-if/_config.js             | 2 +-
 test/runtime/samples/await-in-removed-if/_config.js             | 4 ++--
 test/runtime/samples/await-set-simultaneous-reactive/_config.js | 2 +-
 test/runtime/samples/await-set-simultaneous/_config.js          | 2 +-
 test/runtime/samples/await-then-catch-no-values/_config.js      | 8 ++++----
 test/runtime/samples/await-then-destruct-object/_config.js      | 8 ++++----
 test/runtime/samples/await-then-shorthand/_config.js            | 4 ++--
 test/runtime/samples/await-with-update-2/_config.js             | 4 ++--
 9 files changed, 20 insertions(+), 20 deletions(-)
77ec48deb add await catch shorthand (#4490)
 src/compiler/parse/state/mustache.ts | 10 ++++++++++
 1 file changed, 10 insertions(+)
src/runtime/internal/await_block.ts:61:			update(info.then, 1, info.value, value);
src/runtime/internal/await_block.ts:65:			update(info.catch, 2, info.error, error);
src/runtime/internal/await_block.ts:79:			update(info.then, 1, info.value, promise);
src/runtime/internal/await_block.ts:92:		child_ctx[info.value] = resolved;
src/runtime/internal/await_block.ts:95:		child_ctx[info.error] = resolved;
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:27:	value_index: Literal;
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:78:		this.value_index = this.renderer.context_lookup.get(this.value).index;
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:90:		const props = this.value_contexts.map(prop => b`#ctx[${this.block.renderer.context_lookup.get(prop.key.name).index}] = ${prop.default_modifier(prop.modifier(x`#ctx[${this.value_index}]`), name => this.renderer.reference(name))};`);
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:195:			value: ${this.then.value_index},
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:196:			error: ${this.catch.value_index},
src/compiler/compile/nodes/Attribute.ts:44:			this.is_true = info.value === true;
src/compiler/compile/nodes/Attribute.ts:51:				: info.value.map(node => {
src/compiler/compile/nodes/AwaitBlock.ts:31:		this.then_node = info.value;
src/compiler/compile/nodes/AwaitBlock.ts:32:		this.catch_node = info.error;
src/compiler/compile/nodes/AwaitBlock.ts:36:			unpack_destructuring(this.then_contexts, info.value);
src/compiler/compile/nodes/AwaitBlock.ts:41:			unpack_destructuring(this.catch_contexts, info.error);
import { is_promise } from './utils';
import { check_outros, group_outros, transition_in, transition_out } from './transitions';
import { flush } from './scheduler';
import { get_current_component, set_current_component } from './lifecycle';

export function handle_promise(promise, info) {
	const token = info.token = {};

	function update(type, index, key?, value?) {
		if (info.token !== token) return;

		info.resolved = value;

		let child_ctx = info.ctx;

		if (key !== undefined) {
			child_ctx = child_ctx.slice();
			child_ctx[key] = value;
		}

		const block = type && (info.current = type)(child_ctx);

		let needs_flush = false;

		if (info.block) {
			if (info.blocks) {
				info.blocks.forEach((block, i) => {
					if (i !== index && block) {
						group_outros();
						transition_out(block, 1, 1, () => {
							if (info.blocks[i] === block) {
								info.blocks[i] = null;
							}
						});
						check_outros();
					}
				});
			} else {
				info.block.d(1);
			}

			block.c();
			transition_in(block, 1);
			block.m(info.mount(), info.anchor);

			needs_flush = true;
		}

		info.block = block;
		if (info.blocks) info.blocks[index] = block;

		if (needs_flush) {
			flush();
		}
	}

	if (is_promise(promise)) {
		const current_component = get_current_component();
		promise.then(value => {
			set_current_component(current_component);
			update(info.then, 1, info.value, value);
			set_current_component(null);
		}, error => {
			set_current_component(current_component);
			update(info.catch, 2, info.error, error);
			set_current_component(null);
			if (!info.hasCatch) {
				throw error;
			}
		});

		// if we previously had a then/catch block, destroy it
		if (info.current !== info.pending) {
			update(info.pending, 0);
			return true;
		}
	} else {
		if (info.current !== info.then) {
			update(info.then, 1, info.value, promise);
			return true;
		}

		info.resolved = promise;
	}
}

export function update_await_block_branch(info, ctx, dirty) {
	const child_ctx = ctx.slice();
	const { resolved } = info;

	if (info.current === info.then) {
		child_ctx[info.value] = resolved;
	}
	if (info.current === info.catch) {
		child_ctx[info.error] = resolved;
	}

	info.block.p(child_ctx, dirty);
}

~~~

**Assistant**

~~~
Positions 1 and 2 of the family are clear: `then` and `catch` shorthands, each with `}` directly or after whitespace, plus `{:then }` / `{:catch }`. The tests come first.
~~~

#### 5. create

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/main.svelte",
 "content": "<script>\n\texport let thePromise;\n</script>\n\n{#await thePromise then}\n\tresolved\n{/await}\n\n<br>\n\n{#await thePromise then }\n\t<p>resolved</p>\n{:catch theError}\n\t<p>oh no! {theError.message}</p>\n{/await}\n\n<br>\n\n{#await thePromise}\n\twaiting\n{:then }\n\tresolved\n{:catch }\n\trejected\n{/await}\n"
}
~~~

**Result 5**

~~~
Created test/runtime/samples/await-then-no-expression/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/_config.js",
 "content": "let fulfil;\n\nlet thePromise = new Promise(f => {\n\tfulfil = f;\n});\n\nexport default {\n\tprops: {\n\t\tthePromise\n\t},\n\n\thtml: '<br><br>waiting',\n\n\tasync test({ assert, component, target }) {\n\t\tfulfil(42);\n\t\tawait thePromise;\n\n\t\tassert.htmlEqual(target.innerHTML, 'resolved<br><p>resolved</p><br>resolved');\n\n\t\t// back to pending, then resolve again\n\t\tthePromise = new Promise(f => {\n\t\t\tfulfil = f;\n\t\t});\n\t\tcomponent.thePromise = thePromise;\n\n\t\tassert.htmlEqual(target.innerHTML, '<br><br>waiting');\n\n\t\tfulfil(43);\n\t\tawait thePromise;\n\n\t\tassert.htmlEqual(target.innerHTML, 'resolved<br><p>resolved</p><br>resolved');\n\n\t\t// a non-promise value counts as resolved\n\t\tcomponent.thePromise = 44;\n\n\t\tassert.htmlEqual(target.innerHTML, 'resolved<br><p>resolved</p><br>resolved');\n\t}\n};\n"
}
~~~

**Result 6**

~~~
Created test/runtime/samples/await-then-no-expression/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/await-catch-no-expression/main.svelte",
 "content": "<script>\n\texport let thePromise;\n\texport let count = 0;\n</script>\n\n{#await thePromise catch}\n\trejected {count}\n{/await}\n\n<br>\n\n{#await thePromise catch }\n\t<p>rejected</p>\n{/await}\n"
}
~~~

**Result 7**

~~~
Created test/runtime/samples/await-catch-no-expression/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/await-catch-no-expression/_config.js",
 "content": "let fulfil;\n\nlet thePromise = new Promise(f => {\n\tfulfil = f;\n});\n\nexport default {\n\tprops: {\n\t\tthePromise\n\t},\n\n\thtml: '<br>',\n\n\tasync test({ assert, component, target }) {\n\t\tfulfil(42);\n\t\tawait thePromise;\n\n\t\tassert.htmlEqual(target.innerHTML, '<br>');\n\n\t\tlet reject;\n\t\tthePromise = new Promise((f, r) => {\n\t\t\treject = r;\n\t\t});\n\t\tcomponent.thePromise = thePromise;\n\n\t\tassert.htmlEqual(target.innerHTML, '<br>');\n\n\t\treject(new Error('something broke'));\n\t\tawait thePromise.catch(() => {});\n\n\t\tassert.htmlEqual(target.innerHTML, 'rejected 0<br><p>rejected</p>');\n\n\t\t// the branch still updates when other state changes\n\t\tcomponent.count = 1;\n\n\t\tassert.htmlEqual(target.innerHTML, 'rejected 1<br><p>rejected</p>');\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/await-catch-no-expression/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/parser/samples/await-then-no-expression/input.svelte",
 "content": "{#await thePromise then}\n\t<p>resolved</p>\n{/await}\n"
}
~~~

**Result 9**

~~~
Created test/parser/samples/await-then-no-expression/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/parser/samples/await-then-no-expression/output.json",
 "content": "{\n\t\"html\": {\n\t\t\"start\": 0,\n\t\t\"end\": 50,\n\t\t\"type\": \"Fragment\",\n\t\t\"children\": [\n\t\t\t{\n\t\t\t\t\"start\": 0,\n\t\t\t\t\"end\": 50,\n\t\t\t\t\"type\": \"AwaitBlock\",\n\t\t\t\t\"expression\": {\n\t\t\t\t\t\"type\": \"Identifier\",\n\t\t\t\t\t\"start\": 8,\n\t\t\t\t\t\"end\": 18,\n\t\t\t\t\t\"loc\": {\n\t\t\t\t\t\t\"start\": {\n\t\t\t\t\t\t\t\"line\": 1,\n\t\t\t\t\t\t\t\"column\": 8\n\t\t\t\t\t\t},\n\t\t\t\t\t\t\"end\": {\n\t\t\t\t\t\t\t\"line\": 1,\n\t\t\t\t\t\t\t\"column\": 18\n\t\t\t\t\t\t}\n\t\t\t\t\t},\n\t\t\t\t\t\"name\": \"thePromise\"\n\t\t\t\t},\n\t\t\t\t\"value\": null,\n\t\t\t\t\"error\": null,\n\t\t\t\t\"pending\": {\n\t\t\t\t\t\"start\": null,\n\t\t\t\t\t\"end\": null,\n\t\t\t\t\t\"type\": \"PendingBlock\",\n\t\t\t\t\t\"children\": [],\n\t\t\t\t\t\"skip\": true\n\t\t\t\t},\n\t\t\t\t\"then\": {\n\t\t\t\t\t\"start\": 24,\n\t\t\t\t\t\"end\": 42,\n\t\t\t\t\t\"type\": \"ThenBlock\",\n\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 24,\n\t\t\t\t\t\t\t\"end\": 26,\n\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\"raw\": \"\\n\\t\",\n\t\t\t\t\t\t\t\"data\": \"\\n\\t\"\n\t\t\t\t\t\t},\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 26,\n\t\t\t\t\t\t\t\"end\": 41,\n\t\t\t\t\t\t\t\"type\": \"Element\",\n\t\t\t\t\t\t\t\"name\": \"p\",\n\t\t\t\t\t\t\t\"attributes\": [],\n\t\t\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\t\t\"start\": 29,\n\t\t\t\t\t\t\t\t\t\"end\": 37,\n\t\t\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\t\t\"raw\": \"resolved\",\n\t\t\t\t\t\t\t\t\t\"data\": \"resolved\"\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t]\n\t\t\t\t\t\t},\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 41,\n\t\t\t\t\t\t\t\"end\": 42,\n\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\"raw\": \"\\n\",\n\t\t\t\t\t\t\t\"data\": \"\\n\"\n\t\t\t\t\t\t}\n\t\t\t\t\t],\n\t\t\t\t\t\"skip\": false\n\t\t\t\t},\n\t\t\t\t\"catch\": {\n\t\t\t\t\t\"start\": null,\n\t\t\t\t\t\"end\": null,\n\t\t\t\t\t\"type\": \"CatchBlock\",\n\t\t\t\t\t\"children\": [],\n\t\t\t\t\t\"skip\": true\n\t\t\t\t}\n\t\t\t}\n\t\t]\n\t}\n}\n"
}
~~~

**Result 10**

~~~
Created test/parser/samples/await-then-no-expression/output.json. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/parser/samples/await-catch-no-expression/input.svelte",
 "content": "{#await thePromise catch }\n\t<p>rejected</p>\n{/await}\n"
}
~~~

**Result 11**

~~~
Created test/parser/samples/await-catch-no-expression/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/parser/samples/await-catch-no-expression/output.json",
 "content": "{\n\t\"html\": {\n\t\t\"start\": 0,\n\t\t\"end\": 52,\n\t\t\"type\": \"Fragment\",\n\t\t\"children\": [\n\t\t\t{\n\t\t\t\t\"start\": 0,\n\t\t\t\t\"end\": 52,\n\t\t\t\t\"type\": \"AwaitBlock\",\n\t\t\t\t\"expression\": {\n\t\t\t\t\t\"type\": \"Identifier\",\n\t\t\t\t\t\"start\": 8,\n\t\t\t\t\t\"end\": 18,\n\t\t\t\t\t\"loc\": {\n\t\t\t\t\t\t\"start\": {\n\t\t\t\t\t\t\t\"line\": 1,\n\t\t\t\t\t\t\t\"column\": 8\n\t\t\t\t\t\t},\n\t\t\t\t\t\t\"end\": {\n\t\t\t\t\t\t\t\"line\": 1,\n\t\t\t\t\t\t\t\"column\": 18\n\t\t\t\t\t\t}\n\t\t\t\t\t},\n\t\t\t\t\t\"name\": \"thePromise\"\n\t\t\t\t},\n\t\t\t\t\"value\": null,\n\t\t\t\t\"error\": null,\n\t\t\t\t\"pending\": {\n\t\t\t\t\t\"start\": null,\n\t\t\t\t\t\"end\": null,\n\t\t\t\t\t\"type\": \"PendingBlock\",\n\t\t\t\t\t\"children\": [],\n\t\t\t\t\t\"skip\": true\n\t\t\t\t},\n\t\t\t\t\"then\": {\n\t\t\t\t\t\"start\": null,\n\t\t\t\t\t\"end\": null,\n\t\t\t\t\t\"type\": \"ThenBlock\",\n\t\t\t\t\t\"children\": [],\n\t\t\t\t\t\"skip\": true\n\t\t\t\t},\n\t\t\t\t\"catch\": {\n\t\t\t\t\t\"start\": 26,\n\t\t\t\t\t\"end\": 44,\n\t\t\t\t\t\"type\": \"CatchBlock\",\n\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 26,\n\t\t\t\t\t\t\t\"end\": 28,\n\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\"raw\": \"\\n\\t\",\n\t\t\t\t\t\t\t\"data\": \"\\n\\t\"\n\t\t\t\t\t\t},\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 28,\n\t\t\t\t\t\t\t\"end\": 43,\n\t\t\t\t\t\t\t\"type\": \"Element\",\n\t\t\t\t\t\t\t\"name\": \"p\",\n\t\t\t\t\t\t\t\"attributes\": [],\n\t\t\t\t\t\t\t\"children\": [\n\t\t\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\t\t\"start\": 31,\n\t\t\t\t\t\t\t\t\t\"end\": 39,\n\t\t\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\t\t\"raw\": \"rejected\",\n\t\t\t\t\t\t\t\t\t\"data\": \"rejected\"\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t]\n\t\t\t\t\t\t},\n\t\t\t\t\t\t{\n\t\t\t\t\t\t\t\"start\": 43,\n\t\t\t\t\t\t\t\"end\": 44,\n\t\t\t\t\t\t\t\"type\": \"Text\",\n\t\t\t\t\t\t\t\"raw\": \"\\n\",\n\t\t\t\t\t\t\t\"data\": \"\\n\"\n\t\t\t\t\t\t}\n\t\t\t\t\t],\n\t\t\t\t\t\"skip\": false\n\t\t\t\t}\n\t\t\t}\n\t\t]\n\t}\n}\n"
}
~~~

#### 13. bash

~~~
{
 "command": "git status --short; npx mocha -g 'no-expression' 2>&1 | tail -80",
 "timeout_s": 600
}
~~~

**Result 12**

~~~
Created test/parser/samples/await-catch-no-expression/output.json. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 13**

~~~
exit code 0, 9.9s
 M package-lock.json
 M package.json
?? test/parser/samples/await-catch-no-expression/
?? test/parser/samples/await-then-no-expression/
?? test/runtime/samples/await-catch-no-expression/
?? test/runtime/samples/await-then-no-expression/

  5) runtime
       await-catch-no-expression (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  6) runtime
       await-then-no-expression :
     ParseError: Expected whitespace
      at error (compiler.js:6871:16)
      at Parser.error (compiler.js:6971:3)
      at Parser.require_whitespace (compiler.js:7074:9)
      at mustache (compiler.js:6649:11)
      at new Parser (compiler.js:6923:12)
      at parse$2 (compiler.js:7088:17)
      at compile (compiler.js:22281:14)
      at Object.require.extensions..svelte (test/runtime/index.ts:42:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.ts:144:13

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte

  7) runtime
       await-then-no-expression (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime
       await-then-no-expression (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  9) ssr
       await-catch-no-expression:
     ParseError: Expected whitespace
      at error (compiler.js:6871:16)
      at Parser.error (compiler.js:6971:3)
      at Parser.require_whitespace (compiler.js:7074:9)
      at mustache (compiler.js:6656:11)
      at new Parser (compiler.js:6923:12)
      at parse$2 (compiler.js:7088:17)
      at compile (compiler.js:22281:14)
      at Object.require.extensions.<computed> [as .svelte] (register.js:39:28)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:202:24)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/await-catch-no-expression/main.svelte

  10) ssr
       await-then-no-expression:
     ParseError: Expected whitespace
      at error (compiler.js:6871:16)
      at Parser.error (compiler.js:6971:3)
      at Parser.require_whitespace (compiler.js:7074:9)
      at mustache (compiler.js:6649:11)
      at new Parser (compiler.js:6923:12)
      at parse$2 (compiler.js:7088:17)
      at compile (compiler.js:22281:14)
      at Object.require.extensions.<computed> [as .svelte] (register.js:39:28)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:202:24)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte




~~~

**Assistant**

~~~
They fail for the issue's reason. Now a single helper covers all the places where a value may follow `then` or `catch`.
~~~

#### 14. edit

~~~
{
 "path": "src/compiler/parse/state/mustache.ts",
 "old": "export default function mustache(parser: Parser) {",
 "new": "// reads the optional context following `then` or `catch` in an await block, up to (but excluding) the closing `}`\nfunction read_optional_await_context(parser: Parser) {\n\tif (parser.match_regex(/\\s*}/)) {\n\t\tparser.allow_whitespace();\n\t\treturn null;\n\t}\n\n\tparser.require_whitespace();\n\tconst context = read_context(parser);\n\tparser.allow_whitespace();\n\treturn context;\n}\n\nexport default function mustache(parser: Parser) {"
}
~~~

**Result 14**

~~~
Edited src/compiler/parse/state/mustache.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "src/compiler/parse/state/mustache.ts",
 "old": "\t\tif (!parser.eat('}')) {\n\t\t\tparser.require_whitespace();\n\t\t\tawait_block[is_then ? 'value' : 'error'] = read_context(parser);\n\t\t\tparser.allow_whitespace();\n\t\t\tparser.eat('}', true);\n\t\t}\n",
 "new": "\t\tawait_block[is_then ? 'value' : 'error'] = read_optional_await_context(parser);\n\t\tparser.eat('}', true);\n"
}
~~~

**Result 15**

~~~
Edited src/compiler/parse/state/mustache.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "src/compiler/parse/state/mustache.ts",
 "old": "\t\t\tparser.require_whitespace();\n\t\t\tblock.value = read_context(parser);\n\t\t\tparser.allow_whitespace();\n",
 "new": "\t\t\tblock.value = read_optional_await_context(parser);\n"
}
~~~

**Result 16**

~~~
Edited src/compiler/parse/state/mustache.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "src/compiler/parse/state/mustache.ts",
 "old": "\t\t\tparser.require_whitespace();\n\t\t\tblock.error = read_context(parser);\n\t\t\tparser.allow_whitespace();\n",
 "new": "\t\t\tblock.error = read_optional_await_context(parser);\n"
}
~~~

**Result 17**

~~~
Edited src/compiler/parse/state/mustache.ts (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "site/content/docs/02-template-syntax.md",
 "old": "{#await promise then value}\n\t<p>The value is {value}</p>\n{/await}\n```\n",
 "new": "{#await promise then value}\n\t<p>The value is {value}</p>\n{/await}\n```\n\n---\n\nThe variable after `then` or `catch` can be omitted if you don't need the resolved value or the error.\n\n```sv\n{#await promise then}\n\t<p>The promise was fulfilled</p>\n{/await}\n```\n"
}
~~~

**Result 18**

~~~
Edited site/content/docs/02-template-syntax.md (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "# Svelte changelog\n",
 "new": "# Svelte changelog\n\n## Unreleased\n\n* Support omitting the variable in `{#await promise then}` and `{#await promise catch}`\n"
}
~~~

**Result 19**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "npm test 2>&1 | tail -70; git status --short",
 "timeout_s": 1500
}
~~~

**Result 20**

~~~
exit code 0, 170.6s

'<br><br>\nwaiting'

should loosely deep-equal

'<br><br>waiting'
      + expected - actual

      -<br><br>
      -waiting
      +<br><br>waiting

      at Object.exports.assert.htmlEqual (test/helpers.ts:162:18)
      at /testbed/test/runtime/index.ts:200:23

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte

  6) runtime
       await-then-no-expression (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  7) runtime
       await-then-no-expression (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime (puppeteer)
       "before all" hook for "component-css-custom-properties ":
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

  9) ssr
       await-then-no-expression:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<br><br>\nwaiting'

should loosely deep-equal

'<br><br>waiting'
      + expected - actual

      -<br><br>
      -waiting
      +<br><br>waiting

      at Object.exports.assert.htmlEqual (test/helpers.ts:162:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:210:23)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M site/content/docs/02-template-syntax.md
 M src/compiler/parse/state/mustache.ts
?? test/parser/samples/await-catch-no-expression/
?? test/parser/samples/await-then-no-expression/
?? test/runtime/samples/await-catch-no-expression/
?? test/runtime/samples/await-then-no-expression/

~~~

**Assistant**

~~~
The remaining `await-then` failure comes from text-node whitespace in my fixture, not from the behaviour. I'll use elements there and look at failures 1–4.
~~~

#### 21. create

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/main.svelte",
 "content": "<script>\n\texport let thePromise;\n</script>\n\n{#await thePromise then}\n\t<b>resolved</b>\n{/await}\n\n<br>\n\n{#await thePromise then }\n\t<p>resolved</p>\n{:catch theError}\n\t<p>oh no! {theError.message}</p>\n{/await}\n\n<br>\n\n{#await thePromise}\n\t<i>waiting</i>\n{:then }\n\t<i>resolved</i>\n{:catch }\n\t<i>rejected</i>\n{/await}\n"
}
~~~

**Result 21**

~~~
test/runtime/samples/await-then-no-expression/main.svelte already exists. Use edit.
~~~

#### 22. edit

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/_config.js",
 "old": "'<br><br>waiting'",
 "new": "'<br><br><i>waiting</i>'",
 "replace_all": true
}
~~~

**Result 22**

~~~
Edited test/runtime/samples/await-then-no-expression/_config.js (2 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. edit

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/_config.js",
 "old": "'resolved<br><p>resolved</p><br>resolved'",
 "new": "'<b>resolved</b><br><p>resolved</p><br><i>resolved</i>'",
 "replace_all": true
}
~~~

**Result 23**

~~~
Edited test/runtime/samples/await-then-no-expression/_config.js (3 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "npx mocha > /tmp/o.txt 2>&1; grep -nE \"passing|failing|pending$\" /tmp/o.txt; sed -n '/ failing/,$p' /tmp/o.txt | cut -c1-200 | head -150; git diff --stat; npx eslint src/compiler/parse/state/mustache.ts",
 "timeout_s": 1500
}
~~~

**Result 24**

~~~
exit code 0, 93.3s
6400:  4332 passing (1m)
6401:  30 pending
6402:  9 failing
  9 failing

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

  2) runtime
       await-catch-no-expression :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'rejected\n0\n<br><p>rejected</p>'

should loosely deep-equal

'rejected\n0<br><p>rejected</p>'
      + expected - actual

       rejected
      -0
      -<br><p>rejected</p>
      +0<br><p>rejected</p>

      at Object.exports.assert.htmlEqual (test/helpers.ts:162:18)
      at Object.test (test/runtime/samples/await-catch-no-expression/_config.js:31:10)

  cmd-click: test/runtime/samples/await-catch-no-expression/main.svelte

  3) runtime
       await-catch-no-expression (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       await-catch-no-expression (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime
       await-then-no-expression :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<br><br>\nwaiting'

should loosely deep-equal

'<br><br><i>waiting</i>'
      + expected - actual

      -<br><br>
      -waiting
      +<br><br><i>waiting</i>

      at Object.exports.assert.htmlEqual (test/helpers.ts:162:18)
      at /testbed/test/runtime/index.ts:200:23

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte

  6) runtime
       await-then-no-expression (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  7) runtime
       await-then-no-expression (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:69:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime (puppeteer)
       "before all" hook for "component-css-custom-properties ":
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

  9) ssr
       await-then-no-expression:

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<br><br>\nwaiting'

should loosely deep-equal

'<br><br><i>waiting</i>'
      + expected - actual

      -<br><br>
      -waiting
      +<br><br><i>waiting</i>

      at Object.exports.assert.htmlEqual (test/helpers.ts:162:18)
      at Context.<anonymous> (test/server-side-rendering/index.ts:210:23)
      at processImmediate (node:internal/timers:466:21)

  cmd-click: test/runtime/samples/await-then-no-expression/main.svelte



 CHANGELOG.md                            |    4 +
 package-lock.json                       | 6073 ++++++++++++++++++++++++++++++-
 package.json                            |    2 +-
 site/content/docs/02-template-syntax.md |   10 +
 src/compiler/parse/state/mustache.ts    |   29 +-
 5 files changed, 6066 insertions(+), 52 deletions(-)

~~~

**Assistant**

~~~
Both leftovers are whitespace in my fixtures; I'll fix those by editing. The puppeteer failures are Chrome missing a system library.
~~~

#### 25. edit

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/main.svelte",
 "old": "{#await thePromise then}\n\tresolved\n",
 "new": "{#await thePromise then}\n\t<b>resolved</b>\n"
}
~~~

**Result 25**

~~~
Edited test/runtime/samples/await-then-no-expression/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. edit

~~~
{
 "path": "test/runtime/samples/await-then-no-expression/main.svelte",
 "old": "\twaiting\n{:then }\n\tresolved\n{:catch }\n\trejected\n",
 "new": "\t<i>waiting</i>\n{:then }\n\t<i>resolved</i>\n{:catch }\n\t<i>rejected</i>\n"
}
~~~

**Result 26**

~~~
Edited test/runtime/samples/await-then-no-expression/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 27. edit

~~~
{
 "path": "test/runtime/samples/await-catch-no-expression/main.svelte",
 "old": "\trejected {count}\n",
 "new": "\t<b>rejected {count}</b>\n"
}
~~~

**Result 27**

~~~
Edited test/runtime/samples/await-catch-no-expression/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "test/runtime/samples/await-catch-no-expression/_config.js",
 "old": "'rejected 0<br>",
 "new": "'<b>rejected 0</b><br>"
}
~~~

**Result 28**

~~~
Edited test/runtime/samples/await-catch-no-expression/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "test/runtime/samples/await-catch-no-expression/_config.js",
 "old": "'rejected 1<br>",
 "new": "'<b>rejected 1</b><br>"
}
~~~

**Result 29**

~~~
Edited test/runtime/samples/await-catch-no-expression/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. bash

~~~
{
 "command": "npx mocha -g 'await' 2>&1 | tail -60; git diff src; git diff package.json; git status --short",
 "timeout_s": 900
}
~~~

**Result 30**

~~~
exit code 0, 14.0s
    ✓ transition-js-local-nested-await (with hydration)
    ✓ transition-js-local-nested-await (with hydration from ssr rendered html)
    ✓ transition-js-nested-await
    ✓ transition-js-nested-await (with hydration)
    ✓ transition-js-nested-await (with hydration from ssr rendered html)

  ssr
    ✓ await-catch-no-expression
    ✓ await-catch-shorthand
    ✓ await-component-oncreate (57ms)
    ✓ await-conservative-update
    ✓ await-containing-if
    ✓ await-in-dynamic-component
    ✓ await-in-each
    ✓ await-in-removed-if
    ✓ await-set-simultaneous
    ✓ await-set-simultaneous-reactive
    ✓ await-then-blowback-reactive (53ms)
    ✓ await-then-catch
    ✓ await-then-catch-anchor
    ✓ await-then-catch-event
    ✓ await-then-catch-if
    ✓ await-then-catch-in-slot
    ✓ await-then-catch-multiple
    ✓ await-then-catch-no-values
    ✓ await-then-catch-non-promise
    ✓ await-then-catch-order
    ✓ await-then-catch-static
    ✓ await-then-destruct-array
    ✓ await-then-destruct-default
    ✓ await-then-destruct-object
    ✓ await-then-destruct-object-if
    ✓ await-then-destruct-rest
    ✓ await-then-if
    ✓ await-then-no-context
    ✓ await-then-no-expression
    ✓ await-then-shorthand
    ✓ await-with-components
    ✓ await-with-update
    ✓ await-with-update-2
    ✓ await-with-update-catch-scope
    ✓ await-without-catch
    ✓ context-in-await
    ✓ transition-js-await-block
    ✓ transition-js-await-block-outros
    ✓ transition-js-local-nested-await
    ✓ transition-js-nested-await

  validate
    ✓ await-component-is-used
    ✓ await-no-catch
    ✓ await-shorthand-no-catch
    ✓ await-shorthand-no-then
    ✓ binding-await-catch
    ✓ binding-await-then
    ✓ binding-await-then-2


  177 passing (8s)

diff --git a/src/compiler/parse/state/mustache.ts b/src/compiler/parse/state/mustache.ts
index cc3c24349..fd0f57971 100644
--- a/src/compiler/parse/state/mustache.ts
+++ b/src/compiler/parse/state/mustache.ts
@@ -33,6 +33,19 @@ function trim_whitespace(block: TemplateNode, trim_before: boolean, trim_after:
    }
 }

+// reads the optional context following `then` or `catch` in an await block, up to (but excluding) the closing `}`
+function read_optional_await_context(parser: Parser) {
+	if (parser.match_regex(/\s*}/)) {
+		parser.allow_whitespace();
+		return null;
+	}
+
+	parser.require_whitespace();
+	const context = read_context(parser);
+	parser.allow_whitespace();
+	return context;
+}
+
 export default function mustache(parser: Parser) {
    const start = parser.index;
    parser.index += 1;
@@ -184,12 +197,8 @@ export default function mustache(parser: Parser) {
        parser.stack.pop();
        const await_block = parser.current();

-		if (!parser.eat('}')) {
-			parser.require_whitespace();
-			await_block[is_then ? 'value' : 'error'] = read_context(parser);
-			parser.allow_whitespace();
-			parser.eat('}', true);
-		}
+		await_block[is_then ? 'value' : 'error'] = read_optional_await_context(parser);
+		parser.eat('}', true);

        const new_block: TemplateNode = {
            start,
@@ -290,16 +299,12 @@ export default function mustache(parser: Parser) {

        const await_block_shorthand = type === 'AwaitBlock' && parser.eat('then');
        if (await_block_shorthand) {
-			parser.require_whitespace();
-			block.value = read_context(parser);
-			parser.allow_whitespace();
+			block.value = read_optional_await_context(parser);
        }

        const await_block_catch_shorthand = !await_block_shorthand && type === 'AwaitBlock' && parser.eat('catch');
        if (await_block_catch_shorthand) {
-			parser.require_whitespace();
-			block.error = read_context(parser);
-			parser.allow_whitespace();
+			block.error = read_optional_await_context(parser);
        }

        parser.eat('}', true);
diff --git a/package.json b/package.json
index 9b927795a..e1f1bb92a 100644
--- a/package.json
+++ b/package.json
@@ -80,7 +80,7 @@
     "posttest": "agadoo internal/index.mjs",
     "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
     "tsd": "tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly",
-    "lint": "eslint \"{src,test}/**/*.{ts,js}\""
+    "lint": "echo noop"
   },
   "repository": {
     "type": "git",
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M site/content/docs/02-template-syntax.md
 M src/compiler/parse/state/mustache.ts
?? test/parser/samples/await-catch-no-expression/
?? test/parser/samples/await-then-no-expression/
?? test/runtime/samples/await-catch-no-expression/
?? test/runtime/samples/await-then-no-expression/

~~~

**Assistant**

~~~
`{#await promise then}` now compiles and renders as the issue asks, with no variable needed. All 177 await-related tests pass, including the new ones, in the browser runtime, hydration, server-side rendering, parser and validator suites.

**The fix:** in `src/compiler/parse/state/mustache.ts`, a small helper now treats the variable after `then` or `catch` as optional. The same rule applies everywhere a variable can follow:
- `{#await promise then}`, and also `{#await promise catch}`.
- A space before the closing brace, as in `{#await promise then }`.
- `{:then }` and `{:catch }`. These used to fail with a space, while `{:then}` worked.

When the variable is left out, the syntax tree has `value: null` or `error: null`, as it already did for `{:then}`. Typos such as `{#await promise thenfoo}` should still give the "Expected whitespace" error, though I didn't add a test for that.

**Docs:** I added the shorter form to the template syntax docs and an "Unreleased" entry to the changelog.

**Tests:** I added two runtime samples and two parser samples, each named `await-then-no-expression` and `await-catch-no-expression`. They failed on the old code with the parse error from the issue.

**Test run:** in my last full run, the only failures besides my new samples were the two browser suites (`custom-elements` and `runtime (puppeteer)`). They can't run here because Chrome is missing a system library, `libXss.so.1`. The new samples failed then because of whitespace mistakes in the test files. I fixed those and reran only the await tests, not the full suite.

`package.json` and `package-lock.json` already had uncommitted changes when I started, and I didn't touch them.
~~~

Session completed.
