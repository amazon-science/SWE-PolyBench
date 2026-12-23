# sveltejs__svelte-3749

Local evaluation result: resolved.

Submitted patch SHA-256: `8935b9bee99a1cda11a9c186ff70e95aee2ce9fe3daaf9981a464d53466cfdf4`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; cat src/compiler/compile/render_dom/wrappers/IfBlock.ts; grep -rn "show_if" src | grep -v IfBlock.ts
~~~

**Result 1**

~~~
exit code 1, 0.3s
8d7d0ff7 fix `bind:this` binding to a store (#3591)
2e2b0c91 update changelog
65d87e51 snake_case
1bb5d864 Merge branch 'tanhauhau/await-then-catch-block' of https://github.com/tanhauhau/svelte into tanhauhau-tanhauhau/await-then-catch-block
4419a559 fix test
 M package-lock.json
 M package.json
{
  "name": "svelte",
  "version": "3.13.0-alpha.0",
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
  ],
  "author": "Rich Harris",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/sveltejs/svelte/issues"
  },
  "homepage": "https://github.com/sveltejs/svelte#README",
  "devDependencies": {
    "@types/mocha": "^5.2.7",
    "@types/node": "^8.10.53",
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
import { changed } from './shared/changed';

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
				this.condition = block.get_unique_name(`show_if`);
				this.snippet = (expression.manipulate(block) as Node);
			} else {
				this.condition = expression.manipulate(block);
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
...[2480 characters omitted]...
nches.forEach(branch => {
			branch.fragment.render(branch.block, null, x`#nodes` as unknown as Identifier);
		});
	}

	render_compound(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
		dynamic,
		{ name, anchor, has_else, if_exists_condition, has_transitions },
		detaching
	) {
		const select_block_type = this.renderer.component.get_unique_name(`select_block_type`);
		const current_block_type = block.get_unique_name(`current_block_type`);
		const get_block = has_else
			? x`${current_block_type}(#ctx)`
			: x`${current_block_type} && ${current_block_type}(#ctx)`;

		/* eslint-disable @typescript-eslint/indent,indent */
		if (this.needs_update) {
			block.chunks.init.push(b`
				function ${select_block_type}(#changed, #ctx) {
					${this.branches.map(({ dependencies, condition, snippet, block }) => condition
					? b`
					${snippet && (
						dependencies.length > 0
							? b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`
							: b`if (${condition} == null) ${condition} = !!(${snippet})`
					)}
					if (${condition}) return ${block.name};`
					: b`return ${block.name};`)}
				}
			`);
		} else {
			block.chunks.init.push(b`
				function ${select_block_type}(#changed, #ctx) {
					${this.branches.map(({ condition, snippet, block }) => condition
					? b`if (${snippet || condition}) return ${block.name};`
					: b`return ${block.name};`)}
				}
			`);
		}
		/* eslint-enable @typescript-eslint/indent,indent */

		block.chunks.init.push(b`
			let ${current_block_type} = ${select_block_type}(null, #ctx);
			let ${name} = ${get_block};
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		if (if_exists_condition) {
			block.chunks.mount.push(
				b`if (${if_exists_condition}) ${name}.m(${initial_mount_node}, ${anchor_node});`
			);
		} else {
			block.chunks.mount.push(
				b`${name}.m(${initial_mount_node}, ${anchor_node});`
			);
		}

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const change_block = b`
				${if_exists_condition ? b`if (${if_exists_condition}) ${name}.d(1)` : b`${name}.d(1)`};
				${name} = ${get_block};
				if (${name}) {
					${name}.c();
					${has_transitions && b`@transition_in(${name}, 1);`}
					${name}.m(${update_mount_node}, ${anchor});
				}
			`;

			if (dynamic) {
				block.chunks.update.push(b`
					if (${current_block_type} === (${current_block_type} = ${select_block_type}(#changed, #ctx)) && ${name}) {
						${name}.p(#changed, #ctx);
					} else {
						${change_block}
					}
				`);
			} else {
				block.chunks.update.push(b`
					if (${current_block_type} !== (${current_block_type} = ${select_block_type}(#changed, #ctx))) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			block.chunks.update.push(b`${name}.p(#changed, #ctx);`);
		}

		if (if_exists_condition) {
			block.chunks.destroy.push(b`
				if (${if_exists_condition}) {
					${name}.d(${detaching});
				}
			`);
		} else {
			block.chunks.destroy.push(b`
				${name}.d(${detaching});
			`);
		}
	}

	// if any of the siblings have outros, we need to keep references to the blocks
	// (TODO does this only apply to bidi transitions?)
	render_compound_with_outros(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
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
			? nodes => nodes
			: nodes => b`if (~${current_block_type_index}) { ${nodes} }`;

		block.add_variable(current_block_type_index);
		block.add_variable(name);

		/* eslint-disable @typescript-eslint/indent,indent */
		block.chunks.init.push(b`
			const ${if_block_creators} = [
				${this.branches.map(branch => branch.block.name)}
			];

			const ${if_blocks} = [];

			${this.needs_update
				? b`
					function ${select_block_type}(#changed, #ctx) {
						${this.branches.map(({ dependencies, condition, snippet }, i) => condition
						? b`
						${snippet && b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`}
						if (${condition}) return ${i};`
						: b`return ${i};`)}
						${!has_else && b`return -1;`}
					}
				`
				: b`
					function ${select_block_type}(#changed, #ctx) {
						${this.branches.map(({ condition, snippet }, i) => condition
						? b`if (${snippet || condition}) return ${i};`
						: b`return ${i};`)}
						${!has_else && b`return -1;`}
					}
				`}
		`);
		/* eslint-enable @typescript-eslint/indent,indent */

		if (has_else) {
			block.chunks.init.push(b`
				${current_block_type_index} = ${select_block_type}(null, #ctx);
				${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
			`);
		} else {
			block.chunks.init.push(b`
				if (~(${current_block_type_index} = ${select_block_type}(null, #ctx))) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
				}
			`);
		}

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		block.chunks.mount.push(
			if_current_block_type_index(
				b`${if_blocks}[${current_block_type_index}].m(${initial_mount_node}, ${anchor_node});`
			)
		);

		if (this.needs_update) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const destroy_old_block = b`
				@group_outros();
				@transition_out(${if_blocks}[${previous_block_index}], 1, 1, () => {
					${if_blocks}[${previous_block_index}] = null;
				});
				@check_outros();
			`;

			const create_new_block = b`
				${name} = ${if_blocks}[${current_block_type_index}];
				if (!${name}) {
					${name} = ${if_blocks}[${current_block_type_index}] = ${if_block_creators}[${current_block_type_index}](#ctx);
					${name}.c();
				}
				${has_transitions && b`@transition_in(${name}, 1);`}
				${name}.m(${update_mount_node}, ${anchor});
			`;

			const change_block = has_else
				? b`
					${destroy_old_block}

					${create_new_block}
				`
				: b`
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
				block.chunks.update.push(b`
					let ${previous_block_index} = ${current_block_type_index};
					${current_block_type_index} = ${select_block_type}(#changed, #ctx);
					if (${current_block_type_index} === ${previous_block_index}) {
						${if_current_block_type_index(b`${if_blocks}[${current_block_type_index}].p(#changed, #ctx);`)}
					} else {
						${change_block}
					}
				`);
			} else {
				block.chunks.update.push(b`
					let ${previous_block_index} = ${current_block_type_index};
					${current_block_type_index} = ${select_block_type}(#changed, #ctx);
					if (${current_block_type_index} !== ${previous_block_index}) {
						${change_block}
					}
				`);
			}
		} else if (dynamic) {
			block.chunks.update.push(b`${name}.p(#changed, #ctx);`);
		}

		block.chunks.destroy.push(
			if_current_block_type_index(b`${if_blocks}[${current_block_type_index}].d(${detaching});`)
		);
	}

	render_simple(
		block: Block,
		parent_node: Identifier,
		_parent_nodes: Identifier,
		dynamic,
		{ name, anchor, if_exists_condition, has_transitions },
		detaching
	) {
		const branch = this.branches[0];

		if (branch.snippet) block.add_variable(branch.condition, branch.snippet);

		block.chunks.init.push(b`
			let ${name} = ${branch.condition} && ${branch.block.name}(#ctx);
		`);

		const initial_mount_node = parent_node || '#target';
		const anchor_node = parent_node ? 'null' : 'anchor';

		block.chunks.mount.push(
			b`if (${name}) ${name}.m(${initial_mount_node}, ${anchor_node});`
		);

		if (branch.dependencies.length > 0) {
			const update_mount_node = this.get_update_mount_node(anchor);

			const enter = dynamic
				? b`
					if (${name}) {
						${name}.p(#changed, #ctx);
						${has_transitions && b`@transition_in(${name}, 1);`}
					} else {
						${name} = ${branch.block.name}(#ctx);
						${name}.c();
						${has_transitions && b`@transition_in(${name}, 1);`}
						${name}.m(${update_mount_node}, ${anchor});
					}
				`
				: b`
					if (!${name}) {
						${name} = ${branch.block.name}(#ctx);
						${name}.c();
						${has_transitions && b`@transition_in(${name}, 1);`}
						${name}.m(${update_mount_node}, ${anchor});
					} else {
						${has_transitions && b`@transition_in(${name}, 1);`}
					}
				`;

			if (branch.snippet) {
				block.chunks.update.push(b`if (${changed(branch.dependencies)}) ${branch.condition} = ${branch.snippet}`);
			}

			// no `p()` here — we don't want to update outroing nodes,
			// as that will typically result in glitching
			if (branch.block.has_outro_method) {
				block.chunks.update.push(b`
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
				block.chunks.update.push(b`
					if (${branch.condition}) {
						${enter}
					} else if (${name}) {
						${name}.d(1);
						${name} = null;
					}
				`);
			}
		} else if (dynamic) {
			block.chunks.update.push(b`
				if (${branch.condition}) ${name}.p(#changed, #ctx);
			`);
		}

		if (if_exists_condition) {
			block.chunks.destroy.push(b`
				if (${if_exists_condition}) ${name}.d(${detaching});
			`);
		} else {
			block.chunks.destroy.push(b`
				${name}.d(${detaching});
			`);
		}
	}
}

~~~

#### 2. bash

~~~
cd /testbed; ls test test/runtime/samples | grep -n "if-block\|^test\|js" ; git log --oneline -15 -- src/compiler/compile/render_dom/wrappers/IfBlock.ts; grep -rn "dependencies.length\|dependencies.size\|\.join(' || ')\|join(\` || \`)\|changed\." src/compiler | head -80
~~~

**Result 2**

~~~
exit code 0, 0.2s
1:test:
4:helpers.js
6:js
11:setup.js
15:test.js
16:tsconfig.json
20:test/runtime/samples:
36:animation-js
37:animation-js-delay
38:animation-js-easing
221:component-slot-if-block
222:component-slot-if-block-before-node
334:each-block-in-if-block
405:head-if-block
419:if-block
420:if-block-component-without-outro
421:if-block-conservative-update
422:if-block-else
423:if-block-else-conservative-update
424:if-block-else-in-each
425:if-block-else-partial-outro
426:if-block-elseif
427:if-block-elseif-no-else
428:if-block-elseif-text
429:if-block-expression
430:if-block-first
431:if-block-no-outro-else-with-outro
432:if-block-or
433:if-block-outro-nested-else
434:if-block-outro-unique-select-block-type
435:if-block-static-with-dynamic-contents
436:if-block-static-with-else
437:if-block-static-with-else-and-outros
438:if-block-widget
481:nested-transition-if-block-not-remounted
639:transition-js-aborted-outro
640:transition-js-aborted-outro-in-each
641:transition-js-args
642:transition-js-await-block
643:transition-js-context
644:transition-js-deferred
645:transition-js-deferred-b
646:transition-js-delay
647:transition-js-delay-in-out
648:transition-js-destroyed-before-end
649:transition-js-dynamic-component
650:transition-js-dynamic-if-block-bidi
651:transition-js-each-block-intro
652:transition-js-each-block-intro-outro
653:transition-js-each-block-keyed-intro
654:transition-js-each-block-keyed-intro-outro
655:transition-js-each-block-keyed-outro
656:transition-js-each-block-outro
657:transition-js-each-keyed-unchanged
658:transition-js-each-unchanged
659:transition-js-events
660:transition-js-events-in-out
661:transition-js-if-block-bidi
662:transition-js-if-block-in-each-block-bidi
663:transition-js-if-block-in-each-block-bidi-2
664:transition-js-if-block-in-each-block-bidi-3
665:transition-js-if-block-intro
666:transition-js-if-block-intro-outro
667:transition-js-if-block-outro-timeout
668:transition-js-if-else-block-dynamic-outro
669:transition-js-if-else-block-intro
670:transition-js-if-else-block-outro
671:transition-js-if-elseif-block-outro
672:transition-js-initial
673:transition-js-intro-enabled-by-option
674:transition-js-intro-skipped-by-default
675:transition-js-intro-skipped-by-default-nested
676:transition-js-local
677:transition-js-local-and-global
678:transition-js-local-nested-await
679:transition-js-local-nested-component
680:transition-js-local-nested-each
681:transition-js-local-nested-each-keyed
682:transition-js-local-nested-if
683:transition-js-nested-await
684:transition-js-nested-component
685:transition-js-nested-each
686:transition-js-nested-each-delete
687:transition-js-nested-each-keyed
688:transition-js-nested-each-keyed-2
689:transition-js-nested-if
690:transition-js-nested-intro
691:transition-js-parameterised
692:transition-js-parameterised-with-state
693:transition-js-slot
b9f14846 Structured code generation (#3539)
a821aa7a merge sveltejs/master -> devtools
1ef95759 fix
f6eba05f extend fix to blocks with outros
9c9f37c0 fix code generation for if-else with static conditions - fixes #3505
c5e117a6 make things marginally more self-explanatory
6665a52b update simple if-blocks with complex but static conditions
334323fb dont generate code for non-updating if block - fixes #3447
04d762d2 Fixed complex {#if} behaviour
fa440fd4 only reevaluate if block conditions if dependencies changed
16ccb62f more conservative if block updates
f4ca063c prevent dynamic components being detached twice - fixes #3113
0e1cb29c Events for Blocks and Components
324be53a merge master -> snake_case
80ebdc17 rename kebab-case files - supercedes #2890
src/compiler/compile/render_dom/index.ts:329:				.map(n => x`#changed.${n}`)
src/compiler/compile/render_dom/wrappers/Slot.ts:93:				if (dynamic_dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/Slot.ts:102:			const arg = dependencies.size > 0 && {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:45:		this.is_dynamic = this.block.dependencies.size > 0;
src/compiler/compile/render_dom/wrappers/EachBlock.ts:477:		if (all_dependencies.size) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:48:			// const should_cache = !is_reference(expression.node, null) && dependencies.length > 0;
src/compiler/compile/render_dom/wrappers/IfBlock.ts:76:		this.is_dynamic = this.block.dependencies.size > 0;
src/compiler/compile/render_dom/wrappers/IfBlock.ts:121:			if (branch.block.dependencies.size > 0) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:127:			if (branch.dependencies && branch.dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:151:				if (branch.block.dependencies.size > 0) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:273:						dependencies.length > 0
src/compiler/compile/render_dom/wrappers/IfBlock.ts:520:		if (branch.dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/Title.ts:76:			if (all_dependencies.size) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:186:		if (!uses_spread && (dynamic_attributes.length > 0 || this.node.bindings.length > 0 || non_let_dependencies.length > 0)) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:206:					const condition = dependencies.size > 0 && (dependencies.size !== all_dependencies.size)
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:239:				if (all_dependencies.size) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:255:					if (dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:266:		if (non_let_dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:321:			if (contextual_dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:48:		this.is_dynamic = this.block.dependencies.size > 0;
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:187:		if (dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:33:		if (dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:34:			let condition = x`#changed.${dependencies[0]}`;
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:35:			for (let i = 1; i < dependencies.length; i += 1) {
src/compiler/compile/render_dom/wrappers/shared/Tag.ts:36:				condition = x`${condition} || #changed.${dependencies[i]}`;
src/compiler/compile/render_dom/wrappers/shared/bind_this.ts:48:	if (contextual_dependencies.length) {
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:34:		if (dependencies && dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:38:			if (dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:39:				let changed = x`#changed.${dependencies[0]}`;
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:40:				for (let i = 1; i < dependencies.length; i += 1) {
src/compiler/compile/render_dom/wrappers/shared/add_actions.ts:41:					changed = x`${changed} || #changed.${dependencies[i]}`;
src/compiler/compile/render_dom/wrappers/shared/changed.ts:5:		.map(d => x`#changed.${d}`)
src/compiler/compile/render_dom/wrappers/DebugTag.ts:72:			if (dependencies.size) {
src/compiler/compile/render_dom/wrappers/Element/index.ts:450:			const has_local_function = contextual_dependencies.size > 0 || needs_lock || animation_frame;
src/compiler/compile/render_dom/wrappers/Element/index.ts:465:							#ctx.${handler}.call(${this.var}, ${contextual_dependencies.size > 0 ? '#ctx' : null});
src/compiler/compile/render_dom/wrappers/Element/index.ts:472:							#ctx.${handler}.call(${this.var}, ${contextual_dependencies.size > 0 ? '#ctx' : null});
src/compiler/compile/render_dom/wrappers/Element/index.ts:482:			const arg = contextual_dependencies.size > 0 && {
src/compiler/compile/render_dom/wrappers/Element/index.ts:597:				const condition = attr.dependencies.size > 0
src/compiler/compile/render_dom/wrappers/Element/index.ts:825:			if ((dependencies && dependencies.size > 0) || this.class_dependencies.length) {
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:20:		if (node.dependencies.size > 0) {
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:76:		if (dependencies.length > 0) {
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:48:				if (prop_dependencies.size) {
src/compiler/compile/render_ssr/index.ts:88:					self_dependencies.length > 0 ||
src/compiler/compile/nodes/Attribute.ts:100:		if (this.is_spread || this.dependencies.size > 0) return null;
src/compiler/compile/nodes/shared/Expression.ts:248:					if (dependencies.size === 0 && contextual_dependencies.size === 0) {
src/compiler/compile/nodes/shared/Expression.ts:262:					else if (contextual_dependencies.size === 0) {
src/compiler/compile/nodes/shared/Tag.ts:15:			(this.expression.dependencies.size && scope.names.has(info.expression.name))

~~~

#### 3. bash

~~~
cd /testbed; git diff package.json | head -30; cat src/compiler/compile/render_dom/wrappers/shared/changed.ts; grep -rn "changed(" src/compiler; git show --stat 9c9f37c0 f6eba05f 6665a52b 334323fb 04d762d2| cat; for d in if-block-static-with-else-and-outros if-block-static-with-else if-block-static-with-dynamic-contents if-block-outro-unique-select-block-type; do for f in $(find test/runtime/samples/$d -type f); do echo "== $f"; cat $f; done; done; sed -n 155,250p src/compiler/compile/render_dom/wrappers/IfBlock.ts; head -20 CHANGELOG.md
~~~

**Result 3**

~~~
exit code 0, 0.5s
diff --git a/package.json b/package.json
index c4f12691..435a3b45 100644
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
import { x } from 'code-red';

export function changed(dependencies: string[]) {
	return dependencies
		.map(d => x`#changed.${d}`)
		.reduce((lhs, rhs) => x`${lhs} || ${rhs}`);
}src/compiler/compile/render_dom/wrappers/Slot.ts:184:			if (${slot} && ${slot}.p && ${changed(dynamic_dependencies)}) {
src/compiler/compile/render_dom/wrappers/EachBlock.ts:556:				if (${changed(Array.from(all_dependencies))}) {
src/compiler/compile/render_dom/wrappers/IfBlock.ts:274:							? b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`
src/compiler/compile/render_dom/wrappers/IfBlock.ts:391:						${snippet && b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`}
src/compiler/compile/render_dom/wrappers/IfBlock.ts:547:				block.chunks.update.push(b`if (${changed(branch.dependencies)}) ${branch.condition} = ${branch.snippet}`);
src/compiler/compile/render_dom/wrappers/Title.ts:79:				let condition = changed(dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:207:						? changed(Array.from(dependencies))
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:240:					const condition = changed(Array.from(all_dependencies));
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:256:						const condition = changed(dependencies);
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:268:				if (${changed(non_let_dependencies)}) {
src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts:300:				if (!${updating} && ${changed(Array.from(binding.expression.dependencies))}) {
src/compiler/compile/render_dom/wrappers/Window.ts:143:			const condition = changed([bindings.scrollX, bindings.scrollY].filter(Boolean));
src/compiler/compile/render_dom/wrappers/AwaitBlock.ts:189:				${changed(dependencies)} &&
src/compiler/compile/render_dom/wrappers/shared/changed.ts:3:export function changed(dependencies: string[]) {
src/compiler/compile/render_dom/wrappers/DebugTag.ts:73:				const condition = changed(Array.from(dependencies));
src/compiler/compile/render_dom/wrappers/Element/index.ts:598:					? changed(Array.from(attr.dependencies))
src/compiler/compile/render_dom/wrappers/Element/index.ts:827:				const condition = changed(all_dependencies);
src/compiler/compile/render_dom/wrappers/Element/Attribute.ts:155:			let condition = changed(dependencies);
src/compiler/compile/render_dom/wrappers/Element/Binding.ts:93:			update_conditions.push(changed(dependency_array));
src/compiler/compile/render_dom/wrappers/Element/StyleAttribute.ts:49:					let condition = changed(Array.from(prop_dependencies));
commit 9c9f37c001695d1915868a5c976e8497ddf0ee0b
Author: [author removed]
Date:   Fri Sep 6 09:21:31 2019 -0400

    fix code generation for if-else with static conditions - fixes #3505

 .../compile/render_dom/wrappers/IfBlock.ts         | 91 ++++++++++++++--------
 .../samples/if-block-static-with-else/_config.js   |  3 +
 .../samples/if-block-static-with-else/main.svelte  |  5 ++
 3 files changed, 66 insertions(+), 33 deletions(-)

commit f6eba05f73ed009131c0fd329471bd649d0c9ba5
Author: [author removed]
Date:   Fri Sep 6 17:58:11 2019 -0400

    extend fix to blocks with outros

 .../compile/render_dom/wrappers/IfBlock.ts         | 153 +++++++++++++--------
 .../EEE.svelte                                     |   1 +
 .../RRR.svelte                                     |   1 +
 .../_config.js                                     |   3 +
 .../main.svelte                                    |  10 ++
 5 files changed, 112 insertions(+), 56 deletions(-)

commit 6665a52bad7072f2b758875a36173aaee8a52e47
Author: [author removed]
Date:   Fri Aug 30 13:35:05 2019 -0400

    update simple if-blocks with complex but static conditions

 src/compiler/compile/render_dom/wrappers/IfBlock.ts          |  4 ++++
 .../samples/if-block-static-with-dynamic-contents/_config.js | 12 ++++++++++++
 .../if-block-static-with-dynamic-contents/main.svelte        |  9 +++++++++
 3 files changed, 25 insertions(+)

commit 334323fb8b1ef94b5a26804a3dde13906fcde554
Author: [author removed]
Date:   Fri Aug 30 12:02:20 2019 -0400

    dont generate code for non-updating if block - fixes #3447

 .../compile/render_dom/wrappers/IfBlock.ts         | 98 +++++++++++-----------
 test/js/samples/if-block-complex/expected.js       | 14 +---
 2 files changed, 50 insertions(+), 62 deletions(-)

commit 04d762d2f9503ac575eb9efaead91be8ab0d44ab
Author: [author removed]
Date:   Fri Aug 23 00:47:19 2019 +0200

    Fixed complex {#if} behaviour

 .../compile/render_dom/wrappers/IfBlock.ts         |  2 +-
 test/js/samples/if-block-complex/expected.js       | 93 ++++++++++++++++++++++
 test/js/samples/if-block-complex/input.svelte      |  9 +++
 3 files changed, 103 insertions(+), 1 deletion(-)
== test/runtime/samples/if-block-static-with-else-and-outros/EEE.svelte
eee== test/runtime/samples/if-block-static-with-else-and-outros/main.svelte
<script>
	import EEE from './EEE.svelte';
	import RRR from './RRR.svelte';
</script>

{#if "Eva".startsWith('E')}
	<EEE/>
{:else}
	<RRR/>
{/if}== test/runtime/samples/if-block-static-with-else-and-outros/_config.js
export default {
	html: 'eee'
};
== test/runtime/samples/if-block-static-with-else-and-outros/RRR.svelte
rrr== test/runtime/samples/if-block-static-with-else/main.svelte
{#if "Eva".startsWith('E')}
	eee
{:else}
	rrr
{/if}== test/runtime/samples/if-block-static-with-else/_config.js
export default {
	html: 'eee'
};
== test/runtime/samples/if-block-static-with-dynamic-contents/main.svelte
<script>
	export let foo;

	const show = () => true;
</script>

{#if show()}
	<p>{foo}</p>
{/if}
== test/runtime/samples/if-block-static-with-dynamic-contents/_config.js
export default {
	props: {
		foo: 42
	},

	html: '<p>42</p>',

	test({ assert, component, target }) {
		component.foo = 43;
		assert.htmlEqual(target.innerHTML, '<p>43</p>');
	}
};
== test/runtime/samples/if-block-outro-unique-select-block-type/Component.svelte
<div></div>
== test/runtime/samples/if-block-outro-unique-select-block-type/main.svelte
<script>
	export let foo = true;

	import Component from './Component.svelte';
</script>

{#if foo}
	<Component/>
{:else}
	<Component/>
{/if}

{#if foo}
	<div></div>
{:else}
	<div></div>
{/if}
== test/runtime/samples/if-block-outro-unique-select-block-type/_config.js
export default {
	html: `
		<div></div>
		<div></div>
	`,
};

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

		renderer.blocks.push(...blocks);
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
		} else {
			block.chunks.create.push(b`${name}.c();`);
		}

		if (parent_nodes && this.renderer.options.hydratable) {
			if (if_exists_condition) {
				block.chunks.claim.push(
					b`if (${if_exists_condition}) ${name}.l(${parent_nodes});`
				);
			} else {
				block.chunks.claim.push(
					b`${name}.l(${parent_nodes});`
				);
			}
		}

		if (has_intros || has_outros) {
			block.chunks.intro.push(b`@transition_in(${name});`);
		}

		if (needs_anchor) {
			block.add_element(
				anchor as Identifier,
				x`@empty()`,
				parent_nodes && x`@empty()`,
				parent_node
			);
		}

		this.branches.forEach(branch => {
			branch.fragment.render(branch.block, null, x`#nodes` as unknown as Identifier);
		});
	}
# Svelte changelog

## Unreleased

* Fix `{#each}` context not shadowing outer scope when using `bind:` ([#1565](https://github.com/sveltejs/svelte/issues/1565))
* Fix edge cases in matching selectors against elements ([#1710](https://github.com/sveltejs/svelte/issues/1710))
* Allow exiting a reactive block early with `break $` ([#2828](https://github.com/sveltejs/svelte/issues/2828))
* Check attributes have changed before setting them to avoid image flicker ([#3579](https://github.com/sveltejs/svelte/pull/3579))
* Fix generating malformed code for `{@debug}` tags with no dependencies ([#3588](https://github.com/sveltejs/svelte/issue/3588))
* Fix `bind:this` binding to a store ([#3591](https://github.com/sveltejs/svelte/issue/3591))
* Use safer `HTMLElement` check before extending class ([#3608](https://github.com/sveltejs/svelte/issue/3608))
* Add `location` as a known global ([#3619](https://github.com/sveltejs/svelte/pull/3619))
* Support `{#await}` with `{:catch}` but no `{:then}` ([#3623](https://github.com/sveltejs/svelte/issues/3623))
* Fix tracking of dependencies of compound assignments in reactive statements ([#3634](https://github.com/sveltejs/svelte/issues/3634))
* Flush changes in newly attached block when using `{#await}` ([#3660](https://github.com/sveltejs/svelte/issues/3660))
* Throw exception immediately when calling `createEventDispatcher()` after component instantiation ([#3667](https://github.com/sveltejs/svelte/pull/3667))
* Fix globals shadowing contextual template scope ([#3674](https://github.com/sveltejs/svelte/issues/3674))
* Fix error resulting from trying to set a read-only property when spreading element attributes ([#3681](https://github.com/sveltejs/svelte/issues/3681))

## 3.12.1

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed; cat mocha.opts; ls; ls test/js/samples | grep -i if; grep -n \"store\" -r test/runtime/samples/*/_config.js | head -5; grep -n \"dynamic_dependencies\" -A18 src/compiler/compile/nodes/shared/Expression.ts; (npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | tail -40)",
 "timeout_s": 900
}
~~~

**Result 4**

~~~
exit code 0, 25.0s
test/test.jsCHANGELOG.md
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
computed-collapsed-if
event-modifiers
if-block-complex
if-block-no-update
if-block-simple
instrumentation-script-if-no-block
instrumentation-template-if-no-block
test/runtime/samples/prop-exports/_config.js:1:import { writable } from '../../../../store';
test/runtime/samples/prop-subscribable/_config.js:1:import { writable } from '../../../../store';
test/runtime/samples/store-assignment-updates-reactive/_config.js:1:import { writable } from '../../../../store';
test/runtime/samples/store-assignment-updates/_config.js:1:import { writable } from '../../../../store';
test/runtime/samples/store-auto-subscribe-implicit/_config.js:1:import { writable } from '../../../../store';
160:	dynamic_dependencies() {
161-		return Array.from(this.dependencies).filter(name => {
162-			if (this.template_scope.is_let(name)) return true;
163-			if (name === '$$props') return true;
164-
165-			const variable = this.component.var_lookup.get(name);
166-			return is_dynamic(variable);
167-		});
168-	}
169-
170-	// TODO move this into a render-dom wrapper?
171-	manipulate(block?: Block) {
172-		// TODO ideally we wouldn't end up calling this method
173-		// multiple times
174-		if (this.manipulated) return this.manipulated;
175-
176-		const {
177-			component,
178-			declarations,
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
created compiler.js in 985ms

> svelte@3.13.0-alpha.0 tsd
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


  2453 passing (13s)
  39 pending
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

**Solver note**

~~~
The bug is that `render_compound_with_outros` lacks the empty-dependencies guard its sibling `render_compound` has. I'm writing tests for both reported forms and the related cases first.


~~~

#### 5. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/main.svelte",
 "content": "<script>\n\timport { writable } from 'svelte/store';\n\timport Baz from './Baz.svelte';\n\n\texport const foo = writable(true);\n\n\tconst bar = () => true;\n</script>\n\n{#if $foo}\n{:else if bar()}\n\t<Baz/>\n{/if}\n"
}
~~~

**Result 5**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/Baz.svelte",
 "content": "<p>baz</p>\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/Baz.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/_config.js",
 "content": "export default {\n\thtml: '',\n\n\tasync test({ assert, component, target }) {\n\t\tawait component.foo.set(false);\n\t\tassert.htmlEqual(target.innerHTML, '<p>baz</p>');\n\n\t\tawait component.foo.set(true);\n\t\tassert.htmlEqual(target.innerHTML, '');\n\n\t\tawait component.foo.set(false);\n\t\tassert.htmlEqual(target.innerHTML, '<p>baz</p>');\n\t}\n};\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-and-outros/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/main.svelte",
 "content": "<script>\n\timport { writable } from 'svelte/store';\n\timport Baz from './Baz.svelte';\n\n\texport const foo = writable(true);\n\n\tconst bar = () => true;\n</script>\n\n{#if $foo}\n{:else}\n\t{#if bar()}\n\t\t<Baz/>\n\t{/if}\n{/if}\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/Baz.svelte",
 "content": "<p>baz</p>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/Baz.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/_config.js",
 "content": "export default {\n\thtml: '',\n\n\tasync test({ assert, component, target }) {\n\t\tawait component.foo.set(false);\n\t\tassert.htmlEqual(target.innerHTML, '<p>baz</p>');\n\n\t\tawait component.foo.set(true);\n\t\tassert.htmlEqual(target.innerHTML, '');\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/main.svelte",
 "content": "<script>\n\timport Baz from './Baz.svelte';\n\n\texport let foo = false;\n\texport let name = 'x';\n\n\tconst no = () => false;\n\tconst is_dynamic = value => value === 'dynamic';\n</script>\n\n{#if no()}\n\t<Baz text=\"never\"/>\n{:else if foo}\n\t<Baz text=\"foo\"/>\n{:else if new Boolean(false).valueOf()}\n\t<Baz text=\"never\"/>\n{:else if is_dynamic(name)}\n\t<Baz text=\"dynamic\"/>\n{:else}\n\t<Baz text=\"else\"/>\n{/if}\n\n{#if foo}\n\tfoo\n{:else if no()}\n\tnever\n{:else if is_dynamic(name)}\n\tdynamic\n{:else}\n\telse\n{/if}\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/main.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/Baz.svelte",
 "content": "<script>\n\texport let text;\n</script>\n\n<p>{text}</p>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/Baz.svelte. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js",
 "content": "export default {\n\thtml: '<p>else</p> else',\n\n\ttest({ assert, component, target }) {\n\t\tcomponent.name = 'dynamic';\n\t\tassert.htmlEqual(target.innerHTML, '<p>dynamic</p> dynamic');\n\n\t\tcomponent.foo = true;\n\t\tassert.htmlEqual(target.innerHTML, '<p>foo</p> foo');\n\n\t\tcomponent.$set({ foo: false, name: 'x' });\n\t\tassert.htmlEqual(target.innerHTML, '<p>else</p> else');\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. bash

~~~
cd /testbed; npx mocha --opts mocha.opts -g "if-block" 2>&1 | grep -A200 "passing" | head -90; sed -n 80,195p src/compiler/compile/render_dom/wrappers/Slot.ts; sed -n 60,100p src/compiler/compile/render_dom/wrappers/Title.ts; sed -n 465,480p src/compiler/compile/render_dom/wrappers/EachBlock.ts; sed -n 290,310p src/compiler/compile/render_dom/wrappers/InlineComponent/index.ts
~~~

**Result 14**

~~~
exit code 0, 4.4s
  118 passing (2s)
  6 failing

  1) runtime
       if-block-static-with-elseif-and-outros :
     TypeError: Reduce of empty array with no initial value
      at Array.reduce (<anonymous>)
      at changed (compiler.js:6719:4)
      at /testbed/compiler.js:9961:54
      at Array.map (<anonymous>)
      at IfBlockWrapper.render_compound_with_outros (compiler.js:9959:23)
      at IfBlockWrapper.render (compiler.js:9772:10)
      at FragmentWrapper.render (compiler.js:11463:18)
      at new Renderer (compiler.js:11522:17)
      at dom (compiler.js:11802:19)
      at compile (compiler.js:17771:6)
      at Object.require.extensions..svelte (test/runtime/index.js:39:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.js:115:13

  cmd-click: test/runtime/samples/if-block-static-with-elseif-and-outros/main.svelte

  2) runtime
       if-block-static-with-elseif-and-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:63:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime
       if-block-static-with-elseif-else-and-outros :
     TypeError: Reduce of empty array with no initial value
      at Array.reduce (<anonymous>)
      at changed (compiler.js:6719:4)
      at /testbed/compiler.js:9961:54
      at Array.map (<anonymous>)
      at IfBlockWrapper.render_compound_with_outros (compiler.js:9959:23)
      at IfBlockWrapper.render (compiler.js:9772:10)
      at FragmentWrapper.render (compiler.js:11463:18)
      at new Renderer (compiler.js:11522:17)
      at dom (compiler.js:11802:19)
      at compile (compiler.js:17771:6)
      at Object.require.extensions..svelte (test/runtime/index.js:39:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.js:115:13

  cmd-click: test/runtime/samples/if-block-static-with-elseif-else-and-outros/main.svelte

  4) runtime
       if-block-static-with-elseif-else-and-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:63:11)
      at processImmediate (node:internal/timers:466:21)

  5) runtime
       if-block-static-with-nested-if-in-else-and-outros :
     TypeError: Reduce of empty array with no initial value
      at Array.reduce (<anonymous>)
      at changed (compiler.js:6719:4)
      at /testbed/compiler.js:9961:54
      at Array.map (<anonymous>)
      at IfBlockWrapper.render_compound_with_outros (compiler.js:9959:23)
      at IfBlockWrapper.render (compiler.js:9772:10)
      at FragmentWrapper.render (compiler.js:11463:18)
      at new Renderer (compiler.js:11522:17)
      at dom (compiler.js:11802:19)
      at compile (compiler.js:17771:6)
      at Object.require.extensions..svelte (test/runtime/index.js:39:29)
      at Module.load (node:internal/modules/cjs/loader:1076:32)
      at Function.Module._load (node:internal/modules/cjs/loader:911:12)
      at Module.require (node:internal/modules/cjs/loader:1100:19)
      at require (node:internal/modules/cjs/helpers:119:18)
      at /testbed/test/runtime/index.js:115:13

  cmd-click: test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/main.svelte

  6) runtime
       if-block-static-with-nested-if-in-else-and-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:63:11)
      at processImmediate (node:internal/timers:466:21)



						(chunk as Expression).dependencies.forEach(name => {
							const variable = renderer.component.var_lookup.get(name);
							if (variable && !variable.hoistable) dependencies.add(name);
						});
					}
				});

				const dynamic_dependencies = Array.from(attribute.dependencies).filter(name => {
					if (this.node.scope.is_let(name)) return true;
					const variable = renderer.component.var_lookup.get(name);
					return is_dynamic(variable);
				});

				if (dynamic_dependencies.length > 0) {
					const expression = dynamic_dependencies
						.map(name => ({ type: 'Identifier', name } as any))
						.reduce((lhs, rhs) => x`${lhs} || ${rhs}`);

					changes.properties.push(p`${attribute.name}: ${expression}`);
				}
			});

			const arg = dependencies.size > 0 && {
				type: 'ObjectPattern',
				properties: Array.from(dependencies).map(name => p`${name}`)
			};

			renderer.blocks.push(b`
				const ${get_slot_changes} = (${arg}) => (${changes});
				const ${get_slot_context} = (${arg}) => (${context});
			`);
		} else {
			get_slot_changes = 'null';
			get_slot_context = 'null';
		}

		const slot = block.get_unique_name(`${sanitize(slot_name)}_slot`);
		const slot_definition = block.get_unique_name(`${sanitize(slot_name)}_slot_template`);

		block.chunks.init.push(b`
			const ${slot_definition} = #ctx.$$slots.${slot_name};
			const ${slot} = @create_slot(${slot_definition}, #ctx, ${get_slot_context});
		`);

		// TODO this is a dreadful hack! Should probably make this nicer
		const { create, claim, hydrate, mount, update, destroy } = block.chunks;

		block.chunks.create = [];
		block.chunks.claim = [];
		block.chunks.hydrate = [];
		block.chunks.mount = [];
		block.chunks.update = [];
		block.chunks.destroy = [];

		const listeners = block.event_listeners;
		block.event_listeners = [];
		this.fragment.render(block, parent_node, parent_nodes);
		block.render_listeners(`_${slot.name}`);
		block.event_listeners = listeners;

		if (block.chunks.create) create.push(b`if (!${slot}) { ${block.chunks.create} }`);
		if (block.chunks.claim) claim.push(b`if (!${slot}) { ${block.chunks.claim} }`);
		if (block.chunks.hydrate) hydrate.push(b`if (!${slot}) { ${block.chunks.hydrate} }`);
		if (block.chunks.mount) mount.push(b`if (!${slot}) { ${block.chunks.mount} }`);
		if (block.chunks.update) update.push(b`if (!${slot}) { ${block.chunks.update} }`);
		if (block.chunks.destroy) destroy.push(b`if (!${slot}) { ${block.chunks.destroy} }`);

		block.chunks.create = create;
		block.chunks.claim = claim;
		block.chunks.hydrate = hydrate;
		block.chunks.mount = mount;
		block.chunks.update = update;
		block.chunks.destroy = destroy;

		block.chunks.create.push(
			b`if (${slot}) ${slot}.c();`
		);

		block.chunks.claim.push(
			b`if (${slot}) ${slot}.l(${parent_nodes});`
		);

		block.chunks.mount.push(b`
			if (${slot}) {
				${slot}.m(${parent_node || '#target'}, ${parent_node ? 'null' : 'anchor'});
			}
		`);

		block.chunks.intro.push(
			b`@transition_in(${slot}, #local);`
		);

		block.chunks.outro.push(
			b`@transition_out(${slot}, #local);`
		);

		const dynamic_dependencies = Array.from(this.dependencies).filter(name => {
			if (name === '$$scope') return true;
			if (this.node.scope.is_let(name)) return true;
			const variable = renderer.component.var_lookup.get(name);
			return is_dynamic(variable);
		});

		block.chunks.update.push(b`
			if (${slot} && ${slot}.p && ${changed(dynamic_dependencies)}) {
				${slot}.p(
					@get_slot_changes(${slot_definition}, #ctx, #changed, ${get_slot_changes}),
					@get_slot_context(${slot_definition}, #ctx, ${get_slot_context})
				);
			}
		`);

		block.chunks.destroy.push(
			b`if (${slot}) ${slot}.d(detaching);`
		);
	}
			}

			const last = this.node.should_cache && block.get_unique_name(
				`title_value`
			);

			if (this.node.should_cache) block.add_variable(last);

			const init = this.node.should_cache ? x`${last} = ${value}` : value;

			block.chunks.init.push(
				b`@_document.title = ${init};`
			);

			const updater = b`@_document.title = ${this.node.should_cache ? last : value};`;

			if (all_dependencies.size) {
				const dependencies = Array.from(all_dependencies);

				let condition = changed(dependencies);

				if (block.has_outros) {
					condition = x`!#current || ${condition}`;
				}

				if (this.node.should_cache) {
					condition = x`${condition} && (${last} !== (${last} = ${value}))`;
				}

				block.chunks.update.push(b`
					if (${condition}) {
						${updater}
					}`);
			}
		} else {
			const value = this.node.children.length > 0
				? string_literal((this.node.children[0] as Text).data)
				: x`""`;

			block.chunks.hydrate.push(b`@_document.title = ${value};`);
		}
		block.chunks.mount.push(b`
			for (let #i = 0; #i < ${view_length}; #i += 1) {
				${iterations}[#i].m(${initial_mount_node}, ${initial_anchor_node});
			}
		`);

		const all_dependencies = new Set(this.block.dependencies);
		const { dependencies } = this.node.expression;
		dependencies.forEach((dependency: string) => {
			all_dependencies.add(dependency);
		});

		if (all_dependencies.size) {
			const has_transitions = !!(this.block.has_intro_method || this.block.has_outro_method);

			const for_loop_body = this.block.has_update_method

			const snippet = binding.expression.manipulate(block);

			statements.push(b`
				if (${snippet} !== void 0) {
					${props}.${binding.name} = ${snippet};
				}`
			);

			updates.push(b`
				if (!${updating} && ${changed(Array.from(binding.expression.dependencies))}) {
					${name_changes}.${binding.name} = ${snippet};
				}
			`);

			const contextual_dependencies = Array.from(binding.expression.contextual_dependencies);
			const dependencies = Array.from(binding.expression.dependencies);

			let lhs = binding.raw_expression;

			if (binding.is_contextual && binding.expression.node.type === 'Identifier') {

~~~

**Solver note**

~~~
The tests now fail with the issue's bug, since the empty `changed()` throws in the compiler. The other callers are guarded, so I'm applying the sibling's rule here.


~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/compiler/compile/render_dom/wrappers/IfBlock.ts",
 "old": "\t\t\t\t\t\t${snippet && b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`}\n",
 "new": "\t\t\t\t\t\t${snippet && (\n\t\t\t\t\t\t\tdependencies.length > 0\n\t\t\t\t\t\t\t\t? b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`\n\t\t\t\t\t\t\t\t: b`if (${condition} == null) ${condition} = !!(${snippet})`\n\t\t\t\t\t\t)}\n"
}
~~~

**Result 15**

~~~
Edited /testbed/src/compiler/compile/render_dom/wrappers/IfBlock.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/CHANGELOG.md",
 "old": "* Flush changes in newly attached block",
 "new": "* Fix generating malformed code for `{#if}` blocks with outros where an `{:else if}` condition has no dynamic dependencies\n* Flush changes in newly attached block"
}
~~~

**Result 16**

~~~
Edited /testbed/CHANGELOG.md (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i \"error\"; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\" | head -60\ncat > /tmp/t.js <<'E'\nconst {compile}=require('/testbed/compiler.js');\nfor (const s of ['{#if $foo}\\n{:else}\\n\\t{#if bar()}\\n\\t\\t<Baz/>\\n\\t{/if}\\n{/if}','{#if $foo}\\n{:else if bar()}\\n\\t<Baz/>\\n{/if}'])\n for (const pre of ['', '<script>import {foo,bar} from \"./x\"; import Baz from \"./Baz.svelte\";</script>\\n'])\n  try { console.log(compile(pre+s).js.code.match(/function select_block_type[\\s\\S]*?\\n\\t}/)[0]) } catch(e){console.log(e.message)}\nE\nnode /tmp/t.js; git status --short",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
exit code 0, 33.6s
  2460 passing (18s)
  39 pending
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

  3) runtime
       if-block-static-with-elseif-else-and-outros :

      AssertionError [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<p>foo</p>\nfoo'

should loosely deep-equal

'<p>else</p>\nelse'
      + expected - actual

      -<p>foo</p>
      -foo
      +<p>else</p>
      +else

      at Function.assert.htmlEqual (test/helpers.js:142:10)
      at Object.test (test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js:12:10)
      at /testbed/test/runtime/index.js:163:37

  cmd-click: test/runtime/samples/if-block-static-with-elseif-else-and-outros/main.svelte

  4) runtime
       if-block-static-with-elseif-else-and-outros (with hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:63:11)
      at processImmediate (node:internal/timers:466:21)



function select_block_type(changed, ctx) {
		if (ctx.$foo) return 0;
		if (show_if == null) show_if = !!bar();
		if (show_if) return 1;
		return -1;
	}
function select_block_type(changed, ctx) {
		if (ctx.$foo) return 0;
		if (show_if == null) show_if = !!bar();
		if (show_if) return 1;
		return -1;
	}
function select_block_type(changed, ctx) {
		if (ctx.$foo) return 0;
		if (show_if == null) show_if = !!bar();
		if (show_if) return 1;
		return -1;
	}
function select_block_type(changed, ctx) {
		if (ctx.$foo) return 0;
		if (show_if == null) show_if = !!bar();
		if (show_if) return 1;
		return -1;
	}
 M CHANGELOG.md
 M package-lock.json
 M package.json
 M src/compiler/compile/render_dom/wrappers/IfBlock.ts
?? test/runtime/samples/if-block-static-with-elseif-and-outros/
?? test/runtime/samples/if-block-static-with-elseif-else-and-outros/
?? test/runtime/samples/if-block-static-with-nested-if-in-else-and-outros/

~~~

**Assistant**

~~~
The remaining new failure is a mistake in my test: `$set` flushes asynchronously, unlike the property setters, and I didn't wait for it. I'll fix the test.
~~~

#### 18. edit

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js",
 "old": "\ttest({ assert",
 "new": "\tasync test({ assert"
}
~~~

**Result 18**

~~~
Edited /testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "/testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js",
 "old": "\t\tcomponent.$set(",
 "new": "\t\tawait component.$set("
}
~~~

**Result 19**

~~~
Edited /testbed/test/runtime/samples/if-block-static-with-elseif-else-and-outros/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts 2>&1 | grep -A60 \"passing\" | grep -A3 \"passing\\|^  [0-9])\"; git diff src CHANGELOG.md",
 "timeout_s": 600
}
~~~

**Result 20**

~~~
exit code 0, 28.4s
  2462 passing (25s)
  39 pending
  2 failing

  1) custom-elements
       "before all" hook for "custom-method":
     Error: Failed to launch chrome!
/testbed/node_modules/puppeteer/.local-chromium/linux-674921/chrome-linux/chrome: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory
--
  2) custom-elements
       "after all" hook for "props":
     TypeError: Cannot read properties of undefined (reading 'close')
      at Context.<anonymous> (test/custom-elements/index.js:53:17)
diff --git a/CHANGELOG.md b/CHANGELOG.md
index c2611da7..31ee516a 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -12,6 +12,7 @@
 * Add `location` as a known global ([#3619](https://github.com/sveltejs/svelte/pull/3619))
 * Support `{#await}` with `{:catch}` but no `{:then}` ([#3623](https://github.com/sveltejs/svelte/issues/3623))
 * Fix tracking of dependencies of compound assignments in reactive statements ([#3634](https://github.com/sveltejs/svelte/issues/3634))
+* Fix generating malformed code for `{#if}` blocks with outros where an `{:else if}` condition has no dynamic dependencies
 * Flush changes in newly attached block when using `{#await}` ([#3660](https://github.com/sveltejs/svelte/issues/3660))
 * Throw exception immediately when calling `createEventDispatcher()` after component instantiation ([#3667](https://github.com/sveltejs/svelte/pull/3667))
 * Fix globals shadowing contextual template scope ([#3674](https://github.com/sveltejs/svelte/issues/3674))
diff --git a/src/compiler/compile/render_dom/wrappers/IfBlock.ts b/src/compiler/compile/render_dom/wrappers/IfBlock.ts
index c54994a3..769f3db0 100644
--- a/src/compiler/compile/render_dom/wrappers/IfBlock.ts
+++ b/src/compiler/compile/render_dom/wrappers/IfBlock.ts
@@ -388,7 +388,11 @@ export default class IfBlockWrapper extends Wrapper {
                    function ${select_block_type}(#changed, #ctx) {
                        ${this.branches.map(({ dependencies, condition, snippet }, i) => condition
                        ? b`
-						${snippet && b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`}
+						${snippet && (
+							dependencies.length > 0
+								? b`if ((${condition} == null) || ${changed(dependencies)}) ${condition} = !!(${snippet})`
+								: b`if (${condition} == null) ${condition} = !!(${snippet})`
+						)}
                        if (${condition}) return ${i};`
                        : b`return ${i};`)}
                        ${!has_else && b`return -1;`}

~~~

**Assistant**

~~~
Both snippets from the issue now compile to valid code that switches correctly when `$foo` changes. The full suite passes apart from two `custom-elements` failures. Those were there before my change: Chrome can't launch in this container because a system library is missing.

**Cause:** the bug needs three things together:
- an `{#if}` chain whose branches contain components or transitions
- at least one condition that can change, like `$foo`
- another condition that calls a function but depends on nothing that can change, like `bar()`

For that last condition, the compiler still generated a "has a dependency changed?" check with nothing in it, giving `|| )`. On the current code it no longer got that far: the compiler crashed with `Reduce of empty array with no initial value`.

**Fix:** in `src/compiler/compile/render_dom/wrappers/IfBlock.ts`, a condition like this is now evaluated once and remembered: `if (show_if == null) show_if = !!bar();`. If-blocks without components or transitions already worked this way. I also added a changelog line, without an issue link because the report doesn't give its number.

**Tests:** I added three runtime samples, all of which failed before the fix:
- the issue's `{:else if bar()}` form
- the issue's nested `{:else}{#if bar()}` form
- a longer chain mixing fixed and changing conditions, including `new` expressions and a final `{:else}`

**Possible separate bug:** from reading the generated code, a cached condition that does have dependencies could go stale. This would happen if its dependency changes while an earlier branch is active, because the check is skipped at that point. I haven't reproduced it, and I left it alone because it's outside this issue.
~~~

Session completed.
