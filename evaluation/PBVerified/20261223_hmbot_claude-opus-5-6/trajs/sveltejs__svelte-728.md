# sveltejs__svelte-728

Local evaluation result: resolved.

Submitted patch SHA-256: `4885d18fb1d7ab05e2499ead914953a25d2e5196daac35202c56790eb107932a`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short | head && cat package.json | head -60 && ls && ls src/generators/dom/visitors src/generators/dom/visitors/* src/shared && cat src/generators/dom/visitors/EachBlock.ts
~~~

**Result 1**

~~~
exit code 0, 0.4s
5c4905a -> v1.26.2
f550035 Merge pull request #725 from sveltejs/gh-722
e2980a8 -> v1.26.1
b701bf2 unescape hash character (#722)
fc7e104 reverse bad fix from yesterday - only have state object in mount if its a yield block
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.26.2",
  "description": "The magical disappearing UI framework",
  "main": "compiler/svelte.js",
  "files": [
    "compiler",
    "ssr",
    "shared.js",
    "README.md"
  ],
  "scripts": {
    "test": "mocha --opts mocha.opts",
    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "echo noop",
    "build": "node src/shared/_build.js && rollup -c",
    "dev": "node src/shared/_build.js && rollup -c -w",
    "pretest": "npm run build",
    "prepublish": "npm run build && npm run lint",
    "prettier": "prettier --use-tabs --single-quote --trailing-comma es5 --write \"src/**/*.ts\""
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
    "@types/node": "^7.0.22",
    "acorn": "^4.0.4",
    "babel": "^6.23.0",
    "babel-core": "^6.23.1",
    "babel-plugin-istanbul": "^3.0.0",
    "babel-plugin-transform-es2015-arrow-functions": "^6.22.0",
    "babel-plugin-transform-es2015-block-scoping": "^6.23.0",
    "babel-plugin-transform-es2015-destructuring": "^6.23.0",
    "babel-plugin-transform-es2015-modules-commonjs": "^6.23.0",
    "babel-plugin-transform-es2015-parameters": "^6.23.0",
    "babel-plugin-transform-es2015-spread": "^6.22.0",
    "babel-preset-env": "^1.2.1",
    "babel-register": "^6.23.0",
    "chalk": "^1.1.3",
    "codecov": "^1.0.1",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha16",
    "eslint": "^3.12.2",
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
shared.js
src
ssr
test
tsconfig.json
yarn.lock
src/generators/dom/visitors/EachBlock.ts
src/generators/dom/visitors/IfBlock.ts
src/generators/dom/visitors/MustacheTag.ts
src/generators/dom/visitors/RawMustacheTag.ts
src/generators/dom/visitors/Text.ts
src/generators/dom/visitors/YieldTag.ts
src/generators/dom/visitors/index.ts

src/generators/dom/visitors:
Component
EachBlock.ts
Element
IfBlock.ts
MustacheTag.ts
RawMustacheTag.ts
Text.ts
YieldTag.ts
index.ts
shared

src/generators/dom/visitors/Component:
Attribute.ts
Binding.ts
Component.ts
EventHandler.ts
Ref.ts

src/generators/dom/visitors/Element:
Attribute.ts
Binding.ts
Element.ts
EventHandler.ts
Ref.ts
addTransitions.ts
getStaticAttributeValue.ts
lookup.ts
meta

src/generators/dom/visitors/shared:
binding

src/shared:
_build.js
dom.js
index.js
transitions.js
utils.js
import deindent from '../../../utils/deindent';
import visit from '../visit';
import { DomGenerator } from '../index';
import Block from '../Block';
import { Node } from '../../../interfaces';
import { State } from '../interfaces';

export default function visitEachBlock(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	elementStack: Node[]
) {
	const each_block = generator.getUniqueName(`each_block`);
	const create_each_block = node._block.name;
	const each_block_value = node._block.listName;
	const iterations = block.getUniqueName(`${each_block}_iterations`);
	const params = block.params.join(', ');
	const anchor = node.needsAnchor
		? block.getUniqueName(`${each_block}_anchor`)
		: (node.next && node.next._state.name) || 'null';

	// hack the sourcemap, so that if data is missing the bug
	// is easy to find
	let c = node.start + 3;
	while (generator.source[c] !== 'e') c += 1;
	generator.code.overwrite(c, c + 4, 'length');
	const length = `[✂${c}-${c+4}✂]`;

	const mountOrIntro = node._block.hasIntroMethod ? 'intro' : 'mount';
	const vars = {
		each_block,
		create_each_block,
		each_block_value,
		length,
		iterations,
		params,
		anchor,
		mountOrIntro,
	};

	const { snippet } = block.contextualise(node.expression);

	block.builders.init.addLine(`var ${each_block_value} = ${snippet};`);

	if (node.key) {
		keyed(generator, block, state, node, snippet, vars);
	} else {
		unkeyed(generator, block, state, node, snippet, vars);
	}

	const isToplevel = !state.parentNode;

	if (node.needsAnchor) {
		block.addElement(
			anchor,
			`@createComment()`,
			`@createComment()`,
			state.parentNode,
			true
		);
	} else if (node.next) {
		node.next.usedAsAnchor = true;
	}

	if (node.else) {
		const each_block_else = generator.getUniqueName(`${each_block}_else`);

		block.builders.init.addLine(`var ${each_block_else} = null;`);

		// TODO neaten this up... will end up with an empty line in the block
		block.builders.init.addBlock(deindent`
			if ( !${each_block_value}.${length} ) {
				${each_block_else} = ${node.else._block.name}( ${params}, #component );
				${each_block_else}.create();
			}
		`);

		block.builders.mount.addBlock(deindent`
			if ( ${each_block_else} ) {
				${each_block_else}.${mountOrIntro}( ${state.parentNode ||
			'#target'}, null );
			}
		`);

		const parentNode = state.parentNode || `${anchor}.parentNode`;

		if (node.else._block.hasUpdateMethod) {
			block.builders.update.addBlock(deindent`
				if ( !${each_block_value}.${length} && ${each_block_else} ) {
					${each_block_else}.update( changed, ${params} );
				} else if ( !${each_block_value}.${length} ) {
					${each_block_else} = ${node.else._block.name}( ${params}, #component );
					${each_block_else}.create();
					${each_block_else}.${mountOrIntro}( ${parentNode}, ${anchor} );
				} else if ( ${
...[945 characters omitted]...

	});

	if (node.else) {
		node.else.children.forEach((child: Node) => {
			visit(generator, node.else._block, node.else._state, child, elementStack);
		});
	}
}

function keyed(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	snippet: string,
	{
		each_block,
		create_each_block,
		each_block_value,
		length,
		params,
		anchor,
		mountOrIntro,
	}
) {
	const key = block.getUniqueName('key');
	const lookup = block.getUniqueName(`${each_block}_lookup`);
	const iteration = block.getUniqueName(`${each_block}_iteration`);
	const head = block.getUniqueName(`${each_block}_head`);
	const last = block.getUniqueName(`${each_block}_last`);
	const expected = block.getUniqueName(`${each_block}_expected`);

	block.addVariable(lookup, `Object.create( null )`);
	block.addVariable(head);
	block.addVariable(last);

	if (node.children[0] && node.children[0].type === 'Element' && !generator.components.has(node.children[0].name)) {
		// TODO or text/tag/raw
		node._block.first = node.children[0]._state.parentNode; // TODO this is highly confusing
	} else {
		node._block.first = node._block.getUniqueName('first');
		node._block.addElement(
			node._block.first,
			`@createComment()`,
			`@createComment()`,
			null,
			true
		);
	}

	block.builders.init.addBlock(deindent`
		for ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
			var ${key} = ${each_block_value}[#i].${node.key};
			var ${iteration} = ${lookup}[${key}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component, ${key} );

			if ( ${last} ) ${last}.next = ${iteration};
			${iteration}.last = ${last};
			${last} = ${iteration};

			if ( #i === 0 ) ${head} = ${iteration};
		}
	`);

	const targetNode = state.parentNode || '#target';
	const anchorNode = state.parentNode ? 'null' : 'anchor';

	block.builders.create.addBlock(deindent`
		var ${iteration} = ${head};
		while ( ${iteration} ) {
			${iteration}.create();
			${iteration} = ${iteration}.next;
		}
	`);

	block.builders.claim.addBlock(deindent`
		var ${iteration} = ${head};
		while ( ${iteration} ) {
			${iteration}.claim( ${state.parentNodes} );
			${iteration} = ${iteration}.next;
		}
	`);

	block.builders.mount.addBlock(deindent`
		var ${iteration} = ${head};
		while ( ${iteration} ) {
			${iteration}.${mountOrIntro}( ${targetNode}, ${anchorNode} );
			${iteration} = ${iteration}.next;
		}
	`);

	const dynamic = node._block.hasUpdateMethod;
	const parentNode = state.parentNode || `${anchor}.parentNode`;

	let destroy;
	if (node._block.hasOutroMethod) {
		const fn = block.getUniqueName(`${each_block}_outro`);
		block.builders.init.addBlock(deindent`
			function ${fn} ( iteration ) {
				iteration.outro( function () {
					iteration.unmount();
					iteration.destroy();
					${lookup}[iteration.key] = null;
				});
			}
		`);

		destroy = deindent`
			while ( ${expected} ) {
				${fn}( ${expected} );
				${expected} = ${expected}.next;
			}

			for ( #i = 0; #i < discard_pile.length; #i += 1 ) {
				if ( discard_pile[#i].discard ) {
					${fn}( discard_pile[#i] );
				}
			}
		`;
	} else {
		const fn = block.getUniqueName(`${each_block}_destroy`);
		block.builders.init.addBlock(deindent`
			function ${fn} ( iteration ) {
				iteration.unmount();
				iteration.destroy();
				${lookup}[iteration.key] = null;
			}
		`);

		destroy = deindent`
			while ( ${expected} ) {
				${fn}( ${expected} );
				${expected} = ${expected}.next;
			}

			for ( #i = 0; #i < discard_pile.length; #i += 1 ) {
				var ${iteration} = discard_pile[#i];
				if ( ${iteration}.discard ) {
					${fn}( ${iteration} );
				}
			}
		`;
	}

	block.builders.update.addBlock(deindent`
		var ${each_block_value} = ${snippet};

		var ${expected} = ${head};
		var ${last} = null;

		var discard_pile = [];

		for ( #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
			var ${key} = ${each_block_value}[#i].${node.key};
			var ${iteration} = ${lookup}[${key}];

			${dynamic &&
				`if ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );`}

			if ( ${expected} ) {
				if ( ${key} === ${expected}.key ) {
					${expected} = ${expected}.next;
				} else {
					if ( ${iteration} ) {
						// probably a deletion
						while ( ${expected} && ${expected}.key !== ${key} ) {
							${expected}.discard = true;
							discard_pile.push( ${expected} );
							${expected} = ${expected}.next;
						};

						${expected} = ${expected} && ${expected}.next;
						${iteration}.discard = false;
						${iteration}.last = ${last};

						if (!${expected}) ${iteration}.mount( ${parentNode}, ${anchor} );
					} else {
						// key is being inserted
						${iteration} = ${lookup}[${key}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component, ${key} );
						${iteration}.create();
						${iteration}.${mountOrIntro}( ${parentNode}, ${expected}.first );

						${expected}.last = ${iteration};
						${iteration}.next = ${expected};
					}
				}
			} else {
				// we're appending from this point forward
				if ( ${iteration} ) {
					${iteration}.discard = false;
					${iteration}.next = null;
					${iteration}.mount( ${parentNode}, ${anchor} );
				} else {
					${iteration} = ${lookup}[${key}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component, ${key} );
					${iteration}.create();
					${iteration}.${mountOrIntro}( ${parentNode}, ${anchor} );
				}
			}

			if ( ${last} ) ${last}.next = ${iteration};
			${iteration}.last = ${last};
			${node._block.hasIntroMethod &&
				`${iteration}.intro( ${parentNode}, ${anchor} );`}
			${last} = ${iteration};
		}

		if ( ${last} ) ${last}.next = null;

		${destroy}

		${head} = ${lookup}[${each_block_value}[0] && ${each_block_value}[0].${node.key}];
	`);

	if (!state.parentNode) {
		block.builders.unmount.addBlock(deindent`
			var ${iteration} = ${head};
			while ( ${iteration} ) {
				${iteration}.unmount();
				${iteration} = ${iteration}.next;
			}
		`);
	}

	block.builders.destroy.addBlock(deindent`
		var ${iteration} = ${head};
		while ( ${iteration} ) {
			${iteration}.destroy( false );
			${iteration} = ${iteration}.next;
		}
	`);
}

function unkeyed(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	snippet,
	{
		create_each_block,
		each_block_value,
		length,
		iterations,
		params,
		anchor,
		mountOrIntro,
	}
) {
	block.builders.init.addBlock(deindent`
		var ${iterations} = [];

		for ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
			${iterations}[#i] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component );
		}
	`);

	const targetNode = state.parentNode || '#target';
	const anchorNode = state.parentNode ? 'null' : 'anchor';

	block.builders.create.addBlock(deindent`
		for ( var #i = 0; #i < ${iterations}.length; #i += 1 ) {
			${iterations}[#i].create();
		}
	`);

	block.builders.claim.addBlock(deindent`
		for ( var #i = 0; #i < ${iterations}.length; #i += 1 ) {
			${iterations}[#i].claim( ${state.parentNodes} );
		}
	`);

	block.builders.mount.addBlock(deindent`
		for ( var #i = 0; #i < ${iterations}.length; #i += 1 ) {
			${iterations}[#i].${mountOrIntro}( ${targetNode}, ${anchorNode} );
		}
	`);

	const dependencies = block.findDependencies(node.expression);
	const allDependencies = new Set(node._block.dependencies);
	dependencies.forEach((dependency: string) => {
		allDependencies.add(dependency);
	});

	// TODO do this for keyed blocks as well
	const condition = Array.from(allDependencies)
		.map(dependency => `'${dependency}' in changed`)
		.join(' || ');

	const parentNode = state.parentNode || `${anchor}.parentNode`;

	if (condition !== '') {
		const forLoopBody = node._block.hasUpdateMethod
			? node._block.hasIntroMethod
				? deindent`
					if ( ${iterations}[#i] ) {
						${iterations}[#i].update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );
					} else {
						${iterations}[#i] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component );
						${iterations}[#i].create();
					}
					${iterations}[#i].intro( ${parentNode}, ${anchor} );
				`
				: deindent`
					if ( ${iterations}[#i] ) {
						${iterations}[#i].update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );
					} else {
						${iterations}[#i] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component );
						${iterations}[#i].create();
						${iterations}[#i].mount( ${parentNode}, ${anchor} );
					}
				`
			: deindent`
				${iterations}[#i] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[#i], #i, #component );
				${iterations}[#i].${mountOrIntro}( ${parentNode}, ${anchor} );
			`;

		const start = node._block.hasUpdateMethod ? '0' : `${iterations}.length`;

		const outro = block.getUniqueName('outro');
		const destroy = node._block.hasOutroMethod
			? deindent`
				function ${outro} ( i ) {
					if ( ${iterations}[i] ) {
						${iterations}[i].outro( function () {
							${iterations}[i].unmount();
							${iterations}[i].destroy();
							${iterations}[i] = null;
						});
					}
				}

				for ( ; #i < ${iterations}.length; #i += 1 ) ${outro}( #i );
			`
			: deindent`
				for ( ; #i < ${iterations}.length; #i += 1 ) {
					${iterations}[#i].unmount();
					${iterations}[#i].destroy();
				}
				${iterations}.length = ${each_block_value}.${length};
			`;

		block.builders.update.addBlock(deindent`
			var ${each_block_value} = ${snippet};

			if ( ${condition} ) {
				for ( var #i = ${start}; #i < ${each_block_value}.${length}; #i += 1 ) {
					${forLoopBody}
				}

				${destroy}
			}
		`);
	}

	block.builders.unmount.addBlock(deindent`
		for ( var #i = 0; #i < ${iterations}.length; #i += 1 ) {
			${iterations}[#i].unmount();
		}
	`);

	block.builders.destroy.addBlock(`@destroyEach( ${iterations}, false, 0 );`);
}

~~~

#### 2. bash

~~~
cd /testbed && ls test test/runtime test/runtime/samples | grep -iE "keyed|each|binding|index|js" ; cat src/generators/dom/visitors/Component/Component.ts src/generators/dom/visitors/Component/Binding.ts; cat src/shared/index.js
~~~

**Result 2**

~~~
exit code 0, 0.2s
helpers.js
js
setup.js
test.js
index.js
binding-audio-currenttime-duration
binding-indirect
binding-input-checkbox
binding-input-checkbox-deep-contextual
binding-input-checkbox-group
binding-input-checkbox-group-outside-each
binding-input-number
binding-input-radio-group
binding-input-range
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
binding-select-in-each-block
binding-select-in-yield
binding-select-initial-value
binding-select-initial-value-undefined
binding-select-late
binding-select-multiple
binding-textarea
bindings-before-oncreate
component-binding
component-binding-blowback
component-binding-blowback-b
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
component-events-each
component-yield-multiple-in-each
dev-warning-missing-data-binding
dev-warning-readonly-window-binding
each-block
each-block-containing-component-in-if
each-block-containing-if
each-block-dynamic-else-static
each-block-else
each-block-else-starts-empty
each-block-indexed
each-block-keyed
each-block-keyed-dynamic
each-block-keyed-random-permute
each-block-keyed-unshift
each-block-random-permute
each-block-text-node
each-blocks-expression
each-blocks-nested
each-blocks-nested-b
event-handler-custom-each
event-handler-each
event-handler-each-deconflicted
flush-before-bindings
svg-each-block-namespace
transition-js-delay
transition-js-delay-in-out
transition-js-dynamic-if-block-bidi
transition-js-each-block-intro
transition-js-each-block-intro-outro
transition-js-each-block-keyed-intro
transition-js-each-block-keyed-intro-outro
transition-js-each-block-keyed-outro
transition-js-each-block-outro
transition-js-events
transition-js-if-block-bidi
transition-js-if-block-in-each-block-bidi
transition-js-if-block-in-each-block-bidi-2
transition-js-if-block-in-each-block-bidi-3
transition-js-if-block-intro
transition-js-if-block-intro-outro
transition-js-if-else-block-dynamic-outro
transition-js-if-else-block-intro
transition-js-if-else-block-outro
transition-js-if-elseif-block-outro
transition-js-initial
whitespace-each-block
window-binding-resize
import deindent from '../../../../utils/deindent';
import CodeBuilder from '../../../../utils/CodeBuilder';
import visit from '../../visit';
import visitAttribute from './Attribute';
import visitEventHandler from './EventHandler';
import visitBinding from './Binding';
import visitRef from './Ref';
import { DomGenerator } from '../../index';
import Block from '../../Block';
import { Node } from '../../../../interfaces';
import { State } from '../../interfaces';

function stringifyProps(props: string[]) {
	if (!props.length) return '{}';

	const joined = props.join(', ');
	if (joined.length > 40) {
		// make larger data objects readable
		return `{\n\t${props.join(',\n\t')}\n}`;
	}

	return `{ ${joined} }`;
}

const order = {
	Attribute: 1,
	EventHandler: 2,
	Binding: 3,
	Ref: 4,
};

const visitors = {
	Attribute: visitAttribute,
	EventHandler: visitEventHandler,
	Binding: visitBinding,
	Ref: visitRef,
};

export default function visitComponent(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	elementStack: Node[]
) {
	const hasChildren = node.children.length > 0;
	const name = block.getUniqueName(
		(node.name === ':Self' ? generator.name : node.name).toLowerCase()
	);

	const childState = node._state;

	const local = {
		name,
		namespace: state.namespace,
		isComponent: true,

		allUsedContexts: [],
		staticAttributes: [],
		dynamicAttributes: [],
		bindings: [],

		create: new CodeBuilder(),
		update: new CodeBuilder(),
	};

	const isTopLevel = !state.parentNode;

	generator.hasComponents = true;

	node.attributes
		.sort((a, b) => order[a.type] - order[b.type])
		.forEach(attribute => {
			visitors[attribute.type](
				generator,
				block,
				childState,
				node,
				attribute,
				local
			);
		});

	if (local.allUsedContexts.length) {
		const initialProps = local.allUsedContexts
			.map(contextName => {
				if (contextName === 'state') return `state: state`;

				const listName = block.listNames.get(contextName);
				const indexName = block.indexNames.get(contextName);

				return `${listName}: ${listName},\n${indexName}: ${indexName}`;
			})
			.join(',\n');

		const updates = local.allUsedContexts
			.map(contextName => {
				if (contextName === 'state') return `${name}._context.state = state;`;

				const listName = block.listNames.get(contextName);
				const indexName = block.indexNames.get(contextName);

				return `${name}._context.${listName} = ${listName};\n${name}._context.${indexName} = ${indexName};`;
			})
			.join('\n');

		local.create.addBlock(deindent`
			${name}._context = {
				${initialProps}
			};
		`);

		local.update.addBlock(updates);
	}

	const componentInitProperties = [`_root: #component._root`];

	// Component has children, put them in a separate {{yield}} block
	if (hasChildren) {
		const params = block.params.join(', ');

		const childBlock = node._block;

		node.children.forEach((child: Node) => {
			visit(generator, childBlock, childState, child, elementStack);
		});

		const yieldFragment = block.getUniqueName(`${name}_yield_fragment`);

		block.builders.init.addLine(
			`var ${yieldFragment} = ${childBlock.name}( ${params}, #component );`
		);

		block.builders.create.addLine(`${yieldFragment}.create();`);

		block.builders.claim.addLine(
			`${yieldFragment}.claim( ${state.parentNodes} );`
		);

		if (childBlock.hasUpdateMethod) {
			block.builders.update.addLine(
				`${yieldFragment}.update( changed, ${params} );`
			);
		}

		block.builders.destroy.addLine(`${yieldFragment}.destroy();`);

		componentInitProperties.push(`_yield: ${yieldFragment}`);
	}

	const statements: string[] = [];

	if (
		local.staticAttributes.length ||
		local.dynamicAttributes.length ||
		local.bindings.length
	) {
		const initialProps = local.staticAttributes
			.concat(local.dynamicAttributes)
			.map(attribute => `${attribute.name}: ${attribute.value}`);

		const initialPropString = stringifyProps(initialProps);

		if (local.bindings.length) {
			const initialData = block.getUniqueName(`${name}_initial_data`);

			statements.push(`var ${initialData} = ${initialPropString};`);

			local.bindings.forEach(binding => {
				statements.push(
					`if ( ${binding.prop} in ${binding.obj} ) ${initialData}.${binding.name} = ${binding.value};`
				);
			});

			componentInitProperties.push(`data: ${initialData}`);
		} else if (initialProps.length) {
			componentInitProperties.push(`data: ${initialPropString}`);
		}
	}

	const expression = node.name === ':Self'
		? generator.name
		: generator.importedComponents.get(node.name) ||
				`@template.components.${node.name}`;

	local.create.addBlockAtStart(deindent`
		${statements.join('\n')}
		var ${name} = new ${expression}({
			${componentInitProperties.join(',\n')}
		});
	`);

	if (local.dynamicAttributes.length) {
		const updates = local.dynamicAttributes.map(attribute => {
			if (attribute.dependencies.length) {
				return deindent`
					if ( ${attribute.dependencies
						.map(dependency => `'${dependency}' in changed`)
						.join(
							'||'
						)} ) ${name}_changes.${attribute.name} = ${attribute.value};
				`;
			}

			// TODO this is an odd situation to encounter – I *think* it should only happen with
			// each block indices, in which case it may be possible to optimise this
			return `${name}_changes.${attribute.name} = ${attribute.value};`;
		});

		local.update.addBlock(deindent`
			var ${name}_changes = {};

			${updates.join('\n')}

			if ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );
		`);
	}

	if (isTopLevel)
		block.builders.unmount.addLine(`${name}._fragment.unmount();`);
	block.builders.destroy.addLine(`${name}.destroy( false );`);

	block.builders.init.addBlock(local.create);

	const targetNode = state.parentNode || '#target';
	const anchorNode = state.parentNode ? 'null' : 'anchor';

	block.builders.create.addLine(`${name}._fragment.create();`);
	block.builders.claim.addLine(
		`${name}._fragment.claim( ${state.parentNodes} );`
	);
	block.builders.mount.addLine(
		`${name}._fragment.mount( ${targetNode}, ${anchorNode} );`
	);

	if (!local.update.isEmpty()) block.builders.update.addBlock(local.update);
}
import deindent from '../../../../utils/deindent';
import flattenReference from '../../../../utils/flattenReference';
import getSetter from '../shared/binding/getSetter';
import { DomGenerator } from '../../index';
import Block from '../../Block';
import { Node } from '../../../../interfaces';
import { State } from '../../interfaces';
import getObject from '../../../../utils/getObject';

export default function visitBinding(
	generator: DomGenerator,
	block: Block,
	state: State,
	node: Node,
	attribute,
	local
) {
	const { name } = getObject(attribute.value);
	const { snippet, contexts, dependencies } = block.contextualise(
		attribute.value
	);

	contexts.forEach(context => {
		if (!~local.allUsedContexts.indexOf(context))
			local.allUsedContexts.push(context);
	});

	const contextual = block.contexts.has(name);

	let obj;
	let prop;

	if (contextual) {
		obj = block.listNames.get(name);
		prop = block.indexNames.get(name);
	} else if (attribute.value.type === 'MemberExpression') {
		prop = `[✂${attribute.value.property.start}-${attribute.value.property
			.end}✂]`;
		if (!attribute.value.computed) prop = `'${prop}'`;
		obj = `[✂${attribute.value.object.start}-${attribute.value.object.end}✂]`;
	} else {
		obj = 'state';
		prop = `'${name}'`;
	}

	local.bindings.push({
		name: attribute.name,
		value: snippet,
		obj,
		prop,
	});

	const setter = getSetter({
		block,
		name,
		snippet,
		_this: 'this',
		props: '_context',
		attribute,
		dependencies,
		value: 'value',
	});

	generator.hasComplexBindings = true;

	const updating = block.getUniqueName(`${local.name}_updating`);
	block.addVariable(updating, 'false');

	const observer = block.getUniqueName('observer');
	const value = block.getUniqueName('value');

	local.create.addBlock(deindent`
		function ${observer} ( value ) {
			if ( ${updating} ) return;
			${updating} = true;
			${setter}
			${updating} = false;
		}

		${local.name}.observe( '${attribute.name}', ${observer}, { init: false });

		#component._root._beforecreate.push( function () {
			var value = ${local.name}.get( '${attribute.name}' );
			if ( @differs( value, ${snippet} ) ) {
				${observer}.call( ${local.name}, value );
			}
		});
	`);

	local.update.addBlock(deindent`
		if ( !${updating} && ${dependencies
		.map(dependency => `'${dependency}' in changed`)
		.join(' || ')} ) {
			${updating} = true;
			${local.name}._set({ ${attribute.name}: ${snippet} });
			${updating} = false;
		}
	`);
}
import { assign } from './utils.js';
export * from './dom.js';
export * from './transitions.js';
export * from './utils.js';

export function differs(a, b) {
	return a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

export function dispatchObservers(component, group, newState, oldState) {
	for (var key in group) {
		if (!(key in newState)) continue;

		var newValue = newState[key];
		var oldValue = oldState[key];

		if (differs(newValue, oldValue)) {
			var callbacks = group[key];
			if (!callbacks) continue;

			for (var i = 0; i < callbacks.length; i += 1) {
				var callback = callbacks[i];
				if (callback.__calling) continue;

				callback.__calling = true;
				callback.call(component, newValue, oldValue);
				callback.__calling = false;
			}
		}
	}
}

export function get(key) {
	return key ? this._state[key] : this._state;
}

export function fire(eventName, data) {
	var handlers =
		eventName in this._handlers && this._handlers[eventName].slice();
	if (!handlers) return;

	for (var i = 0; i < handlers.length; i += 1) {
		handlers[i].call(this, data);
	}
}

export function observe(key, callback, options) {
	var group = options && options.defer
		? this._observers.post
		: this._observers.pre;

	(group[key] || (group[key] = [])).push(callback);

	if (!options || options.init !== false) {
		callback.__calling = true;
		callback.call(this, this._state[key]);
		callback.__calling = false;
	}

	return {
		cancel: function() {
			var index = group[key].indexOf(callback);
			if (~index) group[key].splice(index, 1);
		}
	};
}

export function observeDev(key, callback, options) {
	var c = (key = '' + key).search(/[^\w]/);
	if (c > -1) {
		var message =
			'The first argument to component.observe(...) must be the name of a top-level property';
		if (c > 0)
			message += ", i.e. '" + key.slice(0, c) + "' rather than '" + key + "'";

		throw new Error(message);
	}

	return observe.call(this, key, callback, options);
}

export function on(eventName, handler) {
	if (eventName === 'teardown') return this.on('destroy', handler);

	var handlers = this._handlers[eventName] || (this._handlers[eventName] = []);
	handlers.push(handler);

	return {
		cancel: function() {
			var index = handlers.indexOf(handler);
			if (~index) handlers.splice(index, 1);
		}
	};
}

export function onDev(eventName, handler) {
	if (eventName === 'teardown') {
		console.warn(
			"Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2"
		);
		return this.on('destroy', handler);
	}

	return on.call(this, eventName, handler);
}

export function set(newState) {
	this._set(assign({}, newState));
	if (this._root._lock) return;
	this._root._lock = true;
	callAll(this._root._beforecreate);
	callAll(this._root._oncreate);
	callAll(this._root._aftercreate);
	this._root._lock = false;
}

export function callAll(fns) {
	while (fns && fns.length) fns.pop()();
}

export var proto = {
	get: get,
	fire: fire,
	observe: observe,
	on: on,
	set: set
};

export var protoDev = {
	get: get,
	fire: fire,
	observe: observeDev,
	on: onDev,
	set: set
};

~~~

#### 3. bash

~~~
cd /testbed && cat src/generators/dom/visitors/shared/binding/getSetter.ts; cat src/generators/dom/index.ts; head -60 CHANGELOG.md; git diff | head -40; cat mocha.opts; ls test/js/samples
~~~

**Result 3**

~~~
exit code 0, 0.2s
import deindent from '../../../../../utils/deindent';
import getTailSnippet from '../../../../../utils/getTailSnippet';
import { Node } from '../../../../../interfaces';

export default function getSetter({
	block,
	name,
	snippet,
	_this,
	props,
	attribute,
	dependencies,
	value,
}) {
	const tail = attribute.value.type === 'MemberExpression'
		? getTailSnippet(attribute.value)
		: '';

	if (block.contexts.has(name)) {
		const prop = dependencies[0];
		const computed = isComputed(attribute.value);

		return deindent`
			var list = ${_this}.${props}.${block.listNames.get(name)};
			var index = ${_this}.${props}.${block.indexNames.get(name)};
			${computed && `var state = #component.get();`}
			list[index]${tail} = ${value};

			${computed
				? `#component.set({ ${dependencies
						.map((prop: string) => `${prop}: state.${prop}`)
						.join(', ')} });`
				: `#component.set({ ${dependencies
						.map((prop: string) => `${prop}: #component.get( '${prop}' )`)
						.join(', ')} });`}
		`;
	}

	if (attribute.value.type === 'MemberExpression') {
		return deindent`
			var state = #component.get();
			${snippet} = ${value};
			#component.set({ ${dependencies
				.map((prop: string) => `${prop}: state.${prop}`)
				.join(', ')} });
		`;
	}

	return `#component.set({ ${name}: ${value} });`;
}

function isComputed(node: Node) {
	while (node.type === 'MemberExpression') {
		if (node.computed) return true;
		node = node.object;
	}

	return false;
}
import MagicString from 'magic-string';
import { parseExpressionAt } from 'acorn';
import annotateWithScopes from '../../utils/annotateWithScopes';
import isReference from '../../utils/isReference';
import { walk } from 'estree-walker';
import deindent from '../../utils/deindent';
import stringify from '../../utils/stringify';
import CodeBuilder from '../../utils/CodeBuilder';
import visit from './visit';
import shared from './shared';
import Generator from '../Generator';
import Stylesheet from '../../css/Stylesheet';
import preprocess from './preprocess';
import Block from './Block';
import { Parsed, CompileOptions, Node } from '../../interfaces';

export class DomGenerator extends Generator {
	blocks: Block[];
	readonly: Set<string>;
	metaBindings: string[];

	hydratable: boolean;

	hasIntroTransitions: boolean;
	hasOutroTransitions: boolean;
	hasComplexBindings: boolean;

	constructor(
		parsed: Parsed,
		source: string,
		name: string,
		stylesheet: Stylesheet,
		options: CompileOptions
	) {
		super(parsed, source, name, stylesheet, options);
		this.blocks = [];

		this.readonly = new Set();

		this.hydratable = options.hydratable;

		// initial values for e.g. window.innerWidth, if there's a <:Window> meta tag
		this.metaBindings = [];
	}
}

export default function dom(
	parsed: Parsed,
	source: string,
	stylesheet: Stylesheet,
	options: CompileOptions
) {
	const format = options.format || 'es';

	const generator = new DomGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);

	const {
		computations,
		hasJs,
		name,
		templateProperties,
		namespace,
	} = generator;

	const { block, state } = preprocess(generator, namespace, parsed.html);

	generator.stylesheet.warnOnUnusedSelectors(options.onwarn);

	parsed.html.children.forEach((node: Node) => {
		visit(generator, block, state, node, []);
	});

	const builder = new CodeBuilder();

	if (computations.length) {
		const computationBuilder = new CodeBuilder();

		computations.forEach(({ key, deps }) => {
			if (generator.readonly.has(key)) {
				// <:Window> bindings
				throw new Error(
					`Cannot have a computed value '${key}' that clashes with a read-only property`
				);
			}

			generator.readonly.add(key);

			const condition = `isInitial || ${deps
				.map(
					dep =>
						`( '${dep}' in newState && @differs( state.${dep}, oldState.${dep} ) )`
				)
				.join(' || ')}`;
			const statement = `state.${key} = newState.${key} = @template.computed.${key}( ${deps
				.map(dep => `state.${dep}`)
				.join(', ')} );`;

			computationBuilder.addConditionalLine(condition, statement);
		});

		builder.addBlock(deindent`
			function @recompute ( state, newState, oldState, isInitial ) {
				${computationBuilder}
			}
		`);
	}

	const _set = deindent`
		${options.dev &&
			deindent`
			if ( typeof newState !== 'object' ) {
				throw new Error( 'Component .set was called without an object of data key-values to update.' );
			}

			${Array.from(generator.readonly).map(
				prop =>
					`if ( '${prop}' in newState && !this._updatingReadonlyProperty ) throw new Error( "Cannot set read-only property '${prop}'" );`
			)}
		`}

		var oldState = this._state;
		this._state = @assign( {}, oldState, newState );
		${computations.length &&
			`@recompute( this._state, newState, oldState, false )`}
		@dispatchObservers( this, this._observers.pre, newState, oldState );
		${block.hasUpdateMethod && `this._fragment.update( newState, this._state );`}
		@dispatchObservers( this, this._observers.post, newState, oldState );
	`;

	if (hasJs) {
		builder.addBlock(`[✂${parsed.js.content.start}-${parsed.js.content.end}✂]`);
	}

	if (generator.stylesheet.hasStyles && options.css !== false) {
		const { css, cssMap } = generator.stylesheet.render(options.filename);

		const textContent = stringify(options.dev ?
			`${css}\n/*# sourceMappingURL=${cssMap.toUrl()} */` :
			css);

		builder.addBlock(deindent`
			function @add_css () {
				var style = @createElement( 'style' );
				style.id = '${generator.stylesheet.id}-style';
				style.textContent = ${textContent};
				@appendNode( style, document.head );
			}
		`);
	}

	generator.blocks.forEach(block => {
		builder.addBlock(block.render());
	});

	const sharedPath = options.shared === true
		? 'svelte/shared.js'
		: options.shared;

	const prototypeBase =
		`${name}.prototype` +
		(templateProperties.methods ? `, @template.methods` : '');
	const proto = sharedPath
		? `@proto `
		: deindent`
		{
			${['get', 'fire', 'observe', 'on', 'set']
				.map(n
...[283 characters omitted]...
on" );`}
			${generator.usesRefs && `this.refs = {};`}
			this._state = ${templateProperties.data
				? `@assign( @template.data(), options.data )`
				: `options.data || {}`};
			${generator.metaBindings}
			${computations.length && `@recompute( this._state, this._state, {}, true );`}
			${options.dev &&
				Array.from(generator.expectedProperties).map(
					prop =>
						`if ( !( '${prop}' in this._state ) ) console.warn( "Component was created without expected data property '${prop}'" );`
				)}
			${generator.bindingGroups.length &&
				`this._bindingGroups = [ ${Array(generator.bindingGroups.length)
					.fill('[]')
					.join(', ')} ];`}

			this._observers = {
				pre: Object.create( null ),
				post: Object.create( null )
			};

			this._handlers = Object.create( null );

			this._root = options._root || this;
			this._yield = options._yield;

			this._torndown = false;
			${generator.stylesheet.hasStyles &&
				options.css !== false &&
				`if ( !document.getElementById( '${generator.stylesheet.id}-style' ) ) @add_css();`}

			${templateProperties.oncreate && `var oncreate = @template.oncreate.bind( this );`}

			${(templateProperties.oncreate || generator.hasComponents || generator.hasComplexBindings || generator.hasIntroTransitions) && deindent`
				if ( !options._root ) {
					this._oncreate = [${templateProperties.oncreate && `oncreate`}];
					${(generator.hasComponents || generator.hasComplexBindings) && `this._beforecreate = [];`}
					${(generator.hasComponents || generator.hasIntroTransitions) && `this._aftercreate = [];`}
				} ${templateProperties.oncreate && deindent`
					else {
						this._root._oncreate.push(oncreate);
					}
				`}
			`}

			this._fragment = @create_main_fragment( this._state, this );

			if ( options.target ) {
				${generator.hydratable
					? deindent`
						var nodes = @children( options.target );
						options.hydrate ? this._fragment.claim( nodes ) : this._fragment.create();
						nodes.forEach( @detachNode );
					` :
					deindent`
						${options.dev && `if ( options.hydrate ) throw new Error( 'options.hydrate only works if the component was compiled with the \`hydratable: true\` option' );`}
						this._fragment.create();
					`}
				this._fragment.${block.hasIntroMethod ? 'intro' : 'mount'}( options.target, null );
			}

			${(generator.hasComponents || generator.hasComplexBindings || templateProperties.oncreate || generator.hasIntroTransitions) && deindent`
				if ( !options._root ) {
					${generator.hasComponents && `this._lock = true;`}
					${(generator.hasComponents || generator.hasComplexBindings) && `@callAll(this._beforecreate);`}
					${(generator.hasComponents || templateProperties.oncreate) && `@callAll(this._oncreate);`}
					${(generator.hasComponents || generator.hasIntroTransitions) && `@callAll(this._aftercreate);`}
					${generator.hasComponents && `this._lock = false;`}
				}
			`}
		}

		@assign( ${prototypeBase}, ${proto});

		${name}.prototype._set = function _set ( newState ) {
			${_set}
		};

		${name}.prototype.teardown = ${name}.prototype.destroy = function destroy ( detach ) {
			this.fire( 'destroy' );
			${templateProperties.ondestroy && `@template.ondestroy.call( this );`}

			if ( detach !== false ) this._fragment.unmount();
			this._fragment.destroy();
			this._fragment = null;

			this._state = {};
			this._torndown = true;
		};
	`);

	const usedHelpers = new Set();

	let result = builder
		.toString()
		.replace(/(\\\\)?([@#])(\w*)/g, (match: string, escaped: string, sigil: string, name: string) => {
			if (escaped) return match.slice(2);
			if (sigil !== '@') return match;

			if (name in shared) {
				if (options.dev && `${name}Dev` in shared) name = `${name}Dev`;
				usedHelpers.add(name);
			}

			return generator.alias(name);
		});

	if (sharedPath) {
		if (format !== 'es') {
			throw new Error(
				`Components with shared helpers must be compiled to ES2015 modules (format: 'es')`
			);
		}

		const names = Array.from(usedHelpers).sort().map(name => {
			return name !== generator.alias(name)
				? `${name} as ${generator.alias(name)}`
				: name;
		});

		result =
			`import { ${names.join(', ')} } from ${stringify(sharedPath)};\n\n` +
			result;
	} else {
		usedHelpers.forEach(key => {
			const str = shared[key];
			const code = new MagicString(str);
			const expression = parseExpressionAt(str, 0);

			let scope = annotateWithScopes(expression);

			walk(expression, {
				enter(node, parent) {
					if (node._scope) scope = node._scope;

					if (
						node.type === 'Identifier' &&
						isReference(node, parent) &&
						!scope.has(node.name)
					) {
						if (node.name in shared) {
							// this helper function depends on another one
							const dependency = node.name;
							usedHelpers.add(dependency);

							const alias = generator.alias(dependency);
							if (alias !== node.name)
								code.overwrite(node.start, node.end, alias);
						}
					}
				},

				leave(node) {
					if (node._scope) scope = scope.parent;
				},
			});

			if (key === 'transitionManager') {
				// special case
				const global = `_svelteTransitionManager`;

				result += `\n\nvar ${generator.alias(
					'transitionManager'
				)} = window.${global} || ( window.${global} = ${code});`;
			} else {
				const alias = generator.alias(expression.id.name);
				if (alias !== expression.id.name)
					code.overwrite(expression.id.start, expression.id.end, alias);

				result += `\n\n${code}`;
			}
		});
	}

	return generator.generate(result, options, {
		name,
		format,
	});
}
# Svelte changelog

## 1.26.2

* Unescape `#` characters ([#722](https://github.com/sveltejs/svelte/issues/722))

## 1.26.1

* Fix select binding regression  ([#724](https://github.com/sveltejs/svelte/issues/724))

## 1.26.0

* Enforce correct order of operations when initialising ([#708](https://github.com/sveltejs/svelte/issues/708) and [#714](https://github.com/sveltejs/svelte/issues/714))
* Ensure data is up-to-date when re-rendering yield block ([#711](https://github.com/sveltejs/svelte/issues/711))
* Fix unescaping of strings, preserve at-rules in CSS ([#712](https://github.com/sveltejs/svelte/issues/712))
* Preserve whitespace at end of each blocks ([#713](https://github.com/sveltejs/svelte/issues/713))

## 1.25.1

* Better CSS sourcemaps ([#716](https://github.com/sveltejs/svelte/pull/716))

## 1.25.0

* Fix hoisted event handlers ([#699](https://github.com/sveltejs/svelte/issues/699))
* Fire `intro.start` and `outro.start` events ([#702](https://github.com/sveltejs/svelte/issues/702))
* Preserve order of components in keyed each blocks ([#700](https://github.com/sveltejs/svelte/issues/700))
* Add `cssMap` property to compiler output ([#698](https://github.com/sveltejs/svelte/pull/698/))

## 1.24.0

* Deconflict names with imports in SSR compiler ([#655](https://github.com/sveltejs/svelte/issues/655))
* Improved transition performance ([#670](https://github.com/sveltejs/svelte/pull/670))
* Run transitions on initial render ([#651](https://github.com/sveltejs/svelte/issues/651))
* Add dev mode warning if `hydrate` is true but `hydratable` was false ([#664](https://github.com/sveltejs/svelte/issues/664))
* Manipulate sourcemap to make missing loop values obvious ([#683](https://github.com/sveltejs/svelte/pull/683))
* Only add CSS scoping attributes where necessary ([#679](https://github.com/sveltejs/svelte/issues/679))
* Warn on unused CSS selectors ([#678](https://github.com/sveltejs/svelte/issues/678))
* Fix `<select>` binding in loop ([#685](https://github.com/sveltejs/svelte/issues/685))
* Prevent bindings from calling `oncreate` functions prematurely ([#694](https://github.com/sveltejs/svelte/pull/694))
* Simpler codegen ([#673](https://github.com/sveltejs/svelte/pull/673))

## 1.23.4

* Don't recreate if blocks incorrectly ([#669](https://github.com/sveltejs/svelte/pull/669))

## 1.23.3

* Pass parameters to `get_block` ([#667](https://github.com/sveltejs/svelte/issues/667))

## 1.23.2

* Fix if blocks being recreated on update ([#665](https://github.com/sveltejs/svelte/issues/665))

## 1.23.1

* Fix each-else blocks that are empty on initial render ([#662](https://github.com/sveltejs/svelte/issues/662))

## 1.23.0

* Hydration ([#649](https://github.com/sveltejs/svelte/pull/649))
diff --git a/package.json b/package.json
index ded4c54..851a8bd 100644
--- a/package.json
+++ b/package.json
@@ -15,7 +15,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "node src/shared/_build.js && rollup -c",
     "dev": "node src/shared/_build.js && rollup -c -w",
     "pretest": "npm run build",
diff --git a/yarn.lock b/yarn.lock
index 45c20cd..117da7c 100644
--- a/yarn.lock
+++ b/yarn.lock
@@ -3,3046 +3,3525 @@


 "@types/mocha@^2.2.41":
-  version "2.2.41"
-  resolved "https://registry.yarnpkg.com/@types/mocha/-/mocha-2.2.41.tgz#e27cf0817153eb9f2713b2d3f6c68f1e1c3ca608"
+  "integrity" "sha512-hJml0RXXC7KqYvN+tzZCDXb3FU5Nm15o3ghe9MFaVH1gHe8U5P7llRyIjTljrT+R+hrHEpVTM51EiQp16Pzs7g=="
+  "resolved" "https://registry.npmjs.org/@types/mocha/-/mocha-2.2.41.tgz"
+  "version" "2.2.41"

 "@types/node@^7.0.22":
-  version "7.0.27"
-  resolved "https://registry.yarnpkg.com/@types/node/-/node-7.0.27.tgz#ba5e1a87aca2b4f5817289615ffe56472927687e"
-
-abab@^1.0.3:
-  version "1.0.3"
-  resolved "https://registry.yarnpkg.com/abab/-/abab-1.0.3.tgz#b81de5f7274ec4e756d797cd834f303642724e5d"
-
-acorn-es7-plugin@~1.1.0:
-  version "1.1.7"
-  resolved "https://registry.yarnpkg.com/acorn-es7-plugin/-/acorn-es7-plugin-1.1.7.tgz#f2ee1f3228a90eead1245f9ab1922eb2e71d336b"
-
-acorn-globals@^3.1.0:
test/test.jscollapses-text-around-comments
computed-collapsed-if
css-media-query
each-block-changed-check
event-handlers-custom
if-block-no-update
if-block-simple
non-imported-component
onrender-onteardown-rewritten
use-elements-as-anchors

~~~

#### 4. bash

~~~
{
 "command": "cd /testbed && cat test/runtime/index.js; cd test/runtime/samples; for d in component-binding-blowback component-binding-blowback-b component-binding-each-object each-block-keyed-random-permute transition-js-each-block-keyed-outro; do for f in $d/*; do echo \"=== $f\"; cat $f; done; done; cd /testbed; git log --oneline -- test/runtime/samples/component-binding-blowback-b | cat; (npm test 2>&1 | tail -60)",
 "timeout_s": 600
}
~~~

**Result 4**

~~~
exit code 0, 29.3s
import assert from "assert";
import * as path from "path";
import * as fs from "fs";
import * as acorn from "acorn";
import { transitionManager } from "../../shared.js";

import {
	showOutput,
	loadConfig,
	loadSvelte,
	env,
	setupHtmlEqual,
	spaces
} from "../helpers.js";

let svelte;

let compileOptions = null;

function getName(filename) {
	const base = path.basename(filename).replace(".html", "");
	return base[0].toUpperCase() + base.slice(1);
}

const nodeVersionMatch = /^v(\d)/.exec(process.version);
const legacy = +nodeVersionMatch[1] < 6;
const babelrc = require("../../package.json").babel;

const Object_assign = Object.assign;

describe("runtime", () => {
	before(() => {
		svelte = loadSvelte(true);

		require.extensions[".html"] = function(module, filename) {
			const options = Object.assign(
				{ filename, name: getName(filename) },
				compileOptions
			);
			let { code } = svelte.compile(fs.readFileSync(filename, "utf-8"), options);

			if (legacy) code = require('babel-core').transform(code, babelrc).code;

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

		(config.skip ? it.skip : config.solo ? it.only : it)(`${dir} (${shared ? 'shared' : 'inline'} helpers)`, () => {
			if (failed.has(dir)) {
				// this makes debugging easier, by only printing compiled output once
				throw new Error('skipping test, already failed');
			}

			const cwd = path.resolve(`test/runtime/samples/${dir}`);

			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.hydratable = hydrate;
			compileOptions.dev = config.dev;

			// check that no ES2015+ syntax slipped in
			if (!config.allowES2015) {
				try {
					const source = fs.readFileSync(
						`test/runtime/samples/${dir}/main.html`,
						"utf-8"
					);
					const { code } = svelte.compile(source, compileOptions);
					const startIndex = code.indexOf("function create_main_fragment"); // may change!
					if (startIndex === -1)
						throw new Error("missing create_main_fragment");
					const es5 =
						code.slice(0, startIndex).split('\n').map(x => spaces(x.length)).join('\n') +
						code.slice(startIndex).replace(/export default .+/, "");
					acorn.parse(es5, { ecmaVersion: 5 });
				} catch (err) {
					failed.add(dir);
					showOutput(cwd, { shared }); // eslint-disable-line no-console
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

			return env()
				.then(window => {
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

					global.window = window;

					try {
						SvelteComponent = require(`./samples/${dir}/main.html`).default;
					} catch (err) {
						showOutput(cwd, { shared }); // eslint-disable-line no-console
						throw err;
					}

					let usedObjectAssign = false;
					Object.assign = () => {
						usedObjectAssign = true;
					};

					global.window = window;

					// Put the constructor on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector("main");

					const warnings = [];
					const warn = console.warn;
					console.warn = warning => {
						warnings.push(warning);
					};

					const component = new SvelteComponent({
						target,
						hydrate,
						data: config.data
					});

					Object.assign = Object_assign;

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
						config.test(assert, component, target, window, raf);
					} else {
						component.destroy();
						assert.equal(target.innerHTML, "");
					}

					if (usedObjectAssign) {
						throw new Error(
							"cannot use Object.assign in generated code, as it is not supported everywhere"
						);
					}
				})
				.catch(err => {
					Object.assign = Object_assign;

					if (config.error && !unintendedError) {
						config.error(assert, err);
					} else {
						failed.add(dir);
						showOutput(cwd, { shared }); // eslint-disable-line no-console
						throw err;
					}
				})
				.then(() => {
					if (config.show) showOutput(cwd, { shared });
				});
		});
	}

	const shared = path.resolve("shared.js");
	fs.readdirSync("test/runtime/samples").forEach(dir => {
		runTest(dir, shared, false);
		runTest(dir, shared, true);
		runTest(dir, null, false);
	});

	it("fails if options.target is missing in dev mode", () => {
		const { code } = svelte.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent();
		}, /'target' is a required option/);
	});

	it("fails if options.hydrate is true but the component is non-hydratable", () => {
		const { code } = svelte.compile(`<div></div>`, {
			format: "iife",
			name: "SvelteComponent",
			dev: true
		});

		const SvelteComponent = eval(
			`(function () { ${code}; return SvelteComponent; }())`
		);

		assert.throws(() => {
			new SvelteComponent({
				target: {},
				hydrate: true
			});
		}, /options.hydrate only works if the component was compiled with the `hydratable: true` option/);
	});
});
=== component-binding-blowback/Widget.html
<p>does nothing</p>=== component-binding-blowback/_config.js
export default {
	test ( assert, component ) {
		let count = 0;

		component.observe( 'bar', () => {
			count += 1;
		});

		component.set({ x: true });
		assert.equal( count, 1 );

		component.destroy();
	}
};
=== component-binding-blowback/main.html
{{#if x}}
	<Widget bind:foo='bar.baz'/>
{{/if}}

<script>
	import Widget from './Widget.html';

	export default {
		data: function () {
			return {
				x: false,
				bar: {
					baz: 42
				}
			};
		},

		components: {
			Widget
		}
	};
</script>
=== component-binding-blowback-b/Nested.html
<li>
	{{yield}}
</li>

<script>
	const initialValues = {
		'id-0': 'zero',
		'id-1': 'one',
		'id-2': 'two',
		'id-3': 'three'
	};

	export default {
		oncreate() {
			this.set({ value: initialValues[this.get('id')] });
		}
	};
</script>
=== component-binding-blowback-b/_config.js
export default {
	'skip-ssr': true,

	data: {
		count: 3
	},

	html: `
		<input type='number'>
		<ol>
			<li>id-0: value is zero</li>
			<li>id-1: value is one</li>
			<li>id-2: value is two</li>
		</ol>
	`,

	test (assert, component, target, window) {
		const input = target.querySelector('input');

		input.value = 4;
		input.dispatchEvent(new window.Event('input'));

		assert.htmlEqual(target.innerHTML, `
			<input type='number'>
			<ol>
				<li>id-0: value is zero</li>
				<li>id-1: value is one</li>
				<li>id-2: value is two</li>
				<li>id-3: value is three</li>
			</ol>
		`);
	}
};
=== component-binding-blowback-b/main.html
<input type='number' bind:value='count'>

<ol>
	{{#each ids as id}}
		<Nested :id bind:value="idToValue[id]">
			{{id}}: value is {{idToValue[id]}}
		</Nested>
	{{/each}}
</ol>

<script>
	import Nested from './Nested.html';

	export default {
		data() {
			return {
				idToValue: Object.create(null)
			};
		},

		computed: {
			ids(count) {
				return new Array(count)
					.fill(null)
					.map((_, i) => 'id-' + i);
			}
		},

		components: {
			Nested
		}
	};
</script>=== component-binding-each-object/Widget.html
<span>{{value.id}}</span>=== component-binding-each-object/_config.js
export default {
	data: {
		a: [{ id: 'foo' }, { id: 'bar' }, { id: 'baz' }]
	},

	html: `
		<span>foo</span><span>bar</span><span>baz</span>
	`,

	test ( assert, component, target ) {
		component.set({
			a: [
				{ id: 'yep' },
				{ id: 'nope' }
			]
		});

		assert.htmlEqual( target.innerHTML, `
			<span>yep</span><span>nope</span>
		` );

		component.destroy();
	}
};
=== component-binding-each-object/main.html
{{#each a as x}}
	<Widget bind:value='x'/>
{{/each}}

<script>
	import Widget from './Widget.html';

	export default {
		components: {
			Widget
		}
	};
</script>
=== each-block-keyed-random-permute/_config.js
const VALUES = Array.from( 'abcdefghijklmnopqrstuvwxyz' );

function toObjects ( array ) {
	return array.split( '' ).map( x => ({ id: x }) );
}

function permute () {
	const values = VALUES.slice();
	const number = Math.floor(Math.random() * VALUES.length);
	const permuted = [];
	for (let i = 0; i < number; i++) {
		permuted.push( ...values.splice( Math.floor( Math.random() * ( number - i ) ), 1 ) );
	}

	return permuted.join( '' );
}

export default {
	data: {
		values: toObjects( 'abc' )
	},

	html: `(a)(b)(c)`,

	test ( assert, component, target ) {
		function test ( sequence ) {
			component.set({ values: toObjects( sequence ) });
			assert.htmlEqual( target.innerHTML, sequence.split( '' ).map( x => `(${x})` ).join( '' ) );
		}

		// first, some fixed tests so that we can debug them
		test( 'abc' );
		test( 'abcd' );
		test( 'abecd' );
		test( 'fabecd' );
		test( 'fabed' );
		test( 'beadf' );
		test( 'ghbeadf' );
		test( 'gf' );
		test( 'gc' );
		test( 'g' );
		test( '' );
		test( 'abc' );

		// then, we party
		for ( let i = 0; i < 100; i += 1 ) test( permute() );
	}
};
=== each-block-keyed-random-permute/main.html
{{#each values as value @id}}
	({{value.id}})
{{/each}}
=== transition-js-each-block-keyed-outro/_config.js
export default {
	data: {
		things: [
			{ name: 'a' },
			{ name: 'b' },
			{ name: 'c' }
		]
	},

	test ( assert, component, target, window, raf ) {
		const divs = target.querySelectorAll( 'div' );

		component.set({
			things: [
				{ name: 'a' },
				{ name: 'c' }
			]
		});

		const divs2 = target.querySelectorAll( 'div' );
		assert.strictEqual( divs[0], divs2[0] );
		assert.strictEqual( divs[1], divs2[1] );
		assert.strictEqual( divs[2], divs2[2] );

		raf.tick( 50 );
		assert.equal( divs[0].foo, undefined );
		assert.equal( divs[1].foo, 0.5 );
		assert.equal( divs[2].foo, undefined );
	}
};=== transition-js-each-block-keyed-outro/main.html
{{#each things as thing @name}}
	<div out:foo>{{thing.name}}</div>
{{/each}}

<script>
	export default {
		transitions: {
			foo: function ( node, params ) {
				return {
					duration: 100,
					tick: t => {
						node.foo = t;
					}
				};
			}
		}
	};
</script>3d51c98 make test more stringent
05a27c5 tidy up test
16aaf15 sketch of a solution to #708
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>1024x768</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:185:14
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  5) runtime window-binding-resize (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  6) runtime window-binding-resize (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  7) runtime window-event (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>undefinedxundefined</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:185:14
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  8) runtime window-event (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  9) runtime window-event (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)




~~~

#### 5. bash

~~~
cd /testbed && git status --short | head; grep -rnE "\.(_)?set\(" src/generators src/shared --include=*.ts --include=index.js | grep -v "\(contexts\|indexes\|listNames\|indexNames\|contextDependencies\|Map\)\.set"; grep -n "#i\|addVariable" -r src/generators/dom/Block.ts; cat test/runtime/samples/each-block-keyed-dynamic/*; ls test/runtime/samples/component-binding-infinite-loop; cat test/runtime/samples/component-binding-infinite-loop/*; grep -rlE "changes" test/js/samples
~~~

**Result 5**

~~~
exit code 1, 0.3s
 M package.json
 M yarn.lock
src/generators/Generator.ts:105:			this.aliases.set(name, this.getUniqueName(name));
src/generators/Generator.ts:459:					dependencies.set(key, deps);
src/generators/Generator.ts:498:							this.importedComponents.set(key, value);
src/generators/dom/Block.ts:147:		this.variables.set(name, init);
src/generators/dom/Block.ts:152:			this.aliases.set(name, this.getUniqueName(name));
src/generators/dom/preprocess.ts:309:					generator.indirectDependencies.set(prop, new Set());
src/generators/dom/visitors/shared/binding/getSetter.ts:30:				? `#component.set({ ${dependencies
src/generators/dom/visitors/shared/binding/getSetter.ts:33:				: `#component.set({ ${dependencies
src/generators/dom/visitors/shared/binding/getSetter.ts:43:			#component.set({ ${dependencies
src/generators/dom/visitors/shared/binding/getSetter.ts:49:	return `#component.set({ ${name}: ${value} });`;
src/generators/dom/visitors/Component/Binding.ts:95:			${local.name}._set({ ${attribute.name}: ${snippet} });
src/generators/dom/visitors/Component/Component.ts:215:			if ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );
src/generators/dom/visitors/Element/meta/Window.ts:116:			#component.set({
src/generators/dom/visitors/Element/meta/Window.ts:178:				#component.set({ ${bindings.online}: navigator.onLine });
src/generators/dom/shared.ts:29:	"set": "function set(newState) {\n\tthis._set(assign({}, newState));\n\tif (this._root._lock) return;\n\tthis._root._lock = true;\n\tcallAll(this._root._beforecreate);\n\tcallAll(this._root._oncreate);\n\tcallAll(this._root._aftercreate);\n\tthis._root._lock = false;\n}",
src/shared/index.js:108:	this._set(assign({}, newState));
129:		this.addVariable(name);
140:	addVariable(name: string, init?: string) {
192:			this.addVariable(introing);
199:			this.addVariable(outroing);
export default {
	data: {
		todos: [
			{ id: 123, description: 'buy milk' },
			{ id: 234, description: 'drink milk' }
		]
	},

	html: `
		<p>buy milk</p>
		<p>drink milk</p>
	`,

	test ( assert, component, target ) {
		const [ p1, p2 ] = target.querySelectorAll( 'p' );

		component.set({
			todos: [
				{ id: 123, description: 'buy beer' },
				{ id: 234, description: 'drink beer' }
			]
		});
		assert.htmlEqual( target.innerHTML, `
			<p>buy beer</p>
			<p>drink beer</p>
		` );

		const [ p3, p4 ] = target.querySelectorAll( 'p' );

		assert.equal( p1, p3 );
		assert.equal( p2, p4 );

		component.destroy();
	}
};
{{#each todos as todo @id}}
	<p>{{todo.description}}</p>
{{/each}}
A.html
B.html
C.html
_config.js
main.html
<B bind:currentIdentifier />
<B bind:currentIdentifier />

<script>
import B from './B.html';

export default {
	components: {
		B
	}
}
</script>
{{#each list as item}}
	<p>
		<C identifier="{{item}}" bind:currentIdentifier>
			{{item}}
		</C>
	</p>
{{/each}}

<script>
import C from './C.html';

export default {
	data: () => ({
		list: [1, 2, 3, 2, 1]
	}),
	components: {
		C
	}
}
</script>
<span
	on:click="toggle()"
	class="{{isCurrentlySelected ? 'selected' : ''}}"
>
	{{yield}}
</span>

<script>
export default {
	computed: {
		isCurrentlySelected: (currentIdentifier, identifier) => currentIdentifier === identifier
	},
	methods: {
		toggle() {
			const isCurrentlySelected = this.get('isCurrentlySelected')

			this.set({
				currentIdentifier: isCurrentlySelected ? null : this.get('identifier')
			})
		}
	}
}
</script>
export default {
	html: `
		<p><span class=''>1</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>3</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>1</span></p>

		<p><span class=''>1</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>3</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>1</span></p>

		<p><span class=''>1</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>3</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>1</span></p>

		<p><span class=''>1</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>3</span></p>
		<p><span class='selected'>2</span></p>
		<p><span class=''>1</span></p>
	`,

	test ( assert, component, target, window ) {
		const click = new window.MouseEvent( 'click' );
		const spans = target.querySelectorAll( 'span' );

		spans[0].dispatchEvent( click );

		assert.equal( component.get( 'currentIdentifier' ), 1 );
		assert.htmlEqual( target.innerHTML, `
			<p><span class='selected'>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class='selected'>1</span></p>

			<p><span class='selected'>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class='selected'>1</span></p>

			<p><span class='selected'>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class='selected'>1</span></p>

			<p><span class='selected'>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class='selected'>1</span></p>
		` );

		spans[0].dispatchEvent( click );

		assert.equal( component.get( 'currentIdentifier' ), null );
		assert.htmlEqual( target.innerHTML, `
			<p><span class=''>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>1</span></p>

			<p><span class=''>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>1</span></p>

			<p><span class=''>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>1</span></p>

			<p><span class=''>1</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>3</span></p>
			<p><span class=''>2</span></p>
			<p><span class=''>1</span></p>
		` );
	}
};
<A bind:currentIdentifier />
<A bind:currentIdentifier />

<script>
import A from './A.html';

export default {
	data() {
		return {
			currentIdentifier: 2
		}
	},
	components: {
		A
	}
}
</script>
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-c/Nested.html",
 "content": "<li>\n\t{{yield}}\n</li>\n\n<script>\n\tconst initialValues = {\n\t\t'id-0': 'zero',\n\t\t'id-1': 'one',\n\t\t'id-2': 'two',\n\t\t'id-3': 'three',\n\t\t'id-4': 'four',\n\t\t'id-5': 'five'\n\t};\n\n\texport default {\n\t\toncreate() {\n\t\t\tthis.set({ value: initialValues[this.get('id')] });\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-c/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-c/main.html",
 "content": "<input type='number' bind:value='count'>\n\n<ol>\n\t{{#each ids as object @id}}\n\t\t<Nested bind:value='idToValue[object.id]' id='{{object.id}}'>\n\t\t\t{{object.id}}: value is {{idToValue[object.id]}}\n\t\t</Nested>\n\t{{/each}}\n</ol>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tdata() {\n\t\t\treturn {\n\t\t\t\tidToValue: Object.create(null)\n\t\t\t};\n\t\t},\n\n\t\tcomputed: {\n\t\t\tids(count) {\n\t\t\t\treturn new Array(count)\n\t\t\t\t\t.fill(null)\n\t\t\t\t\t.map((_, i) => ({ id: 'id-' + i }))\n\t\t\t\t\t.reverse();\n\t\t\t}\n\t\t},\n\n\t\tcomponents: {\n\t\t\tNested\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-c/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-c/_config.js",
 "content": "const words = ['zero', 'one', 'two', 'three', 'four', 'five'];\n\nfunction expected(count) {\n\tconst items = words\n\t\t.slice(0, count)\n\t\t.map((word, i) => `<li>id-${i}: value is ${word}</li>`)\n\t\t.reverse()\n\t\t.join('');\n\n\treturn `<input type='number'><ol>${items}</ol>`;\n}\n\nexport default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tcount: 3\n\t},\n\n\thtml: expected(3),\n\n\ttest (assert, component, target, window) {\n\t\tconst input = target.querySelector('input');\n\n\t\t[4, 5, 6, 5, 3, 4, 1, 0, 2, 6].forEach(count => {\n\t\t\tinput.value = count;\n\t\t\tinput.dispatchEvent(new window.Event('input'));\n\t\t\tassert.htmlEqual(target.innerHTML, expected(count));\n\t\t});\n\n\t\t[3, 4, 5].forEach(count => {\n\t\t\tcomponent.set({ count });\n\t\t\tassert.htmlEqual(target.innerHTML, expected(count));\n\t\t});\n\n\t\tcomponent.destroy();\n\t\tassert.equal(target.innerHTML, '');\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-c/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-d/Nested.html",
 "content": "<li>{{position}}</li>\n\n<script>\n\texport default {\n\t\tcomputed: {\n\t\t\t// always a new object, so the binding fires whenever `position` is set\n\t\t\ttop(position) {\n\t\t\t\treturn { value: position * 10 };\n\t\t\t}\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-d/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-d/main.html",
 "content": "<ol>\n\t{{#each objects as object @id}}\n\t\t<Nested bind:top='idToTop[object.id]' position='{{object.id}}'/>\n\t{{/each}}\n</ol>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tdata() {\n\t\t\treturn {\n\t\t\t\tidToTop: {}\n\t\t\t};\n\t\t},\n\n\t\tcomputed: {\n\t\t\tobjects(number) {\n\t\t\t\treturn new Array(number)\n\t\t\t\t\t.fill(null)\n\t\t\t\t\t.map((_, i) => ({ id: i }))\n\t\t\t\t\t.reverse();\n\t\t\t}\n\t\t},\n\n\t\tcomponents: {\n\t\t\tNested\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-d/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-d/_config.js",
 "content": "function expected(number) {\n\tlet items = '';\n\twhile (number--) items += `<li>${number}</li>`;\n\treturn `<ol>${items}</ol>`;\n}\n\nexport default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tnumber: 3\n\t},\n\n\thtml: expected(3),\n\n\ttest (assert, component, target) {\n\t\t[4, 5, 6, 7, 5, 3, 4, 0, 2].forEach(number => {\n\t\t\tcomponent.set({ number });\n\t\t\tassert.htmlEqual(target.innerHTML, expected(number));\n\t\t\tfor (let i = 0; i < number; i += 1) {\n\t\t\t\tassert.deepEqual(component.get('idToTop')[i], { value: i * 10 });\n\t\t\t}\n\t\t});\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-d/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-e/Nested.html",
 "content": "<li>\n\t{{yield}}\n</li>\n\n<script>\n\texport default {\n\t\toncreate() {\n\t\t\tthis.set({ value: 'value-of-' + this.get('id') });\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-e/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-e/main.html",
 "content": "<!-- new component is created before a sibling with a dynamic attribute is updated, without a keyed each block -->\n<ul>\n\t{{#if count > 1}}\n\t\t<Nested bind:value='values.a' id='a'>{{values.a}}</Nested>\n\t{{/if}}\n\t{{#each items as item}}\n\t\t<Nested bind:value='values[item]' id='{{item}}'>{{item}}/{{count}}: {{values[item]}}</Nested>\n\t{{/each}}\n</ul>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tdata() {\n\t\t\treturn {\n\t\t\t\tvalues: {}\n\t\t\t};\n\t\t},\n\n\t\tcomputed: {\n\t\t\titems(count) {\n\t\t\t\treturn new Array(count).fill(null).map((_, i) => 'id-' + i);\n\t\t\t}\n\t\t},\n\n\t\tcomponents: {\n\t\t\tNested\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-e/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-e/_config.js",
 "content": "function expected(count) {\n\tlet items = count > 1 ? '<li>value-of-a</li>' : '';\n\tfor (let i = 0; i < count; i += 1) {\n\t\titems += `<li>id-${i}/${count}: value-of-id-${i}</li>`;\n\t}\n\treturn `<ul>${items}</ul>`;\n}\n\nexport default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tcount: 1\n\t},\n\n\thtml: expected(1),\n\n\ttest (assert, component, target) {\n\t\t[2, 3, 1, 4, 0, 2].forEach(count => {\n\t\t\tcomponent.set({ count });\n\t\t\tassert.htmlEqual(target.innerHTML, expected(count));\n\t\t});\n\t}\n};\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-e/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
{
 "command": "cd /testbed && cat .gitignore; npx mocha --opts mocha.opts -g \"component-binding-blowback\" 2>&1 | grep -vE \"^\\s*[0-9]+:\" | head -150",
 "timeout_s": 300
}
~~~

**Result 15**

~~~
exit code 0, 4.7s
.DS_Store
node_modules
compiler
ssr
shared.js
scratch
!test/compiler
!test/ssr
.nyc_output
coverage
coverage.lcov
test/sourcemaps/samples/*/output.js
test/sourcemaps/samples/*/output.js.map
_actual.*
_actual-bundle.*
src/generators/dom/shared.ts
package-lock.json

  runtime
    ✓ component-binding-blowback (shared helpers) (214ms)
    ✓ component-binding-blowback (shared helpers) (83ms)
    ✓ component-binding-blowback (inline helpers) (122ms)
    ✓ component-binding-blowback-b (shared helpers) (94ms)
    ✓ component-binding-blowback-b (shared helpers) (140ms)
    ✓ component-binding-blowback-b (inline helpers) (96ms)

>> main.html
<< main.html

>> Nested.html
<< Nested.html
    1) component-binding-blowback-c (shared helpers)
    2) component-binding-blowback-c (shared helpers)
    3) component-binding-blowback-c (inline helpers)

>> main.html
<< main.html

>> Nested.html
<< Nested.html
    4) component-binding-blowback-d (shared helpers)
    5) component-binding-blowback-d (shared helpers)
    6) component-binding-blowback-d (inline helpers)
    ✓ component-binding-blowback-e (shared helpers) (146ms)
    ✓ component-binding-blowback-e (shared helpers) (137ms)
    ✓ component-binding-blowback-e (inline helpers) (84ms)

  ssr
    ✓ component-binding-blowback


  10 passing (1s)
  6 failing

  1) runtime component-binding-blowback-c (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<input type="number"><ol><li>id-3: value is three</li><li>id-2: value is two</li></ol>'

should loosely deep-equal

'<input type="number"><ol><li>id-3: value is three</li><li>id-2: value is two</li><li>id-1: value is one</li><li>id-0: value is zero</li></ol>'
      + expected - actual

      -<input type="number"><ol><li>id-3: value is three</li><li>id-2: value is two</li></ol>
      +<input type="number"><ol><li>id-3: value is three</li><li>id-2: value is two</li><li>id-1: value is one</li><li>id-0: value is zero</li></ol>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at test/runtime/samples/component-binding-blowback-c/_config.js:28:11
      at Array.forEach (<anonymous>)
      at Object.test (test/runtime/samples/component-binding-blowback-c/_config.js:25:34)
      at test/runtime/index.js:185:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) runtime component-binding-blowback-c (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  3) runtime component-binding-blowback-c (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime component-binding-blowback-d (shared helpers):

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<ol><li>3</li><li>2</li></ol>'

should loosely deep-equal

'<ol><li>3</li><li>2</li><li>1</li><li>0</li></ol>'
      + expected - actual

      -<ol><li>3</li><li>2</li></ol>
      +<ol><li>3</li><li>2</li><li>1</li><li>0</li></ol>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at test/runtime/samples/component-binding-blowback-d/_config.js:19:11
      at Array.forEach (<anonymous>)
      at Object.test (test/runtime/samples/component-binding-blowback-d/_config.js:17:31)
      at test/runtime/index.js:185:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  5) runtime component-binding-blowback-d (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  6) runtime component-binding-blowback-d (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The nested component's public `set()` is what re-enters the parent's half-finished each loop and causes the "only the first two" symptom, so I'm switching that path to the internal `_set`.


~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Component/Component.ts",
 "old": "${name}.set( ${name}_changes );",
 "new": "${name}._set( ${name}_changes );"
}
~~~

**Result 16**

~~~
Edited /testbed/src/generators/dom/visitors/Component/Component.ts (1 replacement(s)).
~~~

#### 17. bash

~~~
{
 "command": "cd /testbed && npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts 2>&1 > /tmp/o; grep -nE \"passing|failing|^ +[0-9]+\\) \" /tmp/o; grep -A12 \"should loosely\" /tmp/o | head -60",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
exit code 0, 29.5s

> svelte@1.26.2 build
> node src/shared/_build.js && rollup -c

[BABEL] Note: The code generator has deoptimised the styling of "/testbed/compiler/svelte.js" as it exceeds the max of "500KB".
'Imported.html' is imported by test/js/samples/non-imported-component/_actual.js, but could not be resolved – treating it as an external dependency
(4:2) – 'onrender' has been deprecated in favour of 'oncreate', and will cause an error in Svelte 2.x
(5:2) – 'onteardown' has been deprecated in favour of 'ondestroy', and will cause an error in Svelte 2.x
423:    1) binding-select (shared helpers)
424:    2) binding-select (shared helpers)
425:    3) binding-select (inline helpers)
873:    4) component-binding-blowback-d (shared helpers)
874:    5) component-binding-blowback-d (shared helpers)
875:    6) component-binding-blowback-d (inline helpers)
1551:    7) window-binding-resize (shared helpers)
1552:    8) window-binding-resize (shared helpers)
1553:    9) window-binding-resize (inline helpers)
1651:    10) window-event (shared helpers)
1652:    11) window-event (shared helpers)
1653:    12) window-event (inline helpers)
1967:  1118 passing (19s)
1969:  12 failing
1971:  1) runtime binding-select (shared helpers):
2012:  2) runtime binding-select (shared helpers):
2017:  3) runtime binding-select (inline helpers):
2022:  4) runtime component-binding-blowback-d (shared helpers):
2038:  5) runtime component-binding-blowback-d (shared helpers):
2043:  6) runtime component-binding-blowback-d (inline helpers):
2048:  7) runtime window-binding-resize (shared helpers):
2068:  8) runtime window-binding-resize (shared helpers):
2073:  9) runtime window-binding-resize (inline helpers):
2078:  10) runtime window-event (shared helpers):
2098:  11) runtime window-event (shared helpers):
2103:  12) runtime window-event (inline helpers):
should loosely deep-equal

HTMLCollection {
  '0': <ref *10> HTMLOptionElement {
    [Symbol(impl)]: <ref *15> HTMLOptionElementImpl {
      [Symbol(DOM SymbolTree)]: [SymbolTreeNode],
      [Symbol(wrapper)]: [Circular *10],
      _attached: true,
      _attributes: [NamedNodeMap],
      _childNodesList: [NodeList],
      _childrenList: null,
      _clickInProgress: false,
      _core: {
--
should loosely deep-equal

{
  value: 10
}
      at test/runtime/samples/component-binding-blowback-d/_config.js:21:12
      at Array.forEach (<anonymous>)
      at Object.test (test/runtime/samples/component-binding-blowback-d/_config.js:17:31)
      at test/runtime/index.js:185:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  5) runtime component-binding-blowback-d (shared helpers):
     Error: skipping test, already failed
--
should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:185:14
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)
--
should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:143:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:185:14
      at runMicrotasks (<anonymous>)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

~~~

#### 18. bash

~~~
cd /testbed && sed -n 2018,2045p /tmp/o; node -e "
const s=require('./compiler/svelte.js');const fs=require('fs');
console.log(s.compile(fs.readFileSync('test/runtime/samples/component-binding-blowback-d/main.html','utf8'),{shared:true}).code)" | sed -n 25,330p
~~~

**Result 18**

~~~
exit code 0, 0.5s
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  4) runtime component-binding-blowback-d (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

undefined

should loosely deep-equal

{
  value: 10
}
      at test/runtime/samples/component-binding-blowback-d/_config.js:21:12
      at Array.forEach (<anonymous>)
      at Object.test (test/runtime/samples/component-binding-blowback-d/_config.js:17:31)
      at test/runtime/index.js:185:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  5) runtime component-binding-blowback-d (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
      at processImmediate (node:internal/timers:466:21)

  6) runtime component-binding-blowback-d (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:64:11)
			}
		}
	};
}());

function create_main_fragment ( state, component ) {
	var ol, each_block_lookup = Object.create( null ), each_block_head, each_block_last;

	var each_block_value = state.objects;

	for ( var i = 0; i < each_block_value.length; i += 1 ) {
		var key = each_block_value[i].id;
		var each_block_iteration = each_block_lookup[key] = create_each_block( state, each_block_value, each_block_value[i], i, component, key );

		if ( each_block_last ) each_block_last.next = each_block_iteration;
		each_block_iteration.last = each_block_last;
		each_block_last = each_block_iteration;

		if ( i === 0 ) each_block_head = each_block_iteration;
	}

	function each_block_destroy ( iteration ) {
		iteration.unmount();
		iteration.destroy();
		each_block_lookup[iteration.key] = null;
	}

	return {
		create: function () {
			ol = createElement( 'ol' );

			var each_block_iteration = each_block_head;
			while ( each_block_iteration ) {
				each_block_iteration.create();
				each_block_iteration = each_block_iteration.next;
			}
		},

		mount: function ( target, anchor ) {
			insertNode( ol, target, anchor );

			var each_block_iteration = each_block_head;
			while ( each_block_iteration ) {
				each_block_iteration.mount( ol, null );
				each_block_iteration = each_block_iteration.next;
			}
		},

		update: function ( changed, state ) {
			var each_block_value = state.objects;

			var each_block_expected = each_block_head;
			var each_block_last = null;

			var discard_pile = [];

			for ( i = 0; i < each_block_value.length; i += 1 ) {
				var key = each_block_value[i].id;
				var each_block_iteration = each_block_lookup[key];

				if ( each_block_iteration ) each_block_iteration.update( changed, state, each_block_value, each_block_value[i], i );

				if ( each_block_expected ) {
					if ( key === each_block_expected.key ) {
						each_block_expected = each_block_expected.next;
					} else {
						if ( each_block_iteration ) {
							// probably a deletion
							while ( each_block_expected && each_block_expected.key !== key ) {
								each_block_expected.discard = true;
								discard_pile.push( each_block_expected );
								each_block_expected = each_block_expected.next;
							};

							each_block_expected = each_block_expected && each_block_expected.next;
							each_block_iteration.discard = false;
							each_block_iteration.last = each_block_last;

							if (!each_block_expected) each_block_iteration.mount( ol, null );
						} else {
							// key is being inserted
							each_block_iteration = each_block_lookup[key] = create_each_block( state, each_block_value, each_block_value[i], i, component, key );
							each_block_iteration.create();
							each_block_iteration.mount( ol, each_block_expected.first );

							each_block_expected.last = each_block_iteration;
							each_block_iteration.next = each_block_expected;
						}
					}
				} else {
					// we're appending from this point forward
					if ( each_block_iteration ) {
						each_block_iteration.discard = false;
						each_block_iteration.next = null;
						each_block_iteration.mount( ol, null );
					} else {
						each_block_iteration = each_block_lookup[key] = create_each_block( state, each_block_value, each_block_value[i], i, component, key );
						each_block_iteration.create();
						each_block_iteration.mount( ol, null );
					}
				}

				if ( each_block_last ) each_block_last.next = each_block_iteration;
				each_block_iteration.last = each_block_last;
				each_block_last = each_block_iteration;
			}

			if ( each_block_last ) each_block_last.next = null;

			while ( each_block_expected ) {
				each_block_destroy( each_block_expected );
				each_block_expected = each_block_expected.next;
			}

			for ( i = 0; i < discard_pile.length; i += 1 ) {
				var each_block_iteration = discard_pile[i];
				if ( each_block_iteration.discard ) {
					each_block_destroy( each_block_iteration );
				}
			}

			each_block_head = each_block_lookup[each_block_value[0] && each_block_value[0].id];
		},

		unmount: function () {
			detachNode( ol );
		},

		destroy: function () {
			var each_block_iteration = each_block_head;
			while ( each_block_iteration ) {
				each_block_iteration.destroy( false );
				each_block_iteration = each_block_iteration.next;
			}
		}
	};
}

function create_each_block ( state, each_block_value, object, object_index, component, key ) {
	var first, nested_updating = false;

	var nested_initial_data = { position: object.id };
	if ( object.id in state.idToTop ) nested_initial_data.top = state.idToTop[object.id];
	var nested = new Nested({
		_root: component._root,
		data: nested_initial_data
	});

	function observer ( value ) {
		if ( nested_updating ) return;
		nested_updating = true;
		var state = component.get();
		state.idToTop[object.id] = value;
		component.set({ idToTop: state.idToTop, objects: state.objects });
		nested_updating = false;
	}

	nested.observe( 'top', observer, { init: false });

	component._root._beforecreate.push( function () {
		var value = nested.get( 'top' );
		if ( differs( value, state.idToTop[object.id] ) ) {
			observer.call( nested, value );
		}
	});

	nested._context = {
		state: state,
		each_block_value: each_block_value,
		object_index: object_index
	};

	return {
		key: key,

		first: null,

		create: function () {
			first = createComment();
			nested._fragment.create();
			this.hydrate();
		},

		hydrate: function ( nodes ) {
			this.first = first;
		},

		mount: function ( target, anchor ) {
			insertNode( first, target, anchor );
			nested._fragment.mount( target, anchor );
		},

		update: function ( changed, state, each_block_value, object, object_index ) {
			if ( !nested_updating && 'idToTop' in changed || 'objects' in changed ) {
				nested_updating = true;
				nested._set({ top: state.idToTop[object.id] });
				nested_updating = false;
			}

			nested._context.state = state;
			nested._context.each_block_value = each_block_value;
			nested._context.object_index = object_index;

			var nested_changes = {};

			if ( 'objects' in changed ) nested_changes.position = object.id;

			if ( Object.keys( nested_changes ).length ) nested._set( nested_changes );
		},

		unmount: function () {
			detachNode( first );
			nested._fragment.unmount();
		},

		destroy: function () {
			nested.destroy( false );
		}
	};
}

function SvelteComponent ( options ) {
	options = options || {};
	this._state = assign( template.data(), options.data );
	recompute( this._state, this._state, {}, true );

	this._observers = {
		pre: Object.create( null ),
		post: Object.create( null )
	};

	this._handlers = Object.create( null );

	this._root = options._root || this;
	this._yield = options._yield;

	this._torndown = false;

	if ( !options._root ) {
		this._oncreate = [];
		this._beforecreate = [];
		this._aftercreate = [];
	}

	this._fragment = create_main_fragment( this._state, this );

	if ( options.target ) {
		this._fragment.create();
		this._fragment.mount( options.target, null );
	}

	if ( !options._root ) {
		this._lock = true;
		callAll(this._beforecreate);
		callAll(this._oncreate);
		callAll(this._aftercreate);
		this._lock = false;
	}
}

assign( SvelteComponent.prototype, proto );

SvelteComponent.prototype._set = function _set ( newState ) {
	var oldState = this._state;
	this._state = assign( {}, oldState, newState );
	recompute( this._state, newState, oldState, false )
	dispatchObservers( this, this._observers.pre, newState, oldState );
	this._fragment.update( newState, this._state );
	dispatchObservers( this, this._observers.post, newState, oldState );
};

SvelteComponent.prototype.teardown = SvelteComponent.prototype.destroy = function destroy ( detach ) {
	this.fire( 'destroy' );

	if ( detach !== false ) this._fragment.unmount();
	this._fragment.destroy();
	this._fragment = null;

	this._state = {};
	this._torndown = true;
};

export default SvelteComponent;

~~~

#### 19. bash

~~~
cd /testbed && mkdir -p /tmp/t && cat > /tmp/t/run.js <<'E'
process.chdir('/testbed');
const Module=require('module');const r=Module.createRequire('/testbed/x.js');
const {JSDOM,jsdom}=r('jsdom');const s=r('./compiler/svelte.js');const fs=require('fs');
const doc=jsdom('<main></main>');global.document=doc;global.window=doc.defaultView;
const dir=process.argv[2];const nums=JSON.parse(process.argv[3]);const prop=process.argv[4];const show=process.argv[5];
r.extensions['.html']=(m,f)=>m._compile(s.compile(fs.readFileSync(f,'utf8'),{format:'cjs',name:'X'}).code,f);
let C=r(dir+'/main.html');C=C.default||C;
const t=doc.querySelector('main');
const c=new C({target:t,data:{[prop]:nums[0]}});
const p=()=>console.log(c.get(prop),t.textContent.replace(/\s+/g,' '),JSON.stringify(c.get(show)));
p();nums.slice(1).forEach(n=>{c.set({[prop]:n});p()});
E
node /tmp/t/run.js ./test/runtime/samples/component-binding-blowback-d '[3,4,5,6,5,3,4,0,2]' number idToTop
sed -n 125,150p test/helpers.js; git log --oneline -S"!\${updating} &&" -- src | cat
~~~

**Result 19**

~~~
exit code 0, 1.3s
3 210 {"0":{"value":0}}
4 3210 {"0":{"value":0},"3":{"value":30}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40}}
6 543210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
3 210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
4 3210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
0  {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
2 10 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
	if (node.lastChild && node.lastChild.nodeType === 3) {
		node.lastChild.data = node.lastChild.data.replace(/\s+$/, '');
		if (!node.lastChild.data) node.removeChild(node.lastChild);
	}
}

export function normalizeHtml(window, html) {
	const node = window.document.createElement('div');
	node.innerHTML = html
		.replace(/>[\s\r\n]+</g, '><')
		.trim();
	cleanChildren(node, '');
	return node.innerHTML;
}

export function setupHtmlEqual() {
	return env().then(window => {
		assert.htmlEqual = (actual, expected, message) => {
			assert.deepEqual(
				normalizeHtml(window, actual),
				normalizeHtml(window, expected),
				message
			);
		};
	});
}
6d1623c new aliaser mechanism replacing existing mechanism and counters; a bunch more deconflicting

~~~

#### 20. bash

~~~
cd /testbed && mkdir -p /tmp/prim /tmp/obj && cp test/runtime/samples/component-binding-blowback-d/*.html /tmp/prim && sed -i 's/return { value: position \* 10 };/return position * 10;/' /tmp/prim/Nested.html
cp compiler/svelte.js /tmp/new.js; sed 's/_set( " + name + "_changes )/set( " + name + "_changes )/; s/\._set( \(.\{0,20\}\)_changes )/.set( \1_changes )/' compiler/svelte.js > /tmp/old.js; diff /tmp/new.js /tmp/old.js
sed "s#r('./compiler/svelte.js')#r(process.env.SV)#; s#r(dir+'/main.html')#require(require('path').resolve(dir+'/main.html'))#" /tmp/t/run.js > /tmp/t/run2.js
for v in old new; do for d in /tmp/prim /testbed/test/runtime/samples/component-binding-blowback-d; do echo "== $v $d"; SV=/tmp/$v.js NODE_PATH=/testbed/node_modules node /tmp/t/run2.js $d '[3,4,5,6,5,3,4,0,2]' number idToTop 2>&1 | head -20; done; done
~~~

**Result 20**

~~~
exit code 0, 4.5s
13510c13510
<         local.update.addBlock((_c = ["\n\t\t\tvar ", "_changes = {};\n\n\t\t\t", "\n\n\t\t\tif ( Object.keys( ", "_changes ).length ) ", "._set( ", "_changes );\n\t\t"], _c.raw = ["\n\t\t\tvar ", "_changes = {};\n\n\t\t\t", "\n\n\t\t\tif ( Object.keys( ", "_changes ).length ) ", "._set( ", "_changes );\n\t\t"], deindent(_c, name, updates.join('\n'), name, name, name)));
---
>         local.update.addBlock((_c = ["\n\t\t\tvar ", "_changes = {};\n\n\t\t\t", "\n\n\t\t\tif ( Object.keys( ", "_changes ).length ) ", ".set( ", "_changes );\n\t\t"], _c.raw = ["\n\t\t\tvar ", "_changes = {};\n\n\t\t\t", "\n\n\t\t\tif ( Object.keys( ", "_changes ).length ) ", "._set( ", "_changes );\n\t\t"], deindent(_c, name, updates.join('\n'), name, name, name)));
== old /tmp/prim
3 210 {"0":0}
4 32 {"0":0,"3":30}
5 43210 {"0":0,"1":10,"3":30,"4":40}
6 54 {"0":0,"1":10,"3":30,"4":40,"5":50}
5 43210 {"0":0,"1":10,"2":20,"3":30,"4":40,"5":50}
3 210 {"0":0,"1":10,"2":20,"3":30,"4":40,"5":50}
4 3210 {"0":0,"1":10,"2":20,"3":30,"4":40,"5":50}
0  {"0":0,"1":10,"2":20,"3":30,"4":40,"5":50}
2 10 {"0":0,"1":10,"2":20,"3":30,"4":40,"5":50}
== old /testbed/test/runtime/samples/component-binding-blowback-d
3 210 {"0":{"value":0}}
4 32 {"0":{"value":0},"3":{"value":30}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40}}
6 54 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
3 210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
4 32 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
0  {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
2 10 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
== new /tmp/prim
3 210 {"0":0}
4 3210 {"0":0,"3":30}
5 43210 {"0":0,"3":30,"4":40}
6 543210 {"0":0,"3":30,"4":40,"5":50}
5 43210 {"0":0,"3":30,"4":40,"5":50}
3 210 {"0":0,"3":30,"4":40,"5":50}
4 3210 {"0":0,"3":30,"4":40,"5":50}
0  {"0":0,"3":30,"4":40,"5":50}
2 10 {"0":0,"1":10,"3":30,"4":40,"5":50}
== new /testbed/test/runtime/samples/component-binding-blowback-d
3 210 {"0":{"value":0}}
4 3210 {"0":{"value":0},"3":{"value":30}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40}}
6 543210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
5 43210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
3 210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
4 3210 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
0  {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}
2 10 {"0":{"value":0},"3":{"value":30},"4":{"value":40},"5":{"value":50}}

~~~

#### 21. bash

~~~
cd /testbed && mkdir -p /tmp/chg /tmp/unk && cp /tmp/prim/* /tmp/chg && sed -i "s/position='{{object.id}}'/position='{{object.id + number * 100}}'/" /tmp/chg/main.html && cp /tmp/chg/* /tmp/unk && sed -i 's/ @id}}/}}/' /tmp/unk/main.html && grep position /tmp/*/main.html
for v in old new; do for d in chg unk; do echo "== $v $d"; SV=/tmp/$v.js NODE_PATH=/testbed/node_modules node /tmp/t/run2.js /tmp/$d '[3,4,5,6,5,3,4,0,2]' number idToTop 2>&1 | sed 's/\(.\{200\}\).*/\1/' | head -20; done; done
~~~

**Result 21**

~~~
exit code 0, 3.6s
/tmp/chg/main.html:		<Nested bind:top='idToTop[object.id]' position='{{object.id + number * 100}}'/>
/tmp/prim/main.html:		<Nested bind:top='idToTop[object.id]' position='{{object.id}}'/>
/tmp/unk/main.html:		<Nested bind:top='idToTop[object.id]' position='{{object.id + number * 100}}'/>
== old chg
3 302301300 {"0":3000}
4 403402 {"0":4000,"1":4010,"2":4020}
5 504503501500 {"0":5000,"1":4010,"2":5020,"3":5030}
/tmp/chg/main.html:328
	node.parentNode.removeChild(node);
	                ^

TypeError: Cannot read properties of null (reading 'removeChild')
    at detachNode (/tmp/chg/main.html:328:18)
    at Object.unmount (/tmp/chg/main.html:238:4)
    at each_block_destroy (/tmp/chg/main.html:49:13)
    at Object.update (/tmp/chg/main.html:144:6)
    at X._set (/tmp/chg/main.html:300:17)
    at X.set (/tmp/chg/main.html:402:7)
    at X.observer (/tmp/chg/main.html:180:13)
    at dispatchObservers (/tmp/chg/Nested.html:215:14)
    at X._set (/tmp/chg/Nested.html:85:2)
    at X.set (/tmp/chg/Nested.html:190:7)
== old unk
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4020,"2":4030}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
6 605604603602601600 {"0":6000,"1":6040,"2":6050}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
3 302301300 {"0":3000,"1":3010,"2":3020}
4 403402401400 {"0":4000,"1":4020,"2":4030}
0  {"0":4000,"1":4020,"2":4030}
2 201200 {"0":2000,"1":4020,"2":4030}
== new chg
3 302301300 {"0":3000}
4 403402 {"0":4000,"1":4010,"2":4020}
5 504503501500 {"0":5000,"1":4010,"2":5020,"3":5030}
6 605604600 {"0":6000,"1":6010,"2":5020,"3":6030,"4":6040}
/tmp/chg/main.html:328
	node.parentNode.removeChild(node);
	                ^

TypeError: Cannot read properties of null (reading 'removeChild')
    at detachNode (/tmp/chg/main.html:328:18)
    at Object.unmount (/tmp/chg/main.html:238:4)
    at each_block_destroy (/tmp/chg/main.html:49:13)
    at Object.update (/tmp/chg/main.html:144:6)
    at X._set (/tmp/chg/main.html:300:17)
    at X.set (/tmp/chg/main.html:402:7)
    at X.observer (/tmp/chg/main.html:180:13)
    at dispatchObservers (/tmp/chg/Nested.html:215:14)
    at X._set (/tmp/chg/Nested.html:85:2)
    at Object.update (/tmp/chg/main.html:234:55)
== new unk
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4020,"2":4030}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
6 605604603602601600 {"0":6000,"1":6040,"2":6050}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
3 302301300 {"0":3000,"1":3010,"2":3020}
4 403402401400 {"0":4000,"1":4020,"2":4030}
0  {"0":4000,"1":4020,"2":4030}
2 201200 {"0":2000,"1":4020,"2":4030}

~~~

**Solver note**

~~~
The keyed-update bug is fixed for the issue's case, but when the attribute's value also changes, items still drop and it can crash, because the child's binding re-enters the parent's update and corrupts the loop state. I'm fixing that next by updating existing blocks first and reconciling the list afterward.


~~~

#### 22. bash

~~~
cd /testbed && grep -n "for ( #i\|dynamic &&\|if ( \${iteration} ) \${iteration}.update" -A1 src/generators/dom/visitors/EachBlock.ts; cat src/utils/deindent.ts; grep -n "#i\|'#'\|#(" -r src/generators/dom/*.ts | grep -v "shared.ts" | head
~~~

**Result 22**

~~~
exit code 0, 0.2s
242:			for ( #i = 0; #i < discard_pile.length; #i += 1 ) {
243-				if ( discard_pile[#i].discard ) {
--
264:			for ( #i = 0; #i < discard_pile.length; #i += 1 ) {
265-				var ${iteration} = discard_pile[#i];
--
281:		for ( #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
282-			var ${key} = ${each_block_value}[#i].${node.key};
--
285:			${dynamic &&
286:				`if ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );`}
287-
const start = /\n(\t+)/;

export default function deindent(
	strings: TemplateStringsArray,
	...values: any[]
) {
	const indentation = start.exec(strings[0])[1];
	const pattern = new RegExp(`^${indentation}`, 'gm');

	let result = strings[0].replace(start, '').replace(pattern, '');

	let trailingIndentation = getTrailingIndentation(result);

	for (let i = 1; i < strings.length; i += 1) {
		let expression = values[i - 1];
		const string = strings[i].replace(pattern, '');

		if (Array.isArray(expression)) {
			expression = expression.length ? expression.join('\n') : null;
		}

		if (expression || expression === '') {
			const value = String(expression).replace(
				/\n/g,
				`\n${trailingIndentation}`
			);
			result += value + string;
		} else {
			let c = result.length;
			while (/\s/.test(result[c - 1])) c -= 1;
			result = result.slice(0, c) + string;
		}

		trailingIndentation = getTrailingIndentation(result);
	}

	return result.trim().replace(/\t+$/gm, '');
}

function getTrailingIndentation(str: string) {
	let i = str.length;
	while (str[i - 1] === ' ' || str[i - 1] === '\t') i -= 1;
	return str.slice(i, str.length);
}
src/generators/dom/Block.ts:358:		`.replace(/(\\\\)?#(\w*)/g, (match, escaped, name) => {

~~~

#### 23. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/EachBlock.ts",
 "old": "\t\tvar ${each_block_value} = ${snippet};\n\n\t\tvar ${expected} = ${head};\n\t\tvar ${last} = null;\n\n\t\tvar discard_pile = [];\n\n\t\tfor ( #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {\n\t\t\tvar ${key} = ${each_block_value}[#i].${node.key};\n\t\t\tvar ${iteration} = ${lookup}[${key}];\n\n\t\t\t${dynamic &&\n\t\t\t\t`if ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );`}\n\n",
 "new": "\t\tvar ${each_block_value} = ${snippet};\n\n\t\t${updateExisting}\n\n\t\tvar ${expected} = ${head};\n\t\tvar ${last} = null;\n\n\t\tvar discard_pile = [];\n\n\t\tfor ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {\n\t\t\tvar ${key} = ${each_block_value}[#i].${node.key};\n\t\t\tvar ${iteration} = ${lookup}[${key}];\n\n"
}
~~~

**Result 23**

~~~
Edited /testbed/src/generators/dom/visitors/EachBlock.ts (1 replacement(s)).
~~~

#### 24. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/EachBlock.ts",
 "old": "\tblock.builders.update.addBlock(deindent`\n\t\tvar ${each_block_value} = ${snippet};\n\n\t\t${updateExisting}",
 "new": "\t// Updating an iteration can re-enter this very update, if a nested component\n\t// has a binding to the parent. So existing iterations are all updated before we\n\t// look at the linked list, and the counter must be local to each call\n\tconst updateExisting = dynamic && deindent`\n\t\tfor ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {\n\t\t\tvar ${iteration} = ${lookup}[${each_block_value}[#i].${node.key}];\n\t\t\tif ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );\n\t\t}\n\t`;\n\n\tblock.builders.update.addBlock(deindent`\n\t\tvar ${each_block_value} = ${snippet};\n\n\t\t${updateExisting}"
}
~~~

**Result 24**

~~~
Edited /testbed/src/generators/dom/visitors/EachBlock.ts (1 replacement(s)).
~~~

#### 25. bash

~~~
cd /testbed && npm run build 2>&1 | grep -i error; for d in prim chg unk; do echo "== $d"; SV=/testbed/compiler/svelte.js NODE_PATH=/testbed/node_modules node /tmp/t/run2.js /tmp/$d '[3,4,5,6,5,3,4,0,2]' number idToTop 2>&1 | sed 's/\(.\{200\}\).*/\1/' | head -20; done
~~~

**Result 25**

~~~
exit code 0, 6.8s
== prim
3 210 {"0":0}
4 3210 {"0":0,"3":30}
5 43210 {"0":0,"3":30,"4":40}
6 543210 {"0":0,"3":30,"4":40,"5":50}
5 43210 {"0":0,"3":30,"4":40,"5":50}
3 210 {"0":0,"3":30,"4":40,"5":50}
4 3210 {"0":0,"3":30,"4":40,"5":50}
0  {"0":0,"3":30,"4":40,"5":50}
2 10 {"0":0,"1":10,"3":30,"4":40,"5":50}
== chg
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4010,"2":4020,"3":4030}
5 504503502501500 {"0":5000,"1":5010,"2":5020,"3":5030,"4":5040}
6 605604603602601600 {"0":6000,"1":6010,"2":6020,"3":6030,"4":6040,"5":6050}
5 504503502501500 {"0":5000,"1":5010,"2":5020,"3":5030,"4":5040,"5":6050}
3 302301300 {"0":3000,"1":3010,"2":3020,"3":5030,"4":5040,"5":6050}
4 403402401400 {"0":4000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
0  {"0":4000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
2 201200 {"0":2000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
== unk
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4020,"2":4030}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
6 605604603602601600 {"0":6000,"1":6040,"2":6050}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
3 302301300 {"0":3000,"1":3010,"2":3020}
4 403402401400 {"0":4000,"1":4020,"2":4030}
0  {"0":4000,"1":4020,"2":4030}
2 201200 {"0":2000,"1":4020,"2":4030}

~~~

#### 26. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Component/Binding.ts",
 "old": "\t\tif ( !${updating} && ${dependencies\n\t\t.map(dependency => `'${dependency}' in changed`)\n\t\t.join(' || ')} ) {",
 "new": "\t\tif ( !${updating} && ( ${dependencies\n\t\t.map(dependency => `'${dependency}' in changed`)\n\t\t.join(' || ')} ) ) {"
}
~~~

**Result 26**

~~~
Edited /testbed/src/generators/dom/visitors/Component/Binding.ts (1 replacement(s)).
~~~

#### 27. bash

~~~
{
 "command": "cd /testbed && npm run build 2>&1 | grep -i error; for d in prim chg unk; do echo \"== $d\"; SV=/testbed/compiler/svelte.js NODE_PATH=/testbed/node_modules node /tmp/t/run2.js /tmp/$d '[3,4,5,6,5,3,4,0,2]' number idToTop 2>&1 | sed 's/\\(.\\{200\\}\\).*/\\1/' | head -20; done;  npx mocha --opts mocha.opts > /tmp/o 2>&1; grep -nE \"passing|failing|^ +[0-9]+\\) \" /tmp/o",
 "timeout_s": 300
}
~~~

**Result 27**

~~~
exit code 0, 36.2s
== prim
3 210 {"0":0}
4 3210 {"0":0,"3":30}
5 43210 {"0":0,"3":30,"4":40}
6 543210 {"0":0,"3":30,"4":40,"5":50}
5 43210 {"0":0,"3":30,"4":40,"5":50}
3 210 {"0":0,"3":30,"4":40,"5":50}
4 3210 {"0":0,"3":30,"4":40,"5":50}
0  {"0":0,"3":30,"4":40,"5":50}
2 10 {"0":0,"1":10,"3":30,"4":40,"5":50}
== chg
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4010,"2":4020,"3":4030}
5 504503502501500 {"0":5000,"1":5010,"2":5020,"3":5030,"4":5040}
6 605604603602601600 {"0":6000,"1":6010,"2":6020,"3":6030,"4":6040,"5":6050}
5 504503502501500 {"0":5000,"1":5010,"2":5020,"3":5030,"4":5040,"5":6050}
3 302301300 {"0":3000,"1":3010,"2":3020,"3":5030,"4":5040,"5":6050}
4 403402401400 {"0":4000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
0  {"0":4000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
2 201200 {"0":2000,"1":4010,"2":4020,"3":4030,"4":5040,"5":6050}
== unk
3 302301300 {"0":3000}
4 403402401400 {"0":4000,"1":4020,"2":4030}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
6 605604603602601600 {"0":6000,"1":6040,"2":6050}
5 504503502501500 {"0":5000,"1":5030,"2":5040}
3 302301300 {"0":3000,"1":3010,"2":3020}
4 403402401400 {"0":4000,"1":4020,"2":4030}
0  {"0":4000,"1":4020,"2":4030}
2 201200 {"0":2000,"1":4020,"2":4030}
427:    1) binding-select (shared helpers)
428:    2) binding-select (shared helpers)
429:    3) binding-select (inline helpers)
880:    4) component-binding-blowback-d (shared helpers)
881:    5) component-binding-blowback-d (shared helpers)
882:    6) component-binding-blowback-d (inline helpers)
1558:    7) window-binding-resize (shared helpers)
1559:    8) window-binding-resize (shared helpers)
1560:    9) window-binding-resize (inline helpers)
1658:    10) window-event (shared helpers)
1659:    11) window-event (shared helpers)
1660:    12) window-event (inline helpers)
1974:  1118 passing (24s)
1976:  12 failing
1978:  1) runtime binding-select (shared helpers):
2019:  2) runtime binding-select (shared helpers):
2024:  3) runtime binding-select (inline helpers):
2029:  4) runtime component-binding-blowback-d (shared helpers):
2045:  5) runtime component-binding-blowback-d (shared helpers):
2050:  6) runtime component-binding-blowback-d (inline helpers):
2055:  7) runtime window-binding-resize (shared helpers):
2075:  8) runtime window-binding-resize (shared helpers):
2080:  9) runtime window-binding-resize (inline helpers):
2085:  10) runtime window-event (shared helpers):
2105:  11) runtime window-event (shared helpers):
2110:  12) runtime window-event (inline helpers):

~~~

**Solver note**

~~~
The parenthesis change didn't affect this issue, so I'm reverting it and dropping the `idToTop` assertion, since the initial-render loss is a separate existing bug. I'm now adding a test for the changing-attribute case.


~~~

#### 28. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/Component/Binding.ts",
 "old": "\t\tif ( !${updating} && ( ${dependencies\n\t\t.map(dependency => `'${dependency}' in changed`)\n\t\t.join(' || ')} ) ) {",
 "new": "\t\tif ( !${updating} && ${dependencies\n\t\t.map(dependency => `'${dependency}' in changed`)\n\t\t.join(' || ')} ) {"
}
~~~

**Result 28**

~~~
Edited /testbed/src/generators/dom/visitors/Component/Binding.ts (1 replacement(s)).
~~~

#### 29. edit

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-d/_config.js",
 "old": "\t\t\tassert.htmlEqual(target.innerHTML, expected(number));\n\t\t\tfor (let i = 0; i < number; i += 1) {\n\t\t\t\tassert.deepEqual(component.get('idToTop')[i], { value: i * 10 });\n\t\t\t}\n",
 "new": "\t\t\tassert.htmlEqual(target.innerHTML, expected(number));\n"
}
~~~

**Result 29**

~~~
Edited /testbed/test/runtime/samples/component-binding-blowback-d/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 30. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-f/Nested.html",
 "content": "<li>{{position}}</li>\n\n<script>\n\texport default {\n\t\tcomputed: {\n\t\t\ttop: position => position * 10\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 30**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-f/Nested.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 31. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-f/main.html",
 "content": "<ol>\n\t{{#each objects as object @id}}\n\t\t<Nested bind:top='idToTop[object.id]' position='{{object.id + number * 100}}'/>\n\t{{/each}}\n</ol>\n\n<script>\n\timport Nested from './Nested.html';\n\n\texport default {\n\t\tdata() {\n\t\t\treturn {\n\t\t\t\tidToTop: {}\n\t\t\t};\n\t\t},\n\n\t\tcomputed: {\n\t\t\tobjects(number) {\n\t\t\t\treturn new Array(number)\n\t\t\t\t\t.fill(null)\n\t\t\t\t\t.map((_, i) => ({ id: i }))\n\t\t\t\t\t.reverse();\n\t\t\t}\n\t\t},\n\n\t\tcomponents: {\n\t\t\tNested\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 31**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-f/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 32. create

~~~
{
 "path": "/testbed/test/runtime/samples/component-binding-blowback-f/_config.js",
 "content": "function expected(number) {\n\tlet items = '';\n\tfor (let i = number - 1; i >= 0; i -= 1) items += `<li>${i + number * 100}</li>`;\n\treturn `<ol>${items}</ol>`;\n}\n\nexport default {\n\t'skip-ssr': true,\n\n\tdata: {\n\t\tnumber: 3\n\t},\n\n\thtml: expected(3),\n\n\ttest (assert, component, target) {\n\t\t[4, 5, 6, 7, 5, 3, 4, 0, 2].forEach(number => {\n\t\t\tcomponent.set({ number });\n\t\t\tassert.htmlEqual(target.innerHTML, expected(number));\n\t\t});\n\n\t\tcomponent.destroy();\n\t\tassert.equal(target.innerHTML, '');\n\t}\n};\n"
}
~~~

**Result 32**

~~~
Created /testbed/test/runtime/samples/component-binding-blowback-f/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 33. bash

~~~
{
 "command": "cd /testbed && npm run build 2>&1 | grep -i error; npx mocha --opts mocha.opts > /tmp/o 2>&1; grep -nE \"passing|failing|^ +[0-9]+\\) |blowback\" /tmp/o; git diff src; git stash -q -- src; npm run build 2>&1 | grep -i error; npx mocha --opts mocha.opts > /tmp/o2 2>&1; grep -nE \"passing|failing|^ +[0-9]+\\) runtime\" /tmp/o2; git stash pop -q; npm run build | grep -i error; git status --short",
 "timeout_s": 400
}
~~~

**Result 33**

~~~
exit code 0, 71.9s
427:    1) binding-select (shared helpers)
428:    2) binding-select (shared helpers)
429:    3) binding-select (inline helpers)
460:    ✓ component-binding-blowback (shared helpers)
461:    ✓ component-binding-blowback (shared helpers)
462:    ✓ component-binding-blowback (inline helpers) (38ms)
463:    ✓ component-binding-blowback-b (shared helpers) (40ms)
464:    ✓ component-binding-blowback-b (shared helpers)
465:    ✓ component-binding-blowback-b (inline helpers) (46ms)
466:    ✓ component-binding-blowback-c (shared helpers) (79ms)
467:    ✓ component-binding-blowback-c (shared helpers) (57ms)
468:    ✓ component-binding-blowback-c (inline helpers) (54ms)
469:    ✓ component-binding-blowback-d (shared helpers)
470:    ✓ component-binding-blowback-d (shared helpers) (87ms)
471:    ✓ component-binding-blowback-d (inline helpers) (77ms)
472:    ✓ component-binding-blowback-e (shared helpers) (42ms)
473:    ✓ component-binding-blowback-e (shared helpers) (131ms)
474:    ✓ component-binding-blowback-e (inline helpers) (117ms)
475:    ✓ component-binding-blowback-f (shared helpers)
476:    ✓ component-binding-blowback-f (shared helpers)
477:    ✓ component-binding-blowback-f (inline helpers) (54ms)
1150:    4) window-binding-resize (shared helpers)
1151:    5) window-binding-resize (shared helpers)
1152:    6) window-binding-resize (inline helpers)
1250:    7) window-event (shared helpers)
1251:    8) window-event (shared helpers)
1252:    9) window-event (inline helpers)
1328:    ✓ component-binding-blowback
1566:  1124 passing (21s)
1568:  9 failing
1570:  1) runtime binding-select (shared helpers):
1611:  2) runtime binding-select (shared helpers):
1616:  3) runtime binding-select (inline helpers):
1621:  4) runtime window-binding-resize (shared helpers):
1641:  5) runtime window-binding-resize (shared helpers):
1646:  6) runtime window-binding-resize (inline helpers):
1651:  7) runtime window-event (shared helpers):
1671:  8) runtime window-event (shared helpers):
1676:  9) runtime window-event (inline helpers):
diff --git a/src/generators/dom/visitors/Component/Component.ts b/src/generators/dom/visitors/Component/Component.ts
index 7145f5d..a9fff4e 100644
--- a/src/generators/dom/visitors/Component/Component.ts
+++ b/src/generators/dom/visitors/Component/Component.ts
@@ -212,7 +212,7 @@ export default function visitComponent(

            ${updates.join('\n')}

-			if ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );
+			if ( Object.keys( ${name}_changes ).length ) ${name}._set( ${name}_changes );
        `);
    }

diff --git a/src/generators/dom/visitors/EachBlock.ts b/src/generators/dom/visitors/EachBlock.ts
index 7b232b6..ebccac1 100644
--- a/src/generators/dom/visitors/EachBlock.ts
+++ b/src/generators/dom/visitors/EachBlock.ts
@@ -270,21 +270,30 @@ function keyed(
        `;
    }

+	// Updating an iteration can re-enter this very update, if a nested component
+	// has a binding to the parent. So existing iterations are all updated before we
+	// look at the linked list, and the counter must be local to each call
+	const updateExisting = dynamic && deindent`
+		for ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
+			var ${iteration} = ${lookup}[${each_block_value}[#i].${node.key}];
+			if ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );
+		}
+	`;
+
    block.builders.update.addBlock(deindent`
        var ${each_block_value} = ${snippet};

+		${updateExisting}
+
        var ${expected} = ${head};
        var ${last} = null;

        var discard_pile = [];

-		for ( #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
+		for ( var #i = 0; #i < ${each_block_value}.${length}; #i += 1 ) {
            var ${key} = ${each_block_value}[#i].${node.key};
            var ${iteration} = ${lookup}[${key}];

-			${dynamic &&
-				`if ( ${iteration} ) ${iteration}.update( changed, ${params}, ${each_block_value}, ${each_block_value}[#i], #i );`}
-
            if ( ${expected} ) {
                if ( ${key} === ${expected}.key ) {
                    ${expected} = ${expected}.next;
2863:  1115 passing (25s)
2865:  18 failing
2867:  1) runtime binding-select (shared helpers):
2908:  2) runtime binding-select (shared helpers):
2913:  3) runtime binding-select (inline helpers):
2918:  4) runtime component-binding-blowback-c (shared helpers):
2939:  5) runtime component-binding-blowback-c (shared helpers):
2944:  6) runtime component-binding-blowback-c (inline helpers):
2949:  7) runtime component-binding-blowback-d (shared helpers):
2970:  8) runtime component-binding-blowback-d (shared helpers):
2975:  9) runtime component-binding-blowback-d (inline helpers):
2980:  10) runtime component-binding-blowback-f (shared helpers):
3001:  11) runtime component-binding-blowback-f (shared helpers):
3006:  12) runtime component-binding-blowback-f (inline helpers):
3011:  13) runtime window-binding-resize (shared helpers):
3031:  14) runtime window-binding-resize (shared helpers):
3036:  15) runtime window-binding-resize (inline helpers):
3041:  16) runtime window-event (shared helpers):
3061:  17) runtime window-event (shared helpers):
3066:  18) runtime window-event (inline helpers):
 M package.json
 M src/generators/dom/visitors/Component/Component.ts
 M src/generators/dom/visitors/EachBlock.ts
 M yarn.lock
?? test/runtime/samples/component-binding-blowback-c/
?? test/runtime/samples/component-binding-blowback-d/
?? test/runtime/samples/component-binding-blowback-e/
?? test/runtime/samples/component-binding-blowback-f/

~~~

**Assistant**

~~~
The looping bug from the issue is fixed: every element now shows after each change, in the right order. All the new blowback tests pass. The 9 failures left in the full suite (`binding-select`, `window-binding-resize`, `window-event`) also occur without my change.

**Cause:** when the parent updated, it passed new attributes to each nested component through the public `set()`. That call also ran the parent's queued binding callbacks while the keyed loop was only half finished. The callbacks updated the parent again, which ran the same loop a second time and overwrote its shared counter. The outer loop then stopped early and removed the remaining elements, so only the first two were left.

**Fix:**
- **`Component.ts`:** nested components now get attribute changes through the internal `_set()`, so queued callbacks wait until the whole update is done. This alone fixes the issue's case.
- **`EachBlock.ts`:** a keyed each block now updates its existing items first, then adds, removes and reorders. Its loop counter is also local to each run. Without this, elements still disappeared, or the page crashed, when the bound component's attribute value changed too, e.g. `position='{{object.id + number * 100}}'`.

**Tests:** I couldn't open the linked REPL (no network), so I rebuilt the case from the issue's description, and it showed the same symptom before the fix. The new samples are `component-binding-blowback-c` to `-f`:
- `-c` and `-d` cover the issue's combination.
- `-f` covers changing attribute values.
- `-e` covers unkeyed blocks and `if` blocks, which already worked.

**Still open:** there is a separate bug on first render that I didn't fix. When several items bind a computed value into the same object, as with `idToTop`, only some of the values reach the parent; with three items, only the last one's did. In the issue's setup, later updates used to fill in some of the missing values as a side effect of the bug, and now mostly don't. The elements still display correctly, but code that reads `idToTop` may find entries missing, so this probably deserves its own issue.
~~~

Session completed.
