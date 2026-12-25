# sveltejs__svelte-510

Local evaluation result: resolved.

Submitted patch SHA-256: `5b5755fb2b16e1617497bb3538687ca75f3a533393ae84941de5643ba577b082`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -50; ls; ls src/generators/dom/visitors; cat src/generators/dom/visitors/EachBlock.*; ls -d test/runtime/samples/each* ; ls test/js/samples; grep -rn "destroy( true )" src
~~~

**Result 1**

~~~
exit code 0, 0.5s
4012414 -> v1.17.0
cf86d8c Merge pull request #503 from sveltejs/restart-audio
6b2c927 Merge pull request #501 from sveltejs/gh-498-b
1a96dd3 Merge pull request #500 from sveltejs/gh-498
0ed26a8 Merge pull request #499 from sveltejs/gh-495
 M package.json
?? package-lock.json
{
  "name": "svelte",
  "version": "1.17.0",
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
    "build": "npm run build:main && npm run build:shared && npm run build:ssr",
    "build:main": "rollup -c rollup/rollup.config.main.js",
    "build:shared": "rollup -c rollup/rollup.config.shared.js",
    "build:ssr": "rollup -c rollup/rollup.config.ssr.js",
    "pretest": "npm run build",
    "prepublish": "npm run lint && npm run build"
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
    "acorn": "^4.0.4",
    "babel": "^6.23.0",
    "babel-core": "^6.23.1",
    "babel-plugin-istanbul": "^3.0.0",
    "babel-plugin-transform-es2015-arrow-functions": "^6.22.0",
    "babel-plugin-transform-es2015-block-scoping": "^6.23.0",
    "babel-plugin-transform-es2015-destructuring": "^6.23.0",
    "babel-plugin-transform-es2015-modules-commonjs": "^6.23.0",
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
rollup
shared.js
src
ssr
test
Component
EachBlock.js
Element
IfBlock.js
MustacheTag.js
RawMustacheTag.js
Text.js
YieldTag.js
index.js
shared
import CodeBuilder from '../../../utils/CodeBuilder.js';
import deindent from '../../../utils/deindent.js';
import visit from '../visit.js';

export default function visitEachBlock ( generator, block, state, node ) {
	const each_block = generator.getUniqueName( `each_block` );
	const create_each_block = node._block.name;
	const each_block_value = node._block.listName;
	const iterations = block.getUniqueName( `${each_block}_iterations` );
	const i = block.alias( `i` );
	const params = block.params.join( ', ' );
	const anchor = block.getUniqueName( `${each_block}_anchor` );

	const vars = { each_block, create_each_block, each_block_value, iterations, i, params, anchor };

	const { snippet } = block.contextualise( node.expression );

	block.createAnchor( anchor, state.parentNode );
	block.builders.create.addLine( `var ${each_block_value} = ${snippet};` );
	block.builders.create.addLine( `var ${iterations} = [];` );

	if ( node.key ) {
		keyed( generator, block, state, node, snippet, vars );
	} else {
		unkeyed( generator, block, state, node, snippet, vars );
	}

	const isToplevel = !state.parentNode;

	if ( isToplevel ) {
		block.builders.mount.addBlock( deindent`
			for ( var ${i} = 0; ${i} < ${iterations}.length; ${i} += 1 ) {
				${iterations}[${i}].mount( ${block.target}, ${anchor} );
			}
		` );
	}

	block.builders.destroy.addBlock(
		`${generator.helper( 'destroyEach' )}( ${iterations}, ${isToplevel ? 'detach' : 'false'}, 0 );` );

	if ( node.else ) {
		const each_block_else = generator.getUniqueName( `${each_block}_else` );

		block.builders.create.addLine( `var ${each_block_else} = null;` );

		// TODO neaten this up... will end up with an empty line in the block
		block.builders.create.addBlock( deindent`
			if ( !${each_block_value}.length ) {
				${each_block_else} = ${node.else._block.name}( ${params}, ${block.component} );
				${!isToplevel ? `${each_block_else}.mount( ${state.parentNode}, ${anchor} );` : ''}
			}
		` );

		block.builders.mount.addBlock( deindent`
			if ( ${each_block_else} ) {
				${each_block_else}.mount( ${state.parentNode || block.target}, ${anchor} );
			}
		` );

		if ( node.else._block.hasUpdateMethod ) {
			block.builders.update.addBlock( deindent`
				if ( !${each_block_value}.length && ${each_block_else} ) {
					${each_block_else}.update( changed, ${params} );
				} else if ( !${each_block_value}.length ) {
					${each_block_else} = ${node.else._block.name}( ${params}, ${block.component} );
					${each_block_else}.mount( ${anchor}.parentNode, ${anchor} );
				} else if ( ${each_block_else} ) {
					${each_block_else}.destroy( true );
				}
			` );
		} else {
			block.builders.update.addBlock( deindent`
				if ( ${each_block_value}.length ) {
					if ( ${each_block_else} ) ${each_block_else}.destroy( true );
				} else if ( !${each_block_else} ) {
					${each_block_else} = ${node.else._block.name}( ${params}, ${block.component} );
					${each_block_else}.mount( ${anchor}.parentNode, ${anchor} );
				}
			` );
		}


		block.builders.destroy.addBlock( deindent`
			if ( ${each_block_else} ) {
				${each_block_else}.destroy( ${isToplevel ? 'detach' : 'false'} );
			}
		` );
	}

	const childState = Object.assign( {}, state, {
		parentNode: null,
		inEachBlock: true
	});

	node.children.forEach( child => {
		visit( generator, node._block, childState, child );
	});

	if ( node.else ) {
		const childState = Object.assign( {}, state, {
			parentNode: null
		});

		node.else.children.forEach( child => {
			visit( generator, node.else._block, childState, child );
		});
	}
}

function keyed ( generator, block, state, node, snippet, { each_block, create_each_block, each_block_value, iterations, i, params, anchor } ) {
	const fragment = block.getUniqueName( 'fragment' );
	const value = block.getUniqueName( 'value' );
	const key = block.getUniqueName( 'key' );
	const lookup = block.getUniqueName( `${each_block}_lookup` );
	const _lookup = block.getUniqueName( `_${each_block}_lookup` );
	const iteration = block.getUniqueName( `${each_block}_iteration` );
	const _iterations = block.getUniqueName( `_${each_block}_iterations` );

	block.builders.create.addLine( `var ${lookup} = Object.create( null );` );

	const create = new CodeBuilder();

	create.addBlock( deindent`
		var ${key} = ${each_block_value}[${i}].${node.key};
		${iterations}[${i}] = ${lookup}[ ${key} ] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i}, ${block.component}${node.key ? `, ${key}` : `` } );
	` );

	if ( state.parentNode ) {
		create.addLine(
			`${iterations}[${i}].mount( ${state.parentNode}, ${anchor} );`
		);
	}

	block.builders.create.addBlock( deindent`
		for ( var ${i} = 0; ${i} < ${each_block_value}.length; ${i} += 1 ) {
			${create}
		}
	` );

	const consequent = node._block.hasUpdateMethod ?
		deindent`
			${_iterations}[${i}] = ${_lookup}[ ${key} ] = ${lookup}[ ${key} ];
			${_lookup}[ ${key} ].update( changed, ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i} );
		` :
		`${_iterations}[${i}] = ${_lookup}[ ${key} ] = ${lookup}[ ${key} ];`;

	block.builders.update.addBlock( deindent`
		var ${each_block_value} = ${snippet};
		var ${_iterations} = [];
		var ${_lookup} = Object.create( null );

		var ${fragment} = document.createDocumentFragment();

		// create new iterations as necessary
		for ( var ${i} = 0; ${i} < ${each_block_value}.length; ${i} += 1 ) {
			var ${value} = ${each_block_value}[${i}];
			var ${key} = ${value}.${node.key};

			if ( ${lookup}[ ${key} ] ) {
				${consequent}
			} else {
				${_iterations}[${i}] = ${_lookup}[ ${key} ] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i}, ${block.component}${node.key ? `, ${key}` : `` } );
			}

			${_iterations}[${i}].mount( ${fragment}, null );
		}

		// remove old iterations
		for ( var ${i} = 0; ${i} < ${iterations}.length; ${i} += 1 ) {
			var ${iteration} = ${iterations}[${i}];
			if ( !${_lookup}[ ${iteration}.key ] ) {
				${iteration}.destroy( true );
			}
		}

		${anchor}.parentNode.insertBefore( ${fragment}, ${anchor} );

		${iterations} = ${_iterations};
		${lookup} = ${_lookup};
	` );
}

function unkeyed ( generator, block, state, node, snippet, { create_each_block, each_block_value, iterations, i, params, anchor } ) {
	const create = new CodeBuilder();

	create.addLine(
		`${iterations}[${i}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i}, ${block.component} );`
	);

	if ( state.parentNode ) {
		create.addLine(
			`${iterations}[${i}].mount( ${state.parentNode}, ${anchor} );`
		);
	}

	block.builders.create.addBlock( deindent`
		for ( var ${i} = 0; ${i} < ${each_block_value}.length; ${i} += 1 ) {
			${create}
		}
	` );

	const dependencies = block.findDependencies( node.expression );
	const allDependencies = new Set( node._block.dependencies );
	dependencies.forEach( dependency => {
		allDependencies.add( dependency );
	});

	const condition = Array.from( allDependencies )
		.map( dependency => `'${dependency}' in changed` )
		.join( ' || ' );

	if ( condition !== '' ) {
		const forLoopBody = node._block.hasUpdateMethod ?
			deindent`
				if ( ${iterations}[${i}] ) {
					${iterations}[${i}].update( changed, ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i} );
				} else {
					${iterations}[${i}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i}, ${block.component} );
					${iterations}[${i}].mount( ${anchor}.parentNode, ${anchor} );
				}
			` :
			deindent`
				${iterations}[${i}] = ${create_each_block}( ${params}, ${each_block_value}, ${each_block_value}[${i}], ${i}, ${block.component} );
				${iterations}[${i}].mount( ${anchor}.parentNode, ${anchor} );
			`;

		const start = node._block.hasUpdateMethod ? '0' : `${iterations}.length`;

		block.builders.update.addBlock( deindent`
			var ${each_block_value} = ${snippet};

			if ( ${condition} ) {
				for ( var ${i} = ${start}; ${i} < ${each_block_value}.length; ${i} += 1 ) {
					${forLoopBody}
				}

				${generator.helper( 'destroyEach' )}( ${iterations}, true, ${each_block_value}.length );

				${iterations}.length = ${each_block_value}.length;
			}
		` );
	}
}test/runtime/samples/each-block
test/runtime/samples/each-block-containing-if
test/runtime/samples/each-block-dynamic-else-static
test/runtime/samples/each-block-else
test/runtime/samples/each-block-indexed
test/runtime/samples/each-block-keyed
test/runtime/samples/each-block-random-permute
test/runtime/samples/each-block-text-node
test/runtime/samples/each-blocks-expression
test/runtime/samples/each-blocks-nested
test/runtime/samples/each-blocks-nested-b
collapses-text-around-comments
computed-collapsed-if
each-block-changed-check
event-handlers-custom
if-block-no-update
if-block-simple
src/generators/dom/visitors/EachBlock.js:68:					${each_block_else}.destroy( true );
src/generators/dom/visitors/EachBlock.js:74:					if ( ${each_block_else} ) ${each_block_else}.destroy( true );
src/generators/dom/visitors/EachBlock.js:172:				${iteration}.destroy( true );
src/generators/dom/visitors/IfBlock.js:92:				${name}.destroy( true );
src/generators/dom/visitors/IfBlock.js:104:				${name}.destroy( true );
src/generators/dom/visitors/IfBlock.js:139:				if ( ${name} ) ${name}.destroy( true );
src/generators/dom/visitors/IfBlock.js:147:				if ( ${name} ) ${name}.destroy( true );

~~~

#### 2. bash

~~~
cd /testbed; cat src/generators/dom/visitors/IfBlock.*; for d in test/runtime/samples/each-block*else*; do echo "== $d"; tail -n +1 $d/*; done; grep -rn "_else" test/js test/runtime/samples -l | head; git log --oneline -8 -- src/generators/dom/visitors/EachBlock.js src/generators/dom/visitors/EachBlock.ts
~~~

**Result 2**

~~~
exit code 0, 0.4s
import deindent from '../../../utils/deindent.js';
import visit from '../visit.js';

function isElseIf ( node ) {
	return node && node.children.length === 1 && node.children[0].type === 'IfBlock';
}

function getBranches ( generator, block, state, node ) {
	const branches = [{
		condition: block.contextualise( node.expression ).snippet,
		block: node._block.name,
		dynamic: node._block.dependencies.size > 0
	}];

	visitChildren( generator, block, state, node );

	if ( isElseIf( node.else ) ) {
		branches.push(
			...getBranches( generator, block, state, node.else.children[0] )
		);
	} else {
		branches.push({
			condition: null,
			block: node.else ? node.else._block.name : null,
			dynamic: node.else ? node.else._block.dependencies.size > 0 : false
		});

		if ( node.else ) {
			visitChildren( generator, block, state, node.else );
		}
	}

	return branches;
}

function visitChildren ( generator, block, state, node ) {
	const childState = Object.assign( {}, state, {
		parentNode: null
	});

	node.children.forEach( child => {
		visit( generator, node._block, childState, child );
	});
}

export default function visitIfBlock ( generator, block, state, node ) {
	const name = generator.getUniqueName( `if_block` );
	const anchor = generator.getUniqueName( `${name}_anchor` );
	const params = block.params.join( ', ' );

	const vars = { name, anchor, params };

	block.createAnchor( anchor, state.parentNode );

	const branches = getBranches( generator, block, state, node, generator.getUniqueName( `create_if_block` ) );
	const dynamic = branches.some( branch => branch.dynamic );

	if ( node.else ) {
		compound( generator, block, state, node, branches, dynamic, vars );
	} else {
		simple( generator, block, state, node, branches[0], dynamic, vars );
	}

	block.builders.destroy.addLine(
		`if ( ${name} ) ${name}.destroy( ${state.parentNode ? 'false' : 'detach'} );`
	);
}

function simple ( generator, block, state, node, branch, dynamic, { name, anchor, params } ) {
	block.builders.create.addBlock( deindent`
		var ${name} = ${branch.condition} && ${branch.block}( ${params}, ${block.component} );
	` );

	const isToplevel = !state.parentNode;

	if ( isToplevel ) {
		block.builders.mount.addLine( `if ( ${name} ) ${name}.mount( ${block.target}, ${anchor} );` );
	} else {
		block.builders.create.addLine( `if ( ${name} ) ${name}.mount( ${state.parentNode}, ${anchor} );` );
	}

	if ( dynamic ) {
		block.builders.update.addBlock( deindent`
			if ( ${branch.condition} ) {
				if ( ${name} ) {
					${name}.update( changed, ${params} );
				} else {
					${name} = ${branch.block}( ${params}, ${block.component} );
					${name}.mount( ${anchor}.parentNode, ${anchor} );
				}
			} else if ( ${name} ) {
				${name}.destroy( true );
				${name} = null;
			}
		` );
	} else {
		block.builders.update.addBlock( deindent`
			if ( ${branch.condition} ) {
				if ( !${name} ) {
					${name} = ${branch.block}( ${params}, ${block.component} );
					${name}.mount( ${anchor}.parentNode, ${anchor} );
				}
			} else if ( ${name} ) {
				${name}.destroy( true );
				${name} = null;
			}
		` );
	}
}

function compound ( generator, block, state, node, branches, dynamic, { name, anchor, params } ) {
	const getBlock = block.getUniqueName( `get_block` );
	const current_block = block.getUniqueName( `current_block` );

	block.builders.create.addBlock( deindent`
		function ${getBlock} ( ${params} ) {
			${branches.map( ({ condition, block }) => {
				return `${condition ? `if ( ${condition} ) ` : ''}return ${block};`;
			} ).join( '\n' )}
		}

		var ${current_block} = ${getBlock}( ${params} );
		var ${name} = ${current_block} && ${current_block}( ${params}, ${block.component} );
	` );

	const isToplevel = !state.parentNode;

	if ( isToplevel ) {
		block.builders.mount.addLine( `if ( ${name} ) ${name}.mount( ${block.target}, ${anchor} );` );
	} else {
		block.builders.create.addLine( `if ( ${name} ) ${name}.mount( ${state.parentNode}, ${anchor} );` );
	}

	if ( dynamic ) {
		block.builders.update.addBlock( deindent`
			if ( ${current_block} === ( ${current_block} = ${getBlock}( ${params} ) ) && ${name} ) {
				${name}.update( changed, ${params} );
			} else {
				if ( ${name} ) ${name}.destroy( true );
				${name} = ${current_block} && ${current_block}( ${params}, ${block.component} );
				if ( ${name} ) ${name}.mount( ${anchor}.parentNode, ${anchor} );
			}
		` );
	} else {
		block.builders.update.addBlock( deindent`
			if ( ${current_block} !== ( ${current_block} = ${getBlock}( ${params} ) ) ) {
				if ( ${name} ) ${name}.destroy( true );
				${name} = ${current_block} && ${current_block}( ${params}, ${block.component} );
				if ( ${name} ) ${name}.mount( ${anchor}.parentNode, ${anchor} );
			}
		` );
	}
}== test/runtime/samples/each-block-dynamic-else-static
==> test/runtime/samples/each-block-dynamic-else-static/_config.js <==
export default {
	data: {
		animals: [ 'alpaca', 'baboon', 'capybara' ]
	},

	html: `
		<p>alpaca</p>
		<p>baboon</p>
		<p>capybara</p>
	`,

	test ( assert, component, target ) {
		component.set({ animals: [] });
		assert.htmlEqual( target.innerHTML, `
			<p>no animals</p>
		` );

		// trigger an 'update' of the else block, to ensure that
		// non-existent update method is not called
		component.set({ animals: [] });

		component.set({ animals: ['wombat'] });
		assert.htmlEqual( target.innerHTML, `
			<p>wombat</p>
		` );
	}
};

==> test/runtime/samples/each-block-dynamic-else-static/main.html <==
{{#each animals as animal}}
	<p>{{animal}}</p>
{{else}}
	<p>no animals</p>
{{/each}}== test/runtime/samples/each-block-else
==> test/runtime/samples/each-block-else/_config.js <==
export default {
	data: {
		animals: [ 'alpaca', 'baboon', 'capybara' ],
		foo: 'something else'
	},

	html: `
		before
		<p>alpaca</p>
		<p>baboon</p>
		<p>capybara</p>
		after
	`,

	test ( assert, component, target ) {
		component.set({ animals: [] });
		assert.htmlEqual( target.innerHTML, `
			before
			<p>no animals, but rather something else</p>
			after
		` );

		component.set({ foo: 'something other' });
		assert.htmlEqual( target.innerHTML, `
			before
			<p>no animals, but rather something other</p>
			after
		` );

		component.set({ animals: ['wombat'] });
		assert.htmlEqual( target.innerHTML, `
			before
			<p>wombat</p>
			after
		` );
	}
};

==> test/runtime/samples/each-block-else/main.html <==
before
{{#each animals as animal}}
	<p>{{animal}}</p>
{{else}}
	<p>no animals, but rather {{foo}}</p>
{{/each}}
after
872e904 whoops
fce3f34 allow dynamic each-block to have static else-block
67fa013 implement block.alias, so consecutive each-blocks dont get i, i_1, i_2...
0c013cf use correct dependencies for each-block updates
f8f32a1 contextualise is only called once per expression
950f2ce dont update static subtrees, even with a noop
92b49ee more tidying up
906b531 create each-block else child blocks in preprocess step

~~~

**Solver note**

~~~
The static branch has the reported bug, and the dynamic else branch above it never nulls the reference either. Writing tests for both branches, plus the keyed and nested forms, first.


~~~

#### 3. edit

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-dynamic-else-static/_config.js",
 "old": "\t\t\t<p>wombat</p>\n\t\t` );\n\t}",
 "new": "\t\t\t<p>wombat</p>\n\t\t` );\n\n\t\t// the else block was removed, and should not be removed again\n\t\tcomponent.set({ animals: ['dingo'] });\n\t\tassert.htmlEqual( target.innerHTML, `\n\t\t\t<p>dingo</p>\n\t\t` );\n\n\t\t// the else block should be recreated\n\t\tcomponent.set({ animals: [] });\n\t\tassert.htmlEqual( target.innerHTML, `\n\t\t\t<p>no animals</p>\n\t\t` );\n\t}"
}
~~~

**Result 3**

~~~
Edited /testbed/test/runtime/samples/each-block-dynamic-else-static/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 4. edit

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-else/_config.js",
 "old": "\t\t\t<p>wombat</p>\n\t\t\tafter\n\t\t` );\n\t}",
 "new": "\t\t\t<p>wombat</p>\n\t\t\tafter\n\t\t` );\n\n\t\t// the else block was removed, and should not be removed again\n\t\tcomponent.set({ animals: ['dingo'], foo: 'something new' });\n\t\tassert.htmlEqual( target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>dingo</p>\n\t\t\tafter\n\t\t` );\n\n\t\t// the else block should be recreated\n\t\tcomponent.set({ animals: [] });\n\t\tassert.htmlEqual( target.innerHTML, `\n\t\t\tbefore\n\t\t\t<p>no animals, but rather something new</p>\n\t\t\tafter\n\t\t` );\n\t}"
}
~~~

**Result 4**

~~~
Edited /testbed/test/runtime/samples/each-block-else/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 5. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else/main.html",
 "content": "<div>\n\t{{#each animals as animal @id}}\n\t\t<p>{{animal.name}}</p>\n\t{{else}}\n\t\t<p>no animals</p>\n\t{{/each}}\n</div>\n"
}
~~~

**Result 5**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 6. create

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else/_config.js",
 "content": "export default {\n\tdata: {\n\t\tanimals: []\n\t},\n\n\thtml: '<div><p>no animals</p></div>',\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ animals: [ { id: 1, name: 'alpaca' } ] });\n\t\tassert.htmlEqual( target.innerHTML, '<div><p>alpaca</p></div>' );\n\n\t\t// the else block was removed, and should not be removed again\n\t\tcomponent.set({ animals: [ { id: 2, name: 'baboon' } ] });\n\t\tassert.htmlEqual( target.innerHTML, '<div><p>baboon</p></div>' );\n\n\t\t// the else block should be recreated\n\t\tcomponent.set({ animals: [] });\n\t\tassert.htmlEqual( target.innerHTML, '<div><p>no animals</p></div>' );\n\n\t\tcomponent.set({ animals: [ { id: 3, name: 'capybara' } ] });\n\t\tassert.htmlEqual( target.innerHTML, '<div><p>capybara</p></div>' );\n\n\t\tcomponent.teardown();\n\t\tassert.htmlEqual( target.innerHTML, '' );\n\t}\n};\n"
}
~~~

**Result 6**

~~~
Created /testbed/test/runtime/samples/each-block-keyed-else/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 7. bash

~~~
{
 "command": "cd /testbed; cat mocha.opts .gitignore; git diff package.json; grep -rn \"@id\\|@\" test/runtime/samples/each-block-keyed/main.html; head -20 CHANGELOG.md; npm test 2>&1 | tail -80",
 "timeout_s": 300
}
~~~

**Result 7**

~~~
exit code 0, 40.6s
test/test.js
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
diff --git a/package.json b/package.json
index 85a30aa..3894bab 100644
--- a/package.json
+++ b/package.json
@@ -15,7 +15,7 @@
     "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
     "codecov": "codecov",
     "precodecov": "npm run coverage",
-    "lint": "eslint src test/*.js",
+    "lint": "echo noop",
     "build": "npm run build:main && npm run build:shared && npm run build:ssr",
     "build:main": "rollup -c rollup/rollup.config.main.js",
     "build:shared": "rollup -c rollup/rollup.config.shared.js",
1:{{#each todos as todo @id}}
# Svelte changelog

## 1.17.0

* Add `currentTime`, `duration` and `paused` bindings for media elements ([#406](https://github.com/sveltejs/svelte/issues/406))
* Don't treat helpers as dependencies ([#492](https://github.com/sveltejs/svelte/issues/492))
* Allow `<:Window>` event handlers to access component state ([#497](https://github.com/sveltejs/svelte/pull/497))
* Allow two-way binding to properties named 'component' ([#495](https://github.com/sveltejs/svelte/issues/495))
* Group checkbox bindings correctly, to avoid erroneously unchecking siblings ([#498](https://github.com/sveltejs/svelte/issues/498))
* Validate two-way bindings ([#494](https://github.com/sveltejs/svelte/pull/494))
* Allow dynamic each-block to have static else-block ([#501](https://github.com/sveltejs/svelte/pull/501))
* Initialise `<select>` value correctly ([#502](https://github.com/sveltejs/svelte/pull/502))

## 1.16.0

* Better code generation ([#489](https://github.com/sveltejs/svelte/pull/489)), ([#490](https://github.com/sveltejs/svelte/pull/490)), ([#491](https://github.com/sveltejs/svelte/pull/491))
* Prevent binding blowback on initial render ([#488](https://github.com/sveltejs/svelte/pull/488))

## 1.15.1

  7) runtime shared helpers each-block-else:
     TypeError: Cannot read properties of null (reading 'removeChild')
      at detachNode (shared.js:10:18)
      at Object.destroy (test/runtime/samples/each-block-else/main.html:132:28)
      at Object.update (test/runtime/samples/each-block-else/main.html:67:23)
      at Main._set (test/runtime/samples/each-block-else/main.html:164:37)
      at Main.set (shared.js:171:7)
      at Object.test (test/runtime/samples/each-block-else/_config.js:38:13)
      at test/runtime/index.js:149:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  8) runtime shared helpers each-block-keyed-else:
     TypeError: Cannot read properties of null (reading 'removeChild')
      at detachNode (shared.js:10:18)
      at Object.destroy (test/runtime/samples/each-block-keyed-else/main.html:135:28)
      at Object.update (test/runtime/samples/each-block-keyed-else/main.html:76:46)
      at Main._set (test/runtime/samples/each-block-keyed-else/main.html:167:37)
      at Main.set (shared.js:171:7)
      at Object.test (test/runtime/samples/each-block-keyed-else/_config.js:13:13)
      at test/runtime/index.js:149:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  9) runtime shared helpers window-binding-resize:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>1024x768</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:122:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:149:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  10) runtime shared helpers window-event:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>undefinedxundefined</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:122:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:149:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  11) ssr each-block-keyed-else:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div></div>'

should loosely deep-equal

'<div><p>no animals</p></div>'
      + expected - actual

      -<div></div>
      +<div><p>no animals</p></div>

      at Function._assert2.default.htmlEqual (test/helpers.js:122:11)
      at Context.<anonymous> (test/server-side-rendering/index.js:120:13)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
All three `else` cases now fail with the issue's `detachNode` error; the `window-*` failures are unrelated, and SSR ignores `{{else}}` on each blocks. I'm starting the keyed sample with a non-empty list and then fixing both branches.


~~~

#### 8. edit

~~~
{
 "path": "/testbed/test/runtime/samples/each-block-keyed-else/_config.js",
 "old": "\t\tanimals: []\n\t},\n\n\thtml: '<div><p>no animals</p></div>',\n\n\ttest ( assert, component, target ) {\n",
 "new": "\t\tanimals: [ { id: 0, name: 'aardvark' } ]\n\t},\n\n\thtml: '<div><p>aardvark</p></div>',\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ animals: [] });\n\t\tassert.htmlEqual( target.innerHTML, '<div><p>no animals</p></div>' );\n\n"
}
~~~

**Result 8**

~~~
Edited /testbed/test/runtime/samples/each-block-keyed-else/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/EachBlock.js",
 "old": "\t\t\t\t\t${each_block_else}.destroy( true );\n\t\t\t\t}\n\t\t\t` );\n\t\t} else {",
 "new": "\t\t\t\t\t${each_block_else}.destroy( true );\n\t\t\t\t\t${each_block_else} = null;\n\t\t\t\t}\n\t\t\t` );\n\t\t} else {"
}
~~~

**Result 9**

~~~
Edited /testbed/src/generators/dom/visitors/EachBlock.js (1 replacement(s)).
~~~

#### 10. edit

~~~
{
 "path": "/testbed/src/generators/dom/visitors/EachBlock.js",
 "old": "\t\t\t\t\tif ( ${each_block_else} ) ${each_block_else}.destroy( true );\n",
 "new": "\t\t\t\t\tif ( ${each_block_else} ) {\n\t\t\t\t\t\t${each_block_else}.destroy( true );\n\t\t\t\t\t\t${each_block_else} = null;\n\t\t\t\t\t}\n"
}
~~~

**Result 10**

~~~
Edited /testbed/src/generators/dom/visitors/EachBlock.js (1 replacement(s)).
~~~

#### 11. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | grep -A60 \"passing\" | grep -E \"passing|failing|pending|^ +[0-9]+\\)\"; git status --short; git diff src; git stash -q -- src test; npm test 2>&1 | grep -A200 \"passing\" | grep -E \"passing|failing|^ +[0-9]+\\)\"; git stash pop; npm run build 2>&1 | tail -3",
 "timeout_s": 400
}
~~~

**Result 11**

~~~
exit code 0, 83.6s
  614 passing (15s)
  25 pending
  4 failing
  1) runtime inline helpers window-binding-resize:
  2) runtime inline helpers window-event:
  3) runtime shared helpers window-binding-resize:
 M package.json
 M src/generators/dom/visitors/EachBlock.js
 M test/runtime/samples/each-block-dynamic-else-static/_config.js
 M test/runtime/samples/each-block-else/_config.js
?? package-lock.json
?? test/runtime/samples/each-block-keyed-else/
diff --git a/src/generators/dom/visitors/EachBlock.js b/src/generators/dom/visitors/EachBlock.js
index dbb1d2c..5a1a71d 100644
--- a/src/generators/dom/visitors/EachBlock.js
+++ b/src/generators/dom/visitors/EachBlock.js
@@ -66,12 +66,16 @@ export default function visitEachBlock ( generator, block, state, node ) {
                    ${each_block_else}.mount( ${anchor}.parentNode, ${anchor} );
                } else if ( ${each_block_else} ) {
                    ${each_block_else}.destroy( true );
+					${each_block_else} = null;
                }
            ` );
        } else {
            block.builders.update.addBlock( deindent`
                if ( ${each_block_value}.length ) {
-					if ( ${each_block_else} ) ${each_block_else}.destroy( true );
+					if ( ${each_block_else} ) {
+						${each_block_else}.destroy( true );
+						${each_block_else} = null;
+					}
                } else if ( !${each_block_else} ) {
                    ${each_block_else} = ${node.else._block.name}( ${params}, ${block.component} );
                    ${each_block_else}.mount( ${anchor}.parentNode, ${anchor} );
  612 passing (13s)
  6 failing
  1) runtime inline helpers each-block-keyed-else:
  2) runtime inline helpers window-binding-resize:
  3) runtime inline helpers window-event:
  4) runtime shared helpers each-block-keyed-else:
  5) runtime shared helpers window-binding-resize:
  6) runtime shared helpers window-event:
On branch _current
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   package.json
	modified:   src/generators/dom/visitors/EachBlock.js
	modified:   test/runtime/samples/each-block-dynamic-else-static/_config.js
	modified:   test/runtime/samples/each-block-else/_config.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	package-lock.json
	test/runtime/samples/each-block-keyed-else/

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (4402a25d2cf722b0dbac468c028dc06aff34cd9f)
> svelte@1.17.0 build:ssr
> rollup -c rollup/rollup.config.ssr.js


~~~

**Assistant**

~~~
I fixed the issue: a removed `{{else}}` block on an `{{#each}}` now has its reference set to `null`. After the list goes from empty to non-empty, later updates no longer try to remove the same else block again. That second removal threw `Cannot read properties of null (reading 'removeChild')`. The else block is also recreated correctly when the list becomes empty again.

The change is in `src/generators/dom/visitors/EachBlock.js`:
- **Static else blocks:** the generated code now matches the diff in the issue.
- **Dynamic else blocks** (such as `{{else}}<p>{{foo}}</p>`): these had the same bug and crashed the same way, so I fixed them too.

**Tests:** I extended the `each-block-dynamic-else-static` and `each-block-else` samples and added `each-block-keyed-else`, which covers a keyed list inside an element. They failed with the error above before the fix and pass now.

The full run has 614 passing and 4 failing. The failures are `window-binding-resize` and `window-event`, each run twice, and they fail the same way without my change. I also rebuilt the compiler output.

**Separate problem, not fixed:** server-side rendering outputs nothing for an each block's `{{else}}` when the list starts empty. I left it alone because this issue is about the DOM code, but it probably deserves its own issue.
~~~

Session completed.
