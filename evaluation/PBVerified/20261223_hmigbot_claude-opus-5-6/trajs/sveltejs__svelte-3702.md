# sveltejs__svelte-3702

Local evaluation result: unresolved.

Submitted patch SHA-256: `2896e7fb2634cb5a5e0f3f1064e0ce4bab44fcaa7ee8843d4ed701df0df9881f`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -5; git status --short | head; cat package.json | head -50; ls; ls src/compiler/compile/render_dom/wrappers; cat src/compiler/compile/render_dom/wrappers/EachBlock.ts src/compiler/compile/render_dom/wrappers/DebugTag.ts
~~~

**Result 1**

~~~
exit code 0, 0.4s
565931df Doc: update file-type association instructions for Atom
d0d3b342 update changelog
a778e50b fix globals shadowing template scope (#3674)
e4d7f774 site: add missing word
8d5b7e0e site: tidy a few markdown code block languages
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.12.1",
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
CHANGELOG.md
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
AwaitBlock.ts
Body.ts
DebugTag.ts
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
import Renderer from '../Renderer';
import Block from '../Block';
import Wrapper from './shared/Wrapper';
import create_debugging_comment from './shared/create_debugging_comment';
import EachBlock from '../../nodes/EachBlock';
import FragmentWrapper from './Fragment';
import deindent from '../../utils/deindent';
import ElseBlock from '../../nodes/ElseBlock';
import { attach_head } from '../../utils/tail';

export class ElseBlockWrapper extends Wrapper {
	node: ElseBlock;
	block: Block;
	fragment: FragmentWrapper;
	is_dynamic: boolean;

	var = null;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: ElseBlock,
		strip_whitespace: boolean,
		next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);

		this.block = block.child({
			comment: create_debugging_comment(node, this.renderer.component),
			name: this.renderer.component.get_unique_name(`create_else_block`),
			type: 'else'
		});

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
}

export default class EachBlockWrapper extends Wrapper {
	block: Block;
	node: EachBlock;
	fragment: FragmentWrapper;
	else?: ElseBlockWrapper;
	vars: {
		create_each_block: string;
		each_block_value: string;
		get_each_context: string;
		iterations: string;
		fixed_length: number;
		data_length: string;
		view_length: string;
		length: string;
	}

	context_props: string[];
	index_name: string;

	var = 'each';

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

		const { dependencies } = node.expression;
		block.add_dependencies(dependencies);

		this.block = block.child({
			comment: create_debugging_comment(this.node, this.renderer.component),
			name: renderer.component.get_unique_name('create_each_block'),
			type: 'each',
			// @ts-ignore todo: probably error
			key: node.key as string,

			bindings: new Map(block.bindings)
		});

		// TODO this seems messy
		this.block.has_animation = this.node.has_animation;

		this.index_name = this.node.index || renderer.component.get_unique_name(`${this.node.context}_index`);

		const fixed_length =
			node.expression.node.type === 'ArrayExpression' &&
			node.expression.node.elements.every(element => element.type !== 'SpreadElement')
				? node.expression.node.elements.length
				: null;

		// hack the sourcemap, so that if data is missing the bug
		// is easy to find
		let c = this.node.start + 2;
		while (renderer.component.source[c] !== 'e') c += 1;
		renderer.component.code.overwrite(c, c + 4, 'length');

		const each_block_value = renderer.component.get_unique_name(`${this.var}_value`);
		const iterations = block.get_unique_name(`${this.var}_blocks`);

		this.vars = {
			create_each_block: this.block.name,
			each_block_value,
			get_each_context: renderer.component.get_unique_name(`get_${this.var}_context`),
			iterations,
			length: `[✂${c}-${c+4}✂]`,

			// optimisation for array literal
			fixed_length,
			data_length: fixed_length === null ? `${each_block_value}.[✂${c}-${c+4}✂]` : fixed_length,
			view_length: fixed_length === null ? `${iterations}.[✂${c}-${c+4}✂]` : fixed_length
		};

		const store =
			node.expression.node.type === 'Identifier' &&
			node.expression.node.name[0] === '$'
				? node.expression.node.name.slice(1)
				: null;

		node.contexts.forEach(prop => {
			this.block.bindings.set(prop.key.name, {
				object: this.vars.each_block_value,
				property: this.index_name,
				snippet: attach_head(`${this.vars.each_block_value}[${this.index_name}]`, prop.tail),
				store,
				tail: attach_head(`[${this.index_name}]`, prop.tail)
			});
		});

		if (this.node.index) {
			this.blo
...[4498 characters omitted]...
nodes,
		snippet,
		initial_anchor_node,
		initial_mount_node,
		update_anchor_node,
		update_mount_node
	}: {
		block: Block;
		parent_node: string;
		parent_nodes: string;
		snippet: string;
		initial_anchor_node: string;
		initial_mount_node: string;
		update_anchor_node: string;
		update_mount_node: string;
	}) {
		const {
			create_each_block,
			length,
			iterations,
			view_length
		} = this.vars;

		const get_key = block.get_unique_name('get_key');
		const lookup = block.get_unique_name(`${this.var}_lookup`);

		block.add_variable(iterations, '[]');
		block.add_variable(lookup, `new @_Map()`);

		if (this.fragment.nodes[0].is_dom_node()) {
			this.block.first = this.fragment.nodes[0].var;
		} else {
			this.block.first = this.block.get_unique_name('first');
			this.block.add_element(
				this.block.first,
				`@empty()`,
				parent_nodes && `@empty()`,
				null
			);
		}

		block.builders.init.add_block(deindent`
			const ${get_key} = ctx => ${
			// @ts-ignore todo: probably error
			this.node.key.render()};

			for (let #i = 0; #i < ${this.vars.each_block_value}.${length}; #i += 1) {
				let child_ctx = ${this.vars.get_each_context}(ctx, ${this.vars.each_block_value}, #i);
				let key = ${get_key}(child_ctx);
				${lookup}.set(key, ${iterations}[#i] = ${create_each_block}(key, child_ctx));
			}
		`);

		block.builders.create.add_block(deindent`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].c();
			}
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.builders.claim.add_block(deindent`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					${iterations}[#i].l(${parent_nodes});
				}
			`);
		}

		block.builders.mount.add_block(deindent`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
			}
		`);

		const dynamic = this.block.has_update_method;

		const destroy = this.node.has_animation
			? (this.block.has_outros
				? `@fix_and_outro_and_destroy_block`
				: `@fix_and_destroy_block`)
			: this.block.has_outros
				? `@outro_and_destroy_block`
				: `@destroy_block`;

		block.builders.update.add_block(deindent`
			const ${this.vars.each_block_value} = ${snippet};

			${this.block.has_outros && `@group_outros();`}
			${this.node.has_animation && `for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].r();`}
			${iterations} = @update_keyed_each(${iterations}, changed, ${get_key}, ${dynamic ? '1' : '0'}, ctx, ${this.vars.each_block_value}, ${lookup}, ${update_mount_node}, ${destroy}, ${create_each_block}, ${update_anchor_node}, ${this.vars.get_each_context});
			${this.node.has_animation && `for (let #i = 0; #i < ${view_length}; #i += 1) ${iterations}[#i].a();`}
			${this.block.has_outros && `@check_outros();`}
		`);

		if (this.block.has_outros) {
			block.builders.outro.add_block(deindent`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					@transition_out(${iterations}[#i]);
				}
			`);
		}

		block.builders.destroy.add_block(deindent`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].d(${parent_node ? '' : 'detaching'});
			}
		`);
	}

	render_unkeyed({
		block,
		parent_nodes,
		snippet,
		initial_anchor_node,
		initial_mount_node,
		update_anchor_node,
		update_mount_node
	}: {
		block: Block;
		parent_nodes: string;
		snippet: string;
		initial_anchor_node: string;
		initial_mount_node: string;
		update_anchor_node: string;
		update_mount_node: string;
	}) {
		const {
			create_each_block,
			length,
			iterations,
			fixed_length,
			data_length,
			view_length
		} = this.vars;

		block.builders.init.add_block(deindent`
			let ${iterations} = [];

			for (let #i = 0; #i < ${data_length}; #i += 1) {
				${iterations}[#i] = ${create_each_block}(${this.vars.get_each_context}(ctx, ${this.vars.each_block_value}, #i));
			}
		`);

		block.builders.create.add_block(deindent`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].c();
			}
		`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.builders.claim.add_block(deindent`
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					${iterations}[#i].l(${parent_nodes});
				}
			`);
		}

		block.builders.mount.add_block(deindent`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
			}
		`);

		const all_dependencies = new Set(this.block.dependencies);
		const { dependencies } = this.node.expression;
		dependencies.forEach((dependency: string) => {
			all_dependencies.add(dependency);
		});

		const condition = Array.from(all_dependencies)
			.map(dependency => `changed.${dependency}`)
			.join(' || ');

		const has_transitions = !!(this.block.has_intro_method || this.block.has_outro_method);

		if (condition !== '') {
			const for_loop_body = this.block.has_update_method
				? deindent`
					if (${iterations}[#i]) {
						${iterations}[#i].p(changed, child_ctx);
						${has_transitions && `@transition_in(${this.vars.iterations}[#i], 1);`}
					} else {
						${iterations}[#i] = ${create_each_block}(child_ctx);
						${iterations}[#i].c();
						${has_transitions && `@transition_in(${this.vars.iterations}[#i], 1);`}
						${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
					}
				`
				: has_transitions
					? deindent`
						if (${iterations}[#i]) {
							@transition_in(${this.vars.iterations}[#i], 1);
						} else {
							${iterations}[#i] = ${create_each_block}(child_ctx);
							${iterations}[#i].c();
							@transition_in(${this.vars.iterations}[#i], 1);
							${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
						}
					`
					: deindent`
						if (!${iterations}[#i]) {
							${iterations}[#i] = ${create_each_block}(child_ctx);
							${iterations}[#i].c();
							${iterations}[#i].m(${update_mount_node}, ${update_anchor_node});
						}
					`;

			const start = this.block.has_update_method ? '0' : `#old_length`;

			let remove_old_blocks;

			if (this.block.has_outros) {
				const out = block.get_unique_name('out');

				block.builders.init.add_block(deindent`
					const ${out} = i => @transition_out(${iterations}[i], 1, 1, () => {
						${iterations}[i] = null;
					});
				`);
				remove_old_blocks = deindent`
					@group_outros();
					for (#i = ${this.vars.each_block_value}.${length}; #i < ${view_length}; #i += 1) {
						${out}(#i);
					}
					@check_outros();
				`;
			} else {
				remove_old_blocks = deindent`
					for (${this.block.has_update_method ? `` : `#i = ${this.vars.each_block_value}.${length}`}; #i < ${this.block.has_update_method ? view_length : '#old_length'}; #i += 1) {
						${iterations}[#i].d(1);
					}
					${!fixed_length && `${view_length} = ${this.vars.each_block_value}.${length};`}
				`;
			}

			// We declare `i` as block scoped here, as the `remove_old_blocks` code
			// may rely on continuing where this iteration stopped.
			const update = deindent`
				${!this.block.has_update_method && `const #old_length = ${this.vars.each_block_value}.length;`}
				${this.vars.each_block_value} = ${snippet};

				let #i;
				for (#i = ${start}; #i < ${this.vars.each_block_value}.${length}; #i += 1) {
					const child_ctx = ${this.vars.get_each_context}(ctx, ${this.vars.each_block_value}, #i);

					${for_loop_body}
				}

				${remove_old_blocks}
			`;

			block.builders.update.add_block(deindent`
				if (${condition}) {
					${update}
				}
			`);
		}

		if (this.block.has_outros) {
			block.builders.outro.add_block(deindent`
				${iterations} = ${iterations}.filter(@_Boolean);
				for (let #i = 0; #i < ${view_length}; #i += 1) {
					@transition_out(${iterations}[#i]);
				}
			`);
		}

		block.builders.destroy.add_block(`@destroy_each(${iterations}, detaching);`);
	}
}
import Renderer from '../Renderer';
import Wrapper from './shared/Wrapper';
import Block from '../Block';
import DebugTag from '../../nodes/DebugTag';
import add_to_set from '../../utils/add_to_set';
import deindent from '../../utils/deindent';

export default class DebugTagWrapper extends Wrapper {
	node: DebugTag;

	constructor(
		renderer: Renderer,
		block: Block,
		parent: Wrapper,
		node: DebugTag,
		_strip_whitespace: boolean,
		_next_sibling: Wrapper
	) {
		super(renderer, block, parent, node);
	}

	render(block: Block, _parent_node: string, _parent_nodes: string) {
		const { renderer } = this;
		const { component } = renderer;

		if (!renderer.options.dev) return;

		const { code, var_lookup } = component;

		if (this.node.expressions.length === 0) {
			// Debug all
			code.overwrite(this.node.start + 1, this.node.start + 7, 'debugger', {
				storeName: true
			});
			const statement = `[✂${this.node.start + 1}-${this.node.start + 7}✂];`;

			block.builders.create.add_line(statement);
			block.builders.update.add_line(statement);
		} else {
			const { code } = component;
			code.overwrite(this.node.start + 1, this.node.start + 7, 'log', {
				storeName: true
			});
			const log = `[✂${this.node.start + 1}-${this.node.start + 7}✂]`;

			const dependencies = new Set();
			this.node.expressions.forEach(expression => {
				add_to_set(dependencies, expression.dependencies);
			});

			const condition = Array.from(dependencies).map(d => `changed.${d}`).join(' || ');

			const ctx_identifiers = this.node.expressions
				.filter(e => {
					const looked_up_var = var_lookup.get(e.node.name);
					return !(looked_up_var && looked_up_var.hoistable);
				})
				.map(e => e.node.name)
				.join(', ');
			const logged_identifiers = this.node.expressions.map(e => e.node.name).join(', ');

			block.builders.update.add_block(deindent`
				if (${condition}) {
					const { ${ctx_identifiers} } = ctx;
					@_console.${log}({ ${logged_identifiers} });
					debugger;
				}
			`);

			block.builders.create.add_block(deindent`
				{
					const { ${ctx_identifiers} } = ctx;
					@_console.${log}({ ${logged_identifiers} });
					debugger;
				}
			`);
		}
	}
}

~~~

#### 2. bash

~~~
cat src/compiler/compile/nodes/EachBlock.ts src/compiler/compile/nodes/shared/TemplateScope.ts src/compiler/compile/nodes/shared/Expression.ts; grep -rn "contextual_dependencies\|index_name\|contexts\b" src/compiler | grep -v "^src/compiler/compile/nodes/shared/Expression\|wrappers/EachBlock"
~~~

**Result 2**

~~~
exit code 0, 0.2s
import Node from './shared/Node';
import ElseBlock from './ElseBlock';
import Expression from './shared/Expression';
import map_children from './shared/map_children';
import TemplateScope from './shared/TemplateScope';
import AbstractBlock from './shared/AbstractBlock';
import { Node as INode } from '../../interfaces';
import { new_tail } from '../utils/tail';
import Element from './Element';

interface Context {
	key: INode;
	name?: string;
	tail: string;
}

function unpack_destructuring(contexts: Context[], node: INode, tail: string) {
	if (!node) return;

	if (node.type === 'Identifier' || node.type === 'RestIdentifier') {
		contexts.push({
			key: node,
			tail
		});
	} else if (node.type === 'ArrayPattern') {
		node.elements.forEach((element, i) => {
			if (element && element.type === 'RestIdentifier') {
				unpack_destructuring(contexts, element, `${tail}.slice(${i})`);
			} else {
				unpack_destructuring(contexts, element, `${tail}[${i}]`);
			}
		});
	} else if (node.type === 'ObjectPattern') {
		const used_properties = [];

		node.properties.forEach((property) => {
			if (property.kind === 'rest') {
				unpack_destructuring(
					contexts,
					property.value,
					`@object_without_properties(${tail}, ${JSON.stringify(used_properties)})`
				);
			} else {
				used_properties.push(property.key.name);

				unpack_destructuring(contexts, property.value,`${tail}.${property.key.name}`);
			}
		});
	}
}

export default class EachBlock extends AbstractBlock {
	type: 'EachBlock';

	expression: Expression;
	context_node: Node;

	iterations: string;
	index: string;
	context: string;
	key: Expression;
	scope: TemplateScope;
	contexts: Context[];
	has_animation: boolean;
	has_binding = false;

	else?: ElseBlock;

	constructor(component, parent, scope, info) {
		super(component, parent, scope, info);

		this.expression = new Expression(component, this, scope, info.expression);
		this.context = info.context.name || 'each'; // TODO this is used to facilitate binding; currently fails with destructuring
		this.context_node = info.context;
		this.index = info.index;

		this.scope = scope.child();

		this.contexts = [];
		unpack_destructuring(this.contexts, info.context, new_tail());

		this.contexts.forEach(context => {
			this.scope.add(context.key.name, this.expression.dependencies, this);
		});

		if (this.index) {
			// index can only change if this is a keyed each block
			const dependencies = info.key ? this.expression.dependencies : new Set([]);
			this.scope.add(this.index, dependencies, this);
		}

		this.key = info.key
			? new Expression(component, this, this.scope, info.key)
			: null;

		this.has_animation = false;

		this.children = map_children(component, this, this.scope, info.children);

		if (this.has_animation) {
			if (this.children.length !== 1) {
				const child = this.children.find(child => !!(child as Element).animation);
				component.error((child as Element).animation, {
					code: `invalid-animation`,
					message: `An element that use the animate directive must be the sole child of a keyed each block`
				});
			}
		}

		this.warn_if_empty_block();

		this.else = info.else
			? new ElseBlock(component, this, this.scope, info.else)
			: null;
	}
}
import EachBlock from '../EachBlock';
import ThenBlock from '../ThenBlock';
import CatchBlock from '../CatchBlock';
import InlineComponent from '../InlineComponent';
import Element from '../Element';

type NodeWithScope = EachBlock | ThenBlock | CatchBlock | InlineComponent | Element;

export default class TemplateScope {
	names: Set<string>;
	dependencies_for_name: Map<string, Set<string>>;
	owners: Map<string, NodeWithScope> = new Map();
	parent?: TemplateScope;

	constructor(parent?: TemplateScope) {
		this.parent = parent;
		this.names = new Set(parent ? parent.names : []);
		this.dependencies_for_name = new Map(parent ? parent.dependencies_for_name : []);
	}

	add(name, dependencies: Set<string>, owner) {
		this.names.add(name);
		this.dependencies_for_name.set(name, dependencies);
		this.owners.set(name, owner);
		return this;
	}

	child() {
		const child = new TemplateScope(this);
		return child;
	}

	is_top_level(name: string) {
		return !this.parent || !this.names.has(name) && this.parent.is_top_level(name);
	}

	get_owner(name: string): NodeWithScope {
		return this.owners.get(name) || (this.parent && this.parent.get_owner(name));
	}

	is_let(name: string) {
		const owner = this.get_owner(name);
		return owner && (owner.type === 'Element' || owner.type === 'InlineComponent');
	}
}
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
import Block from '../../render_dom/Block';
import { INode } from '../interfaces';
import is_dynamic from '../../render_dom/wrappers/shared/is_dynamic';
import { invalidate } from '../../utils/invalidate';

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
	UnaryExpression
...[4504 characters omitted]...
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
					if (globals.has(name) && !(component.var_lookup.has(name) || template_scope.names.has(name))) return;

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

					const body = code.slice(node.body.start, node.body.end).trim();

					const fn = node.type === 'FunctionExpression'
						? `${node.async ? 'async ' : ''}function${node.generator ? '*' : ''} ${name}(${args.join(', ')}) ${body}`
						: `const ${name} = ${node.async ? 'async ' : ''}(${args.join(', ')}) => ${body};`;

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

				if (node.type === 'AssignmentExpression' || node.type === 'UpdateExpression') {
					const assignee = node.type === 'AssignmentExpression' ? node.left : node.argument;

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

					invalidate(component, scope, code, node, traced);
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
src/compiler/compile/render_dom/wrappers/Slot.ts:76:						add_to_set(dependencies, (chunk as Expression).contextual_dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:284:			const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:295:				contextual_dependencies.push(object, property);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:300:			if (contextual_dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:301:				args.push(`{ ${contextual_dependencies.join(', ')} }`);
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:42:	const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:44:	if (contextual_dependencies.length) {
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:46:			function ${fn}(${['$$value', ...contextual_dependencies].join(', ')}) {
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:55:		for (const arg of contextual_dependencies) {
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:68:		const condition = Array.from(contextual_dependencies).map(name => `${name} !== ctx.${name}`).join(' || ');
src/compiler/compile/render_dom/wrappers/Element/index.ts:445:			const contextual_dependencies = new Set();
src/compiler/compile/render_dom/wrappers/Element/index.ts:450:				add_to_set(contextual_dependencies, binding.node.expression.contextual_dependencies);
src/compiler/compile/render_dom/wrappers/Element/index.ts:451:				add_to_set(contextual_dependencies, binding.handler.contextual_dependencies);
src/compiler/compile/render_dom/wrappers/Element/index.ts:465:			const has_local_function = contextual_dependencies.size > 0 || needs_lock || animation_frame;
src/compiler/compile/render_dom/wrappers/Element/index.ts:480:							ctx.${handler}.call(${this.var}${contextual_dependencies.size > 0 ? ', ctx' : ''});
src/compiler/compile/render_dom/wrappers/Element/index.ts:487:							ctx.${handler}.call(${this.var}${contextual_dependencies.size > 0 ? ', ctx' : ''});
src/compiler/compile/render_dom/wrappers/Element/index.ts:498:				function ${handler}(${contextual_dependencies.size > 0 ? `{ ${Array.from(contextual_dependencies).join(', ')} }` : ``}) {
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:25:		contextual_dependencies: Set<string>;
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:248:		contextual_dependencies: Set<string>;
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:274:			contextual_dependencies: new Set([object, property])
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:286:			contextual_dependencies: binding.node.expression.contextual_dependencies,
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:294:		contextual_dependencies: new Set()
src/compiler/compile/nodes/EachBlock.ts:17:function unpack_destructuring(contexts: Context[], node: INode, tail: string) {
src/compiler/compile/nodes/EachBlock.ts:21:		contexts.push({
src/compiler/compile/nodes/EachBlock.ts:28:				unpack_destructuring(contexts, element, `${tail}.slice(${i})`);
src/compiler/compile/nodes/EachBlock.ts:30:				unpack_destructuring(contexts, element, `${tail}[${i}]`);
src/compiler/compile/nodes/EachBlock.ts:39:					contexts,
src/compiler/compile/nodes/EachBlock.ts:46:				unpack_destructuring(contexts, property.value,`${tail}.${property.key.name}`);
src/compiler/compile/nodes/EachBlock.ts:63:	contexts: Context[];
src/compiler/compile/nodes/EachBlock.ts:79:		this.contexts = [];
src/compiler/compile/nodes/EachBlock.ts:80:		unpack_destructuring(this.contexts, info.context, new_tail());
src/compiler/compile/nodes/EachBlock.ts:82:		this.contexts.forEach(context => {

~~~

#### 3. bash

~~~
head -40 CHANGELOG.md; ls -d test/runtime/samples/*each*index* test/runtime/samples/debug* test/runtime/samples/*nested*each* test/runtime/samples/each-block* test/js/samples/debug* ; git log --oneline -12 -- src/compiler/compile/render_dom/wrappers/EachBlock.ts src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
# Svelte changelog

## Unreleased

* Fix edge cases in matching selectors against elements ([#1710](https://github.com/sveltejs/svelte/issues/1710))
* Use safer `HTMLElement` check before extending class ([#3608](https://github.com/sveltejs/svelte/issue/3608))
* Add `location` as a known global ([#3619](https://github.com/sveltejs/svelte/pull/3619))
* Fix tracking of dependencies of compound assignments in reactive statements ([#3634](https://github.com/sveltejs/svelte/issues/3634))
* Flush changes in newly attached block when using `{#await}` ([#3660](https://github.com/sveltejs/svelte/issues/3660))
* Throw exception immediately when calling `createEventDispatcher()` after component instantiation ([#3667](https://github.com/sveltejs/svelte/pull/3667))
* Fix globals shadowing contextual template scope ([#3674](https://github.com/sveltejs/svelte/issues/3674))
* Fix error resulting from trying to set a read-only property when spreading element attributes ([#3681](https://github.com/sveltejs/svelte/issues/3681))

## 3.12.1

* Escape `@` symbols in props, again ([#3545](https://github.com/sveltejs/svelte/issues/3545))

## 3.12.0

* Fire events on `document` in development to facilitate dev tooling ([#3005](https://github.com/sveltejs/svelte/pull/3005))

## 3.11.0

* `$capture_state` and `$inject_state` HMR hooks in dev mode ([#3148](https://github.com/sveltejs/svelte/pull/3148))
* Allow unclosed tags inside if/each/etc blocks ([#2807](https://github.com/sveltejs/svelte/issues/2807))
* Invalidate unreferenced store values inside `<script>` ([#3537](https://github.com/sveltejs/svelte/issues/3537))
* Print `null` text when hydrating ([#3379](https://github.com/sveltejs/svelte/pull/3379))

## 3.10.1

* Preserve reactivity inside if block heads etc ([#3512](https://github.com/sveltejs/svelte/issues/3512))
* Fix store bindings inside each blocks ([#3455](https://github.com/sveltejs/svelte/issues/3455))
* Generate correct code for if-else blocks with static conditions ([#3505](https://github.com/sveltejs/svelte/issues/3505))
* Avoid generating unnecessary component update code ([#3526](https://github.com/sveltejs/svelte/issues/3526))
* Make `bind:currentTime` more reliable ([#3524](https://github.com/sveltejs/svelte/issues/3524))
* Prevent errors when setting spread props on SVG elements ([#3522](https://github.com/sveltejs/svelte/issues/3522))

## 3.10.0

* Add `blur` transition ([#3477](https://github.com/sveltejs/svelte/pull/3477))
/usr/bin/ls: cannot access 'test/runtime/samples/debug*': No such file or directory
test/js/samples/debug-empty
test/js/samples/debug-foo
test/js/samples/debug-foo-bar-baz-things
test/js/samples/debug-hoisted
test/js/samples/debug-ssr-foo
test/runtime/samples/each-block
test/runtime/samples/each-block-array-literal
test/runtime/samples/each-block-component-no-props
test/runtime/samples/each-block-containing-component-in-if
test/runtime/samples/each-block-containing-if
test/runtime/samples/each-block-deconflict-name-context
test/runtime/samples/each-block-destructured-array
test/runtime/samples/each-block-destructured-array-sparse
test/runtime/samples/each-block-destructured-object
test/runtime/samples/each-block-destructured-object-binding
test/runtime/samples/each-block-destructured-object-rest
test/runtime/samples/each-block-dynamic-else-static
test/runtime/samples/each-block-else
test/runtime/samples/each-block-else-in-if
test/runtime/samples/each-block-else-mount-or-intro
test/runtime/samples/each-block-else-starts-empty
test/runtime/samples/each-block-empty-outro
test/runtime/samples/each-block-function
test/runtime/samples/each-block-in-if-block
test/runtime/samples/each-block-index-only
test/runtime/samples/each-block-index-only
test/runtime/samples/each-block-indexed
test/runtime/samples/each-block-indexed
test/runtime/samples/each-block-keyed
test/runtime/samples/each-block-keyed-dynamic
test/runtime/samples/each-block-keyed-empty
test/runtime/samples/each-block-keyed-html
test/runtime/samples/each-block-keyed-html-b
test/runtime/samples/each-block-keyed-index-in-event-handler
test/runtime/samples/each-block-keyed-index-in-event-handler
test/runtime/samples/each-block-keyed-nested
test/runtime/samples/each-block-keyed-non-prop
test/runtime/samples/each-block-keyed-object-identity
test/runtime/samples/each-block-keyed-random-permute
test/runtime/samples/each-block-keyed-recursive
test/runtime/samples/each-block-keyed-shift
test/runtime/samples/each-block-keyed-siblings
test/runtime/samples/each-block-keyed-static
test/runtime/samples/each-block-keyed-unshift
test/runtime/samples/each-block-random-permute
test/runtime/samples/each-block-scope-shadow
test/runtime/samples/each-block-static
test/runtime/samples/each-block-text-node
test/runtime/samples/each-blocks-expression
test/runtime/samples/each-blocks-nested
test/runtime/samples/each-blocks-nested-b
test/runtime/samples/nested-transition-detach-each
test/runtime/samples/transition-js-local-nested-each
test/runtime/samples/transition-js-local-nested-each-keyed
test/runtime/samples/transition-js-nested-each
test/runtime/samples/transition-js-nested-each-delete
test/runtime/samples/transition-js-nested-each-keyed
test/runtime/samples/transition-js-nested-each-keyed-2
a778e50b fix globals shadowing template scope (#3674)
a821aa7a merge sveltejs/master -> devtools
d8b4dd74 Merge pull request #3533 from sveltejs/gh-3512
cfc7e6af Check expression type before getting store name
0a4caeb7 Add store data to bindings
21e02131 tweak
6ea7d77f preserve arrow function event handlers
063e9292 DRY stuff out a bit
5ad64890 simplify
46bfaff1 inline $$invalidate calls - fixes #3512
f41bbad6 prefer let bindings
23b8499a prefer indented blocks

~~~

#### 4. bash

~~~
for d in test/js/samples/debug-*; do echo "=== $d"; ls $d; cat $d/input.svelte $d/_config.js; done; cat test/js/samples/debug-hoisted/expected.js test/js/samples/debug-foo/expected.js; cat test/js/index.js; cat src/compiler/compile/nodes/DebugTag.ts src/compiler/compile/render_ssr/handlers/DebugTag.ts; git log --oneline -8 -- src/compiler/compile/render_dom/wrappers/DebugTag.ts; grep -n "debug" -r test --include=*.svelte -l; ls -la compiler.js
~~~

**Result 4**

~~~
exit code 0, 0.4s
=== test/js/samples/debug-empty
_config.js
expected.js
input.svelte
<script>
	export let name;
</script>

<h1>Hello {name}!</h1>
{@debug}export default {
	options: {
		dev: true
	}
};=== test/js/samples/debug-foo
_config.js
expected.js
input.svelte
<script>
	export let things;
	export let foo;
</script>

{#each things as thing}
	<span>{thing.name}</span>
	{@debug foo}
{/each}

<p>foo: {foo}</p>export default {
	options: {
		dev: true
	}
};=== test/js/samples/debug-foo-bar-baz-things
_config.js
expected.js
input.svelte
<script>
	export let things;
	export let foo;
	export let bar;
	export let baz;
</script>

{#each things as thing}
	<span>{thing.name}</span>
	{@debug foo, bar, baz, thing}
{/each}

<p>foo: {foo}</p>export default {
	options: {
		dev: true
	}
};=== test/js/samples/debug-hoisted
_config.js
expected.js
input.svelte
<script>
	let obj = { x: 5 };
	let kobzol = 5;
</script>

{@debug obj, kobzol}
export default {
	options: {
		dev: true
	}
};
=== test/js/samples/debug-ssr-foo
_config.js
expected.js
input.svelte
<script>
	export let things;
	export let foo;
</script>

{#each things as thing}
	<span>{thing.name}</span>
	{@debug foo}
{/each}

<p>foo: {foo}</p>export default {
	options: {
		generate: 'ssr',
		dev: true
	}
};/* generated by Svelte vX.Y.Z */
import {
	SvelteComponentDev,
	dispatch_dev,
	init,
	noop,
	safe_not_equal
} from "svelte/internal";

const file = undefined;

function create_fragment(ctx) {
	const block = {
		c: function create() {
			{
				const { obj } = ctx;
				console.log({ obj, kobzol });
				debugger;
			}
		},

		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},

		m: noop,

		p: function update(changed, ctx) {
			if (changed.obj || changed.kobzol) {
				const { obj } = ctx;
				console.log({ obj, kobzol });
				debugger;
			}
		},

		i: noop,
		o: noop,
		d: noop
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_fragment.name, type: "component", source: "", ctx });
	return block;
}

let kobzol = 5;

function instance($$self) {
	let obj = { x: 5 };

	$$self.$capture_state = () => {
		return {};
	};

	$$self.$inject_state = $$props => {
		if ('obj' in $$props) $$invalidate('obj', obj = $$props.obj);
		if ('kobzol' in $$props) $$invalidate('kobzol', kobzol = $$props.kobzol);
	};

	return { obj };
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, []);
		dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "Component", options, id: create_fragment.name });
	}
}

export default Component;/* generated by Svelte vX.Y.Z */
import {
	SvelteComponentDev,
	add_location,
	append_dev,
	destroy_each,
	detach_dev,
	dispatch_dev,
	element,
	init,
	insert_dev,
	noop,
	safe_not_equal,
	set_data_dev,
	space,
	text
} from "svelte/internal";

const file = undefined;

function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.thing = list[i];
	return child_ctx;
}

// (6:0) {#each things as thing}
function create_each_block(ctx) {
	var span, t0_value = ctx.thing.name + "", t0, t1;

	const block = {
		c: function create() {
			span = element("span");
			t0 = text(t0_value);
			t1 = space();

			{
				const { foo } = ctx;
				console.log({ foo });
				debugger;
			}
			add_location(span, file, 6, 1, 82);
		},

		m: function mount(target, anchor) {
			insert_dev(target, span, anchor);
			append_dev(span, t0);
			insert_dev(target, t1, anchor);
		},

		p: function update(changed, ctx) {
			if ((changed.things) && t0_value !== (t0_value = ctx.thing.name + "")) {
				set_data_dev(t0, t0_value);
			}

			if (changed.foo) {
				const { foo } = ctx;
				console.log({ foo });
				debugger;
			}
		},

		d: function destroy(detaching) {
			if (detaching) {
				detach_dev(span);
				detach_dev(t1);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block.name, type: "each", source: "(6:0) {#each things as thing}", ctx });
	return block;
}

function create_fragment(ctx) {
	var t0, p, t1, t2;

	let each_value = ctx.things;

	let each_blocks = [];

	for (let i = 0; i < each_value.length; i += 1) {
		each_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			t0 = space();
			p = element("p");
			t1 = text("foo: ");
			t2 = text(ctx.foo);
			add_location(p, file, 10, 0, 131);
		},

		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, t0, anchor);
			insert_dev(target, p, anchor);
			append_dev(p, t1);
			append_dev(p, t2);
		},

		p: function update(changed, ctx) {
			if (changed.things) {
				each_value = ctx.things;

				let i;
				for (i = 0; i < each_value.length; i += 1) {
					const child_ctx = get_each_context(ctx, each_value, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(t0.parentNode, t0);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value.length;
			}

			if (changed.foo) {
				set_data_dev(t2, ctx.foo);
			}
		},

		i: noop,
		o: noop,

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(t0);
				detach_dev(p);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_fragment.name, type: "component", source: "", ctx });
	return block;
}

function instance($$self, $$props, $$invalidate) {
	let { things, foo } = $$props;

	const writable_props = ['things', 'foo'];
	Object.keys($$props).forEach(key => {
		if (!writable_props.includes(key) && !key.startsWith('$$')) console.warn(`<Component> was created with unknown prop '${key}'`);
	});

	$$self.$set = $$props => {
		if ('things' in $$props) $$invalidate('things', things = $$props.things);
		if ('foo' in $$props) $$invalidate('foo', foo = $$props.foo);
	};

	$$self.$capture_state = () => {
		return { things, foo };
	};

	$$self.$inject_state = $$props => {
		if ('things' in $$props) $$invalidate('things', things = $$props.things);
		if ('foo' in $$props) $$invalidate('foo', foo = $$props.foo);
	};

	return { things, foo };
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, ["things", "foo"]);
		dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "Component", options, id: create_fragment.name });

		const { ctx } = this.$$;
		const props = options.props || {};
		if (ctx.things === undefined && !('things' in props)) {
			console.warn("<Component> was created without expected prop 'things'");
		}
		if (ctx.foo === undefined && !('foo' in props)) {
			console.warn("<Component> was created without expected prop 'foo'");
		}
	}

	get things() {
		throw new Error("<Component>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	set things(value) {
		throw new Error("<Component>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	get foo() {
		throw new Error("<Component>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	set foo(value) {
		throw new Error("<Component>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}
}

export default Component;import * as assert from "assert";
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
import Node from './shared/Node';
import Expression from './shared/Expression';

export default class DebugTag extends Node {
	type: 'DebugTag';
	expressions: Expression[];

	constructor(component, parent, scope, info) {
		super(component, parent, scope, info);

		this.expressions = info.identifiers.map(node => {
			return new Expression(component, parent, scope, node);
		});
	}
}
import { stringify } from '../../utils/stringify';
import DebugTag from '../../nodes/DebugTag';
import Renderer, { RenderOptions } from '../Renderer';
export default function(node: DebugTag, renderer: Renderer, options: RenderOptions) {
	if (!options.dev) return;

	const filename = options.filename || null;
	const { line, column } = options.locate(node.start + 1);

	const obj = node.expressions.length === 0
		? `{}`
		: `{ ${node.expressions
			.map(e => e.node.name)
			.join(', ')} }`;

	const str = '${@debug(' + `${filename && stringify(filename)}, ${line}, ${column}, ${obj})}`;

	renderer.append(str);
}
324be53a merge master -> snake_case
80ebdc17 rename kebab-case files - supercedes #2890
test/js/samples/debug-hoisted/input.svelte
test/js/samples/debug-foo-bar-baz-things/input.svelte
test/js/samples/debug-foo/input.svelte
test/js/samples/debug-ssr-foo/input.svelte
test/js/samples/debug-empty/input.svelte
test/validator/samples/debug-invalid-args/input.svelte
-rw-r--r-- 1 root root 394840 Aug 28  2025 compiler.js

~~~

#### 5. bash

~~~
cat src/compiler/compile/render_dom/Block.ts; grep -rn "\.join(' || ')\|join(' || ')" src/compiler; sed -n 120,300p src/compiler/compile/nodes/shared/Expression.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s
import CodeBuilder from '../utils/CodeBuilder';
import deindent from '../utils/deindent';
import Renderer from './Renderer';
import Wrapper from './wrappers/shared/Wrapper';
import { stringify, escape } from '../utils/stringify';

export interface BlockOptions {
	parent?: Block;
	name: string;
	type: string;
	renderer?: Renderer;
	comment?: string;
	key?: string;
	bindings?: Map<string, { object: string; property: string; snippet: string; store: string; tail: string }>;
	dependencies?: Set<string>;
}

export default class Block {
	parent?: Block;
	renderer: Renderer;
	name: string;
	type: string;
	comment?: string;

	wrappers: Wrapper[];

	key: string;
	first: string;

	dependencies: Set<string>;

	bindings: Map<string, { object: string; property: string; snippet: string; store: string; tail: string }>;

	builders: {
		init: CodeBuilder;
		create: CodeBuilder;
		claim: CodeBuilder;
		hydrate: CodeBuilder;
		mount: CodeBuilder;
		measure: CodeBuilder;
		fix: CodeBuilder;
		animate: CodeBuilder;
		intro: CodeBuilder;
		update: CodeBuilder;
		outro: CodeBuilder;
		destroy: CodeBuilder;
	};

	event_listeners: string[] = [];

	maintain_context: boolean;
	has_animation: boolean;
	has_intros: boolean;
	has_outros: boolean;
	has_intro_method: boolean; // could have the method without the transition, due to siblings
	has_outro_method: boolean;
	outros: number;

	aliases: Map<string, string>;
	variables: Map<string, string>;
	get_unique_name: (name: string) => string;

	has_update_method = false;
	autofocus: string;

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

		this.dependencies = new Set();

		this.bindings = options.bindings;

		this.builders = {
			init: new CodeBuilder(),
			create: new CodeBuilder(),
			claim: new CodeBuilder(),
			hydrate: new CodeBuilder(),
			mount: new CodeBuilder(),
			measure: new CodeBuilder(),
			fix: new CodeBuilder(),
			animate: new CodeBuilder(),
			intro: new CodeBuilder(),
			update: new CodeBuilder(),
			outro: new CodeBuilder(),
			destroy: new CodeBuilder(),
		};

		this.has_animation = false;
		this.has_intro_method = false; // a block could have an intro method but not intro transitions, e.g. if a sibling block has intros
		this.has_outro_method = false;
		this.outros = 0;

		this.get_unique_name = this.renderer.component.get_unique_name_maker();
		this.variables = new Map();

		this.aliases = new Map().set('ctx', this.get_unique_name('ctx'));
		if (this.key) this.aliases.set('key', this.get_unique_name('key'));
	}

	assign_variable_names() {
		const seen = new Set();
		const dupes = new Set();

		let i = this.wrappers.length;

		while (i--) {
			const wrapper = this.wrappers[i];

			if (!wrapper.var) continue;
			if (wrapper.parent && wrapper.parent.can_use_innerhtml) continue;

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
				wrapper.var = this.get_unique_name(wrapper.var + i);
			} else {
				wrapper.var = this.get_unique_name(wrapper.var);
			}
		}
	}

	add_dependencies(dependencies: Set<string>) {
		dependencies.forEach(dependency => {
			this.dependencies.add(dependency);
		});

		this.has_update_method = true;
	}

	add_element(
		name: string,
		render_statement: string,
		claim_statement: string,
		parent_node: string,
		no_detach?: boolean
	) {
		this.add_variable(name);
		this.builders.create.add_line(`${name} = ${render_statement};`);

		if (this.renderer.options.hydratable) {
			this.builders.claim.add_line(`${name} = ${claim_statement || render_statement};`);
		}

		if (parent_node) {
			this.builders.mount.add_line(`@append(${parent_node}, ${name});`);
			if (parent_node === '@_document.head' && !no_detach) this.builders.destroy.add_line(`@detach(${name});`);
		} else {
			this.builders.mount.add_line(`@insert(#target, ${name}, anchor);`);
			if (!no_detach) this.builders.destroy.add_conditional('detaching', `@detach(${name});`);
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

	add_variable(name: string, init?: string) {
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
			this.aliases.set(name, this.get_unique_name(name));
		}

		return this.aliases.get(name);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, { key: null }, options, { parent: this }));
	}

	get_contents(local_key?: string) {
		const { dev } = this.renderer.options;

		if (this.has_outros) {
			this.add_variable('#current');

			if (!this.builders.intro.is_empty()) {
				this.builders.intro.add_line(`#current = true;`);
				this.builders.mount.add_line(`#current = true;`);
			}

			if (!this.builders.outro.is_empty()) {
				this.builders.outro.add_line(`#current = false;`);
			}
		}

		if (this.autofocus) {
			this.builders.mount.add_line(`${this.autofocus}.focus();`);
		}

		this.render_listeners();

		const properties = new CodeBuilder();

		const method_name = (short: string, long: string) => dev ? `${short}: function
...[3596 characters omitted]...
t_symbol: true })}, ctx });
					return block;`
				: deindent`
					return {
						${properties}
					};`
			}
		`.replace(/([^{])(#+)(\w*)/g, (_match: string, pre: string, sigil: string, name: string) => {
			return pre + (sigil === '#' ? this.alias(name) : sigil.slice(1) + name);
		});
		/* eslint-enable @typescript-eslint/indent,indent */
	}

	render_listeners(chunk: string = '') {
		if (this.event_listeners.length > 0) {
			this.add_variable(`#dispose${chunk}`);

			if (this.event_listeners.length === 1) {
				this.builders.hydrate.add_line(
					`#dispose${chunk} = ${this.event_listeners[0]};`
				);

				this.builders.destroy.add_line(
					`#dispose${chunk}();`
				);
			} else {
				this.builders.hydrate.add_block(deindent`
					#dispose${chunk} = [
						${this.event_listeners.join(',\n')}
					];
				`);

				this.builders.destroy.add_line(
					`@run_all(#dispose${chunk});`
				);
			}
		}
	}

	toString() {
		const local_key = this.key && this.get_unique_name('key');

		return deindent`
			${this.comment && `// ${escape(this.comment, { only_escape_at_symbol: true })}`}
			function ${this.name}(${this.key ? `${local_key}, ` : ''}ctx) {
				${this.get_contents(local_key)}
			}
		`;
	}
}
src/compiler/compile/render_dom/index.ts:317:					.map(n => `$$dirty.${n}`).join(' || ');
src/compiler/compile/render_dom/wrappers/Slot.ts:93:					changes_props.push(`${attribute.name}: ${dynamic_dependencies.join(' || ')}`);
src/compiler/compile/render_dom/wrappers/Slot.ts:171:		let update_conditions = dynamic_dependencies.map(name => `changed.${name}`).join(' || ');
src/compiler/compile/render_dom/wrappers/EachBlock.ts:474:			.join(' || ');
src/compiler/compile/render_dom/wrappers/IfBlock.ts:259:							? `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`
src/compiler/compile/render_dom/wrappers/IfBlock.ts:359:						${snippet && `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`}
src/compiler/compile/render_dom/wrappers/IfBlock.ts:511:				block.builders.update.add_block(`if (${branch.dependencies.map(n => `changed.${n}`).join(' || ')}) ${branch.condition} = ${branch.snippet}`);
src/compiler/compile/render_dom/wrappers/Title.ts:79:					dependencies.map(dependency => `changed.${dependency}`).join(' || ')
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:195:						? `(${Array.from(dependencies).map(d => `changed.${d}`).join(' || ')})`
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:227:				const conditions = Array.from(all_dependencies).map(dep => `changed.${dep}`).join(' || ');
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:238:						const condition = dependencies.map(dependency => `changed.${dependency}`).join(' || ');
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:249:			updates.push(`if (${non_let_dependencies.map(n => `changed.${n}`).join(' || ')}) ${name_changes}.$$scope = { changed, ctx };`);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:279:				if (!${updating} && ${[...binding.expression.dependencies].map((dependency: string) => `changed.${dependency}`).join(' || ')}) {
src/compiler/compile/render_dom/wrappers/Window.ts:88:				].filter(Boolean).join(' || ');
src/compiler/compile/render_dom/wrappers/Window.ts:146:					).join(' || ')
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:190:				`(${dependencies.map(dep => `'${dep}' in changed`).join(' || ')})`
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:32:				dependencies.map((dependency: string) => `changed.${dependency}`).join(' || ')
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:68:		const condition = Array.from(contextual_dependencies).map(name => `${name} !== ctx.${name}`).join(' || ');
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:35:			const deps = dependencies.map(dependency => `changed.${dependency}`).join(' || ');
src/compiler/compile/render_dom/wrappers/DebugTag.ts:51:			const condition = Array.from(dependencies).map(d => `changed.${d}`).join(' || ');
src/compiler/compile/render_dom/wrappers/Element/index.ts:526:				.join(' || ');
src/compiler/compile/render_dom/wrappers/Element/index.ts:597:					? `(${[...attr.dependencies].map(d => `changed.${d}`).join(' || ')})`
src/compiler/compile/render_dom/wrappers/Element/index.ts:828:				const deps = all_dependencies.map(dependency => `changed${quote_prop_if_necessary(dependency)}`).join(' || ');
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:155:				dependencies.map(dependency => `changed.${dependency}`).join(' || ')
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:105:				`(${dependency_array.map(prop => `changed.${prop}`).join(' || ')})`
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:49:						dependencies.map(dependency => `changed.${dependency}`).join(' || ')

				if (!function_expression && /FunctionExpression/.test(node.type)) {
					function_expression = node;
				}

				if (is_reference(node, parent)) {
					const { name, nodes } = flatten_reference(node);

					if (scope.has(name)) return;

					if (globals.has(name) && !(component.var_lookup.has(name) || template_scope.names.has(name))) return;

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

						const owner = template_scope.get_owner(name);
						const is_index = owner.type === 'EachBlock' && owner.key && name === owner.index;

						if (!lazy || is_index) {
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
					if (globals.has(name) && !(component.var_lookup.has(name) || template_scope.names.has(name))) return;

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

~~~

#### 6. bash

~~~
sed -n 165,330p src/compiler/compile/render_dom/wrappers/EachBlock.ts
~~~

**Result 6**

~~~
exit code 0, 0.2s
		}

		block.add_dependencies(this.block.dependencies);

		if (this.block.has_outros || (this.else && this.else.block.has_outros)) {
			block.add_outro();
		}
	}

	render(block: Block, parent_node: string, parent_nodes: string) {
		if (this.fragment.nodes.length === 0) return;

		const { renderer } = this;
		const { component } = renderer;

		const needs_anchor = this.next
			? !this.next.is_dom_node() :
			!parent_node || !this.parent.is_dom_node();

		this.context_props = this.node.contexts.map(prop => `child_ctx.${prop.key.name} = ${attach_head('list[i]', prop.tail)};`);

		if (this.node.has_binding) this.context_props.push(`child_ctx.${this.vars.each_block_value} = list;`);
		if (this.node.has_binding || this.node.index) this.context_props.push(`child_ctx.${this.index_name} = i;`);

		const snippet = this.node.expression.render(block);

		block.builders.init.add_line(`let ${this.vars.each_block_value} = ${snippet};`);

		renderer.blocks.push(deindent`
			function ${this.vars.get_each_context}(ctx, list, i) {
				const child_ctx = @_Object.create(ctx);
				${this.context_props}
				return child_ctx;
			}
		`);

		const initial_anchor_node = parent_node ? 'null' : 'anchor';
		const initial_mount_node = parent_node || '#target';
		const update_anchor_node = needs_anchor
			? block.get_unique_name(`${this.var}_anchor`)
			: (this.next && this.next.var) || 'null';
		const update_mount_node = this.get_update_mount_node(update_anchor_node);

		const args = {
			block,
			parent_node,
			parent_nodes,
			snippet,
			initial_anchor_node,
			initial_mount_node,
			update_anchor_node,
			update_mount_node
		};

		if (this.node.key) {
			this.render_keyed(args);
		} else {
			this.render_unkeyed(args);
		}

		if (this.block.has_intro_method || this.block.has_outro_method) {
			block.builders.intro.add_block(deindent`
				for (let #i = 0; #i < ${this.vars.data_length}; #i += 1) {
					@transition_in(${this.vars.iterations}[#i]);
				}
			`);
		}

		if (needs_anchor) {
			block.add_element(
				update_anchor_node,
				`@empty()`,
				parent_nodes && `@empty()`,
				parent_node
			);
		}

		if (this.else) {
			const each_block_else = component.get_unique_name(`${this.var}_else`);

			block.builders.init.add_line(`let ${each_block_else} = null;`);

			// TODO neaten this up... will end up with an empty line in the block
			block.builders.init.add_block(deindent`
				if (!${this.vars.data_length}) {
					${each_block_else} = ${this.else.block.name}(ctx);
					${each_block_else}.c();
				}
			`);

			block.builders.mount.add_block(deindent`
				if (${each_block_else}) {
					${each_block_else}.m(${initial_mount_node}, ${initial_anchor_node});
				}
			`);

			if (this.else.block.has_update_method) {
				block.builders.update.add_block(deindent`
					if (!${this.vars.data_length} && ${each_block_else}) {
						${each_block_else}.p(changed, ctx);
					} else if (!${this.vars.data_length}) {
						${each_block_else} = ${this.else.block.name}(ctx);
						${each_block_else}.c();
						${each_block_else}.m(${update_mount_node}, ${update_anchor_node});
					} else if (${each_block_else}) {
						${each_block_else}.d(1);
						${each_block_else} = null;
					}
				`);
			} else {
				block.builders.update.add_block(deindent`
					if (${this.vars.data_length}) {
						if (${each_block_else}) {
							${each_block_else}.d(1);
							${each_block_else} = null;
						}
					} else if (!${each_block_else}) {
						${each_block_else} = ${this.else.block.name}(ctx);
						${each_block_else}.c();
						${each_block_else}.m(${update_mount_node}, ${update_anchor_node});
					}
				`);
			}

			block.builders.destroy.add_block(deindent`
				if (${each_block_else}) ${each_block_else}.d(${parent_node ? '' : 'detaching'});
			`);
		}

		this.fragment.render(this.block, null, 'nodes');

		if (this.else) {
			this.else.fragment.render(this.else.block, null, 'nodes');
		}
	}

	render_keyed({
		block,
		parent_node,
		parent_nodes,
		snippet,
		initial_anchor_node,
		initial_mount_node,
		update_anchor_node,
		update_mount_node
	}: {
		block: Block;
		parent_node: string;
		parent_nodes: string;
		snippet: string;
		initial_anchor_node: string;
		initial_mount_node: string;
		update_anchor_node: string;
		update_mount_node: string;
	}) {
		const {
			create_each_block,
			length,
			iterations,
			view_length
		} = this.vars;

		const get_key = block.get_unique_name('get_key');
		const lookup = block.get_unique_name(`${this.var}_lookup`);

		block.add_variable(iterations, '[]');

~~~

#### 7. bash

~~~
cat > /tmp/t.js <<'E'
const s=require('/testbed/compiler.js');const acorn=require('/testbed/node_modules/acorn');
const c={
debug_nested:`<script>let panes=[[1,2],[3]];</script>{#each panes as pane, paneIndex}{@debug paneIndex}{#each pane as x, i}<p>{paneIndex} {i} {x}</p>{/each}{/each}`,
debug_inner:`<script>export let panes=[[1,2],[3]];</script>{#each panes as pane, paneIndex}{#each pane as x, i}{@debug paneIndex}<p>{paneIndex} {i} {x}</p>{/each}{/each}`,
nodebug:`<script>export let panes=[[1,2],[3]];</script>{#each panes as pane, paneIndex}{#each pane as x, i}<p>{paneIndex} {i}</p>{/each}{/each}`,
staticinner:`<script>export let panes=[[1,2],[3]];</script>{#each panes as pane, paneIndex}{#each [1,2] as x, i}<p on:click={()=>console.log(paneIndex,i)}>{paneIndex} {i}</p>{/each}{/each}`,
hoisted:`<script>import a from 'a'; const k=1;</script>{@debug a}{@debug k}<p/>`,
awaitd:`{#await Promise.resolve(1) then v}{@debug v}{/await}`,
};
for(const k in c)for(const dev of [true,false]){const r=s.compile(c[k],{dev}).js.code;let e='ok';try{acorn.parse(r,{sourceType:'module',ecmaVersion:2019})}catch(x){e=x.message}
console.log('#####',k,dev,e); if(dev||process.argv[2]) if(e!='ok'||k=='staticinner')console.log(r)}
E
node /tmp/t.js
~~~

**Result 7**

~~~
exit code 0, 0.7s
##### debug_nested true Unexpected token (107:7)
/* generated by Svelte v3.12.1 */
import {
	SvelteComponentDev,
	add_location,
	append_dev,
	destroy_each,
	detach_dev,
	dispatch_dev,
	element,
	empty,
	init,
	insert_dev,
	noop,
	safe_not_equal,
	space,
	text
} from "svelte/internal";

const file = undefined;

function get_each_context_1(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.x = list[i];
	child_ctx.i = i;
	return child_ctx;
}

function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.pane = list[i];
	child_ctx.paneIndex = i;
	return child_ctx;
}

// (1:89) {#each pane as x, i}
function create_each_block_1(ctx) {
	var p, t0, t1, t2, t3, t4_value = ctx.x + "", t4;

	const block = {
		c: function create() {
			p = element("p");
			t0 = text(ctx.paneIndex);
			t1 = space();
			t2 = text(ctx.i);
			t3 = space();
			t4 = text(t4_value);
			add_location(p, file, 0, 109, 109);
		},

		m: function mount(target, anchor) {
			insert_dev(target, p, anchor);
			append_dev(p, t0);
			append_dev(p, t1);
			append_dev(p, t2);
			append_dev(p, t3);
			append_dev(p, t4);
		},

		p: noop,

		d: function destroy(detaching) {
			if (detaching) {
				detach_dev(p);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block_1.name, type: "each", source: "(1:89) {#each pane as x, i}", ctx });
	return block;
}

// (1:39) {#each panes as pane, paneIndex}
function create_each_block(ctx) {
	var each_1_anchor;

	let each_value_1 = ctx.pane;

	let each_blocks = [];

	for (let i = 0; i < each_value_1.length; i += 1) {
		each_blocks[i] = create_each_block_1(get_each_context_1(ctx, each_value_1, i));
	}

	const block = {
		c: function create() {
			{
				const { paneIndex } = ctx;
				console.log({ paneIndex });
				debugger;
			}

			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: function update(changed, ctx) {
			if () {
				const { paneIndex } = ctx;
				console.log({ paneIndex });
				debugger;
			}

			if (changed.panes) {
				each_value_1 = ctx.pane;

				let i;
				for (i = 0; i < each_value_1.length; i += 1) {
					const child_ctx = get_each_context_1(ctx, each_value_1, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block_1(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value_1.length;
			}
		},

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block.name, type: "each", source: "(1:39) {#each panes as pane, paneIndex}", ctx });
	return block;
}

function create_fragment(ctx) {
	var each_1_anchor;

	let each_value = ctx.panes;

	let each_blocks = [];

	for (let i = 0; i < each_value.length; i += 1) {
		each_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: function update(changed, ctx) {
			if (changed.panes) {
				each_value = ctx.panes;

				let i;
				for (i = 0; i < each_value.length; i += 1) {
					const child_ctx = get_each_context(ctx, each_value, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value.length;
			}
		},

		i: noop,
		o: noop,

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_fragment.name, type: "component", source: "", ctx });
	return block;
}

function instance($$self) {
	let panes=[[1,2],[3]];

	$$self.$capture_state = () => {
		return {};
	};

	$$self.$inject_state = $$props => {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
	};

	return { panes };
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, []);
		dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "Component", options, id: create_fragment.name });
	}
}

export default Component;
##### debug_nested false ok
##### debug_inner true Unexpected token (67:7)
/* generated by Svelte v3.12.1 */
import {
	SvelteComponentDev,
	add_location,
	append_dev,
	destroy_each,
	detach_dev,
	dispatch_dev,
	element,
	empty,
	init,
	insert_dev,
	noop,
	safe_not_equal,
	set_data_dev,
	space,
	text
} from "svelte/internal";

const file = undefined;

function get_each_context_1(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.x = list[i];
	child_ctx.i = i;
	return child_ctx;
}

function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.pane = list[i];
	child_ctx.paneIndex = i;
	return child_ctx;
}

// (1:78) {#each pane as x, i}
function create_each_block_1(ctx) {
...[1004 characters omitted]...
 });
	return block;
}

// (1:46) {#each panes as pane, paneIndex}
function create_each_block(ctx) {
	var each_1_anchor;

	let each_value_1 = ctx.pane;

	let each_blocks = [];

	for (let i = 0; i < each_value_1.length; i += 1) {
		each_blocks[i] = create_each_block_1(get_each_context_1(ctx, each_value_1, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: function update(changed, ctx) {
			if (changed.panes) {
				each_value_1 = ctx.pane;

				let i;
				for (i = 0; i < each_value_1.length; i += 1) {
					const child_ctx = get_each_context_1(ctx, each_value_1, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block_1(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value_1.length;
			}
		},

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block.name, type: "each", source: "(1:46) {#each panes as pane, paneIndex}", ctx });
	return block;
}

function create_fragment(ctx) {
	var each_1_anchor;

	let each_value = ctx.panes;

	let each_blocks = [];

	for (let i = 0; i < each_value.length; i += 1) {
		each_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: function update(changed, ctx) {
			if (changed.panes) {
				each_value = ctx.panes;

				let i;
				for (i = 0; i < each_value.length; i += 1) {
					const child_ctx = get_each_context(ctx, each_value, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value.length;
			}
		},

		i: noop,
		o: noop,

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_fragment.name, type: "component", source: "", ctx });
	return block;
}

function instance($$self, $$props, $$invalidate) {
	let { panes=[[1,2],[3]] } = $$props;

	const writable_props = ['panes'];
	Object.keys($$props).forEach(key => {
		if (!writable_props.includes(key) && !key.startsWith('$$')) console.warn(`<Component> was created with unknown prop '${key}'`);
	});

	$$self.$set = $$props => {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
	};

	$$self.$capture_state = () => {
		return { panes };
	};

	$$self.$inject_state = $$props => {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
	};

	return { panes };
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, ["panes"]);
		dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "Component", options, id: create_fragment.name });
	}

	get panes() {
		throw new Error("<Component>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	set panes(value) {
		throw new Error("<Component>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}
}

export default Component;
##### debug_inner false ok
##### nodebug true ok
##### nodebug false ok
##### staticinner true ok
/* generated by Svelte v3.12.1 */
import {
	SvelteComponentDev,
	add_location,
	append_dev,
	destroy_each,
	detach_dev,
	dispatch_dev,
	element,
	empty,
	init,
	insert_dev,
	listen_dev,
	noop,
	safe_not_equal,
	space,
	text
} from "svelte/internal";

const file = undefined;

function get_each_context_1(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.x = list[i];
	child_ctx.i = i;
	return child_ctx;
}

function get_each_context(ctx, list, i) {
	const child_ctx = Object.create(ctx);
	child_ctx.pane = list[i];
	child_ctx.paneIndex = i;
	return child_ctx;
}

// (1:78) {#each [1,2] as x, i}
function create_each_block_1(ctx) {
	var p, t0, t1, t2, dispose;

	function click_handler() {
		return ctx.click_handler(ctx);
	}

	const block = {
		c: function create() {
			p = element("p");
			t0 = text(ctx.paneIndex);
			t1 = space();
			t2 = text(ctx.i);
			add_location(p, file, 0, 99, 99);
			dispose = listen_dev(p, "click", click_handler);
		},

		m: function mount(target, anchor) {
			insert_dev(target, p, anchor);
			append_dev(p, t0);
			append_dev(p, t1);
			append_dev(p, t2);
		},

		p: function update(changed, new_ctx) {
			ctx = new_ctx;
		},

		d: function destroy(detaching) {
			if (detaching) {
				detach_dev(p);
			}

			dispose();
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block_1.name, type: "each", source: "(1:78) {#each [1,2] as x, i}", ctx });
	return block;
}

// (1:46) {#each panes as pane, paneIndex}
function create_each_block(ctx) {
	var each_1_anchor;

	let each_value_1 = [1,2];

	let each_blocks = [];

	for (let i = 0; i < 2; i += 1) {
		each_blocks[i] = create_each_block_1(get_each_context_1(ctx, each_value_1, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < 2; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < 2; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: noop,

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_each_block.name, type: "each", source: "(1:46) {#each panes as pane, paneIndex}", ctx });
	return block;
}

function create_fragment(ctx) {
	var each_1_anchor;

	let each_value = ctx.panes;

	let each_blocks = [];

	for (let i = 0; i < each_value.length; i += 1) {
		each_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));
	}

	const block = {
		c: function create() {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].c();
			}

			each_1_anchor = empty();
		},

		l: function claim(nodes) {
			throw new Error("options.hydrate only works if the component was compiled with the `hydratable: true` option");
		},

		m: function mount(target, anchor) {
			for (let i = 0; i < each_blocks.length; i += 1) {
				each_blocks[i].m(target, anchor);
			}

			insert_dev(target, each_1_anchor, anchor);
		},

		p: function update(changed, ctx) {
			if (changed.panes) {
				each_value = ctx.panes;

				let i;
				for (i = 0; i < each_value.length; i += 1) {
					const child_ctx = get_each_context(ctx, each_value, i);

					if (each_blocks[i]) {
						each_blocks[i].p(changed, child_ctx);
					} else {
						each_blocks[i] = create_each_block(child_ctx);
						each_blocks[i].c();
						each_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);
					}
				}

				for (; i < each_blocks.length; i += 1) {
					each_blocks[i].d(1);
				}
				each_blocks.length = each_value.length;
			}
		},

		i: noop,
		o: noop,

		d: function destroy(detaching) {
			destroy_each(each_blocks, detaching);

			if (detaching) {
				detach_dev(each_1_anchor);
			}
		}
	};
	dispatch_dev("SvelteRegisterBlock", { block, id: create_fragment.name, type: "component", source: "", ctx });
	return block;
}

function instance($$self, $$props, $$invalidate) {
	let { panes=[[1,2],[3]] } = $$props;

	const writable_props = ['panes'];
	Object.keys($$props).forEach(key => {
		if (!writable_props.includes(key) && !key.startsWith('$$')) console.warn(`<Component> was created with unknown prop '${key}'`);
	});

	const click_handler = ({ paneIndex, i }) => console.log(paneIndex,i);

	$$self.$set = $$props => {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
	};

	$$self.$capture_state = () => {
		return { panes };
	};

	$$self.$inject_state = $$props => {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
	};

	return { panes, click_handler };
}

class Component extends SvelteComponentDev {
	constructor(options) {
		super(options);
		init(this, options, instance, create_fragment, safe_not_equal, ["panes"]);
		dispatch_dev("SvelteRegisterComponent", { component: this, tagName: "Component", options, id: create_fragment.name });
	}

	get panes() {
		throw new Error("<Component>: Props cannot be read directly from the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}

	set panes(value) {
		throw new Error("<Component>: Props cannot be set directly on the component instance unless compiling with 'accessors: true' or '<svelte:options accessors/>'");
	}
}

export default Component;
##### staticinner false ok
##### hoisted true ok
##### hoisted false ok
##### awaitd true ok
##### awaitd false ok

~~~

**Solver note**

~~~
The generated `if ()` appears for a `{@debug}` on an unkeyed index, which has no dependencies. I'm checking every other place such an index is used, for both syntax and runtime, since the issue says it also breaks nested loops without debug.


~~~

#### 8. bash

~~~
cat > /tmp/p.js <<'E'
const s=require('/testbed/compiler.js');const acorn=require('/testbed/node_modules/acorn');
const uses={
text:`{pi}`,debug:`{@debug pi}`,debugMulti:`{@debug pi, x}`,debug2idx:`{@debug pi, i}`,html:`{@html pi}`,attr:`<p title={pi}/>`,attrT:`<p title="a{pi}b{i}"/>`,cls:`<p class:a={pi}/>`,clsShort:`<p class:pi/>`,clsBoth:`<p class="z{pi}" class:a={pi}/>`,style:`<p style="width:{pi}px"/>`,
spread:`<p {...{a:pi}}/>`,spread2:`<p {...{a:pi}} title={pi}/>`,action:`<p use:act={pi}/>`,actionO:`<p use:act={{pi,i}}/>`,trans:`<p transition:tr={{pi}}/>`,inn:`<p in:tr={{pi}} out:tr={{i}}/>`,
if_:`{#if pi}<p/>{/if}`,ifelse:`{#if pi}<p/>{:else if i}b{:else}<b/>{/if}`,iftr:`{#if pi}<p transition:tr/>{:else}<b/>{/if}`,ifcomp:`{#if pi}<C/>{/if}`,ifcall:`{#if f(pi)}<p/>{:else if f(i)}<C/>{/if}`,
await_:`{#await pi}w{:then v}{v}{pi}{:catch e}{e}{/await}`,awaitf:`{#await f(pi) then v}{v}{pi}{@debug v}{/await}`,
comp:`<C {pi}/>`,compspread:`<C {...{pi}}/>`,compspread2:`<C {...{pi}} a={pi}/>`,compslot:`<C>{pi}</C>`,compslotdbg:`<C let:z>{@debug pi}{pi}{z}</C>`,compslotdbg2:`<C let:z>{@debug z}{z}</C>`,dyn:`<svelte:component this={cs[pi]} a={pi}/>`,
slot:`<slot {pi}/>`,slotfb:`<slot {pi}>{pi}</slot>`,on:`<p on:click={()=>f(pi)}/>`,bind:`<input bind:value={panes[pi][i]}>`,bindx:`<input bind:value={x}>`,bindthis:`<p bind:this={refs[pi]}/>`,compbind:`<C bind:v={refs[pi]}/>`,compbindthis:`<C bind:this={refs[pi]}/>`,
each3:`{#each [pi] as q}{q}{/each}`,eachelse:`{#each f(pi) as q, j}{q}{pi}{@debug j}{:else}{pi}{@debug pi}{/each}`,eachkey:`{#each f(pi) as q, j (q)}{q}{j}{@debug j}{/each}`,textarea:`<textarea value={pi}/>`,select:`<select value={pi}><option value={pi}>{pi}</option></select>`,input:`<input value={pi}>`,
};
let bad=0,n=0;
for(const k in uses)for(const dev of [true,false])for(const hydratable of [true,false])for(const inner of ['pane as x, i','pane as x, i (x)','[1,2] as x, i','K as x, i'])for(const outer of ['panes as pane, pi','panes as pane, pi (pane)'])for(const wrap of [u=>u,u=>`<div>${u}</div>`]){
n++;const src=`<script>import C from 'c';import {act,tr,f} from 'x';const K=[1];const cs=[C];let refs=[];export let panes=[[1,2],[3]];</script>{#each ${outer}}{#each ${inner}}${wrap(uses[k])}{/each}{/each}`;
let r;try{r=s.compile(src,{dev,hydratable}).js.code;acorn.parse(r,{sourceType:'module',ecmaVersion:2019});if(/\bif \(\)|\(\) &&/.test(r))throw Error('emptycond')}catch(x){bad++;console.log(k,'|',dev,hydratable,inner,'|',outer,'|',x.message,'|',(r||'').split('\n').filter(l=>/if \(\)|\(\) &&|&& \(\)|\|\| \(\)/.test(l)).map(l=>l.trim()).join(' ; '))}}
console.log(bad,'/',n);
E
node /tmp/p.js > /tmp/before.txt; tail -1 /tmp/before.txt; cut -d'|' -f1 /tmp/before.txt | sort | uniq -c; grep -v '^debug\|^compslotdbg\|^each' /tmp/before.txt | head -40; diff <(ls -la compiler.js) /dev/null; cat mocha.opts
~~~

#### 9. bash

~~~
sed -n 165,215p src/compiler/compile/render_dom/wrappers/AwaitBlock.ts; cat test/runtime/index.js | sed -n 1,140p; for d in each-blocks-nested each-block-keyed-index-in-event-handler; do cat test/runtime/samples/$d/*; done
~~~

**Result 8**

~~~
exit code 0, 6.7s
136 / 2880
      1 136 / 2880
     16 compslotdbg
     16 debug
     16 debug2idx
     16 debugMulti
     32 eachelse
     32 ifcall
      4 spread
      4 spread2
spread | false false pane as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread | false false pane as x, i (x) | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread | false false [1,2] as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread | false false K as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread2 | false false pane as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread2 | false false pane as x, i (x) | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread2 | false false [1,2] as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
spread2 | false false K as x, i | panes as pane, pi | Cannot read properties of null (reading 'toLowerCase') |
ifcall | true true pane as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true true pane as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true true pane as x, i (x) | panes as pane, pi | Unexpected token (135:27) |
ifcall | true true pane as x, i (x) | panes as pane, pi | Unexpected token (135:27) |
ifcall | true true [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true true [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true true K as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true true K as x, i | panes as pane, pi (pane) | Unexpected token (137:29) |
ifcall | true false pane as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | true false pane as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | true false pane as x, i (x) | panes as pane, pi | Unexpected token (117:27) |
ifcall | true false pane as x, i (x) | panes as pane, pi | Unexpected token (117:27) |
ifcall | true false [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | true false [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | true false K as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | true false K as x, i | panes as pane, pi (pane) | Unexpected token (119:29) |
ifcall | false true pane as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false true pane as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false true pane as x, i (x) | panes as pane, pi | Unexpected token (121:27) |
ifcall | false true pane as x, i (x) | panes as pane, pi | Unexpected token (121:27) |
ifcall | false true [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false true [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false true K as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false true K as x, i | panes as pane, pi (pane) | Unexpected token (123:29) |
ifcall | false false pane as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
ifcall | false false pane as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
ifcall | false false pane as x, i (x) | panes as pane, pi | Unexpected token (108:27) |
ifcall | false false pane as x, i (x) | panes as pane, pi | Unexpected token (108:27) |
ifcall | false false [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
ifcall | false false [1,2] as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
ifcall | false false K as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
ifcall | false false K as x, i | panes as pane, pi (pane) | Unexpected token (110:29) |
1d0
< -rw-r--r-- 1 root root 394840 Aug 28  2025 compiler.js
test/test.js
~~~

**Result 9**

~~~
exit code 0, 0.1s
			block.builders.claim.add_block(deindent`
				${info}.block.l(${parent_nodes});
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		const has_transitions = this.pending.block.has_intro_method || this.pending.block.has_outro_method;

		block.builders.mount.add_block(deindent`
			${info}.block.m(${initial_mount_node}, ${info}.anchor = ${anchor_node});
			${info}.mount = () => ${update_mount_node};
			${info}.anchor = ${anchor};
		`);

		if (has_transitions) {
			block.builders.intro.add_line(`@transition_in(${info}.block);`);
		}

		const conditions = [];
		const dependencies = this.node.expression.dynamic_dependencies();

		if (dependencies.length > 0) {
			conditions.push(
				`(${dependencies.map(dep => `'${dep}' in changed`).join(' || ')})`
			);

			conditions.push(
				`${promise} !== (${promise} = ${snippet})`,
				`@handle_promise(${promise}, ${info})`
			);

			block.builders.update.add_line(
				`${info}.ctx = ctx;`
			);

			if (this.pending.block.has_update_method) {
				block.builders.update.add_block(deindent`
					if (${conditions.join(' && ')}) {
						// nothing
					} else {
						${info}.block.p(changed, @assign(@assign({}, ctx), ${info}.resolved));
					}
				`);
			} else {
				block.builders.update.add_block(deindent`
					${conditions.join(' && ')}
				`);
			}
		} else {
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
	props: {
		columns: [ 'a', 'b', 'c' ],
		rows: [ 1, 2, 3 ]
	},

	html: `<div>a, 1</div><div>a, 2</div><div>a, 3</div><!----><div>b, 1</div><div>b, 2</div><div>b, 3</div><!----><div>c, 1</div><div>c, 2</div><div>c, 3</div><!----><!---->`,

	test({ assert, component, target }) {
		// TODO
	}
};
<script>
	export let columns;
	export let rows;
</script>

{#each columns as x}
	{#each rows as y}
		<div>{x}, {y}</div>
	{/each}
{/each}
export default {
	html: `
		<button>remove</button>
		<button>remove</button>
		<button>remove</button>
	`,

	async test({ assert, target, window }) {
		const click = new window.MouseEvent('click');

		await target.querySelectorAll('button')[1].dispatchEvent(click);
		await target.querySelectorAll('button')[1].dispatchEvent(click);

		assert.htmlEqual(target.innerHTML, `
			<button>remove</button>
		`);
	}
};
<script>
	let list = ["a", "b", "c"];

	const remove = index => {
		list.splice(index, 1);
		list = list;
	};
</script>

{#each list as value, index (value)}
	{#if value}
		<button on:click="{e => remove(index)}">
			remove
		</button>
	{/if}
{/each}
~~~

**Solver note**

~~~
`{#if f(index)}` also yields an empty condition in production builds, not just `{@debug}`, which supports the reporter's view that debug isn't the cause. I'm checking the `if`, `eachelse` and `spread` failures next.


~~~

#### 10. bash

~~~
sed -n 1,110p src/compiler/compile/render_dom/wrappers/IfBlock.ts; echo -------; sed -n 200,540p src/compiler/compile/render_dom/wrappers/IfBlock.ts; grep '^each' /tmp/before.txt | head -5; git log --oneline -8 -- src/compiler/compile/render_dom/wrappers/IfBlock.ts
~~~

**Result 10**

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
import deindent from '../../utils/deindent';
import { walk } from 'estree-walker';

function is_else_if(node: ElseBlock) {
	return (
		node && node.children.length === 1 && node.children[0].type === 'IfBlock'
	);
}

class IfBlockBranch extends Wrapper {
	block: Block;
	fragment: FragmentWrapper;
	dependencies?: string[];
	condition?: string;
	snippet?: string;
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
				this.condition = block.get_unique_name(`show_if`);
				this.snippet = expression.render(block);
			} else {
				this.condition = expression.render(block);
			}
		}

		this.block = block.child({
			comment: create_debugging_comment(node, parent.renderer.component),
			name: parent.renderer.component.get_unique_name(
				is_else ? `create_else_block` : `create_if_block`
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

	var = 'if_block';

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
-------

				block.builders.outro.add_line(`@transition_out(${name});`);
			} else {
				this.render_compound(block, parent_node, parent_nodes, dynamic, vars, detaching);
			}
		} else {
			this.render_simple(block, parent_node, parent_nodes, dynamic, vars, detaching);

			if (has_outros) {
				block.builders.outro.add_line(`@transition_out(${name});`);
			}
		}

		block.builders.create.add_line(`${if_name}${name}.c();`);

		if (parent_nodes && this.renderer.options.hydratable) {
			block.builders.claim.add_line(
				`${if_name}${name}.l(${parent_nodes});`
			);
		}

		if (has_intros || has_outros) {
			block.builders.intro.add_line(`@transition_in(${name});`);
		}

		if (needs_anchor) {
			block.add_element(
				anchor,
				`@empty()`,
				parent_nodes && `@empty()`,
				parent_node
			);
		}

		this.branches.forEach(branch => {
			branch.fragment.render(branch.block, null, 'nodes');
		});
	}

	render_compound(
		block: Block,
		parent_node: string,
		_parent_nodes: string,
		dynamic,
		{ name, anchor, has_else, if_name, has_transitions },
		detaching
	) {
		const select_block_type = this.renderer.component.get_unique_name(`select_block_type`);
		const current_block_type = block.get_unique_name(`current_block_type`);
		const current_block_type_and = has_else ? '' : `${current_block_type} && `;

		/* eslint-disable @typescript-eslint/indent,indent */
		if (this.needs_update) {
			block.builders.init.add_block(deindent`
				function ${select_block_type}(changed, ctx) {
					${this.branches.map(({ dependencies, condition, snippet, block }) => condition
					? deindent`
					${snippet && (
						dependencies.length > 0
							? `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`
							: `if (${condition} == null) ${condition} = !!(${snippet})`
					)}
					if (${condition}) return ${block.name};`
					: `return ${block.name};`)}
				}
			`);
		} else {
			block.builders.init.add_block(deindent`
				function ${select_block_type}(changed, ctx) {
					${this.branches.map(({ condition, snippet, block }) => condition
					? `if (${snippet || condition}) return ${block.name};`
					: `return ${block.name};`)}
				}
			`);
		}
		/* eslint-enable @typescript-eslint/indent,indent */

		block.builders.init.add_block(deindent`
			var ${current_block_type} = ${select_block_type}(null, ctx);
			var ${name} = ${current_block_type_and}${current_block_type}(ctx);
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';
		block.builders.mount.add_line(
			`${if_name}${name}.m(${initial_mount_node}, ${anchor_node});`
		);

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const change_block = deindent`
				${if_name}${name}.d(1);
				${name} = ${current_block_type_and}${current_block_type}(ctx);
				if (${name}) {
					${name}.c();
					${has_transitions && `@transition_in(${name}, 1);`}
					${name}.m(${update_mount_node}, ${anchor});
				}
			`;

			if (dynamic) {
				block.builders.update.add_block(deindent`
					if (${current_block_type} === (${current_block_type} = ${select_block_type}(changed, ctx)) && ${name}) {
						${name}.p(changed, ctx);
					} else {
						${change_block}
					}
				`);
			} else {
				block.builders.update.add_block(deindent`
					if (${current_block_type} !== (${current_block_type} = ${select_block_type}(changed, ctx))) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			block.builders.update.add_line(`${name}.p(changed, ctx);`);
		}

		block.builders.destroy.add_line(`${if_name}${name}.d(${detaching});`);
	}

	// if any of the siblings have outros, we need to keep references to the blocks
	// (TODO does this only apply to bidi transitions?)
	render_compound_with_outros(
		block: Block,
		parent_node: string,
		_parent_nodes: string,
		dynamic,
		{ name, anchor, has_else, has_transitions },
		detaching
	) {
		const select_block_type = this.renderer.component.get_unique_name(`select_block_type`);
		const current_block_type_index = block.get_unique_name(`current_block_type_index`);
		const previous_block_index = block.get_unique_name(`previous_block_index`);
		const if_block_creators = block.get_unique_name(`if_block_creators`);
		const if_blocks = block.get_unique_name(`if_blocks`);

		const if_current_block_type_index = has_else
			? ''
			: `if (~${current_block_type_index}) `;

		block.add_variable(current_block_type_index);
		block.add_variable(name);

		/* eslint-disable @typescript-eslint/indent,indent */
		block.builders.init.add_block(deindent`
			var ${if_block_creators} = [
				${this.branches.map(branch => branch.block.name).join(',\n')}
			];

			var ${if_blocks} = [];

			${this.needs_update
				? deindent`
					function ${select_block_type}(changed, ctx) {
						${this.branches.map(({ dependencies, condition, snippet }, i) => condition
						? deindent`
						${snippet && `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`}
						if (${condition}) return ${String(i)};`
						: `return ${i};`)}
						${!has_else && `return -1;`}
					}
				`
				: deindent`
					function ${select_block_type}(changed, ctx) {
						${this.branches.map(({ condition, snippet }, i) => condition
						? `if (${snippet || condition}) return ${String(i)};`
						: `return ${i};`)}
						${!has_else && `return -1;`}
					}
				`}
		`);
		/* eslint-enable @typescript-eslint/indent,indent */

		if (has_else) {
			block.builders.init.add_block(deindent`
				${current_block_type_index} = ${select_block_type}(null, ctx);
				${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](ctx);
			`);
		} else {
			block.builders.init.add_block(deindent`
				if (~(${current_block_type_index} = ${select_block_type}(null, ctx))) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](ctx);
				}
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		block.builders.mount.add_line(
			`${if_current_block_type_index}${if_blocks}[${current_block_type_index}].m(${initial_mount_node}, ${anchor_node});`
		);

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const destroy_old_block = deindent`
				@group_outros();
				@transition_out(${if_blocks}[${previous_block_index}], 1, 1, () => {
					${if_blocks}[${previous_block_index}] = null;
				});
				@check_outros();
			`;

			const create_new_block = deindent`
				${name} = ${if_blocks}[${current_block_type_index}];
				if (!${name}) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](ctx);
					${name}.c();
				}
				${has_transitions && `@transition_in(${name}, 1);`}
				${name}.m(${update_mount_node}, ${anchor});
			`;

			const change_block = has_else
				? deindent`
					${destroy_old_block}

					${create_new_block}
				`
				: deindent`
					if (${name}) {
						${destroy_old_block}
					}

					if (~${current_block_type_index}) {
						${create_new_block}
					} else {
						${name} = null;
					}
				`;

			if (dynamic) {
				block.builders.update.add_block(deindent`
					var ${previous_block_index} = ${current_block_type_index};
					${current_block_type_index} = ${select_block_type}(changed, ctx);
					if (${current_block_type_index} === ${previous_block_index}) {
						${if_current_block_type_index}${if_blocks}[${current_block_type_index}].p(changed, ctx);
					} else {
						${change_block}
					}
				`);
			} else {
				block.builders.update.add_block(deindent`
					var ${previous_block_index} = ${current_block_type_index};
					${current_block_type_index} = ${select_block_type}(changed, ctx);
					if (${current_block_type_index} !== ${previous_block_index}) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			block.builders.update.add_line(`${name}.p(changed, ctx);`);
		}

		block.builders.destroy.add_line(deindent`
			${if_current_block_type_index}${if_blocks}[${current_block_type_index}].d(${detaching});
		`);
	}

	render_simple(
		block: Block,
		parent_node: string,
		_parent_nodes: string,
		dynamic,
		{ name, anchor, if_name, has_transitions },
		detaching
	) {
		const branch = this.branches[0];

		if (branch.snippet) block.add_variable(branch.condition, branch.snippet);

		block.builders.init.add_block(deindent`
			var ${name} = (${branch.condition}) && ${branch.block.name}(ctx);
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		block.builders.mount.add_line(
			`if (${name}) ${name}.m(${initial_mount_node}, ${anchor_node});`
		);

		if (branch.dependencies.length > 0) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const enter = dynamic
				? deindent`
					if (${name}) {
						${name}.p(changed, ctx);
						${has_transitions && `@transition_in(${name}, 1);`}
					} else {
						${name} = ${branch.block.name}(ctx);
						${name}.c();
						${has_transitions && `@transition_in(${name}, 1);`}
						${name}.m(${update_mount_node}, ${anchor});
					}
				`
				: deindent`
					if (!${name}) {
						${name} = ${branch.block.name}(ctx);
						${name}.c();
						${has_transitions && `@transition_in(${name}, 1);`}
						${name}.m(${update_mount_node}, ${anchor});
					} ${has_transitions && `else @transition_in(${name}, 1);`}
				`;

			if (branch.snippet) {
				block.builders.update.add_block(`if (${branch.dependencies.map(n => `changed.${n}`).join(' || ')}) ${branch.condition} = ${branch.snippet}`);
			}

			// no `p()` here — we don't want to update outroing nodes,
			// as that will typically result in glitching
			if (branch.block.has_outro_method) {
				block.builders.update.add_block(deindent`
					if (${branch.condition}) {
						${enter}
					} else if (${name}) {
						@group_outros();
						@transition_out(${name}, 1, 1, () => {
							${name} = null;
						});
						@check_outros();
					}
				`);
			} else {
				block.builders.update.add_block(deindent`
					if (${branch.condition}) {
						${enter}
					} else if (${name}) {
						${name}.d(1);
						${name} = null;
					}
				`);
			}
		} else if (dynamic) {
			block.builders.update.add_block(
				`if (${branch.condition}) ${name}.p(changed, ctx);`
eachelse | true true pane as x, i | panes as pane, pi | Unexpected token (65:7) | if () { ; if () {
eachelse | true true pane as x, i | panes as pane, pi | Unexpected token (69:7) | if () { ; if () {
eachelse | true true pane as x, i | panes as pane, pi (pane) | Unexpected token (124:7) | if () {
eachelse | true true pane as x, i | panes as pane, pi (pane) | Unexpected token (128:7) | if () {
eachelse | true true pane as x, i (x) | panes as pane, pi | Unexpected token (67:7) | if () { ; if () {
a821aa7a merge sveltejs/master -> devtools
1ef95759 fix
f6eba05f extend fix to blocks with outros
9c9f37c0 fix code generation for if-else with static conditions - fixes #3505
c5e117a6 make things marginally more self-explanatory
6665a52b update simple if-blocks with complex but static conditions
334323fb dont generate code for non-updating if block - fixes #3447
04d762d2 Fixed complex {#if} behaviour

~~~

#### 11. bash

~~~
cat > /tmp/q.js <<'E'
const s=require('/testbed/compiler.js');
const T=(n,src,o)=>{console.log('=====',n);try{console.log(s.compile(src,o||{}).js.code.split('\n').filter(l=>/if \(|\(\)|show_if|each_block_else/.test(l)).join('\n'))}catch(e){console.log(e.stack.split('\n').slice(0,6).join('\n'))}};
const H=`<script>import C from 'c';import {f} from 'x';export let panes;const K=[1];</script>`;
T('spread',H+`{#each panes as pane, pi}<div><p {...{a:pi}}/></div>{/each}`);
T('spread-top',H+`<div><p {...{a:panes}}/></div>`);
T('ifcall',H+`{#each panes as pane, pi}{#if f(pi)}<p/>{:else if f(1)}b{/if}{/each}`);
T('ifcall simple',H+`{#each panes as pane, pi}{#if f(pi)}<p/>{/if}{/each}`);
T('if top hoisted',H+`{#if f(1)}<p/>{:else if f(2)}<C/>{/if}`);
T('if top outros',H+`{#if f(K)}<C/>{:else}b{/if}`);
T('mixed',H+`{#each panes as pane, pi}{#if f(pi)}<p/>{:else if f(pane)}<C/>{/if}{/each}`);
T('mixed2',H+`{#each panes as pane, pi}{#if f(pi)}<p>{pane}</p>{:else if f(pane)}<b/>{:else if pi}x{:else}y{/if}{/each}`);
T('eachelse',`<script>export let panes;</script>{#each panes as p,pi}{#each p as q, j}{q}{:else}{pi}{/each}{/each}`);
E
node /tmp/q.js
~~~

**Result 11**

~~~
exit code 0, 0.6s
===== spread
TypeError: Cannot read properties of null (reading 'toLowerCase')
    at fix_attribute_casing (/testbed/compiler.js:5964:14)
    at /testbed/compiler.js:7350:17
    at Array.forEach (<anonymous>)
    at to_html (/testbed/compiler.js:7349:26)
    at Array.map (<anonymous>)
===== spread-top
		c() {
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== ifcall
		c() {
			if (detaching) {
		c() {
			if (detaching) {
	var show_if, show_if_1, if_block_anchor;
		if (f(ctx.pi)) return create_if_block;
		if (f(1)) return create_if_block_1;
		c() {
			if (if_block) if_block.c();
			if_block_anchor = empty();
			if (if_block) if_block.m(target, anchor);
			if (if_block) if_block.d(detaching);
			if (detaching) {
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (changed.f || changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== ifcall simple
		c() {
			if (detaching) {
	var show_if = f(ctx.pi), if_block_anchor;
	var if_block = (show_if) && create_if_block(ctx);
		c() {
			if (if_block) if_block.c();
			if_block_anchor = empty();
			if (if_block) if_block.m(target, anchor);
			if (if_block) if_block.d(detaching);
			if (detaching) {
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (changed.f || changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== if top hoisted
		c() {
			c.$$.fragment.c();
			if (current) return;
		c() {
			if (detaching) {
	var show_if, show_if_1, current_block_type_index, if_block, if_block_anchor, current;
		if (f(1)) return 0;
		if (f(2)) return 1;
	if (~(current_block_type_index = select_block_type(null, ctx))) {
		c() {
			if (if_block) if_block.c();
			if_block_anchor = empty();
			if (~current_block_type_index) if_blocks[current_block_type_index].m(target, anchor);
			if (current) return;
			if (~current_block_type_index) if_blocks[current_block_type_index].d(detaching);
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== if top outros
		c() {
			if (detaching) {
		c() {
			c.$$.fragment.c();
			if (current) return;
	var show_if, current_block_type_index, if_block, if_block_anchor, current;
		if (f(ctx.K)) return 0;
		c() {
			if_block.c();
			if_block_anchor = empty();
			if (current) return;
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== mixed
		c() {
			c.$$.fragment.c();
			if (current) return;
		c() {
			if (detaching) {
	var show_if, show_if_1, current_block_type_index, if_block, if_block_anchor, current;
		if ((show_if == null) || ) show_if = !!(f(ctx.pi))
		if (show_if) return 0;
		if ((show_if_1 == null) || changed.panes) show_if_1 = !!(f(ctx.pane))
		if (show_if_1) return 1;
	if (~(current_block_type_index = select_block_type(null, ctx))) {
		c() {
			if (if_block) if_block.c();
			if_block_anchor = empty();
			if (~current_block_type_index) if_blocks[current_block_type_index].m(target, anchor);
			if (current_block_type_index !== previous_block_index) {
				if (if_block) {
					group_outros();
					transition_out(if_blocks[previous_block_index], 1, 1, () => {
					check_outros();
				if (~current_block_type_index) {
					if (!if_block) {
						if_block.c();
			if (current) return;
			if (~current_block_type_index) if_blocks[current_block_type_index].d(detaching);
			if (detaching) {
	const out = i => transition_out(each_blocks[i], 1, 1, () => {
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (changed.f || changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
				group_outros();
				check_outros();
			if (current) return;
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== mixed2
		c() {
			if (detaching) {
		c() {
			if (detaching) {
		c() {
			if (detaching) {
		c() {
			if ((changed.panes) && t_value !== (t_value = ctx.pane + "")) {
			if (detaching) {
	var show_if, show_if_1, if_block_anchor;
		if (show_if == null) show_if = !!(f(ctx.pi))
		if (show_if) return create_if_block;
		if ((show_if_1 == null) || changed.panes) show_if_1 = !!(f(ctx.pane))
		if (show_if_1) return create_if_block_1;
		if (ctx.pi) return create_if_block_2;
		c() {
			if_block.c();
			if_block_anchor = empty();
			if (current_block_type === (current_block_type = select_block_type(changed, ctx)) && if_block) {
				if (if_block) {
					if_block.c();
			if (detaching) {
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (changed.f || changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();
===== eachelse
		c() {
			if (detaching) {
		c() {
			if ((changed.panes) && t_value !== (t_value = ctx.q + "")) {
			if (detaching) {
	if (!each_value_1.length) {
		each_1_else.c();
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (each_1_else) {
			if (changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
			if (!each_value_1.length && each_1_else) {
			} else if (!each_value_1.length) {
				each_1_else.c();
			} else if (each_1_else) {
			if (detaching) {
			if (each_1_else) each_1_else.d(detaching);
		c() {
				each_blocks[i].c();
			each_1_anchor = empty();
			if (changed.panes) {
					if (each_blocks[i]) {
						each_blocks[i].c();
			if (detaching) {
		if ('panes' in $$props) $$invalidate('panes', panes = $$props.panes);
		super();

~~~

**Solver note**

~~~
Two sites share the same root cause, a dependency list joining to an empty condition: DebugTag and IfBlock.render_compound_with_outros. I'm confirming that the spread crash is separate, then writing the tests.


~~~

#### 12. create

~~~
{
 "path": "test/js/samples/debug-no-dependencies/_config.js",
 "content": "export default {\n\toptions: {\n\t\tdev: true\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created test/js/samples/debug-no-dependencies/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/js/samples/debug-no-dependencies/input.svelte",
 "content": "<script>\n\tconst things = [1, 2, 3];\n</script>\n\n{#each things as thing, index}\n\t{@debug index}\n\t{thing}\n{/each}\n"
}
~~~

**Result 13**

~~~
Created test/js/samples/debug-no-dependencies/input.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/debug-each-block-nested-index/main.svelte",
 "content": "<script>\n\texport let panes;\n</script>\n\n{#each panes as pane, paneIndex}\n\t{@debug paneIndex}\n\t{#each pane as item, itemIndex}\n\t\t{@debug paneIndex, itemIndex}\n\t\t{@debug item}\n\t\t<p>{paneIndex}.{itemIndex}: {item}</p>\n\t{/each}\n{/each}\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/debug-each-block-nested-index/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/debug-each-block-nested-index/_config.js",
 "content": "const { log } = console;\nlet logs;\n\nexport default {\n\tcompileOptions: {\n\t\tdev: true\n\t},\n\n\tprops: {\n\t\tpanes: [['a', 'b'], ['c']]\n\t},\n\n\thtml: `\n\t\t<p>0.0: a</p>\n\t\t<p>0.1: b</p>\n\t\t<p>1.0: c</p>\n\t`,\n\n\tbefore_test() {\n\t\tlogs = [];\n\t\tconsole.log = value => {\n\t\t\tlogs.push(value);\n\t\t};\n\t},\n\n\tafter_test() {\n\t\tconsole.log = log;\n\t},\n\n\ttest({ assert, component, target }) {\n\t\t// SSR/hydration may create blocks differently, so only compare the set of messages\n\t\tassert.ok(logs.some(l => l.paneIndex === 1 && !('itemIndex' in l)));\n\t\tassert.ok(logs.some(l => l.paneIndex === 0 && l.itemIndex === 1));\n\n\t\tlogs = [];\n\t\tcomponent.panes = [['a', 'b'], ['d']];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>0.0: a</p>\n\t\t\t<p>0.1: b</p>\n\t\t\t<p>1.0: d</p>\n\t\t`);\n\n\t\t// the indexes can't change, but the items can\n\t\tassert.deepEqual(logs, [{ item: 'a' }, { item: 'b' }, { item: 'd' }]);\n\t}\n};\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/debug-each-block-nested-index/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/each-block-nested-index-if-else-outro/Item.svelte",
 "content": "<script>\n\texport let label;\n</script>\n\n<b>{label}</b>\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/each-block-nested-index-if-else-outro/Item.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. create

~~~
{
 "path": "test/runtime/samples/each-block-nested-index-if-else-outro/main.svelte",
 "content": "<script context=\"module\">\n\tconst is_first = i => i === 0;\n\tconst is_long = str => str.length > 1;\n</script>\n\n<script>\n\timport Item from './Item.svelte';\n\n\texport let panes;\n</script>\n\n{#each panes as pane, paneIndex}\n\t{#each pane as item}\n\t\t{#if is_first(paneIndex)}\n\t\t\t<Item label=\"first {item}\"/>\n\t\t{:else if is_long(item)}\n\t\t\t<Item label=\"long {item}\"/>\n\t\t{:else}\n\t\t\t<p>{paneIndex}: {item}</p>\n\t\t{/if}\n\t{/each}\n{/each}\n"
}
~~~

**Result 17**

~~~
Created test/runtime/samples/each-block-nested-index-if-else-outro/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 18. create

~~~
{
 "path": "test/runtime/samples/each-block-nested-index-if-else-outro/_config.js",
 "content": "export default {\n\tprops: {\n\t\tpanes: [['a', 'b'], ['c', 'dd']]\n\t},\n\n\thtml: `\n\t\t<b>first a</b>\n\t\t<b>first b</b>\n\t\t<p>1: c</p>\n\t\t<b>long dd</b>\n\t`,\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.panes = [['a', 'x'], ['cc', 'dd']];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<b>first a</b>\n\t\t\t<b>first x</b>\n\t\t\t<b>long cc</b>\n\t\t\t<b>long dd</b>\n\t\t`);\n\t}\n};\n"
}
~~~

**Result 18**

~~~
Created test/runtime/samples/each-block-nested-index-if-else-outro/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. bash

~~~
grep -n "after_test\|before_test" -r test/*/index.js; grep -rn "dev: true" test/runtime/samples -l | head -3
cat > /tmp/r.js <<'E'
const s=require('/testbed/compiler.js');for(const x of ['<div><p {...{a:1}}/></div>','<script>const o={a:1}</script><div><p {...o}/></div>'])try{s.compile(x);console.log('ok')}catch(e){console.log(e.message)}
E
node /tmp/r.js
npx mocha --opts mocha.opts -g "debug|nested-index" 2>&1 | tail -80 | cut -c1-200; git status --short
~~~

**Result 19**

~~~
exit code 0, 3.8s
test/runtime/index.js:123:					if (config.before_test) config.before_test();
test/runtime/index.js:207:					if (config.after_test) config.after_test();
test/server-side-rendering/index.js:113:				if (config.before_test) config.before_test();
test/server-side-rendering/index.js:126:				if (config.after_test) config.after_test();
test/runtime/samples/nested-transition-detach-each/_config.js
test/runtime/samples/dev-warning-missing-data-excludes-event/_config.js
test/runtime/samples/dev-warning-missing-data-each/_config.js
Cannot read properties of null (reading 'toLowerCase')
ok
  434:     set panes(panes) {
  435:         this.$set({ panes });
  436:         flush$();
  437:     }
  438: }
  439:
  440: export default Main$;
<< main.svelte
    4) each-block-nested-index-if-else-outro
    5) each-block-nested-index-if-else-outro (with hydration)

  ssr
    ✓ debug-each-block-nested-index
    ✓ each-block-nested-index-if-else-outro

  validate
    ✓ debug-invalid-args


  8 passing (401ms)
  5 failing

  1) js
       debug-no-dependencies:
     Error: ENOENT: no such file or directory, open '/testbed/test/js/samples/debug-no-dependencies/expected.js'
      at Object.openSync (node:fs:590:3)
      at Object.readFileSync (node:fs:458:35)
      at Context.<anonymous> (test/js/index.js:37:24)
      at processImmediate (node:internal/timers:466:21)

  2) runtime
       debug-each-block-nested-index :
     /testbed/test/runtime/samples/debug-each-block-nested-index/main.svelte:88
			if () {
			    ^

SyntaxError: Unexpected token ')'
      at compileFunction (<anonymous>)
      at Object.compileFunction (node:vm:360:18)
      at wrapSafe (node:internal/modules/cjs/loader:1126:15)
      at Module._compile (node:internal/modules/cjs/loader:1162:27)
      at Object.require.extensions..svelte (test/runtime/index.js:43:18)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.js:116:13

  3) runtime
       debug-each-block-nested-index (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime
       each-block-nested-index-if-else-outro :
     /testbed/test/runtime/samples/each-block-nested-index-if-else-outro/main.svelte:172
		if ((show_if$ == null) || ) show_if$ = !!(is_first(ctx.paneIndex))
		                          ^

SyntaxError: Unexpected token ')'
      at compileFunction (<anonymous>)
      at Object.compileFunction (node:vm:360:18)
      at wrapSafe (node:internal/modules/cjs/loader:1126:15)
      at Module._compile (node:internal/modules/cjs/loader:1162:27)
      at Object.require.extensions..svelte (test/runtime/index.js:43:18)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.js:116:13

  5) runtime
       each-block-nested-index-if-else-outro (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:65:11)
      at processImmediate (node:internal/timers:466:21)



 M package-lock.json
 M package.json
?? test/js/samples/debug-no-dependencies/
?? test/runtime/samples/debug-each-block-nested-index/
?? test/runtime/samples/each-block-nested-index-if-else-outro/

~~~

**Assistant**

~~~
The tests fail for the issue's reason: `if ()` and `|| )`. The `spread` crash also happens for `<div><p {...{a:1}}/></div>` with no loop, so it's unrelated and I'll leave it. Now the fix.
~~~

#### 20. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/DebugTag.ts",
 "old": "\t\t\tblock.builders.update.add_block(deindent`\n\t\t\t\tif (${condition}) {\n\t\t\t\t\tconst { ${ctx_identifiers} } = ctx;\n\t\t\t\t\t@_console.${log}({ ${logged_identifiers} });\n\t\t\t\t\tdebugger;\n\t\t\t\t}\n\t\t\t`);\n",
 "new": "\t\t\t// without dependencies (e.g. the index of an unkeyed each block),\n\t\t\t// the logged values can never change\n\t\t\tif (dependencies.size > 0) {\n\t\t\t\tblock.builders.update.add_block(deindent`\n\t\t\t\t\tif (${condition}) {\n\t\t\t\t\t\tconst { ${ctx_identifiers} } = ctx;\n\t\t\t\t\t\t@_console.${log}({ ${logged_identifiers} });\n\t\t\t\t\t\tdebugger;\n\t\t\t\t\t}\n\t\t\t\t`);\n\t\t\t}\n"
}
~~~

**Result 20**

~~~
Edited src/compiler/compile/render_dom/wrappers/DebugTag.ts (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/compiler/compile/render_dom/wrappers/IfBlock.ts",
 "old": "\t\t\t\t\t\t${snippet && `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`}\n",
 "new": "\t\t\t\t\t\t${snippet && (\n\t\t\t\t\t\t\tdependencies.length > 0\n\t\t\t\t\t\t\t\t? `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`\n\t\t\t\t\t\t\t\t: `if (${condition} == null) ${condition} = !!(${snippet})`\n\t\t\t\t\t\t)}\n"
}
~~~

**Result 21**

~~~
Edited src/compiler/compile/render_dom/wrappers/IfBlock.ts (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "CHANGELOG.md",
 "old": "* Use safer `HTMLElement` check before extending class ([#3608](https://github.com/sveltejs/svelte/issue/3608))\n",
 "new": "* Fix malformed code generated for `{@debug}` tags and compound `{#if}` blocks whose expressions have no dependencies, such as the index of an outer `{#each}`\n* Use safer `HTMLElement` check before extending class ([#3608](https://github.com/sveltejs/svelte/issue/3608))\n"
}
~~~

**Result 22**

~~~
Edited CHANGELOG.md (1 replacement(s)).
~~~

#### 23. create

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "content": "/* generated by Svelte vX.Y.Z */\nimport {\n\tSvelteComponentDev,\n\tdestroy_each,\n\tdetach_dev,\n\tdispatch_dev,\n\tempty,\n\tinit,\n\tinsert_dev,\n\tnoop,\n\tsafe_not_equal,\n\tspace,\n\ttext\n} from \"svelte/internal\";\n\nconst file = undefined;\n\nfunction get_each_context(ctx, list, i) {\n\tconst child_ctx = Object.create(ctx);\n\tchild_ctx.thing = list[i];\n\tchild_ctx.index = i;\n\treturn child_ctx;\n}\n\n// (5:0) {#each things as thing, index}\nfunction create_each_block(ctx) {\n\tvar t0, t1_value = ctx.thing + \"\", t1;\n\n\tconst block = {\n\t\tc: function create() {\n\t\t\t{\n\t\t\t\tconst { index } = ctx;\n\t\t\t\tconsole.log({ index });\n\t\t\t\tdebugger;\n\t\t\t}\n\n\t\t\tt0 = space();\n\t\t\tt1 = text(t1_value);\n\t\t},\n\n\t\tm: function mount(target, anchor) {\n\t\t\tinsert_dev(target, t0, anchor);\n\t\t\tinsert_dev(target, t1, anchor);\n\t\t},\n\n\t\tp: noop,\n\n\t\td: function destroy(detaching) {\n\t\t\tif (detaching) {\n\t\t\t\tdetach_dev(t0);\n\t\t\t\tdetach_dev(t1);\n\t\t\t}\n\t\t}\n\t};\n\tdispatch_dev(\"SvelteRegisterBlock\", { block, id: create_each_block.name, type: \"each\", source: \"(5:0) {#each things as thing, index}\", ctx });\n\treturn block;\n}\n\nfunction create_fragment(ctx) {\n\tvar each_1_anchor;\n\n\tlet each_value = things;\n\n\tlet each_blocks = [];\n\n\tfor (let i = 0; i < each_value.length; i += 1) {\n\t\teach_blocks[i] = create_each_block(get_each_context(ctx, each_value, i));\n\t}\n\n\tconst block = {\n\t\tc: function create() {\n\t\t\tfor (let i = 0; i < each_blocks.length; i += 1) {\n\t\t\t\teach_blocks[i].c();\n\t\t\t}\n\n\t\t\teach_1_anchor = empty();\n\t\t},\n\n\t\tl: function claim(nodes) {\n\t\t\tthrow new Error(\"options.hydrate only works if the component was compiled with the `hydratable: true` option\");\n\t\t},\n\n\t\tm: function mount(target, anchor) {\n\t\t\tfor (let i = 0; i < each_blocks.length; i += 1) {\n\t\t\t\teach_blocks[i].m(target, anchor);\n\t\t\t}\n\n\t\t\tinsert_dev(target, each_1_anchor, anchor);\n\t\t},\n\n\t\tp: function update(changed, ctx) {\n\t\t\tif (changed.things) {\n\t\t\t\teach_value = things;\n\n\t\t\t\tlet i;\n\t\t\t\tfor (i = 0; i < each_value.length; i += 1) {\n\t\t\t\t\tconst child_ctx = get_each_context(ctx, each_value, i);\n\n\t\t\t\t\tif (each_blocks[i]) {\n\t\t\t\t\t\teach_blocks[i].p(changed, child_ctx);\n\t\t\t\t\t} else {\n\t\t\t\t\t\teach_blocks[i] = create_each_block(child_ctx);\n\t\t\t\t\t\teach_blocks[i].c();\n\t\t\t\t\t\teach_blocks[i].m(each_1_anchor.parentNode, each_1_anchor);\n\t\t\t\t\t}\n\t\t\t\t}\n\n\t\t\t\tfor (; i < each_blocks.length; i += 1) {\n\t\t\t\t\teach_blocks[i].d(1);\n\t\t\t\t}\n\t\t\t\teach_blocks.length = each_value.length;\n\t\t\t}\n\t\t},\n\n\t\ti: noop,\n\t\to: noop,\n\n\t\td: function destroy(detaching) {\n\t\t\tdestroy_each(each_blocks, detaching);\n\n\t\t\tif (detaching) {\n\t\t\t\tdetach_dev(each_1_anchor);\n\t\t\t}\n\t\t}\n\t};\n\tdispatch_dev(\"SvelteRegisterBlock\", { block, id: create_fragment.name, type: \"component\", source: \"\", ctx });\n\treturn block;\n}\n\nconst things = [1, 2, 3];\n\nclass Component extends SvelteComponentDev {\n\tconstructor(options) {\n\t\tsuper(options);\n\t\tinit(this, options, null, create_fragment, safe_not_equal, []);\n\t\tdispatch_dev(\"SvelteRegisterComponent\", { component: this, tagName: \"Component\", options, id: create_fragment.name });\n\t}\n}\n\nexport default Component;\n"
}
~~~

**Result 23**

~~~
Created test/js/samples/debug-no-dependencies/expected.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 24. bash

~~~
{
 "command": "npm run build 2>&1 | tail -15; node /tmp/p.js > /tmp/after.txt; tail -1 /tmp/after.txt; cut -d'|' -f1 /tmp/after.txt | sort | uniq -c; npx mocha --opts mocha.opts > /tmp/full.txt 2>&1; grep -n \"passing\\|failing\\|pending\" /tmp/full.txt; sed -n '/ failing/,$p' /tmp/full.txt | cut -c1-200 | head -90; git status --short; git diff",
 "timeout_s": 600
}
~~~

**Result 24**

~~~
exit code 0, 32.4s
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
created compiler.js in 1.2s

> svelte@3.12.1 tsd
> tsc -p src/compiler --emitDeclarationOnly && tsc -p src/runtime --emitDeclarationOnly

56 / 2880
      1 56 / 2880
     16 debug
     16 debug2idx
     16 debugMulti
      4 spread
      4 spread2
2537:  2421 passing (10s)
2538:  39 pending
2539:  4 failing
  4 failing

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
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild_ctx.thing = list[i];\n' +
  '\t... == '/* generated by Svelte vX.Y.Z */\n' +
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
  '\ttext\n' +
  '} from "svelte/internal";\n' +
  '\n' +
  'const file = undefined;\n' +
  '\n' +
  'function get_each_context(ctx, list, i) {\n' +
  '\tconst child_ctx = Object.create(ctx);\n' +
  '\tchild_ctx.thing = list[i];\n' +
  '\t...
      + expected - actual


       function create_fragment(ctx) {
        var each_1_anchor;

      -	let each_value = ctx.things;
      +	let each_value = things;

        let each_blocks = [];

        for (let i = 0; i < each_value.length; i += 1) {
--
            },

            p: function update(changed, ctx) {
                if (changed.things) {
      -				each_value = ctx.things;
      +				each_value = things;

                    let i;
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/DebugTag.ts
 M src/compiler/compile/render_dom/wrappers/IfBlock.ts
?? test/js/samples/debug-no-dependencies/
?? test/runtime/samples/debug-each-block-nested-index/
?? test/runtime/samples/each-block-nested-index-if-else-outro/
diff --git a/CHANGELOG.md b/CHANGELOG.md
index 9b70b951..fad74e10 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -3,6 +3,7 @@
 ## Unreleased

 * Fix edge cases in matching selectors against elements ([#1710](https://github.com/sveltejs/svelte/issues/1710))
+* Fix malformed code generated for `{@debug}` tags and compound `{#if}` blocks whose expressions have no dependencies, such as the index of an outer `{#each}`
 * Use safer `HTMLElement` check before extending class ([#3608](https://github.com/sveltejs/svelte/issue/3608))
 * Add `location` as a known global ([#3619](https://github.com/sveltejs/svelte/pull/3619))
 * Fix tracking of dependencies of compound assignments in reactive statements ([#3634](https://github.com/sveltejs/svelte/issues/3634))
diff --git a/pa
...[173111 characters omitted]...
 "^2.0.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/get-caller-file": {
+      "version": "1.0.3",
+      "resolved": "https://registry.npmjs.org/get-caller-file/-/get-caller-file-1.0.3.tgz",
+      "integrity": "sha512-3t6rVToeoZfYSGd8YoLFR2DJkiQrIiUrGcjvFX2mDw3bn6k2OtwHN0TNCLbBO+w8qTvimhDkv+LSscbJY1vE6w==",
+      "dev": true
+    },
+    "node_modules/yargs-unparser/node_modules/require-main-filename": {
+      "version": "1.0.1",
+      "resolved": "https://registry.npmjs.org/require-main-filename/-/require-main-filename-1.0.1.tgz",
+      "integrity": "sha1-l/cXtp1IeE9fUmpsWqj/3aBVpNE=",
+      "dev": true
+    },
+    "node_modules/yargs-unparser/node_modules/string-width": {
+      "version": "2.1.1",
+      "resolved": "https://registry.npmjs.org/string-width/-/string-width-2.1.1.tgz",
+      "integrity": "sha512-nOqH59deCq9SRHlxq1Aw85Jnt4w6KvLKqWVik6oA9ZklXLNIOlqg4F2yrT1MVaTjAqvVwdfeZ7w7aCvJD7ugkw==",
+      "dev": true,
+      "dependencies": {
+        "is-fullwidth-code-point": "^2.0.0",
+        "strip-ansi": "^4.0.0"
+      },
+      "engines": {
+        "node": ">=4"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/strip-ansi": {
+      "version": "4.0.0",
+      "resolved": "https://registry.npmjs.org/strip-ansi/-/strip-ansi-4.0.0.tgz",
+      "integrity": "sha1-qEeQIusaw2iocTibY1JixQXuNo8=",
+      "dev": true,
+      "dependencies": {
+        "ansi-regex": "^3.0.0"
+      },
+      "engines": {
+        "node": ">=4"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/wrap-ansi": {
+      "version": "2.1.0",
+      "resolved": "https://registry.npmjs.org/wrap-ansi/-/wrap-ansi-2.1.0.tgz",
+      "integrity": "sha1-2Pw9KE3QV5T+hJc8rs3Rz4JP3YU=",
+      "dev": true,
+      "dependencies": {
+        "string-width": "^1.0.1",
+        "strip-ansi": "^3.0.1"
+      },
+      "engines": {
+        "node": ">=0.10.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/wrap-ansi/node_modules/ansi-regex": {
+      "version": "2.1.1",
+      "resolved": "https://registry.npmjs.org/ansi-regex/-/ansi-regex-2.1.1.tgz",
+      "integrity": "sha1-w7M6te42DYbg5ijwRorn7yfWVN8=",
+      "dev": true,
+      "engines": {
+        "node": ">=0.10.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/wrap-ansi/node_modules/is-fullwidth-code-point": {
+      "version": "1.0.0",
+      "resolved": "https://registry.npmjs.org/is-fullwidth-code-point/-/is-fullwidth-code-point-1.0.0.tgz",
+      "integrity": "sha1-754xOG8DGn8NZDr4L95QxFfvAMs=",
+      "dev": true,
+      "dependencies": {
+        "number-is-nan": "^1.0.0"
+      },
+      "engines": {
+        "node": ">=0.10.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/wrap-ansi/node_modules/string-width": {
+      "version": "1.0.2",
+      "resolved": "https://registry.npmjs.org/string-width/-/string-width-1.0.2.tgz",
+      "integrity": "sha1-EYvfW4zcUaKn5w0hHgfisLmxB9M=",
+      "dev": true,
+      "dependencies": {
+        "code-point-at": "^1.0.0",
+        "is-fullwidth-code-point": "^1.0.0",
+        "strip-ansi": "^3.0.0"
+      },
+      "engines": {
+        "node": ">=0.10.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/wrap-ansi/node_modules/strip-ansi": {
+      "version": "3.0.1",
+      "resolved": "https://registry.npmjs.org/strip-ansi/-/strip-ansi-3.0.1.tgz",
+      "integrity": "sha1-ajhfuIU9lS1f8F0Oiq+UJ43GPc8=",
+      "dev": true,
+      "dependencies": {
+        "ansi-regex": "^2.0.0"
+      },
+      "engines": {
+        "node": ">=0.10.0"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/yargs": {
+      "version": "12.0.5",
+      "resolved": "https://registry.npmjs.org/yargs/-/yargs-12.0.5.tgz",
+      "integrity": "sha512-Lhz8TLaYnxq/2ObqHDql8dX8CJi97oHxrjUcYtzKbbykPtVW9WB+poxI+NM2UIzsMgNCZTIf0AQwsjK5yMAqZw==",
+      "dev": true,
+      "dependencies": {
+        "cliui": "^4.0.0",
+        "decamelize": "^1.2.0",
+        "find-up": "^3.0.0",
+        "get-caller-file": "^1.0.1",
+        "os-locale": "^3.0.0",
+        "require-directory": "^2.1.1",
+        "require-main-filename": "^1.0.1",
+        "set-blocking": "^2.0.0",
+        "string-width": "^2.0.0",
+        "which-module": "^2.0.0",
+        "y18n": "^3.2.1 || ^4.0.0",
+        "yargs-parser": "^11.1.1"
+      }
+    },
+    "node_modules/yargs-unparser/node_modules/yargs-parser": {
+      "version": "11.1.1",
+      "resolved": "https://registry.npmjs.org/yargs-parser/-/yargs-parser-11.1.1.tgz",
+      "integrity": "sha512-C6kB/WJDiaxONLJQnF8ccx9SEeoTTLek8RVbaOIsrAUS8VrBEXfmeSnCZxygc+XC2sNMBIwOOnfcxiynjHsVSQ==",
+      "dev": true,
+      "dependencies": {
+        "camelcase": "^5.0.0",
+        "decamelize": "^1.2.0"
+      }
+    },
+    "node_modules/yargs/node_modules/yargs-parser": {
+      "version": "13.1.1",
+      "resolved": "https://registry.npmjs.org/yargs-parser/-/yargs-parser-13.1.1.tgz",
+      "integrity": "sha512-oVAVsHz6uFrg3XQheFII8ESO2ssAf9luWuAd6Wexsu4F3OtIW0o8IribPXYrD4WC24LWtPrJlGy87y5udK+dxQ==",
+      "dev": true,
+      "dependencies": {
+        "camelcase": "^5.0.0",
+        "decamelize": "^1.2.0"
+      }
+    },
+    "node_modules/yauzl": {
+      "version": "2.4.1",
+      "resolved": "https://registry.npmjs.org/yauzl/-/yauzl-2.4.1.tgz",
+      "integrity": "sha1-lSj0QtqxsihOWLQ3m7GU4i4MQAU=",
+      "dev": true,
+      "dependencies": {
+        "fd-slicer": "~1.0.1"
+      }
+    }
+  },
   "dependencies": {
     "@babel/code-frame": {
       "version": "7.5.5",
@@ -194,7 +5036,8 @@
       "version": "5.0.2",
       "resolved": "https://registry.npmjs.org/acorn-jsx/-/acorn-jsx-5.0.2.tgz",
       "integrity": "sha512-tiNTrP1MP0QrChmD2DdupCr6HWSFeKVw5d/dHTu4Y7rkAkRhU/Dt7dphAfIUyxtHpl/eBVip5uTNSpQJHylpAw==",
-      "dev": true
+      "dev": true,
+      "requires": {}
     },
     "acorn-walk": {
       "version": "6.2.0",
@@ -1092,7 +5935,8 @@
       "version": "2.7.3",
       "resolved": "https://registry.npmjs.org/eslint-plugin-svelte3/-/eslint-plugin-svelte3-2.7.3.tgz",
       "integrity": "sha512-p6HhxyICX9x/x+8WSy6AVk2bmv9ayoznoTSyCvK47th/k/07ksuJixMwbGX9qxJVAmPBaYMjEIMSEZtJHPIN7w==",
-      "dev": true
+      "dev": true,
+      "requires": {}
     },
     "eslint-scope": {
       "version": "4.0.3",
@@ -3284,6 +8128,15 @@
       "integrity": "sha1-NbCYdbT/SfJqd35QmzCQoyJr8ks=",
       "dev": true
     },
+    "string_decoder": {
+      "version": "1.1.1",
+      "resolved": "https://registry.npmjs.org/string_decoder/-/string_decoder-1.1.1.tgz",
+      "integrity": "sha512-n/ShnvDi6FHbbVfviro+WojiFzv+s8MPMHBczVePfUpDJLwoLT0ht1l4YwBCbi8pJAveEEdnkHyPyTP/mzRfwg==",
+      "dev": true,
+      "requires": {
+        "safe-buffer": "~5.1.0"
+      }
+    },
     "string-width": {
       "version": "3.1.0",
       "resolved": "https://registry.npmjs.org/string-width/-/string-width-3.1.0.tgz",
@@ -3295,15 +8148,6 @@
         "strip-ansi": "^5.1.0"
       }
     },
-    "string_decoder": {
-      "version": "1.1.1",
-      "resolved": "https://registry.npmjs.org/string_decoder/-/string_decoder-1.1.1.tgz",
-      "integrity": "sha512-n/ShnvDi6FHbbVfviro+WojiFzv+s8MPMHBczVePfUpDJLwoLT0ht1l4YwBCbi8pJAveEEdnkHyPyTP/mzRfwg==",
-      "dev": true,
-      "requires": {
-        "safe-buffer": "~5.1.0"
-      }
-    },
     "strip-ansi": {
       "version": "5.2.0",
       "resolved": "https://registry.npmjs.org/strip-ansi/-/strip-ansi-5.2.0.tgz",
diff --git a/package.json b/package.json
index 4a1622b3..11e8af8d 100644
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
diff --git a/src/compiler/compile/render_dom/wrappers/DebugTag.ts b/src/compiler/compile/render_dom/wrappers/DebugTag.ts
index 6705b51c..36a9e52e 100644
--- a/src/compiler/compile/render_dom/wrappers/DebugTag.ts
+++ b/src/compiler/compile/render_dom/wrappers/DebugTag.ts
@@ -59,13 +59,17 @@ export default class DebugTagWrapper extends Wrapper {
                .join(', ');
            const logged_identifiers = this.node.expressions.map(e => e.node.name).join(', ');

-			block.builders.update.add_block(deindent`
-				if (${condition}) {
-					const { ${ctx_identifiers} } = ctx;
-					@_console.${log}({ ${logged_identifiers} });
-					debugger;
-				}
-			`);
+			// without dependencies (e.g. the index of an unkeyed each block),
+			// the logged values can never change
+			if (dependencies.size > 0) {
+				block.builders.update.add_block(deindent`
+					if (${condition}) {
+						const { ${ctx_identifiers} } = ctx;
+						@_console.${log}({ ${logged_identifiers} });
+						debugger;
+					}
+				`);
+			}

            block.builders.create.add_block(deindent`
                {
diff --git a/src/compiler/compile/render_dom/wrappers/IfBlock.ts b/src/compiler/compile/render_dom/wrappers/IfBlock.ts
index 1b5cf34b..2f6e4634 100644
--- a/src/compiler/compile/render_dom/wrappers/IfBlock.ts
+++ b/src/compiler/compile/render_dom/wrappers/IfBlock.ts
@@ -356,7 +356,11 @@ export default class IfBlockWrapper extends Wrapper {
                    function ${select_block_type}(changed, ctx) {
                        ${this.branches.map(({ dependencies, condition, snippet }, i) => condition
                        ? deindent`
-						${snippet && `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`}
+						${snippet && (
+							dependencies.length > 0
+								? `if ((${condition} == null) || ${dependencies.map(n => `changed.${n}`).join(' || ')}) ${condition} = !!(${snippet})`
+								: `if (${condition} == null) ${condition} = !!(${snippet})`
+						)}
                        if (${condition}) return ${String(i)};`
                        : `return ${i};`)}
                        ${!has_else && `return -1;`}

~~~

**Solver note**

~~~
The fix works at both sites, and I'm next looking at the remaining debug probe rows and the fourth test failure. I also wrongly hoisted `things` in expected.js, since the existing debug-hoisted sample shows non-primitive values stay in `instance`.


~~~

#### 25. bash

~~~
grep '^debug' /tmp/after.txt | head -20; grep -n "  4) " -A12 /tmp/full.txt | cut -c1-220 | tail -30; diff test/js/samples/debug-no-dependencies/_actual.js test/js/samples/debug-no-dependencies/expected.js
~~~

**Result 25**

~~~
exit code 1, 0.2s
debug | true false pane as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | true false pane as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | true false pane as x, i (x) | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | true false pane as x, i (x) | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | true false [1,2] as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | true false [1,2] as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | true false K as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | true false K as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | false false pane as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | false false pane as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | false false pane as x, i (x) | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | false false pane as x, i (x) | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | false false [1,2] as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | false false [1,2] as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debug | false false K as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debug | false false K as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debugMulti | true false pane as x, i | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debugMulti | true false pane as x, i | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
debugMulti | true false pane as x, i (x) | panes as pane, pi | Cannot read properties of undefined (reading 'forEach') |
debugMulti | true false pane as x, i (x) | panes as pane, pi (pane) | Cannot read properties of undefined (reading 'forEach') |
753:    4) debug-each-block-nested-index (with hydration)
754-    ✓ deconflict-builtins
755-    ✓ deconflict-builtins (with hydration)
756-    ✓ deconflict-component-name-with-global
757-    ✓ deconflict-component-name-with-global (with hydration)
758-    ✓ deconflict-component-name-with-module-global
759-    ✓ deconflict-component-name-with-module-global (with hydration)
760-    ✓ deconflict-component-refs
761-    ✓ deconflict-component-refs (with hydration)
762-    ✓ deconflict-contexts
763-    ✓ deconflict-contexts (with hydration)
764-    ✓ deconflict-elements-indexes
765-    ✓ deconflict-elements-indexes (with hydration)
--
2662:  4) runtime
2663-       debug-each-block-nested-index (with hydration):
2664-
2665-      AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
2666-
2667-  assert.ok(logs.some(l => l.paneIndex === 1 && !('itemIndex' in l)))
2668-
2669-      + expected - actual
2670-
2671-      -false
2672-      +true
2673-
2674-      at Object.test (test/runtime/samples/debug-each-block-nested-index/_config.js:32:10)
62c62
< 	let each_value = ctx.things;
---
> 	let each_value = things;
93c93
< 				each_value = ctx.things;
---
> 				each_value = things;
130,140c130
< function instance($$self) {
< 	const things = [1, 2, 3];
<
< 	$$self.$capture_state = () => {
< 		return {};
< 	};
<
< 	$$self.$inject_state = $$props => {};
<
< 	return { things };
< }
---
> const things = [1, 2, 3];
145c135
< 		init(this, options, instance, create_fragment, safe_not_equal, []);
---
> 		init(this, options, null, create_fragment, safe_not_equal, []);
150c140
< export default Component;
\ No newline at end of file
---
> export default Component;

~~~

#### 26. bash

~~~
cat > /tmp/d.js <<'E'
const s=require('/testbed/compiler.js');
const r=s.compile(`<script>export let panes;</script>{#each panes as pane, pi}{#each pane as x, i}<div>{@debug pi}</div>{/each}{/each}`,{dev:true}).js.code;console.log(r.slice(r.indexOf('function create_each_block_1'),r.indexOf('function create_each_block(')));
E
node /tmp/d.js
~~~

**Result 26**

~~~
exit code 1, 0.6s
/testbed/compiler.js:7353
			(wrapper ).attributes.forEach((attr) => {
			                      ^

TypeError: Cannot read properties of undefined (reading 'forEach')
    at to_html (/testbed/compiler.js:7353:26)
    at Array.map (<anonymous>)
    at ElementWrapper.render (/testbed/compiler.js:7290:8)
    at FragmentWrapper.render (/testbed/compiler.js:9702:18)
    at EachBlockWrapper.render (/testbed/compiler.js:5679:17)
    at FragmentWrapper.render (/testbed/compiler.js:9702:18)
    at EachBlockWrapper.render (/testbed/compiler.js:5679:17)
    at FragmentWrapper.render (/testbed/compiler.js:9702:18)
    at new Renderer (/testbed/compiler.js:9760:17)
    at dom (/testbed/compiler.js:10037:19)

~~~

**Solver note**

~~~
The remaining `debug*` rows are a separate compile crash that I'm checking for a loop. The hydration failure is my test's fault, so I'm asserting on an added pane instead.


~~~

#### 27. edit

~~~
{
 "path": "test/runtime/samples/debug-each-block-nested-index/_config.js",
 "old": "\t\t// SSR/hydration may create blocks differently, so only compare the set of messages\n\t\tassert.ok(logs.some(l => l.paneIndex === 1 && !('itemIndex' in l)));\n\t\tassert.ok(logs.some(l => l.paneIndex === 0 && l.itemIndex === 1));\n\n\t\tlogs = [];\n\t\tcomponent.panes = [['a', 'b'], ['d']];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>0.0: a</p>\n\t\t\t<p>0.1: b</p>\n\t\t\t<p>1.0: d</p>\n\t\t`);\n\n\t\t// the indexes can't change, but the items can\n\t\tassert.deepEqual(logs, [{ item: 'a' }, { item: 'b' }, { item: 'd' }]);",
 "new": "\t\tlogs = [];\n\t\tcomponent.panes = [['a', 'b'], ['d'], ['e']];\n\n\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t<p>0.0: a</p>\n\t\t\t<p>0.1: b</p>\n\t\t\t<p>1.0: d</p>\n\t\t\t<p>2.0: e</p>\n\t\t`);\n\n\t\tassert.deepEqual(logs, [\n\t\t\t// existing blocks: the items may have changed, the indexes can't have\n\t\t\t{ item: 'a' },\n\t\t\t{ item: 'b' },\n\t\t\t{ item: 'd' },\n\t\t\t// new blocks: everything is logged\n\t\t\t{ paneIndex: 2 },\n\t\t\t{ paneIndex: 2, itemIndex: 0 },\n\t\t\t{ item: 'e' }\n\t\t]);"
}
~~~

**Result 27**

~~~
Edited test/runtime/samples/debug-each-block-nested-index/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 28. edit

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "old": "\tlet each_value = things;",
 "new": "\tlet each_value = ctx.things;"
}
~~~

**Result 28**

~~~
Edited test/js/samples/debug-no-dependencies/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 29. edit

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "old": "\t\t\t\teach_value = things;",
 "new": "\t\t\t\teach_value = ctx.things;"
}
~~~

**Result 29**

~~~
Edited test/js/samples/debug-no-dependencies/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. edit

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "old": "const things = [1, 2, 3];\n",
 "new": "function instance($$self) {\n\tconst things = [1, 2, 3];\n\n\t$$self.$capture_state = () => {\n\t\treturn {};\n\t};\n\n\t$$self.$inject_state = $$props => {};\n\n\treturn { things };\n}\n"
}
~~~

**Result 30**

~~~
Edited test/js/samples/debug-no-dependencies/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. edit

~~~
{
 "path": "test/js/samples/debug-no-dependencies/expected.js",
 "old": "options, null, create",
 "new": "options, instance, create"
}
~~~

**Result 31**

~~~
Edited test/js/samples/debug-no-dependencies/expected.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. bash

~~~
{
 "command": "npx mocha --opts mocha.opts > /tmp/full.txt 2>&1; grep -n \"passing\\|failing\\|pending\" /tmp/full.txt; sed -n '/ failing/,$p' /tmp/full.txt | cut -c1-160 | grep -A2 \"^  [0-9]*)\"\necho '<script>export let foo;</script><div>{@debug foo}</div>' > /tmp/x; node -e \"try{require('/testbed/compiler.js').compile(require('fs').readFileSync('/tmp/x','utf8'),{dev:true})}catch(e){console.log('no-loop crash:',e.message)}\"; node /tmp/t.js | grep '^#####'; git status --short",
 "timeout_s": 600
}
~~~

**Result 32**

~~~
exit code 0, 12.0s
2913:  2423 passing (9s)
2914:  39 pending
2915:  2 failing
  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
--
  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
no-loop crash: Cannot read properties of undefined (reading 'forEach')
##### debug_nested true ok
##### debug_nested false ok
##### debug_inner true ok
##### debug_inner false ok
##### nodebug true ok
##### nodebug false ok
##### staticinner true ok
##### staticinner false ok
##### hoisted true ok
##### hoisted false ok
##### awaitd true ok
##### awaitd false ok
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/DebugTag.ts
 M src/compiler/compile/render_dom/wrappers/IfBlock.ts
?? test/js/samples/debug-no-dependencies/
?? test/runtime/samples/debug-each-block-nested-index/
?? test/runtime/samples/each-block-nested-index-if-else-outro/

~~~

**Assistant**

~~~
Nested loops that use an outer `{#each}` index now compile to valid code, both with `{@debug paneIndex}` and in the `{#if}` case below. All 2,423 tests that could run pass. The two failures are both in the `custom-elements` suite, which can't launch Chrome in this container because `libXss` is missing.

**Cause:** the index of an unkeyed `{#each}` never changes for a given block, so the compiler records no dependencies for it. Two places turned that empty list directly into a condition, which produced broken code:
- **`{@debug paneIndex}`** produced `if () { … }`, the error in the issue.
- **`{#if fn(paneIndex)} … {:else if …}`** with a component or transition in a branch produced `if ((show_if == null) || ) …`. This happens without debug and in production builds. It may be what the reporter meant by "debug is not at fault", but I couldn't open their REPL to check.

**Fix:**
- **`DebugTag.ts`**: the update code is left out when there is nothing that can change. The values are still logged when the block is created.
- **`IfBlock.ts`**: the version for branches with outros now has the same empty-list check its sibling already had.
- I also added a changelog entry, without an issue number because the report doesn't give one.

**Tests:** I added three samples:
- `js/debug-no-dependencies`
- `runtime/debug-each-block-nested-index`
- `runtime/each-block-nested-index-if-else-outro`

I also compiled about 2,900 combinations of nested loops and index uses. No empty conditions remain.

**Not fixed:** that check also turned up two compiler crashes that happen without any loop, so I left them alone. Both would be worth their own issues:
- `<div>{@debug foo}</div>`, where the element has no other dynamic content.
- `<div><p {...{a: 1}}/></div>`, a constant spread inside a static element.

`package.json` and `package-lock.json` already had uncommitted changes when I started, and I didn't touch them.
~~~

Session completed.
