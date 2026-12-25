# sveltejs__svelte-464

Local evaluation result: unresolved.

Submitted patch SHA-256: `3ecd0de71dcbdaaed7e8dbcbd880da3dbde30a73b793c25b8e2987619ba79d6a`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed && git log --oneline | head -5 && git status --short && cat package.json && ls . src src/* test && grep -rn "Self\|getUniqueName\|options.name\|generator.name\|\.alias(" src --include=*.js --include=*.ts | head -150
~~~

**Result 1**

~~~
exit code 0, 0.3s
79c4563 Merge pull request #460 from sveltejs/gh-450
9c166a8 Merge pull request #459 from sveltejs/gh-189
9a3b4b1 Merge pull request #458 from sveltejs/gh-425
b096385 lint
2852b96 collapse consecutive if-statements with the same condition (#450)
 M package.json
?? package-lock.json
{
  "name": "svelte",
  "version": "1.13.7",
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
    "babel-plugin-transform-es2015-parameters": "^6.23.0",
    "babel-plugin-transform-es2015-spread": "^6.22.0",
    "babel-preset-env": "^1.2.1",
    "babel-register": "^6.23.0",
    "codecov": "^1.0.1",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha16",
    "eslint": "^3.12.2",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.3.0",
    "fuzzyset.js": "0.0.1",
    "glob": "^7.1.1",
    "jsdom": "^9.9.1",
    "locate-character": "^2.0.0",
    "magic-string": "^0.19.0",
    "mocha": "^3.2.0",
    "node-resolve": "^1.3.3",
    "nyc": "^10.0.0",
    "reify": "^0.4.4",
    "rollup": "^0.39.0",
    "rollup-plugin-buble": "^0.15.0",
    "rollup-plugin-commonjs": "^7.0.0",
    "rollup-plugin-json": "^2.1.0",
    "rollup-plugin-node-resolve": "^2.0.0",
    "source-map": "^0.5.6",
    "source-map-support": "^0.4.8"
  },
  "nyc": {
    "include": [
      "src/**/*.js"
    ],
    "exclude": [
      "src/**/__test__.js"
    ]
  },
  "babel": {
    "plugins": [
      "transform-es2015-arrow-functions",
      "transform-es2015-block-scoping",
      "transform-es2015-spread",
      "transform-es2015-parameters",
      "transform-es2015-destructuring",
      "transform-es2015-modules-commonjs"
    ]
  }
}
src/index.js

.:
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

src:
generators
index.js
parse
server-side-rendering
shared
utils
validate

src/generators:
Generator.js
annotateWithScopes.js
dom
server-side-rendering
shared

src/parse:
index.js
patterns.js
read
state
utils

src/server-side-rendering:
register.js

src/shared:
dom.js
index.js
methods.js

src/utils:
CodeBuilder.js
__test__.js
deindent.js
flattenReference.js
getCodeFrame.js
globalWhitelist.js
isReference.js
isVoidElementName.js
namespaces.js
removeNode.js
reservedNames.js
spaces.js

src/validate:
html
index.js
js

test:
create
css
formats
generator
helpers.js
js
parser
runtime
server-side-rendering
setup.js
sourcemaps
test.js
validator
src/validate/index.js:43:		const error = new Error( `options.name must be a valid identifier` );
src/generators/server-side-rendering/index.js:21:	const name = options.name || 'SvelteComponent';
src/generators/server-side-rendering/index.js:47:		templateProperties.data ? `root = Object.assign( ${generator.alias( 'template' )}.data(), root || {} );` : `root = root || {};`
src/generators/server-side-rendering/index.js:52:			`root.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `root.${dep}` ).join( ', ' )} );`
src/generators/server-side-rendering/index.js:106:			const expression = generator.importedComponents.get( name ) || `${generator.alias( 'template' )}.components.${name}`;
src/generators/server-side-rendering/index.js:129:			return ${templateProperties.data ? `${generator.alias( 'template' )}.data()` : `{}`};
src/generators/server-side-rendering/visitors/Element.js:15:	if ( generator.components.has( node.name ) || node.name === ':Self' ) {
src/generators/server-side-rendering/visitors/Component.js:53:	const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;
src/generators/Generator.js:58:		const alias = this.getUniqueName( name );
src/generators/Generator.js:95:						code.prependRight( node.start, `${self.alias( 'template' )}.helpers.` );
src/generators/Generator.js:240:	getUniqueName ( name ) {
src/generators/Generator.js:247:	getUniqueNameMaker ( params ) {
src/generators/Generator.js:409:				const prefix = hasDefaultExport ? `var ${this.alias( 'template' )} = (function () {` : `(function () {`;
src/generators/dom/Block.js:29:		this.getUniqueName = generator.getUniqueNameMaker( params );
src/generators/dom/Block.js:32:		this.component = this.getUniqueName( 'component' );
src/generators/dom/Block.js:94:			localKey = this.getUniqueName( 'key' );
src/generators/dom/Block.js:141:		if ( !this._tmp ) this._tmp = this.getUniqueName( 'tmp' );
src/generators/dom/index.js:31:		return this.alias( name );
src/generators/dom/index.js:37:	const name = options.name || 'SvelteComponent';
src/generators/dom/index.js:43:	const getUniqueName = generator.getUniqueNameMaker( [ 'root' ] );
src/generators/dom/index.js:44:	const component = getUniqueName( 'component' );
src/generators/dom/index.js:48:		name: generator.alias( 'create_main_fragment' ),
src/generators/dom/index.js:60:		getUniqueName
src/generators/dom/index.js:98:			const statement = `state.${key} = newState.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `state.${dep}` ).join( ', ' )} );`;
src/generators/dom/index.js:104:			function ${generator.alias( 'recompute' )} ( state, newState, oldState, isInitial ) {
src/generators/dom/index.js:109:		builders._set.addLine( `${generator.alias( 'recompute' )}( this._state, newState, oldState, false )` );
src/generators/dom/index.js:125:			var ${generator.alias( 'added_css' )} = false;
src/generators/dom/index.js:126:			function ${generator.alias( 'add_css' )} () {
src/generators/dom/index.js:131:				${generator.alias( 'added_css' )} = true;
src/generators/dom/index.js:142:		builders.init.addLine( `if ( !${generator.alias( 'added_css' )} ) ${generator.alias( 'add_css' )}();` );
src/generators/dom/index.js:152:			this._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );
src/generators/dom/index.js:160:			this._fragment = ${generator.alias( 'create_main_fragment' )}( this._state, this );
src/generators/dom/index.js:175:				options._root._renderHooks.push({ fn: ${generator.alias( 'template' )}.oncreate, context: this });
src/generators/dom/index.js:177:				${generator.alias( 'template' )}.oncreate.call( this );
src/generators/dom/index.js:188:		`this._state = ${templateProperties.data ? `${generator.helper( 'assign' )}( ${generator.alias( 'template' )}.data(), options.data )` : `options.data || {}`};`
src/generators/dom/index.js:197:			`${generator.alias( 'recompute' )}( this._state, this._state, {}, true );`
src/generators/dom/index.js:239:	const prototypeBase = `${name}.prototype` + ( templateProperties.methods ? `, ${generator.alias( 'template' )}.methods` : '' );
src/generators/dom/index.js:258:			this.fire( 'destroy' );${templateProperties.ondestroy ? `\n${generator.alias( 'template' )}.ondestroy.call( this );` : ``}
src/generators/dom/index.js:274:			return name !== generator.alias( name ) ? `${name} as ${generator.alias( name )}` : name;
src/generators/dom/index.js:283:			builders.main.addBlock( fn.toString().replace( /^function [^(]*/, 'function ' + generator.alias( key ) ) );
src/generators/dom/visitors/RawMustacheTag.js:4:	const name = block.getUniqueName( 'raw' );
src/generators/dom/visitors/EachBlock.js:6:	const name = generator.getUniqueName( `each_block` );
src/generators/dom/visitors/EachBlock.js:7:	const renderer = generator.getUniqueName( `create_each_block` );
src/generators/dom/visitors/EachBlock.js:8:	const elseName = generator.getUniqueName( `${name}_else` );
src/generators/dom/visitors/EachBlock.js:9:	const renderElse = generator.getUniqueName( `${renderer}_else` );
src/generators/dom/visitors/EachBlock.js:10:	const i = block.getUniqueName( `i` );
src/generators/dom/visitors/EachBlock.js:13:	const listName = block.getUniqueName( `${name}_value` );
src/generators/dom/visitors/EachBlock.js:19:	const anchor = block.getUniqueName( `${name}_anchor` );
src/generators/dom/visitors/EachBlock.js:24:	localVars.iteration = block.getUniqueName( `${name}_iteration` );
src/generators/dom/visitors/EachBlock.js:25:	localVars.iterations = block.getUniqueName( `${name}_iterations` );
src/generators/dom/visitors/EachBlock.js:26:	localVars._iterations = block.getUniqueName( `_${name}_iterations` );
src/generators/dom/visitors/EachBlock.js:27:	localVars.lookup = block.getUniqueName( `${name}_lookup` );
src/generators/dom/visitors/EachBlock.js:28:	localVars._lookup = block.getUniqueName( `_${name}_lookup` );
src/generators/dom/visitors/EachBlock.js:38:		localVars.fragment = block.getUniqueName( 'fragment' );
src/generators/dom/visitors/EachBlock.js:39:		localVars.value = block.getUniqueName( 'value' );
src/generators/dom/visitors/EachBlock.js:40:		localVars.key = block.getUniqueName( 'key' );
src/generators/dom/visitors/EachBlock.js:168:	const indexName = node.index || block.getUniqueName( `${node.context}_index` );
src/generators/dom/visitors/EachBlock.js:174:	const context = generator.getUniqueName( node.context );
src/generators/dom/visitors/IfBlock.js:5:	const name = generator.getUniqueName( `${_name}_${i}` );
src/generators/dom/visitors/IfBlock.js:20:		const name = generator.getUniqueName( `${_name}_${i + 1}` );
src/generators/dom/visitors/IfBlock.js:51:	const name = generator.getUniqueName( `if_block` );
src/generators/dom/visitors/IfBlock.js:52:	const getBlock = block.getUniqueName( `get_block` );
src/generators/dom/visitors/IfBlock.js:53:	const currentBlock = block.getUniqueName( `current_block` );
src/generators/dom/visitors/IfBlock.js:54:	const _currentBlock = block.getUniqueName( `_current_block` );
src/generators/dom/visitors/IfBlock.js:57:	const conditionsAndBlocks = getConditionsAndBlocks( generator, block, state, node, generator.getUniqueName( `create_if_block` ) );
src/generators/dom/visitors/Text.js:21:	const name = block.getUniqueName( `text` );
src/generators/dom/visitors/Component/Component.js:41:	const name = block.getUniqueName( capDown( node.name === ':Self' ? generator.name : node.name ) );
src/generators/dom/visitors/Component/Component.js:109:			name: generator.getUniqueName( `create_${name}_yield_fragment` ) // TODO should getUniqueName happen inside Fragment? probably
src/generators/dom/visitors/Component/Component.js:116:		const yieldFragment = block.getUniqueName( `${name}_yield_fragment` );
src/generators/dom/visitors/Component/Component.js:141:			const initialData = block.getUniqueName( `${name}_initial_data` );
src/generators/dom/visitors/Component/Component.js:155:	const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;
src/generators/dom/visitors/Component/Binding.js:42:	const updating = block.getUniqueName( `${local.name}_updating` );
src/generators/dom/visitors/MustacheTag.js:4:	const name = block.getUniqueName( 'text' );
src/generators/dom/visitors/Element/Element.js:33:	if ( generator.components.has( node.name ) || node.name === ':Self' ) {
src/generators/dom/visitors/Element/Element.js:37:	const name = block.getUniqueName( node.name );
src/generators/dom/visitors/Element/meta/Window.js:28:			const handlerName = block.getUniqueName( `onwindow${attribute.name}` );
src/generators/dom/visitors/Element/meta/Window.js:65:		const handlerName = block.getUniqueName( `onwindow${event}` );
src/generators/dom/visitors/Element/Attribute.js:56:			const i = block.getUniqueName( 'i' );
src/generators/dom/visitors/Element/Attribute.js:57:			const option = block.getUniqueName( 'option' );
src/generators/dom/visitors/Element/EventHandler.js:47:		generator.alias( `${name}_handler` ) :
src/generators/dom/visitors/Element/EventHandler.js:48:		block.getUniqueName( `${name}_handler` );
src/generators/dom/visitors/Element/EventHandler.js:66:			var ${handlerName} = ${generator.alias( 'template' )}.events.${name}.call( ${block.component}, ${state.parentNode}, function ( event ) {
src/generators/dom/visitors/Element/Binding.js:16:	const handler = block.getUniqueName( `${state.parentNode}_change_handler` );
src/generators/dom/visitors/Element/Binding.js:33:		const value = block.getUniqueName( 'value' );
src/generators/dom/visitors/Element/Binding.js:34:		const i = block.getUniqueName( 'i' );
src/generators/dom/visitors/Element/Binding.js:35:		const option = block.getUniqueName( 'option' );
src/generators/dom/visitors/Element/Binding.js:85:	const updating = block.getUniqueName( `${state.parentNode}_updating` );
src/generators/shared/utils/getIntro.js:38:	if ( !options.name ) {
src/generators/shared/utils/getIntro.js:42:	return `var ${options.name} = (function (${paramString( imports )}) { 'use strict';\n\n`;
src/generators/shared/utils/getIntro.js:46:	if ( !options.name ) {
src/generators/shared/utils/getIntro.js:60:			(global.${options.name} = factory(${globalDeps}));
src/parse/state/tag.js:12:const SELF = ':Self';

~~~

#### 2. bash

~~~
cd /testbed && ls test/* | head -150; ls -d test/runtime/samples/*self* test/js/samples/* test/validator/samples/* test/create test/server-side-rendering/samples/* 2>/dev/null; git log --oneline -8 -- test/validator/index.js test/create
~~~

**Result 2**

~~~
exit code 0, 0.2s
test/helpers.js
test/setup.js
test/test.js

test/create:
index.js

test/css:
index.js
samples

test/formats:
index.js

test/generator:
samples

test/js:
README.md
index.js
samples

test/parser:
index.js
samples

test/runtime:
index.js
samples

test/server-side-rendering:
index.js
samples

test/sourcemaps:
index.js
samples

test/validator:
index.js
samples
test/create
test/js/samples/computed-collapsed-if
test/js/samples/event-handlers-custom
test/runtime/samples/self-reference
test/runtime/samples/self-reference-tree
test/server-side-rendering/samples/attribute-boolean
test/server-side-rendering/samples/attribute-dynamic
test/server-side-rendering/samples/attribute-static
test/server-side-rendering/samples/comment
test/server-side-rendering/samples/component
test/server-side-rendering/samples/component-binding
test/server-side-rendering/samples/component-binding-renamed
test/server-side-rendering/samples/component-data-dynamic
test/server-side-rendering/samples/component-data-empty
test/server-side-rendering/samples/component-data-static
test/server-side-rendering/samples/component-refs
test/server-side-rendering/samples/component-refs-and-attributes
test/server-side-rendering/samples/component-yield
test/server-side-rendering/samples/computed
test/server-side-rendering/samples/default-data
test/server-side-rendering/samples/default-data-override
test/server-side-rendering/samples/directives
test/server-side-rendering/samples/dynamic-text
test/server-side-rendering/samples/dynamic-text-escaped
test/server-side-rendering/samples/each-block
test/server-side-rendering/samples/empty-elements-closed
test/server-side-rendering/samples/entities
test/server-side-rendering/samples/helpers
test/server-side-rendering/samples/if-block-false
test/server-side-rendering/samples/if-block-true
test/server-side-rendering/samples/import-non-component
test/server-side-rendering/samples/raw-mustaches
test/server-side-rendering/samples/static-div
test/server-side-rendering/samples/static-text
test/server-side-rendering/samples/styles
test/server-side-rendering/samples/styles-nested
test/server-side-rendering/samples/triple
test/validator/samples/export-default-duplicated
test/validator/samples/export-default-must-be-object
test/validator/samples/import-root
test/validator/samples/method-arrow-no-this
test/validator/samples/method-arrow-this
test/validator/samples/named-export
test/validator/samples/oncreate-arrow-no-this
test/validator/samples/oncreate-arrow-this
test/validator/samples/ondestroy-arrow-no-this
test/validator/samples/ondestroy-arrow-this
test/validator/samples/properties-components-should-be-capitalised
test/validator/samples/properties-computed-must-be-an-object
test/validator/samples/properties-computed-must-be-functions
test/validator/samples/properties-computed-no-destructuring
test/validator/samples/properties-computed-values-needs-arguments
test/validator/samples/properties-data-must-be-function
test/validator/samples/properties-duplicated
test/validator/samples/properties-methods-getters-setters
test/validator/samples/properties-unexpected
test/validator/samples/properties-unexpected-b
test/validator/samples/svg-child-component-declared-namespace
test/validator/samples/svg-child-component-undeclared-namespace
99d6502 better error for attempts to use getters/setters for methods. closes #425
6d1623c new aliaser mechanism replacing existing mechanism and counters; a bunch more deconflicting
9ffcc6a update tests posts-#354
60ed068 move tests around to facilitate registering babel based on environment

~~~

#### 3. bash

~~~
cd /testbed && cat src/validate/index.js src/index.js src/generators/Generator.js src/generators/dom/index.js
~~~

**Result 3**

~~~
exit code 0, 0.1s
import validateJs from './js/index.js';
import validateHtml from './html/index.js';
import { getLocator } from 'locate-character';
import getCodeFrame from '../utils/getCodeFrame.js';

export default function validate ( parsed, source, { onerror, onwarn, name, filename } ) {
	const locator = getLocator( source );

	const validator = {
		error: ( message, pos ) => {
			const { line, column } = locator( pos );

			const error = new Error( message );
			error.frame = getCodeFrame( source, line, column );
			error.loc = { line: line + 1, column };
			error.pos = pos;
			error.filename = filename;

			error.toString = () => `${error.message} (${error.loc.line}:${error.loc.column})\n${error.frame}`;

			onerror( error );
		},

		warn: ( message, pos ) => {
			const { line, column } = locator( pos );

			const frame = getCodeFrame( source, line, column );

			onwarn({
				message,
				frame,
				loc: { line: line + 1, column },
				pos,
				filename,
				toString: () => `${message} (${line + 1}:${column})\n${frame}`
			});
		},

		namespace: null
	};

	if ( name && !/^[a-zA-Z_$][a-zA-Z_$0-9]*$/.test( name ) ) {
		const error = new Error( `options.name must be a valid identifier` );
		onerror( error );
	}

	if ( parsed.js ) {
		validateJs( validator, parsed.js );
	}

	if ( parsed.html ) {
		validateHtml( validator, parsed.html );
	}
}
import parse from './parse/index.js';
import validate from './validate/index.js';
import generate from './generators/dom/index.js';
import generateSSR from './generators/server-side-rendering/index.js';
import { assign } from './shared/index.js';
import { version } from '../package.json';

function normalizeOptions ( options ) {
	return assign( {
		generate: 'dom',

		// a filename is necessary for sourcemap generation
		filename: 'SvelteComponent.html',

		onwarn: warning => {
			if ( warning.loc ) {
				console.warn( `(${warning.loc.line}:${warning.loc.column}) – ${warning.message}` ); // eslint-disable-line no-console
			} else {
				console.warn( warning.message ); // eslint-disable-line no-console
			}
		},

		onerror: error => {
			throw error;
		}
	}, options );
}

export function compile ( source, _options ) {
	const options = normalizeOptions( _options );

	let parsed;

	try {
		parsed = parse( source, options );
	} catch ( err ) {
		options.onerror( err );
		return;
	}

	validate( parsed, source, options );

	const compiler = options.generate === 'ssr'
		? generateSSR
		: generate;

	return compiler( parsed, source, options );
}

export function create ( source, _options = {} ) {
	_options.format = 'eval';

	const compiled = compile( source, _options );

	if ( !compiled || !compiled.code ) {
		return;
	}

	let result;
	try {
		result = (new Function( 'return ' + compiled.code ))();
	} catch ( err ) {
		if ( _options.onerror ) {
			_options.onerror( err );
		} else {
			throw err;
		}
		return;
	}

	return result;
}

export { parse, validate, version as VERSION };
import MagicString, { Bundle } from 'magic-string';
import { walk } from 'estree-walker';
import isReference from '../utils/isReference.js';
import flattenReference from '../utils/flattenReference.js';
import globalWhitelist from '../utils/globalWhitelist.js';
import reservedNames from '../utils/reservedNames.js';
import namespaces from '../utils/namespaces.js';
import { removeNode, removeObjectKey } from '../utils/removeNode.js';
import getIntro from './shared/utils/getIntro.js';
import getOutro from './shared/utils/getOutro.js';
import processCss from './shared/processCss.js';
import annotateWithScopes from './annotateWithScopes.js';

export default class Generator {
	constructor ( parsed, source, name, options ) {
		this.parsed = parsed;
		this.source = source;
		this.name = name;
		this.options = options;

		this.imports = [];
		this.helpers = new Set();
		this.components = new Set();
		this.events = new Set();
		this.importedComponents = new Map();

		this.bindingGroups = [];

		// track which properties are needed, so we can provide useful info
		// in dev mode
		this.expectedProperties = new Set();

		this.code = new MagicString( source );
		this.css = parsed.css ? processCss( parsed, this.code ) : null;
		this.cssId = parsed.css ? `svelte-${parsed.hash}` : '';
		this.usesRefs = false;

		// allow compiler to deconflict user's `import { get } from 'whatever'` and
		// Svelte's builtin `import { get, ... } from 'svelte/shared.js'`;
		this.importedNames = new Set();
		this._aliases = new Map();
		this._usedNames = new Set();
	}

	addSourcemapLocations ( node ) {
		walk( node, {
			enter: node => {
				this.code.addSourcemapLocation( node.start );
				this.code.addSourcemapLocation( node.end );
			}
		});
	}

	alias ( name ) {
		if ( this._aliases.has( name ) ) {
			return this._aliases.get( name );
		}
		const alias = this.getUniqueName( name );
		this._aliases.set( name, alias );
		return alias;
	}

	contextualise ( block, expression, context, isEventHandler ) {
		this.addSourcemapLocations( expression );

		const usedContexts = [];
		const dependencies = [];

		const { code, helpers } = this;
		const { contextDependencies, contexts, indexes } = block;

		let scope = annotateWithScopes( expression );
		let lexicalDepth = 0;

		const self = this;

		walk( expression, {
			enter ( node, parent, key ) {
				if ( /^Function/.test( node.type ) ) lexicalDepth += 1;

				if ( node._scope ) {
					scope = node._scope;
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

					else if ( contex
...[9220 characters omitted]...
	if ( hasDefaultExport ) {
				const finalNode = body[ body.length - 1 ];
				if ( defaultExport === finalNode ) {
					// export is last property, we can just return it
					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `return ` );
				} else {
					const { declarations } = annotateWithScopes( js );
					let template = 'template';
					for ( let i = 1; declarations.has( template ); template = `template_${i++}` );

					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `var ${template} = ` );

					let i = defaultExport.start;
					while ( /\s/.test( source[ i - 1 ] ) ) i--;

					const indentation = source.slice( i, defaultExport.start );
					this.code.appendLeft( finalNode.end, `\n\n${indentation}return ${template};` );
				}
			}

			// user code gets wrapped in an IIFE
			if ( js.content.body.length ) {
				const prefix = hasDefaultExport ? `var ${this.alias( 'template' )} = (function () {` : `(function () {`;
				this.code.prependRight( js.content.start, prefix ).appendLeft( js.content.end, '}());' );
			}

			// if there's no need to include user code, remove it altogether
			else {
				this.code.remove( js.content.start, js.content.end );
				hasJs = false;
			}
		}

		return {
			computations,
			hasJs,
			namespace,
			templateProperties
		};
	}
}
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
			const condition = `isInitial || ${deps.map( dep => `( '${dep}' in newState && ${differs}( state.${dep}, oldState.${dep} ) )` ).join( ' || ' )}`;
			const statement = `state.${key} = newState.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `state.${dep}` ).join( ', ' )} );`;

			builder.addConditionalLine( condition, statement );
		});

		builders.main.addBlock( deindent`
			function ${generator.alias( 'recompute' )} ( state, newState, oldState, isInitial ) {
				${builder}
			}
		` );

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

~~~

#### 4. bash

~~~
cd /testbed && cat src/generators/dom/Block.js src/generators/dom/visitors/Component/Component.js src/generators/server-side-rendering/index.js src/generators/server-side-rendering/visitors/Component.js src/generators/shared/utils/getIntro.js src/server-side-rendering/register.js src/utils/reservedNames.js; cat mocha.opts
~~~

**Result 4**

~~~
exit code 0, 0.1s
import CodeBuilder from '../../utils/CodeBuilder.js';
import deindent from '../../utils/deindent.js';

export default class Block {
	constructor ({ generator, name, key, expression, context, contextDependencies, contexts, indexes, params, indexNames, listNames }) {
		this.generator = generator;
		this.name = name;
		this.key = key;
		this.expression = expression;
		this.context = context;

		this.contexts = contexts;
		this.indexes = indexes;
		this.contextDependencies = contextDependencies;

		this.params = params;
		this.indexNames = indexNames;
		this.listNames = listNames;

		this.builders = {
			create: new CodeBuilder(),
			mount: new CodeBuilder(),
			update: new CodeBuilder(),
			detach: new CodeBuilder(),
			detachRaw: new CodeBuilder(),
			destroy: new CodeBuilder()
		};

		this.getUniqueName = generator.getUniqueNameMaker( params );

		// unique names
		this.component = this.getUniqueName( 'component' );
	}

	addElement ( name, renderStatement, parentNode, needsIdentifier = false ) {
		const isToplevel = !parentNode;
		if ( needsIdentifier || isToplevel ) {
			this.builders.create.addLine(
				`var ${name} = ${renderStatement};`
			);

			this.mount( name, parentNode );
		} else {
			this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${renderStatement}, ${parentNode} );` );
		}

		if ( isToplevel ) {
			this.builders.detach.addLine( `${this.generator.helper( 'detachNode' )}( ${name} );` );
		}
	}

	child ( options ) {
		return new Block( Object.assign( {}, this, options, { parent: this } ) );
	}

	contextualise ( expression, context, isEventHandler ) {
		return this.generator.contextualise( this, expression, context, isEventHandler );
	}

	createAnchor ( name, parentNode ) {
		const renderStatement = `${this.generator.helper( 'createComment' )}()`;
		this.addElement( name, renderStatement, parentNode, true );
	}

	mount ( name, parentNode ) {
		if ( parentNode ) {
			this.builders.create.addLine( `${this.generator.helper( 'appendNode' )}( ${name}, ${parentNode} );` );
		} else {
			this.builders.mount.addLine( `${this.generator.helper( 'insertNode' )}( ${name}, target, anchor );` );
		}
	}

	render () {
		if ( this.autofocus ) {
			this.builders.create.addLine( `${this.autofocus}.focus();` );
		}

		// minor hack – we need to ensure that any {{{triples}}} are detached
		// first, so we append normal detach statements to detachRaw
		this.builders.detachRaw.addBlock( this.builders.detach );

		if ( !this.builders.detachRaw.isEmpty() ) {
			this.builders.destroy.addBlock( deindent`
				if ( detach ) {
					${this.builders.detachRaw}
				}
			` );
		}

		const properties = new CodeBuilder();

		let localKey;
		if ( this.key ) {
			localKey = this.getUniqueName( 'key' );
			properties.addBlock( `key: ${localKey},` );
		}

		if ( this.builders.mount.isEmpty() ) {
			properties.addBlock( `mount: ${this.generator.helper( 'noop' )},` );
		} else {
			properties.addBlock( deindent`
				mount: function ( target, anchor ) {
					${this.builders.mount}
				},
			` );
		}

		if ( this.builders.update.isEmpty() ) {
			properties.addBlock( `update: ${this.generator.helper( 'noop' )},` );
		} else {
			if ( this._tmp ) this.builders.update.addBlockAtStart( `var ${this._tmp};` );
			properties.addBlock( deindent`
				update: function ( changed, ${this.params.join( ', ' )} ) {
					${this.builders.update}
				},
			` );
		}

		if ( this.builders.destroy.isEmpty() ) {
			properties.addBlock( `destroy: ${this.generator.helper( 'noop' )}` );
		} else {
			properties.addBlock( deindent`
				destroy: function ( detach ) {
					${this.builders.destroy}
				}
			` );
		}

		return deindent`
			function ${this.name} ( ${this.params.join( ', ' )}, ${this.component}${this.key ? `, ${localKey}` : ''} ) {
				${this.builders.create}

				return {
					${properties}
				};
			}
		`;
	}

	tmp () {
		if ( !this._tmp ) this._tmp = this.getUniqueName( 'tmp' );
		return this._tmp;
	}
}import deindent from '../../../../utils/deindent.js';
import CodeBuilder from '../../../../utils/CodeBuilder.js';
import visit from '../../visit.js';
import visitAttribute from './Attribute.js';
import visitEventHandler from './EventHandler.js';
import visitBinding from './Binding.js';
import visitRef from './Ref.js';

function capDown ( name ) {
	return `${name[0].toLowerCase()}${name.slice( 1 )}`;
}

function stringifyProps ( props ) {
	if ( !props.length ) return '{}';

	const joined = props.join( ', ' );
	if ( joined.length > 40 ) {
		// make larger data objects readable
		return `{\n\t${props.join( ',\n\t' )}\n}`;
	}

	return `{ ${joined} }`;
}

const order = {
	Attribute: 1,
	EventHandler: 2,
	Binding: 3,
	Ref: 4
};

const visitors = {
	Attribute: visitAttribute,
	EventHandler: visitEventHandler,
	Binding: visitBinding,
	Ref: visitRef
};

export default function visitComponent ( generator, block, state, node ) {
	const hasChildren = node.children.length > 0;
	const name = block.getUniqueName( capDown( node.name === ':Self' ? generator.name : node.name ) );

	const childState = Object.assign( {}, state, {
		parentNode: null
	});

	const local = {
		name,
		namespace: state.namespace,
		isComponent: true,

		allUsedContexts: [],
		staticAttributes: [],
		dynamicAttributes: [],
		bindings: [],

		create: new CodeBuilder(),
		update: new CodeBuilder()
	};

	const isToplevel = !state.parentNode;

	generator.hasComponents = true;

	node.attributes
		.sort( ( a, b ) => order[ a.type ] - order[ b.type ] )
		.forEach( attribute => {
			visitors[ attribute.type ]( generator, block, childState, node, attribute, local );
		});

	if ( local.allUsedContexts.length ) {
		const initialProps = local.allUsedContexts.map( contextName => {
			if ( contextName === 'root' ) return `root: root`;

			const listName = block.listNames.get( contextName );
			const indexName = block.indexNames.get( contextName );

			return `${listName}: ${listName},\n${indexName}: ${indexName}`;
		}).join( ',\n' );

		const updates = local.allUsedC
...[3239 characters omitted]...
ibute.name} = ${attribute.value};`;
		});

		local.update.addBlock( deindent`
			var ${name}_changes = {};

			${updates.join( '\n' )}

			if ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );
		` );
	}

	block.builders.destroy.addLine( `${name}.destroy( ${isToplevel ? 'detach' : 'false'} );` );

	block.builders.create.addBlock( local.create );
	if ( !local.update.isEmpty() ) block.builders.update.addBlock( local.update );
}import deindent from '../../utils/deindent.js';
import CodeBuilder from '../../utils/CodeBuilder.js';
import Generator from '../Generator.js';
import Block from './Block.js';
import visit from './visit.js';

class SsrGenerator extends Generator {
	constructor ( parsed, source, name, options ) {
		super( parsed, source, name, options );
		this.bindings = [];
		this.renderCode = '';
	}

	append ( code ) {
		this.renderCode += code;
	}
}

export default function ssr ( parsed, source, options ) {
	const format = options.format || 'cjs';
	const name = options.name || 'SvelteComponent';

	const generator = new SsrGenerator( parsed, source, name, options );

	const { computations, hasJs, templateProperties } = generator.parseJs( true );

	const builders = {
		main: new CodeBuilder(),
		bindings: new CodeBuilder(),
		render: new CodeBuilder(),
		renderCss: new CodeBuilder()
	};

	// create main render() function
	const mainBlock = new Block({
		generator,
		contexts: new Map(),
		indexes: new Map(),
		conditions: []
	});

	parsed.html.children.forEach( node => {
		visit( generator, mainBlock, node );
	});

	builders.render.addLine(
		templateProperties.data ? `root = Object.assign( ${generator.alias( 'template' )}.data(), root || {} );` : `root = root || {};`
	);

	computations.forEach( ({ key, deps }) => {
		builders.render.addLine(
			`root.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `root.${dep}` ).join( ', ' )} );`
		);
	});

	if ( generator.bindings.length ) {
		const bindings = generator.bindings.join( '\n\n' );

		builders.render.addBlock( deindent`
			var settled = false;
			var tmp;

			while ( !settled ) {
				settled = true;

				${bindings}
			}
		` );
	}

	builders.render.addBlock(
		`return \`${generator.renderCode}\`;`
	);

	// create renderCss() function
	builders.renderCss.addBlock(
		`var components = [];`
	);

	if ( generator.css ) {
		builders.renderCss.addBlock( deindent`
			components.push({
				filename: ${name}.filename,
				css: ${JSON.stringify( generator.css )},
				map: null // TODO
			});
		` );
	}

	if ( templateProperties.components ) {
		builders.renderCss.addBlock( deindent`
			var seen = {};

			function addComponent ( component ) {
				var result = component.renderCss();
				result.components.forEach( x => {
					if ( seen[ x.filename ] ) return;
					seen[ x.filename ] = true;
					components.push( x );
				});
			}
		` );

		templateProperties.components.value.properties.forEach( prop => {
			const { name } = prop.key;
			const expression = generator.importedComponents.get( name ) || `${generator.alias( 'template' )}.components.${name}`;
			builders.renderCss.addLine( `addComponent( ${expression} );` );
		});
	}

	builders.renderCss.addBlock( deindent`
		return {
			css: components.map( x => x.css ).join( '\\n' ),
			map: null,
			components
		};
	` );

	if ( hasJs ) {
		builders.main.addBlock( `[✂${parsed.js.content.start}-${parsed.js.content.end}✂]` );
	}

	builders.main.addBlock( deindent`
		var ${name} = {};

		${name}.filename = ${JSON.stringify( options.filename )};

		${name}.data = function () {
			return ${templateProperties.data ? `${generator.alias( 'template' )}.data()` : `{}`};
		};

		${name}.render = function ( root, options ) {
			${builders.render}
		};

		${name}.renderCss = function () {
			${builders.renderCss}
		};

		var escaped = {
			'"': '&quot;',
			"'": '&#39;',
			'&': '&amp;',
			'<': '&lt;',
			'>': '&gt;'
		};

		function __escape ( html ) {
			return String( html ).replace( /["'&<>]/g, match => escaped[ match ] );
		}
	` );

	const result = builders.main.toString();

	return generator.generate( result, options, { name, format } );
}
import flattenReference from '../../../utils/flattenReference.js';
import visit from '../visit.js';

export default function visitComponent ( generator, block, node ) {
	function stringify ( chunk ) {
		if ( chunk.type === 'Text' ) return chunk.data;
		if ( chunk.type === 'MustacheTag' ) {
			const { snippet } = generator.contextualise( block, chunk.expression );
			return '${__escape( ' + snippet + ')}';
		}
	}

	const attributes = [];
	const bindings = [];

	node.attributes.forEach( attribute => {
		if ( attribute.type === 'Attribute' ) {
			attributes.push( attribute );
		} else if ( attribute.type === 'Binding' ) {
			bindings.push( attribute );
		}
	});

	const props = attributes
		.map( attribute => {
			let value;

			if ( attribute.value === true ) {
				value = `true`;
			} else if ( attribute.value.length === 0 ) {
				value = `''`;
			} else if ( attribute.value.length === 1 ) {
				const chunk = attribute.value[0];
				if ( chunk.type === 'Text' ) {
					value = isNaN( chunk.data ) ? JSON.stringify( chunk.data ) : chunk.data;
				} else {
					const { snippet } = generator.contextualise( block, chunk.expression );
					value = snippet;
				}
			} else {
				value = '`' + attribute.value.map( stringify ).join( '' ) + '`';
			}

			return `${attribute.name}: ${value}`;
		})
		.concat( bindings.map( binding => {
			const { name, keypath } = flattenReference( binding.value );
			const value = block.contexts.has( name ) ? keypath : `root.${keypath}`;
			return `${binding.name}: ${value}`;
		}))
		.join( ', ' );

	const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;

	bindings.forEach( binding => {
		block.addBinding( binding, expression );
	});

	let open = `\${${expression}.render({${props}}`;

	if ( node.children.length ) {
		open += `, { yield: () => \``;
	}

	generator.append( open );

	generator.elementDepth += 1;

	node.children.forEach( child => {
		visit( generator, block, child );
	});

	generator.elementDepth -= 1;

	const close = node.children.length ? `\` })}` : ')}';
	generator.append( close );
}
import deindent from '../../../utils/deindent.js';
import getGlobals from './getGlobals.js';

export default function getIntro ( format, options, imports ) {
	if ( format === 'es' ) return '';
	if ( format === 'amd' ) return getAmdIntro( options, imports );
	if ( format === 'cjs' ) return getCjsIntro( options, imports );
	if ( format === 'iife' ) return getIifeIntro( options, imports );
	if ( format === 'umd' ) return getUmdIntro( options, imports );
	if ( format === 'eval' ) return getEvalIntro( options, imports );

	throw new Error( `Not implemented: ${format}` );
}

function getAmdIntro ( options, imports ) {
	const sourceString = imports.length ?
		`[ ${imports.map( declaration => `'${removeExtension( declaration.source.value )}'` ).join( ', ' )} ], ` :
		'';

	const id = options.amd && options.amd.id;

	return `define(${id ? ` '${id}', ` : ''}${sourceString}function (${paramString( imports )}) { 'use strict';\n\n`;
}

function getCjsIntro ( options, imports ) {
	const requireBlock = imports
		.map( declaration => `var ${declaration.name} = require( '${declaration.source.value}' );` )
		.join( '\n\n' );

	if ( requireBlock ) {
		return `'use strict';\n\n${requireBlock}\n\n`;
	}

	return `'use strict';\n\n`;
}

function getIifeIntro ( options, imports ) {
	if ( !options.name ) {
		throw new Error( `Missing required 'name' option for IIFE export` );
	}

	return `var ${options.name} = (function (${paramString( imports )}) { 'use strict';\n\n`;
}

function getUmdIntro ( options, imports ) {
	if ( !options.name ) {
		throw new Error( `Missing required 'name' option for UMD export` );
	}

	const amdId = options.amd && options.amd.id ? `'${options.amd.id}', ` : '';

	const amdDeps = imports.length ? `[${imports.map( declaration => `'${removeExtension( declaration.source.value )}'` ).join( ', ')}], ` : '';
	const cjsDeps = imports.map( declaration => `require('${declaration.source.value}')` ).join( ', ' );
	const globalDeps = getGlobals( imports, options );

	return deindent`
		(function ( global, factory ) {
			typeof exports === 'object' && typeof module !== 'undefined' ? module.exports = factory(${cjsDeps}) :
			typeof define === 'function' && define.amd ? define(${amdId}${amdDeps}factory) :
			(global.${options.name} = factory(${globalDeps}));
		}(this, (function (${paramString( imports )}) { 'use strict';` + '\n\n';
}

function getEvalIntro ( options, imports ) {
	return `(function (${paramString( imports )}) { 'use strict';\n\n`;
}

function paramString ( imports ) {
	return imports.length ? ` ${imports.map( dep => dep.name ).join( ', ' )} ` : '';
}

function removeExtension ( file ) {
	const index = file.lastIndexOf( '.' );
	return ~index ? file.slice( 0, index ) : file;
}
import * as fs from 'fs';
import * as path from 'path';
import { compile } from '../index.js';

function capitalise ( name ) {
	return name[0].toUpperCase() + name.slice( 1 );
}

require.extensions[ '.html' ] = function ( module, filename ) {
	const { code } = compile( fs.readFileSync( filename, 'utf-8' ), {
		filename,
		name: capitalise( path.basename( filename ).replace( /\.html$/, '' ) ),
		generate: 'ssr'
	});

	return module._compile( code, filename );
};
export default new Set( [ 'arguments', 'await', 'break', 'case', 'catch', 'class', 'const', 'continue', 'debugger', 'default', 'delete', 'do', 'else', 'enum', 'eval', 'export', 'extends', 'false', 'finally', 'for', 'function', 'if', 'implements', 'import', 'in', 'instanceof', 'interface', 'let', 'new', 'null', 'package', 'private', 'protected', 'public', 'return', 'static', 'super', 'switch', 'this', 'throw', 'true', 'try', 'typeof', 'var', 'void', 'while', 'with', 'yield' ] );
test/test.js

~~~

#### 5. bash

~~~
cd /testbed && cat test/runtime/index.js test/validator/index.js test/server-side-rendering/index.js test/js/index.js test/create/index.js test/helpers.js; tail -n +1 test/runtime/samples/self-reference/* test/js/samples/computed-collapsed-if/*; head -60 test/formats/index.js
~~~

**Result 5**

~~~
exit code 0, 0.1s
import spaces from '../../src/utils/spaces.js';
import assert from 'assert';
import * as path from 'path';
import * as fs from 'fs';
import * as acorn from 'acorn';
import * as babel from 'babel-core';

import { addLineNumbers, loadConfig, svelte, env, setupHtmlEqual } from '../helpers.js';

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
	before( setupHtmlEqual );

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
import * as fs from 'fs';
import assert from 'assert';
import { svelte, tryToLoadJson } from '../helpers.js';

describe( 'validate', () => {
	fs.readdirSync( 'test/validator/samples' ).forEach( dir => {
		if ( dir[0] === '.' ) return;

		// add .solo to a sample directory name to only run that test
		const solo = /\.solo/.test( dir );

		if ( solo && process.env.CI ) {
			throw new Error( 'Forgot to remove `solo: true` from test' );
		}

		( solo ? it.only : it )( dir, () => {
			const filename = `test/validator/samples/${dir}/input.html`;
			const input = fs.readFileSync( filename, 'utf-8' ).replace( /\s+$/, '' );

			try {
				const parsed = svelte.parse( input );

				const errors = [];
				const warnings = [];

				svelte.validate( parsed, inp
...[3813 characters omitted]...
urn;

		( config.skip ? it.skip : config.solo ? it.only : it )( dir, () => {
			let compiled;

			try {
				const source = fs.readFileSync( `test/runtime/samples/${dir}/main.html`, 'utf-8' );
				compiled = svelte.compile( source, { generate: 'ssr' });
			} catch ( err ) {
				if ( config.compileError ) {
					config.compileError( err );
					return;
				} else {
					throw err;
				}
			}

			const component = require( `../runtime/samples/${dir}/main.html` );
			let html;

			try {
				html = component.render( config.data );

				if ( config.html ) {
					assert.htmlEqual( html, config.html );
				}
			} catch ( err ) {
				console.log( addLineNumbers( compiled.code ) ); // eslint-disable-line no-console
				throw err;
			}
		});
	});
});
import assert from 'assert';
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
import deindent from '../../src/utils/deindent.js';
import assert from 'assert';
import { svelte } from '../helpers.js';

describe( 'create', () => {
	it( 'should return a component constructor', () => {
		const source = deindent`
			<div>{{prop}}</div>
		`;

		const component = svelte.create( source );
		assert( component instanceof Function );
	});

	it( 'should throw error when source is invalid ', done => {
		const source = deindent`
			<div>{{prop}</div>
		`;

		const component = svelte.create( source, {
			onerror: () => {
				done();
			}
		});

		assert.equal( component, undefined );
	});

	it( 'should return undefined when source is invalid ', () => {
		const source = deindent`
			<div>{{prop}</div>
		`;

		const component = svelte.create( source, {
			onerror: () => {}
		});

		assert.equal( component, undefined );
	});
});
import jsdom from 'jsdom';
import assert from 'assert';
import * as fs from 'fs';

import * as consoleGroup from 'console-group';
consoleGroup.install();

import * as sourceMapSupport from 'source-map-support';
sourceMapSupport.install();

// for coverage purposes, we need to test source files,
// but for sanity purposes, we need to test dist files
export const svelte = process.env.COVERAGE ?
	require( '../src/index.js' ) :
	require( '../compiler/svelte.js' );

export function exists ( path ) {
	try {
		fs.statSync( path );
		return true;
	} catch ( err ) {
		return false;
	}
}

export function tryToLoadJson ( file ) {
	try {
		return JSON.parse( fs.readFileSync( file ) );
	} catch ( err ) {
		if ( err.code !== 'ENOENT' ) throw err;
		return null;
	}
}

export function tryToReadFile ( file ) {
	try {
		return fs.readFileSync( file, 'utf-8' );
	} catch ( err ) {
		if ( err.code !== 'ENOENT' ) throw err;
		return null;
	}
}

export function env () {
	return new Promise( ( fulfil, reject ) => {
		jsdom.env( '<main></main>', ( err, window ) => {
			if ( err ) {
				reject( err );
			} else {
				global.document = window.document;
				fulfil( window );
			}
		});
	});
}

function cleanChildren ( node ) {
	let previous = null;

	[ ...node.childNodes ].forEach( child => {
		if ( child.nodeType === 8 ) {
			// comment
			node.removeChild( child );
			return;
		}

		if ( child.nodeType === 3 ) {
			if ( node.namespaceURI === 'http://www.w3.org/2000/svg' && node.tagName !== 'text' && node.tagName !== 'tspan' ) {
				node.removeChild( child );
			}

			child.data = child.data.replace( /\s{2,}/, '\n' );

			// text
			if ( previous && previous.nodeType === 3 ) {
				previous.data += child.data;
				previous.data = previous.data.replace( /\s{2,}/, '\n' );

				node.removeChild( child );
			}
		}

		else {
			cleanChildren( child );
		}

		previous = child;
	});

	// collapse whitespace
	if ( node.firstChild && node.firstChild.nodeType === 3 ) {
		node.firstChild.data = node.firstChild.data.replace( /^\s+/, '' );
		if ( !node.firstChild.data ) node.removeChild( node.firstChild );
	}

	if ( node.lastChild && node.lastChild.nodeType === 3 ) {
		node.lastChild.data = node.lastChild.data.replace( /\s+$/, '' );
		if ( !node.lastChild.data ) node.removeChild( node.lastChild );
	}
}

export function setupHtmlEqual () {
	return env().then( window => {
		assert.htmlEqual = ( actual, expected, message ) => {
			window.document.body.innerHTML = actual.replace( />[\s\r\n]+</g, '><' ).trim();
			cleanChildren( window.document.body, '' );
			actual = window.document.body.innerHTML;

			window.document.body.innerHTML = expected.replace( />[\s\r\n]+</g, '><' ).trim();
			cleanChildren( window.document.body, '' );
			expected = window.document.body.innerHTML;

			assert.deepEqual( actual, expected, message );
		};
	});
}

export function loadConfig ( file ) {
	try {
		const resolved = require.resolve( file );
		delete require.cache[ resolved ];
		return require( resolved ).default;
	} catch ( err ) {
		if ( err.code === 'E_NOT_FOUND' ) {
			return {};
		}

		throw err;
	}
}

export function addLineNumbers ( code ) {
	return code.split( '\n' ).map( ( line, i ) => {
		i = String( i + 1 );
		while ( i.length < 3 ) i = ` ${i}`;

		return `${i}: ${line.replace( /^\t+/, match => match.split( '\t' ).join( '    ' ) )}`;
	}).join( '\n' );
}
==> test/runtime/samples/self-reference/_config.js <==
export default {
	// solo: true,

	data: {
		depth: 5
	},

	html: `
		<span>5</span>
		<span>4</span>
		<span>3</span>
		<span>2</span>
		<span>1</span>
		<span>0</span>
	`
};
==> test/runtime/samples/self-reference/main.html <==
<span>{{depth}}</span>
{{#if depth > 0}}
	<:Self depth='{{depth - 1}}'/>
{{/if}}
==> test/js/samples/computed-collapsed-if/expected.js <==
import { assign, differs, dispatchObservers, noop, proto } from "svelte/shared.js";

function recompute ( state, newState, oldState, isInitial ) {
	if ( isInitial || ( 'x' in newState && differs( state.x, oldState.x ) ) ) {
		state.a = newState.a = template.computed.a( state.x );
		state.b = newState.b = template.computed.b( state.x );
	}
}

var template = (function () {
	return {
		computed: {
			a: x => x * 2,
			b: x => x * 3
		}
	};
}());

function create_main_fragment ( root, component ) {


	return {
		mount: noop,

		update: noop,

		destroy: noop
	};
}

function SvelteComponent ( options ) {
	options = options || {};
	this._state = options.data || {};
	recompute( this._state, this._state, {}, true );

	this._observers = {
		pre: Object.create( null ),
		post: Object.create( null )
	};

	this._handlers = Object.create( null );

	this._root = options._root;
	this._yield = options._yield;

	this._torndown = false;

	this._fragment = create_main_fragment( this._state, this );
	if ( options.target ) this._fragment.mount( options.target, null );
}

assign( SvelteComponent.prototype, proto );

SvelteComponent.prototype._set = function _set ( newState ) {
	var oldState = this._state;
	this._state = assign( {}, oldState, newState );
	recompute( this._state, newState, oldState, false )

	dispatchObservers( this, this._observers.pre, newState, oldState );
	if ( this._fragment ) this._fragment.update( newState, this._state );
	dispatchObservers( this, this._observers.post, newState, oldState );
};

SvelteComponent.prototype.teardown = SvelteComponent.prototype.destroy = function destroy ( detach ) {
	this.fire( 'destroy' );

	this._fragment.destroy( detach !== false );
	this._fragment = null;

	this._state = {};
	this._torndown = true;
};

export default SvelteComponent;
==> test/js/samples/computed-collapsed-if/input.html <==
<script>
	export default {
		computed: {
			a: x => x * 2,
			b: x => x * 3
		}
	};
</script>import deindent from '../../src/utils/deindent.js';
import assert from 'assert';
import { svelte, env, setupHtmlEqual } from '../helpers.js';

function testAmd ( code, expectedId, dependencies, html ) {
	const fn = new Function( 'define', code );

	return env().then( window => {
		function define ( id, deps, factory ) {
			assert.equal( id, expectedId );
			assert.deepEqual( deps, Object.keys( dependencies ) );

			const SvelteComponent = factory( ...Object.keys( dependencies ).map( key => dependencies[ key ] ) );

			const main = window.document.body.querySelector( 'main' );
			const component = new SvelteComponent({ target: main });

			assert.htmlEqual( main.innerHTML, html );

			component.destroy();
		}

		define.amd = true;

		fn( define );
	});
}

function testCjs ( code, dependencyById, html ) {
	const fn = new Function( 'module', 'exports', 'require', code );

	return env().then( window => {
		const module = { exports: {} };
		const require = id => {
			return dependencyById[ id ];
		};

		fn( module, module.exports, require );

		const SvelteComponent = module.exports;

		const main = window.document.body.querySelector( 'main' );
		const component = new SvelteComponent({ target: main });

		assert.htmlEqual( main.innerHTML, html );

		component.destroy();
	});
}

function testIife ( code, name, globals, html ) {
	const fn = new Function( Object.keys( globals ), `${code}\n\nreturn ${name};` );

	return env().then( window => {
		const SvelteComponent = fn( ...Object.keys( globals ).map( key => globals[ key ] ) );

		const main = window.document.body.querySelector( 'main' );
		const component = new SvelteComponent({ target: main });

		assert.htmlEqual( main.innerHTML, html );

~~~

#### 6. bash

~~~
cd /testbed && head -30 CHANGELOG.md; git log --stat -5 -- test/generator test/runtime | head -120; ls test/runtime/samples | grep -i "deconf\|name\|class"
~~~

**Result 6**

~~~
exit code 0, 0.2s
# Svelte changelog

## 1.13.7

* Fix observers — `defer: true` now triggers callback after DOM is updated ([#441](https://github.com/sveltejs/svelte/issues/441))
* Handle empty `computed` property ([#452](https://github.com/sveltejs/svelte/issues/452))
* Correctly bind one-way `<select>` value attributes with objects ([#423](https://github.com/sveltejs/svelte/issues/423))
* Hoist event handlers inside each blocks, where possible ([#456](https://github.com/sveltejs/svelte/pull/456))
* Don't bind event handler callbacks ([#433](https://github.com/sveltejs/svelte/issues/433))
* Internal refactoring and neater code generation ([#453](https://github.com/sveltejs/svelte/pull/453))

## 1.13.6

* Use `assign` helper instead of `Object.assign` for better performance and legacy compatibility ([#431](https://github.com/sveltejs/svelte/issues/431))
* Improved code generation ([#419](https://github.com/sveltejs/svelte/issues/419)), ([#440](https://github.com/sveltejs/svelte/issues/440)), ([#442](https://github.com/sveltejs/svelte/issues/442))

## 1.13.5

* Read `range` and `number` input values as numbers ([#436](https://github.com/sveltejs/svelte/issues/436))
* Better error for `bind:value='{{foo}}'` ([#437](https://github.com/sveltejs/svelte/issues/437))

## 1.13.4

* Prevent unclosed `<script>` tag causing infinite loop ([#435](https://github.com/sveltejs/svelte/pull/435))

## 1.13.3

* Correctly handle `{{true}}`, `{{false}}` and `{{null}}` ([#424](https://github.com/sveltejs/svelte/issues/424))
* Update `<select>` value attributes correctly ([#423](https://github.com/sveltejs/svelte/issues/423))
* Bind custom event handler callbacks ([#428](https://github.com/sveltejs/svelte/issues/428))
commit 182a04e8fc0a73fede64410613190a781b77ea07
Author: [author removed]
Date:   Mon Apr 10 14:54:19 2017 -0400

    dont create whitespace nodes inside elements like <select> (#189)

 test/runtime/samples/select-no-whitespace/_config.js | 6 ++++++
 test/runtime/samples/select-no-whitespace/main.html  | 5 +++++
 2 files changed, 11 insertions(+)

commit 93e51d6ef3bccc5a3948fc5f0dcfdde9d1f413ca
Author: [author removed]
Date:   Mon Apr 10 13:50:12 2017 -0400

    correctly bind one-way select value attributes (#423)

 .../samples/select-one-way-bind-object/_config.js  | 24 ++++++++++++++++++++++
 .../samples/select-one-way-bind-object/main.html   |  4 ++++
 2 files changed, 28 insertions(+)

commit 1e2c8593f2b8cf1a178784953d0d6ce52af84f18
Author: [author removed]
Date:   Mon Apr 10 11:26:06 2017 -0400

    hoist some event handlers, rewrite non-hoisted ones to avoid binding

 .../samples/event-handler-custom-each/_config.js   | 32 ++++++++++++++++++++
 .../samples/event-handler-custom-each/main.html    | 34 ++++++++++++++++++++++
 test/runtime/samples/event-handler-each/_config.js | 32 ++++++++++++++++++++
 test/runtime/samples/event-handler-each/main.html  |  5 ++++
 test/runtime/samples/event-handler/_config.js      | 14 +++++++--
 5 files changed, 114 insertions(+), 3 deletions(-)

commit 731f09d17314d5b5c489a5937f53b13d90d7f12c
Merge: 67967b1 35113bd
Author: [author removed]
Date:   Sat Apr 8 17:26:07 2017 -0400

    Merge branch 'master' into refactor

commit 35113bdee1e0c0d04768c2b8d9766628f0296610
Merge: 6802f43 7219202
Author: [author removed]
Date:   Sat Apr 8 17:25:24 2017 -0400

    Merge pull request #448 from sveltejs/gh-441

    reverse pre and post to fix deferred observers
deconflict-builtins
deconflict-contexts
deconflict-non-helpers
deconflict-template-1
deconflict-template-2
imported-renamed-components
names-deconflicted
names-deconflicted-nested
svg-child-component-declared-namespace
svg-child-component-declared-namespace-shorthand
svg-class
svg-each-block-namespace

~~~

#### 7. bash

~~~
cd /testbed && sed -n 85,420p src/generators/Generator.js; cat src/generators/shared/utils/getOutro.js
~~~

**Result 7**

~~~
exit code 0, 0.1s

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
		}

		parts.forEach( str => {
			const chunk = str.replace( pattern, '' );
			if ( chunk ) addString( chunk );

			const match = pattern.exec( str );

			const snippet = this.code.snip( +match[1], +match[2] );

			compiled.addSource({
				filename,
				content: snippet
			});
		});

		addString( finalChunk );
		addString( '\n\n' + getOutro( format, name, options, this.imports ) );

		return {
			code: compiled.toString(),
			map: compiled.generateMap({ includeContent: true, file: options.outputFilename }),
			css: this.css
		};
	}

	getUniqueName ( name ) {
		let alias = name;
		for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ); alias = `${name}_${i++}` );
		this._usedNames.add( alias );
		return alias;
	}

	getUniqueNameMaker ( params ) {
		const localUsedNames = new Set( params );
		return name => {
			let alias = name;
			for ( let i = 1; reservedNames.has( alias ) || this.importedNames.has( alias ) || this._usedNames.has( alias ) || localUsedNames.has( alias ); alias = `${name}_${i++}` );
			localUsedNames.add( alias );
			return alias;
		};
	}

	parseJs ( ssr ) {
		const { source } = this;
		const { js } = this.parsed;

		const imports = this.imports;
		const computations = [];
		const templateProperties = {};

		let namespace = null;
		let hasJs = !!js;

		if ( js ) {
			this.addSourcemapLocations( js.content );
			const body = js.content.body.slice(); // slice, because we're going to be mutating the original

			// imports need to be hoisted out of the IIFE
			for ( let i = 0; i < body.length; i += 1 ) {
				const node = body[i];
				if ( node.type === 'ImportDeclaration' ) {
					removeNode( this.code, js.content, node );
					imports.push( node );

					node.specifiers.forEach( specifier => {
						this.importedNames.add( specifier.local.name );
					});
				}
			}

			const defaultExport = body.find( node => node.type === 'ExportDefaultDeclaration' );

			if ( defaultExport ) {
				defaultExport.declaration.properties.forEach( prop => {
					templateProperties[ prop.key.name ] = prop;
				});
			}

			[ 'helpers', 'events', 'components' ].forEach( key => {
				if ( templateProperties[ key ] ) {
					templateProperties[ key ].value.properties.forEach( prop => {
						this[ key ].add( prop.key.name );
					});
				}
			});

			if ( templateProperties.computed ) {
				const dependencies = new Map();

				templateProperties.computed.value.properties.forEach( prop => {
					const key = prop.key.name;
					const value = prop.value;

					const deps = value.params.map( param => param.type === 'AssignmentPattern' ? param.left.name : param.name );
					dependencies.set( key, deps );
				});

				const visited = new Set();

				function visit ( key ) {
					if ( !dependencies.has( key ) ) return; // not a computation

					if ( visited.has( key ) ) return;
					visited.add( key );

					const deps = dependencies.get( key );
					deps.forEach( visit );

					computations.push({ key, deps });
				}

				templateProperties.computed.value.properties.forEach( prop => visit( prop.key.name ) );
			}

			if ( templateProperties.namespace ) {
				const ns = templateProperties.namespace.value.value;
				namespace = namespaces[ ns ] || ns;

				removeObjectKey( this.code, defaultExport.declaration, 'namespace' );
			}

			if ( templateProperties.components ) {
				let hasNonImportedComponent = false;
				templateProperties.components.value.properties.forEach( property => {
					const key = property.key.name;
					const value = source.slice( property.value.start, property.value.end );
					if ( this.importedNames.has( value ) ) {
						this.importedComponents.set( key, value );
					} else {
						hasNonImportedComponent = true;
					}
				});
				if ( hasNonImportedComponent ) {
					// remove the specific components that were imported, as we'll refer to them directly
					Array.from( this.importedComponents.keys() ).forEach( key => {
						removeObjectKey( this.code, templateProperties.components.value, key );
					});
				} else {
					// remove the entire components portion of the export
					removeObjectKey( this.code, defaultExport.declaration, 'components' );
				}
			}

			// Remove these after version 2
			if ( templateProperties.onrender ) {
				const { key } = templateProperties.onrender;
				this.code.overwrite( key.start, key.end, 'oncreate', true );
				templateProperties.oncreate = templateProperties.onrender;
			}

			if ( templateProperties.onteardown ) {
				const { key } = templateProperties.onteardown;
				this.code.overwrite( key.start, key.end, 'ondestroy', true );
				templateProperties.ondestroy = templateProperties.onteardown;
			}

			// in an SSR context, we don't need to include events, methods, oncreate or ondestroy
			if ( ssr ) {
				if ( templateProperties.oncreate ) removeNode( this.code, defaultExport.declaration, templateProperties.oncreate );
				if ( templateProperties.ondestroy ) removeNode( this.code, defaultExport.declaration, templateProperties.ondestroy );
				if ( templateProperties.methods ) removeNode( this.code, defaultExport.declaration, templateProperties.methods );
				if ( templateProperties.events ) removeNode( this.code, defaultExport.declaration, templateProperties.events );
			}

			// now that we've analysed the default export, we can determine whether or not we need to keep it
			let hasDefaultExport = !!defaultExport;
			if ( defaultExport && defaultExport.declaration.properties.length === 0 ) {
				hasDefaultExport = false;
				removeNode( this.code, js.content, defaultExport );
			}

			// if we do need to keep it, then we need to generate a return statement
			if ( hasDefaultExport ) {
				const finalNode = body[ body.length - 1 ];
				if ( defaultExport === finalNode ) {
					// export is last property, we can just return it
					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `return ` );
				} else {
					const { declarations } = annotateWithScopes( js );
					let template = 'template';
					for ( let i = 1; declarations.has( template ); template = `template_${i++}` );

					this.code.overwrite( defaultExport.start, defaultExport.declaration.start, `var ${template} = ` );

					let i = defaultExport.start;
					while ( /\s/.test( source[ i - 1 ] ) ) i--;

					const indentation = source.slice( i, defaultExport.start );
					this.code.appendLeft( finalNode.end, `\n\n${indentation}return ${template};` );
				}
			}

			// user code gets wrapped in an IIFE
			if ( js.content.body.length ) {
				const prefix = hasDefaultExport ? `var ${this.alias( 'template' )} = (function () {` : `(function () {`;
				this.code.prependRight( js.content.start, prefix ).appendLeft( js.content.end, '}());' );
			}

			// if there's no need to include user code, remove it altogether
			else {
				this.code.remove( js.content.start, js.content.end );
				hasJs = false;
			}
		}

		return {
import getGlobals from './getGlobals.js';

export default function getOutro ( format, name, options, imports ) {
	if ( format === 'es' ) {
		return `export default ${name};`;
	}

	if ( format === 'amd' ) {
		return `return ${name};\n\n});`;
	}

	if ( format === 'cjs' ) {
		return `module.exports = ${name};`;
	}

	if ( format === 'iife' ) {
		const globals = getGlobals( imports, options );
		return `return ${name};\n\n}(${globals.join( ', ' )}));`;
	}

	if ( format === 'eval' ) {
		const globals = getGlobals( imports, options );
		return `return ${name};\n\n}(${globals.join( ', ' )}));`;
	}

	if ( format === 'umd' ) {
		return `return ${name};\n\n})));`;
	}

	throw new Error( `Not implemented: ${format}` );
}

~~~

#### 8. bash

~~~
cd /testbed && sed -n 85,215p src/generators/dom/visitors/Component/Component.js; sed -n 160,260p src/generators/dom/visitors/EachBlock.js; grep -rn "root\b" src/generators --include=*.js | grep -v "_root" | head -60; cat src/generators/server-side-rendering/visitors/EachBlock.js src/generators/server-side-rendering/Block.js
~~~

**Result 8**

~~~
exit code 0, 0.2s
			const indexName = block.indexNames.get( contextName );

			return `${name}._context.${listName} = ${listName};\n${name}._context.${indexName} = ${indexName};`;
		}).join( '\n' );

		local.create.addBlock( deindent`
			${name}._context = {
				${initialProps}
			};
		` );

		local.update.addBlock( updates );
	}

	const componentInitProperties = [
		`target: ${!isToplevel ? state.parentNode: 'null'}`,
		`_root: ${block.component}._root || ${block.component}`
	];

	// Component has children, put them in a separate {{yield}} block
	if ( hasChildren ) {
		const params = block.params.join( ', ' );

		const childBlock = block.child({
			name: generator.getUniqueName( `create_${name}_yield_fragment` ) // TODO should getUniqueName happen inside Fragment? probably
		});

		node.children.forEach( child => {
			visit( generator, childBlock, childState, child );
		});

		const yieldFragment = block.getUniqueName( `${name}_yield_fragment` );

		block.builders.create.addLine(
			`var ${yieldFragment} = ${childBlock.name}( ${params}, ${block.component} );`
		);

		block.builders.update.addLine(
			`${yieldFragment}.update( changed, ${params} );`
		);

		componentInitProperties.push( `_yield: ${yieldFragment}`);

		generator.addBlock( childBlock );
	}

	const statements = [];

	if ( local.staticAttributes.length || local.dynamicAttributes.length || local.bindings.length ) {
		const initialProps = local.staticAttributes
			.concat( local.dynamicAttributes )
			.map( attribute => `${attribute.name}: ${attribute.value}` );

		const initialPropString = stringifyProps( initialProps );

		if ( local.bindings.length ) {
			const initialData = block.getUniqueName( `${name}_initial_data` );

			statements.push( `var ${name}_initial_data = ${initialPropString};` );

			local.bindings.forEach( binding => {
				statements.push( `if ( ${binding.prop} in ${binding.obj} ) ${initialData}.${binding.name} = ${binding.value};` );
			});

			componentInitProperties.push( `data: ${initialData}` );
		} else if ( initialProps.length ) {
			componentInitProperties.push( `data: ${initialPropString}` );
		}
	}

	const expression = node.name === ':Self' ? generator.name : generator.importedComponents.get( node.name ) || `${generator.alias( 'template' )}.components.${node.name}`;

	local.create.addBlockAtStart( deindent`
		${statements.join( '\n' )}
		var ${name} = new ${expression}({
			${componentInitProperties.join(',\n')}
		});
	` );

	if ( isToplevel ) {
		block.builders.mount.addLine( `${name}._fragment.mount( target, anchor );` );
	}

	if ( local.dynamicAttributes.length ) {
		const updates = local.dynamicAttributes.map( attribute => {
			if ( attribute.dependencies.length ) {
				return deindent`
					if ( ${attribute.dependencies.map( dependency => `'${dependency}' in changed` ).join( '||' )} ) ${name}_changes.${attribute.name} = ${attribute.value};
				`;
			}

			// TODO this is an odd situation to encounter – I *think* it should only happen with
			// each block indices, in which case it may be possible to optimise this
			return `${name}_changes.${attribute.name} = ${attribute.value};`;
		});

		local.update.addBlock( deindent`
			var ${name}_changes = {};

			${updates.join( '\n' )}

			if ( Object.keys( ${name}_changes ).length ) ${name}.set( ${name}_changes );
		` );
	}

	block.builders.destroy.addLine( `${name}.destroy( ${isToplevel ? 'detach' : 'false'} );` );

	block.builders.create.addBlock( local.create );
	if ( !local.update.isEmpty() ) block.builders.update.addBlock( local.update );
}		block.builders.destroy.addBlock( deindent`
			if ( ${elseName} ) {
				${elseName}.destroy( ${isToplevel ? 'detach' : 'false'} );
			}
		` );
	}

	const indexNames = new Map( block.indexNames );
	const indexName = node.index || block.getUniqueName( `${node.context}_index` );
	indexNames.set( node.context, indexName );

	const listNames = new Map( block.listNames );
	listNames.set( node.context, listName );

	const context = generator.getUniqueName( node.context );
	const contexts = new Map( block.contexts );
	contexts.set( node.context, context );

	const indexes = new Map( block.indexes );
	if ( node.index ) indexes.set( indexName, node.context );

	const contextDependencies = new Map( block.contextDependencies );
	contextDependencies.set( node.context, dependencies );

	const childBlock = block.child({
		name: renderer,
		expression: node.expression,
		context: node.context,
		key: node.key,

		contextDependencies,
		contexts,
		indexes,

		indexNames,
		listNames,
		params: block.params.concat( listName, context, indexName )
	});

	const childState = Object.assign( {}, state, {
		parentNode: null,
		inEachBlock: true
	});

	node.children.forEach( child => {
		visit( generator, childBlock, childState, child );
	});

	generator.addBlock( childBlock );

	if ( node.else ) {
		const childBlock = block.child({
			name: renderElse
		});

		node.else.children.forEach( child => {
			visit( generator, childBlock, childState, child );
		});

		generator.addBlock( childBlock );
	}
}src/generators/server-side-rendering/Block.js:10:		const conditions = [ `!( '${binding.name}' in root )`].concat( // TODO handle contextual bindings...
src/generators/server-side-rendering/Block.js:20:					root.${binding.name} = tmp.${keypath};
src/generators/server-side-rendering/index.js:47:		templateProperties.data ? `root = Object.assign( ${generator.alias( 'template' )}.data(), root || {} );` : `root = root || {};`
src/generators/server-side-rendering/index.js:52:			`root.${key} = ${generator.alias( 'template' )}.computed.${key}( ${deps.map( dep => `root.${dep}` ).join( ', ' )} );`
src/generators/server-side-rendering/index.js:132:		${name}.render = function ( root, options ) {
src/generators/server-side-rendering/visitors/Component.js:48:			const value = block.contexts.has( name ) ? keypath : `root.${keypath}`;
src/generators/Generator.js:105:							// this is true for 'reserved' names like `root` and `component`
src/generators/Generator.js:128:							code.prependRight( node.start, `( '${name}' in root ? root.` );
src/generators/Generator.js:131:							code.prependRight( node.start, `root.` );
src/generators/Generator.js:135:						if ( !~usedContexts.indexOf( 'root' ) ) usedContexts.push( 'root' );
src/generators/dom/index.js:43:	const getUniqueName = generator.getUniqueNameMaker( [ 'root' ] );
src/generators/dom/index.js:56:		params: [ 'root' ],
src/generators/dom/visitors/Component/Component.js:73:			if ( contextName === 'root' ) return `root: root`;
src/generators/dom/visitors/Component/Component.js:82:			if ( contextName === 'root' ) return `${name}._context.root = root;`;
src/generators/dom/visitors/Component/EventHandler.js:20:		if ( name === 'root' ) return 'var root = this._context.root;';
src/generators/dom/visitors/Component/Binding.js:27:		obj = 'root';
src/generators/dom/visitors/Element/Element.js:94:			if ( contextName === 'root' ) return;
src/generators/dom/visitors/Element/EventHandler.js:33:		if ( name === 'root' ) {
src/generators/dom/visitors/Element/EventHandler.js:35:			return 'var root = component.get();';
import visit from '../visit.js';

export default function visitEachBlock ( generator, block, node ) {
	const { dependencies, snippet } = generator.contextualise( block, node.expression );

	const open = `\${ ${snippet}.map( ${ node.index ? `( ${node.context}, ${node.index} )` : node.context} => \``;
	generator.append( open );

	// TODO should this be the generator's job? It's duplicated between
	// here and the equivalent DOM compiler visitor
	const contexts = new Map( block.contexts );
	contexts.set( node.context, node.context );

	const indexes = new Map( block.indexes );
	if ( node.index ) indexes.set( node.index, node.context );

	const contextDependencies = new Map( block.contextDependencies );
	contextDependencies.set( node.context, dependencies );

	const childBlock = block.child({
		contexts,
		indexes,
		contextDependencies
	});

	node.children.forEach( child => {
		visit( generator, childBlock, child );
	});

	const close = `\` ).join( '' )}`;
	generator.append( close );
}import deindent from '../../utils/deindent.js';
import flattenReference from '../../utils/flattenReference.js';

export default class Block {
	constructor ( options ) {
		Object.assign( this, options );
	}

	addBinding ( binding, name ) {
		const conditions = [ `!( '${binding.name}' in root )`].concat( // TODO handle contextual bindings...
			this.conditions.map( c => `(${c})` )
		);

		const { keypath } = flattenReference( binding.value );

		this.generator.bindings.push( deindent`
			if ( ${conditions.join( '&&' )} ) {
				tmp = ${name}.data();
				if ( '${keypath}' in tmp ) {
					root.${binding.name} = tmp.${keypath};
					settled = false;
				}
			}
		` );
	}

	child ( options ) {
		return new Block( Object.assign( {}, this, options, { parent: this } ) );
	}
}
~~~

#### 9. bash

~~~
{
 "command": "cd /testbed && sed -n 20,70p test/validator/index.js; sed -n 1,110p test/server-side-rendering/index.js; sed -n 60,400p test/formats/index.js; for d in names-deconflicted deconflict-template-1 deconflict-builtins; do tail -n +1 test/runtime/samples/$d/*; done; npm run build 2>&1 | tail -15; npx mocha --opts mocha.opts 2>&1 | tail -40",
 "timeout_s": 300
}
~~~

**Result 9**

~~~
exit code 0, 16.2s
			try {
				const parsed = svelte.parse( input );

				const errors = [];
				const warnings = [];

				svelte.validate( parsed, input, {
					onerror ( error ) {
						errors.push({
							message: error.message,
							pos: error.pos,
							loc: error.loc
						});
					},

					onwarn ( warning ) {
						warnings.push({
							message: warning.message,
							pos: warning.pos,
							loc: warning.loc
						});
					}
				});

				const expectedErrors = tryToLoadJson( `test/validator/samples/${dir}/errors.json` ) || [];
				const expectedWarnings = tryToLoadJson( `test/validator/samples/${dir}/warnings.json` ) || [];

				assert.deepEqual( errors, expectedErrors );
				assert.deepEqual( warnings, expectedWarnings );
			} catch ( err ) {
				if ( err.name !== 'ParseError' ) throw err;

				try {
					const expected = require( `./samples/${dir}/errors.json` )[0];

					assert.equal( err.message, expected.message );
					assert.deepEqual( err.loc, expected.loc );
					assert.equal( err.pos, expected.pos );
				} catch ( err2 ) {
					throw err2.code === 'MODULE_NOT_FOUND' ? err : err2;
				}
			}
		});
	});

	it( 'errors if options.name is illegal', () => {
		assert.throws( () => {
			svelte.compile( '<div></div>', {
				name: 'not.valid'
			});
		}, /options\.name must be a valid identifier/ );
import assert from 'assert';
import * as fs from 'fs';
import * as path from 'path';

import { addLineNumbers, loadConfig, setupHtmlEqual, svelte, tryToLoadJson } from '../helpers.js';

function tryToReadFile ( file ) {
	try {
		return fs.readFileSync( file, 'utf-8' );
	} catch ( err ) {
		if ( err.code !== 'ENOENT' ) throw err;
		return null;
	}
}

function capitalize ( str ) {
	return str[0].toUpperCase() + str.slice( 1 );
}

describe( 'ssr', () => {
	before( () => {
		require( process.env.COVERAGE ?
			'../../src/server-side-rendering/register.js' :
			'../../ssr/register' );

		return setupHtmlEqual();
	});

	fs.readdirSync( 'test/server-side-rendering/samples' ).forEach( dir => {
		if ( dir[0] === '.' ) return;

		// add .solo to a sample directory name to only run that test, or
		// .show to always show the output. or both
		const solo = /\.solo/.test( dir );
		let show = /\.show/.test( dir );

		if ( solo && process.env.CI ) {
			throw new Error( 'Forgot to remove `solo: true` from test' );
		}

		( solo ? it.only : it )( dir, () => {
			dir = path.resolve( 'test/server-side-rendering/samples', dir );
			const component = require( `${dir}/main.html` );

			const expectedHtml = tryToReadFile( `${dir}/_expected.html` );
			const expectedCss = tryToReadFile( `${dir}/_expected.css` ) || '';

			const data = tryToLoadJson( `${dir}/data.json` );
			let html;
			let css;
			let error;

			try {
				html = component.render( data );
				css = component.renderCss().css;
			} catch ( e ) {
				show = true;
				error = e;
			}

			if ( show ) {
				fs.readdirSync( dir ).forEach( file => {
					if ( file[0] === '_' ) return;
					const source = fs.readFileSync( `${dir}/${file}`, 'utf-8' );
					const name = capitalize( file.slice( 0, -path.extname( file ).length ) );
					const { code } = svelte.compile( source, { generate: 'ssr', name });
					console.group( file );
					console.log( addLineNumbers( code ) );
					console.groupEnd();
				});
			}

			if ( error ) throw error;

			fs.writeFileSync( `${dir}/_actual.html`, html );
			if ( css ) fs.writeFileSync( `${dir}/_actual.css`, css );

			assert.htmlEqual( html, expectedHtml );
			assert.equal( css.replace( /^\s+/gm, '' ), expectedCss.replace( /^\s+/gm, '' ) );
		});
	});

	// duplicate client-side tests, as far as possible
	fs.readdirSync( 'test/runtime/samples' ).forEach( dir => {
		if ( dir[0] === '.' ) return;

		const config = loadConfig( `./runtime/samples/${dir}/_config.js` );

		if ( config.solo && process.env.CI ) {
			throw new Error( 'Forgot to remove `solo: true` from test' );
		}

		if ( config['skip-ssr'] ) return;

		( config.skip ? it.skip : config.solo ? it.only : it )( dir, () => {
			let compiled;

			try {
				const source = fs.readFileSync( `test/runtime/samples/${dir}/main.html`, 'utf-8' );
				compiled = svelte.compile( source, { generate: 'ssr' });
			} catch ( err ) {
				if ( config.compileError ) {
					config.compileError( err );
					return;
				} else {
					throw err;
				}
			}

			const component = require( `../runtime/samples/${dir}/main.html` );
		assert.htmlEqual( main.innerHTML, html );

		component.destroy();
	});
}

function testEval ( code, name, globals, html ) {
	const fn = new Function( Object.keys( globals ), `return ${code};` );

	return env().then( window => {
		const SvelteComponent = fn( ...Object.keys( globals ).map( key => globals[ key ] ) );

		const main = window.document.body.querySelector( 'main' );
		const component = new SvelteComponent({ target: main });

		assert.htmlEqual( main.innerHTML, html );

		component.destroy();
	});
}

describe( 'formats', () => {
	before( setupHtmlEqual );

	describe( 'amd', () => {
		it( 'generates an AMD module', () => {
			const source = deindent`
				<div>{{answer}}</div>

				<script>
					import answer from 'answer';

					export default {
						data () {
							return { answer };
						}
					};
				</script>
			`;

			const { code } = svelte.compile( source, {
				format: 'amd',
				amd: { id: 'foo' }
			});

			return testAmd( code, 'foo', { answer: 42 }, `<div>42</div>` );
		});
	});

	describe( 'cjs', () => {
		it( 'generates a CommonJS module', () => {
			const source = deindent`
				<div>{{answer}}</div>

				<script>
					import answer from 'answer';

					export default {
						data () {
							return { answer };
						}
					};
				</script>
			`;

			const { code } = svelte.compile( source, {
				format: 'cjs'
			});

			return testCjs( code, { answer: 42 }, `<div>42</div>` );
		});
	});

	describe( 'iife', () => {
		it( 'generates a self-executing script', () => {
			const source = deindent`
				<div>{{answer}}</div>

				<script>
					import answer from 'answer';

					export default {
						data () {
							return { answer };
						}
					};
				</script>
			`;

			const { code } = svelte.compile( source, {
				format: 'iife',
				name: 'Foo',
				globals: {
					answer: 'answer'
				}
			});

			return testIife( code, 'Foo', { answer: 42 }, `<div>42</div>` );
		});
	});

	describe( 'umd', () => {
		it( 'generates a UMD build', () => {
			const source = deindent`
				<div>{{answer}}</div>

				<script>
					import answer from 'answer';

					export default {
						data () {
							return { answer };
						}
					};
				</script>
			`;

			const { code } = svelte.compile( source, {
				format: 'umd',
				name: 'Foo',
				globals: {
					answer: 'answer'
				},
				amd: {
					id: 'foo'
				}
			});

			return testAmd( code, 'foo', { answer: 42 }, `<div>42</div>` )
				.then( () => testCjs( code, { answer: 42 }, `<div>42</div>` ) )
				.then( () => testIife( code, 'Foo', { answer: 42 }, `<div>42</div>` ) );
		});
	});

	describe( 'eval', () => {
		it( 'generates a self-executing script that returns the component on eval', () => {
			const source = deindent`
				<div>{{answer}}</div>

				<script>
					import answer from 'answer';

					export default {
						data () {
							return { answer };
						}
					};
				</script>
			`;

			const { code } = svelte.compile( source, {
				format: 'eval',
				globals: {
					answer: 'answer'
				}
			});

			return testEval( code, 'Foo', { answer: 42 }, `<div>42</div>` );
		});
	});
});
==> test/runtime/samples/names-deconflicted/Widget.html <==
<p>{{index + 1}}: {{widget.name}}</p>

==> test/runtime/samples/names-deconflicted/_config.js <==
export default {
	html: `<p>1: foo</p><p>2: bar</p><p>3: baz</p>`,

	test ( assert, component, target ) {
		component.set({
			widgets: [
				{ name: 'bish' },
				{ name: 'bosh' }
			]
		});

		assert.htmlEqual( target.innerHTML, `<p>1: bish</p><p>2: bosh</p>` );
	}
};

==> test/runtime/samples/names-deconflicted/main.html <==
{{#each widgets as widget, i}}
	<Widget widget='{{widget}}' index='{{i}}'/>
{{/each}}

<script>
	import Widget from './Widget.html';

	export default {
		data () {
			return {
				widgets: [
					{ name: 'foo' },
					{ name: 'bar' },
					{ name: 'baz' }
				]
			};
		},

		components: { Widget }
	};
</script>
==> test/runtime/samples/deconflict-template-1/_config.js <==
export default {
	html: `template`
};

==> test/runtime/samples/deconflict-template-1/main.html <==
{{value}}

<script>
	import template from './module.js';

	export default {
		data() {
			return {
				value: template
			};
		}
	};
</script>

==> test/runtime/samples/deconflict-template-1/module.js <==
export default 'template';
==> test/runtime/samples/deconflict-builtins/_config.js <==
export default {
	html: `<span>got</span>`,

	test ( assert, component ) {
		assert.equal( component.get( 'foo' ), 'got' );
		component.destroy();
	}
};
==> test/runtime/samples/deconflict-builtins/get.js <==
export default function get () {
	return 'got';
}
==> test/runtime/samples/deconflict-builtins/main.html <==
<span>{{foo}}</span>

<script>
	import get from './get.js';

	export default {
		data () {
			return {
				foo: get()
			};
		}
	};
</script>> svelte@1.13.7 build
> npm run build:main && npm run build:shared && npm run build:ssr


> svelte@1.13.7 build:main
> rollup -c rollup/rollup.config.main.js


> svelte@1.13.7 build:shared
> rollup -c rollup/rollup.config.shared.js


> svelte@1.13.7 build:ssr
> rollup -c rollup/rollup.config.ssr.js

  3) runtime shared helpers window-binding-resize:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>1024x768</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  4) runtime shared helpers window-event:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>undefinedxundefined</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)




~~~

**Solver note**

~~~
The four existing failures all involve `window` and are unrelated to this issue. Next I'm writing tests for the issue's component and for name clashes, covering both the DOM and SSR generators.


~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/self-reference-lowercase-name/main.html",
 "content": "<h1>{{heading}}</h1>\n{{#if subheading}}\n<:Self heading=\"{{subheading}}\" />\n{{/if}}\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/self-reference-lowercase-name/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/self-reference-lowercase-name/_config.js",
 "content": "export default {\n\tcompileOptions: {\n\t\tname: 'component'\n\t},\n\n\tdata: {\n\t\theading: 'one',\n\t\tsubheading: 'two'\n\t},\n\n\thtml: `<h1>one</h1><h1>two</h1>`,\n\n\ttest ( assert, component, target ) {\n\t\tcomponent.set({ subheading: 'three' });\n\t\tassert.htmlEqual( target.innerHTML, `<h1>one</h1><h1>three</h1>` );\n\n\t\tcomponent.set({ subheading: null });\n\t\tassert.htmlEqual( target.innerHTML, `<h1>one</h1>` );\n\n\t\tcomponent.destroy();\n\t\tassert.equal( target.innerHTML, '' );\n\t}\n};\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/self-reference-lowercase-name/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/self-reference-lowercase-name-each/main.html",
 "content": "<button on:click='set({ name: name + \"!\" })'>{{name}}</button>\n{{#each children as folder, i}}\n\t<:Self name='{{i}}{{folder.name}}' children='{{folder.children}}'/>\n{{/each}}\n\n<script>\n\texport default {\n\t\tdata () {\n\t\t\treturn { children: [] };\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/self-reference-lowercase-name-each/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "/testbed/test/runtime/samples/self-reference-lowercase-name-each/_config.js",
 "content": "export default {\n\tcompileOptions: {\n\t\tname: 'folder'\n\t},\n\n\tdata: {\n\t\tname: 'a',\n\t\tchildren: [\n\t\t\t{ name: 'b', children: [ { name: 'c', children: [] } ] },\n\t\t\t{ name: 'd', children: [] }\n\t\t]\n\t},\n\n\thtml: `\n\t\t<button>a</button>\n\t\t<button>0b</button>\n\t\t<button>0c</button>\n\t\t<button>1d</button>\n\t`,\n\n\ttest ( assert, component, target, window ) {\n\t\ttarget.querySelectorAll( 'button' )[1].dispatchEvent( new window.MouseEvent( 'click' ) );\n\n\t\tassert.htmlEqual( target.innerHTML, `\n\t\t\t<button>a</button>\n\t\t\t<button>0b!</button>\n\t\t\t<button>0c</button>\n\t\t\t<button>1d</button>\n\t\t` );\n\n\t\tcomponent.destroy();\n\t\tassert.equal( target.innerHTML, '' );\n\t}\n};\n"
}
~~~

**Result 13**

~~~
Created /testbed/test/runtime/samples/self-reference-lowercase-name-each/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "/testbed/test/create/self-reference.js",
 "content": "import assert from 'assert';\nimport { svelte, env, setupHtmlEqual } from '../helpers.js';\n\nconst source = `<h1>{{heading}}</h1>\n{{#if subheading}}\n<:Self heading=\"{{subheading}}\" />\n{{/if}}`;\n\nconst eachSource = `<p>{{label}}</p>\n{{#each items as item, i}}\n<:Self label=\"{{i}}{{item.label}}\" items=\"{{item.items}}\" />\n{{/each}}\n\n<style>\n\tp { color: red; }\n</style>`;\n\nconst data = { heading: 'one', subheading: 'two' };\nconst eachData = { label: 'a', items: [ { label: 'b', items: [ { label: 'c', items: [] } ] } ] };\n\n// undefined falls back to `SvelteComponent`\nconst names = [\n\tundefined, 'Widget', 'component', 'widget', 'h1', '_foo', '$foo',\n\t'root', 'template', 'assign', 'text', 'if_block', 'create_main_fragment',\n\t'item', 'i', 'options', 'components', 'escaped', 'tmp', 'target', 'state'\n];\n\ndescribe( 'self-reference', () => {\n\tbefore( setupHtmlEqual );\n\n\tnames.forEach( name => {\n\t\tit( `dom: name ${name}`, () => {\n\t\t\treturn env().then( window => {\n\t\t\t\tconst target = window.document.querySelector( 'main' );\n\n\t\t\t\t[ [ source, data, '<h1>one</h1><h1>two</h1>' ], [ eachSource, eachData, null ] ].forEach( ([ source, data, html ]) => {\n\t\t\t\t\tconst Component = svelte.create( source, { name } );\n\t\t\t\t\tconst component = new Component({ target, data });\n\n\t\t\t\t\tif ( html ) assert.htmlEqual( target.innerHTML, html );\n\t\t\t\t\telse assert.equal( target.textContent.replace( /\\s/g, '' ), 'a0b0c' );\n\n\t\t\t\t\tcomponent.destroy();\n\t\t\t\t\tassert.equal( target.innerHTML, '' );\n\t\t\t\t});\n\t\t\t});\n\t\t});\n\n\t\tit( `ssr: name ${name}`, () => {\n\t\t\tconst load = source => {\n\t\t\t\tconst { code } = svelte.compile( source, { name, generate: 'ssr', filename: 'x.html' });\n\t\t\t\tconst module = { exports: {} };\n\t\t\t\tnew Function( 'module', code )( module );\n\t\t\t\treturn module.exports;\n\t\t\t};\n\n\t\t\tassert.htmlEqual( load( source ).render( data ), '<h1>one</h1><h1>two</h1>' );\n\n\t\t\tconst each = load( eachSource );\n\t\t\tassert.equal( each.render( eachData ).replace( /<[^>]+>|\\s/g, '' ), 'a0b0c' );\n\t\t\tassert.equal( each.renderCss().components[0].filename, 'x.html' );\n\t\t});\n\t});\n\n\tit( 'exposes the component under the given name', () => {\n\t\t[ 'component', 'root', 'Widget' ].forEach( name => {\n\t\t\tconst { code } = svelte.compile( source, { name, format: 'iife' });\n\t\t\tassert.equal( typeof new Function( `${code}\\nreturn ${name};` )(), 'function' );\n\t\t});\n\t});\n\n\tit( 'does not rename components that do not conflict', () => {\n\t\t[ 'Widget', 'widget' ].forEach( name => {\n\t\t\tassert.ok( ~svelte.compile( source, { name }).code.indexOf( `export default ${name};` ) );\n\t\t});\n\t});\n});\n"
}
~~~

**Result 14**

~~~
Created /testbed/test/create/self-reference.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. bash

~~~
cd /testbed && cat test/test.js; sed -n 1,60p src/generators/dom/visitors/Element/EventHandler.js; npx mocha --opts mocha.opts -g "self-reference" 2>&1 | grep -v "^ *[0-9]*: " | head -90
~~~

**Result 15**

~~~
exit code 0, 2.6s
const glob = require( 'glob' );

require( './setup' );

glob.sync( '**/__test__.js', { cwd: 'src' }).forEach( function ( file ) {
	require( '../src/' + file );
});

glob.sync( '*/index.js', { cwd: 'test' }).forEach( function ( file ) {
	require( './' + file );
});import deindent from '../../../../utils/deindent.js';
import CodeBuilder from '../../../../utils/CodeBuilder.js';
import flattenReference from '../../../../utils/flattenReference.js';

export default function visitEventHandler ( generator, block, state, node, attribute ) {
	const name = attribute.name;
	const isCustomEvent = generator.events.has( name );
	const shouldHoist = !isCustomEvent && state.inEachBlock;

	generator.addSourcemapLocations( attribute.expression );

	const flattened = flattenReference( attribute.expression.callee );
	if ( flattened.name !== 'event' && flattened.name !== 'this' ) {
		// allow event.stopPropagation(), this.select() etc
		// TODO verify that it's a valid callee (i.e. built-in or declared method)
		generator.code.prependRight( attribute.expression.start, `${block.component}.` );
		if ( shouldHoist ) state.usesComponent = true; // this feels a bit hacky but it works!
	}

	const context = shouldHoist ? null : state.parentNode;
	const usedContexts = [];
	attribute.expression.arguments.forEach( arg => {
		const { contexts } = block.contextualise( arg, context, true );

		contexts.forEach( context => {
			if ( !~usedContexts.indexOf( context ) ) usedContexts.push( context );
			if ( !~state.allUsedContexts.indexOf( context ) ) state.allUsedContexts.push( context );
		});
	});

	const _this = context || 'this';
	const declarations = usedContexts.map( name => {
		if ( name === 'root' ) {
			if ( shouldHoist ) state.usesComponent = true;
			return 'var root = component.get();';
		}

		const listName = block.listNames.get( name );
		const indexName = block.indexNames.get( name );

		return `var ${listName} = ${_this}._svelte.${listName}, ${indexName} = ${_this}._svelte.${indexName}, ${name} = ${listName}[${indexName}];`;
	});

	// get a name for the event handler that is globally unique
	// if hoisted, locally unique otherwise
	const handlerName = shouldHoist ?
		generator.alias( `${name}_handler` ) :
		block.getUniqueName( `${name}_handler` );

	// create the handler body
	const handlerBody = new CodeBuilder();

	if ( state.usesComponent ) {
		// TODO the element needs to know to create `thing._svelte = { component: component }`
		handlerBody.addLine( `var component = this._svelte.component;` );
	}

	declarations.forEach( declaration => {
		handlerBody.addLine( declaration );
	});


  parse
    ✓ error-self-reference
    ✓ self-reference

  runtime
    inline helpers
      ✓ self-reference (139ms)
      1) self-reference-lowercase-name
      2) self-reference-lowercase-name-each
      ✓ self-reference-tree (53ms)
    shared helpers
      ✓ self-reference (45ms)
      3) self-reference-lowercase-name
      4) self-reference-lowercase-name-each
      ✓ self-reference-tree

  ssr
    ✓ self-reference
    ✓ self-reference-lowercase-name
    ✓ self-reference-lowercase-name-each
    5) self-reference-tree


  9 passing (496ms)
  5 failing

  1) runtime inline helpers self-reference-lowercase-name:
     TypeError: component is not a constructor
      at create_if_block_0 (test/runtime/samples/self-reference-lowercase-name/main.html:61:20)
      at create_main_fragment (test/runtime/samples/self-reference-lowercase-name/main.html:20:34)
      at new component (test/runtime/samples/self-reference-lowercase-name/main.html:103:19)
      at test/runtime/index.js:116:24
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) runtime inline helpers self-reference-lowercase-name-each:
     TypeError: folder is not a constructor
      at create_each_block (test/runtime/samples/self-reference-lowercase-name-each/main.html:84:17)
      at create_main_fragment (test/runtime/samples/self-reference-lowercase-name-each/main.html:32:30)
      at new folder (test/runtime/samples/self-reference-lowercase-name-each/main.html:130:19)
      at test/runtime/index.js:116:24
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  3) runtime shared helpers self-reference-lowercase-name:
     TypeError: component is not a constructor
      at create_if_block_0 (test/runtime/samples/self-reference-lowercase-name/main.html:64:20)
      at create_main_fragment (test/runtime/samples/self-reference-lowercase-name/main.html:23:34)
      at new component (test/runtime/samples/self-reference-lowercase-name/main.html:106:19)
      at test/runtime/index.js:116:24
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  4) runtime shared helpers self-reference-lowercase-name-each:
     TypeError: folder is not a constructor
      at create_each_block (test/runtime/samples/self-reference-lowercase-name-each/main.html:87:17)
      at create_main_fragment (test/runtime/samples/self-reference-lowercase-name-each/main.html:35:30)
      at new folder (test/runtime/samples/self-reference-lowercase-name-each/main.html:133:19)
      at test/runtime/index.js:116:24
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  5) ssr self-reference-tree:
     TypeError: component.render is not a function
      at Context.<anonymous> (test/server-side-rendering/index.js:114:22)
      at processImmediate (node:internal/timers:466:21)




~~~

**Solver note**

~~~
The failures match the issue's error, since root and component are hard-coded in the generated code. So the internal constructor name must change to those identifiers while the public name stays the same.


~~~

#### 16. edit

~~~
{
 "path": "/testbed/test/create/index.js",
 "old": "import { svelte } from '../helpers.js';\n",
 "new": "import { svelte } from '../helpers.js';\nimport './self-reference.js';\n"
}
~~~

**Result 16**

~~~
Edited /testbed/test/create/index.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/generators/Generator.js",
 "old": "\tgetUniqueName ( name ) {",
 "new": "\t// The generated code refers to the component by name (`<:Self>` in particular),\n\t// so that name must not be shadowed by anything declared in an inner scope —\n\t// i.e. the hard-coded identifiers in `internalNames`, or each block contexts and\n\t// indexes. This only affects the name used inside the generated module. It must be\n\t// called after `parseJs` (so that imports are known) and before visiting the template,\n\t// so that names generated from then on are deconflicted against the component's\n\tdeconflictName ( internalNames ) {\n\t\tconst taken = new Set( internalNames );\n\n\t\tfunction addContexts ( node ) {\n\t\t\tif ( node.type === 'EachBlock' ) {\n\t\t\t\ttaken.add( node.context );\n\t\t\t\tif ( node.index ) taken.add( node.index );\n\t\t\t}\n\n\t\t\tif ( node.children ) node.children.forEach( addContexts );\n\t\t\tif ( node.else ) addContexts( node.else );\n\t\t}\n\n\t\taddContexts( this.parsed.html );\n\n\t\tthis.name = this.getUniqueNameMaker( Array.from( taken ) )( this.name );\n\t\tthis._usedNames.add( this.name );\n\n\t\treturn this.name;\n\t}\n\n\tgetUniqueName ( name ) {"
}
~~~

**Result 17**

~~~
Edited /testbed/src/generators/Generator.js (1 replacement(s)).
~~~

#### 18. edit

~~~
{
 "path": "/testbed/src/generators/dom/index.js",
 "old": "\tconst name = options.name || 'SvelteComponent';\n\n\tconst generator = new DomGenerator( parsed, source, name, options );\n\n\tconst { computations, hasJs, templateProperties, namespace } = generator.parseJs();\n",
 "new": "\n\tconst generator = new DomGenerator( parsed, source, options.name || 'SvelteComponent', options );\n\n\tconst { computations, hasJs, templateProperties, namespace } = generator.parseJs();\n\n\tconst name = generator.deconflictName( [ 'root', 'component' ] );\n"
}
~~~

**Result 18**

~~~
Edited /testbed/src/generators/dom/index.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "/testbed/src/generators/server-side-rendering/index.js",
 "old": "\tconst name = options.name || 'SvelteComponent';\n\n\tconst generator = new SsrGenerator( parsed, source, name, options );\n\n\tconst { computations, hasJs, templateProperties } = generator.parseJs( true );\n",
 "new": "\n\tconst generator = new SsrGenerator( parsed, source, options.name || 'SvelteComponent', options );\n\n\tconst { computations, hasJs, templateProperties } = generator.parseJs( true );\n\n\t// identifiers that are hard-coded in the generated module below\n\tconst name = generator.deconflictName( [ 'root', 'options', 'settled', 'tmp', 'components', 'seen', 'addComponent', 'escaped', '__escape' ] );\n"
}
~~~

**Result 19**

~~~
Edited /testbed/src/generators/server-side-rendering/index.js (1 replacement(s)).
~~~

#### 20. bash

~~~
{
 "command": "cd /testbed && npm run build 2>&1 | grep -i error; npx mocha --opts mocha.opts 2>&1 | grep -v \"^ *[0-9]*: \" | sed -n '/passing/,$p' | head -90; npx mocha --opts mocha.opts 2>&1 | grep \"self-ref\\|: name\"; git status --short\ncat > /tmp/t.js <<'E'\nconst s=require('/testbed/compiler/svelte.js');\nconsole.log(s.compile('<h1>{{heading}}</h1>{{#if subheading}}<:Self heading=\"{{subheading}}\" />{{/if}}',{name:'component',format:'iife'}).code.split('\\n').filter(l=>/component/.test(l)).join('\\n'))\nE\nnode /tmp/t.js",
 "timeout_s": 300
}
~~~

**Result 20**

~~~
exit code 0, 27.9s
  603 passing (7s)
  19 pending
  4 failing

  1) runtime inline helpers window-binding-resize:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>1024x768</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  2) runtime inline helpers window-event:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>undefinedxundefined</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  3) runtime shared helpers window-binding-resize:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>1024x768</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>1024x768</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-binding-resize/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  4) runtime shared helpers window-event:

      AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:

'<div>undefinedxundefined</div>'

should loosely deep-equal

'<div>567x456</div>'
      + expected - actual

      -<div>undefinedxundefined</div>
      +<div>567x456</div>

      at Function._assert2.default.htmlEqual (test/helpers.js:113:11)
      at Object.test (test/runtime/samples/window-event/_config.js:25:10)
      at test/runtime/index.js:144:14
      at processTicksAndRejections (node:internal/process/task_queues:96:5)



  self-reference
    ✓ dom: name undefined (45ms)
    ✓ ssr: name undefined
    ✓ dom: name Widget
    ✓ ssr: name Widget
    ✓ dom: name component
    ✓ ssr: name component
    ✓ dom: name widget
    ✓ ssr: name widget
    ✓ dom: name h1
    ✓ ssr: name h1
    ✓ dom: name _foo
    ✓ ssr: name _foo
    ✓ dom: name $foo
    ✓ ssr: name $foo
    ✓ dom: name root
    ✓ ssr: name root
    ✓ dom: name template
    ✓ ssr: name template
    ✓ dom: name assign
    ✓ ssr: name assign
    ✓ dom: name text
    ✓ ssr: name text
    ✓ dom: name if_block
    ✓ ssr: name if_block
    ✓ dom: name create_main_fragment
    ✓ ssr: name create_main_fragment
    ✓ dom: name item
    ✓ ssr: name item
    ✓ dom: name i
    ✓ ssr: name i
    ✓ dom: name options
    ✓ ssr: name options
    ✓ dom: name components
    ✓ ssr: name components
    ✓ dom: name escaped
    ✓ ssr: name escaped
    ✓ dom: name tmp
    ✓ ssr: name tmp
    ✓ dom: name target
    ✓ ssr: name target
    ✓ dom: name state
    ✓ ssr: name state
    ✓ error-self-reference
    ✓ self-reference
      ✓ self-reference
      ✓ self-reference-lowercase-name
      ✓ self-reference-lowercase-name-each
      ✓ self-reference-tree
      ✓ self-reference
      ✓ self-reference-lowercase-name
      ✓ self-reference-lowercase-name-each
      ✓ self-reference-tree
    ✓ self-reference
    ✓ self-reference-lowercase-name
    ✓ self-reference-lowercase-name-each
    ✓ self-reference-tree
 M package.json
 M src/generators/Generator.js
 M src/generators/dom/index.js
 M src/generators/server-side-rendering/index.js
 M test/create/index.js
?? package-lock.json
?? test/create/self-reference.js
?? test/runtime/samples/self-reference-lowercase-name-each/
?? test/runtime/samples/self-reference-lowercase-name/
var component = (function () { 'use strict';
function create_main_fragment ( root, component ) {
	var if_block = current_block && current_block( root, component );
				if_block = current_block && current_block( root, component );
function create_if_block_0 ( root, component ) {
	var component_1_1 = new component_1({
		_root: component._root || component,
			component_1_1._fragment.mount( target, anchor );
			var component_1_1_changes = {};
			if ( 'subheading' in changed ) component_1_1_changes.heading = root.subheading;
			if ( Object.keys( component_1_1_changes ).length ) component_1_1.set( component_1_1_changes );
			component_1_1.destroy( detach );
function component_1 ( options ) {
assign( component_1.prototype, {
component_1.prototype._set = function _set ( newState ) {
component_1.prototype.teardown = component_1.prototype.destroy = function destroy ( detach ) {
function dispatchObservers( component, group, newState, oldState ) {
			callback.call( component, newValue, oldValue );
return component_1;

~~~

**Assistant**

~~~
`<:Self>` now works when the component's name starts with a lowercase letter, including the issue's example compiled as `component`. All the new tests pass. The full suite has 4 failures: `window-binding-resize` and `window-event`, each run with inline and shared helpers. There were also 4 failures before I changed the source, and I saw these `window` samples among them.

**Cause:** the compiler names the child instance after the component with its first letter lowercased. For a component already in lowercase, that gave `var widget = new widget(...)`, where the variable hides the constructor. A component named `component` also clashed with the `component` parameter in the generated functions. The server-side (SSR) output had the same problem with `{{#each folders as folder}}<:Self/>` in a component named `folder`.

**Fix:** a new `deconflictName` method in `src/generators/Generator.js` picks the component's name inside the generated module, and both the DOM and SSR generators call it.
- It avoids imports, reserved words, names used in `{{#each}}` blocks, and the identifiers the generated code always uses, such as `root` and `component`.
- Every name generated after that avoids the component's own name.

**What you'll notice:**
- **Names that don't clash:** these are unchanged, so `widget` is still exported as `widget`.
- **Names that do clash:** these get a suffix inside the module only. `component` becomes `component_1` there, but an IIFE or UMD build still exposes it as `component`. The suffix can show up in stack traces.

**Tests:** I added two runtime samples, the issue's component and a recursive folder tree. I also added `test/create/self-reference.js`, which tries about 20 names against both the DOM and SSR output.
~~~

Session completed.
