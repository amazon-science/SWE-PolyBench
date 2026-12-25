# sveltejs__svelte-477

Local evaluation result: unresolved.

Submitted patch SHA-256: `7f722c7ab0c436e692531d45e183f6008ff5669095057b5a284c0ef59b2b7962`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short | head; cat package.json | head -50; grep -rn "without expected data" --include=* . --exclude-dir=node_modules --exclude-dir=.git | cut -c1-250 | head -60
~~~

**Result 1**

~~~
exit code 0, 0.2s
ec543cf -> v1.14.1
d7320ba Merge pull request #471 from sveltejs/gh-470
a47a679 replace all invalid characters in attribute names when creating variables (fixes #470)
c54bebb -> v1.14.0
faa287f Merge pull request #468 from sveltejs/gh-465
 M package.json
?? package-lock.json
{
  "name": "svelte",
  "version": "1.14.1",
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
./compiler/svelte.js.map:1:{"version":3,"file":null,"sources":["../node_modules/locate-character/dist/locate-character.es.js","../node_modules/acorn/dist/acorn.es.js","../src/parse/read/expression.js","../src/utils/spaces.js","../src/parse/read/scrip
./compiler/svelte.js:13917:				`if ( !( '${prop}' in this._state ) ) throw new Error( "Component was created without expected data property '${prop}'" );`
./src/generators/dom/index.js:221:				`if ( !( '${prop}' in this._state ) ) throw new Error( "Component was created without expected data property '${prop}'" );`
./test/runtime/samples/dev-warning-missing-data/_config.js:5:		assert.equal( err.message, `Component was created without expected data property 'foo'` );
./test/runtime/samples/dev-warning-missing-data-binding/_config.js:5:		assert.equal( err.message, `Component was created without expected data property 'value'` );

~~~

#### 2. bash

~~~
cd /testbed; git log --oneline -S"expected data property" | cat; ls test test/js/samples test/validator/samples; ls test/runtime/samples | grep -i dev; grep -rn "console.warn" src test --include=*.js --include=*.ts | cut -c1-200 | head -40
~~~

**Result 2**

~~~
exit code 0, 0.3s
0e1d4c4 throw error in dev mode for missing bound properties (#249)
d61b192 add development warnings for missing data properties with dev: true (#13)
test:
create
css
formats
helpers.js
js
parser
runtime
server-side-rendering
setup.js
sourcemaps
test.js
validator

test/js/samples:
computed-collapsed-if
event-handlers-custom

test/validator/samples:
export-default-duplicated
export-default-must-be-object
import-root
method-arrow-no-this
method-arrow-this
named-export
oncreate-arrow-no-this
oncreate-arrow-this
ondestroy-arrow-no-this
ondestroy-arrow-this
properties-components-should-be-capitalised
properties-computed-must-be-an-object
properties-computed-must-be-functions
properties-computed-no-destructuring
properties-computed-values-needs-arguments
properties-data-must-be-function
properties-duplicated
properties-methods-getters-setters
properties-unexpected
properties-unexpected-b
svg-child-component-declared-namespace
svg-child-component-undeclared-namespace
dev-warning-bad-observe-arguments
dev-warning-destroy-not-teardown
dev-warning-missing-data
dev-warning-missing-data-binding
dev-warning-readonly-computed
dev-warning-readonly-window-binding
src/index.js:17:				console.warn( `(${warning.loc.line}:${warning.loc.column}) – ${warning.message}` ); // eslint-disable-line no-console
src/index.js:19:				console.warn( warning.message ); // eslint-disable-line no-console
src/shared/methods.js:76:		console.warn( "Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2" );
src/generators/shared/utils/getGlobals.js:25:					console.warn( warning ); // eslint-disable-line no-console
test/runtime/index.js:116:					const warn = console.warn;
test/runtime/index.js:117:					console.warn = warning => {
test/runtime/index.js:128:					console.warn = warn;

~~~

#### 3. bash

~~~
cd /testbed; cat src/generators/dom/index.js test/runtime/index.js; git diff package.json; cd test/runtime/samples; for d in dev-warning-*; do echo "=== $d"; ls -R $d; cat $d/*; done
~~~

**Result 3**

~~~
exit code 0, 0.4s
import deindent from '../../utils/deindent.js';
import CodeBuilder from '../../utils/CodeBuilder.js';
import visit from './visit.js';
import Generator from '../Generator.js';
import Block from './Block.js';
import * as shared from '../../shared/index.js';

class DomGenerator extends Generator {
	constructor ( parsed, source, name, options ) {
		super( parsed, source, name, options );
		this.blocks = [];
		this.uses = new Set();

		this.readonly = new Set();

		// initial values for e.g. window.innerWidth, if there's a <:Window> meta tag
		this.builders = {
			metaBindings: new CodeBuilder()
		};
	}

	addBlock ( block ) {
		this.blocks.push( block );
	}

	helper ( name ) {
		if ( this.options.dev && `${name}Dev` in shared ) {
			name = `${name}Dev`;
		}

		this.uses.add( name );

		return this.alias( name );
	}
}

export default function dom ( parsed, source, options ) {
	const format = options.format || 'es';
	const name = options.name || 'SvelteComponent';

	const generator = new DomGenerator( parsed, source, name, options );

	const { computations, hasJs, templateProperties, namespace } = generator.parseJs();

	const getUniqueName = generator.getUniqueNameMaker( [ 'root' ] );
	const component = getUniqueName( 'component' );

	const mainBlock = new Block({
		generator,
		name: generator.alias( 'create_main_fragment' ),
		key: null,

		component,

		contexts: new Map(),
		indexes: new Map(),

		params: [ 'root' ],
		indexNames: new Map(),
		listNames: new Map(),

		getUniqueName
	});

	const state = {
		namespace,
		parentNode: null,
		isTopLevel: true
	};

	parsed.html.children.forEach( node => {
		visit( generator, mainBlock, state, node );
	});

	generator.addBlock( mainBlock );

	const builders = {
		main: new CodeBuilder(),
		init: new CodeBuilder(),
		_set: new CodeBuilder()
	};

	if ( options.dev ) {
		builders._set.addBlock ( deindent`
			if ( typeof newState !== 'object' ) {
				throw new Error( 'Component .set was called without an object of data key-values to update.' );
			}
		`);
	}

	builders._set.addLine( 'var oldState = this._state;' );
	builders._set.addLine( `this._state = ${generator.helper( 'assign' )}( {}, oldState, newState );` );

	if ( computations.length ) {
		const builder = new CodeBuilder();
		const differs = generator.helper( 'differs' );

		computations.forEach( ({ key, deps }) => {
			if ( generator.readonly.has( key ) ) {
				// <:Window> bindings
				throw new Error( `Cannot have a computed value '${key}' that clashes with a read-only property` );
			}

			generator.readonly.add( key );

			const condition = `isInitial || ${deps.map( dep => `( '${dep}' in newState && ${differs}( state.${dep}, oldState.${dep} ) )` ).join( ' || ' )}`;
			const statement = `state.${key} = newState.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `state.${dep}` ).join( ', ' )} );`;

			builder.addConditionalLine( condition, statement );
		});

		builders.main.addBlock( deindent`
			function ${generator.alias( 'recompute' )} ( state, newState, oldState, isInitial ) {
				${builder}
			}
		` );
	}

	if ( options.dev ) {
		Array.from( generator.readonly ).forEach( prop => {
			builders._set.addLine( `if ( '${prop}' in newState && !this._updatingReadonlyProperty ) throw new Error( "Cannot set read-only property '${prop}'" );` );
		});
	}

	if ( computations.length ) {
		builders._set.addLine( `${generator.alias( 'recompute' )}( this._state, newState, oldState, false )` );
	}

	// TODO is the `if` necessary?
	builders._set.addBlock( deindent`
		${generator.helper( 'dispatchObservers' )}( this, this._observers.pre, newState, oldState );
		if ( this._fragment ) this._fragment.update( newState, this._state );
		${generator.helper( 'dispatchObservers' )}( this, this._observers.post, newState, oldState );
	` );

	if ( hasJs ) {
		builders.main.addBlock( `[✂${parsed.js.content.start}-${parsed.js.content.end}✂]` );
	}

	if ( generator.css && options.css !== false ) {
		builders.main.addBlock( deindent`
			var ${generator.alias( 'added_css' )} = false;
			function ${generator.alias( 'add_css' )} () {
				var style = ${generator.helper( 'createElement' )}( 'style' );
				style.textContent = ${JSON.stringify( generator.css )};
				${generator.helper( 'appendNode' )}( style, document.head );

				${generator.alias( 'added_css' )} = true;
			}
		` );
	}

	let i = generator.blocks.length;
	while ( i-- ) builders.main.addBlock( generator.blocks[i].render() );

	builders.init.addLine( `this._torndown = false;` );

	if ( parsed.css && options.css !== false ) {
		builders.init.addLine( `if ( !${generator.alias( 'added_css' )} ) ${generator.alias( 'add_css' )}();` );
	}

	if ( generator.hasComponents ) {
		builders.init.addLine( `this._renderHooks = [];` );
	}

	if ( generator.hasComplexBindings ) {
		builders.init.addBlock( deindent`
			this._bindings = [];
			this._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );
			if ( options.target ) this._fragment.mount( options.target, null );
			while ( this._bindings.length ) this._bindings.pop()();
		` );

		builders._set.addLine( `while ( this._bindings.length ) this._bindings.pop()();` );
	} else {
		builders.init.addBlock( deindent`
			this._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );
			if ( options.target ) this._fragment.mount( options.target, null );
		` );
	}

	if ( generator.hasComponents ) {
		const statement = `this._flush();`;

		builders.init.addBlock( statement );
		builders._set.addBlock( statement );
	}

	if ( templateProperties.oncreate ) {
		builders.init.addBlock( deindent`
			if ( options._root ) {
				options._root._renderHooks.push({ fn: ${generator.alias( 'template' )}.oncreate, context: this });
			} else {
				${generator.alias( 'template' )}.oncreate.call( this );
			}
		` );
	}

	const constructorBlock = new CodeBuilder();

	constructorBlock.addLine( `options = options || {};` );
	if ( generator.usesRefs ) constructorBlock.addLine( `this
...[1176 characters omitted]...
Object.create( null );

		this._root = options._root;
		this._yield = options._yield;

		${builders.init}
	` );

	builders.main.addBlock( deindent`
		function ${name} ( options ) {
			${constructorBlock}
		}
	` );

	const sharedPath = options.shared === true ? 'svelte/shared.js' : options.shared;

	const prototypeBase = `${name}.prototype` + ( templateProperties.methods ? `, ${generator.alias( 'template' )}.methods` : '' );
	const proto = sharedPath ? `${generator.helper( 'proto' )} ` : deindent`
		{
			${
				[ 'get', 'fire', 'observe', 'on', 'set', '_flush' ]
					.map( n => `${n}: ${generator.helper( n )}` )
					.join( ',\n' )
			}
		}`;

	builders.main.addBlock( `${generator.helper( 'assign' )}( ${prototypeBase}, ${proto});` );

	// TODO deprecate component.teardown()
	builders.main.addBlock( deindent`
		${name}.prototype._set = function _set ( newState ) {
			${builders._set}
		};

		${name}.prototype.teardown = ${name}.prototype.destroy = function destroy ( detach ) {
			this.fire( 'destroy' );${templateProperties.ondestroy ? `\n${generator.alias( 'template' )}.ondestroy.call( this );` : ``}

			this._fragment.destroy( detach !== false );
			this._fragment = null;

			this._state = {};
			this._torndown = true;
		};
	` );

	if ( sharedPath ) {
		if ( format !== 'es' ) {
			throw new Error( `Components with shared helpers must be compiled to ES2015 modules (format: 'es')` );
		}

		const names = Array.from( generator.uses ).sort().map( name => {
			return name !== generator.alias( name ) ? `${name} as ${generator.alias( name )}` : name;
		});

		builders.main.addLineAtStart(
			`import { ${names.join( ', ' )} } from ${JSON.stringify( sharedPath )};`
		);
	} else {
		generator.uses.forEach( key => {
			const fn = shared[ key ]; // eslint-disable-line import/namespace
			builders.main.addBlock( fn.toString().replace( /^function [^(]*/, 'function ' + generator.alias( key ) ) );
		});
	}

	return generator.generate( builders.main.toString(), options, { name, format } );
}
import spaces from '../../src/utils/spaces.js';
import assert from 'assert';
import * as path from 'path';
import * as fs from 'fs';
import * as acorn from 'acorn';
import * as babel from 'babel-core';

import { addLineNumbers, loadConfig, loadSvelte, env, setupHtmlEqual } from '../helpers.js';

let svelte;

let showCompiledCode = false;
let compileOptions = null;

function getName ( filename ) {
	const base = path.basename( filename ).replace( '.html', '' );
	return base[0].toUpperCase() + base.slice( 1 );
}

const nodeVersionMatch = /^v(\d)/.exec( process.version );
const legacy = +nodeVersionMatch[1] < 6;
const babelrc = require( '../../package.json' ).babel;

require.extensions[ '.html' ] = function ( module, filename ) {
	const options = Object.assign({ filename, name: getName( filename ) }, compileOptions );
	let { code } = svelte.compile( fs.readFileSync( filename, 'utf-8' ), options );

	if ( showCompiledCode ) console.log( addLineNumbers( code ) ); // eslint-disable-line no-console

	if ( legacy ) code = babel.transform( code, babelrc ).code;

	return module._compile( code, filename );
};

const Object_assign = Object.assign;

describe( 'runtime', () => {
	before( () => {
		svelte = loadSvelte( true );
		return setupHtmlEqual();
	});

	function runTest ( dir, shared ) {
		if ( dir[0] === '.' ) return;

		const config = loadConfig( `./runtime/samples/${dir}/_config.js` );

		if ( config.solo && process.env.CI ) {
			throw new Error( 'Forgot to remove `solo: true` from test' );
		}

		( config.skip ? it.skip : config.solo ? it.only : it )( dir, () => {
			let compiled;

			showCompiledCode = config.show;
			compileOptions = config.compileOptions || {};
			compileOptions.shared = shared;
			compileOptions.dev = config.dev;

			try {
				const source = fs.readFileSync( `test/runtime/samples/${dir}/main.html`, 'utf-8' );
				compiled = svelte.compile( source, compileOptions );
			} catch ( err ) {
				if ( config.compileError ) {
					config.compileError( err );
					return;
				} else {
					throw err;
				}
			}

			const { code } = compiled;

			// check that no ES2015+ syntax slipped in
			if ( !config.allowES2015 ) {
				try {
					const startIndex = code.indexOf( 'function create_main_fragment' ); // may change!
					if ( startIndex === -1 ) throw new Error( 'missing create_main_fragment' );
					const es5 = spaces( startIndex ) + code.slice( startIndex ).replace( /export default .+/, '' );
					acorn.parse( es5, { ecmaVersion: 5 });
				} catch ( err ) {
					if ( !config.show ) console.log( addLineNumbers( code ) ); // eslint-disable-line no-console
					throw err;
				}
			}

			Object.keys( require.cache ).filter( x => x.endsWith( '.html' ) ).forEach( file => {
				delete require.cache[ file ];
			});

			let SvelteComponent;

			try {
				SvelteComponent = require( `./samples/${dir}/main.html` ).default;
			} catch ( err ) {
				if ( !config.show ) console.log( addLineNumbers( code ) ); // eslint-disable-line no-console
				throw err;
			}

			let unintendedError = null;

			return env()
				.then( window => {
					Object.assign = () => {
						throw new Error( 'cannot use Object.assign in generated code, as it is not supported everywhere' );
					};

					global.window = window;

					// Put the constructor on window for testing
					window.SvelteComponent = SvelteComponent;

					const target = window.document.querySelector( 'main' );

					const warnings = [];
					const warn = console.warn;
					console.warn = warning => {
						warnings.push( warning );
					};

					const component = new SvelteComponent({
						target,
						data: config.data
					});

					Object.assign = Object_assign;

					console.warn = warn;

					if ( config.error ) {
						unintendedError = true;
						throw new Error( 'Expected a runtime error' );
					}

					if ( config.warnings ) {
						assert.deepEqual( warnings, config.warnings );
					} else if ( warnings.length ) {
						unintendedError = true;
						throw new Error( 'Received unexpected warnings' );
					}

					if ( config.html ) {
						assert.htmlEqual( target.innerHTML, config.html );
					}

					Object.assign = Object_assign;

					if ( config.test ) {
						config.test( assert, component, target, window );
					} else {
						component.destroy();
						assert.equal( target.innerHTML, '' );
					}
				})
				.catch( err => {
					Object.assign = Object_assign;

					if ( config.error && !unintendedError ) {
						config.error( assert, err );
					}

					else {
						if ( !config.show ) console.log( addLineNumbers( code ) ); // eslint-disable-line no-console
						throw err;
					}
				});
		});
	}

	describe( 'inline helpers', () => {
		fs.readdirSync( 'test/runtime/samples' ).forEach( dir => {
			runTest( dir, null );
		});
	});

	describe( 'shared helpers', () => {
		fs.readdirSync( 'test/runtime/samples' ).forEach( dir => {
			runTest( dir, path.resolve( 'shared.js' ) );
		});
	});

	it( 'fails if options.target is missing in dev mode', () => {
		const { code } = svelte.compile( `<div></div>`, {
			format: 'iife',
			name: 'SvelteComponent',
			dev: true
		});

		const SvelteComponent = eval( `(function () { ${code}; return SvelteComponent; }())` );

		assert.throws( () => {
			new SvelteComponent();
		}, /'target' is a required option/ );
	});
});
diff --git a/package.json b/package.json
index 366cd18..4f03733 100644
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
=== dev-warning-bad-observe-arguments
dev-warning-bad-observe-arguments:
_config.js
main.html
export default {
	dev: true,

	error ( assert, err ) {
		assert.equal( err.message, `The first argument to component.observe(...) must be the name of a top-level property, i.e. 'nested' rather than 'nested.data'` );
	}
};<script>
	export default {
		oncreate () {
			this.observe( 'nested.data', data => {
				console.log( 'nope' );
			});
		}
	};
</script>=== dev-warning-destroy-not-teardown
dev-warning-destroy-not-teardown:
_config.js
main.html
export default {
	dev: true,

	warnings: [
		`Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2`
	]
};<script>
	export default {
		oncreate () {
			this.on( 'teardown', () => {
				this.destroyed = true;
			});
		}
	};
</script>=== dev-warning-missing-data
dev-warning-missing-data:
_config.js
main.html
export default {
	dev: true,

	error ( assert, err ) {
		assert.equal( err.message, `Component was created without expected data property 'foo'` );
	}
};<p>{{foo}}</p>=== dev-warning-missing-data-binding
dev-warning-missing-data-binding:
_config.js
main.html
export default {
	dev: true,

	error ( assert, err ) {
		assert.equal( err.message, `Component was created without expected data property 'value'` );
	}
};<input bind:value>=== dev-warning-readonly-computed
dev-warning-readonly-computed:
_config.js
main.html
export default {
	dev: true,

	test ( assert, component ) {
		try {
			component.set({ foo: 1 });
			throw new Error( 'Expected an error' );
		} catch ( err ) {
			assert.equal( err.message, `Cannot set read-only property 'foo'` );
		}
	}
};<script>
	export default {
		computed: {
			foo: a => a + 1
		}
	};
</script>=== dev-warning-readonly-window-binding
dev-warning-readonly-window-binding:
_config.js
main.html
export default {
	dev: true,

	test ( assert, component ) {
		try {
			component.set({ width: 99 });
			throw new Error( 'Expected an error' );
		} catch ( err ) {
			assert.equal( err.message, `Cannot set read-only property 'width'` );
		}
	}
};<:Window bind:innerWidth='width'/>
~~~

#### 4. bash

~~~
cd /testbed; grep -rln "dev: true" test | cat; grep -rn "expectedProperties" src; cat src/shared/methods.js; cat test/js/index.js; git show 0e1d4c4 d61b192 --stat | cat; head -30 CHANGELOG.md; git log --oneline -5 -- CHANGELOG.md; git check-ignore compiler shared.js ssr; grep -rn "throw new Error" src --include=*.js | cut -c1-220; grep -n "dev" README.md src/server-side-rendering/*.js src/generators/server-side-rendering/index.js
~~~

**Result 4**

~~~
exit code 0, 0.3s
test/runtime/samples/dev-warning-missing-data/_config.js
test/runtime/samples/dev-warning-destroy-not-teardown/_config.js
test/runtime/samples/dev-warning-bad-observe-arguments/_config.js
test/runtime/samples/dev-warning-missing-data-binding/_config.js
test/runtime/samples/dev-warning-readonly-window-binding/_config.js
test/runtime/samples/dev-warning-readonly-computed/_config.js
test/runtime/index.js
src/generators/Generator.js:33:		this.expectedProperties = new Set();
src/generators/Generator.js:151:			this.expectedProperties.add( name );
src/generators/dom/index.js:219:		generator.expectedProperties.forEach( prop => {
export function get ( key ) {
	return key ? this._state[ key ] : this._state;
}

export function fire ( eventName, data ) {
	var handlers = eventName in this._handlers && this._handlers[ eventName ].slice();
	if ( !handlers ) return;

	for ( var i = 0; i < handlers.length; i += 1 ) {
		handlers[i].call( this, data );
	}
}

export function observe ( key, callback, options ) {
	var group = ( options && options.defer ) ? this._observers.post : this._observers.pre;

	( group[ key ] || ( group[ key ] = [] ) ).push( callback );

	if ( !options || options.init !== false ) {
		callback.__calling = true;
		callback.call( this, this._state[ key ] );
		callback.__calling = false;
	}

	return {
		cancel: function () {
			var index = group[ key ].indexOf( callback );
			if ( ~index ) group[ key ].splice( index, 1 );
		}
	};
}

export function observeDev ( key, callback, options ) {
	var c = ( key = '' + key ).search( /[^\w]/ );
	if ( c > -1 ) {
		var message = "The first argument to component.observe(...) must be the name of a top-level property";
		if ( c > 0 ) message += ", i.e. '" + key.slice( 0, c ) + "' rather than '" + key + "'";

		throw new Error( message );
	}

	var group = ( options && options.defer ) ? this._observers.pre : this._observers.post;

	( group[ key ] || ( group[ key ] = [] ) ).push( callback );

	if ( !options || options.init !== false ) {
		callback.__calling = true;
		callback.call( this, this._state[ key ] );
		callback.__calling = false;
	}

	return {
		cancel: function () {
			var index = group[ key ].indexOf( callback );
			if ( ~index ) group[ key ].splice( index, 1 );
		}
	};
}

export function on ( eventName, handler ) {
	if ( eventName === 'teardown' ) return this.on( 'destroy', handler );

	var handlers = this._handlers[ eventName ] || ( this._handlers[ eventName ] = [] );
	handlers.push( handler );

	return {
		cancel: function () {
			var index = handlers.indexOf( handler );
			if ( ~index ) handlers.splice( index, 1 );
		}
	};
}

export function onDev ( eventName, handler ) {
	if ( eventName === 'teardown' ) {
		console.warn( "Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2" );
		return this.on( 'destroy', handler );
	}

	var handlers = this._handlers[ eventName ] || ( this._handlers[ eventName ] = [] );
	handlers.push( handler );

	return {
		cancel: function () {
			var index = handlers.indexOf( handler );
			if ( ~index ) handlers.splice( index, 1 );
		}
	};
}

export function set ( newState ) {
	this._set( newState );
	( this._root || this )._flush();
}

export function _flush () {
	if ( !this._renderHooks ) return;

	while ( this._renderHooks.length ) {
		var hook = this._renderHooks.pop();
		hook.fn.call( hook.context );
	}
}

export var proto = {
	get: get,
	fire: fire,
	observe: observe,
	on: on,
	set: set,
	_flush: _flush
};

export var protoDev = {
	get: get,
	fire: fire,
	observe: observeDev,
	on: onDev,
	set: set,
	_flush: _flush
};import assert from 'assert';
import * as fs from 'fs';
import * as path from 'path';
import { svelte } from '../helpers.js';

describe( 'js', () => {
	fs.readdirSync( 'test/js/samples' ).forEach( dir => {
		if ( dir[0] === '.' ) return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test( dir );

		if ( solo && process.env.CI ) {
			throw new Error( 'Forgot to remove `solo: true` from test' );
		}

		( solo ? it.only : it )( dir, () => {
			dir = path.resolve( 'test/js/samples', dir );
			const input = fs.readFileSync( `${dir}/input.html`, 'utf-8' ).replace( /\s+$/, '' );

			const actual = svelte.compile( input, {
				shared: true
			}).code;

			fs.writeFileSync( `${dir}/_actual.js`, actual );
			const expected = fs.readFileSync( `${dir}/expected.js`, 'utf-8' );

			assert.equal(
				actual.trim().replace( /^\s+$/gm, '' ),
				expected.trim().replace( /^\s+$/gm, '' )
			);
		});
	});
});
commit 0e1d4c4bc71b90e5741026a60b980e040ae81429
Author: [author removed]
Date:   Wed Mar 1 17:45:41 2017 -0500

    throw error in dev mode for missing bound properties (#249)

 src/generators/dom/index.js                        |  2 +-
 .../dom/visitors/attributes/binding/index.js       | 22 ++++++++++++++--------
 .../dev-warning-missing-data-binding/_config.js    |  7 +++++++
 .../dev-warning-missing-data-binding/main.html     |  1 +
 4 files changed, 23 insertions(+), 9 deletions(-)

commit d61b1927b2f1180fb940c8f944e7a1c72c37b02f
Author: [author removed]
Date:   Wed Mar 1 17:25:19 2017 -0500

    add development warnings for missing data properties with dev: true (#13)

 src/generators/Generator.js                        |  8 ++++++++
 src/generators/dom/index.js                        | 23 ++++++++++++++++++++--
 test/generate.js                                   | 18 +++++++++++++++--
 test/generator/dev-warning-missing-data/_config.js |  7 +++++++
 test/generator/dev-warning-missing-data/main.html  |  1 +
 5 files changed, 53 insertions(+), 4 deletions(-)
# Svelte changelog

## 1.14.1

* Replace bad characters when creating variable names based on attributes ([#470](https://github.com/sveltejs/svelte/issues/470))

## 1.14.0

* Better guard against naming conflicts ([#465](https://github.com/sveltejs/svelte/issues/465))
* Better error if getters and setters are used with `methods` ([#425](https://github.com/sveltejs/svelte/issues/425))
* Don't create whitespace nodes inside elements that can't use them ([#189](https://github.com/sveltejs/svelte/issues/189))
* Collapse consecutive `if` statements with the same condition ([#450](https://github.com/sveltejs/svelte/issues/450))
* Window `scroll` bindings are bidirectional ([#404](https://github.com/sveltejs/svelte/issues/404))
* Add `bind:online` to window ([#404](https://github.com/sveltejs/svelte/issues/404))
* In dev mode, throw if read-only properties are set ([#404](https://github.com/sveltejs/svelte/issues/404))
* Prevent conflicts with component name ([#464](https://github.com/sveltejs/svelte/pull/464))
* Ensure event handler names are deconflicted ([#466https://github.com/sveltejs/svelte/issues/466

## 1.13.7

* Fix observers — `defer: true` now triggers callback after DOM is updated ([#441](https://github.com/sveltejs/svelte/issues/441))
* Handle empty `computed` property ([#452](https://github.com/sveltejs/svelte/issues/452))
* Correctly bind one-way `<select>` value attributes with objects ([#423](https://github.com/sveltejs/svelte/issues/423))
* Hoist event handlers inside each blocks, where possible ([#456](https://github.com/sveltejs/svelte/pull/456))
* Don't bind event handler callbacks ([#433](https://github.com/sveltejs/svelte/issues/433))
* Internal refactoring and neater code generation ([#453](https://github.com/sveltejs/svelte/pull/453))

## 1.13.6

* Use `assign` helper instead of `Object.assign` for better performance and legacy compatibility ([#431](https://github.com/sveltejs/svelte/issues/431))
ec543cf -> v1.14.1
c54bebb -> v1.14.0
2e946e0 -> v1.13.7
d105b6b -> v1.13.6
5c7bc41 -> v1.13.5
compiler
shared.js
ssr
src/utils/removeNode.js:14:	if ( !key || !offset ) throw new Error( `not implemented: ${parent.type}` );
src/utils/removeNode.js:18:	if ( i === -1 ) throw new Error( 'node not in list' );
src/shared/methods.js:39:		throw new Error( message );
src/generators/dom/index.js:86:				throw new Error( 'Component .set was called without an object of data key-values to update.' );
src/generators/dom/index.js:101:				throw new Error( `Cannot have a computed value '${key}' that clashes with a read-only property` );
src/generators/dom/index.js:121:			builders._set.addLine( `if ( '${prop}' in newState && !this._updatingReadonlyProperty ) throw new Error( "Cannot set read-only property '${prop}'" );` );
src/generators/dom/index.js:221:				`if ( !( '${prop}' in this._state ) ) throw new Error( "Component was created without expected data property '${prop}'" );`
src/generators/dom/index.js:226:			`if ( !options.target && !options._root ) throw new Error( "'target' is a required option" );`
src/generators/dom/index.js:287:			throw new Error( `Components with shared helpers must be compiled to ES2015 modules (format: 'es')` );
src/generators/dom/visitors/Component/Binding.js:9:	if ( dependencies.length > 1 ) throw new Error( 'An unexpected situation arose. Please raise an issue at https://github.com/sveltejs/svelte/issues — thanks!' );
src/generators/dom/visitors/Element/meta/Window.js:55:				throw new Error( `Bindings on <:Window/> must be to top-level properties, e.g. '${parts.pop()}' rather than '${keypath}'` );
src/generators/dom/visitors/Element/meta/Window.js:71:				throw new Error( `Cannot bind to ${attribute.name} on <:Window>` );
src/generators/dom/visitors/Element/Binding.js:10:	if ( dependencies.length > 1 ) throw new Error( 'An unexpected situation arose. Please raise an issue at https://github.com/sveltejs/svelte/issues — thanks!' );
src/generators/dom/visitors/Element/getStaticAttributeValue.js:7:		throw new Error( `'${name} must be a static attribute` );
src/generators/shared/utils/getIntro.js:12:	throw new Error( `Not implemented: ${format}` );
src/generators/shared/utils/getIntro.js:39:		throw new Error( `Missing required 'name' option for IIFE export` );
src/generators/shared/utils/getIntro.js:47:		throw new Error( `Missing required 'name' option for UMD export` );
src/generators/shared/utils/walkHtml.js:4:		if ( !visitor ) throw new Error( `Not implemented: ${node.type}` );
src/generators/shared/utils/getOutro.js:30:	throw new Error( `Not implemented: ${format}` );
README.md:81:| `dev` | `true`, `false` | Whether to enable run-time checks in the compiled component. These are helpful during development, but slow your component down. | `false` |

~~~

#### 5. bash

~~~
cd /testbed; sed -n 200,250p src/generators/dom/index.js; sed -n 85,215p src/generators/Generator.js; cat src/generators/dom/visitors/Element/Binding.js; cat .eslintrc* | head -40; cat mocha.opts; grep -rn "missing\|undefined" -il test/runtime/samples | head -30
~~~

**Result 5**

~~~
exit code 0, 0.2s

	constructorBlock.addLine( `options = options || {};` );
	if ( generator.usesRefs ) constructorBlock.addLine( `this.refs = {};` );

	constructorBlock.addLine(
		`this._state = ${templateProperties.data ? `${generator.helper( 'assign' )}( ${generator.alias( 'template' )}.data(), options.data )` : `options.data || {}`};`
	);

	if ( !generator.builders.metaBindings.isEmpty() ) {
		constructorBlock.addBlock( generator.builders.metaBindings );
	}

	if ( computations.length ) {
		constructorBlock.addLine(
			`${generator.alias( 'recompute' )}( this._state, this._state, {}, true );`
		);
	}

	if ( options.dev ) {
		generator.expectedProperties.forEach( prop => {
			constructorBlock.addLine(
				`if ( !( '${prop}' in this._state ) ) throw new Error( "Component was created without expected data property '${prop}'" );`
			);
		});

		constructorBlock.addBlock(
			`if ( !options.target && !options._root ) throw new Error( "'target' is a required option" );`
		);
	}

	if ( generator.bindingGroups.length ) {
		constructorBlock.addLine( `this._bindingGroups = [ ${Array( generator.bindingGroups.length ).fill( '[]' ).join( ', ' )} ];` );
	}

	constructorBlock.addBlock( deindent`
		this._observers = {
			pre: Object.create( null ),
			post: Object.create( null )
		};

		this._handlers = Object.create( null );

		this._root = options._root;
		this._yield = options._yield;

		${builders.init}
	` );

	builders.main.addBlock( deindent`
		function ${name} ( options ) {
			${constructorBlock}
					return;
				}

				if ( node.type === 'ThisExpression' ) {
					if ( lexicalDepth === 0 && context ) code.overwrite( node.start, node.end, context, true );
				}

				else if ( isReference( node, parent ) ) {
					const { name } = flattenReference( node );
					if ( scope.has( name ) ) return;

					if ( parent && parent.type === 'CallExpression' && node === parent.callee && helpers.has( name ) ) {
						code.prependRight( node.start, `${self.alias( 'template' )}.helpers.` );
					}

					else if ( name === 'event' && isEventHandler ) {
						// noop
					}

					else if ( contexts.has( name ) ) {
						const contextName = contexts.get( name );
						if ( contextName !== name ) {
							// this is true for 'reserved' names like `root` and `component`
							code.overwrite( node.start, node.start + name.length, contextName, true );
						}

						dependencies.push( ...contextDependencies.get( name ) );
						if ( !~usedContexts.indexOf( name ) ) usedContexts.push( name );
					}

					else if ( indexes.has( name ) ) {
						const context = indexes.get( name );
						if ( !~usedContexts.indexOf( context ) ) usedContexts.push( context );
					}

					else {
						// handle shorthand properties
						if ( parent && parent.type === 'Property' && parent.shorthand ) {
							if ( key === 'key' ) {
								code.appendLeft( node.start, `${name}: ` );
								return;
							}
						}

						if ( globalWhitelist.has( name ) ) {
							code.prependRight( node.start, `( '${name}' in root ? root.` );
							code.appendLeft( node.object ? node.object.end : node.end, ` : ${name} )` );
						} else {
							code.prependRight( node.start, `root.` );
						}

						dependencies.push( name );
						if ( !~usedContexts.indexOf( 'root' ) ) usedContexts.push( 'root' );
					}

					this.skip();
				}
			},

			leave ( node ) {
				if ( /^Function/.test( node.type ) ) lexicalDepth -= 1;
				if ( node._scope ) scope = scope.parent;
			}
		});

		dependencies.forEach( name => {
			this.expectedProperties.add( name );
		});

		return {
			dependencies,
			contexts: usedContexts,
			snippet: `[✂${expression.start}-${expression.end}✂]`,
			string: this.code.slice( expression.start, expression.end )
		};
	}

	generate ( result, options, { name, format } ) {
		if ( this.imports.length ) {
			const statements = [];

			this.imports.forEach( ( declaration, i ) => {
				if ( format === 'es' ) {
					statements.push( this.source.slice( declaration.start, declaration.end ) );
					return;
				}

				const defaultImport = declaration.specifiers.find( x => x.type === 'ImportDefaultSpecifier' || x.type === 'ImportSpecifier' && x.imported.name === 'default' );
				const namespaceImport = declaration.specifiers.find( x => x.type === 'ImportNamespaceSpecifier' );
				const namedImports = declaration.specifiers.filter( x => x.type === 'ImportSpecifier' && x.imported.name !== 'default' );

				const name = ( defaultImport || namespaceImport ) ? ( defaultImport || namespaceImport ).local.name : `__import${i}`;
				declaration.name = name; // hacky but makes life a bit easier later

				namedImports.forEach( specifier => {
					statements.push( `var ${specifier.local.name} = ${name}.${specifier.imported.name}` );
				});

				if ( defaultImport ) {
					statements.push( `${name} = ( ${name} && ${name}.__esModule ) ? ${name}['default'] : ${name};` );
				}
			});

			result = `${statements.join( '\n' )}\n\n${result}`;
		}

		const pattern = /\[✂(\d+)-(\d+)$/;

		const parts = result.split( '✂]' );
		const finalChunk = parts.pop();

		const compiled = new Bundle({ separator: '' });

		function addString ( str ) {
			compiled.addSource({
				content: new MagicString( str )
			});
		}

		const intro = getIntro( format, options, this.imports );
		if ( intro ) addString( intro );

		const { filename } = options;

		// special case — the source file doesn't actually get used anywhere. we need
		// to add an empty file to populate map.sources and map.sourcesContent
		if ( !parts.length ) {
			compiled.addSource({
				filename,
				content: new MagicString( this.source ).remove( 0, this.source.length )
			});
import deindent from '../../../../utils/deindent.js';
import flattenReference from '../../../../utils/flattenReference.js';
import getSetter from '../shared/binding/getSetter.js';
import getStaticAttributeValue from './getStaticAttributeValue.js';

export default function visitBinding ( generator, block, state, node, attribute ) {
	const { name, keypath } = flattenReference( attribute.value );
	const { snippet, contexts, dependencies } = generator.contextualise( block, attribute.value );

	if ( dependencies.length > 1 ) throw new Error( 'An unexpected situation arose. Please raise an issue at https://github.com/sveltejs/svelte/issues — thanks!' );

	contexts.forEach( context => {
		if ( !~state.allUsedContexts.indexOf( context ) ) state.allUsedContexts.push( context );
	});

	const handler = block.getUniqueName( `${state.parentNode}_change_handler` );

	const isMultipleSelect = node.name === 'select' && node.attributes.find( attr => attr.name.toLowerCase() === 'multiple' ); // TODO use getStaticAttributeValue
	const type = getStaticAttributeValue( node, 'type' );
	const bindingGroup = attribute.name === 'group' ? getBindingGroup( generator, keypath ) : null;
	const value = getBindingValue( generator, block, state, node, attribute, isMultipleSelect, bindingGroup, type );
	const eventName = getBindingEventName( node );

	let setter = getSetter({ block, name, keypath, context: '_svelte', attribute, dependencies, value });
	let updateElement;

	// <select> special case
	if ( node.name === 'select' ) {
		if ( !isMultipleSelect ) {
			setter = `var selectedOption = ${state.parentNode}.selectedOptions[0] || ${state.parentNode}.options[0];\n${setter}`;
		}

		const value = block.getUniqueName( 'value' );
		const i = block.getUniqueName( 'i' );
		const option = block.getUniqueName( 'option' );

		const ifStatement = isMultipleSelect ?
			deindent`
				${option}.selected = ~${value}.indexOf( ${option}.__value );` :
			deindent`
				if ( ${option}.__value === ${value} ) {
					${option}.selected = true;
					break;
				}`;

		updateElement = deindent`
			var ${value} = ${snippet};
			for ( var ${i} = 0; ${i} < ${state.parentNode}.options.length; ${i} += 1 ) {
				var ${option} = ${state.parentNode}.options[${i}];

				${ifStatement}
			}
		`;
	}

	// <input type='checkbox|radio' bind:group='selected'> special case
	else if ( attribute.name === 'group' ) {
		if ( type === 'radio' ) {
			setter = deindent`
				if ( !${state.parentNode}.checked ) return;
				${setter}
			`;
		}

		const condition = type === 'checkbox' ?
			`~${snippet}.indexOf( ${state.parentNode}.__value )` :
			`${state.parentNode}.__value === ${snippet}`;

		block.builders.create.addLine(
			`${block.component}._bindingGroups[${bindingGroup}].push( ${state.parentNode} );`
		);

		block.builders.destroy.addBlock(
			`${block.component}._bindingGroups[${bindingGroup}].splice( ${block.component}._bindingGroups[${bindingGroup}].indexOf( ${state.parentNode} ), 1 );`
		);

		updateElement = `${state.parentNode}.checked = ${condition};`;
	}

	// everything else
	else {
		updateElement = `${state.parentNode}.${attribute.name} = ${snippet};`;
	}

	const updating = block.getUniqueName( `${state.parentNode}_updating` );

	block.builders.create.addBlock( deindent`
		var ${updating} = false;

		function ${handler} () {
			${updating} = true;
			${setter}
			${updating} = false;
		}

		${generator.helper( 'addEventListener' )}( ${state.parentNode}, '${eventName}', ${handler} );
	` );

	node.initialUpdate = updateElement;

	block.builders.update.addLine( deindent`
		if ( !${updating} ) {
			${updateElement}
		}
	` );

	block.builders.destroy.addLine( deindent`
		${generator.helper( 'removeEventListener' )}( ${state.parentNode}, '${eventName}', ${handler} );
	` );
}

function getBindingEventName ( node ) {
	if ( node.name === 'input' ) {
		const typeAttribute = node.attributes.find( attr => attr.type === 'Attribute' && attr.name === 'type' );
		const type = typeAttribute ? typeAttribute.value[0].data : 'text'; // TODO in validation, should throw if type attribute is not static

		return type === 'checkbox' || type === 'radio' ? 'change' : 'input';
	}

	if ( node.name === 'textarea' ) {
		return 'input';
	}

	return 'change';
}

function getBindingValue ( generator, block, state, node, attribute, isMultipleSelect, bindingGroup, type ) {
	// <select multiple bind:value='selected>
	if ( isMultipleSelect ) {
		return `[].map.call( ${state.parentNode}.selectedOptions, function ( option ) { return option.__value; })`;
	}

	// <select bind:value='selected>
	if ( node.name === 'select' ) {
		return 'selectedOption && selectedOption.__value';
	}

	// <input type='checkbox' bind:group='foo'>
	if ( attribute.name === 'group' ) {
		if ( type === 'checkbox' ) {
			return `${generator.helper( 'getBindingGroupValue' )}( ${block.component}._bindingGroups[${bindingGroup}] )`;
		}

		return `${state.parentNode}.__value`;
	}

	// <input type='range|number' bind:value>
	if ( type === 'range' || type === 'number' ) {
		return `+${state.parentNode}.${attribute.name}`;
	}

	// everything else
	return `${state.parentNode}.${attribute.name}`;
}

function getBindingGroup ( generator, keypath ) {
	// TODO handle contextual bindings — `keypath` should include unique ID of
	// each block that provides context
	let index = generator.bindingGroups.indexOf( keypath );
	if ( index === -1 ) {
		index = generator.bindingGroups.length;
		generator.bindingGroups.push( keypath );
	}

	return index;
}
{
    "root": true,
    "rules": {
        "indent": [ 2, "tab", { "SwitchCase": 1 } ],
        "semi": [ 2, "always" ],
        "keyword-spacing": [ 2, { "before": true, "after": true } ],
        "space-before-blocks": [ 2, "always" ],
        "space-before-function-paren": [ 2, "always" ],
        "no-mixed-spaces-and-tabs": [ 2, "smart-tabs" ],
        "no-cond-assign": 0,
        "no-unused-vars": 2,
        "object-shorthand":  [ 2, "always" ],
        "no-const-assign": 2,
        "no-class-assign": 2,
        "no-this-before-super": 2,
        "no-var": 2,
        "no-unreachable": 2,
        "valid-typeof": 2,
        "quote-props": [ 2, "as-needed" ],
        "one-var": [ 2, "never" ],
        "prefer-arrow-callback": 2,
        "prefer-const": [ 2, { "destructuring": "all" } ],
        "arrow-spacing": 2,
        "no-inner-declarations": 0
    },
    "env": {
        "es6": true,
        "browser": true,
        "node": true,
        "mocha": true
    },
    "extends": [
        "eslint:recommended",
        "plugin:import/errors",
        "plugin:import/warnings"
    ],
    "parserOptions": {
        "ecmaVersion": 6,
        "sourceType": "module"
    },
test/test.js
test/runtime/samples/window-event/_config.js

~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | tail -30; git status --short",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 16.0s

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:122:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:149:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  4) runtime shared helpers window-event:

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



 M package.json
?? package-lock.json

~~~

**Assistant**

~~~
Baseline: 4 window-size failures that were there before I changed anything. Next, the tests, before touching the source.
~~~

#### 7. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data/_config.js",
 "content": "export default {\n\tdev: true,\n\n\twarnings: [\n\t\t`Component was created without expected data property 'foo'`,\n\t\t`Component was created without expected data property 'bar'`\n\t],\n\n\thtml: `<p>undefined</p><p>undefined</p>`,\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ foo: 1, bar: 2 });\n\t\tassert.htmlEqual( target.innerHTML, `<p>1</p><p>2</p>` );\n\t}\n};\n"
}
~~~

**Result 7**

~~~
test/runtime/samples/dev-warning-missing-data/_config.js already exists. Use edit.
~~~

#### 8. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data/main.html",
 "content": "<p>{{foo}}</p><p>{{bar}}</p>\n"
}
~~~

**Result 8**

~~~
test/runtime/samples/dev-warning-missing-data/main.html already exists. Use edit.
~~~

#### 9. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-binding/_config.js",
 "content": "export default {\n\tdev: true,\n\n\twarnings: [\n\t\t`Component was created without expected data property 'value'`\n\t],\n\n\ttest ( assert, component, target, window ) {\n\t\tconst input = target.querySelector( 'input' );\n\n\t\tinput.value = 'hello';\n\t\tinput.dispatchEvent( new window.Event( 'input' ) );\n\n\t\tassert.equal( component.get( 'value' ), 'hello' );\n\t}\n};\n"
}
~~~

**Result 9**

~~~
test/runtime/samples/dev-warning-missing-data-binding/_config.js already exists. Use edit.
~~~

#### 10. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-attribute/_config.js",
 "content": "export default {\n\tdev: true,\n\n\twarnings: [\n\t\t`Component was created without expected data property 'show'`\n\t],\n\n\thtml: `<div class=\"something\">Hello</div>`,\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ show: true });\n\t\tassert.htmlEqual( target.innerHTML, `<div class=\"something show\">Hello</div>` );\n\t}\n};\n"
}
~~~

**Result 10**

~~~
Created test/runtime/samples/dev-warning-missing-data-attribute/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-attribute/main.html",
 "content": "<div class=\"something{{ show ? ' show' : '' }}\">Hello</div>\n"
}
~~~

**Result 11**

~~~
Created test/runtime/samples/dev-warning-missing-data-attribute/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "test/runtime/samples/dev-no-warning-supplied-data/_config.js",
 "content": "export default {\n\tdev: true,\n\n\t// an explicit `undefined` still counts as supplied\n\tdata: {\n\t\tfoo: undefined\n\t},\n\n\twarnings: [],\n\n\thtml: `<p>undefined</p><p>default</p>`\n};\n"
}
~~~

**Result 12**

~~~
Created test/runtime/samples/dev-no-warning-supplied-data/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "test/runtime/samples/dev-no-warning-supplied-data/main.html",
 "content": "<p>{{foo}}</p><p>{{bar}}</p>\n\n<script>\n\texport default {\n\t\tdata () {\n\t\t\treturn { bar: 'default' };\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 13**

~~~
Created test/runtime/samples/dev-no-warning-supplied-data/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-component/_config.js",
 "content": "export default {\n\tdev: true,\n\n\twarnings: [\n\t\t`Component was created without expected data property 'show'`\n\t],\n\n\thtml: `<p>hidden</p>`\n};\n"
}
~~~

**Result 14**

~~~
Created test/runtime/samples/dev-warning-missing-data-component/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-component/main.html",
 "content": "<Widget/>\n\n<script>\n\timport Widget from './Widget.html';\n\n\texport default {\n\t\tcomponents: { Widget }\n\t};\n</script>\n"
}
~~~

**Result 15**

~~~
Created test/runtime/samples/dev-warning-missing-data-component/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-component/Widget.html",
 "content": "{{#if show}}<p>shown</p>{{else}}<p>hidden</p>{{/if}}\n"
}
~~~

**Result 16**

~~~
Created test/runtime/samples/dev-warning-missing-data-component/Widget.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
cd /testbed; npm test -- -g "dev-|target is missing" 2>&1 | grep -E "✓|✔|[0-9]+\) |passing|failing|Error:" | head -60
~~~

**Result 17**

~~~
exit code 0, 10.3s
    ✓ fails if options.target is missing in dev mode
      ✓ dev-no-warning-supplied-data (80ms)
      ✓ dev-warning-bad-observe-arguments
      ✓ dev-warning-destroy-not-teardown
      ✓ dev-warning-missing-data
105:         for (var i = 1; i < arguments.length; i += 1) {
127:             for (var i = 0; i < callbacks.length; i += 1) {
146:         for (var i = 0; i < handlers.length; i += 1) {
153:         if (c > -1) {
155:             if (c > 0) message += ", i.e. '" + key.slice(0, c) + "' rather than '" + key + "'";
      1) dev-warning-missing-data-attribute
      ✓ dev-warning-missing-data-binding
 82:         for (var i = 1; i < arguments.length; i += 1) {
104:             for (var i = 0; i < callbacks.length; i += 1) {
125:         for (var i = 0; i < handlers.length; i += 1) {
132:         if (c > -1) {
134:             if (c > 0) message += ", i.e. '" + key.slice(0, c) + "' rather than '" + key + "'";
      2) dev-warning-missing-data-component
      ✓ dev-warning-readonly-computed
      ✓ dev-warning-readonly-window-binding
      ✓ dev-no-warning-supplied-data (47ms)
      ✓ dev-warning-bad-observe-arguments
      ✓ dev-warning-destroy-not-teardown
      ✓ dev-warning-missing-data
      3) dev-warning-missing-data-attribute
      ✓ dev-warning-missing-data-binding
      4) dev-warning-missing-data-component
      ✓ dev-warning-readonly-computed
      ✓ dev-warning-readonly-window-binding
    ✓ dev-no-warning-supplied-data
    ✓ dev-warning-bad-observe-arguments
    ✓ dev-warning-destroy-not-teardown
    ✓ dev-warning-missing-data
    ✓ dev-warning-missing-data-attribute
    ✓ dev-warning-missing-data-binding
    ✓ dev-warning-missing-data-component
    ✓ dev-warning-readonly-computed
    5) dev-warning-readonly-window-binding
  23 passing (583ms)
  5 failing
  1) runtime inline helpers dev-warning-missing-data-attribute:
     Error: Component was created without expected data property 'show'
  2) runtime inline helpers dev-warning-missing-data-component:
     Error: Component was created without expected data property 'show'
  3) runtime shared helpers dev-warning-missing-data-attribute:
     Error: Component was created without expected data property 'show'
  4) runtime shared helpers dev-warning-missing-data-component:
     Error: Component was created without expected data property 'show'
  5) ssr dev-warning-readonly-window-binding:
     TypeError: component.render is not a function

~~~

**Assistant**

~~~
The new cases fail with the error the issue describes. The two existing samples still assert a throw, which is the behaviour the issue asks to change, so I'll update them along with the source.
~~~

#### 18. edit

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data/_config.js",
 "old": "\terror ( assert, err ) {\n\t\tassert.equal( err.message, `Component was created without expected data property 'foo'` );\n\t}",
 "new": "\twarnings: [\n\t\t`Component was created without expected data property 'foo'`,\n\t\t`Component was created without expected data property 'bar'`\n\t],\n\n\thtml: `<p>undefined</p><p>undefined</p>`,\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ foo: 1, bar: 2 });\n\t\tassert.htmlEqual( target.innerHTML, `<p>1</p><p>2</p>` );\n\t}"
}
~~~

**Result 18**

~~~
Edited test/runtime/samples/dev-warning-missing-data/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 19. edit

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data/main.html",
 "old": "<p>{{foo}}</p>",
 "new": "<p>{{foo}}</p><p>{{bar}}</p>"
}
~~~

**Result 19**

~~~
Edited test/runtime/samples/dev-warning-missing-data/main.html (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 20. edit

~~~
{
 "path": "test/runtime/samples/dev-warning-missing-data-binding/_config.js",
 "old": "\terror ( assert, err ) {\n\t\tassert.equal( err.message, `Component was created without expected data property 'value'` );\n\t}",
 "new": "\twarnings: [\n\t\t`Component was created without expected data property 'value'`\n\t],\n\n\ttest ( assert, component, target, window ) {\n\t\tconst input = target.querySelector( 'input' );\n\n\t\tinput.value = 'hello';\n\t\tinput.dispatchEvent( new window.Event( 'input' ) );\n\n\t\tassert.equal( component.get( 'value' ), 'hello' );\n\t}"
}
~~~

**Result 20**

~~~
Edited test/runtime/samples/dev-warning-missing-data-binding/_config.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 21. edit

~~~
{
 "path": "src/generators/dom/index.js",
 "old": "in this._state ) ) throw new Error( \"Component was",
 "new": "in this._state ) ) console.warn( \"Component was"
}
~~~

**Result 21**

~~~
Edited src/generators/dom/index.js (1 replacement(s)).
~~~

#### 22. bash

~~~
{
 "command": "cd /testbed; npm test 2>&1 | grep -E \"passing|failing|^  [0-9]+\\) |dev-|Error\" ; git status --short; git diff src\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconsole.log(s.compile('<p>{{Math.max(a,1)}}</p>',{dev:true,format:'iife',name:'X'}).code.match(/.*console.warn.*/g));\nconsole.log(/expected data/.test(s.compile('<p>{{a}}</p>',{format:'iife',name:'X'}).code));\nE\nnode /tmp/t.js",
 "timeout_s": 600
}
~~~

**Result 22**

~~~
exit code 0, 15.6s
      ✓ dev-no-warning-supplied-data
      ✓ dev-warning-bad-observe-arguments
      ✓ dev-warning-destroy-not-teardown
      ✓ dev-warning-missing-data
      ✓ dev-warning-missing-data-attribute
      ✓ dev-warning-missing-data-binding
      ✓ dev-warning-missing-data-component
      ✓ dev-warning-readonly-computed
      ✓ dev-warning-readonly-window-binding
      ✓ dev-no-warning-supplied-data
      ✓ dev-warning-bad-observe-arguments
      ✓ dev-warning-destroy-not-teardown
      ✓ dev-warning-missing-data
      ✓ dev-warning-missing-data-attribute
      ✓ dev-warning-missing-data-binding
      ✓ dev-warning-missing-data-component
      ✓ dev-warning-readonly-computed
      ✓ dev-warning-readonly-window-binding
    ✓ dev-no-warning-supplied-data
    ✓ dev-warning-bad-observe-arguments
    ✓ dev-warning-destroy-not-teardown
    ✓ dev-warning-missing-data
    ✓ dev-warning-missing-data-attribute
    ✓ dev-warning-missing-data-binding
    ✓ dev-warning-missing-data-component
    ✓ dev-warning-readonly-computed
    ✓ dev-warning-readonly-window-binding
  580 passing (6s)
  4 failing
  1) runtime inline helpers window-binding-resize:
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
  2) runtime inline helpers window-event:
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
  3) runtime shared helpers window-binding-resize:
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
  4) runtime shared helpers window-event:
      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
 M package.json
 M src/generators/dom/index.js
 M test/runtime/samples/dev-warning-missing-data-binding/_config.js
 M test/runtime/samples/dev-warning-missing-data/_config.js
 M test/runtime/samples/dev-warning-missing-data/main.html
?? package-lock.json
?? test/runtime/samples/dev-no-warning-supplied-data/
?? test/runtime/samples/dev-warning-missing-data-attribute/
?? test/runtime/samples/dev-warning-missing-data-component/
diff --git a/src/generators/dom/index.js b/src/generators/dom/index.js
index 385690d..3e994e0 100644
--- a/src/generators/dom/index.js
+++ b/src/generators/dom/index.js
@@ -218,7 +218,7 @@ export default function dom ( parsed, source, options ) {
    if ( options.dev ) {
        generator.expectedProperties.forEach( prop => {
            constructorBlock.addLine(
-				`if ( !( '${prop}' in this._state ) ) throw new Error( "Component was created without expected data property '${prop}'" );`
+				`if ( !( '${prop}' in this._state ) ) console.warn( "Component was created without expected data property '${prop}'" );`
            );
        });

[
  `\tif ( !( 'Math' in this._state ) ) console.warn( "Component was created without expected data property 'Math'" );`,
  `\tif ( !( 'a' in this._state ) ) console.warn( "Component was created without expected data property 'a'" );`,
  `\t\tconsole.warn( "Use component.on('destroy', ...) instead of component.on('teardown', ...) which has been deprecated and will be unsupported in Svelte 2" );`
]
false

~~~

**Assistant**

~~~
Missing data properties now log a warning in dev mode instead of throwing, so your `{{ show ? ' show' : '' }}` example renders as hidden until you call `set({ show: true })`.

**The fix:** it's one line in `src/generators/dom/index.js`. The generated check now calls `console.warn` with the same message, `Component was created without expected data property '…'`. Every missing property gets its own warning, where before only the first one was reported, as an error. Builds without `dev: true` still have no such check.

**Still errors in dev mode:** a missing `target`, setting a read-only property, and bad `observe` arguments all throw as before.

**Tests:**
- I switched the two existing missing-data samples (`dev-warning-missing-data` and `dev-warning-missing-data-binding`) from expecting an error to expecting warnings. In their old form they contradict this issue and will fail.
- I added samples for your class example, a nested component, and data that was supplied (including an explicit `undefined`), which gives no warning.
- After a rebuild, 580 tests pass and 4 fail. The failures are `window-binding-resize` and `window-event`, each run with inline and shared helpers. There were also 4 failures before I changed anything, and the ones I could see were these same window-size tests.

**Existing quirk, not changed:** the check also counts built-in globals used in templates. `{{ Math.max(a, 1) }}` used to throw about a missing `Math` property in dev mode, and now gives a misleading warning instead. That would be a sensible follow-up.
~~~

Session completed.
