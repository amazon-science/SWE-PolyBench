# sveltejs__svelte-907

Local evaluation result: resolved.

Submitted patch SHA-256: `57fd88576b2e5016ef849eca632c9b286c52195dbcc4b690f9d554801a2ee5fb`

## Submitted run

Claude Code 2.1.354 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
cd /testbed; git log --oneline | head -5; git status --short; cat package.json | head -60; grep -rniE "async|FunctionExpression|isFunction|generator\b" src --include=*.ts | grep -v "generator\." | head -80; ls test test/js/samples
~~~

**Result 1**

~~~
exit code 0, 0.4s
1dad8f19 add test for #891
218dcace Merge branch 'patch-1' of https://github.com/petterek/svelte into petterek-patch-1
0a7d39d0 -> v1.41.1
921ad06b Merge pull request #900 from sveltejs/event-handler-options-callee
89ad91d5 Merge pull request #899 from jacobmischka/fix-yarn-lock-electron
 M package.json
 M yarn.lock
{
  "name": "svelte",
  "version": "1.41.1",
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
    "quicktest": "mocha --opts mocha.opts",
    "precoverage": "export COVERAGE=true && nyc mocha --opts mocha.coverage.opts",
    "coverage": "nyc report --reporter=text-lcov > coverage.lcov",
    "codecov": "codecov",
    "precodecov": "npm run coverage",
    "lint": "echo noop",
    "build": "node src/shared/_build.js && rollup -c",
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
    "chalk": "^2.0.1",
    "codecov": "^2.2.0",
    "console-group": "^0.3.2",
    "css-tree": "1.0.0-alpha22",
    "eslint": "^4.3.0",
    "eslint-plugin-html": "^3.0.0",
    "eslint-plugin-import": "^2.2.0",
    "estree-walker": "^0.5.0",
    "glob": "^7.1.1",
    "jsdom": "^11.1.0",
    "locate-character": "^2.0.0",
    "magic-string": "^0.22.3",
    "mocha": "^3.2.0",
    "nightmare": "^2.10.0",
    "node-resolve": "^1.3.3",
src/validate/js/utils/usesThisOrArguments.ts:12:				node.type === 'FunctionExpression' ||
src/validate/js/index.ts:63:					} else if (/FunctionExpression/.test(prop.value.type)) {
src/validate/js/propValidators/helpers.ts:20:		if (!/FunctionExpression/.test(prop.value.type)) return;
src/validate/js/propValidators/ondestroy.ts:6:	if (prop.value.type === 'ArrowFunctionExpression') {
src/validate/js/propValidators/oncreate.ts:6:	if (prop.value.type === 'ArrowFunctionExpression') {
src/validate/js/propValidators/methods.ts:31:		if (prop.value.type === 'ArrowFunctionExpression') {
src/validate/js/propValidators/computed.ts:6:const isFunctionExpression = new Set([
src/validate/js/propValidators/computed.ts:7:	'FunctionExpression',
src/validate/js/propValidators/computed.ts:8:	'ArrowFunctionExpression',
src/validate/js/propValidators/computed.ts:24:		if (!isFunctionExpression.has(computation.value.type)) {
src/generators/Generator.ts:73:export default class Generator {
src/generators/Generator.ts:322:		const generator = this; // can't use arrow functions, because of this.skip()
src/generators/Generator.ts:511:				const addArrowFunctionExpression = (name: string, node: Node) => {
src/generators/Generator.ts:531:				const addFunctionExpression = (name: string, node: Node) => {
src/generators/Generator.ts:562:					if (node.type === 'ArrowFunctionExpression') {
src/generators/Generator.ts:563:						addArrowFunctionExpression(name, node);
src/generators/Generator.ts:564:					} else if (node.type === 'FunctionExpression') {
src/generators/Generator.ts:565:						addFunctionExpression(name, node);
src/generators/server-side-rendering/Block.ts:3:import { SsrGenerator } from './index';
src/generators/server-side-rendering/Block.ts:12:	generator: SsrGenerator;
src/generators/server-side-rendering/index.ts:2:import Generator from '../Generator';
src/generators/server-side-rendering/index.ts:12:export class SsrGenerator extends Generator {
src/generators/server-side-rendering/index.ts:53:	const generator = new SsrGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
src/generators/server-side-rendering/index.ts:55:	const { computations, name, templateProperties } = generator;
src/generators/server-side-rendering/index.ts:59:		generator,
src/generators/server-side-rendering/index.ts:66:		visit(generator, mainBlock, node);
src/generators/server-side-rendering/interfaces.ts:1:import { SsrGenerator } from './index';
src/generators/server-side-rendering/interfaces.ts:6:	generator: SsrGenerator,
src/generators/server-side-rendering/visit.ts:2:import { SsrGenerator } from './index';
src/generators/server-side-rendering/visit.ts:7:	generator: SsrGenerator,
src/generators/server-side-rendering/visit.ts:12:	visitor(generator, block, node);
src/generators/server-side-rendering/preprocess.ts:3:import { SsrGenerator } from './index';
src/generators/server-side-rendering/preprocess.ts:20:		generator: SsrGenerator,
src/generators/server-side-rendering/preprocess.ts:25:			preprocessChildren(generator, node, elementStack);
src/generators/server-side-rendering/preprocess.ts:31:					generator,
src/generators/server-side-rendering/preprocess.ts:42:		generator: SsrGenerator,
src/generators/server-side-rendering/preprocess.ts:46:		preprocessChildren(generator, node, elementStack);
src/generators/server-side-rendering/preprocess.ts:50:				generator,
src/generators/server-side-rendering/preprocess.ts:58:		generator: SsrGenerator,
src/generators/server-side-rendering/preprocess.ts:69:			if (slot && isChildOfComponent(node, generator)) {
src/generators/server-side-rendering/preprocess.ts:76:				preprocessChildren(generator, node, elementStack);
src/generators/server-side-rendering/preprocess.ts:78:				preprocessChildren(generator, node, elementStack.concat(node));
src/generators/server-side-rendering/preprocess.ts:85:	generator: SsrGenerator,
src/generators/server-side-rendering/preprocess.ts:93:		if (preprocessor) preprocessor(generator, child, elementStack);
src/generators/server-side-rendering/preprocess.ts:97:export default function preprocess(generator: SsrGenerator, html: Node) {
src/generators/server-side-rendering/preprocess.ts:98:	preprocessChildren(generator, html, []);
src/generators/server-side-rendering/visitors/Slot.ts:2:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/Slot.ts:7:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/Slot.ts:18:		visit(generator, block, child);
src/generators/server-side-rendering/visitors/EachBlock.ts:2:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/EachBlock.ts:7:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/EachBlock.ts:16:	// TODO should this be the generator's job? It's duplicated between
src/generators/server-side-rendering/visitors/EachBlock.ts:41:		visit(generator, childBlock, child);
src/generators/server-side-rendering/visitors/EachBlock.ts:50:			visit(generator, block, child);
src/generators/server-side-rendering/visitors/IfBlock.ts:2:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/IfBlock.ts:7:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/IfBlock.ts:20:		visit(generator, childBlock, child);
src/generators/server-side-rendering/visitors/IfBlock.ts:27:			visit(generator, childBlock, child);
src/generators/server-side-rendering/visitors/RawMustacheTag.ts:1:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/RawMustacheTag.ts:6:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/MustacheTag.ts:1:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/MustacheTag.ts:6:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/Text.ts:1:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/Text.ts:7:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/Component.ts:3:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/Component.ts:12:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/Component.ts:89:			visit(generator, block, child);
src/generators/server-side-rendering/visitors/Element.ts:6:import { SsrGenerator } from '../index';
src/generators/server-side-rendering/visitors/Element.ts:29:	generator: SsrGenerator,
src/generators/server-side-rendering/visitors/Element.ts:34:		return meta[node.name](generator, block, node);
src/generators/server-side-rendering/visitors/Element.ts:38:		visitSlot(generator, block, node);
src/generators/server-side-rendering/visitors/Element.ts:43:		visitComponent(generator, block, node);
src/generators/server-side-rendering/visitors/Element.ts:90:			visit(generator, block, child);
src/generators/dom/Block.ts:4:import { DomGenerator } from './index';
src/generators/dom/Block.ts:10:	generator?: DomGenerator;
src/generators/dom/Block.ts:28:	generator: DomGenerator;
src/generators/dom/Block.ts:75:		this.generator = options.generator;
src/generators/dom/index.ts:12:import Generator from '../Generator';
src/generators/dom/index.ts:21:export class DomGenerator extends Generator {
src/generators/dom/index.ts:91:	const generator = new DomGenerator(parsed, source, options.name || 'SvelteComponent', stylesheet, options);
test:
create
css
custom-elements
formats
helpers.js
hydration
js
parser
runtime
server-side-rendering
setup.js
sourcemaps
test.js
validator

test/js/samples:
collapses-text-around-comments
component-static
computed-collapsed-if
css-media-query
css-shadow-dom-keyframes
each-block-changed-check
event-handlers-custom
if-block-no-update
if-block-simple
inline-style-optimized
inline-style-optimized-multiple
inline-style-optimized-url
inline-style-unoptimized
input-without-blowback-guard
legacy-input-type
legacy-quote-class
media-bindings
non-imported-component
onrender-onteardown-rewritten
setup-method
ssr-no-oncreate-etc
use-elements-as-anchors

~~~

#### 2. bash

~~~
cd /testbed; cat src/generators/Generator.ts; grep -rln "async " test/*/samples | head -20; node -v
~~~

**Result 2**

~~~
exit code 0, 0.3s
import MagicString, { Bundle } from 'magic-string';
import { walk } from 'estree-walker';
import { getLocator } from 'locate-character';
import deindent from '../utils/deindent';
import CodeBuilder from '../utils/CodeBuilder';
import getCodeFrame from '../utils/getCodeFrame';
import isReference from '../utils/isReference';
import flattenReference from '../utils/flattenReference';
import globalWhitelist from '../utils/globalWhitelist';
import reservedNames from '../utils/reservedNames';
import namespaces from '../utils/namespaces';
import { removeNode, removeObjectKey } from '../utils/removeNode';
import wrapModule from './shared/utils/wrapModule';
import annotateWithScopes from '../utils/annotateWithScopes';
import clone from '../utils/clone';
import DomBlock from './dom/Block';
import SsrBlock from './server-side-rendering/Block';
import Stylesheet from '../css/Stylesheet';
import { Node, GenerateOptions, Parsed, CompileOptions, CustomElementOptions } from '../interfaces';

const test = typeof global !== 'undefined' && global.__svelte_test;

interface Computation {
	key: string;
	deps: string[]
}

function detectIndentation(str: string) {
	const pattern = /^[\t\s]{1,4}/gm;
	let match;

	while (match = pattern.exec(str)) {
		if (match[0][0] === '\t') return '\t';
		if (match[0].length === 2) return '  ';
	}

	return '    ';
}

function getIndentationLevel(str: string, b: number) {
	let a = b;
	while (a > 0 && str[a - 1] !== '\n') a -= 1;
	return /^\s*/.exec(str.slice(a, b))[0];
}

function getIndentExclusionRanges(node: Node) {
	const ranges: Node[] = [];
	walk(node, {
		enter(node: Node) {
			if (node.type === 'TemplateElement') ranges.push(node);
		}
	});
	return ranges;
}

function removeIndentation(
	code: MagicString,
	start: number,
	end: number,
	indentationLevel: string,
	ranges: Node[]
) {
	const str = code.original.slice(start, end);
	const pattern = new RegExp(`^${indentationLevel}`, 'gm');
	let match;

	while (match = pattern.exec(str)) {
		// TODO bail if we're inside an exclusion range
		code.remove(start + match.index, start + match.index + indentationLevel.length);
	}
}

export default class Generator {
	ast: Parsed;
	parsed: Parsed;
	source: string;
	name: string;
	options: CompileOptions;

	customElement: CustomElementOptions;
	tag: string;
	props: string[];

	defaultExport: Node[];
	imports: Node[];
	helpers: Set<string>;
	components: Set<string>;
	events: Set<string>;
	transitions: Set<string>;
	importedComponents: Map<string, string>;
	namespace: string;
	hasComponents: boolean;
	computations: Computation[];
	templateProperties: Record<string, Node>;
	slots: Set<string>;
	javascript: string;

	code: MagicString;

	bindingGroups: string[];
	indirectDependencies: Map<string, Set<string>>;
	expectedProperties: Set<string>;
	usesRefs: boolean;

	locate: (c: number) => { line: number, column: number };

	stylesheet: Stylesheet;

	userVars: Set<string>;
	templateVars: Map<string, string>;
	aliases: Map<string, string>;
	usedNames: Set<string>;

	constructor(
		parsed: Parsed,
		source: string,
		name: string,
		stylesheet: Stylesheet,
		options: CompileOptions,
		dom: boolean
	) {
		this.ast = clone(parsed);

		this.parsed = parsed;
		this.source = source;
		this.options = options;

		this.imports = [];
		this.helpers = new Set();
		this.components = new Set();
		this.events = new Set();
		this.transitions = new Set();
		this.importedComponents = new Map();
		this.slots = new Set();

		this.bindingGroups = [];
		this.indirectDependencies = new Map();

		this.locate = getLocator(this.source);

		// track which properties are needed, so we can provide useful info
		// in dev mode
		this.expectedProperties = new Set();

		this.code = new MagicString(source);
		this.usesRefs = false;

		// styles
		this.stylesheet = stylesheet;

		// allow compiler to deconflict user's `import { get } from 'whatever'` and
		// Svelte's builtin `import { get, ... } from 'svelte/shared.ts'`;
		this.userVars = new Set();
		this.templateVars = new Map();
		this.aliases = new Map();
		this.usedNames = new Set();

		this.parseJs(dom);
		this.name = this.alias(name);

		if (options.customElement === true) {
			this.customElement = {
				tag: this.tag,
				props: this.props // TODO autofill this in
			}
		} else {
			this.customElement = options.customElement;
		}

		if (this.customElement && !this.customElement.tag) {
			throw new Error(`No tag name specified`); // TODO better error
		}
	}

	addSourcemapLocations(node: Node) {
		walk(node, {
			enter: (node: Node) => {
				this.code.addSourcemapLocation(node.start);
				this.code.addSourcemapLocation(node.end);
			},
		});
	}

	alias(name: string) {
		if (!this.aliases.has(name)) {
			this.aliases.set(name, this.getUniqueName(name));
		}

		return this.aliases.get(name);
	}

	contextualise(
		block: DomBlock | SsrBlock,
		expression: Node,
		context: string,
		isEventHandler: boolean
	): {
		dependencies: string[],
		contexts: Set<string>,
		indexes: Set<string>,
		snippet: string
	} {
		this.addSourcemapLocations(expression);

		const usedContexts: Set<string> = new Set();
		const usedIndexes: Set<string> = new Set();

		const { code, helpers } = this;
		const { contexts, indexes } = block;

		let scope = annotateWithScopes(expression); // TODO this already happens in findDependencies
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
					if (scope.has(name)) return;

					if (name === 'event' && isEventHandler) {
						// noop
					} else if (contexts.has(name)) {
						const
...[2881 characters omitted]...
node._scope) scope = scope.parent;
			},
		});

		dependencies.forEach(name => {
			if (!globalWhitelist.has(name)) {
				this.expectedProperties.add(name);
			}
		});

		return (expression._dependencies = dependencies);
	}

	generate(result: string, options: CompileOptions, { banner = '', sharedPath, helpers, name, format }: GenerateOptions ) {
		const pattern = /\[✂(\d+)-(\d+)$/;

		const module = wrapModule(result, format, name, options, banner, sharedPath, helpers, this.imports, this.source);

		const parts = module.split('✂]');
		const finalChunk = parts.pop();

		const compiled = new Bundle({ separator: '' });

		function addString(str: string) {
			compiled.addSource({
				content: new MagicString(str),
			});
		}

		const { filename } = options;

		// special case — the source file doesn't actually get used anywhere. we need
		// to add an empty file to populate map.sources and map.sourcesContent
		if (!parts.length) {
			compiled.addSource({
				filename,
				content: new MagicString(this.source).remove(0, this.source.length),
			});
		}

		parts.forEach((str: string) => {
			const chunk = str.replace(pattern, '');
			if (chunk) addString(chunk);

			const match = pattern.exec(str);

			const snippet = this.code.snip(+match[1], +match[2]);

			compiled.addSource({
				filename,
				content: snippet,
			});
		});

		addString(finalChunk);

		const { css, cssMap } = this.customElement ?
			{ css: null, cssMap: null } :
			this.stylesheet.render(options.cssOutputFilename, true);

		return {
			ast: this.ast,
			code: compiled.toString(),
			map: compiled.generateMap({
				includeContent: true,
				file: options.outputFilename,
			}),
			css,
			cssMap
		};
	}

	getUniqueName(name: string) {
		if (test) name = `${name}$`;
		let alias = name;
		for (
			let i = 1;
			reservedNames.has(alias) ||
			this.userVars.has(alias) ||
			this.usedNames.has(alias);
			alias = `${name}_${i++}`
		);
		this.usedNames.add(alias);
		return alias;
	}

	getUniqueNameMaker(params: string[]) {
		const localUsedNames = new Set(params);

		function add(name: string) {
			localUsedNames.add(name);
		}

		reservedNames.forEach(add);
		this.userVars.forEach(add);

		return (name: string) => {
			if (test) name = `${name}$`;
			let alias = name;
			for (
				let i = 1;
				this.usedNames.has(alias) ||
				localUsedNames.has(alias);
				alias = `${name}_${i++}`
			);
			localUsedNames.add(alias);
			return alias;
		};
	}

	parseJs(dom: boolean) {
		const { code, source } = this;
		const { js } = this.parsed;

		const imports = this.imports;
		const computations: Computation[] = [];
		const templateProperties: Record<string, Node> = {};
		const componentDefinition = new CodeBuilder();

		let namespace = null;

		if (js) {
			this.addSourcemapLocations(js.content);

			const indentation = detectIndentation(source.slice(js.start, js.end));
			const indentationLevel = getIndentationLevel(source, js.content.body[0].start);
			const indentExclusionRanges = getIndentExclusionRanges(js.content);

			const scope = annotateWithScopes(js.content);
			scope.declarations.forEach(name => {
				this.userVars.add(name);
			});

			const body = js.content.body.slice(); // slice, because we're going to be mutating the original

			// imports need to be hoisted out of the IIFE
			for (let i = 0; i < body.length; i += 1) {
				const node = body[i];
				if (node.type === 'ImportDeclaration') {
					removeNode(code, js.content, node);
					imports.push(node);

					node.specifiers.forEach((specifier: Node) => {
						this.userVars.add(specifier.local.name);
					});
				}
			}

			const defaultExport = this.defaultExport = body.find(
				(node: Node) => node.type === 'ExportDefaultDeclaration'
			);

			if (defaultExport) {
				defaultExport.declaration.properties.forEach((prop: Node) => {
					templateProperties[prop.key.name] = prop;
				});

				['helpers', 'events', 'components', 'transitions'].forEach(key => {
					if (templateProperties[key]) {
						templateProperties[key].value.properties.forEach((prop: Node) => {
							this[key].add(prop.key.name);
						});
					}
				});

				const addArrowFunctionExpression = (name: string, node: Node) => {
					const { body, params } = node;

					const paramString = params.length ?
						`[✂${params[0].start}-${params[params.length - 1].end}✂]` :
						``;

					if (body.type === 'BlockStatement') {
						componentDefinition.addBlock(deindent`
							function ${name}(${paramString}) [✂${body.start}-${body.end}✂]
						`);
					} else {
						componentDefinition.addBlock(deindent`
							function ${name}(${paramString}) {
								return [✂${body.start}-${body.end}✂];
							}
						`);
					}
				};

				const addFunctionExpression = (name: string, node: Node) => {
					let c = node.start;
					while (this.source[c] !== '(') c += 1;
					componentDefinition.addBlock(deindent`
						function ${name}[✂${c}-${node.end}✂];
					`);
				};

				const addValue = (name: string, node: Node) => {
					componentDefinition.addBlock(deindent`
						var ${name} = [✂${node.start}-${node.end}✂];
					`);
				};

				const addDeclaration = (key: string, node: Node, disambiguator?: string) => {
					const qualified = disambiguator ? `${disambiguator}-${key}` : key;

					if (node.type === 'Identifier' && node.name === key) {
						this.templateVars.set(qualified, key);
						return;
					}

					let name = this.getUniqueName(key);
					this.templateVars.set(qualified, name);

					// deindent
					const indentationLevel = getIndentationLevel(source, node.start);
					if (indentationLevel) {
						removeIndentation(code, node.start, node.end, indentationLevel, indentExclusionRanges);
					}

					if (node.type === 'ArrowFunctionExpression') {
						addArrowFunctionExpression(name, node);
					} else if (node.type === 'FunctionExpression') {
						addFunctionExpression(name, node);
					} else {
						addValue(name, node);
					}
				};

				if (templateProperties.components) {
					templateProperties.components.value.properties.forEach((property: Node) => {
						addDeclaration(property.key.name, property.value, 'components');
					});
				}

				if (templateProperties.computed) {
					const dependencies = new Map();

					templateProperties.computed.value.properties.forEach((prop: Node) => {
						const key = prop.key.name;
						const value = prop.value;

						const deps = value.params.map(
							(param: Node) =>
								param.type === 'AssignmentPattern' ? param.left.name : param.name
						);
						dependencies.set(key, deps);
					});

					const visited = new Set();

					const visit = (key: string) => {
						if (!dependencies.has(key)) return; // not a computation

						if (visited.has(key)) return;
						visited.add(key);

						const deps = dependencies.get(key);
						deps.forEach(visit);

						computations.push({ key, deps });

						const prop = templateProperties.computed.value.properties.find((prop: Node) => prop.key.name === key);
						addDeclaration(key, prop.value, 'computed');
					};

					templateProperties.computed.value.properties.forEach((prop: Node) =>
						visit(prop.key.name)
					);
				}

				if (templateProperties.data) {
					addDeclaration('data', templateProperties.data.value);
				}

				if (templateProperties.events && dom) {
					templateProperties.events.value.properties.forEach((property: Node) => {
						addDeclaration(property.key.name, property.value, 'events');
					});
				}

				if (templateProperties.helpers) {
					templateProperties.helpers.value.properties.forEach((property: Node) => {
						addDeclaration(property.key.name, property.value, 'helpers');
					});
				}

				if (templateProperties.methods && dom) {
					addDeclaration('methods', templateProperties.methods.value);
				}

				if (templateProperties.namespace) {
					const ns = templateProperties.namespace.value.value;
					namespace = namespaces[ns] || ns;
				}

				if (templateProperties.onrender) templateProperties.oncreate = templateProperties.onrender; // remove after v2
				if (templateProperties.oncreate && dom) {
					addDeclaration('oncreate', templateProperties.oncreate.value);
				}

				if (templateProperties.onteardown) templateProperties.ondestroy = templateProperties.onteardown; // remove after v2
				if (templateProperties.ondestroy && dom) {
					addDeclaration('ondestroy', templateProperties.ondestroy.value);
				}

				if (templateProperties.props) {
					this.props = templateProperties.props.value.elements.map((element: Node) => element.value);
				}

				if (templateProperties.setup) {
					addDeclaration('setup', templateProperties.setup.value);
				}

				if (templateProperties.tag) {
					this.tag = templateProperties.tag.value.value;
				}

				if (templateProperties.transitions) {
					templateProperties.transitions.value.properties.forEach((property: Node) => {
						addDeclaration(property.key.name, property.value, 'transitions');
					});
				}
			}

			if (indentationLevel) {
				if (defaultExport) {
					removeIndentation(code, js.content.start, defaultExport.start, indentationLevel, indentExclusionRanges);
					removeIndentation(code, defaultExport.end, js.content.end, indentationLevel, indentExclusionRanges);
				} else {
					removeIndentation(code, js.content.start, js.content.end, indentationLevel, indentExclusionRanges);
				}
			}

			let a = js.content.start;
			while (/\s/.test(source[a])) a += 1;

			let b = js.content.end;
			while (/\s/.test(source[b - 1])) b -= 1;

			if (defaultExport) {
				this.javascript = '';
				if (a !== defaultExport.start) this.javascript += `[✂${a}-${defaultExport.start}✂]`;
				if (!componentDefinition.isEmpty()) this.javascript += componentDefinition;
				if (defaultExport.end !== b) this.javascript += `[✂${defaultExport.end}-${b}✂]`;
			} else {
				this.javascript = a === b ? null : `[✂${a}-${b}✂]`;
			}
		}

		this.computations = computations;
		this.namespace = namespace;
		this.templateProperties = templateProperties;
	}
}
v16.20.2

~~~

#### 3. bash

~~~
cd /testbed; grep -rn "ecmaVersion" -A4 src rollup.config.js; cat src/validate/js/index.ts src/validate/js/propValidators/{oncreate,computed,methods,helpers}.ts src/validate/js/utils/usesThisOrArguments.ts; cat src/utils/annotateWithScopes.ts src/utils/CodeBuilder.ts; cat mocha.opts test/setup.js; git log --oneline -8 -- test/js/samples test/runtime/samples
~~~

**Result 3**

~~~
exit code 0, 0.3s
src/shared/.eslintrc.json:32:        "ecmaVersion": 6,
src/shared/.eslintrc.json-33-        "sourceType": "module"
src/shared/.eslintrc.json-34-    },
src/shared/.eslintrc.json-35-    "settings": {
src/shared/.eslintrc.json-36-        "import/core-modules": [ "svelte" ]
--
src/shared/_build.js:12:		ecmaVersion: 6,
src/shared/_build.js-13-		sourceType: 'module'
src/shared/_build.js-14-	});
src/shared/_build.js-15-
src/shared/_build.js-16-	ast.body.forEach(node => {
--
src/shared/_build.js:21:			ecmaVersion: 5
src/shared/_build.js-22-		});
src/shared/_build.js-23-
src/shared/_build.js-24-		const declaration = node.declaration;
src/shared/_build.js-25-		if (!declaration) return;
--
src/parse/read/script.ts:22:			ecmaVersion: 8,
src/parse/read/script.ts-23-			sourceType: 'module',
src/parse/read/script.ts-24-		});
src/parse/read/script.ts-25-	} catch (err) {
src/parse/read/script.ts-26-		parser.acornError(err);
import propValidators from './propValidators/index';
import fuzzymatch from '../utils/fuzzymatch';
import checkForDupes from './utils/checkForDupes';
import checkForComputedKeys from './utils/checkForComputedKeys';
import namespaces from '../../utils/namespaces';
import { Validator } from '../';
import { Node } from '../../interfaces';

const validPropList = Object.keys(propValidators);

export default function validateJs(validator: Validator, js: Node) {
	js.content.body.forEach((node: Node) => {
		// check there are no named exports
		if (node.type === 'ExportNamedDeclaration') {
			validator.error(`A component can only have a default export`, node.start);
		}

		if (node.type === 'ExportDefaultDeclaration') {
			if (node.declaration.type !== 'ObjectExpression') {
				return validator.error(
					`Default export must be an object literal`,
					node.declaration.start
				);
			}

			checkForComputedKeys(validator, node.declaration.properties);
			checkForDupes(validator, node.declaration.properties);

			const props = validator.properties;

			node.declaration.properties.forEach((prop: Node) => {
				props.set(prop.key.name, prop);
			});

			// Remove these checks in version 2
			if (props.has('oncreate') && props.has('onrender')) {
				validator.error(
					'Cannot have both oncreate and onrender',
					props.get('onrender').start
				);
			}

			if (props.has('ondestroy') && props.has('onteardown')) {
				validator.error(
					'Cannot have both ondestroy and onteardown',
					props.get('onteardown').start
				);
			}

			// ensure all exported props are valid
			node.declaration.properties.forEach((prop: Node) => {
				const propValidator = propValidators[prop.key.name];

				if (propValidator) {
					propValidator(validator, prop);
				} else {
					const match = fuzzymatch(prop.key.name, validPropList);
					if (match) {
						validator.error(
							`Unexpected property '${prop.key.name}' (did you mean '${match}'?)`,
							prop.start
						);
					} else if (/FunctionExpression/.test(prop.value.type)) {
						validator.error(
							`Unexpected property '${prop.key.name}' (did you mean to include it in 'methods'?)`,
							prop.start
						);
					} else {
						validator.error(
							`Unexpected property '${prop.key.name}'`,
							prop.start
						);
					}
				}
			});

			if (props.has('namespace')) {
				const ns = props.get('namespace').value.value;
				validator.namespace = namespaces[ns] || ns;
			}

			validator.defaultExport = node;
		}
	});

	['components', 'methods', 'helpers', 'transitions'].forEach(key => {
		if (validator.properties.has(key)) {
			validator.properties.get(key).value.properties.forEach((prop: Node) => {
				validator[key].set(prop.key.name, prop.value);
			});
		}
	});
}
import usesThisOrArguments from '../utils/usesThisOrArguments';
import { Validator } from '../../';
import { Node } from '../../../interfaces';

export default function oncreate(validator: Validator, prop: Node) {
	if (prop.value.type === 'ArrowFunctionExpression') {
		if (usesThisOrArguments(prop.value.body)) {
			validator.error(
				`'oncreate' should be a function expression, not an arrow function expression`,
				prop.start
			);
		}
	}
}
import checkForDupes from '../utils/checkForDupes';
import checkForComputedKeys from '../utils/checkForComputedKeys';
import { Validator } from '../../';
import { Node } from '../../../interfaces';

const isFunctionExpression = new Set([
	'FunctionExpression',
	'ArrowFunctionExpression',
]);

export default function computed(validator: Validator, prop: Node) {
	if (prop.value.type !== 'ObjectExpression') {
		validator.error(
			`The 'computed' property must be an object literal`,
			prop.start
		);
		return;
	}

	checkForDupes(validator, prop.value.properties);
	checkForComputedKeys(validator, prop.value.properties);

	prop.value.properties.forEach((computation: Node) => {
		if (!isFunctionExpression.has(computation.value.type)) {
			validator.error(
				`Computed properties can be function expressions or arrow function expressions`,
				computation.value.start
			);
			return;
		}

		const params = computation.value.params;

		if (params.length === 0) {
			validator.error(
				`A computed value must depend on at least one property`,
				computation.value.start
			);
			return;
		}

		params.forEach((param: Node) => {
			const valid =
				param.type === 'Identifier' ||
				(param.type === 'AssignmentPattern' &&
					param.left.type === 'Identifier');

			if (!valid) {
				validator.error(
					`Computed properties cannot use destructuring in function parameters`,
					param.start
				);
			}
		});
	});
}
import checkForAccessors from '../utils/checkForAccessors';
import checkForDupes from '../utils/checkForDupes';
import checkForComputedKeys from '../utils/checkForComputedKeys';
import usesThisOrArguments from '../utils/usesThisOrArguments';
import { Validator } from '../../';
import { Node } from '../../../interfaces';

const builtin = new Set(['set', 'get', 'on', 'fire', 'observe', 'destroy']);

export default function methods(validator
...[1029 characters omitted]...
/../../interfaces';

export default function helpers(validator: Validator, prop: Node) {
	if (prop.value.type !== 'ObjectExpression') {
		validator.error(
			`The 'helpers' property must be an object literal`,
			prop.start
		);
		return;
	}

	checkForDupes(validator, prop.value.properties);
	checkForComputedKeys(validator, prop.value.properties);

	prop.value.properties.forEach((prop: Node) => {
		if (!/FunctionExpression/.test(prop.value.type)) return;

		let lexicalDepth = 0;
		let usesArguments = false;

		walk(prop.value.body, {
			enter(node: Node) {
				if (/^Function/.test(node.type)) {
					lexicalDepth += 1;
				} else if (lexicalDepth === 0) {
					// handle special case that's caused some people confusion — using `this.get(...)` instead of passing argument
					// TODO do the same thing for computed values?
					if (
						node.type === 'CallExpression' &&
						node.callee.type === 'MemberExpression' &&
						node.callee.object.type === 'ThisExpression' &&
						node.callee.property.name === 'get' &&
						!node.callee.property.computed
					) {
						validator.error(
							`Cannot use this.get(...) — it must be passed into the helper function as an argument`,
							node.start
						);
					}

					if (node.type === 'ThisExpression') {
						validator.error(
							`Helpers should be pure functions — they do not have access to the component instance and cannot use 'this'. Did you mean to put this in 'methods'?`,
							node.start
						);
					} else if (node.type === 'Identifier' && node.name === 'arguments') {
						usesArguments = true;
					}
				}
			},

			leave(node: Node) {
				if (/^Function/.test(node.type)) {
					lexicalDepth -= 1;
				}
			},
		});

		if (prop.value.params.length === 0 && !usesArguments) {
			validator.warn(
				`Helpers should be pure functions, with at least one argument`,
				prop.start
			);
		}
	});
}
import { walk } from 'estree-walker';
import isReference from '../../../utils/isReference';
import { Node } from '../../../interfaces';

export default function usesThisOrArguments(node: Node) {
	let result = false;

	walk(node, {
		enter(node: Node, parent: Node) {
			if (
				result ||
				node.type === 'FunctionExpression' ||
				node.type === 'FunctionDeclaration'
			) {
				return this.skip();
			}

			if (node.type === 'ThisExpression') {
				result = true;
			}

			if (
				node.type === 'Identifier' &&
				isReference(node, parent) &&
				node.name === 'arguments'
			) {
				result = true;
			}
		},
	});

	return result;
}
import { walk } from 'estree-walker';
import { Node } from '../interfaces';

export default function annotateWithScopes(expression: Node) {
	let scope = new Scope(null, false);

	walk(expression, {
		enter(node: Node) {
			if (/Function/.test(node.type)) {
				if (node.type === 'FunctionDeclaration') {
					scope.declarations.add(node.id.name);
				} else {
					node._scope = scope = new Scope(scope, false);
					if (node.id) scope.declarations.add(node.id.name);
				}

				node.params.forEach((param: Node) => {
					extractNames(param).forEach(name => {
						scope.declarations.add(name);
					});
				});
			} else if (/For(?:In|Of)Statement/.test(node.type)) {
				node._scope = scope = new Scope(scope, true);
			} else if (node.type === 'BlockStatement') {
				node._scope = scope = new Scope(scope, true);
			} else if (/(Function|Class|Variable)Declaration/.test(node.type)) {
				scope.addDeclaration(node);
			}
		},

		leave(node: Node) {
			if (node._scope) {
				scope = scope.parent;
			}
		},
	});

	return scope;
}

class Scope {
	parent: Scope;
	block: boolean;
	declarations: Set<string>;

	constructor(parent: Scope, block: boolean) {
		this.parent = parent;
		this.block = block;
		this.declarations = new Set();
	}

	addDeclaration(node: Node) {
		if (node.kind === 'var' && !this.block && this.parent) {
			this.parent.addDeclaration(node);
		} else if (node.type === 'VariableDeclaration') {
			node.declarations.forEach((declarator: Node) => {
				extractNames(declarator.id).forEach(name => {
					this.declarations.add(name);
				});
			});
		} else {
			this.declarations.add(node.id.name);
		}
	}

	has(name: string): boolean {
		return (
			this.declarations.has(name) || (this.parent && this.parent.has(name))
		);
	}
}

function extractNames(param: Node) {
	const names: string[] = [];
	extractors[param.type](names, param);
	return names;
}

const extractors = {
	Identifier(names: string[], param: Node) {
		names.push(param.name);
	},

	ObjectPattern(names: string[], param: Node) {
		param.properties.forEach((prop: Node) => {
			extractors[prop.value.type](names, prop.value);
		});
	},

	ArrayPattern(names: string[], param: Node) {
		param.elements.forEach((element: Node) => {
			if (element) extractors[element.type](names, element);
		});
	},

	RestElement(names: string[], param: Node) {
		extractors[param.argument.type](names, param.argument);
	},

	AssignmentPattern(names: string[], param: Node) {
		extractors[param.left.type](names, param.left);
	},
};
import repeat from './repeat';

enum ChunkType {
	Line,
	Block
}

interface Condition {
	condition: string;
	used: boolean;
}

export default class CodeBuilder {
	result: string;
	first: ChunkType;
	last: ChunkType;
	lastCondition: string;
	conditionStack: Condition[];
	indent: string;

	constructor(str = '') {
		this.result = str;

		const initial = str
			? /\n/.test(str) ? ChunkType.Block : ChunkType.Line
			: null;
		this.first = initial;
		this.last = initial;

		this.lastCondition = null;
		this.conditionStack = [];
		this.indent = '';
	}

	addConditional(condition: string, body: string) {
		this.reifyConditions();

		body = body.replace(/^/gm, `${this.indent}\t`);

		if (condition === this.lastCondition) {
			this.result += `\n${body}`;
		} else {
			if (this.lastCondition) {
				this.result += `\n${this.indent}}`;
			}

			this.result += `${this.last === ChunkType.Block ? '\n\n' : '\n'}${this.indent}if (${condition}) {\n${body}`;
			this.lastCondition = condition;
		}

		this.last = ChunkType.Block;
	}

	addLine(line: string) {
		this.reifyConditions();

		if (this.lastCondition) {
			this.result += `\n${this.indent}}`;
			this.lastCondition = null;
		}

		if (this.last === ChunkType.Block) {
			this.result += `\n\n${this.indent}${line}`;
		} else if (this.last === ChunkType.Line) {
			this.result += `\n${this.indent}${line}`;
		} else {
			this.result += line;
		}

		this.last = ChunkType.Line;
		if (!this.first) this.first = ChunkType.Line;
	}

	addLineAtStart(line: string) {
		this.reifyConditions();

		if (this.first === ChunkType.Block) {
			this.result = `${line}\n\n${this.indent}${this.result}`;
		} else if (this.first === ChunkType.Line) {
			this.result = `${line}\n${this.indent}${this.result}`;
		} else {
			this.result += line;
		}

		this.first = ChunkType.Line;
		if (!this.last) this.last = ChunkType.Line;
	}

	addBlock(block: string) {
		this.reifyConditions();

		if (this.indent) block = block.replace(/^/gm, `${this.indent}`);

		if (this.lastCondition) {
			this.result += `\n${this.indent}}`;
			this.lastCondition = null;
		}

		if (this.result) {
			this.result += `\n\n${this.indent}${block}`;
		} else {
			this.result += block;
		}

		this.last = ChunkType.Block;
		if (!this.first) this.first = ChunkType.Block;
	}

	addBlockAtStart(block: string) {
		this.reifyConditions();

		if (this.result) {
			this.result = `${block}\n\n${this.indent}${this.result}`;
		} else {
			this.result += block;
		}

		this.first = ChunkType.Block;
		if (!this.last) this.last = ChunkType.Block;
	}

	isEmpty() {
		return this.result === '';
	}

	pushCondition(condition: string) {
		this.conditionStack.push({ condition, used: false });
	}

	popCondition() {
		const { used } = this.conditionStack.pop();

		this.indent = repeat('\t', this.conditionStack.length);
		if (used) this.addLine('}');
	}

	reifyConditions() {
		for (let i = 0; i < this.conditionStack.length; i += 1) {
			const condition = this.conditionStack[i];
			if (!condition.used) {
				const line = `if (${condition.condition}) {`;

				if (this.last === ChunkType.Block) {
					this.result += `\n\n${this.indent}${line}`;
				} else if (this.last === ChunkType.Line) {
					this.result += `\n${this.indent}${line}`;
				} else {
					this.result += line;
				}

				this.last = ChunkType.Line;
				if (!this.first) this.first = ChunkType.Line;

				this.indent = repeat('\t', this.conditionStack.length);
				condition.used = true;
			}
		}
	}

	toString() {
		return this.result.trim() + (this.lastCondition ? `\n}` : ``);
	}
}
test/test.jsconst fs = require('fs');
const path = require('path');

require('console-group').install();
require('source-map-support').install();

require.extensions['.js'] = function(module, filename) {
	const exports = [];

	var code = fs.readFileSync(filename, 'utf-8')
		.replace(/^import (?:\* as )?(\w+) from ['"]([^'"]+)['"];?/gm, 'var $1 = require("$2");')
		.replace(/^import {([^}]+)} from ['"](.+)['"];?/gm, 'var {$1} = require("$2");')
		.replace(/^export default /gm, 'module.exports = ')
		.replace(/^export (const|let|var|class|function) (\w+)/gm, (match, type, name) => {
			exports.push(name);
			return `${type} ${name}`;
		})
		.replace(/^export \{([^}]+)\}/gm, (match, names) => {
			names.split(',').filter(Boolean).forEach(name => {
				exports.push(name);
			});

			return '';
		})
		.replace(/^export function (\w+)/gm, 'exports.$1 = function $1');

	exports.forEach(name => {
		code += `\nexports.${name} = ${name};`;
	});

	try {
		return module._compile(code, filename);
	} catch (err) {
		console.log(code); // eslint-disable-line no-console
		throw err;
	}
};1dad8f19 add test for #891
218dcace Merge branch 'patch-1' of https://github.com/petterek/svelte into petterek-patch-1
db564682 add failing test for each block updates
2800b5ca update tests
a60a7e67 Remove Object.entries from test
ffbc9910 Add missing runtime test, add contexts to SSR
9c7c5b96 more testing
7b25b120 expand unit test

~~~

#### 4. bash

~~~
cd /testbed; cat test/runtime/index.js test/js/index.js test/helpers.js; ls test/runtime/samples | grep -iE "oncreate|onrender|arrow|function|method|setup|helper|computed|transition"; for d in onrender-fires-when-ready-nested helpers setup computed-function; do head -50 test/runtime/samples/$d/*; done; cd test/js/samples/setup-method; head -40 input.html expected.js; tail -30 expected.js; git diff HEAD --stat; git log -S"skip" --oneline -- /testbed/test/runtime | head
~~~

**Result 4**

~~~
exit code 0, 0.8s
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
					showOutput(cwd, { shared }, svelte); // eslint-disable-line no-console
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

			try {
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
					SvelteComponent = require(`./samples/${dir}/main.html`);
				} catch (err) {
					showOutput(cwd, { shared, hydratable: hydrate }, svelte); // eslint-disable-line no-console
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
					data: config.data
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
					config.test(assert, component, target, window, raf);
				} else {
					component.destroy();
					assert.equal(target.innerHTML, "");
				}
			} catch (err) {
				if (config.error && !unintendedError) {
					config.error(assert, err);
				} else {
					failed.add(dir);
					showOutput(cwd, { shared, hydratable: hydrate }, svelte); // eslint-disable-line no-console
					throw err;
				}
			}

			if (config.show) showOutput(cwd, { shared, hydratable: hydrate }, svelte);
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
		}, /options.hydrate only works if the comp
...[3350 characters omitted]...
ll;

	// sort attributes
	const attributes = Array.from(node.attributes).sort((a, b) => {
		return a.name < b.name ? -1 : 1;
	});

	attributes.forEach(attr => {
		node.removeAttribute(attr.name);
	});

	attributes.forEach(attr => {
		node.setAttribute(attr.name, attr.value);
	});

	// recurse
	[...node.childNodes].forEach(child => {
		if (child.nodeType === 3) {
			// text
			if (
				node.namespaceURI === 'http://www.w3.org/2000/svg' &&
				node.tagName !== 'text' &&
				node.tagName !== 'tspan'
			) {
				node.removeChild(child);
			}

			child.data = child.data.replace(/\s{2,}/g, '\n');

			if (previous && previous.nodeType === 3) {
				previous.data += child.data;
				previous.data = previous.data.replace(/\s{2,}/g, '\n');

				node.removeChild(child);
				child = previous;
			}
		} else {
			cleanChildren(child);
		}

		previous = child;
	});

	// collapse whitespace
	if (node.firstChild && node.firstChild.nodeType === 3) {
		node.firstChild.data = node.firstChild.data.replace(/^\s+/, '');
		if (!node.firstChild.data) node.removeChild(node.firstChild);
	}

	if (node.lastChild && node.lastChild.nodeType === 3) {
		node.lastChild.data = node.lastChild.data.replace(/\s+$/, '');
		if (!node.lastChild.data) node.removeChild(node.lastChild);
	}
}

export function normalizeHtml(window, html) {
	try {
		const node = window.document.createElement('div');
		node.innerHTML = html
			.replace(/<!--.*?-->/g, '')
			.replace(/>[\s\r\n]+</g, '><')
			.trim();
		cleanChildren(node, '');
		return node.innerHTML.replace(/<\/?noscript\/?>/g, '');
	} catch (err) {
		throw new Error(`Failed to normalize HTML:\n${html}`);
	}
}

export function setupHtmlEqual() {
	const window = env();

	assert.htmlEqual = (actual, expected, message) => {
		assert.deepEqual(
			normalizeHtml(window, actual),
			normalizeHtml(window, expected),
			message
		);
	};
}

export function loadConfig(file) {
	try {
		const resolved = require.resolve(file);
		delete require.cache[resolved];

		const config = require(resolved);
		return config.default || config;
	} catch (err) {
		if (err.code === 'MODULE_NOT_FOUND') {
			return {};
		}

		throw err;
	}
}

export function addLineNumbers(code) {
	return code
		.split('\n')
		.map((line, i) => {
			i = String(i + 1);
			while (i.length < 3) i = ` ${i}`;

			return (
				chalk.grey(`  ${i}: `) +
				line.replace(/^\t+/, match => match.split('\t').join('    '))
			);
		})
		.join('\n');
}

function capitalise(str) {
	return str[0].toUpperCase() + str.slice(1);
}

export function showOutput(cwd, options = {}, s = svelte) {
	glob.sync('**/*.html', { cwd }).forEach(file => {
		if (file[0] === '_') return;
		const { code } = s.compile(
			fs.readFileSync(`${cwd}/${file}`, 'utf-8'),
			Object.assign(options, {
				filename: file,
				name: capitalise(path.basename(file).replace(/\.html$/, ''))
			})
		);

		console.log( // eslint-disable-line no-console
			`\n>> ${chalk.cyan.bold(file)}\n${addLineNumbers(code)}\n<< ${chalk.cyan.bold(file)}`
		);
	});
}

const start = /\n(\t+)/;
export function deindent(strings, ...values) {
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

function getTrailingIndentation(str) {
	let i = str.length;
	while (str[i - 1] === ' ' || str[i - 1] === '\t') i -= 1;
	return str.slice(i, str.length);
}

export function spaces(i) {
	let result = '';
	while (i--) result += ' ';
	return result;
}
binding-input-text-deep-computed
binding-input-text-deep-computed-dynamic
binding-input-text-deep-contextual-computed-dynamic
bindings-before-oncreate
component-binding-computed
computed-empty
computed-function
computed-values
computed-values-default
computed-values-function-dependency
custom-method
deconflict-non-helpers
default-data-function
dev-warning-helper
dev-warning-readonly-computed
event-handler-event-methods
event-handler-this-methods
function-in-expression
globals-shadowed-by-helpers
helpers
helpers-not-call-expression
onrender-chain
onrender-fires-when-ready
onrender-fires-when-ready-nested
set-in-oncreate
setup
transition-css-delay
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
==> test/runtime/samples/onrender-fires-when-ready-nested/ParentWidget.html <==
<Widget/>{{#if foo}}<Widget/>{{/if}}

<script>
	import Widget from './Widget.html';

	export default {
		components: {
			Widget
		}
	};
</script>

==> test/runtime/samples/onrender-fires-when-ready-nested/Widget.html <==
<p ref:x>{{inDocument}}</p>

<script>
	export default {
		oncreate () {
			this.set({ inDocument: document.contains( this.refs.x ) })
		}
	};
</script>

==> test/runtime/samples/onrender-fires-when-ready-nested/_config.js <==
export default {
	'skip-ssr': true, // uses oncreate

	html: `<div><p>true</p>\n<p>true</p></div>`
};

==> test/runtime/samples/onrender-fires-when-ready-nested/main.html <==
<div>
	<Widget/>
	<ParentWidget />
</div>

<script>
	import Widget from './Widget.html';
	import ParentWidget from './ParentWidget.html';

	export default {
		components: {
			Widget,
			ParentWidget
		}
	};
</script>
==> test/runtime/samples/helpers/_config.js <==
export default {
	html: '<p>sdrawkcab</p>'
};

==> test/runtime/samples/helpers/main.html <==
<p>{{reverse('backwards')}}</p>

<script>
	export default {
		helpers: {
			reverse ( str ) {
				let reversed = '';
				let i = str.length;
				while ( i-- ) reversed += str[i];
				return reversed;
			}
		}
	};
</script>
==> test/runtime/samples/setup/_config.js <==
export default {
	test(assert, component) {
		assert.ok(component.constructor.FOO);
	}
};
==> test/runtime/samples/setup/main.html <==
<script>
	export default {
		setup(Component) {
			Component.FOO = true;
		}
	};
</script>==> test/runtime/samples/computed-function/_config.js <==
export default {
	html: '<p>50</p>',

	test ( assert, component, target ) {
		component.set({ range: [ 50, 100 ] });
		assert.htmlEqual( target.innerHTML, '<p>75</p>' );

		component.set({ range: [ 50, 60 ] });
		assert.htmlEqual( target.innerHTML, '<p>55</p>' );

		component.set({ x: 8 });
		assert.htmlEqual( target.innerHTML, '<p>58</p>' );
	}
};

==> test/runtime/samples/computed-function/main.html <==
<p>{{scale(x)}}</p>

<script>
	export default {
		data: () => ({
			x: 5,
			domain: [ 0, 10 ],
			range: [ 0, 100 ]
		}),

		computed: {
			scale: ( domain, range ) => {
				return num => {
					const t = domain[0] + ( num - domain[0] ) / ( domain[1] - domain[0] );
					return range[0] + t * ( range[1] - range[0] );
				}
			}
		}
	};
</script>
==> input.html <==
<script>
	export default {
		methods: {
			foo ( bar ) {
				console.log( bar );
			}
		},
		setup: (Component) => {
			Component.SOME_CONSTANT = 42;
			Component.factory = function (target) {
				return new Component({
					target: target
				});
			}
			Component.prototype.foo( 'baz' );
		}
	};
</script>

==> expected.js <==
/* generated by Svelte vX.Y.Z */
import { assign, init, noop, proto } from "svelte/shared.js";

var methods = {
	foo ( bar ) {
		console.log( bar );
	}
};

function setup(Component) {
	Component.SOME_CONSTANT = 42;
	Component.factory = function (target) {
		return new Component({
			target: target
		});
	}
	Component.prototype.foo( 'baz' );
}

function create_main_fragment(state, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this._state, this);


	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);
	}
}

assign(SvelteComponent.prototype, methods, proto);

setup(SvelteComponent);
export default SvelteComponent; package.json |    2 +-
 yarn.lock    | 6600 +++++++++++++++++++++++++++++++---------------------------
 2 files changed, 3489 insertions(+), 3113 deletions(-)
f5958584 dont noop set/get until after component is destroyed (fixes #788)
d8269b3e attach options to component (#550)
65e484b6 remove reify
cb030fd7 use _set, not set, when updating child components - fixes #721
246b4d70 Fix binding in each block
16aaf157 sketch of a solution to #708
d707f6a3 call oncreate functions before bindings
01ec3000 fix context for bindings (#685)
9a70ca78 mark indirect dependencies of <select> bindings - #639
4b7b0503 skip failing SSR test for now

~~~

#### 5. bash

~~~
{
 "command": "cd /testbed; (npm run build 2>&1 | tail -5; npx mocha --opts mocha.opts 2>&1 | tail -40); git status --short; grep version node_modules/acorn/package.json; head -20 CHANGELOG.md",
 "timeout_s": 600
}
~~~

**Result 5**

~~~
exit code 0, 129.5s
src/server-side-rendering/register.js → ssr/register.js...
created ssr/register.js in 160ms

src/shared/index.js → shared.js...
created shared.js in 129ms
          attributeList: [],
          attributesByNameMap: Map(0) {},
          element: <ref *12> HTMLOptionElementImpl {
            [Symbol(DOM SymbolTree)]: [SymbolTreeNode],
            [Symbol(wrapper)]: [Circular *8],
            _attached: true,
            _attributes: [Circular *33],
            _childNodesList: [Node...

should loosely deep-equal

<ref *30> HTMLCollection {
  '0': <ref *8> HTMLOptionElement {
    [Symbol(SameObject caches)]: [Object: null prototype] {
      attributes: <ref *34> NamedNodeMap {
        [Symbol(NamedNodeMap internal)]: {
          attributeList: [],
          attributesByNameMap: Map(0) {},
          element: <ref *12> HTMLOptionElementImpl {
            [Symbol(DOM SymbolTree)]: [SymbolTreeNode],
            [Symbol(wrapper)]: [Circular *8],
            _attached: true,
            _attributes: [Circular *34],
    ...
      at Object.test (test/runtime/samples/binding-select/_config.js:22:10)
      at Context.<anonymous> (test/runtime/index.js:181:13)
      at processImmediate (node:internal/timers:466:21)

  7) runtime binding-select (shared helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:57:11)
      at processImmediate (node:internal/timers:466:21)

  8) runtime binding-select (inline helpers):
     Error: skipping test, already failed
      at Context.<anonymous> (test/runtime/index.js:57:11)
      at processImmediate (node:internal/timers:466:21)



 M package.json
 M yarn.lock
  "version": "5.1.1",
# Svelte changelog

## 1.41.1

* Fix updates of destructured each blocks ([#897](https://github.com/sveltejs/svelte/pull/897))
* Don't warn on `options.*` event handler callee ([#900](https://github.com/sveltejs/svelte/pull/900))

## 1.41.0

* `onwarn` and `onerror` receive default handlers as second arguments ([#883](https://github.com/sveltejs/svelte/pull/883))
* Recognise `muted` as boolean property on `<audio>` elements ([#886](https://github.com/sveltejs/svelte/pull/886))
* Array destructuring for `each` block contexts ([#889](https://github.com/sveltejs/svelte/pull/889))

## 1.40.2

* Ignore `@apply` and similar in CSS ([#871](https://github.com/sveltejs/svelte/issues/871))
* Properly escape CSS in custom elements ([#872](https://github.com/sveltejs/svelte/issues/872))

## 1.40.1


~~~

#### 6. bash

~~~
{
 "command": "cd /testbed; cat test/js/index.js; ls test/js/samples/setup-method; cat test/js/samples/setup-method/expected-bundle.js test/js/samples/onrender-onteardown-rewritten/expected.js; npx mocha --opts mocha.opts --reporter dot 2>&1 | grep -E \"^  [0-9]+\\) |passing|failing|pending\" | tee /tmp/base.txt; cat src/utils/deindent.ts; sed -n 1,200p test/server-side-rendering/index.js | grep -n \"skip\" ",
 "timeout_s": 600
}
~~~

**Result 6**

~~~
exit code 0, 115.1s
import assert from "assert";
import * as fs from "fs";
import * as path from "path";
import { rollup } from "rollup";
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

			const input = fs
				.readFileSync(`${dir}/input.html`, "utf-8")
				.replace(/\s+$/, "");

			let actual;

			try {
				const options = Object.assign(config.options || {}, {
					shared: true
				});

				actual = svelte.compile(input, options).code.replace(/generated by Svelte v\d+\.\d+\.\d+/, 'generated by Svelte vX.Y.Z');
			} catch (err) {
				console.log(err.frame);
				throw err;
			}

			fs.writeFileSync(`${dir}/_actual.js`, actual);

			return rollup({
				input: `${dir}/_actual.js`,
				plugins: [
					{
						resolveId(importee, importer) {
							if (!importer) return importee;
							if (importee === "svelte/shared.js")
								return path.resolve("shared.js");
							return null;
						}
					}
				]
			}).then(bundle => {
				return bundle.generate({ format: "es" });
			}).then(({ code }) => {
				fs.writeFileSync(`${dir}/_actual-bundle.js`, code);

				const expected = fs.readFileSync(`${dir}/expected.js`, "utf-8");
				const expectedBundle = fs.readFileSync(
					`${dir}/expected-bundle.js`,
					"utf-8"
				);

				assert.equal(
					actual.trim().replace(/^[ \t]+$/gm, ""),
					expected.trim().replace(/^[ \t]+$/gm, "")
				);

				assert.equal(
					code.trim().replace(/^[ \t]+$/gm, ""),
					expectedBundle.trim().replace(/^[ \t]+$/gm, "")
				);
			}).catch(err => {
				if (err.loc) console.error(err.loc);
				throw err;
			});
		});
	});
});
_actual-bundle.js
_actual.js
expected-bundle.js
expected.js
input.html
function noop() {}

function assign(target) {
	var k,
		source,
		i = 1,
		len = arguments.length;
	for (; i < len; i++) {
		source = arguments[i];
		for (k in source) target[k] = source[k];
	}

	return target;
}

function blankObject() {
	return Object.create(null);
}

function destroy(detach) {
	this.destroy = noop;
	this.fire('destroy');
	this.set = this.get = noop;

	if (detach !== false) this._fragment.u();
	this._fragment.d();
	this._fragment = this._state = null;
}

function differs(a, b) {
	return a !== b || ((a && typeof a === 'object') || typeof a === 'function');
}

function dispatchObservers(component, group, changed, newState, oldState) {
	for (var key in group) {
		if (!changed[key]) continue;

		var newValue = newState[key];
		var oldValue = oldState[key];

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

function fire(eventName, data) {
	var handlers =
		eventName in this._handlers && this._handlers[eventName].slice();
	if (!handlers) return;

	for (var i = 0; i < handlers.length; i += 1) {
		handlers[i].call(this, data);
	}
}

function get(key) {
	return key ? this._state[key] : this._state;
}

function init(component, options) {
	component.options = options;

	component._observers = { pre: blankObject(), post: blankObject() };
	component._handlers = blankObject();
	component._root = options._root || component;
	component._yield = options._yield;
	component._bind = options._bind;
}

function observe(key, callback, options) {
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

function on(eventName, handler) {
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

function set(newState) {
	this._set(assign({}, newState));
	if (this._root._lock) return;
	this._root._lock = true;
	callAll(this._root._beforecreate);
	callAll(this._root._oncreate);
	callAll(this._root._aftercreate);
	this._root._lock = false;
}

function _set(newState) {
	var oldState = this._state,
		changed = {},
		dirty = false;

	for (var key in newState) {
		if (differs(newState[key], oldState[key])) changed[key] = dirty = true;
	}
	if (!dirty) return;

	this._state = assign({}, oldState, newState);
	this._recompute(changed, this._state);
	if (this._bind) this._bind(changed, this._state);
	dispatchObservers(this, this._observers.pre, changed, this._state, oldState);
	this._fragment.p(changed, this._state);
	dispatchObservers(this, this._observers.post, changed, this._state, oldState);
}

function callAll(fns) {
	while (fns && fns.length) fns.pop()();
}

function _mount(target, anchor) {
	this._fragment.m(target, anchor);
}

function _unmount() {
	this._fragment.u();
}

var proto = {
	destroy: destroy,
	get: get,
	fire: fire,
	observe: observe,
	on: on,
	set: set,
	teardown: destroy,
	_recompute: noop,
	_set: _set,
	_mount: _mount,
	_unmount: _unmount
};

/* generated by Svelte vX.Y.Z */
var methods = {
	foo ( bar ) {
		console.log( bar );
	}
};

function setup(Component) {
	Component.SOME_CONSTANT = 42;
	Component.factory = function (target) {
		return new Component({
			target: target
		});
	};
	Component.prototype.foo( 'baz' );
}

function create_main_fragment(state, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);
	}
}

assign(SvelteComponent.prototype, methods, proto);

setup(SvelteComponent);

export default SvelteComponent;
/* generated by Svelte vX.Y.Z */
import { assign, callAll, init, noop, proto } from "svelte/shared.js";

function oncreate() {};

function ondestroy() {};

function create_main_fragment(state, component) {

	return {
		c: noop,

		m: noop,

		p: noop,

		u: noop,

		d: noop
	};
}

function SvelteComponent(options) {
	init(this, options);
	this._state = assign({}, options.data);

	this._handlers.destroy = [ondestroy]

	var _oncreate = oncreate.bind(this);

	if (!options._root) {
		this._oncreate = [_oncreate];
	} else {
        this._root._oncreate.push(_oncreate);
	 }

	this._fragment = create_main_fragment(this._state, this);

	if (options.target) {
		this._fragment.c();
		this._fragment.m(options.target, options.anchor || null);

		callAll(this._oncreate);
	}
}

assign(SvelteComponent.prototype, proto);
export default SvelteComponent;  1318 passing (2m)
  36 pending
  8 failing
  1) custom-elements escaped-css:
  2) custom-elements html:
  3) custom-elements html-slots:
  4) custom-elements new:
  5) custom-elements new-styled:
  6) runtime binding-select (shared helpers):
  7) runtime binding-select (shared helpers):
  8) runtime binding-select (inline helpers):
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
83:		if (config["skip-ssr"]) return;
85:		(config.skip ? it.skip : config.solo ? it.only : it)(dir, () => {

~~~

#### 7. create

~~~
{
 "path": "/testbed/test/runtime/samples/oncreate-async/main.html",
 "content": "<script>\n\tconst fetch = () => Promise.resolve({ json: () => ({ foo: 'bar' }) });\n\tconst console = { log() {} };\n\n\texport default {\n\t\tasync oncreate() {\n\t\t\tconst data = await fetch('foo.json').then(r => r.json());\n\t\t\tconsole.log(data);\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 7**

~~~
Created /testbed/test/runtime/samples/oncreate-async/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 8. create

~~~
{
 "path": "/testbed/test/runtime/samples/oncreate-async/_config.js",
 "content": "export default {\n\ttest(assert, component, target) {\n\t\tassert.htmlEqual(target.innerHTML, '');\n\t}\n};\n"
}
~~~

**Result 8**

~~~
Created /testbed/test/runtime/samples/oncreate-async/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 9. create

~~~
{
 "path": "/testbed/test/runtime/samples/oncreate-async-arrow/main.html",
 "content": "<script>\n\texport default {\n\t\toncreate: async () => await Promise.resolve(42)\n\t};\n</script>\n"
}
~~~

**Result 9**

~~~
Created /testbed/test/runtime/samples/oncreate-async-arrow/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 10. create

~~~
{
 "path": "/testbed/test/runtime/samples/oncreate-async-arrow-block/main.html",
 "content": "<script>\n\texport default {\n\t\toncreate: async () => {\n\t\t\tawait Promise.resolve(42);\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 10**

~~~
Created /testbed/test/runtime/samples/oncreate-async-arrow-block/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 11. create

~~~
{
 "path": "/testbed/test/runtime/samples/async-and-generator-functions/main.html",
 "content": "<p>{{isPromise(method(x))}}</p>\n<p>{{isPromise(arrow(x))}}</p>\n<p>{{isPromise(expression(x))}}</p>\n<p>{{isPromise(named(x))}}</p>\n<p>{{isPromise(computedMethod)}}</p>\n<p>{{isPromise(computedArrow)}}</p>\n<p>{{join(count(3))}}</p>\n<p>{{join(countExpression(3))}}</p>\n<p>{{async(x)}}</p>\n\n<script>\n\texport default {\n\t\tdata() {\n\t\t\treturn { x: 1 };\n\t\t},\n\n\t\tcomputed: {\n\t\t\tasync computedMethod(x) {\n\t\t\t\treturn await x;\n\t\t\t},\n\t\t\tcomputedArrow: async x => await x\n\t\t},\n\n\t\thelpers: {\n\t\t\tisPromise: value => value instanceof Promise,\n\t\t\tjoin: iterable => Array.from(iterable).join(','),\n\n\t\t\tasync method(x) {\n\t\t\t\treturn await x;\n\t\t\t},\n\t\t\tarrow: async x => {\n\t\t\t\treturn await x;\n\t\t\t},\n\t\t\texpression: async (x) => await x,\n\t\t\tnamed: async function foo(x) {\n\t\t\t\treturn await x;\n\t\t\t},\n\n\t\t\t*count(n) {\n\t\t\t\tfor (let i = 0; i < n; i += 1) yield i;\n\t\t\t},\n\t\t\tcountExpression: function* (n) {\n\t\t\t\tfor (let i = 0; i < n; i += 1) yield i;\n\t\t\t},\n\n\t\t\t// not an async function, just called `async`\n\t\t\tasync(x) {\n\t\t\t\treturn x + 1;\n\t\t\t}\n\t\t},\n\n\t\tmethods: {\n\t\t\tasync foo(x) {\n\t\t\t\treturn await x;\n\t\t\t}\n\t\t},\n\n\t\tasync setup(Component) {\n\t\t\tComponent.FOO = true;\n\t\t\tawait null;\n\t\t},\n\n\t\tasync ondestroy() {\n\t\t\tthis.refs.destroyed = true;\n\t\t\tawait null;\n\t\t}\n\t};\n</script>\n"
}
~~~

**Result 11**

~~~
Created /testbed/test/runtime/samples/async-and-generator-functions/main.html. (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. create

~~~
{
 "path": "/testbed/test/runtime/samples/async-and-generator-functions/_config.js",
 "content": "export default {\n\thtml: `\n\t\t<p>true</p>\n\t\t<p>true</p>\n\t\t<p>true</p>\n\t\t<p>true</p>\n\t\t<p>true</p>\n\t\t<p>true</p>\n\t\t<p>0,1,2</p>\n\t\t<p>0,1,2</p>\n\t\t<p>2</p>\n\t`,\n\n\ttest(assert, component) {\n\t\tassert.ok(component.constructor.FOO);\n\t\tassert.ok(component.foo(1) instanceof Promise);\n\n\t\tconst refs = component.refs = {};\n\t\tcomponent.destroy();\n\t\tassert.ok(refs.destroyed);\n\t}\n};\n"
}
~~~

**Result 12**

~~~
Created /testbed/test/runtime/samples/async-and-generator-functions/_config.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. bash

~~~
{
 "command": "cd /testbed; npx mocha --opts mocha.opts -g \"async\" 2>&1 | grep -E \"✓|^ +[0-9]+\\) |passing|failing|Error\" | head -60",
 "timeout_s": 300
}
~~~

**Result 13**

~~~
exit code 0, 11.5s
    1) async-and-generator-functions (shared helpers)
    2) async-and-generator-functions (shared helpers)
    3) async-and-generator-functions (inline helpers)
    4) oncreate-async (shared helpers)
    5) oncreate-async (shared helpers)
    6) oncreate-async (inline helpers)
    7) oncreate-async-arrow (shared helpers)
    8) oncreate-async-arrow (shared helpers)
    9) oncreate-async-arrow (inline helpers)
    10) oncreate-async-arrow-block (shared helpers)
    11) oncreate-async-arrow-block (shared helpers)
    12) oncreate-async-arrow-block (inline helpers)
    13) async-and-generator-functions
    ✓ oncreate-async
    ✓ oncreate-async-arrow
    ✓ oncreate-async-arrow-block
  3 passing (2s)
  13 failing
  1) runtime async-and-generator-functions (shared helpers):
SyntaxError: await is only valid in async functions and the top level bodies of modules
  2) runtime async-and-generator-functions (shared helpers):
     Error: skipping test, already failed
  3) runtime async-and-generator-functions (inline helpers):
     Error: skipping test, already failed
  4) runtime oncreate-async (shared helpers):
SyntaxError: await is only valid in async functions and the top level bodies of modules
  5) runtime oncreate-async (shared helpers):
     Error: skipping test, already failed
  6) runtime oncreate-async (inline helpers):
     Error: skipping test, already failed
  7) runtime oncreate-async-arrow (shared helpers):
SyntaxError: await is only valid in async functions and the top level bodies of modules
  8) runtime oncreate-async-arrow (shared helpers):
     Error: skipping test, already failed
  9) runtime oncreate-async-arrow (inline helpers):
     Error: skipping test, already failed
  10) runtime oncreate-async-arrow-block (shared helpers):
SyntaxError: await is only valid in async functions and the top level bodies of modules
  11) runtime oncreate-async-arrow-block (shared helpers):
     Error: skipping test, already failed
  12) runtime oncreate-async-arrow-block (inline helpers):
     Error: skipping test, already failed
  13) ssr async-and-generator-functions:
SyntaxError: await is only valid in async functions and the top level bodies of modules

~~~

**Assistant**

~~~
These fail for the reason given in the issue. Next, the fix.
~~~

#### 14. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "export default class Generator {\n\tast: Parsed;",
 "new": "// hoisted functions are redeclared, so `async` and `*` need to be carried over\nfunction getFunctionKeyword(node: Node) {\n\treturn `${node.async ? 'async ' : ''}function${node.generator ? '*' : ''}`;\n}\n\nexport default class Generator {\n\tast: Parsed;"
}
~~~

**Result 14**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 15. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\t\t\t\t\t\tfunction ${name}(${paramString}) [✂",
 "new": "\t\t\t\t\t\t\t${getFunctionKeyword(node)} ${name}(${paramString}) [✂"
}
~~~

**Result 15**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 16. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\t\t\t\t\t\tfunction ${name}(${paramString}) {",
 "new": "\t\t\t\t\t\t\t${getFunctionKeyword(node)} ${name}(${paramString}) {"
}
~~~

**Result 16**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 17. edit

~~~
{
 "path": "/testbed/src/generators/Generator.ts",
 "old": "\t\t\t\t\t\tfunction ${name}[✂${c}",
 "new": "\t\t\t\t\t\t${getFunctionKeyword(node)} ${name}[✂${c}"
}
~~~

**Result 17**

~~~
Edited /testbed/src/generators/Generator.ts (1 replacement(s)).
~~~

#### 18. bash

~~~
{
 "command": "cd /testbed; npm run build 2>&1 | grep -iE \"error|warn\"; npx mocha --opts mocha.opts --reporter dot 2>&1 | grep -E \"^  [0-9]+\\) |passing|failing|pending|Error\" | head -40; for f in oncreate-async async-and-generator-functions; do node -e \"\nconsole.log(require('./compiler/svelte.js').compile(require('fs').readFileSync('test/runtime/samples/$f/main.html','utf8'),{}).code.split('function create_main_fragment')[0])\"; done; git status --short",
 "timeout_s": 600
}
~~~

**Result 18**

~~~
exit code 0, 115.6s
  ․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․․Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeChild')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'removeChild')
․Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeChild')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'removeChild')
․Error: Uncaught [TypeError: Cannot read properties of null (reading 'removeChild')]
    at processImmediate (node:internal/timers:466:21) TypeError: Cannot read properties of null (reading 'removeChild')
  1334 passing (1m)
  36 pending
  8 failing
  1) custom-elements escaped-css:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  2) custom-elements html:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  3) custom-elements html-slots:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  4) custom-elements new:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  5) custom-elements new-styled:
     Error: Timeout of 10000ms exceeded. For async tests and hooks, ensure "done()" is called; if returning a Promise, ensure it resolves.
  6) runtime binding-select (shared helpers):
     AssertionError [ERR_ASSERTION] [ERR_ASSERTION]: Expected values to be loosely deep-equal:
  7) runtime binding-select (shared helpers):
     Error: skipping test, already failed
  8) runtime binding-select (inline helpers):
     Error: skipping test, already failed
/* generated by Svelte v1.41.1 */

const fetch = () => Promise.resolve({ json: () => ({ foo: 'bar' }) });
const console = { log() {} };

async function oncreate() {
	const data = await fetch('foo.json').then(r => r.json());
	console.log(data);
};


/* generated by Svelte v1.41.1 */

async function computedMethod(x) {
	return await x;
};

async function computedArrow(x) {
	return await x;
}

function data() {
	return { x: 1 };
};

function isPromise(value) {
	return value instanceof Promise;
}

function join(iterable) {
	return Array.from(iterable).join(',');
}

async function method(x) {
	return await x;
};

async function arrow(x) {
	return await x;
}

async function expression(x) {
	return await x;
}

async function named(x) {
	return await x;
};

function* count(n) {
	for (let i = 0; i < n; i += 1) yield i;
};

function* countExpression(n) {
	for (let i = 0; i < n; i += 1) yield i;
};

function async(x) {
	return x + 1;
};

var methods = {
	async foo(x) {
		return await x;
	}
};

async function ondestroy() {
	this.refs.destroyed = true;
	await null;
};

async function setup(Component) {
	Component.FOO = true;
	await null;
};


 M package.json
 M src/generators/Generator.ts
 M yarn.lock
?? test/runtime/samples/async-and-generator-functions/
?? test/runtime/samples/oncreate-async-arrow-block/
?? test/runtime/samples/oncreate-async-arrow/
?? test/runtime/samples/oncreate-async/

~~~

**Assistant**

~~~
The issue's component now compiles to `async function oncreate() { … }`, so the `async` keyword is no longer dropped.

**Cause:** the compiler moves functions out of the default export and redeclares them as `function name…`. That threw away the original `async`.

**Fix:** in `src/generators/Generator.ts`, a small `getFunctionKeyword(node)` helper now builds the declaration keyword, and every place that redeclares a function uses it. This covers:
- **Function forms:** methods, `function` expressions, and arrow functions with either a block or an expression body.
- **Component properties:** `oncreate`, `ondestroy`, `setup`, `data`, computed values, helpers, events and transitions.
- **Generators:** functions like `*count() {}` lost their `*` in the same way, so I fixed that too.

Functions inside `methods` were already copied as written and are unchanged. A function that is merely named `async` still compiles as a normal function.

**Tests:** I added four runtime samples: `oncreate-async` (the issue's code, with `fetch` and `console` stubbed), `oncreate-async-arrow`, `oncreate-async-arrow-block` and `async-and-generator-functions`. They failed with "await is only valid in async functions" before the fix and pass now.

In the full suite, 1334 tests pass and 8 fail. The same 8 failed before my change: five `custom-elements` timeouts and three `binding-select` failures.

`async` functions now appear as-is in the compiled output. If you need to support browsers without them, you'll have to transpile that output.
~~~

Session completed.
