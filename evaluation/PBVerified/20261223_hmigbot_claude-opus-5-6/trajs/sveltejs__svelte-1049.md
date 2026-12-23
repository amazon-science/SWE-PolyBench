# sveltejs__svelte-1049

Local evaluation result: resolved.

Submitted patch SHA-256: `66d58b53ae5e61ffdc83c12c9c4691ce2b50f9cd892f2a4002be288ed1beed41`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -50; cat src/generators/nodes/AwaitBlock.ts; ls test/runtime/samples | grep -i await; grep -rn "listNames\|indexNames" src --include=*.ts
~~~

**Result 1**

~~~
exit code 0, 0.5s
831cc411 Merge pull request #1048 from sveltejs/gh-1022
db646945 Merge pull request #1047 from sveltejs/gh-1040
6d9abe22 reenable tests
2120a819 boy do i feel stupid. fixes #1022
7a8e1777 create initial data for dynamic components in correct place - fixes #1040
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.49.2",
  "description": "The magical disappearing UI framework",
  "main": "compiler/svelte.js",
  "files": [
    "compiler",
    "ssr",
    "shared.js",
    "store.js",
    "store.umd.js",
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
    "build": "node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js",
    "prepare": "npm run build",
    "dev": "node src/shared/_build.js && rollup -c -w",
    "pretest": "npm run build",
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
    "@types/mocha": "^2.2.41",
    "@types/node": "^8.0.17",
    "acorn": "^5.1.1",
    "acorn-dynamic-import": "^2.0.2",
    "chalk": "^2.0.1",
import deindent from '../../utils/deindent';
import Node from './shared/Node';
import { DomGenerator } from '../dom/index';
import Block from '../dom/Block';
import PendingBlock from './PendingBlock';
import ThenBlock from './ThenBlock';
import CatchBlock from './CatchBlock';
import createDebuggingComment from '../../utils/createDebuggingComment';

export default class AwaitBlock extends Node {
	value: string;
	error: string;
	expression: Node;

	pending: PendingBlock;
	then: ThenBlock;
	catch: CatchBlock;

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.var = block.getUniqueName('await_block');
		block.addDependencies(this.metadata.dependencies);

		let dynamic = false;

		[
			['pending', null],
			['then', this.value],
			['catch', this.error]
		].forEach(([status, arg]) => {
			const child = this[status];

			const context = block.getUniqueName(arg || '_');
			const contexts = new Map(block.contexts);
			contexts.set(arg, context);

			child.block = block.child({
				comment: createDebuggingComment(child, this.generator),
				name: this.generator.getUniqueName(`create_${status}_block`),
				params: block.params.concat(context),
				context,
				contexts
			});

			child.initChildren(child.block, stripWhitespace, nextSibling);
			this.generator.blocks.push(child.block);

			if (child.block.dependencies.size > 0) {
				dynamic = true;
				block.addDependencies(child.block.dependencies);
			}
		});

		this.pending.block.hasUpdateMethod = dynamic;
		this.then.block.hasUpdateMethod = dynamic;
		this.catch.block.hasUpdateMethod = dynamic;
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const name = this.var;

		const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);
		const updateMountNode = this.getUpdateMountNode(anchor);

		const params = block.params.join(', ');

		block.contextualise(this.expression);
		const { snippet } = this.metadata;

		const promise = block.getUniqueName(`promise`);
		const resolved = block.getUniqueName(`resolved`);
		const await_block = block.getUniqueName(`await_block`);
		const await_block_type = block.getUniqueName(`await_block_type`);
		const token = block.getUniqueName(`token`);
		const await_token = block.getUniqueName(`await_token`);
		const handle_promise = block.getUniqueName(`handle_promise`);
		const replace_await_block = block.getUniqueName(`replace_await_block`);
		const old_block = block.getUniqueName(`old_block`);
		const value = block.getUniqueName(`value`);
		const error = block.getUniqueName(`error`);
		const create_pending_block = this.pending.block.name;
		const create_then_block = this.then.block.name;
		const create_catch_block = this.catch.block.name;

		block.addVariable(await_block);
		block.addVariable(await_block_type);
		block.addVariable(await_token);
		block.addVariable(promise);
		block.addVariable(resolved);

		block.builders.init.addBlock(deindent`
			function ${replace_await_block}(${token}, type, ${value}, ${params}) {
				if (${token} !== ${await_token}) return;

				var ${old_block} = ${await_block};
				${await_block} = (${await_block_type} = type)(${params}, ${resolved} = ${value}, #component);

				if (${old_block}) {
					${old_block}.u();
					${old_block}.d();
					${await_block}.c();
					${await_block}.m(${updateMountNode}, ${anchor});
				}
			}

			function ${handle_promise}(${promise}, ${params}) {
				var ${token} = ${await_token} = {};

				if (@isPromise(${promise})) {
					${promise}.then(function(${value}) {
						${replace_await_block}(${token}, ${create_then_block}, ${value}, ${params});
					}, function (${error}) {
						${replace_await_block}(${token}, ${create_catch_block}, ${error}, ${params});
					});

					// if we previously had a then/catch block, destroy it
					if (${await_block_type} !== ${create_pending_block}) {
						${replace_await_block}(${token}, ${create_pending_block}, null, ${params});
						return true;
					}
				} else {
					${resolved} = ${promise};
					if (${await_block_type} !== ${create_then_block}) {
						${replace_await_block}(${token}, ${create_then_block}, ${resolved}, ${params});
						return true;
					}
				}
			}

			${handle_promise}(${promise} = ${snippet}, ${params});
		`);

		block.builders.create.addBlock(deindent`
			${await_block}.c();
		`);

		if (parentNodes) {
			block.builders.claim.addBlock(deindent`
				${await_block}.l(${parentNodes});
			`);
		}

		const initialMountNode = parentNode || '#target';
		const anchorNode = parentNode ? 'null' : 'anchor';

		block.builders.mount.addBlock(deindent`
			${await_block}.m(${initialMountNode}, ${anchorNode});
		`);

		const conditions = [];
		if (this.metadata.dependencies) {
			conditions.push(
				`(${this.metadata.dependencies.map(dep => `'${dep}' in changed`).join(' || ')})`
			);
		}

		conditions.push(
			`${promise} !== (${promise} = ${snippet})`,
			`${handle_promise}(${promise}, ${params})`
		);

		if (this.pending.block.hasUpdateMethod) {
			block.builders.update.addBlock(deindent`
				if (${conditions.join(' && ')}) {
					// nothing
				} else {
					${await_block}.p(changed, ${params}, ${resolved});
				}
			`);
		} else {
			block.builders.update.addBlock(deindent`
				if (${conditions.join(' && ')}) {
					${await_block}.c();
					${await_block}.m(${anchor}.parentNode, ${anchor});
				}
			`);
		}

		block.builders.unmount.addBlock(deindent`
			${await_block}.u();
		`);

		block.builders.destroy.addBlock(deindent`
			${await_token} = null;
			${await_block}.d();
		`);

		[this.pending, this.then, this.catch].forEach(status => {
			status.children.forEach(child => {
				child.build(status.block, null,'nodes');
			});
		});
	}
}await-then-catch
await-then-catch-anchor
await-then-catch-if
await-then-catch-in-slot
await-then-catch-multiple
await-then-catch-non-promise
await-then-shorthand
src/generators/dom/Block.ts:20:	indexNames?: Map<string, string>;
src/generators/dom/Block.ts:21:	listNames?: Map<string, string>;
src/generators/dom/Block.ts:43:	indexNames: Map<string, string>;
src/generators/dom/Block.ts:44:	listNames: Map<string, string>;
src/generators/dom/Block.ts:91:		this.indexNames = options.indexNames;
src/generators/dom/Block.ts:92:		this.listNames = options.listNames;
src/generators/nodes/EachBlock.ts:36:		const indexNames = new Map(block.indexNames);
src/generators/nodes/EachBlock.ts:39:		indexNames.set(this.context, indexName);
src/generators/nodes/EachBlock.ts:41:		const listNames = new Map(block.listNames);
src/generators/nodes/EachBlock.ts:47:		listNames.set(this.context, listName);
src/generators/nodes/EachBlock.ts:78:			indexNames,
src/generators/nodes/EachBlock.ts:79:			listNames,
src/generators/nodes/Fragment.ts:20:			indexNames: new Map(),
src/generators/nodes/Fragment.ts:21:			listNames: new Map(),
src/generators/nodes/Binding.ts:172:		const list = `context.${block.listNames.get(name)}`;
src/generators/nodes/Binding.ts:173:		const index = `context.${block.indexNames.get(name)}`;
src/generators/nodes/Component.ts:158:							var list = ${name_context}.${block.listNames.get(key)};
src/generators/nodes/Component.ts:159:							var index = ${name_context}.${block.indexNames.get(key)};
src/generators/nodes/Component.ts:390:					const listName = block.listNames.get(contextName);
src/generators/nodes/Component.ts:391:					const indexName = block.indexNames.get(contextName);
src/generators/nodes/Component.ts:401:					const listName = block.listNames.get(contextName);
src/generators/nodes/Component.ts:402:					const indexName = block.indexNames.get(contextName);
src/generators/nodes/Component.ts:503:		obj = block.listNames.get(name);
src/generators/nodes/Component.ts:504:		prop = block.indexNames.get(name);
src/generators/nodes/Component.ts:550:			const listName = block.listNames.get(name);
src/generators/nodes/Component.ts:551:			const indexName = block.indexNames.get(name);
src/generators/nodes/Element.ts:290:				const listName = block.listNames.get(name);
src/generators/nodes/Element.ts:291:				const indexName = block.indexNames.get(name);
src/generators/nodes/Element.ts:376:				const listName = block.listNames.get(contextName);
src/generators/nodes/Element.ts:377:				const indexName = block.indexNames.get(contextName);

~~~

#### 2. bash

~~~
cd /testbed; cat src/generators/dom/Block.ts src/generators/nodes/EventHandler.ts; cat src/generators/nodes/EachBlock.ts | head -330; grep -n "contexts\|contextTypes" -r src --include=*.ts
~~~

**Result 2**

~~~
exit code 0, 0.3s
import CodeBuilder from '../../utils/CodeBuilder';
import deindent from '../../utils/deindent';
import { escape } from '../../utils/stringify';
import { DomGenerator } from './index';
import { Node } from '../../interfaces';
import shared from './shared';

export interface BlockOptions {
	name: string;
	generator?: DomGenerator;
	expression?: Node;
	context?: string;
	destructuredContexts?: string[];
	comment?: string;
	key?: string;
	contexts?: Map<string, string>;
	indexes?: Map<string, string>;
	changeableIndexes?: Map<string, boolean>;
	params?: string[];
	indexNames?: Map<string, string>;
	listNames?: Map<string, string>;
	indexName?: string;
	listName?: string;
	dependencies?: Set<string>;
}

export default class Block {
	generator: DomGenerator;
	name: string;
	expression: Node;
	context: string;
	destructuredContexts?: string[];
	comment?: string;

	key: string;
	first: string;

	contexts: Map<string, string>;
	indexes: Map<string, string>;
	changeableIndexes: Map<string, boolean>;
	dependencies: Set<string>;
	params: string[];
	indexNames: Map<string, string>;
	listNames: Map<string, string>;
	indexName: string;
	listName: string;

	builders: {
		init: CodeBuilder;
		create: CodeBuilder;
		claim: CodeBuilder;
		hydrate: CodeBuilder;
		mount: CodeBuilder;
		intro: CodeBuilder;
		update: CodeBuilder;
		outro: CodeBuilder;
		unmount: CodeBuilder;
		detachRaw: CodeBuilder;
		destroy: CodeBuilder;
	};

	hasIntroMethod: boolean;
	hasOutroMethod: boolean;
	outros: number;

	aliases: Map<string, string>;
	variables: Map<string, string>;
	getUniqueName: (name: string) => string;

	hasUpdateMethod: boolean;
	autofocus: string;

	constructor(options: BlockOptions) {
		this.generator = options.generator;
		this.name = options.name;
		this.expression = options.expression;
		this.context = options.context;
		this.destructuredContexts = options.destructuredContexts;
		this.comment = options.comment;

		// for keyed each blocks
		this.key = options.key;
		this.first = null;

		this.contexts = options.contexts;
		this.indexes = options.indexes;
		this.changeableIndexes = options.changeableIndexes;
		this.dependencies = new Set();

		this.params = options.params;
		this.indexNames = options.indexNames;
		this.listNames = options.listNames;

		this.listName = options.listName;

		this.builders = {
			init: new CodeBuilder(),
			create: new CodeBuilder(),
			claim: new CodeBuilder(),
			hydrate: new CodeBuilder(),
			mount: new CodeBuilder(),
			intro: new CodeBuilder(),
			update: new CodeBuilder(),
			outro: new CodeBuilder(),
			unmount: new CodeBuilder(),
			detachRaw: new CodeBuilder(),
			destroy: new CodeBuilder(),
		};

		this.hasIntroMethod = false; // a block could have an intro method but not intro transitions, e.g. if a sibling block has intros
		this.hasOutroMethod = false;
		this.outros = 0;

		this.aliases = new Map();
		this.variables = new Map();
		this.getUniqueName = this.generator.getUniqueNameMaker(options.params);

		this.hasUpdateMethod = false; // determined later
	}

	addDependencies(dependencies: string[]) {
		dependencies.forEach(dependency => {
			this.dependencies.add(dependency);
		});
	}

	addElement(
		name: string,
		renderStatement: string,
		claimStatement: string,
		parentNode: string
	) {
		this.addVariable(name);
		this.builders.create.addLine(`${name} = ${renderStatement};`);
		this.builders.claim.addLine(`${name} = ${claimStatement || renderStatement};`);

		if (parentNode) {
			this.builders.mount.addLine(`@appendNode(${name}, ${parentNode});`);
			if (parentNode === 'document.head') this.builders.unmount.addLine(`@detachNode(${name});`);
		} else {
			this.builders.mount.addLine(`@insertNode(${name}, #target, anchor);`);
			this.builders.unmount.addLine(`@detachNode(${name});`);
		}
	}

	addVariable(name: string, init?: string) {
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
		return new Block(Object.assign({}, this, options, { parent: this }));
	}

	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
	}

	toString() {
		let introing;
		const hasIntros = !this.builders.intro.isEmpty();
		if (hasIntros) {
			introing = this.getUniqueName('introing');
			this.addVariable(introing);
		}

		let outroing;
		const hasOutros = !this.builders.outro.isEmpty();
		if (hasOutros) {
			outroing = this.alias('outroing');
			this.addVariable(outroing);
		}

		if (this.autofocus) {
			this.builders.mount.addLine(`${this.autofocus}.focus();`);
		}

		// minor hack – we need to ensure that any {{{triples}}} are detached first
		this.builders.unmount.addBlockAtStart(this.builders.detachRaw.toString());

		const properties = new CodeBuilder();

		let localKey;
		if (this.key) {
			localKey = this.getUniqueName('key');
			properties.addBlock(`key: ${localKey},`);
		}

		if (this.first) {
			properties.addBlock(`first: null,`);
			this.builders.hydrate.addLine(`this.first = ${this.first};`);
		}

		if (this.builders.create.isEmpty() && this.builders.hydrate.isEmpty()) {
			properties.addBlock(`c: @noop,`);
		} else {
			properties.addBlock(deindent`
				c: function create() {
					${this.builders.create}
					${!this.builders.hydrate.isEmpty() && `this.h();`}
				},
			`);
		}

		if (this.generator.hydratable) {
			if (this.builders.claim.isEmpty() && this.builders.hydrate.isEmpty()) {
				properties.addBlock(`l: @noop,`);
			} else {
				properties.addBlock(deindent`
					l: function claim(nodes) {
						${this.builders.claim}
						${!this.builders.hydrate.isEmpty() && `this.h();`}
					},
				`);
			}
		}


...[5552 characters omitted]...
g
			);
			this.else.block.hasUpdateMethod = this.else.block.dependencies.size > 0;
		}
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;

		const each = this.var;

		const create_each_block = this.block.name;
		const each_block_value = this.block.listName;
		const iterations = this.iterations;
		const params = block.params.join(', ');

		const needsAnchor = this.next ? !this.next.isDomNode() : !parentNode || !this.parent.isDomNode();
		const anchor = needsAnchor
			? block.getUniqueName(`${each}_anchor`)
			: (this.next && this.next.var) || 'null';

		// hack the sourcemap, so that if data is missing the bug
		// is easy to find
		let c = this.start + 3;
		while (generator.source[c] !== 'e') c += 1;
		generator.code.overwrite(c, c + 4, 'length');
		const length = `[✂${c}-${c+4}✂]`;

		const mountOrIntro = this.block.hasIntroMethod ? 'i' : 'm';
		const vars = {
			each,
			create_each_block,
			each_block_value,
			length,
			iterations,
			params,
			anchor,
			mountOrIntro,
		};

		block.contextualise(this.expression);
		const { snippet } = this.metadata;

		block.builders.init.addLine(`var ${each_block_value} = ${snippet};`);

		if (this.key) {
			this.buildKeyed(block, parentNode, parentNodes, snippet, vars);
		} else {
			this.buildUnkeyed(block, parentNode, parentNodes, snippet, vars);
		}

		if (needsAnchor) {
			block.addElement(
				anchor,
				`@createComment()`,
				parentNodes && `@createComment()`,
				parentNode
			);
		}

		if (this.else) {
			const each_block_else = generator.getUniqueName(`${each}_else`);

			block.builders.init.addLine(`var ${each_block_else} = null;`);

			// TODO neaten this up... will end up with an empty line in the block
			block.builders.init.addBlock(deindent`
				if (!${each_block_value}.${length}) {
					${each_block_else} = ${this.else.block.name}(${params}, #component);
					${each_block_else}.c();
				}
			`);

			block.builders.mount.addBlock(deindent`
				if (${each_block_else}) {
					${each_block_else}.${mountOrIntro}(${parentNode || '#target'}, null);
				}
			`);

			const initialMountNode = parentNode || `${anchor}.parentNode`;

			if (this.else.block.hasUpdateMethod) {
				block.builders.update.addBlock(deindent`
					if (!${each_block_value}.${length} && ${each_block_else}) {
						${each_block_else}.p( changed, ${params} );
					} else if (!${each_block_value}.${length}) {
						${each_block_else} = ${this.else.block.name}(${params}, #component);
						${each_block_else}.c();
						${each_block_else}.${mountOrIntro}(${initialMountNode}, ${anchor});
					} else if (${each_block_else}) {
						${each_block_else}.u();
						${each_block_else}.d();
						${each_block_else} = null;
					}
				`);
			} else {
				block.builders.update.addBlock(deindent`
					if (${each_block_value}.${length}) {
						if (${each_block_else}) {
							${each_block_else}.u();
							${each_block_else}.d();
							${each_block_else} = null;
						}
					} else if (!${each_block_else}) {
						${each_block_else} = ${this.else.block.name}(${params}, #component);
						${each_block_else}.c();
						${each_block_else}.${mountOrIntro}(${initialMountNode}, ${anchor});
					}
				`);
			}

			block.builders.unmount.addLine(
				`if (${each_block_else}) ${each_block_else}.u()`
			);

			block.builders.destroy.addBlock(deindent`
				if (${each_block_else}) ${each_block_else}.d();
			`);
		}

		this.children.forEach((child: Node) => {
			child.build(this.block, null, 'nodes');
		});

		if (this.else) {
			this.else.children.forEach((child: Node) => {
				child.build(this.else.block, null, 'nodes');
			});
		}
	}

	buildKeyed(
		block: Block,
		parentNode: string,
		parentNodes: string,
		snippet: string,
		{
			each,
			create_each_block,
			each_block_value,
			length,
			params,
			anchor,
			mountOrIntro,
		}
	) {
		const key = block.getUniqueName('key');
		const lookup = block.getUniqueName(`${each}_lookup`);
		const iteration = block.getUniqueName(`${each}_iteration`);
		const head = block.getUniqueName(`${each}_head`);
		const last = block.getUniqueName(`${each}_last`);
		const expected = block.getUniqueName(`${each}_expected`);

		block.addVariable(lookup, `@blankObject()`);
		block.addVariable(head);
		block.addVariable(last);

		if (this.children[0].isDomNode()) {
			this.block.first = this.children[0].var;
		} else {
			this.block.first = this.block.getUniqueName('first');
			this.block.addElement(
				this.block.first,
				`@createComment()`,
				parentNodes && `@createComment()`,
				null
			);
		}

		block.builders.init.addBlock(deindent`
			for (var #i = 0; #i < ${each_block_value}.${length}; #i += 1) {
				var ${key} = ${each_block_value}[#i].${this.key};
				var ${iteration} = ${lookup}[${key}] = ${create_each_block}(${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component, ${key});

				if (${last}) ${last}.next = ${iteration};
				${iteration}.last = ${last};
				${last} = ${iteration};

				if (#i === 0) ${head} = ${iteration};
			}
		`);

		const initialMountNode = parentNode || '#target';
		const updateMountNode = this.getUpdateMountNode(anchor);
		const anchorNode = parentNode ? 'null' : 'anchor';

		block.builders.create.addBlock(deindent`
			var ${iteration} = ${head};
			while (${iteration}) {
				${iteration}.c();
				${iteration} = ${iteration}.next;
			}
		`);

		if (parentNodes) {
			block.builders.claim.addBlock(deindent`
				var ${iteration} = ${head};
				while (${iteration}) {
					${iteration}.l(${parentNodes});
					${iteration} = ${iteration}.next;
				}
			`);
		}

		block.builders.mount.addBlock(deindent`
			var ${iteration} = ${head};
			while (${iteration}) {
				${iteration}.${mountOrIntro}(${initialMountNode}, ${anchorNode});
				${iteration} = ${iteration}.next;
			}
		`);

		const dynamic = this.block.hasUpdateMethod;

		let destroy;
		if (this.block.hasOutroMethod) {
			const fn = block.getUniqueName(`${each}_outro`);
			block.builders.init.addBlock(deindent`
				function ${fn}(iteration) {
					iteration.o(function() {
						iteration.u();
						iteration.d();
						${lookup}[iteration.key] = null;
					});
				}
			`);

			destroy = deindent`
				while (${expected}) {
src/generators/Generator.ts:202:		contexts: Map<string, string>,
src/generators/Generator.ts:208:		contexts: Set<string>,
src/generators/Generator.ts:244:					} else if (contexts.has(name)) {
src/generators/Generator.ts:245:						const contextName = contexts.get(name);
src/generators/Generator.ts:291:			contexts: usedContexts,
src/generators/server-side-rendering/Block.ts:15:	contexts: Map<string, string>;
src/generators/server-side-rendering/Block.ts:47:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/server-side-rendering/index.ts:59:		contexts: new Map(),
src/generators/server-side-rendering/visitors/EachBlock.ts:19:	const contexts = new Map(block.contexts);
src/generators/server-side-rendering/visitors/EachBlock.ts:20:	contexts.set(node.context, node.context);
src/generators/server-side-rendering/visitors/EachBlock.ts:30:			contexts.set(node.destructuredContexts[i], `${node.context}[${i}]`);
src/generators/server-side-rendering/visitors/EachBlock.ts:36:		contexts,
src/generators/server-side-rendering/visitors/AwaitBlock.ts:16:	const contexts = new Map(block.contexts);
src/generators/server-side-rendering/visitors/AwaitBlock.ts:17:	contexts.set(node.value, '__value');
src/generators/server-side-rendering/visitors/AwaitBlock.ts:24:		contexts
src/generators/server-side-rendering/visitors/Component.ts:66:				const keypath = block.contexts.has(name)
src/generators/dom/Block.ts:16:	contexts?: Map<string, string>;
src/generators/dom/Block.ts:38:	contexts: Map<string, string>;
src/generators/dom/Block.ts:85:		this.contexts = options.contexts;
src/generators/dom/Block.ts:169:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/nodes/EachBlock.ts:50:		const contexts = new Map(block.contexts);
src/generators/nodes/EachBlock.ts:51:		contexts.set(this.context, context);
src/generators/nodes/EachBlock.ts:61:				contexts.set(this.destructuredContexts[i], `${context}[${i}]`);
src/generators/nodes/EachBlock.ts:71:			contexts,
src/generators/nodes/Attribute.ts:112:					block.contexts.has(expression.name) ||
src/generators/nodes/AwaitBlock.ts:39:			const contexts = new Map(block.contexts);
src/generators/nodes/AwaitBlock.ts:40:			contexts.set(arg, context);
src/generators/nodes/AwaitBlock.ts:47:				contexts
src/generators/nodes/Fragment.ts:15:			contexts: new Map(),
src/generators/nodes/shared/Tag.ts:16:			block.contexts.has(this.expression.name) ||
src/generators/nodes/Binding.ts:33:		const { contexts } = block.contextualise(this.value);
src/generators/nodes/Binding.ts:51:		contexts.forEach(context => {
src/generators/nodes/Binding.ts:167:	if (block.contexts.has(name)) {
src/generators/nodes/Component.ts:146:					binding.contexts.forEach(context => {
src/generators/nodes/Component.ts:152:					if (block.contexts.has(key)) {
src/generators/nodes/Component.ts:384:			const contexts = Array.from(allContexts);
src/generators/nodes/Component.ts:386:			const initialProps = contexts
src/generators/nodes/Component.ts:397:			const updates = contexts
src/generators/nodes/Component.ts:494:	const { contexts } = block.contextualise(binding.value);
src/generators/nodes/Component.ts:497:	const contextual = block.contexts.has(name);
src/generators/nodes/Component.ts:517:		contexts,
src/generators/nodes/Component.ts:538:			const { contexts } = block.contextualise(arg, null, true);
src/generators/nodes/Component.ts:540:			contexts.forEach(context => {
src/generators/nodes/Element.ts:274:					const { contexts } = block.contextualise(arg, context, true);
src/generators/nodes/Element.ts:276:					contexts.forEach(context => {
src/generators/nodes/Element.ts:292:				const contextName = block.contexts.get(name);

~~~

#### 3. bash

~~~
cd /testbed; sed -n 60,275p src/generators/nodes/Element.ts; echo =======; sed -n 340,480p src/generators/nodes/Element.ts; echo ======BIND; cat src/generators/nodes/Binding.ts
~~~

**Result 3**

~~~
exit code 0, 0.2s
							if (select && select.selectBindingDependencies) {
								select.selectBindingDependencies.forEach(prop => {
									dependencies.forEach((dependency: string) => {
										this.generator.indirectDependencies.get(prop).add(dependency);
									});
								});
							}
						}
					}
				});
			} else {
				if (this.parent) this.parent.cannotUseInnerHTML();

				if (attribute.type === 'EventHandler' && attribute.expression) {
					attribute.expression.arguments.forEach((arg: Node) => {
						block.addDependencies(arg.metadata.dependencies);
					});
				} else if (attribute.type === 'Binding') {
					block.addDependencies(attribute.metadata.dependencies);
				} else if (attribute.type === 'Transition') {
					if (attribute.intro)
						this.generator.hasIntroTransitions = block.hasIntroMethod = true;
					if (attribute.outro) {
						this.generator.hasOutroTransitions = block.hasOutroMethod = true;
						block.outros += 1;
					}
				}
			}
		});

		const valueAttribute = this.attributes.find((attribute: Attribute) => attribute.name === 'value');

		if (this.name === 'textarea') {
			// this is an egregious hack, but it's the easiest way to get <textarea>
			// children treated the same way as a value attribute
			if (this.children.length > 0) {
				this.attributes.push(new Attribute({
					generator: this.generator,
					name: 'value',
					value: this.children,
					parent: this
				}));

				this.children = [];
			}
		}

		// special case — in a case like this...
		//
		//   <select bind:value='foo'>
		//     <option value='{{bar}}'>bar</option>
		//     <option value='{{baz}}'>baz</option>
		//   </option>
		//
		// ...we need to know that `foo` depends on `bar` and `baz`,
		// so that if `foo.qux` changes, we know that we need to
		// mark `bar` and `baz` as dirty too
		if (this.name === 'select') {
			const binding = this.attributes.find(node => node.type === 'Binding' && node.name === 'value');
			if (binding) {
				// TODO does this also apply to e.g. `<input type='checkbox' bind:group='foo'>`?
				const dependencies = binding.metadata.dependencies;
				this.selectBindingDependencies = dependencies;
				dependencies.forEach((prop: string) => {
					this.generator.indirectDependencies.set(prop, new Set());
				});
			} else {
				this.selectBindingDependencies = null;
			}
		}

		const slot = this.getStaticAttributeValue('slot');
		if (slot && this.hasAncestor('Component')) {
			this.cannotUseInnerHTML();
			this.slotted = true;
			// TODO validate slots — no nesting, no dynamic names...
			const component = this.findNearest(/^Component/);
			component._slots.add(slot);
		}

		this.var = block.getUniqueName(
			this.name.replace(/[^a-zA-Z0-9_$]/g, '_')
		);

		this.generator.stylesheet.apply(this);

		if (this.children.length) {
			if (this.name === 'pre' || this.name === 'textarea') stripWhitespace = false;
			this.initChildren(block, stripWhitespace, nextSibling);
		}
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;

		if (this.name === 'slot') {
			const slotName = this.getStaticAttributeValue('name') || 'default';
			this.generator.slots.add(slotName);
		}

		const childState = {
			parentNode: this.var,
			parentNodes: parentNodes && block.getUniqueName(`${this.var}_nodes`) // if we're in unclaimable territory, i.e. <head>, parentNodes is null
		};

		const name = this.var;
		const allUsedContexts: Set<string> = new Set();

		const slot = this.attributes.find((attribute: Node) => attribute.name === 'slot');
		const initialMountNode = this.slotted ?
			`${this.findNearest(/^Component/).var}._slotted.${slot.value[0].data}` : // TODO this looks bonkers
			parentNode;

		block.addVariable(name);
		const renderStatement = getRenderStatement(this.generator, this.namespace, this.name);
		block.builders.create.addLine(
			`${name} = ${renderStatement};`
		);

		if (this.generator.hydratable) {
			if (parentNodes) {
				block.builders.claim.addBlock(deindent`
					${name} = ${getClaimStatement(generator, this.namespace, parentNodes, this)};
					var ${childState.parentNodes} = @children(${name});
				`);
			} else {
				block.builders.claim.addLine(
					`${name} = ${renderStatement};`
				);
			}
		}

		if (initialMountNode) {
			block.builders.mount.addLine(
				`@appendNode(${name}, ${initialMountNode});`
			);

			if (initialMountNode === 'document.head') {
				block.builders.unmount.addLine(`@detachNode(${name});`);
			}
		} else {
			block.builders.mount.addLine(`@insertNode(${name}, #target, anchor);`);

			// TODO we eventually need to consider what happens to elements
			// that belong to the same outgroup as an outroing element...
			block.builders.unmount.addLine(`@detachNode(${name});`);
		}

		// add CSS encapsulation attribute
		if (this._needsCssAttribute && !this.generator.customElement) {
			this.generator.needsEncapsulateHelper = true;
			block.builders.hydrate.addLine(
				`@encapsulateStyles(${name});`
			);

			if (this._cssRefAttribute) {
				block.builders.hydrate.addLine(
					`@setAttribute(${name}, "svelte-ref-${this._cssRefAttribute}", "");`
				)
			}
		}

		// insert static children with textContent or innerHTML
		if (!this.namespace && this.canUseInnerHTML && this.children.length > 0) {
			if (this.children.length === 1 && this.children[0].type === 'Text') {
				block.builders.create.addLine(
					`${name}.textContent = ${stringify(this.children[0].data)};`
				);
			} else {
				block.builders.create.addLine(
					`${name}.innerHTML = ${stringify(this.children.map(toHTML).join(''))};`
				);
			}
		} else {
			this.children.forEach((child: Node) => {
				child.build(block, childState.parentNode, childState.parentNodes);
			});
		}

		this.addBindings(block, allUsedContexts);

		this.attributes.filter((a: Attribute) => a.type === 'Attribute').forEach((attribute: Attribute) => {
			attribute.render(block);
		});

		// event handlers
		let eventHandlerUsesComponent = false;

		this.attribute
...[2702 characters omitted]...
if (node.type === 'Text') return node.data;

			let open = `<${node.name}`;

			if (node._needsCssAttribute) {
				open += ` ${generator.stylesheet.id}`;
			}

			if (node._cssRefAttribute) {
				open += ` svelte-ref-${node._cssRefAttribute}`;
			}

			node.attributes.forEach((attr: Node) => {
				open += ` ${attr.name}${stringifyAttributeValue(attr.value)}`
			});

			if (isVoidElementName(node.name)) return open + '>';

			return `${open}>${node.children.map(toHTML).join('')}</${node.name}>`;
		}
	}

	addBindings(
		block: Block,
		allUsedContexts: Set<string>
	) {
		const bindings: Binding[] = this.attributes.filter((a: Binding) => a.type === 'Binding');
		if (bindings.length === 0) return;

		if (this.name === 'select' || this.isMediaNode()) this.generator.hasComplexBindings = true;

		const needsLock = this.name !== 'input' || !/radio|checkbox|range|color/.test(this.getStaticAttributeValue('type'));

		const mungedBindings = bindings.map(binding => binding.munge(block, allUsedContexts));

		const lock = mungedBindings.some(binding => binding.needsLock) ?
			block.getUniqueName(`${this.var}_updating`) :
			null;

		if (lock) block.addVariable(lock, 'false');

		const groups = events
			.map(event => {
				return {
					events: event.eventNames,
					bindings: mungedBindings.filter(binding => event.filter(this, binding.name))
				};
			})
			.filter(group => group.bindings.length);

		groups.forEach(group => {
			const handler = block.getUniqueName(`${this.var}_${group.events.join('_')}_handler`);

			const needsLock = group.bindings.some(binding => binding.needsLock);

			group.bindings.forEach(binding => {
				if (!binding.updateDom) return;

				const updateConditions = needsLock ? [`!${lock}`] : [];
				if (binding.updateCondition) updateConditions.push(binding.updateCondition);

				block.builders.update.addLine(
					updateConditions.length ? `if (${updateConditions.join(' && ')}) ${binding.updateDom}` : binding.updateDom
				);
			});

			const usesContext = group.bindings.some(binding => binding.handler.usesContext);
			const usesState = group.bindings.some(binding => binding.handler.usesState);
			const usesStore = group.bindings.some(binding => binding.handler.usesStore);
			const mutations = group.bindings.map(binding => binding.handler.mutation).filter(Boolean).join('\n');
======BIND
import Node from './shared/Node';
import Element from './Element';
import getObject from '../../utils/getObject';
import getTailSnippet from '../../utils/getTailSnippet';
import flattenReference from '../../utils/flattenReference';
import { DomGenerator } from '../dom/index';
import Block from '../dom/Block';

const readOnlyMediaAttributes = new Set([
	'duration',
	'buffered',
	'seekable',
	'played'
]);

export default class Binding extends Node {
	name: string;
	value: Node;
	expression: Node;

	munge(
		block: Block,
		allUsedContexts: Set<string>
	) {
		const node: Element = this.parent;

		const needsLock = node.name !== 'input' || !/radio|checkbox|range|color/.test(node.getStaticAttributeValue('type'));
		const isReadOnly = node.isMediaNode() && readOnlyMediaAttributes.has(this.name);

		let updateCondition: string;

		const { name } = getObject(this.value);
		const { contexts } = block.contextualise(this.value);
		const { snippet } = this.metadata;

		// special case: if you have e.g. `<input type=checkbox bind:checked=selected.done>`
		// and `selected` is an object chosen with a <select>, then when `checked` changes,
		// we need to tell the component to update all the values `selected` might be
		// pointing to
		// TODO should this happen in preprocess?
		const dependencies = this.metadata.dependencies.slice();
		this.metadata.dependencies.forEach((prop: string) => {
			const indirectDependencies = this.generator.indirectDependencies.get(prop);
			if (indirectDependencies) {
				indirectDependencies.forEach(indirectDependency => {
					if (!~dependencies.indexOf(indirectDependency)) dependencies.push(indirectDependency);
				});
			}
		});

		contexts.forEach(context => {
			allUsedContexts.add(context);
		});

		// view to model
		const valueFromDom = getValueFromDom(this.generator, node, this);
		const handler = getEventHandler(this.generator, block, name, snippet, this, dependencies, valueFromDom);

		// model to view
		let updateDom = getDomUpdater(node, this, snippet);
		let initialUpdate = updateDom;

		// special cases
		if (this.name === 'group') {
			const bindingGroup = getBindingGroup(this.generator, this.value);

			block.builders.hydrate.addLine(
				`#component._bindingGroups[${bindingGroup}].push(${node.var});`
			);

			block.builders.destroy.addLine(
				`#component._bindingGroups[${bindingGroup}].splice(#component._bindingGroups[${bindingGroup}].indexOf(${node.var}), 1);`
			);
		}

		if (this.name === 'currentTime') {
			updateCondition = `!isNaN(${snippet})`;
			initialUpdate = null;
		}

		if (this.name === 'paused') {
			// this is necessary to prevent audio restarting by itself
			const last = block.getUniqueName(`${node.var}_is_paused`);
			block.addVariable(last, 'true');

			updateCondition = `${last} !== (${last} = ${snippet})`;
			updateDom = `${node.var}[${last} ? "pause" : "play"]();`;
			initialUpdate = null;
		}

		return {
			name: this.name,
			object: name,
			handler,
			updateDom,
			initialUpdate,
			needsLock: !isReadOnly && needsLock,
			updateCondition,
			isReadOnlyMediaAttribute: this.isReadOnlyMediaAttribute()
		};
	}

	isReadOnlyMediaAttribute() {
		return readOnlyMediaAttributes.has(this.name);
	}
}

function getDomUpdater(
	node: Element,
	binding: Binding,
	snippet: string
) {
	if (binding.isReadOnlyMediaAttribute()) {
		return null;
	}

	if (node.name === 'select') {
		return node.getStaticAttributeValue('multiple') === true ?
			`@selectOptions(${node.var}, ${snippet})` :
			`@selectOption(${node.var}, ${snippet})`;
	}

	if (binding.name === 'group') {
		const type = node.getStaticAttributeValue('type');

		const condition = type === 'checkbox'
			? `~${snippet}.indexOf(${node.var}.__value)`
			: `${node.var}.__value === ${snippet}`;

		return `${node.var}.checked = ${condition};`
	}

	return `${node.var}.${binding.name} = ${snippet};`;
}

function getBindingGroup(generator: DomGenerator, value: Node) {
	const { parts } = flattenReference(value); // TODO handle cases involving computed member expressions
	const keypath = parts.join('.');

	// TODO handle contextual bindings — `keypath` should include unique ID of
	// each block that provides context
	let index = generator.bindingGroups.indexOf(keypath);
	if (index === -1) {
		index = generator.bindingGroups.length;
		generator.bindingGroups.push(keypath);
	}

	return index;
}

function getEventHandler(
	generator: DomGenerator,
	block: Block,
	name: string,
	snippet: string,
	attribute: Node,
	dependencies: string[],
	value: string,
) {
	let storeDependencies = [];

	if (generator.options.store) {
		storeDependencies = dependencies.filter(prop => prop[0] === '$').map(prop => prop.slice(1));
		dependencies = dependencies.filter(prop => prop[0] !== '$');
	}

	if (block.contexts.has(name)) {
		const tail = attribute.value.type === 'MemberExpression'
			? getTailSnippet(attribute.value)
			: '';

		const list = `context.${block.listNames.get(name)}`;
		const index = `context.${block.indexNames.get(name)}`;

		return {
			usesContext: true,
			usesState: true,
			usesStore: storeDependencies.length > 0,
			mutation: `${list}[${index}]${tail} = ${value};`,
			props: dependencies.map(prop => `${prop}: state.${prop}`),
			storeProps: storeDependencies.map(prop => `${prop}: $.${prop}`)
		};
	}

	if (attribute.value.type === 'MemberExpression') {
		// This is a little confusing, and should probably be tidied up
		// at some point. It addresses a tricky bug (#893), wherein
		// Svelte tries to `set()` a computed property, which throws an
		// error in dev mode. a) it's possible that we should be
		// replacing computations with *their* dependencies, and b)
		// we should probably populate `generator.readonly` sooner so
		// that we don't have to do the `.some()` here
		dependencies = dependencies.filter(prop => !generator.computations.some(computation => computation.key === prop));

		return {
			usesContext: false,
			usesState: true,
			usesStore: storeDependencies.length > 0,
			mutation: `${snippet} = ${value}`,
			props: dependencies.map((prop: string) => `${prop}: state.${prop}`),
			storeProps: storeDependencies.map(prop => `${prop}: $.${prop}`)
		};
	}

	let props;
	let storeProps;

	if (generator.options.store && name[0] === '$') {
		props = [];
		storeProps = [`${name.slice(1)}: ${value}`];
	} else {
		props = [`${name}: ${value}`];
		storeProps = [];
	}

	return {
		usesContext: false,
		usesState: false,
		usesStore: false,
		mutation: null,
		props,
		storeProps
	};
}

function getValueFromDom(
	generator: DomGenerator,
	node: Element,
	binding: Node
) {
	// <select bind:value='selected>
	if (node.name === 'select') {
		return node.getStaticAttributeValue('multiple') === true ?
			`@selectMultipleValue(${node.var})` :
			`@selectValue(${node.var})`;
	}

	const type = node.getStaticAttributeValue('type');

	// <input type='checkbox' bind:group='foo'>
	if (binding.name === 'group') {
		const bindingGroup = getBindingGroup(generator, binding.value);
		if (type === 'checkbox') {
			return `@getBindingGroupValue(#component._bindingGroups[${bindingGroup}])`;
		}

		return `${node.var}.__value`;
	}

	// <input type='range|number' bind:value>
	if (type === 'range' || type === 'number') {
		return `@toNumber(${node.var}.${binding.name})`;
	}

	if ((binding.name === 'buffered' || binding.name === 'seekable' || binding.name === 'played')) {
		return `@timeRangesToArray(${node.var}.${binding.name})`
	}

	// everything else
	return `${node.var}.${binding.name}`;
}

function isComputed(node: Node) {
	while (node.type === 'MemberExpression') {
		if (node.computed) return true;
		node = node.object;
	}

	return false;
}
~~~

#### 4. bash

~~~
cd /testbed; sed -n 275,340p src/generators/nodes/Element.ts; echo =======; sed -n 60,240p src/generators/nodes/Component.ts
~~~

**Result 4**

~~~
exit code 0, 0.2s

					contexts.forEach(context => {
						if (!~usedContexts.indexOf(context)) usedContexts.push(context);
						allUsedContexts.add(context);
					});
				});
			}

			const ctx = context || 'this';
			const declarations = usedContexts.map(name => {
				if (name === 'state') {
					if (shouldHoist) eventHandlerUsesComponent = true;
					return `var state = ${block.alias('component')}.get();`;
				}

				const listName = block.listNames.get(name);
				const indexName = block.indexNames.get(name);
				const contextName = block.contexts.get(name);

				return `var ${listName} = ${ctx}._svelte.${listName}, ${indexName} = ${ctx}._svelte.${indexName}, ${contextName} = ${listName}[${indexName}];`;
			});

			// get a name for the event handler that is globally unique
			// if hoisted, locally unique otherwise
			const handlerName = (shouldHoist ? generator : block).getUniqueName(
				`${attribute.name.replace(/[^a-zA-Z0-9_$]/g, '_')}_handler`
			);

			// create the handler body
			const handlerBody = deindent`
				${eventHandlerUsesComponent &&
					`var ${block.alias('component')} = ${ctx}._svelte.component;`}
				${declarations}
				${attribute.expression ?
					`[✂${attribute.expression.start}-${attribute.expression.end}✂];` :
					`${block.alias('component')}.fire("${attribute.name}", event);`}
			`;

			if (isCustomEvent) {
				block.addVariable(handlerName);

				block.builders.hydrate.addBlock(deindent`
					${handlerName} = %events-${attribute.name}.call(#component, ${name}, function(event) {
						${handlerBody}
					});
				`);

				block.builders.destroy.addLine(deindent`
					${handlerName}.teardown();
				`);
			} else {
				const handler = deindent`
					function ${handlerName}(event) {
						${handlerBody}
					}
				`;

				if (shouldHoist) {
					generator.blocks.push(handler);
				} else {
					block.builders.init.addBlock(handler);
				}

				block.builders.hydrate.addLine(
					`@addListener(${name}, "${attribute.name}", ${handlerName});`
				);
 =======

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;
		generator.hasComponents = true;

		const name = this.var;

		const componentInitProperties = [`root: #component.root`];

		if (this.children.length > 0) {
			const slots = Array.from(this._slots).map(name => `${name}: @createFragment()`);
			componentInitProperties.push(`slots: { ${slots.join(', ')} }`);

			this.children.forEach((child: Node) => {
				child.build(block, `${this.var}._slotted.default`, 'nodes');
			});
		}

		const allContexts = new Set();
		const statements: string[] = [];
		const name_context = block.getUniqueName(`${name}_context`);

		let name_updating: string;
		let name_initial_data: string;
		let beforecreate: string = null;

		const attributes = this.attributes
			.filter(a => a.type === 'Attribute')
			.map(a => mungeAttribute(a, block));

		const bindings = this.attributes
			.filter(a => a.type === 'Binding')
			.map(a => mungeBinding(a, block));

		const eventHandlers = this.attributes
			.filter((a: Node) => a.type === 'EventHandler')
			.map(a => mungeEventHandler(generator, this, a, block, name_context, allContexts));

		const ref = this.attributes.find((a: Node) => a.type === 'Ref');
		if (ref) generator.usesRefs = true;

		const updates: string[] = [];

		if (attributes.length || bindings.length) {
			const initialProps = attributes
				.map((attribute: Attribute) => `${attribute.name}: ${attribute.value}`);

			const initialPropString = stringifyProps(initialProps);

			attributes
				.filter((attribute: Attribute) => attribute.dynamic)
				.forEach((attribute: Attribute) => {
					if (attribute.dependencies.length) {
						updates.push(deindent`
							if (${attribute.dependencies
								.map(dependency => `changed.${dependency}`)
								.join(' || ')}) ${name}_changes.${attribute.name} = ${attribute.value};
						`);
					}

					else {
						// TODO this is an odd situation to encounter – I *think* it should only happen with
						// each block indices, in which case it may be possible to optimise this
						updates.push(`${name}_changes.${attribute.name} = ${attribute.value};`);
					}
				});

			if (bindings.length) {
				generator.hasComplexBindings = true;

				name_updating = block.alias(`${name}_updating`);
				name_initial_data = block.getUniqueName(`${name}_initial_data`);

				block.addVariable(name_updating, '{}');
				statements.push(`var ${name_initial_data} = ${initialPropString};`);

				const setParentFromChildOnChange = new CodeBuilder();
				const setParentFromChildOnInit = new CodeBuilder();

				bindings.forEach((binding: Binding) => {
					let setParentFromChild;

					binding.contexts.forEach(context => {
						allContexts.add(context);
					});

					const { name: key } = getObject(binding.value);

					if (block.contexts.has(key)) {
						const prop = binding.dependencies[0];
						const computed = isComputed(binding.value);
						const tail = binding.value.type === 'MemberExpression' ? getTailSnippet(binding.value) : '';

						setParentFromChild = deindent`
							var list = ${name_context}.${block.listNames.get(key)};
							var index = ${name_context}.${block.indexNames.get(key)};
							list[index]${tail} = childState.${binding.name};

							${binding.dependencies
								.map((prop: string) => `newState.${prop} = state.${prop};`)
								.join('\n')}
						`;
					}

					else if (binding.value.type === 'MemberExpression') {
						setParentFromChild = deindent`
							${binding.snippet} = childState.${binding.name};
							${binding.dependencies.map((prop: string) => `newState.${prop} = state.${prop};`).join('\n')}
						`;
					}

					else {
						setParentFromChild = `newState.${binding.value.name} = childState.${binding.name};`;
					}

					statements.push(deindent`
						if (${binding.prop} in ${binding.obj}) {
							${name_initial_data}.${binding.name} = ${binding.snippet};
							${name_updating}.${binding.name} = true;
						}`
					);

					setParentFromChildOnChange.addConditional(
						`!${name_updating}.${binding.name} && changed.${binding.name}`,
						setParentFromChild
					);

					setParentFromChildOnInit.addConditional(
						`!${name_updating}.${binding.name}`,
						setParentFromChild
					);

					// TODO could binding.dependencies.length ever be 0?
					if (binding.dependencies.length) {
						updates.push(deindent`
							if (!${name_updating}.${binding.name} && ${binding.dependencies.map((dependency: string) => `changed.${dependency}`).join(' || ')}) {
								${name}_changes.${binding.name} = ${binding.snippet};
								${name_updating}.${binding.name} = true;
							}
						`);
					}
				});

				componentInitProperties.push(`data: ${name_initial_data}`);

				componentInitProperties.push(deindent`
					_bind: function(changed, childState) {
						var state = #component.get(), newState = {};
						${setParentFromChildOnChange}
						${name_updating} = @assign({}, changed);
						#component._set(newState);
						${name_updating} = {};
					}
				`);

				beforecreate = deindent`
					#component.root._beforecreate.push(function() {
						var state = #component.get(), childState = ${name}.get(), newState = {};
						if (!childState) return;
						${setParentFromChildOnInit}
						${name_updating} = { ${bindings.map((binding: Binding) => `${binding.name}: true`).join(', ')} };
						#component._set(newState);
						${name_updating} = {};
					});
				`;
			} else if (initialProps.length) {
				componentInitProperties.push(`data: ${initialPropString}`);
			}
		}

		const isDynamicComponent = this.name === ':Component';

		const switch_vars = isDynamicComponent && {
			value: block.getUniqueName('switch_value'),
			props: block.getUniqueName('switch_props')
		};


~~~

#### 5. bash

~~~
cd /testbed; sed -n 240,620p src/generators/nodes/Component.ts
~~~

**Result 5**

~~~
exit code 0, 0.2s

		const expression = (
			this.name === ':Self' ? generator.name :
			isDynamicComponent ? switch_vars.value :
			`%components-${this.name}`
		);

		if (isDynamicComponent) {
			block.contextualise(this.expression);
			const { dependencies, snippet } = this.metadata;

			const anchor = this.getOrCreateAnchor(block, parentNode, parentNodes);

			const params = block.params.join(', ');

			block.builders.init.addBlock(deindent`
				var ${switch_vars.value} = ${snippet};

				function ${switch_vars.props}(${params}) {
					${statements.length > 0 && statements.join('\n')}
					return {
						${componentInitProperties.join(',\n')}
					};
				}

				if (${switch_vars.value}) {
					var ${name} = new ${expression}(${switch_vars.props}(${params}));

					${beforecreate}
				}

				${eventHandlers.map(handler => deindent`
					function ${handler.var}(event) {
						${handler.body}
					}

					if (${name}) ${name}.on("${handler.name}", ${handler.var});
				`)}
			`);

			block.builders.create.addLine(
				`if (${name}) ${name}._fragment.c();`
			);

			if (parentNodes) {
				block.builders.claim.addLine(
					`if (${name}) ${name}._fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addLine(
				`if (${name}) ${name}._mount(${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});`
			);

			const updateMountNode = this.getUpdateMountNode(anchor);

			block.builders.update.addBlock(deindent`
				if (${switch_vars.value} !== (${switch_vars.value} = ${snippet})) {
					if (${name}) ${name}.destroy();

					if (${switch_vars.value}) {
						${name} = new ${switch_vars.value}(${switch_vars.props}(${params}));
						${name}._fragment.c();

						${this.children.map(child => remount(generator, child, name))}
						${name}._mount(${updateMountNode}, ${anchor});

						${eventHandlers.map(handler => deindent`
							${name}.on("${handler.name}", ${handler.var});
						`)}

						${ref && `#component.refs.${ref.name} = ${name};`}
					}

					${ref && deindent`
						else if (#component.refs.${ref.name} === ${name}) {
							#component.refs.${ref.name} = null;
						}`}
				}
			`);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					else {
						var ${name}_changes = {};
						${updates.join('\n')}
						${name}._set(${name}_changes);
						${bindings.length && `${name_updating} = {};`}
					}
				`);
			}

			if (!parentNode) block.builders.unmount.addLine(`if (${name}) ${name}._unmount();`);

			block.builders.destroy.addLine(`if (${name}) ${name}.destroy(false);`);
		} else {
			block.builders.init.addBlock(deindent`
				${statements.join('\n')}
				var ${name} = new ${expression}({
					${componentInitProperties.join(',\n')}
				});

				${beforecreate}

				${eventHandlers.map(handler => deindent`
					${name}.on("${handler.name}", function(event) {
						${handler.body}
					});
				`)}

				${ref && `#component.refs.${ref.name} = ${name};`}
			`);

			block.builders.create.addLine(`${name}._fragment.c();`);

			if (parentNodes) {
				block.builders.claim.addLine(
					`${name}._fragment.l(${parentNodes});`
				);
			}

			block.builders.mount.addLine(
				`${name}._mount(${parentNode || '#target'}, ${parentNode ? 'null' : 'anchor'});`
			);

			if (updates.length) {
				block.builders.update.addBlock(deindent`
					var ${name}_changes = {};
					${updates.join('\n')}
					${name}._set(${name}_changes);
					${bindings.length && `${name_updating} = {};`}
				`);
			}

			if (!parentNode) block.builders.unmount.addLine(`${name}._unmount();`);

			block.builders.destroy.addLine(deindent`
				${name}.destroy(false);
				${ref && `if (#component.refs.${ref.name} === ${name}) #component.refs.${ref.name} = null;`}
			`);
		}

		// maintain component context
		if (allContexts.size) {
			const contexts = Array.from(allContexts);

			const initialProps = contexts
				.map(contextName => {
					if (contextName === 'state') return `state: state`;

					const listName = block.listNames.get(contextName);
					const indexName = block.indexNames.get(contextName);

					return `${listName}: ${listName},\n${indexName}: ${indexName}`;
				})
				.join(',\n');

			const updates = contexts
				.map(contextName => {
					if (contextName === 'state') return `${name_context}.state = state;`;

					const listName = block.listNames.get(contextName);
					const indexName = block.indexNames.get(contextName);

					return `${name_context}.${listName} = ${listName};\n${name_context}.${indexName} = ${indexName};`;
				})
				.join('\n');

			block.builders.init.addBlock(deindent`
				var ${name_context} = {
					${initialProps}
				};
			`);

			block.builders.update.addBlock(updates);
		}
	}
}

function mungeAttribute(attribute: Node, block: Block): Attribute {
	if (attribute.value === true) {
		// attributes without values, e.g. <textarea readonly>
		return {
			name: attribute.name,
			value: true,
			dynamic: false
		};
	}

	if (attribute.value.length === 0) {
		return {
			name: attribute.name,
			value: `''`,
			dynamic: false
		};
	}

	if (attribute.value.length === 1) {
		const value = attribute.value[0];

		if (value.type === 'Text') {
			// static attributes
			return {
				name: attribute.name,
				value: isNaN(value.data) ? stringify(value.data) : value.data,
				dynamic: false
			};
		}

		// simple dynamic attributes
		block.contextualise(value.expression); // TODO remove
		const { dependencies, snippet } = value.metadata;

		// TODO only update attributes that have changed
		return {
			name: attribute.name,
			value: snippet,
			dependencies,
			dynamic: true
		};
	}

	// otherwise we're dealing with a complex dynamic attribute
	const allDependencies = new Set();

	const value =
		(attribute.value[0].type === 'Text' ? '' : `"" + `) +
		attribute.value
			.map((chunk: Node) => {
				if (chunk.type === 'Text') {
					return stringify(chunk.data);
				} else {
					block.contextualise(chunk.expression); // TODO remove
					const { dependencies, snippet } = chunk.metadata;

					dependencies.forEach((dependency: string) => {
						allDependencies.add(dependency);
					});

					return getExpressionPrecedence(chunk.expression) <= 13 ? `(${snippet})` : snippet;
				}
			})
			.join(' + ');

	return {
		name: attribute.name,
		value,
		dependencies: Array.from(allDependencies),
		dynamic: true
	};
}

function mungeBinding(binding: Node, block: Block): Binding {
	const { name } = getObject(binding.value);
	const { contexts } = block.contextualise(binding.value);
	const { dependencies, snippet } = binding.metadata;

	const contextual = block.contexts.has(name);

	let obj;
	let prop;

	if (contextual) {
		obj = block.listNames.get(name);
		prop = block.indexNames.get(name);
	} else if (binding.value.type === 'MemberExpression') {
		prop = `[✂${binding.value.property.start}-${binding.value.property.end}✂]`;
		if (!binding.value.computed) prop = `'${prop}'`;
		obj = `[✂${binding.value.object.start}-${binding.value.object.end}✂]`;
	} else {
		obj = 'state';
		prop = `'${name}'`;
	}

	return {
		name: binding.name,
		value: binding.value,
		contexts,
		snippet,
		obj,
		prop,
		dependencies
	};
}

function mungeEventHandler(generator: DomGenerator, node: Node, handler: Node, block: Block, name_context: string, allContexts: Set<string>) {
	let body;

	if (handler.expression) {
		generator.addSourcemapLocations(handler.expression);
		generator.code.prependRight(
			handler.expression.start,
			`${block.alias('component')}.`
		);

		const usedContexts: string[] = [];

		handler.expression.arguments.forEach((arg: Node) => {
			const { contexts } = block.contextualise(arg, null, true);

			contexts.forEach(context => {
				if (!~usedContexts.indexOf(context)) usedContexts.push(context);
				allContexts.add(context);
			});
		});

		// TODO hoist event handlers? can do `this.__component.method(...)`
		const declarations = usedContexts.map(name => {
			if (name === 'state') return `var state = ${name_context}.state;`;

			const listName = block.listNames.get(name);
			const indexName = block.indexNames.get(name);

			return `var ${listName} = ${name_context}.${listName}, ${indexName} = ${name_context}.${indexName}, ${name} = ${listName}[${indexName}]`;
		});

		body = deindent`
			${declarations}

			[✂${handler.expression.start}-${handler.expression.end}✂];
		`;
	} else {
		body = deindent`
			${block.alias('component')}.fire('${handler.name}', event);
		`;
	}

	return {
		name: handler.name,
		var: block.getUniqueName(`${node.var}_${handler.name}`),
		body
	};
}

function isComputed(node: Node) {
	while (node.type === 'MemberExpression') {
		if (node.computed) return true;
		node = node.object;
	}

	return false;
}

function remount(generator: DomGenerator, node: Node, name: string) {
	// TODO make this a method of the nodes

	if (node.type === 'Component') {
		return `${node.var}._mount(${name}._slotted.default, null);`;
	}

	if (node.type === 'Element') {
		const slot = node.attributes.find(attribute => attribute.name === 'slot');
		if (slot) {
			return `@appendNode(${node.var}, ${name}._slotted.${node.getStaticAttributeValue('slot')});`;
		}

		return `@appendNode(${node.var}, ${name}._slotted.default);`;
	}

	if (node.type === 'Text' || node.type === 'MustacheTag' || node.type === 'RawMustacheTag') {
		return `@appendNode(${node.var}, ${name}._slotted.default);`;
	}

	if (node.type === 'EachBlock') {
		// TODO consider keyed blocks
		return `for (var #i = 0; #i < ${node.iterations}.length; #i += 1) ${node.iterations}[#i].m(${name}._slotted.default, null);`;
	}

	return `${node.var}.m(${name}._slotted.default, null);`;
}
~~~

#### 6. bash

~~~
cd /testbed; sed -n 195,300p src/generators/Generator.ts; echo =======; sed -n 1,95p src/generators/nodes/EachBlock.ts; echo =====; cat src/generators/nodes/EventHandler.ts src/generators/server-side-rendering/visitors/AwaitBlock.ts; cat src/generators/nodes/Attribute.ts | sed -n 90,135p; cat src/validate/html/validateEventHandler.ts
~~~

**Result 6**

~~~
exit code 0, 0.4s
			this.aliases.set(name, this.getUniqueName(name));
		}

		return this.aliases.get(name);
	}

	contextualise(
		contexts: Map<string, string>,
		indexes: Map<string, string>,
		expression: Node,
		context: string,
		isEventHandler: boolean
	): {
		contexts: Set<string>,
		indexes: Set<string>
	} {
		// this.addSourcemapLocations(expression);

		const usedContexts: Set<string> = new Set();
		const usedIndexes: Set<string> = new Set();

		const { code, helpers } = this;

		let scope: Scope;
		let lexicalDepth = 0;

		const self = this;

		walk(expression, {
			enter(node: Node, parent: Node, key: string) {
				if (/^Function/.test(node.type)) lexicalDepth += 1;

				if (node._scope) {
					scope = node._scope;
					return;
				}

				if (node.type === 'ThisExpression') {
					if (lexicalDepth === 0 && context)
						code.overwrite(node.start, node.end, context, {
							storeName: true,
							contentOnly: false,
						});
				} else if (isReference(node, parent)) {
					const { name } = flattenReference(node);
					if (scope && scope.has(name)) return;

					if (name === 'event' && isEventHandler) {
						// noop
					} else if (contexts.has(name)) {
						const contextName = contexts.get(name);
						if (contextName !== name) {
							// this is true for 'reserved' names like `state` and `component`
							code.overwrite(
								node.start,
								node.start + name.length,
								contextName,
								{ storeName: true, contentOnly: false }
							);
						}

						usedContexts.add(name);
					} else if (helpers.has(name)) {
						let object = node;
						while (object.type === 'MemberExpression') object = object.object;

						const alias = self.templateVars.get(`helpers-${name}`);
						if (alias !== name) code.overwrite(object.start, object.end, alias);
					} else if (indexes.has(name)) {
						const context = indexes.get(name);
						usedContexts.add(context); // TODO is this right?
						usedIndexes.add(name);
					} else {
						// handle shorthand properties
						if (parent && parent.type === 'Property' && parent.shorthand) {
							if (key === 'key') {
								code.appendLeft(node.start, `${name}: `);
								return;
							}
						}

						code.prependRight(node.start, `state.`);
						usedContexts.add('state');
					}

					this.skip();
				}
			},

			leave(node: Node) {
				if (/^Function/.test(node.type)) lexicalDepth -= 1;
				if (node._scope) scope = scope.parent;
			},
		});

		return {
			contexts: usedContexts,
			indexes: usedIndexes
		};
	}

	generate(result: string, options: CompileOptions, { banner = '', sharedPath, helpers, name, format }: GenerateOptions ) {
		const pattern = /\[✂(\d+)-(\d+)$/;

		const module = wrapModule(result, format, name, options, banner, sharedPath, helpers, this.imports, this.source);

 =======
import deindent from '../../utils/deindent';
import Node from './shared/Node';
import ElseBlock from './ElseBlock';
import { DomGenerator } from '../dom/index';
import Block from '../dom/Block';
import createDebuggingComment from '../../utils/createDebuggingComment';

export default class EachBlock extends Node {
	type: 'EachBlock';

	block: Block;
	expression: Node;

	iterations: string;
	index: string;
	context: string;
	key: string;
	destructuredContexts: string[];

	children: Node[];
	else?: ElseBlock;

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.var = block.getUniqueName(`each`);
		this.iterations = block.getUniqueName(`${this.var}_blocks`);

		const { dependencies } = this.metadata;
		block.addDependencies(dependencies);

		const indexNames = new Map(block.indexNames);
		const indexName =
			this.index || block.getUniqueName(`${this.context}_index`);
		indexNames.set(this.context, indexName);

		const listNames = new Map(block.listNames);
		const listName = block.getUniqueName(
			(this.expression.type === 'MemberExpression' && !this.expression.computed) ? this.expression.property.name :
			this.expression.type === 'Identifier' ? this.expression.name :
			`each_value`
		);
		listNames.set(this.context, listName);

		const context = block.getUniqueName(this.context);
		const contexts = new Map(block.contexts);
		contexts.set(this.context, context);

		const indexes = new Map(block.indexes);
		if (this.index) indexes.set(this.index, this.context);

		const changeableIndexes = new Map(block.changeableIndexes);
		if (this.index) changeableIndexes.set(this.index, this.key);

		if (this.destructuredContexts) {
			for (let i = 0; i < this.destructuredContexts.length; i += 1) {
				contexts.set(this.destructuredContexts[i], `${context}[${i}]`);
			}
		}

		this.block = block.child({
			comment: createDebuggingComment(this, this.generator),
			name: this.generator.getUniqueName('create_each_block'),
			context: this.context,
			key: this.key,

			contexts,
			indexes,
			changeableIndexes,

			listName,
			indexName,

			indexNames,
			listNames,
			params: block.params.concat(listName, context, indexName),
		});

		this.generator.blocks.push(this.block);
		this.initChildren(this.block, stripWhitespace, nextSibling);
		block.addDependencies(this.block.dependencies);
		this.block.hasUpdateMethod = this.block.dependencies.size > 0;

		if (this.else) {
			this.else.block = block.child({
				comment: createDebuggingComment(this.else, this.generator),
				name: this.generator.getUniqueName(`${this.block.name}_else`),
			});

			this.generator.blocks.push(this.else.block);
			this.else.initChildren(
=====
import Node from './shared/Node';

export default class EventHandler extends Node {
	name: string;
	value: Node[]
	expression: Node
}import visit from '../visit';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';

export default function visitAwaitBlock(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	block.contextualise(node.expression);
	const { dependencies, snippet } = node.metadata;

	// TODO should this be the generator's job? It's duplicated between
	// here and the equivalent DOM compiler visitor
	const contexts = new Map(block.contexts);
	contexts.set(node.value, '__value');

	const contextDependencies = new Map(block.contextDependencies);
	contextDependencies.set(node.value, dependencies);

	const childBlock = block.child({
		contextDependencies,
		contexts
	});

	generator.append('${(function(__value) { if(__isPromise(__value)) return `');

	node.pending.children.forEach((child: Node) => {
		visit(generator, childBlock, child);
	});

	generator.append('`; return `');

	node.then.children.forEach((child: Node) => {
		visit(generator, childBlock, child);
	});

	generator.append(`\`;}(${snippet})) }`);
}

			const allDependencies = new Set();
			let shouldCache;
			let hasChangeableIndex;

			// TODO some of this code is repeated in Tag.ts — would be good to
			// DRY it out if that's possible without introducing crazy indirection
			if (this.value.length === 1) {
				// single {{tag}} — may be a non-string
				const { expression } = this.value[0];
				const { indexes } = block.contextualise(expression);
				const { dependencies, snippet } = this.value[0].metadata;

				value = snippet;
				dependencies.forEach(d => {
					allDependencies.add(d);
				});

				hasChangeableIndex = Array.from(indexes).some(index => block.changeableIndexes.get(index));

				shouldCache = (
					expression.type !== 'Identifier' ||
					block.contexts.has(expression.name) ||
					hasChangeableIndex
				);
			} else {
				// '{{foo}} {{bar}}' — treat as string concatenation
				value =
					(this.value[0].type === 'Text' ? '' : `"" + `) +
					this.value
						.map((chunk: Node) => {
							if (chunk.type === 'Text') {
								return stringify(chunk.data);
							} else {
								const { indexes } = block.contextualise(chunk.expression);
								const { dependencies, snippet } = chunk.metadata;

								if (Array.from(indexes).some(index => block.changeableIndexes.get(index))) {
									hasChangeableIndex = true;
								}

								dependencies.forEach(d => {
									allDependencies.add(d);
								});

								return getExpressionPrecedence(chunk.expression) <= 13 ? `(${snippet})` : snippet;
import flattenReference from '../../utils/flattenReference';
import list from '../../utils/list';
import validate, { Validator } from '../index';
import validCalleeObjects from '../../utils/validCalleeObjects';
import { Node } from '../../interfaces';

const validBuiltins = new Set(['set', 'fire', 'destroy']);

export default function validateEventHandlerCallee(
	validator: Validator,
	attribute: Node,
	refCallees: Node[]
) {
	if (!attribute.expression) return;

	const { callee, start, type } = attribute.expression;

	if (type !== 'CallExpression') {
		validator.error(`Expected a call expression`, start);
	}

	const { name } = flattenReference(callee);

	if (validCalleeObjects.has(name) || name === 'options') return;

	if (name === 'refs') {
		refCallees.push(callee);
		return;
	}

	if (name === 'store' && attribute.expression.callee.type === 'MemberExpression') {
		if (!validator.options.store) {
			validator.warn('compile with `store: true` in order to call store methods', attribute.expression.start);
		}
		return;
	}

	if (
		(callee.type === 'Identifier' && validBuiltins.has(callee.name)) ||
		validator.methods.has(callee.name)
	)
		return;

	const validCallees = ['this.*', 'event.*', 'options.*', 'console.*'].concat(
		validator.options.store ? 'store.*' : [],
		Array.from(validBuiltins),
		Array.from(validator.methods.keys())
	);

	let message = `'${validator.source.slice(
		callee.start,
		callee.end
	)}' is an invalid callee (should be one of ${list(validCallees)})`;

	if (callee.type === 'Identifier' && validator.helpers.has(callee.name)) {
		message += `. '${callee.name}' exists on 'helpers', did you put it in the wrong place?`;
	}

	validator.warn(message, start);
}

~~~

#### 7. bash

~~~
cd /testbed; for d in await-then-catch await-then-catch-if await-then-catch-multiple await-then-catch-in-slot; do for f in test/runtime/samples/$d/*; do echo "== $f"; cat $f; done; done; ls test/runtime/samples | grep -i "event-handler\|binding.*each"; for f in test/runtime/samples/event-handler-each/* test/runtime/samples/event-handler-each-deconflicted/*; do echo "== $f"; cat $f; done; cat mocha.opts; git log --stat -- src/generators/nodes/AwaitBlock.ts src/generators/dom/visitors/AwaitBlock.ts | grep -v "^ src" | head -60; sed -n 20,200p test/runtime/index.js; grep -rln "{{#await" test
~~~

**Result 7**

~~~
exit code 0, 0.8s
== test/runtime/samples/await-then-catch/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	data: {
		thePromise
	},

	html: `
		<p>loading...</p>
	`,

	test(assert, component, target) {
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

				component.set({
					thePromise
				});

				assert.htmlEqual(target.innerHTML, `
					<p>loading...</p>
				`);

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>oh no! something broke</p>
				`);
			});
	}
};== test/runtime/samples/await-then-catch/main.html
{{#await thePromise}}
	<p>loading...</p>
{{then theValue}}
	<p>the value is {{theValue}}</p>
{{catch theError}}
	<p>oh no! {{theError.message}}</p>
{{/await}}== test/runtime/samples/await-then-catch-if/_config.js
let fulfil;

const thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	data: {
		show: true,
		thePromise
	},

	html: `
		<p>loading...</p>
	`,

	test(assert, component, target) {
		fulfil(42);

		return thePromise
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>the value is 42</p>
				`);

				component.set({
					show: false
				});

				assert.htmlEqual(target.innerHTML, `
					<p>Else</p>
				`);

				component.set({
					show: true
				});

				return thePromise.then(() => {
					assert.htmlEqual(target.innerHTML, `
						<p>the value is 42</p>
					`);
				});
			});
	}
};
== test/runtime/samples/await-then-catch-if/main.html
{{#if show}}
{{#await thePromise}}
<p>loading...</p>
{{then theValue}}
<p>the value is {{theValue}}</p>
{{catch theError}}
<p>oh no! {{theError.message}}</p>
{{/await}}
{{else}}
<p>Else</p>
{{/if}}
== test/runtime/samples/await-then-catch-multiple/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	data: {
		thePromise
	},

	html: `
		<p>loading...</p>
		<p>loading...</p>
	`,

	test(assert, component, target) {
		fulfil(42);

		return thePromise
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>the value is 42</p>
					<p>the value is 42</p>
				`);

				let reject;

				thePromise = new Promise((f, r) => {
					reject = r;
				});

				component.set({
					thePromise
				});

				assert.htmlEqual(target.innerHTML, `
					<p>loading...</p>
					<p>loading...</p>
				`);

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>oh no! something broke</p>
					<p>oh no! something broke</p>
				`);
			});
	}
};== test/runtime/samples/await-then-catch-multiple/main.html
{{#await thePromise}}
	<p>loading...</p>
{{then theValue}}
	<p>the value is {{theValue}}</p>
{{catch theError}}
	<p>oh no! {{theError.message}}</p>
{{/await}}

{{#await thePromise}}
	<p>loading...</p>
{{then theValue}}
	<p>the value is {{theValue}}</p>
{{catch theError}}
	<p>oh no! {{theError.message}}</p>
{{/await}}== test/runtime/samples/await-then-catch-in-slot/Foo.html
<slot></slot>== test/runtime/samples/await-then-catch-in-slot/_config.js
let fulfil;

let thePromise = new Promise(f => {
	fulfil = f;
});

export default {
	data: {
		thePromise
	},

	html: `
		<p>loading...</p>
	`,

	test(assert, component, target) {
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

				component.set({
					thePromise
				});

				assert.htmlEqual(target.innerHTML, `
					<p>loading...</p>
				`);

				reject(new Error('something broke'));

				return thePromise.catch(() => {});
			})
			.then(() => {
				assert.htmlEqual(target.innerHTML, `
					<p>oh no! something broke</p>
				`);
			});
	}
};== test/runtime/samples/await-then-catch-in-slot/main.html
<Foo>
	{{#await thePromise}}
		<p>loading...</p>
	{{then theValue}}
		<p>the value is {{theValue}}</p>
	{{catch theError}}
		<p>oh no! {{theError.message}}</p>
	{{/await}}
</Foo>

<script>
	import Foo from './Foo.html';

	export default {
		components: { Foo }
	};
</script>binding-input-checkbox-group-outside-each
binding-select-in-each-block
component-binding-each
component-binding-each-nested
component-binding-each-object
event-handler
event-handler-console-log
event-handler-custom
event-handler-custom-context
event-handler-custom-each
event-handler-custom-node-context
event-handler-destroy
event-handler-each
event-handler-each-deconflicted
event-handler-event-methods
event-handler-hoisted
event-handler-removal
event-handler-sanitize
event-handler-shorthand
event-handler-shorthand-component
event-handler-this-methods
== test/runtime/samples/event-handler-each/_config.js
export default {
	data: {
		items: [
			'foo',
			'bar',
			'baz'
		],
		selected: 'foo'
	},

	html: `
		<button>foo</button>
		<button>bar</button>
		<button>baz</button>
		<p>selected: foo</p>
	`,

	test ( assert, component, target, window ) {
		const buttons = target.querySelectorAll( 'button' );
		const event = new window.MouseEvent( 'click' );

		buttons[1].dispatchEvent( event );
		assert.htmlEqual( target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<button>baz</button>
			<p>selected: bar</p>
		` );

		component.destroy();
	}
};
== test/runtime/samples/event-handler-each/main.html
{{#each items as item}}
	<button on:click='set({ selected: item })'>{{item}}</button>
{{/each}}

<p>selected: {{selected}}</p>== test/runtime/samples/event-handler-each-deconflicted/_config.js
export default {
	data: {
		foo: [ 1 ],
		bar: [ 2 ],
		clicked: 'neither'
	},

	html: `
		<button>foo</button>
		<button>bar</button>
		<p>clicked: neither</p>
	`,

	test ( assert, component, target, window ) {
		const buttons = target.querySelectorAll( 'button' );
		const event = new window.MouseEvent( 'click' );

		buttons[0].dispatchEvent( event );
		assert.equal( component.get( 'clicked' ), 'foo' );
		assert.htmlEqual( target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<p>clicked: foo</p>
		` );

		buttons[1].dispatchEvent( event );
		assert.equal( component.get( 'clicked' ), 'bar' );
		assert.htmlEqual( target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<p>clicked: bar</p>
		` );

		component.destroy();
	}
};
== test/runtime/samples/event-handler-each-deconflicted/main.html
{{#each foo as f}}
	<button on:click='set({ clicked: "foo" })'>foo</button>
{{/each}}

{{#each bar as b}}
	<button on:click='set({ clicked: "bar" })'>bar</button>
{{/each}}

<p>clicked: {{clicked}}</p>test/test.jscommit 50654fab888d30e916c177c689d70af2899cf28d
Author: [author removed]
Date:   Wed Dec 13 19:27:27 2017 -0500

    remove <:Document>, implement <:Head> on client-side

 1 file changed, 6 insertions(+), 4 deletions(-)

commit 8c7e5b7758b88414b0d29b0b1ce7d85913dec8a4
Author: [author removed]
Date:   Tue Dec 12 20:01:24 2017 -0500

    allow await blocks in slots - fixes #1014

 1 file changed, 2 insertions(+), 1 deletion(-)

commit a8eaa7e95c74208907a7f10317ab38c96a5d5b09
Author: [author removed]
Date:   Sun Dec 10 09:40:45 2017 -0500

    refactor

 2 files changed, 200 insertions(+), 159 deletions(-)

commit 978e628e6740647f2eb4a89cb4861139b735eec4
Author: [author removed]
Date:   Mon Dec 4 21:59:02 2017 -0500

    mount await blocks with siblings (#974), and unmount correctly (#975)

 1 file changed, 5 insertions(+), 1 deletion(-)

commit 844e89f277f44d462aadd602a48d7b9f3fb92729
Author: [author removed]
Date:   Sun Dec 3 09:33:56 2017 -0500

    correctly mount await block that has an anchor

 1 file changed, 1 insertion(+), 1 deletion(-)

commit dc97fa76c8d9a1132dbfd6e70d196c934a9498b9
Author: [author removed]
Date:   Sat Nov 25 16:12:24 2017 -0500

    less code

 1 file changed, 21 insertions(+), 27 deletions(-)

commit 56b167b44fe3bfb93cc0e542ff24a76ee1a9d14b
Author: [author removed]
Date:   Sat Nov 25 09:13:58 2017 -0500

    await-then-catch with non-promise

 1 file changed, 6 insertions(+), 2 deletions(-)

commit a2d885c8baf8e023c9f8d9b9faac23d1f98bb334
Author: [author removed]
Date:   Sat Nov 25 08:21:23 2017 -0500


function getName(filename) {
	const base = path.basename(filename).replace(".html", "");
	return base[0].toUpperCase() + base.slice(1);
}

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename), format: 'cjs' },
				compileOptions
			);

			const { code } = svelte.compile(fs.readFileSync(filename, "utf-8"), options);

			return module._compile(code, filename);
		};

		return setupHtmlEqual();
	});

	const failed = new Set();

	function runTest(dir, shared, hydrate) {
		if (dir[0] === ".") return;

		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);

		if (config.solo && process.env.CI) {
			throw new Error("Forgot to remove `solo: true` from test");
		}

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} (${shared ? 'shared' : 'inline'} helpers${hydrate ? ' , hydration' : ''})`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			const cwd = path.resolve(`test/runtime/samples/${dir}`);

			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.hydratable = hydrate;
			compileOptions.dev = config.dev;
			compileOptions.store = !!config.store;

			// check that no ES2015+ syntax slipped in
			if (!config.allowES2015) {
				try {
					const source = fs.readFileSync(
						`test/runtime/samples/${dir}/main.html`,
						"utf-8"
					);
					const { code } = svelte.compile(source, compileOptions);
					const startIndex = code.indexOf("function create_main_fragment"); // may change!
					if (startIndex === -1) throw new Error("missing create_main_fragment");
					const endIndex = code.lastIndexOf("export default");
					const es5 =
						code.slice(0, startIndex).split('\n').map(x => spaces(x.length)).join('\n') +
						code.slice(startIndex, endIndex);

					acorn.parse(es5, { ecmaVersion: 5 });

					if (/Object\.assign/.test(es5)) {
						throw new Error(
							"cannot use Object.assign in generated code, as it is not supported everywhere"
						);
					}
				} catch (err) {
					failed.add(dir);
					if (err.frame) {
						console.error(chalk.red(err.frame)); // eslint-disable-line no-console
					}
					showOutput(cwd, { shared, format: 'cjs', store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
					throw err;
				}
			}

			Object.keys(require.cache)
				.filter(x => x.endsWith(".html"))
				.forEach(file => {
					delete require.cache[file];
				});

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
					window.performance = { now: () => raf.time };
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
						SvelteComponent = require(`./samples/${dir}/main.html`);
					} catch (err) {
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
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
						data: config.data,
						store: (config.store !== true && config.store)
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
						return Promise.resolve(config.test(assert, component, target, window, raf)).then(() => {
							component.destroy();
						});
					} else {
						component.destroy();
						assert.equal(target.innerHTML, "");
					}
				})
				.catch(err => {
					if (config.error && !unintendedError) {
						config.error(assert, err);
					} else {
						failed.add(dir);
						showOutput(cwd, { shared, format: 'cjs', hydratable: hydrate, store: !!compileOptions.store }, svelte); // eslint-disable-line no-console
						throw err;
test/parser/samples/await-then-catch/input.html
test/runtime/samples/await-then-catch-multiple/main.html
test/runtime/samples/await-then-catch-in-slot/main.html
test/runtime/samples/await-then-catch-non-promise/main.html
test/runtime/samples/await-then-catch-if/main.html
test/runtime/samples/await-then-shorthand/main.html
test/runtime/samples/await-then-catch/main.html
test/runtime/samples/await-then-catch-anchor/main.html

~~~

#### 8. bash

~~~
cd /testbed; sed -n 1,60p src/generators/nodes/Element.ts; echo ...; sed -n 228,276p src/generators/nodes/Element.ts; echo ...; sed -n 318,362p src/generators/nodes/Element.ts;
~~~

**Result 8**

~~~
exit code 0, 0.3s
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import flattenReference from '../../utils/flattenReference';
import isVoidElementName from '../../utils/isVoidElementName';
import validCalleeObjects from '../../utils/validCalleeObjects';
import reservedNames from '../../utils/reservedNames';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';
import Binding from './Binding';
import EventHandler from './EventHandler';
import Ref from './Ref';
import Transition from './Transition';
import Text from './Text';
import * as namespaces from '../../utils/namespaces';

export default class Element extends Node {
	type: 'Element';
	name: string;
	attributes: (Attribute | Binding | EventHandler | Ref | Transition)[]; // TODO split these up sooner
	children: Node[];

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		if (this.name === 'slot' || this.name === 'option') {
			this.cannotUseInnerHTML();
		}

		const parentElement = this.parent && this.parent.findNearest(/^Element/);
		this.namespace = this.name === 'svg' ?
			namespaces.svg :
			parentElement ? parentElement.namespace : this.generator.namespace;

		this.attributes.forEach(attribute => {
			if (attribute.type === 'Attribute' && attribute.value !== true) {
				// special case — xmlns
				if (attribute.name === 'xmlns') {
					// TODO this attribute must be static – enforce at compile time
					this.namespace = attribute.value[0].data;
				}

				attribute.value.forEach((chunk: Node) => {
					if (chunk.type !== 'Text') {
						if (this.parent) this.parent.cannotUseInnerHTML();

						const dependencies = chunk.metadata.dependencies;
						block.addDependencies(dependencies);

						// special case — <option value='{{foo}}'> — see below
						if (
							this.name === 'option' &&
							attribute.name === 'value'
						) {
							let select = this.parent;
							while (select && (select.type !== 'Element' || select.name !== 'select')) select = select.parent;

							if (select && select.selectBindingDependencies) {
...
			if (this.children.length === 1 && this.children[0].type === 'Text') {
				block.builders.create.addLine(
					`${name}.textContent = ${stringify(this.children[0].data)};`
				);
			} else {
				block.builders.create.addLine(
					`${name}.innerHTML = ${stringify(this.children.map(toHTML).join(''))};`
				);
			}
		} else {
			this.children.forEach((child: Node) => {
				child.build(block, childState.parentNode, childState.parentNodes);
			});
		}

		this.addBindings(block, allUsedContexts);

		this.attributes.filter((a: Attribute) => a.type === 'Attribute').forEach((attribute: Attribute) => {
			attribute.render(block);
		});

		// event handlers
		let eventHandlerUsesComponent = false;

		this.attributes.filter((a: Node) => a.type === 'EventHandler').forEach((attribute: Node) => {
			const isCustomEvent = generator.events.has(attribute.name);
			const shouldHoist = !isCustomEvent && this.hasAncestor('EachBlock');

			const context = shouldHoist ? null : name;
			const usedContexts: string[] = [];

			if (attribute.expression) {
				generator.addSourcemapLocations(attribute.expression);

				const flattened = flattenReference(attribute.expression.callee);
				if (!validCalleeObjects.has(flattened.name)) {
					// allow event.stopPropagation(), this.select() etc
					// TODO verify that it's a valid callee (i.e. built-in or declared method)
					generator.code.prependRight(
						attribute.expression.start,
						`${block.alias('component')}.`
					);
					if (shouldHoist) eventHandlerUsesComponent = true; // this feels a bit hacky but it works!
				}

				attribute.expression.arguments.forEach((arg: Node) => {
					const { contexts } = block.contextualise(arg, context, true);

					contexts.forEach(context => {
...
						${handlerBody}
					});
				`);

				block.builders.destroy.addLine(deindent`
					${handlerName}.teardown();
				`);
			} else {
				const handler = deindent`
					function ${handlerName}(event) {
						${handlerBody}
					}
				`;

				if (shouldHoist) {
					generator.blocks.push(handler);
				} else {
					block.builders.init.addBlock(handler);
				}

				block.builders.hydrate.addLine(
					`@addListener(${name}, "${attribute.name}", ${handlerName});`
				);

				block.builders.destroy.addLine(
					`@removeListener(${name}, "${attribute.name}", ${handlerName});`
				);
			}
		});

		// refs
		this.attributes.filter((a: Node) => a.type === 'Ref').forEach((attribute: Node) => {
			const ref = `#component.refs.${attribute.name}`;

			block.builders.mount.addLine(
				`${ref} = ${name};`
			);

			block.builders.destroy.addLine(
				`if (${ref} === ${name}) ${ref} = null;`
			);

			generator.usesRefs = true; // so component.refs object is created
		});


~~~

#### 9. bash

~~~
cd /testbed; sed -n 470,620p src/generators/nodes/Element.ts; sed -n 1,60p src/generators/nodes/Component.ts
~~~

**Result 9**

~~~
exit code 0, 0.2s
				if (binding.updateCondition) updateConditions.push(binding.updateCondition);

				block.builders.update.addLine(
					updateConditions.length ? `if (${updateConditions.join(' && ')}) ${binding.updateDom}` : binding.updateDom
				);
			});

			const usesContext = group.bindings.some(binding => binding.handler.usesContext);
			const usesState = group.bindings.some(binding => binding.handler.usesState);
			const usesStore = group.bindings.some(binding => binding.handler.usesStore);
			const mutations = group.bindings.map(binding => binding.handler.mutation).filter(Boolean).join('\n');

			const props = new Set();
			const storeProps = new Set();
			group.bindings.forEach(binding => {
				binding.handler.props.forEach(prop => {
					props.add(prop);
				});

				binding.handler.storeProps.forEach(prop => {
					storeProps.add(prop);
				});
			}); // TODO use stringifyProps here, once indenting is fixed

			// media bindings — awkward special case. The native timeupdate events
			// fire too infrequently, so we need to take matters into our
			// own hands
			let animation_frame;
			if (group.events[0] === 'timeupdate') {
				animation_frame = block.getUniqueName(`${this.var}_animationframe`);
				block.addVariable(animation_frame);
			}

			block.builders.init.addBlock(deindent`
				function ${handler}() {
					${
						animation_frame && deindent`
							cancelAnimationFrame(${animation_frame});
							if (!${this.var}.paused) ${animation_frame} = requestAnimationFrame(${handler});`
					}
					${usesContext && `var context = ${this.var}._svelte;`}
					${usesState && `var state = #component.get();`}
					${usesStore && `var $ = #component.store.get();`}
					${needsLock && `${lock} = true;`}
					${mutations.length > 0 && mutations}
					${props.size > 0 && `#component.set({ ${Array.from(props).join(', ')} });`}
					${storeProps.size > 0 && `#component.store.set({ ${Array.from(storeProps).join(', ')} });`}
					${needsLock && `${lock} = false;`}
				}
			`);

			group.events.forEach(name => {
				block.builders.hydrate.addLine(
					`@addListener(${this.var}, "${name}", ${handler});`
				);

				block.builders.destroy.addLine(
					`@removeListener(${this.var}, "${name}", ${handler});`
				);
			});

			const allInitialStateIsDefined = group.bindings
				.map(binding => `'${binding.object}' in state`)
				.join(' && ');

			if (this.name === 'select' || group.bindings.find(binding => binding.name === 'indeterminate' || binding.isReadOnlyMediaAttribute)) {
				this.generator.hasComplexBindings = true;

				block.builders.hydrate.addLine(
					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`
				);
			}
		});

		this.initialUpdate = mungedBindings.map(binding => binding.initialUpdate).filter(Boolean).join('\n');
	}

	addTransitions(
		block: Block
	) {
		const intro = this.attributes.find((a: Transition) => a.type === 'Transition' && a.intro);
		const outro = this.attributes.find((a: Transition) => a.type === 'Transition' && a.outro);

		if (!intro && !outro) return;

		if (intro === outro) {
			block.contextualise(intro.expression); // TODO remove all these

			const name = block.getUniqueName(`${this.var}_transition`);
			const snippet = intro.expression
				? intro.metadata.snippet
				: '{}';

			block.addVariable(name);

			const fn = `%transitions-${intro.name}`;

			block.builders.intro.addBlock(deindent`
				#component.root._aftercreate.push(function() {
					if (!${name}) ${name} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
					${name}.run(true, function() {
						#component.fire("intro.end", { node: ${this.var} });
					});
				});
			`);

			block.builders.outro.addBlock(deindent`
				${name}.run(false, function() {
					#component.fire("outro.end", { node: ${this.var} });
					if (--#outros === 0) #outrocallback();
					${name} = null;
				});
			`);
		} else {
			const introName = intro && block.getUniqueName(`${this.var}_intro`);
			const outroName = outro && block.getUniqueName(`${this.var}_outro`);

			if (intro) {
				block.contextualise(intro.expression);

				block.addVariable(introName);
				const snippet = intro.expression
					? intro.metadata.snippet
					: '{}';

				const fn = `%transitions-${intro.name}`; // TODO add built-in transitions?

				if (outro) {
					block.builders.intro.addBlock(deindent`
						if (${introName}) ${introName}.abort();
						if (${outroName}) ${outroName}.abort();
					`);
				}

				block.builders.intro.addBlock(deindent`
					#component.root._aftercreate.push(function() {
						${introName} = @wrapTransition(#component, ${this.var}, ${fn}, ${snippet}, true, null);
						${introName}.run(true, function() {
							#component.fire("intro.end", { node: ${this.var} });
						});
					});
				`);
			}

			if (outro) {
				block.contextualise(outro.expression);

				block.addVariable(outroName);
				const snippet = outro.expression
					? outro.metadata.snippet
					: '{}';
import deindent from '../../utils/deindent';
import { stringify } from '../../utils/stringify';
import stringifyProps from '../../utils/stringifyProps';
import CodeBuilder from '../../utils/CodeBuilder';
import getTailSnippet from '../../utils/getTailSnippet';
import getObject from '../../utils/getObject';
import getExpressionPrecedence from '../../utils/getExpressionPrecedence';
import Node from './shared/Node';
import Block from '../dom/Block';
import Attribute from './Attribute';

export default class Component extends Node {
	type: 'Component';
	name: string;
	attributes: Attribute[];
	children: Node[];

	init(
		block: Block,
		stripWhitespace: boolean,
		nextSibling: Node
	) {
		this.cannotUseInnerHTML();

		this.attributes.forEach((attribute: Node) => {
			if (attribute.type === 'Attribute' && attribute.value !== true) {
				attribute.value.forEach((chunk: Node) => {
					if (chunk.type !== 'Text') {
						const dependencies = chunk.metadata.dependencies;
						block.addDependencies(dependencies);
					}
				});
			} else {
				if (attribute.type === 'EventHandler' && attribute.expression) {
					attribute.expression.arguments.forEach((arg: Node) => {
						block.addDependencies(arg.metadata.dependencies);
					});
				} else if (attribute.type === 'Binding') {
					block.addDependencies(attribute.metadata.dependencies);
				}
			}
		});

		this.var = block.getUniqueName(
			(
				this.name === ':Self' ? this.generator.name :
				this.name === ':Component' ? 'switch_instance' :
				this.name
			).toLowerCase()
		);

		if (this.children.length) {
			this._slots = new Set(['default']);

			this.children.forEach(child => {
				child.init(block, stripWhitespace, nextSibling);
			});
		}
	}


~~~

#### 10. bash

~~~
cd /testbed; grep -n "contextDependencies\|AwaitBlock\|isEventHandler" -r src --include=*.ts; grep -n "contextDependencies" src/generators/Generator.ts | head -1; sed -n 690,880p src/generators/Generator.ts; cat src/validate/html/validateElement.ts | sed -n 60,140p; cat src/generators/dom/Block.ts | sed -n 255,340p; sed -n 85,110p src/generators/nodes/EachBlock.ts; git diff package.json | head -30
~~~

**Result 10**

~~~
exit code 0, 0.5s
src/generators/Generator.ts:206:		isEventHandler: boolean
src/generators/Generator.ts:242:					if (name === 'event' && isEventHandler) {
src/generators/Generator.ts:664:			node: Node, contextDependencies: Map<string, string[]>,
src/generators/Generator.ts:666:			isEventHandler: boolean
src/generators/Generator.ts:685:						if (scope && scope.has(name) || helpers.has(name) || (name === 'event' && isEventHandler)) return;
src/generators/Generator.ts:687:						if (contextDependencies.has(name)) {
src/generators/Generator.ts:688:							contextDependencies.get(name).forEach(dependency => {
src/generators/Generator.ts:718:		let contextDependencies = new Map();
src/generators/Generator.ts:719:		const contextDependenciesStack: Map<string, string[]>[] = [contextDependencies];
src/generators/Generator.ts:753:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:755:					contextDependencies = new Map(contextDependencies);
src/generators/Generator.ts:756:					contextDependencies.set(node.context, node.metadata.dependencies);
src/generators/Generator.ts:763:							contextDependencies.set(name, node.metadata.dependencies);
src/generators/Generator.ts:767:					contextDependenciesStack.push(contextDependencies);
src/generators/Generator.ts:776:				if (node.type === 'AwaitBlock') {
src/generators/Generator.ts:777:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:779:					contextDependencies = new Map(contextDependencies);
src/generators/Generator.ts:780:					contextDependencies.set(node.value, node.metadata.dependencies);
src/generators/Generator.ts:781:					contextDependencies.set(node.error, node.metadata.dependencies);
src/generators/Generator.ts:783:					contextDependenciesStack.push(contextDependencies);
src/generators/Generator.ts:787:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:791:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:796:					node.metadata = contextualise(node.value, contextDependencies, indexes, false);
src/generators/Generator.ts:802:						arg.metadata = contextualise(arg, contextDependencies, indexes, true);
src/generators/Generator.ts:808:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:813:					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
src/generators/Generator.ts:819:					contextDependenciesStack.pop();
src/generators/Generator.ts:820:					contextDependencies = contextDependenciesStack[contextDependenciesStack.length - 1];
src/generators/server-side-rendering/Block.ts:17:	contextDependencies: Map<string, string[]>;
src/generators/server-side-rendering/Block.ts:46:	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
src/generators/server-side-rendering/Block.ts:47:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/server-side-rendering/visitors/EachBlock.ts:25:	const contextDependencies = new Map(block.contextDependencies);
src/generators/server-side-rendering/visitors/EachBlock.ts:26:	contextDependencies.set(node.context, dependencies);
src/generators/server-side-rendering/visitors/EachBlock.ts:31:			contextDependencies.set(node.destructuredContexts[i], dependencies);
src/generators/server-side-rendering/visitors/EachBlock.ts:38:		contextDependencies,
src/generators/server-side-rendering/visitors/index.ts:1:import AwaitBlock from './AwaitBlock';
src/generators/server-side-rendering/visitors/index.ts:15:	AwaitBlock,
src/generators/server-side-rendering/visitors/AwaitBlock.ts:6:export default function visitAwaitBlock(
src/generators/server-side-rendering/visitors/AwaitBlock.ts:19:	const contextDependencies = new Map(block.contextDependencies);
src/generators/server-side-rendering/visitors/AwaitBlock.ts:20:	contextDependencies.set(node.value, dependencies);
src/generators/server-side-rendering/visitors/AwaitBlock.ts:23:		contextDependencies,
src/generators/dom/Block.ts:168:	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
src/generators/dom/Block.ts:169:		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
src/generators/nodes/index.ts:3:import AwaitBlock from './AwaitBlock';
src/generators/nodes/index.ts:27:	AwaitBlock,
src/generators/nodes/AwaitBlock.ts:10:export default class AwaitBlock extends Node {
src/parse/state/mustache.ts:9:	if (!block.children) return; // AwaitBlock
src/parse/state/mustache.ts:56:		} else if (block.type === 'AwaitBlock') {
src/parse/state/mustache.ts:194:			type = 'AwaitBlock';
src/parse/state/mustache.ts:203:		const block: Node = type === 'AwaitBlock' ?
src/parse/state/mustache.ts:286:		let awaitBlockShorthand = type === 'AwaitBlock' && parser.eat('then');
src/parse/state/mustache.ts:298:		if (type === 'AwaitBlock') {
664:			node: Node, contextDependencies: Map<string, string[]>,
							});
						} else if (!indexes.has(name)) {
							dependencies.add(name);
						}

						this.skip();
					}
				},

				leave(node: Node, parent: Node) {
					if (node._scope) scope = scope.parent;
				}
			});

			dependencies.forEach(dependency => {
				expectedProperties.add(dependency);
			});

			return {
				snippet: `[✂${node.start}-${node.end}✂]`,
				dependencies: Array.from(dependencies)
			};
		}

		const contextStack = [];
		const indexStack = [];
		const dependenciesStack = [];

		let contextDependencies = new Map();
		const contextDependenciesStack: Map<string, string[]>[] = [contextDependencies];

		let indexes = new Set();
		const indexesStack: Set<string>[] = [indexes];

		walk(html, {
			enter(node: Node, parent: Node, key: string) {
				// TODO this is hacky as hell
				if (key === 'parent') return this.skip();
				node.parent = parent;

				node.generator = generator;

				if (node.type === 'Element' && (node.name === ':Component' || node.name === ':Self' || generator.components.has(node.name))) {
					node.type = 'Component';
					node.__proto__ = nodes.Component.prototype;
				} else if (node.name === ':Window') { // TODO do this in parse?
					node.type = 'Window';
					node.__proto__ = nodes.Window.prototype;
				} else if (node.name === ':Head') { // TODO do this in parse?
					node.type = 'Head';
					node.__proto__ = nodes.Head.prototype;
				} else if (node.type === 'Element' && node.name === 'slot' && !generator.customElement) {
					node.type = 'Slot';
					node.__proto__ = nodes.Slot.prototype;
				} else if (node.type in nodes) {
					node.__proto__ = nodes[node.type].prototype;
				}

				if (node.type === 'Element') {
					generator.stylesheet.apply(node);
				}

				if (node.type === 'EachBlock') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);

					contextDependencies = new Map(contextDependencies);
					contextDependencies.set(node.context, node.metadata.dependencies);

					if (node.destructuredContexts) {
						for (let i = 0; i < node.destructuredContexts.length; i += 1) {
							const name = node.destructuredContexts[i];
							const value = `${node.context}[${i}]`;

							contextDependencies.set(name, node.metadata.dependencies);
						}
					}

					contextDependenciesStack.push(contextDependencies);

					if (node.index) {
						indexes = new Set(indexes);
						indexes.add(node.index);
						indexesStack.push(indexes);
					}
				}

				if (node.type === 'AwaitBlock') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);

					contextDependencies = new Map(contextDependencies);
					contextDependencies.set(node.value, node.metadata.dependencies);
					contextDependencies.set(node.error, node.metadata.dependencies);

					contextDependenciesStack.push(contextDependencies);
				}

				if (node.type === 'IfBlock') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
				}

				if (node.type === 'MustacheTag' || node.type === 'RawMustacheTag' || node.type === 'AttributeShorthand') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
					this.skip();
				}

				if (node.type === 'Binding') {
					node.metadata = contextualise(node.value, contextDependencies, indexes, false);
					this.skip();
				}

				if (node.type === 'EventHandler' && node.expression) {
					node.expression.arguments.forEach((arg: Node) => {
						arg.metadata = contextualise(arg, contextDependencies, indexes, true);
					});
					this.skip();
				}

				if (node.type === 'Transition' && node.expression) {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
					this.skip();
				}

				if (node.type === 'Component' && node.name === ':Component') {
					node.metadata = contextualise(node.expression, contextDependencies, indexes, false);
				}
			},

			leave(node: Node, parent: Node) {
				if (node.type === 'EachBlock') {
					contextDependenciesStack.pop();
					contextDependencies = contextDependenciesStack[contextDependenciesStack.length - 1];

					if (node.index) {
						indexesStack.pop();
						indexes = indexesStack[indexesStack.length - 1];
					}
				}

				if (node.type === 'Element' && node.name === 'option') {
					// Special case — treat these the same way:
					//   <option>{{foo}}</option>
					//   <option value='{{foo}}'>{{foo}}</option>
					const valueAttribute = node.attributes.find((attribute: Node) => attribute.name === 'value');

					if (!valueAttribute) {
						node.attributes.push(new nodes.Attribute({
							generator,
							name: 'value',
							value: node.children,
							parent: node
						}));
					}
				}
			}
		});
	}
}
	let hasIntro: boolean;
	let hasOutro: boolean;
	let hasTransition: boolean;

	node.attributes.forEach((attribute: Node) => {
		if (attribute.type === 'Ref') {
			if (!refs.has(attribute.name)) refs.set(attribute.name, []);
			refs.get(attribute.name).push(node);
		}

		if (!isComponent && attribute.type === 'Binding') {
			const { name } = attribute;

			if (name === 'value') {
				if (
					node.name !== 'input' &&
					node.name !== 'textarea' &&
					node.name !== 'select'
				) {
					validator.error(
						`'value' is not a valid binding on <${node.name}> elements`,
						attribute.start
					);
				}

				checkTypeAttribute(validator, node);
			} else if (name === 'checked' || name === 'indeterminate') {
				if (node.name !== 'input') {
					validator.error(
						`'${name}' is not a valid binding on <${node.name}> elements`,
						attribute.start
					);
				}

				if (checkTypeAttribute(validator, node) !== 'checkbox') {
					validator.error(
						`'${name}' binding can only be used with <input type="checkbox">`,
						attribute.start
					);
				}
			} else if (name === 'group') {
				if (node.name !== 'input') {
					validator.error(
						`'group' is not a valid binding on <${node.name}> elements`,
						attribute.start
					);
				}

				const type = checkTypeAttribute(validator, node);

				if (type !== 'checkbox' && type !== 'radio') {
					validator.error(
						`'checked' binding can only be used with <input type="checkbox"> or <input type="radio">`,
						attribute.start
					);
				}
			} else if (
				name === 'currentTime' ||
				name === 'duration' ||
				name === 'paused' ||
				name === 'buffered' ||
				name === 'seekable' ||
				name === 'played'
			) {
				if (node.name !== 'audio' && node.name !== 'video') {
					validator.error(
						`'${name}' binding can only be used with <audio> or <video>`,
						attribute.start
					);
				}
			} else {
				validator.error(
					`'${attribute.name}' is not a valid binding`,
					attribute.start
				);
			}
		} else if (attribute.type === 'EventHandler') {
			validateEventHandler(validator, attribute, refCallees);
		} else if (attribute.type === 'Transition') {
			if (isComponent) {
				validator.error(`Transitions can only be applied to DOM elements, not components`, attribute.start);
						${this.builders.update}
					},
				`);
			}
		}

		if (this.hasIntroMethod) {
			if (hasIntros) {
				properties.addBlock(deindent`
					i: function intro(#target, anchor) {
						if (${introing}) return;
						${introing} = true;
						${hasOutros && `${outroing} = false;`}

						${this.builders.intro}

						this.m(#target, anchor);
					},
				`);
			} else {
				properties.addBlock(deindent`
					i: function intro(#target, anchor) {
						this.m(#target, anchor);
					},
				`);
			}
		}

		if (this.hasOutroMethod) {
			if (hasOutros) {
				properties.addBlock(deindent`
					o: function outro(${this.alias('outrocallback')}) {
						if (${outroing}) return;
						${outroing} = true;
						${hasIntros && `${introing} = false;`}

						var ${this.alias('outros')} = ${this.outros};

						${this.builders.outro}
					},
				`);
			} else {
				// TODO should this be a helper?
				properties.addBlock(deindent`
					o: function outro(outrocallback) {
						outrocallback();
					},
				`);
			}
		}

		if (this.builders.unmount.isEmpty()) {
			properties.addBlock(`u: @noop,`);
		} else {
			properties.addBlock(deindent`
				u: function unmount() {
					${this.builders.unmount}
				},
			`);
		}

		if (this.builders.destroy.isEmpty()) {
			properties.addBlock(`d: @noop`);
		} else {
			properties.addBlock(deindent`
				d: function destroy() {
					${this.builders.destroy}
				}
			`);
		}

		return deindent`
			${this.comment && `// ${escape(this.comment)}`}
			function ${this.name}(${this.params.join(', ')}, #component${this.key ? `, ${localKey}` : ''}) {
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
		block.addDependencies(this.block.dependencies);
		this.block.hasUpdateMethod = this.block.dependencies.size > 0;

		if (this.else) {
			this.else.block = block.child({
				comment: createDebuggingComment(this.else, this.generator),
				name: this.generator.getUniqueName(`${this.block.name}_else`),
			});

			this.generator.blocks.push(this.else.block);
			this.else.initChildren(
				this.else.block,
				stripWhitespace,
				nextSibling
			);
			this.else.block.hasUpdateMethod = this.else.block.dependencies.size > 0;
		}
	}

	build(
		block: Block,
		parentNode: string,
		parentNodes: string
	) {
		const { generator } = this;

diff --git a/package.json b/package.json
index 85ae34a3..96b1ab1f 100644
--- a/package.json
+++ b/package.json
@@ -18,7 +18,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js",
     "prepare": "npm run build",
     "dev": "node src/shared/_build.js && rollup -c -w",

~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; grep -n \"getUniqueNameMaker\" -A35 src/generators/Generator.ts | head -60; ls; (npm run build 2>&1 | tail -15); git status --short; npx mocha --opts mocha.opts 2>&1 | tail -40; cat src/generators/nodes/shared/Tag.ts",
 "timeout_s": 600
}
~~~

**Result 11**

~~~
exit code 0, 91.7s
369:	getUniqueNameMaker(params: string[]) {
370-		const localUsedNames = new Set(params);
371-
372-		function add(name: string) {
373-			localUsedNames.add(name);
374-		}
375-
376-		reservedNames.forEach(add);
377-		this.userVars.forEach(add);
378-
379-		return (name: string) => {
380-			if (test) name = `${name}$`;
381-			let alias = name;
382-			for (
383-				let i = 1;
384-				this.usedNames.has(alias) ||
385-				localUsedNames.has(alias);
386-				alias = `${name}_${i++}`
387-			);
388-			localUsedNames.add(alias);
389-			return alias;
390-		};
391-	}
392-
393-	walkJs(dom: boolean) {
394-		const {
395-			code,
396-			source,
397-			computations,
398-			templateProperties,
399-			imports
400-		} = this;
401-
402-		const { js } = this.parsed;
403-
404-		const componentDefinition = new CodeBuilder();
CHANGELOG.md
LICENSE
README.md
appveyor.yml
compiler
mocha.coverage.opts
mocha.opts
node_modules
package-lock.json
package.json
rollup.config.js
rollup.store.config.js
shared.js
src
ssr
store.js
store.umd.js
test
tsconfig.json
yarn.lock
> svelte@1.49.2 build
> node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js


src/index.ts → compiler/svelte.js...
created compiler/svelte.js in 7.8s

src/server-side-rendering/register.js → ssr/register.js...
created ssr/register.js in 90ms

src/shared/index.js → shared.js...
created shared.js in 42ms

store.js → store.umd.js...
created store.umd.js in 199ms
 M package.json
 M yarn.lock

[
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'one'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'two'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    ...

should loosely deep-equal

HTMLOptionsCollection {}
      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
      at test/runtime/index.js:186:37

  7) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)



import Node from './Node';
import Block from '../../dom/Block';

export default class Tag extends Node {
	renameThisMethod(
		block: Block,
		update: ((value: string) => string)
	) {
		const { indexes } = block.contextualise(this.expression);
		const { dependencies, snippet } = this.metadata;

		const hasChangeableIndex = Array.from(indexes).some(index => block.changeableIndexes.get(index));

		const shouldCache = (
			this.expression.type !== 'Identifier' ||
			block.contexts.has(this.expression.name) ||
			hasChangeableIndex
		);

		const value = shouldCache && block.getUniqueName(`${this.var}_value`);
		const content = shouldCache ? value : snippet;

		if (shouldCache) block.addVariable(value, snippet);

		if (dependencies.length || hasChangeableIndex) {
			const changedCheck = (
				(block.hasOutroMethod ? `#outroing || ` : '') +
				dependencies.map((dependency: string) => `changed.${dependency}`).join(' || ')
			);

			const updateCachedValue = `${value} !== (${value} = ${snippet})`;

			const condition = shouldCache ?
				(dependencies.length ? `(${changedCheck}) && ${updateCachedValue}` : updateCachedValue) :
				changedCheck;

			block.builders.update.addConditional(
				condition,
				update(content)
			);
		}

		return { init: content };
	}
}
~~~

#### 12. bash

~~~
{
 "command": "cd /testbed; sed -n 360,400p src/generators/nodes/Element.ts; sed -n 50,90p src/generators/server-side-rendering/visitors/Component.ts; for d in event-handler-custom-each component-binding-each component-events-each; do for f in test/runtime/samples/$d/*; do echo \"== $f\"; cat $f; done; done; grep -rn \"\\.obj\\b\\|\\.prop\\b\" src/generators; grep -n \"SVELTE\\|process.env\\|test = \" src/config.ts src/generators/Generator.ts rollup.config.js test/helpers.js; npx mocha --opts mocha.opts 2>&1 | grep -E \"passing|failing|^  [0-9]+\\)\"; grep -n \"samples\" test/server-side-rendering/index.js",
 "timeout_s": 600
}
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-then-catch-event/main.html",
 "content": "{{#await thePromise}}\n\t<p on:click='foo(bar)'>loading...</p>\n{{then theValue}}\n\t<p on:click='foo(theValue)'>the value is {{theValue}}</p>\n{{catch theError}}\n\t<p on:click='foo(theError.message)'>oh no! {{theError.message}}</p>\n{{/await}}\n\n<script>\n\texport default {\n\t\tmethods: {\n\t\t\tfoo(clicked) {\n\t\t\t\tthis.set({ clicked });\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-then-catch-event/_config.js",
 "content": "let fulfil;\n\nlet thePromise = new Promise(f => {\n\tfulfil = f;\n});\n\nexport default {\n\tdata: {\n\t\tthePromise,\n\t\tbar: 'bar'\n\t},\n\n\thtml: `\n\t\t<p>loading...</p>\n\t`,\n\n\ttest(assert, component, target, window) {\n\t\tconst click = () => {\n\t\t\ttarget.querySelector('p').dispatchEvent(new window.MouseEvent('click'));\n\t\t\treturn component.get('clicked');\n\t\t};\n\n\t\tassert.equal(click(), 'bar');\n\n\t\tfulfil(42);\n\n\t\treturn thePromise\n\t\t\t.then(() => {\n\t\t\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t\t\t<p>the value is 42</p>\n\t\t\t\t`);\n\t\t\t\tassert.equal(click(), 42);\n\n\t\t\t\t// same block, new value\n\t\t\t\tcomponent.set({ thePromise: 43 });\n\t\t\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t\t\t<p>the value is 43</p>\n\t\t\t\t`);\n\t\t\t\tassert.equal(click(), 43);\n\n\t\t\t\tthePromise = Promise.reject(new Error('something broke'));\n\t\t\t\tcomponent.set({ thePromise });\n\t\t\t\tassert.equal(click(), 'bar');\n\n\t\t\t\treturn thePromise.catch(() => {});\n\t\t\t})\n\t\t\t.then(() => {\n\t\t\t\tassert.htmlEqual(target.innerHTML, `\n\t\t\t\t\t<p>oh no! something broke</p>\n\t\t\t\t`);\n\t\t\t\tassert.equal(click(), 'something broke');\n\t\t\t});\n\t}\n};\n"
}
~~~

#### 15. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-event-each/main.html",
 "content": "{{#each promises as item, i}}\n\t{{#await item.promise}}\n\t\t<b>loading...</b>\n\t{{then value}}\n\t\t<button on:click='foo(item.name, i, value, suffix)'>{{value}}</button>\n\t{{catch error}}\n\t\t<button on:click='foo(item.name, i, error.message, suffix)'>{{error.message}}</button>\n\t{{/await}}\n{{/each}}\n\n{{#await list then items}}\n\t{{#each items as item}}\n\t\t<button on:click='foo(items.length, item, \"each\", suffix)'>{{item}}</button>\n\t{{/each}}\n{{/await}}\n\n{{#each promises as item}}\n\t{{#await item.shadow then item}}\n\t\t<button on:click='foo(item, suffix)'>{{item}}</button>\n\t{{/await}}\n{{/each}}\n\n<script>\n\texport default {\n\t\tmethods: {\n\t\t\tfoo(...args) {\n\t\t\t\tthis.set({ clicked: args.join(' ') });\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 16. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-event-each/_config.js",
 "content": "export default {\n\tallowES2015: true,\n\n\tdata: {\n\t\tsuffix: '!',\n\t\tpromises: [\n\t\t\t{ name: 'a', promise: Promise.resolve('one'), shadow: 's1' },\n\t\t\t{ name: 'b', promise: Promise.reject(new Error('two')), shadow: 's2' }\n\t\t],\n\t\tlist: ['x', 'y']\n\t},\n\n\ttest(assert, component, target, window) {\n\t\tconst clickAll = () => Array.from(target.querySelectorAll('button')).map(button => {\n\t\t\tbutton.dispatchEvent(new window.MouseEvent('click'));\n\t\t\treturn component.get('clicked');\n\t\t});\n\n\t\treturn new Promise(f => setTimeout(f)).then(() => {\n\t\t\tassert.deepEqual(clickAll(), [\n\t\t\t\t'a 0 one !',\n\t\t\t\t'b 1 two !',\n\t\t\t\t'2 x each !',\n\t\t\t\t'2 y each !',\n\t\t\t\t's1 !',\n\t\t\t\t's2 !'\n\t\t\t]);\n\n\t\t\tcomponent.set({\n\t\t\t\tsuffix: '?',\n\t\t\t\tpromises: [\n\t\t\t\t\t{ name: 'c', promise: 'three', shadow: 's3' }\n\t\t\t\t],\n\t\t\t\tlist: ['z']\n\t\t\t});\n\n\t\t\tassert.deepEqual(clickAll(), [\n\t\t\t\t'c 0 three ?',\n\t\t\t\t'1 z each ?',\n\t\t\t\t's3 ?'\n\t\t\t]);\n\t\t});\n\t}\n};\n"
}
~~~

#### 17. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-component-event/Widget.html",
 "content": "<button on:click='fire(\"select\", { x: \"x\" })'>{{label}}</button>\n"
}
~~~

#### 18. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-component-event/main.html",
 "content": "{{#await thePromise}}\n\t<p>loading...</p>\n{{then theValue}}\n\t<Widget label='{{theValue}}' on:select='foo(theValue, event.x, bar)'/>\n\t<:Component {Widget} label='{{theValue}}' on:select='foo(theValue, event.x, bar)'/>\n{{catch theError}}\n\t<Widget label='error' on:select='foo(theError.message, event.x, bar)'/>\n{{/await}}\n\n<script>\n\timport Widget from './Widget.html';\n\n\texport default {\n\t\tdata: () => ({ Widget }),\n\t\tcomponents: { Widget },\n\t\tmethods: {\n\t\t\tfoo(a, b, c) {\n\t\t\t\tthis.set({ clicked: [a, b, c] });\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 19. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-component-event/_config.js",
 "content": "const thePromise = Promise.resolve(42);\n\nexport default {\n\tdata: {\n\t\tthePromise,\n\t\tbar: 'bar'\n\t},\n\n\thtml: `\n\t\t<p>loading...</p>\n\t`,\n\n\ttest(assert, component, target, window) {\n\t\tconst clickAll = () => Array.from(target.querySelectorAll('button')).map(button => {\n\t\t\tbutton.dispatchEvent(new window.MouseEvent('click'));\n\t\t\treturn component.get('clicked');\n\t\t});\n\n\t\treturn thePromise\n\t\t\t.then(() => {\n\t\t\t\tassert.deepEqual(clickAll(), [[42, 'x', 'bar'], [42, 'x', 'bar']]);\n\n\t\t\t\tcomponent.set({ thePromise: 43, bar: 'baz' });\n\t\t\t\tassert.deepEqual(clickAll(), [[43, 'x', 'baz'], [43, 'x', 'baz']]);\n\n\t\t\t\tconst rejected = Promise.reject(new Error('something broke'));\n\t\t\t\tcomponent.set({ thePromise: rejected });\n\t\t\t\treturn rejected.catch(() => {});\n\t\t\t})\n\t\t\t.then(() => {\n\t\t\t\tassert.deepEqual(clickAll(), [['something broke', 'x', 'baz']]);\n\t\t\t});\n\t}\n};\n"
}
~~~

#### 20. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-event-custom/main.html",
 "content": "{{#await thePromise then theValue}}\n\t<button on:tap='foo(theValue)'>{{theValue}}</button>\n{{/await}}\n\n<script>\n\texport default {\n\t\tmethods: {\n\t\t\tfoo(clicked) {\n\t\t\t\tthis.set({ clicked });\n\t\t\t}\n\t\t},\n\n\t\tevents: {\n\t\t\ttap(node, callback) {\n\t\t\t\tnode.addEventListener('click', callback, false);\n\n\t\t\t\treturn {\n\t\t\t\t\tteardown() {\n\t\t\t\t\t\tnode.removeEventListener('click', callback, false);\n\t\t\t\t\t}\n\t\t\t\t};\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

#### 21. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-event-custom/_config.js",
 "content": "export default {\n\tdata: {\n\t\tthePromise: 42\n\t},\n\n\thtml: `\n\t\t<button>42</button>\n\t`,\n\n\ttest(assert, component, target, window) {\n\t\tconst click = () => {\n\t\t\ttarget.querySelector('button').dispatchEvent(new window.MouseEvent('click'));\n\t\t\treturn component.get('clicked');\n\t\t};\n\n\t\tassert.equal(click(), 42);\n\n\t\tcomponent.set({ thePromise: 43 });\n\t\tassert.equal(click(), 43);\n\t}\n};\n"
}
~~~

#### 22. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/Field.html",
 "content": "<input bind:value='text'>\n"
}
~~~

#### 23. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/main.html",
 "content": "{{#await thePromise then theValue}}\n\t<input bind:value='theValue.name'>\n\t<Field bind:text='theValue.name'/>\n\t<p>hello {{theValue.name}}</p>\n{{/await}}\n\n<script>\n\timport Field from './Field.html';\n\n\texport default {\n\t\tcomponents: { Field }\n\t};\n</script>\n"
}
~~~

#### 24. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/_config.js",
 "content": "const user = { name: 'alice' };\nconst thePromise = Promise.resolve(user);\n\nexport default {\n\tdata: {\n\t\tthePromise\n\t},\n\n\ttest(assert, component, target, window) {\n\t\tconst input = (i, value) => {\n\t\t\tconst node = target.querySelectorAll('input')[i];\n\t\t\tnode.value = value;\n\t\t\tnode.dispatchEvent(new window.Event('input'));\n\t\t};\n\n\t\tconst check = name => {\n\t\t\tconst inputs = target.querySelectorAll('input');\n\t\t\tassert.equal(inputs[0].value, name);\n\t\t\tassert.equal(inputs[1].value, name);\n\t\t\tassert.equal(target.querySelector('p').textContent, `hello ${name}`);\n\t\t};\n\n\t\treturn thePromise.then(() => {\n\t\t\tcheck('alice');\n\n\t\t\tinput(0, 'bob');\n\t\t\tassert.equal(user.name, 'bob');\n\t\t\tcheck('bob');\n\n\t\t\tinput(1, 'carol');\n\t\t\tassert.equal(user.name, 'carol');\n\t\t\tcheck('carol');\n\n\t\t\t// same block, new value\n\t\t\tconst other = { name: 'dave' };\n\t\t\tcomponent.set({ thePromise: other });\n\t\t\tcheck('dave');\n\n\t\t\tinput(0, 'erin');\n\t\t\tassert.equal(other.name, 'erin');\n\t\t\tcheck('erin');\n\n\t\t\tinput(1, 'frank');\n\t\t\tassert.equal(other.name, 'frank');\n\t\t\tassert.equal(user.name, 'carol');\n\t\t\tcheck('frank');\n\t\t});\n\t}\n};\n"
}
~~~

**Result 12**

~~~
exit code 0, 77.0s
			generator.usesRefs = true; // so component.refs object is created
		});

		this.addTransitions(block);

		if (allUsedContexts.size || eventHandlerUsesComponent) {
			const initialProps: string[] = [];
			const updates: string[] = [];

			if (eventHandlerUsesComponent) {
				initialProps.push(`component: #component`);
			}

			allUsedContexts.forEach((contextName: string) => {
				if (contextName === 'state') return;

				const listName = block.listNames.get(contextName);
				const indexName = block.indexNames.get(contextName);

				initialProps.push(
					`${listName}: ${listName},\n${indexName}: ${indexName}`
				);
				updates.push(
					`${name}._svelte.${listName} = ${listName};\n${name}._svelte.${indexName} = ${indexName};`
				);
			});

			if (initialProps.length) {
				block.builders.hydrate.addBlock(deindent`
					${name}._svelte = {
						${initialProps.join(',\n')}
					};
				`);
			}

			if (updates.length) {
				block.builders.update.addBlock(updates.join('\n'));
			}
		}

		if (this.initialUpdate) {
					const { snippet } = chunk.metadata;
					value = snippet;
				}
			} else {
				value = '`' + attribute.value.map(stringifyAttribute).join('') + '`';
			}

			return `${attribute.name}: ${value}`;
		})
		.concat(
			bindings.map(binding => {
				const { name } = getObject(binding.value);
				const tail = binding.value.type === 'MemberExpression'
					? getTailSnippet(binding.value)
					: '';

				const keypath = block.contexts.has(name)
					? `${name}${tail}`
					: `state.${name}${tail}`;
				return `${binding.name}: ${keypath}`;
			})
		)
		.join(', ');

	const isDynamicComponent = node.name === ':Component';
	if (isDynamicComponent) block.contextualise(node.expression);

	const expression = (
		node.name === ':Self' ? generator.name :
		isDynamicComponent ? `((${node.metadata.snippet}) || __missingComponent)` :
		`%components-${node.name}`
	);

	bindings.forEach(binding => {
		block.addBinding(binding, expression);
	});

	let open = `\${${expression}._render(__result, {${props}}`;

	const options = [];
	if (generator.options.store) {
== test/runtime/samples/event-handler-custom-each/_config.js
export default {
	html: `
		<button>foo</button>
		<button>bar</button>
		<button>baz</button>

		<p>fromDom: </p>
		<p>fromState: </p>
	`,

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'click' );

		const buttons = target.querySelectorAll( 'button' );

		buttons[1].dispatchEvent( event );

		assert.htmlEqual( target.innerHTML, `
			<button>foo</button>
			<button>bar</button>
			<button>baz</button>

			<p>fromDom: bar</p>
			<p>fromState: bar</p>
		` );

		assert.equal( component.get( 'fromDom' ), 'bar' );
		assert.equal( component.get( 'fromState' ), 'bar' );

		component.destroy();
	}
};
== test/runtime/samples/event-handler-custom-each/main.html
{{#each items as item}}
	<button on:tap='set({ fromDom: this.textContent, fromState: item })'>{{item}}</button>
{{/each}}

<p>fromDom: {{fromDom}}</p>
<p>fromState: {{fromState}}</p>

<script>
	export default {
		data: () => ({
			x: 0,
			y: 0,
			fromDom: '',
			fromState: '',
			items: [ 'foo', 'bar', 'baz' ]
		}),

		events: {
			tap ( node, callback ) {
				function clickHandler ( event ) {
					callback();
				}

				node.addEventListener( 'click', clickHandler, false );

				return {
					teardown () {
						node.addEventListener( 'click', clickHandler, false );
					}
				};
			}
		}
	};
</script>
== test/runtime/samples/component-binding-each/Widget.html
<input bind:value>== test/runtime/samples/component-binding-each/_config.js
export default {
	html: `
		<input><input><input>
		<p>foo, bar, baz</p>
	`,

	test ( assert, component, target, window ) {
		const event = new window.MouseEvent( 'input' );
		const inputs = target.querySelectorAll( 'input' );

		inputs[0].value = 'blah';
		inputs[0].dispatchEvent( event );

		assert.deepEqual( component.get( 'a' ), [ 'blah', 'bar', 'baz' ] );
		assert.htmlEqual( target.innerHTML, `
			<input><input><input>
			<p>blah, bar, baz</p>
		` );

		component.destroy();
	}
};
== test/runtime/samples/component-binding-each/main.html
{{#each a as x}}
	<Widget bind:value='x'/>
{{/each}}

<p>{{a.join(', ')}}</p>

<script>
	import Widget from './Widget.html';

	export default {
		data () {
			return {
				a: [ 'foo', 'bar', 'baz' ]
			};
		},

		components: {
			Widget
		}
	};
</script>
== test/runtime/samples/component-events-each/Widget.html
<button on:click='fire("foo")'>click me</button>
== test/runtime/samples/component-events-each/_config.js
export default {
	data: {
		items: [ 'a', 'b', 'c' ]
	},

	html: `
		<div><button>click me</button><button>click me</button><button>click me</button></div>
	`,

	test ( assert, component, target, window ) {
		const buttons = target.querySelectorAll( 'button' );

		const clicks = [];

		component.on( 'foo', item => {
			clicks.push( item );
		});

		const event = new window.MouseEvent( 'click' );

		buttons[0].dispatchEvent( event );
		buttons[2].dispatchEvent( event );

		assert.deepEqual( clicks, [ 'a', 'c' ]);
		component.destroy();
	}
};
== test/runtime/samples/component-events-each/main.html
<div>
	{{#each items as item}}
		<Widget on:foo='foo(item)'/>
	{{/each}}
</div>

<script>
	import Widget from './Widget.html';

	export default {
		components: { Widget },

		methods: {
			foo ( item ) {
				this.fire( 'foo', item );
			}
		}
	};
</script>
src/generators/nodes/Component.ts:180:						if (${binding.prop} in ${binding.obj}) {
src/config.ts:1:export const test = typeof process !== 'undefined' && process.env.TEST;
test/helpers.js:11:	process.env.TEST = test ? 'true' : '';
  1522 passing (1m)
  8 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements new:
  5) custom-elements new-styled:
  6) runtime binding-select (shared helpers):
  7) runtime binding-select (shared helpers , hydration):
  8) runtime binding-select (inline helpers):
32:	fs.readdirSync("test/server-side-rendering/samples").forEach(dir => {
45:			dir = path.resolve("test/server-side-rendering/samples", dir);
94:	fs.readdirSync("test/runtime/samples").forEach(dir => {
97:		const config = loadConfig(`./runtime/samples/${dir}/_config.js`);
106:			const cwd = path.resolve("test/runtime/samples", dir);
108:			glob.sync('**/*.html', { cwd: `test/runtime/samples/${dir}` }).forEach(file => {
109:				const resolved = require.resolve(`../runtime/samples/${dir}/${file}`);
118:				const component = require(`../runtime/samples/${dir}/main.html`);

~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/await-then-catch-event/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/await-then-catch-event/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 15**

~~~
Created /testbed/test/runtime/samples/await-event-each/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 16**

~~~
Created /testbed/test/runtime/samples/await-event-each/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 17**

~~~
Created /testbed/test/runtime/samples/await-component-event/Widget.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 18**

~~~
Created /testbed/test/runtime/samples/await-component-event/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 19**

~~~
Created /testbed/test/runtime/samples/await-component-event/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 20**

~~~
Created /testbed/test/runtime/samples/await-event-custom/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 21**

~~~
Created /testbed/test/runtime/samples/await-event-custom/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 22**

~~~
Created /testbed/test/runtime/samples/await-binding/Field.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 23**

~~~
Created /testbed/test/runtime/samples/await-binding/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

**Result 24**

~~~
Created /testbed/test/runtime/samples/await-binding/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 25. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"await\" 2>&1 | grep -E \"passing|failing|✓|[0-9]+\\)|Error\" | head -60; sed -n 60,80p src/generators/nodes/Component.ts | head -2; grep -n \"^interface\\|^type\\|Binding\" src/interfaces.ts src/generators/nodes/Component.ts | head",
 "timeout_s": 600
}
~~~

**Result 25**

~~~
exit code 0, 6.6s
  1) Uncaught error outside test suite
  2) Uncaught error outside test suite
  3) Uncaught error outside test suite
  4) Uncaught error outside test suite
    ✓ await-then-catch (177ms)
  101: // (1:0) {{#await thePromise then theValue}}
  117: // (1:35)  	<input bind:value='theValue.name'> 	<Field bind:text='theValue.name'/> 	<p>hello {{theValue.name}}
  233:             detachNode$(text$_1);
  244: // (1:0) {{#await thePromise then theValue}}
    5) await-binding (shared helpers)
    6) await-binding (shared helpers , hydration)
    7) await-binding (inline helpers)
Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'undefined')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:209:9)
    at HTMLButtonElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:119:9)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:82:17)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
    at HTMLButtonElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:143:21)
    at clickAll (/testbed/test/runtime/samples/await-component-event/_config.js:14:72)
    at /testbed/test/runtime/samples/await-component-event/_config.js:21:22 TypeError: Cannot read properties of undefined (reading 'undefined')
    at Widget$.<anonymous> (/testbed/test/runtime/samples/await-component-event/main.html:140:107)
    at Widget$.fire (/testbed/shared.js:454:15)
    at HTMLButtonElement.click_handler$ (/testbed/test/runtime/samples/await-component-event/Widget.html:20:14)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:193:27)
    at HTMLButtonElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:119:9)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:82:17)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
    at HTMLButtonElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:143:21)
    at clickAll (/testbed/test/runtime/samples/await-component-event/_config.js:14:72)
Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'undefined')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:209:9)
    at HTMLButtonElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:119:9)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:82:17)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
    at HTMLButtonElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:143:21)
    at clickAll (/testbed/test/runtime/samples/await-component-event/_config.js:14:72)
    at /testbed/test/runtime/samples/await-component-event/_config.js:21:22 TypeError: Cannot read properties of undefined (reading 'undefined')
    at Widget$.switch_instance$_select$ (/testbed/test/runtime/samples/await-component-event/main.html:166:125)
    at Widget$.fire (/testbed/shared.js:454:15)
    at HTMLButtonElement.click_handler$ (/testbed/test/runtime/samples/await-component-event/Widget.html:20:14)
    at invokeEventListeners (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:193:27)
    at HTMLButtonElementImpl._dispatch (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:119:9)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/events/EventTarget-impl.js:82:17)
    at HTMLButtonElementImpl.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/nodes/HTMLElement-impl.js:30:27)
    at HTMLButtonElement.dispatchEvent (/testbed/node_modules/jsdom/lib/jsdom/living/generated/EventTarget.js:143:21)
    at clickAll (/testbed/test/runtime/samples/await-component-event/_config.js:14:72)
  106: // (1:21)  	<p>loading...</p> {{then theValue}}
  130: // (3:0) {{then theValue}}
  241: // (6:0) {{catch theError}}
  242: function create_catch_block$(state, theError$, component$) {
  250:         var undefined = widget$_context$.undefined, undefined = widget$_context$.undefined, theError = undefined[undefined]
  253:         component$.foo(theError$.message, event.x, state.bar);
  271:         p: function update(changed, state, theError$) {
    8) await-component-event (shared helpers)
    9) await-component-event (shared helpers , hydration)
    10) await-component-event (inline helpers)
Error: Uncaught [TypeError: Cannot read properties of undefined (reading 'undefined')]
    at reportException (/testbed/node_modules/jsdom/lib/jsdom/living/helpers/runtime-script-errors.js:66:24)

	build(
src/generators/nodes/Component.ts:38:				} else if (attribute.type === 'Binding') {
src/generators/nodes/Component.ts:95:			.filter(a => a.type === 'Binding')
src/generators/nodes/Component.ts:96:			.map(a => mungeBinding(a, block));
src/generators/nodes/Component.ts:132:				generator.hasComplexBindings = true;
src/generators/nodes/Component.ts:143:				bindings.forEach((binding: Binding) => {
src/generators/nodes/Component.ts:224:						${name_updating} = { ${bindings.map((binding: Binding) => `${binding.name}: true`).join(', ')} };
src/generators/nodes/Component.ts:492:function mungeBinding(binding: Node, block: Block): Binding {

~~~

#### 26. bash

~~~
cd /testbed; sed -n 1,40p src/generators/nodes/Fragment.ts; grep -n "obj\|prop:" src/generators/nodes/Component.ts; grep -rn "interface Binding\|interface Attribute" src; grep -rn "noUnused\|strict" tsconfig.json
~~~

**Result 26**

~~~
exit code 1, 0.3s
import Node from './shared/Node';
import { DomGenerator } from '../dom/index';
import Block from '../dom/Block';

export default class Fragment extends Node {
	block: Block;
	children: Node[];

	init() {
		this.block = new Block({
			generator: this.generator,
			name: '@create_main_fragment',
			key: null,

			contexts: new Map(),
			indexes: new Map(),
			changeableIndexes: new Map(),

			params: ['state'],
			indexNames: new Map(),
			listNames: new Map(),

			dependencies: new Set(),
		});

		this.generator.blocks.push(this.block);
		this.initChildren(this.block, true, null);

		this.block.hasUpdateMethod = true;
	}

	build() {
		this.init();

		this.children.forEach(child => {
			child.build(this.block, null, 'nodes');
		});
	}
}163:								.map((prop: string) => `newState.${prop} = state.${prop};`)
171:							${binding.dependencies.map((prop: string) => `newState.${prop} = state.${prop};`).join('\n')}
180:						if (${binding.prop} in ${binding.obj}) {
499:	let obj;
503:		obj = block.listNames.get(name);
508:		obj = `[✂${binding.value.object.start}-${binding.value.object.end}✂]`;
510:		obj = 'state';
519:		obj,
577:		node = node.object;

~~~

#### 27. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\tcontexts?: Map<string, string>;\n\tindexes?: Map<string, string>;",
 "new": "\tcontexts?: Map<string, string>;\n\tcontextTypes?: Map<string, ContextType>;\n\tindexes?: Map<string, string>;"
}
~~~

**Result 27**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "export interface BlockOptions {",
 "new": "export type ContextType = 'each' | 'await';\n\nexport interface BlockOptions {"
}
~~~

**Result 28**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\tcontexts: Map<string, string>;\n\tindexes: Map<string, string>;",
 "new": "\tcontexts: Map<string, string>;\n\tcontextTypes: Map<string, ContextType>;\n\tindexes: Map<string, string>;"
}
~~~

**Result 29**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 30. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\t\tthis.contexts = options.contexts;\n",
 "new": "\t\tthis.contexts = options.contexts;\n\t\tthis.contextTypes = options.contextTypes;\n"
}
~~~

**Result 30**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 31. edit

~~~
{
 "path": "/testbed/src/generators/dom/Block.ts",
 "old": "\ttoString() {\n\t\tlet introing;",
 "new": "\t// The variables that have to be stored alongside a node (and kept up to\n\t// date), so that its event handlers can get at the current value of a context.\n\t// Each block contexts are looked up in their list, so that they can be\n\t// assigned to; await block contexts are stored directly\n\tgetContextVariables(name: string) {\n\t\treturn this.contextTypes.get(name) === 'await' ?\n\t\t\t[this.contexts.get(name)] :\n\t\t\t[this.listNames.get(name), this.indexNames.get(name)];\n\t}\n\n\ttoString() {\n\t\tlet introing;"
}
~~~

**Result 31**

~~~
Edited /testbed/src/generators/dom/Block.ts (1 replacement(s)).
~~~

#### 32. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Fragment.ts",
 "old": "\t\t\tcontexts: new Map(),\n",
 "new": "\t\t\tcontexts: new Map(),\n\t\t\tcontextTypes: new Map(),\n"
}
~~~

**Result 32**

~~~
Edited /testbed/src/generators/nodes/Fragment.ts (1 replacement(s)).
~~~

#### 33. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\tcontexts.set(this.context, context);\n\n",
 "new": "\t\tcontexts.set(this.context, context);\n\n\t\tconst contextTypes = new Map(block.contextTypes);\n\t\tcontextTypes.set(this.context, 'each');\n\n"
}
~~~

**Result 33**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 34. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\t\t\tcontexts.set(this.destructuredContexts[i], `${context}[${i}]`);\n",
 "new": "\t\t\t\tcontexts.set(this.destructuredContexts[i], `${context}[${i}]`);\n\t\t\t\tcontextTypes.set(this.destructuredContexts[i], 'each');\n"
}
~~~

**Result 34**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 35. edit

~~~
{
 "path": "/testbed/src/generators/nodes/EachBlock.ts",
 "old": "\t\t\tcontexts,\n\t\t\tindexes,",
 "new": "\t\t\tcontexts,\n\t\t\tcontextTypes,\n\t\t\tindexes,"
}
~~~

**Result 35**

~~~
Edited /testbed/src/generators/nodes/EachBlock.ts (1 replacement(s)).
~~~

#### 36. edit

~~~
{
 "path": "/testbed/src/generators/nodes/AwaitBlock.ts",
 "old": "\t\t\tcontexts.set(arg, context);\n",
 "new": "\t\t\tcontexts.set(arg, context);\n\n\t\t\tconst contextTypes = new Map(block.contextTypes);\n\t\t\tcontextTypes.set(arg, 'await');\n"
}
~~~

**Result 36**

~~~
Edited /testbed/src/generators/nodes/AwaitBlock.ts (1 replacement(s)).
~~~

#### 37. edit

~~~
{
 "path": "/testbed/src/generators/nodes/AwaitBlock.ts",
 "old": "\t\t\t\tcontexts\n\t\t\t});",
 "new": "\t\t\t\tcontexts,\n\t\t\t\tcontextTypes\n\t\t\t});"
}
~~~

**Result 37**

~~~
Edited /testbed/src/generators/nodes/AwaitBlock.ts (1 replacement(s)).
~~~

#### 38. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\t\t\t\tconst listName = block.listNames.get(name);\n\t\t\t\tconst indexName = block.indexNames.get(name);\n\t\t\t\tconst contextName = block.contexts.get(name);\n\n\t\t\t\treturn `var ${listName} = ${ctx}._svelte.${listName}, ${indexName} = ${ctx}._svelte.${indexName}, ${contextName} = ${listName}[${indexName}];`;\n\t\t\t});",
 "new": "\t\t\t\tconst variables = block.getContextVariables(name);\n\t\t\t\tconst assignments = variables.map(variable => `${variable} = ${ctx}._svelte.${variable}`);\n\n\t\t\t\tif (block.contextTypes.get(name) === 'each') {\n\t\t\t\t\tconst [listName, indexName] = variables;\n\t\t\t\t\tassignments.push(`${block.contexts.get(name)} = ${listName}[${indexName}]`);\n\t\t\t\t}\n\n\t\t\t\treturn `var ${assignments.join(', ')};`;\n\t\t\t});"
}
~~~

**Result 38**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 39. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Element.ts",
 "old": "\t\t\t\tconst listName = block.listNames.get(contextName);\n\t\t\t\tconst indexName = block.indexNames.get(contextName);\n\n\t\t\t\tinitialProps.push(\n\t\t\t\t\t`${listName}: ${listName},\\n${indexName}: ${indexName}`\n\t\t\t\t);\n\t\t\t\tupdates.push(\n\t\t\t\t\t`${name}._svelte.${listName} = ${listName};\\n${name}._svelte.${indexName} = ${indexName};`\n\t\t\t\t);\n\t\t\t});",
 "new": "\t\t\t\tblock.getContextVariables(contextName).forEach(variable => {\n\t\t\t\t\tinitialProps.push(`${variable}: ${variable}`);\n\t\t\t\t\tupdates.push(`${name}._svelte.${variable} = ${variable};`);\n\t\t\t\t});\n\t\t\t});"
}
~~~

**Result 39**

~~~
Edited /testbed/src/generators/nodes/Element.ts (1 replacement(s)).
~~~

#### 40. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Binding.ts",
 "old": "\t\tconst list = `context.${block.listNames.get(name)}`;\n\t\tconst index = `context.${block.indexNames.get(name)}`;\n\n\t\treturn {\n\t\t\tusesContext: true,\n\t\t\tusesState: true,\n\t\t\tusesStore: storeDependencies.length > 0,\n\t\t\tmutation: `${list}[${index}]${tail} = ${value};`,",
 "new": "\t\tconst [head, index] = block.getContextVariables(name).map(variable => `context.${variable}`);\n\t\tconst target = index ? `${head}[${index}]` : head;\n\n\t\treturn {\n\t\t\tusesContext: true,\n\t\t\tusesState: true,\n\t\t\tusesStore: storeDependencies.length > 0,\n\t\t\tmutation: `${target}${tail} = ${value};`,"
}
~~~

**Result 40**

~~~
Edited /testbed/src/generators/nodes/Binding.ts (1 replacement(s)).
~~~

#### 41. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\t\t\t\tsetParentFromChild = deindent`\n\t\t\t\t\t\t\tvar list = ${name_context}.${block.listNames.get(key)};\n\t\t\t\t\t\t\tvar index = ${name_context}.${block.indexNames.get(key)};\n\t\t\t\t\t\t\tlist[index]${tail} = childState.${binding.name};\n",
 "new": "\t\t\t\t\t\tconst [head, index] = block.getContextVariables(key).map(variable => `${name_context}.${variable}`);\n\n\t\t\t\t\t\tconst assignment = index ?\n\t\t\t\t\t\t\tdeindent`\n\t\t\t\t\t\t\t\tvar list = ${head};\n\t\t\t\t\t\t\t\tvar index = ${index};\n\t\t\t\t\t\t\t\tlist[index]${tail} = childState.${binding.name};` :\n\t\t\t\t\t\t\t`${head}${tail} = childState.${binding.name};`;\n\n\t\t\t\t\t\tsetParentFromChild = deindent`\n\t\t\t\t\t\t\t${assignment}\n"
}
~~~

**Result 41**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 42. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\t\t\t\tif (${binding.prop} in ${binding.obj}) {",
 "new": "\t\t\t\t\t\tif (${binding.isDefined}) {"
}
~~~

**Result 42**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 43. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\t\t\tconst listName = block.listNames.get(contextName);\n\t\t\t\t\tconst indexName = block.indexNames.get(contextName);\n\n\t\t\t\t\treturn `${listName}: ${listName},\\n${indexName}: ${indexName}`;",
 "new": "\t\t\t\t\treturn block.getContextVariables(contextName)\n\t\t\t\t\t\t.map(variable => `${variable}: ${variable}`)\n\t\t\t\t\t\t.join(',\\n');"
}
~~~

**Result 43**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 44. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\t\t\tconst listName = block.listNames.get(contextName);\n\t\t\t\t\tconst indexName = block.indexNames.get(contextName);\n\n\t\t\t\t\treturn `${name_context}.${listName} = ${listName};\\n${name_context}.${indexName} = ${indexName};`;",
 "new": "\t\t\t\t\treturn block.getContextVariables(contextName)\n\t\t\t\t\t\t.map(variable => `${name_context}.${variable} = ${variable};`)\n\t\t\t\t\t\t.join('\\n');"
}
~~~

**Result 44**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 45. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\tconst contextual = block.contexts.has(name);\n\n\tlet obj;\n\tlet prop;\n\n\tif (contextual) {\n\t\tobj = block.listNames.get(name);\n\t\tprop = block.indexNames.get(name);\n\t} else if (binding.value.type === 'MemberExpression') {\n\t\tprop = `[✂${binding.value.property.start}-${binding.value.property.end}✂]`;\n\t\tif (!binding.value.computed) prop = `'${prop}'`;\n\t\tobj = `[✂${binding.value.object.start}-${binding.value.object.end}✂]`;\n\t} else {\n\t\tobj = 'state';\n\t\tprop = `'${name}'`;\n\t}\n",
 "new": "\tconst contextType = block.contextTypes.get(name);\n\n\tlet isDefined;\n\n\tif (contextType === 'each') {\n\t\tconst [listName, indexName] = block.getContextVariables(name);\n\t\tisDefined = `${indexName} in ${listName}`;\n\t} else if (binding.value.type === 'MemberExpression') {\n\t\tlet prop = `[✂${binding.value.property.start}-${binding.value.property.end}✂]`;\n\t\tif (!binding.value.computed) prop = `'${prop}'`;\n\t\tisDefined = `${prop} in [✂${binding.value.object.start}-${binding.value.object.end}✂]`;\n\t} else if (contextType === 'await') {\n\t\tisDefined = `${snippet} !== undefined`;\n\t} else {\n\t\tisDefined = `'${name}' in state`;\n\t}\n"
}
~~~

**Result 45**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 46. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\tobj,\n\t\tprop,\n",
 "new": "\t\tisDefined,\n"
}
~~~

**Result 46**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 47. edit

~~~
{
 "path": "/testbed/src/generators/nodes/Component.ts",
 "old": "\t\t\tconst listName = block.listNames.get(name);\n\t\t\tconst indexName = block.indexNames.get(name);\n\n\t\t\treturn `var ${listName} = ${name_context}.${listName}, ${indexName} = ${name_context}.${indexName}, ${name} = ${listName}[${indexName}]`;\n\t\t});",
 "new": "\t\t\tconst variables = block.getContextVariables(name);\n\t\t\tconst assignments = variables.map(variable => `${variable} = ${name_context}.${variable}`);\n\n\t\t\tif (block.contextTypes.get(name) === 'each') {\n\t\t\t\tconst [listName, indexName] = variables;\n\t\t\t\tassignments.push(`${name} = ${listName}[${indexName}]`);\n\t\t\t}\n\n\t\t\treturn `var ${assignments.join(', ')};`;\n\t\t});"
}
~~~

**Result 47**

~~~
Edited /testbed/src/generators/nodes/Component.ts (1 replacement(s)).
~~~

#### 48. edit

~~~
{
 "path": "/testbed/test/runtime/samples/await-event-each/_config.js",
 "old": "export default {\n\tallowES2015: true,\n\n\tdata: {\n\t\tsuffix: '!',\n\t\tpromises: [\n\t\t\t{ name: 'a', promise: Promise.resolve('one'), shadow: 's1' },\n\t\t\t{ name: 'b', promise: Promise.reject(new Error('two')), shadow: 's2' }",
 "new": "const rejected = Promise.reject(new Error('two'));\nrejected.catch(() => {});\n\nexport default {\n\tdata: {\n\t\tsuffix: '!',\n\t\tpromises: [\n\t\t\t{ name: 'a', promise: Promise.resolve('one'), shadow: 's1' },\n\t\t\t{ name: 'b', promise: rejected, shadow: 's2' }"
}
~~~

**Result 48**

~~~
Edited /testbed/test/runtime/samples/await-event-each/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 49. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -E \"passing|failing|✓ await\" /tmp/out.txt; sed -n '/ failing/,$p' /tmp/out.txt | head -150",
 "timeout_s": 600
}
~~~

**Result 49**

~~~
exit code 0, 78.4s
> svelte@1.49.2 build
> node src/shared/_build.js && rollup -c && rollup -c rollup.store.config.js


src/index.ts → compiler/svelte.js...
created compiler/svelte.js in 9s

src/server-side-rendering/register.js → ssr/register.js...
created ssr/register.js in 114ms

src/shared/index.js → shared.js...
created shared.js in 50ms

store.js → store.umd.js...
created store.umd.js in 219ms
    ✓ await-then-catch
    ✓ await-component-event (shared helpers)
    ✓ await-component-event (shared helpers , hydration)
    ✓ await-component-event (inline helpers)
    ✓ await-event-custom (shared helpers)
    ✓ await-event-custom (shared helpers , hydration)
    ✓ await-event-custom (inline helpers)
    ✓ await-event-each (shared helpers)
    ✓ await-event-each (shared helpers , hydration)
    ✓ await-event-each (inline helpers)
    ✓ await-then-catch (shared helpers)
    ✓ await-then-catch (shared helpers , hydration)
    ✓ await-then-catch (inline helpers)
    ✓ await-then-catch-anchor (shared helpers)
    ✓ await-then-catch-anchor (shared helpers , hydration)
    ✓ await-then-catch-anchor (inline helpers)
    ✓ await-then-catch-event (shared helpers)
    ✓ await-then-catch-event (shared helpers , hydration)
    ✓ await-then-catch-event (inline helpers)
    ✓ await-then-catch-if (shared helpers)
    ✓ await-then-catch-if (shared helpers , hydration)
    ✓ await-then-catch-if (inline helpers)
    ✓ await-then-catch-in-slot (shared helpers)
    ✓ await-then-catch-in-slot (shared helpers , hydration)
    ✓ await-then-catch-in-slot (inline helpers)
    ✓ await-then-catch-multiple (shared helpers)
    ✓ await-then-catch-multiple (shared helpers , hydration)
    ✓ await-then-catch-multiple (inline helpers)
    ✓ await-then-catch-non-promise (shared helpers)
    ✓ await-then-catch-non-promise (shared helpers , hydration)
    ✓ await-then-catch-non-promise (inline helpers)
    ✓ await-then-shorthand (shared helpers)
    ✓ await-then-shorthand (shared helpers , hydration)
    ✓ await-then-shorthand (inline helpers)
    ✓ await-binding
    ✓ await-component-event
    ✓ await-event-custom
    ✓ await-event-each
    ✓ await-then-catch
    ✓ await-then-catch-anchor
    ✓ await-then-catch-event
    ✓ await-then-catch-if
    ✓ await-then-catch-in-slot
    ✓ await-then-catch-multiple
    ✓ await-then-catch-non-promise
    ✓ await-then-shorthand
  1539 passing (1m)
  11 failing
  11 failing

  1) custom-elements escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  2) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  3) custom-elements html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  4) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  5) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
      at listOnTimeout (node:internal/timers:559:17)
      at processTimers (node:internal/timers:502:7)

  6) runtime await-binding (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: 'alice' == 'bob'
      + expected - actual

      -alice
      +bob

      at test/runtime/samples/await-binding/_config.js:27:11

  7) runtime await-binding (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime await-binding (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  9) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

[
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'one'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    },
    __value: 'two'
  },
  HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: NamedNodeMap {},
      childNodes: NodeList {}
    ...

should loosely deep-equal

HTMLOptionsCollection {}
      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
      at test/runtime/index.js:186:37

  10) runtime binding-select (shared helpers , hydration):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)

  11) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:58:11)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 50. bash

~~~
cd /testbed; sed -n 20,30p test/runtime/samples/await-binding/_config.js; node -e "
const s=require('./compiler/svelte.js');const c=s.compile(require('fs').readFileSync('test/runtime/samples/await-binding/main.html','utf8'),{format:'es',shared:true,name:'Main'}).code;console.log(c)"; grep -n "_beforecreate\|_lock" -B3 -A6 src/shared/index.js; grep -n "_beforecreate" -r src/generators
~~~

**Result 50**

~~~
exit code 0, 0.5s
			assert.equal(target.querySelector('p').textContent, `hello ${name}`);
		};

		return thePromise.then(() => {
			check('alice');

			input(0, 'bob');
			assert.equal(user.name, 'bob');
			check('bob');

			input(1, 'carol');
/* generated by Svelte v1.49.2 */
import { addListener, appendNode, assign, callAll, createComment, createElement, createText, detachNode, init, insertNode, isPromise, noop, proto, removeListener } from "svelte/shared.js";
import Field from './Field.html';



function create_main_fragment(state, component) {
	var await_block_anchor, await_block_1, await_block_type, await_token, promise, resolved;

	function replace_await_block(token, type, value, state) {
		if (token !== await_token) return;

		var old_block = await_block_1;
		await_block_1 = (await_block_type = type)(state, resolved = value, component);

		if (old_block) {
			old_block.u();
			old_block.d();
			await_block_1.c();
			await_block_1.m(await_block_anchor.parentNode, await_block_anchor);
		}
	}

	function handle_promise(promise, state) {
		var token = await_token = {};

		if (isPromise(promise)) {
			promise.then(function(value) {
				replace_await_block(token, create_then_block, value, state);
			}, function (error) {
				replace_await_block(token, create_catch_block, error, state);
			});

			// if we previously had a then/catch block, destroy it
			if (await_block_type !== create_pending_block) {
				replace_await_block(token, create_pending_block, null, state);
				return true;
			}
		} else {
			resolved = promise;
			if (await_block_type !== create_then_block) {
				replace_await_block(token, create_then_block, resolved, state);
				return true;
			}
		}
	}

	handle_promise(promise = state.thePromise, state);

	return {
		c: function create() {
			await_block_anchor = createComment();

			await_block_1.c();
		},

		m: function mount(target, anchor) {
			insertNode(await_block_anchor, target, anchor);

			await_block_1.m(target, anchor);
		},

		p: function update(changed, state) {
			if (('thePromise' in changed) && promise !== (promise = state.thePromise) && handle_promise(promise, state)) {
				// nothing
			} else {
				await_block_1.p(changed, state, resolved);
			}
		},

		u: function unmount() {
			detachNode(await_block_anchor);

			await_block_1.u();
		},

		d: function destroy() {
			await_token = null;
			await_block_1.d();
		}
	};
}

// (1:0) {{#await thePromise then theValue}}
function create_pending_block(state, _, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

// (1:35)  	<input bind:value='theValue.name'> 	<Field bind:text='theValue.name'/> 	<p>hello {{theValue.name}}
function create_then_block(state, theValue, component) {
	var input, input_updating = false, text, field_updating = {}, text_1, p, text_2, text_3_value = theValue.name, text_3;

	function input_input_handler() {
		var context = input._svelte;
		var state = component.get();
		input_updating = true;
		context.theValue.name = input.value;
		component.set({ thePromise: state.thePromise });
		input_updating = false;
	}

	var field_initial_data = {};
	if ('name' in theValue) {
		field_initial_data.text = theValue.name;
		field_updating.text = true;
	}
	var field = new Field({
		root: component.root,
		data: field_initial_data,
		_bind: function(changed, childState) {
			var state = component.get(), newState = {};
			if (!field_updating.text && changed.text) {
				field_context.theValue.name = childState.text;

				newState.thePromise = state.thePromise;
			}
			field_updating = assign({}, changed);
			component._set(newState);
			field_updating = {};
		}
	});

	component.root._beforecreate.push(function() {
		var state = component.get(), childState = field.get(), newState = {};
		if (!childState) return;
		if (!field_updating.text) {
			field_context.theValue.name = childState.text;

			newState.thePromise = state.thePromise;
		}
		field_updating = { text: true };
		component._set(newState);
		field_updating = {};
	});

	var field_context = {
		theValue: theValue
	};

	return {
		c: function create() {
			input = createElement("input");
			text = createText("\n\t");
			field._fragment.c();
			text_1 = createText("\n\t");
			p = createElement("p");
			text_2 = createText("hello ");
			text_3 = createText(text_3_value);
			this.h();
		},

		h: function hydrate() {
			addListener(input, "input", input_input_handler);

			input._svelte = {
				theValue: theValue
			};
		},

		m: function mount(target, anchor) {
			insertNode(input, target, anchor);

			input.value = theValue.name;

			insertNode(text, target, anchor);
			field._mount(target, anchor);
			insertNode(text_1, target, anchor);
			insertNode(p, target, anchor);
			appendNode(text_2, p);
			appendNode(text_3, p);
		},

		p: function update(changed, state, theValue) {
			if (!input_updating) input.value = theValue.name;

			input._svelte.theValue = theValue;

			var field_changes = {};
			if (!field_updating.text && changed.thePromise) {
				field_changes.text = theValue.name;
				field_updating.text = true;
			}
			field._set(field_changes);
			field_updating = {};

			field_context.theValue = theValue;

			if ((changed.thePromise) && text_3_value !== (text_3_value = theValue.name)) {
				text_3.data = text_3_value;
			}
		},

		u: function unmount() {
			detachNode(input);
			detachNode(text);
			field._unmount();
			detachNode(text_1);
			detachNode(p);
		},

		d: function destroy() {
			removeListener(input, "input", input_input_handler);
			field.destroy(false);
		}
	};
}

// (1:0) {{#await thePromise then theValue}}
function create_catch_block(state, __1, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function Main(options) {
	init(this, options);
	this._state = assign({}, options.data);

	if (!options.root) {
		this._oncreate = [];
		this._beforecreate = [];
		this._aftercreate = [];
	}

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

		this._lock = true;
		callAll(this._beforecreate);
		callAll(this._oncreate);
		callAll(this._aftercreate);
		this._lock = false;
	}
}

assign(Main.prototype, proto);
export default Main;
136-
137-export function set(newState) {
138-	this._set(assign({}, newState));
139:	if (this.root._lock) return;
140:	this.root._lock = true;
141:	callAll(this.root._beforecreate);
142-	callAll(this.root._oncreate);
143-	callAll(this.root._aftercreate);
144:	this.root._lock = false;
145-}
146-
147-export function _set(newState) {
148-	var oldState = this._state,
149-		changed = {},
150-		dirty = false;
src/generators/dom/index.ts:244:				${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
src/generators/dom/index.ts:278:					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
src/generators/dom/shared.ts:47:	"set": "function set(newState) {\n\tthis._set(assign({}, newState));\n\tif (this.root._lock) return;\n\tthis.root._lock = true;\n\tcallAll(this.root._beforecreate);\n\tcallAll(this.root._oncreate);\n\tcallAll(this.root._aftercreate);\n\tthis.root._lock = false;\n}",
src/generators/nodes/Component.ts:227:					#component.root._beforecreate.push(function() {
src/generators/nodes/Element.ts:538:					`if (!(${allInitialStateIsDefined})) #component.root._beforecreate.push(${handler});`

~~~

**Solver note**

~~~
The only new failure is in my `await-binding` sample: components created after a promise resolves don't run queued setup hooks until the next `set()`, which comes from `_beforecreate` flushing, not context lookup. I'm switching that sample to a synchronous value.


~~~

#### 51. create

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/_config.js",
 "content": "const user = { name: 'alice' };\n\nexport default {\n\tdata: {\n\t\tthePromise: user\n\t},\n\n\ttest(assert, component, target, window) {\n\t\tconst input = (i, value) => {\n\t\t\tconst node = target.querySelectorAll('input')[i];\n\t\t\tnode.value = value;\n\t\t\tnode.dispatchEvent(new window.Event('input'));\n\t\t};\n\n\t\tconst check = name => {\n\t\t\tconst inputs = target.querySelectorAll('input');\n\t\t\tassert.equal(inputs[0].value, name);\n\t\t\tassert.equal(inputs[1].value, name);\n\t\t\tassert.equal(target.querySelector('p').textContent, `hello ${name}`);\n\t\t};\n\n\t\tcheck('alice');\n\n\t\tinput(0, 'bob');\n\t\tassert.equal(user.name, 'bob');\n\t\tcheck('bob');\n\n\t\tinput(1, 'carol');\n\t\tassert.equal(user.name, 'carol');\n\t\tcheck('carol');\n\n\t\t// same block, new value\n\t\tconst other = { name: 'dave' };\n\t\tcomponent.set({ thePromise: other });\n\t\tcheck('dave');\n\n\t\tinput(0, 'erin');\n\t\tassert.equal(other.name, 'erin');\n\t\tcheck('erin');\n\n\t\tinput(1, 'frank');\n\t\tassert.equal(other.name, 'frank');\n\t\tassert.equal(user.name, 'carol');\n\t\tcheck('frank');\n\t}\n};\n"
}
~~~

**Result 51**

~~~
/testbed/test/runtime/samples/await-binding/_config.js already exists. Use edit.
~~~

#### 52. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -E \"passing|failing|^  [0-9]+\\) \" /tmp/out.txt; node -e \"\nconst s=require('./compiler/svelte.js');\nconst f=t=>s.compile(t,{format:'es',shared:true,name:'Main'}).code.split('\\n').filter(l=>/undefined|_svelte|_context|isDef| var (?!input|p,)/.test(l)).join('\\n');\nconsole.log(f('{{#await p then v}}<input bind:value=\\\"v\\\"><F bind:x=\\\"v\\\" on:y=\\\"set({v})\\\"/>{{/await}}<script>import F from \\\"./F.html\\\";export default {components:{F}}</script>'));\nconsole.log('----');console.log(f('{{#each items as item}}<p on:click=\\\"set({a:item})\\\">x</p>{{/each}}'))\"; npx tsc --noEmit -p . 2>&1 | grep -E \"Block.ts|Element.ts|Component.ts|Binding.ts\" | head; git status --short",
 "timeout_s": 600
}
~~~

**Result 52**

~~~
exit code 0, 69.2s
  1539 passing (1m)
  11 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements new:
  5) custom-elements new-styled:
  6) runtime await-binding (shared helpers):
  7) runtime await-binding (shared helpers , hydration):
  8) runtime await-binding (inline helpers):
  9) runtime binding-select (shared helpers):
  10) runtime binding-select (shared helpers , hydration):
  11) runtime binding-select (inline helpers):
		var context = input._svelte;
	if (v !== undefined) {
				f_context.v = childState.x;
			f_context.v = childState.x;
		var v = f_context.v;
	var f_context = {
			input._svelte = {
			input._svelte.v = v;
			f_context.v = v;
----
			p._svelte = {
			p._svelte.items = items;
			p._svelte.item_index = item_index;
	var component = this._svelte.component;
	var items = this._svelte.items, item_index = this._svelte.item_index, item = items[item_index];
src/generators/nodes/Binding.ts(25,9): error TS2322: Type 'Node' is not assignable to type 'Element'.
src/generators/nodes/Component.ts(25,27): error TS2345: Argument of type '(attribute: Node) => void' is not assignable to parameter of type '(value: Attribute, index: number, array: Attribute[]) => void'.
src/generators/nodes/Component.ts(92,29): error TS2345: Argument of type 'Attribute' is not assignable to parameter of type 'Node'.
src/generators/nodes/Component.ts(95,17): error TS2365: Operator '===' cannot be applied to types '"Attribute"' and '"Binding"'.
src/generators/nodes/Component.ts(96,27): error TS2345: Argument of type 'Attribute' is not assignable to parameter of type 'Node'.
src/generators/nodes/Component.ts(99,12): error TS2345: Argument of type '(a: Node) => boolean' is not assignable to parameter of type '(value: Attribute, index: number, array: Attribute[]) => any'.
src/generators/nodes/Component.ts(102,36): error TS2345: Argument of type '(a: Node) => boolean' is not assignable to parameter of type '(value: Attribute, index: number, obj: Attribute[]) => boolean'.
src/generators/nodes/Component.ts(114,49): error TS2551: Property 'dynamic' does not exist on type 'Attribute'. Did you mean 'isDynamic'?
src/generators/nodes/Component.ts(116,20): error TS2339: Property 'dependencies' does not exist on type 'Attribute'.
src/generators/nodes/Component.ts(118,24): error TS2339: Property 'dependencies' does not exist on type 'Attribute'.
 M package.json
 M src/generators/dom/Block.ts
 M src/generators/nodes/AwaitBlock.ts
 M src/generators/nodes/Binding.ts
 M src/generators/nodes/Component.ts
 M src/generators/nodes/EachBlock.ts
 M src/generators/nodes/Element.ts
 M src/generators/nodes/Fragment.ts
 M yarn.lock
?? test/runtime/samples/await-binding/
?? test/runtime/samples/await-component-event/
?? test/runtime/samples/await-event-custom/
?? test/runtime/samples/await-event-each/
?? test/runtime/samples/await-then-catch-event/

~~~

#### 53. edit

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/_config.js",
 "old": "const thePromise = Promise.resolve(user);\n\nexport default {\n\tdata: {\n\t\tthePromise\n\t},",
 "new": "\nexport default {\n\tdata: {\n\t\tthePromise: user\n\t},"
}
~~~

**Result 53**

~~~
Edited /testbed/test/runtime/samples/await-binding/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 54. edit

~~~
{
 "path": "/testbed/test/runtime/samples/await-binding/_config.js",
 "old": "\t\treturn thePromise.then(() => {",
 "new": "\t\treturn Promise.resolve().then(() => {"
}
~~~

**Result 54**

~~~
Edited /testbed/test/runtime/samples/await-binding/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 55. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -E \"passing|failing|^  [0-9]+\\) \" /tmp/out.txt; git diff src",
 "timeout_s": 600
}
~~~

**Result 55**

~~~
exit code 0, 81.1s
  1541 passing (1m)
  9 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements new:
  5) custom-elements new-styled:
  6) runtime binding-select (shared helpers):
  7) runtime binding-select (shared helpers , hydration):
  8) runtime binding-select (inline helpers):
  9) ssr await-binding:
diff --git a/src/generators/dom/Block.ts b/src/generators/dom/Block.ts
index 036b4e90..b449b1d1 100644
--- a/src/generators/dom/Block.ts
+++ b/src/generators/dom/Block.ts
@@ -5,6 +5,8 @@ import { DomGenerator } from './index';
 import { Node } from '../../interfaces';
 import shared from './shared';

+export type ContextType = 'each' | 'await';
+
 export interface BlockOptions {
    name: string;
    generator?: DomGenerator;
@@ -14,6 +16,7 @@ export interface BlockOptions {
    comment?: string;
    key?: string;
    contexts?: Map<string, string>;
+	contextTypes?: Map<string, ContextType>;
    indexes?: Map<string, string>;
    changeableIndexes?: Map<string, boolean>;
    params?: string[];
@@ -36,6 +39,7 @@ export default class Block {
    first: string;

    contexts: Map<string, string>;
+	contextTypes: Map<string, ContextType>;
    indexes: Map<string, string>;
    changeableIndexes: Map<string, boolean>;
    dependencies: Set<string>;
@@ -83,6 +87,7 @@ export default class Block {
        this.first = null;

        this.contexts = options.contexts;
+		this.contextTypes = options.contextTypes;
        this.indexes = options.indexes;
        this.changeableIndexes = options.changeableIndexes;
        this.dependencies = new Set();
@@ -169,6 +174,16 @@ export default class Block {
        return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
    }

+	// The variables that have to be stored alongside a node (and kept up to
+	// date), so that its event handlers can get at the current value of a context.
+	// Each block contexts are looked up in their list, so that they can be
+	// assigned to; await block contexts are stored directly
+	getContextVariables(name: string) {
+		return this.contextTypes.get(name) === 'await' ?
+			[this.contexts.get(name)] :
+			[this.listNames.get(name), this.indexNames.get(name)];
+	}
+
    toString() {
        let introing;
        const hasIntros = !this.builders.intro.isEmpty();
diff --git a/src/generators/nodes/AwaitBlock.ts b/src/generators/nodes/AwaitBlock.ts
index 8dccd62e..5e63370f 100644
--- a/src/generators/nodes/AwaitBlock.ts
+++ b/src/generators/nodes/AwaitBlock.ts
@@ -39,12 +39,16 @@ export default class AwaitBlock extends Node {
            const contexts = new Map(block.contexts);
            contexts.set(arg, context);

+			const contextTypes = new Map(block.contextTypes);
+			contextTypes.set(arg, 'await');
+
            child.block = block.child({
                comment: createDebuggingComment(child, this.generator),
                name: this.generator.getUniqueName(`create_${status}_block`),
                params: block.params.concat(context),
                context,
-				contexts
+				contexts,
+				contextTypes
            });

            child.initChildren(child.block, stripWhitespace, nextSibling);
diff --git a/src/generators/nodes/Binding.ts b/src/generators/nodes/Binding.ts
index 3ab5f797..0ef8522c 100644
--- a/src/generators/nodes/Binding.ts
+++ b/src/generators/nodes/Binding.ts
@@ -169,14 +169,14 @@ function getEventHandler(
            ? getTailSnippet(attribute.value)
            : '';

-		const list = `context.${block.listNames.get(name)}`;
-		const index = `context.${block.indexNames.get(name)}`;
+		const [head, index] = block.getContextVariables(name).map(variable => `context.${variable}`);
+		const target = index ? `${head}[${index}]` : head;

        return {
            usesContext: true,
            usesState: true,
            usesStore: storeDependencies.length > 0,
-			mutation: `${list}[${index}]${tail} = ${value};`,
+			mutation: `${target}${tail} = ${value};`,
            props: dependencies.map(prop => `${prop}: state.${prop}`),
            storeProps: storeDependencies.map(prop => `${prop}: $.${prop}`)
        };
diff --git a/src/generators/nodes/Component.ts b/src/generators/nodes/Component.ts
index 1b9b1bb8..f1f968d1 100644
--- a/src/generators/nodes/Component.ts
+++ b/src/generators/nodes/Component.ts
@@ -154,10 +154,17 @@ export default class Component extends Node {
                        const computed = isComputed(binding.value);
                        const tail = binding.value.type === 'MemberExpression' ? getTailSnippet(binding.value) : '';

+						const [head, index] = block.getContextVariables(key).map(variable => `${name_context}.${variable}`);
+
+						const assignment = index ?
+							deindent`
+								var list = ${head};
+								var index = ${index};
+								list[index]${tail} = childState.${binding.name};` :
+							`${head}${tail} = childState.${binding.name};`;
+
                        setParentFromChild = deindent`
-							var list = ${name_context}.${block.listNames.get(key)};
-							var index = ${name_context}.${block.indexNames.get(key)};
-							list[index]${tail} = childState.${binding.name};
+							${assignment}

                            ${binding.dependencies
                                .map((prop: string) => `newState.${prop} = state.${prop};`)
@@ -177,7 +184,7 @@ export default class Component extends Node {
                    }

                    statements.push(deindent`
-						if (${binding.prop} in ${binding.obj}) {
+						if (${binding.isDefined}) {
                            ${name_initial_data}.${binding.name} = ${binding.snippet};
                            ${name_updating}.${binding.name} = true;
                        }`
@@ -387,10 +394,9 @@ export default class Component extends Node {
                .map(contextName => {
                    if (contextName === 'state') return `state: state`;

-					const listName = block.listNames.get(contextName);
-					const indexName = block.indexNames.get(contextName);
-
-					return `${listName}: ${listName},\n${indexName}: ${indexName}`;
+					return block.getContextVariables(contextName)
+						.map(variable => `${variable}: ${variable}`)
+						.join(',\n');
                })
                .join(',\n');

@@ -398,10 +404,9 @@ export default class Component extends Node {
                .map(contextName => {
                    if (contextName === 'state') return `${name_context}.state = state;`;

-					const listName = block.listNames.get(contextName);
-					const indexName = block.indexNames.get(contextName);
-
-					return `${name_context}.${listName} = ${listName};\n${name_context}.${indexName} = ${indexName};`;
+					return block.getContextVariables(contextName)
+						.map(variable => `${name_context}.${variable} = ${variable};`)
+						.join('\n');
                })
                .join('\n');

@@ -494,21 +499,21 @@ function mungeBinding(binding: Node, block: Block): Binding {
    const { contexts } = block.contextualise(binding.value);
    const { dependencies, snippet } = binding.metadata;

-	const contextual = block.contexts.has(name);
+	const contextType = block.contextTypes.get(name);

-	let obj;
-	let prop;
+	let isDefined;

-	if (contextual) {
-		obj = block.listNames.get(name);
-		prop = block.indexNames.get(name);
+	if (contextType === 'each') {
+		const [listName, indexName] = block.getContextVariables(name);
+		isDefined = `${indexName} in ${listName}`;
    } else if (binding.value.type === 'MemberExpression') {
-		prop = `[✂${binding.value.property.start}-${binding.value.property.end}✂]`;
+		let prop = `[✂${binding.value.property.start}-${binding.value.property.end}✂]`;
        if (!binding.value.computed) prop = `'${prop}'`;
-		obj = `[✂${binding.value.object.start}-${binding.value.object.end}✂]`;
+		isDefined = `${prop} in [✂${binding.value.object.start}-${binding.value.object.end}✂]`;
+	} else if (contextType === 'await') {
+		isDefined = `${snippet} !== undefined`;
    } else {
-		obj = 'state';
-		prop = `'${name}'`;
+		isDefined = `'${name}' in state`;
    }

    return {
@@ -516,8 +521,7 @@ function mungeBinding(binding: Node, block: Block): Binding {
        value: binding.value,
        contexts,
        snippet,
-		obj,
-		prop,
+		isDefined,
        dependencies
    };
 }
@@ -547,10 +551,15 @@ function mungeEventHandler(generator: DomGenerator, node: Node, handler: Node, b
        const declarations = usedContexts.map(name => {
            if (name === 'state') return `var state = ${name_context}.state;`;

-			const listName = block.listNames.get(name);
-			const indexName = block.indexNames.get(name);
+			const variables = block.getContextVariables(name);
+			const assignments = variables.map(variable => `${variable} = ${name_context}.${variable}`);
+
+			if (block.contextTypes.get(name) === 'each') {
+				const [listName, indexName] = variables;
+				assignments.push(`${name} = ${listName}[${indexName}]`);
+			}

-			return `var ${listName} = ${name_context}.${listName}, ${indexName} = ${name_context}.${indexName}, ${name} = ${listName}[${indexName}]`;
+			return `var ${assignments.join(', ')};`;
        });

        body = deindent`
diff --git a/src/generators/nodes/EachBlock.ts b/src/generators/nodes/EachBlock.ts
index 688c964f..d2427244 100644
--- a/src/generators/nodes/EachBlock.ts
+++ b/src/generators/nodes/EachBlock.ts
@@ -50,6 +50,9 @@ export default class EachBlock extends Node {
        const contexts = new Map(block.contexts);
        contexts.set(this.context, context);

+		const contextTypes = new Map(block.contextTypes);
+		contextTypes.set(this.context, 'each');
+
        const indexes = new Map(block.indexes);
        if (this.index) indexes.set(this.index, this.context);

@@ -59,6 +62,7 @@ export default class EachBlock extends Node {
        if (this.destructuredContexts) {
            for (let i = 0; i < this.destructuredContexts.length; i += 1) {
                contexts.set(this.destructuredContexts[i], `${context}[${i}]`);
+				contextTypes.set(this.destructuredContexts[i], 'each');
            }
        }

@@ -69,6 +73,7 @@ export default class EachBlock extends Node {
            key: this.key,

            contexts,
+			contextTypes,
            indexes,
            changeableIndexes,

diff --git a/src/generators/nodes/Element.ts b/src/generators/nodes/Element.ts
index f3d87ab2..a2138c11 100644
--- a/src/generators/nodes/Element.ts
+++ b/src/generators/nodes/Element.ts
@@ -287,11 +287,15 @@ export default class Element extends Node {
                    return `var state = ${block.alias('component')}.get();`;
                }

-				const listName = block.listNames.get(name);
-				const indexName = block.indexNames.get(name);
-				const contextName = block.contexts.get(name);
+				const variables = block.getContextVariables(name);
+				const assignments = variables.map(variable => `${variable} = ${ctx}._svelte.${variable}`);

-				return `var ${listName} = ${ctx}._svelte.${listName}, ${indexName} = ${ctx}._svelte.${indexName}, ${contextName} = ${listName}[${indexName}];`;
+				if (block.contextTypes.get(name) === 'each') {
+					const [listName, indexName] = variables;
+					assignments.push(`${block.contexts.get(name)} = ${listName}[${indexName}]`);
+				}
+
+				return `var ${assignments.join(', ')};`;
            });

            // get a name for the event handler that is globally unique
@@ -373,15 +377,10 @@ export default class Element extends Node {
            allUsedContexts.forEach((contextName: string) => {
                if (contextName === 'state') return;

-				const listName = block.listNames.get(contextName);
-				const indexName = block.indexNames.get(contextName);
-
-				initialProps.push(
-					`${listName}: ${listName},\n${indexName}: ${indexName}`
-				);
-				updates.push(
-					`${name}._svelte.${listName} = ${listName};\n${name}._svelte.${indexName} = ${indexName};`
-				);
+				block.getContextVariables(contextName).forEach(variable => {
+					initialProps.push(`${variable}: ${variable}`);
+					updates.push(`${name}._svelte.${variable} = ${variable};`);
+				});
            });

            if (initialProps.length) {
diff --git a/src/generators/nodes/Fragment.ts b/src/generators/nodes/Fragment.ts
index 875d3b6a..aa737967 100644
--- a/src/generators/nodes/Fragment.ts
+++ b/src/generators/nodes/Fragment.ts
@@ -13,6 +13,7 @@ export default class Fragment extends Node {
            key: null,

            contexts: new Map(),
+			contextTypes: new Map(),
            indexes: new Map(),
            changeableIndexes: new Map(),


~~~

#### 56. bash

~~~
cd /testbed; sed -n '/9) ssr await-binding/,$p' /tmp/out.txt | tail -25; sed -n 25,60p src/generators/server-side-rendering/Block.ts; grep -n "bindings" -B2 -A12 src/generators/server-side-rendering/index.ts | sed -n 1,90p; cat src/generators/server-side-rendering/visitors/EachBlock.ts | sed -n 1,30p
~~~

**Result 56**

~~~
exit code 0, 0.2s
  9) ssr await-binding:
     ReferenceError: theValue is not defined
      at test/runtime/samples/await-binding/main.html:59:35
      at Object.Main$._render (test/runtime/samples/await-binding/main.html:61:4)
      at Object.Main$.render (test/runtime/samples/await-binding/main.html:23:19)
      at Context.<anonymous> (test/server-side-rendering/index.js:119:32)
      at processImmediate (node:internal/timers:466:21)



			// TODO handle contextual bindings...
			this.conditions.map(c => `(${c})`)
		);

		const { name: prop } = getObject(binding.value);

		this.generator.bindings.push(deindent`
			if (${conditions.join('&&')}) {
				tmp = ${name}.data();
				if ('${prop}' in tmp) {
					state.${binding.name} = tmp.${prop};
					settled = false;
				}
			}
		`);
	}

	child(options: BlockOptions) {
		return new Block(Object.assign({}, this, options, { parent: this }));
	}

	contextualise(expression: Node, context?: string, isEventHandler?: boolean) {
		return this.generator.contextualise(this.contexts, this.indexes, expression, context, isEventHandler);
	}
}
12-
13-export class SsrGenerator extends Generator {
14:	bindings: string[];
15-	renderCode: string;
16-	appendTargets: AppendTarget[];
17-
18-	constructor(
19-		parsed: Parsed,
20-		source: string,
21-		name: string,
22-		stylesheet: Stylesheet,
23-		options: CompileOptions
24-	) {
25-		super(parsed, source, name, stylesheet, options, false);
26:		this.bindings = [];
27-		this.renderCode = '';
28-		this.appendTargets = [];
29-
30-		this.stylesheet.warnOnUnusedSelectors(options.onwarn);
31-	}
32-
33-	append(code: string) {
34-		if (this.appendTargets.length) {
35-			const appendTarget = this.appendTargets[this.appendTargets.length - 1];
36-			const slotName = appendTarget.slotStack[appendTarget.slotStack.length - 1];
37-			appendTarget.slots[slotName] += code;
38-		} else {
--
140-			)}
141-
142:			${generator.bindings.length &&
143-				deindent`
144-				var settled = false;
145-				var tmp;
146-
147-				while (!settled) {
148-					settled = true;
149-
150:					${generator.bindings.join('\n\n')}
151-				}
152-			`}
153-
154-			return \`${generator.renderCode}\`;
155-		};
156-
157-		${name}.css = {
158-			code: ${css ? stringify(css) : `''`},
159-			map: ${cssMap ? stringify(cssMap.toString()) : 'null'}
160-		};
161-
162-		var warned = false;
import visit from '../visit';
import { SsrGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';

export default function visitEachBlock(
	generator: SsrGenerator,
	block: Block,
	node: Node
) {
	block.contextualise(node.expression);
	const { dependencies, snippet } = node.metadata;

	const open = `\${ ${node.else ? `${snippet}.length ? ` : ''}${snippet}.map(${node.index ? `(${node.context}, ${node.index})` : node.context} => \``;
	generator.append(open);

	// TODO should this be the generator's job? It's duplicated between
	// here and the equivalent DOM compiler visitor
	const contexts = new Map(block.contexts);
	contexts.set(node.context, node.context);

	const indexes = new Map(block.indexes);
	if (node.index) indexes.set(node.index, node.context);

	const contextDependencies = new Map(block.contextDependencies);
	contextDependencies.set(node.context, dependencies);

	if (node.destructuredContexts) {
		for (let i = 0; i < node.destructuredContexts.length; i += 1) {
			contexts.set(node.destructuredContexts[i], `${node.context}[${i}]`);

~~~

**Assistant**

~~~
The server-side renderer has the same mistake: a component binding inside an await block uses the template name instead of the resolved context name. It's a one-line fix.
~~~

#### 57. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/visitors/Component.ts",
 "old": "\t\t\t\t\t? `${name}${tail}`",
 "new": "\t\t\t\t\t? `${block.contexts.get(name)}${tail}`"
}
~~~

**Result 57**

~~~
Edited /testbed/src/generators/server-side-rendering/visitors/Component.ts (1 replacement(s)).
~~~

#### 58. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -i error; npx mocha --opts mocha.opts > /tmp/out.txt 2>&1; grep -E \"passing|failing|^  [0-9]+\\) \" /tmp/out.txt",
 "timeout_s": 600
}
~~~

**Result 58**

~~~
exit code 0, 75.1s
  1542 passing (1m)
  8 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements new:
  5) custom-elements new-styled:
  6) runtime binding-select (shared helpers):
  7) runtime binding-select (shared helpers , hydration):
  8) runtime binding-select (inline helpers):

~~~

**Assistant**

~~~
Event handlers inside `{{#await}}` blocks now receive the resolved value or the error, so the `Cannot read property 'undefined' of undefined` crash is gone. I couldn't open the REPL link, so I reproduced the crash with my own samples.

After a rebuild, 1542 tests pass and 8 fail. Those 8 (five `custom-elements`, three `binding-select`) failed the same way before I changed anything.

**Cause:** the compiler assumed every block variable came from an `{{#each}}` and looked it up as `list[index]`. A `then` or `catch` value has no list or index, so the generated code read `undefined[undefined]`.

**Fix:** blocks now record whether a variable comes from an `each` or an `await`. Await values are stored directly next to the element and updated when the block updates, so handlers don't see stale values. The code is in `src/generators`, mainly `dom/Block.ts` and `nodes/`.

The same lookup was used in other places, so these now work too:
- handlers on components, including `<:Component>`
- custom events
- await blocks nested with each blocks, either way round
- bindings to a property of the value, such as `bind:value='theValue.name'`

I also fixed server-side rendering of component bindings inside await blocks, which used the wrong variable name.

I added five sample folders under `test/runtime/samples`: `await-then-catch-event`, `await-event-each`, `await-component-event`, `await-event-custom` and `await-binding`.

I noticed these related problems but left them alone:
- **Binding to the value itself:** `bind:value='theValue'` no longer crashes, but the edit isn't written back to the promise.
- **Late component setup:** a component created after a promise resolves doesn't run its queued setup until the next `set()`, so its bindings can lag by one update.
- **Destructured each variables:** from reading the code, handlers using `{{#each x as [a, b]}}` variables have a similar lookup problem.
- **Name leaking out of await blocks:** also from reading the code, the `then`/`catch` name stays registered after the block ends. A same-named property used later in the template could then miss updates.
~~~

Session completed.
