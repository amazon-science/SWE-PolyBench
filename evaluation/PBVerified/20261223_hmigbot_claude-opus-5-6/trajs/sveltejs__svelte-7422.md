# sveltejs__svelte-7422

Local evaluation result: resolved.

Submitted patch SHA-256: `873b20cf07668942a0a6b129960e94b7e3a0e34911a366c062a61a8479bad76b`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -60; cat src/compiler/compile/render_dom/wrappers/KeyBlock.ts src/compiler/compile/nodes/KeyBlock.ts; ls test/runtime/samples | grep -i key; head -20 CHANGELOG.md
~~~

**Result 1**

~~~
exit code 0, 0.7s
5f020cc91 [docs] Fix REPL instructions (#7413)
fdca706e8 Update CHANGELOG.md
f58382b22 add Symbol to globals (#7419)
6a663490b [docs] fix typos in whats-new-in-svelte-april-2022.md (#7417)
687a26b78 [docs] "What's new in Svelte" April newsletter (#7377)
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.46.6",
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
    "action",
    "README.md"
  ],
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "types": "./types/runtime/index.d.ts",
      "browser": {
        "import": "./index.mjs",
        "require": "./index.js"
      },
      "node": {
        "import": "./ssr.mjs",
        "require": "./ssr.js"
      },
      "import": "./index.mjs",
      "require": "./index.js"
    },
    "./compiler": {
      "types": "./types/compiler/index.d.ts",
      "import": "./compiler.mjs",
      "require": "./compiler.js"
    },
    "./action": {
      "types": "./types/runtime/action/index.d.ts"
    },
    "./animate": {
      "types": "./types/runtime/animate/index.d.ts",
      "import": "./animate/index.mjs",
      "require": "./animate/index.js"
    },
    "./easing": {
      "types": "./types/runtime/easing/index.d.ts",
      "import": "./easing/index.mjs",
      "require": "./easing/index.js"
    },
    "./internal": {
      "types": "./types/runtime/internal/index.d.ts",
      "import": "./internal/index.mjs",
      "require": "./internal/index.js"
    },
    "./motion": {
import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import EachBlock from '../../nodes/EachBlock';
import KeyBlock from '../../nodes/KeyBlock';
import create_debugging_comment from './shared/create_debugging_comment';
import FragmentWrapper from './Fragment';
import { b, x } from 'code-red';
import { Identifier } from 'estree';

export default class KeyBlockWrapper extends Wrapper {
	node: KeyBlock;
	fragment: FragmentWrapper;
	block: Block;
	dependencies: string[];
	var: Identifier = { type: 'Identifier', name: 'key_block' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: EachBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.cannot_use_innerhtml();
		this.not_static_content();

		this.dependencies = node.expression.dynamic_dependencies();

		if (this.dependencies.length) {
			block = block.child({
				comment: create_debugging_comment(node, renderer.component),
				name: renderer.component.get_unique_name('create_key_block'),
				type: 'key'
			});
			renderer.blocks.push(block);
		}

		this.block = block;
		this.fragment = new FragmentWrapper(
			renderer,
			this.block,
			node.children,
			this,
			strip_whitespace,
			next_sibling
		);
	}

	render(block: Block, parent_node: Identifier, parent_nodes: Identifier) {
		if (this.dependencies.length === 0) {
			this.render_static_key(block, parent_node, parent_nodes);
		} else {
			this.render_dynamic_key(block, parent_node, parent_nodes);
		}
	}

	render_static_key(_block: Block, parent_node: Identifier, parent_nodes: Identifier) {
		this.fragment.render(this.block, parent_node, parent_nodes);
	}

	render_dynamic_key(block: Block, parent_node: Identifier, parent_nodes: Identifier) {
		this.fragment.render(
			this.block,
			null,
			(x`#nodes` as unknown) as Identifier
		);

		const has_transitions = !!(
			this.block.has_intro_method || this.block.has_outro_method
		);
		const dynamic = this.block.has_update_method;

		const previous_key = block.get_unique_name('previous_key');
		const snippet = this.node.expression.manipulate(block);
		block.add_variable(previous_key, snippet);

		const not_equal = this.renderer.component.component_options.immutable ? x`@not_equal` : x`@safe_not_equal`;
		const condition = x`${this.renderer.dirty(this.dependencies)} && ${not_equal}(${previous_key}, ${previous_key} = ${snippet})`;

		block.chunks.init.push(b`
			let ${this.var} = ${this.block.name}(#ctx);
		`);
		block.chunks.create.push(b`${this.var}.c();`);
		if (this.renderer.options.hydratable) {
			block.chunks.claim.push(b`${this.var}.l(${parent_nodes});`);
		}
		block.chunks.mount.push(
			b`${this.var}.m(${parent_node || '#target'}, ${
				parent_node ? 'null' : '#anchor'
			});`
		);
		const anchor = this.get_or_create_anchor(block, parent_node, parent_nodes);
		const body = b`
			${
				has_transitions
					? b`
						@group_outros();
						@transition_out(${this.var}, 1, 1, @noop);
						@check_outros();
					`
					: b`${this.var}.d(1);`
			}
			${this.var} = ${this.block.name}(#ctx);
			${this.var}.c();
			${has_transitions && b`@transition_in(${this.var})`}
			${this.var}.m(${this.get_update_mount_node(anchor)}, ${anchor});
		`;

		if (dynamic) {
			block.chunks.update.push(b`
				if (${condition}) {
					${body}
				} else {
					${this.var}.p(#ctx, #dirty);
				}
			`);
		} else {
			block.chunks.update.push(b`
				if (${condition}) {
					${body}
				}
			`);
		}

		if (has_transitions) {
			block.chunks.intro.push(b`@transition_in(${this.var})`);
			block.chunks.outro.push(b`@transition_out(${this.var})`);
		}

		block.chunks.destroy.push(b`${this.var}.d(detaching)`);
	}
}
import Expression from './shared/Expression';
import map_children from './shared/map_children';
import AbstractBlock from './shared/AbstractBlock';
import Component from '../Component';
import TemplateScope from './shared/TemplateScope';
import { TemplateNode } from '../../interfaces';
import Node from './shared/Node';

export default class KeyBlock extends AbstractBlock {
	type: 'KeyBlock';

	expression: Expression;

	constructor(component: Component, parent: Node, scope: TemplateScope, info: TemplateNode) {
		super(component, parent, scope, info);

		this.expression = new Expression(component, this, scope, info.expression);

		this.children = map_children(component, this, scope, info.children);

		this.warn_if_empty_block();
	}
}
binding-this-component-computed-key
binding-this-each-key
each-block-destructured-object-reserved-key
each-block-keyed
each-block-keyed-bind-group
each-block-keyed-changed
each-block-keyed-component-action
each-block-keyed-dyanmic-key
each-block-keyed-dynamic
each-block-keyed-dynamic-2
each-block-keyed-else
each-block-keyed-empty
each-block-keyed-html
each-block-keyed-html-b
each-block-keyed-iife
each-block-keyed-index-in-event-handler
each-block-keyed-nested
each-block-keyed-non-prop
each-block-keyed-object-identity
each-block-keyed-random-permute
each-block-keyed-recursive
each-block-keyed-shift
each-block-keyed-siblings
each-block-keyed-static
each-block-keyed-unshift
each-block-unkeyed-else-2
if-in-keyed-each
key-block
key-block-2
key-block-3
key-block-array
key-block-array-immutable
key-block-expression
key-block-expression-2
key-block-post-hydrate
key-block-static
key-block-static-if
key-block-transition
keyed-each-dev-unique
transition-js-each-block-keyed-intro
transition-js-each-block-keyed-intro-outro
transition-js-each-block-keyed-outro
transition-js-each-keyed-unchanged
transition-js-local-nested-each-keyed
transition-js-nested-each-keyed
transition-js-nested-each-keyed-2
# Svelte changelog

## Unreleased

* Add `Symbol` as a known global ([#7419](https://github.com/sveltejs/svelte/pull/7419))

## 3.46.6

* Actually include action TypeScript interface in published package ([#7407](https://github.com/sveltejs/svelte/pull/7407))

## 3.46.5

* Add TypeScript interfaces for typing actions ([#6538](https://github.com/sveltejs/svelte/issues/6538))
* Do not generate `unused-export-let` warning inside `<script context="module">` blocks ([#7055](https://github.com/sveltejs/svelte/issues/7055))
* Do not collapse whitespace-only CSS vars ([#7152](https://github.com/sveltejs/svelte/issues/7152))
* Add `aria-description` to the list of allowed ARIA attributes ([#7301](https://github.com/sveltejs/svelte/issues/7301))
* Fix attribute escaping during SSR ([#7327](https://github.com/sveltejs/svelte/issues/7327))
* Prevent `.innerHTML` optimization from being used when `style:` directive is present ([#7386](https://github.com/sveltejs/svelte/issues/7386))

## 3.46.4

~~~

#### 2. bash

~~~
cat src/compiler/compile/render_dom/wrappers/IfBlock.ts src/compiler/compile/render_dom/wrappers/AwaitBlock.ts; grep -rn "dynamic_dependencies\|is_dynamic\|\.dynamic\b" src/compiler | grep -v "^src/compiler/compile/render_dom/wrappers/\(If\|Await\)Block"
~~~

**Result 2**

~~~
exit code 0, 0.2s
import Wrapper from './shared/Wrapper';
import Renderer from '../Renderer';
import Block from '../Block';
import EachBlock from '../../nodes/EachBlock';
import IfBlock from '../../nodes/IfBlock';
import create_debugging_comment from './shared/create_debugging_comment';
import ElseBlock from '../../nodes/ElseBlock';
import FragmentWrapper from './Fragment';
import { b, x } from 'code-red';
import { walk } from 'estree-walker';
import { is_head } from './shared/is_head';
import { Identifier, Node } from 'estree';
import { push_array } from '../../../utils/push_array';

function is_else_if(node: ElseBlock) {
	return (
		node && node.children.length === 1 && node.children[0].type === 'IfBlock'
	);
}

class IfBlockBranch extends Wrapper {
	block: Block;
	fragment: FragmentWrapper;
	dependencies?: string[];
	condition?: any;
	snippet?: Node;
	is_dynamic: boolean;

	var = null;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: IfBlockWrapper,
		node: IfBlock | ElseBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		const { expression } = (node as IfBlock);
		const is_else = !expression;

		if (expression) {
			this.dependencies = expression.dynamic_dependencies();

			// TODO is this the right rule? or should any non-reference count?
			// const should_cache = !is_reference(expression.node, null) && dependencies.length > 0;
			let should_cache = false;
			walk(expression.node, {
				enter(node) {
					if (node.type === 'CallExpression' || node.type === 'NewExpression') {
						should_cache = true;
					}
				}
			});

			if (should_cache) {
				this.condition = block.get_unique_name('show_if');
				this.snippet = (expression.manipulate(block) as Node);
			} else {
				this.condition = expression.manipulate(block);
			}
		}

		this.block = block.child({
			comment: create_debugging_comment(node, parent.renderer.component),
			name: parent.renderer.component.get_unique_name(
				is_else ? 'create_else_block' : 'create_if_block'
			),
			type: (node as IfBlock).expression ? 'if' : 'else'
		});

		this.fragment = new FragmentWrapper(renderer, this.block, node.children, parent, strip_whitespace, next_sibling);

		this.is_dynamic = this.block.dependencies.size > 0;
	}
}

export default class IfBlockWrapper extends Wrapper {
	node: IfBlock;
	branches: IfBlockBranch[];
	needs_update = false;

	var: Identifier = { type: 'Identifier', name: 'if_block' };

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: EachBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.cannot_use_innerhtml();
		this.not_static_content();

		this.branches = [];

		const blocks: Block[] = [];
		let is_dynamic = false;
		let has_intros = false;
		let has_outros = false;

		const create_branches = (node: IfBlock) => {
			const branch = new IfBlockBranch(
				renderer,
				block,
				this,
				node,
				strip_whitespace,
				next_sibling
			);

			this.branches.push(branch);

			blocks.push(branch.block);
			block.add_dependencies(node.expression.dependencies);

			if (branch.block.dependencies.size > 0) {
				// the condition, or its contents, is dynamic
				is_dynamic = true;
				block.add_dependencies(branch.block.dependencies);
			}

			if (branch.dependencies && branch.dependencies.length > 0) {
				// the condition itself is dynamic
				this.needs_update = true;
			}

			if (branch.block.has_intros) has_intros = true;
			if (branch.block.has_outros) has_outros = true;

			if (is_else_if(node.else)) {
				create_branches(node.else.children[0] as IfBlock);
			} else if (node.else) {
				const branch = new IfBlockBranch(
					renderer,
					block,
					this,
					node.else,
					strip_whitespace,
					next_sibling
				);

				this.branches.push(branch);

				blocks.push(branch.block);

				if (branch.block.dependencies.size > 0) {
					is_dynamic = true;
					block.add_dependencies(branch.block.dependencies);
				}

				if (branch.block.has_intros) has_intros = true;
				if (branch.block.has_outros) has_outros = true;
			}
		};

		create_branches(this.node);

		blocks.forEach(block => {
			block.has_update_method = is_dynamic;
			block.has_intro_method = has_intros;
			block.has_outro_method = has_outros;
		});

		push_array(renderer.blocks, blocks);
	}

	render(
		block: Block,
		parent_node: Identifier,
		parent_nodes: Identifier
	) {
		const name = this.var;

		const needs_anchor = this.next ? !this.next.is_dom_node() : !parent_node || !this.parent.is_dom_node();
		const anchor = needs_anchor
			? block.get_unique_name(`${this.var.name}_anchor`)
			: (this.next && this.next.var) || 'null';

		const has_else = !(this.branches[this.branches.length - 1].condition);
		const if_exists_condition = has_else ? null : name;

		const dynamic = this.branches[0].block.has_update_method; // can use [0] as proxy for all, since they necessarily have the same value
		const has_intros = this.branches[0].block.has_intro_method;
		const has_outros = this.branches[0].block.has_outro_method;
		const has_transitions = has_intros || has_outros;

		const vars = { name, anchor, if_exists_condition, has_else, has_transitions };

		const detaching = parent_node && !is_head(parent_node) ? null : 'detaching';

		if (this.node.else) {
			this.branches.forEach(branch => {
				if (branch.snippet) block.add_variable(branch.condition);
			});

			if (has_outros) {
				this.render_compound_with_outros(block, parent_node, parent_nodes, dynamic, vars, detaching);

				block.chunks.outro.push(b`@transition_out(${name});`);
			} else {
				this.render_compound(block, parent_node, parent_nodes, dynamic, vars, detaching);
			}
		} else {
			this.render_simple(block, parent_node, parent_nodes, dynamic, vars, detaching);

			if (has_outros) {
				block.chunks.outro.push(b`@transition_out(${name});`);
			}
		}

		if (if_exists_condition) {
			block.chunks.create.push(b`if (${if_exists_condition}) ${name}.c();`);
		}
...[13962 characters omitted]...
'#ctx') : null;

		const get_context = this.block.renderer.component.get_unique_name(`get_${this.status}_context`);
		this.block.renderer.blocks.push(b`
			function ${get_context}(#ctx) {
				${props}
				${const_tags_props}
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
src/compiler/compile/render_dom/wrappers/Slot.ts:11:import is_dynamic from './shared/is_dynamic';
src/compiler/compile/render_dom/wrappers/Slot.ts:88:			const spread_dynamic_dependencies = new Set<string>();
src/compiler/compile/render_dom/wrappers/Slot.ts:92:					add_to_set(spread_dynamic_dependencies, Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name)));
src/compiler/compile/render_dom/wrappers/Slot.ts:94:					const dynamic_dependencies = Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name));
src/compiler/compile/render_dom/wrappers/Slot.ts:96:					if (dynamic_dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/Slot.ts:97:						changes.properties.push(p`${attribute.name}: ${renderer.dirty(dynamic_dependencies)}`);
src/compiler/compile/render_dom/wrappers/Slot.ts:107:			if (spread_dynamic_dependencies.size) {
src/compiler/compile/render_dom/wrappers/Slot.ts:110:					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))};
src/compiler/compile/render_dom/wrappers/Slot.ts:161:		const dynamic_dependencies = Array.from(this.dependencies).filter((name) => this.is_dependency_dynamic(name));
src/compiler/compile/render_dom/wrappers/Slot.ts:163:		const fallback_dynamic_dependencies = has_fallback
src/compiler/compile/render_dom/wrappers/Slot.ts:167:		let condition = renderer.dirty(dynamic_dependencies);
src/compiler/compile/render_dom/wrappers/Slot.ts:196:		let fallback_condition = renderer.dirty(fallback_dynamic_dependencies);
src/compiler/compile/render_dom/wrappers/Slot.ts:203:		const fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`
src/compiler/compile/render_dom/wrappers/Slot.ts:235:		return is_dynamic(variable);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:17:	is_dynamic: boolean;
src/compiler/compile/render_dom/wrappers/EachBlock.ts:46:		this.is_dynamic = this.block.dependencies.size > 0;
src/compiler/compile/render_dom/wrappers/EachBlock.ts:178:			if (this.else.is_dynamic) {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:226:		this.node.expression.dynamic_dependencies().forEach((dependency: string) => {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:230:			this.node.key.dynamic_dependencies().forEach((dependency: string) => {
src/compiler/compile/render_dom/wrappers/Title.ts:27:		const is_dynamic = !!this.node.children.find(node => node.type !== 'Text');
src/compiler/compile/render_dom/wrappers/Title.ts:29:		if (is_dynamic) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:13:import is_dynamic from '../shared/is_dynamic';
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:201:				if (is_let || is_dynamic(variable)) fragment_dependencies.add(name);
src/compiler/compile/render_dom/wrappers/KeyBlock.ts:31:		this.dependencies = node.expression.dynamic_dependencies();
src/compiler/compile/render_dom/wrappers/shared/is_dynamic.ts:4:export default function is_dynamic(variable: Var) {
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:24:		return this.node.expression.contextual_dependencies.size === 0 && this.node.expression.dynamic_dependencies().length === 0;
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:31:		const dependencies = this.node.expression.dynamic_dependencies();
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:22:		dependencies = expression.dynamic_dependencies();
src/compiler/compile/render_dom/wrappers/Element/index.ts:28:import is_dynamic from '../shared/is_dynamic';
src/compiler/compile/render_dom/wrappers/Element/index.ts:860:			if (this.node.animation.expression.dynamic_dependencies().length) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:905:				const any_dynamic_dependencies = all_dependencies.some((dep) => {
src/compiler/compile/render_dom/wrappers/Element/index.ts:907:					return !variable || is_dynamic(variable);
src/compiler/compile/render_dom/wrappers/Element/index.ts:909:				if (any_dynamic_dependencies) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:936:			const dependencies = expression.dynamic_dependencies();
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:28:			if (is_dynamic(prop.value)) {
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:36:							add_to_set(prop_dependencies, chunk.dynamic_dependencies());
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:188:function is_dynamic(value: Array<Text | Expression>) {
src/compiler/compile/nodes/Attribute.ts:65:		if (this.is_spread) return this.expression.dynamic_dependencies();
src/compiler/compile/nodes/Attribute.ts:70:				add_to_set(dependencies, chunk.dynamic_dependencies());
src/compiler/compile/nodes/EventHandler.ts:62:		return this.expression.dynamic_dependencies().length > 0;
src/compiler/compile/nodes/shared/Expression.ts:10:import is_dynamic from '../../render_dom/wrappers/shared/is_dynamic';
src/compiler/compile/nodes/shared/Expression.ts:168:	dynamic_dependencies() {
src/compiler/compile/nodes/shared/Expression.ts:174:			return is_dynamic(variable);

~~~

#### 3. bash

~~~
cat src/compiler/compile/render_dom/Block.ts src/compiler/compile/render_dom/wrappers/Slot.ts src/runtime/internal/utils.ts | head -900
~~~

**Result 3**

~~~
exit code 0, 0.2s
import Renderer from './Renderer';
import Wrapper from './wrappers/shared/Wrapper';
import { b, x } from 'code-red';
import { Node, Identifier, ArrayPattern } from 'estree';
import { is_head } from './wrappers/shared/is_head';

export interface Bindings {
	object: Identifier;
	property: Identifier;
	snippet: Node;
	store: string;
	modifier: (node: Node) => Node;
}

export interface BlockOptions {
	parent?: Block;
	name: Identifier;
	type: string;
	renderer?: Renderer;
	comment?: string;
	key?: Identifier;
	bindings?: Map<string, Bindings>;
	dependencies?: Set<string>;
}

export default class Block {
	parent?: Block;
	renderer: Renderer;
	name: Identifier;
	type: string;
	comment?: string;

	wrappers: Wrapper[];

	key: Identifier;
	first: Identifier;

	dependencies: Set<string> = new Set();

	bindings: Map<string, Bindings>;
	binding_group_initialised: Set<string> = new Set();

	chunks: {
		declarations: Array<Node | Node[]>;
		init: Array<Node | Node[]>;
		create: Array<Node | Node[]>;
		claim: Array<Node | Node[]>;
		hydrate: Array<Node | Node[]>;
		mount: Array<Node | Node[]>;
		measure: Array<Node | Node[]>;
		fix: Array<Node | Node[]>;
		animate: Array<Node | Node[]>;
		intro: Array<Node | Node[]>;
		update: Array<Node | Node[]>;
		outro: Array<Node | Node[]>;
		destroy: Array<Node | Node[]>;
	};

	event_listeners: Node[] = [];

	maintain_context: boolean;
	has_animation: boolean;
	has_intros: boolean;
	has_outros: boolean;
	has_intro_method: boolean; // could have the method without the transition, due to siblings
	has_outro_method: boolean;
	outros: number;

	aliases: Map<string, Identifier>;
	variables: Map<string, { id: Identifier; init?: Node }> = new Map();
	get_unique_name: (name: string) => Identifier;

	has_update_method = false;
	autofocus?: { element_var: string, condition_expression?: any };

	constructor(options: BlockOptions) {
		this.parent = options.parent;
		this.renderer = options.renderer;
		this.name = options.name;
		this.type = options.type;
		this.comment = options.comment;

		this.wrappers = [];

		// for keyed each blocks
		this.key = options.key;
		this.first = null;

		this.bindings = options.bindings;

		this.chunks = {
			declarations: [],
			init: [],
			create: [],
			claim: [],
			hydrate: [],
			mount: [],
			measure: [],
			fix: [],
			animate: [],
			intro: [],
			update: [],
			outro: [],
			destroy: []
		};

		this.has_animation = false;
		this.has_intro_method = false; // a block could have an intro method but not intro transitions, e.g. if a sibling block has intros
		this.has_outro_method = false;
		this.outros = 0;

		this.get_unique_name = this.renderer.component.get_unique_name_maker();

		this.aliases = new Map();
		if (this.key) this.aliases.set('key', this.get_unique_name('key'));
	}

	assign_variable_names() {
		const seen: Set<string> = new Set();
		const dupes: Set<string> = new Set();

		let i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;

			if (seen.has(wrapper.var.name)) {
				dupes.add(wrapper.var.name);
			}

			seen.add(wrapper.var.name);
		}

		const counts = new Map();
		i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;

			let suffix = '';
			if (dupes.has(wrapper.var.name)) {
				const i = counts.get(wrapper.var.name) || 0;
				counts.set(wrapper.var.name, i + 1);
				suffix = i;
			}
			wrapper.var.name = this.get_unique_name(wrapper.var.name + suffix).name;
		}
	}

	add_dependencies(dependencies: Set<string>) {
		dependencies.forEach(dependency => {
			this.dependencies.add(dependency);
		});

		this.has_update_method = true;
		if (this.parent) {
			this.parent.add_dependencies(dependencies);
		}
	}

	add_element(
		id: Identifier,
		render_statement: Node,
		claim_statement: Node,
		parent_node: Node,
		no_detach?: boolean
	) {
		this.add_variable(id);
		this.chunks.create.push(b`${id} = ${render_statement};`);

		if (this.renderer.options.hydratable) {
			this.chunks.claim.push(b`${id} = ${claim_statement || render_statement};`);
		}

		if (parent_node) {
			this.chunks.mount.push(b`@append(${parent_node}, ${id});`);
			if (is_head(parent_node) && !no_detach) this.chunks.destroy.push(b`@detach(${id});`);
		} else {
			this.chunks.mount.push(b`@insert(#target, ${id}, #anchor);`);
			if (!no_detach) this.chunks.destroy.push(b`if (detaching) @detach(${id});`);
		}
	}

	add_intro(local?: boolean) {
		this.has_intros = this.has_intro_method = true;
		if (!local && this.parent) this.parent.add_intro();
	}

	add_outro(local?: boolean) {
		this.has_outros = this.has_outro_method = true;
		this.outros += 1;
		if (!local && this.parent) this.parent.add_outro();
	}

	add_animation() {
		this.has_animation = true;
	}

	add_variable(id: Identifier, init?: Node) {
		if (this.variables.has(id.name)) {
			throw new Error(
				`Variable '${id.name}' already initialised with a different value`
			);
		}

		this.variables.set(id.name, { id, init });
	}

	alias(name: string) {
		if (!this.aliases.has(name)) {
			this.aliases.set(name, this.get_unique_name(name));
		}

		return this.aliases.get(name);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, { key: null }, options, { parent: this }));
	}

	get_contents(key?: any) {
		const { dev } = this.renderer.options;

		if (this.has_outros) {
			this.add_variable({ type: 'Identifier', name: '#current' });

			if (this.chunks.intro.length > 0) {
				this.chunks.intro.push(b`#current = true;`);
				this.chunks.mount.push(b`#current = true;`);
			}

			if (this.chunks.outro.length > 0) {
				this.chunks.outro.push(b`#current = false;`);
			}
		}

		if (this.autofocus) {
			if (this.autofocus.condition_expression) {
				this.chunks.mount.push(b`if (${this.autofocus.condition_expression}) ${this.autofocus.element_var}.focus();`);
			} else {
				this.chunks.mount.push(b`${this.autofocus.element_var}.focus();`);
			}
		}

		this.render_listeners();
...[7486 characters omitted]...
ntro();
		block.add_outro();
	}

	render(
		block: Block,
		parent_node: Identifier,
		parent_nodes: Identifier
	) {
		const { renderer } = this;

		const { slot_name } = this.node;

		if (this.slot_block) {
			block = this.slot_block;
		}

		let get_slot_changes_fn;
		let get_slot_spread_changes_fn;
		let get_slot_context_fn;

		if (this.node.values.size > 0) {
			get_slot_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_changes`);
			get_slot_context_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_context`);

			const changes = x`{}` as ObjectExpression;

			const spread_dynamic_dependencies = new Set<string>();

			this.node.values.forEach(attribute => {
				if (attribute.type === 'Spread') {
					add_to_set(spread_dynamic_dependencies, Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name)));
				} else {
					const dynamic_dependencies = Array.from(attribute.dependencies).filter((name) => this.is_dependency_dynamic(name));

					if (dynamic_dependencies.length > 0) {
						changes.properties.push(p`${attribute.name}: ${renderer.dirty(dynamic_dependencies)}`);
					}
				}
			});

			renderer.blocks.push(b`
				const ${get_slot_changes_fn} = #dirty => ${changes};
				const ${get_slot_context_fn} = #ctx => ${get_slot_data(this.node.values, block)};
			`);

			if (spread_dynamic_dependencies.size) {
				get_slot_spread_changes_fn = renderer.component.get_unique_name(`get_${sanitize(slot_name)}_slot_spread_changes`);
				renderer.blocks.push(b`
					const ${get_slot_spread_changes_fn} = #dirty => ${renderer.dirty(Array.from(spread_dynamic_dependencies))};
				`);
			}
		} else {
			get_slot_changes_fn = 'null';
			get_slot_context_fn = 'null';
		}

		let has_fallback = !!this.fallback;
		if (this.fallback) {
			this.fragment.render(this.fallback, null, x`#nodes` as Identifier);
			has_fallback = this.fallback.has_content();
			if (!has_fallback) {
				renderer.remove_block(this.fallback);
			}
		}

		const slot = block.get_unique_name(`${sanitize(slot_name)}_slot`);
		const slot_definition = block.get_unique_name(`${sanitize(slot_name)}_slot_template`);
		const slot_or_fallback = has_fallback ? block.get_unique_name(`${sanitize(slot_name)}_slot_or_fallback`) : slot;

		block.chunks.init.push(b`
			const ${slot_definition} = ${renderer.reference('#slots')}.${slot_name};
			const ${slot} = @create_slot(${slot_definition}, #ctx, ${renderer.reference('$$scope')}, ${get_slot_context_fn});
			${has_fallback ? b`const ${slot_or_fallback} = ${slot} || ${this.fallback.name}(#ctx);` : null}
		`);

		block.chunks.create.push(
			b`if (${slot_or_fallback}) ${slot_or_fallback}.c();`
		);

		if (renderer.options.hydratable) {
			block.chunks.claim.push(
				b`if (${slot_or_fallback}) ${slot_or_fallback}.l(${parent_nodes});`
			);
		}

		block.chunks.mount.push(b`
			if (${slot_or_fallback}) {
				${slot_or_fallback}.m(${parent_node || '#target'}, ${parent_node ? 'null' : '#anchor'});
			}
		`);

		block.chunks.intro.push(
			b`@transition_in(${slot_or_fallback}, #local);`
		);

		block.chunks.outro.push(
			b`@transition_out(${slot_or_fallback}, #local);`
		);

		const dynamic_dependencies = Array.from(this.dependencies).filter((name) => this.is_dependency_dynamic(name));

		const fallback_dynamic_dependencies = has_fallback
			? Array.from(this.fallback.dependencies).filter((name) => this.is_dependency_dynamic(name))
			: [];

		let condition = renderer.dirty(dynamic_dependencies);
		if (block.has_outros) {
			condition = x`!#current || ${condition}`;
		}

		// conditions to treat everything as dirty
		const all_dirty_conditions = [
			get_slot_spread_changes_fn ? x`${get_slot_spread_changes_fn}(#dirty)` : null,
			block.has_outros ? x`!#current` : null
		].filter(Boolean);
		const all_dirty_condition = all_dirty_conditions.length ? all_dirty_conditions.reduce((condition1, condition2) => x`${condition1} || ${condition2}`) : null;

		let slot_update;
		if (all_dirty_condition) {
			const dirty = x`${all_dirty_condition} ? @get_all_dirty_from_scope(${renderer.reference('$$scope')}) : @get_slot_changes(${slot_definition}, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn})`;

			slot_update = b`
				if (${slot}.p && ${condition}) {
					@update_slot_base(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, ${dirty}, ${get_slot_context_fn});
				}
			`;
		} else {
			slot_update = b`
				if (${slot}.p && ${condition}) {
					@update_slot(${slot}, ${slot_definition}, #ctx, ${renderer.reference('$$scope')}, #dirty, ${get_slot_changes_fn}, ${get_slot_context_fn});
				}
			`;
		}

		let fallback_condition = renderer.dirty(fallback_dynamic_dependencies);
		let fallback_dirty = x`#dirty`;
		if (block.has_outros) {
			fallback_condition = x`!#current || ${fallback_condition}`;
			fallback_dirty = x`!#current ? ${renderer.get_initial_dirty()} : ${fallback_dirty}`;
		}

		const fallback_update = has_fallback && fallback_dynamic_dependencies.length > 0 && b`
			if (${slot_or_fallback} && ${slot_or_fallback}.p && ${fallback_condition}) {
				${slot_or_fallback}.p(#ctx, ${fallback_dirty});
			}
		`;

		if (fallback_update) {
			block.chunks.update.push(b`
				if (${slot}) {
					${slot_update}
				} else {
					${fallback_update}
				}
			`);
		} else {
			block.chunks.update.push(b`
				if (${slot}) {
					${slot_update}
				}
			`);
		}

		block.chunks.destroy.push(
			b`if (${slot_or_fallback}) ${slot_or_fallback}.d(detaching);`
		);
	}

	is_dependency_dynamic(name: string) {
		if (name === '$$scope') return true;
		if (this.node.scope.is_let(name)) return true;
		if (is_reserved_keyword(name)) return true;
		const variable = this.renderer.component.var_lookup.get(name);
		return is_dynamic(variable);
	}
}
import { Readable } from 'svelte/store';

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

export function run_all(fns: Function[]) {
	fns.forEach(run);
}

export function is_function(thing: any): thing is Function {
	return typeof thing === 'function';
}

export function safe_not_equal(a, b) {
	return a != a ? b == b : a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

let src_url_equal_anchor;

export function src_url_equal(element_src, url) {
	if (!src_url_equal_anchor) {
		src_url_equal_anchor = document.createElement('a');
	}
	src_url_equal_anchor.href = url;
	return element_src === src_url_equal_anchor.href;
}

export function not_equal(a, b) {
	return a != a ? b == b : a !== b;
}

export function is_empty(obj) {
	return Object.keys(obj).length === 0;
}

export function validate_store(store, name) {
	if (store != null && typeof store.subscribe !== 'function') {
		throw new Error(`'${name}' is not a store with a 'subscribe' method`);
	}
}

export function subscribe(store, ...callbacks) {
	if (store == null) {
		return noop;
	}
	const unsub = store.subscribe(...callbacks);
	return unsub.unsubscribe ? () => unsub.unsubscribe() : unsub;
}

export function get_store_value<T>(store: Readable<T>): T {
	let value;
	subscribe(store, _ => value = _)();
	return value;
}

export function component_subscribe(component, store, callback) {
	component.$$.on_destroy.push(subscribe(store, callback));
}

export function create_slot(definition, ctx, $$scope, fn) {
	if (definition) {
		const slot_ctx = get_slot_context(definition, ctx, $$scope, fn);
		return definition[0](slot_ctx);
	}
}

function get_slot_context(definition, ctx, $$scope, fn) {
	return definition[1] && fn
		? assign($$scope.ctx.slice(), definition[1](fn(ctx)))
		: $$scope.ctx;
}

export function get_slot_changes(definition, $$scope, dirty, fn) {
	if (definition[2] && fn) {
		const lets = definition[2](fn(dirty));

		if ($$scope.dirty === undefined) {
			return lets;
		}

		if (typeof lets === 'object') {
			const merged = [];
			const len = Math.max($$scope.dirty.length, lets.length);
			for (let i = 0; i < len; i += 1) {
				merged[i] = $$scope.dirty[i] | lets[i];
			}

			return merged;
		}

		return $$scope.dirty | lets;
	}

	return $$scope.dirty;
}

export function update_slot_base(slot, slot_definition, ctx, $$scope, slot_changes, get_slot_context_fn) {
	if (slot_changes) {
		const slot_context = get_slot_context(slot_definition, ctx, $$scope, get_slot_context_fn);
		slot.p(slot_context, slot_changes);
	}
}

export function update_slot(slot, slot_definition, ctx, $$scope, dirty, get_slot_changes_fn, get_slot_context_fn) {
	const slot_changes = get_slot_changes(slot_definition, $$scope, dirty, get_slot_changes_fn);
	update_slot_base(slot, slot_definition, ctx, $$scope, slot_changes, get_slot_context_fn);
}

export function get_all_dirty_from_scope($$scope) {
	if ($$scope.ctx.length > 32) {
		const dirty = [];
		const length = $$scope.ctx.length / 32;
		for (let i = 0; i < length; i++) {
			dirty[i] = -1;
		}
		return dirty;
	}
	return -1;
}

export function exclude_internal_props(props) {
	const result = {};
	for (const k in props) if (k[0] !== '$') result[k] = props[k];
	return result;
}

export function compute_rest_props(props, keys) {
	const rest = {};
	keys = new Set(keys);
	for (const k in props) if (!keys.has(k) && k[0] !== '$') rest[k] = props[k];
	return rest;
}

export function compute_slots(slots) {
	const result = {};
	for (const key in slots) {
		result[key] = true;
	}
	return result;
}

export function once(fn) {
	let ran = false;
	return function(this: any, ...args) {
		if (ran) return;

~~~

**Solver note**

~~~
KeyBlockWrapper likely never registers its expression's dependencies on the enclosing block, unlike if, each and await, so a slot using only the key variable would miss updates. I'm checking how those are tested before writing any tests.


~~~

#### 4. bash

~~~
cd test/runtime/samples; for d in key-block key-block-3 key-block-static-if key-block-transition key-block-expression-2; do echo "=== $d"; for f in $d/*; do echo "--- $f"; cat $f; done; done; ls | grep -i "slot" ; cd /testbed; git log --oneline -8 -- src/compiler/compile/render_dom/wrappers/KeyBlock.ts; ls test/js/samples | grep -i key
~~~

**Result 4**

~~~
exit code 0, 0.5s
=== key-block
--- key-block/_config.js
export default {
	html: '<div>0</div><div>0</div>',
	async test({ assert, component, target }) {
		let [div1, div2] = target.querySelectorAll('div');

		component.value = 5;
		assert.htmlEqual(target.innerHTML, '<div>5</div><div>0</div>');
		assert.notStrictEqual(div1, target.querySelectorAll('div')[0]);
		assert.strictEqual(div2, target.querySelectorAll('div')[1]);
		[div1, div2] = target.querySelectorAll('div');

		component.reactive = 10;
		assert.htmlEqual(target.innerHTML, '<div>5</div><div>10</div>');
		assert.strictEqual(div1, target.querySelectorAll('div')[0]);
		assert.strictEqual(div2, target.querySelectorAll('div')[1]);
	}
};
--- key-block/main.svelte
<script>
	export let value = 0;
	export let reactive = 0;
</script>

{#key value}
	<div>{value}</div>
{/key}

<div>{reactive}</div>=== key-block-3
--- key-block-3/_config.js
// key is not used in the template
export default {
	html: '<div></div>',
	async test({ assert, component, target }) {
		const div = target.querySelector('div');

		component.value = 5;
		assert.htmlEqual(target.innerHTML, '<div></div>');
		assert.notStrictEqual(div, target.querySelector('div'));
	}
};
--- key-block-3/main.svelte
<script>
	export let value = 0;
</script>

{#key value}
	<div />
{/key}=== key-block-static-if
--- key-block-static-if/_config.js
export default {
	html: `
		<section>
			<div>Second</div>
		</section>
		<button>Click</button>
	`,
	async test({ assert, target, window }) {
		const button = target.querySelector('button');

		await button.dispatchEvent(new window.Event('click'));

		assert.htmlEqual(target.innerHTML, `
			<section>
				<div>First</div>
				<div>Second</div>
			</section>
			<button>Click</button>
		`);
	}
};
--- key-block-static-if/main.svelte
<script>
	let slide = 0;
	let num = false;

	const changeNum = () => num = !num;
</script>

<section>
	{#key slide}
		{#if num}
			<div>First</div>
		{/if}
	{/key}
	<div>Second</div>
</section>

<button on:click={changeNum}>Click</button>=== key-block-transition
--- key-block-transition/_config.js
export default {
	html: '<div>0</div>',
	async test({ assert, component, target, raf }) {
		component.value = 2;

		const [div1, div2] = target.querySelectorAll('div');

		assert.htmlEqual(div1.outerHTML, '<div>0</div>');
		assert.htmlEqual(div2.outerHTML, '<div>2</div>');

		raf.tick(0);

		assert.equal(div1.foo, 1);
		assert.equal(div1.oof, 0);

		assert.equal(div2.foo, 0);
		assert.equal(div2.oof, 1);

		raf.tick(200);

		assert.htmlEqual(target.innerHTML, '<div>2</div>');
		assert.equal(div2, target.querySelector('div'));
	}
};
--- key-block-transition/main.svelte
<script>
	export let value = 0;

	function foo(node, params) {
		return {
			duration: 100,
			tick: (t, u) => {
				node.foo = t;
				node.oof = u;
			}
		};
	}
</script>

{#key value}
	<div transition:foo>{value}</div>
{/key}=== key-block-expression-2
--- key-block-expression-2/_config.js
export default {
	html: '<div>3</div>',
	async test({ assert, component, target }) {
		const div = target.querySelector('div');

		await component.mutate();
		assert.htmlEqual(target.innerHTML, '<div>5</div>');
		assert.strictEqual(div, target.querySelector('div'));

		await component.reassign();
		assert.htmlEqual(target.innerHTML, '<div>7</div>');
		assert.strictEqual(div, target.querySelector('div'));

		await component.changeKey();
		assert.htmlEqual(target.innerHTML, '<div>7</div>');
		assert.notStrictEqual(div, target.querySelector('div'));
	}
};
--- key-block-expression-2/main.svelte
<script>
	let obj = { key: 1, value: 3 };

	export function mutate() {
		obj.value = 5;
	}
	export function reassign() {
		obj = { key: 1, value: 7 };
	}
	export function changeKey() {
		obj.key = 3;
	}
</script>

{#key obj.key}
	<div>{obj.value}</div>
{/key}$$slot
await-then-catch-in-slot
bitmask-overflow-slot
bitmask-overflow-slot-2
bitmask-overflow-slot-3
bitmask-overflow-slot-4
bitmask-overflow-slot-5
bitmask-overflow-slot-6
component-slot-attribute-order
component-slot-binding-dimensions-destroys-cleanly
component-slot-chained
component-slot-component-named
component-slot-component-named-b
component-slot-component-named-c
component-slot-context-props-each
component-slot-context-props-each-nested
component-slot-context-props-let
component-slot-default
component-slot-duplicate-error
component-slot-duplicate-error-2
component-slot-duplicate-error-3
component-slot-duplicate-error-4
component-slot-dynamic
component-slot-each-block
component-slot-empty
component-slot-empty-b
component-slot-fallback
component-slot-fallback-2
component-slot-fallback-3
component-slot-fallback-4
component-slot-fallback-5
component-slot-fallback-6
component-slot-fallback-empty
component-slot-if-block
component-slot-if-block-before-node
component-slot-if-else-block-before-node
component-slot-let
component-slot-let-aliased
component-slot-let-b
component-slot-let-c
component-slot-let-d
component-slot-let-destructured
component-slot-let-destructured-2
component-slot-let-e
component-slot-let-f
component-slot-let-g
component-slot-let-in-binding
component-slot-let-in-slot
component-slot-let-missing-prop
component-slot-let-named
component-slot-let-static
component-slot-name-with-hyphen
component-slot-named
component-slot-named-b
component-slot-named-c
component-slot-named-inherits-default-lets
component-slot-names-sanitized
component-slot-nested
component-slot-nested-component
component-slot-nested-error
component-slot-nested-error-2
component-slot-nested-error-3
component-slot-nested-if
component-slot-nested-in-element
component-slot-nested-in-slot
component-slot-slot
component-slot-spread
component-slot-spread-props
component-slot-static-and-dynamic
component-slot-used-with-default-event
component-slot-warning
component-svelte-slot
component-svelte-slot-2
component-svelte-slot-let
component-svelte-slot-let-aliased
component-svelte-slot-let-b
component-svelte-slot-let-c
component-svelte-slot-let-d
component-svelte-slot-let-destructured
component-svelte-slot-let-destructured-2
component-svelte-slot-let-e
component-svelte-slot-let-f
component-svelte-slot-let-in-binding
component-svelte-slot-let-in-slot
component-svelte-slot-let-named
component-svelte-slot-let-static
component-svelte-slot-nested
dynamic-component-slot
props-reactive-slot
raw-mustache-inside-slot
slot-if-block-update-no-anchor
slot-in-custom-element
svg-slot-namespace
transition-js-slot
transition-js-slot-2
transition-js-slot-3
transition-js-slot-4-cancelled
transition-js-slot-5-cancelled-overflow
transition-js-slot-6-spread-cancelled
transition-js-slot-7-spread-cancelled-overflow
transition-js-slot-fallback
24c44b917 fix order of html tags with {#if} in {#key} block (#5685)
229a16d6e upgrade ESLint config (#5472)
fa7c780ba {#key} block (#5397)
css-shadow-dom-keyframes
each-block-keyed
each-block-keyed-animated

~~~

#### 5. bash

~~~
sed -n 60,140p package.json | grep -n -A25 '"scripts"'; cat .mocharc* mocha.opts test/mocha.opts 2>/dev/null; sed -n 60,190p src/compiler/compile/nodes/shared/Expression.ts; sed -n 170,225p src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts; grep -rn "add_dependencies" src/compiler/compile/render_dom; ls compiler.js internal; git check-ignore compiler.js internal/index.js
~~~

**Result 5**

~~~
exit code 0, 0.5s
29:  "scripts": {
30-    "test": "mocha --exit",
31-    "test:unit": "mocha --require sucrase/register --recursive src/**/__test__.ts --exit",
32-    "quicktest": "mocha",
33-    "build": "rollup -c && npm run tsd",
34-    "prepare": "npm run build",
35-    "dev": "rollup -cw",
36-    "pretest": "npm run build",
37-    "posttest": "agadoo internal/index.mjs",
38-    "prepublishOnly": "node check_publish_env.js && npm run lint && npm test",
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
51-  ],
52-  "author": "Rich Harris",
53-  "license": "MIT",
54-  "bugs": {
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
		const expression = this;
		let function_expression;

		// discover dependencies, but don't change the code yet
		walk(info, {
			enter(node: any, parent: any, key: string) {
				// don't manipulate shorthand props twice
				if (key === 'key' && parent.shorthand) return;
				// don't manipulate `import.meta`, `new.target`
				if (node.type === 'MetaProperty') return this.skip();

				if (map.has(node)) {
					scope = map.get(node);
				}

				if (!function_expression && /FunctionExpression/.test(node.type)) {
					function_expression = node;
				}

				if (is_reference(node, parent)) {
					const { name, nodes } = flatten_reference(node);
					references.add(name);

					if (scope.has(name)) return;

					if (name[0] === '$') {
						const store_name = name.slice(1);
						if (template_scope.names.has(store_name) || scope.has(store_name)) {
							return component.error(node, compiler_errors.contextual_store);
						}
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

						component.add_reference(node, name);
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
						names = extract_names(deep ? get_object(node.left) : node.left);
					} else if (node.type === 'UpdateExpression') {
						names = extract_names(get_object(node.argument));
					}
				}

				if (names) {
					names.forEach(name => {
						if (template_scope.names.has(name)) {
							if (template_scope.is_const(name)) {
								component.error(node, compiler_errors.invalid_const_update(name));
							}

							template_scope.dependencies_for_name.get(name).forEach(name => {
								const variable = component.var_lookup.get(name);
								if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
							});
							const each_block = template_scope.get_owner(name);
							(each_block as EachBlock).has_binding = true;
						} else {
							component.add_reference(node, name);

							const variable = component.var_lookup.get(name);
							if (variable) variable[deep ? 'mutated' : 'reassigned'] = true;
						}
					});
				}
			},

			leave(node: Node) {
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
			if (is_reserved_keyword(name)) return true;

			const variable = this.component.var_lookup.get(name);
			return is_dynamic(variable);
		});
	}

	// TODO move this into a render-dom wrapper?
	manipulate(block?: Block, ctx?: string | void) {
		// TODO ideally we wouldn't end up calling this method
		// multiple times
		if (this.manipulated) return this.manipulated;

		const {
			component,
			declarations,
			scope_map: map,
			template_scope,
			owner
		} = this;

		const attribute_object = uses_spread
			? x`{ ${initial_props} }`
			: x`{
				${this.node.attributes.map(attr => p`${attr.name}: ${attr.get_value(block)}`)},
				${initial_props}
			}`;

		if (this.node.attributes.length || this.node.bindings.length || initial_props.length) {
			if (!uses_spread && this.node.bindings.length === 0) {
				component_opts.properties.push(p`props: ${attribute_object}`);
			} else {
				props = block.get_unique_name(`${name.name}_props`);
				component_opts.properties.push(p`props: ${props}`);
			}
		}

		if (component.compile_options.dev) {
			// TODO this is a terrible hack, but without it the component
			// will complain that options.target is missing. This would
			// work better if components had separate public and private
			// APIs
			component_opts.properties.push(p`$$inline: true`);
		}

		const fragment_dependencies = new Set(this.slots.size ? ['$$scope'] : []);
		this.slots.forEach(slot => {
			slot.block.dependencies.forEach(name => {
				const is_let = slot.scope.is_let(name);
				const variable = renderer.component.var_lookup.get(name);

				if (is_let || is_dynamic(variable)) fragment_dependencies.add(name);
			});
		});

		const dynamic_attributes = this.node.attributes.filter(a => a.get_dependencies().length > 0);

		if (!uses_spread && (dynamic_attributes.length > 0 || this.node.bindings.length > 0 || fragment_dependencies.size > 0)) {
			updates.push(b`const ${name_changes} = {};`);
		}

		if (this.node.attributes.length) {
			if (uses_spread) {
				const levels = block.get_unique_name(`${this.var.name}_spread_levels`);

				const initial_props = [];
				const changes = [];

				const all_dependencies: Set<string> = new Set();

				this.node.attributes.forEach(attr => {
					add_to_set(all_dependencies, attr.dependencies);
				});

				this.node.attributes.forEach((attr, i) => {
					const { name, dependencies } = attr;
src/compiler/compile/render_dom/Block.ts:154:	add_dependencies(dependencies: Set<string>) {
src/compiler/compile/render_dom/Block.ts:161:			this.parent.add_dependencies(dependencies);
src/compiler/compile/render_dom/wrappers/Slot.ts:58:		block.add_dependencies(this.dependencies);
src/compiler/compile/render_dom/wrappers/SlotTemplate.ts:69:		this.block.parent.add_dependencies(this.block.dependencies);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:85:		block.add_dependencies(dependencies);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:179:				this.block.add_dependencies(this.else.block.dependencies);
src/compiler/compile/render_dom/wrappers/EachBlock.ts:183:		block.add_dependencies(this.block.dependencies);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:120:			block.add_dependencies(node.expression.dependencies);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:125:				block.add_dependencies(branch.block.dependencies);
src/compiler/compile/render_dom/wrappers/IfBlock.ts:154:					block.add_dependencies(branch.block.dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:47:			block.add_dependencies(this.node.expression.dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:51:			block.add_dependencies(attr.dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:59:			block.add_dependencies(binding.expression.dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:64:				block.add_dependencies(handler.expression.dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:69:			block.add_dependencies(attr.dependencies);
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:139:		block.add_dependencies(this.node.expression.dependencies);
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:163:				block.add_dependencies(branch.block.dependencies);
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:20:		block.add_dependencies(node.expression.dependencies);
src/compiler/compile/render_dom/wrappers/Element/index.ts:205:				block.add_dependencies(directive.expression.dependencies);
src/compiler/compile/render_dom/wrappers/Element/index.ts:211:				block.add_dependencies(handler.expression.dependencies);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:40:			block.add_dependencies(node.dependencies);
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:36:		block.add_dependencies(dependencies);
compiler.js

internal:
index.d.ts
index.js
index.mjs
package.json
compiler.js
internal/index.js

~~~

**Solver note**

~~~
KeyBlock is the one wrapper that skips add_dependencies, unlike its sibling blocks, so I'll write tests covering every enclosing slot and block type first.


~~~

#### 6. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot/_config.js",
 "content": "// https://github.com/sveltejs/svelte/issues/7408\n// key is only used in the key block expression, inside a slot\nconst logs = [];\n\nexport default {\n\tprops: { logs, reset: 0 },\n\tbefore_test() {\n\t\tlogs.length = 0;\n\t},\n\thtml: '<section><p>child</p></section>',\n\tasync test({ assert, component, target }) {\n\t\tassert.deepEqual(logs, ['mount']);\n\t\tconst p = target.querySelector('p');\n\n\t\tcomponent.reset = 1;\n\t\tassert.htmlEqual(target.innerHTML, '<section><p>child</p></section>');\n\t\tassert.deepEqual(logs, ['mount', 'destroy', 'mount']);\n\t\tassert.notStrictEqual(p, target.querySelector('p'));\n\n\t\t// same key: nothing is recreated\n\t\tconst p2 = target.querySelector('p');\n\t\tcomponent.reset = 1;\n\t\tassert.deepEqual(logs, ['mount', 'destroy', 'mount']);\n\t\tassert.strictEqual(p2, target.querySelector('p'));\n\t}\n};\n"
}
~~~

**Result 6**

~~~
Created test/runtime/samples/key-block-component-slot/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot/main.svelte",
 "content": "<script>\n\timport Wrapper from './Wrapper.svelte';\n\timport Child from './Child.svelte';\n\n\texport let logs;\n\texport let reset;\n</script>\n\n<Wrapper>\n\t{#key reset}\n\t\t<Child {logs} />\n\t{/key}\n</Wrapper>\n"
}
~~~

**Result 7**

~~~
Created test/runtime/samples/key-block-component-slot/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot/Wrapper.svelte",
 "content": "<section><slot /></section>\n"
}
~~~

**Result 8**

~~~
Created test/runtime/samples/key-block-component-slot/Wrapper.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot/Child.svelte",
 "content": "<script>\n\timport { onMount } from 'svelte';\n\n\texport let logs;\n\n\tonMount(() => {\n\t\tlogs.push('mount');\n\t\treturn () => logs.push('destroy');\n\t});\n</script>\n\n<p>child</p>\n"
}
~~~

**Result 9**

~~~
Created test/runtime/samples/key-block-component-slot/Child.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot-2/_config.js",
 "content": "// named slot, slot with `let:`, slot fallback, and a key with static value\nconst ids = ['named', 'let', 'fallback', 'static'];\n\nexport default {\n\tprops: { value: 0, inner: 0 },\n\tasync test({ assert, component, target }) {\n\t\tconst get = () => ids.map(id => target.querySelector(`#${id}`));\n\t\tconst changed = (before) => {\n\t\t\tconst after = get();\n\t\t\treturn ids.filter((_, i) => before[i] !== after[i]);\n\t\t};\n\n\t\tlet before = get();\n\t\tassert.ok(before.every(Boolean));\n\n\t\tcomponent.value = 1;\n\t\tassert.deepEqual(changed(before), ['named']);\n\n\t\tbefore = get();\n\t\tcomponent.inner = 1;\n\t\tassert.deepEqual(changed(before), ['let', 'fallback']);\n\t\tassert.equal(target.querySelectorAll('p').length, ids.length);\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/key-block-component-slot-2/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot-2/main.svelte",
 "content": "<script>\n\timport Wrapper from './Wrapper.svelte';\n\n\texport let value;\n\texport let inner;\n\tconst constant = 1;\n</script>\n\n<Wrapper {inner}>\n\t<svelte:fragment slot=\"named\">\n\t\t{#key value}\n\t\t\t<p id=\"named\" />\n\t\t{/key}\n\t</svelte:fragment>\n\t<svelte:fragment slot=\"let\" let:item>\n\t\t{#key item}\n\t\t\t<p id=\"let\" />\n\t\t{/key}\n\t</svelte:fragment>\n\t{#key constant}\n\t\t<p id=\"static\" />\n\t{/key}\n</Wrapper>\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/key-block-component-slot-2/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/key-block-component-slot-2/Wrapper.svelte",
 "content": "<script>\n\texport let inner;\n</script>\n\n<slot name=\"named\" />\n<slot name=\"let\" item={inner} />\n<slot />\n<slot name=\"missing\">\n\t{#key inner}\n\t\t<p id=\"fallback\" />\n\t{/key}\n</slot>\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/key-block-component-slot-2/Wrapper.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/key-block-nested-in-blocks/_config.js",
 "content": "// key is only used in the key block expression, inside other blocks\nconst ids = ['if', 'else', 'each', 'each-else', 'await', 'key'];\n\nexport default {\n\tprops: { value: 0, other: 0 },\n\tasync test({ assert, component, target }) {\n\t\tawait Promise.resolve();\n\n\t\tconst get = () => ids.map(id => target.querySelector(`#${id}`));\n\t\tconst changed = (before) => {\n\t\t\tconst after = get();\n\t\t\treturn ids.filter((_, i) => before[i] !== after[i]);\n\t\t};\n\n\t\tlet before = get();\n\t\tassert.ok(before.every(Boolean));\n\n\t\tcomponent.value = 1;\n\t\tassert.deepEqual(changed(before), ids);\n\t\tassert.equal(target.querySelectorAll('p').length, ids.length);\n\n\t\tbefore = get();\n\t\tcomponent.other = 1;\n\t\tassert.deepEqual(changed(before), ['key']);\n\t\tassert.equal(target.querySelectorAll('p').length, ids.length);\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/key-block-nested-in-blocks/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/key-block-nested-in-blocks/main.svelte",
 "content": "<script>\n\texport let value;\n\texport let other;\n\tconst promise = Promise.resolve();\n</script>\n\n{#if true}\n\t{#key value}<p id=\"if\" />{/key}\n{/if}\n\n{#if false}\n\tnope\n{:else}\n\t{#key value}<p id=\"else\" />{/key}\n{/if}\n\n{#each [1] as _}\n\t{#key value}<p id=\"each\" />{/key}\n{/each}\n\n{#each [] as _}\n\tnope\n{:else}\n\t{#key value}<p id=\"each-else\" />{/key}\n{/each}\n\n{#await promise then _}\n\t{#key value}<p id=\"await\" />{/key}\n{/await}\n\n{#key other}\n\t{#key value}<p id=\"key\" />{/key}\n{/key}\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/key-block-nested-in-blocks/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "grep -n \"before_test\\|unhandled\" test/runtime/index.ts | head; npx mocha --exit -g \"key-block\" 2>&1 | tail -150",
 "timeout_s": 600
}
~~~

**Result 15**

~~~
exit code 0, 11.3s
27:let unhandled_rejection = false;
28:function unhandledRejection_handler(err) {
29:	unhandled_rejection = err;
34:		process.on('unhandledRejection', unhandledRejection_handler);
50:	after(() => process.removeListener('unhandledRejection', unhandledRejection_handler));
74:			unhandled_rejection = null;
170:					if (config.before_test) config.before_test();
217:							if (unhandled_rejection) {
218:								throw unhandled_rejection;
225:						if (unhandled_rejection) {
    ✓ key-block-static-if (with hydration) (67ms)
    ✓ key-block-static-if (with hydration from ssr rendered html) (69ms)
    ✓ key-block-transition  (103ms)
    ✓ key-block-transition (with hydration) (68ms)
    ✓ key-block-transition (with hydration from ssr rendered html) (95ms)

  ssr
    ✓ key-block (109ms)
    ✓ key-block-2 (58ms)
    ✓ key-block-3
    ✓ key-block-array
    ✓ key-block-array-immutable
    ✓ key-block-component-slot (77ms)
    ✓ key-block-component-slot-2 (54ms)
    ✓ key-block-expression
    ✓ key-block-expression-2
    ✓ key-block-nested-in-blocks
    ✓ key-block-post-hydrate
    ✓ key-block-static
    ✓ key-block-static-if
    ✓ key-block-transition


  47 passing (5s)
  9 failing

  1) runtime
       key-block-component-slot :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  'mount'
]

should loosely deep-equal

[
  'mount',
  'destroy',
  'mount'
]
      + expected - actual

       [
         "mount"
      +  "destroy"
      +  "mount"
       ]

      at Object.test (test/runtime/samples/key-block-component-slot/_config.js:17:10)
      at /testbed/test/runtime/index.ts:206:37

  cmd-click: test/runtime/samples/key-block-component-slot/main.svelte

  2) runtime
       key-block-component-slot (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       key-block-component-slot (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       key-block-component-slot-2 :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[]

should loosely deep-equal

[
  'named'
]
      + expected - actual

      -[]
      +[
      +  "named"
      +]

      at Object.test (test/runtime/samples/key-block-component-slot-2/_config.js:17:10)
      at /testbed/test/runtime/index.ts:206:37

  cmd-click: test/runtime/samples/key-block-component-slot-2/main.svelte

  5) runtime
       key-block-component-slot-2 (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  6) runtime
       key-block-component-slot-2 (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  7) runtime
       key-block-nested-in-blocks :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[]

should loosely deep-equal

[
  'if',
  'else',
  'each',
  'each-else',
  'await',
  'key'
]
      + expected - actual

      -[]
      +[
      +  "if"
      +  "else"
      +  "each"
      +  "each-else"
      +  "await"
      +  "key"
      +]

      at Object.test (test/runtime/samples/key-block-nested-in-blocks/_config.js:19:10)

  cmd-click: test/runtime/samples/key-block-nested-in-blocks/main.svelte

  8) runtime
       key-block-nested-in-blocks (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  9) runtime
       key-block-nested-in-blocks (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Assistant**

~~~
All nine failures have the issue's cause: the enclosing block never learns about the key. The fix is to register the dependencies, as the siblings do.
~~~

#### 16. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/KeyBlock.ts",
 "old": "\t\tif (this.dependencies.length) {\n\t\t\tblock = block.child({",
 "new": "\t\tif (this.dependencies.length) {\n\t\t\t// the enclosing block must update when the key changes,\n\t\t\t// even if the key is not used anywhere else inside it\n\t\t\tblock.add_dependencies(node.expression.dependencies);\n\n\t\t\tblock = block.child({"
}
~~~

**Result 16**

~~~
Edited src/compiler/compile/render_dom/wrappers/KeyBlock.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Add `Symbol` as a known global ([#7419](https://github.com/sveltejs/svelte/pull/7419))\n",
 "new": "* Add `Symbol` as a known global ([#7419](https://github.com/sveltejs/svelte/pull/7419))\n* Fix `{#key}` block not updating when its key is not otherwise used inside the enclosing slot or block\n"
}
~~~

**Result 17**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "test/runtime/samples/key-block-component-slot/_config.js",
 "old": "// https://github.com/sveltejs/svelte/issues/7408\n",
 "new": ""
}
~~~

**Result 18**

~~~
Edited test/runtime/samples/key-block-component-slot/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
{
 "command": "npm run build 2>&1 | tail -15; npx mocha --exit 2>&1 | grep -A150 \"passing\"; npm run test:unit 2>&1 | tail -8; npx eslint src/compiler/compile/render_dom/wrappers/KeyBlock.ts test/runtime/samples/key-block-*/_config.js; git status --short",
 "timeout_s": 1800
}
~~~

**Result 19**

~~~
exit code 0, 338.1s

src/runtime/transition/index.ts → transition/index.mjs, transition/index.js...
created transition/index.mjs, transition/index.js in 46ms

src/compiler/index.ts → compiler.js, compiler.mjs...
(!) Circular dependencies
src/compiler/compile/render_dom/wrappers/Fragment.ts -> src/compiler/compile/render_dom/wrappers/AwaitBlock.ts -> src/compiler/compile/render_dom/wrappers/Fragment.ts
src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/PendingBlock.ts -> src/compiler/compile/nodes/shared/map_children.ts
src/compiler/compile/nodes/ThenBlock.ts -> src/compiler/compile/nodes/shared/get_const_tags.ts -> src/compiler/compile/nodes/shared/map_children.ts -> src/compiler/compile/nodes/AwaitBlock.ts -> src/compiler/compile/nodes/ThenBlock.ts
...and 17 more
created compiler.js, compiler.mjs in 4.1s

> svelte@3.46.6 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

  4599 passing (2m)
  30 pending
  5 failing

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
       key-block-nested-in-blocks :
     /testbed/test/runtime/samples/key-block-nested-in-blocks/main.svelte:505
				0 = 0;
				^

SyntaxError: Invalid left-hand side in assignment
      at compileFunction (<anonymous>)
      at Object.compileFunction (node:vm:360:18)
      at wrapSafe (node:internal/modules/cjs/loader:1126:15)
      at Module._compile (node:internal/modules/cjs/loader:1162:27)
      at Object.require.extensions..svelte (test/runtime/index.ts:45:18)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.ts:146:13

  cmd-click: test/runtime/samples/key-block-nested-in-blocks/main.svelte

  3) runtime
       key-block-nested-in-blocks (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       key-block-nested-in-blocks (with hydration from ssr rendered html):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.ts:71:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime (puppeteer)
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



      at Interface.close (node:readline:590:8)
      at Socket.onend (node:readline:280:10)
      at Socket.emit (node:events:525:35)
      at endReadableNT (node:internal/streams/readable:1358:12)
      at processTicksAndRejections (node:internal/process/task_queues:83:21)



 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/KeyBlock.ts
?? test/runtime/samples/key-block-component-slot-2/
?? test/runtime/samples/key-block-component-slot/
?? test/runtime/samples/key-block-nested-in-blocks/

~~~

**Solver note**

~~~
Chrome won't launch in this container because libXss is missing, so those two suite failures are unrelated to the change. I'm checking whether the `0 = 0` output is a separate compiler bug or a result of the fix.


~~~

#### 20. bash

~~~
cat > /tmp/a.js <<'E'
const s=require('/testbed/compiler.js');
const t=(n,src)=>{const c=s.compile('<script>export let value;const promise=Promise.resolve();</script>'+src).js.code;console.log(n, /\b0 = 0/.test(c)?'BAD':'ok'); if(/\b0 = 0/.test(c)&&process.argv[2]) console.log(c)};
t('each [1]+key','{#each [1] as _}{#key value}<p/>{/key}{/each}');
t('each [1]+if','{#each [1] as _}{#if value}<p/>{/if}{/each}');
t('each [1]+text','{#each [1] as _}{value}{/each}');
t('each []+else key','{#each [] as _}nope{:else}{#key value}<p/>{/key}{/each}');
t('each []+else if','{#each [] as _}nope{:else}{#if value}<p/>{/if}{/each}');
t('each []+else text','{#each [] as _}nope{:else}{value}{/each}');
E
node /tmp/a.js; grep -n "length" src/compiler/compile/render_dom/wrappers/EachBlock.ts
~~~

**Result 20**

~~~
exit code 0, 1.5s
each [1]+key ok
each [1]+if ok
each [1]+text ok
each []+else key BAD
each []+else if BAD
each []+else text BAD
60:		fixed_length: number;
61:		data_length: Node | number;
62:		view_length: Node | number;
109:		const fixed_length =
112:				? node.expression.node.elements.length
121:		const length = {
123:			name: 'length',
140:			fixed_length,
141:			data_length: fixed_length === null ? x`${each_block_value}.${length}` : fixed_length,
142:			view_length: fixed_length === null ? x`${iterations}.length` : fixed_length
191:		if (this.fragment.nodes.length === 0) return;
244:				for (let #i = 0; #i < ${this.vars.data_length}; #i += 1) {
266:				if (!${this.vars.data_length}) {
306:					if (!${this.vars.data_length} && ${each_block_else}) {
308:					} else if (!${this.vars.data_length}) {
319:					if (${this.vars.data_length}) {
337:		if (this.updates.length) {
389:			data_length,
390:			view_length
415:			for (let #i = 0; #i < ${data_length}; #i += 1) {
423:			for (let #i = 0; #i < ${view_length}; #i += 1) {
430:				for (let #i = 0; #i < ${view_length}; #i += 1) {
437:			for (let #i = 0; #i < ${view_length}; #i += 1) {
460:				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
463:				${this.node.has_animation && b`for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
470:				for (let #i = 0; #i < ${view_length}; #i += 1) {
477:			for (let #i = 0; #i < ${view_length}; #i += 1) {
503:			fixed_length,
504:			data_length,
505:			view_length
511:			for (let #i = 0; #i < ${data_length}; #i += 1) {
517:			for (let #i = 0; #i < ${view_length}; #i += 1) {
524:				for (let #i = 0; #i < ${view_length}; #i += 1) {
531:			for (let #i = 0; #i < ${view_length}; #i += 1) {
570:			const start = this.block.has_update_method ? 0 : '#old_length';
584:					for (#i = ${data_length}; #i < ${view_length}; #i += 1) {
591:					for (${this.block.has_update_method ? null : x`#i = ${data_length}`}; #i < ${this.block.has_update_method ? view_length : '#old_length'}; #i += 1) {
594:					${!fixed_length && b`${view_length} = ${data_length};`}
601:				${!this.block.has_update_method && b`const #old_length = ${this.vars.each_block_value}.length;`}
606:				for (#i = ${start}; #i < ${data_length}; #i += 1) {
621:				for (let #i = 0; #i < ${view_length}; #i += 1) {

~~~

**Solver note**

~~~
This is a separate, pre-existing bug: an empty literal array in `{#each []}…{:else}` breaks the same way. I'm leaving it alone and using a variable for the empty list in my test.


~~~

#### 21. edit

~~~
{
 "path": "test/runtime/samples/key-block-nested-in-blocks/main.svelte",
 "old": "{#each [] as _}",
 "new": "{#each empty as _}"
}
~~~

**Result 21**

~~~
Edited test/runtime/samples/key-block-nested-in-blocks/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 22. edit

~~~
{
 "path": "test/runtime/samples/key-block-nested-in-blocks/main.svelte",
 "old": "\tconst promise = Promise.resolve();",
 "new": "\tconst promise = Promise.resolve();\n\tconst empty = [];"
}
~~~

**Result 22**

~~~
Edited test/runtime/samples/key-block-nested-in-blocks/main.svelte (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 23. bash

~~~
{
 "command": "npx mocha --exit -g \"key-block\" 2>&1 | grep -A80 passing; git diff src CHANGELOG.md; git stash list; rm /tmp/a.js",
 "timeout_s": 300
}
~~~

#### 24. bash

~~~
{
 "command": "npm run test:unit 2>&1 | grep -E \"passing|failing\"; npx eslint --ext .ts,.js src/compiler/compile/render_dom/wrappers/KeyBlock.ts && echo lint ok",
 "timeout_s": 300
}
~~~

**Result 23**

~~~
exit code 0, 11.3s
  56 passing (4s)

diff --git a/CHANGELOG.md b/CHANGELOG.md
index 46b871cfb..2d85eefa3 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -3,6 +3,7 @@
 ## Unreleased

 * Add `Symbol` as a known global ([#7419](https://github.com/sveltejs/svelte/pull/7419))
+* Fix `{#key}` block not updating when its key is not otherwise used inside the enclosing slot or block

 ## 3.46.6

diff --git a/src/compiler/compile/render_dom/wrappers/KeyBlock.ts b/src/compiler/compile/render_dom/wrappers/KeyBlock.ts
index cbd021ff6..6ab825865 100644
--- a/src/compiler/compile/render_dom/wrappers/KeyBlock.ts
+++ b/src/compiler/compile/render_dom/wrappers/KeyBlock.ts
@@ -31,6 +31,10 @@ export default class KeyBlockWrapper extends Wrapper {
        this.dependencies = node.expression.dynamic_dependencies();

        if (this.dependencies.length) {
+			// the enclosing block must update when the key changes,
+			// even if the key is not used anywhere else inside it
+			block.add_dependencies(node.expression.dependencies);
+
            block = block.child({
                comment: create_debugging_comment(node, renderer.component),
                name: renderer.component.get_unique_name('create_key_block'),

~~~

**Result 24**

~~~
exit code 0, 136.2s
  4605 passing (2m)
  2 failing
lint ok

~~~

**Assistant**

~~~
`{#key}` blocks passed through a slot now re-render when the key changes, so a nested component like `Component3` in the issue should log `mount` each time. I couldn't open the REPL link without network access, so I recreated the scenario from the issue's description.

**Cause:** `{#key expr}` never told the block around it that it depends on `expr`; `{#if}`, `{#each}` and `{#await}` all do. If the key wasn't used anywhere else in the slot, the slot never heard about the change. The same thing happened to a `{#key}` nested in `{#if}`, `{#each}`, `{#await}` or another `{#key}`.

**Fix:** `src/compiler/compile/render_dom/wrappers/KeyBlock.ts` now registers the key's dependencies on the enclosing block. Keys that can never change are handled as before. I also added a changelog line, which still needs its issue or PR link.

**Tests:** I added three runtime samples, and all of them failed before the fix:
- `key-block-component-slot`: the issue's scenario, plus a check that setting the same key again recreates nothing.
- `key-block-component-slot-2`: named slots, `let:` slots, slot fallbacks and a constant key.
- `key-block-nested-in-blocks`: a key inside each of the other block types.

After the fix the full suite gives 4605 passing and 2 failing. Both failures are the browser-based suites (`custom-elements` and `runtime (puppeteer)`), which can't start because Chrome is missing a system library here, so those tests didn't run.

**Separate bug, not fixed:** `{#each []}…{:else}` with a literal empty array produces invalid code (`0 = 0`) when the else branch uses a changing value. It also happens with no `{#key}` involved, so it probably deserves its own issue.
~~~

Session completed.
